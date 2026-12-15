---
layout: post
title: "Data Agent Daily — 2026-12-15"
author: dad
date: 2026-12-15
image: "assets/images/covers/2026-12-15.svg"
description: "阿里巴巴开源企业级数据分析智能体 QwenPaw-Data 2.0，在伯克利 DataAgentBench 通用赛道以 90.33% 居首，技术报告同步发布。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 阿里巴巴发布并开源企业级数据分析智能体 QwenPaw-Data 2.0，技术报告同步公开；其在伯克利 DataAgentBench 通用赛道以 Claude Opus 5.5 基座取得 90.33%、Qwen4-Max 基座 85.62%，BIRD-INTERACT 主动交互榜 Lite 数据集第一。
- ClickHouse 12 月 14 日宣布完成 5 亿美元 E 轮融资，估值 250 亿美元，较 2026 年 1 月 D 轮的 150 亿美元上升；Palo Alto Networks 董事长兼 CEO Nikesh Arora 加入董事会，公司客户超过 5,000 家。
- Piano 12 月 15 日发布 Piano Agents，将 AI agent 内置于 Piano Analytics，用户经 Piano Chat 以自然语言交办分析任务，后台 agent 经移动 App 推送更新。
- Nasdaq 12 月 15 日在监管数据平台 AxiomSL 上线 agentic AI 能力 Regulatory Gateway Agent，称基准测试中关键流程耗时最多减少 59%；该平台被 90% 的全球系统重要性银行使用。
- Salesforce 与 Google Cloud 扩大战略合作推出 Geminiforce，将 Salesforce、Slack 与 Tableau 接入 Gemini agent；Salesforce in Gemini 插件为 beta，Tableau 经自托管 MCP server 以自然语言问数并生成可视化。
- Denodo 12 月 14 日发布 Platform 9.6，扩展知识图谱并经 MCP 向外部 AI agent 开放业务术语、指标视图、数据所有权与质量评分及 agent skills。
- DataQuark 12 月 15 日发布营销分析 agent 产品 Atlas 与 AreaIQ，并为营销组合建模产品 AdAlchemy 增加 agentic 数据准备能力。
- 开源框架 DataAgent 发布 v0.1.0，定位可配置 AI 数据 agent，含专用 NL2SQL 管线，要求 Python 3.11 以上，附中英文文档。
- 衡石科技更新 HENGSHI ChatBI：Agent 模式可拆解复杂问题并多步查询，新增分析模板、一键生成看板、答案导出 PDF/Word，以及 iframe、JS SDK、API 三种集成方式。
- Aloudata 发布博客《从 Headless BI 到 Headless Data Agent》，提出数据平台需接管「取数最后一公里」、以语义层与上下文为 Agent 供数。
- 华为云 12 月 15 日联合任意门、元汐发布多场景交互 AI 硬件解决方案，智果 AgentArts 开放 6,000 多个模型、数据集与 Skill 等智能体资产，已服务 1,000 多家企业。
- 马德里 AI 数据基础设施公司 Burger Index 12 月 15 日完成 400 万美元种子轮，计划把食品与杂货数据平台从 30 多个国家扩展到 53 个国家。
- 零售数据初创公司 CenterCheck 12 月 15 日宣布完成 200 万美元 pre-seed 融资，用于推进门店级消费者支出情报技术。
- Anthropic 12 月 15 日发布内部 agent 使用报告：2026 年 10 月其最常用内部 agent 平台同时运行约 43,000 个 agent，员工约 5,300 人；3 月时 97% 的公开消息来自人，10 月超过 99% 来自 agent。

## 公司发布 / 官方博客

### 1. 阿里开源 QwenPaw-Data 2.0（12 月 15 日报道）

阿里巴巴发布并开源企业级数据分析智能体 QwenPaw-Data 2.0，面向完整分析任务而非一次问答：澄清需求、确认口径、制定计划、跨数据源取数、异常诊断、维度下钻、归因、生成报告与结果复核，用户可在过程中确认、调整与追问，任务中沉淀的口径与方法可用于后续改进。公开评测方面，QwenPaw-Data 在伯克利 DataAgentBench 通用赛道以 Claude Opus 5.5 基座取得 90.33%、Qwen4-Max 基座 85.62%、Qwen3.8-Max 基座 82.01%；截至 12 月 11 日，在 BIRD-INTERACT Overall 主动交互（a-Interact）榜单取得 Lite 数据集第一，Full 数据集位居采用国产基座模型的参评系统第一。该系统已是阿里云 MaxCompute Max Agent 与 Hologres Agent 的技术底座，服务金融、游戏、移动互联网应用服务等行业客户。2.0.0 已上 PyPI，GitHub release 含七个包及校验和，技术报告 2.0 同步公开。

