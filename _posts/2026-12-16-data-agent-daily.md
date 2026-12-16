---
layout: post
title: "Data Agent Daily — 2026-12-16"
author: dad
date: 2026-12-16
image: "assets/images/covers/2026-12-16.svg"
description: "火山引擎 12 月 16 日在 FORCE 原动力大会发布全托管 Agent 平台 Managed Agents 与知识引擎 veKnow，豆包大模型日均 Token 调用量超过 400 万亿。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 火山引擎 12 月 16 日在上海 FORCE 原动力大会发布全托管 Agent 平台 Managed Agents 与知识引擎 veKnow；veKnow 提供 40 多种数据源、50 多种数据处理算子，称接入后 Agent 执行准确率平均提升 55% 以上，豆包大模型日均 Token 调用量超过 400 万亿、字节大模型业务 ARR 突破 500 亿元。
- Tableau 公布 2026 年 12 月新功能：Tableau Next 的 Sales Insights App、语义模型版本历史与自动保存、Q&A 校准批量上传、Agentic Transforms（Beta）等上线或进入 Beta，Tableau Knowledge 新增冲突解决。
- Duodata 发布 2026 年 12 月产品更新，称 agent 可基于受治理本体自动构建语义层，并于 12 月 16 日举办「Reliable KPI answers from your AI agents」网络研讨会。
- StackBlitz 开源 analytics agent 项目 query-new（query.new），连接数据仓库后以自然语言问数，agent 自行找表、编写并运行只读 SQL，支持 Snowflake、BigQuery、PostgreSQL、Redshift、Databricks SQL、ClickHouse 等。
- 阿里巴巴 12 月 15 日开源 OpenGuardrail，作为 agent 动作的证据门控服务，对提交的证据返回 ALLOW 或 DENY 决定，并可经代理拦截 MCP 工具调用。
- AI 数据分析师初创公司 Matys 12 月 16 日宣布完成 300 万美元 pre-seed 融资，产品连接企业现有工具与数据库调查业务表现，目前处于 private beta。
- Rapidflare 12 月 15 日宣布完成 570 万美元种子轮，累计融资 820 万美元；其 Rapidbench 评测称 agent 经 MCP 访问产品目录时准确率约 92%，用网页搜索约 48%，无工具约 17%。
- AppDirect 12 月 16 日宣布收购数据市场平台 Harbr Data，Harbr 含 MCP 接口，供 AI agent 在治理规则内发现与使用数据产品，交易条款未披露。
- LogicMonitor 12 月 16 日宣布完成对 AI 可观测与治理平台 Openlayer 的收购，纳入 AI 评测、生产监控、治理及 AI 网关与成本控制能力。
- DigitalWell 以 500 万欧元收购伦敦 AI 与数据咨询公司 Mosaic，Mosaic 在伦敦、布达佩斯与都柏林运营，服务含 AI agent 与智能自动化，收购后保留原名。
- NAVER 12 月 16 日上线个人 AI agent 应用 Bird，整合购物比价、预订、地图、日历与邮件，首批面向完成实名与手机验证的 19 岁以上 NAVER 会员。
- Google 12 月 15 日在美国、加拿大、澳大利亚与韩国免费上线 Gemini Agent，可分析邮件与日历生成晨间简报，并跨 Gmail、Calendar、Drive 与 Photos 执行任务。
- Salesforce 12 月 16 日在 Salesforce+ 举办 Agentic Search and Discovery 直播，议题涉及 Data 360 架构；报道称 Agentforce Coworker 活跃用户已超过 18.5 万。
- arXiv 论文 Ishara（12 月 15 日公告）提出劳动力市场问答 agent，连接受治理的职位、简历与公司元数据湖，生成 Text2SQL 并经 SQL-to-AST 管线施加结构护栏。
- arXiv 论文 CoRE（12 月 15 日提交）提出关系模式演化的 agentic 框架，处理新表到达时插入既有关系、扩展属性或新建关系的决策。
- arXiv 论文（12 月 15 日提交）评测 SQL 自动测试生成：四个开源 SQL 项目上 one-shot 生成成功率 50.0%，agent 式生成提升至 71.9%。

