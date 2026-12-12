---
layout: post
title: "Data Agent Daily — 2026-12-12"
author: dad
date: 2026-12-12
image: "assets/images/covers/2026-12-12.svg"
description: "Databricks 12 月 11 日发布 Instructed-Retriever-2：单个 agentic 搜索模型覆盖工作区资产、文档与企业应用三类数据，现为 Genie Agents 与 Genie One 提供搜索，公司称 Wide & Deep 模式下跨域 IR Search Index 最高。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Databricks 12 月 11 日发布 Instructed-Retriever-2：单个 agentic 搜索模型覆盖工作区资产、文档与企业应用三类数据，现为 Genie Agents 与 Genie One 提供搜索；公司称其单独运行时准确率高于 GLM-5.3、GPT-6 Luna、Claude Sonnet 5 等且延迟约为其一半，Wide & Deep 模式下跨域 IR Search Index 为所测最高。
- Cube Automations 12 月 10 日发布、12 月 11 日进入 changelog：后台 agent 按生产信号对语义层做周期性建模与维护，改动只在开发分支上以 change request 形式提交、由人合并。
- Snowflake 12 月 11 日两项语义视图预览：Composable semantic views 可用 IMPORTS 子句复用其他视图的逻辑表、关系与指标；Caller's-rights semantic views 按查询角色而非视图所有者授权底层表访问。
- 火山引擎 12 月 11 日宣布：超六成中国 500 强企业、超七成中国 100 强企业正在选择其搭建企业级 Agent，覆盖汽车、制造、消费、金融、能源等 80 多个行业。
- Altertable.ai 12 月 11 日在 Product Hunt 发布：基于 DuckDB 的 agentic 数据平台，内置常驻 agent Cousteau 监控指标、写管道并调查指标变化，免费档含 10 GB 压缩存储，On-Demand 49 美元/月起。
- OpenAI 12 月 11 日发布 GPT-6.3 Astra：API 定价与上一代相同（输入 8 美元/百万 token），新增最长约 24 小时的 persistent 工作模式，公司称其在数据分析等专业任务上强于上一代。
- datasette-graphql 3.2a0 于 12 月 11 日发布（alpha）：与 Datasette Agent 同装时，agent 获得查看 GraphQL schema、校验并运行查询、在 GraphiQL 中打开查询三类工具。
- DataHub v1.10.0 于 12 月 11 日发布：Change History 扩展到管道、图表、仪表盘与 ML 资产等实体，新增术语版本化、dbt contract 摄入及 Databricks Genie Agents 连接器。
- Delta Lake 4.5.0 于 12 月 12 日发布：新增 Spark 4.3.0 支持与原生 S3 条件写（多 driver 并发提交无需 DynamoDB），UniForm 升级至 Iceberg 1.12.0，移除 Spark 4.0 支持。
- QuestDB 10.3.0 于 12 月 11 日发布：新增 5–30 分钟子小时分区，SAMPLE BY 与时间桶 GROUP BY 改为按时间序流式聚合，公司称最高快 14 倍。
- Cube Core 1.8.39 于 12 月 11 日发布：新增共享 view 维度按 include 重映射，修复宽 UNION ALL 时间序列中止、schema 编译器报错定位等问题。
- OpenMetadata 2.0.11 于 12 月 11 日发布（维护版）：改进 Power BI、Looker 与 Unity Catalog 摄入及 dbt 血缘与测试可靠性，修复审批流转问题。
- Databasin 12 月 11 日发布平台本体审计：核对 Databricks Genie Ontology、Snowflake Cortex Sense 与 Microsoft Fabric IQ Sharing 三家 12 月 9–10 日发布的文档边界，记录各自预览状态、限制与 2027 年 1–2 月计费/推广节点。
- Collibra 2026.11.3 发布说明（12 月 12 日简报收录）：AI Command Center 新增 agent 运行时强制执行，Agent Contracts 定义规则、Guardian Agents 逐动作核查并可阻断，功能默认关闭、须联系客户团队开通；Guardian Agents 与 Agent Contracts 已于 12 月 4 日宣布 GA。
- Rogo 12 月 10 日宣布 4 亿美元 E 轮、估值 37.5 亿美元（12 月 11–12 日持续报道）：ARR 突破 1 亿美元、较年初增长近 6 倍，客户逾 500 家金融机构，含八大全球投行中的 7 家。

## 公司发布 / 官方博客

### 1. Databricks 发布 Instructed-Retriever-2：单模型覆盖三类企业数据搜索（12 月 11 日）

