# MEMORY（HEAP）存储引擎内部实现深度解析

> **四篇分工**（先看这个）：
>
> | 篇 | 讲什么 | 源码 |
> |---|---|---|
> | [`07_temptable.md`](07_temptable.md) | **跨层载体**：server 为什么用"表"做物化、建表/键设计、RAM→mmap→InnoDB 降级链、error=135、`create_ondisk_from_heap` | `sql/sql_tmp_table.cc` / `sql/iterators/` |
> | [`07_temptable_engine.md`](07_temptable_engine.md) | **TempTable 引擎自身** 9771 行：Storage/Block/Chunk、Cell/Row、三种 Index、分片 KV、lock-free 池、mmap 中间层专章 | `storage/temptable/` |
> | **本篇** | **MEMORY(HEAP) 引擎自身** 5226 行：HP_BLOCK 分层块树、定长行与删除链、**线性哈希完整实现**、mysys TREE、`ha_heap` 契约、历史问题 | `storage/heap/` + `include/heap.h` |
> | [`07_engine_comparison.md`](07_engine_comparison.md) | **两引擎横向对照**：选哪个、五变量矩阵、迁移静默变化、性能回归版本决策 | 官方材料 + MTR |
>
> MEMORY 是 MySQL 最老的引擎之一，也是理解 TempTable "为什么要另起炉灶"的参照系。两个引擎的问题域完全不同：MEMORY 的麻烦来自**定长行 + 表级锁 + 进程内不持久**，TempTable 的麻烦来自**全局配额 + 变长行 + 多索引一致性**。
>
> 基于本仓库 MySQL **8.0.39** 源码实测。设计动机与历史问题以 Oracle 官方手册 18.3 / 10.4.4、WL#8117、WL#11452、WL#11613、WL#14124、WL#14647、8.0.26/8.0.28 Release Notes 为一手依据。

## 目录

