---
layout: post
title: "Data Agent Daily — 2026-12-08"
author: dad
date: 2026-12-08
image: "assets/images/covers/2026-12-08.svg"
description: "Google Cloud 12 月 8 日发布 BigQuery 数据代理 CI/CD 蓝图：把无代码数据代理的配置存入 Git，经 Cloud Build 在 DEV、STG、PRD 间推广，并在 Agent Registry 注册以供多智能体发现。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Google Cloud 12 月 8 日发布 BigQuery 数据代理 CI/CD 蓝图：代理配置存入 Git，经 Cloud Build 在 DEV、STG、PRD 间推广，并在 Agent Registry 注册供多智能体发现。
- Wren 0.18.1（12 月 7 日）：SQL agent 开始对经 CTE 与派生表放大的聚合加 duplicate_aggregation 警示，回归测试中三行交叉连接把 1,550 的合计变成 4,650。
- AWS 12 月 7 日发布 Copilot 到 Quick 的迁移指南：指令可原文迁移，知识连接、工具与权限须在 Quick 中重建。
- 澳大利亚联邦银行与 AWS 的 12 月 7 日案例研究：血缘代理 CommDataIQ 把血缘图存在 Neptune Analytics 中，模型只拿到邻近实体与汇总，深层结果存入 S3 供追问；影响分析耗时减少逾 50%。
- Simon Willison 12 月 7 日发布 Datasette Advent 第 7 天：LLM 0.32 的推理 token 显示与 OpenAI 兼容端点命令，以及 datasette-llm 当日新增的模型管理界面。
- ThoughtSpot Cloud 26.12.0.cl：Spotter on Liveboards 可搜索全部历史对话、新增推荐追问，管理员可在 Spotter 设置中监控用量与对话；Spotter agent 对话 API 新增 V2 体验参数。
- Azure Databricks 12 月 7 日起默认开启 Genie 的公开网络搜索（Genie Code 与 Genie One），合规安全画像工作区除外。
- Snowflake 12 月 8 日预览 Cortex Code 云沙箱的 HTTP 规则：可按目标、方法与路径放行出站请求，但不缩小已有的主机级放行规则。
- Azure Databricks Unity Gateway 服务策略追踪 beta：需人工批准的 MCP 工具调用先返回 HTTP 200 与批准链接，工具此时尚未执行。
- Azure Databricks 个人访问令牌自动收窄范围 12 月 7 日 GA：以 30 天 API 活动推断作用域，观察期内令牌仍保留 all-apis。
- Azure Databricks Unity Catalog 的 UDF 血缘 12 月 7 日 GA：Catalog Explorer 可查调用某函数的作业与资产，但血缘不在系统表中、且不含函数体内的引用。
- Samyama 成本门控查询规划器（12 月 4 日预印本）：在线决策在 100 查询工作负载上比陈旧统计基线快 9.65 倍，13 条点查不调用模型时耗时 1.005 毫秒、调用模型则为 340.054 毫秒。
- Credit Without Context（arXiv 12 月 8 日批次）：在表名与键值被遮蔽的 BIRD 副本上，公开执行准确率对 Claude Sonnet 5.5 高估 10.0 个百分点、对 GPT-5.4 高估 2.9 个百分点，作者提出 GEX 指标。
- 阿里云 DMS 代理原生网关（arXiv 12 月 8 日批次）：在认证、安全生成、SQL 验证循环与安全执行四阶段治理 agent 的数据库访问。
- 字节跳动契约引导大数据 agent（arXiv 12 月 8 日批次）：以证据、计划与结果契约区分合理诊断与有依据的原因，计划经 Pacta 语言确定性编译为 SQL。
- BranchBenchV2（arXiv 12 月 8 日批次）：面向 agent 数据工作负载的数据库分支基准，Git 式 API 覆盖 agent 训练、上下文管理、多智能体协作等六类场景。
- TriviumDB（arXiv 12 月 8 日批次）：面向 agent 数据工程的嵌入式 Rust 存储引擎，统一向量、图、稀疏文本与文档存储。
- SWAN-AISQL（arXiv 12 月 8 日批次）：DuckDB 扩展做的语义查询引擎，以半连接归约与 limit 下推减少 LLM 推理调用。

## 公司发布 / 官方博客

