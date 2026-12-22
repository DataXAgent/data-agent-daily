---
layout: post
title: "Data Agent Daily — 2026-12-22"
author: dad
date: 2026-12-22
image: "assets/images/covers/2026-12-22.svg"
description: "SAP 12 月 22 日宣布与 AI 原生企业计划平台 Pigment 进入独家收购谈判，预计 2027 年上半年交割，条款未披露，Pigment 将连接 SAP Business Data Cloud 与 Joule。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- SAP 12 月 22 日宣布与巴黎 AI 原生企业计划平台 Pigment 进入独家收购谈判，预计 2027 年上半年交割，条款未披露；Pigment 的 Graphite 引擎称可支持数千个并发 AI agent 在单一受治理业务模型上工作。
- Snowflake 12 月 21 日发文称 Cortex AI Gateway 中配置的 MCP 工具已扩展至 CoCo Agent Mode、Snowflake CoWork、其他 Cortex Agents 与 Cortex Automations，管理员可从 100 多个 server 的目录添加并按角色授权。
- Cognizant 12 月 21 日发布面向 Oracle 的 Agentic Finance Transformation，组合 Oracle Applications、OCI 与 Oracle Marketplace 上的 OpenAI 模型，覆盖 order-to-cash、procure-to-pay、record-to-report、treasury 与 FP&A 五个财务领域。
- Salesforce 12 月 22 日在新加坡宣布其产品自 12 月 14 日起在 AWS Marketplace（新加坡）可用，头条产品为 Agentforce 360 与 Data 360，Tableau Next 亦在列。
- Iterable 12 月 21 日在 Snowflake Marketplace 上线 Iterable MCP Server，AI agent 可在用户权限内访问客户互动数据与营销活动工具，联合客户 The Zebra 称活动创建由数月缩短至数天。
- Data Tiles 12 月 21 日在 Snowflake Marketplace 上线数据产品工作台 Latttice，业务团队可基于 Horizon Catalog 中的业务定义创建、治理与共享数据产品，供 Cortex AI 与 BI 工具复用。
- NowVertical 12 月 21 日宣布与 Google Cloud 合作推出 Atalaya 多模态欺诈与共谋情报方案，基于 Google Agentic Data Cloud，面向拉美银行与金融科技机构，计划 2027 年一季度 beta。
- WondrBridge 12 月 22 日宣布与 AI 数据平台 Prophecy 合作，在澳大利亚、新西兰与印度转售、实施并托管运营其数据准备平台，Prophecy 的 agent 把业务问题转为可检查的可视化数据工作流。
- 华为云 AI 创新峰会 12 月 21 日在济南举行，600 余人参会，现场发布山东智能体伙伴开放计划，联合金山办公、金蝶软件、滴普科技等十余家伙伴启动。
- Razorpay 12 月 22 日推出 Agentic Commerce Engine（ACE），覆盖 5,000 多个品牌，经单一集成连接 ChatGPT、Claude 等 AI 平台，agent 可发现商品、推荐选项并完成购买。
- 开源语义层 Cube 12 月 21 日发布 Core v1.8.46，含 API 网关安全修复、playground 编辑器更新与 BigQuery 驱动默认以只读模式构建 pre-aggregations。
- arXiv 论文 MosaicRec（12 月 18 日提交，ICLR 2027 接收）把推荐 agent 拆为规格落地与集合构造两阶段评测，相同 gold 规格下 Gemma 4 31B 构造正确集合比例约 97.6%，Qwen3-32B 为 67.7%。
- arXiv 论文 MemVista（12 月 21 日）为 LLM 推荐 agent 从推荐错误中自动学习领域专属记忆 facet，12 个领域 macro 平均准确率 0.510，高于 MemRec 的 0.407 与 AgentCF 的 0.336。
- arXiv 论文提出 EffectPreconception（12 月 18 日提交），以编辑的预测效果与实际结果分离指导 ML 研究 agent，MLE-bench Lite 平均金牌率由 56.1% 升至 65.2%。
- arXiv 论文 BranchMem（12 月 21 日）以共享页池支持 LLM agent 分叉数据库状态探索备选动作，155 分支树上消除 93.8% 的 PageServer fetch，页面传输由 1.77GB 降至 112MB。

## 公司发布 / 官方博客

### 1. SAP 进入独家谈判收购 Pigment（12 月 22 日）

