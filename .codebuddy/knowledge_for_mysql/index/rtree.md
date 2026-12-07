# R-tree：空间索引的存储结构与操作

> 基于 MySQL 8.0.39 源码。本篇讲 **R-tree 作为索引数据结构的完整实现**：MBR 编码、页布局、插入位置选择、页分裂、MBR 上溯、删除合并、搜索模式族、谓词锁——以及它与 B-tree（[`btr.md`](btr.md)）在每一步的差异。
>
> **边界**：空间数据类型/SRID/空间函数语义见 [`../server/datatype/gis.md`](../server/datatype/gis.md)；R-tree 在索引类型谱系里的位置见 [`types.md`](types.md)；`PAGE_CUR_RTREE_INSERT` 等模式在类型层的差异对照见 [`types.md`](types.md) 的空间索引一节。本篇是"索引存储结构"视角的权威出处。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - 主线与基础构件
    - [页与记录布局：MBR 的精确编码](#页与记录布局mbr-的精确编码)
    - [搜索模式族：7 种几何谓词](#搜索模式族7-种几何谓词)
  - 写路径
    - [插入：两阶段的子树选择](#插入两阶段的子树选择)
    - [页分裂：二次分裂（Quadratic Split）](#页分裂二次分裂quadratic-split)
    - [MBR 上溯：常规插入与分裂两条路](#mbr-上溯常规插入与分裂两条路)
    - [删除与合并](#删除与合并)
  - 并发与特殊机制
    - [谓词锁：R-tree 上没有 gap lock](#谓词锁r-tree-上没有-gap-lock)
    - [SSN 与 rtr_track：并发搜索的恢复基础](#ssn-与-rtr_track并发搜索的恢复基础)
- [相关的系统变量/状态变量](#相关的系统变量状态变量)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

R-tree 是空间索引的存储结构：**按"最小包围矩形（MBR）的层次包含关系"组织数据**，而非按键值全序。叶子记录 = `MBR + PK`，非叶记录 = `子树 MBR + child page no`。搜索沿"查询区域与哪些子树相交"多路下潜。

### 用途

- `MBRContains` / `MBRIntersects` 等谓词的索引化求值；
- `ST_Contains` 等精确空间谓词的**粗筛**（MBR 相交是必要条件，精筛由几何函数做二次过滤）。

### 版本演进

| 版本 | 变化 | WL |
|---|---|---|
| 5.7 | **InnoDB GEOMETRY 类型**：先支持空间数据类型本身，再谈索引 | [WL#6455](https://dev.mysql.com/worklog/task/?id=6455) |
| 5.7 | **R-tree 的分裂与收缩**（`split_rtree_node` 源自 MyISAM `rt_split.cc`）；split/shrink 部分后被并入 6968 | [WL#6745](https://dev.mysql.com/worklog/task/?id=6745) |
| 5.7 | **谓词锁**：R-tree 无法用 gap lock，改用锁 MBR 区域的谓词锁 | [WL#6609](https://dev.mysql.com/worklog/task/?id=6609) |
| 5.7 | **R-tree 搜索与定位**（整合并发布 6745 + 6609）：SSN、`path`/`matches`/`parent_path` 三向量、`PAGE_CUR_RTREE_*` 模式族 | [WL#6968](https://dev.mysql.com/worklog/task/?id=6968) |
| — | **多维（>2 维）索引**：规划过但**未实现**，故 `SPDIMS` 恒为 2 | [WL#6618](https://dev.mysql.com/worklog/task/?id=6618)（未落地） |
| 8.0 | 核心算法未变；仅随 GIS 体系扩展（新 SRS、地理坐标系支持） | — |

> ★ WL#6968 的 HLD **逐条印证了本篇的内容**，是本机制最权威的一手设计依据：
> - *"we will store an 8 byte ... global sequence number (Split Sequence Number) in the page header, at FIL_RTREE_SPLIT_SEQ_NUM (26), this used to be FIL_PAGE_FILE_FLUSH_LSN"* ——SSN 抢用 FIL 头字段的设计动机（同时解释了为什么 R-Tree 页不参与 punch-hole 压缩）。
> - *"we cannot position a key in an R-tree index page ... we either finish qualifying records on a page, or not to start at all"* ——**必须先扫完一页**的原因，即"页内不能二分、只能线性扫"的官方表述。
> - *"we created 2 vectors to store result from page scanning, one for non-leaf page (rtr_info->path), and one for leaf page (rtr_info->matches)"* + *"another vector (parent_path) containing a btr_pcur_t"* ——双路径的设计出处。
> - *"For insert positioning, we have a new mode, PAGE_CUR_RTREE_INSERT, which translate to PAGE_CUR_LE for leaf level search"*、*"PAGE_CUR_RTREE_LOCATE ... translates to PAGE_CUR_WITHIN in non-leaf node, and PAGE_CUR_LE for leaf"* ——模式族改写的官方说明。
> - *"we do not allow MBR updates in parent when deleting a record as for now. This is mainly for performance concern"* ——**删除不收缩父 MBR** 的官方理由（只在 tree shrink 时才更新）。
> - *"we do not allow merge pages belong to different parents"* ——合并限制。

**★ 论文索引**（两篇都要，见下章「理论溯源」处的源码落点）。

---

## 理论基础

### 设计思想与权衡

**1. B-tree 的一切有序性假设在 R-tree 上失效。** 键值没有全序（两个矩形可以相交而不相等），于是：

| | B-tree | R-tree |
|---|---|---|
| 页内记录 | 按键序排列 | **无序**（MBR 间无全序） |
| 页内定位 | 二分 `page_cur_search_with_match` | **线性扫描全页** + 几何谓词比较 |
| 插入位置 | 唯一（键序确定） | 代价选择（最小面积扩大） |
| 插入后祖先 | **不变**（键值不变） | **可能变化**（子树 MBR 可能扩大） |
| 分裂 | 中点/插入点，保持键序 | **几何二分**，两半各自重算 MBR |
| node ptr | 全部键列 + child | **MBR + child**（仅 2 字段） |

**2. 每次插入都可能"向上传播"**——B-tree 插入只在分裂时影响上层，R-tree 插入只要子树 MBR 被扩大就要改写父记录。这是 R-tree 与 B-tree 最本质的结构性差异。

**3. 锁也换了一种。** R-tree 上没有 record gap lock/next-key lock——空间一致性由**谓词锁**（predicate lock，锁一个 MBR 区域而非一行记录）保证。

**★ 为什么"页内只能线性扫描"——比较函数的返回值决定一切**（`storage/innobase/rem/rem0cmp.cc:286`）：

```cpp
static int cmp_gis_field(page_cur_mode_t mode, const byte *a, unsigned a_length,
                         const byte *b, unsigned b_length,
                         const dd::Spatial_reference_system *srs) {
  if (mode == PAGE_CUR_MBR_EQUAL) {
    return (cmp_geometry_field(DATA_GIS_MBR, a, a_length, b, b_length));
  } else {
    return (rtree_key_cmp(mode, a, a_length, b, b_length, srs) ? 0 : 1);
  }
}
```

> ★★★ 只有 `MBR_EQUAL` 返回三值 `(-1/0/1)`，其余 4 个谓词**只返回 0（命中）/ 1（不命中）**——没有"大于/小于"，**因此页内记录之间不存在可定义的"区间"**。这既是"不能二分"的原因，也是**"没有 gap lock"的根本原因**（见谓词锁节）。

### 理论溯源

- **Guttman, A. *R-Trees: A Dynamic Index Structure for Spatial Searching*. SIGMOD, 1984.**——本篇的分裂算法（Quadratic Split）与"最小面积扩大"插入策略直接来自该论文；实现承自 MyISAM 的 `rt_split.cc`。
  - **源码落点**：`split_rtree_node()`（`gis/gis0geo.cc`）——`pick_seeds` 取"并面积 − 各自面积"**最大**的一对、`pick_next` 取"偏心最大"者，正是 Guttman 原论文 Quadratic Split 的原文步骤。

- **Kornacker, M. and Banks, D. *High-Concurrency Locking in R-Trees*. VLDB 1995, pp. 134-145.**——**并发控制**的理论基础（★ 本篇原来漏了这一篇）。WL#6968 末尾明确把它列为 *Reference paper*。
  - **源码落点**：① **SSN** → `FIL_RTREE_SPLIT_SEQ_NUM`（复用 FIL 头的 `FIL_PAGE_FILE_FLUSH_LSN`），用来检测"搜索期间该页是否被分裂过"；② **三向量** → `rtr_info_t::path` / `matches` / `parent_path`；③ **page lock** → `lock_place_prdt_page_lock()`，防止搜索路径上的页被 shrink 掉。这三处合起来就是论文要解决的"R-tree 上无法用 next-key locking，改用谓词锁 + 版本号"问题。
  - ★ 论文提出的动机（WL#6609 转述）：*"there is no such absolute ordering concept in multi-dimension data. So it is difficult to define the 'next' key"* —— 这正是本篇「没有 gap lock」的根因。

---

## 核心实现

### 主线与基础构件

#### 页与记录布局：MBR 的精确编码

**MBR 是定长 32 字节 double 数组，不是 varint**（`include/gis0rtree.ic:151-175`）：

```cpp
static inline void rtr_write_mbr(byte *data, const rtr_mbr_t *mbr) {
  const double *my_mbr = reinterpret_cast<const double *>(mbr);
  for (uint i = 0; i < SPDIMS * 2; i++) {
    mach_double_write(data + i * sizeof(double), my_mbr[i]);
  }
}
```

- `SPDIMS = 2`（`univ.i:651`），`DATA_MBR_LEN = SPDIMS * 2 * sizeof(double) = 32`（`data0type.h:216`）；
- 内存布局 `[xmin][xmax][ymin][ymax]`（坐标对交替）；
- 空 MBR 哨兵：`xmin = DBL_MAX, xmax = -DBL_MAX`；
- **SRID 头不进 R-tree 记录**——`get_mbr_from_store` 从"SRID 4B + WKB"的几何值中提取 MBR，SRID 校验信息缓存在 `dict_index_t::rtr_srs`。

**★ `rtr_mbr_t` 的真身位置有坑**——它**不在** InnoDB 的 `gis0type.h`，而在 **server 层** `sql/gis/rtree_support.h:39`（MyISAM / InnoDB 共用）：

```cpp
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

> ⚠️ 字段顺序是 `xmin, xmax, ymin, ymax`（**与 `sql/spatial.h` 里 MBR 结构的 `xmin,ymin,xmax,ymax` 不同**），且这个顺序**就是磁盘字节序**（与 `rtr_write_mbr` 的循环一致）。
> ★★ **没有压缩/量化**——4 个裸 `double` 用 `mach_double_write` 原样落盘。MyISAM 的 `sp_defs.h` 用 `SPTYPE HA_KEYTYPE_DOUBLE`，InnoDB 借了 `SPDIMS` 命名但**坐标一律 8 字节**（"4 字节坐标"的说法是错的）。

**★ 父 MBR = 页内所有子 MBR 的并集**（`gis0rtree.ic:34`，`rtr_page_cal_mbr()`）：

```cpp
  rtr_mbr->xmin = DBL_MAX;  rtr_mbr->ymin = DBL_MAX;
  rtr_mbr->xmax = -DBL_MAX; rtr_mbr->ymax = -DBL_MAX;
  ...
  do {
    field = rec_get_nth_field(index, rec, offsets, 0, &len);
    ut_ad(len == DATA_MBR_LEN);          /* ★ 每条记录的第 0 字段就是 32 字节 MBR */
    for (uint i = 0; i < SPDIMS; i++) {
      bmin = mach_double_read(field + inc);
      bmax = mach_double_read(field + inc + sizeof(double));
      if (*amin > bmin) *amin = bmin;
      if (*amax < bmax) *amax = bmax;
      inc += 2 * sizeof(double);
    }
    rec = page_rec_get_next(rec);
  } while (!page_rec_is_supremum(rec));
```

**★ 非叶记录只有 2 个字段，没有 PK**（`storage/innobase/include/dict0dict.ic:727`）：

```cpp
  if (dict_index_is_spatial(index)) {
    /* For spatial index, on non-leaf page, we have only
    2 fields(mbr+page_no). So, except page no field,
    there's one field there. */
    return (DICT_INDEX_SPATIAL_NODEPTR_SIZE);
  }
```

> ★ 对比 B-Tree 二级索引：非叶 = key + **PK** + 子页号；R-Tree：非叶 = MBR + 子页号，**无 PK**。
> ★ 子页号用 `mach_write_to_4`（4 字节），类型是 `DATA_SYS_CHILD`——**只有子页号是 4 字节，坐标一律 8 字节**。
> ⚠️ **不存在** `PAGE_RTREE_CHILD` 宏——子页号就是 node pointer 记录的**第 2 个字段**。

两种记录布局：

```
叶子记录 = [ MBR(32B) ] + [ PK 列... ]（+ 系统列）
非叶记录 = [ MBR(32B) ] + [ child page_no(4B, DATA_SYS_CHILD) ]   ← 仅 2 个字段
```

非叶记录由 `rtr_index_build_node_ptr`（`gis0rtree.cc:131-178`）构造，`dtuple_set_n_fields_cmp(tuple, n_unique + 1)`——比较时 MBR 和 child page no 都参与（`DICT_INDEX_SPATIAL_NODEPTR_SIZE = 1` 指"几何字段数"，加上 page no 共 2）。点类型（`DATA_POINT`）在 R-tree 中退化为零面积 MBR，`fixed_len` 仍是 `DATA_MBR_LEN`（`btr0btr.cc:3908-3919` 断言）。

#### 搜索模式族：7 种几何谓词

`page0types.h:176-197` + `gis0geo.h:76-80` 注释（a = 搜索 MBR，b = 记录 MBR）：

| 模式 | 值 | 语义 |
|---|---|---|
| `PAGE_CUR_CONTAIN` | 7 | a contains b |
| `PAGE_CUR_INTERSECT` | 8 | a intersects b |
| `PAGE_CUR_WITHIN` | 9 | a within b |
| `PAGE_CUR_DISJOINT` | 10 | a disjoint b |
| `PAGE_CUR_MBR_EQUAL` | 11 | 两 MBR 全等 |
| `PAGE_CUR_RTREE_INSERT` | 12 | 插入定位（最小面积扩大） |
| `PAGE_CUR_RTREE_LOCATE` | 13 | 删除/更新定位（非叶层被改写为 WITHIN） |
| `PAGE_CUR_RTREE_GET_FATHER` | 14 | 取父 node ptr（精确匹配 child 元组） |

范围判断宏 `RTREE_SEARCH_MODE(mode)`：`mode >= PAGE_CUR_CONTAIN && mode <= PAGE_CUR_RTREE_GET_FATHER`。

**SQL 层映射**（`ha_innodb.cc:10087-10123`，`convert_search_mode_to_innobase`）：`HA_READ_MBR_CONTAIN → PAGE_CUR_CONTAIN` 等 5 种。`MBRContains()` 直接映射；`ST_Contains` 等**精确**谓词由优化器下推为 MBR 模式做**粗筛**，几何函数再做二次过滤。`PAGE_CUR_DISJOINT` 的非叶层搜索要同时检查 "DISJOINT 或 INTERSECT"（`gis0sea.cc:1576-1584`）——必须下潜进入可能与查询区相交的子树才能找到相离的叶子。

比较函数是 `cmp_dtuple_rec_with_gis` → `rtree_key_cmp`（`gis0geo.cc:222-260`），按模式调 `mbr_*_cmp` 系列。

**★ 枚举原文**（`storage/innobase/include/page0types.h:175`）：

```cpp
enum page_cur_mode_t {
  PAGE_CUR_UNSUPP = 0,
  PAGE_CUR_G = 1,
  PAGE_CUR_GE = 2,
  PAGE_CUR_L = 3,
  PAGE_CUR_LE = 4,

  /*      PAGE_CUR_LE_OR_EXTENDS = 5,*/ /* This is a search mode used in
                                   "column LIKE 'abc%' ORDER BY column DESC"; */

  /* These search mode is for search R-tree index. */
  PAGE_CUR_CONTAIN = 7,
  PAGE_CUR_INTERSECT = 8,
  PAGE_CUR_WITHIN = 9,
  PAGE_CUR_DISJOINT = 10,
  PAGE_CUR_MBR_EQUAL = 11,
  PAGE_CUR_RTREE_INSERT = 12,
  PAGE_CUR_RTREE_LOCATE = 13,
  PAGE_CUR_RTREE_GET_FATHER = 14
};
```

> ⚠️ **"7 种几何谓词"这个说法本身不准**：是 **5 个几何谓词 + 3 个内部模式 = 8**。B-Tree 只用到 1..4，**`mode > PAGE_CUR_LE` 就是 R-Tree 模式**（这也是 `page0cur.cc:397` 的分派条件）。
> ⚠️ 真名是 `page_cur_mode_t`，**不存在 `enum rtree_search_mode`**，也**不存在** `SEARCH_MODE_*` 系列常量。

**★★★ SQL 算子 → `HA_READ_MBR_*` → `page_cur_mode_t` 的完整三跳映射**

第 1 跳（`sql/range_optimizer/range_analysis.cc:1657`，★ 注意注释里明说的"反序"）：

```cpp
    case Item_func::SP_WITHIN_FUNC:
      /*
        Adjust the rkey_func_flag as it's assumed and observed that both
        MyISAM and Innodb implement this function in reverse order.
      */
      tree->root->set_gis_index_read_function(HA_READ_MBR_CONTAIN);
      break;
    case Item_func::SP_CONTAINS_FUNC:
      /* ... both MyISAM and Innodb implement this function in reverse order. */
      tree->root->set_gis_index_read_function(HA_READ_MBR_WITHIN);
      break;
    case Item_func::SP_INTERSECTS_FUNC:
      tree->root->set_gis_index_read_function(HA_READ_MBR_INTERSECT);
      break;
```

> ★★★ `MBRContains → HA_READ_MBR_WITHIN`、`MBRWithin → HA_READ_MBR_CONTAIN`——**源码注释明说"MyISAM 和 InnoDB 都按反序实现"**。因为 range tuple 放的是**常量侧**的 MBR，而记录放的是**被索引列**的 MBR，两边的主宾关系天然相反。

第 3 跳（`ha_innodb.cc:10101`，`convert_search_mode_to_innobase()`）是直译：`HA_READ_MBR_CONTAIN → PAGE_CUR_CONTAIN` 等。

| SQL 算子 | `Item_func` | `HA_READ_MBR_*` | `page_cur_mode_t` |
|---|---|---|---|
| `MBRContains` / `ST_Contains` | `SP_CONTAINS_FUNC` | `HA_READ_MBR_WITHIN` | `PAGE_CUR_WITHIN` |
| `MBRWithin` / `ST_Within` | `SP_WITHIN_FUNC` | `HA_READ_MBR_CONTAIN` | `PAGE_CUR_CONTAIN` |
| `MBRIntersects` / `ST_Intersects` | `SP_INTERSECTS_FUNC` | `HA_READ_MBR_INTERSECT` | `PAGE_CUR_INTERSECT` |
| `MBREquals` / `ST_Equals` | `SP_EQUALS_FUNC` | `HA_READ_MBR_EQUAL` | `PAGE_CUR_MBR_EQUAL` |
| `MBRDisjoint` / `ST_Disjoint` | `SP_DISJOINT_FUNC` | `HA_READ_MBR_DISJOINT` | `PAGE_CUR_DISJOINT` |
| `MBROverlaps` / `ST_Overlaps` | `SP_OVERLAPS_FUNC` | `HA_READ_MBR_INTERSECT` | `PAGE_CUR_INTERSECT` |
| `MBRTouches` / `ST_Touches` | `SP_TOUCHES_FUNC` | `HA_READ_MBR_INTERSECT` | `PAGE_CUR_INTERSECT` |
| `ST_Crosses` | `SP_CROSSES_FUNC` | `HA_READ_MBR_INTERSECT` | `PAGE_CUR_INTERSECT` |

> ★ **`Overlaps` / `Touches` / `Crosses` 三个都退化成 INTERSECT**——在 MBR 层面无法区分，只能靠几何函数二次精确过滤。

**★★ 非叶层：为什么 CONTAIN / INTERSECT / MBR_EQUAL 都要补试一次 INTERSECT**（`gis0sea.cc:1556`）：

```cpp
      switch (mode) {
        case PAGE_CUR_CONTAIN:
        case PAGE_CUR_INTERSECT:
        case PAGE_CUR_MBR_EQUAL:
          /* At non-leaf level, we will need to check
          both CONTAIN and INTERSECT for either of the search mode */
          cmp = cmp_dtuple_rec_with_gis(tuple, rec, offsets, PAGE_CUR_CONTAIN,
                                        index->rtr_srs.get());
          if (cmp != 0) {
            cmp = cmp_dtuple_rec_with_gis(tuple, rec, offsets, PAGE_CUR_INTERSECT,
                                          index->rtr_srs.get());
          }
          break;
        case PAGE_CUR_DISJOINT:
          cmp = cmp_dtuple_rec_with_gis(tuple, rec, offsets, mode, index->rtr_srs.get());
          if (cmp != 0) {
            cmp = cmp_dtuple_rec_with_gis(tuple, rec, offsets, PAGE_CUR_INTERSECT,
                                          index->rtr_srs.get());
          }
          break;
        case PAGE_CUR_RTREE_GET_FATHER:
          cmp = cmp_dtuple_rec_with_gis_internal(tuple, rec, offsets,
                                                 index->rtr_srs.get());
          break;
```

> ★★ 因为**父 MBR 是子树的包络**：命中条件是"子树**可能**与查询区相交或被包含"，所以非叶层一律用更宽松的判定，宁可多下潜也不能漏。
> ★ `PAGE_CUR_RTREE_LOCATE` 在非叶层**直接改写成 WITHIN**（`gis0sea.cc:1518`）。
> ★ 叶层 INSERT 会**降级成 `PAGE_CUR_LE`**（`page0cur.cc:402`）——叶子页内记录不按 MBR 排序，只能按物理顺序插。

**★ `*_internal` = GET_FATHER 专用**（`rem0cmp.cc:557`）：先比第 0 字段 MBR（WITHIN），再比**第 1 字段子页号**，精确定位父节点指针。

**★ 几何原语都依赖 SRS**（`sql/gis/rtree_support.cc`）：`mbr_contain_cmp:73`、`mbr_equal_cmp:109`、`mbr_intersect_cmp:147`、`mbr_disjoint_cmp:178`、`mbr_within_cmp:209`——走 `gis::Cartesian_box` / `gis::Geographic_box`，**不是裸 double 比较**。

---

### ★ MBR 在记录里的编码（32 字节裸 double 数组）

`storage/innobase/include/gis0rtree.ic:151-175`：

```c
/** Sets pointer to the data and length in a field. */
static inline void rtr_write_mbr(byte *data,           /*!< out: data */
                                 const rtr_mbr_t *mbr) /*!< in: data */
{
  const double *my_mbr = reinterpret_cast<const double *>(mbr);

  for (uint i = 0; i < SPDIMS * 2; i++) {
    mach_double_write(data + i * sizeof(double), my_mbr[i]);
  }
}

/** Sets pointer to the data and length in a field. */
static inline void rtr_read_mbr(const byte *data, /*!< in: data */
                                rtr_mbr_t *mbr)   /*!< out: MBR */
{
  for (uint i = 0; i < SPDIMS * 2; i++) {
    (reinterpret_cast<double *>(mbr))[i] =
        mach_double_read(data + i * sizeof(double));
  }

  ut_ad(mbr->xmin == DBL_MAX || mbr->xmax == -DBL_MAX ||
        mbr->xmin <= mbr->xmax);
  ut_ad(mbr->ymin == DBL_MAX || mbr->ymax == -DBL_MAX ||
        mbr->ymin <= mbr->ymax);
}
```

结点指针的构造（`gis0rtree.cc:131-175`）——**非叶记录 = `MBR(32B) + child page no(4B)`**：

```c
dtuple_t *rtr_index_build_node_ptr(const dict_index_t *index,
                                   const rtr_mbr_t *mbr, const rec_t *rec,
                                   page_no_t page_no, mem_heap_t *heap) {
  ...
  ut_ad(dict_index_is_spatial(index));

  n_unique = DICT_INDEX_SPATIAL_NODEPTR_SIZE;

  tuple = dtuple_create(heap, n_unique + 1);

  /* For rtree internal node, we need to compare page number
  fields. */
  dtuple_set_n_fields_cmp(tuple, n_unique + 1);
  ...
  /* Write page no field */
  buf = static_cast<byte *>(mem_heap_alloc(heap, 4));

  mach_write_to_4(buf, page_no);

  field = dtuple_get_nth_field(tuple, n_unique);
  dfield_set_data(field, buf, 4);

  dtype_set(dfield_get_type(field), DATA_SYS_CHILD, DATA_NOT_NULL, 4);

  /* Set info bits. */
  info_bits = rec_get_info_bits(rec, dict_table_is_comp(index->table));
  dtuple_set_info_bits(tuple, info_bits | REC_STATUS_NODE_PTR);

  /* Set mbr as index entry data */
  field = dtuple_get_nth_field(tuple, 0);

  buf = static_cast<byte *>(mem_heap_alloc(heap, DATA_MBR_LEN));

  rtr_write_mbr(buf, mbr);

  dfield_set_data(field, buf, DATA_MBR_LEN);
```

/* 【注】★ 三点：① MBR 就是**第 0 字段**，占满 `DATA_MBR_LEN = 32` 字节；
   ② 比较字段数被设成 `n_unique + 1`——**连 child page no 一起比**，这样 R-tree 内部
   结点的记录才能唯一区分（两个子页 MBR 相同是合法的）；③ 空 MBR 的哨兵值由
   `ut_ad` 暴露：`xmin == DBL_MAX || xmax == -DBL_MAX`。 */

### ★ SRS：笛卡尔与地理是两套公式

InnoDB 侧把 SRS 缓存在索引上（`dict0mem.h:1162-1170`、`:1251-1255`）：

```c
  /** spatial reference id */
  uint32_t srid;

  /** says whether SRID is valid - it cane be undefined */
  bool srid_is_valid;

  /** Cached spatial reference system dictionary entry used by R-tree indexes.
   */
  std::unique_ptr<dd::Spatial_reference_system> rtr_srs;
```

```c
  /** Node sequence number for RTree */
  rtr_ssn_t rtr_ssn;

  /** tracking all R-Tree search cursors */
  rtr_info_track_t *rtr_track;
```

装载点（`dict0dd.cc:5248`）：

```c
      index->rtr_srs.reset(fetch_srs(index->srid));
```

DD 层的判据（`sql/dd/impl/types/spatial_reference_system_impl.h:191-224`）：

```c
  bool is_projected() const override {
    return (m_parsed_definition->srs_type() == gis::srs::Srs_type::PROJECTED);
  }

  bool is_geographic() const override {
    return (m_parsed_definition->srs_type() == gis::srs::Srs_type::GEOGRAPHIC);
  }

  bool is_cartesian() const override {
    return (m_parsed_definition->srs_type() == gis::srs::Srs_type::PROJECTED);
  }
  ...
  double semi_major_axis() const override {
    if (is_geographic()) {
      return static_cast<gis::srs::Geographic_srs *>(m_parsed_definition.get())
          ->semi_major_axis();
    } else {
      return 0.0;
    }
  }
```

/* 【注】★ `is_cartesian()` 与 `is_projected()` 在本版本**是同一个判据**（都等于
   `Srs_type::PROJECTED`）——即"**非地理即笛卡尔**"。所有 R-tree 的几何调用都把
   `index->rtr_srs.get()` 作为第一个参数传下去（如 `gis0rtree.cc:983/1696/1743`），
   由被调函数内部按 `is_geographic()` 走球面/椭球公式。这就是"同一份代码两套几何"的实现方式。
   ★ SRS **没有**对应系统变量，它存在 `mysql.st_spatial_reference_systems` DD 表里。 */

几何函数的声明（`sql/gis/rtree_support.h:152-236`；实现不在本文范围，见 [`types.md`](types.md)）：

```c
/// Computes the combined area of two MBRs.
///
/// The MBRs may overlap.
///
/// @note The function takes a dimension parameter, but currently only supports
/// 2d MBRs.
///
/// @return The area of MBR a expanded by MBR b.
double mbr_join_area(const dd::Spatial_reference_system *srs, const double *a,
                     const double *b, int n_dim);

/// Computes the area of an MBR.
/// ...
/// @return Are of the MBR.
double compute_area(const dd::Spatial_reference_system *srs, const double *a,
                    int n_dim);
```

```c
/// Computes the extra area covered if an MBR is expanded to cover another MBR.
///
/// The formula is area(a + b) - area(a). This is generally different from
/// area(b). If MBR b overlaps MBR a, area(a+b) - area(a) < area(b). If they are
/// far apart, area(a+b) - area(a) > area(b).
///
/// @note If MBRs a and b are far apart, the function may return Inf.
/// ...
/// @return The increase in area when expanding from MBR a to also cover MBR b.
double rtree_area_increase(const dd::Spatial_reference_system *srs,
                           const uchar *mbr_a, const uchar *mbr_b, int mbr_len,
                           double *ab_area);

/// Calculates the overlapping area between two MBRs.
/// ...
/// @return The area of the overlapping region.
double rtree_area_overlapping(const dd::Spatial_reference_system *srs,
                              const uchar *mbr_a, const uchar *mbr_b,
                              int mbr_len);
```

### 写路径

#### 插入：两阶段的子树选择

逐层搜索被分流到 `rtr_cur_search_with_match`（`gis0sea.cc:1486-1812`；`btr0cur.cc:1367-1370` 的入口判断是 `dict_index_is_spatial(index) && page_mode >= PAGE_CUR_CONTAIN`）。非叶层 `PAGE_CUR_RTREE_INSERT` 分支（`gis0sea.cc:1560-1613`）：

```cpp
case PAGE_CUR_RTREE_INSERT:
  cmp = cmp_dtuple_rec_with_gis(tuple, rec, offsets, PAGE_CUR_WITHIN,
                                index->rtr_srs.get());
  if (cmp != 0) {
    double area{0.0};
    increase = rtr_rec_cal_increase(tuple, rec, offsets, &area,
                                    index->rtr_srs.get());
    if (increase >= DBL_MAX || (increase == 0 && std::isfinite(area))) {
      increase = DBL_MAX / 2;              // 溢出保护
    }
    if (increase < least_inc) {
      least_inc = increase;
      best_rec = rec;
    } else if (best_rec && best_rec == first_rec) {
      /* if first_rec is set, we will try to avoid it */
      least_inc = increase;
      best_rec = rec;
    }
  }
  break;
```

**两阶段策略**：

1. **先找完全容纳者**：对每条记录先判 `WITHIN`（插入 MBR ⊆ 子树 MBR）——命中第一条就 `break`（注释 "it will break once it finds the first MBR that can accommodate"），**不比面积**；
2. **无容纳者**：遍历整页选**面积扩大最小**的子树（`least_inc`）——Guttman choose-subtree 的最小面积扩大变体。面积计算 `rtree_area_increase`（`sql/gis/rtree_support.cc`）= `join_area - area`，且考虑 SRS（球面/投影坐标）。

两个工程 hack：新记录太大时**尽量避开页首**（`first_rec` 规避，压缩页 MIN_REC 原地更新有坑）；`mbr_adj` 置位（选了"非完全容纳"的子树）时 `BTR_MODIFY_LEAF` 必须**升级为 `BTR_MODIFY_TREE` 重试**（`btr0cur.cc:1373-1381`）——因为父 MBR 要变。

**与 B-tree 的本质差异**：B-tree 二分定位唯一插入点 O(log n)；R-tree 页内无序，线性扫全页，几何谓词比较，且**一次搜索可能多路命中**（多个子树与查询区域相交都要下潜），路径记录在 `rtr_info->path`/`parent_path` 栈里。

#### 页分裂：二次分裂（Quadratic Split）

**★ 分裂前后结构图**（★ 自检⑪ 的"状态流转"）：

```
分裂前（page P，满了）                     分裂后
┌─────────────────────┐          ┌──────────────┐   ┌──────────────┐
│ P: MBR = 全部记录的 │          │ P: MBR 收窄  │   │ NEW: 新页    │
│    包络（含新记录） │   split  │   （留旧组） │   │ （搬新组）   │
│  [r1][r2][r3][r4]   │ ───────▶ │  [r1][r3]    │   │  [r2][r4]    │
│  [r5][r6]+新记录    │          │              │   │              │
└─────────────────────┘          └──────┬───────┘   └──────┬───────┘
                                        │                  │
                                        │ SSN: 旧页拿 next_ssn │ SSN: 新页继承 current_ssn
                                        ▼                  ▼
                              ┌──────────────────────────────────┐
                              │ 父页（父 MBR 更新 + 新 node ptr）│
                              │  rtr_adjust_upper_level():       │
                              │   ① 旧页的父 MBR 收窄            │
                              │   ② 为新页插入一条新 node ptr    │
                              │   ③ 谓词锁迁移 + 双向链表重连    │
                              └──────────────────────────────────┘
```

**★ 二次分裂的两阶段**（`split_rtree_node` 的算法骨架）：

```
阶段一 PickSeeds（O(n²)）
  枚举所有记录对 (a, b)，取 mbr_join_area(a,b) − a.square − b.square 最大的一对
  ⇒ 两条"最不该放在一起"的记录各领一组（浪费面积最大 = 分得最开）

阶段二 PickNext（每轮 O(n)）
  对剩余每条记录，算 与 g1 并面积 − 与 g2 并面积 的绝对差
  ⇒ 选"最偏心"的那条归入代价小的组；差为 0 时 ut_rnd_gen_bool() 随机
  ⇒ 直到某组无法再放（all_size − size < min_size），剩余全归另一组
```

> ★ **为什么叫"二次"（Quadratic）**：阶段一是 O(n²) 枚举，整个算法复杂度 O(n²)。对比：Guttman 论文里还有 Linear Split（O(n)）；R*-tree 用"按轴排序 + 最小化重叠"。MySQL 选的是最经典也最慢的 Quadratic。

`rtr_page_split_and_insert`（`gis0rtree.cc:884-1205`）先装入 `rtr_split_node_t` 数组，再调 `split_rtree_node`（`gis0geo.cc:145-220`，源自 MyISAM）：

```cpp
pick_seeds(node, n_entries, &a, &b, n_dim, srs);   // 挑种子
a->n_node = 1;
b->n_node = 2;
...
for (i = n_entries - 2; i > 0; --i) {
  /* Can't write into group 2 */
  if (all_size - (size2 + key_size) < min_size) { mark_all_entries(node, n_entries, 1); break; }
  /* Can't write into group 1 */
  if (all_size - (size1 + key_size) < min_size) { mark_all_entries(node, n_entries, 2); break; }
  pick_next(node, n_entries, g1, g2, &next, &next_node, n_dim, srs);
  ... 归入代价小的组
}
```

- **PickSeeds**：O(n²) 枚举所有记录对，取 `mbr_join_area(a,b) - a.square - b.square` **最大**的两条作两组种子——二次分裂（Quadratic Split），**不是**线性分裂，也**不是** R* 的按轴排序 + 重叠最小化；
- **PickNext**：每轮选"与 g1 并面积 − 与 g2 并面积"绝对差最大（最"偏心"）的记录，归入代价小的组；差为 0 时 `ut_rnd_gen_bool()` 随机；
- 调用参数 `min_size=0, size1=size2=2`：**没有最小填充率约束**（对比 Guttman 论文的 40% 下限），靠总字节数控制。

记录搬迁（`rtr_split_page_move_rec_list`，`gis0rtree.cc:732-875`）：

```cpp
for (cur_split_node = node_array; cur_split_node < end_split_node; ++cur_split_node) {
  if (cur_split_node->n_node != first_rec_group) {       // ① 不属于留在旧页的组
    lock_rec_store_on_page_infimum(block, cur_split_node->key);   // ② 锁暂存到 infimum
    rec = page_cur_insert_rec_low(..., new_page_cursor, ...);     // ③ 逐条复制到新页
    lock_rec_restore_from_page_infimum(new_block, rec, block);    // ④ 锁还原
    rec_move[moved++] = {new_rec, old_rec, false};
  }
}
lock_rtr_move_rec_list(new_block, block, rec_move, moved);        // ⑤ 批量搬锁
/* 再从旧页删除这些记录 */                                        // ⑥
```

要点：`first_rec_group` 保证 **MIN_REC 记录留在旧页最左**；锁逐条经 infimum 暂存再还原；压缩页 `page_zip_compress` 失败 → `page_zip_reorganize` → 仍失败走整页字节拷贝兜底；分裂前后旧页/新页/根页都刷新 **SSN**。

分裂后两半各自的 MBR 由 `rtr_page_cal_mbr`（`gis0rtree.ic:35-91`）重算——初始化为空盒（`DBL_MAX` 哨兵），遍历页上所有记录取各维 min/max **并集**。

#### MBR 上溯：常规插入与分裂两条路

**常规插入（无分裂）：`rtr_ins_enlarge_mbr`**（`gis0rtree.cc:1207-1269`）：

```cpp
for (ulint i = 1; i < btr_cur->tree_height; i++) {
  node_visit = rtr_get_parent_node(btr_cur, i, true);   // 从 parent_path 取该层父记录
  if (node_visit->mbr_inc == 0) continue;               // ★ 该层 MBR 未变则剪枝，不再上溯
  rtr_page_cal_mbr(index, block, &new_mbr, heap);       // 重算子页真实 MBR（非增量放大）
  offsets = rtr_page_get_father_block(...);
  rtr_update_mbr_field(&cursor, offsets, nullptr, page, &new_mbr, nullptr, mtr);
  block = 上一层;
}
```

- **不是递归**：沿搜索时记录的 `rtr_info->parent_path`（下潜时压栈，`mbr_inc` 记录"该子树 MBR 需扩大多少"）自底向上**迭代**；
- **提前终止**：某层 `mbr_inc == 0`（新记录完全被该层 MBR 容纳）就不再继续上层；
- 调用点：`row0ins.cc:3019/3030/3049` 三处（modify/optimistic/pessimistic 插入成功后），前置条件 `dict_index_is_spatial(index) && rtr_info.mbr_adj`。

**分裂路径：`rtr_adjust_upper_level`**（`gis0rtree.cc:558-722`），只在页分裂后被 `rtr_page_split_and_insert` 调用，五步：

1. 在父页定位旧页 node ptr，`rtr_update_mbr_field` 换成分裂后旧页的新 MBR；
2. 把 `parent_path` 中对应层的 `mbr_inc` 清零（父已更新，防 `rtr_ins_enlarge_mbr` 重复上溯）；
3. `rtr_index_build_node_ptr` 构造**新页** node ptr；
4. 用普通 **`PAGE_CUR_LE`** 搜父页插入新 node ptr（node ptr 有 page no 参与 `n_fields_cmp`），optimistic 失败转 pessimistic（可能引发上层再分裂，继续向上）；
5. `lock_prdt_update_parent` 把父页中涉及旧 MBR 的**谓词锁**按新/旧 MBR 拆分；最后重接同层双向链（`FIL_PAGE_PREV/NEXT`，与 B-tree 同模式）。

两者落地都经 `rtr_update_mbr_field`（248-555 行），按情况三分支：MIN_REC 记录走 `rtr_update_mbr_field_in_place` 原地改 + 自组 `MLOG_REC_UPDATE_IN_PLACE` redo；页上只有 1 条记录走 insert+delete 防合并；否则 delete+insert 防分裂。

#### 删除与合并

**`rtr_merge_mbr_changed`**（`gis0rtree.cc:1517-1551`）：比较两个 node ptr 的 MBR 并算**并集**（逐维 min/max）——注意"合并后 MBR 收缩"其实不发生在这一步；真正的收缩由 `rtr_update_mbr_field(child_page ...)` 用**保留页的实际记录**重算。

**`rtr_merge_and_update_mbr`**（`gis0rtree.cc:1553-1576`）：

```cpp
changed = rtr_merge_mbr_changed(cursor, cursor2, offsets, offsets2, &new_mbr);
if (changed) {
  rtr_update_mbr_field(cursor, offsets, cursor2, child_page, &new_mbr, nullptr, mtr);
  // ★ 原子完成：保留记录改写 + cursor2 记录删除（用保留页首记录重构 node ptr）
} else {
  rtr_node_ptr_delete(cursor2, mtr);   // 两 node ptr 完全相同：直接删重复项
}
```

调用现场（`btr0btr.cc:3294-3322`，`btr_merge_blocks` 内）体现 R-tree 与 B-tree 的又一个差异：**B-tree 合并只需删一个 node ptr**（键序天然无损）；R-tree 必须**保留一个 node ptr 并改写其 MBR**——且按"父 node ptr 是否 MIN_REC"决定保留哪个（MIN_REC 必须留）：

```cpp
if (rec_info & REC_INFO_MIN_REC_FLAG) {
  /* 父 node ptr 是最小记录：保留它，删 merge 页的 node ptr */
  rtr_merge_and_update_mbr(&father_cursor, &cursor2, offsets, offsets2, merge_page, mtr);
} else {
  /* 否则保留 merge 页的 node ptr、删父 node ptr——为保持上层记录顺序 */
  rtr_merge_and_update_mbr(&cursor2, &father_cursor, offsets2, offsets, merge_page, mtr);
}
```

**合并条件与 underfill 阈值**：`btr_can_merge_with_page`（`btr0btr.cc:4585`）**B-tree/R-tree 共用**，不做几何检查；触发阈值也是同一个 `BTR_CUR_PAGE_COMPRESS_LIMIT(index) = UNIV_PAGE_SIZE * index->merge_threshold / 100`（默认 50%，可用 `ALTER TABLE ... ALTER INDEX idx MERGE_THRESHOLD=n` 调整）。**R-tree 没有专门的填充率**（Guttman 建议的 40% 下限未实现）。

---

### 分裂的主体执行：SSN 交接 + 记录搬迁 + 二次分裂

`rtr_split_node_t`（`storage/innobase/include/gis0geo.h:42-48`）：

```c
/* Rtree split node structure. */
struct rtr_split_node_t {
  double square;  /* square of the mbr.*/
  int n_node;     /* which group in.*/
  uchar *key;     /* key. */
  double *coords; /* mbr. */
};
```

`gis0rtree.cc:929-1205`（`func_start:` 之后的关键段）：

```c
  /* Divide all mbrs to two groups. */
  n_recs = page_get_n_recs(page) + 1;
  ...
  first_rec_group = split_rtree_node(
      rtr_split_node_array, static_cast<int>(n_recs),
      static_cast<int>(total_data), static_cast<int>(insert_size), 0, 2, 2,
      &buf_pos, SPDIMS, static_cast<uchar *>(first_rec),
      cursor->index->rtr_srs.get());
```

```c
  /* Allocate a new page to the index */
  direction = FSP_UP;
  hint_page_no = page_no + 1;
  new_block = btr_page_alloc(cursor->index, hint_page_no, direction, page_level,
                             mtr, mtr);
  new_page_zip = buf_block_get_page_zip(new_block);
  btr_page_create(new_block, new_page_zip, cursor->index, page_level, mtr);

  new_page = buf_block_get_frame(new_block);
  ut_ad(page_get_ssn_id(new_page) == 0);

  /* Set new ssn to the new page and page. */
  page_set_ssn_id(new_block, new_page_zip, current_ssn, mtr);
  next_ssn = rtr_get_new_ssn_id(cursor->index);

  page_set_ssn_id(block, page_zip, next_ssn, mtr);
```

/* 【注】★ SSN 的交接规则很关键：**新页继承旧页当前的 SSN，旧页拿到新分配的 next_ssn**。
   这样查询路径上记下的旧 SSN 仍然能在新页上"命中"，而旧页因为 SSN 变大，
   查询会发现"页被分裂过"，于是顺着 right sibling 继续找（见下文并发一节）。 */

记录搬迁 + **锁迁移**：

```c
  /* Keep recs in first group to the old page, move recs in second
  groups to the new page. */
  if (false
#ifdef UNIV_ZIP_COPY
      || page_zip
#endif
      || !rtr_split_page_move_rec_list(rtr_split_node_array, first_rec_group,
                                       new_block, block, first_rec,
                                       cursor->index, *heap, mtr)) {
    ...
    /* Update the lock table */
    lock_rtr_move_rec_list(new_block, block, rec_move, moved);
```

决定新记录落到哪一页并插入（失败则 reorganize 重试）：

```c
  /* Insert the new rec to the proper page. */
  cur_split_node = end_split_node - 1;
  if (cur_split_node->n_node != first_rec_group) {
    insert_block = new_block;
  } else {
    insert_block = block;
  }

  /* Reposition the cursor for insert and try insertion */
  page_cursor = btr_cur_get_page_cur(cursor);

  page_cur_search(insert_block, cursor->index, tuple, PAGE_CUR_LE, page_cursor);
  ...
  rec = page_cur_tuple_insert(page_cursor, tuple, cursor->index, offsets, heap,
                              mtr);

  /* If insert did not fit, try page reorganization.
  For compressed pages, page_cur_tuple_insert() will have
  attempted this already. */
  if (rec == nullptr) {
    if (!page_cur_get_page_zip(page_cursor) &&
        btr_page_reorganize(page_cursor, cursor->index, mtr)) {
      rec = page_cur_tuple_insert(page_cursor, tuple, cursor->index, offsets,
                                  heap, mtr);
    }
    /* If insert fail, we will try to split the insert_block
    again. */
  }
```

重算两页 MBR → 迁移谓词锁 → 调整上层 → **新 SSN 写回 root**：

```c
  /* Calculate the mbr on the upper half-page, and the mbr on
  original page. */
  rtr_page_cal_mbr(cursor->index, block, &mbr, *heap);
  rtr_page_cal_mbr(cursor->index, new_block, &new_mbr, *heap);
  prdt.data = &mbr;
  new_prdt.data = &new_mbr;
  ...
  /* Check any predicate locks need to be moved/copied to the
  new page */
  lock_prdt_update_split(block, new_block, &prdt, &new_prdt);

  /* Adjust the upper level. */
  rtr_adjust_upper_level(cursor, flags, block, new_block, &mbr, &new_mbr, mtr);

  /* Save the new ssn to the root page, since we need to reinit
  the first ssn value from it after restart server. */

  root_block = btr_root_block_get(cursor->index, RW_SX_LATCH, mtr);

  page_zip = buf_block_get_page_zip(root_block);
  page_set_ssn_id(root_block, page_zip, next_ssn, mtr);
```

/* 【注】★ 把新 SSN 写回 **root 页**是为了崩溃恢复：重启后内存的 `rtr_ssn.seq_no`
   还没初始化，就从 root 页读回来 +1（见后文 `btr0cur.cc:1248-1268`）。 */

**插入仍放不下 → 二次分裂**（`goto func_start` 回到标签重来）：

```c
  /* If the new res insert fail, we need to do another split
   again. */
  if (!rec) {
    ...
    if (cursor->m_own_rtr_info) {
      /* We need to clean the parent path here and search father node later,
      otherwise, it's possible that find a wrong parent. */
      rtr_clean_rtr_info(cursor->rtr_info, true);
    }

    cursor->rtr_info = nullptr;
    n_iterations++;

    rec_t *i_rec =
        page_rec_get_next(page_get_infimum_rec(buf_block_get_frame(block)));
    btr_cur_position(cursor->index, i_rec, block, cursor);

    goto func_start;
  }
  ...
  MONITOR_INC(MONITOR_INDEX_SPLIT);
```

/* 【注】★ 那条注释解释了为什么要 `rtr_clean_rtr_info()`：**不清父路径就会找到错的父节点**。
   这是 R-tree 分裂比 B-tree 复杂的地方——B-tree 分裂只需重定位 cursor，R-tree 还得清搜索路径。 */

### MBR 上溯：两条路

**常规插入**（`rtr_ins_enlarge_mbr()`，`gis0rtree.cc:1207-1269`）——只有 `mbr_inc != 0` 才改：

```c
  /* If no rtr_info or rtree is one level tree, return. */
  if (!btr_cur->rtr_info || btr_cur->tree_height == 1) {
    return (err);
  }
  ...
  for (ulint i = 1; i < btr_cur->tree_height; i++) {
    node_visit = rtr_get_parent_node(btr_cur, i, true);
    ut_ad(node_visit != nullptr);

    /* If there's no mbr enlarge, return.*/
    if (node_visit->mbr_inc == 0) {
      block = node_visit->cursor->get_block();
      continue;
    }

    /* Calculate the mbr of the child page. */
    rtr_page_cal_mbr(index, block, &new_mbr, heap);

    /* Get father block. */
    btr_cur_t cursor;
    offsets = rtr_page_get_father_block(nullptr, heap, index, block, mtr,
                                        btr_cur, &cursor);
    ...
    /* Update the mbr field of the rec. */
    if (!rtr_update_mbr_field(&cursor, offsets, nullptr, page, &new_mbr,
                              nullptr, mtr)) {
      err = DB_ERROR;
      break;
    }
```

**分裂后**（`rtr_adjust_upper_level()`，`gis0rtree.cc:557-722`）——先改旧页的父 MBR，再为新页插入一条 node ptr：

```c
/** Update parent page's MBR and Predicate lock information during a split */
static void rtr_adjust_upper_level(
    btr_cur_t *sea_cur,     /*!< in: search cursor */
    uint32_t flags,         /*!< in: undo logging and locking flags */
    buf_block_t *block,     /*!< in/out: page to be split */
    buf_block_t *new_block, /*!< in/out: the new half page */
    rtr_mbr_t *mbr,         /*!< in: MBR on the old page */
    rtr_mbr_t *new_mbr,     /*!< in: MBR on the new page */
    mtr_t *mtr)             /*!< in: mtr */
{
  ...
  /* Set new mbr for the old page on the upper level. */
  offsets = rtr_page_get_father_block(nullptr, heap, index, block, mtr, sea_cur,
                                      &cursor);

  page_cursor = btr_cur_get_page_cur(&cursor);

  rtr_get_mbr_from_rec(page_cursor->rec, offsets, &parent_mbr);

  rtr_update_mbr_field(&cursor, offsets, nullptr, page, mbr, nullptr, mtr);

  /* Already updated parent MBR, reset in our path */
  if (sea_cur->rtr_info) {
    node_visit_t *node_visit = rtr_get_parent_node(sea_cur, level + 1, true);
    if (node_visit) {
      node_visit->mbr_inc = 0;
    }
  }

  /* Insert the node for the new page. */
  node_ptr_upper = rtr_index_build_node_ptr(
      index, new_mbr, page_rec_get_next(page_get_infimum_rec(new_page)),
      new_page_no, heap);
  ...
  err = btr_cur_optimistic_insert(
      flags | BTR_NO_LOCKING_FLAG | BTR_KEEP_SYS_FLAG | BTR_NO_UNDO_LOG_FLAG,
      &cursor, &offsets, &heap, node_ptr_upper, &rec, &dummy_big_rec, nullptr,
      mtr);

  if (err == DB_FAIL) {
    ...
    err = btr_cur_pessimistic_insert(
        flags | BTR_NO_LOCKING_FLAG | BTR_KEEP_SYS_FLAG | BTR_NO_UNDO_LOG_FLAG,
        &cursor, &offsets, &new_heap, node_ptr_upper, &rec, &dummy_big_rec,
        nullptr, mtr);
    ...
  }
  ...
  lock_prdt_update_parent(block, new_block, &prdt, &new_prdt,
                          page_cursor->block->page.id);
```

/* 【注】★ 上层插入 node ptr 时带了三个 flag：`BTR_NO_LOCKING_FLAG`（不加普通锁，
   谓词锁由 `lock_prdt_update_parent()` 单独处理）、`BTR_KEEP_SYS_FLAG`、
   `BTR_NO_UNDO_LOG_FLAG`（**内部结点的改动不记 undo**）。 */

`rtr_update_mbr_field()`（`gis0rtree.cc:246-299`）——**最左记录要 in-place 更新**：

```c
  if (rec_info & REC_INFO_MIN_REC_FLAG) {
    /* When the rec is minimal rec in this level, we do
     in-place update for avoiding it move to other place. */
    ...
    rtr_update_mbr_field_in_place(index, rec, offsets, mbr, mtr);
```

/* 【注】★ 为什么最左记录必须 in-place：它是该层的"最小记录"标记（`REC_INFO_MIN_REC_FLAG`），
   一旦被删除重建就会丢失标记。 */

### 删除与合并：R-tree 只在两处有分支

★ `rtr_page_delete()` **不存在**。R-tree 删除**复用 B-tree 的**删除函数，只有两处特化：

**(a) 乐观删除无 R-tree 分支**（`btr0cur.cc:4704-4783`）——说明记录级删除与 B-tree 完全同构：

```c
bool btr_cur_optimistic_delete_func(btr_cur_t *cursor,
                                    IF_DEBUG(ulint flags, ) mtr_t *mtr) {
  ...
  /* This is intended only for leaf page deletions */

  block = btr_cur_get_block(cursor);

  ut_ad(page_is_leaf(buf_block_get_frame(block)));
  ...
  if (no_compress_needed) {
    ...
    lock_update_delete(block, rec);

    btr_search_update_hash_on_delete(cursor);
    ...
      page_cur_delete_rec(btr_cur_get_page_cur(cursor), cursor->index, offsets,
                          mtr);
    ...
  } else {
    /* prefetch siblings of the leaf for the pessimistic
    operation. */
    btr_cur_prefetch_siblings(block);
  }
```

**(b) 悲观删除里删掉"最左 node pointer"时，父 MBR 要改成新最左记录的 MBR**（`btr0cur.cc:4903-4942`）：

```c
    } else if (dict_index_is_spatial(index)) {
      /* For rtree, if delete the leftmost node pointer,
      we need to update parent page. */
      rtr_mbr_t father_mbr;
      rec_t *father_rec;
      btr_cur_t father_cursor;
      ulint *offsets;
      bool upd_ret;
      ulint len;

      rtr_page_get_father_block(nullptr, heap, index, block, mtr, nullptr,
                                &father_cursor);
      offsets = rec_get_offsets(btr_cur_get_rec(&father_cursor), index, nullptr,
                                ULINT_UNDEFINED, UT_LOCATION_HERE, &heap);

      father_rec = btr_cur_get_rec(&father_cursor);
      rtr_read_mbr(rec_get_nth_field(nullptr, father_rec, offsets, 0, &len),
                   &father_mbr);

      upd_ret = rtr_update_mbr_field(&father_cursor, offsets, nullptr, page,
                                     &father_mbr, next_rec, mtr);
```

/* 【注】★ 注意它**不是收缩父 MBR**，而是直接用"新最左记录"的 MBR 覆盖。
   这就是"R-tree 的父 MBR 只扩不缩"的直观体现——真要收缩得等页合并（`btr_compress`）。 */

**(c) 合并时才更新父 MBR**（`btr0btr.cc:3122-3144`，在 `btr_compress` 内）：

```c
    /* For rtree, we need to update father's mbr. */
    if (dict_index_is_spatial(index)) {
      /* We only support merge pages with the same parent
      page */
      if (!rtr_check_same_block(index, &cursor2,
                                btr_cur_get_block(&father_cursor), merge_block,
                                heap)) {
        is_left = false;
        goto retry;
      }

      /* Set rtr_info for cursor2, since it is
      necessary in recursive page merge. */
      cursor2.rtr_info = cursor->rtr_info;
      cursor2.tree_height = cursor->tree_height;
      ...
      /* Check if parent entry needs to be updated */
      mbr_changed = rtr_merge_mbr_changed(&cursor2, &father_cursor, offsets2,
                                          offsets, &new_mbr);
    }
```

/* 【注】★ "**We only support merge pages with the same parent page**"——
   R-tree 的页合并比 B-tree 受限：不同父的页不让合。 */

**(d) 删 node pointer**：`rtr_node_ptr_delete()`（`gis0rtree.cc:1578-1589`）：

```c
void rtr_node_ptr_delete(btr_cur_t *sea_cur, mtr_t *mtr) {
  dberr_t err;

  auto compressed =
      btr_cur_pessimistic_delete(&err, true, sea_cur, BTR_CREATE_FLAG, false, 0,
                                 0, 0, mtr, nullptr, nullptr);
  ut_a(err == DB_SUCCESS);

  if (!compressed) {
    btr_cur_compress_if_useful(sea_cur, false, mtr);
  }
}
```

### 并发与特殊机制

#### 谓词锁：R-tree 上没有 gap lock

`lock0lock.h:100` 的设计注释："*Also, each predicate lock (from GIS) is tied to a page, not a record.*"

- 锁标志：`LOCK_PREDICATE = 8192`、`LOCK_PRDT_PAGE = 16384`，各有独立哈希表 `lock_sys->prdt_hash` / `prdt_page_hash`；
- 锁谓词结构（`lock0prdt.h:40`）：`typedef struct lock_prdt { void *data; uint16 op; } lock_prdt_t;`——`data` 指向 MBR，`op` 是 `PAGE_CUR_*` 几何模式；
- **读路径**：serializable 隔离时 `rtr_info->need_prdt_lock` → `lock_init_prdt_from_mbr` 构造 MBR 谓词锁（`btr0cur.cc:1417` 起）；定位类搜索还会 `lock_place_prdt_page_lock` 给相关子页上页锁防收缩；
- **写路径**：插入前 `lock_prdt_insert_check_and_lock`（检查已有谓词锁与插入 MBR 是否冲突，含 `LOCK_INSERT_INTENTION` 语义）；冲突判定 `lock_prdt_has_to_wait` 用 **MBR 相交测试**代替记录位图测试；
- **分裂/丢弃**：`lock_prdt_update_split` / `lock_prdt_update_parent` / `lock_prdt_page_free_from_discard` 随结构变化迁移。

**★★ 为什么 R-Tree 上没有 gap lock——四处源码佐证**

**① 最直接的一处断言**（`storage/innobase/lock/lock0lock.cc:5414`，在 `lock_rec_inherit_to_gap()` 里）：

```cpp
    /* Spatial index does not use GAP lock protection. It uses
    "predicate lock" to protect the "range" */
    ut_ad(!dict_index_is_spatial(index));
```

> ★ 插入时的 gap 继承逻辑对 spatial index **根本不该被调用**。

**② 读路径强制 `LOCK_REC_NOT_GAP`**（`storage/innobase/row/row0sel.cc:1681`）：

```cpp
    if (trx->skip_gap_locks() || dict_index_is_spatial(index)) {
      if (page_rec_is_supremum(rec)) goto next_rec;
      lock_type = LOCK_REC_NOT_GAP;
    } else {
      lock_type = LOCK_ORDINARY;
    }
```

> ★ 空间索引的记录锁一律 `LOCK_REC_NOT_GAP`，**与 READ COMMITTED 同等对待**。

**③ 结构原因**（见理论基础节）：`cmp_gis_field()` 对 4 个谓词只返回 `0/1`，没有"大于/小于" ⇒ **记录之间不存在可定义的区间**，gap 无从谈起。

**④ 谓词锁锁在 infimum 上**（`storage/innobase/include/lock0priv.h:638`）：

```cpp
constexpr uint32_t PRDT_HEAPNO = PAGE_HEAP_NO_INFIMUM;
```

> ★ 谓词锁不是锁某条用户记录，而是锁 **`heap_no = 1`（infimum）这个虚拟记录**——因为谓词覆盖的是整个页/整个区域，而不是一行。

**★ 谓词锁的 MBR 怎么存**（`storage/innobase/lock/lock0prdt.cc:632`）：

```cpp
void lock_init_prdt_from_mbr(lock_prdt_t *prdt, rtr_mbr_t *mbr, ulint mode,
                             mem_heap_t *heap) {
  memset(prdt, 0, sizeof(*prdt));
  if (heap != nullptr) {
    prdt->data = mem_heap_alloc(heap, sizeof(*mbr));
    ut_memcpy(prdt->data, mbr, sizeof(*mbr));
  } else {
    prdt->data = static_cast<void *>(mbr);
  }
  prdt->op = static_cast<uint16>(mode);       /* ★ op 存的就是 page_cur_mode_t */
}
```
```cpp
/* storage/innobase/lock/lock0prdt.cc:53 —— 谓词"贴"在 lock_t 后面 */
lock_prdt_t *lock_get_prdt_from_lock(const lock_t *lock) {
  lock_prdt_t *prdt = reinterpret_cast<lock_prdt_t *>(
      &((reinterpret_cast<byte *>(const_cast<lock_t *>(&lock[1])))[UNIV_WORD_SIZE]));
  return (prdt);
}
```

> ★★ 谓词就"贴"在 `lock_t` 结构体后面（`&lock[1]` + 一个字长对齐），MBR 再从 `prdt->data` 指出去。
> ⚠️ 真名是 `lock_init_prdt_from_mbr()` / `lock_prdt_set_prdt()`，**不存在** `lock_prdt_set_mbr()`；**不存在** `lock_prdt_page_t`（页锁复用同一个 `lock_prdt_t`，只是 `type_mode` 不同）。

**★★ 谓词锁的冲突判定复用同一批几何谓词**（`lock0prdt.cc:95`）——这一点很优雅：

```cpp
static bool lock_prdt_consistent(lock_prdt_t *prdt1, lock_prdt_t *prdt2,
                                 ulint op, const dd::Spatial_reference_system *srs) {
  ...
  switch (action) {
    case PAGE_CUR_CONTAIN:   ret = mbr_contain_cmp(srs, mbr1, mbr2); break;
    case PAGE_CUR_DISJOINT:  ret = mbr_disjoint_cmp(srs, mbr1, mbr2); break;
    case PAGE_CUR_MBR_EQUAL: ret = mbr_equal_cmp(srs, mbr1, mbr2); break;
    case PAGE_CUR_INTERSECT: ret = mbr_intersect_cmp(srs, mbr1, mbr2); break;
    case PAGE_CUR_WITHIN:    ret = mbr_within_cmp(srs, mbr1, mbr2); break;
```

> ★ 锁冲突判定与索引搜索**共用** `mbr_*_cmp` 系列——同一套几何语义同时服务于"搜索"和"加锁"。

**★ 两张独立的哈希表**（`storage/innobase/include/lock0lock.h:1032`）：

```cpp
  /** The hash table of predicate (LOCK_PREDICATE) locks */
  hash_table_t *prdt_hash;
  /** The hash table of the predicate page (LOCK_PRD_PAGE) locks */
  // innodb没有页锁，这个页锁是专门针对 R-tree 的。
  hash_table_t *prdt_page_hash;
```

#### SSN 与 rtr_track：并发搜索的恢复基础

**SSN（Split Sequence Number）**：`dict_index_t::rtr_ssn`（`rtr_ssn_t`，mutex + 自增 seq_no），存在**页头**（`page_get_ssn_id`/`page_set_ssn_id`）与**搜索栈节点**（`node_visit_t.seq_no`，下潜前取当前值）。分裂时旧页保留 `current_ssn`、新页与根页写入 `next_ssn`（`gis0rtree.cc:997-1000、1158-1161`）。**用途**：并发搜索游标比对栈中记录的 SSN 与页上 SSN，检测"搜索期间发生了分裂"，决定恢复/重走路径（`rtr_cur_restore_position`、`rtr_rebuild_path`，`gis0sea.cc:55-130、1011-1071`）。

**rtr_track**：`dict_index_t::rtr_track`（`rtr_info_track_t *`），`rtr_active` 向量注册/注销每个活跃搜索游标（`rtr_init_rtr_info` / `rtr_clean_rtr_info`）。消费点：`rtr_check_discard_page`（`gis0sea.cc:1073-1121`）在页被合并/丢弃时遍历所有活跃 `rtr_info`，清理其中引用该页的搜索路径。

---

## 相关的系统变量/状态变量

| 变量/常量 | 默认值 | 说明 |
|------|--------|------|
| `DICT_INDEX_SPATIAL_NODEPTR_SIZE` | 1 | 非叶记录的几何字段数（加 page no 共 2） |
| `SPDIMS` | 2 | 维度数（写死为 2 维，不支持 3D 索引） |
| `DATA_MBR_LEN` | 32 字节 | MBR 编码长度（4 × double） |
| `index->merge_threshold` | 50（%） | 与 B-tree 共用的 underfill 阈值（`DICT_INDEX_MERGE_THRESHOLD_DEFAULT`） |
| `dict_index_t::srid / rtr_srs` | — | SRID 校验信息（不进记录） |
| `dict_index_t::rtr_ssn / rtr_track` | — | 分裂序号分配器 / 活跃搜索游标跟踪 |

**★★ 8.0.39 不存在任何 R-Tree 专属的可调系统变量 / 状态变量**（★ grep 实证）：

1. `sql/sys_vars.cc` 里大小写不敏感搜 `spatial|rtree|gis|mbr` 仅 3 处命中，唯一变量是只读的能力开关：

```cpp
/* sql/sys_vars.cc:6036 */
static Sys_var_have Sys_have_rtree_keys(
    "have_rtree_keys", "have_rtree_keys",
    READ_ONLY NON_PERSIST GLOBAL_VAR(have_rtree_keys), NO_CMD_LINE);
```
> ★ 默认 `SHOW_OPTION_YES`（`mysqld.cc:10286`），只读、不可持久化、无命令行选项。**这只是"能力开关"，不是调参变量**。

2. `ha_innodb.cc` 里搜 `rtree|spatial` 共 24 处，**全是代码分支**（`dict_index_is_spatial`、`HA_CAN_RTREEKEYS`、`IT_SPATIAL`），**无一处是 `MYSQL_SYSVAR` / 状态变量导出**。
3. `optimizer_switch` 里**没有**空间相关 flag。
4. 页分裂只复用通用计数器 `MONITOR_INDEX_SPLIT`（`gis0rtree.cc:1202`），**没有 `Innodb_rtree_*`**。

**★ 相关的（非 R-Tree 专属）行为约束**：

```cpp
/* sql/sql_optimizer.cc:1974 */
          Cannot do full index scan on rtree index. It is not supported by
          Innodb as it's rtree index does not store data, but only the
          type POINT). Index scans on rtrees are probabaly not supported
```
```cpp
/* storage/innobase/handler/ha_innodb.cc:17396 */
    /* We do not maintain stats for fulltext or spatial indexes. */
```
```cpp
/* storage/innobase/handler/ha_innodb.cc:16778 */
    if (dict_index_is_spatial(index)) {
      /*Only min_key used in spatial index. */
```
> ★ 四条硬约束：① **不支持 full index scan**（R-Tree 只存 MBR 不存数据）；② **不维护统计信息**；③ **range 只用 min_key**；④ **不支持降序扫描**（`ha_innodb.cc:6372`）、**NULL 被拒**（`:2121`，`HA_ERR_NULL_IN_SPATIAL`）、**必须回聚簇**（`:8323`）。

**★ 行数估算**：`rtr_estimate_n_rows_in_range()`（`gis0rtree.cc:1660`）——只扫 root 页，按面积比例外推；`row_count_rtree_recs()`（`ha_innodb.cc:18283`）。

---

### ★ SSN：页分裂的"版本号"，存在页头被抢用的字段里

`storage/innobase/include/gis0type.h:57-58`、`:159-163`：

```c
/* Node Sequence Number. Only updated when page splits */
typedef uint32_t node_seq_t;
```

```c
/* Node Sequence Number and mutex protects it. */
typedef struct rtree_ssn {
  ib_mutex_t mutex;  /*!< mutex protect the seq num */
  node_seq_t seq_no; /*!< the SSN (node sequence number) */
} rtr_ssn_t;
```

★ **SSN 抢用了 FIL 头的 `FIL_PAGE_FILE_FLUSH_LSN`**（`storage/innobase/include/fil0types.h:103-104`）：

```c
/** This overloads FIL_PAGE_FILE_FLUSH_LSN for RTREE Split Sequence Number */
constexpr uint32_t FIL_RTREE_SPLIT_SEQ_NUM = FIL_PAGE_FILE_FLUSH_LSN;
```

/* 【注】★ R-tree 页不参与 redo 的 flush LSN 语义（索引页的 LSN 另有 `FIL_PAGE_LSN`），
   所以这 8 字节可以安全地抢来当 SSN。这是"空间换字段"的典型做法。 */

读写与分配（`gis0rtree.ic:124-149`；★ 真名 `rtr_get_new_ssn_id` / `rtr_get_current_ssn_id`，
**不是** `rtr_get_ssn`）：

```c
/** Allocates a new Split Sequence Number.
 @return new SSN id */
static inline node_seq_t rtr_get_new_ssn_id(
    dict_index_t *index) /*!< in/out: the index struct */
{
  node_seq_t ssn;

  mutex_enter(&(index->rtr_ssn.mutex));
  ssn = ++index->rtr_ssn.seq_no;
  mutex_exit(&(index->rtr_ssn.mutex));

  return (ssn);
}
/** Get the current Split Sequence Number.
 @return current SSN id */
static inline node_seq_t rtr_get_current_ssn_id(
    dict_index_t *index) /*!< in: index struct */
{
  node_seq_t ssn;

  mutex_enter(&(index->rtr_ssn.mutex));
  ssn = index->rtr_ssn.seq_no;
  mutex_exit(&(index->rtr_ssn.mutex));

  return (ssn);
}
```

```c
/** Returns the RTREE SPLIT SEQUENCE NUMBER (FIL_RTREE_SPLIT_SEQ_NUM).
@param[in]      page    page
@return SPLIT SEQUENCE NUMBER */
static inline node_seq_t page_get_ssn_id(const page_t *page) {
  ut_ad(page);

  return (static_cast<node_seq_t>(
      mach_read_from_8(page + FIL_RTREE_SPLIT_SEQ_NUM)));
}
```

### ★ SSN 解决什么问题：并发插入导致分裂时查询不丢数据

**搜索恢复**（`gis0sea.cc:1198-1267`）——页被分裂过就顺着右兄弟继续找：

```c
  /* Page has changed, for R-Tree, the page cannot be shrunk away,
  so we search the page and its right siblings */
  buf_block_t *block;
  node_seq_t page_ssn;
  ...
  node_visit_t *node = rtr_get_parent_node(btr_cur, level, false);
  ...
  node_seq_t path_ssn = node->seq_no;
  ...
search_again:
  ...
  /* Get the page SSN */
  page = buf_block_get_frame(block);
  page_ssn = page_get_ssn_id(page);
  ...
  /* Check the page SSN to see if it has been split, if so, search
  the right page */
  if (!ret && page_ssn > path_ssn) {
    page_no = btr_page_get_next(page, mtr);
    goto search_again;
  }
```

/* 【注】★ 判据是 **`page_ssn > path_ssn`**：路径上记的 SSN 是"我下来时看到的值"，
   页当前的 SSN 更大 ⇒ 期间发生过分裂 ⇒ 记录可能已被搬到右兄弟页。
   而**页不会 shrink away**（R-tree 不做页删除，只做合并且受限），所以顺着右链一路找下去必然能找到。 */

**重启恢复**（`btr0cur.cc:1248-1268`）——内存 SSN 未初始化时从 root 页读回：

```c
    if (dict_index_is_spatial(index)) {
      ut_ad(cursor->rtr_info);

      node_seq_t seq_no = rtr_get_current_ssn_id(index);

      /* If SSN in memory is not initialized, fetch
      it from root page */
      if (seq_no < 1) {
        node_seq_t root_seq_no;

        root_seq_no = page_get_ssn_id(page);

        mutex_enter(&(index->rtr_ssn.mutex));
        index->rtr_ssn.seq_no = root_seq_no + 1;
        mutex_exit(&(index->rtr_ssn.mutex));
      }
```

### `rtr_info_t`：一次搜索的完整上下文

★ 真名在 `gis0type.h:108-147`（**不是** `gis0rtree.h`）：

```c
/** Vectors holding the matching internal pages/nodes and leaf records */
typedef struct rtr_info {
  rtr_node_path_t *path; /*!< vector holding matching pages */
  rtr_node_path_t *parent_path;
  /*!< vector holding parent pages during
  search */
  matched_rec_t *matches; /*!< struct holding matching leaf records */
  ib_mutex_t rtr_path_mutex;
  /*!< mutex protect the "path" vector */
  buf_block_t *tree_blocks[RTR_MAX_LEVELS + RTR_LEAF_LATCH_NUM];
  /*!< tracking pages that would be locked
  at leaf level, for future free */
  ulint tree_savepoints[RTR_MAX_LEVELS + RTR_LEAF_LATCH_NUM];
  /*!< savepoint used to release latches/blocks
  on each level and leaf level */
  rtr_mbr_t mbr;       /*!< the search MBR */
  que_thr_t *thr;      /*!< the search thread */
  mem_heap_t *heap;    /*!< memory heap */
  btr_cur_t *cursor;   /*!< cursor used for search */
  dict_index_t *index; /*!< index it is searching */
  bool need_prdt_lock;
  /*!< whether we will need predicate lock
  the tree */
  bool need_page_lock;
  /*!< whether we will need predicate page lock
  the tree */
  bool allocated; /*!< whether this structure is allocate or
                on stack */
  bool mbr_adj;   /*!< whether mbr will need to be enlarged
                  for an insertion operation */
  bool fd_del;    /*!< found deleted row */
  const dtuple_t *search_tuple;
  /*!< search tuple being used */
  page_cur_mode_t search_mode;
  /*!< current search mode */

  /* TODO: This is for a temporary fix, will be removed later */
  bool *is_dup;
  /*!< whether the current rec is a duplicate record. */
} rtr_info_t;
```

/* 【注】① 三个容器各司其职：`path`（匹配的非叶页栈）、`parent_path`（父路径，插入时用）、
   `matches`（匹配的叶子记录）；② `tree_blocks` + `tree_savepoints` 是**为将来释放 latch 做准备**，
   与 B-tree 的 `btr_pcur_t` 类似但更复杂；③ `mbr_adj` 是"插入时发现父 MBR 需要扩大"的标志，
   见下。 */

### 谓词锁：R-tree 上没有 gap lock

`lock_prdt_t`（`storage/innobase/include/lock0prdt.h:39-43`）：

```c
/* Predicate lock data */
typedef struct lock_prdt {
  void *data; /* Predicate data */
  uint16 op;  /* Predicate operator */
} lock_prdt_t;
```

★ **冲突判定本身就是一个几何谓词**（`lock0prdt.cc:95-141`）——这是 R-tree 锁与 B-tree 锁的根本差别：

```c
/** Check whether two predicate locks are compatible with each other
...
@return true if consistent */
static bool lock_prdt_consistent(lock_prdt_t *prdt1, lock_prdt_t *prdt2,
                                 ulint op,
                                 const dd::Spatial_reference_system *srs) {
  ...
  switch (action) {
    case PAGE_CUR_CONTAIN:
      ret = mbr_contain_cmp(srs, mbr1, mbr2);
      break;
    case PAGE_CUR_DISJOINT:
      ret = mbr_disjoint_cmp(srs, mbr1, mbr2);
      break;
    case PAGE_CUR_MBR_EQUAL:
      ret = mbr_equal_cmp(srs, mbr1, mbr2);
      break;
    case PAGE_CUR_INTERSECT:
      ret = mbr_intersect_cmp(srs, mbr1, mbr2);
      break;
    case PAGE_CUR_WITHIN:
      ret = mbr_within_cmp(srs, mbr1, mbr2);
      break;
    default:
      ib::error(ER_IB_MSG_645) << "invalid operator " << action;
      ut_error;
  }

  return (ret);
}
```

/* 【注】★ B-tree 的锁冲突是"**是否同一条记录 / 同一个 gap**"（离散的）；
   R-tree 的锁冲突是"**两个 MBR 是否满足某个几何关系**"（连续的）。
   这就是为什么它必须叫"谓词锁"——锁的对象是一个**谓词（条件）**而非一个位置。 */

插入侧的检查（`lock0prdt.cc:428-517`，节选）：

```c
dberr_t lock_prdt_insert_check_and_lock(
    ulint flags,         /*!< in: if BTR_NO_LOCKING_FLAG bit is
                         set, does nothing */
    const rec_t *rec,    /*!< in: record after which to insert */
    buf_block_t *block,  /*!< in/out: buffer block of rec */
    dict_index_t *index, /*!< in: index */
    que_thr_t *thr,      /*!< in: query thread */
    mtr_t *mtr,          /*!< in/out: mini-transaction */
    lock_prdt_t *prdt)   /*!< in: Predicates with Minimum Bound
                         Rectangle */
{
  ...
  /* Only need to check locks on prdt_hash */
  lock = lock_rec_get_first(lock_sys->prdt_hash, block, PRDT_HEAPNO);

  if (lock != nullptr) {
    ut_ad(lock->type_mode & LOCK_PREDICATE);

    /* If another transaction has an explicit lock request which locks
    the predicate, waiting or granted, on the successor, the insert
    has to wait.

    Similar to GAP lock, we do not consider lock from inserts conflicts
    with each other */

    const ulint mode = LOCK_X | LOCK_PREDICATE | LOCK_INSERT_INTENTION;

    const lock_t *wait_for =
        lock_prdt_other_has_conflicting(mode, block, prdt, trx);
    ...
```

以及"两个插入意向不互斥"（与 gap lock 同构，`lock0prdt.cc:185-206`）：

```c
    if (!(type_mode & LOCK_INSERT_INTENTION)) {
      /* PREDICATE locks without LOCK_INSERT_INTENTION flag
      do not need to wait for anything. This is because
      different users can have conflicting lock types
      on predicates. */

      return false;
    }

    if (lock2->type_mode & LOCK_INSERT_INTENTION) {
      /* No lock request needs to wait for an insert
      intention lock to be removed. This makes it similar
      to GAP lock, that allows conflicting insert intention
      locks */
      return false;
    }
```

插入时的调用点（`btr0cur.cc:2752-2765`）：

```c
  if (!(flags & BTR_NO_LOCKING_FLAG)) {
    if (dict_index_is_spatial(index)) {
      lock_prdt_t prdt;
      rtr_mbr_t mbr;

      rtr_get_mbr_from_tuple(entry, &mbr);

      /* Use on stack MBR variable to test if a lock is
      needed. If so, the predicate (MBR) will be allocated
      from lock heap in lock_prdt_insert_check_and_lock() */
      lock_init_prdt_from_mbr(&prdt, &mbr, 0, nullptr);

      err = lock_prdt_insert_check_and_lock(
          flags, rec, btr_cur_get_block(cursor), index, thr, mtr, &prdt);
```

/* 【注】★ 那段注释说明了一个优化：**先用栈上的 MBR 试探一下要不要加锁**，
   确实需要才在 lock heap 里分配（避免无谓的内存分配）。 */

页锁（防止搜索路径上的页被 shrink，`lock0prdt.cc:746-796`）：

```c
dberr_t lock_place_prdt_page_lock(const page_id_t &page_id, dict_index_t *index,
                                  que_thr_t *thr) {
  ...
  RecID rec_id(page_id, PRDT_HEAPNO);
  locksys::Shard_latch_guard guard{UT_LOCATION_HERE, page_id};

  const lock_t *lock =
      lock_rec_get_first_on_page_addr(lock_sys->prdt_page_hash, page_id);

  const ulint mode = LOCK_S | LOCK_PRDT_PAGE;
  ...
```

/* 【注】★ `PRDT_HEAPNO` 是一个**虚拟 heap no**——谓词锁不是锁在某条记录上，
   而是锁在"页 + 一个约定的 heap no"，即**锁整个页的谓词**。 */

### 查询路径

★ `rtr_search()` **不存在**。真名 `rtr_cur_search_with_match()`（`gis0sea.cc:1486-1812`），
由 `btr_cur_search_to_nth_level()` 在 R-tree 分支调用（`btr0cur.cc:1369`）：

```c
    found = rtr_cur_search_with_match(block, index, tuple, page_mode,
                                      page_cursor, cursor->rtr_info);
```

**下潜时的模式改写**（`btr0cur.cc:1324-1348`）——这是理解 R-tree 搜索的关键：

```c
  if (dict_index_is_spatial(index)) {
    /* Remember the page search mode */
    search_mode = page_mode;

    /* Some adjustment on search mode, when the
    page search mode is PAGE_CUR_RTREE_LOCATE
    or PAGE_CUR_RTREE_INSERT, as we are searching
    with MBRs. When it is not the target level, we
    should search all sub-trees that "CONTAIN" the
    search range/MBR. When it is at the target
    level, the search becomes PAGE_CUR_LE */
    if (page_mode == PAGE_CUR_RTREE_LOCATE && level == height) {
      if (level == 0) {
        page_mode = PAGE_CUR_LE;
      } else {
        page_mode = PAGE_CUR_RTREE_GET_FATHER;
      }
    }

    if (page_mode == PAGE_CUR_RTREE_INSERT) {
      page_mode = (level == height) ? PAGE_CUR_LE : PAGE_CUR_RTREE_INSERT;

      ut_ad(!page_is_leaf(page) || page_mode == PAGE_CUR_LE);
    }
```

/* 【注】★ 两条规则：① **非目标层**要找出**所有**与查询 MBR 有交的子树，
   所以是 CONTAIN/INTERSECT 双判；② **到了目标层（叶子）才退化成 `PAGE_CUR_LE`**。 */

**插入时的子树选择：按"面积扩大最小"**（`gis0sea.cc:1486-1812` 内 `PAGE_CUR_RTREE_INSERT` 分支）：

```c
        case PAGE_CUR_RTREE_INSERT:
          double increase;

          cmp = cmp_dtuple_rec_with_gis(tuple, rec, offsets, PAGE_CUR_WITHIN,
                                        index->rtr_srs.get());

          if (cmp != 0) {
            double area{0.0};
            increase = rtr_rec_cal_increase(tuple, rec, offsets, &area,
                                            index->rtr_srs.get());
            /* Once it goes beyond DBL_MAX or
            they are both DBL_MAX, it would not
            make sense to record such value,
            just make it DBL_MAX / 2  */
            if (increase >= DBL_MAX || (increase == 0 && std::isfinite(area))) {
              increase = DBL_MAX / 2;
            }

            if (increase < least_inc) {
              least_inc = increase;
              best_rec = rec;
            } else if (best_rec && best_rec == first_rec) {
              /* if first_rec is set,
              we will try to avoid it */
              least_inc = increase;
              best_rec = rec;
            }
          }
          break;
```

/* 【注】★ 三点：① 优先"能容纳（WITHIN）"的子树；都不容纳则挑**面积扩大最小**的；
   ② `increase >= DBL_MAX` 或"increase==0 但 area 有限"这类病态值**统一降为 `DBL_MAX/2`**——
   防止选出无意义的结果；③ `best_rec == first_rec` 时**刻意避开最左记录**（最左记录有
   `REC_INFO_MIN_REC_FLAG` 标记，动了它代价大）。 */

非叶层匹配时**记下当时的 SSN** 并加页锁：

```c
        if (!is_leaf) {
          ...
          /* Get current SSN, before we insert
          it into the path stack */
          new_seq = rtr_get_current_ssn_id(index);

          rtr_non_leaf_stack_push(rtr_info->path, page_no, new_seq, level - 1,
                                  0, nullptr, 0);
          ...
          if (!srv_read_only_mode && (rtr_info->need_page_lock || !is_loc)) {
            /* Lock the page, preventing it
            from being shrunk */
            lock_place_prdt_page_lock({space, page_no}, index, rtr_info->thr);
          }
```

### 行数估算：只读 root 页，按面积占比

`rtr_estimate_n_rows_in_range()`（`gis0rtree.cc:1655-1808`，节选）：

```c
/** Estimates the number of rows in a given area.
@param[in]      index   index
@param[in]      tuple   range tuple containing mbr, may also be empty tuple
@param[in]      mode    search mode
@return estimated number of rows */
int64_t rtr_estimate_n_rows_in_range(dict_index_t *index, const dtuple_t *tuple,
                                     page_cur_mode_t mode) {
  /* Check tuple & mode */
  if (tuple->n_fields == 0) {
    return (HA_POS_ERROR);
  }

  switch (mode) {
    case PAGE_CUR_DISJOINT:
    case PAGE_CUR_CONTAIN:
    case PAGE_CUR_INTERSECT:
    case PAGE_CUR_WITHIN:
    case PAGE_CUR_MBR_EQUAL:
      break;
    default:
      return (HA_POS_ERROR);
  }
  ...
  block = btr_block_get(page_id, page_size, RW_S_LATCH, UT_LOCATION_HERE, index,
                        &mtr);
  page = buf_block_get_frame(block);
  n_recs = page_header_get_field(page, PAGE_N_RECS);
  ...
    } else {
      switch (mode) {
        case PAGE_CUR_CONTAIN:
        case PAGE_CUR_INTERSECT:
          area += rtree_area_overlapping(index->rtr_srs.get(), range_mbr_ptr,
                                         field, DATA_MBR_LEN) /
                  rec_area;
          break;

        case PAGE_CUR_DISJOINT:
          area += 1;
          area -= rtree_area_overlapping(index->rtr_srs.get(), range_mbr_ptr,
                                         field, DATA_MBR_LEN) /
                  rec_area;
          break;

        case PAGE_CUR_WITHIN:
        case PAGE_CUR_MBR_EQUAL:
          if (rtree_key_cmp(PAGE_CUR_WITHIN, range_mbr_ptr, DATA_MBR_LEN, field,
                            DATA_MBR_LEN, index->rtr_srs.get())) {
            area += range_area / rec_area;
          }

          break;
        default:
          ut_error;
      }
    }
  ...
  if (!std::isfinite(area)) {
    return (HA_POS_ERROR);
  }

  return (static_cast<int64_t>(dict_table_get_n_rows(index->table) * area /
                               n_recs));
}
```

/* 【注】★ 与 B-tree 的 `btr_estimate_n_rows_in_range()` 三点根本差异：
   ① **只有一个 tuple**（min_key），没有 max_key——空间查询是"一个 MBR + 一个几何谓词"；
   ② **不下潜**，只 S-latch root 页扫一遍；③ **按面积占比外推**（`重叠面积/子树MBR面积`
   加权求和，最后 `n_rows * area / n_recs`），而 B-tree 按记录数外推。
   ⇒ 这说明空间索引的行数估算**比 B-tree 更粗**，且完全依赖 root 页的 MBR 分布。 */

### 系统变量：没有专属变量

★ 实测定论：**不存在任何 R-tree / 空间索引专属的可调系统变量**
（在 `sql/sys_vars.cc` grep `spatial|geometry|srid|gis` 均 0 命中）。只有两个**只读能力开关**：

```c
static Sys_var_have Sys_have_geometry(
    "have_geometry", "have_geometry",
    READ_ONLY NON_PERSIST GLOBAL_VAR(have_geometry), NO_CMD_LINE);
```

```c
static Sys_var_have Sys_have_rtree_keys(
    "have_rtree_keys", "have_rtree_keys",
    READ_ONLY NON_PERSIST GLOBAL_VAR(have_rtree_keys), NO_CMD_LINE);
```

两者恒为 YES（`sql/mysqld.cc:10284-10286`）——编译期决定，无运行时开关：

```c
  have_geometry = SHOW_OPTION_YES;

  have_rtree_keys = SHOW_OPTION_YES;
```

/* 【注】★ 所以空间索引**没有可调参数**。要影响它的行为只能靠表定义（SRID）与
   统计类变量（见 [`stats.md`](stats.md)）。SRS 本身存在
   `mysql.st_spatial_reference_systems` DD 表里，通过 `fetch_srs(index->srid)` 装载。 */

## Misc

### 操作 × 代码路径对照表

| 操作 | 共用 B-tree 路径 | R-tree 专用 |
|---|---|---|
| 逐层搜索定位 | `btr_cur_search_to_nth_level` 主干（加锁/crab） | 层内换 `rtr_cur_search_with_match`；路径栈；**AHI 禁用**（`btr0cur.cc:1390`） |
| 记录插入 | `btr_cur_optimistic/pessimistic_insert` | 入口模式 `PAGE_CUR_RTREE_INSERT`；`mbr_adj` 强制 BTR_MODIFY_TREE；成功后 `rtr_ins_enlarge_mbr` |
| 页分裂 | 新页分配 `btr_page_alloc`、`btr_page_create` | `split_rtree_node`（二次分裂）+ `rtr_split_page_move_rec_list` + `rtr_adjust_upper_level`；SSN/谓词锁迁移 |
| node ptr 构建 | `dict_index_build_node_ptr`（全键+child） | `rtr_index_build_node_ptr`（MBR+child） |
| 上层键修改 | 无（B-tree 上层键不变） | `rtr_update_mbr_field[_in_place]` |
| 页合并 | `btr_merge_blocks`、`btr_can_merge_with_page` | 合并后 `rtr_merge_and_update_mbr`；`rtr_check_discard_page` 清理活跃搜索 |
| 根页提升 | `btr_lift_page_up`（共用） | 找父亲用 rtree 版；`lock_prdt_rec_move` |
| 范围扫描 | `btr_pcur` | `rtr_pcur_open_low` / `rtr_pcur_move_to_next`（先吐完 `rtr_info->matches` 缓存的命中再翻页） |
| 行数估算 | `btr_estimate_n_rows_in_range` | `rtr_estimate_n_rows_in_range`（只接受 5 种 MBR 模式） |
| redo | 通用 `MLOG_REC_*` | MBR 原地改写自组 `MLOG_REC_UPDATE_IN_PLACE`；`mtr0log.cc:812` 按 `NODEPTR_SIZE` 解析 node ptr |
| DDL 构建 | `Builder` 排序批量建页 | **`RTree_inserter`**（扫描阶段逐条插入，见 [`types.md`](types.md)） |

> ★ `RTree_inserter::batch_insert()`（`storage/innobase/ddl/ddl0rtree.cc:82`）**确实存在** R-Tree 专用 DDL inserter，但仍是**逐 tuple** `btr_cur_search_to_nth_level(PAGE_CUR_RTREE_INSERT)` + `btr_cur_optimistic_insert`，**不是** B-tree 那种 bulk-page-load（`Btr_bulk`）。⚠️ 不存在 `rtr_build`。

### ★ R-Tree 与 B-Tree 的结构性差异

**① 搜索模式复用同一个枚举。** 没有 `enum rtree_search_mode`，`SEARCH_MODE_*` 系列常量也不存在——
全部并入 `enum page_cur_mode_t`（`page0types.h:176`）：5 个几何谓词
（`PAGE_CUR_CONTAIN/INTERSECT/WITHIN/DISJOINT/MBR_EQUAL`）+ 3 个内部模式
（`RTREE_INSERT/RTREE_LOCATE/RTREE_GET_FATHER`）。B-Tree 只用 1..4，
**`mode > PAGE_CUR_LE` 即 R-Tree**。

**② MBR 是 8 字节 double，不是 float。** `rtr_write_mbr()` 用 `mach_double_write` 原样落盘，
32 字节无压缩。结构体 `rtr_mbr_t` 定义在 **server 层 `sql/gis/rtree_support.h:39`**
（MyISAM/InnoDB 共用），不在 `gis0type.h`；InnoDB 经 `gis0geo.h` 间接 include。

**③ R-Tree 页没有专属页头字段。** `PAGE_RTREE_LEVEL` / `PAGE_RTREE_CHILD` **都不存在**——
层级复用 `PAGE_LEVEL`（叶=0，语义同 B-Tree），子页号是 node ptr 记录的**第 2 个字段**
（`DATA_SYS_CHILD`，4 字节）。唯一"额外"的是 **SSN**，且它不在 page header，
而是复用 FIL header 的 `FIL_PAGE_FILE_FLUSH_LSN`。

**④ 上溯函数的真名。** `rtr_add_child` / `rtr_attach_child` / `rtr_split_and_insert` /
`rtr_adjust_parent_mbr` **都不存在**；真名是 `rtr_ins_enlarge_mbr()`（常规插入上溯）、
`rtr_page_split_and_insert()`、`rtr_adjust_upper_level()`（分裂上溯）。
找父节点的对外入口是 `rtr_page_get_father_block()`（`rtr_page_get_father_node_ptr` 是文件内 `static`）。

**⑤ 页内只能线性扫描，与"没有 gap lock"是同一件事的两面。** `cmp_dtuple_rec_with_gis()`
对 5 个几何谓词只返回 **`0/1`（命中/不命中）**——**没有"大于/小于"**。
既无法二分定位，也就**不存在可定义的记录区间**。只有 `MBR_EQUAL` 走 `cmp_geometry_field()`
返回三值（先比左下角 `(xmin,ymin)`，再比右上角 `(xmax,ymax)`），但那只为排序定位，不构成 gap 语义。

**⑥ `MBRContains` → `PAGE_CUR_WITHIN`、`MBRWithin` → `PAGE_CUR_CONTAIN` 的"反序"是设计使然。**
源码注释明说 *"both MyISAM and Innodb implement this function in reverse order"*——
range tuple 放常量侧 MBR、记录放被索引列 MBR，主宾关系天然相反。
而 `Overlaps` / `Touches` / `Crosses` 三个**都退化成 `INTERSECT`**，MBR 层面无法区分，只能靠几何函数二次过滤。

**⑦ 非叶层判断比叶层宽松。** `CONTAIN` / `INTERSECT` / `MBR_EQUAL` 三种模式在非叶层
**都要先试 CONTAIN 再补试 INTERSECT**（见前文 `rtr_cur_search_with_match`）——
因为父 MBR 是子树的**包络**，命中条件是"子树**可能**相交或被包含"，宁可多下潜也不能漏。
`LOCATE` 在非叶层直接改写成 `WITHIN`；叶层 `INSERT` 降级成 `PAGE_CUR_LE`。

**⑧ 锁与比较的命名。** `lock_prdt_set_mbr()` **不存在** →
`lock_init_prdt_from_mbr()` / `lock_prdt_set_prdt()`；`lock_prdt_page_t` **不存在**——
页锁复用同一个 `lock_prdt_t` 结构，靠 `type_mode` 区分（`LOCK_PREDICATE` vs `LOCK_PRDT_PAGE`）。
比较函数的真名是 `cmp_dtuple_rec_with_gis` / `_internal`（`rem0cmp.cc:544`）。

**⑨ bulk load。** R-Tree **有** `RTree_inserter`，但仍是**逐条插入**，不是 B-Tree 那种 bulk load。

**★ 四个结构性事实**

1. **"页内只能线性扫描"与"没有 gap lock"是同一件事的两面**——`cmp_gis_field()` 对 5 个几何谓词只返回 `0/1`（命中/不命中），**没有"大于/小于"**。既无法二分定位，也就**不存在可定义的记录区间**。只有 `MBR_EQUAL` 走 `cmp_geometry_field()` 返回三值（先比左下角 `(xmin,ymin)`，再比右上角 `(xmax,ymax)`），但那只为排序定位，不构成 gap 语义。

2. **`MBRContains` → `PAGE_CUR_WITHIN`、`MBRWithin` → `PAGE_CUR_CONTAIN` 的"反序"是设计使然**，源码注释明说 *"both MyISAM and Innodb implement this function in reverse order"*——range tuple 放常量侧 MBR、记录放被索引列 MBR，主宾关系天然相反。而 `Overlaps` / `Touches` / `Crosses` 三个**都退化成 INTERSECT**，MBR 层面无法区分，只能靠几何函数二次过滤。

3. **非叶层判断比叶层宽松**：`CONTAIN` / `INTERSECT` / `MBR_EQUAL` 三种模式在非叶层**都要先试 CONTAIN 再补试 INTERSECT**——因为父 MBR 是子树的**包络**，命中条件是"子树**可能**相交或被包含"，宁可多下潜也不能漏。`LOCATE` 在非叶层直接改写成 `WITHIN`；叶层 `INSERT` 降级成 `PAGE_CUR_LE`。

4. **R-Tree 页在物理上与 B-Tree 几乎无差别**：记录格式完全共用（COMPACT/DYNAMIC、node pointer 同样 4 字节子页号、`PAGE_LEVEL` 叶=0）。真正的差异只有三处——① FIL 页类型 `FIL_PAGE_RTREE`；② 复用 FIL header 8 字节作 SSN（**也因此 R-Tree 页不参与 punch-hole 压缩**，见 `buf0buf.cc:5149` 注释）；③ **比较/搜索路径换成 `rtr_cur_search_with_match` + `cmp_dtuple_rec_with_gis*`**，且不维护 `PAGE_DIRECTION`/`PAGE_N_DIRECTION`、不走 AHI shortcut。

> 注：部分 `/* 【注】... */` 与 `★` 注释为本工作区人工批注，非 Oracle 上游原文。

### 易混淆点

- **分裂是 Quadratic Split**，不是线性分裂、不是 R*；且**没有最小填充率约束**（Guttman 的 40% 未实现），underfill 阈值与 B-tree 共用 `merge_threshold`（50%）。
- **"合并后 MBR 收缩"不在 `rtr_merge_mbr_changed`**——它算的是并集；真实收缩由 `rtr_update_mbr_field(child_page)` 用保留页记录重算。
- **插入的子树选择是两阶段**：先找完全容纳者（WITHIN，第一条命中即停），无容纳者才选最小面积扩大——不是纯粹的"最小扩大"。
- **R-tree 没有 gap/next-key lock**：空间一致性靠谓词锁（锁 MBR 区域）；`LOCK_PREDICATE`/`LOCK_PRDT_PAGE` 是独立于 record lock 的哈希表。
- **AHI 对 R-tree 禁用**（无序键值没有稳定的哈希学习语义）。
- **`PAGE_CUR_RTREE_INSERT` 的搜索不能只看 `PAGE_CUR_LE` 语义**：B-tree 的 GE/G 在 `btr_cur_search_to_nth_level` 里被翻译成 L/LE，R-tree 的 mode **原样透传**到非叶层（`btr0cur.cc:1014-1031`）。

### 一句话总结

R-tree = B-tree 的骨架（页、分裂/合并的物理操作、`btr_cur_search_to_nth_level` 主干）+ 几何语义替换（无序、多路下潜、最小面积扩大、MBR 上溯、二次分裂）+ 一套全新的并发原语（谓词锁、SSN、路径栈恢复）——理解它的关键不是算法本身（Guttman 1984），而是**"每次插入都可能改写祖先"这一条对 B-tree 不变量的破坏**如何在代码里处处设防。

---

## 参考

**论文**
- Guttman, A. *R-Trees: A Dynamic Index Structure for Spatial Searching*. SIGMOD, 1984.（PickSeeds/PickNext、最小面积扩大、40% 填充率——MySQL 只实现了前两者）
- Kornacker, M. and Banks, D. *High-Concurrency Locking in R-Trees*. VLDB 1995, pp. 134-145.（SSN + 谓词锁 + page lock 的理论出处，WL#6968 明确引用）

**官方文档**
- *MySQL 8.0 Reference Manual → 15.6.2.5 Spatial Indexes*（使用限制：NOT NULL、SRID）
- *MySQL 8.0 Reference Manual → 14.16 Spatial Convenience Functions*（MBR 谓词族）

**WorkLog**
- [WL#6968](https://dev.mysql.com/worklog/task/?id=6968) InnoDB GIS: R-tree index support —— 搜索与定位、SSN、三向量、模式族（**本篇最主要的一手依据**）
- [WL#6745](https://dev.mysql.com/worklog/task/?id=6745) InnoDB GIS: support DML operation for InnoDB R-tree Index —— 分裂与收缩
- [WL#6609](https://dev.mysql.com/worklog/task/?id=6609) InnoDB GIS: Support Predicate Locking for GIS index —— 谓词锁
- [WL#6455](https://dev.mysql.com/worklog/task/?id=6455) InnoDB GEOMETRY 数据类型支持
- [WL#6618](https://dev.mysql.com/worklog/task/?id=6618) 多维数据索引（**未实现**，故 `SPDIMS` 恒为 2）

**相关文档**
- 空间类型/SRID/空间函数语义：[`../server/datatype/gis.md`](../server/datatype/gis.md)
- R-tree 在索引类型谱系中的位置：[`types.md`](types.md)
- B-tree 对照（分裂/合并/搜索的完整实现）：[`btr.md`](btr.md)
- 谓词锁在锁体系中的位置：[`../infra/lock/transactional/innodb_trx_lock.md`](../infra/lock/transactional/innodb_trx_lock.md)
- 空间索引为什么不能进 change buffer：[`ibuf.md`](ibuf.md)
- 全文倒排（另一条非 B-tree 结构）：[`inverted.md`](inverted.md)
