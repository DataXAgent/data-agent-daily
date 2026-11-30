---
layout: post
title: "Data Agent Daily — 2026-11-30"
author: dad
date: 2026-11-30
image: "assets/images/covers/2026-11-30.svg"
description: "KORD 11 月 30 日向 BIRD Mini-Dev 提交 89.60% 的执行准确率（Claude Opus 5.5），高于已发布榜首 89.13%，提交仍在审核中。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- KORD 11 月 30 日向 BIRD Mini-Dev 提交 89.60% 的执行准确率（Claude Opus 5.5），高于已发布榜首 89.13%，提交仍在审核中。
- VIDRAFT 10 月 29 日提交的 Darwin-180B-NL2SQL 在 BIRD Mini-Dev 的 SQLite 切片上得 83.80%（419/500），提交仍开放、未获官方采纳。
- arXiv 论文《Reliable Agentic Data Systems》（11 月 27 日提交、11 月 30 日公告）提出以系统护栏保障数据代理答案可靠性的框架。
- DSArena（arXiv:2611.36888，11 月 27 日提交）以 779 名用户的 2,038 票人类偏好评估数据科学代理，Claude Opus 5 居榜首。
- Databricks Genie Code 公开预览可用只读 DAX 查询对照已迁移的 Power BI 度量值，结果受调用者行级安全限制。
- AWS Glue 数据目录 11 月 29 日宣布语义搜索与业务上下文功能正式可用，覆盖 32 个商用区域。
- AWS Glue 数据目录新增默认采集的血缘事件与可选的 Iceberg 系统表，但默认不记录只读 SELECT。
- AWS 把可信身份传播扩展到 IAM 联合身份，Redshift 可在连接日志中记录联合身份背后的具体用户。
- AWS 宣布 Glue 数据目录与 Snowflake Horizon、Databricks Unity Catalog 的集成；Redshift 读 Databricks Delta 表行数据仍需 UniForm 提供的 Iceberg 元数据。
- Databricks 11 月 24 日宣布 Tag Exchange 进入 beta，Unity Catalog 标签可通过 Iceberg REST 目录以标签形式对外暴露。
- 公开 DuckDB 保险实验显示，一段简短的业务术语到物理列的映射说明把 Qwen2.5-Coder 3B 的通过题数从 42 题中的 3 题提到 10 题。
- 小红书生产级论文 RedMem-Store（arXiv:2611.35522）称其用户记忆存储引擎在 4 亿用户规模下保持 P99 查询延迟约 1 毫秒。
- ACTIS（arXiv:2611.35595）为语义数据库的级联过滤器提供带统计保证的自适应调参，在 42 个基准中的 39 个设置上不弱于唯一可靠基线。
- Falcon（arXiv:2611.36385）在六个数据集上把语义过滤的端到端延迟与 token 成本最多降低 7.3 倍，同时达到目标 F1。
- GoodData Computed Attributes 于 11 月 26 日正式发布，可用 MAQL 定义可复用的客户收入分档等计算属性。
- Qlik 11 月 26 日云发布说明开始分阶段推出 MCP 工具，可编辑已发布仪表板的图表副本，已发布原表不直接改动。
- Strategy 2026 年 11 月发布让 Agent Tuning 正式可用，管理员可单题重跑，但单题重跑结果不计入整体准确率。
- Sisense 2026.4.1 服务包修复自然语言日期过滤器多算下一周期首日的问题，覆盖分析助手、MCP Server 与 Pulse。
- 微软 Tech Hub 11 月 30 日周报称 Fabric 的 Database Hub 已正式发布，另有 Fabric 按需计费预览与数据仓库按需计费预览。

## 公司发布 / 官方博客

### 1. Genie Code 可对照已迁移的 Power BI 度量值，但只按调用者可见的行校验（Databricks，nl2sql.ai 11/30）

Databricks 的 Genie Code 可把导入的 Power BI 报表与其在线数据源对照，而不只依据导出的文件。公开预览用只读 DAX 查询对照 Power BI 语义模型中的度量值，查询使用调用者的 Power BI 权限，包括行级安全。若迁移操作者只能看到东部区域的数据，季度收入数字吻合只能证明东部在所查过滤条件下一致，不能证明全国总数一致，也不能证明新仪表板对东部以外的查看者隐藏了其他区域。同一预览也支持 Tableau Cloud，但校验方式不同：Genie Code 对照在线数据源校验度量值，并对照在线视图的数据与图像比较页面；若某页无在线视图，则需要截图。Tableau 连接器仅支持 Cloud。若连接不可用，Genie Code 只从文件导入，不做在线对照。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/databricks-genie-code-power-bi-migration-row-level-security)

