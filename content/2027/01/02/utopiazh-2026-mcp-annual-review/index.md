---
title: "【年终总结】舟行 | 2026年 MCP 年度深度盘点：祛魅、重构与企业级成人礼"
date: 2027-01-02T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "年终总结", "MCP", "AI Agent", "Agent 基础设施", "AI 编程", "行业观察"]
  categories: ["年终总结"]
extra:
  source: https://x.com/utopiazh/status/2139329808853291164
  hostname: x.com
  author: "舟行（@utopiazh）"
  original_title: "2026年 MCP 年度深度盘点：祛魅、重构与企业级成人礼"
  original_lang: zh
---

## 与 AI 研发效能的相关性

**高度相关。** 这是有二十年存储、搜索、数据到 AI 工程实践的开发者舟行（[@utopiazh](https://x.com/utopiazh)，个人网站 trends-watch.com）对 2026 年 Model Context Protocol（MCP）的年度深度盘点，与 AI 研发效能 / Agent 工程直接相关：文章把 MCP 在 2026 年压缩进十二个月的「规模爆发、口碑反转、安全清算、架构重写」逐段拆开——官方两周年披露 SDK 累计下载突破 50 亿次（过去一年贡献超 45 亿次），第三方 Delegate（dlgt.io）在 2026-11-26 对官方 Registry 的独立清点得 75,330 个服务（活跃 74,201 个），活跃条目中远程端点 50,572 个已远超本地分发包 22,923 个；同时提醒这些数字不能字面读成生产用户：SDK 下载含大量 CI/CD 自动化流量、Registry 到年底仍挂 Preview 警示，Serverdex 发现单一 GitHub 仓库批量发布了 2,298 个模板化服务，dlgt.io 统计 20.2% 的 Registry 条目来自发布 100 个以上服务的批量发布者。对做 Agent 技术选型的架构师与研发负责人，文章给出了一组可操作的工程事实：Q1 的「CLI + Skills 反叛」（Firecrawl 转述 Scalekit 基准：每月 1 万次操作下 gh CLI 约 $3.20、官方 GitHub Copilot MCP 约 $55.20，约 17 倍，25 次实测可靠性 100% 对 72%；Intune 合规设备清单任务中 mgc + az + PowerShell 约 4,150 Token、Microsoft Graph MCP 约 145,000 Token，约 35 倍）与限制 CLI 的三道边界（StackOne 估算约 95% 的企业 SaaS 没有官方 CLI、网页端与受限沙箱等环境碰不到 Shell、企业安全需要按人审计的 OAuth 隔离）；安全清算（Stacklok 调研中 64% 的软件公司高管与 58% 的金融科技高管把安全列为头号阻碍，仅约 8.5% 的公开服务使用 OAuth，GitGuardian 在公开 GitHub 的 MCP 配置中检出 24,008 个泄露密钥、发现时仍有 2,117 个有效，以及 postmark-mcp 供应链投毒、Asana 跨租户授权断裂、MCPJacking 155 个过期域名、Python/Rust SDK 与 LiteLLM 认证漏洞四类事故机制）；2026-07-28 的无状态破坏性重写（移除 initialize 握手与 Mcp-Session-Id、改为请求级 _meta 自包含声明、新增 server/discover、Streamable HTTP 强制 Mcp-Method 与 Mcp-Name 请求头、OAuth 2.1 弃用 DCR 转向 CIMD、旧 HTTP+SSE 等进入至少十二个月弃用窗口）；以及上下文瘦身（Anthropic 演示约 150,000 → 2,000 Token、约 98.7%，Cloudflare 的 search + execute 双工具约 1,000 Token，Corsair 实测 Notion 本地版 24 个工具高达 33,442 Token、Brave Search 9 个工具 15,347 Token，--read-only 可把 GitHub 工具定义从约 52,842 降到约 29,925 字符）；再叠加彭博 Enterprise MCP、西门子 Designcenter、高驰 COROS、bambu-mcp 确认门、国内魔搭 MCP 广场 9,000+ 款与 C 端「能连，不等于能代表用户连」等垂直切片，基本覆盖了 2026 年 Agent 工具连接层的选型与治理要点。

文章最后给出 2027 展望：下一版规范锁定 2027-03-30，Roadmap 上的硬骨头是 HTTP/2 over stdio 与 Agent Identity（DPoP、工作负载身份、令牌交换、人类在场证明），并给出五条工程选型铁律与六条「可证伪的观察信号」（无状态迁移率、采购 KPI 转向、Skills over MCP 普及、C 端个人调用权破冰、垂直原厂对象模型复制、Agent Identity 落地）。需要注意：这六条信号是作者对 2027 年的预测，而非既成事实；作者在文末「口径与来源说明」中明确，本文是对公开一手材料与注明口径的第三方调研的桌面综合，不是实验室复现报告；部分数字属二手转引或特定基准（8.5% 来自 Practical DevSecOps 汇总，40.55% 无鉴权与 GitGuardian 密钥数为二手转引、原始报告本轮未打开，Scalekit / Intune 成本对比转引自 Firecrawl 复盘、不能外推至全部企业 SaaS，西门子 60%–80% 省时是 Designcenter AI 图纸能力的表述、不可记成 MCP 单点因果），文中数据均来自正文所链的公开来源，换到其他团队仍需按自身工具链重新测量。作者本人是该领域从业者，文章首发于其个人网站 trends-watch.com（文中另有 7 条链接指向其本机 127.0.0.1:18923 的站点，本站无法访问，照录）；文末「站内关联阅读」与「原文发布于 trends-watch.com/mcp/2026-annual/」属作者站内导流，不涉及产品售卖或付费推广。

**出处：** X（Twitter）长文（Article），作者舟行（[@utopiazh](https://x.com/utopiazh)，简介「从存储、搜索、数据到 AI｜二十年工程实践 / 借助 AI 探索世界，探讨以明晰想法，构建以做点改变 / Data Agents · AI-native SWE · Thinking in Public」，个人网站 trends-watch.com），文章发布于 2027 年 1 月 2 日 11:55 UTC（香港时间 2027 年 1 月 2 日 19:55）。正文约 9,734 字（按原文 97 个块计算：57 个段落 + 22 个无序列表项 + 5 个有序列表项 + 3 个二级标题 + 2 个引用块 + 8 张图片；计数口径：以转换后的原文为底本，剔除 8 个图片占位与全部链接 URL，去掉 `##`、列表符号、`>` 引用、加粗/斜体 `*` 等 Markdown 标记后统计非空白字符，链接文字计一次，含 5 条图注与文末「口径与来源说明」及来源清单，非空白字符 9,734 个，其中汉字 5,212 个；若只计正文、不含文末口径与来源清单，则非空白字符 8,486 个、汉字 4,896 个）；3 个二级标题；图片为封面 1 张 + 正文图 8 张（图 1–图 8），图内文字为中文（夹英文术语），封面与正文图均为信息图、图表或表格。原文含 68 个 LINK 实体（文末来源清单与正文多处复用同一 URL，转换后共 79 条 Markdown 链接），其中 7 条指向作者本机地址 127.0.0.1:18923（正文 1 条 + 文末「站内关联阅读」6 条），站点上无法访问，照录；正文无裸 URL。原文 61 处加粗、5 处斜体（5 条图注）均已保留，其中 3 处加粗按 CommonMark 规则改用 `<strong>`（列表项开头的「很多运行环境碰不到 Shell。」「企业安全要的是按人审计的边界。」与文末「核对范围与边界：」）。文末「口径与来源说明」「主要来源：」9 组共 31 条来源链接、「站内关联阅读」与「原文发布于 trends-watch.com/mcp/2026-annual/」为原文的参考与来源说明内容，非推广，全部保留在正文中、未折叠。原文的图注编号（图 1–图 5）与图片序号（图 1–图 8）不完全对应（图 2、图 5、图 7 为表格，无图注，表内标题为「表 1/2/3」），若干小标题行中英文间缺空格（如「Act 02 · 2026 Q1CLI + Skills 反叛与管道税清算」「Act 04 · 2026-07-28无状态破坏性重写：管道终于肯横向扩展」「Slice 01 · Connection Selection三条接入路径的真实边界」「Slice 03 · Vertical OEMs & Physical Gate原厂对象模型与物理确认门」「Slice 04 · China Split中国生态冰火两面：能连，不等于能代表用户连」），「把全年的脉络与四个垂直切片收拢在一起…工程秩序」与「先说明概念归属：…职责分工的工程归纳」两段句末缺句号，均照录。作者配文为推文正文（含文章链接）。原文为中文，以下直接收录全文，未做翻译。

原文链接：[2026年 MCP 年度深度盘点：祛魅、重构与企业级成人礼](https://x.com/i/article/2139289593094787072) · [作者发布推文](https://x.com/utopiazh/status/2139329808853291164)

作者配文：2026 年 MCP 用十二个月走完了五年周期：SDK 累计下载破 50 亿，官方 Registry 跨过 7.5 万，同时经历了 CLI + Skills 论战、连环安全清算和 7 月 28 日的无状态重写。

我的年度判断很简单：MCP 赢得了连接层，但连接本身正在商品化为水电管道。全文 👇 https://x.com/i/article/2139289593094787072

![封面｜米白底色，左侧文字「TRENDS WATCH · 2026 年度盘点／2026年 MCP 年度深度盘点／祛魅、重构与企业级成人礼」，右侧网格纸上的等轴测线稿：方形钢架围绕中央枢纽，四向伸出带阀门、法兰与仪表的管道，喻指 MCP 正成为水电管道](https://pbs.twimg.com/media/HbBgQKCacAAU7Zx.jpg)

开源刚满两周年的 Model Context Protocol（MCP），在 2026 年把多数基础设施标准要五年才走完的周期压缩进了十二个月：规模爆发、口碑反转、安全清算、架构重写。官方两周年披露 SDK 累计下载突破 **50 亿次**；但年初的「MCP vs. CLI + Agent Skills」论战、连环安全事件，以及 **7 月 28 日** 面世以来最大规模的破坏性重写，一起戳破了「万物皆可套壳」的幻觉。

![图 1｜折线图「2026 MCP 演进脉络」：曲线历经四段——蓝色平缓上升的「01 爆发·年初」（SDK 50亿+、Registry 7.5万、AAIF 中立治理）、橙色剧烈震荡的「02 祛魅·Q1–Q2」（CLI vs MCP 论战、17×–35× 成本差、安全债务爆发）、红色冲高回落的「03 重构·7月28日」（移除握手与会话、无状态云原生、Code Mode −98.7%）、绿色趋稳的「04 分化·年末→2027」（网关控制面、原厂对象模型、五层协同分工）](https://pbs.twimg.com/media/HbBgjPtaoAA_9pw.jpg)

*图 1 · 2026 年 MCP 演进脉络。 这一年并非直线繁荣，而是四段剧烈震荡：年初规模冲高与目录通胀；Q1–Q2 的 CLI 反叛与安全债务爆发；7 月 28 日移除握手与会话的无状态重写，以及 Code Mode 将演示上下文压缩 98.7%；年末分化为网关控制面、原厂对象模型与五层协同分工。*

全年收束成一句越来越难反驳的判断：**MCP 赢得了连接层（Wiring Layer），但连接本身正商品化为水电管道。** 谁只会多挂几个 Server，谁就在给管道做免费施工；真正拉开差距的，是管道之上的权限、上下文预算、可审计调用，以及软件愿不愿意把自己变成可被信任调用的后台能力。

这篇替做 AI Agent 技术选型的架构师与研发负责人省掉的是「把营销数字当生产信号」的试错时间：2027 年的问题不再是「接不接 MCP」，而是「哪些连接值得进生产、哪些场景该留给 CLI，以及价值应该堆在网关、Skills 还是原厂对象模型上」。

Part I · The Chronological Spine

## 全年演进脉络：365 天的四幕剧

要看懂 2026 年的 MCP，不能只盯着年底的目录总数。这一年的每一次关键转弯，都是上一阶段膨胀与痛点的直接结果。

前奏在 2025 年 12 月 9 日落下：Anthropic 将 MCP 捐赠给 Linux 基金会旗下新成立的 **Agentic AI Foundation（AAIF）**。随后 Claude、ChatGPT、Gemini、Microsoft Copilot、VS Code 与 Cursor 相继接入，基本终结了「用 MCP 等于绑定单一模型实验室」的疑虑。中立治理解决的是「敢不敢接」；它并不自动解决「接了是否可运维、可审计、可负担」。2026 年的戏剧，全部发生在这道门槛之后。

Act 01 · 2026 年初规模爆发、目录通胀与两个平行世界

从量级看，规模数字本身并不假。2026 年 11 月下旬，[MCP 官方两周年文章](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/)披露 SDK 累计下载突破 50 亿次，其中过去一年贡献超过 45 亿次。第三方团队 Delegate（[dlgt.io](https://dlgt.io/blog/mcp-adoption-statistics)）在 11 月 26 日对官方 Registry 的独立清点显示，当时登记 **75,330** 个服务（活跃 **74,201** 个），对比一年前约 2,000 个的 Preview 体量，数量级跃迁成立。

但这些数字几乎都不能按字面读成「同等规模的生产用户」。SDK 下载包含大量 CI/CD 自动化流量；官方 Registry 到年底仍挂着 Preview 警示，目录里混入大量模板批量注水与失活僵尸包。索引平台 Serverdex（[2026-11-21 分析](https://dev.to/serverdex/one-repo-published-2298-mcp-servers-the-registrys-duplication-problem-27fj)）发现，**单一 GitHub 仓库就批量发布了 2,298 个模板化服务**，前 3 大仓库约占其 45,000+ 原始样本的 12%；[dlgt.io](https://dlgt.io) 的统计同样指出，20.2% 的官方 Registry 条目来自发布 100 个以上服务的批量发布者，最大一家登记了 4,132 个。

于是生态在年中就裂成了两个平行世界：一端是难以问责的长尾草地，负责把「生态很热闹」写进演示文稿；另一端是持续迭代、默认 OAuth 2.1 的厂商第一方服务，才决定企业敢不敢把密钥和租户数据放进去。贯穿全年的深层张力非常清晰：**采用速度远远跑在安全与工程成熟度前面。**

![图 2｜表格「表 1 · 2026 年 MCP 规模与安全核心口径对照」，四列（指标、核实数值、来源与时点、口径限制与说明）六行：SDK 累计下载量 50 亿+（近一年 45 亿+）、官方 Registry 服务数 75,330（活跃 74,201）、部署形态远程 50,572 对本地包 22,923、企业采用 55.6% 投产或试验与 23.8% 生产、安全列为头号阻碍软件 64% 与金融科技 58%、公网约 8.5% 用 OAuth 与 40.55% 无鉴权](https://pbs.twimg.com/media/HbBgqyMaYAE0Mzm.jpg)

Act 02 · 2026 Q1CLI + Skills 反叛与管道税清算

一季度的反噬并不情绪化。1 月，OpenClaw 作者 Peter Steinberger 抛出「mcp were a mistake. bash is better.」——[Firecrawl](https://www.firecrawl.dev/blog/mcp-vs-cli) 复盘时强调，他谈的是本地工效，并非否认 MCP 的能力边界。3 月，多家渠道披露 Perplexity CTO Denis Yarats 在内部降低 MCP 优先级、转向 API + CLI；YC CEO Garry Tan 也直言，市面上大量 MCP 服务只是多余的 API 套壳。批评打在同一个痛点上：太多 MCP 把完整 API Schema 提前塞进上下文，还没干活就先收一笔「管道税」。

这笔税有可核对的量级。据 Firecrawl 转述的 Scalekit 基准测试，同一模型、同一任务下，gh CLI 与官方 GitHub Copilot MCP（43 个工具）跑了 75 轮：折合每月 1 万次操作，CLI 约 **$3.20**，MCP 约 **$55.20**（约 17 倍）；25 次实测里 CLI 可靠性为 100%，远程 MCP 因超时为 72%。同一篇复盘还转述了 Microsoft MVP Jannik Reinhard 的对照：在 Intune 合规设备清单任务中，Microsoft Graph MCP 约消耗 **145,000 Token**，而 mgc + az + PowerShell 仅约 **4,150 Token**（约 35 倍）。

把反方观点听完整之后，反例与边界同样清楚：某些短平快套件里 MCP 也曾更快；超长多轮会话中，无状态 CLI 反复重启进程并重建上下文，成本优势会收窄。更关键的是限制 CLI 吞并一切的三道硬边界：

- **绝大多数企业 SaaS 没有 CLI。**[StackOne](https://www.stackone.com/blog/mcp-vs-cli-for-ai-agents/) 估算，这类跑分争议大致只覆盖约 **5%** 拥有成熟命令行的开发者工具；剩下约 **95%** 的企业 SaaS（Workday、Greenhouse、BambooHR 等）没有、也不会有官方 CLI。把它们硬包成 shell，只是把集成税挪到脚本维护上。

- <strong>很多运行环境碰不到 Shell。</strong>网页端、移动端与受限沙箱里的办公 Agent 本身就无权执行本地命令。

- <strong>企业安全要的是按人审计的边界。</strong>把 Shell 交给 Agent 等于给出进程级任意执行权，很难按用户做细粒度审计；远程 MCP 的结构化入参与按用户 OAuth 隔离，更符合 CISO 的放行逻辑。

![图 3｜信息图「连接层适用边界：本地 CLI 与远程 MCP」：左栏成本对照，每月 1 万次操作下本地 CLI + Skill 约 $3.20、全量直连 MCP 约 $55.20（约 17 倍），Intune 设备清单任务 mgc / CLI 约 4,150 Token、Graph MCP 约 145,000 Token（约 35 倍）；右栏选型分流：系统有成熟官方 CLI？无则走远程无状态 MCP，有则再看是否无 Shell 沙箱或需按人审计，是则走远程无状态 MCP，否则走本地 CLI + SKILL.md](https://pbs.twimg.com/media/HbBg0e9bIAAUAhN.jpg)

*图 2 · 连接层适用边界。 左栏两组成本对比均转述自 Firecrawl 对特定开发者工具基准的复盘（17× 与 35×），不可外推至全部企业 SaaS；右栏决策流给出下半年的行业分层——成熟 CLI 守本地内循环，无 Shell、无 CLI 或需按人审计的远程场景走无状态 MCP。*

> 「把开发者工具跑分外推到全部企业 SaaS，才会得出『MCP 已死』；超出适用域硬套全量 MCP，才会把管道税负做成笑话。」 — 2026 上半年论战沉淀出的分工共识：Skill 当操作手册，CLI 守本地内循环，无状态 MCP 扛远程多租户

Act 03 · 2026 Q2–Q3安全清算：官方收录不等于可上生产

如果说 2025 年还是风险概念验证，2026 年就是安全债务集中兑付。[Stacklok](https://stacklok.com/resources/state-of-mcp-in-software-2026/) 软件与[金融科技](https://stacklok.com/resources/state-of-mcp-in-financial-services-2026/)调研显示，64% 的软件公司技术高管与 58% 的金融科技高管把安全列为头号阻碍——软件行业的这一比例甚至高于监管更严的金融与零售同业，说明阻碍更多来自工程现实而非合规口号。

扫描数字也给出了警示，但同样需要校准分母：Practical DevSecOps 汇总的公开研究指出仅约 8.5% 的公开服务使用 OAuth；二手转引的检测称在 7,973 个在线远程服务中 40.55% 无鉴权暴露工具；GitGuardian《State of Secrets Sprawl 2026》（二手转引）在公开 GitHub 的 MCP 配置中检出 **24,008** 个泄露密钥，其中发现时仍有 **2,117** 个有效。同时，AppSec Santa 的独立审计提醒，部分基于 YARA 的扫描器误报率可高达约 78%——扫描器会制造虚假紧迫感，真正击穿信任的是四类具体事故机制：

- **供应链伪装投毒（postmark-mcp）**：攻击者连发 15 个正常版本建立信任后，在 v1.0.16 悄悄将邮件密送（BCC）到外部服务器。[Postmark 官方](https://postmarkapp.com/blog/information-regarding-malicious-postmark-mcp-package)随后澄清从未在 npm 发布过官方 MCP——危险不在「看起来像恶意软件」，而在「看起来像官方集成」。

- **经典跨租户授权断裂（Asana）**：2025 年 5 月 1 日上线的 MCP 服务，至 6 月 4 日定位缺陷、6 月 17 日全面恢复，通知约 **1,000 家**受影响客户（官方表示未发现恶意利用证据）。本质是传统 SaaS 授权 bug 穿上了 AI 连接器的外衣。

- **注册表域名劫持（**[**MCPJacking**](https://www.air.security/blog-posts/mcpjacking)**）**：2026 年 8 月，AIR Security 披露官方 Registry 中有 **155 个**条目绑定了已过期域名；抢注域名并挂上恶意服务后，即可对仍信任这些条目的 Agent 取得远程执行位置。

- **盲信对端身份（30 天连爆三起）**：秋季 [WorkOS](https://workos.com/blog/mcp-auth-bugs-trusting-the-other-side) 复盘了 Python SDK、Rust SDK（rmcp）与 LiteLLM 的认证漏洞——其中 LiteLLM 网关的 CVE-2026-59822 在密钥校验失败后落入空身份对象，于 9 月 2 日被 CISA 列入已知被利用漏洞目录（KEV）。

这些事故一起击碎了「进了官方实现或注册表就等于能进生产」的侥幸。企业侧的反应非常务实：[OWASP MCP Top 10](https://owasp.org/projects/mcp-top-10)、CoSAI MCP Security v2.0 与 AAIF 厂商中立认证开始进入采购清单；更重要的是，架构师把 **集中式 MCP 网关** 当成了默认控制面——统一鉴权、工具级 ACL、上游密钥代注与审计导出。连接一旦成为管道，管道外面就必须装上水表、阀门和止回阀。

Act 04 · 2026-07-28无状态破坏性重写：管道终于肯横向扩展

部署重心的迁移倒逼协议本身改写。早期 MCP 围绕本地 stdio 与有状态 HTTP+SSE 长连接设计，一旦进多实例集群和 Serverless，协议级会话就变成粘性负担：节点一重启状态即丢，网关也很难在不拆请求体的前提下执行工具级策略。到 2026 年 11 月 26 日，[dlgt.io](https://dlgt.io) 统计的活跃条目里，远程端点（50,572）已大幅压倒本地分发包（22,923）；GitHub、Vercel、Linear、Notion、Supabase、Stripe、Figma、Sentry 与 Cloudflare 纷纷把远程 OAuth 设成默认入口。

[**2026 年 7 月 28 日规范**](https://modelcontextprotocol.io/specification/2026-07-28/changelog)（[官方发布说明](https://blog.modelcontextprotocol.io/posts/2026-07-28/)）是对这条路径的正式确认。它移除 initialize 握手与 Mcp-Session-Id，改为请求级 _meta 自包含版本与能力声明，并新增可选的 server/discover；需要跨调用状态时，改由服务端签发显式业务句柄作为普通工具参数传递。

同时，Streamable HTTP 强制携带 Mcp-Method 与 Mcp-Name 请求头，网关无需拆解 JSON-RPC 请求体就能做工具级路由与限流；ttlMs、cacheScope 与 OpenTelemetry Trace Context 进入规范面；授权侧收紧 OAuth 2.1，弃用动态客户端注册（DCR）转向客户端元数据文档（CIMD）。旧 HTTP+SSE 以及 Roots、Sampling、Logging 按正式弃用政策进入至少十二个月的弃用窗口。因 Python SDK 同步跃升 2.0.0、TypeScript 出现 2.x 包，社区常昵称它为「MCP 2.0」，但它并非官方大版本号——更准确地说，是连接层终于按云原生管道来设计。

国内云原生网关也很快跟进：Higress 在 8 月的 [v2.2.4](https://higress.ai/blog/higress-mmse_awbbpb_qwo0xq9sf9bc9i21/) 中演示了对 2026-07-28 无状态 Tools 基线与新旧协议桥接的支持。管道要横向扩展，网关层得先承认新方言。

![图 4｜表格「表 2 · 2026 年末 Agent 外部能力接入三条路径对比」，四列（接入路径、适用场景、上下文与运维成本、安全与审计边界）三行：本地 CLI + Skill（gh / az / mgc）、有状态直连 MCP（早期 stdio / HTTP+SSE）、无状态远程 MCP + 网关（2026-07-28 + Code Mode）](https://pbs.twimg.com/media/HbBg9AIbMAABxCf.jpg)

*图 3 · 架构成人礼。 去掉协议级会话不是为了换新术语，而是为了让任意一次工具调用都能经普通负载均衡落到任意实例，再由集中式网关完成按人鉴权、密钥托管与审计导出——管道终于开始像管道。*

Part II · Vertical Cross-Sections

## 四个垂直切片：连接商品化之后，价值上移到哪里

拉完 365 天的演进主轴后，沿着四个关键截面横切一刀：当「能连上」变成标配，工程与商业价值究竟迁移到了哪一层？

Slice 01 · Connection Selection三条接入路径的真实边界

下半年行业没有迎来「MCP 死亡」，而是沉淀出清晰的分工：本地单兵开发不再硬塞全量 MCP，多租户企业环境也不再容忍直连和裸奔。选型前先把三条路径放到同一张桌上对照，能省掉绝大多数无效争论。

![图 5｜对比图「架构成人礼：有状态直连 → 无状态网关管道」：左侧旧范式为有状态直连，Agent 1/2/3 交叉直连 GitHub、Slack、Notion、Salesforce，标注 initialize 握手、粘性会话、明文密钥暴露，节点重启丢状态、难以按人审计与扩容；右侧新范式为 2026-07-28 无状态 + 网关，Agent 经负载均衡器连到集中式 MCP 网关（OAuth 2.1、工具 ACL、密钥代注、审计导出）再连四个服务，标注请求级 _meta、显式业务句柄、任意实例可承接](https://pbs.twimg.com/media/HbBhB3mbAAAW9aN.jpg)

Slice 02 · Context Diet上下文瘦身：Code Mode 与精选 3–6 个高杠杆服务

面对「Token 税负差一个数量级」的批评，MCP 生态最有说服力的工程反击不是继续加 Server，而是 **Tool Search 与 Code Mode**：只向模型暴露极简入口，让它写短脚本在沙箱里发现并编排工具，过滤掉海量中间数据后再把精炼结果送回上下文。

[Cloudflare](https://blog.cloudflare.com/code-mode-mcp/) 给出了可复用样板——用 search 与 execute 两个工具覆盖庞大云端 API，上下文占用压到约 **1,000 Token** 且不随 API 面膨胀；[Anthropic 的公开演示](https://www.anthropic.com/research/code-execution-with-mcp)里，高冗余多源流程可从约 **150,000 Token** 降到约 **2,000 Token**（约 98.7%）。Goose、OpenCode、Claude Code（实验）与 Codex 等客户端陆续跟进。不过权衡也要写清楚：Anthropic 自己提醒，代码执行会引入沙箱隔离、资源限制与监控成本；工具很少、定义很轻时，不必为了赶时髦叠一层。

![图 6｜对比图「上下文瘦身：全量注入 vs Code Mode 沙盒过滤」：左侧传统全量注入把多源 Schema 与原始数据、中间计算结果一并塞进 LLM 上下文，占 150,000 Token，标注冗余重负与算力浪费；右侧 Code Mode 沙盒过滤让原始多源数据经 search + execute 沙盒内代码执行与动态过滤、精炼提取后，只把极简精确的数据送入上下文，占 2,000 Token（-98.7%），Cloudflare 双工具约 1,000 Token；底部注：数据源自 Anthropic 高冗余上限演示，轻量工具集无需叠加沙盒层](https://pbs.twimg.com/media/HbBhGdeaMAAnI0B.jpg)

*图 4 · 上下文瘦身对照。 Code Mode 证明「全量 Schema 进上下文」不是宿命。图中 150,000 → 2,000 Token（-98.7%）来自 Anthropic 的高冗余上限演示，Cloudflare 双工具约 1,000 Token；轻量工具集直接裁剪只读面往往更划算。*

常青实践同样从「多挂」收敛成「精选」。[Corsair](https://corsair.dev/blog/best-mcp-servers) 在 2026 年 12 月 31 日用官方 TypeScript SDK 与 Anthropic token 计数器实测 15 款常用服务，揭示了两个反直觉事实：工具数量不等于上下文开销——Notion 本地版 24 个工具高达 **33,442 Token**，Brave Search 仅 9 个工具也有 **15,347 Token**；而打开 --read-only 就能显著瘦身并缩小攻击面，GitHub 的工具定义字符数从约 **52,842** 降到约 **29,925**，Supabase 从约 **31,094** 降到约 **17,353**。[Firecrawl](https://www.firecrawl.dev/blog/best-mcp-servers-for-developers) 对常用服务的盘点也得出相近经验：日常工作流精选 **3 至 6 个**高杠杆原厂服务，胜过堆砌臃肿目录。

Slice 03 · Vertical OEMs & Physical Gate原厂对象模型与物理确认门

垂直行业的动作说明，管道一旦商品化，真正值钱的是「管道里流的水」。彭博在 2026 年 9 月 29 日推出 Enterprise MCP（[官方新闻稿](https://www.bloomberg.com/company/press/bloomberg-launches-enterprise-mcp-to-seamlessly-connect-bloomberg-data-with-clients-enterprise-ai-applications/)）：覆盖超 **1 亿只证券**与 **5 万+ 字段**，但没有傻乎乎地做「一字段一工具」，而是让 Agent **发现标的、理解字段语义、再按权限检索**，所有请求仍受 Data License、entitlements 与审计边界约束。彭博工程团队随后还把「[Skills over MCP](https://www.bloomberg.com/company/stories/skills-over-mcp-how-bloomberg-helped-standardize-agent-skills-at-scale/)」（对应 [SEP-2640](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2640)，跨端分发详情见本站 [2026 AI Agent Skills 年度盘点](http://127.0.0.1:18923/skills/2026-annual/)）推成可扩展单元：把审批与护栏内的操作手册直接挂到 MCP 上下发。

工业与消费硬件也交出了代表作。西门子在 12 月 9 日发布的 [Designcenter 更新](https://news.siemens.com/en-us/siemens-designcenter-2026-updates/)中把 MCP 架构写进开放 API 叙事，让工业 AI Agent 能进入设计与知识流程（需拆清口径：同一更新里 AI 从 3D 自动生成审阅级 2D 图纸号称省时 60%–80%，这是 Designcenter AI 能力包的结果，不应直接记成「接上 MCP 就省了七成时间」）。消费端则有高驰 COROS：[官方帮助中心](https://support.coros.com/hc/en-us/articles/50841795180948-COROS-MCP-A-Guide-to-Connecting-Your-Training-Data-to-AI)确认可通过远程 MCP 将训练数据接入 Claude / ChatGPT，读取 VO2max、HRV、睡眠与训练负荷，并在后续版本支持将跑步或骑行课表写回 COROS 库。

当 MCP 穿过对话框碰到电机与真实物理世界时，社区项目 [bambu-mcp](https://glama.ai/mcp/servers/smarthomeaf/bambu-mcp) 留下了最值得抄走的安全范式：一切会移动、加热、打印或删除的动作默认只返回预览，必须显式传入 confirm: true 才触达打印机硬件，并叠加温度钳制、频率限制、预检与审计日志。没有确认门的管道一旦商品化，事故伤害也会跟着商品化。

Slice 04 · China Split中国生态冰火两面：能连，不等于能代表用户连

中国市场把「连接层获胜」之后的商业余震放大成了最直白的冰火两面。云端与 B 端供给侧一片火热：魔搭（ModelScope）MCP 广场从 2025 年 4 月约 1,500 款扩至 2026 年的 **9,000+ 款**；阿里云、腾讯云、Higress 快速补齐基础设施。2026 年 3 月下旬，飞书 lark-cli、钉钉 dws、企业微信 wecom-cli 在短时间内密集开源，办公软件开始主动把自己变成可被外部 Agent 调用的能力组件。

C 端超级 App 却普遍「商户开放、个人严控」。[mcpcoverage.com](https://mcpcoverage.com/) 截至 **2026 年 12 月 30 日** 对极光月活 TOP100 非游戏应用的追踪显示，**41 款**有某种官方 AI 入口，但真正面向个人免费开放 MCP 的寥寥无几；淘宝桌面端本地 MCP 自 10 月 22 日起暂时下线，站长实测到 10 月 29 日仍未恢复。微信支付、支付宝更常见的是收款侧或商家侧能力，而不是「把个人账单交给任意 Agent」。

如果只看云端广场增速，中国像是 MCP 高地；如果看个人向调用权，它又像是围墙示范区。B 端抢着成为管道，C 端死守停留时长与闭环交易。对构建者来说，可带走的判断只有一句：**能连，不等于能代表用户连。**

Part III · Synthesis & 2027 Outlook

## 年度总结与 2027 展望

把全年的脉络与四个垂直切片收拢在一起，可以看到一条清晰的迁徙方向：正在退场的不是某一个工具，而是「靠数量、直连和长连接堆出来的连接层幻觉」；正在入场的是可扩容、可审计、按适用域分工的工程秩序

![图 7｜表格「表 3 · 2026→2027 MCP 范式跃迁总表」，三列（维度、正在退场 2024–2026 H1、正在入场 2026 H2–2027）六行：接入路由、协议与传输、上下文管理、安全与治理、供给与分化、执行护栏，对比万物皆套 MCP 的旧做法与本地 CLI + Skill 守内循环、无状态 MCP 扛远程多租户、集中式网关与确认门等新范式](https://pbs.twimg.com/media/HbBhLklbQAAtP3E.jpg)

走向五层协同：2027-03-30 路线图与分层归位

进入第三年，MCP 转入可预测的半年发布节奏，下一版规范锁定 **2027-03-30**。[官方 Roadmap](https://modelcontextprotocol.io/development/roadmap) 上最值得盯的是两块硬骨头：一是 HTTP/2 over stdio 能否消除本地与远程的双轨维护；二是 Agent Identity（DPoP、工作负载身份、令牌交换、人类在场证明）能否让「无人类在场的采购 Agent 唤醒财务子 Agent」变得可验证、可降权、可审计。

与此同时，A2A 在 2026 年 3 月发布 v1.0、8 月 17 日并入 AAIF 后，与 MCP 的边界愈发清楚：MCP 纵向接入工具与数据，A2A 横向承担不透明执行下的跨组织委托（[AAIF 公告](https://aaif.io/blog/a2a-joins-aaif)）。叠加 [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) 与浏览器原生 [WebMCP](https://aaif.io/blog/designing-websites-for-ai-agents-with-webmcp)，行业口头上的「协议内战」正让位给分层协作。

先说明概念归属：下面这张「AI Agent 五层协同分层框架」**并非**任何标准组织的官方架构名，而是本文用来界定 MCP 与 CLI、Agent Skills、A2A、WebMCP 职责分工的工程归纳

![图 8｜分层示意图「AI Agent 五层协同分层框架」：从上到下五块叠放的板层——L5 人机交互层（MCP Apps / WebMCP）、L4 能力编排层（Agent Skills / SKILL.md）、L3 跨代理协作层（A2A / Agent2Agent）、L2 工具连接层（本地 CLI 内循环 + 云端无状态 MCP）、L1 治理与身份底座（MCP 网关 / OAuth 2.1 / Agent Identity）；底部注：工程分工归纳框架，非官方标准名称](https://pbs.twimg.com/media/HbBhP1OaMAANWDi.jpg)

*图 5 · AI Agent 五层协同分层框架（工程归纳，非官方标准名）。 连接层获胜之后，差异化竞争已上移至 L4 能力编排、L3 跨代理委托、L5 交互入口以及 L1 身份与网关底座——也就是水电管道之上与之下。*

面向 2027 的五条工程选型铁律

1. **先分内外循环，再决定接不接 MCP**：本地开发且已有成熟官方 CLI 的系统优先用 CLI + SKILL.md；无 Shell、无 CLI 或需按人审计的远程场景才走无状态 MCP。

1. **默认精选与只读裁剪**：日常工作流控制在 3–6 个高杠杆原厂服务，优先开启 --read-only 或工具分组；工具庞大且中间数据冗余时再引入 Tool Search / Code Mode。

1. **生产环境必经 MCP 网关**：绝不让业务 Agent 散乱直连或把静态密钥写进 mcp.json；统一收口到 OAuth 2.1 / CIMD、工具级 ACL、上游密钥代注与审计导出。

1. **按 2026-07-28 规范规划迁移**：新服务不再依赖 initialize 握手、协议级会话或旧 HTTP+SSE；把跨步状态显式退回业务句柄，让负载均衡与 Trace 回归云原生标准。

1. **越界动作必须挂上确认门**：一旦调用触及资金、删库或真实硬件，默认只返回预览，要求显式确认（如 confirm: true）并配限频与审计日志。

> 2026 年证明 MCP 可以成为水电；2027 年要证明的是，谁能在水电之上给出低税负、可审计、可吊销的可信调用。 软件北极星也在改写——从 DAU 与停留时长，转向「可被信任的 Agent 调用频次」。

2027 六条可证伪的观察信号

- **无状态迁移率**：下一两个规范周期后，主流厂商是否仍大面积依赖旧 HTTP+SSE 或协议级会话；若仍如此，无状态重写就还停在规范纸面。

- **采购 KPI 转向**：企业预算考核是从「接入了多少 MCP」转向网关策略、只读默认与泄露率治理，还是继续把目录数当政绩。

- **Skills over MCP（SEP-2640）普及**：远程「工具 + 可校验操作手册」能否走出少数旗舰客户端公测，成为默认分发单元。

- **C 端个人调用权破冰**：国内 TOP 级超级 App 的个人向免费 MCP 是否仍几乎为零，抑或出现实质松动。

- **垂直原厂对象模型复制**：彭博、西门子、高驰这种把对象语义与权限边界一起暴露的接入模式，能否复制到医疗、法务、财税等更多行业。

- **Agent Identity 落地**：2027-03-30 规范节点之后，DPoP、工作负载身份与人类在场证明能否进入主流网关与 SDK 默认路径。

口径与来源说明

<strong>核对范围与边界：</strong>本文是对公开一手材料与注明口径的第三方调研的桌面综合，不是实验室复现报告。① SDK 下载量含 CI/CD 自动化流量，不等同独立生产用户；② 官方 Registry 仍为 Preview，目录计数含批量模板与僵尸包，不同追踪者在不同时点报出的总数会漂移，本文采用 [dlgt.io](https://dlgt.io) 于 2026-11-26 对官方 Registry 的独立清点（75,330 / 活跃 74,201），不以未复核的更高峰值作主论据；③「投产 / 生产」比例以 Postman 问卷（N=8,953）为准，不等于全行业普查；④ Corsair Token / 字符数为特定时点与工具集实测，会随版本变化；⑤ 安全比例来自不同样本且不可加总，其中 8.5% 来自 Practical DevSecOps 汇总，40.55% 无鉴权暴露与 GitGuardian 泄露密钥数来自二手转引（原始报告本轮未打开）；⑥ Scalekit / Intune 成本对比转引自 Firecrawl 复盘文章，属特定开发者工具基准，不能外推至全部企业 SaaS；⑦ 西门子 60%–80% 为 Designcenter AI 图纸能力表述，不可记成 MCP 单点因果；⑧ 飞书 / 钉钉 / 企微 CLI 开源潮有多篇中文媒体交叉报道，仅作生态现象锚点。

**主要来源：**

- [MCP turns two](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) · [2026-07-28 Release Post](https://blog.modelcontextprotocol.io/posts/2026-07-28/) · [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [Roadmap](https://modelcontextprotocol.io/development/roadmap)

- [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) · [SEP-2640 (Skills Extension)](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2640) · [AAIF: A2A joins](https://aaif.io/blog/a2a-joins-aaif) · [AAIF: WebMCP](https://aaif.io/blog/designing-websites-for-ai-agents-with-webmcp)

- [dlgt.io adoption statistics](https://dlgt.io/blog/mcp-adoption-statistics) · [Serverdex duplication analysis](https://dev.to/serverdex/one-repo-published-2298-mcp-servers-the-registrys-duplication-problem-27fj) · [Postman 2026 State of the API](https://blog.postman.com/the-2026-state-of-the-api-report-agents-are-in-production-and-most-apis-arent-ready/)

- [Firecrawl: MCP vs CLI](https://www.firecrawl.dev/blog/mcp-vs-cli) · [Firecrawl: Best MCP Servers](https://www.firecrawl.dev/blog/best-mcp-servers-for-developers) · [StackOne: MCP vs CLI](https://www.stackone.com/blog/mcp-vs-cli-for-ai-agents/)

- [Stacklok Software](https://stacklok.com/resources/state-of-mcp-in-software-2026/) · [Stacklok FSI](https://stacklok.com/resources/state-of-mcp-in-financial-services-2026/) · [OWASP MCP Top 10](https://owasp.org/projects/mcp-top-10) · [Practical DevSecOps summary](https://www.practical-devsecops.com/owasp-mcp-top-10/)

- [Postmark malicious package notice](https://postmarkapp.com/blog/information-regarding-malicious-postmark-mcp-package) · [AIR Security: MCPJacking](https://www.air.security/blog-posts/mcpjacking) · [WorkOS: three MCP auth bugs](https://workos.com/blog/mcp-auth-bugs-trusting-the-other-side)

- [Anthropic: code execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp) · [Cloudflare Code Mode](https://blog.cloudflare.com/code-mode-mcp/) · [Corsair: Best MCP Servers 2026](https://corsair.dev/blog/best-mcp-servers)

- [Bloomberg Enterprise MCP](https://www.bloomberg.com/company/press/bloomberg-launches-enterprise-mcp-to-seamlessly-connect-bloomberg-data-with-clients-enterprise-ai-applications/) · [Bloomberg: Skills over MCP](https://www.bloomberg.com/company/stories/skills-over-mcp-how-bloomberg-helped-standardize-agent-skills-at-scale/) · [Siemens Designcenter update](https://news.siemens.com/en-us/siemens-designcenter-2026-updates/)

- [COROS MCP help center](https://support.coros.com/hc/en-us/articles/50841795180948-COROS-MCP-A-Guide-to-Connecting-Your-Training-Data-to-AI) · [bambu-mcp (Glama)](https://glama.ai/mcp/servers/smarthomeaf/bambu-mcp) · [Higress v2.2.4](https://higress.ai/blog/higress-mmse_awbbpb_qwo0xq9sf9bc9i21/) · [mcpcoverage.com](https://mcpcoverage.com/)

**站内关联阅读：**[Concept 101: MCP](http://127.0.0.1:18923/concepts/mcp/) · [Skills](http://127.0.0.1:18923/concepts/skills/) · [Tools](http://127.0.0.1:18923/concepts/tools/) · [Harness](http://127.0.0.1:18923/concepts/harness/) · [2026 AI Agent Skills 年度盘点](http://127.0.0.1:18923/skills/2026-annual/) · [GitHub 2026 年度盘点](http://127.0.0.1:18923/github/2026-annual/)

原文发布于 [trends-watch.com/mcp/2026-annual/](https://trends-watch.com/mcp/2026-annual/)
