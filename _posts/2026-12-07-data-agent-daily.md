---
layout: post
title: "Data Agent Daily — 2026-12-07"
author: dad
date: 2026-12-07
image: "assets/images/covers/2026-12-07.svg"
description: "Apache Gravitino 12 月 7 日发布 2.0.0：从统一元数据目录升级为语义与治理底座，新增业务语义层与基于标签的行列级访问控制。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Apache Gravitino 12 月 7 日发布 2.0.0：自 1.3.0 起 86 位贡献者提交 1,300+ commits，从统一元数据目录升级为语义与治理底座，新增业务语义层与基于标签的行列级访问控制。
- SchemaGate v1.25.0（12 月 6 日）开始从 agent 实际跑过的查询中学习，BIRD dev 表覆盖率从 88.5% 升至 92.0%，并新增带签名密钥的 answer receipts。
- Simon Willison 12 月 6 日发布 Datasette Advent 第 6 天：Datasette Apps 插件可在 Datasette 内运行 HTML+JS 自定义应用，在沙箱中受控访问所挂数据库。
- Kestrel-SQL（DeepSeek-V4.1-Flash）在 BIRD Mini-Dev 上报 84.27%，1,500 题答对 1,264 道，其中 6 道 MySQL 参考 SQL 超时被计为错误。
- BIRD 总榜 12 月 7 日新增 Terno Agent（76.36%）与 RePO-SQL Preview（72.33%）两项公开提交。
- Alation 12 月 4 日访谈中某硬件厂商高管称，其需求规划 agent 每周汇总预测与实际订单差异供数十名规划师复核，但不提修改建议。
- Customer.io 12 月 2 日发布的功能允许把 agent 生成的图表存为可刷新报告，但 Query 与 Custom SQL 报告首次需手动 Refresh 才会运行。
- GoodData 12 月 3 日云更新为 A2A 协议增加任务取消与事件流重连，断线客户端可接回原任务而非重问。
- ThoughtSpot 12 月发布说明称公式变量现支持用户＞组＞Org 的解析优先级，但其 REST API 文档仍称公式变量端点不支持 BOOLEAN 与 USER_GROUP。
- VISTA（12 月 7 日基准审计）：验证百万向量索引证书用 20.27 秒，制作证书耗时 11.64 小时。
- Sirius 向量连接测试（12 月 7 日）：MS MARCO-10M 上 100 万探查行时分区连接总耗时 13.7 秒，GPU IVF-SQ 索引嵌套循环连接为 242 秒；最小批量下预建索引探查仅 1.4 秒胜出。
- Databricks 11 月 30 日 beta 允许把度量视图发布为 Power BI 语义模型，但部分度量可能因输入字段缺失而被丢弃。
- Snowflake 12 月 1 日把连接器看板迁移预览扩展到 Azure，固定 Tableau 筛选器会被写入 tile 的 SQL。
- dbt State 插件现要求 dbt 1.9 及以上版本，1.9–1.12 用插件，1.13、v2 与 dbt platform 原生内置 State。
- Plasmod（arXiv 12 月 7 日批次）：面向 agent 的原生数据库，把运行活动记为因果链接事件并物化为记忆、状态、产物等类型化对象，代码已开源。
- 企业 MCP 工具发现排序研究（arXiv 12 月 7 日批次）：3,021 个工具的生产网关上，有界个性化把 Hit@1 从 36% 提到 74%，LLM 重排再提到 86%。
- BAD（arXiv 12 月 7 日批次）：生成式推荐的回溯解码框架，四数据集三骨干上平均优于 SOTA 基线 4.44%，并经工业平台在线 A/B 验证。
- 阿里云开发者社区 12 月 7 日一篇用户投稿给出 ChatBI 上线前的数据集、行级权限与责任人核对清单。

## 公司发布 / 官方博客

### 1. Apache Gravitino 发布 2.0.0：从统一元数据目录升级为语义与治理底座（GitHub Release 12/7）

