# MEMORY 与 TempTable 横向对照：引擎选择、代价与迁移

> **本篇在四篇中的位置**：
>
> | 篇 | 职责 |
> |---|---|
> | [`07_temptable.md`](07_temptable.md) | 跨层载体：建表/键设计、降级链、error=135、各算子怎么用 |
> | [`07_temptable_engine.md`](07_temptable_engine.md) | TempTable 引擎自身 9771 行（含 mmap 中间层专章） |
> | [`07_memory_engine.md`](07_memory_engine.md) | MEMORY 引擎自身 5226 行（含线性哈希完整实现） |
> | **本篇** | **两引擎横向对照**：选哪个、代价差多少、切换会静默改变什么、历史回归与版本决策 |
>
> 本篇不复述两引擎各自的实现细节，只做对照与决策。所有数字/bug 号都标出处，【未证实】的明确标注，不编造。
>
> **关于模板准入的适用性**：本篇是**横向决策/对照篇**，不是模块源码剖析篇，因此不套用模板 ⑮ 的「代码占比 45~53%」与 ⑥ 的「完整原代码」判据——它的主体是取舍表、版本决策表与 MTR 实证，源码级剖析分别在两篇引擎专篇。但模板 ⑰（官方材料与 WorkLog）、⑨（事实错误自查）、⑧（不列源码位置索引）、⑫（不写勘误章）、「参考四类资料源」仍全部适用。唯一需要源码的地方是 6.2.1 的**双引擎逐层调用栈对照**。

## 目录

