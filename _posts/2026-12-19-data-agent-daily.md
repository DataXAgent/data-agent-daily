---
layout: post
title: "Data Agent Daily — 2026-12-19"
author: dad
date: 2026-12-19
image: "assets/images/covers/2026-12-19.svg"
description: "openJiuwen DataSwarm 在 BIRD-Interact 原始数据库综合榜以 49.43 分排名第一，查询任务 40.37 分、管理任务 69.00 分亦居首，600 项任务首题成功率 55.83%。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- openJiuwen DataSwarm 在 BIRD-Interact 原始数据库综合榜以 49.43 分排名第一（截至 12 月 13 日榜单条件，12 月 18 日报道），查询任务 40.37 分、管理任务 69.00 分亦居首，600 项任务首题成功 335 项、成功率 55.83%，连追问完成正确 207 项。
- Google Research 12 月 18 日发布实验性自主 agent 系统 Model Specializer，领域专家可用自有数据定制大模型，模拟评测中平均约 5 轮对话、1.5 小时内完成，13 个数据集上 98% 的情形正确定义问题、准备数据并推荐建模策略。
- OpenAI 12 月 18 日发布内部研究《Staying in the loop》：94 名研究者回答 540 道关于 Codex 决策的选择题，对其自评最重要的决策答对率 51%（随机猜测 33%），Codex 的研究设计决策量 4 月至 11 月增长 16 倍。
- Global Infinity 12 月 19 日发布面向企业 AI agent 工作流的 AI-Ready Data 与 Reusable Data Products 架构，以 MCP 数据服务把监管文件、海关阈值、宏观序列与公司披露转成带来源标记的机器可读数据产品，平台支持 14 种语言。
- Smartsheet 12 月 18 日为 ChatGPT for Marketing 发布 Smartsheet 与 Brandfolder 两款插件，分别连接实时营销计划与已批准品牌资产，底层为 Smartsheet MCP Server 与新建的 Brandfolder MCP Server。
- WrenAI 12 月 18 日发布 wren-v0.19.0，新增 Apache Pinot 数据源，并修复无视图、仅含 cube 的 manifest 在校验时漏检循环度量依赖的问题。
- Arena 12 月 18 日发布 Agent Arena 论文与两套数据集：Agent Arena 10k 含 10,000 条真实会话（32 个模型、16 家实验室），Agent Arena Alignment 含 300 条已确认的 agent 失对齐案例，并更新开源包 arena-rank。
- DigitalWell 12 月 18 日宣布完成对 AI 与数据咨询公司 Mosaic 的收购，交易价值 500 万欧元，Mosaic 团队全员留任并以「Mosaic, a DigitalWell Company」继续运营。
- Fusemachines 12 月 18 日在其招聘 agent 平台 HireFoundry.ai 内上线 Talent Acquisition Analytics，追踪招聘团队的 AI agent 采用、候选人筛选、面试 agent 使用与 AI 使用时长频次。
- 百度文心智能体平台宣布将于 12 月 31 日停止运营，相关能力整合至数字人业务「百度一镜」，蓝鲸新闻 12 月 18 日报道；百度曾于 2024 年底披露该平台有 15 万家企业与 80 万名开发者入驻。
- arXiv 论文 PRISM-DS（12 月 18 日公告）为数据科学 agent 建任务画像到技能检索的闭环，技能库含 4,421 项技能、蒸馏自 1,504 份获奖 notebook，DSBench 上以 GPT-5 驱动达 64.01% RPG，强基线为 54.99%。
- arXiv 论文 WeLA（12 月 18 日公告）提出面向本地个人 agent 的证据式架构，把分散的个人数据组织为可追溯到记录级的证据，在端侧上下文与记忆受限下支持跨源覆盖。
- arXiv 论文 Agent Arena（12 月 18 日公告）报告六个月随机对照试验：真实知识工作中随机分配 agent，竞争压力使前沿性能在模型发布后 2–6 个月内商品化，并释放 10,000 条 agent 轨迹数据集。

## 公司发布 / 官方博客

### 1. Google Research 发布 Model Specializer（12 月 18 日）