Apache Gravitino 12 月 7 日发布 2.0.0，项目方称这是项目历史上最大的一次跨越：自 1.3.0 起 86 位贡献者提交 1,300+ commits，把 Gravitino 从统一元数据目录升级为人和 AI agent 共同使用的语义与治理底座。新增的业务语义层由五部分组成：域（按 Finance、Sales 等业务领域组织数据资产）、业务术语表（术语带统一定义、负责人与评审状态）、知识库文章（指标算法与数据集注意事项等长文知识）、语义模型（把指标定义做成一次定义、多处复用的精确模型）与本体（Customer、Order 等业务概念及其关系），语义模型与本体通过开放的 Apache Ossie（孵化中）规范以 YAML 或 JSON 导入导出。治理改为以标签为单位：策略挂在标签上并沿元数据树生效，标签可带值（如 `data_domain=finance`）；实验性的行列级访问控制新增行过滤与列掩码两种策略类型（如只显示电话后四位），仅缩小可见范围、不授予访问权限，由实验性 Iceberg REST 服务端到端执行。Lance 数据集纳入与 Iceberg 表相同的访问控制；表维护改为常驻策略驱动服务（压缩、快照过期、孤儿文件清理），新增 Kubernetes 作业执行器；另有 Secrets/KMS、Iceberg V3（variant、geometry/geography、纳秒时间戳）与 Spark 4.0/4.1、Flink 2.1/2.2、Trino 479–483 支持。
- [GitHub Release v2.0.0](https://github.com/apache/gravitino/releases/tag/v2.0.0)

### 2. SchemaGate v1.25.0：从 agent 实际跑过的查询中学习（GitHub Release 12/6）

SchemaGate v1.25.0 于 12 月 6 日发布，服务器开始从 agent 实际跑过的查询中学习：15 分钟内同一调用者的查询按问题记忆，可用 `SCHEMAGATE_LEARN_FROM_RUNS=0` 关闭；记忆表改为叠加在 top_k 排名之上而不再占位。维护者报告：在 BIRD dev 上，「所需表全在选中集内」的比例从 88.5% 升至 92.0%（77 条记忆查询），385 条记忆查询时为 94.1%。同版新增带签名密钥的 answer receipts：盐化 SHA-256 审计记录，可验证日志与返回行未被篡改。nl2sql.ai 12 月 6 日的跟进指出，这次复跑用的是参考 SQL 而非真实用户写的查询，测的是表覆盖、不是答案准确率。
- [GitHub Release v1.25.0](https://github.com/ashishsinha1602/schemagate/releases/tag/v1.25.0)
- [nl2sql.ai 报道（12/6）](https://nl2sql.ai/news/schemagate-memory-table-coverage-bird-replay)

### 3. Simon Willison 发布 Datasette Advent 第 6 天：Datasette Apps（Simon Willison 博客 12/6）

Simon Willison 12 月 6 日发布 Datasette Advent 第 6 天视频，介绍 Datasette Apps 插件：可在 Datasette 内运行的 HTML+JS 自定义应用，能在沙箱中受控访问所挂数据库执行查询，并以 iNaturalist 鹈鹕观测数据做了仪表盘演示。这是与上一期头条 Datasette Agent（第 5 天）不同的插件与功能。
- [Simon Willison 原文（12/6）](https://simonwillison.net/2026/Dec/6/datasette-apps/)
- [演示视频（YouTube）](https://www.youtube.com/watch?v=nOL3aDkAjZg)

## 新闻网站

### 4. Kestrel-SQL 在 BIRD Mini-Dev 上报 84.27%（nl2sql.ai 12/7）

Kestrel-SQL（基于 DeepSeek-V4.1-Flash）在 BIRD 2026-10-28 Mini-Dev 上执行准确率 84.27%（1,264/1,500），其中 6 道 MySQL 参考 SQL 超时被计为错误，放宽超时后诊断分为 84.60%。提交方公开了全部 1,500 条预测，生成系统未开源。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/kestrel-sql-bird-mini-dev-mysql-reference-timeouts)

### 5. BIRD 总榜新增 Terno Agent（76.36%）与 RePO-SQL Preview（72.33%）（nl2sql.ai 12/7）

BIRD 官方总榜 12 月 7 日新增两项公开提交：Terno Agent 测试执行准确率 76.36%（与 DataSpace-Text2SQL 并列），RePO-SQL Preview（Qwen3.5-9B 的 SFT+RL 检查点）为 72.33%，其另行公布的 68.58% Dev24 分数未经过 held-out 验证。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/bird-terno-repo-sql-overall-open-submissions-december-5)

### 6. Alation 访谈：某硬件厂商的需求规划 agent 已投产，只做预测与订单对比、不提修改建议（nl2sql.ai 12/7，访谈原文 12/4）

Alation 12 月 4 日访谈中某供应链高管称，一家未具名硬件制造商的规划 agent 每周按产品、客户、地区汇总预测与实际订单的差异，供数十名需求规划师复核，但不推荐如何修正预测；解释修正原因仍是未解决的难题。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/alation-hardware-demand-planning-agent-forecast-bookings-human-review)

### 7. Customer.io 允许把 agent 生成的图表存为可刷新报告（nl2sql.ai 12/7，功能发布于 12/2）

Customer.io 12 月 2 日发布的功能允许把分析 agent 对话中基于查询生成的图表存为工作区报告，但 Query 与 Custom SQL 报告首次需手动 Refresh 才会运行，且同一工作区有查看权限的成员均可打开。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/customerio-saved-reports-refresh-workspace-viewers)

### 8. GoodData 允许 A2A 客户端重连正在运行的分析任务（nl2sql.ai 12/7，更新发布于 12/3）

GoodData 12 月 3 日云更新为 A2A 协议增加任务取消与事件流重连（`tasks/resubscribe` / `tasks/cancel`），断线客户端可接回原任务而非重问，但重连可能收到重复事件，取消需等当前调用完成才生效。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/gooddata-a2a-resubscribe-duplicate-events-cancel-boundary)

