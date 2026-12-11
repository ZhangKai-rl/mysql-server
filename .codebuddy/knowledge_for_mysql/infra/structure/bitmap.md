# MY_BITMAP：server 层的紧凑位图

> **一句话**：`MY_BITMAP` 是 MySQL 自己实现的**定长位图**（`include/my_bitmap.h` + `mysys/my_bitmap.cc`），用"`uint32` 数组 + 末字掩码"实现集合运算与全量判定。它是 `TABLE::read_set` / `write_set`（哪些列被读/写）、`TABLE_SHARE` 的可见索引位图、binlog 行镜像位图等一大批 server 层"列集合"的底座。

> **边界**：本篇只讲 `MY_BITMAP` 这个数据结构本身。它在"列位图语义"上的用法（read_set / write_set 何时设置、谁消费）见 [`../../server/table.md`](../../server/table.md)；行数据表示的全链路见 [`data_repr.md`](data_repr.md)；列级权限的位图见 [`../../server/auth/authorization.md`](../../server/auth/authorization.md)（占位篇）。

## 目录

- [概述](#概述)
  - 是什么
  - 用途
  - 版本演进
- [理论基础](#理论基础)
  - 为什么手写位图，不用 `std::bitset` / `std::vector<bool>`
  - 为什么缓存 `last_word_ptr` 与 `last_word_mask`
- [核心实现](#核心实现)
  - 结构
  - bitmap_init 与缓冲区所有权
  - 全量判定：末字掩码的位运算技巧
  - 集合运算与遍历 API
- [可观测性](#可观测性)
- [Misc](#misc)
  - ★ 本机制里的工程实现技法
  - 坑与已知缺陷
- [参考](#参考)

---

## 概述

### 是什么

```cpp
// include/my_bitmap.h
struct MY_BITMAP {
  my_bitmap_map *bitmap{nullptr};      // uint32 数组
  uint n_bits{0};                      // 有效位数
  my_bitmap_map last_word_mask{0};     // 最后一个字的"无效位掩码"
  my_bitmap_map *last_word_ptr{nullptr}; // 指向最后一个字
};
```

定长、无扩容、无模板——`n_bits` 在 `bitmap_init` 时确定。

### 用途

| 场景 | 位图含义 |
|---|---|
| `TABLE::read_set` / `write_set` | 本语句读 / 写哪些列（见 [`../../server/table.md`](../../server/table.md)） |
| `TABLE_SHARE::visible_indexes` | 哪些索引对优化器可见 |
| binlog 行镜像 | 一条 row event 记录了哪些列 |
| 列权限、`TABLE::def_read_set` 等 | "列集合"的通用容器 |

### 版本演进

结构自 5.x 以来基本未变（`last_word_mask` 优化是早期就有的）。8.0 没有引入新语义；C++ 标准库的 `std::bitset` 在 8.0 的 C++17 基线下可用，但**未替换**（见下文"为什么手写"）。

---

## 理论基础

### 为什么手写位图，不用 `std::bitset` / `std::vector<bool>`

| 约束 | 说明 |
|---|---|
| **必须支持"外部缓冲区"** | `bitmap_init(map, buf, n_bits)` 允许调用方传入一段已有的内存（如 `TABLE::def_read_set` 直接内嵌在 `TABLE` 结构里，或用栈/堆上的 `my_bitmap_map` 数组）。`std::bitset` 是**定长值类型**、`std::vector<bool>` 自己管理内存，都做不到"位图对象只存指针、缓冲由外部提供" |
| **必须与 C 接口对接** | 位图会作为参数传给 handler / 引擎 / binlog 等 C 风格接口，需要裸指针 + 长度的稳定布局 |
| **零初始化开销** | `bitmap_init` 只是挂指针 + 算掩码，不分配、不清零（`bitmap_clear_all` 才清零）——热路径上"复用位图"很关键 |
| **避免模板膨胀** | `std::bitset<N>` 每个 N 一份代码；`MY_BITMAP` 一份代码处理任意 `n_bits` |

★ 本质：`MY_BITMAP` 是**"视图（view）"而非"容器"**——它不拥有位的内存（`bitmap` 指针可指向外部），只提供操作。这也是 `TABLE` 里能内嵌 `def_read_set` 的同时又用 `read_set` 指针切换的原因。

### 为什么缓存 `last_word_ptr` 与 `last_word_mask`

位图操作里最高频的两类是"全量判断"（是否全 0 / 全 1）和末尾字处理。朴素做法每次都要算"最后一个字在哪、它的有效位到哪"，`MY_BITMAP` 把这两个信息**预计算**：

- `last_word_ptr`：最后一个 `uint32` 的地址——遍历只需到这个字，不用每次 `n_bits/32`；
- `last_word_mask`：最后一个字里**无效位**全置 1 的掩码——于是"判断最后一字是否全 1"变成一次 `| mask` 再与 `0xFFFFFFFF` 比较，不用逐位/分支判断边界。

★ 代价：`n_bits` 变化（`bitmap_init` / `create_last_word_mask`）时要重算一次——但位图通常初始化一次、用很多次，**一次性成本换高频路径的常数**。

---

## 核心实现

### bitmap_init 与缓冲区所有权

```cpp
bool bitmap_init(MY_BITMAP *map, my_bitmap_map *buf, uint n_bits);
```

- `buf` 非空 → `map->bitmap = buf`（**外部内存**，`bitmap_free` 不会释放它）；
- `buf` 为空 → 内部 `my_malloc` 一块（`bitmap_free` 才释放）。

两种用法在 `TABLE` 里同时存在：`def_read_set` / `def_write_set` 是**内嵌**的 `MY_BITMAP`（它们的 `bitmap` 指向 `TABLE` 里紧随其后的缓冲区），而 `read_set` / `write_set` 指针可按需指向 `def_*` 或另一个临时位图。

### 全量判定：末字掩码的位运算技巧

```cpp
void create_last_word_mask(MY_BITMAP *map) {
  /* Get the number of used bits (1..8) in the last byte */
  unsigned int const used = 1U + ((map->n_bits - 1U) & 0x7U);

  /*
    Create a mask with the upper 'unused' bits set and the lower 'used'
    bits clear. The bits within each byte is stored in big-endian order.
   */
  unsigned char const mask = (~((1 << used) - 1)) & 255;

  /* 前面的字节置 0（代表真实位），后面的字节置 0xFF（未使用），
     最后一个字节用 mask */
  unsigned char *ptr = (unsigned char *)&map->last_word_mask;
  ...
}
```

`bitmap_is_set_all` 用它把"边界判断"压成一次位运算：

```cpp
bool bitmap_is_set_all(const MY_BITMAP *map) {
  my_bitmap_map *data_ptr = map->bitmap;
  my_bitmap_map *end = map->last_word_ptr;

  for (; data_ptr < end; data_ptr++)
    if (*data_ptr != 0xFFFFFFFF) return false;      // 非末尾字必须全 1
  if ((*map->last_word_ptr | map->last_word_mask) != 0xFFFFFFFF)
    return false;                                   // ★ 末字：把无效位"补 1"后再比
  return true;
}
```

★ 精髓：**"末字是否全 1"本来需要"取有效位掩码 → 与 → 比较"三步**，这里把"无效位已置 1"的掩码预先算好，只需 `|` 一次——**用预计算常量消除边界分支**，与 `bitmap_is_clear_all`（用 `& ~mask`）对称。

### 集合运算与遍历 API

| 类别 | API |
|---|---|
| 初始化 / 释放 | `bitmap_init` / `bitmap_free` / `bitmap_clear_all` |
| 单点操作 | `bitmap_set_bit` / `bitmap_clear_bit`（inline）、`bitmap_test_and_set`、`bitmap_set_next` |
| 全量判定 | `bitmap_is_clear_all` / `bitmap_is_set_all` / `bitmap_is_prefix` |
| 集合运算 | `bitmap_intersect`（就地交集）/ `bitmap_union` / `bitmap_subtract` / `bitmap_xor` / `bitmap_invert` / `bitmap_copy` / `bitmap_n_copy` |
| 关系判定 | `bitmap_is_subset` / `bitmap_is_overlapping` |
| 前缀 | `bitmap_set_prefix` / `bitmap_set_above` |
| 遍历 | `bitmap_get_first` / `bitmap_get_first_set` / `bitmap_get_next_set` |
| 计数 | `bitmap_bits_set` |

★ 注意 `bitmap_intersect(MY_BITMAP *to, const MY_BITMAP *from)` 是**就地**修改 `to`（不是返回新位图）——所有集合运算都是"目标位图 + 源位图"的形式，避免分配，符合"视图"定位。

★ `my_bitmap_map` 是 `uint32`：`bitmap_buffer_size(bits) = ((bits + 31) / 32) * 4`，`no_words_in_map` 向上取整——**按 32 位字对齐**，所以 `n_bits` 不是 32 的倍数时末字有无效位，这正是 `last_word_mask` 存在的原因。

### ★ 跨层对比：InnoDB 的 `ut::Bitset`

server 层用 `MY_BITMAP`，InnoDB **也有自己的位图**（`storage/innobase/include/ut0bitset.h` 的 `Bitset`）——不是"只有 server 有"。两个实现的分野很能说明"需求决定 API"：

```cpp
class Bitset {   // InnoDB，ut0bitset.h
 public:
  void init(byte *bitset, size_t size) {
    m_bitset = bitset; m_size = size; m_capacity = size;
  }
  void set(size_t pos, bool v = true) {
    m_bitset[pos / 8] &= ~(0x1 << (pos & 0x7));
    m_bitset[pos / 8] |= (static_cast<uint>(v) << (pos & 0x7));
  }
  void set()   { memset(m_bitset, 0xFF, m_size); }   // 全 1
  void reset() { memset(m_bitset, 0, m_size); }      // 全 0
  bool test(size_t pos) const {
    return ((m_bitset[pos / 8] >> (pos & 0x7)) & 0x1);
  }
  void copy(const byte *bitset, size_t size) { ... }
  size_t size() const;  size_t capacity() const;
  const byte *bitset() const;
  Bitset &operator=(const Bitset &from);   // 要求 capacity >= from.size()

 private:
  byte *m_bitset;
  size_t m_size;      // 有效字节数
  size_t m_capacity;  // 容量，可大于 size —— 允许"小图赋给大图"
};
```

| | `MY_BITMAP`（server） | InnoDB `Bitset` |
|---|---|---|
| 存储单位 | `uint32` 字数组（但按 `uchar*` 寻址） | `byte` 数组 |
| 定长 | `bitmap_init(map, buf, n_bits)` | `init(byte*, size)` + `m_capacity` |
| 位序 | `bit/8` 字节 + `bit&7` 位（**bit 0 在字节最低位**） | **完全相同**（`pos / 8` + `pos & 0x7`） |
| 全量判定 | `bitmap_is_set_all` / `is_clear_all`（O(字数)，末字用掩码） | **没有**（只能自己 `memcmp`/`memset` 比较） |
| 集合运算 | intersect / union / subtract / xor / invert / copy | **没有** |
| 前缀 / 遍历 / 计数 | `bitmap_set_prefix` / `get_first_set` / `bits_set` | 没有 |
| 容量语义 | `n_bits` 固定，`bitmap_free` 释放（若内部申请） | `m_capacity >= m_size`，支持"小图赋给大图" |
| 典型用途 | **列集合**（read_set/write_set、可见索引、binlog 行镜像）——需要集合代数 | InnoDB 内部**标记位**（回滚位图、latch 规则状态）——只需单点读写 |

★ **为什么两个都手写、不统一**：分层决定。server 层需要"集合代数"（列集合的交并差、前缀、计数），InnoDB 只需要"一串开关"。把 `MY_BITMAP` 塞进 InnoDB 会引入 server 头文件依赖（破坏引擎独立性）；把 `Bitset` 给 server 用又缺集合运算。**需求半径决定 API 半径**——与 [`hash.md`](hash.md) 里"通用性越强、理论原型越重"是同一类结论。

★ **一个实测纠正**：两套位图的**二进制布局一致**（都是 `byte[bit/8]` 的 bit 0 → 最低位，`MY_BITMAP` 的 `uint32` 数组也只是通过 `uchar*` 访问），所以**理论上可以 memcpy 互转**（长度匹配时）。真正不通用的是 **API**，不是布局。`create_last_word_mask` 注释里的 "big-endian order" 指的是 `uint32` 字内部字节序，**不是**位在字节内的顺序——不要据此认为两者位序相反。

### ★ 全量判定为什么能省掉边界分支（再补一处）

`bitmap_is_set_all` 只扫到 `last_word_ptr`（不是 `n_bits/32` 的循环），且末字一次 `|`：

```cpp
for (; data_ptr < end; data_ptr++)
  if (*data_ptr != 0xFFFFFFFF) return false;      // 完整字：必须全 1
if ((*map->last_word_ptr | map->last_word_mask) != 0xFFFFFFFF)
  return false;                                    // 末字：无效位"补 1"后比较
return true;
```

`bitmap_is_clear_all` 对称地用 `& ~last_word_mask`。★ 这是"**把边界条件编码进一个预计算常量**"的教科书例子——比 `for (i = 0; i < n_bits; i++) if (!bitmap_is_set(map, i)) return false;` 少一个数量级的位操作，且没有 per-bit 分支。

---

## 可观测性

`MY_BITMAP` 本身没有运行时观测点（纯内存结构）。调试手段：

| 手段 | 说明 |
|---|---|
| 单元测试 | `unittest/gunit/my_bitmap-t.cc`（位图 API 的完整用例） |
| `DBUG_DUMP` | 在调用点 dump 位图字节（如 `TABLE::read_set` 的具体内容） |
| 断言 | `bitmap_is_valid(map)` 检查内部一致性（`n_bits` 与缓冲大小匹配） |

---

## Misc

### ★ 本机制里的工程实现技法

1. **视图而非容器**：`MY_BITMAP` 只持有指针 + 长度，位内存由调用方提供——让 `TABLE` 能内嵌、能切换指针、能零分配复用。这与 `std::span` 的思路同源，但早于 C++20。
2. **预计算边界常量**（`last_word_mask` / `last_word_ptr`）：把"每次算边界"变成"init 时算一次"，高频路径只做一次位运算。
3. **就地集合运算**：所有二元运算都是 `(to, from)` 形式直接改 `to`，热路径零分配。
4. **`uint32` 字 + 大端位序**：源码注释明确"bits within each byte is stored in big-endian order"——`bitmap_get_first_set` 之类的遍历依赖这个约定。

### 坑与已知缺陷

| 坑 | 说明 |
|---|---|
| `n_bits == 0` | `bitmap_is_set_all` 等有 `assert(map->n_bits > 0)`；空位图需要特判 |
| 外部缓冲区生命周期 | `bitmap_init(map, buf, n)` 后 `map` 不拥有 `buf`——`buf` 被释放而 `map` 还在用就是悬垂指针（`TABLE::def_*` 靠"内嵌在同一结构里"保证同生共死） |
| 不是线程安全的 | 无锁、无原子——位图属于某个 `TABLE`/`TABLE_SHARE`，由持有者保证并发模型 |
| `bitmap_invert` 会翻转无效位 | 反转后末字可能出现"无效位变 1"，后续 `bitmap_is_set_all` 仍靠掩码判断，但**不要**直接把 `bitmap` 字节当成"有效位"读 |
| 与 `std::bitset` 混用 | 两者的位序/字序约定不同，不能直接 memcpy 互转 |

---

## 参考

**源码**

- `include/my_bitmap.h`——`MY_BITMAP` 结构、inline 操作、`last_word_mask` 计算
- `mysys/my_bitmap.cc`——`bitmap_init` / `create_last_word_mask` / 集合运算实现
- `unittest/gunit/my_bitmap-t.cc`——行为规格

**相关文档**

- `TABLE::read_set` / `write_set` 的语义与消费者：[`../../server/table.md`](../../server/table.md)
- 行数据表示（位图如何决定"读哪些列"）：[`data_repr.md`](data_repr.md)
- 索引可见性位图：[`../../index/types.md`](../../index/types.md)