### 1. Google Cloud 发布 BigQuery 数据代理 CI/CD 蓝图：把无代码代理当代码管（Google Cloud 博客 12/8）

Google Cloud 12 月 8 日发布 AgentOps 蓝图，介绍如何把 BigQuery 中 Conversational Analytics 的无代码数据代理包进自动化 CI/CD 流程。背景是 Conversational Analytics in BigQuery 已 GA，分析师可在 BigQuery Studio 中几分钟内建好并发布无代码数据代理，但靠控制台手动维护生产代理会在环境间产生配置漂移、未经测试的提示词或 schema 变更，以及不一致的数据访问控制。蓝图的做法是把代理配置当作声明式产物对待：通过 Conversational Analytics API 把已发布代理的配置导出为 JSON 文件（`config.json`）提交进 Git，获得版本历史、PR 评审与一键回滚；把 PR 合并进 stage 或 main 分支后，Cloud Build 触发器执行部署流水线，部署脚本保留代理的系统指令与语义元数据，把 BigQuery 表引用从源项目重映射到目标项目，再创建或更新目标环境中的代理，覆盖 DEV、STG、PRD 三个项目。API 在创建或更新代理时会校验目标项目与映射数据集中的引用表是否存在，即使低环境中的表是空的。部署完成后，流水线取回代理的实时 A2A 名片，把 `preferredTransport` 字段从 Conversational Analytics 端点返回的 `"HTTP_JSON"` 或 `"INTERNAL_HTTP+JSON"` 归一化为 A2A SDK 与 Agent Development Kit（ADK）期望的 `"HTTP+JSON"`，再在 Agent Registry 中注册或更新服务；注册后 Gemini 与用 ADK 构建、部署在 Agent Platform 上的自定义 agent 都能发现该代理，中央编排器可经 A2A 协议、通过带认证的 REST 传输把分析查询委托给数据代理，并遵守底层 BigQuery IAM 权限。CI/CD 服务账号（如 Cloud Build 服务账号）在每个目标项目中需要四个 IAM 角色：`roles/geminidataanalytics.admin`（创建与更新数据代理）、`roles/agentregistry.admin`（注册与更新 A2A 服务）、`roles/serviceusage.serviceUsageConsumer`（配额归属）与引用数据集上的 `roles/bigquery.dataViewer`（建代理时校验表元数据）。Google 称文中代码片段为演示用示例，完整生产级代码见配套开源仓库 GoogleCloudPlatform/data-agent-deployer；指南未包含推广前检验答案质量的方法。
- [Google Cloud 原文（12/8）](https://cloud.google.com/blog/products/data-analytics/how-to-build-cicd-pipelines-for-bigquery-data-agents)
- [配套开源仓库 data-agent-deployer](https://github.com/GoogleCloudPlatform/data-agent-deployer)

### 2. Wren 0.18.1：SQL agent 开始对经 CTE 与派生表放大的聚合发出警示（GitHub Release 12/7，nl2sql.ai 报道 12/8）

Wren 0.18.1 于 12 月 7 日发布，其中 agent 相关修复是：对经 CTE 与派生表放大的聚合加标志（#2864）。nl2sql.ai 12 月 8 日的报道指出，SQL agent 可以成功跑出查询、却报出错误的合计：在该版的一则回归测试中，三行交叉连接把 1,550 的合计变成 4,650，查询本身返回了这个数字，变化的是随结果附带的证据——Wren 把该结果标为 `duplicate_aggregation`，而不把它当作已验证的聚合。补丁会沿视图列追踪普通投影（含重命名）与有贡献的 `UNION` 分支，检查派生查询内部及其使用处的连接，并对每个聚合视图别名分别检查，一个别名的唯一性证明不为其他别名背书。实现说明还指出，仅凭键名相同不足以认定安全：一则已执行的回归显示，数值强制转换让两个不同键比较相等、把合计从 10 改成 20；检查器在无法确定适用排序规则时，对文本键不予验证。报道建议的验收方式是成对测试：先经保留每键一行的连接要一个已知合计，再经可能重复这些行的派生连接要一次，同时核对数字与随附证据；把警示当作检查连接的理由，而不是改写或修正后的答案。PR 验证用 DuckDB 1.5.0 与预构建的 Wren 引擎，作者称未在其他引擎或真实私有模型调用上测试，这是 SQL 回归结果、不是端到端答案准确率度量。
- [GitHub Release wren v0.18.1](https://github.com/Canner/WrenAI/releases/tag/wren-v0.18.1)
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/wren-ai-0181-join-fanout-result-evidence)

### 3. AWS 发布 Copilot 到 Quick 的迁移指南：指令能带走，访问权限带不走（AWS 12/7，nl2sql.ai 报道 12/8）

AWS 12 月 7 日发布 Microsoft Copilot 到 Quick 的迁移指南，其 Agent To Quick Skill 工作流可从配置文件出发，或逐字段询问来源设置后生成。指令可以原文迁移，知识连接、工具与权限必须在 AWS Quick 中另行搭建，这篇指南记录的是有指导的工作流、不是一键导入，也不是一次有度量的生产迁移。AWS 区分可复用的 skill 与自带指令、工具与 grounding 的 agent：示例把会议纪要摘要器转成 skill，但把实时的 SharePoint 模板映射为连接器引用、而不是打包一份副本。指南警告，转换后的助手在用户无法访问某个来源时仍能运行，答案可能只是不完整；AWS 的 agent 文档也明确写道，两个人用同一个 agent、因可访问内容不同会得到不同答案；连接器文档还区分远程托管连接与本地连接器，后者要求桌面机器开机并联网。AWS 建议迁移前先对三到五个有代表性的提示词记录回答，再在 Quick 中用相同提示词与输入复跑，核对完整性、 grounding、格式、工具行为、审批与模糊输入处理，而不是逐行比对措辞。对分析迁移，还要加一道访问检查：以应能看到来源的读者与不应看到来源的读者分别问一个依赖来源的度量，前者检验答案是否基于目标数据，后者检验答案是否守住了访问边界；只用所有者测试会漏掉这一区别。分享结果前应先看工作流关于哪些内容被带走、重映射或丢弃的报告；来源缺失时应修复授权连接后重跑测试集，而不是改用下载副本，因为副本会过时且不再执行源系统的按用户权限。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/aws-quick-copilot-migration-retest-source-access)

### 4. 澳大利亚联邦银行的血缘代理：模型只拿到摘要，不拿整张图（AWS 与联邦银行案例研究 12/7，nl2sql.ai 报道 12/8）

澳大利亚联邦银行正在生产中使用自然语言代理追踪数据血缘、评估下游影响并发现资产，据联邦银行与 AWS 12 月 7 日联合发布的案例研究，代理名为 CommDataIQ。关键设计是模型拿不到的东西：每次图遍历的完整结果。血缘存在 Amazon Neptune Analytics 中，发现工具先把名称、键或关键词解析为具体的表、数据集或管道；遍历工具按可配置的深度沿依赖向上或向下追踪，管道检查可取回某条管道的输入、输出与转换；这些操作使用预定义的带参数 openCypher 查询；现有工具与技能答不了的问题，模型可写临时 openCypher 查询、经图查询工具执行。邻近实体与关系直接进入模型上下文，更深的结果以聚合形式表示；遍历有逐跳上限与显式截断标记；工具返回的完整结果存在 Amazon S3 中、按会话保存，供后续工具过滤而无需重跑 Neptune 查询；但存下的仍是有界遍历的结果，不是下游的穷尽清单。银行与 AWS 称，数据变更的影响分析耗时减少逾 50%，以往可能耗时数周的有代表性的血缘调查缩短到几分钟；文章未披露评估样本量、调查耗时的分布，也未披露代理漏掉下游依赖的频率；影响分析流程仍要求专家验证。这些数字描述的是该团队的经验，不是独立验证的准确率基准。报道建议的验收用例是：找一个已知下游消费者超出默认遍历深度的列，先问谁依赖该列、再具体问那个消费者，检查首答是否说清了检查范围、追问是否区分了“不在上次结果中”与“不是依赖”。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/commonwealth-bank-commdataiq-bounded-lineage-traversals)

