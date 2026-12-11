# mysql 命令行客户端（`client/mysql.cc`）深度解析

> 基于本仓库 8.0.39 源码，`client/mysql.cc`（5473 行，版本串 `VER = "14.14"`，见 `client/mysql.cc:103`）。涵盖启动与建连、交互/批量双入口、客户端侧语句切分状态机、内置命令表与分派、四种结果输出、tee/pager 双写、Ctrl-C 的 `KILL QUERY`、计时语义与补全预取。
>
> **边界**：本篇第一主语是**命令行客户端程序**（`client/mysql.cc`，配套 `client/readline.cc`、`client/completion_hash.cc`）。它调用的库如何把 `mysql_*` 调用翻译成协议包（连接/认证两级状态机、NET/VIO、文本与二进制协议、store/use 两种结果集）见 [`client_api.md`](client_api.md)；服务端如何分派 `COM_*` 见 [`query/01_protocol_to_dispatch.md`](query/01_protocol_to_dispatch.md)。本篇不讲协议字节布局。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - [文件地图：5473 行怎么读](#文件地图5473-行怎么读)
  - [主链路](#主链路)
  - [端到端时序：一条 SELECT 的生命周期](#端到端时序一条-select-的生命周期)
  - [启动：main 的初始化顺序](#启动main-的初始化顺序)
  - [选项表：三种绑定方式](#选项表三种绑定方式)
  - [建连：选项到 mysql_options 的一次性翻译](#建连选项到-mysql_options-的一次性翻译)
  - [双入口：read_and_execute](#双入口read_and_execute)
  - [三种输入源：管道、-e、source](#三种输入源管道-e-source)
  - [程序状态：谁持有跨行状态](#程序状态谁持有跨行状态)
  - [语句切分：add_line 状态机](#语句切分add_line-状态机)
  - [错误与返回值的三级契约](#错误与返回值的三级契约)
  - [内置命令：commands 表与两个 find_command](#内置命令commands-表与两个-find_command)
  - [执行：com_go 的 store/use 分叉](#执行com_go-的-storeuse-分叉)
  - [多语句与多结果集：两个不同的东西](#多语句与多结果集两个不同的东西)
  - [内置命令实现](#内置命令实现)
  - [重连：三处不同的实现](#重连三处不同的实现)
  - [输出：四种格式与列宽](#输出四种格式与列宽)
  - [tee 与 pager](#tee-与-pager)
  - [中断：Ctrl-C 与独立连接 KILL QUERY](#中断ctrl-c-与独立连接-kill-query)
  - [计时：times() 的语义](#计时times-的语义)
  - [补全：三条预取 SQL](#补全三条预取-sql)
  - [提示符：每次重建的格式化器](#提示符每次重建的格式化器)
  - [history 与 syslog](#history-与-syslog)
  - [性能画像：四条固定开销](#性能画像四条固定开销)
- [可观测性](#可观测性)
- [★ 本机制里的工程实现技法](#-本机制里的工程实现技法)
- [会话一致性：五个容易踩的组合](#会话一致性五个容易踩的组合)
- [FAQ](#faq)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

`mysql` 是 MySQL 官方的交互式命令行客户端：读一行（或一个脚本）、把它拼成一条语句、通过 libmysqlclient 发给服务端、再把结果渲染成表格/纵向/制表符/HTML/XML。它在整条链路里是**最左端的消费者**：

```
终端/脚本 ──readline──► glob_buffer ──切分──► mysql_real_query ──► libmysqlclient ──► mysqld
                                                                       │
        stdout/文件/分页器 ◄── tee_write ◄── print_table_data ◄── MYSQL_RES
```

理解它要抓住一条主线：**协议全部下沉在库里，CLI 只拥有"程序"这一层**——终端交互、语句切分、结果排版、本地命令、进程信号。全文件没有任何一处手工拼 `COM_*` 包，`mysql_real_connect`、`mysql_select_db`、`mysql_stat`、`mysql_reset_connection` 都是库 API。

### 用途

它承担四类职责，边界清晰：

| 职责 | 载体 | 说明 |
| --- | --- | --- |
| 输入组织 | `readline` / `batch_readline` + `glob_buffer` | 跨行拼接、引号/注释状态、提示符 |
| 语句切分与本地命令 | `add_line` + `commands[]` | `;`/`\g`/`DELIMITER`、`source`/`use`/`tee` 等 |
| 结果渲染 | `print_table_data*` + `tee_*` | 五种输出形态、二进制列 hex、tee 文件 |
| 进程级行为 | 信号处理 + `mysql_end` | Ctrl-C 杀查询、SIGHUP 优雅退出、history |

### 版本演进

| 版本 | 变化 |
| --- | --- |
| 5.x | `\g`/`\G`/`DELIMITER`/`tee`/`pager` 已定型；`--quick` 与 store/use 的绑定已存在 |
| 8.0 | 增加 `--binary-as-hex`（`opt_binhex`）、`--binary-mode`、`--network-namespace`、多因素认证密码选项（`--password1/2/3`）、`query_attributes` 与 `resetconnection` 内置命令、`ssl_session_data_print`；`--compress` 被标记 deprecated 并提示改用 `--compression-algorithms`（`client/mysql.cc:2112-2114`） |
| 8.0.26 | `--binary-as-hex` 在"stdin 与 stdout 都是 tty"时默认开启（`client/mysql.cc:1334-1335`） |
| 8.0.39 | 现状：`USE_POPEN` 只在非 Windows 定义（`client/mysql.cc:83-89`），因此 pager/`tee` 命令/`\!`/`edit` 在 Windows 上不可用 |

---

## 理论基础

### 设计思想与权衡

**① 库是引擎，CLI 是外壳。** CLI 对协议的"知识"只有一个常量：`connect_flag` 与两次 `mysql_options` 的写法。它把"连接怎么握手、SSL 怎么协商、caching_sha2 怎么算"全部让给库；自己只回答"用户敲的这一行，是要发给服务端，还是我自己处理"。这条边界带来一个可验证的结果：`sql_real_connect()` 调 `mysql_real_connect` 时**密码参数恒为 `nullptr`**（`client/mysql.cc:4591`），密码经由 `MYSQL_OPT_USER_PASSWORD` 通道进入库，CLI 连"把密码递给谁"都不关心。

**② 两套终止机制并存，靠分支顺序定优先级。** `\g`/`\G` 是"反斜杠单字符命令"，`DELIMITER` 是"字符串前缀匹配"。二者都能结束一条语句，但判定发生在**同一个字符循环的不同分支**里：反斜杠分支（2492）在 delimiter 分支（2543）之前。于是 `delimiter $$` 之后 `\g` 仍然有效，而 `$$` 不会影响 `\g` 的识别。代价是两种机制的边角组合需要靠 `find_command` 的"让路规则"（2420-2423）兜住：一行里只要出现 `\g` 或当前 delimiter，就不做整行命令分派，交给逐字符状态机。

**③ 缓冲区"三级 + 原地压缩"。** 一级是 `readline` 返回的行；二级是跨行累积的 `glob_buffer`；三级是 `add_line` 内部的 `pos`/`out` 双指针——**在同一块行缓冲上边读边写**，删除注释与命令参数后不留空洞。这避免了为"去注释"再分配一份缓冲，代价是任何一处 `continue` 都必须保证 `out <= pos` 且不越界。

**④ 命令表用"函数指针是否为空"做隐式分区。** 表里既有 27 条真正可执行的命令（有 `func`），也有 726 条纯 SQL 关键字（`func == nullptr`，只喂 readline 补全与 `help` 列表）。分区不是靠长度常量，而是靠两处循环条件 `commands[i].func`（1226、2440）。这个设计省掉一个计数字段，但把"可执行命令必须永远排在关键字区之前"变成了**不可见的排序契约**。

**⑤ 输出格式是能力驱动的策略链，不是独立渲染器。** 五种格式共享同一个 `MYSQL_RES`，差异只体现在"取行方式"和"补白算法"上；而 `--column-type-info` 只在默认表格路径里被调用（3594），因为只有那条路径会先遍历字段再遍历行。

### 理论溯源

- **Command 模式**：`COMMANDS{name, cmd_char, func, takes_params, doc}` + `commands[]` 表把"命令名/缩写/参数性/帮助文本/实现"绑成一条记录；`\x` 与 `x` 两种入口最终都落到同一批 `com_*` 函数。
- **State 模式**：`add_line` 在字符级维护 `in_string`（引号）、`ml_comment`（块注释）、`ss_comment`（`/*!` 条件注释 / `/*+` hint）三个状态；前两个跨行保存在调用方，第三个是行内局部变量。
- **Decorator / 双写**：`tee_*` 不是管道，而是在每次写主输出流的同时向 `OUTFILE` 再写一遍，相当于给输出流包了一层"复制到文件"的装饰。
- **Iterator**：`while ((cur = mysql_fetch_row(result)))` 是结果行的迭代器协议；`\G` 与表格模式只是同一个迭代器的两种渲染。
- **Lazy initialization**：`server_version_string()`（4947）与 `init_username()`（5389）都等到第一次被提示符/`status` 需要时才发查询。

### 算法与数据结构

| 结构 | 形态 | 为什么 | 代价 |
| --- | --- | --- | --- |
| `COMMANDS commands[]` | 扁平数组，`func` 做分区哨兵 | 常量表、零初始化成本、可被 readline 直接遍历 | 必须手工保证"命令在前、关键字在后"；查找是 O(n) 线性扫描 |
| `glob_buffer`（`String`） | 可增长字节缓冲 | 一条语句可能跨任意多行；批量模式初值直接给 `batch_io_size`（16MB） | 单条超长语句会整体驻留 |
| `line` 原地压缩 | `pos`/`out` 双指针 | 去注释/去命令参数不需要第二块缓冲 | 任何分支都要自己保证 `out` 不越过 `pos` |
| `field->max_length` 覆写 | 把"显示宽度"写回字段元数据 | 表格、纵向、hex 三条路径共用同一宽度 | 覆盖了库算出的真实最大长度，语义被复用 |
| `MYSQL_RES` + `MYSQL_ROW` | store 为链表、use 为网络游标 | 由 `quick` 决定 | quick 下拿不到 `num_rows`，列宽退化为声明宽度 |
| `pager` / `OUTFILE` | 两个 `FILE*` | pager 是主输出，tee 是旁路复制 | 每语句一次 `popen`/`pclose`；hex 输出绕过 tee |

### 三方职责切分

| 职责 | CLI | libmysqlclient | 服务端 |
| --- | --- | --- | --- |
| 语句切分（`;`、`DELIMITER`） | 做 | 不做 | 不做 |
| `\g`/`\G`/`\c` 等短命令 | 做 | 不做 | 不做 |
| 协议包编解码 | 不做 | 做 | 做 |
| 认证算法 | 不做（只选插件名） | 做 | 做 |
| 结果集缓冲 | 决定 store/use | 执行 | 流式发送 |
| 结果排版 | 做 | 不做 | 不做 |
| 连接保活/重连 | 决策（`reconnect()`） | 执行 | 不感知 |
| 中断 | 决策（另开连接） | 执行 `KILL QUERY` 文本 | 执行 |

### 与库的接缝：CLI 到底用了哪些 API

把 CLI 对 libmysqlclient 的调用按能力归类，能直接看出"协议在库里"这条边界有多硬：

| 能力 | CLI 调用的 API | 对应协议/机制 |
| --- | --- | --- |
| 建连 | `mysql_init`、`mysql_options*`、`mysql_real_connect`、`mysql_close` | 握手、SSL、认证、压缩协商 |
| 选库 | `mysql_select_db`、`mysql_reset_connection` | `COM_INIT_DB`、`COM_RESET_CONNECTION` |
| 发语句 | `mysql_real_query`、`mysql_query` | `COM_QUERY` |
| 取结果 | `mysql_store_result`、`mysql_use_result`、`mysql_fetch_row`、`mysql_fetch_lengths`、`mysql_eof`、`mysql_next_result` | 结果集协议、多结果集 |
| 元数据 | `mysql_fetch_field`、`mysql_field_seek`、`mysql_num_fields`、`mysql_list_fields`、`mysql_fetch_fields` | 列定义包 / `COM_FIELD_LIST` |
| 状态 | `mysql_affected_rows`、`mysql_num_rows`、`mysql_info`、`mysql_warning_count`、`mysql_stat`、`mysql_thread_id`、`mysql_get_host_info`、`mysql_get_proto_info`、`mysql_get_ssl_cipher`、`mysql_get_ssl_session_reused` | OK 包字段 / `COM_STATISTICS` |
| 认证辅助 | `mysql_options4(MYSQL_OPT_USER_PASSWORD)`、`mysql_get_ssl_session_data`、`mysql_free_ssl_session_data` | 多因素密码、TLS 会话复用 |
| 插件 | `mysql_client_find_plugin`（OCI/Kerberos 客户端） | 客户端认证插件 |

CLI **只读**访问的库内部字段只有四个：`mysql.port`、`mysql.unix_socket`、`mysql.net.compress`、`mysql.charset`（`com_status` 与 `construct_prompt` 里）。这四个都是"连接结果"，不是协议状态，因此没有破坏封装。

反过来，凡是"看起来该由库做、实际由 CLI 做"的只有一件：**语句切分**。库把 `COM_QUERY` 的 payload 当不透明字节串，多语句要靠 `CLIENT_MULTI_STATEMENTS` 由服务端拆；CLI 为了让每条语句独立计时/独立渲染/独立报错，选择自己拆并逐条发送。

### 他工具对比

| | mysql CLI | psql | mysqlsh |
| --- | --- | --- | --- |
| 语句切分 | 客户端状态机 + `DELIMITER` | 客户端 + `\` 元命令 | 客户端 + JS/Python 模式 |
| 结果默认形态 | 带边框表格（tty 下 hex 显示二进制） | 对齐表格 | 表格/JSON/垂直 |
| 分页 | `pager`（每条语句 fork 一次 `popen`） | `\pset pager` | 内建 `--pager` |
| 多语句 | 客户端逐条发（`CLIENT_MULTI_STATEMENTS` 也被置位） | `;` 分隔批量发送 | 逐条 |

`psql` 的元命令以 `\` 开头且不与 SQL 语法重叠，而 mysql 的 `DELIMITER` 必须由客户端解释——这是存储过程体里大量 `;` 的必然结果，也是 mysql CLI 必须自带切分器的根本原因。

---

## 核心实现

### 文件地图：5473 行怎么读

第一次读这个文件容易被 754 个元素的命令表打断。按"先骨架、后细节"的顺序，把它切成十段最省力：

| 行区间 | 内容 | 读的必要性 |
| --- | --- | --- |
| 80-135 | 平台宏（`USE_POPEN`/`HAVE_READLINE`）、`MAX_COLUMN_LENGTH`、`batch_io_size` 等常量 | 先看，决定后文哪些分支存在 |
| 140-360 | `STATUS` 结构、`opt_*` 全局、`glob_buffer`/`PAGER`/`OUTFILE`、全部前向声明 | 必读，全局状态的清单 |
| 362-1151 | `COMMANDS` 结构 + `commands[]`（27 条命令 + 726 条关键字 + 哨兵） | 读 374-421 与 1150-1151 即可，关键字区可跳过 |
| 1199-1232 | `DELIMITER_NAME`、`is_delimiter_command`、`get_command_index`、`delimiter_index` | 必读，是切分与分派的下标来源 |
| 1253-1517 | `main` + `mysql_end` | 必读，初始化顺序与退出清理 |
| 1519-1645 | 信号处理：`handle_ctrlc_signal`、`handle_quit_signal`、`kill_query`、`window_resize` | 必读，Ctrl-C 语义 |
| 1649-2178 | `my_long_options`、`usage`、`get_one_option`、`get_options` | 查表用，不必逐行 |
| 2180-2681 | `read_and_execute`、`find_command` 两个重载、`add_line` | **全篇核心，逐行读** |
| 2683-3113 | readline 补全（`build_completion_hash`）、`fix_line`、history/syslog、`reconnect`、`mysql_real_query_for_lazy` | 选读：补全与 history 各读一段 |
| 3115-5473 | 内置命令实现 + 输出渲染 + 建连 + `com_status` + `tee_*` + 提示符 | 按需查：`com_go`(3298)、`print_table_data`(3585)、`sql_real_connect`(4538)、`construct_prompt`(5234) 四段必读 |

三个"看起来该有、实际没有"的函数：`execute_line`（切分与分派都内联在 `add_line`）、`mysql_commands[]`（命令表叫 `commands[]`）、`sql_real_query`（客户端只有 `mysql_real_query`）。在仓库里 grep 这三个名字都找不到定义，不要凭印象引用。

### 主链路

```
main
 ├─ load_defaults("my")                          ← 合并 my.cnf
 ├─ get_options → handle_options → get_one_option
 ├─ sql_connect → sql_real_connect
 │    ├─ mysql_init / init_connection_options
 │    │    └─ set_password_options → get_tty_password
 │    └─ mysql_real_connect(..., passwd=nullptr, connect_flag|CLIENT_MULTI_STATEMENTS)
 ├─ read_and_execute(interactive)
 │    ├─ batch_readline() / readline(prompt)
 │    ├─ find_command(line)            ← 整行就是一条内置命令
 │    └─ add_line()
 │         ├─ '\\' 分支 → find_command('\g') → com_ego → com_go
 │         └─ delimiter 分支
 │              ├─ find_command(buffer) → com_use / com_source / com_delimiter / ...
 │              └─ com_go()
 │                   ├─ mysql_real_query_for_lazy → mysql_real_query
 │                   ├─ quick ? mysql_use_result : mysql_store_result
 │                   ├─ print_table_data{,_vertically,_html,_xml} / print_tab_data
 │                   │    └─ tee_print_sized_data → tee_write → PAGER ( + OUTFILE )
 │                   └─ mysql_next_result 循环
 └─ mysql_end → mysql_close → 写 history → exit(status.exit_status)
```

两条最常用的完整调用栈：

```
① 交互输入一条 SQL
   read_and_execute(true)
     → readline("mysql> ")
     → add_line(glob_buffer, line, len, &in_string, &ml_comment, truncated)
       → com_go(&buffer, nullptr)                 （命中 ';'）
         → mysql_real_query_for_lazy
           → mysql_real_query                       （库内组包/发包）
         → mysql_store_result_for_lazy
         → print_table_data
           → tee_print_sized_data → tee_write → putc(PAGER)

② Ctrl-C 杀正在执行的查询
   SIGINT → handle_ctrlc_signal
     → kill_query("^C")
       → mysql_init + init_connection_options
       → mysql_real_connect                     （第二条独立会话）
       → mysql_real_query("KILL QUERY <原 connection id>")
       → mysql_close
```

### 端到端时序：一条 SELECT 的生命周期

以 `mysql -e "SELECT 1"` 为例，把"从进程启动到退出"的每个阶段列成时序，可以看清哪一步属于 CLI、哪一步属于库：

| 阶段 | CLI 动作 | 行号 | 交给库/服务端 |
| --- | --- | --- | --- |
| 1. 参数 | `load_defaults` 合并 `my.cnf`，`get_options` 解析 | 1313、1321 | — |
| 2. 定模式 | `isatty` 判假 → `batch=true`、`silent=1` | 1278-1281 | — |
| 3. 批量缓冲 | `batch_readline_init(1GB, stdin)`；`-e` 时 `batch_readline_command` | 1325-1326、2047-2055 | — |
| 4. 库初始化 | `mysql_server_init` | 1336 | 初始化客户端库全局（字符集、插件） |
| 5. 建连 | `sql_connect` → `sql_real_connect` → `init_connection_options` | 1345、4538、4687 | `mysql_real_connect`：握手、认证、SSL |
| 6. 预取 | `build_completion_hash(opt_rehash, true)` | 4681 | `-e` 下 `batch=true`，直接 return（2846） |
| 7. 读一行 | `batch_readline`，剥 BOM、拒 0x00 | 2211-2246 | — |
| 8. 切分 | `add_line`：命中 `;` 前先 flush 到 `glob_buffer` | 2458、2543-2556 | — |
| 9. 分流 | `find_command("SELECT 1")` 落空 → `com_go` | 2567-2570 | — |
| 10. 发送 | `mysql_real_query_for_lazy` → `mysql_real_query` | 3336、3095 | 组包、写 socket |
| 11. 取结果 | `mysql_store_result_for_lazy`（非 quick） | 3358 | 读列定义 + 全部行 |
| 12. 渲染 | `-e` 在终端里 `opt_silent=0` → `print_table_data`（表格）；管道/`<` 时 `opt_silent=1` → `print_tab_data` | 3390-3393、1278-1281 | — |
| 13. 统计行 | `put_info("1 row in set", INFO_RESULT)`；batch 且 `verbose<=1` 时被丢弃 | 3416、5008-5009 | — |
| 14. 收尾 | `mysql_next_result` 返回 -1 结束循环；`mysql_free_result` | 3425、3424 | — |
| 15. 退出 | `mysql_end(0)`：写 history（batch 不写）、`mysql_close` | 1457-1516 | `COM_QUIT` |

三个"看起来应该发生、实际没有"的点，全部能从这张表读出来：

- **第 6 步在 `-e` 下什么都不做**：`build_completion_hash` 的第一道门就是 `status.batch || quick || !current_db`（2846），所以 `-e` 不会为大库付出补全预取的代价。
- **第 13 步的统计行在 `-e` 下默认不打印**：`put_info` 在 batch 分支只在 `verbose > 1` 时输出 `INFO_RESULT`（5008-5009），`-e` 默认 `verbose=0`。这与交互模式的"每句都打 `N rows in set`"完全不同。
- **第 12 步的格式由 `opt_silent` 决定，而它取决于 stdin/stdout 是不是 tty**：`!isatty(0) || !isatty(1)` 时 1280 置 `opt_silent=1`，走 `print_tab_data`；`-e` 在终端里 `opt_silent` 仍是 0，所以照样输出表格。要强制制表符用 `-B`/`-s`，要强制表格用 `--table`（`output_tables` 为真时 3390 的分支被跳过）。

### 启动：main 的初始化顺序

`main` 里每一步都在为后文的"分支"准备全局状态，顺序不能换：`isatty` 判定必须先于 `get_options`（否则 `--batch` 与自动 batch 的合并顺序会反），`sql_connect` 必须先于信号注册（连接期 Ctrl-C 不由自定义 handler 处理）。

```cpp
int main(int argc, char *argv[]) {
  char buff[80];

  MY_INIT(argv[0]);
  DBUG_TRACE;
  DBUG_PROCESS(argv[0]);

  charset_index = get_command_index('C');   /* ★ 预计算 \C / \d 在命令表中的下标 */
  delimiter_index = get_command_index('d');
  delimiter_str = delimiter;
  default_prompt = my_strdup(
      PSI_NOT_INSTRUMENTED,
      getenv("MYSQL_PS1") ? getenv("MYSQL_PS1") : "mysql> ", MYF(MY_WME));
  current_prompt = my_strdup(PSI_NOT_INSTRUMENTED, default_prompt, MYF(MY_WME));
  prompt_counter = 0;

  outfile[0] = 0;              // no (default) outfile
  my_stpcpy(pager, "stdout");  // the default, if --pager wasn't given
  {
    char *tmp = getenv("PAGER");
    if (tmp && strlen(tmp)) {
      default_pager_set = true;
      my_stpcpy(default_pager, tmp);
    }
  }
  /* ★ batch 的第一处判定：stdin/stdout 任一不是 tty 就当批处理 */
  if (!isatty(0) || !isatty(1)) {
    status.batch = true;
    opt_silent = 1;
    ignore_errors = false;
  } else
    status.add_to_history = true;
  status.exit_status = 1;
  ...
  my_getopt_use_args_separator = true;
  if (load_defaults("my", load_default_groups, &argc, &argv, &argv_alloc)) {
    my_end(0);
    return EXIT_FAILURE;
  }
  my_getopt_use_args_separator = false;

  get_current_os_user();
  get_current_os_sudouser();
  if (get_options(argc, (char **)argv)) {   /* ★ 选项 → 全局 opt_*；batch 第二/三处判定在回调里 */
    my_end(0);
    return EXIT_FAILURE;
  }
  if (status.batch && !status.line_buff &&
      !(status.line_buff = batch_readline_init(MAX_BATCH_BUFFER_SIZE, stdin))) {
    put_info(
        "Can't initialize batch_readline - may be the input source is "
        "a directory or a block device.",
        INFO_ERROR, 0);
    my_end(0);
    return EXIT_FAILURE;
  }
  /* ★ 交互终端默认把二进制列显示成 0x..；显式给了 --binary-as-hex 就不覆盖 */
  if (!opt_binary_as_hex_set_explicitly && isatty(0) && isatty(1))
    opt_binhex = true;
  if (mysql_server_init(0, nullptr, nullptr)) {
    put_error(nullptr);
    my_end(0);
    return EXIT_FAILURE;
  }
  glob_buffer.mem_realloc((status.batch) ? batch_io_size : 512);
  completion_hash_init(&ht, 128);
  memset(&mysql, 0, sizeof(mysql));
  global_attrs = new client_query_attributes();
  if (sql_connect(current_host, current_db, current_user, opt_silent)) {
    quick = true;  // Avoid history
    status.exit_status = 1;
    mysql_end(-1);
  }
  if (!status.batch) ignore_errors = true;  // Don't abort monitor

#ifndef _WIN32
  /* ★ 信号注册放在建连之后：连接阶段的中断走默认行为 */
  signal(SIGINT, handle_ctrlc_signal);  // Catch SIGINT to clean up
  signal(SIGQUIT, mysql_end);           // Catch SIGQUIT to clean up
  signal(SIGHUP, handle_quit_signal);   // Catch SIGHUP to clean up
#else
  SetConsoleCtrlHandler((PHANDLER_ROUTINE)windows_ctrl_handler, true);
#endif
  ...
  status.exit_status = read_and_execute(!status.batch);
  if (opt_outfile) end_tee();
  mysql_end(0);
  return 0;  // Keep compiler happy
}
```

`status.batch` 有三个来源，必须一起看才完整：

| 来源 | 位置 | 效果 |
| --- | --- | --- |
| `!isatty(0) \|\| !isatty(1)` | 1278-1284 | `batch=true`、`silent=1`、`ignore_errors=false` |
| `-e/--execute` | `get_one_option` case `'e'`（2047-2055） | `batch=true`、`add_to_history=false`、首条 `-e` 时 `ignore_errors=false` |
| `-B/--batch` | case `'B'`（2087-2091） | `batch=true`、`add_to_history=false`、`silent=max(silent,1)` |

`batch` 一旦为真，`get_options` 末尾会做一次"二次修正"（2152-2163）：把 pager/tee 全关、`opt_reconnect=false`、`connect_flag=0`。也就是说**批量模式下 `--pager`/`--tee`/`--reconnect` 是被静默忽略的**，不是被拒绝。

### 选项表：三种绑定方式

`my_long_options[]`（1649-1974）是 `my_getopt` 框架的输入，每条记录可以按三种方式绑定到程序状态，选哪种取决于"有没有副作用"：

| 方式 | 表项写法 | 处理者 | 适用 | 例子 |
| --- | --- | --- | --- | --- |
| 变量直绑 | `&var`（`GET_BOOL`/`GET_UINT`/`GET_STR_ALLOC`） | `handle_options` 直接写内存 | 单个标量、无副作用 | `--quick` → `&quick`；`--vertical` → `&vertical`；`--host` → `&current_host` |
| 回调 | `nullptr` + `get_one_option` 里的 `case` | `get_one_option`（1987-2117） | 要改多个变量、要开文件、要校验 | `--batch` 同时改 `status.batch`/`add_to_history`/`opt_silent`；`--tee` 要 `init_tee` |
| 密码宏 | `PARSE_COMMAND_LINE_PASSWORD_OPTION` | `parse_command_line_password_option` | `--password`/`--password1/2/3` 共享 | 见建连小节 |

两种绑定的差别用一个例子就能看清：`--delimiter` 必须走回调，因为除了写 `delimiter[]` 还要更新 `delimiter_length`、`delimiter_str`，并且要拒绝含反斜杠的值（1994-2009）；而 `--quick` 只是置一个 bool，直绑即可。

`handle_options` 负责把命令行、`my.cnf`、环境变量三路来源合并，并在遇到 `disabled_my_option` 时把参数置成"关闭"语义：

```cpp
    case OPT_DELIMITER:
      if (argument == disabled_my_option) {
        my_stpcpy(delimiter, DEFAULT_DELIMITER);      /* --skip-delimiter 恢复 ';' */
      } else {
        if (!strstr(argument, "\\")) {
          strmake(delimiter, argument, sizeof(delimiter) - 1);
        } else {
          put_info("DELIMITER cannot contain a backslash character",
                   INFO_ERROR);
          return false;                               /* ★ 回调返回 true 表示失败 */
        }
      }
      delimiter_length = (uint)strlen(delimiter);
      delimiter_str = delimiter;
      break;
```

★ 返回值的语义是反的：`get_one_option` 返回 `false` 表示"继续"，返回 `true` 表示"选项处理失败"。`handle_options` 拿到非零会直接让 `get_options` 返回错误、`main` 退出。这也是 `--delimiter='\'` 会立刻报错退出的原因。

选项注册顺序还会影响"谁覆盖谁"：`load_defaults` 先把 `my.cnf` 的组展开到 `argv` 尾部（1313），再 `handle_options` 从左到右处理，因此**命令行覆盖配置文件**；而 `init_connection_options` 里两次 `MYSQL_INIT_COMMAND` 是程序内部顺序，`--safe-updates` 覆盖 `--init-command`。

### 建连：选项到 mysql_options 的一次性翻译

建连路径只有一个入口，初始连接与 `connect` 命令共用：

```
sql_connect(host, db, user, silent)         client/mysql.cc:4816
 └─ sql_real_connect(host, db, user, nullptr, wait_flag)   :4538
     ├─ if (connected) { connected=false; mysql_close(&mysql); }
     ├─ mysql_init(&mysql)
     ├─ init_connection_options(&mysql)     :4687
     │    ├─ mysql_options(MYSQL_INIT_COMMAND, ...)
     │    ├─ SSL_SET_OPTIONS(mysql)
     │    ├─ mysql_set_character_set(default_charset)
     │    ├─ 连接属性 program_name / os_user / os_sudouser
     │    └─ set_password_options(&mysql)
     │         └─ tty_password[i] ? get_tty_password() : 已存密码
     │         └─ mysql_options4(MYSQL_OPT_USER_PASSWORD, &factor, pwd)
     └─ mysql_real_connect(&mysql, host, user, nullptr, db, port, socket,
                           connect_flag | CLIENT_MULTI_STATEMENTS)
```

`init_connection_options` 是"CLI 选项 → 库选项"的唯一翻译层，全部是平铺的 `if (opt_x) mysql_options(...)`：

```cpp
static bool init_connection_options(MYSQL *mysql) {
  bool handle_expired = (opt_connect_expired_password || !status.batch);

  if (opt_init_command)
    mysql_options(mysql, MYSQL_INIT_COMMAND, opt_init_command);

  if (opt_connect_timeout) {
    uint timeout = opt_connect_timeout;
    mysql_options(mysql, MYSQL_OPT_CONNECT_TIMEOUT, (char *)&timeout);
  }

  if (opt_bind_addr) mysql_options(mysql, MYSQL_OPT_BIND, opt_bind_addr);

  if (opt_compress) mysql_options(mysql, MYSQL_OPT_COMPRESS, NullS);
  if (opt_compress_algorithm)
    mysql_options(mysql, MYSQL_OPT_COMPRESSION_ALGORITHMS,
                  opt_compress_algorithm);

  mysql_options(mysql, MYSQL_OPT_ZSTD_COMPRESSION_LEVEL,
                &opt_zstd_compress_level);

  if (using_opt_local_infile)
    mysql_options(mysql, MYSQL_OPT_LOCAL_INFILE, (char *)&opt_local_infile);

  if (SSL_SET_OPTIONS(mysql)) {
    tee_fprintf(stdout, "%s", SSL_SET_OPTIONS_ERROR);
    return true;
  }

  if (ssl_session_data)
    mysql_options(mysql, MYSQL_OPT_SSL_SESSION_DATA, ssl_session_data);

  if (opt_protocol)
    mysql_options(mysql, MYSQL_OPT_PROTOCOL, (char *)&opt_protocol);
  ...
  /* ★ 第二次写 INIT_COMMAND：safe-updates 会覆盖 --init-command */
  if (safe_updates) {
    char init_command[100];
    sprintf(init_command,
            "SET SQL_SAFE_UPDATES=1,SQL_SELECT_LIMIT=%lu,MAX_JOIN_SIZE=%lu",
            select_limit, max_join_size);
    mysql_options(mysql, MYSQL_INIT_COMMAND, init_command);
  }

  if (mysql_set_character_set(mysql, default_charset)) return true;
  ...
```

★ 两个 `MYSQL_INIT_COMMAND` 的写法是源码事实（4691 与 4733），顺序固定，后写覆盖前写：**同时给 `--init-command` 与 `--safe-updates` 时，前者不会生效**。

密码通道是本篇最值得单独记住的一处设计：

```cpp
void parse_command_line_password_option(const struct my_option *opt,
                                        char *argument) {
  if (argument == disabled_my_option) {          /* --skip-password */
    static char empty_password[] = {'\0'};
    argument = empty_password;
  }
  unsigned int factor = 0;
  if (strcmp(opt->name, "password"))
    factor = opt->name[strlen("password")] - '0' - 1;   /* password1/2/3 → 0/1/2 */
  if (argument) {
    char *start = argument;
    my_free(opt_password[factor]);
    opt_password[factor] =
        my_strdup(PSI_NOT_INSTRUMENTED, argument, MYF(MY_FAE));
    while (*argument) *argument++ = 'x';  /* ★ 就地覆盖 argv，防 ps 看到明文 */
    if (*start) start[1] = 0;
    tty_password[factor] = false;
  } else
    tty_password[factor] = true;          /* -p 无值：只置标志，不立刻读终端 */
}
```

```cpp
void set_password_options(MYSQL *mysql) {
  for (unsigned int factor = 1; factor <= MAX_AUTH_FACTORS; factor++) {
    if (tty_password[factor - 1]) {
      opt_password[factor - 1] = get_tty_password(NullS);   /* ★ 建连时刻才读 */
      tty_password[factor - 1] = false;
    }
    if (opt_password[factor - 1]) {
      mysql_options4(mysql, MYSQL_OPT_USER_PASSWORD, &factor,
                     opt_password[factor - 1]);
    }
  }
}
```

三处细节合起来解释了 `mysql -p` 的行为：① 解析选项时**只置 `tty_password`**，不阻塞；② 真正读终端发生在 `init_connection_options` 里，因此 `mysql -p -e "..."` 也会先问密码；③ 命令行里 `--password=xxx` 的原文被就地改成 `x`，`ps` 看不到，但 `argv` 之外的环境变量 `MYSQL_PWD` 走的是库侧回退（`sql-common/client.cc:6340-6346`）。

`sql_real_connect` 的失败分类决定了"重试还是退出"：

```cpp
  MYSQL *ret;
  if (dns_srv_name)
    ret = mysql_real_connect_dns_srv(&mysql, dns_srv_name, user, nullptr,
                                     database,
                                     connect_flag | CLIENT_MULTI_STATEMENTS);
  else
    ret = mysql_real_connect(&mysql, host, user, nullptr, database,   /* ★ passwd 恒 nullptr */
                             opt_mysql_port, opt_mysql_unix_port,
                             connect_flag | CLIENT_MULTI_STATEMENTS);
  if (!ret) {
    if (mysql_errno(&mysql) == ER_MUST_CHANGE_PASSWORD_LOGIN) {
      tee_fprintf(stdout,
                  "Please use --connect-expired-password option or "
                  "invoke mysql in interactive mode.\n");
      return ignore_errors ? -1 : 1;
    }
    if (!silent || (mysql_errno(&mysql) != CR_CONN_HOST_ERROR &&
                    mysql_errno(&mysql) != CR_CONNECTION_ERROR)) {
      (void)put_error(&mysql);
      (void)fflush(stdout);
      return ignore_errors ? -1 : 1;  // Abort
    }
    return -1;  // Retryable
  }
```

返回值的语义是 `0` 成功、`-1` 可重试（`sql_connect` 里 `sleep(wait_time)` 后重试）、`1` 致命。`sql_connect` 的 `wait_flag` 是 `static bool`，初值 `false`，全文件没有置真路径——`--wait` 的重试分支实际是死代码（`1278`、`1874`、`4821-4838` 可证）。

成功后的收尾只有四行，但决定了运行期的三个行为：

```cpp
  charset_info = mysql.charset;                          /* ★ 切分器用的字符集 */
  connected = true;
  mysql.reconnect = debug_info_flag;                     /* ★ 库内自动重连只在 debug 打开 */
#ifdef HAVE_READLINE
  build_completion_hash(opt_rehash, true);               /* ★ 连上就预取补全词表 */
#endif
  return 0;
```

`charset_info` 是全局的（`client/mysql.cc:233`），`add_line` 里的 `my_isspace`、`my_ismbchar`、`numcells` 全用它；`\C`/`--default-character-set` 会改它，所以**切分语义随字符集变化**。

### 双入口：read_and_execute

`read_and_execute` 是唯一的主循环，交互与批量的差异都收敛在"取一行"和"错误是否致命"上：

```cpp
static int read_and_execute(bool interactive) {
  ...
  char *line = nullptr;
  char in_string = 0;      /* ★ 跨行状态：当前引号 */
  ulong line_number = 0;
  bool ml_comment = false; /* ★ 跨行状态：是否在块注释内 */
  COMMANDS *com;
  size_t line_length = 0;
  status.exit_status = 1;

  real_binary_mode = !interactive && opt_binary_mode;
  for (;;) {
    /* Reset as SIGINT has already got handled. */
    sigint_received = false;

    if (!interactive) {
      line = batch_readline(status.line_buff, real_binary_mode);
      if (line) {
        line_length = status.line_buff->read_length;
        /* ★ 非 binary-mode 下出现 0x00 立即报错退出：batch_readline 用 strlen 判长度 */
        if (!real_binary_mode && strlen(line) != line_length) {
          ...
        }
        /* ★ 只在第一行裁掉 UTF-8 BOM */
        if (!line_number && (uchar)line[0] == 0xEF && (uchar)line[1] == 0xBB &&
            (uchar)line[2] == 0xBF) {
          line += 3;
          line_length -= 3;
        }
      }
      line_number++;
      if (!glob_buffer.length()) status.query_start_line = line_number;
    } else {
      /* ★ 提示符四态：块注释 > 新语句 > 续行 > 未闭合字符串 */
      const char *prompt =
          (ml_comment
               ? "   /*> "
               : glob_buffer.is_empty()
                     ? construct_prompt()
                     : !in_string
                           ? "    -> "
                           : in_string == '\''
                                 ? "    '> "
                                 : (in_string == '`' ? "    `> " : "    \"> "));
      if (opt_outfile && glob_buffer.is_empty()) fflush(OUTFILE);
      ...
      line = readline(prompt);

      if (sigint_received) {          /* ★ 空闲时 Ctrl-C：清行不杀查询 */
        sigint_received = false;
        tee_puts("^C", stdout);
        reset_prompt(&in_string, &ml_comment);
        continue;
      }
      ...
      line_length = line ? strlen(line) : 0;
    }
    // End of file or system error
    if (!line) {
      if (status.line_buff && status.line_buff->error)
        status.exit_status = 1;
      else
        status.exit_status = 0;
      break;
    }

    /* ★ 整行快速通道：--named-commands 或 buffer 为空、且不在字符串/注释里 */
    if ((named_cmds || glob_buffer.is_empty()) && !ml_comment && !in_string &&
        (com = find_command(line))) {
      if ((*com->func)(&glob_buffer, line) > 0) {
        if (interactive && status.add_to_history && com->cmd_char == 'q')
          add_filtered_history(line);
        break;                        /* ★ 返回值 >0 即退出程序 */
      }
      if (glob_buffer.is_empty())  // If buffer was emptied
        in_string = 0;
      if (interactive && status.add_to_history) add_filtered_history(line);
      continue;
    }
    if (add_line(glob_buffer, line, line_length, &in_string, &ml_comment,
                 status.line_buff ? status.line_buff->truncated : false))
      break;
  }
  /* if in batch mode, send last query even if it doesn't end with \g or go */
  if (!interactive && !status.exit_status) {
    remove_cntrl(&glob_buffer);
    if (!glob_buffer.is_empty()) {       /* ★ 文件末尾没分号也发出去 */
      status.exit_status = 1;
      if (com_go(&glob_buffer, line) <= 0) status.exit_status = 0;
    }
  }
  ...
  real_binary_mode = false;
  return status.exit_status;
}
```

四个关键点：

1. **`in_string` 与 `ml_comment` 定义在这里、按指针传进 `add_line`**（2325-2326）。这是跨行字符串与跨行块注释能续行的唯一原因；`reset_prompt` 负责在 Ctrl-C 后把它们清零。
2. **整行命令快速通道**（2312）只对"整行就是一个命令名（可带参数）"生效，典型是 `source /tmp/a.sql`、`status`、`\s` 之外的长命令。门控 `named_cmds || glob_buffer.is_empty()` 意味着默认配置下只有"当前没有待发语句"时才让整行命令插队；`--named-commands` 打开后任意行首都能命中。
3. **返回值契约**：`com_*` 返回 `>0` 是"终止程序"，`-1` 是"错误但继续"。`com_quit` 返回 1，`com_shell` 失败返回 -1，所以 `quit` 会退出、`\! false` 不会。
4. **批量的"末尾补发"**（2331-2337）：脚本最后一行的语句即使没有 `;` 也会被 `com_go` 发出；这也是 `mysql < file` 与 `mysql -e "..."` 行为一致的保证。

### 三种输入源：管道、`-e`、`source`

三者都归约到 `read_and_execute(false)`，但进入方式与 `status` 字段不同，行为差异也由此产生：

| 输入源 | 进入方式 | `line_buff` 来源 | `status.batch` | 行号报错 | `--binary-mode` |
| --- | --- | --- | --- | --- | --- |
| `mysql < file` / 管道 | `main` 1325-1326 初始化 | `batch_readline_init(1GB, stdin)` | 真（`isatty` 或 `-B`） | 有（`query_start_line` 从 1 起） | 生效 |
| `-e "sql"` | `get_one_option` case `'e'`（2047-2055） | `batch_readline_command(status.line_buff, argument)` | 真 | 整段按第 1 行 | 生效 |
| `source file` | `com_source` 4233-4240 | `batch_readline_init(1GB, sql_file)` | **继承** `old_status.batch` | 有，且带 `file_name` | 生效 |

三处细节：

- `-e` 复用 `status.line_buff`：第一次 `-e` 建缓冲，后续 `-e` 把新串**追加**到同一缓冲，并把旧内容末尾的 `\n` 改成一个空格（`init_line_buffer_from_string`，`client/readline.cc:110-130`）。所以 `mysql -e "a" -e "b"` 实际拼成 `a b` 一条文本流，必须靠分号各自成句（`-e "a;" -e "b"`）；行号也因此退化成"整段算第 1 行"。
- `com_source` 把 `status` 整体清零后只恢复 `batch`（4236），于是 `file_name` 被设为脚本名、`query_start_line` 从 1 重新计数；退出时 `status = old_status` 整体还原，主输入的计数不受污染。
- `com_source` 递归的是 `read_and_execute(false)` 而不是 `com_go`：这样脚本内的 `;`、`DELIMITER`、注释、`--binary-mode` 全部按批处理语义处理，且脚本里还能再写 `source`。

`-e` 与管道还有一个共同点：都置 `ignore_errors=false`（1281、2051），所以**默认遇错即停**。这也是 `mysql -e "stmt1; stmt2"` 中 `stmt1` 失败后 `stmt2` 不执行的原因——`CLIENT_MULTI_STATEMENTS` 虽然被置位（4593），但 CLI 把每条语句单独发，根本没用多语句协议。

### 程序状态：谁持有跨行状态

CLI 的状态分四层，生命周期各不相同。把它们混在一起是读这个文件最容易犯的错——同一个 `in_string` 在 `read_and_execute` 是跨行状态，`need_space` 却只活在一次 `add_line` 调用里：

| 层 | 状态 | 持有者 | 生命周期 | 复位点 |
| --- | --- | --- | --- | --- |
| 进程级单例 | `mysql`、`glob_buffer`、`charset_info`、`delimiter`/`delimiter_length`、`status`、`PAGER`/`OUTFILE`、`ht` | 文件作用域 | 整个进程 | `mysql_end` |
| 主循环级 | `in_string`、`ml_comment`、`line_number`、`real_binary_mode`、`status.exit_status` | `read_and_execute` 的栈 | 一次 `read_and_execute` 调用 | `reset_prompt`（2359）、函数出口 2355 |
| 行内 | `ss_comment`、`need_space`、`pos`/`out` | `add_line` 的栈 | 一行 | 每次调用重新初始化（2463-2464） |
| 语句级 | `executing_query`、`interrupted_query`、`old_buffer`、`timer` | `com_go` 的栈 / 全局标志 | 一条语句 | `com_go` 入口 3306/3335、出口 3436 |

四条可以从源码直接验证的结论：

**① `in_string`/`ml_comment` 必须外置。** 它们描述的是"整个 SQL 文本"的状态，而 `add_line` 每次只看到一行；如果把状态放进 `add_line`，`select 'a` 换行 `b';` 就会被当成两条语句。所以签名里是 `char *in_string, bool *ml_comment`（2458-2459），由 2193/2195 定义、2325 传址。

**② `ss_comment` 是行内状态，跨行 `/*!` 会丢语义。** `/*!` 与 `/*+` 不置 `ml_comment`（2610 显式排除 `pos[2] != '!'`），只把 `ss_comment` 置成 `SSC_CONDITIONAL`/`SSC_HINT`。`ss_comment` 是 `add_line` 的局部变量，因此第二行开始：`/*+ ... */` 的"分号不切分"保护消失，`/*! ... */` 的引号状态也按普通 SQL 处理。这是"条件注释按服务端 SQL 语义执行"的代价，属于行为差异而非崩溃（可由 2464、2610、2648 推导，未做二进制实测）。

**③ `source` 只在 `glob_buffer` 为空时被识别。** 整行快速通道的门控是 `(named_cmds || glob_buffer.is_empty()) && !ml_comment && !in_string`（2312）。因此：

```
mysql> select 1        ← glob_buffer = "select 1"
mysql> source a.sql    ← 门控失败，这行被 add_line 当作 SQL 拼接，命令不生效
```

要让 `source` 生效，要么先把当前语句发出去，要么开 `--named-commands`。`com_source` 内部仍在递归前 `glob_buffer.length(0)`（4239），但正常路径进入时 buffer 已经为空，这一行属于防御性清空；真正有意义的是它把 `status` 的 `line_buff`/`file_name` 换掉，从而让递归层复用批处理语义。

**④ `real_binary_mode` 是"只对当前递归层有效"的开关。** 入口处 `!interactive && opt_binary_mode`（2200），出口无条件置假（2355），注释明确写了原因：`source` 返回后要回到交互模式，不能把二进制模式泄漏给下一条手工输入。

### 语句切分：add_line 状态机

这是全篇最核心的 224 行。它同时承担四件事：去注释、识别 `\x` 短命令、切分语句、把"内置命令 vs SQL"分流。

```cpp
static bool add_line(String &buffer, char *line, size_t line_length,
                     char *in_string, bool *ml_comment, bool truncated) {
  uchar inchar;
  char buff[80], *pos, *out;
  COMMANDS *com;
  bool need_space = false;
  enum { SSC_NONE = 0, SSC_CONDITIONAL, SSC_HINT } ss_comment = SSC_NONE;
  DBUG_TRACE;

  if (!line[0] && buffer.is_empty()) return false;

  if (status.add_to_history && line[0]) add_filtered_history(line);

  char *end_of_line = line + line_length;

  /* ★ pos 读、out 写，同一块缓冲原地压缩 */
  for (pos = out = line; pos < end_of_line; pos++) {
    inchar = (uchar)*pos;
    if (!preserve_comments) {
      /* 语句开头的空白在 --skip-comments 下直接丢掉 */
      if (my_isspace(charset_info, inchar) && (out == line) &&
          buffer.is_empty())
        continue;
    }
    /* ★ 多字节字符整体搬运，否则 0x81 之类会被误判成标点 */
    int length;
    if (use_mb(charset_info) &&
        (length = my_ismbchar(charset_info, pos, end_of_line))) {
      if (!*ml_comment || preserve_comments) {
        while (length--) *out++ = *pos++;
        pos--;
      } else
        pos += length - 1;
      continue;
    }
    /* ---------- 分支 1：反斜杠短命令（\g \G \c \C \u \. \! \T \P \R \d …） ---------- */
    if (!*ml_comment && inchar == '\\' &&
        !(*in_string &&
          (mysql.server_status & SERVER_STATUS_NO_BACKSLASH_ESCAPES))) {
      if (!(inchar = (uchar) * ++pos)) break;  // readline adds one '\'
      if (*in_string || inchar == 'N')         /* ★ 字符串内不算命令；\N 永远是 NULL */
      {
        *out++ = '\\';
        if ((inchar == '`') && (*in_string == inchar))
          pos--;
        else
          *out++ = (char)inchar;
        continue;
      }
      if ((com = find_command((char)inchar))) {
        /* ★ 先把已收下的字符冲进 glob_buffer，再执行命令 */
        if (out != line) {
          buffer.append(line, (uint)(out - line));
          out = line;
        }
        /* ★ line 参数从反斜杠开始，所以 com_* 里 get_arg 会先跳 2 字节 */
        if ((*com->func)(&buffer, pos - 1) > 0) return true;  // Quit
        if (com->takes_params) {
          if (ss_comment) {
            /* 客户端命令出现在条件注释里：吞到注释结束，而不是吞到 delimiter */
            for (pos++; *pos && (*pos != '*' || *(pos + 1) != '/'); pos++)
              ;
            pos--;
          } else {
            /* ★ 带参命令把本行剩余参数一直吞到 delimiter（含分隔符本身） */
            for (pos++; *pos && (*pos != *delimiter ||
                                 !is_prefix(pos + 1, delimiter + 1));
                 pos++)
              ;  // Remove parameters
            if (!*pos)
              pos--;
            else
              pos += delimiter_length - 1;  // Point at last delim char
          }
        }
      } else {
        sprintf(buff, "Unknown command '\\%c'.", inchar);
        if (put_info(buff, INFO_ERROR) > 0) return true;
        *out++ = '\\';        /* ★ 未知命令两字符原样放回，交给服务端判语法 */
        *out++ = (char)inchar;
        continue;
      }
    /* ---------- 分支 2：命中 delimiter，一条语句结束 ---------- */
    } else if (!*ml_comment && !*in_string && ss_comment != SSC_HINT &&
               is_prefix(pos, delimiter)) {
      pos += delimiter_length;

      if (preserve_comments) {
        while (my_isspace(charset_info, *pos)) *out++ = *pos++;
      }
      /* 冲掉剩余字符 */
      if (out != line) {
        buffer.append(line, (uint32)(out - line));
        out = line;
      }
      if (preserve_comments &&
          ((*pos == '#') || ((*pos == '-') && (pos[1] == '-') &&
                             my_isspace(charset_info, pos[2])))) {
        buffer.append(pos);       /* --comments 时把行尾注释一并发出 */
        pos += strlen(pos);
      }
      pos--;

      /* ★★ 分流点：先问"这是不是客户端命令"，否则才发给服务端 */
      if ((com = find_command(buffer.c_ptr()))) {
        if ((*com->func)(&buffer, buffer.c_ptr()) > 0) return true;  // Quit
      } else {
        if (com_go(&buffer, nullptr) > 0)  // < 0 is not fatal
          return true;
      }
      buffer.length(0);
    /* ---------- 分支 3：单行注释 # 或 "-- " ---------- */
    } else if (!*ml_comment &&
               (!*in_string &&
                (inchar == '#' ||
                 (inchar == '-' && pos[1] == '-' &&
                  (my_isspace(charset_info, pos[2]) || !pos[2]))))) {
      if (out != line) {
        buffer.append(line, (uint32)(out - line));
        out = line;
      }
      if (preserve_comments) {
        bool started_with_nothing = !buffer.length();
        buffer.append(pos);
        /* 纯注释行立即发送，这样紧随其后的客户端命令能在下一行被识别 */
        if (started_with_nothing) {
          if (com_go(&buffer, nullptr) > 0)  // < 0 is not fatal
            return true;
          buffer.length(0);
        }
      }
      break;                        /* 单行注释到此为止 */
    /* ---------- 分支 4：进入块注释 ---------- */
    } else if (!*in_string && inchar == '/' && pos[1] == '*' && pos[2] != '!' &&
               pos[2] != '+' && ss_comment != SSC_HINT) {
      if (preserve_comments) {
        *out++ = *pos++;  // copy '/'
        *out++ = *pos;    // copy '*'
      } else
        pos++;
      *ml_comment = true;
      if (out != line) {
        buffer.append(line, (uint)(out - line));
        out = line;
      }
    /* ---------- 分支 5：退出块注释 ---------- */
    } else if (*ml_comment && !ss_comment && inchar == '*' &&
               *(pos + 1) == '/') {
      if (preserve_comments) {
        *out++ = *pos++;  // copy '*'
        *out++ = *pos;    // copy '/'
      } else
        pos++;
      *ml_comment = false;
      if (out != line) {
        buffer.append(line, (uint32)(out - line));
        out = line;
      }
      /* ★ 删掉 2 个字符最多补 1 个，所以在 line 上原地补空格是安全的 */
      need_space = true;
    /* ---------- 分支 6：普通字符 + 引号/条件注释状态迁移 ---------- */
    } else {
      if (!*in_string && inchar == '/' && pos[1] == '*') {
        if (pos[2] == '!')
          ss_comment = SSC_CONDITIONAL;
        else if (pos[2] == '+')
          ss_comment = SSC_HINT;
      } else if (!*in_string && ss_comment && inchar == '*' &&
                 *(pos + 1) == '/')
        ss_comment = SSC_NONE;
      if (inchar == *in_string)
        *in_string = 0;                   /* 收引号 */
      else if (!*ml_comment && !*in_string && ss_comment != SSC_HINT &&
               (inchar == '\'' || inchar == '"' || inchar == '`'))
        *in_string = (char)inchar;        /* ★ 反引号也当"字符串"，`a;b` 不切分 */
      if (!*ml_comment || preserve_comments) {
        if (need_space && !my_isspace(charset_info, (char)inchar)) *out++ = ' ';
        need_space = false;
        *out++ = (char)inchar;
      }
    }
  }
  if (out != line || !buffer.is_empty()) {
    uint length = (uint)(out - line);

    /* ★ 行被 1GB 上限截断时不补换行，避免把一条语句拆成两条 */
    if (!truncated &&
        (!is_delimiter_command(line, length) || (*in_string || *ml_comment))) {
      *out++ = '\n';
      length++;
    }
    if (buffer.length() + length >= buffer.alloced_length())
      buffer.mem_realloc(buffer.length() + length + batch_io_size);
    if ((!*ml_comment || preserve_comments) && buffer.append(line, length))
      return true;
  }
  return false;
}
```

状态机可以压成一张转移表：

| 当前状态 | 输入 | 动作 | 行号 |
| --- | --- | --- | --- |
| 任意 | 多字节字符 | 整体搬运，不参与标点判定 | 2483-2491 |
| 非块注释，非字符串 | `\` + 已知命令字符 | flush → `func(buffer, pos-1)`；`takes_params` 时吞到 delimiter | 2492-2535 |
| 非块注释，非字符串 | `\` + 未知字符 | 报 `Unknown command`，两字符留在 buffer | 2536-2541 |
| 字符串内 | `\` | 原样保留（`` \` `` 特判） | 2498-2506 |
| 非块注释，非字符串，非 hint | 当前 delimiter | flush → `find_command(buffer)` ? `func` : `com_go` → 清空 buffer | 2543-2573 |
| 非块注释，非字符串 | `#` / `-- ` + 空白 | 丢到行尾；`--comments` 保留；纯注释行立即 `com_go` | 2574-2609 |
| 非字符串 | `/*`（非 `/*!`、`/*+`） | 进入 `ml_comment` | 2610-2621 |
| 块注释内 | `*/` | 退出 `ml_comment`，置 `need_space` | 2622-2636 |
| 普通 | `/*!` / `/*+` | 置 `ss_comment`（**行内局部**） | 2638-2645 |
| 普通 | `'` / `"` / `` ` `` | 开/关 `in_string`；`SSC_HINT` 内不生效 | 2646-2650 |
| 行尾 | — | 补 `\n`（截断行与 `DELIMITER` 行除外）后 append | 2658-2679 |

几个只有读源码才能确认的细节：

- **`takes_params` 的"吞参数"有边界坑**：`for (pos++; *pos && (*pos != *delimiter || !is_prefix(pos+1, delimiter+1)); pos++)` 里比较的是 `*delimiter`（首字符）而不是整个 delimiter。当 delimiter 是 `$$` 时，`$` 后必须再跟 `$` 才算命中；只有一个 `$` 会被当成参数继续吞。这是多字符 delimiter 下 `\u db$$` 能正常工作的原因，也是它只对"首字符唯一"的组合安全的原因。
- **`ss_comment` 是 `add_line` 的局部变量**（2464），不跨行。因此 `/*!` 跨行书写时，第二行会丢失 `SSC_CONDITIONAL` 状态，行内的 `'` 与 `;` 按普通 SQL 处理；`ml_comment` 对 `/*!` 不置位（2610 明确排除 `pos[2] != '!'`）。这是"条件注释按服务端 SQL 语义执行、不按注释处理"的直接后果，代价是跨行条件注释的切分语义会漂移（代码推导，未实测）。
- **反斜杠分支没有 `real_binary_mode` 检查**（2492）。binary-mode 下靠 `find_command(char)` 只放行 `\C`（2385-2388）来间接限制；遇到 `\g` 会打印 `Unknown command` 噪声但字节保留。
- **`need_space` 的作用**：删掉 `*/` 后，若下一个字符不是空白，会补一个空格，避免 `a*/b` 变成 `ab`（2652）。这是原地压缩唯一需要"补齐"的地方。

#### 三条输入的逐字符轨迹

状态机的规则只有写成"某个具体输入怎么走"才好验证。下面三条覆盖了最常见的三类坑：

**① `select ';' ;`** —— 引号内的分号不切分。

```
s e l e c t   空格   '        ;        '      空格   ;
└─普通字符累积─┘   └in_string='┘  └字符串内，普通┘ └收引号┘   └delimiter 分支→com_go
```

关键在 2646-2650：`inchar == *in_string` 时关闭字符串状态；`;` 落在字符串内时走的是分支 6（普通字符），根本不进分支 2 的 delimiter 判定（2543 有 `!*in_string` 前提）。

**② `delimiter $$` 与 `delimiter $$;` 不是一回事。**

`delimiter` 有两条到达路径：

- `glob_buffer` 为空时，`read_and_execute` 的整行快速通道（2312）先命中。`find_command("delimiter $$")` 在 2421 检查 `strstr(name, ";")`，结果为空，不让路；2425 取 `len=9`、参数 `$$`，`takes_params` 为真 → 直接调 `com_delimiter`，不进状态机。
- `glob_buffer` 非空（前面有未结束的语句）时，快速通道被门控挡住，整行进 `add_line`。行内没有当前 delimiter，这行只会被累积进 buffer；`find_command(buffer)` 看到的是 `select 1\ndelimiter $$`，首词不是命令 → 整段发给服务端报语法错。

而 `delimiter $$;` **既不让路也不切分**：2421-2422 的让路条件是 `strstr(name, delimiter) && !is_delimiter_command(...)`，`is_delimiter_command` 只比前 9 字节 `delimiter` 并返回真，于是 `!真` 为假，条件不成立；整行仍命中 `com_delimiter`，而 `get_arg`（4482-4521）只按空白切参数，取到的是 `$$;` —— delimiter 被设成 4 字节的 `$$;`，后续语句得用 `$$;` 结束。

这就是"`delimiter` 要单独一行、且不要带分号"的源码依据：带分号时命令照样执行，但参数把分号一起吞了。

**③ `/*!40101 SET @a=1 */;`** —— 条件注释按 SQL 处理，不按注释丢弃。

```
/ * !  →  2638-2642：ss_comment = SSC_CONDITIONAL（不进块注释，2610 排除 '!'）
40101 SET @a=1  →  普通字符累积
* /  →  2643-2645：ss_comment = SSC_NONE
;  →  2543：ss_comment 非 HINT，正常切分 → com_go 把原文发给服务端
```

三处协同：2610 的 `pos[2] != '!'` 让 `/*!` 不置 `ml_comment`；2638-2642 用行内 `ss_comment` 标记它；2543 的 `ss_comment != SSC_HINT` 只对 hint 生效，所以 `/*! ... */` 里的分号**仍然切分**（服务端把 `/*!` 当可执行 SQL，切分语义必须一致）。反之 `/*+ ... ; ... */` 里的分号不切，因为 hint 是给优化器的注释。

#### 为什么客户端不做 SQL 解析器

它只需要回答三个问题：这一字节在不在字符串里、在不在注释里、是不是分隔符。这三件事用三个状态变量就能判定，不需要词法/语法树。SQL 语法由服务端负责，客户端多看一层只会增加"两边语法漂移"的风险。

代价是客户端必须**复刻一部分服务端的词法规则**，而这些规则会漂移：`--` 之后必须跟空白才算注释（2577-2584，这是 MySQL 特有规则）、`/*!` 是条件执行而 `/*+` 是 hint、反引号是标识符引号且其 `\`` 走 2501-2502 的特判（与普通字符串的 `\'`/`\"` 不同）。每一条都在 `add_line` 里以 if 的形式存在，历史上这类边界就是客户端切分 bug 的高发区。

### 错误与返回值的三级契约

CLI 的控制流全靠三个整数串起来，读不懂它们就读不懂"为什么批量脚本遇错就停、交互却继续"。链条只有三级：

```
put_info(INFO_ERROR, ...)  ─┬─ 批量且 !ignore_errors → 1  ──┐
                            └─ 其余错误             → -1  │
com_xxx(...) 返回  ──────────── 直接透传或改成 >0 / <0     │
add_line / read_and_execute ── >0 即 return true ─────────┘→ break → status.exit_status
```

`put_info` 在两种模式下的返回值完全不同（4989-5011）：

```cpp
static int put_info(const char *str, INFO_TYPE info_type, uint error,
                    const char *sqlstate) {
  FILE *file = (info_type == INFO_ERROR ? stderr : stdout);
  static int inited = 0;

  if (status.batch) {
    if (info_type == INFO_ERROR) {
      (void)fflush(stdout);  // flush stdout before stderr
      (void)fflush(file);
      fprintf(file, "ERROR");
      ...
      if (status.query_start_line && line_numbers) {
        (void)fprintf(file, " at line %lu", status.query_start_line);
        if (status.file_name)
          (void)fprintf(file, " in file: '%s'", status.file_name);
      }
      (void)fprintf(file, ": %s\n", str);
      (void)fflush(file);
      if (!ignore_errors) return 1;      /* ★ 批量下"错误即终止"的唯一开关 */
    } else if (info_type == INFO_RESULT && verbose > 1)
      tee_puts(str, file);
    if (unbuffered) fflush(file);
    return info_type == INFO_ERROR ? -1 : 0;
  }
  ...
  return info_type == INFO_ERROR ? -1 : 0;   /* ★ 交互下错误一律不致命 */
}
```

由此得到一张行为矩阵，它解释了绝大多数"同一份 SQL 在交互和管道里表现不同"的现象：

| 场景 | `ignore_errors` | 遇错的返回值 | 结果 |
| --- | --- | --- | --- |
| 交互（tty） | `main` 置真（1350） | `-1` | 打印错误，继续等下一条 |
| 批量（管道/`<`） | 由 `isatty` 置假（1281） | `1` | 停止后续语句，退出码 1 |
| 批量 + `--force` | 真 | `-1` | 跳过出错语句继续执行 |
| 批量 + `-e` 首条 | 由 case `'e'` 置假（2051-2052） | `1` | 与管道一致 |
| 任意 + `quit` | — | `1` | 终止程序（正常退出，退出码由 `status.exit_status` 决定） |

`com_go` 的返回是"`error` 透传"，所以 `put_info` 的 `-1` 会让 `add_line` 里的 `com_go(...) > 0` 判定为假——那句 `< 0 is not fatal`（2570）就是这个契约的注释。反过来，`mysql_real_query_for_lazy` 在返回前已经把错误打印过（3096），所以上层不能再打印一遍，否则交互下每条错误会出现两次。

`mysql_store_result_for_lazy` 是这条契约里唯一的例外：`mysql_store_result` 失败但 `mysql_error()` 为空时它返回 0（3111-3112）。这是为了兼容"语句本来就没有结果集"（`INSERT`、`SET`），此时 `mysql_field_count()==0`，库按设计返回空结果而不是错误。

### 内置命令：commands 表与两个 find_command

```cpp
typedef struct {
  const char *name;                 /* User printable name of the function. */
  char cmd_char;                    /* mysql command character. NULL if none */
  int (*func)(String *str, char *); /* Function to call to do the job. */
  bool takes_params;                /* Max parameters for command */
  const char *doc;                  /* Documentation for this function.  */
} COMMANDS;

static COMMANDS commands[] = {
    {"?", '?', com_help, true, "Synonym for `help'."},
    {"clear", 'c', com_clear, false, "Clear the current input statement."},
    {"connect", 'r', com_connect, true,
     "Reconnect to the server. Optional arguments are db and host."},
    {"delimiter", 'd', com_delimiter, true, "Set statement delimiter."},
    {"edit", 'e', com_edit, false, "Edit command with $EDITOR."},
    {"ego", 'G', com_ego, false,
     "Send command to mysql server, display result vertically."},
    {"exit", 'q', com_quit, false, "Exit mysql. Same as quit."},
    {"go", 'g', com_go, false, "Send command to mysql server."},
    {"help", 'h', com_help, true, "Display this help."},
    {"nopager", 'n', com_nopager, false, "Disable pager, print to stdout."},
    {"notee", 't', com_notee, false, "Don't write into outfile."},
    {"pager", 'P', com_pager, true,
     "Set PAGER [to_pager]. Print the query results via PAGER."},
    {"print", 'p', com_print, false, "Print current command."},
    {"prompt", 'R', com_prompt, true, "Change your mysql prompt."},
    {"quit", 'q', com_quit, false, "Quit mysql."},
    {"rehash", '#', com_rehash, false, "Rebuild completion hash."},
    {"source", '.', com_source, true,
     "Execute an SQL script file. Takes a file name as an argument."},
    {"status", 's', com_status, false,
     "Get status information from the server."},
    {"system", '!', com_shell, true, "Execute a system shell command."},
    {"tee", 'T', com_tee, true,
     "Set outfile [to_outfile]. Append everything into given outfile."},
    {"use", 'u', com_use, true,
     "Use another database. Takes database name as argument."},
    {"charset", 'C', com_charset, true,
     "Switch to another charset. Might be needed for processing binlog with "
     "multi-byte charsets."},
    {"warnings", 'W', com_warnings, false,
     "Show warnings after every statement."},
    {"nowarning", 'w', com_nowarnings, false,
     "Don't show warnings after every statement."},
    {"resetconnection", 'x', com_resetconnection, false,
     "Clean session context."},
    {"query_attributes", 0, com_query_attributes, true,
     "Sets string parameters (name1 value1 name2 value2 ...) for the next "
     "query to pick up."},
    {"ssl_session_data_print", 0, com_ssl_session_data_print, true,
     "Serializes the current SSL session data to stdout or file"},
    /* Get bash-like expansion for some commands */
    {"create table", 0, nullptr, false, ""},
    {"create database", 0, nullptr, false, ""},
    {"show databases", 0, nullptr, false, ""},
    ...
    {"YEARWEEK", 0, nullptr, false, ""},
    /* end sentinel */
    {(char *)nullptr, 0, nullptr, false, ""}};
```

命令表共 754 个元素（`373-1151`，含末尾哨兵），其中 **27 条带 `func`**（374-421，`edit`/`nopager`/`pager` 三条受 `#ifdef USE_POPEN` 控制），**726 条是纯关键字**（422-1150）。分区判据是 `func != nullptr`：`get_command_index`（1221-1229）与 `find_command(char*)`（2440）都用它做循环终止条件。两个推论：

1. **可执行命令必须永远排在关键字区之前**，否则那条命令再也找不到；
2. 27 条**不按字典序**（`charset` 在 `use` 之后），所以只能线性扫描，不能二分。

两个 `find_command` 的分工是"短命令按字符、长命令按名字"：

```cpp
static COMMANDS *find_command(char cmd_char) {
  ...
  int index = -1;
  /*
    In binary-mode, we disallow all mysql commands except '\C'
    and DELIMITER.
  */
  if (real_binary_mode) {
    if (cmd_char == 'C') index = charset_index;
  } else
    index = get_command_index(cmd_char);
  ...
}
```

```cpp
static COMMANDS *find_command(char *name) {
  uint len;
  char *end;
  ...
  while (my_isspace(charset_info, *name)) name++;
  /* ★★ 让路规则：行内出现 \g，或出现 delimiter 且本行不是 DELIMITER 命令，
     就放弃整行分派，交给 add_line 逐字符处理 */
  if ((!real_binary_mode && strstr(name, "\\g")) ||
      (strstr(name, delimiter) &&
       !is_delimiter_command(name, DELIMITER_NAME_LEN)))
    return (COMMANDS *)nullptr;

  if ((end = strcont(name, " \t"))) {
    len = (uint)(end - name);
    while (my_isspace(charset_info, *end)) end++;
    if (!*end) end = nullptr;  // no arguments to function
  } else
    len = (uint)strlen(name);

  int index = -1;
  if (real_binary_mode) {
    if (is_delimiter_command(name, len)) index = delimiter_index;
  } else {
    for (uint i = 0; commands[i].func; i++) {
      if (!my_strnncoll(&my_charset_latin1, (uchar *)name, len,
                        pointer_cast<const uchar *>(commands[i].name), len) &&
          (commands[i].name[len] == '\0') &&      /* ★ 全名匹配，不是前缀匹配 */
          (!end || commands[i].takes_params)) {   /* ★ 无参命令后面不能跟参数 */
        index = i;
        break;
      }
    }
  }
  ...
}
```

★ 2420-2423 的三行是整个"命令分派 vs SQL 发送"的仲裁点。没有它，`select 1\g` 会先被当成以 `select` 开头的长命令（匹配失败，因为 `select` 在关键字区 `func==nullptr`），然后整行进 buffer——但 `use db;` 就会绕开 `com_use` 直接发给服务端。加上它，凡是含 `\g` 或含 delimiter 的行都强制走 `add_line`，由 `add_line` 在切分点用 `find_command(buffer.c_ptr())` 再判一次。

`find_command` 还有一个容易忽略的组合约束：`(!end || commands[i].takes_params)`。`takes_params=false` 的命令（如 `quit`）只要后面跟任何参数就匹配失败，于是 `quit now` 会被当成 SQL 发给服务端报语法错，而不是静默退出。

### 执行：com_go 的 store/use 分叉

`com_go` 是所有 SQL 的唯一出口，它把"发语句 → 取结果 → 渲染 → 打统计行"串成一个可重入的循环（`mysql_next_result` 支持存储过程多结果集）：

```cpp
static int com_go(String *buffer, char *line [[maybe_unused]]) {
  char buff[200];             /* about 110 chars used so far */
  char time_buff[52 + 3 + 1]; /* time max + space&parens + NUL */
  MYSQL_RES *result;
  ulong timer, warnings = 0;
  uint error = 0;
  int err = 0;

  interrupted_query = false;
  if (!status.batch) {
    old_buffer = *buffer;  // Save for edit command
    old_buffer.copy();
  }

  /* Remove garbage for nicer messages */
  buff[0] = 0;
  remove_cntrl(buffer);

  if (buffer->is_empty()) {
    if (status.batch)  // Ignore empty quries
      return 0;
    return put_info("No query specified\n", INFO_ERROR);
  }
  if (!connected && reconnect()) {
    buffer->length(0);              // Remove query on error
    return opt_reconnect ? -1 : 1;  // Fatal error
  }
  if (verbose) (void)com_print(buffer, nullptr);

  /* --one-database：除 SET 之外的语句全丢 */
  if (skip_updates && (buffer->length() < 4 ||
                       my_strnncoll(charset_info, (const uchar *)buffer->ptr(),
                                    4, (const uchar *)"SET ", 4))) {
    (void)put_info("Ignoring query to other database", INFO_INFO);
    return 0;
  }

  /* ★ 计时起点在发包之前；executing_query 是 Ctrl-C 是否要杀的依据 */
  timer = start_timer();
  executing_query = true;
  error = mysql_real_query_for_lazy(buffer->ptr(), buffer->length(), true);

  if (status.add_to_history) {
    buffer->append(vertical ? "\\G" : delimiter);   /* 补回终止符再入历史 */
    /* Append final command onto history and syslog. */
    fix_line(buffer);                               /* 多行压成一行 */
  }
  buffer->length(0);

  if (error) goto end;

  do {
    char *pos;
    bool batchmode = (status.batch && verbose <= 1);
    buff[0] = 0;

    /* ★★ 唯一的结果集领取决策：--quick 走流式，否则全量缓存 */
    if (quick) {
      if (!(result = mysql_use_result(&mysql)) && mysql_field_count(&mysql)) {
        error = put_error(&mysql);
        goto end;
      }
    } else {
      error = mysql_store_result_for_lazy(&result);
      if (error) goto end;
    }

    /* ★ 计时终点在结果集取回后、打印前：不含渲染时间 */
    if (verbose >= 3 || !opt_silent)
      mysql_end_timer(timer, time_buff);
    else
      time_buff[0] = '\0';

    /* Every branch must truncate  buff . */
    if (result) {
      /* ★ "Empty set" 只在 store + 非 quick 时成立：quick 下还不知道行数 */
      if (!mysql_num_rows(result) && !quick && !column_types_flag) {
        my_stpcpy(buff, "Empty set");
        if (opt_xml) {
          /* 空结果也要输出良构 XML（Bug#27608） */
          init_pager();
          print_table_data_xml(result);
          end_pager();
        }
      } else {
        init_pager();
        /* ★ 格式选择的完整优先级：html > xml > 纵向 > 制表符 > 表格 */
        if (opt_html)
          print_table_data_html(result);
        else if (opt_xml)
          print_table_data_xml(result);
        else if (vertical || (auto_vertical_output &&
                              (terminal_width < get_result_width(result))))
          print_table_data_vertically(result);
        else if (opt_silent && verbose <= 2 && !output_tables)
          print_tab_data(result);
        else
          print_table_data(result);
        if (!batchmode)
          sprintf(buff, "%" PRId64 " %s in set", mysql_num_rows(result),
                  mysql_num_rows(result) == 1LL ? "row" : "rows");
        end_pager();
        if (mysql_errno(&mysql)) error = put_error(&mysql);
      }
    } else if (mysql_affected_rows(&mysql) == ~(ulonglong)0)
      my_stpcpy(buff, "Query OK");
    else if (!batchmode)
      sprintf(buff, "Query OK, %" PRId64 " %s affected",
              mysql_affected_rows(&mysql),
              mysql_affected_rows(&mysql) == 1LL ? "row" : "rows");

    /* 统计行：<rows in set|Query OK...>[, N warnings][ (x.xx sec)] */
    pos = strend(buff);
    if ((warnings = mysql_warning_count(&mysql)) && !batchmode) {
      *pos++ = ',';
      *pos++ = ' ';
      pos = longlong10_to_str(warnings, pos, 10);
      pos = my_stpcpy(pos, " warning");
      if (warnings != 1) *pos++ = 's';
    }
    my_stpcpy(pos, time_buff);
    put_info(buff, INFO_RESULT);
    if (mysql_info(&mysql)) put_info(mysql_info(&mysql), INFO_RESULT);
    put_info("", INFO_RESULT);  // Empty row

    /* ★ quick 模式下 fetch 出错与 EOF 不可区分，必须用 mysql_eof 判 */
    if (result && !mysql_eof(result)) /* Something wrong when using quick */
      error = put_error(&mysql);
    else if (unbuffered)
      fflush(stdout);
    mysql_free_result(result);
  } while (!(err = mysql_next_result(&mysql)));
  if (err >= 1) error = put_error(&mysql);

end:

  /* Show warnings if any or error occurred */
  if (show_warnings == 1 && (warnings >= 1 || error)) print_warnings();

  /* DROP DATABASE 掉当前库后，提示符要立刻变成 (none) */
  if (!error && (mysql.server_status & SERVER_STATUS_DB_DROPPED))
    get_current_db();

  executing_query = false;
  return error; /* New command follows */
}
```

`store` 与 `use` 的代价差异不只体现在内存上，而是**贯穿整个渲染路径**：

| 能力 | store（默认） | use（`--quick`） |
| --- | --- | --- |
| `mysql_num_rows` | 可用 → 能打 `N rows in set`、能判空集 | 不可用 → 空集也打印表头，统计行缺失 |
| 列宽依据 | `field->max_length`（真实最大宽度） | `field->length`（声明宽度，`VARCHAR(255)` 就撑 255） |
| 连接占用 | 读完即归还 | 读到 EOF 才归还 |
| 首行可见时间 | 全部行到齐后 | 立即 |
| `--auto-vertical-output` | 宽度判断精确 | 宽度判断只能按声明宽度 |
| 错误检测 | 行数已知 | 必须 `mysql_eof()` |
| history / 补全 | 正常 | `--quick` 同时关闭 history（3020）与补全（2846） |

### 多语句与多结果集：两个不同的东西

"多语句"和"多结果集"经常被混为一谈，在 CLI 里它们是两条独立的路径：

| | 多语句（一条命令含多条 SQL） | 多结果集（一条语句产多个结果） |
| --- | --- | --- |
| 谁拆 | 服务端（需 `CLIENT_MULTI_STATEMENTS`） | 服务端（存储过程/触发器/`CALL`） |
| CLI 是否使用 | **不使用**，自己拆后逐条发 | 使用，`com_go` 用 `mysql_next_result` 循环 |
| 循环位置 | 无 | 3347-3425 的 `do { ... } while (!(err = mysql_next_result(&mysql)))` |
| 每个结果的表现 | — | 各自独立渲染 + 各自打印统计行 |

`com_go` 的循环体每轮都会走完"取结果 → 渲染 → 打统计行"，所以 `CALL p()` 返回三个结果集时会看到三段表格和三行 `N rows in set`，而不是合并成一段。这是 `put_info(buff, INFO_RESULT)`（3416）在循环内的直接结果。

`mysql_next_result` 的返回值语义是：`0` 表示还有下一个、`-1` 表示没有、`>0` 表示出错（3425-3426）。错误分支用 `if (err >= 1) error = put_error(&mysql)`，与 `0/-1` 区分开。

关于 `CLIENT_MULTI_STATEMENTS`：`sql_real_connect` 无条件把它并进 `connect_flag`（4589/4593），但 CLI 自己拆语句，所以正常路径用不上。它真正的用途是**库层发送的 `MYSQL_INIT_COMMAND`**：`csm_send_one_init_command` 直接把字符串交给 `mysql_real_query`（`client_api.md` 的连接状态机一节），不做切分；若 init command 里写了 `SET a=1; SET b=2`，只有协商了多语句能力才能执行。CLI 无法预知用户会写什么 init command，于是干脆一直协商。

一个边界：如果某个结果集在渲染中途出错（`put_error` 后 `goto end`），剩余结果集不会被读走，连接会停留在"还有结果未读"的状态，下一条命令会被库以 `CR_COMMANDS_OUT_OF_SYNC` 拒绝。这也是交互模式下出错后仍能继续输入的原因——库在 `cli_advanced_command` 里用 `MYSQL_STATUS_READY` 做了兜底检查，但那个检查只是报错，不会自动把残留结果丢掉。

### 内置命令实现

**`com_source` 不重写读取逻辑，而是递归调用 `read_and_execute(false)`**。这是全文件最"省事"的一处复用：

```cpp
static int com_source(String *buffer [[maybe_unused]], char *line) {
  char source_name[FN_REFLEN], *end, *param;
  LINE_BUFFER *line_buff;
  int error;
  STATUS old_status;
  FILE *sql_file;

  while (my_isspace(charset_info, *line)) line++;
  if (!(param = strchr(line, ' ')))  // Skip command name
    return put_info("Usage: \\. <filename> | source <filename>", INFO_ERROR, 0);
  while (my_isspace(charset_info, *param)) param++;
  end = strmake(source_name, param, sizeof(source_name) - 1);
  while (end > source_name && (my_isspace(charset_info, end[-1]) ||
                               my_iscntrl(charset_info, end[-1])))
    end--;
  end[0] = 0;
  unpack_filename(source_name, source_name);
  if (!(sql_file = my_fopen(source_name, O_RDONLY | MY_FOPEN_BINARY, MYF(0)))) {
    char buff[FN_REFLEN + 60];
    sprintf(buff, "Failed to open file '%s', error: %d", source_name, errno);
    return put_info(buff, INFO_ERROR, 0);
  }

  if (!(line_buff = batch_readline_init(MAX_BATCH_BUFFER_SIZE, sql_file))) {
    my_fclose(sql_file, MYF(0));
    return put_info("Can't initialize batch_readline", INFO_ERROR, 0);
  }

  /* ★ 换掉 status 的 line_buff/file_name，再递归进批处理主循环 */
  old_status = status;
  memset(&status, 0, sizeof(status));

  status.batch = old_status.batch;  // Run in batch mode
  status.line_buff = line_buff;
  status.file_name = source_name;
  glob_buffer.length(0);  // Empty command buffer
  error = read_and_execute(false);
  status = old_status;  // Continue as before
  my_fclose(sql_file, MYF(0));
  batch_readline_end(line_buff);
  return error;
}
```

嵌套 `source` 的深度等于递归深度；`MAX_BATCH_BUFFER_SIZE` 是 1GB（`client/mysql.cc:132`），所以单行上限与脚本上限一致。这也解释了 `source` 内的报错为什么带行号：`put_info` 会打印 `at line N in file: 'x'`（5000-5004），而 `status.query_start_line` 由 batch 分支维护（2248）。

**`com_delimiter` 只管一个 16 字节的全局缓冲**，并显式禁止反斜杠（避免与 `\g` 体系混淆）：

```cpp
static int com_delimiter(String *buffer [[maybe_unused]], char *line) {
  char buff[256], *tmp;

  strmake(buff, line, sizeof(buff) - 1);
  tmp = get_arg(buff, false);

  if (!tmp || !*tmp) {
    put_info("DELIMITER must be followed by a 'delimiter' character or string",
             INFO_ERROR);
    return 0;
  } else {
    if (strstr(tmp, "\\")) {
      put_info("DELIMITER cannot contain a backslash character", INFO_ERROR);
      return 0;
    }
  }
  strmake(delimiter, tmp, sizeof(delimiter) - 1);   /* static char delimiter[16] */
  delimiter_length = (int)strlen(delimiter);
  delimiter_str = delimiter;                        /* 供提示符 \l 使用 */
  return 0;
}
```

**`com_use` 的关键不是切库，而是"要不要重建补全哈希"和 `--one-database` 的联动**：

```cpp
  if (!current_db || cmp_database(charset_info, current_db, tmp)) {
    if (one_database) {
      skip_updates = true;
      select_db = 0;  // don't do mysql_select_db()
    } else
      select_db = 2;  // do mysql_select_db() and build_completion_hash()
  } else {
    /* 切到当前库也要发一次：服务端要按最新授权重算库级权限（bug#10979） */
    skip_updates = false;
    select_db = 1;  // do only mysql_select_db(), without completion
  }
```

`select_db` 的三值语义（0 不切、1 只切、2 切 + 重建补全）说明补全是**按库预热**的：切到新库必须重新 `show tables` + 逐表 `mysql_list_fields`，这是 `USE` 之后能立刻补全表名的原因，也是大库上 `USE` 变慢的原因。带引号的库名走另一条路（`normalize_dbname`，4368-4396）：先发 `USE <原文>` 让服务端规范化，再 `SELECT DATABASE()` 取回真实名，最后切回原库——因为服务端允许 `USE \`weird-name\`` 而客户端缓冲区里需要的是裸名。

**`com_edit` 依赖 `com_go` 保存的 `old_buffer`**（3308-3309）：当前 buffer 为空时编辑上一条语句，`EDITOR` → `VISUAL` → `vi` 顺序取编辑器（4088-4090），编辑完把文件内容读回 `buffer`。

### 重连：三处不同的实现

"重连"在 CLI 里有三种形态，语义并不相同，读代码时不能混为一谈：

| 形态 | 触发点 | 实现 | 会话状态 |
| --- | --- | --- | --- |
| 显式重建 | `connect` 命令 / `\r` | `sql_connect` → `sql_real_connect`：`mysql_close` + `mysql_init` | 全部丢失，只按参数恢复 `current_db` |
| 被动恢复 | `com_go` 入口 `!connected`、`com_use` 的 `mysql_select_db` 失败 | `reconnect()`（3042） | 同上，另外重建补全哈希 |
| 语句级重试 | `mysql_real_query_for_lazy`（3088） | 同一函数内最多重试一次 | 语句已发但未确认，可能重复执行 |

`reconnect()` 的实现短得容易忽略，但它把"重建"这件事委托给了 `com_connect`：

```cpp
static int reconnect(void) {
  if (opt_reconnect) {
    put_info("No connection. Trying to reconnect...", INFO_INFO);
    (void)com_connect((String *)nullptr, nullptr);   /* ★ nullptr ⇒ 快速重连，不重建补全 */
    if (opt_rehash && connected) com_rehash(nullptr, nullptr);
  }
  if (!connected) return put_info("Can't connect to the server\n", INFO_ERROR);
  return 0;
}
```

`com_connect(nullptr, nullptr)` 的分支是"快速重连"：`buffer == nullptr` 时直接把 `opt_rehash=false`（4190），再用原 host/db/user 走 `sql_connect`；回来后才在 3047 补一次 `com_rehash`。两次调用分开的原因是可读性——`com_connect` 是命令实现，不该知道"被动重连要不要建补全"。

语句级重试的适用范围极窄，必须同时满足四个条件（3097-3101）：错误码是 `CR_SERVER_GONE_ERROR`、`CR_SERVER_LOST` 或 `net.error == NET_ERROR_SOCKET_UNUSABLE`；重试次数 ≤ 1；`opt_reconnect` 为真；`reconnect()` 成功。任何一条不满足就直接把错误返回给 `com_go`。

```cpp
static int mysql_real_query_for_lazy(const char *buf, size_t length,
                                     bool set_params = false) {
  int error = 0;
  for (uint retry = 0;; retry++) {
    error = 0;

    if (set_params && global_attrs->set_params(&mysql)) break;
    if (!mysql_real_query(&mysql, buf, (ulong)length)) break;
    error = put_error(&mysql);            /* ★ 先打印，再决定是否重试 */
    if ((mysql_errno(&mysql) != CR_SERVER_GONE_ERROR &&
         mysql_errno(&mysql) != CR_SERVER_LOST &&
         mysql.net.error != NET_ERROR_SOCKET_UNUSABLE) ||
        retry > 1 || !opt_reconnect)
      break;
    if (reconnect()) break;
  }
  if (set_params) global_attrs->clear(connected ? &mysql : nullptr);
  return error;
}
```

两点语义后果值得写进结论：

1. **重试的语句可能被执行两次**。`CR_SERVER_LOST` 意味着"请求已发出、回包没收到"，服务端可能已经提交；客户端重发同一条 `INSERT` 就会写两行。这不是缺陷，而是"自动重连"本身的固有代价，也是 5.0.3 之后库层把 `mysql->reconnect` 默认改成关的原因（`client_api.md` 版本演进一节有记录）。
2. **批量模式不重连**。`get_options` 在 `status.batch` 时把 `opt_reconnect` 置假（2158），因此脚本里遇到连接断开直接失败，不会出现"重连后继续跑了一半"的状态。
3. **库层与 CLI 层是两套开关**。`sql_real_connect` 里 `mysql.reconnect = debug_info_flag`（4679），即库内自动重连只在 debug 构建开启；正常构建下所有重连都由上表的三处显式逻辑发起。

`kill_query` 是第四个"连接"，但它**不复用 `&mysql`**：每次 `mysql_init` 一个新对象、连上、发一条 `KILL QUERY`、立刻 `mysql_close`（1585-1634）。这样做的原因是它运行在信号处理器里，不能碰主连接的 `NET` 状态。

### 输出：四种格式与列宽

默认表格的算法核心是"**一次拼好边框，再逐行补白**"，列宽来自 `field->max_length`：

```cpp
static void print_table_data(MYSQL_RES *result) {
  String separator(256);
  MYSQL_ROW cur;
  MYSQL_FIELD *field;
  bool *num_flag;
  size_t sz;

  sz = sizeof(bool) * mysql_num_fields(result);
  num_flag = (bool *)my_safe_alloca(sz, MAX_ALLOCA_SIZE);   /* 栈上，超限自动转堆 */
  if (column_types_flag) {
    print_field_types(result);          /* ★ 只有这条路径支持 --column-type-info */
    if (!mysql_num_rows(result)) return;
    mysql_field_seek(result, 0);
  }
  separator.copy("+", 1, charset_info);
  while ((field = mysql_fetch_field(result))) {
    size_t length = column_names ? field->name_length : 0;
    /* ★ store 用真实最大宽度；quick 只有声明宽度可用 */
    if (quick)
      length = max<size_t>(length, field->length);
    else
      length = max<size_t>(length, field->max_length);
    if (length < 4 && !IS_NOT_NULL(field->flags))
      length = 4;  // Room for "NULL"
    if (opt_binhex && is_binary_field(field)) length = 2 + length * 2;
    field->max_length = (ulong)length;              /* ★ 把显示宽度写回元数据 */
    separator.fill(separator.length() + length + 2, '-');
    separator.append('+');
  }
  separator.append('\0');  // End marker for \0
  tee_puts(separator.ptr(), PAGER);
  if (column_names) {
    mysql_field_seek(result, 0);
    (void)tee_fputs("|", PAGER);
    for (uint off = 0; (field = mysql_fetch_field(result)); off++) {
      size_t name_length = strlen(field->name);
      size_t numcells = charset_info->cset->numcells(charset_info, field->name,
                                                     field->name + name_length);
      size_t display_length = field->max_length + name_length - numcells;
      tee_fprintf(PAGER, " %-*s |",
                  min<int>((int)display_length, MAX_COLUMN_LENGTH),
                  field->name);
      num_flag[off] = IS_NUM(field->type);          /* 数字列右对齐 */
    }
    (void)tee_fputs("\n", PAGER);
    tee_puts(separator.ptr(), PAGER);
  }

  while ((cur = mysql_fetch_row(result))) {
    ulong *lengths = mysql_fetch_lengths(result);
    (void)tee_fputs("| ", PAGER);
    mysql_field_seek(result, 0);
    for (uint off = 0; off < mysql_num_fields(result); off++) {
      const char *buffer;
      uint data_length;
      uint field_max_length;
      size_t visible_length;
      uint extra_padding;

      if (off) (void)tee_fputs(" ", PAGER);

      if (cur[off] == nullptr) {
        buffer = "NULL";
        data_length = 4;
      } else {
        buffer = cur[off];
        data_length = (uint)lengths[off];
      }

      field = mysql_fetch_field(result);
      field_max_length = field->max_length;

      /* ★ 多字节字符：字节数 != 屏幕格数，补白要按 numcells 折算 */
      visible_length = charset_info->cset->numcells(charset_info, buffer,
                                                    buffer + data_length);
      extra_padding = (uint)(data_length - visible_length);

      if (opt_binhex && is_binary_field(field))
        print_as_hex(PAGER, cur[off], lengths[off], field_max_length);
      else if (field_max_length > MAX_COLUMN_LENGTH)
        tee_print_sized_data(buffer, data_length,
                             MAX_COLUMN_LENGTH + extra_padding, false);
      else {
        if (num_flag[off] != 0) /* if it is numeric, we just right-justify it */
          tee_print_sized_data(buffer, data_length,
                               field_max_length + extra_padding, true);
        else
          tee_print_sized_data(buffer, data_length,
                               field_max_length + extra_padding, false);
      }
      tee_fputs(" |", PAGER);
    }
    (void)tee_fputs("\n", PAGER);

    /* ★ 每行末尾检查中断：保证被 Ctrl-C 的 EXPLAIN ANALYZE 至少输出一行 */
    if (interrupted_query) break;
  }
  tee_puts(separator.ptr(), PAGER);
  my_safe_afree((bool *)num_flag, sz, MAX_ALLOCA_SIZE);
}
```

★ `extra_padding` 这一手是中文/日文终端的排版关键：`data_length` 是字节数，`numcells` 是显示格数，两者之差被加到目标宽度上，`tee_print_sized_data` 再按"目标宽度 − 显示格数"补空格。没有它，含多字节的列会整体左移、边框错位。

`\G`/`--vertical` 走另一套宽度来源——**列名的最大长度**，完全不用数据宽度：

```cpp
static void print_table_data_vertically(MYSQL_RES *result) {
  MYSQL_ROW cur;
  uint max_length = 0;
  MYSQL_FIELD *field;

  while ((field = mysql_fetch_field(result))) {
    uint length = field->name_length;
    if (length > max_length) max_length = length;
    field->max_length = length;        /* ★ 覆盖：纵向模式只关心列名对齐 */
  }

  mysql_field_seek(result, 0);
  for (uint row_count = 1; (cur = mysql_fetch_row(result)); row_count++) {
    if (interrupted_query) break;
    mysql_field_seek(result, 0);
    tee_fprintf(
        PAGER,
        "*************************** %d. row ***************************\n",
        row_count);

    ulong *lengths = mysql_fetch_lengths(result);

    for (uint off = 0; off < mysql_num_fields(result); off++) {
      field = mysql_fetch_field(result);
      if (column_names)
        tee_fprintf(PAGER, "%*s: ", (int)max_length, field->name);
      if (cur[off]) {
        if (opt_binhex && is_binary_field(field))
          print_as_hex(PAGER, cur[off], lengths[off], lengths[off]);
        else
          tee_write(PAGER, cur[off], lengths[off],
                    MY_PRINT_SPS_0 | MY_PRINT_MB);   /* \0 → 空格，多字节按字符写 */
        tee_putc('\n', PAGER);
      } else
        tee_fprintf(PAGER, "NULL\n");
    }
  }
}
```

制表符模式（`-s`/`--silent`，以及非 tty 时的 batch）最短，也是唯一带转义的路径：

```cpp
static void print_tab_data(MYSQL_RES *result) {
  MYSQL_ROW cur;
  MYSQL_FIELD *field;
  ulong *lengths;

  if (opt_silent < 2 && column_names) {      /* -s 有列名，-ss 连列名也省 */
    int first = 0;
    while ((field = mysql_fetch_field(result))) {
      if (first++) (void)tee_fputs("\t", PAGER);
      (void)tee_fputs(field->name, PAGER);
    }
    (void)tee_fputs("\n", PAGER);
  }
  while ((cur = mysql_fetch_row(result))) {
    lengths = mysql_fetch_lengths(result);
    field = mysql_fetch_fields(result);
    if (opt_binhex && is_binary_field(&field[0]))
      print_as_hex(PAGER, cur[0], lengths[0], lengths[0]);
    else
      safe_put_field(cur[0], lengths[0]);
    for (uint off = 1; off < mysql_num_fields(result); off++) {
      (void)tee_fputs("\t", PAGER);
      if (opt_binhex && field && is_binary_field(&field[off]))
        print_as_hex(PAGER, cur[off], lengths[off], lengths[off]);
      else
        safe_put_field(cur[off], lengths[off]);
    }
    (void)tee_fputs("\n", PAGER);
  }
}
```

`print_tab_data` 是**唯一不检查 `interrupted_query` 的打印函数**：批量场景没有交互式中断，这不算缺陷，但把 `-s` 与交互混用时 Ctrl-C 后的行为与表格模式不同。

### tee 与 pager

`tee_*` 是一组"双写"函数：主输出写 `file`，若 `opt_outfile` 再写一份 `OUTFILE`。`PAGER` 与 `OUTFILE` 是**并列**的两个 `FILE*`，不是管道嵌套：

```cpp
void tee_write(FILE *file, const char *s, size_t slen, int flags) {
  ...
  const char *se;
  for (se = s + slen; s < se; s++) {
    const char *t;

    if (flags & MY_PRINT_MB) {
      int mblen;
      if (use_mb(charset_info) && (mblen = my_ismbchar(charset_info, s, se))) {
        if (fwrite(s, 1, mblen, file) != (size_t)mblen) {
          perror("fwrite");
        }
        if (opt_outfile) {                       /* ★ 旁路复制到 tee 文件 */
          if (fwrite(s, 1, mblen, OUTFILE) != (size_t)mblen) {
            perror("fwrite");
          }
        }
        s += mblen - 1;
        continue;
      }
    }

    if ((flags & MY_PRINT_XML) && (t = array_value(xmlmeta, *s)))
      tee_fputs(t, file);
    else if ((flags & MY_PRINT_SPS_0) && *s == '\0')
      tee_putc((int)' ', file);  // This makes everything hard
    else if ((flags & MY_PRINT_ESC_0) && *s == '\0')
      tee_fputs("\\0", file);    // This makes everything hard
    else if ((flags & MY_PRINT_CTRL) && *s == '\t')
      tee_fputs("\\t", file);
    else if ((flags & MY_PRINT_CTRL) && *s == '\n')
      tee_fputs("\\n", file);
    else if ((flags & MY_PRINT_CTRL) && *s == '\\')
      tee_fputs("\\\\", file);
    else {
      putc((int)*s, file);
      if (opt_outfile) putc((int)*s, OUTFILE);
    }
  }
}
```

四个 `tee_*` 的差别只是"一次写多少"：`tee_fprintf` 对 `va_list` 取两次（`vfprintf` 消耗后必须重新 `va_start`），`tee_fputs`/`tee_puts`/`tee_putc` 是 `fputs`/`putc` 的双写包装。

pager 的建立与销毁是**每条语句一次**：

```cpp
static void init_pager() {
#ifdef USE_POPEN
  if (!opt_nopager) {
    if (!(PAGER = popen(pager, "w"))) {
      tee_fprintf(stdout, "popen() failed! defaulting PAGER to stdout!\n");
      PAGER = stdout;
    }
  } else
#endif
    PAGER = stdout;
}

static void end_pager() {
#ifdef USE_POPEN
  if (!opt_nopager) pclose(PAGER);
#endif
}
```

调用点在 `com_go` 的 3382/3397，`print_warnings` 也自成一对（3913-3917）。因此 `less` 每处理完一条语句就被关掉，下一句重新 fork——`--pager=less` 下无法用 `less` 的 `n/p` 跨语句翻页。

`popen` 走 `sh -c`，所以 `--pager="less -S"`、`--pager="cat > f"` 这类写法成立；仓库里没有 `my_popen`（唯一的 `my_popen` 在 `client/mysqltest.cc:3227`，与此无关）。`popen` 失败时 `PAGER=stdout` 但 `opt_nopager` 仍为假，`end_pager` 会对 stdout 调 `pclose`（3443-3454）——这是源码可读出的不对称，实际危害取决于 libc 对 `pclose(stdout)` 的处理。

`tee` 文件用 `O_APPEND | O_WRONLY` 打开（3461），重复 `\T` 会先 `end_tee` 关旧文件。`--tee` 与 `--pager` 可同时开：`less` 拿到一份，文件拿到一份，内容一致。

一处不对称：`print_as_hex` 用裸 `fprintf(output_file, ...)` 输出 `0x..`（3572-3575），不走 `tee_*`，所以**hex 正文不会写进 tee 文件**，只有尾部补白通过 `tee_putc` 进了文件（3582）。

### 排版的三处不对称

**① 统计行与表格走的是两个流。** `print_table_data` 等渲染函数写 `PAGER`（3382-3397），而 `N rows in set` / `Query OK` 与 `mysql_info()` 走 `put_info(..., INFO_RESULT)`，其内部用 `tee_puts(str, stdout)`（5013-5027）。于是开了 `--pager` 时：结果表格进 `less`，统计行留在终端。`--tee` 时两者都进文件（`tee_puts` 双写），顺序也是"表格先、统计行后"。

**② 二进制 hex 绕过 tee。** `print_as_hex` 的主体用裸 `fprintf(output_file, ...)`（3572-3575），只有尾部补白走 `tee_putc`（3582）。结果：`--tee` 文件里 `0x...` 部分缺失，补白空格却存在。对依赖 tee 文件做审计的场景，这是实质缺口；要拿完整字节只能不用 `--binary-as-hex` 或改用 `-s --raw` 之外的路径。

**③ `--column-type-info` 只挂在表格路径上。** `print_field_types` 的唯一调用点是 `print_table_data` 内部（3594-3595），且紧接着 `if (!mysql_num_rows(result)) return;`——空结果只打印字段类型、不打印表格。`\G`、`-s`、`--html`、`--xml` 四种形态即使同时给了 `--column-type-info` 也不会输出字段元信息。

另外两处次要差异：

- `--raw` 只影响 `safe_put_field`（3936-3945），因此只对 `-s`/制表符输出生效；表格与纵向模式本来就用 `tee_write` 的 `MY_PRINT_MB` 直写字节，不做 `\t`/`\n` 转义。
- `--xml` 的 `statement` 属性取的是 `glob_buffer`（3816），而 `com_go` 在发包后已经把 buffer 清空（3343）。按代码顺序推导，这个属性恒为空串（未做二进制实测）。这也是为什么 `mysql --xml -e "..."` 的根节点看起来"没有语句信息"。

### 中断：Ctrl-C 与独立连接 KILL QUERY

信号注册（`SIGINT`/`SIGQUIT`/`SIGHUP`/`SIGWINCH`）在 `main` 1353-1365，且**在 `sql_connect` 之后**：连接期间 Ctrl-C 走默认行为。

```cpp
void handle_ctrlc_signal(int) {
  sigint_received = true;
  /* Skip rest if --sigint-ignore is used. */
  if (opt_sigint_ignore) return;
  if (executing_query) kill_query("^C");
  /* else, do nothing, just terminate the current line (like /c command). */
  return;
}
```

`executing_query` 由 `com_go` 置真/置假（3335/3436），所以"空闲时 Ctrl-C"与"执行中 Ctrl-C"是两条完全不同的路径：前者只让 `readline` 返回空行并清 buffer（2284-2289），后者新开一条连接发 `KILL QUERY`：

```cpp
static void kill_query(const char *reason) {
  char kill_buffer[40];
  MYSQL *kill_mysql = nullptr;

  kill_mysql = mysql_init(kill_mysql);
  init_connection_options(kill_mysql);      /* ★ 复用同一套选项：SSL/压缩/密码全继承 */

  MYSQL *ret;
  if (dns_srv_name)
    ret = mysql_real_connect_dns_srv(kill_mysql, dns_srv_name, current_user,
                                     nullptr, "", 0);
  else
    ret = mysql_real_connect(kill_mysql, current_host, current_user, nullptr,
                             "", opt_mysql_port, opt_mysql_unix_port, 0);
  if (!ret) {
    tee_fprintf(stdout,
                "%s -- Sorry, cannot connect to the server to kill "
                "query, giving up ...\n",
                reason);
    goto err;
  }

  interrupted_query = true;                 /* ★ 打印循环据此提前收尾 */

  /* mysqld < 5 does not understand KILL QUERY, skip to KILL CONNECTION */
  sprintf(kill_buffer, "KILL %s%lu",
          (mysql_get_server_version(&mysql) < 50000) ? "" : "QUERY ",
          mysql_thread_id(&mysql));         /* ★ 目标 id 来自"原连接"句柄 */
  if (verbose)
    tee_fprintf(stdout, "%s -- sending \"%s\" to server ...\n", reason,
                kill_buffer);
  mysql_real_query(kill_mysql, kill_buffer,
                   static_cast<ulong>(strlen(kill_buffer)));
  tee_fprintf(stdout, "%s -- query aborted\n", reason);

err:
  mysql_close(kill_mysql);                  /* 用完立刻关，不做连接复用 */
  return;
}
```

为什么必须新开连接，有两层原因，都可在源码里验证：

1. **协议是严格请求-响应串行**。主连接此刻阻塞在 `mysql_real_query` 或 `mysql_fetch_row` 的 socket 读上（`com_go` 的 3336-3424 区间），同一 socket 无法插入第二条命令。
2. **客户端句柄不可重入**。`MYSQL`/`NET` 是单线程状态机（`client_api.md` 的 `cli_advanced_command` 用 `mysql->status` 做在途检查），在信号处理器里并发使用会破坏 `NET` 状态。

代价同样明确：`kill_query` 在信号处理器里做 `mysql_init`/`connect`（可能 `malloc`、解析 DNS），**违反 async-signal-safety**，源码 FIXME（1526-1531）就写在这里。`mysql_thread_id(&mysql)` 只是返回握手中缓存的 `thread_id`（`sql-common/client.cc:6846`），不发网络请求，所以取 id 这一步是安全的。

`SIGHUP` 的语义是"终端关闭"：有查询在跑就 `kill_query` 再退出（1555-1578），避免服务端留下长事务。`mysql_end` 进入后先忽略三个信号（1464-1466），防止清理期间重入导致 double free。

### 计时：times() 的语义

```cpp
static ulong start_timer(void) {
#if defined(_WIN32)
  return clock();
#else
  struct tms tms_tmp;
  return times(&tms_tmp);        /* ★ 进程 CPU 时间，不是墙钟 */
#endif
}

static void end_timer(ulong start_time, char *buff) {
  nice_time((double)(start_timer() - start_time) / CLOCKS_PER_SEC, buff, true);
}

static void mysql_end_timer(ulong start_time, char *buff) {
  buff[0] = ' ';
  buff[1] = '(';
  end_timer(start_time, buff + 2);
  my_stpcpy(strend(buff), ")");
}
```

`times()` 返回的是**自任意起点的时钟滴答数**，两次相减得到的是本进程消耗的 CPU 时间；`CLOCKS_PER_SEC` 在非 Windows 下被重定义为 `sysconf(_SC_CLK_TCK)`（5176-5179）。后果是：

- `(0.00 sec)` 只说明"客户端几乎没花 CPU"，不说明服务端快慢；
- 等网络、等服务端、等磁盘的时间全部不计入；
- 计时窗口是"发包前 → 结果集取回后"（3334/3362），**不含渲染**，也不含 `mysql_next_result` 的后续结果集。

想看真实耗时就只能用服务端的 `performance_schema`/slow log 或 `profiling`，客户端这行数字不能当基准。`nice_time` 的 `part_second=false` 分支只服务 `com_status` 的 `Uptime`（4926），把服务端上报的整数秒格式化成 `N days M hours ...`。

### 补全：三条预取 SQL

`build_completion_hash` 在每次建连成功后被调用（4681），并把结果放进 `HashTable ht` + `hash_mem_root`：

```
build_completion_hash(rehash, write_info)
  ├─ 条件：非 batch、非 quick、有 current_db、rehash 为真      :2846-2850
  ├─ 命令表全部 name 入哈希（含 726 条关键字）                  :2857-2861
  ├─ mysql_query("show databases")                              :2866
  ├─ mysql_query("show tables")                                 :2878
  └─ 逐表 mysql_list_fields(table) → 字段名入哈希（tbl.col 与裸 col 两种） :2910-2928
```

`-A/--no-auto-rehash` 只是把 `opt_rehash` 置假（选项定义 1662，回调 `case 'A'` 在 2041-2042），并不阻止连接；因此大库首次连接会卡在三类查询上，这才是"`-A` 让启动变快"的真实原因。`\#`（`com_rehash`）手动重建，`USE` 到新库时（`select_db == 2`）自动重建。

`new_command_generator`/`new_mysql_completion`（2758-2827，batch 与 `quick` 下在 2767 直接返回空）只查本地哈希，不发 SQL，所以管道里按 Tab 不会有候选。

---

### 提示符：每次重建的格式化器

提示符不是缓存串，而是**每次 `readline` 前重建**：`construct_prompt`（5234-5383）先 `processed_prompt.mem_free()`，再逐字符扫描 `current_prompt`，遇到 `\`（`PROMPT_CHAR`，`client/mysql.cc:129`）就按转义表展开，最后 append `\0` 返回内部缓冲。这样 `\c`（计数）、`\T`（事务星号）、`\d`（当前库）能实时变化，代价是每条语句前都要扫一遍模板。

关键转义项与数据来源：

| 转义 | 展开 | 数据来源 |
| --- | --- | --- |
| `\c` | 语句计数 | `prompt_counter`，`++` 后输出（5248-5249）；`com_prompt` 清零（5452） |
| `\C` | 连接 id | `mysql_thread_id(&mysql)`（5251-5252），不发网络请求 |
| `\d` | 当前库 | `current_db ? current_db : "(none)"`（5260-5261） |
| `\h` | 主机 | `mysql_get_host_info`；含 `Localhost` 归一成 `localhost`，否则截到第一个空格（5263-5273） |
| `\p` | 端口/套接字 | memory 取 `mysql.host`；TCP 取 `mysql.port`；否则取 socket 路径 basename（5274-5289） |
| `\u`/`\U` | 用户名 | `init_username()` 惰性查 `select USER()`（5389）；`\u` 取 `@` 前，`\U` 取全串 |
| `\v` | 服务端版本 | `mysql_get_server_info`；未连接打印 `not_connected`（5254-5258） |
| `\l` | 当前 delimiter | `delimiter_str`（5369-5370） |
| `\T` | 事务标记 `*` | `mysql.server_status & SERVER_STATUS_IN_TRANS`（5372-5375） |

时间日期一组全部来自循环外只取一次的 `localtime()`（5236-5237），所以一条提示符里的时分秒属于同一时刻：`\R` 24 时制、`\r` 12 时制、`\m` 分、`\s` 秒、`\y`/`\Y` 两位/四位年、`\o`/`\O` 月数字/月名、`\w` 星期名、`\P` am/pm、`\D` 日期全称（`ctime` 返回的静态串再 `strtok`，5336-5340）。

特殊字符一组：`\n` 换行、`\t` 制表、`\_` 与"反斜杠 + 空格"都展开成空格、`\\` 输出反斜杠本身、`\'`/`\"`/`\S` 输出引号与分号（5302-5365）。`\D` 用 `strtok` 改写了 `ctime` 的静态缓冲，同一进程内重复调用会互相覆盖——客户端单线程可接受，但如果把 `construct_prompt` 挪进多线程就有数据竞争。

★ `\T` 是"滞后一拍"的典型：`server_status` 是库在解析上一条 `OK`/`EOF` 包时写入的（`read_ok_ex`），提示符只是读它。因此 `BEGIN` 之后的下一个提示符才出现 `*`，`COMMIT` 之后的下一个才消失。如果把 `\T` 当成"当前会话是否在事务中"的实时状态去写脚本判断，会差一条语句。

`init_username` 的实现特意绕开了 `com_go`：

```cpp
static void init_username() {
  my_free(full_username);
  my_free(part_username);
  MYSQL_RES *result = nullptr;
  if (!mysql_query(&mysql, "select USER()") &&
      (result = mysql_use_result(&mysql))) {
    MYSQL_ROW cur = mysql_fetch_row(result);
    full_username = my_strdup(PSI_NOT_INSTRUMENTED, cur[0], MYF(MY_WME));
    part_username =
        my_strdup(PSI_NOT_INSTRUMENTED, strtok(cur[0], "@"), MYF(MY_WME));
    (void)mysql_fetch_row(result);  // Read eof
  }
}
```

走 `mysql_query` + `mysql_use_result` 而不是 `com_go`，是为了不污染 `glob_buffer`、不写 history、不打计时/统计行——提示符的辅助查询必须对用户不可见。补一次 `mysql_fetch_row` 是为了读到 EOF，让连接回到 `READY`（use 模式下不读完不能发下一条，见 `client_api.md` 的 `cli_fetch_row`）。

### 性能画像：四条固定开销

CLI 的开销不在"发语句"上（那由库决定），而在四个与语句无关的环节：

| 开销 | 位置 | 量级 | 规避方式 |
| --- | --- | --- | --- |
| 启动补全预取 | `build_completion_hash`：`show databases` + `show tables` + 每表 `mysql_list_fields`（2866-2928） | 与库/表数量成正比，大实例上可到数秒 | `-A/--no-auto-rehash` |
| 每语句一次 pager 进程 | `init_pager`/`end_pager` 的 `popen`/`pclose`（3443、3454，调用点 3382/3397） | 一次 `fork` + `sh -c` | 不设 `--pager`（`opt_nopager` 默认真） |
| 结果集全量缓冲 | `mysql_store_result`（3358） | 行数 × 行长，驻留客户端 | `-q/--quick` 换 `mysql_use_result` |
| 逐字符渲染 | `tee_write` 对每个字节 `putc`（5115-5116），仅多字节分支用 `fwrite`（5084） | 大结果集下 CPU 显著 | `-B`（走 `print_tab_data`，仍是逐字符）、或把结果落文件后离线处理 |

第四条的细节值得注意：表格模式要按显示格数补白，必须逐字符走 `tee_write`（可能要插入转义或多字节对齐），所以无法整行 `fwrite`。`print_tab_data` 也一样走 `safe_put_field → tee_write`。真正"快"的路径是不要客户端渲染——`-e "SELECT ... INTO OUTFILE"` 或直接用 C API/驱动。

`--quick` 的三重副作用也在这里汇合：省内存（流式）、丢统计行（`num_rows` 不可用）、丢补全与 history（2846、3020）。所以 `-q` 不是"更快"，而是"更省内存 + 更少交互功能"。

### history 与 syslog

两条"记录用户输入"的通路共用同一个入口 `add_filtered_history`，但过滤逻辑只有一道：

```cpp
static void add_filtered_history(const char *string) {
  // line shouldn't be on history ignore list
  if (ignore_matcher.is_matching(string, charset_info)) return;   /* ★ 唯一过滤点 */
#ifdef HAVE_READLINE
  if (!quick && not_in_history(string)) add_history(string);
#endif
  if (opt_syslog) add_syslog(string);
}
```

由此产生四个行为：

1. **`--histignore` 同时作用于 history 与 syslog**。因为 `is_matching` 命中就 `return`，syslog 也一起跳过。这个"顺手的安全收益"不是设计目标（syslog 的本意是审计），但确实让 `--histignore="*IDENTIFIED*"` 能同时挡住两处明文密码。
2. **`--quick` 完全不进 history**（3020），但仍会进 syslog（3023 在 `#ifdef` 外）。这是容易踩的组合：`-q --syslog` 下命令不留在 `~/.mysql_history`，却会进系统日志。
3. **去重只比最后一条**。`not_in_history`（2710-2716）取 `history_get(history_length)` 与当前串比较，只压相邻重复，不做全局去重。
4. **多行语句先压平再入历史**。`com_go` 在发包后把 `\G`/delimiter 拼回 buffer（3339），再 `fix_line`（2967-3012）：字符串外的 `\n` 换成空格，字符串内保留。`fix_line` 只在 `total_lines > 1` 时调用 `add_filtered_history`（3011），避免单行语句重复记录。

history 文件本身是"临时文件 + rename"的原子替换：启动时 `read_history(histfile)`，退出时写 `histfile_tmp` 成功后 `my_rename` 覆盖正式文件（`mysql_end` 内）。这样即使写入过程中被杀，旧历史也不会被截断成半截。

`--syslog` 的字段顺序在 `add_syslog`（3026-3040）里是固定模板：

```
SYSTEM_USER:'<os user 或 sudo user>', MYSQL_USER:'<login user>',
CONNECTION_ID:<id>, DB_SERVER:'<host>', DB:'<current_db>', QUERY:'<原文>'
```

`SYSTEM_USER` 优先取 `current_os_sudouser`（`sudo` 之前的用户），这使"谁通过 sudo 切换到 DBA 账号执行了什么"在日志里可追溯；`CONNECTION_ID` 用于和 `performance_schema.threads` / `SHOW PROCESSLIST` 对齐。

## 可观测性

CLI 自身暴露的观测面分三类，彼此独立：

| 面 | 入口 | 内容 |
| --- | --- | --- |
| 连接与字符集 | `status`/`\s`/`com_status`（4844） | `DATABASE()`/`USER()`、`mysql_get_host_info`、`mysql_stat`（发 `COM_STATISTICS`）、SSL cipher、四个 `character_set_*` 变量、压缩状态、`SSL session reused` |
| 语句级 | `--verbose`/`-v`、`--column-type-info` | `com_print` 回显语句（3325）、`print_field_types`（3523）打印字段类型/长度/flag |
| 审计 | `--syslog`（`-j`）、history、`--tee` | `add_syslog`（3026）固定字段 `SYSTEM_USER/MYSQL_USER/CONNECTION_ID/DB_SERVER/DB/QUERY`；history 经 `fix_line` 压平 |

`com_status` 的实现方式值得单独记一笔：它**不手拼任何命令包**，信息来自两条 SQL（`select DATABASE(), USER()`、查四个字符集变量）+ 一串库 API（`mysql_thread_id`、`mysql_get_ssl_cipher`、`mysql_get_proto_info`、`mysql_get_host_info`、`mysql_insert_id`、`mysql_stat`、`mysql_get_ssl_session_reused`），只读访问 `mysql.port`/`mysql.unix_socket`/`mysql.net.compress`/`mysql.charset` 四个内部字段。

`--syslog` 的字段顺序在源码里是硬编码的，且 `--histignore` 命中时**连 syslog 一起跳过**（3017 先 return）：因此 `--histignore="*IDENTIFIED*"` 也能防止密码进 syslog，但这个保护是"恰好生效"而不是设计意图。

---

### 调试入口

定位 CLI 的问题比定位服务端容易，因为它全是单线程同步代码。几条实用入口：

| 想确认 | 手段 | 依据 |
| --- | --- | --- |
| 到底把什么发给服务端 | `--tee=/tmp/a.log` 或 `--verbose=3` | `com_go` 的 `com_print`（3325）、`tee_*` 双写 |
| 语句何时被切出来 | 在 `add_line` 的 `com_go(&buffer,...)`（2570）下断点，看 `buffer->ptr()` | 切分点唯一 |
| 内置命令为什么没生效 | 在 `find_command(char*)` 的"让路"分支（2420）下断点 | 含 `\g`/delimiter 会整行放弃分派 |
| 列宽/对齐异常 | `--column-type-info` 看 `field->length` 与 `max_length`，再对照 3602-3609 | quick 与 store 的宽度来源不同 |
| 输出里有不可见字符 | `--pager="cat -A"` | `MY_PRINT_SPS_0`/`MY_PRINT_CTRL` 的转义在 `tee_write` 里 |
| Ctrl-C 没杀掉查询 | 加 `--sigint-ignore` 排除"根本不发 KILL"；再看 `executing_query` 是否为真 | 1538-1540 |
| 脚本里有 0x00 被拒 | 加 `--binary-mode` | 2219-2232 |
| 选项到底生效没 | `--debug=d:t:o,/tmp/mysql.trace`（需 debug 构建） | 每个函数入口有 `DBUG_TRACE`，`add_line`/`com_go` 有 `DBUG_PRINT` |

一个常被忽略的事实：`--verbose=3` 打印的耗时来自 `times()`（见「计时」一节），不能用来判断服务端性能。要测真实往返，用 `--verbose=3` 的同时看服务端 `performance_schema.events_statements_summary_by_digest`，或在客户端侧用 `strace -T -e trace=read,write` 量 socket 往返。

`--debug` 走的是 DBUG 子系统（`DBUG_PUSH`，`case '#'` 2104-2106），release 构建下这些宏被编译为空，因此这条入口只在调试构建可用。

## ★ 本机制里的工程实现技法

### 一、高级语法技巧 / C++ 特性

- **函数指针表 + 隐式分区**：`COMMANDS.commands[]` 用 `func == nullptr` 作为"关键字区开始"的哨兵，省掉一个 `count` 字段，把排序契约藏在两处循环条件里（1226、2440）。
- **原地压缩用双指针**：`pos`/`out` 在同一块 `line` 上读写；删除 `*/` 后可能 `out < pos`，于是用一个 `need_space` 标志在下一个字符前补空格（2652），而不是 `memmove`。
- **一次性拼装多行字符串**：表格边框在进入行循环前用 `separator.fill/append` 拼好，行循环里只做 `tee_puts`，避免逐格写分隔符。
- **`va_list` 不可复用**：`tee_fprintf` 为写两个流各做一次 `va_start`（5124、5134）。
- **`my_safe_alloca`**：`num_flag` 按字段数在栈上分配，超过 `MAX_ALLOCA_SIZE`(512) 自动转堆，并用 `my_safe_afree` 配对释放（3592-3593、3691）。

### 二、经典算法的实现落地

- **字符级状态机（State）**：`in_string` / `ml_comment` / `ss_comment` 三状态 + 六分支；跨行状态由调用方持有，行内状态每次重置。
- **前缀匹配做终止符识别**：`is_prefix(pos, delimiter)` 逐字节比较，支持任意 1-15 字节 delimiter；`takes_params` 的吞参数循环用"首字符 + 前缀"两级判断减少回退。
- **命令表的线性扫描**：27 条命令不排序，O(n) 扫描换取"表可以随便插项、不用维护序"。
- **按显示格数补白**：`numcells` 把字节长度换算成终端格数，`extra_padding` 做补偿。

### 三、复杂体系与设计模式的代码结构

- **Command 模式**：命令名、单字符缩写、是否需要参数、帮助文本、实现函数绑成一条记录，`\x` 与 `x` 两个入口共用同一实现。
- **Decorator（双写）**：`tee_*` 在写主输出流的同时复制到 `OUTFILE`，调用方无需知道 tee 是否存在。
- **Iterator**：`mysql_fetch_row` 循环 + `mysql_field_seek(0)` 重置字段游标，是"行迭代 + 列迭代"的两层嵌套；`get_result_width` 前后必须 `mysql_field_seek` 复位（3739 的断言就是这条契约）。
- **Lazy initialization**：`server_version_string`、`init_username` 首次使用时才查服务端。
- **递归复用主循环**：`com_source` 换掉 `status.line_buff` 后递归 `read_and_execute(false)`，把"脚本执行"归约成"批处理"。

---

## 会话一致性：五个容易踩的组合

CLI 把"会话状态"交给服务端，但自己缓存了四份副本：`current_db`、`charset_info`、补全哈希、`connected`。副本只在少数几个点被刷新，因此以下组合的行为与直觉不一致：

**① `USE` 之后 `current_db` 变了，但服务端的默认库可能没变。** `com_use` 在"切到当前库"时仍发 `mysql_select_db`（4313-4317），原因写在注释里（bug#10979）：服务端的库级权限可能在上次 `USE` 之后被 `GRANT` 改过，必须重新走一次鉴权。也就是说 `USE db; USE db;` 会发两次 `COM_INIT_DB`，不是幂等短路。

**② `DROP DATABASE` 当前库后，`current_db` 靠 `com_go` 的尾部检查刷新。** 只有 `server_status & SERVER_STATUS_DB_DROPPED` 时才调 `get_current_db()`（3433-3434）。如果语句失败（`error != 0`），这个检查被跳过，提示符会继续显示已不存在的库名，直到下一条成功语句。

**③ `\C` 改的是客户端字符集，且立即影响切分。** `com_charset` 同时改 `charset_info` 与 `default_charset`、并发 `mysql_set_character_set`（3271-3289）。若只改服务端变量（`SET NAMES`）而不改 `charset_info`，客户端仍按旧字符集判断多字节边界，含中文的语句可能被错误切分。这是"`SET NAMES` 与 `\C` 不等价"的根源。

**④ 重连后补全哈希可能过期。** `sql_real_connect` 成功时会 `build_completion_hash(opt_rehash, true)`（4681），但 `reconnect()` 走的是"快速重连"（`opt_rehash=false`），只在 3047 补一次 `com_rehash`。若 `opt_rehash` 为假（`-A`），重连后补全保持空——这是 `-A` 的预期行为，不是缺陷。

**⑤ `--one-database` 的过滤发生在客户端。** `com_go` 用 `skip_updates` + 前缀 `SET ` 判断（3327-3332），被丢掉的语句服务端从未收到。因此服务端的 general log / 审计插件里看不到它们，而客户端的 `--tee` 文件里能看到（`tee` 在 `com_go` 之前就已写入输入行）。用审计视角看，这两份记录会不一致。

## FAQ

**Q：`mysql -p` 为什么先卡住等密码，而 `mysql --password=xxx` 不会？**
解析期只把 `tty_password[factor]` 置真（`parse_command_line_password_option`，`argument == nullptr` 分支），真正读终端发生在 `init_connection_options` → `set_password_options`（4769）。所以 `mysql -p -e "..."` 也会先问密码，且问完才建连。

**Q：为什么管道里的输出没有表格边框？**
`!isatty(0) || !isatty(1)` 时 `main` 置 `opt_silent=1`（1278-1281），渲染命中 `opt_silent && verbose<=2 && !output_tables`（3390）走 `print_tab_data`。`mysql -e "select 1"` 在终端里仍输出表格；`-B`/`-s` 才强制制表符，`--table` 强制表格。

**Q：为什么 `show tables` 在 `-e` 下很快，交互下要等？**
`build_completion_hash` 在 `status.batch || quick || !current_db` 时直接 return（2846）。交互模式要执行 `show databases` + `show tables` + 逐表 `mysql_list_fields` 预取补全词表；`-e` 全跳过。

**Q：Ctrl-C 按了没反应？**
两种情况：① 当前没有语句在执行（`executing_query == false`），Ctrl-C 只清空当前输入行（1540-1541）；② 加了 `--sigint-ignore`（1538），只置 `sigint_received` 不发 KILL。只有"执行中 + 未忽略"才会新开连接发 `KILL QUERY`。

**Q：`source` 里的报错行号为什么从 1 开始？脚本出错后为什么整个文件停了？**
`com_source` 把 `status` 清零、只继承 `batch`（4233-4236），于是 `query_start_line` 从 1 计数、`file_name` 指向脚本；`ignore_errors` 沿用主调用的值（通常是假），所以第一条错误就 `return 1` 终止脚本。

**Q：`select 1\g;` 会执行几次？**
`\g` 先在第 2492 分支执行一次（buffer 清空），随后 `;` 又命中 delimiter 分支，此时 buffer 为空，交互模式会打印 `No query specified`（3319）。也就是"执行一次 + 一条空语句提示"（代码推导，未实测）。

**Q：`--pager=less` 时为什么 `N rows in set` 没进 less？**
统计行走 `put_info(..., stdout)`（3416、5013-5027），不写 `PAGER`。只有结果表格写 `PAGER`。`--tee` 是另一条路：`tee_puts` 会把统计行复制到 `OUTFILE`。

**Q：重连之后临时表和用户变量为什么都没了？**
`sql_real_connect` 先 `mysql_close` 再 `mysql_init`（4540-4548），是一条全新会话；CLI 只按启动参数恢复 `current_db`，不重放任何会话状态。想保留上下文用 `resetconnection`（`COM_RESET_CONNECTION`，连接 id 不变），但它同样清会话状态。

**Q：`DELIMITER $$` 之后 `\g` 还有效吗？**
有效。两套终止机制独立：`\g` 在反斜杠分支（2492），不读 `delimiter`；`com_delimiter` 只改 `delimiter[]`/`delimiter_length`/`delimiter_str`（4264-4266）。

## Misc

- **为什么 `mysql> select 1\G` 不打印分号**：`\G` 只把 `vertical` 置真再调 `com_go`（3479-3486），入 history 时补的是 `\G` 而不是 delimiter（3339）。
- **`--binary-as-hex` 的双重默认**：tty+tty 时默认开（1334），非 tty 默认关；`is_binary_field` 的判据是 `charsetnr == 63` **且**类型在白名单里（BIT/BLOB 四兄弟/VAR_STRING/STRING/VARCHAR/GEOMETRY），所以 `utf8mb4` 的 `VARCHAR` 即使内容全是二进制也不会被 hex 化。
- **`--one-database` 的实现是"发之前丢弃"**：`com_go` 在 `skip_updates` 且语句不以 `SET ` 开头时直接返回（3327-3332），所以 `mysqldump --one-database` 的过滤发生在客户端，服务端看不到被丢的语句。
- **`connect` 命令的重连语义**：`com_connect` → `sql_connect` → `sql_real_connect` 会先 `mysql_close` 再 `mysql_init`（4540-4548），旧会话的临时表、变量、`LAST_INSERT_ID` 全部丢失；`resetconnection` 则是 `COM_RESET_CONNECTION`，连接 id 不变。
- **`\C` 改了切分器语义**：`charset_info` 是全局，`\C gbk` 之后 `my_isspace`/`my_ismbchar` 都按 gbk 判定，这就是"处理含多字节字符的 binlog 时要先 `\C`"的原因（命令表里的 doc 原话）。
- **`--sigint-ignore` 只影响"执行中"**：它让 `handle_ctrlc_signal` 直接 return（1538），但 `sigint_received` 已置真，因此 readline 仍会清掉当前行。

---

## 参考

1. [MySQL 8.0 Reference Manual — mysql Client Options](https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html)
2. [MySQL 8.0 Reference Manual — mysql Client Commands](https://dev.mysql.com/doc/refman/8.0/en/mysql-commands.html)
3. [MySQL 8.0 Reference Manual — mysql: The Command-Line Tool](https://dev.mysql.com/doc/refman/8.0/en/mysql.html)
4. [MySQL 8.0 Reference Manual — C API Prepared Statement Handling](https://dev.mysql.com/doc/refman/8.0/en/c-api-prepared-statement-handling.html)
5. [MySQL Bug#10979 — USE db requires server call to refresh db-level privileges](https://bugs.mysql.com/bug.php?id=10979)
6. [MySQL Bug#27608 — mysql --xml produces malformed XML for empty result sets](https://bugs.mysql.com/bug.php?id=27608)
