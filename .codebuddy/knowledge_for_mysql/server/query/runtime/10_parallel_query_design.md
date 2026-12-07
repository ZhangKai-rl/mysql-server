# MySQL 8.0.39 并行查询设计方案（v2：DFO + Exchange）

> **设计稿**，不是对现有源码的解释。目标：在 MySQL 8.0.39 的单线程火山执行器上，增加**单机、查询内并行**能力。
>
> v2 相对 v1 的变化：并行单元从“包住叶子扫描的 `PARALLEL_SCAN`”改为 **DFO（Data Flow Operation）树 + Exchange**；计划不再跨线程共享，改为**每个 worker 重新优化 + 结构等价校验**；切分从计划期静态 key range 改为**执行期动态分区**；聚合从“给 `Aggregator` 加 merge”改为**改写 Item 树的两阶段聚合**。
>
> **边界**：执行器机制见 [`../09_executor_iterator.md`](../09_executor_iterator.md)；优化器代价与 AccessPath 见 [`../07_optimize/01_cost_model.md`](../07_optimize/01_cost_model.md) 与 [`../08_access_path.md`](../08_access_path.md)；InnoDB 现有并行读与四家开源实现剖析见 [`09_parallel_execution.md`](09_parallel_execution.md)。

## 目录

- [一、目标与非目标](#一目标与非目标)
- [二、8.0.39 的既有约束](#二8039-的既有约束)
- [三、架构：DFO 与 Exchange](#三架构dfo-与-exchange)
- [四、计划生成](#四计划生成)
- [五、执行模型](#五执行模型)
- [六、数据交换：Exchange 与队列](#六数据交换exchange-与队列)
- [七、扫描分区](#七扫描分区)
- [八、并行聚合](#八并行聚合)
- [九、排序、UNION 与 LIMIT](#九排序union-与-limit)
- [十、线程、事务与内存](#十线程事务与内存)
- [十一、代价模型与开关](#十一代价模型与开关)
- [十二、正确性边界](#十二正确性边界)
- [十三、可观测性](#十三可观测性)
- [十四、分阶段落地、灰度与回滚](#十四分阶段落地灰度与回滚)
- [十五、与四家实现的对应关系](#十五与四家实现的对应关系)
- [参考](#参考)

---

## 一、目标与非目标

### 目标

1. 让**单条只读查询**用上多核：扫描、聚合、排序、UNION、LIMIT 都能并行。
2. 语义与串行**逐位一致**：结果相同、错误码相同、`KILL` 行为相同。
3. 并行失败只允许**性能退化**，不允许查询失败。
4. 开关关闭时零成本：不进入任何新增代码路径。

### 非目标（第一版明确不做）

- 跨机并行（MPP）——不做网络 Exchange。
- 并行 DML（`UPDATE`/`DELETE`/`INSERT ... SELECT`）——行锁归属与自增分配未解决。
- 并行锁定读（`FOR UPDATE` / `LOCK IN SHARE MODE`）。
- 运行期动态改执行图（processor 式调度）——不符合 8.0 的静态 `AccessPath` 树。
- 查询级 CPU 抢占/租约——只做准入与静态并行度。

### 一句话方案

> 优化器产出串行计划后，一个**并行化 pass** 在聚合 / 排序 / UNION / LIMIT / 扫描处插入 Exchange，把计划切成若干 **DFO**；执行期 coordinator 执行根 DFO，worker 线程执行其余 DFO，DFO 之间用有界队列传行；每个 worker 用同一份 SQL 重新优化，并与 coordinator 的计划做**结构等价校验**，不一致就整体退化。

---

## 二、8.0.39 的既有约束

| # | 事实 | 影响 |
|---|---|---|
| 1 | `Query_expression` 只有一个 `m_root_iterator`，`ExecuteIteratorQuery` 单线程循环 | 并行只能在迭代器树内部，主循环不动 |
| 2 | `RowIterator` 是同步 pull，没有批量/异步接口 | DFO 之间要靠队列衔接 |
| 3 | `handler` 游标状态属于实例（`ha_index_init`/`ha_read_range_first`/`ha_index_next`） | 每个 worker 必须有自己的 `TABLE` + `handler` |
| 4 | `TABLE` 无 `clone()`；`TABLE_SHARE` 共享、`TABLE` 线程独有；`open_table_from_share()` 可从共享 share 造表 | worker 的表来源 |
| 5 | `THD::killed` 是 `std::atomic<killed_state>` | worker 可安全轮询 kill |
| 6 | 已有“后台线程 + 新 THD”模式（事件调度器） | worker THD 创建可照抄 |
| 7 | `AccessPath` 树挂在 `THD::mem_root` 上，内部全是裸指针 | 计划**不能跨线程共享**，只能重优化 |
| 8 | `Item_sum` 的 `Aggregator` 只有 `setup/clear/add`，无 merge | 并行聚合要么改类层次，要么改写 Item 树 |

---

## 三、架构：DFO 与 Exchange

### 3.1 为什么选 DFO + Exchange

**术语来源**：**DFO = Data Flow Operation**，是工程命名，论文里没有这个词；等价概念是 MPP 数据库的 **plan fragment**（Greenplum 叫 slice，Spark 叫 stage）。理论源头有两条：

1. **Volcano 的 exchange 算子**（Graefe, *Encapsulation of Parallelism in the Volcano Query Processing System*, SIGMOD 1990；*Volcano: An Extensible and Parallel Query Evaluation System*, TKDE 1994）：把并行**封装进一个算子**，其他算子保持单线程——这正是本方案“Exchange 两端仍是普通 `RowIterator`、内部不改”的出处。
2. **MPP 的计划分片**（Gamma 1986；DeWitt & Gray, *Parallel Database Systems*, CACM 1992）：用 exchange/partitioning 把计划切成 fragment，fragment 作为调度单位，fragment 之间才允许跨线程/跨机。

**Exchange 是通用算子名**，各系统叫法不同但语义一致：

| 系统 | 名字 |
|---|---|
| Volcano | exchange（算子名就是它） |
| PostgreSQL | `Gather` / `GatherMerge`（没有叫 Exchange 的节点） |
| Greenplum | Motion：Redistribute / Broadcast / Gather |
| Spark | Exchange（`ShuffleExchange` / `BroadcastExchange`） |
| Trino | `ExchangeNode` / `RemoteSourceNode` |
| Flink | Exchange / Shuffle |
| Doris / StarRocks | `ExchangeNode` |
| OceanBase | `PX_TRANSMIT` / `PX_RECEIVE`（走 DTL） |
| Oracle | `PX SEND` / `PX RECEIVE`（Table Queue） |
| 本方案 | `Exchange`（gather / shuffle / merge） |

**为什么加这个算子**：它把“并行”从所有算子身上剥离出来，只放在边界——算子不用知道自己是并行还是串行；同时它天然提供了调度边界、背压（有界队列）、错误隔离和分布策略（gather/hash/broadcast）。

| 方案 | 通用性 | 改动面 | 结论 |
|---|---|---|---|
| 只扩引擎内并行（`Parallel_reader`） | 只能做 COUNT/CHECK | 小 | 不够，但可作为扫描分区的加速器 |
| **DFO + Exchange** | 扫描/聚合/排序/UNION/LIMIT 都能并行 | 中（新增计划 pass + 线程池 + 队列） | **采用** |
| morsel 任务图 | 通用 | 大（要重写 pull 模型） | 8.0 不做 |

DFO 的本质是：**把迭代器树在 Exchange 处切开**，每个子树的根就是一个可独立调度的执行单元。它不改 `RowIterator` 的 pull 契约——Exchange 在 sender 侧是一个“把行推进队列”的迭代器，在 receiver 侧是一个“从队列拉行”的迭代器，两侧仍是标准 `Init()/Read()`。

**为什么边界必须落在 Exchange 上**：一个可调度单元需要同时满足三条——① 有明确的输入/输出边界；② 不与其他单元共享可变状态；③ 能在另一个线程里独立重建迭代器树（计划不可共享，见 4.5）。满足三条的**最小**单元就是“两个 Exchange 之间的最大连通子图”：再细切到算子，算子之间只有函数调用、没有边界；再粗跨过 Exchange，就要跨线程共享 `TABLE`/`Item`/`Filesort` 状态。

由此得到 DFO 的四重身份，这是它值得作为核心抽象的原因：

| 身份 | 含义 |
|---|---|
| 调度单元 | 一次任务下发、一次 `Init/Read` 循环、一次 `END` |
| 配额单元 | 一个 DFO 实例占一个 worker 名额，`max_parallel_workers` 按它记账 |
| 错误隔离单元 | 错误码挂在 DFO 上，向上随 `END` 传播，不污染其他 DFO |
| 统计单元 | 行数、耗时、exchange 等待时间都以 DFO 为粒度上报 |

**设计思想**是“只在边界同步”：

- DFO 内部仍是**无锁的单线程 pull**，与串行执行完全一样（同一个 `RowIterator` 代码）；
- 跨 DFO 的同步只发生在 Exchange 的**有界队列**上（满则阻塞），没有全局屏障、没有锁竞争；
- 流水线重叠天然存在：父 DFO 在子 DFO 产出第一批行时就可以开始消费（见 5.6）。

另外两个候选为什么不如它：**算子级并行**（每个算子一个线程）要把所有算子的接口改成 push/异步，且单行在算子间跳线程会让缓存全失效；**morsel 任务图**要把 pull 执行器改成“任务 + 全局队列”，等于重写执行器。DFO 只在边界插节点，改动局部、缓存友好、可增量落地。

### 3.2 结构

```
                 ┌─────────────── coordinator（根 DFO）───────────────┐
                 │  Aggregate(FINAL)                                  │
                 │    └─ Receive ◀── queue ◀──┐                       │
                 └────────────────────────────┼───────────────────────┘
                                              │ Exchange #1 (gather)
        ┌─────────────────────────────────────┼───────────────────────┐
        │                                     │                       │
   ┌────┴─────┐   ┌──────────┐   ┌────────────┴───┐   ┌───────────┐
   │ worker 0 │   │ worker 1 │   │ worker 2       │   │ worker 3  │
   │ DFO leaf │   │ DFO leaf │   │ DFO leaf       │   │ DFO leaf  │
   │ Send ────┼───┼─ Send ───┼───┼─ Send ─────────┼───┼─ Send ────┤
   │ Scan(p0) │   │ Scan(p1) │   │ Scan(p2)       │   │ Scan(p3)  │
   └──────────┘   └──────────┘   └────────────────┘   └───────────┘
```

- **DFO 树**是“迭代器树的粗粒度视图”，每个 DFO 有 id、父/子、dop（实例数）、出入口 Exchange。
- **Exchange 图**是 DFO 之间的有向边，所有线程共享；DFO 树本身在每个线程里各有一份（因为每个 worker 都重新优化）。
- **DFO 与 Exchange 共用 id**：DFO 的出度最多 1（当前设计），一个 DFO 至多对应一个 Exchange。

**划分规则**（顺序执行，不依赖 DFO 内部结构）：

1. **Exchange 是割边**：删除所有 Exchange 节点后，迭代器树被切成若干连通块，每块就是一个 DFO；Exchange 的 sender 子树属于子 DFO，receiver 侧属于父 DFO。
2. **出度 ≤ 1**：一个 DFO 最多通过一个 Exchange 向父 DFO 供数；入度不限（gather 的父 DFO 有 N 个子 DFO）。
3. **内部不新增语义**：DFO 里的节点仍是普通 `AccessPath`，不引入“并行版算子”；并行语义全部由边界上的 Exchange 承担。
4. **dop 继承**：
   - 叶子 DFO：等于分区任务数，且不超过 `parallel_degree`；
   - 中间 DFO：取子 DFO dop 的最大值（聚合/排序都按输入侧并行度执行）；
   - 根 DFO：dop = 1（coordinator 单线程消费）。
5. **空 DFO 不建**：分区裁剪后任务数为 0（例如 `WHERE part_key = 不存在的值`）时，直接落成 `ZERO_ROWS`，不建 pool、不起线程。

**最小例子**——`SELECT SUM(x) FROM t WHERE y > 10`：

```
串行：  TableScan(t) → Filter(y>10) → Aggregate(SUM) → Send

并行：  Aggregate_FINAL(SUM(partial))
          └─ EXCHANGE(gather)            ← DFO-1 的入口
               ├─ TableScan(t, p0) → Filter → Aggregate_LOCAL   ← DFO-0 实例 0
               ├─ TableScan(t, p1) → Filter → Aggregate_LOCAL   ← DFO-0 实例 1
               ├─ TableScan(t, p2) → Filter → Aggregate_LOCAL   ← DFO-0 实例 2
               └─ TableScan(t, p3) → Filter → Aggregate_LOCAL   ← DFO-0 实例 3
```

- **DFO-0（叶）**：`Scan + Filter + LocalAgg` 这一整段，dop = 4，每个实例是一个 worker 线程里的一条普通 pull 链；
- **DFO-1（根）**：`FinalAgg + Send`，dop = 1，由 coordinator 执行；
- **Exchange** 是两者之间唯一的数据边，DFO-0 的每个实例把 partial 行推进队列，DFO-1 从队列收 4 路。

所以“DFO”不是某个算子，而是**一段可以整段搬到另一个线程上跑的子树**——它内部仍是一串 `RowIterator`，只是不再调用发送逻辑。

### 3.3 三类 Exchange

| 类型 | 语义 | 典型场景 |
|---|---|---|
| **gather** | N 个 sender → 1 个 receiver，无序 | 并行扫描 → 最终聚合；并行排序 → 归并 |
| **shuffle** | N 个 sender → M 个 receiver，按 hash 分区 | 重分布聚合（GROUP BY 基数大） |
| **merge** | gather + 按 key 归并（k 路堆） | 并行排序保序、`ORDER BY ... LIMIT` |

第一版只实现 gather 与 merge；shuffle 留到 P3（重分布聚合）。

### 3.4 DFO 的完整模型

先给形式定义，再给代码和状态机——否则“DFO 是什么”很容易被说成一个模糊的“子树”。

**形式定义**：

```
DFO = (id, root_path, parent, children[], in_exchange, out_exchange, dop, state)

约束：
  · root_path 是 AccessPath 树的根，其子树内不再含 Exchange（边界已被切走）
  · out_exchange 至多一个；children 的 out_exchange 都指向本 DFO 的 in_exchange
  · dop 是实例数；叶子 DFO 的 dop = 扫描任务数，根 DFO 的 dop = 1
```

```cpp
// 设计稿：DFO 的完整定义
class Dfo {
 public:
  enum class State { CREATED, PLANNED, DISPATCHED, RUNNING, DRAINING, DONE, FAILED };

  Dfo(MEM_ROOT *mem_root, int id, Dfo *parent)
      : m_mem_root(mem_root), m_id(id), m_parent(parent) {}

  int id() const { return m_id; }
  Dfo *parent() const { return m_parent; }
  const std::vector<Dfo *> &children() const { return m_children; }
  AccessPath *root_path() const { return m_root; }
  Exchange *in_exchange() const { return m_in; }
  Exchange *out_exchange() const { return m_out; }
  uint dop() const { return m_dop; }
  State state() const { return m_state; }

  void SetRoot(AccessPath *root) { m_root = root; }
  void SetInExchange(Exchange *ex) { m_in = ex; }
  void SetOutExchange(Exchange *ex) { m_out = ex; }
  void SetDop(uint dop) { m_dop = dop; }
  void AddChild(Dfo *child) { m_children.push_back(child); }

  bool Transition(State to) {
    // 只允许表中列出的迁移；非法迁移在调试构建里断言
    if (!IsLegalTransition(m_state, to)) {
      assert(false);
      return false;
    }
    m_state = to;
    return true;
  }

 private:
  MEM_ROOT *m_mem_root;
  int m_id;
  Dfo *m_parent;
  std::vector<Dfo *> m_children;
  AccessPath *m_root{nullptr};
  Exchange *m_in{nullptr};    // 子 DFO 的数据入口；叶子为空
  Exchange *m_out{nullptr};   // 本 DFO 的数据出口；根为空
  uint m_dop{1};
  State m_state{State::CREATED};
};
```

**状态机**（谁触发、什么条件）：

| 迁移 | 触发者 | 条件 |
|---|---|---|
| CREATED → PLANNED | 计划生成 | `root_path` 与 dop 都已设置 |
| PLANNED → DISPATCHED | coordinator | 该 DFO 的全部实例已入任务队列（stop-and-go 下可能延后） |
| DISPATCHED → RUNNING | worker | 实例拿到任务、`CreateIteratorFromAccessPath` 成功、`Init()` 成功 |
| RUNNING → DRAINING | worker | 最后一个实例 `Read()` 返回 EOF |
| DRAINING → DONE | coordinator | 所有实例的 `END` 已收到，且 `out_exchange` 已 flush |
| 任意 → FAILED | worker/coordinator | 任一实例出错、被 kill、队列被关闭 |

**五条不变量**（实现时用断言守住）：

| # | 不变量 |
|---|---|
| INV-1 | 一个 DFO 实例只在一个线程里执行，不跨线程迁移 |
| INV-2 | 父 DFO 不得在全部子实例 `END` 之前进入 DONE |
| INV-3 | `dop` 与实际启动的实例数一致；启动失败必须整体回退，不允许“部分实例” |
| INV-4 | `in_exchange` 的 sender 数 = 所有子 DFO 的实例数之和；`out_exchange` 的 receiver 数 = 父 DFO 的实例数 |
| INV-5 | 错误的传播是单向的：子 → 父，一个错误只上报一次（第一个错误胜出） |

**id 分配用后序遍历**：保证子 DFO 的 id 小于父 DFO。调度器按 id 升序推进时，天然是“子先父后”，不需要额外拓扑排序。

---

## 四、计划生成

### 4.1 触发点

并行化 pass 放在 `JOIN::optimize()` 收尾、`create_access_paths()` 之后，对**整个 query expression** 做一次自顶向下改写。这样经典优化器与 hypergraph 优化器两条路径都能覆盖，不需要在两个函数里各写一遍。

```cpp
// 设计稿：JOIN::optimize() 收尾
if (thd->optimizer_switch_flag(OPTIMIZER_SWITCH_PARALLEL_QUERY) &&
    Parallel_plan::Eligible(thd, this)) {
  if (Parallel_plan::Build(thd, unit, m_root_access_path)) {
    // 建不出合法并行计划：清掉半成品，退回串行
    Parallel_plan::Discard(thd);
  }
}
```

### 4.2 候选判定（先筛掉不支持的查询）

| 判据 | 拒绝原因（计入 cause） |
|---|---|
| 只读、非锁定读 | `locking_read` |
| 隔离级别 ≤ RR（非 SERIALIZABLE） | `tx_isolation` |
| 无临时表、无窗口、无 UDF、无存储过程 | `tmp_table` / `window` / `udf` / `stored_program` |
| 表引擎声明支持并行扫描 | `engine_unsupported` |
| 代价 / 行数超阈值 | `small_cost` / `small_table` |
| 线程配额足够 | `thread_refused` |

### 4.3 切分点识别

在 `AccessPath` 树上找四类切分点，每一个都对应“这里可以插 Exchange”：

```cpp
// 设计稿：切分点类型
enum class SplitKind {
  SCAN,       // 叶子扫描：按分区切开
  AGGREGATE,  // AGGREGATE / TEMPTABLE_AGGREGATE：两阶段聚合
  SORT,       // SORT：本地排序 + merge
  UNION,      // APPEND / 多 query block 的 MATERIALIZE：分支并行
  LIMIT       // LIMIT_OFFSET：本地 limit + 汇总
};
```

判定规则（自底向上）：

1. **SCAN**：`TABLE_SCAN` / `INDEX_RANGE_SCAN` / `INDEX_SKIP_SCAN`，且表行数 ≥ `parallel_rows_threshold`，且引擎支持并行扫描；
2. **AGGREGATE**：其子树的输出行数 ≥ 阈值，且聚合全部可合并（见第八章）；
3. **SORT**：sort 的输入行数 ≥ 阈值，且内存/临时文件能承受 N 份本地排序；
4. **UNION**：`APPEND` 的分支数 ≥ 2；
5. **LIMIT**：`LIMIT_OFFSET` 的 offset+limit 远小于输入行数。

一个子树最多插入 `MAX_EXCHANGE_NUM`（默认 3）个 Exchange——再多就说明切得太碎，协调成本会超过收益。

### 4.4 改写：插入 Exchange

```cpp
// 设计稿：把一个 split point 改写成 “sender 子树 + exchange + receiver 侧占位”
AccessPath *InjectExchange(MEM_ROOT *mem_root, AccessPath *child,
                           Exchange_kind kind, uint dop) {
  auto *ex = new (mem_root) AccessPath;
  ex->type = AccessPath::EXCHANGE;
  ex->exchange().kind = kind;
  ex->exchange().dop = dop;
  ex->exchange().sender = child;      // 子 DFO 的根
  ex->exchange().receiver = nullptr;  // 父 DFO 会把自己接上来
  ex->cost = child->cost;             // 交换本身不增加行数
  ex->set_num_output_rows(child->num_output_rows());
  return ex;
}
```

聚合的改写要同时留下“局部”和“最终”两个实例：

```
AGGREGATE(group by g, sum(x))
  → AGGREGATE_FINAL(group by g, sum(partial_sum))
       └─ EXCHANGE(gather)
            ├─ AGGREGATE_LOCAL(g, sum(x))   ← worker 0
            ├─ AGGREGATE_LOCAL(g, sum(x))   ← worker 1
            └─ ...
```

改完之后再走一遍树，把每个 Exchange 的 sender 子树登记成一个 DFO：

```cpp
// 设计稿：从改写后的 AccessPath 树抽取 DFO
void BuildDfoTree(Parallel_plan *plan, AccessPath *root, Dfo *parent) {
  Dfo *dfo = plan->NewDfo(parent);          // 分配 dfo_id，记录父指针
  dfo->set_root(root);

  if (root->type == AccessPath::EXCHANGE) {
    // 出度最多 1：一个 DFO 对应一个 Exchange
    Exchange *ex = &root->exchange();
    ex->set_owner(dfo);
    dfo->set_exchange_out(ex);

    Dfo *child = plan->NewDfo(dfo);          // 子 DFO 挂在 exchange 的发送侧
    child->set_parent_exchange(ex);
    ex->add_sender_dfo(child);
    BuildDfoTree(plan, ex->sender, child);   // 递归处理发送侧子树
    return;                                   // 接收侧属于父 DFO，不再拆
  }

  // 普通节点：沿孩子往下找
  for (AccessPath *child : ChildrenOf(root)) BuildDfoTree(plan, child, dfo);
}
```

产物是一棵与迭代器树同构的 DFO 树：每个节点记录自己的 `root_path`、父 DFO、出入 Exchange、dop（叶子 DFO 的 dop 由扫描分区决定，其余继承子节点的 dop）。

### 4.5 worker 侧：重新优化 + 等价校验

**先回答“为什么不能直接把计划共享给 worker”**。不是不想省这一次优化，而是 8.0.39 的计划对象整体是**线程私有**的：

| 阻塞点 | 具体表现 |
|---|---|
| 内存所有权 | `AccessPath`、`JOIN`、`Item` 全部分配在 `THD::mem_root`，语句结束统一释放；跨线程共享等于把“单线程 arena”变成共享堆，分配/释放都要加锁 |
| `TABLE` 线程私有 | `TABLE` 持有 handler、`record[0]`、`read_set`、字段指针；计划里的 `table`、`table_ref`、`Index_lookup` 都指向它 |
| `Item` 有可变缓存 | `Item::null_value`、`str_value`/`decimal_value` 缓冲、`Item_func` 的求值中间态都在 `val_*` 时被改写；两个线程同时求值同一个 `Item` 就是数据竞争 |
| 计划执行期会被改写 | `index_range_scan().need_rows_in_rowid_order`、`reuse_handler`、`Filesort` 的排序/归并状态、`Materialize` 的 invalidators，都是执行期可变的字段 |
| 迭代器绑定 THD | `CreateIteratorFromAccessPath(thd, mem_root, ...)` 把迭代器绑到 THD 和 mem_root，构造时还会抓 `table()->file` |
| 没有计划缓存设施 | 8.0 没有通用 plan cache，也没有“序列化计划”的能力——`Item` 树、子查询、临时表参数都不可序列化 |

理论上还有三条路，但都不划算：

1. **深拷贝计划到每个 worker**：拷贝 `AccessPath` 容易，拷贝它指向的 `TABLE`/`Item`/`Filesort` 等于重建半个执行环境，代码量比“重新优化”大一个量级，还得自己保证拷贝后语义一致。
2. **序列化计划**：`Item` 树里有子查询、`Item_ref`、临时表参数、`filesort` 的 addon 字段，没有可序列化的表示。
3. **把计划做成不可变 + `Item` 线程安全**：要重构 `Item::val_*` 的缓存语义与 `TABLE` 的绑定关系，改动面远超并行本身，且会拖慢串行路径。

所以这里复用的是**优化器**（给定同一 SQL、同一统计信息，输出是确定的），不是**计划对象**。worker 用同一份 SQL 文本与参数重新 parse + optimize 一遍，再和 coordinator 的计划比结构：

```cpp
// 设计稿：worker 计划校验
bool Parallel_worker::ValidatePlan() {
  // 1. worker 侧重新优化（与 coordinator 相同的优化器与开关）
  if (OptimizeForWorker(m_thd)) return false;

  // 2. 结构比较：只看“形状”，不比指针
  AccessPath *coordinator_plan = m_coordinator->root_path();
  AccessPath *worker_plan = m_thd->parallel_plan_root();
  if (!PlanShapeEqual(coordinator_plan, worker_plan)) {
    Counter::inc(COUNTER_PLAN_MISMATCH);
    return false;
  }
  return true;
}
```

`PlanShapeEqual()` 逐节点比较：`AccessPath::Type`、表 id、使用的索引、join 顺序、谓词集合、排序键、`num_output_rows` 的允许误差。允许误差是必要的——统计信息在两次优化之间理论上不变，但浮点累加顺序可能不同，所以行数比较用相对误差（如 1e-6）。

**为什么值得多做一次优化**：省掉了计划序列化/深拷贝；天然支持 prepared statement（worker 用同样的参数重建 PS）；代价是每个 worker 多一次 parse+optimize（毫秒级，相对执行时间可忽略）。校验失败就整体退化——这是安全的，不是性能问题。

**等价校验的实现代价**（这是全方案最容易被低估的一块）：8.0.39 里没有现成的计划比较器，`explain_access_path.{h,cc}` 只有打印，没有结构比较，必须新写：

| 比较项 | 怎么比 | 容差 |
|---|---|---|
| `AccessPath::Type` | 直接比枚举 | 无 |
| 表 / 索引 | 比 `TABLE_SHARE` 的 `table_id` + 索引名，**不比 `TABLE*` 指针** | 无 |
| join 顺序 | 递归比较 `NESTED_LOOP_JOIN` 的 outer/inner | 无 |
| 谓词 | 比 `Item` 的**结构**（类型 + 字段 + 常量值），不比指针 | 无 |
| 排序键 | 比 `ORDER` 链的字段序与升降序 | 无 |
| 行数估计 | `num_output_rows()` | 相对误差 1e-6 |
| 不可比项 | 子查询的 `Item_subselect` 内部计划、`Filesort` 的 addon 布局、临时表参数 | 只比“存在性 + 形状”，不比内部 |

工作量估计：比较器本身约 2~3 周（要覆盖 `AccessPath` 的 40+ 种类型），且**每加一种新 AccessPath 都要同步扩比较器**——这是长期维护成本，必须写进设计而不是留给实现者临场发挥。若某类节点比不了，宁可判“不等价”退化，也不要放过。

---

## 五、执行模型

### 5.1 总体流程

```cpp
// 设计稿：coordinator 入口
bool Query_expression::ExecuteParallel(THD *thd) {
  Parallel_executor exec(thd, m_root_access_path, m_root_join);
  if (exec.Init()) return true;                  // 建 pool、建 exchange、分配 DFO
  return exec.Run();                             // 执行根 DFO + 调度 worker
}
```

- coordinator：执行根 DFO（含各 Exchange 的 receiver 侧），把结果交给 `Query_result_send`。
- worker：执行被分配的 DFO 实例（leaf 或中间层），把结果推进 sender 侧队列。
- 调度按**轮次**推进：leaf DFO 全部 `END` 后，父 DFO 才可以结束；coordinator 用消息 + 条件变量等待，不忙等。

### 5.2 调度状态机

```
    CREATED
       │ 创建 pool / exchange
       ▼
    PREPARED ──(worker 优化+校验失败)──▶ FALLBACK
       │ 下发任务
       ▼
    RUNNING ──(收到全部 leaf END)──▶ DRAINING（父 DFO 收尾）
       │                                │
       ▼                                ▼
    FINISHED                         FINISHED / ERROR
```

每个 DFO 实例向父 Exchange 发送两类消息：`DATA`（行批次）与 `END`（本实例结束，附错误码）。父侧在收齐所有 sender 的 `END` 后关闭 receiver，向上层返回 EOF。

### 5.3 worker 主循环

```cpp
// 设计稿：worker 线程入口
void Parallel_worker::Main() {
  my_thread_init();
  m_thd->set_current_thd();
  AttachToCoordinator();                       // 复制 security_context / variables
  if (!ValidatePlan()) { ReportFallback(); return; }

  for (;;) {
    Task task;
    if (!WaitTask(&task)) break;               // 被 kill 或池关闭
    if (task.kind == Task::EXIT) break;
    RunDfo(task.dfo_id);                       // 执行该 DFO 的迭代器子树
  }
  my_thread_end();
}
```

`RunDfo` 里创建本线程的迭代器树（`CreateIteratorFromAccessPath`），`Init()` 后循环 `Read()`，每读一批就 `Push` 到对应 Exchange 的 sender；结束后发 `END`。

### 5.4 回退时机：只能在首行之前

这是整个方案最硬的一条约束：**一旦 `Query_result_send` 向客户端发过任何一行，就不能再退回串行**——退回意味着重扫，会重复或漏行，而协议已经不能撤回。

所以回退判定必须集中在“首行之前”：

```
Parallel_executor::Run()
  ├─ 建 pool、下发任务、等所有 worker 的 PREPARED 回执
  ├─ 任一 worker 优化失败 / 计划不等价 / 分区数 < 2  →  FALLBACK（尚未输出任何行）
  ├─ root DFO 第一次 Read()
  │     ├─ 返回 0  →  标记 m_first_row_sent = true，此后禁止 FALLBACK
  │     └─ 返回 -1 →  EOF（空结果，仍可回退）
  └─ 首行之后 worker 出错  →  只能报错（ER_PARALLEL_*），不能静默重跑
```

对应的错误码设计：回退阶段用 `ER_PARALLEL_FALLBACK`（warning 级，客户端无感）；首行之后用 `ER_PARALLEL_EXEC_ERROR`（error 级）。`EXPLAIN ANALYZE` 里要能看到“是否发生过回退”。

### 5.5 worker 异常、超时与资源

| 事件 | 处理 |
|---|---|
| worker 可捕获错误（handler 返回错误、OOM） | 写入共享错误位 + 广播，coordinator 收齐后返回第一个错误（错误码保持原样，不包装） |
| worker 段错误 | **进程级崩溃**——线程模型没有 PostgreSQL 的进程隔离，这是本方案明确的代价，不做“假装兜住” |
| 线程创建失败（部分成功） | 整体退化：已创建的线程发 `EXIT` 回收，首行前回到串行，计 `thread_refused` |
| `max_execution_time` / `KILL` | coordinator 置 `thd->killed`，worker 在队列 `wait_for(100ms)` 与每 1000 行检查中退出；所有队列 `CloseReceiver` 唤醒阻塞的 sender |
| 队列内存超限 | 不扩队列，降 `degree` 或缩 chunk 池；仍不够则退化 |

### 5.6 多级 Exchange 的推进顺序

父子 DFO 之间是**每个 Exchange 一道屏障**，不是全局屏障：

```
leaf DFO 启动 ──▶ 父 DFO 可以立即启动（阻塞在 receiver 的 Pop 上）
                    │
                    ├─ 子 DFO 逐个 END → receiver 继续读剩余队列
                    └─ 全部 sender END 且队列空 → 父 DFO 读到 EOF，向上传递
```

- **流水线重叠**：父 DFO 不必等所有 leaf 完成才开始，边收边算（聚合、排序的输入侧都能这样重叠）。
- **shuffle 例外**：shuffle 需要先知道全部分区，父 DFO 必须等所有 sender 注册完分区才能开始探测；这一层是“真屏障”。

这里藏着一个死锁风险：**活跃 DFO 数 > worker 数**时，可能出现“所有 worker 都在往满队列里推、没人消费”。两条规避规则：

1. **coordinator 自己执行根 DFO**，不占 worker 配额——根 DFO 永远有人在跑，队列总会被消费；
2. **中间 DFO 超过 worker 数时退化为 stop-and-go**：先让 leaf 全部跑完（结果落在队列里），再启动中间/根 DFO。这损失流水线重叠，但保证有界队列不会互相卡死。

活跃 DFO 数在计划期就能算出来（DFO 树节点数），超过 `max_parallel_workers` 时直接按 stop-and-go 调度，不必运行期试探。

### 5.7 worker 的执行入口

worker 不是“再跑一遍整条语句”，而是**只跑分配给自己的 DFO**：

```
worker 启动
  ├─ 重建会话身份（security_context / variables / current_thd）
  ├─ 用同一份 SQL + 参数重新 parse + optimize，得到本地计划
  ├─ PlanShapeEqual 校验（失败 → 上报 fallback）
  └─ 等任务 → 按 dfo_id 在本地计划里找到 DFO 根 → CreateIteratorFromAccessPath → Init/Read → Push
```

三个必须遵守的约束：

- **不走 `Query_result_send`**：worker 的协议对象设为丢弃模式（`init_net(nullptr)` + 空结果集），唯一出口是 Exchange 的 sender。否则结果会被重复发给客户端。
- **不写 binlog、不触发审计**：worker 只读，且 `sql_command` 已在 coordinator 侧记录过一次。
- **不更新语句级状态**：`send_records`、`FOUND_ROWS`、`SQL_CALC_FOUND_ROWS` 的计数只在 coordinator 侧累加，worker 的行数通过 Exchange 的 `END` 消息带回（若需要）。

worker 执行完自己的 DFO 后只做两件事：向父 Exchange 发 `END`、把线程状态置为可复用，等待下一个任务（一个 worker 可能在 stop-and-go 调度下先后执行多个 DFO）。

### 5.8 防递归与“只优化不执行”

worker 要重新优化，但**绝不能重新执行整条语句**——否则①结果重复发给客户端；②它自己的 `unit->execute()` 又会看到并行开关，再建一次 DFO，无限递归。

两道闸：

1. **角色闸**：`thd->parallel_role == WORKER` 时，并行化 pass 入口第一行就返回，worker 永远只产出串行计划。
2. **执行闸**：worker 只走到“优化完成”就停，不进 `unit->execute()`。

推荐路径（方案 A）：

```
Prepared_statement::prepare()      → parse + 预处理，参数绑定
        ↓（跳过 execute_loop）
open_tables() + unit->optimize()   → 得到 worker 自己的 m_root_access_path
        ↓
CreateIteratorFromAccessPath()     → 只建到“本 DFO 根”，不往上建到 unit 根
```

这条路径不经过 `mysql_execute_command`，因此天然不触发 `Query_result_send`。代价是 worker 需要一小段“只优化”的引导代码（约 100~200 行），但边界干净。

不推荐方案 B（复用 `execute_loop` 再拦）：`execute_loop` 会顺带做 binlog、审计、status 变量、`lex->set_exec_completed()` 等一系列语句级收尾，worker 侧要逐项屏蔽，漏一项就是线上事故；而且它默认绑定协议，还得额外实现一个所有 `send_*` 为空的丢弃协议。

**协议**：方案 A 下 worker 根本不构造 `Query_result`，`init_net(nullptr)` 之后也不会有 `send_*` 被调用；只有走方案 B 才需要丢弃协议。

### 5.9 核心接口与新增符号

只列跨模块的签名，内部辅助函数不在设计层固定：

```cpp
// 计划：coordinator 侧构建，worker 侧只读查询
class Parallel_plan {
 public:
  static bool Eligible(THD *thd, JOIN *join);
  static Parallel_plan *Build(THD *thd, Query_expression *unit, AccessPath *root);
  static void Discard(THD *thd);

  Dfo *LookupDfo(int dfo_id) const;          // m_dfos[dfo_id]，后序保证子 id < 父 id
  AccessPath *root_path() const;
  const std::vector<Dfo *> &dfos() const;

 private:
  std::vector<Dfo *> m_dfos;
  AccessPath *m_root{nullptr};
};

// 执行：coordinator 持有
class Parallel_executor {
 public:
  Parallel_executor(THD *thd, Parallel_plan *plan);
  bool Init();     // 建线程池/Exchange/分配 DFO；失败时调用方退串行
  bool Run();      // 执行根 DFO + 调度其余 DFO
};

// 执行：worker 线程侧
class Parallel_worker {
 public:
  void Main();                     // 线程入口：绑定 THD、校验计划、等任务
  bool RunDfo(int dfo_id);         // 建本 DFO 的迭代器树并跑到 EOF
};

// 交换：两端共用
class Exchange {
 public:
  Exchange_chunk *NewChunk();
  bool Push(uint sender_id, Exchange_chunk *chunk);
  Exchange_chunk *Pop(uint receiver_id, int *error);   // nullptr + error=0 表示 EOF
  void CloseSender(uint sender_id, int error);
  void CloseReceiver(uint receiver_id);
};
```

编译期就要定死的新增符号：

| 位置 | 新增 |
|---|---|
| `THD` | `parallel_role`（NONE / COORDINATOR / WORKER）、`parallel_ctx`（指向执行上下文） |
| `JOIN` | `parallel_plan`（本 query block 的 DFO 树）、`parallel_root_access_path` |
| `AccessPath` | `EXCHANGE` 枚举值 + `exchange()` 访问器；union 成员含 `kind / dop / sender / receiver / queue_id` |
| `optimizer_switch` | `OPTIMIZER_SWITCH_PARALLEL_QUERY`（`1ULL << 26`，`OPTIMIZER_SWITCH_LAST` 顺延为 `1ULL << 27`） |
| sysvars | `parallel_degree`、`parallel_cost_threshold`、`parallel_rows_threshold`、`parallel_partition_threshold`、`parallel_exchange_buffer_size`、`max_parallel_workers` |
| 错误码 | `ER_PARALLEL_FALLBACK`（warning）、`ER_PARALLEL_EXEC_ERROR`、`ER_PARALLEL_THREAD_REFUSED` |
| 状态变量 | `Parallel_stmt_started / _executed / _fallback / _error / _thread_refused / _plan_mismatch` |
| PFS | 线程类别 `parallel_worker`；stage `parallel_scan/setup`、`/scan`、`/exchange_wait`、`/merge` |

---

## 六、数据交换：Exchange 与队列

### 6.1 队列语义

每个 sender/receiver 对一条有界队列，按**字节**而不是行数限流（大行小行差异太大）：

```cpp
// 设计稿
class Exchange_queue {
 public:
  explicit Exchange_queue(size_t capacity_bytes);   // 默认 1MB，可配
  bool Push(Exchange_chunk *chunk);                 // 满则阻塞；返回 false 表示对端已关闭
  Exchange_chunk *Pop();                            // 空则阻塞；返回 nullptr 表示 EOF
  void CloseSender();                               // sender 侧结束（发 END）
  void CloseReceiver();                             // receiver 侧放弃（错误/提前 LIMIT）
 private:
  std::mutex m_mutex;
  std::condition_variable m_cv;
  std::deque<Exchange_chunk *> m_chunks;
  size_t m_bytes{0}, m_capacity;
  bool m_sender_done{false}, m_receiver_done{false};
};
```

三条必须遵守的规则：

1. **阻塞必须可打断**：`Push/Pop` 用 `wait_for(100ms)` 轮询 `thd->killed`，否则 `KILL` 会把线程卡在队列上。
2. **receiver 提前关闭要能唤醒 sender**：`LIMIT` 满足后 coordinator 关队列，sender 收到 `false` 立即退出，不再产出。
3. **行要拷贝**：worker 的 `TABLE::record[0]` 是复用的，入队必须按行格式深拷贝到 chunk 自己的内存（`Exchange_chunk` 持有 `MEM_ROOT` 或 `Unique_ptr` 缓冲）。

队列按字节记账而不是按行数，避免“小行塞满、大行撑爆”：

```cpp
// 设计稿：Push 的记账与唤醒
bool Exchange_queue::Push(Exchange_chunk *chunk) {
  std::unique_lock<std::mutex> lock(m_mutex);
  while (m_bytes + chunk->bytes() > m_capacity && !m_receiver_done) {
    if (thd->killed.load(std::memory_order_relaxed) != THD::NOT_KILLED) return false;
    m_cv.wait_for(lock, std::chrono::milliseconds(100));   // 可被打断
  }
  if (m_receiver_done) return false;                        // 下游 LIMIT 已满足
  m_chunks.push_back(chunk);
  m_bytes += chunk->bytes();
  m_cv.notify_all();
  return true;
}
```

**chunk 复用**：每个 sender 维护一个小型 chunk 池（默认 8 个），Pop 侧消费完把空 chunk 还给池，避免每行都 `malloc`。池的上限计入 `parallel_mem_limit`，超了就减少池大小而不是增大队列。

### 6.2 行的表示

```cpp
// 设计稿
struct Exchange_chunk {
  uchar *data;            // 按 TABLE 行格式连续存放 rows 行
  size_t row_size;        // table->s->reclength
  size_t num_rows;
  TABLE *table;           // 接收端据此绑定字段偏移
  MEM_ROOT mem_root;      // chunk 生命周期内有效
};
```

接收端用 `table->record[0]` + `memcpy` 还原成一行再交给上层算子——**不做字段级序列化**，因为收发在同进程、共享表定义。

### 6.3 gather 与 merge

- **gather**：N 个 sender 各自 Push；receiver 用 `Pop()` 轮询取任意一条，行序不保证。
- **merge**：receiver 为每个 sender 维护一个“当前行缓冲”，用二叉堆选最小；某 sender 缓冲空就 Pop 一条补上。堆里存 sender 下标，不存整行（与 PostgreSQL `GatherMerge` 同构）。

merge 要求每个 sender 的输出**已按 merge key 有序**，所以 sender 侧必须先做本地 `filesort`。

归并的接收端是一个 k 路堆，堆里存 sender 下标、比较的是各自缓冲里的当前行：

```cpp
// 设计稿：merge receiver 的取行
bool Merge_receiver::Next(uchar *dst) {
  if (!m_heap_built) {
    for (uint i = 0; i < m_num_senders; ++i)
      if (PopFrom(i)) m_heap.push(i);        // 每个 sender 先取一行垫底
    m_heap_built = true;
  }
  if (m_heap.empty()) return false;          // 所有 sender 都空了
  uint i = m_heap.top();
  memcpy(dst, m_current[i], m_row_size);     // 输出堆顶
  if (PopFrom(i)) m_heap.replace_top(i);     // 该 sender 还有行 → 重新入堆
  else m_heap.pop();                         // 该 sender EOF → 移出堆
  return true;
}
```

比较函数必须用与 `filesort` 相同的排序键与 collation，否则归并结果的顺序会和串行不一致——这类错误在单测里很难发现，必须用“并行结果与串行结果逐行比对”的 MTR 来兜底。

### 6.4 结束与关闭协议

Exchange 的结束有三种，必须分清，否则会出现“提前 EOF”或“永久阻塞”：

| 场景 | 动作 |
|---|---|
| **正常结束** | sender 发完最后一批，调 `CloseSender()`；所有 sender 都关闭后，receiver 读到空且 `m_sender_done`，返回 EOF |
| **错误结束** | sender 带错误码调 `CloseSender()`；receiver 读到错误码后向上抛，coordinator 汇总取第一个错误 |
| **下游提前关闭** | `LIMIT` 满足或上层出错，receiver 调 `CloseReceiver()`；sender 的下一次 `Push()` 返回 `false`，立即停止产出并释放缓冲 |

```cpp
// 设计稿：receiver 端 EOF 判定
Exchange_chunk *Exchange_queue::Pop() {
  std::unique_lock<std::mutex> lock(m_mutex);
  for (;;) {
    if (!m_chunks.empty()) { auto *c = m_chunks.front(); m_chunks.pop_front(); m_bytes -= c->bytes(); return c; }
    if (m_sender_done) return nullptr;                 // 所有 sender 都发过 END
    if (thd->killed.load() != THD::NOT_KILLED) return nullptr;
    m_cv.wait_for(lock, std::chrono::milliseconds(100));
  }
}
```

两个容易漏的点：

- **`m_sender_done` 必须是“全部 sender 关闭”的计数**，不是单个布尔；gather 有 N 个 sender，任何一个先结束都不能让 receiver EOF。
- **flush 顺序**：coordinator 在 `FINISHED` 之前必须确认 root DFO 已经读完所有子队列（而不是“子线程都退出了”），否则会丢掉队列里剩余的行。

### 6.5 生命周期与所有权

三个对象的归属必须写死，否则会出现“跨线程 free”或“提前析构”：

| 对象 | 分配者 | 释放者 | 生命周期 |
|---|---|---|---|
| `Exchange_context`（含队列、sender/receiver 计数、错误位） | coordinator | coordinator | 整个语句，挂在 `THD` 上 |
| `Exchange_queue` | coordinator | coordinator | 同 context |
| `Exchange_chunk` | sender（从自己的池取） | **receiver 消费后归还 sender 的池**，或由 context 的 arena 统一释放 | 单批数据 |

两条规则：

1. **不允许 worker 直接 `free` 另一线程分配的内存**——`MEM_ROOT` 不是线程安全的，跨线程释放会踩坏 arena。chunk 要么带引用计数（`shared_ptr`），要么由 context 的 arena 统一回收，sender 池只负责“复用”不负责“归还”。
2. **异常路径统一回收**：`Exchange_context` 析构时依次 `CloseReceiver()` 所有队列 → `join` 所有 worker → 释放 chunk 池。顺序不能反，否则 worker 可能还在 `Push` 一个已析构的队列。

### 6.6 Exchange 算子的两端：sender 与 receiver

Exchange 在计划里是一个节点，执行期却是**两个迭代器**：子 DFO 的根是 sender（把行推进队列），父 DFO 的根底下接 receiver（从队列拉行）。两者都实现标准的 `RowIterator`，所以不需要改任何现有算子。

**sender**（子 DFO 的出口，本质是一个“只写迭代器”）：

```cpp
// 设计稿：sender 侧
class Exchange_sender_iterator final : public RowIterator {
 public:
  Exchange_sender_iterator(THD *thd, Exchange *ex, uint instance,
                           TABLE *table, unique_ptr_destroy_only<RowIterator> child)
      : RowIterator(thd), m_ex(ex), m_instance(instance), m_table(table),
        m_child(std::move(child)) {}

  bool Init() override {
    m_cur = m_ex->NewChunk();
    m_rows = 0;
    return m_child->Init();
  }

  int Read() override {
    for (;;) {
      int err = m_child->Read();
      if (err == 1) return 1;                       // 子链出错
      if (err == -1) {                              // 子链 EOF：flush 残余再收尾
        if (m_rows > 0 && !PushCurrentChunk()) return 1;
        m_ex->CloseSender(m_instance, /*error=*/0);
        return -1;
      }
      if (!m_cur->AddRow(m_table->record[0])) {     // chunk 满
        if (!PushCurrentChunk()) return 1;
        m_cur = m_ex->NewChunk();
        if (!m_cur->AddRow(m_table->record[0])) return 1;
      }
      ++m_rows;
      if (m_rows >= kChunkRows) {                   // 攒够一批就推，降低锁竞争
        if (!PushCurrentChunk()) return 1;
        m_cur = m_ex->NewChunk();
      }
    }
  }

  // 行级契约转发给子链；sender 不产出行，以下都是空实现
  void SetNullRowFlag(bool is_null_row) override { m_child->SetNullRowFlag(is_null_row); }
  void UnlockRow() override {}
  void SetEndOfOutput() override {}

 private:
  bool PushCurrentChunk() {
    if (m_rows == 0) return true;
    if (!m_ex->Push(m_instance, m_cur)) return false;   // 对端已关闭
    m_cur = nullptr;
    m_rows = 0;
    return true;
  }

  Exchange *m_ex;
  uint m_instance;
  TABLE *m_table;
  unique_ptr_destroy_only<RowIterator> m_child;
  Exchange_chunk *m_cur{nullptr};
  size_t m_rows{0};
};
```

**receiver**（父 DFO 的入口，标准“只读迭代器”）：

```cpp
// 设计稿：receiver 侧
class Exchange_receiver_iterator final : public RowIterator {
 public:
  bool Init() override { m_cur = nullptr; m_pos = m_rows = 0; return false; }

  int Read() override {
    while (m_rows == 0) {                            // 当前 chunk 空了就再领一个
      int error = 0;
      m_cur = m_ex->Pop(m_instance, &error);
      if (m_cur == nullptr) return error ? 1 : -1;   // 错误 / EOF
      m_pos = 0;
      m_rows = m_cur->num_rows();
    }
    // 整行还原：reclength 字节含 NULL 位图
    memcpy(m_table->record[0], m_cur->row(m_pos), m_table->s->reclength);
    ++m_pos;
    --m_rows;
    return 0;
  }

  void SetNullRowFlag(bool) override { m_null_row = is_null_row; }
  void UnlockRow() override {}

 private:
  Exchange *m_ex;
  uint m_instance;
  TABLE *m_table;
  Exchange_chunk *m_cur{nullptr};
  size_t m_pos{0}, m_rows{0};
  bool m_null_row{false};
};
```

四个容易写错的点：

1. **sender 的 `Read()` 返回 0 不代表“产出了一行”**，而是“这一批已经推完，可以继续调我”。worker 的 DFO 主循环把它当普通迭代器跑即可。
2. **EOF 前必须 flush**：`m_rows > 0` 时先推最后一批再 `CloseSender`，否则 receiver 永远等不到最后几行。
3. **`Push` 返回 false 要立刻停**：对端（receiver）在 `LIMIT` 满足或上层出错时会 `CloseReceiver`，sender 继续产出行只会白算。
4. **行还原按 `reclength` 整行拷贝**（含 NULL 位图），不要逐字段 `store`——逐字段会触发字符集转换和 `Field::store` 的额外校验，慢且容易错。

### 6.7 shuffle 的分区路由（P3）

gather 只有一条队列，shuffle 是 M 条：每个 sender 按 `hash(group_key) % M` 把行投到第 i 个 receiver 的队列。

```
sender（每个实例）                      receiver（M 个）
  row ──hash(key)%M──▶ queue[0] ──▶ receiver 0（负责分区 0）
                   ├─▶ queue[1] ──▶ receiver 1
                   └─▶ queue[M-1] ─▶ receiver M-1
```

三条约束：

- **哈希函数必须两边一致**：sender 用 `Field::hash()` 对分组键逐列求值，receiver 不再重算——只按队列号归属。
- **NULL 键单列一个分区**：`GROUP BY` 时 NULL 是一个独立分组，若散列到普通分区会与“NULL 相等”的语义冲突；统一路由到 0 号分区。
- **sender 要持 M 个队列句柄**：内存是 `M × 1MB`，所以 `M` 由 `parallel_degree` 决定，且要计入 `parallel_mem_limit`；M 过大时要降 dop 而不是缩队列。

---

## 七、扫描分区

### 7.1 为什么在执行期切

计划期算 key range 需要采样索引边界键，既贵又容易偏（collation、降序、前缀）。执行期切有三个好处：能拿到**真实分区数**作为 dop、表小自动退化为 1、分区可以按扫描进度动态发放。

### 7.2 引擎接口

```cpp
// 设计稿：handler 新增（默认不支持）
struct Parallel_scan_ctx;      // 引擎私有：共享游标/子树队列
struct Parallel_partition {    // 一段可独立扫描的区间
  key_range start;
  key_range end;
  uint32_t partition_id;
};

class handler {
 public:
  virtual bool parallel_scan_supported(const TABLE &) const { return false; }
  virtual int parallel_scan_begin(THD *, Parallel_scan_ctx **ctx) { return HA_ERR_UNSUPPORTED; }
  // 领取下一个分区；返回 HA_ERR_END_OF_FILE 表示分完
  virtual int parallel_scan_next_partition(Parallel_scan_ctx *ctx,
                                           Parallel_partition *out) { return HA_ERR_UNSUPPORTED; }
  virtual void parallel_scan_end(Parallel_scan_ctx *ctx) {}
};
```

InnoDB 的实现路径：复用现有并行读的**切树**逻辑（B+ 树左右路径递归切分），把每个子树转成一对 `key_range`；`parallel_scan_next_partition` 用原子计数器发放。MyISAM 等默认返回 `HA_ERR_UNSUPPORTED`，不并行。

### 7.3 分区与 dop

```
real_dop = min(给定并行度, 实际分区数)
real_dop < 2  →  整体退化串行
```

这条规则让“小表开了并行也不会变慢”：分区数不足时自然回到单线程，不需要额外的行数门槛（门槛只用于省掉建 pool 的开销）。

### 7.4 分区边界与限制

切分看似只是“把索引区间等分”，实际有一串必须显式处理的边界：

| 场景 | 处理 |
|---|---|
| 降序索引 / 反向扫描 | 切分键按索引方向构造；区间用 `HA_READ_BEFORE_KEY` 等 flag 表达，不能假设升序 |
| 前缀索引 | 切分键必须落在**完整 keypart** 边界上，不能切在 prefix 中间（否则 `key_cmp` 无法定位） |
| 分区表 | 两级任务，见 7.5：先按候选分区铺开，分区数不足再在分区内切区间 |
| NULL 键 | NULL 排在 B+ 树最左，构造切分键时要允许“第一段以 NULL 开头” |
| 空分区 | `next_partition` 返回 `HA_ERR_END_OF_FILE` 即表示分完；某分区扫到 0 行是正常的，不视为错误 |
| 覆盖索引 | 第一版要求扫描是 covering（不回表）；需要回表的扫描直接不支持并行 |
| collation | 切分键的比较必须走 `key_cmp`（按索引 collation），不能用 `memcmp`/`strcmp` 近似 |

**分区数不等于 dop**：InnoDB 可能只切出 1 段（小表或树很浅），此时 `real_dop = 1`，整体退化——这比“强行切出 8 段空任务”更划算。

### 7.5 分区表怎么并行

**第一版不做分区表**：资格判定里直接拒绝 `table->part_info != nullptr`，与参考实现的取舍一致——分区表的收益（少扫几个分区）远小于它引入的边界（`ha_innopart` 的单 `m_prebuilt`、裁剪位图一致性、子分区编号、分区级统计），不值得压进第一版。下面给出的是 **P2 的设计**，代码路径先留空，P1 只保留拒绝计数。

MySQL 8.0 的原生分区里，**裁剪结果是 THD 级的**：`prune_partitions()` 在优化期把候选分区写进 `partition_info::read_partitions` 位图，引擎（`THD::work_part_info` / `thd_get_work_part_info()`）按这个位图只扫候选分区。并行要处理的就是“两级切分 + 裁剪结果一致性”：

```
第一级：分区级任务
  ├─ p0  →  第二级：分区内按索引区间切（可选）
  ├─ p1  →  ...
  └─ p7
```

**任务分配规则**：

| 情形 | 分配方式 |
|---|---|
| 候选分区数 ≥ dop | **一个分区一个任务**，分区内不再切区间（避免 `partition_info` 状态叠加） |
| 候选分区数 < dop | 先按分区铺开，剩余并行度用于**分区内区间切分**（每个分区独立 B+ 树，切法与单表相同） |
| 有子分区 | 以**最底层 subpartition** 为任务单位（裁剪位图也是按最底层编号） |
| 裁剪后 0 个分区 | 不建 DFO，直接 `ZERO_ROWS` |

**三个必须校验的点**：

1. **`read_partitions` 位图必须一致**。worker 重新优化会重新跑 `prune_partitions()`，产生自己的 `work_part_info`；如果它裁出的分区集合与 coordinator 不同（统计信息或参数差异），就会多扫/漏扫分区。`PlanShapeEqual()` 必须把 `read_partitions` 位图纳入比较，不一致直接退化。
2. **worker 用自己的 `work_part_info`**，不能复用 coordinator 的指针——它是 THD 私有的，且引擎在扫描时直接读它。
3. **任务描述要带 `partition_id`**：`Parallel_partition` 里的 `partition_id` 对分区表就是分区号（子分区则是最底层编号），worker 据此只初始化对应的分区索引，而不是让引擎再裁剪一次。

**与单表扫描的关系**：分区表的内核仍然是“在某个分区上做索引区间扫描”，所以 7.2 的 `parallel_scan_begin / next_partition` 接口不变，只是 `next_partition` 返回的任务多了一个 `partition_id`；执行时 worker 把自己的 `read_partitions` 收窄到本任务分区（见 7.6），而不是给引擎加“按分区扫描”的新入口。

**限制（第一版）**：分区表 + 并行要求扫描是 covering（同 7.4）；分区表上的并行 DML、`ALTER TABLE ... REORGANIZE PARTITION` 期间的并行读都不支持（MDL 会挡住，但设计上直接拒绝，减少边界）。

### 7.6 引擎侧怎么落地：`ha_innopart` 的单游标约束

分区表的 handler 不是 `ha_innobase`，而是 `ha_innopart`（`ha_innobase` 的子类 + `Partition_helper`）。它有两个关键事实决定了并行怎么做：

1. **每个分区一个 `dict_table_t`**（`m_table_parts[part_id]`），但**只有一个 `m_prebuilt`**：切分区时用 `set_partition(part_id)` 把该分区的保存状态拷进 `m_prebuilt`，扫完再存回去。
2. 因此**同一个 handler 里不可能并发扫两个分区**——单 `m_prebuilt` 就是串行游标。

由此得到三条设计结论：

| 结论 | 原因 |
|---|---|
| 一个 worker 一个 `TABLE`/handler，不能靠 `handler::clone()` 省 | `clone()` 只复制游标（注释即“needing more than one cursor”），`record[0]`、`read_set` 仍是 `TABLE` 级共享状态 |
| 每个任务**钉死一个分区**，不在任务内切分区 | 切分区要走 `set_partition` 的保存/恢复，放在热路径上白扔 CPU |
| 任务执行**不需要新引擎接口** | worker 把自己的 `part_info->read_partitions` 收窄成“只有本任务分区”的位图，再走普通 `ha_index_init` / `rnd_init`——这正是 prune 之后引擎的既有行为，`next_partition` 只负责发号 |

收窄时有两个边界：**只动 `read_partitions`，不动 `lock_partitions`**（后者是 leader 打开表时按隔离级别确定的，worker 不参与加锁）；**收窄发生在 prune 之后**，所以 `num_partitions_used()` 之类的统计在 worker 上会变小，这是预期行为，不要拿它和 coordinator 的值比较。

**统计口径**：分区有独立的 `records_per_key`，dop 的估计要用“候选分区的行数之和”，不能用全表 `stats.records`——否则裁剪掉 90% 分区的查询会被判成“大表”，起一堆空线程。

**`EXPLAIN`**：每个 DFO 显示自己的分区列表（`partitions: p3`），传统格式里显示所有 DFO 的并集；`optimizer_trace` 里记录“裁剪后候选分区数 / 实际任务数 / 真实 dop”。

**索引**：8.0 只有分区本地索引，没有全局索引，所以“按分区并行”不会出现“一个索引跨分区”的问题；覆盖索引的要求同 7.4。

---

## 八、并行聚合

### 8.1 两阶段

`AGGREGATE` 被拆成 `AGGREGATE_LOCAL`（每个 worker 一份）与 `AGGREGATE_FINAL`（coordinator 一份），中间隔一个 gather（或 shuffle）Exchange。局部阶段的输出是“部分状态”，不是最终值。

### 8.2 改写 Item 树，而不是改 `Aggregator`

`Aggregator` 只有 `setup/clear/add`，没有 merge。与其给类层次加接口，不如在**优化期改写 Item 树**，让“不可直接合并”的聚合变成“可合并的组合”：

| 原聚合 | 改写为 | 说明 |
|---|---|---|
| `AVG(x)` | `SUM(x)` + `COUNT(x)` | 最终阶段做除法，注意 DECIMAL 精度 |
| `STD(x)` / `VARIANCE(x)` | `COUNT(x)` + `SUM(x)` + `SUM(x*x)` | 与源码 `Item_sum_variance` 的递推公式保持一致，避免灾难性抵消 |
| `COUNT(DISTINCT x)` | 第一版不并行 | 需要跨 worker 去重 |
| `GROUP_CONCAT` / `JSON_ARRAYAGG` | 不并行 | 顺序敏感 |

改写由一个“切换器”Item 承担：对外仍是一个 `Item_sum`，内部持有若干个可合并的子聚合，`val_*` 时按原语义组合。以 `AVG` 为例：

```cpp
// 设计稿：并行 AVG 的切换器（局部阶段累加，最终阶段相除）
class Item_parallel_avg final : public Item_sum {
 public:
  void clear() override { m_sum->clear(); m_count->clear(); }
  bool add() override { return m_sum->add() || m_count->add(); }
  void update_field() override { m_sum->update_field(); m_count->update_field(); }
  double val_real() override {
    const double cnt = m_count->val_real();
    return cnt == 0.0 ? 0.0 : m_sum->val_real() / cnt;   // 最终阶段
  }
 private:
  Item_sum *m_sum;    // SUM(x)
  Item_sum *m_count;  // COUNT(x)
};
```

局部阶段的输出字段是 `(sum, count)` 两列；最终阶段的输入字段也是这两列——所以两阶段可以共用同一个 `Temp_table_param` 的行格式，只是 `sum` 的输入从 `x` 换成了 `partial_sum`。这样上层 `Item` 树、`send` 逻辑、协议层完全不变。

### 8.3 三种分布策略

| 策略 | 做法 | 适用 |
|---|---|---|
| **不重分布** | 每个 worker 独立聚合全部 group，coordinator 合并同 key 状态 | group 数少（NDV 小） |
| **重分布原始行** | 按 group key hash 把原始行 shuffle 到 M 个 worker，再聚合 | group 数大、单 worker 状态放不下 |
| **重分布中间结果** | 先局部聚合，再按 group key shuffle 局部状态 | 行多但 group 中等 |

选择的估算：设输入行数 `R`、group 数 `G`、单份状态大小 `S`。

```
不重分布成本 ≈ degree 份 G*S 状态 + 合并成本 G*log(degree)
重分布成本 ≈ R 行 shuffle + degree 份 (G/degree)*S
```

第一版只实现“不重分布”；`G` 超过阈值时直接不并行（`small_group_state` 之外的情况留到 P3）。

### 8.4 NULL、精度与特殊聚合

两阶段聚合最容易错的地方不是“怎么合并”，而是**空值与精度**：

| 函数 | 局部状态 | 最终合并 | 陷阱 |
|---|---|---|---|
| `COUNT(x)` | 非 NULL 计数 | 相加 | 必须跳过 NULL，不能写 `count++` |
| `COUNT(*)` | 行数 | 相加 | 与 `COUNT(x)` 是两种状态，不能共用字段 |
| `SUM(x)` | `my_decimal` 累加 | 相加 | DECIMAL 不能用 double 中转；`BIGINT UNSIGNED` 要按无符号回绕 |
| `AVG(x)` | `(sum, count)` | sum 相加 / count 相加 | `count == 0` 时结果必须是 **NULL**，不是 0 |
| `MIN/MAX(x)` | 值 + `null_value` 标志 | 取极值 | 全 NULL 组要返回 NULL；比较必须用原字段 collation |
| `STD/VAR(x)` | `(count, sum, sumsq)` | 三个量分别相加，最终按原递推公式求值 | 直接对“方差”相加是错的；要用源码 `Item_sum_variance` 的同一公式 |

两类聚合第一版直接拒绝并行：

- `WITH ROLLUP`：rollup 的分组层次（`grouping()` 标志）与“局部 group 集合”合并语义冲突，需要单独的 rollup-aware 合并，留到以后；
- `COUNT(DISTINCT)` / `SUM(DISTINCT)` / `GROUP_CONCAT` / `JSON_ARRAYAGG`：要么需要跨 worker 去重，要么顺序敏感。

**临时表字段布局**（局部输出 → 最终输入）：

```
局部:  [group_key_0 .. group_key_n] [partial_0 .. partial_m] [grouping_flag?]
最终:  [group_key_0 .. group_key_n] [partial_0 .. partial_m]
```

两阶段共用同一份 `Temp_table_param`（列数、类型、null 位图一致），只是最终阶段把 `partial_i` 当作新聚合的输入；`HAVING` 只在最终阶段求值，不能在 worker 侧提前过滤。

### 8.5 怎么接进现有执行器

现有聚合走 `JOIN::sum_funcs` + `Temp_table_param` + `AggregateIterator`（`end_send_group` / `end_write_group` 两条出口）。并行版要做的是**同一个 JOIN 上换两组聚合项**：

| 阶段 | 谁执行 | `sum_funcs` 指向 | 输入 | 输出 |
|---|---|---|---|---|
| LOCAL | worker 的 JOIN | 局部聚合（读原始列，如 `SUM(x)`） | 扫描行 | 临时表：`group keys + partial 列` |
| FINAL | coordinator 的 JOIN | 最终聚合（读 partial 列，如 `SUM(partial_sum)`） | Exchange 收来的 partial 行 | 结果行（走原有的 `send`） |

接线要点：

1. **优化期拆两次**：先把原 `sum_funcs` 改写成局部版本，再为 coordinator 建一组最终版本；两组共用 group 表达式（`group_list`），只有聚合参数不同。
2. **字段映射**：局部阶段的输出字段顺序必须与最终阶段的输入字段完全一致（`Temp_table_param::fields` 一一对应），否则 `Item_ref` 会指错列。
3. **复用现有机制**：`TemptableAggregateIterator` 的建表、去重、`invalidators` 逻辑可以直接复用，只是把“输入 Item”换成 partial 列。
4. **ref slice**：worker 重新优化后 `current_ref_item_slice` 的编号与 coordinator 不一定相同，必须用**本地**的 slice 编号（等价校验只比较逻辑形状，不比较 slice 值）。

---

## 九、排序、UNION 与 LIMIT

### 9.1 排序

```
SORT(key)                          SORT_MERGE(key)
  └─ 输入                    →        └─ EXCHANGE(merge, key)
                                         ├─ SORT(key) @worker0
                                         ├─ SORT(key) @worker1
                                         └─ ...
```

每个 worker 做本地 `filesort`（内存不足按现有机制落盘），coordinator 做 k 路归并。归并是流式的：只要堆顶一行，不需要物化全部结果——这对 `ORDER BY ... LIMIT` 尤其重要（配合下一节的本地 limit，可以提前终止）。

### 9.2 UNION

`APPEND` 的每个分支是一个子 DFO，各分支独立并行，结果经 gather 汇总。若 `UNION DISTINCT`，去重仍在 coordinator 侧（或按 P3 的 shuffle 做分布式去重）。

### 9.3 LIMIT

```
LIMIT n OFFSET m
  ├─ 每个 worker 只输出前 (m + n) 行
  └─ coordinator 汇总后取 [m, m+n)
```

注意两点：worker 侧必须输出 `m+n` 行而不是 `n` 行（否则 offset 会错）；coordinator 侧的 `LimitOffsetIterator` 仍要保留，做最终截断。

### 9.4 本地排序的细节

并行化之后，`filesort` 从“一份”变成“N 份”，有三个点必须处理：

1. **buffer 与落盘**：每个 worker 独立使用 `sort_buffer_size`，内存不足各自落盘。临时文件名要带 worker id 前缀，否则 N 个线程会抢同一个 `MLxxxx` 名字；落盘总量 = `N × 单份`，要计入 `parallel_mem_limit` 与磁盘配额。
2. **addon 字段**：merge exchange 只需要“排序键 + 行标识”。若排序键不覆盖查询列，worker 侧必须把需要的列作为 addon 写进排序记录（等价于 `filesort` 的 `addon_fields`），否则接收端还得回表——回表发生在 coordinator 就会把并行收益吃掉。
3. **top-N 提前终止**：`ORDER BY ... LIMIT n` 时，worker 侧可以用堆排序只保留前 `n` 行（`filesort` 已有的 top-N 路径），再交给 merge；这比“全排序再归并”快一个量级。前提是 worker 知道 `n`（来自 LIMIT 下推）。

### 9.5 LIMIT 与 `SQL_CALC_FOUND_ROWS`

| 场景 | 处理 |
|---|---|
| `LIMIT n OFFSET m` | worker 输出 `m+n` 行，coordinator 丢弃前 `m` 行；行数少时可以让 sender 提前关闭 |
| `ORDER BY ... LIMIT n` | merge receiver 收到 `n` 行后即可 `CloseReceiver()`，所有 sender 的 `Push` 返回 false 并退出（真正的提前终止） |
| `LIMIT 0` | 直接不并行（没有收益） |
| `SQL_CALC_FOUND_ROWS` | 需要精确总行数 → **关闭本地 limit**，worker 必须扫完并上报行数；这也是该语法在 8.0 被废弃的原因之一，并行下代价更高 |

`LIMIT` 与聚合同时出现时（聚合后只剩 1 行），并行度只作用在聚合的输入侧，`LIMIT` 本身不做切分。

---

## 十、线程、事务与内存

### 10.1 worker THD

照抄事件调度器的“后台 THD”模式：

```cpp
// 设计稿
THD *CreateParallelWorkerThd(THD *leader, uint worker_id) {
  THD *thd = new THD();
  thd->system_thread = SYSTEM_THREAD_PARALLEL_WORKER;   // 新增枚举值
  thd->set_new_thread_id();
  thd->get_protocol_classic()->init_net(nullptr);
  *thd->security_context() = *leader->security_context();  // 有拷贝赋值
  thd->variables = leader->variables;
  thd->set_proc_info("parallel worker");
  thd->set_current_thd();
  return thd;
}
```

| 项 | 处理 | 不处理的后果 |
|---|---|---|
| `security_context` | 复制 | 权限错 / 越权 |
| `variables` | 拷贝 | `sql_mode` 不一致 |
| `current_thd` | 线程入口设置 | `Item` 求值崩 |
| `thread_id` / `PROCESSLIST` | 新 id + proc info | 无法 `KILL`、看不到线程 |
| PSI | 注册 `parallel_worker` 类别 | PFS 统计缺失 |
| `mem_root` | 每 worker 独立 | 跨线程写崩 |

### 10.2 TABLE

```cpp
// 设计稿
TABLE *OpenWorkerTable(THD *worker_thd, TABLE *leader_table) {
  TABLE *t = (TABLE *)my_malloc(key_memory_TABLE, sizeof(TABLE), MYF(MY_WME));
  if (open_table_from_share(worker_thd, leader_table->s, leader_table->alias,
                            /*db_stat=*/0, /*prgflag=*/EXTRA_RECORD,
                            /*ha_open_flags=*/0, t,
                            /*is_create_table=*/false,
                            /*table_def_param=*/nullptr)) { my_free(t); return nullptr; }
  return t;
}
```

`open_table_from_share()` 负责 `share->ref_count++`、创建 handler 并 `ha_open`；MDL 由 leader 持有到语句结束，worker 不单独申请。

**worker TABLE 的三个接线点**（漏一个就会崩或算错）：

| 接线点 | 处理 |
|---|---|
| `table->pos_in_table_list` | 必须非空：`Item_field` 的过滤率计算、`table->pos_in_table_list->map()`、代价模型都会解引用它。做法是**共享 leader 的 `Table_ref`**（只读对象，生命周期同语句），不新建 |
| `read_set` / `write_set` | worker 自己按查询列构造，不能共享 leader 的 `MY_BITMAP`——执行期会改写它 |
| `record[0]` / `record[1]` | 由 `open_table_from_share` 按 `TABLE_SHARE` 分配，worker 独立，不复用 leader 的 buffer |

### 10.3 事务与快照

worker 只读，复用 leader 的 `ReadView`（引用计数 +1），结束时 `view_close`，绝不 commit：

```cpp
// 设计稿
trx_t *worker_trx = thd_to_trx(worker_thd);
trx_start_if_not_started_xa(worker_trx, /*read_only=*/true, UT_LOCATION_HERE);
worker_trx->read_view = leader_trx->read_view;
trx_sys->mvcc->view_open(worker_trx->read_view, worker_trx);
```

因此排除：`SERIALIZABLE`、锁定读、DML。

### 10.4 内存

- 每 worker 一个 `MEM_ROOT`，语句结束统一释放；
- Exchange 队列总量 = `dop × 1MB`，超过 `parallel_mem_limit` 就降 dop；
- 本地排序/临时表的用量计入 worker 自己的 `tmp_table_size` 配额；
- 分配失败 → 报 `ER_OUTOFMEMORY`，不允许“部分结果”。

---

## 十一、代价模型与开关

### 11.1 变量

| 名称 | 作用域 | 默认 | 说明 |
|---|---|---|---|
| `optimizer_switch='parallel_query=on'` | session/global | **off** | 总开关（灰度期默认关） |
| `parallel_degree` | session | 4 | 每语句并行度上限；0 关闭 |
| `parallel_cost_threshold` | session | 50000 | 低于此代价不并行 |
| `parallel_rows_threshold` | session | 5000 | 表（或分区）行数门槛 |
| `parallel_partition_threshold` | session | 1024 | 分片数上限：多 range / ref 扫描的分段数超过它就不并行（切太碎，协调成本压倒收益） |
| `parallel_exchange_buffer_size` | session | 1MB | 每对 sender/receiver 的队列上限 |
| `max_parallel_workers` | global | 8 | 实例级 worker 配额 |

### 11.2 代价公式

```
parallel_cost = setup_cost × degree                     // 起线程 + open_table
              + serial_cost / degree                     // 扫描/计算摊薄
              + rows_exchanged × xfer_cost               // 行跨线程拷贝
              + merge_cost(rows_out, degree)             // 归并/去重

并行成立条件：parallel_cost < serial_cost
             且 rows ≥ parallel_rows_threshold
             且 serial_cost ≥ parallel_cost_threshold
             且 能拿到 degree 个 worker
```

初值：`setup_cost = 100`（页读单位）、`xfer_cost = 0.002`、`merge_cost = 0.001 × log2(degree)`。这三个数必须实测标定——它们取决于行宽、NUMA、缓存命中率，不能照抄别的系统。

并行度不是“取 CPU 数”，而是从“每个 worker 至少分到 `parallel_rows_threshold` 行”反推，再被上限与真实分区数双重收敛：

```
degree = min( parallel_degree,
              max(2, ceil(rows / parallel_rows_threshold)),
              real_partitions )        // 执行期由 parallel_scan_next_partition 得到
degree < 2  →  不并行
```

这样小表不会因为“开了并行”而多花建池成本，大表也不会因为 `parallel_degree` 设得小而浪费核。

### 11.3 决策顺序

```
1. 开关 / 只读 / 隔离级别 / 锁定读      → 否 ⇒ 串行
2. 表数、临时表、窗口、UDF、存储过程    → 不满足 ⇒ 串行
3. 引擎支持并行扫描？（第一版仅 InnoDB）→ 否 ⇒ 串行
4. 分区表？                             → 是 ⇒ 串行（P1；P2 再开）
5. 代价与行数门槛                       → 不满足 ⇒ 串行
6. 分片数（多 range / ref 的 NDV）> parallel_partition_threshold → 串行
7. 抢 worker 配额                       → 失败 ⇒ 串行（计 thread_refused）
8. 建并行计划 + 下发 worker 重新优化     → 失败/不等价 ⇒ 串行（计 plan_mismatch）
```

任何一步失败都**只退化，不报错**。

### 11.4 三个常量的标定方法

`setup_cost` / `xfer_cost` / `merge_cost` 抄不得，只能测。标定的关键是**把每个常量隔离出来**，用只包含该成本的查询去拟合：

| 常量 | 隔离方法 | 拟合 |
|---|---|---|
| `setup_cost`（每 worker） | 固定小表（如 1 万行）、固定查询（`COUNT(*)`），只变 `parallel_degree` 1→8，测墙上时间 | 截距 = setup × degree，斜率 ≈ 0（数据量没变） |
| `xfer_cost`（每行） | `SELECT * FROM t`（无过滤、无算子）degree 1→8，行宽分别取 100B / 1KB / 4KB | 斜率 = 每行拷贝成本；对行宽再回归一次得 per-byte |
| `merge_cost`（每行每层） | 输入已按排序键有序（避免 filesort 干扰），degree 固定 4，行数从 10 万到 1000 万 | 斜率 / `log2(degree)` = 单行单层比较成本 |

**单位换算**：MySQL 的代价单位是“页读”，不是毫秒。标定时先测一条全表扫描的墙上时间与它的 `cost`，得到 `ms → page_read` 的换算系数，再把上面三个毫秒值折算成页读单位。

**标定矩阵**（每个组合都要跑，否则常量只在实验室成立）：

- buffer pool 全命中 / 半命中 / 冷缓存；
- 行宽 100B / 1KB / 4KB（影响 xfer 与 merge）；
- 单 NUMA 节点 / 跨节点（影响 setup 与 xfer）。

阈值 `parallel_cost_threshold`、`parallel_rows_threshold` 用同一套基准反推：先算出“并行开始划算”的临界行数，再留 2~3 倍余量作为默认值。每次发版重跑一遍，常量随硬件代际更新。

---

## 十二、正确性边界

| 边界 | 原因 |
|---|---|
| 只读、非锁定读 | worker 的 trx 不持有行锁，加锁会破坏 THD 与锁的绑定 |
| 隔离级别 ≤ REPEATABLE READ | SERIALIZABLE 需要谓词锁，跨线程无法保证 |
| 无临时表 / 窗口 / UDF / 存储过程 | 这些算子的状态无法跨 DFO 合并（第一版） |
| 无 `COUNT(DISTINCT)` / `GROUP_CONCAT` / `JSON_ARRAYAGG` | 不可合并或顺序敏感 |
| 无并行 DML | 行锁归属与自增分配未解决 |

错误传播：worker 把错误码写进共享的 `Parallel_context::error` 并广播，coordinator 收齐后返回**第一个**错误；`KILL` 通过 `THD::killed`（atomic）轮询，百毫秒内退出。

MDL：leader 持 `MDL_SHARED_READ` 到语句结束，DDL 不可能在 worker 存活期间拿到 `MDL_EXCLUSIVE`；调试构建加 `TABLE_SHARE::ref_count` 断言。

### 12.1 兼容性矩阵

| 特性 | 第一版 | 说明 |
|---|---|---|
| Prepared statement | 支持 | worker 重建 PS（text 协议按 `?` 展开参数，binary 协议按类型回填），再走同一条重新优化路径 |
| 普通子查询 | 支持 | 子查询按同一套规则独立判定；相关子查询（依赖外层行）不并行 |
| 物化的 derived / CTE | 支持（P2） | 物化块是一个独立 query block，可单独并行；`merge` 进来的 derived 没有独立执行单元，不并行 |
| 视图 | 同 derived | 视图展开后按 derived 规则处理 |
| UNION | 支持（P2） | 分支并行 + gather；`UNION DISTINCT` 去重仍在 coordinator |
| 窗口函数 | 不支持 | `WindowIterator` 有缓冲/peer 语义，无法按行切分 |
| 内部临时表 | 不支持 | 临时表的状态属于单个 THD，跨 DFO 无法合并 |
| 存储过程 / UDF | 不支持 | 无法保证副作用可重入 |
| 复制 / 审计 / binlog | 只读，不写 | worker 不产生 binlog、不触发审计；`Query_result_send` 只在 coordinator |
| 权限检查 | 与 leader 一致 | worker 复制 `security_context`，不重新鉴权 |
| `INTO OUTFILE` / `INTO DUMPFILE` | 支持（P2） | 写文件在 coordinator 侧做，worker 只负责产出 |

---

## 十三、可观测性

`EXPLAIN ANALYZE` 的树形输出示例：

```
-> Aggregate: sum(t.x)  (actual time=812..812 rows=1 loops=1)
    -> Exchange(gather, dop=4)  (actual time=0.8..760 rows=1200000 loops=1)
        -> Parallel scan on t (partition=0/4)  (actual time=0.1..190 rows=300000 loops=4)
        -> Parallel scan on t (partition=1/4)  ...
```

- `EXPLAIN FORMAT=JSON` 里每个 DFO 带 `dfo_id` / `dop` / `exchange` / `partitions`；
- `optimizer_trace` 增加 `parallel_plan` 节点：切分点、dop、代价、被拒原因；
- 状态变量：`Parallel_stmt_started` / `_executed` / `_fallback` / `_error` / `_thread_refused` / `_plan_mismatch`；
- 每个“未选并行”的原因单独计数（`not_chosen_locking_read`、`not_chosen_tmp_table`…），与代码里的 cause 枚举一一对应；
- PFS：线程类别 `parallel_worker`，stage 增加 `parallel_scan/setup`、`/scan`、`/exchange_wait`、`/merge`。

**传统 `EXPLAIN` 格式怎么办**：它是“每张表一行”的表格，插一行 Exchange 会破坏列语义。约定是：

| 位置 | 显示 |
|---|---|
| 扫描行 | `Extra: Parallel scan (dop=4)`，`rows` 是单分区的估计行数 |
| 父节点（聚合/排序） | `Extra: Parallel exchange (gather, dop=4)` |
| 顶层 | `Extra` 追加 `; parallel`，便于 `grep` |

`EXPLAIN ANALYZE` 与 `FORMAT=TREE` 才输出真正的 DFO 树；传统格式只做“能看出用了并行、并行度多少”，不追求结构完整。

---

## 十四、分阶段落地、灰度与回滚

### P1：并行扫描 + 两阶段聚合（4~6 周）

- 范围：单表 `SELECT COUNT/SUM/MIN/MAX/AVG(...) FROM t WHERE ...`（无 GROUP BY）；**只支持非分区 InnoDB 表**，分区表直接拒绝并计数。
- 交付：worker 池 + 重新优化 + 等价校验；`handler::parallel_scan_*` + InnoDB 实现；gather Exchange；LOCAL/FINAL 聚合与 Item 树改写；开关/trace/EXPLAIN。
- 验收：8 核 4 worker 加速 ≥ 2.5x；结果逐位一致；`KILL` 百毫秒；串行回退 <1%。

### P2：排序、UNION、LIMIT + 分区表（6~8 周）

- merge Exchange + 本地 filesort；APPEND 分支并行；`LIMIT/OFFSET` 的本地截断与最终截断。
- **分区表并行**：按 7.5/7.6 的两级任务模型落地；验收要求裁剪位图不一致时能退化、`EXPLAIN` 显示每 DFO 的分区。
- 验收：`ORDER BY ... LIMIT` 的 P99 不劣于串行；分区表查询与串行结果逐行一致。

### P3：GROUP BY 与重分布（8~10 周）

- shuffle Exchange；三种聚合分布策略；并行 hash build。
- 验收：高基数 GROUP BY 加速 ≥ 2x，倾斜数据不出现单点拖尾（用 `plan_mismatch` 和 DFO 级耗时监控）。

### 合入切分（每个 PR 都能独立回滚）

| PR | 内容 | 依赖 | 独立验证 |
|---|---|---|---|
| P1-1 | worker THD 池 + 身份/PSI/kill | 无 | gunit：`current_thd`、kill、`security_context` |
| P1-2 | 计划重新优化 + `PlanShapeEqual` | 无 | gunit：同一 SQL 两次优化形状一致；人为改索引后不一致 |
| P1-3 | `handler::parallel_scan_*` + InnoDB 分区 | 无 | gunit：分区无重叠无空洞；分区数=1 时退化 |
| P1-4 | Exchange（gather）+ 迭代器 | 无 | 单测：背压、提前关闭、拷贝正确性 |
| P1-5 | 聚合改写 + FINAL 合并 | 无 | 单测：AVG/VAR 与串行逐位一致 |
| P1-6 | 优化器接入 + 变量 + trace/EXPLAIN | P1-1~5 | MTR：开关开关结果一致 |

### 灰度与回滚

`optimizer_switch` 是会话变量，连接时拷贝全局值——`SET GLOBAL` 只影响新连接：

| 粒度 | 操作 | 生效 |
|---|---|---|
| 会话 | `SET SESSION optimizer_switch='parallel_query=off'` | 下一条语句 |
| 单会话降度 | `SET SESSION parallel_degree=1` | 下一条语句 |
| 实例 | `SET PERSIST optimizer_switch='parallel_query=off'` + 连接回收 | 新连接 |
| 在跑语句 | `KILL QUERY` | worker 轮询退出（百毫秒） |
| 代码 | revert 单个 PR | 其余 PR 默认关闭，不受影响 |

灰度判断指标：`fallback/started < 5%`、并行 P99 不劣于串行、`workers_active < 0.8 × max_parallel_workers`、无新增错误码。任一不达标即暂停。

---

## 十五、与四家实现的对应关系

| 设计点 | PostgreSQL | DuckDB | OceanBase | ClickHouse | 本方案 v2 |
|---|---|---|---|---|---|
| 并行单元 | 进程（worker backend） | 线程 + pipeline task | SQC/DFO（跨机） | processor | **DFO（线程）** |
| 计划传递 | DSM 共享 | 进程内共享 | RPC 下发子计划 | 图直接构建 | **worker 重新优化 + 等价校验** |
| 切分依据 | 页 chunk 原子分配 | 行组（锁保护游标） | granule（亲和/共享池） | processor 分片 | **执行期动态分区** |
| 数据传递 | DSM + tuple queue | 不传（线程内闭环） | DTL channel | port + 队列 | **Exchange + 有界队列** |
| 保序 | `GatherMerge` | `batch_index` | DFO 序 | port 序 | **merge Exchange** |
| 聚合 | partial + final agg | 无（pipeline 内） | 局部/最终聚合 | 两阶段 | **LOCAL/FINAL + Item 树改写** |
| 失败退化 | worker 起不来 → leader 本地跑 | 并行度 ≤1 → 串行 | 资源不足 → 串行 | 降并发 | **任一步失败 → 退串行** |

---

## 参考

- 本知识库：[`09_parallel_execution.md`](09_parallel_execution.md)（MySQL 现状与四家实现剖析）、[`../09_executor_iterator.md`](../09_executor_iterator.md)（RowIterator 契约）、[`../08_access_path.md`](../08_access_path.md)（AccessPath→Iterator 翻译）
- MySQL 8.0.39 源码：`sql/event_scheduler.cc`（后台 THD 创建）、`storage/innobase/row/row0pread.cc`（B+ 树切分与 work-stealing）、`sql/table.h`（`open_table_from_share`）、`storage/innobase/trx/trx0trx.cc`（`trx_assign_read_view`）
- PostgreSQL 14：`nodeGather.c`、`nodeGatherMerge.c`、`parallel.c`（worker 生命周期与 DSM）
- DuckDB v1.4：`pipeline.cpp`、`pipeline_executor.cpp`、`row_group_collection.cpp`（morsel 领取）
- OceanBase 4.3：`ob_dfo_scheduler.cpp`、`ob_granule_pump.cpp`（DFO 下发与 granule 发放）
- ClickHouse 25.11：`PipelineExecutor.cpp`、`ExecutingGraph.cpp`（processor 图调度）
