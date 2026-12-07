# BLOB / TEXT 深度解析

> 基于 MySQL 8.0.39 源码，涵盖四种 BLOB 宽度与其上限、`packlength` 编码机制、DDL 期的类型决定与自动升档、写入路径与截断语义、行内占用与三层"行大小"限制、索引前缀约束、传输与内存边界，以及 BLOB 与 TEXT / JSON / GEOMETRY 的关系。
>
> **边界**：本篇讲 **server 层**的 BLOB/TEXT 类型系统（类型码、长度上限、行缓冲布局、DDL 与 DML 语义）与它撞到的几层长度上限；**off-page 存储的物理实现**（first page / data page / index entry、部分写、purge）见 [`innodb/physical/lob.md`](../../innodb/physical/lob.md)；`Field` 类族与 `store()` ↔ `val_*()` 值协议的全景见 [`server/field.md`](../field.md)；JSON 的二进制格式与部分更新见 [`server/datatype/json.md`](json.md)。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - [主链路](#主链路)
  - [一、四种宽度：packlength 就是全部真相](#一四种宽度packlength-就是全部真相)
  - [二、DDL 期的类型决定：显式宽度与自动升档](#二ddl-期的类型决定显式宽度与自动升档)
  - [三、写入路径与截断语义](#三写入路径与截断语义)
  - [四、行内占用与三层「行大小」限制](#四行内占用与三层行大小限制)
  - [五、索引：BLOB 必须给前缀长度](#五索引blob-必须给前缀长度)
  - [六、传输与内存边界：真正卡住大值的不是类型](#六传输与内存边界真正卡住大值的不是类型)
  - [七、BLOB 与 TEXT / JSON / GEOMETRY 的关系](#七blob-与-text--json--geometry-的关系)
- [核心调用栈](#核心调用栈)
- [相关的系统变量](#相关的系统变量)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

MySQL 的 `BLOB` / `TEXT` 是**同一个 Field 类 `Field_blob` 的四种宽度变体**：`TINYBLOB(255)`、`BLOB(65535)`、`MEDIUMBLOB(16777215)`、`LONGBLOB(4294967295)`。四者**不靠四个类区分，而是靠一个 1~4 字节的 `packlength` 成员区分**——行缓冲里存的不是值，而是「`packlength` 字节的长度头 + 一个指向真实数据的 `char *`」。

```
行缓冲（record[0]）中的 BLOB 列：
  ┌─────────────────┬──────────────────────┐
  │ 长度头 packlength│  char * 指针（8 字节） │ ──> 真实数据（可能 off-page）
  │    1~4 字节      │                      │
  └─────────────────┴──────────────────────┘
  ↑ Field_blob::ptr                         pack_length() = packlength + 8
```

### 用途

解决"列值长度不可预知、且可能远超一行能容纳的范围"这类需求，代价是**行缓冲不再自包含**：

1. **长度可变的字符串**：日志、JSON、图片、序列化对象；
2. **让行大小限制可绕过**：server 层 65535 的行大小限制里，BLOB 只按 `packlength`（1~4 字节）计入，数据本身不计；
3. **给上层类型当物理底座**：`JSON`、`GEOMETRY`、多值索引的 `TYPED_ARRAY` 在 server 层的行内表示都是 `Field_blob` 的派生或同类布局。

### 版本演进

| 版本 | 变化 |
|---|---|
| 3.23 / 4.0 | 四种宽度定型（TINY/BLOB/MEDIUM/LONG），上限由长度头字节数决定。**早于 MySQL Worklog 体系，无编号** |
| 5.0 | `VARCHAR` 改为按字节计长（`Field::MAX_VARCHAR_WIDTH = 65535`），与 BLOB 的"长度头 + 指针"布局正式分家 |
| 5.1 plugin / 5.5 | InnoDB 引入 `ROW_FORMAT=DYNAMIC / COMPRESSED`（Barracuda）：off-page 列**不再行内留 768 字节前缀**，只留 20 字节 ref（即 `DICT_TF_HAS_ATOMIC_BLOBS`）。**未检索到 WL 编号**，源码自我描述见 `dict0mem.h` 的 `DICT_TF_MASK_ATOMIC_BLOBS` 注释 |
| 5.6 | `REC_VERSION_56_MAX_INDEX_COL_LEN = 3072`：DYNAMIC/COMPRESSED 下索引前缀上限从 767 放宽到 3072 字节 |
| 8.0 | `max_allowed_packet` 默认值由 4MB 提到 **64MB**（`sys_vars.cc`）；server 层 `Item` 对 BLOB 参数一律按 `Field::MAX_LONG_BLOB_WIDTH` 估宽 |

> ★ **"MySQL 的 BLOB 有 64KB 上限"是一个持续了二十年的误读**：64KB 只是**四种宽度里第二档**的上限，不是 MySQL 对大对象的上限。见 [Misc](#misc)。

---

## 理论基础

### 设计思想与权衡

**决策一：为什么是"四档定宽"而不是"无限长"？**

BLOB 的长度必须在**行缓冲里可自描述**——server 层读写一行时，要能只看这一行就知道"这个列的值有多长"。于是 MySQL 选了"长度头字节数决定上限"这一条路：给长度头 1/2/3/4 字节，上限自然就是 \(2^8-1\) / \(2^{16}-1\) / \(2^{24}-1\) / \(2^{32}-1\)。这直接体现在那个把 `packlength` 映射成上限的宏里：

```cpp
// sql/field.cc
#define BLOB_PACK_LENGTH_TO_MAX_LENGH(arg) \
  ((ulong)((1LL << std::min(arg, 4U) * 8) - 1LL))
```

- **本来可以那样做，但没有**：用一个 varint（如 InnoDB 的 1~5 字节变长整数）编码长度，就能只留一种类型而不分四档。代价是长度头的字节数在写入前不确定，行内偏移量会随值变化，行缓冲必须整体重排；而**定宽长度头让"行内布局只由 DDL 决定，与值无关"**，这才是后面所有"行大小可静态计算"机制的前提。
- **代价落到具体后果**：用户必须**在建表时就选定档位**，而选错档（用 `BLOB` 装 100KB）会静默截断——这正是"64KB 上限"这个说法最常见的来源。MySQL 用两条 DDL 期的自动升档规则去兜底（见 [二](#二ddl-期的类型决定显式宽度与自动升档)），但**兜底只在显式给了宽度时才触发**。

**决策二：为什么 BLOB 不计入 65535 行大小限制？**

server 层的行大小上限 `HA_MAX_REC_LENGTH = 65535U` 是**协议与行缓冲的可寻址上限**（长度头留了 2~3 字节）。BLOB 的值不在这段缓冲里，只留 `packlength` 字节的长度头与一个指针，因此：

```cpp
// sql/field.h
  uint row_pack_length() const final { return pack_length_no_ptr(); }  // = packlength，1~4
  uint32 pack_length() const final {                                    // 内存态：+指针
    return (uint32)(packlength + portable_sizeof_char_ptr);
  }
```

- **代价**：`row_pack_length()` 与 `pack_length()` **语义不同**——前者是"行缓冲里真实占多少字节"（用于行大小核算、行格式序列化），后者是"内存态 `Field` 对象需要多少字节"（含指针）。任何把 `pack_length()` 当行内长度去 memcpy 的代码都会把指针值当数据拷走。
- **退化阈值**：只要 `packlength` 存在，一个 BLOB 列在"行大小核算"里就只值 1~4 字节——所以 `CREATE TABLE t (a BLOB, b BLOB, ...)` 列数几乎不受行大小限制，但**真正插入时会撞 InnoDB 的半页限制**（见 [四](#四行内占用与三层行大小限制)）。

**决策三：为什么 TEXT 与 BLOB 不是两种类型？**

两者唯一的差别是 `charset` 是否为 `my_charset_bin`。连 `SHOW` 时的类型名都是靠 charset 分支出来的：

```cpp
// sql/sql_show.cc
    case MYSQL_TYPE_TINY_BLOB:
      if (!field_cs || field_cs == &my_charset_bin)
        str->set_ascii(STRING_WITH_LEN("tinyblob"));
      else
        str->set_ascii(STRING_WITH_LEN("tinytext"));
      break;
```

- 代价是**复制场景无法区分**：`rpl_utility.cc` 的注释直说 *"the charset is not replicated, we cannot currently distinguish between, e.g., TEXT and BLOB"*。

### 理论溯源

- **长度前缀编码（length-prefixed encoding）**：BLOB 行内布局就是这一经典手法的实例，定宽前缀换"偏移量可静态计算"。
- **分档（tiered sizing）而非变长整数**：与 PostgreSQL 的 `varlena`（1B / 4B 两种头 + TOAST）是同一问题的两种解法——PG 用"短头/长头"两档 + 外置表 TOAST，MySQL 用四档 + 引擎内 LOB。**关键差异**：PG 的 `text` 只有一种类型、上限 1GB，用户无需选档；MySQL 把选档责任推给了用户，换来的是行内布局完全静态。

### 算法与数据结构

| 结构 | 落点 | 为什么选它 |
|---|---|---|
| 定宽长度头（1/2/3/4 字节） | `Field_blob::packlength` + `store_blob_length()` / `get_length()` | 行内偏移可在 DDL 期算死，读写无需重排缓冲 |
| 指针外挂 | `Field_blob::value`（`String`）+ 行内 `char *` | 值大小与行大小解耦，绕过 65535 |
| 四档类型码 | `MYSQL_TYPE_TINY_BLOB/BLOB/MEDIUM_BLOB/LONG_BLOB` | 让 `SHOW CREATE TABLE` / binlog / 协议都能表达档位 |

### 他库对比与演进动机

| 库 | 大对象类型 | 差异与原因 |
|---|---|---|
| PostgreSQL | `text` / `bytea`（单类型，TOAST 后上限 1GB） | 不需要用户选档；外置由 TOAST 统一做，与表类型无关 |
| Oracle | `BLOB`/`CLOB`（上限 4GB·块大小）+ `BASICFILE`/`SECUREFILE` | 与 MySQL 同为分档，但只分两档；`SECUREFILE` 才有压缩/去重 |
| MySQL | 四档，用户显式选 | 历史包袱：四档定型时（3.23）还没有 off-page 抽象，档位直接对应磁盘上的长度头 |

---

## 核心实现

### 主链路

```
CREATE TABLE t (b BLOB)
  ├─ 解析：sql_yacc.yy → PT_field_def → Create_field（sql_type=MYSQL_TYPE_BLOB）
  ├─ mysql_prepare_create_table()            sql/sql_table.cc
  │    ├─ 显式宽度？→ sql_type = get_blob_type_from_length(...)   ← 自动升档
  │    ├─ pack_length = calc_pack_length(MYSQL_TYPE_BLOB, ...)    ← 2 + 8
  │    └─ reclength 核算（BLOB 只算 pack_length_no_ptr()）→ ER_TOO_BIG_ROWSIZE
  └─ make_field() → new Field_blob(...)      sql/field.cc

INSERT ... VALUES (<大字符串>)
  ├─ Field_blob::store(const char*, size_t, cs)
  │    ├─ table->blob_storage ? → store_to_mem()      （GROUP_CONCAT 专用）
  │    └─ store_internal()                            ← 截断判定在这里
  │         └─ store_ptr_and_length(tmp, copy_length)
  ├─ handler::ha_write_row() → 引擎决定是否 off-page
  │    └─ InnoDB：行放不进半页 → lob::insert() / extern 存储（见 lob.md）
  └─ 取值：Field_blob::val_str() → get_blob_data() → get_length(ptr)
```

### 一、四种宽度：packlength 就是全部真相

四种宽度共享一个类，靠 `packlength` 区分。这决定了**上限、行内占用、长度头读写方式**三件事：

```cpp
// sql/field.h —— 上限常量（字节）
  // Max width for a VARCHAR column, in number of bytes
  static constexpr size_t MAX_VARCHAR_WIDTH{65535};

  // Maximum sizes of the four BLOB types, in number of bytes
  static constexpr size_t MAX_TINY_BLOB_WIDTH{255};
  static constexpr size_t MAX_SHORT_BLOB_WIDTH{65535};
  static constexpr size_t MAX_MEDIUM_BLOB_WIDTH{16777215};
  static constexpr size_t MAX_LONG_BLOB_WIDTH{4294967295};
```

`Field_blob` 有两个构造函数。带 `set_packlength` 的那个按 `len_arg` 反推档位——**这就是"一个类加载四种"的实现**：

```cpp
// sql/field.h
  Field_blob(uint32 len_arg, bool is_nullable_arg, const char *field_name_arg,
             const CHARSET_INFO *cs, bool set_packlength)
      : Field_longstr(nullptr, len_arg,
                      is_nullable_arg ? &dummy_null_buffer : nullptr, 0, NONE,
                      field_name_arg, cs),
        packlength(4),                       // ★ 兜底档位是 4（LONGBLOB），不是 2
        m_keep_old_value(false) {
    set_flag(BLOB_FLAG);
    if (set_packlength) {
      packlength = len_arg <= 255
                       ? 1
                       : len_arg <= 65535 ? 2 : len_arg <= 16777215 ? 3 : 4;
    }
  }
```

> ★ 注意默认值是 **4**（`LONGBLOB`）：所有"由表达式推导出来的 BLOB 列"（临时表、派生列、`Item` 物化）默认都按最大档算，只有 `set_packlength == true` 时才按实际长度收紧。这与 `sql/item.cc` 里 BLOB 参数一律按 `Field::MAX_LONG_BLOB_WIDTH` 估宽是同一个取向——**宁可高估，不可截断**。

上限不是存在某个字段里的，而是**每次从 `packlength` 现算**：

```cpp
// sql/field.h
  uint32 pack_length() const final {
    return (uint32)(packlength + portable_sizeof_char_ptr);   // 内存态：长度头 + 8 字节指针
  }

  /**
     Return the packed length without the pointer size added.

     This is used to determine the size of the actual data in the row
     buffer.
  */
  uint32 pack_length_no_ptr() const { return (uint32)(packlength); }
  uint row_pack_length() const final { return pack_length_no_ptr(); }
  uint32 max_data_length() const final {
    return (uint32)(((ulonglong)1 << (packlength * 8)) - 1);  // ★ 上限完全由 packlength 决定
  }
```

> ★ `portable_sizeof_char_ptr` 是 `sql/field.h` 里的宏，恒为 **8**。名字里的 "portable" 指的是"跨平台的指针宽度"，不是"可序列化"——**这 8 字节永远不会落盘**，落盘的只有 `pack_length_no_ptr()`。

长度头的读写就是按 `packlength` 分派的四个 case，**没有任何长度检查**，越界在 debug 下由 `assert` 兜住：

```cpp
// sql/field.cc
static void store_blob_length(uchar *i_ptr, uint i_packlength,
                              uint32 i_number) {
  switch (i_packlength) {
    case 1:
      assert(i_number <= 0xff);
      i_ptr[0] = static_cast<uchar>(i_number);
      break;
    case 2:
      assert(i_number <= 0xffff);          // ★ 65535 这个数在这里以 assert 形式出现
      int2store(i_ptr, static_cast<unsigned short>(i_number));
      break;
    case 3:
      assert(i_number <= 0xffffff);
      int3store(i_ptr, i_number);
      break;
    case 4:
      int4store(i_ptr, i_number);          // 4 字节分支没有 assert —— uint32 天然装得下
  }
}
```

DDL 期给某个类型算 `pack_length` 时，同样是一张四档表：

```cpp
// sql/field.cc —— calc_pack_length()
    case MYSQL_TYPE_TINY_BLOB:
      return 1 + portable_sizeof_char_ptr;
    case MYSQL_TYPE_BLOB:
      return 2 + portable_sizeof_char_ptr;          // ★ BLOB：2 字节长度头
    case MYSQL_TYPE_MEDIUM_BLOB:
      return 3 + portable_sizeof_char_ptr;
    case MYSQL_TYPE_LONG_BLOB:
      return 4 + portable_sizeof_char_ptr;
    case MYSQL_TYPE_GEOMETRY:
      return 4 + portable_sizeof_char_ptr;          // ★ GEOMETRY 按 LONGBLOB 存
    case MYSQL_TYPE_JSON:
      return 4 + portable_sizeof_char_ptr;          // ★ JSON 也按 LONGBLOB 存
```

### 二、DDL 期的类型决定：显式宽度与自动升档

`BLOB` 类型的档位**不是写死的**：如果用户给了显式宽度，server 会换成"能装下这个宽度的最小档"。升档判定只有一处：

```cpp
// sql/field.cc
enum_field_types get_blob_type_from_length(size_t length) {
  enum_field_types type;
  if (length < 256)
    type = MYSQL_TYPE_TINY_BLOB;
  else if (length < 65536)
    type = MYSQL_TYPE_BLOB;
  else if (length < 256L * 256L * 256L)
    type = MYSQL_TYPE_MEDIUM_BLOB;
  else
    type = MYSQL_TYPE_LONG_BLOB;
  return type;
}
```

调用点有两处，都在 `mysql_prepare_create_table()` 里：

```cpp
// sql/sql_table.cc —— ① VARCHAR 超长自动转 BLOB（并给一条 ER_AUTO_CONVERT NOTE）
    sql_field->sql_type =
        get_blob_type_from_length(sql_field->max_display_width_in_bytes());
    sql_field->flags |= BLOB_FLAG;
    snprintf(warn_buff, sizeof(warn_buff), ER_THD(thd, ER_AUTO_CONVERT),
             sql_field->field_name,
             (sql_field->charset == &my_charset_bin) ? "VARBINARY" : "VARCHAR",
             (sql_field->charset == &my_charset_bin) ? "BLOB" : "TEXT");
    push_warning(thd, Sql_condition::SL_NOTE, ER_AUTO_CONVERT, warn_buff);
```

```cpp
// sql/sql_table.cc —— ② BLOB/TEXT 显式宽度升档
  if ((sql_field->flags & BLOB_FLAG) &&
      (sql_field->sql_type == FIELD_TYPE_BLOB ||
       sql_field->sql_type == FIELD_TYPE_TINY_BLOB ||
       sql_field->sql_type == FIELD_TYPE_MEDIUM_BLOB)) {
    if (sql_field->explicit_display_width()) {
      sql_field->sql_type =
          get_blob_type_from_length(sql_field->max_display_width_in_bytes());
    } else if (convert_character_set && sql_field->field != nullptr) {
      // ★ CHANGE/MODIFY 改字符集时也要重算：utf8mb4 下 65535 字符 ≠ 65535 字节
      const size_t max_codepoints_old_field =
          sql_field->field->char_length() /
          sql_field->field->charset()->mbmaxlen;
      const size_t max_bytes_new_field =
          max_codepoints_old_field * sql_field->charset->mbmaxlen;
      sql_field->sql_type = get_blob_type_from_length(max_bytes_new_field);
    }
  }
```

> ★ **这就是"64KB 上限"最常见的两个坑**：
> ① `CREATE TABLE t (b BLOB)` —— **没有显式宽度**，永远停在 `MYSQL_TYPE_BLOB`，写入 >64KB 会截断（见 [三](#三写入路径与截断语义)）；
> ② `CREATE TABLE t (b BLOB(100000))` —— 有显式宽度，自动升成 `MEDIUMBLOB`，不截断。
> 另外注意宽度是**字符数**，`get_blob_type_from_length()` 收到的是 `max_display_width_in_bytes()`（字符数 × `mbmaxlen`）——utf8mb4 下 `TEXT(20000)` 是 80000 字节，会升成 `MEDIUMTEXT`。

`ALTER` 判定"能否 INPLACE"时也必须走同样的换算，因为 `Field_blob::type()` **恒返回 `MYSQL_TYPE_BLOB`**，看类型码是看不出来的：

```cpp
// sql/field.cc —— Field_blob::is_equal()
  // Can't use change_prevents_inplace() here as it uses
  // sql_type_prevents_inplace() which checks real_type(), and
  // Field_blob::real_type() does NOT return the actual blob type as
  // one could expect, so we have to check against
  // get_blob_type_from_length(max_data_length() instead.
  if (new_field->sql_type != get_blob_type_from_length(max_data_length()) ||
      new_field->pack_length() != pack_length() ||
      charset_prevents_inplace(*this, *new_field)) {
    return IS_EQUAL_NO;
  }
```

四档上限还有第三处等价定义（供 `ALTER` / 索引前缀判定用）：

```cpp
// sql/sql_table.cc
static uint blob_length_by_type(enum_field_types type) {
  switch (type) {
    case MYSQL_TYPE_TINY_BLOB:
      return 255;
    case MYSQL_TYPE_BLOB:
      return 65535;
    case MYSQL_TYPE_MEDIUM_BLOB:
      return 16777215;
    case MYSQL_TYPE_LONG_BLOB:
      return 4294967295U;
    default:
      assert(0);  // we should never go here
      return 0;
  }
}
```

### 三、写入路径与截断语义

`store()` 只有一个分叉：**是否处于 `GROUP_CONCAT` 的 blob 内存存储模式**：

```cpp
// sql/field.cc
type_conversion_status Field_blob::store(const char *from, size_t length,
                                         const CHARSET_INFO *cs) {
  ASSERT_COLUMN_MARKED_FOR_WRITE;

  if (table->blob_storage)  // GROUP_CONCAT with ORDER BY | DISTINCT
    return store_to_mem(from, length, cs,
                        current_thd->variables.group_concat_max_len,
                        table->blob_storage);

  return store_internal(from, length, cs);
}
```

> ★ 注意 `GROUP_CONCAT` 分支的截断上限是 **`group_concat_max_len`**——这是一个**独立于列类型**的第二道截断。很多人看到 `GROUP_CONCAT` 结果被砍到 1024 字节（默认值），会误以为是 BLOB 列本身有上限，其实是这条路径在生效。

真正决定"能不能装下"的是 `store_internal()`。`max_len = max_data_length()` 就是那道 65535（对 `MYSQL_TYPE_BLOB` 而言）：

```cpp
// sql/field.cc
type_conversion_status Field_blob::store_internal(const char *from,
                                                  size_t length,
                                                  const CHARSET_INFO *cs) {
  size_t new_length;
  char buff[STRING_BUFFER_USUAL_SIZE], *tmp;
  String tmpstr(buff, sizeof(buff), &my_charset_bin);

  THD *thd = current_thd;

  /*
    If the 'from' address is in the range of the temporary 'value'-
    object we need to copy the content to a different location or it will be
    invalidated when the 'value'-object is reallocated to make room for
    the new character set.
  */
  size_t max_len = max_data_length();                     // ★ 65535 / 16777215 / ...
  if (from >= value.ptr() && from <= value.ptr() + value.length()) {
    /* 自赋值：源地址就躺在自己的 value 缓冲里，直接写会踩自己 */
    if (!String::needs_conversion_on_storage(length, cs, field_charset)) {
      if (length > max_len) {                             // ★ 唯一的截断判定点
        store_ptr_and_length(from, max_len);
        if (thd->check_for_truncated_fields) {
          if (thd->is_strict_mode() && !thd->lex->is_ignore())
            set_warning(Sql_condition::SL_WARNING, ER_DATA_TOO_LONG, 1);  // 严格模式 → 报错
          else
            set_warning(Sql_condition::SL_WARNING, WARN_DATA_TRUNCATED, 1); // 非严格 → 警告 + 截断
        }
        return TYPE_WARN_TRUNCATED;
      }
      store_ptr_and_length(from, length);
      return TYPE_OK;
    }
    if (tmpstr.copy(from, length, cs)) goto oom_error;
    from = tmpstr.ptr();
  }

  new_length = min<size_t>(max_len, field_charset->mbmaxlen * length);
  //                        ★ 字符集转换后按 mbmaxlen 放大，再与 max_len 取小 —— 二次截断可能
  if (value.alloc(new_length)) goto oom_error;

  tmp = value.ptr();

  {
    const char *well_formed_error_pos;
    const char *cannot_convert_error_pos;
    const char *from_end_pos;
    size_t copy_length = field_well_formed_copy_nchars(
        field_charset, tmp, new_length, cs, from, length, length,
        &well_formed_error_pos, &cannot_convert_error_pos, &from_end_pos);

    store_ptr_and_length(tmp, copy_length);
    return check_string_copy_error(well_formed_error_pos,
                                   cannot_convert_error_pos, from_end_pos,
                                   from + length, true, cs);
  }

oom_error:
  /* Fatal OOM error */
  reset();
  return TYPE_ERR_OOM;
}
```

> ★ 三个容易被忽略的点：
> ① 截断是**按字节**判定的，且发生在字符集转换**之前**用 `mbmaxlen` 折算——所以 `BLOB` 列存 utf8mb4 文本时，"字符数上限"其实是 \(65535 / 4 = 16383\)；
> ② 非严格模式下截断只是一条 **warning**，`SHOW WARNINGS` 才看得见，语句照常成功——这就是"64KB 上限"常被当成"静默丢数据"的原因；
> ③ `TYPE_WARN_TRUNCATED` 这条返回码会被上层（写入行、复制）继续消费，不是终点。

### 四、行内占用与三层「行大小」限制

BLOB 的值不计入行大小，但这**不等于没有限制**——一共有三层，且报错信息完全不同：

**第一层：server 层 65535（`ER_TOO_BIG_ROWSIZE`）**

```cpp
// sql/sql_table.cc —— mysql_prepare_create_table()
  while ((sql_field = it++)) {
    size_t length = sql_field->pack_length();
    if (sql_field->offset + data_offset + length > reclength)
      reclength = sql_field->offset + data_offset + length;
  }
  if (reclength > file->max_record_length()) {
    my_error(ER_TOO_BIG_ROWSIZE, MYF(0),
             static_cast<long>(file->max_record_length()));
    return true;
  }
```

阈值来自 handler 的通用上限：

```cpp
// sql/handler.h
#define HA_MAX_REC_LENGTH 65535U
...
  uint max_record_length() const {
    return std::min(HA_MAX_REC_LENGTH, max_supported_record_length());
  }
```

> ★ 这里的 `reclength` 用的是 `pack_length()`，**但 BLOB 列的 `pack_length()` 里的 8 字节指针在真实行格式里是不存在的**——真正落盘的是 `row_pack_length() == pack_length_no_ptr()`。这个"核算偏保守"的差异让 server 层的行大小核算对 BLOB 列略微高估，实践中不会误报。

**第二层：InnoDB 半页限制（`DB_TOO_BIG_RECORD`）**

这是**插入时**才炸的那一层，也是"我明明建表成功了"的来源：

```cpp
// storage/innobase/handler/ha_innodb.cc —— convert_error_code_to_mysql()
    case DB_TOO_BIG_RECORD: {
      /* If prefix is true then a 768-byte prefix is stored
      locally for BLOB fields. Refer to dict_table_get_format().
      We limit max record size to 16k for 64k page size. */
      bool prefix = !DICT_TF_HAS_ATOMIC_BLOBS(flags);
      my_printf_error(
          ER_TOO_BIG_ROWSIZE,
          "Row size too large (> " ULINTPF
          "). Changing some columns"
          " to TEXT or BLOB %smay help. In current row"
          " format, BLOB prefix of %d bytes is stored inline.",
          MYF(0),
          srv_page_size == UNIV_PAGE_SIZE_MAX
              ? REC_MAX_DATA_SIZE - 1
              : page_get_free_space_of_empty(flags & DICT_TF_COMPACT) / 2,
          prefix ? "or using ROW_FORMAT=DYNAMIC or"
                   " ROW_FORMAT=COMPRESSED "
                 : "",
          prefix ? DICT_MAX_FIXED_COL_LEN : 0);
      return (HA_ERR_TOO_BIG_ROW);
    }
```

> ★ 阈值是**半个空页的可用空间**（16KB 页 ≈ 8126 字节），不是 65535，也不是 64KB。
> ★ `prefix` 分支说明一件关键事：**`REDUNDANT` / `COMPACT` 行格式下，每个 off-page BLOB 列要在行内留 `DICT_MAX_FIXED_COL_LEN`（768）字节前缀**——所以"多来几个 BLOB 列"在这两种格式下会实打实地把行撑爆，而 `DYNAMIC` / `COMPRESSED`（atomic blobs，只留 20 字节 ref）不会。这就是错误信息里那句 "or using ROW_FORMAT=DYNAMIC or COMPRESSED may help" 的由来。

768 / 3072 这两个数也有明确出处：

```cpp
// storage/innobase/include/rem0types.h
/* REC_ANTELOPE_MAX_INDEX_COL_LEN is measured in bytes and is the maximum
indexed field length (or indexed prefix length) for indexes on tables of
ROW_FORMAT=REDUNDANT and ROW_FORMAT=COMPACT format.
...
This constant MUST NOT BE CHANGED, or the compatibility of InnoDB data
files would be at risk! */
constexpr uint32_t REC_ANTELOPE_MAX_INDEX_COL_LEN = 768;

/** Maximum indexed field length for tables that have atomic BLOBs.
This (3072) is the maximum index row length allowed, so we cannot create index
prefix column longer than that. */
constexpr uint32_t REC_VERSION_56_MAX_INDEX_COL_LEN = 3072;
```

```cpp
// storage/innobase/include/dict0mem.h
/** Find out maximum indexed column length by its table format.
For ROW_FORMAT=REDUNDANT and ROW_FORMAT=COMPACT, the maximum
field length is REC_ANTELOPE_MAX_INDEX_COL_LEN - 1 (767). For
ROW_FORMAT=COMPRESSED and ROW_FORMAT=DYNAMIC, the length could
be REC_VERSION_56_MAX_INDEX_COL_LEN (3072) bytes */
#define DICT_MAX_FIELD_LEN_BY_FORMAT(table)                              \
  (dict_table_has_atomic_blobs(table) ? REC_VERSION_56_MAX_INDEX_COL_LEN \
                                      : REC_ANTELOPE_MAX_INDEX_COL_LEN - 1)

/** Defines the maximum fixed length column size */
constexpr uint32_t DICT_MAX_FIXED_COL_LEN = DICT_ANTELOPE_MAX_INDEX_COL_LEN;
```

**第三层：引擎能不能建这张表（`HA_NO_BLOBS`）**

```cpp
// sql/sql_table.cc
  if (blob_columns && (file->ha_table_flags() & HA_NO_BLOBS)) {
    my_error(ER_TABLE_CANT_HANDLE_BLOB, MYF(0));
    return true;
  }
```

```cpp
// storage/heap/ha_heap.h —— MEMORY 引擎不支持 BLOB/TEXT
  ulonglong table_flags() const override {
    return (HA_FAST_KEY_READ | HA_NO_BLOBS | HA_NULL_IN_KEY |
            HA_BINLOG_ROW_CAPABLE | HA_BINLOG_STMT_CAPABLE |
            HA_NO_TRANSACTIONS | HA_COUNT_ROWS_INSTANT |
```

> ★ 实践后果：**含 BLOB 的查询一旦需要落磁盘临时表，MEMORY 引擎就用不了**，server 会退到 InnoDB 临时表（`internal_tmp_mem_storage_engine` / `temptable_max_mmap` 相关，见 [`server/query/runtime/07_temptable.md`](../query/runtime/07_temptable.md)）。这是"BLOB 列导致查询变慢"最常见的一条路径，比类型上限本身影响大得多。

三层对照：

| 层 | 阈值 | 判定时机 | 报错 |
|---|---|---|---|
| server 行大小 | `HA_MAX_REC_LENGTH` = 65535（BLOB 只算 1~4 字节） | DDL | `ER_TOO_BIG_ROWSIZE`（"not counting BLOBs"） |
| InnoDB 记录大小 | 约半页（16KB 页 ≈ 8126；64KB 页 = `REC_MAX_DATA_SIZE - 1`） | DML | `ER_TOO_BIG_ROWSIZE`（"Row size too large (> …)"） |
| 引擎能力 | `HA_NO_BLOBS` | DDL | `ER_TABLE_CANT_HANDLE_BLOB` |

### 五、索引：BLOB 必须给前缀长度

`Field_blob::key_length()` 返回 **0**，即"这一列在索引里没有自描述长度"——所以建索引必须显式给前缀：

```cpp
// sql/sql_table.cc —— mysql_prepare_create_table()
    if (is_blob(sql_field->sql_type)) {
      if (!(file->ha_table_flags() & HA_CAN_INDEX_BLOBS)) {
        my_error(ER_BLOB_USED_AS_KEY, MYF(0), column->get_field_name());
        return true;
      }
      if (!column_length) {
        my_error(ER_BLOB_KEY_WITHOUT_LENGTH, MYF(0), column->get_field_name());
        return true;
      }
    }
```

> ★ 这条限制与"上限"无关，但它常被误读为"BLOB 不能建索引"——实际是**必须写成 `KEY(b(255))`**。前缀上限受行格式约束（767 / 3072 字节，见上一节）。

### 六、传输与内存边界：真正卡住大值的不是类型

类型上限（4GB）远大于传输层上限。**真正决定"一次能塞多大"的是这几个数**：

```cpp
// sql/sys_vars.cc
static Sys_var_ulong Sys_max_allowed_packet(
    "max_allowed_packet",
    "Max packet length to send to or receive from the server",
    SESSION_VAR(max_allowed_packet), CMD_LINE(REQUIRED_ARG),
    VALID_RANGE(1024, 1024 * 1024 * 1024), DEFAULT(64 * 1024 * 1024),
    BLOCK_SIZE(1024), NO_MUTEX_GUARD, NOT_IN_BINLOG,
    ON_CHECK(check_max_allowed_packet));
```

```cpp
// sql/sys_vars.cc
static Sys_var_ulong Sys_net_buffer_length(
    "net_buffer_length", "Buffer length for TCP/IP and socket communication",
    SESSION_VAR(net_buffer_length), CMD_LINE(REQUIRED_ARG),
    VALID_RANGE(1024, 1024 * 1024), DEFAULT(16384), BLOCK_SIZE(1024),
    NO_MUTEX_GUARD, NOT_IN_BINLOG, ON_CHECK(check_net_buffer_length));
```

```cpp
// include/mysql_com.h
#define MAX_PACKET_LENGTH (256L * 256L * 256L - 1)   // = 16777215，单个协议包上限；更大的值拆多包
```

| 量 | 默认 / 上限 | 说明 |
|---|---|---|
| 类型上限（`LONGBLOB`） | 4294967295 字节 | 由 `packlength=4` 决定 |
| `max_allowed_packet` | 默认 **64MB**，范围 1KB ~ 1GB | 一条语句/一行数据的传输上限；**超过则 `ER_NET_PACKET_TOO_LARGE`** |
| 单个协议包 | 16777215 字节（16MB-1） | 超过就拆成多包，对应用透明 |
| `net_buffer_length` | 默认 **16KB** | 只是**初始 buffer 大小**（可增长到 `max_allowed_packet`），**不是上限**——这是另一个常被当成"64KB 限制"的数字 |

### 七、BLOB 与 TEXT / JSON / GEOMETRY 的关系

- **TEXT = 非 bin charset 的 BLOB**：类型码完全相同，仅 `charset` 不同（`sql_show.cc` 里按 charset 决定显示 `blob` 还是 `text`）。
- **JSON**：`Field_json` 继承 `Field_blob`，`pack_length = 4 + 8`（即按 `LONGBLOB` 存），上限 4GB，与 `LONGBLOB` 一致。
- **GEOMETRY**：`Field_geom` 继承 `Field_blob`，同样按 `LONGBLOB` 存。
- **多值索引的 `TYPED_ARRAY`**：`Field_typed_array` 继承 `Field_json`，`calc_pack_length` 也是 4+8 再减掉指针宽度。

```cpp
// sql/field.cc —— calc_pack_length() 中 JSON / GEOMETRY 与 LONGBLOB 同档
    case MYSQL_TYPE_GEOMETRY:
      return 4 + portable_sizeof_char_ptr;
    case MYSQL_TYPE_JSON:
      return 4 + portable_sizeof_char_ptr;
```

表达式层对"未知宽度的字符串"的估宽策略，也是一律往最大档靠：

```cpp
// sql/item.h
  inline void set_data_type_string(uint32 max_l) {
    max_length = max_l * collation.collation->mbmaxlen;
    decimals = DECIMAL_NOT_SPECIFIED;
    if (max_length <= Field::MAX_VARCHAR_WIDTH)
      set_data_type(MYSQL_TYPE_VARCHAR);
    else if (max_length <= Field::MAX_MEDIUM_BLOB_WIDTH)
      set_data_type(MYSQL_TYPE_MEDIUM_BLOB);
    else
      set_data_type(MYSQL_TYPE_LONG_BLOB);
  }
```

> ★ 注意这里**跳过了 `MYSQL_TYPE_BLOB`（65535）这一档**：`Item` 估宽只有 VARCHAR / MEDIUMBLOB / LONGBLOB 三档。所以派生列、函数返回值、预处理语句参数的"推断类型"永远不会是普通 `BLOB`——只有**用户显式写的列定义**才会是 `MYSQL_TYPE_BLOB`。这也从侧面说明 `BLOB` 这一档在 MySQL 内部是个偏"历史遗留"的档位。

---

## 核心调用栈

**DDL：类型与 pack_length 的决定**

```
mysql_prepare_create_table                          sql/sql_table.cc
  ├─ VARCHAR 超 65535 → get_blob_type_from_length()  sql/field.cc   ← ER_AUTO_CONVERT
  ├─ BLOB(N) 显式宽度 → get_blob_type_from_length()  sql/field.cc   ← 自动升档
  ├─ calc_pack_length(MYSQL_TYPE_BLOB, …)            sql/field.cc   ← 2 + 8
  ├─ blob_columns 计数                               sql/sql_table.cc
  ├─ HA_NO_BLOBS 检查 → ER_TABLE_CANT_HANDLE_BLOB    sql/sql_table.cc
  ├─ reclength > max_record_length() → ER_TOO_BIG_ROWSIZE  sql/sql_table.cc
  └─ make_field() → new Field_blob(...)              sql/field.cc
```

**DML：写入与截断**

```
Field_blob::store(const char*, size_t, cs)          sql/field.cc
  ├─ table->blob_storage → store_to_mem()           ← GROUP_CONCAT，按 group_concat_max_len 截断
  └─ store_internal()                               sql/field.cc
       ├─ max_len = max_data_length()               ← (1 << (packlength*8)) - 1
       ├─ length > max_len → store_ptr_and_length(from, max_len)
       │    ├─ 严格模式 → ER_DATA_TOO_LONG
       │    └─ 否则     → WARN_DATA_TRUNCATED（静默截断！）
       ├─ value.alloc(min(max_len, mbmaxlen * length))
       └─ field_well_formed_copy_nchars() → store_ptr_and_length()
```

**读取**

```
Field_blob::val_str(String*, String*)               sql/field.cc
  ├─ get_blob_data()                                ← 从 ptr + packlength 处取出 char*
  └─ get_length(ptr, packlength)                    sql/field.cc   ← uint2korr / uint3korr / uint4korr
```

**引擎侧（仅列名，物理实现见 lob.md）**

```
ha_innobase::write_row → row_insert_for_mysql → row_ins_clust_index_entry
  ├─ rec_get_converted_size() > 半页可用空间 → 挑"外置后节省最多"的变长列外置
  └─ 外置失败 → DB_TOO_BIG_RECORD → ER_TOO_BIG_ROWSIZE（"Row size too large (> …)"）
```

---

## 相关的系统变量

| 变量名 | 默认值 | 作用域 | 说明 |
|---|---|---|---|
| `max_allowed_packet` | 67108864（64MB） | Global/Session | 单条语句/单行传输上限；**常被误认为"类型上限"** |
| `net_buffer_length` | 16384（16KB） | Global/Session | **初始**网络 buffer，可增长；不是上限 |
| `group_concat_max_len` | 1024 | Global/Session | `GROUP_CONCAT` 走 `store_to_mem()` 时的截断阈值 |
| `innodb_page_size` | 16384 | Global（建实例时定） | 决定 InnoDB 记录大小阈值（约半页）与 `REC_MAX_DATA_SIZE` |
| `innodb_default_row_format` | `dynamic` | Global | 决定是否 atomic blobs（行内 20 字节 ref vs 768 字节前缀） |

---

## Misc

### FAQ：MySQL 的 BLOB 到底有没有 64KB 上限？

**有，但那个 64KB 只是四档里的第二档，不是大对象的上限。** 完整事实：

1. `TINYBLOB` ≤ 255、`BLOB` ≤ **65535**、`MEDIUMBLOB` ≤ 16777215、`LONGBLOB` ≤ 4294967295——四个数都由 `packlength`（1/2/3/4 字节长度头）决定，`sql/field.h` 里 `MAX_SHORT_BLOB_WIDTH{65535}` 就是那个 64KB。
2. **`CREATE TABLE t (b BLOB)` 确实只有 64KB**：没给显式宽度就不升档，写入更大的值会截断（非严格模式只给 warning）。这是"64KB 上限"这个说法唯一成立的场合。
3. **给了宽度就自动升档**：`BLOB(100000)` 会被 `get_blob_type_from_length()` 改成 `MEDIUMBLOB`（`sql/sql_table.cc`）。
4. **真正推荐的做法**：不确定就直接用 `LONGBLOB`。server 层的代价几乎为零——`row_pack_length()` 在四档之间只差 3 字节，值都在行外。
5. **别把别的 64KB 当类型上限**：`max_allowed_packet` 默认 64MB、`net_buffer_length` 默认 16KB、InnoDB 记录阈值约 8126（16KB 页），这四个数常和"64KB"混为一谈。

### 术语表

| 术语 | 含义 |
|---|---|
| `packlength` | `Field_blob` 的长度头字节数（1/2/3/4），决定类型上限与行内占用 |
| `pack_length()` | 内存态长度 = `packlength + portable_sizeof_char_ptr`（+8），含指针 |
| `pack_length_no_ptr()` / `row_pack_length()` | 行内真实占用 = `packlength`，落盘的就是这个 |
| `max_data_length()` | `(1 << (packlength * 8)) - 1`，即该列的类型上限 |
| atomic blobs | `ROW_FORMAT=DYNAMIC/COMPRESSED` 下 off-page 列不留行内前缀（只留 20 字节 ref） |

---

## 参考

**官方文档**

- *MySQL 8.0 Reference Manual → 11.7 Data Type Default Values*（BLOB/TEXT 四档与上限）
- *MySQL 8.0 Reference Manual → 8.4.4 The Binary Log*（BLOB 在 binlog 中的长度元数据）
- *MySQL 8.0 Reference Manual → 15.10 InnoDB Row Formats*（DYNAMIC/COMPRESSED 与 768 字节前缀）
- *MySQL 8.0 Reference Manual → B.3.2.4 max_allowed_packet*

**Bug 论坛**

- 未检索到与"四档上限"直接相关的 bug（该行为自 3.23 起即为设计意图，非缺陷）；截断告警的可见性问题多被归入严格模式（`sql_mode`）讨论。

**内核月报 / 技术文章**

- 未额外引用；本篇所有结论均以 8.0.39 源码为准。

**相关文档**

- off-page 存储物理层（first page / data page / index entry、部分写、purge）见 [`innodb/physical/lob.md`](../../innodb/physical/lob.md)
- `Field` 类族、`store()` ↔ `val_*()` 值协议全景见 [`server/field.md`](../field.md)
- JSON 的二进制格式与部分更新见 [`server/datatype/json.md`](json.md)
- 内部临时表引擎选择（含 BLOB 为何逼退 MEMORY）见 [`server/query/runtime/07_temptable.md`](../query/runtime/07_temptable.md)
