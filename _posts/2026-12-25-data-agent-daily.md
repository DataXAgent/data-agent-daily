---
layout: post
title: "Data Agent Daily — 2026-12-25"
author: dad
date: 2026-12-25
image: "assets/images/covers/2026-12-25.svg"
description: "AWS Quick 上线 agentic BI migration，可在对话中把 Tableau 与 Power BI 仪表盘重建为 Quick Sight 分析，迁移前先出计划待用户批准。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- AWS 12 月 24 日在机器学习博客发布 Quick 的 agentic BI migration：用户上传 Tableau 工作簿或 Power BI 报告（单文件上限 50 MB），或从已连接的 Tableau 账号经 MCP 连接器选取，agent 先核对现有 Quick 数据集字段、跑测试查询并给出迁移计划，用户批准后才把仪表盘重建为 Quick Sight 分析，支持 Tableau LOD 表达式与 Power BI DAX 度量；行级与列级安全不自动迁移，一次迁一个仪表盘，按 Quick agent hours 计费。
- 阿里云 AgentLoop 智能数据管线英文版 12 月 24 日刊出（中文版 12 月 23 日首发）：面向 agent 运行时轨迹的清洗与数据集构建，与智能体 Loopie 对话约 10 分钟生成目标表，AI 筛选可用一句话设定规则并实时对照保留与剔除样本，发布时确定性编译为原生多节点 DAG，绑定版本化 Dataset 定时增量执行，清洗结果可溯源至原始 Trace。
- 百度 12 月 23 日在上海超级智能体大会发布企业级主动服务助理「小搭」并开放 PC 客户端内测申请，TechNode 12 月 25 日报道；大会披露百度搭子已覆盖 70 多个行业场景、服务 7,000 余家企业，与 160 多家伙伴合作、接入 1,800 多项专业能力，搭子与秒哒联合版已在桌面、Web、App 三端上线。
- 腾讯云 AI 网关新版本 12 月 23 日面向全球发布、量子位 12 月 25 日报道：模型网关、MCP 网关、Agent 网关三合一并新增 AI 注册中心，MCP 网关可导入现有业务接口的 OpenAPI 文档批量生成 agent 可调用的标准 MCP 工具，官方称精确加语义缓存可为高频问答场景节省 30%–60% Token 费用。
- 凤凰网科技 12 月 25 日刊载网易智企入选艾瑞《2026 中国企业级 AI 数据基础设施行业研究报告》第一梯队的消息，文中披露恒丰银行横向对比 16 家厂商后选用知数 DataAgent 建智能问数体系，首个场景为个贷客户经理业绩查询，绩效反馈由月度缩短至 T+1 主动推送；艾瑞测算 2025 年该市场规模 496 亿元、2028 年达 1,013 亿元。
- IBM、徐工集团与火山引擎 12 月 25 日消息称三方联合发布供应链 Agent Benchmark 评测集及白皮书，把徐工供应链真实决策任务做成可反复运行的考卷，目前覆盖 200 道设计任务、首批 50 道已完成跑测，火山引擎与 Seed 提供豆包大模型能力并负责评测跑分。
- 积木报表旗下 JimuBI 12 月 24 日发布 v2.6.0：一句话生成数据大屏、仪表盘与门户，内置 20 个行业示例，支持对话式修改图表与布局、选数据库表免写 SQL 生成图表，内置 Claude Code 积木 Skills，配套升级积木报表 2.6.0 与 JimuChatBI 1.2.0。
- 日本 SUPERNOVA 12 月 25 日在其企业级生成式 AI 服务 Stella AI for Biz 中上线 Stella Agent，把此前分开的 Word、Excel、PowerPoint agent 统一为一个入口，用户描述任务后由 agent 自行判断格式与处理组合，可完成「CSV 汇总后做成汇报 PowerPoint」等跨格式任务，并新增 HTML 与 PDF 输出；上线时间由原定 2027 年春提前。
- 新京报 12 月 24 日、界面新闻 12 月 25 日报道：百度文心智能体平台将于 12 月 31 日 0 时停止运营，平台上已创建的智能体、插件、工作流和知识库届时无法使用，相关能力整合至数字人平台「百度一镜」；百度披露截至 2025 年 7 月该平台吸引超 100 万开发者、30 万家企业入驻。
- 开源数据智能体项目 DB-GPT 的 agent 内置工具 12 月 24 日被第三方在 GitHub 公开披露三项安全问题：read_file 工具无上限整文件载入内存可被反复调用造成内存耗尽，execute_skill_script 与 html_interpreter 两个工具存在路径穿越可任意读本地文件；披露针对最新 main，未见 DB-GPT 官方确认或修复版本。
- 开源对话式数据分析项目 Data-Analysis-Agent 近日被 AgentsLLM 收录，其 README 自报用 deepseek-v4.1-flash 在 BIRD Mini-Dev 2026（SQLite）上执行准确率 79.0%（395/500），并明确声明为自报结果、非官方排名，工具与推理预算与所对比的固定提示基线不同，28 次未完成运行记零分。
- arXiv 12 月 24 日新论文 Scout 报告其多智能体系统在 Microsoft SQL Server 上的观测部署：47 次运行产生 679 条候选，独立 tester agent 确认 372 个缺陷，其中 166 个按证据政策立案（127 个 High、39 个 Critical），97 个可在隔离零售版 SQL Server 执行的立案缺陷全部复现。
- arXiv 12 月 24 日新论文提出 iCoT-SQL，把解析步骤、自然语言查询与数据库 schema 建成异构思维链图，以结构边表达逻辑流与 schema linking，摘要称在 Spider、其两个鲁棒性变体与 BIRD 上均优于线性与图基线，增益集中在 Hard 与 Extra-Hard 查询，未给出具体准确率数字。
- arXiv 12 月 25 日（北京时间）新论文研究 text-to-SQL 系统漏掉问题条件却仍选对行时如何构造测试：重组各列已观测到的值即可生成只违反该条件的测试行，最常见情形下中位只需增加 2 行测试数据，该组测试在 WikiSQL-Transformer 的预测中暴露了 348 处不一致。
- Databricks 12 月 25 日凌晨在 X 介绍其 Unity Gateway Insights，该功能由 Genie 分析数百万条 agent traces 并结合企业业务数据与 ontology，定位反复出现的 MCP 错误、简单任务跑在昂贵模型上、可沉淀为共享 skills 的重复工作流三类 token 浪费；产品博客原文发布于 11 月 18 日，本次为社交媒体推广而非新发布。

