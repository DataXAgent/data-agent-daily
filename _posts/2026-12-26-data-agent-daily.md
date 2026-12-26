---
layout: post
title: "Data Agent Daily — 2026-12-26"
author: dad
date: 2026-12-26
image: "assets/images/covers/2026-12-26.svg"
description: "新浪财经 12 月 26 日报道阿里、腾讯、字节、百度相继调整独立智能体平台：百度文心智能体平台 12 月 31 日停运，腾讯元器用户迁往腾讯云 ADP，扣子企业版停止接新单，阿里云 JVS Claw 拟于 2027 年 3 月停服。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 新浪财经 12 月 26 日报道阿里、腾讯、字节、百度相继调整独立智能体平台：百度文心智能体平台将于 12 月 31 日停运、能力收拢至数字人产品「百度一镜」，腾讯元器用户迁移到腾讯云 ADP、QClaw 用户转到 WorkBuddy，字节扣子企业版停止接新订单、能力喂给豆包、飞书与 TRAE，阿里云 JVS Claw 拟于 2027 年 3 月停服、重心转向千问办公；IDC 数据称 2025 年中国智能体开发平台公有云软件收入约 2.5 亿元、私有化部署约 17.5 亿元。
- Tableau 官方新功能页列出 2026 年 12 月正式可用的一批功能：Tableau Next 的 Sales Insights App 在 Slack 中推送销售 KPI 简报并新增 Whitespace Dashboard，Semantic Model Builder 新增 Version History 与 Auto Save，Tableau Knowledge 新增 Conflict Resolution、UX 增强、Additional Metadata 与 Lineage & Impact Analysis，Data Apps 增强在 Tableau Cloud 与 Server 正式可用，Tableau Cloud Private Connect 新增 Azure 连接器、可私网连接 Azure 上的 Snowflake 与 Databricks。
- IDC 12 月 24 日发布中国 AI 云市场半年度跟踪，12 月 25 日多家媒体报道：2026 年上半年中国 AI 云市场规模 609.7 亿元、同比增长 123.0%，阿里占 32.7%、火山引擎占 20.1%、百度智能云占 9.3%，全市场 Token 调用量同比增长超 4 倍，近 50% 企业已在生产环境运行智能体；IDC 预计 2026 年全年该市场达 1,561.8 亿元、2030 年达 9,498.6 亿元。
- 腾讯云 12 月 25 日通过官方公众号介绍与 MiniMax 的沙箱合作进展：MiniMax 从 M2.5 迭代至 M4 期间在腾讯云上单日创建沙箱峰值超 1,000 万个、累计超十亿级，Agent Runtime 已实现 60 毫秒启动，异构镜像每分钟可创建 16 万个沙箱、同构镜像每分钟 60 万个，任务环境与 Harness 镜像解耦后维护量由 M×N 降至 M+N；腾讯云称已支持 Hy、MiniMax、阶跃星辰、面壁智能等 10 多家模型厂商的后训练。
- 帆软数据应用研究院近日正式发布《从问答到任务闭环：ChatBI 与 Data Agent 智能问数平台能力评估研究（2026）》，以交互形态、任务深度、可信机制、智能体能力、工程落地五维框架对照八家产品，并按云原生语义驱动、企业级智能体增强、平台生态智能体三类路线归类，报告不设排名、能力信息以厂商公开资料为限。
- AWS 机器学习博客 12 月 23 日刊出 Amazon Bedrock AgentCore 第三方 guardrails 实施指南：该能力已在 re:Invent 2026 正式可用，首批支持 Check Point、Netskope、Rubrik、SentinelOne Prompt Security 与 Zscaler 五家，检查覆盖提示、模型回复与工具交互，provider 无法返回结果时请求被拒绝（fail closed），CrowdStrike 为预告的后续支持。
- GitHub Advisory Database 12 月 24 日发布 WrenAI 旧版 GenBI Classic 0.29.2 的三项安全公告：wren-ai-service 的 get_ask_result 缺少认证（CVE-2026-159285，5.3 分）、wren-ui 的 run_sql 授权不当（CVE-2026-159286，5.3 分）、wren-ui 配置中硬编码加密密钥（CVE-2026-159284，4.3 分）；WrenAI 安全政策称 legacy/v1 分支已冻结、不再提供安全更新，三项问题无修复计划。
- Google DeepMind 联合多机构的智能体评测基准 MultiVerse（arXiv:2611.37957，11 月底公开）12 月 25 日被多家科技媒体集中报道：沙箱模拟 35 个真实服务、809 个工具与 796 道任务，12 款模型在 5 种执行外壳下共完成 71,280 次计分尝试，最佳组合 GPT 6 Astra 配 OpenHands 平均成功率 70.0%，开源权重最佳为 Kimi K3 配 OpenClaw 约 52.4%；需向用户追问缺失信息的多轮任务中 29.5% 的尝试未追问直接执行、其中仅 4.7% 猜对。
- arXiv 12 月 25 日前后新论文《The Ontology Bound》（arXiv:2612.40776）提出企业 LLM agent 评测的「本体界」：评测只能检出其本体能描述的 agent 错误；其开源工具 Evalogy 从类型化本体按固定规则派生测试套件并确定性打分，作者称在手写前任套件上 17 个模型臂中有 8 个达到 100% 严格 pass^3。
- arXiv 新论文（arXiv:2612.40372）报告一套企业混合数据分析框架：在 159 万条业务对话的生产部署中，离线把对话抽取为类型化列、查询时由数据引擎精确计算统计量，分类器对 99 个真实用户问题选对分析的比例为 93.9%，生成答案中 3,595 条数值声明的 99.2% 可溯源至引擎计算的统计量。
- arXiv 12 月 25 日新论文 BenchSage（arXiv:2612.40707）把一句话需求自动转成可执行 agent 基准：从 15 个领域的 1,167 篇基准论文与仓库中蒸馏出 269 个可复用技能，作者在编码与科学发现两类共 30 个自建基准上评测了 14 个求解模型。
- Data Mining Wire 12 月 26 日报道 arXiv 论文 BAP-SQL 的 12 月 23 日修订版（v3）：该方法把 text-to-SQL agent 的观测形成当作预算控制环节，在 BIRD 衍生基准上较匹配的监督微调基线高 3.4 与 3.6 个百分点、Token 消耗少 4.5% 与 5.0%，但在较大模型上优势减弱、在预算 L 下落后于 SQL-RL 基线，且不减少数据库本身的工作量。
- Hugging Face Daily Papers 12 月 25 日收录论文《Organizational AGI》（arXiv:2612.31967，12 月 19 日首投）：作者对 210 种 agent 架构与基准的跨系统分析称，生产 SQL 准确率从单查询的 91.2% 降至多查询工作负载的 21.3%，并报告结构适配后 OpenDGO 顺序准确率由 60.2% 升至 67.7%；数字为作者自报、未经独立复现。
- Omni 12 月 18 日的演示更新（12 月 25 日被 Sparkpulse 日报收录）包括：新增 Tableau 连接器实现 headless 使用 Omni，Blobby 在问题不被模型 Topic 覆盖时自动切换到探索模式查询原始表，agent 默认开启并在 AI 设置中提供 kill switch、基础角色可定制以限制 agent 访问范围。

