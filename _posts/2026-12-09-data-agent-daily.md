---
layout: post
title: "Data Agent Daily — 2026-12-09"
author: dad
date: 2026-12-09
image: "assets/images/covers/2026-12-09.svg"
description: "腾讯 SiriusAI-SQL 12 月 9 日向 BIRD 提交 83.62% 的测试执行准确率，比已发布榜首 AskData 的 83.40% 高 0.22 个百分点，但该 PR 尚未合并、榜单未变。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- 腾讯 SiriusAI-SQL 12 月 9 日向 BIRD 提交 83.62% 的测试执行准确率，比已发布榜首 AskData 的 83.40% 高 0.22 个百分点，但该 PR 尚未合并、榜单未变。
- Apache Gravitino 2.0.0（12 月 7 日）：新增完整业务语义层，治理改为标签加行列级权限，Lance 数据集纳入同一访问控制；MCP Gateway 0.1.0 于 12 月 1 日首发。
- OpenAI、NVIDIA、微软与 Notion 12 月 7 日联合发布 Interoperable Context 公开信：成立智能体上下文互通工作组，基于 MCP、AGENTS.md、Agent Skills 与 Agent Plugins；对话历史与记忆不在承诺范围内。
- ZS Associates 用 AWS DevOps Agent 自定义技能诊断 Airflow 故障（AWS 博客 12 月 7 日）：工程师估算根因分析耗时从 2 小时降至 90 分钟，两个月测试期间工程师仍逐条核对证据。
- E.ON Italia 用 Databricks Genie（Databricks 案例 12 月 8 日）：报告从 2–4 周缩短到几分钟，90 多个数据流每 15 分钟刷新，Genie 用户从 25 人增至 62 人。
- Verana Health 的 Agent Claire（Databricks 博客 12 月 7 日）：6 周建成临床数据 agent，此前需 6 个月；称回答准确率 97%，未披露度量方法；复杂问题从 5 个工作日缩短到最快 1 小时。
- 微软 Fabric 12 月 8 日公告：工作区出站访问保护扩展到 Graph 与 Real-Time Intelligence（称已 GA），但发布索引仍把 Real-Time Intelligence 标为预览。
- Oracle 12 月更新 Select AI 护栏与 MCP 服务器登录：RUNSQL 只检查提示词与生成的 SQL、不检查返回行；MCP 服务器支持 Entra ID、Okta 等外部登录，但工具权限仍由映射的数据库用户决定。
- Databricks Genie 查询成本归因进入 beta（12 月 9 日）：system.billing.attributed_cost 可按 genie_space_id 分组估算各空间的活跃算力，缓存命中无记录、闲置时间不计入。
- ThoughtSpot 27.1.0.cl 预览（12 月 8 日）：Spotter 3 的 Ontology 导入导出进入界面，26.8 记忆 API 标记弃用；该版本 GA 定于 12 月 21 日。
- AWS Continuum 智能体发现预览（12 月 1 日上线，12 月 8 日报道）：跨 AWS、Azure、Google Cloud 扫描未注册智能体；到 Agent Registry 的交接目前只写了 EKS。
- Simon Willison 12 月 9 日发布 Datasette alpha 新功能：表筛选表单带外键自动补全、受限 API 令牌界面、网页创建受信任存储查询、拖放导入 CSV/TSV/JSON；12 月 8 日 Advent 第 8 天讲 JSON API；同日介绍 dbshare.town。
- 阿里巴巴 NLP 对话式 text-to-SQL 模型上架华为 Modelers.cn（12 月 9 日）：多轮对话转 SQL，目标硬件为 Ascend；模型卡无基准、无用法示例，许可证只写 "other"。
- Snowflake 10.44 改变定时数据检查默认授权（12 月 9 日）：账号角色默认继承 EXECUTE DATA METRIC FUNCTION，schema 拥有者自动满足管理权限。
- 单个 agent 为三引擎写 SQL，在 BIRD Mini-Dev 报 92.60%（12 月 8 日提交，12 月 9 日报道）：SQLite 94.20%、MySQL 90.00%、PostgreSQL 93.60%，仍为开放提交。
- SDIP 修订 BIRD Mini-Dev PostgreSQL 提交至 78.60%（12 月 9 日更新）：两轮新跑 79.00% 与 78.20% 的均值。
- Agentic Parsing：像人一样读 CSV（arXiv:2612.13274，12 月 9 日批次）：CSVStorm 基准 68 个文件，混合解析器 84.1% 完整重建，CleverCSV 为 55.1%，已被 CIDR 2027 录用。
- NL2FullStack（arXiv:2612.11756，12 月 9 日批次）：89 项任务上，Claude Opus 4.8 通过率 67.6%，DeepSeek V4 Pro 为 33.5%。
- LLM 记忆在源撤回后（arXiv:2612.12564，12 月 9 日批次）：GPT-5.6 Sol 改写后目标保留 36/43，Claude Haiku 为 10/43。
- Agentic Schema Linking with Graph-RAG（12 月 9 日预印本）：OCG-32 上 agent 达 85.6%，与全 schema 基线 85.3% 相当，只用 37% 的 token。
- EvoUSR（arXiv:2612.13269，cs.IR 12 月 9 日批次）：推荐系统用户模拟，专家教师在 UserMirrorer-eval 上达 49.41%，高于无规则教师的 47.54%。
- The Silent Failures in Agentic Data Science v2（arXiv:2610.14115v2，12 月 8 日修订）：220 个数据科学任务上，49.9% 的 agent 生成管线至少含一处静默失败，94.6% 含失败或不良实践。

