---
layout: post
title: "Data Agent Daily — 2027-01-01"
author: dad
date: 2027-01-01
image: "assets/images/covers/2027-01-01.svg"
description: "Hugging Face 12 月 30 日发布 Agentic Resource Discovery 1.0 与数据发现服务 Banyan，覆盖 12.5 万个以上公开变量，智能体按描述回发布方取实时数字，18 道多步公开数据题平均耗时降 65%。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Hugging Face 12 月 30 日发布 Agentic Resource Discovery（ARD）1.0 与数据发现服务 Banyan（1 月 1 日多家站点报道）：Banyan 索引 12.5 万个以上公开变量的描述（美国人口普查 48,299 个为最大来源），不复制底表，智能体按描述回发布方取实时数字；18 道多步公开数据题上平均耗时由 130.8 秒降至 45.9 秒（−65%）、token 降 56%、成本降 50%。
- 创意分析平台 Motion 1 月 1 日经 PR Newswire 宣布更名为 Runneth：Runneth 原为其营销 AI 智能体名，现为公司与平台名，官网迁至 Runneth.com；公司 2021 年成立、100 名员工、累计融资 6,700 万美元，称 1,500 多家公司在使用，70% 对话发生在 Slack。
- Schemagate 12 月 31 日提交 BIRD 隐藏 Overall 测试 75.35% 执行准确率的拟更新行（nl2sql.ai 1 月 1 日核对）：较榜面现行 74.34%（10 月 31 日行）高 1.01 个百分点，PR 仍开放、榜单未更新，该数字为提交者自报、非已上榜名次，评测包含闭源附加组件。
- Dex 1.20.5 于 12 月 31 日发布（nl2sql.ai 报道）：把 JSON 结构告警连接到由编译后 dbt SQL 得到的列级血缘，可指出读取了已变更 JSON 路径的 dbt 模型；无法解析的路径保留原漂移评级。
- 帆软 FineBI 官网刊《从 ChatBI 到 Data Agent，2026 年主流 BI 厂商的 AI 能力升级路径与横向测评》（厂商自有站点，1 月 1 日被收录）：对照帆软 FineBI NEXT、思迈特 SmartBI 白泽、衡石 HENGSHI SENSE、观远数据、永洪 BI、瓴羊 Quick BI 六家，称白泽与衡石问数准确率 98% 以上、永洪天权 Megrez 96.7%。
- 帆软官网另刊《从 IT 开发到业务自助：自助式 BI 与智能经营分析平台能力评估研究（2026）》（厂商自有站点，1 月 1 日被收录，编制单位为帆软数据应用研究院）：以自助分析与可信问数为两条主线评估八家对象，称该研究不设排名。
- 中国经济新闻网刊《2027 数据智能与智能治理平台介绍》（12 月 31 日至 1 月 1 日被收录）：援引赛迪顾问与 IDC 报告，称 IDC 预计 2026 年中国 500 强企业中 50% 部署数据分析 Agent，百分点科技以 11.6% 份额居中国政务数据智能解决方案出海市场第一。
- AI Wiki 1 月 1 日刊自然语言问数实测文：结论为自然语言问数能替代一部分传统 BI、不能完全替代，文中推荐国内企业用帆软 FineBI ChatBI、永洪 BI、SmartBI、Quick BI 等工具。
- arXiv 新论文 LaMR（arXiv:2612.50101，12 月 31 日提交）：长程推荐智能体把用户记忆维护为固定大小的隐状态、不经文本解码，三个 InstructRec 基准上 HitRate@1 最高为文本记忆智能体的 2.4 倍，稳态服务成本最高低 1,247 倍。
- arXiv 新论文 GraphMeta（arXiv:2612.51150，12 月 31 日提交）：用等价改写下的来源保持性检测多智能体交接的静默失败，在 MaDI-Bench 上预测出 152 起后续 SQL 失败中的 51 起（重复运行法为 8 起）。
- arXiv 新论文 B-Alive（arXiv:2612.49878，12 月 31 日提交）：生成式推荐的束搜索存活训练目标在四个基准、两个骨干、三种束宽共 24 种设置中 Recall 全部最佳、最高高 18.2%，解码快 14%–32%；微信小程序平台 7 天 A/B 测试中生成式检索分支广告收入增 2.7%。

## 公司发布 / 官方博客

### Hugging Face 发布 ARD 1.0 与 Banyan：索引 12.5 万个公开变量的描述