Databricks 12 月 11 日推出 Instructed-Retriever-2，为面向多类企业数据的单个 agentic 搜索模型：主 agent 将其作为搜索子 agent 调用，它生成定向查询、对结果重排，只把排名靠前的证据返回主 agent。模型覆盖三个搜索域——企业应用（Slack、Jira、Confluence、Google Drive 等中的消息、工单、页面与文件）、工作区资产（按自然语言问题找表、仪表盘或 Genie Agent）、文档内容（Unity Catalog volume 中的文件段落）。Databricks 称其单独运行时准确率高于 GLM-5.3、GPT-6 Luna、Claude Sonnet 5、Qwen3.8-27B 与 Claude Haiku 5.5，延迟约为其一半；新增的 Wide & Deep 搜索（并行广搜与迭代深搜结合）在 5×2 设置下取得所测最高的跨域 IR Search Index，速度快于 Claude Opus 5.5 与 GPT-6.2 Sol、约为 Gemini 4 Neon 的 4 倍。上述数字均为 Databricks 自测，IR Search Index 为其自有复合指标（含内部基准）。该模型现为 Genie Agents 与 Genie One 提供搜索，Databricks 称 Instructed-Retriever 系列上线以来日均处理数十亿 token；客户可用 AI Runtime 在自有数据上训练搜索模型。模型规模与基座未披露，未以开放权重发布。
- [Databricks 官方博客原文（12/11）](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)

### 2. Cube Automations 发布：后台 agent 维护语义层，改动走 change request（12 月 10 日发布，12 月 11 日入 changelog）

