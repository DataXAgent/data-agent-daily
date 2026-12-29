---
layout: post
title: "Data Agent Daily — 2026-12-29"
author: dad
date: 2026-12-29
image: "assets/images/covers/2026-12-29.svg"
description: "人民大学、国家信息中心、北京智源人工智能研究院与清华大学团队的数据代理综述经 EurekAlert 于 12 月 28 日发布，综述系统分析 205 篇核心研究记录，给出 LLM 数据代理的操作性定义，原文 12 月 9 日刊于《Big Data Mining and Analytics》。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 人民大学、国家信息中心、北京智源人工智能研究院与清华大学团队的综述《LLM-Powered Data Agents》12 月 9 日刊于《Big Data Mining and Analytics》，EurekAlert 12 月 28 日发布新闻稿：综述系统分析 2020 年 1 月 1 日至 2026 年 7 月 31 日的 205 篇核心研究记录，另含 25 篇 2020 年前基础工作与 23 篇补充参考，把 LLM 数据代理定义为维持状态、规划数据动作、调用工具、观察有据反馈并能验证、修订、恢复或终止的目标导向系统。
- 阿里云百炼 12 月 29 日被报道上线五项自动化优化服务，覆盖提示词、Skills、记忆、知识库与模型微调，由其 Agent Evolution 系统驱动；报道援引 Arrakis Security 2026 年秋末对数千个企业生产智能体为期 12 周的跟踪，称 76% 的已启用智能体连续 60 天未运行任务、44% 闲置超过 180 天，NBA Chat 进化版得分高于 85、30 天前基线约 55；该报道为 AI 生成汇总，未见阿里云官方原文链接。
- 微软 Fabric Data Agent 的 Topics 与 Schema Object Descriptions 12 月在标准运行时 GA，Lab0 12 月 29 日核对 Microsoft Learn 后汇总：Topics 提供主题专属指引，Schema Object Descriptions 为 SQL 架构元素补业务上下文，同批 GA 的还有 Real-Time Dashboards 时间序列可视化；Entra Global Secure Access MCP Firewall 12 月进入公开预览，可按 Server URL 与工具级 Allow/Block 策略检查 MCP 流量。
- Tableau 官网 12 月新功能页列出多项 12 月 GA：Tableau Next 的 Sales Insights App、Semantic Model Builder 版本历史与自动保存、Q&A Calibration Bulk Upload 可用 CSV 批量上传问题与已验证答案为 agent 建准确率基准；Tableau Knowledge 的 Conflict Resolution 可由 Tableau Agent 在对话中查找并解决冲突或重复的计算、字段与业务偏好，12 月在 Tableau Cloud+ 与 Tableau+ GA。
- 衡石科技官网 12 月 29 日刊出 Data Agent 多智能体任务规划与工具调用治理排行榜（厂商自有站点）：文中称 HENGSHI SENSE 7.0 已于 2026 年 12 月正式发布，产品页面、浏览器 SDK 与 HTTP API 复用同一套 Data Agent Runtime，高风险操作前置确认并经服务端二次校验，任务只获短期委托授权；榜单把微软 Fabric Data Agent、瓴羊 Quick BI 智能小Q、观远数据、帆软 FineBI 列为其后四位。
- 思迈特 Smartbi 官网 12 月 29 日刊出智能问数平台选型文章（厂商自有站点）：称智能问数平台由语义层、数据模型等四层构成，白泽智能体数据决策分析平台基于指标模型与数据模型覆盖智能问数、归因分析、趋势预测、专家模式与智能报告，支持 MCP、A2A 协议扩展，文中引用中英人寿「中英知行」智能问数智能体案例，并称其服务 6000+ 企业客户。
- 帆软数据应用研究院两份评估研究 12 月 29 日被收录发布：一份面向央国企 Data Agent 与 AI 问数平台，选取八家代表产品按数字员工团队、技能沉淀、权限分级、指标中心与分阶段路径对照；另一份面向本地部署与私有化 Data Agent，选取七家代表产品按部署形态、数据驻留、资产继承、权限隔离与断网可用对照；两份均声明能力表述以厂商公开资料为限。
- Synoptek 12 月 29 日刊文对照微软 Fabric 与 Databricks 的 agentic data engineering：称 Fabric 数据工程 agent（Project Osmos）处理更宽泛的、基于书面规格的长时任务，Databricks Genie Code 生成并执行代码、开发流水线与仪表板并协助排查故障，两项能力 2026 年 12 月均为预览状态；文中称 Databricks 数据工程 AI agent 于 2026 年 3 月 11 日 GA。
- 独立博客 12 月 29 日刊文对照 Databricks Unity Ontology 与 Apache Ossie：Unity Ontology 12 月 16 日发布，在 Unity Catalog 内记录数据业务含义，任意 agent 可经 MCP 服务器查询；Apache Ossie 仓库已列 35 个转换器，覆盖 Snowflake、Power BI、dbt、Tableau 与 Databricks；作者注明 Unity Ontology 开源代码仍在原型分支，Ossie 在 Snowflake 与 Power BI 间往返测试曾丢失指标且访问规则不随之迁移。
- Cube Core v1.8.49 于 12 月 29 日发布：新增 Cube Store 作为数据源、Iceberg 表支持、Postgres 方言支持、rollups 中的 count_distinct_approx 与 Presto/Trino 驱动自定义请求头，并修复区间比较与 UTC 时间戳导入问题；Cube 为开源无头语义层，经 SQL、REST 与 GraphQL API 向 BI 工具与 AI agent 暴露指标定义。
- arXiv 12 月 29 日公布新批次：cs.DB 新提交 12 篇、cs.IR 新论文 23 篇；其中 AutoResearch-SQL（arXiv:2612.41495，cs.CL）评估 13 个 LLM 的提案与六个在每轮 384 GPU 小时预算内训练 Gemma 4 12B 的 agent，四个自适应规划 agent 均优于各自基线，一个 agent 经三轮迭代把 BIRD-dev 贪心执行准确率由 65.25% 提到 69.10%。
- arXiv cs.DB 12 月 29 日新批次另含共享 agent 记忆的实测记录：33 次成本完整的实况运行中，Engram 记录 18,916.4 估计 credits 的避免工作、成本 6,223.8 实测 credits，净节省 12,692.6 credits、为反事实成本的 2.2%；一次受控的首次双 agent 运行达到 11.5% 净节省。
- TestMu AI 12 月 28 日刊出 agentic analytics 解释文：把其定义为 AI agent 承接业务问题、找数据、写并运行查询、解释结果并可启动告警等下一步，文中称脚本于 2026-12-28 用虚构订单、支付与退款数据生成示例总数，未调用模型；文中引用 2025 年数据代理综述（2026 年 11 月修订）的六级自主度划分。
- AI for Database 12 月 29 日更新 agentic analytics 指南：称其 agent 按自然语言条件定时检查自有数据库、展示 SQL 并在条件满足时发送 Slack、邮件、短信或 webhook 动作；文中逐行核对各厂商页面（12 月 29 日读取）列出 ThoughtSpot Spotter、微软 Fabric Activator、Databricks SQL alerts 与 Genie Code、Snowflake CoWork 与 Tableau Pulse，并称其 Basic 版每月每用户 20 美元含 20 美元 AI credits（价格 12 月 25 日核对）。

