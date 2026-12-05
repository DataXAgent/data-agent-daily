---
layout: post
title: "Data Agent Daily — 2026-12-05"
author: dad
date: 2026-12-05
image: "assets/images/covers/2026-12-05.svg"
description: "Databricks 12 月 2 日让 Genie Agent 可挂接其他 Genie Agent 作子代理，单个问题最多触发 20 次子代理运行。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Databricks 12 月 2 日让 Genie Agent 可挂接其他 Genie Agent 作子代理，进入 beta，单个问题最多触发 20 次子代理运行、嵌套最多 5 层。
- 腾讯云 12 月 4 日在 WorkBuddy 上线「腾讯云数据库专家」，基于 TencentDB Agent，提供只读故障诊断、慢 SQL 分析与日常巡检，覆盖 14 款数据库。
- Databricks 12 月 4 日让 Genie Code、Genie One 与 Genie Agents 可自选模型与推理强度；12 月 15 日起，指定模型的请求不再计入免费月额度。
- Databricks 12 月 7 日当周起为 Genie One MCP 等系统目录 MCP 服务增加托管授权，account users 默认获得 EXECUTE 权限，不需要时可用标签退出。
- Databricks 12 月 3 日推出 My Skills（beta），用户可在 Unity Catalog 个人空间自建 Unity Gateway Skill，团队共享需另建。
- Databricks 12 月 3 日让经 Genie 应用向 Slack 与 Teams 推送 SQL 告警正式可用。
- AWS 12 月 4 日发布 Quick 与 Kiro 用量追踪搭建指南，开源脚本生成聊天活动、代理工时、反馈与索引用量四类数据集与 starter 看板。
- Google 12 月 3 日汇总：Knowledge Catalog 自学习上下文丰富与 Knowledge Studio 进入预览，语义模型接地与 Data Agent Kit 正式可用。
- 微软 9 月通知、12 月 5 日再提醒：Power BI 嵌入式 Q&A 将于 2027 年 2 月退役，嵌入式 PaaS 场景暂无 Copilot 直接替代。
- Databricks 12 月 3 日让 UNDROP CATALOG 与 UNDROP SCHEMA 正式可用，默认 7 天恢复窗口，但恢复父对象不恢复其内容。
- Databricks 12 月 3 日支持自带 GitHub Copilot 订阅接入 Unity Gateway，连接受治理模型、MCP 工具与 Skill。
- Databricks 12 月 3 日推出 Claude Code 与 Codex 原生配置 beta，管理员可经 Unity Gateway 发布，但落到开发机还需单独部署。
- dbt 12 月更新：审计日志 API 增加 token_id，可识别是哪个服务令牌执行的操作；令牌到期前 7 天邮件提醒。
- Cube Core 1.8 可用 attribution ID 在 BigQuery 与 ClickHouse 中追踪 Cube 发出的请求，无需关闭日志脱敏。
- ThoughtSpot 26.12.0.cl 让 Spotter 对话搜索、推荐追问与管理员用量监控正式可用；Liveboard 链接里的筛选与参数启动时不带入 Spotter 对话。
- Google BigQuery 迁移服务组织策略示例：可拒绝请求 AI 建议的工作流创建，同时保留纯 SQL 翻译。
- Azure Databricks 12 月 2 日起让 partner-powered AI 功能可改用 Databricks 自托管模型；关闭该设置则 Genie Agents 两种模式均不可用。

## 公司发布 / 官方博客

### 1. Databricks Genie Agent 可挂接子代理（beta），单问题最多 20 次运行（Azure Databricks 发布说明 12/2）