## 公司发布 / 官方博客

### 1. Apache Gravitino 2.0.0：从元数据目录转向语义与治理层（12 月 7 日发布）

Apache Gravitino 2.0.0 于 12 月 7 日发布，发布说明称这是项目历史上最大的一次跨越：自 1.3.0 以来有 1,300 多个提交、86 位贡献者。2.0.0 把 Gravitino 从统一元数据目录变成人和 AI agent 共用的语义与治理基础：新增完整的业务语义层，包括域、业务术语表、知识库文章、语义模型与本体（Ontology）；治理改为围绕标签重建，带行列级访问控制；Lance 数据集纳入与湖仓其余部分相同的访问控制；表维护变成常驻服务；新增 secrets、KMS、Iceberg V3，以及最新版 Spark、Flink 与 Trino。语义模型支持 Apache Ossie 规范的导入导出，agent 按调用者身份运行、引用模型版本。Gravitino MCP Gateway 的首个版本 0.1.0 已于 12 月 1 日发布，让 AI 助手与 agent 通过 MCP 访问组织的数据与工具。
- [PyPI apache-gravitino 2.0.0](https://pypi.org/project/apache-gravitino/2.0.0/)
- [GitHub apache/gravitino](https://github.com/apache/gravitino)

### 2. OpenAI、NVIDIA、微软与 Notion 联合发布 Interoperable Context 公开信：智能体上下文互通工作组（12 月 7 日）

OpenAI、NVIDIA、微软与 Notion 12 月 7 日联合发布公开信，成立 Interoperable Context 工作组，推动不同厂商的 AI agent 之间共享上下文。公开信称，可互通的上下文包括知识库、插件、技能、指令与文档，让用户换 agent 时不必为每个新工具重建这些内容；对话历史、记忆、个性化与厂商专有模型信息不在承诺范围内，平台可以继续把它们留在内部。工作组不从零起步：公开信点名以 Anthropic 的 MCP、AGENTS.md、Agent Skills 与 Agent Plugins 为基础，在已有标准处采用并扩展、在没有标准处共同制定。公开信未给出新的技术规范、时间表或管理机构，只设了一个网站 interoperable-context.org，并邀请其他公司发邮件加入。微软 Copilot、Agent 与平台业务负责人 Charles Lamanna 与 Notion 联合创始人 Ivan Zhao 当日在 X 上表态，称客户应拥有并控制驱动 agent 的数据。
- [PYMNTS 报道（12/7）](https://www.pymnts.com/news/artificial-intelligence/2026/tech-giants-team-up-to-make-ai-data-portable/)
- [BraveNewCoin 报道（12/8）](https://bravenewcoin.com/insights/nvidia-openai-and-microsoft-join-forces-to-connect-ai-agents)

### 3. ZS Associates 用 AWS DevOps Agent 自定义技能诊断 Airflow 故障：根因分析从 2 小时到 90 分钟（AWS 博客 12/7，nl2sql.ai 12/9）

ZS Associates 在 AWS DevOps Agent 中用自定义技能诊断 Amazon MWAA（Apache Airflow 托管服务）故障。据 AWS 12 月 7 日的博客文章，该团队估算，两个月测试期间工程师分析一次 MWAA 事故根因的时间从平均约 2 小时降到 90 分钟，降幅约 25%；这是工程师时间的估算，不是服务恢复时间，也未披露事故样本量。技能把团队的排查步骤与服务阈值写进 Markdown 文件 SKILL.md，agent 按技能选信号：通过只读角色读 CloudWatch 指标、EMR 与 MWAA API 及 S3 日志，返回拟议原因、支撑证据与分级整改建议；工程师在采取行动前仍核对证据。调查可由值班工程师提问发起，也可由 CloudWatch 告警经 EventBridge 路由自动触发。文章称该技能在 Airflow 2.7.2 与 2.8.1 环境中使用，未在 Airflow 3 上验证。
- [AWS Big Data 博客原文（12/7）](https://aws.amazon.com/blogs/big-data/reduce-amazon-emr-and-amazon-mwaa-debugging-time-with-custom-agent-skills/)
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/zs-associates-aws-devops-agent-airflow-root-cause-analysis)

### 4. E.ON Italia 用 Databricks Genie：报告从 2–4 周缩短到几分钟（Databricks 案例 12/8）

E.ON Italia 在 Azure Databricks 上建了治理型 AI Data Hub，向业务分析、交易与数据科学团队部署 Genie。据 Databricks 12 月 8 日的案例，报告从原来 2–4 周缩短到几分钟；90 多个数据流每 15 分钟刷新一次；Genie 用户从最初 25 人增至 62 人，CFO、CCO 与 COO 都在使用，传统 BI 报告基本不再使用；Genie Code 让能源交易与客户价值管理的数据科学开发效率提升 80% 以上。目前约 20 个项目已上线，10 多个在开发，20 个在规划中；公司计划让 50% 的 Databricks 用户用上 Genie。Genie One 支持用意大利语、德语或英语提问并得到一致答案，Unity Catalog 治理查询并存放 Genie Ontology 使用的业务含义。
- [Welcome.AI 转述（Databricks 案例 12/8）](https://www.welcome.ai/content/eon-italia-cuts-reporting-delays-with-15-minute-data-refreshes)

### 5. Verana Health 的 Agent Claire：临床数据 agent 6 周建成，复杂问题从 5 个工作日到最快 1 小时（Databricks 博客 12/7）

Verana Health 在 Databricks Genie Agents 上建了 Agent Claire for Life Sciences，让生命科学团队用自然语言探索临床真实世界数据。据 Databricks 12 月 7 日的博客，Verana 用 6 周建成一系列生命科学 agent，此前需 6 个月；Agent Mode 先生成一份可核查的研究计划，再跑多个查询、返回带表格、可视化与引用的结构化报告；答案附带生成的 SQL 与对话历史。案例称 Agent Claire 在肿瘤、眼科与泌尿科的复杂纵向电子健康记录数据集上达到 97% 的回答准确率，但未给出题目数量、评分标准或分科 breakdown；业务用户原来等定制 SQL 开发与看板要 5 个工作日的复杂问题，现在最快 1 小时得到答案；改用全托管 Genie Agents 后 agent 维护成本最多降低 75%。部署上，Verana 用 Declarative Automation Bundles 把 agent 定义当代码做版本控制，经开发、 staging、生产三级推广；agent 级权限由 bundle 管，底层数据访问由 Unity Catalog 管。
- [Databricks 博客原文（12/7）](https://www.databricks.com/blog/how-verana-health-accelerated-clinical-research-and-patient-treatments-databricks-genie)
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/verana-health-agent-claire-genie-clinical-exploration)

### 6. 微软 Fabric 12 月 8 日公告：出站访问保护扩展到 Graph 与 Real-Time Intelligence，但发布索引仍标预览（12/8）

微软 12 月 8 日的 Fabric Updates 公告称，工作区出站访问保护（OAP）已扩展到更多工作负载：Fabric Graph 与 Real-Time Intelligence 的出站访问保护为 GA；Real-Time Intelligence 一侧覆盖 Eventhouse、KQL Queryset、Activator、实时看板与 Fabric Maps。但微软的 What's New 发布索引仍把 Real-Time Intelligence 与 Fabric Maps 的出站保护标为预览，公告与索引说法不一致，部署前应按具体条目核对状态。Graph 的出站连接默认被拦截，工作区管理员按云源或网关连接策略批准受支持的连接；托管私有端点不受 Graph 支持，镜像数据库仍在被拦截的出站连接之列。Snowflake 数据库条目与四类镜像目录（AWS Glue、Azure Monitor、Dremio、Google Lakehouse runtime）的出站规则为预览；镜像目录只能按连接类型整体放行或拦截，不能放行单个端点。
- [Microsoft Fabric 社区公告原文（12/8）](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/strengthening-security-in-microsoft-fabric-outbound-access-protection-expands-to/5454801)
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/fabric-outbound-protection-graph-realtime-snowflake-preview)

### 7. Oracle 12 月两项更新：Select AI 护栏只检查生成的 SQL；MCP 服务器支持外部登录（nl2sql.ai 12/9）

Oracle 在 12 月的 Autonomous AI Database 更新中给 Select AI 加了护栏：管理员可给 Select AI 配置文件挂一个 AWS Bedrock 或 OCI Generative AI 策略。但护栏看到的数据取决于查询路径：普通 RUNSQL 只检查提示词与模型生成的 SQL，不检查数据库返回的行；NARRATE 还会在把结果发给模型叙述前评估查询结果。两种模式中，Enforce（默认）在提供方建议拦截时停止处理，Detect 只记录决定、放行原始内容；RAG 的 RUNSQL、SHOWSQL 与 EXPLAINSQL 只评估提示词，不评估返回的检索结果。同一批更新里，Oracle 自治数据库内置的 MCP 服务器开始支持外部身份提供商登录，文档列出 OCI IAM、Microsoft Entra ID、Google Cloud Platform、AWS Cognito 与 Okta；登录成功不等于获得工具权限，能用哪些工具仍由映射到该外部身份的 Oracle 全局数据库用户与 schema 决定，Entra ID 应用角色可作为多人共享同一映射的例子。
- [nl2sql.ai：Select AI 护栏（12/9）](https://nl2sql.ai/news/oracle-select-ai-guardrails-runsql-narrate-result-rows)
- [nl2sql.ai：MCP 服务器外部登录（12/9）](https://nl2sql.ai/news/oracle-autonomous-mcp-external-sign-in-global-user-tool-access)

### 8. Databricks Genie 查询成本归因进入 beta：能按空间分算力，闲置时间不计入（nl2sql.ai 12/9）

Databricks 把 `system.billing.attributed_cost` 放入 beta，让团队估算共享 SQL 仓库的算力有多少归于单条语句。按 `genie_space_id` 分组后，可比较各 Genie 空间的活跃仓库用量，而不必把整张仓库账单算到某一个团队头上。表里每行报告估算的活跃 DBU、对应的目录价金额，以及语句 ID 与执行人等元数据；走结果缓存、未消耗仓库算力的查询没有行，价格列不含折扣与承诺用量；记录通常在 24 小时内可用。Databricks 不是逐查询计量，而是按任务执行时间把重叠查询的计费仓库用量分摊，且单条查询的分摊上限为一台集群在该查询期间的用量；同一条语句在不同时段可能得到不同估算。闲置时间（仓库就绪但无查询运行）不分配给任何查询，Databricks 的全额分摊示例是按各团队活跃用量比例分整张账单。
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/databricks-genie-attributed-cost-active-warehouse-dbus)

### 9. ThoughtSpot 27.1.0.cl 预览：Spotter 共享记忆迁移进入界面，26.8 记忆 API 标记弃用（nl2sql.ai 12/8）

ThoughtSpot 称下一版 Cloud 27.1.0.cl 将让团队在产品界面中移动 Spotter 使用的共享业务知识（Ontology），在数据模型、Org 与集群之间导入导出；该功能只在用 Spotter 3 的集群上启用。同一预览还称 26.8 的记忆导出与导入 API 已弃用、记忆 TML 导出导入已移除，但未给出旧 API 的退役日期，也未说明新导入是否保留旧的替换行为。ThoughtSpot 文档把该版本的 GA 日期列为 12 月 21 日，预览本身标为 2027 年 1 月。同一预览还称 Spotter 将推荐 Liveboard 作为学习来源、每周审阅用户对话以改进模型与 Ontology，建议附证据与置信度、可接受或拒绝，另有可选的高置信度自动批准设置。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/thoughtspot-spotter-3-ontology-migration-preview)

### 10. AWS Continuum 智能体发现预览：跨三朵云扫描未注册智能体，到 Registry 的交接只写了 EKS（12 月 1 日上线，nl2sql.ai 12/8）

AWS 12 月 1 日的 gated 预览 Continuum for agents 可在不要求开发者打标签、注册或改代码的情况下，发现运行在 AWS、Microsoft Azure 与 Google Cloud 上的 AI agent，并给出每个 agent 的身份、权限、模型与工具及支撑证据。但公告中写明的到 AWS Agent Registry 的交接只覆盖 EKS：Continuum 发布运行在 EKS 上的 agent 供负责人认领，未描述 Azure 或 Google Cloud 工作负载的同等交接。预览限四个区域：北弗吉尼亚、俄勒冈、法兰克福与爱尔兰。公告未给出检出率数字，也未按云拆分支持的工作负载类型；对自托管的 SQL 助手，应先核对它是否出现在预期位置、发现中的身份与权限是否与负责人意图一致，而不是用 Registry 里没有记录来证明没有东西在跑。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/aws-continuum-agent-discovery-eks-registry-handoff)

### 11. Simon Willison：Datasette alpha 新功能、Advent 第 8 天 JSON API、dbshare.town（12/8–9）

Simon Willison 12 月 9 日发布 Datasette 1.0 alpha 系列的一次较大功能更新：新的表筛选表单，带针对外键与常见值的自动补全搜索；改进的受限 API 令牌创建界面；拥有 `trust-query` 权限的用户现在可通过网页创建受信任存储查询，此前只能写静态配置文件；可把一个或多个 CSV/TSV/JSON 文件直接拖放到数据库页面开始导入，或把单个文件拖到表上插入更多数据；可配置 Datasette 允许来自指定域名列表的 CORS 请求。12 月 8 日的 Datasette Advent 第 8 天视频介绍 Datasette 1.0 alpha 的 JSON API，覆盖读写数据，写操作需要 API 密钥，视频演示了新的 API 密钥创建界面。同日 Willison 还介绍了 Alex Garcia 的 dbshare.town：基于 Bluesky 的 AT Protocol 发布 SQLite 数据库的平台，公开数据库直接存在用户的 PDS 上，私有数据库用 12 月 1 日进入公开 beta 的 Spaces 机制。
- [Simon Willison 首页原文（12/8–9）](https://simonwillison.net/)

## 新闻网站

### 12. 腾讯 SiriusAI-SQL 向 BIRD 提交 83.62%，PR 未合并、榜单未变（nl2sql.ai 12/9）

腾讯的 SiriusAI-SQL 在 12 月 9 日提交的 pull request（#276）中报告，在 BIRD 整体测试集 1,789 道题上取得 83.62% 的执行准确率，比已发布榜首 AskData 的 83.40% 高 0.22 个百分点，比 SiriusAI-SQL 自己已发布的 82.28% 高 1.34 个百分点。截至 12 月 9 日核查时，该 PR 仍开放未合并，BIRD 公开榜单仍显示 AskData 83.40% 领先、SiriusAI-SQL 82.28%；提交的只是主张，不是榜单变更。同一提交还报告 Soft F1 84.90 与 R-VES 77.65：R-VES 高于 SiriusAI-SQL 现有的 74.76，但低于 AskData 的 80.21 与 GrainSQL 的 84.10；若只看执行准确率，该检查点会领先已上榜系统，若看效率表则仍落后。提交只给汇总分数，未给与 AskData 逐题配对的结果。
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/siriusai-sql-bird-test-8362-checkpoint-one-pending)
- [BIRD 榜单](https://bird-bench.github.io/)

### 13. 阿里巴巴 NLP 对话式 text-to-SQL 模型上架华为 Modelers.cn：无基准、无用法示例（12/9）

华为 Modelers.cn 平台上架了 Alibaba-NLP 的 `nlp_star_conversational-text-to-sql` 模型，定位是让开发者与业务用户通过多轮自然语言对话查询关系数据库，由模型把对话上下文转成可执行 SQL。平台把它列为编程领域的 LLM，硬件目标为 Ascend，许可证只写 "other"。模型卡是一份空 stub：未写架构、精度、参数量与语言覆盖，无基准与评测结果，无推理方法与示例对话，也无 schema 链接说明。仓库可用 Modelers.cn 的 git 地址克隆检查。AICHINA.news 12 月 9 日的文章称，它值得在 Ascend 部署场景下考察，但现阶段应按试验候选对待、不能凭信任采用。
- [AICHINA.news 报道（12/9）](https://aichina.news/blog/new-on-modelers-cn-alibaba-nlps-conversational-text-to-sql-model-y6qvb1/)

### 14. Snowflake 10.44 改变定时数据检查默认授权：账号角色默认继承执行权限（nl2sql.ai 12/9）

Snowflake 10.44 发布说明写了两项定时数据质量检查的权限变化：账号角色将默认继承 `EXECUTE DATA METRIC FUNCTION`，schema 或数据库拥有者无需另行授权即可满足 `MANAGE DATA QUALITY`。Snowflake 原定 12 月 8 日完成推广，但通知仍显示待处理，可用性取决于账号。执行权限放在 `SNOWFLAKE.PUBLIC` 应用角色上，账号角色经账号级 PUBLIC 角色继承，数据库角色不继承、原生应用也不经 `SNOWFLAKE.APP_PUBLIC` 获得；选择退出参数只在 Snowflake 创建该授权前设置才有效。另一项变化只改管理权限、不改执行要求：添加或恢复 schema 级检查时，当前角色与 schema 拥有者都需要执行权限，后台评估检查 schema 拥有者。
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/snowflake-1044-data-metric-function-public-grant-schema-owner)

### 15. 单个 agent 为三引擎写 SQL，在 BIRD Mini-Dev 报 92.60%，仍为开放提交（nl2sql.ai 12/9）

Ashish Sinha 12 月 8 日的提交报告，一个 agent 在 2026 版 BIRD Mini-Dev 开发集上取得 92.60% 的严格执行准确率，比该榜单上可见的最高排名条目 KORD（Claude Opus 5.5）89.60% 高 3.00 个百分点。截至 12 月 9 日核查，该 PR 仍开放，新结果未上榜；它是开发集分数，不是 BIRD 保留测试集的结果，也不是官方榜单变更。公开的评估日志与预测文件覆盖每种方言 500 道题：SQLite 94.20%（471 题）、MySQL 90.00%（450 题）、PostgreSQL 93.60%（468 题），合计 1,389/1,500 次方言级评估；三个分数不是 1,500 道不同题目，也不是三次独立运行——agent 同时拿到三个引擎的 schema、为同一问题一起生成三条查询。提交报告称，跨引擎结果不一致的 6 道题各重试一次、每次都替换了首答，其中 1 道的答案变了，但未说明重试让多少道题变对。
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/bird-mini-dev-one-agent-three-dialects-9260-open-submission)

### 16. SDIP 修订 BIRD Mini-Dev PostgreSQL 提交至 78.60%：一次超时能移动分数（nl2sql.ai 12/9 更新）

北京 Freedo 的空间数据智能平台 SDIP 12 月 9 日修订了仍开放的 BIRD Mini-Dev PostgreSQL 提交：新分数 78.60% 是平台改动后两轮新生成跑分 79.00% 与 78.20% 的均值。原 12 月 8 日提交报 77.40%，而存档的评分器输出为 77.60%，相差 1 道题（388 对 387 个匹配）；团队报告称同一预测文件三次评分返回 77.60%、77.60% 与 77.40%，其中一题查询接近评分器 30 秒上限，团队取了较低值。预测文件含全部 500 个任务位置，其中 6 个只有数据库标识、没有 SQL，团队称源于 5 次拒绝与 1 次平台侧超时，全部计为错误。团队称 12 月 5 日至 8 日反复用这些题目调优，加入数据画像事实与防重复计数检查，未加逐题规则、未手工改预测；写 SQL 的模型为 Qwen4-Max，小步选择用 DeepSeek V4.1 Flash，生成流水线不公开。
- [nl2sql.ai 报道（12/9）](https://nl2sql.ai/news/sdip-bird-mini-dev-postgresql-timeout-score-audit)

## 论文 / arXiv

### 17. Agentic Parsing：像人一样读 CSV，混合解析器 84.1% 完整重建（arXiv:2612.13274，12 月 9 日批次）

CSV 解析通常先推断方言、识别表头再解码记录，但真实 CSV 文件常含元数据块、层级表头、schema 漂移与脚注，破坏这一抽象。该研究把 CSV 解析重新定义为语义重建任务，提出 CSVStorm 基准：68 个带真实错误的 CSV 文件加 1 个无污染对照文件，按人工核实的标准答案度量整表精确重建。三种 agent 式解析架构中，混合系统（方言推断加确定性解析，辅以针对性的 LLM 检查与验证）完整重建 84.1% 的基准文件，最强传统基线 CleverCSV 为 55.1%；端到端生成仍易截断、幻觉与意外改动。论文已被 CIDR 2027 录用，代码已公开。
- [arXiv:2612.13274](https://arxiv.org/abs/2612.13274)

### 18. NL2FullStack：从自然语言做数据建模与全栈应用生成，最高通过率 67.6%（arXiv:2612.11756，12 月 9 日批次）

编码 agent 已能按文字需求搭建带数据库的应用，但现有基准只评用户可见流程或与参考 schema 的相似度，不测业务逻辑与数据完整性。NL2FullStack 是面向自然语言数据建模与全栈应用生成的基准：agent 按业务简报与工程合同，搭建可在 PostgreSQL 上启动的 Node/Express 应用，后端实现所需流程、数据库强制执行 stated 规则；评分确定性、无 LLM 评委，分数据库完整性、后端业务逻辑与接口接线三档。89 项任务、每项 5 次尝试下，通过率从 DeepSeek V4 Pro 的 33.5% 到 Claude Opus 4.8 的 67.6%；各模型数据库档通过率 87–96%、前三名接口档 89–93%，差距来自后端档（51–74%）；最常见的后端失败是过度严格：各模型拒绝合法写入的比例（写探针的 2–9%）高于接受非法写入的比例（1–3%），多因执行了合同未 stated 的约束。
- [arXiv:2612.11756](https://arxiv.org/abs/2612.11756)

### 19. LLM 记忆在源撤回后：改写方式决定哪些主张留下来（arXiv:2612.12564，12 月 9 日批次，cs.CL 交叉）

检索增强生成中，缓存答案与模型写的笔记可在来源撤回后继续服务查询。该研究比较记忆转换方式与写记忆的模型：在固定输入答案上，两位人工标注者发现 Claude Haiku 改写比确定性抽取留下更少的 planted 主张，但也丢掉更多起初正确的内容；同一纠错提示下，把写作者换成 GPT-5.6 Sol 后，主标注者下的目标保留从 10/43 升至 36/43，第二位标注者确认了这一增长。在 200 条新 assigned 事实中，同一 Haiku 提示对有效与无效输入大多都略去了提供的值。离线重放中，完整级联作废会作废被撤回来源的全部记录后代，包括有用笔记；用内容检测器筛后代能保留更多有用笔记，但可能留下 planted 主张；重新生成能恢复记忆可用性、提高仅正确记忆数，但会丢失部分起初正确的内容。
- [arXiv:2612.12564](https://arxiv.org/abs/2612.12564)

### 20. Agentic Schema Linking with Graph-RAG：大 schema 上 token 降到 37%，准确率持平（12 月 9 日预印本）

Schema 链接是 text-to-SQL 的难点：把完整 schema 提示给 LLM 能取得有竞争力的准确率，但 token 成本随 schema 规模上升。该研究提出 agent 式 Graph-RAG 管线，结合问题分解、两阶段检索与基于共享度量感知知识图谱的工具式 schema 探索；并引入 Open Commerce Graph（OCG）基准：120 个问题，覆盖 14、24、32 张表的三档嵌套层级。在 OCG-32 上，agent 达 85.6%，与信息完备的全 schema 基线 85.3% 无可检测差异，只用基线 37% 的 token；固定问题集上，基线 token 成本从 14 表到 32 表翻倍（2.01 倍），agent 只增长 4%。最小档上 agent 低 6.8 个百分点；面板评审的失败分析把 5% 的 agent 错误归于上下文中缺失的列。
- [Research Square 预印本 DOI](https://doi.org/10.21203/rs.3.rs-11888405/v1)

### 21. EvoUSR：用自进化专家教师做低资源推荐系统用户模拟（arXiv:2612.13269，cs.IR 12 月 9 日批次）

模拟用户能让平台在真实用户看到推荐改动前测试改动，但前提是模拟选择与真实选择一致，标注选择又稀缺。EvoUSR 把有限的行为反馈花在可复用的决策规则上：为冻结的教师 LLM 重写整套规则集，按执行后修复与引入的错误数筛选每次重写；教师再给无标注场景打标签，训练轻量学生。在 11 个领域、6,400 个场景的 UserMirrorer-eval 公开基准上，专家教师在每领域 100 条拟合与 100 条验证标签下达 49.41% 的宏观准确率，高于无规则的匹配教师（47.54%）；用专家教师标签训练的 Qwen3.5-2B 学生在 10,000 条无标注输入上达 42.13% ± 0.49%，高于用匹配教师标签的 41.36% ± 0.09%。
- [arXiv:2612.13269](https://arxiv.org/abs/2612.13269)

### 22. The Silent Failures in Agentic Data Science v2：半数 agent 管线含静默失败（arXiv:2610.14115v2，12 月 8 日修订）

数据科学 agent 承诺从任务表述到模型开发全程自动化，但现有评测只看下游预测性能与代码正确性，漏掉了方法论层面的失败。该研究从三个角度评估：220 个数据科学任务上常见 agent 框架与模型的失败模式大规模分析；针对六种特定失败的可复用测试集；agent 管线与 Kaggle 竞赛专家解法的定性对比。结果是 49.9% 的 agent 生成管线至少含一处静默失败，94.6% 含失败或不良实践；数据泄露类失败的发生与预测性能呈正相关。定性分析称，与竞赛获胜的数据科学家相比，数据科学 agent 普遍缺乏问题解决创造力与领域知识。
- [arXiv:2610.14115](https://arxiv.org/abs/2610.14115)

## 社交媒体

本期社交媒体层未见可核实的数据代理新内容。

## 今日回顾

腾讯 SiriusAI-SQL 12 月 9 日向 BIRD 提交 83.62% 的测试执行准确率，比已发布榜首 AskData 的 83.40% 高 0.22 个百分点，但 PR 尚未合并、榜单未变。Apache Gravitino 2.0.0（12 月 7 日）新增完整业务语义层，治理改为标签加行列级权限。OpenAI、NVIDIA、微软与 Notion 12 月 7 日联合发布 Interoperable Context 公开信，成立智能体上下文互通工作组，对话历史与记忆不在承诺范围内。ZS Associates 用 AWS DevOps Agent 自定义技能诊断 Airflow 故障，工程师估算根因分析从 2 小时降至 90 分钟。E.ON Italia 用 Databricks Genie把报告从 2–4 周缩短到几分钟，用户从 25 人增至 62 人；Verana Health 的 Agent Claire 6 周建成，复杂问题从 5 个工作日缩短到最快 1 小时，称准确率 97%。微软 Fabric 12 月 8 日公告把出站访问保护扩展到 Graph 与 Real-Time Intelligence，但发布索引仍标 RTI 为预览。Oracle 12 月更新 Select AI 护栏与 MCP 服务器外部登录。Databricks Genie 查询成本归因进入 beta，可按空间分算力。ThoughtSpot 27.1.0.cl 预览把 Spotter 的 Ontology 导入导出带进界面，GA 定于 12 月 21 日。AWS Continuum 预览跨三朵云扫描未注册智能体，到 Registry 的交接只写了 EKS。Simon Willison 发布 Datasette alpha 新功能与 Advent 第 8 天 JSON API，并介绍 dbshare.town。阿里巴巴 NLP 对话式 text-to-SQL 模型上架华为 Modelers.cn，无基准与用法示例。Snowflake 10.44 改变定时数据检查默认授权。单个 agent 为三引擎写 SQL，在 BIRD Mini-Dev 报 92.60%，仍为开放提交；SDIP 修订 PostgreSQL 提交至 78.60%。arXiv 12 月 9 日批次有 Agentic Parsing（CSVStorm 上混合解析器 84.1% 完整重建）、NL2FullStack（最高通过率 67.6%）、LLM 记忆在源撤回后、Agentic Schema Linking with Graph-RAG（OCG-32 上只用 37% token）与 EvoUSR；The Silent Failures in Agentic Data Science v2（12 月 8 日修订）称半数 agent 管线含静默失败。

本期检索范围内，Google Cloud 12 月 9 日未见数据代理相关新发布；Anthropic、Salesforce/Tableau、Meta、IBM、Palantir、SAP 12 月 8 日至 9 日未见数据代理相关新发布；OpenAI 除参与 Interoperable Context 公开信外未见数据代理产品新发布；阿里云、火山引擎、腾讯云、百度智能云、网易智企、华为云、京东云 12 月 8 日至 9 日未见数据代理相关新发布（华为 Modelers.cn 上架阿里巴巴 NLP 模型已收录）；Aloudata、AskTable 察言观数、数花智算、数势科技、帆软、思迈特 Smartbi、观远数据、Kyligence、衡石科技同期未见新发布；Hex、Sigma、Omni、AtScale、Alation、Atlan、DataHub、Collibra、Monte Carlo、Cube、dbt Labs 12 月 8 日至 9 日未见数据代理相关新发布；WrenAI 除 0.18.1 外、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL 12 月 8 日至 9 日均无实质新版本；Spider 2.0、DABstep、DAComp 12 月 8 日至 9 日无新动态；BIRD 总榜除 SiriusAI-SQL 待合并 PR 外无新增提交（Terno Agent 76.36% 与 RePO-SQL Preview 72.33% 为 12 月 4–5 日上榜、今日核实仍在榜）；Hugging Face Papers 12 月 9 日榜单本次页面抓取未返回可核实的论文标题，未收录相关新论文；arXiv cs.DB 12 月 9 日批次已逐篇核实（9 篇新投稿与 4 篇交叉），cs.IR 12 月 9 日批次已按关键词核实，cs.AI、cs.LG 12 月 9 日批次按关键词检索未见直接相关新首投；社交媒体层本期未见可核实的数据代理新内容。