### 5. Simon Willison 发布 Datasette Advent 第 7 天：LLM 命令行工具的推理显示与 OpenAI 兼容端点（Simon Willison 博客 12/7）

Simon Willison 12 月 7 日发布 Datasette Advent 第 7 天视频，主题是 LLM 命令行工具：演示今年落地的两个最大功能，均来自 8 月发布的 LLM 0.32。一是推理支持：LLM 现可在标准错误输出上以灰色文字显示模型的推理 token，这些 token 会被记录、也可经 Python API 获取；二是 `llm openai endpoint` 命令，可用一条命令对任意 OpenAI 兼容 API 端点跑提示词，借助 `uvx` 甚至无需先安装 LLM。视频中用该命令让本地经 `llama-server` 运行的 Qwen4-35B-A3B 描述一张鹈鹕照片。同一天 Willison 还给 datasette-llm 加了一个功能：在 `/-/llm` 界面管理哪些模型可用于哪些用途，拥有 `manage-llm-models` 权限的用户可为每个用途选默认模型、允许或屏蔽哪些模型；`datasette.yaml` 中的设置优先；改动存在 Datasette 内部数据库中，页面显示谁在何时改了什么。
- [Simon Willison 首页原文（12/7）](https://simonwillison.net/)

### 6. ThoughtSpot Cloud 26.12.0.cl：Spotter 可搜历史对话、推推荐追问，管理员可监控用量（ThoughtSpot 文档，12 月发布）

ThoughtSpot 12 月发布（Cloud 26.12.0.cl）的“即将推出”页列出多项 Spotter 相关更新：Spotter on Liveboards 的对话搜索 GA，可搜索全部 Spotter on Liveboards 历史对话；Spotter 的推荐追问 GA，在对话中建议推荐的后续问题；管理员监控 Spotter 用量与对话 GA，管理员可直接在 Spotter 设置中监控各 Org 的 Spotter 用量。开发者文档的 12 月更新还写道，Spotter agent 对话 API 接受新的可选参数 `spotter_experience_version`，设为 `V2` 可用新版 Spotter 体验跑对话；`create` 端点还接受可选的 `additional_instructions` 属性，为对话中每条消息追加 agent 指令。
- [ThoughtSpot 12 月发布说明（Coming soon）](https://docs.thoughtspot.com/cloud/26.11.0.cl/coming-soon)
- [ThoughtSpot 开发者 12 月更新](https://developers.thoughtspot.com/docs/whats-new)

## 新闻网站

### 7. Azure Databricks 默认开启 Genie 的公开网络搜索（12 月 7 日上线，nl2sql.ai 12/8）

Azure Databricks 12 月 7 日起在 Genie Code 与 Genie One 中把公开网络搜索设为 GA，并在符合条件的工作区默认开启，启用合规安全画像的工作区除外。需要注意的一处是：开关仍在 Previews 页面，工作区管理员可在那里关闭网络搜索，或在符合要求的工作区手动开启；Databricks 称发布是分阶段的，公告不等于每个符合条件的工作区都已收到该功能。符合条件的工作区须启用合作伙伴驱动的 AI 功能；符合条件的 Azure 地理区域为美国与欧盟，区域外的工作区须启用跨 Geo 处理才符合条件，要求处理留在本地理区域内的工作区只有本身已在符合条件的地理区域时才能用网络搜索。合规例外比默认关闭更窄：合规安全画像工作区默认关闭网络搜索，且只有 HIPAA 是该工作区唯一合规标准、并满足其他要求时才能开启。Databricks 称 Genie Code 按请求决定何时搜索，并以链接卡片形式引用公开来源；一个有用的冒烟测试是问一个近期软件发布的问题，看是否有公开来源卡片、并核对日期与说法是否与链接页面一致，而不是把看似合理的答案当作功能已运行的证据。Genie One 聊天指南另述其答案基于 Genie Agents、看板、查询与度量视图；公开引用不是答案查询过这些资产的证据。以上是文档记录的行为，不是独立工作区测试的结果。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/azure-databricks-genie-web-search-ga-workspace-defaults)

### 8. Snowflake 预览 Cortex Code 云沙箱的 HTTP 规则：能按方法与路径放行，但不缩小已有放行范围（Snowflake 文档 12/8，nl2sql.ai 12/8）

Snowflake 12 月 8 日在预览中引入 HTTP 规则，让管理员按目标、HTTP 方法与路径放行 Cortex Code 云沙箱的出站请求；例如可让沙箱读取某个经受支持的公开目标暴露的内部 API 的一部分路由，而不必放行该主机上的全部路由。但给已有集成加一条更窄的规则不会收走任何访问。HTTP 规则指南写道：只要任一外部访问集成中的任一网络规则或 HTTP 规则放行某请求，该请求即被放行；主机加端口的网络规则放行该目标上的全部方法与路径；若在为同一主机的另一集成保留网络规则的同时、只为某条上报路由加了 GET 的 HTTP 规则，更宽的规则仍然适用；要让方法与路径限制真正生效，指南要求经 HTTP 规则放行主机、而不是经网络规则放行。公告称预览面向全部账号，但实现指南另称沙箱强制执行按区域分阶段上线；在强制执行到达某区域前，该区域的 HTTP 规则不放行任何请求，网络规则仍然适用。Cortex Code 云沙箱之外，UDF、存储过程、笔记本与 Streamlit 应用等功能忽略 HTTP 规则、只用网络规则；因此一个共享集成不能证明其各工作负载执行同一策略。Snowflake 为命名主机可达、但无规则放行方法或路径的情形记录了 HTTP 403。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/snowflake-cortex-code-http-rules-host-allowlist)

### 9. Azure Databricks Unity Gateway：HTTP 200 先到，MCP 工具还没跑（追踪 beta，nl2sql.ai 12/8）

分析 agent 请求调用一个需人工批准的工具，网关返回 HTTP 200，但工具尚未执行。在 Azure Databricks 的 Unity Gateway 服务策略追踪 beta 中，这对基于 URL 的批准是预期结果：网关成功返回了供用户批准或拒绝调用的链接，而不是转发了调用本身。同一请求也可能看起来像被拒绝：追踪 schema 称原始请求可显示 HTTP 200 与 `STATUS_CODE_OK`，而策略评估写 `ASK`、请求的强制执行结果写 `DENY`；这三个字段回答的是不同问题：网关是否处理了请求、策略要求什么、网关在该次尝试中是否转发了调用。做运营看板时，把每个 HTTP 200 都计为已完成的工具调用，会把从未到达工具的挑战也算进去；把每个强制 `DENY` 都计为策略拒绝，也会把网关正在等人工决定的挑战算进去；schema 参考建议用 `databricks.elicitation.mode = URL` 连同批准元数据识别 URL 挑战、再统计拦截。批准本身不执行工具：用户批准后，客户端以单独的请求重试；即使重试执行了工具，输出策略仍可能拒绝结果。批准链接可能缺失，但这不是批准未发生的证据：文档指出旧的缓存批准可能缺少来源元数据，且尽力而为的追踪投递可能让链接目标缺失。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/azure-databricks-unity-gateway-mcp-approval-challenge-http-200)