Azure Databricks 12 月 2 日发布说明：Genie Agent 可挂接其他 Genie Agent 作子代理，进入 beta。父代理在 Agent 模式下判断由哪些子代理协助、向其提问，并把答案、表格、图表与 SQL 纳入回复。父代理不能直接查询子代理的表；也可创建完全不带表、只挂子代理的父代理。限制：一个父代理最多挂 50 个子代理，单个问题最多触发 20 次子代理运行（含嵌套调用），嵌套最多 5 层（含父代理为第 1 层）；路由依据子代理的标题、描述与父代理中为其配置的指引；仅 Agent 模式支持（含 Flash），Chat 模式不支持；须工作区管理员开启「Subagents in Genie Agents」预览；子代理须与父代理在同一工作区，随看板自动创建的代理不能挂接；父代理会跳过用户无权查看的子代理。
- [Azure Databricks 12 月发布说明（12/2）](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/december#genie-agents-can-now-use-other-genie-agents-as-subagents-beta)
- [Genie Agent 设置指南：挂接子代理](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up#add-genie-agents-as-subagents)

### 2. 腾讯云 WorkBuddy 上线「腾讯云数据库专家」（腾讯云开发者 12/4）

腾讯云 12 月 4 日在 WorkBuddy 上线「腾讯云数据库专家」，基于 TencentDB Agent（腾讯云首个数据库 Agent 平台，11 月发布）。专家提供只读故障诊断、慢 SQL 分析与日常巡检；沉淀腾讯云 DBA 团队 13 年运维经验与 10 万级真实工单，通过 1600+ OpenAPI 覆盖 MySQL、TDSQL-C、Redis、MongoDB、PostgreSQL 等 14 款数据库。Agent 按「感知 → 分析 → 决策 → 执行」闭环工作，底层由 DBbrain 提供指标、慢日志与事件等确定性数据。安全方面：Agent 运行在客户 VPC 内，业务数据不出域，只有脱敏后的推理请求出网；操作分四级授权，只读与分析自动执行，变更需二次确认，DDL、DROP 等高危操作不代执行、只给方案；权限与 CAM 对齐，全程留痕。文中称故障定位从小时级缩短到分钟级（腾讯云说法）。在 WorkBuddy 内搜索 TencentDB Agent 即可召唤，无需单独开通实例；提供体验版（免费）与企业版（付费）。
- [腾讯云开发者（12/4）](https://developer.cloud.tencent.com/article/2791589)

### 3. Databricks Genie 可自选模型与推理强度，12 月 15 日起指定模型不计免费额度（Azure Databricks 发布说明 12/4）

Azure Databricks 12 月 4 日发布说明：Genie Code、Genie One 与 Genie Agents 可自选模型与推理强度，Auto 仍为推荐设置。计费变化：12 月 15 日起，指定模型的请求不再计入免费月度 Genie 额度，只有 Auto、Cost optimized 与 Flash 请求计入；现有 Genie 促销活动对全部请求持续至 2027 年 1 月 31 日。Genie One 中新对话默认 Auto，首条消息前可选模型与推理强度，对话保持该选择，首条消息后改选须开新对话；账号级聊天不提供自选。Genie Agent 中选定模型即以 Agent 模式运行；Genie Code 可在对话中途改选。
- [Azure Databricks 12 月发布说明（12/4）](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/december)
- [nl2sql.ai 报道（12/4）](https://nl2sql.ai/news/databricks-genie-model-choice-free-monthly-allowance-december)

### 4. Databricks 12 月 7 日当周起为 Genie One MCP 增加托管授权（Databricks 通知，nl2sql.ai 12/5）

12 月 7 日当周起，Databricks 将增加一项托管策略，向 account users 授予系统目录中 Databricks 提供的 MCP 服务（含 Genie One MCP）的 EXECUTE 权限；新外部连接器进入 system.connectors，现有连接器暂留 system.ai。可用 block_default_mcp_access 治理标签退出：标签可打在服务、schema 或 system 目录上；仅给 system.connectors 打标签不覆盖 system.ai 中的服务。标签只让服务退出托管授权，不撤销其他直接、继承或组授权，也不覆盖其他 GRANT 策略。Genie One MCP 本身按 Unity Catalog 数据权限执行数据访问。
- [nl2sql.ai 报道（12/5，核实原文为 Databricks 与微软通知）](https://nl2sql.ai/news/databricks-genie-one-mcp-december-effective-execute-check)

### 5. Databricks My Skills（beta）：个人空间自建 Skill，团队共享另建（Azure Databricks 发布说明 12/3）

Azure Databricks 12 月 3 日推出 My Skills（beta），用户可在 Unity Catalog 个人空间创建并使用自己的 Unity Gateway Skill，无需先建 catalog、schema 或配权限；入口在 Catalog Explorer「My Data」下。须工作区管理员开启「Per-user Home Volume」预览、账号管理员开启「Enhanced Unity AI Gateway」预览；使用 Databricks 默认存储的工作区不可用。个人 Skill 不可共享、不可打标签，所有者也无法管理其权限或策略；团队共享须在团队可访问的 schema 中另建 Skill。Databricks 称用户离职后个人 Skill 不删除，需联系支持删除；删除后数据保留 7 天。
- [nl2sql.ai 报道（12/5，核实原文为 Azure Databricks 发布说明）](https://nl2sql.ai/news/azure-databricks-my-skills-private-beta-team-sharing)

### 6. Databricks SQL 告警可经 Genie 应用推送 Slack 与 Teams（Azure Databricks 发布说明 12/3）

Azure Databricks 12 月 3 日让使用 Databricks Genie 应用的 Slack 与 Microsoft Teams 通知目的地正式可用。工作区管理员安装并连接应用、选定频道后，在工作区通知设置中创建目的地、选择「Using Databricks App」并选频道；配置后该工作区全部用户可用。SQL 告警与 Unity Catalog 访问请求支持两个平台，模型服务端点通知仅支持 Slack。附带的 Genie Code 自动调查链接是单独的 beta，不属于此次 GA；调查仅适用于以用户身份运行的告警，链接本身不授权，接收者须经所有者共享线程后才能打开。
- [nl2sql.ai 报道（12/5，核实原文为 Azure Databricks 发布说明）](https://nl2sql.ai/news/azure-databricks-sql-alerts-genie-app-slack-teams-ga)

### 7. AWS 发布 Quick 与 Kiro 用量追踪搭建指南（AWS 机器学习博客 12/4）

AWS 12 月 4 日发布搭建指南，用开源脚本追踪 Quick 用量并与 Kiro 活动合并。脚本把 CloudWatch Logs 投递到自有 S3 桶，再建 Glue 表、Athena 工作组与四个 Quick SPICE 数据集：聊天活动、代理工时、反馈、索引用量，并生成可选 starter 看板；数据集每日 02:00 UTC 全量刷新。日志自搭建完成才开始产生，不可回溯。注意：看板共享后每位查看者都能看到个人级活动；Quick 用户 ARN 可含邮箱；原始对话日志可能含聊天中提供的敏感数据。Kiro 侧每用户、每天、每客户端一行，月度统计应去重计数用户而非数行；Quick 与 Kiro 以 user_id 连接，不同身份源的 ID 无法匹配、空 ID 无法匹配。另有组织脚本可接入 IAM Identity Center 的部门与成本中心属性，但属性只在重跑脚本时更新。
- [AWS 机器学习博客（12/4）](https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/)

### 8. Google 12 月 3 日汇总：Knowledge Catalog 自学习丰富进入预览，语义模型接地与 Data Agent Kit 正式可用（Google Cloud 博客 12/3）

Google Cloud 12 月 3 日「What's new with Google Data Cloud」汇总：Knowledge Catalog 的自学习上下文丰富（enrichment agent）与 Knowledge Studio 进入预览——丰富代理从代理与用户交互及 playbook、代码库、业务文档中学习，发现并修复缺失或过时的上下文，打包为可复用的 context set；Knowledge Studio 让上下文工程师与数据管理员以对话方式探索数据资产、查看可视化上下文图谱、审核变更。Google 称按内部基准，以 Knowledge Catalog 接地后代理准确率近 4 倍、延迟最多低 33%、令牌最多少 75%（Google 内部基准，未独立验证）。同批：Knowledge Catalog 原生接入语义模型与指标定义正式可用，覆盖 Looker LookML、BigQuery Graph、dbt MetricFlow、Snowflake 语义视图、Databricks 指标视图与 SAP 核心 schema；Data Agent Kit 正式可用，提供 MCP 工具与 Google 编写的 agent skill，连接 15 个以上 Google Data Cloud 服务，可用于 VS Code、Antigravity、Cursor、Claude Code 与 Codex。汇总同时提到 BigQuery AI.AGG 结构化输出 GA，以及 Vodafone 以 BigQuery Data Engineering Agent 改造存储过程、迁移时间减少 90%、执行成本降低 30% 的案例。
- [Google Cloud 博客（12/3）](https://cloud.google.com/blog/products/data-analytics/whats-new-with-google-data-cloud/)

## 新闻网站

### 9. Power BI 嵌入式 Q&A 2027 年 2 月退役，嵌入式 PaaS 场景暂无 Copilot 直接替代（nl2sql.ai 12/5，来源为微软 9 月 10 日通知）

微软 9 月 10 日的退役通知称 Power BI Q&A 将于 2027 年 2 月退役，现有含 Q&A 视觉对象的报表在退役后将在该位置显示错误；通知称目前没有在嵌入式 PaaS 场景中以 Copilot 直接替代的计划。这是 12 月 5 日的提醒，不是新的产品公告。区分两种嵌入方式：「embed for your customers」（app owns data，应用以服务主体或主用户非交互认证）与「embed for your organization」（user owns data，用户以自身凭据登录）；通知建议 SaaS 场景可考虑 Copilot，但未承诺现有嵌入式 PaaS 设置可用。微软建议的替代方向包括叙事视觉对象、智能叙事摘要与 Fabric IQ MCP 服务器，通知明确称这些不是嵌入式 Q&A 的直接替代。
- [nl2sql.ai 报道（12/5，核实原文为微软社区通知）](https://nl2sql.ai/news/power-bi-embedded-qna-retirement-app-owns-data-migration)

### 10. Databricks UNDROP CATALOG 与 UNDROP SCHEMA 正式可用（Azure Databricks 发布说明 12/3，nl2sql.ai 12/5）

Azure Databricks 12 月 3 日让 UNDROP CATALOG 与 UNDROP SCHEMA 在 Databricks SQL 与 Databricks Runtime 19 及以上正式可用，可恢复误删的标准 Unity Catalog 目录或 schema；用 SHOW CATALOGS DROPPED / SHOW SCHEMAS DROPPED 查找。恢复目录保留其所有者、权限、标签、属性、注释与托管存储位置，information_schema 自动重建，但 default schema 及其他随目录删除的对象不恢复；恢复 schema 保留元数据与权限，不恢复表与 volume。级联删除时须按目录、schema、表与 volume 的顺序分别恢复。默认恢复窗口 7 天；按名恢复时选取最近删除且仍可恢复的对象，建议用 WITH ID 按 ID 恢复。
- [nl2sql.ai 报道（12/5，核实原文为 Azure Databricks 发布说明）](https://nl2sql.ai/news/azure-databricks-undrop-catalog-schema-restore-order)

### 11. Databricks 支持自带 GitHub Copilot 订阅接入 Unity Gateway（Azure Databricks 发布说明 12/3）

Azure Databricks 12 月 3 日发布说明：可将自有 GitHub Copilot 订阅带到 Unity Gateway，把 Copilot 应用连接到受治理模型、MCP 工具与 Skill。
- [Azure Databricks 12 月发布说明（12/3）](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/december)

### 12. Databricks 推出 Claude Code 与 Codex 原生配置 beta（Azure Databricks 发布说明 12/3，nl2sql.ai 12/5）

Azure Databricks 12 月 3 日推出 Claude Code 与 Codex 原生配置 beta：工作区管理员可通过 Unity Gateway 发布两款编码代理的原生设置（含 Codex 要求与默认值），须开启「Unity Gateway Managed Configuration」预览。发布不等于落到开发机：须在受管设备上另行部署机器级策略（macOS 与 Linux 用 ug configure --global 预演与执行）；开发者用 ug configure 或经 ug 启动代理来同步个人 MCP 连接与 Skill。Codex 方面，codex.config 提供可覆盖的默认值，codex.requirements 设定客户端强制的限制，网关 provider 强制须 Codex 0.156.0 及以上；Windows 没有机器级 Codex config.toml 层。Claude Code 方面，原生设置写入 managed-settings.json；若管理员提供 MCP 允许列表，Unity Gateway 会加入网关 MCP 服务器与 WebSearch。
- [nl2sql.ai 报道（12/5，核实原文为 Azure Databricks 发布说明与文档）](https://nl2sql.ai/news/azure-databricks-native-coding-agent-settings-device-rollout)

### 13. dbt 审计日志 API 可识别执行操作的服务令牌（dbt 12 月发布说明，nl2sql.ai 12/5）

dbt 12 月平台发布说明：审计日志 API 增加 token_id 字段，可识别是哪个服务令牌执行了操作；另在个人访问令牌或服务令牌到期前 7 天发邮件提醒，每位接收者每个账号一封。服务令牌属于账号、个人访问令牌属于用户；提醒不等于轮换：无到期日的既有令牌不会过期，也无法为既有令牌补加到期日，须新建替代令牌并更新调用方。
- [nl2sql.ai 报道（12/5，核实原文为 dbt 发布说明）](https://nl2sql.ai/news/dbt-audit-log-service-token-id-expiry-warnings)

### 14. Cube Core 1.8：可用 attribution ID 追踪请求，无需关闭日志脱敏（Cube 升级说明，nl2sql.ai 12/5）

Cube Core 1.8 升级说明：除开发模式外，Cube 默认对 SQL API 语句中的筛选值、SQL 参数与字符串字面量脱敏；仍可用 attribution ID 查到 Cube 发往数据库的语句，无需关闭脱敏。BigQuery 中按 cube_request_id 标签在作业视图中查找（Cube 会去掉 -span-… 后缀、小写化、替换非法字符并截取前 63 字符）；ClickHouse 中按 Cube ID 作前缀在 system.query_log 中查找，每条语句的标识符后会追加单独的 UUID。缓存命中或复用其他查询作业的请求在 BigQuery 中没有自己的作业，是预期结果。
- [nl2sql.ai 报道（12/5，核实原文为 Cube 文档）](https://nl2sql.ai/news/cube-request-attribution-bigquery-clickhouse-log-redaction)

### 15. ThoughtSpot 26.12.0.cl：Spotter 对话搜索等正式可用；Liveboard 链接筛选不带入 Spotter（ThoughtSpot 文档 / nl2sql.ai 12/4）

ThoughtSpot Cloud 26.12.0.cl：Spotter 对话搜索（可搜索 Liveboard 上全部 Spotter 对话）、推荐追问与管理员用量监控正式可用；管理员可在 Spotter > Settings 查看全 Org 对话（含 Spotter 推理过程的只读全文）与反馈分数、响应延迟等汇总指标。同版本的「View explanation」面板 12 月 3 日起分阶段推送（见上期）。另据 ThoughtSpot 12 月 1 日 walkthrough：Liveboard 侧栏体验的 Spotter 读取看板的图表、标签页与已应用筛选作上下文，但链接中传入的筛选与参数在启动时不带入对话；行列级安全仍适用。
- [ThoughtSpot 文档：26.12.0.cl 即将发布](https://docs.thoughtspot.com/cloud/26.11.0.cl/coming-soon)
- [nl2sql.ai 报道（12/4）](https://nl2sql.ai/news/thoughtspot-filtered-liveboard-url-spotter-launch-scope)

### 16. Google BigQuery 迁移策略可禁 AI 建议、保留 SQL 翻译（Google 文档，nl2sql.ai 12/5）

Google 的 BigQuery Migration Service 策略指南给出一种较窄的控制：若任一任务在 targetTypes 中请求 suggestion，即拒绝创建迁移工作流；规则是拒绝请求，不是去掉建议选项后继续做纯翻译。另一示例拒绝任何非 sql 的输出类型；两例都检查 translationDetails 与 translationConfigDetails 任务结构。策略可在组织、文件夹与项目级执行，默认继承。
- [nl2sql.ai 报道（12/5，核实原文为 Google 文档）](https://nl2sql.ai/news/bigquery-migration-org-policy-block-ai-suggestions-keep-sql)

### 17. Azure Databricks partner-powered AI 功能可改用 Databricks 自托管模型（Azure Databricks 发布说明 12/2，nl2sql.ai 12/4）

Azure Databricks 12 月 2 日起，使用 partner-powered AI 设置的功能改由 Azure OpenAI 服务或 Databricks 公司及其分包商托管的模型提供；关闭该设置则 Genie Agents 两种模式均不可用（Genie One 仍可打开，但数据对话不可用）。无需操作即可生效；管理员可关闭该设置停用这些模型。
- [Azure Databricks 12 月发布说明（12/2）](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/december)

## 论文 / arXiv

arXiv cs.DB 12 月 4 日批次截至发稿尚未发布（最新仍为 12 月 3 日批次，见上期）；Hugging Face Papers 12 月 4 日与 12 月 5 日榜单未见与主题直接相关的新论文。

## 社交媒体

X、Instagram、Facebook、LinkedIn、Reddit 当日无数据代理直接相关、可打开原文链接核实的新内容。

本期检索范围内，OpenAI、Anthropic、Salesforce/Tableau、Microsoft（除 Power BI 外）、Meta、Oracle、SAP、Palantir、Hex、Sigma、Omni、AtScale、Alation、Atlan、DataHub、Collibra、Monte Carlo 及阿里云、火山引擎、百度智能云、网易智企、华为云、京东云、思迈特 Smartbi、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技、帆软 12 月 4 日至 12 月 5 日无数据代理相关新发布；Snowflake 12 月 4 日发布说明中无数据代理相关条目；BIRD-Interact、Spider 2.0、DABstep、DAComp 12 月 4 日至 12 月 5 日无新动态，EKOS 12 月 3 日提交的两项 BIRD 成绩截至核查仍未上榜；13 个跟踪的开源项目（WrenAI、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL、Apache Gravitino）12 月 4 日至 12 月 5 日均无实质新版本；36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ、DataTalks.Club 当日无数据代理直接相关的新内容。

## 今日回顾

Databricks 一日内多项 Genie 更新：Genie Agent 可挂接子代理进入 beta，单个问题最多 20 次子代理运行；Genie Code、Genie One 与 Genie Agents 可自选模型与推理强度，12 月 15 日起指定模型不再计入免费月额度；Genie One MCP 12 月 7 日当周起增加托管授权；My Skills beta 让用户自建 Unity Gateway Skill；SQL 告警可经 Genie 应用推送 Slack 与 Teams；另有 UNDROP 恢复、GitHub Copilot 接入 Unity Gateway、Claude Code 与 Codex 原生配置 beta，以及 partner-powered AI 改用 Databricks 自托管模型。腾讯云在 WorkBuddy 上线「腾讯云数据库专家」，基于 TencentDB Agent 做只读故障诊断与慢 SQL 分析；AWS 发布 Quick 与 Kiro 用量追踪搭建指南；Google 汇总 Knowledge Catalog 自学习丰富预览与 Data Agent Kit 正式可用。微软提醒 Power BI 嵌入式 Q&A 将于 2027 年 2 月退役；dbt、Cube、ThoughtSpot 与 BigQuery 迁移策略各有更新；arXiv cs.DB 12 月 4 日批次截至发稿尚未发布。
