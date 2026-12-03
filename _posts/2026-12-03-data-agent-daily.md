---
layout: post
title: "Data Agent Daily — 2026-12-03"
author: dad
date: 2026-12-03
image: "assets/images/covers/2026-12-03.svg"
description: "Salesforce 12 月 3 日推出 Agent Identity 与 Agent Memory，Agent Memory 已正式可用，内部基准任务成功率提高 32%。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Salesforce 12 月 3 日推出 Agent Identity 与 Agent Memory，Agent Memory 已正式可用，内部基准任务成功率提高 32%、成本节省 22%。
- Salesforce 与 OpenAI 12 月 2 日推出 ChatGPTforce，Salesforce 数据与工作流进入 ChatGPT，Tableau 插件即日起可用。
- Salesforce 12 月 3 日扩展 AIforce 生态，Legora、Lovable、Gamma、Replit、Vercel 等接入 Salesforce 客户智能。
- Salesforce 12 月 2 日公布代理定价：个人代理随符合条件的版本免费包含，企业代理按工作量以 Flex Credits 计量，12 月 8 日个人代理注册正式可用。
- Snowflake 12 月 2 日确认 Cortex AI 接入 AWS Quick 与 Bedrock AgentCore 的集成均已正式可用。
- AWS 12 月 2 日为 Aurora 推出四项面向 AI 代理的预览能力：数据库分支、数据组、集群组、S3 Tables 持续复制。
- Claude 可在 AWS AI Factory 本地运行，Claude Managed Agents 可经 Bedrock 运行（12 月 2 日）。
- Bedrock AgentCore 12 月 2 日新增代理与舰队成本可见性，内置评估器降价 10 倍。
- BigQuery 12 月 2 日把 AI.PARSE_DOCUMENT 与 AI.CHUNK_DOCUMENT 列为正式可用，可用 SQL 搭建文档 RAG 流程。
- 阿里云 12 月 2 日升级 AgentCore 并推出上下文数据湖 Context Lake，研发平台 AutoWonder 单交付耗时降低约 75%。
- Snowflake CoCo Desktop 2.1.2（12 月 2 日发布）：管理员可关闭 Agentic Browser；Snowflake 扩大与微软 Azure 的合作，未给出更深 Cortex 集成的时间表。
- Informatica 的 AWS Quick 插件正式可用，Redshift 数据共享写入仍在预览（11 月 30 日宣布）。
- Cube 11 月 19 日推出的 Cube Apps 让代理按 workbook 报告搭建仪表盘与幻灯片，发布后仍按查看者权限出数。
- Azure Databricks 的 Lakewatch 调查分组进入实验阶段，Genie 可一次调查至多 150 条告警并给出裁决建议。
- Uber 内部测试：仓库查询技能使答案在 87% 的盲测对比中胜出，无技能时工具调用多 13%、工具错误为 6 倍、耗时多 31%。
- sqlguardllm 1.0 发布，给 SQL 代理的读守卫定下兼容性承诺，代理与写入工具仍在实验阶段。
- 阿里云 Quick BI 数据分析智能体生产落地实践：语义层是 Agent 的数据供给面（AICon 2026 深圳站演讲实录，12 月 3 日）。
- 数据领域融资两则：Eon 完成 2.5 亿美元融资、估值 70 亿美元；Databricks 据报洽谈新一轮融资、目标估值 2320 亿美元。
- UniBays（arXiv 12 月 3 日批次）：语义查询处理系统，21 个 SemBench 查询全部延迟最低，比基线快 56.8–82.4 倍。
- YiGraph（arXiv 12 月 2 日批次）：自主图数据分析智能体，端到端开销降低 75.62%–95.74%。
- 语义查询引擎还需要 LLM 吗（arXiv 12 月 2 日批次）：无标注时 9B 决策模型在多数 SemBench 查询上持平或超过 120B LLM，成本为十二分之一。
- SQL2SQLBench 与 DiagTune v2（arXiv 12 月 2 日批次）：前者是 SQL 方言翻译评测基准，后者是智能体数据库调优框架，性能提升 106.72%。
- BIRD：OriginOne Lumen-P v2.6 的 Mini-Dev SQLite 90.60% 仍未形成新总排名，DataGallery 的 77.42% 测试集分数仍在待定。