## 公司发布 / 官方博客

### 1. Tableau 12 月新功能：Knowledge 冲突消解与血缘分析正式可用（2026 年 12 月）

Tableau 官方新功能页列出 2026 年 12 月正式可用（GA）的一批功能。Tableau Next 方面，Sales Insights App 的 Slack 简报、Whitespace Dashboard 与一键安装正式可用，简报自动深挖 pipeline health、配额完成率与停滞商机等销售 KPI，Whitespace Dashboard 按同类账户对比找出高倾向的交叉销售与增购机会；Semantic Model Builder 新增 Version History 与 Auto Save，Auto Save 把改动保持在待提交状态、Version History 提供可预览与一键恢复的不可变审计记录。Tableau Knowledge 方面，Conflict Resolution、UX 增强、Additional Metadata 与 Lineage & Impact Analysis 均在 Tableau Cloud+ 与 Tableau+ 正式可用：用户可让 Tableau Agent 查找并消解冲突或重复的计算、字段与业务偏好，血缘与影响分析用于追溯知识图谱资产来源并评估变更下游影响。Data Apps 增强在 Tableau Cloud 与 Server 正式可用，可用任意 AI agent 创建 Data Apps、在 Tableau Studio 继续编辑并嵌入其他应用；Tableau Cloud Private Connect 新增 Azure 连接器，客户可经专用私网连接 Azure 上的 Snowflake 与 Databricks，该功能为 Enterprise、Cloud+ 与 Tableau+ 客户的附加项。

