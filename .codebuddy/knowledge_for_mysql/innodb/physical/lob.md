# InnoDB LOB 深度解析

> 基于 MySQL 8.0.39 源码。LOB（Large Object）是 InnoDB 8.0 重写的大对象存储子系统，是 JSON 部分更新能落地的物理基础。本文独立于 [`server/datatype/json.md`](../../server/datatype/json.md)，那边只保留"JSON 当 BLOB 存"的结论；server 层的四档 BLOB 宽度、长度上限与截断语义见 [`server/datatype/blob.md`](../../server/datatype/blob.md)。

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - 主线与基础构件
    - [一、物理结构：三类页 + 一个 ref](#一物理结构三类页--一个-ref)
    - [二、版本机制：lob_version 与 COW](#二版本机制lob_version-与-cow)
  - 写路径
    - [三、写入路径](#三写入路径)
  - 读路径
    - [四、读路径：版本化 MVCC 读](#四读路径版本化-mvcc-读)
  - 生命周期
    - [五、purge 回收](#五purge-回收)
    - [六、回滚](#六回滚)
    - [七、崩溃恢复](#七崩溃恢复)
  - 另一代格式
    - [八、旧式 extern 页链：Inserter / Reader / Deleter](#八旧式-extern-页链inserter--reader--deleter)
    - [九、压缩 LOB：z_read 与 z_frag 碎片页](#九压缩-lobz_read-与-z_frag-碎片页)
- [核心调用栈](#核心调用栈)
- [Misc](#Misc)
- [参考](#参考)

---

## 概述

### 是什么

LOB 是 InnoDB 存储**外部列（off-page BLOB/TEXT/JSON/GEOMETRY）**的子系统。8.0 之前叫 "externally stored fields"，只有简单的页链表；8.0 重写为 **first page + data page + index entry + 版本链** 的结构，目的就是支持**部分更新**：改一个大对象的其中几十字节，不必重写整个对象。

### 用途

- 支撑超过页半满阈值的大列（约 8KB）的 off-page 存储；
- **支撑 JSON 部分更新**：server 层算出 `Binary_diff{offset,length}`，LOB 按偏移量改字节；
- 支撑大对象的 MVCC 多版本读（旧版本保留 + purge 回收）。

### 版本演进

| 版本 | 变化 |
|------|------|
| 8.0 之前 | 旧 extern 机制：BLOB 首页 + 溢出页链表，无 index、无版本 |
| 8.0.0 | LOB 重写：引入 first page / data page / node page / index entry |
| 8.0.3 | JSON 部分更新依赖 LOB 的部分写能力 |
| 8.0.12 | WL#11328：小改动（≤100 字节）用 undo 记 Lob diff 并原地改页，避免 COW 新页（官方称最高约 3 倍 TPS） |

---

## 理论基础

### 设计模式与算法

| 模式/算法 | 体现 |
|-----------|------|
| **写时复制（COW）** | 大改动时新分配数据页 + 新 index entry，旧页保留给 MVCC（`lob0first.cc:60`、`lob0pages.cc:59`） |
| **版本链（MVCC 的 "version vault"）** | 每个 index entry 带一条 `versions` 单向链，存自己的历史版本，读时按 `lob_version` 挑（`lob0index.h:81-107`） |
| **意图日志 + 延迟执行** | first page 的释放延迟到 purge batch 末尾（`trx0purge.cc:2561`），避免多 purge 线程竞争 |
| **B+树式的链表管理** | index list / free list / versions list 都用 InnoDB 通用的 `flst`（file list）基节点 + 6 字节 `fil_addr` |
| **可重入/幂等而非原子** | LOB 回滚每轮提交一个 mtr，用 `ref.set_length(0)` 做哨兵，源码里预留了 3 个 crash 注入点 |

### 类似实现对比

| 系统 | 做法 |
|------|------|
| PostgreSQL TOAST | 大字段切片成 chunk 存 TOAST 表，更新任何一部分都要**重写整个值 + 产生新的 toast 行**，无部分更新 |
| Oracle LOB | 有 SecureFile LOB 的 chunk 级版本化，与 InnoDB 8.0 LOB 思路接近 |
| MongoDB | 文档级重写（WiredTiger 的 delta update 是较新的能力） |
| InnoDB 8.0 LOB | **字节区间级部分写 + 页级 COW + index entry 版本链** |

---

## 核心实现

### ★ 外置的决策：什么时候外置、外置哪些列、行内留多少

下面几节讲"**外置之后怎么存**"；这一节先讲"**什么时候会外置**"——决策全在 `dtuple_convert_big_rec()`（`storage/innobase/data/data0data.cc:423`）：

```cpp
big_rec_t *dtuple_convert_big_rec(dict_index_t *index, upd_t *upd, dtuple_t *entry) {
  ...
  // ★ 只有聚簇索引才外置：二级索引记录本身就短，不需要这套机制
  if (!index->is_clustered()) {
    return nullptr;
  }

  if (!dict_table_has_atomic_blobs(index->table)) {
    /* up to MySQL 5.1: store a 768-byte prefix locally */
    local_len = BTR_EXTERN_FIELD_REF_SIZE + DICT_ANTELOPE_MAX_INDEX_COL_LEN;  // 20 + 768
  } else {
    /* new-format table: do not store any BLOB prefix locally */
    local_len = BTR_EXTERN_FIELD_REF_SIZE;                                    // ★ 只留 20
  }

  size = rec_get_converted_size(index, entry);
  ...
  /* Decide which fields to shorten: the algorithm is to look for
  a variable-length field that yields the biggest savings when
  stored externally */
```

**四个要点**：

1. **★ 只有聚簇索引会外置**——二级索引直接 `return nullptr`
2. **★ `COMPACT` / `REDUNDANT`（Antelope）与 `DYNAMIC` / `COMPRESSED`（Barracuda）的关键差异就在这里**：
   - 前者行内留 **768 字节前缀** + 20B 指针（`DICT_ANTELOPE_MAX_INDEX_COL_LEN = 768`）
   - 后者**完全外置**，行内只留 20B 指针
   ⇒ 这才是 `ROW_FORMAT` 影响大字段行为的实质
3. **外置哪些列是贪心选的**——源码注释直说 *"look for a variable-length field that yields the biggest savings"*：挑**外置后节省最多的变长字段**，逐个外置直到行能塞进页
4. **触发条件是"行放不进页"**：`rec_get_converted_size()` 算出转换后大小，超过页可用空间（约半页、8KB 量级）才启动外置

⇒ ★ **所以"off-page 就是 BLOB 吗"——不完全是**。BLOB / TEXT / JSON / GEOMETRY 是典型对象，但外置的判据是"**变长且够长**"：一个足够长的 `VARCHAR` 同样会被外置；**定长列永远不会外置**。8.0 之前这套机制叫 *externally stored fields*，8.0 重写后叫 LOB。

### 一、物理结构：三类页 + 一个 ref

### 1.1 三类页

**★ 先纠正一个极易搞混的点：有 4 个同名的 `LOB_PAGE_DATA`，值各不相同**，三者不能混用：

```cpp
first_page_t::LOB_PAGE_DATA = 96;    /* lob0first.h:76 —— first page 数据区起点 */
data_page_t::LOB_PAGE_DATA  = 49;    /* lob0pages.h:39 —— data page 数据区起点 */
node_page_t::LOB_PAGE_DATA  = 39;    /* lob0impl.h:498 —— node page 数据区起点 */
ZLOB_PAGE_DATA = FIL_PAGE_DATA = 38; /* lob0lob.h:151 —— 压缩 LOB（全局常量） */
```

> ⚠️ 另一个常见误解：`LOB_HDR_PART_LEN` / `LOB_HDR_NEXT_PAGE_NO` / `LOB_HDR_SIZE`（在 `lob0lob.h:141-148`）**不是** first page 的字段——它们是**旧式（Antelope、无 LOB index）BLOB 页**的 8 字节页头。新格式 first page 用的是下面这套 `OFFSET_*`。

**FIRST PAGE —— `lob0first.h:45-79` 的完整字段布局**（16 KiB 页为例）：

```cpp
struct first_page_t : public basic_page_t {
  /** Version information. One byte. */
  static const ulint OFFSET_VERSION = FIL_PAGE_DATA;          // 38, 1B，固定写 0
  /** One byte of flag bits.  Currently only one bit (the least significant
      bit) is used, other 7 bits are available for future use.*/
  static const ulint OFFSET_FLAGS = FIL_PAGE_DATA + 1;        // 39, 1B ★ bit0=1 ⇒ 此 LOB 不再可部分更新
  /** LOB version. 4 bytes.*/
  static const uint32_t OFFSET_LOB_VERSION = OFFSET_FLAGS + 1;          // 40, 4B
  /** The latest transaction that modified this LOB. */
  static const ulint OFFSET_LAST_TRX_ID = OFFSET_LOB_VERSION + 4;       // 44, 6B
  /** The latest transaction undo_no that modified this LOB. */
  static const ulint OFFSET_LAST_UNDO_NO = OFFSET_LAST_TRX_ID + 6;      // 50, 4B
  /** Length of data stored in this page.  4 bytes. */
  static const ulint OFFSET_DATA_LEN = OFFSET_LAST_UNDO_NO + 4;         // 54, 4B
  /** The trx that created the data stored in this page. */
  static const ulint OFFSET_TRX_ID = OFFSET_DATA_LEN + 4;               // 58, 6B
  /** The offset where the list base node is located.  This is the list
      of LOB pages. */
  static const ulint OFFSET_INDEX_LIST = OFFSET_TRX_ID + 6;             // 64, 16B flst_base_node_t
  /** The offset where the list base node is located.  This is the list
      of free nodes. */
  static const ulint OFFSET_INDEX_FREE_NODES =
      OFFSET_INDEX_LIST + FLST_BASE_NODE_SIZE;                          // 80, 16B flst_base_node_t
  /** The offset where the contents of the first page begins. */
  static const ulint LOB_PAGE_DATA =
      OFFSET_INDEX_FREE_NODES + FLST_BASE_NODE_SIZE;                    // 96
  static const ulint LOB_PAGE_TRAILER_LEN = FIL_PAGE_DATA_END;          // 8
};
```

- 偏移 64 的 `index_list` = **index entry 链表**（逻辑上的 LOB 数据页序列）
- 偏移 80 的 `free_list` = **空闲 index entry 链表**（复用槽位，避免反复分配）
- `LOB_PAGE_DATA`(96) 之后**先是 10 个 index entry（600 字节），再才是 LOB 数据**：

```cpp
  /** Get the number of index entries this page can hold. */
  constexpr static ulint node_count() {
    /* Each index entry is of size 60 bytes.  We store only 10
       index entries in the first page of the LOB. ... */
    return (10);
  }
  /** Obtain the location where the data begins. */
  byte *data_begin() const {
    constexpr ulint index_array_size = node_count() * index_entry_t::SIZE;  // 10*60=600
    return (frame() + LOB_PAGE_DATA + index_array_size);                    // = frame + 696
  }
  static ulint payload() {
    return (UNIV_PAGE_SIZE - LOB_PAGE_DATA - LOB_PAGE_TRAILER_LEN);         // 16384-96-8 = 16280
  }
```

⇒ LOB 数据在 first page 里的可用空间 = `payload() - 600` = **15680 字节**。

**分配时两条 flst 链表的初始化**（10 个 entry 先全部挂到 free_list）：

```cpp
buf_block_t *first_page_t::alloc(mtr_t *alloc_mtr, bool is_bulk) {
  m_block = alloc_lob_page(m_index, alloc_mtr, hint, is_bulk);
  set_page_type();              // FIL_PAGE_TYPE_LOB_FIRST
  set_version_0();
  set_data_len(0);
  set_trx_id(0);
  flst_init(index_lst, m_mtr);
  flst_init(free_lst, m_mtr);

  byte *cur = nodes_begin();
  for (ulint i = 0; i < nc; ++i) {
    index_entry_t entry(cur, m_mtr, m_index);
    entry.init();
    flst_add_last(free_lst, cur, m_mtr);
    cur += index_entry_t::SIZE;
  }
  set_next_page_null();
  return (m_block);
}
```

**DATA PAGE —— `lob0pages.h:34-48`，页头只有 11 字节**：

```cpp
struct data_page_t : public basic_page_t {
  static const ulint OFFSET_VERSION = FIL_PAGE_DATA;            // 38, 1B
  static const ulint OFFSET_DATA_LEN = OFFSET_VERSION + 1;      // 39, 4B
  static const ulint OFFSET_TRX_ID = OFFSET_DATA_LEN + 4;       // 43, 6B
  static const ulint LOB_PAGE_DATA = OFFSET_TRX_ID + 6;         // 49  ★ 注意是 49，不是 96
};
  static ulint payload() {
    return (UNIV_PAGE_SIZE - LOB_PAGE_DATA - FIL_PAGE_DATA_END);   // 16384-49-8 = 16327
  }
```

```cpp
ulint data_page_t::write(const byte *&data, ulint &len) {
  byte *ptr = data_begin();
  ulint written = (len > payload()) ? payload() : len;
  mlog_write_string(ptr, data, written, m_mtr);
  set_data_len(written);
  data += written;
  len -= written;
  return (written);
}
```

**NODE PAGE（= index page）—— `lob0impl.h:493-510`，页头只有 1 字节**：

```cpp
/** The node page (also can be called as the index page) contains a list of
index_entry_t objects. */
struct node_page_t : public basic_page_t {
  static const ulint OFFSET_VERSION = FIL_PAGE_DATA;      // 38, 1B
  static const ulint LOB_PAGE_DATA = OFFSET_VERSION + 1;  // 39  ★ 只有 1 字节头
  ...
  void set_page_type() {
    mlog_write_ulint(frame() + FIL_PAGE_TYPE, FIL_PAGE_TYPE_LOB_INDEX, MLOG_2BYTES, m_mtr);
  }
};
ulint node_page_t::node_count() {
  return (max_space_available() / index_entry_t::SIZE);   // 16337 / 60 = 272
}
```

**index entry 只有 60 字节，落在 first page（内联 10 个）或 node page 上——实证**：

```cpp
flst_node_t *first_page_t::addr2ptr_x(const fil_addr_t &addr, mtr_t *mtr) const {
  flst_node_t *result = fut_get_ptr(space, page_size, addr, RW_X_LATCH, mtr, &block);
  const page_type_t type = block->get_page_type();
  ut_a(type == FIL_PAGE_TYPE_LOB_FIRST || type == FIL_PAGE_TYPE_LOB_INDEX);
  return result;
}
```

> ★ **别把 `node_page_t` 归到 `lob0index.h`**——它在 `lob0impl.h`。`lob0index.h` 里只有 `index_entry_mem_t` 与 `index_entry_t`。

**`index_entry_t` 的 60 字节逐字段布局**（`lob0index.h:80-107`）：

```cpp
struct index_entry_t {
  static const ulint OFFSET_PREV = 0;                                    // 0..5   6B flst 前驱
  static const ulint OFFSET_NEXT = OFFSET_PREV + FIL_ADDR_SIZE;          // 6..11  6B flst 后继
  /** Points to base node of the list of versions. The size of base node is 16 bytes. */
  static const ulint OFFSET_VERSIONS = OFFSET_NEXT + FIL_ADDR_SIZE;      // 12..27 16B ★ 版本链 base node
  /** The creator trx id. */
  static const ulint OFFSET_TRXID = OFFSET_VERSIONS + FLST_BASE_NODE_SIZE;        // 28..33 6B
  /** The modifier trx id. */
  static const ulint OFFSET_TRXID_MODIFIER = OFFSET_TRXID + 6;                    // 34..39 6B
  static const ulint OFFSET_TRX_UNDO_NO = OFFSET_TRXID_MODIFIER + 6;              // 40..43 4B
  /** The undo number of the modifier trx. */
  static const ulint OFFSET_TRX_UNDO_NO_MODIFIER = OFFSET_TRX_UNDO_NO + 4;        // 44..47 4B
  static const ulint OFFSET_PAGE_NO = OFFSET_TRX_UNDO_NO_MODIFIER + 4;            // 48..51 4B ★ 指向 first/data page
  static const ulint OFFSET_DATA_LEN = OFFSET_PAGE_NO + 4;                        // 52..55 4B（实际只写 2 字节）
  /** The LOB version number. */
  static const ulint OFFSET_LOB_VERSION = OFFSET_DATA_LEN + 4;                    // 56..59 4B ★ 该 entry 自己的版本
  /** Total length of an index node. */
  static const ulint SIZE = OFFSET_LOB_VERSION + 4;                               // = 60
};
```

> ⚠️ `set_data_len()` 写的是 **`MLOG_2BYTES`**（只占 2 字节），尽管偏移槽留了 4 字节。

**版本链的三个操作**（注意真名——**没有** `insert_version` / `get_version`）：

```cpp
  void add_version(index_entry_t &entry) const {
    flst_node_t *node = entry.get_node_ptr();
    flst_base_node_t *version_list = get_versions_ptr();
    flst_add_first(version_list, node, m_mtr);      /* 旧 entry 插到 versions 链头 */
  }

  /* The given entry becomes the old version of the current entry.
     Move the version base node from old entry to current entry. */
  void set_old_version(index_entry_t &entry) {
    flst_base_node_t *version_list = get_versions_ptr();
    ut_ad(flst_get_len(version_list) == 0);
    entry.move_version_base_node(*this);       /* ① 先搬旧 entry 原有的"更旧版本链" */
    flst_add_first(version_list, node, m_mtr); /* ② 再把旧 entry 本身挂到链头 */
  }
```

```cpp
void index_entry_t::move_version_base_node(index_entry_t &to_entry) {
  flst_base_node_t *from_node = get_versions_list();
  flst_base_node_t *to_node = to_entry.get_versions_list();
  mlog_write_string(to_node, from_node, FLST_BASE_NODE_SIZE, m_mtr);
  ut_ad(flst_get_len(from_node) == flst_get_len(to_node));
  flst_init(from_node, m_mtr);
}
```

**entry 指向的页可能是 first page 也可能是 data page**（`purge()` 里显式区分，first page 永不在此释放）：

```cpp
/** Purge the current index entry. An index entry points to either a FIRST
    page or DATA page.  That LOB page will be freed if it is DATA page.  A FIRST
    page should not be freed. */
void index_entry_t::purge(dict_index_t *index) {
  page_type_t type = fil_page_get_type(block->frame);
  if (type != FIL_PAGE_TYPE_LOB_FIRST) {
    data_page_t data_page(block, m_mtr, index);
    data_page.dealloc();
  }
  ...
}
```

| 页类型 | 常量 | 定义 | 职责 |
|--------|------|------|------|
| `FIL_PAGE_TYPE_LOB_FIRST` (24) | `fil0fil.h:1292` | `first_page_t`（`include/lob0first.h:43`） | **既是第 1 个数据页，又是控制页**：存全局 `lob_version`、index entry 链表头、空闲链表头、`last_trx_id/undo_no` |
| `FIL_PAGE_TYPE_LOB_DATA` (23) | `fil0fil.h:1289` | `data_page_t`（`include/lob0pages.h:35`） | 只装用户数据，无链表无版本 |
| `FIL_PAGE_TYPE_LOB_INDEX` (22) | `fil0fil.h:1286` | `node_page_t`（`include/lob0impl.h:495`） | index entry 的容器（first page 固定放 10 个，不够再分配 node page） |

共同基类 `basic_page_t`（`include/lob0util.h:42`）。

#### ★ 那"一个 ref"：20 字节 BLOB 引用的逐字节布局

> ⚠️ **两个常见错误**：① 以为偏移 12 处就是 4 字节长度（错——12 号字节是**标志字节**）；② 以为 `BTR_EXTERN_OFFSET` 与版本号是两个字段（错——**同一个位置**）。

```cpp
/* storage/innobase/include/lob0lob.h:102-136 */
/** Space identifier where stored. */
const ulint BTR_EXTERN_SPACE_ID = 0;      /* 字节 0..3   4B space_id */
/** page number where stored */
const ulint BTR_EXTERN_PAGE_NO = 4;       /* 字节 4..7   4B = LOB first page 页号 */
/** offset of BLOB header on that page */
const ulint BTR_EXTERN_OFFSET = 8;        /* 字节 8..11  旧式：BLOB 头在页内偏移 */
/** Version number of LOB (LOB in new format)*/
const ulint BTR_EXTERN_VERSION = BTR_EXTERN_OFFSET;  /* ★ 同位置！新格式这里存 lob_version */
/** 8 bytes containing the length of the externally stored part of the LOB.
    The 2 highest bits are reserved to the flags below. */
const ulint BTR_EXTERN_LEN = 12;          /* 字节 12..19，但 12 号字节是标志字节 */

const ulint BTR_EXTERN_OWNER_FLAG = 128UL;           /* bit7：不是 owner ⇒ 无权释放 */
const ulint BTR_EXTERN_INHERITED_FLAG = 64UL;        /* bit6：继承自旧版本 ⇒ 回滚不得释放 */
const ulint BTR_EXTERN_BEING_MODIFIED_FLAG = 32UL;   /* bit5：正在被修改 */
```

完整 20 字节：

| 字节 | 含义 |
|---|---|
| 0–3 | `space_id` |
| 4–7 | `page_no`（LOB **first page** 页号） |
| 8–11 | 旧式 = BLOB 头页内偏移；**新格式 = `lob_version`** |
| 12 | 标志字节：`owner(128)` / `inherited(64)` / `being_modified(32)` |
| 13–15 | 保留 |
| **16–19** | **真正的 32 位长度** |

代码侧的印证：

```cpp
  /** Read the length from the blob reference. */
  ulint length() const {
    return (mach_read_from_4(m_ref + BTR_EXTERN_LEN + 4));    /* ★ +4，即字节 16 */
  }
  void set_length(const ulint len, mtr_t *mtr) {
    ut_ad(len <= MAX_SIZE);
    mlog_write_ulint(m_ref + BTR_EXTERN_LEN + 4, len, MLOG_4BYTES, mtr);
  }
  bool is_owner() const {
    ulint byte_val = mach_read_from_1(m_ref + BTR_EXTERN_LEN);
    return (!(byte_val & BTR_EXTERN_OWNER_FLAG));
  }
```

**ref 固定位于该列"本地存储部分"的末尾 20 字节**：

```cpp
ulint btr_rec_get_field_ref_offs(const dict_index_t *index, const ulint *offsets,
                                 ulint n) {
  ut_a(rec_offs_nth_extern(index, offsets, n));       /* 必须是外置列 */
  field_ref_offs = rec_get_nth_field_offs(index, offsets, n, &local_len);
  ut_a(local_len >= BTR_EXTERN_FIELD_REF_SIZE);
  return (field_ref_offs + local_len - BTR_EXTERN_FIELD_REF_SIZE);   /* ★ 尾部 20 字节 */
}
```

外置时把列体"截断 + 尾部清零"变成 ref 占位（`data0data.cc`）：

```cpp
    local_prefix_len = local_len - BTR_EXTERN_FIELD_REF_SIZE;
    big_rec_field_t big_rec(longest_i,
                            dfield_get_len(dfield) - local_prefix_len,
                            (char *)dfield_get_data(dfield) + local_prefix_len);

    data = static_cast<byte *>(mem_heap_alloc(heap, local_len));
    memcpy(data, dfield_get_data(dfield), local_len);
    /* Clear the extern field reference (BLOB pointer). */
    memset(data + local_prefix_len, 0, BTR_EXTERN_FIELD_REF_SIZE);
    ...
    dfield_set_data(dfield, data, local_len);
    dfield_set_ext(dfield);
```

真正填值在插入路径（`lob0ins.cc`）：

```cpp
  blobref.set_length(field.len - m_remaining, mtr);                    /* 字节 16..19 */
  blobref.update(m_ctx->space(), m_cur_blob_page_no, FIL_PAGE_DATA, mtr); /* 0..3 / 4..7 / 8..11 */
```

> ⚠️ 对比 **ZBLOB**：`zlob0ins.cc:68` 写的是 `blobref.update(space, page_no, FIL_PAGE_NEXT, nullptr)`——**ref.offset 的语义不同**（见 1.1b）。

### 1.1b ZBLOB：LOB 页的 zlib 压缩形态（第四类存储）

> 全景地图见 [`../feat/compression.md`](../../feat/compression.md)。以上三类是**未压缩**形态；另有 zlib 压缩形态 `FIL_PAGE_TYPE_ZBLOB(11)`/`ZBLOB2(12)`/`FIL_PAGE_SDI_ZBLOB(19)`（`fil0fil.h:1248-1277`）——单条 LOB 压成一段**跨页连续的 zlib 流**。

**触发阈值 `Z_CHUNK_SIZE = 128K`**（`lob0lob.h:86-91`）：`ref_t::use_single_z_stream(lob_len)` = `length() <= 128K`。调用点 `btr_store_big_rec_extern_fields`（`lob0lob.cc:514-525`）：≤128K 走 `zInserter` 单流；更大走 `lob::z_insert` 分块格式（每 128K 一个独立流 + LOB 索引，`ZLOB_FIRST` 首帧）。该单流分支只在 `page_zip != nullptr`（COMPRESSED 行格式）或 SDI 索引时进入。

**写入/读取的完整实现**（`zInserter` 逐页 `deflate(Z_FINISH)`、`zReader` 跨页持续 inflate 的完整贴码）→ [`../../feat/compression.md`](../../feat/compression.md) LOB 页压缩节。LOB 视角只保留三点：

1. **入口分派**：`zlob0read.cc:85-92` 按首帧类型分派——`ZBLOB`/`SDI_ZBLOB` → `zReader`（单流），`ZLOB_FIRST` → 分块格式；
2. **页布局对比**：ZBLOB 页与普通 BLOB 页差异只在 `FIL_PAGE_TYPE`（11/12/19 vs 10/18）与"payload 是压缩字节流"（无页内目录/分片元数据，长度、首页码都在行内 ref 里）；
3. **读的约束**：单流必须**从头顺序解压**（`z_stream` 是 `zReader` 成员跨页持续，`Z_STREAM_END` 出现在非末页即 `ut_error`）；单流 LOB **不支持 partial update**（`lob0lob.cc:1212-1220`）。

**页布局对比**：ZBLOB 页从 `FIL_PAGE_DATA(38)` 铺满压缩字节流到页尾（剩余清零保证 redo 可复现）、**无页内目录/分片元数据**（长度、首页码都在行内 ref 里）；与普通 BLOB 页的差异只在 `FIL_PAGE_TYPE` 与"payload 是压缩流"。

**限制**：单流 LOB **不支持 partial update**（`lob0lob.cc:1212-1220`，`use_single_z_stream()` 直接禁用 `lob::z_update`）；删除/purge 按页类型分派（`lob0purge.cc:482-489` 含 ZBLOB 族）。

#### `use_single_z_stream()` 与进入条件

`storage/innobase/include/lob0lob.h:83-91`（`Z_CHUNK_SIZE` 的定义与语义）：

```c
const ulint MAX_SIZE = UINT32_MAX;

/** The compressed LOB is stored as a collection of zlib streams.  The
uncompressed LOB is divided into chunks of size Z_CHUNK_SIZE and each of
these chunks are compressed individually and stored as compressed LOB.
data. */
constexpr uint32_t KB128 = 128 * 1024;
constexpr uint32_t Z_CHUNK_SIZE = KB128;
```

两个重载（`storage/innobase/include/lob0lob.h:216-222`）：

```c
  /** For compressed LOB, if the length is less than or equal to Z_CHUNK_SIZE
  then use the older single z stream format to store the LOB.  */
  bool use_single_z_stream() const { return (length() <= Z_CHUNK_SIZE); }

  /** For compressed LOB, if the length is less than or equal to Z_CHUNK_SIZE
  then use the older single z stream format to store the LOB.  */
  static bool use_single_z_stream(ulint len) { return (len <= Z_CHUNK_SIZE); }
```

入口分派（`storage/innobase/lob/lob0lob.cc:488-544`）——**只有 `page_zip != nullptr`（COMPRESSED 行格式）或 SDI 索引才进 ZBLOB 路径**：

```cpp
    if (page_zip != nullptr) {
      bool do_insert = true;

      if (op == lob::OPCODE_UPDATE && upd != nullptr &&
          blobref.is_big(rec_block->page.size) && can_do_partial_update) {
        if (upd->is_partially_updated(field_no)) {
          /* Do partial update. */
          error = lob::z_update(ctx, trx, index, upd, field_no, blobref);
          switch (error) {
            case DB_SUCCESS:
              do_insert = false;
              break;
            case DB_FAIL:
              break;
            default:
              ut_error;
          }
        } else {
          /* This is to inform the purge thread that
          the older version LOB in this update operation
          can be freed. */
          blobref.mark_not_partially_updatable(trx, btr_mtr, index,
                                               dict_table_page_size(table));
        }
      }

      if (do_insert) {
        const ulint lob_len = big_rec_vec->fields[i].len;
        if (ref_t::use_single_z_stream(lob_len)) {
          zInserter zblob_writer(&ctx);
          error = zblob_writer.prepare();
          if (error == DB_SUCCESS) {
            zblob_writer.write_one_blob(i);
            error = zblob_writer.finish();
          }
        } else {
          error = lob::z_insert(&ctx, trx, blobref, &big_rec_vec->fields[i], i);
        }
```

以及两个 goto 标签（`lob0lob.cc:602-633`）：

```cpp
  {
  insert_single_zstream:
    /* Insert the LOB as a single zlib stream spanning multiple
    LOB pages.  This is the old way of storing LOBs. */
    zInserter zblob_writer(&ctx);
    error = zblob_writer.prepare();
    if (error == DB_SUCCESS) {
      zblob_writer.write();
      error = zblob_writer.finish();
    }
    return (error);
  }
  {
  insert_noindex:
    /* Insert the uncompressed LOB without LOB index. */
    Inserter blob_writer(&ctx);
    error = blob_writer.write();
    return (error);
  }
```

/* 【注】★ `insert_noindex` 那条分支很重要：**小于阈值的 LOB 不建 LOB 索引**
   （`lob::insert` 里 `if (!ref_t::is_big(page_size, len))` → `write_one_small_blob()`）。
   所以"三类页"不是所有 LOB 都有——小 LOB 只有数据页链，没有 index 页。 */

#### 页类型常量真值

`storage/innobase/include/fil0fil.h:1246-1300`（逐字，按数值升序）：

```c
constexpr page_type_t FIL_PAGE_TYPE_XDES = 9;

/** Uncompressed BLOB page */
constexpr page_type_t FIL_PAGE_TYPE_BLOB = 10;

/** First compressed BLOB page */
constexpr page_type_t FIL_PAGE_TYPE_ZBLOB = 11;

/** Subsequent compressed BLOB page */
constexpr page_type_t FIL_PAGE_TYPE_ZBLOB2 = 12;
...（省略 13~21：UNKNOWN / COMPRESSED / ENCRYPTED / COMPRESSED_AND_ENCRYPTED /
    ENCRYPTED_RTREE / SDI_BLOB / SDI_ZBLOB / LEGACY_DBLWR / RSEG_ARRAY）...

/** Index pages of uncompressed LOB */
constexpr page_type_t FIL_PAGE_TYPE_LOB_INDEX = 22;

/** Data pages of uncompressed LOB */
constexpr page_type_t FIL_PAGE_TYPE_LOB_DATA = 23;

/** The first page of an uncompressed LOB */
constexpr page_type_t FIL_PAGE_TYPE_LOB_FIRST = 24;

/** The first page of a compressed LOB */
constexpr page_type_t FIL_PAGE_TYPE_ZLOB_FIRST = 25;

/** Data pages of compressed LOB */
constexpr page_type_t FIL_PAGE_TYPE_ZLOB_DATA = 26;

/** Index pages of compressed LOB. This page contains an array of
...（ZLOB_INDEX=27 / ZLOB_FRAG / ZLOB_FRAG_ENTRY 紧随其后）...
```

| 值 | 常量 | 语义 |
|---|---|---|
| 10 | `FIL_PAGE_TYPE_BLOB` | 未压缩 BLOB（老格式） |
| 11 / 12 | `FIL_PAGE_TYPE_ZBLOB` / `ZBLOB2` | zlib 压缩 BLOB 的首页 / 后续页 |
| 18 / 19 | `FIL_PAGE_SDI_BLOB` / `FIL_PAGE_SDI_ZBLOB` | SDI 用的未压缩 / 压缩 BLOB |
| 22 / 23 / 24 | `FIL_PAGE_TYPE_LOB_INDEX` / `LOB_DATA` / `LOB_FIRST` | **未压缩 LOB** 的索引 / 数据 / 首页 |
| 25 / 26 / 27 | `FIL_PAGE_TYPE_ZLOB_FIRST` / `ZLOB_DATA` / `ZLOB_INDEX` | **压缩 LOB** 的首页 / 数据 / 索引 |

/* 【注】★ 两个容易记错的点：
   ① **SDI 与 LOB 用的是不同的数值**（SDI 是 18/19，LOB 是 22~27），并不冲突；
      区分 SDI 与 LOB 靠的是**索引是否为 SDI 索引**（`dict_index_is_sdi(index)`），不是页类型值。
   ② 命名不规则：未压缩是 `LOB_*`（22/23/24），压缩是 `ZLOB_*`（25/26/27），
      且**顺序不一致**——未压缩是 INDEX/DATA/FIRST，压缩是 FIRST/DATA/INDEX。 */

### 1.2 first page 头部

```cpp
// include/lob0first.h:43-79
struct first_page_t : public basic_page_t {
  static const ulint OFFSET_VERSION        = FIL_PAGE_DATA;              // 1B 格式版本
  static const ulint OFFSET_FLAGS          = FIL_PAGE_DATA + 1;          // 1B bit0 = 不可部分更新
  static const uint32_t OFFSET_LOB_VERSION = OFFSET_FLAGS + 1;           // 4B ★LOB 版本号
  static const ulint OFFSET_LAST_TRX_ID    = OFFSET_LOB_VERSION + 4;     // 6B 最后修改者 trx
  static const ulint OFFSET_LAST_UNDO_NO   = OFFSET_LAST_TRX_ID + 6;     // 4B 最后修改者 undo_no
  static const ulint OFFSET_DATA_LEN       = OFFSET_LAST_UNDO_NO + 4;    // 4B 本页数据长度
  static const ulint OFFSET_TRX_ID         = OFFSET_DATA_LEN + 4;        // 6B 创建者 trx
  static const ulint OFFSET_INDEX_LIST     = OFFSET_TRX_ID + 6;          // index entry 链表 base node
  static const ulint OFFSET_INDEX_FREE_NODES = ...;                      // 空闲 entry 链表
  static const ulint LOB_PAGE_DATA         = OFFSET_INDEX_FREE_NODES + FLST_BASE_NODE_SIZE;
```

first page 固定只放 **10 个** index entry（`node_count()`，`lob0first.h:431`），数据区在其后。

### 1.3 index_entry_t —— 逻辑偏移 → (页号, 页内偏移)

```cpp
// include/lob0index.h:81-107
struct index_entry_t {
  static const ulint OFFSET_PREV       = 0;                       // 6B
  static const ulint OFFSET_NEXT       = OFFSET_PREV + FIL_ADDR_SIZE;
  static const ulint OFFSET_VERSIONS   = OFFSET_NEXT + FIL_ADDR_SIZE;  // ★16B 旧版本链 base node
  static const ulint OFFSET_TRXID      = ...;                     // 6B 创建者
  static const ulint OFFSET_TRXID_MODIFIER = ...;                 // 6B 修改者
  static const ulint OFFSET_TRX_UNDO_NO = ...;                    // 4B
  static const ulint OFFSET_TRX_UNDO_NO_MODIFIER = ...;           // 4B
  static const ulint OFFSET_PAGE_NO    = ...;                     // ★4B 数据页号
  static const ulint OFFSET_DATA_LEN   = OFFSET_PAGE_NO + 4;      // ★2B 本 entry 覆盖字节数
  static const ulint OFFSET_LOB_VERSION = OFFSET_DATA_LEN + 4;    // ★4B LOB 版本
  static const ulint SIZE = OFFSET_LOB_VERSION + 4;               // = 60 字节
```

**映射算法**：entry 在 index list 中按 LOB 逻辑顺序排列，每个 entry 记自己覆盖的 `data_len`。查 offset 就是顺序累加跳过（`lob0update.cc:236-252` `find_offset`）：

```
第 k 个 entry 负责逻辑区间 [Σlen(0..k-1), Σlen(0..k))，页内偏移 = offset − Σlen(0..k-1)
```

即 **O(n) 顺序查找**（n = entry 数），不是 O(1)。

### 1.4 ref_t —— 行内 20 字节指针

```cpp
// include/lob0lob.h:102-115
const ulint BTR_EXTERN_SPACE_ID = 0;   // 4B
const ulint BTR_EXTERN_PAGE_NO  = 4;   // 4B
const ulint BTR_EXTERN_OFFSET   = 8;   // 4B
const ulint BTR_EXTERN_VERSION  = BTR_EXTERN_OFFSET;   // ★ 复用同一个 4 字节存 lob_version！
const ulint BTR_EXTERN_LEN      = 12;  // 8B（高 2 位 flag，低 4B+4B 长度）
```

`ref_t::SIZE = 20`（`BTR_EXTERN_FIELD_REF_SIZE`，`btr0types.h:66`）。

标志位：`BTR_EXTERN_OWNER_FLAG=128`（不置位才允许 purge 释放）、`INHERITED_FLAG=64`（rollback 时不得释放）、`BEING_MODIFIED_FLAG=32`（READ UNCOMMITTED 保护），见 `lob0lob.h:123/130/136`。

> **关键技巧**：`BTR_EXTERN_OFFSET` 与 `BTR_EXTERN_VERSION` 是同一个字段。行记录里存的是"我这个行版本对应的 LOB 版本号"，读的时候拿它去 index entry 的 versions 链里挑可见版本。

---

### 二、版本机制：lob_version 与 COW

**★ 那个"100 字节"阈值的唯一定义处**（`lob0lob.h:200-210`）：

```cpp
struct ref_t {
 private:
  /** If the LOB size is equal to or above this limit (in physical page
      size terms), then the LOB is big enough to be partially updated.  Only
      in this case LOB index needs to be built. */
  static const ulint LOB_BIG_THRESHOLD_SIZE = 2;   /* ★ 另一个阈值：≥2 个物理页才建 LOB index */

 public:
  /** If the total number of bytes modified in an LOB, in an update
      operation, is less than or equal to this threshold LOB_SMALL_CHANGE_THRESHOLD,
      then it is considered as a small change.  For small changes to LOB,
      the changes are undo logged like any other update operation. */
  static const ulint LOB_SMALL_CHANGE_THRESHOLD = 100;
};
```

> ⚠️ 源码里**没有** "WL#11328" 字样（grep `11328` 于 `storage/innobase` 命中 0）；该模块的自我描述是 `lob0undo.h` 的文件注释 *"Undo logging small changes to BLOBs."*。写文档时别把 WL 号当源码依据。

**判定的那一刻**（`lob0update.cc:88-163`）——小改动与大改动是两条完全不同的路：

```cpp
dberr_t update(InsertContext &ctx, trx_t *trx, dict_index_t *index,
               const upd_t *upd, ulint field_no, ref_t blobref) {
  mtr_t *mtr = ctx.get_mtr();                    /* ★ 复用调用方的 btr_mtr（写是原子的） */
  const Binary_diff_vector *bdiff_vector = upd->get_binary_diff_by_field_no(field_no);
  const ulint bytes_changed = upd_t::get_total_modified_bytes(*bdiff_vector);

  /* Whether the update to the LOB can be considered as a small change. */
  const bool small_change = (bytes_changed <= ref_t::LOB_SMALL_CHANGE_THRESHOLD);

  first_page_t first_page(mtr, index);
  first_page.load_x(first_page_id, page_size);
  first_page.set_last_trx_id(trx->id);
  first_page.set_last_undo_no(undo_no);
  uint32_t lob_version = 0;

  if (small_change) {
    lob_version = first_page.get_lob_version();    /* ★ 版本号不变 —— 不产生新版本 */
  } else {
    lob_version = first_page.incr_lob_version();   /* ★ 版本号 +1 */
  }

  for (Binary_diff_vector::const_iterator iter = bdiff_vector->begin();
       iter != bdiff_vector->end(); ++iter, ++count) {
    if (small_change) {
      err = replace_inline(ctx, trx, index, blobref, first_page,
                           bdiff->offset(), bdiff->length(),
                           (byte *)bdiff->new_data(uf->mysql_field));
      /* ★ 原地覆盖写页内字节：不新分配页、不动 index entry */
    } else {
      err = replace(ctx, trx, index, blobref, first_page, bdiff->offset(),
                    bdiff->length(), (byte *)bdiff->new_data(uf->mysql_field),
                    count);
      /* ★ COW：新分配数据页 + 新 index entry + 版本链 */
    }
  }

  blobref.set_offset(lob_version, mtr);            /* ★ 把版本写回记录里 ref 的字节 8..11 */
  return err;
}
```

**小改动：原地覆盖（`replace_inline`），只改字节、不换页**：

```cpp
void first_page_t::replace_inline(ulint offset, const byte *&ptr, ulint &want,
                                  mtr_t *mtr) {
  byte *old_ptr = data_begin();
  old_ptr += offset;
  ulint data_avail = get_data_len() - offset;
  ulint data_to_copy = (want > data_avail) ? data_avail : want;
  mlog_write_string(old_ptr, ptr, data_to_copy, mtr);
  ptr += data_to_copy;
  want -= data_to_copy;
}
```

**大改动：COW 三步走**（`lob0update.cc:307-380`）：

```cpp
      /* ① 分配新的 data page，把旧页内容 + 新数据拼进去（整页复制 + 中间替换） */
      new_block = first_page.replace(trx, page_offset, ptr, want, mtr);
      ...
      /* ② 从 free_list 摘一个 index entry（必要时新分配 node page） */
      flst_node_t *new_node = first_page.alloc_index_entry(false);
      index_entry_t new_entry(new_node, mtr, index);
      new_entry.set_versions_null();
      new_entry.set_trx_id(trx->id);
      new_entry.set_trx_id_modifier(trx->id);
      new_entry.set_page_no(new_page.get_page_no());      /* 指向新 data page */
      new_entry.set_data_len(new_page.get_data_len());
      new_entry.set_lob_version(lob_version);             /* 新版本号 */

      /* ③ 新 entry 插进 index list，旧 entry 摘下并"降格"为旧版本 */
      cur_entry.insert_after(base_node, new_entry);
      cur_entry.remove(base_node);
      new_entry.set_old_version(cur_entry);               /* ★ 旧 entry 挂进 versions 链 */
```

> ★ 注意细节：即使是"first page 的 replace"，新分配的也是 **`data_page_t`**（`FIL_PAGE_TYPE_LOB_DATA`）——**first page 本身永不被换掉**，被取代的只是它的 index entry。

`replace()` 的"整页复制 + 中间替换"三步：

```cpp
  /** Copy contents from old page to new page. */
  mlog_write_string(new_ptr, old_ptr, offset, mtr);          /* ① [0, offset) 旧前缀 */
  new_ptr += offset;
  old_ptr += offset;

  /** Copy the new data to new page. */
  ulint data_avail = get_data_len() - offset;
  ulint data_to_copy = (want > data_avail) ? data_avail : want;
  mlog_write_string(new_ptr, ptr, data_to_copy, mtr);        /* ② 新数据 */
  ...
  /** Copy contents from old page to new page. */
  if (want < data_avail) {
    ulint remain = data_avail - want;
    mlog_write_string(new_ptr, old_ptr, remain, mtr);        /* ③ 剩余旧后缀 */
  }
```

**小改动走 undo：把"被覆盖的那段旧字节"原样写进 undo**（`trx0rec.cc`）：

```cpp
  const bool small_change = (bytes_changed <= lob::ref_t::LOB_SMALL_CHANGE_THRESHOLD);

  if (!small_change) {
    /* This is not a small change.  So write the size of the vector as
       0 and bailout. */
    /* ★ 大改动不记 diff —— 靠版本链 + purge 回收 */
    undo_ptr += mach_write_compressed(undo_ptr, 0);
    return undo_ptr;
  }
  ...
  /* Only for small changes to the BLOB, we do regular undo logging. */
  ...
    /* Write the offset. */
    undo_ptr += mach_write_compressed(undo_ptr, bdiff.offset());
    /* Write the length. */
    undo_ptr += mach_write_compressed(undo_ptr, bdiff.length());
    ...
    /* Write the old data. */
    ut_memcpy(undo_ptr, bdiff.old_data(fld->mysql_field), bdiff.length());
    undo_ptr += bdiff.length();
```

> ★ 一次 ≤100 字节的改动**最多跨 2 个 index entry**（即最多跨 2 个数据页）——源码断言 `ut_ad(n_entry == 1 || n_entry == 2)`。这正是阈值取 100 的原因之一。

undo 里记的东西在 `row0upd.h`：

```cpp
/** The modification done to the LOB. */
struct Lob_diff {
  /** The offset within LOB where partial update happened. */
  ulint m_offset = 0;
  /** The length of the modification. */
  ulint m_length = 0;
  /** Changes to the LOB data. */
  const byte *m_old_data = nullptr;
  /** Changes to the LOB index. */
  Lob_index_diff_vec *m_idx_diffs;
  ...
};
```

> ⚠️ **没有 `LOB_DIFF` 这个常量名**（grep `LOB_DIFF|MLOG_LOB` 命中 0）——只有 `Lob_diff` / `Lob_diff_vector` / `upd_field_t::lob_diffs`。

### 2.1 只有"大改动"才递增

```cpp
// lob/lob0update.cc:129-137
  if (small_change) {
    lob_version = first_page.get_lob_version();   // 小改动：版本号不变
  } else {
    lob_version = first_page.incr_lob_version();  // 大改动：+1
  }
```

```cpp
// lob/lob0first.cc:391-399
uint32_t first_page_t::incr_lob_version() {
  const uint32_t cur = get_lob_version();
  const uint32_t val = cur + 1;
  mlog_write_ulint(frame() + OFFSET_LOB_VERSION, val, MLOG_4BYTES, m_mtr);
  return (val);
}
```

递增后写回行内 ref：`blobref.set_offset(lob_version, mtr)`（`lob0update.cc:160`）—— 就是写 `BTR_EXTERN_OFFSET/VERSION` 那 4 字节。

初始化为 1（`lob0first.h:303`；`ref.update(space_id, first_page_no, 1, mtr)` `lob0impl.cc:1056`）。

### 2.2 COW：旧页为什么不释放

```cpp
// lob/lob0first.cc:60-121 (节选)
buf_block_t *first_page_t::replace(trx_t *trx, ulint offset, const byte *&ptr,
                                   ulint &want, mtr_t *mtr) {
  data_page_t new_page(mtr, m_index);
  new_block = new_page.alloc(mtr, false);            // ★ 新分配数据页
  new_page.set_trx_id(trx->id);
  new_page.set_data_len(get_data_len());
  mlog_write_string(new_ptr, old_ptr, offset, mtr);  // 拷 [0, offset)
  mlog_write_string(new_ptr, ptr, data_to_copy, mtr);// 写入新数据
  if (want < data_avail)
    mlog_write_string(new_ptr, old_ptr, remain, mtr);// 拷剩余尾巴
  return new_block;                                   // 旧页原封不动
}
```

旧页必须保留：旧的行版本仍持有 ref（version = 旧值），它们的读请求会按 §4 走到旧 entry → 旧数据页。

### 2.3 旧 entry 如何串进 versions 链

```cpp
// lob/lob0update.cc:355-381 (节选)
    index_entry_t new_entry(new_node, mtr, index);
    new_entry.set_versions_null();
    new_entry.set_page_no(new_page.get_page_no());
    new_entry.set_lob_version(lob_version);            // ★ 新版本号
    cur_entry.set_trx_id_modifier(trx->id);            // ★ 旧 entry 打"修改者"标记
    cur_entry.set_trx_undo_no_modifier(undo_no);
    cur_entry.insert_after(base_node, new_entry);
    cur_entry.remove(base_node);                       // 旧 entry 从 index list 摘掉
    new_entry.set_old_version(cur_entry);              // ★ 旧 entry 挂进新 entry 的 versions 链
```

```cpp
// include/lob0index.h:186-193
  void set_old_version(index_entry_t &entry) {
    entry.move_version_base_node(*this);       // 旧 entry 原来的 versions 链整体移交
    flst_add_first(version_list, node, m_mtr); // 旧 entry 头插进 versions 链
  }
```

结果：`index_list` 里全是最新 entry；每个 entry 带一条 `versions` 链，链上是它自己的历史（版本递减）。多次 COW 形成 `v3 → v2 → v1` 的版本栈。

---

### 三、写入路径

★ **顺序很重要：undo 写在改 LOB 页之前**。完整链路：

```
ha_innobase::update_row
 → calc_row_difference (ha_innodb.cc:9310；调用点 :9813)     只做"逐列比较 → 生成 upd_field_t"
 → row_upd (row0umod.cc:160)
 → btr_cur_pessimistic_update (row0upd.cc:2943)
     └─ trx_undo_report_row_operation → trx_undo_page_report_modify (trx0rec.cc:1449)
          └─ trx_undo_report_blob_update()  ★ 前像（old_data）在这里落到 undo
 → btr_store_big_rec_extern_fields(..., OPCODE_UPDATE) (lob0lob.cc:410，调用于 row0upd.cc:1117)
     → lob::update (lob0update.cc:96)     成功则 do_insert=false
     → 否则 lob::insert (lob0lob.cc:577)   全量重写
```

/* 【注】★ 上面这一句"先 undo、后改页"是硬顺序：`btr_cur_pessimistic_update()` 返回**之后**
   才由 `row0upd.cc:1117` 调 `btr_store_big_rec_extern_fields()`。
   小改动回滚要拿 undo 里的 `m_old_data` 反向覆盖，所以前像必须先落盘。 */

#### ★ 分派总图：一次"写外置列"有四种落地形态

`btr_store_big_rec_extern_fields()` 是**所有**外置列写入的唯一入口——INSERT、UPDATE、SDI 建表都走它。它先按"页是否压缩"分两棵子树，再按"能否部分更新"决定落到哪条路径：

```cpp
dberr_t btr_store_big_rec_extern_fields(trx_t *trx, btr_pcur_t *pcur,
                                        const upd_t *upd, ulint *offsets,
                                        const big_rec_t *big_rec_vec,
                                        mtr_t *btr_mtr, opcode op) {
  ...
  BtrContext btr_ctx(btr_mtr, pcur, index, rec, offsets, rec_block, op);
  InsertContext ctx(btr_ctx, big_rec_vec);

  /* ★ 先挂 being_modified：并发读者据此判定"这个 LOB 正在被改"，
     崩溃恢复也靠它区分"半成品 LOB"和"完整 LOB" */
  Being_modified bm(btr_ctx, big_rec_vec, pcur, offsets, op, btr_mtr);

  /* The pcur could be re-positioned.  Commit and restart btr_mtr. */
  ctx.check_redolog();

  page_zip = buf_block_get_page_zip(rec_block);

  if (page_zip != nullptr) {
    if (dict_index_is_sdi(index)) {
      goto insert_single_zstream;   // ★ SDI（压缩表）：退回"老式单 zlib stream"
    }
  } else {
    /* Uncompressed LOB */
    if (dict_index_is_sdi(index)) {
      goto insert_noindex;          // ★ SDI（未压缩）：退回"无 LOB index 的页链"
    }
  }

  for (uint i = 0; i < big_rec_vec->n_fields; i++) {
    ...
    bool can_do_partial_update = false;

    if (op == lob::OPCODE_UPDATE && upd != nullptr &&
        big_rec_vec->fields[i].ext_in_old) {
      can_do_partial_update = blobref.is_lob_partially_updatable(index);
    }

    if (page_zip != nullptr) {                    // ── 压缩表（ROW_FORMAT=COMPRESSED）
      bool do_insert = true;

      if (op == lob::OPCODE_UPDATE && upd != nullptr &&
          blobref.is_big(rec_block->page.size) && can_do_partial_update) {
        if (upd->is_partially_updated(field_no)) {
          error = lob::z_update(ctx, trx, index, upd, field_no, blobref);
          switch (error) {
            case DB_SUCCESS:
              do_insert = false;              // ★ 成功则完全跳过"重写整个 LOB"
              break;
            case DB_FAIL:
              break;                          // ★ 失败则退化为下面的全量写
            default:
              ut_error;
          }
        } else {
          /* This is to inform the purge thread that
          the older version LOB in this update operation
          can be freed. */
          blobref.mark_not_partially_updatable(trx, btr_mtr, index,
                                               dict_table_page_size(table));
        }
      }

      if (do_insert) {
        const ulint lob_len = big_rec_vec->fields[i].len;
        if (ref_t::use_single_z_stream(lob_len)) {   // ★ ≤ Z_CHUNK_SIZE(128KB)
          zInserter zblob_writer(&ctx);              // 整个 LOB 压成一条 zlib 流，跨页
          error = zblob_writer.prepare();
          if (error == DB_SUCCESS) {
            zblob_writer.write_one_blob(i);
            error = zblob_writer.finish();
          }
        } else {
          error = lob::z_insert(&ctx, trx, blobref, &big_rec_vec->fields[i], i);
        }                                            // 每个 chunk 一条独立 zlib 流
        ...
      }

    } else {                                      // ── 未压缩表（DYNAMIC / COMPACT / REDUNDANT）
      bool do_insert = true;
      ...
      if (do_insert) {
        error = lob::insert(&ctx, trx, blobref, &big_rec_vec->fields[i], i);
        ...
      }
    }
    ...
  }
  return (error);

  {
  insert_single_zstream:
    /* Insert the LOB as a single zlib stream spanning multiple
    LOB pages.  This is the old way of storing LOBs. */
    zInserter zblob_writer(&ctx);
    error = zblob_writer.prepare();
    if (error == DB_SUCCESS) {
      zblob_writer.write();
      error = zblob_writer.finish();
    }
    return (error);
  }
  {
  insert_noindex:
    /* Insert the uncompressed LOB without LOB index. */
    Inserter blob_writer(&ctx);
    error = blob_writer.write();
    return (error);
  }
}
```

四种落地形态：

| 形态 | 触发条件 | 页类型 | LOB index | 版本链 |
|---|---|---|---|---|
| `lob::update()` | 未压缩 + 更新 + `is_lob_partially_updatable` + `is_partially_updated` | `LOB_FIRST` / `LOB_DATA` | 有 | 有 |
| `lob::insert()` | 未压缩 + 其余情况 | 同上 | 有 | 有（初始 v1） |
| `lob::z_update()` / `z_insert()` | 压缩 + 同上（前者仅小改动） | `ZLOB_FIRST` / `ZLOB_DATA` / `ZLOB_FRAG` | 有（`zlob0index`） | 有 |
| `zInserter` / `Inserter` | **SDI**，或压缩 LOB ≤128KB，或 `lob::insert` 的小对象分支 | `ZBLOB` / `BLOB`（旧式） | **无** | **无** |

> ★ **两处反直觉、必须点名**：
> ① `lob::insert()` 里有一段 `if (!ref_t::is_big(page_size, len)) { Inserter blob_writer(ctx); return blob_writer.write_one_small_blob(field_j); }`，看起来是"小 LOB 不建索引"的性能优化——但 `ref_t::is_big()` 是**硬编码 `return true`**（注释 `/* Disable a performance optimization */`），所以**这段是死代码**，任何 INSERT 都会建 LOB index。`LOB_BIG_THRESHOLD_SIZE = 2` 同理无人引用。
> ② **SDI 是唯一还在写旧格式的生产路径**：`dict_index_is_sdi()` 直接 `goto insert_noindex`，把 `information_schema` 那套元数据 BLOB 写成 8.0 之前的页链。所以「旧式 extern」不是纯兼容代码，它仍在被写。

#### ★ 所有权转移：`inherited` 位为什么存在

UPDATE 时若某个外置列**没被修改**，新记录里的 ref 是从旧记录原样拷来的——同一份 LOB 被两个行版本同时引用。若两个版本都算 owner，purge 删旧行时就会把新行还在用的 LOB 释放掉。解法是**显式转移所有权**：

```cpp
/** Marks non-updated off-page fields as disowned by this record.
The ownership must be transferred to the updated record which is
inserted elsewhere in the index tree. In purge only the owner of
externally stored field is allowed to free the field.
@param[in]      update          update vector. */
void BtrContext::disown_inherited_fields(const upd_t *update) {
  ...
  for (ulint i = 0; i < rec_offs_n_fields(m_offsets); i++) {
    if (rec_offs_nth_extern(m_index, m_offsets, i) &&
        !upd_get_field_by_field_no(update, i, false)) {   // ★ 该列不在 SET 列表里
      set_ownership_of_extern_field(i, false);            // 清 owner、置 inherited
    }
  }
}
```

四条规则串起来就是"谁能释放这份 LOB"：

| ref 状态 | 能否释放 | 依据 |
|---|---|---|
| `owner=1, inherited=0` | ✅ 只有这一种能 | `Deleter::can_free()` / `lob::purge()` 入口判据 |
| `owner=0, inherited=1` | ❌ | 真正的主人是新记录，旧行只是"借用" |
| rollback 且 `inherited=1` | ❌ | 回滚只是把所有权还回去，不是删对象 |
| `is_null()` | ❌ | LOB 尚未写完（只有回滚线程 / READ UNCOMMITTED 见得到） |

#### ★ 触发判据链：6 个条件 AND 串联

不是"更新了外置列就走 partial update"。`lob0lob.cc:481-486` + `:550-552` 拼起来是六个条件：

```cpp
    bool can_do_partial_update = false;

    if (op == lob::OPCODE_UPDATE && upd != nullptr &&
        big_rec_vec->fields[i].ext_in_old) {
      can_do_partial_update = blobref.is_lob_partially_updatable(index);
    }
```

```cpp
      if (op == lob::OPCODE_UPDATE && upd != nullptr &&
          blobref.is_big(rec_block->page.size) && can_do_partial_update) {
        if (upd->is_partially_updated(field_no)) {
          /* Do partial update. */
          error = lob::update(ctx, trx, index, upd, field_no, blobref);
```

| # | 判据 | 来源 | 含义 |
|---|---|---|---|
| 1 | `op == OPCODE_UPDATE` | `lob0lob.cc:483` | 只有 UPDATE（INSERT 无旧值可就地改） |
| 2 | `upd != nullptr` | 同上 | 有 update vector |
| 3 | `fields[i].ext_in_old` | `row0upd.h:505`，赋值 `row0upd.cc:1205` | **旧值本来就是外置列** |
| 4 | `blobref.is_lob_partially_updatable(index)` | `lob0lob.cc:1210` | 首页 flags bit0 未置位 |
| 5 | `blobref.is_big(page_size)` | `lob0lob.h:224` | **恒 true**（见下） |
| 6 | `upd->is_partially_updated(field_no)` | `row0upd.cc:3502` | server 真的为该列收了 diff，且 diff 不在 LOB 前缀区 |

任一不满足 ⇒ 走 `mark_not_partially_updatable()` + 整列 `lob::insert()`。

##### 判据 3：`ext_in_old` —— "旧值也是外置列"

```cpp
  /** If true, the field was stored externally in the old row. */
  bool ext_in_old;
```

赋值点（`storage/innobase/row/row0upd.cc:1202-1207`）：

```cpp
    if (uf) {
      upd_field_t *tmp = const_cast<upd_field_t *>(uf);
      dfield_t *dfield = dtuple_get_nth_field(entry, i);
      tmp->ext_in_old = dfield_is_ext(dfield);

      dfield_copy(&tmp->old_val, dfield);
```

并透传给 `big_rec_field_t`（`storage/innobase/data/data0data.cc:610-613`）：

```cpp
    } else {
      upd_field_t *uf = upd->get_field_by_field_no(longest_i, index);
      ut_ad(uf != nullptr);
      big_rec.ext_in_old = uf->ext_in_old;
    }
```

/* 【注】语义很直白：**旧值本来就在页外，才谈得上"就地改其中一段"**；
   如果旧值是行内的短值，新值必然要整段重写成外置。 */

##### 判据 4：`is_lob_partially_updatable()` —— 读首页的一个 bit

```cpp
bool ref_t::is_lob_partially_updatable(const dict_index_t *index) const {
  if (is_null_relaxed()) {
    return (false);
  }

  const page_size_t page_size = dict_table_page_size(index->table);

  if (page_size.is_compressed() && use_single_z_stream()) {
    return (false);
  }

  bool can_do_partial_update = false;
  ulint page_type = get_lob_page_info(index, page_size, can_do_partial_update);

  bool page_type_ok = (page_type == FIL_PAGE_TYPE_LOB_FIRST ||
                       page_type == FIL_PAGE_TYPE_ZLOB_FIRST);

  return (page_type_ok && can_do_partial_update);
}
```

真正的位判定（`storage/innobase/include/lob0first.h:111-122`）：

```cpp
  /** Obtain the flags value. This has 8 bits of which only the first
  bit is used.
  @return one byte flag */
  uint8_t get_flags() { return (mach_read_from_1(frame() + OFFSET_FLAGS)); }

  /** When the bit is set, the LOB is not partially updatable anymore.
  @return true, if partially updatable.
  @return false, if partially NOT updatable. */
  bool can_be_partially_updated() {
    uint8_t flags = get_flags();
    return (!(flags & 0x01));
  }
```

/* 【注】★ 注意 `page_size.is_compressed() && use_single_z_stream()` 这条排除：
   **单流 zblob（≤128K 的压缩 LOB）不支持 partial update**——与前面 1.1b 的限制对上了。 */

##### 判据 5 是**空判据**：`is_big()` 恒 true

```cpp
  /** Check if this LOB is big enough to do partial update.
  ...
  @return true if LOB is big enough, false otherwise. */
  static bool is_big(const page_size_t &page_size [[maybe_unused]],
                     const ulint lob_length [[maybe_unused]]) {
    /* Disable a performance optimization */
    return true;
  }

  /** Check if this LOB is big enough to do partial update.
  ...
  @return true if LOB is big enough, false otherwise. */
  bool is_big(const page_size_t &page_size [[maybe_unused]]) const {
    /* Disable a performance optimization */
    return true;
  }
```

阈值常量真名与值（`lob0lob.h:200-203`）：

```cpp
  /** If the LOB size is equal to or above this limit (in physical page
  size terms), then the LOB is big enough to be partially updated.  Only
  in this case LOB index needs to be built. */
  static const ulint LOB_BIG_THRESHOLD_SIZE = 2;
```

/* 【注】★ `LOB_BIG_THRESHOLD_SIZE = 2` 是**全仓唯一一处定义、且无任何使用点**——
   两个 `is_big()` 都直接 `return true`，注释写明 "Disable a performance optimization"。
   所以当前代码里"LOB 够大"这层判据**不生效**（叫 `BIG_LEN_THRESHOLD` / `LOB_BIG_THRESHOLD` 都错）。 */

##### 判据 6：`is_partially_updated()` —— server 真的给了 diff

```cpp
bool upd_t::is_partially_updated(ulint field_no) const {
  if (mysql_table == nullptr || !mysql_table->has_binary_diff_columns()) {
    return (false);
  }

  upd_field_t *uf = get_field_by_field_no(field_no, table->first_index());

  if (uf == nullptr || uf->mysql_field == nullptr) {
    return (false);
  }

  ut_ad(mysql_table == uf->mysql_field->table);

  if (!mysql_table->is_binary_diff_enabled(uf->mysql_field)) {
    return (false);
  }

  if (dict_table_has_atomic_blobs(table)) {
    return (true);
  }
  ...
  /* In compact and redundant row format, partially updating the LOB prefix
  is not yet supported. */

  const Binary_diff_vector *bdiff_vector =
      get_binary_diff_by_field_no(field_no);

  for (Binary_diff_vector::const_iterator iter = bdiff_vector->begin();
       iter != bdiff_vector->end(); ++iter) {
    const Binary_diff *bdiff = iter;

    if (bdiff->offset() < DICT_ANTELOPE_MAX_INDEX_COL_LEN) {
      return (false);
    }
  }

  return (true);
}
```

/* 【注】★ 最后那个循环很关键：**REDUNDANT / COMPACT 行格式下，LOB 前缀（前 768 字节）
   是存在行内的**，如果 diff 落在前缀区就不做 partial update（注释明说"not yet supported"）。
   DYNAMIC/COMPRESSED（`atomic_blobs`）则直接放行。 */

#### 执行期间的保护标记：`being_modified`（不是判据，是并发保护）

它不是"能否 partial update"的判据，而是**改写过程进行中**打在行内 ref 上的一个 bit。
位定义（`lob0lob.h:132-136`）：

```cpp
/** If the 3rd most significant bit of BTR_EXTERN_LEN is 1, then it
means that the externally stored field is currently being modified.
This is mainly used by the READ UNCOMMITTED transaction to avoid returning
inconsistent blob data. */
const ulint BTR_EXTERN_BEING_MODIFIED_FLAG = 32UL;
```

读写（`lob0lob.h:316-349`）——注意它落在 `m_ref + BTR_EXTERN_LEN`（偏移 12）那个字节上：

```cpp
  /** Set the being_modified flag in the field reference.
  @param[in,out]  ref       The LOB reference
  @param[in]      modifying true, if blob is being modified.
  @param[in]      mtr       Mini-transaction context.*/
  static void set_being_modified(byte *ref, bool modifying, mtr_t *mtr) {
    ulint byte_val = mach_read_from_1(ref + BTR_EXTERN_LEN);

    if (modifying) {
      byte_val |= BTR_EXTERN_BEING_MODIFIED_FLAG;
    } else {
      byte_val &= ~BTR_EXTERN_BEING_MODIFIED_FLAG;
    }

    mlog_write_ulint(ref + BTR_EXTERN_LEN, byte_val, MLOG_1BYTE, mtr);
  }
  ...
  bool static is_being_modified(const byte *field_ref) {
    const ulint byte_val = mach_read_from_1(field_ref + BTR_EXTERN_LEN);
    return (byte_val & BTR_EXTERN_BEING_MODIFIED_FLAG);
  }
```

置位时机与理由（`lob0lob.cc:310-331`）：

```cpp
      ut_ad(!blobref.is_being_modified());

      /* Before we release latches in a subsequent ctx.check_redolog() call,
      mark the blobs as being modified.  This is needed to ensure that READ
      UNCOMMITTED transactions don't read an inconsistent BLOB. */
      if (index->is_compressed()) {
        blobref.set_being_modified(true, nullptr);
        ...
      } else {
        blobref.set_being_modified(true, mtr);
      }
```

清除时机（写完后，`lob0lob.cc:591`）：

```cpp
              blobref.copy(field_ref);
              ref_t::set_being_modified(field_ref, false, nullptr);
```

同一字节上的另两个标志位（`lob0lob.h:124-131`）：

```cpp
/** The most significant bit of BTR_EXTERN_LEN ... is set to 1 if this
field does not 'own' the externally stored field; only the owner field
is allowed to free the field in purge! */
const ulint BTR_EXTERN_OWNER_FLAG = 128UL;

/** If the second most significant bit of BTR_EXTERN_LEN ... is 1 then
it means that the externally stored field was inherited from an
earlier version of the row.  In rollback we are not allowed to free an
inherited external field. */
const ulint BTR_EXTERN_INHERITED_FLAG = 64UL;
```

/* 【注】★ 一个字节（偏移 12）里塞了 3 个语义位：owner(128) / inherited(64) /
   being_modified(32)，低 5 位留给长度的高位。这是 BLOB ref 20 字节被压榨到极致的地方。 */

#### ★ 纠错：`calc_row_difference()` 不产出 `Binary_diff`

文档此前把 `calc_row_difference` 当成 diff 的产地——**不对**。`ha_innodb.cc` 全文件对
`Binary_diff` **0 命中**。`calc_row_difference()` 只做"新旧两行逐列比较 → 生成 `upd_field_t` 更新向量"：

```cpp
    if (o_len != n_len || (o_len != UNIV_SQL_NULL && o_len != 0 &&
                           0 != memcmp(o_ptr, n_ptr, o_len))) {
      /* The field has changed */
```

BLOB 取值（`ha_innodb.cc:9395-9403`）：

```cpp
      case DATA_BLOB:
      case DATA_POINT:
      case DATA_VAR_POINT:
      case DATA_GEOMETRY:
        o_ptr = row_mysql_read_blob_ref(&o_len, o_ptr, o_len);
        n_ptr = row_mysql_read_blob_ref(&n_len, n_ptr, n_len);

        break;
```

**`Binary_diff` 真正的产地在 server 层的 JSON 二进制编辑**（`sql-common/json_binary.cc`）：

```cpp
    const size_t length = buffer.length() - 1;
    assert(length == data_length);
    if (memcmp(value_dest, buffer.ptr() + 1, length) != 0) {
      memcpy(value_dest, buffer.ptr() + 1, length);
      if (field->table->add_binary_diff(field, value_offset, length))
        return true; /* purecov: inspected */
      *changed = true;
    }
```

归并/插入逻辑（`sql/table.cc:7626-7640`）——相邻或重叠的 diff 会被**合并**：

```cpp
  bool TABLE::add_binary_diff(const Field *field, size_t offset, size_t length) {
    assert(is_binary_diff_enabled(field));

    Binary_diff_vector *diffs =
        m_partial_update_info->m_binary_diff_vectors[field->field_index()];

    /*
      Find the first diff that does not end before the diff we want to insert.
      ...
      In the case of overlapping or adjacent diffs, we want to merge the diffs
      rather than insert a new one.
    */
```

/* 【注】★ 这条纠正很重要：**partial update 只对 JSON 列生效**。
   因为只有 `json_binary.cc` 的 `update_in_shadow()` / `remove_in_shadow()`
   会调 `TABLE::add_binary_diff()`。对普通 BLOB 列改一个字节，
   走的是整列重写（`lob::insert()`）。 */

#### `Binary_diff` 结构（在 `sql/table.h`，不是 InnoDB）

```cpp
class Binary_diff final {
  /// The offset of the start of the change.
  size_t m_offset;

  /// The size of the portion that is to be replaced.
  size_t m_length;

 public:
  Binary_diff(size_t offset, size_t length)
      : m_offset(offset), m_length(length) {}

  /// @return the offset of the changed data
  size_t offset() const { return m_offset; }

  /// @return the length of the changed data
  size_t length() const { return m_length; }
  ...
  const char *new_data(const Field *field) const;
  ...
  const char *old_data(const Field *field) const;
};

/**
  Vector of Binary_diff objects.

  The Binary_diff objects in the vector should be ordered on offset, and none
  of the diffs should be overlapping or adjacent.
*/
using Binary_diff_vector = Mem_root_array<Binary_diff>;
```

/* 【注】① 真名是 `Binary_diff_vector`（`Mem_root_array` 别名），
   **`bdiff_vector_t` 不存在**；② 它**不含** `m_old_data`——新旧数据都从 `Field` 现场取；
   ③ 带 `m_old_data` 的是 InnoDB 侧的 undo 结构 `Lob_diff`（`row0upd.h:446-454`）。 */

#### `lob::update()` 完整原文（`lob0update.cc:88-163`）

```cpp
/** Update a portion of the given LOB.
@param[in]      ctx             update operation context information.
@param[in]      trx             the transaction that is doing the modification.
@param[in]      index           the clustered index containing the LOB.
@param[in]      upd             update vector
@param[in]      field_no        the LOB field number
@param[in]      blobref         LOB reference stored in clust record.
@return DB_SUCCESS on success, error code on failure. */
dberr_t update(InsertContext &ctx, trx_t *trx, dict_index_t *index,
               const upd_t *upd, ulint field_no, ref_t blobref) {
  DBUG_TRACE;
  dberr_t err = DB_SUCCESS;
  mtr_t *mtr = ctx.get_mtr();
  const undo_no_t undo_no = (trx == nullptr ? 0 : trx->undo_no - 1);

  const Binary_diff_vector *bdiff_vector =
      upd->get_binary_diff_by_field_no(field_no);

  const ulint bytes_changed = upd_t::get_total_modified_bytes(*bdiff_vector);

  /* Whether the update to the LOB can be considered as a small change. */
  const bool small_change =
      (bytes_changed <= ref_t::LOB_SMALL_CHANGE_THRESHOLD);

  upd_field_t *uf = upd->get_field_by_field_no(field_no, index);
  ...
  first_page_t first_page(mtr, index);
  first_page.load_x(first_page_id, page_size);
  first_page.set_last_trx_id(trx->id);
  first_page.set_last_trx_undo_no(undo_no);
  uint32_t lob_version = 0;

  if (small_change) {
    lob_version = first_page.get_lob_version();
  } else {
    lob_version = first_page.incr_lob_version();
  }

  int count = 0;
  for (Binary_diff_vector::const_iterator iter = bdiff_vector->begin();
       iter != bdiff_vector->end(); ++iter, ++count) {
    const Binary_diff *bdiff = iter;

    if (small_change) {
      err = replace_inline(ctx, trx, index, blobref, first_page,
                           bdiff->offset(), bdiff->length(),
                           (byte *)bdiff->new_data(uf->mysql_field));

    } else {
      err = replace(ctx, trx, index, blobref, first_page, bdiff->offset(),
                    bdiff->length(), (byte *)bdiff->new_data(uf->mysql_field),
                    count);
    }

    if (err != DB_SUCCESS) {
      break;
    }
  }

  blobref.set_offset(lob_version, mtr);

  return err;
}
```

阈值定义（`lob0lob.h:206-210`）：

```cpp
  /** If the total number of bytes modified in an LOB, in an update
  operation, is less than or equal to this threshold LOB_SMALL_CHANGE_THRESHOLD,
  then it is considered as a small change.  For small changes to LOB,
  the changes are undo logged like any other update operation. */
  static const ulint LOB_SMALL_CHANGE_THRESHOLD = 100;
```

版本号的读写（`lob0first.h:309-316` + `lob0first.cc:391-399`）：

```cpp
  /** Get the lob version number.
  @return the lob version. */
  uint32_t get_lob_version() {
    return (mach_read_from_4(frame() + OFFSET_LOB_VERSION));
  }

  /** Increment the lob version by 1. */
  uint32_t incr_lob_version();
```

```cpp
/** Increment the lob version number by 1. */
uint32_t first_page_t::incr_lob_version() {
  ut_ad(m_mtr != nullptr);

  const uint32_t cur = get_lob_version();
  const uint32_t val = cur + 1;
  mlog_write_ulint(frame() + OFFSET_LOB_VERSION, val, MLOG_4BYTES, m_mtr);
  return (val);
}
```

/* 【注】★ 只有大改动才 bump 版本号，小改动沿用旧版本号——这正是 purge 判断
   "同一个 LOB 版本上的改动"的锚点。 */

#### 小改动：`replace_inline()` —— 原地覆盖，不动 index 结构

★ `lob::Updater` 类**不存在**（`storage/innobase` 全目录 0 命中）。真身是自由函数
`static lob::replace_inline()`（`lob0update.cc:501-598`）与 `lob::replace()`（`:268-499`）。

```cpp
static dberr_t replace_inline(InsertContext &ctx, trx_t *trx,
                              dict_index_t *index, ref_t ref,
                              first_page_t &first_page, ulint offset, ulint len,
                              byte *buf) {
  ...
  ut_ad(offset >= DICT_ANTELOPE_MAX_INDEX_COL_LEN ||
        dict_table_has_atomic_blobs(index->table));

  if (!dict_table_has_atomic_blobs(index->table)) {
    /* For compact and redundant row format, remove the local
    prefix length from the offset. */

    ut_ad(offset >= DICT_ANTELOPE_MAX_INDEX_COL_LEN);
    offset -= DICT_ANTELOPE_MAX_INDEX_COL_LEN;
  }
  ...
  ulint want = len; /* want to be replaced. */

  /* This code is only meant for small changes to LOB. */
  ut_ad(want <= ref_t::LOB_SMALL_CHANGE_THRESHOLD);

  const byte *ptr = buf;

  index_entry_t cur_entry(mtr, index);

  ulint loop_count [[maybe_unused]] = 0;

  while (!fil_addr_is_null(node_loc) && want > 0) {
    ut_ad(loop_count <= 1);
    ...
      first_page.replace_inline(page_offset, ptr, want, mtr);
    ...
    /* Even the LOB index is just updated in place itself. If a
    rollback happens, the old value will be available in the undo
    log record. */
    cur_entry.set_trx_id_modifier(trx->id);
    cur_entry.set_trx_undo_no_modifier(undo_no);
    ...
    loop_count++;
  }

  ut_ad(want == 0);
  ...
```

/* 【注】★ 两处 `ut_ad` 是这条路径的两条硬约束：
   ① `want <= 100`（只用于小改动）；② `loop_count <= 1`
   （**一个 diff 最多跨 2 个数据页**——因为 ≤100 字节，最多落在相邻两页）。
   这也解释了 undo 里 `n_entry == 1 || n_entry == 2` 的断言从哪来。 */

真正的 `mlog_write_string` 原地覆盖（分 first page / data page 两个重载）：

```cpp
void first_page_t::replace_inline(ulint offset, const byte *&ptr, ulint &want,
                                  mtr_t *mtr) {
  byte *old_ptr = data_begin();
  old_ptr += offset;

  ulint data_avail = get_data_len() - offset;
  ulint data_to_copy = (want > data_avail) ? data_avail : want;
  mlog_write_string(old_ptr, ptr, data_to_copy, mtr);

  ptr += data_to_copy;
  want -= data_to_copy;
}
```

```cpp
void data_page_t::replace_inline(ulint offset, const byte *&ptr, ulint &want,
                                 mtr_t *mtr) {
  byte *old_ptr = data_begin() + offset;

  ulint data_len = get_data_len();
  ut_ad(data_len > offset);

  /** Copy the new data to page. */
  ulint data_avail = data_len - offset;
  ulint data_to_copy = want > data_avail ? data_avail : want;
  mlog_write_string(old_ptr, ptr, data_to_copy, mtr);

  ptr += data_to_copy;
  want -= data_to_copy;
}
```

/* 【注】★ `replace_inline` **自身永不失败、永不退回 replace**（恒 `DB_SUCCESS`）。
   "小改动 vs 大改动"的切换只在**上层** `lob::update()` 的 `small_change` 分支发生。
   ★ 它还有一个**前缀偏移修正**：REDUNDANT/COMPACT 下行内存了 768 字节前缀，
   所以要把 `DICT_ANTELOPE_MAX_INDEX_COL_LEN` 减掉。`replace()` 里有同样的一段。 */

#### 大改动：`replace()` —— 三段式 COW

`lob0update.cc:268-499` 主体分三段（首段部分覆盖 / 中段整页替换 / 末段部分覆盖），
每段都做同一套动作。**以第一段为例**（`:357-381`）：

```cpp
    /* Allocate a new index entry.  First page is loaded by now. */
    flst_node_t *new_node = first_page.alloc_index_entry(false);

    if (new_node == nullptr) {
      ret = DB_OUT_OF_FILE_SPACE;
      goto error;
    }

    index_entry_t new_entry(new_node, mtr, index);
    new_entry.set_versions_null();
    new_entry.set_trx_id(trx->id);
    new_entry.set_trx_id_modifier(trx->id);
    new_entry.set_trx_undo_no(undo_no);
    new_entry.set_trx_undo_no_modifier(undo_no);
    new_entry.set_page_no(new_page.get_page_no());
    new_entry.set_data_len(new_page.get_data_len());
    new_entry.set_lob_version(lob_version);

    cur_entry.set_trx_undo_no_modifier(undo_no);
    cur_entry.set_trx_id_modifier(trx->id);
    cur_entry.insert_after(base_node, new_entry);
    cur_entry.remove(base_node);
    new_entry.set_old_version(cur_entry);

    node_loc = new_entry.get_next();
```

/* 【注】★ 这 6 行就是"COW + 版本链"的全部：
   `alloc_index_entry`（新 entry）→ `insert_after`（挂进 index list）→ `remove`（摘掉旧 entry）→
   `set_old_version`（把旧 entry 挂到新 entry 的 versions 链）。
   旧**数据页**不释放，只是 entry 被摘下并串进 versions 链——等 purge 才回收。 */

`set_versions_null()` 与 `set_old_version()`（`lob0index.h:157-163`、`:183-193`）：

```cpp
  /** The versions base node is set to NULL. */
  void set_versions_null() {
    ut_ad(m_mtr != nullptr);

    byte *base_node = get_versions_ptr();
    flst_init(base_node, m_mtr);
  }
```

```cpp
  /* The given entry becomes the old version of the current entry.
  Move the version base node from old entry to current entry.
  @param[in]  entry  the old entry */
  void set_old_version(index_entry_t &entry) {
    flst_node_t *node = entry.get_node_ptr();
    flst_base_node_t *version_list = get_versions_ptr();
    ut_ad(flst_get_len(version_list) == 0);

    entry.move_version_base_node(*this);
    flst_add_first(version_list, node, m_mtr);
  }
```

`move_version_base_node()`（`lob0index.cc:36-45`）——**把旧 entry 原有的更老版本链"继承"给新 entry**：

```cpp
/** Move the version base node from current entry to the given entry.
@param[in]      to_entry        The index entry to which the version base
                                node is moved to. */
void index_entry_t::move_version_base_node(index_entry_t &to_entry) {
  flst_base_node_t *from_node = get_versions_list();
  flst_base_node_t *to_node = to_entry.get_versions_list();
  mlog_write_string(to_node, from_node, FLST_BASE_NODE_SIZE, m_mtr);
  ut_ad(flst_get_len(from_node) == flst_get_len(to_node));
  flst_init(from_node, m_mtr);
}
```

/* 【注】★ 为什么要"搬链"而不是"追加"：versions 链是**从新到旧**排列的，
   新 entry 必须继承旧 entry 的全部历史，否则更早的版本会丢失引用（泄漏）。
   于是形成"越靠链头越新"的旧版本链。 */

#### undo 记了什么：`trx_undo_report_blob_update()`

`storage/innobase/trx/trx0rec.cc:987-1152`（节选关键分支）：

```cpp
  const ulint bytes_changed = upd_t::get_total_modified_bytes(*bdiff_v);

  /* Whether the update to the LOB can be considered as a small change. */
  const bool small_change =
      (bytes_changed <= lob::ref_t::LOB_SMALL_CHANGE_THRESHOLD);

  if (!small_change) {
    /* This is not a small change.  So write the size of the vector as
    0 and bailout. */
    undo_ptr += mach_write_compressed(undo_ptr, 0);
    return undo_ptr;
  }

  const page_size_t page_size = dict_table_page_size(index->table);
  if (page_size.is_compressed()) {
    /* This is compressed LOB. Not yet supporting. */
    undo_ptr += mach_write_compressed(undo_ptr, 0);
    return undo_ptr;
  }
  ...
  /* Only the page type FIL_PAGE_TYPE_LOB_FIRST is supported here. */
  if (f_page_type != FIL_PAGE_TYPE_LOB_FIRST) {
    undo_ptr += mach_write_compressed(undo_ptr, 0);
    return undo_ptr;
  }

  /* Only for small changes to the BLOB, we do regular undo logging. */
  size_t N = bdiff_v->size();

  /* Write the size of the vector. */
  undo_ptr += mach_write_compressed(undo_ptr, N);
  ...
  /* Write the LOB first page number*/
  undo_ptr += mach_write_compressed(undo_ptr, ref.page_no());

  /* Write the lob version number */
  undo_ptr += mach_write_compressed(undo_ptr, lob_version);

  /* Write the last trx id */
  undo_ptr += mach_write_compressed(undo_ptr, last_trx_id);

  /* Write the last undo_no */
  undo_ptr += mach_write_compressed(undo_ptr, last_undo_no);

  for (size_t i = 0; i < N; ++i) {
    const Binary_diff &bdiff = bdiff_v->at(i);
    ...
    /* Write the offset. */
    undo_ptr += mach_write_compressed(undo_ptr, bdiff.offset());

    /* Write the length. */
    undo_ptr += mach_write_compressed(undo_ptr, bdiff.length());
    ...
    /* Write the old data. */
    ut_memcpy(undo_ptr, bdiff.old_data(fld->mysql_field), bdiff.length());
    undo_ptr += bdiff.length();

    lob::List_iem_t entries;

    /* Find the affected LOB index entries. */
    lob::get_affected_index_entries(ref, index, bdiff, entries, mtr);

    ulint n_entry = entries.size();

    ut_ad(n_entry == 1 || n_entry == 2);

    /* Check if there is enough space for n_entry */
    if (trx_undo_left(undo_page, undo_ptr) < 5) {
      return nullptr;
    }

    /* Write the number of LOB index entries modified. */
    undo_ptr += mach_write_compressed(undo_ptr, n_entry);

    for (lob::List_iem_t::iterator iter = entries.begin();
         iter != entries.end(); ++iter) {
      ...
      /* Write the modifier trx id of the LOB index entry. */
      undo_ptr += mach_write_compressed(undo_ptr, iter->m_trx_id_modifier);

      /* Write the modifier trx undo_no of the LOB index entry. */
      undo_ptr += mach_write_compressed(undo_ptr, iter->m_undo_no_modifier);
    }
  }
```

/* 【注】★ **大改动在 undo 里什么都不记**（`mach_write_compressed(undo_ptr, 0)` 写个 0 就返回），
   因为旧版本数据在 versions 链里还留着——这就是"小改动靠 undo 前像回滚、
   大改动靠 versions 链扶正"的分野。
   ★ 另有两处排除：**压缩页 LOB**（"Not yet supporting"）与**非 `LOB_FIRST` 页类型**都不记。 */

undo → 内存的数据结构（`row0upd.h:364-389`、`:391-464`）：

```cpp
/** This structure is used for undo logging of LOB index changes. */
struct lob_index_diff_t {
  trx_id_t m_modifier_trxid;
  undo_no_t m_modifier_undo_no;
  ...
};

using Lob_index_diff_vec =
    std::vector<lob_index_diff_t, mem_heap_allocator<lob_index_diff_t>>;
```

```cpp
/** The modification done to the LOB. */
struct Lob_diff {
  ...
  ulint m_length = 0;

  /** Changes to the LOB data. */
  const byte *m_old_data = nullptr;

  /** Changes to the LOB index. */
  Lob_index_diff_vec *m_idx_diffs;
  ...
};

using Lob_diff_vector = std::vector<Lob_diff, mem_heap_allocator<Lob_diff>>;
```

/* 【注】★ 这就是前面说的"带 `m_old_data` 的是 `Lob_diff`"——它是 **undo 侧**的结构，
   与 server 层的 `Binary_diff`（只有 offset/length）是两回事。 */

**小改动 / 大改动对照表**：

| | 小改动（≤100B） | 大改动（>100B） |
|---|---|---|
| 数据页 | 原地改写 `replace_inline`（`lob0update.cc:501`） | COW 新页 `replace`（`lob0update.cc:268`） |
| lob_version | 不变 | +1 |
| index entry | 原地改 modifier trx/undo_no | 新分配 + 旧 entry 入 versions 链 |
| undo 内容 | N 个 Lob diff（offset/length/old_data + 1~2 个 `lob_index_diff_t`） | **只写 `N=0`**（`trx0rec.cc:1045`） |
| undo 标志 | `TRX_UNDO_MODIFY_BLOB`(bit6) + `TRX_UNDO_UPD_EXTERN`(bit7) | 仅 `TRX_UNDO_UPD_EXTERN` |
| 旧版本来源 | undo 里的 old_data（内存打补丁） | versions 链里的历史数据页 |
| 回滚方式 | `apply_undolog()` 反向写回 | `make_old_version_current()` 扶正旧 entry |

> 注意：`TRX_UNDO_MODIFY_BLOB` 在 8.0.39 是**无条件置位**的（`trx0rec.cc:1244`），它只表示"这条 undo 支持 BLOB 部分更新格式"，不代表真有 diff。真正判据是 `uf->lob_diffs != nullptr && size() > 0`（`lob0purge.cc:73`）。

---

### 四、读路径：版本化 MVCC 读

**两阶段**：先按版本选页（大改动用），再打 undo diff 补丁（小改动用）。

#### ★ 入口：server 侧怎么把一个外置列取出来

`Field_blob::val_str()` 最终拿到的缓冲来自 `btr_rec_copy_externally_stored_field_func()`——**这是"行内 ref → LOB 数据"的唯一对外入口**，由 `row_sel_store_mysql_field()` 调用：

```cpp
byte *btr_rec_copy_externally_stored_field_func(
    trx_t *trx, const dict_index_t *index, const rec_t *rec,
    const ulint *offsets, const page_size_t &page_size, ulint no, ulint *len,
    size_t *lob_version, IF_DEBUG(bool is_sdi, ) mem_heap_t *heap,
    bool is_rebuilt) {
  ulint local_len;
  const byte *data;
  ...
  data = rec_get_nth_field(check_instant_index, rec, offsets, no, &local_len);
  const byte *field_ref = data + local_len - BTR_EXTERN_FIELD_REF_SIZE;  // ★ ref 在末尾 20 字节

  lob::ref_t ref(const_cast<byte *>(field_ref));

  ut_a(local_len >= BTR_EXTERN_FIELD_REF_SIZE);

  if (ref.is_null()) {
    /* The externally stored field was not written yet.
    This record should only be seen by
    trx_rollback_or_clean_all_recovered() or any
    TRX_ISO_READ_UNCOMMITTED transactions. */
    return (nullptr);        // ★ 未写完的 LOB：只有回滚线程 / READ UNCOMMITTED 会看到
  }

  return (btr_copy_externally_stored_field_func(trx, index, len, lob_version,
                                                data, page_size, local_len,
                                                IF_DEBUG(is_sdi, ) heap));
}
```

再往下一层才按"页是否压缩"分到 `lob::z_read()` / `lob::read()`，且**行内前缀的处理方式完全不同**：

```cpp
// btr_copy_externally_stored_field_prefix_func()
  if (page_size.is_compressed()) {
    ut_a(local_len == BTR_EXTERN_FIELD_REF_SIZE);   // ★ 压缩表：行内绝不留数据前缀
    ReadContext rctx(page_size, data, local_len, buf, len IF_DEBUG(, is_sdi));
    ...
    ulint fetch_len = lob::z_read(&rctx, rctx.m_blobref, 0, len, buf);
    ...
  }

  local_len -= BTR_EXTERN_FIELD_REF_SIZE;           // ★ 非压缩：先剥掉 ref
  if (UNIV_UNLIKELY(local_len >= len)) {
    memcpy(buf, data, len);                         // 行内前缀就够 → 完全不碰 LOB 页
    return (len);
  }

  memcpy(buf, data, local_len);
  data += local_len;
  ...
  ulint fetch_len = lob::read(&rctx, rctx.m_blobref, 0, len, buf + local_len);
  return (local_len + fetch_len);                   // 前缀 + LOB 前缀拼起来
```

> ★ 这条链路解释了一个常见现象：**`SELECT LEFT(blob_col, 10)` 也可能读 LOB 页**——判据是 `local_len >= len`（行内前缀长度 vs 请求长度），而 `DYNAMIC` 行格式下行内前缀长度为 **0**，任何非 0 请求都要落 LOB。这也正是 `ROW_FORMAT=COMPACT`（行内 768 字节前缀）在"只读长文本前几百字节"场景下更快的原因。

### 4.1 阶段一：按 lob_version 选 entry

```cpp
// lob/lob0impl.cc:1077, 1169-1202 (节选)
  const uint32_t lob_version = ref.version();           // 来自本行版本的 ref
  const uint32_t entry_lob_version = cur_entry.get_lob_version();
  if (entry_lob_version > lob_version) {                // 最新 entry 太新 → 找旧版本
    fil_addr_t node_versions = flst_get_first(cur_entry.get_versions_list(), &mtr);
    while (!fil_addr_is_null(node_versions)) {
      const uint32_t old_lob_version = old_version.get_lob_version();
      if (old_lob_version <= lob_version) break;        // ★ 可见
      node_versions = old_version.get_next();
    }
  }
  read_from_page_no = (old_version.is_null()) ? cur_entry.get_page_no()
                                              : old_version.get_page_no();
```

**语义**：lob_version 是单调递增的快照号；读事务取"版本 ≤ 自己 ref 里记的版本"的最新那个 entry。

### 4.2 阶段二：打 undo 里的旧字节补丁

```cpp
// lob/lob0undo.cc:41-62
void undo_data_t::apply(dict_index_t *index, byte *lob_mem, size_t len,
                        size_t lob_version, page_no_t first_page_no) {
  if (first_page_no == m_page_no) {        // ★ 只有 first page 号对得上才打补丁
    byte *ptr = lob_mem + m_offset;
    memcpy(ptr, m_old_data, m_length);
  }
}
```

### 4.3 三个 undo 容器

```
undo_vers_t  (lob0undo.h:146)   —— 一次读会话的 LOB undo 总容器
   │  get_undo_sequence(field_no)                       (:170)
   └─ undo_seq_t  (lob0undo.h:86)   —— 按 field_no(一个 BLOB 列) 聚合
         │  push_back(undo_data_t&)                     (:113)
         └─ undo_data_t  (lob0undo.h:42)  —— 一次 Binary diff 的 undo 信息
               page_no_t m_page_no;   // LOB first page 号（匹配用）
               ulint     m_offset;    // LOB 内偏移
               ulint     m_length;    // 改动长度（≤100）
               byte     *m_old_data;  // 旧值拷贝
```

生命周期：挂在 `row_prebuilt_t::m_lob_undo`，每行开始 `prebuilt->lob_undo_reset()`（`row0sel.cc:4977/6100`）。

### 4.4 完整读调用链

```
row_search_mvcc
 └─ row_sel_build_prev_vers_for_mysql()        row0sel.cc:3071
     └─ row_vers_build_for_consistent_read()    row0vers.cc:1258
         └─ trx_undo_prev_version_build()       trx0rec.cc:2469
             └─ trx_undo_update_rec_get_update() trx0rec.cc:1740
                 └─ trx_undo_read_blob_update()  trx0rec.cc:904
                     └─ lob_undo->get_undo_sequence(field_no)->push_back(...)
row_sel_store_mysql_field()                     row0sel.cc:2725
 ├─ btr_rec_copy_externally_stored_field()      row0sel.cc:2784 → lob::read() lob0impl.cc:1074
 └─ lob_undo->apply(...)                        row0sel.cc:2818 → lob0undo.cc:41
```

> **MVCC 读与回滚的区别**：读路径传的 `lob_undo != nullptr`（要拷贝 old_data 到内存打补丁）；回滚路径传 `nullptr`（`row0umod.cc:1251`），只记 offset/length/指针，不拷贝（`trx0rec.cc:952`）。

---

### 五、purge 回收

### 5.1 调用链

```
trx_purge()                                     trx0purge.cc
 └─ row_purge_step()                            row0purge.cc:1233
     └─ row_purge_record_func()                 row0purge.cc:1096
         ├─ case TRX_UNDO_DEL_MARK_REC:
         │   row_purge_del_mark()               row0purge.cc:657
         │    └─ btr_cur_pessimistic_delete()    row0purge.cc:391
         │        └─ free_externally_stored_fields()  btr0cur.cc:4834 → lob0lob.cc:1098
         │            └─ lob::purge()            lob0purge.cc:414
         └─ case TRX_UNDO_UPD_EXIST_REC (extern):
             row_purge_upd_exist_or_extern_func() row0purge.cc:702
              └─ lob::purge(&ctx, ...)           row0purge.cc:828-834
```

### 5.2 判定：这个旧版本可以删了吗

```cpp
// include/lob0index.h:178-181
  bool can_be_purged(trx_id_t trxid, undo_no_t undo_no) {
    return ((trxid == get_trx_id_modifier()) &&
            (get_trx_undo_no_modifier() == undo_no));
  }
```

旧 entry 在 COW 时被打了 `trx_id_modifier = 修改者 trx` / `undo_no_modifier = 修改者 undo_no`（§2.3）。**当 purge 处理到"造成这次 COW 的那条 undo 记录"时，trxid/undo_no 恰好匹配 → 该旧版本不再被任何 ReadView 需要 → 释放。**

主循环（`lob0purge.cc:547-597`）——外层走 index list、内层走每个 entry 的 versions 链：

```cpp
  while (!fil_addr_is_null(node_loc)) {
    flst_node_t *node = first.addr2ptr_x(node_loc);
    cur_entry.reset(node);

    flst_base_node_t *vers = cur_entry.get_versions_list();
    fil_addr_t ver_loc = flst_get_first(vers, &lob_mtr);

    /* Scan the older versions. */
    while (!fil_addr_is_null(ver_loc)) {
      flst_node_t *ver_node = first.addr2ptr_x(ver_loc);
      index_entry_t vers_entry(ver_node, &lob_mtr, index);

      if (vers_entry.can_be_purged(trxid, undo_no)) {
        ver_loc = vers_entry.purge_version(index, vers, free_list);
      } else {
        ver_loc = vers_entry.get_next();
      }
    }

    node_loc = cur_entry.get_next();
    cur_entry.reset(nullptr);

    /* Ensure that the parent mtr (btr_mtr) and the child mtr (lob_mtr)
    do not make conflicting modifications. */
    ut_ad(!lob_mtr.conflicts_with(mtr));
    mtr_commit(&lob_mtr);
    mtr_start(&lob_mtr);
    lob_mtr.set_log_mode(log_mode);
    first.load_x(page_id, page_size);
  }
  ...
  ref.set_page_no(FIL_NULL, mtr);
  ref.set_length(0, mtr);
```

/* 【注】★ 又是**每个 entry 一个独立 mtr**（`mtr_commit` + `mtr_start`），
   与回滚同理：purge 也是可中断、可重入的。`ut_ad(!lob_mtr.conflicts_with(mtr))`
   断言父子 mtr 不冲突。 */

#### 小改动：purge 直接不看 LOB

`lob0purge.cc:456-461`：

```cpp
  if (!is_rollback && uf != nullptr && uf->lob_diffs != nullptr &&
      uf->lob_diffs->size() > 0) {
    /* Undo record contains LOB diffs.  So purge shouldn't look
    at the LOB. */
    return;
  }
```

/* 【注】★ 理由很干脆：小改动**没有产生 versions 链**（原地覆盖、不动 index 结构），
   旧数据在 undo 里，purge 不需要、也无从回收 LOB 页。这是"小改动"与"大改动"
   在 purge 侧的根本差异。 */

#### 整块销毁：`ok_to_free` 三条件

`lob0purge.cc:505-519`：

```cpp
  /* Hold exclusive access to LOB */
  first_page_t btr_first(mtr, index);
  btr_first.load_x(page_id, page_size);
  const trx_id_t last_trx_id = btr_first.get_last_trx_id();
  const undo_no_t last_undo_no = btr_first.get_last_trx_undo_no();

  /* Check if the LOB has to be destroyed. */
  bool ok_to_free = (rec_type == TRX_UNDO_UPD_EXIST_REC ||
                     rec_type == TRX_UNDO_UPD_DEL_REC) &&
                    !btr_first.can_be_partially_updated() &&
                    (last_trx_id == trxid) && (last_undo_no == undo_no);

  if (rec_type == TRX_UNDO_DEL_MARK_REC || ok_to_free) {
```

/* 【注】★ 三条件：① undo 类型是 `UPD_EXIST` / `UPD_DEL`；
   ② 首页 flag 已被标成"不可部分更新"（说明这次是整列重写，旧版本已无人引用）；
   ③ 首页记录的 `last_trx_id`/`last_undo_no` 正好等于当前被 purge 的 trx/undo_no。
   满足才**整条 LOB 销毁**，否则只回收 versions 链。 */

### 5.3 真正释放

```cpp
// lob/lob0index.cc:111-128
fil_addr_t index_entry_t::purge_version(dict_index_t *index,
                                        flst_base_node_t *lst,
                                        flst_base_node_t *free_list) {
  fil_addr_t next_loc = flst_get_next_addr(m_node, m_mtr);
  flst_remove(lst, m_node, m_mtr);        // 从 versions 链摘下
  purge(index);                            // 释放它指向的数据页
  flst_add_first(free_list, m_node, m_mtr);// entry 归还空闲链
  return (next_loc);
}
```

`index_entry_t::purge()`（`lob0index.cc:83`）里有一句关键判断：`if (type != FIL_PAGE_TYPE_LOB_FIRST)` —— **first page 永远不在这里释放**。

### 5.4 整块销毁 + first page 延迟释放

```cpp
// lob/lob0purge.cc:505-517
  bool ok_to_free = (rec_type == TRX_UNDO_UPD_EXIST_REC ||
                     rec_type == TRX_UNDO_UPD_DEL_REC) &&
                    !btr_first.can_be_partially_updated() &&   // ★ 必须"不可部分更新"
                    (last_trx_id == trxid) && (last_undo_no == undo_no);
  if (rec_type == TRX_UNDO_DEL_MARK_REC || ok_to_free) {
    btr_first.make_empty();
    purge_node->add_lob_page(index, page_id);   // 只登记
```

```cpp
// trx/trx0purge.cc:2561-2573
  /* The first page of LOBs are freed at the end of a purge batch because
  multiple purge threads will access the same LOB ... */
  for (thr = UT_LIST_GET_FIRST(purge_sys->query->thrs); ...) {
    node->free_lob_pages();
  }
```

### 5.5 `mark_not_partially_updatable` 的作用

```cpp
// lob/lob0first.cc:401-413
void first_page_t::mark_cannot_be_partially_updatable(trx_t *trx) {
  uint8_t flags = get_flags();
  flags |= 0x01;                                  // bit0
  mlog_write_ulint(frame() + OFFSET_FLAGS, flags, MLOG_1BYTE, m_mtr);
  set_last_trx_id(trxid);
  set_last_undo_no(undo_no);
}
```

触发场景：
1. update 不是部分更新（整列重写）—— `lob0lob.cc:567-573`，注释写得很直白："This is to inform the purge thread that the older version LOB ... can be freed"。
2. 外部列被改回内联（ext → inline）—— `lob0lob.cc:1312`，调用点 `btr0cur.cc:4089`。

**语义**：置位 ⇒ 该 LOB 已被整列重写，再没有行版本需要它的历史 ⇒ purge 可 `make_empty()` 一次性释放；未置位 ⇒ 只能逐版本扫描回收。

---

### 5.6 压缩 LOB 的 purge：先按页类型分派

`lob::purge()` 的第一步不是看版本，而是**看首页的页类型**——不同代际格式走完全不同的回收器：

```cpp
  page_type_t page_type =
      first_page_t::get_page_type(index, page_id, page_size);

  if (page_type == FIL_PAGE_TYPE_ZBLOB ||
      page_type == FIL_PAGE_TYPE_ZBLOB2 || /* Partially purged ZBLOB */
      page_type == FIL_PAGE_TYPE_BLOB || page_type == FIL_PAGE_SDI_BLOB ||
      page_type == FIL_PAGE_SDI_ZBLOB) {
    lob::Deleter free_blob(*ctx);
    free_blob.destroy();          // ★ 旧式：整条页链逐页释放，没有版本概念
    return;
  }

  if (page_type == FIL_PAGE_TYPE_ZLOB_FIRST) {
    z_purge(ctx, index, trxid, undo_no, rec_type, purge_node);   // ★ 压缩新格式
    return;
  }

  ut_a(page_type == FIL_PAGE_TYPE_LOB_FIRST);

  if (is_rollback) {
    rollback(ctx, index, trxid, undo_no, rec_type, uf);
    return;
  }
```

> ★ `FIL_PAGE_TYPE_ZBLOB2` 的注释是 *"Partially purged ZBLOB"*：旧式压缩 LOB 被 purge 到一半（首页已释放、ref 已改指向下一页）留下的状态。它必须继续走 `Deleter` 才能把剩余页收干净——这是"逐页释放 + 崩溃可重入"设计留下的显式中间态。

`z_purge()` 与未压缩版的**整块销毁判据完全一致**（三个 AND，判据本身不分压缩与否），差异只在页类型与 ref 写回方式：

```cpp
  const trx_id_t last_trx_id = btr_first.get_last_trx_id();
  const undo_no_t last_undo_no = btr_first.get_last_trx_undo_no();

  bool ok_to_free_2 = (rec_type == TRX_UNDO_UPD_EXIST_REC ||
                       rec_type == TRX_UNDO_UPD_DEL_REC) &&
                      !btr_first.can_be_partially_updated() &&
                      (last_trx_id == trxid) && (last_undo_no == undo_no);

  if (rec_type == TRX_UNDO_DEL_MARK_REC || ok_to_free_2) {
    ...
    if (purge_node == nullptr) {
      btr_first.destroy();
    } else {
      /* In this case, the LOB is left with only the first page.  Subsequently
      the LOB first page number in the LOB reference is set to FIL_NULL.
      This means that the LOB page is only accessible via an in-memory
      reference held in the purge node. If a crash happens after the btr_mtr
      commit and before freeing the LOB first page, then the LOB first page
      will be leaked. We need to come up with a mechanism to avoid this leak.*/
      btr_first.make_empty();
      purge_node->add_lob_page(index, page_id);   // ★ 首页延迟释放，交给 purge batch 末尾
    }

    if (ctx->get_page_zip() != nullptr) {
      ref.set_page_no(FIL_NULL, nullptr);         // ★ 压缩表：不用 mtr 记 redo
      ref.set_length(0, nullptr);
      ctx->zblob_write_blobref(ctx->m_field_no, mtr);
    } else {
      ut_ad(purge_node != nullptr);
      ref.set_page_no(FIL_NULL, mtr);
      ref.set_length(0, mtr);
    }
    return;
  }
```

逐版本回收部分与未压缩版同构，同样**每个 index entry 一个 mtr**：

```cpp
  while (!fil_addr_is_null(node_loc)) {
    ...
    flst_base_node_t *vers = cur_entry.get_versions_list();
    fil_addr_t ver_loc = flst_get_first(vers, &lob_mtr);

    /* Scan the older versions. */
    while (!fil_addr_is_null(ver_loc)) {
      flst_node_t *ver_node = first.addr2ptr_x(ver_loc);
      z_index_entry_t vers_entry(ver_node, &lob_mtr, index);

      if (vers_entry.can_be_purged(trxid, undo_no)) {
        ver_loc = vers_entry.purge_version(index, first, vers, free_list);
      } else {
        ver_loc = vers_entry.get_next();
      }
    }

    node_loc = cur_entry.get_next();
    cur_entry.reset(nullptr);

    ut_ad(!lob_mtr.conflicts_with(mtr));
    mtr_commit(&lob_mtr);
    mtr_start(&lob_mtr);
    lob_mtr.set_log_mode(mtr->get_log_mode());
    first.load_x(first_page_no);
  }
```

> ★ 一个未解决的已知缺陷，源码注释里自己承认了：`purge_node != nullptr` 时只 `make_empty()` 首页并挂到 purge node，等 batch 末尾释放；**若在 btr_mtr 提交后、释放首页前崩溃，首页就泄漏了**（"We need to come up with a mechanism to avoid this leak"）。这不是文档推测，是 8.0.39 注释原文。

---

### 六、回滚

分派点（`lob0purge.cc:65-75`）——**靠 `uf->lob_diffs` 是否为空来区分两种回滚**：

```cpp
static void rollback(DeleteContext *ctx, dict_index_t *index, trx_id_t trxid,
                     undo_no_t undo_no, ulint rec_type, const upd_field_t *uf) {
  DBUG_TRACE;

  ref_t &ref = ctx->m_blobref;

  ut_ad(ctx->m_rollback);

  if (uf != nullptr && uf->lob_diffs != nullptr && uf->lob_diffs->size() > 0) {
    /* Undo log contains changes done to the LOB.  This must have
    been a small change done to LOB.  Apply the undo log on the
    LOB.*/
    rollback_from_undolog(ctx, index, uf);
    return;
  }
```

/* 【注】★ 判据就是 **undo 里有没有 diff**：有 ⇒ 小改动（走前像覆盖）；
   没有 ⇒ 大改动（走 versions 链扶正）。这与 `trx_undo_report_blob_update()`
   里"大改动写 0"的做法正好对上。 */

### 6.1 小改动：`apply_undolog`（`lob0update.cc:600-724`）

```cpp
dberr_t apply_undolog(mtr_t *mtr, dict_index_t *index, ref_t ref,
                      const upd_field_t *uf) {
  DBUG_TRACE;

  const Lob_diff_vector &lob_diffs = *uf->lob_diffs;
  ...
  /* Cannot do this for compressed blobs. */
  ut_ad(!page_size.is_compressed());
  ...
  first_page_t first_page(mtr, index);
  first_page.load_x(first_page_id, page_size);

  first_page.set_last_trx_id(uf->last_trx_id);
  first_page.set_last_trx_undo_no(uf->last_undo_no);
  ...
  if (!dict_table_has_atomic_blobs(index->table)) {
    for (auto iter = lob_diffs.begin(); iter != lob_diffs.end(); ++iter) {
      const Lob_diff &lob_diff = *iter;
      ulint offset = lob_diff.m_offset;

      if (offset < DICT_ANTELOPE_MAX_INDEX_COL_LEN) {
        /* In this case, partial update was not done.
        It is possible to do it, but not yet done.*/
        return DB_SUCCESS;
      }
    }
  }

  for (auto iter = lob_diffs.begin(); iter != lob_diffs.end(); ++iter) {
    const Lob_diff &lob_diff = *iter;

    ulint page_offset = lob_diff.m_offset;
    ...
    if (!dict_table_has_atomic_blobs(index->table)) {
      /* For compact and redundant row format, remove the
      local prefix length from the offset. */

      ut_ad(page_offset >= DICT_ANTELOPE_MAX_INDEX_COL_LEN);
      page_offset -= DICT_ANTELOPE_MAX_INDEX_COL_LEN;
    }

    ut_ad(page_offset < lob_size);
    ...
    ulint want = lob_diff.m_length; /* want to be replaced. */

    /* This code is only meant for small changes to LOB. */
    ut_ad(want <= ref_t::LOB_SMALL_CHANGE_THRESHOLD);

    const byte *ptr = lob_diff.m_old_data;

    index_entry_t cur_entry(mtr, index);

    ulint count = 0;

    while (!fil_addr_is_null(node_loc) && want > 0) {
      buf_block_t *tmp_block = cur_entry.load_x(node_loc);

      page_no_t cur_page_no = cur_entry.get_page_no();

      if (cur_page_no == first_page_no) {
        first_page.set_block(tmp_block);
        first_page.replace_inline(page_offset, ptr, want, mtr);

      } else {
        first_page.load_x(first_page_id, page_size);
        data_page_t page(mtr, index);
        page.load_x(cur_page_no);
        page.replace_inline(page_offset, ptr, want, mtr);
      }

      /* Ensure that only 1 or 2 index entries will be modified.*/
      ut_ad(count <= 1);

      lob_index_diff_t &tmp = lob_diff.m_idx_diffs->at(count);
      trx_id_t t1 = tmp.m_modifier_trxid;

      cur_entry.set_trx_id_modifier(t1);

      undo_no_t u1 = tmp.m_modifier_undo_no;

      cur_entry.set_trx_undo_no_modifier(u1);

      page_offset = 0;
      node_loc = cur_entry.get_next();

      count++;
    }

    ut_ad(want == 0);
  }

  return DB_SUCCESS;
}
```

/* 【注】★ 它就是 `replace_inline` 的**镜像**：同样 `ut_ad(want <= 100)`、
   同样 `ut_ad(count <= 1)`（只改 1~2 个 entry），差别只是 `ptr` 换成 undo 里的 `m_old_data`，
   并且**把 entry 的 modifier trx/undo_no 还原成 undo 中记录的值**。 */

`lob_index_diff_t`（`row0upd.h:364-377`）存在的唯一目的：记录被小改动"污染"的 index entry 的原 modifier 值，供回滚还原。

### 6.2 大改动：`make_old_version_current`

★ 真名是**成员函数** `index_entry_t::make_old_version_current()`（**不是** `lob::` 自由函数），
`lob0index.cc:47-78`：

```cpp
fil_addr_t index_entry_t::make_old_version_current(dict_index_t *index,
                                                   first_page_t &first_page) {
  flst_base_node_t *base = first_page.index_list();
  flst_base_node_t *free_list = first_page.free_list();
  flst_base_node_t *version_list = get_versions_ptr();

  if (flst_get_len(version_list) > 0) {
    space_id_t space = dict_index_get_space(index);
    const page_size_t page_size = dict_table_page_size(index->table);

    /* Remove the old version from versions list. */
    fil_addr_t old_node_addr = flst_get_first(version_list, m_mtr);

    flst_node_t *old_node =
        fut_get_ptr(space, page_size, old_node_addr, RW_X_LATCH, m_mtr);

    flst_remove(version_list, old_node, m_mtr);

    /* Copy the version base node from current to old entry. */
    index_entry_t old_entry(old_node, m_mtr, index);
    move_version_base_node(old_entry);

    /* Insert the old version after the current node. */
    flst_insert_after(base, m_node, old_node, m_mtr);
  }

  fil_addr_t loc = purge_version(index, base, free_list);

  ut_d(flst_validate(base, m_mtr));

  return (loc);
}
```

配套 `purge_version()`（`lob0index.cc:111-128`）——把当前（新）entry 摘掉并释放其数据页：

```cpp
fil_addr_t index_entry_t::purge_version(dict_index_t *index,
                                        flst_base_node_t *lst,
                                        flst_base_node_t *free_list) {
  /* Save the location of next node. */
  fil_addr_t next_loc = flst_get_next_addr(m_node, m_mtr);

  /* Remove the current node from the list it belongs. */
  flst_remove(lst, m_node, m_mtr);

  /* Purge the current node. */
  purge(index);

  /* Add the current node to the free list. */
  flst_add_first(free_list, m_node, m_mtr);

  /* Return the next node location. */
  return (next_loc);
}
```

`purge()`（`lob0index.cc:80-108`）——**first page 永不释放，只释放 data page**：

```cpp
/** Purge the current index entry. An index entry points to either a FIRST
page or DATA page.  That LOB page will be freed if it is DATA page.  A FIRST
page should not be freed. */
void index_entry_t::purge(dict_index_t *index) {
  DBUG_TRACE;

  page_no_t page_no = get_page_no();

  buf_block_t *block = nullptr;

  block = buf_page_get(page_id_t(dict_index_get_space(index), page_no),
                       dict_table_page_size(index->table), RW_X_LATCH,
                       UT_LOCATION_HERE, m_mtr);

  page_type_t type = fil_page_get_type(block->frame);

  if (type != FIL_PAGE_TYPE_LOB_FIRST) {
    data_page_t data_page(block, m_mtr, index);
    data_page.dealloc();
  }

  set_prev_null();
  set_next_null();
  set_versions_null();
  set_page_no(FIL_NULL);
  set_trx_id(0);
  set_trx_id_modifier(0);
  set_trx_undo_no(0);
  set_data_len(0);
}
```

驱动循环（`lob0purge.cc:135-143`）与判定：

```cpp
    if (cur_entry.can_rollback(trxid, undo_no)) {
      node_loc = cur_entry.make_old_version_current(index, first);
    } else {
      node_loc = cur_entry.get_next();
    }
```

```cpp
  /** Determine if the current index entry be rolled back.
  @param[in]    trxid           the transaction that is being purged.
  @param[in]    undo_no         the undo number of trx.
  @return true if this entry can be rolled back, false otherwise. */
  bool can_rollback(trx_id_t trxid, undo_no_t undo_no) {
    /* For rollback, make use of creator trx id. */
    return ((trxid == get_trx_id()) && (get_trx_undo_no() >= undo_no));
  }
```

/* 【注】★ 注意 `can_rollback` 用的是 **creator**（`get_trx_id()` / `get_trx_undo_no()`），
   而 purge 用的 `can_be_purged` 用的是 **modifier**——这是两条路径的关键区别，
   因为回滚要"把创建者做的改动撤掉"，purge 要"把最后修改者产生的旧版本回收"。 */

> **注意**：大改动回滚**不回退 first page 的 lob_version 计数器**（`apply_undolog` 只还原
> `last_trx_id`/`last_undo_no`）。版本号单调不回退，靠 index entry 的 versions 链恢复可见性。

### 6.3 回滚不是原子的

★ 源码里**没有**"回滚不是原子的"这句话（grep `not atomic` 于 `storage/innobase/lob` 0 命中），
但有等价的代码依据——靠 `ref.set_length(0)` 做"部分删除"哨兵（`lob0purge.cc:95-99`）：

```cpp
  /* We mark the LOB as partially deleted here, so that if we crash during the
  while() loop below, then during recovery we will know that the remaining LOB
  data should not be read. OTOH we do not ref.set_page_no(FIL_NULL, &local_mtr)
  until we delete all the pages, so that the recovery can use the reference to
  find the remaining parts of the LOB. */
  ref.set_length(0, &local_mtr);
```

/* 【注】★ 这段注释把"为什么分两步"讲得很清楚：**先把 length 置 0 让"余下数据不可读"，
   但保留 page_no 让恢复能顺着引用找到剩下的页**。这是典型的"标记 + 重放"设计。 */

debug 侧的识别（`lob0purge.cc:160-168`）：

```cpp
    ut_ad(first.validate());
#ifdef UNIV_DEBUG
    /* We set ref length to 0 at the beginning of a rollback(), so seeing 0
    indicates a crash might have happened in the middle of a previous rollback()
    and we are now cleaning the left-overs during recovery. */
    if (lob_size != 0) {
      fil_addr_t first_node_loc = flst_get_first(flst, &local_mtr);
      ut_ad(validate_size(lob_size, index, first_node_loc, &local_mtr));
    }
#endif /* UNIV_DEBUG */
```

收尾才把 ref 置空（`lob0purge.cc:171-183`）：

```cpp
  DBUG_INJECT_CRASH_WITH_LOG_FLUSH("crash_almost_end_of_lob_rollback", 0);
  /* We are done with cleaning up index entries for the given version, so now we
  can modify the reference, so that it is no longer reachable. */
  ctx->x_latch_rec_page(&local_mtr);
  ref.set_page_no(FIL_NULL, &local_mtr);
  ut_ad(ref.length() == 0);
  ...
  DBUG_INJECT_CRASH_WITH_LOG_FLUSH("crash_end_of_lob_rollback", 0);
```

`rollback()` 用 `local_mtr` **每处理一个 index entry 提交一次**（`lob0purge.cc:137-143`：
`mtr_commit` + `mtr_start`），源码埋了 3 个崩溃注入点
（`crash_middle_of_lob_rollback` / `crash_almost_end_of_lob_rollback` / `crash_end_of_lob_rollback`）。
这是**幂等/可重入设计**。

---

### 七、崩溃恢复

### 7.1 redo：没有 LOB 专属类型

全枚举 `mlog_id_t` 在 `mtr0types.h:63-274`，**不存在 `MLOG_LOB_*`**。LOB 的一切修改都被降解为通用记录：

| LOB 动作 | redo 类型 | 恢复分发（log0recv.cc） |
|----------|-----------|------------------------|
| `replace_inline` 原地改写 | `MLOG_WRITE_STRING` (30) | `case MLOG_WRITE_STRING:` **2276** → `mlog_parse_string()` |
| lob_version 递增 | `MLOG_4BYTES` (4) | `case MLOG_4BYTES:` **1736** |
| 页类型 / data_len | `MLOG_2BYTES` (2) | `case MLOG_2BYTES:` **1805** |
| 行内 ref 里的 version | `MLOG_4BYTES`（`ref_t::set_offset` `lob0lob.h:449`）；注意它**不是**记录级 update —— off-page 列的聚簇记录更新必走 `MLOG_REC_DELETE`+`MLOG_REC_INSERT` | **1736** |

分发总入口 `recv_parse_or_apply_log_rec_body()`（`log0recv.cc:1582`，switch 在 `:1730`）。

#### `mlog_write_string` / `mlog_parse_string`：LOB 原地改写走的就是它

写侧（`storage/innobase/mtr/mtr0log.cc:324-368`）：

```c
/** Writes a string to a file page buffered in the buffer pool. Writes the
 corresponding log record to the mini-transaction log. */
void mlog_write_string(byte *ptr,       /*!< in: pointer where to write */
                       const byte *str, /*!< in: string to write */
                       ulint len,       /*!< in: string length */
                       mtr_t *mtr)      /*!< in: mini-transaction handle */
{
  ut_ad(ptr && mtr);
  ut_a(len < UNIV_PAGE_SIZE);

  memcpy(ptr, str, len);

  mlog_log_string(ptr, len, mtr);
}

/** Logs a write of a string to a file page buffered in the buffer pool.
 Writes the corresponding log record to the mini-transaction log. */
void mlog_log_string(byte *ptr,  /*!< in: pointer written to */
                     ulint len,  /*!< string length */
                     mtr_t *mtr) /*!< mini-transaction handle */
{
  byte *log_ptr = nullptr;

  ut_ad(ptr && mtr);
  ut_ad(len <= UNIV_PAGE_SIZE);

  /* If no logging is requested, we may return now */
  if (!mlog_open(mtr, 30, log_ptr)) {
    return;
  }

  log_ptr =
      mlog_write_initial_log_record_fast(ptr, MLOG_WRITE_STRING, log_ptr, mtr);
  mach_write_to_2(log_ptr, page_offset(ptr));
  log_ptr += 2;

  mach_write_to_2(log_ptr, len);
  log_ptr += 2;

  mlog_close(mtr, log_ptr);

  mlog_catenate_string(mtr, ptr, len);
}
```

解析侧（`storage/innobase/mtr/mtr0log.cc:370-412`）——**记录体 = `2B offset + 2B len + len 字节数据`**：

```c
/** Parses a log record written by mlog_write_string.
 @return parsed record end, NULL if not a complete record */
byte *mlog_parse_string(
    byte *ptr,      /*!< in: buffer */
    byte *end_ptr,  /*!< in: buffer end */
    byte *page,     /*!< in: page where to apply the log record, or NULL */
    void *page_zip) /*!< in/out: compressed page, or NULL */
{
  ulint offset;
  ulint len;
  ...
  if (end_ptr < ptr + 4) {
    return (nullptr);
  }

  offset = mach_read_from_2(ptr);
  ptr += 2;
  len = mach_read_from_2(ptr);
  ptr += 2;

  if (offset >= UNIV_PAGE_SIZE || len + offset > UNIV_PAGE_SIZE) {
    recv_sys->found_corrupt_log = true;

    return (nullptr);
  }
  ...
  if (page) {
    if (page_zip) {
      memcpy(((page_zip_des_t *)page_zip)->data + offset, ptr, len);
    }
    memcpy(page + offset, ptr, len);
  }

  return (ptr + len);
}
```

分发处（`storage/innobase/log/log0recv.cc:2276-2303`）：

```c
    case MLOG_WRITE_STRING: {
      ut_ad(!page || page_type != FIL_PAGE_TYPE_ALLOCATED || page_no == 0);
      bool is_encryption = check_encryption(page_no, space_id, ptr, end_ptr);
      ...
      ptr = mlog_parse_string(ptr, end_ptr, apply_page, page_zip);
      break;
    }
```

/* 【注】★ `replace_inline` 原地改写 LOB 字节，走的就是这条**通用**通路——
   redo 里只有"在某页某偏移写 N 个字节"，**完全不知道这是 LOB**。 */

`MLOG_4BYTES` 分支（`log0recv.cc:1736-1768`）——lob_version 递增、ref 字段更新都在这里：

```c
    case MLOG_4BYTES:

      ut_ad(page == nullptr || end_ptr > ptr + 2);
      ...
      if (page != nullptr && page_no == 0 &&
          mach_read_from_2(ptr) == FSP_HEADER_OFFSET + FSP_SPACE_FLAGS) {
        ptr = mlog_parse_nbytes(MLOG_4BYTES, ptr, end_ptr, page, page_zip);
        ...
        break;
      }

      [[fallthrough]];
```

★ **实证：全仓 grep `MLOG_LOB_` → 0 命中**。`enum mlog_id_t`（`storage/innobase/include/mtr0types.h:63-274`）里相关项只有：

```c
  /** write a string to a page */
  MLOG_WRITE_STRING = 30,

  /** If a single mtr writes several log records, this log
  record ends the sequence of these records */
  MLOG_MULTI_REC_END = 31,
```

（另有 `MLOG_2BYTES = 2`、`MLOG_4BYTES = 4`、`MLOG_SINGLE_REC_FLAG = 128`。）

### 7.2 原子性：整个 UPDATE 一个 mtr

`lob::update()` 用的 mtr 就是传进来的 `btr_mtr`（`lob0update.cc:100` `ctx.get_mtr()`）。所有 `Binary_diff`（可跨多个 LOB 页）的写入 + 最后的 `blobref.set_offset(lob_version, mtr)` 都在**同一个 mtr** 内。

`BtrContext::check_redolog_normal()` 会打断 mtr，但在 UPDATE 路径只调用一次（`lob0lob.cc:443`），diff 循环里不调用 —— 所以一次部分更新的所有 LOB 页修改始终落在一个 mtr。崩溃时 redo 按 mtr（以 `MLOG_MULTI_REC_END` 定界）整体 apply。

#### ★ 修正：`MLOG_MULTI_REC_END` 定界发生在**扫描/解析**阶段，不是 apply 阶段

定界循环 `recv_multi_rec()`（`storage/innobase/log/log0recv.cc:3065-3128`）：

```c
/** Parse and store a multiple record log entry.
@param[in]      ptr             start of buffer
@param[in]      end_ptr         end of buffer
@return true if end of processing */
static bool recv_multi_rec(byte *ptr, byte *end_ptr) {
  /* Check that all the records associated with the single mtr
  are included within the buffer */

  ulint n_recs = 0;
  ulint total_len = 0;

  for (;;) {
    mlog_id_t type = MLOG_BIGGEST_TYPE;
    byte *body;
    page_no_t page_no = 0;
    space_id_t space_id = 0;

    ulint len =
        recv_parse_log_rec(&type, ptr, end_ptr, &space_id, &page_no, &body);
    ...
    recv_sys->save_rec(n_recs, space_id, page_no, type, body, len);
    ...
    total_len += len;
    ++n_recs;

    ptr += len;

    if (type == MLOG_MULTI_REC_END) {
      DBUG_PRINT("ib_log", ("scan " LSN_PF ": multi-log end total_len " ULINTPF
                            " n=" ULINTPF,
                            recv_sys->recovered_lsn, total_len, n_recs));

      break;
    }
    ...
  }
```

类型解析（`log0recv.cc:2855-2865`）：

```c
    case MLOG_MULTI_REC_END:
    case MLOG_DUMMY_RECORD:
      *page_no = FIL_NULL;
      *space_id = SPACE_UNKNOWN;
      *type = static_cast<mlog_id_t>(*ptr);
      return 1;

    case MLOG_MULTI_REC_END | MLOG_SINGLE_REC_FLAG:
    case MLOG_DUMMY_RECORD | MLOG_SINGLE_REC_FLAG:
      recv_sys->found_corrupt_log = true;
      return 0;
```

写侧追加（`storage/innobase/mtr/mtr0mtr.cc:803-806`）：

```c
    mlog_catenate_ulint(&m_impl->m_log, MLOG_MULTI_REC_END, MLOG_1BYTE);
```

/* 【注】★ 一个 mtr 产生 **N 条 rec + 1 条 `MLOG_MULTI_REC_END`** 收尾；
   扫描端必须**凑齐整个 mtr** 才入 hash（那条 "Check that all the records
   associated with the single mtr are included within the buffer" 注释就是证据）。 */

#### apply 阶段的原子粒度是**单页 = 单个 mtr**

`recv_apply_log_rec()`（`log0recv.cc:1060-1119`）：

```c
/** Apply the log records to a page
@param[in,out]  recv_addr       Redo log records to apply */
static void recv_apply_log_rec(recv_addr_t *recv_addr) {
  ...
  } else if (recv_addr->state == RECV_NOT_PROCESSED) {
    mutex_exit(&recv_sys->mutex);

    if (buf_page_peek(page_id)) {
      mtr_t mtr;

      mtr_start(&mtr);

      buf_block_t *block;

      block =
          buf_page_get(page_id, page_size, RW_X_LATCH, UT_LOCATION_HERE, &mtr);

      buf_block_dbg_add_level(block, SYNC_NO_ORDER_CHECK);

      recv_recover_page(false, block);

      mtr_commit(&mtr);

    } else {
      recv_read_in_area(page_id);
    }

    mutex_enter(&recv_sys->mutex);
  }
}
```

/* 【注】★ 所以"原子"的边界是**一个页面**：`mtr_start` → 拿 X-latch → 把该页 hash 里的
   所有 rec 依次 apply → `mtr_commit`。跨页的 LOB 修改靠"每个页各自的 mtr 都完整" +
   "整个事务的 undo"来保证，而不是靠一个横跨多页的大 mtr。 */

#### ★ 关键反例：写 LOB 时 mtr **会被主动打断**

`BtrContext::check_redolog_normal()`（`storage/innobase/lob/lob0lob.cc:111-134`）：

```c
/** Check if there is enough space in log file. Commit and re-start the
mini-transaction. */
void BtrContext::check_redolog_normal() {
  ut_ad(!is_bulk());

  Flush_observer *observer = m_mtr->get_flush_observer();
  store_position();

  commit_btr_mtr();

  DEBUG_SYNC_C("blob_write_middle");

  log_free_check();

  DEBUG_SYNC_C("blob_write_middle_after_check");

  start_btr_mtr();

  m_mtr->set_flush_observer(observer);

  restore_position();

  ut_ad(validate());
}
```

分派（`storage/innobase/include/lob0lob.h:1006-1008`）：

```cpp
  void check_redolog() {
    is_bulk() ? check_redolog_bulk() : check_redolog_normal();
```

/* 【注】★ 这是"7.2 说整个 UPDATE 一个 mtr"的**重要限定**：
   ① UPDATE 路径只在**开头**调一次（`ctx.check_redolog()`），diff 循环里不调 —— 所以
   **部分更新**确实落在一个 mtr；
   ② 但**插入**路径每写满 `commit_freq = 4` 个数据页就调一次（`lob0impl.cc:356`），
   redo 空间不足时也会打断。此时一个"逻辑上的 LOB 写"会跨**多个 mtr**，
   靠 `store_position()` / `restore_position()` 续写。 */

`ref_t::set_offset()`（`storage/innobase/include/lob0lob.h:446-451`）——版本号写回行内 ref 就是最普通的 4 字节物理 redo：

```c
  /** Set the offset information in the external field reference.
  @param[in]    offset  the offset.
  @param[in]    mtr     mini-trx or NULL. */
  void set_offset(const ulint offset, mtr_t *mtr) {
    mlog_write_ulint(m_ref + BTR_EXTERN_OFFSET, offset, MLOG_4BYTES, mtr);
  }
```

同类：

```c
  void set_space_id(const space_id_t space_id, mtr_t *mtr) {
    mlog_write_ulint(m_ref + BTR_EXTERN_SPACE_ID, space_id, MLOG_4BYTES, mtr);
  }
...
  void set_page_no(const ulint page_no, mtr_t *mtr) {
    mlog_write_ulint(m_ref + BTR_EXTERN_PAGE_NO, page_no, MLOG_4BYTES, mtr);
  }
...
  void set_length(const ulint len, mtr_t *mtr) {
    ut_ad(len <= MAX_SIZE);
    mlog_write_ulint(m_ref + BTR_EXTERN_LEN + 4, len, MLOG_4BYTES, mtr);
  }
```

### 7.3 恢复顺序（srv0start.cc）

| 步骤 | 行号 |
|------|------|
| redo 扫描 | `srv0start.cc:1988` |
| redo apply | `:2036` |
| 重建事务 + purge 队列 | `:2186` |
| DD 事务先回滚 | `:2384-2394` |
| 普通未提交事务回滚（后台线程） | `:2534-2545` → `trx_recovery_rollback_thread` |
| purge 线程 | `:2443` |

回滚入口在 **trx0roll.cc**（不是 trx0trx.cc）：
- `trx_recovery_rollback_thread()` `trx0roll.cc:851`
- `trx_rollback_or_clean_recovered(bool all)` `trx0roll.cc:712`
- `trx_rollback_or_clean_resurrected(trx, all)` `trx0roll.cc:765`

> `trx_rollback_or_clean_all_recovered()` **不是真实符号**，只在注释里出现。

#### 恢复主流程原文

`storage/innobase/srv/srv0start.cc:1988-1991`：

```c
    err = recv_recovery_from_checkpoint_start(*log_sys, flushed_lsn);
    if (err != DB_SUCCESS) {
      return srv_init_abort(err);
    }
```

apply（`srv0start.cc:2020-2037`）——注意那两条"不允许 IBUF"的理由：

```c
    if (srv_force_recovery < SRV_FORCE_NO_LOG_REDO) {
      /* Apply the hashed log records to the
      respective file pages, for the last batch of
      recv_group_scan_log_recs(). */

      RECOVERY_CRASH(2);

      /* Don't allow IBUF operations for cloned database
      recovery as it would add extra redo log and we may
      not have enough margin.

      Don't allow IBUF operations when redo is written
      in the older format than the current, because we
      would write new redo records in the current fmt,
      and end up with file in both formats = invalid. */

      err = recv_apply_hashed_log_recs(*log_sys,
                                       !recv_sys->is_cloned_db && !log_upgrade);
```

收尾与重建事务系统（`srv0start.cc:2083-2084`、`:2181-2208`）：

```c
    auto *dict_metadata = recv_recovery_from_checkpoint_finish(false);
    ut_a(dict_metadata != nullptr);
```

```c
    trx_purge_sys_mem_create();

    /* The purge system needs to create the purge view and
    therefore requires that the trx_sys is inited. */
    purge_queue = trx_sys_init_at_db_start();
...
    /* The purge system needs to create the purge view and
    therefore requires that the trx_sys and trx lists were
    initialized in trx_sys_init_at_db_start(). */
    trx_purge_sys_initialize(srv_threads.m_purge_workers_n, purge_queue);
```

**DD 事务先回滚**（`srv0start.cc:2384-2394`）——这是"为什么 DD 要优先"的原文：

```c
void srv_dict_recover_on_restart() {
  /* Resurrect locks for dictionary transactions */
  trx_resurrect_locks(false);

  /* Roll back any recovered data dictionary transactions, so
  that the data dictionary tables will be free of any locks.
  The data dictionary latch should guarantee that there is at
  most one data dictionary transaction active at a time. */
  if (srv_force_recovery < SRV_FORCE_NO_TRX_UNDO && trx_sys_need_rollback()) {
    trx_rollback_or_clean_recovered(false);
  }
```

启动普通事务回滚后台线程（`srv0start.cc:2534-2545`）：

```c
void srv_start_threads_after_ddl_recovery() {
  if (srv_force_recovery < SRV_FORCE_NO_TRX_UNDO && trx_sys_need_rollback()) {
    /* Rollback all recovered transactions that are
    not in committed nor in XA PREPARE state. */
    srv_threads.m_trx_recovery_rollback = os_thread_create(
        trx_recovery_rollback_thread_key, 0, trx_recovery_rollback_thread);

    srv_threads.m_trx_recovery_rollback.start();
    /* Wait till shared MDL is taken by background thread for all tables,
    for which rollback is to be performed. */
    os_event_wait(recovery_lock_taken);
  }
```

最后才起 purge（`srv0start.cc:2574-2576`）：

```c
  /* Now the InnoDB Metadata and file system should be consistent.
  Start the Purge thread */
  srv_start_purge_threads();
```

#### 回滚入口链（真名在 `trx0roll.cc`）

```c
/** Rollback or clean up any incomplete transactions which were
encountered in crash recovery.  If the transaction already was
committed, then we clean up a possible insert undo log. If the
transaction was not yet committed, then we roll it back.
Note: this is done in a background thread. */
void trx_recovery_rollback_thread() {
  THD *thd = create_internal_thd();

  trx_recovery_rollback(thd);

  destroy_internal_thd(thd);
}
```

```c
void trx_rollback_or_clean_recovered(
    bool all) /*!< in: false=roll back dictionary transactions;
               true=roll back all non-PREPARED transactions */
{
  ut_ad(!srv_read_only_mode);

  ut_a(srv_force_recovery < SRV_FORCE_NO_TRX_UNDO);
  ut_ad(!all || trx_sys_need_rollback());

  if (all) {
    ib::info(ER_IB_MSG_1189) << "Starting in background the rollback"
                                " of uncommitted transactions";
  }

  /* Note: For XA recovered transactions, we rely on MySQL to
  do rollback. They will be in TRX_STATE_PREPARED state. If the server
  is shutdown and they are still lingering in trx_sys_t::trx_list
  then the shutdown will hang. */

  /* Loop over the transaction list as long as there are
  recovered transactions to clean up or recover. */

  trx_sys_mutex_enter();
  for (bool need_one_more_scan = true; need_one_more_scan;) {
    need_one_more_scan = false;
    for (auto trx : trx_sys->rw_trx_list) {
      assert_trx_in_rw_list(trx);
      ...
      /* If this function does a cleanup or rollback
      then it will release the trx_sys->mutex, therefore
      we need to reacquire it before retrying the loop. */
      if (trx_rollback_or_clean_resurrected(trx, all)) {
        trx_sys_mutex_enter();
        need_one_more_scan = true;
        break;
      }
    }
  }
  trx_sys_mutex_exit();

  if (all) {
    ib::info(ER_IB_MSG_TRX_RECOVERY_ROLLBACK_COMPLETED);
  }
}
```

逐事务分派（`trx0roll.cc:642-706`）——**三种状态三种处置**：

```c
  switch (state) {
    case TRX_STATE_COMMITTED_IN_MEMORY:
      trx_sys_mutex_exit();
      ib::info(ER_IB_MSG_1188)
          << "Cleaning up trx with id " << trx_get_id_for_print(trx);

      trx_cleanup_at_db_startup(trx);
      trx_free_resurrected(trx);
      ut_ad(!trx->is_recovered);
      return true;
    case TRX_STATE_ACTIVE:
      if (all || trx->ddl_operation) {
        trx_sys_mutex_exit();
        trx_rollback_active(trx);
        trx_free_for_background(trx);
        ut_ad(!trx->is_recovered);
        return true;
      }
      return false;
    case TRX_STATE_PREPARED:
      return false;
```

/* 【注】★ 那个 `for (bool need_one_more_scan = true; ...)` 的**重扫循环**很关键：
   每次成功回滚一个都会释放 `trx_sys->mutex`，所以必须从头再扫一遍——
   否则会漏掉回滚过程中新加入列表的事务。 */

★ **`trx_rollback_or_clean_all_recovered()` 确实不是真实符号**——全仓 6 处命中**全在注释里**
（`row0upd.cc:1667`、`row0ext.cc:82`、`row0sel.cc:136/501/2791`、`lob0lob.cc:675`），
0 处定义、0 处调用。真名是 `trx_rollback_or_clean_recovered(bool)` 与
`trx_rollback_or_clean_resurrected(trx_t*, bool)`（后者是 `static`）。

### 7.4 恢复后没有 LOB 校验

`log0recv.cc` 里 LOB 相关只有 3 处 `MLOG_ZIP_WRITE_BLOB_PTR`（压缩页 BLOB 指针）。`lob/` 下所有 `validate*` 都是 `UNIV_DEBUG`/`ut_ad` 级别，release 不生效。唯一带修复语义的是 **IMPORT TABLESPACE**（`row0import.cc:2565-2584`），不是崩溃恢复。

**一致性完全依赖 mtr 原子性 + 事务回滚/purge，而非事后校验。**

---

#### `MLOG_ZIP_WRITE_BLOB_PTR` 只是压缩页的 BLOB 指针，与 LOB 无关

```c
    case MLOG_ZIP_WRITE_BLOB_PTR:

      ut_ad(!page || fil_page_type_is_index(page_type));

      ptr = page_zip_parse_write_blob_ptr(ptr, end_ptr, page, page_zip);

      break;
```

（`mtr0types.h:205`：`MLOG_ZIP_WRITE_BLOB_PTR = 49`，注释 `/** write the BLOB pointer of an externally stored column on a compressed page */`——只改 `BTR_EXTERN_LEN`，且**只作用于压缩页**。）

#### LOB 目录下 7 个 `validate*` 全部被 `UNIV_DEBUG` 裁掉

| 真名 | 文件:行 |
|---|---|
| `validate_size(ulint, dict_index_t*, fil_addr_t, mtr_t*)` | `lob/lob0update.cc:174` |
| `first_page_t::validate() const` | `lob/lob0first.cc:208` |
| `plist_base_node_t::validate() const` | `lob/lob0impl.cc:54` |
| `z_first_page_t::validate_low()` | `lob/zlob0first.cc:533` |
| `z_validate_strm_low(dict_index_t*, z_index_entry_t&, mtr_t*)` | `lob/zlob0read.cc:304` |
| `z_validate_strm(...)` | `lob/zlob0read.cc:341` |
| `ref_t::validate(mtr_t*)` | `include/lob0lob.h:471` |

定义原文一（`storage/innobase/lob/lob0update.cc:165-208`）——**沿 index entry 链累加长度并与 ref 里的长度比对**：

```c
#ifdef UNIV_DEBUG

/** Validate the size of the given LOB.
@param[in]  lob_size  Expected size of the LOB, mostly obtained from
                      the LOB reference.
...
@return true if size is valid, false otherwise. */
bool validate_size(const ulint lob_size, dict_index_t *index,
                   fil_addr_t node_loc, mtr_t *mtr) {
  buf_block_t *block = nullptr;

  ulint total_len = 0;

  index_entry_t entry(mtr, index);

  while (!fil_addr_is_null(node_loc)) {
    if (block == nullptr) {
      block = entry.load_x(node_loc);
    } else if (block->page.id.page_no() != node_loc.page) {
      block = entry.load_x(node_loc);
    } else {
      /* Next entry in the same page. */
      ut_ad(block == entry.get_block());
      entry.reset(node_loc);
    }

    /* Get the amount of data */
    ulint data_len = entry.get_data_len();

    total_len += data_len;

    /* The next node should not be the same as the current node. */
    ut_ad(!node_loc.is_equal(entry.get_next()));

    node_loc = entry.get_next();
  }

  ut_ad(lob_size == total_len);

  return (lob_size == total_len);
}
#endif /* UNIV_DEBUG */
```

定义原文二（`storage/innobase/lob/lob0first.cc:207-213`）：

```c
#ifdef UNIV_DEBUG
bool first_page_t::validate() const {
  flst_base_node_t *idx_list = index_list();
  ut_d(flst_validate(idx_list, m_mtr));
  return (true);
}
#endif /* UNIV_DEBUG */
```

release 失效的证明——**调用点一律包在 `ut_ad()` 里**（`ut_ad` 在 release 下展开为空）：
`lob0purge.cc:159/264/360` `ut_ad(first.validate());`、`zlob0update.cc:327`、
`lob0impl.cc:588/602/957`。

/* 【注】★ 结论很硬：**崩溃恢复后没有任何针对 LOB 结构的自动一致性检查**。
   `validate_size` 这类函数只在 debug 构建下、且只在 UPDATE/purge 路径里被调用，
   release 下既不编译也不执行。一致性完全依赖 mtr 原子性 + 事务回滚/purge。 */

#### ★ 修正：`row0import.cc` 那段不是"带修复语义的校验"

它是 **IMPORT TABLESPACE 的页级改写**（`storage/innobase/row/row0import.cc:2565-2599`）：
`import()` + 覆写 space_id/trx_id，且用的是 **`*_no_redo` 变体（不记 redo）**：

```c
    case FIL_PAGE_TYPE_LOB_FIRST: {
      lob::first_page_t first_page(block);
      first_page.import(m_trx->id);
      first_page.set_space_id_no_redo(get_space_id());
      return (err);
    }

    case FIL_PAGE_TYPE_LOB_INDEX: {
      lob::node_page_t node_page(block);
      node_page.import(m_trx->id);
      node_page.set_space_id_no_redo(get_space_id());
      return (err);
    }

    case FIL_PAGE_TYPE_LOB_DATA: {
      lob::data_page_t data_page(block);
      data_page.set_trx_id_no_redo(m_trx->id);
      data_page.set_space_id_no_redo(get_space_id());
      return (err);
    }

    case FIL_PAGE_TYPE_ZLOB_FIRST: {
      dict_index_t *index = const_cast<dict_index_t *>(m_index->m_srv_index);
      lob::z_first_page_t first_page(block, nullptr, index);
      first_page.import(m_trx->id);
      byte *ptr = get_frame(block) + FIL_PAGE_SPACE_ID;
      mach_write_to_4(ptr, get_space_id());
      return (err);
    }

    case FIL_PAGE_TYPE_ZLOB_DATA: {
      lob::z_data_page_t dpage(block);
      dpage.set_trx_id_no_redo(m_trx->id);
      byte *ptr = get_frame(block) + FIL_PAGE_SPACE_ID;
      mach_write_to_4(ptr, get_space_id());
```

/* 【注】★ 所属函数是 `PageConverter::update_page()`（`row0import.cc:2530-2535`），
   它**不在崩溃恢复路径**，也**不含任何 LOB 结构校验/修复**——
   唯一的"校验"是 `update_header()`（`row0import.cc:2503-2528`）对 space flags 的
   `fsp_flags_is_valid` 检查。准确表述应为：
   "LOB 无恢复后校验；仅 IMPORT TABLESPACE 时会重写 LOB 页的 space_id/trx_id（且用 no-redo 变体）"。 */

### 八、旧式 extern 页链：Inserter / Reader / Deleter

8.0 重写后这套代码没被删掉，因为它在三处仍是活路径：**SDI 建表**（写）、**8.0 之前建的表**（读）、**DELETE 释放**（删）。它的格式与新版完全无关：

```
聚簇索引记录 ── ref(20B) ──> BLOB 首页（FIL_PAGE_TYPE_BLOB）
                              ├ 8 字节页头：LOB_HDR_PART_LEN / LOB_HDR_NEXT_PAGE_NO / LOB_HDR_SIZE
                              ├ 数据
                              └ FIL_PAGE_NEXT ──> 下一页 ──> … ──> FIL_NULL
无 LOB index、无 index entry、无版本链、无 COW。
```

**写：`Inserter`**

```cpp
/** Write one blob field data.
@param[in]      blob_j  the blob field number
@return DB_SUCCESS on success, error code on failure. */
dberr_t Inserter::write_one_blob(size_t blob_j) {
  const big_rec_t *vec = m_ctx->get_big_rec_vec();
  big_rec_field_t &field = vec->fields[blob_j];

  m_ctx->check_redolog();

  m_err = write_first_page(field);

  for (ulint nth_blob_page = 1; is_ok() && m_remaining > 0; ++nth_blob_page) {
    const ulint commit_freq = 4;

    /* ★ 每 4 页提交一次 redo 检查点：大 LOB 一次写到底会把 redo 撑爆，
       这里靠"分批 commit + 从上次的 m_prev_page_no 续写"控制 redo 体积 */
    if (nth_blob_page % commit_freq == 0) {
      m_ctx->check_redolog();
    }

    m_err = write_single_blob_page(field, nth_blob_page);
  }

  m_ctx->make_nth_extern(field.field_no);   // ★ 把记录里该列的 ref 标记为"已外置"

  ut_ad(m_remaining == 0);

  return (m_err);
}
```

```cpp
dberr_t Inserter::write_first_page(big_rec_field_t &field) {
  buf_block_t *rec_block = m_ctx->block();
  mtr_t *mtr = start_blob_mtr();

  buf_page_get(rec_block->page.id, rec_block->page.size, RW_X_LATCH,
               UT_LOCATION_HERE, mtr);

  alloc_blob_page();                                    // 分配 BLOB 首页

  if (dict_index_is_online_ddl(m_ctx->index())) {
    row_log_table_blob_alloc(m_ctx->index(), m_cur_blob_page_no);  // ★ online DDL 记日志
  }

  log_page_type();

  m_remaining = field.len;
  write_into_single_page(field);                        // 首页能装多少装多少

  const ulint field_no = field.field_no;
  byte *field_ref = btr_rec_get_field_ref(m_ctx->index(), m_ctx->rec(),
                                          m_ctx->get_offsets(), field_no);
  ref_t blobref(field_ref);

  /* ★ 首页写完就把"已写长度"和"首页页号"写进 ref：
     这一步之后，即使后续页写失败/崩溃，记录也指向一个合法的、可读的部分 LOB */
  blobref.set_length(field.len - m_remaining, mtr);
  blobref.update(m_ctx->space(), m_cur_blob_page_no, FIL_PAGE_DATA, mtr);

  m_prev_page_no = m_cur_blob_page_no;

  mtr->commit();

  return (m_err);
}
```

```cpp
/** Write contents into a single BLOB page.
@param[in]      field           the big record field. */
void Inserter::write_into_single_page(big_rec_field_t &field) {
  const ulint payload_size = payload();
  const ulint store_len =
      (m_remaining > payload_size) ? payload_size : m_remaining;

  page_t *page = buf_block_get_frame(m_cur_blob_block);

  /* ★ 旧式页的 8 字节页头就写在这里：数据起点是 FIL_PAGE_DATA + LOB_HDR_SIZE */
  mlog_write_string(page + FIL_PAGE_DATA + LOB_HDR_SIZE,
                    (const byte *)field.data + field.len - m_remaining,
                    store_len, &m_blob_mtr);

  mlog_write_ulint(page + FIL_PAGE_DATA + LOB_HDR_PART_LEN, store_len,
                   MLOG_4BYTES, &m_blob_mtr);

  mlog_write_ulint(page + FIL_PAGE_DATA + LOB_HDR_NEXT_PAGE_NO, FIL_NULL,
                   MLOG_4BYTES, &m_blob_mtr);

  m_remaining -= store_len;
}
```

**读：`Reader`**——纯链表遍历，`m_rctx.m_page_no` 走 `FIL_PAGE_NEXT`，`m_copied_len` 累加，没有任何版本判断：

```cpp
void Reader::fetch_page() {
  mtr_t mtr;
  ulint part_len;
  ulint copy_len;

  ut_ad(m_rctx.m_page_no != FIL_NULL);
  ut_ad(m_rctx.m_page_no > 0);

  mtr_start(&mtr);

  m_cur_block =
      buf_page_get(page_id_t(m_rctx.m_space_id, m_rctx.m_page_no),
                   m_rctx.m_page_size, RW_S_LATCH, UT_LOCATION_HERE, &mtr);
  buf_block_dbg_add_level(m_cur_block, SYNC_EXTERN_STORAGE);
  page_t *page = buf_block_get_frame(m_cur_block);

  btr_check_blob_fil_page_type(m_rctx.m_space_id, m_rctx.m_page_no, page, true);

  byte *blob_header = page + m_rctx.m_offset;
  part_len = btr_blob_get_part_len(blob_header);            // 页头 LOB_HDR_PART_LEN
  copy_len = std::min(part_len, m_rctx.m_len - m_copied_len);

  memcpy(m_rctx.m_buf + m_copied_len, blob_header + LOB_HDR_SIZE, copy_len);

  m_copied_len += copy_len;
  m_rctx.m_page_no = btr_blob_get_next_page_no(blob_header); // ★ 唯一的"下一页"来源
  mtr_commit(&mtr);
  m_rctx.m_offset = FIL_PAGE_DATA;
}

ulint Reader::fetch() {
  if (m_rctx.m_blobref.is_null()) {
    ut_ad(m_copied_len == 0);
    return (m_copied_len);
  }

  while (m_copied_len < m_rctx.m_len) {
    if (m_rctx.m_page_no == FIL_NULL) {
      break;                        // 链走到头
    }
    fetch_page();
  }

  ut_ad(m_copied_len == m_rctx.m_len || m_rctx.m_page_no == FIL_NULL);
  return (m_copied_len);
}
```

**读入口是怎么落到旧格式的**——新版读函数先看首页的页类型，不是新格式就整段甩给旧 Reader：

```cpp
// lob::read()（lob0impl.cc）
  page_type_t page_type = first_page.get_page_type();

  if (page_type == FIL_PAGE_TYPE_BLOB || page_type == FIL_PAGE_SDI_BLOB) {
    mtr_commit(&mtr);
    Reader reader(*ctx);
    ulint fetch_len = reader.fetch();
    return fetch_len;               // ★ 旧格式：无版本、无 index，直接链表读完
  }

  ut_ad(page_type == FIL_PAGE_TYPE_LOB_FIRST);
```

```cpp
// lob::z_read()（zlob0read.cc）
  if (page_type == FIL_PAGE_TYPE_ZBLOB || page_type == FIL_PAGE_SDI_ZBLOB) {
    mtr_commit(&mtr);
    lob::zReader reader(*ctx);      // ★ 压缩旧格式：整条 zlib 流
    reader.fetch();
    return (reader.length());
  }
```

**释放：`Deleter`**——它只处理旧式页链，且"是不是我该释放"的判断很保守：

```cpp
/** Check if the BLOB can be freed.  If the clustered index record
is not the owner of the LOB, then it cannot be freed.  Also, during
rollback, if inherited flag is set, then LOB will not be freed. */
bool Deleter::can_free() const {
  if (m_ctx.m_blobref.is_null()) {
    /* In the rollback, we may encounter a clustered index
    record with some unwritten off-page columns. There is
    nothing to free then. */
    ut_a(m_ctx.m_rollback);
    return (false);
  }

  if (!m_ctx.m_blobref.is_owner() || m_ctx.m_blobref.page_no() == FIL_NULL ||
      (m_ctx.m_rollback && m_ctx.m_blobref.is_inherited())) {
    return (false);   // ★ 非 owner 不释放：更新产生的"继承 ref"指向的是旧 LOB
  }

  return (true);
}
```

```cpp
dberr_t Deleter::destroy() {
  dberr_t err(DB_SUCCESS);

  if (!can_free()) {
    return (DB_SUCCESS);
  }

  if (dict_index_is_online_ddl(m_ctx.index())) {
    row_log_table_blob_free(m_ctx.index(), m_ctx.m_blobref.page_no());
  }

  /* ★ 逐页释放，每页一个 mtr；中途崩溃只会留下"前半段已释放"的链，
     靠 Deletion 的 ref 已被改成 next_page_no 保证重入（见 free_first_page 末尾） */
  while (m_ctx.m_blobref.page_no() != FIL_NULL) {
    ut_ad(m_ctx.m_blobref.page_no() > 0);

    err = free_first_page();
    if (err != DB_SUCCESS) {
      break;
    }

    DBUG_EXECUTE_IF("ib_zlob_deleter_middle_crash", {
      m_mtr.wait_for_flush();
      DBUG_SUICIDE();
    });
  }

  return (err);
}
```

> ★ 一个只在 release 生效的兼容分支：`btr_check_blob_fil_page_type()` 在 `#ifndef UNIV_DEBUG` 下遇到"页类型不是 BLOB/SDI_BLOB"时**直接 return 不报错**，注释写明 *"Old versions of InnoDB did not initialize FIL_PAGE_TYPE on BLOB pages"*——debug 版则 `ib::fatal`。这是为读 5.x 老页留的后门，生产版不能靠它当校验。

---

### 九、压缩 LOB：z_read 与 z_frag 碎片页

压缩 LOB 有两代格式，分档点是 **`Z_CHUNK_SIZE = 128KB`**：

```cpp
// lob0lob.h
constexpr uint32_t KB128 = 128 * 1024;
constexpr uint32_t Z_CHUNK_SIZE = KB128;
...
  /** For compressed LOB, if the length is less than or equal to Z_CHUNK_SIZE
  then use the older single z stream format to store the LOB.  */
  static bool use_single_z_stream(ulint len) { return (len <= Z_CHUNK_SIZE); }
```

- **≤128KB**：整个 LOB 压成**一条** zlib stream，跨页存放（`zInserter`，旧格式，页类型 `ZBLOB`）；
- **>128KB**：**每个 chunk 一条独立 zlib stream**，一个 chunk 对应一个 `z_index_entry_t`（`z_insert_chunk`，新格式，页类型 `ZLOB_*`）。分块的动机是**可独立解压**——部分更新只重压受影响的那个 chunk，不必解压整个 LOB。

**读：`z_read()` 的版本选择与未压缩版同构**

```cpp
ulint z_read(ReadContext *ctx, lob::ref_t ref, ulint offset, ulint len,
             byte *buf) {
  ut_ad(offset == 0);                     // ★ 只支持从头读；部分更新另有 z_read_chunk
  ut_ad(len > 0);

  const ulint avail_lob = ref.length();
  if (avail_lob == 0) return (0);

  if (ref.is_being_modified()) {
    /* This should happen only for READ UNCOMMITTED transactions. */
    ut_ad(ctx->assert_read_uncommitted());
    return (0);
  }

  const uint32_t lob_version = ref.version();   // ★ 目标版本号，来自行内 ref
  ...
  z_first_page_t first(&mtr, ctx->m_index);
  first.load_x(first_page_no);

  page_type_t page_type = first.get_page_type();

  if (page_type == FIL_PAGE_TYPE_ZBLOB || page_type == FIL_PAGE_SDI_ZBLOB) {
    mtr_commit(&mtr);
    lob::zReader reader(*ctx);
    reader.fetch();
    return (reader.length());
  }
  ...
  node_loc = flst_get_first(flst, &mtr);

  while (remain > 0 && !fil_addr_is_null(node_loc)) {
    ...
    const uint32_t entry_lob_version = cur_entry.get_lob_version();

    if (entry_lob_version <= lob_version) {
      z_read_chunk(ctx->m_index, cur_entry, 0, remain, ptr, &mtr);
    } else {
      /* Cannot read the entry. Look at older versions. */
      flst_base_node_t *ver_lst = cur_entry.get_versions_list();
      old_node_loc = flst_get_first(ver_lst, &mtr);

      bool got_data = false;
      while (!fil_addr_is_null(old_node_loc)) {
        z_index_entry_t old_version(old_node, &mtr, ctx->m_index);
        const uint32_t old_lob_version = old_version.get_lob_version();

        if (old_lob_version <= lob_version) {
          z_read_chunk(ctx->m_index, old_version, 0, remain, ptr, &mtr);
          got_data = true;
          break;                      // ★ 命中第一个可见旧版本即止（版本从新到旧排）
        }
        old_node_loc = old_version.get_next();
      }

      /* For this offset, if none of the versions are
      visible, go ahead and read the latest version.  The
      DB_TRX_ID in the clustered index record can be checked
      here to verify that this is correct.*/
      if (!got_data) {
        z_read_chunk(ctx->m_index, cur_entry, 0, remain, ptr, &mtr);
      }
    }

    /* ★ 每个 chunk 一个 mtr：解压/拷贝都可能很慢，不能把整条链锁在一个 mtr 里 */
    cur_entry.reset(nullptr);
    mtr_commit(&mtr);
    mtr_start(&mtr);
    first.load_x(first_page_no);
  }
  ...
}
```

**解压：`z_read_chunk()`**——两种模式，差别只在于要不要先把整个 chunk 解出来：

```cpp
ulint z_read_chunk(dict_index_t *index, z_index_entry_t &entry, ulint offset,
                   ulint &len, byte *&buf, mtr_t *mtr) {
  const ulint data_len = entry.get_data_len();

  if (entry.get_z_page_no() == FIL_NULL || data_len == 0) {
    return (0);
  }

  const ulint zbuf_size = entry.get_zdata_len();       // 压缩后字节数
  std::unique_ptr<byte[]> zbuf(new byte[zbuf_size]);

  ulint zbytes = z_read_strm(index, entry, zbuf.get(), zbuf_size, mtr);
  ut_a(zbytes == zbuf_size);

  z_stream strm;
  strm.zalloc = nullptr;
  strm.zfree = nullptr;
  strm.opaque = nullptr;

  int ret = inflateInit(&strm);
  ut_a(ret == Z_OK);

  strm.avail_in = static_cast<uInt>(zbytes);
  strm.next_in = zbuf.get();

  ulint to_copy = 0;
  if (offset == 0 && len >= data_len) {
    /* The full chunk is needed for output. */
    strm.avail_out = static_cast<uInt>(len);
    strm.next_out = buf;

    ret = inflate(&strm, Z_FINISH);          // ★ 直接解到调用方缓冲，省一次拷贝
    ut_a(ret == Z_STREAM_END);

    to_copy = strm.total_out;

  } else {
    /* Only part of the chunk is needed. */
    byte ubuf[Z_CHUNK_SIZE];                 // ★ 128KB 栈数组（默认栈 256KB 量级）
    strm.avail_out = Z_CHUNK_SIZE;
    strm.next_out = ubuf;

    ret = inflate(&strm, Z_FINISH);
    ut_a(ret == Z_STREAM_END);

    ulint chunk_size = strm.total_out;
    ut_a(chunk_size == data_len);
    ut_a(offset < chunk_size);

    byte *ptr = ubuf + offset;
    ulint remain = chunk_size - offset;
    to_copy = (len > remain) ? remain : len;
    memcpy(buf, ptr, to_copy);
  }

  len -= to_copy;
  buf += to_copy;
  inflateEnd(&strm);

  return (to_copy);
}
```

**拼流：`z_read_strm()`**——压缩数据可能落在三类页上，按 `FIL_PAGE_NEXT` 串起来：

```cpp
ulint z_read_strm(dict_index_t *index, z_index_entry_t &entry, byte *zbuf,
                  ulint zbuf_size, mtr_t *mtr) {
  page_no_t page_no = entry.get_z_page_no();
  byte *ptr = zbuf;
  ulint remain = zbuf_size;

  while (remain > 0 && page_no != FIL_NULL) {
    buf_block_t *block = buf_page_get(
        page_id_t(dict_index_get_space(index), page_no),
        dict_table_page_size(index->table), RW_X_LATCH, UT_LOCATION_HERE, mtr);

    page_type_t ptype = block->get_page_type();
    byte *data = nullptr;
    ulint data_size = 0;
    if (ptype == FIL_PAGE_TYPE_ZLOB_FRAG) {
      frag_id_t fid = entry.get_z_frag_id();      // ★ 碎片页：按 frag_id 定位
      z_frag_page_t frag_page(block, mtr, index);
      frag_node_t node = frag_page.get_frag_node(fid);
      data = node.data_begin();
      data_size = node.payload();
    } else if (ptype == FIL_PAGE_TYPE_ZLOB_FIRST) {
      z_first_page_t first(block, mtr, index);
      data = first.begin_data_ptr();              // ★ 首页也存数据
      data_size = first.get_data_len();
    } else {
      ut_a(ptype == FIL_PAGE_TYPE_ZLOB_DATA);
      z_data_page_t data_page(block, mtr, index);
      data = data_page.begin_data_ptr();
      data_size = data_page.get_data_len();
      ut_a(data_size <= data_page.payload());
    }
    memcpy(ptr, data, data_size);
    ptr += data_size;
    ut_a(data_size <= remain);
    remain -= data_size;
    page_no = block->get_next_page_no();
  }

  ulint zbytes = (zbuf_size - remain);
  return (zbytes);
}
```

**`z_frag_page_t`：把多个小压缩 LOB 塞进同一页**

压缩 LOB 若小于一页，为它单独占一页太浪费，于是有了**碎片页**——一页切成大小不等的 fragment，多个 LOB 的碎片共存，靠 `frag_dir` 目录项寻址。

```cpp
/** Determine if the given length of data can fit into a fragment page.
@param[in]   index   the clust index into which LOB is inserted.
@param[in]   data_size  The length of data to operate.
@return true if data can fit into fragment page, false otherwise. */
bool z_frag_page_t::can_data_fit(dict_index_t *index, ulint data_size) {
  ulint max_size = max_payload(index);

  /* Look for a fragment page only if the data to be stored is less
  than a quarter of the size of the fragment page. */
  return (data_size < (max_size / 4));   // ★ 阈值：小于 1/4 页才去找碎片页
}
```

```cpp
frag_id_t z_frag_page_t::alloc_fragment(ulint size, z_frag_entry_t &entry) {
  plist_base_node_t free_lst = free_list();

  ut_ad(free_lst.get_len() > 0);

  const ulint big_free_len = get_big_free_len();   // ★ 最大空闲碎片长度
  ...
  for (plist_node_t cur = free_lst.get_first_node(); !cur.is_null();
       cur = cur.get_next_node()) {
    frag_node_t frag(cur, m_mtr);
    const ulint total_len = frag.get_total_len();
    const ulint payload = frag.payload();
    const ulint overhead = frag_node_t::overhead();

    /* Get the biggest free fragment available. */
    if (total_len != big_free_len) {   // ★ 只考虑最大那块：首次适配的变形
      continue;
    }
    ...
    if (is_last_frag(frag)) {
      /* This fragment gives space for the directory entry. */
      ulint extra = frag_node_t::SIZE_OF_PAGE_DIR_ENTRY;
      if (payload == (size + extra)) {
        exact_fit = true;
      }
    } else {
      if (payload == size) {
        exact_fit = true;
      }
    }

    if (exact_fit) {
      ulint frag_id = alloc_frag_id();
      free_lst.remove(cur);
      insert_into_frag_list(frag);
      frag.set_frag_id(frag_id);
      set_nth_dir_entry(frag_id, frag.addr());   // ★ frag_id → 目录项 → 碎片地址
      entry.update(*this);
      return (frag_id);

    } else if (payload >= (size + overhead + 1)) {
      /* Break the current fragment into two. At least 1 byte
      payload must be there in the other node. */
      split_free_frag(frag, size);
      free_lst.remove(frag.m_node);
      insert_into_frag_list(frag);
      ulint frag_id = alloc_frag_id();
      frag.set_frag_id(frag_id);
      set_nth_dir_entry(frag_id, frag.addr());
      entry.update(*this);
      return (frag_id);
    }
  }
  ...
  return (FRAG_ID_NULL);
}
```

```cpp
/** Grow the frag directory by one entry.
@return the fragment identifier that was newly added. */
ulint z_frag_page_t::alloc_dir_entry() {
  plist_base_node_t free_lst = free_list();
  plist_node_t last = free_lst.get_last_node();
  frag_node_t frag(last, m_mtr);
  ulint len = frag.payload();

  /* The last free fragment must be adjacent to the directory.
  Then only it can give space to one slot. */
  if (frag.end_ptr() != slots_end_ptr()) {
    ut_d(ut_error);
    ut_o(return (FRAG_ID_NULL));
  }

  if (len <= SIZE_OF_PAGE_DIR_ENTRY) {
    ut_d(ut_error);
    ut_o(return (FRAG_ID_NULL));
  }

  incr_n_dir_entries();
  frag.decr_length_by_2();          // ★ 目录项从"紧邻目录的空闲碎片"里借 2 字节
  return (init_last_dir_entry());
}
```

```cpp
void z_frag_page_t::dealloc_with_entry(z_first_page_t &first,
                                       mtr_t *alloc_mtr) {
  ut_ad(get_n_frags() == 0);        // ★ 页内碎片全空才摘整页
  z_frag_entry_t entry = get_frag_entry_x();
  entry.purge(first.frag_list(), first.free_frag_list());

  page_no_t top_frag_page = first.get_frag_page_no();

  if (top_frag_page == 0) {
    /* If the first page contains 0 in FIL_PAGE_PREV, then this LOB does not use
    FIL_PAGE_PREV to point to the doubly-linked list of fragment pages.  In
    this case, don't touch FIL_PAGE_PREV. */
  } else {
    page_no_t next_frag_page = get_next_page_no();
    page_no_t prev_frag_page = get_prev_page_no();

    if (top_frag_page == get_page_no()) {
      ut_ad(prev_frag_page == FIL_NULL);
      first.set_frag_page_no(alloc_mtr, next_frag_page);
    } else {
      ut_ad(prev_frag_page != FIL_NULL);
    }

    /* 碎片页用 FIL_PAGE_NEXT / FIL_PAGE_PREV 串成双向链表 */
    if (next_frag_page != FIL_NULL) {
      z_frag_page_t zfp_next(alloc_mtr, m_index);
      zfp_next.load_x(next_frag_page);
      zfp_next.set_page_prev(prev_frag_page);
    }

    if (prev_frag_page != FIL_NULL) {
      z_frag_page_t zfp_prev(alloc_mtr, m_index);
      zfp_prev.load_x(prev_frag_page);
      zfp_prev.set_page_next(next_frag_page);
    }
  }

  btr_page_free_low(m_index, m_block, ULINT_UNDEFINED, alloc_mtr);
  m_block = nullptr;
}
```

**压缩 LOB 的"部分更新"其实要重压整个 chunk**——这是它与未压缩 `replace_inline` 最本质的差别：

```cpp
static dberr_t z_replace(InsertContext &ctx, trx_t *trx, dict_index_t *index,
                         ref_t ref, z_first_page_t &first_page, ulint offset,
                         ulint len, byte *buf) {
  ...
  ulint yet_to_skip = offset;
  node_loc = z_find_offset(index, node_loc, yet_to_skip, mtr);  // 定位到 chunk
  ...
  std::unique_ptr<byte[]> tmp(new (std::nothrow) byte[Z_CHUNK_SIZE]);

  byte *chunk = tmp.get();
  ...
  while (replace_len > 0 && !fil_addr_is_null(node_loc)) {
    cur_entry.load_x(node_loc);

    ulint size = cur_entry.get_data_len();
    ulint avail = size - yet_to_skip;

    if (yet_to_skip > 0 || replace_len < avail) {
      /* Only partial chunk is to be replaced. Read old data. */
      ulint read_len = size;
      ptr = chunk;

      /* ★ 先把整个 chunk 解压出来 —— 压缩流不支持随机改字节 */
      ulint len1 = z_read_chunk(index, cur_entry, 0, read_len, ptr, mtr);
      ...
      memcpy(ptr, from_ptr, can_replace);   // 在解压后的明文上覆盖

      /* Chunk now contains new data to be inserted. */
      ret = z_insert_chunk(index, first_page, trx, chunk, len1, &new_entry, mtr,
                           false);          // ★ 整块重新压缩 + 新 index entry
      ...
      cur_entry.insert_after(base_node, new_entry);
      cur_entry.remove(base_node);          // 旧 entry 出主链
      new_entry.set_old_version(cur_entry); // 旧 entry 进 versions 链
      new_entry.set_lob_version(lob_version);
      yet_to_skip = 0;
    } else {
      /* Full chunk is to be replaced. No need to read old data. */
      ret = z_insert_chunk(index, first_page, trx, from_ptr, size, &new_entry,
                           mtr, false);
      ...
    }
    ...
  }
}
```

> ★ 结论：**压缩 LOB 的 partial update 粒度是 chunk（最大 128KB），不是字节**。改 10 个字节也要解压 + 重压整个 chunk；它省掉的是"重写整个 LOB"，而不是"重写整个 chunk"。未压缩路径（`replace_inline`）才是真正的**原地字节覆盖**。这解释了为什么 `WL#11328` 的收益在压缩表上明显更低。

---

## 核心调用栈

**首次写入（INSERT / 全量重写）**
```
ha_innobase::write_row → row_ins_clust_index_entry_low
 → dtuple_convert_big_rec (data0data.cc:423)          挑列外置，行内留 20B（或 768+20）
 → btr_store_big_rec_extern_fields (lob0lob.cc:410)   ★ 唯一入口，按压缩/部分更新分叉
     ├─ 未压缩 → lob::insert (lob0impl.cc:929)
     │      ├─ first_page_t::alloc + write
     │      ├─ alloc_index_entry → index_entry_t v1
     │      └─ while(remaining) data_page_t::alloc + write + 新 entry
     ├─ 压缩 >128KB → lob::z_insert → z_insert_chunk（每 chunk 一条 zlib 流）
     ├─ 压缩 ≤128KB → zInserter（单 zlib 流，旧格式）
     └─ SDI → Inserter::write (lob0ins.cc:105)（无 LOB index，旧式页链）
 → row_ins_clust_index_entry_low 写聚簇索引记录
```

**部分更新写**
```
ha_innobase::update_row → calc_row_difference (ha_innodb.cc:9808)
 → row_upd (row0umod.cc:160) → btr_cur_pessimistic_update (row0upd.cc:2943)
 → lob::btr_store_big_rec_extern_fields (lob0lob.cc:410)
     → lob::update (lob0update.cc:96)
         → small? replace_inline (:501) : replace (:268)
             → first_page_t::replace (lob0first.cc:60) / data_page_t::replace (lob0pages.cc:59)
             → alloc_index_entry + set_old_version (lob0update.cc:355-381)
     → blobref.set_offset(lob_version, mtr) (:160)
 → trx_undo_report_blob_update (trx0rec.cc:1000)
```

**压缩 LOB 部分更新**
```
btr_store_big_rec_extern_fields → lob::z_update (zlob0update.cc:80)
 → first_page_t::incr_lob_version
 → for each Binary_diff → z_replace (zlob0update.cc:177)
     → z_find_offset (:136)                 定位 chunk
     → z_read_chunk (zlob0read.cc:192)      解压整个 chunk
     → memcpy 覆盖明文
     → z_insert_chunk (lob0impl.cc:327)     重压 + 新 index entry
     → cur_entry.remove + new_entry.set_old_version
```

**MVCC 读旧版本**
```
row_sel_build_prev_vers_for_mysql (row0sel.cc:3071)
 → row_vers_build_for_consistent_read (row0vers.cc:1258)
 → trx_undo_prev_version_build (trx0rec.cc:2469)
 → trx_undo_update_rec_get_update (trx0rec.cc:1740)
 → trx_undo_read_blob_update (trx0rec.cc:904)
row_sel_store_mysql_field (row0sel.cc:2725)
 → btr_rec_copy_externally_stored_field (:2784) → lob::read (lob0impl.cc:1074)
 → lob_undo->apply (:2818) → undo_data_t::apply (lob0undo.cc:41)
```

**purge 回收**
```
row_purge_record_func (row0purge.cc:1096)
 → lob::purge (lob0purge.cc:414)
     → ok_to_free? first_page.make_empty() + add_lob_page (:505-545)
     → 否则遍历 versions 链 → can_be_purged (lob0index.h:178) → purge_version (lob0index.cc:111)
     → first page 延迟到 purge batch 末尾 (trx0purge.cc:2561)
```

**回滚**
```
row_undo_mod (row0umod.cc:1272)
 → row_undo_mod_parse_undo_rec (:1202) → trx_undo_update_rec_get_update (trx0rec.cc:1740, lob_undo=nullptr)
 → row_undo_mod_clust_low (row0umod.cc:84) → btr_cur_pessimistic_update (btr0cur.cc:3942)
 → lob::free_updated_extern_fields (lob0lob.cc:957) → lob::purge (lob0lob.cc:1009)
 → rollback (lob0purge.cc:65)
     ├─ 有 diff → rollback_from_undolog (:73) → apply_undolog (lob0update.cc:600)
     └─ 无 diff → make_old_version_current (lob0index.cc:47)
```

---

## Misc

### ★★★ 真名勘误

| 常见说法 | 8.0.39 实际 |
|---|---|
| `LOB_HDR_PART_LEN` / `LOB_HDR_NEXT_PAGE_NO` / `LOB_HDR_SIZE` 是 first page 的字段 | **不是**。它们在 `lob0lob.h:141-148`，是**旧式无索引 BLOB 页**的 8 字节页头。新格式 first page 用 `first_page_t::OFFSET_*` |
| `LOB_HDR_TRX_ID` | **生产代码不存在**，只在 `unittest/gunit/innodb/lob/lob0int.h:41` |
| `LOB_PAGE_DATA` 是一个常量 | **4 个同名不同值**：first=96 / data=49 / node=39 / ZLOB=38 |
| `LOB_PAGE_TRAILER_DATA_LEN` | **不存在**（grep 0 命中）。只有 `LOB_PAGE_TRAILER_LEN = FIL_PAGE_DATA_END = 8` |
| ref 偏移 12 处是 4 字节长度 | 12 号字节是**标志字节**（`owner 128` / `inherited 64` / `being_modified 32`），真实长度在**字节 16–19** |
| `BTR_EXTERN_OFFSET` 与版本号是两个字段 | **同一位置**，`BTR_EXTERN_VERSION == BTR_EXTERN_OFFSET == 8` |
| `node_page_t` 在 `lob0index.h` | 在 **`lob0impl.h:495`**；`lob0index.h` 只有 `index_entry_mem_t` / `index_entry_t` |
| `lob0zip.cc` | **不存在**（该目录无此文件）。`zInserter` 在 `zlob0ins.cc`，`zReader` 在 `lob0lob.cc:157-275` |
| `LOB_DIFF` / `MLOG_LOB` 常量 | **不存在**。是 `Lob_diff` 结构体 / `Lob_diff_vector` / `upd_field_t::lob_diffs` |
| `insert_version()` / `get_version()` | **不存在**。真名 `add_version()` / `set_old_version()` / `get_lob_version()` / `move_version_base_node()` / `make_old_version_current()` |
| `lob::Purge_context` | **不存在**（grep 0）。上下文类是 **`DeleteContext`** |
| 回滚实现在 `lob0undo.cc` | `lob0undo.cc` 只有 `undo_data_t::apply()`（**读路径**用，改内存不改盘）。磁盘回滚在 **`lob0purge.cc`** 的 `rollback()` / `z_rollback()` |
| `Reader` 按 `lob_version` 挑版本 | `Reader` 只服务**老式无索引 BLOB 页**，`FIL_PAGE_TYPE_BLOB`，**没有多版本概念**。版本化读在 **`lob::read()`**（`lob0impl.cc:1067`） |
| `btr_free_externally_stored_field()` | **函数在 8.0.39 不存在**，只剩 2 处陈旧注释。真身是 `free_externally_stored_fields()` → `lob::purge()` → `Deleter::destroy()` |
| `trx_rollback_or_clean_all_recovered()` | 真名 **`trx_rollback_or_clean_recovered`**（`trx0roll.cc:712`）；带 `_all_` 的只在陈旧注释里 |
| "WL#11328" | 源码里**没有**这个编号（grep `11328` 命中 0），模块的自我描述是 "small change" |
| `btr_copy_externally_stored_field` 是普通函数 | 是 **`static inline` 宏包装**（带 `UT_LOCATION_HERE`），真身是 `..._func` |

### 常量速查

| 常量 | 值 | 位置 | 含义 |
|------|-----|------|------|
| `ref_t::LOB_SMALL_CHANGE_THRESHOLD` | **100** | `lob0lob.h:210` | ≤此值为小改动（undo 记 diff + 原地改） |
| `lob::MAX_PARTIAL_UPDATE_LIMIT` | 1000 | `lob0util.h:40` | **死常量，全库无引用**（未实现"部分更新次数上限"） |
| `ref_t::LOB_BIG_THRESHOLD_SIZE` | 2 | `lob0lob.h:203` | **无引用**；`is_big()` 被硬编码 `return true` |
| `first_page_t::node_count()` | 10 | `lob0first.h:431` | first page 固定 index entry 数 |
| `index_entry_t::SIZE` | 60 | `lob0index.h:106` | |
| `BTR_EXTERN_FIELD_REF_SIZE` | 20 | `btr0types.h:66` | 行内 ref 大小 |
| `TRX_UNDO_MODIFY_BLOB` | 64 (bit6) | `trx0rec.h:317` | undo 支持 BLOB 部分更新格式（8.0 无条件置位） |
| `TRX_UNDO_UPD_EXTERN` | 128 (bit7) | `trx0rec.h:320` | undo 涉及外部列 |

### 易混淆点

| 对比 | 说明 |
|------|------|
| **`BTR_EXTERN_OFFSET` vs `BTR_EXTERN_VERSION`** | 同一个 4 字节字段的两种叫法。对普通 BLOB 它是"页内偏移"，对 LOB 它是"版本号" |
| **purge 的 `can_be_purged` vs rollback 的 `can_rollback`** | 前者比 `trx_id_modifier`（修改者），后者比 `trx_id`（创建者）+ `undo_no >=` |
| **`lob::purge` 既是 purge 也是 rollback** | 靠 `DeleteContext::m_rollback` 分派（`lob0purge.cc:500-503`） |
| **first page 谁来释放** | 只能由 `trx0purge.cc:2561` 在 purge batch 末尾统一释放，`index_entry_t::purge()` 显式跳过它 |
| **回滚不回退 lob_version** | 版本号单调不回退，靠 versions 链恢复 |
| **阈值 100 只在正向判定一次** | 回滚时不再计算字节数，只看 undo 里有没有 diff 向量 |

---

## 参考


### 社区文章 / 博客
- 阿里内核月报：*[MySQL · 源码分析 · innodb-BLOB 演进与实现（张云乾/yunqian）](http://mysql.taobao.org/monthly/2022/09/01/)* —— 对源码与理论介绍非常详细，建议多遍读
- 阿里内核月报：*[MySQL · 源码分析 · BLOB 字段 UPDATE 流程分析（zheyu）](http://mysql.taobao.org/monthly/2021/10/03/)*
- [INNODB_BLOB — whoiami](https://whoiami.github.io/INNODB_BLOB)
- [MySQL 8.0 Reference Manual → The BLOB and TEXT Types](https://dev.mysql.com/doc/refman/8.4/en/blob.html)
- 内部文档：[《InnoDB 外部存储页》](https://iwiki.woa.com/p/1674338918#第二部分-外部存储页)

### 相关主题
- 本篇只讲**外置之后怎么存**；"什么时候外置、类型本身多长、写入如何截断"见 [`server/datatype/blob.md`](../../server/datatype/blob.md) 与 [`server/field.md`](../../server/field.md)
- 行内外置列标志（`dfield_t::ext`、20B BLOB ref）见 [`record.md`](record.md)
- 溢出页在 btr 中的交互、LOB 与 purge 见 [`../btr.md`](../../index/btr.md) 与 [`../undo_log.md`](../undo_log.md)