Cube 12 月 10 日发布 Automations，12 月 11 日 changelog 将其列为新功能。Automations 是响应生产信号的后台 agent，承担语义层的周期性建模与维护：数据工程师用自然语言描述任务（如找慢查询并提议预聚合、按命名规范检查新 cube、汇总关键指标周变化），Cube 先起草 automation 供人审阅，再按计划、事件、webhook 或手动触发运行。示例中 automation 读取查询历史、按所用 cube 与成员分组，为成本最高的组提议预聚合。所有模型改动只在 agent 自己的开发分支上完成并编译，结果以 change request 形式返回（含 agent 的改动说明、diff 与编译状态），合并仍需既有发布权限；自动合并规则为后续计划、发布时不可用。每次运行留有记录（做了什么、耗时、成本），单次运行可设时长与花费上限。
- [Cube 官方博客原文（12/10）](https://cube.dev/blog/cube-automations)
- [Cube changelog（12/11）](https://cube.dev/changelog)

### 3. Snowflake 两项语义视图预览：可组合与调用者权限（12 月 11 日）

Snowflake 12 月 11 日发布两项语义视图预览。Composable semantic views 允许用 CREATE SEMANTIC VIEW 的 IMPORTS 子句（或 YAML imports 块）从其他语义视图导入逻辑表、关系、事实、维度与指标，通用业务定义只写一次、被多个视图复用，并可按指标选择性继承。Caller's-rights semantic views 改变默认的 owner 权限模式：视图以查询角色的权限访问底层表与函数，视图本身不扩大数据访问范围；通过 EXECUTE AS CALLER 或 YAML 中 execute_as: CALLER 配置，也可在 Snowsight 中管理，对所有账户开放预览。
- [Snowflake 官方发布说明（12/11）](https://docs.snowflake.com/en/release-notes/new-features-2026)

### 4. 火山引擎披露企业级 Agent 客户覆盖（12 月 11 日）

火山引擎 12 月 11 日宣布，目前超六成中国 500 强企业、超七成中国 100 强企业正在选择火山引擎搭建企业级 Agent，覆盖汽车、制造、消费、金融、能源等 80 多个行业。报道未给出具名客户名单、Agent 数量或收入数字。
- [新浪财经报道（12/11）](https://finance.sina.com.cn/stock/estate/integration/2026-12-11/doc-inkcunfe5870527.shtml)

### 5. OpenAI 发布 GPT-6.3 Astra：persistent 模式最长约 24 小时（12 月 11 日）

OpenAI 12 月 11 日发布 GPT-6.3 Astra，距 GPT-6.2 Astra 发布 24 天。新模型在 ChatGPT 与 Codex 中向 Plus、Pro、Business、Edu 与 Enterprise 用户推出，API 同步可用，标准定价与上一代相同：输入 8 美元、缓存输入 0.40 美元、输出 40 美元（每百万 token）。Codex 与 Responses API 新增 persistent 工作模式，单个任务可连续工作数小时、部分情形超过 24 小时，期间可尝试不同方案并核查假设。OpenAI 称其在编码、设计与专业工作（含数据分析、银行等职业任务）上强于上一代，并可直接理解音频与视频；其内部数学研究评测在 Max 设置下为 67.3%、persistent 模式（最长 24 小时）下为 78.5%。Plus、Pro 与 Business 订阅用户的 Astra 用量额度提高至此前 3 倍。
- [Asia Daily 报道（12/12）](https://asiadaily.org/news/22717/)

### 6. Collibra AI Command Center 新增运行时强制执行（2026.11.3 发布说明，12 月 12 日简报收录）

Collibra 2026.11.3 发布说明称，AI Command Center 新增对 AI agent 的运行时强制执行：用户在 Agent Contracts 中以全局或单 agent 方式定义规则（由生成式 AI 编译为可执行检查），Guardian Agents 逐动作核查，记录违规并可选择阻断；Guardian 可运行于 monitor 模式（只记录不改变行为）或 enforce 模式，违规汇总于 issue log，每个 AI Agent 资产带 Guardian 页签。该功能默认关闭，启用 Guardian 同时为有访问权限的用户启用合同编译所用的生成式 AI，客户须联系 Collibra 客户团队开通。Collibra 已于 12 月 4 日宣布 Guardian Agents 与 Agent Contracts 在 AI Command Center 中 GA，可监督以 LangChain、LangGraph 与 Deep Agents 构建的 agent。
- [Collibra 官方博客（12/4 GA 宣布）](https://www.collibra.com/blog/collibra-guardian-agents-real-time-oversight-for-autonomous-ai-now-generally-available)
- [Data Architecture Radar 简报（12/12）](https://www.sqlenium.com/2026/12/12/dar-daily-brief-2026-12-12/)

## 新闻网站

### 7. Altertable.ai 在 Product Hunt 发布 agentic 数据平台（12 月 11 日）

Altertable.ai 12 月 11 日在 Product Hunt 发布，当日排名第 2。该平台基于 DuckDB 构建 context lakehouse，定位为供 agent、应用与人共用的 AI 原生数据平台：可通过 SQL、API 或既有管道摄入数据，捕获产品事件与 OpenTelemetry 日志/链路/指标，并对外部数据库、数仓与 S3 做联邦查询；指标、语义模型与文档作为共享上下文供人与 agent 使用。内置常驻 agent Cousteau 全天候监控指标、编写 dlt 摄入管道与 dbt 模型并调查指标变化；外部 agent 可经 MCP 接入同一套表与指标定义。定价含免费档（10 GB 压缩存储、2 Compute Units、100 万 AI token）与 On-Demand（49 美元/月起、无限席位与 SQL 查询），SSO 仍标注为即将推出。
- [Product Hunt 发布页（12/11）](https://www.producthunt.com/products/altertable)
- [Altertable 官网](https://altertable.ai/)

### 8. Databasin 审计三家平台本体发布的文档边界（12 月 11 日）

Databasin 12 月 11 日发布审计，逐项核对 Databricks Genie Ontology、Snowflake Cortex Sense 与 Microsoft Fabric IQ Sharing 在 12 月 9–10 日发布后的官方文档。记录包括：Genie 为 GA 但带两个 Beta 门槛（Context Engines 需启用 Enhanced Unity AI Gateway 与 Unity Gateway skills in Genie），Genie One 与 Genie Agents 的免费 LLM 用量推广 2027 年 1 月 31 日结束、2 月 1 日起超 150 DBU/用户部分按量计费；Snowflake Cortex Sense 为公开预览、滚动至 2027 年 1 月 15 日，只扫描元数据，不读 PDF、Word 与 Excel 文件，也不读 QuickSight、Metabase、ThoughtSpot 与 Salesforce Analytics 内容；Fabric IQ Sharing 为预览且排除 12 个区域（含 East US、West Europe），共享本体仅供 Ontology Agent 与 Operational Agent 使用、不支持 Fabric Data Agents，OneLake 安全与 Purview 标签不随共享传播。
- [Databasin 审计原文（12/11）](https://www.databasin.ai/news/platform-ontologies-genie-cortex-sense-fabric-iq/)

### 9. Rogo 完成 4 亿美元 E 轮，ARR 突破 1 亿美元（12 月 10 日宣布，12 月 11–12 日报道）

金融 AI 平台 Rogo 12 月 10 日宣布完成 4 亿美元 E 轮，估值 37.5 亿美元，由 Bessemer Venture Partners 与 General Catalyst 共同领投，Sapphire Ventures、Pershing Square、Hedosophia、Geodesic Capital 及 Sequoia、Khosla Ventures 等既有投资方参投。公司称 ARR 已突破 1 亿美元、较年初增长近 6 倍，客户逾 500 家金融机构，含八大全球投行中的 7 家；产品覆盖投行、私募、资管与企业的研究、财务建模、备忘录与尽调工作流。
- [PR Newswire 新闻稿原文（12/10）](https://www.prnewswire.com/news-releases/rogo-raises-400-million-series-e-surpasses-100-million-in-arr-302963302.html)
- [TechCrunch 报道（12/10）](https://techcrunch.com/2026/12/10/ai-fintech-rogo-hits-3-75b-valuation-8-months-after-its-last-mega-raise/)

## 论文 / arXiv

今日（12 月 12 日，周六）未检索到与数据代理、数据科学代理或推荐代理直接相关、且可核实首投日期的新 arXiv 论文；12 月 11 日公布批次中直接相关的 FDABench2（arXiv:2612.16865）等已在上一期收录，本期不重复。

## 社交媒体

### 10. datasette-graphql 3.2a0：Datasette Agent 获得 GraphQL 工具（12 月 11 日）

Simon Willison 12 月 11 日在 Datasette Advent 第 11 天发布 datasette-graphql 3.2a0（alpha 预发布）。datasette-graphql 为 SQLite 数据提供 GraphQL 端点；与 Datasette Agent 同装时，agent 获得三类工具：查看数据库 GraphQL schema（或单表类型与示例查询）、以登录用户权限校验并运行候选查询（返回带行列位置的校验错误与字段名建议）、校验后在 GraphiQL 中打开查询供审阅。演示视频中 agent 使用 GPT-6.3 Astra 处理了作者反规范化 pelican 数据的一个变通方案。
- [Simon Willison 博客原文（12/11）](https://simonwillison.net/tags/datasette/)

## 开源 Release

### 11. DataHub v1.10.0（12 月 11 日）

DataHub v1.10.0 于 12 月 11 日发布：Change History 扩展到管道、任务、图表、仪表盘、ML 资产等目录实体；术语支持版本化与生命周期阶段管理；dbt contract 可摄入为 DataHub Data Contracts，并新增 ODCS contract 映射；连接器新增或更新 Databricks Genie Agents 与 Langfuse；另含 Search V3 排序与模板调整、Python 3.13 支持与多项安全依赖修复。
- [DataHub GitHub 仓库](https://github.com/datahub-project/datahub)

### 12. Delta Lake 4.5.0（12 月 12 日）

Delta Lake 4.5.0 于 12 月 12 日发布：新增 Apache Spark 4.3.0 支持（Delta Spark、Delta Connect 与 Delta Sharing 面向 Spark 4.1–4.3 构建），移除 Spark 4.0 支持；引入原生 Amazon S3 条件写，在兼容的 Hadoop 3.4.2+ 运行时上实现多 driver 并发提交协调、无需 DynamoDB，并移除预览版 DynamoDB commit coordinator；UniForm 升级至 Iceberg 1.12.0。
- [Delta Lake 4.5.0 发布说明](https://www.brickster.ai/releases/delta-io/delta/v4.5.0)

### 13. QuestDB 10.3.0（12 月 11 日）

QuestDB 10.3.0 于 12 月 11 日发布：新增 5、10、15、20、30 分钟子小时分区（适用于表、物化视图与 live view）；SAMPLE BY 与 timestamp_floor() 时间桶 GROUP BY 改为按时间序边读边聚合，公司称最高快 14 倍；SYMBOL 列改为全查询共享单份原生缓存（默认上限 256 MB）；merge-append 分区默认开启。
- [QuestDB 官方博客原文](https://questdb.com/blog/questdb-10-3-release/)

### 14. Cube Core 1.8.39 与 OpenMetadata 2.0.11（12 月 11 日）

Cube Core 1.8.39 于 12 月 11 日发布：新增共享 view 维度按 include 重映射；修复宽 UNION ALL 时间序列中止、schema 编译器报错未标注文件名、参数标记被误读为 dollar-quoted 字符串等问题，并以函数参数缓存提升 schema 编译性能。OpenMetadata 2.0.11 同日发布（维护版）：改进 Power BI、Looker 与 Unity Catalog 摄入和云存储摄入，提升 dbt 血缘与测试可靠性，修复审批回到申请人等审批流转问题。
- [Cube Core 1.8.39 发布记录](https://www.megachangelog.com/changes/cube/version-1-8-39-928c15d)
- [Stackscape Release News（12/12 核查）](https://stackscape.org/en/news/)

## 今日回顾

12 月 11–12 日，Databricks 发布 Instructed-Retriever-2 单模型企业搜索并已用于 Genie Agents 与 Genie One，Cube 发布后台维护语义层的 Automations，Snowflake 两项语义视图功能进入预览，火山引擎披露超六成中国 500 强企业在其平台搭建企业级 Agent，Altertable.ai 在 Product Hunt 发布 DuckDB agentic 数据平台，OpenAI 发布带 24 小时 persistent 模式的 GPT-6.3 Astra，datasette-graphql 3.2a0 为 Datasette Agent 增加 GraphQL 工具，DataHub v1.10.0、Delta Lake 4.5.0、QuestDB 10.3.0、Cube Core 1.8.39 与 OpenMetadata 2.0.11 相继发布，Databasin 审计了三家平台本体的文档边界，Collibra 的 agent 运行时强制执行进入发布说明，Rogo 宣布 4 亿美元 E 轮与逾 1 亿美元 ARR；arXiv 今日无直接相关的新论文可核实。
