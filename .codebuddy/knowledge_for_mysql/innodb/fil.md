# InnoDB 文件与表空间层（fil）深度解析

> 基于 MySQL 8.0.39 源码。`fil` 层（Tablespace Memory Cache）是 InnoDB **所有表空间文件 I/O 的统一入口与元数据中心**：管理 `fil_space_t` / `fil_node_t`、做 `space_id` 分片、决定每次 I/O 是同步还是异步、给 `IORequest` 补上压缩/加密/打洞语义，并用一套 flag + 计数器协调扩展 / flush / DROP / TRUNCATE / RENAME 的并发。

> **边界**：本篇讲 **fil 层（表空间元数据与 I/O 分发）**。它下面的 `os_file` 原语（O_DIRECT / fsync / `os_file_io` 总收口）与 AIO 子系统见 [`io.md`](io.md)；Buffer Pool 的刷脏与读页见 [`buffer_pool.md`](buffer_pool.md)；redo 的格式见 [`redo_log.md`](redo_log.md)；崩溃恢复中 fil 的角色见 [`recovery.md`](recovery.md)。

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - 主线与基础构件
    - [三层结构与分片](#三层结构与分片)
    - [文件类型与后缀](#文件类型与后缀)
  - 主链路（读写共用）
    - [主链路 fil_io → Fil_shard::do_io](#主链路-fil_io--fil_sharddo_io)
    - [★ AIO 模式的三选一（含缺页读为何是同步）](#-aio-模式的三选一含缺页读为何是同步)
  - 写路径
    - [I/O 并发控制（flag 与计数器体系）](#io-并发控制flag-与计数器体系)
    - [文件扩展 space_extend](#文件扩展-space_extend)
    - [刷盘与 fsync 并发去重 space_flush](#刷盘与-fsync-并发去重-space_flush)
  - 生命周期
    - [文件生命周期（打开 / 关闭 / 删除）](#文件生命周期打开--关闭--删除)
- [相关的系统变量](#相关的系统变量)
- [Misc](#Misc)
- [参考](#参考)

---

## 概述

### 是什么

`fil` 层回答三个问题：

1. **一个 `space_id` 对应哪些物理文件？**（`fil_space_t` → `fil_node_t` 向量）
2. **一次页读写怎么变成一次文件 I/O？**（`page_no` → 文件偏移 → `os_aio`）
3. **多个操作抢同一个文件时怎么协调？**（flag + 计数器，不是锁）

它是 InnoDB 里**唯一**知道".ibd 文件在哪、多大、能不能写"的地方。上层（Buffer Pool、DDL、clone）只传 `page_id_t`，其余全部由 fil 解释。

### 用途

| 调用方 | 用什么 fil 接口 |
|--------|----------------|
| Buffer Pool 读页 | `fil_io(READ, sync, page_id, ...)` |
| Buffer Pool 刷脏 | `fil_io(WRITE, ...)` |
| 崩溃恢复 | `fil_io` + `fil_tablespace_redo_extend` |
| DDL 建/删/截断表 | `fil_create_tablespace` / `fil_delete_tablespace` / `Fil_shard::space_truncate` |
| 刷盘 | `fil_flush` / `fil_flush_file_spaces` |
| clone | `fil_clone_...` + `OS_CLONE_DATA_FILE` |
| 文件扩展 | `fil_space_extend` |

### 版本演进

| 版本 | 变化 |
|------|------|
| 5.6 | `fil_system` 全局单例 + 单把 mutex；`fil_space_t` / `fil_node_t` 结构定型 |
| 5.7 | 独立 undo 表空间、临时表空间（`ibt`）引入；`fil_space_t` 增加 `purpose`（`FIL_TYPE_TEMPORARY` 等） |
| 8.0 | **★ `Fil_shard` 分片**（5.7 是单 mutex，8.0 拆成 68 把）；`fil_node_t` 增加 `flush_size` / `modification_counter` / `flush_counter` 支持 `O_DIRECT_NO_FSYNC`；`space_extend` 改为 `posix_fallocate` + 可选写零；引入 `m_undo_extend` 自适应扩展 |

> **为什么演进**：8.0 的分片是为了解决高并发 DDL（建表/删表/刷表空间）时的 `fil_system` mutex 争用；`flush_size` 那套计数器是为了支持 `O_DIRECT_NO_FSYNC` 下"只在文件大小变化时 fsync"的语义。

---

## 理论基础

### 设计思想与权衡

#### 一、为什么要把 `fil_system` 拆成 68 个 shard

5.7 时代所有表空间的元数据操作抢**一把**全局 mutex。高并发建表 / 删表 / 刷脏时这把锁成为瓶颈。

8.0 的解法是**按 `space_id` 取模分片**：不同表空间的 I/O 落在不同 shard、不同 mutex，互不干扰。

> **为什么是 68 而不是 64**：64 个普通 shard + 4 个 undo 专用（`UNDO_SHARDS_START` 之后）。undo 独立是因为 **undo 表空间的 extend 会持锁较久**（要 `posix_fallocate` + 写 redo + fsync），不能让它卡住普通表空间。

**代价**：分片数固定（不是动态扩容），`space_id` 分布不均时可能偏斜；跨 shard 的操作（如 `fil_flush_file_spaces` 遍历所有未刷表空间）需要逐个加锁。

#### 二、为什么并发控制用"flag + 计数器"而不是锁

对**同一个文件**的并发操作，fil 层**不用读写锁**协调，而是靠一组标志位与计数器：

| 为什么 | 说明 |
|--------|------|
| **I/O 本身不需要锁** | 底层是 `pread`/`pwrite`，不同线程读写同一文件天然安全（OS 保证） |
| **需要协调的是"结构性操作"** | 扩展、删除、截断、重命名——这些操作期间**不允许**有并发 I/O 或关闭 |
| **计数器即屏障** | `n_pending_ios > 0` ⇒ 不能关文件；`n_pending_flushes > 0` ⇒ 不能删表空间 |

> **代价**：等待方式是**轮询 + 睡眠**（`space_extend` 里 20μs / 100ms），不是事件驱动。源码注释自嘲：*"It'd have been better to use an event driven mechanism but the entire module is peppered with polling code."*

#### 三、`page_no → 文件偏移` 的映射是"哑"的

```cpp
auto offset = (os_offset_t)page_no * page_size.physical;
offset += byte_offset;
```

**LBA 完全由 `page_no << 14` 决定**。这意味着：

- 页的物理位置由逻辑页号线性决定，**与底层设备的物理布局无关**；
- 在云盘上，这层映射之后还要再做一次 LBA→chunk 的映射——**MySQL 完全不知情**（见 [`../cloud/cloud_storage.md`](../cloud/cloud_storage.md)）；
- 顺序性只能靠"相邻 `page_no`"来近似，这是预读与邻接刷盘能工作的前提。

#### 四、为什么 `IORequest` 的压缩/加密语义在 fil 层注入

`buf_flush_write_block_low` 只说"写这个页"，**不知道**它要不要压缩、用什么密钥加密。这些语义在 `Fil_shard::do_io` 里补上：

```cpp
fil_io_set_encryption(req_type, page_id, space);
req_type.block_size(file->block_size);
```

> **设计收益**：上层只描述"意图"，底层统一决定"怎么变换"。这让加密/压缩对 Buffer Pool 完全透明。

### 他库对比

| 数据库 | 表空间元数据管理 |
|--------|----------------|
| **MySQL / InnoDB** | `fil_system` + `Fil_shard × 68`，内存缓存 + 分片 mutex |
| **PostgreSQL** | 没有独立的"表空间缓存层"——`relfilenode` → 文件路径由 `smgr`（`md.c`）直接算，靠 OS 的 open cache |
| **Oracle** | 数据字典 + 控制文件，ASM 时代由 ASM 实例管理文件布局 |

**差异根源**：MySQL 支持"一个表空间多个文件"（`fil_space_t.files` 是向量，最后一文件可自动扩展），所以需要一层元数据；PG 一个 relation 就是一坨文件（可能分 segment），映射更简单。

---

## 核心实现

### 三层结构与分片

```
fil_system（全局单例，fil0fil.cc）
  └── Fil_shard × 68                ← 路由：space_id % 64；undo 走 UNDO_SHARDS_START 之后
        └── m_shards[i]:
              ├── mutex（每 shard 一把，LATCH_ID_FIL_SHARD）
              ├── m_spaces    : 本 shard 的 fil_space_t 集合
              ├── m_unflushed_spaces : 有未刷改动的表空间链表
              ├── m_LRU       : 打开的文件句柄 LRU（受 innodb_open_files 限制）
              └── m_modification_counter : 本 shard 的全局写序号
```

```cpp
// storage/innobase/fil/fil0fil.cc
/** Shard ID for undo tablespaces. */
constexpr size_t UNDO_SHARDS_START = 64;
/** Total number of shards. */
constexpr size_t MAX_SHARDS = 68;
```

**`fil_space_t`（一个表空间）**的关键成员：

| 字段 | 用途 |
|------|------|
| `id` / `name` | 表空间标识 |
| `files` | `std::vector<fil_node_t>`——**一个表空间可以多个文件**（最后一文件可自动扩展） |
| `size` | 表空间总页数 |
| `flags` | 页大小、压缩类型、加密等 |
| `purpose` | `FIL_TYPE_TABLESPACE` / `FIL_TYPE_TEMPORARY` / `FIL_TYPE_LOG` / `FIL_TYPE_IMPORT` |
| `stop_new_ops` | 正在被 drop/truncate，禁止新操作 |
| `n_pending_flushes` | 正在 fsync 中（**阻止 drop**） |
| `n_pending_ops` | 待处理的 change buffer merge |
| `m_undo_extend` / `m_undo_initial` | undo 自适应扩展量 |

**`fil_node_t`（一个物理文件）**的关键成员：

| 字段 | 用途 |
|------|------|
| `handle` / `name` / `is_open` | 文件句柄与状态 |
| `size` | 本文件的页数 |
| `flush_size` | **最后一次 fsync 时的文件大小**（`O_DIRECT_NO_FSYNC` 下靠它触发 fsync） |
| `n_pending_ios` | 在途 I/O 数（**阻止 close**） |
| `n_pending_flushes` | 在途 fsync 数（并发去重） |
| `is_being_extended` | 正在扩展（**扩展之间的互斥**） |
| `modification_counter` / `flush_counter` | 写序号 / 已刷到的序号 |
| `sync_event` | fsync 的同步事件（**合并 fsync** 用） |
| `block_size` | 设备扇区大小 |
| `punch_hole` | 是否支持打洞（page compression） |

---

#### 分片数：68 个，其中 4 个留给 undo

`storage/innobase/fil/fil0fil.cc:331-347`：

```c
#ifndef UNIV_HOTBACKUP
/** Maximum number of shards supported. */
static const size_t MAX_SHARDS = 68;

/** Number of undo shards to reserve. */
static const size_t UNDO_SHARDS = 4;

/** The UNDO logs have their own shards (4). */
static const size_t UNDO_SHARDS_START = MAX_SHARDS - UNDO_SHARDS;
#else  /* !UNIV_HOTBACKUP */

/** Maximum number of shards supported. */
static const size_t MAX_SHARDS = 1;

/** The UNDO logs have their own shards (4). */
static const size_t UNDO_SHARDS_START = 0;
#endif /* !UNIV_HOTBACKUP */
```

/* 【注】★ 分片是 **68 = 64 普通 + 4 undo**，不是 64。undo 单独分片是为了让
   undo 表空间的 I/O 不被普通表空间的 hash/LRU 争用拖住。 */

路由算法（`fil0fil.cc:1650-1669`）：

```c
  /** Fil_shard by space ID.
  @param[in]    space_id        Tablespace ID
  @return reference to the shard */
  [[nodiscard]] Fil_shard *shard_by_id(space_id_t space_id) const {
#ifndef UNIV_HOTBACKUP
    if (fsp_is_undo_tablespace(space_id)) {
      const size_t limit = space_id % UNDO_SHARDS;

      return m_shards[UNDO_SHARDS_START + limit];
    }

    ut_ad(m_shards.size() == MAX_SHARDS);

    return m_shards[space_id % UNDO_SHARDS_START];
#else  /* !UNIV_HOTBACKUP */
    ut_ad(m_shards.size() == 1);

    return m_shards[0];
#endif /* !UNIV_HOTBACKUP */
  }
```

#### 分片设计总纲（含"谁保护什么"）

`storage/innobase/fil/fil0fil.cc:255-273`：

```c
Some operating systems do not support many open files at the same time, or have
a limit set for user or process. Therefore, we put the open files that can be
easily closed in an LRU-list. If we need to open another file, we may close the
file at the end of the LRU-list. When an I/O-operation is pending on a file, the
file cannot be closed - we take the file nodes with pending I/O-operations out
of the LRU-list and keep a count of pending operations for each such file node.
When an operation completes, we decrement the count and return the file to the
LRU-list if the count drops to zero.

The data structure (Fil_shard) that keeps track of the tablespace ID to
fil_space_t* mapping are hashed on the tablespace ID. The tablespace name to
fil_space_t* mapping is stored in the same shard. A shard tracks the flushing
and open state of a file. When we run out open file handles, we use a ticketing
system to serialize the file open, see Fil_shard::reserve_open_slot() and
Fil_shard::release_open_slot().

When updating the global/shared data in Fil_system acquire the mutexes of
all shards in ascending order. The shard mutex covers the fil_space_t data
members as noted in the fil_space_t and fil_node_t definition. */
```

/* 【注】★ 三句话把三层结构讲完了：① 有 pending I/O 的文件**要移出 LRU**，
   归零后放回——这是"打开文件的 LRU 淘汰"与"I/O 并发"的耦合点；
   ② 文件句柄不够时用 **ticketing**（`reserve_open_slot`）而不是无脑关文件；
   ③ 要动**全局**数据时必须**按 shard id 升序**拿所有 mutex（防死锁）。 */

#### `Fil_shard` 的成员（它定义在 .cc 里，不在头文件）

`storage/innobase/fil/fil0fil.cc:1218-1270`：

```c
 private:
  /** Fil_shard ID */
  const size_t m_id;

  /** Tablespace instances hashed on the space id */
  Spaces m_spaces;

  /** Tablespace instances hashed on the space name */
  Names m_names;
  ...
  /** Deleted tablespaces. All pages for these tablespaces in the buffer pool
  will be passively deleted. They need not be written. Once the reference count
  is zero, this fil_space_t can be deleted from m_deleted_spaces and removed
  from memory. All reads and writes must be done under the shard mutex. */
  Deleted_spaces m_deleted_spaces;
  ...
  /** Base node for the LRU list of the most recently used open
  files with no pending I/O's; if we start an I/O on the file,
  we first remove it from this list, and return it to the start
  of the list when the I/O ends; the system tablespace file is
  not put to this list: it is opened after the startup, and kept
  open until shutdown */

  File_list m_LRU;

  /** Base node for the list of those tablespaces whose files contain unflushed
  writes; those spaces have at least one file where modification_counter >
  flush_counter */
  Space_list m_unflushed_spaces;

  /** When we write to a file we increment this by one */
  int64_t m_modification_counter;

  /** Mutex protecting this shard. */
  mutable ib_mutex_t m_mutex;
```

/* 【注】★ 三个容器要分清：`m_spaces`（按 id）/ `m_names`（按名）/ `m_LRU`（已打开且**无 pending I/O** 的文件）。
   `m_unflushed_spaces` 是"有未刷写的 space"链表——`fil_flush_file_spaces()` 就直接遍历它。
   `m_modification_counter` 是**全局单调**的，写完成一次就 ++，用来给每次写打序号。 */

★ **真名纠错**：`Fil_shard` 里**没有** `m_n_pending_io` / `m_n_open` / `m_fsync_no`。打开文件数是**全局原子量**（`fil0fil.cc:288-292`）：

```c
/** Number of pending tablespace flushes */
std::atomic<std::uint64_t> fil_n_pending_tablespace_flushes = 0;

/** Number of files currently open */
std::atomic_size_t fil_n_files_open{0};
```

#### `fil_space_t`：成员**没有** `m_` 前缀

`storage/innobase/include/fil0fil.h:426-517`（节选）：

```c
 public:
  /** true if we want to rename the .ibd file of tablespace and
  want to temporarily prevent other threads from opening the file that is being
  renamed.  */
  bool prevent_file_open{};
  ...
  /** We set this true when we start deleting a single-table
  tablespace.  When this is set following new ops are not allowed:
  * read IO request
  * ibuf merge
  * file flush
  Note that we can still possibly have new write operations because we
  don't check this flag when doing flush batches. */
  bool stop_new_ops{};
  ...
  /** Purpose */
  fil_type_t purpose;

  /** Files attached to this tablespace. Note: Only the system tablespace
  can have multiple files, this is a legacy issue. */
  Files files{};

  /** Tablespace file size in pages; 0 if not known yet */
  page_no_t size{};

  /** FSP_SIZE in the tablespace header; 0 if not known yet */
  page_no_t size_in_header{};
  ...
  /** This is positive when flushing the tablespace to disk;
  dropping of the tablespace is forbidden if this is positive */
  uint32_t n_pending_flushes{};

  /** This is positive when we have pending operations against this
  tablespace. The pending operations can be ibuf merges or lock
  validation code trying to read a block.  Dropping of the tablespace
  is forbidden if this is positive.  Protected by Fil_shard::m_mutex. */
  uint32_t n_pending_ops{};
```

/* 【注】★ 两个计数器语义不同：`n_pending_flushes` = 正在 fsync；
   `n_pending_ops` = ibuf merge / 校验读这类**逻辑**操作。两者非 0 都**禁止删表空间**。 */

而 `m_version` / `m_n_ref_count` 这两段长注释正是"为什么它们不用 mutex"的答案（`fil0fil.h:347-424`，节选）：

```c
  /** All pages in the buffer pool that reference this fil_space_t instance with
  version before this version can be lazily freed or reused as free pages.
  They should be rejected if there is an attempt to write them to disk.

  Writes to m_version are guarded by the exclusive MDL/table lock latches
  acquired by the caller, as stated in docs. Note that the Fil_shard mutex seems
  to be latched in 2 of 3 usages only, so is not really an alternative.
  ...
  b) in case we don't not have the MDL latches, we may read an outdated value.
  This happens for pages that are seen during for example LRU or flush page
  scans. These pages are not needed for the query itself. The read is to decide
  if the page can be safely discarded. Reading incorrect value can lead to no
  action being executed. Reading incorrect value can't lead to page being
  incorrectly evicted.
  */
  std::atomic<uint32_t> m_version{};

  /** Number of buf_page_t entries that point to this instance.

  This field is guarded by the Fil_shard mutex and the "reference
  count system". The reference count system here is allowing to take a "latch"
  on the space by incrementing the reference count, and release it by
  decrementing it.
  ...
  There is also an opposite race possible: while we check for ref count being
  zero, another thread may be decrementing it in parallel, and we might miss
  that if we check too soon. This is benign, as it will result in us not
  reclaiming the memory we could (but not have to) free, and will return to the
  check on next checkpoint.
  */
  std::atomic_size_t m_n_ref_count{};
```

/* 【注】★ 这段注释值得全文读——它明确承认了两处"宽松"：**没有 MDL 时读到的 version 可能是旧值**，
   以及**ref count 检查可能漏掉正在递减的线程**；然后论证为什么**两者都是良性的**（最坏只是"没回收/没动作"，不会误淘汰页）。
   这是"用单调版本号 + 引用计数代替严格加锁"的典型范例。 */

#### `fil_node_t`：I/O 计数在这层

`storage/innobase/include/fil0fil.h:154-233`（节选）：

```c
struct fil_node_t {
  /** Returns true if the file can be closed. */
  bool can_be_closed() const;
  /** Returns true if the file is flushed. */
  bool is_flushed() const {
    ut_ad(modification_counter >= flush_counter);
    return modification_counter == flush_counter;
  }
  /** Sets file to flushed state. */
  void set_flushed() { flush_counter = modification_counter; }
  ...
  /** whether this file is open. Note: We set the is_open flag after
  we increase the write the MLOG_FILE_OPEN record to redo log. Therefore
  we increment the in_use reference count before setting the OPEN flag. */
  bool is_open;

  /** file handle (valid if is_open) */
  pfs_os_file_t handle;

  /** event that groups and serializes calls to fsync */
  os_event_t sync_event;
  ...
  /** Size of the file when last flushed, used to force the flush when file
  grows to keep the filesystem metadata synced when using O_DIRECT_NO_FSYNC */
  page_no_t flush_size;
  ...
  /** count of pending I/O's; is_open must be true if nonzero */
  size_t n_pending_ios;

  /** count of pending flushes; is_open must be true if nonzero */
  size_t n_pending_flushes;

  /** Set to true when a file is being extended. */
  bool is_being_extended;

  /** number of writes to the file since the system was started */
  int64_t modification_counter;

  /** the modification_counter of the latest flush to disk */
  int64_t flush_counter;
  ...
  /** whether the file system of this file supports PUNCH HOLE */
  bool punch_hole;
```

/* 【注】★ 关键一对：`modification_counter`（写了多少次）vs `flush_counter`（刷到哪次）。
   `is_flushed()` 就是两者相等。这是 fil 层判定"要不要 fsync"的**唯一**依据——
   **不存在** `m_fsync_no`。`sync_event` 则用来把同一个文件的并发 fsync **串行化**。 */

全局单例与初始化（`fil0fil.cc:1829-1831`、`:3629-3644`）：

```c
/** The **tablespace memory cache**. This variable is nullptr before the module is
initialized. */
static Fil_system *fil_system = nullptr;
```

```c
void fil_init(ulint max_n_open) {
  ...
  ut_a(fil_system == nullptr);

  ut_a(max_n_open > 0);

  fil_system = ut::new_withkey<Fil_system>(UT_NEW_THIS_FILE_PSI_KEY, MAX_SHARDS,
                                           max_n_open);
}
```

### 文件类型与后缀

#### 后缀：一张枚举 + 一个字符串表

`storage/innobase/include/fil0fil.h:559-578`：

```c
/** Common InnoDB file extensions */
enum ib_file_suffix {
  NO_EXT = 0,
  IBD = 1,
  CFG = 2,
  CFP = 3,
  IBT = 4,
  IBU = 5,
  DWR = 6,
  BWR = 7
};

extern const char *dot_ext[];

#define DOT_IBD dot_ext[IBD]
#define DOT_CFG dot_ext[CFG]
#define DOT_CFP dot_ext[CFP]
#define DOT_IBT dot_ext[IBT]
#define DOT_IBU dot_ext[IBU]
#define DOT_DWR dot_ext[DWR]
```

`storage/innobase/fil/fil0fil.cc:284-286`：

```c
/** Common InnoDB file extensions */
const char *dot_ext[] = {"",     ".ibd", ".cfg",   ".cfp",
                         ".ibt", ".ibu", ".dblwr", ".bdblwr"};
```

| 后缀 | 用途 | 判据/使用点 |
|---|---|---|
| `.ibd` | 普通 / 通用表空间数据文件 | `Fil_path::make_ibd_from_table_name()` |
| `.ibu` | **显式** undo 表空间 | `srv0start.cc:699-704` 启动扫描强制要求以 `.ibu` 结尾；`trx0purge.cc:887` 用它区分 implicit/explicit |
| `.ibt` | 会话临时表空间（`temp_*.ibt`） | `srv0tmp.cc:51-53` 前缀 `temp_` + `:167-172` 拼 `DOT_IBT` |
| `.cfg` / `.cfp` | 静默 / 导入用的元数据与传输密钥 | `dict0dd.cc:4790`（cfg）、`srv0start.cc:3116`（cfp）；`row0quiesce.cc:1015` 注释说明"恢复后必须删掉 .cfg，否则 drop database 会失败" |
| `.dblwr` / `.bdblwr` | doublewrite 文件（`DWR=6` / `BWR=7`） | 仅出现在 `dot_ext[]`；`BWR` **没有** `DOT_` 宏 |

★ **两个常见的"不存在"**：
- **`.ibz` 不存在**（`storage/innobase` 全目录 grep `ibz` **0 命中**）。
- **`.isl` 在 fil 层不存在**——全仓唯一残留是 5.7 升级代码 `sql/dd/upgrade_57/global.h:38` 的 `ISL_EXT = ".isl"`。`fil_rename_tablespace()` 里**没有** ISL 链接文件逻辑（`storage/innobase` grep `\.isl` 0 命中；`ISL` 只出现在 `fil0fil.cc:9439/9459` 的单测与 `dict0load.cc:1315` 的注释）。

用途枚举（`fil0fil.h:119-127`）：

```c
/** File types */
enum fil_type_t : uint8_t {
  /** temporary tablespace (temporary undo log or tables) */
  FIL_TYPE_TEMPORARY = 1,
  /** a tablespace that is being imported (no logging until finished) */
  FIL_TYPE_IMPORT = 2,
  /** persistent tablespace (for system, undo log or tables) */
  FIL_TYPE_TABLESPACE = 4,
};
```

#### 表空间名 ≠ 文件路径

★ `m_path_or_name` **不存在**。规则是一句注释，在三处重复出现（`fil0fil.h:1383-1387`、`fil0fil.cc:3238-3241`、`:3320-3322`）：

```c
/** Create a space memory object and put it to the fil_system hash table.
The tablespace name is independent from the tablespace file-name.
Error messages are issued to the server log.
@param[in]      name            Tablespace name
```

/* 【注】★ `fil_space_t::name` 是**逻辑名**（`dbname/tablename` 格式，`mem_strdup` 保存）；
   `fil_node_t::name` 才是**真实路径**（受 shard mutex + `log_sys->mutex` 保护）。两者分离，
   这样"重命名"只需要改 name map，不必动已打开的文件。 */

内部保留名（`fil0fil.h:81-88`）：

```c
/** This tablespace name is used internally during file discovery to open a
general tablespace before the data dictionary is recovered and available. */
static constexpr char general_space_name[] = "innodb_general";

/** This tablespace name is used as the prefix for implicit undo tablespaces
and during file discovery to open an undo tablespace before the DD is
recovered and available. */
static constexpr char undo_space_name[] = "innodb_undo";
```

#### 类型常量：不是 enum，是 `static const ulint`

`include/os0file.h`：

| 常量 | 值 | 说明 |
|---|---|---|
| `OS_DATA_FILE` | 100 | 数据文件（.ibd / 系统 / undo / temp） |
| `OS_LOG_FILE` | 101 | redo log |
| `OS_BUFFERED_FILE` | 102 | 小文件 / 写入字节数非扇区整数倍时强制 buffered |
| `OS_CLONE_DATA_FILE` | 103 | clone 拷贝的数据文件 |
| `OS_CLONE_LOG_FILE` | 104 | clone 拷贝的 redo |
| `OS_DBLWR_FILE` | 105 | doublewrite 文件 |
| `OS_REDO_LOG_ARCHIVE_FILE` | **105** | redo archive（与 DBLWR **同值**，历史遗留） |

> **为什么不用 enum**：避免 `-fshort-enums` 带来的 ABI 问题（这类约定见 `../server/plugin/abi.md`）。

**这些类型决定 O_DIRECT 是否生效**：只有 `OS_DATA_FILE` / `OS_CLONE_DATA_FILE` / `OS_DBLWR_FILE` 会走 O_DIRECT 分支，`OS_LOG_FILE` 不会（见 [`io.md`](io.md)）。

#### 文件后缀

`enum ib_file_suffix`（`fil0fil.h`）：`.ibd` / `.cfg` / `.cfp` / `.ibt` / `.ibu` / `.dblwr` / `.bdblwr`。

---

### 主链路 `fil_io` → `Fil_shard::do_io`

#### 入口

`storage/innobase/fil/fil0fil.cc`：

```cpp
dberr_t fil_io(const IORequest &type, bool sync, const page_id_t &page_id,
               const page_size_t &page_size, ulint byte_offset, ulint len,
               void *buf, void *message) {
  auto shard = fil_system->shard_by_id(page_id.space);
  ...
  auto const err = shard->do_io(type, sync, page_id, page_size, byte_offset,
                                len, buf, message);
  ...
  return err;
}
```

#### `Fil_shard::do_io` 的尾部：所有附加语义在这里补上

`fil0fil.cc`：

```cpp
  auto offset = (os_offset_t)page_no * page_size.physical;
  offset += byte_offset;
  ...
  /* Don't compress the log, page 0 of all tablespaces, tables compressed with
   the old compression scheme and all pages from the system tablespace. */
  if (req_type.is_write && !page_size.is_compressed &&
      page_id.page_no > 0 && IORequest::is_punch_hole_supported &&
      file->punch_hole) {
    req_type.set_punch_hole;
    req_type.compression_algorithm(space->compression_type);
  } else {
    req_type.clear_compressed;
  }

  /* Set encryption information. */
  fil_io_set_encryption(req_type, page_id, space);
  req_type.block_size(file->block_size);
  ...
  /* Queue the aio request */
  err = os_aio(
      req_type, aio_mode, file->name, file->handle, buf, offset, len,
      fsp_is_system_temporary(page_id.space) ? false : srv_read_only_mode,
      file, message);
```

**逐段解释**：

1. **地址映射**：`offset = page_no × page_size.physical + byte_offset`。**LBA 完全由 `page_no << 14` 决定**——页的物理位置与底层设备布局无关（云盘上还要再做一次映射，MySQL 不知情）。
2. **punch hole 决策（page compression）**：写 + 非压缩表 + **非 page 0** + 文件系统支持打洞 → 打上 `PUNCH_HOLE` 与压缩算法。**排除 page 0**（页 0 是表空间头，不能被"打洞"成稀疏文件）。
3. **加密注入**：`fil_io_set_encryption` 把密钥信息塞进 `IORequest`；真正的加密在更底层的 `os_file_encrypt_page`（见 [`io.md`](io.md)）。
4. **下发**：`os_aio` 是同步/异步的分流点，模式来自 `get_AIO_mode`（见下）。

---

### 透明页压缩（TPC）：压缩本体在 compression.md，fil 层只做注入与打洞

> `COMPRESSION='zlib'|'lz4'` 的完整实现链（压缩页头 6 字段、`os_file_compress_page`/`Compression::deserialize` 完整贴码、dblwr 先压后加密、恢复期算法反推）→ [`../feat/compression.md`](../feat/compression.md) 透明页压缩节。本节只交代 fil 层的职责边界：**`do_io` 的四条件注入**（见上方主链路节：写 + 非 zip 页 + `page_no>0` + 打洞可用）与**打洞失败降级**——`os_file_punch_hole` 返回 `DB_IO_NO_PUNCH_HOLE`（文件系统 `ENOTSUP`）时 `fil_no_punch_hole`（fil0fil.cc:8861）把 `file->punch_hole` 永久置 false，之后该文件所有页整页原样写、不再压缩。

### ★ AIO 模式的三选一（含缺页读为何是同步）

#### `Fil_shard::get_AIO_mode`（`fil0fil.cc`）

```cpp
AIO_mode Fil_shard::get_AIO_mode(const IORequest &type, bool sync) {
  if (sync) {
    return AIO_mode::SYNC;
  } else if (type.is_ibuf) {
    return AIO_mode::IBUF;
  }
  return AIO_mode::NORMAL;
}
```

| 模式 | 常量 | 何时用 |
|------|------|--------|
| `AIO_mode::SYNC` | 24 | `sync == true`——**直接同步 `pwrite`/`pread`，不进 AIO 子系统** |
| `AIO_mode::NORMAL` | 21 | 普通异步 I/O（预读、刷脏） |
| `AIO_mode::IBUF` | 22 | **change buffer 相关的页读** |

> **`IBUF` 为什么单独存在**：ibuf merge 时要读入二级索引页。如果它和普通读抢同一批 AIO 槽位，可能出现"所有槽位都被 ibuf merge 的读占满，而 ibuf merge 又在等这些读完成"的死锁。**单独的 `s_ibuf` 数组 + 单独的线程**把这个环切断。

#### ★ 缺页读为什么是 `SYNC`（完整判定链）

这是理解 InnoDB 读路径最容易搞错的一处。完整证据链：

| 步骤 | 位置 | 证据 |
|---|---|---|
| 1 | `buf0rea.cc` | `buf_read_page_low(&err, /*sync=*/true, 0, BUF_READ_ANY_PAGE, ...)` |
| 2 | `fil0fil.cc` | `get_AIO_mode: if (sync) return AIO_mode::SYNC;` |
| 3 | `os0file.cc` | `if (aio_mode == AIO_mode::SYNC) { return os_file_read_func(...); }`——注释："*no need to use an i/o-handler thread*" |
| 4 | `os0file.cc` | `SyncFileIO::execute` → **`pread`** |
| 5 | `buf0rea.cc` | `if (sync) { /* The i/o is already completed when we arrive from fil_read */ ... }` |

**结论：单页缺页读 = 调用线程自己的 `pread`，不占 AIO 槽位，不需要 io-handler 线程。**

#### 真正走 `sync=false`（真 AIO）的三条路径

| 调用者 | sync | 说明 |
|---|---|---|
| `buf_read_ahead_random` / `_linear` | **false** | 预读；用 `DO_NOT_WAKE` 攒批，最后统一唤醒（`buf0rea.cc`） |
| `buf_read_ibuf_merge_pages` | 仅最后一页 true | `AIO_mode::IBUF` |
| `buf_read_recv_pages` | 仅最后一页 true | 崩溃恢复 |

#### 有些页会被强制降级为同步（`buf0rea.cc`）

```cpp
  if (ibuf_bitmap_page(page_id, page_size) || trx_sys_hdr_page(page_id)) {
    /* Trx sys header is so low in the latching order that we play
    safe and do not leave the i/o-completion to an asynchronous
    i/o-thread. Ibuf bitmap pages must always be read with
    synchronous i/o, to make sure they do not get involved in
    thread deadlocks. */
    sync = true;
  }
```

> **理由**：这两个页在 latching order 里位置极低。若由异步 io-handler 线程完成后处理（会去拿 ibuf 树上的 latch），可能造成死锁。

**对应的断言**（`fil0fil.cc`）：

```cpp
  ut_ad(recv_no_ibuf_operations || req_type.is_write ||
        !ibuf_bitmap_page(...) || sync);
```

#### ⭐ 并发的真正来源

N 个用户线程各缺一个**不同**的页 → N 个并发 `pread`（内核层面天然并行）。

**InnoDB 缺页读从不做页合并**——一次 `buf_read_page_low` 永远只发一个页。合并只发生在预读层：那也是**逐页循环调用** `buf_read_page_low`，只是用 `DO_NOT_WAKE` 攒批、最后统一唤醒 io 线程。

---

#### AIO 模式枚举：`AIO_mode`

★ 真名是 **`enum class AIO_mode`**（不是 `srv_aio_mode`；也不存在 `SIMULATED_WAKE_LATER` / `SIMULATED_WAKE_IMMEDIATE`——那是旧版枚举值，已删除）。`storage/innobase/include/os0file.h:634-653`：

```cpp
/** Win NT does not allow more than 64 */
static const ulint OS_AIO_N_PENDING_IOS_PER_THREAD = 32;

/** Modes for aio operations @{ */
enum class AIO_mode : size_t {
  /** Normal asynchronous i/o not for ibuf pages or ibuf bitmap pages */
  NORMAL = 21,

  /**  Asynchronous i/o for ibuf pages or ibuf bitmap pages */
  IBUF = 22,

  /** Asynchronous i/o where the calling thread will itself wait for
  the i/o to complete, doing also the job of the i/o-handler thread;
  can be used for any pages, ibuf or non-ibuf.  This is used to save
  CPU time, as we can do with fewer thread switches. Plain synchronous
  I/O is not as good, because it must serialize the file seek and read
  or write, causing a bottleneck for parallelism. */
  SYNC = 24
};
/** @} */
```

/* 【注】★ 注意 `SYNC` 的注释：**它仍然是"异步接口"，只是调用线程自己等**——
   省掉一次线程切换。而"真正的同步"（plain synchronous）被明确否定：因为 seek+read 串行化会成为瓶颈。 */

#### 三种实现的总纲（原文）

`storage/innobase/os/os0file.cc:215-285`：

```cpp
/**********************************************************************

InnoDB AIO Implementation:
=========================

We support native AIO for Windows and Linux. For rest of the platforms
we simulate AIO by special IO-threads servicing the IO-requests.
Therefore we have three specialized implementations.

What is common to all three of them, is that they use AIO array objects to keep
track of ongoing requests:
 - s_ibuf for reads of IBUF pages
 - s_reads for reads of other pages
 - s_writes for writes.
Another common trait, is that there are threads running io_handler_thread() tied
to these arrays:
 - 1 thread for s_ibuf array,
 - innodb_read_io_threads for s_reads array,
 - innodb_write_io_threads for s_writes array.
The s_ibuf helps avoid a deadlock when completing a read of regular page
requires performing IBUF merge, which in turn needs read request for IBUF page,
which might be blocked if we run out of free slots.
As IBUF needs to be empty when starting InnoDB in read-only mode, this mechanism
is not needed in read-only mode, so s_ibuf and associated thread are not
initialized then.
...
Simulated AIO:
==============
On platforms where we 'simulate' AIO, the following is a rough explanation
of the high level design.
All synchronous IO requests are serviced by the calling thread using
os_file_write/os_file_read. The Asynchronous requests are queued up
in an array by the calling thread.
Later these requests are picked up by the IO-thread and are serviced
synchronously.

Windows native AIO:
==================
If srv_use_native_aio is not set then Windows follow the same
code as Simulated AIO. If the flag is set then native AIO interface
is used. On Windows, one limitation is that if a file is opened
for AIO no synchronous IO can be done on it. ...
If an asynchronous request is made the calling thread not only queues it in the
array but also submits the requests to OS using OVERLAPPED ReadFile/WriteFile().
The io_handler_thread() thread then collects the completed IO request from the
segment of SRV_N_PENDING_IOS_PER_THREAD slots of the array it is responsible for
with WaitForMultipleObjects() and calls completion routine on it.

Linux native AIO:
=================
If we have libaio installed on the system and innodb_use_native_aio
is set to true we follow the code path of native AIO, otherwise we
do Simulated AIO.
If a synchronous IO request is made, it is handled by calling
os_file_write/os_file_read.
If an asynchronous request is made the calling thread not only queues it in the
array but also submits the requests to OS using io_submit().
The io_handler_thread() thread then collects the completed IO request from the
segment of 8 * OS_AIO_N_PENDING_IOS_PER_THREAD slots of the array it is
responsible for with io_getevents() and calls completion routine on it.

**********************************************************************/
```

/* 【注】★ 为什么要有**独立的 s_ibuf 数组**：注释讲得很清楚——读完一个普通页后可能要
   触发 IBUF merge，而 merge 又要读 IBUF 页；如果共用同一个 slot 池，就可能在
   "slot 耗尽"时自锁。**用独立数组 + 独立线程打破这个循环依赖**。
   只读模式下 IBUF 必为空，所以干脆不初始化它。 */

#### 分派：一个 `if` 三分

`storage/innobase/os/os0file.cc:5873-5903`：

```cpp
dberr_t os_aio_handler(ulint segment, fil_node_t **m1, void **m2,
                       IORequest *request) {
  dberr_t err;

  if (srv_use_native_aio) {
    srv_set_io_thread_op_info(segment, "native aio handle");

#ifdef WIN_ASYNC_IO

    err = os_aio_windows_handler(segment, m1, m2, request);

#elif defined(LINUX_NATIVE_AIO)

    err = os_aio_linux_handler(segment, m1, m2, request);
#else
    ut_error;

    err = DB_ERROR; /* Eliminate compiler warning */

#endif /* WIN_ASYNC_IO */

  } else {
    srv_set_io_thread_op_info(segment, "simulated aio handle");

    err = os_aio_simulated_handler(segment, m1, m2, request);
  }

  return (err);
}
```

初始化（`os0file.cc:6354-6371`）：

```cpp
bool os_aio_init(ulint n_readers, ulint n_writers) {
  /* Maximum number of pending aio operations allowed per segment */
  ulint limit = 8 * OS_AIO_N_PENDING_IOS_PER_THREAD;

#ifdef _WIN32
  if (srv_use_native_aio) {
    limit = SRV_N_PENDING_IOS_PER_THREAD;
  }
#endif /* _WIN32 */

  /* Get sector size for DIRECT_IO. In this case, we need to
  know the sector size for aligning the write buffer. */
#if !defined(NO_FALLOCATE) && defined(UNIV_LINUX)
  os_fusionio_get_sector_size();
#endif /* !NO_FALLOCATE && UNIV_LINUX */

  return (AIO::start(limit, n_readers, n_writers));
}
```

/* 【注】每 segment 上限 = `8 × 32 = 256` 个 pending 请求（Windows native 例外，用 `SRV_N_PENDING_IOS_PER_THREAD`）。 */

#### native 的探测与回落

★ 真名：`srv_use_native_aio`（不是 `os_aio_use_native_aio`），探测函数 `AIO::is_linux_native_aio_supported()`。

```cpp
bool srv_use_native_aio = false;
```

```cpp
/** Checks if the system supports native linux aio. On some kernel
versions where native aio is supported it won't work on tmpfs. In such
cases we can't use native aio as it is not possible to mix simulated
and native aio.
@return: true if supported, false otherwise. */
bool AIO::is_linux_native_aio_supported() {
  int fd;
  io_context_t io_ctx;
  const char *name;

  if (!linux_create_io_ctx(1, &io_ctx)) {
    /* The platform does not support native aio. */

    return (false);

  } else if (!srv_read_only_mode) {
    /* Now check if tmpdir supports native aio ops. */
    fd = innobase_mysql_tmpfile(nullptr);
    ...
    name = "tmpdir";
  } else {
    const auto file_path = srv_sys_space.first_datafile()->filepath();

    fd = ::open(file_path, O_RDONLY);
    ...
    name = file_path;
  }
  ...
  if (!srv_read_only_mode) {
    io_prep_pwrite(p_iocb, fd, buf, UNIV_PAGE_SIZE, 0);

  } else {
    ut_a(UNIV_PAGE_SIZE >= 512);
    io_prep_pread(p_iocb, fd, buf, 512, 0);
  }

  int err = io_submit(io_ctx, 1, &p_iocb);

  if (err >= 1) {
    /* Now collect the submitted IO request. */
    err = io_getevents(io_ctx, 1, 1, &io_event, nullptr);
  }
  ...
```

/* 【注】★ 探测不是"libaio 在不在"，而是**真发起一次 `io_submit` + `io_getevents`**，
   并且特意在 **tmpdir** 上测——注释说得很明白：某些内核上 tmpfs **不支持** native aio，
   而"不能混用 simulated 与 native"，所以只能整体放弃。这是很多"明明装了 libaio 却显示
   `Linux Native AIO disabled`"的根因。 */

失败就回落（`os0file.cc:6089-6097`）：

```cpp
bool AIO::start(ulint n_per_seg, ulint n_readers, ulint n_writers) {
#if defined(LINUX_NATIVE_AIO)
  /* Check if native aio is supported on this system and tmpfs */
  if (srv_use_native_aio && !is_linux_native_aio_supported()) {
    ib::warn(ER_IB_MSG_829) << "Linux Native AIO disabled.";

    srv_use_native_aio = false;
  }
#endif /* LINUX_NATIVE_AIO */
```

默认**开启**（`ha_innodb.cc:22918-22921`）：

```cpp
static MYSQL_SYSVAR_BOOL(use_native_aio, srv_use_native_aio,
                         PLUGIN_VAR_NOCMDARG | PLUGIN_VAR_READONLY,
                         "Use native AIO if supported on this platform.",
                         nullptr, nullptr, true);
```

#### ★ 缺页读为什么是同步：一条硬编码的 `true`

`sync` → `AIO_mode::SYNC` 的判据（真名 `Fil_shard::get_AIO_mode`，`fil0fil.cc:7590-7602`）：

```cpp
AIO_mode Fil_shard::get_AIO_mode(const IORequest &, bool sync) {
#ifndef UNIV_HOTBACKUP
  if (sync) {
    return AIO_mode::SYNC;

  } else {
    return AIO_mode::NORMAL;
  }
#else  /* !UNIV_HOTBACKUP */
  ut_a(sync);
  return AIO_mode::SYNC;
#endif /* !UNIV_HOTBACKUP */
}
```

调用处还有一条断言——**ibuf bitmap 页必须同步读**（`fil0fil.cc:7626-7631`）：

```cpp
#ifndef UNIV_HOTBACKUP
  /* ibuf bitmap pages must be read in the sync AIO mode: */
  ut_ad(recv_no_ibuf_operations || req_type.is_write() ||
        !ibuf_bitmap_page(page_id, page_size) || sync);

  auto aio_mode = get_AIO_mode(req_type, sync);
#endif /* !UNIV_HOTBACKUP */
```

而 `buf_read_page()` **直接硬编码** `true`（`buf0rea.cc:293-311`）：

```cpp
bool buf_read_page(const page_id_t &page_id, const page_size_t &page_size) {
  ulint count;
  dberr_t err;

  count = buf_read_page_low(&err, true, 0, BUF_READ_ANY_PAGE, page_id,
                            page_size, false);

  srv_stats.buf_pool_reads.add(count);
  ...
```

预读则相反，传 `false`（`buf0rea.cc:252-260`）：

```cpp
    /* It is only sensible to do read-ahead in the non-sync aio
    mode: hence false as the first parameter */

    const page_id_t cur_page_id(page_id.space(), i);

    if (!ibuf_bitmap_page(cur_page_id, page_size)) {
      count += buf_read_page_low(&err, false, IORequest::DO_NOT_WAKE, ibuf_mode,
                                 cur_page_id, page_size, false);
```

★ **完整链路结论**：`buf_read_page()` 硬编码 `sync=true` → `do_io` → `get_AIO_mode(req, true)` → `AIO_mode::SYNC` → `os_aio_func()` 在**开头就** `return os_file_read_func(...)`，**不进 slot、不唤醒 io 线程**：

```cpp
  if (aio_mode == AIO_mode::SYNC) {
    /* This is actually an ordinary synchronous read or write:
    no need to use an i/o-handler thread. NOTE that if we use
    Windows "async" overlapped i/o, Windows does not allow us to use
    ordinary synchronous operations etc. on the same file. ...
    Also note that the Performance Schema instrumentation has
    been performed by current os_aio_func()'s wrapper function
    pfs_os_aio_func(). */

    if (type.is_read()) {
      return (os_file_read_func(type, name, file.m_file, buf, offset, n));
    }

    ut_ad(type.is_write());
    return (os_file_write_func(type, name, file.m_file, buf, offset, n));
  }
```

/* 【注】★ 为什么缺页读要同步：发起者（用户线程）**就在等这一页**，
   交给 io 线程处理只是多两次线程切换；而且此时它持有该页的 io_fix 与可能的
   buf_pool 锁，异步化没有收益。**预读则相反**——发起者不等这批页，所以走异步，
   并且带上 `IORequest::DO_NOT_WAKE` 批量提交后再统一唤醒。 */

#### 请求槽：真名是 `struct Slot`

★ `os_aio_slot_t` **不存在**（8.0 已改名）。`storage/innobase/os/os0file.cc:297-402`（节选）：

```cpp
/** The asynchronous I/O context */
struct Slot {
  /** index of the slot in the aio array */
  uint16_t pos{0};

  /** true if this slot is reserved */
  bool is_reserved{false};

  /** time when reserved */
  std::chrono::steady_clock::time_point reservation_time;

  /** buffer used in i/o */
  byte *buf{nullptr};

  /** Buffer pointer used for actual IO. We advance this
  when partial IO is required and not buf */
  byte *ptr{nullptr};

  /** OS_FILE_READ or OS_FILE_WRITE */
  IORequest type{IORequest::UNSET};

  /** file offset in bytes */
  os_offset_t offset{0};
  ...
  /** used only in simulated aio: true if the physical i/o
  already made and only the slot message needs to be passed
  to the caller of os_aio_simulated_handler */
  bool io_already_done{false};

  /** The file node for which the IO is requested. */
  fil_node_t *m1{nullptr};

  /** the requester of an aio operation and which can be used
  to identify which pending aio operation was completed */
  void *m2{nullptr};

  /** AIO completion status */
  dberr_t err{DB_ERROR_UNSET};

#ifdef WIN_ASYNC_IO
  ...
#elif defined(LINUX_NATIVE_AIO)
  /** Linux control block for aio */
  struct iocb control;
  ...
#endif /* WIN_ASYNC_IO */
```

/* 【注】`m1` = `fil_node_t*`、`m2` = `buf_page_t*`——这两个"消息"在 `fil_aio_wait()`
   里被取出分别用于 `complete_io()` 与 `buf_page_io_complete()`。 */

#### io 线程：一个死循环

```cpp
/** I/o-handler thread function.
@param[in]      segment         The AIO segment the thread will work on */
static void io_handler_thread(ulint segment) {
  while (srv_shutdown_state.load() != SRV_SHUTDOWN_EXIT_THREADS ||
         buf_flush_page_cleaner_is_active() || !os_aio_all_slots_free()) {
    fil_aio_wait(segment);
  }
}
```

/* 【注】★ 退出条件值得记：**必须等 `os_aio_all_slots_free()`**——即所有槽都空闲才退，
   否则会丢 I/O 完成回调。 */

simulated 模式下会**合并相邻请求**（`os0file.cc:208-209`）：

```cpp
/** In simulated aio, merge at most this many consecutive i/os */
static const ulint OS_AIO_MERGE_N_CONSECUTIVE = 64;
```

/* 【注】最多合并 64 个连续的 I/O。这是 simulated AIO **唯一的"批量"优化**
   ——native AIO 由内核自己做。 */

### I/O 并发控制（flag 与计数器体系）

对**同一个文件**的并发操作不靠锁，靠一组标志位与计数器。这套机制决定了"为什么大表 DROP/TRUNCATE 有时会卡住"。

| 场景 | 机制 |
|------|------|
| **文件扩展中**（`Fil_shard::space_extend`） | `fil_node_t::is_being_extended = true`——**扩展之间的互斥**；同时 `n_pending_ios > 0` 阻止 close/rename/delete |
| **删表**（`fil_delete_tablespace`） | 先 `fil_space_t::stop_new_ops = true`，再检查三类 pending 全部归零：change buffer merge（`n_pending_ops`）、异步 I/O（`n_pending_ios`）、文件 flush（`n_pending_flushes`） |
| **TRUNCATE** | `is_being_truncated = true` + 同样的 pending 检查 |
| **RENAME** | `stop_ios = true`，**阻止该文件上所有 I/O** |
| 异步读时发现 `stop_new_ops` | **返回错误**（但同步读与异步写仍被允许） |
| flush 时发现 `stop_new_ops` / `is_being_truncated` | **跳过**该文件的 flush（不报错） |

**能关闭一个文件的条件**（`fil_node_t::can_be_closed`，`fil0fil.cc`）：

```cpp
  if (n_pending_ios != 0)       return false;   // 等在途 I/O
  if (n_pending_flushes != 0)   return false;   // 等在途 fsync
  if (is_being_extended)        return false;   // ★ 等扩展完成
  if (is_fast_shutdown)       return true;    // fast shutdown=2 例外
```

**`is_being_extended` 为什么不能只用 `n_pending_ios`**：`n_pending_ios` 是"文件正在被读写"的**通用计数**，无法表达"**扩展操作正在进行**"这一特定状态。两个扩展线程之间需要互斥（否则会重复计算扩展量、重复 `fallocate`、把 `space->size` 加两次），这就是 `is_being_extended` 的独立职责。

> **实践意义**：`DROP TABLE` / `TRUNCATE` 在大表上有 pending I/O 时**会等待**，这就是"删表卡住"的根因（也解释了为什么阿里 RDS 与 Percona 各自做了 buffer pool 层面的优化来缩短这个窗口）。

---

#### `IORequest`：可 OR 的 flag 位

`storage/innobase/include/os0file.h:267-326`：

```cpp
/** Types for AIO operations @{ */

/** No transformations during read/write, write as is. */
#define IORequestRead IORequest(IORequest::READ)
#define IORequestWrite IORequest(IORequest::WRITE)

/**
The IO Context that is passed down to the low level IO code */
class IORequest {
 public:
  /** Flags passed in the request, they can be ORred together. */
  enum {
    UNSET = 0,
    READ = 1,
    WRITE = 2,

    /** Request for a doublewrite page IO */
    DBLWR = 4,

    /** Enumerations below can be ORed to READ/WRITE above*/

    /** Data file */
    DATA_FILE = 8,

    /** Log file request*/
    LOG = 16,

    /** Disable partial read warnings */
    DISABLE_PARTIAL_IO_WARNINGS = 32,

    /** Do not to wake i/o-handler threads, but the caller will do
    the waking explicitly later, in this way the caller can post
    several requests in a batch; NOTE that the batch must not be
    so big that it exhausts the slots in AIO arrays! NOTE that
    a simulated batch may introduce hidden chances of deadlocks,
    because I/Os are not actually handled until all
    have been posted: use with great caution! */
    DO_NOT_WAKE = 64,

    /** Ignore failed reads of non-existent pages */
    IGNORE_MISSING = 128,

    /** Use punch hole if available, only makes sense if
    compression algorithm != NONE. Ignored if not set */
    PUNCH_HOLE = 256,

    /** Force raw read, do not try to compress/decompress.
    This can be used to force a read and write without any
    compression e.g., for redo log, merge sort temporary files
    and the truncate redo log. */
    NO_COMPRESSION = 512,

    /** Row log used in online DDL */
    ROW_LOG = 1024,

    /** We optimise cases where punch hole is not done if the compressed length
    of the page is the same as the original size of the page. Ignore such
    optimisations if this flag is set. */
    DISABLE_PUNCH_HOLE_OPTIMISATION = 2048
  };
```

/* 【注】★ `DO_NOT_WAKE = 64` 那段的警告要读：**批量提交不用太大**，否则会耗尽 AIO 槽；
   而且 simulated 模式下"批量"反而可能造死锁——因为**所有请求都 post 完之前，一个都不会真正执行**。 */

#### pending 计数器的加与减

**加**（`Fil_shard::prepare_file_for_io`，`fil0fil.cc:7429-7455`）：

```cpp
bool Fil_shard::prepare_file_for_io(fil_node_t *file) {
  ut_ad(mutex_owned());

  fil_space_t *space = file->space;

  if (space->is_deleted()) {
    return false;
  }

  if (!file->is_open) {
    ut_a(file->n_pending_ios == 0);

    if (!open_file(file)) {
      return false;
    }
  }
  if (file->n_pending_ios == 0) {
    remove_from_LRU(file);
  }

  ++file->n_pending_ios;

  /* The file can't be in the LRU list. */
  ut_ad(!ut_list_exists(m_LRU, file));

  return true;
}
```

/* 【注】★ 两件事绑在一起：**打开**文件（没开就开），以及**移出 LRU**（第一个 pending 时）。
   这正是"有 pending I/O 的文件不能被关掉"的实现——它不在 LRU 里，淘汰逻辑就碰不到它。 */

**减**（`Fil_shard::complete_io`，`fil0fil.cc:7470-7515`）：

```cpp
/** Note that a write IO has completed.
@param[in,out]  file            File on which a write was completed */
void Fil_shard::write_completed(fil_node_t *file) {
  ut_ad(mutex_owned());

  ++m_modification_counter;

  file->modification_counter = m_modification_counter;

  if (fil_disable_space_flushing(file->space)) {
    /* We don't need to keep track of not flushed changes as either:
    - user has explicitly disabled buffering,
    - or it is FIL_TYPE_TEMPORARY space and we don't ever flush these. */
    ut_ad(!file->space->is_in_unflushed_spaces);

    file->set_flushed();

  } else {
    add_to_unflushed_list(file->space);
  }
}

/** Updates the data structures when an I/O operation finishes. Updates the
pending I/O's field in the file appropriately.
@param[in]      file            Tablespace file
@param[in]      type            Marks the file as modified type == WRITE */
void Fil_shard::complete_io(fil_node_t *file, const IORequest &type) {
  ut_ad(mutex_owned());

  ut_a(file->n_pending_ios > 0);

  --file->n_pending_ios;

  ut_ad(type.validate());

  if (type.is_write()) {
    ut_ad(!srv_read_only_mode || fsp_is_system_temporary(file->space->id));

    write_completed(file);
  }

  if (file->n_pending_ios == 0) {
    /* The file must be put back to the LRU list */
    add_to_lru_if_needed(file);
  }
}
```

/* 【注】① `write_completed` 把 shard 级**单调**的 `m_modification_counter` 赋给文件的
   `modification_counter`，再把 space 挂进 `m_unflushed_spaces`——`flush_file_spaces()` 之后就扫这个链表；
   ② 临时表空间 / 用户关了 buffering 时直接 `set_flushed()`（**永不刷**）；
   ③ `complete_io` **没有显式 broadcast 唤醒等待者**——放行靠的是"计数归零 + 放回 LRU"，
   等待方自己轮询（见下）。 */

AIO 完成回调串起 fil 与 buf（`fil0fil.cc:7924-7987`，节选）：

```cpp
  auto shard = fil_system->shard_by_id(file->space->id);

  shard->mutex_acquire();

  shard->complete_io(file, type);

  shard->mutex_release();
  ...
      /* async single page writes from the dblwr buffer don't have
      access to the page */
      if (m2 != nullptr) {
        auto bpage = static_cast<buf_page_t *>(m2);
        ut_d(bpage->take_io_responsibility());
        buf_page_io_complete(bpage, false);
      }
```

#### 等待 pending 归零：轮询，不是条件变量

★ `fil_wait_for_pending_io` / `Fil_shard::wait_for_pending_io` **不存在**。真名是 `Fil_shard::wait_for_pending_operations()`，配 `check_pending_io()`（`fil0fil.cc:4097-4120`、`:4122-4196`）：

```cpp
/** Check for pending IO.
@param[in]      space           Tablespace to check
@param[in]      file            File in space list
@param[in]      count           number of attempts so far
@return 0 if no pending else count + 1. */
ulint Fil_shard::check_pending_io(const fil_space_t *space,
                                  const fil_node_t &file, ulint count) const {
  ut_ad(mutex_owned());
  ut_a(space->n_pending_ops == 0);
  ...
  if (space->n_pending_flushes > 0 || file.n_pending_ios > 0) {
    if (count > 1000) {
      ib::warn(ER_IB_MSG_288, space->name, ulong{space->n_pending_flushes},
               size_t{file.n_pending_ios});
    }

    return count + 1;
  }

  return 0;
}
```

```cpp
  fil_space_t *sp = get_space_by_id(space_id);

  if (sp != nullptr) {
    sp->stop_new_ops = true;
  }
  ...
  do {
    mutex_acquire();

    sp = get_space_by_id(space_id);

    count = space_check_pending_operations(sp, count);

    mutex_release();

    if (count > 0) {
      std::this_thread::sleep_for(std::chrono::milliseconds(20));
    }

  } while (count > 0);
  ...
    count = check_pending_io(sp, file, count);
    ...
    if (count > 0) {
      std::this_thread::sleep_for(std::chrono::milliseconds(20));
    }

  } while (count > 0);
```

/* 【注】★ 两阶段等待：先置 `stop_new_ops`（**关门**），再 20 ms 轮询等 ops 归零，
   再等 I/O 归零。超过 1000 次（≈20 秒）才打 `ER_IB_MSG_288` 警告。
   这是"等 I/O"在 InnoDB 里的典型形态——**sleep 轮询而不是 cond_wait**。 */

删表空间时则更激进——放锁 + `yield` 忙等（`fil0fil.cc:4609-4631`）：

```cpp
    /* Wait for any pending writes. */
    while (file.n_pending_ios > 0 || file.n_pending_flushes > 0 ||
           file.is_being_extended) {
      /* Release and reacquire the mutex because we want the IO to complete. */
      mutex_release();

      std::this_thread::yield();

      mutex_acquire();
    }
```

/* 【注】★ 为什么这里用 `yield` 而不是 sleep：要等的是**自己放锁后才能推进**的 I/O完成回调，
   yield 让出 CPU 又立刻回来重试，比固定 sleep 20ms 快一个数量级。 */

### 文件扩展 `space_extend`

`Fil_shard::space_extend`（`fil0fil.cc`）。

#### 排队：为什么是轮询

```cpp
  for (;;) {
    mutex_acquire;
    space = get_space_by_id(space->id);
    if (size < space->size) { mutex_release; return true; }   // 已经够大
    file = &space->files.back;
    if (!file->is_being_extended) {
      file->is_being_extended = true;
      break;
    }
    mutex_release;
    if (!tbsp_extend_and_initialize) {
      std::this_thread::sleep_for(std::chrono::microseconds(20));
    } else {
      std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
  }
```

**为什么要释放 shard mutex 再等待**：扩展过程要做 `posix_fallocate` / 写零（毫秒级阻塞），持锁会冻结整个 shard。释放期间必须有 `is_being_extended` 表示"正在扩展"。

#### 怎么扩展

```
posix_fallocate(fd, node_start, len)     ← 预留空间、更新 FS 元数据，不写数据
      ↓ 失败（EINVAL/EINTR 等）或默认 innodb_extend_and_initialize=ON
fil_write_zeros(...)                      ← 按 1MB 一批写零
```

- 失败时 `EINVAL`（ext3 + O_DIRECT）/ `EINTR`（被信号中断）不报错，直接走写零；其它错误报 `ER_IB_MSG_319`。
- `atomic_write`（FusionIO）时跳过写零。

#### ★ 会产生 redo，但故意不 `log_write_up_to`

```cpp
      fil_op_write_space_extend(space->id, node_start, len, &mtr);   // MLOG_FILE_EXTEND
      mtr_commit(&mtr);
      /* NOTE: Though against for the Write-Ahead-Log principal,
      log_write_up_to is not needed here, because no file shrinks and
      duplicate extending is allowed. */
```

- **为什么记 redo**：`posix_fallocate` 存在原子性问题——可能"预留了空间但没更新 FS 元数据"就崩溃。恢复时只看文件大小无法知道旧大小，redo 里的 `offset` 给出了"从哪开始需要初始化"的精确起点。
- **为什么不刷 redo**：扩展是幂等的、文件只增不减，重复扩展无害——**这是有意违反 WAL**。
- **例外**：临时表空间（`FIL_TYPE_TEMPORARY`）与系统表空间不记 redo（前者每次启动重建，后者不 resize）。

#### ★ 末尾一定 `space_flush`

哪怕 `O_DIRECT_NO_FSYNC`。因为**文件大小变化必须同步 FS 元数据**，否则重启后可能读到"短文件"。

#### undo 的自适应扩展量

`fil_space_t::m_undo_extend`（`fsp_try_extend_data_file` + `adjust_undo_extend`）：

- **100 ms 内又需要扩展** → 步长**翻倍**（上限 16 × `UNDO_INITIAL_SIZE_IN_PAGES`）
- **超过 100 ms** → 步长**减半**（下限回到初始值）

目的：突发大事务期间少走扩展路径（每次扩展都要写 redo + fsync），空闲后收敛回小步长避免文件虚胖。

---

### 刷盘与 fsync 并发去重 `space_flush`

`Fil_shard::space_flush`（`fil0fil.cc`）。

#### ★ 合并 fsync

```cpp
    while (file.n_pending_flushes > 0 && !skip_flush) {
      /* We want to avoid calling os_file_flush on the file twice at the same
      time, because we do not know what bugs OS's may contain in file I/O */
      int64_t sig_count = os_event_reset(file.sync_event);
      mutex_release;
      os_event_wait_low(file.sync_event, sig_count);
      mutex_acquire;
      if (file.flush_counter >= old_mod_counter) {
        skip_flush |= true;              // ★ 别人的 fsync 已覆盖我要的，我不刷了
      }
      skip_flush |= is_fast_shutdown;
    }

    if (!skip_flush) {
      ++file.n_pending_flushes;
      mutex_release;
      os_file_flush(file.handle);        // ★ fsync 在无锁状态下做
      file.flush_size = file.size;
      mutex_acquire;
      os_event_set(file.sync_event);     // 唤醒所有等待者
      --file.n_pending_flushes;
    }
```

多个线程同时想 fsync 同一个文件时，**只有一个真做**，其余等 `sync_event`；醒来后若发现 `flush_counter >= old_mod_counter` 就**直接跳过**。这正是 `sync_event` 注释说的 *"event that groups and serializes calls to fsync"*。

#### 三个计数器（不是两个）

| 字段 | 何时更新 | 用途 |
|---|---|---|
| `m_modification_counter`（shard 级） | 每次写 I/O 完成 +1 | 全局单调"写序号" |
| `file.modification_counter` | `= ++m_modification_counter` | **本文件最后一次写**的序号 |
| `file.flush_counter` | fsync 成功后 `= old_mod_counter` | **最后一次 fsync 覆盖到**的序号 |
| `file.flush_size` | fsync 成功后 `= file.size` | 最后一次 fsync 时的**文件大小（页）** |

- 判定"要不要刷"用**快照** `old_mod_counter`（进入时取），而不是 `file.modification_counter`——因为 fsync 期间（无锁）可能有新写进来，那些不该算"我已刷"。
- **为什么需要 `flush_size`**：`O_DIRECT_NO_FSYNC` 模式下每次写后立即 `set_flushed`，`mod/flush_counter` **恒相等**，无法判断。此时唯一需要 fsync 的事件是**文件变大**，所以用 `flush_size != size` 触发。

#### `is_fast_shutdown` 跳过但仍记账

```cpp
static bool is_fast_shutdown {
  return srv_shutdown_state >= SRV_SHUTDOWN_LAST_PHASE && srv_fast_shutdown >= 2;
}
```

`innodb_fast_shutdown=2`（crash-style）且已进入最后阶段 → **不 fsync**，但仍执行 `flush_counter = old_mod_counter` 记账（一致性由崩溃恢复保证）。

#### `flush_file_spaces` 的遍历策略

```cpp
void Fil_shard::flush_file_spaces {
  Space_ids space_ids;
  mutex_acquire;
  for (auto space : m_unflushed_spaces) {
    if ((to_int(space->purpose) & FIL_TYPE_TABLESPACE) && !space->stop_new_ops) {
      space_ids.push_back(space->id);
    }
  }
  mutex_release;

  /* Flush the spaces. It will not hurt to call fil_flush on a non-existing
     space id. */
  for (auto space_id : space_ids) {
    mutex_acquire;
    space_flush(space_id);
    mutex_release;
  }
}
```

> **为什么先快照再逐个处理**：`space_flush` 内部会释放并重新获取 shard mutex（等待/执行 fsync），边遍历边释放会导致迭代器失效。快照 + 逐个的模式规避了这个问题；且 `space_flush(nullptr)` 对已删除的 space 是安全的。

---

### 文件生命周期（打开 / 关闭 / 删除）

| 操作 | 入口 | 说明 |
|------|------|------|
| 打开 | `Fil_shard::open_file` | 需要时（`prepare_file_for_io`）才打开；`is_open` 标记 |
| I/O 前准备 | `prepare_file_for_io`（`fil0fil.cc`） | `++n_pending_ios` 并把文件**从 LRU 摘出**（防止被关） |
| I/O 完成 | `complete_io` | `--n_pending_ios`；若是写则 `write_completed`（bump 计数器 + 挂入 `m_unflushed_spaces`） |
| 关闭 | `Fil_shard::close_file` | 需要 `n_pending_ios == 0` 等条件 |
| LRU 淘汰句柄 | `close_files_in_LRU` | 超过 `innodb_open_files` 时关 LRU 尾部句柄 |
| 删除 | `Fil_shard::space_delete` / `fil_delete_tablespace` | **`unlink` 同步执行，没有异步/AIO 后台清理** |
| 截断 | `Fil_shard::space_truncate` | `is_being_truncated` + pending 检查 |

**`prepare_file_for_io` 的屏障作用**（`fil0fil.cc`）：

```cpp
bool Fil_shard::prepare_file_for_io(fil_node_t *file) {
  ut_ad(mutex_owned);
  fil_space_t *space = file->space;
  if (space->is_deleted) return false;             // 已被标记删除 → 失败
  if (!file->is_open) {
    ut_a(file->n_pending_ios == 0);
    if (!open_file(file)) return false;
  }
  if (file->n_pending_ios == 0) remove_from_LRU(file);
  ++file->n_pending_ios;                             // ★ 阻止 close
  ut_ad(!ut_list_exists(m_LRU, file));
  return true;
}
```

> **`space->is_deleted` 的检查**是 DROP 与 I/O 之间的第一道屏障：`stop_new_ops` 置位后，新的 `prepare_file_for_io` 直接失败。

---

### 文件生命周期（打开 / 关闭 / 删除）——补充源码

★ **真名纠错**：不存在 `fil_node_open_file` / `fil_node_close_file` / `Fil_shard::create_space` / `Fil_system::open()` / `fil_open()`。真实入口是 `Fil_shard::open_file/close_file/space_create/space_delete/space_rename`，全局侧是 `fil_init()` / `Fil_system::open_all_system_tablespaces()` / `Fil_system::close_all_files()`。

#### 打开：两道上限 + ticketing

`storage/innobase/fil/fil0fil.cc:2704-2742`（注释把"两道上限"讲得很清楚）：

```cpp
bool Fil_shard::open_file(fil_node_t *file) {
  bool success;
  fil_space_t *space = file->space;

  ut_ad(mutex_owned());

  /* This method is not straightforward. The description is included in comments
  to different parts of this function. They are best read one after another
  in order. */

  ut_a(!file->is_open);
  ut_a(file->n_pending_ios == 0);
  ...
  /* This method first assures we can open a file. This comes down to assuring a
  correct state under locks is present and that opening of this file will not
  exceed any limits. Currently we have two limits for open files:
  - maximum number of opened files - fil_system->m_open_files_limit,
  - maximum number of opened files that can't be closed on request, i.e. are not
  part of open files LRU list.

  We can ignore the latter iff the file will be part of the LRU.
  For each limit we need to comply with, we need to bump the current number of
  files within the limit. If the bump succeeds (results in a current number not
  larger than the limit value), we have a right to open a file.

  When all rights are acquired the `Fil_shard::open_file` opens the file and
  returns true. The file opened will naturally count against the limits. After
  this happens, the current values of files for the limits are decreased only in
  `Fil_shard::close_file`. */
```

/* 【注】★ 两道上限：① 总打开文件数（`m_open_files_limit`）；
   ② **不在 LRU 里**、即"想关也关不掉"的文件数（redo / 临时表空间）。
   只有两道限额都 bump 成功才真的打开——这就是注释里说的 **ticketing**。 */

七步条件（`fil0fil.cc:2812-2824`，节选）：

```cpp
  The following is the list of conditions we must fulfill to allow file to be
  opened:
  1. At any point, if the file becomes open, we just return success. Must be
  done under the mutex.

  2. At any point, if the space becomes deleted, we just return failure. Must be
  done under the mutex.

  3. If the file is locked with `space->prevent_file_open`, then release any
  rights against the limits acquired so far, and wait till the "lock" is
  released. ...
```

真正 open（`fil0fil.cc:2951-3008`，节选）：

```cpp
  read_only_mode = !fsp_is_system_temporary(space->id) && srv_read_only_mode;
  ...
  /* Open the file for reading and writing, in Windows normally in the
  unbuffered async I/O mode, though global variables may make os_file_create()
  to fall back to the normal file I/O mode. */

  if (file->is_raw_disk) {
    file->handle =
        os_file_create(innodb_data_file_key, file->name, OS_FILE_OPEN_RAW,
                       OS_FILE_AIO, OS_DATA_FILE, read_only_mode, &success);
  } else {
    file->handle =
        os_file_create(innodb_data_file_key, file->name, OS_FILE_OPEN,
                       OS_FILE_AIO, OS_DATA_FILE, read_only_mode, &success);
  }

  if (success) {
    add_to_lru_if_needed(file);
    /* The file is ready for IO. */
    file->is_open = true;
  } else {
    /* Release the rights acquired as we failed to open it in the end. */
    release_rights();
  }
```

#### 关闭：必须先 `can_be_closed()`

```cpp
void Fil_shard::close_file(fil_node_t *file) {
  ut_ad(mutex_owned());

  ut_a(file->can_be_closed());

  bool ret = os_file_close(file->handle);

  ut_a(ret);

  file->handle.m_file = (os_file_t)-1;

  file->is_open = false;

  auto old_files_open_count = fil_n_files_open.fetch_sub(1);
  ut_a(old_files_open_count > 0);

  if (!Fil_system::space_belongs_in_LRU(file->space)) {
    ut_ad(fil_system->m_n_files_not_belonging_in_lru.load() > 0);

    fil_system->m_n_files_not_belonging_in_lru.fetch_sub(1);
  }

  remove_from_LRU(file);
}
```

```cpp
bool fil_node_t::can_be_closed() const {
  ut_ad(is_open);
  /* We need to wait for the pending extension and I/Os to finish. */
  if (n_pending_ios != 0) {
    return false;
  }
  if (n_pending_flushes != 0) {
    return false;
  }
  if (is_being_extended) {
    return false;
  }
#ifndef UNIV_HOTBACKUP
  /* The file must be flushed, unless we are in very fast shutdown process. */
  if (is_fast_shutdown()) {
    return true;
  }
#endif
  return is_flushed();
}
```

/* 【注】★ 四道门槛：无 pending I/O、无 pending flush、不在扩展中、**且已 flush**
   （`modification_counter == flush_counter`）。唯一例外是 fast shutdown。 */

按 space_id 关时显式 sleep 等（`fil0fil.cc:2069-2100`）：

```cpp
  for (auto &file : space->files) {
    while (file.is_open && !file.can_be_closed()) {
      mutex_release();

      std::this_thread::sleep_for(std::chrono::milliseconds(10));

      mutex_acquire();
    }

    if (file.is_open) {
      close_file(&file);
    }
  }
```

#### 删除：先关门、再等、再写 redo、最后删文件

```cpp
dberr_t fil_delete_tablespace(space_id_t space_id, buf_remove_t buf_remove) {
  auto shard = fil_system->shard_by_id(space_id);

  return shard->space_delete(space_id, buf_remove);
}
```

```cpp
  /* IMPORTANT: Because we have set space::stop_new_ops there
  can't be any new ibuf merges, reads or flushes. We are here
  because file::n_pending was zero above. However, it is still
  possible to have pending read and write requests:

  A read request can happen because the reader thread has
  gone through the ::stop_new_ops check in buf_page_init_for_read()
  before the flag was set and has not yet incremented ::n_pending
  when we checked it above.

  A write request can be issued any time because we don't check
  the ::stop_new_ops flag when queueing a block for write.
  ...
  For buf_remove == BUF_REMOVE_NONE we mark the fil_space_t instance
  as deleted by bumping up the file_space_t::m_version. All pages
  that are less than this version number will be discarded. ...
  To deal with potential read requests, we will check the
  ::stop_new_ops flag in fil_io(). */
```

/* 【注】★ 这段注释承认 `stop_new_ops` **不是万能的**：读请求可能已经越过检查点、
   写请求根本不检查这个标志。所以真正的兜底是 **bump `m_version`**——
   版本号小于它的页被作废，与前面 `fil_space_t::m_version` 的注释对上了。 */

删文件前**必须先写 redo**（`fil0fil.cc:4558-4598`）：

```cpp
    /* Before deleting the file, write a log record about it, so that
    InnoDB crash recovery will expect the file to be gone. */
    mtr_t mtr;

    mtr.start();

    fil_op_write_log(MLOG_FILE_DELETE, space_id, path, nullptr, 0, &mtr);

    mtr.commit();

    /* Even if we got killed shortly after deleting the
    tablespace file, the record must have already been
    written to the redo log. */
    log_write_up_to(*log_sys, mtr.commit_lsn(), true);

    DBUG_EXECUTE_IF("space_delete_crash", DBUG_SUICIDE(););
#endif /* UNIV_HOTBACKUP */

    char *cfg_name = Fil_path::make_cfg(path);

    if (cfg_name != nullptr) {
      os_file_delete_if_exists(innodb_data_file_key, cfg_name, nullptr);

      ut::free(cfg_name);
    }

    char *cfp_name = Fil_path::make_cfp(path);

    if (cfp_name != nullptr) {
      os_file_delete_if_exists(innodb_data_file_key, cfp_name, nullptr);

      ut::free(cfp_name);
    }
```

/* 【注】★ 顺序不能反：**先 `MLOG_FILE_DELETE` 落盘并 `log_write_up_to(..., true)` 同步**，
   再删物理文件。否则删完就崩，恢复时会认为"文件还在"而报错。这就是 DDL 的 redo 保护。 */

#### 重命名：先关文件再 rename

```cpp
    /* We temporarily close the .ibd file because we do
    not trust that operating systems can rename an open
    file. For the closing we have to wait until there
    are no pending I/O's or flushes on the file. */

    space->prevent_file_open = true;

    file = &space->files.front();

    if (file->n_pending_ios > 0 || file->n_pending_flushes > 0 ||
        file->is_being_extended) {
      /* There are pending I/O's or flushes or the
      file is currently being extended, sleep for
      a while and retry */

      retry = true;

      space->prevent_file_open = false;

    } else if (!file->is_flushed()) {
      /* Flush the space */

      retry = flush = true;

      space->prevent_file_open = false;

    } else if (file->is_open) {
      close_file(file);
    }
    ...
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
```

/* 【注】★ "We do not trust that operating systems can rename an open file"——
   所以 rename 必须**先关文件**。这就是 `prevent_file_open` 这个标志的用途
   （防止别的线程在 rename 期间又把它打开）。重试间隔 100 ms。 */

#### 创建：名字与路径分离

```cpp
fil_space_t *Fil_shard::space_create(const char *name, space_id_t space_id,
                                     uint32_t flags, fil_type_t purpose) {
  ut_ad(mutex_owned());

  /* Look for a matching tablespace. */
  fil_space_t *space = get_space_by_name(name);

  if (space == nullptr) {
    space = get_space_by_id(space_id);
  }

  if (space != nullptr) {
    ...
    ib::info(ER_IB_MSG_281)
        << "Trying to add tablespace '" << name << "'"
        << " with id " << space_id << " to the tablespace"
        << " memory cache, but tablespace"
        << " '" << space->name << "'"
        << " already exists in the cache with space ID " << space->id
        << ". It maps to the following file(s): " << oss.str();

    return nullptr;
  }

  space = static_cast<fil_space_t *>(
      ut::zalloc_withkey(UT_NEW_THIS_FILE_PSI_KEY, sizeof(*space)));
  space->initialize();

  space->id = space_id;
  space->name = mem_strdup(name);
  ...
  space->magic_n = FIL_SPACE_MAGIC_N;
  ...
  space_add(space);

  return space;
```

/* 【注】`space->name = mem_strdup(name)` —— 存的是**逻辑名**；
   真实路径要等 `fil_node_create()` 填进 `fil_space_t::files`。两者分离的设计在这里落地。
   另：magic number 校验 `FIL_SPACE_MAGIC_N = 89472` / `FIL_NODE_MAGIC_N = 89389`。 */

全局关闭（`fil0fil.cc:3879-3916`）：

```cpp
/** Closes all open files. There must not be any pending i/o's or not flushed
modifications in the files. */
void fil_close_all_files() { fil_system->close_all_files(); }
```

## 相关的系统变量

| 变量 | 默认 | 作用域 | 说明 |
|------|------|--------|------|
| `innodb_open_files` | -1（自适应） | Global，READONLY | 同时打开的文件句柄上限；超出时 `close_files_in_LRU` |
| `innodb_data_file_path` | `ibdata1:12M:autoextend` | Global，READONLY | 系统表空间文件与自动扩展配置 |
| `innodb_undo_tablespaces` | 2 | Global，READONLY（已废弃） | undo 表空间数量 |
| `innodb_temp_data_file_path` | `ibtmp1:12M:autoextend` | Global，READONLY | 临时表空间 |
| `innodb_extend_and_initialize` | `ON` | Global，动态 | 扩展时是否写零初始化（`tbl_status` 相关） |
| `innodb_max_undo_log_size` | 1 GiB | Global，动态 | undo truncate 的阈值（与 `m_undo_initial` 配合） |
| `innodb_flush_method` | `fsync` | Global，READONLY | 影响 `space_flush` 的 `disable_flush` 判定（`O_DIRECT_NO_FSYNC`） |
| `innodb_fast_shutdown` | `1` | Global，动态 | `=2` 时 `space_flush` 跳过 fsync |

---

★ 全部注册在 `storage/innobase/handler/ha_innodb.cc`（**不在** `sql/sys_vars.cc`）。

```cpp
static MYSQL_SYSVAR_LONG(
    open_files, innobase_open_files, PLUGIN_VAR_RQCMDARG | PLUGIN_VAR_READONLY,
    "How many files at the maximum InnoDB keeps open at the same time.",
    nullptr, nullptr, 0L, 0L, INT32_MAX, 0);
```

/* 【注】★ `innodb_open_files` 的 `DEFAULT(0L)` 是**占位**，真值在启动时算
   （`ha_innodb.cc:4932-4945`）：`< 10` 就取 **300**；若开了 `file_per_table` 且
   `table_cache_size > 300` 则取 `table_cache_size`。所以"默认 300"不是写死的。 */

```cpp
  if (innobase_open_files < 10) {
    innobase_open_files = 300;
    if (srv_file_per_table && table_cache_size > 300) {
      innobase_open_files = table_cache_size;
    }
  }

  if (innobase_open_files > (long)open_files_limit) {
    ib::warn(ER_IB_MSG_539) << "innodb_open_files should not be greater"
                               " than the open_files_limit.\n";
    if (innobase_open_files > (long)table_cache_size) {
      innobase_open_files = table_cache_size;
    }
  }
```

```cpp
static MYSQL_SYSVAR_BOOL(
    file_per_table, srv_file_per_table, PLUGIN_VAR_NOCMDARG,
    "Stores each InnoDB table to an .ibd file in the database dir.", nullptr,
    nullptr, true);
```

```cpp
static MYSQL_SYSVAR_STR(data_file_path, innobase_data_file_path,
                        PLUGIN_VAR_RQCMDARG | PLUGIN_VAR_READONLY |
                            PLUGIN_VAR_NOPERSIST,
                        "Path to individual files and their sizes.", nullptr,
                        nullptr, (char *)"ibdata1:12M:autoextend");

static MYSQL_SYSVAR_STR(temp_data_file_path, innobase_temp_data_file_path,
                        PLUGIN_VAR_RQCMDARG | PLUGIN_VAR_READONLY |
                            PLUGIN_VAR_NOPERSIST,
                        "Path to files and their sizes making temp-tablespace.",
                        nullptr, nullptr, (char *)"ibtmp1:12M:autoextend");
```

/* 【注】`innodb_data_file_path` / `innodb_temp_data_file_path` 都带 `PLUGIN_VAR_NOPERSIST`
   ——意味着 **`SET PERSIST` 不能持久化这两个变量**（只能在配置文件里改）。 */

```cpp
static MYSQL_SYSVAR_BOOL(use_native_aio, srv_use_native_aio,
                         PLUGIN_VAR_NOCMDARG | PLUGIN_VAR_READONLY,
                         "Use native AIO if supported on this platform.",
                         nullptr, nullptr, true);
```

/* 【注】`innodb_use_native_aio` 默认 **true** 且**只读**——所以"运行时切回 simulated AIO"是不可能的；
   真正决定用的是启动时的 `AIO::start()` 探测（见「AIO 三选一」节）。
   ★ 另注：**不存在** `innodb_aio_mode` 这个变量。 */

`innodb_max_dirty_pages_pct` 虽然也在 `ha_innodb.cc`，但挂的是 **buffer pool / flush** 子系统（`srv_max_buf_pool_modified_pct`），**不属于 fil**；fil.md 里只在"相关变量"列出并注明归属：

```cpp
static MYSQL_SYSVAR_DOUBLE(max_dirty_pages_pct, srv_max_buf_pool_modified_pct,
                           PLUGIN_VAR_RQCMDARG,
                           "Percentage of dirty pages allowed in bufferpool.",
                           nullptr, innodb_max_dirty_pages_pct_update, 90.0, 0,
                           99.999, 0);
```

## Misc

### 社区边界澄清

| 常被问到 | 8.0.39 实际情况 |
|---------|----------------|
| **DROP / TRUNCATE 的异步文件清理** | **没有**。`unlink` 同步执行，没有 AIO 后台清理 |
| **`space_extend` 的事件驱动等待** | **没有**，是轮询 + 睡眠（源码注释自嘲） |
| **`fil_node_t` 上的读写锁** | **没有**，靠 `n_pending_ios` / `n_pending_flushes` / `is_being_extended` 三个计数器协调 |
| **`OS_DBLWR_FILE` 与 `OS_REDO_LOG_ARCHIVE_FILE` 不同值** | **同值**（都是 105），历史遗留 |

### 常见误解

| 误解 | 正确 |
|------|------|
| "缺页读走异步 AIO" | **不**：`sync=true` → `AIO_mode::SYNC` → 调用线程 `pread`。异步只在预读/ibuf/recovery |
| "所有 I/O 都可能 `io_submit`" | 只有 `AIO_mode::NORMAL` / `IBUF`；`SYNC` 直接系统调用 |
| "扩展文件会等 redo 落盘" | **不**：记了 `MLOG_FILE_EXTEND` 但故意不 `log_write_up_to`（违反 WAL，因扩展幂等） |
| "多个 fsync 会重复调用" | 不会：`sync_event` + `n_pending_flushes` 会把并发 fsync **合并成一次** |
| "undo 表空间和普通表空间抢同一把锁" | 不会：undo 走 `UNDO_SHARDS_START`(64) 之后的专用 shard |

---

## 参考

> 本文结论基于 MySQL 8.0.39 源码逐行核实；涉及的函数与类型可直接在本仓库检索。

**相关文档**

- fil 之下的 `os_file` 原语、AIO 子系统与 I/O 全景：[`io.md`](io.md)
- Buffer Pool 的刷脏与读页（fil 的上游）：[`buffer_pool.md`](buffer_pool.md)
- 云盘/块存储（fil 之下的设备语义）：[`../cloud/cloud_storage.md`](../cloud/cloud_storage.md)
- C++ ABI 相关的常量定义约定（`static const ulint` 而非 enum）：[`../server/plugin/abi.md`](../server/plugin/abi.md)
