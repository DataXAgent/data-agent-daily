---
layout: post
title: "Data Agent Daily — 2026-12-06"
author: dad
date: 2026-12-06
image: "assets/images/covers/2026-12-06.svg"
description: "Simon Willison 12 月 5 日开放 Datasette Agent 预览：SQLite 数据问答助手，可驱动 Datasette Charts 为图表加注释。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Simon Willison 12 月 5 日开放 Datasette Agent 预览，SQLite 数据问答助手，可驱动 Datasette Charts 为图表加注释，托管预览在 agent.datasette.io，需 GitHub 登录。
- Snowflake 12 月 4 日让 Hybrid Tables 在 Google Cloud 全面可用，覆盖全部商用区域。
- Snowflake 12 月 4 日两则：Native Apps 可捆绑无服务器 App Runtime 应用作默认界面，进入公开预览；Dynamic Tables 复用 LEAD/LAG 值减少历史表刷新工作，但既有表须重建才生效。
- Snowflake 另两则：Trust Center 数据移动策略事件扫描器 12 月 3 日正式可用；10.43 版让 Cortex Search 请求日志规则可拦下事后关闭日志的修改。
- ThoughtSpot 26.12.0.cl：Spotter 指标 Liveboard 增加反馈拆分与 p90 延迟，属性型列规则正式可用、可跨 Org 执行。
- Azure Databricks 将于 2027 年 2 月 1 日停用 ai_decide 1.0 语法，2.0 版要求 state 为带类型的数组、每题带非空 instructions。
- SchemaGate 1.24.0（12 月 5 日）用 76 个常用缩写与辅音缩写帮 text-to-SQL 在缩写表名中找表，BIRD dev 缩写模式 top 5 全表命中率从 87.6% 升至 91.7%。
- BIRD Mini-Dev 审计（12 月 5 日）：LangGraph 智能体在 500 道 PostgreSQL 题中答对 437 道，改写数据后 31 道通过题结果分歧，未标记通过率 81.2%。
- dfArena（arXiv 12 月 4 日批次）：472 个工作负载评测编码智能体做 DataFrame 编程，模型越强、瓶颈越从代码实现转向需求理解。
- ReGenSQL（arXiv 12 月 4 日批次）：遗传改进加 LLM 改写 SQL，TPC-H 执行时间平均降 50.5%。
- 三项预印本基准审计（12 月 5–6 日）：GSQ 49 倍中位加速只覆盖有合适代理的 80 个负载；GLI 118.6 倍增益对照的是边扫描而非等价索引；E8Q 77.8% 峰值增益只来自一个数据集一个操作点。
- X 上开发者讨论智能体记忆新架构（12 月 4 日）：原始事件日志加只读 SQL 查询替代有损摘要；12 月 6 日的基准复核称 SQLite FTS5 原始日志在 DolphinBench 达 85.7%、成本约为 Mem0 的 1/20。

## 公司发布 / 官方博客

### 1. Simon Willison 开放 Datasette Agent 预览，SQLite 问答助手可驱动图表加注释（Simon Willison 博客 12/5）