### 9. ThoughtSpot 增加公式变量覆盖（Cloud 26.12.0.cl）（nl2sql.ai 12/7）

ThoughtSpot 12 月发布说明称公式变量现支持用户＞组＞Org 的解析优先级与类型化变量，管理员可在二级 Org 内管理，但其 REST API 文档仍称公式变量端点不支持 BOOLEAN 与 USER_GROUP，存在文档不一致。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/thoughtspot-formula-variables-rls-default-rest-api-check)

### 10. VISTA：在 20 秒内验证百万向量索引证书，制作耗时近 12 小时（nl2sql.ai 12/7，论文首投 12/2）

VISTA 的作者报告，证明一个 8 棵树的向量索引由已提交的 SIFT1M 快照建成耗时 11.64 小时，验证方随后用 20.27 秒检查了 0.20 GiB 的证书；前 10 条受审计查询平均证明耗时 25.65 秒、验证 0.13 秒，10 条均返回与原型明文搜索相同的 top-100 排序。实验用双路 AMD EPYC 9754 服务器（256 物理核、944 GiB 内存）。证书只针对某一快照与构建策略，不证明快照是最新的，也不证明近似搜索找到了精确最近邻。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/vista-sift1m-index-certificate-prover-verifier-cost)

### 11. Sirius 向量连接测试：预建索引在最小批量胜出（nl2sql.ai 12/7）

Sirius 作者在 12 月 7 日 arXiv 列表中报告：MS MARCO-10M 上，100 万探查行、recall@10 不低于 0.90 的目标下，分区连接建索引 4.8 秒、探查 8.9 秒，共 13.7 秒；GPU IVF-SQ 索引嵌套循环连接建索引 101 秒、探查 141 秒，共 242 秒；精确连接准备 3.2 秒、探查 190 秒。1 万探查行时，预建 IVF-SQ 索引探查仅 1.4 秒，分区连接含构建约 3.6 秒。实验用单块 24 GB NVIDIA RTX A5000（限 200 W），报告的是热运行中位数。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/sirius-vector-join-ms-marco-index-build-probe)

### 12. Databricks 度量视图可发布到 Power BI，但可能漏度量（nl2sql.ai 12/7，beta 发布于 11/30）

