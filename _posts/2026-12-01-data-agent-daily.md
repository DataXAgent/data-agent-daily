---
layout: post
title: "Data Agent Daily — 2026-12-01"
author: dad
date: 2026-12-01
image: "assets/images/covers/2026-12-01.svg"
description: "Google Cloud 12 月 1 日发布 ADK NL2SQL 数据代理评测指南，以确定性语义等价度量替代易误判的字符串与表比对。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Google Cloud 12 月 1 日发布 ADK NL2SQL 数据代理评测指南，以三层评测与六步归一化替代字符串比对。
- ClickHouse 12 月 1 日在 re:Invent 发布一揽子更新：入选 AWS 语义层合作伙伴首批名单、S3 Tables 支持正式可用、Schema Advisor 进入私测、dbt Platform 集成进入公测。
- Strands Box 原生支持把追踪发往 Langfuse，凭据由 Box 持有、不进代理进程；该功能随 Strands Box v0.2.4（11 月 19 日）发布。
- dbt Platform 的 ClickHouse 预览可跑模型，但不含 Semantic Layer，且两家厂商的接入说明仍不一致。
- Snowflake Semantic View Autopilot 预览可把已编目的 Tableau 与 Power BI 模型转为语义视图，但 Tableau 的过滤器、参数与表计算不会跟过来。
- Amazon Connect 11 月 29 日发布按代理评分：评分只计该代理拥有的轮次，委派不转移归属、交接才转移。
- Qlik Answers 12 月 1 日更新把字段可见性贯穿答案全程：可见主维度仍可分组，按隐藏源字段过滤的问题会失败。
- MotherDuck 嵌入式仪表板可用同一服务账号服务不同租户：后端在创建嵌入会话时绑定租户，安全视图按租户过滤行。
- 微软 11 月把 Fabric Eventstream 发布与消费业务事件列为正式可用，发布方可跨区、消费方须与事件模式集同区。
- BytePlus iDA v4.4.1 的内部优先搜索只是检索偏好，不是搜索边界；公开网络搜索与 SQL 工具须分开检查。
- Databricks Lakeflow Designer 里把本地文件拖到画布上得到的是卷备份的 Source，不是托管表；建托管表须用 Create table from file。
- Qlik MCP 11 月 30 日更新后可建 webhook 触发的工作流，但连接仍须事先存在，助手不能新建。
- arXiv 论文《Rethinking Decomposition》（11 月 27 日提交、12 月 1 日公告）对照实验显示，管理者编排的问题分解未显著提升代理式 text-to-SQL 的准确率，延迟翻倍以上。
- StateForge（arXiv:2611.38108，11 月 27 日提交）以状态变化监督合成工具调用代理的长程训练数据，4B 模型在 τ²-Bench 上达 91.17% 宏平均成功率。
- Natural-Language-to-GPML（arXiv:2611.39540，11 月 29 日提交）把自然语言转 ISO 图查询语言，发布双 oracle 验证的基准，在 GPML-Bench-50 上达 72.0%。
- Decisionhouse（arXiv:2611.40459，11 月 30 日提交）提出让规范分析原生进数据栈：DeQL 声明式决策查询语言加自动建模选择。

## 公司发布 / 官方博客

### 1. Google Cloud 发布 ADK NL2SQL 数据代理评测指南：三层评测加六步归一化（Google Cloud 博客 12/1）

Google Cloud 12 月 1 日发布《Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents》（作者 Rupjit Chakraborty），针对已从单次查询翻译演变为自主数据代理的 NL2SQL 系统，给出 ADK 内的评测做法。文章指出，ADK 内置的 `tool_trajectory_avg_score`（按工具参数精确匹配，含原始 SQL 字符串）与 `response_match_score`（ROUGE-1 词重叠）会误判有效的 SQL 变体；指南把内置与自定义度量组合为三层：轨迹评测（`tool_trajectory_avg_score`，`match_type` 设为 `IN_ORDER`、`ignore_args` 设为 `true`）、确定性语义等价（自定义 Python 度量 `semantic_sql_result_match`，把金标与预测结果集归一化后比对，零 LLM token 成本）、LLM-as-a-Judge 评分（`rubric_based_final_response_quality_v1`）。文章列出标准度量失效的五种情形——列别名、列顺序、行顺序、数据类型与精度、多余的有用列，并给出六步归一化流程：标准值归一化、按值计数对齐列、超集列过滤、一对一列映射、行顺序无关的哈希比对、相等判定；度量经 `custom_metrics` 注册进 `eval_config.json`，用 `adk eval` 运行。
- [Google Cloud 博客（12/1）](https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents)

