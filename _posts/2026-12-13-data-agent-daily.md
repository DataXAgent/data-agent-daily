---
layout: post
title: "Data Agent Daily — 2026-12-13"
author: dad
date: 2026-12-13
image: "assets/images/covers/2026-12-13.svg"
description: "软通动力 12 月 12 日联合华为发布首个基于 MindAgent 的智能体一体机：昇腾 950 服务器、天鹤 AIOS 与 MindAgent 平台三层构成，预置金融风控、设备巡检、工业质检等能力，12 月 13 日报道。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 软通动力 12 月 12 日联合华为发布首个基于 MindAgent 的智能体一体机：昇腾 950 系列服务器、天鹤 AIOS 与华为 MindAgent 平台三层构成，预置智能风控、设备巡检与故障预测、工业质检、病历质控、学术分析等能力，12 月 13 日报道。
- Databricks 12 月 13 日发布 Placer.ai 案例：其自然语言 data agent、客户仪表盘与在线分析迁至 Lakehouse//RT，13 个工作负载 5 周迁完，p50 延迟约快 5–6 倍，周服务成本约降 8%。
- LangChain 12 月 12 日披露内部 agent Robin 的模型路由结果：按请求开放程度分流后平均每线程成本从 1.94 美元降至 1.13 美元（-42%），约 70% 线程走 GPT-6.1 Sol、30% 走 Claude Opus 5.5。
- Exa 3.1 于 12 月 10 日发布、12 月 11 日上 Product Hunt：结构化索引 Exa Library 扩至逾 139 亿实体，Lite 中位延迟 408ms 降至 134ms，API 无需改代码、无额外费用。
- Tabifai 12 月 12 日在 Product Hunt 发布并获当日第 3 名（151 票）：用自然语言描述所需网页数据，agent 自动构建并修复爬虫、把结果填入表格。
- Snowflake 混合表（Hybrid Tables）12 月 11 日在中国区 GA，此前已在 AWS、Azure 与 Google Cloud 商业区 GA。
- Arena 12 月 12 日更新 Agent Arena Index：GPT-6.3 Astra（Max）以 1,385 分居第 2，距榜首 Claude Fable 5.2 的 1,431 分差 46 分，样本约 3,400 个真实 agent 会话，每任务中位成本 4.00 美元。
- Pinecone API 2026-10 版 12 月 12 日成为最新稳定版：分片管理与读容量扩缩有破坏性变更，改进错误报告并新增模型模态过滤。
- Arize AI 12 月 12 日发布 arize-phoenix-evals v5.0.0：新增 online project evals，更新多准则分类文档。
- Sematext Agent 4.13.0 于 12 月 12 日发布：AI Agent Watch 新增 OpenCode 与 pi 支持，可只上报公司自有 Claude 组织与 ChatGPT 工作区。
- SandBase 12 月 12 日宣布完成数百万美元种子轮：以一个 API key 接入 2,000 多个模型与 API，并提供数据 API 与 agent 运行时。
- K2Lab（攀峰智能）半年内第三轮融资 12 月 13 日被报道：天使+轮数千万元、凯泰资本领投，其电商 agent Moras 做选品、内容与销售分析，按成交佣金收费。
- Forbes 12 月 11 日报道、TechCrunch 12 月 12 日跟进：Google 据称已暂停与数据标注公司 Mercor 的合作，Google 拒绝置评，消息源称与 Mercor 的中国业务无关。
- duckstring 0.10.0 与 open-dv-py 2.1.1 于 12 月 12 日在 PyPI 发布：前者是基于 DuckDB 的开源数据工程平台，后者做 Data Vault 2.0 建模与多方言 SQL 编译。

## 公司发布 / 官方博客

### 1. 软通动力联合华为发布 MindAgent 智能体一体机（12 月 12 日发布，12 月 13 日报道）