Simon Willison 12 月 5 日发布视频介绍 Datasette Agent，作为 Datasette Advent 系列第 4 天的内容：这是一个 AI 助手，可帮助分析与探索 SQLite 数据库中的数据。演示还展示了它与 Datasette Charts 的集成，包括让智能体为图表加注释、解释可视化数据中的缺口。托管预览在 agent.datasette.io，可用 GitHub 账号登录试用，作者称登录只是为了防止滥用。安装 Datasette Agent 会连带装入 datasette-llm 依赖，同日发布的 datasette-llm 0.2a0 为 Datasette 增加 `datasette llm` 子命令。作者同时更新了 datasette.io 首页，展示 advent 日历。
- [Simon Willison 原文（12/5）](https://simonwillison.net/2026/Dec/5/datasette-agent/)
- [演示视频（YouTube）](https://www.youtube.com/watch?v=K3cf-0cBg9A)
- [托管预览 agent.datasette.io](https://agent.datasette.io)

### 2. Snowflake Hybrid Tables 在 Google Cloud 全面可用（Snowflake 发布说明 12/4）

Snowflake 12 月 4 日让 Hybrid Tables 在全部 Google Cloud 商用区域正式可用，此前该表类型已在 AWS 与 Azure 商用区域正式可用。Hybrid Tables 用行存储、支持行级锁，适用于需要索引读写并结合分析 SQL 的工作负载，如工作流状态与预计算聚合的在线服务。查询与标准表用同一引擎与虚拟仓库，两类表可直接 join，无需联邦。跨会话一致性方面：同一会话能看到自己的写入，Snowflake 文档称其他会话的写入可能有不到 100 毫秒的滞后，`READ_LATEST_WRITES = true` 可避免该滞后，但可能增加几毫秒延迟。Hybrid Tables 不支持试用账号与 SnowGov 区域，每个数据库的混合表数据上限为 2 TB。
- [Snowflake 发布说明](https://docs.snowflake.com/en/release-notes/new-features)
- [nl2sql.ai 报道（12/6，核实原文为 Snowflake 发布说明）](https://nl2sql.ai/news/snowflake-hybrid-tables-google-cloud-ga-session-consistency)

### 3. Snowflake 12 月 4 日两则：Native Apps 可捆绑无服务器看板（公开预览），Dynamic Tables 复用 LEAD/LAG 减刷新工作（Snowflake 发布说明 12/4）

Snowflake 12 月 4 日开放一项公开预览：提供方可在 Snowflake Native App 内捆绑一个无服务器 App Runtime 应用，并将其设为默认界面，用于交付看板。关键细节是 `LATEST` 的解析时机：Snowflake 在提供方添加 Native App 版本或补丁时选定运行时的制品，而不是在客户打开应用时；再发布新的运行时构建不会改变已捆绑进该版本的制品。捆绑的服务须用无服务器计算，固定分配 2 vCPU 与 4 GiB 内存、单实例运行，无服务器 App Runtime 应用不支持 PrivateLink。

同日发布说明还改了 Dynamic Tables 的增量刷新：对维护记录历史的表，符合条件的 SQL 可复用已存的 `LEAD` 或 `LAG` 值，不必在每个受影响分区中为每行重算窗口函数，有助于 SCD Type 2 管线。既有表即使 SQL 已符合条件，也不会在下次刷新时自动启用该优化，须创建或重建表才生效，文档称 `CREATE OR REPLACE` 可行、`CREATE OR ALTER` 不行。限定条件：顶层投影中只能有一个 `LEAD` 或 `LAG` 且带 `PARTITION BY`；第二个窗口函数、对窗口结果的过滤或其上的 join 都会使定义失去资格；发布说明未给出实测提速数字。
- [nl2sql.ai：Native Apps（12/6，核实原文为 Snowflake 发布说明与打包指南）](https://nl2sql.ai/news/snowflake-native-app-runtime-preview-latest-package-version)
- [nl2sql.ai：LEAD/LAG（12/6，核实原文为 Snowflake 发布说明与刷新优化指南）](https://nl2sql.ai/news/snowflake-dynamic-tables-lead-lag-recreate-scd2)

### 4. Snowflake 另两则：Trust Center 数据移动扫描器正式可用，10.43 版 Cortex Search 日志规则可拦事后关闭（Snowflake 发布说明 12/3、12/5）

Snowflake 12 月 3 日让 Trust Center 的 Data Movement Policy Events 扫描器正式可用。该扫描器属于 Trust Center 数据安全扫描器包，默认每天运行一次，报告自上次扫描以来违反已配置移动规则的事件，包括代理访问与程序化抓取的规则。事件本身带查询 ID、移动类型、时间戳与触发的策略和规则；一条发现可同时包含已完成与被拦下的操作：严重程度按发现定级，至少一次操作被执行规则拦下即为 High，全部操作仅告警放行则为 Medium。数据移动策略须企业版及以上。

Snowflake 10.43 版（12 月 5 日）让 Cortex Search 请求日志的创建与修改规则正式可用：新规则 `blocked_creation_alteration_rules` 在 `CREATE`、`CREATE OR ALTER` 与单独的 `ALTER` 时都会评估，可拦下授权操作员事后把已有服务的 `REQUEST_LOGGING` 关掉。此前 `blocked_creation_rules` 只在创建时生效，不约束后续单独 `ALTER`。修改检查只看语句中明确设置的属性，改仓库等无关设置不受影响；发布说明称这只是语句执行时的检查，不会把已关闭日志的既有服务自动改回开启。
- [nl2sql.ai：Trust Center 扫描器（12/6，核实原文为 Snowflake 文档）](https://nl2sql.ai/news/snowflake-trust-center-data-movement-scanner-blocked-alerted-events)
- [nl2sql.ai：10.43 Cortex Search 日志（12/5，核实原文为 Snowflake 发布说明）](https://nl2sql.ai/news/snowflake-1043-cortex-search-request-logging-alter-policy)

### 5. ThoughtSpot 26.12.0.cl 两则：Spotter 指标 Liveboard 加反馈与 p90 延迟，属性型列规则正式可用（ThoughtSpot 文档 / nl2sql.ai 12/5）

ThoughtSpot Cloud 26.12.0.cl 为 Spotter 指标 Liveboard 增加反馈拆分（按数据模型与 Spotter Analyst 划分）与 p90 端到端响应时间。两个监控入口都在 Spotter 设置中、面向 Liveboard 侧栏（新版）体验，仅管理员可见，且须联系 ThoughtSpot 支持启用 Spotter 指标；新活动最多 2 小时后才出现在指标视图中。另一入口「查看全部对话」打开的是已保存对话列表，不是完整的事故记录：关闭对话历史后，新对话不会出现在其中，已保存对话立即隐藏、15 天后删除；而 Spotter 对话 Liveboard 的交互日志是另一条管线，滚动保留 180 天事件。

同版本让属性型列安全规则正式可用：管理员从 Primary Org 发布表时，ThoughtSpot 可在每个目标 Org 中按该 Org 用户的属性执行列规则；组型列规则仍只在定义它的 Org 内生效。属性规则可覆盖受保护基表列及其在模型、工作表与视图中的派生列，在 Spotter、搜索、Answers 与 Liveboard 等界面执行；规则控制可见性，不做值脱敏。列安全规则为 opt-in，须联系支持启用。
- [nl2sql.ai：Spotter 指标（12/5，核实原文为 ThoughtSpot 文档）](https://nl2sql.ai/news/thoughtspot-spotter-metrics-chat-history-monitoring-split)
- [nl2sql.ai：列规则（12/5，核实原文为 ThoughtSpot 文档）](https://nl2sql.ai/news/thoughtspot-cross-org-column-security-attribute-rules)
- [ThoughtSpot 文档：26.12.0.cl 即将发布](https://docs.thoughtspot.com/cloud/26.11.0.cl/coming-soon)

### 6. Azure Databricks 将于 2027 年 2 月 1 日停用 ai_decide 1.0 语法（微软文档，nl2sql.ai 12/6）

Azure Databricks 将于 2027 年 2 月 1 日起不再支持 `ai_decide()` SQL 函数的 1.0 版语法。该函数按一个或多个问题评估一行的输入，返回概率、命名选项或有序量表上的分数，可用于工单分流或按自定 rubric 排优先级。2.0 版调用须显式传 `options => map('version', '2.0')`；`state` 须为包含非空类型化内容数组的 `VARIANT`，文本进 `{"type":"text","text":...}`、结构化对象或数组进 `{"type":"json","data":...}`，裸字符串、对象或数组不能直接替代；每道题须有非空 `instructions` 字符串，即使已提供 `criteria`，且 `questions` 须为按题 ID 键控的常量对象。迁移检查：用代表性输入跑改写后的调用，确认成功结果的 `metadata.version` 为 `2.0`；失败分两条路径——`response` 为 null 且带 `error_message`，或参数类型无效、问题定义非常量时直接让查询失败，只查错误字段覆盖不了后者。
- [微软文档：ai_decide 函数](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_decide)
- [nl2sql.ai 报道（12/6，核实原文为微软文档）](https://nl2sql.ai/news/azure-databricks-ai-decide-v1-february-migration)

### 7. SchemaGate 1.24.0：用缩写扩展帮 text-to-SQL 在缩写表名中找表（GitHub Release 12/5）

SchemaGate 1.24.0 于 12 月 5 日发布，解决仓库把 `customer` 写作 `CUST`、`transaction` 写作 `TXN` 时检索漏表的问题：`select` 会在问题词中加入短形式再搜索，一是 76 个常用数据库缩写表（`customer` → `cust`、`account` → `acct`、`quantity` → `qty`），二是辅音缩写（`product` → `prdct`，4 个字母以上）；只有当该 schema 自身的名字中含有该短形式时才加入，名字拼全的 schema 搜索方式不变。`date`、`count`、`status` 等通用词被跳过，`inv` 这类歧义词（invoice 或 inventory）未列入映射。维护者报告：在改写为缩写的 BIRD dev（1,534 题）上，内置嵌入器、每次一个库、top 5 全表命中率从 87.6% 升至 91.7%，75 张表汇成一个目录时从 55.0% 升至 70.3%；原名下分别为 97.1% 不变与 87.0% 升至 89.1%。这些数字衡量的是表选择，不是生成 SQL 的执行准确率，且缩写改写出自项目方，应读作受控测试而非公开榜单成绩。同版还在安装表单中为 MCP rerank 增加可选字段，并在连接字段中支持 Snowflake 密钥对登录的 `private_key_file`。
- [GitHub Release v1.24.0](https://github.com/ashishsinha1602/schemagate/releases/tag/v1.24.0)
- [nl2sql.ai 报道（12/5，核实原文为 GitHub Release）](https://nl2sql.ai/news/schemagate-124-abbreviated-schema-table-retrieval)

## 新闻网站

### 8. BIRD Mini-Dev 审计：改写数据后 31 道通过题结果分歧（nl2sql.ai 12/5）

一个 LangGraph 智能体（Claude Opus 5.5）在 BIRD Mini-Dev 的 500 道 PostgreSQL 题中与参考答案返回相同结果 437 道；项目方用改写后的数据副本复核这些通过题后，31 道出现分歧，未标记通过题剩 406 道、占 81.2%，而普通执行准确率为 87.4%。同一配置重复跑两次，审计前为 86.4% 与 86.2%，审计后为 80.4% 与 79.6%。一例：问声誉最高用户的帖子中有多大比例得分高于 50，参考查询包含所有并列最高声誉用户的帖子，智能体查询只取了一位；原始数据上两者结果相同，改写数据让两人并列最高后，参考答案为 0.31、智能体为 0.66。评估协议对通过题对最多尝试 20 种数据变体（并列、边界行、空值、重复值、缺失 join 对象），两种查询跑在同一变体上，第一个差异即记录，随后在独立可写副本上回滚。项目方手查 15 个标记（非全部 31 个）后归因：3 个在智能体、4 个在参考查询、1 题本身有歧义、7 次改写破坏了 schema 未声明的规则；标记不等于确认的模型错误。
- [nl2sql.ai 报道（12/5）](https://nl2sql.ai/news/bird-mini-dev-matching-sql-answers-diverge-data-edits)

## 论文 / arXiv

### 9. dfArena：472 个工作负载评测编码智能体做 DataFrame 编程（arXiv:2612.04701，12/4 批次）

dfArena 是面向智能体 DataFrame 编程的评测框架，472 个精选工作负载来自 DataAgentBench、PrepBench 与 PandasBench，覆盖自然语言驱动的 DataFrame 生成与 pandas 工作流迁移；评测了 5 个模型与 3 种智能体 harness 在 pandas、Polars、Ibis 与 PySpark 上的表现，考察正确性、人机交互行为、失败机制与 API 成本。三点发现：模型能力越强，主要瓶颈越从代码实现转向需求理解，用户澄清需求后，不同 DataFrame 后端的差异对最强模型几乎不成障碍；用户澄清能帮智能体解决含糊需求，但不精确的回复可能有害，尤其对强模型；可复用的澄清技能提升了较弱模型的准确率，对最强模型无增益，提示其已具备部分澄清能力；预算允许时，强模型在更难的工作负载上性价比更高。
- [arXiv:2612.04701](https://arxiv.org/abs/2612.04701)

### 10. ReGenSQL：遗传改进加 LLM 改写 SQL，TPC-H 执行时间平均降 50.5%（arXiv:2612.04539，12/4 批次）

ReGenSQL 把遗传改进（GI）与检索增强的 LLM 引导结合起来探索 SQL 改写：用 Apache Calcite 已验证的变换规则保证语义正确，以 R-Bot 生成多样候选，再按估计或实测执行代价做进化搜索。TPC-H 上，以执行延迟为适应度时，LLM+GI 变体平均减少执行时间 50.5%（中位 39.7%、75 分位 91.0%），在查询覆盖与改进数量上超过已有系统；只用 GI 的配置平均改写延迟仅 5 秒，比基线快约 36 倍，同时仍有竞争力。DSB 与 JOB 上分别最多改进 50.0% 与 23.0% 的查询，而基线为 13.16% 与 3.54%。
- [arXiv:2612.04539](https://arxiv.org/abs/2612.04539)

### 11. 三项预印本基准审计：GSQ、GLI、E8Q 的 headline 数字各有适用范围（nl2sql.ai 12/5–12/6）

三项 12 月 3 日预印本的基准审计指出 headline 数字的适用范围。GSQ（微软 Gray Systems Lab，语义 SQL 引擎）：任务专用代理模型在 80 个有合适代理的负载上，中位比两个已服务多模态模型中较快者快 49 倍；其余 5 个负载（含发票 OCR 与两道地理归属题）无合适代理、只用已服务模型；三道影评配对查询上代理达 478–496 倍，主因是把 16,256 对评分改写为 256 次单条标注；去掉这类去重优势后中位仍为 49 倍、最大降至 230 倍。68 个按语义算子准确率评分的负载中，代理达到或超过 Qwen 分数或在 10 个百分点内的有 55 个，对 Phi-4 为 64 个，同时落后两者 10 个百分点以上的有 4 个；计时为 warm 查询，不含代理编译与加载（示例中 DistilBERT 26 秒、Wav2CLIP 316 秒）。

GLI（图学习索引）：边属性范围查询比 Neo4j 3.5.35 快 70.0–118.6 倍，但同一实验中顶点属性范围查询慢 1.60–1.63 倍；差异在于 Neo4j 在边比较中扫描关系，而 GLI 有专用的边属性访问路径；同存储对照（学习查找换成有序映射、其余不变）中，完整 GLI 在无更新的 35 组设置里 20 组更快、最高 1.51 倍，合并待处理更新后 36 组里 24 组更快。

E8Q（低比特向量量化）：在 OpenAI 负载（100 万条 1,536 维向量、1,000 条查询）上，99.07% 召回时每秒查询数比最强基线高 77.8%，为单数据集、单操作点的峰值，开启精确重排、关闭 FastScan；FastScan 测试中 E8Q-FS 在 GloVe、Tiny、GIST 上比 RaBitQ-FS 高 12.2–18.3%（Apple M5，99.5% 召回），AMD EPYC 上平均增益 3.6%。1 比特是码预算而非内存账：Tiny 上压缩码占 229.6 MiB、辅助数据另占 78.0 MiB，全精度向量放内存时峰值查询内存达 7,695.3 MiB、放 SSD 时为 352.1 MiB。
- [arXiv:2612.05153（GSQ）](https://arxiv.org/abs/2612.05153)
- [arXiv:2612.04893（GLI）](https://arxiv.org/abs/2612.04893)
- [arXiv:2612.06162（E8Q）](https://arxiv.org/abs/2612.06162)
- [nl2sql.ai：GSQ 审计（12/6）](https://nl2sql.ai/news/gsq-semantic-sql-proxy-warm-query-speedup-accuracy)
- [nl2sql.ai：GLI 审计（12/6）](https://nl2sql.ai/news/gli-graph-index-neo4j-edge-range-vertex-control)
- [nl2sql.ai：E8Q 审计（12/5）](https://nl2sql.ai/news/e8q-vector-search-matched-recall-raw-vector-cost)

## 社交媒体

### 12. X 上开发者讨论智能体记忆新架构：原始事件日志加只读 SQL 查询（Tiwen 12/4，12/6 更新）

多位开发者在 X 上讨论智能体「遗忘」问题并提出一种记忆架构：去掉有损摘要与向量嵌入，把每次交互原样写入只追加的事件日志（时间戳、会话、参与者、事件类型与原始内容，永不更新或覆盖），再给模型一个只读 SQL 工具、让它自己写查询取回所需行。Arpit Bhayani 在长文中称摘要与入库时建的嵌入本质上都是有损压缩，一旦丢掉错误码或决策原因，之后无法从压缩记录中找回；把压缩推迟到查询时、按当前目标选入上下文，是该方案的核心。Arjun 称这是智能体记忆的「Bitter Lesson」：让智能体用 SQL 查自己的原始事件日志，在主流记忆基准上达到 SOTA，且随模型变强而提升；Elvis 部分认同但指出只在特定场景成立，他在智能体间通信中用类似方法搜其他会话的 SQL 日志效果很好，但研究、wiki、图谱与结构化数据场景下压缩层仍更好。12 月 6 日 The Benchmarque 对 Arjun Kumar 12 月 2 日的研究（`clavia-labs/agent-memory-benchmarks`）做了复核：DolphinBench 600 任务、GPT-5.6 Luna 评审下，原始日志（SQLite FTS5 加 SQL）准确率 85.7%、总成本 4.73 美元，Mem0 为 70.7%、96.21 美元；睡眠期 wiki 整合在 Opus 5.5 上增益 −0.011、GPT-6.1 Terra 上 −0.004，基本为零。
- [Tiwen 报道（12/4，12/6 更新）](https://tiwen.com/news/en/tech/agent-sql.html)
- [The Benchmarque 复核（12/6）](https://thebenchmarque.com/articles/sqlite-fts5-raw-logs-vs-mem0-agent-memory-benchmarks)

## 今日回顾

Simon Willison 12 月 5 日开放 Datasette Agent 预览：SQLite 数据问答助手，可驱动 Datasette Charts 为图表加注释，托管预览在 agent.datasette.io，需 GitHub 登录。Snowflake 12 月 4 日让 Hybrid Tables 在 Google Cloud 全面可用；同日 Native Apps 可捆绑无服务器 App Runtime 应用作默认界面进入公开预览，Dynamic Tables 复用 LEAD/LAG 值减少历史表刷新工作但既有表须重建；另有 Trust Center 数据移动策略事件扫描器正式可用与 10.43 版 Cortex Search 日志规则。ThoughtSpot 26.12.0.cl 给 Spotter 指标 Liveboard 增加反馈拆分与 p90 延迟，属性型列规则正式可用、可跨 Org 执行。Azure Databricks 将于 2027 年 2 月 1 日停用 ai_decide 1.0 语法。SchemaGate 1.24.0 用缩写扩展帮 text-to-SQL 在缩写表名中找表。BIRD Mini-Dev 审计显示改写数据后 31 道通过题结果分歧。arXiv 12 月 4 日批次有 dfArena 与 ReGenSQL；GSQ、GLI、E8Q 三项预印本的 headline 数字经基准审计各有适用范围。X 上开发者讨论用原始事件日志加只读 SQL 查询做智能体记忆，12 月 6 日的复核给出 DolphinBench 85.7% 与约 1/20 成本的数字。

本期检索范围内，OpenAI、Anthropic、Salesforce/Tableau、Microsoft（除 ai_decide 外）、Meta、Oracle、SAP、Palantir、Hex、Sigma、Omni、AtScale、Alation、Atlan、DataHub、Collibra、Monte Carlo 及阿里云、火山引擎、腾讯云、百度智能云、网易智企、华为云、京东云、思迈特 Smartbi、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技、帆软 12 月 5 日至 12 月 6 日无数据代理相关新发布；Databricks 12 月发布说明 12 月 5 日至 12 月 6 日无新增 Genie 条目；13 个跟踪的开源项目（WrenAI、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL、Apache Gravitino）12 月 5 日至 12 月 6 日均无实质新版本；BIRD、Spider 2.0、DABstep、DAComp 12 月 5 日至 12 月 6 日无新动态；Hugging Face Papers 12 月 5 日至 12 月 6 日榜单未见与主题直接相关的新论文；arXiv cs.DB 12 月 5 日至 12 月 6 日为周末、无新批次，最新仍为 12 月 4 日批次。