### 2. ClickHouse re:Invent 一揽子发布：语义层合作伙伴、S3 Tables 正式可用、Schema Advisor 私测（ClickHouse 博客 12/1）

ClickHouse 12 月 1 日发布 re:Invent 周公告。AWS 选 ClickHouse 为语义层合作伙伴队列（Semantic Layer Partner Cohort）的首批启动伙伴，称该队列针对代理在生产前停滞的常见原因：没有东西告诉代理业务术语的含义、可信来源或适用规则。Amazon S3 Tables 支持在 ClickHouse Cloud 正式可用，开源 ClickHouse 获得 AWS Glue Data Catalog 支持，可通过 DataLakeCatalog 引擎查询 Glue 注册的 Iceberg 表、读写 S3 Tables。Schema Advisor 进入 ClickHouse Cloud 私测：从建议到影响分析（在沙箱里重放真实查询）再到零停机部署，模型调用走 Amazon Bedrock 的托管推理。另有跨区复制私测、出站 AWS PrivateLink 私测、dbt Platform 第一方集成公测（基于新 v2 适配器与 ClickHouse ADBC 驱动）、ClickHouse Observability 公测、Managed Postgres 在 AWS 正式可用、ClickHouse Security 预览、AI Gateway 公测与 Langfuse Topics 公测。公告还提到上周扩大的与 AWS 的五年期、15 亿美元以上的战略合作协议，以及 2027 年 1 月 4 日至 2 月 5 日的 Data for Good Work 黑客松（12 月 1 日开放申请）。
- [ClickHouse 博客（12/1）](https://clickhouse.com/blog/aws-reinvent-2026)

### 3. Strands Box 可把追踪发往 Langfuse，代理拿不到凭据（ClickHouse 12/1 报道；Strands Box v0.2.4 11/19）

Strands Box 现支持原生 Langfuse 遥测目标：在 `box.toml` 里加几行，Box 把代理的 OpenTelemetry 追踪转发到 Langfuse，本地或 Amazon Bedrock AgentCore Runtime 均可；Langfuse 凭据由 Box 从运行者环境读取并自行认证出站请求，不进代理进程。每次模型调用、工具调用与 token 数都会出现在 Langfuse 里。ClickHouse 12 月 1 日在 re:Invent 公告中重点介绍了该集成，功能随 Strands Box v0.2.4（11 月 19 日）发布。但加上 Langfuse 目标会替换 Box 默认的本地遥测文件；同时需要两处输出时，须显式再配一个文件目标。凭据隔离也不等于追踪脱敏：示例设置会把模型输入输出（含工具调用与结果）以结构化消息发往 Langfuse。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/strands-box-langfuse-trace-export-local-policy-log)
- [ClickHouse 博客（12/1）](https://clickhouse.com/blog/aws-reinvent-2026#langfuse-integrates-natively-with-aws-strands-box)

### 4. dbt Platform 的 ClickHouse 预览可跑模型，但不含 Semantic Layer（dbt Labs 11/30 指南，nl2sql.ai 12/1）

ClickHouse Cloud 已列为 dbt Platform 的公开预览连接：托管的 dbt v2 环境可对 ClickHouse Cloud 跑转换。但该连接不提供 dbt Semantic Layer；想建模后再把度量定义经 Semantic Layer 交给 BI 工具或分析代理，仍是另一项单独决策。托管连接仅支持用户名密码认证，不支持 OAuth、密钥对认证、SSH 隧道与私有连接；适配器经 8443 端口 HTTPS 连接，而非 ClickHouse 原生协议的 9440 端口。两家厂商的接入说明目前不一致：dbt Labs 称之为公开预览，ClickHouse 的适配器指南仍称托管连接为私有测试版并附申请表。ClickHouse 另称其 dbt Core 1.x Python 适配器仍正式可用并维护。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/dbt-platform-clickhouse-cloud-preview-no-semantic-layer)
- [dbt Labs 指南（11/30）](https://docs.getdbt.com/docs/connect/clickhouse)

### 5. Snowflake 可直接导入 Tableau 模型，但过滤器不会跟过来（11/20 预览，nl2sql.ai 12/1）

Snowflake 11 月 20 日的预览允许 Semantic View Autopilot 从已由 Horizon Catalog 连接器摄入的 Tableau 或 Power BI 模型创建语义视图，无需导出或上传文件，预览面向 AWS 上的 Snowflake 账户。Tableau 导入会带过来关系与字段描述，但留下过滤器、参数、表计算与别名：若某 Tableau 数据源用数据源过滤器排除测试订单，导入后的视图不会复现该排除。文件上传路径的做法不同：支持的数据源过滤器会变成命名过滤器，自定义指令要求 Cortex Analyst 对每次查询都应用它们，但并非所有过滤器类型都能转换。Power BI 另有条件：DAX 度量、原生查询与 Power Query 步骤仅在租户设置开启「Enhance admin APIs responses with DAX and mashup expressions」时才可导入；保存在报表而非模型里的度量，以及经 `USERELATIONSHIP` 使用非活动关系的度量，不会被转换。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/snowflake-autopilot-connected-tableau-import-drops-filters)
- [Snowflake 文档](https://docs.snowflake.com/en/user-guide/views-semantic/autopilot)

### 6. Amazon Connect 按代理评分：委派不转移归属，交接才转移（AWS 11/29 发布，nl2sql.ai 12/1）

Amazon Connect Customer 现可对同一自助服务联系中工作的单个 AI 代理分别评分。AWS 11 月 29 日公告称，管理员可用内置或自定义标准，在分析仪表板里按代理查看汇总评分。管理员指南中的关键界限是：评分反映该代理拥有的轮次，而非它参与过的所有轮次。代理委派工作但保留控制权时，该轮次仍归属控制方；代理移交控制权后，移交那轮仍属第一方，后续轮次属于接手方。Lex bot 表单的边界不同：它包含所选 bot 之下的 AI 代理轮次；Overall 表单看完整自助交互，无需参与者 ARN。AWS 把会话分析列为自动自助评测的前提，自助绩效评测仅限 Connect Customer 无限 AI 套餐；公告列出 9 个可用区域，未报告评分与人工评审的一致程度。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/amazon-connect-agent-evaluation-delegation-handoff-attribution)
- [AWS 公告（11/29）](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-ai-agent-evaluation/)

