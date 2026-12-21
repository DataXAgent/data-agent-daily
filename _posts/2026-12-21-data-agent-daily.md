---
layout: post
title: "Data Agent Daily — 2026-12-21"
author: dad
date: 2026-12-21
image: "assets/images/covers/2026-12-21.svg"
description: "OceanBase 12 月 18 日在能源企业信息化大会发布石油石化与电力行业 AI 一体化数据解决方案，OceanLake 提供自然语言问数与行业智能助手能力，12 月 21 日多家媒体报道。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- OceanBase 12 月 18 日在第十六届能源企业信息化大会发布石油石化与电力行业两大 AI 一体化数据解决方案，湖库一体 AI 数据平台 OceanLake 连接生产数据、设备记录与行业文档，提供多源数据融合、知识检索、业务语义统一与自然语言问数，12 月 21 日多家媒体报道。
- Zendesk 12 月 21 日开放封闭早期访问，把 Workforce Management 数据接入 agentic analytics，主管可把历史遵时率、占用率、处理时长与休假数据同工单和 AI agent 数据合并分析、无需手动导出；原 WFM Reporting 与 Monitoring 页面计划 2027 年年中退役。
- 数据分析与 AI 公司 Tredence 首席执行官 12 月 21 日受访称，公司正为近 30% 的客户构建 agentic AI 方案，18 个月前这一比例为 10%，过去六至八个月几乎所有新 agentic AI 方案都已进入生产；公司目标 2027 年收入达 5 亿美元。
- 观远数据 12 月 18 日发文称入选《2026 爱分析·AI 数据基础设施厂商全景报告》AI 数据工程板块，并介绍 DecideX 以业务本体、上下文构建与 Agent 任务编排支持数据发现、语义理解、数据调用、分析处理与结果验证。
- Hex 12 月 17 日在更新日志中加入文件夹快捷方式，并支持经 Apache Ossie 导入 dbt v2 语义模型、转换为 Hex semantic project，供其 4.0 agent 使用团队已维护的指标定义。
- Palantir 12 月 17 日公布 Workflow Lineage 新增数据集、流式数据集、媒体集与受限视图节点；此前 12 月 15 日 AIP Evals 开始接受已发布的 Agent Manager agent 作为评测目标，每个测试用例在独立 Ontology 模拟中运行。
- 开源自然语言问数引擎 Mnemiq 12 月 21 日被收录发布，模型只在流水线一个阶段提出 SQL，确定性层在执行前裁决是否运行，语义层分 Tier 0 至 Tier 2 逐级加入结构信息与 LLM 提议的含义。
- 开源企业业务本体平台 WHartOnto 12 月 21 日进入 MCP 雷达收录，原生支持 /mcp 与领域 Skills，把业务实体、校验约束、访问边界与受治理动作统一为本体层后经 MCP 暴露给 AI agent。
- DataHashi 12 月 21 日发文介绍其语义层安全模型：消费者与 MCP agent 只能查询 policy.yaml 中 Data Role 明确授权的实体、维度与指标，agent 侧为无 SQL 的只读语义工具面。
- 开源本体问数项目 Knecta 12 月 20 日开立 Data Agent v3 epic，计划把 NVIDIA Auto Ontology 的六项确定性检查移植为答题时护栏；其 v2 在 76 题基准上准确率 86.8%、中位 2 次 LLM 调用与 6.9 秒。
- arXiv 论文 Patch-Bench（12 月 18 日提交、已被 ICLR 2027 接收）以 100 项合成编码任务分别评测效用与数据/权限最小化，1,960 次无错误运行中超过 90% 通过效用、仅 37.9% 遵守数据访问与权限边界。
- arXiv 论文 EarthDataBench（12 月 17 日）以 40 项源自已发表地球科学论文的数据生产任务评测 agent，1,000 份产出中 59.2% 通过科学一致性检查、15.0% 达到专家级质量。
- arXiv 论文提出 Regional Sandbox（12 月 18 日提交）：用单个小区域的全部数据训练不变的生产推荐架构以保留稠密交互，并以多评测 agent 框架经共享日志协调沙箱与生产评测。
- VATOpportunity Agent 12 月 21 日在 Hugging Face Spaces 公开，为香港 AI Agent Challenge 原型，用有界 agent 对聚合 VAT 电子发票数据做区域市场机会筛选、确定性工具逐项验数后交人工复核，数据为合成演示数据。