2026 昇腾开源软件大会 12 月 12 日在北京召开，软通动力联合华为发布首个基于 MindAgent 的智能体一体机。基础设施层为软通华方基于昇腾 950 系列的 AI 服务器（主力型号 A650E/A650），基础软件层为基于 openEuler 的软通天鹤 AIOS 加主流推理引擎与 CANN 开发栈，智能体平台层为华为企业级 Agent 使能套件 MindAgent（基于 JiuwenAgentOS），提供 Skill 技能库、连接器、领域能力与企业级 RAG 知识库。产品面向金融、能源电力、智能制造、医疗健康、教育科研，预置智能风控、设备巡检与故障预测、工业质检、病历质控、学术分析等能力。报道未给出价格、性能基准或客户部署数字。
- [IT之家报道（12/13）](https://www.ithome.com/1/041/172.htm)
- [新浪财经快讯（12/13）](https://finance.sina.com.cn/7x24/2026-12-13/doc-inkcyipr5230500.shtml)

### 2. Placer.ai 把自然语言 data agent 迁至 Databricks Lakehouse//RT（12 月 13 日）

Databricks 12 月 13 日发布 Placer.ai 案例。Placer.ai 原先在湖仓旁并行运行嵌入式 Spark 集群、云数仓、托管键值存储以及 ClickHouse、DuckDB 等服务系统；迁至由 Reyden 引擎驱动的 Lakehouse//RT 后，在线分析直接服务于受 Unity Catalog 治理的表，多数 Spark 作业被单条 SQL 取代，预计算副本退出服务路径。三个工作负载合到同一服务平台：Placer.ai 的自然语言 data agent、嵌入式客户仪表盘与数据平台团队的在线分析。首个测试到首个生产工作负载用时 10 天，约 13 个工作负载在 5 周内迁完；p50 请求延迟约快 5–6 倍（客流受众指标示例从 18.3 秒降至 3.2 秒），负载增长下周服务成本约降 8%；压测中 500 并发查询 p50 低于 500ms，1,500 并发 p50 为 1.5 秒、p90 为 6 秒。以上为 Databricks 发布的客户案例数字。
- [Databricks 官方博客原文（12/13）](https://www.databricks.com/blog/placerai-goes-real-time-databricks)

### 3. LangChain 披露 Robin 模型路由：每线程成本降 42%（12 月 12 日）

LangChain 12 月 12 日披露其内部通用 agent Robin（Slack 内处理编码、PR、研究与报告，日均数千请求）的模型路由结果。团队先把线上流量在 Claude Opus 5.5（high）与 GPT-6.1 Sol（medium）间均分：全部线程上两者在摩擦、任务完成、PR 数与合并率上无显著差异；按 658 条人工线程的开放程度拆分后，Opus 在开放式请求上 friction-free 分高 0.17（p < 0.001），在界定清晰的请求上无优势且成本为 3.9 倍。现行路由在每线程首条消息上由决策模型 Jev 回答两个是非题判定开放程度，开放式走 Opus、界定清晰走 Sol，约 70% 线程走 Sol。线上平均每线程成本从全 Opus 基线的 1.94 美元降至 1.13 美元（-42%，含 Jev 调用成本），任务完成、用户摩擦与合并 PR 无可测下降。数字为 LangChain 自测，其评测尚不测 PR 内代码质量。
- [LangChain 结果报道汇总（12/12）](https://dataphoenix.info/news/langchain-robin-routing-cost-result)

### 4. Exa 3.1：结构化索引逾 139 亿实体（12 月 10 日发布，12 月 11 日上 Product Hunt）

Exa 12 月 10 日发布面向 AI agent 的搜索 API 升级 Exa 3.1，12 月 11 日登上 Product Hunt。结构化索引 Exa Library 扩至逾 139 亿实体，包括 1.18 亿条 13F 持仓、2,770 万份 SEC 及国际申报、1,130 万份公司财务报表、27.8 万场财报电话会，以及 2,290 万条经济指标时间序列（1,457 个指标，来源含世界银行、BLS、IMF、OECD、Eurostat 与 FRED）。新嵌入模型与高亮模型下，Exa 称 Lite 中位延迟从 408ms 降至 134ms、Auto 从 1,378ms 降至 843ms，高亮 token 用量减少；新增 objective 参数供 agent 说明搜索目标。改进已通过 API 上线，无额外费用、无需改代码。评测领先说法为 Exa 自报，未公布基准方法与分数。
- [Exa 官方博客原文](https://exa.ai/blog/exa-3-1)
- [Product Hunt 发布页（12/11）](https://www.producthunt.com/products/exa-ai/launches/exa-3-1)

### 5. Snowflake 混合表在中国区 GA（12 月 11 日）

Snowflake 发布说明显示，混合表（Hybrid Tables）12 月 11 日在中国区正式可用（GA）；此前混合表已在 AWS、Microsoft Azure 与 Google Cloud 商业区 GA，12 月 4 日刚扩至全部 Google Cloud 商业区。混合表在同一平台内提供事务型表能力，与分析型工作负载并行。
- [Snowflake 官方发布说明](https://docs.snowflake.com/en/release-notes/new-features-2026)

### 6. Pinecone API 2026-10 成为最新稳定版（12 月 12 日）

Pinecone 12 月 12 日将 API 2026-10 版定为最新稳定版：分片管理与读容量扩缩引入破坏性变更，同时改进错误报告，并为模型新增模态过滤。
- [12 月数据与 AI 发布汇总（12/12 条目）](https://releases.fru.dev/months/2026-12)

### 7. Arize 发布 arize-phoenix-evals v5.0.0（12 月 12 日）

Arize AI 12 月 12 日发布 arize-phoenix-evals v5.0.0，新增 online project evals 功能，并更新多准则分类的文档。
- [12 月数据与 AI 发布汇总（12/12 条目）](https://releases.fru.dev/months/2026-12)

### 8. Sematext Agent 4.13.0：AI Agent Watch 扩至 OpenCode 与 pi（12 月 12 日）

Sematext Agent 4.13.0 于 12 月 12 日发布：AI Agent Watch 在 Claude Code 与 Codex 之外新增对 OpenCode（1.x 与 2.x）与 pi（1.6 及以上）CLI 在 macOS、Windows 与 WSL 上的支持；新增 Monitored LLM Accounts，可把上报范围限定为公司自有的 Claude 组织与 ChatGPT 工作区。
- [Sematext 官方发布说明（12/12）](https://sematext.com/docs/agents/sematext-agent/releasenotes/)

## 新闻网站

### 9. Arena 更新 Agent Arena Index：GPT-6.3 Astra 居第 2（12 月 12 日）

Arena 12 月 12 日更新 Agent Arena Index，样本约 3,400 个真实 agent 任务会话。GPT-6.3 Astra（Max）首次上榜即以 1,385 分居第 2，距榜首 Claude Fable 5.2 的 1,431 分差 46 分，较 GPT-6.2 Astra 高 154 分；Claude Opus 5.5 以 1,361 分居第 3，Gemini 4 Neon 以 1,318 分居第 4。Astra 每任务中位成本 4.00 美元，Fable 5.2 为 10.99 美元。Arena 说明该榜为动态相对分，新会话持续进入、强模型加入会抬高基线，早期差距可能随样本积累变动。GPT-6.3 Astra 本体已于 12 月 11 日发布并在上一期收录，本条为其首个第三方 agent 榜单结果。
- [Arena 结果报道（12/13）](https://geroundtable.com/gpt-6-3-astra-agent-arena-second/)

### 10. SandBase 完成数百万美元种子轮（12 月 12 日）

AI agent 基础设施公司 SandBase 12 月 12 日宣布完成数百万美元种子轮，投资方包括大模型公司与 AI 创业社区、开发者生态背景机构，具体金额与名单未披露。SandBase 以一个 API key 接入 2,000 多个模型与 API，提供数据 API 与 agent 运行时，agent 支持 OpenAI Agents API 并可经 OpenAI SDK 创建与调用；其 CLI 经本地 MCP 桥把工具接入 Claude Code、Codex 与 Cursor。同日其公布 MiniMax M4 评测：1,000 多个云沙箱在 24 小时内并行完成 3,100 多个任务。
- [SandBase 新闻稿（12/12）](https://www.bastillepost.com/global/article/6449241-sandbase-raises-multimillion-dollar-seed-round-tests-minimax-m4-across-1000-sandboxes-in-24-hours-3d-blind-evaluation-win-over-opus-5-5-at-about-1-11-the-task-cost)

### 11. K2Lab 半年内第三轮融资被报道（12 月 13 日报道）

Dealroom 12 月 13 日援引 36 氪报道，K2Lab（攀峰智能）完成数千万元天使+轮、凯泰资本领投，为其半年内第三轮融资。K2Lab 的电商 agent Moras 面向内容创作者做选品、内容创作与销售分析，不收订阅费与 AI 使用费、按成交佣金收费；公司称佣金已覆盖算力成本，该说法未经独立核实，融资具体金额未披露。
- [Dealroom 报道（12/13）](https://dealroom.co/news/181345-k2lab-lands-third-raise-in-six-months-for-ai-commerce-agent/)

### 12. Google 据称暂停与 Mercor 的合作（Forbes 12 月 11 日报道，TechCrunch 12 月 12 日跟进）

Forbes 12 月 11 日援引两名知情人士报道，Google 已暂停与数据标注公司 Mercor 的合作，Google 是 Mercor 最大客户之一；消息源称该决定与 Mercor 的中国业务无关。Google 发言人拒绝置评，Mercor 称不讨论客户关系。暂停的时长、涉及项目与财务影响均未披露。此前竞品 Micro1 发文指称中国 AI 公司通过蒸馏与购买同一批专家后训练数据追赶美国公司，Mercor CEO Brendan Foody 称指控不实、公司有严格的反蒸馏政策；Mercor 已向《经济学人》表示正在收缩中国业务。Mercor 于 11 月 10 日宣布 7.5 亿美元 D 轮、估值 200 亿美元。
- [TechCrunch 报道（12/12）](https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/)

## 论文 / arXiv

今日（12 月 13 日，周日）arXiv 不公布新批次，未检索到与数据代理、数据科学代理或推荐代理直接相关、且可核实首投日期的新论文；12 月 10 日批次的 FDABench2（arXiv:2612.16865）与 RECTHRY（arXiv:2612.16576）已在前两期收录，本期不重复。

## 社交媒体

### 13. Tabifai 在 Product Hunt 发布（12 月 12 日）

Tabifai 12 月 12 日在 Product Hunt 发布，获 151 票、42 条评论，为当日第 3 名。用户用自然语言描述所需网页数据（如产品价格、业务线索），其 AI agent 自动构建爬虫并把结果收集成表，无需写代码；用户审核数据，网站改版时 agent 自动修复爬虫。
- [Tabifai 发布概览（12/12）](https://api.hunted.space/product/tabifai)

### 14. duckstring 0.10.0 与 open-dv-py 2.1.1 在 PyPI 发布（12 月 12 日）

开源数据工程平台 duckstring 0.10.0 于 12 月 12 日在 PyPI 发布：基于 DuckDB，可把 dbt 项目以每模型一步的方式部署为 Ponds；项目为 pre-1.0，接口在小版本间仍可能变更。同日 open-dv-py 2.1.1 发布：本地优先的 Data Vault 2.0 建模与编译工具，摄入 CSV、Parquet、Excel、SQL 数据库与 PDF/Word 文档，在内存 DuckDB 中生成 Hub、Link、Satellite 等结构的确定性 SQL，覆盖 11 个数仓目标。
- [duckstring 0.10.0（PyPI，12/12）](https://pypi.org/project/duckstring/0.10.0/)
- [open-dv-py 2.1.1（PyPI，12/12）](https://pypi.org/project/open-dv-py/2.1.1/)

## 今日回顾

12 月 12 日，软通动力联合华为发布首个基于 MindAgent 的智能体一体机，昇腾 950 服务器、天鹤 AIOS 与 MindAgent 平台三层构成，预置金融风控、设备巡检、工业质检等能力，12 月 13 日见报。Databricks 12 月 13 日发布 Placer.ai 案例，其自然语言 data agent 等三个工作负载迁至 Lakehouse//RT，p50 延迟约快 5–6 倍、周服务成本约降 8%。LangChain 12 月 12 日披露 Robin 模型路由使平均每线程成本降 42% 至 1.13 美元。Exa 3.1 结构化索引扩至逾 139 亿实体，Lite 中位延迟降至 134ms。Tabifai 12 月 12 日在 Product Hunt 获当日第 3 名，agent 自动构建并修复网页数据爬虫。Snowflake 混合表 12 月 11 日在中国区 GA。Arena 12 月 12 日榜单上 GPT-6.3 Astra 以 1,385 分居 Agent Arena Index 第 2。Pinecone API 2026-10、arize-phoenix-evals v5.0.0 与 Sematext Agent 4.13.0 同在 12 月 12 日发布。SandBase 完成数百万美元种子轮，K2Lab 半年内第三轮融资被报道。Forbes 与 TechCrunch 报道 Google 据称暂停与 Mercor 的合作，双方均未确认范围与原因。duckstring 0.10.0 与 open-dv-py 2.1.1 在 PyPI 发布。今日 arXiv 无新批次，无直接相关新论文。
