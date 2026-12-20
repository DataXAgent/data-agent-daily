---
layout: post
title: "Data Agent Daily — 2026-12-20"
author: dad
date: 2026-12-20
image: "assets/images/covers/2026-12-20.svg"
description: "Google Cloud 12 月 19 日发布 ChatGPT Work Data agent 的 Looker 插件，经 Looker 托管 MCP server 连接 LookML 语义层，查询继承用户权限、角色过滤与行级访问策略。"
categories: ["Data Agent Daily"]
tags: ["data-agent", "news"]
comments: false
---

## 今日速览

- Google Cloud 12 月 19 日发布 ChatGPT Work 中 Data agent 的 Looker 插件，经 Looker 托管 MCP server 连接 LookML 语义层，自然语言问题由 Looker 编译为受治理查询，结果在对话内渲染为可交互图表与看板，查询继承既有用户权限、角色过滤与行级访问策略。
- Google BigQuery 与 Tunix 团队 12 月 18 日介绍用强化学习训练多轮 text-to-SQL agent 的开放配方，微调 gemma-4-31B-it 后平均思考 token 下降 44.4%，BIRD-dev 执行准确率由 55.53% 升至 58.01%，多轮延迟下降 26.4%。
- AWS 12 月 18 日介绍 AWS Quick 对话式看板编辑：Quick Sight 分析可在 Quick chat 与分析编辑器旁的聊天面板中改可视化、过滤器、参数与计算字段并新增 sheet，覆盖 10 个区域，需 Enterprise Edition 与至少一名 Author Pro 用户。
- SAP 12 月 18 日官方文章称其与 Prophecy 合作的销售绩效管理数据集成 add-on 已正式可用，add-on 于 2026 年 10 月加入 Transformation、Harmonization、Documentation 三个 AI agent，分别做低代码数据管道、源到目标映射与文档生成。
- NVIDIA Auto-Ontology 评测工具包 12 月 19 日被报道：同一组问题分别以仅 schema 与经本体两种条件运行、执行 SQL 后比对结果打分，覆盖 BIRD、BEAVER、FDABench-Lite 与 BIRD-Interact；官方此前公布 Auto-Ontology 配 Claude Opus 5.5 在 BIRD-Interact 成功率 24.9% 排名第二、BEAVER 执行准确率 14.1% 排名第一（截至 12 月 10 日榜单）。
- 开源本体驱动问数工作台 Cosmo DataMind 12 月 20 日发布 v1.1.5，新增 agent studio：选定本体、工具、文档与护栏即可组装窄范围 agent，在浏览器试运行或导出至 Claude Code、Cursor、Codex，agent 只能查询业务已认证的指标。
- AICon 2026 北京站 12 月 18–19 日举行，900 余名从业者、89 位嘉宾参会；涛思数据在会上介绍工业本体与 TDengine 的「无问智推」「智能问数」，对中小企业开放 5,000 测点、全部功能永久免费。
- Folkfold 12 月 19 日发布面向私募股权的价值创造计划软件，把员工名册映射到 50,000 个岗位与 250,000 项任务的模型，确定性引擎经 MCP 开放给基金自有 AI agent 并行跑情景。
- Agentrail 12 月 19 日在 Product Hunt 上线，为被 AI agent 使用的软件产品提供 agent 旅程追踪、沙箱评测与网关治理，免费 Cloud 计划含每月 100 万事件与 5,000 条 agent 旅程。
- DeepSeek 12 月 18–19 日更新开源分布式文件系统 3FS 并首次发布系统论文，披露日均处理超过 100 万亿 token，存储集群数据总量约 1.15 百万 TB，DeepSeek-V4-Pro 与 V4-Flash 周均缓存命中率分别为 97.6% 与 95%。
- MCP Python SDK 12 月 18 日发布 v2.4.0，新增内置 OAuth 客户端与临时性的 Agent Skills 扩展（SEP-2640），服务器可随工具一同发布技能、客户端校验文件大小与 SHA-256 摘要，同时放弃 Python 3.10 支持。
- Nous Research 12 月 20 日发布 Hermes Agent v1.0.8，汇总 v1.0.7 以来合并的 416 个 PR，项目可经同一主机上的 projects.db 在多个 agent 间共享，定时任务可开启错峰启动。
- arXiv 论文 KEEL（12 月 15 日提交、12 月 18 日交叉公告）提出小模型数据 agent 六层 harness，合成仓库 118 题上 Llama-3.2-1B 准确率由 16.9% 升至 82.2%，高于无 harness 的 Qwen3.5-4B 的 67.8%。
- arXiv 论文 BAP-SQL v2（12 月 16 日修订、12 月 18 日替换公告）把观察形成作为预算控制环节，BIRD 派生设置下较匹配 SFT 提升 3.4/3.6 个百分点，同时少用 4.5%/5.0% token，论文已被 AAAI 2027 接收。

