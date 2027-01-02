---
layout: post
title: "Data Agent Daily — 2027-01-02"
author: dad
date: 2027-01-02
image: "assets/images/covers/2027-01-02.svg"
description: "Data-Analysis-Agent 1.7.2 之前版本被曝未授权远程代码执行漏洞 CVE-2026-163973（CVSS 9.8）：未认证调用方可注册 stdio MCP 服务器并以应用用户身份执行命令，修复版为 1.7.2。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Data-Analysis-Agent 1.7.2 之前版本被曝未授权远程代码执行漏洞 CVE-2026-163973（CVSS 9.8，1 月 2 日安全简报收录）：未认证调用 `POST /api/mcp/servers` 即可注册 stdio MCP 服务器并以应用用户身份执行 shell 命令；同版修复 SSRF 漏洞 CVE-2026-163974（CVSS 5.8），修复版为 1.7.2。
- LuthorSQL-7B 1 月 2 日向 BIRD 提交 72.11% 隐藏测试执行准确率的更新行（nl2sql.ai 报道）：较榜面现行 68.19% 高 3.92 个百分点，PR 未合并、榜单未更新；该运行每题编译 32 个 SQL 候选。
- AutoResearch-SQL 论文 1 月 2 日被报道：智能体以每轮 384 GPU 小时微调 Gemma 4 12B，刚性执行评分最高的两个计划后模型反而不如原模型；允许中途改计划的四个智能体全部取得增益，一个智能体三轮后 BIRD-dev 准确率由 65.25% 升至 69.10%。
- Incube 1 月 1 日核查十个开源数据分析仓库：十个均未归档、且在 1 月 1 日前四天内有代码推送；Vanna 已归档、PandasAI 自 2025 年 10 月起无代码推送；文中提醒自托管 Metabase 58–63 版须升级修复 CVE-2026-72898（10 分）。
- Medium 作者 Lonnell Branch 1 月 2 日刊文汇总 12 月六家厂商的智能体分析发布，并引 EMNLP 2026 Findings 的 BIRD-Ent 与 Spider-Ent：最佳单次系统在 BIRD-Ent 得 39.1%、Spider-Ent 得 60.5%，给金标模式与文档后 BIRD-Ent 最佳仍为 51.8%。
- Uber 员工 Antriksh Sharma 12 月 28 日在多伦多机器学习协会的分享 1 月 2 日被整理成文：企业数据分析智能体以本体加知识图谱承载受治理定义，离线黄金集评测把关入图，检索与调查两个技能分别回答「发生了什么」与「为何变动」；文中数字为自报的耗时量级、无准确率测量。
- arXiv 论文（2608.01260v4）1 月 2 日被报道：无语言模型的 LIME-Rec 在三个 Amazon Reviews 数据集的 12 种数据集—指标组合中均值全部最高，对 GRAM 的 Recall@10 相对提升最高 15.2%；确定性融合的 DART-Rec 在 1,000 名 Beauty 用户上对微调过的 Qwen3-4B 控制器 Recall@10 相对高 16.7%。
- Progress-SQL 论文 12 月 31 日修订、1 月 2 日被报道：以初始 SQL 与最终 SQL 的距离定义多轮修正的步级强化学习奖励，并用子句级诊断树给反馈；作者报告在 BIRD、Spider 及其鲁棒性变体上一致提升。
- TheNextGenTechInsider 1 月 2 日刊文拆解 StarTree 的智能体轨迹分析架构提案：Kafka 作事件日志、Flink 做状态化对账与富集、Iceberg 存历史、StarTree（Pinot）做实时服务；文中注明该提案为 2026 年 11 月厂商博客、无独立基准或生产案例。
- pbi-agent 1 月 2 日发布 v0.91.0：聊天新增会话菜单，可跳转提示词、查找文本、复制对话为 Markdown、打印与整会话分叉，聊天与会话列表共用同一菜单。
- MDPI 期刊《Publications》1 月 2 日刊论文《Orphaned Computational Evidence》：编码 11 家出版与编辑机构的 AI 政策，全部要求披露实质 AI 使用、无一要求智能体产出结果背后的计算记录，作者提出五级委托量表。
- 帆软 FineBI 官网刊《2026 年 Data Agent 产品推荐 TOP5》（厂商自有站点，1 月 1 日至 2 日被收录）：对照 FineBI Cloud、ThoughtSpot Spotter、Snowflake Cortex Analyst、阿里云 DataWorks Data Agent 等产品，文中称对比基于公开资料、不构成采购建议。