SAP 与 Pigment 12 月 22 日宣布进入独家讨论，SAP 拟收购这家巴黎 AI 原生企业计划平台。交易需经 Pigment 劳资委员会咨询与监管审批，预计 2027 年上半年交割，官方未披露条款；CNBC 引述知情人士称价格约 30 亿美元，未经双方确认，Pigment 10 月一轮 2.5 亿美元融资时估值为 23 亿美元。Pigment 覆盖财务、供应链、人力资源、支出与销售计划及财务合并，其 Graphite 计算引擎称可支持数千个并发 AI agent 在单一受治理业务模型上工作、结果确定且可追溯。SAP 计划将 Pigment 作为其企业计划首选平台，连接 SAP Business Data Cloud 与 Joule，SAP Analytics Cloud 与 Integrated Business Planning 继续保留；Pigment 联合创始人兼联席 CEO 将继续领导该业务，平台继续向现有客户提供。

- [SAP News Center（12/22）](https://news.sap.com/2026/12/sap-to-acquire-pigment-deliver-autonomous-enterprise-planning/)
- [PR Newswire 原文（12/22）](https://www.prnewswire.com/news-releases/entering-into-exclusive-negotiations-with-pigment-shareholders-sap-to-acquire-pigment-to-deliver-autonomous-enterprise-planning-302973412.html)

### 2. Snowflake Cortex AI Gateway 的 MCP 工具扩展至全部 AI 入口（12 月 21 日）

Snowflake 12 月 21 日发文称，Cortex AI Gateway 中配置的 MCP server 现自动出现在 CoCo Agent Mode（Snowsight）、Snowflake CoWork、其他 Cortex Agents 与 Cortex Automations 中；CoCo Desktop/CLI 与 Automations 集成已 GA，Snowsight、CoWork 与 Cortex Agents 集成仍为 public preview，网关本身已于 12 月 8 日 GA。管理员可从 100 多个 server 的目录添加工具并按 Snowflake 角色授权，未授权工具对 agent 不可见。Snowflake 称其内部不到两周完成全公司推广，2026 年 11–12 月超 60% 员工为周活，每周工具调用超 250 万次。

- [Snowflake 官方博客（12/21）](https://www.snowflake.com/en/blog/mcp-gateway-governed-tools-snowflake-ai/)

### 3. Cognizant 发布面向 Oracle 的 Agentic Finance Transformation（12 月 21 日）

Cognizant 12 月 21 日宣布推出 Agentic Finance Transformation for Oracle，为其 Frontier Finance Suite 的一部分，组合 Oracle Applications、Oracle Cloud Infrastructure 与 Oracle Marketplace 上的 OpenAI 模型。AI agent 在企业既定政策与控制内执行定义的财务任务，覆盖 order-to-cash、procure-to-pay、record-to-report、treasury 与财务计划与分析（FP&A）五个领域，财务人员保留异常、审批与关键决策。Cognizant 称其与 Oracle 合作 25 年，有 17,000 多名 Oracle Cloud 认证人员与 800 多个实施项目经验；本次未披露客户部署、定价或量化成效。

- [PR Newswire 原文（12/21）](https://www.prnewswire.com/news-releases/cognizant-brings-openai-to-enterprise-finance-teams-with-the-launch-of-agentic-finance-transformation-for-oracle-302972114.html)

### 4. Salesforce 产品在新加坡 AWS Marketplace 上架（12 月 22 日宣布）

Salesforce 12 月 22 日在新加坡宣布，其产品自 12 月 14 日起在 AWS Marketplace（新加坡）可用，企业可经该目录查找、购买、部署与管理软件、数据与服务。头条产品为 Agentforce 360（构建、部署与扩展 AI agent 的平台）与 Data 360（统一数据与洞察、为 AI 提供上下文的引擎），Sales Cloud、Service Cloud、Slack 与 Tableau Next 亦在列。

- [CIO World Asia 报道（12/22）](https://cioworldasia.com/2026/12/22/salesforce-products-including-agentforce-available-in-aws-marketplace-in-singapore-from-14-december/)

### 5. Iterable MCP Server 上线 Snowflake Marketplace（12 月 21 日）

Iterable 12 月 21 日宣布在 Snowflake Marketplace 上线 Iterable MCP Server，联合客户的 AI agent 可安全访问 Iterable 的客户互动数据与营销活动工具。营销人员无需离开 AI 工具即可设计客户旅程、渲染模板、发送测试件并分析表现，Nova Agent 在每位用户的 Iterable 权限内运行。Iterable 引述联合客户 The Zebra 称活动创建由数月缩短至数天，打开率提升 15%、转化率提升 25%。

- [Iterable 官方新闻（12/21）](https://iterable.com/news/iterable-helps-marketers-turn-snowflake-insights-into-personalized-campaigns-faster-with-mcp-server-on-snowflake-marketplace/)

### 6. Data Tiles 在 Snowflake Marketplace 上线 Latttice（12 月 21 日）

Data Tiles 12 月 21 日宣布其数据产品工作台 Latttice 以 Snowflake Native App 形式上线 Snowflake Marketplace。业务团队可基于 Snowflake Horizon Catalog 中已捕获的业务定义查找、创建、保护、治理与共享数据产品，无需传统数据工程供应链；生成的数据产品可供 Snowflake Cortex AI 中的问数、BI/分析工具与业务应用复用，并提供 14 天试用。

- [Data Tiles 发布报道（12/21）](https://dailysportsglobal.com/news/data-tiles-launches-latttice-to-help-businesses-get-more-from-snowflake/574172)

### 7. NowVertical 与 Google Cloud 合作推出 Atalaya（12 月 21 日）

NowVertical Group 12 月 21 日宣布与 Google Cloud 合作开发并推向市场 Atalaya，一款面向拉美银行、金融科技与支付机构的多模态欺诈与共谋情报方案，属 Google Agentic Data Cloud Global Go-To-Market Program，完全运行于 Google Cloud。Atalaya 分析通话、聊天、身份证件、发票与照片等规则系统常忽略的非结构化信号；计划 2027 年一季度向选定拉美机构 beta，随后全面上市，保险版本亦计划同期推出。

- [GlobeNewswire 原文（12/21）](https://www.globenewswire.com/news-release/2026/12/21/3425055/0/en/nowvertical-partners-with-google-cloud-to-launch-atalaya-an-ai-powered-fraud-and-collusion-intelligence-solution.html)

### 8. WondrBridge 与 Prophecy 合作扩展 AI 数据准备（12 月 22 日）

Wondrlab Group 旗下 WondrBridge 12 月 22 日宣布与美国 AI 数据平台公司 Prophecy 合作，在澳大利亚、新西兰与印度扩展 AI 驱动的企业数据准备，WondrBridge 将转售、实施并以托管服务运营 Prophecy 平台。Prophecy 的 AI agent 把业务问题转为可视化数据工作流，分析师可检查、验证与修正，平台同时支持 AI 驱动迁移。Prophecy 2017 年成立，总部位于 Palo Alto，员工 130 多人。

- [Storyboard18 报道（12/22）](https://www.storyboard18.com/digital/wondrbridge-partners-with-prophecy-to-scale-enterprise-ai-data-prep-ws-l-117235.htm)

### 9. 华为云 AI 创新峰会济南举行，发布山东智能体伙伴开放计划（12 月 21 日）

华为云 AI 创新峰会 12 月 21 日在济南举行，600 余人参会。华为云在会上介绍以 AgenticInfra、AgenticMaaS、智果 AgentArts 平台与行业 AI 梦工厂重构云服务，现场发布山东智能体伙伴开放计划，联合金山办公、金蝶软件、滴普科技等十余家伙伴启动，并与国工智能、励图高科等签署合作协议。12 月 22 日有媒体报道。

- [同花顺财经报道（12/22）](https://news.10jqka.com.cn/20261222/c683153822.shtml)

### 10. Razorpay 推出 Agentic Commerce Engine（12 月 22 日）

Razorpay 12 月 22 日宣布推出 ACE（Agentic Commerce Engine），覆盖 5,000 多个品牌，经单一集成连接 ChatGPT、Claude、Grokbot 等 AI 平台与 10 多个印度本土个人 AI agent。ACE 汇集商品目录、价格、库存、结账与支付，agent 可基于实时信息发现商品、推荐选项并完成购买；Razorpay 同时经 WebMCP 把该体验扩展至商家自有网站。

- [Lokmat Times 报道（12/22）](https://www.lokmattimes.com/business/razorpay-launches-ace-a-gateway-to-agentic-commerce-for-5000-brands-a001-w01/)

### 11. Cube Core v1.8.46 发布（12 月 21 日）

开源语义层 Cube 12 月 21 日发布 Core v1.8.46，继 12 月 18 日 v1.8.45 之后。本版含 API 网关安全修复、playground 编辑器更新与 tesseract 列命名改进，并支持 BigQuery 驱动默认以只读模式构建 pre-aggregations。

- [Cube 更新日志汇总（12/21 条目）](https://agentgid.com/agents/cube/changelog/)

社交媒体分节今日未见可核实的直接相关新发布；国内监测名单厂商 12 月 19–22 日未检索到可核实的新产品发布。

## 论文 / arXiv

### 12. MosaicRec：推荐 agent 的规格落地与集合构造诊断（12 月 18 日提交）

arXiv:2612.31020 于 12 月 18 日提交，论文已被 ICLR 2027 接收。MosaicRec 把推荐 agent 检索后的流程拆为规格落地与集合构造两阶段分别评测，含 Goodreads 与独立构造的 Amazon 两个 split，每目录 100 个 dev 与 900 个 test 任务，任务均配 solver 认证的可行规格。相同 gold 规格下，Gemma 4 31B 构造正确集合的比例约 97.6%，同量级 Qwen3-32B 为 67.7%；论文还报告模型写出的规格不安全时仍可能给出有效推荐，精确执行其预测规格反而可能降低端到端成功率。

- [arXiv:2612.31020](https://arxiv.org/abs/2612.31020v1)

### 13. MemVista：LLM 推荐 agent 的领域自适应用户记忆（12 月 21 日）

arXiv:2612.34311 于 12 月 21 日提交。MemVista 从推荐错误中自动学习领域专属的记忆 facet，决定保留哪些历史区分信息，不改推荐 prompt 与模型权重。在 12 个领域、每任务 10 候选重排、GLM-5.2 条件下，macro 平均准确率 0.510，高于 MemRec 的 0.407 与 AgentCF 的 0.336；验证集 53.8% 与测试集 51.0% 之间有 2.8 个百分点差距，作者提示 facet 选择存在选择效应风险。

- [MemVista 论文页（12/21）](https://bytetrail.space/papers/2612.34311)

### 14. EffectPreconception：以效果预测指导 ML 研究 agent（12 月 18 日提交）

arXiv:2612.30312 于 12 月 18 日提交。EffectPreconception 把编辑的预测效果与实际性能结果分离，用结构效应而非仅验证分数指导自主改模型。Autoresearch 上 Sonnet 5 三次运行平均 best validation bits-per-byte 由 0.9501 降至 0.9404；用于 MLEvolve 时，Opus 5 在 MLE-bench Lite 的平均金牌率由 56.1% 升至 65.2%。

- [arXiv:2612.30312](https://arxiv.org/abs/2612.30312v1)

### 15. BranchMem：分支数据库的共享页池（12 月 21 日）

arXiv:2612.35121 于 12 月 21 日提交。LLM agent 探索备选动作需分叉数据库状态，BranchMem 的 UBPool 用华为 UnifiedBus 共享页池避免重复重构页面版本，在 openGauss 与 Neon 式存算分离架构上实现。155 分支树上，无池时 PageServer 平均把每个页面版本重构 26 次，UBPool 消除 93.8% 的 PageServer fetch，页面传输由 1.77GB 降至 112MB。

- [BranchMem 论文页（12/21）](https://readsearch.ai/paper/arxiv/2612.35121v1)

## 今日回顾

12 月 22 日，SAP 宣布与 Pigment 进入独家收购谈判、预计 2027 年上半年交割，Salesforce 宣布其产品在新加坡 AWS Marketplace 可用，WondrBridge 与 Prophecy 宣布数据准备合作，Razorpay 推出覆盖 5,000 多个品牌的 Agentic Commerce Engine。12 月 21 日，Snowflake 把 Cortex AI Gateway 的 MCP 工具扩展至全部 AI 入口，Cognizant 发布面向 Oracle 的 Agentic Finance Transformation，Iterable 与 Data Tiles 分别在 Snowflake Marketplace 上线 MCP Server 与 Latttice，NowVertical 与 Google Cloud 宣布 Atalaya 合作，华为云在济南发布山东智能体伙伴开放计划，Cube 发布 Core v1.8.46。论文方面，MosaicRec 与 EffectPreconception 于 12 月 18 日提交 arXiv，MemVista 与 BranchMem 于 12 月 21 日提交。