## 公司发布 / 官方博客

### 1. Google Cloud 发布 Looker 插件，接入 ChatGPT Work 的 Data agent（12 月 19 日）

Google Cloud 12 月 19 日在官方博客发布 ChatGPT Work 中 Data agent 的 Looker 插件。插件把 ChatGPT Work 直接连到 Looker 语义层，团队可用自然语言提业务问题，并基于受治理的企业数据构建可交互图表与看板；Looker 用其语义建模语言 LookML 编译每条查询，答案锚定在一致的指标定义上，同时执行既有行级访问控制。实现上，问题经 Looker 托管的 MCP server 路由，插件发现相关 Looker explores、检视预定义的 LookML 维度与度量、执行受治理查询，由 Looker 编译优化后的 SQL 并返回结果；Data agent 再把结果在聊天窗口内渲染为可交互图表，可调整图表类型并拼装看板。插件适用于既有 Looker 数据库连接，包括 Spanner、AlloyDB for PostgreSQL 等运营数据库与 BigQuery、Google Cloud borderless Lakehouse 等分析平台；每条查询继承用户权限、角色过滤与行级访问策略。启用方式为 OpenAI 组织管理员为团队开启插件，插件出现在 Data agent 的 Business Intelligence 插件下，官方同时链接了安装与启用技术指南。