- [一、引擎选择决策](#一引擎选择决策)
- [二、可量化横向对照](#二可量化横向对照)
- [三、五变量适用矩阵与迁移静默变化](#三五变量适用矩阵与迁移静默变化)
- [四、历史 bug：设计前提 vs 真 bug（含 4.4 未证实清单）](#四历史-bug设计前提-vs-真-bug)
- [五、性能回归的版本决策](#五性能回归的版本决策)
- [六、MTR / gunit 实证（含 6.2.1 双引擎逐层调用栈对照）](#六mtr--gunit-实证)
- [七、对内核研发者的八条结论](#七对内核研发者的八条结论)
- [参考](#参考)

---

## 一、引擎选择决策

### 1.1 `internal_tmp_mem_storage_engine` 的完整语义

这是 **session 变量**（WL#8117 原文："A new **session** config variable is introduced"），只有两个取值：`TempTable`（默认）与 `MEMORY`。**8.0.27 起设置 session 值需要 `SESSION_VARIABLES_ADMIN` 或 `SYSTEM_VARIABLES_ADMIN`**（手册 10.4.4）——应用侧的 `SET SESSION` 可能因此报错。

| 取值 | 语义 |
|---|---|
| `TempTable` | 变长 cell 数组紧凑存 VARCHAR/VARBINARY；8.0.13 起支持 BLOB/TEXT/JSON/GEOMETRY；**全局** RAM 池 `temptable_max_ram` 耗尽后按配置溢出到 mmap 临时文件或 InnoDB 磁盘内部临时表 |
| `MEMORY` | 定长行、HASH/BTREE、表锁；内部临时表上限 = `min(tmp_table_size, max_heap_table_size)`，超限自动转磁盘表；含 BLOB/TEXT 直接强制落盘 |

### 1.2 默认值的精确版本

| 版本 | 变化 | 出处 |
|---|---|---|
| **8.0.2**（2017-07-17 DMR） | **TempTable 取代 MEMORY 成为默认**，引入 `internal_tmp_mem_storage_engine`、`temptable_max_ram`（1 GiB）、PFS `memory/temptable/physical_ram` + `physical_disk` | 8.0.2 Release Notes，标注 WL#8117 |
| 8.0.13 | TempTable 支持 BLOB（WL#11452） | 手册 10.4.4 |
| 8.0.16 | `temptable_use_mmap` 引入；`internal_tmp_disk_storage_engine` 取消，磁盘内部临时表一律 InnoDB | 手册 10.4.4 |
| 8.0.23 | `temptable_max_mmap` 引入（默认 1 GiB） | 手册 10.4.4 |
| 8.0.26 | `temptable_use_mmap` 弃用（WL#14124）；Bug#102468 修复 | WL#14124 / 8.0.26 RN |
| 8.0.27 | session 设置需特权 | 手册 10.4.4 |
| 8.0.28 | **`tmp_table_size` 重新对 TempTable 生效**，语义变为"单表上限"（WL#14647）；Bug#33242407 修复 | 8.0.28 RN |

> ⚠️ **WL#14647 的 Worklog 页面不公开**（返回 "UNABLE TO LOCATE TASK"），编号由 8.0.28 Release Notes 一手确认。本篇此前若写"WL#14647 页面"是不准确的。

### 1.3 什么场景该显式选 MEMORY

**官方没有推荐"应显式选 MEMORY"的条目**。手册 18.3 只给事实，且明确列出 MEMORY 的负面特性：单线程执行 + 表锁争用限制写混合负载扩展性、HASH 索引高重复度时更新/删除显著变慢、并发使用会变慢。淘宝月报 2019/04 反而"建议选择新的 Temptable 引擎"。

**社区里"切 MEMORY"几乎都是版本相关的性能 workaround，不是结构性优势**（详见第五章）。可考虑的场景需要同时满足：

- 表宽固定、无 BLOB/TEXT（否则 MEMORY 直接落盘）
- 写并发低（表级锁不是瓶颈）
- 数据量可控在 `min(tmp_table_size, max_heap_table_size)` 内
- 目标版本存在已确认的 TempTable 回归且无法升级（如 8.0.29~8.0.36 的 Bug#107700）

### 1.4 切换的八个已知陷阱

1. `tmp_table_size` / `max_heap_table_size` 对 TempTable **曾完全无效**——WL#8117 原文："the currently existing config variables ... `--tmp-table-size` and `--max-heap-table-size` have **no effect** on tables created in the new engine"（还标注 "To be clarified in the documentation"）。8.0.28 后 `tmp_table_size` 才以单表上限的新语义回归
2. `temptable_max_ram` 是**全局共享**（跨会话）配额，不是每表；且**不计入**每线程 TLS 内存块（首次请求 <1 MiB 时约 1 MiB，持有到线程退出）
3. `temptable_max_mmap = 0` 等价于 `temptable_use_mmap = OFF`，且**优先于**后者
4. **`Created_tmp_disk_tables` 不统计 mmap 文件产生的磁盘临时表**（手册明示 "Due to a known limitation"）——默认 TempTable 溢出走 mmap，所以迁移后该计数器会显得"变好"
5. 新增 `tmpdir` 依赖：mmap 临时文件建在 `tmpdir`、创建后立即 unlink（`ls` 不可见），空间由 OS 持有直到文件关闭或 mysqld 退出
6. 8.0.27 起 session 设置需特权
7. MEMORY 侧：`VARCHAR` 按最大长度填充；BLOB/TEXT 直接触发磁盘表；UNION 中 SELECT 列表含最大长度 >512 的字符串列也强制落盘
8. `big_tables` 可强制落盘以跳过"先建内存表再转换"的开销（对 MEMORY 尤其有意义）

---

## 二、可量化横向对照

| 维度 | MEMORY (HEAP) | TempTable | 出处 |
|---|---|---|---|
| 行格式 | **定长**；VARCHAR/VARBINARY 补齐到最大列长（等价 CHAR/BINARY） | 变长：cell 数组，每 cell = NULL flag + 长度 + 数据指针，**每 cell 16 B**，列值连续无 padding；全定长表退化为整行 memcpy | 手册 10.4.4 "Internal Temporary Table Storage Format" |
| BLOB/TEXT | **不支持**，含则强制磁盘表 | 8.0.13 起支持 BLOB/TEXT/JSON/GEOMETRY；不支持 RTREE 索引、不支持 partial BLOB update；读 BLOB 返回指向表内数据的浅指针 | 手册 18.3 / 10.4.4 / WL#11452 |
| 索引算法 | HASH（默认，**线性哈希**）+ BTREE（`mysys` TREE 红黑树）；最多 64 索引/表、16 列/索引、key 3072 B | O(1) hash（`std::unordered_(multi)set`）+ O(log N) tree（`std::multiset`），各自支持 unique/non-unique；无索引则无索引开销 | 手册 18.3 / WL#8117 / 本仓库源码 |
| 索引更新 | **支持**（`heap_update` 删旧键 + 写新键 + memcpy） | **不支持**：`storage/temptable/src/table.cc` 注释 "Index update is unsupported. See bug #27978968 ... removed the support" | 本地源码 / Bug#102468 |
| 并发模型 | 特性表 "Locking granularity = **Table**"、无 MVCC、无事务 | WL#8117 硬性 FR：「one inserter + multiple insertion-order readers，每个 reader 用不同 handler 对象，**全部在同一线程内交错执行**，新插入不得使任何 reader 游标失效」；源码层有 16384 分片 KV + lock-free 池，但**官方无"靠分片解决并发"的表述**【未证实】 | 手册 18.3 / WL#8117 / 本地源码 |
| 内存配额 | **每表** `min(tmp_table_size, max_heap_table_size)`；显式 MEMORY 表仅 `max_heap_table_size`（默认 16 MB），CREATE/ALTER/TRUNCATE 时的值锁定该表生命周期 | **全局 + 每表双层**：`temptable_max_ram` 1 GiB（min 2 MiB）+ `temptable_max_mmap` 1 GiB；8.0.28 起每表 `tmp_table_size` 16 MiB。有效上限 ≈ `min(tmp_table_size, max_ram + max_mmap)` | 手册 10.4.4 / 18.3 / 8.0.28 RN |
| 单行内存公式 | `Σ_BTREE(max_key_len + 4·sizeof(char*)) + Σ_HASH(2·sizeof(char*)) + ALIGN(row_len+1, sizeof(char*))` | `16 B × N_cells + Σ 实际数据长度`（无 padding） | 手册 18.3 / 10.4.4 |
| 降级链 | 内存 →（超限）**整表转换**为 InnoDB（8.0.15 及之前可选 MyISAM，8.0.16 起仅 InnoDB）；用户创建的 MEMORY 表**不转换** | 内存 →（RAM 满）**mmap 临时文件**（数据不在 RAM/文件间搬移，RAM 腾出后新块可回 RAM）→（MMAP 满/OFF）→ **新建** InnoDB 磁盘表 | 手册 10.4.4 / WL#8117 / `temptable_fallback.test` |
| 重启持久性 | 表定义在数据字典保留、**数据全丢**；`init_file` 可重新填充 | 内部临时表瞬态；mmap 文件在 mysqld 关闭/异常退出时由 OS 回收 | 手册 18.3 / 10.4.4 |
| 复制行为 | **有专门协议**：source 重启后首次使用该表往 binlog 写 `DELETE`（8.0.22 起 `TRUNCATE TABLE`），即使 ROW 格式/只读也写；replica 重启同样写并传下游；`max_heap_table_size` **不被复制**（Bug#48666 可致 replica `Table is full`） | 内部临时表不进 binlog（**严格的一手表述【未证实】**，从"内部临时表"性质推断） | 手册 19.5.1.21 / replication-features-memory |
| `position()` / rowid | `HP_HEAP_POSITION{ptr, record_no}` 16 B；手册未定义 position 稳定性【未证实】，但已删行空间被新插入复用，物理位置会复用 | **硬性 FR**："positions reported by `position()` must be stable: even if a write happens later, the position of the row mustn't be changed"；须支持 `rnd_pos()` 后续 `rnd_next()`；`rnd_init()` 后须先 `rnd_next()` 才能 `position()` | WL#8117 / 本地 `handler.h` |
| 崩溃恢复 | 无（数据丢失）；手册称 "vulnerable to crashes, hardware issues, power outages" | 无 redo 需求；临时文件创建后立即 unlink，异常退出由 OS 回收；磁盘内部临时表不需 redo（但需 undo） | 手册 18.3 / WL#8117 |
| 索引项 | `HASH_INFO` 32 B（next_key/ptr_to_rec/hash + 对齐）或 TREE 节点（键尾附 recpos） | `Indexed_cells` 16 B 解释器，不拷贝键数据，指向 Storage 元素/Row/输入 key buffer | 本地源码 |

### 2.1 Benchmark：官方数据缺失，社区数字须绑定版本

**未找到 Oracle 官方发布的 MEMORY vs TempTable 完整 benchmark 套件或通用性能倍数**【无官方基准数据】。WL#8117 只有设计目标："Performance must be at least as good as for current in-memory tables"、"最常见模式是顺序 insert + 顺序 `rnd_next()`，必须非常高效"。

可量化锚点（默认值）：`max_heap_table_size = 16 MB`、`tmp_table_size = 16 MiB`、`temptable_max_ram = 1 GiB`、`temptable_max_mmap = 1 GiB`、TempTable cell = 16 B、每线程 TLS 块通常 1 MiB 且不计入 `temptable_max_ram`。

社区实测数字见第五章，**均为单报告者单次环境测量，不可外推为通用结论**。

---

## 三、五变量适用矩阵与迁移静默变化

### 3.1 五个变量的适用矩阵

| 变量 | MEMORY 作内部临时表 | TempTable 作内部临时表 | 显式 `CREATE TABLE ENGINE=MEMORY` |
|---|---|---|---|
| `max_heap_table_size` | ✔ 与 `tmp_table_size` 取**较小值**（默认 16 MB） | ✘ **无效**（WL#8117 明确） | ✔ 唯一上限 |
| `tmp_table_size` | ✔ 取较小值 | **8.0.28 前 ✘；8.0.28 起 ✔ 单表上限**（默认 16 MiB，超限转 InnoDB） | ✘ |
| `temptable_max_ram` | ✘ | ✔ **全局** RAM 上限（默认 1 GiB，min 2 MiB；不含每线程 TLS 块，shared-block 计量有 Bug#29890126） | ✘ |
| `temptable_max_mmap` | ✘ | ✔ **全局** mmap 上限（8.0.23 引入，默认 1 GiB；=0 禁用 mmap，优先于 `use_mmap`） | ✘ |
| `temptable_use_mmap` | ✘ | ✔ 全局（8.0.16 引入默认 ON；8.0.26 弃用；session 设置报 `ER_GLOBAL_VARIABLE`） | ✘ |

### 3.2 切换时会"静默改变"的行为

| 项 | MEMORY → TempTable | TempTable → MEMORY |
|---|---|---|
| 参数语义 | `max_heap_table_size` 突然失效；`tmp_table_size` 在 <8.0.28 完全失效、≥8.0.28 变单表上限；必须重新理解两个 `temptable_max_*` 为**全局共享池** | 恢复"每表配额"，总量随并发会话线性增长；三个 `temptable_*` 全部失效 |
| 内存口径 | 从"每表 + 会话累加"变"全局 1 GiB RAM + 1 GiB mmap"；引入每线程 ~1 MiB TLS 块不计入配额；PFS `physical_ram`/`physical_disk` 成为主要观测手段 | PFS temptable 仪表归零；无等价的全局内存仪表 |
| 状态变量 | `Created_tmp_disk_tables` 因 mmap 溢出**不计数**而显得"变好"；`Created_tmp_tables` 仍递增 | mmap 溢出消失，磁盘转换变得可见，计数器可能"突然升高" |
| `tmpdir` 依赖 | 新增：mmap 溢出文件、创建即 unlink（`ls` 不可见，需 `lsof +L1`）；空间不足成为新故障面 | 消失：降级走 InnoDB session 临时表空间（`innodb_temp_tablespaces_dir`） |
| BLOB/TEXT | 从"必然落盘"变"可内存处理"（8.0.13+），查询计划与 IO 特征改变 | 含 BLOB/TEXT 的查询重新强制磁盘临时表 |
| COUNT / 聚合 | 大结果集受 TempTable 特定版本回归影响（见第五章）；>255 聚合函数在 8.0.22/8.0.23 直接报错（8.0.26 修）。**结果值不变，变的是耗时/是否溢出** | 规避上述回归，但失去 BLOB 内存化与变长行省内存优势 |
| 权限 | 8.0.27 起 session 设置需 `SESSION_VARIABLES_ADMIN` / `SYSTEM_VARIABLES_ADMIN` | 同左 |
| `big_tables` | 仍可强制落盘 | 手册明确建议用其跳过"内存→磁盘转换"开销 |

> 二手补充（【二手/未逐字核实】）：有转载的淘宝月报《Count(Distinct) ERROR》称 `sql_big_tables=ON` 可绕过 `COUNT(DISTINCT)` 在集合合并阶段因 `tmp_table_size` 不足出错、并称"本质是一个 bug"。未读原文，不作定论。

---

## 四、历史 bug：设计前提 vs 真 bug

### 4.1 TempTable 侧

| 编号 | 性质 | 结论 / 修复版本 |
|---|---|---|
| **#27978968** `TEMPTABLE::TABLE::UPDATE MAY CORRUPT THE TABLE` | **设计前提（不会修）** | 本地源码 `storage/temptable/src/table.cc` 明确 "Index update is unsupported ... for a commit that **removed the support** (as at that moment it was a dead code)"——官方主动删除了该能力，不是待修缺陷 |
| **#102468** `Temptable storage engine returns error: doesn't support update of indexes` | **真 bug，8.0.26 修** | 8.0.22/8.0.23 上 SELECT 列表 >255 个聚合函数 → `ERROR 1178 (42000)` 或 `ERROR 1022 (23000)`；根因"保存索引列 field position 的内部变量溢出"；Bug#103317 为其重复 |
| **#31091089** | 真 bug（debug 断言） | `Indexed_cells::cell_from_mysql_buf_index_read()` 未考虑"非 NULL 且零长度"列；8.0.26 RN 收录。仅检索到 GreatSQL 镜像提交标题，Oracle 一手 bug 页未抓到【部分未证实】 |
| **#33242407** | **真 bug，8.0.28 修** | 8.0.28 RN：聚合临时表 UPDATE 插入新行使表搬盘并在新表重试，**搬盘前准备的 BLOB 指针变陈旧**导致失败 |
| **#29890126** `TEMPTABLE ALLOCATOR DOESN'T TRACK RAM-CONSUMPTION FOR SHARED-BLOCK` | **真 bug；本仓库测试写成时仍未修** | `temptable_disk.test` 注释："Greater-or-equal must be used as memory for shared-block is not accounted for. **After fixing Bug #29890126 ... we can switch to using equal-operator**"，断言只能用 `>=` |
| **#28598943** `TEMPTABLE STORAGE ENGINE DOES NOT HONOUR THE TMPDIR OPTION` | 真 bug（已修） | 本仓库 `suite/sys_vars/t/tmpdir_basic_debug.test` 头部原文；用 `DBUG_PRINT("enter")` 断言 `create_temp_file` 的 dir 参数 |
| Bug#99593 / 内部 #30562964 | 真回归，8.0.21 修 | 8.0.18 引入的 `SELECT DISTINCT` / UNION+COUNT 性能回归（37 s 级） |
| **Bug#107700** | 真性能 bug，**8.0.37 / 8.4.1 / 9.1.0 修** | 见第五章 |

### 4.2 MEMORY 侧

| 编号 | 性质 | 结论 |
|---|---|---|
| **#55472** | 真 bug，已修（5.5.6） | `DELETE ... ORDER BY` 在 `hp_rfirst` 断言/崩溃；根因 Bug#36569 的 ORDER BY 索引优化**未跳过 HASH 等无序索引**；修复 `test_if_order_by_key()`；回归用例在本仓库 `heap_hash.test` |
| **#48666** | 已知问题 | `max_heap_table_size` 不被复制，可致 replica `Table is full` |
| #18233 / #29527115 / #24364448 / #8371 / #27643 / #44771 | 真 bug，已修 | 组合 HASH 索引只返 1 行 / 错误结果 / 不提供排序 / `rec_per_key` / `table is full` 等；回归用例在 `heap.test`、`heap_hash.test` |
| #27799513 `POTENTIAL DOUBLE FREE OR CORRUPTION OF HEAP (HP_INFO)` | 【部分未证实】 | 官方 commit 摘要（"Bytes for storing key length is wrongly set for HEAP tables"），未读 commit 全文 |

### 4.3 手册 18.3 的结构性限制（设计前提，不会修）

不支持 BLOB/TEXT；定长行；表级锁/无 MVCC/无事务/无外键；不能分区；重启丢数据；**删单行不回收内存**（只有整表删除或 `ALTER TABLE ENGINE=MEMORY` 重建才回收）；索引上限 64/表、16 列/索引、key 3072 B；HASH 高重复度时更新/删除显著变慢；用户创建的 MEMORY 表永不转磁盘；复制语义特殊；非 TEMPORARY MEMORY 表在所有客户端间共享；`MAX_ROWS` 只是提示。

⇒ **判断标准**：这些是同一个取舍（"整表常驻内存、定长行、表锁、不持久"）的不同侧面，Oracle 的路线不是修 MEMORY，而是 WL#8117 另起 TempTable 逐条替换。

### 4.4 本篇未证实项（不采信、不外推）

| 项 | 状态 |
|---|---|
| 两引擎通用 benchmark | **无 Oracle 官方完整基准套件**；WL#8117 只有设计目标 "Performance must be at least as good as for current in-memory tables" |
| WL#14647 | Worklog 页面返回 "UNABLE TO LOCATE TASK"，编号由 8.0.28 RN 确认 |
| Bug#27799513 / Bug#31091089 / Bug#28598943 | 未读 commit 全文 / 未抓 Oracle 一手 bug 页 / 由本仓库 MTR 头部证实但未抓外部页面 |
| 手册 "M1~M7" 编号 | 官方 18.3 无此编号体系，是知识库为归纳方便自定义的 |
| TempTable 内部临时表"不进 binlog" | 缺严格一手表述，从"内部临时表"性质推断 |
| "TempTable 靠分片解决并发" | 官方无此表述；WL#8117 只保证 one inserter + 多 reader 同线程交错 |
| 淘宝月报 2020/02 的 `.frm` 说法 | 与 8.0 数据字典事实矛盾，二手材料不可直接引用 |
| `sql_big_tables` 绕过 `COUNT(DISTINCT)` 报错 | 【二手/未逐字核实】有转载月报称"本质是一个 bug"，未读原文 |

---

## 五、性能回归的版本决策

**社区"切 MEMORY 提速"的三个案例，全部是版本相关 bug，且有一个被官方反证**：

| 场景 | 数字 | 结论 |
|---|---|---|
| 8.0.19 `world.city` GROUP BY AVG；DBT3 SF10 `customer` GROUP BY | 报告称 TempTable ~3.0 ms vs MEMORY ~2.65 ms、~1150 ms vs ~1030 ms（"MEMORY 快约 10%"） | **Bug#98782 最终 Can't repeat**：Oracle 30 样本复测 trunk 上 TempTable 中位数反而快 **+7.65%~+12.44%**、均值快 ~+8.9%~+9.6% |
| 8.0.20 `SELECT COUNT(*) FROM (joinit UNION joinit2)`，两表各约 2M 行 | TempTable 36.7~37.9 s vs MEMORY 6.6~7.7 s（约 **5.7×**） | 确认为 Bug#99593 / 内部 #30562964 "8.0.18 PERFORMANCE REGRESSION IN SELECT DISTINCT"，**8.0.21 修复**，修复后 0.05 s |
| 8.0.29，3,974,299 行 `GROUP BY ... count(*)` | TempTable **14.19 s** vs MEMORY **3.84 s**（约 3.7×），官方 changelog 称 "at least twice as slow" | 真 bug **Bug#107700**，**8.0.37 / 8.4.1 / 9.1.0 修复**；根因 allocator `deallocate()` 在 `update()` 中因局部 `Row` 对象被调数百万次而反复销毁/重建 block |

⇒ **迁移前先确认目标版本是否已含 8.0.21 / 8.0.26 / 8.0.37 修复**。任何"MEMORY 更快"的结论都必须绑定版本与 workload；没有官方通用 benchmark。这些数字均为单报告者单次环境测量。

**版本分叉是容量规划的头号陷阱**：跨 8.0.27/8.0.28 边界，`tmp_table_size` 从"对 TempTable 完全无效"变成"单表上限"，必须按版本分叉配置。

---

## 六、MTR / gunit 实证

### 6.1 TempTable 侧（本仓库）

| 文件 | 核心断言 |
|---|---|
| `temptable_fallback.test` | **5 场景**对照降级链。前置 `SET debug='+d,filesort_force_sort_row_ids'` 禁用 addon-field 排序以避免 `StreamingIterator` 减少物化 + `not_hypergraph.inc`；查询为 6 路自连接 `t1..t6` + `ORDER BY 1 LIMIT 2`，表 `t(c VARCHAR(128))` 4 行×128 B。① MEMORY 默认 → success；② MEMORY `max_heap_table_size=16384` → ondisk_fallback；③ TempTable 默认 → success 且 `physical_disk.count_alloc` **不变**；④ `temptable_max_ram=2MiB` → use_tempfiles（`count_alloc` 上升）；⑤ 注入 `temptable_fetch_from_disk_return_null` 模拟双耗尽 → 溢出到新 InnoDB 表（`Created_tmp_disk_tables` 2） |
| `temptable_disk.test` | 4 组：① `temptable_use_mmap` GLOBAL-only（session 设置 → `ER_GLOBAL_VARIABLE`、NULL → `ER_WRONG_VALUE_FOR_VAR`）；② `use_mmap=false` → `physical_disk.count_alloc = 0`；③ `use_mmap=true` + `LONGBLOB` → `count_alloc > 0`；④ RAM=2 MiB + MMAP=4 MiB → `physical_ram.sum >= 2 MiB`（因 Bug#29890126 只能用 `>=`）、`physical_disk.sum = 4 MiB + 64` |
| `mem_cnt_temptable_keys.test` | 头部 `# WL#13458 Global and session memory allocation limits.`；验证 `physical_ram` / `physical_disk` 能被 `mem_cnt_check_err.inc` 正确计量 |
| `temptable.test` | `SET SESSION internal_tmp_mem_storage_engine='TempTable'` 后的基础功能；注释说明用 `--sorted_result` 而非 `ORDER BY` 以免改变执行计划 |
| 其余 | `temptable_basic` / `_256_fields` / `_no_pad_collation` / `_myisam` / `_error_injection` / `_tests_injection` |

### 6.2 MEMORY 侧（本仓库）

| 文件 | 核心断言 |
|---|---|
| `heap.test` | 唯一/非唯一键、部分键、NULL 键、全表删除、VARCHAR、BTREE keys；Bug#6082/#6748/#6878/#8489/#10566/#3094/#18233 |
| `heap_hash.test` | HASH 索引全族：`primary key using HASH`、非唯一、NULL、部分键、`# records estimate`、`delete_all_rows()` 更新 `#hash_buckets`、`rec_per_key`（Bug#8371）、代价对比、Bug#27643 / **#55472** / #44771 / #24364448 / #29527115 |
| 其余 | `heap_btree` / `heap_auto_increment` / `heap_*_myisam` / `ps_4heap` / `strict_autoinc_3heap` / `ctype_utf8mb4_heap` / `innodb_tmp_table_heap_to_disk` |

### 6.2.1 ★ 同一操作的双引擎调用栈逐层对照

> 前面都是表格与决策，这一节把"写一行"这件事在两引擎里**逐层展开**，是本篇唯一需要读源码的地方。所有函数名均在本仓库 8.0.39 实测。

```
【写入一行：server 公共前段】
sql/handler.cc  handler::ha_write_row(buf)
    MYSQL_TABLE_IO_WAIT { error = write_row(buf); }
    if (error) return error;              ← 135 在两引擎里都从这里冒出
                    │
      ┌─────────────┴──────────────────────────────┐
      ▼ MEMORY (ha_heap)                            ▼ TempTable (temptable::Handler)
ha_heap::write_row                          Handler::write_row
  → heap_write(info, record)                 → m_opened_table->insert(mysql_row)
    ├─ next_free_record_pos(share)           → Table::insert
    │    ① del_link 非空 → 摘链头复用          ├─ m_rows.allocate_back()
    │    ② 否则需新块时检查表满                 │    → Storage::allocate_back()
    │       records > max_records               │      → Allocator<uint8_t>::allocate(page_size())
    │       || data+index >= max_table_size    │        → AllocationScheme::block_source()
    │       → HA_ERR_RECORD_FILE_FULL(135)     │          RAM→MMAP 试算/回滚 → throw 135
    │    ③ hp_get_new_block 扩块               │        → Block::allocate → Chunk(8B offset)
    ├─ for each keydef:                        ├─ 【全定长】memcpy(row, mysql_row, reclength)
    │    (*keydef->write_key)(...)             └─ 【变长】new (row) Row(...)
    │      HASH  → hp_write_key（桶分裂）             → Row::copy_to_own_memory
    │      BTREE → hp_rb_write_key（tree_insert）        → Allocator::allocate(8+16N+ΣL)
    ├─ memcpy(pos, record, reclength)          └─ Table::indexes_insert
    │  pos[reclength]=1（删除标记）                → Index::insert
    ├─ ++records; if ==blength 则翻倍              Tree / Hash_unique / Hash_duplicates
    └─ 失败：逆序 delete_key 回滚 + 挂回 del_link     → Cell_calculator::hash/compare
                                              失败：m_insert_undo 回滚 + ~Row + deallocate_back
```

**六个逐层差异点**：

| 层 | MEMORY | TempTable |
|---|---|---|
| 取行槽 | `del_link` LIFO 复用已删槽，物理地址稳定 | `Storage::allocate_back()` 页内 bump，不搬移元素 |
| 分配粒度 | 一次 `my_malloc(HP_PTRS*i + 叶子区)`，槽大小 `ALIGN(reclength+1, 8)` | 一次 `Allocator::allocate(page_size()≈64 KiB)` 或 `allocate(8+16N+ΣL)` |
| 表满判据 | `records > max_records`（软）或 `data_length+index_length >= max_table_size`（字节硬限），**只在申请新块时检查** | 两级全局配额 `fetch_add` 试算 + 回滚；粒度是**整块**（1~512 MiB），剩余额度不足一整块就抛 135 |
| 索引写入 | 函数指针 `write_key` 分派；HASH 每次插入可能触发**桶分裂**，`HASH_INFO` 数组紧凑 | `Index::insert` 三个派生类；`std::unordered_set::emplace` 的 `pair.second` 判唯一 |
| 原子性 | 失败逆序 `delete_key` 回滚，且 **HASH 重复键时键已插入，`keydef--` 只对 BTREE/ENOMEM** | `m_insert_undo`（`vector<Cursor>`）按索引下标回滚，单索引无需记录 |
| 行标识 | `HP_HEAP_POSITION{ptr, record_no}` 16 B | `Storage::Element*` 8 B（裸地址） |

**降级链的源码级对照**（同样从 135 出发，但语义完全不同）：

```
MEMORY：135 = "这张表满了"
  → create_ondisk_from_heap() 见 db_type==heap_hton
  → share.db_plugin = ha_lock_engine(thd, innodb_hton)
  → 新建 InnoDB 表 + ha_rnd_next(record[1]) / ha_write_row(record[1]) 逐行搬迁
  → destroy(table->file); table->file = new_table.file   ← 换 handler
  → Created_tmp_disk_tables++
  ⇒ 表的数据结构变了（行格式/索引由 InnoDB 重建）、行被序列化搬迁

TempTable：135 = "RAM 与 MMAP 两级配额都放不下一个新 Block"
  → 注意：MMAP 生效时并不报 135，只是新 Block 改从 mmap 文件取页
    （Memory<Source::MMAP_FILE>::fetch：create_temp_file + my_fallocator(0xa)
     + my_mmap(MAP_SHARED) + my_close；数据结构完全不变、行不搬迁、上层无感）
  → 两级都满时 create_ondisk_from_heap() 才换 InnoDB（同上逐行搬迁）
  ⇒ 三级链：RAM（malloc）→ MMAP（同格式虚拟内存后端）→ InnoDB（引擎切换）
```

⇒ **一句话**：MEMORY 的 135 是"表满"，TempTable 的 135 是"块来源用尽"；前者是每表上限，后者是**全进程共享**配额，所以一个会话吃满会连累其他会话（这正是 8.0.28 WL#14647 补回 `tmp_table_size` 每表上限的原因）。

### 6.3 gunit 覆盖的不对称

- **TempTable**：`unittest/gunit/temptable/` 9 文件（`allocator-t.cc`、`cell-t.cc`、`cell_calculator-t.cc`、`result-t.cc`、`temptable-handler-t.cc`、`table_helper.h` 等）+ 2 个顶层 `temptable_allocator-t.cc`(48 KB) / `temptable_storage-t.cc`。`temptable-handler-t.cc` 的 `MultiIndex` / `MultiIndexVarchar` 直接对应 WL#8117 的 hash/tree × unique/non-unique FR；`IndexOnOff` 验证非空表 `enable_indexes()` 返回 `HA_ERR_WRONG_COMMAND`
- **MEMORY**：`unittest/gunit/**/*heap*` **0 个文件**，全部依赖 MTR

⇒ 这本身是两引擎工程化程度的横向差异，也解释了为什么 MEMORY 的 `hp_write_key` 分裂算法这类边界只能靠读源码确认（见 [`07_memory_engine.md`](07_memory_engine.md) 4.6）。

---

## 七、对内核研发者的八条结论

1. **两引擎的并发瓶颈在不同层次**：MEMORY 是引擎内**表锁**（手册明写写混合负载扩展性受限）；TempTable 把争用上移到**全局共享 RAM/mmap 配额池**，而引擎内 WL#8117 只保证 "one inserter + 多个同线程交错 reader"。⇒ **"TempTable 靠分片解决并发"是错误表述**。8.0.28 引入 `tmp_table_size` 单表上限的官方理由正是"防止单个查询消耗过多**全局** TempTable 资源，影响并发查询"。

2. **`position()` 稳定性是 TempTable 的架构级契约，MEMORY 靠物理记录位置**：WL#8117 把"写入后 position 不得改变、可从 `rnd_pos()` 继续 `rnd_next()`、新插入不使 reader 游标失效"列为硬性 FR；MEMORY 把已删行放进 `del_link` 并复用于新插入、只整表清理才回收。任何依赖 rowid 稳定性的上层算子（filesort、materialization、多 handler 扫描）在两引擎上的正确性假设不同。

3. **"索引更新不支持"不是 bug 而是被主动删除的能力**：源码引用 Bug#27978968 说明已移除，Bug#102468 正是撞上这条边界后以 `ER 1178` 暴露（8.0.26 通过修正 field-position 溢出变量规避）。做算子下推 / 聚合改写时必须把它当硬约束；而 MEMORY 的 `heap_update` 是完整支持的。

4. **降级链语义完全不同，且会污染监控口径**：MEMORY 是"整表从内存格式**转换**为 InnoDB"；TempTable 是"RAM → mmap（同格式、**不搬移数据**，RAM 腾出后新块可回 RAM）→ 再超限时由 optimizer 溢出为**新的** InnoDB 表"。手册明确 `Created_tmp_disk_tables` 不统计 mmap 溢出，MTR 场景 3/4 只能靠 PFS `physical_disk.count_alloc` 差值判定。⇒ 基于该状态变量的容量告警在 TempTable 下会系统性低估。

5. **降级链存在"第三级"且被测试显式覆盖**：`temptable_fallback.test` 场景 5 注入 `temptable_fetch_from_disk_return_null` 验证双耗尽回退 InnoDB；`temptable_disk.test` 精确断言 MMAP 耗尽时 `physical_disk.sum == 4 MiB + 64`，而 RAM 侧只能用 `>= 2 MiB`（Bug#29890126）。**内存计量本身仍有已知缺口**，配额监控不可当精确计费。

6. **内存配额从"每表"变"全局+每表"是头号静默行为变化，中间有版本断层**：WL#8117 明确两个旧参数对 TempTable 无效，8.0.28 (WL#14647) 才让 `tmp_table_size` 以新语义回归；`temptable_max_ram` 又不含每线程 ~1 MiB TLS 块、不含 shared-block。跨 8.0.27/8.0.28 做容量规划必须按版本分叉。

7. **"切 MEMORY 提速"几乎都是版本相关回归 workaround，且有官方反证**：8.0.20 的 5.7× 差距定位为 Bug#99593 并于 8.0.21 修复；8.0.29 的 3.7× 于 8.0.37 修复；Oracle 30 样本复测反得出 TempTable 快 7.65%~12.44% 并把 Bug#98782 关成 Can't repeat。**没有官方通用 benchmark**。

8. **工程化覆盖与复制语义双重不对称**：TempTable 有完整 gunit 套件而 MEMORY 为 0；MEMORY 是唯一有**专门复制协议**的一方（重启后写 `DELETE`/8.0.22 起 `TRUNCATE TABLE` 到 binlog、即使 ROW 格式/只读也写、`max_heap_table_size` 不复制导致 Bug#48666），TempTable 作为内部临时表无此负担。⇒ 若把 TempTable 的能力"反向移植"到可复制的显式表，会直接跨过一整套语义契约。

---

## 参考

**官方文档与 WorkLog**

- *MySQL 8.0 Reference Manual → 10.4.4 Internal Temporary Table Use in MySQL*（`https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html`）
- *MySQL 8.0 Reference Manual → 18.3 The MEMORY Storage Engine*（`https://dev.mysql.com/doc/refman/8.0/en/memory-storage-engine.html`）
- *MySQL 8.0 Reference Manual → 19.5.1.21 Replication and MEMORY Tables*（`https://dev.mysql.com/doc/refman/8.0/en/replication-features-memory.html`）
- *Changes in MySQL 8.0.2 / 8.0.26 / 8.0.28*（`https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-2.html`、`news-8-0-26.html`、`news-8-0-28.html`）——8.0.2 默认引擎变更、WL#14647
- [WL#8117 Compact In-Memory Temporary Tables](https://dev.mysql.com/worklog/task/?id=8117)、[WL#11452 Support for BLOBs in temptable engine](https://dev.mysql.com/worklog/task/?id=11452)、[WL#11613 InnoDB: Reclaim disk space occupied by temporary tables online](https://dev.mysql.com/worklog/task/?id=11613)、[WL#14124 Deprecate temptable_use_mmap](https://dev.mysql.com/worklog/task/?id=14124)
- WL#14647（8.0.28 单表上限）——Worklog 页面不公开，编号由 8.0.28 RN 一手确认

**Bug 论坛**

- [#98782](https://bugs.mysql.com/bug.php?id=98782)（Can't repeat，含 Oracle 30 样本复测反证）、[#107700](https://bugs.mysql.com/bug.php?id=107700)（8.0.37/8.4.1/9.1.0 修）、[#102468](https://bugs.mysql.com/bug.php?id=102468)、[#55472](https://bugs.mysql.com/bug.php?id=55472)
- Bug#99593 / 内部 #30562964（8.0.21 修）、Bug#29890126、Bug#28598943、Bug#48666——由 MTR 注释或 changelog 一手证实，见第四章

**内核月报 / 技术文章**

- 淘宝数据库内核月报 2019/04《MySQL · 引擎特性 · 临时表那些事儿》（`http://mysql.taobao.org/monthly/2019/04/01/`）——建议选择 TempTable（⚠️ 该文对 8.0.16 overflow 的描述作者自述为发布前推测）
- 淘宝数据库内核月报 2020/02（`http://mysql.taobao.org/monthly/2020/02/04`）——从源码角度补充 `HP_BLOCK` / `hp_share_list`（⚠️ 称 MEMORY 表定义存于 `.frm`，与 8.0 数据字典事实矛盾）

> MTR / gunit 实证与源码证据全部在正文就地交代，参考章不另列源码清单。

**知识库内交叉**

- 跨层载体与降级链：[`07_temptable.md`](07_temptable.md)
- TempTable 引擎自身（含 mmap 专章）：[`07_temptable_engine.md`](07_temptable_engine.md)
- MEMORY 引擎自身（含线性哈希完整实现）：[`07_memory_engine.md`](07_memory_engine.md)