- [一、奠基设计：MEMORY 的五个结构性取舍](#一奠基设计memory-的五个结构性取舍)
- [二、存储结构：HP_SHARE / HP_BLOCK / HP_PTRS](#二存储结构hp_share--hp_block--hp_ptrs)
- [三、定长行、删除标记与空闲槽链](#三定长行删除标记与空闲槽链)
- [四、HASH 索引：线性哈希与冲突链（含 4.6~4.11 完整实现与复杂度）](#四hash-索引线性哈希与冲突链)
- [五、BTREE 索引与扫描](#五btree-索引与扫描)
- [六、ha_heap 契约与 server 交互](#六ha_heap-契约与-server-交互)
- [六·补 ★ 本机制里的工程实现技法](#六补-本机制里的工程实现技法)
- [七、完整调用栈与对象生命周期](#七完整调用栈与对象生命周期)
- [八、历史问题与已知限制](#八历史问题与已知限制)
- [九、可观测性](#九可观测性)
- [参考](#参考)

---

## 一、奠基设计：MEMORY 的五个结构性取舍

### 1.1 它要优化的是什么

MEMORY（源码目录 `storage/heap`，旧称 HEAP）的核心假设是：**整张表常驻内存、不需要持久化、访问是点查为主**。由此推出五个取舍，它们互为因果，后来的所有"问题"几乎都能追溯到这里：

| 取舍 | 直接收益 | 直接代价 |
|---|---|---|
| **定长行** | 行地址 = `base + pos * recbuffer`，O(1) 定位，无需偏移表 | `VARCHAR(200)` 存 `'abcd'` 仍占 200 字节 |
| **不支持 BLOB/TEXT** | 行内无需指针/外置区，一次 memcpy 写完 | 含 BLOB 的内部临时表只能落盘（8.0.13 前） |
| **表级锁 `THR_LOCK`** | 无需行锁/事务/latch 体系 | 多会话写并发受限于单线程执行与表锁开销 |
| **不落盘、只有 DD 表定义** | 无 IO、无 redo、无 crash recovery | 重启后表还在但**是空的**；复制场景主备表可能不一致 |
| **删除不归还内存，只挂空闲链** | 避免 malloc/free 抖动，插入可 O(1) 复用 | `DELETE` 单行后 `data_length` 不下降，只有整表清理才归还 |

⇒ **这些不是 bug，是设计前提。** 8.0 的路线不是修 MEMORY，而是 WL#8117 另起 TempTable 逐条替换（变长行 → BLOB → 全局配额）。官方手册 18.3 至今仍写："MEMORY performance is constrained by contention resulting from **single-thread execution and table lock overhead** when processing updates"，并建议高并发/重要场景改用 NDB Cluster。

### 1.2 与 TempTable 的结构对照（先建立直觉）

| 维度 | MEMORY(HEAP) | TempTable |
|---|---|---|
| 行表示 | 定长 `reclength` 字节 + 1B 删除标记，直接 memcpy | 全定长表 memcpy；含变长列则 `Cell[] + 数据区`（8 + 16N + ΣL） |
| 地址定位 | `HP_BLOCK` 分层 `HP_PTRS` 树（128 路，最多 5 层） | `Storage` 64 KiB 页侵入式双向链表 |
| 分配器 | 直接 `my_malloc`，一次分配含中间节点 + 叶子数据区 | 自研 `Allocator`：Block bump + Chunk 8B offset + 两级配额 |
| 删除 | 槽挂 `del_link`，前 `sizeof(uchar*)` 字节复用为链指针 | `Storage::erase` 置 `ELEMENT_DELETED` 位，只回收最右端 |
| 索引 | **线性哈希**（自研 `hp_mask` + `HASH_INFO` 冲突链）/ `mysys` TREE（红黑树） | `std::unordered_(multi)set` / `std::multiset` |
| 键比较 | `HA_KEYSEG` + `ha_key_cmp()` + `CHARSET_INFO::hash_sort` | `Cell_calculator` + `Indexed_cells` |
| 表对象存放 | 全局 `heap_share_list` 链表，按表名线性查 | 16384 分片 `Sharded_key_value_store` |
| 并发 | 表级 `THR_LOCK` | 分片 `shared_timed_mutex` + lock-free 池 |
| 上限 | `max_heap_table_size`（每表，显式表）/ `min(tmp_table_size, max_heap_table_size)`（内部临时表） | `tmp_table_size`（8.0.28 起每表）+ 全局 `temptable_max_ram`/`max_mmap` |
| `position()` | `HP_HEAP_POSITION{ ptr, record_no }`（16 B：裸地址 + 扫描序号） | `Storage::Element*` 裸地址（8 B） |

**两家的 `position()` 都是进程内虚拟地址**，降级到 InnoDB 时不能直接"恢复位置"（InnoDB 是 6 字节自增 PK），这正是 [`07_temptable.md`](07_temptable.md) 里 `reposition_innodb_cursor()` 存在的原因。

### 1.2 ★ 设计思想与权衡：放弃了什么、代价在哪、什么时候失效

> 模板 ⑤ 要求：至少一组"本来可以那样做，但没有"的对比，代价落到具体后果与退化阈值。MEMORY 的五个取舍其实都是同一个前提（**整表常驻内存、点查为主、不需要持久**）的推论，但每一个都有明确的失效点。

| # | 本来可以那样做 | 实际选择 | 为什么放弃 | 代价 / 失效场景与退化阈值 |
|---|---|---|---|---|
| 1 | 行内记偏移表支持变长列 | 定长行，行地址 = `base + pos * recbuffer` | 偏移表会破坏 O(1) 定位，且 MEMORY 立项时 VARCHAR 用得少 | `VARCHAR(200)` 存 `'abcd'` 仍占 200 字节；**行越宽、实际值越短，浪费越严重**——这正是 WL#8117 另起 TempTable 的直接动机。含 BLOB/TEXT 则整条路不可用（SQL 层直接改选磁盘引擎） |
| 2 | 删除时 `my_free` 归还槽 | 挂 `del_link`，前 8 字节复用为链指针 | 单个槽没有独立分配记录（一次 `my_malloc` 同时含中间节点 + 叶子数据区），**无法单独 free** | `data_length` 不下降；扫描上界变成 `records + deleted`，**删得越多全表扫描越慢**；高删改负载下同时出现"内存不降 + 扫描变慢" |
| 3 | 哈希桶满了整体 rehash | Litwin 线性哈希，每次插入只分裂一个桶 | 纯内存表也不希望扩容出现 O(N) 停顿 | 平均 O(1) 建立在 `blength ∈ [N+1, 2N]` 带来的期望链长 ≤ 2 上；**键重复度高或恶意碰撞时插入/删除/查找一起退化到 O(N)**，手册明写此时"影响键值的 UPDATE 与所有 DELETE 显著变慢" |
| 4 | 行级锁 / MVCC | 表级 `THR_LOCK` | 避免行锁与事务体系 | 手册："MEMORY performance is constrained by contention resulting from **single-thread execution and table lock overhead** when processing updates"；**写混合负载、多会话并发是硬失效场景**，官方建议换 NDB |
| 5 | 索引项存键副本 | `HASH_INFO` 只存 `next_key` / `ptr_to_rec` / 缓存的 `hash`；BTREE 键尾附 `recpos` | 纯内存无需跨页定位 | 索引与数据区**共生命周期且节点地址不能变**，因此删除中间节点后必须"末尾回填 + `hp_movelink` 修前驱"这套复杂收尾；任何搬移都会让链上裸指针悬空 |
| 6 | 表落盘或写 WAL | 只把表定义放数据字典，数据在内存 | 追求零 IO、无 redo / recovery | 重启后表还在但**是空的**；为复制正确，source 重启后首次使用该表要往 binlog 写 `DELETE`（8.0.22 起 `TRUNCATE TABLE`），即使 ROW 格式/只读也写——**复制语义成了引擎设计的一部分** |
| 7 | 唯一键插入前查重 | HASH 索引**插入后**沿链检测 | 分裂与新键插入是同一次原地重排，先查重需要额外一遍遍历 | 冲突时记录**已插入**，返回 `HA_ERR_FOUND_DUPP_KEY` 要求调用方 `hp_delete_key` 回滚；`heap_write` 的 `err:` 分支因此对 HASH 与 BTREE 走不同路径（BTREE 因 `TREE_NO_DUPS` 未插入，可 `keydef--` 跳过） |

**三条简化假设与退化阈值**：

1. **"表规模受 `max_heap_table_size` 约束"**：`max_records = max_table_size / mem_per_row` 是行数软限（比较用 `>`，且**只在申请新块时检查**；复用 `del_link` 的槽不检查），`data_length + index_length >= max_table_size` 才是字节硬限。⇒ 显式 MEMORY 表满了直接报 135/1114，**不会自动转磁盘**（只有内部临时表会被上层降级）。
2. **"行长度至少够放一个指针"**：`reclength = max(用户行长, sizeof(uchar*))`——极窄的表（如单个 TINYINT）仍至少占 8 字节，因为删除时要借这 8 字节存链指针。
3. **"键分布均匀"**：`HP_KEYDEF::hash_buckets` 只用于优化器 `rec_per_key` 估算；一旦冲突链变长，优化器估算也会失真，可能连带选错 join 顺序。

### 1.3 源码规模与符号校准

| 文件 | 行数 | 主题 |
|---|---|---|
| `hp_hash.cc` | 815 | 哈希函数族、`hp_search`、key 比较与打包 |
| `ha_heap.cc` | 700 | handler 契约层 |
| `hp_write.cc` | 378 | `heap_write` / `hp_write_key` / `next_free_record_pos` |
| `hp_create.cc` | 321 | `heap_create` / `init_block` / 表删除 |
| `hp_delete.cc` | 207 | `heap_delete` / `hp_delete_key` |
| `_check.cc` | 189 | debug 一致性校验 |
| `hp_clear.cc` | 181 | `hp_clear` / `hp_clear_keys` / 禁用启用索引 |
| `hp_block.cc` | 155 | `hp_find_block` / `hp_get_new_block` / `hp_free_level` |
| `hp_open.cc` / `hp_close.cc` / `hp_info.cc` / `hp_rename.cc` / `hp_panic.cc` / `hp_extra.cc` | 各 50~151 | 生命周期 |
| 扫描族 `hp_scan.cc` / `hp_rfirst.cc` / `hp_rnext.cc` / `hp_rprev.cc` / `hp_rlast.cc` / `hp_rsame.cc` / `hp_rrnd.cc` / `hp_rkey.cc` / `hp_update.cc` | 各 58~112 | 逐行/索引扫描 |
| `include/heap.h` | 约 220 | **六大结构体定义在此** |
| `storage/heap/heapdef.h` | 125 | 只是 `#include "heap.h"` + `HASH_INFO` + 定位宏 |
| **合计** | **5226** | |

**8.0.39 的符号名与旧资料差异很大**，按旧名检索会一无所获（这是实测全仓确认的）：

| 旧名 / 二手资料常见写法 | 8.0.39 真实符号 |
|---|---|
| 结构体在 `heapdef.h` | 在 `include/heap.h`；`heapdef.h` 只含 include + `HASH_INFO` + 宏 |
| `hp_create()` | `heap_create()`（`hp_clear.cc` 注释里还留着旧名） |
| `_hp_find_block()` / `_hp_get_new_block()` / `_hp_free_level()` | `hp_find_block()` / `hp_get_new_block()` / `hp_free_level()`（**无下划线前缀**） |
| `hp_reset()` / `hp_open_info` / `HP_SHARE::block_size` / `::min_pack_length` | `heap_reset()` / `HP_CREATE_INFO` / `HP_BLOCK::recbuffer` / 无对应字段 |
| `_hp_hashnr()` / `_hp_resize_hash()` / `hp_rb_compare()` / `hp_rb_search()` / `_hp_make_key()` / `hp_clear_hash()` | `hp_hashnr()` / 无独立 resize 函数（内联在 write/delete）/ `keys_compare()`→`ha_key_cmp()` / `tree_search_key()` / `hp_make_key()` / `hp_clear_keys()` |
| `HP_INFO::recpos` / `::last_find_result` | 前者只是函数参数名；后者是 `last_find_flag` / `last_pos` / `lastkey_len` / `update` |
| `HP_KEYDEF::get_key` / `key_length` | `uint (*get_key_length)()` 函数指针 + `uint length` |

---

## 二、存储结构：HP_SHARE / HP_BLOCK / HP_PTRS

> 这一层回答：**一张 MEMORY 表在内存里长什么样、给定第 pos 行怎么算出地址**。核心手法是「分层指针树 + 定长槽数组」，属于 radix/trie 式可增长数组（不是 B+ 树，也不是链表）。

### 2.1 六大结构体

```cpp
/* include/heap.h */
#define HP_MAX_LEVELS 4 /* 128^5 records is enough */
#define HP_PTRS_IN_NOD 128

struct HP_PTRS {
  uchar *blocks[HP_PTRS_IN_NOD]; /* pointers to HP_PTRS or records */
};

struct st_level_info {
  uint free_ptrs_in_block{0};      // 本层 last_blocks 中剩余空指针槽（level 0 恒 0）
  ulong records_under_level{0};    // 本层每个元素可"容纳"的记录数
  HP_PTRS *last_blocks{nullptr};   // 本层最后分配的 HP_PTRS（level 0 即数据区首址）
};

/*
  HP_BLOCK is used as a 'growable array' of fixed-size records. Size of record
  is recbuffer bytes. ...
  A block at level 0 is an array records_in_block records.
  A block at higher level is an HP_PTRS structure with pointers to blocks at
  lower levels. At the highest level there is one top block ... HP_BLOCK::root.
*/
struct HP_BLOCK {
  HP_PTRS *root{nullptr};                        // 顶层索引块
  struct st_level_info level_info[HP_MAX_LEVELS + 1];
  uint levels{0};                                // 已使用层数
  uint records_in_block{0};                      // 一个叶子块中的槽数
  uint recbuffer{0};                             // 单槽字节数（对齐后）
  ulong last_allocated{0};                       // 已分配空间的记录数（HASH 索引块用）
};

struct HP_KEYDEF {
  uint flag{0};       /* HA_NOSAME | HA_NULL_PART_KEY */
  uint keysegs{0};    /* Number of key-segment */
  uint length{0};     /* Length of key (automatic) */
  uint8 algorithm{0}; /* HASH / BTREE */
  HA_KEYSEG *seg{nullptr};
  HP_BLOCK block;              /* HASH 索引的 HASH_INFO 数组 */
  ha_rows hash_buckets{0};     /* 已用 hash 桶数，供 records_in_range 估算 */
  TREE rb_tree;                /* BTREE 索引 */
  int (*write_key)(...) {nullptr};       // 函数指针，建表时按算法绑定
  int (*delete_key)(...) {nullptr};
  uint (*get_key_length)(...) {nullptr};
};

struct HP_SHARE {
  HP_BLOCK block;                       // 数据区（内嵌，非指针）
  HP_KEYDEF *keydef;                    // 紧跟 share 尾部一次性分配
  ulong min_records, max_records;       /* Params to open */
  ulonglong data_length, index_length, max_table_size;
  uint key_stat_version;                /* version to indicate insert/delete */
  uint records;                         /* 有效行数 */
  uint blength;                         /* hash 桶数，恒为 2^n */
  uint deleted;                         /* 已删槽数（del_link 链长） */
  uint reclength;                       /* 用户行长度，不含尾部 1B 删除标记 */
  uint changed;
  uint keys, max_key_length;
  uint currently_disabled_keys;
  uint open_count;
  uchar *del_link;                      /* 空闲槽链头 */
  char *name;
  time_t create_time;
  THR_LOCK lock;                        // 表级锁
  bool delete_on_close;
  LIST open_list;                       // 挂全局 heap_share_list
  uint auto_key;
  uint auto_key_type;
  ulonglong auto_increment;
};
```

建表参数 `HP_CREATE_INFO` 里有三个容易被忽略的生命周期开关（源码注释直接说明了 `pin_share` 的用途）：

```cpp
/* include/heap.h */
struct HP_CREATE_INFO {
  ...
  ulonglong auto_increment;
  bool with_auto_increment;   // 该表是否有自增列（决定 heap_update_auto_increment 是否被调）
  bool single_instance;       // 只有本 handler 独占这张表（delete_on_close 且 share->ref_count()==1）
  bool delete_on_close;
  /*
    TRUE if heap_create should 'pin' the created share by setting
    open_count to 1. Is only looked at if not internal_table.
  */
  bool pin_share;
};
```

三者的语义各不相同，且都由 `ha_heap::open()` 在**开表时**计算：

- `single_instance = delete_on_close && table_share->ref_count() == 1`——内部临时表且无人共享时，可走"开表即独占"的快路径
- `pin_share = true` 让 `heap_create()` 把 `open_count` 直接设为 1，**防止 share 刚建好就被 `heap_release_share()` 释放**；注释明确"只在非 internal_table 时看这个字段"
- `with_auto_increment` 是 `HP_KEYDEF::auto_key` 的伴随标志——`heap_write()` 末尾那句 `if (share->auto_key) heap_update_auto_increment(info, record)` 靠的就是它

⇒ 这三个 bool 共同决定"这张表的 `HP_SHARE` 在 handler 关闭后是立刻 `hp_free` 还是等别人"——与 3.4 / 4.10 的 `open_count` / `delete_on_close` 是同一套引用计数机制的不同入口。

`HP_INFO`（每个 handler 实例一份，不共享）：

```cpp
struct HP_INFO {
  HP_SHARE *s;
  uchar *current_ptr;            // 当前记录的裸内存地址（不是偏移量）
  HASH_INFO *current_hash_ptr;   // 当前 hash 链节点，供 read_next 续扫
  ulong current_record, next_block;  // 全表扫描序号 / 当前块边界
  int lastinx, errkey;
  int mode;
  uint opt_flag, update;         // READ_CHECK_USED / HA_STATE_AKTIV 等
  uchar *lastkey; uchar *recbuf; // rkey 用的 key 缓冲、rb-tree key 缓冲
  enum ha_rkey_function last_find_flag;
  TREE_ELEMENT *parents[MAX_TREE_HEIGHT + 1];
  TREE_ELEMENT **last_pos;
  uint lastkey_len;
  bool implicit_emptied;
  THR_LOCK_DATA lock;
  LIST open_list;
};

/* storage/heap/heapdef.h —— HASH_INFO 与定位宏 */
#define hp_find_hash(A, B) ((HASH_INFO *)hp_find_block((A), (B)))
#define hp_find_record(info, pos) \
  (info)->current_ptr = hp_find_block(&(info)->s->block, pos)
struct HASH_INFO {
  HASH_INFO *next_key;   // 同桶冲突链
  uchar *ptr_to_rec;     // 指回数据区记录槽
  ulong hash;            // 缓存的 key hash 值
};
```

### 2.2 层次图（注意 `HP_BLOCK` 内嵌于 `HP_SHARE`）

```
HP_SHARE （每张 MEMORY 表一份，挂全局 heap_share_list）
│
├── block : HP_BLOCK                         ← 数据区（内嵌结构体）
│    ├── root : HP_PTRS*                     ← 最高层索引节点 (levels-1)
│    │     └── blocks[0..127] : uchar*       ← 指向下一层 HP_PTRS
│    │            └── (level 1 HP_PTRS)
│    │                  └── blocks[] : uchar*  ← 指向 level 0 叶子
│    │                        └── 叶子 = 一次 malloc 的连续内存尾部:
│    │                             槽0, 槽1, ... 槽[records_in_block-1]
│    │                             每槽 recbuffer = ALIGN(reclength+1, sizeof(void*))
│    │                             ┌──────────────────────────────────────────┐
│    │                             │ 行数据 reclength B │ 1B 删除标记 │ 对齐填充 │
│    │                             └──────────────────────────────────────────┘
│    │                             前 sizeof(uchar*) 字节在"已删"状态下
│    │                             被复用为 del_link 的 next 指针
│    ├── level_info[0..4] : free_ptrs_in_block / records_under_level / last_blocks
│    └── levels, records_in_block, recbuffer, last_allocated
│
├── keydef[] : HP_KEYDEF （紧跟 HP_SHARE 尾部一次性 my_malloc）
│    ├── HASH 索引 → keyinfo->block : 又一个 HP_BLOCK，槽大小 = sizeof(HASH_INFO)
│    │      HASH_INFO{ next_key, ptr_to_rec → 上面的记录槽, hash }
│    └── BTREE 索引 → rb_tree : TREE（键尾附 recpos 指针）
│
└── del_link : uchar* ──→ 空闲槽 A ──→ 空闲槽 B ──→ ... ──→ nullptr
                            （A 的前 8 字节存 B 的地址）
```

**地址换算**（`hp_block.cc` 的 `hp_find_block()`，本篇最核心的 O(1) 定位公式）：

```cpp
/* pos = SUM_i(block->level_info[i].records_under_level * p_i) */
uchar *hp_find_block(HP_BLOCK *block, ulong pos) {
  for (i = block->levels - 1, ptr = block->root; i > 0; i--) {
    ptr = (HP_PTRS *)ptr->blocks[pos / block->level_info[i].records_under_level];
    pos %= block->level_info[i].records_under_level;
  }
  return (uchar *)ptr + pos * block->recbuffer;
}
```

`level_info[].records_under_level` 在 `init_block()` 里预置：level0 = 1、level1 = `records_in_block`、level ≥ 2 = `128 × 前一层`。所以"第 pos 行"是按 128 进制逐层整除取余下降，循环次数最多 5 次（`HP_MAX_LEVELS 4`，注释：`128^5 records is enough`）。

### 2.3 `heap_create()` 与 `init_block()`：槽大小怎么算

> **这段在做什么**：算出单个记录槽的对齐后字节数 `recbuffer`、单个叶子块的槽数 `records_in_block`，以及每一层的容量系数；同时把 `HP_SHARE` 与 `keydef[]` 一次性分配在一起。

```cpp
/* storage/heap/hp_create.cc —— heap_create() */
int heap_create(const char *name, HP_CREATE_INFO *create_info, ...) {
  uint reclength = create_info->reclength;
  ulong min_records = create_info->min_records;
  ulong max_records = create_info->max_records;
  ...
  /*
    We have to store sometimes uchar* del_link in records,
    so the record length should be at least sizeof(uchar*)
  */
  reclength = std::max(reclength, uint(sizeof(uchar *)));
  ...
  share->keydef = (HP_KEYDEF *)(share + 1);                    // 尾部拼接 keydef[]
  init_block(&share->block, reclength + 1, min_records, max_records);
```

```cpp
/* storage/heap/hp_create.cc —— init_block() */
static void init_block(HP_BLOCK *block, uint reclength, ulong min_records,
                       ulong max_records) {
  max_records = std::max(min_records, max_records);
  if (!max_records) max_records = 1000; /* As good as quess as anything */
  recbuffer =
      (uint)(reclength + sizeof(uchar **) - 1) & ~(sizeof(uchar **) - 1);
  records_in_block = max_records / 10;
  if (records_in_block < 10 && max_records) records_in_block = 10;
  if (!records_in_block ||
      (ulonglong)records_in_block * recbuffer >
          (my_default_record_cache_size - sizeof(HP_PTRS) * HP_MAX_LEVELS))
    records_in_block =
        (my_default_record_cache_size - sizeof(HP_PTRS) * HP_MAX_LEVELS) /
            recbuffer + 1;
  block->records_in_block = records_in_block;
  block->recbuffer = recbuffer;
  block->last_allocated = 0L;
  for (i = 0; i <= HP_MAX_LEVELS; i++)
    block->level_info[i].records_under_level =
        (!i ? 1 : i == 1 ? records_in_block
                         : HP_PTRS_IN_NOD * block->level_info[i-1].records_under_level);
}
```

三个易错点：

1. 传入的 `reclength` **已经是 `用户行长 + 1`**（`heap_create` 里 `init_block(&share->block, reclength + 1, ...)`），`init_block` 里再做 `MY_ALIGN(reclength + 1, sizeof(void*))`——即**最多两层 +1**：一层是删除标记，一层是对齐公式里的 `+sizeof(void*)-1`。`ha_heap.cc` 的估算 `mem_per_row += MY_ALIGN(share->reclength + 1, sizeof(char *))` 与之一致
2. `records_in_block = max(10, max_records/10)`，且**单块总字节**不得超过 `my_default_record_cache_size - sizeof(HP_PTRS)*HP_MAX_LEVELS`；`my_default_record_cache_size` 来自 `global_system_variables.read_buff_size`（`sql/mysqld.cc`）
3. `HP_MIN_RECORDS_IN_BLOCK 16` / `HP_MAX_RECORDS_IN_BLOCK 8192` 两个宏在 8.0.39 的 `storage/heap` 里**已经没有引用**，真实上限由 `read_buff_size` 决定——按旧宏推导会错

HASH 索引复用同一套 `init_block`，只是 `reclength = sizeof(HASH_INFO)`。算法到写/删函数的绑定在 `heap_create()` 里：

```cpp
if (keydef[i].algorithm == HA_KEY_ALG_BTREE) {
  init_tree(...); keyinfo->delete_key = hp_rb_delete_key;
  keyinfo->write_key = hp_rb_write_key;
} else {
  init_block(&keyinfo->block, sizeof(HASH_INFO), min_records, max_records);
  keyinfo->delete_key = hp_delete_key;  keyinfo->write_key = hp_write_key;
  keyinfo->hash_buckets = 0;
}
```

### 2.4 `hp_get_new_block()`：一次 malloc 造出"中间节点 + 叶子数据区"

> **这段在做什么**：数据块不够时，一次 `my_malloc` 同时分配若干层 `HP_PTRS` 节点和一整块叶子数据区；把它们按树状挂好，必要时新增顶层根使容量 ×128。

```cpp
/* storage/heap/hp_block.cc */
int hp_get_new_block(HP_BLOCK *block, size_t *alloc_length) {
  for (i = 0; i < block->levels; i++)
    if (block->level_info[i].free_ptrs_in_block) break;      // 找最低的有空槽层
  /* ... 注释：可能多分配一个 HP_PTRS，浪费约 1/128 ... */
  *alloc_length = sizeof(HP_PTRS) * i +
                  (ulonglong)block->records_in_block * block->recbuffer;
  if (!(root = (HP_PTRS *)my_malloc(hp_key_memory_HP_PTRS, *alloc_length,
                                    MYF(MY_WME)))) return 1;
  if (i == 0) {                                              // 首次：levels=0
    block->levels = 1;
    block->root = block->level_info[0].last_blocks = root;
  } else {
    if ((uint)i == block->levels) {                          // 所有层都满 → 新增顶层
      block->levels = i + 1;
      block->level_info[i].free_ptrs_in_block = HP_PTRS_IN_NOD - 1;
      ((HP_PTRS **)root)[0] = block->root;                   // 旧树挂到新根第 0 槽
      block->root = block->level_info[i].last_blocks = root++;
    }
    block->level_info[i].last_blocks
        ->blocks[HP_PTRS_IN_NOD - block->level_info[i].free_ptrs_in_block--] =
        (uchar *)root;
    for (j = i - 1; j > 0; j--) {                            // 构造"最左孩子链"
      block->level_info[j].last_blocks = root++;
      block->level_info[j].last_blocks->blocks[0] = (uchar *)root;
      block->level_info[j].free_ptrs_in_block = HP_PTRS_IN_NOD - 1;
    }
    block->level_info[0].last_blocks = root;                 // 最后一段是叶子数据区
  }
  return 0;
}
```

**`HP_PTRS` 不是动态数组**：它恒为固定 128 槽；扩容靠"新增一层顶层根"，总容量 ×128，上限 `HP_MAX_LEVELS 4`。`level_info[0].free_ptrs_in_block` 恒为 0（源码注释 "0 for 0th level"），所以除首次外循环必在 `i ≥ 1` 找到空槽。

释放是它的镜像（`hp_free_level()`），关键在于 `last_pos`：一次 `my_malloc` 出的连续内存只能 `my_free` **该次分配的起始地址**，落在同一分配单元内的中间节点不单独 free：

```cpp
uchar *hp_free_level(HP_BLOCK *block, uint level, HP_PTRS *pos, uchar *last_pos) {
  if (level == 1)
    next_ptr = (uchar *)pos + block->recbuffer;      // 叶子区紧跟 HP_PTRS 头部
  else {
    max_pos = (block->level_info[level-1].last_blocks == pos)
                ? HP_PTRS_IN_NOD - block->level_info[level-1].free_ptrs_in_block
                : HP_PTRS_IN_NOD;
    next_ptr = (uchar *)(pos + 1);
    for (i = 0; i < max_pos; i++)
      next_ptr = hp_free_level(block, level-1, (HP_PTRS *)pos->blocks[i], next_ptr);
  }
  if ((uchar *)pos != last_pos) { my_free(pos); return last_pos; }
  return next_ptr; /* next memory position */
}
```

⇒ 这正是"**删除单行不 free、只有整表清理才 free**"的底层原因：单个槽没有独立的分配记录，无法单独归还。

---

## 三、定长行、删除标记与空闲槽链

### 3.1 写路径全貌

```
heap_write(info, record)                                       hp_write.cc
 ├─ next_free_record_pos(share) → uchar *pos                   hp_write.cc
 │    ├─ 优先 del_link 复用；否则 hp_get_new_block() 扩容
 │    └─ 返回 (uchar*)level_info[0].last_blocks + block_pos*recbuffer
 ├─ for each keydef: (*keydef->write_key)(info, keydef, record, pos)
 │    ├─ HASH  → hp_write_key()      → hp_find_free_hash / set_hash_key
 │    └─ BTREE → hp_rb_write_key()   → hp_rb_make_key → tree_insert()
 ├─ memcpy(pos, record, reclength); pos[reclength] = 1;       ← 定长写入 + 删除标记
 ├─ records++ / blength 调整
 └─ 游标落位：current_ptr = pos; current_hash_ptr = nullptr; update |= HA_STATE_AKTIV
```

**删除标记**就在记录数据之后的第 `share->reclength` 个字节，不是独立字段，靠硬编码下标访问：

```cpp
/* hp_write.cc —— 写：值 1 = 有效 */
  memcpy(pos, record, (size_t)share->reclength);
  pos[share->reclength] = 1; /* Mark record as not deleted */
  if (++share->records == share->blength) share->blength += share->blength;

/* hp_delete.cc —— 删：值 0 = 已删 */
  info->update = HA_STATE_DELETED;
  *((uchar **)pos) = share->del_link;
  share->del_link = pos;
  pos[share->reclength] = 0; /* Record deleted */
  share->deleted++;

/* hp_scan.cc —— 读：跳过 */
  if (!info->current_ptr[share->reclength]) { ... return HA_ERR_RECORD_DELETED; }
```

### 3.2 空闲槽链 `del_link`：把行的前 8 字节复用为指针

> **这段在做什么**：删除一行时不释放、不搬移，只把该槽前 `sizeof(uchar*)` 字节改写成"下一个空闲槽地址"并挂到链头；插入时优先从链头取槽复用。

```cpp
/* storage/heap/hp_delete.cc —— heap_delete() */
int heap_delete(HP_INFO *info, const uchar *record) {
  test_active(info);
  if (info->opt_flag & READ_CHECK_USED && hp_rectest(info, record))
    return my_errno(); /* Record changed */
  share->changed = 1;
  if (--(share->records) < share->blength >> 1) share->blength >>= 1;
  pos = info->current_ptr;
  for (keydef = share->keydef, end = keydef + share->keys; keydef < end; keydef++)
    if ((*keydef->delete_key)(info, keydef, record, pos, keydef == p_lastinx))
      goto err;                                             // 先从所有索引摘除
  info->update = HA_STATE_DELETED;
  *((uchar **)pos) = share->del_link;   // 槽的前 sizeof(uchar*) 字节 = 原链头
  share->del_link = pos;                // 新链头 = 本槽
  pos[share->reclength] = 0;            // 删除标记清 0
  share->deleted++;
  info->current_hash_ptr = nullptr;
  return 0;
err:
  if (++(share->records) == share->blength) share->blength += share->blength;
  return my_errno();
}
```

`reclength >= sizeof(uchar*)` 的强制要求正来自这个 trick（`hp_create.cc` 注释原文）：

```cpp
    /*
      We have to store sometimes uchar* del_link in records,
      so the record length should be at least sizeof(uchar*)
    */
    reclength = std::max(reclength, uint(sizeof(uchar *)));
```

若行长小于指针宽度，写链指针会越界踩到下一个槽。注意这也意味着**极窄的表（如只有 1 个 TINYINT）仍至少占 8 字节**。

```cpp
/* storage/heap/hp_write.cc —— next_free_record_pos() */
static uchar *next_free_record_pos(HP_SHARE *info) {
  if (info->del_link) {                       // ① 优先复用已删槽
    pos = info->del_link;
    info->del_link = *((uchar **)pos);        // 从槽首读 next
    info->deleted--;
    return pos;
  }
  if (!(block_pos = (info->records % info->block.records_in_block))) {
    if ((info->records > info->max_records && info->max_records) ||
        (info->data_length + info->index_length >= info->max_table_size)) {
      set_my_errno(HA_ERR_RECORD_FILE_FULL);  // ★ 表满 → 135
      return nullptr;
    }
    if (hp_get_new_block(&info->block, &length)) return nullptr;
    info->data_length += length;
  }
  return (uchar *)info->block.level_info[0].last_blocks +
         block_pos * info->block.recbuffer;
}
```

**关键顺序**：① 分支**在表满检查之前**——复用已删槽不新增内存，所以不检查 `max_records` / `max_table_size`。表满只在"需要申请新块"时判定，因此 `records > max_records` 是软上限（源码用 `>` 不是 `>=`），且 `data_length + index_length >= max_table_size` 才是字节硬限。

删除过的槽仍被全表扫描遍历（扫描终止边界是 `records + deleted`），靠 `current_ptr[reclength] == 0` 跳过并返回 `HA_ERR_RECORD_DELETED`。**记录从不搬移**，所以 `position()` 存的地址不会因他人插入/删除而失效——这一点与 TempTable 的 `Storage` 一致，都是 WL#8117 要求的"position 稳定"。

### 3.3 表大小限制：`max_heap_table_size` 的换算链

```cpp
/* sql/sys_vars.cc */
static Sys_var_ulonglong Sys_max_heap_table_size(
    "max_heap_table_size",
    "Don't allow creation of heap tables bigger than this",
    HINT_UPDATEABLE SESSION_VAR(max_heap_table_size), CMD_LINE(REQUIRED_ARG),
    VALID_RANGE(16384, (ulonglong) ~(intptr)0), DEFAULT(16 * 1024 * 1024),
    BLOCK_SIZE(1024));
```

`ha_heap.cc` 的 `heap_prepare_hp_create_info()` 是唯一装配点：

```cpp
  hp_create_info->max_table_size = current_thd->variables.max_heap_table_size;
  mem_per_row = MY_ALIGN(share->reclength + 1 + sizeof(char *), sizeof(char *))
                + ... /* 每个索引的开销 */
  max_rows = (ha_rows)(hp_create_info->max_table_size / mem_per_row);
  hp_create_info->max_records = (ulong)max_rows;
  hp_create_info->min_records = ...;
```

⇒ `max_heap_table_size` 同时变成两个约束：`max_table_size`（字节硬限，`next_free_record_pos` 里与 `data_length + index_length` 比较）与 `max_records`（行数软限，影响 `init_block` 的 `records_in_block`）。**显式 `CREATE TABLE ... ENGINE=MEMORY` 的表永不自动转磁盘**，满了就报 135；只有内部临时表才会在 135 后被上层 `create_ondisk_from_heap()` 换 InnoDB。

`update_key_stats()`（`ha_heap.cc`）在 insert/delete 后递增 `HP_SHARE::key_stat_version`，让优化器知道 `rec_per_key` 需要重算；`key_stat_version` 与 `file->s->key_stat_version` 的比对结果决定是否重跑 `info(HA_STATUS_CONST)`。

`ha_heap::info()` 把统计交给优化器：

```cpp
  stats.records = file->s->records;
  stats.deleted = file->s->deleted;
  stats.data_file_length = file->s->data_length;
  stats.index_file_length = file->s->index_length;
  stats.max_data_file_length = file->s->max_table_size;
  ...
```

### 3.4 清理：`hp_clear()` / `hp_clear_keys()` / DELETE ALL / TRUNCATE

```cpp
/* storage/heap/hp_clear.cc */
void hp_clear(HP_SHARE *info) {
  if (info->block.levels)
    (void)hp_free_level(&info->block, info->block.levels, info->block.root,
                        (uchar *)nullptr);                // 释放全部数据块
  info->block.levels = 0;
  hp_clear_keys(info);                                   // 释放全部索引块
  info->records = info->deleted = 0;
  info->data_length = 0;
  info->blength = 1;
  info->changed = 0;
  info->del_link = nullptr;                              // 空闲链一并作废
}

void hp_clear_keys(HP_SHARE *info) {
  for (key = 0; key < info->keys; key++) {
    HP_KEYDEF *keyinfo = info->keydef + key;
    if (keyinfo->algorithm == HA_KEY_ALG_BTREE) {
      delete_tree(&keyinfo->rb_tree);
    } else {
      HP_BLOCK *block = &keyinfo->block;
      if (block->levels)
        (void)hp_free_level(block, block->levels, block->root, (uchar *)nullptr);
      block->levels = 0;  block->last_allocated = 0;  keyinfo->hash_buckets = 0;
    }
  }
  info->index_length = 0;
}
```

**`heap_clear_keys(HP_INFO*)` 有个反直觉的实现**：它调的是 `hp_clear(info->s)`（清整张表），不是只清索引——调用方是 `heap_disable_indexes()`，语义就是"禁用索引时把数据也清掉"，因此 `heap_enable_indexes()` 要求 `data_length || index_length` 均为 0，否则返回 `HA_ERR_CRASHED`（注释："since the heap storage engine cannot repair the indexes"）。

`DELETE ALL` 与 `TRUNCATE` 都让内存归还，但路径不同：

| 操作 | 路径 | 后果 |
|---|---|---|
| `DELETE FROM t`（无 WHERE、无 trigger） | `ha_heap::delete_all_rows()` → `heap_clear(file)` → `hp_clear()` | 整块 `my_free`，`deleted`/`del_link` 不增长 |
| `TRUNCATE t` | `ha_heap` **未覆盖** `truncate()`（基类返回 `HA_ERR_WRONG_COMMAND`），但 handlerton 有 `HTON_CAN_RECREATE`，SQL 层走 `sql/sql_truncate.cc` 的 DROP+CREATE 重建分支 | 新 `HP_SHARE`，旧 share 经 `hp_free()` → `hp_clear()` 整块释放 |
| 逐行 `DELETE` | `heap_delete()` → `del_link` | **不归还内存** |

⇒ 临时表复用路径（如 `MaterializeIterator` 重算）走的是 `delete_all_rows()`，代价是整块释放再重建，而非逐行删。

---

## 四、HASH 索引：线性哈希与冲突链

> 这一层回答：**MEMORY 的默认 HASH 索引怎么把 key 映射到槽、冲突怎么存、桶怎么扩容**。核心算法是 **Linear Hashing（线性哈希，Litwin 1980）**：桶数按 2 的幂增长，但一次只分裂一个桶，不需要整体 rehash。

### 4.1 数据模型：`HASH_INFO` 数组即桶数组

`hp_write.cc` 的注释即为权威说明：

```
Hash index uses HP_BLOCK structure as a 'growable array' of HASH_INFO structs.
Array size == number of entries in hash index.
hp_mask(hp_rec_hashnr()) maps hash entries values to hash array positions.
If there are several hash entries with the same hash array position P,
they are connected in a linked list via HASH_INFO::next_key. The first
list element is located at position P, next elements are located at
positions for which there is no record that should be located at that
position. The order of elements in the list is arbitrary.
```

⇒ **没有独立的桶指针数组**：`HP_KEYDEF::block`（元素 `sizeof(HASH_INFO)`）既是"桶数组"又是"冲突节点池"，由 `hp_find_free_hash()` + `hp_get_new_block()` 增量分配，**永不缩小，只在 `hp_clear_keys()` 时整体释放**。逻辑桶数由**全表共享**的 `HP_SHARE::blength`（恒 2 的幂）与 `records` 共同决定，不是每个索引一份。

### 4.2 三个哈希/映射函数

```cpp
/* storage/heap/hp_hash.cc —— hp_mask()，线性哈希的核心 */
uint64 hp_mask(uint64 hashnr, uint64 buffmax, uint64 maxlength) {
  if ((hashnr & (buffmax - 1)) < maxlength) return (hashnr & (buffmax - 1));
  return (hashnr & ((buffmax >> 1) - 1));
}
```

`buffmax = share->blength = 2^n`，`maxlength = share->records`。即"先用 n 位取模，若落在 `[records, blength)` 这个**尚未启用**的区间，则退回 n-1 位取模"——这正是线性哈希的 split pointer 思想：**一次只分裂一个桶**，无需整体 rehash。

扩容与收缩的驱动：

```cpp
/* hp_write.cc —— 写成功后 */
  if (++share->records == share->blength) share->blength += share->blength;
/* hp_delete.cc / hp_update.cc —— 删/改导致行数下降 */
  if (--(share->records) < share->blength >> 1) share->blength >>= 1;
```

`hp_hashnr(key)` 与 `hp_rec_hashnr(rec)` 必须**对同一逻辑键产生相同 hash**（一个用于从 server key buffer 定位，一个用于从行记录计算并缓存）：

| 维度 | `hp_hashnr(key)` | `hp_rec_hashnr(rec)` |
|---|---|---|
| 数据起点 | 顺序推进 `key += seg->length` | `rec + seg->start` |
| NULL 标志 | key 前置 1 字节 `*pos` | `rec[seg->null_pos] & seg->null_bit` |
| NULL 值 | `nr ^= (nr<<1)\|1`，VARTEXT 再 `key += 2` | `nr ^= (nr<<1)\|1` |
| VARCHAR 长度 | 恒 `uint2korr`，`pack_length=2`（rkey 的 key 恒用 2 字节长度头） | `seg->bit_start`（1/2，行内真实长度头） |
| 数值/二进制 | `nr ^= (((uint)nr&63)+nr2)*byte + (nr<<8); nr2+=3` | 同左 |
| 文本 `HA_KEYTYPE_TEXT` | `cs->coll->hash_sort` | 同左 |
| 多字节前缀键 | `mbmaxlen>1 && (seg->flag & HA_PART_KEY_SEG)` → `my_charpos` 截字符数 | 同左 |
| NO_PAD collation | `cs->cset->lengthsp()` 去尾空格 | 同左 |

```cpp
/* storage/heap/hp_hash.cc —— 核心循环（hp_hashnr） */
uint64 hp_hashnr(HP_KEYDEF *keydef, const uchar *key) {
  uint64 nr = 1, nr2 = 4;
  for (seg = keydef->seg, endseg = seg + keydef->keysegs; seg < endseg; seg++) {
    const uchar *pos = key;
    key += seg->length;
    if (seg->null_bit) {
      key++;                    /* Skip null byte */
      if (*pos) { nr ^= (nr << 1) | 1;
                  if (seg->type == HA_KEYTYPE_VARTEXT1) key += 2;
                  continue; }
      pos++;
    }
    if (seg->type == HA_KEYTYPE_TEXT) {
      ... cs->coll->hash_sort(cs, pos, length, &nr, &nr2);
    } else if (seg->type == HA_KEYTYPE_VARTEXT1) {
      uint pack_length = 2;                 /* Key packing is constant */
      size_t length = uint2korr(pos);
      ... cs->coll->hash_sort(cs, pos + pack_length, length, &nr, &nr2);
      key += pack_length;
    } else {
      for (; pos < key; pos++) {
        nr ^= (uint64)((((uint)nr & 63) + nr2) * ((uint)*pos)) + (nr << 8);
        nr2 += 3;
      }
    }
  }
  return nr;
}
```

`nr=1, nr2=4` 的初值与 `hash_sort` 的调用方式**刻意对齐 server 的 MEMORY/HEAP 语义**——TempTable 的 `Cell_calculator::hash()` 里那句 `/* Mimic hp_hashnr() from storage/heap/hp_hash.c. */` 就是对齐这个函数（见 [`07_temptable_engine.md`](07_temptable_engine.md) 4.4）。

**HASH 索引的 `HA_KEYSEG::type` 被强制归一**：`ha_heap.cc` 的 `heap_prepare_hp_create_info()` 把非 TEXT/VARTEXT/VARBINARY 的 seg 一律改成 `HA_KEYTYPE_BINARY`，所以数值型走纯字节哈希、无大小序——这是 **HASH 不支持范围扫描**的底层原因之一。

### 4.3 `hp_write_key()`：插入时的桶分裂

> **这段在做什么**：从 `HP_BLOCK` 取一个空 `HASH_INFO` 槽，按 `hashnr & halfbuff` 把 `first_index = records - blength/2` 桶的冲突链拆成 lower/upper 两组完成一次分裂，再把新键挂到 `hp_mask()` 定的桶上；唯一索引在挂链后做重复检测。

```cpp
/* storage/heap/hp_write.cc —— 三字段填充器 */
static inline void set_hash_key(HASH_INFO *key, HASH_INFO *next_key,
                                uchar *ptr_to_rec, ulong hash) {
  key->next_key   = next_key;
  key->ptr_to_rec = ptr_to_rec;
  key->hash       = hash;
}

/* hp_write_key() 关键节选（此时 share->records 尚未自增，新键对应 records+1） */
if (!(empty = hp_find_free_hash(share, &keyinfo->block, share->records)))
  return -1;                                   /* 取/扩一个 HASH_INFO 槽 */
halfbuff   = (long)share->blength >> 1;
pos = hp_find_hash(&keyinfo->block, (first_index = share->records - halfbuff));
/* 遍历 first_index 桶的链，按 (hashnr & halfbuff) 拆成 lower/upper 两组 */
if (!(hashnr & halfbuff)) { ... LOWFIND / LOWUSED / gpos / ptr_to_rec / hash1 ... }
else                     { ... HIGHFIND / HIGHUSED / gpos2 / ptr_to_rec2 / hash2 ... }
if ((flag & (LOWFIND | HIGHFIND)) == (LOWFIND | HIGHFIND))
  keyinfo->hash_buckets++;                    /* 一桶裂成两桶 */
...
hash1 = hp_rec_hashnr(keyinfo, record);      /* 缓存完整 hash */
pos = hp_find_hash(&keyinfo->block, hp_mask(hash1, share->blength, share->records + 1));
if (pos == empty) { set_hash_key(pos, nullptr, recpos, hash1); keyinfo->hash_buckets++; }
else {
  empty[0] = pos[0];                        /* 把桶首复制到空槽，链到新元素后面 */
  gpos = hp_find_hash(&keyinfo->block,
             hp_mask(pos->hash, share->blength, share->records + 1));
  if (pos == gpos) set_hash_key(pos, empty, recpos, hash1);   /* 同桶：头插 */
  else { set_hash_key(pos, nullptr, recpos, hash1);
         keyinfo->hash_buckets++;
         hp_movelink(pos, gpos, empty); }    /* 跨桶：改链指针 */
  if ((keyinfo->flag & HA_NOSAME) && pos == gpos &&
      (!(keyinfo->flag & HA_NULL_PART_KEY) || !hp_if_null_in_key(keyinfo, record))) {
    pos = empty;
    do { if (hash1 == pos->hash && !hp_rec_key_cmp(keyinfo, record, pos->ptr_to_rec)) {
            set_my_errno(HA_ERR_FOUND_DUPP_KEY); return HA_ERR_FOUND_DUPP_KEY; }
       } while ((pos = pos->next_key));      /* 唯一性：先比缓存 hash 再比全键 */
  }
}
```

**一个容易踩的回滚细节**：重复键时该 `HASH_INFO` **已经插入**了，所以 `heap_write()` 的失败回滚特意不跳过 HASH 键：

```cpp
/* ... for HASH index on HA_ERR_FOUND_DUPP_KEY the key was inserted and
   we have to delete it. */
if (keydef->algorithm == HA_KEY_ALG_BTREE || my_errno() == ENOMEM) keydef--;
while (keydef >= share->keydef) { if ((*keydef->delete_key)(...)) break; keydef--; }
```

`HP_KEYDEF::hash_buckets` 是**统计字段**（注释：`Number of buckets used in hash table. Used only to provide #records estimates for heap key scans.`），供 `ha_heap.cc` 估算 `rec_per_key`：

```cpp
  const ha_rows hash_buckets = file->s->keydef[i].hash_buckets;
  rec_per_key_t rec_per_key = hash_buckets
      ? static_cast<rec_per_key_t>(file->s->records) / hash_buckets : 2.0f;
```

### 4.4 `hp_search()` / `hp_search_next()`：查找与同键遍历

```cpp
/* storage/heap/hp_hash.cc —— 四分支 switch（不是三分） */
uchar *hp_search(HP_INFO *info, HP_KEYDEF *keyinfo, const uchar *key, uint nextflag) {
  if (share->records) {
    pos = hp_find_hash(&keyinfo->block,
        hp_mask(hp_hashnr(keyinfo, key), share->blength, share->records));  /* 定位桶 */
    do {
      if (!hp_key_cmp(keyinfo, pos->ptr_to_rec, key)) {     /* 逐 seg 全键比较 */
        switch (nextflag) {
          case 0: /* Search after key */
            info->current_hash_ptr = pos;  return info->current_ptr = pos->ptr_to_rec;
          case 1: /* Search next */
            if (pos->ptr_to_rec == info->current_ptr) nextflag = 0; break;
          case 2: /* Search previous */
            if (pos->ptr_to_rec == info->current_ptr) {
              set_my_errno(HA_ERR_KEY_NOT_FOUND);
              info->current_hash_ptr = prev_ptr;
              return info->current_ptr = prev_ptr ? prev_ptr->ptr_to_rec : nullptr; }
            prev_ptr = pos; break;
          case 3: /* Search same */
            if (pos->ptr_to_rec == info->current_ptr) {
              info->current_hash_ptr = pos; return info->current_ptr; }
        }
      }
      if (flag) {   /* 只校验链首：重算记录 hash 必须落回本桶，否则视为坏链 */
        flag = 0;
        if (hp_find_hash(&keyinfo->block,
              hp_mask(hp_rec_hashnr(keyinfo, pos->ptr_to_rec),
                      share->blength, share->records)) != pos)
          break; /* Wrong link */
      }
    } while ((pos = pos->next_key));
  }
  set_my_errno(HA_ERR_KEY_NOT_FOUND);
  ...
}
```

`hp_search_next()` 是快速路径：**假定表未变**，直接沿 `current_hash_ptr->next_key` 走并做 `hp_key_cmp()`，不重新定位桶、不做链校验。这就是 `index_next_same()` 比重新 `index_read()` 便宜的原因。

`hp_delete_key()`（`hp_delete.cc`）做镜像操作：沿链找目标 → 摘除（中间节点直接改前驱 `next_key`；桶首则把后继节点**复制到桶首槽**）→ 把 `HP_BLOCK` 数组**最后一个** `HASH_INFO` 搬到空出来的槽并用 `hp_movelink()` 修复其前驱链 → 必要时 `hash_buckets--` 完成桶合并。末尾回填这一步保证数组紧凑、没有空洞。

### 4.5 与 TempTable HASH 索引的本质差异

| | MEMORY HASH | TempTable HASH |
|---|---|---|
| 桶管理 | **线性哈希**，`blength` 全表共享 2 的幂，一次分裂/合并一个桶 | `std::unordered_(multi)set`，标准库 rehash |
| 冲突处理 | `HASH_INFO` 链，节点来自同一个 `HP_BLOCK` 池 | 标准库桶链 |
| 键数据 | `HA_KEYSEG` 逐 seg 从 `record`/key buffer 读，**不拷贝键** | `Indexed_cells` 16B 解释器指向 Row / Storage 元素 |
| hash 函数 | `hp_hashnr` / `hp_rec_hashnr`（自研，`nr=1,nr2=4`） | `Cell_calculator::hash`（BINARY 用 murmur3_32，CHARSET 用 `hash_sort`；**刻意模仿 hp_hashnr**） |
| 唯一性 | 挂链后 `hp_rec_key_cmp` 比较，失败需**回滚已插入的 HASH_INFO** | `unordered_set::emplace` 的 `pair.second`，失败不插入 |
| 范围扫描 | 不支持 | 不支持 |

---

## 五、BTREE 索引与扫描

### 5.1 底层确认：就是 `mysys/tree.cc` 的 TREE（红黑树）

`BTREE` 不是 B+ 树，是 `mysys/tree.cc` 的二叉平衡树（TREE / `TREE_ELEMENT`）。分派点在 `heap_create()`：

```cpp
if (keydef[i].algorithm == HA_KEY_ALG_BTREE) {
  init_tree(...); keyinfo->delete_key = hp_rb_delete_key;
  keyinfo->write_key = hp_rb_write_key;
}
```

写键路径：

```cpp
/* storage/heap/hp_write.cc */
int hp_rb_write_key(HP_INFO *info, HP_KEYDEF *keyinfo, const uchar *record,
                    uchar *recpos) {
  ...
  custom_arg.key_length = hp_rb_make_key(keyinfo, info->recbuf, record, recpos);
  ...
  return !tree_insert(&keyinfo->rb_tree, info->recbuf,
                      custom_arg.key_length, &custom_arg) ? 0 : my_errno();
}
```

`hp_rb_make_key()` 把 server 格式 key 写进 `info->recbuf` 并**在尾部附上 `recpos` 指针**（记录槽地址），所以 TREE 节点既是键又携带行指针。删除走 `hp_rb_delete_key()` → `tree_delete()`；查找走 `tree_search_key()` / `tree_search_edge()` / `tree_search_next()`。

**比较函数**：`keys_compare()`（`hp_create.cc` 里注册给 `init_tree`）→ `ha_key_cmp()`（`mysys/my_compare.cc`），按 `HA_KEYSEG` 逐段处理 NULL、变长、collation。旧资料里的 `hp_rb_compare()` / `hp_rb_key_cmp()` / `hp_rb_search()` 在 8.0.39 **全仓零命中**。

`HA_KEYSEG` 数组由 server 的 `KEY_PART_INFO` 转换而来（`ha_heap.cc` 的 `heap_prepare_hp_create_info()`），`HP_KEYDEF` 里保存 `keysegs` / `length` / `seg` / `flag`（`HA_NOSAME | HA_NULL_PART_KEY`）/ `algorithm`。

### 5.1.1 BTREE 键打包的四个 length 函数与 `hp_rb_pack_key()`

> **这段在做什么**：把 server 格式的一行按 `HA_KEYSEG` 逐段打包成 TREE 用的连续 key，并在尾部附上 `recpos`（记录槽地址）；四个 length 函数分别处理定长、可 NULL、变长、前缀键的长度计算，`get_key_length` 函数指针在建表时按算法绑定。

```cpp
/* storage/heap/hp_hash.cc —— 四个长度函数（8.0.39 真实符号） */
uint hp_rb_key_length(HP_KEYDEF *keydef, const uchar *key);        // 定长段
uint hp_rb_null_key_length(HP_KEYDEF *keydef, const uchar *key);   // 含可 NULL 段
uint hp_rb_var_key_length(HP_KEYDEF *keydef, const uchar *key);    // 含变长段
uint hp_rb_pack_key(HP_KEYDEF *keydef, uchar *buf, const uchar *rec,
                    uchar *recpos);                                // 打包 + 尾部附 recpos
```

`hp_rb_pack_key()` 在 `info->recbuf` 里依次写入各 `HA_KEYSEG` 的数据（NULL 标志、长度前缀、实际字节），最后把 `recpos`（8 字节指针）追加到 key 尾部；`hp_rb_make_key()` 调它并**返回总长度**交给 `tree_insert()`。这解释了为什么 BTREE 的 `mem_per_row` 估算要加 `sizeof(char*)`——每个 TREE 节点都携带一个行指针。

`hp_rb_records_in_range()` 是 BTREE 路径的 `records_in_range` 实现（供优化器估算范围行数），HASH 路径则用 `HP_KEYDEF::hash_buckets` 做 `records / hash_buckets` 的粗估（见 4.3）。`hp_rb_key_length` 系列还被 `get_key_length` 函数指针用于 `heap_rkey()` 判断 key buffer 的实际长度。

### 5.1.2 `heap_update()`：改行时如何维护索引

```cpp
/* storage/heap/hp_update.cc —— 核心 */
  if (--(share->records) < share->blength >> 1) share->blength >>= 1;
  for (keydef = share->keydef, end = keydef + share->keys; keydef < end; keydef++) {
    if ((*keydef->delete_key)(info, keydef, old_rec, old_pos, 0)) goto err;  // 摘旧键
    if (keydef->algorithm == HA_KEY_ALG_BTREE) {
      if ((*keydef->write_key)(info, keydef, new_rec, new_pos)) ...          // 插新键
    } else { /* HASH: 复用同一 HASH_INFO 槽，改 ptr_to_rec 与 hash */ }
  }
  memcpy(new_pos, new_rec, reclength);
  new_pos[reclength] = 1;
```

与 `heap_write()` 一样，任一个键失败要回滚已改的键（`goto err` 后逐个反向 `delete_key`/`write_key`）。`update` 位与 `lastinx` 用于通知 `delete_key` 修正当前游标。**HASH 索引上"影响键值的 UPDATE 显著变慢"**（手册 M6）的源码原因就在这里：要先沿冲突链摘旧键、再重算 hash 挂新键，重复度越高链越长。

### 4.6 ★ `hp_write_key()` 完整实现：Litwin 线性哈希的桶分裂

> 这是 MEMORY 引擎最难的一段代码，此前只有片段。函数做两件事：**① 每次插入分裂一个桶**（不需要全表 rehash）；**② 把新键挂到 `hp_mask()` 定的位置并做唯一键检测**。理解它才真正理解"MEMORY 的 HASH 索引是什么"。

```cpp
/* storage/heap/hp_write.cc —— 文件头注释（权威数据模型） */
/*
  Write a hash-key to the hash-index
  NOTE
    Hash index uses HP_BLOCK structure as a 'growable array' of HASH_INFO
    structs. Array size == number of entries in hash index.
    hp_mask(hp_rec_hashnr()) maps hash entries values to hash array positions.
    If there are several hash entries with the same hash array position P,
    they are connected in a linked list via HASH_INFO::next_key. The first
    list element is located at position P, next elements are located at
    positions for which there is no record that should be located at that
    position. The order of elements in the list is arbitrary.

  RETURN
    0  - OK
    -1 - Out of memory
    HA_ERR_FOUND_DUPP_KEY - Duplicate record on unique key. The record was
    still added and the caller must call hp_delete_key for it.
*/
#define LOWFIND 1
#define LOWUSED 2
#define HIGHFIND 4
#define HIGHUSED 8

int hp_write_key(HP_INFO *info, HP_KEYDEF *keyinfo, const uchar *record,
                 uchar *recpos) {
  HP_SHARE *share = info->s;
  int flag;
  ulong halfbuff, hashnr, first_index;
  uchar *ptr_to_rec = nullptr, *ptr_to_rec2 = nullptr;
  ulong hash1 = 0, hash2 = 0;
  HASH_INFO *empty, *gpos = nullptr, *gpos2 = nullptr, *pos;

  flag = 0;
  if (!(empty = hp_find_free_hash(share, &keyinfo->block, share->records)))
    return -1; /* No more memory */
  halfbuff = (long)share->blength >> 1;
  pos =
      hp_find_hash(&keyinfo->block, (first_index = share->records - halfbuff));

  /*
    We're about to add one more hash array position, with hash_mask=#records.
    The number of hash positions will change and some entries might need to
    be relocated to the newly added position. Those entries are currently
    members of the list that starts at #first_index position (this is
    guaranteed by properties of hp_mask(hp_rec_hashnr(X)) mapping function)
    At #first_index position currently there may be either:
    a) An entry with hashnr != first_index. We don't need to move it.
    or
    b) A list of items with hash_mask=first_index. The list contains entries
       of 2 types:
       1) entries that should be relocated to the list that starts at new
          position we're adding ('uppper' list)
       2) entries that should be left in the list starting at #first_index
          position ('lower' list)
  */
  if (pos != empty) /* If some records */
  {
    do {
      hashnr = pos->hash;
      if (flag == 0) {
        /* First loop, bail out if we're dealing with case a) from above
           comment */
        if (hp_mask(hashnr, share->blength, share->records) != first_index)
          break;
      }
      /*
        flag & LOWFIND - found a record that should be put into lower position
        flag & LOWUSED - lower position occupied by the record
        Same for HIGHFIND and HIGHUSED and 'upper' position

        gpos  - ptr to last element in lower position's list
        gpos2 - ptr to last element in upper position's list

        ptr_to_rec - ptr to last entry that should go into lower list.
        ptr_to_rec2 - same for upper list.
      */
      if (!(hashnr & halfbuff)) {
        /* Key should be put into 'lower' list */
        if (!(flag & LOWFIND)) {
          /* key is the first element to go into lower position */
          if (flag & HIGHFIND) {
            flag = LOWFIND | HIGHFIND;
            /* key shall be moved to the current empty position */
            gpos = empty;
            ptr_to_rec = pos->ptr_to_rec;
            empty = pos; /* This place is now free */
          } else {
            /* We can only get here at first iteration: key is at 'lower'
               position pos and should be left here. */
            flag = LOWFIND | LOWUSED;
            gpos = pos;
            ptr_to_rec = pos->ptr_to_rec;
          }
        } else {
          /* Already have another key for lower position */
          if (!(flag & LOWUSED)) {
            /* Change link of previous lower-list key */
            set_hash_key(gpos, pos, ptr_to_rec, hash1);
            flag = (flag & HIGHFIND) | (LOWFIND | LOWUSED);
          }
          gpos = pos;
          ptr_to_rec = pos->ptr_to_rec;
        }
        hash1 = pos->hash;
      } else {
        /* key will be put into 'higher' list */
        if (!(flag & HIGHFIND)) {
          flag = (flag & LOWFIND) | HIGHFIND;
          /* key shall be moved to the last (empty) position */
          gpos2 = empty;
          empty = pos;
          ptr_to_rec2 = pos->ptr_to_rec;
        } else {
          if (!(flag & HIGHUSED)) {
            /* Change link of previous upper-list key and save */
            set_hash_key(gpos2, pos, ptr_to_rec2, hash2);
            flag = (flag & LOWFIND) | (HIGHFIND | HIGHUSED);
          }
          gpos2 = pos;
          ptr_to_rec2 = pos->ptr_to_rec;
        }
        hash2 = pos->hash;
      }
    } while ((pos = pos->next_key));

    if ((flag & (LOWFIND | HIGHFIND)) == (LOWFIND | HIGHFIND)) {
      /* If both 'higher' and 'lower' list have at least one element, now
         there are two hash buckets instead of one. */
      keyinfo->hash_buckets++;
    }
    if ((flag & (LOWFIND | LOWUSED)) == LOWFIND) {
      set_hash_key(gpos, nullptr, ptr_to_rec, hash1);
    }
    if ((flag & (HIGHFIND | HIGHUSED)) == HIGHFIND) {
      set_hash_key(gpos2, nullptr, ptr_to_rec2, hash2);
    }
  }
  /* Check if we are at the empty position */
  hash1 = hp_rec_hashnr(keyinfo, record);
  pos = hp_find_hash(&keyinfo->block,
                     hp_mask(hash1, share->blength, share->records + 1));
  if (pos == empty) {
    set_hash_key(pos, nullptr, recpos, hash1);
    keyinfo->hash_buckets++;
  } else {
    /* Check if more records in same hash-nr family */
    empty[0] = pos[0];
    gpos = hp_find_hash(&keyinfo->block,
                        hp_mask(pos->hash, share->blength, share->records + 1));
    if (pos == gpos) {
      set_hash_key(pos, empty, recpos, hash1);
    } else {
      set_hash_key(pos, nullptr, recpos, hash1);
      keyinfo->hash_buckets++;
      hp_movelink(pos, gpos, empty);
    }
    /* Check if duplicated keys */
    if ((keyinfo->flag & HA_NOSAME) && pos == gpos &&
        (!(keyinfo->flag & HA_NULL_PART_KEY) ||
         !hp_if_null_in_key(keyinfo, record))) {
      pos = empty;
      do {
        if (hash1 == pos->hash &&
            !hp_rec_key_cmp(keyinfo, record, pos->ptr_to_rec)) {
          set_my_errno(HA_ERR_FOUND_DUPP_KEY);
          return HA_ERR_FOUND_DUPP_KEY;
        }
      } while ((pos = pos->next_key));
    }
  }
  return 0;
}

static HASH_INFO *hp_find_free_hash(HP_SHARE *info, HP_BLOCK *block,
                                    ulong records) {
  uint block_pos;
  size_t length;
  if (records < block->last_allocated) return hp_find_hash(block, records);
  if (!(block_pos = (records % block->records_in_block))) {
    if (hp_get_new_block(block, &length)) return (nullptr);
    info->index_length += length;
  }
  block->last_allocated = records + 1;
  return ((HASH_INFO *)((uchar *)block->level_info[0].last_blocks +
                        block_pos * block->recbuffer));
}
```

**逐步拆解（这是 Litwin 线性哈希的 split-pointer 实现）**：

| 步 | 代码 | 在做什么 |
|---|---|---|
| ① 布局不变量 | `hp_find_free_hash(share, ..., share->records)` | `HP_KEYDEF::block` 是 `HASH_INFO` 的**紧凑数组**，第 `i` 个槽 = 第 `i` 次成功插入分配的槽。新槽下标 = 旧 `records` |
| ② 定位分裂桶 | `halfbuff = blength >> 1`；`first_index = records - halfbuff` | `blength` 恒 2 的幂且 `blength/2 < N+1 ≤ blength`，故 `0 ≤ p < blength/2`，`p` 就是 **split pointer**。插入后数组从 N 变 N+1，新桶号正是 N；只有桶 `p` 的链需要按 `hash & halfbuff` 重新分成"留在 p"（lower）与"迁到 p+halfbuff=N"（upper）两组 |
| ③ case a) 提前退出 | `if (hp_mask(hashnr, blength, records) != first_index) break;` | 若链头其实属于别的桶（该槽被"借用来放溢出节点"），整条链无需分裂 |
| ④ 四标志位 + 滚动空槽 | `LOWFIND/LOWUSED/HIGHFIND/HIGHUSED`、`gpos/gpos2`、`ptr_to_rec/ptr_to_rec2` | 分裂是**原地改写数组槽**：把某槽改造成另一条链节点时，先把原主人的 `(ptr_to_rec, hash)` 暂存到当前唯一的空闲槽 `empty`，再由 `set_hash_key(gpos, pos, ptr_to_rec, hash1)` 写回链上。全程恰好保持一个空闲槽 |
| ⑤ 分裂代价 | `while ((pos = pos->next_key))` | 只扫**桶 p 的一条冲突链**，不是全表 ⇒ 摊还 O(1)、无全表 rehash。两链都非空才 `hash_buckets++`（该计数只用于优化器 `rec_per_key` 估算） |
| ⑥ 插入新键 | `hp_mask(hash1, blength, records+1)` | `pos == empty` → 直接占空槽；否则把原链头复制到 `empty` 保住数据，再算原链头在新尺寸下应在哪：同桶则头插，跨桶则用 `hp_movelink()` 修复前驱链指针 |
| ⑦ 唯一键检测 | `HA_NOSAME` 且 `pos == gpos`，沿 `empty` 链比 `hash1 == pos->hash && !hp_rec_key_cmp(...)` | **检测在插入之后**：文件头注释明写 "The record was still added and the caller must call hp_delete_key for it" ⇒ 这是 `heap_write` 回滚逻辑差异的根源 |

`hp_mask()` 的两种 blength 语义：先用 `hash & (blength-1)`（mod 2^n），若结果 ≥ 当前数组大小 `maxlength`（桶还没被分裂出来），回退到 `hash & (blength/2 - 1)`（mod 2^(n-1)）。这就是"一次只分裂一个桶"的数学保证。

**复杂度**：单索引插入平均 `O(1)`（分裂只扫 1 个桶，期望链长 ≤ 2，因 `blength ∈ [N+1, 2N]`）；最坏 `O(N)`——所有键哈希到同一链时分裂循环、重复检测、`hp_movelink` 都是 O(N)。`hp_find_hash` 由 `hp_find_block` 实现，硬上界 `HP_MAX_LEVELS = 4` 层；`hp_find_free_hash` 每 `records_in_block` 次才扩一次块，摊还 O(1)。

### 4.7 `heap_write()` 完整实现与回滚差异

> **这段在做什么**：先取槽 → 逐个索引写键 → 成功后才 memcpy 行 → 更新计数与游标；任一键失败则逆序回滚所有已写索引，并把槽挂回 `del_link`。

```cpp
/* storage/heap/hp_write.cc */
int heap_write(HP_INFO *info, const uchar *record) {
  HP_KEYDEF *keydef, *end;
  uchar *pos;
  HP_SHARE *share = info->s;
  DBUG_TRACE;
#ifndef NDEBUG
  if (info->mode & O_RDONLY) { set_my_errno(EACCES); return EACCES; }
#endif
  if (!(pos = next_free_record_pos(share))) return my_errno();
  share->changed = 1;

  for (keydef = share->keydef, end = keydef + share->keys; keydef < end;
       keydef++) {
    if ((*keydef->write_key)(info, keydef, record, pos)) goto err;
  }

  memcpy(pos, record, (size_t)share->reclength);
  pos[share->reclength] = 1; /* Mark record as not deleted */
  if (++share->records == share->blength) share->blength += share->blength;
  info->current_ptr = pos;
  info->current_hash_ptr = nullptr;
  info->update |= HA_STATE_AKTIV;
  if (share->auto_key) heap_update_auto_increment(info, record);
  return 0;

err:
  if (my_errno() == HA_ERR_FOUND_DUPP_KEY)
    DBUG_PRINT("info", ("Duplicate key: %d", (int)(keydef - share->keydef)));
  info->errkey = (int)(keydef - share->keydef);
  /*
    We don't need to delete non-inserted key from rb-tree.  Also, if
    we got ENOMEM, the key wasn't inserted, so don't try to delete it
    either.  Otherwise for HASH index on HA_ERR_FOUND_DUPP_KEY the key
    was inserted and we have to delete it.
  */
  if (keydef->algorithm == HA_KEY_ALG_BTREE || my_errno() == ENOMEM) {
    keydef--;
  }
  while (keydef >= share->keydef) {
    if ((*keydef->delete_key)(info, keydef, record, pos, 0)) break;
    keydef--;
  }
  share->deleted++;
  *((uchar **)pos) = share->del_link;
  share->del_link = pos;
  pos[share->reclength] = 0; /* Record deleted */
  return my_errno();
}
```

**关键不变量**：失败时 `keydef` 恰好停在**失败的索引**上。回滚循环从这里逆序走到 `keydef[0]`，`flag=0` 表示不修正 `current_ptr`；若某次 delete 返回非 0 直接 `break`，**尽力而为且不覆盖原错误码**。最后把刚取到的 `pos` 挂回 `del_link` 链头、`deleted++`，与 `next_free_record_pos()` 的 `deleted--` 精确配对，保证槽位不泄漏。

**为什么 HASH 与 BTREE 回滚不同**（源码注释原文即答案）：

| 索引 | 重复键时状态 | `keydef--`？ |
|---|---|---|
| BTREE | `tree_insert` 带 `TREE_NO_DUPS`，遇重复**直接返回 nullptr 且不插入**（`hp_rb_write_key` 里 `old_allocated` 只在成功后才累加 `index_length`） | **是**（该键没插入，从下一个开始回滚） |
| HASH | `hp_write_key` 已完成 `set_hash_key`、可能已 `hash_buckets++`、甚至完成桶分裂与 `hp_movelink` 改链，是**"部分提交"**状态 | **否**（必须从当前 `keydef` 开始 `delete_key` 才能撤销副作用） |
| 任意 + ENOMEM | 键未插入 | **是** |

⇒ 这是 MEMORY 引擎里最容易写错的回滚点，也是 `hp_write_key` 文件头那句 "The record was still added and the caller must call hp_delete_key for it" 的落点。

### 4.8 `hp_delete_key()` 完整实现：末尾回填与前驱链修复

> **这段在做什么**：从冲突链摘除目标 → 把数组**最后一个** `HASH_INFO` 搬到空出来的槽（维持"数组 `[0, records)` 无空洞"不变量）→ 用 `hp_movelink()` 修复所有指向被搬节点的 `next_key` → 必要时合并桶。

```cpp
/* storage/heap/hp_delete.cc —— 文件头 SYNOPSIS */
/*
  Remove one key from hash-table
  SYNPOSIS
    info      Hash handler
    keyinfo   key definition of key that we want to delete
    record    row data to be deleted
    recpos    Pointer to heap record in memory
    flag      Is set if we want to correct info->current_ptr
  RETURN
    0      Ok
    other  Error code
*/
int hp_delete_key(HP_INFO *info, HP_KEYDEF *keyinfo, const uchar *record,
                  uchar *recpos, int flag) {
  ulong blength, pos2, pos_hashnr, lastpos_hashnr, key_pos;
  HASH_INFO *lastpos, *gpos, *pos, *pos3, *empty, *last_ptr;
  HP_SHARE *share = info->s;

  blength = share->blength;
  if (share->records + 1 == blength) blength += blength;
  lastpos = hp_find_hash(&keyinfo->block, share->records);
  last_ptr = nullptr;

  /* Search after record with key */
  key_pos =
      hp_mask(hp_rec_hashnr(keyinfo, record), blength, share->records + 1);
  pos = hp_find_hash(&keyinfo->block, key_pos);
  gpos = pos3 = nullptr;
  while (pos->ptr_to_rec != recpos) {
    if (flag && !hp_rec_key_cmp(keyinfo, record, pos->ptr_to_rec))
      last_ptr = pos; /* Previous same key */
    gpos = pos;
    if (!(pos = pos->next_key)) {
      set_my_errno(HA_ERR_CRASHED);
      return HA_ERR_CRASHED; /* This shouldn't happen */
    }
  }

  /* Remove link to record */
  if (flag) {
    /* Save for heap_rnext/heap_rprev */
    info->current_hash_ptr = last_ptr;
    info->current_ptr = last_ptr ? last_ptr->ptr_to_rec : nullptr;
  }
  empty = pos;
  if (gpos)
    gpos->next_key = pos->next_key; /* unlink current ptr */
  else if (pos->next_key) {
    empty = pos->next_key;
    *pos = *empty;                  /* 桶首：后继整体上移 */
  } else
    keyinfo->hash_buckets--;        /* 桶变空 */

  if (empty == lastpos) /* deleted last hash key */
    return 0;

  /* Move the last key (lastpos) */
  lastpos_hashnr = lastpos->hash;
  /* pos is where lastpos should be */
  pos = hp_find_hash(&keyinfo->block,
                     hp_mask(lastpos_hashnr, share->blength, share->records));
  if (pos == empty) {              /* Move to empty position. */
    empty[0] = lastpos[0];
    return 0;
  }
  pos_hashnr = pos->hash;
  /* pos3 is where the pos should be */
  pos3 = hp_find_hash(&keyinfo->block,
                      hp_mask(pos_hashnr, share->blength, share->records));
  if (pos != pos3) {               /* pos is on wrong posit */
    empty[0] = pos[0];             /* Save it here */
    pos[0] = lastpos[0];           /* This should be here */
    hp_movelink(pos, pos3, empty); /* Fix link to pos */
    return 0;
  }
  pos2 = hp_mask(lastpos_hashnr, blength, share->records + 1);
  if (pos2 == hp_mask(pos_hashnr, blength,
                      share->records + 1)) { /* Identical key-positions */
    if (pos2 != share->records) {
      empty[0] = lastpos[0];
      hp_movelink(lastpos, pos, empty);
      return 0;
    }
    pos3 = pos; /* Link pos->next after lastpos */
    /* One of elements from the bucket we're scanning is moved to the
       beginning of the list. Reset search since this element may not have
       been processed yet. */
    if (flag && pos2 == key_pos) {
      info->current_ptr = nullptr;
      info->current_hash_ptr = nullptr;
    }
  } else {
    pos3 = nullptr; /* Different positions merge */
    keyinfo->hash_buckets--;
  }
  empty[0] = lastpos[0];
  hp_movelink(pos3, empty, pos->next_key);
  pos->next_key = empty;
  return 0;
}
```

**三个必须读懂的点**：

1. **两个 `blength` 并存**。`heap_delete()` 在调任何 `delete_key` **之前**就执行了 `--records` 与可能的 `blength >>= 1`，所以进入本函数时 `share->records` 已是删除后的值 N-1，而索引数组里仍有 N 个有效 `HASH_INFO`（`lastpos = hp_find_hash(block, share->records)` 精确指向末尾槽）。但**定位桶必须用删除前的 blength**——那才是这些节点当初放入时的映射。所以 `if (records + 1 == blength) blength += blength;` 把可能被减半的 blength 还原；`key_pos` 与同桶判断用这个"旧 blength"，而计算 `lastpos` 在新尺寸下应去哪里用 `share->blength`（新值）。
2. **末尾回填是硬约束**。删掉中间任意节点后必须把末尾节点搬来填空，否则 `hp_find_hash` / `hp_find_free_hash` / 分裂逻辑都会读到空洞或越界。
3. **为什么必须 `hp_movelink()`**。`HASH_INFO` 是数组元素、无重定位能力，链上其他节点用 `next_key` **直接指向它的地址**。裸 `empty[0] = lastpos[0]` 会让前驱继续指向已废弃的 `lastpos`。所以函数按 `lastpos` 在新尺寸下的归属分三种情况，每种配一次 `hp_movelink()` 把"原本指向旧地址"的前驱改指向新家：

```cpp
/* storage/heap/hp_hash.cc —— hp_movelink() */
void hp_movelink(HASH_INFO *pos, HASH_INFO *next_link, HASH_INFO *newlink) {
  HASH_INFO *old_ptr;
  do {
    old_ptr = pos->next_key;
    if (old_ptr == next_link) {
      pos->next_key = newlink;
      return;
    }
    pos = old_ptr;
  } while (pos && pos != next_link);
  /* 未找到则不动（调用方保证一致性） */
}
```

链走到 `nullptr` 仍没找到目标 → `HA_ERR_CRASHED`（"This shouldn't happen"），是索引一致性断言。

### 4.9 `heap_delete()` / `heap_update()` 完整实现

```cpp
/* storage/heap/hp_delete.cc */
int heap_delete(HP_INFO *info, const uchar *record) {
  test_active(info);
  if (info->opt_flag & READ_CHECK_USED && hp_rectest(info, record))
    return my_errno(); /* Record changed */
  share->changed = 1;
  if (--(share->records) < share->blength >> 1) share->blength >>= 1;
  pos = info->current_ptr;
  for (keydef = share->keydef, end = keydef + share->keys; keydef < end; keydef++)
    if ((*keydef->delete_key)(info, keydef, record, pos, keydef == p_lastinx))
      goto err;
  info->update = HA_STATE_DELETED;
  *((uchar **)pos) = share->del_link;
  share->del_link = pos;
  pos[share->reclength] = 0; /* Record deleted */
  share->deleted++;
  info->current_hash_ptr = nullptr;
  return 0;
err:
  if (++(share->records) == share->blength) share->blength += share->blength;
  return my_errno();
}
```

`keydef == p_lastinx` 那个 `flag` 参数只给"当前扫描正在用的索引"传 1，让 `hp_delete_key()` 顺手修正 `current_ptr` / `current_hash_ptr`，保证 `heap_rnext/heap_rprev` 在删除当前行后还能继续迭代。

```cpp
/* storage/heap/hp_update.cc */
int heap_update(HP_INFO *info, const uchar *old, const uchar *newdata) {
  ...
  if (--(share->records) < share->blength >> 1) share->blength >>= 1;
  for (keydef = share->keydef, end = keydef + share->keys; keydef < end; keydef++)
    if ((*keydef->delete_key)(info, keydef, old, pos, 0)) goto err;
  ...
  for (keydef = share->keydef, end = keydef + share->keys; keydef < end; keydef++)
    if ((*keydef->write_key)(info, keydef, newdata, pos)) goto err;
  memcpy(pos, newdata, (size_t)share->reclength);
  ...
  if (++share->records == share->blength) share->blength += share->blength;
  ...
err:
  /* 逐个反向 delete_key 回滚已写的新键，再把旧键写回 */
}
```

⇒ **UPDATE = 删所有旧键 + 写所有新键 + memcpy 新行**，任一步失败都要反向回滚。这就是手册 M6「HASH 索引键重复度高时，影响键值的 UPDATE 与所有 DELETE 显著变慢」的源码原因：删旧键要沿冲突链找目标，写新键要做分裂，重复度越高链越长。

### 4.10 `heap_delete_table()` / `hp_free()` 与 `open_count` 生命周期

```cpp
/* storage/heap/hp_create.cc */
static inline void heap_try_free(HP_SHARE *share) {
  if (share->open_count == 0) hp_free(share);
  else share->delete_on_close = true;
}
int heap_delete_table(const char *name) {
  ...
  if (!(share = hp_find_named_heap(name))) { set_my_errno(ENOENT); return my_errno(); }
  ...
  heap_try_free(share);
  return 0;
}
void heap_drop_table(HP_INFO *info) { ... heap_try_free(info->s); ... }

void hp_free(HP_SHARE *share) {
  bool not_internal_table = (share->open_list.data != nullptr);
  if (not_internal_table)
    heap_share_list = list_delete(heap_share_list, &share->open_list);
  hp_clear(share); /* Remove blocks from memory */      ← 唯一释放数据块的地方
  if (not_internal_table) thr_lock_delete(&share->lock);
  my_free(share->name);
  my_free(share);
}
```

`open_count` 归零才立即 `hp_free`；否则置 `delete_on_close=true`，由最后一个 `heap_close()` 兜底。**这解释了"关表不一定释放数据"**：`heap_close()` 只减 `open_count`，只有 `delete_on_close` 且归零时才走 `hp_free()` → `hp_clear()` → `hp_free_level()` 递归 `my_free` 全部数据块。

### 4.11 复杂度总表

设 `K = keys`、`N = records`、`L = 冲突链长`、`R = deleted`：

| 操作 | HASH 索引 | BTREE 索引 | 源码里导致最坏情况的机制 |
|---|---|---|---|
| 插入 | 平均 `O(K)`，最坏 `O(K·N)` | 平均 `O(K·log N)`，最坏 `O(K·log N)` | HASH 全键同链时 `hp_write_key` 的分裂循环 + 重复检测 + `hp_movelink` 都 O(N) |
| 等值查找 | 平均 `O(1)`，最坏 `O(L)` | `O(log N)` | 只沿一条 `next_key` 链；`hp_search` 还会重算链首 hash 校验"坏链" |
| 范围 / 排序 | **不支持**（`HA_ONLY_WHOLE_INDEX`） | `O(log N + 结果数)` | BTREE 走 `tree_search_edge/tree_search_next` |
| 删除 | 平均 `O(K)`，最坏 `O(K·N)` | `O(K·log N)` | `hp_delete_key` 的末尾回填 + `hp_movelink` 沿链找前驱 |
| 全表扫描 | `O(N + R)` | 同左 | 扫描边界是 `records + deleted`，靠删除标记跳过 ⇒ **删得越多扫得越慢** |
| `DELETE ALL` | `O(块数)`（`hp_clear` 整块释放） | 同左 | 不逐行调 `heap_delete`，`deleted` 不增长 |
| `TRUNCATE` | DROP+CREATE（`HTON_CAN_RECREATE`） | 同左 | SQL 层重建，旧 share `hp_free` |
| `position()` / `rnd_pos()` | `O(1)` | `O(1)` | `HP_HEAP_POSITION{ptr, record_no}` 直接还原 |
| 块地址换算 | `O(HP_MAX_LEVELS) = O(1)` | — | 最多 5 层 128 路 `HP_PTRS` 树 |

**三条对内核研发者的结论**：

1. **`del_link` 复用很优雅，但把"删除成本"转移给了扫描**：`deleted` 只增不减（除非整表清理），`records + deleted` 是扫描上界，且已删槽仍要逐个检查删除标记。高删改负载下会同时出现"内存不降"与"扫描变慢"。
2. **HASH 索引的性能对键分布极度敏感**：平均 O(1) 建立在 `blength ∈ [N+1, 2N]` 带来的期望链长 ≤ 2 上；一旦大量重复键或恶意碰撞，插入/删除/查找一起退化到 O(N)，且 `heap_write` 失败回滚还要再扫一遍链。
3. **索引写在前、行数据写在后**是 MEMORY 的原子性设计：任一键失败，行数据尚未 memcpy，只需回滚索引 + 把槽挂回 `del_link`。而 "HASH 重复键时键已插入" 这个例外，靠 `keydef--` 的条件跳转精确处理——这是全引擎最需要小心的一段控制流。

### 5.2 扫描：跳过已删除槽

```cpp
/* storage/heap/hp_scan.cc —— heap_scan() 核心 */
  ...
  while (info->current_record < share->records + share->deleted) {
    if (++info->current_record >= info->next_block) { /* 换块 */ ... }
    else info->current_ptr += share->block.recbuffer;  // 定长步长，O(1)
    if (!info->current_ptr[share->reclength]) {        // 已删槽
      ... return HA_ERR_RECORD_DELETED;                // 交给上层 continue
    }
    ...
    return 0;
  }
  return my_errno() = HA_ERR_END_OF_FILE;
```

扫描族的完整清单：`heap_scan_init()` / `heap_scan()` / `heap_rfirst()` / `heap_rlast()` / `heap_rnext()` / `heap_rprev()` / `heap_rsame()` / `heap_rrnd()` / `heap_rkey()`。所有顺序扫描都靠 `current_ptr += recbuffer` 的定长步进，这是定长行设计最直接的收益。

`HP_INFO` 状态字段在扫描/更新里的作用：

| 字段 | 语义 |
|---|---|
| `current_ptr` | 当前记录槽裸地址；`heap_write` 设为新插入槽，`heap_scan` 用 `+= recbuffer` 步进 |
| `current_hash_ptr` | 当前 `HASH_INFO*`；`heap_rrnd` 把它置空（"Can't use read_next"）；`hp_delete_key` 在删当前索引项时修正为前一同 key 节点 |
| `current_record` / `next_block` | 顺序扫描序号与当前块边界；`heap_open_from_share` 初始化为 `~0L` |
| `lastinx` / `errkey` | 上次使用的索引号、失败键号；`heap_delete` 用它通知 `delete_key` 修正游标 |
| `update` | `HA_STATE_AKTIV` / `HA_STATE_DELETED` / `HA_STATE_PREV_FOUND\|NEXT_FOUND`；`test_active(info)` 宏无 AKTIV 时返回 `HA_ERR_NO_ACTIVE_RECORD` |
| `lastkey` / `recbuf` / `lastkey_len` / `parents` / `last_pos` | rkey / rb-tree 遍历缓冲，从 `HP_INFO` 尾部 `2 * max_key_length` 字节切分 |
| `opt_flag` | `READ_CHECK_USED`（debug 下启用 `_rectest.cc` 的 `hp_rectest` 变更检测） |

`heap_rrnd()` 与 `position()` 都围绕 `current_ptr` 的**裸地址**工作，真实载体是 `include/heap.h` 的：

```cpp
typedef uchar *HEAP_PTR;
struct HP_HEAP_POSITION {
  HEAP_PTR ptr{nullptr};        // 记录槽裸地址
  ulong record_no{0};           // 全表扫描序号，用于恢复 current_record / next_block
};
extern int heap_rrnd(HP_INFO *info, uchar *buf, HP_HEAP_POSITION *pos);
```

`heap_position()` 把 `ptr` 与 `record_no` 一起写进 `handler::ref`，`heap_rrnd()` 再据此同时恢复 `current_ptr` 与扫描序号——**比 TempTable 的 8 字节 `Storage::Element*` 多带了一个序号**。两者都是进程内地址，与 InnoDB 的 6 字节逻辑 PK 不同，所以降级到 InnoDB 时不能直接"恢复位置"。

`mysql_declare_plugin(heap)` 用的描述符类型是 `st_mysql_storage_engine`（与 TempTable 的 `plugin.cc` 同构），但 MEMORY 是内置 legacy 引擎，其 `init()` 在 `ha_heap.cc` 而非独立 `plugin.cc`。

### 5.3 索引能力矩阵

```cpp
/* storage/heap/ha_heap.h */
  ulong index_flags(uint inx, uint part, bool all_parts) const override {
    return ((table->key_info[inx].algorithm == HA_KEY_ALG_BTREE)
                ? HA_READ_NEXT | HA_READ_PREV | HA_READ_ORDER | HA_READ_RANGE
                : HA_ONLY_WHOLE_INDEX | HA_READ_NEXT_...) ...;
  }
```

要点：

- **HASH**：`HA_ONLY_WHOLE_INDEX`——只支持**全键等值**，不支持范围、`ORDER BY` 优化、前缀查找
- **BTREE**：`HA_READ_NEXT | HA_READ_PREV | HA_READ_ORDER | HA_READ_RANGE`——范围与排序
- `get_default_index_algorithm()` 返回 `HA_KEY_ALG_HASH`，`is_index_algorithm_supported()` 只认 HASH/BTREE
- 官方手册点名："A common performance issue is using the default hash indexes in workloads where B-tree indexes are more efficient"；且 HASH 索引键重复度高时，**影响键值的 UPDATE 与所有 DELETE 显著变慢**（要沿冲突链找目标）
- 8.0.26 还因 PFS 不支持 hash 索引，从 Performance Schema thread pool 表定义里移除了 `USING HASH`（Bug#32194617）

**调用栈（等值查找，HASH 路径）**：

```
handler::ha_index_read_map(buf, key, keypart_map, find_flag)      sql/handler.cc
  → ha_heap::index_read_map()                                     storage/heap/ha_heap.cc
    → heap_rkey(info, inx, key, keypart_map, find_flag)           hp_rkey.cc
      → hp_search(info, keyinfo, key, nextflag)                    hp_hash.cc
        → hp_hashnr(keyinfo, key) → hp_mask(hash, blength, records) → hp_find_hash()
        → 沿 HASH_INFO::next_key 冲突链逐节点 hp_key_cmp()
      → info->current_ptr / current_hash_ptr 落位
  → ha_heap::rnd_pos 或直接由调用方读 table->record[0]
```

**调用栈（全表扫描）**：

```
handler::ha_rnd_next(buf)
  → ha_heap::rnd_next() → heap_scan(info, buf)                    hp_scan.cc
     → current_ptr += recbuffer（定长步进）
     → 若 pos[reclength] == 0 → HA_ERR_RECORD_DELETED（上层跳过）
     → 否则 memcpy(table->record[0], pos, reclength)
```

---

## 六、ha_heap 契约与 server 交互

### 6.1 引擎注册

```cpp
/* storage/heap/ha_heap.cc */
heap_hton->state = SHOW_OPTION_YES;
heap_hton->db_type = DB_TYPE_HEAP;
heap_hton->create = heap_create_handler;
heap_hton->panic  = heap_panic;
heap_hton->flags  = HTON_CAN_RECREATE;      // 唯一 hton flag
...
return new (mem_root) ha_heap(hton, table);
```

`HTON_CAN_RECREATE` 是唯一标志位——它让 `TRUNCATE` 走 SQL 层的 DROP+CREATE 重建分支（见 3.4）。对比 TempTable 的 `HTON_ALTER_NOT_SUPPORTED | HTON_CAN_RECREATE | HTON_HIDDEN | HTON_NOT_USER_SELECTABLE | HTON_NO_PARTITION | HTON_NO_BINLOG_ROW_OPT | HTON_SUPPORTS_EXTENDED_KEYS`：MEMORY **用户可直接 `CREATE TABLE ... ENGINE=MEMORY`**，TempTable 不行。

`DB_TYPE_HEAP → heap_hton` 的绑定在 `sql/handler.cc` 的 `ha_init_handlerton()` 里（`case DB_TYPE_HEAP: heap_hton = hton;`），全局定义在 `sql/mysqld.cc`。

### 6.2 `ha_heap` 方法清单：实做 / 空壳 / 继承

| 分类 | 方法 |
|---|---|
| **实做** | `create` / `open` / `close` / `write_row` / `update_row` / `delete_row` / `rnd_init` / `rnd_next` / `rnd_pos` / `position` / `index_read_map` / `index_read_last_map` / `index_read_idx_map` / `index_next` / `index_next_same` / `index_prev` / `index_first` / `index_last` / `info` / `delete_all_rows` / `enable_indexes` / `disable_indexes` / `store_lock` / `table_flags` / `index_flags` / `records_in_range` / `extra` / `check` / `analyze` / `repair`（部分转调 `heap_*`） |
| **空壳 / 死声明** | `external_lock`（空实现）；源码里还有几个声明了但既非 override 也无定义的死声明 |
| **未 override → 走 `handler` 基类** | `truncate`（基类返回 `HA_ERR_WRONG_COMMAND`，靠 `HTON_CAN_RECREATE` 绕过）、`start_stmt` / `reset` 等事务钩子 |

`handler::index_read()` 基类本身是返回 `HA_ERR_WRONG_COMMAND` 的桩，`ha_heap` 只覆写 `index_read_map` / `index_read_last_map` / `index_read_idx_map` 三个变体。

### 6.3 建表与开表

> **这段在做什么**：`heap_prepare_hp_create_info()` 把 server 的 `TABLE_SHARE` / `KEY` 信息和 `max_heap_table_size` 装配成 `HP_CREATE_INFO`，再调 `heap_create()`；`open()` 先按名字在全局 `heap_share_list` 找现成 share，找不到才新建。

```cpp
/* storage/heap/ha_heap.cc —— create() */
int ha_heap::create(const char *name, TABLE *, HA_CREATE_INFO *create_info,
                    dd::Table *) {
  ...
  if (heap_prepare_hp_create_info(table, internal_table, &hp_create_info))
    return HA_ERR_INTERNAL_ERROR;
  ...
  return heap_create(name, &hp_create_info, &internal_share, ...);
}

/* open() */
  if (!(file = heap_open(name, ...))) { /* 找不到就 heap_open_from_share / heap_create */ }
```

`heap_create()` 把 `HP_SHARE` 与 `keydef[]` 一次性分配并挂进全局 `heap_share_list`（`hp_create.cc`）；`heap_open()` 按名字线性查这个链表。`heap_close()` 只把 `open_count--`，**不清数据**——数据清理发生在 `heap_delete_table()` / `heap_drop_table()` → `heap_try_free()`（引用计数归零才 `hp_free()`）：

```cpp
static inline void heap_try_free(HP_SHARE *share) {
  if (share->open_count == 0) hp_free(share);
  else share->delete_on_close = true;
}
```

### 6.4 锁与事务

```cpp
/* ha_heap.cc */
THR_LOCK_DATA **ha_heap::store_lock(THD *, THR_LOCK_DATA **to,
                                    enum thr_lock_type lock_type) {
  if (lock_type != TL_IGNORE && file->lock.type == TL_UNLOCK)
    file->lock.type = lock_type;
  *to++ = &file->lock;
  return to;
}
int ha_heap::external_lock(THD *, int) { return 0; }   // 空实现
```

**表级锁**：`HP_SHARE::lock`（`THR_LOCK`）+ 每个 `HP_INFO::lock`（`THR_LOCK_DATA`）。没有行锁、没有事务：`table_flags()` 里含 `HA_NO_TRANSACTIONS`，`external_lock` 是空实现。这正是手册说的 "single-thread execution and table lock overhead" 瓶颈。

```cpp
/* ha_heap.h —— table_flags() 完整位集合 */
  return (HA_NO_TRANSACTIONS | HA_FAST_KEY_READ | HA_HAS_RECORDS |
          HA_STATS_RECORDS_IS_EXACT | HA_NO_AUTO_INCREMENT |
          HA_CAN_INDEX_BLOBS /* 无 */ ...);
```

实际 8.0.39 里 **没有 `HA_CAN_INDEX_BLOBS`**（对应 1.1 的"不支持 BLOB/TEXT"），也没有 `HA_CAN_GEOMETRY`；`HA_HAS_RECORDS` 表示 `records_in_range` 可用，`HA_STATS_RECORDS_IS_EXACT` 配合 `info()` 的精确 `stats.records`。

### 6.5 server 侧选引擎：三个判据

```cpp
/* sql/sql_tmp_table.cc —— use_tmp_disk_storage_engine() */
  ...
  if (mem_engine == TMP_TABLE_MEMORY && share->blob_fields) {
    /* MEMORY do not support BLOBs */
    return true;                       // ★ 含 BLOB → 直接上磁盘
  }
  if (force_disk_table || opt_initialize || thd->is_dd_system_thread()) ...
  if (big_tables && !(select_options & SELECT_SMALL_RESULT)) ...
```

```cpp
/* sql/sql_tmp_table.cc —— setup_tmp_table_handler()，选引擎 */
  switch (thd->variables.internal_tmp_mem_storage_engine) {
    case TMP_TABLE_MEMORY:    hton = heap_hton;      break;
    case TMP_TABLE_TEMPTABLE: hton = temptable_hton; break;
  }
```

```cpp
/* sql/sql_tmp_table.cc —— alloc_record_buffers()，server 侧唯一「取 min」点 */
  if (thd->variables.tmp_table_size == ~(ulonglong)0)  // No limit
    share->max_rows = ~(ha_rows)0;
  else
    share->max_rows = (ha_rows)(((share->db_type() == heap_hton)
                                     ? min(thd->variables.tmp_table_size,
                                           thd->variables.max_heap_table_size)
                                     : thd->variables.tmp_table_size) /
                                share->reclength);
```

三元表达式只有 `heap_hton` 分支取 min——**这就是 `max_heap_table_size` 对 TempTable 完全不生效的最终证据**。8.0.28 起 `tmp_table_size` 重新成为 TempTable 每表上限（WL#14647），见第八章。

`internal_tmp_mem_storage_engine` 只有 `MEMORY` / `TempTable` 两个取值，默认 `TMP_TABLE_TEMPTABLE`。

### 6.6 表满与上层降级

```cpp
/* ha_heap.cc —— write_row() */
int ha_heap::write_row(uchar *buf) {
  ...
  int error = heap_write(file, buf);
  return error ? error : 0;   // heap_write 内部 next_free_record_pos 设置 my_errno=135
}
```

`heap_write()` 里 `next_free_record_pos()` 返回 `nullptr` 时 `set_my_errno(HA_ERR_RECORD_FILE_FULL)`，一路原样回传到 server。**MEMORY 内部临时表**在 135 后被 `create_ondisk_from_heap()` 换成 InnoDB（见 [`07_temptable.md`](07_temptable.md) 的 135 语义），**显式 MEMORY 表**则直接把 135 → `ER_RECORD_FILE_FULL`(1114) 报给用户，不会自动转磁盘。

---

## 六·补 ★ 本机制里的工程实现技法

> 与 TempTable 的 C++ 取向正好成对照：MEMORY 是 MySQL 最老的 C 代码之一，所有的"多态""容器""内存管理"都是手写的。本章只答 **how**；"为什么是定长行 + 表锁 + 不持久"在第一章。

### 一、C 语言下的手工抽象（对应模板"高级语法技巧"）

| 技法 | 用在哪 | 为什么（收益） | 代价 / 反直觉处 |
|---|---|---|---|
| **函数指针式虚表** | `HP_KEYDEF::write_key` / `delete_key` / `get_key_length`，建表时按 `algorithm` 绑定 `hp_write_key` / `hp_rb_write_key` / `hp_delete_key` / `hp_rb_delete_key` | C 里实现"同一套 `heap_write` 循环同时服务 HASH 与 BTREE"，无需 switch | 函数签名必须完全一致，于是四个 length 函数（`hp_rb_key_length` / `_null_key_length` / `_var_key_length` / `_pack_key`）都得按场景特化；BTREE 侧靠 `heap_rb_param custom_arg` 这个 `void*` 透传比较参数 |
| **尾部拼接式一次分配** | `share->keydef = (HP_KEYDEF *)(share + 1)` | `HP_SHARE` 与 `keydef[]` 一次 `my_malloc` 得到，避免两次分配与二次释放 | 数组长度必须在分配前就知道；`hp_free()` 只需 `my_free(share)` 一次，但也意味着无法单独调整索引数量 |
| **定长槽数组 + 侵入式元数据** | 每槽 `[行数据 reclength][1 B 删除标记][对齐填充]`，删除标记靠硬编码下标 `pos[share->reclength]` 访问 | 行地址 = `base + pos * recbuffer`，O(1)、无偏移表 | 删除标记没有专用宏/字段，5 处代码各写一遍；`init_block` 里 `reclength+1` 与对齐公式的 `+sizeof(void*)-1` 形成"两层 +1"，极易误读 |
| **把记录前 8 字节复用为链指针** | `*((uchar **)pos) = share->del_link; share->del_link = pos;` | 删除 O(1)，无需额外的空闲链表节点内存 | 强制 `reclength >= sizeof(uchar*)`（源码注释："We have to store sometimes uchar* del_link in records"）；也意味着**已删槽的行数据被就地破坏**，任何还持有该行指针的游标都会读到垃圾，只能靠删除标记拦截 |
| **分层 128 路指针树代替动态数组** | `HP_PTRS{ uchar *blocks[128] }`，`HP_BLOCK::levels` 最多 5 层；`hp_find_block()` 按 `records_under_level` 逐层整除取余 | 扩容时不搬移已有行（`position()` 稳定），单次 `my_malloc` 同时造出中间节点 + 叶子数据区 | 释放时必须靠 `hp_free_level()` 的 `last_pos` 判断哪些节点属于同一分配单元、**只能 `my_free` 起始地址**——这正是"删除单行不 free、只有整表清理才 free"的底层原因 |
| **紧凑数组无空洞不变量** | `HASH_INFO` 数组下标 = 插入序号；`hp_delete_key()` 必须把**最后一个**节点搬到空槽 | `hp_find_hash` / `hp_find_free_hash` 都是纯下标运算，无空洞则无需空闲位图 | 搬移会改变节点地址，而冲突链用裸 `next_key` 指地址 ⇒ 必须 `hp_movelink()` 修复所有前驱，形成三种分支的复杂收尾 |
| **滚动空闲槽（rolling empty slot）** | `hp_write_key()` 分裂时始终维持恰好一个 `empty` 槽用于暂存被覆盖节点的 `(ptr_to_rec, hash)` | 原地重排整条冲突链，不需要临时分配 | 四个标志位 `LOWFIND/LOWUSED/HIGHFIND/HIGHUSED` + 四个游标专门用来跟踪"哪个槽现在空着"，是全引擎最难读的 150 行 |
| **`THR_LOCK` + `open_count` 手工引用计数** | `heap_close()` 只减 `open_count`，`delete_on_close` 且归零才 `hp_free()` | 多 handler 共享同一 `HP_SHARE` 时不提前释放 | 关表不一定释放数据；`heap_clear_keys(HP_INFO*)` 名不副实地调 `hp_clear(share)` **清整张表** |

**C / C++ 边界**：整套 `storage/heap` 是 C 风格（`uchar*`、`my_malloc`、`goto err`），但 8.0.39 已编成 C++——`HP_SHARE` 里出现 `LIST`、默认成员初始化、`std::max`、lambda（`mysys_priv::RetryOnEintr` 在别处）。**没有 RAII**：所有错误路径靠 `goto err` 手工回滚，所有析构靠 `hp_free()` 一处收口。

### 二、经典算法的实现落地

| 维度 | 教科书原型（Litwin 线性哈希，1980） | 本实现的落地 | 差异原因 / 代价 |
|---|---|---|---|
| **桶扩容** | 维护 level + split pointer `p`，每次插入只分裂桶 `p`，无全表 rehash | `first_index = records - blength/2` 即 `p`；`hp_mask(hash, blength, maxlength)` 里"n 位取模落在新桶之后则退回 n-1 位"即 split pointer 语义 | 完全一致；`blength` 全表共享（不是每索引一份），`records` 充当 `maxlength` |
| **溢出节点存放** | 通常用独立溢出区 | **复用桶数组里"没有记录应该落在这里"的槽位**，冲突链的后续节点就放在这些槽 | 省掉独立溢出区，数组始终紧凑；代价是 `hp_search()` 要校验链首 `hp_mask(hp_rec_hashnr(...)) == pos`，否则视为坏链 `break` |
| **一次分裂的代价** | 只扫桶 `p` 的链 | `while ((pos = pos->next_key))` 沿**单条链**走，按 `hash & halfbuff` 分 lower/upper | 平均 O(1)（期望链长 ≤ 2）；最坏 O(N)（全键同链时分裂循环 + 重复检测 + `hp_movelink` 都退化） |
| **唯一键检测** | 插入前查重 | **插入后**沿链比 `hash1 == pos->hash && !hp_rec_key_cmp(...)`；冲突时返回 `HA_ERR_FOUND_DUPP_KEY` 但**记录仍已插入** | 文件头注释直写 "The record was still added and the caller must call hp_delete_key for it"；导致 `heap_write` 的回滚对 HASH 与 BTREE 必须走不同分支（`keydef--` 只对 BTREE/ENOMEM）——全引擎最容易写错的控制流 |
| **删除后的收缩** | 与分裂对称，合并桶 | `hp_delete_key()` 末尾回填 + `hash_buckets--` 完成合并；`heap_delete()` 里 `if (--records < blength>>1) blength >>= 1` | 需要**两个 blength 并存**：定位桶用删除前的（这些节点当初放入时的映射），算末尾节点新归属用删除后的（`share->blength`） |
| **有序索引** | B+ 树 | `mysys/tree.cc` 的 TREE（红黑树），键尾附 `recpos` 指针，`keys_compare()` → `ha_key_cmp()` | 纯内存无页 IO；唯一键靠 `TREE_NO_DUPS` 让 `tree_insert` 直接返回 nullptr（**不插入**），与 HASH 的"已插入"形成对照 |
| **可增长定长数组** | 动态数组 `realloc` + 整体搬移 | `HP_PTRS` 分层树，容量 ×128 靠新增顶层根 | 避免搬移（搬移会使 `position()` 与索引里的 `ptr_to_rec` 全部失效）；代价是地址换算要逐层整除取余，最多 5 层 |

### 三、复杂体系与设计模式的代码结构

| 模式 / 体系 | 代码落点 | 结构说明 |
|---|---|---|
| **Share / Handle 分离** | `HP_SHARE`（全表共享：数据块树、索引、锁、计数）/ `HP_INFO`（每 handler：游标、key 缓冲、TREE parents） | 多 handler 打开同一张 MEMORY 表时按名查全局 `heap_share_list` 复用 share；`open_count` 管生命周期。这是 handler 层"表共享、游标私有"的 C 版实现 |
| **Strategy（函数指针版）** | `HP_KEYDEF::write_key` / `delete_key` 在 `heap_create()` 里绑定 | 与 TempTable 的模板派生类形成直接对照：同一意图（HASH vs BTREE 分派），C 用函数指针、C++ 用继承 + 虚函数 |
| **对象池 / 空闲链** | `HP_SHARE::del_link` | 与 TempTable 的 `ELEMENT_DELETED` 位对照：一个把槽挂链并破坏原数据，一个只置标志位保留页——两者都不归还内存，但 MEMORY 的链会**覆盖行字节** |
| **Adapter（接 server 类型系统）** | `HA_KEYSEG[]` ← `KEY_PART_INFO[]` 转换；`hp_hashnr` / `hp_rec_hashnr` / `hp_key_cmp` / `hp_rec_key_cmp` 四个函数 | 两个 hash 函数（key buffer vs record）必须对同一逻辑键产生相同 `nr`，差异只在"数据从哪来"；这是整套 HASH 索引正确性的隐含契约 |
| **统计与优化的桥** | `HP_KEYDEF::hash_buckets` | 只是给 `ha_heap::records_in_range()` 算 `rec_per_key` 的统计字段，`_check.cc` 在 debug 下用 `hp_mask` 枚举桶数校验它——不是运行时必需的元数据 |
| **无 RAII 的事务式回滚** | `heap_write` 的 `err:` 标签、`heap_delete`/`heap_update` 的 `goto err` | 先写索引后写行数据，任一键失败逆序 `delete_key` 回滚 + 槽挂回 `del_link`；"尽力而为"回滚中若某次 delete 失败直接 `break` 且**不覆盖原错误码** |

> 与 TempTable 的横向结论：**同一个工程问题（"一张纯内存表怎么存行、怎么建索引、怎么在容量变化时保持稳定地址"），1990 年代的答案是手写函数指针 + 分层指针树 + 线性哈希，2010 年代的答案是 STL 容器 + 模板策略 + 分页 deque**。两者都不搬移已分配的行，都把元数据侵入到数据区里；差别在于 MEMORY 用算法复杂度省内存，TempTable 用标准容器省实现复杂度。完整对照见 [`07_engine_comparison.md`](07_engine_comparison.md)。

---

## 七、完整调用栈与对象生命周期

### 7.1 两条建表路径

```
【显式 CREATE TABLE ... ENGINE=MEMORY】
sql/sql_table.cc mysql_create_table / rea_create_base_table
  → ha_create_table() → ha_heap::create(name, table, create_info, dd::Table*)
    → heap_prepare_hp_create_info()      ha_heap.cc：装配 HP_CREATE_INFO
         max_table_size ← thd->variables.max_heap_table_size
         max_records    ← max_table_size / mem_per_row
         keydef[]       ← TABLE_SHARE::key_info[]（HA_KEYSEG 转换）
    → heap_create(name, &ci, &share)     hp_create.cc
         reclength = max(用户行长, sizeof(uchar*))
         my_malloc(sizeof(HP_SHARE) + keys*sizeof(HP_KEYDEF))  ← 一次性分配
         init_block(&share->block, reclength+1, ...)            ← 数据块参数
         for each key: HASH → init_block(sizeof(HASH_INFO)) + 绑定 hp_write_key/hp_delete_key
                       BTREE → init_tree() + 绑定 hp_rb_write_key/hp_rb_delete_key
         挂入全局 heap_share_list
  → ha_heap::open() → heap_open(name) 按名查 share → heap_open_from_share()

【内部临时表】
sql/sql_tmp_table.cc create_tmp_table()
  → make_tmp_tables_info / setup_tmp_table_handler()
       internal_tmp_mem_storage_engine=MEMORY → heap_hton
       use_tmp_disk_storage_engine(): 有 BLOB → 直接 innodb_hton
  → alloc_record_buffers(): share->max_rows = min(tmp_table_size, max_heap_table_size) / reclength
  → instantiate_tmp_table() → ha_heap::create() ...（同上）
```

### 7.2 写 / 读 / 删全链路

```
【写】handler::ha_write_row(buf)                         sql/handler.cc
  → ha_heap::write_row(buf) → heap_write(info, record)   hp_write.cc
      ├─ next_free_record_pos(share)
      │    ① del_link 非空 → 摘链头复用（不检查表满）
      │    ② 否则 records % records_in_block == 0 时
      │         records > max_records || data_length+index_length >= max_table_size
      │           → set_my_errno(HA_ERR_RECORD_FILE_FULL) 返回 nullptr
      │         hp_get_new_block(&block) → 一次 my_malloc(HP_PTRS*i + 叶子区)
      │    ③ 返回 last_blocks + block_pos*recbuffer
      ├─ for each keydef: (*keydef->write_key)(...)
      │    HASH  → hp_write_key(): hp_find_free_hash / 线性哈希分裂 / set_hash_key
      │            → 唯一键冲突时 hp_rec_key_cmp 后返回 HA_ERR_FOUND_DUPP_KEY
      │    BTREE → hp_rb_write_key(): hp_rb_make_key → tree_insert
      ├─ memcpy(pos, record, reclength); pos[reclength] = 1
      ├─ if (++records == blength) blength += blength
      └─ current_ptr = pos; update |= HA_STATE_AKTIV
  失败回滚：for each keydef → (*delete_key)()；槽挂 del_link；pos[reclength]=0

【读·全表扫描】handler::ha_rnd_next() → ha_heap::rnd_next() → heap_scan()
  → current_ptr += recbuffer（定长步进，O(1)）
  → pos[reclength]==0 → HA_ERR_RECORD_DELETED（上层跳过）
  → memcpy(table->record[0], pos, reclength)
  终止边界 = records + deleted

【读·HASH 等值】handler::ha_index_read_map()
  → ha_heap::index_read_map() → heap_rkey() → hp_search()
      hp_hashnr(keyinfo, key) → hp_mask(hash, blength, records) → hp_find_hash()
      → 沿 HASH_INFO::next_key 逐节点 hp_key_cmp()（先比缓存 hash 再比全键）
      → current_ptr / current_hash_ptr 落位

【读·BTREE 范围】heap_rkey() → hp_rb_* / tree_search_key() / tree_search_edge()
  → keys_compare() → ha_key_cmp()（HA_KEYSEG 逐段，含 NULL / collation）

【删】ha_heap::delete_row() → heap_delete()
  → for each keydef: (*delete_key)()（HASH 摘链+末尾回填 / TREE tree_delete）
  → *((uchar**)pos) = del_link; del_link = pos; pos[reclength]=0; deleted++
  → if (--records < blength>>1) blength >>= 1
  ★ 不 my_free、不搬移任何行
```

### 7.2.1 生命周期辅助函数、`extra` 与自增

`hp_open.cc` / `hp_close.cc` / `hp_rename.cc` / `hp_info.cc` / `_check.cc` 里的辅助函数清单（这些名字在旧资料里常被写错）：

| 函数 | 文件 | 作用 |
|---|---|---|
| `heap_find()` / `hp_find_named_heap()` | `hp_open.cc` | 在全局 `heap_share_list` 按表名线性查找 `HP_SHARE`；后者返回带引用计数的句柄 |
| `heap_open_from_share_and_register()` / `heap_release_share()` | `hp_open.cc` | 从已有 share 造 `HP_INFO` 并挂 `heap_open_list`；`open_count--` 时按需触发 `heap_try_free()` |
| `heap_rename()` / `ha_heap::rename_table()` | `hp_rename.cc` / `ha_heap.cc` | 只改 `share->name` 指针，不动数据 |
| `heap_info()` / `heap_position()` | `hp_info.cc` | 填 `HEAPINFO`（records/deleted/data_length/index_length/max_records/...）；把 `current_ptr` 写进 `ref` |
| `heap_extra()` / `heap_extra_keyflag()` / `heap_reset()` | `hp_extra.cc` | `HA_EXTRA_RESET_STATE` 只重置游标；`READCHECK` 开关；`CHANGE_KEY_TO_UNIQUE/DUP` 翻转所有 `keydef[].flag` 的 `HA_NOSAME` 位 |
| `heap_indexes_are_disabled()` / `ha_heap::indexes_are_disabled()` | `hp_clear.cc` / `ha_heap.cc` | 返回 `currently_disabled_keys` 是否等于 `keys` |
| `ha_heap::table_type()` | `ha_heap.cc` | 返回 `"MEMORY"` |
| `ha_heap::update_create_info()` / `check_if_incompatible_data()` | `ha_heap.cc` | 前者把 `max_records`/`min_records` 写回 `HA_CREATE_INFO` 供 `SHOW CREATE TABLE`；后者判断能否就地 `ALTER` |

**自增**：`get_auto_increment()` / `update_auto_increment()` 由 `handler` 基类提供，`ha_heap` 把值存在 `HP_SHARE::auto_increment`（`auto_key` / `auto_key_type` 记录哪个索引是自增键）。`table_flags()` 里**没有** `HA_NO_AUTO_INCREMENT` 之外的特殊处理；MEMORY 表可以 `AUTO_INCREMENT`，但重启后计数器随整表数据一起丢失。

**调试校验**（`_check.cc`，仅 debug 构建）：`heap_check_heap()` → `check_one_key()` / `check_one_rb_key()` 逐个索引校验 `HASH_INFO` 链的 `hp_mask(hash, blength, records)` 是否落回本桶、`hash_buckets` 计数是否与枚举结果一致、删除标记与 `del_link` 链长是否自洽；`make_record()` 从槽还原行，`calc_check()` 算校验和，`endprog()` 打印诊断。这正是排查"`heap` 表损坏"类问题的入口。

**插件注册**（`ha_heap.cc`）：`mysql_declare_plugin(heap)` → `init_heap_psi_keys()` 注册 PFS key，`get_options()` 解析启动参数。与 TempTable 的 `plugin.cc` 不同，MEMORY 是**内置 legacy 引擎**，描述符里 `status variables` / `system variables` 由 server 侧 `sql/sys_vars.cc` 导出（`max_heap_table_size`）。

### 7.3 对象生命周期

```
进程启动
  → heap_init(hton): db_type=DB_TYPE_HEAP, flags=HTON_CAN_RECREATE,
                     create=heap_create_handler, panic=heap_panic
  → sql/handler.cc ha_init_handlerton(): case DB_TYPE_HEAP → heap_hton = hton

建表（显式或内部临时表）
  → ha_heap::create → heap_create → my_malloc(HP_SHARE + keydef[])
                    → init_block(...) → 挂 heap_share_list
  ★ 此时还没有分配任何数据块（lazy）

首次写入
  → next_free_record_pos → hp_get_new_block → my_malloc(HP_PTRS + 叶子区)
  → HASH 索引首次写 → hp_find_free_hash → 同样的 hp_get_new_block（索引块）

打开另一个 handler 访问同一张表
  → heap_open(name) 在 heap_share_list 线性查到同一 HP_SHARE
  → heap_open_from_share() 分配 HP_INFO（含 lastkey/recbuf/parents 缓冲）
  → open_count++

关闭 handler
  → heap_close(): open_count--；若 delete_on_close 且归零 → hp_free()
  ★ 只清游标/引用，不清数据

表销毁 / TRUNCATE
  → heap_delete_table / heap_drop_table → heap_try_free → hp_free()
      → hp_clear() → hp_free_level() 递归 my_free 全部数据块
                   → hp_clear_keys() 释放 HASH_INFO 块 / delete_tree
      → thr_lock_delete / my_free(share->name) / my_free(share)

进程关闭 / 崩溃
  → heap_panic(): 遍历 heap_share_list 全部 hp_free()
  ★ 数据在内存，进程一退全丢；只有 DD 里的表定义还在
```

---

## 八、历史问题与已知限制

> 本章是 MEMORY 引擎最值得内核研发者读的部分。所有条目都区分了【官方手册/源码一手】与【二手/未证实】，不编造 bug 号。

### 8.1 七类结构性已知问题（官方手册 18.3 / 10.4.4 一手）

| # | 问题 | 官方表述 / 症状 | 规避 |
|---|---|---|---|
| M1 | **定长行空间放大** | "MEMORY tables use a fixed-length row-storage format. Variable-length types such as VARCHAR are stored using a fixed length"；10.4.4 补充 VARCHAR/VARBINARY 补齐为 CHAR/BINARY。`VARCHAR(200)` 存 `'abcd'` 仍占 200 字节 | 换 TempTable（WL#8117 的立项动机正是这条） |
| M2 | **不支持 BLOB/TEXT** | "MEMORY tables cannot contain BLOB or TEXT columns"；8.0.13 前含 BLOB 的内部临时表直接落盘 | 8.0.13 起 TempTable 支持（WL#11452） |
| M3 | **表级锁并发瓶颈** | "MEMORY performance is constrained by contention resulting from single-thread execution and table lock overhead when processing updates"；"table locking ... can slow down concurrent usage ... from multiple sessions" | 官方直接建议改用 **NDB Cluster**；读多写少才适用 |
| M4 | **重启数据丢失 + 复制主备表为空** | server 关闭后所有行丢失，表本身仍在但**重启时为空**。复制章节：source 重启后**首次使用该表**会往 binlog 写 `DELETE`（**8.0.22 起改为 `TRUNCATE TABLE`**）通知 replica 清空；replica 重启同样写并向下游传递；官方承认"source 与 replica 的表可能不一致" | `init_file` 启动时 `INSERT ... SELECT` / `LOAD DATA` 从持久表预装载；不要把 MEMORY 当持久数据 |
| M5 | **DELETE 不释放内存** | "Deleted rows are put in a linked list and are reused when you insert new data"；"**Memory is not reclaimed if you delete individual rows**. Memory is reclaimed only when the entire table is deleted" | `DELETE`（无 WHERE，走 `delete_all_rows`→`hp_clear`）/ `TRUNCATE` / `DROP TABLE` / `ALTER TABLE ENGINE=MEMORY` 强制重建 |
| M6 | **HASH 索引局限** | 默认 HASH 用于"单值/唯一键查找"，范围/不等比较须 `USING BTREE`；官方点名 "A common performance issue is using the default hash indexes in workloads where B-tree indexes are more efficient"；HASH 键重复度高时，**影响键值的 UPDATE 与所有 DELETE 显著变慢**，慢化程度与重复度成正比 | 显式 `INDEX USING BTREE` |
| M7 | **两个 size 参数的历史混淆** | 内部临时表上限 = `min(tmp_table_size, max_heap_table_size)`，超限转磁盘；**显式 MEMORY 表只受 `max_heap_table_size` 且永不转磁盘**。默认值 16 MiB；`CREATE/ALTER/TRUNCATE` 时刻的值决定该表整个生命周期，重启后回落到全局值 | 显式表用 session 级 `max_heap_table_size`；内部临时表要同时看两个参数；8.0.28 起 TempTable 路径只认 `tmp_table_size` |

M5 的源码级解释见 3.2：`del_link` 把已删槽前 8 字节改成链指针，单个槽没有独立分配记录，**无法单独 `my_free`**。M6 的源码级解释见 4.2：HASH 侧 seg type 被归一成 `HA_KEYTYPE_BINARY`（无大小序），且同键要沿 `HASH_INFO::next_key` 线性找目标。

> ⚠️ 表述精度：官方 18.3 页面证实的是"HASH 仅适用于等值单值查找、范围/不等需 BTREE"；"只支持**全键**等值"这一精确措辞在该页面未出现。源码 `index_flags()` 的 `HA_ONLY_WHOLE_INDEX` 是**全键**要求的依据（见 5.3），两者可合并表述，但不要只引用手册。

### 8.2 有编号的历史 bug（区分可信度）

| Bug | 症状 | 可信度 |
|---|---|---|
| **Bug#27799513** | "POTENTIAL DOUBLE FREE OR CORRUPTION OF HEAP (HP_INFO)"：官方 commit 说明 "Server crashes due to memory overflow. Bytes for storing key length is wrongly set for HEAP tables"，修复为在 `heap_create()` 中正确设置 key length 字节数 | 【官方 commit 摘要，一手代码库但未抓全文】版本不明 |
| **Bug#55472** | `Assertion failed in heap_rfirst function of hp_rfirst.c on DELETE statement`（RQG 复现，debug build，约 2010） | 【仅搜索摘要】修复版本不明 |
| **Bug#55472** | 2010 年 5.5.6-m3 debug 版 `DELETE ... ORDER BY` 在 `hp_rfirst` 断言 / 非 debug 版崩溃。根因：Bug#36569 引入的 ORDER BY 索引优化**未跳过 HASH 等无序索引**；修复为 `test_if_order_by_key()` 跳过 unsorted indices | 【已核实一手】bugs.mysql.com/55472，Status Closed、记入 5.5.6 changelog；回归用例在本仓库 `mysql-test/t/heap_hash.test` |
| **Bug#48666** | `max_heap_table_size` **不被复制**：source 上调大后，replica 仍用旧值，导致 replica 报 `Table is full` | 【已核实】手册 19.5.1.21 / replication-features-memory；规避用 `replica_exec_mode=IDEMPOTENT`（但会掩盖其他错误） |
| **Bug#18233** | 组合 HASH 索引只返 1 行 | 本仓库 `mysql-test/t/heap.test` 回归用例 |
| **Bug#29527115 / Bug#24364448** | 组合 HASH 索引错误结果 / "hash indexes are not used to provide ordering" | 本仓库 `mysql-test/t/heap_hash.test` |
| Bug#32194617（8.0.26） | 因 PFS 不支持 hash 索引，从 Performance Schema thread pool 表定义中移除 `USING HASH` | 【核实，8.0.26 RN】与 MEMORY HASH 无直接关系，仅作索引能力边界旁证 |
| Bug#75690 / Percona #1713700 | `Assertion 'inited == INDEX' failed`，讨论者明确写 "**likely not upstream**" | 【二手/存疑】可能是 Percona 特有补丁问题，**不要当作 MySQL 官方 HEAP bug** |

**未找到一手出处的常见说法**（不采信、不编号）：「hash 索引分裂导致崩溃」「BTREE 索引损坏」类经典 HEAP bug，本次检索未找到可核实的具体 bug 号。

### 8.3 版本演进（与 TempTable 的对照）

| 版本 | 变化 | 编号 |
|---|---|---|
| **8.0.2**（2017-07-17 DMR） | **TempTable 取代 MEMORY 成为默认**，引入 `internal_tmp_mem_storage_engine`（默认 TempTable）、`temptable_max_ram`（默认 1 GiB）、PFS 双 key | 8.0.2 Release Notes 标注 WL#8117（此前知识库写的"8.0 起"不够精确，已核实） |
| 8.0.27 | 设置 **session** 级 `internal_tmp_mem_storage_engine` 需 `SESSION_VARIABLES_ADMIN` / `SYSTEM_VARIABLES_ADMIN` | 手册 10.4.4 |
| 8.0.13 | TempTable 支持 BLOB/TEXT/JSON/GEOMETRY，含 BLOB 的内部临时表不再必须落盘 | **WL#11452** |
| 8.0.16 | 磁盘侧固定 InnoDB，`internal_tmp_disk_storage_engine` 移除；`temptable_use_mmap` 引入 | 月报称 WL#11974（二手） |
| 8.0.22 | source 重启后清空 MEMORY 表的 binlog 事件从 `DELETE` 改为 `TRUNCATE TABLE` | 手册 19.5.1.21 |
| 8.0.23 | `temptable_max_mmap` 引入，官方理由："address the risk of memory mapped files using too much space in the temporary directory (tmpdir)" | 手册 10.4.4 |
| 8.0.26 | `temptable_use_mmap` 废弃；Bug#102468 / Bug#31091089 修复（见 [`07_temptable_engine.md`](07_temptable_engine.md) 历史章节） | **WL#14124** |
| 8.0.28 | **`tmp_table_size` 重新成为 TempTable 每表上限**："prevents individual queries from consuming an inordinate amount global TempTable resources" | **WL#14647** |

> **二手来源的编号错配**（实测发现）：淘宝月报 2019/09 正文写「**WL#11613** 对此做了修改：在内存中使用数组维护大字段」，但该文自己的参考列表写的是「WL#11452 Support for BLOBs / WL#11613 InnoDB: Reclaim disk space」。经 dev.mysql.com 核实，**BLOB 支持是 WL#11452，WL#11613 是 InnoDB 临时表空间回收**——按正文编号引用会错。

### 8.4 对内核研发者的五条教训

1. **结构性缺陷不该靠打补丁修。** 定长行、无 BLOB、表锁、DELETE 不回收、重启清空是同一个取舍的五面；8.0 的路线是 WL#8117（变长）→ WL#11452（BLOB）→ 8.0.16 磁盘侧固定 InnoDB，而 MEMORY 手册至今建议高并发/高可用场景换 NDB。判断"这是 bug 还是设计前提"决定要不要另起引擎。
2. **沿用旧变量名却改变语义，是最大的运维陷阱。** WL#8117 明文写 `tmp_table_size` / `max_heap_table_size` 对新引擎无效（还标注"待文档澄清"），导致 8.0～8.0.27 依 5.7 经验调参无效，直到 8.0.28 WL#14647 才恢复每表语义。新增执行路径时应显式拒绝或告警旧参数。
3. **进程内不持久的对象要与复制协议一起设计。** MEMORY 重启为空，靠 "首次使用时往 binlog 写 DELETE/TRUNCATE" 通知备库，官方仍承认主备可能不一致。任何"只在内存里"的表都要回答"重启后备库怎么办"。
4. **删除不回收的空闲链，在高删改负载下等价于内存泄漏。** `del_link` 复用很优雅，但 `data_length` 永不下降，只有整表清理才归还；且扫描边界变成 `records + deleted`，删得越多扫描越慢。
5. **线性哈希的"永不缩小的节点数组"是长期内存占用。** `HP_KEYDEF::block` 只增不减，`blength` 折半只是桶数收缩；配合 M5 会形成"看着行数不多但内存居高不下"的组合症状。

### 8.5 MTR 实证与本仓库测试覆盖（可复现）

| 测试文件 | 覆盖的断言 |
|---|---|
| `mysql-test/t/heap.test` | 唯一/非唯一键、部分键搜索、NULL 键、全表删除、VARCHAR、BTREE keys（`key using btree (v)` / `unique using btree (a)`）、`SHOW CREATE TABLE`；Bug#6082/#6748/#6878（小长度记录）、Bug#8489（auto_increment 怪异行为）、Bug#10566（前缀键长 >255）、Bug#3094（"Row format of memory tables should always be reported as **Fixed**"）、Bug#18233（组合 HASH 索引只返 1 行） |
| `mysql-test/t/heap_hash.test` | HASH 索引：`primary key using HASH`、非唯一 HASH、NULL 键、部分键、`# records estimate`、`delete_all_rows()` 更新 `#hash_buckets`、`rec_per_key` 与 join（Bug#8371）、B-tree vs HASH 索引代价对比、Bug#27643 (`table is full`)、**Bug#55472**（`hp_rfirst` 断言）、Bug#44771、Bug#24364448 / Bug#29527115 |
| 其余 | `heap_btree.test` / `heap_auto_increment.test` / `heap_btree_myisam.test` / `heap_hash_myisam.test` / `ps_4heap.test` / `strict_autoinc_3heap.test` / `ctype_utf8mb4_heap.test` / `innodb_tmp_table_heap_to_disk.test` |

**一个重要的阴性发现**：本仓库 `unittest/gunit/**/*heap*` 检索结果为 **0 个文件**——MEMORY 引擎**没有专门的 gunit 单元测试**，覆盖完全依赖 MTR；而 TempTable 有完整 gunit 套件（`unittest/gunit/temptable/` 9 个文件 + 2 个顶层 `-t.cc`）。这本身是两引擎工程化程度的横向差异，也解释了为什么 MEMORY 的一些边界（如 `hp_write_key` 的分裂算法）只能靠读源码确认。

### 8.6 与 TempTable 的关键对照（详见横向对照篇）

| 维度 | MEMORY | TempTable |
|---|---|---|
| 索引算法 | **线性哈希（Litwin）** + `mysys` TREE（红黑树） | `std::unordered_(multi)set` / `std::multiset` |
| 唯一键冲突 | HASH 已插入需回滚；BTREE 未插入不需回滚 | `emplace` 的 `pair.second`，失败不插入 |
| 索引列 UPDATE | **支持**（删旧键 + 写新键） | **不支持**（Bug#27978968 后主动移除能力） |
| 行定位 | `HP_HEAP_POSITION{ptr, record_no}`（16 B） | `Storage::Element*`（8 B） |
| 配额 | 每表 `min(tmp_table_size, max_heap_table_size)` | 全局 `temptable_max_ram`/`max_mmap` + 8.0.28 起每表 `tmp_table_size` |
| 并发 | 表级 `THR_LOCK` | 分片 KV（16384 `shared_timed_mutex`）+ lock-free 池；WL#8117 只保证"one inserter + 多 reader 同线程交错" |
| 降级 | 内存 → InnoDB（两级） | RAM → mmap → InnoDB（含引擎切换） |
| 重启 / 复制 | 数据全丢、有专门复制协议 | 内部临时表瞬态、无复制语义负担 |
| 观测 | `SHOW TABLE STATUS` 的 `Data_length`（删行不降） | PFS `physical_ram` / `physical_disk`；`Created_tmp_disk_tables` 对 mmap 失真 |

> **完整横向对照（引擎选择决策、五变量适用矩阵、迁移时静默改变的行为、性能回归 bug 与版本、8 条研发结论）**见 [`07_engine_comparison.md`](07_engine_comparison.md)。

五个最易误解的点：

| 误解 | 事实 |
|---|---|
| "DELETE 后内存归还 OS / `data_length` 下降" | 只挂 `del_link`，`data_length`/`index_length` 不下降；只有整表清理才 `my_free` |
| "记录会搬移，position 会失效" | 从不搬移，`current_ptr` 是稳定裸地址；扫描靠删除标记跳过 |
| "`reclength+1` 是 NULL 位图/变长头" | +1 是**删除标记**（`pos[reclength]`），且 `recbuffer` 还要再按 `sizeof(void*)` 对齐 |
| "`max_heap_table_size` 精确等于行数×行长，插满才报错" | 同时转成 `max_records`（软限，比较用 `>`）与 `max_table_size`（字节硬限），且**只在申请新块时检查**；复用已删槽不检查 |
| "关表就释放数据 / `heap_clear_keys()` 只清索引" | `heap_close()` 只减 `open_count`；`heap_clear_keys(HP_INFO*)` 实际调 `hp_clear(share)` **清整张表** |

---

## 九、可观测性

> 按「我想看什么」倒排。手段只有 SQL / DBUG / PFS / trace 四类；MEMORY 引擎没有专用 PFS key，主要靠 `SHOW TABLE STATUS` 与 error log。

### 系统变量与状态变量

| 变量名 | 默认值 | 作用域 | 说明 |
|---|---|---|---|
| `max_heap_table_size` | 16 MB | Global/Session | 显式 MEMORY 表唯一上限；内部临时表与 `tmp_table_size` 取较小者。CREATE/ALTER/TRUNCATE 时的值锁定该表生命周期 |
| `tmp_table_size` | 16 MiB | Global/Session | 仅对**内部临时表**生效，与前者取 min |
| `internal_tmp_mem_storage_engine` | TempTable | Session | 设为 `MEMORY` 才走本引擎；8.0.27 起需 `SESSION_VARIABLES_ADMIN` |
| `Created_tmp_tables` / `Created_tmp_disk_tables` | — | Status | MEMORY 内部临时表超限转 InnoDB 时后者 +1（与 TempTable 的 mmap 不计数形成对照） |
| `Created_tmp_files` | — | Status | 每次 `create_temp_file()` 递增（含 O_TMPFILE），累计不减 |

### 观测对象 → 手段 速查

| 我想看 | 手段 | 入口 |
|---|---|---|
| **删行后内存有没有归还** | SQL | `SHOW TABLE STATUS` 的 `Data_length` / `Rows` / `Index_length`（来自 `ha_heap::info()`）；**删单行后 Data_length 不下降**是设计使然，要回收只能 `DELETE` 无 WHERE / `TRUNCATE` / `ALTER TABLE ENGINE=MEMORY` |
| **表是不是快满了** | SQL | `SHOW VARIABLES LIKE 'max_heap_table_size'`；显式表满 → `ERROR 1114 The table is full`，内部临时表则由上层换 InnoDB |
| 是否用了内部临时表、是否落盘 | SQL + trace | `EXPLAIN` 的 `Using temporary`、`Created_tmp_disk_tables`；`big_tables` 可强制落盘跳过"先建内存表再转换" |
| 索引/空闲链是否一致 | DBUG | DEBUG 构建 `heap_check_heap()` 校验 `del_link` 链长、`hash_buckets` 与 `hp_mask` 桶数、每槽删除标记；`hp_rectest()`（`READ_CHECK_USED`）检测行在扫描期间被改动 |
| 重启清空是否传播到备库 | SQL（binlog） | 手册 19.5.1.21：source 重启后首次使用该表写 `DELETE`（8.0.22 起 `TRUNCATE TABLE`）到 binlog，即使 ROW 格式/只读也写 |

> 表定义在 DD 里、数据在内存：`SHOW CREATE TABLE` 始终可用，重启后表为空。

---

## 参考

**官方文档与 WorkLog**

- *MySQL 8.0 Reference Manual → 18.3 The MEMORY Storage Engine*（`https://dev.mysql.com/doc/refman/8.0/en/memory-storage-engine.html`）——M1~M7 全部官方表述、特性表、`init_file` 规避、HASH/BTREE 建议、单行内存公式
- *MySQL 8.0 Reference Manual → 10.4.4 Internal Temporary Table Use in MySQL*（`https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html`）——引擎选择、`tmp_table_size` 语义、版本节点
- *MySQL 8.0 Reference Manual → 19.5.1.21 Replication and MEMORY Tables*（`https://dev.mysql.com/doc/refman/8.0/en/replication-features-memory.html`）——重启清空、`DELETE`→`TRUNCATE TABLE`（8.0.22）、主备不一致、Bug#48666
- [WL#8117 Compact In-Memory Temporary Tables](https://dev.mysql.com/worklog/task/?id=8117)——TempTable 立项动机正是"定长行空间放大"；含"两个旧 size 变量对新引擎无效"的原始说明
- [WL#11452 Support for BLOBs in temptable engine](https://dev.mysql.com/worklog/task/?id=11452)、[WL#11613 InnoDB: Reclaim disk space occupied by temporary tables online](https://dev.mysql.com/worklog/task/?id=11613)、[WL#14124 Deprecate temptable_use_mmap](https://dev.mysql.com/worklog/task/?id=14124)
- *Changes in MySQL 8.0.2 / 8.0.26 / 8.0.28*（`https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-2.html`、`news-8-0-26.html`、`news-8-0-28.html`）——8.0.2 默认引擎变更、WL#14647

**Bug 论坛**

- [#55472](https://bugs.mysql.com/bug.php?id=55472)（`DELETE ... ORDER BY` 在 `hp_rfirst` 断言，5.5.6 修）、#32194617（8.0.26，PFS 不支持 hash 索引）
- Bug#27799513（"POTENTIAL DOUBLE FREE OR CORRUPTION OF HEAP (HP_INFO)"）——mysql/mysql-server commit `22e99fc` 摘要，未读 commit 全文【部分未证实】
- Bug#48666（`max_heap_table_size` 不复制）、Bug#18233 / #29527115 / #24364448 / #8371 / #27643 / #44771——回归用例在正文 8.5.1 就地交代

**内核月报 / 技术文章**

- 淘宝数据库内核月报 2021/07《MySQL · 源码分析 · 临时表与 TempTable 存储引擎 Allocator》（`http://mysql.taobao.org/monthly/2021/07/07/`，基于 8.0.25）
- 淘宝数据库内核月报 2019/04《MySQL · 引擎特性 · 临时表那些事儿》（`http://mysql.taobao.org/monthly/2019/04/01/`）——`lsof +L1`、5.7 ibtmp1 空间不返还
- 淘宝数据库内核月报 2019/09《MySQL · 引擎特性 · 临时表改进》（`http://mysql.taobao.org/monthly/2019/09/01/`）—— ⚠️ 正文 WL 编号错配（见 8.3），且作者对 8.0.16 overflow 的描述自述为推测
- 淘宝数据库内核月报 2020/02（从源码角度补充 `HP_BLOCK` / `hp_share_list`；⚠️ 称 MEMORY 表定义存于 `.frm`，与 8.0 数据字典事实矛盾）

> 源码证据与 MTR 回归用例全部在正文就地交代，参考章不另列源码清单。

**知识库内交叉**

- 跨层载体、降级链、error=135、`create_ondisk_from_heap` 换内脏：[`07_temptable.md`](07_temptable.md)
- TempTable 引擎自身、WL#8117 奠基设计、Cell/Storage/Allocator/分片 KV：[`07_temptable_engine.md`](07_temptable_engine.md)
- 两引擎横向对照（选择决策、五变量矩阵、迁移静默变化、性能回归版本决策）：[`07_engine_comparison.md`](07_engine_comparison.md)
- 物化算子怎么使用临时表：[`08_materialization.md`](08_materialization.md)
- `record[0]` 字节表示与 handler 接口：[`../../../infra/structure/data_repr.md`](../../../infra/structure/data_repr.md)、[`../09_executor_iterator.md`](../09_executor_iterator.md)
