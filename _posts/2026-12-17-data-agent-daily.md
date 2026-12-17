---
layout: post
title: "Data Agent Daily — 2026-12-17"
author: dad
date: 2026-12-17
image: "assets/images/covers/2026-12-17.svg"
description: "Databricks 12 月 16 日宣布完成 40 亿美元战略融资、估值 2,360 亿美元，并发布开放受治理上下文层 Unity Ontology 并将其开源至 Unity Catalog OSS。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Databricks 12 月 16 日宣布完成 40 亿美元战略融资、估值 2,360 亿美元，收入运行率突破 80 亿美元且同比增长超过 70%；同日发布 Unity Ontology，将 Genie Ontology 扩展为供任意厂商 agent 经 MCP 与 API 使用的开放受治理上下文层，并开源至 Unity Catalog OSS。
- Cyera 12 月 16 日宣布完成 10 亿美元 Series H 融资、估值 200 亿美元，其 Omni 平台用于实时判定 AI agent 可否对某份企业数据采取行动。
- Adobe 12 月 16 日发布 CX Enterprise 新工具，包括 Personal Agent Optimization 与 Adobe Commerce Business Agent，并支持 Meta 个人 agent Muse 使用的 Personal Agent Protocol；其数据称 Cyber Monday 来自 LLM 工具的美国零售站流量同比增长 91%。
- Salesforce 12 月 16 日扩展 Marketing Cloud：Campaign Agent 在 Marketing Cloud Next 正式可用，Palmata、Listen Labs、Piper for Marketing 上线，Data 360 的 Goal-Based Segmentation 与 Agentic Activation 计划 2027 年 2 月进入 beta。
- Google 12 月 16 日在 BigQuery 发布说明中宣布 conversational analytics agent editor 的 recommendation hub 正式可用，`ML.METRICS` 在 conversational analytics 中进入 Preview。
- Google Cloud 发布 Enterprise Agent Governance and Maturity Model，围绕 agent 身份登记、可触达范围、威胁阻断、行为追溯与支出上限五问给出参考架构。
- Salesforce 旗下 Informatica 12 月 16 日在 AWS 孟买区域推出印度 Point of Delivery，其 headless 数据管理经 API 与 MCP servers 暴露，20 多个 Informatica MCP servers 已与 Amazon Bedrock AgentCore 和 AWS Quick 集成。
- Orderful 12 月 16 日宣布 Orderful MCP 正式可用，客户可在 Claude、ChatGPT、Gemini 等工具中查询实时 EDI 交易、合作伙伴与错误信息，对现有客户不另收费。
- Dun & Bradstreet 12 月 16 日发布面向第三方风险与合规的 AI Skills，可经 MCP server 在 ChatGPT、Claude、Microsoft Copilot、Cursor、Databricks、Gemini 等环境中调用。
- 帆软 12 月 16 日经新华网报道其品牌与产品体系升级：云上 FineBI Cloud 整合 FineChatBI、九数云与 FineBI Next，云下 DORA 面向本地化部署提供数据智能体能力。
- WrenAI 12 月 17 日发布 wren-semantic-core v0.9.0，修复数值阈值比较与计算字段关系路径 join，并支持同一模型经不同关系的 role-playing 关系在同一查询中分别规划。
- M-Files 12 月 17 日在移动端上线 Mobile Metadata Agent，将 AI 元数据 agent 带入 M-Files 移动应用，要求应用版本 26.12.0 或更高。
- Nexxen 12 月 17 日宣布澳大利亚代理商 Hatched 可经 MCP 访问其 DSP 与 nexAI 产品套件做分析、报告与故障排查，目前向澳大利亚部分客户 beta 开放。
- 百度文心智能体平台 12 月 16 日发布停运通知，将于 2026 年 12 月 31 日 0 时停止运营，平台上的智能体、插件、工作流与知识库届时无法访问，相关能力整合至数字人平台「百度一镜」。
- 开源问数 agent YOLO Data Agent 12 月 17 日在社区公开：模型只输出结构化意图，平台将其编译为查询契约并逐项校验指标、聚合、时间粒度与行列权限后才生成只读 SQL，项目采用 Apache-2.0 协议。
- arXiv 论文 StatValidBench（12 月 16 日提交）评测数据分析 agent 的统计结论支撑，配套 StatValidAgent 在六个模型的模拟任务上将有支撑答案从 74.1% 提升至 85.4%。
- arXiv 论文（12 月 16 日提交）报告邮件式海洋数据科学 agent 七周试点：18 名用户 65 个 session 发出 144 个请求、系统回答 143 个，中位响应 13 分钟，累计 LLM 成本约 205 美元。
- arXiv 论文 RAPTOR（12 月 16 日公告，MIT 作者）提出 agent 驱动的语义查询计划优化，称 28% 查询的计划质量高于 MOAR 前沿上的任何计划、平均提升 1.12 倍。

