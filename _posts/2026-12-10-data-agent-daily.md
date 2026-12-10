---
layout: post
title: "Data Agent Daily — 2026-12-10"
author: dad
date: 2026-12-10
image: "assets/images/covers/2026-12-10.svg"
description: "Google 12 月 9 日宣布 Gemini agent 面向企业全球扩展：预览中可用自然语言查询 Databricks 与 Snowflake 数据，Knowledge Catalog 默认开启（预览），minis 同步进入预览。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Google 12 月 9 日宣布 Gemini agent 面向企业全球扩展：预览中可用自然语言查询 Databricks 与 Snowflake 数据，Knowledge Catalog 默认开启（预览），minis 同步进入预览；Google 称准确率接近 4 倍、延迟最多降 33%、token 最多降 75%。
- Google Cloud 12 月 10 日发布 Knowledge Catalog 与 Gemini Enterprise 的指标定义接入演示：无目录上下文时测试 agent 给出两个冲突的收入数字，有目录时每个忠诚度层级只给一个数字。
- Strategy 12 月 10 日发布 12 月版：Explorer 新增 Deep Dive 多源调查，Mosaic Ontology 用知识图谱给 AI agent 提供受治理的业务概念与关系。
- 华为云 12 月 10 日在新加坡发布面向亚太的企业级 agent 平台：AgentArts 12 月 30 日起在中国境外商用，提供 5,000 多个通用资产与 1,000 多个行业资产。
- 微软 Fabric 数据 agent 查询模板进入预览（12 月 9 日公告）：问题匹配时直接运行保存的 SQL、DAX 或 KQL 查询，微软称匹配时延迟降 20–30%，未披露工作负载与样本量。
- NVIDIA Auto Ontology 1.4.0 于 12 月 9 日发布：新增 BigQuery 连接器，默认开启 join 膨胀总额与空结果两项检查，解释与返回行的一致性检查需手动开启。
- Hex 12 月 8 日更新：可把团队 Thread 中的问题转成 analytics agent 的可重复测试，agent 起草问题与评分标准，保存前可改期望 SQL。
- Databricks 定下 CustomerLake Campaign Agents 于 2027 年 1 月 11 日 GA：AWS 同日开始计费，Azure 计费 2 月 1 日开始；12 月 15 日起不再支持直接使用生成的受众与属性视图。
- Azure Databricks 预览 Genie One 账号级 URL（12 月 9 日发布说明）：已停止新开通品牌 URL，已启用的继续可用；外部嵌入仍需传 workspace ID。
- AWS Quick 语音对话预览 12 月 9 日发布：可语音提问并听回答，但发送、发布等审批仍须在屏幕上点击，不接受语音批准。
- CData 12 月 10 日公布 Connect AI Gateway 基准：27 个模型、810 次运行中称以中位 83,000 token 达到与开源 MCP 网关 120 万 token 相同的正确答案，任务解决率 83% 对 36%；基准由厂商自己运行发布。
- Simon Willison 12 月 9 日发布 datasette-llama-server 插件：用 llama.cpp 的 llama-server 在 Datasette 内服务本地模型，Datasette Agent 可直接提示这些模型，演示用了 Qwen 3.5 4B（2.7 GB）与 Qwen 4 35B-A3B（58.8 GB）。
- Redpanda 12 月 8 日宣布 Agent Kill Switch 与 Agentic SQL 正式可用：前者在 AI Gateway 处停止 agent，后者把多次 MCP 工具调用合并为一条跨 Salesforce、Jira、ServiceNow 的联邦查询。
- JetBrains 12 月 8 日发布 DataGrip 的 VS Code 扩展（预览）：Claude Code、Codex 等 agent 可经 MCP 连接 41 种数据库读写查询，每个预览构建 30 天后过期。
- Yarnit CORD 在 BIRD Mini-Dev 报 90.93%（12 月 9 日报道）：开放提交含全部 1,500 条 SQL 预测，生成管线不公开，MySQL 比 SQLite 低约 6 个百分点。
- Multiplicity Amnesia and Paralysis in LLM Data Agents（arXiv:2612.15333，12 月 9 日提交）：328 个会话中，无辅助 agent 在 18/28 个空仓会话报告虚假子群，SignalGuard 与提示版统计学家均为 0/28。
- FINCH 2.0（arXiv:2612.14463，12 月 9 日提交）：金融对话式 text-to-SQL 基准，16 个数据库、13,024 段对话、176,860 轮，SQL 质量从简单查询的 0.53–0.57 降到困难查询的 0.28–0.33。
- CSVStorm 审计（nl2sql.ai 12 月 10 日）：混合解析器与 CleverCSV 都对 69 个文件返回了输出，精确重建分别为 58 个与 38 个，混合解析器多对 20 个。

