# TempTable 存储引擎内部实现深度解析

> **本篇与 [`07_temptable.md`](07_temptable.md) 的分工**（先看这个，否则会找错地方）：
>
> | | 讲什么 | 源码范围 |
> |---|---|---|
> | [`07_temptable.md`](07_temptable.md) | **跨层载体**：server 为什么用"表"做物化、`create_tmp_table` 的字段/键设计、RAM→mmap→InnoDB 降级链、error=135、`create_ondisk_from_heap`、各算子怎么用 | `sql/sql_tmp_table.cc` / `sql/iterators/` |
> | **本篇** | **引擎自身**：`storage/temptable/` 全部 9771 行源码——数据怎么在内存里摆、**mmap 中间层**、索引怎么建、表对象存在哪、并发怎么分片、handler 契约怎么实现 | `storage/temptable/{src,include}` |
>
> 一句话：**07 讲"临时表这套抽象怎么被用起来"，本篇讲"TempTable 这个存储引擎自己怎么实现"**。两篇合起来才是完整闭环。
>
> ★ **关于 mmap**：见本篇「二·补」专章——`fetch()` 的 `O_TMPFILE`/`UNLINK_FILE` + `my_fallocator(0xa)` + `MAP_SHARED` + 立即 `my_close` 全链路、`Source` 如何写进 `Header` 第一个 `uintptr_t`、两级配额状态机与水位回落、PFS 双 key、`Created_tmp_disk_tables` 为何不统计 mmap、与真·落盘 InnoDB 的本质区别。
>
> 基于本仓库 MySQL **8.0.39** 源码实测。设计动机以 Oracle 官方 **WL#8117《Compact In-Memory Temporary Tables》** 为一手依据（该 WL 早于当前实现，两者的差异会逐处指出）。

## 目录

