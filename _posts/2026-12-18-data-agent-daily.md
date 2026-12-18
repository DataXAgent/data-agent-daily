---
layout: post
title: "Data Agent Daily — 2026-12-18"
author: dad
date: 2026-12-18
image: "assets/images/covers/2026-12-18.svg"
description: "火山引擎 12 月 17 日在 FORCE 原动力大会发布知识引擎 veKnow 并正式上线全托管平台 Managed Agents，官方称公测已服务超过 1 万家客户、累计运行超过 1,000 万个 Session。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 火山引擎 12 月 17 日在 FORCE 原动力大会发布知识引擎 veKnow 并正式上线全托管平台 Managed Agents，官方称公测已服务超过 1 万家客户、累计运行超过 1,000 万个 Session；veKnow 可嫁接企业数据中台，支持 OpenAPI、MCP、Skill、CLI 等 10 种方式接入 Agent。
- Databricks 12 月 17 日发布说明宣布 Genie One 代码执行正式可用，Genie One 可在安全隔离沙箱中运行 Python；同日 Unity Ontology 的 MCP 工具上线，ChatGPT、Claude 等外部 agent 可检索业务上下文并把新知识存为草稿 Page。
- Palo Alto Networks 12 月 17 日宣布拟收购非人类身份安全厂商 Clutch Security，交易预计于其 2027 财年第三季度完成，Clutch 的 Identity Lineage Graph 用于映射 agent、凭据与可触达资源。
- Arcana 12 月 17 日把其组合分析平台的 MCP 连接扩展至 ChatGPT、Gemini、Perplexity 与 Microsoft Copilot，此前已支持 Claude，机构投资者可在这些工具中以自然语言查询组合数据与风险分析。
- Sapience 12 月 17 日发布 Sapience MCP Connector，企业 AI 助手可经 MCP 访问其劳动力数据，并与其它企业系统数据组合使用。
- STAEDEAN 12 月 17 日为其 One Data 数据管理套件上线 MCP，先覆盖数据集成迁移与 EDI，首批面向部分客户，计划 2027 年初扩大可用范围。
- Panzura 12 月 17 日宣布 Panzura Nexus MCP Server 正式可用，MCP agent 以只读方式按权限访问企业文件，每次查询重新校验 CloudFS 权限。
- Sequentum Cloud 12 月 17 日宣布 Agent Builder 退出 beta 并向全部用户开放，用户以自然语言描述多步网页数据工作流即可生成 agent，可经界面、API 与 MCP 使用。
- GenXAI 12 月 18 日发布 Advico AI，业务团队以自然语言查询 ERP、EPM、CRM、数据库与数据湖中的公司数据，并宣布与 Proxgy 达成战略合作。
- 衡石科技 12 月 18 日发布 2026 年 ChatBI 平台 TOP 5 榜单，以新用户首问与问法复用为场景，HENGSHI SENSE、微软 Power BI Copilot、阿里云 Quick BI 智能小Q、ThoughtSpot Spotter 与观远数据问数智能体依次入列。
- arXiv 论文（12 月 17 日提交）报告面向大型 ERP 数据库的 Text-to-SQL 系统，覆盖 68 张表、1,078 列，本地小模型在 50 题留出集上表选择准确率 92%、规则合规率 98%。
- arXiv 论文语义层介导的 NL2SQL agent 发布 v2（12 月 17 日公告），以 Gemini 3 Pro 驱动时在 547 任务的 Spider2-snow 基准上执行准确率 94.15%，为官方榜单第三。
- arXiv 论文 ACES（12 月 16 日提交，华东师范大学与微软研究院等作者）让编码 agent 在显式假设契约下生成专用查询引擎，TPC-H 上正确利用 67.9%–85.8% 的假设，最高比 DuckDB 快 23.9 倍。

## 公司发布 / 官方博客

### 1. 火山引擎发布 veKnow 并上线 Managed Agents（12 月 17 日）