## 公司发布 / 官方博客

### 1. Google Gemini agent 面向企业全球扩展：自然语言查 Databricks 与 Snowflake 进入预览（12 月 9 日宣布，12 月 10 日报道）

Google 12 月 9 日宣布，10 月推出的企业版 Gemini agent 开始全球扩展，入口在网页与移动端。数据一侧，agent 可直接连接 BigQuery、业务应用与其他云环境中的公司数据，Google 称无需搬移文件或付额外数据传输费；预览功能中，团队可用自然语言查询 Databricks 与 Snowflake 中的数据；Knowledge Catalog 在预览中默认开启，帮助 agent 理解业务上下文并只访问被授权的记录。Google 称这一做法使回答准确率接近 4 倍、延迟最多降低 33%、token 用量最多降低 75%，未在报道中披露基准构成。同期推出的 minis 是处理重复任务的专门同事 agent，分个人与团队两类，团队 minis 有专属 Google Workspace 账号；minis 处于预览。模型一侧，管理员可启用 Anthropic Claude Opus 5.5 与 Claude Sonnet 5.5，OpenAI 模型下周进入预览；另有 20 多个开放标准合作伙伴集成，Salesforce Data 360、Slack 与 Tableau 进入 Gemini 企业版。Google 还称 Gemini 4 Neon 已突破 100 万亿 token、近 90% 的财富 100 强在使用 Gemini、AI 知识工作服务售出 1 亿多个席位。
- [FoneArena 报道（12/10）](https://www.fonearena.com/blog/498465/google-gemini-agent-for-businesses-global.html)
- [Google 官方博客原文](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)

### 2. Google Cloud 发布 Knowledge Catalog 指标定义接入演示：无目录时两个收入数字，有目录时一个（12 月 10 日）

Google Cloud 12 月 10 日发布 Knowledge Catalog 与 Gemini Enterprise 的接入演示，虚构零售商 Cymbal Shop 的订单与客户数据存放在 Snowflake。无目录上下文时，测试 agent 返回两个互相冲突的收入数字；启用 Knowledge Catalog 后，每个忠诚度层级只返回一个数字，并点名所用的定义。接入方式上，导入以 BigQuery Data Transfer Service 作业运行，拉取 Snowflake 语义视图与 Databricks 指标视图；agent 引用了 Snowflake 的 net sales、Databricks 的 loyalty tier 与作为连接键的 customer_id。Gemini Enterprise 以每个用户自己的凭据搜索 Knowledge Catalog，做分组级访问控制。
- [AI In Context 报道（12/10）](https://aiincontext.com/articles/google-cloud-wires-metric-definitions-into-gemini-enterprise)

### 3. Strategy 12 月版：Deep Dive 多源调查与 Mosaic Ontology（12 月 10 日）

Strategy（原 MicroStrategy）12 月 10 日发布 12 月版更新。Explorer 新增 Deep Dive（原 AutoDeepThink）：把业务问题拆成研究任务，从数据、文档、连接工具与网页收集证据，以交互式 HTML 报告呈现发现、建议、假设与支撑证据，可选 Adaptive 或 Planned 模式。Mosaic Ontology 在语义层之上加入业务概念、角色与关系：团队可从 Mosaic 模型与业务文档建本体，在 Ontology Studio 中完善知识图谱，把概念映射到底层属性与指标；本体可版本化、带访问控制发布，支持 RDF/OWL 导入导出。同一版本中，live Mosaic 模型的 agent 新增命名实体识别（此前只有内存模型有），AI Custom Descriptions 可跨数据集与模型版本复用，Excel 可直接对已发布 Mosaic 模型建 PivotTable，数据掩码扩展到看板、订阅、导出、Office 与经 Universal Semantic Layer 连接的 BI 工具，Mosaic 还可从 Snowflake 导入列描述（此前支持 Databricks Unity Catalog）。
- [Strategy 官方博客原文（12/10）](https://software.strategy.com/blog/december-2026-deep-dive-explorer-mosaic-ontology)

### 4. 华为云在新加坡发布亚太企业级 agent 平台：AgentArts 12 月 30 日起境外商用（12 月 10 日）

华为云 INSPIRE APAC 2026 于 12 月 10 日在新加坡落幕，华为云发布面向亚太市场的企业级 agent 平台与产品，并启动 AgentArts 共创计划与 CodeArts Agent 加速计划。平台一侧走商用与开源双轨：AgentArts 及其开源版 openJiuwen 提供 5,000 多个通用资产与 1,000 多个行业资产，AgentArts 将于 12 月 30 日起在中国境外商用。场景 agent 一侧，升级版 CodeArts（编码 agent）2027 年 1 月 30 日在中国境外发布，AI 办公工作台 OfficeAce 同日在新加坡开始境外公开测试，安全 agent Panshi 于 12 月 30 日进入全球公开测试。
- [华为云官方新闻稿原文（12/10）](https://www.huaweicloud.com/intl/en-us/news/20261210144909274.html)

### 5. 微软 Fabric 数据 agent 查询模板预览：匹配时直接运行保存的查询（12 月 9 日公告，nl2sql.ai 12/10）

微软把查询模板放入 Fabric 数据 agent 预览：创建者可提供一条已定义好口径的查询（例如按收入排产品），agent 填入地区、财年或产品数等参数后直接运行；12 月 9 日公告列出的支持面包括 lakehouse、warehouse、SQL 数据库与镜像数据库，Power BI 语义模型，以及 Eventhouse KQL 数据库，需把数据 agent 切到 Preview 运行时。与既有示例查询不同：示例是供 agent 生成查询时参考的模式，模板则在匹配时被直接执行；静态示例覆盖单个问题，模板覆盖一族问题；都不匹配时，agent 仍用示例作上下文生成 SQL、DAX 或 KQL。模板以提问用户的身份与既有权限运行。微软称模板匹配时延迟降低 20–30%，公告未披露工作负载与样本量；创建者可查看 agent 运行步骤，确认选了哪条示例、填了什么参数。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/fabric-data-agent-query-templates-preview-direct-execution)

### 6. NVIDIA Auto Ontology 1.4.0：新增 BigQuery，默认开启两项 SQL 检查（12 月 9 日发布，nl2sql.ai 12/10）

NVIDIA 12 月 9 日发布 Auto Ontology 1.4.0，新增 BigQuery 连接器，并默认开启两项生成 SQL 检查：一项查找可能把总额算大的 join（例如发票 join 三条明细后对发票级金额求和会算三遍），检出时 agent 有一次重试机会，发布说明未给检出率；另一项排查查询为何返回空结果，逐个测试每个过滤条件，单个过滤无行时检查存储值找拼写问题，全部单独有行但组合无行时接受空结果。NVIDIA 称这两项检查可能多花一轮模型调用。另一项把 agent 解释中的数字与实际返回行核对的功能默认关闭，需操作者开启：引用数字在行中找不到或算不出时，模型有一次改正机会，仍失败则用直接由行构建的解释替换。BigQuery 作业默认每作业计费上限 40 GiB（不是每对话）；降级到旧版前须先删除已保存的 BigQuery 连接及其摄入目录，回到 1.4.0 时需重建并重新摄入。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/nvidia-auto-ontology-1-4-bigquery-sql-result-checks)

### 7. Hex 把团队 Thread 转成 agent 测试：旧答案不作标准答案（12 月 8 日更新，nl2sql.ai 12/10）

Hex 12 月 8 日的更新日志称，团队可把 Hex Thread 中的问题转成 analytics agent 的可重复测试，也可在 Context Studio 起草或让 agent 在对话中起草。agent 起草问题与评分标准，审阅者在保存前可改问题、评分标准与期望 SQL；评分标准可检查整个 Thread，包括 agent 用的资源与工具；单独的数值检查可把答案中的数字与固定目标或参考查询结果在容差内比较。更新日志点名重复 join、粒度与澄清提问是评分标准可检查的事项。Evals 在 Team 与 Enterprise 计划提供：Admin 与 Manager 可在 Thread 中创建并设定时运行，Editor 可从 CLI 创建与运行套件；定时运行用最新已发布套件。公告描述的是工作流，未给出独立测量的准确率增益。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/hex-team-threads-scheduled-agent-evals-review-expected-sql)

### 8. Databricks Campaign Agents 2027 年 1 月 11 日 GA，Azure 计费晚三周（nl2sql.ai 12/10）

Databricks 称 CustomerLake Campaign Agents 将于 2027 年 1 月 11 日正式可用，AWS 同日开始计费，Azure Databricks 的通知把计费开始定在 2 月 1 日，Azure 变更日志 12 月 9 日的更新确认了 2 月日期。工作流上，数据团队在 Unity Catalog 数据上定义客户实体与可复用属性，营销人员无需写 SQL 构建受众；交互工作（含受众预览）跑在客户提供的 Databricks SQL 仓库上，定时或按需同步把受众发到营销目的地、跑在无服务器计算上；Campaign Agents 经专用服务主体读取，带 Unity Catalog 权限与审计日志。更早的截止点是 12 月 15 日：此后不再支持直接使用生成的受众视图、属性视图与同步表等对象，Databricks 称这些对象将移入内部目录、Campaign Agents 工作流本身继续可用；受影响团队被指引在 12 月 15 日前联系 Azure Databricks 客户团队。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/databricks-customerlake-campaign-agents-ga-azure-aws-billing-dates)

