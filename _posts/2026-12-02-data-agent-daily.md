---
layout: post
title: "Data Agent Daily — 2026-12-02"
author: dad
date: 2026-12-02
image: "assets/images/covers/2026-12-02.svg"
description: "AWS 在 re:Invent 主题演讲中把 AWS Context 列为正式可用、Athena 换上 DuckDB 引擎进入预览，称代理已成为数据的重度用户。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- AWS 12 月 1 日 re:Invent 主题演讲：AWS Context 正式可用、Athena 换上 DuckDB 引擎进入预览，DuckDB SQL 成为 AWS 分析的通用方言。
- Snowflake 与微软 12 月 1 日宣布 Ignite 合作：Microsoft 365 Copilot 联邦连接器正式可用，可在 Teams 与 Copilot 内调用 Cortex Agents。
- AWS Glue 数据目录语义搜索 11 月 29 日正式可用，可按计划同步 Snowflake 与 Databricks 的目录元数据。
- AWS Quick 主动式预览：无提示刷新分析、起草回复，仍须用户批准才发送；另有团队预算预览可按人或按团队跟踪超额。
- BigQuery 12 月 1 日发布说明：Drive 预览允许 SQL 直接把 Drive 文件传给 AI 函数，但只读第一个 Sheet 标签页。
- AWS IAM 代理与工作负载身份进入预览：同一角色下的不同代理可在 CloudTrail 中区分；Agent Registry 代理清单正式可用。
- Snowflake 12 月 1 日 DCM 预览：API、外部访问与存储集成可写入项目定义，但存储桶授权仍须云厂商另行授予。
- Redshift Serverless express 12 月 1 日发布：Data API 无需工作组即可调用，但须先按区域激活。
- 独立实测：Athena 的 DuckDB 预览在 45 条语句中 23 条失败，另有 5 条静默返回不同结果。
- BenchSaaS V1.0（12 月 1 日）：165 起数据库写入失败全部通过了纯文本评测。
- nl2sql.ai 12 月 1 日评测审计：只给 schema 不给 dbt 文档时，同一 Haiku 评委把 59 条正确答案误判为错。
- arXiv 论文（12 月 1 日提交）：从企业管线代码蒸馏 schema 血缘，text-to-SQL 准确率从 27.4% 升至 75.0%。
- arXiv 论文 DecideSQL（12 月 1 日提交）：把自然语言谓词当概率关系处理，在 DuckDB 上实现语义查询。
- BIRD：OriginOne 12 月 2 日提交 Lumen-P v2.6，Mini-Dev SQLite 报 90.60%，尚未上榜；KORD 89.60% 仍在审核。

## 公司发布 / 官方博客

### 1. AWS re:Invent 主题演讲：AWS Context 正式可用，Athena 换上 DuckDB 引擎（AWS 12/1）