### 7. Qlik Answers 字段可见性贯穿答案全程：可见主维度仍可分组（Qlik 12/1 更新，nl2sql.ai 12/1）

Qlik 12 月 1 日云发布说明称，Qlik Answers 现把字段可见性应用于答案的每一步。实际后果是：可见的主维度仍可生成分组，但按其隐藏源字段过滤的问题会失败。Qlik 用日历举例：应用有一个基于隐藏字段 `Calendar.Year` 的可见主维度 Year，「Sales by Year」仍可工作，因为分组只需要可见主维度；「What are sales this year?」则需要对 `Calendar.Year` 过滤，集合分析与选择作用于字段，主维度不能替代该字段。反过来，隐藏主维度并不会隐藏其底层字段，若字段仍可见，Qlik Answers 仍可直接使用；不在逻辑模型组内的主维度会被标记为 Excluded，而非仅隐藏，Qlik Answers 不使用它。Qlik 建议：只想去掉数据时，同时隐藏主维度与底层字段；改完可见性后点 Sync application，再重跑成对问题验证。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/qlik-answers-hidden-fields-master-dimension-filters)
- [Qlik Cloud 发布说明（12/1）](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/WhatsNew/WhatsNew.htm)

### 8. MotherDuck 嵌入式仪表板可共用服务账号而不共用租户行（MotherDuck，nl2sql.ai 12/1）