### 9. Azure Databricks 预览 Genie One 账号级 URL：外部嵌入仍需 workspace ID（12 月 9 日发布说明，nl2sql.ai 12/10）

Azure Databricks 以公开预览推出系统生成的账号 URL，为 Genie One 提供单一入口、不再需要品牌主机名；12 月 9 日发布说明称已停止新开通自定义 URL，已启用的继续可用，现有自定义 URL 不能改名、生成的主机名也不能改。开通分阶段推进：生成主机名出现在账号控制台后，管理员可启用并可选把旧 workspace URL 重定向过去，Genie One 在该主机名的 `/one` 路径。账号级入口不扩大数据访问：account-only 访问须单独启用，用户须经自动身份管理或账号级 SCIM 开通，Unity Catalog 权限仍决定可见范围；这类用户除非被分配到对应 workspace 并有 Consumer 访问，否则不能查询 workspace 绑定数据。外部嵌入看板迁到新主机名时，嵌入应用还须把目标 workspace ID 同时传给 OIDC token 请求与看板 tokeninfo 请求。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/azure-databricks-generated-account-url-genie-one-embeds)

### 10. AWS Quick 语音预览：可语音提问，审批仍须点击（12 月 9 日发布，nl2sql.ai 12/10）

AWS 12 月 9 日宣布 AWS Quick 语音对话预览：用户可在桌面应用或 iOS、Android 应用中语音提问并听取回答。但当 Quick 请求发送、发布或更改的许可时，用户必须在屏幕上做决定，预览不接受语音批准。AWS 举例称，起草回复与发送是两步：请求发送批准时显示允许或拒绝的卡片；语音模式可交接研究等多步工作并在结果就绪时通知用户。语音模式使用与聊天相同的连接数据源、权限与 agent；公告演示的是日历、邮件、消息与研究，未报告 SQL 生成的变化，也未给出语音分析准确率测试。语音模式支持两个 AWS 区域（北弗吉尼亚与俄勒冈），会话在 15 分钟无对话轮次后结束。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/aws-quick-voice-preview-on-screen-approvals)