### 2. AWS Glue 数据目录语义搜索正式可用，覆盖 32 个商用区域（AWS 11/29 宣布，nl2sql.ai 11/30）

AWS 11 月 29 日宣布，Glue 数据目录新增的语义搜索与业务上下文功能正式可用，覆盖 32 个商用区域。代理可用 `SearchAssets` 按业务含义搜索数据集，再用 `GetAsset` 取回该资产附带的业务上下文，包括术语表条目、自定义元数据字段与指向查询指引等参考文档的链接；只调熟悉的 `GetTable` 看不到这些注释。发布还新增从支持的 AWS 服务自动摄取元数据，目录元数据与注释存入只读 Iceberg 系统表，可用 Athena、DuckDB 等 Iceberg 兼容引擎以 SQL 查询。AWS 举例说明：销售指南若写明每行是一条明细而非一单，只找到销售交易表而不读该规则的代理可能把行数当成订单数。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/aws-glue-semantic-search-getasset-business-context)
- [AWS 公告（11/29）](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/)

### 3. AWS Glue 数据目录新增可 SQL 查询的血缘，但只读 SELECT 不在默认采集内（nl2sql.ai 11/30）

AWS Glue 数据目录现默认从支持的 AWS 服务采集血缘事件，并提供可选的 Iceberg 系统表供 SQL 查询。支持的生产者包括 AWS Glue ETL 6.1 及更高版本、Amazon EMR `emr-spark-8.2.0` 及更高版本与 SageMaker AI 资产，事件以 OpenLineage 格式收集并建成依赖图。目录的默认采集不包括只读查询，如一条普通的 `SELECT`；因此血缘图里没有某条边，不能证明没有仪表板或数据代理在读该列，删列前除查血缘图外还需另查查询历史或应用日志。系统表默认关闭，启用后仅回填仍在原始事件保留期内的早期事件；新事件一般约 5 分钟内出现。表里每行是一个事件而非一次运行，统计运行数应按 `run_id` 分组。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/aws-glue-lineage-sql-read-only-select-coverage)

### 4. Redshift 可记录共享 IAM 角色背后的具体用户，权限切换是另一回事（AWS，nl2sql.ai 11/30）

AWS 把可信身份传播扩展到 IAM 联合身份，覆盖 Amazon Redshift、AWS Glue 与 Lake Formation。管理员在已有的 SAML 或 OpenID Connect 身份提供者上启用该功能并选定作为 Subject 的声明字段后，AWS STS 把身份上下文附加到联合角色会话上，Redshift 连接日志在 IAM 角色之外同时记录身份提供者用户。默认模式下连接仍使用原有 Redshift 用户（如 IAM 角色用户），日志里出现人名不等于该查询按此人的个人数据库授权执行。另有 Federate users 模式，按 Subject 匹配同名数据库用户并应用其权限；Federate users and groups 还把目录组映射到同名 Redshift 角色。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/redshift-iam-trusted-identity-propagation-audit-vs-permissions)

### 5. Redshift 读 Databricks Delta 表行数据仍需 UniForm 的 Iceberg 元数据（AWS，nl2sql.ai 11/30）

AWS 宣布 Glue 数据目录与 Snowflake Horizon、Databricks Unity Catalog 的集成，把表、机器学习模型与语义视图连同描述、标签与负责人带入目录，并按客户自选的计划刷新。但若要在 Redshift 里读 Databricks Delta 表的行数据，只在目录里找到资产还不够：Redshift 联合指南要求通过 Databricks UniForm 提供 Iceberg 元数据，Lake Formation 设置指南还要求为 Iceberg 兼容启用列映射。目录的只读系统表可供查询数据集信息，不等于查询数据集的行。试点验收应分两步：先确认目录返回预期资产，再用生产流程将使用的身份对表本身跑一条小 `SELECT`。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/redshift-databricks-delta-glue-iceberg-metadata)

### 6. Databricks Tag Exchange 进入 beta：Unity Catalog 标签可随 Iceberg REST 目录对外暴露（Databricks 11/24 宣布，nl2sql.ai 11/29）