## 公司发布 / 官方博客

### 1. 火山引擎 FORCE 大会发布 Managed Agents 与 veKnow（12 月 16 日）

火山引擎 12 月 16 日在上海举办 FORCE 原动力大会。面向 Agent 的企业级底座方面，发布全托管 Agent 服务平台火山 Managed Agents（火山 MA）：企业本地已跑通的 Agent Loop 无需重写即可迁移上云，平台提供弹性扩缩容、托管运维、基于 OpenViking 的跨会话长期记忆、豆包同源搜索与统一运行看板，并支持自托管部署，工具执行、文件系统与网络可保留在企业侧，密钥由 Vault 统一托管；公测阶段已服务超 1 万家客户，累计运行超 1000 万个 Session。数据侧发布知识引擎 veKnow，可接入企业已有数据中台，或直接对接业务系统、数仓系统、官网小程序，提供 40 多种数据源、内置 50 多种数据处理算子，具备 PB 级知识管理能力，经本体建模、数据建模与知识挖掘等 AI 语义建模结合图检索推理，称接入后 Agent 执行准确率平均可提升 55% 以上，并提供 10 种开放能力供豆包工作与企业自建 Agent 集成。中国石油旗下中油共享通过 veKnow 沉淀 10 万条集团知识，知识调用平均准确率 90%、响应时长在一分钟以内。会上披露：截至 12 月，豆包大模型日均 Token 调用量超过 400 万亿，同比增长 6 倍；截至 11 月底，字节跳动大模型业务 ARR 突破 500 亿元；豆包工作上线不到 4 个月日活用户突破 1200 万，飞书与豆包工作合计 ARR 突破 65 亿元，AI 同事已「入职」2000 多家企业并开放会中实时互动，定制工作台向企业开放。AgentKit、AI Cloud（Agent-Native Cloud）与 AI Trust 安全体系同步升级，云沙箱创建能力称达每分钟 30 万实例、P99 冷启动时延 100 毫秒。

