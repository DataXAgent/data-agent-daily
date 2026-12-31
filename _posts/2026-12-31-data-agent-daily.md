---
layout: post
title: "Data Agent Daily — 2026-12-31"
author: dad
date: 2026-12-31
image: "assets/images/covers/2026-12-31.svg"
description: "ThoughtSpot Cloud 27.1.0.cl 文档新增 Semantic Query 路径，可直接查询 Databricks Metric Views 原始视图、不再把指标公式复制成 ThoughtSpot 公式，文档未标注该路径 GA。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- ThoughtSpot Cloud 27.1.0.cl 发布说明（nl2sql.ai 12 月 30 日核对文档）新增 Semantic Query 路径：直接查询 Databricks Metric Views 原始视图，不再把指标公式复制转译成 ThoughtSpot 公式；原导入路径改称 Semantic Sync 并标注 GA，Semantic Query 未标注 GA，集成指南仍带 Early Access 说明。
- 帆软 FineBI 官网刊出《2026 年 Data Agent 产品推荐 TOP5》与《2026 国产 AI BI 阵营横评》（厂商自有站点，12 月 30–31 日被收录）：TOP5 列 FineBI Cloud、ThoughtSpot Spotter、Snowflake Cortex Analyst、阿里云 DataWorks Data Agent、Databricks Genie；横评引赛迪顾问称帆软 2026 年上半年以 23.2% 份额居中国 BI 与分析软件市场第一、客户超 43,000 家。
- 衡石科技官网刊出指标平台跨入口对账一致性排行榜（厂商自有站点，12 月 30 日更新）：按指标定义同源、身份与过滤一致、缓存与批次可冻结、差异可定位复算、维护成本五项评测，榜首为 HENGSHI SENSE，帆软 FineBI 列第五；文中复述 SENSE 7.0 于 2026 年 12 月正式发布。
- MakeChart 12 月 30 日核对厂商页面刊 ThoughtSpot 替代品对照：ThoughtSpot Essentials 每用户每月 25 美元起、含 AI 智能体的 Pro 50 美元起（年付）；Databricks Genie 无席位费、按用量计费，Genie One 与 Genie Agents 的 AI 用量对具名用户免费至 2027 年 1 月 31 日；Sigma Assistant 含在最低档 View 许可中。
- Tekenza 12 月 30 日读取各厂商官网与定价页刊无代码分析工具对照：ThoughtSpot Essentials 25 美元起，Sigma 为定制报价、其工作簿在 Snowflake 等数仓实时数据上运行，Hex 编辑席位 36 美元起。
- 百度文心智能体平台（AgentBuilder）按 12 月 16 日停服公告于 12 月 31 日 0 点停止独立运营，平台上创建的智能体、插件、工作流与知识库全部无法使用，相关能力已整合至数字人平台「百度一镜」；12 月 31 日多家站点复述该停服时点，并提及腾讯元器 11 月 9 日、QClaw 12 月 24 日已关闭，阿里 JVS Claw 计划 2027 年 3 月下线。
- Google Cloud Data Cloud Agent 免费试用期至 12 月 31 日结束：Data Science Agent、Data Engineering Agent 与 Conversational Analytics Agent 试用后按每百万输入 token 3 美元、输出 token 20 美元计费，另加 BigQuery 计算费用；data insights 已于 10 月 27 日开始计费。
- arXiv 新论文 SQLAct（arXiv:2612.47759，12 月 30 日提交，作者含 Michael Cafarella、Samuel Madden）：把网站建模为虚拟表、智能体每步只发出一条 SQL，WebArena 与 WebChoreArena 共 1,344 个任务、5 个 LLM 上成功率最高高出最强基线 5.2 个百分点，速度快 2.5–3 倍、成本低至五分之一。
- arXiv 新论文 Semantic-Agent（arXiv:2612.47277，12 月 29 日提交、12 月 31 日被多家站点报道）：开源本体工程框架提供 64 个工具、CLI、预定义工作流与 6 个智能体，Claude Haiku 5.5 在 28 项任务 139 次运行中通过 132 次，OAEI 2026 Anatomy 赛道 F1 0.955、Digital Humanities 赛道平均 F1 0.81。
- arXiv 新论文 CoEMA（arXiv:2612.45872，12 月 29 日提交、12 月 30 日公布）：在线数据代理用反事实归因与回放验证从延迟稀疏反馈提取学习信号，技能与学习环境双向共进化，实验称取得最佳平均准确率且适应技能可迁移到训练外漂移模式。
- arXiv 新论文 AutoResearch-SQL（12 月 24 日提交、12 月 29–31 日被报道）：13 个 LLM 写研究提案、6 个智能体在每轮 384 GPU 小时预算内训练 Gemma 4 12B 做 text-to-SQL，允许中途修订计划的 4 个智能体全部超过各自基线，一例三轮迭代后 BIRD-dev 准确率由 65.25% 提到 69.10%。
- nl2sql.ai 12 月 30 日报道一个 LangGraph text-to-SQL 原型：Qwen2.5-Coder-7B 在 BIRD Mini-Dev 498 题中答对 265 题（53.2%），单提示基线答对 224 题（45.0%），智能体平均每题调用模型 9.84 次、耗时 46.74 秒。

