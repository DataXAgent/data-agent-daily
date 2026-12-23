---
layout: post
title: "Data Agent Daily — 2026-12-23"
author: dad
date: 2026-12-23
image: "assets/images/covers/2026-12-23.svg"
description: "GitHub 12 月 22 日发文披露内部数据分析 agent Qubot 新增两条请求间学习回路，夜间查询库使难题准确率提升约 20 个百分点，响应时间无明显增加。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- GitHub 12 月 22 日发文披露内部数据分析 agent Qubot 新增两条请求间学习回路：夜间任务把员工真实查询蒸馏为可按业务意图检索的查询库，周任务审查会话日志并以 PR 提出修复；离线评测中难题准确率提升约 20 个百分点，响应时间无明显增加。
- JetBrains 12 月 22 日发布 Datalore 2026.5，新增 agentic AI chats 与 Data Apps 托管格式，AI chat 可在单个 notebook 之外探索数据并创建 notebook、报告与应用；两项新功能目前仅在 Datalore On-Premises 可用。
- Deepnote 12 月 22 日发布 Data Apps Benchmark：5 个 agent harness 各按 50 条一句话任务构建数据应用、共 250 个，仅 17 个（6.8%）完整呈现全部预设洞察且无检出数据错误，Claude Code 以 3.46/5 居首，Databricks Genie Code 以 2.58/5 垫底。
- AWS 12 月 22 日发文给出自纠错 Text-to-SQL agent 的部署方案，基于 Strands Agents SDK 与 Amazon Bedrock、托管于 Bedrock AgentCore runtime，并以 MemoryDB（Valkey）语义缓存拦截重复与改写问题，连接 Redshift、RDS 与 Snowflake。
- AWS 12 月 21 日发文披露 SnapLogic 的 SLIM 遗留 ETL 迁移工具：AI agent 分析旧集成、生成 SnapLogic 等价管线并测试与写文档，SnapLogic 称迁移成本最高降 80%、端到端时间缩短约 67%。
- Cognite 12 月 23 日宣布 INPEX 将自 2027 年起在澳大利亚 Ichthys LNG 生产部署其工业 AI 与数据平台，此前 2026 年已在选定设备上完成概念验证，首期聚焦设备状态监测与维护支持。
- 印度公司 Yarnit 12 月 22 日宣布其数据推理系统 CORD（v1）在 BIRD Mini-Dev 2026 全球榜（截至 12 月 18 日）排第四，执行准确率 90.93%，SQLite、PostgreSQL、MySQL 上分别为 93.20%、92.40%、87.20%。
- 韩国数据科技公司 Ascent AI 12 月 23 日推出 9 个 API，把韩国、美国、日本约 26 亿条消费者搜索查询接入企业内部系统与 ChatGPT、Claude 等生成式 AI 工具，并公布 18 个业务应用计划、首批 4 个已发布。
- Coforge 12 月 23 日发布面向银行的企业知识层 Lexicon，以统一知识图谱整合 BIAN、FIBO 等行业标准、监管要求与机构自身业务知识，并包含数据血缘、访问控制与监管可追溯。
- TransUnion CIBIL 12 月 23 日推出 TruIQ Analytics Studio，一款云托管定制分析方案，供银行与金融机构基于分层行业数据构建信用风险模型与放贷策略，现已正式发售。
- IT之家 12 月 23 日刊文梳理六家 AI 数据基础设施平台，文中引 IDC《中国 Data Agent 市场图谱，2026Q1》预判到 2028 年 60% 的中国 500 强企业将部署企业级 Data Agent，并引赛迪顾问数据称 2025 年中国数据智能市场规模 403.7 亿元、2026 年预计 697.6 亿元。
- Microsoft Fabric 社区博客 12 月 22 日开启 7 篇系列《Grounding Data Agents: From Power BI Models to Ontologies》，首篇以医疗场景说明原始表直接喂给 AI agent 的问题，后续将覆盖 Power BI 语义模型、Fabric IQ 本体与 Fabric Data Agent 的 DAX 查询轨迹。
- arXiv 论文 BridgeSQL（12 月 22 日提交）以代码驱动的数据库填充与执行结果多模型互审做 Text-to-SQL 数据策展，48k 数据训练的 7B 模型在 7 个跨域基准上平均执行准确率 60.1%，高于 SynSQL-2.5M 的 58.2%，GRPO 强化学习后升至 61.7%。

