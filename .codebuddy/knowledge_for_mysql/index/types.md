# 索引类型总览：语义、存储与源码标志

> 基于 MySQL 8.0.39 源码。本篇讲 **MySQL 有哪些索引类型、每种类型的语义与存储结构、以及在 `dict_index_t` 里怎么表达**。
>
> **边界**：B-tree 的结构与操作（搜索/分裂/合并/node pointer）见 [`btr.md`](btr.md)；索引访问时的优化（ICP/MRR/覆盖索引）见 [`access.md`](access.md)；索引承载的约束（唯一性检查、外键）见 [`constraint.md`](constraint.md)；R-tree 的空间语义见 [`../server/datatype/gis.md`](../server/datatype/gis.md)，全文倒排见 [`../feat/fts.md`](../feat/fts.md)。本篇只做**类型谱系与类型间差异**，各类型的完整机制指向专篇。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - 主线与基础构件
    - [类型标志体系：`dict_index_t::type`](#类型标志体系dict_index_ttype)
    - [`n_uniq` 与 `n_fields`：唯一性的粒度](#n_uniq-与-n_fields唯一性的粒度)
  - B-tree 族：主结构与三种基础类型
    - [聚簇索引（主键 / IOT）](#聚簇索引主键--iot)
    - [二级索引](#二级索引)
    - [唯一索引](#唯一索引)
  - B-tree 变体：列级修饰带来的类型
    - [降序索引](#降序索引)
    - [前缀索引](#前缀索引)
    - [功能索引与多值索引](#功能索引与多值索引)
  - 非 B-tree：专用存储结构
    - [全文索引（倒排）](#全文索引倒排)
    - [空间索引（R-tree）](#空间索引r-tree)
  - 元数据型
    - [不可见索引与隐藏索引](#不可见索引与隐藏索引)
- [相关的系统变量/状态变量](#相关的系统变量状态变量)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

MySQL 的"索引类型"有两层含义，理解这两层的分离是本篇的核心：

- **语义层**（用户可见，DDL 里写的东西）：主键、唯一、二级、降序、前缀、功能、多值、全文、空间、不可见；
- **实现层**（存储结构）：**B-tree**（绝大多数）、**R-tree**（空间）、**倒排**（全文）、Hash（仅内存 AHI 与 NDB 引擎）。

一个语义类型绑定一种存储结构：全文 → 倒排，空间 → R-tree，其余全部 → B-tree。

### 用途

- 加速访问（B-tree 系）；
- 承载约束（PRIMARY/UNIQUE，见 [`constraint.md`](constraint.md)）；
- 支持专门的检索形态（全文的 `MATCH AGAINST`、空间的 `MBRContains` 等）。

### 版本演进

| 版本 | 变化 |
|------|------|
| 8.0 | **降序索引**真正被支持（此前 `DESC` 在索引定义里被解析器忽略） |
| 8.0.13+ | **功能索引**（functional index，表达式索引） |
| 8.0.17 | **多值索引**（`CAST(... AS ... ARRAY)`） |
| 8.0.30 | GIPK（`sql_generate_invisible_primary_key`，需显式开启） |
| 8.0 全程 | 不可见索引（SQL 层元数据 `is_visible`） |

---

## 理论基础

### 设计思想与权衡

**1. 索引组织表（IOT）的取舍。** InnoDB 把聚簇索引的叶子页直接当作"行数据"：整张表就是主键的 B-tree。收益是主键访问零额外跳转；代价是**所有二级索引都要带上主键值**（叶子记录 = 键列 + 主键列），主键越长、越宽，二级索引越膨胀。这解释了"为什么推荐短整型自增主键"。

**2. 语义与实现的分离。** 唯一性**不**通过额外存储结构表达（`dict_index_t` 里没有"唯一索引专用的页格式"），而是靠 `n_uniq` + 插入前的重复检测（见 [`constraint.md`](constraint.md)）。这让"唯一索引"和"普通二级索引"的物理布局完全一致。

**3. 一种新类型 = 一次"降解"。** 功能索引被降解为"隐藏虚拟生成列上的普通二级索引"；多值索引被降解为"隐藏 `Field_typed_array` 虚拟列上的二级索引 + 一行产生多条索引记录"。InnoDB 侧**没有**为它们写专用的 B-tree 代码——这是最小的实现代价。

**4. 专用结构只给无法降解的需求。** 全文（倒排：词 → 文档列表）和空间（R-tree：MBR 层次包络）无法用有序 B-tree 表达，才引入完全不同的存储与插入路径（这二者的 DDL 构建也不走 `Builder` 批量建页）。

### ★ 为什么无主键表也要造一个隐藏聚簇索引（GEN_CLUST_INDEX）

InnoDB 是索引组织表（第 1 条）——**表就是一棵 B-tree**。所以"没有主键"在物理上是不成立的，MySQL 必须造一个键出来：

| 情况 | 聚簇索引的键 |
|---|---|
| 有显式 PRIMARY KEY | 用户主键 |
| 无非空唯一键 | `GEN_CLUST_INDEX`：引擎生成的 **6 字节隐藏 rowid**（单调递增） |
| 有 NOT NULL UNIQUE 键但无 PK | 该唯一键被**提升**为主键（见 [`construction.md`](construction.md)「为什么主键提升不重命名 KEY」） |

★ 两个约束决定了不能"干脆不要聚簇索引"：

1. **行必须有物理位置**：IOT 的行数据就存在聚簇索引的叶子页里，没有聚簇索引就没有存行的地方；
2. **二级索引需要一个稳定的行指针**：二级索引叶子记录要带"指向聚簇记录的值"（见 [`secondary.md`](secondary.md)）——没有主键就用 6 字节 rowid 顶上。

★ 代价（实务要点）：`GEN_CLUST_INDEX` 的 6 字节 rowid **完全由引擎掌控**，用户看不到也用不了；且它是**插入顺序递增**的，虽然对插入友好（顺序写），但**二级索引里存的都是这个无意义的 rowid**，无法通过它做任何业务定位。这也是"每张 InnoDB 表都应该有显式主键"的物理层理由（另一层理由是复制，见 [`../server/replication/replication.md`](../server/replication/replication.md)）。

#### 代码：`GEN_CLUST_INDEX` 是 0 个用户字段建出来的

创建现场（`storage/innobase/dict/dict0dd.cc:3206-3241`）：

```c
  /* Create the keys */
  if (m_form->s->keys == 0 || m_form->s->primary_key == MAX_KEY) {
    /* Create an index which is used as the clustered index;
    order the rows by the hidden InnoDB column DB_ROW_ID. */

    dict_index_t *index = dict_mem_index_create(
        m_table->name.m_name, "GEN_CLUST_INDEX", 0, DICT_CLUSTERED, 0);
    index->n_uniq = 0;

    dberr_t new_err =
        dict_index_add_to_cache(m_table, index, index->page, false);
    if (new_err != DB_SUCCESS) {
      error = HA_ERR_GENERIC;
      goto dd_error;
    }
```

/* 【注】★ 参数是 `DICT_CLUSTERED`（**裸值，没有 `DICT_UNIQUE`**）+ `n_fields = 0`，
   且 `n_uniq = 0`。这就是前面 `dict_index_is_auto_gen_clust()` 用 `type == DICT_CLUSTERED`
   等值判断能成立的原因。名字常量：`dict0mem.h:1046-1048` 的
   `const char innobase_index_reserve_name[] = "GEN_CLUST_INDEX";`。 */

系统列是在内部 builder 里补的（`storage/innobase/dict/dict0dict.cc:2957-3158`，节选）：

```c
/** Builds the internal dictionary cache representation for a clustered
 index, containing also system fields not defined by the user.
 @return own: the internal representation of the clustered index */
static dict_index_t *dict_index_build_internal_clust(
    const dict_table_t *table, /*!< in: table */
    dict_index_t *index)       /*!< in: user representation of
                               a clustered index */
{
  ...
  /* Create a new index object with certainly enough fields */
  dict_index_t *new_index =
      dict_mem_index_create(table->name.m_name, index->name, table->space,
                            index->type, index->n_fields + total_cols_in_table);

  /* Copy other relevant data from the old index struct to the new
  struct: it inherits the values */

  new_index->n_user_defined_cols = index->n_fields;

  new_index->id = index->id;

  /* Copy the fields of index */
  dict_index_copy(new_index, index, table, 0, index->n_fields);

  if (dict_index_is_unique(index)) {
    /* Only the fields defined so far are needed to identify
    the index entry uniquely */

    new_index->n_uniq = new_index->n_def;
  } else {
    /* Also the row id is needed to identify the entry */
    new_index->n_uniq = 1 + new_index->n_def;
  }
  ...
  /* Add ROW ID */
  if (!dict_index_is_unique(index)) {
    dict_index_add_col(new_index, table, table->get_sys_col(DATA_ROW_ID), 0,
                       true);
    set_phy_pos(table->get_sys_col(DATA_ROW_ID));
    trx_id_pos++;
  }

  /* Add TRX ID */
  dict_index_add_col(new_index, table, table->get_sys_col(DATA_TRX_ID), 0,
                     true);
  set_phy_pos(table->get_sys_col(DATA_TRX_ID));
```

/* 【注】★ 关键在那句 `if (!dict_index_is_unique(index))` ——**只有非唯一的隐藏聚簇索引
   才补 `DATA_ROW_ID`**，且此时 `n_uniq = 1 + n_def` 恰好把 rowid 算进唯一键。
   显式主键是 unique 的，所以**不会**补 rowid。这就是为什么"有主键的表看不到 DB_ROW_ID"。 */

### ★ 为什么要"不可见索引"这个语义

`ALTER TABLE ... ALTER INDEX idx INVISIBLE` 让索引对优化器不可见，但**物理上仍然存在、仍在维护**。为什么需要这种"半死不活"的状态：

- 约束：**删索引是不可逆的高风险操作**。删掉后发现某条查询崩了，重建索引在大表上要很久（可能几十分钟甚至小时级）；
- 不可见索引提供一个**可回滚的验证手段**：先置不可见 → 观察一段时间（业务无影响）→ 确认后删除。若发现问题，`VISIBLE` 一下立刻恢复（元数据操作，瞬间完成）；
- 代价：不可见期间，索引**仍然参与 DML 维护**（插入/更新/删除都要维护它），白付写入成本——所以它是**过渡状态**，不该长期保留。

★ 这与"延迟释放"（[`operations.md`](operations.md)）是同一种思路：**把不可逆的操作拆成"可逆的中间态 + 确认后的终态"**。

### ★ 为什么新类型总是"降解"而不是新增实现（深化）

第 3 条讲了功能索引 / 多值索引都被降解成"隐藏虚拟列上的普通二级索引"。这个策略在 MySQL 里反复出现——GIPK（隐藏主键）、功能索引、多值索引都是同一套路。为什么：

- 约束：**新增一种引擎索引类型的成本极高**——要改记录格式、比较器、B-tree 插入/分裂逻辑、统计采集、redo 类型、导入导出……；
- 而"隐藏列 + 已有索引机制"只需要改 **server 层的构造与优化器**，引擎侧零改动；
- 所以只要语义能被"表达为某种已有索引 + 隐藏数据"，MySQL 就一定选择降解。

★ 例外（第 4 条）：当语义**无法**用有序 B-tree 表达时（全文的"词→文档"、空间的"MBR 包含"），才不得不引入专用结构——这个判据很清晰：**能降解就降解，降解不了才造新的**。

### 理论溯源

- Bayer & McCreight，*Organization and Maintenance of Large Ordered Indexes*（1972）：B-tree 起源。
- Guttman，*R-Trees: A Dynamic Index Structure for Spatial Searching*（SIGMOD 1984）：R-tree 与 MBR 层次结构——空间索引的直接来源。
- 倒排索引（信息检索经典结构）：全文索引的来源，见 [`../feat/fts.md`](../feat/fts.md)。

### 算法与数据结构

- 索引记录：B-tree 记录 = 键列 +（二级索引追加主键列）；R-tree 记录 = MBR + 主键列；全文 = 辅助表里的 `(word, first_doc_id, ilist)`。
- 类型判定的统一入口是 `dict_index_t::type` 位域（10 bit）+ 少量布尔/枚举成员。

### 他库对比

| | InnoDB | PostgreSQL | MyISAM |
|---|---|---|---|
| 聚簇 | IOT（主键即数据） | 堆表（索引指向 ctid） | 堆表 |
| 二级索引 | 存主键值 | 存 ctid | 存文件偏移 |
| 空间 | R-tree | GiST/SP-GiST | R-tree |
| 全文 | 倒排（辅助表） | tsvector + GIN | 倒排 |
| 函数索引 | 8.0 支持（虚拟列降解） | 支持（表达式索引） | 不支持 |

---

## 核心实现

### 主线与基础构件

#### 类型标志体系：`dict_index_t::type`

```cpp
// storage/innobase/include/dict0mem.h:91-116
constexpr uint32_t DICT_CLUSTERED   = 1;    // 聚簇索引
constexpr uint32_t DICT_UNIQUE      = 2;    // 唯一索引
constexpr uint32_t DICT_IBUF        = 8;    // change buffer 自身的 B-tree
constexpr uint32_t DICT_CORRUPT     = 16;   // 损坏标记（持久化在 SYS_INDEXES.TYPE）
constexpr uint32_t DICT_FTS         = 32;   // 全文；"can't be combined with the other flags"
constexpr uint32_t DICT_SPATIAL     = 64;   // 空间；同上
constexpr uint32_t DICT_VIRTUAL     = 128;  // 索引含虚拟列（功能索引/多值索引都带）
constexpr uint32_t DICT_SDI         = 256;  // 仅内存结构的 SDI 索引
constexpr uint32_t DICT_MULTI_VALUE = 512;  // 多值索引
constexpr uint32_t DICT_IT_BITS     = 10;   // type 位域宽度
```

要点：

- 可组合位：`DICT_CLUSTERED`/`DICT_UNIQUE`/`DICT_VIRTUAL`/`DICT_MULTI_VALUE`；
- 语义互斥：`DICT_FTS`/`DICT_SPATIAL`（源码注释明确），其中 FTS 用**等值**判定（`index->type == DICT_FTS`），SPATIAL 用**位与**（`dict_index_is_spatial()`）；
- 判定函数全是自由函数，**不是** `dict_index_t` 的成员方法：

| 函数 | 实现 |
|---|---|
| `dict_index_t::is_clustered()` | `type & DICT_CLUSTERED` |
| `dict_index_t::is_multi_value()` | `type & DICT_MULTI_VALUE` |
| `dict_index_is_unique()` | `type & DICT_UNIQUE` |
| `dict_index_is_spatial()` | `type & DICT_SPATIAL` |
| `dict_index_has_virtual()` | `type & DICT_VIRTUAL` |
| `dict_index_has_desc()` | 遍历 `fields[i].is_ascending`，任一为 0 即 true |
| `dict_index_is_auto_gen_clust()` | **`type == DICT_CLUSTERED`（等值！唯一能区分"自动生成"的地方）** |

SQL → InnoDB 的映射在 `ha_innobase::create_index`（`ha_innodb.cc:11959-12126`）：`HA_SPATIAL → DICT_SPATIAL`、`HA_FULLTEXT → DICT_FTS`、`HA_NOSAME → DICT_UNIQUE`、`primary_key → DICT_CLUSTERED`、`HA_REVERSE_SORT → is_ascending=false`、`innobase_is_v_fld → DICT_VIRTUAL`、`innobase_is_multi_value_fld → DICT_MULTI_VALUE`。

#### `n_uniq` 与 `n_fields`：唯一性的粒度

```cpp
// storage/innobase/include/dict0dict.ic:688-716
static inline ulint dict_index_get_n_unique(const dict_index_t *index) {
  return static_cast<uint16_t>(index->n_uniq);
}
static inline ulint dict_index_get_n_unique_in_tree(const dict_index_t *index) {
  if (index->is_clustered()) {
    return (dict_index_get_n_unique(index));
  }
  return (static_cast<uint16_t>(dict_index_get_n_fields(index)));   // 二级索引：全部字段
}
```

- `n_uniq` = **逻辑唯一性**（不含多版本）；
- `n_unique_in_tree` = **B-tree 物理唯一性**：对二级索引返回 `n_fields`——承认"同一逻辑键在 B-tree 里可能有多条物理记录"（多次 UPDATE / delete-mark 后重插都会在二级索引留下记录）。这正是二级索引不存 `DB_TRX_ID`、必须靠页级粗筛 + 回表精判的根因（见 [`../innodb/mvcc.md`](../innodb/mvcc.md)）。

---

#### 索引键的比较与编码层：降序 / collation / 前缀 / NULL

所有索引类型的比较都汇聚到 `cmp_data` / `cmp_whole_field`，这一层决定了"索引里的顺序到底是什么"。

**① 降序索引：比较时取反，不是存储时编码取反**（已确认无任何写入端取反代码）。传递路径：`dict_field_t::is_ascending`（0=DESC）→ `cmp_dtuple_rec_with_match_low` 把它作为 `cmp_data` 的参数 → `cmp_whole_field` 末尾统一取反（`rem0cmp.cc:319-383`）：

```cpp
  if (!is_asc) { cmp = -cmp; }     // ← 降序：比较结果取反
  return (cmp);
```

逐字节比较路径同样在每个分支里 `is_ascending ? 1 : -1`。证据链的另一端：MIN_REC_FLAG 的处理注释明说 "independent of any ASC/DESC flags"——最左节点指针的"最小"语义不受 DESC 影响，这只有在"顺序由比较器决定、物理布局统一"的模型下才成立。**附带限制**：change buffering 只支持列全升序的索引（`rem0cmp.cc:675-676` 注释）。

**② 字符串比较与 collation**：入口 `innobase_mysql_cmp`（`rem0cmp.cc:75-116`）→ 实际比较函数是 `cs->coll->strnncollsp`（**不存在** `charset_compare` 这个符号）：

```cpp
if ((prtype & DATA_MYSQL_TYPE_MASK) == MYSQL_TYPE_STRING &&
    cs->pad_attribute == NO_PAD) {
  /* CHAR 字段取回时要剥尾空格；内部索引比较不走 Field 类，这里补上 */
  a_length = cs->cset->lengthsp(cs, (const char *)a, a_length);
  b_length = cs->cset->lengthsp(cs, (const char *)b, b_length);
}
return (cs->coll->strnncollsp(cs, a, a_length, b, b_length));
```

- **NO PAD（utf8mb4_0900_ai_ci 等）+ CHAR**：先 `lengthsp` 去尾空格再比；**PAD SPACE**：交给 `strnncollsp`（"sp" = space padding）；
- 关键差异：NO PAD 下 **VARCHAR 尾空格显著**（`'a'` ≠ `'a '`），PAD SPACE 下相等；同一索引里 CHAR 与 VARCHAR 的语义组合由此产生；
- 补位字符逻辑在 `cmp_get_pad_char`（`rem0cmp.cc:699-728`）：binary charset 不补（`ULINT_UNDEFINED` = 更长者更大），否则 `pad = 0x20` 短侧补空格逐字节比；
- `cmp_cols_are_equal` 要求两列 `dtype_get_charset_coll` 相同才可比较。

**③ 前缀索引**：`dict_field_t::prefix_len`（字节数；UTF-8 下 MySQL 传 `mbmaxlen × 前缀字符数`）。写入时截断（`row0row.cc:308-314`）：

```cpp
if (ind_field->prefix_len) {
  len = dtype_get_at_most_n_mbchars(     // ★ 保证不切断多字节字符
      col->prtype, col->mbminmaxlen, ind_field->prefix_len, len, ...);
  dfield_set_len(dfield, len);
}
```

比较只比前缀 → 索引顺序只反映前缀；"前缀相等但整列不同"由 **ICP / 回表后的 WHERE 兜底**（源码无针对前缀列的专门回表分支）。server 层 `sql/table.cc:758-761` 注释确认：**前缀索引仍可作覆盖索引**用于只比较/只输出前缀的场景，但输出的是截断值。

**④ NULL 的编码与比较**：可空列在记录头 nulls 位图占 1 位（大小 `UT_BITS_IN_BYTES(index->n_nullable)`，`rem0rec.cc:175-244`），**NULL 字段不占数据区、不写长度**。比较（`cmp_data`，`rem0cmp.cc:397-411`）：

```cpp
if (len1 == UNIV_SQL_NULL || len2 == UNIV_SQL_NULL) {
  if (len1 == len2) return (0);
  /* We define the SQL null to be the smallest possible value of a field. */
  return ((len1 == UNIV_SQL_NULL) == is_asc ? -1 : 1);
}
```

**NULL 最小**，且降序下翻转为最大。注意 `rem0cmp.cc:48-65` 文件头注释写的 "SQL null is bigger" 已过时，与代码矛盾——以代码为准。唯一索引与 NULL：`!nulls_equal` 时 entry 任一 unique 列为 NULL → 直接不冲突（`NULL != NULL`，`row0ins.cc:1905-1911`）。

### ★ 索引类型的三层表示（总纲）

索引类型在 8.0 里不是一套枚举，而是**三层各有一套**：

| 层 | 载体 | 谁在用 |
|---|---|---|
| SQL / DD | `enum ha_key_alg` + `dd::Index::enum_index_algorithm` | 优化器、DD、语法 |
| handler | `Table_flags` / `index_flags()` / `KEY::flags` | 能力声明、key part 判定 |
| InnoDB | `dict_index_t::type`（`DICT_*` 位） + `FIL_PAGE_*` 页类型 | 存储、分裂、页格式 |

#### 第一层：`enum ha_key_alg`（在 `include/my_base.h`，不是 `sql/handler.h`）

```c
enum ha_key_alg {
  /**
    Used for cases when key algorithm which is supported by SE can't be
    described by one of other classes from this enum (@sa Federated,
    PerfSchema SE, @sa dd::Index::IA_SE_SPECIFIC).

    @note Assigned as default value for key algorithm by parser, replaced by
          SEs default algorithm for keys in mysql_prepare_create_table().
  */
  HA_KEY_ALG_SE_SPECIFIC = 0,
  HA_KEY_ALG_BTREE = 1,   /* B-tree. */
  HA_KEY_ALG_RTREE = 2,   /* R-tree, for spatial searches */
  HA_KEY_ALG_HASH = 3,    /* HASH keys (HEAP, NDB). */
  HA_KEY_ALG_FULLTEXT = 4 /* FULLTEXT. */
};
```

/* 【注】★ `HA_KEY_ALG_UNDEF` **不存在**——8.0 改名 `HA_KEY_ALG_SE_SPECIFIC`（首值 0）。
   注释解释了它的用途：**解析器给的算法默认值**，在 `mysql_prepare_create_table()`
   里被各引擎的默认算法替换掉。 */

DD 侧的两套枚举（`sql/dd/types/index.h:60-72`）：

```c
  enum enum_index_type  // similar to Keytype in sql_class.h but w/o FOREIGN_KEY
  { IT_PRIMARY = 1,
    IT_UNIQUE,
    IT_MULTIPLE,
    IT_FULLTEXT,
    IT_SPATIAL };
  enum enum_index_algorithm  // similar to ha_key_alg
  { IA_SE_SPECIFIC = 1,
    IA_BTREE,
    IA_RTREE,
    IA_HASH,
    IA_FULLTEXT };
```

两层之间的双向 switch（`sql/dd_table_share.cc:201-224`，DD→SQL；`sql/dd/dd_table.cc:783-807` 是逆）：

```c
static enum ha_key_alg dd_get_old_index_algorithm_type(
    dd::Index::enum_index_algorithm type) {
  switch (type) {
    case dd::Index::IA_SE_SPECIFIC:
      return HA_KEY_ALG_SE_SPECIFIC;

    case dd::Index::IA_BTREE:
      return HA_KEY_ALG_BTREE;

    case dd::Index::IA_RTREE:
      return HA_KEY_ALG_RTREE;

    case dd::Index::IA_HASH:
      return HA_KEY_ALG_HASH;

    case dd::Index::IA_FULLTEXT:
      return HA_KEY_ALG_FULLTEXT;

    default:
      assert(!"Should not hit here"); /* purecov: deadcode */
  }

  return HA_KEY_ALG_SE_SPECIFIC;
}
```

#### key part 的存储格式：`enum ha_base_keytype`

`include/my_base.h:437-464`——**它描述的是"这个 key part 怎么编码"，不是"索引是什么类型"**：

```c
/* The following is parameter to ha_create(); keytypes */

enum ha_base_keytype {
  HA_KEYTYPE_END = 0,
  HA_KEYTYPE_TEXT = 1,   /* Key is sorted as letters */
  HA_KEYTYPE_BINARY = 2, /* Key is sorted as unsigned chars */
  HA_KEYTYPE_SHORT_INT = 3,
  HA_KEYTYPE_LONG_INT = 4,
  HA_KEYTYPE_FLOAT = 5,
  HA_KEYTYPE_DOUBLE = 6,
  HA_KEYTYPE_NUM = 7, /* Not packed num with pre-space */
  HA_KEYTYPE_USHORT_INT = 8,
  HA_KEYTYPE_ULONG_INT = 9,
  HA_KEYTYPE_LONGLONG = 10,
  HA_KEYTYPE_ULONGLONG = 11,
  HA_KEYTYPE_INT24 = 12,
  HA_KEYTYPE_UINT24 = 13,
  HA_KEYTYPE_INT8 = 14,
  /* Varchar (0-255 bytes) with length packed with 1 byte */
  HA_KEYTYPE_VARTEXT1 = 15,   /* Key is sorted as letters */
  HA_KEYTYPE_VARBINARY1 = 16, /* Key is sorted as unsigned chars */
  /* Varchar (0-65535 bytes) with length packed with 2 bytes */
  HA_KEYTYPE_VARTEXT2 = 17,   /* Key is sorted as letters */
  HA_KEYTYPE_VARBINARY2 = 18, /* Key is sorted as unsigned chars */
  HA_KEYTYPE_BIT = 19
};

#define HA_MAX_KEYTYPE 31 /* Must be log2-1 */
```

/* 【注】★ 注意 `TEXT` vs `BINARY`、`VARTEXT1`/`VARTEXT2` 这种区分——
   它决定的是**排序规则（collation 参与与否）与长度打包宽度（1 字节还是 2 字节）**，
   这是同一个列在不同字符集下 key part 长度不一样的原因。 */

#### 第二层：handler 的能力声明

`Table_flags`（`sql/handler.h:210-274`，节选与索引相关的）：

```c
/*
  Can the storage engine handle spatial data.
  Used to check that no spatial attributes are declared unless
  the storage engine is capable of handling it.
*/
#define HA_CAN_GEOMETRY (1 << 4)
/*
  Is the storage engine capable of defining an index of a prefix on a
  BLOB attribute.
*/
#define HA_CAN_INDEX_BLOBS (1 << 10)
/*
  Can't define a table without primary key (and cannot handle a table
  with hidden primary key)
*/
#define HA_REQUIRE_PRIMARY_KEY (1 << 12)
#define HA_CAN_RTREEKEYS (1 << 17)
/*
  Does the storage engine support fulltext indexes.
*/
#define HA_CAN_FULLTEXT (1 << 21)
```

以及 8.0 新增的一批（`sql/handler.h:329-515`）：

```c
#define HA_CAN_BIT_FIELD (1 << 28)
#define HA_ANY_INDEX_MAY_BE_UNIQUE (1 << 30)
#define HA_CAN_FULLTEXT_EXT (1LL << 39)   /* Engine supports extended fulltext API */
#define HA_CAN_FULLTEXT_HINTS (1LL << 43) /* Handler supports FULLTEXT hints */
#define HA_GENERATED_COLUMNS (1LL << 46)  /* Handler supports Generated Columns */
#define HA_CAN_INDEX_VIRTUAL_GENERATED_COLUMN (1LL << 47)
#define HA_DESCENDING_INDEX (1LL << 48)   /* Supports descending indexes */
#define HA_SUPPORTS_GEOGRAPHIC_GEOMETRY_COLUMN (1LL << 50)
#define HA_MULTI_VALUED_KEY_SUPPORT (1LL << 55) /* Supports multi-valued index */
```

★ **纠错**：`HA_CLUSTERED_INDEX` **不存在**（全仓 0 命中）；`HA_GENERATED_COLUMN`（单数）真名是 `HA_GENERATED_COLUMNS`；
`HA_KEYREAD_ONLY` 是 **`index_flags()` 位（= 64）**，不是 `Table_flags`；
`HA_SPATIAL` / `HA_FULLTEXT` 是 `KEY::flags` 位（`include/my_base.h`），不在 `handler.h`。

`index_flags()`（`sql/handler.h:517-577`）：

```c
#define HA_READ_NEXT 1 /* TODO really use this flag */
#define HA_READ_PREV 2
#define HA_READ_ORDER 4
#define HA_READ_RANGE 8
#define HA_ONLY_WHOLE_INDEX 16
#define HA_TABLE_SCAN_ON_NULL 32
#define HA_KEYREAD_ONLY 64
#define HA_KEY_SCAN_NOT_ROR 128
#define HA_DO_INDEX_COND_PUSHDOWN 256 /* Supports Index Condition Pushdown */
```

`KEY::flags`（`include/my_base.h:466-527`）：

```c
/** Do not allow duplicate records. */
#define HA_NOSAME 1
...
/** Full-text key. */
#define HA_FULLTEXT (1 << 7)
...
/** Spatial key. */
#define HA_SPATIAL (1 << 10)
...
/** Key was automatically created to support Foreign Key constraint. */
#define HA_GENERATED_KEY (1 << 13)

/* The combination of the above can be used for key type comparison. */
#define HA_KEYFLAG_MASK                                                       \
  (HA_NOSAME | HA_PACK_KEY | HA_AUTO_KEY | HA_BINARY_PACK_KEY | HA_FULLTEXT | \
   HA_UNIQUE_CHECK | HA_SPATIAL | HA_NULL_ARE_EQUAL | HA_GENERATED_KEY)

/** Fulltext index uses [pre]parser */
#define HA_USES_PARSER (1 << 14)
```

#### 第三层：InnoDB `dict_index_t::type` 的位标志

`storage/innobase/include/dict0mem.h:91-116`（**逐字完整**）：

```c
/** Type flags of an index: OR'ing of the flags is allowed to define a
combination of types */
/** @{ */
/** clustered index; for other than  auto-generated clustered indexes, also
 DICT_UNIQUE will be set */
constexpr uint32_t DICT_CLUSTERED = 1;
/** unique index */
constexpr uint32_t DICT_UNIQUE = 2;
/** insert buffer tree */
constexpr uint32_t DICT_IBUF = 8;
/** bit to store the corrupted flag  in SYS_INDEXES.TYPE */
constexpr uint32_t DICT_CORRUPT = 16;
/** FTS index; can't be combined with the other flags */
constexpr uint32_t DICT_FTS = 32;
/** SPATIAL index; can't be combined with the other flags */
constexpr uint32_t DICT_SPATIAL = 64;
/** Index on Virtual column */
constexpr uint32_t DICT_VIRTUAL = 128;
/* Tablespace dictionary Index. Set only in in-memory index structure. */
constexpr uint32_t DICT_SDI = 256;
/** Multi-value index */
constexpr uint32_t DICT_MULTI_VALUE = 512;

/** number of bits used for SYS_INDEXES.TYPE */
constexpr uint32_t DICT_IT_BITS = 10;
/** @} */
```

成员声明（`:1091-1092`）：

```c
  /** index type (DICT_CLUSTERED, DICT_UNIQUE, DICT_IBUF, DICT_CORRUPT) */
  unsigned type : DICT_IT_BITS;
```

/* 【注】★ 三个要点：
   ① **位标志，可 OR**——`DICT_CLUSTERED | DICT_UNIQUE` 是常态（自建主键）；
   ② `DICT_FTS` 与 `DICT_SPATIAL` 的注释明说 **"can't be combined with the other flags"**；
   ③ **数值 4 空缺**——★ `DICT_UNIVERSAL` / `DICT_OBSOLETE` 在本树**都不存在**（历史遗留位）。
   ④ 位域只有 **10 bit**（`DICT_IT_BITS`），所以最多再扩到 512。 */

判定函数分散两处（`dict0mem.h:1325-1348` + `dict0dict.ic:107-171`）：

```c
  /* Check whether the index is the clustered index
  @return nonzero for clustered index, zero for other indexes */

  bool is_clustered() const {
    ut_ad(magic_n == DICT_INDEX_MAGIC_N);

    return (type & DICT_CLUSTERED);
  }

  /** Check whether the index is the multi-value index
  @return nonzero for multi-value index, zero for other indexes */
  bool is_multi_value() const {
    ut_ad(magic_n == DICT_INDEX_MAGIC_N);

    return (type & DICT_MULTI_VALUE);
  }
```

```c
/** Check if index is auto-generated clustered index.
@return true if index is auto-generated clustered index. */
static inline bool dict_index_is_auto_gen_clust(const dict_index_t *index) {
  return (index->type == DICT_CLUSTERED);
}

/** Check whether the index is unique.
 @return nonzero for unique index, zero for other indexes */
static inline ulint dict_index_is_unique(
    const dict_index_t *index) /*!< in: index */
{
  return (index->type & DICT_UNIQUE);
}

/** Check whether the index is a Spatial Index.
 @return        nonzero for Spatial Index, zero for other indexes */
static inline ulint dict_index_is_spatial(
    const dict_index_t *index) /*!< in: index */
{
  return (index->type & DICT_SPATIAL);
}

/** Check whether the index is the insert buffer tree.
 @return nonzero for insert buffer, zero for other indexes */
static inline ulint dict_index_is_ibuf(
    const dict_index_t *index) /*!< in: index */
{
  return (index->type & DICT_IBUF);
}
```

/* 【注】★ `dict_index_is_auto_gen_clust()` 用的是 **`type == DICT_CLUSTERED`（等值）**，
   而不是 `&`——因为自建主键是 `DICT_CLUSTERED | DICT_UNIQUE`，
   只有**自动生成的**隐藏聚簇索引才是"裸 `DICT_CLUSTERED`"。这个细节是区分二者的唯一判据。
   另：`dict_index_is_clust` / `dict_index_is_fts` **不存在** → 真名 `is_clustered()` / `type & DICT_FTS`。 */

#### 页类型与索引类型的对应

`storage/innobase/include/fil0fil.h:1207-1215`——**索引页用的是 17853~17855 这组大数**：

```c
/** File page types (values of FIL_PAGE_TYPE) @{ */
/** B-tree node */
constexpr page_type_t FIL_PAGE_INDEX = 17855;

/** R-tree node */
constexpr page_type_t FIL_PAGE_RTREE = 17854;

/** Tablespace SDI Index page */
constexpr page_type_t FIL_PAGE_SDI = 17853;
```

判定（`fil0fil.h:1313-1317`）：

```c
/** Check whether the page type is index (Btree or Rtree or SDI) type */
inline bool fil_page_type_is_index(page_type_t page_type) {
  return page_type == FIL_PAGE_INDEX || page_type == FIL_PAGE_SDI ||
         page_type == FIL_PAGE_RTREE;
}
```

/* 【注】★ 为什么索引页的数值这么怪（17855）而其它页从 0 开始（UNDO_LOG=2、INODE=3…）？
   因为早期页类型字段曾被写入"垃圾值"，索引页用大数可以**与垃圾值区分开**——
   见 `FIL_PAGE_TYPE_UNKNOWN = 13` 的注释："garbage in FIL_PAGE_TYPE is replaced
   with this value when flushing pages"。 */

#### ★ 两层对接：真正的"翻译"在这里

★ `ha_innobase::index_type()` **不存在**（基类虚函数在 8.0 已移除）。InnoDB 侧声明默认算法与接受范围（`ha_innodb.h:98-109`）：

```c
  enum ha_key_alg get_default_index_algorithm() const override {
    return HA_KEY_ALG_BTREE;
  }

  /** Check if SE supports specific key algorithm. */
  bool is_index_algorithm_supported(enum ha_key_alg key_alg) const override {
    /* This method is never used for FULLTEXT or SPATIAL keys.
    We rely on handler::ha_table_flags() to check if such keys
    are supported. */
    assert(key_alg != HA_KEY_ALG_FULLTEXT && key_alg != HA_KEY_ALG_RTREE);
    return key_alg == HA_KEY_ALG_BTREE;
  }
```

/* 【注】★ 那条注释很关键：**FULLTEXT / SPATIAL 不走 `is_index_algorithm_supported()`**，
   它们的能力检查是 `ha_table_flags()` 里的 `HA_CAN_FULLTEXT` / `HA_CAN_RTREEKEYS` / `HA_CAN_GEOMETRY`。
   这两类索引在 SQL 层走的是另一条判据链。 */

**SQL `KEY::flags` → InnoDB `dict_index_t::type`** 的翻译（`storage/innobase/dict/dict0dd.cc:2953-2985`）：

```c
  if (key.flags & HA_SPATIAL) {
    ut_ad(!table->is_intrinsic());
    type = DICT_SPATIAL;
    ut_ad(n_fields == 1);
  } else if (key.flags & HA_FULLTEXT) {
    ut_ad(!table->is_intrinsic());
    type = DICT_FTS;
    n_uniq = 0;
  } else if (key_num == form->primary_key) {
    ut_ad(key.flags & HA_NOSAME);
    ut_ad(n_uniq > 0);
    type = DICT_CLUSTERED | DICT_UNIQUE;
  } else {
    type = (key.flags & HA_NOSAME) ? DICT_UNIQUE : 0;
  }

  ut_ad(!!(type & DICT_FTS) == (n_uniq == 0));

  dict_index_t *index =
      dict_mem_index_create(table->name.m_name, key.name, 0, type, n_fields);
```

/* 【注】★ 四条分支的顺序就是优先级：**SPATIAL > FULLTEXT > 主键 > 普通二级**。
   且 `DICT_FTS` 的 `n_uniq = 0`——全文索引没有"唯一"概念，这也是 `ut_ad` 断言的内容。
   虚拟列/多值位在同函数后面追加（`dict0dd.cc:3006-3015`：`index->type |= DICT_VIRTUAL;` / `|= DICT_MULTI_VALUE;`）。 */

per-index 能力（`ha_innodb.cc:6361-6370`）——**FULLTEXT 索引直接返回 0**：

```c
ulong ha_innobase::index_flags(uint key, uint, bool) const {
  if (table_share->key_info[key].algorithm == HA_KEY_ALG_FULLTEXT) {
    return (0);
  }

  ulong flags = HA_READ_NEXT | HA_READ_PREV | HA_READ_ORDER | HA_READ_RANGE |
                HA_KEYREAD_ONLY | HA_DO_INDEX_COND_PUSHDOWN;
```

hton 级（`ha_innodb.cc:5173-5177`）——注意**这里没有索引类型相关的 flag**：

```c
  innobase_hton->flags = HTON_SUPPORTS_EXTENDED_KEYS |
                         HTON_SUPPORTS_FOREIGN_KEYS | HTON_SUPPORTS_ATOMIC_DDL |
                         HTON_CAN_RECREATE | HTON_SUPPORTS_SECONDARY_ENGINE |
                         HTON_SUPPORTS_TABLE_ENCRYPTION |
                         HTON_SUPPORTS_GENERATED_INVISIBLE_PK;
```

### B-tree 族：主结构与三种基础类型

#### 聚簇索引（主键 / IOT）

**语法与三种形态：**

```sql
CREATE TABLE t (a INT PRIMARY KEY, b INT);          -- 用户主键
CREATE TABLE t (a INT);                             -- 无主键 → GEN_CLUST_INDEX（6B DB_ROW_ID）
-- sql_generate_invisible_primary_key=ON 时：
CREATE TABLE t (a INT);                             -- 生成 my_row_id（bigint unsigned AUTO_INCREMENT INVISIBLE）
```

**构建要点**（`dict_index_build_internal_clust`，`dict0dict.cc:2960-3158`）：

```cpp
if (dict_index_is_unique(index)) {
  new_index->n_uniq = new_index->n_def;      // 用户主键：n_uniq = 主键列数，不需要 DB_ROW_ID
} else {
  new_index->n_uniq = 1 + new_index->n_def;  // 自动生成簇：+1 = 追加的 DB_ROW_ID
}
...
if (!dict_index_is_unique(index)) {
  dict_index_add_col(new_index, table, table->get_sys_col(DATA_ROW_ID), 0, true);  // 只有自动生成簇才加
}
dict_index_add_col(new_index, table, table->get_sys_col(DATA_TRX_ID), 0, true);    // 总是加
if (!table->is_intrinsic()) {
  dict_index_add_col(new_index, table, table->get_sys_col(DATA_ROLL_PTR), 0, true);
}
// 把表里剩下的所有列追加进来 —— IOT 的实现证据：
for (size_t i = 0; i < table->get_n_user_cols(); i++) {
  if (indexed[col->ind]) continue;
  dict_index_add_col(new_index, table, col, 0, true);
}
```

记录内部布局：`[用户主键列...] [DB_ROW_ID] [DB_TRX_ID] [DB_ROLL_PTR] [其余全部用户列...]`。前缀列不参与 `indexed[]` 标记，因此其完整值仍会被追加——**聚簇索引永远存完整行**。

`trx_id_offset`：若主键列全定长且无前缀，可算出 `DB_TRX_ID` 的固定字节偏移，读可见性时免解析变长列；否则置 0。

**三种主键形态对照：**

| | 用户主键 | GEN_CLUST_INDEX | GIPK |
|---|---|---|---|
| `type` | `DICT_CLUSTERED\|DICT_UNIQUE`=3 | `DICT_CLUSTERED`=1 | `DICT_CLUSTERED\|DICT_UNIQUE`=3 |
| `is_auto_gen_clust()` | false | **true** | false |
| 记录含 `DB_ROW_ID` | 否 | **是** | 否 |
| 二级索引回表用 | 用户 PK | 6B ROW_ID | `my_row_id` |

> **事实纠正**：GIPK 在 8.0.39 默认 **OFF**（`sys_vars.cc:7307`，`DEFAULT(false)`），需 `SET sql_generate_invisible_primary_key=ON`；分区表不支持（`sql_gipk.cc:113-120`）。它是**服务层**生成的普通主键，到 InnoDB 就是普通用户主键。

#### 二级索引

**构建要点**（`dict_index_build_internal_non_clust`，`dict0dict.cc:3163-3255`）——"二级索引叶子存主键值"的实现：

```cpp
new_index = dict_mem_index_create(..., index->n_fields + 1 + clust_index->n_uniq);  // 预留容量
...
for (i = 0; i < clust_index->n_uniq; i++) {        // ★ 追加聚簇索引的 n_uniq 个列
  field = clust_index->get_field(i);
  if (!indexed[field->col->ind]) {
    dict_index_add_col(new_index, table, field->col, field->prefix_len, field->is_ascending);
  } else if (dict_index_is_spatial(index)) {
    dict_index_add_col(new_index, table, field->col, field->prefix_len, field->is_ascending);
  }
}
if (dict_index_is_unique(index)) {
  new_index->n_uniq = index->n_fields;      // 唯一：只算用户键列
} else {
  new_index->n_uniq = new_index->n_def;     // 非唯一：键列 + 追加 PK 列
}
```

注意 3229-3230 行传入的是**聚簇索引字段的 `is_ascending`**：追加的主键列沿用聚簇索引方向（通常 ASC），即使二级索引自身是 DESC。

**为什么不存 `DB_TRX_ID`**：只追加了 `n_uniq` 个主键列，没有 `DATA_TRX_ID`/`DATA_ROLL_PTR`。于是二级索引的 MVCC 只能：① 页级粗筛 `PAGE_MAX_TRX_ID`；② 否则回表用聚簇记录的 `DB_TRX_ID` 精判（详见 [`../innodb/mvcc.md`](../innodb/mvcc.md)）。

#### 唯一索引

结构上与非唯一二级索引**完全相同**，唯一性由 `n_uniq`（不含追加 PK）+ 插入前重复检测表达。

**与 change buffer 的互斥**（`ibuf_should_try`，`ibuf0ibuf.ic:114-130`）：

```cpp
return (innodb_change_buffering != IBUF_USE_NONE && ibuf->max_size != 0 &&
        index->space != dict_sys_t::s_dict_space_id &&
        !index->is_clustered() && !dict_index_is_spatial(index) &&
        !dict_index_has_desc(index) &&
        index->table->quiesce == QUIESCE_NONE &&
        (ignore_sec_unique || !dict_index_is_unique(index)) &&      // ★
        srv_force_recovery < SRV_FORCE_NO_IBUF_MERGE);
```

`ignore_sec_unique` 由 `btr_op != BTR_INSERT_OP` 决定：

| 操作 | `btr_op` | `ignore_sec_unique` | 唯一索引能否缓存 |
|---|---|---|---|
| INSERT（需查重） | `BTR_INSERT_OP` | false | **不能**（必须读页查重） |
| INSERT（忽略唯一检查） | `BTR_INSERT_IGNORE_UNIQUE_OP` | true | 能 |
| DELETE-MARK | `BTR_DELMARK_OP` | true | **能** |
| PURGE DELETE | `BTR_DELETE_OP` | true | **能** |

语义原因：INSERT 必须**先确认不存在相同键**，缓存而不读页就无法查重；DELETE-MARK/PURGE 本来就要定位已存在的记录，缓存只是延迟 I/O，不破坏约束。

---

### ★ 建树：`btr_create()` 一个函数建 B-tree 和 R-tree

★ `btr0create.cc` / `btr0page.cc` **这两个文件在本树不存在**。真身分别在 `btr/btr0btr.cc` 与 `page/page0page.cc`。

函数头注释（`storage/innobase/include/btr0btr.h:270-279`）：

```c
/** Create the root node for a new index tree.
@param[in]      type                    Type of the index
@param[in]      space                   Space where created
@param[in]      index_id                Index id
@param[in]      index                   Index tree
@param[in,out]  mtr                     Mini-transaction
@return page number of the created root
@retval FIL_NULL if did not succeed */
ulint btr_create(ulint type, space_id_t space, space_index_t index_id,
                 dict_index_t *index, mtr_t *mtr);
```

**页类型在这里决定**（`storage/innobase/btr/btr0btr.cc:832-952`，节选关键段）：

```c
  uint16_t page_create_type;
  if (dict_index_is_spatial(index)) {
    page_create_type = FIL_PAGE_RTREE;
  } else if (dict_index_is_sdi(index)) {
    page_create_type = FIL_PAGE_SDI;
  } else {
    page_create_type = FIL_PAGE_INDEX;
  }

  /* Create a new index page on the allocated segment page */
  page_zip = buf_block_get_page_zip(block);

  if (page_zip) {
    page = page_create_zip(block, index, 0, 0, mtr, page_create_type);
  } else {
    page = page_create(block, mtr, dict_table_is_comp(index->table),
                       page_create_type);
    /* Set the level of the new index page */
    btr_page_set_level(page, nullptr, 0, mtr);
  }

  /* Set the index id of the page */
  btr_page_set_index_id(page, page_zip, index_id, mtr);

  /* Set the next node and previous node fields */
  btr_page_set_next(page, page_zip, FIL_NULL, mtr);
  btr_page_set_prev(page, page_zip, FIL_NULL, mtr);
  ...
  /* We reset the free bits for the page to allow creation of several
  trees in the same mtr, otherwise the latch on a bitmap page would
  prevent it because of the latching order. ... */
  if (!(type & DICT_CLUSTERED) && !index->table->is_temporary()) {
    ibuf_reset_free_bits(block);
  }

  /* In the following assertion we test that two records of maximum
  allowed size fit on the root page: this fact is needed to ensure
  correctness of split algorithms */

  ut_ad(page_get_max_insert_size(page, 2) > 2 * BTR_PAGE_MAX_REC_SIZE);
```

/* 【注】★ 这解释了"为什么 R-tree 也走 `btr_create()`"：整个函数**只有页类型那三行分支**，
   其余（建两个 segment、初始化 root page、设 `PAGE_LEVEL=0`、写 `PAGE_INDEX_ID`、清兄弟指针）
   对 B-tree 与 R-tree **完全相同**。
   ★ 末尾那条 `ut_ad` 是分裂算法正确性的前提断言：**根页必须能放下两条最大记录**，否则分裂无从谈起。
   ★ 还有一处 ibuf 相关：`!(type & DICT_CLUSTERED)` 才 `ibuf_reset_free_bits()`——聚簇索引不进 change buffer。 */

真正落盘的是 `page_create_low()`（`storage/innobase/page/page0page.cc:304-355`），
`page_create()` 本身只是"写 redo + 转发"：

```c
/** Create an uncompressed B-tree or R-tree or SDI index page.
@return pointer to the page */
page_t *page_create(buf_block_t *block, mtr_t *mtr, ulint comp,
                    page_type_t page_type) {
  page_create_write_log(buf_block_get_frame(block), mtr, comp, page_type);
  return (page_create_low(block, comp, page_type));
}
```

```c
/** The index page creation function.
@return pointer to the page */
static page_t *page_create_low(buf_block_t *block, ulint comp,
                               page_type_t page_type) {
  page_t *page;
  ...
  ut_ad(page_type == FIL_PAGE_INDEX || page_type == FIL_PAGE_RTREE ||
        page_type == FIL_PAGE_SDI);

  fil_page_set_type(page, page_type);

  memset(page + PAGE_HEADER, 0, PAGE_HEADER_PRIV_END);
  page[PAGE_HEADER + PAGE_N_DIR_SLOTS + 1] = 2;
  page[PAGE_HEADER + PAGE_DIRECTION + 1] = PAGE_NO_DIRECTION;

  if (comp) {
    ... /* PAGE_N_HEAP=0x80(compact 标记)、PAGE_HEAP_NO_USER_LOW、
           memcpy(infimum_supremum_compact)、目录槽 SUPREMUM/INFIMUM */
  } else {
    ... /* redundant 版 infimum/supremum */
  }

  return (page);
}
```

/* 【注】★ 页类型的 redo 也分流（`page0page.cc:260-279`）：
   `FIL_PAGE_INDEX`→`MLOG_COMP_PAGE_CREATE`、`FIL_PAGE_RTREE`→`MLOG_COMP_PAGE_CREATE_RTREE`、
   `FIL_PAGE_SDI`→`MLOG_COMP_PAGE_CREATE_SDI`。**R-tree 和 SDI 有专属的建页 redo 类型**——
   这一点和 LOB 正好相反（LOB 没有专属 redo 类型）。 */

### 索引内存对象的创建：`dict_mem_index_create()`

★ `dict0mem.cc` **不存在**，真身在 **`storage/innobase/dict/mem.cc:277-319`**：

```c
/** Creates an index memory object.
 @return own: index object */
dict_index_t *dict_mem_index_create(
    const char *table_name, /*!< in: table name */
    const char *index_name, /*!< in: index name */
    ulint space,            /*!< in: space where the index tree is
                            placed, ignored if the index is of
                            the clustered type */
    ulint type,             /*!< in: DICT_UNIQUE,
                            DICT_CLUSTERED, ... ORed */
    ulint n_fields)         /*!< in: number of fields */
{
  dict_index_t *index;
  mem_heap_t *heap;

  ut_ad(table_name && index_name);

  heap = mem_heap_create(DICT_HEAP_SIZE, UT_LOCATION_HERE);

  index = static_cast<dict_index_t *>(mem_heap_zalloc(heap, sizeof(*index)));

  new (&index->fields_array)(decltype(index->fields_array))();
  dict_mem_fill_index_struct(index, heap, table_name, index_name, space, type,
                             n_fields);

  dict_index_zip_pad_mutex_create_lazy(index);

  if (type & DICT_SPATIAL) {
    mutex_create(LATCH_ID_RTR_SSN_MUTEX, &index->rtr_ssn.mutex);
    index->rtr_track = static_cast<rtr_info_track_t *>(
        mem_heap_alloc(heap, sizeof(*index->rtr_track)));
    mutex_create(LATCH_ID_RTR_ACTIVE_MUTEX,
                 &index->rtr_track->rtr_active_mutex);
    index->rtr_track->rtr_active =
        ut::new_withkey<rtr_info_active>(UT_NEW_THIS_FILE_PSI_KEY);
  }

  return (index);
}
```

/* 【注】★ 空间索引在这里有**专属初始化**：额外的 `rtr_ssn.mutex`（SSN = split sequence number）
   与 `rtr_track->rtr_active_mutex`（活跃查询跟踪）。这是 SPATIAL 索引独有的两套锁——
   因为 R-tree 的查询需要跟踪"哪些页已被分裂过"。 */

### 进 dictionary cache：四种索引的分水岭

`dict_index_add_to_cache()`（`dict0dict.cc:2321-2335`）只是一层转发：

```c
dberr_t dict_index_add_to_cache(dict_table_t *table, dict_index_t *index,
                                page_no_t page_no, bool strict) {
  ut_ad(!dict_sys_mutex_own());
  return (
      dict_index_add_to_cache_w_vcol(table, index, nullptr, page_no, strict));
}
```

真正实体里的三路分派（`storage/innobase/dict/dict0dict.cc:2435-2478`）：

```c
  if (index->type == DICT_FTS) {
    new_index = dict_index_build_internal_fts(table, index);
  } else if (index->is_clustered()) {
    new_index = dict_index_build_internal_clust(table, index);
  } else {
    new_index = dict_index_build_internal_non_clust(table, index);
  }

  /* Set the n_fields value in new_index to the actual defined
  number of fields in the cache internal representation */

  new_index->n_fields = new_index->n_def;
```

/* 【注】★ 这三行是 **FTS / 聚簇 / 二级（含 SPATIAL、虚拟列、多值）** 的分水岭。
   注意 SPATIAL **不走** `build_internal_fts`——它走 `build_internal_non_clust()`，
   因为空间索引本质上是"带 MBR 的二级索引"。 */

真正建树的位置（`storage/innobase/dict/dict0crea.cc:390-452`）——**FTS 明确不建 B-tree**：

```c
dberr_t dict_create_index_tree_in_mem(dict_index_t *index, trx_t *trx) {
  mtr_t mtr;
  ulint page_no = FIL_NULL;

  ut_ad(!dict_sys_mutex_own());
  ...
  if (index->type == DICT_FTS) {
    /* FTS index does not need an index tree */
    return (DB_SUCCESS);
  }

  const bool missing =
      index->table->ibd_file_missing || dict_table_is_discarded(index->table);

  if (missing) {
    index->page = FIL_NULL;
    index->trx_id = trx->id;

    return (DB_SUCCESS);
  }

  mtr_start(&mtr);

  if (index->table->is_temporary()) {
    mtr_set_log_mode(&mtr, MTR_LOG_NO_REDO);
  }

  dberr_t err = DB_SUCCESS;

  page_no = btr_create(index->type, index->space, index->id, index, &mtr);

  index->page = page_no;
  index->trx_id = trx->id;

  mtr_commit(&mtr);
```

/* 【注】★ 一句 `/* FTS index does not need an index tree */` 点破了全文索引的本质：
   **FTS 索引在聚簇索引上没有任何"树"**——它的全部内容在 6 张辅助表里（见下节）。 */

### B-tree 变体：列级修饰带来的类型

#### 降序索引

标志字段是 `dict_field_t::is_ascending`（**0=DESC，1=ASC**），不是 `is_descending`：

```cpp
// storage/innobase/include/dict0mem.h:913-938
struct dict_field_t {
  dict_col_t *col;
  id_name_t name;
  unsigned prefix_len : 12;
  unsigned fixed_len : 10;
  unsigned is_ascending : 1;     /*!< 0=DESC, 1=ASC */
};
```

**降序的实现在比较器里——把每列比较结果取反**（`rem0cmp.cc:770-861`）：

```cpp
const bool is_ascending = dict_index_is_ibuf(index) || index->fields[cur_field].is_ascending;
...
if (dtuple_f_len == UNIV_SQL_NULL) {
  if (rec_f_len == UNIV_SQL_NULL) goto next_field;
  ret = is_ascending ? -1 : 1;              // ★ NULL 最小：DESC 时反号
  goto order_resolved;
}
...
if (dtuple_byte < rec_byte) {
  ret = is_ascending ? -1 : 1;              // ★ 逐字节比较结果反号
} else if (dtuple_byte > rec_byte) {
  ret = is_ascending ? 1 : -1;
}
```

关键点：

1. **不是"改变扫描方向"**，而是物理顺序本身被翻转——`KEY(a DESC)` 上 forward scan 得到的就是降序序列，无需反向扫描；
2. **SQL NULL 的位置也翻转**：DESC 列里 NULL 变"最大"；
3. **最左 node pointer 的 `REC_INFO_MIN_REC_FLAG` 独立于方向**（`rem0cmp.cc:615-626`）：它恒被定义为小于任何其他 node pointer，否则降序索引的树结构约定会冲突；
4. **不能用 change buffer**：`ibuf_should_try` 里 `!dict_index_has_desc(index)`，因为 ibuf 里存的是升序语义的紧凑元组，没有记录每列方向。

#### 前缀索引

`dict_field_t::prefix_len`（12 bit，**字节数**；UTF-8 下 MySQL 传的是 `mbmaxlen × 前缀字符数`）。判定"是否前缀"靠比较 `key_part->length` 与列 `pack_length()`，而非 `HA_PART_KEY_SEG`（注释说后者"does not seem to be properly set by MySQL"）。数值类型不允许前缀（`ER_WRONG_TYPE_FOR_COLUMN_PREFIX_IDX_FLD`），多值列不支持前缀。

三个连带影响：

1. **聚簇索引仍存完整列**（`dict0dict.cc:3107-3112`：`prefix_len != 0` 的列不标记 `indexed`，于是完整值在 3124 行被再次追加）；
2. **`trx_id_offset` 失效**（`dict0dict.cc:3067-3072`：主键含前缀列时强制置 0）；
3. **不能做覆盖索引、不能消除 ORDER BY**——索引里只有前 N 字节，超出部分既取不到也不保证有序。

#### 功能索引与多值索引

**功能索引**在服务层被降解为"隐藏虚拟生成列上的二级索引"（`sql/sql_table.cc:7742-7891`）：

```cpp
cr->hidden = dd::Column::enum_hidden_type::HT_HIDDEN_SQL;
cr->stored_in_db = false;
gcol_info->set_field_stored(false);       // VIRTUAL，不落盘
cr->gcol_info = gcol_info;                // 表达式 = KEY((a+b)) 里的 a+b
```

列名是"key 名 + key part 编号的哈希"。限制：**不能作为 PRIMARY KEY**（`ER_FUNCTIONAL_INDEX_PRIMARY_KEY`）、**不能是 FULLTEXT/SPATIAL**、不能是 BLOB/TEXT/GEOMETRY/JSON。InnoDB 侧只看到 `DICT_VIRTUAL`，**没有专门的"功能索引"代码路径**。

**多值索引**在功能索引基础上再进一步：隐藏列是 `Field_typed_array`（`MYSQL_TYPE_TYPED_ARRAY`，`sql/field.h:4134-4162`），索引额外带 `DICT_MULTI_VALUE`。**一行产生 N 条索引记录**（N = 数组元素数）——这是它与普通二级索引最本质的区别：

```cpp
// storage/innobase/row/row0ins.cc:3260-3287
static dberr_t row_ins_sec_index_multi_value_entry(dict_index_t *index, dtuple_t *entry,
                                                   uint32_t &multi_val_pos, que_thr_t *thr) {
  Multi_value_entry_builder_insert mv_entry_builder(index, entry);
  for (dtuple_t *mv_entry = mv_entry_builder.begin(multi_val_pos);
       mv_entry != nullptr; mv_entry = mv_entry_builder.next()) {
    err = row_ins_sec_index_entry(index, mv_entry, thr, false);   // ★ 逐元素复用普通插入
    if (err != DB_SUCCESS) {
      multi_val_pos = mv_entry_builder.last_multi_value_position();  // 失败时记断点，下次续传
      return (err);
    }
  }
  multi_val_pos = 0;
  return (err);
}
```

builder 的注释点明实现要点："It simply **replace the pointers** to the multi-value field data for each different value"——不重建 tuple，只换指针，零拷贝。UPDATE 场景用 `Multi_value_entry_builder_normal`，靠 `bitset` 只处理变化的元素（新旧数组里相同的元素不必删了再插）。一个多值索引**只能有一个多值列**（`dict0mem.h:1643` 注释 "Only one multi-value field"）。

**UPDATE 差量更新：`innobase_get_multi_value_and_diff`**（`ha_innodb.cc:9241`，调用链 `ha_innobase::update_row` → `calc_row_difference`；触发条件 = 多值虚拟列新旧值都非 NULL 且二进制变化，此时 `multi_value_calc_by_diff = true`）：

```cpp
/* 新旧数组都解析为 json_binary::Value，再各自 innobase_store_multi_value 物化
   成 multi_value_data（升序排列——服务端 Field_typed_array 保证） */
if (old_field->len == UNIV_NO_INDEX_VALUE || new_field->len == UNIV_NO_INDEX_VALUE)
  return;                              // 空数组：不建 bitset（后续全量处理）
old_mv->alloc_bitset(heap);            // bitset 全置 1（= 需处理）
new_mv->alloc_bitset(heap);
while (old_counter < ... && new_counter < ...) {
  int res = old_v.element(old_counter).eq(new_v.element(new_counter));
  if (res == 0) {                      // 双指针归并：两数组共有
    old_mv->bitset->set(old_counter++, false);   // ★ 清零 = 不变，跳过
    new_mv->bitset->set(new_counter++, false);
  } else if (res < 0) { ++old_counter; }   // 仅旧有：保持 1（需删）
  else                { ++new_counter; }   // 仅新有：保持 1（需插）
}
```

**bitset 语义**（每元素 **1 bit**，不是 2 位；`alloc_bitset` 先 `set()` 全 1）：**1 = 该元素需要处理**（旧数组独有 → 删该二级项；新数组独有 → 插），**0 = 两数组共有 → 不变跳过**；方向由所在数组决定，无第三种状态。`bitset == nullptr`（空数组/INSERT）= 无差量信息 → 全量处理。bitset 随多值字段**序列化进 undo**（`Multi_value_logger::log`，UPDATE 时算出的 bitset 与旧数组一起落 undo），purge/rollback/online-DDL 回放时原样读回——所以 purge 的差量删除与在线 UPDATE 语义一致。

**消费点**（统一经 `Multi_value_entry_builder_normal::skip()` 状态机——`while (m_pos < num_v && !bitset->test(m_pos)) ++m_pos;`）：

| 场景 | 函数 | selected |
|---|---|---|
| 在线 UPDATE 删旧/插新 | `row_upd_multi_sec_index_entry`（断点续传 `del_multi_val_pos`/`upd_multi_val_pos`） | `!(UPDATE_ALL_SEC \|\| non_mv_upd)` |
| 整行 DELETE | `row_upd_del_multi_sec_index_entry` | false（全删） |
| purge | `row_purge_remove_multi_sec_if_poss` | 整行删 false / UPDATE `!non_mv_upd` |
| rollback | `row_undo_mod_upd_exist_multi_sec` / `row_undo_ins_remove_multi_sec` | `!non_mv_upd` / 全量 |
| online DDL 回放 | `apply_delete_multi_value` / `row_log_table_apply_update` | `!non_mv_upd` |
| INSERT | `Multi_value_entry_builder_insert` | 无 bitset，全量 |

**数据载体与比较**：

```cpp
// storage/innobase/include/data0data.h:384-408
struct multi_value_data {
  const void **datap;      // 指向各元素的指针数组
  uint32_t *data_len;      // 每个元素的长度
  uint64_t *conv_buf;      // 整型元素的转换缓冲
  uint32_t num_v;          // 元素个数
  uint32_t num_alc;        // 已分配容量
  Bitset *bitset;          // UPDATE 时标记"哪些元素需要处理"
};
```

比较不走普通路径——`cmp_dtuple_rec_with_match_low`（`rem0cmp.cc:661-673`）对多值字段用 `mv_data->has(type, rec_b_ptr, rec_f_len)`（判断该记录的值是否在数组内），而非逐字节 `cmp_data`。另有两个特殊长度标记（`data0data.h:581-595`）：

- `s_multi_value_virtual_col_length_marker = 0xFF`：多值虚拟列的长度标记，用于识别 undo 里的多值列；
- `s_multi_value_no_index_value = 0x0`（无值，映射 `UNIV_NO_INDEX_VALUE`）、`s_multi_value_null = 0x1`（NULL，映射 `UNIV_SQL_NULL`）。

**与优化器的交互**（识别点全在 range optimizer 的 `get_func_mm_tree`，`range_analysis.cc:553`）：

1. **哪些谓词能用**：`Item_func_member_of`（注意**没有** `Item_func_json_member_of` 这个类名）、`Item_func_json_contains`、`Item_func_json_overlaps`。唯一判定是 predicand 为 `Field_typed_array`（`predicand->returns_array()`）。
2. **`MEMBER OF` 被降级成等值**（`range_analysis.cc:621-651`）：把 predicand 求值为 JSON、`field->coerce_json_value()` 类型强转后，**临时置 `table->const_table = true`**，伪装成"field op 常量"的 `EQ_FUNC` 谓词交给通用路径 `get_mm_parts` 生成 SEL_TREE。
3. **`JSON_OVERLAPS`/`JSON_CONTAINS` 生成 N 个等值 range 的 OR**（`get_func_mm_tree_from_json_overlaps_contains`，463-535 行）：每个非 null 元素一次 `coerce_json_value` + `get_mm_parts(EQ_FUNC)`，逐个 `tree_or()` 并入；去重就在这里做（`wr.remove_duplicates`，字符串数组按列 charset）；前导 `J_NULL` 跳过（null 元素不进索引）。**即"每个数组元素一个 range"**。
4. **ref vs range**：等值 `5 MEMBER OF (...)` 最终走 **ref**（`Index lookup`，测试基线 `explain_tree.result` 证实）——server 传来的是**单值 key**，`ha_innobase::index_read` 对多值索引**没有任何特殊分支**，照常 B-tree 定位（每个元素本来就是一条独立物理记录）；`JSON_OVERLAPS/CONTAINS`（N 个 range 的 OR）走 range。
5. **AND 合并的语义坑**（`range_optimizer/tree.cc:960-965`）：两个不相交 range 对多值索引**不代表恒假**——`1 member of(f) AND 2 member of(f)` 对 `f=[1,2]` 为真，必须走 `and_all_keys` 而非普通的矛盾消解。
6. **同一行命中两次的问题与 unique filter**：一行 `[1,2]` 在 range 1 和 range 2 各命中一次。`RefIterator::Init()` / `IndexRangeScanIterator::Init()` / DS-MRR 的 `dsmrr_init` 都会在 `HA_MULTI_VALUED_KEY` 时发 `HA_EXTRA_ENABLE_UNIQUE_RECORD_FILTER`——创建 `Unique_on_insert(ref_length)`，**按 rowid 去重**（"same row returned twice" 消除）；Index Merge 场景则禁用 filter（由 merge 自身去重）。
7. **HA_MULTI_VALUED_KEY 的连带限制**（`ha_innobase::index_flags`，`ha_innodb.cc:6391`）：关闭 `HA_READ_ORDER`（不能按索引序扫描）与 `HA_KEYREAD_ONLY`（不能只读索引列——虚拟列值不在二级索引里）→ **不能覆盖索引、不能 ORDER BY 走索引**；`handler::compare_key` 对 MV 索引跳过比较（MRR 期间虚拟列未更新，TODO 注明"Disable MRR on MV index"）。
8. **EXPLAIN 的打印**：range 输出 `<值> MEMBER OF (<原始 JSON 表达式>)`（`append_range`，`range_optimizer.cc:1536`——从 `gcol_info->expr_item` 剥掉 `CAST(... AS ... ARRAY)` 外壳）；代价按"N 个普通 range 叠加"走通用模型，无多值专用公式。

---

### 非 B-tree：专用存储结构

#### 全文索引（倒排）

`dict_index_t` 里只有元描述（`n_uniq = 0`，不参与 B-tree 排序/唯一语义），真正的倒排数据在 **11 张辅助表**（每张是独立的 InnoDB 表）：

```cpp
// storage/innobase/include/fts0fts.h:105-109
constexpr size_t FTS_NUM_AUX_INDEX  = 6;    // 每个 FTS 索引一套 index_1..index_6
constexpr size_t FTS_NUM_AUX_COMMON = 5;    // 整表一套：being_deleted(/_cache)、config、deleted(/_cache)
```

- **6 张 INDEX 表**：按首字符值分档（`fts_index_selector[] = {9,"index_1"}, {65,"index_2"}, ...`），主键 `(word, first_doc_id)`，`ilist` 是 BLOB，存 `[doc_id, position...]` 的变长编码——**这就是倒排列表**；另有 `last_doc_id`/`doc_count` 用于跳过与统计。
- **5 张 COMMON 表**：`deleted`/`deleted_cache`（已删但倒排项未清理的 doc_id）、`being_deleted`/`being_deleted_cache`、`config`（含 `FTS_SYNCED_DOC_ID` 等）。
- **`FTS_DOC_ID`**：未显式定义时由 DD 层自动加隐藏列 + **基表上真正的 B-tree 唯一索引** `FTS_DOC_ID_INDEX`（`dict_index_t::hidden = true`），它不占 11 张辅助表的名额。
- **插入路径完全绕过 B-tree**：`row0ins.cc:3568` 的 `if (node->index->type != DICT_FTS)` 把 FTS 索引跳过，改走 `fts_trx_add_op(trx, table, doc_id, FTS_INSERT/FTS_DELETE, ...)` → 先写 FTS cache，由 sync/optimize 异步刷到辅助表。

#### 空间索引（R-tree）

记录第 0 字段是 **MBR**（不是原始几何数据）：

```cpp
// storage/innobase/row/row0ins.cc:3323-3346
double mbr[SPDIMS * 2];                    // 2 维 × (min,max) = 4 个 double
get_mbr_from_store(srs, dptr, dlen, SPDIMS, mbr, srid);
dfield_write_mbr(field, mbr);
```

与 B-tree 的四处本质差异：

1. **非叶子节点只有 2 个字段**（MBR + page no），常量 `DICT_INDEX_SPATIAL_NODEPTR_SIZE = 1`；
2. **搜索模式是 `PAGE_CUR_RTREE_INSERT`**（插入位置由"MBR 最小扩大代价"决定，不是有序位置）；
3. **插入后必须上溯扩大祖先 MBR**（`rtr_ins_enlarge_mbr`）——B-tree 插入不改变祖先键值，R-tree 改变；
4. **DDL 构建不能自底向上排序建页**，只能用 `RTree_inserter` 批量 tuple 逐条插入。

**插入路径与 B-tree 的完整差异**（`row0ins.cc:2872-2897`）——这段是 R-tree 插入的骨架：

```cpp
if (dict_index_is_spatial(index)) {
  rtr_init_rtr_info(&rtr_info, false, &cursor, index, false);   // ① R-tree 搜索上下文（B-tree 没有）
  rtr_info_update_btr(&cursor, &rtr_info);
  btr_cur_search_to_nth_level(index, 0, entry, PAGE_CUR_RTREE_INSERT, ...);   // ② 不是 PAGE_CUR_LE

  if (mode == BTR_MODIFY_LEAF && rtr_info.mbr_adj) {
    mtr_commit(&mtr);
    rtr_clean_rtr_info(&rtr_info, true);
    rtr_init_rtr_info(&rtr_info, false, &cursor, index, false);
    rtr_info_update_btr(&cursor, &rtr_info);
    mtr_start(&mtr);
    search_mode &= ~BTR_MODIFY_LEAF;
    search_mode |= BTR_MODIFY_TREE;                              // ③ 上溯调整 → 必须升级为悲观模式
    btr_cur_search_to_nth_level(index, 0, entry, PAGE_CUR_RTREE_INSERT, ...);
    mode = BTR_MODIFY_TREE;
  }
} else {
  btr_cur_search_to_nth_level(index, 0, entry, PAGE_CUR_LE, search_mode, ...);   // B-tree 常规
}
...
if (cursor.flag == BTR_CUR_INSERT_TO_IBUF) {
  ut_ad(!dict_index_is_spatial(index));      // ④ 空间索引绝不可能进 ibuf
  goto func_exit;
}
```

插入完成后再上溯扩大祖先 MBR（`row0ins.cc:3019-3021`）：

```cpp
if (err == DB_SUCCESS && dict_index_is_spatial(index) && rtr_info.mbr_adj) {
  err = rtr_ins_enlarge_mbr(&cursor, &mtr);      // 三种插入路径后都要调
}
```

R-tree 核心函数（`gis0rtree.cc` / `gis0rtree.ic`）：`rtr_page_cal_mbr`（算页 MBR）、`rtr_split_page_move_rec_list`（**按 MBR 分组分裂**，非中点）、`rtr_ins_enlarge_mbr`、`rtr_adjust_upper_level`、`rtr_merge_and_update_mbr`。

限制：列必须 `NOT NULL`（源码侧 `row0ins.cc:3405-3407`：几何数据长度不足返回 `DB_CANT_CREATE_GEOMETRY_OBJECT`；SQL 侧 `ER_SPATIAL_CANT_HAVE_NULL`）；不支持虚拟列/功能索引；不能进 change buffer（`ibuf_should_try` + `row0ins.cc:2831` 不设 `BTR_INSERT` + `row0ins.cc:2914` 断言 + `btr0cur.cc:826` 断言）。

---

### ★ FTS：一个索引 = 6 张倒排分区表 + 5 张公共表

★ `fts0create.cc` **不存在**。真身在 `storage/innobase/fts/fts0fts.cc`。函数头注释里就是 schema：

```c
/** Creates the column specific ancillary tables needed for supporting an
FTS index on the given table. row_mysql_lock_data_dictionary must have
been called before this.

All FTS AUX Index tables have the following schema.
CREATE TABLE $FTS_PREFIX_INDEX_[1-6](
        word            VARCHAR(FTS_MAX_WORD_LEN),
        first_doc_id    INT NOT NULL,
        last_doc_id     UNSIGNED NOT NULL,
        doc_count       UNSIGNED INT NOT NULL,
        ilist           VARBINARY NOT NULL,
        UNIQUE CLUSTERED INDEX ON (word, first_doc_id))
@return DB_SUCCESS or error code */
dberr_t fts_create_index_tables(trx_t *trx, dict_index_t *index) {
```

建 6 张表的循环（`fts0fts.cc:2262-2309`）：

```c
dberr_t fts_create_index_tables_low(trx_t *trx, dict_index_t *index,
                                    const char *table_name,
                                    table_id_t table_id) {
  ...
  fts_table.type = FTS_INDEX_TABLE;
  fts_table.index_id = index->id;
  fts_table.table_id = table_id;
  fts_table.parent = table_name;
  fts_table.table = index->table;

  for (i = 0; i < FTS_NUM_AUX_INDEX && error == DB_SUCCESS; ++i) {
    dict_table_t *new_table;

    /* Create the FTS auxiliary tables that are specific
    to an FTS index. We need to preserve the table_id %s
    which fts_parse_sql() will fill in for us. */
    fts_table.suffix = fts_get_suffix(i);

    new_table = fts_create_one_index_table(trx, index, &fts_table, heap);

    if (new_table == nullptr) {
      error = DB_FAIL;
      break;
    }
    ...
  }
```

**6 张分区表按 word 首字符区间切分**（`fts0fts.cc:126-158`）：

```c
/** FTS auxiliary table prefix that are common to all FT indexes.*/
const char *FTS_PREFIX = "fts_";

/** FTS auxiliary table prefix that are common to all FT indexes.*/
const char *FTS_PREFIX_5_7 = "FTS_";

/** FTS auxiliary table suffixes that are common to all FT indexes. */
const char *fts_common_tables[] = {"being_deleted", "being_deleted_cache",
                                   "config",        "deleted",
                                   "deleted_cache", nullptr};

const char *FTS_SUFFIX_BEING_DELETED = fts_common_tables[0];
const char *FTS_SUFFIX_BEING_DELETED_CACHE = fts_common_tables[1];
const char *FTS_SUFFIX_CONFIG = fts_common_tables[2];
const char *FTS_SUFFIX_DELETED = fts_common_tables[3];
const char *FTS_SUFFIX_DELETED_CACHE = fts_common_tables[4];
...
/** FTS auxiliary INDEX split intervals. */
const fts_index_selector_t fts_index_selector[] = {
    {9, "index_1"},  {65, "index_2"}, {70, "index_3"}, {75, "index_4"},
    {80, "index_5"}, {85, "index_6"}, {0, nullptr}};
```

数量与列长常量（`storage/innobase/include/fts0fts.h:102-140`）：

```c
/** The number of FTS index partitions for a fulltext index. */
constexpr size_t FTS_NUM_AUX_INDEX = 6;

/** The number of FTS AUX common table for a fulltext index. */
constexpr size_t FTS_NUM_AUX_COMMON = 5;
...
/** Number of columns in FTS AUX Tables */
#define FTS_DELETED_TABLE_NUM_COLS 1
#define FTS_CONFIG_TABLE_NUM_COLS 2
#define FTS_AUX_INDEX_TABLE_NUM_COLS 5

/** DELETED_TABLE(doc_id BIGINT UNSIGNED) */
#define FTS_DELETED_TABLE_COL_LEN 8
/** CONFIG_TABLE(key CHAR(50), value CHAR(200)) */
#define FTS_CONFIG_TABLE_KEY_COL_LEN 50
#define FTS_CONFIG_TABLE_VALUE_COL_LEN 200

#define FTS_INDEX_WORD_LEN FTS_MAX_WORD_LEN
#define FTS_INDEX_FIRST_DOC_ID_LEN 8
#define FTS_INDEX_LAST_DOC_ID_LEN 8
#define FTS_INDEX_DOC_COUNT_LEN 4
/* BLOB COLUMN, 0 means VARIABLE SIZE */
#define FTS_INDEX_ILIST_LEN 0
```

/* 【注】① ★ 只有 `FTS_NUM_AUX_INDEX = 6` 与 `FTS_NUM_AUX_COMMON = 5` 两个真名，
   **没有** `FTS_*_INDEX_1..6` 这种宏；② 分区边界 9/65/70/75/80/85 是 word 首字符的
   ASCII 值区间（9=tab 以下、65='A'…）——**这是按字符范围分片，不是 hash**；
   ③ 5 张公共表是 `being_deleted` / `being_deleted_cache` / `config` / `deleted` /
   `deleted_cache`，其中 `deleted*` 存"已删但未清的 doc_id"（逻辑删除），
   `being_deleted*` 存"正在清理的"，`config` 存 `FTS_LAST_OPTIMIZED_WORD` 等状态。 */

单张表的列定义现场（`fts0fts.cc:1972-2038`）：

```c
  dict_mem_table_add_col(
      new_table, heap, "word",
      charset == &my_charset_latin1 ? DATA_VARCHAR : DATA_VARMYSQL,
      field->col->prtype, FTS_INDEX_WORD_LEN, true);

  dict_mem_table_add_col(new_table, heap, "first_doc_id", DATA_INT,
                         DATA_NOT_NULL | DATA_UNSIGNED,
                         FTS_INDEX_FIRST_DOC_ID_LEN, true);

  dict_mem_table_add_col(new_table, heap, "last_doc_id", DATA_INT,
                         DATA_NOT_NULL | DATA_UNSIGNED,
                         FTS_INDEX_LAST_DOC_ID_LEN, true);

  dict_mem_table_add_col(new_table, heap, "doc_count", DATA_INT,
                         DATA_NOT_NULL | DATA_UNSIGNED, FTS_INDEX_DOC_COUNT_LEN,
                         true);

  /* The precise type calculation is as follows:
  least significant byte: MySQL type code (not applicable for sys cols)
  second least : DATA_NOT_NULL | DATA_BINARY_TYPE
  third least  : the MySQL charset-collation code (DATA_MTYPE_MAX) */

  dict_mem_table_add_col(new_table, heap, "ilist", DATA_BLOB,
                         (DATA_MTYPE_MAX << 16) | DATA_UNSIGNED | DATA_NOT_NULL,
                         FTS_INDEX_ILIST_LEN, true);
```

/* 【注】★ `ilist` 是 `DATA_BLOB`——**倒排列表就是一段变长二进制**（doc_id + position 的
   增量编码，见 `fts_cache_node_add_positions()`）。所以"倒排索引"在 InnoDB 里
   **不是一棵树，而是一张表的 BLOB 列**。 */

#### `FTS_DOC_ID`：8 字节隐藏列 + 隐藏唯一索引

```c
/** "NULL" value of a document id. */
#define FTS_NULL_DOC_ID 0

/** FTS hidden column that is used to map to and from the row */
#define FTS_DOC_ID_COL_NAME "FTS_DOC_ID"

/** The name of the index created by FTS */
#define FTS_DOC_ID_INDEX_NAME "FTS_DOC_ID_INDEX"

#define FTS_DOC_ID_INDEX_NAME_LEN 16

/** Doc ID is a 8 byte value */
#define FTS_DOC_ID_LEN 8
```

自动创建的现场（`storage/innobase/dict/dict0dd.cc:3299-3313`）：

```c
      case FTS_NOT_EXIST_DOC_ID_INDEX:
        dict_index_t *doc_id_index;
        doc_id_index = dict_mem_index_create(
            m_table->name.m_name, FTS_DOC_ID_INDEX_NAME, 0, DICT_UNIQUE, 1);
        doc_id_index->add_field(FTS_DOC_ID_COL_NAME, 0, true);

        dberr_t new_err = dict_index_add_to_cache(m_table, doc_id_index,
                                                  doc_id_index->page, false);
        ...
        doc_id_index = UT_LIST_GET_LAST(m_table->indexes);
        doc_id_index->hidden = true;
```

/* 【注】★ 这里 `type` 是**裸 `DICT_UNIQUE`**（没有 `DICT_CLUSTERED`），且最后标 `hidden = true`。
   所以 `FTS_DOC_ID_INDEX` 是一张**隐藏的二级唯一索引**——这也是为什么显式建
   `FTS_DOC_ID` 主键能省掉它。 */

#### 分词与写入

```c
/** Tokenize a document.
@param[in,out]  doc     document to tokenize
@param[out]     result  tokenization result
@param[in]      parser  pluggable parser */
static void fts_tokenize_document(fts_doc_t *doc, fts_doc_t *result,
                                  st_mysql_ftparser *parser) {
  ut_a(!doc->tokens);
  ut_a(doc->charset);

  doc->tokens = rbt_create_arg_cmp(sizeof(fts_token_t), innobase_fts_text_cmp,
                                   doc->charset);

  if (parser != nullptr) {
    fts_tokenize_param_t fts_param;

    fts_param.result_doc = (result != nullptr) ? result : doc;
    fts_param.add_pos = 0;

    fts_tokenize_by_parser(doc, parser, &fts_param);
  } else {
    ulint inc;

    for (ulint i = 0; i < doc->text.f_len; i += inc) {
      inc = fts_process_token(doc, result, i, 0);
      ut_a(inc > 0);
    }
  }
}
```

/* 【注】★ 两条分支：内建分词是 `fts_process_token()` 逐字符切；
   装了 ngram / MeCab 等插件 parser 时走 `fts_tokenize_by_parser()`。 */

写入路径：先按 `FTS_DOC_ID` 定位 → 分词 → 进内存 cache → 超阈值 sync：

```c
      fts_cache_add_doc(table->fts->cache, get_doc->index_cache, doc_id,
                        doc.tokens);
      ...
      if (cache->total_size > fts_max_cache_size / 5 || fts_need_sync) {
        fts_sync(cache->sync, true, false, false);
      }
```

/* 【注】★ 阈值是 `fts_max_cache_size / 5`，不是整个 cache 满才刷——
   留 4/5 余量避免写入尖峰打满。 */

#### 优化：合并同一 word 的多段 ilist

```c
/** Run OPTIMIZE on the given FTS index. Note: this can take a very long
 time (hours).
 @return DB_SUCCESS if all OK */
[[nodiscard]] static dberr_t fts_optimize_index(
    fts_optimize_t *optim, /*!< in: optimize instance */
    dict_index_t *index)   /*!< in: table with one FTS index */
{
  ...
  /* We need to read the last word optimized so that we start from
  the next word. */
  ...
  error = fts_optimize_index_read_words(optim, index, &word);
  ...
    /* Read the first word to optimize from the Zip buffer. */
    if (!fts_zip_read_word(optim->zip, &word)) {
      optim->done = true;
    } else {
      fts_optimize_words(optim, index, &word);
    }
  ...
```

/* 【注】★ "take a very long time (hours)" 是上游自己的警告。机制是**按 word 分批**
   （批次大小 = `innodb_ft_num_word_optimize`，默认 2000）读 word → 合并该 word 的
   多段 ilist → 写回，并在 `config` 表里记 `FTS_LAST_OPTIMIZED_WORD` 以支持续跑。 */

### ★ SPATIAL：R-tree 存的是 MBR，不是键值

★ `rtr_create()` **不存在**（全仓 6 处命中全是另一个符号 `rtr_create_rtr_info()`，
它只是建一次查询的运行时上下文，**不建树**）。**R-tree 的根页就是 `btr_create()` 建的**
（见上文 `dict_index_is_spatial(index) → FIL_PAGE_RTREE`）。

MBR 结构体（`sql/gis/rtree_support.h:39-49`——注意在 **`sql/gis/`**，不在 InnoDB）：

```c
/// In memory representation of a minimum bounding rectangle
typedef struct rtr_mbr {
  /// minimum on x
  double xmin;
  /// maximum on x
  double xmax;
  /// minimum on y
  double ymin;
  /// maximum on y
  double ymax;
} rtr_mbr_t;
```

**MBR 就是记录的第 0 个字段**（`storage/innobase/include/gis0rtree.ic:34-91`）——这段是"R-tree 节点存 MBR"的硬证据：

```c
/** Sets the child node mbr in a node pointer. */
static inline void rtr_page_cal_mbr(
    const dict_index_t *index, /*!< in: index */
    const buf_block_t *block,  /*!< in: buffer block */
    rtr_mbr_t *rtr_mbr,        /*!< out: MBR encapsulates the page */
    mem_heap_t *heap)          /*!< in: heap for the memory
                               allocation */
{
  ...
  rtr_mbr->xmin = DBL_MAX;
  rtr_mbr->ymin = DBL_MAX;
  rtr_mbr->xmax = -DBL_MAX;
  rtr_mbr->ymax = -DBL_MAX;

  mbr = reinterpret_cast<double *>(rtr_mbr);
  ...
  do {
    /* The mbr address is in the first field. */
    field = rec_get_nth_field(index, rec, offsets, 0, &len);

    ut_ad(len == DATA_MBR_LEN);
    inc = 0;
    for (uint i = 0; i < SPDIMS; i++) {
      bmin = mach_double_read(field + inc);
      bmax = mach_double_read(field + inc + sizeof(double));

      amin = mbr + i * SPDIMS;
      amax = mbr + i * SPDIMS + 1;

      if (*amin > bmin) *amin = bmin;
      if (*amax < bmax) *amax = bmax;

      inc += 2 * sizeof(double);
    }

    rec = page_rec_get_next(rec);
    ...
  } while (!page_rec_is_supremum(rec));
}
```

/* 【注】★ `rec_get_nth_field(rec, offsets, 0)` ——**第 0 个字段**，且 `len == DATA_MBR_LEN`
   （= 4 个 double = 32 字节）。父节点里"指向子页的记录"存的就是子页的 MBR，
   通过遍历子页所有记录取 min/max 累出来。 */

比较函数真名 `mbr_equal_cmp()`（不是 `mbr_equal()`），`sql/gis/rtree_support.cc:109-121`：

```c
bool mbr_equal_cmp(const dd::Spatial_reference_system *srs, rtr_mbr_t *a,
                   rtr_mbr_t *b) {
  // These points should not have initialized values at this point,
  // which are min == DBL_MAX and max == -DBL_MAX.
  assert(a->xmin <= a->xmax && a->ymin <= a->ymax);
  assert(b->xmin <= b->xmax && b->ymin <= b->ymax);

  bool result = false;
  try {
    gis::Equals equals(srs ? srs->semi_major_axis() : 0.0,
                       srs ? srs->semi_minor_axis() : 0.0);
    if (srs == nullptr || srs->is_cartesian()) {
      gis::Cartesian_box a_box(gis::Cartesian_point(a->xmin, a->ymin),
      ...
```

/* 【注】★ 比较要带 **SRS**（空间参考系）——笛卡尔与地理坐标系的面积/相等判定**不是同一套公式**。 */

#### 分裂：按"面积扩大最小"，不是按键值中点

★ 真名 `rtr_page_split_and_insert()`（`storage/innobase/gis/gis0rtree.cc:877-959`），
由 B-tree 分裂入口分流过来（`btr0btr.cc:1629`、`:2318`）。判据在 `gis/gis0geo.cc`：

```c
/** Select two nodes to collect group upon */
static void pick_seeds(
    rtr_split_node_t *node,                  /*!< in: split nodes. */
    int n_entries,                           /*!< in: entries number. */
    rtr_split_node_t **seed_a,               /*!< out: seed 1. */
    rtr_split_node_t **seed_b,               /*!< out: seed 2. */
    int n_dim,                               /*!< in: dimensions. */
    const dd::Spatial_reference_system *srs) /*!< in: SRS of R-tree */
{
  ...
  double max_d = -DBL_MAX;
  double d;

  *seed_a = node;
  *seed_b = node + 1;

  for (cur1 = node; cur1 < lim1; ++cur1) {
    for (cur2 = cur1 + 1; cur2 < lim2; ++cur2) {
      d = mbr_join_area(srs, cur1->coords, cur2->coords, n_dim) - cur1->square -
          cur2->square;
      if (d > max_d) {
        max_d = d;
        *seed_a = cur1;
        *seed_b = cur2;
      }
    }
  }
}
```

```c
/** Select next node and group where to add. */
static void pick_next(
    rtr_split_node_t *node,                  /*!< in: split nodes. */
    ...
    const dd::Spatial_reference_system *srs) /*!< in: SRS of R-tree */
{
  ...
  for (; cur < end; ++cur) {
    double diff;
    double abs_diff;

    if (cur->n_node != 0) {
      continue;
    }

    diff = mbr_join_area(srs, g1, cur->coords, n_dim) -
           mbr_join_area(srs, g2, cur->coords, n_dim);

    abs_diff = fabs(diff);
    if (abs_diff > max_diff) {
      max_diff = abs_diff;

      /* Introduce some randomness if the record
      is identical */
      if (diff == 0) {
        diff = static_cast<double>(ut_rnd_gen_bool());
      }

      *n_group = 1 + (diff > 0);
      *choice = cur;
    }
  }
}
```

/* 【注】★ 三点值得记：
   ① `pick_seeds` 挑的是**"合并后浪费面积最大"**的两个种子（`join_area - 各自面积`）——
      让两组的 MBR 尽量不重叠；
   ② `pick_next` 把每个剩余项放进**"面积扩大较小"**的那组；
   ③ `diff == 0` 时**引入随机**（`ut_rnd_gen_bool()`）——注释说明是为了避免完全相同记录
      导致的病态分裂。这是 Guttman 经典 R-tree 分裂算法的实现。 */

#### 空间列状态位：`spatial_status_t`

★ `SPATIAL_STATUS` 不是枚举名，真名 `spatial_status_t`（`storage/innobase/include/dict0types.h:335-359`）：

```c
/** Shift for spatial status */
constexpr uint32_t SPATIAL_STATUS_SHIFT = 12;

/** Mask to encode/decode spatial status. */
constexpr uint32_t SPATIAL_STATUS_MASK = 3 << SPATIAL_STATUS_SHIFT;

static_assert(SPATIAL_STATUS_MASK >= REC_VERSION_56_MAX_INDEX_COL_LEN,
              "SPATIAL_STATUS_MASK < REC_VERSION_56_MAX_INDEX_COL_LEN");

/** whether a col is used in spatial index or regular index
Note: the spatial status is part of persistent undo log,
so we should not modify the values in MySQL 5.7 */
enum spatial_status_t {
  /* Unknown status (undo format in 5.7.9) */
  SPATIAL_UNKNOWN = 0,

  /** Not used in gis index. */
  SPATIAL_NONE = 1,

  /** Used in both spatial index and regular index. */
  SPATIAL_MIXED = 2,

  /** Only used in spatial index. */
  SPATIAL_ONLY = 3
};
```

/* 【注】★ 字段上用 **2 bit** 存（`data0data.h:608` `unsigned spatial_status : 2;`）。
   为什么需要它：**同一个 geometry 列可以同时被空间索引和普通二级索引引用**，
   而两者的 key part 长度不同（MBR 32 字节 vs 前缀长度），undo 里必须能区分。
   注释明确说它是 **persistent undo log 的一部分**——改值会破坏升级兼容。 */

### 元数据型

#### 不可见索引与隐藏索引

**两个层次，容易混淆：**

| | DD `is_hidden()`（SE/DD 隐藏） | DD `is_visible()=false`（SQL 不可见） |
|---|---|---|
| 例子 | `FTS_DOC_ID_INDEX`、`GEN_CLUST_INDEX` | `ALTER INDEX k INVISIBLE` |
| 进 `keys_in_use` | **否**（`dd_table_share.cc:1552` 直接 continue） | **是** |
| 进 `visible_indexes` | 否 | **否** |
| 优化器可见 | 否 | 否（除非 `use_invisible_indexes=on`） |
| DML 是否维护 | 是 | **是** |

```cpp
// sql/table.cc:497-502
Key_map TABLE_SHARE::usable_indexes(const THD *thd) const {
  Key_map usable_indexes(keys_in_use);
  if (!thd->optimizer_switch_flag(OPTIMIZER_SWITCH_USE_INVISIBLE_INDEXES))
    usable_indexes.intersect(visible_indexes);
  return usable_indexes;
}
```

**关键事实**：`dict_index_t` **没有** `is_visible` 成员——InnoDB 完全不知道 SQL 层的 INVISIBLE（全文检索 `storage/innobase` 下 `invisible` 无相关命中）。不可见索引在 InnoDB 的索引链表里与可见索引无区别，**DML 照常维护它**。这正是它作为"软删除灰度"手段的意义：先设 INVISIBLE 观察，确认无影响再真 DROP，有问题立刻改回 VISIBLE（无需重建数据）。

注意区分：`dict_index_t::hidden`（`dict0mem.h:1199`）是 **SE-hidden** 语义，只对 `GEN_CLUST_INDEX` 和 `FTS_DOC_ID_INDEX` 为 true——**与 SQL 的 INVISIBLE 无关**。

---

### 类型总表

| 类型 | 存储结构 | B-tree? | `type` 位 | `n_uniq` | change buffer | 备注 |
|---|---|---|---|---|---|---|
| 主键（用户定义） | B-tree（IOT） | ✅ | `DICT_CLUSTERED\|DICT_UNIQUE` | 主键列数 | ❌ | 记录含 TRX_ID/ROLL_PTR |
| GEN_CLUST_INDEX | B-tree（IOT） | ✅ | `DICT_CLUSTERED`（等值判定） | 1 | ❌ | 含 `DB_ROW_ID` |
| GIPK 主键 | B-tree（IOT） | ✅ | `DICT_CLUSTERED\|DICT_UNIQUE` | 1 | ❌ | 服务层生成 `my_row_id` |
| 二级索引（非唯一） | B-tree（键+PK） | ✅ | 无 Cluster/Unique | `n_def`（含 PK） | ✅ | 无 TRX_ID |
| 二级索引（唯一） | B-tree（键+PK） | ✅ | `DICT_UNIQUE` | 用户键列数 | ⚠️ INSERT 不可，DELMARK/DELETE 可 | 布局同上 |
| 降序索引 | B-tree（物理序翻转） | ✅ | 同二级 + `is_ascending=0` | 同二级 | ❌ | NULL 变最大 |
| 前缀索引 | B-tree（存前 N 字节） | ✅ | 同二级 + `prefix_len` | 同二级 | ✅（若不唯一/不降序） | 不能覆盖/消排序 |
| 功能索引 | B-tree（隐藏虚拟列） | ✅ | `\|DICT_VIRTUAL` | 同二级 | ✅ | 不能 PK/FULLTEXT/SPATIAL |
| 多值索引 | B-tree（每行 N 条） | ✅ | `\|DICT_VIRTUAL\|DICT_MULTI_VALUE` | 同二级 | ✅ | 1 个多值列；无前缀 |
| 全文索引 | **倒排**（11 辅助表） | ❌（辅助表内是 B-tree） | `DICT_FTS`（等值） | **0** | ❌ | 异步 cache |
| 空间索引 | **R-tree** | ❌ | `DICT_SPATIAL` | 同二级 | ❌ | NOT NULL；非叶 2 字段 |
| 不可见索引 | 同基础类型 | 同 | 同基础类型 | 同 | 同 | 仅 DD `is_visible=false` |

---

## 相关的系统变量/状态变量

| 变量名 | 默认值 | 作用域 | 说明 |
|--------|--------|--------|------|
| `sql_generate_invisible_primary_key` | **OFF** | Global/Session | GIPK：无主键表自动加 `my_row_id`（分区表不支持） |
| `use_invisible_indexes` | OFF | optimizer_switch | 调试用：让优化器临时"看见"不可见索引（常量 `OPTIMIZER_SWITCH_USE_INVISIBLE_INDEXES = 1ULL<<19`） |
| `innodb_change_buffering` | all | Global | 影响非唯一二级索引的 INSERT 缓存（唯一索引的 INSERT 恒不缓存） |

---

### FTS 系列（真名都带 `innodb_ft_` 前缀；`MYSQL_SYSVAR_*` 宏自动拼前缀故源码里写作 `ft_xxx`）

`storage/innobase/handler/ha_innodb.cc:22491-22534`：

```c
static MYSQL_SYSVAR_STR(ft_aux_table, fts_internal_tbl_name,
                        PLUGIN_VAR_NOCMDARG | PLUGIN_VAR_MEMALLOC,
                        "FTS internal auxiliary table to be checked",
                        innodb_internal_table_validate, nullptr, nullptr);

static MYSQL_SYSVAR_ULONG(ft_cache_size, fts_max_cache_size,
                          PLUGIN_VAR_RQCMDARG | PLUGIN_VAR_READONLY,
                          "InnoDB Fulltext search cache size in bytes", nullptr,
                          nullptr, 8000000, 1600000, 80000000, 0);

static MYSQL_SYSVAR_ULONG(
    ft_total_cache_size, fts_max_total_cache_size,
    PLUGIN_VAR_RQCMDARG | PLUGIN_VAR_READONLY,
    "Total memory allocated for InnoDB Fulltext Search cache", nullptr, nullptr,
    640000000, 32000000, 1600000000, 0);

static MYSQL_SYSVAR_ULONG(
    ft_result_cache_limit, fts_result_cache_limit, PLUGIN_VAR_RQCMDARG,
    "InnoDB Fulltext search query result cache limit in bytes", nullptr,
    nullptr, 2000000000L, 1000000L, 4294967295UL, 0);

static MYSQL_SYSVAR_ULONG(ft_num_word_optimize, fts_num_word_optimize,
                          PLUGIN_VAR_OPCMDARG,
                          "InnoDB Fulltext search number of words to optimize "
                          "for each optimize table call ",
                          nullptr, nullptr, 2000, 1000, 10000, 0);

static MYSQL_SYSVAR_ULONG(ft_sort_pll_degree, ddl::fts_parser_threads,
                          PLUGIN_VAR_RQCMDARG | PLUGIN_VAR_READONLY,
                          "InnoDB Fulltext search parallel sort degree, will "
                          "round up to nearest power of 2 number",
                          nullptr, nullptr, 2, 1, 16, 0);
```

```c
static MYSQL_SYSVAR_BOOL(optimize_fulltext_only, innodb_optimize_fulltext_only,
                         PLUGIN_VAR_NOCMDARG,
                         "Only optimize the Fulltext index of the table",
                         nullptr, nullptr, false);
```

```c
static MYSQL_SYSVAR_STR(ft_server_stopword_table,
                        innobase_server_stopword_table,
                        PLUGIN_VAR_OPCMDARG | PLUGIN_VAR_MEMALLOC,
                        "The user supplied stopword table name.",
                        innodb_stopword_table_validate, nullptr, nullptr);
```

| 变量 | 默认 | 范围 / 只读 |
|---|---|---|
| `innodb_ft_cache_size` | 8,000,000 | 1.6M ~ 80M，**只读** |
| `innodb_ft_total_cache_size` | 640,000,000 | 32M ~ 1.6G，**只读** |
| `innodb_ft_result_cache_limit` | 2,000,000,000 | 1M ~ 4G-1，可动态 |
| `innodb_ft_num_word_optimize` | 2000 | 1000 ~ 10000，可动态 |
| `innodb_ft_sort_pll_degree` | 2 | 1 ~ 16，**只读** |
| `innodb_optimize_fulltext_only` | OFF | 可动态 |

/* 【注】① 三个 cache 相关变量都是 **`PLUGIN_VAR_READONLY`**（启动后不能改）——
   所以 FTS cache 调优必须改配置文件重启；② `innodb_optimize_fulltext_only`
   是唯一**不带 `ft_`** 的一个；③ 会话级还有 `innodb_ft_user_stopword_table` /
   `innodb_ft_enable_stopword`（用 `MYSQL_THDVAR_*` 注册，`ha_innodb.cc:1098-1101`）。 */

## Misc

### 易混淆点

- **"类型"是语义，"存储结构"是实现**：`UNIQUE` 不是一种存储结构，唯一索引与非唯一二级索引的物理布局完全相同，区别只在 `n_uniq` 和插入前的检查。
- **`dict_index_t` 没有 `has_virtual`/`is_visible` 成员**：是否含虚拟列是函数 `dict_index_has_virtual()`；索引级 INVISIBLE 是 SQL/DD 概念，InnoDB 无感知。
- **降序字段名是 `is_ascending`（0=DESC）**，不是 `is_descending`。
- **`prefix_len` 是字节数**，UTF-8 下等于 `mbmaxlen × 前缀字符数`。
- **隐藏 ≠ 不可见**：`dict_index_t::hidden`（SE 隐藏，如 GEN_CLUST_INDEX）与 DD `is_visible`（SQL 不可见）是两个无关机制。
- **GIPK 默认 OFF**（8.0.30 引入但需显式开启），不要当成默认行为。

### 一句话总结

十种索引类型里，**八种都是 B-tree**（区别只在 `dict_index_t` 的标志位与列级修饰：唯一/降序/前缀/虚拟/多值），只有全文（倒排）和空间（R-tree）换了存储结构；新类型大多通过"降解为已有类型"（功能索引 → 虚拟列索引、多值索引 → 虚拟列索引 + 多条记录）实现，因此 InnoDB 的 B-tree 代码只有一套。

---

## 参考

**论文**
- Bayer, R. & McCreight, E. *Organization and Maintenance of Large Ordered Indexes*. Acta Informatica, 1972.
- Guttman, A. *R-Trees: A Dynamic Index Structure for Spatial Searching*. SIGMOD, 1984.（空间索引）
- Comer, D. *The Ubiquitous B-Tree*. ACM Computing Surveys, 1979.

**官方文档**
- *MySQL 8.0 Reference Manual → 15.6.2 Indexes*（各索引类型的官方语义）
- *MySQL 8.0 Reference Manual → 13.1.15 CREATE INDEX Statement*（降序、前缀、功能、多值、不可见语法）
- *MySQL 8.0 Reference Manual → 15.6.2.4 InnoDB Full-Text Indexes*、*15.6.2.5 Spatial Indexes*

**相关文档**
- B-tree 结构与操作全套：[`btr.md`](btr.md)
- 索引访问优化（回表/覆盖索引/ICP/MRR）：[`access.md`](access.md)
- 索引承载的约束（唯一性检查/外键）：[`constraint.md`](constraint.md)
- 全文检索完整机制：[`../feat/fts.md`](../feat/fts.md)
- 空间类型与 R-tree：[`../server/datatype/gis.md`](../server/datatype/gis.md)
- 功能索引/多值索引所在的生成列家族：[`../feat/generated_columns.md`](../feat/generated_columns.md)
- 索引记录格式与 `n_uniq` 的可见性含义：[`../innodb/physical/record.md`](../innodb/physical/record.md)、[`../innodb/mvcc.md`](../innodb/mvcc.md)
