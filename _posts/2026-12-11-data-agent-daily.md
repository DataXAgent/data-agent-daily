---
layout: post
title: "Data Agent Daily — 2026-12-11"
author: dad
date: 2026-12-11
image: "assets/images/covers/2026-12-11.svg"
description: "Databricks 12 月 10 日发布 Genie for Financial Services：五套 Context Engines 覆盖信用风险、财务与司库、反洗钱、承保与投资研究，经 Marketplace 提供，制造、零售与医疗版计划 2027 年 1 月跟进。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Databricks 12 月 10 日发布 Genie for Financial Services，Genie for Industries 首个产品：信用风险、财务与司库、反洗钱、承保、投资研究五套 Context Engines 经 Marketplace 提供，只读运行，制造、零售与医疗版计划 2027 年 1 月跟进；公司称金融客户逾 2,000 家、含十大全球系统重要性银行中的 9 家。
- Databricks Genie Code CLI 12 月 10 日 GA：本地终端 agent 支持 macOS、Linux 与 Windows，一次对话可编辑本地文件、查询 Unity Catalog 数据并部署工作区资源，无需单独模型订阅、共用 Genie 免费额度。
- Google Cloud 12 月 10 日发布 Cortex Framework 7.1：新增 Salesforce 与 SAP 数据产品和三类 BigQuery 对话式数据 agent 模板，agent 可注册到 Gemini for business 并以终端用户身份执行行列级安全；Operational Data Engine 同步开放预览申请。
- Google Looker 插件 12 月 10 日在 Antigravity Marketplace GA：agent 经 Looker 托管 MCP server 以用户自身权限查询 LookML 治理指标，托管 MCP 工具默认全部关闭、由管理员逐个启用。
- Google Data Cloud 12 月 10 日周报：Conversational Analytics 进入 Bigtable 与 Firestore Enterprise 公开预览，并给出无代码 BigQuery 数据 agent 的 CI/CD 与 AgentOps 蓝图。
- 千问办公 12 月 10 日上线餐饮版：打通淘宝闪购、客如云等经营平台，商家一句话可调数据、做分析、出方案；报道称 80 多个连接器、八大专家套件，单店深度分析案例从大半天压缩到 10–20 分钟。
- 百度智能云 12 月 10 日在广州发布企业智能体落地五级能力模型（L1 个人辅助至 L5 持续进化），百度搭子上线企业看板；披露企业客户数近一个季度环比增长 6 倍、覆盖 70 多个行业。
- 阿里 12 月 9 日宣布新设企业 AI 事业部（12 月 10 日报道）：整合千问办公、钉钉、Qoder 与瓴羊（企业数据智能）四条 B2B 线；报道称千问办公月活约 4,670.9 万、Qoder 服务超过 800 万用户。
- 火山引擎 EFS 12 月 10 日推出 Agentic Workspace：交付单位下移到目录级 Filespace，适配云沙箱与 AgentKit，提供可隔离、可共享、持久化的 agent 数据空间。
- Meta 12 月 10–11 日为商业 agent Muse 新增 Adobe、HubSpot、Airtable、Gusto、Hootsuite、Xero、Zendesk 集成；Muse for Small Business 在澳大利亚上线，发布、发送与支出须经业主批准。
- SAP Data Migration Acceleration by Palantir 12 月 11 日报道已 GA：结合 Palantir AIP 与 SAP Data Accelerator，面向向 SAP Cloud ERP 的大型复杂迁移，未给出具名客户或量化节省。
- Conduct 12 月 10 日完成 1 亿美元 B 轮、估值 13.5 亿美元：平台读取 SAP、Salesforce、Oracle 的定制代码、配置与文档建图并生成规格、代码与测试，公司称 2026 年以来收入增长 25 倍。
- Red Hat 12 月 11 日发布 Red Hat AI 3.6：MCP Gateway GA（筛查流量、校验访问、含 MCP server 生命周期管理），OpenShell 隔离 agent 执行进入技术预览。
- TCS 12 月 11 日在 AWS re:Invent 2026 推出面向美国医保公司的 Agentic AI 竞品情报：多 agent 模型整合政府医保计划的市场与竞品数据，持续生成产品、福利与报价情报。
- FDABench2（arXiv:2612.16865，12 月 10 日提交）：15 个企业级数据空间、742 条查询、84 个 workload 评测 data agent 学习能力；复用既有流程使工具调用减少 81%、成本降低 60%，含领域知识的经验使 13 个模型中 12 个准确率提升 15–28 个百分点。
- RECTHRY（arXiv:2612.16576，12 月 10 日提交）：假设驱动的推荐系统自主研究 agent，3 个公开基准各 250 次 trial 中在 2 个序列检索任务上超过所有 LLM-based agent 对照，已用于生产推荐模型。
- ExperienceReaderBench（arXiv:2612.16090，12 月 10 日提交）：384 对仅差一处细节的情境测 14 个模型；GPT-5.2 在明示规则时解对 78.9%，同一规则只给历史案例时仅 34.6%。
- Unity Catalog 0.8.0 于 12 月 10 日发布：新增 S3 兼容存储、GCS service-account key 凭据、可选 Open Policy Agent 授权、5 个新权限与 Spark 4.3 支持，更严格的权限检查改为默认开启。
- Dify 1.21.0 于 12 月 11 日发布：内置 MCP OpenAPI server、可选 A2A 1.0 External Agents、Chatflow Agent 护栏与日志 CSV 导出，含 5 处破坏性运维变更。