火山引擎 12 月 17 日在 FORCE 原动力大会 Data+AI 论坛与 Agent 主论坛发布两项产品。知识引擎 veKnow 面向国内企业用户正式上线，可直接嫁接在企业数据中台上，也可作为知识底座与业务系统、数仓系统、官网对接，为智能体、小程序等应用提供知识接入、管理、编译与服务。veKnow 的两项核心能力为知识编译与企业上下文：前者把不同来源信息经清洗、整理和建模转化为 Agent 可理解、检索、推理和复用的结构化知识，可输出 LLM Wiki、知识图谱、本体模型和数据语义等编译产物；后者在授权条件下贯通个人、团队、企业三层知识。接入方式包括 OpenAPI、MCP、Skill、CLI 等共 10 种；其知识优化链路串联观测、归因、治理、再编译与复测，执行偏差可经 Trace 分析定位知识缺失或过期。案例方面，四川航空基于 veKnow 梳理 99 个业务场景、15 万条相似提问，客服团队日均接通量提升约 2.5 倍、自助办结业务量提升近 4 倍。全托管平台火山 Managed Agents（火山 MA）同日正式发布并全量上线，经火山方舟控制台接入：统一 Agent API 可嵌入企业系统与工作流，本地已跑通的 Agent Loop 无需重写即可迁移上云，并以自托管模式连接本地与云端资源；云沙箱弹性扩缩容承接长会话。官方称公测至今已服务超过 1 万家客户、累计运行超过 1,000 万个 Session，Higgsfield、蓝色光标为公开客户。