Databricks 11 月 30 日 beta 允许把 Unity Catalog 度量视图发布为 Power BI 语义模型：维度变列，符合条件的度量转为 DAX 度量。但 Power BI 生成的 SQL 不能调用 Databricks 的 `MEASURE()` 函数，度量须由度量视图 `fields` 中声明的维度列经 DAX 表达式重建；输入字段未声明、依赖被丢弃的度量、或读取度量视图参数的度量都会被丢弃。发布前须在测试工作区核对已发布字段清单，并拿一个可信度量与 Databricks SQL 基线对数；DirectQuery 为默认模式，Unity Catalog 访问控制对其查询生效，Import 模式会把数据拷进模型，控制不适用于导入副本。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/databricks-power-bi-metric-view-missing-dax-measures-canary)

### 13. Snowflake 的 Azure 看板迁移会把固定 Tableau 筛选器写入 tile SQL（nl2sql.ai 12/7，预览扩展至 Azure 为 12/1）

Snowflake 12 月 1 日把连接器看板迁移预览扩展到 Azure（此前仅 AWS）：Cortex Code 可依据 Horizon Catalog 已摄入的元数据，把 Tableau 工作簿或 Power BI 报表重建为 Snowflake 看板，无需导出文件。观众可调的筛选器（如 Tableau 参数、Power BI 切片器）会成为带源默认值的看板控件；固定筛选器（如 Tableau 数据源筛选器）则成为相关 tile 的 SQL 条件；无存储值的筛选器会被跳过并列入摘要。工作流还支持先建语义视图，让看板与 agent 共用度量定义。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/snowflake-azure-dashboard-migration-fixed-filters-tile-sql)

### 14. dbt State 放弃支持 1.7/1.8（nl2sql.ai 12/7）

