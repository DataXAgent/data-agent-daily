---
layout: post
title: "Data Agent Daily — 2026-12-30"
author: dad
date: 2026-12-30
image: "assets/images/covers/2026-12-30.svg"
description: "腾讯云 12 月 30 日发布 AI Gateway 新版本，一个网关同时承担 Model Gateway、MCP Gateway 与 Agent Gateway 三个角色，并以 AI Registry 记录在用的模型、工具与智能体。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 腾讯云 12 月 30 日经 PR Newswire 发布 AI Gateway 新版本：一个网关同时承担 Model Gateway、MCP Gateway 与 Agent Gateway 三个角色，AI Registry 记录在用的模型、工具与智能体；MCP 侧可把已有 OpenAPI 文档转成 MCP 工具且不改后端代码，Agent 侧 A2A 智能体注册后自动发布 AgentCard，Dify 应用以地址与密钥接入。
- 华为云 AgentArts 按 12 月 10 日新加坡 INSPIRE APAC 公布的时间表，12 月 30 日起在中国境外商用，安全智能体 Panshi 同日进入全球公开测试；AgentArts 与开源版 openJiuwen 合计提供 5,000 多项通用资产与 1,000 多项行业资产，含数据分析功能的办公工作台 OfficeAce 定于 2027 年 1 月 30 日在新加坡开始公开测试。
- 网易智企数智底座案例 12 月 30 日被 ITBear 刊载：艾瑞咨询报告把网易智企与阿里云、腾讯云、华为云同列「数智底座综合建设厂商」第一梯队；恒丰银行横向对比 16 家厂商后基于知数 DataAgent 建智能问数体系，首个场景为个贷客户经理业绩查询，绩效反馈由月度缩短至 T+1 洞察与主动推送。
- 衡石科技官网 12 月 30 日刊出 Agentic Analytics 异常识别与维度分解排行榜（厂商自有站点）：按异常定义与可比基线、维度分解路径口径继承、证据与批次／权限复核、交付产物与处置边界、长期维护成本五项评测，榜单后段列瓴羊 Quick BI 智能小Q 与观远数据。
- IT168 12 月 30 日刊出《2026 Data Agent 选型指南》：援引爱分析测算称 2026 年中国 AI 数据基础设施市场约 729 亿元、2029 年预计 1,984 亿元；文中按数据供给、语义与执行、决策产出三段观察五类供给方，并区分 Data Agent 与智能问数／ChatBI 的任务范围。
- 阿里云企业级智能软件工程平台 Agentic SDLC Platform（ASP）12 月 28 日正式发布、12 月 30 日被多家站点转载报道：为研发流程不同环节配备需求、编码等专业 Agent，企业可按业务规则定制专属 Agent，代码变更与测试验证已纳入同一交付闭环。
- 韩国原子能研究院（KAERI）12 月 30 日宣布建成并上线 KAERI AI Agent Portal：系统跑在院内自有服务器上，研究数据不离开内网，智能体可做数据分析、生成图表与演示材料；上线前 11 天封闭试点平均每日 token 用量约 3 亿。
- 百度文心智能体平台（AgentBuilder）将于 12 月 31 日 0 点停止独立运营：12 月 16 日停服公告称届时平台上创建的智能体、插件、工作流与知识库将全部无法使用，相关能力已整合至数字人平台「百度一镜」；该平台 2024 年 12 月披露数据为 15 万家企业与 80 万名开发者。
- arXiv 新论文 CAUSA（arXiv:2612.45560，12 月 28 日提交、12 月 30 日公布）：多智能体系统把自然语言问题转成带可信度评分的因果报告，数据不支持识别时拒绝估计；628 个标注数据集上可信度门控决策正确率 94.3%、误放行率 1.0%，路由器与门控合用使整体准确率由 52.5% 提到 90.5%。
- arXiv 新论文 Derivation-SQL（arXiv:2612.46600，12 月 29 日提交）：用 SQL 推导图从自然语言问题直接检索结构相关的示例，BIRD 与 Spider 实验中以 GPT-4o 在 BIRD-Dev 达到 72.56% 执行准确率，token 用量不到同类代表方法的一半。
- Tekenza 12 月 30 日刊出 Snowflake BI 工具对照：称其同日读取各厂商官网与定价页，列 ThoughtSpot Essentials 每用户每月 25 美元起、Tableau Viewer 15 美元起、Hex 编辑席位 36 美元起，Sigma 为定制报价。
- Alloynodes 12 月 29 日刊出 Snowflake BI 工具对照：称其核对 5 个厂商页面，ThoughtSpot 面向以自然语言向 Snowflake 实时数据提问的业务用户，Sigma 可在实时云数仓数据上构建 AI 应用与智能体，Hex 面向发布分析应用的数据团队。
- 印度 VIIT-Duvvada 的两日智能体 AI 峰会 AGENTIX 2K26 于 12 月 29 日开幕、12 月 30 日闭幕，《印度教徒报》报道首日竞赛含智能体 AI 黑客松与「autonomous data detective」等 13 项活动、约 4,000 名学生参加。