Databricks 11 月 24 日宣布 Tag Exchange 进入 beta：Unity Catalog 可把表级与列级标签作为标签放进 Iceberg REST `LoadTable` 响应，供外部引擎与 SQL 代理发现哪张表已认证、哪列属于某类数据。但标签缺失不等于表未分类：Databricks 文档称，若行过滤器或列掩码作用于查询身份（包括经基于属性的访问控制施加的策略），标签不会返回；同一张表，豁免掩码的编目评审员能收到标签，受掩码约束的代理服务主体收不到。表标签可从所属 schema 与 catalog 继承，冲突时表优先于 schema、schema 优先于 catalog；列标签为直接赋值，不从表继承，解析时应按 Iceberg 字段 ID 而非列位置。参与推进该开放标签愿景的厂商包括 Google Cloud、Salesforce、ClickHouse、Atlan、Collibra、DataHub、Immuta、Trust3 AI、PhoenixAI 与 Datastrato。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/databricks-tag-exchange-iceberg-missing-labels-principal)
- [Databricks 博客（11/24）](https://www.databricks.com/blog/sharing-catalog-metadata-across-data-platforms-engines-and-agents)

### 7. GoodData Computed Attributes 正式发布：收入分档可跟随日期过滤器，也可不跟随（11/26 GA，nl2sql.ai 11/30）

GoodData Cloud 于 11 月 26 日让 Computed Attributes 正式发布：团队可用 MAQL 定义可复用的类别（如客户收入分档），用于切片或过滤仪表板，无需向逻辑数据模型加列。关键在于日期过滤器是否应改变客户的分档：同一客户 10 月消费 700 美元、11 月消费 5,300 美元，按 Low（1,000 美元以下）、Medium（1,000 至 5,000 美元以下）、High（5,000 美元及以上）划分，若只看 10 月，分档为 Low；用 `BY {label/customer.id} ALL OTHER WITHOUT PF` 按总体收入 6,000 美元分类，则分档为 High，显示的收入仍可跟随月份过滤器只显示 700 美元。发布说明确认的是 Computed Attributes 的正式发布，GoodData AI 集成仍有限，指南明确点出 Key Driver Analysis 支持不完整。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/gooddata-computed-attributes-revenue-bands-date-filters)

### 8. Qlik MCP 可编辑仪表板图表，已发布原表须先复制（11/26 云发布说明，nl2sql.ai 11/30）

Qlik 11 月 26 日云发布说明称开始分阶段推出 MCP 工具，可编辑已有的仪表板工作表、图表、过滤器窗格与容器，而不只创建工作表或添加图表；分阶段推出意味着并非每个租户都已可见。已发布的工作表不能通过 MCP 直接编辑：`qlik_duplicate_sheet` 把工作表连同图表与过滤器窗格复制进 AI Generated 工作表组，作者在副本上改动，已发布原表不动。`qlik_update_chart` 只改请求中提供的设置，其余设置（含工具外应用的样式）保留。MCP 操作以连接用户的身份运行，沿用其已有角色与空间权限；通过 MCP 删除工作表或对象是永久性的，Qlik 建议把客户端配置为删除前要求确认。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/qlik-mcp-published-dashboard-sheet-editable-copy)

### 9. Strategy Agent Tuning 正式可用：单题重跑只用于诊断，不改整体分数（2026 年 11 月发布，nl2sql.ai 11/30）

Strategy 2026 年 11 月发布让 Agent Tuning 在 10 月预览后正式可用，管理员获得单题 Re-run 按钮。管理员指南明确区分：重跑结果是临时的、不保存，只重新计算所选题的准确率，不重新计算整套题的准确率；一道失败题重跑通过，不能当作代理准确率提升的证据。完整评估把每题标为 Expected 或 Flagged 并报告整体准确率，打开一题可见代理的答案、解读与 SQL 解释。11 月还允许编辑题集，并选择 Auto Tune 是否对仓库数据执行查询；比较两个版本时，应对同一题集使用相同的 Run Cycles 数与 Execute the Query 设置。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/strategy-agent-tuning-single-question-rerun-overall-score)

### 10. Sisense 修复自然语言日期过滤器多算下一周期首日（2026.4.1，nl2sql.ai 11/29）

Sisense 2026.4.1 发布说明（11 月 24 日最后更新）记录一处修复：自然语言日期过滤器对年、季度、月取数时错误地包含了下一周期的第一天，修复覆盖分析助手、Sisense MCP Server 与 Pulse 撰写。举例：3 月 31 日一笔 100 美元、4 月 1 日一笔 900 美元，第一季度总数应为 100 美元，旧过滤器会返回 1,000 美元而答案仍标注 Q1。服务包目前仅面向云客户，本地部署尚待后续提供；Sisense 的上线指南区分分阶段云可用与包含本地客户的正式发布，旧云构建的客户可能要等后续升级才能获得该版本列出的全部变更。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/sisense-nlq-date-filter-next-period-first-day)

