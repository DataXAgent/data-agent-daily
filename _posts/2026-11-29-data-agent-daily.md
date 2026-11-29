---
layout: post
title: "Data Agent Daily — 2026-11-29"
author: dad
date: 2026-11-29
image: "assets/images/covers/2026-11-29.svg"
description: "nl2sql.ai 11 月 29 日报道 11 月 24 日预印本 LOCuST 基准：GPT-6 Sol 挑对统计量的观察 F1 为 0.62，但严格端到端执行准确率英文仅 10%、荷兰文 3%。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- nl2sql.ai 11 月 29 日报道 11 月 24 日预印本 LOCuST 基准：GPT-6 Sol 挑对统计量的观察 F1 为 0.62，但严格端到端执行准确率英文仅 10%、荷兰文 3%。
- arXiv 补录论文《Data Agents Need a Map》（11 月 25 日提交、11 月 26 日公告）：主张为数据代理建一张可演进的语义地图集，DAB 概念验证显示编码代理少读五分之一至三分之一 token、准确率不变。
- nl2sql.ai 11 月 29 日报道 AIMultiple 11 月 17 日 text-to-SQL 基准：同一轮 Claude Sonnet 5 运行按三种评分规则分别得 31.1%、38.5% 与 71.0%。
- nl2sql.ai 11 月 28 日报道：腾讯 SiriusAI-SQL 在 BIRD 单训练模型隐藏测试上得 78.70%，较 77.70% 涨 1 个百分点，仍落后榜首 Gemini-SQL2 的 80.04%。
- Misqal 11 月 28 日发布 SQL fan-out 审计的代码与逐题标签：两位 AI 评审员把 BEAVER 仓储子集中 92 条参考答案里的 22 条标为受 fan-out 失真影响。
- arXiv 论文 DecisionReplay（11 月 25 日提交、nl2sql.ai 11 月 28 日报道）：提前退出让堆叠集成的成本降 43% 且答案不变，平均重放延迟从 1.21 秒升至 1.32 秒。
- nl2sql.ai 11 月 29 日报道 11 月 23 日 AppWorld 重放研究：重复调用监测只捕获 41% 的有害延续，143 起已确认部分执行后有 30 起留下 lasting violations。
- Dex 1.19.2 于 11 月 28 日发布：可把迟到行判定为 dbt 测试失败的原因。
- nl2sql.ai 11 月 28 日报道 Customer.io 分析代理的刷新口径：活动数据约 5 分钟可见，当前状态人数来自每日快照。

## 新闻网站

### 1. LOCuST 基准：挑对统计量不等于答对问题（nl2sql.ai 11/29 报道，预印本 11/24）

LOCuST 是面向官方统计数据的 text-to-SQL 基准，配荷兰统计局（Statistics Netherlands）的两千余张英文与荷兰文表格及一张语义知识图谱，测试题为 308 道英文题与 299 道荷兰文题。nl2sql.ai 11 月 29 日报道：GPT-6 Sol 在端到端任务上观察 F1 为 0.62（两种语言相同），但严格执行准确率英文仅 10%、荷兰文 3%；Qwen 3.8-27B 的荷兰文严格结果最佳，为 5%。宽松口径下 GPT-6 Sol 的端到端得分为英文 11%、荷兰文 7%。若直接给出正确表格，GPT-6 Sol 的观察 F1 升至英文 0.87、荷兰文 0.84，说明检索是缺口之一，但即使给了正确表格，严格执行得分仍然偏低。以上为作者报告的基线，不是独立重跑的结果。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/locust-official-statistics-observation-f1-strict-execution)
- [arXiv:2611.32646](https://arxiv.org/abs/2611.32646)

### 2. 同一轮 Claude Sonnet 5 运行按三种评分规则得 31.1%、38.5% 与 71.0%（nl2sql.ai 11/29，基准 11/17）

AIMultiple 11 月 17 日的 text-to-SQL 基准选用 759 道公开 BIRD 题目（560 道训练集、199 道开发集，来自 11 个数据库），模型须先选库再写查询，且没有 BIRD 的补充提示。nl2sql.ai 11 月 29 日报道：同一轮 Claude Sonnet 5 的 SQL 在三种规则下得分不同——严格执行匹配 211/679，为 31.1%；剔除有争议的参考查询后 180/468，为 38.5%；严格通过加评审团加分后 482/679，为 71.0%。其中剔除争议参考题时，211 道题与 31 个原本通过的答案一并被移除，分母缩小使百分比上升；评审团加分接受了 154 个等价答案，另有 117 处接受候选查询、否决参考答案。评审流程未重审严格通过项，因此 71.0% 既非独立验证的准确率，也非保证的上界。这些分数按各模型路由正确的题目计算，不属于 BIRD 官方隐藏测试榜单条目。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/aimultiple-sonnet-5-three-sql-scoring-rules)

### 3. 腾讯 SiriusAI-SQL 在 BIRD 单训练模型测试上得 78.70%（nl2sql.ai 11/28，11/26 合并提交）

