# MySQL C API（libmysqlclient）深度解析

> 基于 MySQL 8.0.39 源码，涵盖 libmysqlclient 的分层复用、连接与认证的**两级状态机**、网络读写的四层下钻、文本/二进制两套协议 API、两种结果集读法、压缩、错误与重连、异步接口。
>
> **边界**：本篇讲**客户端库**（`libmysql/` 与 `sql-common/client*.cc`）如何把 API 调用翻译成协议包、再把回包解码回用户结构。服务端如何分派 `COM_*`、如何解析 PS 见 [`query/01_protocol_to_dispatch.md`](../server/query/01_protocol_to_dispatch.md) 与 [`query/12_prepared_statement.md`](../server/query/12_prepared_statement.md)；驱动层 `interpolateParams` 的往返对照见前者的 PS 小节。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
  - [主链路](#主链路)
  - [连接：两级状态机](#连接两级状态机)
  - [网络：读写的四层下钻](#网络读写的四层下钻)
  - [认证与客户端插件](#认证与客户端插件)
  - [压缩协议](#压缩协议)
  - [文本协议与两种结果集](#文本协议与两种结果集)
  - [二进制协议](#二进制协议)
  - [结构布局](#结构布局)
  - [错误、重连与线程](#错误重连与线程)
  - [异步接口](#异步接口)
- [可观测性](#可观测性)
- [★ 本机制里的工程实现技法](#-本机制里的工程实现技法)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

libmysqlclient 是 MySQL 官方 C 客户端库，对外暴露 `mysql_*` / `mysql_stmt_*` 两组 API，对内复用服务端同一份 VIO/NET/包编解码代码，把"调用"翻译成 MySQL 客户端/服务端协议上的命令包。它是 mysql CLI、多数语言驱动（含 go-sql-driver 的协议实现参照）、以及各类中间件连接 MySQL 的参考实现。

### 用途

它处在这条链路的最左端：

```
应用 → mysql_real_query / mysql_stmt_execute
         │  组包（NET + VIO）
         ▼
    TCP/Unix Socket  ──►  mysqld: do_command → dispatch_command
         ▲                        │
         └── 解包（MYSQL_RES / MYSQL_BIND）
```

它要解决三件事：① 把 C 结构里的参数编码成协议要求的字节序；② 把结果集解码成 `MYSQL_ROW` / `MYSQL_BIND` 两种形态；③ 管理连接状态机（握手、认证、SSL、压缩、异步）。

选择 API 的经验规则与库的设计一一对应：一次性的、拼接好的 SQL 用文本协议（`mysql_real_query`），省掉 prepare 与 close 两条命令；参数固定、反复执行的 DML 用二进制协议（`mysql_stmt_*`），把解析和类型推断留在 prepare 阶段。库没有提供"自动在两者间切换"的接口，因为切换会改变错误码、结果集形态（文本 vs 二进制行）和 `MYSQL_STMT` 的生命周期，调用方必须显式选择。

### 版本演进

| 版本 | 变化 |
| --- | --- |
| 5.0.3 之前 | `mysql->reconnect` 默认 **开**；之后改为默认 **关**（自动重连会静默丢事务，源码注释明确记录这次反转） |
| 5.7 | 文本/二进制两套 API 已定型；默认认证仍为 `mysql_native_password` |
| 8.0 | 默认认证插件改为 `caching_sha2_password`；`CLIENT_DEPRECATE_EOF`、`CLIENT_QUERY_ATTRIBUTES`、MFA 进入客户端默认能力集；新增 `mysql_real_query_nonblocking` 一族异步 API；`MYSQL_OPT_RECONNECT` 被标记 deprecated（`mysql_options` 里直接打印 warning） |
| 8.0.26 | `COM_STMT_EXECUTE` 的 `flags` 修正为位图——`execute()` 里用 `mysql_get_server_version(mysql) >= 80026` 判断，旧服务端会把所有 flags 混成一个布尔值，故 8.0.26 以下不置 `PARAMETER_COUNT_AVAILABLE` |
| 8.0.39 | 现状：只有**查询级**异步 API（连接/发送/读结果），**没有** `mysql_stmt_*_nonblocking`；也没有旧版嵌入式接口的 `MYSQL_WAIT_*` 事件位 |

> 具体 WorkLog 编号未在本仓库检索到对应记录，此处只记源码可证的变化本身。

---

## 理论基础

### 设计思想与权衡

**① 一套协议层，两种 API 形态。** 文本协议（`COM_QUERY`）把 SQL 当字符串发，服务端解析；二进制协议（`COM_STMT_*`）把 SQL 预解析一次、参数按类型编码。库没有为两者各写一套网络层，而是让 `MYSQL` 持有一张 `MYSQL_METHODS` 函数表，把"连接、发命令、读结果、取行"这些可变行为注入共享的 `NET`/`VIO` 层：

```c
typedef struct MYSQL_METHODS {
  MYSQL *(*connect_method)(mysql_async_connect *);
  int (*advanced_command)(MYSQL *mysql, enum enum_server_command command,
                          const unsigned char *header, unsigned long header_length,
                          const unsigned char *arg, unsigned long arg_length,
                          bool skip_check, MYSQL_STMT *stmt);
  int (*read_query_result)(MYSQL *mysql);
  MYSQL_DATA *(*read_rows)(MYSQL *mysql, MYSQL_FIELD *mysql_fields,
                           unsigned int fields);
  MYSQL_RES *(*use_result)(MYSQL *mysql);
  MYSQL_ROW (*fetch_row)(MYSQL_RES *);
  ...
} MYSQL_METHODS;
```

代价是每个入口都多一层间接调用；收益是**同步与异步可以共用同一套实现**——异步 API 只是把同一张表里的方法换成 `*_nonblocking` 版本（`client_methods` 里 `read_query_result_nonblocking`、`advanced_command_nonblocking` 等），状态机在外层推进。

**② 结果集为什么有两种读法。** `mysql_store_result` 把全部行读进内存后立刻把连接还给调用方；`mysql_use_result` 只建游标，逐行从网络读。前者用内存换"连接可复用、可随机 `mysql_data_seek`"，后者用"连接被独占、行数据下一包即失效"换 O(1) 内存。库没有做成"默认流式 + 自动缓存"，因为 C 语言里缓冲区生命周期难以隐式管理——一旦把选择权交给调用方，就必须在文档与 API 语义上把两种模式的约束写死。

**③ 不做自动重连之上的语句迁移。** `mysql_reconnect` 会把连接"搬"到一个临时 `MYSQL` 对象上重建，再把 `stmts` 链表搬回来，但**服务端的 statement id 已随旧连接消失**，旧 `MYSQL_STMT` 句柄被置为失效。官方选择"重连成功但语句失效"，而不是"重连后自动重新 prepare"：后者需要重放所有语句与绑定状态，语义上也无法保证事务上下文一致。

**④ 状态机是异步化的前置条件。** 同步路径看起来是"一条直线"，但代码从一开始就写成"每步只做一件小事、返回四种状态"的 `csm_*` 函数。这样接上非阻塞 VIO 时，只需把"遇到 `WOULD_BLOCK` 就返回"这一条规则加进 `connect_helper` 的循环，上层 API 的形状完全不变——这是"设计时就为异步留缝"的典型手法。

### 理论溯源

- **SQL CLI 标准**（X/Open CAE Specification, *SQL CLI*，1992；后进入 ISO/IEC 9075-3）：`allocate handle → prepare → execute → fetch → close` 的句柄生命周期、`SQLHANDLE` 与诊断区（sqlstate/errno）设计，直接对应 `MYSQL_STMT` 的 `prepare/execute/fetch/close` 与 `mysql_stmt_errno/sqlstate`。
- **Strategy 模式**：`MYSQL_METHODS` 函数表把"协议行为"与"句柄状态"解耦，`MYSQL` 是 Context，`client_methods` 是 ConcreteStrategy 的注册点。
- **Iterator 模式**：`MYSQL_ROWS` 单链表 + `data_cursor` 构成缓冲结果集的迭代器；`use_result` 则是"游标即网络位置"的惰性迭代器。
- **State 模式**：`csm_*` 与 `authsm_*` 两级状态机，每步返回 `CONTINUE / WOULD_BLOCK / DONE / FAILED`。

### 算法与数据结构

| 结构 | 形态 | 为什么 | 代价 |
| --- | --- | --- | --- |
| `MYSQL_DATA` / `MYSQL_ROWS` | 单链表，节点从 `MEM_ROOT` 批量分配 | 行数未知、需要 append；一次 `Alloc` 把 `MYSQL_ROWS + char*[] + 行数据` 放连续块，减少碎片 | 随机访问 O(N)；全部驻留内存 |
| `MYSQL_RES::lengths` | `ulong[]`，与 field_count 等长 | 让 `mysql_fetch_lengths` O(1) | store 模式要用指针差反推长度 |
| NULL bitmap | `(n+7)/8` 字节 | 参数/列空值压缩表示 | 位运算边界易错（二进制行从 bit2 起） |
| 参数类型数组 | 每参数 2 字节，最高位表示 unsigned | 协议要求显式声明类型 | 类型不匹配时服务端做转换 |
| 状态机函数指针 | 每个状态一个函数 | 每步可中断、可重入 | 状态跨调用保存在 `ctx` 里，需仔细管理生命周期 |

### 客户端/服务端职责切分

C API 的设计边界可以概括成一张"谁不做"的表：

| 职责 | 客户端 | 服务端 |
| --- | --- | --- |
| SQL 解析/优化 | 不做（文本协议把原文发走） | 做 |
| 参数类型 | 显式声明（`MYSQL_BIND::buffer_type`） | 仍按列类型做隐式转换 |
| 权限检查 | 不做 | 每次 EXECUTE 都做 |
| PS 执行计划缓存 | 不做（只存 `stmt_id`） | 8.0 无 plan cache，每次重新优化 |
| 结果集缓冲 | 做（store 模式） | 流式发送 |
| 参数元数据 | 读完即丢 | 保留 |
| 断线重连 | 可选，且语句句柄失效 | 不感知 |

这张表解释了两个常见误解：①"prepared statement 会缓存执行计划"在 8.0 不成立，客户端也没打算替服务端缓存；②"客户端声明了类型，服务端就不用转换"也不成立——`MYSQL_BIND` 的类型只决定协议编码，SQL 语义仍由服务端按列类型裁决（例如把 `longlong` 绑定到 varchar 列，服务端照样转字符串）。

### 他库对比

| | MySQL C API | libpq（PostgreSQL） | libmariadb |
| --- | --- | --- | --- |
| 文本协议 | `mysql_real_query` + `MYSQL_RES` | `PQexec` + `PGresult` | 同 libmysql（分支） |
| 二进制参数 | `mysql_stmt_*` + `MYSQL_BIND` | `PQexecParams`（每次传类型 OID） | 同 libmysql |
| 结果集缓冲 | store（全量）/ use（流式）两选 | 总是全量缓冲 `PGresult` | 同 libmysql |
| 游标 | 服务端只读游标 + `COM_STMT_FETCH` | 需显式 `DECLARE CURSOR` | 同 libmysql |

libpq 没有 use-result 对偶，是因为它的结果集 API 从设计上就是"一次调用拿完整结果"；MySQL 保留流式模式，是为了让超大结果集在 C 层可以边读边处理（代价是连接被占）。

---

## 核心实现

### 主链路

```
mysql_real_connect
  → cli_connect → connect_helper
    → csm_begin_connect         DNS / socket connect
    → csm_complete_connect      my_net_init（NET 缓冲 + 客户端异步/压缩扩展）
    → csm_read_greeting         cli_safe_read 读握手包
    → csm_parse_handshake       解析 server_capabilities / 字符集 / scramble
    → csm_establish_ssl         cli_calculate_client_flag + SSL 握手
    → csm_authenticate          run_plugin_auth → 认证插件 authenticate_user
    → csm_prep_select_database  压缩开关（默认库随握手包带给服务端）
    → csm_prep_init_commands    MYSQL_INIT_COMMAND 队列
    → csm_send_one_init_command

mysql_real_query
  → mysql_send_query → cli_advanced_command（状态检查 + net_write_command）
  → cli_read_query_result（读首包：OK 或 field_count）
     ├─ store：mysql_store_result → cli_read_rows（一次读完）
     └─ use  ：mysql_use_result  → mysql_fetch_row → read_one_row（逐行读）

mysql_stmt_prepare → stmt_command(COM_STMT_PREPARE) → cli_read_prepare_result
mysql_stmt_bind_param → fix_param_bind（选 store_param_func）
mysql_stmt_execute → cli_stmt_execute → mysql_int_serialize_param_data
                   → execute(COM_STMT_EXECUTE) → cli_read_query_result
mysql_stmt_fetch → stmt_fetch_row（NULL bitmap + fetch_result_*）
mysql_stmt_close → stmt_command(COM_STMT_CLOSE)（skip_check，不读回复）
```

主链路可以分成两个阶段：**连接阶段**是一次性的，状态机走到 `STATE_MACHINE_DONE` 即结束；**命令阶段**才是循环——每轮都是"检查状态 → 组包 → 发送 → 读首包 →（可选）读行"。二进制协议只是把"组包"和"读行"换成带类型的版本，命令阶段的状态机完全复用，这也是 `MYSQL_METHODS` 表里 `read_query_result` 能被文本与二进制共用的原因。

两条最常用的完整调用栈放在一起对照，可以看到分叉只在"组包"与"读行"两处：

```
① mysql_real_query（文本）
   mysql_real_query
     → mysql_send_query
       → cli_advanced_command          ← 状态检查 + net_write_command
         → net_write_command           ← 组包（包头 + 命令码 + SQL）
           → net_write_buff / net_flush → net_write_packet → vio_write
     → cli_read_query_result           ← 读首包
       → cli_safe_read → my_net_read → net_read_packet → net_read_packet_header
     → mysql_store_result（或 use）
       → cli_read_rows → cli_safe_read（循环到 EOF/OK）

② mysql_stmt_execute（二进制）
   mysql_stmt_execute
     → cli_stmt_execute
       → mysql_int_serialize_param_data  ← NULL bitmap + 类型数组 + 值
       → execute(COM_STMT_EXECUTE)
         → cli_advanced_command
     → cli_read_query_result             ← 与文本共用
     → mysql_stmt_fetch
       → stmt_fetch_row                  ← 跳过 NULL bitmap，逐列 fetch_result
         → fetch_result_* / fetch_result_with_conversion
```

### 连接：两级状态机

#### 第一级：connect_helper 的推进循环

连接由 `cli_connect` 起步，把 `state_function` 指向 `csm_begin_connect`，然后交给 `connect_helper` 死循环推进：

```cpp
MYSQL *cli_connect(mysql_async_connect *ctx) {
  DBUG_TRACE;
  assert(ctx);
  ctx->state_function = csm_begin_connect;
  return connect_helper(ctx);
}

MYSQL *connect_helper(mysql_async_connect *ctx) {
  mysql_state_machine_status status;
  auto mysql = ctx->mysql;
  mysql->options.client_flag |= ctx->client_flag;
  do {
    status = ctx->state_function(ctx);   /* ★ 每步只做一件小事，异步时在此处让出 */
  } while (status != STATE_MACHINE_FAILED && status != STATE_MACHINE_DONE);

  if (status == STATE_MACHINE_DONE) return ctx->mysql;

  /* ★ 任一状态 FAILED：整条连接拆除，且默认连 options 一起释放 */
  end_server(mysql);
  mysql_close_free(mysql);
  if (!(ctx->client_flag & CLIENT_REMEMBER_OPTIONS))
    mysql_close_free_options(mysql);
  if (ctx->scramble_buffer_allocated) my_free(ctx->scramble_buffer);
  return nullptr;
}
```

★ `CLIENT_REMEMBER_OPTIONS` 是"重连"场景的关键：`mysql_real_connect` 本身不设它，只有 `mysql_reconnect` 传入；不带它时连接失败会把 options 一并释放，调用方无法原地重试。

#### 第二级：每个 csm_* 只做一件事

**`csm_begin_connect`：选传输、建 socket、建 VIO。** 完整函数 400 余行，主体是三条互斥分支（Windows 共享内存/命名管道、Unix socket、TCP 多地址遍历）；这里保留 Unix socket 与 TCP 的主干：

```cpp
static mysql_state_machine_status csm_begin_connect(mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  ...
  NET *net = &mysql->net;
  bool connect_done = true;   /* 只有 socket 类连接可能异步未完成 */

  /* Test whether we're already connected */
  if (net->vio) {
    set_mysql_error(mysql, CR_ALREADY_CONNECTED, unknown_sqlstate);
    return STATE_MACHINE_FAILED;
  }
  ...
  net->vio = nullptr;
  mysql->client_flag = 0;     /* For handshake */
  ...
  mysql->server_status = SERVER_STATUS_AUTOCOMMIT;

#if defined(HAVE_SYS_UN_H)
  /* ① Unix domain socket：host 为空或 "localhost" 且指定了 socket 路径 */
  if (!net->vio &&
      (!mysql->options.protocol ||
       mysql->options.protocol == MYSQL_PROTOCOL_SOCKET) &&
      (unix_socket || mysql_unix_port) &&
      (!host || !strcmp(host, LOCAL_HOST))) {
    my_socket sock = socket(AF_UNIX, SOCK_STREAM, 0);
    ...
    net->vio = vio_new(sock, VIO_TYPE_SOCKET, VIO_LOCALHOST | VIO_BUFFERED_READ);
    ...
    memset(&UNIXaddr, 0, sizeof(UNIXaddr));
    UNIXaddr.sun_family = AF_UNIX;
    strmake(UNIXaddr.sun_path, unix_socket, sizeof(UNIXaddr.sun_path) - 1);

    if (vio_socket_connect(net->vio, (struct sockaddr *)&UNIXaddr,
                           sizeof(UNIXaddr), ctx->non_blocking,
                           get_vio_connect_timeout(mysql), &connect_done)) {
      set_mysql_extended_error(mysql, CR_CONNECTION_ERROR, unknown_sqlstate,
                               ER_CLIENT(CR_CONNECTION_ERROR), unix_socket,
                               socket_errno);
      vio_delete(net->vio);
      net->vio = nullptr;
      return STATE_MACHINE_FAILED;
    }
    mysql->options.protocol = MYSQL_PROTOCOL_SOCKET;
  }
#endif

  /* ② TCP：getaddrinfo 可能返回多个地址（IPv4/IPv6），逐个尝试直到成功 */
  if (!net->vio && (!mysql->options.protocol ||
                    mysql->options.protocol == MYSQL_PROTOCOL_TCP)) {
    struct addrinfo *res_lst, *t_res;
    ...
    gai_errno = getaddrinfo(host, port_buf, &hints, &res_lst);
    ...
    for (t_res = res_lst; t_res; t_res = t_res->ai_next) {
      sock = socket(t_res->ai_family, t_res->ai_socktype, t_res->ai_protocol);
      ...
      /* ★ vio 复用一个对象：第一次 vio_new，后续只是 vio_reset 换 fd */
      if (!net->vio)
        net->vio = vio_new(sock, VIO_TYPE_TCPIP, flags);
      else if (vio_reset(net->vio, VIO_TYPE_TCPIP, sock, nullptr, flags))
        ...
      status = vio_socket_connect(net->vio, t_res->ai_addr,
                                  (socklen_t)t_res->ai_addrlen,
                                  ctx->non_blocking,
                                  get_vio_connect_timeout(mysql), &connect_done);
      if (!status) break;      /* 成功即跳出；失败记 saved_error 继续下一个地址 */
      saved_error = socket_errno;
    }
    ...
  }

  /* ★ 异步 connect 未完成 → 切到 csm_wait_connect（等待可写），否则直接 complete */
  ctx->state_function = connect_done ? csm_complete_connect : csm_wait_connect;
  ctx->host = host; ctx->user = user; ctx->passwd = passwd;
  ctx->db = db; ctx->port = port; ctx->unix_socket = unix_socket;
  ctx->client_flag = client_flag;
  return STATE_MACHINE_CONTINUE;
}
```

★ 两个细节值得注意：`vio_socket_connect` 的 `connect_done` 出参区分"同步已连上"与"非阻塞 connect 已发起"，后者由 `csm_wait_connect` 等可写事件再确认；而 `net->vio` 在整个地址遍历中复用同一个对象（`vio_reset`），避免每个候选地址都 new/delete。

**`csm_complete_connect`：NET 初始化与超时设置。** 这一步把 `vio` 交给 `my_net_init`，并让用户 options 覆盖默认超时：

```cpp
static mysql_state_machine_status csm_complete_connect(
    mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  NET *net = &mysql->net;
  if (!net->vio) {
    set_mysql_error(mysql, CR_CONN_UNKNOW_PROTOCOL, unknown_sqlstate);
    return STATE_MACHINE_FAILED;
  }

  if (my_net_init(net, net->vio)) {
    vio_delete(net->vio);
    net->vio = nullptr;
    set_mysql_error(mysql, CR_OUT_OF_MEMORY, unknown_sqlstate);
    return STATE_MACHINE_FAILED;
  }
  vio_keepalive(net->vio, true);

  /* ★ 默认 30s/60s，用户设了才覆盖 */
  if (mysql->options.read_timeout)
    my_net_set_read_timeout(net, mysql->options.read_timeout);
  if (mysql->options.write_timeout)
    my_net_set_write_timeout(net, mysql->options.write_timeout);
  if (mysql->options.extension && mysql->options.extension->retry_count)
    my_net_set_retry_count(net, mysql->options.extension->retry_count);
  if (mysql->options.max_allowed_packet)
    net->max_packet_size = mysql->options.max_allowed_packet;

  MYSQL_TRACE(CONNECTED, mysql, ());
  MYSQL_TRACE_STAGE(mysql, WAIT_FOR_INIT_PACKET);

  /* ★ 同步连接在等握手包前先做一次可读等待，避免连接级超时被计入 read_timeout */
  if (mysql->options.connect_timeout && !ctx->non_blocking &&
      (vio_io_wait(net->vio, VIO_IO_EVENT_READ,
                   get_vio_connect_timeout(mysql)) < 1)) {
    set_mysql_extended_error(mysql, CR_SERVER_LOST, unknown_sqlstate,
                             ER_CLIENT(CR_SERVER_LOST_EXTENDED),
                             "waiting for initial communication packet",
                             socket_errno);
    return STATE_MACHINE_FAILED;
  }
  ctx->state_function = csm_read_greeting;
  return STATE_MACHINE_CONTINUE;
}
```

**`csm_read_greeting`：读握手包。** 同步走 `cli_safe_read`，异步走 `cli_safe_read_nonblocking`；两者返回值语义一致（payload 长度或 `packet_error`）：

```cpp
static mysql_state_machine_status csm_read_greeting(mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  if (!ctx->non_blocking)
    ctx->pkt_length = cli_safe_read(mysql, nullptr);
  else {
    if (cli_safe_read_nonblocking(mysql, nullptr, &ctx->pkt_length) ==
        NET_ASYNC_NOT_READY) {
      return STATE_MACHINE_WOULD_BLOCK;
    }
  }
  if (ctx->pkt_length == packet_error) {
    if (mysql->net.last_errno == CR_SERVER_LOST)
      set_mysql_extended_error(mysql, CR_SERVER_LOST, unknown_sqlstate,
                               ER_CLIENT(CR_SERVER_LOST_EXTENDED),
                               "reading initial communication packet",
                               socket_errno);
    return STATE_MACHINE_FAILED;
  }
  ctx->state_function = csm_parse_handshake;
  return STATE_MACHINE_CONTINUE;
}
```

**`csm_parse_handshake`：就地解析 HandshakeV10。** 没有独立的 `parse_handshake()`，全部内联。要点是三段：`protocol_version` 校验、能力位低 16 位/高 16 位拼接、scramble 两段拼成连续缓冲：

```cpp
static mysql_state_machine_status csm_parse_handshake(
    mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  NET *net = &mysql->net;
  int pkt_length = ctx->pkt_length;
  int pkt_scramble_len = 0;
  char *end, *server_version_end, *pkt_end;
  pkt_end = (char *)net->read_pos + pkt_length;

  mysql->protocol_version = net->read_pos[0];
  if (mysql->protocol_version != PROTOCOL_VERSION) {   /* 只支持 HandshakeV10 */
    set_mysql_extended_error(mysql, CR_VERSION_ERROR, unknown_sqlstate,
                             ER_CLIENT(CR_VERSION_ERROR),
                             mysql->protocol_version, PROTOCOL_VERSION);
    return STATE_MACHINE_FAILED;
  }
  server_version_end = end = strend((char *)net->read_pos + 1);
  mysql->thread_id = uint4korr((uchar *)end + 1);
  end += 5;

  /* ★ scramble 第一段 8 字节：老客户端只认这一段，所以协议把它放在前面 */
  ctx->scramble_data = end;
  ctx->scramble_data_len = AUTH_PLUGIN_DATA_PART_1_LENGTH + 1;
  ctx->scramble_plugin = nullptr;
  end += ctx->scramble_data_len;

  if (pkt_end >= end + 1) mysql->server_capabilities = uint2korr((uchar *)end);

  if (pkt_end >= end + 18) {
    /* ★ 新协议 16 字节：字符集/状态/能力高 16 位/auth data 长度 */
    mysql->server_language = end[2];
    mysql->server_status = uint2korr((uchar *)end + 3);
    mysql->server_capabilities |= uint2korr((uchar *)end + 5) << 16;
    pkt_scramble_len = end[7];
    if (pkt_scramble_len < 0) {
      set_mysql_error(mysql, CR_MALFORMED_PACKET, unknown_sqlstate);
      return STATE_MACHINE_FAILED;
    }
  }
  end += 18;

  if (mysql_init_character_set(mysql)) return STATE_MACHINE_FAILED;

  /* 保存连接信息（一次 my_multi_malloc 分配全部字符串） */
  ...
  if (pkt_end >= end + SCRAMBLE_LENGTH - AUTH_PLUGIN_DATA_PART_1_LENGTH + 1) {
    /* ★ 把第一段 scramble 搬到第二段前面，拼成 20 字节连续串；
       此时头部已被解析完，可以安全覆盖 */
    memmove(end - AUTH_PLUGIN_DATA_PART_1_LENGTH, ctx->scramble_data,
            AUTH_PLUGIN_DATA_PART_1_LENGTH);
    ctx->scramble_data = end - AUTH_PLUGIN_DATA_PART_1_LENGTH;
    if (mysql->server_capabilities & CLIENT_PLUGIN_AUTH) {
      ctx->scramble_data_len = pkt_scramble_len;
      ctx->scramble_plugin = ctx->scramble_data + ctx->scramble_data_len;
      /* ★ 包被截断时放弃 scramble，让后续走默认插件 */
      if (ctx->scramble_data + ctx->scramble_data_len > pkt_end) {
        ctx->scramble_data = nullptr;
        ctx->scramble_data_len = 0;
        ctx->scramble_plugin = const_cast<char *>("");
      }
    } else {
      ctx->scramble_data_len = (int)(pkt_end - ctx->scramble_data);
      ctx->scramble_plugin = caching_sha2_password_plugin_name;
    }
  } else {
    set_mysql_error(mysql, CR_MALFORMED_PACKET, unknown_sqlstate);
    return STATE_MACHINE_FAILED;
  }
  ctx->state_function = csm_establish_ssl;
  return STATE_MACHINE_CONTINUE;
}
```

**`csm_establish_ssl`：定能力位、为 TLS 拷贝 scramble。** TLS 下 `my_net_write` 会覆盖 NET 缓冲，因此 scramble 必须单独拷贝一份：

```cpp
static mysql_state_machine_status csm_establish_ssl(mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  if (ctx->ssl_state == SSL_NONE) {   /* 这两个字段跨异步调用只初始化一次 */
    MYSQL_TRACE(INIT_PACKET_RECEIVED, mysql,
                (ctx->pkt_length, mysql->net.read_pos));
    MYSQL_TRACE_STAGE(mysql, AUTHENTICATE);

    cli_calculate_client_flag(mysql, ctx->db, ctx->client_flag);

    /* ★ TLS 会复用 NET 写缓冲发送 SSLRequest，先把 scramble 拷出来 */
    if (ctx->scramble_data_len && mysql->options.extension &&
        mysql->options.extension->ssl_mode != SSL_MODE_DISABLED) {
      ctx->scramble_buffer =
          (char *)my_malloc(key_memory_MYSQL_HANDSHAKE,
                            ctx->scramble_data_len, MYF(MY_WME));
      if (!ctx->scramble_buffer) {
        set_mysql_error(mysql, CR_OUT_OF_MEMORY, unknown_sqlstate);
        return STATE_MACHINE_FAILED;
      }
      ctx->scramble_buffer_allocated = true;
      memcpy(ctx->scramble_buffer, ctx->scramble_data, ctx->scramble_data_len);
    } else {
      ctx->scramble_buffer = ctx->scramble_data;
    }
  }
  if (ctx->non_blocking) {
    int ret;
    if (cli_establish_ssl_nonblocking(mysql, &ret) == NET_ASYNC_NOT_READY)
      return STATE_MACHINE_WOULD_BLOCK;
    if (ret) return STATE_MACHINE_FAILED;
  } else {
    if (cli_establish_ssl(mysql)) return STATE_MACHINE_FAILED;
  }
  ctx->state_function = csm_authenticate;
  return STATE_MACHINE_CONTINUE;
}
```

**`csm_authenticate`：进入第二级状态机。** 认证是独立的 `authsm_*` 状态机，这里只是入口与收尾：

```cpp
static mysql_state_machine_status csm_authenticate(mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  if (ctx->non_blocking) {
    mysql_state_machine_status status = run_plugin_auth_nonblocking(
        ctx->mysql, ctx->scramble_data, ctx->scramble_data_len,
        ctx->scramble_plugin, ctx->db);
    if (status != STATE_MACHINE_DONE) return status;
  } else {
    if (run_plugin_auth(mysql, ctx->scramble_buffer, ctx->scramble_data_len,
                        ctx->scramble_plugin, ctx->db))
      return STATE_MACHINE_FAILED;
  }
  if (ctx->scramble_buffer_allocated) {
    ctx->scramble_buffer_allocated = false;
    my_free(ctx->scramble_buffer);
    ctx->scramble_buffer = nullptr;
  }
  ctx->state_function = csm_prep_select_database;
  return STATE_MACHINE_CONTINUE;
}
```

**`csm_prep_select_database`：压缩协议真正生效的地方。** 注意时机——**认证结束后**才打开压缩，握手/SSL/认证期报文都是未压缩的：

```cpp
static mysql_state_machine_status csm_prep_select_database(
    mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  NET *net = &mysql->net;

  MYSQL_TRACE_STAGE(mysql, READY_FOR_COMMAND);

  /* ★ 压缩在此刻才启用：此前所有报文（含认证）都是明文/未压缩 */
  if ((mysql->client_flag & CLIENT_COMPRESS) ||
      (mysql->client_flag & CLIENT_ZSTD_COMPRESSION_ALGORITHM)) {
    net->compress = true;
    uint compress_level;
    enum enum_compression_algorithm algorithm =
        mysql->client_flag & CLIENT_COMPRESS ? MYSQL_ZLIB : MYSQL_ZSTD;
    if (mysql->options.extension &&
        mysql->options.extension->zstd_compression_level)
      compress_level = mysql->options.extension->zstd_compression_level;
    else
      compress_level = mysql_default_compression_level(algorithm);
#ifndef MYSQL_SERVER
    NET_EXTENSION *ext = NET_EXTENSION_PTR(net);
    mysql_compress_context_init(&ext->compress_ctx, algorithm, compress_level);
#endif
  }
#ifdef MYSQL_SERVER
  return STATE_MACHINE_DONE;
#else
  ctx->state_function = csm_prep_init_commands;
#endif
  return STATE_MACHINE_CONTINUE;
}
```

**`csm_prep_init_commands` / `csm_send_one_init_command`：初始化命令队列。** 这两步把 `MYSQL_INIT_COMMAND` 逐条当普通查询执行，且**临时关闭自动重连**，避免重连把 init 命令重放两遍：

```cpp
static mysql_state_machine_status csm_prep_init_commands(
    mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;
  if (!mysql->options.init_commands) return STATE_MACHINE_DONE;

  ctx->saved_reconnect = mysql->reconnect;
  mysql->reconnect = false;          /* ★ init 期间禁止重连 */
  ctx->current_init_command = mysql->options.init_commands->begin();
  ctx->state_function = csm_send_one_init_command;
  return STATE_MACHINE_CONTINUE;
}

static mysql_state_machine_status csm_send_one_init_command(
    mysql_async_connect *ctx) {
  MYSQL *mysql = ctx->mysql;

  if (mysql_real_query(mysql, *ctx->current_init_command,
                       (ulong)strlen(*ctx->current_init_command)))
    return STATE_MACHINE_FAILED;

  /* ★ 多结果集必须消费完，否则下一条 init command 会 CR_COMMANDS_OUT_OF_SYNC */
  int status;
  do {
    if (mysql->fields) {
      MYSQL_RES *res;
      if (!(res = cli_use_result(mysql))) return STATE_MACHINE_FAILED;
      mysql_free_result(res);
    }
    if ((status = mysql_next_result(mysql)) > 0) return STATE_MACHINE_FAILED;
  } while (status == 0);

  ++ctx->current_init_command;
  if (ctx->current_init_command < mysql->options.init_commands->end())
    return STATE_MACHINE_CONTINUE;

  mysql->reconnect = ctx->saved_reconnect;
  return STATE_MACHINE_DONE;
}
```

#### 入口与能力位

`mysql_real_connect` 只做参数打包，真正的入口是 `mysql->methods->connect_method`（即 `cli_connect`）；`methods` 在 `mysql_init` 里被设为 `client_methods`：

```cpp
MYSQL *STDCALL mysql_real_connect(MYSQL *mysql, const char *host,
                                  const char *user, const char *passwd,
                                  const char *db, uint port,
                                  const char *unix_socket, ulong client_flag) {
  mysql_async_connect ctx;
  memset(&ctx, 0, sizeof(ctx));

  ctx.mysql = mysql;
  ctx.host = host;
  ctx.port = port;
  ctx.db = db;
  ctx.user = user;
  ENSURE_EXTENSIONS_PRESENT(&mysql->options);
  if (mysql->options.extension->client_auth_info[0].password)
    ctx.passwd = mysql->options.extension->client_auth_info[0].password;
  else
    ctx.passwd = passwd;
  ctx.unix_socket = unix_socket;
  if (0 != (client_flag & CLIENT_NO_SCHEMA)) {
    fprintf(stderr,
            "WARNING: CLIENT_NO_SCHEMA is deprecated and will be removed in a "
            "future version.\n");
  }
  mysql->options.client_flag |= client_flag;
  ctx.client_flag = mysql->options.client_flag;
  ctx.ssl_state = SSL_NONE;
  return (*mysql->methods->connect_method)(&ctx);   /* ★ 虚表入口 */
}
```

```cpp
/* mysql_init 里：注释明说"可在 mysql_real_connect 前覆盖，改签名会破坏 ABI" */
mysql->methods = &client_methods;

static MYSQL_METHODS client_methods = {
    cli_connect,                    /* connect_method */
    cli_read_query_result,          /* read_query_result */
    cli_advanced_command,           /* advanced_command */
    cli_read_rows,                  /* read_rows */
    cli_use_result,                 /* use_result */
    cli_fetch_row,                  /* fetch_row */
    cli_fetch_lengths,              /* fetch_lengths */
    cli_flush_use_result,           /* flush_use_result */
    cli_read_change_user_result,    /* read_change_user_result */
    cli_list_fields,                /* list_fields */
    cli_read_prepare_result,        /* read_prepare_result */
    cli_stmt_execute,               /* stmt_execute */
    cli_read_binary_rows,           /* read_binary_rows */
    cli_unbuffered_fetch,           /* unbuffered_fetch */
    ...
    cli_read_query_result_nonblocking,      /* read_query_result_nonblocking */
    cli_advanced_command_nonblocking,       /* advanced_command_nonblocking */
    ...
};
```

能力位的最终裁决在 `cli_calculate_client_flag`：先并上用户位与 `CLIENT_CAPABILITIES`，再按 db/SSL/多语句补位，最后**用服务端能力做掩码**；socket 连接且 ssl_mode ≤ PREFERRED 时强制去掉 `CLIENT_SSL`：

```cpp
static void cli_calculate_client_flag(MYSQL *mysql, const char *db,
                                      ulong client_flag) {
  mysql->client_flag = client_flag;
  mysql->client_flag |= mysql->options.client_flag;
  mysql->client_flag |= CLIENT_CAPABILITIES;

  if (mysql->client_flag & CLIENT_MULTI_STATEMENTS)
    mysql->client_flag |= CLIENT_MULTI_RESULTS;   /* 多语句必然多结果 */

  if (mysql->options.extension &&
      mysql->options.extension->ssl_mode != SSL_MODE_DISABLED)
    mysql->client_flag |= CLIENT_SSL;

  if (db)
    mysql->client_flag |= CLIENT_CONNECT_WITH_DB;
  else
    mysql->client_flag &= ~CLIENT_CONNECT_WITH_DB;

  /* ★ 去掉服务端不支持的位；~(...) 里的四项是"例外可保留"的掩码技巧 */
  mysql->client_flag = mysql->client_flag &
                       (~(CLIENT_COMPRESS | CLIENT_SSL | CLIENT_PROTOCOL_41 |
                          CLIENT_OPTIONAL_RESULTSET_METADATA) |
                        mysql->server_capabilities);

  /* ★ socket + 非强制 TLS：等同 localhost 安全，不让服务端白做 TLS 握手 */
  if (mysql->options.protocol == MYSQL_PROTOCOL_SOCKET &&
      mysql->options.extension &&
      mysql->options.extension->ssl_mode <= SSL_MODE_PREFERRED) {
    mysql->client_flag &= ~CLIENT_SSL;
    mysql->options.extension->ssl_mode = SSL_MODE_DISABLED;
  }
}
```

`CLIENT_CAPABILITIES` 宏本身包含 `CLIENT_LONG_PASSWORD | CLIENT_FOUND_ROWS | CLIENT_LONG_FLAG | CLIENT_TRANSACTIONS | CLIENT_PROTOCOL_41 | CLIENT_SECURE_CONNECTION | CLIENT_MULTI_RESULTS | CLIENT_PS_MULTI_RESULTS | CLIENT_PLUGIN_AUTH | CLIENT_CONNECT_ATTRS | CLIENT_SESSION_TRACK | CLIENT_DEPRECATE_EOF | CLIENT_QUERY_ATTRIBUTES`——这解释了为什么 8.0 客户端看到的结果集结尾是 `0xFE` 头的 OK 包，以及为什么 PREPARE 可以带查询属性。

### 网络：读写的四层下钻

#### 读：my_net_read 往下四层

```
my_net_read                    ← 关非阻塞、按 compress 分派
  → net_read_uncompressed_packet / net_read_compressed_packet   ← 拼多包 / 解压
    → net_read_packet           ← 读 4B(7B) 头 + payload
      → net_read_packet_header  ← 校验 sequence id
        → net_read_raw_loop     ← vio_read 循环直到读满
```

```cpp
ulong my_net_read(NET *net) {
  size_t len;
  /* ★ 同步读前强制切回阻塞模式：同一个 vio 可能被异步 API 置为非阻塞 */
  if (!vio_is_blocking(net->vio)) vio_set_blocking_flag(net->vio, true);

  if (net->compress)
    net_read_compressed_packet(net, len);
  else
    net_read_uncompressed_packet(net, len);

  return static_cast<ulong>(len);
}
```

`net_read_uncompressed_packet` 负责**多包拼接**：当单片长度为 `MAX_PACKET_LENGTH`（0xFFFFFF）时继续读下一片，直到出现短包；返回长度是 payload 总长（不含包头）：

```cpp
static void net_read_uncompressed_packet(NET *net, size_t &len) {
  size_t complen;
  assert(!net->compress);
  len = net_read_packet(net, &complen);
  if (len == MAX_PACKET_LENGTH) {
    /* ★ 第一片是"还有后续"，where_b 依次后移，最后再恢复 */
    ulong save_pos = net->where_b;
    size_t total_length = 0;
    do {
      net->where_b += len;
      total_length += len;
      len = net_read_packet(net, &complen);
    } while (len == MAX_PACKET_LENGTH);
    if (len != packet_error) len += total_length;
    net->where_b = save_pos;
  }
  net->read_pos = net->buff + net->where_b;
  if (len != packet_error)
    net->read_pos[len] = 0;   /* ★ 给 use_result 的就地切分兜底（见后文） */
}
```

`net_read_packet` 是"一个物理包"：先读头拿到 `pkt_len`，压缩时还从 7B 头里取未压缩长度 `complen`，必要时 `net_realloc` 扩缓冲，再读 payload：

```cpp
static size_t net_read_packet(NET *net, size_t *complen) {
  size_t pkt_len, pkt_data_len;

  *complen = 0;
  net->reading_or_writing = 1;
  net->compress_pkt_nr = net->pkt_nr;

  if (net_read_packet_header(net)) goto error;
  net->compress_pkt_nr = net->pkt_nr;

  if (net->compress) {
    /* ★ 压缩头的第 4~6 字节是未压缩长度，用于决定缓冲扩到多大 */
    *complen = uint3korr(&(net->buff[net->where_b + NET_HEADER_SIZE]));
  }

  pkt_len = uint3korr(net->buff + net->where_b);
  if (!pkt_len) goto end;      /* 0 长度即多包结束标记 */

  pkt_data_len = max(pkt_len, *complen) + net->where_b;
  if ((pkt_data_len >= net->max_packet) && net_realloc(net, pkt_data_len))
    goto error;

  if (net_read_raw_loop(net, pkt_len)) goto error;

end:
  if (net->error == NET_ERROR_SOCKET_NOT_WRITABLE)
    net->error = NET_ERROR_SOCKET_UNUSABLE;
  net->reading_or_writing = 0;
  return pkt_len;

error:
  if (net->error == NET_ERROR_SOCKET_NOT_WRITABLE)
    net->error = NET_ERROR_SOCKET_UNUSABLE;
  net->reading_or_writing = 0;
  return packet_error;         /* (size_t)-1 */
}
```

`net_read_packet_header` 的核心是 sequence id 校验。客户端有一处特殊容忍：`pkt_nr == 1` 时允许服务端在收到新命令前**抢先发错误包**（典型场景是 `wait_timeout` 到期），此时头仍然可读，但 socket 被标记为不可用：

```cpp
static bool net_read_packet_header(NET *net) {
  uchar pkt_nr;
  size_t count = NET_HEADER_SIZE;
  bool rc;

  if (net->compress) count += COMP_HEADER_SIZE;   /* ★ 压缩包是 7B 头 */
  rc = net_read_raw_loop(net, count);
  if (rc) return true;

  pkt_nr = net->buff[net->where_b + 3];

  /* ★ 序号必须与本地 pkt_nr 的低 8 位一致 */
  if (pkt_nr != (uchar)net->pkt_nr) {
#if !defined(MYSQL_SERVER)
    if (net->pkt_nr == 1) {
      /* ★ 服务端可能在我们发出新命令前就发了错误（如 wait_timeout）：
         把 socket 标成不可用，但仍允许调用方读出包内容 */
      net->error = NET_ERROR_SOCKET_UNUSABLE;
      net->last_errno = ER_NET_PACKETS_OUT_OF_ORDER;
      net->pkt_nr = pkt_nr + 1;
      return false;
    }
#endif
    return true;
  }
  net->pkt_nr++;
  return false;
}
```

最底层是 `net_read_raw_loop`：`vio_read` 返回 `-1` 时按 `net_should_retry`（EINTR/EAGAIN）重试，返回 0 视作 EOF；读完 `count` 才算成功，否则按"超时/读错误"分别置 `ER_NET_READ_INTERRUPTED` / `ER_NET_READ_ERROR`：

```cpp
static bool net_read_raw_loop(NET *net, size_t count) {
  bool eof = false;
  unsigned int retry_count = 0;
  uchar *buf = net->buff + net->where_b;

  while (count) {
    size_t recvcnt = vio_read(net->vio, buf, count);

    if (recvcnt == VIO_SOCKET_ERROR) {
      if (net_should_retry(net, &retry_count)) continue;  /* ★ 可恢复错误重试 */
      else break;
    } else if (!recvcnt) {
      eof = true;   /* ★ 对端关闭 */
      break;
    }

    count -= recvcnt;
    buf += recvcnt;
  }

  if (count) {
    if (!eof && vio_was_timeout(net->vio))
      net->last_errno = ER_NET_READ_INTERRUPTED;
    else
      net->last_errno = ER_NET_READ_ERROR;
    net->error = NET_ERROR_SOCKET_NOT_READABLE;
  }
  return count != 0;
}
```

#### 读包的协议层分类

`cli_safe_read` 只是一层薄封装，真正决定"这包是 ERR/OK/EOF/数据"的是 `cli_safe_read_with_ok_complete`。它是全库最关键的协议判定点：

```cpp
ulong cli_safe_read(MYSQL *mysql, bool *is_data_packet) {
  return cli_safe_read_with_ok(mysql, false, is_data_packet);
}

ulong cli_safe_read_with_ok(MYSQL *mysql, bool parse_ok, bool *is_data_packet) {
  NET *net = &mysql->net;
  ulong len = 0;
  if (is_data_packet) *is_data_packet = false;
  if (net->vio != nullptr) len = my_net_read(net);
  return cli_safe_read_with_ok_complete(mysql, parse_ok, is_data_packet, len);
}

ulong cli_safe_read_with_ok_complete(MYSQL *mysql, bool parse_ok,
                                     bool *is_data_packet, ulong len) {
  NET *net = &mysql->net;

  /* ★ 长度 0 或错误：连接已不可用，直接 end_server 并报 CR_SERVER_LOST */
  if (len == packet_error || len == 0) {
    end_server(mysql);
    set_mysql_error(mysql,
                    net->last_errno == ER_NET_PACKET_TOO_LARGE
                        ? CR_NET_PACKET_TOO_LARGE
                        : CR_SERVER_LOST,
                    unknown_sqlstate);
    return packet_error;
  }

  if (net->read_pos[0] == 255) {          /* 0xFF = ERR 包 */
    if (len > 3) {
      uchar *pos = net->read_pos + 1;
      net->last_errno = uint2korr(pos);
      pos += 2;
      len -= 2;
      if (protocol_41(mysql) && pos[0] == '#') {
        strmake(net->sqlstate, (char *)pos + 1, SQLSTATE_LENGTH);
        pos += SQLSTATE_LENGTH + 1;
      } else {
        my_stpcpy(net->sqlstate, unknown_sqlstate);
      }
      (void)strmake(net->last_error, (char *)pos,
                    std::min<ulong>(len, sizeof(net->last_error) - 1));
    } else
      set_mysql_error(mysql, CR_UNKNOWN_ERROR, unknown_sqlstate);
    /* ★ ERR 包不带 server_status：客户端无从知道是否还有后续结果集，
       协议上只能假设"出错即终止整个语句"，故无条件清 MORE_RESULTS 位 */
    mysql->server_status &= ~SERVER_MORE_RESULTS_EXISTS;
    return packet_error;
  } else {
    if (net->read_pos[0] == 0) {          /* 0x00 = OK 包 */
      if (parse_ok) {
        read_ok_ex(mysql, len);
        return len;
      }
    }
    if (is_data_packet) *is_data_packet = true;

    /* ★ DEPRECATE_EOF 下 0xFE 可能是 OK 包，也可能是 >16MB 的数据包：
       长度超过 MAX_PACKET_LENGTH 判为数据包，否则是 OK */
    if ((mysql->server_capabilities & CLIENT_DEPRECATE_EOF) &&
        (net->read_pos[0] == 254)) {
      if (len > MAX_PACKET_LENGTH) return len;
      if (is_data_packet) *is_data_packet = false;
      if (parse_ok) read_ok_ex(mysql, len);
      return len;
    }
    /* 老协议：0xFE 且长度 < 8 才是 EOF */
    if (!(mysql->server_capabilities & CLIENT_DEPRECATE_EOF) &&
        (net->read_pos[0] == 254) && (len < 8)) {
      if (is_data_packet) *is_data_packet = false;
    }
  }
  return len;
}
```

★ `is_data_packet` 这个出参是"0xFE 二义性"的解法：`0xFE` 既是 OK/EOF 的开头，也是**合法行数据**的开头（当某列长字符串的第一个字节恰好是 0xFE 时）。判定规则只有两条——`DEPRECATE_EOF` 下看长度是否超过 16MB，老协议下看长度是否小于 8。

#### 写：net_write_command 往下三层

```
net_write_command     ← 命令包组包（首字节放命令码），大包先切分
  → net_write_buff    ← 先填 NET 缓冲，满了就落到 net_write_packet
    → net_write_packet  ← 压缩（compress_packet）后交给底层
      → net_write_raw_loop ← vio_write 循环直到写完
  → net_flush         ← 刷残留缓冲 + 同步压缩包号
```

```cpp
bool net_write_command(NET *net, uchar command, const uchar *header,
                       size_t head_len, const uchar *packet, size_t len) {
  if (!vio_is_blocking(net->vio)) vio_set_blocking_flag(net->vio, true);

  size_t length = len + 1 + head_len;   /* ★ 1 byte for command */
  uchar buff[NET_HEADER_SIZE + 1];
  uint header_size = NET_HEADER_SIZE + 1;

  buff[4] = command;                    /* ★ 命令码放在首个包的 payload 第 0 字节 */

  if (length >= MAX_PACKET_LENGTH) {
    /* ★ 大包切分：首包要扣掉命令码与 header，后续包整 16MB */
    len = MAX_PACKET_LENGTH - 1 - head_len;
    do {
      int3store(buff, MAX_PACKET_LENGTH);
      buff[3] = (uchar)net->pkt_nr++;
      if (net_write_buff(net, buff, header_size) ||
          net_write_buff(net, header, head_len) ||
          net_write_buff(net, packet, len))
        return true;
      packet += len;
      length -= MAX_PACKET_LENGTH;
      len = MAX_PACKET_LENGTH;
      head_len = 0;
      header_size = NET_HEADER_SIZE;
    } while (length >= MAX_PACKET_LENGTH);
    len = length;
  }
  int3store(buff, static_cast<uint>(length));
  buff[3] = (uchar)net->pkt_nr++;
  bool rc = net_write_buff(net, buff, header_size) ||
            (head_len && net_write_buff(net, header, head_len)) ||
            net_write_buff(net, packet, len) || net_flush(net);
  return rc;
}
```

`net_write_buff` 的分支值得单独看：它先尽量填满 NET 缓冲；缓冲满时先把已缓冲部分 `net_write_packet` 刷出去；启用压缩时**单片不能超过 16MB**（压缩头的未压缩长度只有 3 字节），所以直接对大块调用 `net_write_packet`：

```cpp
static bool net_write_buff(NET *net, const uchar *packet, size_t len) {
  ulong left_length;
  /* ★ 压缩模式下可用空间被压到 16MB 以内，保证压缩头 3 字节装得下 */
  if (net->compress && net->max_packet > MAX_PACKET_LENGTH)
    left_length = (ulong)(MAX_PACKET_LENGTH - (net->write_pos - net->buff));
  else
    left_length = (ulong)(net->buff_end - net->write_pos);

  if (len > left_length) {
    if (net->write_pos != net->buff) {
      /* 填满剩余空间并刷出 */
      memcpy(net->write_pos, packet, left_length);
      if (net_write_packet(net, net->buff,
                           (size_t)(net->write_pos - net->buff) + left_length))
        return true;
      net->write_pos = net->buff;
      packet += left_length;
      len -= left_length;
    }
    if (net->compress) {
      left_length = MAX_PACKET_LENGTH;
      while (len > left_length) {
        if (net_write_packet(net, packet, left_length)) return true;
        packet += left_length;
        len -= left_length;
      }
    }
    if (len > net->max_packet) return net_write_packet(net, packet, len);
  }
  if (len > 0) memcpy(net->write_pos, packet, len);
  net->write_pos += len;
  return false;
}
```

```cpp
bool net_flush(NET *net) {
  bool error = false;
  if (net->buff != net->write_pos) {
    error = net_write_packet(net, net->buff,
                             (size_t)(net->write_pos - net->buff));
    net->write_pos = net->buff;
  }
  if (net->compress) net->pkt_nr = net->compress_pkt_nr;  /* ★ 压缩包号回写 */
  return error;
}
```

`net_write_raw_loop` 与读侧对称：`vio_write` 可重试则重试，写不完则置 `ER_NET_WRITE_INTERRUPTED` / `ER_NET_ERROR_ON_WRITE`；客户端只把 socket 标成"不可写"（可能还能读），服务端直接标成"不可用"：

```cpp
static bool net_write_raw_loop(NET *net, const uchar *buf, size_t count) {
  unsigned int retry_count = 0;
  while (count) {
    size_t sentcnt = vio_write(net->vio, buf, count);
    if (sentcnt == VIO_SOCKET_ERROR) {
      if (net_should_retry(net, &retry_count)) continue;
      else break;
    }
    count -= sentcnt;
    buf += sentcnt;
  }
  if (count) {
#ifdef MYSQL_SERVER
    net->error = NET_ERROR_SOCKET_UNUSABLE;
#else
    /* ★ 客户端：写失败不等于读失败，只禁止继续写 */
    net->error = NET_ERROR_SOCKET_NOT_WRITABLE;
#endif
    if (vio_was_timeout(net->vio))
      net->last_errno = ER_NET_WRITE_INTERRUPTED;
    else
      net->last_errno = ER_NET_ERROR_ON_WRITE;
  }
  return count != 0;
}
```

#### 客户端默认值

`my_net_local_init` 决定客户端 NET 的初始参数：`max_packet` 取 `MYSQL_OPT_NET_BUFFER_LENGTH`（默认 16KB），`max_packet_size` 取 `max(net_buffer_length, max_allowed_packet)`（默认 `max_allowed_packet` 1GB），读写超时 30s/60s，重试 1 次；**压缩默认关闭**，由 `mysql_init` 置 `connection_compressed=false`、`my_net_init` 置 `net->compress=false`：

```cpp
void my_net_local_init(NET *net) {
  ulong local_net_buffer_length = 0;
  ulong local_max_allowed_packet = 0;

  (void)mysql_get_option(nullptr, MYSQL_OPT_MAX_ALLOWED_PACKET,
                         &local_max_allowed_packet);
  (void)mysql_get_option(nullptr, MYSQL_OPT_NET_BUFFER_LENGTH,
                         &local_net_buffer_length);

  net->max_packet = (uint)local_net_buffer_length;
  my_net_set_read_timeout(net, CLIENT_NET_READ_TIMEOUT);
  my_net_set_write_timeout(net, CLIENT_NET_WRITE_TIMEOUT);
  my_net_set_retry_count(net, CLIENT_NET_RETRY_COUNT);
  net->max_packet_size =
      std::max(local_net_buffer_length, local_max_allowed_packet);
}
```

### 认证与客户端插件

#### 第二级状态机：run_plugin_auth

认证是独立于连接的另一级状态机，入口 `run_plugin_auth` 同样用"循环推进直到 FAILED/DONE"的骨架：

```cpp
int run_plugin_auth(MYSQL *mysql, char *data, uint data_len,
                    const char *data_plugin, const char *db) {
  mysql_state_machine_status status;
  mysql_async_auth ctx;
  reset_async_auth_data(ctx);

  ctx.mysql = mysql;
  ctx.data = data;                    /* 握手带来的 scramble */
  ctx.data_len = data_len;
  ctx.data_plugin = data_plugin;      /* 服务端默认插件名 */
  ctx.db = db;
  ctx.non_blocking = false;
  ctx.current_factor_index = 0;
  ctx.state_function = authsm_begin_plugin_auth;

  do {
    status = ctx.state_function(&ctx);
  } while (status != STATE_MACHINE_FAILED && status != STATE_MACHINE_DONE);

  return status == STATE_MACHINE_FAILED;
}
```

状态序列为：`authsm_begin_plugin_auth → authsm_run_first_authenticate_user → authsm_handle_first_authenticate_user → authsm_read_change_user_result → authsm_run_second_authenticate_user → authsm_handle_second_authenticate_user → authsm_init_multi_auth → authsm_do_multi_plugin_auth → authsm_handle_multi_auth_response → authsm_finish_auth`。后四个是 MFA（多因素认证）分支，单因素时直接跳到 `finish`。

#### 插件选择顺序（全篇最值得读的一段）

`authsm_begin_plugin_auth` 把"用哪个插件"拆成三层回退，且有一个反直觉的细节：**客户端可能比服务端更清楚用户是谁**，所以当两边插件名不一致时要丢弃服务端给的 scramble：

```cpp
static mysql_state_machine_status authsm_begin_plugin_auth(
    mysql_async_auth *ctx) {
  MYSQL *mysql = ctx->mysql;
  ctx->auth_plugin_name = nullptr;

  /* ① 服务端支持插件认证且握手带了插件名 */
  if (mysql->server_capabilities & CLIENT_PLUGIN_AUTH &&
      ctx->data_plugin != nullptr) {
    auth_plugin_t *client_plugin{nullptr};
    /* ★ 用户显式配置了 default_auth 且该插件能加载 → 优先用它
       （Kerberos 等需要客户端侧拿凭据的插件依赖这个覆盖） */
    if (mysql->options.extension && mysql->options.extension->default_auth &&
        (client_plugin = (auth_plugin_t *)mysql_client_find_plugin(
             mysql, mysql->options.extension->default_auth,
             MYSQL_CLIENT_AUTHENTICATION_PLUGIN))) {
      ctx->auth_plugin_name = mysql->options.extension->default_auth;
    } else {
      ctx->auth_plugin_name = ctx->data_plugin;   /* 否则听服务端的 */
    }

    /* ② 按名字加载；加载失败再回退 default_auth */
    if (!(ctx->auth_plugin = (auth_plugin_t *)mysql_client_find_plugin(
              mysql, ctx->auth_plugin_name,
              MYSQL_CLIENT_AUTHENTICATION_PLUGIN))) {
      if (mysql->options.extension && mysql->options.extension->default_auth) {
        ctx->auth_plugin_name = mysql->options.extension->default_auth;
        if (!(ctx->auth_plugin = (auth_plugin_t *)mysql_client_find_plugin(
                  mysql, ctx->auth_plugin_name,
                  MYSQL_CLIENT_AUTHENTICATION_PLUGIN)))
          return STATE_MACHINE_FAILED;
      }
    }
  }

  if (ctx->auth_plugin_name == nullptr || ctx->auth_plugin == nullptr) {
    auth_plugin_t *client_plugin{nullptr};
    if (mysql->options.extension && mysql->options.extension->default_auth &&
        (client_plugin = (auth_plugin_t *)mysql_client_find_plugin(
             mysql, mysql->options.extension->default_auth,
             MYSQL_CLIENT_AUTHENTICATION_PLUGIN))) {
      ctx->auth_plugin_name = mysql->options.extension->default_auth;
      ctx->auth_plugin = client_plugin;
    } else {
      /* ③ 最后兜底：新服务端用 caching_sha2，老服务端用 native */
      ctx->auth_plugin = (mysql->server_capabilities & CLIENT_PLUGIN_AUTH)
                             ? &caching_sha2_password_client_plugin
                             : &native_password_client_plugin;
      ctx->auth_plugin_name = ctx->auth_plugin->name;
    }
  }

  if (check_plugin_enabled(mysql, ctx)) return STATE_MACHINE_FAILED;

  /* ★ 插件名不一致 ⇒ 服务端的 scramble 是按别的算法生成的，必须丢弃 */
  if (ctx->data_plugin && strcmp(ctx->data_plugin, ctx->auth_plugin_name)) {
    ctx->data = nullptr;
    ctx->data_len = 0;
  }

  ctx->mpvio.mysql_change_user = ctx->data_plugin == nullptr;
  ctx->mpvio.cached_server_reply.pkt = (uchar *)ctx->data;
  ctx->mpvio.cached_server_reply.pkt_len = ctx->data_len;
  ctx->mpvio.cached_server_reply.pkt_received = (ctx->data_len != 0);
  /* ★ 插件通过这组回调读写包，协议细节对插件透明 */
  ctx->mpvio.read_packet = client_mpvio_read_packet;
  ctx->mpvio.write_packet = client_mpvio_write_packet;
  ctx->mpvio.read_packet_nonblocking = client_mpvio_read_packet_nonblocking;
  ctx->mpvio.write_packet_nonblocking = client_mpvio_write_packet_nonblocking;
  ctx->mpvio.info = client_mpvio_info;
  ctx->mpvio.mysql = mysql;
  ctx->mpvio.plugin = ctx->auth_plugin;
  ...
  ctx->state_function = authsm_run_first_authenticate_user;
  return STATE_MACHINE_CONTINUE;
}
```

真正调用插件只有一行——插件的 `authenticate_user` 通过 `mpvio` 收发，库不关心它内部是 SHA256 还是 SASL：

```cpp
static mysql_state_machine_status authsm_run_first_authenticate_user(
    mysql_async_auth *ctx) {
  MYSQL *mysql = ctx->mysql;
  MYSQL_TRACE(AUTH_PLUGIN, mysql, (ctx->auth_plugin->name));

  if (ctx->non_blocking && ctx->auth_plugin->authenticate_user_nonblocking) {
    net_async_status status = ctx->auth_plugin->authenticate_user_nonblocking(
        (struct MYSQL_PLUGIN_VIO *)&ctx->mpvio, mysql, &ctx->res);
    if (status == NET_ASYNC_NOT_READY) return STATE_MACHINE_WOULD_BLOCK;
  } else {
    ctx->res = ctx->auth_plugin->authenticate_user(
        (struct MYSQL_PLUGIN_VIO *)&ctx->mpvio, mysql);
  }
  ctx->state_function = authsm_handle_first_authenticate_user;
  return STATE_MACHINE_CONTINUE;
}
```

#### 插件查找与 dlopen

客户端插件没有服务端那套注册/锁表体系，只有按类型分桶的全局链表 `plugin_list[]` 与一把 `LOCK_load_client_plugin`。查找先链表、后动态加载：

```cpp
static struct st_mysql_client_plugin *find_plugin(const char *name, int type) {
  struct st_client_plugin_int *p;
  assert(initialized);
  assert(type >= 0 && type < MYSQL_CLIENT_MAX_PLUGINS);
  if (type < 0 || type >= MYSQL_CLIENT_MAX_PLUGINS) return nullptr;

  for (p = plugin_list[type]; p; p = p->next) {
    if (strcmp(p->plugin->name, name) == 0) return p->plugin;
  }
  return nullptr;
}

struct st_mysql_client_plugin *mysql_client_find_plugin(MYSQL *mysql,
                                                        const char *name,
                                                        int type) {
  struct st_mysql_client_plugin *p;
  ...
  if ((p = find_plugin(name, type))) return p;   /* ★ 已注册 */
  p = mysql_load_plugin(mysql, name, type, 0);   /* ★ 否则 dlopen */
  return p;
}
```

`mysql_load_plugin_v` 的要点是三条路径安全约束——不允许插件名带目录分隔符、名字必须 well-formed 且不超长、`plugin_dir + name` 不超 `FN_REFLEN`；然后 `dlopen` + `dlsym(plugin_declarations_sym)`，校验 type/name 一致后才 `add_plugin_withargs` 挂链表：

```cpp
struct st_mysql_client_plugin *mysql_load_plugin_v(MYSQL *mysql,
                                                   const char *name, int type,
                                                   int argc, va_list args) {
  const char *errmsg;
  char dlpath[FN_REFLEN + 1];
  void *sym, *dlhandle;
  struct st_mysql_client_plugin *plugin;
  const char *plugindir;
  ...
  mysql_mutex_lock(&LOCK_load_client_plugin);

  /* ★ 双重检查：加锁前可能已被别的线程加载 */
  if (type >= 0 && find_plugin(name, type)) {
    errmsg = "it is already loaded";
    goto err;
  }

  if (mysql->options.extension && mysql->options.extension->plugin_dir) {
    plugindir = mysql->options.extension->plugin_dir;
  } else {
    plugindir = getenv("LIBMYSQL_PLUGIN_DIR");
    if (!plugindir) plugindir = PLUGINDIR;
  }

  /* ★ 三条路径安全约束，防止 ../ 穿越与超长 */
  if ((my_strcspn(cs, name, name + len, FN_DIRSEP, strlen(FN_DIRSEP))) < len) {
    errmsg = "No paths allowed for shared library";
    goto err;
  }
  res = cs->cset->well_formed_len(cs, name, name + len, NAME_CHAR_LEN,
                                  &well_formed_error);
  if (well_formed_error || len != res) {
    errmsg = "Invalid plugin name";
    goto err;
  }
  if ((strlen(plugindir) + len + 1) >= FN_REFLEN) {
    errmsg = "Invalid path";
    goto err;
  }

  strxnmov(dlpath, sizeof(dlpath) - 1, plugindir, "/", name, SO_EXT, NullS);
  if (!(dlhandle = dlopen(dlpath, RTLD_NOW))) {
    errmsg = dlerror();
    goto err;
  }
  if (!(sym = dlsym(dlhandle, plugin_declarations_sym))) {
    errmsg = "not a plugin";
    dlclose(dlhandle);
    goto err;
  }
  plugin = (struct st_mysql_client_plugin *)sym;

  if (type >= 0 && type != plugin->type) {
    errmsg = "type mismatch";
    goto err;
  }
  if (strcmp(name, plugin->name)) {
    errmsg = "name mismatch";
    goto err;
  }
  plugin = add_plugin_withargs(mysql, plugin, dlhandle, argc, args);

  mysql_mutex_unlock(&LOCK_load_client_plugin);
  return plugin;

err:
  mysql_mutex_unlock(&LOCK_load_client_plugin);
  set_mysql_extended_error(mysql, CR_AUTH_PLUGIN_CANNOT_LOAD, unknown_sqlstate,
                           ER_CLIENT(CR_AUTH_PLUGIN_CANNOT_LOAD), name, errmsg);
  return nullptr;
}
```

### 压缩协议

#### 三条链路：配置 → 协商 → 生效

① **配置**：`MYSQL_OPT_COMPRESSION_ALGORITHMS` 把算法列表翻译成能力位；`zlib` 置 `CLIENT_COMPRESS`，`zstd` 置 `CLIENT_ZSTD_COMPRESSION_ALGORITHM`，`uncompressed` 把 `connection_compressed` 清掉：

```cpp
case MYSQL_OPT_COMPRESSION_ALGORITHMS: {
  std::string compress_option(static_cast<const char *>(arg));
  std::vector<std::string> list;
  parse_compression_algorithms_list(compress_option, list);
  ENSURE_EXTENSIONS_PRESENT(&mysql->options);
  mysql->options.extension->connection_compressed = true;
  mysql->options.client_flag &=
      ~(CLIENT_COMPRESS | CLIENT_ZSTD_COMPRESSION_ALGORITHM);
  mysql->options.compress = false;
  auto it = list.begin();
  unsigned int cnt = 0;
  while (it != list.end() && cnt < COMPRESSION_ALGORITHM_COUNT_MAX) {
    std::string value = *it;
    switch (get_compression_algorithm(value)) {
      case enum_compression_algorithm::MYSQL_ZLIB:
        mysql->options.client_flag |= CLIENT_COMPRESS;
        mysql->options.compress = true;
        break;
      case enum_compression_algorithm::MYSQL_ZSTD:
        mysql->options.client_flag |= CLIENT_ZSTD_COMPRESSION_ALGORITHM;
        mysql->options.compress = true;
        break;
      case enum_compression_algorithm::MYSQL_UNCOMPRESSED:
        mysql->options.extension->connection_compressed = false;
        break;
      ...
    }
    it++;
    cnt++;
  }
  ...
}
```

② **协商**：`send_client_reply_packet` 里按服务端能力裁掉不支持算法；若客户端强制压缩而两边无交集，报 `CR_COMPRESSION_WRONGLY_CONFIGURED`：

```cpp
/* Remove those compression capabilities that server does not support. */
if (!(mysql->server_capabilities & CLIENT_COMPRESS))
  mysql->client_flag &= ~CLIENT_COMPRESS;
if (!(mysql->server_capabilities & CLIENT_ZSTD_COMPRESSION_ALGORITHM))
  mysql->client_flag &= ~CLIENT_ZSTD_COMPRESSION_ALGORITHM;

if (!(mysql->client_flag & CLIENT_COMPRESS) &&
    !(mysql->client_flag & CLIENT_ZSTD_COMPRESSION_ALGORITHM) &&
    mysql->options.extension->connection_compressed) {
  set_mysql_error(mysql, CR_COMPRESSION_WRONGLY_CONFIGURED, unknown_sqlstate);
  return true;
}
```

③ **生效**：`csm_prep_select_database` 里 `net->compress = true` 并初始化压缩上下文。**认证完成之前一律不压缩**，所以第一个压缩报文是认证后的 `COM_INIT_DB` / init command / 用户首条命令。

#### 压缩包格式与压不小就发原样

`compress_packet` 负责组 7 字节压缩头：3 字节压缩后长度 + 1 字节压缩包序号 + 3 字节未压缩长度；**若压缩后反而更大，把 `compr_length` 置 0**，接收方据此跳过解压：

```cpp
static uchar *compress_packet(NET *net, const uchar *packet, size_t *length) {
  uchar *compr_packet;
  size_t compr_length = 0;
  const uint header_length = NET_HEADER_SIZE + COMP_HEADER_SIZE;

  compr_packet = (uchar *)my_malloc(key_memory_NET_compress_packet,
                                    *length + header_length, MYF(MY_WME));
  if (compr_packet == nullptr) return nullptr;

  memcpy(compr_packet + header_length, packet, *length);

  mysql_compress_context *compress_ctx = compress_context(net);

  /* ★ 压不小则 compr_length = 0，表示"本包未压缩" */
  if (my_compress(compress_ctx, compr_packet + header_length, length,
                  &compr_length)) {
    compr_length = 0;
  }

  int3store(&compr_packet[NET_HEADER_SIZE], static_cast<uint>(compr_length));
  int3store(compr_packet, static_cast<uint>(*length));   /* 压缩后总长 */
  compr_packet[3] = (uchar)(net->compress_pkt_nr++);     /* 压缩包序号 */
  *length += header_length;
  return compr_packet;
}
```

```cpp
bool my_compress(mysql_compress_context *comp_ctx, uchar *packet, size_t *len,
                 size_t *complen) {
  if (*len < MIN_COMPRESS_LENGTH) {
    *complen = 0;                     /* ★ 太短，压了也亏，直接不压 */
  } else {
    uchar *compbuf = my_compress_alloc(comp_ctx, packet, len, complen);
    if (!compbuf) return *complen ? 0 : 1;
    memcpy(packet, compbuf, *len);
    my_free(compbuf);
  }
  return 0;
}
```

`my_uncompress` 与之对称：`*complen == 0` 表示原样返回，否则按 zstd/zlib 解压。接收侧在 `net_read_compressed_packet` 里循环"解压 → 拼接"直到拿到完整逻辑包。

**压缩的收益与代价**：省带宽（尤其大结果集、文本协议），但每一包都要 `malloc + memcpy + 压缩`，CPU 与内存拷贝翻倍；`static` 局部状态（异步压缩读路径用 `static` 变量跨调用保存偏移）意味着**多连接并发读压缩包时会互相干扰**——这是该实现的一个已知局限，异步 + 压缩的组合要谨慎。

### 文本协议与两种结果集

#### 发命令前的状态检查

所有同步命令最终走 `cli_advanced_command`。它先做"命令序"检查，再组包，再按 `skip_check` 决定是否读首包；`COM_STMT_CLOSE`/`COM_STMT_SEND_LONG_DATA`/`COM_QUIT` 被归入"无回复"集合，发完即返回：

```cpp
static bool cli_advanced_command(MYSQL *mysql, enum enum_server_command command,
                                 const uchar *header, ulong header_length,
                                 const uchar *arg, ulong arg_length,
                                 bool skip_check, MYSQL_STMT *stmt) {
  bool result = true;
  NET *net = &mysql->net;

  /* ★ 上一条结果没读完 / 还有后续结果集 ⇒ 拒绝新命令 */
  if (mysql->status != MYSQL_STATUS_READY ||
      mysql->server_status & SERVER_MORE_RESULTS_EXISTS) {
    set_mysql_error(mysql, CR_COMMANDS_OUT_OF_SYNC, unknown_sqlstate);
    return true;
  }

  net_clear_error(net);
  mysql->info = nullptr;
  ...
  if (net_write_command(net, (uchar)command, header, header_length, arg,
                        arg_length)) {
    set_mysql_error(mysql, CR_SERVER_GONE_ERROR, unknown_sqlstate);
    goto end;
  }

  if (!skip_check) {
    result = ((mysql->packet_length = cli_safe_read_with_ok(mysql, true,
                                                            nullptr)) ==
              packet_error)
                 ? 1
                 : 0;
  }

end:
  switch (command) {
    /* ★ 这些命令服务端不回包，发完即可，连接状态保持原样 */
    case COM_STMT_SEND_LONG_DATA:
    case COM_STMT_CLOSE:
    case COM_REGISTER_SLAVE:
    case COM_QUIT:
      break;
    default:
      mysql->status = MYSQL_STATUS_READY;
  }
  return result;
}
```

★ 状态检查用的是 `MYSQL_STATUS_READY` 而不是锁：一个 `MYSQL` 句柄同时只允许一条在途命令，这是库对"句柄非线程安全"的唯一防线。

#### 读首包：OK 还是结果集

`cli_read_query_result` 只做三件事：读首包、判 `field_count`、读元数据。`field_count == 0` 即 OK 包；`NULL_LENGTH` 是 `LOAD DATA LOCAL INFILE` 的服务端索要文件请求：

```cpp
static bool cli_read_query_result(MYSQL *mysql) {
  uchar *pos;
  ulong field_count;
  ulong length;

  if ((length = cli_safe_read(mysql, nullptr)) == packet_error) return true;
  free_old_query(mysql);

get_info:
  pos = (uchar *)mysql->net.read_pos;
  if ((field_count = net_field_length(&pos)) == 0) {   /* ★ 0 列 ⇒ OK */
    read_ok_ex(mysql, length);
    return false;
  }
#ifndef MYSQL_SERVER
  if (field_count == NULL_LENGTH) {   /* ★ LOAD DATA LOCAL INFILE 请求 */
    int error;
    error = handle_local_infile(mysql, (char *)pos);
    /* 服务端在文件传完后还会发一个结果包，回到 get_info 再判一次 */
    if ((length = cli_safe_read(mysql, nullptr)) == packet_error || error)
      return true;
    goto get_info;
  }
#endif
  if (!(mysql->server_status & SERVER_STATUS_AUTOCOMMIT))
    mysql->server_status |= SERVER_STATUS_IN_TRANS;

  if (read_com_query_metadata(mysql, pos, field_count)) return true;

  mysql->status = MYSQL_STATUS_GET_RESULT;   /* ★ 元数据已读、行未读 */
  mysql->field_count = (uint)field_count;
  return false;
}
```

`read_com_query_metadata` 先看 `CLIENT_OPTIONAL_RESULTSET_METADATA` 协商出的 `resultset_metadata` 标志：`FULL` 才读列定义，`NONE` 直接跳过（服务端省略元数据的优化）：

```cpp
static int read_com_query_metadata(MYSQL *mysql, uchar *pos,
                                   ulong field_count) {
  if (mysql->client_flag & CLIENT_OPTIONAL_RESULTSET_METADATA) {
    mysql->resultset_metadata = static_cast<enum enum_resultset_metadata>(*pos);
  } else {
    mysql->resultset_metadata = RESULTSET_METADATA_FULL;
  }

  switch (mysql->resultset_metadata) {
    case RESULTSET_METADATA_FULL:
      if (!(mysql->fields = cli_read_metadata(mysql, field_count,
                                              protocol_41(mysql) ? 7 : 5))) {
        mysql->field_alloc->Clear();
        return 1;
      }
      break;
    case RESULTSET_METADATA_NONE:
      mysql->fields = nullptr;
      break;
    default:
      mysql->fields = nullptr;
      return 1;
  }
  return 0;
}
```

#### 列元数据：一次读一行、再 unpack

`cli_read_metadata_ex` 的写法很"取巧"：把每个列定义当成一行数据用 `read_one_row` 读进来，再交给 `unpack_field` 切分。这样列定义与普通文本行共用同一套"长度前缀 + 字符串"解析代码：

```cpp
MYSQL_FIELD *cli_read_metadata_ex(MYSQL *mysql, MEM_ROOT *alloc,
                                  ulong field_count, unsigned int field) {
  ulong *len;
  uint f;
  uchar *pos;
  MYSQL_FIELD *fields, *result;
  MYSQL_ROWS data;
  NET *net = &mysql->net;
  size_t size;

  len = (ulong *)alloc->Alloc(sizeof(ulong) * field);
  if (!len) { ... }

  size = sizeof(MYSQL_FIELD) * field_count;
  if (field_count != (size / sizeof(MYSQL_FIELD))) { ... }  /* 溢出保护 */

  fields = result = (MYSQL_FIELD *)alloc->Alloc(size);
  if (!result) { ... }
  memset(fields, 0, sizeof(MYSQL_FIELD) * field_count);

  data.data = (MYSQL_ROW)alloc->Alloc(sizeof(char *) * (field + 1));
  memset(data.data, 0, sizeof(char *) * (field + 1));

  /* ★ 每列定义当一行读，再 unpack */
  for (f = 0; f < field_count; ++f) {
    if (read_one_row(mysql, field, data.data, len) == -1) return nullptr;
    if (unpack_field(mysql, alloc, false, mysql->server_capabilities, &data,
                     fields++))
      return nullptr;
  }
  /* 老协议还有独立的 EOF 包 */
  if (!(mysql->server_capabilities & CLIENT_DEPRECATE_EOF)) {
    if (packet_error == cli_safe_read(mysql, nullptr)) return nullptr;
    pos = net->read_pos;
    if (*pos == 254) {
      mysql->warning_count = uint2korr(pos + 1);
      mysql->server_status = uint2korr(pos + 3);
    }
  }
  return result;
}
```

`unpack_field` 解 7 段变长（catalog/db/table/org_table/name/org_name）+ 12 字节定长尾巴；字符串全部 `strmake_root` 拷进传入的 `MEM_ROOT`，保证 `mysql_fetch_field` 的指针在下一次查询前有效：

```cpp
static int unpack_field(MYSQL *mysql, MEM_ROOT *alloc, bool default_value,
                        uint server_capabilities, MYSQL_ROWS *row,
                        MYSQL_FIELD *field) {
  ulong lengths[9];
  memset(field, 0, sizeof(MYSQL_FIELD));

  if (server_capabilities & CLIENT_PROTOCOL_41) {
    uchar *pos;
    cli_fetch_lengths(&lengths[0], row->data, default_value ? 8 : 7);
    field->catalog = strmake_root(alloc, (char *)row->data[0], lengths[0]);
    field->db      = strmake_root(alloc, (char *)row->data[1], lengths[1]);
    field->table   = strmake_root(alloc, (char *)row->data[2], lengths[2]);
    field->org_table = strmake_root(alloc, (char *)row->data[3], lengths[3]);
    field->name    = strmake_root(alloc, (char *)row->data[4], lengths[4]);
    field->org_name = strmake_root(alloc, (char *)row->data[5], lengths[5]);
    ...
    if (lengths[6] != 12) {   /* ★ 定长尾巴必须是 12 字节，否则判包损坏 */
      set_mysql_error(mysql, CR_MALFORMED_PACKET, unknown_sqlstate);
      return 1;
    }
    pos = (uchar *)row->data[6];
    field->charsetnr = uint2korr(pos);
    field->length = (uint)uint4korr(pos + 2);
    field->type = (enum enum_field_types)pos[6];
    field->flags = uint2korr(pos + 7);
    field->decimals = (uint)pos[9];
    if (IS_NUM(field->type)) field->flags |= NUM_FLAG;
    ...
  }
  return 0;
}
```

#### store：一次性读完

`mysql_store_result` 先把状态置回 `READY`（"服务端已就绪"是协议事实，不是本地状态），再分配 `MYSQL_RES + lengths[]` 同块内存，然后交给 `cli_read_rows`：

```cpp
MYSQL_RES *STDCALL mysql_store_result(MYSQL *mysql) {
  MYSQL_RES *result;

  /* ★ field_count == 0：语句本来就没有结果集（如 CALL 的空结果） */
  if (!mysql->field_count) return nullptr;
  if (mysql->status != MYSQL_STATUS_GET_RESULT) {
    set_mysql_error(mysql, CR_COMMANDS_OUT_OF_SYNC, unknown_sqlstate);
    return nullptr;
  }
  mysql->status = MYSQL_STATUS_READY;

  /* ★ 一次分配 MYSQL_RES + field_count 个 ulong，减少碎片 */
  if (!(result = (MYSQL_RES *)my_malloc(
            key_memory_MYSQL_RES,
            (uint)(sizeof(MYSQL_RES) + sizeof(ulong) * mysql->field_count),
            MYF(MY_WME | MY_ZEROFILL)))) { ... }

  if (!(result->field_alloc = (MEM_ROOT *)my_malloc(
            key_memory_MYSQL, sizeof(MEM_ROOT), MYF(MY_WME | MY_ZEROFILL)))) {
    my_free(result);
    return nullptr;
  }
  result->methods = mysql->methods;
  result->eof = true;                     /* ★ buffered 标记 */
  result->lengths = (ulong *)(result + 1);

  if (!(result->data = (*mysql->methods->read_rows)(
            mysql, mysql->fields, mysql->field_count))) {
    my_free(result->field_alloc);
    my_free(result);
    return nullptr;
  }

  mysql->affected_rows = result->row_count = result->data->rows;
  result->data_cursor = result->data->data;
  result->fields = mysql->fields;
  *result->field_alloc = std::move(*mysql->field_alloc);
  result->field_count = mysql->field_count;
  result->metadata = mysql->resultset_metadata;

  mysql->fields = nullptr;   /* ★ 元数据所有权移交 result */
  mysql->unbuffered_fetch_owner = nullptr;
  return result;
}
```

`cli_read_rows` 是 store 的主体：每行一次 `Alloc(MYSQL_ROWS) + Alloc(char*[] + pkt_len)`，**行数据与指针数组同块**，然后把每列的结束符写 `\0`，顺手更新 `mysql_fields[field].max_length`：

```cpp
MYSQL_DATA *cli_read_rows(MYSQL *mysql, MYSQL_FIELD *mysql_fields,
                          unsigned int fields) {
  ulong pkt_len;
  ...
  bool is_data_packet;

  if ((pkt_len = cli_safe_read(mysql, &is_data_packet)) == packet_error)
    return nullptr;
  if (pkt_len == 0) return nullptr;

  result = (MYSQL_DATA *)my_malloc(key_memory_MYSQL_DATA, sizeof(MYSQL_DATA),
                                   MYF(MY_WME | MY_ZEROFILL));
  result->alloc = (MEM_ROOT *)my_malloc(key_memory_MYSQL_DATA,
                                        sizeof(MEM_ROOT), MYF(MY_WME));
  ::new ((void *)result->alloc) MEM_ROOT(PSI_NOT_INSTRUMENTED, 8192);

  prev_ptr = &result->data;
  result->rows = 0;
  result->fields = fields;

  /* ★ 循环条件依赖 "0x00 开头或 is_data_packet"：
     0x00 可能是行首的空串长度，00 也是 OK 包开头，靠 is_data_packet 区分 */
  while (*(cp = net->read_pos) == 0 || is_data_packet) {
    ulong packet_left = pkt_len;
    result->rows++;

    /* ★ 一行 = MYSQL_ROWS 节点 + (fields+1) 个 char* + 行数据，全部同块 */
    if (!(cur = (MYSQL_ROWS *)result->alloc->Alloc(sizeof(MYSQL_ROWS))) ||
        !(cur->data = ((MYSQL_ROW)result->alloc->Alloc(
              (fields + 1) * sizeof(char *) + pkt_len)))) {
      free_rows(result);
      return nullptr;
    }
    *prev_ptr = cur;
    prev_ptr = &cur->next;

    to = (char *)(cur->data + fields + 1);
    end_to = to + pkt_len - 1;
    for (field = 0; field < fields; field++) {
      uint length_len = 0;
      if (packet_left < 1 ||
          packet_left < (length_len = net_field_length_size(cp))) {
        free_rows(result);
        set_mysql_error(mysql, CR_MALFORMED_PACKET, unknown_sqlstate);
        return nullptr;
      }
      if ((len = (ulong)net_field_length(&cp)) == NULL_LENGTH) {
        cur->data[field] = nullptr;      /* ★ NULL 列不占数据区 */
        packet_left -= length_len;
      } else {
        cur->data[field] = to;
        if (to > end_to || len > (ulong)(end_to - to)) {   /* 边界校验 */
          free_rows(result);
          set_mysql_error(mysql, CR_MALFORMED_PACKET, unknown_sqlstate);
          return nullptr;
        }
        memcpy(to, (char *)cp, len);
        to[len] = 0;
        to += len + 1;
        cp += len;
        packet_left -= len + length_len;
        if (mysql_fields) {
          if (mysql_fields[field].max_length < len)
            mysql_fields[field].max_length = len;   /* ★ 只对 store 精确 */
        }
      }
    }
    cur->data[field] = to;               /* 末列哨兵指针 */

    if ((pkt_len = cli_safe_read(mysql, &is_data_packet)) == packet_error) {
      free_rows(result);
      return nullptr;
    }
  }
  *prev_ptr = nullptr;

  /* ★ 结果集收尾：DEPRECATE_EOF 下是 OK 包，否则是传统 EOF */
  if (pkt_len > 1) {
    if (mysql->server_capabilities & CLIENT_DEPRECATE_EOF && !is_data_packet)
      read_ok_ex(mysql, pkt_len);
    else {
      mysql->warning_count = uint2korr(cp + 1);
      mysql->server_status = uint2korr(cp + 3);
    }
  }
  return result;
}
```

#### use：游标即网络位置

`use_result` 只建游标，一行不读；它的 `row` 数组是**复用缓冲**，每次 `mysql_fetch_row` 覆盖：

```cpp
MYSQL_RES *use_result(MYSQL *mysql) {
  MYSQL_RES *result;

  if (!mysql->field_count) return nullptr;
  if (mysql->status != MYSQL_STATUS_GET_RESULT) {
    set_mysql_error(mysql, CR_COMMANDS_OUT_OF_SYNC, unknown_sqlstate);
    return nullptr;
  }
  if (!(result = (MYSQL_RES *)my_malloc(
            key_memory_MYSQL_RES,
            sizeof(*result) + sizeof(ulong) * mysql->field_count,
            MYF(MY_WME | MY_ZEROFILL))))
    return nullptr;

  result->lengths = (ulong *)(result + 1);
  result->methods = mysql->methods;
  /* ★ 只有一组 char* 指针，行数据直接指向 NET 缓冲 */
  if (!(result->row = (MYSQL_ROW)my_malloc(
            key_memory_MYSQL_ROW,
            sizeof(result->row[0]) * (mysql->field_count + 1), MYF(MY_WME)))) {
    my_free(result);
    return nullptr;
  }
  ...
  result->fields = mysql->fields;
  *result->field_alloc = std::move(*mysql->field_alloc);
  result->field_count = mysql->field_count;
  result->handle = mysql;
  result->current_row = nullptr;

  mysql->fields = nullptr;
  mysql->status = MYSQL_STATUS_USE_RESULT;   /* ★ 连接被占用直到读完 */
  mysql->unbuffered_fetch_owner = &result->unbuffered_fetch_cancelled;
  return result;
}
```

`cli_fetch_row` 是两种模式的统一入口：`res->data` 非空走链表游标（store），否则走网络（use）；读到最后一行后把 `mysql->status` 恢复成 `READY`：

```cpp
MYSQL_ROW cli_fetch_row(MYSQL_RES *res) {
  if (!res->data) {                          /* ★ use 模式 */
    if (!res->eof) {
      MYSQL *mysql = res->handle;
      if (mysql->status != MYSQL_STATUS_USE_RESULT) {
        set_mysql_error(mysql,
                        res->unbuffered_fetch_cancelled
                            ? CR_FETCH_CANCELED
                            : CR_COMMANDS_OUT_OF_SYNC,
                        unknown_sqlstate);
      } else if (!(read_one_row(mysql, res->field_count, res->row,
                                res->lengths))) {
        res->row_count++;
        return res->current_row = res->row;
      }
      res->eof = true;
      mysql->status = MYSQL_STATUS_READY;    /* ★ 读完了，连接归还 */
      if (mysql->unbuffered_fetch_owner == &res->unbuffered_fetch_cancelled)
        mysql->unbuffered_fetch_owner = nullptr;
      res->handle = nullptr;                 /* ★ 不留给 mysql_free_result 关 */
    }
    return (MYSQL_ROW) nullptr;
  }
  {                                          /* ★ store 模式：链表游标 */
    MYSQL_ROW tmp;
    if (!res->data_cursor) return res->current_row = (MYSQL_ROW) nullptr;
    tmp = res->data_cursor->data;
    res->data_cursor = res->data_cursor->next;
    return res->current_row = tmp;
  }
}
```

#### 流式读行：就地切分

`read_one_row_complete` 是零拷贝的关键：`row[field]` 直接指向 NET 读缓冲，把**上一列的结束位置**写 `\0`（不是当前列），这样每列都被前一个 `\0` 与自己的 `\0` 夹住：

```cpp
static int read_one_row_complete(MYSQL *mysql, ulong pkt_len,
                                 bool is_data_packet, uint fields,
                                 MYSQL_ROW row, ulong *lengths) {
  uint field;
  ulong len;
  uchar *pos, *prev_pos, *end_pos;
  NET *net = &mysql->net;

  /* ★ 非数据包 ⇒ 结果集结束；0xFE 的两种含义在这里再判一次 */
  if (net->read_pos[0] != 0x00 && !is_data_packet) {
    if (pkt_len > 1) {
      if (mysql->server_capabilities & CLIENT_DEPRECATE_EOF)
        read_ok_ex(mysql, pkt_len);
      else {
        mysql->warning_count = uint2korr(net->read_pos + 1);
        mysql->server_status = uint2korr(net->read_pos + 3);
      }
    }
    return 1;
  }

  prev_pos = nullptr;      /* ★ 允许写 packet[-1]：首个字段前没有前导 \0 */
  pos = net->read_pos;
  end_pos = pos + pkt_len;
  for (field = 0; field < fields; field++) {
    if (pos >= end_pos) {
      set_mysql_error(mysql, CR_MALFORMED_PACKET, unknown_sqlstate);
      return -1;
    }
    len = (ulong)net_field_length_checked(&pos, (ulong)(end_pos - pos));

    if (len == NULL_LENGTH) {
      row[field] = nullptr;
      *lengths++ = 0;
    } else {
      row[field] = (char *)pos;     /* ★ 指向包内，零拷贝 */
      pos += len;
      *lengths++ = len;
    }
    /* ★ 把上一列的"最后一个字节之后"改成 \0，从而终结上一列字符串 */
    if (prev_pos) *prev_pos = 0;
    prev_pos = pos;
  }
  row[field] = (char *)prev_pos + 1;   /* 末列哨兵 */
  if (prev_pos < end_pos) *prev_pos = 0;
  return 0;
}
```

这解释了 `mysql_fetch_lengths` 的实现差异：store 模式用相邻指针差反推长度（`cli_fetch_lengths`），use 模式直接返回填好的 `res->lengths`：

```cpp
static void cli_fetch_lengths(ulong *to, MYSQL_ROW column,
                              unsigned int field_count) {
  ulong *prev_length;
  char *start = nullptr;
  MYSQL_ROW end;

  prev_length = nullptr;
  for (end = column + field_count + 1; column != end; column++, to++) {
    if (!*column) {
      *to = 0;                   /* NULL */
      continue;
    }
    if (start)                   /* ★ 上一列的长度 = 当前起点 - 上一列起点 - 1 */
      *prev_length = (ulong)(*column - start - 1);
    start = *column;
    prev_length = to;
  }
}
```

#### 释放与定位

`mysql_free_result` 对 use 模式要先把剩余行 flush 掉再归还连接；store 模式直接 `free_rows`（`MEM_ROOT` 整体 Clear）：

```cpp
void STDCALL mysql_free_result(MYSQL_RES *result) {
  if (result) {
    MYSQL *mysql = result->handle;
    if (mysql) {
      if (mysql->unbuffered_fetch_owner == &result->unbuffered_fetch_cancelled)
        mysql->unbuffered_fetch_owner = nullptr;
      if (mysql->status == MYSQL_STATUS_USE_RESULT) {
        (*mysql->methods->flush_use_result)(mysql, false);   /* ★ 丢弃剩余行 */
        mysql->status = MYSQL_STATUS_READY;
        if (mysql->unbuffered_fetch_owner)
          *mysql->unbuffered_fetch_owner = true;
      }
    }
    free_rows(result->data);
    if (result->field_alloc) {
      result->field_alloc->Clear();
      my_free(result->field_alloc);
      result->field_alloc = nullptr;
    }
    my_free(result->row);
    my_free(result);
  }
}
```

`mysql_data_seek` 是 store 专属的 O(N) 链表遍历（use 模式无此能力）：

```cpp
void STDCALL mysql_data_seek(MYSQL_RES *result, uint64_t row) {
  MYSQL_ROWS *tmp = nullptr;
  if (result->data)
    for (tmp = result->data->data; row-- && tmp; tmp = tmp->next)
      ;
  result->current_row = nullptr;
  result->data_cursor = tmp;
}
```

### 二进制协议

#### prepare：读 OK、丢弃参数元数据

`stmt_command` 是宏而非函数——它把 `advanced_command` 的 `skip_check` 固定为 1（PREPARE 自己要读结果），并带上 `stmt`：

```cpp
#define stmt_command(mysql, command, arg, length, stmt)                      \
  ((mysql)->methods                                                          \
       ? (*(mysql)->methods->advanced_command)(mysql, command, 0, 0, arg,    \
                                               length, 1, stmt)              \
       : (set_mysql_error(mysql, CR_COMMANDS_OUT_OF_SYNC, unknown_sqlstate), \
          1))
```

`cli_read_prepare_result` 解析 `stmt_id / field_count / param_count`，然后**读掉参数元数据并立刻释放**——这是"客户端不保存参数类型、每次执行自己声明"的根源：

```cpp
bool cli_read_prepare_result(MYSQL *mysql, MYSQL_STMT *stmt) {
  uchar *pos;
  uint field_count, param_count;
  ulong packet_length;

  free_old_query(mysql);

  if ((packet_length = cli_safe_read(mysql, nullptr)) == packet_error)
    return true;
  mysql->warning_count = 0;

  pos = (uchar *)mysql->net.read_pos;
  stmt->stmt_id = uint4korr(pos + 1);
  pos += 5;
  field_count = uint2korr(pos);        /* 结果列数 */
  pos += 2;
  param_count = uint2korr(pos);        /* 占位符数 */
  pos += 2;

  if (packet_length >= 12) {
    mysql->warning_count = uint2korr(pos + 1);
    if (mysql->client_flag & CLIENT_OPTIONAL_RESULTSET_METADATA)
      mysql->resultset_metadata =
          static_cast<enum enum_resultset_metadata>(*(pos + 3));
  }

  /* ★ 参数元数据：读进来后直接 Clear，注释写 "we don't support it yet" */
  if (param_count != 0 &&
      mysql->resultset_metadata == RESULTSET_METADATA_FULL) {
    if (!(cli_read_metadata(mysql, param_count, 7))) return true;
    mysql->field_alloc->Clear();
  }

  if (field_count != 0) {
    if (!(mysql->server_status & SERVER_STATUS_AUTOCOMMIT))
      mysql->server_status |= SERVER_STATUS_IN_TRANS;
    if (mysql->resultset_metadata == RESULTSET_METADATA_FULL) {
      /* ★ 结果列元数据保存在 stmt->mem_root，跟语句同生命周期 */
      if (!(stmt->fields =
                cli_read_metadata_ex(mysql, stmt->mem_root, field_count, 7)))
        return true;
    }
  }

  stmt->field_count = field_count;
  stmt->param_count = (ulong)param_count;
  return false;
}
```

`mysql_stmt_prepare` 在此基础上做两件额外的事：**二次 prepare 时先关旧语句**（`COM_STMT_CLOSE`），以及分配"参数绑定 + 结果绑定"共享的 `MYSQL_BIND` 数组：

```cpp
int STDCALL mysql_stmt_prepare(MYSQL_STMT *stmt, const char *query,
                               ulong length) {
  MYSQL *mysql = stmt->mysql;
  if (!mysql) { set_stmt_error(stmt, CR_SERVER_LOST, unknown_sqlstate); return 1; }

  stmt->last_errno = 0;
  stmt->last_error[0] = '\0';

  if ((int)stmt->state > (int)MYSQL_STMT_INIT_DONE) {
    /* ★ 第二次 prepare：先释放本地资源，再关服务端旧语句 */
    uchar buff[MYSQL_STMT_HEADER];
    if (reset_stmt_handle(stmt, RESET_LONG_DATA | RESET_STORE_RESULT)) return 1;
    stmt->bind_param_done = false;
    stmt->bind_result_done = false;
    stmt->param_count = stmt->field_count = 0;
    stmt->mem_root->ClearForReuse();
    stmt->extension->fields_mem_root.Clear();

    int4store(buff, stmt->stmt_id);
    stmt->state = MYSQL_STMT_INIT_DONE;
    if (stmt_command(mysql, COM_STMT_CLOSE, buff, 4, stmt)) {
      set_stmt_errmsg(stmt, &mysql->net);
      return 1;
    }
  }

  if (stmt_command(mysql, COM_STMT_PREPARE, (const uchar *)query, length,
                   stmt)) {
    set_stmt_errmsg(stmt, &mysql->net);
    return 1;
  }

  if ((*mysql->methods->read_prepare_result)(mysql, stmt)) {
    set_stmt_errmsg(stmt, &mysql->net);
    return 1;
  }

  /* ★ 输入/输出绑定共享一块数组：前 param_count 个是参数，后面是结果 */
  if (!(stmt->params = (MYSQL_BIND *)stmt->mem_root->Alloc(
            sizeof(MYSQL_BIND) * (stmt->param_count + stmt->field_count)))) {
    set_stmt_error(stmt, CR_OUT_OF_MEMORY, unknown_sqlstate);
    return 1;
  }
  stmt->bind = stmt->params + stmt->param_count;
  stmt->state = MYSQL_STMT_PREPARE_DONE;
  return 0;
}
```

#### bind：五元组与编码器选择

`mysql_stmt_bind_param` 只做 `memcpy` + 逐参数 `fix_param_bind`，最后置 `send_types_to_server = true`（下次执行要重发类型数组）：

```cpp
bool STDCALL mysql_stmt_bind_param(MYSQL_STMT *stmt, MYSQL_BIND *my_bind) {
  uint count = 0;
  MYSQL_BIND *param, *end;

  if (!stmt->param_count) {
    if ((int)stmt->state < (int)MYSQL_STMT_PREPARE_DONE) {
      set_stmt_error(stmt, CR_NO_PREPARE_STMT, unknown_sqlstate);
      return true;
    }
    return false;
  }

  memcpy((char *)stmt->params, (char *)my_bind,
         sizeof(MYSQL_BIND) * stmt->param_count);

  for (param = stmt->params, end = param + stmt->param_count; param < end;
       param++) {
    if (fix_param_bind(param, count++)) {
      my_stpcpy(stmt->sqlstate, unknown_sqlstate);
      sprintf(stmt->last_error,
              ER_CLIENT(stmt->last_errno = CR_UNSUPPORTED_PARAM_TYPE),
              param->buffer_type, count);
      return true;
    }
  }
  stmt->send_types_to_server = true;   /* ★ 类型数组要重发 */
  stmt->bind_param_done = true;
  return false;
}
```

`fix_param_bind` 是全篇最直白的"类型 → 编码器"映射表，且顺手把 `length` 指到固定长度或 `buffer_length`：

```cpp
bool fix_param_bind(MYSQL_BIND *param, uint idx) {
  param->long_data_used = false;
  param->param_number = idx;

  /* ★ 用户没给 is_null 指针 ⇒ 值永远非 NULL，挂一个常量 false */
  if (!param->is_null) param->is_null = &int_is_null_false;

  switch (param->buffer_type) {
    case MYSQL_TYPE_NULL:
      param->is_null = &int_is_null_true;
      break;
    case MYSQL_TYPE_TINY:
      param->length = &param->buffer_length;
      param->buffer_length = 1;
      param->store_param_func = store_param_tinyint;
      break;
    case MYSQL_TYPE_SHORT:
      param->length = &param->buffer_length;
      param->buffer_length = 2;
      param->store_param_func = store_param_short;
      break;
    case MYSQL_TYPE_LONG:
      param->length = &param->buffer_length;
      param->buffer_length = 4;
      param->store_param_func = store_param_int32;
      break;
    case MYSQL_TYPE_LONGLONG:
      param->length = &param->buffer_length;
      param->buffer_length = 8;
      param->store_param_func = store_param_int64;
      break;
    case MYSQL_TYPE_FLOAT:
      param->length = &param->buffer_length;
      param->buffer_length = 4;
      param->store_param_func = store_param_float;
      break;
    case MYSQL_TYPE_DOUBLE:
      param->length = &param->buffer_length;
      param->buffer_length = 8;
      param->store_param_func = store_param_double;
      break;
    case MYSQL_TYPE_TIME:
      param->store_param_func = store_param_time;
      param->buffer_length = MAX_TIME_REP_LENGTH;
      break;
    case MYSQL_TYPE_DATE:
      param->store_param_func = store_param_date;
      param->buffer_length = MAX_DATE_REP_LENGTH;
      break;
    case MYSQL_TYPE_DATETIME:
    case MYSQL_TYPE_TIMESTAMP:
      param->store_param_func = store_param_datetime;
      param->buffer_length = MAX_DATETIME_REP_LENGTH;
      break;
    case MYSQL_TYPE_TINY_BLOB:
    case MYSQL_TYPE_MEDIUM_BLOB:
    case MYSQL_TYPE_LONG_BLOB:
    case MYSQL_TYPE_BLOB:
    case MYSQL_TYPE_VARCHAR:
    case MYSQL_TYPE_VAR_STRING:
    case MYSQL_TYPE_STRING:
    case MYSQL_TYPE_DECIMAL:
    case MYSQL_TYPE_NEWDECIMAL:
    case MYSQL_TYPE_JSON:
      param->store_param_func = store_param_str;   /* 变长：用户必须给 length */
      break;
    default:
      return true;                                 /* 不支持的类型 */
  }
  if (!param->length) param->length = &param->buffer_length;
  return false;
}
```

#### execute：NULL bitmap + 类型数组 + 值

组包顺序是协议硬约束，`mysql_int_serialize_param_data` 依次写：NULL bitmap → `send_types_to_server` 标志 → 类型数组（可选）→ 各参数值。

```cpp
bool mysql_int_serialize_param_data(
    NET *net, unsigned int param_count, MYSQL_BIND *params, const char **names,
    unsigned long n_param_sets, uchar **ret_data, ulong *ret_length,
    uchar send_types_to_server, bool send_named_params,
    bool send_parameter_set_count, bool send_parameter_count_when_zero) {
  uint null_count;
  MYSQL_BIND *param, *param_end;
  const char **names_ptr = names;
  my_off_t null_pos_ofs;

  net_clear(net, true);      /* ★ 参数块先写进 NET 缓冲，最后整体 memdup 出来 */

  if (send_named_params) {   /* QUERY_ATTRIBUTES：参数个数 + 集合数 + 名字 */
    ...
  }

  if (param_count > 0 && n_param_sets > 0) {
    null_pos_ofs = net->write_pos - net->buff;

    /* ★ ① NULL bitmap：先占位清零，NULL 位稍后由 store_param_null 回填 */
    null_count = (param_count + 7) / 8;
    if (my_realloc_str(net, null_count + 1)) return true;
    memset(net->write_pos, 0, null_count);
    net->write_pos += null_count;

    /* ★ ② 是否携带类型数组 */
    *(net->write_pos)++ = send_types_to_server;

    if (send_types_to_server) {
      if (my_realloc_str(net, 2 * param_count)) return true;
      for (param = params; param < param_end; param++) {
        store_param_type(&net->write_pos, param);   /* ★ ③ 每参数 2 字节 */
        ...
      }
    }

    for (param = params; param < param_end; param++) {
      if (param->long_data_used)
        param->long_data_used = false;   /* ★ long data 已在前面单独发过 */
      else if (store_param(net, param, null_pos_ofs))
        return true;
    }
  }
  *ret_length = (ulong)(net->write_pos - net->buff);
  /* ★ 整体 memdup：因为下面 advanced_command 会清/复用 NET 缓冲 */
  if (!(*ret_data = pointer_cast<uchar *>(
            my_memdup(PSI_NOT_INSTRUMENTED, net->buff, *ret_length, MYF(0))))) {
    net->last_errno = CR_OUT_OF_MEMORY;
    return true;
  }
  return false;
}
```

类型码与 NULL 位：

```cpp
static void store_param_type(unsigned char **pos, MYSQL_BIND *param) {
  /* ★ 高 1 位（32768）表示 unsigned，低 8 位是 enum_field_types */
  uint typecode = param->buffer_type | (param->is_unsigned ? 32768 : 0);
  int2store(*pos, typecode);
  *pos += 2;
}

static void store_param_null(NET *net, MYSQL_BIND *param,
                             my_off_t null_pos_ofs) {
  uint pos = param->param_number;
  net->buff[pos / 8 + null_pos_ofs] |= (uchar)(1 << (pos & 7));
}
```

`store_param` 按 `is_null` 二选一，固定类型直接 `int2store/int4store/int8store`，时间类型用变长编码（长度字节 + 各位段）：

```cpp
static bool store_param(NET *net, MYSQL_BIND *param, my_off_t null_pos_ofs) {
  if (*param->is_null)
    store_param_null(net, param, null_pos_ofs);
  else {
    if (my_realloc_str(net, *param->length)) return true;
    (*param->store_param_func)(net, param);
  }
  return false;
}

static void store_param_tinyint(NET *net, MYSQL_BIND *param) {
  *(net->write_pos++) = *(uchar *)param->buffer;
}

static void store_param_int64(NET *net, MYSQL_BIND *param) {
  longlong value = *(longlong *)param->buffer;
  int8store(net->write_pos, value);
  net->write_pos += 8;
}

static void store_param_time(NET *net, MYSQL_BIND *param) {
  MYSQL_TIME *tm = (MYSQL_TIME *)param->buffer;
  uchar buff[MAX_TIME_REP_LENGTH], *pos;
  uint length;

  pos = buff + 1;
  pos[0] = tm->neg ? 1 : 0;
  int4store(pos + 1, tm->day);
  pos[5] = (uchar)tm->hour;
  pos[6] = (uchar)tm->minute;
  pos[7] = (uchar)tm->second;
  int4store(pos + 8, tm->second_part);
  /* ★ 按"精确到哪一位"选 0/8/12 字节，节省空间 */
  if (tm->second_part)
    length = 12;
  else if (tm->hour || tm->minute || tm->second || tm->day)
    length = 8;
  else
    length = 0;
  buff[0] = (char)length++;
  memcpy((char *)net->write_pos, buff, length);
  net->write_pos += length;
}

static void store_param_str(NET *net, MYSQL_BIND *param) {
  ulong length = *param->length;
  uchar *to = net_store_length(net->write_pos, length);   /* 变长长度前缀 */
  memcpy(to, param->buffer, length);
  net->write_pos = to + length;
}
```

`cli_stmt_execute` 决定要不要走参数序列化，并处理 `CLIENT_QUERY_ATTRIBUTES` 与 8.0.26 兼容：

```cpp
int cli_stmt_execute(MYSQL_STMT *stmt) {
  MYSQL *mysql = stmt->mysql;
  bool send_named_params =
      (mysql->server_capabilities & CLIENT_QUERY_ATTRIBUTES) != 0;
  bool can_deal_with_flags =
      mysql->server_version && mysql_get_server_version(mysql) >= 80026;

  if (stmt->param_count || send_named_params) {
    uchar *param_data = nullptr;
    unsigned long param_length = 0;

    if (!stmt->bind_param_done &&
        (!send_named_params || stmt->param_count != 0)) {
      set_stmt_error(stmt, CR_PARAMS_NOT_BOUND, unknown_sqlstate);
      return 1;
    }
    if (mysql->status != MYSQL_STATUS_READY ||
        mysql->server_status & SERVER_MORE_RESULTS_EXISTS) {
      set_stmt_error(stmt, CR_COMMANDS_OUT_OF_SYNC, unknown_sqlstate);
      return 1;
    }

    if (mysql_int_serialize_param_data(
            &mysql->net, stmt->param_count, stmt->params, nullptr, 1,
            &param_data, &param_length, stmt->send_types_to_server,
            send_named_params, false, can_deal_with_flags)) {
      set_stmt_errmsg(stmt, &mysql->net);
      return 1;
    }

    bool result = execute(stmt, pointer_cast<char *>(param_data), param_length,
                          can_deal_with_flags);
    stmt->send_types_to_server = false;   /* ★ 类型数组只在变更后发一次 */
    my_free(param_data);
    return result;
  }
  return (int)execute(stmt, nullptr, 0, can_deal_with_flags);
}
```

`execute` 是 `COM_STMT_EXECUTE` 的真正组包与游标首包处理：

```cpp
static bool execute(MYSQL_STMT *stmt, char *packet, ulong length,
                    bool send_param_count) {
  MYSQL *mysql = stmt->mysql;
  NET *net = &mysql->net;
  uchar buff[4 /* stmt id */ + 5 /* execution flags */];
  bool res;
  bool is_data_packet = false;
  ulong pkt_len;
  MYSQL_ROWS **prev_ptr = nullptr;

  int4store(buff, stmt->stmt_id);
  uchar flags = (uchar)stmt->flags;   /* ★ 游标类型就藏在这里 */

  /* ★ 8.0.26 之前的服务端把 flags 当布尔用，故低版本不置 PARAMETER_COUNT_AVAILABLE */
  if ((mysql->server_capabilities & CLIENT_QUERY_ATTRIBUTES) != 0 &&
      send_param_count) {
    flags |= PARAMETER_COUNT_AVAILABLE;
  }
  buff[4] = (char)(flags);
  int4store(buff + 5, 1);             /* iteration count 恒为 1 */

  res = (cli_advanced_command(mysql, COM_STMT_EXECUTE, buff, sizeof(buff),
                              (uchar *)packet, length, true, stmt) ||
         (*mysql->methods->read_query_result)(mysql));

  /* ★ 游标：服务端可能回 <Metadata><OK>（游标已建）或 <Metadata><rows><OK> */
  if (mysql->server_capabilities & CLIENT_DEPRECATE_EOF) {
    if (mysql->server_status & SERVER_STATUS_CURSOR_EXISTS)
      mysql->server_status &= ~SERVER_STATUS_CURSOR_EXISTS;

    if (!res && (stmt->flags & CURSOR_TYPE_READ_ONLY) && mysql->field_count != 0) {
      if ((pkt_len = cli_safe_read(mysql, &is_data_packet)) == packet_error) {
        set_stmt_errmsg(stmt, net);
        mysql->status = MYSQL_STATUS_READY;
        stmt->read_row_func = stmt_read_row_no_data;
        return true;
      }

      if (is_data_packet) {              /* 服务端直接发了行（未开游标） */
        prev_ptr = &stmt->result.data;
        if (add_binary_row(net, stmt, pkt_len, &prev_ptr)) return true;
      } else {
        read_ok_ex(mysql, pkt_len);
        if (!(mysql->server_status & SERVER_STATUS_CURSOR_EXISTS)) {
          mysql->status = MYSQL_STATUS_READY;
          stmt->read_row_func = stmt_read_row_no_data;
        }
      }
    }
  }

  stmt->affected_rows = mysql->affected_rows;
  stmt->server_status = mysql->server_status;
  stmt->insert_id = mysql->insert_id;
  if (res) {
    if (stmt->mysql) set_stmt_errmsg(stmt, net);
    return true;
  } else if (mysql->status == MYSQL_STATUS_GET_RESULT)
    stmt->mysql->status = MYSQL_STATUS_STATEMENT_GET_RESULT;
  return false;
}
```

#### fetch：三种 read_row_func

`mysql_stmt_execute` 之后根据结果集形态安装不同的取行函数：

```cpp
static void prepare_to_fetch_result(MYSQL_STMT *stmt) {
  if (stmt->server_status & SERVER_STATUS_CURSOR_EXISTS) {
    stmt->mysql->status = MYSQL_STATUS_READY;
    stmt->read_row_func = stmt_read_row_from_cursor;   /* ★ 服务端游标 */
  } else if (stmt->flags & CURSOR_TYPE_READ_ONLY) {
    /* 服务端没开游标（小结果集/不支持游标的语句）：本地缓存 */
    if (stmt->mysql->status != MYSQL_STATUS_READY)
      mysql_stmt_store_result(stmt);
  } else {
    stmt->mysql->unbuffered_fetch_owner = &stmt->unbuffered_fetch_cancelled;
    stmt->unbuffered_fetch_cancelled = false;
    stmt->read_row_func = stmt_read_row_unbuffered;    /* ★ 流式 */
  }
}
```

游标模式下每次 `COM_STMT_FETCH` 取 `prefetch_rows` 行，`data_cursor` 是本地子结果集的链表游标：

```cpp
static int stmt_read_row_from_cursor(MYSQL_STMT *stmt, unsigned char **row) {
  if (stmt->data_cursor) return stmt_read_row_buffered(stmt, row);
  if (stmt->server_status & SERVER_STATUS_LAST_ROW_SENT)
    stmt->server_status &= ~SERVER_STATUS_LAST_ROW_SENT;
  else {
    MYSQL *mysql = stmt->mysql;
    NET *net = &mysql->net;
    MYSQL_DATA *result = &stmt->result;
    uchar buff[4 /* statement id */ + 4 /* number of rows to fetch */];

    result->alloc->ClearForReuse();
    result->data = nullptr;
    result->rows = 0;

    int4store(buff, stmt->stmt_id);
    int4store(buff + 4, stmt->prefetch_rows);
    if ((*mysql->methods->advanced_command)(mysql, COM_STMT_FETCH, buff,
                                            sizeof(buff), (uchar *)nullptr, 0,
                                            true, stmt)) {
      if (stmt->mysql) set_stmt_errmsg(stmt, net);
      return 1;
    }
    if ((*mysql->methods->read_rows_from_cursor)(stmt)) return 1;
    stmt->server_status = mysql->server_status;
    stmt->data_cursor = result->data;
    return stmt_read_row_buffered(stmt, row);
  }
  *row = nullptr;
  return MYSQL_NO_DATA;
}
```

`stmt_fetch_row` 是二进制行的解码核心：NULL bitmap 长度 `(field_count + 9) / 8`，**数据从 bit2 开始**（前 2 位保留），每列先看 NULL 位，非 NULL 才走 `fetch_result`：

```cpp
static int stmt_fetch_row(MYSQL_STMT *stmt, uchar *row) {
  MYSQL_BIND *my_bind, *end;
  MYSQL_FIELD *field;
  uchar *null_ptr, bit;
  int truncation_count = 0;

  if (!stmt->bind_result_done) return 0;   /* 没绑输出参数，只返回成功 */

  null_ptr = row;
  row += (stmt->field_count + 9) / 8;      /* ★ 跳过整个 bitmap */
  bit = 4;                                  /* ★ 前 2 位保留 */

  for (my_bind = stmt->bind, end = my_bind + stmt->field_count,
      field = stmt->fields;
       my_bind < end; my_bind++, field++) {
    *my_bind->error = false;
    if (*null_ptr & bit) {
      /* ★ 同时清 row_ptr 与置 is_null：fetch_column 之后还要用 row_ptr */
      my_bind->row_ptr = nullptr;
      *my_bind->is_null = true;
    } else {
      *my_bind->is_null = false;
      my_bind->row_ptr = row;
      (*my_bind->fetch_result)(my_bind, field, &row);
      truncation_count += *my_bind->error;
    }
    if (!((bit <<= 1) & 255)) { bit = 1; null_ptr++; }
  }
  if (truncation_count && (stmt->bind_result_done & REPORT_DATA_TRUNCATION))
    return MYSQL_DATA_TRUNCATED;
  return 0;
}
```

`setup_one_fetch_function` 有两层选择：先按**用户声明的** `buffer_type` 选默认解码器，再用 `is_binary_compatible` 比较"声明类型 vs 服务端列类型"，不兼容就整体换成 `fetch_result_with_conversion`：

```cpp
static bool setup_one_fetch_function(MYSQL_BIND *param, MYSQL_FIELD *field) {
  switch (param->buffer_type) {
    case MYSQL_TYPE_NULL: *param->length = 0; break;
    case MYSQL_TYPE_TINY:
      param->fetch_result = fetch_result_tinyint; *param->length = 1; break;
    case MYSQL_TYPE_SHORT:
    case MYSQL_TYPE_YEAR:
      param->fetch_result = fetch_result_short; *param->length = 2; break;
    case MYSQL_TYPE_INT24:
    case MYSQL_TYPE_LONG:
      param->fetch_result = fetch_result_int32; *param->length = 4; break;
    case MYSQL_TYPE_LONGLONG:
      param->fetch_result = fetch_result_int64; *param->length = 8; break;
    ...
    case MYSQL_TYPE_TIME:
      param->fetch_result = fetch_result_time; *param->length = sizeof(MYSQL_TIME); break;
    case MYSQL_TYPE_DATE:
      param->fetch_result = fetch_result_date; *param->length = sizeof(MYSQL_TIME); break;
    case MYSQL_TYPE_DATETIME:
    case MYSQL_TYPE_TIMESTAMP:
      param->fetch_result = fetch_result_datetime; *param->length = sizeof(MYSQL_TIME); break;
    case MYSQL_TYPE_TINY_BLOB: ... case MYSQL_TYPE_BIT:
      param->fetch_result = fetch_result_bin; break;
    case MYSQL_TYPE_VAR_STRING: ... case MYSQL_TYPE_JSON:
      param->fetch_result = fetch_result_str; break;
    default:
      return true;
  }
  /* ★ 声明类型与服务端列类型不在同一兼容组 ⇒ 走转换路径 */
  if (!is_binary_compatible(param->buffer_type, field->type))
    param->fetch_result = fetch_result_with_conversion;
  ...
  return false;
}
```

`is_binary_compatible` 用四组"等价类型"做判定（短整型组、整型组、时间组、字符串/大对象组），同一组内直接按位拷贝，跨组才转换：

```cpp
static bool is_binary_compatible(enum enum_field_types type1,
                                 enum enum_field_types type2) {
  static const enum enum_field_types
      range1[] = {MYSQL_TYPE_SHORT, MYSQL_TYPE_YEAR, MYSQL_TYPE_NULL},
      range2[] = {MYSQL_TYPE_INT24, MYSQL_TYPE_LONG, MYSQL_TYPE_NULL},
      range3[] = {MYSQL_TYPE_DATETIME, MYSQL_TYPE_TIMESTAMP, MYSQL_TYPE_NULL},
      range4[] = {MYSQL_TYPE_ENUM, MYSQL_TYPE_SET, MYSQL_TYPE_TINY_BLOB,
                  MYSQL_TYPE_MEDIUM_BLOB, MYSQL_TYPE_LONG_BLOB,
                  MYSQL_TYPE_BLOB, MYSQL_TYPE_VAR_STRING, MYSQL_TYPE_STRING,
                  MYSQL_TYPE_GEOMETRY, MYSQL_TYPE_DECIMAL, MYSQL_TYPE_NULL};
  static const enum enum_field_types *range_list[] = {range1, range2, range3,
                                                      range4},
                                     **range_list_end =
                                         range_list + sizeof(range_list) /
                                                          sizeof(*range_list);

  if (type1 == type2) return true;
  for (const enum enum_field_types **range = range_list;
       range != range_list_end; ++range) {
    bool type1_found = false, type2_found = false;
    for (const enum enum_field_types *type = *range; *type != MYSQL_TYPE_NULL;
         type++) {
      type1_found |= type1 == *type;
      type2_found |= type2 == *type;
    }
    if (type1_found || type2_found) return type1_found && type2_found;
  }
  return false;
}
```

转换路径按"服务端实际类型"解码，再转成用户声明的类型；日期时间走变长解码：

```cpp
static void fetch_result_with_conversion(MYSQL_BIND *param, MYSQL_FIELD *field,
                                         uchar **row) {
  enum enum_field_types field_type = field->type;
  uint field_is_unsigned = field->flags & UNSIGNED_FLAG;

  switch (field_type) {
    case MYSQL_TYPE_TINY: {
      uchar value = **row;
      longlong data =
          field_is_unsigned ? (longlong)value : (longlong)(signed char)value;
      fetch_long_with_conversion(param, field, data, false);
      *row += 1;
      break;
    }
    case MYSQL_TYPE_INT24:   /* mediumint 也按 4 字节 int 发送 */
    case MYSQL_TYPE_LONG: {
      int32 value = sint4korr(*row);
      longlong data =
          field_is_unsigned ? (longlong)(uint32)value : (longlong)value;
      fetch_long_with_conversion(param, field, data, false);
      *row += 4;
      break;
    }
    case MYSQL_TYPE_DATE: {
      MYSQL_TIME tm;
      read_binary_date(&tm, row);
      fetch_datetime_with_conversion(param, field, &tm);
      break;
    }
    case MYSQL_TYPE_TIME: {
      MYSQL_TIME tm;
      read_binary_time(&tm, row);
      fetch_datetime_with_conversion(param, field, &tm);
      break;
    }
    case MYSQL_TYPE_DATETIME:
    case MYSQL_TYPE_TIMESTAMP: {
      MYSQL_TIME tm;
      read_binary_datetime(&tm, row);
      fetch_datetime_with_conversion(param, field, &tm);
      break;
    }
    default: {
      ulong length = net_field_length(row);   /* 变长：长度前缀 + 内容 */
      fetch_string_with_conversion(param, (char *)*row, length);
      *row += length;
      break;
    }
  }
}
```

`read_binary_datetime` 的变长编码与发送侧对称：长度 0 表示全零时间，4 表示只有日期，7 表示到秒，11 表示带微秒——**按"有效位"裁剪**是 MySQL 二进制时间格式的核心设计：

```cpp
static void read_binary_datetime(MYSQL_TIME *tm, uchar **pos) {
  uint length = net_field_length(pos);

  if (length) {
    uchar *to = *pos;
    tm->neg = false;
    tm->year = (uint)sint2korr(to);
    tm->month = (uint)to[2];
    tm->day = (uint)to[3];

    if (length > 4) {
      tm->hour = (uint)to[4];
      tm->minute = (uint)to[5];
      tm->second = (uint)to[6];
    } else
      tm->hour = tm->minute = tm->second = 0;
    tm->second_part = (length > 7) ? (ulong)sint4korr(to + 7) : 0;
    tm->time_type = MYSQL_TIMESTAMP_DATETIME;
    *pos += length;
  } else
    set_zero_time(tm, MYSQL_TIMESTAMP_DATETIME);
}
```

#### long data、fetch_column、reset、close

`mysql_stmt_send_long_data` 单独发 `COM_STMT_SEND_LONG_DATA`（**服务端无响应**），且只允许 string/blob 类型：

```cpp
bool STDCALL mysql_stmt_send_long_data(MYSQL_STMT *stmt, uint param_number,
                                       const char *data, ulong length) {
  if (param_number >= stmt->param_count) {
    set_stmt_error(stmt, CR_INVALID_PARAMETER_NO, unknown_sqlstate);
    return true;
  }
  MYSQL_BIND *param = stmt->params + param_number;
  if (!IS_LONGDATA(param->buffer_type)) {
    /* ★ IS_LONGDATA 只覆盖 TINY_BLOB..STRING */
    sprintf(stmt->last_error,
            ER_CLIENT(stmt->last_errno = CR_INVALID_BUFFER_USE),
            param->param_number);
    return true;
  }

  if (length || param->long_data_used == 0) {
    uchar buff[MYSQL_LONG_DATA_HEADER];   /* stmt id + param no */
    int4store(buff, stmt->stmt_id);
    int2store(buff + 4, param_number);
    param->long_data_used = true;
    if ((*mysql->methods->advanced_command)(
            mysql, COM_STMT_SEND_LONG_DATA, buff, sizeof(buff),
            pointer_cast<const uchar *>(data), length, true, stmt)) {
      if (stmt->mysql) set_stmt_errmsg(stmt, &mysql->net);
      return true;
    }
  }
  return false;
}
```

`mysql_stmt_fetch_column` 靠 `row_ptr`（fetch 时记下的裸位置）重新解码单列，用于"先 bind 小缓冲、发现截断后再取整列"：

```cpp
int STDCALL mysql_stmt_fetch_column(MYSQL_STMT *stmt, MYSQL_BIND *my_bind,
                                    uint column, ulong offset) {
  MYSQL_BIND *param = stmt->bind + column;
  if ((int)stmt->state < (int)MYSQL_STMT_FETCH_DONE) {
    set_stmt_error(stmt, CR_NO_DATA, unknown_sqlstate);
    return 1;
  }
  if (column >= stmt->field_count) {
    set_stmt_error(stmt, CR_INVALID_PARAMETER_NO, unknown_sqlstate);
    return 1;
  }
  if (!my_bind->error) my_bind->error = &my_bind->error_value;
  *my_bind->error = false;
  if (param->row_ptr) {
    MYSQL_FIELD *field = stmt->fields + column;
    uchar *row = param->row_ptr;
    my_bind->offset = offset;
    if (my_bind->is_null) *my_bind->is_null = false;
    if (my_bind->length)
      *my_bind->length = *param->length;
    else
      my_bind->length = &param->length_value;
    fetch_result_with_conversion(my_bind, field, &row);
  } else {
    if (my_bind->is_null) *my_bind->is_null = true;
  }
  return 0;
}
```

`reset_stmt_handle` 是 prepare/execute/free_result/reset/next_result 的公共清理器，`RESET_SERVER_SIDE` 才发 `COM_STMT_RESET`（这次要读回复）：

```cpp
static bool reset_stmt_handle(MYSQL_STMT *stmt, uint flags) {
  if ((int)stmt->state > (int)MYSQL_STMT_INIT_DONE) {
    MYSQL *mysql = stmt->mysql;
    MYSQL_DATA *result = &stmt->result;

    if (flags & RESET_STORE_RESULT) {     /* 清本地缓存结果 */
      result->alloc->ClearForReuse();
      result->data = nullptr;
      result->rows = 0;
      stmt->data_cursor = nullptr;
    }
    if (flags & RESET_LONG_DATA) {        /* 清 long data 标记 */
      MYSQL_BIND *param = stmt->params, *param_end = param + stmt->param_count;
      for (; param < param_end; param++) param->long_data_used = false;
    }
    stmt->read_row_func = stmt_read_row_no_result_set;

    if (mysql) {
      if ((int)stmt->state > (int)MYSQL_STMT_PREPARE_DONE) {
        if (mysql->unbuffered_fetch_owner == &stmt->unbuffered_fetch_cancelled)
          mysql->unbuffered_fetch_owner = nullptr;
        if (stmt->field_count && mysql->status != MYSQL_STATUS_READY) {
          /* ★ 结果集属于本语句：先 flush，再把连接状态置回 READY */
          (*mysql->methods->flush_use_result)(mysql, false);
          if (mysql->unbuffered_fetch_owner)
            *mysql->unbuffered_fetch_owner = true;
          mysql->status = MYSQL_STATUS_READY;
        }
      }
      if (flags & RESET_SERVER_SIDE) {    /* COM_STMT_RESET：会读 OK */
        uchar buff[MYSQL_STMT_HEADER];
        int4store(buff, stmt->stmt_id);
        if ((*mysql->methods->advanced_command)(mysql, COM_STMT_RESET, buff,
                                                sizeof(buff), nullptr, 0, false,
                                                stmt)) {
          set_stmt_errmsg(stmt, &mysql->net);
          stmt->state = MYSQL_STMT_INIT_DONE;
          return true;
        }
      }
    }
    if (flags & RESET_CLEAR_ERROR) stmt_clear_error(stmt);
    stmt->state = MYSQL_STMT_PREPARE_DONE;
  }
  return false;
}
```

`mysql_stmt_close` 先强制把连接状态拉回 `READY`（必要时 flush 未读结果），再发 `COM_STMT_CLOSE`；无论成败都释放本地内存：

```cpp
bool STDCALL mysql_stmt_close(MYSQL_STMT *stmt) {
  MYSQL *mysql = stmt->mysql;
  int rc = 0;

  stmt->result.alloc->Clear();
  stmt->mem_root->Clear();
  stmt->extension->fields_mem_root.Clear();

  if (mysql) {
    mysql->stmts = list_delete(mysql->stmts, &stmt->list);
    /* ★ 清掉 NET 错误：close 后连接仍可能继续用 */
    net_clear_error(&mysql->net);

    if ((int)stmt->state > (int)MYSQL_STMT_INIT_DONE) {
      uchar buff[MYSQL_STMT_HEADER];

      if (mysql->unbuffered_fetch_owner == &stmt->unbuffered_fetch_cancelled)
        mysql->unbuffered_fetch_owner = nullptr;
      if (mysql->status != MYSQL_STATUS_READY) {
        /* ★ 有未读完的结果集：先 flush，才能发 CLOSE */
        (*mysql->methods->flush_use_result)(mysql, true);
        if (mysql->unbuffered_fetch_owner)
          *mysql->unbuffered_fetch_owner = true;
        mysql->status = MYSQL_STATUS_READY;
      }
      int4store(buff, stmt->stmt_id);
      /* 失败已由 set_mysql_error 记录；本地内存照样释放 */
      rc = stmt_command(mysql, COM_STMT_CLOSE, buff, 4, stmt);
    }
  }

  my_free(stmt->result.alloc);
  my_free(stmt->mem_root);
  my_free(stmt->extension);
  my_free(stmt);
  return rc != 0;
}
```

★ 注意 `mysql_stmt_close` 里没有 `cli_safe_read`：`COM_STMT_CLOSE` 属于无回复命令，`stmt_command` 用 `skip_check=1`，协议上客户端与服务端对"下一包属于谁"的认知仍然一致，不会错位。错误只有两种来源——发送失败（连接已坏，`CR_SERVER_LOST`）或前一条命令遗留的错误状态。

### 结构布局

#### MYSQL：连接的唯一种子

`MYSQL` 把 NET 内嵌（非指针），`methods` 是虚表，`stmts` 是语句链表，`unbuffered_fetch_owner` 指向"谁欠着未读结果"：

```c
typedef struct MYSQL {
  NET net;                      /* ★ 内嵌，不是指针：连接即句柄 */
  unsigned char *connector_fd;  /* ConnectorFd for SSL */
  char *host, *user, *passwd, *unix_socket, *server_version, *host_info;
  char *info, *db;
  struct CHARSET_INFO *charset;
  MYSQL_FIELD *fields;          /* 当前结果集元数据 */
  struct MEM_ROOT *field_alloc; /* 元数据字符串的 arena */
  uint64_t affected_rows;
  uint64_t insert_id;
  unsigned long thread_id;
  unsigned long packet_length;
  unsigned int port;
  unsigned long client_flag, server_capabilities;  /* ★ 协商结果 */
  unsigned int protocol_version;
  unsigned int field_count;     /* ★ 状态机核心：0 = 无结果集 */
  unsigned int server_status;   /* ★ MORE_RESULTS / IN_TRANS / CURSOR_EXISTS */
  unsigned int warning_count;
  struct st_mysql_options options;
  enum mysql_status status;     /* ★ READY / GET_RESULT / USE_RESULT / ... */
  enum enum_resultset_metadata resultset_metadata;
  bool reconnect;               /* 8.0 默认 false，且 MYSQL_OPT_RECONNECT 弃用 */
  char scramble[SCRAMBLE_LENGTH + 1];
  LIST *stmts;                  /* ★ 所有 MYSQL_STMT 挂在连接上 */
  const struct MYSQL_METHODS *methods;
  bool *unbuffered_fetch_owner; /* ★ 指向"欠结果"的 bool 标志 */
  void *extension;
} MYSQL;
```

#### MYSQL_STMT：语句即状态 + 三个取行函数

```c
typedef struct MYSQL_STMT {
  struct MEM_ROOT *mem_root;   /* ★ 语句级 arena：绑定/结果元数据都在这 */
  LIST list;
  MYSQL *mysql;
  MYSQL_BIND *params;          /* 输入参数数组（长度 = param_count + field_count） */
  MYSQL_BIND *bind;            /* 输出绑定，指向 params + param_count */
  MYSQL_FIELD *fields;         /* 结果列元数据 */
  MYSQL_DATA result;           /* 缓存的结果集（store/游标模式共用） */
  MYSQL_ROWS *data_cursor;

  /* ★ 三种取行策略：no_data / buffered / from_cursor / unbuffered */
  int (*read_row_func)(struct MYSQL_STMT *stmt, unsigned char **row);

  uint64_t affected_rows;
  uint64_t insert_id;
  unsigned long stmt_id;       /* ★ 服务端句柄，连接重建后失效 */
  unsigned long flags;         /* i.e. type of cursor to open */
  unsigned long prefetch_rows; /* COM_STMT_FETCH 每次取多少行 */
  unsigned int server_status;
  unsigned int last_errno;
  unsigned int param_count;
  unsigned int field_count;
  enum enum_mysql_stmt_state state;   /* INIT_DONE / PREPARE_DONE / EXECUTE_DONE / FETCH_DONE */
  char last_error[MYSQL_ERRMSG_SIZE];
  char sqlstate[SQLSTATE_LENGTH + 1];
  bool send_types_to_server;   /* ★ 下次 EXECUTE 是否重发类型数组 */
  bool bind_param_done;
  unsigned char bind_result_done;
  bool unbuffered_fetch_cancelled;
  bool update_max_length;
  struct MYSQL_STMT_EXT *extension;
} MYSQL_STMT;
```

#### MYSQL_RES / MYSQL_DATA / MYSQL_ROWS：两种结果集的容器

```c
typedef struct MYSQL_RES {
  uint64_t row_count;
  MYSQL_FIELD *fields;
  struct MYSQL_DATA *data;     /* ★ store 模式非空；use 模式为 NULL */
  MYSQL_ROWS *data_cursor;
  unsigned long *lengths;      /* 与 field_count 等长，紧跟结构体分配 */
  MYSQL *handle;               /* for unbuffered reads（use 模式回指连接） */
  const struct MYSQL_METHODS *methods;
  MYSQL_ROW row;               /* use 模式的复用行缓冲 */
  MYSQL_ROW current_row;
  struct MEM_ROOT *field_alloc;
  unsigned int field_count, current_field;
  bool eof;                    /* ★ store=true, use=false 起步 */
  bool unbuffered_fetch_cancelled;
  enum enum_resultset_metadata metadata;
  void *extension;
} MYSQL_RES;

typedef struct MYSQL_DATA {
  MYSQL_ROWS *data;            /* 行链表头 */
  struct MEM_ROOT *alloc;      /* ★ 所有行与指针数组都从这里分配 */
  uint64_t rows;
  unsigned int fields;
} MYSQL_DATA;

typedef struct MYSQL_ROWS {
  struct MYSQL_ROWS *next;
  MYSQL_ROW data;              /* char**：指向本行各列 */
  unsigned long length;
} MYSQL_ROWS;
```

三者关系：

```
MYSQL_RES ──fields──► MYSQL_FIELD[]（在 field_alloc 里）
    │
    ├─data──► MYSQL_DATA ──data──► MYSQL_ROWS ──next──► MYSQL_ROWS ──► ...
    │                                │
    │                                └─data──► char*[] ──► "行数据\0列数据\0..."
    │                                            （全在同一块 MEM_ROOT 分配里）
    └─lengths──► ulong[]（store：指针差反推；use：读行时填）

MYSQL_STMT ──result──► MYSQL_DATA（游标/store_result 的分批缓存，每批 ClearForReuse）
```

#### MYSQL_BIND：五元组 + 三个函数指针

```c
typedef struct MYSQL_BIND {
  unsigned long *length;   /* 长度指针（输入=数据长度，输出=实际长度） */
  bool *is_null;           /* NULL 指示 */
  void *buffer;            /* 数据缓冲 */
  bool *error;             /* 输出：是否截断 */
  unsigned char *row_ptr;  /* ★ 输出：当前列在二进制行里的裸位置（fetch_column 用） */

  void (*store_param_func)(NET *net, struct MYSQL_BIND *param);         /* 输入编码 */
  void (*fetch_result)(struct MYSQL_BIND *, MYSQL_FIELD *, unsigned char **row);  /* 输出解码 */
  void (*skip_result)(struct MYSQL_BIND *, MYSQL_FIELD *, unsigned char **row);   /* 跳过并算 max_length */

  unsigned long buffer_length;
  unsigned long offset;         /* fetch_column 的偏移 */
  unsigned long length_value;   /* 用户未给 length 时的兜底 */
  unsigned int param_number;
  unsigned int pack_length;
  enum enum_field_types buffer_type;
  bool error_value;
  bool is_unsigned;             /* ★ 会写进类型码的 32768 位 */
  bool long_data_used;
  bool is_null_value;
  void *extension;
} MYSQL_BIND;
```

### 错误、重连与线程

#### 错误存放：连接一份、语句一份

错误统一落进 `NET` 的三个字段，`mysql_errno/error/sqlstate` 只是转发；`stmt` 侧再拷一份，因为语句句柄可能在连接级错误后仍需报告自己的错误：

```cpp
void set_mysql_error(MYSQL *mysql, int errcode, const char *sqlstate) {
  NET *net = &mysql->net;
  net->last_errno = errcode;
  my_stpcpy(net->last_error, ER_CLIENT(errcode));
  my_stpcpy(net->sqlstate, sqlstate);
  /* 连接级错误：句柄进入"不可再用"状态由调用方按 errno 判断 */
}

void set_stmt_errmsg(MYSQL_STMT *stmt, NET *net) {
  stmt->last_errno = net->last_errno;
  if (net->last_error[0] != '\0') my_stpcpy(stmt->last_error, net->last_error);
  my_stpcpy(stmt->sqlstate, net->sqlstate);
}
```

★ 这种"双份存储"是 API 设计上的妥协：`mysql_stmt_errno()` 在连接断开后仍要能回答"这条语句为什么失败"，而不是被后续连接错误覆盖。

#### 重连：临时句柄搬家

`mysql_reconnect` 的做法是"临时句柄重建 + 整体搬回"，事务中直接拒绝（否则会静默丢事务）：

```cpp
bool mysql_reconnect(MYSQL *mysql) {
  MYSQL tmp_mysql;

  /* ★ 事务中不允许重连：事务状态无法在服务端恢复 */
  if ((mysql->server_status & SERVER_STATUS_IN_TRANS) || !mysql->host_info) {
    mysql->server_status &= ~SERVER_STATUS_IN_TRANS;
    if (mysql->net.last_errno == 0)
      set_mysql_error(mysql, CR_SERVER_LOST, unknown_sqlstate);
    return true;
  }

  mysql_init(&tmp_mysql);
  if (!mysql_real_connect(&tmp_mysql, mysql->host, mysql->user, mysql->passwd,
                          mysql->db, mysql->port, mysql->unix_socket,
                          mysql->client_flag | CLIENT_REMEMBER_OPTIONS)) {
    ...
    return true;
  }
  ...
  /* ★ 语句链表搬过去，但服务端 stmt_id 已失效——由 mysql_prune_stmt_list 标记 */
  tmp_mysql.stmts = mysql->stmts;
  mysql->stmts = nullptr;
  *mysql = std::move(tmp_mysql);
  return false;
}
```

★ `CLIENT_REMEMBER_OPTIONS` 在这里才被传入：它让 `connect_helper` 失败时不释放 options，从而允许反复重试；而普通 `mysql_real_connect` 不带它，失败即释放，语义上更安全。

#### 线程约束

`mysql_thread_safe()` 恒返回 1，但含义是"**不同句柄**可并行"，不是"同一句柄可并行"。同一 `MYSQL` 句柄没有任何锁，靠 `status` 状态机在入口拒绝并发命令（`CR_COMMANDS_OUT_OF_SYNC`）。线程本地初始化用 `mysql_thread_init/end`，进程级用 `mysql_library_init/end`。

### 异步接口

#### 连接：ctx 跨调用保存

`mysql_real_connect_nonblocking` 与同步版的差别只有两点：ctx 挂在 `ASYNC_DATA(mysql)->connect_context` 上，且循环在 `CONTINUE` 时继续、`WOULD_BLOCK` 时立即返回：

```cpp
net_async_status STDCALL mysql_real_connect_nonblocking(
    MYSQL *mysql, const char *host, const char *user, const char *passwd,
    const char *db, uint port, const char *unix_socket, ulong client_flag) {
  mysql_state_machine_status status;
  mysql_async_connect *ctx = ASYNC_DATA(mysql)->connect_context;

  if (!ctx) {                    /* ★ 首次调用：建 ctx，之后跨调用复用 */
    ctx = static_cast<mysql_async_connect *>(
        my_malloc(key_memory_MYSQL, sizeof(*ctx), MYF(MY_WME | MY_ZEROFILL)));
    if (!ctx) return NET_ASYNC_ERROR;

    ctx->mysql = mysql;
    ctx->host = host; ctx->port = port; ctx->db = db; ctx->user = user;
    ENSURE_EXTENSIONS_PRESENT(&mysql->options);
    if (mysql->options.extension->client_auth_info[0].password)
      ctx->passwd = mysql->options.extension->client_auth_info[0].password;
    else
      ctx->passwd = passwd;
    ctx->unix_socket = unix_socket;
    mysql->options.client_flag |= client_flag;
    ctx->client_flag = mysql->options.client_flag;
    ctx->non_blocking = true;
    ctx->state_function = csm_begin_connect;
    ctx->ssl_state = SSL_NONE;
    ASYNC_DATA(mysql)->connect_context = ctx;
    ASYNC_DATA(mysql)->async_op_status = ASYNC_OP_CONNECT;
  }

  /* ★ CONTINUE 表示"本步不需要等 IO，可以立刻做下一步"，所以内层还要循环 */
  do {
    status = ctx->state_function(ctx);
  } while (status == STATE_MACHINE_CONTINUE);

  if (status == STATE_MACHINE_DONE) {
    my_free(ASYNC_DATA(mysql)->connect_context);
    ASYNC_DATA(mysql)->connect_context = nullptr;
    ASYNC_DATA(mysql)->async_op_status = ASYNC_OP_UNSET;
    return NET_ASYNC_COMPLETE;
  }
  if (status == STATE_MACHINE_FAILED) {
    end_server(mysql);
    mysql_close_free(mysql);
    if (!(mysql->options.client_flag & CLIENT_REMEMBER_OPTIONS))
      mysql_close_free_options(mysql);
    return NET_ASYNC_ERROR;
  }
  /* WOULD_BLOCK：返回调用方，等 fd 可读/可写后再进来 */
  return NET_ASYNC_NOT_READY;
}
```

#### 查询：两阶段状态

```cpp
net_async_status STDCALL mysql_real_query_nonblocking(MYSQL *mysql,
                                                      const char *query,
                                                      ulong length) {
  MYSQL_ASYNC *async_context = ASYNC_DATA(mysql);
  net_async_status status = NET_ASYNC_NOT_READY;

  /* ① 组包阶段（查询属性在这里生成，可能是空） */
  if (async_context->async_query_state == QUERY_IDLE) {
    if (mysql_prepare_com_query_parameters(
            mysql, &async_context->async_qp_data,
            &async_context->async_qp_data_length)) {
      status = NET_ASYNC_ERROR;
      goto end;
    }
    async_context->async_query_length = length;
    async_context->async_op_status = ASYNC_OP_QUERY;
    async_context->async_query_state = QUERY_SENDING;
  }

  /* ② 发送阶段：可能分多次写（大包 / 非阻塞部分写） */
  if (async_context->async_query_state == QUERY_SENDING) {
    status = mysql_send_query_nonblocking_inner(mysql, query, length);
    if (status == NET_ASYNC_NOT_READY) return NET_ASYNC_NOT_READY;
    else if (status == NET_ASYNC_ERROR) goto end;
    async_context->async_query_state = QUERY_READING_RESULT;
    if (async_context->async_qp_data) {
      my_free(async_context->async_qp_data);
      async_context->async_qp_data = nullptr;
      async_context->async_qp_data_length = 0;
    }
  }

  /* ③ 读结果阶段：字段数 + 元数据可能各要几轮 IO */
  if (async_context->async_query_state == QUERY_READING_RESULT) {
    status = (*mysql->methods->read_query_result_nonblocking)(mysql);
    if (status == NET_ASYNC_NOT_READY) return NET_ASYNC_NOT_READY;
    else if (status == NET_ASYNC_ERROR) goto end;
  }

end:
  async_context->async_op_status = ASYNC_OP_UNSET;
  async_context->async_query_state = QUERY_IDLE;
  async_context->async_query_length = 0;
  return status == NET_ASYNC_ERROR ? NET_ASYNC_ERROR : NET_ASYNC_COMPLETE;
}
```

#### 非阻塞读包：三段子状态

`net_read_packet_nonblocking` 把"读头 → 扩缓冲 → 读体"做成显式状态，`async_packet_read_state` 存在 `NET_ASYNC` 里跨调用保存：

```cpp
static net_async_status net_read_packet_nonblocking(NET *net, ulong *ret) {
  NET_ASYNC *net_async = NET_ASYNC_DATA(net);
  size_t pkt_data_len;
  size_t async_packet_uncompressed_length = 0;
  bool err;

  switch (net_async->async_packet_read_state) {
    case NET_ASYNC_PACKET_READ_IDLE:
      net_async->async_packet_read_state = NET_ASYNC_PACKET_READ_HEADER;
      net->reading_or_writing = 0;
      [[fallthrough]];
    case NET_ASYNC_PACKET_READ_HEADER:
      net->compress_pkt_nr = net->pkt_nr;
      if (net_read_packet_header_nonblocking(net, &err) ==
          NET_ASYNC_NOT_READY)
        return NET_ASYNC_NOT_READY;
      if (err) goto error;

      net_async->async_packet_length = uint3korr(net->buff + net->where_b);
      if (net->compress) {
        async_packet_uncompressed_length =
            uint3korr(net->buff + net->where_b + NET_HEADER_SIZE);
      }
      if (!net_async->async_packet_length) goto end;   /* 多包结束 */

      pkt_data_len = max(net_async->async_packet_length,
                         async_packet_uncompressed_length) + net->where_b;
      if ((pkt_data_len >= net->max_packet) && net_realloc(net, pkt_data_len))
        goto error;

      net_async->async_packet_read_state = NET_ASYNC_PACKET_READ_BODY;
      [[fallthrough]];
    case NET_ASYNC_PACKET_READ_BODY:
      if (net_read_data_nonblocking(net, net_async->async_packet_length,
                                    &err) == NET_ASYNC_NOT_READY)
        return NET_ASYNC_NOT_READY;
      if (err) goto error;
      net_async->async_packet_read_state = NET_ASYNC_PACKET_READ_COMPLETE;
      [[fallthrough]];
    case NET_ASYNC_PACKET_READ_COMPLETE:
      net_async->async_packet_read_state = NET_ASYNC_PACKET_READ_IDLE;
      break;
  }

end:
  *ret = net_async->async_packet_length;
  net->read_pos = net->buff + net->where_b;
  net->read_pos[*ret] = 0;
  net->reading_or_writing = 0;

  /* ★ 压缩包在此处解压；返回长度改成"解压后长度" */
  if (net->compress) {
    mysql_compress_context *mysql_compress_ctx = compress_context(net);
    if (my_uncompress(mysql_compress_ctx, net->buff + net->where_b,
                      net_async->async_packet_length,
                      &async_packet_uncompressed_length)) {
      net->error = NET_ERROR_SOCKET_UNUSABLE;
      net->last_errno = ER_NET_UNCOMPRESS_ERROR;
      goto error;
    }
    *ret = async_packet_uncompressed_length;
  }
  return NET_ASYNC_COMPLETE;

error:
  *ret = packet_error;
  net->reading_or_writing = 0;
  return NET_ASYNC_COMPLETE;
}
```

获取 fd 让调用方自己做 poll/epoll：

```cpp
int mysql_get_socket_descriptor(MYSQL *mysql) {
  if (mysql && mysql->net.vio) return vio_fd(mysql->net.vio);
  return -1;
}
```

★ 异步 API 的边界要认清：`mysql_real_query_nonblocking` 只覆盖"发查询 + 读结果头"，**取行仍是同步的**（`mysql_fetch_row` 没有 nonblocking 版本）；二进制协议整体没有异步接口。从代码结构看原因是：参数编码直接把用户 `MYSQL_BIND::buffer` 读进 NET 缓冲，一旦在"绑定—执行—取行"之间让出，调用方必须保证所有绑定 buffer 在整段异步窗口内不被修改或释放，API 语义会复杂得多。工程上需要"异步 + PS"的场景，通常用上层语言的调度（如 Go 的 goroutine + 连接池）把同步 API 包成并发。

---

## 可观测性

### 客户端侧

| 我想看 | 手段 | 入口 |
| --- | --- | --- |
| 协议收发时间线 | trace 插件 | `MYSQL_TRACE_STAGE` / `MYSQL_TRACE` 宏；`libmysql/mysql_trace.cc` 是默认实现（把 stage 与包事件打到 stderr 或用户回调） |
| 语句执行耗时与错误 | 服务端 general/slow log | 打开 `general_log`，`COM_QUERY` 与 `COM_STMT_*` 都可见 |
| 连接状态 | API | `mysql_get_socket_descriptor`、`mysql_thread_id`、`mysql_warning_count`、`mysql_info` |
| 是否欠结果 | API | `mysql->status`（`USE_RESULT` / `GET_RESULT`）、`SERVER_MORE_RESULTS_EXISTS` |

### 服务端对照

- `performance_schema.events_statements_*` 只覆盖服务端**执行**的语句，看不到客户端的组包/等待，但能区分 `COM_STMT_PREPARE` 与 `COM_STMT_EXECUTE`。
- `SHOW PROCESSLIST` 的 `Info` 列对 PS 显示 EXECUTE 时的 SQL 文本，便于定位"哪个语句句柄卡住"。
- 客户端侧没有 PFS 等价物；要观测"客户端等在哪"，只能靠 trace 插件或抓包。

### 排查三问

| 现象 | 先看 | 再看 |
| --- | --- | --- |
| 连接建立失败 | 服务端 error log 里协商到的认证插件 | `mysql_errno()` 的 `CR_*` / `ER_*` 与 `mysql_sqlstate()` |
| 报 `CR_COMMANDS_OUT_OF_SYNC` | 是否有 `use_result` 结果集未读完 | 是否在多结果集上跳过了 `mysql_next_result` |
| PS 报 unknown statement | 连接是否被重连或服务端 kill | `mysql_stmt_errno()`（语句句柄独立于连接错误） |

---

## ★ 本机制里的工程实现技法

### 一、高级语法技巧 / C++ 特性

| 特性 | 用在哪 | 为什么（收益） | 代价 / 反直觉处 |
| --- | --- | --- | --- |
| C 结构 + 函数指针表 | `MYSQL_METHODS` | 一套句柄状态支撑同步/异步两套实现 | 每个 API 多一次间接调用；表必须在 `mysql_init` 时装配完整 |
| 两级状态机 | `csm_*` / `authsm_*` | 连接与认证各自可中断、可重入 | 状态跨调用保存在 ctx，生命周期靠调用方保证 |
| `MEM_ROOT` 批量分配 | `MYSQL_STMT::mem_root`、`MYSQL::field_alloc`、`MYSQL_DATA::alloc` | 语句/结果集生命周期内零散分配不做逐条 free | 释放粒度是"整个 root"；`ClearForReuse` 与 `Clear` 语义不同 |
| 结构体尾部变长数组 | `MYSQL_RES + lengths[]` 同块分配 | 减少一次分配、cache 友好 | 长度必须在分配时算准 |
| 就地切分 | `read_one_row_complete` 写 `\0` | 流式结果零拷贝 | 行数据下一包即失效，`MYSQL_ROW` 不能长期持有 |
| placement new | `MYSQL_DATA::alloc` 的 `MEM_ROOT` | C 结构里构造 C++ 对象 | 必须手工析构（`free_rows` 里 `Clear` + `my_free`） |
| `static` 局部状态 | 异步压缩读（`net_read_compressed_nonblocking`） | 免去额外上下文结构 | ★ 非线程安全、多连接互相干扰——已知局限 |

### 二、经典算法的实现落地

| 维度 | 教科书/论文原型 | 本实现的落地 | 差异原因 / 代价 |
| --- | --- | --- | --- |
| 缓冲结果集 | 动态数组 / deque | 单链表 + `MEM_ROOT` | 行数未知且需 append；随机访问代价 O(N) |
| 二进制行编码 | 定长结构体 | NULL bitmap + 类型数组 + 变长值 | 省空间；解码必须按类型表分支 |
| 参数类型协商 | 每次全量声明 | `send_types_to_server` 只在变更后发 | 省 2×N 字节；服务端需记住上次类型 |
| 异步 I/O | 回调 / reactor | 可重入状态机 + 外部 poll | 不内建事件循环，调用方负责调度 |
| 时间编码 | 固定 8 字节 | 按有效位裁剪到 0/4/7/11 字节 | 省空间；解码要按长度分支 |

### 三、复杂体系与设计模式的代码结构

| 模式 / 体系 | 代码落点 | 结构说明 |
| --- | --- | --- |
| Strategy | `MYSQL_METHODS` 虚表 | `MYSQL` 持表，同步/异步各装配一套 |
| State | `csm_*` / `authsm_*` | 每步返回 CONTINUE/WOULD_BLOCK/DONE/FAILED，函数指针即状态转移 |
| Factory | `mysql_client_find_plugin` → `mysql_load_plugin` | 先查内存表，再 `dlopen` |
| Iterator | `MYSQL_ROWS` + `data_cursor` | store 模式的游标是链表指针；use 模式是网络位置 |
| Adapter | `mpvio`（`MYSQL_PLUGIN_VIO`） | 把"读写包"抽象给认证插件，插件不碰 NET |

---

## Misc

1. **`mysql_store_result` 与 `mysql_use_result` 都返回 NULL 有两种含义**：语句本来就没有结果集（`mysql_field_count() == 0`），或读结果失败（`mysql_errno() != 0`）。判断必须先看 `field_count`。
2. **store 的内存上限是进程内存**：十亿行结果集会直接把客户端 OOM；这类查询应走 use 或改写为分页。
3. **use 模式独占连接**：结果集未读完前不能发任何新命令，否则 `CR_COMMANDS_OUT_OF_SYNC`；`mysql_free_result` 会丢弃剩余行（内部先 flush 未读数据）。
4. **自动重连的代价**：`mysql_reconnect` 成功不代表语句可用——旧 `MYSQL_STMT` 的 statement id 已失效，后续 `mysql_stmt_execute` 会报错。8.0 已把 `MYSQL_OPT_RECONNECT` 标为 deprecated。
5. **CLOSE 的错误延迟暴露**：`mysql_stmt_close` 不读回包，若服务端在关闭前已断开，错误要等下一个命令才出现；协议上无回复不会造成错位，但排查时要知道错误可能"迟到"。
6. **句柄线程约束**：`mysql_thread_safe()` 返回 1 只表示不同句柄可并行；同一 `MYSQL` 句柄被多线程同时使用没有锁保护，只能靠调用方自律。
7. **超大参数不要拼进 EXECUTE 包**：`max_allowed_packet` 限制的是单包大小，超过时应改用 `mysql_stmt_send_long_data` 分片；但它只接受 string/blob 类型的参数（`IS_LONGDATA` 判断），其余类型无法流式发送。
8. **多结果集必须逐个消费**：`mysql_next_result` 返回 -1 才算清空；只要 `SERVER_MORE_RESULTS_EXISTS` 还在，下一条命令就会撞上 `CR_COMMANDS_OUT_OF_SYNC`。
9. **CLIENT_COMPRESS 的生效时机**：认证完成之后才压缩，所以抓包看到握手/认证是明文不要误判"压缩没开"；压缩只省带宽，不省 RTT。
10. **参数元数据不保留**：PREPARE 响应里的参数定义读完即丢（`field_alloc->Clear()`），所以每次 `mysql_stmt_bind_param` 后都要重发类型数组；这也是"声明类型与服务端列类型不一致时仍能执行"的原因——服务端按列类型转换。

---

## 参考

**官方文档**
- *MySQL 8.0 Reference Manual → MySQL C API*：`mysql_real_connect`、`mysql_real_query`、`mysql_store_result` / `mysql_use_result`、Prepared Statement API、C API Asynchronous Interface、Compressed Protocol
- *MySQL 8.0 Reference Manual → C API Prepared Statement Interface*（`MYSQL_BIND`、`mysql_stmt_send_long_data`、游标）

**标准 / 论文**
- X/Open CAE Specification, *Distributed Transaction Processing: The SQL CLI*（1992）；ISO/IEC 9075-3 SQL/CLI

**相关文档**
- 服务端对端：`COM_*` 分派与协议包格式见 [`query/01_protocol_to_dispatch.md`](../server/query/01_protocol_to_dispatch.md)
- 服务端 PS 实现：`prepare()` 的 arena 切换、`COM_STMT_EXECUTE` 参数绑定见 [`query/12_prepared_statement.md`](../server/query/12_prepared_statement.md)
- 驱动层对照：go-sql-driver 的默认往返与 `interpolateParams` 见 [`query/01_protocol_to_dispatch.md`](../server/query/01_protocol_to_dispatch.md) 的「Prepared Statement 的差异」小节