## 公司发布 / 官方博客

### pbi-agent v0.91.0 发布：会话菜单与整会话分叉

pbi-agent 于 1 月 2 日发布 v0.91.0。新增功能为聊天中的会话菜单：可跳转到某条提示词、查找文本、把对话复制为 Markdown 或打印，并可从会话菜单整会话分叉、无需先选某条回答；聊天与会话列表共用同一菜单，列表不再单独提供聊天中已有的操作。文档方面，新落地页为 pbi-agent.com，文档迁至 doc.pbi-agent.com，并新增带图例的 Interactive Mode 与 Visuals 页面。（来源：pbi-agent 官方文档，2027-01-02）[原文](https://doc.pbi-agent.com/changelog/v0.91.0)

### 帆软官网刊 Data Agent 产品 TOP5 对比

帆软 FineBI 官网刊《2026 年 Data Agent 产品推荐 TOP5：国内外主流企业级分析 Agent 全维度对比》（厂商自有站点，1 月 1 日至 2 日被收录）。文中把 ChatBI 与 Data Agent 的分界写为可信问数、主动分析与场景落地三项，榜单含 FineBI Cloud（BI 原生升级）、ThoughtSpot Spotter（搜索式分析）、Snowflake Cortex Analyst（云数据底座原生）、阿里云 DataWorks Data Agent（数据治理平台原生）等，并按固定维度逐一剖析、给出横向对比与分场景选型建议；文末声明产品信息与对比结论基于公开资料及各产品官方披露整理、不构成采购或投资建议，建议企业在正式选型前结合自身数据环境做实际验证。（来源：FineBI 官网，2027-01-01 至 2027-01-02 收录）[原文](https://www.finebi.com/ai%e6%95%b0%e6%8d%ae%e6%99%ba%e8%83%bd/2026-%e5%b9%b4-data-agent-%e4%ba%a7%e5%93%93%e6%8e%a8%e8%8d%90-top5%ef%bc%9a%e5%9b%bd%e5%86%85%e5%a4%96%e4%b8%bb%e6%b5%81%e4%bc%81%e4%b8%9a%e7%ba%a7%e5%88%86%e6%9e%90-agent-%e5%85%a8%e7%bb%b4%e5%ba%a6)

## 新闻网站

### Data-Analysis-Agent 未授权 RCE 漏洞 CVE-2026-163973，CVSS 9.8

1 月 2 日安全简报收录 Data-Analysis-Agent 的两个漏洞。CVE-2026-163973（Critical，CVSS 9.8）：1.7.2 之前版本接受未认证的 `POST /api/mcp/servers` 请求，调用方可注册 stdio MCP 服务器，例如注册白名单解释器 `python3 -m webbrowser` 并配恶意 `BROWSER` 环境变量，从而以应用用户身份执行 shell 命令，即任何能触达该服务的人可获得远程代码执行。同一修复版另修复 CVE-2026-163974（Medium，CVSS 5.8）：`api/system.py` 的 `proxy_image()` 中 `GET /api/proxy-image` 会为未认证调用方抓取回环、私有与链路本地地址，包括云实例元数据端点。两个漏洞的修复版均为 1.7.2。（来源：My2Cents AI Security News，2027-01-02）[原文](https://www.my2cents.ai/news/2027-01-02-security/)

### LuthorSQL-7B 提交 BIRD 72.11%，榜面仍为 68.19%

nl2sql.ai 1 月 2 日报道：LuthorSQL 团队请求 BIRD 以一个 7B 运行替换其 Single Trained Model 条目，该运行在 1,789 道隐藏测试题上执行准确率 72.11%，1 月 2 日的 PR 称该分数来自 BIRD 团队 12 月 31 日的邮件；截至 1 月 2 日 12:45 UTC，PR 仍开放未合并，BIRD 榜面 Single Trained Model 表仍显示 10 月 22 日的 LuthorSQL 条目 68.19%，3.92 个百分点是提交分与榜面分之差、不是名次变化。PR 另报简单题 79.98%、中等题 69.19%、挑战题 51.58%，以及全部 1,534 道开发题 67.28%（开发分不计入测试总分）。提交使用一个 7B 基座加一个 LoRA 适配器，但自一致性标记为「Many」、每题编译 32 个 SQL 候选；11 月预印本的 68.03% 独立隐藏测试结果配 0.84 秒/题，该时延不适用于本次 72.11% 提交，PR 未报本次运行时延。（来源：nl2sql.ai，2027-01-02）[原文](https://nl2sql.ai/news/luthorsql-7b-bird-7211-submission-candidate-budget)

### Incube 核查十个开源数据分析仓库：Vanna 已归档

Incube 1 月 1 日刊文核查十个 GitHub 数据分析仓库（dlt、DuckDB、ClickHouse、Polars、dbt、Cube、marimo、Apache Superset、Metabase、WrenAI）：十个均存在、未归档，且每个在 1 月 1 日前四天内有代码推送。文中按采集、存储、定义、探索、问答五层归类，并引两项 2026 年测试：dbt Labs 用 11 道业务题各跑 20 次，Claude Sonnet 4.6 自写 SQL 得 90.0%、用语义层得 98.2%，GPT-5.3 Codex 由 84.1% 升至 100%；另一预印本用 100 道题测三个模型，仅给数据库结构时得 45.5%–50.5%，加一份 4 KB 定义文件后升至 67.7%–68.7%。文中提醒：自托管 Metabase 58–63 版须升级到修复版（如 0.63.5），其漏洞 CVE-2026-72898 评 10 分、2026 年 8 月已被用于攻击 Metabase 自有云服务；被排除的 Vanna（2.38 万星）仓库已归档，PandasAI（2.40 万星）自 2025 年 10 月起无代码推送。（来源：Incube，2027-01-01）[原文](https://incube.club/blog/top-github-repos-data-analytics)

### Medium 汇总 12 月六家智能体分析发布，引 BIRD-Ent 39.1%

Lonnell Branch 1 月 2 日在 Medium 刊文，逐日列出 12 月六家厂商的智能体分析发布：12 月 1 日 ThoughtSpot Analytics Harness、12 月 2 日 Dataiku Cobuild Insights、12 月 9 日 Modern Data Dash、12 月 10 日 Microsoft Agentic Analytics Launcher、12 月 11 日 Salesforce 面向 Tableau Next 的 Proactive Intelligence、12 月 22 日 dbt Charts。文中引 EMNLP 2026 Findings 的企业版基准 BIRD-Ent 与 Spider-Ent（每题 4,000 列以上、支撑文档最高 150 万 token）：最佳单次系统 BIRD-Ent 39.1%、Spider-Ent 60.5%，由学术开发集到企业版分别低 20.5 与 24.2 个百分点，给金标模式与金标文档后 BIRD-Ent 最佳仍为 51.8%；文中另引 VLDB 专家审计称 BIRD Mini-Dev 标注错误率 52.8%、Spider 2.0-Snow 62.8%，重打分使榜单名次变动最高九位。作者声明 LinkedIn 与 X 数字来自 Google 索引首页、非平台全量，39.1% 为同行评审结果。（来源：Medium，2027-01-02）[原文](https://medium.com/@lonnellbranch/agentic-analytics-has-a-39-accuracy-problem-bda79a90b47a)

### Uber 数据分析智能体分享被整理：本体加知识图谱

PostSingularity Institute 1 月 2 日整理 Uber 员工 Antriksh Sharma 12 月 28 日在多伦多机器学习协会的 21 分钟分享。分享把企业数据分析智能体的问题分为「发生了什么」的检索类问题与「为何变动」的根因类问题，后者依赖前者先答对；架构为人口管线构建本体与知识图谱、离线黄金集评测把关入图内容、智能体含检索与调查两个技能、在线 LLM 评判真实轨迹、专家驱动学习环重构并复验图谱。本体承载受治理定义、别名与团队/地区变体，图谱把语义概念连到列、表、血缘与连接键，并带方向与强度的指标间影响边；检索环节分解问题、强制澄清歧义实体、遵守分区与访问约束并返回所执行查询。整理文同时指出：分享未给模型选择、阈值、数据集规模、错误率与前后准确率，示例明确标注为假设，耗时数字为自报量级（单次调查由小时级到分钟级、根因由天级到小时级）。（来源：PostSingularity Institute，2027-01-02 整理，分享 2026-12-28）[原文](https://postsingularityinstitute.com/en/syntheses/UCvfUFYIYTbTgxKQNGc2zoqQ_t8d8idoKJVw/)

### StarTree 轨迹分析架构提案被拆解：四组件分工

TheNextGenTechInsider 1 月 2 日刊文拆解 StarTree 的智能体轨迹分析架构提案。提案把处理拆为四部分：Apache Kafka 作持久事件日志（大提示与补全正文写对象存储），Apache Flink 做状态化处理（迟到与乱序事件对账、补 token 数与成本、把轨迹树拍平为带 trace_id 与 parent_observation_id 的行），Apache Iceberg 存开放格式历史数据，StarTree（基于 Apache Pinot）做实时点查与聚合服务；Flink 对每条观测恰好处理一次，同一份完整记录扇出到服务与存储两层。文中注明：该提案为 StarTree 产品副总裁 2026 年 11 月的厂商博客，无独立基准或生产案例，相对调优后 ClickHouse 的优势为厂商主张，提案未量化 Langfuse v3 的具体规模限制。（来源：TheNextGenTechInsider，2027-01-02）[原文](https://www.thenextgentechinsider.com/posts/separating-event-processing-storage-and-serving-for-agent-trace-analytics-at-scale)

## 论文 / arXiv

### AutoResearch-SQL：允许改计划的四个智能体全部取得增益

arXiv 论文 AutoResearch-SQL 1 月 2 日被 Hamidun News 报道。研究先让 13 个 LLM 写模型改进方案并评分，再比较六个智能体，各以 384 GPU 小时预算微调 Gemma 4 12B，增益在 BIRD-dev 上以相同推理设置与原模型对比。刚性执行时，评分最高的两个方案产出的模型不如原模型；允许按实际成本与验证结果修订实验时，该模式下测试的四个智能体查询执行准确率全部超过各自原模型（贪心解码）。第三个实验中，一个智能体拿到 BIRD-dev 前几轮结果与错误分析后同时改训练与答案生成方式，三轮后最终准确率由 65.25% 升至 69.10%；报道注明该分数在同一 BIRD-dev 上测得、增益未必迁移到新题，且摘要未给每个智能体的增益与运行成本。（来源：Hamidun News 引 arXiv cs.CL，2027-01-02）[原文](https://news.hamidun.com/en/news/22098/ai-agents-improve-sql-models-more-reliably-when-they-can-cha)

### 无语言模型推荐器审计：LIME-Rec 与 DART-Rec

arXiv 论文（2608.01260v4）1 月 2 日被 Data Mining Wire 报道，提出「恢复式机制审计」：在相同信息与评测条件下，独立方法能否不用被怀疑多余的机制达到同一排序准确率，场景为单轮下一物品排序。生成式推荐侧的 LIME-Rec 融合序列行为、协同过滤与离线语义文本嵌入、服务时无自回归解码，在 Amazon Reviews 的 Beauty、Toys、Sports 三个数据集上 12 种数据集—指标组合均值全部最高，对语言模型生成式推荐器 GRAM 的 Recall@10 相对提升最高 15.2%。智能体推荐侧的 DART-Rec 去掉语言模型工具控制器、用确定性融合与固定专家选择，在 1,000 名 Beauty 用户、相同候选与专家分下，Recall@10 相对高过专为模仿融合排序微调的 Qwen3-4B 控制器 16.7%；工具调用上限为两次时，固定专家选择在 18 组比较中的 17 组对每位用户与语言模型控制器的 Hit@10 结果一致。作者把结论限定于所评测的单轮排序条件，LIME-Rec 代码已公开。（来源：Data Mining Wire 引 arXiv:2608.01260v4，2027-01-02）[原文](https://dataminingwire.com/articles/two-no-llm-recommenders-match-language-model-rankers-on-amazon-benchmarks)

### Progress-SQL 修订版：多轮修正的步级奖励

Shihao Zhang 的 Progress-SQL 论文 2026 年 6 月 5 日提交 arXiv、12 月 31 日修订 v2，1 月 2 日被 Data Mining Wire 报道。该框架不用单个终局奖励，而是以初始 SQL 与最终 SQL 的距离定义改进奖励；Oracle 引导诊断树把 SQL 分解为子句级结构画像、对照参考答案给出下一轮可用的诊断反馈，奖励融合结构对齐与词面对齐两个信号；另有进展时延奖励（越早答对得分越高）与执行状态奖励（鼓励从无效 SQL 恢复）。作者报告在 BIRD、Spider 及 Spider 鲁棒性变体上一致提升，且鲁棒集增益未以主集为代价；v2 修订版 889 KB，arXiv 页所列代码与工件链接在报道时仍在解析中。（来源：Data Mining Wire 引 arXiv，修订 2026-12-31，报道 2027-01-02）[原文](https://dataminingwire.com/articles/progress-sql-rewards-each-fix-not-just-the-final-query)

### 《Publications》论文：11 家机构无一要求计算记录

MDPI 期刊《Publications》2027 年第 15 卷第 1 期第 2 篇于 1 月 2 日刊出论文《Orphaned Computational Evidence: Why Agentic AI Requires More than Disclosure》（韩国启明大学图书情报学系）。研究编码 11 家目的性选取的出版、学会、编辑机构与预印本服务器的 AI 政策（COPE、ICMJE、六家出版商、两家学会、arXiv）：全部要求披露实质 AI 使用，除 IEEE 外均声明作者对受影响内容负责，但无一要求智能体实际执行的代码、运行记录、运行环境或环境外验证，三家仅在边界条款触及记录或验证。作者把无法经可检索链条连回输出文件、执行代码、任务规格、运行环境与输入数据的已报告结果定义为「孤儿计算对象」，导出证据链的七个断裂点与托管/本地执行的十一个区分维度，并提出把智能体角色与文档要求挂钩的五级委托量表。（来源：MDPI Publications，2027-01-02）[原文](https://www.mdpi.com/2304-6775/15/1/2)

## 社交媒体

今日无可核实的新内容：X、Instagram、Facebook、LinkedIn、Reddit 等社交平台在 1 月 1 日至 1 月 2 日窗口内未见与数据代理直接相关、且能回到原文核实的新发布；Medium 文中引用的 Reddit 与 LinkedIn 数字为作者对 12 月帖子的检索统计，已在新闻网站一节按其口径收录。

## 今日回顾

今日条目包括：Data-Analysis-Agent 未授权远程代码执行漏洞 CVE-2026-163973（CVSS 9.8）与修复版 1.7.2；LuthorSQL-7B 提交 BIRD 72.11%、榜面仍为 68.19%；AutoResearch-SQL 中允许改计划的四个智能体全部取得增益；Incube 核查十个开源数据分析仓库并提醒 Metabase 升级、Vanna 已归档；Medium 汇总 12 月六家智能体分析发布并引 BIRD-Ent 39.1%；Uber 数据分析智能体分享被整理；无语言模型推荐器 LIME-Rec 与 DART-Rec 的审计结果；Progress-SQL 修订版公布步级奖励；StarTree 轨迹分析四组件架构提案被拆解；pbi-agent v0.91.0 发布；《Publications》论文编码 11 家机构 AI 政策；帆软官网刊 Data Agent 产品 TOP5 对比；社交媒体今日无可核实的新内容。元旦窗口供给偏薄，本期以可核实条目为准，未以旧闻或弱相关条目凑数。