Hugging Face 于 12 月 30 日在官方博客发布 Agentic Resource Discovery（ARD）1.0 与数据发现服务 Banyan，作者为 Shaun Smith 与 Ramanathan V Guha，1 月 1 日被多家站点报道。ARD 于 2026 年 6 月随 hf discover 推出，让智能体在运行时搜索 MCP 服务器、Agent Skills 与 Spaces；1.0 版稳定三部分：每条目录与搜索结果采用标准 AI Catalog 条目格式（/.well-known/ai-catalog.json）、以 JSON-LD 开放词表描述、注册表提供 HTTP POST /search 基线并可联邦查询且保留来源归属。数据用 Open Knowledge Format（OKF）描述，即带 frontmatter 的 Markdown，写明变量含义、单位、注意事项与查询方法。Banyan 覆盖 12.5 万个以上公开变量：美国人口普查 48,299 个、各国统计机构 20,623 个、人口普查商业统计 15,668 个、Data Commons 15,097 个、SEC EDGAR 8,000 个以上、Eurostat 7,559 个、NOAA ERDDAP 3,438 个、世界银行 1,498 个；它不复制底表，返回描述后由智能体直接向发布方取实时数字。官方示例中，智能体在无 SEC 与世界银行连接器下查得苹果 2023 财年研发支出 299.15 亿美元、西班牙研发支出约 242 亿美元（占 GDP 1.49%）。评测用 18 道多步公开数据题、每模型 5 次运行、每种配置 720 次尝试：平均耗时由 130.8 秒降至 45.9 秒（−65%），未缓存输入加输出 token 由 41.2k 降至 18.3k（−56%），含发现环节的平均推理成本由 4.30 美分降至 2.15 美分（−50%），各模型准确率持平或提升。接入方式为远程 MCP 服务器（无需 API key）、hf discover 命令行或 POST /search；12.5 万份文档的索引跑在标准 Hugging Face CPU Space 上，用 BAAI/bge-small-en-v1.5 嵌入。（来源：Hugging Face 官方博客 2026-12-30，报道 2027-01-01）[原文](https://www.darius.wiki/en/daily/2027-01-01/hugging-face-banyan-ard/)

### Motion 更名为 Runneth，智能体名升为公司名

创意分析平台 Motion（Motion App）1 月 1 日经 PR Newswire 宣布更名为 Runneth：Runneth 原为其营销 AI 智能体的名称，现同时为公司与平台名，官网由 Motionapp.com 迁至 Runneth.com。公司 2021 年成立、总部多伦多、100 名员工，累计融资 6,700 万美元（含 Inovia Capital 领投的 3,000 万美元 B 轮）。公告称 Runneth 做有机社交流研究、写创作者简报、评判创意、投放广告并汇报效果；每家客户有独立单租户虚拟机，70% 对话发生在 Slack，并提供 MCP 供 Claude、ChatGPT、Codex、Cursor、Muse、Grok Bot 等外部智能体交办任务；原有创意分析与报告功能保留，AI 原生创意分析功能预计在未来一年替代旧报告。公告称 Granola、Harry's、ClickUp 等 1,500 多家公司的营销人员在使用；公司持有核心平台 SOC 2 Type I 报告，覆盖 Runneth 的新报告在进行中，Type II 预计 2027 年取得。（来源：PR Newswire，2027-01-01）[原文](https://www.prnewswire.com/news-releases/creative-analytics-platform-motion-changes-its-name-to-runneth-302977183.html)

### 帆软官网刊六家 BI 厂商 AI 路径横评与自助 BI 评估研究

帆软 FineBI 官网刊出两篇选型文（厂商自有站点，1 月 1 日被收录）。《从 ChatBI 到 Data Agent，2026 年主流 BI 厂商的 AI 能力升级路径与横向测评》对照帆软 FineBI NEXT、思迈特 SmartBI 白泽、衡石 HENGSHI SENSE、观远数据、永洪 BI、瓴羊 Quick BI 六家，分三条路径：NL2SQL 加指标模型增强（白泽、观远、Quick BI）、NL2Metrics 加指标语义层（衡石）、BI 底座 Tools 化加 Data Agent（FineBI NEXT、永洪）；文中称白泽以生成、校验、修正、评价四智能体闭环把准确率做到 98% 以上，衡石 SENSE 6.2 亦为 98% 以上，永洪天权 Megrez 问数准确率 96.7%，观远与 Quick BI 未公开具体数据。《从 IT 开发到业务自助：自助式 BI 与智能经营分析平台能力评估研究（2026）》编制单位为帆软数据应用研究院，以自助分析与可信问数为两条主线，按语义层自助分析、搜索式问数、敏捷可视化分析三类路线评估八家对象，研究对象含 FineBI、Microsoft Power BI、Smartbi 白泽 V5、ThoughtSpot Sage、阿里云 Quick BI、观远 BI、Tableau、网易有数，文中称不设排名、只提供可复核的能力结构对照。（来源：FineBI 官网，2027-01-01 收录）[原文一](https://www.finebi.com/ai%e6%95%b0%e6%8d%ae%e6%99%ba%e8%83%bd/%e4%bb%8e-chatbi-%e5%88%b0-data-agent%ef%bc%8c2026%e5%b9%b4%e4%b8%bb%e6%b5%81bi%e5%8e%82%e5%95%86%e7%9a%84ai%e8%83%bd%e5%8a%9b%e5%8d%87%e7%ba%a1%e8%b7%af%e5%be%84%e4%b8%8e%e6%a8%aa%e5%90%91%e6%b5%8b) [原文二](https://www.finebi.com/ai%e6%95%b0%e6%8d%ae%e6%99%ba%e8%83%bd/%e4%bb%8eit%e5%88%80%e5%8f%91%e5%88%b0%e4%b8%9a%e5%8a%aa%e8%87%aa%e5%8a%a9%ef%bc%9a%e8%87%aa%e5%8a%a9%e5%bc%8fbi%e4%b8%8e%e6%99%ba%e8%83%bd%e7%bb%8f%e8%90%a5%e5%88%86%e6%9e%90%e5%b9%b3%e5%8f%b0)

## 新闻网站

### Schemagate 自报 BIRD 隐藏测试 75.35%，榜单更新待合并

nl2sql.ai 1 月 1 日核对 BIRD 榜单仓库后报道：Schemagate 于 12 月 31 日提交拟更新行，称其在 BIRD 隐藏 Overall 测试的执行准确率为 75.35%，较榜面现行 74.34%（10 月 31 日行）高 1.01 个百分点；截至 1 月 1 日 UTC 核对时 PR 仍开放、公开榜单仍显示 74.34%，该数字为提交者自报结果、不是已上榜名次。拟编辑内容为删除 10 月行、插入 12 月行；新行若合并将与 DB-SQL、CYAN-SQL 在显示的测试执行准确率上并列 75.35%，SiriusAI-SQL 仍以 83.62% 居首。报道称其公开仓库仍宣传旧的 74.34%，12 月 PR 说明评测包另含一个闭源附加组件，且运行使用了 BIRD 的 evidence 字段。（来源：nl2sql.ai，2027-01-01）[原文](https://nl2sql.ai/news/schemagate-bird-hidden-test-7535-pending-december)

### Dex 1.20.5 把 JSON 结构告警连到 dbt 列级血缘

Dex 1.20.5 于 12 月 31 日发布，nl2sql.ai 同日报道。该版本把 JSON 结构告警连接到由编译后 dbt SQL 得到的列级血缘，可指出哪些 dbt 模型读取了已变更的 JSON 路径；无法解析的路径保留其原有漂移评级。此前 1.20.4（12 月 29 日）新增 JSON 列内部变更检测：把 JSON 路径、类型与存在性同已保存基线对比，且不展示列内数值，从未固定基线的列不被当作未变更。（来源：nl2sql.ai，2026-12-31）[原文](https://nl2sql.ai/news?category=release)

### 中国经济新闻网刊 2027 数据智能平台介绍，引 IDC 与赛迪数据

中国经济新闻网刊《2027 数据智能与智能治理平台介绍：供给方、四道验收题与落地路径》（12 月 31 日至 1 月 1 日被收录，文中称基于截至 2026 年 12 月的公开资料）。文中援引赛迪顾问《2026 中国数据智能市场研究报告》称「数据智能体从交互问答走向自主执行任务」为四大趋势之一；援引 IDC《中国 Data Agent 市场图谱 2026Q1》称 Data Agent 分数据集成与治理、平台厂商与通用智能体、垂直行业智能体等方向，并预计 2026 年中国 500 强企业中 50% 部署数据分析 Agent。文中以百分点科技为样本：称其在赛迪报告中列数据智能解决方案市场「领导者象限」、以 11.6% 份额居中国政务数据智能解决方案出海市场第一，已服务 16 个部委及直属机构、100 余个地方政府、50 余家大型央企与 100 余家全球及中国 500 强企业，累计落地近千个数据治理项目，并为《大数据 主数据管理要求》（GB/T 47854-2026）主要起草单位。（来源：中国经济新闻网，2026-12-31 至 2027-01-01 收录）[原文](https://www.cet.com.cn/cms/show-10692116.html)

### AI Wiki 刊自然语言问数实测：能替代一部分传统 BI

AI Wiki 1 月 1 日刊《自然语言问数挑战传统 BI：AI 数据分析实测》。文中结论为自然语言问数能替代一部分传统 BI、不能完全替代，传统 BI 负责可信数据底座、AI 负责自然语言入口；推荐工具中，国内企业列帆软 FineBI ChatBI、永洪 BI、SmartBI、Quick BI，称其对中文指标、报表权限与私有化部署更友好，演示与汇报类列 Gamma、Tome 与 Kimi、豆包、通义千问。该文为第三方实测文、非厂商发布。（来源：AI Wiki，2027-01-01）[原文](https://www.aiwiki.ltd/articles/2027-01-01-productivity-tools-3.html)

## 论文 / arXiv

### LaMR：推荐智能体的隐状态记忆，HitRate@1 最高 2.4 倍

arXiv 新论文《LaMR: Latent Memory for Long-Horizon Recommendation Agents》（arXiv:2612.50101，cs.IR，12 月 31 日提交，作者 Chengliang Liu、Haohao Qu、Wenqi Fan、Qing Li）针对长程推荐智能体重读完整历史成本高的问题：现有文本记忆智能体靠额外 LLM 调用改写文本记忆，生成昂贵、阻断梯度且丢失协同信号。LaMR 把用户记忆维护为固定大小的 LLM 侧隐状态，写入、更新与读取均不经文本解码，并处理多模态冷启动写入、固定容量读出稀释与无文本目标的长程信用分配三个问题。三个 InstructRec 基准上，LaMR 一致超过文本记忆智能体（HitRate@1 最高 2.4 倍、稳态服务成本最高低 1,247 倍）、全文 LLM 与微调的原文阅读器，延迟保持平坦，消融确认各组件作用。（来源：arXiv，2026-12-31 提交）[原文](https://arxiv.org/abs/2612.50101v1)

### GraphMeta：代码生成前检出智能体交接的静默失败

arXiv 新论文《Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach》（arXiv:2612.51150，cs.SE／cs.MA，12 月 31 日提交，作者 Ruiyang Huang 等 9 人）针对多智能体团队在写代码前交接中间接口、模式映射与模块设计时的静默失败：内部别名与条目顺序可变，但可靠智能体在等价改写下应保持每个输出的来源。GraphMeta 用等价交接版本查询同一智能体，核对每个输出是否追溯到同一来源，并把不一致转为带优先级的开发者示例或安全自动修复。在 GraphMetaBench 上评测时，GraphMeta 预测出 MaDI-Bench 上 152 起后续 SQL 失败中的 51 起，重复运行法为 8 起；在 10% 检查预算下修复数由 39.90 增至 142.75，并多找出 46 个有缺陷的 Python 模块。（来源：arXiv，2026-12-31 提交）[原文](https://arxiv.org/abs/2612.51150v1)

### B-Alive：生成式推荐束搜索存活目标，24 种设置 Recall 全最佳

arXiv 新论文《Across the Beam, Along the Path: Learning to Survive Beam Search in Generative Recommendation》（arXiv:2612.49878，cs.AI，12 月 31 日提交，作者 Zishang Chen 等 7 人）指出生成式推荐以束搜索解码语义标识符，交叉熵训练奖励完整标识符的似然，但束搜索每步至多保留 B 个前缀，单个弱前缀即可淘汰整体似然高的目标。B-Alive 是促进目标路径在解码全程存活的训练目标，把瓶颈间隙转为平滑路径损失。四个基准、两个骨干、三种束宽共 24 种设置中 B-Alive 的 Recall 全部最佳、最高高 18.2%，解码快 14%–32%；微信小程序平台 7 天 A/B 测试中，生成式检索分支广告收入增 2.7%。（来源：arXiv，2026-12-31 提交）[原文](https://arxiv.org/abs/2612.49878v1)

## 社交媒体

今日无可核实的新内容：X、Instagram、Facebook、LinkedIn、Reddit 等社交平台在 12 月 31 日至 1 月 1 日窗口内未见与数据代理直接相关、且能回到原文核实的新发布，检索命中的多为厂商内容的二次传播与年末盘点。

## 今日回顾

今日条目包括：Hugging Face 发布 ARD 1.0 与 Banyan，索引 12.5 万个以上公开变量描述；Motion 更名为 Runneth；Schemagate 自报 BIRD 隐藏测试 75.35%、榜单更新待合并；Dex 1.20.5 把 JSON 结构告警连到 dbt 列级血缘；帆软官网刊六家 BI 厂商 AI 路径横评与自助 BI 评估研究；中国经济新闻网刊 2027 数据智能平台介绍并引 IDC 与赛迪数据；AI Wiki 刊自然语言问数实测；arXiv 新论文 LaMR、GraphMeta 与 B-Alive 公布；社交媒体今日无可核实的新内容。元旦窗口供给偏薄，本期条数少于平日，未以旧闻或弱相关条目凑数。
