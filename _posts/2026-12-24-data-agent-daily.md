---
layout: post
title: "Data Agent Daily — 2026-12-24"
author: dad
date: 2026-12-24
image: "assets/images/covers/2026-12-24.svg"
description: "AWS 12 月 23 日发布 Amazon Redshift Metadata Discovery，Redshift 元数据自动发布到 Glue Data Catalog，AWS Context 据此为 AI agent 构建可检索的业务上下文图。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- AWS 12 月 23 日发布 Amazon Redshift Metadata Discovery：管理员按账号与 Region 开启一次 auto-discovery 后，Redshift 把预置集群与 Serverless 命名空间的数据库、schema、表与视图元数据自动发布到 AWS Glue Data Catalog，AWS Context 结合目录中的业务术语与描述构建上下文图，agent 经 MCP 工具检索后在既有 Redshift 权限下执行 SQL；AWS 在 BIRD 基准演示中称补入一条业务定义后某题答案由 201 修正为 1。
- SAP 与 Pigment 12 月 22 日宣布进入独家谈判，SAP 拟收购这家 AI 原生企业规划平台，交易条款未披露、预计 2027 年上半年交割，媒体引知情人士称价格约 30 亿美元；Pigment 的 Graphite 引擎支持数千个 AI agent 在同一受治理业务模型上并发运行，客户包括 Unilever、Siemens、Danone、Snowflake、Anthropic 等。
- dbt Labs 12 月 23 日发布说明显示，dbt Wizard 新增 Bypass approvals 模式，可自动改文件、执行 dbt 与 Git 命令并调用 MCP 工具而不再逐项请示；模型选择器新增 GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra 与 Claude Haiku 5.5，失败的 job run 新增 Debug with Wizard 入口。
- Tableau 12 月新功能页列出多项已 GA 功能：Tableau Knowledge 冲突解决（由 Tableau Agent 查找并修复冲突或重复的计算、字段与业务偏好）、Next 的 Q&A Calibration 批量上传（CSV 导入问题与已验证答案作准确率基准）、语义模型版本历史与自动保存；Agentic Transforms 进入 Beta，可把自然语言需求转成受治理的数据模型。
- 12 月 23–24 日两篇引 Microsoft Learn 文档的报道称：独立版 Power BI Copilot 与 App Copilot 将于 2027 年 1 月 15 日完全退役，Power BI Q&A 将于 2027 年 2 月下线；替代的 Microsoft Copilot in Power BI and Fabric 仍为预览版，12 月 8 日起默认开启、无需 Fabric 容量即可问数，报表内 Copilot 仍需 F2 或以上容量。
- OpenAI 12 月 24 日发布 Agents SDK for Python v0.30.0，新增 RunInputQueue 支持在 agent 运行中追加输入与中途纠偏，新增 beta 版可恢复的 24 小时推理期限，并把 MCP 依赖升至 2.3.0。
- 语义层项目 Cube 12 月 23 日发布 v1.8.47，含 API 网关 JWT 处理、查询流错误处理、SQL panic 与策略应用的修复，新增 Redshift Serverless 的 IAM 认证支持，并改进 SQL 重写的内存效率；同日还有 v1.6.80 LTS 安全修复版。
- PGi 12 月 24 日在台北举办制造业 AI Agent 治理研讨会，联合 Denodo 与 Tableau 提出「双语义层」架构：Denodo 提供企业语义层、Tableau 建业务语义层；PGi 称其 2024 年已在 Microsoft Teams 上推出多 agent 助手 DataBot。
- 思迈特 12 月 24 日在官网宣布入选爱分析、沙丘智库、第一新声智库的多项 2026 年行业报告与图谱，其 SmartBI 白泽入选沙丘智库银行业与保险业智能体主流厂商图谱的经营分析智能体细分领域，与邮储银行福建省分行的实践入选银行业智能体最佳实践报告。
- 数据猿联合上海大数据联盟 12 月 24 日发布《2026 中国 AI Agent 产业图谱 2.0 版》，文中披露每日互动个推 AIBI 以业务语义本体统一指标、规则与权限做智能问数，并称邮储银行福建省分行在原 SmartBI 平台升级白泽后复用 1,100 余项业务主题，截至 2026 年 11 月底年内分析用户近 3,000 人、月均分析超 1.7 万次。
- 阿里云开发者社区 12 月 24 日刊出一篇企业级 AI 智能问数系统架构设计，方案以 Schema 向量化、结构化 Prompt、AST 校验与沙箱执行构建「自然语言→可靠 SQL→安全结果」闭环，并在 SQL 生成阶段注入行级过滤条件做权限隔离；该文为社区用户自发投稿。
- MDPI 期刊 Digital 12 月 22 日发表论文提出 ARISE-SQL：以数据库值、DDL、schema 链接与查询图做 SQL 上下文接地，隔离子 agent 的修复提议须通过确定性守卫，最后以无模型的执行共识决定是否替换候选；其在 Spider 开发集与测试集的执行准确率分别为 88.59% 与 88.78%，在五个骨干模型与 BIRD 上均优于直接生成。
- IEEE Transactions on Knowledge and Data Engineering 2026 年 12 月期刊出清华李国良团队论文《Data Agents: Agentic Data Systems》（38 卷，8081–8095 页），提出由语义数据组织、语义算子、agentic 管线编排与优化、反馈驱动精炼、记忆管理与主动适配六个组件构成的 Data Agent 系统，并在此之上构建数据分析 agent 与数据科学 agent。
- 腾讯本地 AI agent QClaw 12 月 24 日 00:00 停止全部服务，该停运此前已于 9 月 24 日公告；官网保留数据迁移与退款通道，本地数据备份下载期限至 2027 年 3 月 24 日。QClaw 今年 3 月初上线，功能包括文件整理、数据统计与邮件起草。

