---
layout: post
title: "Data Agent Daily — 2026-12-04"
author: dad
date: 2026-12-04
image: "assets/images/covers/2026-12-04.svg"
description: "Google 12 月 3 日把对话式分析扩展到 Bigtable 与 Firestore，进入公开预览，自然语言可直接查询非关系型运营数据。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Google 12 月 3 日把对话式分析扩展到 Bigtable 与 Firestore，进入公开预览，自然语言可转 GoogleSQL 与 MongoDB 查询语言，生成查询只读执行。
- Databricks 12 月 3 日让 Genie 的外部知识源正式可用，并新增 Power BI 指标定义与 lineage 接入，Power BI 语义定义可供全账号 Genie 用户引用。
- ThoughtSpot 12 月 3 日起分阶段推送 Spotter「View explanation」面板，可展示问题解读与计算方式，但 AgentQL 生成的答案暂不支持。
- 3M 12 月 3 日扩大与 AWS 的合作，AWS 成为其战略 agentic AI 供应商，AWS Quick 将推广至 30,000 名员工。
- Snowflake 12 月 3 日让用户自定义 AI 函数的两种部署方式正式可用：SQL 的 `CREATE OR ALTER AI FUNCTION` 与 DCM 项目文件中的 `DEFINE AI FUNCTION`。
- Snowflake 12 月 4 日让 Optima 自动聚簇键选择正式可用，`CLUSTER BY AUTO` 可按负载自动选键，但已有键的表须先删键才能切换。
- IBM Db2 12.1.6 把 AI 查询优化器扩展到 Apache Iceberg 表，DBA 可用 `TRAIN SYSTEM MODEL` 自选训练时机与列。
- MotherDuck 12 月 3 日上线 DuckDB 2.0，异步 I/O 默认开启，冷读在 TPC-H / TPC-DS 测试中普遍快 30% 以上。
- AtScale 12 月 3 日在 BIRD-Interact Query 赛道以 55.61% 登顶，比此前领先者高 13.7 个百分点，并宣布 AtScale Canary 进入私人预览。
- EKOS 12 月 3 日向 BIRD 提交两项成绩：Mini-Dev 三方言合计 88.33%、隐藏测试 70.15%，截至核查时均未出现在官方榜单上。
- Collibra 12 月 3 日第六次被评为 Gartner 元数据管理解决方案魔力象限领导者。
- 帆软 CEO 陈炎在访谈中谈 Data Agent 从问数走向经营，引用赛迪顾问报告称 2025 年中国 Data Agent 市场 16.8 亿元、预计 2026 年达 40.2 亿元。
- 国内智能问数厂商全景文章按语义层、云数据栈、NL2SQL/Data Agent、开源四条路线梳理国内厂商（12 月 3 日）。
- GSQ（arXiv 12 月 3 日批次）：首个把语义查询的关系算子与 AI 算子同置于同一 GPU 上执行的语义 SQL 引擎，比 served 多模态大模型快至两个数量级。
- SemMV（arXiv 12 月 3 日批次）：用物化视图复用语义查询历史判定结果，LLM 调用减少 57%、平均查询延迟降低 40%。
- 大数据架构论文（arXiv 12 月 3 日批次）：提出带 Agentic AI 层与 agentic analytics 能力的企业大数据架构框架。

## 公司发布 / 官方博客

### 1. Google 把对话式分析扩展到 Bigtable 与 Firestore，进入公开预览（Google Cloud 博客 12/3）