### 11. 微软周报：Fabric Database Hub 正式发布，另有按需计费预览（Tech Hub 11/30 周报）

微软 Tech Hub 11 月 30 日周报称，Fabric 的 Database Hub 已正式发布，把数据库发现、资产可见性与运维信号合入同一体验，上下文感知技能帮助代理支持监控、诊断与优化；路线图中的免费可扩展体验、代理可观测性、告警与 OneLake 集成尚未交付，不应视为已发布能力。同篇周报还提到 Fabric 按需计费预览（含零预配 F0 容量）与数据仓库按需计费预览、Fabric 数据仓库 T-SQL 标量 UDF 正式发布，以及 Foundry 多轮评估、语音代理、网络出口控制、Dev Pack 与 CLI 的正式发布。
- [Tech Hub 周报（11/30）](https://staging-tech.hub.ms/ml/roundups/weekly-ml-roundup-2026-11-30)

## 新闻网站

### 12. KORD 向 BIRD Mini-Dev 提交 89.60%，增益来自 MySQL 与 PostgreSQL 而非 SQLite（nl2sql.ai 11/30）

KORD 11 月 30 日向 BIRD Mini-Dev 提交一行业绩：以 Claude Opus 5.5 报告整体执行准确率 **89.60%**，高于 11 月 24 日发布的榜首 Ashish Sinha 执行引导修复条目的 **89.13%**；提交的拉取请求在核查时仍开放，因此 89.60% 是有记录的参选方主张，尚未成为官方第一名。分方言看，KORD 在 SQLite 上为 93.00%（465/500），低于榜首的 93.40%；MySQL 87.00%（435/500），高于榜首的 86.20%；PostgreSQL 88.80%（444/500），高于榜首的 87.80%。三方言合计净增 7 个得分结果。报告称，该轮在 BIRD 固定基线提示词之外加入自动生成的数据库文档（描述列、取值编码、关系与规则），推理时可见只读 SQL 执行的结果或报错并可修正答案，每题最多 3 次查询，首调用提示词约 58,000 token，每方言只跑一轮。提交方使用经调整的数据库连接与超时处理而非官方评估脚本，并公开了预测结果供重评；两轮均用 Claude Opus 5.5，但对照并非控制实验，未隔离文档的单独作用。以上为 Mini-Dev 开发集分数，不是 BIRD 主隐藏测试成绩。
- [nl2sql.ai 报道（11/30）](https://nl2sql.ai/news/kord-bird-mini-dev-89-60-pending-dialect-breakdown)

### 13. Darwin 的 BIRD Mini-Dev 提交可供重评其 SQL，但不能重跑其系统（nl2sql.ai 11/29）

VIDRAFT 10 月 29 日向 BIRD Mini-Dev 提交 Darwin-180B-NL2SQL，报告 SQLite 执行准确率 **83.80%（419/500）**；该拉取请求 11 月 29 日仍开放，数字为提交方报告的结果，不是已采纳的榜单条目。该提交的价值在于读者可检查并尝试重评确切的候选查询：Hugging Face 上的制品卡标明运行日期为 10 月 29 日（韩国标准时间），列出预测结果与评分器，并以 SHA-256 标识 SQLite 标注文件，核查确认当前官方 SQLite 标注文件仍与该哈希一致。公开的评分器比较返回行的集合，不比较行顺序与重复计数，对预测查询设 60 秒时限。模型卡报告难题 460 题中答对 384 题、中等难度 32 题中答对 29 题、简单题 8 题中答对 6 题。发布物含每题一条最终查询与评分代码，不含生成并修订查询的验证引擎；提交只有 SQLite 切片，没有 MySQL 与 PostgreSQL 的三方言总分。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/darwin-180b-mini-dev-sqlite-rescoring-not-rerun)

### 14. 一段简短的 schema 说明提升了保险 text-to-SQL 分数，但只在塑造它的题目上（nl2sql.ai 11/29）

一项公开 DuckDB 实验中，Qwen2.5-Coder 3B 仅凭表名、列名与类型，在 42 道保险题上答对 3 题；加上一段把业务术语映射到物理列的简短说明后，答对 10 题。多出的 7 题全部来自 13 道最简单的题，也就是帮助写出这段说明的那组题，因此该结果宜作回归检查，而非泛化准确率估计。说明纠正的关键是：面向客户的理赔号在 `Claim.Company_Claim_Number` 列，不在 `Claim_Identifier`；初稿写明该区别后模型仍自造 `Claim_Number` 列，修订稿重复声明该列不存在，又多答对 4 题，13 道简单题从仅给 schema 时的 1 题、初稿的 5 题升至修订稿的 8 题。另有对照：追加声明的主外键改了 35 条生成查询但通过数仍为 3/42；只加基准的 OWL 本体而不附其到物理 schema 的映射，得 2/42；一篇未参考题表写成的较长说明得 5/42。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/acme-insurance-text-to-sql-schema-notes-held-out)