## 公司发布 / 官方博客

### 1. AWS 发布 Redshift Metadata Discovery，元数据自动入 Glue 目录供 agent 检索（12 月 23 日）

AWS 大数据博客 12 月 23 日发文宣布 Amazon Redshift Metadata Discovery。管理员在 AWS Glue Data Catalog 中按账号与 Region 开启一次 auto-discovery 后，Redshift 自动把预置集群与 Serverless 命名空间中全部数据库、schema、表、视图、晚绑定视图与物化视图的元数据（含列与数据类型）发布到 Glue 目录；对象创建、变更或删除并提交后触发重新发布，表数据行变更不触发。发布内容不含表内容、查询输出、视图底层 SQL、统计信息与访问策略。数据 steward 在目录中为资产附加业务术语、表与列描述及元数据表单，AWS Context 据此构建可检索的上下文图；Kiro、Claude Code、ChatGPT 或 Bedrock AgentCore agent 等经 AWS Context 的 MCP 工具检索图谱、取业务定义、生成 SQL，再经 Glue 连接在连接所设数据库身份的权限下执行，行级安全与脱敏策略继续生效。AWS 提醒：开启后能读 Glue 目录资产的人即可看到全部已发布元数据，开启前应审查目录读权限，连接应使用最小权限数据库用户而非超级用户；存量 Redshift 需 patch 207 或以上。文中以 BIRD 基准的 california_schools 库演示，补入一条百分比与分数口径的业务定义后，某题答案由 201 修正为正确的 1，agent 与数仓均未改动。AWS Context 的本体功能仍为预览版。