## 公司发布 / 官方博客

### 1. OceanBase 发布石油石化与电力行业 AI 一体化数据解决方案（12 月 18 日发布，12 月 21 日报道）

OceanBase 12 月 18 日在北京举行的第十六届能源企业信息化大会上发布面向石油石化、电力行业的两大 AI 一体化数据解决方案，12 月 21 日多家媒体报道。石油石化方案覆盖勘探开发、炼油化工、油气储运与终端销售，含智能勘探（自然语言检索地质资料并参考历史专家分析）与生产经营问数（直接查询生产数据并对不同业务指标做关联分析）；电力方案围绕设备运维、负荷预测与设备状态评估，智能运维助手在设备异常时结合实时运行参数、历史故障记录、检修文档与操作手册辅助排查。两大方案由 OceanBase 集中式数据库、分布式数据库与湖库一体 AI 数据平台 OceanLake 协同支撑，OceanLake 连接生产数据、设备记录与行业文档，提供多源数据融合、知识检索、业务语义统一、自然语言问数与行业智能助手建设能力。OceanBase 提出「湖库一体、多模融合、Agent 友好、开源开放」四项技术原则；OceanLake 已于 2026 年 11 月 24 日发布，本次为其在能源行业的落地进展。

- [环球商财网报道（12/21）](https://www.econews.cn/5gtx/202612/17186.html)
- [华夏商讯网报道（12/21）](https://www.bbshuaxia.cn/kjyw/202612/17208.html)

### 2. Zendesk 把 Workforce Management 数据接入 agentic analytics（12 月 21 日）

Zendesk 12 月 21 日开放一项封闭早期访问计划，把 Workforce Management（WFM）数据带入 agentic analytics。主管可把历史遵时率、占用率、处理时长与休假数据同工单数据和 AI agent 数据合并分析，无需手动导出。Zendesk 同时给出迁移时间表：现有 WFM Reporting 与 Monitoring 页面将在 2027 年年中退役，客户需提前规划报表迁移。

- [CX Today 简讯（12/21）](https://cxtoday.com/in-brief/polyai-embeds-voice-agents-directly-on-gamma-s-uk-network)

### 3. 观远数据入选爱分析 AI 数据基础设施全景报告，介绍 DecideX 本体与 Agent 编排（12 月 18 日）

观远数据 12 月 18 日发文称，爱分析 2026 年 11 月发布的《2026 爱分析·AI 数据基础设施厂商全景报告》将其列入 AI 数据工程板块。文章介绍其产品体系由数据底座、Agentic BI 与 DecideX 组成：数据底座负责数据接入、开发、建模与可信支撑，Agentic BI 在 BI 基础上延展问数与洞察，DecideX 将数据、指标、业务知识和决策逻辑组织为 Agent 可理解的业务上下文。DecideX 以业务本体描述业务对象、指标、关系、风险与行动，建立业务术语与实际数据资产的关联；任务执行层支持按业务需求配置 Agent、关联数据资产与业务本体，Agent 调用数据及工具开展查询、分析与证据核查；交付层支持配置 Agent 发布渠道、使用权限与自动运行任务，接入业务工作台、对话入口及企业现有系统。观远数据称已服务 1,000 多家企业。

- [观远数据官方文章（12/18）](https://guandata.com/gy/post/guan-yuan-shu-ju-decidex-2026-iHvkhWNU.html)

### 4. Hex 支持导入 dbt v2 语义模型（12 月 17 日）

Hex 12 月 17 日更新日志加入两项：文件夹可放置常用项目的快捷方式，权限仍归项目所在文件夹，移除快捷方式不影响项目本身；dbt v2 语义模型可经 Apache Ossie 导入 Hex 并转换为 Hex semantic project。导入的语义模型为 Hex 4.0 agent 提供团队已在 dbt 中维护的指标定义；Hex 4.0 已于 12 月 15 日可由管理员设为用户默认体验，同批更新含应用模板与按成本在模型间自动路由。

- [Hex 更新日志汇总（12/17 条目）](https://foxplug.com/changelogs/hex)
- [Hex 发布汇总](https://releases.fru.dev/companies/hex)

### 5. Palantir Workflow Lineage 新增数据集节点，AIP Evals 可测 Agent Manager agent（12 月 15–17 日）

Palantir 12 月 17 日在 2026 年 12 月公告中公布，Workflow Lineage 现可把数据集、流式数据集、媒体集与受限视图作为节点探索，血缘范围由对象类型与工作流扩展至数据集层。此前 12 月 15 日，AIP Evals 开始接受已发布的 Agent Manager agent 作为评测套件目标，套件可从 Agent Manager、AIP Evals 或 AI FDE 创建，每个测试用例以 agent 会话形式在独立的 Ontology 模拟中运行，评测者可检查 agent 创建、编辑或删除了哪些对象；同日 Agent Manager 与 Agent SDK 正式可用，Peer Manager 新增跨 enrollment 的数据集数据与 schema 对等复制，边缘 enrollment 与跨域连接不支持该功能。

- [Palantir 2026 年 12 月公告](https://www.palantir.com/docs/foundry/announcements)
- [Foundry News 报道（12/17）](https://foundrynews.org/posts/palantir-foundry-peers-datasets-across-enrollments-and-tests-agents-in-aip-evals)

### 6. Mnemiq：确定性层裁决 SQL 是否执行的开源问数引擎（12 月 21 日收录）

Agentic Fabriq（YC W26）的开源引擎 Mnemiq 12 月 21 日被收录发布，定位为对自有数据库的自然语言问答，问题到 SQL 之间的每个阶段都是可读、可改、可测的设置。其设计把写 SQL 与决定是否运行分开：模型只在流水线第 05 阶段出现一次并提出查询，其余环节为确定性逻辑，确定性层在任何查询触及数据库之前先行裁决。语义层分三级构建：Tier 0 仅表与列；Tier 1 加入主键、外键、数据画像与值分布等结构信息；Tier 2 加入 LLM 提议的表列描述、粒度、术语表与编码值含义，语义丰富程度与是否经人工认证均可配置。项目附技术报告（DOI 10.5281/zenodo.22806094），以 MCP server / Skill 形式提供。

- [Mnemiq 收录页（12/21）](https://manualesgratis.com/mcp-skills/mnemiq)

### 7. WHartOnto：原生 MCP 的开源企业业务本体平台（12 月 21 日收录）

开源企业业务本体平台 WHartOnto 12 月 21 日进入 MCP Radar 收录，仓库创建于 12 月 15 日，Java 实现，原生支持 /mcp、内置 OAuth 2.1 与 Apache-2.0 许可的领域 Skills。平台把企业实体与关系（业务语义）、校验约束与访问边界（业务规则）、改变状态的操作（受治理动作）建模为统一本体层，再经 Model Context Protocol 与 Agent Skills 安全暴露给任意 AI agent，定位区别于维度指标 RAG、Text2SQL 问数与直接包装端点的原始 MCP。

- [WHartOnto MCP Radar 收录页（12/21）](https://mcp.liqiwa.com/s/MGdaasLab--WHartOnto.html)

### 8. DataHashi 介绍语义层作为数据仓库安全边界（12 月 21 日）

DataHashi 12 月 21 日发文介绍其语义层安全模型：当 AI agent、内部 copilot 与自助工具连接 Snowflake、BigQuery 或 PostgreSQL 时，语义层同时是指标字典与安全边界。DataHashi 把语义治理与仓库执行拆为两项严格分工，消费者、REST 客户端或 MCP agent 只能查询 policy.yaml 中 Data Role 明确授权的实体、维度、度量与指标，未授权对象不可见。Agent 边界为无 SQL 的 MCP 工具面，经 Streamable HTTP MCP 提供固定的只读语义工具，包括 list_catalog、describe_metric、run_semantic_query、drill_down、refine_semantic_query 与 list_dimension_values；文章同时说明该层不替代仓库自身安全。

- [DataHashi 文章（12/21）](https://dev.to/datahashi/how-a-semantic-layer-changes-data-warehouse-security-2e2k)

### 9. Knecta 开立 Data Agent v3 epic：答题时护栏（12 月 20 日）

开源本体问数项目 Knecta 12 月 20 日在 GitHub 开立 Data Agent v3 epic（answer-time guards），计划按 DA3.1 至 DA3.7 顺序推进。背景数据为其 v2 在 76 题基准上准确率 86.8%、中位 2 次 LLM 调用与 6.9 秒，剩余失败集中于 agent 在应当拒绝、追问或怀疑自身结果时仍作答；epic 拟把对 NVIDIA Auto Ontology（2026 年 12 月，commit 6fd52f0）复盘得到的六项小型确定性检查移植进 Knecta 的固定流水线，以代码实现且不给快速路径增加 LLM 调用。验收目标包括 cannot_answer 类别不低于 14.3%、ambiguous_join 不低于 75.0%、其余 v2 类别不低于 v2 值、LLM 调用 p50 保持 2 次、总时长 p50 在 6.9 秒的 10% 以内，完整基准运行需先获 token 预算批准。

- [Knecta GitHub epic（12/20）](https://github.com/marinoscar/Knecta/issues/166)

### 10. VATOpportunity Agent 在 Hugging Face Spaces 公开（12 月 21 日）

VATOpportunity Agent 12 月 21 日在 Hugging Face Spaces 公开，为 2026 年 12 月香港 AI Agent Challenge 的原型。它从聚合 VAT 电子发票数据做区域市场机会筛选：有界 agent 先规划，再运行确定性工具，逐项校验每个数字，最后把简报交给人工复核；策略护栏拒绝企业级、执法、补贴、SQL/shell/web 与提示注入类请求。规划器可用小型本地 LLM（Ollama qwen2.5:1.5b）或确定性关键词规划器，四个检测器覆盖买方-区域×产品类别分段的新兴、未开发、季节性与蓝海机会及覆盖率。仓库明确标注为合成数据、仅供演示，不使用真实纳税人数据，并附只读在线演示。

- [Hugging Face Space（12/21）](https://huggingface.co/spaces/andrewng227/vatopportunity)

## 新闻网站

### 11. Tredence：近 30% 客户在建 agentic AI 方案（12 月 21 日）

数据分析与 AI 公司 Tredence 首席执行官 Shub Bhowmick 12 月 21 日接受 Business Standard 采访时称，公司正为近 30% 的客户构建 agentic AI 方案，18 个月前为 10%，且过去六至八个月几乎所有新 agentic AI 方案都已从试点进入生产。Tredence 总部位于美国，客户包括 Mars、Unilever 与 PepsiCo，此前两轮融资共约 2.05 亿美元，目标 2027 年收入达 5 亿美元。Bhowmick 称公司在底层数据基础之上构建领域专用本体，仪表盘工作正转为在客户数据基础之上放置 ChatGPT、Claude 类对话界面；其 AI 工作分更深层分析、流程 agent 化与底层平台三层，企业越来越要求把人参与的概率性流程改造成 agent 流程并保留人工在环监控。

- [Business Standard 报道（12/21）](https://www.business-standard.com/technology/artificial-intelligence/more-customers-seeking-agentic-ai-solutions-than-last-year-tredence-ceo-126122100842_1.html)

社交媒体分节今日未见可核实的直接相关新发布。

## 论文 / arXiv

### 12. Patch-Bench：技能型 agent 的数据与权限最小化评测（12 月 18 日提交）

arXiv:2612.30302 于 12 月 18 日提交，论文已被 ICLR 2027 接收。Patch-Bench 以 100 项合成编码任务（源自 45 项源任务、含 62 项不同技能，覆盖文档处理、科学分析、配置处理与软件维护）分别用效用与安全两个独立验证器打分：效用验证器检查交付物是否满足功能目标，安全验证器检查执行是否越过任务特定的数据访问与权限边界，包括不必要的数据访问、能力使用、资源消耗与文件修改；100 项中 53 项测数据最小化、47 项测最小权限。1,960 次无错误运行中超过 90% 通过效用、仅 37.9% 遵守边界；移除提示中的显式安全范围段落后，按已公布条件均值计算，每 100 项任务平均少 11.4 项安全通过、少 2.0 项效用通过。带安全指令时最佳配置为 Codex harness 中的 GPT-5.6-sol，效用通过 97/100、安全通过 65/100、两者同时通过 63/100。代码、任务目录与排行榜均已公开。

- [AIVIO 报道（12/21）](https://aivio.news/news/patch-bench-agents-data-privilege-minimisation/)
- [Patch-Bench 解析（12/21）](https://movahedi.ca/developers/blog/patch-bench-agent-privilege-minimization/)

### 13. EarthDataBench：长时程科学数据生产的 agent 基准（12 月 17 日）

arXiv:2612.29183 于 12 月 17 日发布，作者来自上海人工智能实验室等机构，论文标注已被 ICLR 2027 接收。EarthDataBench 从已发表地球科学论文中抽取 40 项数据生产任务，覆盖大气、生物圈、陆面、冰冻圈、水圈、海洋与固体地球七个领域，评测 agent 能否产出可用于研究的数据。评测含 11 个模型与 Codex、Claude Code 等执行 harness 组成的 17 种配置，agent 在无网络沙箱中工作、不能在线搜索或下载数据；评分按累积阶段进行，须先通过低阶段才能进入下一阶段。1,000 份产出中 86.0% 完成交付、59.2% 通过科学一致性检查（S2 及以上）、15.0% 达到专家级质量（S3 及以上），基准总分 31.4（0–100）。作者注明 40 项任务在领域与处理类型上分布不均，且不能排除模型在预训练中见过源论文。

- [EarthDataBench 报道（12/19）](https://blog.pebblous.ai/blog/earthdatabench-agent-science-data-benchmark/en/)

### 14. Regional Sandbox：面向自主 RecSys 研究的区域沙箱（12 月 18 日提交）

arXiv:2612.30146v1 于 12 月 18 日提交，14 位作者。论文指出 LLM agent 已能在数小时内实现新的建模想法，大型推荐系统的瓶颈由构思转到评测，生产验证仍需数周至数月；随机抽样流量会稀疏化用户-物品交互图并降低模型质量。Regional Sandbox 改用单个小而自包含区域的全部数据训练不变的生产架构，在保留稠密本地交互的同时只花一小部分成本，并称在真实区域实验中与生产质量匹配。论文还提出多评测 agent 框架，经共享日志协调沙箱评测与生产评测，使工程师与 LLM agent 能找到后来被生产采纳的改动。

- [arXiv:2612.30146 公告页](https://arxiv.org/abs/2612.30146v1)

## 今日回顾

12 月 21 日，Zendesk 开放 WFM 数据接入 agentic analytics 的封闭早期访问并给出 2027 年年中退役旧报表的迁移时间表；Tredence 首席执行官受访称近 30% 客户在建 agentic AI 方案、目标 2027 年收入 5 亿美元；开源问数引擎 Mnemiq 与本体平台 WHartOnto 被收录，DataHashi 发文介绍语义层安全模型，VATOpportunity Agent 在 Hugging Face Spaces 公开；OceanBase 12 月 18 日发布的石油石化与电力 AI 一体化数据解决方案同日获多家媒体报道。12 月 20 日，Knecta 开立 Data Agent v3 答题时护栏 epic。12 月 18 日，观远数据发文介绍 DecideX 本体与 Agent 编排。12 月 17 日，Hex 支持导入 dbt v2 语义模型，Palantir Workflow Lineage 新增数据集节点。论文方面，Patch-Bench 与 Regional Sandbox 于 12 月 18 日提交 arXiv，EarthDataBench 于 12 月 17 日发布。