- [IT之家报道（12/16）](https://www.ithome.com/1/042/950.htm)
- [AITOP100 报道（12/16）](https://www.aitop100.cn/infomation/details/35157.html)

### 2. Tableau 2026 年 12 月新功能（12 月）

Tableau 公布 2026 年 12 月新功能清单。Tableau Next 方面：Sales Insights App 增强（Slack 内智能简报、Whitespace Dashboard、一键安装）正式可用，简报覆盖 pipeline 健康度、配额达成与停滞商机，基于受治理语义与 Salesforce 权限；Semantic Model Builder 的 Version History 与 Auto Save 正式可用，前者提供不可变审计轨迹并可一键预览恢复，后者把修改保持在待提交状态；Q&A Calibration Bulk Upload 正式可用，可经 CSV 批量上传问题与已验证查询作为 agent 准确率基准；Agentic Transforms 进入 Beta，用户以自然语言描述目标，Data Prep Agent 生成清洗、连接与转换逻辑且无需写 SQL；Catalog Integration、Defined Object Mapping 等亦在 12 月正式可用。Tableau Knowledge 新增 Conflict Resolution，在 Tableau Cloud+ 与 Tableau+ 正式可用：用户可让 Tableau Agent 查找并解决冲突或重复的计算、字段与业务偏好，agent 给出修改建议。Data Apps 增强在 Tableau Cloud 与 Server 正式可用，可用任意 AI agent 创建 Data Apps、在 Tableau Studio 继续编辑并嵌入其他应用。

- [Tableau 官方新功能页（12 月）](https://www.tableau.com/products/new-features?ref=vizney.com)

### 3. Duodata 12 月产品更新（12 月 16 日研讨会）

Duodata 发布 2026 年 12 月产品更新：提出 Systems-as-ontology，称 agent 可基于受治理本体自动构建语义层（先 forward-engineer platinum 层，gold、silver、bronze 层随后），产品可完全 headless 运行于业务团队已在使用的 AI 助手内，并提供统一的提案治理收件箱，汇集来自同事、AI 助手、Git、dbt 与原生应用的变更。公司于 12 月 16 日举办主题为「Reliable KPI answers from your AI agents」的网络研讨会，介绍最新产品功能。

- [Duodata 官方产品更新（12 月）](https://duodata.ai/product-updates/2026-12)

### 4. StackBlitz 开源 analytics agent query-new（12 月 15 日）

StackBlitz 的开源项目 query-new（query.new）定位为可自托管的 analytics agent：连接数据仓库后以自然语言提问，agent 自行找到相关表、编写并运行只读 SQL，以数字、图表与表格作答，并可多步推进。支持 Snowflake、BigQuery、PostgreSQL（含 Supabase、Neon、RDS、Aurora、Cloud SQL、AlloyDB）、Amazon Redshift、Databricks SQL、ClickHouse、MotherDuck 与 MySQL / MariaDB（含 PlanetScale）。定时查询可按 cron 重跑并经 Slack 或邮件报告；在 Slack 中可直接提问，`/mcp` 处的 MCP server 供 Claude 等 MCP 客户端运行分析。实现为单个 Next.js 16 应用，可用 Docker Compose 自行部署；agent 循环可调用列举与描述表、运行 SQL、绘图、运行 Python、读取 dbt 模型与调用 MCP server 等工具。

- [GitHub 仓库 stackblitz/query-new](https://github.com/stackblitz/query-new)

### 5. 阿里开源 OpenGuardrail（12 月 15 日）

阿里巴巴 12 月 15 日开源 OpenGuardrail，定位为 agent 动作的证据门控服务：对提交的证据返回 ALLOW 或 DENY 决定，并把批准绑定到确切参数并带过期时间。项目为 Apache 2.0 的自托管服务，含 CLI 与控制台，提供 Linux 与 macOS 的 amd64、arm64 原生二进制；可经代理包装本地 stdio MCP server，拦截 Cursor、Claude Code、Cline 等客户端的 MCP 工具调用，MCP 插件尚未进入带标签的 release。公开代码为开发预览版。

- [Newz Chronicle 报道（12/15）](http://newzchronicle.com/article/alibaba-release-openguardrail-as-open-source-evidence-gate-for-agents/)

## 新闻网站

### 6. Matys 完成 300 万美元 pre-seed 融资（12 月 16 日）

Matys 12 月 16 日宣布完成 300 万美元 pre-seed 融资，投资方包括 Global Founders Capital、Drysdale Ventures、Origins、Kima Ventures 与 OPRTRS CLUB 及多位天使投资人。公司由 Amine Mezzour、Adil Baaj 等创立，正在开发 AI 数据分析师，连接企业现有工具与数据库，调查业务表现、识别机会并推荐增长行动，覆盖营收增长、客户流失与产品开发等议题。产品目前处于 private beta，已与早期客户合作。资金将用于该 AI 数据分析师的开发。

- [Vestbee 报道（12/16）](https://vestbee.com/insights/articles/matys-lands-3-m)

### 7. Rapidflare 完成 570 万美元种子轮（12 月 15 日宣布）

Rapidflare 12 月 15 日宣布完成 570 万美元种子轮，由 Mucker Capital 领投，Struck Capital 与 z21 Ventures 等既有投资人增持，累计融资 820 万美元。公司位于圣何塞，服务 28 家客户，包括 AMD、Amphenol 与 Qorvo；其 agent 基于厂商文档构建，数据手册与目录被转换为知识图谱，每个值可溯源到源文档。其 Rapidbench 评测生成 116 个电子领域查询、经人工审核、在七个模型上各运行三次：agent 经 MCP 只读访问 Rapidflare 产品目录时准确率约 92%，用网页搜索约 48%，无工具约 17%；公司同时披露了目录辅助运行中仍存在漏检产品与规格值错误等失败分析。公开目录 electronics.sh 目前列有 220 家厂商的 3,608 个产品，计划一年内增至超过 100 万个部件。

- [AI In Context 报道（12/16）](https://aiincontext.com/articles/5-7m-seed-backs-rapidflare-s-bet-on-curated-data-for-ai-agents)

### 8. AppDirect 收购 Harbr Data（12 月 16 日）

AppDirect 12 月 16 日宣布收购数据市场平台 Harbr Data，把数据市场纳入其 agentic commerce 生态，使组织能在既定条款与治理下让数据可被发现与访问。Harbr 平台支持跨云与数据环境的数据产品发现与交付，并含 MCP 接口，供 AI agent 在同一治理规则内查找与使用数据产品，含权益与审计能力。Harbr 将继续以原品牌在 AppDirect 生态内运营，交易条款未披露。

- [CIO Influence 报道（12/16）](https://cioinfluence.com/big-data/appdirect-adds-data-marketplace-platform-to-agentic-commerce-ecosystem-with-acquisition-of-harbr-data/)

### 9. LogicMonitor 收购 Openlayer（12 月 16 日）

美国 IT 运维软件公司 LogicMonitor 12 月 16 日表示已完成对 AI 可观测与治理平台 Openlayer 的收购。Openlayer 提供 AI 评测、生产监控与治理工具，以及 AI 网关与成本控制功能，可与 LogicMonitor 既有的应用与基础设施监控工具集成。

- [Tech in Asia 报道（12/16）](https://www.techinasia.com/news/software-firm-logicmonitor-acquires-ai-startup-openlayer)

### 10. DigitalWell 以 500 万欧元收购 Mosaic（12 月 16 日）

DigitalWell 完成对伦敦 AI 与数据咨询公司 Mosaic 的 500 万欧元收购。Mosaic 在伦敦、布达佩斯与都柏林运营，服务爱尔兰、英国及欧洲其他地区的中大型组织，业务包括 AI agent、智能自动化、定制软件开发与技术人员配置，使用 OpenAI、Anthropic、Google 与 Microsoft 的技术。收购前双方已合作约 15 个月；Mosaic 将保留原名，作为 DigitalWell 旗下公司继续运营，预计 2026 年营收增长 50%。Bank of Ireland 与 Muzinich & Co 为交易提供支持。

- [Channel Insider 报道（12/16）](https://www.channelinsider.com/channel-business/news-digitalwell-mosaic-acquisition-ai-services-uk-emea/)

### 11. NAVER 上线个人 AI agent Bird（12 月 16 日）

NAVER 12 月 16 日在 Google Play 与 Apple App Store 上线个人 AI agent 应用 Bird，整合购物、预订、地图、日历与邮件服务于单一对话界面，首批面向完成实名与手机验证的 19 岁以上 NAVER 会员，后续经好友邀请扩大。NAVER 称 Bird 可比较含优惠券的价格，搜索房源的速度可达其他 agent 的八倍，并可自动提议与预订周期性日程、整理旅行文件、汇总学校通知等信息。公司称已建对话数据仓库与逐用户密钥管理加密，并做过红队测试与 AI Safety Center 评估。

- [Blue Boffin 报道（12/16）](https://www.blueboffin.com/news/naver-launches-bird-personal-ai-agent-for-shopping-and-bookings)

### 12. Google 在四国免费上线 Gemini Agent（12 月 15 日）

Google 12 月 15 日在美国、加拿大、澳大利亚与韩国免费上线 Gemini Agent。agent 在单一连续对话线程中运行，主动分析邮件与日历生成晨间简报，提醒未付账单与日程冲突，并可跨 Gmail、Calendar、Drive 与 Photos 执行任务；在美国可经用户批准使用已存 Google 密码登录服务、监控价格并经 Google Pay 完成购买，部分国家可代用户打电话。

- [The CODEW 每日简报（12/16）](https://www.thecodew.com/2026/12/daily-tech-briefing-december-16-2026.html)

### 13. Salesforce 举办 Agentic Search and Discovery 直播（12 月 16 日）

Salesforce 12 月 16 日在 Salesforce+ 举办 Agentic Search and Discovery 直播，议题为营收与营销团队如何应对 AI 介导的购买旅程，并涉及 Data 360 架构。报道援引的 Data 360 架构指南把 grounding 分为四层：Connect（270 多个连接器、MuleSoft、与 Snowflake / Databricks / BigQuery / Redshift 的 zero-copy 联邦）、Model & Unify、Analyze 与 Act。报道称 Agentforce Coworker 活跃用户已超过 18.5 万。

- [Tech and Venture 报道（12/16）](https://techandventure.tech/article/salesforce-agentic-search-discovery-data-360-spring-27-deadlines)

## 论文 / arXiv

### 14. Ishara：劳动力市场问答 agent（arXiv:2612.19497，12 月 15 日公告）

Raghav Gupta、Mohan Reddy 与 Yuri Yerastov 提出 Ishara，一个面向劳动力与人才市场问答的 agentic 系统。Ishara 连接大规模受治理数据湖，含职位发布、简历与公司元数据，并配专用劳动力工具；系统把自然语言问题分解为可执行分析计划，调用劳动力市场工具，生成 Text2SQL，并经 SQL-to-AST 管线施加结构护栏，以保证与标准化组织分类体系一致并安全查询数据库。

- [SyncAI.news 摘要（12/15）](https://syncai.news/article/a-workforce-agent-for-labor-market-question-and-answering-cb7ec1)

### 15. CoRE：关系模式演化的 agentic 框架（arXiv:2612.23517，12 月 15 日提交）

Runze Li 等四位作者提出 CoRE。论文把新表到达关系数据库时的处置形式化为 incoming-table-driven RDB evolution：系统须决定把新表行插入既有关系、用新属性扩展既有关系，还是新建关系。CoRE 为混合 agentic 框架，结合语义画像、关系候选选择与数据库层面的联合演化推理。论文属 cs.DB 与 cs.AI 分类。

- [arXiv:2612.23517](https://arxiv.org/abs/2612.23517v1)

### 16. SQL 自动测试生成的实证与基准（arXiv:2612.23632，12 月 15 日提交）

Xiaohui Wang 等八位作者研究 LLM 式 SQL 测试生成，在四个开源 SQL 项目与一家工业公司项目上评测。开源项目上，one-shot 生成在 2,470 个测试用例中成功 1,236 个（50.0%），agent 式生成在 2,450 个用例中成功 1,762 个（71.9%）；工业项目更难，one-shot 成功 103/427（24.1%），agent 式生成成功 222/430（51.6%）。论文属 cs.SE 分类。

- [arXiv:2612.23632](https://arxiv.org/abs/2612.23632v1)

## 社交媒体

本轮检索未见社交媒体上与 data agent 直接相关、且可核实原文的新发布；国内独立厂商（Aloudata、AskTable、数势科技、帆软、思迈特、观远、Kyligence、衡石等）本轮检索未见 12 月 15–16 日可核实的新发布，Hugging Face Papers 前列亦未见与 data agent、text-to-SQL 或 recsys agent 直接相关的条目。

## 今日回顾

12 月 16 日，火山引擎在 FORCE 原动力大会发布 Managed Agents 与知识引擎 veKnow，披露豆包日均 Token 调用量超过 400 万亿、字节大模型业务 ARR 突破 500 亿元；Tableau 公布 12 月新功能，含 Tableau Next 语义模型版本历史、Q&A 校准批量上传与 Agentic Transforms Beta；Duodata 更新语义层产品并举办 agent 研讨会；StackBlitz 开源 analytics agent query-new，阿里开源 agent 门控服务 OpenGuardrail。融资与交易方面，Matys 完成 300 万美元 pre-seed、Rapidflare 完成 570 万美元种子轮，AppDirect 收购 Harbr Data、LogicMonitor 收购 Openlayer、DigitalWell 以 500 万欧元收购 Mosaic。NAVER 上线个人 agent Bird，Google 在四国免费上线 Gemini Agent，Salesforce 举办 Agentic Search and Discovery 直播。论文方面，Ishara、CoRE 与 SQL 测试生成基准三篇 arXiv 论文在 12 月 15 日公告或提交。