### 10. Azure Databricks 个人访问令牌自动收窄范围 GA：要 30 天才收窄（12 月 7 日，nl2sql.ai 12/8）

Azure Databricks 12 月 7 日起把个人访问令牌（PAT）的自动收窄范围设为 GA，据其 12 月发布说明。该功能用 30 天 API 活动推断令牌的作用域；对跑 SQL 集成的团队，关键区别是令牌在观察期内仍保留宽泛的 `all-apis` 作用域，因此自动收窄不能替代第一天就分配窄作用域。认证指南称该功能每个令牌只运行一次，仅适用于有效期超过 30 天的令牌；工作区设置开启时，新令牌可单独选择加入；对符合条件的已有令牌，观察从工作区开启自动收窄时开始。Databricks 称会在强制执行前七天发提醒邮件，并在推断的作用域生效时再发一封邮件；部分工作区（含启用合规安全画像的工作区）仍须管理员手动开启该功能。由于功能只从一个窗口内的活动推断作用域，不要假定季度性或仅在故障时运行的工作流能保住所需的全部作用域；强制执行前应比对令牌实际用过的作用域与集成应有的用途；若集成需求已知，认证指南记录了显式 API 作用域与更窄的修饰符（含只读 SQL 查询），以及为 Tableau 或 Power BI 等工具创建令牌时的单独 BI Tools 选项。Databricks 仍建议用 OAuth 代替个人访问令牌，包括用于自动化的服务主体。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/azure-databricks-pat-autoscoping-ga-observation-window)

