# SHOW 命令族：机制、代价与逐命令解读

> **边界**：本篇讲 **SHOW 命令族**（除 `SHOW PROCESSLIST` 外）。
> - `SHOW PROCESSLIST` 详见 [`processlist.md`](processlist.md)（四入口对比，本篇只一句带过）
> - 状态变量的体系与 counter/gauge 分类见 [`status_variables.md`](status_variables.md)
> - PFS 事件表族见 [`pfs/pfs_events.md`](pfs/pfs_events.md)
>
> **一句话**：8.0 里多数 SHOW 已不是"独立实现"，而是被**改写成对 PFS 表或 DD system view 的一次 SELECT**——理解这点才能判断代价。

## 目录

- [一、概述](#一概述)
- [二、★ 实现机制：两条改写路径](#二-实现机制两条改写路径)
- [三、权限模型](#三权限模型)
- [四、★ `SHOW ENGINE INNODB STATUS`](#四-show-engine-innodb-status)
- [五、其余 SHOW 命令逐个](#五其余-show-命令逐个)
- [六、可观测性](#六可观测性)
- [七、★ 工程实现技法](#七-工程实现技法)
- [八、Misc（易混淆点）](#八misc易混淆点)
- [参考](#参考)

---

## 一、概述

### 是什么

`SHOW` 是 MySQL 最古老、最常用的观测入口。8.0 里它们的实现方式分三类：

| 类型 | 例子 | 特点 |
|---|---|---|
| **改写成 PFS 表 SELECT** | `SHOW STATUS` / `SHOW VARIABLES` | 走 PFS 物化流程 |
| **改写成 DD system view SELECT** | `SHOW TABLES` / `SHOW COLUMNS` / `SHOW INDEX` | 走 DD + I_S |
| **引擎/专用实现（无 plan）** | `SHOW ENGINE INNODB STATUS` / `SHOW BINLOG EVENTS` | 引擎自己输出自由文本 |

### 用途

- 人工排障的第一反应入口
- 很多监控脚本的历史依赖
- ⚠️ 但**部分 SHOW 代价很高**，不适合高频采集

### 版本演进（源码级）

- 8.0 把大量 I_S 表改为 **DD（Data Dictionary）上的 system view**，SHOW 直接改写成对这些 view 的 SELECT（权威清单见第二节的 `CF_SHOW_USES_SYSTEM_VIEW`）
- `SHOW PROFILES` 已在**解析阶段** push `ER_WARN_DEPRECATED_SYNTAX`（官方替代是 PFS）
- `SHOW ENGINE INNODB MUTEX`：**语法与实现都还在**，但输出依赖 latch monitor（默认关），且 SEMAPHORES 段的 spin 计数已恒为 0（见 4.7）⇒ 实用价值很低

---

## 二、★ 实现机制：两条改写路径

### 路径 A：改写成 PFS 表

`sql/sql_show_status.cc` 的注释原文：

```c
/**
  Build a replacement query for SHOW STATUS.
  When the parser accepts the following syntax:
    SHOW GLOBAL STATUS
  the parsed tree built for this query is in fact:
    SELECT * FROM
             (SELECT VARIABLE_NAME as Variable_name, VARIABLE_VALUE as Value
              FROM performance_schema.global_status) global_status
  ...
*/
```

四个入口函数：

```c
Query_block *build_show_session_status(...)   { table_name = "session_status"; ... }
Query_block *build_show_global_status(...)    { table_name = "global_status";  ... }
Query_block *build_show_session_variables(...) { table_name = "session_variables"; ... }
Query_block *build_show_global_variables(...)  { table_name = "global_variables"; ... }
```

⚠️ **`SHOW VARIABLES` 改写成的是 `performance_schema.global_variables` / `session_variables`，不是 `variables_info`**（后者是另一回事，见 `status_variables.md`）。

建完 parse tree 后 `sql_command` 会被**改回原 SHOW 命令** ⇒ 慢日志/审计里看到的仍是 `SHOW STATUS`。

### 路径 B：改写成 DD system view

`sql/dd/info_schema/show.cc`，命名空间 `dd::info_schema`，函数都以 `// Build a substitute query for SHOW XXX.` 开头：

| SHOW | 目标 system view |
|---|---|
| `SHOW CHARACTER SET` | `CHARACTER_SETS` |
| `SHOW COLLATION` | `COLLATIONS` |
| `SHOW DATABASES` | `SCHEMATA` |
| `SHOW TABLES` / `SHOW TABLE STATUS` | `TABLES`（靠 `include_status_fields` 布尔区分） |
| `SHOW COLUMNS/FIELDS` / `DESCRIBE` | `COLUMNS` |
| `SHOW INDEX/KEYS/INDEXES` | **`SHOW_STATISTICS`**（专门给 SHOW 用的视图，不是普通 `STATISTICS`） |
| `SHOW TRIGGERS` | `TRIGGERS` |
| `SHOW EVENTS` | `build_show_events_query` |
| `SHOW PROCEDURE/FUNCTION STATUS` | `build_show_procedures_query` |

统一拼装成 `SELECT * FROM (SELECT <field> AS <Alias> ... FROM <system_view>) <name> [WHERE ... LIKE ...] [ORDER BY ...]`，最后同样把 `sql_command` 改回原 SHOW 命令。

**★ 权威清单（哪些 SHOW 已迁移到 system view）** —— `sql/sql_parse.cc` 的标记位：

```c
  sql_command_flags[SQLCOM_SHOW_CHARSETS]     |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_COLLATIONS]   |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_DATABASES]    |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_TABLES]       |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_TABLE_STATUS] |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_FIELDS]       |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_KEYS]         |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_EVENTS]       |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_TRIGGERS]     |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_STATUS_PROC]  |= CF_SHOW_USES_SYSTEM_VIEW;
  sql_command_flags[SQLCOM_SHOW_STATUS_FUNC]  |= CF_SHOW_USES_SYSTEM_VIEW;
```

**反例（不是 system view）**：`SHOW OPEN TABLES` 走老 I_S schema-table 路径：

```c
Sql_cmd *PT_show_open_tables::make_cmd(THD *thd) {
  ...
  if (prepare_schema_table(thd, lex, nullptr, SCH_OPEN_TABLES)) return nullptr;
```

（其 flags 是 `CF_STATUS_COMMAND | CF_REEXECUTION_FRAGILE | CF_HAS_RESULT_SET`，**没有** `CF_SHOW_USES_SYSTEM_VIEW`）

### 命令对象体系（`sql/sql_show.h`）

```c
class Sql_cmd_show : public Sql_cmd_select {   // 有 plan 的 SHOW
class Sql_cmd_show_noplan : public Sql_cmd_show {  // 无 plan，直接 execute_inner
class Sql_cmd_show_schema_base : ...   // SHOW TABLES/TABLE STATUS/OPEN TABLES/TRIGGERS/EVENTS...
class Sql_cmd_show_table_base  : ...   // SHOW COLUMNS 与 SHOW KEYS 的公共基类
```

---

### 分派点：SHOW 与 SELECT 同组，统一走命令对象

★ `execute_show_*()` **不存在**（`sql/` 下 grep 0 命中）。真实分派在 `mysql_execute_command()`：所有 `SQLCOM_SHOW_*` 与 `SQLCOM_SELECT` **并列在同一 case 组**，统一 `lex->m_sql_cmd->execute(thd)`（`sql/sql_parse.cc:4664-4727`）：

```cpp
    case SQLCOM_SELECT:
    case SQLCOM_DO:
    case SQLCOM_CALL:
...
    case SQLCOM_SHOW_BINLOG_EVENTS:
    case SQLCOM_SHOW_BINLOGS:
    case SQLCOM_SHOW_CHARSETS:
    case SQLCOM_SHOW_COLLATIONS:
    case SQLCOM_SHOW_CREATE_DB:
    case SQLCOM_SHOW_CREATE_EVENT:
    case SQLCOM_SHOW_CREATE_FUNC:
    case SQLCOM_SHOW_CREATE_PROC:
    case SQLCOM_SHOW_CREATE:
    case SQLCOM_SHOW_CREATE_TRIGGER:
    // case SQLCOM_SHOW_CREATE_USER:
    case SQLCOM_SHOW_DATABASES:
    case SQLCOM_SHOW_ENGINE_LOGS:
    case SQLCOM_SHOW_ENGINE_MUTEX:
    case SQLCOM_SHOW_ENGINE_STATUS:
    case SQLCOM_SHOW_ERRORS:
    case SQLCOM_SHOW_EVENTS:
    case SQLCOM_SHOW_FIELDS:
    case SQLCOM_SHOW_FUNC_CODE:
    case SQLCOM_SHOW_GRANTS:
    case SQLCOM_SHOW_KEYS:
    case SQLCOM_SHOW_MASTER_STAT:
    case SQLCOM_SHOW_OPEN_TABLES:
    case SQLCOM_SHOW_PLUGINS:
    case SQLCOM_SHOW_PRIVILEGES:
    case SQLCOM_SHOW_PROC_CODE:
    case SQLCOM_SHOW_PROCESSLIST:
    case SQLCOM_SHOW_PROFILE:
    case SQLCOM_SHOW_PROFILES:
    case SQLCOM_SHOW_RELAYLOG_EVENTS:
    case SQLCOM_SHOW_SLAVE_HOSTS:
    case SQLCOM_SHOW_SLAVE_STAT:
    case SQLCOM_SHOW_STATUS:
    case SQLCOM_SHOW_STORAGE_ENGINES:
    case SQLCOM_SHOW_TABLE_STATUS:
    case SQLCOM_SHOW_TABLES:
    case SQLCOM_SHOW_TRIGGERS:
    case SQLCOM_SHOW_STATUS_PROC:
    case SQLCOM_SHOW_STATUS_FUNC:
    case SQLCOM_SHOW_VARIABLES:
    case SQLCOM_SHOW_WARNS:
...
    case SQLCOM_DROP_SRS: {
      assert(lex->m_sql_cmd != nullptr);

      res = lex->m_sql_cmd->execute(thd);

      break;
    }
```

/* 【注】★ 注意 `SQLCOM_SHOW_SLAVE_STAT` / `SQLCOM_SHOW_SLAVE_HOSTS` **仍在枚举里**——
   说明 `SHOW SLAVE STATUS` 在 8.0.39 仍可解析（`SHOW REPLICA STATUS` 只是别名），
   并没有被移除。真正被移除的是 `SQLCOM_SHOW_CREATE_USER`（已注释掉，单独在 `:4266` 处理）。 */

### 命令对象体系（`sql/sql_show.h:157-231`）

```cpp
/**
  Sql_cmd_show represents the SHOW statements that are implemented
  as SELECT statements internally.
  Normally, preparation and execution is the same as for regular SELECT
  statements.
*/
class Sql_cmd_show : public Sql_cmd_select {
 public:
  Sql_cmd_show(enum_sql_command sql_command)
      : Sql_cmd_select(nullptr), m_sql_command(sql_command) {}
  enum_sql_command sql_command_code() const override { return m_sql_command; }
  virtual bool check_parameters(THD *) { return false; }
  /// Generally, the SHOW commands do not distinguish precheck and regular check
  bool precheck(THD *thd) override { return check_privileges(thd); }
  bool check_privileges(THD *) override;
  bool execute(THD *thd) override;

 protected:
  enum_sql_command m_sql_command;
};

/**
  Common base class: Represents commands that are not represented by
  a plan that is equivalent to a SELECT statement.

  This class has a common execution framework with an execute() function
  that calls check_privileges() and execute_inner().
*/
class Sql_cmd_show_noplan : public Sql_cmd_show {
 protected:
  Sql_cmd_show_noplan(enum_sql_command sql_command)
      : Sql_cmd_show(sql_command) {}
  bool execute(THD *thd) override {
    lex = thd->lex;
    if (check_privileges(thd)) return true;
    if (execute_inner(thd)) return true;
    return false;
  }
};
```

基类执行体（`sql/sql_show.cc:202-215`）——**"改写成 SELECT"后权限就由 `check_table_access` 兜住**：

```cpp
bool Sql_cmd_show::check_privileges(THD *thd) {
  // If SHOW command is represented by a plan, ensure user has privileges:
  if (lex->query_tables == nullptr) return false;
  return check_table_access(thd, SELECT_ACL, lex->query_tables, false, UINT_MAX,
                            false);
}

bool Sql_cmd_show::execute(THD *thd) {
  lex = thd->lex;
  if (check_parameters(thd)) {
    return true;
  }
  return Sql_cmd_select::execute(thd);
}
```

/* 【注】★ 这条继承关系解释了"两条路径"的本质区别：
   走 `Sql_cmd_show`（有 plan）的，**权限检查被降级成对所改写表的 SELECT 权限**——
   不用再逐命令写权限逻辑；走 `Sql_cmd_show_noplan` 的（如 `SHOW ENGINE STATUS`、
   `SHOW CREATE TABLE`）必须自己实现 `check_privileges()` + `execute_inner()`。 */

### 路径 A：改写成 PFS 表（SHOW STATUS / VARIABLES / PROCESSLIST）

`sql/sql_show_status.cc:41-86` 的文件头注释就是改写的完整说明：

```cpp
/**
  Build a replacement query for SHOW STATUS.
  When the parser accepts the following syntax:

  <code>
    SHOW GLOBAL STATUS
  </code>

  the parsed tree built for this query is in fact:

  <code>
    SELECT * FROM
             (SELECT VARIABLE_NAME as Variable_name, VARIABLE_VALUE as Value
              FROM performance_schema.global_status) global_status
  </code>

  Likewise, the query:

  <code>
    SHOW GLOBAL STATUS LIKE "<value>"
  </code>

  is built as:

  <code>
    SELECT * FROM
             (SELECT VARIABLE_NAME as Variable_name, VARIABLE_VALUE as Value
              FROM performance_schema.global_status) global_status
              WHERE Variable_name LIKE "<value>"
  </code>
  ...
*/
```

关键那一行（`sql_show_status.cc:258-269`）——**临时切成 SELECT 再切回来**：

```cpp
  LEX *lex = thd->lex;
  Query_block *current_query_block = lex->current_query_block();
  Parse_context pc(thd, current_query_block);
  if (thd->is_error()) return nullptr;

  lex->sql_command = SQLCOM_SELECT;
  if (query_expression2->contextualize(&pc)) return nullptr;
  if (pc.finalize_query_expression()) return nullptr;
  /* contextualize sets to COM_SELECT */
  lex->sql_command = command;

  return current_query_block;
}
```

四个入口与四个表名（`sql_show_status.cc:272-303`）：

```cpp
Query_block *build_show_session_status(const POS &pos, THD *thd,
                                       const String *wild, Item *where_cond) {
  static const LEX_CSTRING table_name = {STRING_WITH_LEN("session_status")};

  return build_query(pos, thd, SQLCOM_SHOW_STATUS, table_name, wild,
                     where_cond);
}

Query_block *build_show_global_status(const POS &pos, THD *thd,
                                      const String *wild, Item *where_cond) {
  static const LEX_CSTRING table_name = {STRING_WITH_LEN("global_status")};

  return build_query(pos, thd, SQLCOM_SHOW_STATUS, table_name, wild,
                     where_cond);
}

Query_block *build_show_session_variables(const POS &pos, THD *thd,
                                          const String *wild,
                                          Item *where_cond) {
  static const LEX_CSTRING table_name = {STRING_WITH_LEN("session_variables")};

  return build_query(pos, thd, SQLCOM_SHOW_VARIABLES, table_name, wild,
                     where_cond);
}

Query_block *build_show_global_variables(const POS &pos, THD *thd,
                                         const String *wild,
                                         Item *where_cond) {
  static const LEX_CSTRING table_name = {STRING_WITH_LEN("global_variables")};

  return build_query(pos, thd, SQLCOM_SHOW_VARIABLES, table_name, wild,
                     where_cond);
}
```

`SHOW PROCESSLIST` 的双实现（PFS 优先，否则回落 legacy，`sql/sql_show.cc:584-602`）：

```cpp
bool Sql_cmd_show_processlist::execute_inner(THD *thd) {
  /*
    If the Performance Schema is configured to support SHOW PROCESSLIST,
    then execute a query on performance_schema.processlist. Otherwise,
    fall back to the legacy method.
  */
  if (use_pfs()) {
    DEBUG_SYNC(thd, "pfs_show_processlist_performance_schema");
    return Sql_cmd_show::execute_inner(thd);
  } else {
    DEBUG_SYNC(thd, "pfs_show_processlist_legacy");
    mysqld_list_processes(thd,
                          thd->security_context()->check_access(PROCESS_ACL)
                              ? NullS
                              : thd->security_context()->priv_user().str,
                          m_verbose, true);
    return false;
  }
}
```

/* 【注】★ 那个三目运算很有意思：**没有 PROCESS 权限时只能看到自己的连接**——
   过滤条件就是把自己的 `priv_user` 传下去。这是"降级可见"而不是"报错"。 */

子查询形态（`sql/sql_show_processlist.cc:196-200`）：

```cpp
  /* Form subquery
     SELECT ID Id, USER User, HOST Host, DB db, COMMAND Command,
            TIME Time STATE state, LEFT(INFO, <info_len>) Info
     FROM performance_schema.processlist
  */
```

```cpp
bool build_processlist_query(const POS &pos, THD *thd, bool verbose) {
  LEX_STRING info_len;
  /*
    Default Info field length is 100. Verbose field length is limited to the
    size of the INFO columns in the Performance Schema.
  */
  assert(PROCESS_LIST_WIDTH == 100);
  if (verbose) {
    if (lex_string_strmake(thd->mem_root, &info_len, "1024", 4)) return true;
  } else {
    if (lex_string_strmake(thd->mem_root, &info_len, "100", 3)) return true;
  }
```

/* 【注】★ `SHOW FULL PROCESSLIST` 与 `SHOW PROCESSLIST` 的**唯一**差别就是
   `LEFT(INFO, 1024)` vs `LEFT(INFO, 100)`——verbose 只影响这一列截断长度。 */

### 路径 B：改写成 DD / I_S system view

工具类 `Select_lex_builder`（`sql/dd/info_schema/show_query_builder.cc`）。以 `SHOW CHARSETS` 为例（`sql/dd/info_schema/show.cc:44-139`）：

```cpp
//  Build a substitute query for SHOW CHARSETS.

Query_block *build_show_character_set_query(const POS &pos, THD *thd,
                                            const String *wild,
                                            Item *where_cond) {
  static const LEX_CSTRING system_view_name = {
      STRING_WITH_LEN("CHARACTER_SETS")};
```

```cpp
  /*
     Build sub query.

     ...
     SELECT
       CHARACTER_SET_NAME as Charset,
       DESCRIPTION as Description,
       DEFAULT_COLLATE_NAME as `Default collation`,
       MAXLEN as `Maxlen`
     ...
  */
  Select_lex_builder sub_query(&pos, thd);
```

```cpp
  // ... FROM information_schema.<table_name> ...
  if (sub_query.add_from_item(INFORMATION_SCHEMA_NAME, system_view_name))
    return nullptr;

  /*
    Build the top level query
  */

  Select_lex_builder top_query(&pos, thd);

  // SELECT * FROM <sub_query> ...
  if (top_query.add_star_select_item() ||
      top_query.add_from_item(
          sub_query.prepare_derived_table(system_view_name)))
    return nullptr;
```

9 个 builder（`sql/dd/info_schema/show.cc`）：`build_show_character_set_query`(46)、`build_show_collation_query`(161)、`build_show_databases_query`(304)、`build_show_tables_query`(497)、`build_show_columns_query`(615)、`build_show_keys_query`(758)、`build_show_triggers_query`(922)、`build_show_procedures_query`(1071)、`build_show_events_query`(1185)。

★ **`SHOW INDEX` 走的是 DD system view `SHOW_STATISTICS`**（不是 `STATISTICS`）：

```cpp
// Build a substitute query for SHOW INDEX|KEYS|INDEXES

Query_block *build_show_keys_query(const POS &pos, THD *thd,
                                   Table_ident *table_ident, Item *where_cond) {
  LEX_CSTRING system_view_name = {STRING_WITH_LEN("SHOW_STATISTICS")};
```

**临时表不走 system view**（`sql/parse_tree_nodes.cc:2365-2407`）——这是一个容易漏的分支：

```cpp
  TABLE *show_table = find_temporary_table(thd, tbl);
  *temporary = show_table != nullptr;

  // If its a temporary table then use schema_table implementation,
  // otherwise read I_S system view:
  if (*temporary) {
    Query_block *query_block = lex->current_query_block();
...
    enum enum_schema_tables schema_table = m_sql_command == SQLCOM_SHOW_FIELDS
                                               ? SCH_TMP_TABLE_COLUMNS
                                               : SCH_TMP_TABLE_KEYS;
    if (make_schema_query_block(thd, query_block, schema_table)) return true;

    Table_ref *table_list = query_block->get_table_list();
    table_list->schema_query_block = schema_query_block;
    table_list->schema_table_reformed = true;
  } else {
    Query_block *sel = nullptr;
    switch (m_sql_command) {
      case SQLCOM_SHOW_FIELDS:
        sel = dd::info_schema::build_show_columns_query(
            m_pos, thd, m_table_ident, lex->wild, m_where);
        break;
      case SQLCOM_SHOW_KEYS:
        sel = dd::info_schema::build_show_keys_query(m_pos, thd, m_table_ident,
                                                     m_where);
        break;
...
    }

    if (sel == nullptr) return true;

    Table_ref *table_list = sel->get_table_list();
    table_list->schema_query_block = schema_query_block;
  }
```

/* 【注】★ 因为**临时表在 DD 里没有记录**，所以 `SHOW COLUMNS/KEYS` 必须分两路：
   临时表走老式 I_S 插件表（`SCH_TMP_TABLE_COLUMNS/KEYS`），普通表走 system view。
   这是"路径 B"唯一的例外。 */

路径 B 的另一形态（老式 I_S 插件表，`sql/sql_show.cc:4814-4855`）：

```cpp
/**
  Generate select from information_schema table

  @param thd                  thread handler
  @param sel                  pointer to Query_block
  @param schema_table_idx     index of 'schema_tables' element

  @return true on error, false otherwise
*/

bool make_schema_query_block(THD *thd, Query_block *sel,
                             enum enum_schema_tables schema_table_idx) {
  ST_SCHEMA_TABLE *schema_table = get_schema_table(schema_table_idx);
...
  lex_string_strmake(thd->mem_root, &db, INFORMATION_SCHEMA_NAME.str,
                     INFORMATION_SCHEMA_NAME.length);
  lex_string_strmake(thd->mem_root, &table, schema_table->table_name,
                     strlen(schema_table->table_name));
...
  Table_ref *const schema_tlist = sel->add_table_to_list(
      thd,
      new (thd->mem_root) Table_ident(thd->get_protocol(), to_lex_cstring(db),
                                      to_lex_cstring(table), false),
      nullptr, 0, TL_READ, MDL_SHARED_READ);
```

## 三、权限模型

**没有单一统一检查点**，是两级：

**① 被改写成 plan 的 SHOW**（基类）：

```c
bool Sql_cmd_show::check_privileges(THD *thd) {
  // If SHOW command is represented by a plan, ensure user has privileges:
  if (lex->query_tables == nullptr) return false;
  return check_table_access(thd, SELECT_ACL, lex->query_tables, false, UINT_MAX, false);
}
```

⇒ 本质是"对被改写成的底层表要有 SELECT 权限"。派生类再叠加自己的检查。

**② 无 plan 的 SHOW**（各自 override）：

| 命令 | 权限（源码原文） |
|---|---|
| `SHOW ENGINE STATUS` | `check_global_access(thd, PROCESS_ACL)` |
| `SHOW ENGINE MUTEX` | `check_global_access(thd, PROCESS_ACL)` |
| `SHOW ENGINE LOGS` | `check_access(thd, FILE_ACL, ...)` |
| `SHOW BINLOG EVENTS` / `SHOW RELAYLOG EVENTS` | `REPL_SLAVE_ACL` |
| `SHOW BINLOGS` / `SHOW MASTER STATUS` / `SHOW REPLICA STATUS` | `SUPER_ACL \| REPL_CLIENT_ACL` |
| `SHOW REPLICAS` | `REPL_SLAVE_ACL` |
| `SHOW CREATE DATABASE` | 无额外检查（`return false;`） |
| `SHOW FUNCTION/PROCEDURE CODE` | 实际检查在 `sp_head::show_routine_code` 内 |
| `SHOW EVENTS` | 源码注释明确 I_S/P_S 上不强制 ACL（返回空列表而非拒绝） |

---

### 代表性检查原文（均在 `sql/sql_show.cc`）

带 schema 的（TABLES / TABLE STATUS / TRIGGERS / EVENTS，`:234-261`）：

```cpp
bool Sql_cmd_show_schema_base::check_privileges(THD *thd) {
  Table_ref *const tables = thd->lex->query_tables;

  if (check_table_access(thd, SELECT_ACL, tables, false, UINT_MAX, false))
    return true;

  const char *dst_db_name = thd->lex->query_block->db;
  assert(dst_db_name != nullptr);

  // Get user's global and db-level privileges.
  Access_bitmask global_db_privs;
  if (check_access(thd, SELECT_ACL, dst_db_name, &global_db_privs, nullptr,
                   false, false))
    return true;

  // Now check, if user has access on global level or to any of database/
  // table/column/routine.
  if (!(global_db_privs & DB_OP_ACLS) && check_grant_db(thd, dst_db_name)) {
    my_error(ER_DBACCESS_DENIED_ERROR, MYF(0),
             thd->security_context()->priv_user().str,
             thd->security_context()->priv_host().str, dst_db_name);
    return true;
  }
  if (set_metadata_lock(thd)) {
    return true;
  }
  return false;
}
```

`SHOW COLUMNS` / `SHOW KEYS`（含"为什么"注释，`:280-303`）：

```cpp
bool Sql_cmd_show_table_base::check_privileges(THD *thd) {
  Table_ref *const table = thd->lex->query_tables;

  if (check_table_access(thd, SELECT_ACL, table, false, UINT_MAX, false))
    return true;

  Table_ref *dst_table = table->schema_query_block->get_table_list();
  assert(dst_table != nullptr);

  if (m_temporary) return false;

  if (check_access(thd, SELECT_ACL, dst_table->db, &dst_table->grant.privilege,
                   &dst_table->grant.m_internal, false, false))
    return true; /* Access denied */

  /*
    Check_grant will grant access if there is any column privileges on
    all of the tables thanks to the fourth parameter (bool show_table).
  */
  if (check_grant(thd, SELECT_ACL, dst_table, true, UINT_MAX, false))
    return true; /* Access denied */

  return false;
}
```

/* 【注】★ 两处值得记：① `if (m_temporary) return false;` ——**临时表直接放行**，
   因为它只对自己可见；② `check_grant(..., show_table=true)` 的注释说明
   "只要有**任一列**权限就算通过"——这是 SHOW 类命令特有的宽松判据。 */

binlog 两条（`:305-307`、`:313-315`）：

```cpp
bool Sql_cmd_show_binlog_events::check_privileges(THD *thd) {
  return check_global_access(thd, REPL_SLAVE_ACL);
}
```

```cpp
bool Sql_cmd_show_binlogs::check_privileges(THD *thd) {
  return check_global_access(thd, SUPER_ACL | REPL_CLIENT_ACL);
}
```

`SHOW DATABASES`（**只在 `--skip-show-database` 时才要权限**，`:448-456`）：

```cpp
bool Sql_cmd_show_databases::check_privileges(THD *thd) {
  Table_ref *const table = thd->lex->query_tables;

  if (check_table_access(thd, SELECT_ACL, table, false, UINT_MAX, false))
    return true;

  return (specialflag & SPECIAL_SKIP_SHOW_DB) &&
         check_global_access(thd, SHOW_DB_ACL);
}
```

`SHOW ENGINE {LOGS|MUTEX|STATUS}`（`:458-480`）：

```cpp
bool Sql_cmd_show_engine_logs::check_privileges(THD *thd) {
  return check_access(thd, FILE_ACL, any_db, nullptr, nullptr, false, false);
}
...
bool Sql_cmd_show_engine_mutex::check_privileges(THD *thd) {
  return check_global_access(thd, PROCESS_ACL);
}
...
bool Sql_cmd_show_engine_status::check_privileges(THD *thd) {
  return check_global_access(thd, PROCESS_ACL);
}
```

/* 【注】★ 三个子命令权限**各不相同**：`LOGS` 要 `FILE`，
   `MUTEX` / `STATUS` 要 `PROCESS`。所以 `SHOW ENGINE INNODB STATUS`
   需要的是 **PROCESS**，不是很多人以为的 SUPER。 */

`SHOW EVENTS`（`:482-507`）——这段注释是全篇对"权限粒度"最有价值的论述：

```cpp
bool Sql_cmd_show_events::check_privileges(THD *thd) {
  const char *db = thd->lex->query_block->db;
  assert(db != nullptr);
  /*
    Nobody has EVENT_ACL for I_S and P_S,
    even with a GRANT ALL to *.*,
    because these schemas have additional ACL restrictions:
    see ACL_internal_schema_registry.

    Yet there are no events in I_S and P_S to hide either,
    so this check voluntarily does not enforce ACL for
    SHOW EVENTS in I_S or P_S,
    to return an empty list instead of an access denied error.

    This is more user friendly, in particular for tools.

    EVENT_ACL is not fine grained enough to differentiate:
    - creating / updating / deleting events
    - viewing existing events
  */
  if (!is_infoschema_db(db) && !is_perfschema_db(db) &&
      check_access(thd, EVENT_ACL, db, nullptr, nullptr, false, false))
    return true;

  return Sql_cmd_show_schema_base::check_privileges(thd);
```

/* 【注】★ 三个可复用的判断：
   ① I_S / P_S 有**额外的内部 ACL 限制**（`ACL_internal_schema_registry`），
   就算 `GRANT ALL ON *.*` 也拿不到 EVENT_ACL；
   ② 所以这里**故意不强制**，返回空列表而不是报错——"对工具更友好"；
   ③ 承认 `EVENT_ACL` **粒度不够**（无法区分"创建/修改/删除"与"查看"）。 */

## 四、★ `SHOW ENGINE INNODB STATUS`

### 4.1 实现与出口

`storage/innobase/handler/ha_innodb.cc`：

```c
/** Implements the SHOW ENGINE INNODB STATUS command. Sends the output of the
InnoDB Monitor to the client. ... */
static int innodb_show_status(handlerton *hton, THD *thd, stat_print_fn *stat_print) {
  static const char truncated_msg[] = "... truncated...\n";
  const long MAX_STATUS_SIZE = 1048576;
  if (srv_read_only_mode) { return 0; }
  mutex_enter(&srv_monitor_file_mutex);
  rewind(srv_monitor_file);
  srv_printf_innodb_monitor(srv_monitor_file, false, &trx_list_start, &trx_list_end);
  ...
```

分发：

```c
static bool innobase_show_status(handlerton *hton, THD *thd, stat_print_fn *stat_print,
                                 enum ha_stat_type stat_type) {
  switch (stat_type) {
    case HA_ENGINE_STATUS:  return (innodb_show_status(hton, thd, stat_print) != 0);
    case HA_ENGINE_MUTEX:   return (innodb_show_latch_status(hton, thd, stat_print) != 0);
    case HA_ENGINE_LOGS:    /* Not handled */ break;
  }
```

Server 侧统一出口（`sql/handler.cc` 的 `ha_show_status()`）：先发三列元数据 **`Type / Name / Status`**，然后调引擎的 `show_status`。⇒ 所有 `SHOW ENGINE xxx STATUS` 都是"三列 + 引擎自由文本"。

### 4.2 段清单（源码顺序，`srv0srv.cc` 的 `srv_printf_innodb_monitor()`）

| 段 | 生成函数 | 备注 |
|---|---|---|
| `INNODB MONITOR OUTPUT` + `Per second averages calculated from the last N seconds` | 本函数 | N = 距上次打印的秒数 |
| `BACKGROUND THREAD` | `srv_print_master_thread_info` | |
| `SEMAPHORES` | `sync_print` | |
| `LATEST FOREIGN KEY ERROR` | `ut_copy_file(dict_foreign_err_file)` | **条件段**：`!srv_read_only_mode && ftell(dict_foreign_err_file) != 0` |
| **`LATEST DETECTED DEADLOCK`** | `lock_print_info_summary`（lock0lock.cc） | **条件段**：`if (lock_deadlock_found)` |
| `TRANSACTIONS` | `lock_print_info_summary` + `lock_print_info_all_transactions` | |
| `FILE I/O` | `os_aio_print` | |
| `INSERT BUFFER AND ADAPTIVE HASH INDEX` | `ibuf_print` + AHI 分区 `ha_print_info` | |
| `LOG` | `log_print` | |
| `BUFFER POOL AND MEMORY` | `Total large memory allocated` / `Dictionary memory allocated` + `buf_print_io` | |
| `ROW OPERATIONS` | 本函数 | |
| `END OF INNODB MONITOR OUTPUT` | 本函数 | |

### 4.3 ★ `LATEST DETECTED DEADLOCK` 逐字段解读

#### 段的结构

`storage/innobase/lock/lock0lock.cc` 的 `Deadlock_notifier`：

```c
/** Handles writing the information about found deadlock to the log files
and caches it for future lock_latest_err_file() calls (for example used by
SHOW ENGINE INNODB STATUS)
  @param[in] trxs_on_cycle  trxs causing deadlock, i-th waits for i+1-th
  @param[in] victim_trx     the trx from trx_on_cycle which will be rolled back */
```

主体：

```c
  for (size_t i = 0; i < n; ++i) {
    const trx_t *trx = trxs_on_cycle[i];
    const trx_t *blocked_trx = trxs_on_cycle[0 < i ? i - 1 : n - 1];
    const lock_t *blocking_lock = lock_has_to_wait_in_queue(blocked_trx->lock.wait_lock, trx);
    print_title(i, "TRANSACTION");
    print(trx, 3000);
    print_title(i, "HOLDS THE LOCK(S)");
    print(blocking_lock);
    print_title(i, "WAITING FOR THIS LOCK TO BE GRANTED");
    print(trx->lock.wait_lock);
  }
  ... buff << "*** WE ROLL BACK TRANSACTION (" << (victim_pos + 1) << ")\n";
```

标题格式：`"\n*** (" << (pos_on_cycle + 1) << ") " << title << ":\n"` ⇒ **编号 = 环上位置 + 1**。

#### `*** (1) TRANSACTION:` 逐字段

由 `trx_print_low()` 输出（`max_query_len = 3000`）：

| 输出 | 源码 | 含义 |
|---|---|---|
| `TRANSACTION <id>` | `fprintf(f, "TRANSACTION " TRX_ID_FMT, trx_get_id_for_print(trx))` | 事务 ID |
| `, ACTIVE %lu sec` / `, ACTIVE (PREPARED) %lu sec` / `, not started` / `, forced rollback` / `, COMMITTED IN MEMORY` | `switch (trx_state)` | 状态与已活跃秒数（`now - trx->start_time`） |
| `starting index read` 等 | `op_info = trx->op_info` | InnoDB 在各操作步骤设置的当前动作描述 |
| ` recovered trx` | `if (trx->is_recovered)` | 崩溃恢复中的事务 |
| `, thread declared inside InnoDB %lu` | `if (trx->declared_to_be_inside_innodb)` | 已进入 InnoDB 的 ticket 数 |
| `mysql tables in use %lu, locked %lu` | 两者都 >0 才打印 | Server 层表数 / 已锁表数 |
| `LOCK WAIT ` / `ROLLING BACK ` / `COMMITTING ` | `switch (trx->lock.que_state)` | 前缀（源码注释：对 ACTIVE 事务这是 dirty read，为性能有意不加 trx->mutex） |
| `%lu lock struct(s), heap size %lu, %lu row lock(s)` | 见下 | |
| `, holds adaptive hash latch` | `if (trx->has_search_latch)` | |
| `, undo log entries %llu` | 仅 `trx->undo_no != 0` 时打印 | 已产生的 undo 记录数 |
| 最后一段 SQL | `innobase_mysql_print_thd(f, trx->mysql_thd, 3000)` | 最长 3000 字符 |

三个数量字段的取值：

```c
  trx_mutex_enter(trx);
  ulint n_rec_locks = lock_number_of_rows_locked(&trx->lock);   // row lock(s)
  ulint n_trx_locks = UT_LIST_GET_LEN(trx->lock.trx_locks);     // lock struct(s)
  ulint heap_size   = mem_heap_get_size(trx->lock.lock_heap);   // heap size
  trx_mutex_exit(trx);
```

⇒ `lock struct(s)` = 持有的 `lock_t` 个数；`row lock(s)` = 行锁 bitmap 中置位的行数；`heap size` = 锁内存堆字节数。

#### `HOLDS THE LOCK(S)` / `WAITING FOR THIS LOCK TO BE GRANTED`

由 `lock_rec_print()`（行锁）/ `lock_table_print()`（表锁）输出。行锁格式串：

```c
  fprintf(file,
          "RECORD LOCKS space id %lu page no %lu n bits %llu "
          "index %s of table ", ...);
  ut_print_name(file, lock->trx, lock->index->table_name);
  fprintf(file, " trx id " TRX_ID_FMT, trx_get_id_for_print(lock->trx));
```

逐字段：

| 字段 | 含义 |
|---|---|
| `space id X page no Y` | 锁所在 tablespace / page |
| `n bits Z` | 该页行锁 bitmap 的位数（≈ 该页记录数上限），**不是锁定行数** |
| `index <name> of table <db>/<tbl>` | 索引名与表名 |
| `trx id` | 持有该锁结构的事务 |
| `lock mode S` / `lock_mode X` | 共享 / 排他（源码里 S/X 两处文案不一致） |
| `locks gap before rec` / `locks rec but not gap` / `insert intention` / `waiting` | gap / record-not-gap / 插入意向 / 等待中 |
| `Record lock, heap no N` | 页内物理记录号（N=0/1 为 infimum/supremum） |
| `Physical record` / `n_fields ...` | 由 `rec_print_new()` 打印记录物理内容 |

★ **关键陷阱**：`HOLDS THE LOCK(S)` 打印的**不是该事务的全部锁**，而是**环上被阻塞方真正卡住的那一个锁**——源码是 `lock_has_to_wait_in_queue(blocked_trx->lock.wait_lock, trx)`。

`lock_trx_print_locks()` 还有一条限制：每事务最多打印 10 个锁，之后输出 `10 LOCKS PRINTED FOR THIS TRX: SUPPRESSING FURTHER PRINTS`。

#### ★ `*** WE ROLL BACK TRANSACTION (2)` —— 受害者选择

8.0.39 统一在 `storage/innobase/lock/lock0wait.cc` 的 `lock_wait_choose_victim()`：

```c
  for (auto *trx : sorted_trxs) {
    if (chosen_victim == nullptr) { chosen_victim = trx; continue; }
    if (trx_is_high_priority(chosen_victim) || trx_is_high_priority(trx)) {
      auto victim = trx_arbitrate(trx, chosen_victim);
      ...
    }
    if (trx_weight_ge(chosen_victim, trx)) {
      /* The joining transaction is 'smaller',
      choose it as the victim and roll it back. */
      chosen_victim = trx;
    }
  }
```

权重定义（`include/trx0trx.h`）：

```c
/** Calculates the "weight" of a transaction. The weight of one transaction
 is estimated as the number of altered rows + the number of locked rows. */
static inline uint64_t TRX_WEIGHT(const trx_t *t) {
  return t->undo_no + UT_LIST_GET_LEN(t->lock.trx_locks);
}
```

比较（`trx0trx.cc`）：

```c
/** Compares the "weight" (or size) of two transactions. Transactions that
 have edited non-transactional tables are considered heavier than ones
 that have not. */
bool trx_weight_ge(const trx_t *a, const trx_t *b) { ... }
```

**四条结论**：

1. **优先级仲裁优先于权重**：只要任一事务是 high priority（`thd_trx_priority > 0`），先由 `trx_arbitrate()` 裁定；后台线程事务（`mysql_thd == nullptr`）视为无优先级
2. 否则按 **`TRX_WEIGHT = undo_no（已改行数） + lock 结构数（锁行数）`** 比较，**权重小的被回滚**（回滚代价小）
   - ⚠️ 不是"undo 字节量"，是 **undo 记录条数**
3. **编辑过非事务表的事务一律更"重"**，不会被选为受害者
4. 选定后：`lock_wait_handle_deadlock()` → `lock_notify_about_deadlock()`（写 LATEST 段）→ `lock_wait_rollback_deadlock_victim()`

### 4.4 只保留最近一次 / 保留全部

存储（`lock0lock.cc`）：

```c
/** We store info on the latest deadlock error to this buffer. InnoDB
Monitor will then fetch it and print */
static bool lock_deadlock_found = false;
```

每次新死锁先清空再写（`Deadlock_notifier::start_print()`）：

```c
/** rewind(3) the file used for storing the latest detected deadlock and
print a heading message to stderr if printing of all deadlocks to stderr
is enabled. */
void Deadlock_notifier::start_print() {
  rewind(lock_latest_err_file);
  ut_print_timestamp(lock_latest_err_file);
  if (srv_print_all_deadlocks) {
    ib::info(ER_IB_MSG_643) << "Transactions deadlock detected, dumping detailed information.";
  }
}
```

输出条件段：

```c
  if (lock_deadlock_found) {
    fputs("------------------------\nLATEST DETECTED DEADLOCK\n------------------------\n", file);
    if (!srv_read_only_mode) { ut_copy_file(file, lock_latest_err_file); }
  }
```

**保留全部** = `innodb_print_all_deadlocks`：

```c
static MYSQL_SYSVAR_BOOL(
    print_all_deadlocks, srv_print_all_deadlocks, PLUGIN_VAR_OPCMDARG,
    "Print all deadlocks to MySQL error log (off by default)", nullptr, nullptr, false);
```

⇒ 同一份内容**同时写 error log**，不再受"最近一次"限制。

相关：`innodb_status_output`（定期把 monitor 输出到 error log）、`innodb_status_output_locks`（含锁明细，注释 `Requires innodb_status_output=ON.`）。

### 4.5 ★ 输出长度限制与截断

⚠️ 常量在 **InnoDB 侧**，不是 `sql/` 层：

```c
  const long MAX_STATUS_SIZE = 1048576;      // 1 MiB
```

（**`SHOW_ENGINE_STATUS_SIZE` 这个符号在本仓库不存在**，sql/ 下 grep 无结果）

三种情况：

```c
  if (flen > MAX_STATUS_SIZE) { usable_len = MAX_STATUS_SIZE; srv_truncated_status_writes++; }
  else                        { usable_len = flen; }
```

- 未超长 → 原样输出
- 超长且事务列表可跳过 → 中间插 `... truncated...\n`，注释：`/* Omit the beginning of the list of active transactions. */`
- 否则 → `/* Omit the end of the output. */` 直接截到 `MAX_STATUS_SIZE - 1`

★ **截断会被计数**并暴露为状态变量：

```c
  srv_truncated_status_writes++;      // → Innodb_truncated_status_writes
```

⇒ **判断"是否曾截断"要看这个状态变量是否 >0，不能只看单次输出**。

### 4.6 ★ 代价：持什么锁

按调用顺序：

1. **`srv_monitor_file_mutex`** —— 贯穿整个 `innodb_show_status` ⇒ **同一时刻只有一个连接能跑这个命令**
2. **`srv_innodb_monitor_mutex`** —— `srv_printf_innodb_monitor` 全程持有
3. ★ **`locksys` 全局排他 latch** —— 关键：

```c
  if (nowait) {
    locksys::Global_exclusive_try_latch guard{UT_LOCATION_HERE};
    if (guard.owns_lock()) srv_printf_locks_and_transactions(...);
    else { fputs("FAIL TO OBTAIN LOCK MUTEX, SKIP LOCK INFO PRINTING\n", file); ret = false; }
  } else {
    locksys::Global_exclusive_latch_guard guard{UT_LOCATION_HERE};   // SHOW 走这条：阻塞等待
    srv_printf_locks_and_transactions(file, trx_start_pos);
  }
```

4. **`trx_sys->mutex`** —— `lock_print_info_all_transactions` 内持有
5. 若 `innodb_status_output_locks=ON` 需打印记录内容，可能触发**磁盘读**，此时会临时释放全局 latch 与 `trx_sys->mutex`：
```c
/** Reads the page containing the record protected by the given lock.
This function will temporarily release the exclusive global latch and the
trx_sys_t::mutex if the page was read from disk. */
```
6. 还有 `dict_foreign_err_mutex`、AHI 分区 S latch、buffer pool 各统计 mutex

**"代价高"的注释级证据**（`srv0srv.cc` 顶部）：

```c
/** Maximum number of times allowed to conditionally acquire
mutex before switching to blocking wait on the mutex */
#define MAX_MUTEX_NOWAIT 20
/** Check whether the number of failed nonblocking mutex
acquisition attempts exceeds maximum allowed value. If so,
srv_printf_innodb_monitor() will request mutex acquisition
with mutex_enter(), which will wait until it gets the mutex. */
#define MUTEX_NOWAIT(mutex_skipped) ((mutex_skipped) < MAX_MUTEX_NOWAIT)
```

⇒ **后台周期性 monitor 用的是 nowait 模式**（拿不到就跳过）——这本身就是"该命令代价高，连 InnoDB 自己都要避免阻塞"的证据。

另：非 debug 构建下 `TRANSACTIONS` 段不打印 `Total number of lock structs in row lock hash table`（注释：`for performance reasons, see http://bugs.mysql.com/36942`）。

### 4.7 各段关键指标怎么读

#### SEMAPHORES

```c
  fprintf(file, "OS WAIT ARRAY INFO: reservation count " ULINTPF "\n", arr->res_count);
  fprintf(file, "OS WAIT ARRAY INFO: signal count " ULINTPF "\n", sg_count);
```

每个还在等的 cell：

```c
  fprintf(file,
          "--Thread %s has waited at %s line " ULINTPF " for %" PRId64 " seconds the semaphore:\n", ...);
```

- `reservation count`：**累计值**，进入 OS wait array 的次数（需两次采样求差）
- `signal count`：累计唤醒次数
- `--Thread ... has waited at <file> line <n> for X seconds the semaphore:`：**瞬时值**，X 很大 = 严重 latch 争用

⚠️ **★ 8.0 的重要变化**（源码注释原文）：

```c
/** Prints wait info of the sync system.
Note: The instrumental counters are deprecated
      and prints all 0 for compatibility. */
static void sync_print_wait_info(FILE *file) {
  fprintf(file, "RW-shared spins 0, rounds 0, OS waits 0\n" ...);
```

⇒ **`Mutex spin waits` / `RW-shared spins` / `Spin rounds per wait` 一类全部恒为 0，无观测价值**（8.0 已移除 spin 计数插桩，仅保留文案兼容）。

#### TRANSACTIONS

```c
  fprintf(file, "Trx id counter " TRX_ID_FMT "\n", trx_sys_get_next_trx_id_or_no());
  fprintf(file, "Purge done for trx's n:o < " TRX_ID_FMT " undo n:o < " TRX_ID_FMT " state: ", ...);
  fprintf(file, "History list length " UINT64PF "\n", trx_sys->rseg_history_len.load());
```

- `Trx id counter`：下一个将分配的 trx id
- `Purge done for trx's n:o < X`：purge 已推进到的 trx no；`state: running but idle` 表示 purge 线程在等新数据
- **`History list length`：未 purge 的 undo 长度**——最重要的 undo 压力指标，越大说明 purge 落后（长事务/大查询/view 未关）
- 之后 `LIST OF TRANSACTIONS FOR EACH SESSION:`：
```c
  fprintf(file, "------- TRX HAS BEEN WAITING %" PRId64 " SEC FOR THIS LOCK TO BE GRANTED:\n", ...);
```
⚠️ **只遍历 rw_trx_list**（注释 `We iterate over the RW trx list only.`）；autocommit 非锁定只读事务被省略（注释指向 `I_S.INNODB_TRX`）

#### LOG（`log0log.cc` `log_print()`）

```
Log sequence number          <current_lsn>
Log buffer assigned up to    <max_assigned_lsn>
Log buffer completed up to   <ready_for_write_lsn>
Log written up to            <write_lsn>
Log flushed up to            <flush_lsn>
Added dirty pages up to      <dirty_pages_added_up_to_lsn>
Pages flushed up to          <available_for_checkpoint_lsn>
Last checkpoint at           <last_checkpoint_lsn>
Log minimum file id is       <n>
Log maximum file id is       <n>
```

判读：

- `Log sequence number - Log flushed up to` = **未落盘 redo**
- `Log sequence number - Last checkpoint at` = **崩溃恢复需重做的量**
- `Pages flushed up to` 落后 `Log flushed up to` ⇒ dirty page 刷盘慢

#### BUFFER POOL AND MEMORY

```c
  fprintf(file, "Total large memory allocated " ULINTPF "\n"
                "Dictionary memory allocated %zu\n", ...);
```

每实例（`buf_print_io_instance()`）：

```
Buffer pool size / Free buffers / Database pages / Old database pages / Modified db pages /
Pending reads / Pending writes: LRU , flush list , single page /
Pages made young , not young / youngs/s, non-youngs/s /
Pages read , created , written / reads/s, creates/s, writes/s /
Buffer pool hit rate N / 1000, young-making rate ... not ... /
Pages read ahead X/s, evicted without access Y/s, Random read ahead Z/s /
LRU len: , unzip_LRU len: / I/O sum[..]:cur[..], unzip sum[..]:cur[..]
```

（`Database pages` = `lru_len`，`Old database pages` = `old_lru_len`，`Modified db pages` = `flush_list_len`）

#### ROW OPERATIONS

```c
  fprintf(file, "%" PRId32 " queries inside InnoDB, %" PRId32 " queries in queue\n",
          srv_conc_get_active_threads(), srv_conc_get_waiting_threads());
  /* This is a dirty read, without holding trx_sys->mutex. */
  fprintf(file, ULINTPF " read views open inside InnoDB\n", trx_sys->mvcc->size());
```

- `queries inside InnoDB / queries in queue`：InnoDB 并发控制（`innodb_thread_concurrency`）排队情况
- `read views open inside InnoDB`：活跃 read view 数，**长期很高 = 长事务**
- ⚠️ 每秒速率的分母是"距上次打印的秒数" ⇒ **两次 SHOW 间隔不同，速率含义不同，不能与状态变量的速率混用**

---

### SQL 层入口：真名是 `execute_inner`

★ `execute()` **不存在**；`Sql_cmd_show_engine_status` 继承 `Sql_cmd_show_noplan`，实现 `check_privileges()` + `execute_inner()`（`sql/sql_show.cc:466-480`）：

```cpp
bool Sql_cmd_show_engine_mutex::check_privileges(THD *thd) {
  return check_global_access(thd, PROCESS_ACL);
}

bool Sql_cmd_show_engine_mutex::execute_inner(THD *thd) {
  return ha_show_status(thd, lex->create_info->db_type, HA_ENGINE_MUTEX);
}

bool Sql_cmd_show_engine_status::check_privileges(THD *thd) {
  return check_global_access(thd, PROCESS_ACL);
}

bool Sql_cmd_show_engine_status::execute_inner(THD *thd) {
  return ha_show_status(thd, lex->create_info->db_type, HA_ENGINE_STATUS);
}
```

`ha_show_status()` 如何派发到 handlerton（`sql/handler.cc:7656-7702`）——**它先发三列元数据，再让引擎自己 `stat_print`**：

```cpp
static bool stat_print(THD *thd, const char *type, size_t type_len,
                       const char *file, size_t file_len, const char *status,
                       size_t status_len) {
  Protocol *protocol = thd->get_protocol();
  protocol->start_row();
  protocol->store_string(type, type_len, system_charset_info);
  protocol->store_string(file, file_len, system_charset_info);
  protocol->store_string(status, status_len, system_charset_info);
  if (protocol->end_row()) return true;
  return false;
}

static bool showstat_handlerton(THD *thd, plugin_ref plugin, void *arg) {
  enum ha_stat_type stat = *(enum ha_stat_type *)arg;
  handlerton *hton = plugin_data<handlerton *>(plugin);
  if (hton->state == SHOW_OPTION_YES && hton->show_status &&
      hton->show_status(hton, thd, stat_print, stat))
    return true;
  return false;
}

bool ha_show_status(THD *thd, handlerton *db_type, enum ha_stat_type stat) {
  mem_root_deque<Item *> field_list(thd->mem_root);
  field_list.push_back(new Item_empty_string("Type", 10));
  field_list.push_back(new Item_empty_string("Name", FN_REFLEN));
  field_list.push_back(new Item_empty_string("Status", 10));

  if (thd->send_result_metadata(field_list,
                                Protocol::SEND_NUM_ROWS | Protocol::SEND_EOF))
    return true;

  bool result;
  if (db_type == nullptr) {
    result = plugin_foreach(thd, showstat_handlerton,
                            MYSQL_STORAGE_ENGINE_PLUGIN, &stat);
  } else {
    if (db_type->state != SHOW_OPTION_YES) {
      const LEX_CSTRING *name = &se_plugin_array[db_type->slot]->name;
      result = stat_print(thd, name->str, name->length, "", 0, "DISABLED", 8)
                   ? true
                   : false;
    } else {
      DBUG_EXECUTE_IF("simulate_show_status_failure",
                      DBUG_SET("+d,simulate_net_write_failure"););
      result = db_type->show_status &&
                       db_type->show_status(db_type, thd, stat_print, stat)
```

/* 【注】★ 这解释了 `SHOW ENGINE INNODB STATUS` 的结果集形状——
   固定三列 `Type / Name / Status`，**整个 monitor 输出是 `Status` 一列里的一个大文本**。
   这也是它没法被 WHERE 过滤、只能整体取回的原因。 */

### InnoDB 侧：`innodb_show_status()` 完整原文（`ha_innodb.cc:18934-19031`）

★ handlerton 上挂的是 `innobase_show_status`（`ha_innodb.cc:5168`），由它按 `stat_type` **二次派发**：

```cpp
static bool innobase_show_status(handlerton *hton, THD *thd,
                                 stat_print_fn *stat_print,
                                 enum ha_stat_type stat_type) {
  assert(hton == innodb_hton_ptr);

  switch (stat_type) {
    case HA_ENGINE_STATUS:
      /* Non-zero return value means there was an error. */
      return (innodb_show_status(hton, thd, stat_print) != 0);

    case HA_ENGINE_MUTEX:
      return (innodb_show_latch_status(hton, thd, stat_print) != 0);

    case HA_ENGINE_LOGS:
      /* Not handled */
      break;
  }

  /* Success */
  return (false);
}
```

```cpp
/** Implements the SHOW ENGINE INNODB STATUS command. Sends the output of the
InnoDB Monitor to the client.
@return 0 on success */
static int innodb_show_status(handlerton *hton, THD *thd,
                              stat_print_fn *stat_print) {
  static const char truncated_msg[] = "... truncated...\n";
  const long MAX_STATUS_SIZE = 1048576;
  ulint trx_list_start = ULINT_UNDEFINED;
  ulint trx_list_end = ULINT_UNDEFINED;
  bool ret_val;

  DBUG_TRACE;
  assert(hton == innodb_hton_ptr);

  /* We don't create the temp files or associated
  mutexes in read-only-mode */

  if (srv_read_only_mode) {
    return 0;
  }

  trx_t *trx = check_trx_exists(thd);

  innobase_srv_conc_force_exit_innodb(trx);

  TrxInInnoDB trx_in_innodb(trx);

  /* We let the InnoDB Monitor to output at most MAX_STATUS_SIZE
  bytes of text. */

  char *str;
  ssize_t flen;

  mutex_enter(&srv_monitor_file_mutex);
  rewind(srv_monitor_file);

  srv_printf_innodb_monitor(srv_monitor_file, false, &trx_list_start,
                            &trx_list_end);

  os_file_set_eof(srv_monitor_file);

  if ((flen = ftell(srv_monitor_file)) < 0) {
    flen = 0;
  }

  ssize_t usable_len;

  if (flen > MAX_STATUS_SIZE) {
    usable_len = MAX_STATUS_SIZE;
    srv_truncated_status_writes++;
  } else {
    usable_len = flen;
  }
  ...
```

/* 【注】★ 四个常被误传的点，这里一次说清：
   ① **输出不是直接写给客户端**——先 `rewind` 临时文件 `srv_monitor_file`、
   打印进去、`ftell` 取长度、再 `fread` 回读、最后一行发出；
   ② `MAX_STATUS_SIZE = 1048576`（1 MiB）是**函数内局部常量**，
   **不存在** `SRV_MAX_MONITOR_LEN`（全仓 0 命中）；
   ③ 唯一的早退是 `srv_read_only_mode`——**`innodb_status_output` / `innodb_status_output_locks`
   两个开关在这里完全不参与**，SHOW 是无条件全量输出（那两个开关只控制后台周期输出到 error log）；
   ④ `nowait` 传的是 **false**，见下节代价。 */

### 截断：三档策略

```cpp
  if (flen < MAX_STATUS_SIZE) {
    /* Display the entire output. */
    flen = fread(str, 1, flen, srv_monitor_file);
  } else if (trx_list_end < (ulint)flen && trx_list_start < trx_list_end &&
             trx_list_start + (flen - trx_list_end) <
                 MAX_STATUS_SIZE - sizeof truncated_msg - 1) {
    /* Omit the beginning of the list of active transactions. */
    ssize_t len = fread(str, 1, trx_list_start, srv_monitor_file);

    memcpy(str + len, truncated_msg, sizeof truncated_msg - 1);
    len += sizeof truncated_msg - 1;
    usable_len = (MAX_STATUS_SIZE - 1) - len;
    fseek(srv_monitor_file, static_cast<long>(flen - usable_len), SEEK_SET);
    len += fread(str + len, 1, usable_len, srv_monitor_file);
    flen = len;
  } else {
    /* Omit the end of the output. */
    flen = fread(str, 1, MAX_STATUS_SIZE - 1, srv_monitor_file);
  }
```

/* 【注】★ 中间那一档是**有倾向性的取舍**：如果"砍掉活动事务列表的开头"能塞进 1 MiB，
   就优先**保留输出尾部**（含 ROW OPERATIONS / BUFFER POOL 等汇总段），
   中间插一个 `"... truncated...\n"` 标记。只有在砍开头也不够时才砍尾部。
   ★ 截断**不抛 warning**，只递增 `srv_truncated_status_writes`
   （对外暴露为 `Innodb_truncated_status_writes`）。 */

### `srv_printf_innodb_monitor()` 的段序（`srv0srv.cc:1353-1574`，节选关键段）

```cpp
  mutex_enter(&srv_innodb_monitor_mutex);
  ...
  /* We add 0.001 seconds to time_elapsed to prevent division
  by zero if two users happen to call SHOW ENGINE INNODB STATUS at the
  same time */

  const auto time_elapsed = std::chrono::duration_cast<std::chrono::seconds>(
                                current_time - srv_monitor_stats_refreshed_at)
                                .count() +
                            0.001;

  srv_monitor_stats_refreshed_at = current_time;

  fputs("\n=====================================\n", file);

  ut_print_timestamp(file);
  fprintf(file,
          " INNODB MONITOR OUTPUT\n"
          "=====================================\n"
          "Per second averages calculated from the last %lu seconds\n",
          (ulong)time_elapsed);

  fputs(
      "-----------------\n"
      "BACKGROUND THREAD\n"
      "-----------------\n",
      file);
  srv_print_master_thread_info(file);

  fputs(
      "----------\n"
      "SEMAPHORES\n"
      "----------\n",
      file);

  sync_print(file);

  /* Conceptually, srv_innodb_monitor_mutex has a very high latching
  order level in sync0sync.h, while dict_foreign_err_mutex has a very
  low level 135. Therefore we can reserve the latter mutex here without
  a danger of a deadlock of threads. */

  mutex_enter(&dict_foreign_err_mutex);

  if (!srv_read_only_mode && ftell(dict_foreign_err_file) != 0L) {
    fputs(
        "------------------------\n"
        "LATEST FOREIGN KEY ERROR\n"
        "------------------------\n",
        file);
    ut_copy_file(file, dict_foreign_err_file);
  }

  mutex_exit(&dict_foreign_err_mutex);

  ret = true;
  if (nowait) {
    locksys::Global_exclusive_try_latch guard{UT_LOCATION_HERE};
    if (guard.owns_lock()) {
      srv_printf_locks_and_transactions(file, trx_start_pos);
    } else {
      fputs("FAIL TO OBTAIN LOCK MUTEX, SKIP LOCK INFO PRINTING\n", file);
      ret = false;
    }
  } else {
    locksys::Global_exclusive_latch_guard guard{UT_LOCATION_HERE};
    srv_printf_locks_and_transactions(file, trx_start_pos);
  }
  ...
  fputs(
      "--------\n"
      "FILE I/O\n"
      "--------\n",
      file);
  os_aio_print(file);
  ...
  fputs(
      "----------------------\n"
      "BUFFER POOL AND MEMORY\n"
      "----------------------\n",
      file);
  ...
  buf_print_io(file);

  fputs(
      "--------------\n"
      "ROW OPERATIONS\n"
      "--------------\n",
      file);
  ...
  /* This is a dirty read, without holding trx_sys->mutex. */
  fprintf(file, ULINTPF " read views open inside InnoDB\n",
          trx_sys->mvcc->size());

  n_reserved = fil_space_get_n_reserved_extents(0);
  if (n_reserved > 0) {
    fprintf(file,
            ULINTPF
            " tablespace extents now reserved for"
            " B-tree split operations\n",
            n_reserved);
  }
  ...
  fputs(
      "----------------------------\n"
      "END OF INNODB MONITOR OUTPUT\n"
      "============================\n",
      file);
  mutex_exit(&srv_innodb_monitor_mutex);
  fflush(file);
```

段序与条件一览：

| 段 | 来源 | 条件 |
|---|---|---|
| `BACKGROUND THREAD` | `srv_print_master_thread_info()` | 无条件 |
| `SEMAPHORES` | `sync_print()` | 无条件 |
| `LATEST FOREIGN KEY ERROR` | `ut_copy_file(dict_foreign_err_file)` | `!read_only && ftell(...) != 0` |
| `LATEST DETECTED DEADLOCK` + `TRANSACTIONS` | `srv_printf_locks_and_transactions()` | `nowait` 时 try-latch 失败就**整段跳过**并打 `FAIL TO OBTAIN LOCK MUTEX...` |
| `FILE I/O` | `os_aio_print()` | 无条件 |
| `INSERT BUFFER AND ADAPTIVE HASH INDEX` | `ibuf_print()` + 各 AHI partition | 无条件 |
| `LOG` | `log_print()` | 无条件 |
| `BUFFER POOL AND MEMORY` | `buf_print_io()` | 无条件 |
| `ROW OPERATIONS` | 多行 fprintf | `tablespace extents now reserved...` 需 `n_reserved > 0` |

★ **`innodb_monitor_reset_all` 不是 monitor 的局部变量**——它是独立 sysvar（`ha_innodb.cc:23027`），属 `srv0mon.cc` 的计数器重置体系，与 `srv_printf_innodb_monitor()` 无任何调用关系。`srv_master_thread` 也只是被打印计数器（`srv0srv.cc:870-879`）：

```cpp
/** Prints counters for work done by srv_master_thread. */
static void srv_print_master_thread_info(FILE *file) /* in: output stream */
{
  fprintf(file,
          "srv_master_thread loops: " ULINTPF " srv_active, " ULINTPF
          " srv_shutdown, " ULINTPF " srv_idle\n",
          srv_main_active_loops, srv_main_shutdown_loops, srv_main_idle_loops);
  fprintf(file, "srv_master_thread log flush and writes: " ULINTPF "\n",
          srv_log_writes_and_flush);
}
```

### ★ 代价：持什么锁

| # | 锁 | 加 | 放 | 可退让？ |
|---|---|---|---|---|
| 1 | `srv_innodb_monitor_mutex` | `srv0srv.cc:1358` | `srv0srv.cc:1570` | 否，**全程持有** |
| 2 | `dict_foreign_err_mutex` | `:1402` | `:1413` | 否，短临界区 |
| 3 | lock_sys **全局排他** latch | `:1417`(try) / `:1425`(阻塞) | RAII 作用域末 | `nowait` 时可退让 |
| 4 | AHI 各 partition latch（共享） | `:1458` | `:1460` | 否，每分区各持一次 |

嵌套部分（`lock_print_info_all_transactions`）还会持 `trx_sys->mutex`（`lock0lock.cc:4997` 加 / `:5054` 放），且**打印锁详情时会临时释放**去读页（`:5035-5044`）。

★ **最实质的一点**：`SHOW ENGINE INNODB STATUS` 走的是 **`nowait = false`**（`ha_innodb.cc:18973`），即**会阻塞等 lock_sys 全局排他 latch**。后台 monitor 线程才用退让机制：

```cpp
/** Maximum number of times allowed to conditionally acquire
mutex before switching to blocking wait on the mutex */
#define MAX_MUTEX_NOWAIT 20

/** Check whether the number of failed nonblocking mutex
acquisition attempts exceeds maximum allowed value. If so,
srv_printf_innodb_monitor() will request mutex acquisition
with mutex_enter(), which will wait until it gets the mutex. */
#define MUTEX_NOWAIT(mutex_skipped) ((mutex_skipped) < MAX_MUTEX_NOWAIT)
```

```cpp
    if (srv_print_innodb_monitor || 0 < srv_innodb_needs_monitoring.load()) {
      /* Reset mutex_skipped counter every time the condition above becomes
      true. This is to ensure we will not be blocked by lock_sys global
      latch for short duration information printing, such as requested by
      sync_array_print_long_waits() */
      if (!last_srv_print_monitor) {
        mutex_skipped = 0;
        last_srv_print_monitor = true;
      }

      if (!srv_printf_innodb_monitor(stderr, MUTEX_NOWAIT(mutex_skipped),
                                     nullptr, nullptr)) {
        mutex_skipped++;
      } else {
        /* Reset the counter */
        mutex_skipped = 0;
      }
```

/* 【注】★ 这是全篇对"代价"最硬的证据：**后台 monitor 会先试 20 次非阻塞获取，
   20 次都失败才退化成阻塞**——就是为了不把自己挂死在 lock_sys 上。
   而前台的 `SHOW ENGINE INNODB STATUS` **没有这个保护**，直接阻塞。
   所以在锁竞争激烈时执行这条命令，是有可能真的卡住的。 */

### 死锁段：只保留最近一次

★ `lock_print_info_and_deadlocks()` 与 `s_lock_deadlock_inited` **都不存在**。真身是 `lock_print_info_summary()` + `lock_print_info_all_transactions()`，状态变量是 `lock_deadlock_found`：

```cpp
/** We store info on the latest deadlock error to this buffer. InnoDB
Monitor will then fetch it and print */
static bool lock_deadlock_found = false;

/** Only created if !srv_read_only_mode. I/O operations on this file require
exclusive lock_sys latch */
static FILE *lock_latest_err_file;
```

```cpp
void lock_print_info_summary(FILE *file) {
  ut_ad(locksys::owns_exclusive_global_latch());

  if (lock_deadlock_found) {
    fputs(
        "------------------------\n"
        "LATEST DETECTED DEADLOCK\n"
        "------------------------\n",
        file);

    if (!srv_read_only_mode) {
      ut_copy_file(file, lock_latest_err_file);
    }
  }
```

"只保留最近一次"的实现就是**每次 `rewind` 覆盖写**（`lock0lock.cc:6344-6359`）：

```cpp
/** rewind(3) the file used for storing the latest detected deadlock and
print a heading message to stderr if printing of all deadlocks to stderr
is enabled. */
void Deadlock_notifier::start_print() {
  /* I/O operations on lock_latest_err_file require exclusive latch on
  lock_sys */
  ut_ad(locksys::owns_exclusive_global_latch());

  rewind(lock_latest_err_file);
  ut_print_timestamp(lock_latest_err_file);

  if (srv_print_all_deadlocks) {
    ib::info(ER_IB_MSG_643) << "Transactions deadlock detected, dumping"
                            << " detailed information.";
  }
}
```

末尾 `*** WE ROLL BACK TRANSACTION (N) ***` 与置位（`lock0lock.cc:6455-6475`）：

```cpp
  const auto victim_it =
      std::find(trxs_on_cycle.begin(), trxs_on_cycle.end(), victim_trx);
  ut_ad(victim_it != trxs_on_cycle.end());
  const auto victim_pos = std::distance(trxs_on_cycle.begin(), victim_it);
  ut::ostringstream buff;
  buff << "*** WE ROLL BACK TRANSACTION (" << (victim_pos + 1) << ")\n";
  print(buff.str().c_str());
  DBUG_PRINT("ib_lock", ("deadlock detected"));

#ifdef UNIV_DEBUG
  /* We perform this check only after information is output, to give a
  developer as much information as we can for debugging the problem */
  for (const trx_t *trx : trxs_on_cycle) {
    ut_ad(is_allowed_to_be_on_cycle(trx->lock.wait_lock));
  }
#endif /* UNIV_DEBUG */

  lock_deadlock_found = true;
}
```

/* 【注】★ `lock_deadlock_found` **一旦置位永不复位**——所以从这一刻起
   每次 monitor 输出都会带上同一个死锁（直到被下一次 `rewind` 覆盖）。
   这就是为什么"只保留最近一次"而不是"只打印一次"。 */

### 相关系统变量

```cpp
static MYSQL_SYSVAR_BOOL(status_output, srv_print_innodb_monitor,
                         PLUGIN_VAR_OPCMDARG,
                         "Enable InnoDB monitor output to the error log.",
                         nullptr, nullptr, false);

static MYSQL_SYSVAR_BOOL(status_output_locks, srv_print_innodb_lock_monitor,
                         PLUGIN_VAR_OPCMDARG,
                         "Enable InnoDB lock monitor output to the error log."
                         " Requires innodb_status_output=ON.",
                         nullptr, nullptr, false);

static MYSQL_SYSVAR_BOOL(
    print_all_deadlocks, srv_print_all_deadlocks, PLUGIN_VAR_OPCMDARG,
    "Print all deadlocks to MySQL error log (off by default)", nullptr, nullptr,
    false);
```

/* 【注】① 三者默认都是 `false`，且 `PLUGIN_VAR_OPCMDARG` ⇒ 可 `SET GLOBAL` 动态改；
   ② `innodb_status_output_locks` 的帮助文本写着 "Requires innodb_status_output=ON"，
   但 **on_check/on_update 都是 nullptr，代码里没有强制联动**——
   实际生效点是 `lock0lock.cc:5014` 的 `bool monitor = srv_print_innodb_lock_monitor;`，
   即使 `innodb_status_output=OFF`，只要 `_locks=ON` 且执行了 SHOW，锁详情照样打印。 */

★ **不存在 `Innodb_deadlocks`**（全仓 0 命中）。8.0.39 里**没有可从 SHOW STATUS 读的死锁计数器**——想统计死锁只能开 `innodb_print_all_deadlocks` 去 error log 数。唯一与 monitor 输出相关的 status var 是：

```cpp
    {"truncated_status_writes",
     (char *)&export_vars.innodb_truncated_status_writes, SHOW_LONG,
     SHOW_SCOPE_GLOBAL},
```

（对外名 `Innodb_truncated_status_writes`；链路 `srv_truncated_status_writes++` → `export_vars.innodb_truncated_status_writes`）

## 五、其余 SHOW 命令逐个

### 5.1 `SHOW ENGINE INNODB MUTEX`

- 语法仍在（`sql_yacc.yy` 有 `show_engine_mutex_stmt`），**源码未见移除或废弃标记**
- 权限 `PROCESS_ACL`；实现 `innodb_show_latch_status()` = mutex + rwlock 两部分
- **输出默认基本为空**：监控由 latch monitor 控制
```c
      if (MONITOR_IS_ON(MONITOR_LATCHES)) { mutex_monitor->enable(); }
```
  ⇒ 必须先 `SET GLOBAL innodb_monitor_enable='latch'`（或 `'all'`）
- 代价：持 `rw_lock_list_mutex` 遍历全局 rwlock 链表；打开 latch monitor 后本身还有插桩开销
- **结论**：实用价值很低（spin 计数已恒为 0），建议用 PFS 的 mutex/rwlock 实例表替代

### 5.2 `SHOW STATUS` / `SHOW GLOBAL STATUS` / `SHOW SESSION STATUS`

见 [`status_variables.md`](status_variables.md)。核心：**默认 SESSION**，三者都是 PFS 表的语法糖，`SHOW STATUS` 自身不计入统计。

### 5.3 `SHOW VARIABLES` / `SHOW GLOBAL VARIABLES`

→ `performance_schema.session_variables` / `global_variables`；默认同样是 SESSION。

### 5.4 ★ `SHOW ENGINE PERFORMANCE_SCHEMA STATUS`（很有价值）

`storage/perfschema/ha_perfschema.cc`：

```c
/**
  SHOW ENGINE PERFORMANCE_SCHEMA STATUS.
  ...
    Note about naming conventions:
    - Internal buffers exposed as a table in the performance schema are named
    after the table, as in 'events_waits_current'
    - Internal buffers not exposed by a table are named with parenthesis,
    as in '(pfs_mutex_class)'.
*/
```

逐项输出 `events_waits_current.size/.count`、`events_waits_history.size/.count/.memory`、`(pfs_mutex_class).size/.count/.memory`、`(pfs_rwlock_class).*` 等，并累加 `total_memory`。

`pfs.cc` 文档注释：

```
  This auditing interface consists of:
  SHOW ENGINE PERFORMANCE_SCHEMA STATUS;
  It displays data related to the memory usage of the performance schema,
  as well as statistics about lost events, if any.
```

**判读要点**：

- 三列 `Type=performance_schema / Name=<buffer>.size|.count|.memory / Status=<数值>`
- **带括号名的缓冲区 = 没有对应 PFS 表的内部数组**
- `total_memory` = PFS 总内存占用

⇒ **排查"PFS 占了多少内存""有没有丢事件"用这个**。

### 5.5 `SHOW CREATE TABLE` / `SHOW TABLE STATUS` / `SHOW INDEX`

- `SHOW CREATE TABLE|VIEW`：`Sql_cmd_show_create_table`（`m_is_view` 区分）。执行体在**局部 LEX 上展开表/视图**：
```c
  // Prepare a local LEX object for expansion of table/view
  LEX *old_lex = thd->lex; LEX local_lex; Pushed_lex_guard lex_guard(thd, &local_lex);
  lex->only_view = m_is_view;
  // Disable constant subquery evaluation as we won't be locking tables.
  lex->context_analysis_only = CONTEXT_ANALYSIS_ONLY_VIEW;
```
  代价：需要 DD 读取与 MDL（`Sql_cmd_show_table_base` 系列有 `try_acquire_high_prio_shared_mdl_lock()`，注释说明为避免与 MDL 子系统外的死锁，冲突时选择不等待）
- `SHOW TABLE STATUS` → I_S `TABLES` system view（`include_status_fields=true`）。**动态统计可能需要开表取**：

```c
/** The class hold dynamic table statistics for a table.
  ... Overall aim of introducing this cache is to avoid making
  multiple calls to same SE API to retrieve the statistics. */
class Table_statistics { ... };
enum class enum_table_stats_type { TABLE_ROWS, TABLE_AVG_ROW_LENGTH, DATA_LENGTH,
  MAX_DATA_LENGTH, INDEX_LENGTH, ..., CHECK_TIME, INDEX_COLUMN_CARDINALITY };
```
  ⇒ 大 schema 上会慢
- `SHOW INDEX|KEYS` → I_S **`SHOW_STATISTICS`**，排序 `ORDER BY INDEX_ORDINAL_POSITION, COLUMN_ORDINAL_POSITION`

### 5.6 `SHOW MASTER STATUS` / `SHOW REPLICA STATUS`

权限：`SUPER_ACL | REPL_CLIENT_ACL`。字段名（8.0.39 已改为 source/replica 术语）：

```c
  field_list->push_back(new Item_empty_string("Relay_Source_Log_File", FN_REFLEN));
  field_list->push_back(new Item_empty_string("Replica_IO_Running", 3));
  field_list->push_back(new Item_empty_string("Replica_SQL_Running", 3));
  field_list->push_back(new Item_return_int("Seconds_Behind_Source", 10, MYSQL_TYPE_LONGLONG));
  field_list->push_back(new Item_return_int("SQL_Delay", 10, MYSQL_TYPE_LONG));
  field_list->push_back(new Item_return_int("SQL_Remaining_Delay", 8, MYSQL_TYPE_LONG));
  field_list->push_back(new Item_empty_string("Replica_SQL_Running_State", 20));
```

**延迟判定的坑**（源码可证）：

- `Seconds_Behind_Source` 是 `LONGLONG` 且**可为 NULL**；与 source 时钟不可比时会**置 0 并告警**：
```c
    LogErr(WARNING_LEVEL, ER_RPL_REPLICA_SECONDS_BEHIND_SOURCE_DUBIOUS, ...);
```
  （注释：`mi->clock_diff_with_master = 0; /* The "most sensible" value */`）
- `SQL_Delay` 是**配置的**延迟；`SQL_Remaining_Delay` 仅当处于 `stage_sql_thd_waiting_until_delay` 时才算，否则 NULL
- **`Seconds_Behind_Source` 只看"已收到的 event 落后多少"** ⇒ IO 线程断了它**不反映真实落后**
- 更可靠：配合 `performance_schema.replication_connection_status` / `replication_applier_status_by_worker`

### 5.7 `SHOW BINLOG EVENTS`

`mysql_show_binlog_events()`（`sql/binlog.cc`），权限 `REPL_SLAVE_ACL`。

代价：**打开并顺序扫描 binlog 文件**；不开 `LIMIT` 在大 binlog 上代价显著。

### 5.8 `SHOW OPEN TABLES`

- **走老 I_S schema-table 路径**（`SCH_OPEN_TABLES`），不是 system view
- flags：`CF_STATUS_COMMAND | CF_REEXECUTION_FRAGILE | CF_HAS_RESULT_SET`
  ⇒ `CF_REEXECUTION_FRAGILE` 意味着**不能被安全重执行**（与 prepared statement / 复制重放相关）
- 代价：遍历 table cache / open tables 列表

### 5.9 `SHOW WARNINGS` / `SHOW ERRORS`

`mysqld_show_warnings(THD *thd, ulong levels_to_show)`（`sql/sql_error.cc`）。

**ERRORS 就是 WARNINGS 的一个 level 过滤**：

```c
bool Sql_cmd_show_errors::execute_inner(THD *thd) {
  return mysqld_show_warnings(thd, 1UL << (uint)Sql_condition::SL_ERROR);
}
```

⚠️ 语义关键：**是 per-connection 的诊断区（Diagnostics Area）**，每次语句会清空/覆盖。

### 5.10 `SHOW PROFILE` / `SHOW PROFILES`

**8.0.39 未移除，但 `SHOW PROFILES` 已明确废弃** —— `sql_yacc.yy`：

```
show_profiles_stmt:
          SHOW PROFILES_SYM
          {
            push_warning_printf(YYTHD, Sql_condition::SL_WARNING,
                                ER_WARN_DEPRECATED_SYNTAX, ...,
                                "SHOW PROFILES", "Performance Schema");
```

其他证据：

- 实现仍在 `sql/sql_profile.cc`（`PROFILING::show_profiles()`）
- 受编译开关控制：
```c
#if defined(ENABLED_PROFILING) ...
#else my_error(ER_FEATURE_DISABLED, MYF(0), "SHOW PROFILES", "enable-profiling");
```
- 状态变量 `Com_show_profile` / `Com_show_profiles` 仍在

⚠️ **`SHOW PROFILE`（单数）这条路径未见同样的语法层废弃警告（源码无直接证据）**，但两者共用同一套已废弃的 PROFILING 设施。官方替代：Performance Schema。

### 5.11 `SHOW PROCESSLIST`

实现在 `sql/sql_show_processlist.cc`，注释原文：

```
  If the Performance Schema is configured to support SHOW PROCESSLIST,
  then execute a query on performance_schema.processlist. Otherwise,
  fall back to the legacy method.
```

详见 [`processlist.md`](processlist.md)。

---

### 改写总表：每个命令走哪条路

| 命令 | 路径 | 改写目标 | 权限 |
|---|---|---|---|
| `SHOW [GLOBAL\|SESSION] STATUS` | A（PFS） | `performance_schema.global_status` / `session_status` | 表上 SELECT |
| `SHOW [GLOBAL\|SESSION] VARIABLES` | A（PFS） | `performance_schema.global_variables` / `session_variables` | 表上 SELECT |
| `SHOW PROCESSLIST` | A（PFS，可回落） | `performance_schema.processlist`；否则 `mysqld_list_processes()` | PROCESS（无则只看到自己） |
| `SHOW CHARSETS` / `COLLATIONS` / `DATABASES` / `TABLES` / `COLUMNS` / `KEYS` / `TRIGGERS` / `PROCEDURES` / `EVENTS` | B（DD system view） | `I_S.CHARACTER_SETS` / `COLLATIONS` / `SCHEMATA` / `TABLES` / `COLUMNS` / **`SHOW_STATISTICS`** / `TRIGGERS` / `ROUTINES` / `EVENTS` | 表上 SELECT + schema 级 |
| **临时表**的 `SHOW COLUMNS` / `KEYS` | B 的例外 | 老式 I_S 插件表 `SCH_TMP_TABLE_COLUMNS` / `SCH_TMP_TABLE_KEYS` | 直接放行 |
| `SHOW ENGINE STATUS` / `MUTEX` | **noplan** | 不改写，直接 `ha_show_status()` | PROCESS |
| `SHOW ENGINE LOGS` | **noplan** | `ha_show_status(HA_ENGINE_LOGS)` | FILE |
| `SHOW CREATE TABLE` / `VIEW` | **noplan** | 直接读 DD | 表上 SELECT |
| `SHOW BINLOG EVENTS` | — | — | `REPL_SLAVE_ACL` |
| `SHOW BINARY LOGS` | — | — | `SUPER \| REPL_CLIENT_ACL` |
| `SHOW DATABASES` | B | `I_S.SCHEMATA` | 仅 `--skip-show-database` 时要 `SHOW_DB_ACL` |

改写发生在**解析期**（`PT_show_*::make_cmd`），不是执行期：

```cpp
Sql_cmd *PT_show_status::make_cmd(THD *thd) {
  LEX *lex = thd->lex;
  lex->sql_command = m_sql_command;

  if (m_wild.str && lex->set_wild(m_wild)) return nullptr;  // OOM

  if (m_var_type == OPT_SESSION) {
    if (build_show_session_status(m_pos, thd, lex->wild, m_where) == nullptr)
      return nullptr;
  } else if (m_var_type == OPT_GLOBAL) {
    if (build_show_global_status(m_pos, thd, lex->wild, m_where) == nullptr)
      return nullptr;
  }
  return &m_sql_cmd;
}
```

```cpp
Sql_cmd *PT_show_variables::make_cmd(THD *thd) {
  LEX *lex = thd->lex;
  lex->sql_command = m_sql_command;

  if (m_wild.str && lex->set_wild(m_wild)) return nullptr;  // OOM

  if (m_var_type == OPT_SESSION) {
    if (build_show_session_variables(m_pos, thd, lex->wild, m_where) == nullptr)
      return nullptr;
  } else if (m_var_type == OPT_GLOBAL) {
    if (build_show_global_variables(m_pos, thd, lex->wild, m_where) == nullptr)
      return nullptr;
  }
  return &m_sql_cmd;
}
```

/* 【注】★ 因为改写发生在解析期，`SHOW STATUS LIKE 'xxx'` / `... WHERE ...`
   都能自然地变成子查询上的 `WHERE`——**复用优化器**这一点在 parse tree 阶段就完成了，
   而不是在执行时手搓过滤。 */

### `SHOW CREATE TABLE`：noplan，直接走 DD

```cpp
/// Represents SHOW CREATE TABLE/VIEW statement.

class Sql_cmd_show_create_table : public Sql_cmd_show_noplan {
 public:
  Sql_cmd_show_create_table(bool is_view, Table_ident *table_ident)
      : Sql_cmd_show_noplan(SQLCOM_SHOW_CREATE),
        m_is_view(is_view),
        m_table_ident(table_ident) {}
  bool check_privileges(THD *thd) override;
  bool execute_inner(THD *thd) override;

 private:
  const bool m_is_view;
  Table_ident *const m_table_ident;
};
```

/* 【注】★ 它**没有**改写成 SELECT——因为"打印建表语句"无法用 SELECT 表达，
   必须直接读 DD 生成文本。这是 `Sql_cmd_show_noplan` 存在的理由。 */

### `SHOW PROFILE` / `SHOW PROFILES`

★ 这两个 `SQLCOM_SHOW_PROFILE` / `SQLCOM_SHOW_PROFILES` 在 8.0.39 的
`mysql_execute_command()` 枚举里**仍然存在**，但 `PROFILING` 功能在 8.0 已被 PFS 取代——
`SHOW PROFILES` 会返回空或提示改用 `performance_schema`。排查请直接用 PFS 的
`events_statements_*` 表族（见 [`pfs/pfs.md`](pfs/pfs.md)）。

### 命令对象一览（`sql/sql_show.h`）

```cpp
class Sql_cmd_show_status : public Sql_cmd_show {
 public:
  Sql_cmd_show_status() : Sql_cmd_show(SQLCOM_SHOW_STATUS) {}
  bool execute(THD *thd) override;
};
```

```cpp
class Sql_cmd_show_variables : public Sql_cmd_show {
 public:
  Sql_cmd_show_variables() : Sql_cmd_show(SQLCOM_SHOW_VARIABLES) {}
};
```

```cpp
class Sql_cmd_show_processlist : public Sql_cmd_show {
 public:
  Sql_cmd_show_processlist() : Sql_cmd_show(SQLCOM_SHOW_PROCESSLIST) {}
  explicit Sql_cmd_show_processlist(bool verbose)
      : Sql_cmd_show(SQLCOM_SHOW_PROCESSLIST), m_verbose(verbose) {}
  bool check_privileges(THD *thd) override;
  bool execute_inner(THD *thd) override;

  void set_use_pfs(bool use_pfs) { m_use_pfs = use_pfs; }
  bool verbose() const { return m_verbose; }

 private:
  bool use_pfs() { return m_use_pfs; }

  const bool m_verbose{false};
  bool m_use_pfs{false};
};
```

/* 【注】★ `Sql_cmd_show_variables` **空实现**——它什么都不用做，
   因为改写已在解析期完成，执行时只是走 `Sql_cmd_select::execute()`。
   对比 `Sql_cmd_show_status` 还留了个 `execute()`（用于 PFS 未启用时的回落判断）。 */

## 六、可观测性

### 观测对象 → 手段 速查

| 我想看 | 手段 | 入口 |
|---|---|---|
| InnoDB 整体状态 | SHOW | `SHOW ENGINE INNODB STATUS`（各段判读见 4.7） |
| **死锁详情** | SHOW | `SHOW ENGINE INNODB STATUS` → `LATEST DETECTED DEADLOCK`（逐字段见 4.3） |
| **所有死锁（不只最近一次）** | 变量 + error log | `SET GLOBAL innodb_print_all_deadlocks=ON` |
| **PFS 内存占用 / 丢事件** | SHOW | `SHOW ENGINE PERFORMANCE_SCHEMA STATUS` |
| 状态变量 | SHOW / PFS | `SHOW GLOBAL STATUS` 或 `performance_schema.global_status`（见 status_variables.md） |
| 系统变量来源 | PFS 表 | `performance_schema.variables_info`（见 status_variables.md） |
| 表结构 | SHOW | `SHOW CREATE TABLE` / `SHOW INDEX` |
| 复制延迟 | SHOW | `SHOW REPLICA STATUS`（注意 `Seconds_Behind_Source` 的坑，见 5.6） |
| binlog 内容 | SHOW | `SHOW BINLOG EVENTS`（务必带 LIMIT） |
| 当前会话的警告 | SHOW | `SHOW WARNINGS`（per-connection，会被下一条语句覆盖） |
| 当前有哪些连接 | SHOW / PFS | 见 [`processlist.md`](processlist.md) |

### 典型用法

```sql
-- ① InnoDB 死锁（LATEST 段）
SHOW ENGINE INNODB STATUS\G      -- 找 LATEST DETECTED DEADLOCK 段

-- ② 打开全部死锁记录（重启后失效，需写配置）
SET GLOBAL innodb_print_all_deadlocks = ON;

-- ③ PFS 自身内存与丢事件
SHOW ENGINE PERFORMANCE_SCHEMA STATUS;

-- ④ 判断是否曾截断过 InnoDB monitor 输出
SELECT VARIABLE_VALUE FROM performance_schema.global_status
 WHERE VARIABLE_NAME = 'Innodb_truncated_status_writes';
```

---

## 七、★ 工程实现技法

### 7.1 用"改写为 SELECT"复用优化器

把 SHOW 改写成 `SELECT * FROM (SELECT ... FROM <table>) alias WHERE ...` ⇒ 直接复用查询优化器（索引下推、WHERE 过滤、排序），不必为每个 SHOW 单独实现。这是 8.0 大量 SHOW 的实现方式。

（代价：过滤发生在物化之后，所以 `LIKE` 只省输出不省物化——见 `status_variables.md`）

### 7.2 用 nowait latch 避免自伤

后台 periodic monitor 用 `MUTEX_NOWAIT` 模式（最多试 20 次，拿不到就跳过并打印 `FAIL TO OBTAIN LOCK MUTEX, SKIP LOCK INFO PRINTING`）——**监控不能把自己变成故障源**。

### 7.3 用计数器暴露"看不见的降级"

截断不只在输出里插 `... truncated...`，还累加 `srv_truncated_status_writes` 并暴露为状态变量 ⇒ 单次输出可能看不到，但计数器能发现"曾经发生过"。

### 7.4 局部 LEX 做视图/表展开

`SHOW CREATE TABLE` 在**局部 LEX**上展开，避免污染主查询的 LEX，并 `context_analysis_only = CONTEXT_ANALYSIS_ONLY_VIEW` 禁用常量子查询求值（因为不锁表）。

### 7.5 废弃用"解析期 warning"而非直接删

`SHOW PROFILES` 在 yacc 里就 push `ER_WARN_DEPRECATED_SYNTAX` ⇒ 给用户迁移窗口，同时保留兼容性。

---

## 八、Misc（易混淆点）

| 混淆 | 澄清 |
|---|---|
| SHOW 都是独立实现？ | ❌ 8.0 里多数被**改写成 SELECT**（PFS 表或 DD system view） |
| `SHOW VARIABLES` 改写的是 `variables_info`？ | ❌ 是 `performance_schema.global_variables` / `session_variables`；`variables_info` 是记录"变量来源"的另一个表 |
| `SHOW OPEN TABLES` 也走 system view？ | ❌ 走**老 I_S schema-table**路径（flags 无 `CF_SHOW_USES_SYSTEM_VIEW`） |
| `SHOW ENGINE INNODB STATUS` 能并发跑？ | ❌ `srv_monitor_file_mutex` 全程持有 ⇒ **同一时刻只有一个** |
| 死锁段是"全部死锁"？ | ❌ **只有最近一次**（除非开 `innodb_print_all_deadlocks`） |
| 判断截断看输出里的 `... truncated...`？ | ⚠️ 更可靠是看状态变量 **`Innodb_truncated_status_writes`**（单次输出可能恰好没被截断） |
| 截断上限是 `SHOW_ENGINE_STATUS_SIZE`？ | ❌ **本仓库无此符号**；是 InnoDB 的 `MAX_STATUS_SIZE = 1048576`（1 MiB） |
| `SEMAPHORES` 段的 spin 数有参考价值？ | ❌ **恒为 0**（8.0 已移除插桩，注释明确 `deprecated ... prints all 0 for compatibility`） |
| 受害者是"事务大的"被回滚？ | ❌ 是 **权重小的**被回滚（`TRX_WEIGHT = undo_no + lock 结构数`）；且**编辑过非事务表的一律更"重"不会被选**；high priority 事务有仲裁优先 |
| `TRX_WEIGHT` 用的是 undo 字节量？ | ❌ 是 **undo 记录条数** |
| `Seconds_Behind_Source` 能反映真实落后？ | ⚠️ 只看**已收到的 event**；IO 线程断了它不反映；且与 source 时钟不可比时会置 0 并告警 |
| `SHOW ERRORS` 与 `SHOW WARNINGS` 是两套实现？ | ❌ **同一实现**，ERRORS 只是 level 过滤 |
| `SHOW PROFILE` 被移除了？ | ❌ 语法与实现都在（受 `ENABLED_PROFILING` 编译开关）；`SHOW PROFILES` 有明确的废弃 warning |
| `SHOW ENGINE INNODB MUTEX` 能直接看到 mutex？ | ❌ **默认空**，需先 `SET GLOBAL innodb_monitor_enable='latch'` |

---

## 参考

- *MySQL 8.0 Reference Manual*: *SHOW Statements* / *SHOW ENGINE Syntax* / *InnoDB Standard Monitor and Lock Monitor Output* / *SHOW PROFILE*
- 源码：
  - 机制：`sql/sql_yacc.yy`、`sql/parse_tree_nodes.{h,cc}`、`sql/sql_show.h`、`sql/sql_show.cc`、`sql/sql_show_status.cc`、`sql/sql_parse.cc`（`CF_SHOW_USES_SYSTEM_VIEW` 清单）、`sql/dd/info_schema/show.cc` + `show_query_builder.cc`
  - `SHOW ENGINE INNODB STATUS`：`storage/innobase/handler/ha_innodb.cc`（`innodb_show_status` / `innobase_show_status`）、`storage/innobase/srv/srv0srv.cc`（`srv_printf_innodb_monitor` + `srv_stages` + `MAX_MUTEX_NOWAIT`）、`storage/innobase/lock/lock0lock.cc`（`Deadlock_notifier` / `lock_rec_print`）、`storage/innobase/lock/lock0wait.cc`（`lock_wait_choose_victim`）、`storage/innobase/trx/trx0trx.{h,cc}`（`TRX_WEIGHT` / `trx_weight_ge` / `trx_print_low`）、`storage/innobase/sync/sync0sync.cc`（`sync_print`）、`storage/innobase/log/log0log.cc`（`log_print`）、`storage/innobase/buf/buf0buf.cc`（`buf_print_io`）
  - 其余命令：`sql/binlog.cc`、`sql/rpl_source.cc`、`sql/rpl_replica.cc`、`sql/sql_error.cc`、`sql/sql_profile.cc`、`sql/sql_reload.cc`
  - PFS STATUS：`storage/perfschema/ha_perfschema.cc`
- [`processlist.md`](processlist.md)（`SHOW PROCESSLIST`）· [`status_variables.md`](status_variables.md)（状态变量体系 + counter/gauge）· [`pfs/pfs_events.md`](pfs/pfs_events.md)（事件表族）· [`../README.md`](../README.md)（观测手段全景与决策树）