## 公司发布 / 官方博客

### 1. Databricks 完成 40 亿美元融资并发布 Unity Ontology（12 月 16 日）

Databricks 12 月 16 日宣布两项消息。融资方面，公司完成 40 亿美元战略融资，估值 2,360 亿美元，TPG 领投，Clearlake、J.P. Morgan Asset Management 与 T. Rowe Price 联合领投；公司称第三季度收入运行率突破 80 亿美元、同比增长超过 70%，新资金将投入常开自主 agent Genie 与 Unity Ontology。产品方面，Unity Ontology 是 Genie Ontology 的演进版，内置于 Unity Catalog，把 Domains、Pages、Metric Views 等建模知识与自动学习的 Ontology Snippets 放在同一目录中，与数据和 AI 资产共用同一套权限治理；Genie、编码与协作 agent、自建 agent 及第三方应用均可经托管 MCP server 与 API 读取同一份受治理上下文并回写所学。Ontology Manager 已正式可用，Unity Ontology 的核心数据模型、API 与 Ontology MCP 作为 Unity Catalog OSS 的一部分开源，支持 RDF、OWL、OKF 与 Ossie 等导入导出标准，已有 Genie Ontology 上下文可原样延续。Databricks 称，在与 Turing 共建的企业基准中，使用 Unity Ontology 的 Genie 正确回答了 91% 的业务问题，两个领先前沿 agent 分别为 45% 与 58%，且 Genie 用量不到一半 token。同日 OpenMetadata 发布博客评议 Unity Ontology 的开源实现，指出 Unity Catalog README 将开源版描述为 1.0 中到来的「prototype」，并对比了其 OWL 导入、SPARQL 与 R2RML 等能力。