dbt State 插件现要求 dbt 1.9 及以上版本，据 dbt Labs 12 月发布说明：1.9–1.12 用插件，1.13、v2 与 dbt platform 原生内置 State。升级后不能只看构建变绿就认定复用生效：CLI 用户须在日志中找 State-enabled 信息，dbt platform 作业须在资源日志与 Explain 标签页中确认未变更的表模型是被复用还是被重建。
- [nl2sql.ai 报道（12/7）](https://nl2sql.ai/news/dbt-state-plugin-minimum-19-verify-reuse-after-upgrade)

## 论文 / arXiv

### 15. Plasmod：面向 agent 的原生数据库（arXiv:2612.07772，12/7 批次，首投 12/4）

Plasmod 提出 agent 原生数据库：把智能体的运行活动记为因果链接事件，并物化为记忆、智能体状态、产物等类型化对象，带显式关系与版本；检索索引作为权威规范状态的派生投影维护；四条协同执行链分别负责摄入、记忆演化、查询与证据构建、多智能体协作。查询从规范对象中补水候选结果，返回带版本、关系、来源与策略上下文的可追溯证据。论文在检索性能、异构对象摄入、混合写负载下新鲜度、可见性模式、动态状态维护与事件日志重建上做了评测，代码已开源。
- [arXiv:2612.07772](https://arxiv.org/abs/2612.07772)

### 16. 企业 MCP 工具发现的排序研究：有界个性化与 LLM 重排（arXiv:2612.06553，12/7 批次，首投 12/3）

该研究针对 3,021 个工具的生产级 MCP 网关（255 个 MCP 服务器，205 个活跃）：把个性化加权限制在检索前 20 名、且上限为最佳融合分数的 6%，Hit@1 从 36% 提到 74%；LLM 谓词重排（每候选一问是否相关，再与检索顺序做倒数排名融合）再提到 86%，中位增加延迟 324 毫秒。另有三点工程结论：已知道工具名的 agent 可跳过搜索直接按名解析；工具描述须字节一致，因为客户端按该文本做权限授予与提示缓存键；发现不依赖登录，执行时再返回用户级登录链接。约 29,000 次执行日志显示，搜索后 agent 在 52% 的执行中直接用了第一个搜索结果。
- [arXiv:2612.06553](https://arxiv.org/abs/2612.06553)

### 17. BAD：生成式推荐的回溯解码（arXiv:2612.07775，12/7 批次，首投 12/4）

BAD 提出可插拔的回溯自回归解码框架，用于生成式推荐：四数据集、三骨干上平均优于 SOTA 基线 4.44%，并经工业平台在线 A/B 验证。这是一项生成式推荐方法，而非 agent 本身。
- [arXiv:2612.07775](https://arxiv.org/abs/2612.07775)

## 社交媒体

### 18. 阿里云开发者社区用户投稿：ChatBI 上线前检查清单（12/7）

阿里云开发者社区 12 月 7 日一篇用户投稿文章给出智能问数（ChatBI）上线前的数据集、行级权限与责任人核对清单，内容依据 VeryReport 产品文档整理。这是社区用户自发贡献，非阿里云官方发布。
- [阿里云开发者社区原文（12/7）](https://developer.aliyun.com/article/1794878)

## 今日回顾

Apache Gravitino 12 月 7 日发布 2.0.0，从统一元数据目录升级为语义与治理底座，新增业务语义层与基于标签的行列级访问控制。SchemaGate v1.25.0（12 月 6 日）开始从 agent 实际跑过的查询中学习，BIRD dev 表覆盖率从 88.5% 升至 92.0%。Simon Willison 12 月 6 日发布 Datasette Advent 第 6 天 Datasette Apps，可在 Datasette 内运行 HTML+JS 自定义应用。BIRD 方面：Kestrel-SQL 在 Mini-Dev 上报 84.27%，总榜新增 Terno Agent 76.36% 与 RePO-SQL Preview 72.33%。Alation 访谈中的硬件厂商需求规划 agent 已投产，只做预测与订单对比、不提修改建议。Customer.io 可把 agent 生成的图表存为可刷新报告，GoodData 允许 A2A 客户端重连正在运行的分析任务，ThoughtSpot 增加公式变量覆盖。VISTA 验证百万向量索引证书用 20.27 秒、制作耗时 11.64 小时；Sirius 向量连接测试中预建索引在最小批量胜出。Databricks 度量视图可发布到 Power BI 但可能漏度量，Snowflake 的 Azure 看板迁移会把固定 Tableau 筛选器写入 tile SQL，dbt State 放弃支持 1.7/1.8。arXiv 12 月 7 日批次有 Plasmod、MCP 工具发现排序研究与 BAD。阿里云开发者社区一篇用户投稿给出 ChatBI 上线前检查清单。

本期检索范围内，OpenAI、Anthropic、Salesforce/Tableau、Microsoft、Google Cloud、AWS、Oracle、SAP、IBM、Palantir、Hex、Sigma、Omni、AtScale、Alation（除上述访谈外）、Atlan、DataHub、Collibra、Monte Carlo、Databricks（12 月发布说明最新条目仍为 12 月 4 日）与 Snowflake（发布说明最新条目仍为 12 月 4 日）12 月 6 日至 12 月 7 日无数据代理相关新发布；Meta 12 月 6 日至 12 月 7 日无数据代理相关新发布（其 agent 安全复现仓库与广告推荐长记忆建模与本主题无直接关系）；阿里云、火山引擎、腾讯云、百度智能云、网易智企、华为云、京东云、Aloudata、AskTable、数花智算、数势科技、帆软、思迈特 Smartbi、观远数据、Kyligence、衡石科技 12 月 6 日至 12 月 7 日无数据代理相关新发布；WrenAI、Cube Core、DB-GPT、DeepEye-SQL、Alpha-SQL、ReFoRCE、Chat2DB、Vanna、LAMBDA、Data Interpreter、DeepAnalyze、DocETL 12 月 6 日至 12 月 7 日均无实质新版本；Spider 2.0、DABstep、DAComp 12 月 6 日至 12 月 7 日无新动态；Hugging Face Papers 12 月 7 日榜单未见与主题直接相关的新论文；arXiv cs.DB、cs.IR 12 月 7 日批次已逐篇核实，cs.AI、cs.LG 批次按关键词检索未见直接相关新论文。另有 12 月 3–5 日的 Databricks Genie 子智能体与文件分析、Snowflake 10.44 预览、AtScale BIRD-Interact 榜首等更新因超出约 24 小时窗口未收录。