## 公司发布 / 官方博客

### 1. Databricks 发布 Genie for Financial Services：五套 Context Engines 只读运行（12 月 10 日发布，12 月 11 日报道）

Databricks 12 月 10 日推出 Genie for Financial Services，为 Genie for Industries 的首个产品，面向银行、保险与资本市场机构。五套 Genie Context Engines 分别覆盖信用风险、财务与司库、KYC 与反洗钱、承保与精算建模、投资研究，经 Databricks Marketplace 提供，配置好的 agent 在 Genie 内访问。引擎基于 Genie Ontology 与 Unity Catalog，把行业参考本体映射到机构自身的表与指标定义，不确定的匹配转交专家复核，指标可在 Unity Catalog 中修订，回答保留数据血缘与既有访问控制。五套引擎均为只读：agent 不能批准贷款、执行交易或提交可疑活动报告。Databricks 称其平台服务逾 20,000 家组织、金融客户逾 2,000 家，含十大全球系统重要性银行中的 9 家；JPMorgan Chase 的 CFO 团队与 Aon 为早期用户，Aon 称另有 20 多个 Genie Agents 在管线中。制造、零售、医疗与生命科学版计划 2027 年 1 月宣布。
- [Analytics Insight 新闻稿原文（12/11）](https://www.analyticsinsight.net/press-release/databricks-launches-genie-for-financial-services-context-engines-for-the-core-workflows-that-run-banks-insurers-and-capital-markets-firms)
- [FinTech Global 报道（12/11）](https://fintech.global/2026/12/11/databricks-bets-on-firm-specific-context-to-win-bank-ai/)

### 2. Databricks Genie Code CLI GA：本地终端 agent 共用 Genie 额度（12 月 10 日）

Databricks 12 月 10 日宣布 Genie Code CLI 一般可用，支持 macOS、Linux 与 Windows，一条命令安装。agent 在本地项目目录运行，可在一次对话中编辑本地文件、运行命令、查询 Databricks 数据并部署工作区资源，以用户自身身份执行，Unity Catalog 权限随之适用；本地文件编辑与命令运行在 Databricks 治理之外。计费与 Genie Code 相同、按量付费，共用每位用户每月的 Genie 免费额度与同一预算，无需席位或单独模型订阅，用量出现在 system.billing.usage 中（surface 标记为 GENIE_CODE_CLI）。该产品为 Designated Service，可用性取决于工作区区域与数据处理设置。Databricks 引述的基准称其通过 91% 的评分任务、token 用量约为两家未具名前沿竞品的一半；报道指出 Genie 为原生运行，竞品经 Databricks 工具带接入且不含 Genie MCP。注：Databricks 社区帖称 GA 日期为 11 月 18 日，与 12 月 10 日多家报道口径不一致。
- [Unite.AI 报道（12/10）](https://www.unite.ai/databricks-brings-genie-code-cli-to-general-availability/)

### 3. Google Cloud Cortex Framework 7.1：三类对话式数据 agent 模板（12 月 10 日）

Google Cloud 12 月 10 日发布 Cortex Framework 7.1，新增 Salesforce Sales/Service Cloud 与 SAP 财务、库存数据产品，并提供财务分析、销售与收入预测、入境物流风险三类 BigQuery 对话式数据 agent 模板。agent 可注册到 Gemini for business，以终端用户身份执行行列级安全。同期开放 Operational Data Engine 预览申请；客户 Myralis 称其供应链信息处理周期由一周缩至一天。
- [That's Neural 报道（12/10，引 Google Cloud Blog）](https://thatsneural.com/en/news/google-cloud-cortex-framework-7-1-adds-enterprise-data-agents-ode-preview-applications-open)

### 4. Google Looker 插件在 Antigravity GA：托管 MCP 工具默认全关（12 月 10 日）

Google Cloud 12 月 10 日将 Looker 插件在 Antigravity Marketplace 设为 GA。agent 经 Looker 托管 MCP server、以浏览器 OAuth 取得的用户自身权限查询 LookML 治理指标、建仪表盘并维护 LookML 项目。托管 MCP 工具默认全部关闭，由 Looker 管理员逐个启用。
- [Unite.AI 报道（12/10）](https://www.unite.ai/google-cloud-brings-governed-looker-workflows-to-antigravity/)

### 5. Google Data Cloud 周报：Conversational Analytics 扩至 Bigtable 与 Firestore（12 月 10 日）

Google Cloud Blog 12 月 10 日周报称，Conversational Analytics 进入 Bigtable 与 Firestore Enterprise 公开预览，支持自然语言查询、只读、临时处理；并给出无代码 BigQuery 数据 agent 的 CI/CD 与 AgentOps 蓝图：API 导出配置、Git 版本化、Cloud Build 环境晋升、Agent Registry 注册。同报称 Terrapinn 以 Looker 与 BigQuery 覆盖 400 多名员工、年省 10 万英镑以上。
- [AIQBench 报道（12/10，引 Google Cloud Blog）](https://aiqbench.com/en/news/items/what-s-new-with-google-data-cloud-ylo8mm)

### 6. 千问办公餐饮版上线：一句话调数据、做分析、出方案（12 月 10 日）

千问办公 12 月 10 日上线餐饮版，原生打通淘宝闪购、客如云等经营平台与 SaaS，商家一句话即可调数据、做分析、出方案。后续报道称其以 80 多个连接器覆盖堂食、外卖、团购、会员、供应链等环节，设经营、外卖、营销等八大专家套件，老乡鸡、古茗、霸王茶姬等已接入；案例中单店深度分析从大半天压缩到 10–20 分钟。
- [36氪快讯（12/10）](https://36kr.com/newsflashes/4105861377181191)
- [网易订阅报道（12/11）](https://www.163.com/dy/article/LDSN64KB0519AT9B.html)

### 7. 百度智能云发布企业智能体五级能力模型，百度搭子推企业看板（12 月 10 日）

百度智能云超级智能体大会 12 月 10 日在广州举行，发布 L1 个人辅助至 L5 持续进化的企业智能体落地五级能力模型。百度搭子上线企业看板并升级组织知识工程与 Agent API；披露企业客户数近一个季度环比增长 6 倍、近一个月增长 2.5 倍、覆盖 70 多个行业。同场与中国联通广州市分公司签约，共同推动百度搭子百万坐席落地广东，并发布工业、交通、政务、教育、医疗五大行业联合解决方案。
- [什么值得买转载稿（12/10）](https://post.smzdm.com/p/a70gnev9/)
- [新浪财经联通签约报道](https://t.cj.sina.com.cn/articles/view/1644983660/620c756c02001yyon)

### 8. 阿里新设企业 AI 事业部，瓴羊数据智能并入（12 月 9 日宣布，12 月 10 日报道）

虎嗅 12 月 10 日报道，阿里 12 月 9 日宣布在 ATH 事业群下新设企业 AI 事业部，整合千问办公、钉钉、Qoder 与瓴羊（企业数据智能）四条 B2B 线，由陈宇森统筹。中华网同日报道称千问办公月活约 4,670.9 万、Qoder 服务超过 800 万用户。
- [虎嗅报道（12/10）](https://www.huxiu.com/article/4912450.html)
- [中华网报道（12/10）](https://3g.china.com/act/news/10000169/20261210/50025545.html)

### 9. 火山引擎 EFS 推出 Agentic Workspace（12 月 10 日）

火山引擎存储 12 月 10 日发布 EFS Agentic Workspace，把交付单位从文件系统实例下移到目录级 Filespace，深度适配云沙箱与 AgentKit，提供可隔离、可共享、持久化的 agent 数据空间，统一管理权限与配额。
- [沙丘社区转载（12/10）](https://www.shaqiu.cn/tracking/product%3Avolcengine%3Aefs%3Aagentic-workspace%3A20261210)

### 10. Meta Muse 新增七个企业应用集成，小企业版在澳上线（12 月 10–11 日）

Meta 12 月 10–11 日为商业 agent Muse 新增 Adobe、HubSpot、Airtable、Gusto、Hootsuite、Xero、Zendesk 集成，此前已有 Shopify、Slack 等；并在每月 14.99 美元起的 Meta One 专业档测试更高用量与最高 20 席团队访问，现有订阅用户不加费。Muse for Small Business 同期在澳大利亚上线，可汇总运营、客户、内容与广告信息，发布、发送与支出须经业主批准。
- [NextHeadline 报道（12/11）](http://nextheadline.io/news/article/meta-expands-muse-ai-agent-with-adobe-and-hubspot-integrations/)

### 11. SAP 与 Palantir 数据迁移平台 GA（12 月 11 日报道）

SAP Data Migration Acceleration by Palantir 已作为 SAP Solution Extension 一般可用，结合 Palantir AIP 与 SAP Data Accelerator，面向向 SAP Cloud ERP 的大型复杂迁移，提供迁移规划、依赖分析、编排与验证的 AI 支持。报道未给出具名客户或量化节省。
- [Konsulteer 报道（12/11）](https://www.konsulteer.com/article/sap-and-palantir-make-ai-powered-data-migration-platform-generally-available)

### 12. Conduct 完成 1 亿美元 B 轮，估值 13.5 亿美元（12 月 10 日）

前 Palantir 员工创办的伦敦企业 IT agent 公司 Conduct 12 月 10 日宣布完成 ICONIQ 领投的 1 亿美元 B 轮，投后估值 13.5 亿美元，距 6 月 6,000 万美元 A 轮不到半年。平台读取 SAP、Salesforce、Oracle 的定制代码、配置与文档建图，并生成规格、代码与测试；公司称 2026 年以来收入增长 25 倍，含单笔逾 100 万美元的 Fortune 500 合同。
- [Sesamers 报道（12/10）](https://www.sesamers.com/funding/conduct-raises-100m-series-b-ai-enterprise-it/)

### 13. Red Hat AI 3.6：MCP Gateway GA（12 月 11 日）

Red Hat 12 月 11 日发布 Red Hat AI 3.6：MCP Gateway 一般可用，筛查流量、校验访问并含 MCP server 生命周期管理；OpenShell 隔离 agent 执行进入技术预览；llm-d 的批量推理与 prefill-decode 分离设为 GA 并扩展至 Amazon EKS。
- [IT-Online 报道（12/11）](https://it-online.co.za/2026/12/11/red-hat-brings-autonomous-ai-agents-under-enterprise-control/)

### 14. TCS 推出面向美国医保公司的 Agentic AI 竞品情报（12 月 11 日）

TCS 12 月 11 日在 AWS re:Invent 2026 推出 TCS Payer Competitive Intelligence，以多 agent 模型整合政府医保计划的市场与竞品碎片数据，为美国医保公司持续生成竞品产品、福利与报价的决策情报。
- [Deccan Herald 报道（12/11）](https://www.deccanherald.com/business/tcs-launches-agentic-ai-powered-payer-competitive-intelligence-for-us-health-insurers-4250630)

## 论文 / arXiv

### 15. FDABench2：评测 data agent 的学习能力（arXiv:2612.16865，12 月 10 日提交）

FDABench2 含 15 个真实企业级数据空间、742 条查询、84 个 workload，覆盖流程复用、数据空间理解、数据空间变化三类场景。13 个前沿 LLM、6 种 agent harness、4 种记忆机制的实验显示：复用既有流程使工具调用减少 81%、成本降低 60%；含领域知识的经验使 13 个模型中 12 个在 FDABench2-Lite 上准确率提升 15–28 个百分点。
- [arXiv:2612.16865](https://arxiv.org/abs/2612.16865v1)

### 16. RECTHRY：假设驱动的推荐系统自主研究 agent（arXiv:2612.16576，12 月 10 日提交）

RECTHRY 以显式假设驱动推荐系统自主研究，trial 分数用作强化或削弱假设的证据，而非直接决定探索方向。3 个公开基准各 250 次 trial 中，它在 2 个序列检索任务上超过所有 LLM-based agent 对照，在观看时长预测上保持竞争力；已用于生产推荐模型并找到带来性能提升的建模改动。论文被 NeurIPS 2026 Autonomous Machine Learning Research workshop 接收。
- [arXiv:2612.16576](https://arxiv.org/abs/2612.16576v1)

### 17. ExperienceReaderBench：模型能否应用给定的经验（arXiv:2612.16090，12 月 10 日提交）

该基准含 128 个虚构团队的 384 对仅差一处细节的情境，测 14 个模型。无记忆时无一运行超过 4.2%；GPT-5.2 在明示规则时解对 78.9%，同一规则只以历史案例给出时仅 34.6%（最高推理强度 32.3%）；相关案例被选中时最优模型可超过 90%。
- [arXiv:2612.16090](https://arxiv.org/abs/2612.16090v1)

## 开源 Release

### 18. Unity Catalog 0.8.0（12 月 10 日）

开源 Unity Catalog 发布 0.8.0，新增 S3 兼容存储（MinIO、Ceph、Vast、RustFS 等，支持本地与私有化部署）、GCS service-account key 凭据、可选 Open Policy Agent 授权、5 个新权限、Spark 4.3 支持与 geometry/geography 列类型。升级需显式执行数据库 schema 升级，更严格的权限检查改为默认开启。
- [发布说明（brickster.ai）](https://www.brickster.ai/releases/unitycatalog/unitycatalog/v0.8.0)

### 19. Dify 1.21.0（12 月 11 日）

开源 LLM 应用与 agent 平台 Dify 发布 1.21.0，内置 MCP OpenAPI server（个人 agent 可直接发现并调用工作区应用）、可选的 A2A 1.0 External Agents、Chatflow Agent 护栏（会话续接开关、单次运行工具调用上限）与应用和 agent 日志 CSV 导出。含 5 处破坏性运维变更；agent 控制面 token 未配置时相关路由以 HTTP 503 fail-closed。
- [升级指南（AIHot，引官方 release notes）](https://aihot.blog/en/blog/dify-1-21-0-upgrade-breaking-changes-mcp)

## 今日回顾

12 月 10 日 Databricks 发布 Genie for Financial Services，五套只读 Context Engines 覆盖信用风险、财务与司库、反洗钱、承保与投资研究，制造、零售与医疗版计划 2027 年 1 月跟进；同日 Genie Code CLI GA，本地终端 agent 共用 Genie 免费额度。Google Cloud 同日发布 Cortex Framework 7.1 与三类对话式数据 agent 模板，Looker 插件在 Antigravity GA，Conversational Analytics 扩至 Bigtable 与 Firestore。国内一侧，千问办公餐饮版 12 月 10 日上线，百度智能云发布企业智能体五级能力模型，阿里新设企业 AI 事业部并整合瓴羊，火山引擎 EFS 推出 Agentic Workspace。Meta 为 Muse 新增七个企业应用集成，SAP 与 Palantir 数据迁移平台 GA，Conduct 以 13.5 亿美元估值完成 1 亿美元 B 轮，Red Hat AI 3.6 将 MCP Gateway 设为 GA，TCS 推出医保竞品情报 agent。论文一侧，FDABench2 以 15 个数据空间、742 条查询评测 data agent 学习能力，RECTHRY 做假设驱动的推荐系统自主研究，ExperienceReaderBench 测模型应用历史经验的能力。开源一侧，Unity Catalog 0.8.0 与 Dify 1.21.0 先后发布。