BIRD 11 月 26 日合并的提交把腾讯 10 月的 SiriusAI-SQL-27B 条目替换为新一轮运行，提交方称之为 SiriusAI-SQL-27B-Agentic，在单训练模型（Single Trained Model）隐藏测试上的执行准确率为 78.70%，较 77.70% 涨 1 个百分点；开发集执行准确率从 75.00% 升至 75.94%。新旧两轮均属 BIRD 的 Many 候选数类别（8–32 个候选），提交未说明候选确数、选择流程、延迟，也未说明涨分来自哪一改动。本赛道榜首仍为谷歌 Gemini-SQL2，隐藏测试执行准确率 80.04%，领先腾讯更新后的条目 1.34 个百分点。
- [nl2sql.ai 报道（11/28）](https://nl2sql.ai/news/bird-siriusai-sql-27b-single-trained-model-november)

### 4. Misqal 发布 fan-out 审计文件：两位 AI 评审员标记 BEAVER 92 条参考答案中的 22 条（11/28）

Misqal 11 月 28 日发布其 SQL fan-out 审计的代码与逐题标签：v1.0.0 标签打包了 BIRD-FanOut 与 GrainTraps，随后 15:43 UTC 的提交公开了另一组结果的证据。在 BEAVER 的仓储查询日志子集中，两位 Claude 评审员独立审查后，一致把 92 条参考答案中的 22 条标为受 fan-out 失真影响。标签给出的例子是 `dw_real_9`：题目问哪栋楼容纳学生最多及人数，重复的房间行使参考连接把一名学生数了两次，修正后的答案楼不变、人数从 12 降至 11。七个基准合计，评审员在 484 条复核标记中的 455 条上达成一致；标签未经人工裁决，也不改变 BEAVER 的官方分数、不构成经人工验证的错误率。
- [nl2sql.ai 报道（11/28）](https://nl2sql.ai/news/misqal-fanout-audit-labels-beaver-warehouse)

### 5. AppWorld 重放研究：重复调用监测只捕获 41% 的有害延续（nl2sql.ai 11/29，预印本 11/23）

Artem Trofimov 与 Boris Novikov 的 11 月 23 日 AppWorld 重放研究测量了写操作代理在代码块失败后恢复时是否留下未授权的状态变更。研究从 1,917 条候选记录中抽取 200 集，对比失败块前后与运行结束时的数据库快照，确认 145 起部分执行，其中 143 起结果可判定，30 起存在有害延续，且 30 起违规在运行结束时仍然存在；按抽样分层加权后的估计为 24.6%（95% 区间 15.6%–34.4%）。只看重复 API 调用的监测器捕获了 75% 的重复项，但在 195 集可标定样本的 51 起有害延续中只捕获 41%；漏掉的 30 起有害延续里 23 起是删除或错误修改，而非重复。购物场景占 145 起已确认部分执行的 136 起。
- [nl2sql.ai 报道（11/29）](https://nl2sql.ai/news/appworld-recovery-repeat-monitor-state-audit)

### 6. Dex 1.19.2：迟到行可判定为 dbt 测试失败的原因（11/28）

Dex 1.19.2 于 11 月 28 日发布，nl2sql.ai 当日报道：`maintain diagnose` 新增一项诊断，可判定某源的若干行在失败运行开始后才到达，从而解释新鲜度或完整性测试失败。诊断用事件时间确定每行属于哪次运行的测试窗口，再拿行的捕获时间对照失败运行与上次通过运行的开始时间；捕获时间取自 dbt 的 `loaded_at_field` 或配置的捕获时间列。若失败窗口内的行在运行开始后到达、且通过窗口内没有行满足同样的迟到条件，诊断成立；缺少捕获时间戳时返回未确认。发布还新增一个代理评估用例，评测另一起重复加载事件中断言工具调用顺序。
- [nl2sql.ai 报道（11/28）](https://nl2sql.ai/news/dex-1192-late-source-capture-time)

### 7. Customer.io 分析代理：活动数据约 5 分钟可见，当前状态人数来自每日快照（nl2sql.ai 11/28）

nl2sql.ai 11 月 28 日依据 Customer.io 对话式分析指南报道：活动数据（包括画像属性、对象与关系的变更）一般在约 5 分钟内进入分析代理的数据库，可回答“本月多少人改了 `plan`”这类活动问题；“各 `plan` 有多少人”这类当前状态问题则取自每日快照（美国太平洋时间清晨重建），快照还可能保留已删除与已合并画像，人数可能高于工作区实际画像数。单条画像的属性查询走实时数据；时间类答案在分析库中用美国太平洋时间，报表指标可用工作区时区。以上为基于文档的核查，未做代理实测。
- [nl2sql.ai 报道（11/28）](https://nl2sql.ai/news/customerio-agent-daily-audience-snapshot-activity-freshness)

## 论文 / arXiv

### 8. Data Agents Need a Map：为数据代理建一张可演进的语义地图集（11/25 提交、11/26 公告，补录）

Data Agents Need a Map: Evolving, Demand-Driven Knowledge of Large Collections（arXiv:2611.33763，作者 Christos Koutras、Yurong Liu、Laura Haas、Juliana Freire，11 月 25 日提交、11 月 26 日公告，上一期未收录，此处补录）指出：能支撑丰富分析的数据大多以未集成、未编目的状态散落在开放数据门户、数据湖与独立发布的表格集合中，数据代理每答一题都要重做数据集检索、连接发现与评估等全套流程，流程依赖的知识（如每列含义、数据集隐含的上下文、数据集如何组合）从不沉淀。论文主张把这类知识存入一张可演进的语义地图集：离线为每个数据集描述主题、语义类型与画像，需要比较数据集时再按用户声明的分析领域按需建立数据集间关系与集成视图，每项都附来源与方法置信度，供代理判断可信程度或弃权；数据集变化时自动检测并修正不一致，无法定论处由人工裁决。在数据代理基准 DAB 上的概念验证显示，只用部分地图集，编码代理就能少读五分之一至三分之一 token、准确率与不用地图集时相同。
- [arXiv:2611.33763](https://arxiv.org/abs/2611.33763)

### 9. DecisionReplay：集成决策模型的语料与离线模拟器（11/25 提交，nl2sql.ai 11/28 报道）

DecisionReplay: A Corpus and Offline Simulator for Ensembling Decision Models（arXiv:2611.34627，作者 Dean Ariel、Seffi Cohen，11 月 25 日提交）发布 17 个商用决策模型在 35 个基准上的概率向量语料，含每次调用的 token 数、计费成本与实测延迟，共 225,391 道已判分题目，确定性模拟器可重放任意选择、组合或级联策略。结果显示：单看每个基准上表现最好的单个模型很难被击败，把全部模型池化反而比它低 2.7 个准确率点，堆叠集成只高 1.0 个点、成本为其 3.4 倍；最好的路由器与该单模型持平、成本为其 64%；经认证的提前退出在不改变答案的前提下把堆叠集成成本降 43%、调用数减少 54%，但平均重放延迟从 1.21 秒升至 1.32 秒。语料只含封闭选项题目，未测试生成式 SQL、数据库执行或实时查询流量。
- [arXiv:2611.34627](https://arxiv.org/abs/2611.34627)
- [nl2sql.ai 报道（11/28）](https://nl2sql.ai/news/decisionreplay-ensemble-early-exit-cost-latency)

本期检索范围内，arXiv 感恩节闭馆、11 月 27–28 日无新公告批次，cs.DB、cs.AI、cs.LG 最新批次仍为 11 月 26 日周四；Hugging Face Papers 11 月 28–29 日榜单未见与主题直接相关的新论文。厂商方面，Databricks、Snowflake、OpenAI、Anthropic、Google、Microsoft、Wren AI、Hex、ThoughtSpot、dbt Labs、Cube、Tableau/Salesforce 及阿里云、火山引擎、腾讯云、百度智能云、华为云、京东云、网易智企、帆软、思迈特、观远数据、Kyligence、衡石科技、Aloudata、AskTable、数花智算、数势科技 11 月 28–29 日无数据代理相关新发布；开源项目 WrenAI、DB-GPT、Cube、Chat2DB、Vanna、DocETL、Apache Gravitino 等同期无实质新 Release。社交媒体 X、Instagram、Facebook、LinkedIn、Reddit 及中文媒体 36氪、量子位、机器之心、DataFunTalk、Datawhale、dbaplus、墨天轮、和鲸、InfoQ、DataTalks.Club 当日无数据代理直接相关的新内容。Mistral Studio 11 月 26 日的企业代理扩展公告与 Databricks 11 月 11 日的 always-on Genie 发布均在窗口之外，未收录。

## 今日回顾

nl2sql.ai 11 月 29 日报道 LOCuST 基准：GPT-6 Sol 挑对统计量的观察 F1 为 0.62，但严格端到端执行准确率英文仅 10%、荷兰文 3%。arXiv 补录《Data Agents Need a Map》，主张为数据代理建可演进的语义地图集，DAB 概念验证少读五分之一至三分之一 token、准确率不变。AIMultiple 11 月 17 日基准显示，同一轮 Claude Sonnet 5 运行按三种评分规则分别得 31.1%、38.5% 与 71.0%。腾讯 SiriusAI-SQL 在 BIRD 单训练模型隐藏测试上得 78.70%，涨 1 个百分点，仍落后榜首 Gemini-SQL2 的 80.04%。Misqal 11 月 28 日发布 fan-out 审计文件，两位 AI 评审员把 BEAVER 仓储子集 92 条参考答案中的 22 条标为失真。DecisionReplay 的提前退出让堆叠集成成本降 43% 且答案不变，延迟从 1.21 秒升至 1.32 秒。AppWorld 重放研究显示重复调用监测只捕获 41% 的有害延续。Dex 1.19.2 可把迟到行判定为 dbt 测试失败的原因。Customer.io 分析代理的活动数据约 5 分钟可见，当前状态人数来自每日快照。