AWS 首席执行官 Matt Garman 12 月 1 日在 re:Invent 主题演讲中把 AI 代理定为 AWS 重新设计技术栈的首要用户，发布一揽子与数据代理直接相关的公告。AWS Context 正式可用：它为代理建一张公司数据如何连接、业务术语含义何在的上下文图谱；为 AWS 自有数据库与分析服务创建和存储图谱免费，覆盖 Aurora、RDS、DynamoDB、Athena、Redshift 与 S3 Tables，Snowflake 与 Databricks 目录的连接进入预览，导入组织自有本体也在预览中，代码仓库支持定于明年初。Amazon Athena 换上 DuckDB 引擎进入预览：AWS 称查询比 Athena 引擎 v3 快至 2 倍，100 GB 以上查询成本低至 50%，DuckDB SQL 成为 AWS 分析的通用方言；DuckDB Scales 插件可把一条查询分到多台服务器，数十 TB 数据数秒内返回，预览中提供、随 2027 年 Athena 正式可用一同开源；DuckDB 将进驻 EMR（2027 年上半年）与 Redshift（2027 年下半年）。预览覆盖 5 个区域（美东 1 区、美东 2 区、美西 2 区、欧洲爱尔兰、亚太东京），按 DPU 计费，预览价 0.35 美元/DPU-小时；另有 Apache Arrow 流式结果 API 与 ADBC 驱动、本地 DuckDB 直连 Athena 的开源扩展、Apache Iceberg v3 表支持。同一场演讲还发布：AWS Greenlight 预览，以模型外的自动推理强制执行企业自定规则；Amazon Bedrock Gateway 门控预览与智能路由，按用户、组或角色设消费上限、按任务复杂度选模型；Amazon Ergo 开放权重模型（1.1T 总参数、55B 激活参数，Bedrock 全球路由 1 美元/百万输入 token、3 美元/百万输出 token）。一点提醒：Athena 的 Arrow 流式 API 只在 Athena 管理查询结果时可用，工作组把结果写进自有 S3 存储桶时须改用分页 API，托管结果 24 小时后删除。
- [About Amazon：Athena 换上 DuckDB（12/1）](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries)
- [About Amazon：re:Invent 新闻简报（12/1）](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)
- [AWS 公告：Athena 由 DuckDB 驱动（12/1）](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)
- [nl2sql.ai：Athena Arrow API 的结果存储条件（12/2）](https://nl2sql.ai/news/athena-duckdb-arrow-stream-managed-results)

### 2. Snowflake 与微软 Ignite 合作：Cortex Agents 进 Copilot，CoCo 进 Excel 与 VS Code（Snowflake 博客 12/1）

Snowflake 与微软在 Microsoft Ignite 2026 上宣布一揽子集成，核心是把受治理的 Snowflake 数据与 Cortex Agents 放进用户已在用的微软工具。新的 Microsoft 365 Copilot 联邦连接器正式可用，覆盖 Snowflake 可部署的全部商业区域：用户在 Teams 或 Microsoft 365 Copilot 内用自然语言提问，经 MCP 调用 Snowflake Cortex Agents，答案同时取自结构化与非结构化数据。面向开发者的 Microsoft Foundry 可经 Snowflake MCP Server 集成 Cortex Agents，每次请求沿用客户已配置的 Snowflake 权限。Snowflake CoCo for Excel 进入公开预览，把数据团队的编码代理放进工作簿内的聊天窗格，连通实时受治理数据，用自然语言或 SQL 生成原生公式、图表与透视表；CoCo 在 VS Code 中正式可用，配官方扩展可解释 SQL、调试修复并交付方案。Cortex AI Gateway 成为连接代理可用外部工具的单一受治理入口，Microsoft Work IQ 现已接入：代理可取 Outlook、SharePoint、OneDrive 与 Teams 的上下文，每次请求适用 Microsoft 365 权限、经 Microsoft Entra ID 登录。底层另有两项互操作：Snowflake 与 Microsoft OneLake 经 Apache Iceberg 支持双向互操作，同一份数据可供两边使用；Snowflake 在微软 Azure 东亚（香港）区域正式可用；多方私有报价与转售报价已在 Microsoft Marketplace 上线。
- [Snowflake 博客（12/1）](https://www.snowflake.com/en/blog/snowflake-microsoft-ignite-2026-recap/)

### 3. AWS Glue 数据目录语义搜索正式可用，可同步 Snowflake 与 Databricks 元数据（AWS 11/29）

AWS 11 月 29 日把 Glue 数据目录的语义搜索、一键元数据摄入与业务上下文 API 列为正式可用，覆盖 32 个商业区域，并新增与 Snowflake Horizon Catalog、Databricks Unity Catalog 的集成。目录可自行收集账户内元数据、附加业务含义、按含义而非关键词回答搜索；一键摄入覆盖 16 类来源，包括 S3、Glue、Redshift、RDS、Aurora、DynamoDB 与 SageMaker AI。Snowflake 与 Databricks 的集成按用户设定的计划把对方目录的表、机器学习模型、语义视图等对象及描述、标签与负责人复制进 Glue，不是实时直通。Glue 6.1 同日正式可用，每次表写入向目录发送 OpenLineage 事件。给代理团队的一点提醒：现有 `GetTable` 等表操作不返回业务上下文，须调用 `GetAsset`；MCP 兼容的 AI 代理可发现目录资产、取回业务上下文并加载参考链接（如代理技能与示例查询）。
- [beri.net 报道（12/2）](https://www.beri.net/article/aws-glue-data-catalog-semantic-search-ga-snowflake-horizon-databricks-unity-catalog-federation-cross-catalog-lineage-agent-context-pricing)

### 4. AWS Quick 两则：主动式预览须批准才发送，团队预算只跟踪超额不拦截（nl2sql.ai 12/2）

AWS Quick 的主动式能力进入私有预览：Quick 可留意仪表板、文档、会议、邮件与聊天中的变化，无需提示就刷新分析或起草回复，但用户仍须审核批准后才会发送；接入限选定的 AWS Quick 企业客户，由组织管理员凭 AWS 账户 ID 提交申请，AWS 在 re:Invent 后分批准入，提交申请不保证获准。Quick 另有团队预算预览：可按人设阈值或共用一个团队阈值，跟踪超出订阅所含小时的代理小时消耗，订阅费本身不计入；超阈值只发提醒、不停用 Quick，提醒须另配目的地（邮件每日 09:00 UTC 汇总、SNS 主题实时推送）；按身份统计支出仅在美东 1 区支持，且须配好 IAM Identity Center、用户级归因与可信身份传播，否则经共享应用角色产生的支出不会计入个人预算。12 月 1 日的上线还把 Quick 接入 AWS Context：Quick 对话可查询共享业务上下文，但某一已连来源是否返回结果，取决于 AWS Context 查询它时用的凭据。
- [nl2sql.ai：Quick 主动式预览（12/2）](https://nl2sql.ai/news/aws-quick-proactive-preview-enterprise-enrollment-send-approval)
- [nl2sql.ai：Quick 团队预算（12/2）](https://nl2sql.ai/news/aws-quick-ai-budgets-team-overages-alerts)
- [nl2sql.ai：Quick 接入 AWS Context（12/1）](https://nl2sql.ai/news/aws-quick-context-attach-source-credential-boundary)

### 5. BigQuery Drive 预览：SQL 可直传 Drive 文件给 AI 函数，但只读第一个 Sheet 标签页（Google 12/1 发布说明，nl2sql.ai 12/2）

Google 12 月 1 日 BigQuery 发布说明宣布一项需列入白名单的预览：SQL 查询可发现 Google Drive 文件并经 `ObjectRef` 直接传给 BigQuery 的生成式 AI 函数，入口为 `OBJ.MAKE_REF`（已知文件 URL）与 `OBJ.LIST`（发现）。两个边界值得注意：Drive 只支持直接访问，BigQuery 按运行查询的调用方身份读文件，共享 BigQuery 连接不能代为授权，调用方至少须有查看权限；Google Sheet 只导出第一个标签页，Docs 导出为 Markdown、Slides 导出为纯文本、Sheets 导出为 CSV，单文件导出上限 7 MiB。文件夹列表不递归、每文件夹上限 10,000 个文件，通配符会被静默忽略，须用 SQL `WHERE` 过滤。
- [nl2sql.ai 报道（12/2）](https://nl2sql.ai/news/bigquery-drive-objectref-preview-caller-credentials-first-sheet-tab)

### 6. AWS 代理治理三则：IAM 区分同一角色下的代理，Agent Registry 清单正式可用（nl2sql.ai 12/1–12/2）

AWS 代理与工作负载身份进入预览：两个分析代理可共用同一个 IAM 角色，仍在 CloudTrail 里显示为不同调用方。做法是计算服务对工作负载事实作证明后，AWS Security Token Service 在角色会话上附加身份，角色本身不变；预览支持 Amazon EKS、Bedrock AgentCore Runtime 与 AgentCore Gateway。CloudTrail 的 `AssumeRole` 记录以 `userIdentity.onBehalfOf` 标出工作负载，资源策略可用 `aws:OriginIdentity/Subject` 与 Issuer 区分调用方。但边界有二：一次角色会话只能带工作负载身份或可信身份传播其一，不能同时带，工作负载身份本身不说明是哪位分析员提的问题；加身份也不等于发数据库授权，仓库表权限须另行授予。AWS Agent Registry 的代理清单视图同时正式可用，覆盖 Quick、EKS 与 AWS DevOps Agent，但新增的隔离（quarantine）控制只针对 AgentCore Runtime：它结束运行中的会话并阻止新会话，直至代理恢复。AWS Continuum 的预览新增对 MCP 服务器、代理技能与开源包的预安装检查，在开发者或代理安装前拦截恶意项，覆盖美东 1 区、美西 2 区与欧洲法兰克福；按每次决策计价，每次包评估 0.0004 美元，未单独列出 MCP 服务器费率，新客户有 30 天免费试用。
- [nl2sql.ai：IAM 工作负载身份（12/2）](https://nl2sql.ai/news/aws-iam-workload-identity-shared-analytics-role-cloudtrail)
- [nl2sql.ai：Agent Registry 清单（12/1）](https://nl2sql.ai/news/aws-agent-registry-quick-inventory-runtime-quarantine)
- [nl2sql.ai：Continuum 预安装检查（12/2）](https://nl2sql.ai/news/aws-continuum-mcp-install-blocking-preview-package-billing)

### 7. Snowflake DCM 预览：三种集成可写入项目定义，但建不了存储桶授权（Snowflake 12/1 预览，nl2sql.ai 12/2）

Snowflake 12 月 1 日公开预览允许把 API、外部访问与存储三种集成写进 DCM（Declarative Configuration Management）项目定义文件，并为三类集成新增独立的 `CREATE OR ALTER` 语句。项目能部署 Snowflake 一侧的集成，但存储位置的授权仍须云管理员另行授予：存储集成持有 Snowflake 访问外部存储的身份并限定 stage 可引用的位置，把路径加入允许列表不等于授权；S3 上集成用的外部 ID 须与 IAM 角色信任策略中的一致。部署成功与存储操作成功是两次检查，`SYSTEM$VALIDATE_STORAGE_INTEGRATION` 可按选定操作验证读、列出或全部（含写与删，非只读检查）。预览期的另一点提醒：Snowflake 不保证 `plan_result.json` 或 `deploy_result.json` 包含预览对象的完整变更集，格式也可能变化。
- [nl2sql.ai 报道（12/2）](https://nl2sql.ai/news/snowflake-dcm-storage-integration-cloud-permissions)

### 8. Redshift Serverless express 发布：Data API 无需工作组，但须先按区域激活（AWS 12/1，nl2sql.ai 12/2）

Amazon Redshift Serverless express 12 月 1 日发布，给应用与分析代理一个服务管理的区域级 SQL 端点，独立于现有集群或 Serverless 工作组。管理员须先按 AWS 账户与区域激活一次，Data API 调用本身不会激活，未激活时返回 `ValidationException`。不指定工作组与集群的请求进入 express，也可显式指定 `express-default`；只接受 IAM 认证，不接受 Secrets Manager ARN 或数据库用户名；数据库默认 `dev`。AWS 称首次请求到可运行 SQL 的中位时间约 2 秒——该数字基于 2026 年 11 月 32 个区域 2,727 个新建 express 实例，区域中位在 1.35 至 2.13 秒之间，度量的是计算就绪、不是语句执行完成。提交 SQL 与读取底层数据的权限仍分开：S3 数据与 S3 Tables 在 Glue 数据目录注册，Redshift 托管存储经 Redshift 联合权限授权。
- [nl2sql.ai 报道（12/2）](https://nl2sql.ai/news/redshift-serverless-express-data-api-regional-activation)

## 新闻网站

### 9. 独立实测：Athena 的 DuckDB 预览 45 条语句中 23 条失败，5 条静默返回不同结果（dataa.dev 12/2）

AWS 官方数据之外，dataa.dev 12 月 2 日在欧洲爱尔兰区域实测了 Athena 的 DuckDB 预览：45 条按引擎 v3 写法写的语句逐条在两个引擎上跑，23 条在 DuckDB 上失败，另有 5 条两边都跑通但返回不同答案且无报错；13 条计时查询中，2 亿行数据上引擎 v3 在 11 条上更快。失败主因是方言差异：DuckDB 不提供 Athena 用户常用的 Trino 函数库，`->` 箭头被拒并提示改用 lambda 写法；静默差异包括整数相除在 v3 得整数、在 DuckDB 得小数。实测还记录了预览限制：不支持 Lake Formation 注册的 S3 位置、跨账户目录与联邦目录，不支持分区投影，ORC、Delta Lake、Hudi 等格式受限；文档称 `MERGE INTO` 不支持，但作者对 Iceberg 表的 `MERGE` 两边都被接受。一次独立运行的结果，不代表官方性能数据。
- [dataa.dev 实测（12/2）](https://www.dataa.dev/2026/12/01/athena-duckdb-vs-engine-version-3-same-queries-two-engines/)

### 10. BenchSaaS V1.0：165 起数据库写入失败全部通过了纯文本评测（Hugging Face 论坛 12/1）

BenchSaaS V1.0 12 月 1 日发布于 Hugging Face 论坛，针对在真实企业数据库上跑的代理：40 张表、18,014 条记录的 ERP/CRM 库，写任务之间做数据库回滚。10 个模型 × 3 档推理力度共 30 个配置、100 个任务、8,850 次有效运行（每任务上限 31 轮/30 次工具调用），总体解决率 90.25%。评测设两道 sequential 门：第一道只看模型最终回复是否匹配答案，第二道对照运行后冻结的数据库快照核对结果一致性；165 起第二道失败全部已通过第一道——58 起必填字段为空或关系断裂、47 起值或编码写错、33 起回复与数据库行矛盾、27 起空数组或时间戳。推理力度并非越高越好：GPT-6-Luna、GLM-5.3、Kimi K3.1 Pro 随力度上升而上升，但 Gemini 3.8 Flash、DeepSeek V4 Pro、Qwen 3.8 Max、Claude Sonnet 5.5、MiniMax M3.1 Flash 均在中低档见顶。单次运行成本跨度 134 倍（0.0241 至 3.2358 元人民币），GPT-6-Luna Mid 以 0.0302 元/次跑出 90.97%。30 配置交互榜单与 51 页英文方法学报告已公开。
- [Hugging Face 论坛（12/1）](https://discuss.huggingface.co/t/benchsaas-v1-0-why-100-of-our-165-agent-database-failures-passed-text-only-evals-8-850-live-erp-crm-runs-across-30-llm-configs/192942)

### 11. SQL 答案评委审计：只给 schema 不给 dbt 文档，59 条正确答案被误判（nl2sql.ai 12/1）

nl2sql.ai 12 月 1 日的评测审计显示，LLM 评委查 text-to-SQL 答案时，给不给业务定义会大幅改变误判数。在一个合成 PostgreSQL 仓库、50 个问题上，同一 Haiku 评委拿到 dbt 文档时，368 条代理给出的不同正确答案一条未误判；只给表名、列名与类型时，误判 59 条（“错”与“不确定”都计为误判，因两者都会把答案送审）。漏检也有差距：7 起真实观测到的错误中，有文档时 7 起全被抓住，无文档时只抓住 4 起；作者注入的 87 起错误中两种配置都抓住 86 起。误判率不等于错误率：后一半流量中，仅 schema 的评委误判 19.8%，而实测错误率 2.7%，按另一半流量标定的灵敏度与特异度调整后估计为 7.2%，仍高于实测值。作者提醒：这是一份单仓库的工作样本、非部署或独立复现，评委只看前 15 行结果；上线监控前应按实际会给的业务定义标定评委，并把观测错误的误判与漏检与注入的校准用例分开报告。
- [nl2sql.ai 报道（12/1）](https://nl2sql.ai/news/llm-judge-audit-dbt-docs-schema-only-false-alarms)

## 论文 / arXiv

### 12. 从企业管线代码蒸馏 schema 血缘，text-to-SQL 准确率从 27.4% 升至 75.0%（arXiv:2612.00941，12/1 提交）

From Enterprise Pipelines to Agent Context: Distilling Compact Models for Schema Lineage（作者 Yi-Wei Chen、Jiaqi Yin、Meng-Lung Lee、Xiya Liu，12 月 1 日提交、12 月 2 日公告）针对企业数据管线把业务知识编码在多语言脚本里、编码与数据代理难以还原派生列的长程依赖、变换与聚合的问题，提出把生产管线代码转成面向目标的 schema 血缘的紧凑模型框架：GPT-4.1 把专家标注转成推理轨迹与结构化答案，蒸馏出可本地部署的任务专用小模型。把血缘交给 text-to-SQL 代理后，依赖血缘的问题执行准确率从只给匹配元数据、无血缘的 27.4% 升至 75.0%。论文 11 页，已被 NeurIPS 2026 第二届企业任务 Agentic AI 基准与应用研讨会（AABA4ET）接收，项目页已公开。
- [arXiv:2612.00941](https://arxiv.org/abs/2612.00941)

### 13. DecideSQL：把自然语言谓词当概率关系，在 DuckDB 上做语义查询（arXiv:2612.00962，12/1 提交）

DecideSQL: Probabilistic Semantic Query Processing with Decision Models（作者 Oktie Hassanzadeh、Long Vu、Dharmashankar Subramanian，12 月 1 日提交、12 月 2 日公告）针对语义查询引擎逐行调大模型判断文本含义的做法，提出以决策模型替代生成：小模型只返回“是”的概率而不生成文本，概率数据库的查询机制处理这些概率。DecideSQL 是建在 DuckDB 上的语义查询引擎，把自然语言谓词当作概率关系，其概率由模型按需提供；决策库按决策器、问题与文本键入每个决策，存过的决策不再重复请求；Explain 在调用任何模型前先数清查询需要的决策数；校准映射把模型分数转成参考标准判“是”的概率，参考标准可以是数据自带标签或文本本身。一条 SQL 同时给出答案与参考标准的答案。DecideSQL 是开源 Python 包、带 Web 界面；实验研究中，库内查询在笔记本电脑上数十毫秒内返回，Explain 对每个带概率答案的查询都准确预测了所需决策数。
- [arXiv:2612.00962](https://arxiv.org/abs/2612.00962)

## 社交媒体

X、Instagram、Facebook、LinkedIn、Reddit 当日无数据代理直接相关的新内容。BIRD 榜单方面：OriginOne 12 月 2 日提交 Lumen-P v2.6，在 BIRD Mini-Dev 10 月 28 日开发集的 SQLite 部分报 90.60%（453/500），提交时拉取请求仍开放未合并、实时榜单未见该行，且未提供 MySQL、PostgreSQL 与总分，不是新的总排名；该分比实时榜单的 Claude Opus 5.5 基线（90.00%）高 0.60 个百分点，比 Opus 5.5 执行引导修复管线（93.40%）低 2.80 个百分点。KORD 11 月 30 日提交的 BIRD Mini-Dev 89.60% 截至发稿仍在审核中，未见上榜消息，已发布榜首仍为 89.13%。

本期检索范围内，OpenAI、Anthropic、Databricks、ThoughtSpot、Hex、Tableau/Salesforce、Sigma、Omni、Wren AI、DB-GPT、Chat2DB、Vanna、DocETL、Apache Gravitino 及阿里云、火山引擎、腾讯云、百度智能云、华为云、京东云、网易智企、帆软、思迈特、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技 12 月 1 日至 12 月 2 日无数据代理相关新发布；arXiv cs.DB 12 月 2 日批次除上述两篇外未见其他与主题直接相关的论文；Hugging Face Papers 12 月 2 日榜单未见直接相关新论文；36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ、DataTalks.Club 当日无数据代理直接相关的新内容。

## 今日回顾

AWS 12 月 1 日在 re:Invent 主题演讲中把 AWS Context 列为正式可用、Athena 换上 DuckDB 引擎进入预览，DuckDB SQL 成为 AWS 分析的通用方言，并发布 Greenlight 预览、Bedrock Gateway 与开源权重模型 Ergo；独立实测显示 Athena 的 DuckDB 预览在 45 条语句中 23 条失败，Arrow 流式 API 只在 Athena 管理结果时可用。Snowflake 与微软在 Ignite 上把 Cortex Agents 接入 Microsoft 365 Copilot、把 CoCo 接入 Excel 与 VS Code，Snowflake DCM 预览可把集成写入项目定义；AWS Glue 数据目录语义搜索正式可用，可同步 Snowflake 与 Databricks 元数据；AWS Quick 主动式预览与团队预算预览上线，BigQuery Drive 预览只读第一个 Sheet 标签页，Redshift Serverless express 可无工作组调用 Data API。评测方面，BenchSaaS 显示 165 起数据库写入失败全部通过纯文本评测，只给 schema 的 LLM 评委误判 59 条正确答案。arXiv 上，企业管线代码蒸馏出的 schema 血缘把 text-to-SQL 准确率从 27.4% 提到 75.0%，DecideSQL 在 DuckDB 上以决策模型做语义查询；BIRD Mini-Dev 迎来 OriginOne 90.60% 的 SQLite 单方言提交，尚未上榜。
