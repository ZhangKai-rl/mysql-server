# Sequence Engine 深度解析（AliSQL / PolarDB 的非社区特性）

> **源码来源声明**：本篇剖析的是 **AliSQL 的 Sequence Engine**，不是 MySQL 社区版特性。本仓库（8.0.39）里没有 `ha_sequence`、没有 `CREATE SEQUENCE` 语法、没有 `DB_TYPE_SEQUENCE_DB`（实测 `sql_yacc.yy` / `lex.h` / `handler.h` 全部为空）。
> 所有 Sequence 源码取自 **GitHub `alibaba/AliSQL` 的 `AliSQL-5.6-master` 分支**（`sql/ha_sequence.{h,cc}`、`sql/sql_sequence.{h,cc}`），该分支基于 **MySQL 5.6**；`master` 分支基于 8.0.44，但其功能列表未提及 Sequence，**本篇未核实 8.0 分支是否保留**。文中凡引用 AliSQL 代码的块，均标注"AliSQL 5.6"。
>
> **边界**：本篇讲"Sequence 如何借 handler 接口在 server 与 InnoDB 之间实现一个**逻辑引擎**"；社区版的自增列见 [`auto_increment.md`](auto_increment.md)；自治事务所依赖的社区版事务注册机制（`trans_register_ha` / 两阶段提交）见 [`../server/replication/binlog.md`](../server/replication/binlog.md)。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
- [★ 本机制里的工程实现技法](#-本机制里的工程实现技法)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

Sequence 是一个**只有一行记录的对象**：`CREATE SEQUENCE s ...` 创建它，`SELECT s.nextval` 取下一个值。它在 AliSQL 里被实现成一个**逻辑存储引擎**（`ENGINE=SEQUENCE`）：自己不存数据，数据落在一张真正的 InnoDB 表里，引擎层只负责"NEXTVAL 怎么滚动、cache 怎么管"。

### 用途

`AUTO_INCREMENT` 只能给**一张表的一个列**发号，且值由引擎内部决定。Sequence 解决的是它做不到的事：

- 一个号码要被**多张表共用**，或在 INSERT 之前就拿到（先拿号、再拼业务含义的流水号）
- 想把"起始值 / 步长 / 上下界 / 是否循环"作为**对象属性持久化**，而不是散落在 `my.cnf` 里
- 兼容 Oracle / SQL Server 的 `SEQUENCE` 用法，降低迁移成本

### 版本演进

| 时间 | WL | 变化 |
|---|---|---|
| 2017-03-08 | —（AliSQL 自研，**无 MySQL WL 编号**） | AliSQL 开源 Sequence Engine（基于 MySQL 5.6），支持 `CREATE SEQUENCE` 与 `SELECT ... FOR` 取号 |
| 后续 | — | 官方文档提到 `seq.NEXTVAL` / `seq.CURRVAL`（Oracle 风格）与 `SELECT nextval(seq)`（PostgreSQL 风格）；`CURRVAL` 在 2017 年原文里标注为"下一次 release" |
| 社区版 MySQL | — | **至今无 Sequence**（MariaDB 10.3 有独立实现，与本篇无关） |

> ⚠️ 本表只记到能从公开材料核实的事实。AliSQL 5.6 → 8.0 迁移时 Sequence 的实现是否改变，**未核实**（`master` 分支 README 功能列表中没有 Sequence）。

---

## 理论基础

### 设计思想与权衡

**问题**：想要"全局唯一、单调递增、可由数据库保证"的号码，但 MySQL 没有 `SEQUENCE`。2017 年原文列出了当时的两种折中，各有硬伤：

| 折中方案 | 硬伤 |
|---|---|
| 应用 / Proxy 生成 | 状态被带到应用端，**扩容缩容变复杂** |
| 数据库里用模拟表生成（如 Flickr Ticket Server：`REPLACE INTO` + `LAST_INSERT_ID()`） | 需要中间件封装；每次取号都是一次写事务 |

**AliSQL 的选型：做成引擎，而不是做成 SQL 层新语法。** 这个选择决定了整篇的结构：

- **为什么是"逻辑引擎 + 基表"，而不是自己存数据**：原文给的理由是**兼容外围工具**（XtraBackup、mysqldump）。如果 Sequence 自己定义一种存储格式，所有物理备份工具都要改。借 InnoDB 存一行记录，物理备份天然可用，逻辑备份则退化成 `CREATE SEQUENCE` + `INSERT` 组合
- **为什么是"一行表"**：序列的全部状态（当前值、边界、步长、cache、轮数）正好是 9 个整数，一行就够。这也让"修改序列"退化成"更新这一行"

**核心权衡：取号性能 vs 持久化成本**

每次 `NEXTVAL` 都落盘 → 每个号一次事务，慢。所以引入 **cache**：一次从基表预留一批号，之后在内存里发。代价是**重启丢 cache → 跳号**（但不重复）。这与社区版 `AUTO_INCREMENT` 的批量预留（`get_auto_increment` 的 `nb_desired_values`）是同一类权衡。

**第二个权衡：NEXTVAL 不能随事务回滚。** 序列值一旦发出就不能收回（否则两个事务会拿到同一个号）。但"更新基表"又必须落盘。→ 需要一种**脱离当前事务**的写：**自治事务**。社区版 MySQL 没有这个概念，AliSQL 在 `THD` / `handler` 里为它加了一整套上下文（见核心实现）。

### 理论溯源

- **SQL:2003 标准**定义了 `CREATE SEQUENCE`（`START WITH` / `INCREMENT BY` / `MINVALUE` / `MAXVALUE` / `CYCLE`）与 `NEXT VALUE FOR`；Oracle 的 `seq.NEXTVAL` 与 SQL Server 的 `NEXT VALUE FOR seq` 是两种落地。AliSQL 的 `SELECT ... FOR seq` 对应后者的写法。
- **预分配批次（cache）** 是序列生成器的通用手法，Oracle 的 `CACHE n` 同理——"重启丢 cache 导致跳号"在所有实现里是同一个后果。

### 他库对比与演进动机

| | Oracle / PostgreSQL | AliSQL Sequence |
|---|---|---|
| 实现位置 | 内核一等对象 | **逻辑存储引擎** + 一张基表 |
| 取号是否随事务回滚 | 否 | 否（靠自治事务保证） |
| 备份 | 引擎内部 | 基表是真表 → XtraBackup 直接可用 |
| 代价 | — | 需要改 `THD` / `handler` / 事务提交路径来支持自治事务 |

---

## 核心实现

### 主链路

```
CREATE SEQUENCE s ...                    SELECT s.nextval / SELECT * FOR s
   │                                           │
   ▼ 解析层                                    ▼ 解析层 + 优化器
sql_yacc.yy:                               table->sequence_query 置位
  CREATE SEQUENCE_SYM ... opt_sequence       read_set 里是否含 NEXTVAL 位
   → lex->seq_create_info                       │
   → lex->native_create_sequence = true         ▼ 执行：走表扫描
   ▼                                        ha_sequence::rnd_init
prepare_create_sequence                        → sequence_iteration_type 判定 IT_*
   ① adjust_sequence_engine（定基表=InnoDB）   ▼
   ② check_valid（边界合法性）               ha_sequence::rnd_next   ← 引擎主逻辑
   ③ prepare_sequence_fields（生成 9 列）       ├─ 命中 cache：Sequence_share::quick_read
   ▼                                            └─ 未命中：update_and_reload
建表 → ha_sequence::create                           ├─ begin_autonomous
   → 转调基表 InnoDB 的 create                        ├─ 读基表一行
   ▼                                                  ├─ reload_cache 算新一批
sequence_insert：写入初始一行                         ├─ ha_atm_update_row 写回
                                                      └─ commit_autonomous（2PC）
```

### 一、创建：从语法到"一行基表"

#### 1.1 解析层：`CREATE SEQUENCE` 如何被识别

> **先说清这段在做什么**：把 `CREATE SEQUENCE s START WITH 1 ...` 翻译成一个 `Sequence_create_info` 对象挂在 `LEX` 上，同时把语句伪装成 `SQLCOM_CREATE_TABLE`。**不新增 SQL 命令类型**，建表流程整体复用。

AliSQL 5.6 的 `sql_yacc.yy`：

```yacc
| CREATE SEQUENCE_SYM opt_if_not_exists table_ident
  {
    THD *thd= YYTHD;
    LEX *lex= thd->lex;
    // ★ 复用建表命令：sequence 在流程上就是"一张特殊的表"
    lex->sql_command= SQLCOM_CREATE_TABLE;

    // ★ 引擎插件没装就直接拒绝，错误提示 --with-plugin-sequence
    LEX_STRING sequence_name={C_STRING_WITH_LEN("sequence")};
    if (!plugin_is_ready(&sequence_name, MYSQL_STORAGE_ENGINE_PLUGIN))
    {
      my_error(ER_FEATURE_DISABLED, MYF(0), "sequence", "--with-plugin-sequence");
      MYSQL_YYABORT;
    }
    ...
    lex->seq_create_info= new (thd->mem_root) Sequence_create_info();
    lex->native_create_sequence= true;   // ★ 先假定是原生语法
  }
  opt_sequence { Lex->native_create_sequence= true; }
  create2
  {
    ...
    lex->create_info.used_fields&= ~HA_CREATE_USED_ENGINE;
    // ★ 若后面 create2 带了列定义（mysqldump 的 CREATE TABLE 形式），
    //   说明不是原生语法 → 改走 check_sequence_fields 校验
    if (lex->alter_info.create_list.elements > 0)
      lex->native_create_sequence= false;
  }
```

选项子句逐项写入 `Sequence_create_info`：

```yacc
sequence_def:
    MINVALUE_SYM ulong_num   { Lex->seq_create_info->init_value(FIELD_NUM_MINVALUE, $2); }
  | MAX_VALUE_SYM ulong_num  { ...init_value(FIELD_NUM_MAXVALUE, $2); }
  | START_SYM WITH ulong_num { ...init_value(FIELD_NUM_START, $3); }
  | INCREMENT_SYM BY ulong_num { ...init_value(FIELD_NUM_INCREMENT, $3); }
  | CACHE_SYM ulong_num      { ...init_value(FIELD_NUM_CACHE, $2); }
  | NOCACHE_SYM              { ...init_value(FIELD_NUM_CACHE, 0); }
  | CYCLE_SYM                { ...init_value(FIELD_NUM_CYCLE, 1); }
  | NOCYCLE_SYM              { ...init_value(FIELD_NUM_CYCLE, 0); }
```

三点：

1. **`native_create_sequence` 是两种建法的开关**：原生 `CREATE SEQUENCE`（要自动生成 9 列）与 mysqldump 回放的 `CREATE TABLE ... ENGINE=Sequence`（列已在语句里，只需校验）。这也解释了官方文档里"不支持建表时指定 Sequence 引擎"与"兼容 mysqldump 的建表方式"字面矛盾的原因——**后者走的是 `native_create_sequence=false` 的校验分支**
2. **`NOCACHE` 就是 `cache=0`**，没有单独状态
3. 所有选项值都用 `ulong_num` 解析 → **序列值域是无符号 64 位**（见后文的坑）

#### 1.2 默认值与合法性校验

> **先说清这段在做什么**：`Sequence_create_info` 先用默认值初始化，用户的选项逐项覆盖，最后统一校验。校验函数同时被"建表时"和"每次 reload cache 时"调用。

```cpp
// AliSQL 5.6  sql_sequence.cc
void Sequence_create_info::init_default()
{
  values[FIELD_NUM_CURRVAL]=   0;
  values[FIELD_NUM_NEXTVAL]=   0;
  values[FIELD_NUM_MINVALUE]=  1;
  values[FIELD_NUM_MAXVALUE]=  ULONGLONG_MAX;   // ★ 默认上界是 2^64-1，不是 BIGINT 的 2^63-1
  values[FIELD_NUM_START]=     1;
  values[FIELD_NUM_INCREMENT]= 1;
  values[FIELD_NUM_CACHE]=     10000;           // ★ 默认 cache 10000
  values[FIELD_NUM_CYCLE]=     0;               // 默认不循环
  values[FIELD_NUM_ROUND]=     0;
  ...
}

bool check_sequence_values_valid(ulonglong *items)
{
  /* Rules: 1. maxvalue > start  2. maxvalue >= minvalue
            3. start >= minvalue 4. increment >= 1 */
  if (items[FIELD_NUM_MAXVALUE] >= items[FIELD_NUM_MINVALUE] &&
      items[FIELD_NUM_START] >= items[FIELD_NUM_MINVALUE] &&
      items[FIELD_NUM_INCREMENT] >= 1 &&
      items[FIELD_NUM_MAXVALUE] > items[FIELD_NUM_START])
    DBUG_RETURN(FALSE);        // 合法
  DBUG_RETURN(TRUE);
}
```

两个值得记住的点：

- **规则 `maxvalue > start`（严格大于）**：`START WITH 5 MAXVALUE 5` 是非法的，即便只发一个号也不行。这与 Oracle 允许 `START = MAXVALUE` 不同
- **校验函数被复用**：除了建表时（`Sequence_create_info::check_valid`），`reload_cache` 里还要再调一次——源码注释写得直白：*"If someone update the table directly, need this check again"*。因为基表是真表，用户可以绕过引擎直接 `UPDATE`，所以**引擎不能信任基表里的值**

#### 1.3 九列表结构与基表引擎

```cpp
// AliSQL 5.6  sql_sequence.cc
ST_SEQ_FIELD_INFO seq_fields[]=
{
  {"currval",   "21", FIELD_NUM_CURRVAL,   MYSQL_TYPE_LONGLONG, {"current value"}},
  {"nextval",   "21", FIELD_NUM_NEXTVAL,   MYSQL_TYPE_LONGLONG, {"next value"}},
  {"minvalue",  "21", FIELD_NUM_MINVALUE,  ...},
  {"maxvalue",  "21", FIELD_NUM_MAXVALUE,  ...},
  {"start",     "21", FIELD_NUM_START,     ...},
  {"increment", "21", FIELD_NUM_INCREMENT, ...},
  {"cache",     "21", FIELD_NUM_CACHE,     ...},
  {"cycle",     "21", FIELD_NUM_CYCLE,     ...},
  {"round",     "21", FIELD_NUM_ROUND,     ...},
  {NULL, ...}        // 哨兵
};
```

`prepare_sequence_fields` 遍历这个数组，为每项生成一个 `NOT NULL` 的 `MYSQL_TYPE_LONGLONG` 列，塞进 `lex->alter_info.create_list`——**后续建表流程完全不知道这是 Sequence**。

基表引擎由 `adjust_sequence_engine` 决定：

```cpp
LEX_STRING engine_name= {C_STRING_WITH_LEN("InnoDB")};   // ★ 硬编码 InnoDB
plugin_ref plugin= ha_resolve_by_name(thd, &engine_name, false);
...
lex->create_info.db_type= engine;
lex->create_info.used_fields|= HA_CREATE_USED_ENGINE;
lex->seq_create_info->base_db_type= engine;   // 记入 Sequence 自己的信息
```

源码里的 `TODO: support more storage engine. Default: InnoDB storage engine.` 说明**基表引擎被硬编码为 InnoDB**，原文提到的 MyISAM 目前并不可选。

#### 1.4 写入初始一行：`sequence_insert`

```cpp
// AliSQL 5.6  sql_sequence.cc
bool sequence_insert(THD *thd, LEX *lex, TABLE_LIST *table_list)
{
  ...
  /* Sequence values will be replicated as a statement like 'create sequence'.
     So clear row binlog format temporaryly. */
  if ((save_binlog_row_based= thd->is_current_stmt_binlog_format_row()))
    thd->clear_current_stmt_binlog_format_row();     // ★ 此行不进 binlog 的 ROW 事件

  /* The sequence creation will cause implicit commit. */
  close_thread_tables(thd);
  thd->mdl_context.release_transactional_locks();    // 先提交建表，再重新打开

  table_list->mdl_request.init(MDL_key::TABLE, ..., MDL_SHARED_WRITE, MDL_TRANSACTION);
  if (open_and_lock_tables(thd, table_list, FALSE, MYSQL_LOCK_IGNORE_TIMEOUT)) ...

  table= table_list->table;
  DBUG_ASSERT(table->s->db_type() == sequence_hton);   // ★ 表层面的引擎是 sequence 包装层

  // 按 seq_fields 逐列写入 Sequence_create_info 里的值
  field_info= seq_fields;
  while (field_info->field_name)
  {
    field_value= seq_create_info->get_value(field_info->field_num);
    table->field[field_info->field_num]->store((longlong)(field_value), true);
    field_info++;
  }

  /* Write into the sequence inited row. */
  if ((error= table->file->ha_write_row(table->record[0]))) { ... }
  trans_commit_stmt(thd);
  trans_commit_implicit(thd);
  ...
}
```

要点：

1. **建表 + 写初始行是两步**：先 `create` 出空表，提交（隐式提交），再重新打开、`ha_write_row` 写一行。中间有 `close_thread_tables` + `release_transactional_locks`
2. **写行前清掉 ROW binlog 格式**：注释说明——复制靠 `CREATE SEQUENCE` 这条**语句**重放来初始化备库的那一行，而不是靠 ROW 事件。这是 `Query_event` 复制的原因
3. 这里 `ha_write_row(table->record[0])` 正是[`data_repr.md`](../infra/structure/data_repr.md)「二、跨层边界」里讲的 `buf == record[0]` 路径——Sequence 引擎的 `write_row` 再把它原样转给基表的 `ha_write_row`

### 二、取号：`rnd_next` 里的 NEXTVAL 滚动

#### 2.1 数据结构：`Sequence_share` 与 `ha_sequence`

> **先说清这两个类各管什么**：`Sequence_share` 是**每个序列一份、所有会话共享**的内存状态（含 cache 和一把 mutex）；`ha_sequence` 是**每个会话每次打开表一份**的 handler 对象，持有指向基表 handler 的指针 `m_file`。

```cpp
// AliSQL 5.6  ha_sequence.h
class Sequence_share
{
  ulonglong caches[FIELD_NUM_END];   // 9 个字段的内存副本
  ulonglong cache_end;               // ★ cache 的上界，只存这一个值
public:
  bool seq_initialized;
  ulonglong sequence_version;        // DROP/ALTER 时递增，用来作废各会话的 CURRVAL 缓存
  mysql_mutex_t seq_mutex;           // ★ 保护 cache 的互斥锁，所有取号串行
  bool cache_valid;
  uint ref_count;
  const char *table_name;            // db_name + table_name
  ...
  enum enum_cache_state quick_read(TABLE *table, ulonglong *local_values);
  int  reload_cache(TABLE *table, enum enum_cache_state state, bool *changed);
};

class ha_sequence : public handler
{
  handler *m_file;                   // ★ 基表的 handler（InnoDB）
  Sequence_share *share;
  ulong start_of_scan;               // 控制"只有第一行有效"
  enum enum_seq_iteration m_it_type; // 本次查询的取号类型
  ...
};
```

**cache 为什么只存一个 `cache_end`**：官方文档里说"cache size 为 20 时，并不是缓存了 20 个值"，源码印证——`caches[]` 存的是**当前游标位置**（`caches[NEXTVAL]`），`cache_end` 是**这批的上界**。发号只是 `nextval += increment`，不需要把 20 个值都放进内存。

三个状态枚举：

```cpp
enum enum_cache_state { CACHE_INVALID, CACHE_ROUND_OUT, CACHE_HIT, CACHE_ERROR };
enum enum_seq_iteration {
  IT_NON,          /* Query the sequence base table */
  IT_NEXTVAL,      /* Query nextval */
  IT_NON_NEXTVAL,  /* Query non nextval, maybe currval or others */
};
```

#### 2.2 `rnd_init`：判定这次查询要不要取号

> **先说清这段在做什么**：每次扫描开始时重置 `start_of_scan`，并**判定这是不是一次"取号"**——关键在于读集合里有没有 `nextval` 这一列。

```cpp
// AliSQL 5.6  ha_sequence.cc
int ha_sequence::rnd_init(bool scan)
{
  start_of_scan= 1;
  m_it_type= IT_NON;

  /* Redefine the sequence_query option. */
  if (table->sequence_query)                   // ★ 解析层标记：这是 SELECT ... FOR / .nextval 语法
    m_it_type= sequence_iteration_type(table);

  DBUG_RETURN(m_file->ha_rnd_init(scan));      // 基表也要 init
}

enum enum_seq_iteration sequence_iteration_type(TABLE *table)
{
  if (bitmap_is_set(table->read_set, FIELD_NUM_NEXTVAL))
    DBUG_RETURN(IT_NEXTVAL);
  DBUG_RETURN(IT_NON_NEXTVAL);
}
```

三点：

1. **"是不是取号"由 `table->sequence_query`（解析层标志）和 `read_set` 联合决定**：`SELECT * FROM s`（`FROM`）不置 `sequence_query` → `IT_NON` → **直接读基表、不迭代**；`SELECT nextval FOR s`（`FOR`）置位且 read_set 含 nextval → `IT_NEXTVAL` → 走 cache
2. **这正是 `FROM` 与 `FOR` 语义不同的实现根源**：官方文档里"`FROM` 返回基表数据不迭代，`FOR` 返回迭代后的值"——两者走的是同一个 `rnd_next`，只是 `m_it_type` 不同
3. 注意 `sequence_iteration_type` 只检查 **read_set 里是否有 nextval 位**，文件里**没有**针对 `SELECT ... FOR UPDATE` 的专门逻辑——名字里的 FOR 与 `FOR UPDATE` 无关

#### 2.3 ★ `rnd_next`：引擎主逻辑

> **先说清这个函数在做什么**：它被嵌进表扫描流程里，把"读基表一行"替换成"从 cache 里发一个号"。输入是 `buf`（`record[0]`）；输出是 `buf` 里填好的 9 列。**一次 `SELECT nextval` 只会返回这一行**，由 `start_of_scan` 保证。

函数头注释本身就是设计说明书（原文）：

```
Logics:
  1. Skip sequence cache to scan the based table record if
     a. update;
     b. session set sequence_read_skip_cache=true;
     c. select_from clause;
  2. Only scan the first row that controlled by variable 'start_of_scan'
  3. Lock strategy
     a. lock MDL_SHARE_WRITE on table when query cache
     b. lock global read lock when query cache
     c. lock commit when updating base table.
  4. Transaction
     a. begine autonomous transaction when updating base table.
```

完整函数 + 关键行注释：

```cpp
// AliSQL 5.6  ha_sequence.cc
int ha_sequence::rnd_next(uchar *buf)
{
  int error= 0;
  enum enum_cache_state state;
  THD *thd= ha_thd();
  ulonglong local_values[FIELD_NUM_END];

  // ★ 三种情况绕过 cache，直接读基表：UPDATE（写锁）/ 非取号 / 会话变量显式要求
  if (get_lock_type() == F_WRLCK ||
      m_it_type == IT_NON ||
      thd->variables.sequence_read_skip_cache)
  {
    DBUG_RETURN(m_file->ha_rnd_next(buf));
  }

  if (start_of_scan)                       // ★ 只处理第一行：取号语义上就是单行
  {
    /* step 0: lock sequence table and global read */
    if (lock_sequence_table(thd, table) ||
        check_lock_sequence_table(thd, table))
      DBUG_RETURN(HA_ERR_SEQUENCE_ACCESS_ERROR);

    start_of_scan= 0;

    // 0.1 读 CURRVAL：从会话上下文取，不需要 mutex
    if (m_it_type == IT_NON_NEXTVAL)
    {
      if (fill_sequence_fields_from_thd(thd, table))
        DBUG_RETURN(HA_ERR_SEQUENCE_NOT_DEFINED);   // "not yet defined in current session"
      else
        DBUG_RETURN(0);
    }

    lock_share();                          // ★ 进入共享状态：mutex 保护
    state= share->quick_read(table, local_values);   // Step 1: 快速路径
    switch (state)
    {
      case CACHE_HIT:       goto end;       // 命中就走
      case CACHE_ERROR:     error= HA_ERR_SEQUENCE_ACCESS_ERROR; goto err;
      case CACHE_INVALID:
      case CACHE_ROUND_OUT:                 // ★ 失效 / 用尽：Step 2 重新装载
      {
        if ((error= update_and_reload(buf, state))) goto err;

        share->set_valid(true);
        state= share->quick_read(table, local_values);   // Step 3: 装载后重读
        switch (state)
        {
          case CACHE_HIT:       goto end;
          case CACHE_ROUND_OUT: error= HA_ERR_SEQUENCE_RUN_OUT; goto err;   // ★ 刚装载完仍用尽 = 真的用完了
          default:              error= HA_ERR_SEQUENCE_ACCESS_ERROR; goto err;
        }
      }
    }
  }
  else
    DBUG_RETURN(HA_ERR_END_OF_FILE);       // 第二次调用：结束扫描

err:
  share->set_valid(false);                 // ★ 出错 → 作废 cache
  unlock_share();
  DBUG_RETURN(error);

end:
  unlock_share();
  // ★ 注意：先放锁再填输出，把 mutex 持有时间压到最短
  if (fill_sequence_fields(thd, table, local_values))
    error= HA_ERR_SEQUENCE_ACCESS_ERROR;
  DBUG_RETURN(error);
}
```

五个要点：

1. **三路分流**：`UPDATE` 要读基表真实值；`FROM` 不取号；`sequence_read_skip_cache` 是运维逃生口（直接读基表看真实持久化状态）
2. **`start_of_scan` 实现"单行语义"**：基表可能被用户手工插了多行（`write_row` 注释：*"left rows existed in table are invalid, but still allowed"*），引擎只认第一行，第二次 `rnd_next` 直接返回 EOF
3. **CURRVAL 不碰 mutex**：它读的是**本会话上次 NEXTVAL 的值**，存在 `thd->sequences` 哈希里，天然会话私有。这也是 `Sequence_last_value` 存在的意义
4. **`CACHE_ROUND_OUT` 后再 `quick_read` 仍是 ROUND_OUT → `HA_ERR_SEQUENCE_RUN_OUT`**：装载刚算出的新一批如果连一个号都发不出，就是 NOCYCLE 到顶了
5. **先 `unlock_share()` 再 `fill_sequence_fields`**：填充输出要写 `thd->sequences` 哈希，不需要共享状态，缩短临界区

> **读到这里要知道的一件事**：`lock_sequence_table` / `check_lock_sequence_table` 在 `ha_sequence.cc` 里**只被调用、没被定义**（实测该文件函数清单里没有它们），也不在 `sql_sequence.cc`。我抓取过 `lock.cc` 但内容里同样没有。**它们的实现位置与具体加锁语义，本篇未能核实**。官方原理文章对其效果的描述是：升级 `MDL_SHARE_READ → MDL_SHARE_WRITE`、取全局意向排他 MDL、最后取 COMMIT MDL——这是**文字描述，不是读到的代码**。

#### 2.4 ★ `quick_read`：cache 命中判定

> **先说清这个函数在做什么**：纯内存操作，在 `seq_mutex` 保护下判断 cache 里还有没有号，有就发一个并推进游标。输入是 `Sequence_share::caches[]` 与 `cache_end`；输出是 `local_values[]`（本次发出的 9 个值快照）与一个状态枚举。

```cpp
// AliSQL 5.6  ha_sequence.cc
enum enum_cache_state Sequence_share::quick_read(TABLE *table, ulonglong *local_values)
{
  ulonglong *nextval_ptr=    &caches[FIELD_NUM_NEXTVAL];
  ulonglong *currval_ptr=    &caches[FIELD_NUM_CURRVAL];
  ulonglong *increment_ptr=  &caches[FIELD_NUM_INCREMENT];
  bool last_round;

  mysql_mutex_assert_owner(&seq_mutex);

  if (!cache_valid)
    DBUG_RETURN(CACHE_INVALID);                   // 被作废过：必须重装

  /* If cache_end roll upon maxvalue, then it is last round */
  last_round = (caches[FIELD_NUM_MAXVALUE] == cache_end);   // ★ cache 已经滚到了 maxvalue

  if (!last_round && ulonglong(*nextval_ptr) >= cache_end)
  {
    DBUG_RETURN(CACHE_ROUND_OUT);                 // 普通批次：游标追上上界 → 用尽
  }
  else if (last_round)
  {
    if (*nextval_ptr > cache_end)                 // ★ 最后一批：严格大于才算用尽
      DBUG_RETURN(CACHE_ROUND_OUT);
  }

  /* Retrieve values from cache directly */
  {
    DBUG_ASSERT(*nextval_ptr <= cache_end);
    *currval_ptr= *nextval_ptr;                   // currval = 本次发出的号
    memcpy(local_values, caches, sizeof(caches)); // 快照整个状态给调用方
    if ((cache_end - *nextval_ptr) >= *increment_ptr)
      *nextval_ptr+= *increment_ptr;              // 还装得下下一个 → 正常推进
    else
    {
      *nextval_ptr= cache_end;                    // ★ 装不下了：停在上界，并作废
      cache_valid= false;
    }
  }
  DBUG_RETURN(CACHE_HIT);
}
```

关键在**两种"用尽"判据的差异**，这是最容易看错的地方：

| 批次类型 | 用尽条件 | 为什么 |
|---|---|---|
| 普通批次（`cache_end` 是预留的批末） | `nextval >= cache_end` | `cache_end` 是**下一批的起点**（`reload_cache` 里 `durable[NEXTVAL] = cache_end`），这个值**已经划归下一批**，本批不能发 |
| 最后一批（`cache_end == maxvalue`） | `nextval > cache_end` | `maxvalue` 本身是**合法可发的最后一个号**，所以允许 `nextval == cache_end` 发出，严格大于才算用尽 |

⇒ 同一个变量 `cache_end`，在两种情形下**语义不同**（"排他上界" vs "含端点上界"），靠 `last_round` 区分。这是该函数里最需要读两遍的地方。

另一个隐蔽点：发完最后一个能发的号后，`if ((cache_end - nextval) >= increment)` 为假时 `cache_valid = false`——**主动作废**，让下一次 `quick_read` 返回 `CACHE_INVALID` 而不是 `ROUND_OUT`，从而走统一的"重装"分支。

#### 2.5 ★ `reload_cache`：算下一批并决定写回什么

> **先说清这个函数在做什么**：cache 用尽或失效时，从基表读出**持久化的状态**，算出新一批的起止，并把"下一批的起点"准备成要写回基表的新值。**它不写盘**，只把新值 `store` 进 `record[0]`、并算出 `changed`——写盘由调用方 `update_and_reload` 完成。

```cpp
// AliSQL 5.6  ha_sequence.cc
int Sequence_share::reload_cache(TABLE *table, enum enum_cache_state state, bool *changed)
{
  ulonglong durable[FIELD_NUM_END];
  ...
  mysql_mutex_assert_owner(&seq_mutex);

  /* Read the durable values */
  for (field= table->field, field_info= seq_fields; *field; field++, field_info++)
    durable[field_info->field_num]= (ulonglong)((*field)->val_int());   // 从 record[0] 读基表这一行

  /* If someone update the table directly, need this check again. */
  if (check_sequence_values_valid(durable))
    DBUG_RETURN(HA_ERR_SEQUENCE_INVALID);                               // ★ 不信任基表

  /* Step 1: overlap the cache using durable values */
  for (field_info= seq_fields; field_info->field_name; field_info++)
    caches[field_info->field_num]= durable[field_info->field_num];      // 内存 cache 整体覆盖

  /* Step 2: decide the begin value */
  if (caches[FIELD_NUM_NEXTVAL] == 0)
  {
    if (caches[FIELD_NUM_ROUND] == 0)
      begin= caches[FIELD_NUM_START];       // 首次使用：从 start 开始
    else
      begin= caches[FIELD_NUM_MINVALUE];    // ★ 已循环过：下一轮从 minvalue 开始
  }
  else if (caches[FIELD_NUM_NEXTVAL] == caches[FIELD_NUM_MAXVALUE])
    DBUG_RETURN(HA_ERR_SEQUENCE_RUN_OUT);   // ★ NOCYCLE 到顶的真正报错点
  else
    begin= caches[FIELD_NUM_NEXTVAL];       // 常规：接着基表记录的 nextval 开始

  DBUG_ASSERT(begin <= caches[FIELD_NUM_MAXVALUE]);
  if (begin > caches[FIELD_NUM_MAXVALUE])
    DBUG_RETURN(HA_ERR_SEQUENCE_INVALID);

  /* step 3: calc the left counter to cache */
  longlong left = (caches[FIELD_NUM_MAXVALUE] - begin) / caches[FIELD_NUM_INCREMENT] - 1;

  /* the left counter is less than cache size */
  if (left < 0 || ((ulonglong)left) <= caches[FIELD_NUM_CACHE])
  {
    // ★ 剩余号数不足一整批：把 cache_end 直接设为 maxvalue（最后一批）
    cache_end= caches[FIELD_NUM_MAXVALUE];
    if (caches[FIELD_NUM_CYCLE] > 0)
    {
      durable[FIELD_NUM_NEXTVAL]= 0;        // ★ 循环：写回 0，下次触发 Step 2 的"minvalue 起"
      durable[FIELD_NUM_ROUND]++;           //   并轮数 +1
    }
    else
      durable[FIELD_NUM_NEXTVAL]= caches[FIELD_NUM_MAXVALUE];   // 不循环：写回 maxvalue，下次报 RUN_OUT
  }
  else
  {
    // 常规批：预留 cache+1 个步长
    cache_end= begin + (caches[FIELD_NUM_CACHE] + 1) * caches[FIELD_NUM_INCREMENT];
    durable[FIELD_NUM_NEXTVAL]= cache_end;  // ★ 写回"下一批起点" = 本批上界
    DBUG_ASSERT(cache_end < caches[FIELD_NUM_MAXVALUE]);
  }
  caches[FIELD_NUM_NEXTVAL]= begin;

  /* step 4: Write back durable values*/
  store_record(table, record[1]);           // 旧行存到 record[1]（供 update 对比）
  for (field= table->field, field_info= seq_fields; *field; field++, field_info++)
  {
    (*field)->set_notnull();
    (*field)->store(durable[field_info->field_num], true);   // 新行写进 record[0]
  }
  *changed = compare_records(table);        // ★ 新旧完全一致就不必写盘
  DBUG_RETURN(0);
}
```

这是整套机制的**数学核心**，值得单独拆开：

**"基表里的 nextval" 不等于 "内存里的 nextval"。**

- 内存 `caches[NEXTVAL]`：**游标**，下一个要发的号
- 基表 `durable[NEXTVAL]`：**已预留批次的上界**，即"下一批的起点"

所以重启后从基表读到的 `nextval` 是上一批的上界——**中间没发完的号全部丢弃**，只会跳号、绝不重复。这就是"重启丢 cache"的精确含义，也解释了官方文章 `select * from s`（基表值 30004）与 `select * for s`（20014）相差约一个 cache 的现象。

**几个边界细节**：

1. **`left` 的计算**：`(max - begin) / increment - 1`，是"从 begin 到 max 还能放下几个步长（减 1）"。`left < 0 || left <= cache` 意味着**剩余空间不足一整批**，此时把 `cache_end` 直接设成 `maxvalue`
2. **循环的实现很取巧**：写回 `nextval = 0` 而不是 `minvalue`。下次 `reload_cache` 进入 Step 2 时，`nextval == 0` 且 `round > 0` 就走"从 `minvalue` 开始"分支。⇒ **`0` 在这里是一个"需要回绕"的哨兵值**，同时意味着 `minvalue` 不能是 0 才不会和"首次使用"混淆（`round` 字段区分了两者）
3. **`ulonglong` 全程无符号**：`seq_fields` 里列类型是 `MYSQL_TYPE_LONGLONG`（有符号 `bigint`），但代码里用 `ulonglong` 存取，`store(value, true)` 第二个参数 `true` = `unsigned_val`。对照社区版 `Field_longlong::store`（本仓库 `sql/field.cc`）：

```cpp
if (nr < 0) {
  /* if field is unsigned and value is signed (< 0) or
     if field is signed and value is unsigned we have an overflow */
  if (is_unsigned() != unsigned_val) {
    nr = is_unsigned() ? (ulonglong)0 : (ulonglong)LLONG_MAX;   // ★ 有符号列存 > 2^63 的无符号值 → 截断成 LLONG_MAX
    set_warning(...ER_WARN_DATA_OUT_OF_RANGE...);
    error = TYPE_WARN_OUT_OF_RANGE;
  }
}
```

⇒ **推论（未实测）**：默认 `MAXVALUE` 是 `ULONGLONG_MAX`，但基表列是**有符号** `bigint(21)`。把大于 `2^63-1` 的值 `store` 进去会被截断成 `LLONG_MAX` 并告警。所以官方文档兼容写法里的 `maxvalue = 9223372036854775807` 才是**实际可用的上界**。这条是我根据两段源码推出的结论，没有在真实 AliSQL 实例上验证。

#### 2.6 `update_and_reload`：自治事务里的"读—算—写"

> **先说清这个函数在做什么**：把"读基表 → `reload_cache` 算新值 → 写回基表 → 提交"这四步**包在一个自治事务里**，使这次基表更新独立于调用者的事务——调用者回滚，已发的号也不收回。

```cpp
// AliSQL 5.6  ha_sequence.cc
int ha_sequence::update_and_reload(uchar *buf, enum enum_cache_state state)
{
  int error= 0;
  bool changed;
  MY_BITMAP *save_read_set, *save_write_set;

  /* Save read/write bitmap set */
  save_read_set= table->read_set;  save_write_set= table->write_set;
  table->read_set= &m_read_set;    table->write_set= &m_write_set;   // ★ 临时换成"全列"位图

  /* Step 1 begin the autonomous transaction */
  if ((error= begin_autonomous())) goto err;

  /* Step 2: query data */
  if ((error= m_file->ha_rnd_next(buf))) goto err_trans;             // 读基表唯一那行

  /* Step 3: flush cache and ready data */
  if ((error= share->reload_cache(table, state, &changed))) goto err_trans;

  /* Step 4: write back new data */
  if (changed)
  {
    if ((error= m_file->ha_atm_update_row(table->record[1], table->record[0])))
      goto err_trans;
    /* Step 5: commit autonomous transaction */
    if ((error= commit_autonomous())) goto err_trans;
  }

err_trans:
  end_autonomous();                         // ★ 无论成败都收尾（还原上下文）
err:
  table->write_set= save_write_set;         // 还原位图
  table->read_set= save_read_set;
  DBUG_RETURN(error);
}
```

两点：

1. **临时换位图**：外层查询的 `read_set` 只含 `nextval` 一列，而 `reload_cache` 要读写全部 9 列，所以用引擎自己预建的 `m_read_set` / `m_write_set` 顶替，函数末尾还原。⇒ 这是"在别人的 `TABLE` 上做自己的事"必须做的位图保护
2. **`changed == false` 时跳过写盘**：新旧行一致说明没有需要持久化的变化，直接收尾。注意此时 `commit_autonomous` 也没调用，但 `end_autonomous` 仍调用——还原上下文与是否提交无关

#### 2.7 ★ 自治事务：`begin / commit / end_autonomous`

> **先说清这三个函数在做什么**：在**不影响调用者当前事务**的前提下，临时开一个独立事务（含 binlog 上下文）去更新基表，更新完用两阶段提交落盘，最后恢复调用者的事务上下文。

```cpp
// AliSQL 5.6  ha_sequence.cc
int ha_sequence::begin_autonomous()
{
  THD *thd= ha_thd();
  /* Firstly backup binlog_cache and based_table engine trx, then we can begin autonomous transaction. */
  if (thd->begin_autonomous_binlog())          // ① 备份 binlog 事务缓存，开新的
    return HA_ERR_SEQUENCE_ACCESS_ERROR;

  if ((error= m_file->begin_autonomous_trans()))   // ② 备份基表引擎的事务上下文，开新的
  {
    thd->end_autonomous_binlog();              // ★ 第二步失败要回退第一步
    return error;
  }
  return 0;
}

int ha_sequence::commit_autonomous()
{
  THD *thd= ha_thd();
  /* autonomous transaction commit process */
  ha_coalesce_atm_trx(thd);                    // 统计参与者里有几个是读写的
  error= ha_prepare_low(thd, true);            // ★ 2PC 第一阶段：引擎 prepare
  if (error || (error = tc_log->commit(thd, true)))   // ★ 2PC 第二阶段：写 binlog + 引擎 commit
  {
    ha_rollback_trans(thd, true);
    return HA_ERR_SEQUENCE_ACCESS_ERROR;
  }
  return 0;
}

int ha_sequence::end_autonomous()
{
  m_file->end_autonomous_trans();              // 还原基表引擎的事务上下文
  thd->end_autonomous_binlog();                // 还原 binlog 上下文
  DBUG_RETURN(FALSE);
}
```

三点：

1. **"自治"靠的是备份—替换—还原三步**：`begin` 备份调用者的 binlog 缓存与引擎事务上下文并换上新的，`end` 还原。THD 里为此新增了 `atm_ctx` 成员（`thd_atm_ha_data` / `thd_set_atm_lock_type` 等 C 接口在 AliSQL 的 `sql_class.cc` 里）
2. **提交走完整的 2PC（`ha_prepare_low` → `tc_log->commit`）**：因为基表更新要写 binlog，InnoDB 与 binlog 之间必须保证一致。这与社区版 `ha_commit_trans` 里 `tc_log->prepare` + `tc_log->commit` 的路径相同——只是在自治上下文里调用
3. **注册参与者的方式不同**：AliSQL 新增了 `trans_register_autonomous_ha(thd, all, ht, binlog)`，把 `Ha_trx_info` 放进 **`thd->atm_ctx.ha_data`** 而不是普通的 `thd->ha_data[slot].ha_info`，并断言 `!ha_info->is_started()`。对照社区版 `trans_register_ha`（本仓库 `sql/handler.cc`）注册进 `thd->ha_data[ht->slot].ha_info`——**两个独立的参与者容器**，这就是"自治"在数据结构上的体现

> **本篇未核实**：`handler::begin_autonomous_trans()` / `end_autonomous_trans()` / `ha_atm_update_row()` 在 InnoDB 侧（`ha_innodb.cc` / `trx0trx.cc`）的实现——我抓取了 `handler.cc` 与 `sql_class.cc`，内容里有 `ha_coalesce_atm_trx` 与 `thd_atm_*` 系列，但**InnoDB 如何响应 `begin_autonomous_trans`**（是新建 `trx_t`？还是复用并暂存？）的源码我没有读到。"备份当前基表引擎的事务上下文"这句来自 2017 年原文的文字描述。

### 三、会话级 CURRVAL：`thd->sequences`

> **先说清这段在做什么**：`CURRVAL` 的语义是"**本会话**上次 `NEXTVAL` 取到的值"。每次取号成功，把那次的 9 个值快照存进当前会话的哈希，之后 `CURRVAL` 直接从这里读，不碰共享状态。

```cpp
// AliSQL 5.6  ha_sequence.cc
bool ha_sequence::fill_sequence_fields(THD *thd, TABLE *table, ulonglong *local_values)
{
  key= table->s->table_cache_key.str;        // ★ 用 "db\0table\0" 作为哈希 key
  length= table->s->table_cache_key.length;

  // 在 thd->sequences 里找这个序列的条目，没有就新建
  if (!(entry= my_hash_search(&thd->sequences, key, length))) { ... new Sequence_last_value(...); my_hash_insert(...); }

  // 把 local_values 同时写进 ① 输出行（record[0]）② 会话条目
  for (field= table->field, field_info= seq_fields; *field; field++, field_info++)
  {
    ulonglong value= local_values[field_info->field_num];
    (*field)->set_notnull();
    (*field)->store(value, true);
    entry->values[field_info->field_num]= value;
  }
  entry->sequence_version= share->sequence_version;     // ★ 记下取号时的版本
}

bool ha_sequence::fill_sequence_fields_from_thd(THD *thd, TABLE *table)
{
  if (!(entry= my_hash_search(&thd->sequences, key, length)))
    return TRUE;                                         // 本会话没取过号 → 报 NOT_DEFINED

  if (entry->sequence_version != share->sequence_version)
  {
    my_hash_delete(&thd->sequences, entry);              // ★ 序列被 DROP/ALTER 过 → 会话缓存作废
    return TRUE;
  }
  ... // 从 entry->values 填回输出行
}
```

三点：

1. **哈希在 `THD` 构造里初始化**（`my_hash_init(&sequences, ..., get_sequence_last_key, free_sequence_last, 0)`），在 `THD::cleanup()` 与 `THD::change_user()` 里释放/重建——生命周期与会话严格一致
2. **`sequence_version` 的作用**：DROP 后重建同名序列，会话里旧的 `CURRVAL` 缓存必须失效，否则读到"上一个同名序列"的值。这就是 `Sequence_share::sequence_version` 注释写的 *"In order to invalid the THD sequence when sequence is dropped or altered"*
3. 这就是官方文档里那条**报错 `Sequence 'xxx' is not yet defined in current session`** 的源头：`HA_ERR_SEQUENCE_NOT_DEFINED`

### 四、引擎插件骨架：一个"不存数据"的 handler

> **先说清这段在做什么**：`ha_sequence` 是一个标准的 `handler` 子类，但每个方法几乎都是"转给 `m_file`"。它能工作靠的是 `handlerton` 里几个标志位，把自己从各种通用功能里排除出去。

```cpp
// AliSQL 5.6  ha_sequence.cc
static int sequence_initialize(void *p)
{
  handlerton *sequence_hton= (handlerton *)p;
  sequence_hton->state=   SHOW_OPTION_YES;
  sequence_hton->db_type= DB_TYPE_SEQUENCE_DB;
  sequence_hton->create=  sequence_create_handler;
  sequence_hton->panic=   sequence_end;
  // ★ 四个标志位：把自己藏起来、禁掉不适用的功能
  sequence_hton->flags=   HTON_HIDDEN | HTON_TEMPORARY_NOT_SUPPORTED |
                          HTON_ALTER_NOT_SUPPORTED | HTON_NO_PARTITION;
  ...
}
```

这四个标志在**社区版 8.0.39 的 `sql/handler.h` 里都存在**（实测 `HTON_HIDDEN` 等），所以这是对既有扩展点的**正常使用**，不是改了内核：

| 标志 | 社区版注释 | 对 Sequence 的含义 |
|---|---|---|
| `HTON_HIDDEN` | Engine does not appear in lists | `SHOW ENGINES` 里不出现；`ENGINE=SEQUENCE` 不让用户直接指定 |
| `HTON_ALTER_NOT_SUPPORTED` | Engine does not support alter | 禁止 `ALTER TABLE` 改 Sequence 表结构 |
| `HTON_TEMPORARY_NOT_SUPPORTED` | — | 不允许临时 Sequence |
| `HTON_NO_PARTITION` | You can not partition these tables | 不允许分区 |

`ha_sequence::open` / `create` 的写法体现了"逻辑引擎"的本质：

```cpp
int ha_sequence::open(const char *name, int mode, uint test_if_locked)
{
  if (!(share= get_share(name))) return HA_ERR_INITIALIZATION;   // 取/建 Sequence_share
  if (get_from_handler_file(name, &table->mem_root))             // ★ 构造出基表 handler（m_file）
  { close_share(share); return HA_ERR_INITIALIZATION; }
  if ((error= m_file->ha_open(table, name, mode, test_if_locked))) // ★ 基表真正打开
  { close_share(share); ... }
  ...
}
```

`write_row` / `update_row` 同样只是包一层：

```cpp
int ha_sequence::write_row(uchar *buf)
{
  lock_share();
  tmp_disable_binlog(thd);       // ★ binlog 由 m_file 引擎决定，这里关掉避免重复记
  share->set_valid(false);       // ★ 任何对基表的直接写都作废 cache
  error= m_file->ha_write_row(buf);
  reenable_binlog(thd);
  unlock_share();
}
```

`share->set_valid(false)` 是**缓存一致性的关键**：只要有人通过 SQL 直接改了基表（INSERT / UPDATE），内存 cache 立刻作废，下次取号强制重新装载（并重新校验）。这对应头文件注释的 CACHE RULES 第 3 条：*"Invalid the caches if any update on based table."*

---

## ★ 本机制里的工程实现技法

### 一、模板方法 + 逻辑引擎：用 handler 接口"代理"另一个引擎

`ha_sequence` 没有自己的存储，所有 `handler` 虚函数都**转发给 `m_file`**，只在少数几个点插入自己的逻辑（`rnd_init` 判定类型、`rnd_next` 取号、`write_row` 作废 cache）。这是对"插件式存储引擎"这一扩展点最彻底的利用——**不改 server 一行核心逻辑，就加了一种对象**。

代价也很明确：`handler` 接口本身没有"自治事务"的概念，所以 AliSQL 不得不去改 `THD`（加 `atm_ctx`）、`handler`（加 `begin_autonomous_trans` / `ha_atm_update_row`）、`ha_commit_trans`（加 `trans_register_autonomous_ha`）。**这一部分是对内核的侵入式修改，也是 Sequence 无法作为"纯插件"移植到社区版的根本原因。**

### 二、"哨兵值"驱动的状态机

`reload_cache` 里把 `nextval = 0` 当作"需要回绕"的哨兵，配合 `round` 字段区分"首次"与"已循环"；`quick_read` 里 `cache_valid = false` 当作"主动作废"的信号，统一了"用尽"和"失效"两条路径。**用数据值而非额外状态位来编码状态**，好处是状态天然持久化（基表里就有），不需要另存一个"当前处于哪种状态"的字段。

### 三、"先放锁再填输出"的临界区压缩

`rnd_next` 在 `end:` 标签处先 `unlock_share()`，再调 `fill_sequence_fields` 写输出。因为后者只访问会话私有的 `thd->sequences` 和自己的 `record[0]`，不需要共享状态。**所有取号串行在同一把 mutex 上**（官方文档明确写了"cache 访问由 mutex 串行化"），所以这一把锁的持有时间直接决定了吞吐上限——这个微小的重排就是在压它。

---

## Misc

### 常见误解

| 误解 | 事实 |
|---|---|
| "`cache 20` 就是内存里存了 20 个号" | 只存一个游标 + 一个 `cache_end` 上界；发号是 `nextval += increment` |
| "`SELECT * FROM s` 也会取号" | 不会。`FROM` → `IT_NON` → 读基表；只有 `FOR` / `.nextval` 才迭代 |
| "NEXTVAL 随事务回滚会退号" | 不会。基表更新在自治事务里独立提交 |
| "重启后序列会重复发号" | 不会，只会**跳号**：基表存的是"已预留批次的上界" |
| "基表可以用 MyISAM" | 原文说可以，但 5.6 源码 `adjust_sequence_engine` **硬编码 InnoDB** |
| "社区版 MySQL 8.0 能用" | 不能。本仓库 8.0.39 源码中无任何 Sequence 符号 |
| "`CURRVAL` 是全局的" | 会话级，存在 `thd->sequences` |

### 已知限制（来自官方文档与源码）

1. 不支持子查询与 join
2. `FOR` 只对 Sequence 表有效，对普通表无效
3. 所有 Sequence **不支持 Query Cache**（5.6 才有此限制；8.0 已删除 Query Cache）
4. 取号经 `seq_mutex` 串行，单序列吞吐有上限
5. `READ ONLY` 状态下取号被阻塞（因为取号会触发基表更新）
6. 5.6 源码中默认 `MAXVALUE = ULONGLONG_MAX` 与有符号 `bigint` 列存在潜在不一致（见 2.5 节推论，**未实测**）

### 本篇未核实项（如实列出）

| 项 | 状态 |
|---|---|
| `lock_sequence_table` / `check_lock_sequence_table` 的定义与加锁细节 | 函数只在 `rnd_next` 中被调用；`ha_sequence.cc`、`sql_sequence.cc`、`lock.cc` 三个文件均未找到定义 |
| InnoDB 侧 `begin_autonomous_trans` 的实现 | 未读到 `ha_innodb.cc` / `trx0trx.cc` |
| `ALTER SEQUENCE` / `DROP SEQUENCE` 语法 | 官方文档与 2017 原文均**未提及**；`sequence_version` 注释提到 "dropped or altered"，但 ALTER 的实现未找到 |
| `SELECT s.nextval FROM dual` / `seq.NEXTVAL` 的解析路径 | 2017 年 5.6 `sql_yacc.yy` 中已有 `NEXTVAL_SYM` / `CURRVAL_SYM` 词法，但其产生式未读到（抓取被截断） |
| AliSQL 8.0 分支是否保留 Sequence | 未核实（`master` README 未提及） |
| 本文所有"推论"类结论 | 已逐处标注，未在真实 AliSQL 实例上验证 |

---

## 参考

**一手材料**

- AliSQL 开源仓库：`https://github.com/alibaba/AliSQL`，分支 `AliSQL-5.6-master`（Sequence 源码）
- 内核月报 / 阿里云开发者社区：《AliSQL · 开源 · Sequence Engine》（2017-03-08，作者 db匠），`https://developer.aliyun.com/article/71976`
- 阿里云帮助中心：PolarDB-X 标准版《Sequence Engine》，`https://help.aliyun.com/zh/polardb/polardb-for-xscale/sequence-engine`

**本仓库内对照**

- 社区版自增列：[`auto_increment.md`](auto_increment.md)（同类问题"预留一批值"的另一种解法）
- handler 接口边界与 `buf == record[0]`：[`../infra/structure/data_repr.md`](../infra/structure/data_repr.md)
- 社区版事务注册 / 2PC：[`../server/replication/binlog.md`](../server/replication/binlog.md)