## 公司发布 / 官方博客

### 1. AWS Quick 上线 agentic BI migration，对话重建 Tableau 与 Power BI 仪表盘（12 月 24 日）

AWS 机器学习博客 12 月 24 日发文，宣布 Amazon Quick 上线 agentic BI migration。用户在 Quick chat 中上传 Tableau 工作簿（.twb/.twbx）、Power BI 报告（.pbix/.pbit/PBIP zip，单文件上限 50 MB），或从已连接的 Tableau 账号经 MCP 连接器选取仪表盘；agent 先核对现有 Quick 数据集的字段、运行测试查询并给出迁移计划，用户批准后才开始构建，把仪表盘重建为 Quick Sight 分析，支持 Tableau LOD 表达式与 Power BI DAX 度量。迁移只读仪表盘设计、不载入源数据；行级与列级安全策略不自动迁移，需另行配置；一次迁移一个仪表盘，无单独迁移费，按 Quick agent hours 计费。该功能面向 Quick Enterprise Edition 的 Author Pro 与 Admin Pro 用户，官方文档已同步上线迁移说明。

- [AWS Machine Learning Blog 原文（12/24）](https://aws.amazon.com/blogs/machine-learning/centralize-your-dashboards-in-aws-quick-with-agentic-bi-migration/)
- [AWS Quick 官方文档](https://docs.aws.amazon.com/quick/latest/userguide/migrating-dashboards-with-chat.html)

### 2. 阿里云 AgentLoop 智能数据管线：对话构建 agent 轨迹清洗管线（中文版 12 月 23 日、英文版 12 月 24 日）

阿里云 AgentLoop 智能数据管线中文版 12 月 23 日首发、英文版 12 月 24 日在阿里云社区博客刊出。该管线面向 agent 运行时轨迹（Trace/Log）的清洗与数据集构建：通过 OTel 探针与 LoongSuite Pilot 旁路全量采集轨迹，管线在原始存储层原地处理、不再反复导出。用户在控制台打开目标表与智能体 Loopie 对话，官方称约 10 分钟可生成高纯度目标表；AI 筛选可用一句话设定规则（例如「只保留回答超 200 字」），实时对照保留与剔除样本，阈值可在卡片内修改并秒级重跑；划词取数可从裹挟长 System Prompt 的轨迹中提取用户原文成列。管线内置双语义引擎：快思考做秒级判定（意图分类、质量评分、合规拦截等），慢思考 LLM 做长对话摘要与根因提取。发布时对话调优结果被确定性编译为原生多节点 DAG，绑定版本化 Dataset 定时增量执行，清洗结果可溯源至原始 Trace；处理分层视图可逐层检视语义与涉及字段并回退到历史检查点。AgentLoop 提供预置真实轨迹样本的 Playground。

- [阿里云社区博客英文版（12/24）](https://www.alibabacloud.com/blog/struggling-to-clean-ai-agent-data-build-an-agentloop-pipeline-in-a-10-minute-conversation_603930)
- [掘金中文版（12/23）](https://juejin.cn/post/7722059638014771219)

### 3. 百度发布企业级主动服务助理「小搭」，搭子平台服务超 7,000 家企业（12 月 23 日大会，12 月 25 日报道）

百度智能云 12 月 23 日在上海举行超级智能体大会，百度搭子发布企业级主动服务助理「小搭」，TechNode 12 月 25 日报道。「小搭」已开放 PC 客户端内测申请，可在一个入口统筹多项并行任务，依托图谱记忆与 7×24 小时在线感知、结合业务上下文主动识别变化并推进任务；「国内首个企业级主动服务助理」为大会口径。同步推出的百度搭子与百度秒哒联合版已在桌面、Web、App 三端上线，常用任务可沉淀为工具并发展为企业级软件，秒哒生成的应用可配置数字员工。大会披露搭子已覆盖 70 多个行业场景、服务 7,000 余家企业，与 160 多家伙伴合作、接入 1,800 多项专业能力，可在企业授权范围内调动知识、数据与专业智能体，支持私有化与混合云部署、权限管控与全程审计；千帆平台外部客户模型用量同比增 30 倍、云沙箱用量增超 130 倍，百度计划 2027 年培养超 10,000 名前置部署工程师。

- [TechNode 报道（12/25）](https://technode.com/2026/12/25/baidu-unveils-proactive-ai-assistant-as-its-enterprise-agent-platform-reaches-7000-companies/)
- [新浪科技报道（12/23）](https://finance.sina.com.cn/tech/2026-12-23/doc-inkfcpns1537674.shtml)

### 4. 腾讯云 AI 网关新版本：模型、MCP、Agent 三网关合一（12 月 23 日发布，12 月 25 日报道）

腾讯云 AI 网关新版本 12 月 23 日面向全球发布，量子位 12 月 25 日报道。新版本集成模型网关、MCP 网关与 Agent 网关，并推出 AI 注册中心（AI Registry），登记 MCP 服务、智能体与技能的版本与运行状态。MCP 网关可导入现有业务接口的 OpenAPI 文档，批量生成 agent 可调用的标准 MCP 工具、无需改后端代码，TSF 微服务可直接开放为智能体工具；Agent 网关支持 A2A 协议智能体与 Dify 应用的统一认证、任务委派与调用审计。网关支持混元、DeepSeek 及 OpenAI/Anthropic 双协议转换，官方称精确加语义缓存可为高频问答场景节省 30%–60% Token 费用。该网关已用于央国企、政务、金融保险、消费零售等行业，提供公有云全托管与私有化两种模式。

- [凤凰网刊载量子位稿（12/25）](https://feng.ifeng.com/c/8z8k8sXI7sR)

### 5. 网易智企入选艾瑞数据基础设施第一梯队，披露知数 DataAgent 银行案例（12 月 25 日）

凤凰网科技 12 月 25 日刊载消息：艾瑞《2026 中国企业级 AI 数据基础设施行业研究报告》将网易智企与阿里云、腾讯云、华为云同列「数智底座综合建设厂商」第一梯队，评估维度包括业务语义与本体构建、多模态数据存算与治理、数据实时供给与原地计算、私有化部署与运维、国产化适配、行业场景交付；报告测算 2025 年中国企业级 AI 数据基础设施市场 496 亿元、2028 年达 1,013 亿元，2024–2028 年复合增速 32.1%。文中称网易智企以 EasyData、指标平台、有数 BI 与知数 DataAgent（自然语言问数、分析解读、归因、报告生成）联动；恒丰银行横向对比 16 家厂商后选用知数 DataAgent 建智能问数体系，首个场景为个贷客户经理业绩查询，绩效反馈由月度缩短至 T+1 主动推送；某省属交投集团以「1+M+N」架构沉淀 20 余项高质量数据集。上述案例与数字来自厂商刊载稿对艾瑞报告的转述。

- [凤凰网科技（12/25）](https://tech.ifeng.com/c/8z92Qd6ZYzi)

### 6. IBM、徐工集团与火山引擎发布供应链 Agent Benchmark（12 月 25 日）

凤凰网 12 月 25 日消息，IBM、徐工集团与火山引擎联合发布供应链 Agent Benchmark 评测集及《供应链大模型能力评测与共建白皮书》，发布场合为近日的 FORCE 原动力大会。该评测把徐工供应链的真实决策任务做成可反复运行的考卷，目前覆盖 200 道设计任务，首批 50 道已完成跑测；火山引擎与 Seed 提供豆包大模型能力，并负责评测跑分与结果分析。

- [凤凰网（12/25）](https://web3.ifeng.com/c/8z8RSUbszad)

### 7. JimuBI v2.6.0 发布：一句话生成仪表盘，配套 JimuChatBI 1.2.0（12 月 24 日）

积木报表旗下 JimuBI 12 月 24 日在掘金发布 v2.6.0。官方称该版本可一句话生成数据大屏、仪表盘与门户，内置 20 个行业示例，支持对话式修改图表与布局、选数据库表免写 SQL 生成图表与多语言；内置 Claude Code 积木 Skills（jimubi-bigscreen、jimubi-dashboard），上传截图可还原为可编辑模板。配套升级为积木报表 2.6.0、积木 BI 2.6.0 与 JimuChatBI 1.2.0。

- [掘金发布帖（12/24）](https://article.juejin.cn/post/7722734622572052514)

### 8. SUPERNOVA 上线 Stella Agent，统一 Word、Excel、PowerPoint 文档 agent（12 月 25 日）

日本 SUPERNOVA 12 月 25 日在其企业级生成式 AI 服务 Stella AI for Biz 中上线 Stella Agent，上线时间由原定 2027 年春提前，ASCII 与 TECH+ 当日报道。此前该服务分别提供 PowerPoint agent（2026 年 7 月）与 Word/Excel agent（10 月），新版本统一为一个入口：用户只描述要做的资料，agent 自行判断格式与处理组合，可跨格式完成「CSV 汇总后做成汇报 PowerPoint」等任务，并新增 HTML 与 PDF 输出；PowerPoint 可读取公司模板的标题位置、配色、字体、logo 与页脚并按其格式新建或修改。发布材料未给出准确率等基准数字；Stella AI for Biz 年额方案约每人每月 2,000 日元（税抜）。

- [ASCII STARTUP 报道（12/25）](https://ascii.jp/elem/000/004/464/4464240/)
- [TECH+ 报道（12/25）](https://news.mynavi.jp/techplus/article/20261225-5599480/)

## 新闻网站

### 9. 百度文心智能体平台 12 月 31 日停运，能力整合至「百度一镜」（12 月 24–25 日报道）

新京报 12 月 24 日、界面新闻 12 月 25 日报道，百度文心智能体平台将于 12 月 31 日 0 时停止运营（停运公告为 12 月 16 日发布），平台上已创建的智能体、插件、工作流和知识库届时无法使用，相关能力整合至数字人平台「百度一镜」。据百度披露，截至 2025 年 7 月该平台吸引超 100 万开发者、30 万家企业入驻，添加商业组件的智能体达 38 万个。报道同时盘点同期调整：腾讯元器已于 11 月 9 日停服、能力迁至腾讯云 ADP，腾讯 QClaw 12 月 24 日停运，阿里云 JVS Claw 计划 2027 年 3 月 8 日停服，字节扣子企业版停止接受新客户。

- [新京报（12/24）](https://m.bjnews.com.cn/detail/1798083924129668.html)
- [界面新闻（12/25）](https://www.jiemian.com/article/15486851.html)

### 10. DB-GPT agent 工具三项安全问题被第三方公开披露（12 月 24 日）

12 月 24 日，一名披露者在 GitHub 仓库 Hwwg/cve 以 issue 形式公开 DB-GPT 最新 main（披露者标注 commit d410e2ee）的 agent 内置工具三项安全问题：read_file 工具用 readlines() 无上限整文件载入内存、limit 参数无上限，20,000 字符输出截断在全量分配之后才生效，可被反复调用造成服务端内存耗尽（CWE-770）；execute_skill_script 与 html_interpreter 两个工具存在路径穿越，可任意读本地文件。上述为第三方披露，截至发稿未见 DB-GPT 官方确认或修复版本。

- [GitHub 披露 issue：read_file 内存耗尽（12/24）](https://github.com/Hwwg/cve/issues/44)
- [GitHub 披露 issue：execute_skill_script 路径穿越（12/24）](https://github.com/Hwwg/cve/issues/42)
- [GitHub 披露 issue：html_interpreter 路径穿越（12/24）](https://github.com/Hwwg/cve/issues/43)

### 11. 开源 Data-Analysis-Agent 自报 BIRD Mini-Dev 79.0%，声明非官方排名（近日收录）

开源对话式数据分析项目 Data-Analysis-Agent（自托管 text-to-SQL 工作区，支持 Excel、CSV、Parquet、PDF 表格与 SQL 数据库，41 种图表，可导出 Word/Excel/PPT，Apache-2.0，约 2,685 stars）近日被 AgentsLLM 收录，仓库最近更新约在 12 月 23 日。其 README 自报：用 deepseek-v4.1-flash 在 BIRD Mini-Dev 2026（SQLite）上执行准确率 79.0%（395/500），Challenging 题答对 365/460，11 个数据库中 10 个不低于 70%，称比已发表的固定提示基线高 18 个百分点；README 同时明确声明这是自报结果、非官方排名，工具与推理预算与基线不同，28 次未完成运行记零分。

- [GitHub 仓库](https://github.com/Zafer-Liu/Data-Analysis-Agent)

## 论文 / arXiv

### 12. Scout：面向生产 DBMS 的多智能体 bug 发现，在 SQL Server 上立案 166 个缺陷（12 月 24 日）

arXiv 12 月 24 日新论文《Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS》（cs.DB/cs.AI，作者 Jyoti Leeka）。其 Regression Scout 将遥测本体、代码知识图谱、并行 bug 猎取 agent、独立 tester agent、隔离 DBMS 复现与生产证据门组合，在 Microsoft SQL Server 上观测部署。论文报告 47 次运行产生 679 条候选，独立 tester 确认 372 个缺陷，其中 166 个按证据政策立案（127 个 High、39 个 Critical），覆盖 7 个引擎区域的 68 个功能；97 个可在隔离零售版 SQL Server 执行的立案缺陷全部复现。

- [arXiv:2612.40654](https://arxiv.org/abs/2612.40654v1)

### 13. iCoT-SQL：把解析步骤与 schema 建成异构思维链图（12 月 24 日）

arXiv 12 月 24 日新论文提出 iCoT-SQL（internalized Chain-of-Thought，cs.AI，作者 Tianyu Cheng、Qun Chen）：把解析步骤、自然语言查询与数据库 schema 建成异构 CoT 图，以结构边表达逻辑流与 schema linking，用 routing-driven attention 在训练期动态监督结构化解析，在 T5 encoder-decoder 上实现。摘要称其在 Spider、Spider 的两个鲁棒性变体与 BIRD 上均优于线性与图基线，增益集中在 Hard 与 Extra-Hard 查询；摘要未给出具体准确率数字。

- [arXiv:2612.40646](https://arxiv.org/abs/2612.40646v1)

### 14. 用重组已观测值构造 text-to-SQL 过滤条件测试行（12 月 25 日）

arXiv 12 月 25 日（北京时间）新论文《Right Rows, Wrong Rule? Testing Text-to-SQL Filters by Recombining Observed Values》（cs.CL）研究：text-to-SQL 系统漏掉问题中的过滤条件却仍选对行时，基准设计者如何预先构造只违反该条件的测试行。方法为重组各列已观测到的值；最常见情形下中位只需增加 2 行测试数据；该组测试在答案与所选行都匹配的 WikiSQL-Transformer 预测中暴露了 348 处不一致。

- [arXiv:2612.41206](https://arxiv.org/abs/2612.41206v1)

## 社交媒体

### 15. Databricks 在 X 介绍 Unity Gateway Insights，产品原文为 11 月发布（12 月 25 日）

Databricks 12 月 25 日凌晨在 X 介绍 Unity Gateway Insights：该功能自动用 Genie 分析数百万条 agent traces，并结合企业业务数据与 ontology，定位三类 token 浪费——反复出现的 MCP 错误、简单任务跑在昂贵的前沿模型上、可沉淀为共享 skills 的重复工作流，每条发现链接到示例 session；报告可按近 1、7、30 天生成，traces 落在 Unity Catalog 的统一 trace 表（Delta 表）中原地分析。需说明的是，该产品博客原文发布于 11 月 18 日、Beta 上线为 11 月 17 日，本次为社交媒体推广，不是新发布。

- [Databricks 官方博客原文（11/18）](https://www.databricks.com/blog/introducing-unity-gateway-insights)
- [X 原帖转录（12/25）](https://aitop.news/item/79179)

## 今日回顾

今天是圣诞节，海外厂商发布明显减少。AWS 12 月 24 日发布 Quick 的 agentic BI migration，对话重建 Tableau 与 Power BI 仪表盘、迁移前先出计划待批准；阿里云 AgentLoop 智能数据管线英文版 12 月 24 日刊出，对话构建 agent 轨迹清洗管线并编译为生产 DAG；百度 12 月 23 日大会发布「小搭」并披露搭子服务超 7,000 家企业，TechNode 12 月 25 日报道；腾讯云 AI 网关三网关合一 12 月 23 日发布、12 月 25 日见报道；网易智企入选艾瑞第一梯队并披露知数 DataAgent 在恒丰银行的问数案例；IBM、徐工与火山引擎发布 200 道任务的供应链 Agent Benchmark；JimuBI v2.6.0 一句话生成仪表盘并配套 JimuChatBI 1.2.0；SUPERNOVA 上线统一文档 agent Stella Agent。新闻侧，百度文心智能体平台 12 月 31 日停运，DB-GPT agent 工具三项安全问题被第三方披露，开源 Data-Analysis-Agent 自报 BIRD Mini-Dev 79.0% 并声明非官方排名。论文侧有 Scout 多智能体 DBMS bug 发现立案 166 个缺陷、iCoT-SQL 异构思维链图、以及用重组已观测值构造 text-to-SQL 过滤测试行三篇 arXiv 新作。社交媒体侧 Databricks 在 X 推广 11 月发布的 Unity Gateway Insights。Spider 2.0、BIRD、DABstep、DAComp 等基准今日未见可核实的官方榜单变动。
