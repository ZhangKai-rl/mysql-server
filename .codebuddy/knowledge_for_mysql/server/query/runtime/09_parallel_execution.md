# 并行执行：MySQL 的现状与四个开源实现对照剖析

> 基于 MySQL 8.0.39 源码；对照 PostgreSQL 14.19、DuckDB v1.4.1、OceanBase 4.3.5、ClickHouse 25.11（均取本地源码实测）。
>
> **边界**：本篇讲**并行执行模型**——并行粒度、切分方式、线程/进程间数据流、代价与顺序性；单线程执行器内部（RowIterator 火山模型、各类迭代器算法）见 [`../09_executor_iterator.md`](../09_executor_iterator.md)；InnoDB 取行（可见性、游标推进）见 [`../../../innodb/row_search.md`](../../../innodb/row_search.md)；优化期代价模型见 [`../07_optimize/01_cost_model.md`](../07_optimize/01_cost_model.md)。

## 目录

- [概述](#概述)
- [理论基础](#理论基础)
- [核心实现](#核心实现)
- [★ 本机制里的工程实现技法](#-本机制里的工程实现技法)
- [可观测性](#可观测性)
- [Misc](#misc)
- [参考](#参考)

---

## 概述

### 是什么

并行执行（parallel query）指**一条 SQL 内部**使用多个线程或进程同时工作，缩短单条查询的响应时间。它和"多连接并发"（多个会话各跑各的）是两件不同的事，也与"向量化"（单线程一次处理一批）互补。

MySQL 8.0.39 **没有查询内并行**：执行器是单线程火山模型，一个 `Query_expression` 只有一个 `m_root_iterator`，`ExecuteIteratorQuery` 的主循环一次 `Read()` 取一行。8.0 里唯一的并行是 **InnoDB 的并行索引读**（`innodb_parallel_read_threads`），且只服务于 `SELECT COUNT(*)`、`CHECK TABLE` 与在线 DDL 的索引构建，不参与任意查询计划。截至 2026 年 12 月的最新社区版（26.10 Innovation、9.7.4 LTS）也没有改变这一点：9.7 下放的是 Hypergraph optimizer 等企业版特性，不是并行执行。

### 用途

并行解决的是"单查询延迟"问题，收益来自三处：I/O 并行（多线程同时读不同 B+ 树子树，把随机 IO 压满）、CPU 并行（表达式求值、聚合、join 分片到多核）、以及流水线重叠（scan 与 aggregate 同时跑）。代价是启动开销、行传输开销、以及**顺序性/事务语义**的额外约束。对 OLTP 点查毫无意义（并行启动开销远大于查询本身），所以所有实现都用代价门槛把它挡在小查询之外。

### 版本演进

| 版本 | 变化 |
|---|---|
| 8.0.14 | InnoDB 并行读（`innodb_parallel_read_threads`，默认 4、上限 256、会话级）。只支持**聚簇索引**的 `SELECT COUNT(*)` 与 `CHECK TABLE`；无公开 WL 编号，见 8.0.14 Release Notes |
| 8.0.27 | 新增 `innodb_ddl_threads`，在线 DDL 的排序/装载也并行；扫描阶段此前已用并行读 |
| 8.0.39 | 无查询内并行；`optimizer_switch` 里没有任何并行开关，优化器也没有 Exchange/Gather 算子 |
| 9.7.0 LTS（2026-04） | Hypergraph optimizer、组复制若干组件、OpenTelemetry 等由企业版下放社区版；**并行能力没有任何变化**（仍是 InnoDB 并行读那一条） |
| 26.10.0 Innovation（2026-10） | 版本号改为日历年月（26.7 起）；新增 Health Monitor、WebAuthn、REST 组件、分区裁剪的 EXPLAIN 可见性；**仍无查询内并行** |
| 对照：PostgreSQL 9.6+ | `Gather` / `GatherMerge` 算子，进程级并行（DSM + tuple queue），代价门槛 `parallel_setup_cost` / `parallel_tuple_cost` |
| 对照：DuckDB 0.x~1.x | morsel-driven 流水线，任务图 + 每线程一个 `PipelineTask`，线程内无 Exchange |
| 对照：OceanBase 3.x/4.x | PX（Parallel eXecution）：QC → SQC → DFO，Exchange + Granule 切分，MPP 式 |
| 对照：ClickHouse | Pipeline + Processor 图，`max_threads` 控制并发度，算子级并行 |

---

## 理论基础

### 设计思想与权衡

**并行粒度的三种选择**，决定了实现复杂度与扩展性：

```
① 算子内并行（intra-operator）：一个算子内部多线程/多进程
   例：并行 seq scan、并行 hash build
② 算子间并行（inter-operator / pipelining）：不同算子同时跑
   例：scan 线程与 aggregate 线程通过队列衔接
③ 查询间并行：多个查询互相重叠（不在本篇范围）
```

**两种主流架构**：

```
Exchange 模型（Volcano 并行扩展、PostgreSQL、OceanBase）
  worker 是独立进程/执行体，算子之间插入 Exchange 算子
  数据经共享内存队列 / 网络分片传输
  ├─ 优点：计划树形态不变，任何算子都能并行；能跨机（MPP）
  └─ 代价：每行都要跨进程/跨机搬运，tuple 传输是显式代价项

morsel-driven 模型（DuckDB、HyPer）
  固定线程池 + 任务图，每个任务从共享 source 领取一个 morsel（行组）
  线程在同一进程内直接执行整条流水线，无 Exchange
  ├─ 优点：无跨线程行拷贝，缓存局部性好，NUMA 友好
  └─ 代价：并行度受"可切分的 source"限制；跨机扩展需另做
```

MySQL 的选择是**两者都没有**：`RowIterator::Read()` 是同步拉取，handler 游标绑定在 `THD` 上，没有"可被别的线程拉取"的接口，也没有 Exchange 算子。这不是疏忽，而是 8.0 执行器重构（`Executor` → `RowIterator`）只做到"把执行逻辑对象化"，没有触碰线程模型。

**为什么 MySQL 的并行读是"引擎内并行"而不是"查询并行"**：InnoDB 的 `Parallel_reader` 把"扫 B+ 树"切给多个 worker，但**上层 SQL 线程仍然同步等待**（`run()` 里 `join()`），回调函数在 worker 线程里逐行执行。也就是说，它是"一个算子内部的并行 I/O + 逐行回调"，不是"一条计划被拆到多个执行体"。这就是它只能做 `COUNT(*)` / `CHECK TABLE` / DDL 扫描的原因——这些场景的回调足够简单（计数、校验），不需要跨算子的行流。

**代价门槛是并行的必要条件**：并行固定开销（起线程/进程、建共享内存、行传输）必须被"省下的时间"覆盖。PostgreSQL 用 `parallel_setup_cost=1000`（相当于 1000 次随机页读）+ `parallel_tuple_cost=0.1`（每行 0.1 个页读单位）来建模，并要求表大于 `min_parallel_table_scan_size=8MB` 才考虑；MySQL 则干脆不建模，因为根本不进优化器。

**失效场景与退化阈值**：

- 表小 / 行少：并行启动开销 > 收益，所有实现都会退回单线程（PG 的 8MB 门槛、MySQL 的"子树数 < 线程数"）。
- 选择性极高的索引扫描：只读几行，并行无意义。
- 强顺序要求：`ORDER BY` + `LIMIT` 下，并行 scan 会破坏顺序，PG 必须用 `GatherMerge` 才能保序（代价更高）；MySQL 的并行读只做全索引扫描，不涉及顺序输出。
- 资源上限：MySQL 的并行读线程总数受实例级 256 限制，用完即回退单线程——这是"先到先得"的全局信号量语义。

### 理论溯源

- Graefe《Volcano—An Extensible and Parallel Query Evaluation System》(1990)：Exchange 算子的原型（`exchange` 操作符 + `parallelism` 注解）。
- Leis et al.《Morsel-Driven Parallelism: A NUMA-Aware Query Evaluation Framework for the Many-Core Age》(SIGMOD 2014)：morsel 调度、无 Exchange、NUMA-aware 任务窃取，DuckDB 的直接思想来源。
- PostgreSQL 文档第 15 章《Parallel Query》：Gather/GatherMerge 的语义与代价参数。
- OceanBase PX 文档：QC/SQC/DFO 三层与 Granule 调度。

---

## 核心实现

### 一、MySQL：InnoDB 并行读

#### 1.1 数据结构：reader → scan → ctx 三层

```
Parallel_reader            一次并行读的"执行体"，持有线程池与全局 ctx 队列
  ├─ Scan_ctx[]            一次 scan（一个索引 + 一个范围 + 回调）
  │    └─ Ctx[]            工作单元：一个 B+ 树子树 / 一段页范围
  └─ Thread_ctx[]          每个 worker 线程的上下文（状态、统计、错误）
```

关键设计：**ctx 队列是全局共享的双端队列，worker 从队头取、split 出来的子 ctx 追加到队尾**——这就是 work-stealing 的变体：大任务被切成小任务后，空闲线程能立刻接上。

`Scan_ctx::create_contexts()` 决定"切多细"：

```cpp
dberr_t Parallel_reader::Scan_ctx::create_contexts(const Ranges &ranges) {
  size_t split_point{};

  {
    const auto n = std::max(max_threads(), size_t{1});

    ut_a(n <= Parallel_reader::MAX_TOTAL_THREADS);

    // ★ 范围数比线程多：按线程数均分，前 n 个 range 不 split（各占一个线程）
    if (ranges.size() > n) {
      split_point = (ranges.size() / n) * n;
    } else if (m_depth < SPLIT_THRESHOLD) {
      /* If the tree is not very deep then don't split. For smaller tables
      it is more expensive to split because we end up traversing more blocks*/
      // ★ 树太浅（小表）不切：切分开销 > 并行收益
      split_point = n;
    }
  }

  size_t i{};

  for (auto range : ranges) {
    auto err = create_context(range, i >= split_point);

    if (err != DB_SUCCESS) {
      return (err);
    }

    ++i;
  }

  return DB_SUCCESS;
}
```

`split` 为真的 ctx 不会直接干活，而是先 `ctx->split()` 把一个子树拆成左右两个子 ctx 再入队——**切分是惰性的**：只有在 worker 真的取到这个 ctx 时才拆，避免"表很小却预先切出一堆空任务"。

#### 1.2 队列与 worker：work-stealing

```cpp
void Parallel_reader::enqueue(std::shared_ptr<Ctx> ctx) {
  mutex_enter(&m_mutex);
  m_ctxs.push_back(ctx);
  mutex_exit(&m_mutex);
}

std::shared_ptr<Parallel_reader::Ctx> Parallel_reader::dequeue() {
  mutex_enter(&m_mutex);

  if (m_ctxs.empty()) {
    mutex_exit(&m_mutex);
    return (nullptr);
  }

  auto ctx = m_ctxs.front();
  m_ctxs.pop_front();

  mutex_exit(&m_mutex);

  return (ctx);
}
```

worker 主循环（完整）：

```cpp
// parallel reader thread routine;
void Parallel_reader::worker(Parallel_reader::Thread_ctx *thread_ctx) {
  dberr_t err{DB_SUCCESS};
  dberr_t cb_err{DB_SUCCESS};

  if (m_start_callback) {
    /* Thread start. */
    thread_ctx->m_state = State::THREAD;
    cb_err = m_start_callback(thread_ctx);

    if (cb_err != DB_SUCCESS) {
      err = cb_err;
      set_error_state(cb_err);
    }
  }

  /* Wait for all the threads to be spawned as it's possible that we could
  abort the operation if there are not enough resources to spawn all the
  threads. */
  if (!m_sync) {
    os_event_wait_time_low(m_event, std::chrono::microseconds::max(),
                           m_sig_count);
  }

  for (;;) {
    size_t n_completed{};
    int64_t sig_count = os_event_reset(m_event);

    while (err == DB_SUCCESS && cb_err == DB_SUCCESS && !is_error_set()) {
      auto ctx = dequeue();

      if (ctx == nullptr) {
        break;                                  // 队列空：去睡
      }

      auto scan_ctx = ctx->m_scan_ctx;

      if (scan_ctx->is_error_set()) {
        break;
      }

      ctx->m_thread_ctx = thread_ctx;

      // 子树 < pread workers, split again!
      // ★ 惰性切分：当前 ctx 还是"大块"，拆成两个子 ctx 入队，自己不做
      if (ctx->m_split) {
        err = ctx->split();
        /* Tell the other threads that there is work to do. */
        os_event_set(m_event);
      } else {
        if (m_start_callback) {
          /* Context start. */
          thread_ctx->m_state = State::CTX;
          cb_err = m_start_callback(thread_ctx);
        }

        if (cb_err == DB_SUCCESS && err == DB_SUCCESS) {
          // NOTE: cb
          err = ctx->traverse();                // ★ 真正扫这个子树，逐行触发回调
        }

        if (m_finish_callback) {
          /* Context finished. */
          thread_ctx->m_state = State::CTX;
          cb_err = m_finish_callback(thread_ctx);
        }
      }

      /* Check for trx interrupted (useful in the case of small tables). */
      if (err == DB_SUCCESS && trx_is_interrupted(ctx->trx())) {
        err = DB_INTERRUPTED;
        scan_ctx->set_error_state(err);
        break;
      }

      ut_ad(err == DB_SUCCESS || scan_ctx->is_error_set());

      ++n_completed;
    }

    if (cb_err != DB_SUCCESS || err != DB_SUCCESS || is_error_set()) {
      break;
    }

    m_n_completed.fetch_add(n_completed, std::memory_order_relaxed);

    // ★ 完成数 == 创建数：所有 ctx 都处理完（含后续 split 出来的），广播退出
    if (m_n_completed == m_ctx_id) {
      /* Wakeup other worker threads before exiting */
      os_event_set(m_event);
      break;
    }

    if (!m_sync) {
      os_event_wait_time_low(m_event, std::chrono::microseconds::max(),
                             sig_count);
    }
  }

  if (err != DB_SUCCESS && !is_error_set()) {
    /* Set the "global" error state. */
    set_error_state(err);
  }

  if (is_error_set()) {
    /* Wake up any sleeping threads. */
    os_event_set(m_event);
  }

  if (m_finish_callback) {
    /* Thread finished. */
    thread_ctx->m_state = State::THREAD;
    cb_err = m_finish_callback(thread_ctx);

    /* Keep the err status from previous failed operations */
    if (cb_err != DB_SUCCESS) {
      err = cb_err;
      set_error_state(cb_err);
    }
  }

  ut_a(is_error_set() || (m_n_completed == m_ctx_id && is_queue_empty()));
}
```

三个要点：

- **`m_ctx_id` 与 `m_n_completed` 是退出条件**。`m_ctx_id` 是"迄今创建过的 ctx 总数"（`create_context` 里 `fetch_add`），`m_n_completed` 是"已完成数"。两者相等才意味着"树被完整扫完"，因为 split 会动态增加 `m_ctx_id`。
- **错误是全局共享的**：任一 worker 出错 `set_error_state()`，其他线程在 `while` 条件里看到就退出；`m_event` 用于唤醒所有睡眠线程。
- **`m_sync` 分支不建线程**，直接把 `worker()` 跑在当前线程上——这就是 `innodb_parallel_read_threads=1` 或"线程池耗尽"时的退化路径，语义完全一致，只是没有并发。

#### 1.3 同步与异步：`run()` 的两种语义

```cpp
dberr_t Parallel_reader::run(size_t n_threads) {
  /* In case this is a retry after a DB_OUT_OF_RESOURCES error. */
  m_err = DB_SUCCESS;

  ut_a(max_threads() >= n_threads);

  if (n_threads == 0) {
    m_sync = true;                              // ★ 0 线程 = 当前线程跑
  }

  const auto err = spawn(n_threads);

  /* Don't wait for the threads to finish if the read is not synchronous or
  if there's no parallel read. */
  if (m_sync) {
    if (err != DB_SUCCESS) {
      return err;
    }
    ut_a(m_n_threads == 0);
    return is_error_set() ? m_err.load() : DB_SUCCESS;
  } else {
    // user thd 阻塞在join, 等待pread workers finish task.
    join();                                     // ★ SQL 线程在此阻塞

    if (err != DB_SUCCESS) {
      return err;
    } else if (is_error_set()) {
      return m_err;
    }

    for (auto &scan_ctx : m_scan_ctxs) {
      if (scan_ctx->is_error_set()) {
        /* Return the state of the first Scan context that is in state ERROR. */
        return scan_ctx->m_err;
      }
    }
  }

  return DB_SUCCESS;
}
```

`add_scan()` 注册回调后调 `run(n)`；`n=0` 表示同步（调用线程自己当 worker），`n>0` 表示异步（`spawn` 建线程后立即返回，由调用方决定何时 `join()`）。**8.0.39 的 SQL 入口全部用同步**——`ha_innobase::records()`（`COUNT(*)`）与 `ha_innobase::check()`（`CHECK TABLE`）都拿 `max_threads = thd_parallel_read_threads()` 后同步等待；异步接口目前只服务于引擎内部（如逻辑预读的预留路径），没有 SQL 层调用者。

#### 1.4 为什么停在"引擎内"

| 障碍 | 具体表现 |
|---|---|
| 执行器无并行契约 | `RowIterator::Read()` 同步返回一行；没有"批量拉取/异步完成"接口，也没有 Exchange 算子 |
| handler 游标有状态 | `ha_index_init` / `ha_read_range_first` / `ha_index_next` 是**每 handler 实例**的游标，`handler` 绑在 `TABLE`/`THD` 上，不能被别的线程并发拉 |
| 事务上下文绑定 THD | 可见性判断要用 `trx_t`、read view、`THD::killed`、PSI 线程上下文；跨线程共享需要一整套"worker THD"机制 |
| 优化器无并行代价 | 没有任何 `parallel_*` 开关或 hint，`EXPLAIN` 里也没有 Gather/Exchange 节点 |
| 结果顺序语义 | 火山模型下"行序"由计划保证；并行 scan 会破坏顺序，需要额外的 merge/sort 层 |

所以在 MySQL 里"加并行"不是改执行器一处，而是要动**执行器接口 + handler 契约 + 事务上下文 + 优化器代价**四层。这也是为什么官方十年来只在"不需要行流语义"的场景（count / check / DDL 扫描）先落地。

### 二、PostgreSQL：Gather 模型

PG 的并行是**进程级**：leader 通过 DSM（dynamic shared memory）建共享状态，`LaunchParallelWorkers` 起 background worker，每个 worker 跑一份 `PlanState` 子树，结果通过 **tuple queue**（共享内存无锁队列）逐行送回 leader。

#### 2.0 底座：DSM 与 tuple queue

**DSM = Dynamic Shared Memory（动态共享内存）**。它是 PostgreSQL 在运行期创建的共享内存段，和 `shared_buffers` 那种"启动期由 postmaster 一次性分配、所有进程映射在同一固定地址"的 **SysV 静态共享内存**相对：

| | 静态共享内存（`shared_buffers`、锁表） | 动态共享内存（DSM） |
|---|---|---|
| 创建时机 | postmaster 启动时 | 每个并行查询执行时 |
| 大小 | 固定（配置项） | 按需（先估算、再 `dsm_create`） |
| 地址 | 所有进程映射到同一固定地址 | 各进程各自 `dsm_attach` 映射（地址可不同） |
| 生命周期 | 实例生命周期 | 查询结束即释放 |
| 上限 | 由配置决定 | 段数上限由 DSM 控制段槽位决定（`PG_DYNSHMEM_FIXED_SLOTS + PG_DYNSHMEM_SLOTS_PER_BACKEND × MaxBackends`），无独立 GUC |

并行查询必须用 DSM：worker 是独立进程，**GUC 状态、快照、事务状态、错误队列、tuple 队列**都要在主进程和 worker 之间共享，而这些东西在查询开始时才知道要多大，静态段放不下。

DSM 内部用 **`shm_toc`（table of contents）** 组织：一块内存按 key 分成若干 chunk，主进程 `shm_toc_allocate` + `shm_toc_insert`，worker 按 key `shm_toc_lookup` 找到对应块。这相当于"共享内存里的一本目录"。

```c
/* src/backend/access/transam/parallel.c —— InitializeParallelDSM() 的收尾 */
	/*
	 * Create DSM and initialize with new table of contents.  But if the user
	 * didn't request any workers, then don't bother creating a dynamic shared
	 * memory segment; instead, just use backend-private memory.
	 *
	 * Also, if we can't create a dynamic shared memory segment because the
	 * maximum number of segments have already been created, then fall back to
	 * backend-private memory, and plan not to use any workers.  We hope this
	 * won't happen very often, but it's better to abandon the use of
	 * parallelism than to fail outright.
	 */
	segsize = shm_toc_estimate(&pcxt->estimator);
	if (pcxt->nworkers > 0)
		// ★ 建段失败（段数用尽）不报错，返回 NULL，后面退化成"单进程跑"
		pcxt->seg = dsm_create(segsize, DSM_CREATE_NULL_IF_MAXSEGMENTS);
	if (pcxt->seg != NULL)
		pcxt->toc = shm_toc_create(PARALLEL_MAGIC,
								   dsm_segment_address(pcxt->seg),
								   segsize);
	else
	{
		pcxt->nworkers = 0;
		// ★ 退化成 backend 私有内存：toc 照样建，但没有 worker 会来读
		pcxt->private_memory = MemoryContextAlloc(TopMemoryContext, segsize);
		pcxt->toc = shm_toc_create(PARALLEL_MAGIC, pcxt->private_memory,
								   segsize);
	}
```

估算的 chunk 包括：`FixedParallelState`（入口函数/库名）、GUC 状态、组合 CID、事务快照与活跃快照、事务状态、待同步表、reindex 状态、relation map、未提交 enum、**每个 worker 一个错误队列**、以及 entrypoint 描述。也就是说，"并行查询的上下文"被整体序列化进 DSM，worker 起来后**恢复成一个和 leader 几乎等价的执行环境**。

**tuple queue 也在 DSM 里**，每个 worker 一个固定大小的环形队列：

```c
/* src/backend/executor/execParallel.c —— 创建每个 worker 的 tuple queue */
#define PARALLEL_TUPLE_QUEUE_SIZE		65536      // 每个 worker 64KB

	/*
	 * If not reinitializing, allocate space from the DSM for the queues;
	 * otherwise, find the already allocated space.
	 */
	if (!reinitialize)
		tqueuespace =
			shm_toc_allocate(pcxt->toc,
							 mul_size(PARALLEL_TUPLE_QUEUE_SIZE,
									  pcxt->nworkers));
	else
		tqueuespace = shm_toc_lookup(pcxt->toc, PARALLEL_KEY_TUPLE_QUEUE, false);

	/* Create the queues, and become the receiver for each. */
	for (i = 0; i < pcxt->nworkers; ++i)
	{
		shm_mq	   *mq;

		mq = shm_mq_create(tqueuespace +
						   ((Size) i) * PARALLEL_TUPLE_QUEUE_SIZE,
						   (Size) PARALLEL_TUPLE_QUEUE_SIZE);

		shm_mq_set_receiver(mq, MyProc);          // ★ leader 是接收端
		responseq[i] = shm_mq_attach(mq, pcxt->seg, NULL);
	}
```

整体布局：

```
leader 进程                                  worker 进程（N 个）
┌───────────────────────────┐                ┌──────────────────┐
│ ParallelContext           │                │ 恢复到 worker 的 │
│  ├─ seg ──┐               │   dsm_attach   │ 执行环境          │
│  └─ toc ──┤               │ ◀───────────── │ (GUC/快照/事务)   │
└───────────┼───────────────┘                └────────┬─────────┘
            ▼                                          │
   DSM segment（shm_toc 目录）                          │ 产出一行
   ├─ key: FixedParallelState                          ▼
   ├─ key: GUC / snapshot / txn state          shm_mq（64KB 环形队列）
   ├─ key: 错误队列 × N            ◀───────────────────┘
   └─ key: tuple queue × N  ───────▶ leader 轮询读出
```

三个要点：

- **队列是固定 64KB 的环形缓冲**，写满时 worker 阻塞、leader 读走后继续——这就是天然的**背压**。PG 没有额外的流量控制协议，队列满即停。
- **每个 worker 一个队列**，所以 leader 侧要做"轮询 + 空转睡眠"（见 2.2 的 `gather_readnext`），而不是从单一队列取。
- **DSM 段数用尽时并行被静默放弃**，不是报错。这和 MySQL 并行读线程池耗尽退化单线程是同一种设计哲学：并行失败 = 性能退化。

**与 MySQL 对照**：MySQL 没有 DSM 这一层。线程共享同一个进程地址空间，理论上不需要"共享内存段 + 目录"，但代价是**没有隔离**：一个线程写坏结构会直接损坏整个实例；PG 的 DSM 让 worker 崩溃只影响自己的错误队列，leader 能干净地报错。反过来，PG 要为每次并行查询付"建段 + 序列化上下文"的开销（`parallel_setup_cost=1000` 就是在给这笔开销定价），MySQL 的线程模型起线程更便宜，但共享状态管理更危险。

#### 2.1 执行入口：`ExecGather`

```c
static TupleTableSlot *
ExecGather(PlanState *pstate)
{
	GatherState *node = castNode(GatherState, pstate);
	TupleTableSlot *slot;
	ExprContext *econtext;

	CHECK_FOR_INTERRUPTS();

	/*
	 * Initialize the parallel context and workers on first execution. We do
	 * this on first execution rather than during node initialization, as it
	 * needs to allocate a large dynamic segment, so it is better to do it
	 * only if it is really needed.
	 */
	// ★ 惰性启动：第一次 Read 才建 DSM、起 worker（节点初始化时不建）
	if (!node->initialized)
	{
		EState	   *estate = node->ps.state;
		Gather	   *gather = (Gather *) node->ps.plan;

		/*
		 * Sometimes we might have to run without parallelism; but if parallel
		 * mode is active then we can try to fire up some workers.
		 */
		if (gather->num_workers > 0 && estate->es_use_parallel_mode)
		{
			ParallelContext *pcxt;

			/* Initialize, or re-initialize, shared state needed by workers. */
			if (!node->pei)
				node->pei = ExecInitParallelPlan(node->ps.lefttree,
												 estate,
												 gather->initParam,
												 gather->num_workers,
												 node->tuples_needed);
			else
				ExecParallelReinitialize(node->ps.lefttree,
										 node->pei,
										 gather->initParam);

			/*
			 * Register backend workers. We might not get as many as we
			 * requested, or indeed any at all.
			 */
			pcxt = node->pei->pcxt;
			LaunchParallelWorkers(pcxt);
			/* We save # workers launched for the benefit of EXPLAIN */
			node->nworkers_launched = pcxt->nworkers_launched;

			/* Set up tuple queue readers to read the results. */
			// ★ 每个成功启动的 worker 对应一个 TupleQueueReader
			if (pcxt->nworkers_launched > 0)
			{
				ExecParallelCreateReaders(node->pei);
				/* Make a working array showing the active readers */
				node->nreaders = pcxt->nworkers_launched;
				node->reader = (TupleQueueReader **)
					palloc(node->nreaders * sizeof(TupleQueueReader *));
				memcpy(node->reader, node->pei->reader,
					   node->nreaders * sizeof(TupleQueueReader *));
			}
			else
			{
				/* No workers?	Then never mind. */
				node->nreaders = 0;
				node->reader = NULL;
			}
			node->nextreader = 0;
		}

		/* Run plan locally if no workers or enabled and not single-copy. */
		// ★ leader 自己也参与扫描（parallel_leader_participation，默认 on）
		node->need_to_scan_locally = (node->nreaders == 0)
			|| (!gather->single_copy && parallel_leader_participation);
		node->initialized = true;
	}

	/*
	 * Reset per-tuple memory context to free any expression evaluation
	 * storage allocated in the previous tuple cycle.
	 */
	econtext = node->ps.ps_ExprContext;
	ResetExprContext(econtext);

	/*
	 * Get next tuple, either from one of our workers, or by running the plan
	 * ourselves.
	 */
	slot = gather_getnext(node);
	if (TupIsNull(slot))
		return NULL;

	/* If no projection is required, we're done. */
	if (node->ps.ps_ProjInfo == NULL)
		return slot;

	/*
	 * Form the result tuple using ExecProject(), and return it.
	 */
	econtext->ecxt_outertuple = slot;
	return ExecProject(node->ps.ps_ProjInfo);
}
```

关键点：**worker 起不来不是错误**。`LaunchParallelWorkers` 可能一个都没起来（`max_parallel_workers` 被占满、系统资源不足），此时 `nreaders==0`，`need_to_scan_locally=true`，Gather 退化成"leader 自己跑子计划"——语义不变，只是没并行。

#### 2.2 取行：轮询 + 阻塞等待

```c
static TupleTableSlot *
gather_getnext(GatherState *gatherstate)
{
	PlanState  *outerPlan = outerPlanState(gatherstate);
	TupleTableSlot *outerTupleSlot;
	TupleTableSlot *fslot = gatherstate->funnel_slot;
	MinimalTuple tup;

	// ★ 循环条件：还有活着的 reader，或者 leader 自己还要扫
	while (gatherstate->nreaders > 0 || gatherstate->need_to_scan_locally)
	{
		CHECK_FOR_INTERRUPTS();

		if (gatherstate->nreaders > 0)
		{
			tup = gather_readnext(gatherstate);

			if (HeapTupleIsValid(tup))
			{
				ExecStoreMinimalTuple(tup,	/* tuple to store */
									  fslot,	/* slot to store the tuple */
									  false);	/* don't pfree tuple  */
				return fslot;
			}
		}

		if (gatherstate->need_to_scan_locally)
		{
			EState	   *estate = gatherstate->ps.state;

			/* Install our DSA area while executing the plan. */
			// ★ leader 执行子计划期间挂上 DSA 区（子计划里若有并行感知算子要用）
			estate->es_query_dsa =
				gatherstate->pei ? gatherstate->pei->area : NULL;
			outerTupleSlot = ExecProcNode(outerPlan);
			estate->es_query_dsa = NULL;

			if (!TupIsNull(outerTupleSlot))
				return outerTupleSlot;

			gatherstate->need_to_scan_locally = false;
		}
	}

	return ExecClearTuple(fslot);
}
```

```c
static MinimalTuple
gather_readnext(GatherState *gatherstate)
{
	int			nvisited = 0;

	for (;;)
	{
		TupleQueueReader *reader;
		MinimalTuple tup;
		bool		readerdone;

		/* Check for async events, particularly messages from workers. */
		CHECK_FOR_INTERRUPTS();

		/*
		 * Attempt to read a tuple, but don't block if none is available.
		 *
		 * Note that TupleQueueReaderNext will just return NULL for a worker
		 * which fails to initialize. We'll treat that worker as having
		 * produced no tuples; WaitForParallelWorkersToFinish will error out
		 * when we get there.
		 */
		Assert(gatherstate->nextreader < gatherstate->nreaders);
		reader = gatherstate->reader[gatherstate->nextreader];
		tup = TupleQueueReaderNext(reader, true, &readerdone);   // nowait=true

		/*
		 * If this reader is done, remove it from our working array of active
		 * readers. If all readers are done, we're outta here.
		 */
		if (readerdone)
		{
			Assert(!tup);
			--gatherstate->nreaders;
			if (gatherstate->nreaders == 0)
			{
				ExecShutdownGatherWorkers(gatherstate);
				return NULL;
			}
			memmove(&gatherstate->reader[gatherstate->nextreader],
					&gatherstate->reader[gatherstate->nextreader + 1],
					sizeof(TupleQueueReader *)
					* (gatherstate->nreaders - gatherstate->nextreader));
			if (gatherstate->nextreader >= gatherstate->nreaders)
				gatherstate->nextreader = 0;
			continue;
		}

		/* If we got a tuple, return it. */
		if (tup)
			return tup;

		/*
		 * Advance nextreader pointer in round-robin fashion. Note that we
		 * only reach this code if we weren't able to get a tuple from the
		 * current worker. We used to advance the nextreader pointer after
		 * every tuple, but it turns out to be much more efficient to keep
		 * reading from the same queue until that would require blocking.
		 */
		// ★ 轮询：一个队列读空才换下一个；全部读空才 sleep
		gatherstate->nextreader++;
		if (gatherstate->nextreader >= gatherstate->nreaders)
			gatherstate->nextreader = 0;

		/* Have we visited every (surviving) TupleQueueReader? */
		nvisited++;
		if (nvisited >= gatherstate->nreaders)
		{
			/*
			 * If (still) running plan locally, return NULL so caller can
			 * generate another tuple from the local copy of the plan.
			 */
			if (gatherstate->need_to_scan_locally)
				return NULL;

			/* Nothing to do except wait for developments. */
			(void) WaitLatch(MyLatch, WL_LATCH_SET | WL_EXIT_ON_PM_DEATH, 0,
							 WAIT_EVENT_EXECUTE_GATHER);
			ResetLatch(MyLatch);
			nvisited = 0;
		}
	}
}
```

三个设计取舍：

- **不阻塞地轮询**（`TupleQueueReaderNext(reader, true, ...)`）而不是对单个队列阻塞等待：避免"盯着一个慢 worker 等，别的 worker 的元组堆着"。代价是空转 + `WaitLatch` 睡眠唤醒的开销。
- **`Gather` 不保序**：谁先产出谁先返回。只有 `GatherMerge`（规划期在 Gather 之上加一个按 key 归并的节点，worker 侧用 `tuplesort` 各自排序）才保序，代价是每个 worker 都要排序。
- **leader 参与**（`parallel_leader_participation`）既是"多一份算力"，也是"防止 worker 配额不足时完全退化"的兜底。

#### 2.3 谁把 worker 起来：`LaunchParallelWorkers`

`ExecGather` 只是调用方，真正向 postmaster 注册 worker 的是这个函数。它做的事非常"操作系统"：填一个 `BackgroundWorker` 模板，循环注册，注册失败就停止后续注册但**继续处理剩余槽位**（否则后面 `WaitForParallelWorkersToFinish` 会等永远不会来的 worker）。

```c
void
LaunchParallelWorkers(ParallelContext *pcxt)
{
	MemoryContext oldcontext;
	BackgroundWorker worker;
	int			i;
	bool		any_registrations_failed = false;

	/* Skip this if we have no workers. */
	if (pcxt->nworkers == 0 || pcxt->nworkers_to_launch == 0)
		return;

	/* We need to be a lock group leader. */
	// ★ leader 必须先成为 lock group leader，worker 才能共享它的 heavyweight lock 状态
	BecomeLockGroupLeader();

	/* If we do have workers, we'd better have a DSM segment. */
	Assert(pcxt->seg != NULL);

	/* We might be running in a short-lived memory context. */
	oldcontext = MemoryContextSwitchTo(TopTransactionContext);

	/* Configure a worker. */
	memset(&worker, 0, sizeof(worker));
	snprintf(worker.bgw_name, BGW_MAXLEN, "parallel worker for PID %d",
			 MyProcPid);
	snprintf(worker.bgw_type, BGW_MAXLEN, "parallel worker");
	worker.bgw_flags =
		BGWORKER_SHMEM_ACCESS | BGWORKER_BACKEND_DATABASE_CONNECTION
		| BGWORKER_CLASS_PARALLEL;
	worker.bgw_start_time = BgWorkerStart_ConsistentState;
	worker.bgw_restart_time = BGW_NEVER_RESTART;
	sprintf(worker.bgw_library_name, "postgres");
	sprintf(worker.bgw_function_name, "ParallelWorkerMain");
	// ★ 把 DSM 段句柄当启动参数传进去：worker 一进来就 dsm_attach
	worker.bgw_main_arg = UInt32GetDatum(dsm_segment_handle(pcxt->seg));
	worker.bgw_notify_pid = MyProcPid;

	/*
	 * Start workers.
	 *
	 * The caller must be able to tolerate ending up with fewer workers than
	 * expected, so there is no need to throw an error here if registration
	 * fails.  It wouldn't help much anyway, because registering the worker in
	 * no way guarantees that it will start up and initialize successfully.
	 */
	for (i = 0; i < pcxt->nworkers_to_launch; ++i)
	{
		memcpy(worker.bgw_extra, &i, sizeof(int));   // ★ 传 worker 序号
		if (!any_registrations_failed &&
			RegisterDynamicBackgroundWorker(&worker,
											&pcxt->worker[i].bgwhandle))
		{
			shm_mq_set_handle(pcxt->worker[i].error_mqh,
							  pcxt->worker[i].bgwhandle);
			pcxt->nworkers_launched++;
		}
		else
		{
			/*
			 * If we weren't able to register the worker, then we've bumped up
			 * against the max_worker_processes limit, and future
			 * registrations will probably fail too, so arrange to skip them.
			 * But we still have to execute this code for the remaining slots
			 * to make sure that we forget about the error queues we budgeted
			 * for those workers.  Otherwise, we'll wait for them to start,
			 * but they never will.
			 */
			any_registrations_failed = true;
			pcxt->worker[i].bgwhandle = NULL;
			shm_mq_detach(pcxt->worker[i].error_mqh);   // ★ 退掉预算好的错误队列
			pcxt->worker[i].error_mqh = NULL;
		}
	}

	/*
	 * Now that nworkers_launched has taken its final value, we can initialize
	 * known_attached_workers.
	 */
	if (pcxt->nworkers_launched > 0)
	{
		pcxt->known_attached_workers =
			palloc0(sizeof(bool) * pcxt->nworkers_launched);
		pcxt->nknown_attached_workers = 0;
	}

	/* Restore previous memory context. */
	MemoryContextSwitchTo(oldcontext);
}
```

三个细节：

- **`bgw_main_arg` 直接传 DSM 段句柄**，worker 进程 `ParallelWorkerMain` 第一件事就是 `dsm_attach` 这个句柄，把自己接进 leader 的共享地址空间——这是 PG 并行"进程间共享"的入口。
- **`BecomeLockGroupLeader`**：worker 与 leader 组成一个 lock group，表锁、事务锁按组处理，所以 worker 加锁不会与 leader 死锁。这是"多进程"相对于"多线程"要额外付的机制成本。
- **注册失败不报错**：`any_registrations_failed` 置位后剩余槽位仍要 `shm_mq_detach` 掉预算的错误队列，否则 leader 后面会等一个永远不来的 worker。

#### 2.4 分片：`table_block_parallelscan_nextpage`

PG 的并行顺序扫描切的是**页（block）**，切法不是"每个 worker 拿 1/N"，而是**原子计数器 + 成块领取 + 尾部减半**：

```c
BlockNumber
table_block_parallelscan_nextpage(Relation rel,
								  ParallelBlockTableScanWorker pbscanwork,
								  ParallelBlockTableScanDesc pbscan)
{
	BlockNumber page;
	uint64		nallocated;

	/*
	 * The logic below allocates block numbers out to parallel workers in a
	 * way that each worker will receive a set of consecutive block numbers to
	 * scan.  Earlier versions of this would allocate the next highest block
	 * number to the next worker to call this function.  This would generally
	 * result in workers never receiving consecutive block numbers.  Some
	 * operating systems would not detect the sequential I/O pattern due to
	 * each backend being a different process which could result in poor
	 * performance due to inefficient or no readahead.  To work around this
	 * issue, we now allocate a range of block numbers for each worker and
	 * when they come back for another block, we give them the next one in
	 * that range until the range is complete.  When the worker completes the
	 * range of blocks we then allocate another range for it and return the
	 * first block number from that range.
	 *
	 * Here we name these ranges of blocks "chunks".  The initial size of
	 * these chunks is determined in table_block_parallelscan_startblock_init
	 * based on the size of the relation.  Towards the end of the scan, we
	 * start making reductions in the size of the chunks in order to attempt
	 * to divide the remaining work over all the workers as evenly as
	 * possible.
	 *
	 * Here pbscanwork is local worker memory.  phsw_chunk_remaining tracks
	 * the number of blocks remaining in the chunk.  When that reaches 0 then
	 * we must allocate a new chunk for the worker.
	 *
	 * phs_nallocated tracks how many blocks have been allocated to workers
	 * already.  When phs_nallocated >= rs_nblocks, all blocks have been
	 * allocated.
	 *
	 * Because we use an atomic fetch-and-add to fetch the current value, the
	 * phs_nallocated counter will exceed rs_nblocks, because workers will
	 * still increment the value, when they try to allocate the next block but
	 * all blocks have been allocated already. The counter must be 64 bits
	 * wide because of that, to avoid wrapping around when rs_nblocks is close
	 * to 2^32.
	 *
	 * The actual block to return is calculated by adding the counter to the
	 * starting block number, modulo nblocks.
	 */

	/*
	 * First check if we have any remaining blocks in a previous chunk for
	 * this worker.  We must consume all of the blocks from that before we
	 * allocate a new chunk to the worker.
	 */
	// ★ 本地 chunk 还有剩余：直接发下一个页，不碰全局原子计数器
	if (pbscanwork->phsw_chunk_remaining > 0)
	{
		nallocated = ++pbscanwork->phsw_nallocated;
		pbscanwork->phsw_chunk_remaining--;
	}
	else
	{
		/*
		 * When we've only got PARALLEL_SEQSCAN_RAMPDOWN_CHUNKS chunks
		 * remaining in the scan, we half the chunk size.  Since we reduce the
		 * chunk size here, we'll hit this again after doing
		 * PARALLEL_SEQSCAN_RAMPDOWN_CHUNKS at the new size.  After a few
		 * iterations of this, we'll end up doing the last few blocks with the
		 * chunk size set to 1.
		 */
		// ★ 尾部 ramp-down：剩余 chunk 数少于阈值就减半，直到 1 页，避免最后一个 worker 拖尾
		if (pbscanwork->phsw_chunk_size > 1 &&
			pbscanwork->phsw_nallocated > pbscan->phs_nblocks -
			(pbscanwork->phsw_chunk_size * PARALLEL_SEQSCAN_RAMPDOWN_CHUNKS))
			pbscanwork->phsw_chunk_size >>= 1;

		nallocated = pbscanwork->phsw_nallocated =
			pg_atomic_fetch_add_u64(&pbscan->phs_nallocated,
									pbscanwork->phsw_chunk_size);

		/*
		 * Set the remaining number of blocks in this chunk so that subsequent
		 * calls from this worker continue on with this chunk until it's done.
		 */
		pbscanwork->phsw_chunk_remaining = pbscanwork->phsw_chunk_size - 1;
	}

	if (nallocated >= pbscan->phs_nblocks)
		page = InvalidBlockNumber;	/* all blocks have been allocated */
	else
		page = (nallocated + pbscan->phs_startblock) % pbscan->phs_nblocks;

	/*
	 * Report scan location.  Normally, we report the current page number.
	 * When we reach the end of the scan, though, we report the starting page,
	 * not the ending page, just so the starting positions for later scans
	 * doesn't slew backwards.  We only report the position at the end of the
	 * scan once, though: subsequent callers will report nothing.
	 */
	if (pbscan->base.phs_syncscan)
	{
		if (page != InvalidBlockNumber)
			ss_report_location(rel, page);
		else if (nallocated == pbscan->phs_nblocks)
			ss_report_location(rel, pbscan->phs_startblock);
	}

	return page;
}
```

**三个设计点，正好和另外三家形成对照**：

1. **"成块领取"是为了顺序 I/O**：早期实现"每次取下一个页号"，结果每个 worker 拿到的页不连续，OS 检测不到顺序读模式，预读全失效。现在每个 worker 一次领一段连续页，段内顺序扫。
2. **尾部 ramp-down 治"长尾"**：固定 chunk 大小会让最后一个 chunk 被一个 worker 独占，而其他 worker 已经空闲。剩余量进入最后 `PARALLEL_SEQSCAN_RAMPDOWN_CHUNKS` 个 chunk 时把 chunk 减半，反复几次后变成 1 页粒度，剩余工作被摊平。
3. **`phs_nallocated` 会超过 `phs_nblocks`**：`fetch_add` 不检查上界，靠返回值 `>= nblocks` 判断"已分完"，所以计数器必须 64 位（`nblocks` 接近 2^32 时 32 位会回绕）。

对照：MySQL 按 **B+ 树子树**切（逻辑切分，树太浅不切）；DuckDB 按 **row group** 切（物理切分，`MaxThreads` 由行组数决定）；PG 按 **页 chunk** 切（物理切分 + 原子计数器 + 尾部 ramp-down）。三者都在解决同一个问题：**切分粒度要远小于总工作量，但不能小到让调度开销超过扫描本身**。

#### 2.5 `GatherMerge`：保序的代价

`Gather` 不保序，`GatherMerge` 保序——但 worker 侧必须先各自排序（`tuplesort`），leader 侧再做 k 路归并。归并用**二叉堆**维护"哪个 reader 的当前元组最小"：

```c
static TupleTableSlot *
gather_merge_getnext(GatherMergeState *gm_state)
{
	int			i;

	if (!gm_state->gm_initialized)
	{
		/*
		 * First time through: pull the first tuple from each participant, and
		 * set up the heap.
		 */
		gather_merge_init(gm_state);
	}
	else
	{
		/*
		 * Otherwise, pull the next tuple from whichever participant we
		 * returned from last time, and reinsert that participant's index into
		 * the heap, because it might now compare differently against the
		 * other elements of the heap.
		 */
		// ★ 堆顶就是上一轮输出的那个 reader：从它再取一行，然后重新入堆
		i = DatumGetInt32(binaryheap_first(gm_state->gm_heap));

		if (gather_merge_readnext(gm_state, i, false))
			binaryheap_replace_first(gm_state->gm_heap, Int32GetDatum(i));
		else
		{
			/* reader exhausted, remove it from heap */
			(void) binaryheap_remove_first(gm_state->gm_heap);
		}
	}

	if (binaryheap_empty(gm_state->gm_heap))
	{
		/* All the queues are exhausted, and so is the heap */
		gather_merge_clear_tuples(gm_state);
		return NULL;
	}
	else
	{
		/* Return next tuple from whichever participant has the leading one */
		i = DatumGetInt32(binaryheap_first(gm_state->gm_heap));
		return gm_state->gm_slots[i];
	}
}
```

配套的两个优化值得记住：

- **堆里存的是 reader 下标，不是元组**：元组放在 `gm_slots[i]`，堆只比较"每个 reader 当前队头"的排序键，省掉元组拷贝。
- **`load_tuple_array` 批量预取**：不阻塞地从某个 reader 连读最多 `MAX_TUPLE_STORE` 个元组放进它的缓冲数组，下次从缓冲取就不用进队列——把"每行一次共享内存往返"摊薄成"每批一次"。

这就是保序的价格：worker 各自排序（`tuplesort` 的 CPU + 内存/临时文件）+ leader 侧堆归并（每行 `log2(n)` 次比较）+ 预取缓冲（内存）。所以 PG 只在"上层确实需要顺序"（`ORDER BY`、`Merge Join`、有序聚合）时才选 `GatherMerge`，否则用便宜的 `Gather`。

#### 2.6 计划期：并行怎么被选中

`create_gather_path()` 只有在 `compute_parallel_worker()` 判定"值得"时才建 Gather 节点，判据是三层门槛：

1. 表/索引的页数 ≥ `min_parallel_table_scan_size`（默认 8MB）或 `min_parallel_index_scan_size`；
2. worker 数由 `max_parallel_workers_per_gather`（默认 2）封顶，并受 `max_worker_processes` / `max_parallel_workers` 全局配额约束；
3. 代价比较：`parallel_setup_cost`（默认 1000，等价 1000 次随机页读）+ `parallel_tuple_cost`（默认 0.1，每行 0.1 页读）加到并行路径上，只有当"省下的扫描代价"超过这两项时才选 Gather。

`parallel_tuple_cost` 是这套模型的关键：**行要跨进程搬运**，每行都有成本，所以"并行 scan + 上层还要处理大量行"时并行的优势会被摊薄；反之"并行 scan + 强过滤/聚合"（上层行数骤减）最划算。

### 三、DuckDB：morsel-driven

#### 3.1 任务与调度：`Pipeline`、`PipelineTask` 与线程池

DuckDB 没有 Exchange：`Executor` 把计划拆成若干 `Pipeline`（以 sink 为界，sink 是 pipeline breaker，如 hash join build、聚合），每个 pipeline 由 `PipelineTask` 执行，**每个线程一个 task，各自从 source 领取 morsel**。

```cpp
TaskExecutionResult PipelineTask::ExecuteTask(TaskExecutionMode mode) {
	if (!pipeline_executor) {
		pipeline_executor = make_uniq<PipelineExecutor>(pipeline.GetClientContext(), pipeline);
	}

	pipeline_executor->SetTaskForInterrupts(shared_from_this());

	if (mode == TaskExecutionMode::PROCESS_PARTIAL) {
		auto res = pipeline_executor->Execute(PARTIAL_CHUNK_COUNT);

		switch (res) {
		case PipelineExecuteResult::NOT_FINISHED:
			return TaskExecutionResult::TASK_NOT_FINISHED;
		case PipelineExecuteResult::INTERRUPTED:
			return TaskExecutionResult::TASK_BLOCKED;
		case PipelineExecuteResult::FINISHED:
			break;
		}
	} else {
		auto res = pipeline_executor->Execute();

		switch (res) {
		case PipelineExecuteResult::NOT_FINISHED:
			throw InternalException("Execute without limit should not return NOT_FINISHED");
		case PipelineExecuteResult::INTERRUPTED:
			return TaskExecutionResult::TASK_BLOCKED;
		case PipelineExecuteResult::FINISHED:
			break;
		}
	}
	event->FinishTask();
	pipeline_executor.reset();
	return TaskExecutionResult::TASK_FINISHED;
}
```

调度决策在 `Pipeline::Schedule`：

```cpp
void Pipeline::Schedule(shared_ptr<Event> &event) {
	D_ASSERT(ready);
	D_ASSERT(sink);
	Reset();
	if (!ScheduleParallel(event)) {
		// could not parallelize this pipeline: push a sequential task instead
		ScheduleSequentialTask(event);
	}
}

bool Pipeline::ScheduleParallel(shared_ptr<Event> &event) {
	// check if the sink, source and all intermediate operators support parallelism
	if (!sink->ParallelSink()) {
		return false;
	}
	if (!source->ParallelSource()) {
		return false;
	}
	for (auto &op_ref : operators) {
		auto &op = op_ref.get();
		if (!op.ParallelOperator()) {
			return false;
		}
	}
	auto partition_info = sink->RequiredPartitionInfo();
	if (partition_info.batch_index) {
		if (!source->SupportsPartitioning(OperatorPartitionInfo::BatchIndex())) {
			throw InternalException(
			    "Attempting to schedule a pipeline where the sink requires batch index but source does not support it");
		}
	}
	// ★ 并行度 = source 能提供的最大线程数 ∩ sink 能接受的最大线程数 ∩ 线程池大小
	auto max_threads = source_state->MaxThreads();
	auto &scheduler = TaskScheduler::GetScheduler(executor.context);
	auto active_threads = NumericCast<idx_t>(scheduler.NumberOfThreads());
	if (max_threads > active_threads) {
		max_threads = active_threads;
	}
	if (sink && sink->sink_state) {
		max_threads = sink->sink_state->MaxThreads(max_threads);
	}
	if (max_threads > active_threads) {
		max_threads = active_threads;
	}
	return LaunchScanTasks(event, max_threads);
}

bool Pipeline::LaunchScanTasks(shared_ptr<Event> &event, idx_t max_threads) {
	// split the scan up into parts and schedule the parts
	if (max_threads <= 1) {
		// too small to parallelize
		return false;
	}

	// launch a task for every thread
	vector<shared_ptr<Task>> tasks;
	for (idx_t i = 0; i < max_threads; i++) {
		tasks.push_back(make_uniq<PipelineTask>(*this, event));
	}
	event->SetTasks(std::move(tasks));
	return true;
}
```

线程池的循环是标准的任务队列：

```cpp
void TaskScheduler::ExecuteForever(atomic<bool> *marker) {
#ifndef DUCKDB_NO_THREADS
	static constexpr const int64_t INITIAL_FLUSH_WAIT = 500000; // initial wait time of 0.5s (in mus) before flushing

	auto &config = DBConfig::GetConfig(db);
	shared_ptr<Task> task;
	// loop until the marker is set to false
	while (*marker) {
		if (!Allocator::SupportsFlush()) {
			// allocator can't flush, just start an untimed wait
			queue->semaphore.wait();
		} else if (!queue->semaphore.wait(INITIAL_FLUSH_WAIT)) {
			// allocator can flush, we flush this threads outstanding allocations after it was idle for 0.5s
			Allocator::ThreadFlush(allocator_background_threads, allocator_flush_threshold,
			                       NumericCast<idx_t>(requested_thread_count.load()));
			auto decay_delay = Allocator::DecayDelay();
			if (!decay_delay.IsValid()) {
				// no decay delay specified - just wait
				queue->semaphore.wait();
			} else {
				if (!queue->semaphore.wait(UnsafeNumericCast<int64_t>(decay_delay.GetIndex()) * 1000000 -
				                           INITIAL_FLUSH_WAIT)) {
					// in total, the thread was idle for the entire decay delay (note: seconds converted to mus)
					// mark it as idle and start an untimed wait
					Allocator::ThreadIdle();
					queue->semaphore.wait();
				}
			}
		}
		if (queue->Dequeue(task)) {
			auto process_mode = config.options.scheduler_process_partial ? TaskExecutionMode::PROCESS_PARTIAL
			                                                             : TaskExecutionMode::PROCESS_ALL;
			auto execute_result = task->Execute(process_mode);

			switch (execute_result) {
			case TaskExecutionResult::TASK_FINISHED:
			case TaskExecutionResult::TASK_ERROR:
				task.reset();
				break;
			case TaskExecutionResult::TASK_NOT_FINISHED: {
				// task is not finished - reschedule immediately
				auto &token = *task->token;
				queue->Enqueue(token, std::move(task));
				break;
			}
			case TaskExecutionResult::TASK_BLOCKED:
				task->Deschedule();
				task.reset();
				break;
			}
		} else if (queue->GetTasksInQueue() > 0) {
			// failed to dequeue but there are still tasks remaining - signal again to retry
			queue->semaphore.signal(1);
		}
	}
	// this thread will exit, flush all of its outstanding allocations
	if (Allocator::SupportsFlush()) {
		Allocator::ThreadFlush(allocator_background_threads, 0, NumericCast<idx_t>(requested_thread_count.load()));
		Allocator::ThreadIdle();
	}
#else
	throw NotImplementedException("DuckDB was compiled without threads! Background thread loop is not allowed.");
#endif
}
```

#### 3.2 执行循环：`PipelineExecutor::Execute` 与 push 模型

`PipelineTask::ExecuteTask` 只是外壳，真正的推进逻辑在 `PipelineExecutor::Execute`。DuckDB 的算子是 **push 模型**（不是火山 pull）：source 产出一个 chunk，依次推过中间算子，最后推给 sink。循环的每个分支都在处理"从哪里继续"：

```cpp
PipelineExecuteResult PipelineExecutor::Execute(idx_t max_chunks) {
	D_ASSERT(pipeline.sink);
	auto &source_chunk = pipeline.operators.empty() ? final_chunk : *intermediate_chunks[0];
	ExecutionBudget chunk_budget(max_chunks);
	do {
		if (context.client.interrupted) {
			throw InterruptException();
		}

		OperatorResultType result;
		// ★ 全部完成：source 耗尽 + flush 完 + 没有残留 sink chunk + 没有待补输出的算子
		if (exhausted_source && done_flushing && !remaining_sink_chunk && !next_batch_blocked &&
		    in_process_operators.empty()) {
			break;
		} else if (remaining_sink_chunk) {
			// The pipeline was interrupted by the Sink. We should retry sinking the final chunk.
			// ★ 上一次被 sink 阻塞：先把残留 chunk 重推一遍，不重新取数
			result = ExecutePushInternal(final_chunk, chunk_budget);
			D_ASSERT(result != OperatorResultType::HAVE_MORE_OUTPUT);
			remaining_sink_chunk = false;
		} else if (!in_process_operators.empty() && !started_flushing) {
			// Operator(s) in the pipeline have returned `HAVE_MORE_OUTPUT` in the last Execute call
			// the operators have to be called with the same input chunk to produce the rest of the output
			// ★ 某个算子还有输出没吐完：用同一个输入 chunk 继续调用它
			D_ASSERT(source_chunk.size() > 0);
			result = ExecutePushInternal(source_chunk, chunk_budget);
		} else if (exhausted_source && !next_batch_blocked && !done_flushing) {
			// The source was exhausted, try flushing all operators
			// ★ 源已空：flush 有缓存/有状态的算子（如 streaming 聚合、hash join 的未匹配探测）
			auto flush_completed = TryFlushCachingOperators(chunk_budget);
			if (flush_completed) {
				done_flushing = true;
				break;
			} else {
				if (remaining_sink_chunk) {
					return PipelineExecuteResult::INTERRUPTED;
				} else {
					D_ASSERT(chunk_budget.IsDepleted());
					return PipelineExecuteResult::NOT_FINISHED;
				}
			}
		} else if (!exhausted_source || next_batch_blocked) {
			SourceResultType source_result = SourceResultType::BLOCKED;
			if (!next_batch_blocked) {
				// "Regular" path: fetch a chunk from the source and push it through the pipeline
				// ★ 常规路径：向 source 领一个 chunk（领不到就是别人拿走了/数据没了）
				source_chunk.Reset();
				source_result = FetchFromSource(source_chunk);
				if (source_result == SourceResultType::BLOCKED) {
					return PipelineExecuteResult::INTERRUPTED;      // ★ 让出，等事件唤醒
				}
				if (source_result == SourceResultType::FINISHED) {
					exhausted_source = true;
				}
			}

			if (required_partition_info.AnyRequired()) {
				auto next_batch_result = NextBatch(source_chunk, source_result == SourceResultType::HAVE_MORE_OUTPUT);
				next_batch_blocked = next_batch_result == SinkNextBatchType::BLOCKED;
				if (next_batch_blocked) {
					return PipelineExecuteResult::INTERRUPTED;
				}
			}

			if (exhausted_source && source_chunk.size() == 0) {
				continue;
			}

			result = ExecutePushInternal(source_chunk, chunk_budget);
		} else {
			throw InternalException("Unexpected state reached in pipeline executor");
		}

		// SINK INTERRUPT
		if (result == OperatorResultType::BLOCKED) {
			remaining_sink_chunk = true;
			return PipelineExecuteResult::INTERRUPTED;
		}

		if (result == OperatorResultType::FINISHED) {
			break;
		}
	} while (chunk_budget.Next());

	if ((!exhausted_source || !done_flushing) && !IsFinished()) {
		return PipelineExecuteResult::NOT_FINISHED;
	}

	return PushFinalize();
}

PipelineExecuteResult PipelineExecutor::Execute() {
	return Execute(NumericLimits<idx_t>::Maximum());
}
```

算子链的推进在 `ExecutePushInternal`：一个 chunk 从第一个算子推到 sink，直到某一步返回 `HAVE_MORE_OUTPUT`（还要再吐）或 `BLOCKED`（sink 满了）：

```cpp
OperatorResultType PipelineExecutor::ExecutePushInternal(DataChunk &input, ExecutionBudget &chunk_budget,
                                                         idx_t initial_idx) {
	D_ASSERT(pipeline.sink);
	if (input.size() == 0) { // LCOV_EXCL_START
		return OperatorResultType::NEED_MORE_INPUT;
	} // LCOV_EXCL_STOP

	// this loop will continuously push the input chunk through the pipeline as long as:
	// - the OperatorResultType for the Execute is HAVE_MORE_OUTPUT
	// - the Sink doesn't block
	// - the ExecutionBudget has not been depleted
	OperatorResultType result = OperatorResultType::HAVE_MORE_OUTPUT;
	do {
		// Note: if input is the final_chunk, we don't do any executing, the chunk just needs to be sinked
		if (&input != &final_chunk) {
			final_chunk.Reset();
			// Execute and put the result into 'final_chunk'
			// ★ 把 input 沿算子链推到 final_chunk（内部按算子顺序逐个 Execute）
			result = Execute(input, final_chunk, initial_idx);
			if (result == OperatorResultType::FINISHED) {
				return OperatorResultType::FINISHED;
			}
		} else {
			result = OperatorResultType::NEED_MORE_INPUT;
		}
		auto &sink_chunk = final_chunk;
		if (sink_chunk.size() > 0) {
			StartOperator(*pipeline.sink);
			D_ASSERT(pipeline.sink);
			D_ASSERT(pipeline.sink->sink_state);
			OperatorSinkInput sink_input {*pipeline.sink->sink_state, *local_sink_state, interrupt_state};

			auto sink_result = Sink(sink_chunk, sink_input);

			EndOperator(*pipeline.sink, nullptr);

			// ★ sink 阻塞：把这个 chunk 留在 final_chunk，下次重试（不丢数据）
			if (sink_result == SinkResultType::BLOCKED) {
				return OperatorResultType::BLOCKED;
			} else if (sink_result == SinkResultType::FINISHED) {
				FinishProcessing();
				return OperatorResultType::FINISHED;
			}
		}
		if (result == OperatorResultType::NEED_MORE_INPUT) {
			return OperatorResultType::NEED_MORE_INPUT;
		}
	} while (chunk_budget.Next());
	return result;
}
```

**`ExecutionBudget` 是"主动让位"机制**：每个 `PipelineTask` 一次最多推进 `max_chunks` 个 chunk（`scheduler_process_partial` 打开时用一个小配额），配额用完就返回 `NOT_FINISHED`，任务被重新入队。这样长流水线不会霸占一个线程，其他任务的延迟更可控——相当于用户态的时间片轮转。

#### 3.3 morsel 怎么被领取

DuckDB 的并行度由 source 决定，而表的 source 并行度由**行组数**决定：

```cpp
idx_t DataTable::MaxThreads(ClientContext &context) const {
	idx_t row_group_size = GetRowGroupSize();
	idx_t parallel_scan_vector_count = row_group_size / STANDARD_VECTOR_SIZE;
	if (ClientConfig::GetConfig(context).verify_parallelism) {
		parallel_scan_vector_count = 1;          // ★ 测试模式：粒度缩到一个向量
	}
	idx_t parallel_scan_tuple_count = STANDARD_VECTOR_SIZE * parallel_scan_vector_count;
	return GetTotalRows() / parallel_scan_tuple_count + 1;
}
```

真正的领取在 `RowGroupCollection::NextParallelScan`——**用一把锁保护共享游标**，每次取一个行组（或测试模式下一个向量）：

```cpp
bool RowGroupCollection::NextParallelScan(ClientContext &context, ParallelCollectionScanState &state,
                                          CollectionScanState &scan_state) {
	while (true) {
		idx_t vector_index;
		idx_t max_row;
		RowGroupCollection *collection;
		RowGroup *row_group;
		{
			// select the next row group to scan from the parallel state
			lock_guard<mutex> l(state.lock);      // ★ 全局共享游标：所有线程抢同一把锁
			if (!state.current_row_group || state.current_row_group->count == 0) {
				// no more data left to scan
				break;
			}
			collection = state.collection;
			row_group = state.current_row_group;
			if (ClientConfig::GetConfig(context).verify_parallelism) {
				// ★ 测试并行正确性时按向量切，制造更细的交错
				vector_index = state.vector_index;
				max_row = state.current_row_group->start +
				          MinValue<idx_t>(state.current_row_group->count,
				                          STANDARD_VECTOR_SIZE * state.vector_index + STANDARD_VECTOR_SIZE);
				D_ASSERT(vector_index * STANDARD_VECTOR_SIZE < state.current_row_group->count);
				state.vector_index++;
				if (state.vector_index * STANDARD_VECTOR_SIZE >= state.current_row_group->count) {
					state.current_row_group = state.GetNextRowGroup(*row_groups, row_group).get();
					state.vector_index = 0;
				}
			} else {
				// ★ 生产模式：一次领整个行组，本地顺序扫完
				state.processed_rows += state.current_row_group->count;
				vector_index = 0;
				max_row = state.current_row_group->start + state.current_row_group->count;
				state.current_row_group = state.GetNextRowGroup(*row_groups, row_group).get();
			}
			max_row = MinValue<idx_t>(max_row, state.max_row);
			scan_state.batch_index = ++state.batch_index;   // ★ 序：同一次查询内单调递增
		}
		D_ASSERT(collection);
		D_ASSERT(row_group);

		// initialize the scan for this row group
		// ★ 锁外初始化本行组的扫描（可能因过滤全部被跳过）
		bool need_to_scan =
		    InitializeScanInRowGroup(context, scan_state, *collection, *row_group, vector_index, max_row);
		if (!need_to_scan) {
			// skip this row group
			continue;
		}
		return true;
	}
	// ★ 已无行组可领：把当前 batch_index 传给 scan_state，让上层知道"没有下一批了"
	lock_guard<mutex> l(state.lock);
	scan_state.batch_index = state.batch_index;
	return false;
}
```

三个要点：

- **锁保护的共享游标**，而不是原子计数器：领取动作是"取一个行组 + 推进游标 + 分配 batch_index"三步，必须原子完成；用小临界区换实现简单，代价是线程数很高时会在这把锁上串行。
- **morsel 的粒度 = row group（约 12 万行）**，一整个行组由一个线程扫完，避免跨线程切页；`verify_parallelism` 时缩到 2048 行，是为了让交错的边界更密集、更容易暴露并行正确性问题。
- **`batch_index` 不是行号，是"批次序"**：sink 若要求有序（如 `ORDER BY` 的 batch 模式），靠它判断哪个批次先来。

#### 3.4 与 Exchange 模型的本质区别

- **没有跨线程行传输**：morsel 的每一行都在同一个线程里走完 source→operators→sink，线程间只共享 sink 的全局状态（如 hash 表的 partition）和 source 的共享进度（`ParallelCollectionScanState` 那把锁保护的游标）。
- **并行度由 source 决定**：`source_state->MaxThreads()` 通常等于"行组数"（row group / morsel 数），表太小就只有 1，`LaunchScanTasks` 直接返回 false 退化为串行。
- **pipeline breaker 是天然的 barrier**：hash join build 完才能 probe，所以 pipeline 之间是"事件依赖"（`Event`/`PipelineEvent`），不是 Exchange 那样的持续数据流。

### 四、OceanBase PX：跨机 DFO

OB 的并行单元不是"一个算子"，而是 **DFO（Data Flow Operation）**——一棵被 `PX_COORD` 切开、可以下发到不同 observer 上执行的子计划。整体是三层：

```
QC（ObPxCoordOp，接收 SQL 的协调者）
 ├─ ObDfoMgr 把计划拆成 DFO 树（父子关系 = Exchange 的上下游）
 ├─ ObDfoScheduler 逐个下发 DFO：建 DTL channel → 分配 branch_id → RPC 给 SQC
 └─ 汇总 SQC 回传的行 + 收集错误/统计
        │
        ▼  RPC（ObPxSqcHandler 在目标 observer 上接收）
SQC（每个 observer 一个执行体）
 └─ 本地 DFO 实例：ObGranuleIterator 领 granule → 表扫描 → PX_TRANSMIT 发出
        │
        ▼  DTL channel（网络或共享内存）
下游 SQC/QC：PX_RECEIVE / PX_MS_COORD 收行
```

#### 4.1 DFO 下发：`ObSerialDfoScheduler::do_schedule_dfo`

```cpp
int ObSerialDfoScheduler::do_schedule_dfo(ObExecContext &ctx, ObDfo &dfo) const
{
  int ret = OB_SUCCESS;
  ObIArray<ObPxSqcMeta> &sqcs = dfo.get_sqcs();
  LOG_TRACE("Dfo's sqcs count", K(dfo), "sqc_count", sqcs.count());

  ObSQLSessionInfo *session = NULL;
  if (OB_SUCC(ret)) {
    if (OB_UNLIKELY(NULL == (session = ctx.get_my_session()))) {
      ret = OB_ERR_UNEXPECTED;
      LOG_WARN("NULL ptr session", K(ret));
    }
  }

  // 0. 分配 QC-SQC 通道信息
  // ★ 每个 SQC 一对 channel：QC 端是消费端，SQC 端是生产端
  ARRAY_FOREACH_X(sqcs, idx, cnt, OB_SUCC(ret)) {
    ObPxSqcMeta &sqc = sqcs.at(idx);
    ObDtlChannelInfo &qc_ci = sqc.get_qc_channel_info();
    ObDtlChannelInfo &sqc_ci = sqc.get_sqc_channel_info();
    const ObAddr &sqc_exec_addr = sqc.get_exec_addr();
    const ObAddr &qc_exec_addr = sqc.get_qc_addr();
    if (OB_FAIL(ObDtlChannelGroup::make_channel(session->get_effective_tenant_id(),
                                                sqc_exec_addr, /* producer exec addr */
                                                qc_exec_addr, /* consumer exec addr */
                                                sqc_ci /* producer */,
                                                qc_ci /* consumer */))) {
      LOG_WARN("fail make channel for QC-SQC", K(ret));
    } else {
      LOG_TRACE("Make a new channel for qc & sqc",
                K(idx), K(cnt), K(sqc_ci), K(qc_ci), K(sqc_exec_addr), K(qc_exec_addr));
    }
  }

  int64_t thread_id = GETTID();
  // 1. 链接 QC-SQC 通道
  ARRAY_FOREACH_X(sqcs, idx, cnt, OB_SUCC(ret)) {
    ObPxSqcMeta &sqc = sqcs.at(idx);
    ObDtlChannelInfo &ci = sqc.get_qc_channel_info();
    ObDtlChannel *ch = NULL;
    // ObDtlChannelGroup::make_channel 中已经填充好了 ci 的属性
    // 所以 link_channel 知道应该以何种方式建立 channel
    if (OB_FAIL(ObDtlChannelGroup::link_channel(ci, ch))) {
      LOG_WARN("fail link channel", K(ci), K(ret));
    } else if (OB_ISNULL(ch)) {
      ret = OB_ERR_UNEXPECTED;
      LOG_WARN("fail add qc channel", K(ret));
    } else {
      ch->set_qc_owner();
      ch->set_thread_id(thread_id);
      // ★ channel 注册进 QC 的消息循环：后续 SQC 的控制消息（进度、错误、结束）都从这里收
      (void)coord_info_.msg_loop_.register_channel(*ch);
      sqc.set_qc_channel(ch);
      LOG_TRACE("link qc-sqc channel and registered to qc msg loop. ready to receive sqc ctrl msg",
                K(idx), K(cnt), K(*ch), K(dfo), K(sqc));
    }
  }

  // 2. allocate branch_id for DML: replace, insert update, select for update
  // ★ 跨机并行写必须给每个 SQC 一段互不冲突的自增区间，否则并发插入会撞 PK
  if (OB_SUCC(ret) && dfo.has_need_branch_id_op()) {
    ARRAY_FOREACH_X(sqcs, idx, cnt, OB_SUCC(ret)) {
      int16_t branch_id = 0;
      const int64_t max_task_count = sqcs.at(idx).get_max_task_count();
      if (OB_FAIL(ObSqlTransControl::alloc_branch_id(ctx, max_task_count, branch_id))) {
        LOG_WARN("alloc branch id fail", KR(ret), K(max_task_count));
      } else {
        sqcs.at(idx).set_branch_id_base(branch_id);
        LOG_TRACE("alloc branch id", K(max_task_count), K(branch_id), K(sqcs.at(idx)));
      }
    }
  }

  if (OB_SUCC(ret)) {
    if (OB_FAIL(dispatch_sqcs(ctx, dfo, sqcs))) {
      LOG_WARN("fail to dispatch sqc", K(ret));
    }
  }

  // ★ 无论成功失败都标记 scheduled：避免重试时重复下发（幂等性靠状态机保证）
  dfo.set_scheduled();
  return ret;
}
```

四个与单机实现不同的点：

- **channel 是显式资源**：`make_channel` 决定走网络还是共享内存（同机），`link_channel` 真正建立；DTL（Data Transmission Layer）把"跨 observer 传行"抽象成 channel，而不是 PG 的 `shm_mq`。
- **`branch_id` 解决跨机自增冲突**：DML 的并行插入需要预分配自增区间，这是单机并行（PG/DuckDB）不需要处理的分布式问题。
- **`set_scheduled()` 无条件执行**：即使下发失败也标记已调度，让状态机进入"已尝试"，重试由上层 DFO 调度策略决定。
- **QC 与 SQC 是 RPC 关系**，QC 不直接读数据，只做调度与汇总；这与 PG 的 leader "自己也参与扫描" 截然不同。

#### 4.2 并行粒度：`ObGranulePump` 的两种发放模式

OB 的扫描粒度是 **granule**（分区 + 一段 range），由 GI（Granule Iterator）向 pump 领取。pump 支持两种模式，**按数据分布特征选择**：

```cpp
int ObGranulePump::fetch_granule_task(const ObGITaskSet *&res_task_set,
                                      int64_t &pos,
                                      int64_t worker_id,
                                      uint64_t tsc_op_id,
                                      uint64_t fetched_task_cnt,
                                       ObGranuleSplitterType splitter_type)
{
  int ret = OB_SUCCESS;
  /*try get gi task*/
  LOG_DEBUG("fetch granule task from granule pump");
  if (GIT_UNINITIALIZED == splitter_type) {
    ret = OB_NOT_INIT;
    LOG_WARN("granule pump is not init", K(ret));
  } else if (worker_id < 0) {
    ret = OB_ERR_UNEXPECTED;
    LOG_WARN("thread_id out of range", K(ret), K(worker_id));
  } else {
    switch(splitter_type) {
    // ★ 亲和模式：每个 worker 有自己私有的 taskset（按分区亲和性预分），无竞争
    case GIT_AFFINITY:
    case GIT_ACCESS_ALL:
    case GIT_FULL_PARTITION_WISE:
    case GIT_PARTITION_WISE_WITH_AFFINITY:
      if (OB_FAIL(fetch_granule_by_worker_id(res_task_set, pos, worker_id, tsc_op_id))) {
        if (ret != OB_ITER_END) {
          LOG_WARN("fetch granule by worker id failed", K(ret));
        }
      }
      break;
    // ★ 共享池模式：所有 worker 抢同一个 taskset，自旋锁保护，靠"配额"防抢跑
    case GIT_RANDOM:
      if (OB_FAIL(fetch_granule_from_shared_pool(res_task_set, pos, tsc_op_id, fetched_task_cnt))) {
        if (ret != OB_ITER_END) {
          LOG_WARN("fetch granule from shared pool failed", K(ret));
        }
      }
      break;
    default:
      ret = OB_ERR_UNEXPECTED;
      LOG_WARN("unexpected type", K(ret), K(splitter_type));
    }
  }
  return ret;
}
```

共享池模式的核心在"公平配额"：

```cpp
int ObGranulePump::fetch_granule_from_shared_pool(const ObGITaskSet *&res_task_set,
                                                  int64_t &pos,
                                                  uint64_t tsc_op_id,
                                                  uint64_t fetched_task_cnt)
{
  int ret = OB_SUCCESS;
  GITaskArrayItem *taskset_array_item = nullptr;
  if (OB_FAIL(find_taskset_by_tsc_id(tsc_op_id, taskset_array_item))) {
    LOG_WARN("the tsc_op_id do not have task set", K(ret), K(tsc_op_id));
  } else if (OB_ISNULL(taskset_array_item)) {
    ret = OB_ERR_UNEXPECTED;
    LOG_WARN("the taskset_array is null", K(ret));
  } else if (taskset_array_item->no_more_task_from_shared_pool_) {
    // when worker threads count >> shared task count, it performs better
    ret = OB_ITER_END;
  } else {
    ObLockGuard<ObSpinLock> lock_guard(lock_);        // ★ 自旋锁：临界区极短
    ObGITaskArray *taskset_array = &(taskset_array_item->taskset_array_);
    if (taskset_array_item->no_more_task_from_shared_pool_) {
      ret = OB_ITER_END;
    } else if (taskset_array->count() < OB_GRANULE_SHARED_POOL_POS + 1) {
      ret = OB_ERR_UNEXPECTED;
      LOG_WARN("taskset array count is invalid", K(ret), K(taskset_array->count()));
    } else {
      res_task_set = &taskset_array->at(OB_GRANULE_SHARED_POOL_POS);
      ObGITaskSet &taskset = taskset_array->at(OB_GRANULE_SHARED_POOL_POS);
      if (parallelism_ > 0 && fetched_task_cnt > 0) {
        bool last_finish_thread = finished_cnt_ == parallelism_ - 1;
        // ★ 每个线程最多领 "总数/并行度 向上取整" 个，防止先跑的线程把任务抢光
        if (!last_finish_thread &&
            fetched_task_cnt >= ((taskset.task_count_ + parallelism_ - 1) / parallelism_)) {
          ret = OB_ITER_END;
          finished_cnt_++;
          LOG_TRACE("return iter end to make GI tasks allocated evenly.");
        }
      }
      if (OB_FAIL(ret)) {
      } else if (OB_FAIL(taskset.get_next_gi_task_pos(pos))) {
        if (OB_ITER_END != ret) {
          LOG_WARN("fail to get next gi task pos", K(ret));
        } else {
          taskset_array_item->no_more_task_from_shared_pool_ = true;
          finished_cnt_ = (finished_cnt_ + 1) % parallelism_;
        }
      } else {
        LOG_TRACE("get GI task", K(taskset), K(ret));
      }
    }
  }
  return ret;
}
```

**"亲和 + 配额"是 MPP 特有的权衡**：分区表下按分区亲和性预分 taskset（`GIT_AFFINITY`），让每个 worker 只扫本地分区，避免跨机拉数据；分区不均衡时退回共享池（`GIT_RANDOM`），用"每人最多领 `ceil(total/parallelism)` 个"的配额保证均匀——**配额用完就返回 `OB_ITER_END`，让线程提前退出而不是抢光任务**。这是 PG 的原子 chunk、DuckDB 的锁保护游标都没有的一层"跨机公平性"考虑。

### 五、ClickHouse：Processor 图与事件驱动调度

CH 没有"计划树"意义上的执行器，而是把查询编译成 **Processor 图**：每个 processor 有若干 input/output port，通过 `Pipe` 串成链，`PipelineExecutor` 把多个 Pipe 合并成一张 DAG（`ExecutingGraph`）。

#### 5.1 线程模型：`executeImpl` 与 `executeStepImpl`

```cpp
void PipelineExecutor::executeImpl(size_t num_threads, bool concurrency_control)
{
    initializeExecution(num_threads, concurrency_control);

    try
    {
        if (num_threads > 1)
        {
            {
                std::lock_guard lock(spawn_mutex);
                // Start at least one thread, could block to acquire the first CPU slot
                // ★ 主线程先拿到一个 CPU slot，再按需 spawn 其余线程
                spawnThreads(cpu_slots->acquire());
            }
            tasks.processAsyncTasks();
            pool->wait();
        }
        else
        {
            auto slot = cpu_slots->acquire();
            tasks.upscale(slot->slot_id);
            executeSingleThread(slot->slot_id, slot.get());
        }
    }
    catch (...)
    {
        tryLogCurrentException(__PRETTY_FUNCTION__);

        cancel(ExecutionStatus::Exception);
        if (pool)
            pool->wait();

        throw;
    }
}
```

每个线程的主循环是"取任务 → 执行 → `updateNode` 重新计算邻居状态 → 把就绪邻居入队"：

```cpp
void PipelineExecutor::executeStepImpl(size_t thread_num, IAcquiredSlot * cpu_slot, std::atomic_bool * yield_flag)
{
#ifndef NDEBUG
    Stopwatch total_time_watch;
#endif

    CPUHelper cpu_helper(cpu_slot);

    auto & context = tasks.getThreadContext(thread_num);
    bool yield = false;

    while (!tasks.isFinished() && !yield)
    {
        /// First, find any processor to execute.
        while (!tasks.isFinished() && !context.hasTask())
            tasks.tryGetTask(context);           // ★ 无锁/低竞争队列里取一个就绪 processor

        while (!tasks.isFinished() && context.hasTask() && !yield)
        {
            if (!context.executeTask())
                cancel(ExecutionStatus::Exception);

            if (tasks.isFinished())
                break;

            if (!checkTimeLimitSoft())
                break;

#ifndef NDEBUG
            Stopwatch processing_time_watch;
#endif

            /// Try to execute neighbour processor.
            ExecutorTasks::SpawnStatus spawn_status = ExecutorTasks::DO_NOT_SPAWN;
            {
                Queue queue;
                Queue async_queue;

                /// Prepare processor after execution.
                // ★ 执行完一个 processor 后，只更新它周围节点的状态（事件驱动，不是整体重扫）
                auto status = graph->updateNode(context.getProcessorID(), queue, async_queue);
                if (status == ExecutingGraph::UpdateNodeStatus::Exception)
                    cancel(ExecutionStatus::Exception);

                /// Push other tasks to global queue.
                if (status == ExecutingGraph::UpdateNodeStatus::Done)
                    spawn_status = tasks.pushTasks(queue, async_queue, context);
            }

#ifndef NDEBUG
            context.processing_time_ns += processing_time_watch.elapsed();
#endif

            /// Upscaling.
            // ★ 队列里积压的任务多 → 动态加线程（最多到 max_threads）
            if (pool && spawn_status == ExecutorTasks::SHOULD_SPAWN)
            {
                // Only allow one thread to spawn, if someone is already spawning threads, just skip.
                if (spawn_mutex.try_lock())
                {
                    try
                    {
                        std::lock_guard lock(spawn_mutex, std::adopt_lock);
                        spawnThreads({});
                    }
                    catch (...)
                    {
                        /// spawnThreads can throw an exception, for example CANNOT_SCHEDULE_TASK.
                        /// We should cancel execution properly before rethrow.
                        cancel(ExecutionStatus::Exception);
                        throw;
                    }
                }
            }

            /// Preemption and downscaling.
            // ★ CPU slot 租约到期 → 归还 slot（可能被别的查询抢走），线程退出
            if (cpu_helper.isRenewNeeded()) // Check if preemption is enabled (see `cpu_slot_preemption` server setting)
            {
                try
                {
                    // Preemption point. Renewal could block execution due to CPU overload.
                    // It may trigger callbacks to tasks.preempt() and tasks.resume()
                    if (!cpu_helper.renew())
                    {
                        tasks.downscale(cpu_helper.id());
                        yield = true;
                        break; // Downscaling. Unable to renew the lease - thread should stop (but could be rerun later).
                    }
                }
                catch (...)
                {
                    /// renew() can throw an exception, for example RESOURCE_ACCESS_DENIED.
                    /// We should cancel execution properly before rethrow.
                    cancel(ExecutionStatus::Exception);
                    throw;
                }
            }

            /// We have executed single processor. Check if we need to yield execution.
            if (yield_flag && *yield_flag)
                yield = true;
        }
    }

#ifndef NDEBUG
    context.total_time_ns += total_time_watch.elapsed();
    context.wait_time_ns = context.total_time_ns - context.execution_time_ns - context.processing_time_ns;
#endif
}
```

#### 5.2 状态机：`ExecutingGraph::updateNode`

`updateNode` 是 CH 调度的心脏：它从"刚执行完的节点"出发，沿边扩散，把受影响的上/下游节点重新 `prepare()`，并按返回状态决定"入就绪队列 / 进异步队列 / 标记完成 / 展开 pipeline"。

```cpp
ExecutingGraph::UpdateNodeStatus ExecutingGraph::updateNode(uint64_t pid, Queue & queue, Queue & async_queue)
{
    boost::container::devector<Edge *> updated_edges;
    boost::container::devector<uint64_t> updated_processors;
    updated_processors.push_back(pid);

    std::shared_lock read_lock(nodes_mutex);

    while (!updated_processors.empty() || !updated_edges.empty())
    {
        std::optional<std::unique_lock<std::mutex>> stack_top_lock;

        if (updated_processors.empty())
        {
            auto * edge = updated_edges.front();
            updated_edges.pop_front();

            /// Here we have ownership on edge, but node can be concurrently accessed.

            auto & node = *nodes[edge->to];

            std::unique_lock lock(node.status_mutex);

            ExecutingGraph::ExecStatus status = node.status;

            if (status != ExecutingGraph::ExecStatus::Finished)
            {
                if (edge->backward)
                    node.updated_output_ports.push_back(edge->output_port_number);
                else
                    node.updated_input_ports.push_back(edge->input_port_number);

                if (status == ExecutingGraph::ExecStatus::Idle)
                {
                    node.status = ExecutingGraph::ExecStatus::Preparing;
                    updated_processors.push_front(edge->to);
                    stack_top_lock = std::move(lock);
                }
                else
                    nodes[edge->to]->processor->onUpdatePorts();   // ★ 已在运行：只通知端口变化
            }
        }

        if (!updated_processors.empty())
        {
            pid = updated_processors.front();
            updated_processors.pop_front();

            /// In this method we have ownership on node.
            auto & node = *nodes[pid];

            bool need_expand_pipeline = false;

            if (!stack_top_lock)
                stack_top_lock.emplace(node.status_mutex);

            {
#ifndef NDEBUG
                Stopwatch watch;
#endif

                std::unique_lock<std::mutex> lock(std::move(*stack_top_lock));

                try
                {
                    auto & processor = *node.processor;
                    const auto last_status = node.last_processor_status;
                    // ★ 只调 prepare()，不执行：processor 自己决定要输入、要输出、还是可以跑
                    IProcessor::Status status = processor.prepare(node.updated_input_ports, node.updated_output_ports);
                    node.last_processor_status = status;
                    if (status == IProcessor::Status::Finished && CurrentThread::getGroup())
                        CurrentThread::getGroup()->memory_spill_scheduler->remove(&processor);

                    if (profile_processors)
                    {
                        /// NeedData
                        if (last_status != IProcessor::Status::NeedData && status == IProcessor::Status::NeedData)
                        {
                            processor.input_wait_watch.restart();
                        }
                        else if (last_status == IProcessor::Status::NeedData && status != IProcessor::Status::NeedData)
                        {
                            processor.input_wait_elapsed_ns += processor.input_wait_watch.elapsedNanoseconds();
                        }

                        /// PortFull
                        if (last_status != IProcessor::Status::PortFull && status == IProcessor::Status::PortFull)
                        {
                            processor.output_wait_watch.restart();
                        }
                        else if (last_status == IProcessor::Status::PortFull && status != IProcessor::Status::PortFull)
                        {
                            processor.output_wait_elapsed_ns += processor.output_wait_watch.elapsedNanoseconds();
                        }
                    }
                }
                catch (...)
                {
                    node.exception = std::current_exception();
                    return UpdateNodeStatus::Exception;
                }

#ifndef NDEBUG
                node.preparation_time_ns += watch.elapsed();
#endif

                node.updated_input_ports.clear();
                node.updated_output_ports.clear();

                switch (*node.last_processor_status)
                {
                    case IProcessor::Status::NeedData:
                    case IProcessor::Status::PortFull:
                    {
                        node.status = ExecutingGraph::ExecStatus::Idle;   // ★ 等数据/等消费，睡觉
                        break;
                    }
                    case IProcessor::Status::Finished:
                    {
                        node.status = ExecutingGraph::ExecStatus::Finished;
                        break;
                    }
                    case IProcessor::Status::Ready:
                    {
                        node.status = ExecutingGraph::ExecStatus::Executing;
                        queue.push(&node);                                // ★ 进就绪队列，等工作线程来跑
                        break;
                    }
                    case IProcessor::Status::Async:
                    {
                        node.status = ExecutingGraph::ExecStatus::Executing;
                        async_queue.push(&node);                          // ★ 异步任务队列（如 IO）
                        break;
                    }
                    case IProcessor::Status::ExpandPipeline:
                    {
                        need_expand_pipeline = true;                      // ★ 运行期长出新算子（如 hash join 转 probe）
                        break;
                    }
                }

                if (!need_expand_pipeline)
                {
                    /// If you wonder why edges are pushed in reverse order,
                    /// it is because updated_edges is a stack, and we prefer to get from stack
                    /// input ports firstly, and then outputs, both in-order.
                    ///
                    /// Actually, there should be no difference in which order we process edges.
                    /// However, some tests are sensitive to it (e.g. something like SELECT 1 UNION ALL 2).
                    /// Let's not break this behaviour so far.

                    for (auto it = node.post_updated_output_ports.rbegin(); it != node.post_updated_output_ports.rend(); ++it)
                    {
                        auto * edge = static_cast<ExecutingGraph::Edge *>(*it);
                        updated_edges.push_front(edge);
                        edge->update_info.trigger();                      // ★ 唤醒等在边上的 processor
                    }

                    for (auto it = node.post_updated_input_ports.rbegin(); it != node.post_updated_input_ports.rend(); ++it)
                    {
                        auto * edge = static_cast<ExecutingGraph::Edge *>(*it);
                        updated_edges.push_front(edge);
                        edge->update_info.trigger();
                    }

                    node.post_updated_input_ports.clear();
                    node.post_updated_output_ports.clear();
                }
            }

            if (need_expand_pipeline)
            {
                // We do not need to upgrade lock atomically, so we can safely release shared_lock and acquire unique_lock
                read_lock.unlock();
                {
                    std::unique_lock lock(nodes_mutex);
                    auto status = expandPipeline(updated_processors, pid);
                    if (status != UpdateNodeStatus::Done)
                        return status;
                }
                read_lock.lock();

                /// Add itself back to be prepared again.
                updated_processors.push_front(pid);
            }
        }
    }

    return UpdateNodeStatus::Done;
}
```

**CH 与前三家的根本差异**：

- **调度单位是 processor，不是"任务分片"**：一个 processor 只做一小段工作（读一块、算一块、写一块），`prepare()` 返回 `Ready` 才进队列。这天然支持"运行期改变执行图"（`ExpandPipeline`），而 PG/DuckDB 的计划在执行期是固定的。
- **背压靠 port 状态**：`PortFull` 表示输出端口满，`NeedData` 表示输入端口空，两者都让节点变 `Idle`；上游 `Ready` 才能继续。没有显式队列长度控制，但语义等价于"队列满即停"。
- **CPU slot 租约**：`cpu_helper.renew()` 是查询级 CPU 配额（`cpu_slot_preemption`），续不上就 `downscale` 退出线程——这是多租户下"并行度可被抢占"的实现，PG/MySQL/DuckDB 都没有对应机制。

---

## ★ 本机制里的工程实现技法

### 1. 惰性切分 + 惰性启动（MySQL / PG）

MySQL 的 `Ctx::split` 只在 worker 取到任务时才拆；PG 的 `ExecGather` 在第一次 `Read()` 才建 DSM 和 worker。两者都是同一个原则：**并行的固定成本只在真正需要时支付**。反例是"计划期就切好 N 个任务"——表小的时候会切出一堆空任务，反而更慢。

### 2. work-stealing 队列（MySQL / DuckDB / OB Granule）

MySQL 用"全局队列 + 惰性 split"实现：任务粒度不均匀时，先完成的线程会继续 dequeue，天然负载均衡。DuckDB 用"锁保护的共享游标"发 morsel（`RowGroupCollection::NextParallelScan`），粒度固定为行组，靠线程数上限封顶。OB 的 granule pump 最复杂：**亲和模式**下每个 worker 有私有 taskset（无竞争），**共享池模式**下用自旋锁 + "每人最多领 ceil(总数/并行度) 个"的配额，防止先跑的线程把任务抢光。四者的共同点：**切分粒度必须远小于总工作量**，否则尾部效应（最后一个大任务拖慢整体）会吃掉并行收益；差别在于"公平性"要花多少机制成本。

### 3. 错误传播与快速失败（MySQL / PG）

MySQL 用 `std::atomic<dberr_t> m_err` + `os_event` 广播：任一 worker 出错立刻置全局错误，其他线程在循环条件里看到就退出，`run()` 统一返回第一个错误。PG 用 `WaitForParallelWorkersToFinish` + `ParallelWorkerError`，worker 崩溃会以 `ERROR` 形式抛给 leader。要点：**并行框架必须保证"一个失败不会让其他线程永远阻塞"**，所以退出条件里都要带 `is_error_set()`。

### 4. 顺序性的显式建模（PG）

`Gather` 不保序，`GatherMerge` 才保序——把"要不要顺序"变成计划里一个可选节点，而不是执行器的隐式行为。这样优化器可以按"上层是否在意顺序"（`ORDER BY`、`Merge Join`、`WindowAgg` 的输入要求）自由选择，代价也能算清楚（每个 worker 排序 + 归并）。MySQL 若要做并行，这一层同样绕不开：行序在火山模型里是隐式契约，一旦并行就必须显式化。

### 5. 资源上限的"先到先得 + 退化"（MySQL / PG）

MySQL 的 `Parallel_reader::MAX_THREADS=256` 是单会话上限（官方文档把它同时说明为全实例上限），用完就 `m_sync=true` 走单线程；PG 的 `max_parallel_workers` 用完则 `nworkers_launched=0`，Gather 退化为 leader 本地执行。**并行失败必须是"性能退化"而不是"查询失败"**——这是所有生产级实现的共同底线。

### 6. 运行期改变执行图（ClickHouse `ExpandPipeline`）

CH 的 `updateNode` 允许 processor 的 `prepare()` 返回 `ExpandPipeline`，由 `expandPipeline()` 在运行期插入新算子（典型是 hash join 从"只 build"切到"build 完开始 probe"，或 `ConvertingAggregatedToChunksTransform` 追加汇总算子）。其他三家的计划在执行期是固定的：PG 的 Gather 子树、DuckDB 的 pipeline、OB 的 DFO 在执行期都不会再长出新算子。代价是 CH 必须为节点数组加锁（`nodes_mutex` 共享/独占切换），实现复杂度显著更高。

### 7. CPU 租约与可抢占并行（ClickHouse）

`CPUHelper::renew()` 把"线程占用 CPU"变成**有租期的资源**：租约续不上就 `downscale` 退出线程。这让并行度成为可被系统抢占的软配额，而不是"起了多少个线程就一直占着"。PG/MySQL/DuckDB 都是"起了就是起了"（PG 的 worker 进程、MySQL 的 pread 线程、DuckDB 的线程池），没有查询级的 CPU 抢占语义——这是 ClickHouse 面向多租户分析场景的独有设计。

---

## 可观测性

| 系统 | 观测手段 |
|---|---|
| MySQL | 无查询并行可观测项。InnoDB 并行读：`SHOW STATUS` 无专用计数器，靠 `performance_schema.threads` 看 `parallel_read_thread` 线程；`innodb_parallel_read_threads` 是会话变量，可 `SET LOCAL` 对比 `COUNT(*)` 耗时 |
| PostgreSQL | `EXPLAIN (ANALYZE)` 的 `Gather` 节点显示 `Workers Planned` / `Workers Launched`；`pg_stat_activity` 里 `backend_type='parallel worker'`；`EXPLAIN (VERBOSE)` 可见 worker 侧计划 |
| DuckDB | `PRAGMA threads`；`EXPLAIN ANALYZE` 显示每个算子的 `ROWS`/`TIMING`；`PRAGMA enable_progress_bar` 用 `Pipeline::GetProgress`（source 的 morsel 进度 + sink 的完成度） |
| OceanBase | `GV$OB_SQL_AUDIT` / `GV$OB_PX_*` 视图、`EXPLAIN` 里的 `PX COORD`/`PX TRANSMIT` 节点、trace 里的 DFO 调度 |
| ClickHouse | `EXPLAIN PIPELINE` 显示 processor 图、`system.query_log` 的 `thread_ids`、`max_threads` 设置 |

PostgreSQL 的 `Workers Launched` 特别值得注意：它是"计划要 N 个、实际只起来 M 个"的证据，M<N 时并行度不足但查询仍正确——排查"为什么没变快"的第一步就是看这一列。

---

## Misc

### 已知边界

- MySQL 的并行读只支持**聚簇索引**，不支持二级索引；带虚拟列、全文索引、空间索引的表直接不支持并行扫描。
- MySQL 的并行读是"同步等待"语义，SQL 线程在 `join()` 上阻塞，不释放连接；它不是"异步查询"。
- PG 的并行 worker 是**独立进程**，每个 worker 有独立的内存上下文，共享状态必须放在 DSM 里；这带来"共享状态初始化"的额外代码（`ExecInitParallelPlan` / `ExecParallelReinitialize`）。
- DuckDB 的并行度受 morsel 数限制，且 hash join build 是 pipeline barrier，build 阶段本身的并行度取决于 build 侧输入。
- OceanBase 的 PX 需要 QC 与 SQC 之间的 RPC，网络分区/超时是额外故障面。

### 扩展点

- MySQL 若要加查询内并行，最小改动路径是：先在 `RowIterator` 上加"可切分的 source"接口，再把 `TableScanIterator` 做成可并行，最后在优化器加 Gather 等价物与代价项——这正是 InnoDB 并行读已经做过的"引擎内"版本，只是没有向上暴露成算子。
- PG 的 `Gather` 是可插拔的：自定义并行感知算子只需实现 `ExecParallelEstimate` / `ExecParallelInitializeDSM` / `ExecParallelInitializeWorker` 三个回调。
- DuckDB 的并行度由 `PhysicalOperator::ParallelSource()` / `ParallelSink()` / `ParallelOperator()` 三个虚函数决定，加新算子时按需实现即可。

---

## 参考

**论文**
- Graefe《Volcano—An Extensible and Parallel Query Evaluation System》(1990)：Exchange 算子与并行火山模型
- Leis et al.《Morsel-Driven Parallelism: A NUMA-Aware Query Evaluation Framework for the Many-Core Age》(SIGMOD 2014)：DuckDB 的调度思想来源

**官方文档**
- *MySQL 8.0 Reference Manual → Configuring Parallel Threads for Online DDL Operations*（`innodb_parallel_read_threads`，默认 4、上限 256、仅聚簇索引）
- *MySQL 8.0 Release Notes 8.0.14*（InnoDB parallel clustered index read 首次发布；无公开 WL 编号）
- *MySQL 9.7 Release Notes*（9.7.0 LTS，2026-04；Hypergraph optimizer 等企业版特性下放，无并行执行变化）
- *Oracle MySQL Blog: MySQL October 2026 GA Releases Now Available*（26.10 Innovation / 9.7.4 LTS / 8.4.13 LTS，2026-10-20）
- *PostgreSQL 14 Documentation → Chapter 15. Parallel Query*（Gather/GatherMerge、`parallel_setup_cost`、`parallel_tuple_cost`、`min_parallel_table_scan_size`、`max_parallel_workers_per_gather`）
- *OceanBase Documentation → 并行执行（PX）*（QC/SQC/DFO、Granule、Exchange）
- *ClickHouse Documentation → Pipeline Execution*（Processor/PipelineExecutor、`max_threads`）

**源码（本地实测）**
- MySQL 8.0.39：`storage/innobase/row/row0pread.cc`、`storage/innobase/include/row0pread.h`、`storage/innobase/row/row0mysql.cc`、`storage/innobase/handler/ha_innodb.cc`
- PostgreSQL 14.19：`src/backend/executor/nodeGather.c`、`src/backend/access/transam/parallel.c`（`InitializeParallelDSM`）、`src/backend/storage/ipc/dsm.c`（`dsm_create`）、`src/backend/executor/execParallel.c`（tuple queue）、`src/backend/optimizer/path/allpaths.c`（`compute_parallel_worker`）、`src/backend/optimizer/util/pathnode.c`（`create_gather_path`）、`src/backend/utils/misc/guc.c`、`src/include/optimizer/cost.h`
- DuckDB v1.4.1：`src/parallel/pipeline.cpp`、`src/parallel/task_scheduler.cpp`、`src/parallel/executor.cpp`
- OceanBase 4.3.5 CE：`src/sql/engine/px/ob_px_coord_op.cpp`、`ob_dfo.cpp`、`ob_dfo_scheduler.cpp`（`ObSerialDfoScheduler::do_schedule_dfo`）、`ob_granule_pump.cpp`（`fetch_granule_task` / 共享池）、`ob_granule_iterator_op.cpp`、`ob_px_sqc_handler.cpp`、`exchange/ob_px_dist_transmit_op.cpp`
- ClickHouse 25.11：`src/Processors/Executors/PipelineExecutor.cpp`、`src/Processors/Executors/ExecutingGraph.cpp`

**相关文档**
- 单线程执行器与火山模型：[`../09_executor_iterator.md`](../09_executor_iterator.md)
- 优化器代价模型（并行代价若引入，落点在这里）：[`../07_optimize/01_cost_model.md`](../07_optimize/01_cost_model.md)
- 计划稳定性与"MySQL 没有的能力"横向对照：[`../07_optimize/14_plan_stability.md`](../07_optimize/14_plan_stability.md)