Google Cloud 12 月 3 日宣布，对话式分析（Conversational Analytics）扩展到云原生非关系型数据库服务 Bigtable 与 Firestore，进入公开预览。此前该能力已覆盖 AlloyDB、BigQuery、Cloud SQL、Looker 与 Spanner。自然语言问题可转为数据库查询：Bigtable 用 GoogleSQL，Firestore Enterprise 用 MongoDB 查询语言（MQL）。生成的查询只读执行，写操作语句可生成但不自动执行，需人工检查后手动运行；查询生成全程不存储客户数据。能力通过对话式分析界面、API 与 MCP 集成提供：Bigtable 与 Firestore 各有官方托管远程 MCP 服务器，代理工具可直接连接。博客同时称，已有超过 250 万个处于活跃状态的 Firestore 数据库由代理创建。Bigtable 一侧，Data Boost 提供隔离计算资源执行代理的分析查询，避免拖慢在线事务负载。
- [Google Cloud 博客（12/3）](https://cloud.google.com/blog/products/databases/conversational-analytics-for-bigtable--firestore-on-google-cloud)

### 2. Databricks Genie 的外部知识源正式可用，新增 Power BI 指标定义与 lineage 接入（Databricks 发布说明 12/3）

Databricks 12 月 3 日让 Genie 的外部知识源正式可用，并新增 Power BI lineage。Azure Databricks 的 Power BI 连接可向 Genie 提供报告中已在用的业务定义：度量、计算列与关系转为 Genie 回答问题时可用的片段，引用时出现在答案的引文里。关键区分在权限：Power BI 的本体片段对同一 Azure Databricks 账号内的全部用户可用，不论其是否有权打开来源的 Power BI 工作区；底层数据是否可查仍由 Unity Catalog 决定。lineage 开关开启后，相关 Power BI 资产出现在 Unity Catalog 中对应表的下游，元数据每七天刷新一次。Databricks 称此次推送为分阶段进行，一个账号可能需要一周以上才能收到。
- [nl2sql.ai 报道（12/4，核实原文为 Databricks 发布说明）](https://nl2sql.ai/news/databricks-genie-power-bi-lineage-ontology-permissions)

### 3. ThoughtSpot Spotter 开始解释答案，但 AgentQL 生成的答案暂不支持（ThoughtSpot 12/3）

ThoughtSpot Cloud 26.12.0.cl 于 12 月 3 日开始分阶段推送 Spotter 的「View explanation」面板：展示 Spotter 如何解读问题、用到了哪些表与列、以及如何计算出结果。限制在于生成路径：面板只支持由搜索词元（search tokens）推导出的答案，不支持 AgentQL（ThoughtSpot 的语义 SQL 路径）生成的答案，AgentQL 的解释将在未来版本提供，未给日期。用自然语言提问并不能保证出现解释链接；面板也不向启用 Liveboard 侧栏体验的用户提供。文档称解释面板可在 Spotter 内与通过 Spotter 打开 Liveboard 上的答案时出现。
- [nl2sql.ai 报道（12/3）](https://nl2sql.ai/news/thoughtspot-spotter-token-answer-explanations-not-agentql)

### 4. 3M 扩大与 AWS 的合作，AWS Quick 将推广至 30,000 名员工（3M 12/3）

3M 与 AWS 12 月 3 日宣布扩大合作，AWS 成为 3M 的战略 agentic AI 供应商，以及企业 IT 与 SAP 的首选云厂商。AWS Quick 将推广至 30,000 名 3M 员工；Quick 已帮助 3M 销售代表每周节省数小时，可搭建定制工作流并代为执行。3M 同时在 Amazon Bedrock 上搭建企业 AI 平台，并以 AWS 搭建统一数据基础，连接各业务数据，为 AI 提供上下文。面向客户的 Ask 3M 助手于 2026 年 6 月上线，工程师描述设计挑战后可获得基于 3M 技术文档的产品建议。
- [3M 新闻稿（12/3）](https://news.3m.com/2026-12-03-3M-expands-its-collaboration-with-AWS-to-scale-enterprise-AI)

### 5. Snowflake 用户自定义 AI 函数两种部署方式正式可用（Snowflake 发布说明 12/3）

Snowflake 12 月 3 日让用户自定义 AI 函数的两种部署方式正式可用：SQL 中的 `CREATE OR ALTER AI FUNCTION`（不存在则创建、存在则修改）与 DCM 项目定义文件中的 `DEFINE AI FUNCTION`（在项目文件中声明函数的期望状态，由项目管理部署）。两者都不把一次优化实验的优胜版本直接作为 `DEFINE AI FUNCTION` 的输入：要把某次实验运行的函数实现部署出来，需用 `CREATE AI FUNCTION ... FROM EXPERIMENT ... RUN ...`，且签名与返回类型须与优化后的函数一致。函数体中可包含提示词与所用的 Cortex 模型，改提示词或换模型而保持接口不变属于 `CREATE OR ALTER AI FUNCTION` 可改的范围。
- [nl2sql.ai 报道（12/4，核实原文为 Snowflake 发布说明）](https://nl2sql.ai/news/snowflake-define-ai-function-ga-no-from-experiment)

### 6. Snowflake Optima 自动聚簇键选择正式可用，已有键的表须先删键（Snowflake 发布说明 12/4）

Snowflake 12 月 4 日让 Optima 的自动聚簇键选择正式可用。用 `CLUSTER BY AUTO` 建表或改表后，Optima Clustering 可按负载自动为表挑选聚簇键；Snowflake 称需要时间学习负载并尝试候选键，若预期收益不值得也可能不应用。已有聚簇键的表须先删键才能切换自动选择，没有保留旧键的原地切换方式。自动模式下聚簇只针对表的活跃查询部分，手动选键则重聚整个表。计费方面：尝试候选键不收费，验证通过的自动键按新摄入的未压缩 GB 数计费，重叠系数恒为 1，即按完整每 GB 聚簇费率计费。
- [nl2sql.ai 报道（12/4，核实原文为 Snowflake 发布说明）](https://nl2sql.ai/news/snowflake-optima-auto-clustering-drop-existing-key-billing)

### 7. IBM Db2 12.1.6 把 AI 查询优化器扩展到 Iceberg 表，训练时机可自选（IBM 12/4）

IBM Db2 12.1.6 把 AI 查询优化器扩展到 Apache Iceberg 表，并新增按需训练方式。优化器用神经网络改进基数估计，从而影响 Db2 选择的执行计划；12.1.6 起可在 Iceberg 数据上训练并应用优化器模型。此前自动统计收集是训练这些模型的唯一方式，`TRAIN SYSTEM MODEL` 让 DBA 自选训练时机与覆盖的列，适用于自动统计收集受限、或希望在生产切换前备好模型的场景，数据大幅变化后也可重训。完整 AI 能力（含优化器与训练命令）属于 Db2 AI Standard 与 AI Advanced 版本。公告未报告 Iceberg 场景下有代表性的实测加速数字。
- [nl2sql.ai 报道（12/4）](https://nl2sql.ai/news/ibm-db2-12-1-6-iceberg-query-optimizer-on-demand-training)

### 8. MotherDuck 上线 DuckDB 2.0，冷读普遍快 30% 以上（MotherDuck 12/3）

MotherDuck 12 月 3 日在托管服务上线 DuckDB 2.0，异步 I/O 默认开启。公司称冷读在 TPC-H 与 TPC-DS 测试中普遍快 30% 以上，部分配置达 60%。这是数据库读取的测试结果，不是代理回答问题全程耗时的测量。异步读取改变的是引擎等待数据时的行为：扫描远程 Parquet 文件时可同时发出多个取数请求并边到边解码。MotherDuck 另用经 MCP 服务器发送的查询作代理活动的近似：MCP 查询之间的中位间隔为 4 秒，界面查询为 60 秒——这是查询之间的间隔，不是查询运行时间。
- [nl2sql.ai 报道（12/3）](https://nl2sql.ai/news/motherduck-duckdb-2-0-cold-reads-agent-latency)

## 新闻网站

### 9. AtScale 在 BIRD-Interact Query 赛道以 55.61% 登顶，Canary 进入私人预览（AtScale 12/3）

AtScale 12 月 3 日宣布，BIRD 研究团队已核验并公布其 BIRD-Interact 成绩：Query 赛道最高分 55.61% 排名第 1，并包揽前五名，比此前领先者高 13.7 个百分点，是 33 个已发布条目中位分 12.20% 的四倍多。BIRD-Interact 衡量 AI 代理在 22 个数据库上回答真实业务问题的准确度，Query 赛道为 410 项只读商业智能任务。AtScale 的 CoModel 为每个数据库起草语义模型，所用材料与其他参赛者相同。另有一项排除 101 项经 AtScale 判定无有效答案的任务后的单独分析：其余 309 项答对 287 项，准确率 92.9%。同日宣布的 AtScale Canary 进入私人预览，可用企业自身业务查询与预期结果持续度量与验证 AI 准确率。
- [Business Wire 通稿（12/3）](https://markets.financialcontent.com/stocks/article/bizwire-2026-12-3-atscale-takes-1-on-the-bird-interact-benchmark-by-137-points-introduces-enterprise-ai-accuracy-attestation)
- [BIRD-Interact 榜单](https://bird-interact.github.io/)

### 10. EKOS 向 BIRD 提交两项成绩：Mini-Dev 三方言 88.33%、隐藏测试 70.15%，均未上榜（nl2sql.ai 12/3）

EKOS 12 月 3 日向 BIRD 提交两项成绩，截至当晚核查均未出现在官方榜单上。隐藏测试一项报 70.15% 执行准确率，用 Claude Haiku 5.5，提交者称由 BIRD 团队评分；Mini-Dev 一项报三方言合计 88.33%，用 Claude Sonnet 5.5，由提交者自行评分：SQLite 92.20%（461/500）、PostgreSQL 88.00%（440/500）、MySQL 84.80%（424/500）。两项分数用的模型、题集与评分方都不同，不能直接相减比较。若 Mini-Dev 的补丁被采纳，EKOS 将在三方言 Mini-Dev 表上排第二；截至 12 月 3 日核查，该表仍以 Claude Opus 5.5 的执行引导修复管线 89.13% 居首。
- [nl2sql.ai 报道（12/3）](https://nl2sql.ai/news/ekos-bird-minidev-sqlite-tuning-hidden-test)

### 11. Collibra 第六次被评为 Gartner 元数据管理解决方案魔力象限领导者（Collibra 12/3）

Collibra 12 月 3 日宣布，第六次被评为 Gartner 元数据管理解决方案魔力象限领导者；数周前它还连续第三年获评 Gartner 数据与分析治理平台魔力象限领导者。公司称代理在推理时直接消费元数据，元数据管理的要求由此从可发现性变为机器可解析的上下文。Collibra 的 MCP 服务器让 AI 代理按用户权限从元数据图谱中取上下文；其 Maestro 产品支持用自然语言查找、理解与申请受治理数据。Collibra 称服务 700 多家客户，治理资产超 20 亿。
- [PR Newswire 通稿（12/3）](https://www.wfrv.com/business/press-releases/cision/20261203NY10799/collibra-named-as-a-leader-6x-in-the-gartner-magic-quadrant-for-metadata-management-solutions/)

### 12. 帆软 CEO 访谈：Data Agent 从问数走向经营，赛迪称 2025 年中国市场 16.8 亿元（首席数智官，掘金转载 12/4）

王自如与帆软 CEO 陈炎、FDE 专家沈涛的对谈 12 月 4 日刊出，谈 Data Agent 从问数走向经营。文中引用赛迪顾问《2026中国Data Agent市场研究报告》：2025 年中国 Data Agent 市场规模 16.8 亿元，预计 2026 年达 40.2 亿元；2026 年上半年，数据分析智能体占整体市场的 35%，数据治理智能体占 24%。帆软的企业数据智能体平台 Dora 围绕数据分析、报告研究、日报推送与风险预警四类场景展开。文中以岚图汽车为例：数据团队面对 6 个数据产品入口、1 万多张表与 40 多万个字段，组建 15 个角色的数字员工后，数据问题处理时间从 4 小时缩短至 1 小时，根因定位时间为 15 分钟，开发周期从一周缩短到 1–2 天。
- [掘金转载（12/4，来源：首席数智官）](https://juejin.cn/post/7714980606442668074)

### 13. 国内智能问数厂商全景：四条技术路线，一场“口径之战”（全域品牌推荐 12/3）

一篇 12 月 3 日发布的国内智能问数厂商梳理文章，按语义层、云数据栈、NL2SQL/Data Agent、开源四条技术路线归类厂商。文中提到普元与中国邮政共建的智能数据分析平台已在 CRM 客户经营、寄递与投递、报刊三类场景应用，普元在《IDC MarketScape：中国 Data Agent 2026 年厂商评估》中被列为主要厂商；并提到国家数据局 2026 年印发《关于推进行业高质量数据集建设行动的实施方案》，首次从国家层面为 AI-Ready 数据集立下标尺。文章的判断是：竞争焦点从答得快转向答得对，口径一致、权限可控、结果可溯正在成为分水岭。
- [原文（12/3）](https://hqwc.cn/a/2277606.html)

## 论文 / arXiv

### 14. GSQ：首个把语义查询的关系算子与 AI 算子同置于同一 GPU 上执行的语义 SQL 引擎（arXiv:2612.05153，12/3 批次）

Extending GPU Databases with Semantic Queries over Multimodal Data（作者 Rathijit Sen、Matteo Interlandi，微软 Gray Systems Lab，首投 12 月 3 日）针对语义查询引擎在 CPU 上跑关系层、GPU 数据库又缺乏语义算子一等支持的问题，提出 GSQ：把语义查询的关系算子与 AI 算子在同一 GPU 上、同一进程内一起执行，尽可能用任务专用、非生成式的代理模型替代 served 的多模态大模型。在文本、图像与音频工作负载上，GSQ 的语义查询比 served 多模态大模型快至两个数量级。
- [arXiv:2612.05153](https://arxiv.org/abs/2612.05153)

### 15. SemMV：用物化视图复用语义查询历史，LLM 调用减少 57%（arXiv:2612.05260，12/3 批次）

SemMV: Materialized Views for Semantic Query Processing over Evolving Data（作者 Wanting Li 等，新加坡国立大学与苏黎世联邦理工，首投 12 月 3 日）针对语义查询在增量变化的数据上重复访问时、跨查询的冗余 LLM 调用被忽视的问题，提出用物化视图复用历史判定结果：验证器保守判断谓词间关系以降低错误复用风险，查询重写器把关系转为复用已存判定结果的执行计划，双侧扫描算法减少未定行的 LLM 调用，维护管理器只在预期节省超过刷新成本时才刷新视图。实验显示，与逐条重算基线相比，SemMV 的 LLM 调用总量减少 57%、平均查询延迟降低 40%，召回与精度与重算基线差距在 1% 以内。
- [arXiv:2612.05260](https://arxiv.org/abs/2612.05260)

### 16. 大数据架构论文：带 Agentic AI 层的企业大数据架构框架（arXiv:2612.05877，12/3 批次）

Big Data Architecture for Large Organizations: Incorporating Generative AI and Agentic AI（作者 Fathima Nuzla Ismail 等，首投 12 月 3 日，cs.DC）提出面向大型组织的企业大数据架构框架，相对此前工作的两项新增是：专设 Agentic AI 层，支持多智能体编排、基于 MCP 的工具注册、Agent 记忆与人工介入；以及把经典 MLOps 与 LLMOps、向量与知识库、多供应商 AI 网关统一到扩展的 AI 基础设施层。框架还包括数据海洋层内的正式数据契约、带 Agent 审计轨迹的 AI 信任治理与安全层，以及由 agentic analytics 能力增强的分析与 BI 层；文中分析了 Google Cloud、AWS 与微软 Azure 上的云实现。这是一篇框架型论文，无实验数字。
- [arXiv:2612.05877](https://arxiv.org/abs/2612.05877)

## 社交媒体

X、Instagram、Facebook、LinkedIn、Reddit 当日无数据代理直接相关、可打开原文链接核实的新内容。

本期检索范围内，OpenAI、Anthropic、Salesforce/Tableau、Microsoft、Meta、Oracle、SAP、Palantir、Databricks（除 Genie 相关外）、Hex、Sigma、Omni、dbt Labs、Cube、Alation、Atlan、DataHub、Monte Carlo 及阿里云、火山引擎、腾讯云、百度智能云、网易智企、华为云、京东云、思迈特 Smartbi、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技 12 月 3 日至 12 月 4 日无数据代理相关新发布；arXiv cs.DB 12 月 3 日批次除上述论文外未见其他与主题直接相关的论文（12 月 4 日批次截至发稿尚未发布）；Hugging Face Papers 12 月 3 日与 12 月 4 日榜单未见直接相关新论文；BIRD 主榜单、Spider 2.0、DABstep、DAComp 12 月 3 日至 12 月 4 日无新动态；13 个跟踪的开源项目（WrenAI、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL、Apache Gravitino）12 月 3 日至 12 月 4 日均无实质新版本；36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ、DataTalks.Club 当日无数据代理直接相关的新内容。

## 今日回顾

Google 12 月 3 日把对话式分析扩展到 Bigtable 与 Firestore，进入公开预览，自然语言可转 GoogleSQL 与 MongoDB 查询语言，生成查询只读执行，Bigtable 与 Firestore 各有官方托管 MCP 服务器。Databricks 让 Genie 的外部知识源正式可用，Power BI 语义定义可供全账号 Genie 用户引用，底层数据权限仍由 Unity Catalog 控制；ThoughtSpot 开始分阶段推送 Spotter 的答案解释面板，AgentQL 生成的答案暂不支持。3M 扩大与 AWS 的合作，AWS Quick 将推广至 30,000 名员工；Snowflake 让用户自定义 AI 函数的两种部署方式与 Optima 自动聚簇键选择正式可用；IBM Db2 12.1.6 把 AI 查询优化器扩展到 Iceberg 表；MotherDuck 上线 DuckDB 2.0，冷读普遍快 30% 以上。评测方面，AtScale 在 BIRD-Interact Query 赛道以 55.61% 登顶，EKOS 提交的两项 BIRD 成绩均待定；Collibra 第六次获评 Gartner 元数据管理魔力象限领导者。国内方面，帆软 CEO 访谈谈 Data Agent 从问数走向经营，赛迪称 2025 年中国 Data Agent 市场 16.8 亿元。arXiv 上，GSQ 把语义查询的关系算子与 AI 算子同置于同一 GPU 上执行，SemMV 用物化视图复用语义查询历史，大数据架构论文提出带 Agentic AI 层的企业架构框架。