### 11. Azure Databricks 的 UDF 血缘 GA：Catalog Explorer 能查到，但不在系统表里（12 月 7 日，nl2sql.ai 12/8）

Azure Databricks 12 月 7 日起把 Unity Catalog 中用户自定义函数（UDF）的血缘设为 GA。准备修改共享 SQL、Python 或 Scala 函数的团队，现在可在 Catalog Explorer 中查到使用该函数的工作负载与数据资产：在 Catalog Explorer 中搜索函数、打开 Lineage 标签页，可看到相连资产及其方向、类型与最近活动，包括调用该 UDF 的作业、管道、笔记本与 SQL 查询，以及在定义中引用它的资产；函数在两张表或视图之间转换数据时，也可出现在连接这些资产的边详情中。微软的示例展示了一个邮件规范化函数连接到客户画像视图及调用它的工作负载。但对依赖自动化检查的团队，关键区别是：UDF 血缘不在血缘系统表中。该功能在表级别、而非列级别追踪 UDF 血缘；不捕获 UDF 函数体内部引用的表或其他函数；不捕获来自 `INSERT`、`UPDATE` 或 `MERGE` 语句的 SQL UDF 调用；表值函数、ML 函数与特征规范函数不在文档覆盖范围内。这些缺口意味着，Catalog Explorer 中较短的消费者清单本身不是把共享函数视为可安全修改的理由。变更评审时，先用函数的 Lineage 标签页找已知消费者，再检查函数定义、并另行检查相关写作业；若评审通常从查询 `system.access.table_lineage` 或 `system.access.column_lineage` 开始，应保留这些查询用于其已追踪的依赖，不要把 UDF 行的缺失读作该函数没有用户。Databricks 还指出产品发布是分阶段的，该功能在公告日未必出现在每个账号中。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/azure-databricks-udf-lineage-ga-catalog-explorer-system-tables)