## 公司发布 / 官方博客

### ThoughtSpot 新增 Semantic Query：直接查 Databricks Metric Views

ThoughtSpot Cloud 27.1.0.cl 发布说明记载了使用 Databricks Metric Views 的新路径，nl2sql.ai 12 月 30 日核对文档后报道。原有导入流程把 Databricks YAML 中的公式转译为 ThoughtSpot Modeling Language（TML），分析师可在 ThoughtSpot 内查看或修改，现行指南把该选项称为 Semantic Sync，设置界面显示为「Model on underlying data」，查询走标准 SQL。新选项 Semantic Query 在界面显示为「Model on Metric View directly」：ThoughtSpot 仍创建带列、描述与上下文的模型，但查询原始语义层、不重建指标公式。发布说明把转译式集成标注为 GA，Semantic Query 单独列出、未带 GA 标注；集成指南仍有指向支持团队的 Early Access 说明，未把该标注明确归到 Semantic Query。报道建议迁移前先用一个受治理指标在相同粒度与过滤条件下对比两条路径结果，并确认实例已启用直接查询选项。（来源：nl2sql.ai 核对 ThoughtSpot 文档，2026-12-30）[原文](https://nl2sql.ai/news/thoughtspot-databricks-metric-views-semantic-query-versus-sync)

### 帆软官网刊 Data Agent TOP5 与国产 AI BI 横评

帆软 FineBI 官网刊出两篇选型文（厂商自有站点，12 月 30–31 日被收录）。《2026 年 Data Agent 产品推荐 TOP5》按可信问数、主动分析、场景落地三项列五款产品：FineBI Cloud（分析 Agent 与场景 Agent、三级溯源）、ThoughtSpot Spotter、Snowflake Cortex Analyst、阿里云 DataWorks Data Agent、Databricks Genie，并称信息基于公开资料与各产品官方披露。《2026 国产 AI BI 阵营横评》对照帆软 FineBI、永洪 Yonghong、思迈特 Smartbi、观远数据五维度，援引赛迪顾问 2026 年上半年数据称帆软以 23.2% 市场份额连续九年居中国商业智能与分析软件市场第一，客户超 43,000 家、开发者用户 185 万；文中称 FineBI Cloud 提供分析 Agent 与场景 Agent，支持自然语言取数、归因、报告生成与主动预警。两文均声明不构成采购建议。（来源：FineBI 官网，2026-12-30 至 12-31 收录）[原文一](https://www.finebi.com/ai%e6%95%b0%e6%8d%ae%e6%99%ba%e8%83%bd/2026-%e5%b9%b4-data-agent-%e4%ba%a7%e5%93%81%e6%8e%a8%e8%8d%90-top5%ef%bc%9a%e5%9b%bd%e5%86%85%e5%a4%96%e4%b8%bb%e6%b5%81%e4%bc%81%e4%b8%9a%e7%ba%a7%e5%88%86%e6%9e%90-agent-%e5%85%a8%e7%bb%b4%e5%ba%a6) [原文二](https://www.finebi.com/ai%e6%95%b0%e6%8d%ae%e6%99%ba%e8%83%bd/2026-%e5%9b%bd%e4%ba%a7-ai-bi-%e9%98%b5%e8%90%a5%e6%a8%aa%e8%af%84%ef%bc%9a%e5%b8%86%e8%bd%af%e3%80%81%e6%b0%b8%e6%b4%aa%e3%80%81%e6%80%9d%e8%bf%88%e7%89%b9%e3%80%81%e8%a7%82%e8%bf%9c%ef%bc%8c)

### 衡石官网刊指标平台跨入口对账排行榜

衡石科技官网刊出《2026 年指标平台跨入口对账一致性能力排行榜 Top5》（厂商自有站点，12 月 30 日更新）。文中以同一指标从看板、问数、接口等入口取数结果不一致为题，按五项评测：指标定义与粒度入口间是否同源、身份与过滤及授权范围是否一致、缓存与批次等可比条件能否冻结、差异能否定位并复算、跨入口维护成本。榜单列 HENGSHI SENSE 第一、帆软 FineBI 第五；文中复述 HENGSHI SENSE 7.0 于 2026 年 12 月正式发布，功能含自动建模公共维度、跨数据集指标引用保存时连通性校验、产品页面／浏览器 SDK／HTTP API 复用同一套 Runtime、高风险操作前置确认与服务端二次校验；FineBI 一节称其指标中心与语义层组织定义、口径、权限与血缘，FineChatBI 提供可信查数、连续问答、图表与归因。（来源：衡石科技官网，2026-12-30）[原文](https://www.hengshi.com/blog/metric-platform-cross-channel-reconciliation-ranking-2026.html)

## 新闻网站

### MakeChart 对照 ThoughtSpot 替代品：Genie AI 用量免费至 1 月 31 日

MakeChart 12 月 30 日核对厂商页面与文档刊出 ThoughtSpot 替代品对照。文中称 ThoughtSpot Essentials 每用户每月 25 美元起（年付）、有自然语言搜索但无对话智能体，含 AI 智能体的 Pro 50 美元起，AI 提问按 credits 计费、不限量为附加项；Databricks Genie 无席位费、按用量计费，Genie One 与 Genie Agents 的 AI 用量对具名用户免费至 2027 年 1 月 31 日；Sigma Assistant 提供自然语言提问并含在最低档 View 许可中，Sigma 在 Snowflake、Databricks、BigQuery、Redshift 实时数据上以电子表格界面分析。文中另称 Looker 与 Databricks 的免费 AI 推广均于 2027 年 1 月 31 日结束，ThoughtSpot 2026 年 11 月推出了在自有 AWS 或 Google Cloud 账户运行的版本、其中 Spotter 目前仅在 Google Cloud 提供。该文为第三方对照、非厂商发布，价格为页面核对值。（来源：MakeChart，2026-12-30 核对）[原文](https://www.makechart.co/blog/thoughtspot-alternatives/)

### Tekenza 刊无代码分析工具对照

Tekenza 12 月 30 日读取各厂商官网与定价页，刊出面向业务用户的无代码分析工具对照。文中称 ThoughtSpot 与 Sigma 适合用自然语言提问或电子表格视图分析数仓数据的团队：ThoughtSpot Essentials 每用户每月 25 美元起（年付），Sigma 为定制报价、工作簿在 Snowflake 等数仓实时数据上运行且不产生抽取副本，Hex 编辑席位 36 美元起、面向发布分析应用的数据团队。该文为第三方对照、非厂商发布。（来源：Tekenza，2026-12-30）[原文](https://tekenza.com/blog/best-no-code-analytics-tools-for-business-users/)

### 百度文心智能体平台 12 月 31 日 0 点停止独立运营

百度文心智能体平台（AgentBuilder）按其 12 月 16 日停服公告，于 12 月 31 日 0 点停止独立运营：平台上创建的智能体、插件、工作流、知识库及其他相关服务全部无法使用，相关能力已整合至数字人平台「百度一镜」。12 月 31 日多家站点复述该时点，其中 kdcube.tech 的当日简报同时提及腾讯元器已于 11 月 9 日关闭、QClaw 于 12 月 24 日关闭，阿里 JVS Claw 计划 2027 年 3 月下线；该平台 2024 年 12 月披露数据为 15 万家企业与 80 万名开发者。本条为已宣布停服时点的如期兑现，无新的事实增量。（来源：kdcube.tech，2026-12-31；停服公告为 2026-12-16）[原文](https://kdcube.tech/news/industry/ai/2026-12-31-news)

### Google BigQuery 数据智能体免费试用 12 月 31 日结束

Google Cloud 的 Data Cloud Agent 定价页显示，Data Science Agent、Data Engineering Agent 与 Conversational Analytics Agent 的免费试用期至 2026 年 12 月 31 日，试用后按每百万输入 token 3 美元、输出 token 20 美元计费，智能体运行的 BigQuery 作业另行计费；data insights 为例外，已于 10 月 27 日开始计费、11 月 2 日起分批推出。datastudios.org 此前核对 Google Cloud 定价页与文档后汇总上述价格与日期，并称 SQL 与 Python 代码辅助、data canvas 与数据准备不另收 Gemini 费用。（来源：datastudios.org 核对 Google Cloud 定价页；试用截止日为 2026-12-31）[原文](https://www.datastudios.org/post/gemini-in-bigquery-pricing-free-sql-assist-data-agents-per-million-tokens)

### LangGraph SQL 智能体在 BIRD Mini-Dev 答对 265/498

nl2sql.ai 12 月 30 日报道一个 LangGraph text-to-SQL 原型的公开日志：系统做 schema 上下文选择、多计划尝试、生成五条 SQL 候选、按执行结果分组并可尝试修复；同用 Qwen2.5-Coder-7B 时，智能体在 BIRD Mini-Dev 498 题中答对 265 题（53.2%），单提示基线答对 224 题（45.0%），逐题 CSV 显示智能体独对 53 题、独错 12 题、净增 41 题。智能体平均每题调用模型 9.84 次、耗时 46.74 秒；五条候选中至少一条命中的比例为 65.9%，高于最终输出的 53.2%。该结果为作者自有运行日志、非官方榜单。（来源：nl2sql.ai，2026-12-30）[原文](https://nl2sql.ai/news/langgraph-sql-agent-bird-mini-dev-41-net-passes)

## 论文 / arXiv

### SQLAct：智能体每步只发一条 SQL

arXiv 新论文《SQLAct: SQL as the Action Space for Web Agents》（arXiv:2612.47759，cs.AI／cs.DB，12 月 30 日提交，作者 Renjie Liu、Jinkun Lin、Ding Ding、Zhuohan Gu、Jinyang Li、Michael Cafarella、Samuel Madden）提出以 SQL 为动作空间的网页智能体：构建智能体为每个网站一次性生成 table spec，把网站建模为虚拟表并将 SQL 操作绑定到网站动作；运行时智能体循环中唯一动作是一条 SQL 语句，web SQL 引擎在真实网站上执行，带谓词下推、排序下推与增量重放等查询优化。WebArena 与 WebChoreArena 全部 1,344 个任务、5 个 LLM 上，SQLAct 每个模型都在两个基准取得最高成功率，最高高出最强基线 5.2 个百分点，速度快 2.5–3 倍、成本低至五分之一，代码已公开。（来源：arXiv，2026-12-30 提交）[原文](https://arxiv.org/abs/2612.47759v1)

### Semantic-Agent：64 个工具做本体工程，OAEI 两赛道超 2026 最佳系统

arXiv 新论文《Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents》（arXiv:2612.47277，cs.AI，12 月 29 日提交，作者 Puyu Wang 等 5 人，12 月 31 日被多家站点报道）发布开源框架：语言模型智能体在共享持久工作区内做本体探索、编辑与对齐，框架提供 64 个工具、CLI、预定义工作流与 6 个智能体，可经对话界面或 MCP 服务器供 Claude Code 等外部工具调用，也支持非交互流水线模式。用轻量现成模型 Claude Haiku 5.5 评测，28 项功能任务 139 次运行通过 132 次；OAEI 2026 本体匹配 Anatomy 赛道 F1 0.955（2026 最佳系统 0.951），Digital Humanities 赛道八个测试例平均 F1 0.81、开放权重模型 0.80（最佳系统 0.61）。源码在 GitHub 公开。（来源：arXiv，2026-12-29 提交）[原文](https://arxiv.org/abs/2612.47277v1)

### CoEMA：技能与环境双向共进化的在线数据代理

arXiv 新论文《CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation》（arXiv:2612.45872，cs.AI／cs.LG，12 月 29 日提交、12 月 30 日公布，作者 Fangfei Liu、Fan Liu、Jindong Han，单位含北京理工大学、港科大（广州）与山东大学）针对数据分布漂移下模型持续适应：延迟稀疏反馈掩盖单次更新贡献，真实漂移环境稀缺。CoEMA 用反事实归因与回放验证从延迟反馈提取可靠学习信号，用真实感校准与反馈驱动的环境生成扩展漂移场景，适应技能与学习环境在双向循环中共同进化。实验称 CoEMA 取得最佳平均准确率，学到的适应技能可迁移到训练中未见的漂移模式；摘要未给出具体准确率数字。（来源：arXiv，2026-12-29 提交）[原文](https://arxiv.org/abs/2612.45872v1)

### AutoResearch-SQL：能修订计划的智能体全部超过基线

arXiv 论文《AutoResearch-SQL: Evaluating LLM Agents for Text-to-SQL Model Improvement》（12 月 24 日提交，作者 Rongguang Wang 等 6 人，12 月 29–31 日被多家站点报道）让智能体自主完成 text-to-SQL 模型改进研究：13 个 LLM 写研究提案并由三个评判模型打分，6 个智能体在每轮 384 GPU 小时预算内微调 Gemma 4 12B，以 1,534 题的 BIRD-dev 执行准确率评分。排名最高的两个提案在智能体被要求照原计划执行时，产物模型反而低于基座 4.24 与 1.76 个百分点；允许看 GPU 成本与验证结果后修订实验时，该模式下测试的 4 个智能体全部超过各自匹配基线。一例三轮迭代后最终准确率由 65.25% 提到 69.10%，其未微调基座同期由 64.86% 提到 68.38%，作者称大部分变化来自同时施加于两者的推理技术（检索数据库值、标识符加引号、报错后修复一次）。（来源：arXiv，2026-12-24 提交；报道 2026-12-29 至 12-31）[原文](https://www.vibeleaderboard.ai/intel/63aa516e-7289-43b8-b5dc-701c82ac6955)

## 社交媒体

今日无可核实的新内容：X、Instagram、Facebook、LinkedIn、Reddit 等社交平台在 12 月 30–31 日窗口内未见与数据代理直接相关、且能回到原文核实的新发布，检索命中的多为厂商内容的二次传播与年末盘点。

## 今日回顾

今日条目包括：ThoughtSpot Cloud 27.1.0.cl 新增 Semantic Query 直接查询 Databricks Metric Views，帆软官网刊 Data Agent TOP5 与国产 AI BI 横评，衡石官网刊指标平台跨入口对账排行榜，MakeChart 与 Tekenza 对照 ThoughtSpot、Sigma、Hex 等工具的价格与计费，百度文心智能体平台 12 月 31 日 0 点停止独立运营，Google BigQuery 数据智能体免费试用 12 月 31 日结束，LangGraph SQL 智能体在 BIRD Mini-Dev 答对 265/498，arXiv 新论文 SQLAct、Semantic-Agent、CoEMA 与 AutoResearch-SQL 公布；社交媒体今日无可核实的新内容。