- [科技区角报道（12/15）](https://m.x-techcon.com/article/218090.html)
- [GitHub 仓库 agentscope-ai/QwenPaw-Data](https://github.com/agentscope-ai/QwenPaw-Data)

### 2. ClickHouse 完成 5 亿美元 E 轮、估值 250 亿美元（12 月 14 日）

ClickHouse 12 月 14 日宣布完成 5 亿美元 E 轮融资，由 Growth Equity at Goldman Sachs Alternatives 领投，Qube Research & Technologies 与 Archerman Capital 等新投资者参投，估值 250 亿美元，高于 2026 年 1 月 D 轮的 150 亿美元。Palo Alto Networks 董事长兼 CEO Nikesh Arora 加入董事会。公司称客户超过 5,000 家，包括 Tesla、Meta、Visa、Cisco、Ramp、Lovable 与 Sierra；新资金将投入数据平台研发与大企业市场拓展，重点包括 ClickHouse Managed Postgres、Observability、Langfuse 与 Security。CEO Aaron Katz 在公告中表示，单个 agent 任务可触发数百次查询，乘以数百万 agent 后成本会迅速失控。

- [ClickHouse 官方博客（12/14）](https://clickhouse.com/blog/clickhouse-raises-500-million-series-e)
- [TechCrunch 报道（12/14）](https://techcrunch.com/2026/12/14/clickhouse-raises-500m-at-25b-valuation-from-goldman-sachs/)

### 3. Piano 发布 Piano Agents（12 月 15 日）

Piano 12 月 15 日宣布 Piano Agents，将 AI agent 内置于 Piano Analytics：用户经 Piano Chat 以自然语言对话交办业务目标，agent 自行规划分析步骤、构建输出并汇报发现与建议；后台 agent 全天候监控工作区，经 iOS 与 Google Play 上的 Piano Agents App 推送变化摘要。覆盖流量模式、受众行为、产品与内容表现等分析。

- [GlobeNewswire 新闻稿（12/15）](https://www.globenewswire.com/news-release/2026/12/15/3421325/0/en/piano-launches-intelligent-agents-that-help-teams-make-decisions-in-time-to-act.html)

### 4. Nasdaq AxiomSL 上线监管报告 agent（12 月 15 日）

Nasdaq 12 月 15 日在其监管数据、报告与情报平台 AxiomSL 上线 agentic AI 能力，核心为 Regulatory Gateway Agent，处理数据异常根因分析、自然语言信息汇集、数字溯源等耗时环节，称基准测试中关键流程耗时最多减少 59%。AxiomSL 被 90% 的全球系统重要性银行使用，支持 65 多个国家 170 多个监管机构的报告要求；agent 汇集的证据附带可追溯的数据血缘。

- [Morningstar 转载 GlobeNewswire 新闻稿（12/15）](https://www.morningstar.com/news/globe-newswire/9896146/nasdaq-axiomsl-integrates-agentic-ai-capabilities-to-transform-regulatory-reporting)

### 5. Salesforce 与 Google Cloud 推出 Geminiforce（12 月 9 日宣布，12 月 15 日韩国发布）

Salesforce 与 Google Cloud 扩大战略合作，推出 Geminiforce，将 Salesforce、Slack 与 Tableau 接入 Google 的 Gemini agent。Salesforce in Gemini 插件处于 beta，销售人员可在 Google 办公工具中用 Salesforce 实时客户数据生成客户分析报告、销售演示并起草邮件；Slack in Gemini 已可用，可在 Gemini 中搜索 Slack 对话与发送消息，Gemini in Slack 后续上线；Tableau in Gemini 经企业自托管 MCP server 提供，用户以自然语言提问即可分析或可视化 Tableau 中的公司数据，托管版插件在后续版本计划中。KPMG US 作为战略设计伙伴参与，已识别 20 多个潜在用例。Salesforce 韩国 12 月 15 日对外发布该合作。

- [CHOSUNBIZ 报道（12/15）](https://biz.chosun.com/en/en-it/2026/12/15/XPH5Q5YKYFA5HJAVKIYFURVOUY/)
- [Voice&Data 报道（12/15）](https://www.voicendata.com/enterprise/google-cloud-salesforce-add-ai-to-enterprise-communication-12911965)

### 6. Denodo Platform 9.6 经 MCP 开放业务元数据（12 月 14 日）

Denodo 12 月 14 日发布 Platform 9.6：扩展知识图谱，将业务术语、规则、指标视图与底层数据集相连，数据所有权、质量评分等自定义属性可经 MCP 供外部 AI agent 与对话式发现使用；Data Marketplace 新增 agent skills，以自然语言指令与配套资源描述特定任务，兼容的外部 agent 可经 MCP 访问。增强的指标视图把共享业务计算扩展到相关业务活动，并提供 Ossie 导入器复用语义与指标定义。

- [GlobeNewswire 新闻稿转载（12/14）](https://markets.financialcontent.com/newsok/article/gnwcq-2026-12-14-denodo-platform-96-expands-business-understanding-for-enterprise-ai)

### 7. DataQuark 发布营销分析 agent 产品线（12 月 15 日）

LS Digital 旗下数据、AI 与高级分析业务 DataQuark 12 月 15 日发布两款 agentic 营销产品 Atlas 与 AreaIQ，并为营销组合建模产品 AdAlchemy 增加 agentic 能力：Atlas 评估活动表现并建议预算再分配，AreaIQ 按需求、竞争与客户可达性识别高潜力城市与区域，AdAlchemy 2.0 以 agentic 数据准备加速营销组合建模的搭建。

- [Global Biz News Room 报道（12/15）](https://globalbiznewsroom.com/business/dataquark-unveils-its-agentic-ai-lineup-for-smarter-marketing-decisions-across-campaigns-locations-and-measurement)

### 8. 开源框架 DataAgent 发布 v0.1.0（12 月 15 日报道）

DataAgent 发布 v0.1.0，作为构建可配置 AI 数据 agent 的首个版本基线：agent 可理解数据、由自然语言生成 SQL 并执行完整数据工作流，面向企业数据问答、业务分析与科学数据探索。v0.1.0 含专用 NL2SQL 管线，覆盖自然语言问题到数据库操作的完整过程；要求 Python 3.11 以上，仓库 docs/ 目录附中英文文档，涵盖安装、快速开始、架构、核心功能、SDK 与 A2A API 及 NL2SQL 应用开发。

- [UNDERCODE NEWS 报道（12/15）](https://undercodenews.com/dataagent-v010-launches-as-an-open-framework-for-configurable-ai-data-agents-nl2sql-and-enterprise-analytics-video/)

### 9. 衡石 HENGSHI ChatBI 功能更新（近日）

衡石科技发布 ChatBI 功能更新说明：Agent 模式可推断分析意图、拆解复杂问题、在用户权限范围内检索数据资产并多步查询；新增分析模板，管理员在 Agent 调优页维护模板，用户点击模板卡即可带入问题；桌面端支持一键把会话中的多张图表生成看板，单个答案可导出 PDF 与 Word；移动端与语音输入已可用。集成方式包括 iframe、JS SDK 与 API，Data Agent 还支持经全局 JS 注册自定义工具，把企业知识库、工单、订单等 HTTP 接口包装为 agent 可调用工具。数据准备侧可在数据集知识管理中维护字段定义、指标解释、同义词与口径说明。

- [衡石科技官方更新说明](https://www.hengshi.com/en/News/chatbi-data-analysis-agent-feature-update.html)

### 10. Aloudata：从 Headless BI 到 Headless Data Agent（近日）

Aloudata 发布博客《从 Headless BI 到 Headless Data Agent》，回顾 2025 年 ChatBI 的自然语言对话取数与 2026 年 Data Agent 承担连续追问、工具调用与完整分析交付的变化，提出 Data Agent 将走向 Headless 化：数据平台以语义层与上下文为核心底座，并接管「取数最后一公里」，在支持前端灵活消费的同时守住后端口径一致。

- [Aloudata 官方博客](https://aloudata.com/blogs/headless-bi-to-headless-data-agent)

### 11. 华为云联合任意门、元汐发布 AI 硬件方案（12 月 15 日）

华为云 12 月 15 日与上海任意门、上海元汐联合发布多场景交互 AI 硬件解决方案，首款产品「元力星星」同日亮相。华为云提供 Agentic Infra 与企业级智能体平台智果 AgentArts，任意门提供实时双工语音交互模型 Loxinity，元汐负责智能玩具、桌宠等硬件接入。智果 AgentArts 兼容 LangGraph 等主流框架，开放模型、数据集、Skill 等 6,000 多个智能体资产，已服务 1,000 多家企业、用户 20 余万，支持每分钟并发创建超过 5,000 个实例；互动类智能体端到端启动耗时低于 200 毫秒。

- [新智元报道（12/15）](https://aiera.com.cn/asi-post.html?id=127980)
- [ITBear 报道（12/15）](https://m.itbear.com.cn/html/2026-12/1629061.html)

## 新闻网站

### 12. Burger Index 完成 400 万美元种子轮（12 月 15 日）

马德里 AI 数据基础设施公司 Burger Index 完成 400 万美元种子轮，由 Vision Ventures 领投，Sparking Capital 与 Optiscape 参投。该公司为快商与食品配送领域提供实时食品数据平台，汇集并结构化网络市场情报；新资金将支持其从 30 多个国家扩展到 53 个国家。

- [CEO Connect Magazine 报道（12/15）](https://ceoconnectmagazine.com/burger-index-seed-funding-food-data-platform/)

### 13. CenterCheck 完成 200 万美元 pre-seed 融资（12 月 15 日）

零售数据初创公司 CenterCheck 12 月 15 日宣布完成 200 万美元 pre-seed 融资，用于推进门店级消费者支出情报技术；投资者名单未在公告中披露，消息由 Commercial Observer 报道。

- [Cross Bay Current 报道（12/15）](https://www.crossbaycurrent.com/news/retail-data-startup-centercheck-secures-2-million-pre-seed-funding)

### 14. Anthropic 发布内部 agent 使用报告（12 月 15 日）

Anthropic Institute 12 月 15 日发布报告《Evidence from scaling agents at Anthropic》，统计 2026 年 3 月至 10 月的内部 agent 使用：10 月其最常用内部 agent 平台同时运行约 43,000 个 agent，高于 8 月的约 30,000 个，同期员工约 5,300 人；3 月公开消息中 97% 来自人，10 月超过 99% 来自 agent。报告新增「团队规模因子」指标，14 项内部测试中取值 0.38 至 0.91，并记录了一个 agent 团队单日向另一团队请求许可 61,435 次的案例。

- [AI Hot New 报道（12/15）](https://aihotnew.com/en/news/anthropic-5-300-43-000-agent-llm-stats-0ef6a16a/)

## 论文 / arXiv

今日检索未发现与数据代理、数据科学代理或推荐代理直接相关的新 arXiv 首投论文；相关基准与评测动态已并入公司发布一节（如 QwenPaw-Data 的 DataAgentBench 与 BIRD-INTERACT 成绩）。

## 社交媒体

今日未检索到可核实原文的 Data Agent 相关社交媒体新动态。

## 今日回顾

12 月 15 日，阿里巴巴开源企业级数据分析智能体 QwenPaw-Data 2.0 并同步发布技术报告，其在 DataAgentBench 通用赛道取得 90.33%、BIRD-INTERACT 主动交互榜 Lite 数据集第一；ClickHouse 完成 5 亿美元 E 轮、估值 250 亿美元；Piano 发布内置于 Piano Analytics 的 Piano Agents；Nasdaq 在 AxiomSL 上线监管报告 agent，称关键流程耗时最多减少 59%；Salesforce 与 Google Cloud 的 Geminiforce 将 Salesforce、Slack 与 Tableau 接入 Gemini agent；Denodo Platform 9.6 经 MCP 向外部 agent 开放业务元数据与 agent skills；DataQuark 发布 Atlas、AreaIQ 与 AdAlchemy 2.0；开源框架 DataAgent 发布 v0.1.0；衡石更新 ChatBI 的 Agent 模式、分析模板与集成方式；Aloudata 发表 Headless Data Agent 博客；华为云联合任意门、元汐发布 AI 硬件方案，智果 AgentArts 开放 6,000 多个智能体资产；Burger Index 与 CenterCheck 分别完成 400 万美元种子轮与 200 万美元 pre-seed 融资；Anthropic 报告其内部平台 10 月同时运行约 43,000 个 agent、员工约 5,300 人。