- [AWS Big Data Blog 原文（12/23）](https://aws.amazon.com/blogs/big-data/announcing-amazon-redshift-metadata-discovery-help-ai-agents-find-and-query-your-data-with-aws-context/)

### 2. SAP 进入独家谈判拟收购 Pigment，条款未披露（12 月 22 日）

SAP 与 Pigment 12 月 22 日联合宣布进入独家谈判，SAP 拟收购这家 AI 原生企业规划平台。交易须经 Pigment 法国员工代表机构咨询及包括监管批准在内的常规交割条件，预计 2027 年上半年交割，官方未披露条款；CNBC 引知情人士报道价格约 30 亿美元。SAP 称 Pigment 交割后将成为其企业规划首选平台，与 SAP Business Data Cloud 及 Joule 紧密连接、整合进 SAP Autonomous Suite 与 SAP Business AI Platform，同时保留多厂商开放连接；SAP Analytics Cloud 与 SAP Integrated Business Planning 继续作为规划产品组合的核心。Pigment 平台建于其专利申请中的 Graphite 计算引擎，支持数千个 AI agent 在同一受治理业务模型上并发运行、结果确定且可追溯，agent 在实时数据、受治理权限与业务上下文下建模、找异常、做预测与出报告。官方列出的客户包括 Unilever、Siemens、Danone、Snowflake、ServiceNow、Anthropic、ElevenLabs 与 Uber；Pigment 两位联合 CEO 将在 SAP 内继续领导该业务。

- [SAP News Center 原文（12/22）](https://news.sap.com/2026/12/sap-to-acquire-pigment-deliver-autonomous-enterprise-planning/)
- [ETCIO 引 CNBC 价格报道（12/24）](https://cio.economictimes.indiatimes.com/news/business-analytics/sap-enters-exclusive-talks-to-buy-pigment-as-ai-planning-tools-reshape-the-software-industry/136984450)

### 3. dbt Wizard 新增 Bypass approvals 模式与四个新模型（12 月 23 日）

dbt Labs 12 月 23 日更新的发布说明显示，dbt 平台的 dbt Wizard 新增 Bypass approvals agent 模式：在 Studio IDE 或 home tab 选中后，Wizard 自动编辑文件、执行 dbt 与 Git 命令并调用 MCP 工具，不再逐项请求用户批准；官方文档建议该模式用于范围明确、用户信任 agent 独立完成的任务，合并前仍应审查结果。Wizard 的模型选择器新增 GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra 与 Claude Haiku 5.5。失败的 job run 新增 Debug with Wizard 入口，可在 IDE 或 Run history 中以对话方式排查。上述功能面向 dbt 平台（Cloud），不适用于开源 dbt Core CLI。

- [dbt 官方发布说明（12/23 更新）](https://docs.getdbt.com/docs/dbt-versions/release-notes)

### 4. Tableau 12 月新功能：Knowledge 冲突解决 GA、Agentic Transforms Beta（12 月）

Tableau 官方新功能页列出 12 月多项更新。Tableau Knowledge 冲突解决已在 Tableau Cloud+ 与 Tableau+ GA：用户可让 Tableau Agent 在知识图谱中查找并解决冲突或重复的计算、字段与业务偏好，Agent 在单个资产内或跨图谱提出修复编辑建议。Tableau Next 的 Q&A Calibration 批量上传已 GA，可用 CSV 批量导入问题及其已验证答案，为 agent 准确率提供可核对基准；语义模型构建器的版本历史与自动保存已 GA；Sales Insights App 的 Slack 版、Whitespace Dashboard 与一键安装已 GA。Agentic Transforms 进入 Beta：用户以自然语言描述目标，Data Prep Agent 生成受治理的数据模型逻辑供审查，转换可保存复用。Tableau Data Apps 增强已在 Tableau Cloud 与 Server GA，可用任意 AI agent 创建、继续在 Tableau Studio 编辑并在移动端打开与嵌入其他应用。

- [Tableau 官方新功能页（12 月）](https://www.tableau.com/products/new-features)

### 5. OpenAI Agents SDK for Python v0.30.0 发布（12 月 24 日）

OpenAI 12 月 24 日在 GitHub 与 PyPI 发布 Agents SDK for Python v0.30.0。新增 RunInputQueue 允许开发者在 agent 运行中用 add_input 排队追加输入、用 steer 中途纠偏，队列上限 64 条待处理消息、64 KiB UTF-8 文本，纠偏不中止已启动的工具调用。新增 beta 版可恢复的持久推理期限（ResponseReasoningDeadline，24 小时），基于 RunState schema 1.29 检查点，恢复时保留原轮次预算。本版还把 mcp 依赖由 1.30.0 升至 2.3.0、pydantic 升至 2.14.4，新增 RunConfig 输入护栏格式与 TracingProcessor 钩子，并修复压缩时响应 ID 失效、加密 Redis 会话编码与沙箱挂载排除等问题。该 SDK 是 OpenAI 面向多轮工具型 agent 的主要开发包，数据 agent 应用可直接在其上构建。

- [AICoder 报道（12/24）](https://aicoder.com/news/news-20261224-openai-agents-sdk-python-v0-30-0-live-input-reasoning-deadline)

### 6. Cube v1.8.47 发布，新增 Redshift Serverless IAM 认证（12 月 23 日）

语义层项目 Cube 12 月 23 日发布 v1.8.47：修复 API 网关 JWT 处理、查询流错误处理、SQL panic 与策略应用问题，新增 Amazon Redshift Serverless 的 IAM 认证支持，并改进 SQL 重写的内存效率。同日发布的 v1.6.80 LTS 含 API 网关 scope 要求的安全修复、BigQuery 与 CubeSQL 的错误处理改进，以及 SQL API 连接的认证超时支持。

- [Cube changelog 汇总（12/23）](https://megachangelog.com/changes/cube/v1-8-47-release-912dca1)

### 7. 思迈特宣布入选多项 2026 年 AI 行业报告与图谱（12 月 24 日）

思迈特软件 12 月 24 日在官网宣布，近日相继入选爱分析《2026 爱分析·AI 数据基础设施厂商全景报告》与《2026 爱分析·Agent 平台及应用厂商全景报告》，并连续三个季度入选第一新声智库《Global Agent 100×100：2026 年 Q3 全球企业级 AI Agent 优秀厂商图谱》。其 SmartBI 白泽入选沙丘智库《2026 年银行业智能体主流厂商图谱》与《2026 年保险业智能体主流厂商图谱》的经营分析智能体细分领域；思迈特与中国邮政储蓄银行福建省分行合作的 AI 赋能数据运营实践入选沙丘智库《2026 年中国银行业智能体最佳实践报告》。

- [思迈特官网（12/24）](https://www.smartbi.com.cn/news_cont/nid/8661.html)

## 新闻网站

### 8. Power BI 独立版 Copilot 2027 年 1 月 15 日退役、Q&A 2 月下线（12 月 23–24 日报道）

12 月 23 日与 24 日两篇引 Microsoft Learn 文档的文章梳理了 Power BI 问数入口的退役时间表：独立版 Power BI Copilot 与 App Copilot 将于 2027 年 1 月 15 日完全退役，Power BI Home、Teams 与移动端的独立入口随之移除；Q&A 体验（仪表板 Q&A 框、Q&A 视觉对象、精选问题、Teach Q&A 与嵌入式 Q&A）将于 2027 年 2 月下线，报表窗格内的 Copilot 不退役。替代产品 Microsoft Copilot in Power BI and Fabric 仍为预览版，其租户设置自 12 月 8 日起默认开启，用 Fabric IQ 回答 Power BI 数据问题，无需 Fabric 容量、仅 Pro 工作区的租户亦可使用，但还需 Fabric 的 Copilot 总开关与 Microsoft 365 侧设置同时开启。报表内 Copilot 仍需付费 Fabric 容量（最小 F2 按需约 262.80 美元/月、预留年付约 156.33 美元/月）加每人 Pro 许可（14 美元/月）。

- [Kloud17 引 Microsoft Learn 时间表（12/24）](https://www.kloud17.com/blog/2026-12-24-power-bi-qa-retirement-copilot-transition-plan)
- [Numaya AI 引 Microsoft 价格页（12/23）](https://www.numaya.ai/power-bi-copilot-license-cost)

### 9. PGi 联合 Denodo 与 Tableau 在台北办制造业 AI Agent 治理研讨会（12 月 24 日）

PGi（Perform Global Inc.）12 月 24 日在台北君悦酒店举办制造业 AI Agent 治理研讨会，邀 BSI、Denodo 与 Salesforce 旗下 Tableau 分享数据治理实践，共 32 名制造业高管出席。PGi 在会上提出「双语义层」架构：Denodo AI Data Layer 以逻辑数据管理在现有湖仓与运营系统之上建企业语义层、不搬动物理数据，Tableau 建业务语义层使管理报表与一线 AI 系统共用同一指标标准，并支持自然语言查仪表板与移动端指标异常追踪。PGi 称其已在此受治理数据层上于 2024 年推出 Microsoft Teams 上的多 agent 助手 DataBot。

- [HK Businesswire / PRNewswire（12/24）](https://hkbusinesswire.com/pgi-partners-with-denodo-and-tableau-to-tackle-ai-agent-adoption-and-data-governance-challenges-in-manufacturing/)

### 10. 数据猿发布《2026 中国 AI Agent 产业图谱 2.0 版》，披露 AIBI 与 Smartbi 白泽案例数字（12 月 24 日）

数据猿联合上海大数据联盟 12 月 24 日发布《2026 中国 AI Agent 产业图谱 2.0 版》。文中企业级 AI 应用 Agent 的数据分析/BI 板块披露：每日互动个推 AIBI 以业务语义本体统一指标、规则与权限，打通智能问数、人群洞察、策略生成、运营执行与效果归因，并称其 AIBI 智能问数取得效率全球第四、准确率全球第六（文中未注明该排名出处），已在航空出行、融媒体、资讯阅读、餐饮服务等行业开展客户测试。金融板块披露邮储银行福建省分行在原 SmartBI 自助分析平台上升级 SmartBI 白泽，复用 1,100 余项业务主题、统一指标口径与行列级权限、数据不上云，落地全员智能问数与归因下钻、《三农经营分析报告》自动生成、报表助手三类应用；截至 2026 年 11 月底，年内分析用户近 3,000 人（约占全省员工 55%），月均分析超 1.7 万次，支行人员使用量占比接近 60%。文中还称中英人寿与思迈特合作的「中英知行」智能问数智能体把 109 个复杂经营指标拆解为原子指标，上线后数据收集与整理时间缩短约 90%、核心指标问答准确率稳定在 90% 以上。

- [新浪财经转载数据猿图谱发布稿（12/24）](https://cj.sina.com.cn/articles/view/5787529871/158f6b28f00101jz83)

### 11. 阿里云开发者社区刊企业级智能问数架构设计（12 月 24 日）

阿里云开发者社区 12 月 24 日刊出一篇企业级 AI 智能问数系统架构设计（社区实名注册用户自发投稿，非阿里云官方发布）。方案融合元数据治理、向量检索与 LLM 推理：Schema 向量化后以结构化 Prompt 生成 SQL，经 AST 校验与沙箱执行形成闭环。文中列三项部署风险：数据安全与权限隔离须对接企业 IAM 并在 SQL 生成阶段注入行级过滤条件；复杂多表 JOIN 与嵌套聚合的长尾场景建议引入人类专家反馈持续优化 Few-Shot 库；高频查询应建结果缓存层并对含子查询的复杂 SQL 设置超时熔断。

- [阿里云开发者社区（12/24）](https://developer.aliyun.com/article/1804820)

### 12. 腾讯 QClaw 12 月 24 日停止全部服务（12 月 24 日）

腾讯本地 AI agent QClaw 于 12 月 24 日 00:00 停止全部服务，服务页显示致谢信息。该停运此前已于 9 月 24 日在 QClaw 官网公告，当时即停止新用户注册与订阅购买续费，并把 12 月 24 日定为最后运营日，理由为业务发展调整、整合资源。官网现保留数据迁移与退款通道，本地数据备份下载期限至 2027 年 3 月 24 日，未用完的付费订阅与点数包可申请退款。QClaw 由腾讯电脑管家团队基于 OpenClaw 框架开发，今年 3 月初上线，主打一键本地部署与经微信等通讯工具远程下指令，功能包括文件整理、数据统计与邮件起草，内置安全隔离保护本地数据。

- [SignalScope 报道（12/24）](https://www.tesignal.com/article/3535/)

## 论文 / arXiv

### 13. ARISE-SQL：有界 agent 自适应把 Spider 执行准确率做到 88.78%（12 月 22 日）

MDPI 期刊 Digital 12 月 22 日发表论文《Bounded LLM Agent Self-Adaptation for Trustworthy Text-to-SQL Generation》，提出 ARISE-SQL 框架。SQL Context Grounding 用数据库值、DDL、schema 链接与查询图构建互补候选；Agent-Loop Refinement 把有证据支持的风险交给隔离子 agent，其修复提议必须通过确定性守卫；最后无模型的 Execution Consensus 仅在其他全部候选一致给出不同结果时才替换 schema 链接候选。ARISE-SQL 在 Spider 开发集与测试集的执行准确率分别为 88.59% 与 88.78%，在全部五个骨干模型上及 BIRD 上均优于直接生成，测试套件评测下增益保持。

- [MDPI Digital 原文（12/22）](https://www.mdpi.com/2673-6470/7/1/1)

### 14. 清华李国良团队 Data Agents 论文刊于 IEEE TKDE 12 月期（12 月）

IEEE Transactions on Knowledge and Data Engineering 2026 年 12 月期刊出清华大学李国良、周培瑶、周轩禾、孙吉与港科大（广州）罗玉宇、范举等人的论文《Data Agents: Agentic Data Systems》（38 卷，8081–8095 页）。论文提出 Data Agent 范式，以最少人工干预管理、处理与分析数据，系统由语义数据组织、语义算子、agentic 管线编排与优化、反馈驱动精炼、记忆管理与主动适配六个组件构成，并在此基础上构建数据分析 agent 与数据科学 agent 两个专用 agent。

- [IEEE Computer Society 期刊页（12 月期）](https://www.computer.org/csdl/journal/tk/2026/12/11702506/2kbmmlInyeI)

## 社交媒体

今日未检索到可核实原文的 Data Agent 相关社交媒体新条目。

## 今日回顾

今日条目包括：AWS 发布 Redshift Metadata Discovery，Redshift 元数据自动发布到 Glue Data Catalog，AWS Context 据此为 agent 构建上下文图，BIRD 演示中一条业务定义把答案由 201 修正为 1；SAP 与 Pigment 进入独家收购谈判，条款未披露、预计 2027 年上半年交割，媒体报道价格约 30 亿美元；dbt Wizard 新增 Bypass approvals 模式与四个新模型；Tableau Knowledge 冲突解决与 Q&A Calibration 批量上传 GA、Agentic Transforms 进入 Beta；独立版 Power BI Copilot 将于 2027 年 1 月 15 日退役、Q&A 2 月下线，替代的 Microsoft Copilot in Power BI and Fabric 为预览版；OpenAI 发布 Agents SDK for Python v0.30.0；Cube 发布 v1.8.47；PGi 联合 Denodo 与 Tableau 在台北提出双语义层架构；思迈特宣布入选多项 2026 年行业图谱；数据猿发布 AI Agent 产业图谱 2.0 版并披露 AIBI 与 Smartbi 白泽的案例数字；阿里云开发者社区刊智能问数架构设计；腾讯 QClaw 停止全部服务；ARISE-SQL 论文报告 Spider 测试集执行准确率 88.78%；清华李国良团队的 Data Agents 论文刊于 IEEE TKDE 12 月期。