### 12. Samyama 成本门控查询规划器：模型不碰快查询，工作负载快 9.65 倍（12 月 4 日预印本，nl2sql.ai 基准审计 12/8）

Samyama 的 12 月 4 日预印本研究成本门控的语义查询计划仲裁与校准动态决策模型，nl2sql.ai 12 月 8 日做了基准审计。最清楚的结果出现在规划器对本来就快的查询调用语言模型时：在 Samyama-DBPlan-Bench-100 的 13 条点查上，总耗时从 1.005 毫秒升到 340.054 毫秒；低于 5 毫秒估计成本即绕过模型的策略，让同样 13 条点查保持 1.005 毫秒；无条件调用模型约有 338 倍惩罚，尽管同一无门控策略改善了总体工作负载。在全部 100 查询的评估工作负载上，陈旧统计基线（假设独立性）为 24,049.84 毫秒，无门控模型调用共 2,830.10 毫秒，成本门控在线决策为 2,492.48 毫秒，含 GPU 推理在内、比陈旧基线快 9.65 倍；模型仍仲裁了其中 87 条较重的查询。97.18 倍的结果（工作负载 247.47 毫秒）用的是异步算好、按参数化查询模板查到的计划提示，是有准备提示的查询路径实测结果，不是新查询上调用模型的成本。独立计时用的模型在评估集上选中标注计划的比例为 87%，在未见过的表述子集上为 74%；更快的候选计划还须保住结果，论文的 bag-multiplicity 控制示例说明，一处帮助 distinct 投影的提前去重可能让行计数失效。基准跑在嵌有 NVIDIA L4 的 Samyama 引擎上；实验设置描述了两张图与四个任务族，每族 25 个评估任务；已发布的测试切分在 Hugging Face 上，含候选计划、逐计划延迟与等价标签。审计指出，独立复跑时应把快查询子集与总耗时分开报告，同时与当前统计基线和陈旧基线对比，并把模板未命中与刷新工作与缓存执行分开度量；论文说明了这些区分为何重要，但未证明同一门控或加速能迁移到另一引擎或工作负载。
- [nl2sql.ai 报道（12/8）](https://nl2sql.ai/news/samyama-cost-gated-query-planner-oltp-template-pinning)

## 论文 / arXiv

### 13. Credit Without Context：公开执行准确率会高估检索式 text-to-SQL，作者提出 GEX（arXiv:2612.11688，12/8 批次，首投 12/7）

检索式 text-to-SQL 里，检索器、表预算与生成器在公开基准上按执行匹配（EX）比较：生成的查询是否返回与参考相同的行。该研究指出，当模型不能依赖熟悉的表名与键值、尤其检索不完整时，公开基准的 EX 会高估性能。在一份把数据库与表名遮蔽、标识符键重映射的 BIRD 副本上，模型用同一批检索到的表写出新查询：公开 EX 对 Claude Sonnet 5.5 高估执行匹配 10.0 个百分点、对 GPT-5.4 高估 2.9 个百分点（全部条件）；在不完整的 top-5 检索上，高估分别为 40.0 与 14.0 个百分点。超出的部分大多来自读取了未展示的表、或使用原始标识符值的查询。作者提出 GEX（grounded execution match），根据保存的 SQL 计算：仅当查询只读取已展示的表或证据中提到的表时才保留匹配。
- [arXiv:2612.11688](https://arxiv.org/abs/2612.11688)

### 14. 阿里云 DMS：agent 原生数据库访问治理网关（arXiv:2612.10717，12/8 批次，首投 12/7）

AI agent 越来越多地查询与修改企业数据库，访问治理须覆盖上下文检索、SQL 验证与执行。现有工具或执行权限、或拦截不安全请求，但很少引导 agent 的下一步、在确认或批准后复查策略，或以结构化形式报告运行时限制。该研究介绍阿里云数据管理服务（DMS）的一个扩展，在四个阶段治理数据库访问：agent 认证、安全生成、SQL 验证循环与安全执行。DMS 认证 agent、解析请求所绑定用户的权限，只暴露获授权的 schema 元数据、来自 DataWiki 的业务知识与适用的策略提示，供 SQL 生成使用；对每条 SQL 操作，检查语法、执行计划、权限与治理规则，并返回四种处置动作之一。
- [arXiv:2612.10717](https://arxiv.org/abs/2612.10717)

### 15. 字节跳动契约引导大数据 agent：证据、计划与结果契约（arXiv:2612.10222，12/8 批次，首投 12/7）

大数据 agent 须区分合理的诊断与有依据的原因、区分一次成功的工具调用与已完成的任务。该研究介绍部署在字节跳动的一个领域专用 agent，通过源自版本化领域知识的证据、计划与结果契约做这些区分。为给检查提供依据，引擎感知适配器保留有界观测及其来源；条件关联的反馈把缺失的证据导向采集、把有缺陷的主张或计划导向有界修订；限定范围的人工决策授权产生影响的操作、或裁决符合政策的未解决检查；只有结果谓词决定任务是否闭合。在同一生命周期内，agent 把大语言模型生成的计划用 Pacta 表达——一种领域专用语言，其编译器在类型化 schema 与可信度量、维度下把计划确定性地降为 SQL。
- [arXiv:2612.10222](https://arxiv.org/abs/2612.10222)

### 16. BranchBenchV2：面向 agent 数据工作负载的数据库分支基准（arXiv:2612.09305，12/8 批次，首投 12/6）

自主 agent 在执行任务时越来越多地修改数据库：探索替代行动路线、做推测性修改、可能引入错误。这些行为产生了以管理替代数据库状态为中心的工作负载，对现有系统提出新要求、也推动新的数据管理架构；传统基准大多假设数据库只有一个演进状态，难以评估这类工作负载或指导支持它们的系统开发。BranchBenchV2 是面向 agent 工作负载的数据库分支基准：一个通用的类 Git API 在全部被评估后端上暴露分支与数据操作；端到端宏基准实例化六个有代表性的场景，覆盖 agent 训练、上下文管理、多智能体协作、软件开发、故障恢复与数据管道。
- [arXiv:2612.09305](https://arxiv.org/abs/2612.09305)

### 17. TriviumDB：面向 agent 数据工程的嵌入式存储引擎（arXiv:2612.11517，12/8 批次，首投 12/7）

长期运行的自主 agent 在稠密 embedding、文档属性、稀疏文本与实体关系图之间维护不断演进的记忆；应用协调各自独立的向量、文档与图存储时，每次检索都要跨 API 边界、每种存储各自管理恢复与内存预算。TriviumDB 是嵌入式 Rust 存储引擎，在单一 NodeId 身份、共享预写日志与 64 KiB 对齐的索引容器之下统一向量、图、稀疏文本与文档存储；配有热端 QuIVer SM-L2 路由与可选的居中 INT8 SSD 重排、TQL 流水线、有界 Cascades 物理规划器、原子文件组检查点，以及在共置存储间预留维护内存的共享 ResourceRuntime。评测在 Cohere-100K（768 维）与 LongMemEval-S 上进行，使用留出查询与 Linux cgroup v2 上限。
- [arXiv:2612.11517](https://arxiv.org/abs/2612.11517)

### 18. SWAN-AISQL：用关系技术做高效语义查询执行（arXiv:2612.10198，12/8 批次，首投 12/7）

语义 AISQL 查询越来越多地用于大规模分析多模态数据，把关系算子与语义算子结合，语义算子向大语言模型端点发请求；因此在语义查询中模型推理主导执行成本，尤其当计划重复请求、或评估了随后被算子丢弃的输入时。SWAN-AISQL 是以 DuckDB 扩展实现的查询引擎：规划时优化器用半连接归约、limit 下推与语义过滤器上拉，把推理限制在能通过关系操作存活的行上；执行时 AIMaps 对每个语义算子按去重后的输入只求值一次、并在行间共享答案；对语义连接，因式化表示让引擎在物化连接元组前、用共享答案剪掉候选匹配。
- [arXiv:2612.10198](https://arxiv.org/abs/2612.10198)

## 今日回顾

Google Cloud 12 月 8 日发布 BigQuery 数据代理 CI/CD 蓝图：代理配置存入 Git，经 Cloud Build 在 DEV、STG、PRD 间推广，并在 Agent Registry 注册供多智能体发现。Wren 0.18.1（12 月 7 日）对经 CTE 与派生表放大的聚合加警示，回归测试中三行交叉连接把 1,550 的合计变成 4,650。AWS 12 月 7 日发布 Copilot 到 Quick 的迁移指南，指令可原文迁移、访问权限须重建。澳大利亚联邦银行与 AWS 的 12 月 7 日案例研究称血缘代理 CommDataIQ 的影响分析耗时减少逾 50%，模型只拿到邻近实体与汇总。Simon Willison 12 月 7 日发布 Datasette Advent 第 7 天，讲 LLM 命令行工具的推理显示与 OpenAI 兼容端点。ThoughtSpot Cloud 26.12.0.cl 让 Spotter 可搜历史对话、推推荐追问，管理员可监控用量。Azure Databricks 12 月 7 日起默认开启 Genie 的公开网络搜索，UDF 血缘 GA、个人访问令牌自动收窄范围 GA；Unity Gateway 的追踪 beta 显示需人工批准的 MCP 工具调用先返回 HTTP 200。Snowflake 12 月 8 日预览 Cortex Code 云沙箱的 HTTP 规则。Samyama 的成本门控规划器在 100 查询工作负载上比陈旧统计基线快 9.65 倍。arXiv 12 月 8 日批次有 Credit Without Context（公开 EX 对 Claude Sonnet 5.5 高估 10.0 个百分点，提出 GEX）、阿里云 DMS 代理原生网关、字节跳动契约引导大数据 agent、BranchBenchV2、TriviumDB 与 SWAN-AISQL。

本期检索范围内，OpenAI、Anthropic、Salesforce/Tableau、Microsoft、Oracle、SAP、IBM、Palantir、Meta 12 月 7 日至 12 月 8 日无数据代理相关新发布；阿里云（除上述 DMS 论文外）、火山引擎、腾讯云、百度智能云、网易智企、华为云、京东云、Aloudata、AskTable、数花智算、数势科技、帆软、思迈特 Smartbi、观远数据、Kyligence、衡石科技 12 月 7 日至 12 月 8 日无数据代理相关新发布；Hex 12 月本月尚无新版本，Sigma、Omni、AtScale、Alation、Atlan、DataHub、Collibra、Monte Carlo、Cube、dbt Labs 12 月 7 日至 12 月 8 日无数据代理相关新发布；WrenAI 除 0.18.1 外、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL、Apache Gravitino 12 月 7 日至 12 月 8 日均无实质新版本；Spider 2.0、DABstep、DAComp 12 月 7 日至 12 月 8 日无新动态，BIRD 总榜 12 月 7 日至 12 月 8 日无新增提交；Hugging Face Papers 12 月 8 日榜单未见与主题直接相关的新论文；arXiv cs.DB 12 月 8 日批次已逐篇核实，cs.IR 12 月 8 日批次与 cs.AI、cs.LG 12 月 7 日批次按关键词检索未见直接相关新论文（除已收录的 Credit Without Context 外）；社交媒体层本期未见可核实的数据代理新内容。