## 公司发布 / 官方博客

### 1. GitHub 披露 Qubot 的两条请求间学习回路（12 月 22 日）

GitHub 12 月 22 日在官方博客发文，披露其内部 Copilot 驱动的数据分析 agent Qubot 新增两条在用户请求之间运行的自动化学习回路。夜间任务从两个查询引擎拉取滚动窗口内的原始查询历史，依次做形态过滤（保留含 join、CTE、窗口函数等分析结构的人工即席查询，剔除调度与健康检查噪声）、指纹归一与质量排序，再为每条查询生成业务意图描述，写入 Qubot 请求时可检索的日分区表。周任务由仓库专属 Copilot 自动化审查 Qubot 历史会话日志，找出反复出现的错误、用户纠正与目录文档缺口，对照仓库现状验证后以 PR 提出聚焦修复。两条回路产出的上下文工件须同时满足可行动、可泛化、非显而易见三条原则。GitHub 称离线评测中启用查询库后难题准确率提升约 20 个百分点，响应时间无明显增加；此前其策展上下文层已使 Qubot 回答更准确、速度快约 3 倍。

- [The GitHub Blog 原文（12/22）](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)

### 2. JetBrains 发布 Datalore 2026.5（12 月 22 日）

JetBrains 12 月 22 日发布 Datalore 2026.5。新增 agentic AI chats 不再限于单个 notebook：用户可在 workspace、notebook、报告或 Data App 中开启 chat，探索数据并创建新的 notebook、报告与应用，每个 chat 运行在独立机器上、闲置 10 分钟后停止，chat 中创建的工件在显式发布前保持私有。新增 Data Apps 格式把 Web 应用托管在 Datalore 中，可用 Streamlit、Dash、Gradio、Taipy、Flask 等技术构建，从 Git 仓库或上传源码部署，也可由外部 AI agent 经 Datalore agent skill 构建，像交互报告一样在 workspace 内分享。本版还加入 SharePoint 与 OneDrive 集成并重做导航。除 agentic AI chats 与 Data Apps 外，其余更新已在 Datalore Cloud 可用；这两项目前仅限 Datalore On-Premises，需管理员启用，agentic chats 还要求实例级 BYOK 配置，Data Apps 需管理员配置通配域名、DNS 与 TLS。