## 论文 / arXiv

### 15. Reliable Agentic Data Systems：数据代理的可靠性是系统属性，不是模型属性（11/27 提交、11/30 公告）

Reliable Agentic Data Systems: Challenges, Principles, and a Research Agenda（arXiv:2611.36738，作者 Xiaofei Zhang，11 月 27 日提交、11 月 30 日公告）指出：大语言模型代理越来越多地查询、转换、记忆数据并据此行动，其失败常常是静默的——操作执行了、输出看起来合理，结论或行动仍无依据。论文主张，数据代理系统的可靠性是端到端系统属性，不只是模型属性；判断代理输出所需的许多事实（读了哪一状态、结果是否完整、有何证据支持、输入是否变化）源自数据系统内部，不应事后由模型重建。论文围绕代理答案与行动所承担的义务建立可靠性框架，找出义务失效的根因，并导出系统护栏：记录结果成立的条件、可确定性检查的就强制检查、保留跨请求的血缘与时间、无法机械消除的不确定性要暴露出来。研究议程涵盖意图、可组合证据、可核查主张、派生产物的新鲜度、事务性代理行动与独立保证。
- [arXiv:2611.36738](https://arxiv.org/abs/2611.36738)

### 16. DSArena：以人类偏好评估数据科学代理，Claude Opus 5 居榜首（11/27 提交，补录）

DSArena: Evaluating LLMs as Data Science Agents through Human Preferences（arXiv:2611.36888，作者 Maojun Sun、Jian Huang、Ruijian Han、Yancheng Yuan，11 月 27 日提交，Hugging Face Papers 11 月 27 日收录，上一期未收录，此处补录）搭建在线平台评估作为数据科学代理的大语言模型：用户提交自己的任务与数据集，在随机 A/B 位置比较两份完整分析，投票前隐藏模型身份。对 779 名用户的 2,038 票做 Bradley–Terry 估计，Claude Opus 5 居榜首，其后为 GPT-5.6 Sol 与 DeepSeek V4.1 Flash。用户最常以完整性作为投票理由，更长运行时间与更多图表始终提高获偏好几率；与三位 LLM 评委在 500 组抽样配对上的比较显示，人类选择图表更多、页数更多的报告的比例分别比评委均值高 13.0% 与 11.3%，评委则更青睐更多工具调用与生成文件，强调验证、数值一致性与统计支撑。
- [arXiv:2611.36888](https://arxiv.org/abs/2611.36888)

### 17. RedMem-Store：小红书 4 亿用户规模的 LLM 用户记忆存储引擎（11/26 提交、11/30 公告）

RedMem-Store: Characterizing and Optimizing Storage Engine for LLM User Memory at Production Scale（arXiv:2611.35522，作者 Bing Tian 等，11 月 26 日提交、11 月 30 日公告）介绍小红书面向 4 亿用户的生产级用户记忆存储引擎。多数用户只有少量记忆且常处于闲置状态：为每位用户隔离索引的存储开销过高，共用全局索引又会把查询 I/O 扩到全局语料而非目标用户数据。RedMem-Store 以虚拟集合抽象在物理共享存储上提供逻辑上的按用户隔离，并结合访问感知布局、按用户成批原地更新与集合内混合检索；生产规模负载下 P99 查询延迟保持约 1 毫秒，与用户数量无关，P50 查询延迟相对 Qdrant 最多低 25.8 倍、相对 Milvus 最多低 14.8 倍。该引擎已稳定服务 4 亿用户数月，生产记忆服务的硬件成本降低 90% 以上。
- [arXiv:2611.35522](https://arxiv.org/abs/2611.35522)

### 18. ACTIS：给语义过滤级联做带统计保证的自适应调参（11/26 提交、11/30 公告）

ACTIS: Adaptive Cascade Tuning for Semantic Filters with Statistical Guarantees（arXiv:2611.35595，作者 Neil Marchant、Renata Borovica-Gajic、Benjamin Rubinstein、Olga Ohrimenko，11 月 26 日提交、11 月 30 日公告）针对语义数据库系统用大语言模型逐条评估自然语言谓词的成本问题：廉价代理先给全部元组打分，只把不确定的交给昂贵的大模型。论文审计发现，现有若干调参方法常违反精度与召回目标：当前最优技术在最多 90.5% 的基准上被证为不可靠，准确率目标最多可偏离 70 个百分点以上。ACTIS 用随时有效的检验与有限样本保障增量获取 oracle 标签，解耦的固定序列搜索探索细粒度阈值网格，方差最小的重要性采样减少无信息负例上的标签花费，信息价值停止规则在继续标注的成本超过预期节省时停下。在 42 个基准上，ACTIS 在 39 个设置上不弱于唯一可靠的基线，oracle 调用最多减少 5.1 倍。
- [arXiv:2611.35595](https://arxiv.org/abs/2611.35595)

### 19. Falcon：语义过滤级联最多省 7.3 倍延迟与 token 成本（11/26 提交、11/30 公告）

Falcon: Fast, Lightweight, and Robust Cascade for Oracle-Efficient Semantic Filtering（arXiv:2611.36385，作者 Zepeng Liu、海蓝、Yiming Shi、Sheng Wang、Zhifeng Bao，11 月 26 日提交、11 月 30 日公告）同样面向自然语言谓词过滤：用大模型先验与少量 oracle 标注样本把通用嵌入转为谓词感知的语义向量，以信息引导采样在正例稀少时仍有效，再以轻量多视角代理打分并选取最激进的级联阈值，质量经加性 F1 预算认证。六个数据集上的实验显示，Falcon 在达到目标 F1 的同时，把端到端延迟与 token 成本相对现有方法最多降低 7.3 倍。
- [arXiv:2611.36385](https://arxiv.org/abs/2611.36385)

## 社交媒体

X、Instagram、Facebook、LinkedIn、Reddit 当日无数据代理直接相关的新内容；Threads 上一条 11 月 30 日的 Vanna 2.0 介绍帖为旧功能推广（Vanna 原项目已于 2026 年 3 月归档），未作条目收录。

本期检索范围内，Snowflake、OpenAI、Anthropic、Google、ThoughtSpot、Hex、dbt Labs、Cube、Tableau/Salesforce、Sigma、Omni、Wren AI、DB-GPT、Chat2DB、Vanna、DocETL、Apache Gravitino 及阿里云、火山引擎、腾讯云、百度智能云、华为云、京东云、网易智企、帆软、思迈特、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技 11 月 29–30 日无数据代理相关新发布；arXiv cs.DB 11 月 30 日批次其余论文（学习索引纵向评测、SURF 近似最近邻检索、关系-向量数据库、数据库内核性能回归实证研究、动态子树众数、燃料供应链信息系统）与主题无直接关系；Hugging Face Papers 11 月 30 日榜单除 DSArena 外未见直接相关新论文；36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ、DataTalks.Club 当日无数据代理直接相关的新内容。

## 今日回顾

KORD 11 月 30 日向 BIRD Mini-Dev 提交 89.60% 的执行准确率，高于已发布榜首 89.13%，增益来自 MySQL 与 PostgreSQL，提交仍在审核中；VIDRAFT 10 月提交的 Darwin-180B-NL2SQL 在 SQLite 切片上得 83.80%，提交仍开放。arXiv 新论文提出以系统护栏保障数据代理可靠性的框架，DSArena 以 779 名用户的 2,038 票人类偏好评估数据科学代理，Claude Opus 5 居榜首。Databricks Genie Code 公开预览可对照已迁移的 Power BI 度量值，AWS Glue 数据目录语义搜索与血缘功能上线，Redshift 获可信身份传播与 Delta 表查询路径，Databricks Tag Exchange 进入 beta。GoodData Computed Attributes 正式发布，Qlik 开始分阶段推出 MCP 编辑工具，Strategy Agent Tuning 正式可用，Sisense 修复自然语言日期过滤器。RedMem-Store 在 4 亿用户规模下保持 P99 查询延迟约 1 毫秒，ACTIS 与 Falcon 两篇论文分别给出带统计保证的语义过滤级联调参与最多 7.3 倍的成本降低。