两个客户可打开同一嵌入式 MotherDuck 仪表板、以同一服务账号跑同一 SQL、看到不同行。差别不在仪表板过滤器：应用后端在创建嵌入会话时提供租户，Share 上的安全视图用该值决定会话可读的行。后端用可创建嵌入会话的读写凭据调用 MotherDuck；会话内是针对目标服务账号的有范围、只读、24 小时过期的 token，是浏览器应收到的唯一凭据。服务账号决定仪表板能访问什么数据，安全视图决定它从共享表里拿到哪些行。安全视图拿 `tenant_id` 与 `session_context('tenant')` 比较；token 未设置的键仍可用连接上下文补上，因此策略用到的每个键都应在每个 token 上绑定，而不是把缺省当作拒绝。上线前应为两个测试租户各建会话并跑同一查询，核对各自看到的行与合计，而不只看 iframe 是否加载。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/motherduck-embedded-dives-token-context-tenant-isolation)
- [MotherDuck 嵌入式 Dives 文档](https://motherduck.com/docs/key-tasks/embedding/embedding-dives/)

### 9. Fabric Eventstream 发布与消费业务事件正式可用，消费方须与模式集同区（微软 11 月 GA，nl2sql.ai 11/30）

微软把 Fabric Eventstream 发布与消费业务事件（Business Events）列为 11 月正式可用，两侧的区域规则不同：发布方可以与事件模式集（Event Schema Set）不在同一区域，消费方必须与该模式集同区；因此排布下游分析流时，应先确认模式集的位置，而非发布方的位置。工作区私有链接也可能阻断跨工作区的消费：若模式集所在工作区屏蔽公开访问，指南要求把消费方 Eventstream 放进该工作区，或从消费方网络建立私有链接。发布侧目前只接受 JSON 目标；若出站模式与目标事件模式一致，无需映射，否则发布前须做映射。多事件一起选为源时，须属于同一事件模式集。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/fabric-eventstream-business-events-cross-region-publish-local-consume)
- [微软发布方文档](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/publish-business-events)
- [微软消费方文档](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/consume-business-events)

### 10. BytePlus iDA 的内部优先搜索只是偏好，不是边界（v4.4.1 11/5 发布说明，nl2sql.ai 12/1）

BytePlus iDA v4.4.1（11 月 5 日）发布说明描述了两种搜索策略：由模型决定如何搜索，或优先检索内部企业信息；该策略与已配置的检索范围并行工作，不替代检索范围。检索工具分两个范围：All Assets 全局搜索（若管理员配置了选定资产，系统优先检索这些资产），Associated Knowledge Base 只检索绑定到该代理的知识库。公开网络搜索与 SQL 工具是另外的控制项：网络搜索可调用公开搜索引擎补充答案，SQL Tools 开启后代理可按问题生成并执行 SQL，Python 工具开启后可写并运行 Python；若代理只应解释已批准的度量定义，应把执行类工具关掉。发布与配置说明未规定内部检索无结果时的保证回退顺序；只测已知存在的定义，测不到回退情形。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/byteplus-ida-internal-first-search-scope-web-search)
- [BytePlus iDA v4.4.1 发布说明](https://docs.byteplus.com/en/docs/ModelArk/1455497)

### 11. Lakeflow Designer 拖本地文件上画布得到的是卷备份，不是托管表（Databricks 文档，nl2sql.ai 12/1）

Databricks 文档记录了把本地 Excel 或 CSV 文件带进 Lakeflow Designer 的两种路径，选错路径决定了存什么。把文件拖到打开的可视化准备画布上，Designer 创建一个读取 Unity Catalog 卷内上传副本的 Source 算子；改在 Source 配置里选 Create table from file，Designer 创建托管的 Unity Catalog 表。两条路都把数据放进准备流，只有后者以托管表持久化。在 Visual data prep 落地页拖放 CSV、JSON、Excel 或 PDF，会打开 As source 导入并预选文件；拖放 `.designer.ipynb` 则在编辑器里打开导入的准备流程。读卷内 Excel 时可指定工作表与 `A1:B10` 这类有界范围，单格引用或 `A:A` 整列范围不受支持；留空则读整表。Databricks 文档称建表路径适用于本地 CSV 与 Excel 文件，并建议数据量大时用它；PDF 在拖放列表里出现，不等于建表路径接受 PDF。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/lakeflow-designer-local-file-volume-copy-managed-table)
- [Databricks 摄入指南](https://docs.databricks.com/aws/en/lakeflow-designer/ingest-data)

### 12. Qlik MCP 可建 webhook 触发的工作流，但建不了连接（Qlik 11/30 更新，nl2sql.ai 11/30）

Qlik 11 月 30 日云更新称，AI 助手现可创建或更新以 webhook 启动的自动化：用户在聊天里描述触发器，助手经 Qlik MCP 服务器配置，无需用户打开 Automate 编辑器；示例包括应用重载失败时启动工作流、外部票务系统发 webhook 时启动工作流。触发器不等于连接：助手可查找并绑定已有的自动化连接，但不能创建连接；多个连接匹配时应询问用哪一个，无匹配时对应模块保持未绑定。Qlik 提醒部分功能可能分阶段推出。Qlik Cloud 事件的可用过滤器取决于事件类型，例如 App Created 与 App Published 可按空间 ID 过滤、不能按应用 ID 过滤；指南还区分经自身 URL 调用的 Triggered 模式与经 webhook 连接器监听的 Webhook 模式。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/qlik-mcp-webhook-automation-existing-connections)
- [Qlik Cloud 更新日志（11/30）](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/WhatsNew/WhatsNew.htm)