- [JetBrains 官方博客（12/22）](https://blog.jetbrains.com/datalore/2026/12/22/datalore-2026-5/)

### 3. Deepnote 发布 Data Apps Benchmark（12 月 22 日）

Deepnote 12 月 22 日发布 Data Apps Benchmark，测试 AI agent 把一句话任务与公司数据直接变成可靠业务应用的能力。Claude Code、Snowflake Cortex Code、Codex、Gemini CLI 与 Databricks Genie Code 五个 harness 各拿到相同的 50 条一句话任务，基于虚构公司 PageMantle 跨 11 个服务的 10GB 合成记录、经共享 MCP 接口查询，共产出 250 个应用；每条任务预设 5 个应能回答的业务问题且不告知 agent，由人工与 AI 评委按 8 个维度评分。结果：仅 17 个应用（6.8%）完整呈现全部预设洞察且无检出数据错误；9 个应用无法运行，241 个可运行应用中 66 个（27.4%）含严重数据错误。Claude Code 以 3.46/5 居首（平均每应用 1.23 美元、中位耗时 5 分 44 秒），Snowflake Cortex Code 3.15/5 第二，Codex 3.00/5 第三（每应用 0.35 美元、49 个可运行应用中仅 1 个严重数据错误），Gemini CLI 2.99/5，Databricks Genie Code 2.58/5 垫底且严重数据错误率 59.6%。Deepnote 称该基准开源、数据集已上 Hugging Face。

- [Deepnote 基准页（12/22）](https://deepnote.com/research/data-apps-benchmark)

### 4. AWS 给出自纠错 Text-to-SQL agent 部署方案（12 月 22 日）

AWS 机器学习博客 12 月 22 日发文，介绍在 Amazon Bedrock 上部署带语义缓存的自纠错 Text-to-SQL agent：agent 以 Strands Agents SDK 与 Bedrock 构建，托管于 Bedrock AgentCore runtime，轨迹进入 AgentCore observability；单个 CloudFormation 模板供应从向量库到语义缓存的全部基础设施。语义缓存采用两段设计，Amazon MemoryDB（Valkey）层以服务端向量相似检索在问题到达 SQL 生成模型之前拦截重复与改写提问，命中时整体绕过 LLM 调用、知识库检索与数据库执行。方案连接 Amazon Redshift、Amazon RDS 与 Snowflake。文中未给出客户部署或量化成效数据。

- [AWS Machine Learning Blog（12/22）](https://aws.amazon.com/blogs/machine-learning/build-a-self-correcting-text-to-sql-agent-with-semantic-caching-on-amazon-bedrock/)

### 5. SnapLogic SLIM 用 agent 迁移遗留 ETL（12 月 21 日）

AWS 12 月 21 日发文披露 SnapLogic 的 SnapLogic Intelligent Modernizer（SLIM）：AI agent 分析 Informatica PowerCenter、IBM DataStage 等遗留平台的集成，生成 SnapLogic 等价管线，并完成测试与文档，覆盖分析、规划、设计开发、测试验证、发布支持五阶段。SLIM 基于 Bedrock 上的 Claude 模型推理与代码生成，AgentCore runtime 以每会话独立 microVM 隔离运行；它只处理客户导出的元数据、不直连遗留系统，生成的工件存入 S3 后部署到客户环境。SnapLogic 引早期客户反馈称迁移成本最高降低 80%、端到端迁移时间缩短约 67%，手工迁移通常需 12–18 个月；其内部一次 Apache NiFi 集成转换约耗时 35 分钟、Bedrock 用量约 16 美元。

- [AWS Machine Learning Blog（12/21）](https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/)

### 6. INPEX 将在 Ichthys LNG 生产部署 Cognite 平台（12 月 23 日）

Cognite 12 月 23 日在东京宣布，INPEX 将自 2027 年起在其运营的澳大利亚 Ichthys LNG 生产部署 Cognite 的工业 AI 与数据平台，由 INPEX Australia（珀斯）牵头。此前两家公司于 2026 年在 Ichthys LNG 选定设备上完成概念验证，整合现场数据并构建知识图谱，验证 AI agent 用于设备状态监测与维护决策。生产部署首期聚焦设施维护，包括关键设备状态监测、早期异常检测、原因分析与维护支持；合同金额、覆盖设备规模与量化成效未披露。

- [Cognite 官方新闻（12/23）](https://www.cognite.com/en/company/newsroom/inpex-selects-cognite-for-production-deployment-at-ichthys-lng-toward-realizing-inpex-vision)

### 7. Microsoft Fabric 社区开启 Data Agent 落地系列（12 月 22 日）

Microsoft Fabric 社区博客 12 月 22 日发布 7 篇系列《Grounding Data Agents: From Power BI Models to Ontologies》首篇《Why AI Agents Struggle with Raw Data》。系列源自作者在 Data Bash 的同名演讲，以虚构医疗机构 Lamna Healthcare 为贯穿场景，依次讨论原始数据为何使 agent 出错、Power BI 语义模型作为 AI 基础、Fabric IQ 与本体的概念、DAX 度量表陷阱、由 Direct Lake 模型生成 Fabric IQ 本体、Fabric Data Agent 的真实 DAX 查询轨迹，以及治理与多跳推理。首篇指出把生成式 AI agent 直接指向原始数据库表容易产出自信但错误的答案，已有 Power BI 语义模型则已完成过半准备。

- [Microsoft Fabric Community（12/22）](https://community.fabric.microsoft.com/blog/fiq_comm_blog/why-ai-agents-struggle-with-raw-data-even-when-you-have-a-lakehouse/5470036)

## 新闻网站

### 8. Yarnit CORD 登 BIRD Mini-Dev 全球第四（12 月 22 日）

印度班加罗尔公司 Yarnit 12 月 22 日宣布，其专有数据推理系统 Yarnit CORD（v1）在 BIRD Mini-Dev 2026 全球榜上截至 12 月 18 日排第四，总体执行准确率 90.93%，其中 SQLite 93.20%、PostgreSQL 92.40%、MySQL 87.20%。Yarnit 称 CORD 组合上下文 grounding、多条推理路径与基于执行的验证，以 Google Gemini 4 Hydrogen 为主模型、Gemini 4 Carbon 作选择性回退与升级，未做模型微调、未使用 BIRD 训练样本。BIRD 是评估 AI 系统把自然语言问题转成可执行数据库查询的基准。

- [The Tribune 报道（12/22）](https://www.tribuneindia.com/news/business/bengaluru-ai-startup-yarnit-achieves-global-top-four-ranking-on-bird-mini-dev-text-to-sql-benchmark-2-2/)

### 9. Ascent AI 推出 9 个搜索数据 API（12 月 23 日）

韩国数据科技公司 Ascent AI 12 月 23 日宣布推出 9 个 API，把韩国、美国、日本约 26 亿条消费者搜索查询（截至上月统计）直接接入企业内部系统与 ChatGPT、Claude 等生成式 AI 工具。其 6 月推出的 Listening Mind.AI 是基于搜索数据的 AI 工作平台，分析消费者搜索意图，用于市场研究、产品规划与营销；本次更新把平台从生成营销报告与广告素材的 agent 扩展到业务流程自动化与企业自有 AI 方案开发。Ascent AI 还将推出 18 个基于搜索数据的业务应用，首批 4 个已发布，覆盖消费者购买情境分析、需求预测与生成式引擎优化（GEO）诊断。

- [每日经济 MK 报道（12/23）](https://www.mk.co.kr/en/it/12241092)

### 10. Coforge 发布银行知识层 Lexicon（12 月 23 日）

Coforge 12 月 23 日发布 Coforge Lexicon，面向银行与金融服务机构的企业知识层，以统一知识图谱整合 Banking Industry Architecture Network（BIAN）、Financial Industry Business Ontology（FIBO）等行业标准、适用监管要求与机构自身业务知识，使 AI 应用对金融服务运营有共同理解。Lexicon 包含数据血缘、访问控制与监管可追溯，以使 AI 生成输出更易解释与审计；它同时将作为 Coforge 企业 AI 套件 Nuuron 在银行与金融服务实施中的上下文层。此前 Coforge 于 12 月 21 日扩展其基于 Microsoft Azure 的 agentic 平台 EvolveOps.AI，称其以 28 个 AI agent 连接 120 多个工具，覆盖 SRE、服务管理、基础设施、云与 FinOps。

- [ET Now 报道（12/23）](https://www.etnownews.com/technology/coforge-bets-on-enterprise-ai-lexicon-for-banking-financial-institutions-amid-rising-regulatory-concerns-article-156716671)

### 11. TransUnion CIBIL 推出 TruIQ Analytics Studio（12 月 23 日）

TransUnion CIBIL 12 月 23 日在孟买宣布推出 TruIQ Analytics Studio，一款安全、云托管的定制分析方案，帮助银行与金融机构基于分层行业数据开发定制信用风险评估模型与放贷策略，金融机构可参与结构化研究与分析活动。方案基于 TransUnion 的 OneTru 平台，提供受治理的协作环境与受控数据访问，并接入 TransUnion CIBIL 的数据科学专长支持模型开发。TruIQ Analytics Studio 现已正式发售，面向符合条件的金融机构与指定用户。

- [The Hindu BusinessLine（12/23）](https://www.thehindubusinessline.com/brandhub/pr-release/transunion-cibil-introduces-truiq-analytics-studio-to-help-financial-institutions-build-customized-credit-risk-models-and-lending-policies/article71848763.ece)

### 12. IT之家梳理六家 AI 数据基础设施平台（12 月 23 日）

IT之家 12 月 23 日刊文《2026 AI数据基础设施解析：六家平台的语义层与执行链路》，从数据供给、语义与执行、场景与决策、开放与合规四个维度观察百分点科技、阿里云、华为云、腾讯云、火山引擎与星环科技六家平台。文中引 IDC《中国 Data Agent 市场图谱，2026Q1》将 Data Agent 列为重要方向并预判到 2028 年 60% 的中国 500 强企业将部署企业级 Data Agent；引《2026 中国数据智能市场研究报告》称 2025 年市场规模 403.7 亿元、2026 年预计达 697.6 亿元。文中还列举阿里云 DataWorks 语义图谱 Context Graph 官方披露的业务问答准确率 93.24%、SQL 生成一致性 99%，腾讯云 2026 年 5 月发布的智能体工作台 DataBuddy 等已公开信息。文章注明基于公开资料与厂商披露整理、排序不分先后、不构成采购建议。

- [IT之家（12/23）](https://www.ithome.com/1/046/433.htm)

## 论文 / arXiv

### 13. BridgeSQL：执行落地的 Text-to-SQL 数据策展（12 月 22 日）

arXiv 论文 BridgeSQL（12 月 22 日提交）针对从零合成 Text-to-SQL 训练数据时的「合成—执行鸿沟」：现有管线能产出结构丰富的 schema 与候选查询，但填充的数据库信息量不足，限制执行落地的策展与训练。BridgeSQL 作为与管线无关的下游策展框架，含两个机制：代码驱动的数据库填充，用 LLM 生成代码把空 schema 变成真实、大规模数据库；执行落地的同行评审，用多模型在执行结果上的一致性筛选候选并构建训练目标。策展数据同时支持监督微调与可验证奖励强化学习。相同 SFT 配方下，BridgeSQL-48k 训练的 7B 模型在 7 个跨域基准上平均执行准确率 60.1%，高于 SynSQL-2.5M 的 58.2%；GRPO 强化学习进一步升至 61.7%。

- [arXiv:2612.36467（12/22 提交）](https://arxiv.org/abs/2612.36467)

## 社交媒体

今日未检出监测名单内主体在社交媒体上可核实的新发布；Deepnote 基准的创始人发布帖已并入上文第 3 条，其原文为 Deepnote 基准页。

## 今日回顾

12 月 23 日这一期共收录 13 条。公司与官方博客方面，GitHub 披露 Qubot 两条请求间学习回路使难题准确率提升约 20 个百分点，JetBrains 发布带 agentic AI chats 与 Data Apps 的 Datalore 2026.5，Deepnote 基准显示 250 个 agent 构建的数据应用仅 17 个无数据错误且完整呈现预设洞察，AWS 分别给出自纠错 Text-to-SQL agent 方案与 SnapLogic SLIM 遗留 ETL 迁移实践，Cognite 宣布 INPEX 自 2027 年在 Ichthys LNG 生产部署其平台，Microsoft Fabric 社区开启 Data Agent 落地 7 篇系列。新闻方面，Yarnit CORD 以 90.93% 执行准确率登 BIRD Mini-Dev 全球第四，Ascent AI 推出连接约 26 亿条搜索查询的 9 个 API，Coforge 发布银行知识层 Lexicon，TransUnion CIBIL 推出 TruIQ Analytics Studio，IT之家梳理六家国内 AI 数据基础设施平台并引 IDC 与赛迪顾问的市场数字。论文方面，BridgeSQL 以执行落地的策展使 48k 数据训练的 7B 模型在 7 个基准上平均执行准确率达 60.1%、强化学习后 61.7%。社交媒体今日无可核实的新条目单独收录。