- [Google Cloud 官方博客（12/19）](https://cloud.google.com/blog/products/business-intelligence/looker-governed-metrics-for-the-data-agent-in-chatgpt-work)

### 2. Google 用强化学习训练多轮 text-to-SQL agent（12 月 18 日介绍）

Google BigQuery 与 Tunix 团队 12 月 18 日介绍如何用强化学习让多轮 text-to-SQL agent 推理更省，并给出开放代理工作负载：在 Cloud TPU v6e 上用 Tunix 微调 google/gemma-4-31B-it。BigQuery 的 Conversational Analytics 以 agent 循环答问，模型读 schema、经工具跑 SQL、读结果行再写带洞察与图表的答案，每次工具调用前的思考 token 直接推高延迟与服务成本；团队选强化学习而非监督微调，理由是后者只能模仿固定轨迹、教不会模型在实时工具循环中权衡简洁与正确。奖励设计采用 GRPO，每题采样八条 rollout 分入两池：SQL 正确、引用结果表且终答通过生产校验的进 Pool C 并在组内比开销 token，其余进 Pool W 按格式、SQL 可运行与接近正确查询给部分分，并对额外 SQL 调用与超过 200 token 的思考扣分；SQL 轮次思考少于 15 token 也扣分，以防模型放弃推理。训练在 GKE 的 TPU v6e 上分三个作业运行，rollout worker 在主机 CPU 执行 SQL，trainer 只更新 LoRA 适配器；数据为 135 个本地只读 SQLite 数据库上的 408 项多轮 SQL 任务，不含客户数据，最终 102 步运行前经历 20 余轮奖励与课程设计迭代。结果在 BIRD-dev 的 1,534 例与 462 例留出 BigQuery Analytics 集上同 harness 对比：思考 token 平均下降 44.4%，无工具调用的浪费轮次下降 75.4%，首条 SQL 精确结果率由 46.2% 升至 50.2%（+3.9 个百分点）；BIRD-dev 在 48 并发同硬件下延迟由 21.2 分钟降至 15.6 分钟（-26.4%），执行准确率由 55.53% 升至 58.01%（+2.48 个百分点）。作者注明延迟为解码受限参考值，生产收益随硬件、并发、schema 长度与 BigQuery 实际耗时变化；部分优化将进入 Google 专有栈，开放配方使用 Tunix 库与 Kaggle、Hugging Face 上的 Gemma 4 权重，代码库计划开源。

- [Ravilution 报道（12/20）](https://ravilution.ai/gazette/2026-12-20/google-rl-gemma-4-sql-agent-thinks-less)

### 3. AWS Quick 支持对话式构建与修改看板（12 月 18 日）

AWS 12 月 18 日在机器学习博客介绍 AWS Quick 的对话式看板构建与修改。AWS Quick 于 2026 年 5 月已能从自然语言提示生成多 sheet 分析，本次更新让其 BI 功能 Quick Sight 在同一对话中接续后续工作：用户可在 Quick chat 或分析编辑器旁的聊天面板中创建分析，并改可视化、过滤器、参数与计算字段，也可新增 sheet；编辑器旁的面板知道当前选中的 sheet 与可视化，用户可直接说「把这个改成横向」而不必点名图表。工作流先在 Quick chat 描述需求、审看拟定计划再生成分析，之后在编辑器旁继续修改；两个内置技能 Analysis builder 与 Analysis editor 负责执行，位于 Customize > Skills 下且默认开启。示例使用 2025 年 1 月至 2026 年 10 月的合成零售数据集 retail_category_sales。官方列明作者仍需自查的环节，包括计算字段的聚合口径与零值、缺失值呈现；请求一次只提一项修改，无法完成的编辑会保持分析不变并说明原因。使用条件为 AWS 账号、AWS Quick Enterprise Edition 订阅与至少一名 Author Pro 用户，功能覆盖 US West (Oregon)、Asia Pacific (Mumbai、Singapore、Sydney、Tokyo)、Europe (Frankfurt、Ireland、London、Paris) 与 South America (São Paulo) 共 10 个区域。

- [AWS 博客转载（12/18）](https://awsnews.whchoi.net/en/articles/bc5347b13b25f8cb5a9ac1ee)

### 4. SAP 销售绩效管理数据集成 add-on 正式可用，含三个 Prophecy agent（12 月 18 日）

SAP 12 月 18 日在官方新闻站发文，称其与 Prophecy 合作推出的 sales performance management solutions, data integration add-on 已正式可用。Prophecy 为企业数据工作 AI 平台，业务用户、数据分析师与工程师可经 AI 辅助自动化、可视化工作流与企业级治理协作构建可信数据管道，生成透明、可审计的开放代码并在云数据平台上运行。该 add-on 于 2026 年 10 月加入三个由 Prophecy 构建的 AI agent：Transformation Agent 加速低代码数据管道的创建与增强；Harmonization Agent 支持源到目标映射，帮助对齐 CRM、ERP、HR 等业务系统间的数据；Documentation Agent 自动生成项目与管道文档。文章同时提到 SAP 在秋季 SAP Connect 上宣布的 Incentive Compensation Assistant，由 Joule AI copilot 驱动。

- [SAP 官方新闻站（12/18）](https://news.sap.com/2026/12/ai-powered-future-of-sales-performance-management/)

### 5. NVIDIA Auto-Ontology 评测工具包：同题双条件比对本体增益（12 月 19 日报道）

NVIDIA 的 Auto-Ontology Eval 12 月 19 日被报道为开源 text-to-SQL 评测工具：同一组问题运行两次，一次只给 schema、一次经本体，SQL 执行后比对结果打分，不用 LLM judge，并列出本体修复与弄坏的问题，覆盖 BIRD、BEAVER、FDABench-Lite、Wide World Importers 与多轮 BIRD-Interact；评测仓库截至 12 月 19 日有 258 stars，Apache 2.0 许可，尚无版本化 release，配套 Auto Ontology 仓库 stars 超过 20,500。Auto-Ontology 本体工具包于 12 月 17 日前后发布，属 NVIDIA Agent Knowledge Foundation，含 Build、Answer、Evaluate、Exchange 四个可独立采用的工具包：Build 从数据库元数据生成本体草稿供领域专家审定，Answer 经 MCP 或 REST API 向 agent 提供本体，Evaluate 做上述双条件受控比对，Exchange 以 Apache Ossie YAML 导出导入定义。NVIDIA 公布的榜单结果（截至 12 月 10 日）为：Auto-Ontology 配 Claude Opus 5.5 在 BIRD-Interact（agentic、stress mode、带追问）成功率 24.9% 排名第二，第一为 openJiuwen DataSwarm + GPT-6.2-Sol 的 27.6%；在 BEAVER（Setting 0）执行准确率 14.1% 排名第一，第二为 ReFoRCE (Snowflake) + Claude Opus 5.5 的 14.0%。NVIDIA 注明榜单比的是完整系统，建议团队用 schema-only 对照在自有问题上测本体的实际增益；token 效率度量在评测工具包中为计划项、尚未实现。

- [DailyAI 报道（12/19）](http://dailyai.report/story/6e82e6ad-c3ea-41f1-ad54-cdb4f3e4c88e)
- [Auto-Ontology 工具包报道（12/18）](https://aiagentnews.io/stories/nvidia-releases-auto-ontology-to-give-analytics-agents-shared-business)

### 6. Cosmo DataMind v1.1.5 新增 agent studio（12 月 20 日）

开源、Apache-2.0 许可的本体驱动问数工作台 Cosmo DataMind 12 月 20 日发布 v1.1.5，新增 agent studio：在已构建的本体之上选定工具、挂接文档、设定护栏，即可组装窄范围 agent，在浏览器中试运行或导出至 Claude Code、Cursor、Codex。agent 由四部分构成：本体决定其只能在该图上查概念与指标并校验 SQL，服务器固定图参数；工具为对外暴露的 DataMind MCP 工具子集，MCP server 只列出并接受这些工具；知识为上传文档（可选加本体概念），搜索只在选定来源内进行并附引用，文档搜索用 BM25、中文按字符二元组切分，新增的 search_docs MCP 工具对外暴露该搜索；护栏决定 agent 能否提议业务动作、SQL 是否必须先过执行前检查，动作关闭时动作工具隐藏，高风险动作一律转人工审批。不可关闭的规则是 agent 只能查询业务已认证的指标。导出包含 AGENTS.md、CLAUDE.md、.mcp.json、agent.json 与 README.md；Docker 镜像为 ghcr.io/cosmoplat-opensource/cosmo-datamind:1.1.5。

- [dev.to 发布文（12/20）](https://dev.to/tuoxie2046/scoping-a-business-agent-with-an-ontology-the-datamind-agent-studio-bnk)

### 7. Folkfold 发布私募股权价值创造计划软件，引擎经 MCP 开放（12 月 19 日）

workforce analytics 与组织设计公司 Folkfold 12 月 19 日在纽约发布面向私募股权的价值创造计划软件：上传员工名册后，引擎把每名员工映射到 50,000 个岗位与 250,000 项任务的任务级劳动力模型，并行测算六个组织杠杆并逐人对账，避免同一笔节省重复计算，公司称全程在一分钟内完成。软件同时给每项任务打 AI 暴露分并逐任务定价自动化；确定性引擎经 MCP 开放，基金自有 AI agent 可并行跑情景；可选的 AI 面试 agent 用五到十分钟与流程负责人校验岗位画像。能力还包括组织设计、继任覆盖与单点故障分析、薪酬公平分析与可审计的审计包导出。

- [MENAFN 新闻稿转载（12/19）](https://menafn.com/1112140379/Folkfold-Launches-Value-Creation-Plan-Software-For-Private-Equity-With-Spans-And-Layers)

### 8. Agentrail 上线：面向 agent 用户的分析、评测与网关（12 月 19 日）

Agentrail 12 月 19 日在 Product Hunt 上线，定位为同时被 AI agent 与人使用的软件产品的平台：追踪外部 agent 在 web、docs、API、CLI 与 MCP 等表面的活动，用真实编码 agent 在沙箱中测试产品，并治理运行时访问。遥测接入面包括 browser、web、docs、API、CLI、MCP、WebMCP、A2A、Poppy 与 ARD，SDK 覆盖 Edge、browser、Node、Go、Python 与 CLI；Agentrail Core 以证明确定性关联活动，Cloud 另加基于请求头、时序节奏、导航顺序、重试与 agent 创建对象的行为指纹。Cloud 运行九个 harness（Claude Code、Codex、Cursor、Antigravity、Grok Build、OpenCode、Pi、OpenClaw、Muse Code）与九个模型家族，团队可自带模型 key。定价按用量而非席位：免费 Cloud 计划含每月 100 万事件、5,000 条 agent 旅程与 10 次托管评测、每周就绪扫描与 Actor Trust 影子模式，不限席位；超出后每条旅程 0.002 美元、每次托管评测 1 美元。Agentrail Core 为 Apache-2.0，可用 Docker Compose 自托管。平台记录路径、时序、状态码、协议元数据与工具调用，不记录请求体，OTLP 审计导出中密钥脱敏。

- [Agentrail 上线报道（12/19）](https://chatgate.ai/post/agentrail)

### 9. MCP Python SDK v2.4.0：内置 OAuth 与 Agent Skills 扩展（12 月 18 日）

Model Context Protocol 官方 Python SDK 12 月 18 日发布 v2.4.0。新增内置 OAuth 客户端 mcp.client.oauth：把 auth= 传给 Client 后 SDK 自行获取、存储与刷新 access token，含 BrowserAuth（CLI 与桌面应用）、OAuthApp（多用户 Web 应用）、ClientCredentialsAuth（服务）与 BearerAuth（已有 token）四种入口，内置 FileOAuthStore 或自定义 OAuthStore、浏览器登录、token 刷新与 scope step-up；旧的 OAuthClientProvider 被标记弃用。新增临时性的 Agent Skills 扩展（SEP-2640，Beta）：以 mcp[skills] 安装后，服务器可用 Skills 随工具一同发布技能，客户端用 SkillsClientExtension 列出并读取技能文件，校验文件大小与 SHA-256 摘要。本版还加入扩展 API 与中间件、支持 Python 3.15，并放弃 Python 3.10 支持，Python 3.10 上 pip 与 uv 继续安装 2.3.0。

- [MCP Python SDK v2.4.0 发布说明汇总（12/18）](https://whatsnew.fyi/product/mcp-python-sdk/releases/v2.4.0)

### 10. Hermes Agent v1.0.8：多 agent 共享项目（12 月 20 日）

Nous Research 12 月 20 日发布 Hermes Agent v1.0.8，为汇总 v1.0.7 以来 416 个合并 PR 的补丁版，覆盖 CLI、桌面应用、Microsoft Store、Docker 与 Hermes Cloud，完整精选发布说明随 v1.1.0 发布。项目现可经同一主机上的 projects.db 在多个 agent 间共享；agent 可复制到已有 agent 的 Cloud 机器上并存；定时任务可按任务开启错峰启动 jitter；webhook 可为单次运行排队多个不同事件；shell hook 可唤醒空闲会话；CLI 流式输出、会话搜索与压缩会话恢复提速。发布记录显示 Linux 桌面 core E2E 五个分片（1/10、3/10、6/10、9/10、10/10）在发布运行中失败并被自动豁免接受。

- [Hermes Agent v1.0.8 报道（12/20）](https://aiagentnews.io/stories/hermes-agent-v1-0-8-patch-adds-staggered-scheduled-jobs-and-faster-cli-streaming)

## 新闻网站

### 11. AICon 2026 北京站落幕，涛思数据介绍工业本体与智能问数（12 月 18–19 日）

由极客邦旗下 InfoQ 中国主办的 AICon 全球人工智能开发与应用大会·北京站 12 月 18–19 日落幕，900 余名从业者到场，来自北京大学、快手、蚂蚁集团、涛思数据、清华大学、阿里巴巴、火山引擎、腾讯、京东、微软、帆软、华为、网易、Google Cloud、Snowflake、亚马逊云科技等 40 余家企业与机构的 89 位专家与实践者分享。涛思数据创始人兼 CEO 陶建辉在《工业本体，让 AI 读懂你的数据》中介绍工业本体六层结构：底层接 SCADA、DCS、PLC、IoT 等数据源，存储层存入时序库与关系库，数据模型层定义工业对象、联系、决策行动与管控权限，信息组织层用树模型管目录、网络模型管关系，数据服务层给出数据目录、数据情景与数据标准，最上层面向人、AI Agents（MCP/CLI）与其他系统。产品侧「无问智推」按当前数据与行业知识推荐可视化面板与实时分析任务，可重新推荐；「智能问数」支持用语音或文字描述面板、分析任务与业务指标；面板智能解读一键给出背景、发现、结论与建议，事件根因分析结合行业知识库建立并验证假设，复杂事件调查由数小时降到几分钟。商业上 TDengine 对中小企业开放 5,000 测点、全部功能永久免费。大会分会场 13 个专题分两天排开，含知识工程、多智能体、评测与可观测性、生成式推荐等议题，会场另设 CLI 与 MCP 动手实验室。

- [InfoQ 报道（12/19）](https://www.infoq.cn/article/KXiE4f3RDyxdaekZcblZ)

### 12. DeepSeek 更新 3FS 并发布系统论文，日均处理超 100 万亿 token（12 月 18–19 日）

DeepSeek 12 月 18 日把开源分布式文件系统 3FS 的默认开发分支切换为 vnext，并首次发布 15 页系统论文，12 月 19 日多家媒体报道。论文披露 DeepSeek 日均处理超过 100 万亿 token，3FS 存储集群管理的数据总量约 1 EiB（约 1.15 百万 TB），超过 10% 的在线推理请求涉及超过 15 万 token 的长上下文；一周实际运行数据显示，DeepSeek-V4-Pro 与 DeepSeek-V4-Flash 的周均缓存命中率分别为 97.6% 与 95.0%。

- [观察者网硬科技早报转载（12/20）](https://chinaonchina.com/article/hard-tech-morning-brief-deepseek-processes-100-trillion-tokens-daily-domestic)

社交媒体分节今日未见可核实的直接相关新发布。

## 论文 / arXiv

### 13. KEEL：小模型数据 agent 的六层 harness（12 月 15 日提交，12 月 18 日交叉公告）

arXiv:2612.27703 于 12 月 15 日提交、12 月 18 日以 cross 类型公告，单作者。论文提出 KEEL，面向小模型数据 agent 的六层参考架构：语义上下文、带文本锚定实体链接的类型化意图编译、确定性时间接地、覆盖契约、带优雅降级的预算控制、无模型输出校验，每层对应已部署分析助手中的一类失败。评测在合成零售销售仓库上进行：24 家分店、118 道七类问题，五个 0.8B 至 4B 开放模型 4-bit 量化，运行于四核 Intel Xeon、16 GB 内存、无 GPU，经 llama.cpp 推理。由原始 text-to-SQL 换到完整 harness 后，0.8–2B 模型准确率由 17–37% 升至 75–85%，3–4B 模型增益收窄至 16–17 个百分点；Llama-3.2-1B 由 16.9% 升至 82.2%，高于无 harness 的 Qwen3.5-4B 的 67.8%，且速度约为其四倍；Qwen3.5-2B 由 37.3% 升至 84.7%。作者注明合成数据与模板化问题偏向固定规则，意图空间在设计时已知问题类型，结果衡量的是良好接口的价值而非对开放问题的泛化。

- [arXiv:2612.27703 公告页](https://arxiv.org/abs/2612.27703)

### 14. BAP-SQL v2：预算感知的 agentic text-to-SQL 观察规划（12 月 16 日修订，12 月 18 日替换公告）

arXiv:2608.02876 v2 于 12 月 16 日修订、12 月 18 日以 replace 类型公告，论文已被 AAAI 2027 接收，作者来自 Microsoft、Carnegie Mellon University 与 Georgia Institute of Technology。BAP-SQL 把观察形成作为预算控制环节：估计查询风险、必要时重写 SQL、把硬限制交给独立的运行时护盾，在通用 4B、专用 FINER-SQL 4B 与代码专用 7B 三种骨干上提升紧预算成功率。主设置 BIRD 派生任务下，较匹配 SFT 提升 3.4/3.6 个百分点，同时少用 4.5%/5.0% token；收益随模型能力与预算增大而减弱，在最宽松设置下相对匹配 SQL-RL 反转，且不减少数据库工作量。

- [arXiv:2608.02876v2 公告页](https://arxiv.org/abs/2608.02876v2)

## 今日回顾

12 月 19 日，Google Cloud 发布 ChatGPT Work Data agent 的 Looker 插件，经托管 MCP server 连接 LookML 语义层且查询继承行级访问控制；NVIDIA Auto-Ontology 评测工具包被报道以同题双条件比对本体增益，其榜单成绩为 BIRD-Interact 24.9% 第二、BEAVER 14.1% 第一；Folkfold 发布价值创造计划软件且引擎经 MCP 开放，Agentrail 在 Product Hunt 上线。12 月 20 日，Cosmo DataMind v1.1.5 新增 agent studio，Nous Research 发布 Hermes Agent v1.0.8 支持多 agent 共享项目。12 月 18 日，Google 介绍强化学习训练多轮 text-to-SQL agent 的开放配方，BIRD-dev 执行准确率升至 58.01%；AWS 介绍 Quick 对话式看板编辑；SAP 称销售绩效管理数据集成 add-on 已正式可用、含三个 Prophecy agent；MCP Python SDK v2.4.0 发布内置 OAuth 与 Agent Skills 扩展；DeepSeek 更新 3FS 并发布系统论文，披露日均处理超 100 万亿 token。12 月 18–19 日，AICon 北京站举行，涛思数据介绍工业本体与智能问数。论文方面，KEEL 与 BAP-SQL v2 于 12 月 18 日在 arXiv 公告。