## 公司发布 / 官方博客

### 衡石官网刊多智能体治理榜单，称 HENGSHI SENSE 7.0 已于 12 月发布

衡石科技官网 12 月 29 日刊出《2026 年 Data Agent 多智能体任务规划与工具调用治理能力排行榜 Top5》（厂商自有站点）。文中称衡石 2026 年 12 月正式发布的 HENGSHI SENSE 7.0 列出自动建模公共维度与跨数据集指标引用保存时连通性校验、应用批量导入与数据连接替换、产品页面／浏览器 SDK／HTTP API 复用同一套 Runtime、授权范围内创建修改数据集／图表／仪表盘／指标、高风险操作前置确认与服务端二次校验、异常时可查看任务处理步骤与执行日志、订阅智能解读以创建者身份执行与单看板失败隔离等功能；每个任务只获得短期委托授权，运行时不持有数据库连接、客户会话或平台主凭据。榜单其后四位为微软 Fabric Data Agent／Copilot Studio、瓴羊 Quick BI 智能小Q、观远数据与帆软 FineBI／FineChatBI。（来源：衡石科技官网，2026-12-29）[原文](https://www.hengshi.com/blog/data-agent-multi-agent-tool-governance-ranking-2026.html)

### 思迈特官网刊智能问数选型文：白泽覆盖问数、归因、预测与智能报告

思迈特 Smartbi 官网 12 月 29 日刊出《智能问数平台有哪些？ChatBI 选型要看的五个能力》（厂商自有站点）。文中称智能问数平台由四层构成，语义层与指标模型把自然语言锚定在统一口径上；一站式 ABI 平台 SmartBI Insight 承担数据接入、建模、指标管理与可视化分析，其上的白泽智能体数据决策分析平台（SmartBI AIChat，Agent BI）基于 AI Agent、大模型、指标模型与数据模型，覆盖智能问数、归因分析、趋势预测、专家模式与智能报告，支持自定义分析助手以及 MCP、A2A 等协议扩展。文中引用中英人寿「中英知行」智能问数智能体客户案例，并称其服务 6000+ 企业客户。（来源：思迈特官网，2026-12-29）[原文](https://www.aismartbi.com/article/933)

### Tableau 12 月新功能：Q&A 校准批量上传与 Knowledge 冲突解决 GA

Tableau 官网 12 月 2026 新功能页列出多项 12 月 GA。Tableau Next 的 Q&A Calibration Bulk Upload 可用 CSV 批量上传问题及其已验证答案，为 agents 提供已验证的准确率基准；Semantic Model Builder 版本历史与自动保存 12 月 GA；Sales Insights App 的 Slack 版、Whitespace Dashboard 与一键安装 12 月 GA。Tableau Knowledge 的 Conflict Resolution 让用户在对话中请 Tableau Agent 查找并解决冲突或重复的计算、字段与业务偏好，agent 可在单个资产内或跨知识图谱建议修改，12 月在 Tableau Cloud+ 与 Tableau+ GA。Tableau Data Apps 增强 12 月在 Tableau Cloud 与 Server GA，可用任意 AI agent 创建 Data Apps 并继续在 Tableau Studio 编辑。（来源：Tableau 官网，2026-12）[原文](https://www.tableau.com/products/new-features)

### 微软 Fabric Data Agent Topics 与架构描述 12 月 GA

Lab0 12 月 29 日核对 Microsoft Learn 页面后汇总：微软 Fabric 在 2026 年 12 月于标准运行时把 Data agent topics（主题专属指引）与 schema object descriptions（SQL 架构元素的业务上下文）带到 GA，同批 GA 的还有 Real-Time Dashboards 时间序列可视化，此前 11 月已 GA Eventstream Business Events 与 Advanced DAX 生成。同一汇总称 Entra Global Secure Access MCP Firewall 12 月进入公开预览，可经 TLS 检查与 Conditional Access 按 Server URL 与工具级 Allow/Block 策略检查 streamable HTTP 与 SSE 上的 JSON-RPC 2.0 MCP 流量；Microsoft MCP Server for IT Admins 暴露委托式 Entra 读写与 Intune 只读 Graph 操作。（来源：Lab0，2026-12-29 核对 Microsoft Learn）[原文](https://lab0.ai/microsoft-entra-mcp-firewall-graph-mcp-server-it-admins-and-fabric-data-agent-topics-governance)

### Cube Core v1.8.49：Cube Store 作数据源、Iceberg 表支持

开源语义层 Cube Core v1.8.49 于 12 月 29 日发布。更新日志汇总显示该版新增 Cube Store 作为数据源、Iceberg 表支持、Postgres 方言支持、rollups 中的 count_distinct_approx，以及 Presto/Trino 驱动的自定义请求头，并修复区间比较与 UTC 时间戳导入问题。Cube 把指标、维度、连接与访问规则以代码定义一次，经 SQL、REST 与 GraphQL API 暴露给 BI 工具、定制应用或 AI agents。（来源：Cube 更新日志汇总，2026-12-29）[原文](https://megachangelog.com/changes/cube/v1-8-48-c661076)

## 新闻网站

### 阿里云百炼五项自动化优化服务被报道上线

e/acc 12 月 29 日报道称，阿里云在百炼平台上线五项自动化优化服务，覆盖提示词、Skills、记忆、知识库与模型微调，由其 Agent Evolution 系统驱动；该报道标注为 AI 根据报告生成、未附阿里云官方原文链接。报道援引 Arrakis Security 2026 年秋末报告，称其跟踪数千个企业生产 AI 智能体 12 周，发现 76% 的已启用智能体连续 60 天未运行任务、44% 闲置超过 180 天；与 NBA China 基于 Qwen 3.8-Max 共建的 NBA Chat 中，进化版得分高于 85、30 天前基线约 55。报道称 Agent Evolution 流水线收集完整在线执行轨迹、工具调用、决策分支与用户反馈，映射到客服或数据分析等预设目标，定位重复失败模式并归因，以驱动 harness 更新、进化样本数据集、领域微调与再评估。（来源：e/acc，2026-12-29，AI 生成汇总）[原文](https://e-acc.ai/story/4c0b59d0-805a-4f0a-b506-96b88d2e6f68)

### 帆软数据应用研究院两份 Data Agent 评估研究被收录

帆软数据应用研究院两份评估研究 12 月 29 日 14:23（北京时间）被产学研平台收录发布。《从试点探索到体系建设：央国企 Data Agent 与 AI 问数平台评估研究（2026）》选取八家代表产品，从数字员工团队、技能沉淀、权限分级、指标中心与分阶段路径五个维度对照，产品包括 DORA 朵拉、Smartbi 白泽 V5、Kyligence Zen 与衡石 HENGSHI SENSE 等。《从云端调用到数据不出域：本地部署与私有化 Data Agent 能力评估研究（2026）》选取七家代表产品，从部署形态、数据驻留、资产继承、权限隔离与断网可用五个维度对照，含 ThoughtSpot Agent、Dataiku、阿里云 Quick BI 与 Kyligence Zen 等。两份均声明为行业研究性质、能力表述以厂商公开资料为限、不对具体项目结果作出承诺。（来源：产学研平台收录帆软数据应用研究院，2026-12-29）[原文一](https://m.jscxyp.cn/qwer/wishes/9543.html) [原文二](https://m.jscxyp.cn/qwer/wishes/9542.html)

### Synoptek 对照 Fabric 与 Databricks 的 agentic data engineering

Synoptek 12 月 29 日刊文对照微软 Fabric 与 Databricks 的 agentic data engineering。文中称 Fabric 的数据工程 agent（以 Project Osmos 之名引入）处理更宽泛的、基于书面规格的长时任务，Notebook 中的 Copilot 支持交互式开发；Databricks Genie Code 是其数据工程与分析 AI agent，生成并执行代码、开发流水线与仪表板并协助排查故障。文中称两项能力 2026 年 12 月均为预览状态，Databricks 的数据工程 AI agent 于 2026 年 3 月 11 日 GA、其命令行版本随后推出。（来源：Synoptek，2026-12-29）[原文](https://dev.synoptek.com/insights/it-blogs/agentic-data-engineering-fabric-databricks/)

### 独立博客对照 Unity Ontology 与 Apache Ossie 的 agent 上下文

独立博客 12 月 29 日刊文对照 Databricks Unity Ontology 与 Apache Ossie。文中称 Unity Ontology 12 月 16 日发布，在 Unity Catalog 内记录数据对业务的含义，任意 agent 可经 MCP 服务器查询而非仅 Databricks 自有 Genie；Apache Ossie 是通用格式路线，指标在一个文件中描述一次再为各工具转换，仓库已列 35 个转换器，覆盖 Snowflake、Power BI、dbt、Tableau 乃至 Databricks 本身，Databricks 公告把 Ossie 列为 Unity Ontology 导入导出格式之一。作者注明尚未实测两者，并提醒 Unity Ontology 开源代码仍在原型分支、Ossie 在 Snowflake 与 Power BI 间往返测试曾丢失指标且访问规则不随之迁移。（来源：mrtinsjoao.com，2026-12-29）[原文](https://www.mrtinsjoao.com/blog/semantic-layer-agents-databricks-snowflake)

### TestMu AI 与 AI for Database 同日刊 agentic analytics 解释文

TestMu AI 12 月 28 日刊出《What Is Agentic Analytics?》，把 agentic analytics 定义为 AI agent 承接业务问题或目标、找到数据、写并运行查询、解释结果并可启动告警、报告或工单等下一步；文中称示例总数由脚本于 2026-12-28 用虚构订单、支付与退款生成，未调用模型，查询为人工写成 agent 可能产出的样子；文中引用 2025 年数据代理综述（2026 年 11 月修订）从 L0 手工到 L5 全自主的六级划分。AI for Database 12 月 29 日更新同题指南，称其 agent 按自然语言条件定时检查自有数据库、展示 SQL 并在条件满足时发送 Slack、邮件、短信或 webhook 动作，支持 PostgreSQL、MySQL、SQL Server、Oracle、MongoDB、Supabase、BigQuery 等；文中称各厂商页面于 12 月 29 日读取，列出 ThoughtSpot Spotter、微软 Fabric Activator、Databricks SQL alerts 与 Genie Code、Snowflake CoWork 与 Tableau Pulse，其 Basic 版每月每用户 20 美元含 20 美元 AI credits、Team 版每月每用户 50 美元含无限 AI 用量（价格 12 月 25 日核对）。（来源：TestMu AI，2026-12-28；AI for Database，2026-12-29 更新）[原文一](https://bookdemo-testmuai.com/learning-hub/agentic-analytics/) [原文二](https://www.aifordatabase.com/blog/what-is-agentic-analytics/)

## 论文 / arXiv

### 人民大学等团队综述给 LLM 数据代理下操作性定义

人民大学、国家信息中心、北京智源人工智能研究院与清华大学团队的综述《LLM-Powered Data Agents: A Comprehensive Survey on Large Language Models for Data Mining and Analytics》12 月 9 日刊于《Big Data Mining and Analytics》（DOI 10.26599/BDMA.2026.9020044），EurekAlert 12 月 28 日发布新闻稿。综述系统分析 2020 年 1 月 1 日至 2026 年 7 月 31 日的 205 篇核心研究记录，另含 25 篇 2020 年前基础工作与 23 篇补充参考；把 LLM 数据代理定义为「维持状态、规划数据动作、调用工具、观察有据反馈，并能验证、修订、恢复或终止的目标导向系统」。分类体系覆盖自主度、数据与任务范围、规划粒度、记忆、协调、工具接口、执行环境、验证、恢复、溯源与人工介入；作者称多数已部署系统仍是有界助手或受监督工作流，而非全自主数据科学家。团队成员包括 Zaiying Ma、Feng Zhang、Xiaoyong Du、Hang Su、Yulong Ao、Zhou Cao、Yuzhuo Li、Xiaoming Hu、Yonghua Lin 与 Jidong Zhai。（来源：EurekAlert 转发，2026-12-28）[原文](https://www.brightsurf.com/news/L592KR78/beyond-the-hype-researchers-establish-a-clear-operational-boundary-for-llm-powered-data-agents.html)

### AutoResearch-SQL：自适应规划 agent 三轮把 BIRD-dev 准确率提到 69.10%

arXiv 12 月 29 日新批次含 AutoResearch-SQL（arXiv:2612.41495，cs.CL，作者 Rongguang Wang、Zheng Wang、Yewen Wang、Tao Sheng、Sujith Ravi、Dan Roth）。该工作研究 LLM agent 能否有效做 text-to-SQL 模型改进决策，流程覆盖文献综述到模型评估；评估 13 个 LLM 的提案，并比较六个在每轮 384 GPU 小时预算内训练 Gemma 4 12B 的 agent，以同一推理流程下调优模型与基座的 BIRD-dev 训练增益计量。结果称提案质量本身不能可靠预测训练结果，固定计划下两个评分最高的提案都产出低于基线的模型；四个自适应规划 agent 均优于各自匹配基线；一个 agent 用先前 BIRD-dev 结果与错误分析经三轮迭代把最终准确率由 65.25% 提到 69.10%。（来源：arXiv，2026-12-29 公布）[原文](https://arxiv.org/abs/2612.41495)

### arXiv 12 月 29 日新批次：cs.DB 12 篇新提交、cs.IR 23 篇新论文

arXiv 12 月 29 日（周二）公布新批次，cs.DB 新提交 12 篇、cs.IR 新论文 23 篇，另有 cs.IR 交叉列 13 篇与替换 38 篇。cs.DB 新提交含共享 agent 记忆 Engram 的实测：33 次成本完整的实况运行中记录 18,916.4 估计 credits 的避免工作、成本 6,223.8 实测 credits，净节省 12,692.6 credits、为反事实成本的 2.2%，一次受控的首次双 agent 运行达到 11.5% 净节省，作者称共享 agent 记忆在复用具体、可验证且价值足以偿还检索与审查成本时有帮助。cs.IR 新论文含广告模型缩放技术报告 AMScale-D、短视频推荐的 GR-MARC、生成式推荐语义 ID 漂移基准 DriftSID-Bench 与深度研究购物 agent 基准 DeepShop 等。（来源：arXiv 新列表镜像，2026-12-29）[原文一](https://arxane.org/cs.IR) [原文二](https://geezervison.grok.me/view?url=https%3A%2F%2Farxiv.org%2Flist%2Fcs.DB%2Fnew)

## 社交媒体

今日无可核实的新内容：X、Instagram、Facebook、LinkedIn、Reddit 等社交平台在 12 月 28–29 日窗口内未见与数据代理直接相关、且能回到原文核实的新发布，检索命中的多为厂商榜单与解释文的二次传播。

## 今日回顾

今日条目包括：人民大学等团队综述分析 205 篇核心记录给 LLM 数据代理下操作性定义，阿里云百炼五项自动化优化服务被报道上线，微软 Fabric Data Agent Topics 与架构描述 12 月 GA，Tableau 12 月多项功能 GA 含 Q&A 校准批量上传与 Knowledge 冲突解决，衡石官网称 HENGSHI SENSE 7.0 已于 12 月发布，思迈特官网刊智能问数选型文，帆软数据应用研究院两份评估研究被收录，Synoptek 对照 Fabric 与 Databricks 的 agentic data engineering，独立博客对照 Unity Ontology 与 Apache Ossie，Cube Core v1.8.49 发布，arXiv 12 月 29 日新批次含 AutoResearch-SQL 与 Engram 共享记忆实测，TestMu AI 与 AI for Database 刊 agentic analytics 解释文；社交媒体今日无可核实的新内容。