- [一、奠基设计：WL#8117 与引擎全景](#一奠基设计wl8117-与引擎全景)
- [二、物理内存层：Storage / Block / Chunk / Header / Allocator](#二物理内存层storage--block--chunk--header--allocator)
- [二·补 ★ mmap 中间层：TempTable 与 mmap 的真实关系](#二补-mmap-中间层temptable-与-mmap-的真实关系)（含三个 mysys 函数完整源码、131073 次 syscall 的定量代价、页级语义、MTR 实证、故障模式）
- [三、数据表示层：Cell / Column / Row / Indexed_cells](#三数据表示层cell--column--row--indexed_cells)
- [四、索引与游标：三种 Index、Cell_calculator、Cursor](#四索引与游标三种-indexcell_calculatorcursor)
- [五、表对象与并发：分片 KV 存储、lock-free 池、handler 契约](#五表对象与并发分片-kv-存储lock-free-池handler-契约)
- [五·补 ★ 本机制里的工程实现技法](#五补-本机制里的工程实现技法)
- [六、完整调用栈与对象生命周期](#六完整调用栈与对象生命周期)
- [七、可观测性](#七可观测性)
- [八、Misc：易误解点、已知限制、历史问题](#八misc易误解点已知限制历史问题)
- [参考](#参考)

---

## 一、奠基设计：WL#8117 与引擎全景

### 1.1 要解决的那个具体问题

WL#8117 的目标一句话：

> *"have a MEMORY-like engine that supports variable length columns in an efficient way — that is, if a VARCHAR(100) column contains 'abcd' it must be stored in about 4 bytes, not about 100 bytes."*

这解释了整个引擎几乎所有设计选择的源头。MEMORY（HEAP）引擎把 `VARCHAR(100)` 在内存里补成定长 `CHAR(100)` 存储（见 [`07_temptable.md`](07_temptable.md) 的引擎对比），代价是空间放大、且完全不支持 BLOB/TEXT。TempTable 的核心创新就是**把一行从"定长字节块"改成"一组 Cell 视图 + 一处紧凑自持缓冲"**。

WL 原文的功能需求清单（这是判断"某行为是不是设计意图"的权威依据）：

| WL#8117 需求 | 8.0.39 的落点 |
|---|---|
| 变长 VARCHAR 存储 | `Cell` + `Row::copy_to_own_memory()` |
| 能按插入顺序读取 | `Storage` 分页双向链表 + `Storage::Iterator` |
| 唯一索引 | `Hash_unique` / `Tree`(`m_allow_duplicates=false`) |
| **O(1) 查找索引（hash）** | `Hash_unique` / `Hash_duplicates`，`unordered_(multi)set` |
| **有序索引（tree），O(log N)** | `Tree`，`std::multiset` |
| hash/tree 都要有 unique 与 non-unique 两档 | 三个派生类 |
| 支持改变行大小的 UPDATE | `Row::swap()`（但**索引列变化被禁止**，见 4.5） |
| **一个 inserter + 多个插入序 reader，互不打搅、新插入不失效游标** | `Storage` 不搬移元素 + `ELEMENT_DELETED` 位 + 侵入式页链 |
| `position()` 必须稳定，之后可 `rnd_pos()` 续扫 | `ref` 直接存 `Storage::Element*` 虚拟地址 |
| 比较遵守列 collation，UTF8 开销与 Latin1 相当 | `Cell_calculator` 直接调 `CHARSET_INFO::coll->strnncollsp` |
| 配置变量要可诊断 | `memory/temptable/physical_ram` / `physical_disk` 两个 PFS key |
| **不需要 rollback，出错整表丢弃** | 唯一的局部回滚是 `m_insert_undo`（多索引插入的原子性） |
| 不额外限制索引列数 / 数据长度 | `max_supported_key_length()` 返回 `UINT_MAX` |

WL 的性能 hints 也直接塑造了实现：

> *"The most frequent usage pattern is sequential insert and sequential read (rnd_next()). This must be very efficient."*
> *"There should be no index overhead unless an index is explicitly created."*
> *"Storage space should be allocated in large chunks within which rows are stored in a compact way."*
> *"Quick truncate."*

⇒ 于是有了 **64 KiB 页 + bump allocator + 指数增长块 + 无索引时不建任何 Index 对象** 这一整套。

### 1.2 WL 定义的五个术语（源码类名与之完全对应）

WL 特意用 ASCII 图定义了术语，因为"周边代码里同一个东西有不同叫法"：

```
Row     = 表的水平切片（= record）
Column  = 表的垂直切片（= field）
Cell    = Row ∩ Column（= field / value）
Index   = 覆盖一或多个 Column 的复合结构（= key）
Indexed cell = 被某个 Index 覆盖的 Cell（= key / subkey / key part / key segment）
```

源码里的类就是 `Row` / `Column` / `Cell` / `Index` / `Indexed_cells` / `Indexed_column`——**术语表与类名一一对应**，读代码前先记住这组定义能省很多事。

### 1.3 WL 原始设计 vs 8.0.39 实现（重要差异）

WL#8117 写于 2016 年，当时的 allocator 布局是**每块 3 个 4 字节字段、每 chunk 4 字节 offset**：

```
WL 原文：
bytes [0,3]   block size
bytes [4,7]   number of used chunks
bytes [8,11]  first pristine offset (初值 12)
bytes [12..)  chunks: [0..3] chunk offset | [4..) user data
```

8.0.39（2019 年重构，`header.h` / `chunk.h` 版权头均为 2019）改成了**按 CPU 字长对齐的 4 个 `uintptr_t`**：

```
8.0.39：
Header::SIZE = 4 * sizeof(uintptr_t) = 32 B (64 位)
  [0..7]   Source（RAM / MMAP_FILE）
  [8..15]  block size
  [16..23] number of used chunks
  [24..31] first pristine offset（初值 32）
Chunk:
  [0..7]   uintptr_t offset（chunk 相对块首的偏移）
  [8..)    user data
```

差异的动机写在 `header.h` 的类注释里：**用 `uintptr_t` 让整个元数据区天然按 CPU 字长对齐**，"on architectures which do not support unaligned-memory-access (e.g. SPARC)" 不会 trap；同时单 chunk 开销从 4 B 变成 8 B，换来 64 位偏移与对齐安全。

WL 时期还**没有** `temptable_max_mmap` / `temptable_use_mmap`（8.0.23 引入）、分片 KV 存储和 lock-free shared block pool 这三块。WL 只提了 `temptable_max_ram` 与"overflow to disk"，并明确写了两条至今仍成立的语义：

> *"No data is ever moved between the RAM and temp disk files, or inside the RAM or between temp disk files."*
> *"If some of the rows of a table are written to disk and later space in RAM becomes available again and new data is being added to the table, then it is possible that this new data is stored in the RAM."*

即 **mmap 不是"把内存行搬到磁盘"，而是"新块改从 mmap 文件取"**，且水位回落会退回 RAM。这两条是理解多级降级链的关键，[`07_temptable.md`](07_temptable.md) 的"水位回落"一节有源码实现。

WL 还写了一句今天已经过时的文档待办：*"--tmp-table-size and --max-heap-table-size have no effect on tables created in the new engine"*——8.0.28 起 `tmp_table_size` **重新生效**（成为每表上限，见 `TableResourceMonitor`），只有 `max_heap_table_size` 仍不生效。这是版本间的语义变化，容易被旧资料误导。

### 1.4 引擎对象全景图

```
进程级（plugin.cc 注册 handlerton，DB_TYPE_TEMPTABLE，强制内置 MANDATORY）
  │
  ├─ kv_store_shard : Sharded_key_value_store<16384>       ← 按 thd_thread_id 位与分片
  │     └─ Key_value_store : unordered_map<string, Table>  ← 表名 → Table 本体（带 shared_timed_mutex）
  │
  └─ shared_block_pool : Lock_free_shared_block_pool<16384> ← 每 THD 一个可复用 Block 槽
        └─ Block（L1 cache line 对齐，避免 false sharing）

每个 THD / 每个 Handler
  Handler（继承 ::handler）
    ├─ m_opened_table : Table*        （裸指针，指向 KV store 里的 value）
    ├─ m_shared_block : Block*        （裸指针，指向池里的槽）
    ├─ m_rnd_iterator : Storage::Iterator   ← 插入序扫描
    └─ m_index_cursor : Cursor              ← 索引扫描（与上者互斥）

Table（KV store 的 value，不可拷贝）
  ├─ TableResourceMonitor   per-table 上限（tmp_table_size）
  ├─ Allocator<uint8_t>     ──── 所有动态内存的唯一出口
  │     ├─ AllocatorState（shared_ptr，含 current_block + number_of_blocks）
  │     └─ m_shared_block（借用池里的 Block）
  ├─ Storage m_rows         ← 64 KiB 页链，元素是 record[0] 副本 或 Row 对象
  ├─ Columns m_columns      ← 每列 16 B 描述符（偏移/NULL 位/长度字节）
  ├─ vector<Index_entry> m_index_entries  ← 三种 Index 之一
  └─ vector<Cursor> m_insert_undo         ← 多索引插入的回滚栈
```

**分层**（自上而下，每层只依赖下一层）：

```
handler 接口层    Handler（sql 契约、两套游标、能力函数）
      ↓
表逻辑层          Table / Index / Cursor / Row / Cell / Column
      ↓
容器层            Storage（分页 deque）/ Indexed_cells（键解释）
      ↓
分配器层          Allocator / AllocatorState / Allocation_scheme（两个策略）
      ↓
物理块层          Block（bump）/ Header（元数据）/ Chunk（offset）
      ↓
OS 接口层         Memory<RAM>（malloc / NUMA）/ Memory<MMAP_FILE>（mmap / fallocate）
```

### 1.4 ★ 设计思想与权衡：放弃了什么、代价在哪、什么时候失效

> 模板 ⑤ 要求：至少一组"本来可以那样做，但没有"的对比，且代价要落到具体后果与退化阈值。WL#8117 的需求清单其实是一连串**互斥目标的取舍结果**。

| # | 本来可以那样做 | 实际选择 | 为什么放弃 | 代价 / 失效场景与退化阈值 |
|---|---|---|---|---|
| 1 | 继续用 MEMORY 的行格式，只把 BLOB 单独存外置区 | 全部行改成 `Cell[]` + 紧凑自持缓冲 | 外置区要引入行内指针 + 生命周期管理，且定长行的空间放大问题（WL 立项动机）没解决 | 变长表每行**多一次 `Allocator::allocate(8+16N+ΣL)` 与一次 memcpy**；列数越多 `16 B × N` 的固定开销占比越高——窄列多列的表反而可能比 MEMORY 更费内存 |
| 2 | 索引项存键的完整副本（像 InnoDB 二级索引） | `Indexed_cells` 只存 16 B 解释器，指向 Storage 元素 / Row / 输入 key buffer | 纯内存引擎无需跨页定位，键副本纯属浪费 | **索引项与行共生命周期**：行一删，所有指向它的 `Indexed_cells` 必须立刻从每个索引摘除；这正是 `Table::indexes_remove()` 要在 `[first, after_last)` 里按 `Cursor::row()` 指针身份找出被删行、找不到就返回 `TABLE_CORRUPT` 的原因 |
| 3 | 用 B+ 树做有序索引 | `std::multiset`（红黑树） | 无 buffer pool / 页 IO 抽象，索引项是轻量解释器而非定长键槽，B+ 树的页内二分与前缀压缩都不必要 | 范围查询是 O(log N + 命中数) 但**缓存局部性差**（节点分散在 64 KiB 页里）；`tmp_table_size` 把表限制在中等规模是这套选择成立的前提，表一大就靠 mmap/InnoDB 兜底 |
| 4 | hash 冲突用开放寻址 | `std::unordered_(multi)set` 桶链 | 标准库现成、支持删除 | **扩容是 O(N) 全量 rehash 且峰值内存翻倍**（对比 MEMORY 的线性哈希一次只分裂一个桶）；这也是为什么需要 `tmp_table_size` 每表上限防止单表膨胀 |
| 5 | 每次 `free` 就归还 OS | bump allocator + 只回收最右端 chunk | 减少 syscall、分配 O(1) | **中间 chunk 释放后内存闲置**，直到整块 `number_of_used_chunks == 0` 才重置 offset；高删改负载下表现为"行数降了但 RSS 不降"。块按 1→2→…→512 MiB 指数增长，单个大块可能长期钉住数百 MiB |
| 6 | 表对象放 `unordered_map` 单锁 | 16384 分片 + `shared_timed_mutex` | 降低并发连接间锁碰撞 | **分片不是无锁**：位与映射非双射，两个 THD 撞槽仍串行化；`thd_thread_id` 是连接 ID 不是 OS 线程 ID |
| 7 | 支持索引列的 UPDATE（WL#8117 需求清单原本明确要求） | Bug#27978968 后**整体移除索引更新支持**，遇索引列变化直接 `UNSUPPORTED` | 变长行 + 多索引的增量维护会损坏表；当时已是死代码 | 用户侧在 8.0.22/8.0.23 遇到 `ERROR 1178 doesn't support update of indexes`（Bug#102468，8.0.26 修）；**设计文档与最终实现不一致**，这是 WL 里最需要注意的一处落差 |
| 8 | 出错时做 rollback（WL 需求里明确写了"不需要回滚，整表丢弃"） | 保留一个局部例外：`m_insert_undo` | 多索引插入第 k 个失败时，前 k-1 个已成功插入必须撤销，否则索引与行不一致 | 只在**多索引**时记录（单索引无前置成功插入）；`reserve(number_of_indexes)` 在构造期完成，避免回滚路径自身分配失败 |

**三条简化假设的失效点**（模板要求的"退化阈值"）：

1. **"表规模中等"**：全定长快路径要求 `rec_buff_length < 65520`（`number_of_elements_per_page() > 0`），否则建表直接 `TOO_BIG_ROW`；有一列 VARCHAR/BLOB/JSON/GEOMETRY 整表退化为 `Row` 对象 + 每列深拷贝。
2. **"配额够用且块能放下"**：判定粒度是整块，配额还剩几百 MiB 也可能因放不下一个 512 MiB 块而抛 135 → 降级 InnoDB；`tmp_table_size`（8.0.28 起每表上限）与 `temptable_max_ram`/`max_mmap`（全局池）是两级不同语义。
3. **"纯内存、不需要持久性"**：mmap 中间层引入后，`tmpdir` 的 IOPS / 脏页回写 / ENOSPC 都成为查询延迟与失败来源；`Created_tmp_disk_tables` 不统计 mmap，监控口径失效。

### 1.5 源码规模与本篇覆盖范围

| 文件 | 行数 | 主题 |
|---|---|---|
| `src/handler.cc` | 1051 | handler 契约、表生命周期、游标、能力函数 |
| `include/temptable/storage.h` | 749 | 分页容器 |
| `include/temptable/allocator.h` | 710 | 分配器 + 两个策略 + 全局配额 |
| `include/temptable/handler.h` | 589 | Handler 类声明 |
| `include/temptable/row.h` | 569 | Row 两种状态 + 官方字节布局文档 |
| `include/temptable/block.h` | 458 | bump allocation |
| `include/temptable/column.h` | 449 | 列描述符、record[0] 解析 |
| `src/table.cc` | 400 | 增删改、索引维护、undo |
| `include/temptable/lock_free_type.h` | 321 | 无锁类型选择的模板元编程 |
| `include/temptable/indexed_cells.h` | 319 | 键解释 |
| `src/index.cc` | 294 | 三种索引实现 |
| `include/temptable/cell_calculator.h` | 291 | 比较与 hash |
| `include/temptable/table.h` | 275 | Table 类 |
| `include/temptable/cursor.h` | 263 | 游标类型擦除 |
| `include/temptable/header.h` | 261 | 块元数据 |
| `include/temptable/index.h` | 257 | Index 抽象基类 |
| `include/temptable/memutils.h` | 246 | RAM / MMAP 分配 |
| 其余 17 个文件 | ~1900 | KV store、lock-free 池、Chunk、Cell、容器、PFS、插件 |
| **合计** | **9771** | |

---

## 二、物理内存层：Storage / Block / Chunk / Header / Allocator

> 这一层回答：**一次 `allocate(n)` 到底向 OS 要了多少字节、这些字节怎么摆、释放时怎么找回块首地址**。核心手法是「bump allocation + 自描述元数据」，属于经典的 arena/region allocator（也叫 monotonic allocator）：分配只推进一个指针，释放只在右端回退。

### 2.1 Header：块首 32 字节的自描述元数据

`Header` **不是独立堆对象**，而是对块内存前 32 字节的类型化视图；它只有一个成员 `uint8_t *m_offset`，指向 `malloc`/`mmap` 返回的块首地址。

```cpp
/* include/temptable/include/temptable/header.h */
/** Header is an abstraction with the purpose of holding and maintaining
 * the Block metadata.
 *
 * Block metadata has the following structure:
 * - N bytes for the block type which indicates where the block
 *   memory was allocated from.
 * - N bytes for the block size (set at block creation and never changed later).
 * - N bytes for the number of used/allocated chunks from this block ...
 * - N bytes for the offset of the first byte relative to the block start that
 *   is free and can be used by the next allocation request
 *   (set to 4 * N at block creation). We call this first pristine offset.
 *
 * That implies Chunks occupy the following range in memory:
 * - bytes [4 * N, block size) a sequence of chunks appended to each other.
 *
 * 1st byte of [0, N) region is an actual pointer returned by memory
 * allocation functions (e.g. malloc/new/mmap/etc.). Given that we are working
 * with contiguous memory, storing that byte (offset) is just enough ...
 */
class Header {
  using metadata_type = uintptr_t;
  static constexpr size_t SIZE = 4 * sizeof(Header::metadata_type);
```

四个字段的布局与初始化：

```cpp
inline Header::Header(uint8_t *block_memory, Source block_memory_type,
                      size_t block_size) noexcept : Header(block_memory) {
  *block_memory_type_ptr(m_offset) =
      static_cast<Header::metadata_type>(block_memory_type);
  *block_size_ptr(m_offset) = block_size;
  *block_number_of_used_chunks_ptr(m_offset) = 0;
  *block_first_pristine_offset_ptr(m_offset) = Header::SIZE;
}
inline Header::metadata_type *Header::block_size_ptr(uint8_t *block) {
  return reinterpret_cast<Header::metadata_type *>(
      block + 1 * sizeof(Header::metadata_type));
}
```

`Source` 枚举（`memutils.h`）：`MMAP_FILE = 0`、`RAM = 1`。选 `uintptr_t` 而非 `uint32_t` 的理由写在 `header.h` 类注释里：让元数据区按 CPU 字长对齐，避免在不支持非对齐访问的架构（SPARC）上 trap。

**为什么需要它**：`Allocator::deallocate(T*)` 只拿到用户数据指针，却能靠 `Block(Chunk(chunk_data))` 就地重建出完整块视图（含 `block_size()` / `type()` / `number_of_used_chunks()`）——因此 `AllocatorState` **不需要保存所有已分配块的列表**，这是后面所有设计的支点。

### 2.2 Chunk：只存 8 字节 offset，不存长度

```cpp
/* include/temptable/include/temptable/chunk.h */
/** Chunk is an abstraction with the purpose of representing a smallest logical
 * memory-unit within the Block. ...
 * Chunk structure is:
 * - bytes [0, 7]: 8 bytes that designate the relative offset of the chunk from
 *   the start of the belonging block. This is used in order to be able to
 *   deduce the block start from a given chunk.
 * - bytes [8, chunk size): actual user data, pointer to this is returned to the
 *   user after a successful allocation request.
 *
 * As it can be seen, Chunk doesn't hold almost any information (e.g. its size)
 * but merely an offset relative to the Block address it belongs to. That's
 * what it enables Block to implement allocations and deallocations in
 * constant-time.
 */
struct Chunk {
  using metadata_type = uintptr_t;
  static constexpr size_t METADATA_SIZE = sizeof(Chunk::metadata_type);  // 8
  ...
};

inline Chunk::Chunk(void *data) noexcept
    : m_offset(reinterpret_cast<uint8_t *>(data) -
               sizeof(Chunk::metadata_type)) {           // data - 8 反推元数据地址
  assert(reinterpret_cast<Chunk::metadata_type>(m_offset) %
             alignof(Chunk::metadata_type) == 0);
}
inline uint8_t *Chunk::block() const { return m_offset - offset(); }
inline size_t Chunk::offset() const {
  return static_cast<size_t>(*chunk_offset_ptr(m_offset));
}
inline uint8_t *Chunk::data() const { return chunk_data_ptr(m_offset); }
inline size_t Chunk::size_hint(size_t n_bytes) {
  return Chunk::METADATA_SIZE + n_bytes;
}
```

**Chunk 不存长度**：长度由释放方提供——`Allocator::deallocate(T*, n_elements)` 用 `n_elements*sizeof(T)`，`Row::~Row` 用 `buf_length()`（自持缓冲区头部那个 `size_t`）。存 offset 的唯一目的是 `Chunk::block() = m_offset - offset()` 能 **O(1) 反推块首地址**：

```cpp
/* block.h —— 从任意用户指针重建 Block 视图 */
inline Block::Block(Chunk chunk) noexcept : Header(chunk.block()) {
  assert(!is_empty());
}
```

### 2.3 Block：bump allocation 与"只在最右侧回收"

`Block` **自己没有任何数据成员**（`class Block : private Header`），`sizeof(Block) == sizeof(void*) == 8`，是**可平凡拷贝的轻量句柄**而非 non-copyable 对象。移动/拷贝都是浅拷贝 8 字节指针；`Block::destroy()` 末尾调 `Header::reset()` 把被销毁对象置空，从而不会 double free。

> **这段在做什么**：`allocate` 在 `first_pristine_offset` 处写一个 8 字节 offset，把紧随其后的数据区返回给用户，并把 offset 推进 `8 + align_up(n,8)`；`deallocate` 只递减 chunk 计数，仅当释放的是最右端 chunk 时才回退 offset。

```cpp
/* include/temptable/include/temptable/block.h */
inline Chunk Block::allocate(size_t chunk_size) noexcept {
  assert(!is_empty());
  assert(can_accommodate(chunk_size));
  const size_t chunk_size_aligned = Block::aligned_size(chunk_size);
  /* Remove the "no access" flag we set on this memory during block
   * creation. Relax it to report read+depend_on_contents. */
  MEM_UNDEFINED(Header::next_available_slot(),
                Chunk::size_hint(chunk_size_aligned));
  Chunk chunk{Header::next_available_slot(), Header::first_pristine_offset()};
  Header::increment_number_of_used_chunks(Chunk::size_hint(chunk_size_aligned));
  Block_PSI_track_logical_allocation(chunk_size_aligned);
  ...
  return chunk;
}

inline bool Block::can_accommodate(size_t n_bytes) const {
  const size_t n_bytes_aligned = Block::aligned_size(n_bytes);
  const size_t block_size = Header::block_size();
  const size_t first_pristine_offset = Header::first_pristine_offset();
  return first_pristine_offset + Chunk::size_hint(n_bytes_aligned) <= block_size;
}
inline size_t Block::size_hint(size_t n_bytes) {
  return Block::aligned_size(Header::SIZE + Chunk::size_hint(n_bytes));
}
inline size_t Block::aligned_size(size_t size) {
  return (size + Block::ALIGN_TO - 1) & ~(Block::ALIGN_TO - 1);   // ALIGN_TO = alignof(void*) = 8
}
inline bool Block::is_empty() const { return Header::block_address() == nullptr; }
```

bump 公式（64 位，设 `A = align_up(n, 8)`）：

```
Chunk 起点 O = first_pristine_offset（初值 Header::SIZE = 32）
[O, O+8)      写入 uintptr_t O        ← Chunk 元数据，用于 O(1) 反推块首
[O+8, O+8+A)  返回给用户的 data
O' = O + Chunk::size_hint(A) = O + 8 + A
```

构造时把尚未交付的内存标为不可访问（`MEM_NOACCESS`），是给 Valgrind / ASan 用的辅助：

```cpp
inline Block::Block(uint8_t *block_memory, Source block_memory_type,
                    size_t block_size) noexcept
    : Header(block_memory, block_memory_type, block_size) {
  /* Prevent writes to the memory which we took from the OS but still have
   * not shipped outside of the Allocator. ... */
  MEM_NOACCESS(Header::block_address() + Header::SIZE,
               block_size - Header::SIZE);
```

**释放与碎片取舍**（这是本层最重要的设计权衡，注释原文）：

```cpp
/* block.h */
 * Organizing Block memory into Chunks is implementation house-keeping detail
 * stored in its Header metadata region. Block does not maintain the list of
 * Chunks, it only ever keeps the number of currently allocated Chunks and
 * the offset to the first memory location available to feed the next
 * allocation request.
...
 * For the benefit of (amortized) constant-time allocations, Block does not
 * re-use or do any other special operations over deallocated Chunks so
 * memory-allocators which will be using it may suffer from block-level
 * memory-fragmentation and consequently higher memory-consumption. Exceptions
 * are deallocations of first and last Chunks in a Block when it is possible
 * to easily re-adjust the offset and therefore be able to re-use that part
 * of memory.
 *
 * Another big advantage, which is very closely related to constant-time
 * allocations, is that it minimizes the number of system-calls required to
 * allocate and deallocate the memory which consequently may lower the
 * process-level memory-fragmentation.
```

```cpp
inline bool Block::is_rightmost_chunk(const Chunk &chunk,
                                      size_t size_bytes) const {
  return chunk.offset() + size_bytes == Header::first_pristine_offset();
}
inline size_t Block::deallocate(Chunk chunk, size_t chunk_size) noexcept {
  const size_t chunk_size_aligned = Block::aligned_size(chunk_size);
  Block_PSI_track_logical_deallocation(chunk_size_aligned);
  return Header::decrement_number_of_used_chunks(
      Chunk::size_hint(chunk_size_aligned),
      is_rightmost_chunk(chunk, Chunk::size_hint(chunk_size_aligned)));
}

/* header.h */
inline size_t Header::decrement_number_of_used_chunks(size_t chunk_size,
                                                      bool rightmost_chunk) {
  assert(*block_number_of_used_chunks_ptr(m_offset) > 0);
  if (--*block_number_of_used_chunks_ptr(m_offset) == 0) {
    /* If we are freeing the leftmost chunk in this block, then
     * first_pristine_offset mark can be reset, so that the memory region
     * can be reused. */
    *block_first_pristine_offset_ptr(m_offset) = Header::SIZE;
  } else if (rightmost_chunk) {
    /* If we are freeing the rightmost chunk in this block, then lower the
     * first_pristine_offset mark, so that the memory region can be reused. */
    *block_first_pristine_offset_ptr(m_offset) -= chunk_size;
  }
  return *block_number_of_used_chunks_ptr(m_offset);
}
```

⇒ **释放中间 chunk 只减计数、offset 不动**，那段内存闲置到整块计数归零（此时 offset 重置为 32，整块复用）。这是明确的"用块内碎片换 O(1) 分配/释放 + 少 syscall"。注意 WL#8117 原始设计里写的是"释放非最后一块时销毁该 Block"，8.0.39 已改成"保留 current_block 复用"，见 2.5。

> `src/block.cc`（150 行）里**没有任何布局逻辑**，全部 inline 在头文件；它只做 PFS 内存仪表。其中 `TEMPTABLE_PFS_MEMORY_COUNT_LOGICAL` 默认关闭，注释写明开启会有约 4% 性能损失（sysbench distinct ranges）。

### 2.4 Storage：元素大小运行期决定的分页 deque

WL#8117 对它的定义：*"a custom container named temptable::Storage which is very similar to std::deque with the main difference that it can store elements whose size is determined at runtime"*——因为全定长表要直接把 `record[0]` 的 `rec_buff_length` 字节当元素，而这个长度只有建表时才知道。

```cpp
/* include/temptable/include/temptable/storage.h */
/** Storage container. This mimics std::vector and std::deque with the
 * difference that the size of the objects that are being stored in it can be
 * determined at runtime. Elements are stored next to each other in a
 * pre-allocated pages of fixed size `STORAGE_PAGE_SIZE`. */
class Storage {
 public:
  /** Type used for elements. We treat elements as black boxes. */
  typedef void Element;
  /** Type used for pages. */
  typedef void Page;
```

`Element = void`，所以 `Storage` 不是 `T[]`：所有地址运算显式转 `uint8_t*`，对象构造/销毁由上层 placement-new 完成。两种元素（决定权在 `Table::Table`）：

```cpp
/* src/table.cc */
  if (m_all_columns_are_fixed_size) {
    m_rows.element_size(m_mysql_row_length);      // 元素 = 整条 MySQL 定长行
    assert(m_rows.number_of_elements_per_page() > 0);
  } else {
    m_rows.element_size(sizeof(Row));             // 元素 = Row 句柄对象
  }
```

**页内字节布局**（这是理解 `Storage` 所有指针运算的唯一依据）：

```cpp
  /** Align elements to this number of bytes. */
  static constexpr size_t ALIGN_TO = alignof(void *);          // 8
  static constexpr uint8_t ELEMENT_FIRST_ON_PAGE  = 0x1;
  static constexpr uint8_t ELEMENT_LAST_ON_PAGE   = 0x2;
  static constexpr uint8_t ELEMENT_DELETED        = 0x4;
  static constexpr size_t META_BYTES_PER_ELEMENT  = 1;
  /** Extra bytes per page for page metadata. This stores the previous and next
   * page pointers. */
  static constexpr size_t META_BYTES_PER_PAGE = 2 * sizeof(Page *);  // 16

inline void Storage::element_size(size_t element_size) {
  assert(m_number_of_elements == 0);                    // 只允许空容器设定
  m_element_size = element_size;
  const size_t element_size_plus_meta = element_size + META_BYTES_PER_ELEMENT;
  /* The next multiple of ALIGN_TO from element_size_plus_meta. */
  m_bytes_used_per_element =
      (element_size_plus_meta + ALIGN_TO - 1) & ~(ALIGN_TO - 1);
  m_number_of_elements_per_page =
      (STORAGE_PAGE_SIZE - META_BYTES_PER_PAGE) / m_bytes_used_per_element;
}
inline size_t Storage::page_size() const {
  return m_bytes_used_per_element * m_number_of_elements_per_page +
         META_BYTES_PER_PAGE;
}
```

64 位推导（设元素大小 `E`）：

```
B = m_bytes_used_per_element = align_up(E + 1, 8)     // +1 是元素 meta 字节
N = number_of_elements_per_page = floor(65520 / B)    // 65520 = 64 KiB - 2*8
page_size() = B*N + 16   （≤ 65536，通常略小，因 N 向下取整）

byte  0 .. 7           : Page* prev（页链）
byte  8 .. 8+B-1       : Element[0] = [0,E) 用户数据 | [E] 1B meta | padding 到 B
byte  8+B ...          : Element[1] ... Element[N-1]
byte  8+N*B .. 15+N*B  : Page* next（页链）
```

自洽性：`first_possible_element_on_page(page) = page + sizeof(Page*)`（偏移 8）；`element_prev_page_ptr(first) = first - 8 = page + 0` 与页首 prev 重合；`element_next_page_ptr(last) = last + B` 与页尾 next 重合。**页双向链表是侵入式的**——链表指针就嵌在每页首尾各 8 字节，不需要单独的容器、不需要额外分配。

数值例子：

| 场景 | E | B | N | page_size() |
|---|---|---|---|---|
| 变长列，`sizeof(Row)=24` | 24 | 32 | 2047 | 65520 |
| 全定长列，`rec_buff_length=100` | 100 | 104 | 630 | 65536 |

`N = 0 ⟺ E ≥ 65520`，即**单行超过约 64 KiB 时定长快路径不可用**。`Handler::create` 前置检查这个：

```cpp
/* src/handler.cc —— Handler::create */
    // Calculate m_number_of_elements_per_page, see Table::Table():
    if (all_columns_are_fixed_size) {
      Storage rows_of_the_table = Storage(nullptr);
      rows_of_the_table.element_size(mysql_table->s->rec_buff_length);
      if (rows_of_the_table.number_of_elements_per_page() == 0)
        DBUG_RET(Result::TOO_BIG_ROW);
    }
```

> **这段在做什么**：`allocate_back()` 在 64 KiB 页上按 `B` 推进 `m_last_element`，页满时新分配一页并把它挂进页链；每元素尾部 1 字节 meta 用 3 个 bit 记录 `FIRST_ON_PAGE` / `LAST_ON_PAGE` / `DELETED`。

```cpp
inline Storage::Element *Storage::allocate_back() {
  if (m_last_page == nullptr) {
    /* The storage is empty, create the first page. */
    m_first_page = m_allocator->allocate(page_size());
    *page_prev_page_ptr(m_first_page) = nullptr;
    *page_next_page_ptr(m_first_page) = nullptr;
    m_last_page = m_first_page;
    m_last_element = first_possible_element_on_page(m_first_page);
    element_first_on_page(true, m_last_element);
  } else if (m_last_element == last_possible_element_on_page(m_last_page)) {
    /* Last page is full, create a new one. */
    Page *new_page = m_allocator->allocate(page_size());
    *page_next_page_ptr(m_last_page) = new_page;
    *page_prev_page_ptr(new_page) = m_last_page;
    *page_next_page_ptr(new_page) = nullptr;
    m_last_page = new_page;
    m_last_element = first_possible_element_on_page(new_page);
    element_first_on_page(true, m_last_element);
  } else {
    element_last_on_page(false, m_last_element);
    m_last_element = next_element(m_last_element);
    element_first_on_page(false, m_last_element);
  }
  ++m_number_of_elements;
  element_last_on_page(true, m_last_element);
  element_deleted(false, m_last_element);
  *element_next_page_ptr(m_last_element) = nullptr;
  return m_last_element;
}
```

`Iterator::operator++` 在 `element_last_on_page` 时读页尾 `next` 指针跳页，`operator--` 在 `element_first_on_page` 时读页首 `prev` 跳到前页末元素，两者都 `do {...} while (element_deleted(...))` 跳过逻辑删除的槽——这正是 WL#8117 要求的"**新插入不使 reader 游标失效**"。

**逻辑删除与物理回收是分开的**（声明注释原文）：

```cpp
  /** Delete the element pointed to by `position`. Subsequent or previous
   * iterators are not invalidated. The memory occupied by the deleted element
   * is not returned to the underlying allocator.
   */
inline Storage::Iterator Storage::erase(const Iterator &position) {
  Iterator next_element_position = position;
  ++next_element_position;
  if (*position == m_last_element) {
    deallocate_back();
  } else {
    --m_number_of_elements;
    element_deleted(true, *position);        // 只置位，不搬移、不释放
  }
  return next_element_position;
}

inline void Storage::deallocate_back() {
  --m_number_of_elements;
  do {
    if (m_last_element != first_possible_element_on_page(m_last_page)) {
      m_last_element = prev_element(m_last_element);
    } else if (m_first_page == m_last_page) {
      m_allocator->deallocate(static_cast<uint8_t *>(m_first_page), page_size());
      m_first_page = nullptr; m_last_page = nullptr; m_last_element = nullptr;
      return;
    } else {
      Page *page_to_free = m_last_page;
      m_last_page = *page_prev_page_ptr(m_last_page);
      *page_next_page_ptr(m_last_page) = nullptr;
      m_last_element = last_possible_element_on_page(m_last_page);
      m_allocator->deallocate(static_cast<uint8_t *>(page_to_free), page_size());
    }
  } while (element_deleted(m_last_element));   // 连续右端删除可以一次回退多个
  element_last_on_page(true, m_last_element);
  *element_next_page_ptr(m_last_element) = nullptr;
}
```

⇒ 删中间行**不释放页**（`Table::remove` 正是走 `m_rows.erase`），只有右端删除才回退，且 `do...while` 会连带回收右端连续的已删除槽。`Storage` 与 `Table` 都因拥有整条页链而 **禁用拷贝**（`Table` 的注释："The `m_rows` member is too expensive to copy around"）；`clear()` 遍历页链一次性释放全部页，实现 WL 要求的 "Quick truncate"。

### 2.5 Allocator / AllocatorState：strategy 模式 + shared_ptr kludge

**两个模板策略**（`Allocation_scheme<Block_size_policy, Block_source_policy>`）把"分多大块"与"从哪块介质取"解耦，是教科书式的 strategy 模式：

```cpp
template <typename Block_size_policy, typename Block_source_policy>
struct Allocation_scheme {
  static Source block_source(size_t block_size,
                             TableResourceMonitor *table_resource_monitor) {
    return Block_source_policy::block_source(block_size,
                                             table_resource_monitor);
  }
  static size_t block_size(size_t number_of_blocks, size_t n_bytes_requested) {
    return Block_size_policy::block_size(number_of_blocks, n_bytes_requested);
  }
  static void block_freed(uint32_t block_size, Source block_source) {
    Block_source_policy::block_freed(block_size, block_source);
  }
};

/* 默认组合 */
using Exponential_growth_preferring_RAM_over_MMAP =
    Allocation_scheme<Exponential_policy,
                      Prefer_RAM_over_MMAP_policy_obeying_per_table_limit>;
```

`Exponential_policy` 让块大小按 1→2→4→…→512 MiB 增长（`ALLOCATOR_MAX_BLOCK_MB_EXP = 9`，`ALLOCATOR_MAX_BLOCK_BYTES = 1 MiB << 9`），把向 OS 要内存的次数从 O(字节数) 压到 O(log 字节数)；`Block::size_hint()` 保证**单次请求大于策略块大小时按请求大小分配**（超大行场景，允许突破 512 MiB 上限）。

> **这段在做什么**：`get_block_for_new_allocation()` 只在"当前块不存在或装不下"时造新块；`block_is_not_used_anymore()` 刻意保留最后一块空块，避免反复 "分配 1 MiB → 释放 → 再分配"。

```cpp
/* include/temptable/include/temptable/allocator.h */
template <class AllocationScheme>
class AllocatorState {
 public:
  ~AllocatorState() noexcept {
    if (!current_block.is_empty()) free_block(current_block);
    /* User must deallocate all data from all blocks, otherwise the memory will
     * be leaked. */
    assert(number_of_blocks == 0);
  }

  Block *get_block_for_new_allocation(
      size_t n_bytes_requested, TableResourceMonitor *table_resource_monitor) {
    if (current_block.is_empty() ||
        !current_block.can_accommodate(n_bytes_requested)) {
      /* The current_block may have been left empty during some deallocate()
       * call. It is the last opportunity to free it before we lose reference to
       * it. */
      if (!current_block.is_empty() &&
          current_block.number_of_used_chunks() == 0) {
        free_block(current_block);
      }
      const size_t block_size =
          AllocationScheme::block_size(number_of_blocks, n_bytes_requested);
      current_block = Block(
          block_size,
          AllocationScheme::block_source(block_size, table_resource_monitor));
      ++number_of_blocks;
    }
    return &current_block;
  }

  void block_is_not_used_anymore(Block block) noexcept {
    if (block == current_block) {
      /* Do nothing. Keep the last block alive. Some queries are repeatedly
       * allocating one Row and freeing it, leading to constant allocation and
       * deallocation of 1MB of memory for the current_block. Let's keep this
       * block empty ready for a future use. */
    } else {
      free_block(block);
    }
  }
 private:
  void free_block(Block &block) noexcept {
    AllocationScheme::block_freed(block.size(), block.type());
    block.destroy();
    --number_of_blocks;
  }
  /** Current not-yet-full block to feed allocations from. */
  Block current_block;
  /** Number of created blocks so far (by this Allocator object).
   * We use this number only as a hint as to how big block to create when a
   * new block needs to be created. */
  size_t number_of_blocks = 0;
};
```

**没有 `m_blocks` 容器**——"Block 列表"是分布式的：每个 Chunk 自带 8 字节 offset，任何存活块都能从任意用户指针反推（见 2.2）。`AllocatorState` 只持有"当前未满块"句柄 + 存活块计数（该计数同时是 `Exponential_policy` 的增长 hint）。这与 WL#8117 原始设计里 "lose the pointer to the previous current block" 的说法一致，只是 8.0.39 多了"保留最后空块"的优化。

**为什么用 `shared_ptr` 持有 state**（源码注释逐字引用，是少见的自认技术债）：

```cpp
/**
  Shared state between all instances of a given allocator.

  STL allocators can (since C++11) carry state; however, that state should
  never be mutable, as the allocator can be copy-constructed and rebound
  without further notice, so e.g. deallocating memory in one allocator could
  mean freeing a block that an earlier copy of the allocator still thinks is
  valid.

  Usually, mutable state will be external to the allocator (e.g.
  Mem_root_allocator will point to a MEM_ROOT, but it won't own the MEM_ROOT);
  however, TempTable was never written this way, and doesn't have a natural
  place to stick the allocator state. Thus, we need a kludge where the
  allocator's state is held in a shared_ptr, owned by all the instances
  together. This is suboptimal for performance, and also is against the style
  guide's recommendation to have clear ownership of objects, but at least it
  avoids the use-after-free.
 */
```

`Allocator` 被 STL 容器 `rebind`（`containers.h` 的 `Allocator<Indexed_cells>`、`table.h` 的 `Allocator<Index_entry>` / `Allocator<Cursor>` 等），所有副本必须指向同一 state，否则 `deallocate` 会释放另一副本仍认为有效的块。`operator==` 恒返回 `true` 就是配合这个语义。

> **这段在做什么**：`allocate()` 优先用池里的 `m_shared_block`，用不上才走 `AllocatorState`；`deallocate()` 靠 `Chunk` 反推块，chunk 计数归零时按"是不是共享块"决定是否归还。

```cpp
template <class T, class AllocationScheme>
inline T *Allocator<T, AllocationScheme>::allocate(size_t n_elements) {
  const size_t n_bytes_requested = n_elements * sizeof(T);
  if (n_bytes_requested == 0) { return nullptr; }
  Block *block;
  if (m_shared_block && m_shared_block->is_empty()) {
    const size_t block_size =
        AllocationScheme::block_size(0, n_bytes_requested);
    *m_shared_block = Block(
        block_size,
        AllocationScheme::block_source(block_size, &m_table_resource_monitor));
    block = m_shared_block;
  } else if (m_shared_block &&
             m_shared_block->can_accommodate(n_bytes_requested)) {
    block = m_shared_block;
  } else {
    block = m_state->get_block_for_new_allocation(n_bytes_requested,
                                                  &m_table_resource_monitor);
  }
  m_table_resource_monitor.increase(n_bytes_requested);
  T *chunk_data =
      reinterpret_cast<T *>(block->allocate(n_bytes_requested).data());
  assert(reinterpret_cast<uintptr_t>(chunk_data) % alignof(T) == 0);
  return chunk_data;
}

template <class T, class AllocationScheme>
inline void Allocator<T, AllocationScheme>::deallocate(T *chunk_data,
                                                       size_t n_elements) {
  if (chunk_data == nullptr) { return; }
  const size_t n_bytes_requested = n_elements * sizeof(T);
  Block block = Block(Chunk(chunk_data));            // 由指针反推块
  const auto remaining_chunks =
      block.deallocate(Chunk(chunk_data), n_bytes_requested);
  if (remaining_chunks == 0) {
    if (m_shared_block && (block == *m_shared_block)) {
      // Do nothing. Keep the last block alive.
    } else {
      m_state->block_is_not_used_anymore(block);
    }
  }
  m_table_resource_monitor.decrease(n_bytes_requested);
}
```

`m_shared_block` 是**连接级、跨 Table 复用**的外部状态：

```cpp
  /** A block of memory which is a state external to this allocator and can be
   * shared among different instances of the allocator (not simultaneously). In
   * order to speed up its operations, allocator may decide to consume the
   * memory of this shared block. */
  Block *m_shared_block;
```

作用：同一 THD 的多张临时表依次复用同一块 1 MiB 内存，避免"建一张表就 malloc 1 MiB"。即使 `remaining_chunks == 0` 也刻意不销毁，生命周期由连接池持有（见 5.3）。

`src/allocator.cc` 只有两行实质代码——两个全局原子计数器：

```cpp
/* Initialization of MemoryMonitor static variables. */
std::atomic<size_t> MemoryMonitor::ram(0);
std::atomic<size_t> MemoryMonitor::mmap(0);
```

它们是 `temptable_max_ram` / `temptable_max_mmap` 全局配额的记账体；策略层与 error=135 的完整语义见 [`07_temptable.md`](07_temptable.md) 的「内存分配与多级阈值」「error=135 的协议语义」两节，本篇不重复。

### 2.6 字节级总图（64 位）

```
Allocator<uint8_t>（每个 Table 一份，rebind 出多个副本共享 m_state）
   │  m_state : shared_ptr<AllocatorState>
   │              ├─ current_block : Block（8B 句柄）
   │              └─ number_of_blocks : size_t（Exponential_policy 的 hint）
   │  m_shared_block : Block*（借用连接池的槽）
   ▼
Block（OS 一次 malloc / mmap 得来的连续内存，1 MiB 起指数增长到 512 MiB）
   ┌────────────────────────────── Header::SIZE = 32 B ───────────────────────┐
   │ [0..7] Source=RAM|MMAP_FILE  [8..15] block_size                            │
   │ [16..23] number_of_used_chunks  [24..31] first_pristine_offset (初值 32)   │
   ├──────────────────────────────────────────────────────────────────────────┤
   │ Chunk#1 @32 : [32..39] uintptr_t(32) | [40..40+A1) user data A1=align8(n1) │
   │ Chunk#2 @40+A1 : [..] uintptr_t(40+A1) | [..+A2) user data                 │
   │ ...                                                                        │
   │ [first_pristine_offset .. block_size)  MEM_NOACCESS（尚未交付）             │
   └──────────────────────────────────────────────────────────────────────────┘
        ▲ 任意 user data 指针 - 8 读回 offset → 块首地址（O(1)）
        ▼
Storage 的一页 = 上图中某个 Chunk 的 data 区（page_size() ≈ 64 KiB）
   ┌────────────── Storage page (page_size() ≤ 65536) ────────────────────────┐
   │ [0..7] Page* prev                                                          │
   │ [8 .. 8+B)         Element[0] : E 字节用户数据 | 1B meta | padding        │
   │ [8+B .. 8+2B)      Element[1] ...                                         │
   │ ...                Element[N-1]   (N = floor(65520 / B))                  │
   │ [8+N*B .. 15+N*B] Page* next                                              │
   └──────────────────────────────────────────────────────────────────────────┘
        │ Element 的两种形态
        ├─ 全定长表：E = TABLE_SHARE::rec_buff_length，内容 = record[0] 的 memcpy
        └─ 变长表  ：E = sizeof(Row) = 24，placement-new 的 Row 对象
                      └─ Row::m_ptr → 另一个 Chunk 的自持缓冲区
                          [0..7] size_t buf_len
                          [8 .. 8+16N)      Cell[N]（每个 16 B）
                          [..]               各列有效数据紧凑排列（无对齐填充）
```

### 2.7 两个策略与配额判定的完整代码

```cpp
/* 全局配额策略：先试 RAM，再试 MMAP，都不行抛 RECORD_FILE_FULL(135) */
struct Prefer_RAM_over_MMAP_policy {
  static Source block_source(uint32_t block_size,
                             TableResourceMonitor * = nullptr) {
    if (MemoryMonitor::RAM::consumption() < MemoryMonitor::RAM::threshold()) {
      if (MemoryMonitor::RAM::increase(block_size) <=
          MemoryMonitor::RAM::threshold()) {
        return Source::RAM;
      } else {
        MemoryMonitor::RAM::decrease(block_size);   // 试算失败要还回去
      }
    }
    if (MemoryMonitor::MMAP::consumption() < MemoryMonitor::MMAP::threshold()) {
      if (MemoryMonitor::MMAP::increase(block_size) <=
          MemoryMonitor::MMAP::threshold()) {
        return Source::MMAP_FILE;
      } else {
        MemoryMonitor::MMAP::decrease(block_size);
      }
    }
    throw Result::RECORD_FILE_FULL;
  }
  static void block_freed(uint32_t block_size, Source block_source) {
    if (block_source == Source::RAM) MemoryMonitor::RAM::decrease(block_size);
    else                             MemoryMonitor::MMAP::decrease(block_size);
  }
};

/* 每表配额策略：包在外层，先判 tmp_table_size，再委托给全局策略 */
struct Prefer_RAM_over_MMAP_policy_obeying_per_table_limit {
  static Source block_source(uint32_t block_size,
                             TableResourceMonitor *table_resource_monitor) {
    assert(table_resource_monitor);
    if (table_resource_monitor->consumption() + block_size >
        table_resource_monitor->threshold())
      throw Result::RECORD_FILE_FULL;
    return Prefer_RAM_over_MMAP_policy::block_source(block_size);
  }
};
```

`Memory<Source::RAM>::allocate()` 失败抛 `Result::OUT_OF_MEM`（=128），`Memory<Source::MMAP_FILE>::allocate()` 失败抛 `Result::RECORD_FILE_FULL`（=135）——**这个不对称很重要**：真正的 malloc 失败是 128（不降级、直接报错），配额耗尽/mmap 失败是 135（可降级）。详见 [`07_temptable.md`](07_temptable.md) 的 135/128 对照表。

---

## 二·补 ★ mmap 中间层：TempTable 与 mmap 的真实关系

> **先回答"关系有多密切"**：mmap 不是 TempTable 的附属优化，而是** allocator 的两个平级块来源之一**。整个 `Source` 枚举、`Header` 的第一个 `uintptr_t` 字段、`MemoryMonitor` 的两个全局原子计数器、PFS 的 `physical_ram`/`physical_disk` 双 key、`block_freed()` 的分派、三个系统变量，都是围绕"一个 Block 从 RAM 还是从 mmap 文件拿"设计的。
>
> 但它**不是"临时表落盘"**——这一点最常被误解。mmap 期间表的引擎仍是 `temptable_hton`、数据结构完全不变、行不搬迁、不需要 handler 接口、程序完全无感。真正的落盘是 135 触发的**引擎切换 + 全表逐行重建到 InnoDB**。本章把这条链完整拆开。

### 补.1 一句话定位：替换的是"页从哪来"，不是"数据存哪里"

```cpp
/* storage/temptable/include/temptable/memutils.h */
/** Type of memory allocated. */
enum class Source {
  /** Memory is allocated on disk, using mmap()'ed file. */
  MMAP_FILE,          // 隐式 = 0
  /** Memory is allocated from RAM, using malloc() for example. */
  RAM,                // 隐式 = 1
};

/** Primary-template (functor) class for memory-utils. */
template <Source>
struct Memory {
  static void *allocate(size_t bytes);
  static void deallocate(void *ptr, size_t bytes);
};
```

RAM 侧就是 `malloc` / `numa_alloc_local` / `VirtualAllocExNuma`（`Memory<Source::RAM>::fetch()`），MMAP 侧是下面要讲的 `create_temp_file + my_fallocator + my_mmap`。两者**返回同一种东西：一个 `void*` 虚拟地址**，之后的 `Header`/`Chunk` 布局、`Storage` 分页、Cell/Row 表示、三种索引，全都一模一样。

⇒ 所以 WL#8117 那句 *"No data is ever moved between the RAM and temp disk files"* 是字面成立的：**没有"搬数据"这个动作，只是新申请的 Block 换了后端页**。

### 补.2 `fetch()` 完整实现：一次分配到底做了什么

> **这段在做什么**：在 `tmpdir` 创建一个立即无名的临时文件，用 0xa 字节把它撑到指定大小（真实写盘、非稀疏），`MAP_SHARED` 映射成一段可读写虚拟地址，然后立刻关掉 fd——因为 `mmap` 自己对 file 持有引用，不需要保存 fd。

```cpp
/* storage/temptable/include/temptable/memutils.h */
template <>
struct Memory<Source::MMAP_FILE> {
  /** Allocates memory from MMAP-ed file. Throws Result::RECORD_FILE_FULL
   * if temptable_use_map is not enabled or if allocation was unsuccessful. */
  static void *allocate(size_t bytes) {
    void *memory = fetch(bytes);
    if (memory == nullptr) {
      throw Result::RECORD_FILE_FULL;
    }
    return memory;
  }
  static void deallocate(void *ptr, size_t bytes) { drop(ptr, bytes); }
 private:
  static void *fetch(size_t bytes);
  static void drop(void *ptr, size_t bytes);
};

inline void *Memory<Source::MMAP_FILE>::fetch(size_t bytes) {
  DBUG_EXECUTE_IF("temptable_fetch_from_disk_return_null", return nullptr;);

#ifdef _WIN32
  const int mode = _O_RDWR;
#else
  const int mode = O_RDWR;
#endif

  char file_path[FN_REFLEN];
  File f = create_temp_file(file_path, mysql_tmpdir, "mysql_temptable.", mode,
                            UNLINK_FILE, MYF(MY_WME));
  if (f < 0) {
    return nullptr;
  }

  /* This will write `bytes` 0xa bytes to the file on disk. */
  if (my_fallocator(f, bytes, 0xa, MYF(MY_WME)) != 0 ||
      my_seek(f, 0, MY_SEEK_SET, MYF(MY_WME)) == MY_FILEPOS_ERROR) {
    my_close(f, MYF(MY_WME));
    return nullptr;
  }

  void *ptr = my_mmap(nullptr, bytes, PROT_READ | PROT_WRITE, MAP_SHARED, f, 0);

  // NOTE: Closing the file-descriptor __immediately__ after MMAP-ing it does
  // not impact the MMAP functionality at all. Both POSIX and Microsoft
  // implementations keep the reference to the file-descriptor in their internal
  // structures so we are free to get rid of it.
  // What does it mean to us? We don't have to keep the file-descriptor
  // ourselves in memory and that results with much more simplified
  // implementation of fetch/drop.
  //
  // POSIX (http://pubs.opengroup.org/onlinepubs/7908799/xsh/mmap.html)
  //    The mmap() function adds an extra reference to the file
  //    associated with the file descriptor fildes which is not removed
  //    by a subsequent close() on that file descriptor. This reference
  //    is removed when there are no more mappings to the file.
  //
  // From MSDN (.../nf-memoryapi-unmapviewoffile)
  //    Although an application may close the file handle used to create
  //    a file mapping object, the system holds the corresponding file
  //    open until the last view of the file is unmapped.
  my_close(f, MYF(MY_WME));

  return (ptr == MAP_FAILED) ? nullptr : ptr;
}

inline void Memory<Source::MMAP_FILE>::drop(void *ptr, size_t bytes) {
  my_munmap(ptr, bytes);
}
```

逐项拆解（含 mysys 侧实证）：

| 步骤 | 实现 | 为什么 |
|---|---|---|
| `create_temp_file(..., mysql_tmpdir, "mysql_temptable.", O_RDWR, UNLINK_FILE, MY_WME)` | `mysys/mf_tempfile.cc` | `mysql_tmpdir` 是宏 `#define mysql_tmpdir (my_tmpdir(&mysql_tmpdir_list))`（`sql/mysqld.h`），由 `--tmpdir` 初始化；前缀取前 20 字符 |
| **`UNLINK_FILE`** | `enum UnlinkOrKeepFile { UNLINK_FILE, KEEP_FILE }`（`my_sys.h`） | Linux 优先 `open(dir, O_RDWR\|O_TMPFILE\|O_CLOEXEC, ...)` 创建**从未进入目录的匿名 inode**（`mysys/mf_tempfile.cc` 的 Linux `O_TMPFILE` 分支，`to` 只写伪名 `%s%.20sfd=%d`）；fallback 是 `mkstemp(to)` 后立刻 `unlink(to)`；Windows 是 `my_delete(to)`。⇒ `ls tmpdir` 永远看不到这些文件 |
| **`my_fallocator(f, bytes, 0xa, ...)`** | `mysys/my_fallocator.cc` | 类注释原文：*"Forces the OS to reserve disk space for the file, even when called to fill with zeros ... This implementation was needed because of allocation in temptable."* 新建文件时走 `memset(buff, filler, IO_SIZE)` + 循环 `my_write`，**真的把 `bytes` 个 0xa 字节写到盘上**，把文件撑成非稀疏文件，保证后续映射的每一页都有文件后端。`posix_fallocate` 分支只在缩小时走 |
| `my_seek(f, 0, MY_SEEK_SET, ...)` | `my_sys.h` | `my_fallocator` 注释："The function also changes the file position. Usually it points to the end of the file after execution."——回绕到 0 是恢复 fd 一致性 + 一次额外错误检查。POSIX `mmap` 与 Windows `MapViewOfFile` 都用**显式 offset 参数**，并不依赖 fd 当前位置，所以这不是映射正确性的硬要求 |
| **`MAP_SHARED`** | `my_sys.h` 的 `my_mmap` 宏 / `my_mmap.cc` | `MAP_ANONYMOUS` 没有文件后端（等于继续用 RAM+swap，前面整套动作失去意义）；`MAP_PRIVATE` 是 COW、写不回文件（脏页仍只能靠匿名内存承载）。只有 `MAP_SHARED` 让 Header/Chunk 的写入成为该文件映射的脏页，由内核按需回写/换出。mysys 里文件映射一律 SHARED（`sql/tc_log.cc`、`mi_dynrec.cc` 亦如此） |
| `my_close(f)` 紧跟 mmap | 见上注释 | POSIX/MSDN 保证 `mmap` 对 **file** 加引用而非依赖 fd，所以 `fetch/drop` 只需保存 `void*` + 长度，**不需要全局 fd 表**——这是源码明确写出的简化收益 |
| `MAP_FAILED` | `memutils.h` 的 `fetch()` 末行 | 判断前 fd 已关闭；因文件已无目录项且无映射，inode 与磁盘空间立即释放，无需额外清理 |

> ⚠️ **不要过度脑补**：源码里**没有** "SIGBUS" 字样，也没有"0xa 用来防 SIGBUS"的注释。0xa 只是 `filler`（一个非零可辨识字节），真实目的是**避免稀疏空洞、强制预留磁盘空间**。"避免后续写映射时因未预留空间而 SIGBUS"是 OS 语义层面的合理推论，不是本版本源码注释。同样，`memutils.h` 里 `Throws Result::RECORD_FILE_FULL if temptable_use_map is not enabled` 这句是**过时描述**（连变量名都拼成 `use_map`）——开关根本不在 `fetch()` 里判断，见补.4。

### 补.2.1 三个 mysys 函数的完整原代码

> 上面 `fetch()` 里的每一步都落在 mysys 里，这一节把三个函数体完整贴出，避免停在"转调"层面。

**`my_fallocator()` 完整实现**（`mysys/my_fallocator.cc`，函数体 71-123 行）——注意函数名与实际行为不符：

```cpp
/** Change size of the specified file. Forces the OS to reserve disk space for
the file, even when called to fill with zeros. The function also changes the
file position. Usually it points to the end of the file after execution.

@note Implementation based on, and mostly copied from, my_chsize. But instead
of ftruncate uses posix_fallocate. This implementation was needed because of
allocation in temptable. Probably this implementation should replace my_chsize
implementation.

@param[in] fd File descriptor
@param[in] newlength New file size
@param[in] filler Fill up all bytes after new_length with this character
@param[in] MyFlags Flags
@return 0 if OK, 1 otherwise
*/
int my_fallocator(File fd, my_off_t newlength, int filler, myf MyFlags) {
  my_off_t oldsize;
  uchar buff[IO_SIZE];                  // 栈上 4 KiB
  DBUG_TRACE;

  if ((oldsize = my_seek(fd, 0L, MY_SEEK_END, MYF(MY_WME + MY_FAE))) ==
      newlength)
    return 0;

  if (oldsize > newlength) {            // ★ 只在「缩小」时走
#ifdef _WIN32
    if (my_win_chsize(fd, newlength)) { set_my_errno(errno); goto err; }
    return 0;
#elif defined(HAVE_POSIX_FALLOCATE)
    if (posix_fallocate(fd, 0, newlength) != 0) {
      set_my_errno(errno);
      goto err;
    }
    return 0;
#else
    /* Fill space between requested length and true length with 'filler'
       We should never come here on any modern machine */
    if (my_seek(fd, newlength, MY_SEEK_SET, MYF(MY_WME + MY_FAE)) ==
        MY_FILEPOS_ERROR) {
      goto err;
    }
    std::swap(newlength, oldsize);
#endif  // _WIN32
  }

  /* Full file with 'filler' until it's as big as requested */
  memset(buff, filler, IO_SIZE);
  while (newlength - oldsize > IO_SIZE) {
    if (my_write(fd, buff, IO_SIZE, MYF(MY_NABP))) goto err;
    oldsize += IO_SIZE;
  }
  if (my_write(fd, buff, static_cast<size_t>(newlength - oldsize),
               MYF(MY_NABP)))
    goto err;
  return 0;

err:
  if (MyFlags & MY_WME) {
    MyOsError(my_errno(), EE_CANT_CHSIZE, MYF(0));
  }
  return 1;
}
```

`IO_SIZE = 4096`（`include/my_io.h`，注释说这是 mysys 遗留的 IO 缓冲常量，源于 isam btree 库，**不是** `getpagesize()`）。`HAVE_POSIX_FALLOCATE` 由 `configure.cmake` 的 `CHECK_FUNCTION_EXISTS` 探测。**对 TempTable 的"新建空文件并增长"路径，`oldsize = 0 < newlength`，上面那个 `posix_fallocate` 分支永远不可达**——真正执行的是 4 KiB 逐块 `write(0xa)` 循环。与 `mysys/my_chsize.cc` 对比：两者填充循环逐行相同，唯一差别是缩短分支用 `ftruncate`（真截断）还是 `posix_fallocate`（只确保分配、不缩小），而 TempTable 从不缩短 mmap 文件。

**`create_temp_file()` 非 Windows 分支完整实现**（`mysys/mf_tempfile.cc`）——三平台里 Linux 优先 `O_TMPFILE`：

```cpp
File create_temp_file(char *to, const char *dir, const char *prefix,
                      int mode [[maybe_unused]],
                      UnlinkOrKeepFile unlink_or_keep,
                      myf MyFlags [[maybe_unused]]) {
  File file = -1;
  DBUG_TRACE;
  DBUG_PRINT("enter", ("dir: %s, prefix: %s", dir, prefix));

#ifdef HAVE_O_TMPFILE
  if (unlink_or_keep == UNLINK_FILE) {
    if (!dir && !(dir = getenv("TMPDIR"))) dir = DEFAULT_TMPDIR;

    char dirname_buf[FN_REFLEN];
    convert_dirname(dirname_buf, dir, nullptr);   // 规范化为以 '/' 结尾的目录路径

    // Verify that the generated filename will fit in a FN_REFLEN size buffer.
    int max_filename_len = snprintf(to, FN_REFLEN, "%s%.20sfd=%d", dirname_buf,
                                    prefix ? prefix : "tmp.", 4 * 1024 * 1024);
    if (max_filename_len >= FN_REFLEN) {
      errno = ENAMETOOLONG;
      set_my_errno(ENAMETOOLONG);
      return file;                              // ★ 不 fallback
    }

    /* Explicitly don't use O_EXCL here as it has a different
       meaning with O_TMPFILE. */
    file = mysys_priv::RetryOnEintr(
        [&]() {
          return open(dirname_buf, O_RDWR | O_TMPFILE | O_CLOEXEC,
                      S_IRUSR | S_IWUSR);
        },
        -1);

    if (file >= 0) {
      sprintf(to, "%s%.20sfd=%d", dirname_buf, prefix ? prefix : "tmp.", file);
      file_info::RegisterFilename(file, to,
                                  file_info::OpenType::FILE_BY_O_TMPFILE);
    }
  }
  // Fall through, in case open() failed above (or we have KEEP_FILE).
#endif /* HAVE_O_TMPFILE */
  if (file == -1) {
    char prefix_buff[30];
    uint pfx_len;
    pfx_len = (uint)(my_stpcpy(my_stpnmov(prefix_buff, prefix ? prefix : "tmp.",
                                          sizeof(prefix_buff) - 7),
                               "XXXXXX") -
                     prefix_buff);
    if (!dir && !(dir = getenv("TMPDIR"))) dir = DEFAULT_TMPDIR;
    if (strlen(dir) + pfx_len > FN_REFLEN - 2) {
      errno = ENAMETOOLONG;
      set_my_errno(ENAMETOOLONG);
      return file;
    }
    my_stpcpy(convert_dirname(to, dir, NullS), prefix_buff);
    file = mkstemp(to);
    if (file < 0) {
      set_my_errno(errno);
      if (MyFlags & (MY_FAE | MY_WME)) {
        MyOsError(my_errno(), EE_CANTCREATEFILE, MYF(0), to);
      }
      return file;
    }
    file_info::RegisterFilename(file, to, file_info::OpenType::FILE_BY_MKSTEMP);
    if (unlink_or_keep == UNLINK_FILE) {
      unlink(to);                               // ★ 立即取消链接
    }
  }
  if (file >= 0) {
    mysql_mutex_lock(&THR_LOCK_open);
    my_tmp_file_created++;                     // → SHOW STATUS 'Created_tmp_files'
    mysql_mutex_unlock(&THR_LOCK_open);
  }
  return file;
}
```

Windows 分支是 `create_temp_file_uuid()` 生成名字 → `CreateFile` → 关闭句柄 → `my_open(mode & ~O_EXCL)` → `my_delete(to)`。三点值得记：

1. **`HAVE_O_TMPFILE` 只是编译期"符号是否存在"检查**（`configure.cmake` 的 `CHECK_CXX_SOURCE_COMPILES` 只编译一行 `long long foo = O_TMPFILE;`），**不检查运行时文件系统是否支持**。ext4/xfs/tmpfs 支持，NFS/部分 FUSE/老内核/macOS 常不支持。在本工作区（darwin）构建时大概率未定义，直接走 mkstemp。
2. **运行时 `open(O_TMPFILE)` 失败被静默吞掉**：不看 errno、不打日志，`file` 保持 `-1`，靠 `// Fall through` 落到 `mkstemp` + `unlink`。只有 `ENAMETOOLONG` 与 `KEEP_FILE` 不会/不需要 fallback。MTR 里**没有**覆盖这个退化路径（唯一相关单测 `mysys_pathfuncs-t.cc` 整体被 `#ifdef HAVE_O_TMPFILE` 包裹，只在支持时编译）。
3. **`FILE_BY_O_TMPFILE` 的伪名有实际用途**：O_TMPFILE 文件无路径名，`sprintf(to, "%s%.20sfd=%d", ...)` 造一个 `<dir>/mysql_temptable.fd=<fd>` 注册进 `file_info`（`mysys/my_file.cc` 的 `RegisterFilename`），供 `my_filename(fd)` 在 `my_write` 出错时打日志与 `wait_for_free_space()` 使用。每个 MMAP Block 还对应 `Created_tmp_files +1`（累计、close 不减）。

`mysql_tmpdir` 是宏 `#define mysql_tmpdir (my_tmpdir(&mysql_tmpdir_list))`（`sql/mysqld.h`），`my_tmpdir()`（`mysys/mf_tempdir.cc`）在 `tmpdir->mutex` 保护下 round-robin：

```cpp
char *my_tmpdir(MY_TMPDIR *tmpdir) {
  if (0 == tmpdir->max) return tmpdir->list[0];
  MUTEX_LOCK(lock, &tmpdir->mutex);
  char *dir = tmpdir->list[tmpdir->cur];
  tmpdir->cur = (tmpdir->cur == tmpdir->max) ? 0 : tmpdir->cur + 1;
  return dir;
}
```

⇒ 每次 `fetch()` 都轮询一次；多个 `--tmpdir` 会把 Block 分散到不同文件系统，而 `temptable_max_mmap` 是**全局单一计数器**，不感知各 FS 余量。MTR `suite/sys_vars/t/tmpdir_basic_debug.test` 用 `Bug#28598943 TEMPTABLE STORAGE ENGINE DOES NOT HONOUR THE TMPDIR OPTION` 验证宏是否生效（断言 error log 里 `create_temp_file: enter: dir: ...`）。

**`my_mmap` / `my_munmap` / `my_msync`**（`mysys/my_mmap.cc`，POSIX 下前两个只是 `my_sys.h` 里的裸系统调用宏）：

```cpp
#ifdef HAVE_SYS_MMAN_H
/*
  system msync() only syncs mmap'ed area to fs cache.
  fsync() is required to really sync to disc
*/
int my_msync(int fd, void *addr, size_t len, int flags) {
  msync(static_cast<char *>(addr), len, flags);   // 返回值被忽略
  return my_sync(fd, MYF(0));                    // → fdatasync / fsync
}
#elif defined(_WIN32)
void *my_mmap(void *addr, size_t len, int prot, int flags, File fd,
              my_off_t offset) {
  HANDLE hFileMap;
  HANDLE hFile = my_get_osfhandle(fd);
  if (hFile == INVALID_HANDLE_VALUE) return MAP_FAILED;
  hFileMap = CreateFileMapping(hFile, &mmap_security_attributes, PAGE_READWRITE,
                               0, (DWORD)len, NULL);
  if (hFileMap == 0) return MAP_FAILED;
  ptr = MapViewOfFile(hFileMap,
                      prot & PROT_WRITE ? FILE_MAP_WRITE : FILE_MAP_READ,
                      (DWORD)(offset >> 32), (DWORD)offset, len);
  /* MSDN explicitly states that it's possible to close File Mapping Object
     even when a view is not unmapped ... */
  CloseHandle(hFileMap);
  return ptr ? ptr : MAP_FAILED;
}
int my_munmap(void *addr, size_t len) {
  return UnmapViewOfFile(addr) ? 0 : -1;
}
int my_msync(int fd, void *addr, size_t len, int flags) {
  return FlushViewOfFile(addr, len) ? 0 : -1;
}
#endif
```

**`storage/temptable` 全目录对 `my_msync|msync(|fsync(|fdatasync` 的搜索结果为 0**——TempTable 明确不刷盘。全仓 `my_msync` 只有 8 处调用，属于 `sql/tc_log.cc`（2PC 崩溃一致性）与 `storage/myisam/mi_locking.cc`（MyISAM flush）。

**磁盘 ↔ 内存字节布局**（64 位，`raw_size = size + PSI_HEADER_SIZE(32)`）：

```
Allocator::allocate(n) → block_source(B) 返回 Source::MMAP_FILE
  → allocate_from(MMAP_FILE, size)                    block.h
  → Memory<MMAP_FILE>::allocate → fetch(raw_size)
       create_temp_file (O_TMPFILE / mkstemp+unlink)
       my_fallocator(raw_size, 0xa)   → 文件长度 raw_size，全 0xa
       my_seek(0) ; my_mmap(..., MAP_SHARED, fd, 0) → 虚拟地址 P
       my_close(fd)                  ← 文件已无目录项，靠 mapping 引用存活
  → Block_PSI_track_physical_disk_allocation(P, size)  写 P[0..31] 的 my_memory_header
  → HEADER_TO_USER(P) = P + 32 成为 Block::block_address()

文件 offset  0                    32                        64                 ...
            +----------------------+--------------------------+---------------------+
            | my_memory_header 32B | Header 32B (4×uintptr_t)  | Chunk 序列          |
            | m_key = physical_disk| [0] Source        = 0     | Chunk#0: 8B offset  |
            | m_magic = 1234       | [1] block_size    = size  |        + payload    |
            | m_size / m_owner     | [2] #used_chunks  = 0     | Chunk#1: ...        |
            |                      | [3] first_pristine = 32   |                     |
            +----------------------+--------------------------+---------------------+
            ^ P = mmap 基址         ^ P+32 = Block 起始          ^ P+64 = 首个 Chunk

· MAP_SHARED：对 Header/Chunk 的写 = 该映射的脏页，内核按需回写这个匿名文件
· 释放唯一动作：Block::destroy → deallocate_from(MMAP_FILE) → my_munmap(P, raw_size)
  → 最后一个映射消失 → inode / 磁盘空间自动回收（文件早已无目录项）
```

### 补.3 `Source` 如何一路传到 `Header`，又如何决定释放方式

```
Allocator::allocate()                                     allocator.h
  └─ AllocationScheme::block_source(B, mon)
      └─ Prefer_RAM_over_MMAP_policy_obeying_per_table_limit::block_source
          └─ Prefer_RAM_over_MMAP_policy::block_source(B)  → Source::MMAP_FILE
  └─ Block(block_size, source)                              block.h
      └─ allocate_from(source, aligned_size(size)) → Memory<source>::allocate → fetch()
      └─ Header(block_memory, block_memory_type, block_size)   header.h
          └─ *block_memory_type_ptr(m_offset) = static_cast<uintptr_t>(source)
             ⇒ MMAP Block 的头一个字 = 整数 0
```

`Header` 的第一个 `uintptr_t` 就是 Source（`MMAP_FILE=0` / `RAM=1`），后面三个依次是 `block_size`、`number_of_used_chunks`、`first_pristine_offset`。用 `uintptr_t` 是为了整个元数据区按 CPU 字长对齐（x86 非对齐有性能损失，SPARC 会 trap），且能装下任意指针/偏移。

**读回与释放**（注意函数名：源码里没有 `Header::type()`）：

```cpp
/* header.h */
inline Source Header::memory_source_type() const {
  return static_cast<Source>(*block_memory_type_ptr(m_offset));
}
/* block.h */
inline Source Block::type() const { return Header::memory_source_type(); }

/* block.h —— Block::destroy() */
deallocate_from(Header::memory_source_type(), Header::block_size(),
                Header::block_address());
Header::reset();                       // 只把 m_offset 置 nullptr

/* block.h —— deallocate_from() */
size_t raw_size = size;
uint8_t *raw_block_address = block_address;
#ifdef HAVE_PSI_MEMORY_INTERFACE
  raw_size += PSI_HEADER_SIZE;         // 32
  raw_block_address = USER_TO_HEADER_UINT8_T(block_address);
#endif
if (src == Source::RAM) {
  Block_PSI_track_physical_ram_deallocation(raw_block_address);
  Memory<Source::RAM>::deallocate(raw_block_address, raw_size);   // free / numa_free
} else if (src == Source::MMAP_FILE) {
  Block_PSI_track_physical_disk_deallocation(raw_block_address);
  Memory<Source::MMAP_FILE>::deallocate(raw_block_address, raw_size);  // → my_munmap
}
```

`my_munmap` 在 POSIX 下就是裸 `munmap` 宏，Windows 下是 `UnmapViewOfFile`；**返回值被忽略**。

`MemoryMonitor::MMAP::decrease()` 的三个调用点：

| 调用点 | 时机 |
|---|---|
| `Prefer_RAM_over_MMAP_policy::block_freed()` | 正常路径：`AllocatorState::free_block()` 先 `block_freed(block.size(), block.type())` 再 `block.destroy()`；由 `block_is_not_used_anymore()` / `get_block_for_new_allocation()` / `~AllocatorState()` 触发 |
| `Lock_free_shared_block_pool::try_release()` | 连接关闭时**直接**按 `block.type()` 递减，不走 `block_freed` |
| `block_source()` 里的两处 | 是**试算回滚**（`fetch_add` 超阈值后 `fetch_sub`），不是释放 |

### 补.4 配额状态机与"水位回落"的确切含义

> **这段在做什么**：每次**新建 Block** 时判定从 RAM 还是 MMAP 取页；两级都用原子"试算—提交/回滚"，都放不下就抛 135。

```cpp
/* allocator.h —— MemoryMonitor::MMAP */
  static size_t increase(size_t bytes) { return mmap.fetch_add(bytes) + bytes; }
  static size_t decrease(size_t bytes) { return mmap.fetch_sub(bytes) - bytes; }
  static size_t threshold() {
    if (temptable_use_mmap) return temptable_max_mmap;
    else                    return 0;
  }
  static size_t consumption() { return mmap; }

/* allocator.h —— Prefer_RAM_over_MMAP_policy::block_source() */
static Source block_source(uint32_t block_size,
                           TableResourceMonitor * = nullptr) {
  if (MemoryMonitor::RAM::consumption() < MemoryMonitor::RAM::threshold()) {
    if (MemoryMonitor::RAM::increase(block_size) <=
        MemoryMonitor::RAM::threshold()) {
      return Source::RAM;                         // ① RAM 试算成功
    } else {
      MemoryMonitor::RAM::decrease(block_size);   // ② 回滚
    }
  }
  if (MemoryMonitor::MMAP::consumption() < MemoryMonitor::MMAP::threshold()) {
    if (MemoryMonitor::MMAP::increase(block_size) <=
        MemoryMonitor::MMAP::threshold()) {
      return Source::MMAP_FILE;                   // ③ MMAP 试算成功 → fetch()
    } else {
      MemoryMonitor::MMAP::decrease(block_size);  // ④ 回滚
    }
  }
  throw Result::RECORD_FILE_FULL;                 // ⑤ 两级都满 = 135
}
```

```
                 每次「新建 Block」调用 block_source(B)
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ ① RAM.consumption() < temptable_max_ram ?                                │
  │      RAM.increase(B) ≤ threshold ───────────────► Source::RAM            │
  │      否则 RAM.decrease(B) 回滚                                           │
  │ ② MMAP.consumption() < MMAP.threshold() ?                                │
  │      threshold() = temptable_use_mmap ? temptable_max_mmap : 0 ←唯一开关点│
  │      MMAP.increase(B) ≤ threshold ─────────────► Source::MMAP_FILE       │
  │      否则 MMAP.decrease(B) 回滚                     → fetch()（补.2）      │
  │ ③ 两级都放不下 → throw RECORD_FILE_FULL = HA_ERR_RECORD_FILE_FULL = 135   │
  └────────┬─────────────────────┬──────────────────────────┬────────────────┘
           ▼                     ▼                          ▼
    ┌─────────────┐      ┌──────────────────┐      ┌──────────────────────┐
    │ RAM Block   │      │ MMAP Block       │      │ 135 → server 层       │
    │ malloc/numa │      │ 0xa 文件 +       │      │ create_tmp_table_     │
    │             │      │ MAP_SHARED       │      │ with_fallback /       │
    │             │      │ Header 首字 = 0  │      │ create_ondisk_from_   │
    │             │      │（终身不变）       │      │ heap → InnoDB         │
    └──────┬──────┘      └────────┬─────────┘      │ Created_tmp_disk_     │
           │ destroy              │ destroy        │ tables +1             │
           ▼                      ▼                └──────────────────────┘
    block_freed(B, RAM)   block_freed(B, MMAP) → my_munmap
    → RAM::decrease(B)    → MMAP::decrease(B)
           └──────────┬───────────┘
                      ▼
        ★ 水位回落 ★ 只作用于「下一个新 Block」：
        下次 get_block_for_new_allocation() / Allocator::allocate()
        重新执行 block_source()，RAM 用量已降回阈值下 → 新 Block 回到 RAM
        ✗ 已有 MMAP Block 绝不搬回 RAM
```

**"水位回落"的四条硬事实**（全有源码证据）：

1. 回落 = **下一次新建 Block 时 `block_source()` 的选择回摆**（`allocator.h` 的 `get_block_for_new_allocation()` 与 `Allocator::allocate()` 的 shared_block 分支），不是搬移旧块
2. `Header` 的 type 只在构造时写一次，类中没有 setter；`reset()` 只清指针
3. `Block` 明确 "Block is not resizeable"，没有 migrate/rebind 接口；归还路径严格按创建时的 `block.type()` 分派
4. **根本约束**：`Handler::position()` 把 `Storage::Element*` 裸地址直接写进 `handler::ref`，`Table` 的 `Storage`/`Cursor`/`Index_entry`/`Columns` 全部指向 Block 内地址。搬移会让所有 ref / Cursor / 索引指针失效

⇒ **已有 MMAP Block 终身 MMAP，终点只有 `my_munmap`。** 回落有延迟，因为 `current_block` 和 `shared_block_pool` 都故意保留最后一块（`block_source` 的 MTR 里也记着 Bug#29890126 "TEMPTABLE ALLOCATOR DOESN'T TRACK RAM-CONSUMPTION FOR SHARED-BLOCK"）。

**`temptable_max_mmap = 0` ≡ `temptable_use_mmap = OFF`**（在 allocator 层）：两者都令 `MMAP::threshold() == 0`，于是 `consumption() < threshold()` 恒为 `0 < 0 == false`，RAM 满后直接抛 135。差异只在 sysvar 层：后者 `SET` 时会触发 **1287 废弃警告**，前者不会。注意 `temptable_use_mmap` 全库**唯一实际读取点**就是 `MMAP::threshold()`，`fetch()` 根本不判断它。

### 补.5 三个系统变量与 PFS 双 key

```cpp
/* sql/sys_vars.cc */
static Sys_var_ulonglong Sys_temptable_max_ram(
    "temptable_max_ram",
    "Maximum amount of memory (in bytes) the TempTable storage engine is "
    "allowed to allocate from the main memory (RAM) before starting to "
    "store data on disk.",
    GLOBAL_VAR(temptable_max_ram), CMD_LINE(REQUIRED_ARG),
    VALID_RANGE(2 << 20 /* 2 MiB */, ULLONG_MAX), DEFAULT(1 << 30 /* 1 GiB */),
    BLOCK_SIZE(1));

static Sys_var_ulonglong Sys_temptable_max_mmap(
    "temptable_max_mmap",
    "Maximum amount of memory (in bytes) the TempTable storage engine is "
    "allowed to allocate from MMAP-backed files before starting to "
    "store data on disk.",
    GLOBAL_VAR(temptable_max_mmap), CMD_LINE(REQUIRED_ARG),
    VALID_RANGE(0, ULLONG_MAX), DEFAULT(1 << 30 /* 1 GiB */), BLOCK_SIZE(1));

static Sys_var_bool Sys_temptable_use_mmap(
    "temptable_use_mmap",
    "Use mmap files for temptables. "
    "This variable is deprecated and will be removed in a future release.",
    GLOBAL_VAR(temptable_use_mmap), CMD_LINE(OPT_ARG), DEFAULT(true),
    NO_MUTEX_GUARD, NOT_IN_BINLOG, ON_CHECK(nullptr),
    ON_UPDATE(update_deprecated_with_removal_message), nullptr,
    sys_var::PARSE_NORMAL);
```

| | `temptable_max_ram` | `temptable_max_mmap` | `temptable_use_mmap` |
|---|---|---|---|
| 作用域 | GLOBAL_VAR | GLOBAL_VAR | GLOBAL_VAR（SET session 报 `ER_GLOBAL_VARIABLE`） |
| 默认 | 1 GiB | 1 GiB | true |
| 范围 | 2 MiB ~ ULLONG_MAX（**不允许 0**） | 0 ~ ULLONG_MAX（**允许 0**） | OFF/ON |
| 废弃 | 无 | 无 | help 文本 + `ON_UPDATE` 回调 |

`update_deprecated_with_removal_message()`（`sql/sys_vars.cc`）只 `push_warning_printf(..., ER_WARN_DEPRECATED_SYNTAX, ...)` 后 `return false`——**只告警、不阻止 SET**。本版本 `#define DEPRECATED_VAR(X) X` 是占位 no-op 宏，三个变量都没用它。

PFS 双 key 在 `src/block.cc` 注册，`allocate_from()` 多申请 `PSI_HEADER_SIZE = 32` 字节放 `my_memory_header`（`m_key` / `m_magic=1234` / `m_size` / `m_owner`），再 `HEADER_TO_USER(ptr)` 返回 +32 的地址：

```cpp
void Block_PSI_track_physical_disk_allocation(void *ptr, size_t size) {
#ifdef TEMPTABLE_PFS_MEMORY
  my_memory_header *mh = (my_memory_header *)ptr;
  mh->m_magic = PSI_MEMORY_MAGIC;
  mh->m_size = size;
  mh->m_key = PSI_MEMORY_CALL(memory_alloc)(
      mem_key_physical_disk, size + PSI_HEADER_SIZE, &mh->m_owner);
#endif
}
```

⇒ `memory/temptable/physical_disk` 是**内存分配分类名**，不是"磁盘临时表计数"。`Created_tmp_disk_tables` 全库唯一自增点看的是 `table->s->db_type() != temptable_hton`（`sql/sql_tmp_table.cc` 的 `create_tmp_table_with_fallback()`），与 Allocator 用 RAM 还是 mmap 无关；mmap 期间 `Handler::info()` 甚至仍报 `table_in_mem_estimate = 1.0`。只有换成 InnoDB 后才 +1。MTR `temptable_fallback.test` 场景 4 实证：mmap 生效时 `physical_disk` 的 `count_alloc` 上升而 `Created_tmp_disk_tables` 不涨。

> `Handler::get_memory_buffer_size()` 只 `return temptable_max_ram`，是给优化器做 `table_in_memory_estimate` / DS-MRR 估算用的，**不含 mmap 配额**，不能拿它判断 mmap 用量。

### 补.6 失败路径：三类 mmap 失败都归到 135

| 失败点 | `fetch()` 内行为 | 最终 |
|---|---|---|
| `create_temp_file` 返回 `-1` | 直接 `return nullptr`（无 fd 可关） | `Result::RECORD_FILE_FULL` → int **135** |
| `my_fallocator` 失败或 `my_seek` 失败 | `my_close(f)` + `return nullptr`；mysys 侧还会 `MyOsError(..., EE_CANT_CHSIZE, ...)` | 同上 |
| `my_mmap` 返回 `MAP_FAILED` | `(ptr == MAP_FAILED) ? nullptr : ptr`，fd 已 close | 同上 |
| DBUG `temptable_fetch_from_disk_return_null` | `fetch()` 第一行直接返回 nullptr | 同上 |

对照 RAM：`Memory<Source::RAM>::allocate()` 失败抛 `Result::OUT_OF_MEM` = **128**（不降级、直接 fatal）。传播链是 `Handler::write_row()` → `Table::insert()` 的 `catch (Result ex) { return ex; }` → `DBUG_RET` 原样返回 int 135，再由 server 的 `create_ondisk_from_heap()` 拦截换 InnoDB（详见 [`07_temptable.md`](07_temptable.md) 的 135 协议语义）。

MTR 复现入口：`mysql-test/t/temptable_fallback.test:156-158` 注入 `temptable_fetch_from_disk_return_null`，注释写明 *"When both RAM and MMAP limit is exhausted, optimizer shall recover by spilling over to new tmp disk tables (InnoDB)"*。

### 补.7 ★ 与"真正的落盘到 InnoDB"的本质区别

| 维度 | mmap 中间层 | 真·落盘到 InnoDB |
|---|---|---|
| **数据结构** | **不变**：`Storage`/`Index`/`Cursor`/`Row` 全在 Block/Chunk 上，只是底层页来自文件映射 | **变**：`share.db_plugin = ha_lock_engine(thd, innodb_hton)`、`get_new_handler(..., innodb_hton)`，变成 InnoDB 聚簇索引 / B-tree，`set_real_row_type()` |
| **序列化** | **无**：`memcpy(row, mysql_row, ...)` 或 `Row::copy_to_own_memory()`，仍是原样 row buffer 字节 | **有**：逐行 `ha_rnd_next(record[1])` → `ha_write_row(record[1])`，InnoDB 重建行格式与索引 |
| **handler 接口** | **不走**：全在 `Allocator::allocate → allocate_from → Memory<MMAP_FILE>::fetch` 内部；`Handler::write_row` 只调 `Table::insert`，上层完全无感 | **走**：`create` / `open_tmp_table` / `ha_rnd_init` / `ha_rnd_next` / `ha_write_row` / `ha_drop_table` / `destroy(table->file)` + 换 `table->file` |
| **行搬迁** | **不搬**：`position()` 存 `Storage::Element*` 裸地址，必须稳定 | **必须搬**：`copy all old rows from heap table to on-disk table` + `insert_last_record` 补写触发溢出的那行 |
| **可观测** | `Created_tmp_disk_tables` **不变**；`table_type()` 恒为 `"TempTable"`；PFS `physical_disk` 增长 | `Created_tmp_disk_tables` +1；opt_trace `converting_tmp_table_to_ondisk`；`THD_STAGE_INFO(..., "Copying to tmp table on disk")` |
| **代价** | 只是变慢（页可能换出），无结构开销 | O(已插入行数) 的逐行拷贝 + 新建表 + 换 handler + 所有 CTE 克隆一起换 |

一句话：**mmap 是 allocator 层的虚拟内存后端替换，真落盘是 server 层由 135 驱动的一次引擎切换 + 全表逐行重建**。这正是 [`07_temptable.md`](07_temptable.md) 里"为什么要在中间插一级"的答案——如果 RAM 一满就直接做后者，中等规模查询会频繁付出这个代价。

### 补.7.1 ★ 定量代价：`my_fallocator` 是一次 O(block_size) 的同步写风暴

> 这是上一篇剖析完全没算过的一笔账，也是理解"为什么 mmap 中间层不能随便开大"的关键。

`my_fallocator` 的增长路径是 `memset(buff, 0xa, 4096)` + `while (newlength - oldsize > IO_SIZE) my_write(4KiB)` + 尾部 1 次余量写。`my_write` 正常路径每次就是 1 个 `write()` syscall（`mysys/my_write.cc`），短写会内部重试，所以下表是**下限**。文件长度 `bytes = Block::aligned_size(block_size) + PSI_HEADER_SIZE(32)`，块大小由 `Exponential_policy` 决定（1 MiB 起指数增长到 512 MiB）：

| Block | 文件长度 | 4 KiB 循环写 | 尾部余量写 | **`write()` syscall 数** | 用户→内核拷贝 |
|---|---|---|---|---|---|
| 1 MiB | 1 MiB + 32 | 256 | 1×32 B | **257** | 1 MiB |
| 2 MiB | 2 MiB + 32 | 512 | 1×32 B | **513** | 2 MiB |
| 16 MiB | 16 MiB + 32 | 4096 | 1×32 B | **4097** | 16 MiB |
| 128 MiB | 128 MiB + 32 | 32768 | 1×32 B | **32769** | 128 MiB |
| 512 MiB | 512 MiB + 32 | 131072 | 1×32 B | **131073** | 512 MiB |

通式 `256·N + 1`（N 为 MiB 数，含 PSI 头）。**每个 MMAP Block 的完整 syscall 序列**：

```
open(O_TMPFILE|O_CLOEXEC) 或 mkstemp+unlink
  → lseek(SEEK_END)                     my_fallocator 取 oldsize
  → memset(4KiB, 0xa)                  栈上缓冲，一次
  → 256N+1 × write(0xa)                同步、全额、无缓存复用
  → lseek(SEEK_SET)                    memutils.h 回绕
  → mmap(MAP_SHARED)                   建 VMA
  → close(fd)                          不影响映射
  → ……查询使用……
  → munmap(ptr, raw_size)              Block::destroy 时，释放 inode
```

三种预留方案的对照（这是可复用的内核工程判断）：

| 方案 | 内核语义 | 代价 | ENOSPC 暴露点 |
|---|---|---|---|
| **MySQL 实际用的逐 4KiB 写 0xa** | 文件已物理分配、非稀疏、页缓存已预热 | O(bytes/4096) syscall + 全量数据拷贝 + 全量脏页 | `write()` 立即返回，可被上层转成 135 → 降级 InnoDB |
| `posix_fallocate(fd,0,len)` | 一次调用预留 extent 并逻辑清零（ext4/xfs 可 extent 级分配；tmpfs 可能 `EOPNOTSUPP` 退化成写零） | 1 syscall、不污染页缓存 | 一次返回 |
| `ftruncate(fd,len)` 稀疏扩展 | 只建洞、不分配数据块 | 1 syscall | **推迟到 mmap 首次写，进程收 `SIGBUS`（不可恢复）** |

⇒ **MySQL 用"同步全额预写"换掉稀疏文件的 SIGBUS 风险**，代价是线性 syscall 风暴。讽刺的是 `posix_fallocate` 在本函数里只出现在 `oldsize > newlength` 的**缩小**分支，对 TempTable 场景完全不可达——函数名与实际行为不符（应是历史遗留：把 `my_chsize` 的 `ftruncate` 分支换掉后就命了名）。

**副作用（OS 推论，非源码直证）**：`write()` 返回只保证进页缓存，不保证落盘；TempTable 又不 `msync`，所以"到磁盘"由内核 writeback 异步完成。ext4/xfs 的延迟分配甚至可能把物理块分配推迟到回写，此时 ENOSPC 不在 `write()` 而在回写路径暴露。一次 512 MiB Block 分配 = 131073 次 syscall + 512 MiB 拷贝 + 512 MiB 脏页。

### 补.7.2 页级语义：为什么 RSS 是盲的、`physical_disk` 才准

`my_mmap` 在 POSIX 就是 `mmap`/`mmap64` 宏，`my_munmap` 就是 `munmap` 宏（`include/my_sys.h`）。

| 概念 | 在这条路径上的表现 | 依据 |
|---|---|---|
| **minor / major fault** | `mmap()` 只建 VMA 不分配物理页。首次写 Header（第 0 页）是 **minor fault**（文件页刚被 `my_fallocator` 的 `write()` 灌进页缓存，无需磁盘 IO）；页缓存被回收后再次访问才是 **major fault**（从 tmpdir 文件读回） | 【源码+OS 推论】`header.h` 写 4 个 `uintptr_t`；`my_fallocator` 全量预写 |
| **隐式 pre-fault** | 0xa 填充循环意外起到了页缓存预热作用，后续 Chunk 首次写多为 minor fault；代价是上一节的 syscall 风暴 | 【OS 推论】 |
| **脏页与回写** | `MAP_SHARED` 写脏的是 **page cache 里的文件页**（不是匿名 COW 页）。TempTable 不 `msync`，`munmap` 也不保证落盘；回写完全由 `vm.dirty_*` / bdi flusher / 内存回收驱动。数据持久性毫无意义（文件已无名），所以不刷盘是正确选择 | 【源码直证：全目录 0 命中 msync】+【OS 推论】 |
| **VIRT** | `mmap` 时按 `bytes` 向上取整到页大小增长，**必然体现每个 Block** | 【OS 推论】 |
| **RSS** | 只算已建 PTE 且驻留的页。实际写入映射的只有 Header 32 B + 各 Chunk 元数据 8 B（`MEM_NOACCESS` 在非 Valgrind 下是空操作），一个 1 MiB Block 可能只贡献 4 KiB RSS | 【源码直证：`memory_debugging.h`】+【OS 推论】 |
| **SHR** | `MAP_SHARED` 的文件页计入 SHR；RAM 路径的 `malloc`/`numa_alloc_local` 是匿名私有页，计入 RSS | 【源码直证】+【OS 推论】 |
| **PFS `physical_disk`** | 按"分配了多少字节"记账（`memory_alloc(key, size+32)`, `size+PSI_HEADER_SIZE`），**与页是否 resident 完全无关** | 【源码直证：`src/block.cc`】 |

⇒ **用 `top`/`RSS` 看 mmap 用量会系统性低估**；`VIRT` 会虚高（页取整 + 从未 touch 的映射）；PFS `physical_disk` 是逻辑分配量而非瞬时 `du`。`sum_number_of_bytes_alloc` 对应 `m_stat.m_alloc_size`（`storage/perfschema/table_helper.cc`），是**累计**分配字节，容量规划不能当 `du` 用。

另一个不对称：**RAM 路径走 NUMA**（`numa_alloc_local()` / Windows `VirtualAllocExNuma`），**MMAP 路径完全没有 NUMA 代码**——页的物理节点由内核 first-touch / `numa_balancing` 决定，而 0xa 填充循环是在分配线程的 `write()` 上下文预热页缓存，节点归属可能与最终使用数据的查询线程不同。

**四套口径互不一致**（这是 `temptable_max_mmap` 会低估 `df` 的根因）：

| 口径 | 记的值 |
|---|---|
| 用户配置 / 配额 `MemoryMonitor::MMAP` | `block_size`（`uint32_t`，不含 32 B PSI 头） |
| 实际 mmap 文件长度 | `aligned_size(block_size) + 32`（按 **8 字节** CPU 字长对齐，不是页对齐） |
| PFS `physical_disk` | `size + 32` |
| 文件系统占用 | 非稀疏全量 0xa 写入，按 4 KiB FS 块取整；VMA 再按页取整 |

⇒ `Block::ALIGN_TO = alignof(void*) = 8`，与页大小 4096 毫无关系（源码注释明说是为 CPU 访问/SPARC 对齐）。每个 Block 长度几乎必然是 `8k+32` 形式的**非页对齐**值，返回指针又 `+32`，所以 `madvise(MADV_HUGEPAGE)` / `mlock` 边界 / `fallocate` 区间对齐这类优化在这里都不成立。MTR 实证：`temptable_disk.result` 里 4 MiB 限额对应 PFS `4 MiB + 64`（两个 Block × 32 B PSI 头）。

### 补.7.3 MTR 实证数据（可复现）

**`mysql-test/t/temptable_disk.test`（155 行）**：

| 场景 | 设置 | 断言结果 |
|---|---|---|
| 起点 | `SELECT @@global.temptable_use_mmap` | `1` |
| 变量校验 | session 赋值 / NULL | `ER_GLOBAL_VARIABLE`、`ER_WRONG_VALUE_FOR_VAR`；每次 SET 都有 `Warning 1287` |
| mmap 关闭 | `use_mmap=false`, `max_ram=2MiB`, 6 表 `VARCHAR(128)` 自连接 | `physical_disk.count_alloc > 0` = **0** |
| mmap 开启 | `use_mmap=true`, `LONGBLOB`, `max_ram=2MiB` | `count_alloc > 0` = **1** |
| RAM+MMAP 双耗尽 | `max_ram=2MiB`, `max_mmap=4MiB` | `physical_ram.sum >= 2MiB` = **1**；`physical_disk.sum = 4MiB + 64` = **1** |

测试里的注释是共享块记账 bug 的一手证据（`temptable_disk.test`）：

```
# Greater-or-equal must be used as memory for shared-block is not accounted for. After fixing
# Bug #29890126 TEMPTABLE ALLOCATOR DOESN'T TRACK RAM-CONSUMPTION FOR SHARED-BLOCK we can
# switch to using equal-operator (as we do for MMAP-ed allocations down below)
```

**`mysql-test/t/temptable_fallback.test`（185 行）**——`Created_tmp_disk_tables` 的关键对照：

| 场景 | 引擎 / 限额 | `physical_disk` | `Created_tmp_disk_tables` |
|---|---|---|---|
| 1 | MEMORY，默认 | — | 0 |
| 2 | MEMORY，`max_heap_table_size=16KiB` | — | **+1**（累计 1） |
| 3 | TempTable，默认 RAM 1 GiB | `count_alloc` 前后相等 | 1 |
| 4 | TempTable，`max_ram=2MiB` | **`count_alloc` 上升**（mmap 分配发生） | **仍为 1** |
| 5 | 注入 `temptable_fetch_from_disk_return_null` | — | **+1**（累计 2，换 InnoDB） |

场景 5 注释原文：*"When both RAM and MMAP limit is exhausted, optimizer shall recover by spilling over to new tmp disk tables (InnoDB)"*。⇒ 这张表就是"mmap 不算落盘、只有换 InnoDB 才计数"的运行时证据。

**`unittest/gunit/temptable_allocator-t.cc`（1206 行）表驱动用例**——`PreferRamOverMmapPolicy` 元组 `<block_size, ram_consumption, ram_threshold, mmap_threshold, throws, expected_source>`：

| # | block_size | 已用 RAM | RAM 阈值 | MMAP 阈值 | 抛异常 | 期望 Source |
|---|---|---|---|---|---|---|
| 1 | 1 MiB | 1 MiB | 2 MiB | 2 MiB | false | `RAM` |
| 2 | 1 MiB **+ 1** | 1 MiB | 2 MiB | 2 MiB | false | **`MMAP_FILE`（超 1 字节即切换）** |
| 3 | 2 MiB | 1 MiB | 2 MiB | 2 MiB | false | `MMAP_FILE` |
| 4 | 3 MiB | 1 MiB | 2 MiB | 2 MiB | **true** | 抛 `RECORD_FILE_FULL` |

`ThrowsRecordFileFull` 组还断言**失败后 RAM/MMAP consumption 均保持 0**（试算回滚的正确性）。块大小指数策略表 `(0,1KiB)→1MiB` … `(9,1MiB)→512MiB` 正是上一节 syscall 表的输入来源。

**DBUG 注入点全景**：

| 注入点 | 位置 | 语义 |
|---|---|---|
| `temptable_fetch_from_disk_return_null` | `memutils.h` 的 `fetch()` 首行 | mmap 直接失败 → 135 → 换 InnoDB |
| `temptable_create_return_full` | `src/handler.cc` 的 `create()` | 建表期抛 `RECORD_FILE_FULL` |
| `temptable_create_return_non_result_type_exception` | 同上 | `throw 42` → `catch(...)` → `OUT_OF_MEM`(128) |
| `temptable_allocator_oom` / `_record_file_full` | `allocator.h` 的 `allocate()` | 分别抛 128 / 135 |
| `force_wait_for_disk_space` / `simulate_no_free_space_error` | `mysys/my_write.cc` | 模拟 ENOSPC（MyISAM REPAIR 用例，非 temptable） |

### 补.7.4 故障模式与已知 bug

| 问题 | 机制 / 证据 | 后果 |
|---|---|---|
| **ENOSPC 时不是干净报错而是突然换引擎** | `my_fallocator` 的 `my_write(..., MYF(MY_NABP))` **没有 `MY_WAIT_IF_FULL`**，不触发"等磁盘空间重试"分支，ENOSPC 立即 `MY_FILE_ERROR` → 返回 1 → `fetch()` 返回 nullptr → `Result::RECORD_FILE_FULL`(135) → server 换 InnoDB | 查询中途降级；且 512 MiB Block 需 131073 次连续成功 `write()`，FS 接近满时中途失败概率远高于一次 `posix_fallocate`，失败前已写入的部分全部作废 |
| **tmpdir 打满** | 官方 8.0.23 给 `temptable_max_mmap` 的立法理由即 "address the risk of memory mapped files using too much space in the temporary directory (tmpdir)" | 无名文件 `ls` 看不到但 `df` 有占用；`lsof +L1` 才能查 |
| **多个 `--tmpdir` 分散 + 全局单一配额** | `my_tmpdir()` round-robin；`MemoryMonitor::MMAP` 是全局计数器，不感知各 FS 余量 | 任一 FS 满就 `my_fallocator` 失败，无法自动绕过该次 Block |
| **`Bug#28598943` Temptable 不遵守 tmpdir** | `suite/sys_vars/t/tmpdir_basic_debug.test` 用 20000 行递归 CTE + `DBUG_PRINT("enter")` 断言 `create_temp_file: enter: dir: ...` | 已修；该 MTR 是 `mysql_tmpdir` 宏生效的运行时证据 |
| **`Bug#29890126` 共享块 RAM 记账缺失** | `temptable_disk.test` 与 gunit 多处注释；gunit 用 `ram_consumption()==0` 反推 shared block 来自 mmap | 配额低估，PFS 与配额口径不一致 |
| **O_TMPFILE 运行时退化无观测** | `open()` 失败静默 fallback 到 mkstemp+unlink，不看 errno 不打日志；无 MTR 覆盖 | 无法从 `Created_tmp_files` 或日志区分两条分支，只能 `DBUG_PRINT("enter")` / strace |
| **共享块池长期钉住 MMAP inode** | `SHARED_BLOCK_POOL_SIZE = 16384`；`Allocator` 析构不释放共享块，真正 `munmap` 在 THD `close_connection`（`plugin.cc` → `shared_block_pool_release` → `try_release` → `block.destroy()`） | 长连接 + 大查询可以长时间钉住多个 512 MiB 级无名 inode；排查看 `/proc/PID/maps`、`smaps` 里 `Anonymous: 0` 的文件映射段 |
| **tmpfs 上语义反转** | 若 `--tmpdir` 在 tmpfs，"磁盘页"其实是内存/swap 页 | `physical_disk` 名字与现实相反，且仍占内存 |

> 一处**文档措辞陷阱**：`sys_vars.cc` 把 `temptable_max_mmap` 描述为 "MMAP-backed files **before starting to store data on disk**"，但 mmap 文件本身就在 `--tmpdir` 文件系统上；"落盘"指的是后续转 InnoDB 临时表。读手册时不要把这两个"磁盘"混为一谈。

### 补.8 历史演进与五个易误解点

| 版本 | 变化 | 出处 |
|---|---|---|
| 8.0（WL#8117） | 原始 overflow 设计：临时文件建在 `--tmpdir`、创建后立即删除、`ls` 看不到；数据永不在 RAM 与文件间搬移；RAM 腾出后新数据可回 RAM；只提 `temptable_max_ram` | WL#8117 |
| 8.0.16 | 引入布尔量 `temptable_use_mmap`；同时磁盘侧固定 InnoDB | 手册 10.4.4、月报称 WL#11974【二手】 |
| 8.0.23 | 引入 `temptable_max_mmap`（默认 1 GiB），官方立法理由：**"The limit is intended to address the risk of memory mapped files using too much space in the temporary directory (tmpdir)"**——即 tmpdir 被打满是一手承认的设计风险 | 手册 10.4.4 |
| 8.0.26 | `temptable_use_mmap` 废弃（**WL#14124，RN 未给理由**）。WL 页面全文只有一句背景："This worklog is intended to deprecate the boolean variable temptable_use_mmap which has been introduced as a response to **unbounded memory consumption** which may take place during certain queries."——Oracle 一手承认过无界内存消耗风险 | [WL#14124](https://dev.mysql.com/worklog/task/?id=14124)、8.0.26 RN |
| 8.0.28 | `tmp_table_size` 重新成为每表上限（WL#14647），补上"单查询挤占全局资源"的洞 | 8.0.28 RN |

⇒ 三个变量构成一条清晰的补丁链：**布尔开关（应急堵无界内存）→ 数值上限（防 tmpdir 打满）→ 布尔开关废弃（功能冗余）→ 每表上限（防单查询挤占全局）**。「布尔被数值取代后冗余故废弃」是**推测**，WL#14124 没写原因，不要当定论。

五个最易误解的点：

| 误解 | 事实 |
|---|---|
| "用了 mmap = 临时表落盘了" | `Created_tmp_disk_tables` 唯一自增点看 `db_type() != temptable_hton`；mmap 期间引擎仍是 TempTable，`info()` 还报 `table_in_mem_estimate = 1.0`。`physical_disk` 只是分配分类名 |
| "`temptable_use_mmap` 在 `fetch()` 里判断" | 全库唯一门闸是 `MMAP::threshold()`；`memutils.h` 那句 "if temptable_use_map is not enabled" 是过时注释（变量名还拼错） |
| "0xa / MAP_SHARED / my_seek 是为了防 SIGBUS" | 源码没有 SIGBUS 字样。0xa 是 `filler`，真实目的是**避免稀疏文件、强制预留磁盘空间**；`my_seek` 是恢复 `my_fallocator` 留在 EOF 的偏移；`MAP_SHARED` 是因为需要文件后端且写可回写/换出 |
| "水位回落 = 已有 Block 搬回 RAM" | 只作用于**下一个新 Block** 的 `block_source()` 判定；已有 MMAP Block 的 `Header` type 只写一次、`Block` 不可 resize、裸指针不能失效 |
| "`get_memory_buffer_size()` 能看 mmap 用量" | 它只返回 `temptable_max_ram`（给优化器估算用），不含 mmap 配额。要看 mmap 得查 PFS `physical_disk` 或 `lsof +L1` 查 deleted 文件 |
| "mmap 只是把内存页映射到文件，很轻量" | `my_fallocator` 的增长路径**从不调用 `posix_fallocate`**（只在永不可达的缩小分支），而是逐 4 KiB 同步写 0xa：512 MiB Block = **131073 次 `write()` + 512 MiB 拷贝 + 512 MiB 脏页** |
| "`my_fallocator` 名字说明用了 `fallocate`" | 函数名来自"把 `my_chsize` 的 `ftruncate` 分支换成 `posix_fallocate`"这个历史改动；对 TempTable 的新建增长路径它与 `my_chsize` 的填充循环逐行相同 |
| "`RSS` / `du` 能反映 mmap 占用" | RSS 只算已 touch 的驻留页（一个 1 MiB Block 可能只贡献 4 KiB），`sum_number_of_bytes_alloc` 是**累计**分配量、`physical_disk` 是逻辑 size+32，FS 按 4 KiB 取整、VMA 按页取整——四套口径互不一致 |
| "mmap 文件会 `msync` 保证落盘" | `storage/temptable` 全目录对 `msync/fsync/fdatasync` 零命中；数据持久性毫无意义（文件已无名），回写完全交给内核 `vm.dirty_*` |
| "`HAVE_O_TMPFILE` 说明运行时用的是 O_TMPFILE" | 它只是编译期"符号是否存在"检查；运行时 `open()` 失败（FS 不支持 / ENOSPC）被静默吞掉、退化到 `mkstemp+unlink`，且不打日志、无 MTR 覆盖 |

**运维排查三件套**：`performance_schema.memory_summary_global_by_event_name WHERE event_name LIKE '%temptable%'`（看 `physical_disk` 是否非零）→ `lsof +L1 | grep mysql_temptable`（看已 unlink 但仍在占用的文件）→ `df -h tmpdir`（是否被打满）。注意 `Created_tmp_disk_tables` 在这里是**盲的**。

---

## 三、数据表示层：Cell / Column / Row / Indexed_cells

> 这一层回答：**server 递下来的 `TABLE::record[0]`（定长占位、VARCHAR(N) 恒占 N 字节）怎么变成紧凑内存表示，又怎么还原回去**。核心手法是「解释器/视图」（flyweight 式）：`Cell` 与 `Indexed_cells` 都不拥有数据，只持有指针与长度。

### 3.1 Cell：三个 const 成员的轻量视图

```cpp
/* include/temptable/include/temptable/cell.h */
/** A cell is the intersection of a row and a column. In the handler interface
row format ... a cell may occupy too much space - in the case of a VARCHAR(N)
column it will occupy N bytes, even if a shorter string is stored ...
This class is just an interpreter - it does not store the actual data, which
is stored in the `Row` class, allocated at once for all the cells of a row. */
class Cell {
 public:
  Cell(bool is_null, uint32_t data_length, const unsigned char *data);
  bool is_null() const;
  uint32_t data_length() const;
  const unsigned char *data() const;
 private:
  const bool m_is_null;
  const uint32_t m_data_length;
  const unsigned char *const m_data;
};

inline Cell::Cell(bool is_null, uint32_t data_length, const unsigned char *data)
    : m_is_null(is_null), m_data_length(data_length), m_data(data) {}
```

三个数据成员**全是 `const`** → `Cell` 不可赋值、不可移动，只能 placement-new 构造。`sizeof(Cell) = 16`（64 位），`row.h` 的官方布局文档称 "16 bytes overhead for each cell"。

**`Cell` 没有任何比较运算符**，比较统一走 `Cell_calculator`（见 4.4）。唯一一处直接比字节的是 `Cell_calculator::compare` 的短路：

```cpp
/* If both cells' data is identical, then no need to use the expensive
 * comparisons below because we know that they will report equality. */
if ((lhs_data_length == rhs_data_length) &&
    ((lhs_data_length == 0) ||
     (memcmp(lhs.data(), rhs.data(), lhs_data_length) == 0))) {
  return 0;
}
```

字节相同 ⇒ 相等（任何 collation 都满足自反性），可以跳过 `strnncollsp`；但**字节不同不能判不等**，必须继续走 collation。

### 3.2 Column：16 字节描述符，把 `record[0]` 的偏移算清楚

> **这段在做什么**：构造期只看 `Field` 的元数据算出"NULL 位在哪、长度前缀在哪、用户数据在哪"，**完全不读 `record[0]` 的内容**（注释原文：*"The contents of mysql_row could be bogus at this time, we don't look at the data"*）。

```cpp
/* src/column.cc —— Column::Column */
Column::Column(const unsigned char *mysql_row,
               const TABLE &mysql_table TEMPTABLE_UNUSED_NODBUG,
               const Field &mysql_field) {
  /* NOTE: The contents of mysql_row could be bogus at this time,
   * we don't look at the data, we just use it to calculate offsets
   * later used to get the user data inside our own copy of a row in
   * `m_mysql_row` which is neither record[0] nor record[1]. */
  m_is_blob = (mysql_field.is_flag_set(BLOB_FLAG) || mysql_field.is_array());

  if (m_is_blob) {
    auto &blob_field = static_cast<const Field_blob &>(mysql_field);
    m_length_bytes_size = blob_field.pack_length_no_ptr();          // 1..4
    m_offset = mysql_field.offset(const_cast<unsigned char *>(mysql_row));
    const unsigned char *data_ptr = mysql_field.field_ptr() + m_length_bytes_size;
    data_offset = static_cast<size_t>(data_ptr - mysql_row);        // 指向「指针槽」
  } else if (mysql_field.type() == MYSQL_TYPE_VARCHAR) {
    auto &varstring_field = static_cast<const Field_varstring &>(mysql_field);
    m_length_bytes_size = varstring_field.get_length_bytes();      // 1 或 2
    m_offset = mysql_field.offset(const_cast<unsigned char *>(mysql_row));
    data_offset = static_cast<size_t>(
        mysql_field.field_ptr() + mysql_field.get_length_bytes() - mysql_row);
  } else {
    m_length_bytes_size = 0;
    m_length = mysql_field.data_length();                         // = pack_length()
    data_offset = static_cast<size_t>(mysql_field.field_ptr() - mysql_row);
  }
  m_user_data_offset = static_cast<decltype(m_user_data_offset)>(data_offset);

  m_nullable = mysql_field.is_nullable();
  m_null_bitmask = mysql_field.null_bit;
  if (m_nullable) m_null_byte_offset = mysql_field.null_offset(mysql_row);
  else            m_null_byte_offset = 0;
}
```

`Field_json` / `Field_geom` 派生自 `Field_blob`，所以 BLOB/JSON/GEOMETRY 都走 blob 分支。记录下来的元数据（`sizeof(Column) = 16 B`）：

```cpp
  bool m_nullable;                 // 1B  该列是否可 NULL
  bool m_is_blob;                  // 1B  BLOB_FLAG || is_array()
  uint8_t m_null_bitmask;          // 1B  Field::null_bit
  uint8_t m_length_bytes_size;     // 1B  长度前缀字节数；0 = 定长
  union {
    uint32_t m_length;             // 定长：用户数据长度
    uint32_t m_offset;             // 变长：长度前缀在 record[0] 中的偏移
  };                               // 4B
  uint32_t m_null_byte_offset;     // 4B  NULL 位图字节相对行首偏移
  uint32_t m_user_data_offset;     // 4B  用户数据相对行首偏移
```

`Columns` 就是 `std::vector<Column, Allocator<Column>>`。运行期解析（三个 inline 函数）：

```cpp
inline bool Column::read_is_null(const unsigned char *mysql_row) const {
  return m_nullable && (m_null_bitmask & *(mysql_row + m_null_byte_offset));
}
inline uint32_t Column::read_user_data_length(const unsigned char *mysql_row) const {
  if (m_length_bytes_size == 0) return m_length;          /* Fixed size cell. */
  if (read_is_null(mysql_row)) return 0;                   // NULL 时长度字节可能是垃圾
  const unsigned char *p = mysql_row + m_offset;
  switch (m_length_bytes_size) {
    case 1: return *p;
    case 2: return *p | (*(p + 1) << 8);                 // 小端
    case 3: return *p | (*(p + 1) << 8) | (*(p + 2) << 16);
    case 4: return *p | (*(p + 1) << 8) | (*(p + 2) << 16) | (*(p + 3) << 24);
  }
  my_abort(); return 0;
}
inline const unsigned char *Column::get_user_data_ptr(const unsigned char *mysql_row) const {
  if (is_blob()) return read_blob_data_ptr(mysql_row);
  else           return calculate_user_data_ptr(mysql_row);
}
// BLOB：从行内「指针槽」读出真实数据地址
inline const unsigned char *Column::read_blob_data_ptr(const unsigned char *mysql_row) const {
  const unsigned char *p = mysql_row + m_user_data_offset;
  const unsigned char *data_ptr;
  memcpy(&data_ptr, p, sizeof(data_ptr));
  return data_ptr;
}
```

读数据 `read_std_user_data` 是 `memcpy(data, mysql_row + m_user_data_offset, data_length)`；**`read_blob_user_data` 是深拷贝**（先读指针再 memcpy 内容），而 `write_blob_user_data` **只写指针**（注释原文 `/* Note2: shallow copy - pointer to original data is stored. */`）——这个不对称正是 3.3 里"变长行必须 `copy_to_own_memory` 否则数据悬空"的原因。

**表级定长判定**（不是列级）只有 7 个类型算变长：

```cpp
/* include/temptable/include/temptable/handler.h —— Handler::is_field_type_fixed_size */
inline bool Handler::is_field_type_fixed_size(const Field &mysql_field) const {
  switch (mysql_field.type()) {
    case MYSQL_TYPE_BLOB:
    case MYSQL_TYPE_GEOMETRY:
    case MYSQL_TYPE_JSON:
    case MYSQL_TYPE_LONG_BLOB:
    case MYSQL_TYPE_MEDIUM_BLOB:
    case MYSQL_TYPE_TINY_BLOB:
    case MYSQL_TYPE_VARCHAR:
      return false;
    default:
      return true;                 // INT / CHAR / DATE / DECIMAL / BIT / ... 全部定长
  }
}
```

判定在 `Handler::create()` 里做**一次**，结果固化进 `Table::m_all_columns_are_fixed_size`，之后不再重算。

### 3.3 Row：两种状态 + 表级两种表示

**先拆清一个常见混淆**：「两种表示」在 `Table`/`Storage` 层（元素大小决定），不在 `Row` 类内部；`Row` 自己另有两种**状态**（视图态 / 自持态）。

| 层 | 两种 | 判据 |
|---|---|---|
| `Table`/`Storage` | 元素 = 整行 `record[0]` 副本（**根本不构造 Row**） / 元素 = `Row` 对象 | `all_columns_are_fixed_size` |
| `Row` 自身 | `m_data_is_in_mysql_memory = true`（指向外部 `record[0]`，不拥有数据） / `false`（指向自持缓冲区） | 是否调过 `copy_to_own_memory()` |

```cpp
/* include/temptable/include/temptable/row.h */
  /** Indicate whether this object is lightweight, with just pointers to the
   * MySQL row buffer or not. */
  mutable bool m_data_is_in_mysql_memory;

  /** A pointer to either the mysql row, or our buffer. If
   * - `m_data_is_in_mysql_memory` is true, then this points to a buffer in
   *    mysql write_row() format, not owned by the current Row object;
   * - `m_data_is_in_mysql_memory` is false, then this points a our own buffer
   *    that holds the cells and the user data. Its structure is:
   *    [0, A = sizeof(size_t)): buffer length
   *    [A, B = A + number_of_cells * sizeof(Cell)): cells array
   *    [B, B + sum(user data length for each cell)): user data of the cells */
  mutable unsigned char *m_ptr;

inline Row::Row(const unsigned char *mysql_row, Allocator<uint8_t> *allocator)
    : m_allocator(allocator),
      m_data_is_in_mysql_memory(true),
      m_ptr(const_cast<unsigned char *>(mysql_row)) {}
```

`Row` 的拷贝/移动**全部 `= delete`**（类注释 "too expensive"），只提供 `Row::swap()` 交换三个成员——`Table::update()` 变长路径靠它把新行换进 Storage 元素，旧缓冲区随局部 `tmp_row` 析构自动释放。

> **这段在做什么**：`copy_to_own_memory()` 一次算出总长并一次分配，把 `record[0]` 的各列有效数据（含 BLOB 内容）紧凑拷进自持缓冲区，再逐个 placement-new `Cell` 指回缓冲区内的数据段。

```cpp
/* src/row.cc */
Result Row::copy_to_own_memory(const Columns &columns,
                               size_t mysql_row_length) const {
  assert(m_data_is_in_mysql_memory);
  const unsigned char *mysql_row = m_ptr;

  size_t buf_len = sizeof(size_t);                                    // ① 8B 长度头
  for (const auto &column : columns) {
    buf_len += sizeof(Cell) + column.read_user_data_length(mysql_row); // ② 每列 16B + 有效数据
  }

  try {
    m_ptr = m_allocator->allocate(buf_len);                          // ③ 一次分配（T=uint8_t）
  } catch (Result ex) { return ex; }

  *reinterpret_cast<size_t *>(m_ptr) = buf_len;                      // ④ 写回长度
  m_data_is_in_mysql_memory = false;                                 // ⑤ 切换为自持态

  Cell *cell = cells();                                              // ⑥ m_ptr + 8
  unsigned char *data_ptr =
      reinterpret_cast<unsigned char *>(cell + columns.size());       // ⑦ 紧随 Cell[]
  for (const auto &column : columns) {
    const bool is_null = column.read_is_null(mysql_row);
    const uint32_t data_length = column.read_user_data_length(mysql_row);
    if (data_length > 0) {
      column.read_user_data(data_ptr, data_length, mysql_row, mysql_row_length); // ⑧ 深拷贝
    }
    new (cell) Cell{is_null, data_length, data_ptr};                  // ⑨ placement-new
    ++cell;
    data_ptr += data_length;                                          // ⑩ 无对齐填充，紧凑排列
  }
  return (Result::OK);
}
```

分配公式：`buf_len = 8 + 16N + ΣL_i`。`row.h` 的官方布局文档举的例子说 "in 148 bytes"（7 个 cell ×16 = 112，数据 36），**但那个 148 没算 8 字节长度头，实际分配 156 字节**——这是字节级推导容易漏的一笔。

`Row` 读取分派与导出：

```cpp
inline Cell Row::cell(const Column &column, size_t i) const {
  if (m_data_is_in_mysql_memory) return cell_in_mysql_memory(column);  // 现场解析 record[0]
  else                           return cell_in_row(i);                  // 读 Cell 数组
}
inline Cell Row::cell_in_mysql_memory(const Column &column) const {
  return Cell{column.read_is_null(m_ptr),
              column.read_user_data_length(m_ptr),
              column.get_user_data_ptr(m_ptr)};
}
inline Cell *Row::cells() const {
  return reinterpret_cast<Cell *>(m_ptr + sizeof(size_t));
}
inline size_t Row::buf_length() const {
  return *reinterpret_cast<size_t *>(m_ptr);
}
inline Row::~Row() {
  if (!m_data_is_in_mysql_memory && m_ptr != nullptr) {
    m_allocator->deallocate(m_ptr, buf_length());   // 仅释放自持缓冲区
  }
}

/* src/row.cc —— 导出回 server 的 record[0] */
void Row::copy_to_mysql_row(const Columns &columns, unsigned char *mysql_row,
                            size_t mysql_row_length) const {
  for (size_t i = 0; i < columns.size(); ++i) {
    const Column &column = columns[i];
    const Cell &cell = cells()[i];
    /* No need to copy the BLOB memory as the row will remain valid
     * till next operation. */
    column.write_is_null(cell.is_null(), mysql_row, mysql_row_length);
    column.write_user_data_length(cell.data_length(), mysql_row, mysql_row_length);
    column.write_user_data(cell.is_null(), cell.data(), cell.data_length(),
                           mysql_row, mysql_row_length);
  }
}
```

`sizeof(Row) = 24 B`（8 指针 + 1 bool + 7 padding + 8 指针）；加上 `Storage` 的 1 B meta 并对齐到 8，`m_bytes_used_per_element = 32`，所以变长表每页 `floor(65520/32) = 2047` 个元素。`Storage` 把元素当 `void`，不会自动调析构，因此 `Table::~Table()` 必须显式遍历 `~Row()`。

### 3.4 Indexed_cells：16 字节的"键解释器"，不打包新 key

```cpp
/* include/temptable/include/temptable/indexed_cells.h */
/** Indexed cells represent one or more cells that are covered by an index. */
class Indexed_cells {
  enum class Data_location : uint8_t {
    MYSQL_BUF_INDEX_READ,   // index_read() 输入 key 缓冲区
    MYSQL_BUF_WRITE_ROW,    // Storage 里的原始 record[0] 副本（全定长表）
    ROW,                    // temptable::Row
  };
  Data_location m_data_location;   // 1B
  uint8_t m_number_of_cells;       // 1B
  uint16_t m_length;               // 2B（仅 INDEX_READ 用）
  union {
    const unsigned char *m_mysql_buf;
    const Row *m_row;
  };                               // 8B
};
```

`sizeof = 16 B`；两个 `static_assert` 保证 `m_number_of_cells` 装得下 `MAX_REF_PARTS=16`、`m_length` 装得下 `MAX_KEY_LENGTH=3072`。

**名字里的 indexed 是指"被索引覆盖"**，不是"已建索引的字节"；而且 cell 数可以**减少**用于前缀查找：

```cpp
  /** Set the number of indexed cells. It only makes sense to reduce the number
   * in order to compare less cells for the purposes of prefix search. We treat
   * (10) == (10, 20). */
  void number_of_cells(size_t n);
```

三个构造对应三种数据来源（键由 server 按 `KEY_PART_INFO` 打包好，TempTable 自己**不生成 key 字节**）：

```cpp
/* src/indexed_cells.cc */
// ① index_read() 的输入 key（前缀搜索可能只给部分 key part）
Indexed_cells::Indexed_cells(const unsigned char *mysql_search_cells,
                             uint16_t mysql_search_cells_length, const Index &index)
    : m_data_location(Data_location::MYSQL_BUF_INDEX_READ),
      m_number_of_cells(0), m_length(mysql_search_cells_length),
      m_mysql_buf(mysql_search_cells) {
  const KEY &mysql_index = index.mysql_index();
  uint16_t taken_length = 0;
  for (size_t i = 0; i < mysql_index.user_defined_key_parts; ++i) {
    const uint16_t length_with_current_cell =
        taken_length + mysql_index.key_part[i].store_length;
    if (length_with_current_cell > mysql_search_cells_length) break;
    ++m_number_of_cells;
    taken_length = length_with_current_cell;
  }
}
// ② 全定长表的 Storage 元素
Indexed_cells::Indexed_cells(const unsigned char *mysql_row, const Index &index)
    : m_data_location(Data_location::MYSQL_BUF_WRITE_ROW),
      m_number_of_cells(index.number_of_indexed_columns()), m_mysql_buf(mysql_row) {}
// ③ 变长表的 Row
Indexed_cells::Indexed_cells(const Row &row, const Index &index)
    : m_data_location(Data_location::ROW),
      m_number_of_cells(index.number_of_indexed_columns()), m_row(&row) {}
```

`cell_from_mysql_buf_index_read()` 按 `store_length - length` 解析每段 key 的头部：

| `store_length - length` | 段布局（低→高） | `is_null` | `data_length` | `data` |
|---|---|---|---|---|
| 0 | `[data ...]`（定长 NOT NULL，如 INT） | false | `key_part.length` | `p` |
| 1 | `[NULL?][data ...]`（定长可 NULL） | `p[0]!=0` | `key_part.length` | `p+1` |
| 2 | `[len_lo][len_hi][data ...]`（VAR 且 NOT NULL） | false | `p[0]\|p[1]<<8` | `p+2` |
| 3 | `[NULL?][len_lo][len_hi][data ...]` | `p[0]!=0` | `p[1]\|p[2]<<8` | `p+3` |

```cpp
/* src/indexed_cells.cc —— 节选 */
  const size_t user_data_offset_in_cell =
      mysql_key_part->store_length - mysql_key_part->length;   // 0/1/2/3
  uint16_t data_length;
  switch (user_data_offset_in_cell) {
    case 0:  /* No is-NULL-byte (defined as NOT NULL), no length bytes. */
    case 1:  /* is-NULL-byte (can be NULL), no length bytes. */
      data_length = mysql_key_part->length; break;
    case 2:  /* No is-NULL-byte, 2 bytes for length. */
      data_length = p[0] | (static_cast<uint16_t>(p[1]) << 8); break;
    case 3:  /* is-NULL-byte, 2 bytes for length. */
      data_length = p[1] | (static_cast<uint16_t>(p[2]) << 8); break;
    default: my_abort();
  }
  const unsigned char *data = p + user_data_offset_in_cell;
  const uint16_t remaining = m_length - user_data_offset_in_buf;
  if (data_length > remaining) data_length = remaining;   // 最后一个 cell 可能不完整
  return Cell{is_null, data_length, data};
```

`Indexed_column` 记录"索引第 i 列 ↔ 表第几列"的映射与前缀长度：

```cpp
/* include/temptable/include/temptable/indexed_column.h */
class Indexed_column {
  uint16_t m_mysql_field_index;
  uint32_t m_prefix_length;
  Cell_calculator m_cell_calculator;
};
inline Indexed_column::Indexed_column(const KEY_PART_INFO &mysql_key_part)
    : m_mysql_field_index(static_cast<uint16_t>(
          mysql_key_part.field->field_index())),
      m_prefix_length(mysql_key_part.length),
      m_cell_calculator(mysql_key_part) {}

/* src/indexed_cells.cc —— 从索引列跳回表列，并处理前缀索引 */
  const size_t cell_index_in_row = indexed_column.field_index();
  const auto &column = index.table().columns().at(cell_index_in_row);
  const Cell &row_cell = row.cell(column, cell_index_in_row);
  /* Lower row_cell.data_length() in case we have a prefix index, e.g.:
   * CREATE TABLE t (c CHAR(16), INDEX c(10)); */
  const uint32_t data_length =
      std::min(row_cell.data_length(), indexed_column.prefix_length());
  return Cell{row_cell.is_null(), data_length, row_cell.data()};
```

导出路径按 `Data_location` 三选一（`Indexed_cells::export_row_to_mysql`）：

```cpp
  if (m_data_location == Data_location::MYSQL_BUF_INDEX_READ) {
    my_abort();                                              // 输入 key 不能当整行导出
  } else if (m_data_location == Data_location::MYSQL_BUF_WRITE_ROW) {
    memcpy(mysql_row, m_mysql_buf, mysql_row_length); return;   // 全定长：整行 memcpy
  } else if (m_data_location == Data_location::ROW) {
    m_row->copy_to_mysql_row(columns, mysql_row, mysql_row_length); return;
  }
```

`Indexed_cells::row()` 返回 `Storage::Element*`（`MYSQL_BUF_WRITE_ROW` 时是 `m_mysql_buf`，`ROW` 时是 `m_row`），`Table::indexes_remove()` 用它在一堆重复键里按**指针身份**定位被删行。

### 3.5 数据表示层字节布局总图

```
① server 的 TABLE::record[0]（write_row 格式，定长占位）
   [null_bitmap][INT 4B][CHAR(16) 16B（含尾空格）][VARCHAR 长度头 1/2B + N 字节][BLOB 长度头 + 指针槽 8B]
                                          │
                          构造期只算偏移，不读数据
                                          ▼
② Columns（每列 16 B 描述符）
   [nullable|is_blob|null_bitmask|length_bytes_size][length 或 offset][null_byte_offset][user_data_offset]
                                          │
                   Row::cell_in_mysql_memory(column) 现场解析
                                          ▼
③ Cell（16 B，align 8）= [bool is_null][uint32 data_length][const uchar* data]
   只指向 ① 或 ⑤ 的数据，不拷贝
                                          │
              ┌───────────────────────────┴────────────────────────────┐
              ▼ 全定长表（is_field_type_fixed_size 全 true）             ▼ 变长表
   ④ Storage 元素 = 整行 record[0] 的 memcpy               ⑤ Row 对象（24 B）+ 自持缓冲区
      【无 Row、无 Cell 数组】                                 [0..7]   size_t buf_len = 8+16N+ΣL
                                                            [8..8+16N) Cell[N]
                                                            [..]       各列有效数据紧凑排列
                                                            （BLOB 内容也被深拷进来）
                                          │
                                          ▼
   ⑥ Indexed_cells（16 B）= [Data_location 1B][number_of_cells 1B][length 2B][union ptr 8B]
      三种来源：index_read 的 key buffer / ④ 的元素 / ⑤ 的 Row
      → cell(i, index) 按 Indexed_column 的 field_index / prefix_length 取出 Cell
```

**「定长行零拷贝」的确切边界**（三条同时满足）：① 表级 `is_field_type_fixed_size()` 全为 true；② `rec_buff_length < 65520`（否则 `TOO_BIG_ROW`）；③ 走的是 `Table::insert` 的 `memcpy` 分支。只要有一列是 VARCHAR/BLOB/JSON/GEOMETRY，整张表就退化为「Row 对象 + 每列深拷贝」，`Row` 对象本身仍只有 24 B，但每行多一次 `Allocator::allocate(buf_len)` 与一次 memcpy。

---

## 四、索引与游标：三种 Index、Cell_calculator、Cursor

### 4.1 三种索引实现与容器

> **这段在做什么**：`Table::indexes_create()` 按 server 给的 `KEY::algorithm` 与 `HA_NOSAME` 标志，把索引分派到三个派生类之一；RTREE/FULLTEXT/SE_SPECIFIC 直接 `DBUG_ABORT()`。

```cpp
/* src/table.cc —— Table::indexes_create */
void Table::indexes_create() {
  assert(m_index_entries.empty());
  const size_t number_of_indexes = m_mysql_table_share->keys;
  m_index_entries.reserve(number_of_indexes);
  for (size_t i = 0; i < number_of_indexes; ++i) {
    const KEY &mysql_index = m_mysql_table_share->key_info[i];
    switch (mysql_index.algorithm) {
      case HA_KEY_ALG_BTREE:
        append_new_index<Tree>(mysql_index);
        break;
      case HA_KEY_ALG_HASH:
        if (mysql_index.flags & HA_NOSAME) {
          append_new_index<Hash_unique>(mysql_index);
        } else {
          append_new_index<Hash_duplicates>(mysql_index);
        }
        break;
      case HA_KEY_ALG_SE_SPECIFIC:
      case HA_KEY_ALG_RTREE:
      case HA_KEY_ALG_FULLTEXT:
        DBUG_ABORT();
    }
  }
}

/* include/temptable/include/temptable/containers.h */
/** The container used by tree unique and non-unique indexes. */
typedef std::multiset<Indexed_cells, Indexed_cells_less,
                      Allocator<Indexed_cells>>
    Tree_container;
/** The container used by hash non-unique indexes. */
typedef std::unordered_multiset<Indexed_cells, Indexed_cells_hash,
                                Indexed_cells_equal_to,
                                Allocator<Indexed_cells>>
    Hash_duplicates_container;
/** The container used by hash unique indexes. */
typedef std::unordered_set<Indexed_cells, Indexed_cells_hash,
                           Indexed_cells_equal_to, Allocator<Indexed_cells>>
    Hash_unique_container;

static_assert(
    std::is_same<Hash_duplicates_container::const_iterator,
                 Hash_unique_container::const_iterator>::value,
    "Duplicates and unique hash tables must have the same iterator type.");
```

四点：

1. 用 **set 家族而非 map 家族**——键与"值"合一：`Indexed_cells` 既是排序/哈希键，又通过 `row()` 携带行指针
2. 全部绑定引擎自定义 `Allocator`，因此索引节点内存也计入 `tmp_table_size` / `temptable_max_ram` 配额
3. `static_assert` 保证 unique/non-unique 哈希迭代器同型，`Cursor` 只需存一种迭代器
4. `Tree` 用 `std::multiset`（典型红黑树）**同时服务唯一/非唯一 BTREE**，靠 `m_allow_duplicates` 在插入时做唯一性检查；哈希桶初值 `INDEX_DEFAULT_HASH_TABLE_BUCKETS = 1024`

默认算法是 HASH（点查 O(1)）：

```cpp
ha_key_alg Handler::get_default_index_algorithm() const { return HA_KEY_ALG_HASH; }
bool Handler::is_index_algorithm_supported(ha_key_alg algorithm) const {
  return algorithm == HA_KEY_ALG_BTREE || algorithm == HA_KEY_ALG_HASH;
}
```

**为什么不用 B+ 树**（源码没有直说，以下可从结构推出）：引擎纯内存、无 buffer pool / 页 IO 抽象；行存储是 64 KiB 分页连续内存而非索引组织表；默认走 O(1) 点查（hash 语义刻意对齐 MEMORY 的 `hp_hashnr()`）；有序/范围需求用现成 `std::multiset` 的 `lower_bound/upper_bound` 就够，元素量还受 `tmp_table_size` 限制；索引项是轻量解释器而非定长键副本，B+ 树的定长键槽/页内二分/前缀压缩都不必要。

### 4.2 三个 `insert` 的完整实现

```cpp
/* src/index.cc —— Tree::insert */
Result Tree::insert(const Indexed_cells &indexed_cells,
                    Cursor *insert_position) {
  bool ok_to_insert;
  if (m_allow_duplicates) {
    ok_to_insert = true;
  } else {
    /* Duplicates not allowed. See if `indexed_cells` is already in the tree. */
    auto pos = m_tree.lower_bound(indexed_cells);
    /* `pos` points to the first element (counting from smallest to
     * largest) that is greater or equal to `indexed_cells`. */
    if (pos == m_tree.end()) {
      ok_to_insert = true;
    } else {
      /* indexed_cells <= *pos */
      if (m_tree.key_comp()(indexed_cells, *pos)) {
        ok_to_insert = true;                  // indexed_cells < *pos
      } else {
        ok_to_insert = false;                 // indexed_cells == *pos
      }
    }
  }
  if (ok_to_insert) {
    Container::iterator it;
    try { it = m_tree.emplace(indexed_cells); }
    catch (Result ex) { return ex; }
    *insert_position = Cursor(it);
    return Result::OK;
  }
  return Result::FOUND_DUPP_KEY;
}

/* src/index.cc —— Hash_duplicates::insert */
Result Hash_duplicates::insert(const Indexed_cells &indexed_cells,
                               Cursor *insert_position) {
  Container::iterator it;
  try { it = m_hash_table.emplace(indexed_cells); }
  catch (Result ex) { return ex; }
  *insert_position = Cursor(it);
  return Result::OK;               // unordered_multiset 允许等价键，永不冲突
}

/* src/index.cc —— Hash_unique::insert */
Result Hash_unique::insert(const Indexed_cells &indexed_cells,
                           Cursor *insert_position) {
  std::pair<Container::iterator, bool> r;
  try { r = m_hash_table.emplace(indexed_cells); }
  catch (Result ex) { return ex; }
  auto &pos = r.first;
  const bool new_element_inserted = r.second;
  if (!new_element_inserted) return Result::FOUND_DUPP_KEY;
  *insert_position = Cursor(pos);
  return Result::OK;
}
```

| 维度 | `Tree` | `Hash_duplicates` | `Hash_unique` |
|---|---|---|---|
| 容器 | `std::multiset` | `std::unordered_multiset` | `std::unordered_set` |
| 唯一性判定 | 手工 `lower_bound` + `key_comp()` | 无 | `emplace` 的 `pair.second` |
| 重复键返回 | `FOUND_DUPP_KEY` | 永远 `OK` | `FOUND_DUPP_KEY` |
| 分配失败 | `catch (Result ex) { return ex; }` | 同左 | 同左 |

`Result::FOUND_DUPP_KEY = HA_ERR_FOUND_DUPP_KEY`，`DBUG_RET(result)` 原样回传给 server——这就是 `INSERT IGNORE` / `INSERT ... ON DUPLICATE KEY` 在临时表上去重的底层来源。

非唯一索引的同键多行：HASH 用 `equal_range` 得到 `[first, after_last)`，TREE 用 `lower_bound` + `upper_bound`；`Table::indexes_remove` 在区间内线性比对 `c.row() == row` 的指针身份。注意"同键"是**前缀相等**：`Indexed_cells::compare` 只比较 `min(lhs_num, rhs_num)` 个 cell，所以 `(10,15) == (10,15,23)`。

### 4.3 `Index::Lookup` 与 `Cursor`

```cpp
/* include/temptable/include/temptable/index.h */
  /** Index lookup (search) result. */
  enum class Lookup {
    /** The searched for indexed cells were found and the cursor is positioned
     * on them. */
    FOUND,
    /** The searched for indexed cells were not found and the cursor is
     * positioned on the next indexed cells in index order. */
    NOT_FOUND_CURSOR_POSITIONED_ON_NEXT,
    /** The searched for indexed cells were not found and the cursor
     * position is undefined. */
    NOT_FOUND_CURSOR_UNDEFINED,
  };
```

| 值 | 谁产生 | 用途 |
|---|---|---|
| `FOUND` | 三种 | 命中，`first` 指向第一个匹配项（有重复键时） |
| `NOT_FOUND_CURSOR_POSITIONED_ON_NEXT` | **只有 `Tree`** | `HA_READ_KEY_OR_NEXT` 的语义基础 |
| `NOT_FOUND_CURSOR_UNDEFINED` | 三种 | 无后继（`end()`），游标不可用 |

`Cursor`（`cursor.h`）是对容器 `const_iterator` 的**类型擦除包装**：内部按 HASH/TREE 存一个 union 化的迭代器，对外只提供 `operator++/--`、`row()`、`export_row_to_mysql()`、`is_positioned()`、`unposition()`。`Handler` 侧有两套互斥游标：

```cpp
/* include/temptable/include/temptable/handler.h —— Handler 私有成员 */
  Table *m_opened_table;
  Block *m_shared_block;
  Storage::Iterator m_rnd_iterator;        // 插入序扫描
  bool m_rnd_iterator_is_positioned;
  Cursor m_index_cursor;                   // 索引扫描
  size_t m_index_read_number_of_cells;     // index_read 只给了前 N 个 key part
  size_t m_deleted_rows;
```

`Handler::position()` / `update_row()` 都有 `assert(m_rnd_iterator_is_positioned → !m_index_cursor.is_positioned())`。`m_index_read_number_of_cells` 供 `index_next_same` 把当前行的 cell 数降到与 `index_read()` 输入一致，实现前缀比较：

```cpp
/* src/handler.cc —— index_next_conditional 节选 */
    Indexed_cells indexed_cells_previous = m_index_cursor.indexed_cells();
    /* Lower the number of cells to what was given to `index_read()`. */
    indexed_cells_previous.number_of_cells(m_index_read_number_of_cells);
    ...
    const Indexed_cells_equal_to comparator{index};
    ok = comparator(indexed_cells_previous, indexed_cells_current);
```

### 4.4 `Cell_calculator`：把 server 的 `CHARSET_INFO` 接进引擎

> **这段在做什么**：建索引时按每个 `KEY_PART_INFO` 构造一次计算器，运行期比较/hash 全走它；三种 Mode 决定是纯字节比较、走 collation、还是多字节前缀键。没有虚表、没有工厂、没有每行动态分配。

```cpp
/* include/temptable/include/temptable/cell_calculator.h */
class Cell_calculator {
 public:
  Cell_calculator() = default;                              // for std::array in Index
  explicit Cell_calculator(const KEY_PART_INFO &mysql_key_part);
  explicit Cell_calculator(const Field *mysql_field);
  size_t hash(const Cell &cell) const;
  int compare(const Cell &lhs, const Cell &rhs) const;
 private:
  enum class Mode : uint8_t { BINARY, CHARSET, CHARSET_AND_CHAR_LENGTH };
  static const CHARSET_INFO *field_charset(const Field &field);
  const Field *m_mysql_field;          // 借用 server 的 Field*
  const CHARSET_INFO *m_cs;            // NULL for binary mode
  Mode m_mode;
  bool m_is_space_padded;              // CHAR 列
  uint32_t m_char_length;              // 仅 CHARSET_AND_CHAR_LENGTH
};

inline Cell_calculator::Cell_calculator(const KEY_PART_INFO &mysql_key_part)
    : m_mysql_field(mysql_key_part.field),
      m_cs(field_charset(*m_mysql_field)),
      m_is_space_padded(m_mysql_field->key_type() == HA_KEYTYPE_TEXT),
      m_char_length(0) {
  /* Mimic hp_hashnr() from storage/heap/hp_hash.c. */
  if (m_cs != nullptr) {
    /* Decide if we should use my_charpos. */
    bool use_char_length = (m_cs->mbmaxlen > 1) &&
                           (mysql_key_part.key_part_flag & HA_PART_KEY_SEG);
    if (use_char_length) {
      m_char_length = mysql_key_part.length / m_cs->mbmaxlen;
      m_mode = Mode::CHARSET_AND_CHAR_LENGTH;
    } else {
      m_mode = Mode::CHARSET;
    }
  } else {
    m_mode = Mode::BINARY;
  }
}

inline const CHARSET_INFO *Cell_calculator::field_charset(const Field &field) {
  /* Decide if we should use charset+collation for comparisons, or rely on
   * pure binary data. */
  switch (field.key_type()) {
    case HA_KEYTYPE_TEXT:
    case HA_KEYTYPE_VARTEXT1:
    case HA_KEYTYPE_VARTEXT2:
    case HA_KEYTYPE_VARBINARY1:
    case HA_KEYTYPE_VARBINARY2:
      if (field.is_flag_set(ENUM_FLAG) || field.is_flag_set(SET_FLAG)) {
        return &my_charset_bin;
      } else {
        return field.charset_for_protocol();
      }
    default:
      return nullptr;                    // 数值/日期/时间/BIT → BINARY
  }
}
```

几个关键结论：

- `Mode::CHARSET` **不等于"非二进制字符集"**：`VARBINARY` / `BINARY CHAR` / `ENUM` / `SET` 也会拿到 `&my_charset_bin`，仍走 CHARSET 分支，只是 collation 是 bin
- `m_is_space_padded` 只在 `HA_KEYTYPE_TEXT`（非 binary 的 `Field_string`）为真；VARCHAR 是 `VARTEXT1/2`，不算 padded
- 计算器只在 `Index::Index()` 里用 placement-new 构造一次（`std::array<Indexed_column, MAX_REF_PARTS>`，`MAX_REF_PARTS = 16`）

比较与 hash 的核心：

```cpp
/* compare() 末尾 */
  /* If the field is space padded but collation do not want to use
   * the padding it is required to strip the spaces from the end. */
  if (m_is_space_padded && (m_cs->pad_attribute == NO_PAD)) {
    lhs_length = m_cs->cset->lengthsp(m_cs, (const char *)lhs_data, lhs_length);
    rhs_length = m_cs->cset->lengthsp(m_cs, (const char *)rhs_data, rhs_length);
  }
  return m_cs->coll->strnncollsp(m_cs, lhs_data, lhs_length, rhs_data, rhs_length);

/* BINARY 分支：整体委托回 server 的 Field */
  if (m_mode == Mode::BINARY) {
    return const_cast<Field *>(m_mysql_field)->key_cmp(lhs_data, rhs_data);
  }

/* NULL 处理：NULL < 非 NULL，双 NULL 相等；NULL 的 hash 恒为 1 */
  if (lhs.is_null()) { if (rhs.is_null()) return 0; else return -1; }
  else               { if (rhs.is_null()) return 1; }

/* hash() 核心 */
  if (m_mode == Mode::BINARY) {
    return murmur3_32(data, data_length, 0);
  } else if (m_mode == Mode::CHARSET) {
    length = data_length;
  } else if (m_mode == Mode::CHARSET_AND_CHAR_LENGTH) {
    length = std::min((size_t)data_length,
                      (size_t)my_charpos(m_cs, data, data + data_length, m_char_length));
  }
  if (m_is_space_padded && (m_cs->pad_attribute == NO_PAD)) {
    length = m_cs->cset->lengthsp(m_cs, (const char *)data, length);
  }
  uint64 h1 = 1;
  uint64 h2 = 4;
  m_cs->coll->hash_sort(m_cs, data, length, &h1, &h2);  // 模仿 hp_hashnr()
  return h1;
```

**TempTable 绕过任何 wrapper，直接调 `m_cs->coll->strnncollsp` / `hash_sort`**（`m_ctype.h` 里没有全局 `my_strnncollsp()`，只有具体 collation 实现函数注册到 `CHARSET_INFO::coll` 的函数指针）。因此大小写不敏感、重音、PAD_SPACE 语义 100% 由 server 层 charset 决定；`m_cs` 只是借用 `field.charset_for_protocol()` 的指针，生命周期依赖 `TABLE_SHARE` 比 `Index` 更久。

`hash_sort` 的契约（`m_ctype.h` 注释）：*"This hash must preserve equality under the given collation, so that a=b => H(a)=H(b)"*——这就是 case-insensitive collation 下 hash 索引不漏查的原因；也因此 **hash 前同样必须做 `lengthsp` 去尾空格**，否则 `'a'` 与 `'a '` 在 NO_PAD 下比较相等却 hash 不同。源码里有一段特意**不写** `if (data_length == 0) return 0;` 的注释：PAD_SPACE 下 `''` 与 `' '` 必须同 hash。

`Indexed_cells_hash` 把各 cell 的 hash 组合：

```cpp
/* src/indexed_cells.cc */
  for (size_t i = 0; i < number_of_cells; ++i) {
    const Cell &cell = indexed_cells.cell(i, m_index);
    const auto &calculator = m_index.indexed_column(i).cell_calculator();
    const size_t cell_hash = calculator.hash(cell);
    my_hash_combine(h, cell_hash);
  }
```

比较链：`Indexed_cells_less::operator()` → `lhs.compare(rhs, m_index) < 0`；`Indexed_cells::compare()` 逐 cell 调 `index.indexed_column(i).cell_calculator().compare(...)`，且只比较 `min(lhs_num, rhs_num)` 个 cell（前缀搜索语义）。

> 一个可直接引用的工程细节：`hash()` 与 `Indexed_cells::row()` 里刻意用 if-else 而非 switch，源码注释记录了原因——规避 "Studio 12.5 Sun C++ 5.14" 编译器把 `my_abort()` 落进 BINARY 分支的 bug。

### 4.5 `Table` 的增 / 删 / 改与 `m_insert_undo`

> **这段在做什么**：`Table::insert` 保证"要么整行 + 所有索引都成功，要么状态不变"；多索引靠 `m_insert_undo` 这个 `Cursor` 栈回滚已成功的插入。

```cpp
/* src/table.cc */
Result Table::insert(const unsigned char *mysql_row) {
  Storage::Element *row;
  try { row = m_rows.allocate_back(); } catch (Result ex) { return ex; }

  Result ret;
  if (m_all_columns_are_fixed_size) {
    memcpy(row, mysql_row, m_mysql_row_length);
  } else {
    new (row) Row(mysql_row, &m_allocator);
    ret = static_cast<Row *>(row)->copy_to_own_memory(m_columns,
                                                      m_mysql_row_length);
    if (ret != Result::OK) {
      static_cast<Row *>(row)->~Row();
      m_rows.deallocate_back();
      return ret;
    }
  }

  if (!indexed()) { return Result::OK; }

  ret = indexes_insert(row);
  if (ret != Result::OK) {
    if (!m_all_columns_are_fixed_size) { static_cast<Row *>(row)->~Row(); }
    m_rows.deallocate_back();
  }
  return ret;
}

Result Table::indexes_insert(Storage::Element *row) {
  Result ret = Result::OK;
  assert(m_insert_undo.empty());
  for (auto &entry : m_index_entries) {
    Index *index = entry.m_index;
    Cursor insert_position;
    Indexed_cells indexed_cells =
        m_all_columns_are_fixed_size
            ? Indexed_cells{static_cast<unsigned char *>(row), *index}
            : Indexed_cells{*static_cast<Row *>(row), *index};
    ret = index->insert(indexed_cells, &insert_position);
    if (ret != Result::OK) { break; }
    /* Only bother with postponing undo operations if we have more than one
     * index. ... */
    if (m_index_entries.size() > 1) {
      m_insert_undo.emplace_back(insert_position);
    }
  }
  if (ret != Result::OK) {
    /* Undo the above insertions. */
    for (size_t i = 0; i < m_insert_undo.size(); ++i) {
      Index *index = m_index_entries[i].m_index;
      const Cursor &target = m_insert_undo[i];
      index->erase(target);
    }
  }
  m_insert_undo.clear();
  return ret;
}
```

要点：

1. 索引里的 `Indexed_cells` **不拷贝键数据**，只是对刚写入 `m_rows` 那一行的引用（全定长 → `MYSQL_BUF_WRITE_ROW` 指向 Storage 元素；变长 → `ROW` 指向 `Row`）
2. `m_insert_undo` 是 `std::vector<Cursor, Allocator<Cursor>>`，构造时 `reserve(number_of_indexes)` 避免运行时分配失败
3. 单索引时无需记录（没有"已成功但需撤销"的前置插入）；多索引时第 k 个失败（唯一键冲突或 `Allocator` 抛 `Result`），前 k-1 个按 `m_insert_undo[i] ↔ m_index_entries[i]` 下标一一撤销
4. 回滚后 `Table::insert` 再 `~Row()` + `deallocate_back()`，实现 `table.h` 契约：*"If something else than Result::OK is returned, then the state of the table and its indexes is unchanged"*

删除：

```cpp
/* src/table.cc —— Table::remove / indexes_remove */
  if (indexed()) {
    Result ret = indexes_remove(*victim_position);
    if (ret != Result::OK) { return ret; }
  }
  if (!m_all_columns_are_fixed_size) {
    Row *row = reinterpret_cast<Row *>(*victim_position);
    row->~Row();
  }
  m_rows.erase(victim_position);

/* indexes_remove 节选 —— 同键多行要按指针身份定位 */
    if (index->lookup(cells, &first, &after_last) != Index::Lookup::FOUND) {
      result = Result::TABLE_CORRUPT; break;
    }
    /* We have one or more matching entries in this index. We have to delete
     * the one that points `*victim_position` inside m_rows. */
    bool found = false;
    for (Cursor c = first; c != after_last; ++c) {
      if (c.row() == row) { found = true; index->erase(c); break; }
    }
    if (!found) { result = Result::TABLE_CORRUPT; break; }
```

**更新有一个硬限制**（由真实 bug 驱动的决策）：

```cpp
/* src/table.cc —— Table::update */
  /* Index update is unsupported.
  See bug #27978968: TEMPTABLE::TABLE::UPDATE MAY CORRUPT THE TABLE
  for a commit that removed the support (as at that moment it was a dead code). */
  if (indexed()) {
    if (is_index_update_needed(mysql_row_old, mysql_row_new)) {
      assert(false);
      my_error(ER_CHECK_NOT_IMPLEMENTED, MYF(0), "update of indexes");
      return Result::UNSUPPORTED;
    }
  }
  Row tmp_row(mysql_row_new, &m_allocator);
  ... /* copy_to_own_memory */
  if (m_all_columns_are_fixed_size) memcpy(target_row, mysql_row_new, ...);
  else Row::swap(*reinterpret_cast<Row *>(target_row), tmp_row);
```

⇒ **只要索引列发生变化就直接拒绝更新**（`Result::UNSUPPORTED`），不对索引做增量维护。非索引列变化则靠 `Row::swap()` 换入新行，旧缓冲区随 `tmp_row` 析构释放。这与 WL#8117 的"支持改变行大小的 UPDATE"是有落差的，属于已知限制。

`Handler::info()` 把这些统计交给优化器：

```cpp
  stats.deleted = m_deleted_rows;
  stats.records = m_opened_table->number_of_rows();   // Storage::size()，精确
  stats.table_in_mem_estimate = 1.0;
  for (uint i = 0; i < table->s->keys; ++i)
    key->set_in_memory_estimate(1.0);
```

配合 `table_flags()` 里的 `HA_STATS_RECORDS_IS_EXACT | HA_COUNT_ROWS_INSTANT`，行数与内存估计都是精确/即时的。

---

## 五、表对象与并发：分片 KV 存储、lock-free 池、handler 契约

### 5.1 为什么需要 KV store：纯内存引擎没有文件、没有 DD

TempTable 表**不落盘、不进数据字典**，但 `create()` 与后续 `open()/close()/delete_table()` 之间必须在进程内共享同一个 `Table` 对象，因此按表名建索引：

```cpp
/* src/handler.cc —— 文件级静态全局 */
/** Key-value store containing all tables for all existing connections. */
static Sharded_key_value_store<KV_STORE_SHARDS_COUNT> kv_store_shard;

/* Handler::create */
  auto &kv_store = kv_store_shard[thd_thread_id(ha_thd())];
  const auto insert_result = kv_store.emplace(
      std::piecewise_construct, std::forward_as_tuple(table_name),
      std::forward_as_tuple(mysql_table, m_shared_block,
                            all_columns_are_fixed_size, per_table_limit));
```

`open()` 只存裸指针，`Table` 仍在 `unordered_map` 节点里（节点式容器保证引用稳定）；`close()` 把指针清空但**不从 KV store 删除表**；`delete_table()` 才 `erase`。`delete_table` 遇到"正被打开的表"返回 `Result::UNSUPPORTED`。

```cpp
/* include/temptable/include/temptable/kv_store.h */
template <typename Lock,
          template <typename...> class KeyValueImpl = std::unordered_map>
class Key_value_store : public Key_value_store_logger<..., DEBUG_BUILD> {
  using Exclusive_or_shared_lock =
      std::conditional_t<std::is_same<Lock, std::shared_timed_mutex>::value,
                         std::shared_lock<Lock>, std::lock_guard<Lock>>;
  using Key_value_store_impl = KeyValueImpl<std::string, Table>;   // value 是 Table 本体，不是指针
  Key_value_store_impl m_kv_store;
  Lock m_lock;
```

| 方法 | 实现 |
|---|---|
| `emplace` | `lock_guard` → `dbug_print()` → `log(Event::EMPLACE)` → `m_kv_store.emplace(args...)` |
| `find` | `Exclusive_or_shared_lock`（`shared_timed_mutex` 时用共享锁）→ 命中返回 `&iter->second`，否则 `nullptr`；**不记日志事件** |
| `erase` | 独占锁 → `dbug_print()` → `log(Event::ERASE)` → `erase(key)` |

`Exclusive_or_shared_lock` 用 `std::conditional_t` 只对**字面量** `std::shared_timed_mutex` 启用共享锁；换成 `std::shared_mutex` 会退化成独占 `lock_guard`——这是模板类型匹配的细节，容易踩。

**调试设施**（CRTP）：`Key_value_store_logger<T, false>` 在 Release 构建里 `log()`/`dbug_print()` 全 no-op；DEBUG 版本用 `std::vector<Key_value_store_stats>` 记录每次插入/删除时的 `size / bucket_count / load_factor / max_load_factor / max_bucket_count / thread_id`，用于观察 rehash 与分片倾斜。`Sharded_key_value_store_logger<T, DEBUG_BUILD>` 是它的分片版：非 DEBUG 时 `dbug_print()` no-op，DEBUG 时遍历 `m_kv_store_shard` 对每个 shard 调 `stats()`，用 `std::count_if` 统计 `EMPLACE` 数、`removals = size - emplaces`，把 `thread::id` 经 `stringstream` 转成 `to_string` 后打进 `DBUG_PRINT("temptable_api_sharded_kv_store*", ...)`。只在**连接断开时**由 `close_connection` 调 `kv_store_shards_debug_dump()` 倾倒到 DBUG trace；Release 构建编译成空操作。

### 5.2 分片：16384 个 shard，按连接 ID 位与

```cpp
/* include/temptable/include/temptable/constants.h */
constexpr size_t L1_DCACHE_SIZE = CPU_LEVEL1_DCACHE_LINESIZE;
constexpr size_t KV_STORE_SHARDS_COUNT = 16 * 1024;
constexpr size_t SHARED_BLOCK_POOL_SIZE = 16 * 1024;

/* include/temptable/include/temptable/sharded_kv_store.h */
  static_assert(N_SHARDS && !(N_SHARDS & (N_SHARDS - 1)),
                "N_SHARDS template parameter must be a power of two.");
  static constexpr size_t MODULO_MASK = N_SHARDS - 1;
  struct L1_dcache_aligned_kv_store {
    alignas(L1_DCACHE_SIZE) Key_value_store<Lock, KeyValueImpl> shard;
  };
  std::array<L1_dcache_aligned_kv_store, N_SHARDS> m_kv_store_shard;
  Key_value_store<Lock, KeyValueImpl> &operator[](size_t thd_id) {
    return m_kv_store_shard[thd_id & MODULO_MASK].shard;   // 单条按位与代替取模
  }
```

`thd_thread_id(thd)` 返回的是**连接 ID（`my_thread_id`）**，不是 OS pthread id，也不是 `std::thread::id`。设计注释要点：同一 THD id 恒定映射到同一 shard，但取模回绕使**不同 THD 可能落到同一 shard（非双射）**，线程安全仍由该 shard 的 `shared_timed_mutex` 保证。

⇒ **分片不是消除锁，而是把 1 把锁拆成 16384 把**，降低并发连接间锁竞争的概率；位与保证映射是单指令。`POOL_SIZE` 强制 2 的幂正是为此（注释：*"To avoid questionable performance of modulo-arithmetic in its more general form"*）。每个 shard 用 `alignas(L1_DCACHE_SIZE)` 单独包一层，注释强调**这与 `alignas(N) std::array<T, N>` 不同**——前者让每个 shard 独占一条 cache line，消除 false sharing，后者只对齐数组首地址。

### 5.3 `Lock_free_type` 族：编译期选原子类型 + 单次 CAS 的池

`lock_free_type.h` 是 C++17 `std::atomic<T>::is_always_lock_free` 的 **C++14 重写**（参考 P0152R0）。标准只保证 `atomic_flag` 无锁，`std::atomic<T>` 在某些平台允许退化成 mutex，因此要编译期判定：

```cpp
/* include/temptable/include/temptable/lock_free_type.h */
template <typename T, Alignment ALIGN = Alignment::NATURAL,
          template <typename, typename = void> class TypeSelector = Lock_free_type_selector>
struct Lock_free_type {
  using Type = typename TypeSelector<T>::Type;
  std::atomic<Type> m_value;
};
template <typename T, template <typename, typename = void> class TypeSelector>
struct Lock_free_type<T, Alignment::L1_DCACHE_SIZE, TypeSelector> {
  using Type = typename TypeSelector<T>::Type;
  alignas(L1_DCACHE_SIZE) std::atomic<Type> m_value;   // 偏特化：过对齐到 L1 cache line
};
```

`Lock_free_type_selector<T>` 用 `std::enable_if` 做 tag dispatch，对指针/整型分别要求 `ATOMIC_POINTER_LOCK_FREE == 2`、`ATOMIC_LLONG_LOCK_FREE == 2`、`ATOMIC_LONG_LOCK_FREE == 2` 等；`Largest_lock_free_type_selector<T>` 是"尽力选最大"的 `#if/#elif` 阶梯，用 `std::conditional_t<is_unsigned<T>, unsigned X, X>` 保留有符号性——但**生产路径全走严格 selector**，所以请求 `unsigned long long` 的平台若不支持 64 位 always-lock-free 原子会**直接编译失败**，而不是自动降级。另有 clang -m32 把 `ATOMIC_LLONG_LOCK_FREE` 误报为 1 的 workaround（LLVM PR31864/30581）。

`Lock_free_pool<T, POOL_SIZE, ALIGNMENT>` 只是「POOL_SIZE 个独立原子槽」的原语：

```cpp
/* include/temptable/include/temptable/lock_free_pool.h */
  std::array<Lock_free_type<T, ALIGNMENT, TypeSelector>, POOL_SIZE> m_lock_free;
 public:
  using Type = typename Lock_free_type<T, ALIGNMENT, TypeSelector>::Type;
  void store(size_t idx, Type value, std::memory_order order = std::memory_order_seq_cst);
  Type   load(size_t idx, std::memory_order order = std::memory_order_seq_cst) const;
  bool compare_exchange_strong(size_t idx, Type &expected, Type desired,
                               std::memory_order order = std::memory_order_seq_cst) {
    return m_lock_free[idx].m_value.compare_exchange_strong(expected, desired, order);
  }
```

`expected` 是**引用**——CAS 失败时 `std::atomic` 会把槽里真实值写回它，这是下面"重入判定"的基础。默认内存序 `seq_cst`；**没有位图、没有 CAS 循环**（这点常被二手资料写错）。

`Lock_free_shared_block_pool` 给槽值赋予"属主 thd_id"语义：

```cpp
/* include/temptable/include/temptable/shared_block_pool.h */
/** Lock-free pool of POOL_SIZE Block elements.
 *
 * Each Block element in a pool is represented by a slot. Each slot can be
 * either free (default) or occupied. Acquiring the Block is possible only from
 * an empty slot. Releasing the Block makes the slot free again.
 *
 * Acquiring and releasing the Block is done via THD identifier on which,
 * implicitly, modulo-arithmethic is applied in order to pick the right slot.
 * To avoid questionable performance of modulo-arithmetic in its more general
 * form, POOL_SIZE is constrained only to numbers which are power of two. This
 * enables us to implement a modulo operation in single bitwise instruction.
 * ...
 * Given that this pool is envisioned to be used concurrently by multiple
 * threads, both the slot and Block are aligned to the size of CPU L1
 * data-cache. This makes sure that we negate the effect of false-sharing
 * (threads bouncing each ones data from cache).
 */
template <size_t POOL_SIZE>
class Lock_free_shared_block_pool {
  static_assert(POOL_SIZE && !(POOL_SIZE & (POOL_SIZE - 1)),
                "POOL_SIZE template parameter must be a power of two.");
  using Shared_block_slot =
      Lock_free_pool<unsigned long long, POOL_SIZE, Alignment::L1_DCACHE_SIZE>;
  static constexpr Shared_block_slot_element_type FREE_SLOT =
      std::numeric_limits<Shared_block_slot_element_type>::max();   // ULLONG_MAX
  static constexpr size_t MODULO_MASK = POOL_SIZE - 1;
  struct L1_dcache_aligned_block { alignas(L1_DCACHE_SIZE) Block block; };
  std::array<L1_dcache_aligned_block, POOL_SIZE> m_shared_block;
  Shared_block_slot m_slot{FREE_SLOT};

  Block *try_acquire(size_t thd_id) {
    auto slot_idx = thd_id & MODULO_MASK;
    auto slot_thd_id = FREE_SLOT;
    if (m_slot.compare_exchange_strong(slot_idx, slot_thd_id, thd_id)) {
      return &m_shared_block[slot_idx].block;             // FREE → thd_id，抢占成功
    } else if (slot_thd_id == thd_id) {
      return &m_shared_block[slot_idx].block;             // 失败但属主是自己 → 同 THD 重入
    } else {
      return nullptr;                                     // 别的 THD 撞槽，不抢占
    }
  }

  bool try_release(size_t thd_id) {
    auto slot_idx = thd_id & MODULO_MASK;
    if (m_slot.load(slot_idx) == thd_id) {
      auto &block = m_shared_block[slot_idx].block;
      if (!block.is_empty()) {
        if (block.type() == Source::RAM)
          MemoryMonitor::RAM::decrease(block.size());
        else if (block.type() == Source::MMAP_FILE)
          MemoryMonitor::MMAP::decrease(block.size());
        block.destroy();
      }
      m_slot.store(slot_idx, FREE_SLOT);
      return true;
    }
    return false;
  }
};
```

要点：`try_acquire` 是**单次 CAS**，靠 `expected` 被写回真实 owner 区分"自己已占用（可重入）"与"他人占用（返回 `nullptr`）"；`try_release` 是 `load` + `store`，不是 CAS。不同 THD 哈希冲突时后者拿 `nullptr`，`Allocator::allocate` 的三条分支自动退化为全走 `m_state`（见 2.5）——**功能不受影响，只是少了块复用**。

**池中 Block 的完整生命周期**：

```
1. Handler::Handler  : m_shared_block = shared_block_pool.try_acquire(thd_thread_id(ha_thd()))
                       并 thd_set_ha_data(ha_thd(), hton, &shared_block_pool)
2. Handler::create   : forward_as_tuple(..., m_shared_block, ...) 交给 Table
3. Table::Table      : m_allocator(shared_block, m_resource_monitor)
4. Allocator::allocate 首次使用：*m_shared_block = Block(block_size, source)  ← 池内 Block 从 empty 变实
5. 运行期 deallocate 到 remaining_chunks == 0 也刻意不销毁（"Keep the last block alive"）
6. 连接关闭：plugin.cc close_connection → shared_block_pool_release(thd)
             → try_release：递减 RAM/MMAP 全局计数 + block.destroy() + 槽置 FREE_SLOT
```

⇒ **池中 Block 的所有权属于池/连接，不属于 `AllocatorState`**；`Allocator` 只是借用者。这与 `AllocatorState::current_block`（由 state 析构/计数归零释放）是两条独立的生命周期线。步骤 1 里那句 `thd_set_ha_data(..., &shared_block_pool)` 语义上无意义，只为让 server 的 `ha_close_connection()` 愿意回调 `close_connection`——`sql/handler.cc` 的判据是 `thd_get_ha_data(thd, hton)` 非空。

### 5.4 插件注册与 handlerton 标志

```cpp
/* src/plugin.cc */
static handler *create_handler(handlerton *hton, TABLE_SHARE *table_share, bool,
                               MEM_ROOT *mem_root) {
  return new (mem_root) temptable::Handler(hton, table_share);   // placement new
}
static st_mysql_storage_engine temptable_storage_engine = {
    MYSQL_HANDLERTON_INTERFACE_VERSION};
static int init(void *p) {
  handlerton *h = static_cast<handlerton *>(p);
  h->state = SHOW_OPTION_YES;
  h->db_type = DB_TYPE_TEMPTABLE;
  h->create = create_handler;
  h->flags = HTON_ALTER_NOT_SUPPORTED | HTON_CAN_RECREATE | HTON_HIDDEN |
             HTON_NOT_USER_SELECTABLE | HTON_NO_PARTITION |
             HTON_NO_BINLOG_ROW_OPT | HTON_SUPPORTS_EXTENDED_KEYS;
  h->close_connection = close_connection;
  temptable::Allocator<uint8_t>::init();
  return 0;
}
mysql_declare_plugin(temptable) {
    MYSQL_STORAGE_ENGINE_PLUGIN, &temptable_storage_engine, "TempTable",
    PLUGIN_AUTHOR_ORACLE, "InnoDB temporary storage engine",   // 历史遗留描述串
    PLUGIN_LICENSE_GPL,
    init,
    nullptr,   /* check uninstall */
    nullptr,   /* destroy / deinit */
    0x0100,    /* 1.0 */
    nullptr,   /* status variables */
    nullptr,   /* system variables */
    nullptr,   /* config options */
    0,         /* flags */
} mysql_declare_plugin_end;
```

`CMakeLists.txt` 用 `MYSQL_ADD_PLUGIN(temptable ... STORAGE_ENGINE MANDATORY ...)`——**强制内置插件，不能卸载**。`HTON_NOT_USER_SELECTABLE | HTON_HIDDEN` 意味着用户不能 `CREATE TABLE ... ENGINE=TempTable`，只能由 server 内部建（对比 AliSQL Sequence Engine 的 `HTON_HIDDEN`，见 [`../../../feat/sequence_engine.md`](../../../feat/sequence_engine.md)）。

`DB_TYPE_TEMPTABLE` → `temptable_hton` 的绑定在 `sql/handler.cc` 的 `installed_htons[]` 分派里，全局定义在 `sql/mysqld.cc`。

**系统变量不在这个插件里导出**：插件描述符的 `status variables` / `system variables` 都是 `nullptr`；`temptable_max_ram` / `temptable_max_mmap` / `temptable_use_mmap` 实际由 `sql/sys_vars.cc` 静态导出（都是 `GLOBAL_VAR`），变量本体在 `sql/mysqld.cc`。引擎侧只消费：`MemoryMonitor::RAM::threshold()` 读 `temptable_max_ram`，`MMAP::threshold()` 受 `temptable_use_mmap` 控制，`Handler::get_memory_buffer_size()` 也返回 `temptable_max_ram`。

`Block` 与 OS 之间的两个接口函数（`block.h`）：`allocate_from(memory_source, size)` 按 `Source` 分派到 `Memory<Source::RAM>::allocate()` / `Memory<Source::MMAP_FILE>::allocate()`，`deallocate_from()` 反向分派；`memory_source_type()` 从 `Header` 读回该块的来源，供 `block_freed()` 递减对应的 RAM/MMAP 全局计数。`Row::copy_to_own_memory()` 里 `buf_is_inside_another(data, len, m_ptr, buf_len)` 是 debug 断言，校验数据段确实落在自持缓冲区内。

PFS 内存 key 不在 `plugin.cc` 而在 `src/block.cc`，注册链是 `init()` → `Allocator<uint8_t>::init()` → `Block_PSI_init()` → `register_memory("temptable", ...)`；四个仪表入口是 `Block_PSI_track_physical_ram_allocation/deallocation()` 与 `Block_PSI_track_physical_disk_allocation/deallocation()`，分别对应 `memory/temptable/physical_ram` 与 `physical_disk`（另有默认关闭的 `Block_PSI_track_logical_allocation/deallocation()`）：

```cpp
PSI_memory_key mem_key_logical;        // 仅 TEMPTABLE_PFS_MEMORY_COUNT_LOGICAL（默认关闭，~4% 性能损失）
PSI_memory_key mem_key_physical_disk;  // 超过 temptable_max_ram 后的 mmap 文件
PSI_memory_key mem_key_physical_ram;   // malloc / RAM
PSI_memory_info pfs_info[] = {
  {&mem_key_physical_disk, "physical_disk", PSI_FLAG_MEM_COLLECT, 0, PSI_DOCUMENT_ME},
  {&mem_key_physical_ram,  "physical_ram",  PSI_FLAG_MEM_COLLECT, 0, PSI_DOCUMENT_ME},
};
```

补充几个辅助符号：`src/result.cc` 的 `result_to_string()` 只把 `Result` 映射成字符串（如 `"RECORD_FILE_FULL"`），**没有子码、没有原因字段**——这正是 135 无法反推触发原因的根源；`Table::number_of_columns()` 返回 `m_columns.size()`，供 `Handler::info()` 与调试用；`Storage::allocate_back()` 里有一处 `memset`（清空元素 meta 字节），只是页分配时的状态复位。

WL#8117 给出的诊断用法（至今有效）：

```sql
SELECT * FROM performance_schema.memory_summary_global_by_event_name
WHERE event_name LIKE '%temptable%'\G
```

`memory/temptable/physical_disk` 非零即说明**某个时刻到达过 `temptable_max_ram` 阈值**。

**生命周期函数名（以源码为准）**：全仓不存在 `temptable_init` / `temptable_end`。真实的是：进程级 `static int init(void*)`（无 deinit/destroy）、连接级 `static int close_connection(handlerton*, THD*)`、handler 级 `create_handler` / `Handler::Handler` / 默认 `~Handler`、表级 `Handler::create` / `delete_table`。

### 5.5 Handler 契约：哪些实现了、哪些是空壳

`Handler : public ::handler` 全部成员与方法清单（源码 `include/temptable/handler.h`）：

| 分类 | 方法 | 实现要点 |
|---|---|---|
| 构造 | `Handler(handlerton*, TABLE_SHARE*)` | `ref_length = sizeof(Storage::Element*)`（8 B）；`thd_set_ha_data` 触发 close_connection |
| 表生命周期 | `create` / `delete_table` / `open` / `close` / `truncate` / `delete_all_rows` | `create` 定长检查 + `kv_store.emplace`；`open` 只存裸指针；`close` 不清 KV |
| 表扫描 | `rnd_init` / `rnd_next` / `rnd_pos` / `rnd_end` / `position` | 见下 |
| 索引 | `index_init` / `index_read` / `index_next` / `index_next_same` / `index_next_conditional` / `index_read_last` / `index_prev` / `index_end` | `index_read` 按 `find_flag` 分 5 组 case |
| DML | `write_row` / `update_row` / `delete_row` | 无 try/catch（异常已在内层收敛） |
| 统计/能力 | `info` / `table_flags` / `index_flags` / `get_default_index_algorithm` / `is_index_algorithm_supported` / `max_supported_key_length` / `get_memory_buffer_size` | 见 4.5 |
| 锁/杂项 | `store_lock`（返回 `nullptr`）/ `external_lock`（`DBUG_ABORT()`）/ `scan_time` / `read_time` / `disable_indexes` / `enable_indexes` | `HA_NO_TRANSACTIONS` |
| 明确 Not implemented | `unlock_row` / `clone` / `analyze` / `optimize` / `check` / `start_stmt` / `reset` / `records` / `update_create_info` / `init_table_handle_for_HANDLER` / `get_error_message` / `primary_key_is_clustered` / `cmp_ref` / `check_if_incompatible_data` | 多数是 `DBUG_TRACE; DBUG_ABORT(); return 0;`，**debug 构建调用即中止** |

`rnd_next` 有一个易忽略的细节：扫到 end 时**回退迭代器到前一元素**，源码注释说明是为了"保证 EOF 之后新插入的行不会被跳过"——这正是 WL#8117 "一个 inserter + 多个 reader 交错执行"需求的落点。

几个契约方法的确切状态（源码里都属于 "Not implemented" 组，debug 构建 `DBUG_ABORT()`）：`index_first()` / `index_last()` / `rename_table()` / `get_error_message()`；`table_type()` 则返回 `"TempTable"`，`max_supported_key_part_length()` 与 `max_supported_key_length()` 一样返回 `UINT_MAX`。`Cursor` 内部按索引类型二选一存 `tree_iterator` 或 `hash_iterator`（类型擦除的两个私有访问器），`Storage` 侧的 `element_meta()` 读写每元素尾部 1 字节标志位，`Column::is_fixed_size()` 只看 `m_length_bytes_size == 0`（**列级**判定，与表级 `is_field_type_fixed_size()` 不是一回事），`Column::write_std_user_data()` 是普通列的 memcpy 写回。

`opened_table_validate()` 是所有扫描/索引/DML 入口的第一行，三个断言防止：未打开表就 DML、handler 未绑定 TABLE、handler 被复用到另一个 `TABLE_SHARE`：

```cpp
inline void Handler::opened_table_validate() const {
  assert(m_opened_table != nullptr);
  assert(handler::table != nullptr);
  assert(m_opened_table->mysql_table_share() == handler::table->s);
}
```

`table_flags()` 返回的组合值得记：

```cpp
  return HA_NO_TRANSACTIONS | HA_CAN_GEOMETRY | HA_FAST_KEY_READ |
         HA_NULL_IN_KEY | HA_CAN_INDEX_BLOBS | HA_STATS_RECORDS_IS_EXACT |
         HA_NO_AUTO_INCREMENT | HA_COUNT_ROWS_INSTANT;
```

`index_flags()`：BTREE → `HA_READ_NEXT|PREV|ORDER|RANGE|SCAN_NOT_ROR`；HASH → `HA_READ_NEXT|ONLY_WHOLE_INDEX|SCAN_NOT_ROR`（**HASH 不支持范围与倒序**，`index_prev` 在 HASH 上返回 `UNSUPPORTED`）。`scan_time()/read_time()` 的注释都写 "Mimic ha_heap"，`estimate_rows_upper_bound()` 被 `#if 0` 整体禁用也是为了模仿 `ha_heap` 的 "+10" 行为——与 hash 语义对齐 MEMORY 引擎是同一设计取向。

### 5.6 `position()`：8 字节虚拟地址，不是行号也不是 PK

```cpp
/* src/handler.cc */
handler::ref_length = sizeof(Storage::Element *);   // typedef void Element → sizeof(void*) = 8

void Handler::position(const uchar *) {            // 完全忽略 record 参数
  Storage::Element *row;
  if (m_rnd_iterator_is_positioned) {
    assert(!m_index_cursor.is_positioned());
    row = *m_rnd_iterator;
  } else {
    assert(m_index_cursor.is_positioned());
    row = m_index_cursor.row();
  }
  *reinterpret_cast<Storage::Element **>(handler::ref) = row;   // 直接写入内存地址
}

int Handler::rnd_pos(uchar *mysql_row, uchar *position) {
  Storage::Element *row;
  memcpy(&row, position, sizeof(row));                              // 8 字节还原成指针
  m_rnd_iterator = Storage::Iterator(&m_opened_table->rows(), row); // 两个裸指针构造迭代器
  m_rnd_iterator_is_positioned = true;
  m_opened_table->row(m_rnd_iterator, mysql_row);
  ...
}
```

| 维度 | TempTable | InnoDB |
|---|---|---|
| ref 长度 | 固定 `sizeof(void*) = 8`（64 位） | 有 PK 时 `key_info[primary_key].key_length`；无 PK 时 `DATA_ROW_ID_LEN = 6` |
| 内容 | 进程内**虚拟地址**（`Storage::Element*`） | **逻辑键值**：无 PK 时 `memcpy(ref, m_prebuilt->row_id, 6)`；有 PK 时 `key_copy(...)` |
| 入参 `record` | 忽略 | 用于复制 PK 值 |
| 定位 | `rnd_pos` 直接构造迭代器，O(1) | 需按 PK / DB_ROW_ID 走聚簇索引 B-tree |
| 可比较/可持久化 | 否，`cmp_ref` 是 `DBUG_ABORT` 空实现 | 是，`ha_innobase::cmp_ref()` 做 `memcmp` |
| 稳定性 | 仅当前 `Table` 实例存活期内有效 | 逻辑 row id 稳定，可跨语句/写临时文件 |

⇒ **这个差异正是降级到 InnoDB 时递归 CTE 游标不能直接"恢复位置"的原因**（见 [`07_temptable.md`](07_temptable.md) 的 `reposition_innodb_cursor`）：MEMORY/TempTable 的 ref 是地址，InnoDB 的 ref 是 6 字节自增 PK（`encode_innodb_position()` 推出的"第 N 行 PK=N"），只能按插入序重定位。

`Result` 异常**不会逃逸出 handler 层**：只有 6 个 Handler 方法有 try/catch（`create` / `delete_table` / `open` / `index_read` / `index_next_conditional` / `index_prev`），`write_row` / `update_row` / `rnd_next` 都没有——因为 `Result` 已在更内层的 `Table::insert` / `Row::copy_to_own_memory` / `Index::insert` 里被收敛成返回值。代价是这些无 catch 的方法对 STL 容器抛出的 `std::bad_alloc` 等**非 Result 异常没有兜底**，会穿过 handler ABI；只有 `create()` 有 `catch (...)` 全兜底（映射成 `OUT_OF_MEM`）。

---

## 五·补 ★ 本机制里的工程实现技法

> 模板 ⑬ 要求：有高级语法技巧、经典算法落地、复杂体系时必写。TempTable 这三层全占——它是 8.0 里 C++ 味最重的引擎之一。本章只答 **how（代码长什么样、为什么用这个特性、代价是什么）**；"为什么这么设计"在第一章，「体系分工」在第五章。

### 一、高级语法技巧 / C++ 特性

| 特性 | 用在哪 | 为什么（收益） | 代价 / 反直觉处 |
|---|---|---|---|
| **`shared_ptr` 持有 AllocatorState**（自认技术债） | `Allocator<T>` 被 STL 容器 `rebind` 出 `Allocator<Indexed_cells>` / `Allocator<Cursor>` 等多个副本 | STL allocator 可随时被拷贝构造与重绑定，可变状态放在 allocator 自身会导致"副本 A 释放了副本 B 仍认为有效的块"。用共享所有权避免 use-after-free | 每次 `allocate` 多一次原子引用计数；源码注释逐字承认 *"This is suboptimal for performance, and also is against the style guide's recommendation to have clear ownership of objects"*。真实意图是修一个历史设计错误，不是选了最优方案 |
| **模板策略 + 编译期分派** | `Allocation_scheme<Block_size_policy, Block_source_policy>`、`Memory<Source>` 全特化 | 「分多大块」与「从哪种介质取」正交组合，全程**零虚表、零间接跳转**；`block_source()` 可内联 | 策略类型固化在模板参数里，运行期不能切换；三种组合各实例化一套代码 |
| **`Block : private Header`，空数据成员** | `sizeof(Block) == sizeof(void*) == 8`；`Header` 只是对块首 32 B 的类型化视图 | Block 成为**可平凡拷贝的句柄**而非 non-copyable 对象，移动只需拷 8 字节指针 | `Block::destroy()` 后必须 `Header::reset()` 把被销毁对象的 `m_offset` 置空，否则浅拷贝出去的副本会 double free——这是"轻量句柄"必须手工维护的生命周期 |
| **placement-new + 显式析构** | `Storage` 元素是 `void`，`Table::insert` 里 `new (row) Row(...)`；`Cell[]` 用 placement-new 构造；`~Table()` 逐行 `~Row()` | 元素大小运行期决定，容器不能是 `T[]`；用 void 黑盒 + 上层管构造/析构，绕过模板类型约束 | 容器不会自动析构，`Table::~Table()` / 失败回滚路径必须逐个显式 `~Row()`，漏一个就是缓冲区泄漏（自持缓冲区的 `buf_length()` 存在头部供析构使用） |
| **三个 `const` 成员的 `Cell`** | `const bool` / `const uint32_t` / `const unsigned char *const` | 明确表达"解释器不拥有数据"这一语义，编译器阻止意外改写 | `Cell` 不可赋值、不可移动，只能 placement-new；`Cell[]` 数组无法用 `std::vector` 语义管理 |
| **`Row` 全 `= delete`，只留 `swap()`** | 移动/拷贝构造与赋值全部删除，`Table::update()` 变长路径靠 `Row::swap()` 换入新行 | 避免 24 B 句柄被误拷贝后两次析构同一缓冲区 | 所有"换值"场景都得走 swap，旧缓冲区随局部 `tmp_row` 析构释放；这要求 `Table::update` 里先构造临时对象再交换 |
| **C++14 手写 `is_always_lock_free`**（SFINAE + tag dispatch） | `Lock_free_type_selector<T>` 用 `std::enable_if` 按 `ATOMIC_*_LOCK_FREE == 2` 分派；`std::conditional_t` 保留有符号性 | 标准只保证 `atomic_flag` 无锁，`std::atomic<T>` 在某些平台允许退化成 mutex；必须编译期判定 | 生产路径用**严格 selector**：平台若不支持 64 位 always-lock-free 原子则**直接编译失败**，不自动降级；另有 clang -m32 误报 `ATOMIC_LLONG_LOCK_FREE` 的 workaround |
| **`static_assert` 固化迭代器同型** | `Hash_duplicates_container::const_iterator` 与 `Hash_unique_container::const_iterator` 必须同型 | 让 `Cursor` 只需存一种迭代器，避免 union 里塞两套类型 | 换标准库实现或调整容器类型会直接编译失败，是刻意暴露的耦合 |
| **CRTP 空实现** | `Key_value_store_logger<T, false>` 在 Release 下 `log()`/`dbug_print()` 全 no-op | DEBUG 版记录 stats 用于观察 rehash 与分片倾斜，Release 版零开销 | 同一个模板参数 `DEBUG_BUILD` 决定两套行为，调试信息与生产二进制不同 |

**C / C++ 边界**：`Header`、`Chunk`、`HP`-式元数据全部用 `uint8_t*` + `reinterpret_cast` 做类型化视图，没有任何成员持有内存；所有权完全由 `Allocator` / `AllocatorState` / `shared_block_pool` 三层分担。这条边界的代价是——**所有指针运算都靠手工保证对齐**（`uintptr_t`、`alignof(void*)`、SPARC 注释），一次算错就是未定义行为，且没有 RAII 兜底。

### 二、经典算法的实现落地

| 维度 | 教科书原型 | 本实现的落地 | 差异原因 / 代价 |
|---|---|---|---|
| **arena / bump allocator** | 分配只推进一个指针，整区一次性释放 | `Block::allocate()` 推进 `first_pristine_offset`，`Chunk` 只存 8 B 相对块首的 `offset`（不存长度）；释放只递减 `number_of_used_chunks` | **不维护 chunk 链表**换来 O(1) 分配/释放；代价是释放中间 chunk 时 offset 不动，那段内存闲置到整块计数归零才重置。源码注释明写 "may suffer from block-level memory-fragmentation and consequently higher memory-consumption" |
| **region 内的 O(1) 反查** | 通常需额外元数据表 | `Chunk::block() = m_offset - offset()` 由用户指针直接反推块首；`Block(Chunk)` 就地重建完整块视图 | 因此 `AllocatorState` **不需要保存所有已分配块的列表**，只持 `current_block` + 计数。这是整个分配器能保持轻量的支点 |
| **线性哈希 vs 桶扩容** | MEMORY 的 `hp_mask` 一次分裂一个桶 | TempTable 直接用 `std::unordered_(multi)set` 的标准 rehash | 放弃"增量分裂"换实现简洁；代价是扩容瞬间 O(N) 重哈希，且峰值内存翻倍。选它的前提是 `tmp_table_size` 把表限制在中等规模 |
| **有序索引** | B+ 树（页内二分、前缀压缩、定长键槽） | `std::multiset`（红黑树）+ `Indexed_cells_less` | 纯内存、无 buffer pool / 页 IO 抽象，索引项是 16 B 解释器而非定长键副本，B+ 树的机械优势不成立；范围需求靠 `lower_bound`/`upper_bound` 即可 |
| **分页 deque** | `std::deque<T>` 编译期定元素大小 | `Storage`：元素 `void`，大小运行期决定；64 KiB 页，**页双向链表侵入式**嵌在每页首尾各 8 B | 为支持"全定长表元素 = `rec_buff_length` 字节"这一运行期才知的尺寸；侵入式链表省掉单独的容器分配，但每元素要额外 1 B meta 位（`ELEMENT_DELETED` 等 3 个 bit） |
| **逻辑删除 + 稳定游标** | 通常搬移元素填补空洞 | `Storage::erase()` 只置 `ELEMENT_DELETED` 位，迭代器 `++` 时 `do {...} while (element_deleted)` 跳过；仅右端删除走 `deallocate_back()` 且 `do...while` 连带回收连续右端空洞 | 满足 WL#8117 的硬需求"新插入不使 reader 游标失效"、"position() 稳定"；代价是删中间行不释放页，扫描要跳过空洞 |
| **lock-free 槽池** | 通常 CAS 循环 + 位图 | `Lock_free_pool` 只是「16384 个独立原子槽」，`try_acquire` **单次 CAS**，靠 `expected` 被写回真实 owner 区分"自己已占用（重入）"与"他人占用（返回 nullptr）" | 不做CAS 循环、无位图；两个 THD 哈希撞槽时后者直接退化到全走 `m_state`，功能不受影响只少块复用——用"偶尔退化"换掉无锁循环的复杂度 |
| **分片** | 一致性哈希 / 取模 | `thd_thread_id & (16384-1)` 单条位与；每 shard 一把 `shared_timed_mutex` | **不是消除锁而是拆成 16384 把**；`alignas(L1_DCACHE_SIZE)` 让每 shard 独占 cache line 消除 false sharing。映射非双射，碰撞仍串行化 |

### 三、复杂体系与设计模式的代码结构

| 模式 / 体系 | 代码落点 | 结构说明 |
|---|---|---|
| **Strategy（双策略正交）** | `Allocation_scheme<Block_size_policy, Block_source_policy>` | `Exponential_policy`（块大小）× `Prefer_RAM_over_MMAP_policy*`（介质）；`..._obeying_per_table_limit` 包在外层先判每表限额再委托全局策略，形成两级装饰 |
| **Interpreter / Flyweight** | `Cell`、`Indexed_cells`、`Row`（视图态） | 都不拥有数据，只持有指针与长度；同一行的字节可被 `Row::cell()` 与 `Indexed_cells::cell()` 从不同角度解释（表列序号 vs 索引列序号 + `prefix_length`） |
| **类型擦除** | `Cursor` | 内部按 HASH/TREE 二选一存 `const_iterator`，对外只暴露 `++/--`、`row()`、`export_row_to_mysql()`；`Handler` 因此能只持一个 `m_index_cursor` |
| **函数指针分派（C 式虚表）** | `HP_KEYDEF::write_key` 是 MEMORY 的做法；TempTable 改用**模板派生类** `Tree`/`Hash_unique`/`Hash_duplicates` + 基类 `Index` 的虚函数 | 两引擎同层的不同取向：C 时代用手写函数指针，C++ 时代用继承；`Table::indexes_create()` 的 `append_new_index<T>` 用 placement-new 构造具体类型并塞进 `Index_entry` |
| **Adapter（接 server 类型系统）** | `Cell_calculator` | 把 `CHARSET_INFO::coll->strnncollsp` / `hash_sort` 包成统一的 `compare()`/`hash()`；`Mode{BINARY, CHARSET, CHARSET_AND_CHAR_LENGTH}` 在构造期一次判定，运行期无分支重判 |
| **Sharded Repository** | `Sharded_key_value_store<16384>` → `Key_value_store`（`unordered_map<string, Table>`） | 纯内存引擎没有文件、不进 DD，`Table` 本体必须常驻进程；`unordered_map` 是节点式容器，保证 `value` 引用稳定，`Handler::open()` 才能只存裸指针 |
| **Undo 栈（局部原子性）** | `Table::m_insert_undo : vector<Cursor>` | 无 rollback 设计下的唯一例外：多索引插入第 k 个失败时按 `m_insert_undo[i] ↔ m_index_entries[i]` 下标一一撤销；单索引时无需记录（没有"已成功但需撤销"的前置插入），构造时 `reserve(number_of_indexes)` 避免回滚路径自身分配失败 |

> 判据自检：没读过 `storage/temptable` 的人照这章 + 第二/四/五章，应能回答"为什么 `Block` 可以这样轻量地拷贝""为什么中间 chunk 释放不回收""为什么 `Allocator` 非得用 `shared_ptr`"——这三条正是本引擎最容易读不懂的 C++ 决策。

---

## 六、完整调用栈与对象生命周期

### 6.1 写路径（逐层下钻，不停在转发层）

```
sql/handler.cc            handler::ha_write_row(buf)
                            MYSQL_TABLE_IO_WAIT { error = write_row(buf); }
  ↓ 虚函数
storage/temptable/src/handler.cc     Handler::write_row(mysql_row)
                                      ha_statistic_increment(ha_write_count)
                                      return static_cast<int>(m_opened_table->insert(...))
  ↓
storage/temptable/src/table.cc       Table::insert(mysql_row)
  ├─ Storage::allocate_back()                       [storage.h]
  │    └─ Allocator<uint8_t>::allocate(page_size()) [allocator.h]
  │         ├─ m_shared_block 三分支 或 AllocatorState::get_block_for_new_allocation()
  │         │    └─ AllocationScheme::block_source() → MemoryMonitor 试算 → throw 135
  │         └─ Block::allocate(n) → Chunk（写 8B offset）[block.h / chunk.h]
  ├─ 【全定长】memcpy(row, mysql_row, m_mysql_row_length)      ← 零拷贝快路径
  └─ 【变长】  new (row) Row(mysql_row, &m_allocator)
                └─ Row::copy_to_own_memory()               [row.cc]
                     ├─ Column::read_user_data_length()    [column.h]
                     ├─ Allocator::allocate(8+16N+ΣL)
                     ├─ Column::read_user_data() → memcpy / BLOB 深拷贝
                     └─ placement-new Cell[N]
  └─ Table::indexes_insert(row)                      [table.cc]
       └─ Index::insert()                           [index.cc]
            ├─ Tree::insert           : multiset::lower_bound / key_comp / emplace
            ├─ Hash_duplicates::insert: unordered_multiset::emplace
            └─ Hash_unique::insert    : unordered_set::emplace → pair.second
                 └─ Indexed_cells_hash / _less / _equal_to  [indexed_cells.cc]
                      └─ Cell_calculator::hash / compare     [cell_calculator.h]
                           ├─ BINARY   → murmur3_32 / Field::key_cmp
                           └─ CHARSET  → CHARSET_INFO::coll->hash_sort / strnncollsp
  └─ 失败：m_insert_undo → Index::erase；~Row() + Storage::deallocate_back()
```

### 6.2 读路径

```
sql/key.cc                key_copy(to_key, record[0], key_info, key_length)
                            按 KEY_PART_INFO 拼装 key buffer
sql/handler.cc            handler::ha_index_read_map(buf, key, keypart_map, find_flag)
                            → index_read_map() → calculate_key_len() → index_read()
  ↓ 虚函数
storage/temptable/src/handler.cc    Handler::index_read()
                                      Indexed_cells search_cells(mysql_search_cells, len, index)
                                      switch (find_flag) 5 组分支
  ↓
Index::lookup(search_cells, &m_index_cursor[, &after_last])
  ├─ Tree::lookup          : lower_bound / upper_bound
  └─ Hash_*::lookup        : equal_range
       └─ Indexed_cells::compare → Cell_calculator::compare
  ↓
Cursor::export_row_to_mysql()       [cursor.h]
  └─ Indexed_cells::export_row_to_mysql()  [indexed_cells.h]
       ├─ MYSQL_BUF_WRITE_ROW → memcpy(mysql_row, m_mysql_buf, mysql_row_length)
       ├─ ROW                → Row::copy_to_mysql_row()  [row.cc]
       └─ MYSQL_BUF_INDEX_READ → my_abort()
```

插入序扫描路径：`handler::ha_rnd_next()` → `Handler::rnd_next()` → `Storage::Iterator::operator++`（跳过 `ELEMENT_DELETED`、跨页读页链）→ `Table::row()`（`memcpy` 或 `Row::copy_to_mysql_row`）。

### 6.3 对象生命周期全景

```
进程启动
  └─ plugin.cc init(hton)
       ├─ hton->db_type = DB_TYPE_TEMPTABLE → server 记入 temptable_hton
       ├─ hton->flags = HIDDEN | NOT_USER_SELECTABLE | NO_BINLOG_ROW_OPT | ...
       ├─ Allocator::init() → Block_PSI_init() → PFS 注册 memory/temptable/*
       └─ 静态对象构造：kv_store_shard(16384 shard) / shared_block_pool(16384 槽)

连接建立
  └─ create_handler() → placement-new Handler
       ├─ shared_block_pool.try_acquire(thd_thread_id)  → m_shared_block
       └─ thd_set_ha_data(..., &shared_block_pool)      → 让 close_connection 能被回调

建表（instantiate_tmp_table → Handler::create）
  └─ is_field_type_fixed_size() 全表扫描 → all_columns_are_fixed_size
  └─ per_table_limit = thd_get_tmp_table_size()
  └─ kv_store_shard[thd_id].emplace(table_name, Table(...))
       └─ Table::Table：Columns（从 record[0]/[1] 算偏移）、Storage::element_size、
                        indexes_create()（三种 Index）、m_insert_undo.reserve()

打开 / 使用
  └─ Handler::open() → kv_store.find(table_name) → m_opened_table（裸指针）
  └─ 写 / 读 / 扫描 / 索引（见 6.1 / 6.2）

表销毁
  └─ Handler::delete_table() → kv_store.erase(table_name)
       └─ ~Table：indexes_destroy()（显式 ~Index + deallocate）、逐行 ~Row()
                  → ~Storage（clear() 释放全部页）
                  → ~AllocatorState（free_block(current_block)，断言 number_of_blocks==0）

连接关闭
  └─ plugin.cc close_connection()
       ├─ kv_store_shards_debug_dump()      （仅 DEBUG 构建有输出）
       └─ shared_block_pool_release(thd) → try_release()
             RAM/MMAP 全局计数回退 + block.destroy() + 槽置 FREE_SLOT
```

注意 `~AllocatorState` 里的断言 `number_of_blocks == 0`：**用户必须先释放所有数据**，否则内存泄漏——这是 arena allocator 的典型契约，也是为什么 `Table` 析构要显式遍历 `~Row()`。

---

## 七、可观测性

> 按「我想看什么」倒排。手段只有 SQL / DBUG / PFS / trace 四类；黄金路径是前三条。

### 系统变量与状态变量

| 变量名 | 默认值 | 作用域 | 说明 |
|---|---|---|---|
| `temptable_max_ram` | 1 GiB | Global | 全进程共享 RAM 配额；`VALID_RANGE(2 MiB, ULLONG_MAX)`，**不允许 0** |
| `temptable_max_mmap` | 1 GiB | Global | 全进程共享 mmap 配额；8.0.23 引入，`=0` 禁用 mmap |
| `temptable_use_mmap` | ON | Global | 8.0.26 起废弃，SET 触发 1287 警告；唯一生效点是 `MMAP::threshold()` |
| `tmp_table_size` | 16 MiB | Global/Session | 8.0.28 起为 TempTable **每表**上限（WL#14647） |
| `internal_tmp_mem_storage_engine` | TempTable | Session | 8.0.27 起设置 session 值需 `SESSION_VARIABLES_ADMIN` |
| `Created_tmp_disk_tables` | — | Status | **不统计 mmap 溢出**，默认配置下系统性低估落盘 |

### 观测对象 → 手段 速查

| 我想看 | 手段 | 入口 |
|---|---|---|
| **是否发生过 mmap 溢出 / 到过 RAM 阈值** | PFS | `SELECT * FROM performance_schema.memory_summary_global_by_event_name WHERE event_name LIKE '%temptable%'` 的 `physical_ram` / `physical_disk`；后者非零即历史上到过阈值（WL#8117 给的诊断法） |
| **是否真的换了引擎到 InnoDB** | SQL + trace | optimizer trace 的 `converting_tmp_table_to_ondisk` / `cause: memory_table_size_exceeded`；`SHOW PROCESSLIST` 从 `Copying to tmp table` 变 `Copying to tmp table on disk`；`Created_tmp_disk_tables` +1 |
| **无名 mmap 文件占了多少 tmpdir** | SQL（OS 侧） | `lsof +L1` 查 deleted 文件 + `df -h tmpdir`；文件 `mysql_temptable.*` 在 `ls` 中不可见 |
| 配额是否快耗尽 | SQL | `SHOW GLOBAL VARIABLES LIKE 'temptable_max_%'`；注意 PFS `sum_number_of_bytes_alloc` 是**累计**分配量，不是瞬时 `du` |
| 分片倾斜 / rehash | DBUG | DEBUG 构建 `DBUG_PRINT("temptable_api_kv_store*", ...)`，仅连接断开时倾倒 |
| 128 / 135 两条错误路径 | DBUG | 注入 `temptable_allocator_oom` / `temptable_allocator_record_file_full` / `temptable_create_return_full` / `temptable_fetch_from_disk_return_null` |

> ⚠️ 口径陷阱：`Handler::get_memory_buffer_size()` 只返回 `temptable_max_ram`（供优化器估算），**不含 mmap 配额**；`physical_disk` 是内存分配分类名，不是磁盘表计数。详见「二·补」的故障模式。

---

## 八、Misc：易误解点、已知限制、历史问题

### 8.1 最易误解的 8 个点

| 误解 | 事实 |
|---|---|
| "TempTable 用 B+ 树索引" | 用 `std::multiset` / `unordered_(multi)set`；默认 HASH；纯内存无页 IO 抽象 |
| "`Storage` 是 `std::deque<T>`" | 元素是 `void` 黑盒，大小运行期决定；页链侵入式嵌在页首尾 16 字节 |
| "`Block` 维护了 chunk 链表" | 只维护 chunk 计数 + first_pristine_offset；靠每个 Chunk 的 8 字节 offset 反推块首 |
| "释放 chunk 就归还内存" | 只减计数；**仅最右端 chunk** 或整块归零才回退 offset，中间释放留碎片 |
| "索引项拷贝了键值" | `Indexed_cells` 只是 16 B 解释器，指向 Storage 元素 / Row / server 的 key buffer |
| "定长行零拷贝总是成立" | 需三条件：全列定长 + `rec_buff_length < 65520` + 走 `memcpy` 分支；有一列 VARCHAR 就整表退化 |
| "`position()` 存的是行号" | 存的是 `Storage::Element*` **虚拟地址**；`cmp_ref` 是空实现，不可比较/持久化 |
| "分片是为了无锁" | 16384 个 `shared_timed_mutex`，只是降低碰撞概率；碰撞仍串行化 |

另有两处符号名容易记错（8.0.39 实测）：**没有** `Cell::operator==` / `Row::operator[]` / `Index::find` / `Index::Iterator` / `Storage::m_pages` / `AllocatorState::m_blocks`；对应的是 `Cell_calculator::compare` / `Row::cell()` / `Index::lookup` / `Cursor` / 侵入式页链 / `current_block`。共享块池的方法是 `try_release()` 而非 `release()`。

### 8.2 已知限制（源码直证）

1. **索引列变化不能 UPDATE**：`Table::update` 直接返回 `UNSUPPORTED`（bug #27978968 "TEMPTABLE::TABLE::UPDATE MAY CORRUPT THE TABLE" 后移除支持）
2. **HASH 索引不支持范围/倒序**：`index_flags` 只给 `HA_READ_NEXT|ONLY_WHOLE_INDEX|SCAN_NOT_ROR`，`index_prev` 在 HASH 上 `UNSUPPORTED`
3. **单行 ≥ 65520 字节且全定长 → `TOO_BIG_ROW`**（`number_of_elements_per_page()==0`）
4. **`enable_indexes()` 在表非空时返回 `WRONG_COMMAND`**，不会重建索引
5. **RTREE / FULLTEXT / SE_SPECIFIC 索引** `DBUG_ABORT()`
6. **无事务、无行锁、无 binlog row 优化**：`HA_NO_TRANSACTIONS`、`store_lock` 返回 `nullptr`、`HTON_NO_BINLOG_ROW_OPT`
7. **`Result` 之外的异常无兜底**：`write_row` / `update_row` 等没有 `catch(...)`，STL 抛出的 `bad_alloc` 可穿过 handler ABI
8. **块内碎片**：中间 chunk 释放不回收，靠"整块归零重置 offset"兜底

### 8.3 ★ 历史问题与版本演进（有出处，区分已核实与未证实）

> 本章是 TempTable 引擎最值得内核研发者读的部分。它说明了一件事：**这个引擎的很多"参数"和"能力收缩"都是被真实事故逼出来的**。所有条目标注可信度，不编造 bug 号。

#### 版本节点（官方手册 10.4.4 / Release Notes 一手）

| 版本 | WL / 变化 | 编号 |
|---|---|---|
| **8.0.2**（2017-07-17 DMR） | **WL#8117《Compact In-Memory Temporary Tables》**：TempTable 取代 MEMORY 成为默认，引入 `internal_tmp_mem_storage_engine`、`temptable_max_ram`（2 MiB ~ 2^64-1，默认 1 GiB）、Cell/Row/Storage/Allocator 原始设计、PFS 双 key | 8.0.2 RN 标注 WL#8117 |
| 8.0.13 | 支持 BLOB/TEXT/JSON/GEOMETRY；此前含 BLOB 的内部临时表必须落盘 | **WL#11452** |
| 8.0.16 | 磁盘侧固定 InnoDB，`internal_tmp_disk_storage_engine` 移除；`temptable_use_mmap` 引入 | 月报称 WL#11974【二手】 |
| 8.0.23 | `temptable_max_mmap` 引入（默认 1 GiB），官方理由："address the risk of memory mapped files using too much space in the temporary directory (tmpdir)" | 手册 10.4.4 |
| 8.0.26 | `temptable_use_mmap` 废弃（RN **未给理由**）；多个 bug 修复 | **WL#14124** |
| 8.0.28 | **`tmp_table_size` 重新成为每表上限** | **WL#14647** |
| 2019 重构 | `Header`/`Chunk`/`Block` 从 WL 的 4 字节 offset 改为 `uintptr_t`（32 B 头 + 8 B chunk 元数据），加入分片 KV store、lock-free shared block pool | 源码版权头 |

**相关 Worklog 全表**（均已核实 dev.mysql.com 页面）：

| WL | 标题 | 与 TempTable 的关系 |
|---|---|---|
| [WL#8117](https://dev.mysql.com/worklog/task/?id=8117) | Compact In-Memory Temporary Tables | 奠基设计 |
| [WL#11452](https://dev.mysql.com/worklog/task/?id=11452) | Support for BLOBs in temptable engine | BLOB 写入深拷贝、读出浅拷贝；不支持 spatial/R-tree 索引、不支持 partial BLOB update；要求"更新完成前旧行数据保持有效" |
| [WL#11613](https://dev.mysql.com/worklog/task/?id=11613) | InnoDB: Reclaim disk space occupied by temporary tables online | 解决 5.7 起 ibtmp1「表删了空间不返还 OS、需重启」；引入 session 临时表空间池 `.ibt`；池只扩不缩 |
| [WL#14124](https://dev.mysql.com/worklog/task/?id=14124) | Deprecate temptable_use_mmap | 页面只有一句背景：该变量当初是为应对"**unbounded memory consumption**（无界内存消耗）"而引入——Oracle 一手承认过风险 |
| [WL#14647](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-28.html) | 8.0.28 `tmp_table_size` 单表上限 | 编号由 8.0.28 RN 确认 |

> ⚠️ **二手来源编号错配**：淘宝月报 2019/09 正文写「**WL#11613** 对此做了修改：在内存中使用数组维护大字段」，但该文自己的参考列表写的是「WL#11452 Support for BLOBs / WL#11613 Reclaim disk space」。经 dev.mysql.com 核实，**BLOB 支持是 WL#11452，WL#11613 是 InnoDB 临时表空间回收**。按正文引用会错。

#### 已核实的具体 bug

| Bug | 版本 | 症状 / 修复 | 出处 |
|---|---|---|---|
| **Bug#27978968** | — | `TEMPTABLE::TABLE::UPDATE MAY CORRUPT THE TABLE`：某个 commit 把索引更新支持整个删掉（当时已是死代码），现在 `Table::update()` 遇到索引列变化直接 `assert(false)` + `my_error(ER_CHECK_NOT_IMPLEMENTED)` | 源码 `table.cc` 注释一手；**bugs.mysql.com 公开页面未抓到**（Oracle 内部 8 位号） |
| **Bug#102468**（内部 Bug#32458104） | 8.0.22/8.0.23 报，**8.0.26 修复**，标 regression | SELECT 列表超过 255 个聚合函数时 release 版报 `ERROR 1178 (42000): The storage engine for the table doesn't support update of indexes` 或 `ERROR 1022 duplicate key`；官方结论是"保存索引列字段位置的内部变量溢出"。Bug#103317 被标为重复 | [bugs.mysql.com/102468](https://bugs.mysql.com/bug.php?id=102468)、[8.0.26 RN](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-26.html) |
| **Bug#31091089** | 8.0.26 修复 | `Indexed_cells::cell_from_mysql_buf_index_read()` 的 debug 断言未考虑"非 NULL 且零长度"列 | 8.0.26 RN |
| **Bug#33242407** | 8.0.28 修复 | 聚合临时表 UPDATE 触发搬盘重试时，**搬盘前准备的 BLOB 指针变悬空**导致失败 | 8.0.28 RN |
| **Bug#32742537** | 8.0.26 | 临时表列间值拷贝优化，官方内部测试称相关查询"最多快 11%"（Oracle 自测数字、带 "your results may differ" 免责） | 8.0.26 RN |

> Bug#102468 与 Bug#27978968 的**直接因果关系未找到一手说明**；只能说前者踩中了后者移除支持后的错误路径。

#### 四类反复出现的设计问题（官方一手承认）

1. **全局共享配额导致单查询拖垮并发会话。** WL#8117 把 `temptable_max_ram` 设成 global dynamic 变量、`MemoryMonitor` 两个 `static atomic` 全进程共享。8.0.28 WL#14647 的措辞直指问题："An appropriate size limit prevents individual queries from consuming an **inordinate amount global TempTable resources**"，手册补充目的是"防止单查询占用过多全局资源，**影响需要 TempTable 资源的并发查询**"。⇒ 8.0～8.0.27 依据 5.7 经验调 `tmp_table_size` 对 TempTable 无效，4 年后才补回每表上限。
2. **线程本地内存不计入配额、且不随表销毁归还。** 官方手册 Note：`temptable_max_ram` **不统计每个线程的 thread-local 内存块**；该块一般 1 MiB（首次请求 >1 MiB 时约等于请求大小），**在 TLS 中一直持有到线程退出**。这与源码里 `shared_block_pool` 的 16384 个槽、`Allocator::deallocate` 刻意 "Keep the last block alive" 是同一条生命周期线（见 5.3）——**内存池的生命周期与配额统计口径不一致**，高并发长连接下会形成"看着没超配额但 RSS 下不来"。
3. **mmap 临时文件是监控黑洞。** WL#8117 与手册都明确：文件在 `tmpdir` 创建、打开后**立即删除**，`ls` 看不到，空间由 OS 保留至文件关闭或 mysqld 关闭；`temptable_max_mmap`（8.0.23）的立法理由就是防止 tmpdir 被打满。更麻烦的是 **`Created_tmp_disk_tables` 不统计由 mmap 文件产生的磁盘临时表**（官方称 known limitation），所以默认配置下这个计数器会低估落盘。排查只能靠 `lsof +L1` 查 deleted 文件 + PFS `memory/temptable/physical_disk`。
4. **变长行 + 索引的 UPDATE 是高风险路径。** WL#8117 需求清单明确要求 "Updates must be supported, including ones that change the size of the row"，WL#11452 又要求"更新完成前旧行数据保持有效"；最终因 Bug#27978968 直接删掉索引更新支持，用户侧在 8.0.22/8.0.23 遇到 ER 1178（Bug#102468，8.0.26 才修）。**设计文档与最终实现不一致时没有同步修订文档，还留下了死代码。**

#### 未证实 / 存疑（明确标注，不采信）

- **「PFS logical 计数带来约 4% 性能损失」**：源码 `src/block.cc` 注释确实写了 `/* Enabling this causes ~ 4% performance drop in sysbench distinct ranges. */`，但**这是本仓库源码注释，不是官方 WL/文档**；WL#8117 只提了两个 PFS 内存仪表，没有 4% 数字。本篇 2.3 引用的是源码注释本身，属一手代码证据，但不要写成"官方基准"。
- **`temptable_use_mmap` 废弃的官方理由缺失**：8.0.26 RN 只有一句 "now deprecated"，WL#14124 页面也没说明原因。手册只说 `temptable_max_mmap=0` 等价于 `temptable_use_mmap=OFF`。「布尔开关被数值上限取代后冗余」是**推测**，不是定论。
- **「TempTable 导致 mysqld OOM」**：未抓到明确的一手 bug。Bug#103938「TempTable use more space when overflow to InnoDB on-disk internal temporary table」只读到搜索摘要（PFS 显示 `physical_disk = 2 GiB`），未核实结论与修复版本。中文博客里的"高并发 mmap 导致 VIRT 暴涨触发 oom-killer"属二手推测。
- **WL#11974**（8.0.16 移除 MyISAM 磁盘临时表）仅有月报二手引用；手册证实结果但未给 WL 号。
- 月报 2019/04 对 8.0.16 overflow 的描述，作者自述"还没发布、只能通过文档猜测其实现"，**不可当事实引用**。

#### 对内核研发者的六条教训

1. **配额必须同时有「全局」与「单查询/单表」两级**，否则一个查询拖垮全实例（WL#8117 → WL#14647 用了 4 年补这个洞）。
2. **沿用旧变量名却改变语义是最大运维陷阱**：新增执行路径时应显式拒绝或告警旧参数，而不是留一句"待文档澄清"。
3. **`mkstemp + unlink` 必须配套可观测性**：隐式文件 + 不统计的计数器 = 监控黑洞；设计隐式文件时要同步设计计数器口径。
4. **内存池生命周期必须与配额统计口径一致**："保留最后一块复用"在长连接池语义下等于内存不归还。
5. **设计文档要与最终实现同步**：Bug#27978968 删掉了 WL#8117 明确要求的能力，文档没改，留下死代码，两年后用户踩到 ER 1178。
6. **磁盘侧「空间不回收」会反复换形态出现**：5.7 ibtmp1 需重启（WL#11613）→ 8.0 session 池"只扩不缩" → TempTable mmap 打满 tmpdir（8.0.23 补上限）。任何临时数据落盘都必须同时设计上限与回收路径。

---

## 参考

**官方文档与 WorkLog**（写进本章的 WL 均已拉取并剖析过）

- [WL#8117 Compact In-Memory Temporary Tables](https://dev.mysql.com/worklog/task/?id=8117)——奠基设计：需求清单、Cell/Row/Indexed cell 术语定义、原始 allocator 布局、"tmp_table_size 对新引擎无效"的原始说明
- [WL#11452 Support for BLOBs in temptable engine](https://dev.mysql.com/worklog/task/?id=11452)——BLOB 写入深拷贝/读出浅拷贝、不支持 RTREE 与 partial BLOB update
- [WL#11613 InnoDB: Reclaim disk space occupied by temporary tables online](https://dev.mysql.com/worklog/task/?id=11613)——5.7 ibtmp1 空间不返还、session 临时表空间池
- [WL#14124 Deprecate temptable_use_mmap](https://dev.mysql.com/worklog/task/?id=14124)——全文只有一句背景 "introduced as a response to **unbounded memory consumption**"，未给废弃理由
- WL#14647（8.0.28 `tmp_table_size` 单表上限）——Worklog 页面不公开，编号由 8.0.28 Release Notes 一手确认
- *MySQL 8.0 Reference Manual → 10.4.4 Internal Temporary Table Use in MySQL*（`https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html`）——Cell 数组表示、8.0.13/16/23/26/28 版本节点、`temptable_max_mmap` 立法理由、`Created_tmp_disk_tables` 不统计 mmap 的 known limitation、每线程 TLS 块不计入配额
- *Changes in MySQL 8.0.26 / 8.0.28*（`https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-26.html`、`news-8-0-28.html`）——WL#14124 / WL#14647、Bug#32458104、Bug#31091089、Bug#33242407、Bug#32742537
- POSIX `mmap(2)`（`http://pubs.opengroup.org/onlinepubs/7908799/xsh/mmap.html`）与 MSDN `UnmapViewOfFile`——"close(fd) 后映射仍有效"契约（源码注释里逐字引用的两份规范）

**Bug 论坛**

- [#102468](https://bugs.mysql.com/bug.php?id=102468)（8.0.26 修，>255 聚合函数报 ER 1178）、[#103938](https://bugs.mysql.com/bug.php?id=103938)（仅摘要）
- Bug#27978968（索引列 UPDATE 可能损坏表，Oracle 内部号、公开页不可得，见本篇 4.5 引用的源码注释）
- Bug#29890126（共享块 RAM 记账）、Bug#28598943（TempTable 不遵守 tmpdir）——由本仓库 MTR 注释一手证实，实证数据见 8.3 与补.7.3

**内核月报 / 技术文章**

- 淘宝数据库内核月报 2021/07：《MySQL · 源码分析 · 临时表与 TempTable 存储引擎 Allocator》（`http://mysql.taobao.org/monthly/2021/07/07/`，基于 8.0.25）——两个分配策略、`temptable_max_mmap=0` 等价于 `temptable_use_mmap=off`
- 淘宝数据库内核月报 2019/04：《MySQL · 引擎特性 · 临时表那些事儿》（`http://mysql.taobao.org/monthly/2019/04/01/`）——`mkstemp` + 立即 `unlink`、`lsof +L1` 排查 deleted 文件（⚠️ 该文对 8.0.16 overflow 的描述作者自述为发布前推测）
- 淘宝数据库内核月报 2019/09：《MySQL · 引擎特性 · 临时表改进》（`http://mysql.taobao.org/monthly/2019/09/01/`）（⚠️ 正文 WL 编号错配已在 8.3 指出）

> 源码证据与 MTR/gunit 实证全部在正文就地交代，参考章不另列源码清单。

**知识库内交叉**

- 跨层载体、降级链、error=135、`create_ondisk_from_heap`、hash_field 键设计：[`07_temptable.md`](07_temptable.md)
- **MEMORY(HEAP) 引擎专篇**（5226 行源码、线性哈希、`del_link` 空闲链、历史问题）：[`07_memory_engine.md`](07_memory_engine.md)
- **两引擎横向对照**（选哪个、五变量矩阵、迁移静默变化、性能回归版本决策、8 条研发结论）：[`07_engine_comparison.md`](07_engine_comparison.md)
- 物化算子 `MaterializeIterator`（`Init()` / `Read()`、共享与重算）：[`08_materialization.md`](08_materialization.md)
- server 层 `handler` 接口与 `record[0]` 字节表示：[`../09_executor_iterator.md`](../09_executor_iterator.md)、[`../../../infra/structure/data_repr.md`](../../../infra/structure/data_repr.md)
- 字符集与 `strnncollsp` / `hash_sort` 契约：[`../../infra/charset.md`](../../infra/charset.md)