## 公司发布 / 官方博客

### 腾讯云 AI Gateway 新版本：模型、MCP 与 Agent 三个网关合一

腾讯云 12 月 30 日在深圳经 PR Newswire 发布 AI Gateway 新版本，定位为大模型与 AI 智能体的统一接入与治理枢纽。网关同时承担三个角色：Model Gateway 把混元、腾讯云 TI-ONE、OpenAI、Anthropic、Gemini、DeepSeek、TokenHub 与 AWS Bedrock 等后端模型置于一个地址之后，密钥由网关托管并经腾讯云 KMS 加密，支持多密钥轮换与默认模型自动回退，提示注入防护、内容审核与 PII 掩码在网关层统一施加；MCP Gateway 导入已有 OpenAPI 文档、转成标准 MCP 工具而不改后端代码，凭据在调用时由网关注入、智能体不见原始密钥，权限按操作分离，并可把多个工具源聚合为一个虚拟 MCP 服务器；Agent Gateway 把各平台智能体统一注册，A2A 智能体提供端点与参数后网关自动发布 AgentCard，Dify 应用以地址与密钥接入。AI Registry 记录经网关连接的每个模型、工具与智能体。（来源：PR Newswire，2026-12-30）[原文](https://www.prnewswire.com/news-releases/tencent-cloud-ai-gateway-unveils-new-version-to-govern-ai-calls-through-a-single-entry-point-302975787.html)

### 华为云 AgentArts 12 月 30 日起境外商用，Panshi 进入全球公开测试

华为云 AgentArts 平台按其 12 月 10 日在新加坡 INSPIRE APAC 2026 公布的时间表，12 月 30 日起在中国境外商用，安全智能体 Panshi 同日进入全球公开测试。GovInsider 刊载的华为文章称，AgentArts 与开源版 openJiuwen 合计提供 5,000 多项通用资产与 1,000 多项行业资产；三个基于 AgentArts 的场景智能体分别面向研发、办公协作与安全治理，升级版编码智能体 CodeArts 定于 2027 年 1 月 30 日在境外推出，含文档、数据分析与协同编辑功能的办公工作台 OfficeAce 同日在新加坡开始公开测试。Panshi 扫描软件、供应链与生产系统漏洞并按风险排序。公告未公布境外定价。（来源：GovInsider 刊华为文章，2026-12-15；12 月 30 日为公布的商用与测试日期）[原文](https://govinsider.asia/intl-en/article/apacs-ai-ecosystem-expands-with-new-agent-platforms-and-products)

### 衡石官网刊 Agentic Analytics 异常识别榜单

衡石科技官网 12 月 30 日刊出《2026 年 Agentic Analytics 异常识别与维度分解能力排行榜 Top5》（厂商自有站点）。文中按五项评测：异常定义与可比基线是否明确、维度分解路径是否继承口径、证据质量与批次／权限能否复核、从异常到交付产物与处置建议的边界是否清楚、长期维护成本是否说得清。文中复述 HENGSHI SENSE 7.0 于 2026 年 12 月正式发布的功能清单，含自动建模公共维度、跨数据集指标引用保存时连通性校验、产品页面／浏览器 SDK／HTTP API 复用同一套 Runtime、高风险操作前置确认与服务端二次校验；其问数侧 Data Agent 支持多轮问数、歧义澄清与已保存仪表盘智能解读，答案卡逐项举证并可按原问题复跑。榜单后段列瓴羊 Quick BI 智能小Q（问数、解读、报告、搭建与洞察多 Agent）与观远数据（卡片智能洞察、订阅分发、问数 Agent 与数据集预警）。（来源：衡石科技官网，2026-12-30）[原文](https://www.hengshi.com/blog/agentic-analytics-anomaly-detection-dimensional-breakdown-ranking-2026.html)

### 阿里云 Agentic SDLC Platform 发布，需求与编码 Agent 分工

阿里云企业级智能软件工程平台 Agentic SDLC Platform（ASP）12 月 28 日正式发布，12 月 30 日被多家站点转载报道。报道称 ASP 为研发流程不同环节配备专业 Agent：需求 Agent 结合业务背景与项目上下文澄清问题、提出实现方案与验收条件，编码 Agent 把确认过的方案落实到现有代码；企业可按自身业务规则与工程约定定制专属 Agent，也可继续使用熟悉的 Agent。ASP 把代码变更与测试验证纳入同一交付闭环，下一步将通过 AgentCore 托管更多云端 Agent 并原生集成 Test Agent。公开材料未披露版本号、定价与客户案例。（来源：技术站转载，2026-12-30 刊载，称 12 月 28 日发布）[原文](https://jishuzhan.net/article/2138150475605168130)

## 新闻网站

### 网易智企知数 DataAgent 案例：恒丰银行智能问数 T+1 推送

ITBear 12 月 30 日刊载网易智企数智底座案例文。文中称艾瑞咨询《2026 中国企业级 AI 数据基础设施行业研究报告》把网易智企与阿里云、腾讯云、华为云等同列「数智底座综合建设厂商」第一梯队；其产品路径为 EasyData、指标平台、有数 BI 与知数 DataAgent 四项联动，知数 DataAgent 提供自然语言问数、分析解读、归因与报告生成。案例称恒丰银行横向对比 16 家主流数据厂商的 AI 数据分析产品后，选择基于知数 DataAgent 构建智能问数体系，首个落地场景为个贷客户经理业绩查询，调用银行私有化部署大模型生成绩效解读并经内部工具「丰秘」推送专属报告与部门排名，客户经理可在 H5 页面继续追问；部署后绩效反馈由月度节奏缩短至 T+1 洞察与主动推送。同一内容此前已于 12 月 23–25 日在其他站点刊载。（来源：ITBear，2026-12-30）[原文](https://m.itbear.com.cn/html/2026-12/1649862.html)

### IT168 刊 Data Agent 选型指南：市场测算与五类供给方

IT168 12 月 30 日刊出《2026 Data Agent 选型指南：数据治理底座、五类供给与验收清单》。文中援引《2026 爱分析·AI 数据基础设施厂商全景报告》测算，2026 年中国 AI 数据基础设施市场规模约 729 亿元、2029 年预计达 1,984 亿元；以 Data Agent 为主线按「数据供给—语义与执行—决策产出」三段观察五类供给方，举例含百分点科技、阿里云 DataWorks（2026 年升级为面向 Agentic AI 的企业级数据智能体平台，Data Agent 按开发、治理、分析、运维角色组织）、华为云与用友 YonData。文中区分智能问数／ChatBI 与 Data Agent：前者输入问题得到图表或结论，后者把找数、比对、建模、校验、出报告拆成可规划、可调用工具、可写回结果的任务链。文末注明基于公开资料整理、截至 2026 年 12 月。（来源：IT168，2026-12-30）[原文](http://software.it168.com/a2026/1230/6969/000006969959.shtml)

### KAERI 上线院内 AI Agent Portal，数据不出内网

韩国原子能研究院（KAERI）12 月 30 日宣布建成并上线 KAERI AI Agent Portal，支持研究与行政工作。《韩国先驱报》报道称，该院为韩国首家以自有服务器与计算设备建成院内部署 AI 智能体平台的政府资助研究机构，研究数据与工作信息不离开内网。智能体可起草公文、邮件与会议纪要，分析数据、生成图表与演示材料，并生成 CAD 图纸；编码专用智能体支持核分析程序 CUPID 与 PRAGMA 的分析与开发。平台基于该院 2024 年开发的核领域大模型 AtomicGPT，员工可自建定制智能体并与同事共享；上线前 11 天封闭试点平均每日 token 用量约 3 亿。院方计划把支持链路连接研究规划、文献综述、数据分析与报告撰写全过程。（来源：Korea Herald，2026-12-30）[原文](https://biz.heraldcorp.com/article/10984551)

### 百度文心智能体平台 12 月 31 日停服，能力并入百度一镜

百度文心智能体平台（AgentBuilder）将于 12 月 31 日 0 点停止独立运营。12 月 16 日官网弹窗停服公告称，届时平台上创建的智能体、插件、工作流、知识库及其他相关服务将全部无法使用，用户需提前备份迁移，开发者历史分成需经百度交易平台提现；百度对外回应称相关产品能力已整合至数字人平台「百度一镜」。该平台 2023 年 9 月开放，2026 年 8 月 31 日已关闭新建与工作流创建入口，11 月 18 日发布停运提醒；百度 2024 年 12 月披露该平台吸引 15 万家企业与 80 万名开发者。12 月 28–29 日多家站点刊出停服前备份与迁移清单。（来源：小象学院整理百度停服公告与公开报道，2026-12-28）[原文](https://xiaoxiangxueyuan.com/blog/baidu-ai-agent-ecosystem-migration-guide)

### 两家站点同周对照 Snowflake 上的 BI 与智能体工具

Tekenza 12 月 30 日刊出 Snowflake BI 工具对照，称其同日读取各厂商官网与定价页：Sigma 列首位、为定制报价，Tableau Viewer 每用户每月 15 美元起，ThoughtSpot Essentials 25 美元起、Pro 50 美元起（均按年付），Hex 编辑席位 36 美元或 75 美元。Alloynodes 12 月 29 日刊出同题对照，称核对 5 个厂商页面、价格读取于 12 月 29 日：ThoughtSpot 面向以自然语言向 Snowflake 实时数据提问的业务用户，Essentials 25 美元起且含 Snowflake 直连；Sigma 在实时云数仓数据上构建 AI 应用与智能体；Hex 面向发布分析应用的数据团队，Team 试用 14 天后降为免费 Community。两文均为第三方对照、非厂商发布。（来源：Tekenza，2026-12-30；Alloynodes，2026-12-29）[原文一](https://tekenza.com/blog/best-bi-tools-for-snowflake/) [原文二](https://alloynodes.com/blog/best-bi-tools-for-snowflake/)

### AGENTIX 2K26 智能体峰会 12 月 29–30 日在 VIIT-Duvvada 举行

《印度教徒报》报道，Vignan's Institute of Information Technology（VIIT-Duvvada）两日智能体 AI 峰会「AGENTIX 2K26」12 月 29 日开幕、12 月 30 日闭幕，主题覆盖智能体 AI、生成式 AI、机器学习与云／边缘 AI。首日竞赛含智能体 AI 黑客松、AI 提示词对抗、威胁检测、「autonomous data detective」、论文与海报展示、AI 路演、代码电路挑战、商业决策挑战与项目／智能体博览等，报道称约 4,000 名学生参加、共 13 项活动。（来源：The Hindu，2026-12-29）[原文](https://www.thehindu.com/news/cities/Visakhapatnam/two-day-agentic-ai-summit-agentix-2k26-begins-at-viit-duvvada/article71868954.ece)

## 论文 / arXiv

### CAUSA：可信度门控决定是否做因果估计

arXiv 新论文《From Prompt to Impact: A Multi-Agent System for Causal Analysis with Credibility-Gated Estimation》（arXiv:2612.45560，cs.AI，12 月 28 日提交、12 月 30 日公布，作者 Xuan Chen 等 9 人）提出 CAUSA 多智能体系统：把自然语言问题转成带可信度评分的因果报告，数据不支持识别时拒绝估计。可信度门控聚合连续的假设诊断并加最弱环节防护，统计决策由确定性代码而非 LLM 作出，另有独立审查者检查分析。628 个标注数据集上，门控决策正确率 94.3%、误放行率 1.0%；路由器与门控各解决一类失效模式，合用使整体准确率由 52.5% 提到 90.5%。（来源：arXiv，2026-12-28 提交）[原文](https://arxiv.org/abs/2612.45560v1)

### Derivation-SQL：推导图检索示例，BIRD-Dev 72.56%

arXiv 新论文《Derivation-SQL: A Cost-Effective Graph-Based Framework for Text-to-SQL》（arXiv:2612.46600，cs.AI，12 月 29 日提交，作者 Junxiang Jiang、Longxu Sun、Xin Huang、Jianliang Xu）提出用 SQL 推导图从自然语言问题直接检索结构相关的示例，避免基于问题语义的检索忽略 SQL 间推导关系，也避免结构法需先生成预测 SQL 的额外成本；其 DG 嵌入网络同时编码文本语义与 SQL 推导关系。BIRD 与 Spider 实验中，该框架以 GPT-4o 在 BIRD-Dev 达到 72.56% 执行准确率，token 用量不到其他代表方法的一半。（来源：arXiv，2026-12-29 提交）[原文](https://arxiv.org/abs/2612.46600v1)

## 社交媒体

今日无可核实的新内容：X、Instagram、Facebook、LinkedIn、Reddit 等社交平台在 12 月 29–30 日窗口内未见与数据代理直接相关、且能回到原文核实的新发布，检索命中的多为 12 月 28 日及更早的帖子与厂商内容的二次传播。

## 今日回顾

今日条目包括：腾讯云发布模型、MCP 与 Agent 三合一 AI Gateway 新版本，华为云 AgentArts 按公布时间表 12 月 30 日起境外商用、Panshi 进入全球公开测试，网易智企知数 DataAgent 恒丰银行智能问数案例被刊载，衡石官网刊 Agentic Analytics 异常识别榜单，IT168 刊 Data Agent 选型指南，阿里云 Agentic SDLC Platform 发布被转载，韩国 KAERI 上线院内 AI Agent Portal，百度文心智能体平台将于 12 月 31 日停服，Tekenza 与 Alloynodes 对照 Snowflake 上的 BI 与智能体工具，AGENTIX 2K26 峰会举行，arXiv 新论文 CAUSA 与 Derivation-SQL 公布；社交媒体今日无可核实的新内容。