- [Tableau 官方新功能页（12 月）](https://www.tableau.com/products/new-features?field_products_target_id=267&utm_source=chatgpt.com)

### 2. 腾讯云披露 MiniMax 沙箱规模：单日峰值超千万、60 毫秒启动（12 月 25 日）

腾讯云 12 月 25 日通过官方公众号介绍与 MiniMax 在大模型研发领域的合作进展，中关村在线、凤凰网同日报道。过去一年 MiniMax 从 M2.5 迭代至 M4，其在腾讯云上累计创建的沙箱规模超过十亿级、单日创建峰值超 1,000 万个。腾讯云对智能体运行环境产品 Agent Runtime 做了底层改造（并行无锁调度、轻量化网络架构、弹性块存储），称已实现 60 毫秒启动，异构镜像场景下每分钟可创建 16 万个沙箱、同构镜像场景下每分钟 60 万个；任务环境与 Harness（智能体执行框架）解耦后，两类镜像独立构建、运行时按需组合，维护量由 M×N 份降至 M+N 份，并支持快照分叉从任务中途复制环境并行探索。双方一年内围绕后训练完成 20 余项沙箱功能优化，Runtime 已适配 Harbor、SWE-Agent 等框架；腾讯云称目前已支持 Hy、MiniMax、阶跃星辰、面壁智能等 10 多家模型厂商开展大模型后训练。上述数字为腾讯云单方披露。

- [凤凰网报道（12/25）](https://feng.ifeng.com/c/8z93QK92Sml)
- [中关村在线报道（12/25）](https://pad.zol.com.cn/1288/12884819.html)

### 3. 帆软研究院发布 ChatBI 与 Data Agent 智能问数平台评估研究（近日）

帆软数据应用研究院近日正式发布《从问答到任务闭环：ChatBI 与 Data Agent 智能问数平台能力评估研究（2026）》，FineBI 官网知识库刊出全文。报告建立由交互形态、任务深度、可信机制、智能体能力、工程落地五维构成的评价框架，将八家代表性产品按云原生语义驱动、企业级智能体增强、平台生态智能体三类技术路线归类对照，其中企业级智能体增强路线包括 Smartbi 白泽 V5 与观远 BI，平台生态智能体路线包括阿里云 Quick 与 Salesforce Tableau。报告称其能力信息以厂商公开资料为限，不引用单一市场份额数据、不对具体项目落地效果作承诺，不设排名，仅提供可复核的评价要素与适配边界，供企业选型与 POC 验证参考。研究院同期还发布了《从 IT 开发到业务自助：自助式 BI 与智能经营分析平台能力评估研究（2026）》，以数据建模、自助探索、权限下放、搜索式问数、协同治理五维对照八家研究对象。

- [FineBI 官网原文](https://www.finebi.com/ai%e6%95%b0%e6%8d%ae%e6%99%ba%e8%83%bd/%e4%bb%8e%e9%97%ae%e7%ad%94%e5%88%b0%e4%bb%bb%e5%8a%a1%e9%97%ad%e7%8e%af%ef%bc%9achatbi-%e4%b8%8e-data-agent-%e6%99%ba%e8%83%bd%e9%97%ae%e6%95%b0%e5%b9%b3%e5%8f%b0%e8%83%bd%e5%8a%9b%e8%af%84%e4%bc%b0)
- [自助式 BI 评估研究（FineBI 知识库）](https://www.finebi.com/blog/paper/6b2dd17d207455ad8a2be945)

### 4. AWS 刊出 AgentCore 第三方 guardrails 实施指南（12 月 23 日）

AWS 机器学习博客 12 月 23 日刊出《Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore》。该能力已在 re:Invent 2026 正式可用（What's New 公告为 12 月 1 日），允许把企业已在用的安全厂商检查接入 AgentCore policy，覆盖提示、模型回复与工具交互，AgentCore policy 在选定 agent 动作执行前做一致的允许或拒绝决策。首批五家 provider 为 Check Point AI Guardrails、Netskope AI Guardrails、Rubrik Agent Cloud、SentinelOne Prompt Security 与 Zscaler AI Guard，CrowdStrike 为预告的后续支持；provider 无法返回结果（不可达、超时、凭据错误）时请求被拒绝。客户自带 provider 许可与凭据，API key 存入 AgentCore Identity；该功能在所有支持 AgentCore policy 的 AWS 区域可用，AWS GovCloud（US）除外。AWS 在文中注明合作伙伴声明为其自身说法、AWS 未独立验证其性能指标。

- [AWS What's New 公告（12/1）](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/)
- [AgentCore 发布说明](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)

### 5. Omni 12 月 18 日更新：Tableau 连接器与 agent 治理开关

Omni 官方演示页列出 12 月 18 日的一批更新，Sparkpulse 12 月 25 日日报收录。新增 Tableau 连接器，可 headless 使用 Omni；Blobby 的 research folding 把工具活动按逻辑类别分组；DeepSeek Fast Model 测试中称 LLM API 调用约快 3–5 倍；探索模式自动切换使 agent 在问题不被模型 Topic 覆盖时自行切换、直接查询原始表；agent 治理控制方面，agent 默认开启、AI 设置中提供 kill switch，基础角色可定制以把 agent 访问限制在管理员或小的自定义组。技能与上下文文件新增草稿版本，聊天中可查看实际运行的技能确切版本。

- [Omni 官方演示页（12/18）](https://docs.omni.co/demos/2026/20261218)

## 新闻网站

### 6. 阿里、腾讯、字节、百度相继调整独立智能体平台（12 月 26 日报道）

新浪财经 12 月 26 日刊载报道，汇总四家大厂近期的智能体平台调整。百度文心智能体平台将于 12 月 31 日 0 时停止运营，用户已创建的智能体、插件、工作流与知识库届时无法使用，相关能力收拢到数字人产品「百度一镜」；腾讯元器用户迁移到腾讯云 Agent Development Platform（ADP），办公自动化产品 QClaw 用户转到 WorkBuddy；字节扣子企业版停止接新订单，沉淀的智能体能力继续供给豆包、飞书与 TRAE；阿里云 JVS Claw 拟于 2027 年 3 月停服并留出过渡期，阿里把重心转向千问办公。报道引述 IDC 数据称，2025 年中国智能体开发平台软件收入公有云市场约 2.5 亿元、私有化部署约 17.5 亿元。百度平台停运一事本刊 12 月 25 日已收录，本条新增腾讯、字节、阿里三家的调整与承接安排。

- [新浪财经报道（12/26）](https://finance.sina.com.cn/stock/t/2026-12-26/doc-inkfmpum6051894.shtml)

### 7. IDC：中国 AI 云市场上半年 609.7 亿元、同比增 123%（12 月 24 日发布）

IDC 12 月 24 日发布《中国 AI 云市场半年度跟踪》，12 月 25 日多家媒体报道。2026 年上半年中国 AI 云市场规模 609.7 亿元、同比增长 123.0%，已接近 IDC 记录的 2025 年全年 684 亿元；阿里以 32.7% 份额居首，火山引擎 20.1%、百度智能云 9.3%，中国电信与中国移动分别为 5.3% 与 5.0% 进入前五，华为占 5.0%，其他厂商合计 22.7%。IDC 称上半年全市场 Token 调用量同比增长超 4 倍，近 50% 企业已在生产环境运行智能体；其预计 2026 年全年该市场达 1,561.8 亿元，2030 年达 9,498.6 亿元，2026–2030 年复合增长率 57.0%。

- [Valen News 报道](https://valen.news/en/articles/537845802/)

### 8. WrenAI 旧版 GenBI 三项安全公告，冻结分支无修复计划（12 月 24 日）

GitHub Advisory Database 12 月 24 日发布针对 WrenAI 旧版 GenBI Classic 0.29.2 的三项安全公告，My2Cents 12 月 25 日安全日报收录：wren-ai-service 的 get_ask_result 缺少认证、可经 query_id 参数未授权获取查询结果（CVE-2026-159285，中危 5.3 分）；wren-ui 的 run_sql API 授权不当（CVE-2026-159286，中危 5.3 分）；wren-ui 的 Apollo server 配置文件中存在硬编码加密密钥（CVE-2026-159284，低危 4.3 分）。WrenAI 安全政策称保存在 legacy/v1 分支（tag v1-final）的历史 GenBI 应用在冻结后不再获得安全更新，三项问题均无修复计划。

- [My2Cents 安全日报（12/25）](https://www.my2cents.ai/news/2026-12-25-security/)

### 9. MultiVerse 基准 12 月 25 日被集中报道：追问成功率 50.5%、猜测 4.7%

Google DeepMind 联合多机构发布的 AI 智能体评测基准 MultiVerse（论文 arXiv:2611.37957 于 11 月底公开）12 月 25 日被多家科技媒体集中报道。该基准在沙箱中模拟 Gmail、Slack、Stripe、Salesforce、GitHub 等 35 个真实服务与 809 个工具，共 796 道任务（396 道公开验证、400 道隐藏测试），评测 12 款模型（9 个闭源、3 个开源权重）在裸循环加 Hermes、OpenCode、OpenHands、OpenClaw 共 5 种执行外壳下的表现，每种配置跑 3 次、共 71,280 次计分尝试。论文口径下最佳组合为 GPT 6 Astra 配 OpenHands，平均成功率 70.0%；开源权重最佳为 Kimi K3 配 OpenClaw，约 52.4%。需向用户追问缺失信息的多轮任务中，29.5% 的尝试未追问直接执行、其中仅 4.7% 猜对，而追问的同类任务成功率为 50.5%；带行为指令的任务中 30.6% 的失败属于任务做对但违反行为规矩；同一任务跑三次，32.6% 的任务至少有一次结果与其余两次不同。论文列出的局限包括服务为按官方文档实现的模拟环境、用户模拟器与裁判均为 Gemini 系列模型、排行榜为自报制且暂无人类基线。

- [孙晓宇解读（12/26）](https://www.sunxiaoyu.com.cn/post/226.html)
- [Nova Upinel Chow 报道（12/26）](https://upinel.com/2026/12/26/google-deepmind-multiverse-agent-benchmark-december-2026/)

## 论文 / arXiv

### 10. The Ontology Bound：企业 agent 评测只能检出本体能描述的错误（arXiv:2612.40776）

arXiv 新论文《The Ontology Bound: Measuring What Evaluations of Enterprise LLM Agents Can Detect》（arXiv:2612.40776，cs.AI）提出「本体界」：企业数据上 LLM agent 的基准多为手写、饱和快且不声明能检出哪些错误，作者论证这一能力由评测所依据的本体固定——评测只能检出其本体能描述的 agent 错误。其开源工具 Evalogy 从结构、行为与治理的类型化本体按固定规则派生测试套件，生成带字段级血缘的合成组织，并确定性打分、为每次失败给出原因。作者称在手写前任套件上，17 个模型臂中有 8 个达到 100% 严格 pass^3，前九名之间无显著差异。论文共 16 页，注明已投 IEEE Transactions on Software Engineering。

- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.40776)
- [AIFeed 收录（12/26）](https://aifeed.cc/article/20261226/the-ontology-bound-measuring-what-evaluations-of-enterprise-llm-agents-can)

### 11. 企业混合数据分析框架：159 万条对话生产部署（arXiv:2612.40372）

arXiv 新论文（arXiv:2612.40372）报告一套面向企业混合数据的 LLM 增强分析框架：企业对话数据由非结构化转录文本附带结构化业务元数据构成，框架不在查询时检索文本，而是离线用 schema 约束的 LLM 分析逐条处理每段对话、把输出存为版本化、契约治理数据集中的类型化列；查询时 LLM 分类器把自由问题映射到分析与过滤条件，数据引擎精确计算每个统计量，LLM 只叙述给定的数字，框架还把问题路由到企业数仓上的约束 SQL 生成与分层邮件分析。在 159 万条业务对话的生产部署中，分类器对 99 个真实用户问题选对分析的比例为 93.9%，生成答案中 3,595 条数值声明的 99.2% 可溯源至引擎计算的统计量，而用其他查询的提示核对同一批声明时该比例为 40.7%；作者注明离线抽取本身的准确率未做评估。

- [EVOVX 收录（12/26）](https://evovx.org/news/2026/12-26/deriving-actionable-insights-from-hybrid-enterprise-data-an-llm-augmented/)

### 12. BenchSage：一句话需求自动生成可执行 agent 基准（arXiv:2612.40707，12 月 25 日）

arXiv 12 月 25 日新论文 BenchSage（arXiv:2612.40707）提出一条把一句话需求转成已验证 agent 基准的自治流水线：从 15 个领域的 1,167 篇已有基准论文与仓库中蒸馏出 269 个可复用技能，再据此构建基准。作者在编码与科学发现两类共 30 个自建基准上评测了 14 个求解模型，称 BenchSage 取得最高的任务区分度、分半信度与 LLM 裁判效度；在科学发现类基准上，脚本能干净运行，但 agent 跳过数据清洗或给出与自身输出矛盾的结论时会静默失败。

- [arXiv 原文](https://arxiv.org/abs/2612.40707)
- [Benchmark Radar 收录](https://benchmark-radar.org/records/arxiv/2612.40707/)

### 13. BAP-SQL 修订版：观测预算控制省 Token 4.5%–5.0%（12 月 23 日修订，12 月 26 日报道）

Data Mining Wire 12 月 26 日报道 arXiv 论文 BAP-SQL 的修订版：该论文首投于 2026 年 8 月 3 日，12 月 16 日出 v2、12 月 23 日出 v3。方法把工具型 text-to-SQL agent 的观测形成当作预算控制环节，agent 估计查询风险、在有帮助时改写 SQL 并把硬性支出上限交给执行层。作者在 BIRD 衍生基准上报告：较匹配的监督微调基线高 3.4 与 3.6 个百分点，Token 消耗少 4.5% 与 5.0%；评测覆盖通用 4B 模型、金融专用 FINER-SQL 4B 模型与代码专用 7B 模型，优势在较大模型上减弱、在预算 L 下落后于匹配的 SQL-RL 基线。论文同时明确该方法不减少数据库本身的工作量，只减少 Token 并提高受限条件下的成功率。

- [Data Mining Wire 报道（12/26）](https://dataminingwire.com/articles/bap-sql-cuts-agent-token-spend-by-5-while-lifting-sql-accuracy)

### 14. Organizational AGI：210 种架构分析称多查询 SQL 准确率 21.3%（HF 12 月 25 日收录）

Hugging Face Daily Papers 12 月 25 日收录论文《Organizational AGI: From Autonomous Agents to Self-Evolving Organizations》（arXiv:2612.31967，12 月 19 日首投），作者来自 NoetixAI Research 与 AIX Community，通讯作者在上海人工智能实验室与香港中文大学（深圳）。作者对 210 种 agent 架构与基准做跨系统分析，报告生产 SQL 准确率从单查询的 91.2% 降至多查询工作负载的 21.3%（Spider 1.0 单查询与 Spider 2.0 工作流口径），客服一致性在八次运行后降至 25.0% 以下，132 个月企业模拟的存活率仅 16.0%；其结构适配实验报告 OpenDGO 顺序准确率由 60.2% 升至 67.7%、FrontierScience-Research 由 31.66% 升至 53.33%。上述数字为作者自报，未经同行评审与独立复现。

- [AI Weekly 报道（12/25）](https://aiweekly.co/alerts/organizational-agi-paper-reframes-target-as-agent-institutions)
- [Tensor Journal 收录（12/25）](https://tensorjournal.com/en/research/organizational-agi-self-evolving-agent-organizations)

## 社交媒体

本节今日无可核实的新内容：监测名单内厂商与团队的 X、LinkedIn 等账号今日未见与数据代理直接相关的新发布，Databricks 12 月 25 日凌晨在 X 介绍 Unity Gateway Insights 一事本刊昨日已收录。

## 今日回顾

12 月 26 日，新浪财经报道阿里、腾讯、字节、百度相继调整独立智能体平台，百度文心智能体平台 12 月 31 日停运、腾讯元器迁往腾讯云 ADP、扣子企业版停接新单、阿里云 JVS Claw 拟于 2027 年 3 月停服。Tableau 列出 12 月正式可用的一批功能，包括 Knowledge 冲突消解与血缘分析、Next 语义模型版本历史；IDC 12 月 24 日发布的数据显示中国 AI 云市场上半年 609.7 亿元、同比增 123.0%。腾讯云 12 月 25 日披露 MiniMax 沙箱单日峰值超千万、Agent Runtime 60 毫秒启动；帆软研究院发布 ChatBI 与 Data Agent 智能问数平台评估研究；AWS 12 月 23 日刊出 AgentCore 第三方 guardrails 实施指南；Omni 12 月 18 日更新新增 Tableau 连接器与 agent 治理开关。安全与评测方面，WrenAI 旧版 GenBI 三项安全公告于 12 月 24 日发布且无修复计划，MultiVerse 基准 12 月 25 日被集中报道。论文方面，The Ontology Bound、企业混合数据分析框架、BenchSage、BAP-SQL 修订版与 Organizational AGI 五篇在 12 月 23–26 日间发布、修订或被收录。