### 11. Simon Willison 发布 datasette-llama-server：本地模型供 Datasette Agent 提示（12 月 9 日）

Simon Willison 12 月 9 日发布新插件 datasette-llama-server，用 llama.cpp 的 llama-server 子进程在 Datasette 内服务本地模型，Datasette Agent 可直接提示这些模型。插件提供选择加载哪些模型、从 Hugging Face 安装新模型的页面，经 llama-server 的 HTTP 接口做模型加载与状态检查。Advent 第 9 天视频演示用两个 Qwen 模型探索数据、回答问题并用 Datasette Apps 建自定义看板：Qwen 3.5 4B 为 2.7 GB，Qwen 4 35B-A3B 为 58.8 GB；Willison 称模型安装后全部工作可离线运行。另有 datasette-llama-server-mac 1.1.1a0 把 macOS 版 llama-server 二进制打包进插件，一条 uvx 命令同时启动 Datasette、Datasette Agent 与本地模型服务器。
- [Simon Willison 原文（12/9）](https://simonwillison.net/2026/Dec/9/running-local-llms/)

## 新闻网站

### 12. CData 公布 Connect AI Gateway 基准：称 token 降 93%，基准由厂商自跑（12 月 10 日）

CData Software 12 月 10 日称，其 Connect AI Gateway 以中位 83,000 token 达到与开源 MCP 网关 120 万 token 相同的正确答案，降幅 93%；每个正确且受治理任务的成本为 0.26 美元，对开源网关的 5.67 美元。基准由 CData Labs 运行并发布可复现套件：27 个模型、3 项任务、2 种网关条件、每种跑 5 次，共 810 次运行；任务是跨 CRM、云数据仓库与 IT 服务管理系统的账户健康查询，数据集为合成数据、约 1,200 个账户。Connect AI Gateway 解决 83% 的任务，开源网关为 36%；到相同正确答案的中位工具调用为 8 次对 88 次。93% 的 token 数字只统计两个网关都解决的模型与任务组合。读任务上，Connect AI Gateway 有 7% 的回答自信但错误，开源网关为 27%；写任务上，10% 的运行（5 个模型）在 Connect AI Gateway 上产生了未授权或重复写入。完整重跑需要 Connect AI 账号、CRM、仓库、ITSM 系统、Docker 与所测模型提供方的 API 密钥。
- [FairsOnline 报道（12/10）](https://fairsonline.org/cdata-connect-ai-gateway-cuts-tokens-93-mcp-benchmark)

### 13. Redpanda Agent Kill Switch 与 Agentic SQL 正式可用（12 月 8 日宣布）

Redpanda 12 月 8 日宣布 Agent Kill Switch 与 Agentic SQL 正式可用。Agent Kill Switch 在 Redpanda AI Gateway 处停止 agent，可自动触发或带人工介入。Agentic SQL 把多次 MCP 工具调用合并为一条查询，跨 Salesforce、Jira 与 ServiceNow 联邦提问，由 Redpanda SQL 引擎做计算。
- [Wisevoter 报道（12/8）](https://wisevoter.com/world/us/2026/12/08/redpanda-agent-kill-switch-agentic-sql)

### 14. JetBrains 把 DataGrip 带进 VS Code：编码 agent 可查 41 种数据库（12 月 8 日发布，12 月 9 日报道）

JetBrains 12 月 8 日发布 DataGrip 的 VS Code 扩展（预览）：安装后 Claude Code、Codex 等 agent 可直接连接数据库，读表结构、写 SQL、跑查询、导入导出数据，覆盖 41 种数据库。agent 经 MCP 工具与捆绑技能访问数据库，操作分四类、每类有独立开关；text-to-SQL 技能要求 agent 写 SQL 前先看真实表名与列名；查询结果在聊天中以可排序、可筛选表格呈现，可一键在完整数据编辑器打开；可导入 CSV、Excel、JSON、Parquet，导出为 CSV、JSON、Excel 或 SQL INSERT。扩展仍为预览：JetBrains 称当前权限检查为基础版，更完整的安防系统定于 2027 年初，每个预览构建在构建日期 30 天后过期，查询历史仍在开发中、计划 2027 年初推出。扩展 ID 为 JetBrains.datagrip-server。
- [JetBrains 博客原文（12/8）](https://blog.jetbrains.com/datagrip/2026/12/08/datagrip-comes-to-vs-code-database-tools-for-you-and-your-ai-agents/)

### 15. Yarnit CORD 在 BIRD Mini-Dev 报 90.93%，生成管线不公开（nl2sql.ai 12/9）

Yarnit CORD 的开放提交在 BIRD Mini-Dev 报 90.93%，提交包含全部 1,500 条 SQL 预测，但生成这些预测的管线不公开；重打分输出不等于复现运行。MySQL 分数比 SQLite 低约 6 个百分点。
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news?category=benchmark)

### 16. CSVStorm 审计：两个解析器都返回全部 69 个文件，混合解析器多对 20 个（nl2sql.ai 12/10）

nl2sql.ai 12 月 10 日审计昨日收录的 CSVStorm 结果：GPT-5.6 Sol 与 DuckDB 的混合解析器和 CleverCSV 都对全部 69 个文件返回了输出，精确重建分别为 58 个与 38 个，混合解析器多对 20 个；保存的文件级结果显示这一增益不是全胜。
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news?category=benchmark)

## 论文 / arXiv

### 17. Multiplicity Amnesia and Paralysis in LLM Data Agents：无辅助 agent 在 18/28 个空仓会话报告虚假子群（arXiv:2612.15333，12 月 9 日提交）

有 SQL 访问权的 LLM agent 会测试许多子群假设并报告最 striking 的结果。该研究区分两种失败：无辅助 agent 数不清自己测了多少次、报告噪声（multiplicity amnesia）；被提示要严格的 agent 过度纠正、几乎什么都不报（multiplicity paralysis）。研究比较统计学家提示、分层统计与 SignalGuard——一个记录数据库实际评估的每个假设、并按搜索的相关调整广度认证发现的账本。两项预注册研究共 328 个会话、四个前沿模型，在已知真值的合成信用仓库上：无辅助 agent 在 18/28 个空仓会话报告虚假子群，SignalGuard 与提示版统计学家均为 0/28（单侧 Fisher p = 6.2e-8）；统计学家找回 13.9% 的植入信号，SignalGuard 为 55.6%。nl2sql.ai 12 月 10 日的基准报道给出 Study 2 的另一组计数：无辅助 agent 在 21/28 个会话报告至少一个虚假子群，SignalGuard 为 4/28；拿到相同分层统计但无账本与裁决的统计学家提示组为 6/28，植入信号找回率 69.4%，SignalGuard 为 57.2%，该找回率差异为描述性、非预注册方向检验。本地复现中，Gemma 4 31B 在统计学家提示下 15/28 个空仓会话报告噪声，SignalGuard 为 5/28（Holm 调整 p = 0.017），但该对比中提示与账本同时改变。研究工件含 harness、逐会话数据与无需新模型调用即可重算结果的脚本。
- [arXiv:2612.15333](https://arxiv.org/abs/2612.15333v1)
- [nl2sql.ai 报道（12/10）](https://nl2sql.ai/news/signalguard-sql-agents-null-warehouse-false-subgroups)

### 18. FINCH 2.0：金融对话式 text-to-SQL 中知道何时不回答（arXiv:2612.14463，12 月 9 日提交）

LLM 在单轮 text-to-SQL 上表现好，但在多轮、歧义或分析复杂的提问上退化；现有基准把这些能力分开测，没有一个把逐轮的回答、澄清或拒绝决定与复合查询及同轮的对抗变体结合。FINCH 2.0 面向金融：种子规划器在 LLM 写任何文本前，先按六个系列的 43 个协议固定每段对话结构，得到 16 个数据库、7 个金融垂直领域、469 张表、3,674 列、13,024 段对话、176,860 轮，其中 158,118 轮是可回答的问题-SQL 对。自动化检查验证每一轮，七位领域专家把抽样的 1,287 轮中 86.0% 评为完全正确（测试集 95.7%）。SQL 质量从简单查询的 0.53–0.57 降到困难查询的 0.28–0.33。
- [arXiv:2612.14463](https://arxiv.org/abs/2612.14463v1)

## 社交媒体

本期社交媒体层未见可核实的数据代理新内容。

## 今日回顾

Google 12 月 9 日宣布 Gemini agent 面向企业全球扩展，预览中可用自然语言查询 Databricks 与 Snowflake 数据，Knowledge Catalog 默认开启（预览），minis 同步进入预览，Google 称准确率接近 4 倍、延迟最多降 33%、token 最多降 75%。Google Cloud 12 月 10 日发布 Knowledge Catalog 指标定义接入演示，无目录时测试 agent 给出两个冲突的收入数字，有目录时每个忠诚度层级只给一个。Strategy 12 月 10 日发布 12 月版，Explorer 新增 Deep Dive 多源调查，Mosaic Ontology 用知识图谱给 AI agent 提供受治理的业务概念与关系。华为云 12 月 10 日在新加坡发布亚太企业级 agent 平台，AgentArts 12 月 30 日起在中国境外商用。微软 Fabric 数据 agent 查询模板进入预览，匹配时直接运行保存的 SQL、DAX 或 KQL 查询，微软称匹配时延迟降 20–30%。NVIDIA Auto Ontology 1.4.0 于 12 月 9 日发布，新增 BigQuery 连接器并默认开启 join 膨胀与空结果两项检查。Hex 12 月 8 日更新可把团队 Thread 转成 agent 测试。Databricks 定下 Campaign Agents 于 2027 年 1 月 11 日 GA，Azure 计费 2 月 1 日开始；Azure Databricks 预览 Genie One 账号级 URL。AWS Quick 语音预览可语音提问，审批仍须点击。Simon Willison 发布 datasette-llama-server，本地模型供 Datasette Agent 提示。CData 12 月 10 日公布 Connect AI Gateway 基准，称 token 降 93%，基准由厂商自跑。Redpanda 12 月 8 日宣布 Agent Kill Switch 与 Agentic SQL 正式可用。JetBrains 把 DataGrip 带进 VS Code，编码 agent 可查 41 种数据库。Yarnit CORD 在 BIRD Mini-Dev 报 90.93%，生成管线不公开；CSVStorm 审计称混合解析器精确重建 58 个文件、CleverCSV 38 个。arXiv 12 月 9 日提交有 Multiplicity Amnesia and Paralysis in LLM Data Agents（无辅助 agent 在 18/28 个空仓会话报告虚假子群）与 FINCH 2.0（金融对话式 text-to-SQL 基准）。

本期检索范围内，Anthropic、OpenAI、Amazon、Meta、Salesforce/Tableau、Snowflake、Oracle、SAP、IBM、Palantir 12 月 9 日至 10 日未见数据代理相关新发布（Google 的 Gemini agent 扩展与 Knowledge Catalog 演示、微软 Fabric 查询模板、AWS Quick 语音预览已收录）；阿里云、火山引擎、腾讯云、百度智能云、网易智企、京东云同期未见数据代理相关新发布（华为云 AgentArts 亚太发布已收录）；Aloudata、AskTable 察言观数、数花智算、数势科技、帆软、思迈特 Smartbi、观远数据、Kyligence、衡石科技同期未见新发布；ThoughtSpot、Sigma、AtScale、Alation、Atlan、DataHub、Collibra、Monte Carlo、Cube、dbt Labs 12 月 9 日至 10 日未见数据代理相关新发布（Hex、Omni 相关条目中 Omni 仅有 11 月 30 日当周变更日志的额度说明、未单独收录）；WrenAI、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL、Apache Gravitino 12 月 9 日至 10 日均无实质新版本；Spider 2.0、DABstep、DAComp 同期无新动态，BIRD 总榜无新增上榜（Yarnit CORD 为 Mini-Dev 开放提交）；arXiv 本期按关键词核实了 12 月 9 日提交的数据代理与 text-to-SQL 新论文，cs.IR 推荐代理方向未见 12 月 9 日至 10 日直接相关新首投；社交媒体层本期未见可核实的数据代理新内容。
