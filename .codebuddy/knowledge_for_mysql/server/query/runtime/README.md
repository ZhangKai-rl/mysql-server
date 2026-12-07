# MySQL 执行期专题（Executor）

> 本目录是 [`query/09_executor_iterator.md`](../09_executor_iterator.md)（RowIterator 火山模型）的**横向展开**——那些迭代器要处理的特殊场景，各自独立成篇。

## 目录

- [这个目录讲什么](#这个目录讲什么)
- [文件索引](#文件索引)
- [与相邻文档的关系](#与相邻文档的关系)

---

## 这个目录讲什么

`query/09` 讲**迭代器框架**（火山契约、状态机、显式栈翻译）。本目录讲**具体执行能力的物理实现**：

```
query/09  RowIterator 框架
              │
              ├─ 排序/物化      → 01_filesort.md
              ├─ 内部临时表（跨层）    → 07_temptable.md
              │      ├─ TempTable 引擎自身 → 07_temptable_engine.md
              │      ├─ MEMORY 引擎自身   → 07_memory_engine.md
              │      └─ 两引擎横向对照   → 07_engine_comparison.md
              ├─ 子查询运行期    → 02_subquery_runtime.md
              ├─ CTE           → 03_cte.md
              ├─ 窗口函数       → 04_window_function.md
              ├─ join buffer   → 05_join_buffer.md
              └─ ROLLUP        → 06_rollup.md
```

这些主题的共同特点：**跨优化器与执行器边界**——优化器决定"用哪种策略"，执行器负责"怎么把它跑出来"。

| 主题 | 优化器侧（决定策略） | 执行器侧（本目录，实现机制） |
|---|---|---|
| 排序 | `optimizer/10` 的 Ordering index 选择 | filesort 算法、sort buffer、多路归并 |
| 子查询 | `optimizer/logical/03` 的 semi-join 五策略选择 | 物化引擎、IN2EXISTS 运行 |
| CTE | `optimizer/logical/04` 的 merge 判定 | 递归收敛循环、FollowTailIterator |
| 窗口 | `optimizer/10` 的临时表与排序 | partition/peer/frame 判定 |
| join buffer | `optimizer/10` 的 `setup_join_buffering` 决策 | BNL/BKA/HashJoin 的缓冲机制 |

---

## 文件索引

| 文件 | 核心内容 |
|------|----------|
| [01_filesort.md](01_filesort.md) | filesort：边装边溢、addon vs rowid、LIMIT 优化、多路归并 |
| [02_subquery_runtime.md](02_subquery_runtime.md) | 子查询运行期：物化、IN2EXISTS、semi-join 五策略运行期 |
| [03_cte.md](03_cte.md) | CTE（含递归）：merge/materialize 决策、递归收敛循环 |
| [04_window_function.md](04_window_function.md) | 窗口函数执行内部：流式 vs 缓冲、frame 语义 |
| [05_join_buffer.md](05_join_buffer.md) | join buffer：BNL 改 hash join、BKA、build/probe/spill |
| [07_temptable.md](07_temptable.md) | 内部临时表**跨层载体**：RAM→mmap→InnoDB 四级降级链、error=135 协议语义、`create_ondisk_from_heap` 换内脏、`create_tmp_table` 的 hash_field 与四类键、共享物化与各算子的使用 |
| [07_temptable_engine.md](07_temptable_engine.md) | **TempTable 引擎自身**（9771 行）：WL#8117 奠基设计；Storage 分页 deque / Block-Chunk-Header bump allocator / Allocator 两策略与 shared_ptr kludge；★ **mmap 中间层专章**（`fetch()` 全链路 `O_TMPFILE`+`my_fallocator(0xa)`+`MAP_SHARED`+立即 `my_close`、`Source`→`Header`、两级配额状态机与水位回落、PFS 双 key、与真落盘 InnoDB 的本质区别）；Cell-Column-Row-Indexed_cells 字节布局；三种 Index 与 Cell_calculator 接 `CHARSET_INFO`；分片 KV store、lock-free 池、handler 契约；★ 历史 bug（#27978968 / #102468 / #31091089 / #33242407）与 WL 全表 |
| [07_memory_engine.md](07_memory_engine.md) | **MEMORY(HEAP) 引擎自身**（5226 行）：`HP_SHARE`/`HP_BLOCK` 分层 `HP_PTRS` 树与 O(1) 地址换算；定长行 + 删除标记 + `del_link` 空闲链；★ **线性哈希完整实现**（`hp_write_key` Litwin 桶分裂逐段拆解 / `hp_delete_key` 末尾回填与 `hp_movelink` / `heap_write` 回滚差异 / 复杂度总表）；BTREE 实为 `mysys/tree.cc` TREE；`ha_heap` 契约与 `max_heap_table_size` 换算；★ M1~M7 历史问题、有编号 bug、MTR 实证、8.0 版本演进 |
| [07_engine_comparison.md](07_engine_comparison.md) | **两引擎横向对照**：引擎选择决策与 8.0.2 默认变更、可量化对照表、五变量适用矩阵、迁移时静默改变的行为、设计前提 vs 真 bug 分类、性能回归的版本决策（Bug#98782/99593/107700）、MTR/gunit 覆盖不对称、八条研发结论 |
| [08_materialization.md](08_materialization.md) | 物化：MaterializeIterator、LIMIT 内建、invalidators |
| [09_parallel_execution.md](09_parallel_execution.md) | 并行执行：MySQL 为什么没有查询内并行、InnoDB 并行读（work-stealing 队列 + 惰性 split）完整剖析；四家开源实现代码级对照——PostgreSQL Gather/GatherMerge/并行扫描分片/DSM+tuple queue、DuckDB pipeline 执行循环 + 行组领取、OceanBase PX 的 DFO 下发与 Granule 双模式、ClickHouse Processor 图的 `updateNode` 调度 |
| [10_parallel_query_design.md](10_parallel_query_design.md) | MySQL 8.0.39 并行查询**设计方案 v2**：DFO + Exchange 架构、并行化 pass（扫描/聚合/排序/UNION/LIMIT 切分点）、worker 重新优化 + 计划结构等价校验、执行期动态分区、两阶段聚合与 Item 树改写、gather/merge Exchange 与背压、代价与开关、灰度回滚、P1/P2/P3 路线 |
| [06_rollup.md](06_rollup.md) | ROLLUP：多层聚合与分组列 NULL 化 |

---

## 与相邻文档的关系

```
../README.md          主链：文本 → RowIterator 树
        │
        ├── ../09_executor_iterator.md   RowIterator 框架（本目录的上游）
        │
        └── 【本目录】        执行期专题（框架的横向展开）
                 │
                 ▼
        ../../handler.md      handler 接口（position/ref/rnd_pos）
        ../../../innodb/row_search.md  InnoDB 取行
        ../../../innodb/           InnoDB 存储引擎
```

- **与 `query/09` 的分工**：09 讲"迭代器怎么组织"，本目录讲"某个具体能力怎么实现"。例如 hash join 的**迭代器状态机**在 09，hash join 的 **build/probe/spill 缓冲细节**在 05。
- **与 `optimizer/` 的分工**：优化器决定策略（如"用 Materialize 而非 FirstMatch"），本目录讲该策略在执行期怎么跑。
- **与 handler / InnoDB 的分工**：本目录到"迭代器产出一行"为止；handler 接口语义见 [`../../handler.md`](../../handler.md)，InnoDB 取行见 [`../../../innodb/row_search.md`](../../../innodb/row_search.md)。

---

## 参考

本目录相关资料：

| 资料 | 对应 |
|---|---|
| **Graefe《Volcano》(1990)** | 迭代器框架（`query/09` 第 1 节） |
| **Graefe《Query Evaluation Techniques for Large Databases》(1993)** | sort-merge / hash join（`05_join_buffer.md`、`01_filesort.md`） |
| 官方文档 *Internal Temporary Table Use in MySQL* | `07_temptable.md` |
| 官方文档 *Window Functions* | `04_window_function.md` |
| 官方文档 *WITH (Common Table Expressions)* | `03_cte.md` |
| 官方文档 *Optimizing IN/=ANY Subqueries* | `02_subquery_runtime.md` 的优化器侧背景 |
| 内核月报 2021/06《Semi-join 优化与执行逻辑》 | `02_subquery_runtime.md` |