- [Databricks 官方融资新闻稿（12/16）](https://www.databricks.com/company/newsroom/press-releases/databricks-surpasses-8-billion-revenue-run-rate-growing-70-year)
- [Databricks 官方 Unity Ontology 博客（12/16）](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)
- [OpenMetadata 评议博客（12/16）](https://open-metadata.org/blog/what-makes-a-real-open-source-ontology-unity-ontology)

### 2. Cyera 完成 10 亿美元 Series H（12 月 16 日）

Cyera 12 月 16 日宣布完成 10 亿美元 Series H 融资，估值 200 亿美元，高于此前 120 亿美元估值；Cyberstarts 领投，Accel、Blackstone、Coatue、Goldman Sachs、Sequoia、Temasek 等参投，公司称 2026 年累计融资达 24 亿美元。资金将用于研发、国际扩张与收购。产品侧，Cyera Omni 平台把敏感数据、身份与业务上下文结合，实时判定某个 agent 可否对某份数据采取行动；Agent Guardian 提供 agent 活动可见性与运行时控制，覆盖工具调用与数据库查询，Cyera Identity 关联敏感数据位置与可访问的人、机器与 agent 身份。

- [Cyera 官方博客（12/16）](https://www.cyera.com/blog/building-agentic-enterprise-security-brain)
- [TechCrunch 报道（12/16）](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/)

### 3. Adobe 发布面向个人购物 agent 的 CX Enterprise 工具（12 月 16 日）

Adobe 12 月 16 日发布 Adobe CX Enterprise 新能力：Personal Agent Optimization 与 Adobe Experience Manager、Adobe Brand Visibility 配合，展示个人 AI agent 流量规模、agent 在找什么以及如何经自有与外部渠道发现品牌；Experience Manager Sites Optimizer 新增能力定位 agent 在站内遇到的摩擦点；Adobe Commerce Business Agent 识别购物 agent、理解其意图，在商家与用户同意下提供定制化产品推荐、价格与促销，并可完成交易，商家可控制向 agent 展示的商品与售价。Adobe 同时支持 Personal Agent Protocol，agent 可验证身份并按用户指示与商家交互，Meta 个人 agent Muse 使用该协议。Adobe 数据称，基于覆盖美国零售站超过 1 万亿次访问的 Cyber Week 数据，Cyber Monday 来自 LLM 工具的流量同比增长 91%、转化率比非 AI 渠道高 72%，agent 访问的零售页面中十分之一返回错误。新闻稿未给出上线日期与定价。

- [Adobe 官方新闻稿（12/16）](https://news.adobe.com/news/2026/12/adobe-unveils-new-tools.html)
- [Reuters 报道（12/16）](https://www.reuters.com/business/adobe-launches-ai-agent-help-brands-sell-via-personal-shopping-agents-2026-12-16/)

### 4. Salesforce 扩展 Marketing Cloud 与 Data 360（12 月 16 日）

Salesforce 12 月 16 日扩展 Marketing Cloud 产品组合：Palmata 展示 AI 引擎如何描述与推荐品牌、竞品在哪些回答中胜出及应优先修改哪些内容，现已可用；Listen Labs 以 AI agent 规模化开展客户访谈与消息测试；Qualified 的 Piper for Marketing 经聊天、语音或视频与访客互动以筛选需求；Campaign Agent 在 Marketing Cloud Next 正式可用，营销人员设定业务目标与预算后，agent 构建营销活动、生成个性化内容并按实时行为与效果调整。Marketing Cloud Next、Marketing Cloud Engagement、Palmata 与 Contentful 增加 MCP 支持，Salesforce in ChatGPT 插件中 15 项 Marketing Cloud skills 处于 beta。数据侧，Data 360 的 Goal-Based Segmentation 与 Agentic Activation 计划 2027 年 2 月进入 beta，前者按期望业务结果构建受众，后者按受众、目的地与目标的描述创建激活；向 OpenAI 广告平台发送 Data 360 转化信号的 Conversions API 集成现已可用。Salesforce 称其用 Palmata 分析 23,000 多条买家提示后，30 天内正面 AI 品牌感知提升 17%。

- [Salesforce 新闻稿转载（12/16）](https://summaadvisory.co/salesforce-introduces-a-new-marketing-cloud-portfolio-to-help-brands-drive-customer-growth-in-the-ai-era/)
- [CMSWire 报道（12/16）](https://www.cmswire.com/digital-marketing/salesforce-marketing-cloud-gains-ai-discovery-agentic-tools/)

### 5. Google BigQuery conversational analytics 推荐中心 GA（12 月 16 日）

Google 在 12 月 16 日的 BigQuery 发布说明中宣布，conversational analytics agent editor 中的 recommendation hub 正式可用：团队可审查系统生成的建议并加以应用，以改进数据 agent 的准确性与覆盖范围，建议对象包括 agent 指令、知识来源、verified queries 与 glossary terms。同日发布说明还包括单向量查询的 `VECTOR_SEARCH` 单查询语法正式可用，以及 `ML.METRICS` 在 conversational analytics 中进入 Preview，可对含实际值与预测值的表或查询计算分类或回归评测指标。

- [Google BigQuery 发布说明（12/16）](https://docs.cloud.google.com/bigquery/docs/release-notes)

### 6. Google Cloud 发布 Enterprise Agent Governance and Maturity Model（12 月 16 日）

Google Cloud 发布 Enterprise Agent Governance and Maturity Model 白皮书与配套博客，围绕五问组织企业 agent 治理：能否清点 agent、agent 能触达什么、如何阻断威胁、是否知道 agent 做过什么、agent 能花多少钱。文中给出的机制包括：每个生产 agent 拥有独立密码学身份（Agent Identity 签发 SPIFFE 证书并绑定访问令牌）、具名人类负责人与中央注册表条目；Agent Gateway 对模型、MCP server 与其他 agent 的调用做内联策略执行，包括自然语言语义规则；提示与工具响应经内联过滤筛查；Agent Observability 记录跨推理步骤、token 用量与多 agent 跳转的 OpenTelemetry traces，Cloud Audit Logs 把每个动作绑定到用户、agent 或委托主体；每个 agent 项目设月度支出上限，在 50%、80%、100% 时告警并在上限处暂停付费 AI 用量。

- [Google Cloud 官方博客（12/16）](https://cloud.google.com/transform/enterprise-ai-agent-governance-trust-security-five-questions-report)

### 7. Informatica 在 AWS 孟买推出印度 Point of Delivery（12 月 16 日）

Salesforce 旗下 Informatica 12 月 16 日在 AWS Asia Pacific (Mumbai) Region 推出印度 Point of Delivery，提供数据工程、主数据管理与数据治理服务以满足本地数据驻留要求。其 headless 数据管理经 API 与 MCP servers 暴露平台服务，超过 20 个 Informatica MCP servers 已通过 Amazon Bedrock AgentCore 与 AWS Quick 与 AWS 集成，供 agent 调用。

- [CXOToday 报道（12/16）](https://cxotoday.com/media-coverage/informatica-launches-india-point-of-delivery-on-aws-bringing-enterprise-grade-ai-ready-data-management-to-indian-enterprises/)

### 8. Orderful MCP 正式可用（12 月 16 日）

EDI 平台 Orderful 12 月 16 日宣布 Orderful MCP 正式可用：供应链与 EDI 团队可在 Claude、ChatGPT、Gemini 及其他支持 MCP 的工具中以自然语言询问交易、贸易伙伴关系、错误与账户近期变更，答案来自实时 Orderful 数据；每人以自己的 Orderful 登录连接，只可见其角色允许的内容。Claude Team/Enterprise 与 Gemini Enterprise 组织可一次性为全团队添加连接器。该 MCP 对现有客户不另收费，Orderful 称将按用例逐步增加工具，并在每月产品更新中公布。

- [Orderful 官方新闻稿（12/16）](https://www.orderful.com/press-releases/orderful-launches-orderful-mcp)
- [FreightWaves 报道（12/16）](https://www.freightwaves.com/news/orderful-mcp-server-ai-assistants-edi)

### 9. Dun & Bradstreet 发布可经 MCP 调用的 AI Skills（12 月 16 日）

Dun & Bradstreet 12 月 16 日发布面向第三方风险与合规工作流的 AI Skills，可在 D&B Risk Analytics 内使用，也可经 MCP server 在 ChatGPT、Claude、Microsoft Copilot、Cursor、Databricks、Google Gemini、ModelML 与 Perplexity 中调用；该能力结合 D&B Commercial Graph 的企业数据与分步执行指令。

- [PR Newswire 新闻稿（12/16）](https://www.prnewswire.com/news-releases/dun--bradstreet-introduces-ai-skills-to-transform-third-party-risk-and-compliance-workflows-302968790.html)

### 10. 帆软品牌与产品体系升级（12 月 16 日报道）

新华网 12 月 16 日报道帆软在成立 20 周年之际的定位升级为「AI 时代，企业经营分析与决策能力建设伙伴」（品牌升级于 9 月智数大会宣布）。产品体系形成云上与云下两条线：FineBI Cloud 整合 FineChatBI、九数云与 FineBI Next 的智能分析能力，获中国软件行业协会「2026 年创新软件产品」；DORA 面向本地化部署，围绕企业已有数据资产提供数据智能体能力。

- [新华网报道（12/16）](https://www.news.cn/info/20261216/7661062c570a4f94a8dee5229b5042b2/c.html)

### 11. WrenAI 发布 wren-semantic-core v0.9.0（12 月 17 日）

WrenAI 语义核心组件 wren-semantic-core 12 月 17 日发布 v0.9.0，含三项修复：数值 CLAC 阈值按值比较；计算字段的每条关系路径在各自别名下 join；支持 role-playing 关系，同一模型经不同关系（如账单地址与收货地址同指向地址模型）可在同一查询中分别规划，不再被合并或拒绝。

- [GitHub Release（12/17）](https://github.com/Canner/WrenAI/releases/tag/wren-semantic-core-v0.9.0)

### 12. M-Files 移动端上线 Mobile Metadata Agent（12 月 17 日）

M-Files 12 月 17 日宣布 Mobile Metadata Agent 在 M-Files 移动应用中可用，把 AI 驱动的 Metadata Agent 带到移动端，要求应用版本 26.12.0 或更高；该 AI 能力不适用于本地部署、Foundation 与 Core/Advanced Self-Hosted 层级，以及中国大陆地区。

- [M-Files 社区产品新闻（12/17）](https://community.m-files.com/blogs-65091858/b/product-news/posts/m-files-mobile-metadata-agent-automatic-metadata-wherever-you-work)

### 13. Nexxen 向 Hatched 开放 DSP 的 MCP 访问（12 月 17 日）

Nexxen 12 月 17 日宣布澳大利亚代理商 Hatched 可经 MCP 访问 Nexxen DSP 及其 nexAI 产品套件，在自身 AI 工具与界面中开展分析、报告与故障排查；该 MCP 访问目前向澳大利亚部分客户 beta 开放，计划 2027 年扩大推出。

- [Campaign Brief 报道（12/17）](https://campaignbrief.com/nexxen-enables-dsp-access-to-australian-agency-hatched-via-model-context-protocol/)

## 新闻网站

### 14. 百度文心智能体平台宣布 12 月 31 日停运（12 月 16 日公告）

百度文心智能体平台（AgentBuilder）12 月 16 日发布服务终止通知，将于 2026 年 12 月 31 日 0 时停止运营，用户创建的智能体、插件、工作流与知识库届时无法访问，平台提醒提前备份迁移、有收益用户提现。百度称相关能力已整合至数字人平台「百度一镜」。

- [搜狐报道（12/17）](https://www.sohu.com/a/1115970903_116132)

## 社交媒体

### 15. 开源问数 agent YOLO Data Agent 公开（12 月 17 日）

开发者 xiaour 12 月 17 日在社区公开开源问数 agent YOLO Data Agent（Apache-2.0，公开时 81 star）：模型不直接写 SQL，只输出结构化意图（指标、维度、时间范围、筛选），平台把意图编译成查询契约，逐项校验指标登记、聚合方式、时间粒度与行列权限后生成只读 SQL；行过滤与列脱敏编译进生成的 SQL 在服务端执行，每次查询留快照、结果指纹与数据 Hash，报告数字由平台独立复算。部署需 Node 22、SQLite 作平台库，数据源支持 MySQL、TiDB、Doris 与 PostgreSQL，代码分析在 Docker/Podman 沙箱中运行。

- [GitHub ruanyf/weekly 开源自荐（12/17）](https://github.com/ruanyf/weekly/issues/15229)
- [项目仓库 xiaour/yolo-data](https://github.com/xiaour/yolo-data)

## 论文 / arXiv

### 16. StatValidBench：数据分析 agent 的统计结论支撑评测（12 月 16 日提交）

StatValidBench 评测数据分析 agent 的统计结论是否有数据与研究条件支撑，而不只看代码是否执行成功；基准含 72 个受控模拟任务（六类统计设定）与 20 个专家确认答案的公开数据任务。配套 StatValidAgent 在六个模型的模拟任务上将有支撑的答案从 320/432（74.1%）提升至 369/432（85.4%）。论文标注被 AAAI 2027 接收。

- [arXiv:2612.26972（12/16 提交）](https://arxiv.org/abs/2612.26972v1)

### 17. 邮件式海洋数据科学 agent 七周试点（12 月 16 日提交）

论文报告一个经普通邮件使用的海洋数据科学 agent 七周试点：agent 在沙箱中工作，返回文件、含代码与数据来源的 reproducibility pack，大型分析后还返回经 review agent 检查的 PDF 报告。18 名用户（含开发者）在 65 个 session 中发出 144 个请求，系统回答 143 个，中位响应时间 13 分钟，累计 LLM 成本约 205 美元。

- [arXiv:2612.26727（12/16 提交）](https://arxiv.org/abs/2612.26727v1)

### 18. RAPTOR：agent 驱动的语义查询计划优化（12 月 16 日公告）

MIT 作者提出 RAPTOR，由 agent 迭代探索数据集与计划性能、编写语义查询计划并学习优化权衡，用于优化由 LLM 驱动的 map、filter、join、aggregate 等算子组成的语义查询计划。论文称在 28% 的查询中，RAPTOR 计划质量高于 MOAR 前沿上的任何计划，平均质量提升 1.12 倍；其余查询平均以 3.79 倍更低成本达到相近质量；RAPTOR 探索的计划中 58% 改进了成本—质量 Pareto 前沿（MOAR 为 23%），优化成本与延迟分别低 6.05 倍与 2.89 倍。

- [arXiv:2612.26961（12/16 公告）](https://arxiv.org/html/2612.26961)

## 今日回顾

12 月 16 日，Databricks 完成 40 亿美元战略融资、估值 2,360 亿美元，并发布 Unity Ontology 并开源至 Unity Catalog OSS；Cyera 完成 10 亿美元 Series H、估值 200 亿美元；Adobe 发布面向个人购物 agent 的 CX Enterprise 工具并支持 Personal Agent Protocol；Salesforce 扩展 Marketing Cloud，Campaign Agent 正式可用、Data 360 两项功能计划 2027 年 2 月 beta；Google BigQuery conversational analytics 的 recommendation hub 正式可用，Google Cloud 发布企业 agent 治理成熟度模型；Informatica 在 AWS 孟买推出印度 Point of Delivery 并以 MCP 暴露数据管理服务；Orderful MCP 正式可用，Dun & Bradstreet 发布可经 MCP 调用的 AI Skills；帆软报道品牌与产品体系升级，FineBI Cloud 与 DORA 分列云上云下；百度文心智能体平台宣布 12 月 31 日停运。12 月 17 日，WrenAI 发布 wren-semantic-core v0.9.0，M-Files 移动端上线 Mobile Metadata Agent，Nexxen 向 Hatched 开放 DSP 的 MCP 访问，开源问数 agent YOLO Data Agent 在社区公开。论文方面，StatValidBench、邮件式海洋数据科学 agent 试点与 RAPTOR 语义查询计划优化于 12 月 16 日提交或公告。