Google Research 12 月 18 日介绍 Model Specializer，一个实验性自主 agent 研究系统，让无机器学习背景的领域专家用自有数据定制大模型。系统在隔离沙箱中自动做数据检查、划分、指标选择与基线测试，再决定微调还是只优化提示；Processor、Researcher、Coder 三个 agent 构建流水线，独立 Auditor 核对每项宣称的改进是否与沙箱实际输出一致，不符直接否决。Google 用它定制 Gemini 3.1 Flash Lite 及 Gemma 3、MedGemma 等 4B 开放权重模型，模拟评测平均约 5 轮对话、1.5 小时内完成（最快约 45 分钟）；13 个数据集上 98% 的情形正确定义问题、准备数据并推荐建模策略，五项核心任务中 76% 的运行取得改进，开放权重模型平均 +11.7 个百分点、API 模型 +7.5 个百分点。评测为模拟环境，官方称真实可用性仍需前瞻研究，并开放早期访问报名。

- [Google Research 官方博客（12/18）](https://www.research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/)

### 2. OpenAI 发布 agent 监督内部研究（12 月 18 日）

OpenAI 12 月 18 日发布研究《Staying in the loop: Measuring human oversight of agent-mediated AI research》。研究用分类器处理 4 月 1 日至 11 月 30 日约 15 万个内部 Codex 上下文，剔除批量自动化工作流后，Codex 作出的研究设计决策量增长 16 倍，同期 Codex 流量增长 8 倍；决策按五级分类，从单个超参数到研究问题与方向。94 名研究者回答 540 道关于近期会话中 Codex 决策的选择题：43% 的情形表示不清楚 agent 做了什么，作答题目答对率 45%；对其自评最重要的决策（7 分制 7 分），不清楚比例降至 9%，答对率 51%，随机猜测为 33%，Codex 对这类决策的披露比例为 60%。研究者事后对约 6% 的决策提出异议，中位滞后 1.5 小时。OpenAI 注明问卷为事后回顾、许多实验风险较低、重要结果另有额外核查。

- [Reuters 报道（12/18）](https://www.reuters.com/technology/openai-says-its-researchers-often-cant-tell-what-their-ai-tools-decided-even-key-2026-12-18/)

### 3. Global Infinity 发布 AI-Ready Data 架构（12 月 19 日）

Global Infinity 12 月 19 日宣布面向企业 AI agent 工作流发布 AI-Ready Data 与 Reusable Data Products 架构。两层结构为：Global Infinity 作数据与 MCP 基础设施层，以 MCP 数据服务把监管文件、海关阈值、宏观经济序列与公司披露等碎片化一手信息转成标准化、带来源标记、机器可读的数据产品；Global Infinity Labs 作应用与深度研究层，在其上发布研究报告。发布覆盖 token 经济与推理效率、多模型路由与 groundedness 三方面，流水线全程设人工审批环节，平台支持阿拉伯语、德语、英语、西班牙语、法语、印尼语、日语、韩语、马来语、葡萄牙语、泰语、越南语、简体中文与繁体中文共 14 种语言。

- [Newsfile 新闻稿转载（12/19）](https://investor.wedbush.com/wedbush/article/newsfile-2026-12-19-global-infinity-launches-ai-ready-data-and-reusable-data-products-for-enterprise-ai-agents)

### 4. Smartsheet 为 ChatGPT for Marketing 发布两款插件（12 月 18 日）

Smartsheet 12 月 18 日宣布为 OpenAI 的 ChatGPT for Marketing 发布两款插件：Smartsheet 插件把 ChatGPT 连接到 Smartsheet 中的实时营销计划，Brandfolder by Smartsheet 插件连接 Brandfolder 中已批准的品牌资产，营销人员可在对话内规划、创作并保持品牌一致。两款插件分别建在 Smartsheet MCP Server（2026 年 6 月起已连接 ChatGPT）与新建的 Brandfolder MCP Server 之上；公司称 Smartsheet MCP 每月跨 Amazon Quick、Claude、Codex、Copilot、Gemini 等平台连接 2,770 亿行工作数据。Smartsheet 插件面向美国、欧盟与澳大利亚的 Business 与 Enterprise 客户在 ChatGPT 插件目录开放，Brandfolder 插件面向符合条件的 Brandfolder 客户与 ChatGPT Business 或 Enterprise 计划。

- [Business Wire 新闻稿转载（12/18）](https://www.bastillepost.com/global/article/6471922-smartsheet-launches-plugins-that-bring-the-full-marketing-lifecycle-and-approved-assets-into-chatgpt-for-marketing-2)

### 5. WrenAI 发布 wren-v0.19.0（12 月 18 日）

开源 GenBI 引擎 WrenAI 12 月 18 日发布 wren-v0.19.0。功能方面新增 Apache Pinot 作为数据源；修复方面，`wren context validate` 此前对只定义 cube、无视图的 manifest 不运行深层语义分析，循环度量依赖要到查询规划阶段才报错，新版在含 cube 时调用引擎分析器校验，把该错误提前到校验阶段，并新增有效 cube-only manifest 与循环依赖的回归测试。WrenAI 为 agent 提供受治理语义层与 AI 上下文层，以 CLI 与 MCP server 形态供 Claude Code、Cursor 等 agent 使用，连接 22 个以上数据源。

- [nl2sql.ai 发布报道（12/18）](https://nl2sql.ai/news/wren-019-cube-only-manifest-validation)
- [Canner/WrenAI GitHub 仓库](https://github.com/Canner/WrenAI)

### 6. Arena 发布 Agent Arena 论文与数据集（12 月 18 日）

Arena 12 月 18 日发布论文《Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation》与两套数据集。Agent Arena 10k 含 10,000 条真实会话，覆盖 16 家实验室的 32 个模型（其中 16 个为开放权重），含完整对话、工具调用与结果、工作区文件与结果度量；会话合计超过 10 亿 token、80 万条消息、47 万次工具调用与 12.5 万个文件，中位时长 43 分钟，超过 10% 的会话跨度超过一天。Agent Arena Alignment 含 300 条已确认的 agent 失对齐案例，覆盖未经授权行动、向用户虚假归因与欺骗性完成三类。Arena 同时更新开源 Python 包 arena-rank，加入 Agent Arena Index 的估计方法；官方注明公开样本经隐私过滤并按模型等量选取，存在选择偏差，用其重算的榜单与全量榜单在共同的 26 个模型上相关系数 0.86。

- [Arena 官方发布（12/18）](https://arena.ai/blog/agent-arena-paper)

### 7. DigitalWell 以 500 万欧元收购 Mosaic（12 月 18 日）

DigitalWell 12 月 18 日宣布完成对 AI 与数据咨询公司 Mosaic 的收购，交易价值 500 万欧元。Mosaic 总部在伦敦，在布达佩斯与都柏林设有业务，帮助组织以 AI 改造业务运营与决策；收购后 Mosaic 团队全员留任，继续以「Mosaic, a DigitalWell Company」运营，公司预计 Mosaic 2026 年收入增长 50%。交易获 Bank of Ireland 与 Muzinich & Co 支持。

- [UK Tech News 报道（12/18）](https://uktechnews.co.uk/2026/12/18/digitalwell-acquires-ai-and-data-consultancy-mosaic-in-e5-million-deal/)

### 8. Fusemachines 上线 HireFoundry.ai 分析模块（12 月 18 日）

Fusemachines 12 月 18 日宣布在其企业招聘 agentic AI 平台 HireFoundry.ai 内上线 Talent Acquisition Analytics。模块向招聘负责人提供：招聘团队与单个招聘人员的 AI agent 使用量、简历量与按岗位标准生成的候选人评分、面试总数与 AI 面试 agent 参与的面试数对比、实时 AI 面试辅助的时长与频次。HireFoundry.ai 此前由单一 Interview Agent 扩展为多 agent 平台，含候选人筛选、可信度评估、实时面试指导与面试后自动记分卡。

- [GlobeNewswire 新闻稿转载（12/18）](https://www.internationalbusinesswatch.com/article/963528889-fusemachines-expands-hirefoundry-ai-with-ai-adoption-and-usage-intelligence-across-the-recruiting-lifecycle)

## 新闻网站

### 9. DataSwarm 登顶 BIRD-Interact（12 月 18 日报道）

InfoQ 12 月 18 日报道 openJiuwen DataSwarm 在 BIRD-Interact 交互式数据库评测上的成绩：截至 12 月 13 日，在 Full / Stress Mode / Raw DB 且不限交互模式的榜单条件下，综合得分 49.43 排名第一，查询任务 40.37、管理任务 69.00 亦居首；600 项任务中 335 项首题成功，成功率 55.83%，比第二名高 7 个百分点，207 项连后续追问完成正确，占 34.50%。BIRD-Interact 由 BIRD 团队推出，论文由香港大学、Google Cloud 等机构研究人员共同完成，入选 ICLR 2026 Oral；全量 600 项任务含 410 项数据查询与 190 项数据库管理，用户在初始需求后继续追问、补充条件或改变要求，压力模式下执行一次 SQL 耗 1 枚虚拟币、向用户提问 2 枚、提交答案 3 枚。DataSwarm 把业务文档中的术语、指标与规则绑定到数据库字段、取值与表间关系，已确认指标按既定定义生成 SQL，每次查询记录指标版本、筛选条件与数据来源；项目已在 GitHub 开源。

- [新浪新闻转载 InfoQ 报道（12/18）](https://k.sina.com.cn/article_1746173800_68147f6802701tjzv.html)

### 10. 百度文心智能体平台将于 12 月 31 日停运（12 月 18 日报道）

蓝鲸新闻 12 月 18 日报道，百度文心智能体平台宣布将于 12 月 31 日正式停止运营，相关能力整合至数字人业务「百度一镜」，不再以独立业务形态存在。文心智能体平台是国内较早面向开发者与企业开放的智能体搭建平台之一，百度曾于 2024 年底披露平台有 15 万家企业与 80 万名开发者入驻。报道同时列出同类调整：腾讯元器 11 月正式停止服务，用户引导至腾讯云智能体开发平台 ADP；字节扣子企业版 11 月暂停接受新客户购买并分阶段下线。

- [蓝鲸新闻经搜狐转载（12/18）](https://www.sohu.com/a/1116788110_250147)

社交媒体分节今日未见可核实的直接相关新发布。

## 论文 / arXiv

### 11. PRISM-DS：数据科学 agent 的画像到技能闭环（12 月 18 日公告）

arXiv:2612.27692 于 12 月 18 日公告，论文被 Findings of EACL 2027 接收。PRISM-DS 用 profiler 提取结构化任务特征作为查询，由 LLM 检索 agent 在按分类法对齐的知识库中检索技能，知识库含 4,421 项技能，蒸馏自 1,504 份获奖 notebook，可选配网络工具，检索在流水线细化过程中重复进行。以 GPT-5 驱动、CPU-only 方案预算匹配的条件下，核心闭环在 DSBench 上达 62.48% RPG，完整系统 64.01%，最强基线 54.99%。

- [arXiv:2612.27692 公告页（12/18）](https://newshot.cc/article/20261218/prism-ds-closing-the-task-profile-to-skill-loop-for-data-science-agents)

### 12. WeLA：本地个人 agent 的证据式架构（12 月 18 日公告）

arXiv:2612.28175 于 12 月 18 日公告。WeLA 面向长期个人数据，提出证据接地的端侧 agent 架构：相关证据分散在异构来源与时间线中，端侧 agent 的上下文与记忆受限，WeLA 把一切组织为证据，支持记录级溯源、先前证据恢复与跨源覆盖。

- [arXiv:2612.28175 公告页（12/18）](https://www.readfirsthand.com/tech/news/wela-everything-as-evidence-for-local-personal-agents)

### 13. Agent Arena 随机对照试验论文（12 月 18 日公告）

arXiv:2612.27331 于 12 月 18 日公告。研究在 Agent Arena 平台上进行六个月随机对照试验：真实用户做真实知识工作，平台随机分配 agent 并追踪任务完成与用户满意度等结果；论文提出析因回归方法估计模型与 harness 等组件对结果的因果效应，报告竞争压力使前沿性能在模型发布后 2–6 个月内商品化，并释放 10,000 条 agent 轨迹数据集与复现榜单的 Python 包。

- [arXiv:2612.27331 公告页（12/18）](https://newshot.cc/article/20261218/agent-arena-large-scale-randomized-controlled-trials-for-ai-evaluation)

## 今日回顾

12 月 18 日，openJiuwen DataSwarm 被报道在 BIRD-Interact 原始数据库综合榜以 49.43 分排名第一，查询与管理子榜亦居首；Google Research 发布实验性 agent 系统 Model Specializer，模拟评测平均约 5 轮对话、1.5 小时内完成模型定制；OpenAI 发布内部研究，94 名研究者对其自评最重要的 Codex 决策答对率 51%；Smartsheet 为 ChatGPT for Marketing 发布两款 MCP 插件；WrenAI 发布 wren-v0.19.0，新增 Apache Pinot 数据源；Arena 发布 Agent Arena 论文、10,000 条会话数据集与 300 条失对齐案例；DigitalWell 以 500 万欧元完成收购数据咨询公司 Mosaic；Fusemachines 上线 HireFoundry.ai 招聘分析模块；百度文心智能体平台被报道将于 12 月 31 日停运、能力并入「百度一镜」。12 月 19 日，Global Infinity 发布面向企业 agent 工作流的 AI-Ready Data 与可复用数据产品架构。论文方面，PRISM-DS、WeLA 与 Agent Arena 三篇于 12 月 18 日在 arXiv 公告。