## 论文 / arXiv

### 13. Rethinking Decomposition：问题分解未显著提升代理式 text-to-SQL，延迟翻倍以上（11/27 提交、12/1 公告）

Rethinking Decomposition: A Controlled Pilot Study of Agentic Text-to-SQL（arXiv:2611.38183，作者 Duoduo Liao、Sehaj Gill、Shubham Sandeep Nirgude、Callie C. Liao，11 月 27 日提交、12 月 1 日公告）用对照实验隔离问题分解的独立贡献：代理式 text-to-SQL 系统常把复杂问题先拆成中间子问题再生成 SQL，但已有做法把分解与其他架构组件绑在一起。实验在固定数据库、schema、提示词、验证机制与评测协议下，比较直接生成与 LLM 管理者编排的分解（选择性与强制路由），覆盖 100 组人工编写的真实数据库问答与 62 组选自 BIRD 的问题。结果显示，管理者编排的分解在受测条件下没有统计显著的性能提升；直接生成的执行准确率最高（严格 90%、归一化 91%、LLM 评委把关 92%），且推理调用少得多；分解使端到端延迟翻倍以上。选择性分解偶尔能解出直接生成失败的问题，但会被其他情形的新错误抵消；人工评估认为分解过程本身多产出有效的中间子问题，错误主要在下游 SQL 生成与组合环节。结论是分解应有选择地使用，而非默认带来稳定收益。
- [arXiv:2611.38183](https://arxiv.org/abs/2611.38183)

### 14. StateForge：以状态变化监督合成工具调用代理的长程训练数据（11/27 提交、12/1 公告）

StateForge: Synthesizing Verifiable Long-Horizon Data for Tool-Using Agents via State-Change Supervision（arXiv:2611.38108，作者 Wenlong Fei 等，11 月 27 日提交、12 月 1 日公告）针对工具调用代理长程训练数据的合成：成功的工具调用不保证任务完成，而按参考调用匹配又会否决有效的替代执行。StateForge 以状态变化监督统一数据合成、监督微调与强化学习：构建带显式状态空间与状态查询/转换工具的可执行环境，按依赖引导的工具工作流执行得到可达的状态变化目标，作为任务合成与任务目标一致性检查的依据；三种轨迹合成模式（Direct、Progressive、Recovery）共享同一目标，支持按精确状态变化匹配过滤 SFT 轨迹、奖励必需变化并惩罚非预期修改。StateForge 产出 544 个环境与 1,697 个任务，平均每任务 69 次工具调用；4B 参数模型在代表性工具使用基准上达到专业代理模型中的最优水平：τ²-Bench 宏平均成功率 91.17%、DeepPlanning Shopping 准确率 43.33%、BFCL-v3 多轮总分 27.25%。
- [arXiv:2611.38108](https://arxiv.org/abs/2611.38108)

### 15. Natural-Language-to-GPML：自然语言转 ISO 图查询语言，双 oracle 验证基准（11/29 提交）

Natural-Language-to-GPML: Dual-Oracle Witness Synthesis, Orthogonal Subspace Merging, and Live Schema-Constrained Decoding for ISO/IEC 39075 Graph Queries（arXiv:2611.39540，作者 Madhulatha Mandarapu、Sandeep Kunkunuru，11 月 29 日提交）针对公开 Text-to-Cypher 数据集缺失 GPML 模式、混入未执行输出的问题，提出面向图查询的自然语言转 GPML：发布 Samyama-GPML-Bench-100（v2）与 Samyama-RealKG-NLQ-Bench-160 两个基准，经 SIGMOD 2022 GPML 参考求值器与 samyama-graph 双 oracle 共同验证（100.0% 规范一致，260 个 foil 全部 0.0% 通过率）。方法结合按行无限模式合成、季度轮次慢拟合、Jacobi SVD KnOTS 合并、Step-GRPO 与方言迁移 AdvKD；Shoonya-Cypher-1.3B-v2.4 在 GPML-Bench-50 上从 0.0% 升至 72.0%，GPML-Bench-100 v2 上 64.0%，RealKG-NLQ-160 上 36.88%；Schema-FSM v5.8 与 MVCC 验证在 Samyama-InProc-36 上解出 100.0%（36/36），INT8 常驻内存 390.3 MiB。开放权重（Apache-2.0）与基准已发布。
- [arXiv:2611.39540](https://arxiv.org/abs/2611.39540)

### 16. Decisionhouse：让规范分析原生进数据栈，DeQL 加自动建模选择（11/30 提交）

Decisionhouse: Prescriptive Analytics in the Data Stack（arXiv:2611.40459，作者 Matteo Brucato、Fjodor Kholodkov、Soren Little、Jakob Mayer、Duc Nguyen，11 月 30 日提交，刊于 PVLDB 19(10)）指出：SQL 与查询优化器让数据检索原生化、湖仓让 ML 训练与服务原生化，但规范分析（在数据约束下计算最优行动）仍在平台之外，每个优化问题都要从数据抽取到求解器调用手搭一条管线。Decisionhouse 提出一类新的数据基础设施：DeQL（Decision Query Language），一种声明式 SQL 扩展，用户直接在关系数据上表达决策问题；自动建模选择，利用查询与数据语义挑选合适的问题类别与求解器——该选择可把查询的复杂度类别从 NP-hard 变为多项式；以及从查询解析到求解器执行的端到端优化集成。论文称，Decisionhouse 可应对让优化留在平台之外的若干挑战，包括管线脆弱、建模专业知识门槛、结构盲区与可扩展性断崖，使决策像查询数据一样可及。
- [arXiv:2611.40459](https://arxiv.org/abs/2611.40459)

## 社交媒体

X、Instagram、Facebook、LinkedIn、Reddit 当日无数据代理直接相关的新内容；KORD 11 月 30 日提交的 BIRD Mini-Dev 89.60% 截至发稿仍在审核中，未见上榜消息，已发布榜首仍为 89.13%。

本期检索范围内，OpenAI、Anthropic、ThoughtSpot、Hex、Tableau/Salesforce、Sigma、Omni、Wren AI、DB-GPT、Chat2DB、Vanna、DocETL、Apache Gravitino 及阿里云、火山引擎、腾讯云、百度智能云、华为云、京东云、网易智企、帆软、思迈特、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技 11 月 30 日至 12 月 1 日无数据代理相关新发布；arXiv cs.DB 12 月 1 日批次其余论文（B+ 树多版本、学术数据分类、近似最近邻预算分配、基数草图、差分隐私、医疗路径建模、跨模态向量检索、Bloom 过滤器、最大二团计数等）与主题无直接关系；Hugging Face Papers 12 月 1 日榜单未见直接相关新论文；36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ、DataTalks.Club 当日无数据代理直接相关的新内容。

## 今日回顾

Google Cloud 12 月 1 日发布 ADK NL2SQL 数据代理评测指南，以三层评测与六步归一化替代易误判的字符串与表比对。ClickHouse 在 re:Invent 发布一揽子更新，入选 AWS 语义层合作伙伴首批名单，S3 Tables 支持正式可用，Schema Advisor 进入私测，dbt Platform 集成进入公测；Strands Box 原生支持把追踪发往 Langfuse，凭据不进代理进程。Snowflake 可把 Tableau 与 Power BI 模型转为语义视图，但 Tableau 的过滤器不会跟过来；Amazon Connect 按代理评分只计该代理拥有的轮次；Qlik Answers 把字段可见性贯穿答案全程，Qlik MCP 可建 webhook 触发的工作流；MotherDuck 嵌入式仪表板可用同一服务账号服务不同租户；Fabric Eventstream 业务事件正式可用；BytePlus iDA 的内部优先搜索只是偏好；Lakeflow Designer 拖文件上画布得到的是卷备份而非托管表。arXiv 上，问题分解的对照实验显示分解未显著提升代理式 text-to-SQL，StateForge 以状态变化监督合成工具代理的长程训练数据，自然语言转 GPML 的双 oracle 基准发布，Decisionhouse 提出让规范分析原生进数据栈。