- [IT之家 veKnow 报道（12/17）](https://www.ithome.com/1/043/542.htm)
- [新浪科技 FORCE Agent 主论坛报道（12/18）](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkepten6081700.shtml)
- [快科技 veKnow 报道（12/17）](https://news.mydrivers.com/1/1174/1174139.htm)

### 2. Databricks Genie One 代码执行 GA，Unity Ontology MCP 工具上线（12 月 17 日）

Databricks 在 12 月 17 日的发布说明中宣布两项更新。其一，Genie One 代码执行正式可用：Genie One 可在安全隔离的沙箱中运行 Python，处理超出 SQL 范围的分析，代码以用户既有权限运行，Unity Catalog 治理与数据访问控制继续生效；代码可读取有权限的 Unity Catalog 表、视图与卷，但不能创建、修改或删除 Unity Catalog 对象，Python 运行按 serverless sandbox 用量计费，发布分阶段到达各工作区。其二，Unity Ontology 的 MCP 工具上线：ChatGPT、Claude 或自建 agent 等任意平台的 agent 可经 MCP 工具检索 Unity Ontology 中的业务上下文，并把新知识存为草稿 Page，每次调用以调用者权限执行；同日发布说明还确认 Genie Ontology 更名为 Unity Ontology、Genie Search 更名为 Unity Search，以及可经 Okta 以企业托管授权管理受支持 MCP 连接器的访问。

- [Databricks 2026 年 12 月发布说明（12/17）](https://docs.databricks.com/aws/en/release-notes/product/2026/december)

### 3. Palo Alto Networks 拟收购 Clutch Security（12 月 17 日）

Palo Alto Networks 12 月 17 日宣布拟收购非人类身份（NHI）安全厂商 Clutch Security，财务条款未披露，交易预计于其 2027 财年第三季度（2027 年 2–4 月）完成；媒体此前报道谈判价格约 5 亿美元，双方未确认。Clutch 发现端点、SaaS 与云环境中的 AI agent，映射其与人类、agentic 与非人类身份的关系；其 Identity Lineage Graph 把每个 agent、非人类身份与 API key、token 等密钥关联到来源、相关人员、存放与使用位置及可触达资源。收购完成后，Clutch 将原生集成进 Prisma AIRS，并与 Idira 身份安全平台集成。Clutch 的研究曾在一台开发者笔记本上发现 4 个 AI 编码 agent 使用 29 个带凭据工具、持有跨 12 个服务的 88 个凭据。

- [PR Newswire 新闻稿（12/17）](https://www.prnewswire.com/news-releases/palo-alto-networks-to-acquire-clutch-security-to-discover-and-secure-all-ai-agent-identities-across-the-enterprise-302970246.html)
- [Calcalist Tech 报道（12/17）](https://www.calcalistech.com/ctechnews/article/46krmv61s)

### 4. Arcana 把组合分析 MCP 扩展至 ChatGPT 等四款工具（12 月 17 日）

面向对冲基金与资产管理公司的组合智能平台 Arcana 12 月 17 日宣布把 MCP 连接扩展至 ChatGPT、Google Gemini、Perplexity 与 Microsoft Copilot，此前已支持 Claude。组合经理、CIO、风险团队、分析师等可在这些 AI 工具中以自然语言查询专有组合数据，运行量化分析、业绩归因与风险管理；MCP 暴露的能力包括组合业绩与归因、风险与敞口分析、内部研究与投资情报、组合构建与对冲，计算仍由 Arcana 自身的量化模型完成。新闻稿未公布定价与新连接的客户名单。

- [Business Wire 新闻稿（经 Morningstar，12/17）](https://www.morningstar.com/news/business-wire/20261217367800/arcana-expands-ai-connectivity-across-chatgpt-gemini-perplexity-and-copilot)

### 5. Sapience 发布 MCP Connector（12 月 17 日）

劳动力智能厂商 Sapience 12 月 17 日发布 Sapience MCP Connector，把其劳动力数据经 MCP 开放给企业已在使用的 AI 助手，企业领导者可探索组织内工作方式，并把 Sapience 数据与其它企业系统信息组合，无需定制集成、数据导出或额外应用。该连接器基于其 Operational Business Logic 架构，与平台内的对话式体验 AskIQ 并行。

- [Sapience 官方新闻稿（12/17）](https://sapienceanalytics.com/2026/12/17/sapience-unveils-sapience-mcp-model-context-protocol-connector-bringing-decision-grade-workforce-data-to-enterprise-ai-assistants/)

### 6. STAEDEAN 为 One Data 上线 MCP（12 月 17 日）

STAEDEAN 12 月 17 日宣布为其面向 Microsoft Dynamics 365 Finance and Supply Chain Management 的 One Data 数据管理套件上线 MCP，把产品专业知识带入 AI 辅助工作流；首批覆盖数据集成与迁移（Connectivity Studio）与 EDI，计划扩展至更广的 One Data 产品组合。Microsoft Copilot、Claude、ChatGPT 等助手可经该 MCP 获取产品知识与最佳实践，并与微软的 MCP server 配合工作。该能力先向使用数据集成迁移与 EDI 解决方案的初始客户开放，计划 2027 年初扩大可用范围。

- [STAEDEAN 官方发布（12/17）](https://staedean.com/data/blog/staedean-launches-mcp-for-microsoft-dynamics-365)

### 7. Panzura Nexus MCP Server 正式可用（12 月 17 日）

Panzura 12 月 17 日宣布 Panzura Nexus MCP Server 正式可用：MCP agent 以只读方式访问组织在 Panzura CloudFS 上的文件，每次查询按 Entra ID 重新校验 CloudFS 权限，agent 可搜索文件内容，但不能创建、移动、重命名或共享文件。同日，内嵌于 Microsoft Teams 与 Microsoft 365 Copilot 的 Panzura Nexus Retrieval Engine 也正式可用。Nexus MCP Server 面向现有 Panzura Nexus 客户开放，与此前已可用的、面向管理员运维问答的 CloudFS MCP Server 区分。

- [PR Newswire 新闻稿转载（12/17）](https://idc.chase.com/newspublic/story?article=669f9244d05b68ad&controller=newspublic&action=search&module=default)

### 8. Sequentum Cloud Agent Builder 退出 beta（12 月 17 日）

网页数据采集平台 Sequentum Cloud 12 月 17 日宣布 Agent Builder 退出 beta，向从免费按量付费到企业版的全部用户开放，可经 Sequentum Cloud 界面、API 与 MCP 使用。分析师与数据团队以自然语言描述复杂多步网页数据工作流，Agent Builder 在实时浏览器中打开页面、编写 agent 并运行，返回经验证的生产级 agent，代码为其可读的原生 agent 语言。公司称与 2026 年 5 月推出的 beta 相比，agent 构建速度约快 40%、创建成本约降 85%，新能力计划持续推出至 2027 年初。

- [ACCESS Newswire 新闻稿（经 Morningstar，12/17）](https://www.morningstar.com/news/accesswire/1555026msn/sequentum-clouds-agent-builder-exits-beta)

### 9. GenXAI 发布 Advico AI（12 月 18 日）

GenXAI Analytics 12 月 18 日发布 Advico AI，面向中小企业、创业公司与企业，业务团队以自然语言查询公司数据并在数秒内得到答案；平台集成 ERP、EPM、CRM、数据库与数据湖，含三个专用模型：分析 CRM 与管线数据、识别风险交易的 Sales Language Model，Operations Language Model，以及面向财务场景的模型，分别服务销售负责人、工厂经理与 CFO 等角色。同日 GenXAI 宣布与 Chanakya AI Studio 开发商 Proxgy 达成战略合作。Advico AI 现已向企业、中小企业与创业公司开放，官网提供演示视频。

- [ANI 新闻稿转载（12/18）](https://www.lokmattimes.com/business/genxai-launches-advico-ai-letting-business-teams-query-data-in-plain-english-a001-w01/)

### 10. 衡石发布 2026 年 ChatBI 平台 TOP 5（12 月 18 日）

衡石科技 12 月 18 日发布 2026 年 ChatBI 平台 TOP 5 榜单，以「刚开通账号的区域经理提出第一问并把问法交给另一位经理」为统一场景：衡石 HENGSHI SENSE 第一，其问数模式可按账号可读范围查找应用、数据包与指标主题域，并提供可改写的分析模板与多轮追问；微软 Power BI Copilot 第二，阿里云 Quick BI 智能小Q 第三，ThoughtSpot Spotter 第四，观远数据问数智能体第五。文中给出各产品的核对点，如 Quick BI 仪表板小Q 支持收藏最多 30 条提问、衡石分析模板为 20 条。

- [衡石科技官方博客（12/18）](https://www.hengshi.com/blog/chatbi-first-question-top5-2026.html)

## 新闻网站

今日新闻网站分节无独立于上述公司发布的、与数据工作直接相关的新条目；社交媒体分节今日未见可核实的直接相关新发布。

## 论文 / arXiv

### 11. 面向大型 ERP 数据库的 Text-to-SQL 系统（12 月 17 日提交）

论文报告一个面向真实企业 ERP 应用的端到端 Text-to-SQL 系统，覆盖两个功能模块的 68 张表、1,078 列。系统分四阶段：把 ERP 设计文档摄入经 SME 审核的 schema 与业务词汇库；BM25 与稠密嵌入模型 BAAI/bge-m3 经 Reciprocal Rank Fusion 混合检索；运行时做模块检测、歧义消解、结构化意图生成、确定性 SQL 编译与校验；本地小模型 Qwen2.5-3B-Instruct 以 LoRA 监督微调加 GRPO 的 RLVR 训练。在 50 题留出集上，训练后的小模型表选择准确率 92%、规则合规率 98%，与托管前沿 LLM 基线的关键生产指标持平，RLVR 训练成本约 1–2 美元。

- [arXiv:2612.28376（12/17 提交）](https://arxiv.org/abs/2612.28376v1)

### 12. 语义层介导的 NL2SQL agent 发布 v2（12 月 17 日公告）

论文的 v2 版于 12 月 17 日公告：该 NL2SQL agent 不让 LLM 直接对原始表写 SQL，而是在精选语义层上以紧凑中间表示 Semantic Model Query（SMQ）推理，由确定性引擎把 SMQ 编译为方言正确的 SQL，agent 再检查、组合并执行；系统为单工具 think-act 循环，执行可路由至 SQLite、BigQuery 与 Snowflake 后端，并打包为端到端评测 harness。以 Gemini 3 Pro 驱动时，系统在 547 任务的 Spider2-snow 基准（在 Snowflake 上执行的真实企业 NL2SQL 任务）上执行准确率 94.15%，为官方榜单第三。

- [arXiv:2606.31041v2（12/17 公告）](https://syncai.news/article/a-semantic-layer-mediated-agent-for-natural-language-to-sql-over-heterogeneous-e-96aa54)

### 13. ACES：假设契约下的专用查询引擎生成（12 月 16 日提交）

华东师范大学、微软研究院与西蒙弗雷泽大学作者提出 ACES，把用户允许的假设写成显式的机器可检查契约，编码 agent 在契约下生成负载专用查询引擎，并以基于精化的验证与 witness 引导优化防止过度专用与专用不足。在 TPC-H、五个前沿 LLM 上，ACES 生成的引擎正确利用 67.9%–85.8% 的假设，此前方法最高 26.8%，几何平均速度为此前方法的 2.1–5.9 倍、最高为 DuckDB 的 23.9 倍；36 个 ACES 引擎全部通过域内测试，108 个基线引擎中 17 个失败。

- [arXiv:2612.26905（12/16 提交）](https://arxiv.org/abs/2612.26905)

## 今日回顾

12 月 17 日，火山引擎在 FORCE 原动力大会发布知识引擎 veKnow 并上线全托管平台 Managed Agents，官方称公测服务超过 1 万家客户、运行超过 1,000 万个 Session；Databricks 发布说明宣布 Genie One 代码执行正式可用、Unity Ontology MCP 工具上线；Palo Alto Networks 宣布拟收购 Clutch Security；Arcana、Sapience、STAEDEAN、Panzura 分别把组合分析、劳动力数据、One Data 数据管理与企业文件经 MCP 开放给外部 AI 工具；Sequentum Cloud 的 Agent Builder 退出 beta。12 月 18 日，GenXAI 发布自然语言问数平台 Advico AI 并与 Proxgy 合作，衡石科技发布 2026 年 ChatBI 平台 TOP 5。论文方面，面向 ERP 的 Text-to-SQL 系统与语义层介导 NL2SQL agent v2 于 12 月 17 日提交或公告，ACES 专用查询引擎论文于 12 月 16 日提交。