## 公司发布 / 官方博客

### 1. Salesforce 推出 Agent Identity 与 Agent Memory，共享业务上下文成为代理基础设施（Salesforce 12/3）

Salesforce 12 月 3 日推出 Agent Identity 与 Agent Memory 两项代理基础设施能力。Agent Memory 已正式可用：它建在 Data 360 之上，除连接与统一企业数据外，增加知识图谱与共享的受治理记忆，记录代理工作中学到的新事实、偏好与经验；Context Assembly 按代理身份与权限，只拼装当前任务所需的数据、业务知识与记忆，模型每次只收到需要的上下文。Salesforce 称内部基准中 Agent Memory 使任务成功率提高 32%、成本节省 22%；100 多家早期客户已在用；它也支撑 Agentforce Coworker 的会话历史，自 9 月上线以来已为约 8 万次会话提供上下文，覆盖 3.6 万月活用户。Agent Memory 通过零复制连接 Snowflake、Databricks、AWS 与微软的数据，并通过 API、SDK 与 MCP 支持 Claude、ChatGPT、Copilot 与 Gemini 等第三方助手。Agent Identity 给每个代理独立身份与 Scoped Access，管理员可定义代理能访问什么、能做什么，代理行为与员工行为可区分，代理权限不超出其代表的员工；它随 Headless Toolkit 交付，面向个人员工的版本 12 月 8 日正式可用，面向整个组织的版本预计 2027 年初推出。
- [Salesforce 新闻（12/3）](https://www.salesforce.com/news/stories/agent-identity-business-context/)

### 2. Salesforce 与 OpenAI 推出 ChatGPTforce，Salesforce 数据与工作流进入 ChatGPT，含 Tableau 插件（Salesforce 12/2）

Salesforce 与 OpenAI 12 月 2 日宣布扩大合作，推出 ChatGPTforce，把 Salesforce 客户数据、业务工作流与受控权限带进 ChatGPT，ChatGPT 每周使用者超过 12 亿。升级版 Salesforce in ChatGPT 插件即日起可用：经 Salesforce 新 MCP 服务器连接，含销售、营销与收入运营技能，支持语音，可在一次对话中查销售管道、准备客户会议、建营销活动或直接在 Salesforce 中操作。OpenAI 的主动代理 dots 可在对话间持续工作，全天候按实时 Salesforce 上下文监控账户与商机、更新会议简报，遇到决策或审批时再找人确认，也可在 Slack 中像同事一样被直接对话、拉进频道与分派工作。Tableau in ChatGPT 插件即日起在 ChatGPT 插件目录可用：可在 ChatGPT 中探索 Tableau 数据、用受信指标创建或调整可视化并发布回 Tableau；还可用 Codex 与 Tableau Data Apps 对话式搭建分析型 Web 应用。MuleSoft MCP Bridge 同日可用，把企业现有 API 转为 ChatGPT 与其他 AI 代理可用的受治理工具。Data 360 即日起可向 OpenAI 广告平台发送线上与线下转化信号，含购买数据。West Monroe 称自动周报每年节省超 1.3 万小时，一条提示在数分钟内找出 2400 万美元的实时管道。Slackbot 语音定于 2027 年初向符合条件的 Slack 工作区推出。
- [Salesforce 新闻稿（12/2）](https://investor.salesforce.com/news/news-details/2026/Salesforce-and-OpenAI-Introduce-ChatGPTforce-Bringing-the-Power-of-the-1-AI-CRM-into-ChatGPT/default.aspx)
- [Business Wire 通稿（12/2）](https://www.businesswire.com/news/home/20261202502330/en/Salesforce-and-OpenAI-Introduce-ChatGPTforce-Bringing-the-Power-of-the-1-AI-CRM-into-ChatGPT)

### 3. Salesforce 扩展 AIforce 生态，Legora、Lovable、Gamma 等接入 Salesforce 客户智能（Salesforce 12/3）

Salesforce 12 月 3 日宣布扩展 AIforce 生态，与 Legora、Lovable、Gamma、Replit、Vercel 等 AI 原生厂商建立新的合作，另有 Atlassian、Dual Entry、Factory、Granola、Meta、Parallel、Profound、Rillet、Rippling 等厂商正在基于 Salesforce 搭建 AI 体验。法务团队可在 Legora 内直接用 Salesforce 的客户信息、交易条款与商业上下文审合同、更新商机；业务团队可在 Lovable 内用实时管道数据搭建定制应用；团队可在 Gamma 内把 Salesforce 客户信息转为有品牌一致性的演示文稿。支撑这些体验的是 Salesforce Headless Toolkit：MCP Server 是代理访问 Salesforce 数据、技能与业务流程的单一入口，预计 2026 年 12 月正式可用；另有元数据 grounding、UI 语义、Headless Experience Layer 与代理注册和身份。Salesforce 在 AgentExchange 上新设 AIforce 专区，供合作伙伴展示 AI 体验。
- [Salesforce 新闻（12/3）](https://www.salesforce.com/news/stories/aiforce-ecosystem-announcement/)

### 4. Salesforce 公布代理定价：个人代理随版本免费包含，企业代理按工作量计量（Salesforce 12/2）

Salesforce 12 月 2 日公布代理定价与打包规则。个人代理以个人身份登录、只能做该用户能做的事，随 Starter、Pro Suite、Enterprise、Unlimited、Core、Advanced 与 Max 等符合条件的版本免费提供，覆盖 ChatGPTforce、Claudeforce、Copilotforce 与 Salesforce in Quick 等接入方式；每位授权用户每月有一定额度的代理操作：Max 与 Agentforce 1 版 12,500 次，Core 与 Advanced 5,000 次，Enterprise 与 Unlimited 500 次，Starter 与 Pro Suite 200 次；额度按全部授权用户汇总、每月重置；Discover 与 Describe 调用免费，失败的调用不计入。企业代理代表整个组织独立运行，按实际工作量以 Flex Credits 计量：标准操作（单一对象的一次增删改查）2 个积分、0.01 美元，高级操作（跨多对象、触发 Flow 或 Apex）20 个积分、0.10 美元。计费在提前至少 30 天书面通知后才开始。时间表：12 月 8 日个人代理与代理注册正式可用，12 月 14 日 Salesforce in Claude 目标正式可用，2027 年 1 月 21 日高级代理安全目标正式可用，2027 年 2 月企业代理与合作伙伴代理目标正式可用。
- [Salesforce 新闻（12/2）](https://www.salesforce.com/news/stories/agents-pricing-packaging-update/)

### 5. Snowflake 确认 Cortex AI 接入 AWS Quick 与 Bedrock AgentCore 的集成均已正式可用（Snowflake 博客 12/2）

Snowflake 12 月 2 日发文确认，Snowflake Cortex AI 接入 AWS Quick 的集成与接入 Amazon Bedrock AgentCore 的集成均已正式可用：用户可在 Quick 内直接问 Snowflake 数据、在 AgentCore 中用 Cortex AI 自动执行多步骤流程。同一篇博客还把 Open Data Interoperability（Apache Iceberg 与 Snowflake Horizon）列为正式可用：同一份 Iceberg 格式数据可供 AWS 引擎与 AI 代理使用，无需复制。Snowflake 另称其 AWS Marketplace 年交易额已超 30 亿美元、终身合同总额超 86 亿美元；已覆盖 30 个 AWS 区域，今年新上线马来西亚、泰国与新西兰。AWS IAM 临时委派与 CoCo 的 Snowpipe 配置集成也已正式可用，把七步双控制台的 IAM 设置改为一次审批点击。
- [Snowflake 博客（12/2）](https://www.snowflake.com/en/blog/snowflake-aws-reinvent-2026-agentic-enterprise/)

### 6. AWS 为 Aurora 推出四项面向 AI 代理的预览能力：数据库分支、数据组、集群组、S3 Tables 持续复制（AWS 12/2）

AWS 12 月 2 日在 re:Invent 上为 Aurora 推出四项面向 AI 代理的预览能力。数据库分支（Aurora PostgreSQL）：用写时复制在约 1 分钟内生成生产库的可写隔离副本，供 AI 编码代理并行测试；每集群默认至多 50 个分支，分支自带 serverless 计算与连接端点，闲置时计算降至零、到期自动删除，只按消耗的计算与改动数据的存储计费；代理可经 AWS MCP 服务器与 Kiro 创建与管理分支，分支继承父库安全策略。数据组：单集群可容纳 1000 个以上租户或数据库，各自独立加密密钥、可独立恢复或迁移。数据库集群组：把数百个数据库集群作为一个实体统一管理维护、升级与备份，初期支持 Aurora MySQL，PostgreSQL 支持在计划中。Aurora PostgreSQL 数据向 S3 Tables（Iceberg 格式）的持续复制：运行数据数分钟内可供分析，无需自建 ETL，AWS 自动处理 schema 变更、表维护与 Glue 数据目录注册。
- [SiliconANGLE 报道（12/2）](https://siliconangle.com/2026/12/02/aws-adds-four-features-that-adapt-the-aurora-database-to-the-demands-of-ai-agents/)

### 7. Claude 可在 AWS AI Factory 本地运行，Claude Managed Agents 可经 Bedrock 运行（The Register 12/2）

AWS 与 Anthropic 12 月 2 日在 re:Invent 宣布，企业可在自有数据中心通过 AWS AI Factory 运行 Claude 模型家族：推理经 Bedrock 在客户数据中心内的 AI 基础设施上运行，输入与输出不出本地。Claude Managed Agents 同时可经 Amazon Bedrock 运行。Bedrock AgentCore 同期新增托管知识库（连接非结构化数据源）、面向代理的 Web Search 与 WAF AI 流量变现（控制代理访问内容）三项能力。AWS 代理 AI 负责人称，2026 年第三季度客户新建的代理数量是此前三个季度总和的 2 倍，已有工作负载扩展到数百万个代理。
- [The Register 报道（12/2）](https://www.theregister.com/ai-and-ml/2026/12/02/aws-will-let-you-run-claude-on-prem-so-you-dont-have-to-trust-anthropic-with-your-data/5314063)

### 8. Bedrock AgentCore 新增代理与舰队成本可见性，评估器降价（AWS 12/2）

AWS 12 月 2 日上线 Bedrock AgentCore 的代理与舰队成本可见性：按代理、会话与账户提供近实时成本估算，Agent Registry 的舰队视图为预览版。内置评估器降价 10 倍，自定义评估器降价 3 倍。
- [AWS What's New（12/2）](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)

### 9. BigQuery 文档智能函数 AI.PARSE_DOCUMENT 与 AI.CHUNK_DOCUMENT 正式可用（Google 12/2）

Google 12 月 2 日宣布 BigQuery 两个原生文档智能函数正式可用。AI.PARSE_DOCUMENT 按版式解析 PDF 等文档并返回 JSON，提取标题、段落、列表、图片与表格（含合并单元格的表格转为结构化 HTML），记录每块的页码与归一化边界框坐标；AI.CHUNK_DOCUMENT 按语义切分文档，默认每块至多 1000 个 token、上限 2000 个 token，记录每块起止页码。配合 AI.EMBED 与 AI.SEARCH，可直接用 GoogleSQL 搭建 RAG 检索与文档分析流程：解析出的块落入标准 BigQuery 表，可与结构化业务表直接 join。两个函数共用 Document AI 版式解析器，BigQuery 自动创建并复用解析处理器，无闲置费用；输入支持 Cloud Storage URI、对象表、对象引用与目录列表子查询。
- [Google Cloud 博客（12/2）](https://cloud.google.com/blog/products/data-analytics/document-intelligence-in-bigquery-with-parse-chunk-and-search)

### 10. 阿里云升级 AgentCore 并推出上下文数据湖 Context Lake 与研发交付平台 AutoWonder（新浪科技 12/2）

阿里云 12 月 2 日在上海“码上 2027”大会宣布升级企业级 Agent 构建与治理平台 AgentCore，推出上下文数据湖 Context Lake，把企业知识库、业务系统数据、多模态资产、对话记录与 Agent 执行反馈组织为可调用的上下文；同时推出智能研发平台 AutoWonder（开源版）与 Agentic SDLC Platform（商业版），实测每单交付耗时降低约 75%。本次大会主线是 AI 编码与研发交付，Context Lake 与数据代理的相关性在于业务系统数据作为 Agent 上下文。
- [新浪科技（12/2）](https://finance.sina.com.cn/tech/digi/2026-12-02/doc-inkatvvc2538692.shtml)

另有一则说明：AWS 12 月 2 日数据主题演讲配套博客重述了 12 月 1 日的 AWS Context 正式可用与 Athena 接入 DuckDB 预览，无新事实增量，上一期已作头条。

## 新闻网站

### 11. Snowflake 两则：CoCo Desktop 2.1.2 可关闭 Agentic Browser，Azure 合作扩围但未给更深 Cortex 集成时间表（nl2sql.ai 12/3）

Snowflake 12 月 2 日发布 CoCo Desktop 2.1.2：管理员可在受管设备上关闭内置 Agentic Browser，开关为 `settings.disableAgentBrowser`；Auto 模式（仍为预览）可在判断与用户意图相符时，不经确认就创建、修改或运行定时自动化。另一篇报道称 Snowflake 12 月 2 日宣布扩大与微软的协议，未来约五年在 Azure 基础设施上投入数十亿美元，高于此前 10 亿美元、五年的承诺；协议指向 Cortex AI 与 Microsoft Foundry、Copilot 更深的集成，以及 Snowflake 与 OneLake 之间更广的 Iceberg 互操作，但未给出上线日期，也未说明哪些新增能力现在可用。
- [nl2sql.ai：CoCo Desktop 2.1.2（12/3）](https://nl2sql.ai/news/snowflake-coco-desktop-2-1-2-browser-policy-automation-approval)
- [nl2sql.ai：Snowflake 扩大 Azure 合作（12/3）](https://nl2sql.ai/news/snowflake-microsoft-azure-cortex-onelake-rollout)

### 12. Informatica 的 AWS Quick 插件正式可用，Redshift 数据共享写入仍在预览（nl2sql.ai 12/3）

Informatica 11 月 30 日在 re:Invent 宣布，其 AWS Quick 插件与扩展的 headless 数据工具正式可用：MCP 服务器把 Cloud Data Governance and Catalog 与主数据管理开放给代理与应用，可在 Bedrock AgentCore、AWS Agent Registry 与 AWS Quick 中查询编目数据集、跨域关系与主记录。同一公告中的另两项能力仍在预览：Cloud Data Integration 向共享 Redshift 集群直接写增量变更，以及与 Kiro 集成搭建 Informatica 数据管线。
- [nl2sql.ai 报道（12/3）](https://nl2sql.ai/news/informatica-aws-quick-catalog-master-data-redshift-write-preview)

### 13. Cube Apps：代理按 workbook 报告搭建仪表盘与幻灯片，发布后仍按查看者权限出数（nl2sql.ai 12/3）

Cube 11 月 19 日推出的 Cube Apps 让用户请分析代理按 Cube workbook 中的报告搭建定制仪表盘、滚动故事或幻灯片，所有 Cube 账户可用。发布操作固定的是报告定义，不是每位查看者看到的数字：Cube 仍按查看者的权限与用户属性运行报告；应用本身只收到报告结果，不拿仓库或 Cube API 的凭据，应用代码在屏蔽网络请求与直接仓库访问的沙箱中运行。
- [nl2sql.ai 报道（12/3）](https://nl2sql.ai/news/cube-apps-published-reports-signed-embed-viewer-permissions)

### 14. Azure Databricks 的 Lakewatch 调查分组进入实验阶段，Genie 一次调查至多 150 条告警（nl2sql.ai 12/3）

Azure Databricks 的实验性 Lakewatch 调查流程把一组安全告警（至多 150 条）交给 Genie 一并调查：Genie 规划工作、查询安全数据并给出裁决建议，分析师作最终决定。调查开始时告警集合即固定；Genie 保存的 SQL 证据与返回行由创建时选定的文件夹控制可见范围，文件夹创建后不可移动；有该文件夹读取权限的人可看到证据行，即使其本人无权直接查询源表。Lakewatch 本身为测试版，调查功能为实验性，启用合规安全配置的工作区不可用。
- [nl2sql.ai 报道（12/3）](https://nl2sql.ai/news/azure-databricks-lakewatch-genie-investigations-evidence-folder-access)

### 15. Uber 内部测试：仓库查询技能使答案在 87% 的盲测对比中胜出（nl2sql.ai 12/2）

Uber 工程团队 11 月 23 日的文章介绍了一次仓库查询技能的消融测试：在隔离环境中重放真实提示，一次带技能、一次不带，由盲测评委选出较好的答案；带技能的答案在 87% 的对比中胜出。无技能时会话工具调用多 13%、工具错误为 6 倍、耗时多 31%。87% 是偏好度，不是 SQL 正确率：文章未给出仓库实验的提示数量，也未报告绝对正确率。Uber 的技能市场已有 5000 多个技能条目，一个月内调用超 100 万次。
- [nl2sql.ai 报道（12/2）](https://nl2sql.ai/news/uber-warehouse-query-skill-blind-ablation-evaluation)

### 16. sqlguardllm 1.0 发布，给 SQL 代理的读守卫定下兼容性承诺（nl2sql.ai 12/2）

SQL 策略库 sqlguardllm 12 月 2 日发布 1.0.0 首个稳定版，给最可能接入只读 SQL 代理的部分定下兼容性承诺：核心 Python API、YAML 与 JSON 策略 schema、主要 CLI 命令、v1 HTTP 协议与核心 MCP `query` 工具，以及 15 个稳定的违规代码。同一版本附带的代理（为现有数据库 MCP 服务器加代理）与可选写入路径明确在承诺之外；写入路径默认关闭，常规 `check()` 仍拒绝写入。
- [nl2sql.ai 报道（12/2）](https://nl2sql.ai/news/sqlguardllm-1-0-stability-contract-experimental-proxy-writes)

### 17. 阿里云 Quick BI 数据分析智能体生产落地实践：语义层是 Agent 的数据供给面（InfoQ 演讲实录，12/3）

阿里云 Quick BI 高级技术专家王璟尧在 AICon 2026 深圳站（12 月 2 日，北京）分享 Quick BI 数据分析智能体从 Demo 走向企业生产的可靠工程实践，提出四个断裂点——“接入不等于可用、可用不等于找对、找对不等于理解对、理解对不等于分析可信”，语义层是 Agent 的数据供给面，并给出五层语义架构与幻觉控制五阶段等方法。演讲实录经 InfoQ 编辑整理，12 月 3 日发布。
- [演讲实录（12/3）](https://datahot.xiahongbin.com/e/073df10df67e.html)

### 18. 数据领域融资两则：Eon 完成 2.5 亿美元融资，Databricks 据报洽谈新一轮融资（12/2–12/3）

数据基础设施公司 Eon 12 月 2 日宣布完成 2.5 亿美元融资、估值 70 亿美元，由 Georgian 领投，用于全球扩张与产品开发；其新品 Yukon 为面向 AI 与分析的实时数据层，Era 用于以数字孪生环境测试 Agent。另据彭博 12 月 2 日报道，Databricks 正洽谈新一轮 20–30 亿美元融资，目标估值 2320 亿美元，较 8 月的 1900 亿美元高约 20%，TPG 据报领投；该交易尚未确认。
- [Verdict：Eon 融资（12/2）](https://www.verdict.co.uk/eon-secures-250m-funding/)
- [PYMNTS：Databricks 融资洽谈（12/3）](https://www.pymnts.com/news/investment-tracker/2026/databricks-new-funding-round-targets-232-billion-valuation/)

其他简讯（nl2sql.ai 12/2–12/3）：Snowflake 数据质量门进入企业版预览，可拦下一次刷新、但不回滚已写入的坏数据；BigQuery 的 SQL 改写建议进入预览，只给改写建议、应用后仍须自行测性能；AWS Ops Agent 的成本问答跟 FinOps 空间走，而非运维团队的账户范围；dbt 12 月更新让 dbt Catalog 可跨项目追踪模型依赖；GoodData 12 月 1 日上线的 AI Reports 可批量起草报告、由客户团队逐份决定是否发出；Acceldata ADOC 26.11 的 AI 仪表盘由模型搭建、查看时按各人权限出数；Azure Databricks 12 月 1 日更新的 Excel 模板可跨工作簿复用导入，键控快照替换功能已正式可用。
- [nl2sql.ai 新闻页（12/2–12/3）](https://nl2sql.ai/news/)

## 论文 / arXiv

### 19. UniBays：可扩展语义查询处理系统，21 个 SemBench 查询全部延迟最低（arXiv:2612.02918，12/3 批次）

Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays（作者 Zhengle Wang 等，首投 12 月 2 日、12 月 3 日公告）针对语义数据库系统把基础模型推理扩展到混合关系-语义查询时成本与延迟过高的问题，提出用非生成式决策模型结合剪枝与全局优化：先对查询骨架做关系约简、再用可复用的命题级语义索引筛候选，最后由质量感知全局优化器在精度与召回目标下联合最小化成本与延迟。在 21 个 SemBench 查询上，UniBays 对 Palimpzest、LOTUS 与 SEMA 全部延迟最低，快 56.8–82.4 倍、便宜 3.2–7.9 倍，平均质量 0.858；在 Shelob 工作负载的 27 个查询实例上 5.8–209.4 秒全部完成，F1 为 0.77–1.00。
- [arXiv:2612.02918](https://arxiv.org/abs/2612.02918)

### 20. YiGraph：自主图数据分析的智能体系统（arXiv:2612.01727，12/2 批次）

YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction（作者 Chaoyi Chen 等，首投 12 月 1 日、12 月 2 日公告）针对非专家用户难以把高层业务需求转为可执行图分析工作流的问题，提出以 LLM 作协调中枢、确定性图算法作计算引擎的智能体系统，自动构建多阶段图分析工作流，支持依赖感知的数据转换与多步执行的失败恢复。在公开基准与真实业务衍生基准上，YiGraph 达到与人类专家相当的准确率，端到端部署与执行开销降低 75.62%–95.74%，较代表性智能体基线准确率提升 0.33%–86.00%。
- [arXiv:2612.01727](https://arxiv.org/abs/2612.01727)

### 21. 语义查询引擎还需要 LLM 吗：无标注时 9B 决策模型持平或超过 120B LLM（arXiv:2612.00949，12/2 批次）

Do Semantic Query Engines Need LLMs? An Experimental Study of Decision Models（作者 Oktie Hassanzadeh、Long Vu、Dharmashankar Subramanian，首投 12 月 1 日、12 月 2 日公告）针对语义查询引擎用自然语言谓词调 LLM 做判断的做法，做了一项实验研究：谓词常问固定答案集的问题，决策模型（只返回“是/否/选择/分数”概率的小模型）可替代生成。研究在 SemBench 与新基准 DecideBench 上进行：无标注时，9B 决策模型在多数 SemBench 查询上持平或超过 120B LLM，成本为后者十二分之一；每谓词给 200 个标注后，最优决策模型在 DecideBench 上比所有开源权重 LLM 更准确；把不确定的决策升级给 LLM、并以 LLM 答案为准，多数情况下反而使答案变差。
- [arXiv:2612.00949](https://arxiv.org/abs/2612.00949)

### 22. SQL2SQLBench 与 DiagTune v2：方言翻译评测基准与智能体数据库调优（arXiv 12/2 批次）

SQL2SQLBench: A Benchmark for Database Dialect Translation（作者 Yuyang Gao、Zhaoyan Sun、Guoliang Li，首投 12 月 1 日、12 月 2 日公告）针对 SQL 方言翻译缺乏全面评测基准的问题，提出 Translation Point Definition Language（TPDL）把翻译拆解为原子翻译点，并设计执行验证结合方言适配形式化验证的渐进式等价验证流程，用开源测试床评测了现有方言翻译器。DiagTune：Diagnose Before You Tune: Agentic Bottleneck Diagnosis for Database Tuning（作者 Xinyue Yang 等，首投 12 月 1 日、v2 修订于 12 月 2 日）针对数据库调优在预定参数子集内试错、忽视运行中瓶颈变化的问题，提出先诊断再调优的智能体框架：协调 7 类资源的 LLM 智能体做瓶颈诊断，再由决策智能体按诊断证据调整参数；与最强基线相比性能提升 106.72%，收敛速度平均快 2.3 倍。
- [arXiv:2612.00785](https://arxiv.org/abs/2612.00785)
- [arXiv:2612.01313](https://arxiv.org/abs/2612.01313)

## 社交媒体

X、Instagram、Facebook、LinkedIn、Reddit 当日无数据代理直接相关的新内容。BIRD 榜单方面：OriginOne 12 月 2 日提交的 Lumen-P v2.6 在 BIRD Mini-Dev 10 月 28 日开发集的 SQLite 部分报 90.60%（453/500），提交时拉取请求仍开放未合并、实时榜单未见该行，且未提供 MySQL、PostgreSQL 与总分，不是新的总排名；该分比实时榜单的 Claude Opus 5.5 基线（90.00%）高 0.60 个百分点，比 Opus 5.5 执行引导修复管线（93.40%）低 2.80 个百分点。DataGallery 12 月 2 日提交的 BIRD 测试集更新报 77.42% 执行准确率与 71.03 R-VES，较此前 77.36% 与 70.77% 各高 0.06 与 0.26 个点，截至 12 月 2 日晚拉取请求仍开放，实时榜单仍显示旧分数，属待定更新；提交称新选择器复用了 16 个 SQL 候选，但公开记录无法验证各轮候选是否相同。KORD 11 月 30 日提交的 BIRD Mini-Dev 89.60% 截至发稿仍在审核中，无新进展。MAP-Bench 审计显示，在 OpenAlex 大规模工作负载上，过滤优先的查询由 ArangoDB 领先，向量优先的查询由 AgensGraph 领先，管线顺序决定瓶颈所在。

本期检索范围内，OpenAI、Anthropic、Databricks（官方博客）、ThoughtSpot、Hex、Tableau（除 ChatGPTforce 相关外）、Sigma、Omni、Wren AI、DB-GPT、Chat2DB、Vanna、DocETL、Apache Gravitino 及火山引擎、腾讯云、百度智能云、华为云、京东云、网易智企、帆软、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技 12 月 2 日至 12 月 3 日无数据代理相关新发布；arXiv cs.DB 12 月 2 日与 12 月 3 日批次除上述论文外未见其他与主题直接相关的论文；Hugging Face Papers 12 月 2 日与 12 月 3 日榜单未见直接相关新论文；36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ（除 Quick BI 实录外）、DataTalks.Club 当日无数据代理直接相关的新内容。

## 今日回顾

Salesforce 12 月 3 日推出 Agent Identity 与 Agent Memory，Agent Memory 已正式可用，内部基准任务成功率提高 32%，并扩展 AIforce 生态；12 月 2 日与 OpenAI 推出 ChatGPTforce，Salesforce 数据与工作流进入 ChatGPT，Tableau 插件与 MuleSoft MCP Bridge 同日可用，同时公布代理定价，个人代理免费包含、企业代理按 Flex Credits 计量。Snowflake 确认 Cortex AI 接入 AWS Quick 与 Bedrock AgentCore 的集成均已正式可用，并扩大与微软 Azure 的合作；AWS 为 Aurora 推出数据库分支等四项面向代理的预览能力，Claude 可在 AWS AI Factory 本地运行，Bedrock AgentCore 新增成本可见性；BigQuery 文档智能函数正式可用。阿里云升级 AgentCore 并推出 Context Lake，Quick BI 分享数据分析智能体生产实践。评测方面，Uber 仓库查询技能盲测胜出率 87%，sqlguardllm 1.0 发布；BIRD 的 OriginOne 90.60% 与 DataGallery 77.42% 提交均仍待定。arXiv 上，UniBays 的语义查询处理比基线快 56.8–82.4 倍，YiGraph 自主搭建图分析工作流，决策模型研究显示 9B 决策模型可持平或超过 120B LLM，SQL2SQLBench 与 DiagTune v2 分别覆盖方言翻译评测与智能体数据库调优。
