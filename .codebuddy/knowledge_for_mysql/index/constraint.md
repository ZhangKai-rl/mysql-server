# 索引与约束：唯一性检查与外键

> 基于 MySQL 8.0.39 源码。本篇讲 **索引承载的约束语义**：`PRIMARY`/`UNIQUE` 的唯一性是怎么被检查出来的，外键为什么必须有索引、检查与级联怎么发生。
>
> **边界**：索引类型与存储结构见 [`types.md`](types.md)；B-tree 的插入与分裂见 [`btr.md`](btr.md)；行锁/间隙锁的完整语义见 [`../infra/lock/transactional/innodb_trx_lock.md`](../infra/lock/transactional/innodb_trx_lock.md)；change buffer 的缓存规则见 [`ibuf.md`](ibuf.md)。本篇只讲"约束是怎么靠索引实现的"。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - 主线与基础构件
    - [`n_uniq`：唯一性检查的粒度](#n_uniq唯一性检查的粒度)
  - 唯一性：重复检测链路
    - [聚簇索引：`row_ins_duplicate_error_in_clust`](#聚簇索引row_ins_duplicate_error_in_clust)
    - [二级唯一索引：`row_ins_scan_sec_index_for_duplicate`](#二级唯一索引row_ins_scan_sec_index_for_duplicate)
    - [NULL 语义：为什么唯一索引允许多个 NULL](#null-语义为什么唯一索引允许多个-null)
    - [在线 DDL 期间的唯一性放宽](#在线-ddl-期间的唯一性放宽)
  - 外键：依赖索引的约束
    - [`dict_foreign_t`：只有两个索引指针](#dict_foreign_t只有两个索引指针)
    - [为什么必须有索引 + "自动创建"的真实实现](#为什么必须有索引--自动创建的真实实现)
    - [外键检查链路与加锁](#外键检查链路与加锁)
    - [级联：类型位标志、实现与深度限制](#级联类型位标志实现与深度限制)
    - [外键的已知限制](#外键的已知限制)
- [相关的系统变量/状态变量](#相关的系统变量状态变量)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

索引在 MySQL 里不只是加速结构，它还**承载约束**：

1. **PRIMARY / UNIQUE** —— 约束的**物化**：唯一性不是 B-tree 的固有属性，而是 row 层用"有序性 + 可枚举性"外挂上去的语义；
2. **FOREIGN KEY** —— **依赖索引的约束**：`dict_foreign_t` 自身不存数据，只存两个索引指针；所有外键操作都在这两个索引上做定位。

### 用途

- 保证实体完整性（主键/唯一键不重复）；
- 保证引用完整性（子表外键值必须在父表存在；父表被引用的行不能随意删改，或按规则级联）；
- 顺带提供这些约束检查所需的**访问路径**（没有索引就无法高效检查）。

### 版本演进

| 版本 | 变化 |
|------|------|
| 5.x | `innodb_locks_unsafe_for_binlog` 影响 RC 下的锁与半一致性读 |
| 8.0 | 该变量移除；`unique_checks` / `foreign_key_checks` 仍是会话级开关（默认 on），并**写入 binlog**（从库回放时恢复） |
| 8.0 | 外键支撑索引由 **SQL 解析器**自动生成（`parse_tree_nodes.cc`），InnoDB 侧明确"不隐式建索引" |

---

## 理论基础

### 设计思想与权衡

**1. B-tree 本身没有唯一性概念。** `btr_cur_optimistic_insert`/`pessimistic_insert` 只是把一个 entry 放进有序容器。唯一性是 **row 层**用三个原语"外挂"的：

- `n_uniq`（`dict_index_t::n_uniq`）——唯一性只需比较前 N 个字段；
- `up_match`/`low_match`（`PAGE_CUR_LE` 定位的副产品）——快速判断"候选重复项是否就在游标附近"；
- `cmp_dtuple_rec`——落到真实记录做精确比较。

**2. 必须在插入前检查，不能在插入后。** 因为 `row_ins_clust_index_entry_low` 里紧随重复检测之后就是 `row_ins_must_modify_rec()`：一旦成立就把 INSERT 转成对已有记录的 UPDATE / delete-unmark。若插入前不拦住，插入已存在的 PK 会**静默覆盖或复活旧记录**，而不是报错。

**3. 约束检查必须"看见真实数据"，于是与 change buffer 逻辑互斥。** change buffer 的本质是"我不读页，把操作缓存下来"；唯一性检查必须读页。这条互斥在 `ibuf_should_try` 的 `ignore_sec_unique` 参数上被显式表达（见 [`ibuf.md`](ibuf.md)）。

**4. 外键把"约束"完全绑在索引上。** 子表插入校验、父表删改校验、CASCADE/SET NULL 定位子表行、`ALTER` 判定索引能否删除——全部是在 `foreign_index` / `referenced_index` 上做 `PAGE_CUR_GE` 定位。没有索引，外键在物理上无法实现。

### ★ 为什么外键强制要求索引：两个约束

第 4 条说"没有索引外键无法实现"。拆开看是两个独立的约束：

| 约束 | 说明 |
|---|---|
| **① 定位子表行必须高效** | 父表删改一行时，要找出子表里所有引用它的行做校验/级联。没有索引就是**全表扫描**——删一行父记录要扫一遍子表，级联操作放大成 O(父行数 × 子表行数) |
| **② 锁粒度** | 定位走索引才能只锁**目标记录**（record lock）；全表扫描会锁住扫描路径上的大量记录甚至整个表，把外键约束变成全局串行化 |

★ 所以外键要求的索引不是"优化建议"而是**正确性与并发性的前提**。这也是为什么 InnoDB 在 `dict_foreign_qualify_index` 里要检查五条合格性（列顺序、是否包含全部外键列等）——它要保证这个索引**真的能被用于等值定位**。

★ 补充：被引用方（父表）的列必须是**已有的索引**（通常是主键/唯一键），而引用方（子表）的索引若不存在，InnoDB 会**自动创建**（隐式）——这也是"建外键后多出一个索引"的原因。

### ★ 为什么唯一性判定必须"先加锁"（深化）

理论溯源里引了 Gray & Reuter 的"必须先加锁再判定"。与 [`transaction.md`](transaction.md)「唯一性检查为什么必须加锁」是同一件事的两个视角，这里补充**并发视角的推理**：

```
若不加锁：
  T1 检查 (a=1) 不存在 → 准备插入
  T2 检查 (a=1) 不存在 → 准备插入      ← 两者都"看不见"对方（未提交）
  T1 插入成功并提交
  T2 插入成功并提交                     ← 唯一索引里出现两条 a=1 ✗
```

★ 根因：**快照读看不见其他活跃事务的未提交写入**，而唯一性要求的是"对所有人、在任意时刻都唯一"。所以只能靠锁把"检查 + 插入"变成原子的临界区。

两层锁各管一段：

- **record S 锁**（`LOCK_S`）：让"检查"与"插入"之间不被其他事务插队——RC/RR 都要加；
- **gap / next-key 锁**（RR 特有）：额外锁住"这个间隙不能插入同值"，防止幻读式的唯一性破坏。RC 下 `skip_gap_locks` 跳过这部分——**所以 RC 下唯一性靠 record 锁保证，gap 只防幻读**。

### ★ 为什么唯一性与 change buffer 逻辑互斥（深化）

第 3 条讲了互斥在 `ibuf_should_try` 的 `ignore_sec_unique` 参数上表达。这个互斥的**根源**是两种机制对"页"的相反要求：

| 机制 | 对页的要求 |
|---|---|
| change buffer | **我不读页**——把操作缓存起来，等以后有人读这个页时再合并 |
| 唯一性检查 | **必须读页**——要判断"这个 key 是否已存在"，只能看真实数据 |

★ 所以"唯一索引的插入不能进 change buffer"不是策略选择，而是**逻辑上的不可能**：不读页就无法判重，而缓存插入的前提就是不读页。这也是 change buffer 只服务**非唯一**二级索引的根本原因（见 [`ibuf.md`](ibuf.md)）。

推论：一张有大量唯一二级索引的表，写入路径**完全享受不到 change buffer 的收益**——这是"唯一索引越多、写入越慢"的机制性原因之一。

### 理论溯源

- Codd 的关系完整性约束（实体完整性 / 引用完整性）——索引是这些约束的物理实现手段。
- Gray & Reuter，*Transaction Processing*（1993）：约束检查与隔离级别的关系（为什么必须先加锁再判定，否则并发下会漏判）。
- SQL 标准的 `MATCH SIMPLE` 语义（外键列含 NULL 则不检查）——`row_ins_check_foreign_constraint` 的实现依据。

### ★ 为什么外键强制要求索引：源码依据是"InnoDB 不隐式建索引"

字典结构注释（`storage/innobase/include/dict0mem.h:1717-1726`）——一句话点破：

```cpp
  dict_index_t *foreign_index;       /*!< foreign index; we require that
                                     both tables contain explicitly defined
                                     indexes for the constraint: InnoDB
                                     does not generate new indexes
                                     implicitly */
  dict_index_t *referenced_index;    /*!< referenced index */

  dict_vcol_set *v_cols; /*!< set of virtual columns affected
                         by foreign key constraint. */
```

/* 【注】★ 这条注释就是"外键列必须自己建索引"的官方说法：**InnoDB 不为外键隐式建索引**。 */

查找合格索引（`dict0dict.cc:3354-3399`）——先过滤类型，再交给 `dict_foreign_qualify_index`：

```cpp
/** Tries to find an index whose first fields are the columns in the array,
 in the same order and is not marked for deletion and is not the same
 as types_idx.
 @return matching index, NULL if not found */
dict_index_t *dict_foreign_find_index(
    const dict_table_t *table, /*!< in: table */
    const char **col_names,
    const char **columns, /*!< in: array of column names */
    ulint n_cols,         /*!< in: number of columns */
    const dict_index_t *types_idx,
    bool check_charsets,
    ulint check_null)
{
  const dict_index_t *index;

  ut_ad(dict_sys_mutex_own());

  index = table->first_index();

  while (index != nullptr) {
    if (types_idx != index && !(index->type & DICT_FTS) &&
        !dict_index_is_spatial(index) && !index->to_be_dropped &&
        (!(index->uncommitted &&
           ((index->online_status == ONLINE_INDEX_ABORTED_DROPPED) ||
            (index->online_status == ONLINE_INDEX_ABORTED)))) &&
        dict_foreign_qualify_index(table, col_names, columns, n_cols, index,
                                   types_idx, check_charsets, check_null)) {
      return const_cast<dict_index_t *>(index);
    }

    index = index->next();
  }

  return (nullptr);
}
```

**五条合格性硬规则**（`dict0dict.cc:4766-4830`）：

```cpp
  if (dict_index_get_n_fields(index) < n_cols) {
    return (false);
  }

  for (ulint i = 0; i < n_cols; i++) {
    dict_field_t *field;
    const char *col_name;
    ulint col_no;

    field = index->get_field(i);
    col_no = dict_col_get_no(field->col);

    if (field->prefix_len != 0) {
      /* We do not accept column prefix
      indexes here */
      return (false);
    }

    if (check_null && (field->col->prtype & DATA_NOT_NULL)) {
      return (false);
    }

    col_name = col_names ? col_names[col_no]
                         : (field->col->is_virtual()
                                ? dict_table_get_v_col_name_mysql(table, col_no)
                                : table->get_col_name(col_no));

    if (0 != innobase_strcasecmp(columns[i], col_name)) {
      return (false);
    }

    if (types_idx &&
        !cmp_cols_are_equal(index->get_col(i), types_idx->get_col(i),
                            check_charsets)) {
      return (false);
    }
  }

  return (true);
}
```

/* 【注】★ 五条：① 列数够；② **不接受前缀索引**（`prefix_len != 0` 直接否）；
   ③ `check_null` 且列是 `NOT NULL` → 否（这是 **ON DELETE SET NULL 的校验**）；
   ④ 列名逐个匹配（大小写不敏感）；⑤ 与父表列**类型必须相等**（`cmp_cols_are_equal`）。 */

找不到就报 `DB_CANNOT_ADD_CONSTRAINT`（`dict0dict.cc:3484-3504`，父表侧）：

```cpp
    if (index == nullptr && !(ignore_err & DICT_ERR_IGNORE_FK_NOKEY)) {
      dict_foreign_error_report(ef, for_in_cache,
                                "there is no index in referenced table"
                                " which would contain\n"
                                "the columns as the first columns,"
                                " or the data types in the\n"
                                "referenced table do not match"
                                " the ones in table.");
      ...
      return DB_CANNOT_ADD_CONSTRAINT;
    }
```

★ 注意子表侧才传 `check_null`（`dict0dict.cc:3517-3548`）——**只有 `ON ... SET NULL` 的外键才要求"列可空"**：

```cpp
    index = dict_foreign_find_index(
        for_table, col_names, for_in_cache->foreign_col_names,
        for_in_cache->n_fields, for_in_cache->referenced_index, check_charsets,
        for_in_cache->type & (DICT_FOREIGN_ON_DELETE_SET_NULL |
                              DICT_FOREIGN_ON_UPDATE_SET_NULL));
```

### ★ 为什么唯一性与 change buffer 互斥：判据只有一处

`storage/innobase/include/ibuf0ibuf.ic:114-130`：

```cpp
/** A basic partial test if an insert to the insert buffer could be possible and
 recommended. */
static inline bool ibuf_should_try(
    dict_index_t *index,     /*!< in: index where to insert */
    ulint ignore_sec_unique) /*!< in: if != 0, we should
                             ignore UNIQUE constraint on
                             a secondary index when we
                             decide */
{
  return (innodb_change_buffering != IBUF_USE_NONE && ibuf->max_size != 0 &&
          index->space != dict_sys_t::s_dict_space_id &&
          !index->is_clustered() && !dict_index_is_spatial(index) &&
          !dict_index_has_desc(index) &&
          index->table->quiesce == QUIESCE_NONE &&
          (ignore_sec_unique || !dict_index_is_unique(index)) &&
          srv_force_recovery < SRV_FORCE_NO_IBUF_MERGE);
}
```

/* 【注】★ 互斥的原因是**逻辑上的**：唯一性检查需要"读一遍索引确认没有重复"，
   而 change buffer 的全部意义就是**不读页**（推迟到 merge 时才读）。两者不可兼得。
   代码里对应 `(ignore_sec_unique || !dict_index_is_unique(index))` 这一项。 */

调用点（`btr0cur.cc:1061-1071`）——`ignore_sec_unique` 就是 `btr_op != BTR_INSERT_OP`：

```cpp
  } else if (latch_mode <= BTR_MODIFY_LEAF) {
    rw_latch = latch_mode;

    if (btr_op != BTR_NO_OP &&
        ibuf_should_try(index, btr_op != BTR_INSERT_OP)) {
      /* Try to buffer the operation if the leaf
      page is not in the buffer pool. */

      fetch = btr_op == BTR_DELETE_OP ? Page_fetch::IF_IN_POOL_OR_WATCH
                                      : Page_fetch::IF_IN_POOL;
    }
  }
```

/* 【注】★ 这里有个容易被忽略的点：**删除操作（purge）可以进 change buffer 缓存唯一索引**，
   因为它不需要做唯一性检查——`ignore_sec_unique = (btr_op != BTR_INSERT_OP)` 对 DELETE 为真。
   所以"唯一索引不能缓存"只针对 **insert**。 */

进入 ibuf 的断言（`ibuf0ibuf.cc:3297-3300`）——**只有"非聚簇"一条，不再判唯一**：

```cpp
  ut_ad(dtuple_check_typed(entry));
  ut_ad(!fsp_is_system_temporary(page_id.space()));

  ut_a(!index->is_clustered());
```

/* 【注】★ 说明唯一性的判据**只在 `ibuf_should_try()` 一处**，`ibuf_insert()` 本身不再重复检查。 */

### 算法与数据结构

- 唯一性检查 = B-tree 定位（O(log n)）+ 沿叶子链扫描同键记录（O(k)，k = 同键记录数，受 MVCC 版本数影响）；
- 外键检查 = 一次 `PAGE_CUR_GE` 定位 + 一次比较；
- 关键结构：`dict_index_t::n_uniq`、`dict_foreign_t`（两个 `dict_index_t*`）、`btr_cur_t::up_match/low_match`。

---

## 核心实现

### 主线与基础构件

#### `n_uniq`：唯一性检查的粒度

```cpp
// storage/innobase/dict/dict0dict.cc:3241-3245（二级索引构建时）
if (dict_index_is_unique(index)) {
  new_index->n_uniq = index->n_fields;      // 唯一：只算用户声明的键字段
} else {
  new_index->n_uniq = new_index->n_def;     // 非唯一：键列 + 追加的主键列
}
```

`n_uniq` 决定：
- 比较器只比前 `n_uniq` 个字段（`dtuple_set_n_fields_cmp(entry, n_unique)`）；
- node pointer 只带 `n_uniq` 个字段 + 4 字节页号；
- 重复判定的门槛（`low_match/up_match >= n_uniq`）。

另外两个相关标志：

```cpp
unsigned allow_duplicates : 1;   // 即使是 unique 索引也允许重复
unsigned nulls_equal : 1;        // SQL NULL == SQL NULL
```

---

### 唯一性：重复检测链路

#### 聚簇索引：`row_ins_duplicate_error_in_clust`

触发（`row_ins_clust_index_entry_low`，`row0ins.cc:2464-2497`）：

```cpp
if (!index->allow_duplicates && n_uniq &&
    (cursor->up_match >= n_uniq || cursor->low_match >= n_uniq)) {
  ...
  err = row_ins_duplicate_error_in_clust(flags, cursor, entry, thr, &mtr);
}
```

其中 `n_uniq = dict_index_is_unique(index) ? index->n_uniq : 0`。**定位用的是 `PAGE_CUR_LE`**——唯一能同时给出有意义的 `low_match`（游标所在记录，即最后一条 ≤ entry 的）和 `up_match`（后继记录）的模式。

核心代码（`row0ins.cc:2131-2257`，节选）：

```cpp
n_unique = dict_index_get_n_unique(cursor->index);

if (cursor->low_match >= n_unique) {                    // ① 下侧候选
  rec = btr_cur_get_rec(cursor);
  if (!page_rec_is_infimum(rec)) {
    offsets = rec_get_offsets(rec, cursor->index, offsets, ...);
    if (flags & BTR_NO_LOCKING_FLAG) {
      err = DB_SUCCESS;                                 // 在线 rebuild 日志回放：不加锁
    } else {
      err = row_ins_set_rec_lock(row_allow_duplicates(thr) ? LOCK_X : LOCK_S,
                                 LOCK_REC_NOT_GAP, btr_cur_get_block(cursor),
                                 rec, cursor->index, offsets, thr);
    }
    switch (err) {
      case DB_SUCCESS_LOCKED_REC: case DB_SUCCESS: break;
      default: goto func_exit;                          // DB_LOCK_WAIT 等直接返回
    }
    if (row_ins_dupl_error_with_rec(rec, entry, cursor->index, offsets)) {
    duplicate:
      trx->error_index = cursor->index;
      err = DB_DUPLICATE_KEY;
      goto func_exit;
    }
  }
}

if (cursor->up_match >= n_unique) {                     // ② 上侧候选（后继记录）
  rec = page_rec_get_next(btr_cur_get_rec(cursor));
  if (!page_rec_is_supremum(rec)) {
    ... 同样加锁 + row_ins_dupl_error_with_rec ...
  }
  ut_error;                                             // up_match>=n_uniq 时后继必是用户记录
}
```

**为什么两个方向都要判**：`PAGE_CUR_LE` 只保证一侧（≤），真正与 entry 相等的记录可能是后继那条；唯一键的有序性保证"若重复项存在，必然与 entry 在 B-tree 序上相邻"。

**为什么用 `>=` 而不是 `==`**：源码注释指出"B-tree 上层 node pointer 可能比叶子层真实用户记录匹配更多字段"，所以 `low_match >= n_uniq` 只表示**可能**重复——必须落到叶子层取真实记录再做一次 `row_ins_dupl_error_with_rec()` 精确比较。

**锁的选择**（`row0ins.cc:2182-2185` 注释）：先加锁是为了**逻辑日志重放时拿到相同的 duplicate 错误**。类型 `LOCK_REC_NOT_GAP`（只锁记录不锁间隙，因为重复判定只关心记录本身）；模式由 `row_allow_duplicates(thr)` 决定：

```cpp
// row0mysql.h:924
bool allow_duplicates() { return (replace || on_duplicate_key_update); }
```

即 `REPLACE` / `INSERT ... ON DUPLICATE KEY UPDATE` / `LOAD DATA ... REPLACE` 取 `LOCK_X`（接下来要改这条记录），普通 INSERT 取 `LOCK_S`。

**真正的"重复"判定**（`row_ins_dupl_error_with_rec`，`row0ins.cc:1822-1861`）：

```cpp
n_unique = dict_index_get_n_unique(index);
entry->compare(rec, index, offsets, &matched_fields);
if (matched_fields < n_unique) return false;
if (!index->is_clustered() && !index->nulls_equal) {
  for (i = 0; i < n_unique; i++) {
    if (dfield_is_null(dtuple_get_nth_field(entry, i))) return false;   // NULL 不算重复
  }
}
return rec_get_deleted_flag(rec, rec_offs_comp(offsets)) == 0;          // ★ delete-mark 不算重复
```

#### 二级唯一索引：`row_ins_scan_sec_index_for_duplicate`

> **名称更正**：8.0.39 里**不存在** `row_ins_duplicate_error_in_sec`；二级唯一的检测由 `row_ins_scan_sec_index_for_duplicate` + `row_ins_dupl_error_with_rec`（与聚簇共用）完成，且**扫描发生在真正插入之前**。

**为什么必须扫描而不是"看一眼"**：二级索引记录布局是 `(用户键字段…, 追加的主键字段…)`，同一用户键值下可存在**多条**记录（不同主键、不同 MVCC 版本、delete-mark 状态不同）。所以必须从第一条 ≥ entry 的记录开始沿叶子链扫，直到遇到第一条严格大于 entry 的为止。

核心代码（`row0ins.cc:1872-2054`，节选）：

```cpp
if (!index->nulls_equal) {                                  // ① NULL 短路
  for (ulint i = 0; i < n_unique; i++) {
    if (UNIV_SQL_NULL == dfield_get_len(dtuple_get_nth_field(entry, i))) return DB_SUCCESS;
  }
}
n_fields_cmp = dtuple_get_n_fields_cmp(entry);
dtuple_set_n_fields_cmp(entry, n_unique);                    // ② 只比唯一键字段，不比追加 PK
pcur.open(index, 0, entry, PAGE_CUR_GE, BTR_SEARCH_LEAF, mtr, ...);   // ③ 第一条 ≥ entry

do {
  const rec_t *rec = pcur.get_rec();
  ...
  const bool is_next = !is_supremum && (cmp_dtuple_rec(entry, rec, index, offsets) < 0);
  if (flags & BTR_NO_LOCKING_FLAG) {
    /* 不加锁 */
  } else if (allow_duplicates) {
    err = row_ins_set_rec_lock(LOCK_X, lock_type, block, rec, index, offsets, thr);
  } else {
    if (skip_gap_locks) { ... lock_type = LOCK_REC_NOT_GAP; }
    else if (is_supremum)   lock_type = LOCK_ORDINARY;
    else if (is_next)       lock_type = LOCK_GAP;            // 首个更大的记录：只需锁它前面的间隙
    else                    lock_type = LOCK_ORDINARY;       // 相等记录：next-key
    err = row_ins_set_rec_lock(LOCK_S, lock_type, block, rec, index, offsets, thr);
  }
  ...
  if (!is_next && !index->allow_duplicates) {
    if (row_ins_dupl_error_with_rec(rec, entry, index, offsets)) {
      err = DB_DUPLICATE_KEY;
      thr_get_trx(thr)->error_index = index;                 // ④ SQL 层据此报 "for key 'xxx'"
      goto end_scan;
    }
  } else {
    goto end_scan;                                           // 已扫过所有相等记录
  }
} while (pcur.move_to_next(mtr));
```

要点：

1. **`dtuple_set_n_fields_cmp(entry, n_unique)`** 是必需的——否则两条用户键相同但主键不同的记录会被误判为"不相等"；
2. **delete-mark 的记录也要扫、也要加锁**（它所在的位置仍是他人可能插入同键的间隙，且删它的事务可能回滚），只是最后判定时被 `rec_get_deleted_flag(...) == 0` 排除；
3. `trx->error_index` 设置后，SQL 层通过 `trx_get_error_index()` 取出，拼出 "Duplicate entry 'x' for key 'uk_name'"。

**加锁前必须先做隐式锁转换**。唯一性检查走 `row_ins_set_rec_lock` → `lock_clust/sec_rec_read_check_and_lock`（`lock0lock.cc:5700/5749`），它们内部第一行就是：

```cpp
lock_rec_convert_impl_to_expl(block, rec, index, offsets);
```

**原因**：一条刚被未提交事务插入的记录只有**隐式锁**（聚簇靠 `DB_TRX_ID`，二级靠页 max trx id）。锁系统只认显式 lock struct；不先物化成显式 `LOCK_X|LOCK_REC_NOT_GAP` 就看不到冲突，**两个事务可以并发插入相同唯一键而互相看不见**。

**与 change buffer 的互斥（为什么必须先读页）**：`ibuf_should_try(index, ignore_sec_unique)` 里的 `(ignore_sec_unique || !dict_index_is_unique(index))`。链路是：

```
trx->check_unique_secondary（默认 true）
  → 不加 BTR_IGNORE_SEC_UNIQUE → btr_op = BTR_INSERT_OP → ignore_sec_unique = 0
  → 唯一索引上 ibuf_should_try = false → 正常读页 → 才有 up_match/low_match 与扫描
```

`unique_checks=0` 时反过来：`btr_op = BTR_INSERT_IGNORE_UNIQUE_OP` → `ignore_sec_unique=1` → 允许 ibuf → 页不在 buffer pool 时 `ibuf_insert()` 成功、`cursor->flag = BTR_CUR_INSERT_TO_IBUF` → `row0ins.cc:2913` 直接 `goto func_exit`，**整个重复检测被跳过**。

> 精确结论：`unique_checks=0` 不是"无条件跳过检查"，而是**允许 change-buffer 化从而在页不在内存时绕过检查**；页已在 buffer pool 时检查仍会执行。这就是"`unique_checks=0` 可能插入重复键"的源码根因。

绑定关系（`ha_innodb.cc:2764-2777`）：

```cpp
trx->check_foreigns = !thd_test_options(thd, OPTION_NO_FOREIGN_KEY_CHECKS);
trx->check_unique_secondary = !thd_test_options(thd, OPTION_RELAXED_UNIQUE_CHECKS);
```

#### NULL 语义：为什么唯一索引允许多个 NULL

三层事实串起来：

1. **物理比较层**：`cmp_data`（`rem0cmp.cc:397-411`）认为 `NULL == NULL`（返回 0），且 NULL 最小——所以多条 NULL 记录**有序相邻**，扫描能找到它们；
2. **row 层主动排除**：`!index->nulls_equal`（普通 InnoDB 表恒为 true，只有内部临时表设 `HA_NULL_ARE_EQUAL` 才为 false）在两处短路——`row_ins_scan_sec_index_for_duplicate` 开头和 `row_ins_dupl_error_with_rec` 里；
3. **语义依据**：SQL 标准 `UNIQUE` 基于 `NOT (a = b)`，而 `NULL = NULL` 求值为 `UNKNOWN`，两个 NULL **不满足"相等"**，故不构成唯一性违反。

主键（聚簇）不允许 NULL 是因为 InnoDB 层主键列强制 `DATA_NOT_NULL`，根本走不到二级索引的 NULL 分支。

#### 在线 DDL 期间的唯一性放宽

在线建唯一索引时，并发 DML 写入的重复键**不能让 DML 失败**（否则用户 INSERT 会因为一个还没建完的索引而报错）。8.0.39 的做法（`row0ins.cc:2950-2963`）：

```cpp
case DB_DUPLICATE_KEY:
  if (!index->is_committed()) {
    dict_set_corrupted(index);
    /* Do not return any error to the caller. The duplicate will be reported
       by ALTER TABLE or CREATE UNIQUE INDEX. */
    err = DB_SUCCESS;
  }
```

即 **DML 照常成功、索引被标记 corrupted**，由 DDL 线程在收尾时报错。

> **事实纠正**：`dict_index_t::allow_duplicates` 在 8.0.39 **不是**给在线建索引用的——它只用于**内部临时表**的 `disable_indexes()`/`enable_indexes()`（`ha_innodb.cc:18050-18100`），并有断言 `ut_ad(!index->allow_duplicates || index->table->is_intrinsic())`。

在线表重建（rebuild）时走另一条路：`row_ins_duplicate_error_in_clust_online` + `row_ins_duplicate_online`，比较 `n_uniq + 2` 个字段（多比 `DB_TRX_ID`、`DB_ROLL_PTR`）来区分"完全相同的记录"（`DB_SUCCESS_LOCKED_REC`，跳过插入）与"主键冲突"（`DB_DUPLICATE_KEY`）。

---

### ★ 唯一性判定"先加锁"：LOCK_S 还是 LOCK_X

`row_ins_scan_sec_index_for_duplicate()`（`row0ins.cc:1951-2011`）——这是"什么时候加什么锁"的全部逻辑：

```cpp
    if (flags & BTR_NO_LOCKING_FLAG) {
      /* Set no locks when applying log
      in online table rebuild. */
    } else if (allow_duplicates) {
      ...
      /* If the SQL-query will update or replace duplicate key we will take
      X-lock for duplicates ( REPLACE, LOAD DATAFILE REPLACE, INSERT ON
      DUPLICATE KEY UPDATE). */
      err = row_ins_set_rec_lock(LOCK_X, lock_type, block, rec, index, offsets,
                                 thr);
    } else {
      if (skip_gap_locks) {
        /* Skip GAP lock on supremum */
        if (is_supremum) {
          continue;
        }
        /* Skip gap lock on next record. */
        if (is_next) {
          goto end_scan;
        }
        lock_type = LOCK_REC_NOT_GAP;
      } else if (is_supremum) {
        /* We use next key lock to possibly combine the locks in bitmap.
        Equivalent to LOCK_GAP. */
        lock_type = LOCK_ORDINARY;
      } else if (is_next) {
        /* Only gap lock is required on next record. */
        lock_type = LOCK_GAP;
      } else {
        /* Next key lock for all equal keys. */
        lock_type = LOCK_ORDINARY;
      }
      /* We only need to lock locations where duplicates could occur, which
      means rows which are equal, gaps between them, and gaps on both
      sides of them. We don't need to lock the first unequal record after the
      gap, just the gap before it.
      Note: This function will not be even called, and thus will not lock
      anything at all in case there wasn't any matching record, which is fine,
      because the B-tree page latch will be released only after inserting the
      implicitly locked record, so no protection is needed.*/
      err = row_ins_set_rec_lock(LOCK_S, lock_type, block, rec, index, offsets,
                                 thr);
    }
```

/* 【注】★ 四条分支的判据依次是：**是否禁锁 → 是否 `allow_duplicates`（REPLACE / ON DUPLICATE KEY）→ 是否 skip_gap_locks（RC 隔离）→ 记录位置（supremum / next / equal）**。
   ① `allow_duplicates` 加 **`LOCK_X`**（因为接下来要改这条记录）；
   ② 否则一律 **`LOCK_S`**，但 type 随位置变：相等记录 `LOCK_ORDINARY`（next-key）、
      下一条 `LOCK_GAP`、supremum 也 `LOCK_ORDINARY`（等价 gap）；
   ③ RC 下 `skip_gap_locks` 直接 `LOCK_REC_NOT_GAP`，且跳过 supremum 与 next。
   ★ 那条长注释解释了"为什么只锁这些位置"——**没匹配到记录时根本不会调这个函数**，
   因为插入是隐式锁的，B-tree 页 latch 要到插入完才释放。 */

★ **不存在** `row_ins_set_exclusive_rec_lock` / `row_ins_set_shared_rec_lock`。真名是
`row_ins_set_rec_lock(mode, type, ...)`（`row0ins.cc:1324-1353`）：

```cpp
static dberr_t row_ins_set_rec_lock(lock_mode mode, ulint type,
                                    const buf_block_t *block, const rec_t *rec,
                                    dict_index_t *index, ulint *offsets,
                                    que_thr_t *thr) {
  dberr_t err;

  ut_ad(rec_offs_validate(rec, index, offsets));

  if (index->is_clustered()) {
    err = lock_clust_rec_read_check_and_lock(
        lock_duration_t::AT_LEAST_STATEMENT, block, rec, index, offsets,
        SELECT_ORDINARY, mode, type, thr);
  } else {
    err = lock_sec_rec_read_check_and_lock(lock_duration_t::AT_LEAST_STATEMENT,
                                           block, rec, index, offsets,
                                           SELECT_ORDINARY, mode, type, thr);
  }

  return (err);
}
```

### 二级索引重复检测：扫描 + 报告

`row_ins_scan_sec_index_for_duplicate()` 的开头与结尾（`row0ins.cc:1876-2054`，节选）：

```cpp
  n_unique = dict_index_get_n_unique(index);

  /* If the secondary index is unique, but one of the fields in the
  n_unique first fields is NULL, a unique key violation cannot occur,
  since we define NULL != NULL in this case */

  if (!index->nulls_equal) {
    for (ulint i = 0; i < n_unique; i++) {
      if (UNIV_SQL_NULL == dfield_get_len(dtuple_get_nth_field(entry, i))) {
        return DB_SUCCESS;
      }
    }
  }
  ...
  pcur.open(index, 0, entry, PAGE_CUR_GE,
            s_latch ? BTR_SEARCH_LEAF | BTR_ALREADY_S_LATCHED : BTR_SEARCH_LEAF,
            mtr, UT_LOCATION_HERE);
  allow_duplicates = row_allow_duplicates(thr);
  ...
    if (!is_next && !index->allow_duplicates) {
      if (row_ins_dupl_error_with_rec(rec, entry, index, offsets)) {
        err = DB_DUPLICATE_KEY;

        thr_get_trx(thr)->error_index = index;

        /* If the duplicate is on hidden FTS_DOC_ID,
        state so in the error log */
        if (index == index->table->fts_doc_id_index &&
            DICT_TF2_FLAG_IS_SET(index->table, DICT_TF2_FTS_HAS_DOC_ID)) {
          ib::error(ER_IB_MSG_958) << "Duplicate FTS_DOC_ID"
                                      " value on table "
                                   << index->table->name;
        }

        goto end_scan;
      }
    } else {
      ut_a(is_next || index->allow_duplicates);
      goto end_scan;
    }
  } while (pcur.move_to_next(mtr));
```

/* 【注】★ 两个细节：① **NULL 短路**——唯一索引的前 `n_unique` 字段只要有一个是 SQL NULL
   就直接返回成功（前提 `!index->nulls_equal`，即 `innodb_stats_method != nulls_equal`）；
   ② 重复信息的上报是 **`thr_get_trx(thr)->error_index = index`**，SQL 层再用
   `trx_get_error_index()` 取回——**不是** `thd_get_ha_data`。 */

触发点（`row0ins.cc:2929-2945`）——只有 `low_match/up_match >= n_unique` 才扫：

```cpp
  n_unique = dict_index_get_n_unique(index);

  if (dict_index_is_unique(index) &&
      (cursor.low_match >= n_unique || cursor.up_match >= n_unique)) {
    mtr_commit(&mtr);

    DEBUG_SYNC_C("row_ins_sec_index_unique");
    ...
    err = row_ins_scan_sec_index_for_duplicate(flags, index, entry, thr, check,
                                               &mtr, offsets_heap);
```

### 聚簇索引重复检测：只取两条候选，不扫

`row_ins_duplicate_error_in_clust()`（`row0ins.cc:2131-2257`，节选）：

```cpp
  n_unique = dict_index_get_n_unique(cursor->index);

  if (cursor->low_match >= n_unique) {
    rec = btr_cur_get_rec(cursor);

    if (!page_rec_is_infimum(rec)) {
      offsets = rec_get_offsets(rec, cursor->index, offsets, ULINT_UNDEFINED,
                                UT_LOCATION_HERE, &heap);

      /* We set a lock on the possible duplicate: this
      is needed in logical logging of MySQL to make
      sure that in roll-forward we get the same duplicate
      errors as in original execution */

      if (flags & BTR_NO_LOCKING_FLAG) {
        /* Do nothing if no-locking is set */
        err = DB_SUCCESS;
      } else {
        /* If the SQL-query will update or replace
        duplicate key we will take X-lock for
        duplicates ( REPLACE, LOAD DATAFILE REPLACE,
        INSERT ON DUPLICATE KEY UPDATE). */

        err = row_ins_set_rec_lock(row_allow_duplicates(thr) ? LOCK_X : LOCK_S,
                                   LOCK_REC_NOT_GAP, btr_cur_get_block(cursor),
                                   rec, cursor->index, offsets, thr);
      }
      ...
      if (row_ins_dupl_error_with_rec(rec, entry, cursor->index, offsets)) {
      duplicate:
        trx->error_index = cursor->index;
        err = DB_DUPLICATE_KEY;
        goto func_exit;
      }
    }
  }

  if (cursor->up_match >= n_unique) {
    rec = page_rec_get_next(btr_cur_get_rec(cursor));
    ...
```

/* 【注】★ 与二级索引检测的**四点区别**：
   ① 只用 `cursor->low_match / up_match`（`PAGE_CUR_LE` 的副产品）取**两条**候选记录，
      **不做**沿叶子链扫描；② 锁类型**恒为 `LOCK_REC_NOT_GAP`**（无 gap/next-key 分支）；
   ③ **没有 NULL 短路**（主键列强制 `DATA_NOT_NULL`）；
   ④ 那条注释给出了加锁的**历史理由**：*logical logging 下 roll-forward 要得到与原始执行
      相同的重复错误*。 */

### 唯一性检查的开关：`trx->check_unique_secondary`

读标志处（`row0ins.cc:2864-2870`）：

```cpp
  /* Note that we use PAGE_CUR_LE as the search mode, because then
  the function will return in both low_match and up_match of the
  cursor sensible values */

  if (!thr_get_trx(thr)->check_unique_secondary) {
    search_mode |= BTR_IGNORE_SEC_UNIQUE;
  }
```

定义与默认（`trx0trx.h:897-901`、`trx0trx.cc:175`）：

```cpp
  bool check_unique_secondary;
  /*!< normally true, but if the user
  wants to speed up inserts by
  suppressing unique key checks
```

```cpp
  trx->check_unique_secondary = true;
```

SQL 层绑定（`ha_innodb.cc:2764-2777`）：

```cpp
  trx->check_foreigns = !thd_test_options(thd, OPTION_NO_FOREIGN_KEY_CHECKS);

  trx->check_unique_secondary =
      !thd_test_options(thd, OPTION_RELAXED_UNIQUE_CHECKS);
```

/* 【注】★ 这就是 `unique_checks=OFF` 的真正落点：置 `trx->check_unique_secondary=false`
   ⇒ 搜索带 `BTR_IGNORE_SEC_UNIQUE` ⇒ **不做唯一性扫描**。
   注意它同时也让二级索引插入**可以进 change buffer**（两者联动）。 */

### 外键：依赖索引的约束

#### `dict_foreign_t`：只有两个索引指针

```cpp
// storage/innobase/include/dict0mem.h:1691-1726（节选）
struct dict_foreign_t {
  char *id;
  unsigned n_fields : 10;        // 约束列数（索引可含更多字段，但前 n_fields 个必须正好是约束列）
  unsigned type : 6;             // ON DELETE/UPDATE 的动作位标志
  dict_table_t *foreign_table;   // 子表
  const char **foreign_col_names;
  dict_table_t *referenced_table; // 父表
  const char **referenced_col_names;
  dict_index_t *foreign_index;    // ★ 子表支撑索引
  dict_index_t *referenced_index; // ★ 父表被引用索引
  dict_vcol_set *v_cols;
};
```

源码注释的一句话是关键：**"we require that both tables contain explicitly defined indexes for the constraint: InnoDB does not generate new indexes implicitly"** —— InnoDB 自己不隐式建索引。

#### 为什么必须有索引 + "自动创建"的真实实现

**强制规则的三处源码**：

1. SQL 层创建/ALTER 时校验子表支撑键与父表键（`sql/sql_table.cc:6727-6739`、`:6391-6396`，错误 `ER_FK_NO_INDEX_CHILD` / `ER_FK_NO_INDEX_PARENT`）；
2. InnoDB inplace ALTER（`handler0alter.cc:2010-2030`、`:2094-2110`）；
3. 字典缓存层 `dict_foreign_add_to_cache`（`dict0dict.cc:3484-3551`）——找不到合格索引就 `DB_CANNOT_ADD_CONSTRAINT`。

**"自动创建"发生在 SQL 解析器里**（`sql/parse_tree_nodes.cc:1863-1913`）：

```cpp
Key_spec *foreign_key = new (pc->mem_root) Foreign_key_spec(...);
pc->alter_info->key_list.push_back(foreign_key);
/* 无条件再 push 一个普通索引作为支撑键 */
Key_spec *key = new (pc->mem_root) Key_spec(thd->mem_root, KEYTYPE_MULTIPLE, key_name,
                                            &default_key_create_info, true /*generated*/, true, cols);
pc->alter_info->key_list.push_back(key);
```

若你已手工建了符合前缀要求的索引，`count_keys()` 里的 `foreign_key_prefix()` 会把生成的那个标记为 `redundant` 并忽略（`sql/sql_table.cc:4782-4821`）——这就是为什么"已有合适索引时看不到多出来的索引"。**父表侧不自动创建**，必须有已存在的索引。

**索引合格性的判定**（`dict_foreign_qualify_index`，`dict0dict.cc:4766-4830`）——四条硬规则全部落在这一函数里：

```cpp
bool dict_foreign_qualify_index(const dict_table_t *table, const char **col_names,
                                const char **columns, ulint n_cols,
                                const dict_index_t *index,
                                const dict_index_t *types_idx,
                                bool check_charsets, ulint check_null) {
  if (dict_index_get_n_fields(index) < n_cols) return false;      // ① 字段数不足

  for (ulint i = 0; i < n_cols; i++) {
    dict_field_t *field = index->get_field(i);
    ulint col_no = dict_col_get_no(field->col);

    if (field->prefix_len != 0) return false;                     // ② 拒绝列前缀索引

    if (check_null && (field->col->prtype & DATA_NOT_NULL))       // ③ SET NULL 要求列可为 NULL
      return false;

    const char *col_name = col_names ? col_names[col_no] : ...;
    if (0 != innobase_strcasecmp(columns[i], col_name))           // ④ 严格最左前缀、顺序一致
      return false;

    if (types_idx && !cmp_cols_are_equal(index->get_col(i), types_idx->get_col(i),
                                         check_charsets))         // ⑤ 父子列类型必须匹配
      return false;
  }
  return true;
}
```

- ① 索引字段数 ≥ 约束列数（**多余字段忽略**，所以 `KEY(a,b,c)` 可以支撑 `FOREIGN KEY (a,b)`）；
- ② **不接受列前缀索引**（`KEY(a(5))` 不合格）；
- ③ `check_null` 只在找**子表支撑索引**时传入（值 = `foreign->type & (ON_DELETE_SET_NULL | ON_UPDATE_SET_NULL)`）——**有 `SET NULL` 动作时子表外键列必须可为 NULL**，否则 SET NULL 无法执行；
- ④ 第 i 个索引字段必须正好是第 i 个外键列（顺序严格一致）；
- ⑤ `types_idx` 是对端索引（找父表索引时传子表索引），用来逐列比对类型。

查找函数 `dict_foreign_find_index`（`dict0dict.cc:3358-3399）还会跳过：`DICT_FTS`、空间索引、`to_be_dropped`、以及 `ONLINE_INDEX_ABORTED / ABORTED_DROPPED` 的未提交索引。

**父表为什么必须是唯一索引**：`dict_foreign_find_index` 本身**不检查** `DICT_UNIQUE`；真正的要求来自语义——外键的"引用"必须指向**唯一确定**的一行，否则"父行是否存在"不确定，父行删除时也无从判断"是否还有其它父行提供该值"。代码上的体现是 `row_ins_check_foreign_constraint` 里一旦 `cmp == 0` 就立刻 `err = DB_SUCCESS; goto end_scan;`（命中一条即认为约束成立）。SQL 层也优先挑唯一键（`sql/sql_table.cc:6350` 注释 "Prefer unique key if possible"）。

#### 外键检查链路与加锁

**函数名确认**：8.0.39 是 `row_ins_check_foreign_constraint(bool check_ref, ...)`（`row0ins.cc:1369`）+ 包装器 `row_ins_check_foreign_constraints`（`row0ins.cc:1757`）；**不存在** `row_ins_check_foreign_constraint_by_rec`。

**两个方向的调用点**：

```cpp
// 子表 INSERT/UPDATE（check_ref = true）—— row0ins.cc:3089 / 3189
if (!index->table->foreign_set.empty()) {
  err = row_ins_check_foreign_constraints(index->table, index, entry, thr);
}
// 且只有 foreign->foreign_index == index 时才检查（row0ins.cc:1783）

// 父表 DELETE/UPDATE 被引用列（check_ref = false）—— row0upd.cc:232
if (foreign->referenced_index == index &&
    (node->is_delete || row_upd_changes_first_fields_binary(entry, index, node->update,
                                                            foreign->n_fields))) {
  err = row_ins_check_foreign_constraint(false, foreign, table, entry, thr);
}
```

**三个快速短路**：

```cpp
if (dict_sys_t::is_dd_table_id(table->id)) return DB_SUCCESS;   // DD 表不检查
if (trx->check_foreigns == false) goto exit_func;               // foreign_key_checks=0
for (ulint i = 0; i < foreign->n_fields; i++) {
  if (dfield_is_null(dtuple_get_nth_field(entry, i))) goto exit_func;   // ★ 任一 FK 列为 NULL 则不检查
}
```

最后一条是 `MATCH SIMPLE` 语义（与 Oracle 兼容）。

**核心定位与比较**：

```cpp
if (check_ref) {
  check_table = foreign->referenced_table;
  check_index = foreign->referenced_index;      // 用父表索引定位
} else {
  check_table = foreign->foreign_table;
  check_index = foreign->foreign_index;         // 用子表支撑索引定位
}
...
if (check_table != table) lock_table(0, check_table, LOCK_IS, thr);   // 父表加 IS
dtuple_set_n_fields_cmp(entry, foreign->n_fields);                     // 只比前 n_fields 列
pcur.open(check_index, 0, entry, PAGE_CUR_GE, BTR_SEARCH_LEAF, &mtr, ...);
```

**加锁（源码确认）**：

| 情形 | 模式 | 类型 |
|---|---|---|
| 父行命中且未 delete-marked | `LOCK_S` | **`LOCK_REC_NOT_GAP`**（"Lock only a record because we can allow inserts into gaps"） |
| 命中但已 delete-marked | `LOCK_S` | `LOCK_REC_NOT_GAP` 或 `LOCK_ORDINARY` |
| 未命中（首个更大的记录） | `LOCK_S` | `LOCK_GAP`（`skip_gap_lock` 时不加） |
| supremum | `LOCK_S` | `LOCK_ORDINARY` |

错误码：`DB_NO_REFERENCED_ROW`（子表插入找不到父行）、`DB_ROW_IS_REFERENCED`（父行被引用且无 ON 动作）、`DB_FOREIGN_DUPLICATE_KEY`（级联导致别的表唯一键冲突，由 `DB_DUPLICATE_KEY` 映射而来，避免误导用户）。对应 handler 层 `HA_ERR_NO_REFERENCED_ROW` / `HA_ERR_ROW_IS_REFERENCED` / `HA_ERR_CANNOT_ADD_FOREIGN`。

#### 级联：类型位标志、实现与深度限制

**`type` 是位标志，不是枚举**（`dict0mem.h:1829-1844`）：

```cpp
constexpr uint32_t DICT_FOREIGN_ON_DELETE_CASCADE    = 1;
constexpr uint32_t DICT_FOREIGN_ON_DELETE_SET_NULL   = 2;
constexpr uint32_t DICT_FOREIGN_ON_UPDATE_CASCADE    = 4;
constexpr uint32_t DICT_FOREIGN_ON_UPDATE_SET_NULL   = 8;
constexpr uint32_t DICT_FOREIGN_ON_DELETE_NO_ACTION  = 16;
constexpr uint32_t DICT_FOREIGN_ON_UPDATE_NO_ACTION  = 32;
```

注意：**`RESTRICT` = `type == 0`**（注释："RESTRICT just means no flag"）；`SET DEFAULT` 在 8.0.39 没有对应常量（解析器层拒绝）。

**真正的级联入口不是 `row_ins_cascade_*`**（那三个只是辅助函数：`row_ins_cascade_ancestor_updates_table` 防环、`row_ins_cascade_n_ancestors` 深度、`row_ins_cascade_calc_update_vec` 构造 update vector），而是：

```
row_ins_check_foreign_constraint(false, ...)            [父表 delete/update]
  └─ row_ins_foreign_check_on_constraint()   row0ins.cc:957
       ├─ row_ins_cascade_ancestor_updates_table()      防循环级联 UPDATE
       ├─ row_ins_cascade_n_ancestors()                 深度检查
       ├─ row_ins_cascade_calc_update_vec()             ON UPDATE CASCADE 构造向量
       ├─ lock_table(LOCK_IX) + lock_clust_rec_read_check_and_lock_alt(LOCK_X, LOCK_REC_NOT_GAP)
       └─ row_update_cascade_for_mysql()     row0mysql.cc:2604
            └─ row_upd_step(thr) ──递归──> 子表 update/delete ──> 再次触发子表 referenced_set 检查
```

**级联如何用索引定位子表记录**：传入的 `pcur` 已定位在 `foreign->foreign_index` 上；若支撑索引不是聚簇索引，则用记录里的主键引用回查聚簇（`row_build_row_ref` + `open_no_init(clust_index, ref, PAGE_CUR_LE, ...)`）。子表行加 **`LOCK_X` + `LOCK_REC_NOT_GAP`**。

**级联的执行入口**（`row_update_cascade_for_mysql`，`row0mysql.cc:2604-2636`）：

```cpp
dberr_t row_update_cascade_for_mysql(que_thr_t *thr, upd_node_t *node,
                                     dict_table_t *table) {
  /* Increment fk_cascade_depth to record the recursive call depth on
     a single update/delete that affects multiple tables chained together
     with foreign key relations. */
  thr->fk_cascade_depth++;
  if (thr->fk_cascade_depth > FK_MAX_CASCADE_DEL) {
    return (DB_FOREIGN_EXCEED_MAX_CASCADE);
  }
run_again:
  thr->run_node = node;
  thr->prev_node = node;
  TABLE *temp = thr->prebuilt->m_mysql_table;
  thr->prebuilt->m_mysql_table = nullptr;
  row_upd_step(thr);                      // ★ 递归入口：子表 update/delete
  thr->prebuilt->m_mysql_table = temp;
  /* The recursive call for cascading update/delete happens in above
     row_upd_step(), reset the counter once we come out of the recursive call,
     so it does not accumulate for different row deletes */
  thr->fk_cascade_depth = 0;
  ...
}
```

注意 `thr->fk_cascade_depth = 0` 的时机：**只在从递归返回后才归零**，所以深度是"当前嵌套层数"而非"累计次数"。

**SET NULL 的 update vector**（`row0ins.cc:1160-1190`）直接按索引前 `n_fields` 个字段取列并置 NULL——再次印证外键列必须是支撑索引的最左前缀：

```cpp
if (node->is_delete ? (foreign->type & DICT_FOREIGN_ON_DELETE_SET_NULL)
                    : (foreign->type & DICT_FOREIGN_ON_UPDATE_SET_NULL)) {
  update = cascade->update;
  update->n_fields = foreign->n_fields;
  for (i = 0; i < foreign->n_fields; i++) {
    upd_field_t *ufield = &update->fields[i];
    ulint col_no = index->get_col_no(i);                       // ★ 按索引第 i 个字段取列
    ufield->field_no = dict_table_get_nth_col_pos(table, col_no);
    dfield_set_null(&ufield->new_val);
  }
}
```

**子表行的加锁**（`row0ins.cc:1126-1141`）：

```cpp
err = lock_table(0, table, LOCK_IX, thr);
if (err == DB_SUCCESS) {
  /* Here it suffices to use a LOCK_REC_NOT_GAP type lock;
     we already have a normal shared lock on the appropriate gap if the
     search criterion was not unique */
  err = lock_clust_rec_read_check_and_lock_alt(clust_block, clust_rec, clust_index,
                                               LOCK_X, LOCK_REC_NOT_GAP, thr);
}
```

即子表行是 **`LOCK_X` + `LOCK_REC_NOT_GAP`**（与父表行的 `LOCK_S`+`LOCK_REC_NOT_GAP` 对称）。

**循环级联的禁止**（`row0ins.cc:1040-1062`）：DELETE 允许环，**UPDATE 不允许**——`row_ins_cascade_ancestor_updates_table(cascade, table)` 为真时直接 `DB_ROW_IS_REFERENCED`，注释说明"cyclic cascaded updating ... can lead to an infinite cycle"。

**深度限制**：**`FK_MAX_CASCADE_DEL = 15`**（`dict0mem.h:318`，注意不是 `FK_CASCADE_MAX_DEPTH`）。三重防护：

1. 查询图祖先层数 `row_ins_cascade_n_ancestors(cascade) >= FK_MAX_CASCADE_DEL` → `DB_FOREIGN_EXCEED_MAX_CASCADE`；
2. 线程级 `thr->fk_cascade_depth`（每次从 `row_update_cascade_for_mysql` 返回时归零）；
3. **禁止循环级联 UPDATE**（DELETE 允许环，UPDATE 不允许）→ `DB_ROW_IS_REFERENCED`。

#### 外键的已知限制

| 限制 | 源码位置 |
|---|---|
| **不支持跨引擎**（父表 handlerton 必须与子表相同） | `sql/sql_table.cc:6813-6817`（`ER_FK_CANNOT_OPEN_PARENT`） |
| **不支持虚拟列上的外键** | `sql/sql_table.cc:6650-6653`（`ER_FK_CANNOT_USE_VIRTUAL_COLUMN`） |
| **有 CASCADE 的 FK 不能建在存储生成列的基列上** | `ha_innodb.cc:13710-13754`（`DB_NO_FK_ON_S_BASE_COL`） |
| **分区表不支持外键** | `ha_innodb.cc:4487-4491`（`HA_CANNOT_PARTITION_FK`）+ 四处拦截（`ER_FOREIGN_KEY_ON_PARTITIONED`） |
| **不能 DROP 被 FK 依赖的索引**（除非有等价替代） | `handler0alter.cc:5177-5255`（`innobase_check_foreign_key_index`） |
| **不支持前缀索引 / 函数索引 / 空间 / 全文索引作外键索引** | `dict_foreign_qualify_index`（prefix_len≠0 不合格） |

索引重建后需重新绑定（`dict0dict.cc:4442-4475`，用 `dict_foreign_find_index` 找替代索引）。

---

## 相关的系统变量/状态变量

| 变量名 | 默认值 | 作用域 | 说明 |
|--------|--------|--------|------|
| `unique_checks` | **ON** | Global/Session（HINT_UPDATEABLE，写入 binlog） | 关闭 → `trx->check_unique_secondary = false` → 允许唯一二级索引的插入 change-buffer 化（页不在内存时绕过重复检测） |
| `foreign_key_checks` | **ON** | Global/Session（写入 binlog） | 关闭 → `trx->check_foreigns = false` → 完全跳过外键检查 |
| `innodb_change_buffering` | all | Global | 与 `unique_checks` 联动影响唯一索引插入能否缓存 |

> 两者都是 `REVERSE(...)` 定义的位变量（`sql/sys_vars.cc:5598/5604`），并通过 `OPTIONS_WRITTEN_TO_BIN_LOG` 记录到 binlog，从库回放时按位恢复（`sql/log_event.cc:9677-9686`）。`LOAD DATA` **不会**自动关闭 `unique_checks`。

---

### 注册原文

`foreign_key_checks`（`sql/sys_vars.cc:5598-5602`）与 `unique_checks`（`:5604-5608`）——
两者都是 **`Sys_var_bit`**，通过 `REVERSE()` 作用在 `option_bits` 上：

```cpp
static Sys_var_bit Sys_foreign_key_checks(
    "foreign_key_checks", "foreign_key_checks",
    HINT_UPDATEABLE SESSION_VAR(option_bits), NO_CMD_LINE,
    REVERSE(OPTION_NO_FOREIGN_KEY_CHECKS), DEFAULT(true), NO_MUTEX_GUARD,
    IN_BINLOG);
```

```cpp
static Sys_var_bit Sys_unique_checks("unique_checks", "unique_checks",
                                     HINT_UPDATEABLE SESSION_VAR(option_bits),
                                     NO_CMD_LINE,
                                     REVERSE(OPTION_RELAXED_UNIQUE_CHECKS),
                                     DEFAULT(true), NO_MUTEX_GUARD, IN_BINLOG);
```

/* 【注】★ 五个 flag 各有用意：`HINT_UPDATEABLE` 可被优化器 hint 改写、
   `REVERSE(...)` 表示"变量为 true ⇒ 对应 option bit 为 **0**"（负逻辑）、
   `DEFAULT(true)`、`NO_MUTEX_GUARD`（用 THD 自身的锁即可）、
   **`IN_BINLOG`**（会写进 binlog，所以从库会跟着关掉检查——这是复制安全的需要）。 */

`sql_require_primary_key`（`sql/sys_vars.cc:7295-7305`）与配套的 GIPK 变量（`:7307-7322`）：

```cpp
static Sys_var_bool Sys_sql_require_primary_key{
    "sql_require_primary_key",
    "When set, tables must be created with a primary key, and an existing "
    "primary key cannot be removed with 'ALTER TABLE'. Attempts to do so "
    "will result in an error.",
    HINT_UPDATEABLE SESSION_VAR(sql_require_primary_key),
    CMD_LINE(OPT_ARG),
    DEFAULT(false),
    NO_MUTEX_GUARD,
    IN_BINLOG,
    ON_CHECK(check_session_admin)};
```

```cpp
static Sys_var_bool Sys_sql_generate_invisible_primary_key(
    "sql_generate_invisible_primary_key",
    "When set, if a table is created without a primary key then server "
    "generates invisible auto-increment column as a primary key for the table.",
    SESSION_VAR(sql_generate_invisible_primary_key), CMD_LINE(OPT_ARG),
    DEFAULT(false), NO_MUTEX_GUARD, NOT_IN_BINLOG,
    ON_CHECK(check_session_admin), ON_UPDATE(nullptr));

static Sys_var_bool Sys_show_gipk_in_create_table_and_information_schema(
    "show_gipk_in_create_table_and_information_schema",
    "When set, if a primary key is generated for a table then SHOW commands "
    "and INFORMATION_SCHEMA tables shows generated invisible primary key "
    "definition.",
    SESSION_VAR(show_gipk_in_create_table_and_information_schema),
    CMD_LINE(OPT_ARG), DEFAULT(true), NO_MUTEX_GUARD, NOT_IN_BINLOG,
    ON_CHECK(nullptr), ON_UPDATE(nullptr));
```

/* 【注】★ 两个变量是**同一约束（必须有主键）的两种策略**：
   `sql_require_primary_key=ON` → **报错**；`sql_generate_invisible_primary_key=ON` → **自动补一个**。
   且 GIPK 是 `NOT_IN_BINLOG`——这在复制下会有主从差异的风险。 */

`innodb_strict_mode`（注册名是插件内的 `strict_mode`，`ha_innodb.cc:1084-1086`）：

```cpp
static MYSQL_THDVAR_BOOL(strict_mode, PLUGIN_VAR_OPCMDARG,
                         "Use strict mode when evaluating create options.",
                         innodb_check_session_admin, nullptr, true);
```

/* 【注】★ 它**只影响 create options 校验**（`ha_innodb.cc:12717`），
   与 NOT NULL / 唯一性**无关**——名字容易误导。 */

`sql_mode`（严格模式位的载体，`sql/sys_vars.cc:5028-5038`）：

```cpp
    "sql_mode",
    "Syntax: sql-mode=mode[,mode[,mode...]]. See the manual for the "
    "complete list of valid sql modes",
    HINT_UPDATEABLE SESSION_VAR(sql_mode), CMD_LINE(REQUIRED_ARG),
    sql_mode_names,
    DEFAULT(MODE_NO_ENGINE_SUBSTITUTION | MODE_ONLY_FULL_GROUP_BY |
            MODE_STRICT_TRANS_TABLES | MODE_NO_ZERO_IN_DATE |
            MODE_NO_ZERO_DATE | MODE_ERROR_FOR_DIVISION_BY_ZERO),
    NO_MUTEX_GUARD, NOT_IN_BINLOG, ON_CHECK(check_sql_mode),
    ON_UPDATE(fix_sql_mode));
```

/* 【注】★ DEFAULT **已含 `MODE_STRICT_TRANS_TABLES`**——8.0 默认就是严格模式，
   这正是 `THD::is_strict_mode()` 默认返回 true 的原因。 */

★ **实测不存在的两个变量**：`innodb_foreign_key_max_cache_size` 与
`check_constraint_checks` **在 8.0.39 均 0 命中**。CHECK 约束的开关粒度是
**每个约束自己的 `is_enforced`**，通过 `ALTER TABLE ... ALTER CHECK CONSTRAINT ... ENFORCED/NOT ENFORCED` 控制。

### CHECK 约束：纯 SQL 层表达式求值，与索引无关

★ `sql/table_check_constraint.cc` **不存在**——真实文件是 `sql/sql_check_constraint.cc/.h`；
DML 期求值入口是 `invoke_table_check_constraints()`（`sql/sql_base.cc:9642-9692`）：

```cpp
bool invoke_table_check_constraints(THD *thd, const TABLE *table) {
  if (table->table_check_constraint_list != nullptr) {
    for (auto &table_cc : *table->table_check_constraint_list) {
      if (table_cc.is_enforced()) {
        /*
          Invoke check constraints only if column(s) used by check constraint is
          updated.
        */
        if ((thd->lex->sql_command == SQLCOM_UPDATE ||
             thd->lex->sql_command == SQLCOM_UPDATE_MULTI) &&
            !bitmap_is_overlapping(
                &table_cc.value_generator()->base_columns_map,
                table->write_set)) {
          DEBUG_SYNC(thd, "skip_check_constraints_on_unaffected_columns");
          continue;
        }

        // Validate check constraint.
        Item *check_const_expr_item = table_cc.value_generator()->expr_item;
        check_const_expr_item->m_in_check_constraint_exec_ctx = true;
        bool is_constraint_violated = (!check_const_expr_item->val_bool() &&
                                       !check_const_expr_item->null_value);
        check_const_expr_item->m_in_check_constraint_exec_ctx = false;
        ...
        if (is_constraint_violated || thd->is_error()) {
          if (thd->is_error()) thd->clear_error();
          my_error(ER_CHECK_CONSTRAINT_VIOLATED, MYF(0), table_cc.name().str);
          return true;
        }
      }
    }
  }

  return false;
}
```

/* 【注】① **完全不碰索引**——就是把 `Item` 表达式求值一遍；
   ② 有个优化：UPDATE 时若**被改的列与该约束无关**（`bitmap_is_overlapping` 为空）就跳过；
   ③ **NULL 不算违反**：`!val_bool() && !null_value` 才判定违反，
      即表达式求值为 NULL 时**放行**（与 SQL 三值逻辑一致）。 */

### NOT NULL：`Field::check_constraints`

`sql/field.cc:1708-1752`——`ER_BAD_NULL_ERROR` 的抛出点：

```cpp
type_conversion_status Field::check_constraints(int mysql_errno) {
  /*
    Ensure that Field::check_constraints() is called only when temporary
    nullability is disabled.
  */

  assert(!is_tmp_nullable());

  if (is_nullable()) return TYPE_OK;  // If the field is nullable, we're Ok.

  if (!m_is_tmp_null) return TYPE_OK;  // If the field was not NULL, we're Ok.

  // The field has been set to NULL.

  /*
    If the field is of AUTO_INCREMENT, and the next number
    has been assigned to it, we're Ok.
  */

  if (this == table->next_number_field) return TYPE_OK;

  switch (m_check_for_truncated_fields_saved) {
    case CHECK_FIELD_WARN:
      set_warning(Sql_condition::SL_WARNING, mysql_errno, 1);
      [[fallthrough]];
    case CHECK_FIELD_IGNORE:
      return TYPE_OK;
    case CHECK_FIELD_ERROR_FOR_NULL:
      my_error(ER_BAD_NULL_ERROR, MYF(0), field_name);
      return TYPE_ERR_NULL_CONSTRAINT_VIOLATION;
  }
  ...
}
```

严格模式位（`sql/sql_class.h:3074-3077`）：

```cpp
  inline bool is_strict_mode() const {
    return (variables.sql_mode &
            (MODE_STRICT_TRANS_TABLES | MODE_STRICT_ALL_TABLES));
  }
```

/* 【注】★ 三档行为由 `m_check_for_truncated_fields_saved` 决定：
   `CHECK_FIELD_IGNORE`（静默）、`CHECK_FIELD_WARN`（警告）、
   `CHECK_FIELD_ERROR_FOR_NULL`（报错）。**严格模式就是把它设成 ERROR 档**。
   ★ 另有一处豁免：**AUTO_INCREMENT 列**即使"被设为 NULL"也放行
   （`this == table->next_number_field`）——这正是"插入 NULL 让自增列自己取值"能工作的原因。 */

### GIPK：自动补的隐藏主键

`sql/sql_gipk.cc:35-78`：

```cpp
/* Generated invisible primary key column name. */
const char *gipk_column_name = "my_row_id";

bool is_generated_invisible_primary_key_column_name(const char *column_name) {
  return (my_strcasecmp(system_charset_info, column_name, gipk_column_name) ==
          0);
}
...
static bool is_generating_invisible_pk_supported_for_se(
    handlerton *se_handlerton) {
  // Invisible PK generation is supported for only InnoDB tables for now.
  return (ha_check_storage_engine_flag(se_handlerton,
                                       HTON_SUPPORTS_GENERATED_INVISIBLE_PK));
}

bool is_generate_invisible_primary_key_mode_active(THD *thd) {
  return (thd->variables.sql_generate_invisible_primary_key &&
          !thd->is_dd_system_thread() && !thd->is_initialize_system_thread());
}

bool is_candidate_table_for_invisible_primary_key_generation(
    const HA_CREATE_INFO *create_info, Alter_info *alter_info) {
  // Check PK generation is supported for the table's storage engine.
  if (!is_generating_invisible_pk_supported_for_se(create_info->db_type))
    return false;

  // Check if primary key is specified for the table.
  const Mem_root_array<Key_spec *> &kl = alter_info->key_list;
  if (std::any_of(kl.begin(), kl.end(), [](const Key_spec *ks) {
        return (ks->type == KEYTYPE_PRIMARY);
      }))
    return false;

  return true;
}
```

/* 【注】① 列名固定叫 **`my_row_id`**；② 只对 **InnoDB** 生效（靠 hton flag
   `HTON_SUPPORTS_GENERATED_INVISIBLE_PK` 判定）；③ **DD 内部线程与初始化线程不启用**
   （避免给系统表乱加列）；④ 判据就是"引擎支持 且 没指定 PRIMARY KEY"。 */

## Misc

### 约束类型总表

| 约束 | 依赖的索引 | 检查函数 | 关键比较 | 加的锁 | 失败错误码 | 开关（默认） |
|---|---|---|---|---|---|---|
| 主键（聚簇唯一） | 聚簇索引 | `row_ins_duplicate_error_in_clust`（`row0ins.cc:2140`） | `low/up_match >= n_uniq` + `row_ins_dupl_error_with_rec` | 候选记录 `LOCK_S`(或 `LOCK_X` for REPLACE) + `LOCK_REC_NOT_GAP` | `DB_DUPLICATE_KEY` | **无开关** |
| 二级唯一 | 唯一二级索引 | `row_ins_scan_sec_index_for_duplicate`（`row0ins.cc:1876`） | `cmp_dtuple_rec`（只比前 `n_uniq` 字段），扫到首个更大记录为止 | 相等记录 `LOCK_S\|LOCK_ORDINARY`；首个更大记录 `LOCK_S\|LOCK_GAP` | `DB_DUPLICATE_KEY` | `unique_checks`（ON） |
| 二级唯一（在线 DDL） | 同上（`is_committed()==false`） | 同上 + `row0ins.cc:2950` | 同上 | 同上 | 索引标 corrupted，DML 成功，由 ALTER 报错 | — |
| 聚簇（在线 rebuild） | 聚簇索引 | `row_ins_duplicate_error_in_clust_online`（`row0ins.cc:2101`） | 比 `n_uniq + 2` 个字段 | 无（`BTR_NO_LOCKING_FLAG`） | `DB_DUPLICATE_KEY` / `DB_SUCCESS_LOCKED_REC` | — |
| 外键：子表 INSERT/UPDATE | 子表 `foreign_index` 触发 + 父表 `referenced_index` 定位 | `row_ins_check_foreign_constraint(true,...)`（`row0ins.cc:1369`） | `PAGE_CUR_GE` + `cmp_dtuple_rec`（前 `n_fields`） | 父表 `LOCK_IS` + 父行 `LOCK_S\|LOCK_REC_NOT_GAP` | `DB_NO_REFERENCED_ROW` | `foreign_key_checks`（ON） |
| 外键：父表 DELETE/UPDATE | 父表 `referenced_index` 触发 + 子表 `foreign_index` 定位 | `row_ins_check_foreign_constraint(false,...)`（调用于 `row0upd.cc:256`） | 同上 | 子表行 `LOCK_S`；级联时 `LOCK_X\|LOCK_REC_NOT_GAP` | `DB_ROW_IS_REFERENCED` / `DB_FOREIGN_DUPLICATE_KEY` | `foreign_key_checks`（ON） |

### 易混淆点

- **`allow_duplicates` 不是给在线 DDL 用的**——它只服务于内部临时表的 `disable_indexes()`；在线建索引靠"标 corrupted"来放宽。
- **RESTRICT = `type == 0`**（没有位标志），`NO ACTION` 是独立的位（16/32）。
- **`unique_checks=0` 不等于"跳过检查"**——只是允许 change-buffer 化，页已在 buffer pool 时检查照做。
- **外键列为 NULL 时不检查**（`MATCH SIMPLE`），这与"唯一索引允许多个 NULL"是两条独立的 NULL 语义。
- **外键索引不接受前缀索引**，且必须是严格最左前缀、顺序一致。
- **`row_ins_scan_sec_index_for_duplicate` 是插入前扫描**，不是插入后检查（源码里的 NOTE 是历史注释）。

### 一句话总结

B-tree 只提供"有序"和"可枚举"，唯一性语义是 row 层用 `n_uniq` + `up_match/low_match` + `cmp_dtuple_rec` 外挂上去的，代价是**插入前必须读页并加锁**（因此与 change buffer 互斥）；外键则把约束完全绑在两个索引指针上，所有检查、级联、`ALTER` 判定都在这两个索引上做 `PAGE_CUR_GE` 定位——没有索引，二者都无法实现。

---

## 参考

**官方文档**
- *MySQL 8.0 Reference Manual → 15.6.2.1 Clustered and Secondary Indexes*
- *MySQL 8.0 Reference Manual → 13.1.20.5 FOREIGN KEY Constraints*（`MATCH`、级联动作、限制）
- *MySQL 8.0 Reference Manual → 5.1.8 Server System Variables*（`unique_checks` / `foreign_key_checks`）

**论文**
- Codd, E. *A Relational Model of Data for Large Shared Data Banks*. CACM, 1970.（完整性约束的原始定义）
- Gray, J. & Reuter, A. *Transaction Processing: Concepts and Techniques*. 1993.（约束检查与并发控制的交互）

**相关文档**
- 索引类型与存储结构：[`types.md`](types.md)
- 唯一索引与 change buffer 的互斥规则：[`ibuf.md`](ibuf.md)
- 行锁、间隙锁与隐式锁转换：[`../infra/lock/transactional/innodb_trx_lock.md`](../infra/lock/transactional/innodb_trx_lock.md)
- 二级索引可见性与回表：[`../innodb/mvcc.md`](../innodb/mvcc.md)
- B-tree 插入与分裂：[`btr.md`](btr.md)
