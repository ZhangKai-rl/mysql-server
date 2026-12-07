# 索引统计：采样、持久化与优化器衔接

> 基于 MySQL 8.0.39 源码。本篇讲 **索引基数（cardinality）是怎么算出来的、存在哪、怎么喂给优化器，以及为什么它不准**。
>
> **边界**：B-tree 的行数估算（`btr_estimate_n_rows_in_range` 的 `BTR_ESTIMATE` 搜索路径）见 [`btr.md`](btr.md)；优化器怎么用选择率算代价见 [`../server/query/07_optimize/`](../server/query/07_optimize/)；索引类型见 [`types.md`](types.md)。本篇聚焦**统计本身的产生与传递**。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - 主线与基础构件
    - [统计存在哪：`dict_table_t` / `dict_index_t` 的统计成员](#统计存在哪dict_table_t--dict_index_t-的统计成员)
    - [两套模式：persistent 与 transient](#两套模式persistent-与-transient)
  - 采样的产生
    - [持久化采样：分层下潜 + 分段随机](#持久化采样分层下潜--分段随机)
    - [外推公式（REF01）](#外推公式ref01)
    - [transient 采样：随机页 + 补偿项](#transient-采样随机页--补偿项)
  - 触发与生命周期
    - [何时重算：10% 判据与后台线程](#何时重算10-判据与后台线程)
    - [`dict_stats_save`：写回与死锁规避](#dict_stats_save写回与死锁规避)
  - 喂给优化器
    - [`rec_per_key` 的传递链](#rec_per_key-的传递链)
    - [index dive 与 statistics 模式的切换](#index-dive-与-statistics-模式的切换)
- [相关的系统变量/状态变量](#相关的系统变量状态变量)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

索引统计是一组**估计值**：每张表的行数、每个索引的叶子页数、每个 n 列前缀的"不同键值数（`n_diff`）"。优化器用它算选择率与代价。

**最重要的一点**：MySQL 的索引基数**从来不是数出来的**，是**采少量页 + 两个比例假设外推**出来的。

### 用途

- `rec_per_key = stat_n_rows / stat_n_diff_key_vals[i]` → 优化器算 ref 访问的 fanout；
- range 扫描的行数估计（index dive 或 `records_per_key`）；
- `SHOW INDEX` 的 `Cardinality`、`SHOW TABLE STATUS` 的 `Rows`；
- 全表扫描代价（`stats.records`）。

### 版本演进

| 版本 | 变化 |
|------|------|
| 5.6 | 引入**持久化统计**（此前只有 transient） |
| 8.0 | 统计表 `mysql.innodb_table_stats`/`innodb_index_stats` 纳入 DD；`innodb_analyze_is_persistent` 已移除 |
| 8.0 | `eq_range_index_dive_limit` 默认 200：等值 range 超限时用统计代替 index dive |

---

## 理论基础

### 设计思想与权衡

**1. 精确统计的代价不可接受。** 全表 `COUNT(DISTINCT)` 需要扫全表 + 排序，对大表是分钟级。InnoDB 选择了**采样 + 外推**，把代价压到 O(采样页数)。

**2. 分层下潜是为了让样本"均匀覆盖键值域"。** transient 模式纯随机挑页，样本可能聚堆；persistent 模式先在非叶层找到"不同值足够多（≥ A×10）"的层 LA，把该层的不同值**均分成 A 段、每段随机取一个**再下潜——保证样本分散在整棵树的键值域上。

**3. 确定性优先于精确性。** 默认排除 delete-marked 记录（`innodb_stats_include_delete_marked=OFF`），源码注释说明原因：否则"DELETE 后立刻 ANALYZE"与"等 purge 清完再 ANALYZE"结果不同——非确定。代价是 DELETE 后统计与可见行数不一致。

**4. 统计是"启发式"而非"事务性"的。** `stat_modified_counter` 明确注释"not protected by any latch ... not even reversed on rollback"。统计的更新不参与事务语义。

### 理论溯源

- 经典数据库统计：System R 的优化器统计思想（Selinger et al., 1979），用估计的选择率驱动访问路径选择；
- 采样估计：统计学上的**随机抽样外推**，误差来源即"样本代表性"。

### 算法与数据结构

三个核心数组，长度均为 `n_uniq`（下标 i 对应"前 i+1 列组成的前缀"）：`stat_n_diff_key_vals[]`、`stat_n_sample_sizes[]`、`stat_n_non_null_key_vals[]`。

---

## 核心实现

### 主线与基础构件

#### 统计存在哪：`dict_table_t` / `dict_index_t` 的统计成员

> **事实纠正**：8.0.39 里**没有** `dict_stats_t` 结构——统计直接是 `dict_table_t`/`dict_index_t` 的成员。

表级（`dict0mem.h:2238-2305`）：`stat_initialized`、`stats_last_recalc`、`stat_persistent`、`stats_auto_recalc`、`stats_sample_pages`、`stat_n_rows`、`stat_clustered_index_size`、`stat_sum_of_other_index_sizes`、`stat_modified_counter`。

索引级（`dict0mem.h:1213-1236`）：

```cpp
uint64_t *stat_n_diff_key_vals;      // 每个 n 列前缀的不同键值数估计
uint64_t *stat_n_sample_sizes;       // 该值采样了多少叶子页
uint64_t *stat_n_non_null_key_vals;  // 非 NULL 值数（仅 nulls_ignored 采集）
ulint stat_index_size;               // 索引总页数
ulint stat_n_leaf_pages;             // 叶子页数
```

其中 `stat_index_size` / `stat_n_leaf_pages` 是**精确值**（`btr_get_size()` 读 segment inode），只有 `n_diff` 是估计值。

#### 两套模式：persistent 与 transient

```cpp
// storage/innobase/include/dict0stats.ic:69-98
static inline bool dict_stats_is_persistent_enabled(const dict_table_t *table) {
  uint32_t stat_persistent = table->stat_persistent;
  if (stat_persistent & DICT_STATS_PERSISTENT_ON)       return true;
  else if (stat_persistent & DICT_STATS_PERSISTENT_OFF) return false;
  else return (srv_stats_persistent);      // 全局默认 true
}
```

| 维度 | persistent（默认 ON） | transient |
|---|---|---|
| 算法 | `dict_stats_analyze_index_low()` 分层采样 | `btr_estimate_number_of_different_key_vals()` 随机页采样 |
| 采样页数 | `stats_sample_pages` 或 `srv_stats_persistent_sample_pages`（**默认 20**） | `srv_stats_transient_sample_pages`（**默认 8**） |
| 落盘 | 写 `mysql.innodb_table_stats` + `innodb_index_stats` | 仅内存，关表/重启即失 |
| 重算执行者 | 后台 `dict_stats_thread`（异步） | 前台用户线程（同步） |
| 锁 | 需 **SX** 索引锁（扫非叶层） | 只需 **S** 索引锁 |

物理载体（`ha_innodb.cc:12979-13023` 的 DD 表定义）：

| 表 | 主键 | 关键列 |
|---|---|---|
| `mysql.innodb_table_stats` | `(database_name, table_name)` | `n_rows`、`clustered_index_size`、`sum_of_other_index_sizes`、`last_update` |
| `mysql.innodb_index_stats` | `(database_name, table_name, index_name, stat_name)` | `stat_name`、`stat_value`、`sample_size`、`stat_description` |

`stat_name` 的三种取值：`n_diff_pfx01…n_diff_pfxNN`（不同键值数，`stat_description` 是逗号分隔的列名）、`n_leaf_pages`、`size`。

---

### ★ 采样算法的自述（`dict0stats.cc:53-116`）

这是上游自己写的最完整一份说明，**逐字**：

```cpp
/* Sampling algorithm description @{

The algorithm is controlled by one number - N_SAMPLE_PAGES(index),
let it be A, which is the number of leaf pages to analyze for a given index
for each n-prefix (if the index is on 3 columns, then 3*A leaf pages will be
analyzed).

Let the total number of leaf pages in the table be T.
Level 0 - leaf pages, level H - root.

Definition: N-prefix-boring record is a record on a non-leaf page that equals
the next (to the right, cross page boundaries, skipping the supremum and
infimum) record on the same level when looking at the fist n-prefix columns.
The last (user) record on a level is not boring (it does not match the
non-existent user record to the right). We call the records boring because all
the records on the page below a boring record are equal to that boring record.

We avoid diving below boring records when searching for a leaf page to
estimate the number of distinct records because we know that such a leaf
page will have number of distinct records == 1.

For each n-prefix: start from the root level and full scan subsequent lower
levels until a level that contains at least A*10 distinct records is found.
Lets call this level LA.
...
After finding the appropriate level LA with >A*10 distinct records (or less in
the exceptions described above), divide it into groups of equal records and
pick A such groups. Then pick the last record from each group.
...
Let the number of different key values found in each leaf page i be Pi (i=1..A).
Let N_DIFF_AVG_LEAF be (P1 + P2 + ... + PA) / A.
Let the number of different key values on level LA be N_DIFF_LA.
Let the total number of records on level LA be TOTAL_LA.
Let R be N_DIFF_LA / TOTAL_LA, we assume this ratio is the same on the
leaf level.
Let the number of leaf pages be N.
Then the total number of different key values on the leaf level is:
N * R * N_DIFF_AVG_LEAF.
See REF01 for the implementation.

The above describes how to calculate the cardinality of an index.
This algorithm is executed for each n-prefix of a multi-column index
where n=1..n_uniq.
@} */
```

/* 【注】★ **"we assume this ratio is the same on the leaf level"** ——
   这一句就是"索引基数会漂移"的总根因：整棵树只在 **LA 这一层**做了真实统计，
   叶子层的分布是**按 LA 层的比例外推**出来的。 */

采样规模常量（`dict0stats.cc:130-139`）：

```cpp
/* Gets the number of leaf pages to sample in persistent stats estimation */
#define N_SAMPLE_PAGES(index)                                    \
  static_cast<uint64_t>((index)->table->stats_sample_pages != 0  \
                            ? (index)->table->stats_sample_pages \
                            : srv_stats_persistent_sample_pages)

/* number of distinct records on a given level that are required to stop
descending to lower levels and fetch N_SAMPLE_PAGES(index) records
from that level */
#define N_DIFF_REQUIRED(index) (N_SAMPLE_PAGES(index) * 10)
```

/* 【注】① `N_SAMPLE_PAGES` 优先取**表级** `stats_sample_pages`（`STATS_SAMPLE_PAGES` 子句），
   为 0 才回落全局 `innodb_stats_persistent_sample_pages`；
   ② "停止下潜"的阈值是 `A * 10` 个不同值——即**要保证每层至少能分出 A 组**。 */

#### 外推公式的实现（`dict0stats.cc:1619-1648`）

```cpp
    if (data->level == 1) {
      /* If we know the number of records on level 1, then
      this number is the same as the number of pages on
      level 0 (leaf). */
      n_ordinary_leaf_pages = data->n_recs_on_level;
    } else {
      /* If we analyzed D ordinary leaf pages and found E
      external pages in total linked from those D ordinary
      leaf pages, then this means that the ratio
      ordinary/external is D/E. Then the ratio ordinary/total
      is D / (D + E). Knowing that the total number of pages
      is T (including ordinary and external) then we estimate
      that the total number of ordinary leaf pages is
      T * D / (D + E). */
      n_ordinary_leaf_pages =
          index->stat_n_leaf_pages * data->n_leaf_pages_to_analyze /
          (data->n_leaf_pages_to_analyze + data->n_external_pages_sum);
    }

    /* See REF01 for an explanation of the algorithm */
    index->stat_n_diff_key_vals[n_prefix - 1] =
        n_ordinary_leaf_pages

        * data->n_diff_on_level / data->n_recs_on_level

        * data->n_diff_all_analyzed_pages / data->n_leaf_pages_to_analyze;

    index->stat_n_sample_sizes[n_prefix - 1] = data->n_leaf_pages_to_analyze;
```

/* 【注】★ 三个因子相乘 = `叶子页数 × (LA层不同值比例) × (每叶平均不同值)`，
   与注释里的 `N * R * N_DIFF_AVG_LEAF` 一一对应。注意中间那个分支：
   **有外置页（LOB）时，叶子页数还要按"普通页 / (普通页+外置页)"再缩一次**。 */

#### 分段随机选页：`dict_stats_analyze_index_for_n_prefix()`

`dict0stats.cc:1408-1599`（节选核心选点逻辑）：

```cpp
  for (i = 0; i < n_diff_data->n_leaf_pages_to_analyze; i++) {
    /* there are n_diff_on_level elements
    in 'boundaries' and we divide those elements
    into n_leaf_pages_to_analyze segments, for example:

    let n_diff_on_level=100, n_leaf_pages_to_analyze=4, then:
    segment i=0:  [0, 24]
    segment i=1: [25, 49]
    segment i=2: [50, 74]
    segment i=3: [75, 99] or
    ...
    then we select a random record from each segment and dive
    below it */
    const uint64_t n_diff = n_diff_data->n_diff_on_level;
    const uint64_t n_pick = n_diff_data->n_leaf_pages_to_analyze;

    const uint64_t left = n_diff * i / n_pick;
    const uint64_t right = n_diff * (i + 1) / n_pick - 1;

    ut_a(left <= right);
    ut_a(right <= last_idx_on_level);

    const uint64_t rnd = ut::random_from_interval(left, right);

    const uint64_t dive_below_idx = boundaries->at(rnd);
    ...
    dict_stats_analyze_index_below_cur(pcur.get_btr_cur(), n_prefix,
                                       &n_diff_on_leaf_page, &n_external_pages);

    /* We adjust n_diff_on_leaf_page here to avoid counting
    one value twice - once as the last on some page and once
    as the first on another page. Consider the following example:
    Leaf level:
    page: (2,2,2,2,3,3)
    ... many pages like (3,3,3,3,3,3) ...
    page: (3,3,3,3,5,5)
    ... many pages like (5,5,5,5,5,5) ...
    page: (5,5,5,5,8,8)
    page: (8,8,8,8,9,9)
    our algo would (correctly) get an estimate that there are
    2 distinct records per page (average). Having 4 pages below
    non-boring records, it would (wrongly) estimate the number
    of distinct records to 8. */
    if (n_diff_on_leaf_page > 0) {
      n_diff_on_leaf_page--;
    }
```

/* 【注】★ 那段"避免重复计数"的注释是理解采样精度的关键：**相邻页的边界值会被数两次**，
   所以每页的 n_diff 统一减 1。这是一个**有意识的偏差修正**，但它假设了
   "每页都会与下一页共享一个边界值"——这也是估算而非精确的原因之一。 */

单页内的 n_diff 统计 `dict_stats_scan_page()`（`dict0stats.cc:1114-1228`）：

```cpp
  if (scan_method == COUNT_ALL_NON_BORING_AND_SKIP_DEL_MARKED) {
    get_next = page_rec_get_next_non_del_marked;
  } else {
    get_next = page_rec_get_next_const;
  }
  ...
  *n_diff = 1;

  while (!page_rec_is_supremum(next_rec)) {
    ulint matched_fields;
    ...
    /* check whether rec != next_rec when looking at
    the first n_prefix fields */
    cmp_rec_rec_with_match(rec, next_rec, offsets_rec, offsets_next_rec, index,
                           false, false, &matched_fields);

    if (matched_fields < n_prefix) {
      /* rec != next_rec, => rec is non-boring */

      (*n_diff)++;

      if (scan_method == QUIT_ON_FIRST_NON_BORING) {
        break;
      }
    }
```

/* 【注】★ `cmp_rec_rec_with_match(..., false, false, &matched_fields)` 的**第 3 个实参
   `nulls_unequal` 硬编码为 false**——这条是"易混淆点"里 `innodb_stats_method`
   实际不参与页内比较的源码依据。 */

### 采样的产生

#### 持久化采样：分层下潜 + 分段随机

算法总纲（源码注释 `dict0stats.cc:53-116`，A = `N_SAMPLE_PAGES(index)`）：

```
从 root 层起逐层下扫，直到某层 LA 的不同值数 ≥ A*10（或到达 level 1 强制停）
把 LA 层的不同值分成 A 组，每组随机取一条记录，下潜到叶子页
统计每个叶子页的不同值数 Pi
n_diff = N_ordinary_leaf_pages × (n_diff_on_level / n_recs_on_level) × (ΣPi / A)
```

`dict_stats_analyze_index_low()`（`dict0stats.cc:1668-1982`）关键分支：

```cpp
const uint64_t n_diff_required = n_sample_pages * 10;     // ① A*10，默认 200

// ② 全表扫描捷径：单页树，或 A*n_uniq 超过叶子页数（上限 1e6）
if (root_level == 0 ||
    n_sample_pages * n_uniq > std::min<ulint>(index->stat_n_leaf_pages, 1e6)) {
  dict_stats_analyze_index_level(index, 0, index->stat_n_diff_key_vals, ...);
  return true;                                            // 结果精确
}

for (n_prefix = n_uniq; n_prefix >= 1; n_prefix--) {       // ③ 长前缀 → 短前缀
  if (level_is_analyzed && (n_diff_on_level[n_prefix-1] >= n_diff_required || level == 1))
    goto found_level;                                     // ④ 复用上一层结果
  for (;;) {
    if (total_recs > n_sample_pages) {                    // ⑤ 页数上限保护
      level++; level_is_analyzed = true; break;
    }
    if (!dict_stats_analyze_index_level(index, level, n_diff_on_level,
                                        &total_recs, &total_pages,
                                        n_diff_boundaries, wait_start_time, &mtr)) {
      n_sample_pages = prev_total_recs / 2;               // ⑥ 锁让步：采样页数减半
      succeeded = false; goto end;
    }
    if (level == 1 || n_diff_on_level[n_prefix-1] >= n_diff_required) break;
    level--;
  }
found_level:
  dict_stats_analyze_index_for_n_prefix(index, n_prefix, &n_diff_boundaries[n_prefix-1],
                                        data, wait_start_time, &mtr);
}
```

分段随机的实现（`dict_stats_analyze_index_for_n_prefix`，`dict0stats.cc:1483-1531`）：

```cpp
// 把 n_diff_on_level 个不同值均分成 n_pick 段，每段随机取一个
const uint64_t left  = n_diff * i       / n_pick;
const uint64_t right = n_diff * (i + 1) / n_pick - 1;
const uint64_t rnd   = ut::random_from_interval(left, right);
const uint64_t dive_below_idx = boundaries->at(rnd);
... 下潜到叶子页，统计该页不同值数
if (n_diff_on_leaf_page > 0) n_diff_on_leaf_page--;   // ★ 减 1：避免跨页重复计数
```

**下潜时的"boring record"优化**（`dict_stats_analyze_index_below_cur`）：若某非叶页上所有键都相同（下潜时 `*n_diff == 1`），则**不再下潜**——其下所有叶子页的不同值数必然也是 1。

**锁让步机制**（重要）：若别的线程等这个索引锁快超时，采样放弃并把 `n_sample_pages` 减半，外层 `dict_stats_analyze_index()` 睡眠 100ms 后重试：

```cpp
while (n_sample_pages > 0 && !dict_stats_analyze_index_low(n_sample_pages, index)) {
  ib::warn(ER_IB_MSG_STATS_SAMPLING_TOO_LARGE) << "Detected too long lock waiting ...";
  std::this_thread::sleep_for(std::chrono::milliseconds(100));
}
```

持续锁竞争 → 采样页数一路减半 → **基数系统性偏低**。这是生产上"统计突然变差"的一条真实路径（error log 里可见该警告）。

#### 外推公式（REF01）

`dict_stats_index_set_n_diff()`（`dict0stats.cc:1604-1659`）：

```cpp
index->stat_n_diff_key_vals[n_prefix - 1] =
    n_ordinary_leaf_pages                                       // 叶子页数（剔除 BLOB 外部页）
  * data->n_diff_on_level / data->n_recs_on_level               // R = LA 层的不同值比例
  * data->n_diff_all_analyzed_pages / data->n_leaf_pages_to_analyze;  // 每页平均不同值数
```

其中第一个因子 `n_ordinary_leaf_pages`（普通叶页数，剔除 BLOB 外部页）**本身就是一次推导**：

```cpp
if (data->level == 1) {
  /* level 1 的记录数 == level 0 的页数，直接用（此时不用 E 修正） */
  n_ordinary_leaf_pages = data->n_recs_on_level;
} else {
  /* 采样 D 个普通叶页、发现它们共指向 E 个外部页 → ordinary:external ≈ D:E
     → ordinary 占比 ≈ D/(D+E)；总页数 T（含外部页）→ ordinary ≈ T * D / (D + E) */
  n_ordinary_leaf_pages = index->stat_n_leaf_pages * data->n_leaf_pages_to_analyze /
                          (data->n_leaf_pages_to_analyze + data->n_external_pages_sum);
}
```

**外部页计数的来源**：`dict_stats_scan_page` 的扫描循环里对每条记录调 `lob::btr_rec_get_externally_stored_len()` 累加（`dict0stats.cc:1166-1169、1216-1219`），经 `dict_stats_analyze_index_below_cur` 汇总到 `n_diff_data->n_external_pages_sum`。**失效场景**：公式假设外部页在整棵树均匀分布——若大 BLOB 行在键空间聚集，采样页恰好碰/碰不到 BLOB 页会导致 E 高估（distinct 低估）或低估（反向高估）；下潜途中撞"整页同键"提前返回时该采样点的 E 计 0，稀释比例；`level == 1` 快捷路径完全不用 E（隐含外部页可忽略）。另注：`stat_n_leaf_pages` **含**外部页（`btr0cur.cc:5745` 注释"our sample actually represents also the pages used for external storage"），所以必须先做此修正。

**逐层扫描的三个细节**（`dict_stats_analyze_index_level`，`dict0stats.cc:793-1086`）：

1. **跨页比较**：相邻记录比较跨越页边界（页尾 vs 下页首）——页尾记录必须 `rec_copy_prefix_to_buf` **拷贝前缀**，因为翻页后 `move_to_next_user_rec` 会释放上一页 latch，指针失效；
2. **每 100 页检查长等待者**（仅 level≠0，持 SX 锁时）：`dict_stats_index_long_waiters()`——索引锁上有等待者**且**距上次无等待已超过 `srv_fatal_semaphore_wait_threshold` 的一半，立即中止（防 ANALYZE 触发 semaphore wait 自杀）；上层减半采样页数重试；
3. **level == 0 提前释放 SX 锁**：全叶层扫描是全表量级操作，继续持 SX 会长时间阻塞 SMO；叶层间靠 `page_get_prev/next` 链接，不需要树形稳定即可正确走链表——代价是扫描期间树结构可能变化（统计退化为近似值）。

**全表扫描捷径的 1e6 上限防什么**（`dict0stats.cc:1729-1773` 注释原文）：level>0 的逐层扫描需要 `dict_index_get_lock` 的 **SX 锁**；若 `n_sample_pages * n_uniq` 超过 100 万，即使比叶页总数少，逐层扫描也要在 SX 锁下跑太久——宁可释放 SX 用较慢的全叶扫描。走捷径时 `stat_n_sample_sizes[i] = total_pages` = 真实扫过的叶页数（即结果是**精确计数**，可通过 `sample_size` 判断统计可信度）。

三个假设，每一个都可能不成立——这就是基数漂移的根源（见 [Misc](#misc)）。

#### transient 采样：随机页 + 补偿项

`btr_estimate_number_of_different_key_vals()`（`btr0cur.cc:5557-5786`）：

```cpp
for (i = 0; i < n_sample_pages; i++) {
  btr_cur_open_at_rnd_pos(index, BTR_SEARCH_LEAF, &cursor, ...);   // 随机挑一个叶子页
  ... 逐记录 cmp_rec_rec_with_match(rec, next_rec, ..., stats_null_not_equal, &matched_fields)
  for (j = matched_fields; j < n_cols; j++) n_diff[j]++;            // 前缀增量计数
}
// 外推
n_diff[j] = BTR_TABLE_STATS_FROM_SAMPLE(n_diff[j], index, n_sample_pages, total_external_size, not_empty_flag);
add_on = index->stat_n_leaf_pages / (10 * (n_sample_pages + total_external_size));
if (add_on > n_sample_pages) add_on = n_sample_pages;
index->stat_n_diff_key_vals[j] += add_on;                          // ★ 补偿项
```

```cpp
// btr0cur.cc:149-163
constexpr uint64_t BTR_TABLE_STATS_FROM_SAMPLE(value, index, sample, ext_size, not_empty) {
  return (value * index->stat_n_leaf_pages + sample - 1 + ext_size + not_empty) / (sample + ext_size);
}
```

`add_on` 的推导（源码注释原文）：当树大于约 `10 * n_sample_pages + ext_size` 时，随机采的几页很可能**一个键边界都看不见**（`n_diff[j]≈0`，外推结果≈0），但至少采样页本身就展示了 ≥ `n_sample_pages` 个不同键值——于是按"树每扩大 10 倍采样规模，就补一个键值"的经验比例补偿，并封顶 `n_sample_pages`（不超出样本直接证明的数量）。

`BTR_TABLE_STATS_FROM_SAMPLE` 宏的另外两个技巧（`btr0cur.cc:150-162`）：

- 分子加 `sample - 1` 是**整数向上取整**：`⌈a/b⌉ = (a + b - 1) / b`，避免小样本截断成 0；
- 加 `not_empty_flag`（首采样页非空则置 1）：非空表保证结果 ≥ 1，避免把非空表估成 0 行。

还有一处单页修正（`btr0cur.cc:5722-5735`）：当该前缀在树内已唯一（`n_cols == n_unique_in_tree`）且页有邻居时 `n_diff[n_cols-1]++`——"第一条记录必然与前页最后一条不同"，修复"每页一条大记录时严重低估行数"的老问题。

**分区表统计**：ANALYZE 是**逐分区独立做完整统计**（`ha_innopart::info_low` 循环每个分区调 `update_table_stats` → `dict_stats_update(DICT_STATS_RECALC_PERSISTENT)`，每个分区是独立 `dict_table_t`、在 `mysql.innodb_table_stats` 各占一行，子表名形如 `t#p#p0`）；行数/页数的**聚合发生在读取时**（`HA_STATUS_VARIABLE` 分支对各分区 `stat_n_rows` 求和）。`ha_innopart.cc:3522` 的 TODO（"Only analyze the PK for all partitions..."）证实当前实现每个分区**所有索引**都完整采样，无跨分区共享采样。

---

### ★ 触发判据：`row_update_statistics_if_needed()`

★ `dict_stats_update_if_needed()` **不存在**（全仓 0 命中）。真身是
`storage/innobase/row/row0mysql.cc:1124-1162`：

```cpp
/** Updates the table modification counter and calculates new estimates
 for table and index statistics if necessary. */
static inline void row_update_statistics_if_needed(
    dict_table_t *table) /*!< in: table */
{
  uint64_t counter;
  uint64_t n_rows;

  if (!table->stat_initialized) {
    ...
    return;
  }

  counter = table->stat_modified_counter++;
  n_rows = dict_table_get_n_rows(table);

  if (dict_stats_is_persistent_enabled(table)) {
    if (counter > n_rows / 10 /* 10% */
        && dict_stats_auto_recalc_is_enabled(table)) {
      dict_stats_recalc_pool_add(table);
      table->stat_modified_counter = 0;
    }
    return;
  }

  /* Calculate new statistics if 1 / 16 of table has been modified
  since the last time a statistics batch was run.
  We calculate statistics at most every 16th round, since we may have
  a counter table which is very small and updated very often. */

  if (counter > 16 + n_rows / 16 /* 6.25% */) {
    ut_ad(!dict_sys_mutex_own());
    /* this will reset table->stat_modified_counter to 0 */
    dict_stats_update(table, DICT_STATS_RECALC_TRANSIENT);
  }
}
```

/* 【注】★ 三条常被混为一谈的判据，其实是两套：
   - **persistent 模式**：改动 > `n_rows / 10`（10%）且开了 auto_recalc ⇒ **只入队**（`dict_stats_recalc_pool_add`），
     由后台线程异步重算，**当前线程不阻塞**；
   - **transient 模式**：改动 > `16 + n_rows / 16`（≈6.25%）⇒ **立即同步** `dict_stats_update(TRANSIENT)`。
   那条 "at most every 16th round" 的注释说明 `+16` 是为了**让极小的计数表不要每轮都重算**。 */

#### 两套模式的定义（`dict0stats.h:43-63`）

```cpp
enum dict_stats_upd_option_t {
  DICT_STATS_RECALC_PERSISTENT, /* (re) calculate the
                           statistics using a precise and slow
                           algo and save them to the persistent
                           storage, if the persistent storage is
                           not present then emit a warning and
                           fall back to transient stats */
  DICT_STATS_RECALC_TRANSIENT,  /* (re) calculate the statistics
                            using an imprecise quick algo
                            without saving the results
                            persistently */
  DICT_STATS_EMPTY_TABLE,       /* Write all zeros (or 1 where it makes sense)
                                into a table and its indexes' statistics
                                members. The resulting stats correspond to an
                                empty table. If the table is using persistent
                                statistics, then they are saved on disk. */
  DICT_STATS_FETCH_ONLY_IF_NOT_IN_MEMORY /* fetch the stats
                          from the persistent storage if the in-memory
                          structures have not been initialized yet,
                          otherwise do nothing */
};
```

/* 【注】★ 枚举注释本身就是两套模式的对比：**persistent = 精确但慢 + 落盘**；
   transient = **imprecise quick** + 不落盘。第 4 个值 `FETCH_ONLY_IF_NOT_IN_MEMORY`
   是"开表时只读盘、已初始化就不动"。 */

调度总入口 `dict_stats_update()`（`dict0stats.cc:2814-2979`，关键分支）：

```cpp
    case DICT_STATS_RECALC_PERSISTENT:

      if (srv_read_only_mode) {
        break;
      }

      /* wakes the last purge batch for exact recalculation */
      if (trx_sys->rseg_history_len.load() > 0) {
        srv_wake_purge_thread_if_not_active();
      }

      /* Persistent recalculation requested, called from
      1) ANALYZE TABLE, or
      2) the auto recalculation background thread, or
      3) open table if stats do not exist on disk and auto recalc
         is enabled */
      ...
      err = dict_stats_update_persistent(table);
      if (err != DB_SUCCESS) {
        return (err);
      }
      return (dict_stats_save(table, nullptr));

    case DICT_STATS_RECALC_TRANSIENT:
      break;
      ...
    case DICT_STATS_FETCH_ONLY_IF_NOT_IN_MEMORY:
      ...
      if (table->stat_initialized) {
        return (DB_SUCCESS);
      }
      ...
      err = dict_stats_fetch_from_ps(t);
```

/* 【注】★ 一处容易被忽略的细节：persistent 重算前会**先唤醒 purge**
   （`srv_wake_purge_thread_if_not_active()`），因为 `dict_stats_include_delete_marked=OFF`
   时希望 delete-marked 记录先被清掉，统计才准。 */

#### 四个触发点

**① DML**：`row_update_statistics_if_needed()`（上文，persistent 只入队 / transient 立即算）。

**② ANALYZE TABLE**（`ha_innodb.cc:18107-18120` → `info_low()` 的 `HA_STATUS_TIME` 分支，`:17231-17251`）：

```cpp
int ha_innobase::analyze(THD *,          /*!< in: connection thread handle */
                         HA_CHECK_OPT *) /*!< in: currently ignored */
{
  /* Simply call info_low() with all the flags
  and request recalculation of the statistics */
  int ret = info_low(HA_STATUS_TIME | HA_STATUS_CONST | HA_STATUS_VARIABLE,
                     true /* this is ANALYZE */);

  if (ret != 0) {
    return (HA_ADMIN_FAILED);
  }

  return (HA_ADMIN_OK);
}
```

```cpp
  if (flag & HA_STATUS_TIME) {
    if (is_analyze || innobase_stats_on_metadata) {
      dict_stats_upd_option_t opt;
      dberr_t ret;

      m_prebuilt->trx->op_info = "updating table statistics";

      if (dict_stats_is_persistent_enabled(ib_table)) {
        if (is_analyze) {
          opt = DICT_STATS_RECALC_PERSISTENT;
        } else {
          /* This is e.g. 'SHOW INDEXES', fetch
          the persistent stats from disk. */
          opt = DICT_STATS_FETCH_ONLY_IF_NOT_IN_MEMORY;
        }
      } else {
        opt = DICT_STATS_RECALC_TRANSIENT;
      }

      ut_ad(!dict_sys_mutex_own());
      ret = dict_stats_update(ib_table, opt);
```

/* 【注】★ 这段解释了一个常见困惑：**`SHOW INDEX` 会不会触发统计更新**？
   persistent 模式下**不会**（走 `FETCH_ONLY_IF_NOT_IN_MEMORY`）；只有 transient 模式
   且 `innodb_stats_on_metadata=ON` 时才会（这正是该变量默认 OFF 的原因）。 */

**③ 开表**（`dict0stats.ic:143-161`）：

```cpp
/** Initialize table's stats for the first time when opening a table. */
static inline void dict_stats_init(dict_table_t *table) /*!< in/out: table */
{
  ut_ad(!dict_sys_mutex_own());

  if (table->stat_initialized) {
    return;
  }

  dict_stats_upd_option_t opt;

  if (dict_stats_is_persistent_enabled(table)) {
    opt = DICT_STATS_FETCH_ONLY_IF_NOT_IN_MEMORY;
  } else {
    opt = DICT_STATS_RECALC_TRANSIENT;
  }

  dict_stats_update(table, opt);
}
```

**④ 后台线程**（`dict0stats_bg.cc:354-389`）：

```cpp
/** This is the thread for background stats gathering. It pops tables, from
the auto recalc list and proceeds them, eventually recalculating their
statistics. */
void dict_stats_thread() {
  ut_a(!srv_read_only_mode);
  THD *thd = create_internal_thd();

  while (!SHUTTING_DOWN()) {
    /* Wake up periodically even if not signaled. This is
    because we may lose an event - if the below call to
    dict_stats_process_entry_from_recalc_pool() puts the entry back
    in the list, the os_event_set() will be lost by the subsequent
    os_event_reset(). */
    os_event_wait_time(dict_stats_event, MIN_RECALC_INTERVAL);
    ...
    dict_stats_process_entry_from_recalc_pool(thd);

    os_event_reset(dict_stats_event);
  }

  destroy_internal_thd(thd);
}
```

节流与重算点（`dict0stats_bg.cc:50-51`、`:260-321`）：

```cpp
/** Minimum time interval between stats recalc for a given table */
constexpr std::chrono::seconds MIN_RECALC_INTERVAL{10};
```

```cpp
  /* ut_time_monotonic() could be expensive, the current function
  is called once every time a table has been changed more than 10% and
  on a system with lots of small tables, this could become hot. If we
  find out that this is a problem, then the check below could eventually
  be replaced with something else, though a time interval is the natural
  approach. */

  if (std::chrono::steady_clock::now() - table->stats_last_recalc <
      MIN_RECALC_INTERVAL) {
    /* Stats were (re)calculated not long ago. To avoid
    too frequent stats updates we put back the table on
    the auto recalc list and do nothing. */

    dict_stats_recalc_pool_add(table);

  } else {
    dict_stats_update(table, DICT_STATS_RECALC_PERSISTENT);
  }
```

/* 【注】★ 后台线程那段"we may lose an event"注释与 `MIN_RECALC_INTERVAL = 10s`
   是配套的：**与其精确唤醒，不如每 10 秒兜底醒来一次**——丢了信号也不会漏。
   同一张表 10 秒内不重复重算，被塞回队列尾部。 */

### 触发与生命周期

#### 何时重算：10% 判据与后台线程

> **事实纠正**：不存在 `dict_stats_update_if_needed()`；实际是 `row_update_statistics_if_needed()`（`row0mysql.cc:1124-1162`）。

```cpp
counter = table->stat_modified_counter++;        // 后置自增：counter 是自增前的旧值
n_rows = dict_table_get_n_rows(table);           // 注意：n_rows 本身也是估计值

if (dict_stats_is_persistent_enabled(table)) {
  if (counter > n_rows / 10 /* 10% */ && dict_stats_auto_recalc_is_enabled(table)) {
    dict_stats_recalc_pool_add(table);           // ★ 只入队，不在此重算
    table->stat_modified_counter = 0;
  }
  return;                                        // persistent 永不在前台同步重算
}
/* transient：6.25%（16 + n_rows/16）*/
if (counter > 16 + n_rows / 16) {
  dict_stats_update(table, DICT_STATS_RECALC_TRANSIENT);   // ★ 前台同步采样，代价落在用户线程
}
```

三条关键性质：

1. **分母 `n_rows` 本身是估计值**——用一个估计值判断另一个估计值是否过期；
2. **小表陷阱**：`n_rows=5` 时 `n_rows/10 == 0`，第二次 DML 就满足 `counter > 0`；
3. **persistent 表只入队**，真正采样交给后台线程 `dict_stats_thread`，前台 DML 永不被阻塞。

后台线程（`dict0stats_bg.cc:354-389`）：

```cpp
constexpr std::chrono::seconds MIN_RECALC_INTERVAL{10};    // 节流：10 秒
...
os_event_wait_time(dict_stats_event, MIN_RECALC_INTERVAL);  // 无事件也至少 10 秒自醒一次（防丢 event）
dict_stats_process_entry_from_recalc_pool(thd);             // ★ 一次只处理一个表
```

处理时若 `now - stats_last_recalc < MIN_RECALC_INTERVAL` 就把表**塞回队尾**本次不算。

**滞后性根因**：10% 阈值 + 10 秒节流 + 一次一个表 → 繁忙实例上统计可能长时间滞后。

首次打开表时 `dict_stats_init()` 用 `DICT_STATS_FETCH_ONLY_IF_NOT_IN_MEMORY` 从磁盘拉取；若磁盘没有且 `auto_recalc` 开着就现算并写盘。`dict_stats_deinit()` 在最后一次 close 时置 `stat_initialized=false`——**这就是 `FLUSH TABLE` 能刷新统计的机制**。

> ⚠️ 表还开着时 `DICT_STATS_FETCH_ONLY_IF_NOT_IN_MEMORY` 直接 `return`（`dict0stats.cc:2895`）——磁盘上的新统计不会被已打开的表读到。

#### `dict_stats_save`：写回与死锁规避

`dict_stats_save()`（`dict0stats.cc:2187-2355`）用 InnoDB 内建 SQL 解析器执行 DELETE+INSERT：

```cpp
table = dict_stats_snapshot_create(table_orig);   // 影子 dict_table_t，后续不必持表锁
// 表级：独立事务，DELETE 再 INSERT
// 索引级：单独一个后台事务，所有索引的所有 stat_name 一次提交
index_map_t indexes((ut_strcmp_functor()), ...);  // ★ 按索引名排序
for (index = table->first_index(); ...) indexes[index->name] = index;
for (it = indexes.begin(); ...) { ... n_diff_pfx01..NN, n_leaf_pages, size ... }
```

**为什么要按名字排序**：`DROP TABLE` 会一次 `DELETE FROM innodb_index_stats WHERE database_name=.. AND table_name=..` 锁多行；若统计写入顺序与它不一致就死锁。排序保证与 PK 顺序 `(database_name, table_name, index_name, stat_name)` 一致。

`dict_stats_update()` 在 persistent 重算前还会**唤醒 purge**（`dict0stats.cc:2851`）：

```cpp
if (trx_sys->rseg_history_len.load() > 0) srv_wake_purge_thread_if_not_active();
```

---

### 喂给优化器

#### `rec_per_key` 的传递链

```
dict_index_t::stat_n_diff_key_vals[i]  +  dict_table_t::stat_n_rows
        ↓  innodb_rec_per_key()                       ha_innodb.cc:17023
        ↓  KEY::set_records_per_key(j, rec_per_key)   ha_innodb.cc:17457（info_low 的 HA_STATUS_CONST 段）
        ↓  KEY::records_per_key(j)                    sql/key.h:237（优先浮点版 rec_per_key_float）
        ↓  sql_planner.cc best_access_path 的 fanout 估算 / opt_statistics.cc
```

`innodb_rec_per_key()` 核心：

```cpp
n_diff = index->stat_n_diff_key_vals[i];
if (n_diff == 0) rec_per_key = records;
else if (srv_innodb_stats_method == SRV_STATS_NULLS_IGNORED) { ... n_null = records - n_non_null; ... }
else rec_per_key = (rec_per_key_t)records / n_diff;     // ★ 核心公式
if (rec_per_key < 1.0) rec_per_key = 1.0;               // 下限
```

`info_low()` 里还有两处容易踩坑的细节：

```cpp
// ① 优化器永不看到 0 行
if (n_rows == 0 && !(flag & HA_STATUS_TIME) && ...) n_rows++;

// ② legacy 整型数组被 /2（"Since MySQL seems to favor table scans too much..."）
rec_per_key_int = static_cast<ulong>(innodb_rec_per_key(index, j, stats.records));
rec_per_key_int = rec_per_key_int / 2;
key->rec_per_key[j] = rec_per_key_int;
```

实际生效的是**浮点版**（`records_per_key()` 优先读它），上式只是 legacy fallback。

#### index dive 与 statistics 模式的切换

`records_in_range`（`ha_innodb.cc:16694`）→ `btr_estimate_n_rows_in_range_low()`：两次下潜记录 path1/path2，自顶向下比对；跨多页时调 `btr_estimate_n_rows_in_range_on_level()`，**最多读 10 页**（`N_PAGES_READ_LIMIT`）然后外推，并对高树 ×2 修正、被 `table_n_rows/2` 上限裁剪；并发导致树变化时重试 4 次后**返回常数 10**。最后 `records_in_range` 把 0 改成 1（避免优化器直接返回 Empty set）。

优化器侧的切换（`handler.cc:6266-6279`）：

```cpp
if ((range.range_flag & UNIQUE_RANGE) && !(range.range_flag & NULL_RANGE))
  rows = 1;                                              // 唯一键：最多一行
else if (range.range_flag & SKIP_RECORDS_IN_RANGE && ...) {
  rows = table->key_info[keyno].records_per_key(keyparts_used - 1);   // ★ 用统计，零 I/O
} else {
  rows = this->records_in_range(keyno, min_endp, max_endp);           // ★ index dive
}
```

`SKIP_RECORDS_IN_RANGE` 由 `eq_ranges_exceeds_limit(tree, &range_count, thd->variables.eq_range_index_dive_limit)` 决定——**默认 200**，超过就用统计。

---

## 相关的系统变量/状态变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `innodb_stats_persistent` | **ON** | 全局默认；可被表级 `STATS_PERSISTENT` 覆盖 |
| `innodb_stats_persistent_sample_pages` | **20** | 持久化采样叶子页数；表级 `STATS_SAMPLE_PAGES` 优先 |
| `innodb_stats_transient_sample_pages` | **8** | 仅 transient 模式 |
| `innodb_stats_auto_recalc` | **ON** | 仅 persistent 表生效（10% 判据） |
| `innodb_stats_include_delete_marked` | **OFF** | 只影响 persistent 采样；**transient 无效** |
| `innodb_stats_method` | `nulls_equal` | `nulls_equal`/`nulls_unequal`/`nulls_ignored` |
| `innodb_stats_on_metadata` | **OFF** | `SHOW INDEX`/`SHOW TABLE STATUS` 是否触发 transient 重算 |
| `eq_range_index_dive_limit` | **200** | 等值 range 超限时用 `records_per_key` 代替 dive（`0` = 永远 dive） |
| `information_schema_stats_expiry` | 86400（24h） | `I_S`/`SHOW` 统计缓存的过期时间 |

表级覆盖：`CREATE/ALTER TABLE ... STATS_PERSISTENT=n | STATS_AUTO_RECALC=n | STATS_SAMPLE_PAGES=n`。

---

### 注册原文（`storage/innobase/handler/ha_innodb.cc`；`MYSQL_SYSVAR_*` 自动加 `innodb_` 前缀）

```cpp
// ha_innodb.cc:22203-22208
static MYSQL_SYSVAR_ULONGLONG(
    stats_transient_sample_pages, srv_stats_transient_sample_pages,
    PLUGIN_VAR_OPCMDARG,
    "The number of leaf index pages to sample when calculating transient"
    " statistics (if persistent statistics are not used, default 8)",
    nullptr, nullptr, 8, 1, ~0ULL, 0);

// ha_innodb.cc:22210-22214
static MYSQL_SYSVAR_BOOL(
    stats_persistent, srv_stats_persistent, PLUGIN_VAR_OPCMDARG,
    "InnoDB persistent statistics enabled for all tables unless overridden"
    " at table level",
    nullptr, nullptr, true);

// ha_innodb.cc:22216-22222
static MYSQL_SYSVAR_BOOL(
    stats_auto_recalc, srv_stats_auto_recalc, PLUGIN_VAR_OPCMDARG,
    "InnoDB automatic recalculation of persistent statistics enabled for all"
    " tables unless overridden at table level (automatic recalculation is only"
    " done when InnoDB decides that the table has changed too much and needs a"
    " new statistics)",
    nullptr, nullptr, true);

// ha_innodb.cc:22224-22229
static MYSQL_SYSVAR_ULONGLONG(
    stats_persistent_sample_pages, srv_stats_persistent_sample_pages,
    PLUGIN_VAR_OPCMDARG,
    "The number of leaf index pages to sample when calculating persistent"
    " statistics (by ANALYZE, default 20)",
    nullptr, nullptr, 20, 1, ~0ULL, 0);

// ha_innodb.cc:21999-22003
static MYSQL_SYSVAR_BOOL(
    stats_include_delete_marked, srv_stats_include_delete_marked,
    PLUGIN_VAR_OPCMDARG,
    "Include delete marked records when calculating persistent statistics",
    nullptr, nullptr, false);

// ha_innodb.cc:22196-22201
static MYSQL_SYSVAR_BOOL(
    stats_on_metadata, innobase_stats_on_metadata, PLUGIN_VAR_OPCMDARG,
    "Enable statistics gathering for metadata commands such as"
    " SHOW TABLE STATUS for tables that use transient statistics (off by "
    "default)",
    nullptr, nullptr, false);

// ha_innodb.cc:22976-22981
static MYSQL_SYSVAR_ENUM(
    stats_method, srv_innodb_stats_method, PLUGIN_VAR_RQCMDARG,
    "Specifies how InnoDB index statistics collection code should"
    " treat NULLs. Possible values are NULLS_EQUAL (default),"
    " NULLS_UNEQUAL and NULLS_IGNORED",
    nullptr, nullptr, SRV_STATS_NULLS_EQUAL, &innodb_stats_method_typelib);
```

名字表（`ha_innodb.cc:462-472`）：

```cpp
/** Possible values for system variable "innodb_stats_method". The values
... "myisam_stats_method"(see "myisam_stats_method_names"), for better usability */
static const char *innodb_stats_method_names[] = {
    "nulls_equal", "nulls_unequal", "nulls_ignored", NullS};

/** Used to define an enumerate type of the system variable innodb_stats_method.
This is the same as "myisam_stats_method_typelib" */
static TYPELIB innodb_stats_method_typelib = {
    array_elements(innodb_stats_method_names) - 1,
    "innodb_stats_method_typelib", innodb_stats_method_names, nullptr};
```

/* 【注】① 全部都是 `PLUGIN_VAR_OPCMDARG`——**都可动态改**（`stats_method` 是 `RQCMDARG`
   需命令行/配置，但 SET GLOBAL 亦可行）；② ★ `innodb_stats_traditional` 与
   `innodb_stats_fetch_retry_count` **在本树都不存在**（全仓 0 命中）——网上常见说法过时了。 */

---

## Misc

### 统计项总表

#### 内存里的统计项（`dict0mem.h:1213-1236`）

```cpp
  /*----------------------*/
  /** Statistics for query optimization */
  /** @{ */
  /** approximate number of different key values for this index, for each
  n-column prefix where 1 <= n <= dict_get_n_unique(index) (the array is
  indexed from 0 to n_uniq-1); we periodically calculate new estimates */
  uint64_t *stat_n_diff_key_vals;

  /** number of pages that were sampled  to calculate each of
  stat_n_diff_key_vals[], e.g. stat_n_sample_sizes[3] pages were sampled to get
  the number stat_n_diff_key_vals[3]. */
  uint64_t *stat_n_sample_sizes;

  /* approximate number of non-null key values for this index, for each column
  where 1 <= n <= dict_get_n_unique(index) (the array is indexed from 0 to
  n_uniq-1); This is used when innodb_stats_method is "nulls_ignored". */
  uint64_t *stat_n_non_null_key_vals;

  /** approximate index size in database pages */
  ulint stat_index_size;
  /** approximate number of leaf pages in the index tree */
  ulint stat_n_leaf_pages;
  /** @} */
```

表级（`dict0mem.h:2239-2305`，节选）：

```cpp
  /** true if statistics have been calculated the first time after
  database startup or table creation. */
  unsigned stat_initialized : 1;

  /** Timestamp of last recalc of the stats. */
  std::chrono::steady_clock::time_point stats_last_recalc;
  ...
  /** Indicates whether the table uses persistent stats or not. See
  DICT_STATS_PERSISTENT_ON and DICT_STATS_PERSISTENT_OFF. */
  uint32_t stat_persistent;
  ...
  /** Indicates whether the table uses automatic recalc for persistent
  stats or not. See DICT_STATS_AUTO_RECALC_ON and
  DICT_STATS_AUTO_RECALC_OFF. */
  uint32_t stats_auto_recalc;

  /** The number of pages to sample for this table during persistent
  stats estimation. If this is 0, then the value of the global
  srv_stats_persistent_sample_pages will be used instead. */
  ulint stats_sample_pages;

  /** Approximate number of rows in the table. We periodically calculate
  new estimates. */
  uint64_t stat_n_rows;
  ...
  /** How many rows are modified since last stats recalc. When a row is
  inserted, updated, or deleted, we add 1 to this number; we calculate
  new estimates for the table and the indexes if the table has changed
  too much, see row_update_statistics_if_needed(). The counter is reset
  to zero at statistics calculation. This counter is not protected by
  any latch, because this is only used for heuristics. */
  uint64_t stat_modified_counter;
```

/* 【注】★ `stat_modified_counter` 那条注释是**根因 #6 的逐字证据**：
   "not protected by any latch, because this is only used for heuristics"——
   无锁累加、回滚不回退，是**有意的**取舍。 */

#### 对照表：内存项 ↔ 落盘 `stat_name`

| 统计项 | 声明 | 落盘 `stat_name` | 列 |
|---|---|---|---|
| `stat_n_diff_key_vals[]` | `dict0mem.h:1216` | `n_diff_pfx%02lu`（`dict0stats.cc:2303`） | `stat_value` |
| `stat_n_sample_sizes[]` | `dict0mem.h:1221` | — | `sample_size` |
| `stat_n_non_null_key_vals[]` | `dict0mem.h:1226` | **不落盘**（`dict0stats.cc:2660` 置 0） | — |
| `stat_index_size` | `dict0mem.h:1231` | `"size"`（`dict0stats.cc:2335`） | `stat_value` |
| `stat_n_leaf_pages` | `dict0mem.h:1234` | `"n_leaf_pages"`（`dict0stats.cc:2326`） | `stat_value` |
| 表 `stat_n_rows` | `dict0mem.h:2286` | — | `innodb_table_stats.n_rows` |

生成 `stat_name` 的那行：

```cpp
      snprintf(stat_name, sizeof(stat_name), "n_diff_pfx%02" ULINTPFS, i + 1);
```

#### 两张系统表的 DD 定义（`ha_innodb.cc:12979-13023`）

```cpp
  dd::Object_table *innodb_table_stats =
      dd::Object_table::create_object_table();
  innodb_table_stats->set_hidden(false);
  def = innodb_table_stats->target_table_definition();
  def->set_table_name("innodb_table_stats");
  def->add_field(0, "database_name", db_field.c_str());
  def->add_field(1, "table_name", table_field.c_str());
  def->add_field(2, "last_update",
                 "last_update TIMESTAMP NOT NULL \n"
                 "  DEFAULT CURRENT_TIMESTAMP \n"
                 "  ON UPDATE CURRENT_TIMESTAMP");
  def->add_field(3, "n_rows", "n_rows BIGINT UNSIGNED NOT NULL");
  def->add_field(4, "clustered_index_size",
                 "clustered_index_size BIGINT UNSIGNED NOT NULL");
  def->add_field(5, "sum_of_other_index_sizes",
                 "sum_of_other_index_sizes BIGINT UNSIGNED NOT NULL");
  def->add_index(0, "index_pk", "PRIMARY KEY (database_name, table_name)");
  /* Options and tablespace are set at the SQL layer. */

  dd::Object_table *innodb_index_stats =
      dd::Object_table::create_object_table();
  innodb_index_stats->set_hidden(false);
  def = innodb_index_stats->target_table_definition();
  def->set_table_name("innodb_index_stats");
  def->add_field(0, "database_name", db_field.c_str());
  def->add_field(1, "table_name", table_field.c_str());
  def->add_field(2, "index_name", "index_name VARCHAR(64) NOT NULL");
  def->add_field(3, "last_update",
                 "last_update TIMESTAMP NOT NULL"
                 "  DEFAULT CURRENT_TIMESTAMP"
                 "  ON UPDATE CURRENT_TIMESTAMP");
  /*
          There are at least: stat_name='size'
                  stat_name='n_leaf_pages'
                  stat_name='n_diff_pfx%'
  */
  def->add_field(4, "stat_name", "stat_name VARCHAR(64) NOT NULL");
  def->add_field(5, "stat_value", "stat_value BIGINT UNSIGNED NOT NULL");
  def->add_field(6, "sample_size", "sample_size BIGINT UNSIGNED");
  def->add_field(7, "stat_description",
                 "stat_description VARCHAR(1024) NOT NULL");
  def->add_index(0, "index_pk",
                 "PRIMARY KEY (database_name, table_name, "
                 "index_name, stat_name)");
```

/* 【注】① 两张表**都是非隐藏的**（`set_hidden(false)`），所以可以直接 `SELECT` 甚至 `UPDATE`——
   这就是"手动改统计"能生效的原因（回读时那条注释还专门提了 `the user must have UPDATEd
   the table manually and SET sample_size = NULL`）；② `innodb_index_stats` 的主键是
   **(db, table, index, stat_name)**——这个顺序正是 `dict_stats_save()` 里为**防死锁**而
   强制排序的依据（见下）。 */

#### 写回与防死锁（`dict_stats_save()`，`dict0stats.cc:2180-2355`，节选）

```cpp
  /* Below we do all the modifications in innodb_index_stats in a single
  transaction for performance reasons. Modifying more than one row in a
  single transaction may deadlock with other transactions if they
  lock the rows in different order. Other transaction could be for
  example when we DROP a table and do
  DELETE FROM innodb_index_stats WHERE database_name = '...'
  AND table_name = '...'; which will affect more than one row. To
  prevent deadlocks we always lock the rows in the same order - the
  order of the PK, which is (database_name, table_name, index_name,
  stat_name). This is why below we sort the indexes by name and then
  for each index, do the mods ordered by stat_name. */

  for (index = table->first_index(); index != nullptr; index = index->next()) {
    indexes[index->name] = index;
  }

  index_map_t::const_iterator it;

  for (it = indexes.begin(); it != indexes.end(); ++it) {
    index = it->second;
    ...
    for (ulint i = 0; i < index->n_uniq; i++) {
      char stat_name[16];
      char stat_description[1024];
      ...
      snprintf(stat_name, sizeof(stat_name), "n_diff_pfx%02" ULINTPFS, i + 1);

      /* craft a string that contains the column names */
      snprintf(stat_description, sizeof(stat_description), "%s",
               index->fields[0].name());
      for (j = 1; j <= i; j++) {
        ...
      }

      ret = dict_stats_save_index_stat(
          index, now, stat_name, index->stat_n_diff_key_vals[i],
          &index->stat_n_sample_sizes[i], stat_description, trx);
```

/* 【注】★ 这段是"批量 DML 防死锁"的教科书写法：**预先按主键顺序排序**再逐条改。
   `indexes` 是一个 `std::map`（按键名排序），`stat_name` 内层循环也是从 `01` 递增。 */

读回时 `stat_name` → 成员（`dict0stats.cc:2578-2662`）：

```cpp
#define PFX "n_diff_pfx"
#define PFX_LEN 10

  if (stat_name_len == 4 /* strlen("size") */
      && native_strncasecmp("size", stat_name, stat_name_len) == 0) {
    index->stat_index_size = (ulint)stat_value;
    arg->stats_were_modified = true;
  } else if (stat_name_len == 12 /* strlen("n_leaf_pages") */
             && native_strncasecmp("n_leaf_pages", stat_name, stat_name_len) ==
                    0) {
    index->stat_n_leaf_pages = (ulint)stat_value;
    arg->stats_were_modified = true;
  } else if (stat_name_len > PFX_LEN /* e.g. stat_name=="n_diff_pfx01" */
             && native_strncasecmp(PFX, stat_name, PFX_LEN) == 0) {
    ...
    /* extract 12 from "n_diff_pfx12..." into n_pfx
    note that stat_name does not have a terminating '\0' */
    n_pfx = (num_ptr[0] - '0') * 10 + (num_ptr[1] - '0');
    ...
    index->stat_n_diff_key_vals[n_pfx - 1] = stat_value;

    if (sample_size != UINT64_UNDEFINED) {
      index->stat_n_sample_sizes[n_pfx - 1] = sample_size;
    } else {
      /* hmm, strange... the user must have UPDATEd the
      table manually and SET sample_size = NULL */
      index->stat_n_sample_sizes[n_pfx - 1] = 0;
    }

    index->stat_n_non_null_key_vals[n_pfx - 1] = 0;
```

/* 【注】★ 最后一行 `stat_n_non_null_key_vals[n_pfx - 1] = 0;` 就是**根因 #13 的逐字证据**：
   persistent 模式下该数组**读回来一律是 0**，于是 `nulls_ignored` 在计算
   `rec_per_key` 时会退化成 `rec_per_key = 1.0`。 */

| 统计项 | 计算方法 | 持久化 | 影响谁 |
|---|---|---|---|
| `stat_n_leaf_pages` | `btr_get_size(BTR_N_LEAF_PAGES)` —— **精确** | `n_leaf_pages` | 外推基数、缓存比例 |
| `stat_index_size` | `btr_get_size(BTR_TOTAL_SIZE)` —— **精确** | `size` | 索引空间估算 |
| `stat_n_diff_key_vals[n]` | 分层采样 + REF01 外推 / 随机页 + 补偿 | `n_diff_pfxNN` | **`rec_per_key` → 优化器选择率** |
| `stat_n_sample_sizes[n]` | 实际下潜页数 | `sample_size` | 仅可观测 |
| `stat_n_non_null_key_vals[n]` | 仅 transient + `nulls_ignored` | **不落盘** | `rec_per_key` 的 nulls_ignored 分支 |
| `stat_n_rows` | = 聚簇索引 `stat_n_diff_key_vals[n_uniq-1]` | `n_rows` | `stats.records` → 全表扫描代价 |

### 为什么索引基数会漂移：源码级根因

16 条根因不是散点，按**偏差产生的机制**分四类。它们会**叠加**——同一个查询的基数偏差往往同时命中 3~4 条，这才是"漂移"的全貌。

#### A. 采样本身的统计误差（估计量天然有偏）

采样就是"用 20 页推断百万页"。以下四条都在放大这个偏差：

| # | 根因 | 证据 |
|---|---|---|
| 1 | 采样规模极小（20 页 / 8 页）——百万页表的采样率约 2e-5 | `srv_stats_persistent_sample_pages=20` |
| 2 | 外推假设 `R`（LA 层与叶子层不同值数之比）两层相同——**键分布倾斜时崩塌** | `dict_stats_index_set_n_diff` 注释 "we assume this ratio is the same" |
| 3 | "一页的平均不同值数代表全表"——页间密度方差被放大 N 倍 | 同上 |
| 16 | "boring record"：整页同键的叶子页假定 `n_diff==1`，页分裂后可能低估 | `dict0stats.cc` |

★ **量级直觉**：偏差 ∝ 页间密度差异 × (总页数 / 采样页数)。**索引越倾斜（状态列、租户 id、时间前缀），偏差越大**——这正是低基数列上优化器最容易选错访问方法的原因。**怎么验证**：`ANALYZE TABLE` 前后对比 `mysql.innodb_index_stats` 的 `n_diff_pfxNN`，波动幅度就是这几条的直接体现。

#### B. 估计值的误差传递（一个估计值当另一个的分子）

| # | 根因 | 证据 |
|---|---|---|
| 5 | `stat_n_rows` 本身就是估计值，却作为 `rec_per_key` 的**分子** | `dict_stats_update_transient` |
| 12 | `stat_n_rows` 与 `n_diff` 可能算于**不同时刻**，且 `HA_STATUS_NO_LOCK` 下不持锁读 | `ha_innodb.cc` 注释 "This is acceptable" |
| 14 | range 估计被 `table_n_rows/2` 裁剪，而 `table_n_rows` 又是估计值 → 误差传递 | `btr0cur.cc` |

★ 这一类最隐蔽：每个环节单独看都"可接受"，但误差会沿 **`n_rows → rec_per_key → range 估计 → 代价`** 逐级放大，终点是 join 顺序选错。

#### C. 并发与时序（统计永远滞后于数据）

| # | 根因 | 证据 |
|---|---|---|
| 6 | `stat_modified_counter` 无锁累加、事务**回滚不回滚**计数 | `dict0mem.h` |
| 8 | 后台重算 10 秒节流 + 一次只处理一个表 | `dict0stats_bg.cc` |
| 9 | 树变化或锁等待时**静默放弃**，未算完的前缀保留旧值 | `dict0stats.cc` |
| 10 | 锁竞争使采样页数**减半重试** → 系统性偏低 | `dict0stats.cc` |
| 11 | delete-marked 默认排除：DELETE 后、purge 前统计不一致 | `dict0stats.cc` |

★ 第 10 条的方向性很重要：它不是随机误差，而是**单向偏低**（重试时采样更少 → 低估区分度 → 优化器低估索引价值）。

#### D. 机制性退化与兜底常数（估算失败时返回"兜底值"）

| # | 根因 | 证据 |
|---|---|---|
| 4 | transient 的 `add_on` 是拍脑袋常数 | `btr0cur.cc` |
| 7 | 10% 重算阈值 + `n_rows` 是估计值；小表 `n_rows/10==0` 会频繁触发重算 | `row0mysql.cc` |
| 13 | persistent **不落盘** `stat_n_non_null_key_vals` → `nulls_ignored` 退化成 `rec_per_key=1.0` | `dict0stats.cc` |
| 15 | 并发下 `records_in_range` 重试 4 次后返回常数 **10** | `btr0cur.cc` |

★ **第 13 与第 15 是最危险的两条**：它们不是"偏一点"，而是直接返回**极端值**——`rec_per_key=1.0` 让优化器以为该索引每行唯一（代价极低），`records_in_range=10` 是彻底脱离数据的兜底。**排查口诀**：EXPLAIN 的 rows 出现 1 或 10 这种"整得可疑"的值，优先怀疑这两条（其次是第 14 条的 `/2` 裁剪）。

#### 上面 16 条里几条最"硬"的源码

**根因 #2/#3 —— 外推假设（算法自述的最后一句）**：见上文「采样算法的自述」里
`we assume this ratio is the same on the leaf level`。

**根因 #13 —— `nulls_ignored` 退化成 `rec_per_key = 1.0`**（`ha_innodb.cc:17034-17098`）：

```cpp
rec_per_key_t innodb_rec_per_key(const dict_index_t *index, ulint i,
                                 ha_rows records) {
  rec_per_key_t rec_per_key;
  uint64_t n_diff;

  ut_a(index->table->stat_initialized);
  ...
  if (records == 0) {
    /* "Records per key" is meaningless for empty tables.
    Return 1.0 because that is most convenient to the Optimizer. */
    return (1.0);
  }

  n_diff = index->stat_n_diff_key_vals[i];

  if (n_diff == 0) {
    rec_per_key = static_cast<rec_per_key_t>(records);
  } else if (srv_innodb_stats_method == SRV_STATS_NULLS_IGNORED) {
    uint64_t n_null;
    uint64_t n_non_null;

    n_non_null = index->stat_n_non_null_key_vals[i];

    /* In theory, index->stat_n_non_null_key_vals[i]
    should always be less than the number of records.
    Since this is statistics value, the value could
    have slight discrepancy. But we will make sure
    the number of null values is not a negative number. */
    if (records < n_non_null) {
      n_null = 0;
    } else {
      n_null = records - n_non_null;
    }

    /* If the number of NULL values is the same as or
    large than that of the distinct values, we could
    consider that the table consists mostly of NULL value.
    Set rec_per_key to 1. */
    if (n_diff <= n_null) {
      rec_per_key = 1.0;
    } else {
      ...
    }
  } else {
    ...
    rec_per_key = static_cast<rec_per_key_t>(records) / n_diff;
  }

  if (rec_per_key < 1.0) {
    /* Values below 1.0 are meaningless and must be due to the
    stats being imprecise. */
    rec_per_key = 1.0;
  }

  return (rec_per_key);
}
```

/* 【注】★ `n_non_null` 读回来是 0（persistent 不落盘它）⇒ `n_null = records`
   ⇒ `n_diff <= n_null` ⇒ **`rec_per_key = 1.0`**。优化器会认为这个索引
   "每个键值唯一"，代价被严重低估。这就是 `#13` 的完整链条。 */

**根因 #12 —— 两个估计值算于不同时刻**（`ha_innodb.cc:17432-17445`，逐字注释）：

```cpp
        /* innodb_rec_per_key() will use
        index->stat_n_diff_key_vals[] and the value we
        pass index->table->stat_n_rows. Both are
        calculated by ANALYZE and by the background
        stats gathering thread (which kicks in when too
        much of the table has been changed). In
        addition table->stat_n_rows is adjusted with
        each DML (e.g. ++ on row insert). Those
        adjustments are not MVCC'ed and not even
        reversed on rollback. So,
        index->stat_n_diff_key_vals[] and
        index->table->stat_n_rows could have been
        calculated at different time. This is
        acceptable. */
```

/* 【注】★ "**not MVCC'ed and not even reversed on rollback**" ——
   `stat_n_rows` 的 DML 增减**既不 MVCC 也不随回滚回退**，这是官方承认的取舍。 */

同一处的另一条——**为什么要把 `rec_per_key` 除以 2**：

```cpp
        ulong rec_per_key_int = static_cast<ulong>(
            innodb_rec_per_key(index, (ulint)j, stats.records));

        /* Since MySQL seems to favor table scans
        too much over index searches, we pretend
        index selectivity is 2 times better than
        our estimate: */

        rec_per_key_int = rec_per_key_int / 2;
```

/* 【注】★ 一个**有意注入的偏差**：因为优化器"似乎过于偏爱全表扫描"，所以人为把
   索引选择性说好 2 倍。这条解释了为什么 EXPLAIN 的 rows 常常比实际偏小。
   （后面 `if (rec_per_key_int == 0) rec_per_key_int = 1;` 保证不为 0。） */

**根因 #14 —— range 估计被 `table_n_rows / 2` 裁剪**（`btr0cur.cc:5417-5430`）：

```cpp
      /* Do not estimate the number of rows in the range
      to over 1 / 2 of the estimated rows in the whole
      table */

      if (n_rows > table_n_rows / 2 && !is_n_rows_exact) {
        n_rows = table_n_rows / 2;

        /* If there are just 0 or 1 rows in the table,
        then we estimate all rows are in the range */

        if (n_rows == 0) {
          n_rows = table_n_rows;
        }
      }
```

**根因 #15 —— 重试 4 次后返回常数 10**（`btr0cur.cc:5179-5225`、`:5440-5452`）：

```cpp
/** If the tree gets changed too much between the two dives for the left
and right boundary then btr_estimate_n_rows_in_range_low() will retry
that many times before giving up and returning the value stored in
rows_in_range_arbitrary_ret_val. */
static const unsigned rows_in_range_max_retries = 4;

/** We pretend that a range has that many records if the tree keeps changing
for rows_in_range_max_retries retries while we try to estimate the records
in a given range. */
static const int64_t rows_in_range_arbitrary_ret_val = 10;
```

```cpp
      if (slot1->page_no != slot2->page_no ||
          slot1->page_level != slot2->page_level) {
        /* If the tree keeps changing even after a
        few attempts, then just return some arbitrary
        number. */
        if (nth_attempt >= rows_in_range_max_retries) {
          return (rows_in_range_arbitrary_ret_val);
        }
```

**根因 #4 —— "只是估算"的自述 + 最多读 10 页**（`btr0cur.cc:5082-5087`、`:5159-5177`）：

```cpp
  /* Do not read more than this number of pages in order not to hurt
  performance with this code which is just an estimation. If we read
  this many pages before reaching slot2->page_no then we estimate the
  average from the pages scanned so far. */

  constexpr uint32_t N_PAGES_READ_LIMIT = 10;
```

```cpp
inexact:

  *is_n_rows_exact = false;

  /* We did interrupt before reaching slot2->page */

  if (n_pages_read > 0) {
    /* The number of pages on this level is
    n_rows_on_prev_level, multiply it by the
    average number of recs per page so far */
    n_rows = n_rows_on_prev_level * n_rows / n_pages_read;
  } else {
    /* The tree changed before we could even
    start with slot1->page_no */
    n_rows = 10;
  }
```

**根因 #10 —— 锁等待时采样页数减半重试**（`dict0stats.cc:1984-2003`）：

```cpp
static void dict_stats_analyze_index(
    dict_index_t *index) /*!< in/out: index to analyze */
{
  uint64_t n_sample_pages = N_SAMPLE_PAGES(index);
  while (n_sample_pages > 0 &&
         !dict_stats_analyze_index_low(n_sample_pages, index)) {
    /* aborted. retrying. */
    ib::warn(ER_IB_MSG_STATS_SAMPLING_TOO_LARGE)
        << "Detected too long lock waiting around " << index->table->name << "."
        << index->name
        << " stats_sample_pages. Retrying with the smaller value "
        << n_sample_pages << ".";

    /* Certain delay is needed for waiters to lock the index next. */
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
  }
}
```

/* 【注】★ 注意循环变量：`n_sample_pages` 在失败时被**改成一半**（在
   `dict_stats_analyze_index_low()` 内部的 `n_sample_pages = data->n_leaf_pages_to_analyze / 2;`），
   所以重试一次采样就少一半——**误差方向是单向偏低**，不是随机抖动。 */

**根因 #9 —— 树变了就放弃，未算完的前缀保留旧值**（`dict0stats.cc:1821-1831`）：

```cpp
    if (root_level != btr_height_get(index, &mtr)) {
      /* Just quit if the tree has changed beyond
      recognition here. The old stats from previous
      runs will remain in the values that we have
      not calculated yet. Initially when the index
      object is created the stats members are given
      some sensible values so leaving them untouched
      here even the first time will not cause us to
      read uninitialized memory later. */
      break;
    }
```

**根因 #11 —— delete-marked 的非确定性**（`dict0stats.cc:921-926`）：

```cpp
    /* Skip delete-marked records on the leaf level. If we
    do not skip them, then ANALYZE quickly after DELETE
    could count them or not (purge may have already wiped
    them away) which brings non-determinism. We skip only
    leaf-level delete marks because delete marks on
    non-leaf level do not make sense. */
```

**外加一条"persistent 判定本身也不原子"**（`dict0stats.ic:72-85`）：

```cpp
  /* Because of the nature of this check (non-locking) it is possible
  that a table becomes:
  * PS-disabled immediately after this function has returned true or
  * PS-enabled immediately after this function has returned false.
  This means that it is possible that we do:
  + dict_stats_update(DICT_STATS_RECALC_PERSISTENT) on a table that has
    just been PS-disabled or
  + dict_stats_update(DICT_STATS_RECALC_TRANSIENT) on a table that has
    just been PS-enabled.
  This is acceptable. ... */
```

### 易混淆点

- **`innodb_stats_method` 对 persistent 采样几乎无效**：`dict_stats_scan_page()` 里 `nulls_unequal` **硬编码 `false`**（dict0stats.cc:1185）；且 `stat_n_non_null_key_vals` 不落盘（fetch 时置 0）→ `nulls_ignored` + persistent 会让 `rec_per_key` 恒为 1.0，反而让优化器以为索引极好。
- **`dict_stats_update_if_needed` / `dict_stats_t` / `dict_stats_update_persistent_for_index` / `innodb_analyze_is_persistent` 在 8.0.39 都不存在**（凭记忆写必错）。
- **`n_rows` 是估出来的**，不是 `COUNT(*)`；`SHOW TABLE STATUS` 的 Rows 同理。
- **`SHOW INDEX` 的 Cardinality 有缓存**：默认最多陈旧 `information_schema_stats_expiry`（24h）；立刻取最新值用 `SET information_schema_stats_expiry=0`。
- **`INNODB_INDEXES` 没有 `N_DIFF_FIELDS` 列**（5.7 的 `INNODB_INDEX_STATS` 已移除），看 `n_diff` 要查 `mysql.innodb_index_stats`。

### 实践建议（对应源码）

1. 单表提高采样：`ALTER TABLE t STATS_SAMPLE_PAGES=200;`（落到 `dict_table_t::stats_sample_pages`，由 `N_SAMPLE_PAGES()` 优先使用）。
2. 大批量 DML 后显式 `ANALYZE TABLE`（且它会先唤醒 purge）。
3. 用 `I_S.INNODB_TABLESTATS.MODIFIED_COUNTER / NUM_ROWS` 判断统计新鲜度。
4. 怀疑采样被降级时看 error log 的 `ER_IB_MSG_STATS_SAMPLING_TOO_LARGE`。
5. range 计划长期偏：调 `eq_range_index_dive_limit`（0 = 永远 dive）。

### 可观测入口

| 入口 | 数据来源 |
|---|---|
| `SHOW INDEX` 的 `Cardinality` | `stats.records / KEY::records_per_key(j)` ≈ `stat_n_diff_key_vals[j]`（经 `INTERNAL_INDEX_COLUMN_CARDINALITY` + 缓存） |
| `mysql.innodb_index_stats` | 权威：`n_diff_pfxNN` / `n_leaf_pages` / `size` + `sample_size` |
| `I_S.INNODB_TABLESTATS` | `NUM_ROWS`、`CLUST_INDEX_SIZE`（页）、`OTHER_INDEX_SIZE`（页）、**`MODIFIED_COUNTER`** |
| `I_S.INNODB_INDEXES` | 无统计列（只有 `TYPE`/`N_FIELDS`/`PAGE_NO`/`MERGE_THRESHOLD`）；访问需 PROCESS 权限 |

---

## 参考

**官方文档**
- *MySQL 8.0 Reference Manual → 17.8.10.1 Configuring Persistent Optimizer Statistics Parameters*
- *MySQL 8.0 Reference Manual → 17.8.10.2 Configuring Non-Persistent Optimizer Statistics Parameters*
- *MySQL 8.0 Reference Manual → 13.7.3.1 ANALYZE TABLE Statement*

**论文**
- Selinger, P. et al. *Access Path Selection in a Relational Database Management System*. SIGMOD, 1979.（用统计驱动访问路径选择的经典）

**相关文档**
- 行数估算的 B-tree 搜索路径：[`btr.md`](btr.md)
- 索引类型与 `n_uniq` 粒度：[`types.md`](types.md)
- 索引访问优化（ICP/MRR 依赖的 `rec_per_key`）：[`access.md`](access.md)
- 优化器代价与访问路径：[`../server/query/07_optimize/`](../server/query/07_optimize/)
- 索引 DDL 与可观测：[`operations.md`](operations.md)
