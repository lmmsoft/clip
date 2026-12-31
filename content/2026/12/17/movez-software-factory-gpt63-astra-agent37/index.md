---
title: "Movez | 如何用 GPT-6.3 Astra 和 agent37 通宵搭出一个软件工厂（完整教程）"
date: 2026-12-17T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI 编程", "AI Agent", "软件工厂", "提示词", "上下文工程", "验证工程", "人机协作"]
  categories: ["AI"]
extra:
  source: https://x.com/0xmovez/status/2133566261262995619
  hostname: x.com
  author: "Movez（@0xMovez）"
  original_title: "How to Build a Software Factory with GPT-6.3 Astra and agent37 overnight ( Full-course )"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是一篇面向开发者的完整操作教程，主题是「软件工厂」：用 GPT-6.3 Astra 的 Persistent 模式当工头、Astra medium 当工人、Astra low 当评审，配合 AGENTS.md、结构化工单队列（outcome / constraints / verify / budget 四个字段）、纯代码实现的闸门（通过 exec 跑 verify、diff 预算、独立评审 fork、停止规则）、cron 定时开工与晨报，在 Agent37 的常开沙箱上让整夜无人值守的编程流水线跑起来。它与 AI 研发效能（AI 编程、Agent 编排、研发流程、工程效能、工作方式变更）的连接点非常直接：把「提示词」升级为可排队、可验收的工单，把「相信模型自述」换成「由代码判定 exit code」，把单次会话换成「工头 + 每张工单一个全新沙箱 + 评审独立 fork」，并给出 12 条可直接复用的工厂提示词、8 条来自 OpenAI 团队的做法和第一晚的分步清单，几乎每一步都对应研发流程里可落地的工作单元、评审与准入控制。

需要提示的是：文中关于模型能力与性能的说法（GPT-6.3 Astra 的表现、Persistent 模式可长时间运行、3 倍用量、OpenAI 团队「约 100 万行代码、1,500 个已合并 PR」、Claire Vo「12 小时删 25 万行」、Armin Ronacher「35 小时、约 1,200 美元 API 费用却无有价值产出」、Theo 的 T3 Code 遥测、Kagawa 的观察、Earendil SlopCodeBench、Davis7 同时跑数百个实例等）均为作者转述或引用的推文观点与个案，**未经验证**，多数无法独立复核；Agent37 的产品能力（模板、快照、fork、Neon 分支、cron、exec、网络白名单、计费等）和文中金额（如 $0.006/小时、$0.08/GB-月、示例夜 $78.60 的 token 估算等）来自 Agent37 文档/页面或作者示意，价格与功能可能变化；Claude Fable 5.2 与 Astra 的 token 费率对比也仅为推文说法。全文带有对 Agent37 与 GPT-6.3 Astra 的推荐/推广性质（含作者 Substack 与 Agent37 链接），迁移到自己的团队前需要重新测量成本、通过率与安全性。原文为英文，以下为全文中文翻译，覆盖原文全部章节与段落（含 8 条 OpenAI 团队提示词、12 条工厂提示词、第一晚清单与结语）；真实代码块保留原文，仅将代码注释译为中文，提示词/指令类文本译为中文；嵌入推文文字已译为中文并保留原链接，媒体未收录。

**出处：** X（Twitter）长文（Article），作者 Movez（[@0xMovez](https://x.com/0xmovez)，简介：Content creator | AI researcher & agentic builder | CEO @beyond_xai），2026 年 12 月 17 日 14:13 UTC（香港时间 12 月 17 日 22:13）随推文发布。原文为英文，约 2.2 万英文字符，共 13 个一级章节（工厂工作原理、01–08 步骤共 8 节、来自 OpenAI 团队的 8 条提示词、12 条工厂提示词、第一晚清单、结语），含封面与正文图 1–16（图内文字均为英文，多为作者制作的流程/架构图，以及 Agent37 官网、文档、文件浏览器、终端与 Slack 截图）、13 条嵌入推文；图片均引用原文托管地址。本文为全文中文翻译，覆盖全部章节与段落。

原文链接：[How to Build a Software Factory with GPT-6.3 Astra and agent37 overnight ( Full-course )](https://x.com/i/article/2133546164611858432) · [作者发布推文](https://x.com/0xmovez/status/2133566261262995619)

作者配文：GPT-6.3 Astra 是构建自主软件工厂最强的模型，而 99% 的人还在每条提示词上守着看。 / AGENTS.md + 一个工单队列 + Persistent 模式 = 你睡觉时它在交 PR。 / 在这门提示词课程里，我用 8 个步骤演示怎么做：https://x.com/i/article/2133546164611858432

![封面｜封面图：左侧大字「Software factory on Astra 6.3」（配 OpenAI 标志）与「ships 8 PRs while you sleep · 22:30 → 07:30」「on Agent37 sandboxes · Full-course」；右侧是 3D 插画工厂「GPT-6.3 Astra persistent mode」，传送带上印着 PR 的箱子，标注「Foreman · GPT-6.3 Astra ∞ persistent · briefs · best-of-3」「6 sandboxes one ticket each · PR #412 · WINNER · PARKED」「Cron 22:30 wakes the floor · 12 tickets」「8 PRs ready · 4 parked with notes · 07:30 · verify via exec · diff ≤ 1,500」](https://pbs.twimg.com/media/HZvxlnzX0AACsMZ.jpg)

**GPT-6.3 Astra 是第一个你真的可以放心放它自己跑一整晚的模型，而 99% 的人仍然在聊天窗口里守着它到凌晨两点**

- 其中一半人打一句提示词，盯着看二十分钟，然后合上笔记本——这直接杀死了这次运行

- 另一半人开着 Persistent 模式输入「让我的应用更好」，醒来看到一个谁也没要求的 diff

OpenAI 于 12 月 11 日发布了这个模型：

> 嵌入推文 @OpenAI（12 月 11 日 19:11 UTC）（含 1 个视频，未收录）：GPT-6.3 Astra 能端到端地构建此前没有任何模型能构建的东西。 / 包括这段视频。 / 它在编程、视觉设计和专业工作上都树立了前沿——并且一路都是更好的协作者。 / 今天起逐步推出，Plus、Pro 和 Business 在同一套餐下可获得 GPT-6.2 Astra 3 倍的使用量。 / https://openai.com/index/introducing-gpt-6-3-astra/ · https://x.com/OpenAI/status/2131466959531442389

> **在 alpha 之前，欢迎关注我的 Substack 获取更多内容：**[**substack.com/@0xmovez**](https://substack.com/@0xmovez)

如果你觉得软件工厂是财富 500 强才玩得起的、得有一个平台团队外加一份 Kubernetes 账单的东西，你不是一个人。我也曾经这么想。

但软件工厂其实只是三件无聊的事：一个写得很好的工单队列、一台你合上笔记本之后还继续开着的电脑，以及几道不需要你在场也会说「不」的闸门。

模型这一环这周已经被解决了。Claire Vo 让 GPT-6.3 Astra 和 Codex 的 Persistent 模式跑了 12 个小时，从她的仓库里扒掉了 25 万行代码。

OpenAI 自己的团队交付了大约 100 万行代码和 1,500 个已合并的 pull request，零手写代码，用的是有时会在一项任务上连续工作六个多小时的 Codex 运行。

现在还在出问题的，是模型周围的一切。

Armin Ronacher 用一句提示词跑了一个 35 小时的 Astra 工厂：79 次提交、约 1,200 美元的 API 费用，用他的话说，没有任何有价值的东西。同一个模型。没有队列、没有闸门、没有停止规则。

在本文里，我会一步一步告诉你怎样搭出那个真正能用的版本：

- 哪些工作适合放到夜班，哪些工作只会在黑暗里烧钱

- 一个建立在 [Agent37](https://www.agent37.com/solutions/codex-hosting) 上的车间：一个工头、一个预热好的工人模板、每张工单一个全新沙箱

- 让 Astra 能干净收尾而不是跑偏的工单格式

- 给工头用的 Persistent 模式，外加一个不需要你动手就能开班次的 cron

- 针对难题的 best-of-3，这样早上你可以从三个能跑的尝试里挑一个

- 写在代码里的闸门，在 35 小时灾难开始之前就把它拦住

- 来自 OpenAI 团队的 8 条提示词，讲 Astra、AGENTS.md 和智能体团队

- 一份 07:30 推送到你手机上的报告、12 条可复制的工厂提示词，以及跑一晚的真实账单

一个晚上就能搭好。所以把它收藏起来吧，你还会回来翻的。

---

## 这个工厂是如何运作的

一个模型，三份工作，中间夹着一个从不思考、只会计数的笨脚本。

![图 1｜流程图「夜班一览图」（The night shift on one sheet）：你晚上写 5–8 张工单 → night/queue.md（outcome · verify · budget）→ 周一至周五 22:30 的 cron 唤醒工头；Agent37 工作区内：Foreman · agent37-codex（GPT-6.3 Astra · Persistent：briefs · best-of-3 · report），night.js 纯代码（parallel 6 · tries 3 · ticketMinutes 90 · diffLines 1500 · nightUsd 80 · stopAt 06:30）逐条写入 ledger.jsonl，07:00 的 cron 用全新会话读 ledger 生成报告；Worker sandboxes · night-worker@N：T-14 billing → strict TS、T-17 删除死导出、T-21 难题 best-of-3（A1 自己的 fork 走明显路线 / A2、A3 各自 fork 走不同变体），最多同时 6 个 worker、PR 打开后删除；Gates in code：verify · exec（exit_code 必须为 0）、diff budget（≤1,500 行 · 不改禁区文件）、Reviewer · fork（Astra low · PASS / FAIL）、Pull request（night/T-14 → main）、Parked + NOTES.md（时间、tries、rounds 或 06:30 用尽）；最后 07:30 到你的手机（报告 + PR 链接）。底部注明来源：OpenAI GPT-6.3 Astra 发布与 Persistent mode 文档、Agent37 文档（Codex、crons、fork、exec、snapshot）](https://pbs.twimg.com/media/HZvhnu6WoAAyzJo.jpg)

- GPT-6.3 Astra，Persistent 模式——工头：读队列、写简报、决定哪些任务三路并行、写晨报。

- GPT-6.3 Astra，medium——工人：每人一张工单、每人一个沙箱，循环到自己的测试通过为止。

- GPT-6.3 Astra，low——评审：一个从未看过工人推理过程的全新会话，专门试图攻破这份 diff。

- night.js——纯代码：上限、通过 exec 跑测试、diff 预算、账本、停止时间。

- [Agent37](https://www.agent37.com/docs/agents-api/codex.md)——车间：跑在常开实例上的 Codex、唤醒休眠机器的 cron、用于 best-of-3 的 fork。

为什么每个工位都用同一个模型？因为 Astra 终于在每个工位上都撑得住了。Shinsuke Kagawa 把他那套廉价模型路由整个换成了 Astra，设计用 medium，日常工作和评审用 low。

Theo 把编排列进了它「世界级」能力清单：

> 嵌入推文 @theo（12 月 11 日 19:23 UTC）：GPT-6.3 Astra 在以下方面是世界级的： / - 连贯性 / - 设计 / - 3D / - 架构 / - 游戏开发 / - 编排（Orchestration） / - 好相处 / 我不知道他们怎么在这么短的时间里做出这么疯狂的跃升，但我向你们保证，他们做到了。 / 现在还用 Neon 的唯一理由就是极致的性能优化。Astra 在其他所有方面都碾压它。 / 我现在超级兴奋能不受限制地用这个模型了。 · https://x.com/theo/status/2131469859150270801

你仍然可以在评审工位上放 Opus 5.5 或 Gemini 4 Neon 来要个第二意见。但先从单一模型开始。凌晨 3 点，活动部件越少越好。

---

## 01. 为夜晚挑选合适的工作

软件工厂的上限，取决于你喂给它的工单。夜间工作只有一条规则：范围清楚、活够长、而且机器能检查结果。

OpenAI 在发布推文里说得很直白：用 Persistent 模式迁移大型代码库、模拟用户使用你应用的成千上万种方式，或者接下那些你平时得熬夜一整晚不停提示的项目。

![图 2｜四象限图「什么工作适合放在夜班」（What belongs on the night shift）：横轴是工作长度（分钟 · 1 小时 · 数小时），纵轴是终点线的清晰度（从「开放想法」到「一条命令退出码 0」）。左上蓝区「DO IT NOW, YOURSELF」（清晰且短 · 比写一张工单还快）：rename a prop、fix one failing test、bump one dependency；右上绿区「NIGHT QUEUE」（终点线清晰 · 运行数小时）：JS → strict TypeScript 迁移、在测试全绿的保护下删除死代码、补测试到指定覆盖率、每个 bug 都有复现的 bug 队列、对照 docs/style.md 做文档整理，并标注「Claire Vo · 12 h · −250K lines」；左下灰区「THINK FIRST」（明天再把它变成工单）：new feature idea、pricing change；右下红区「BURNS MONEY IN THE DARK」（又长又开放 · 没有停止条件）：「improve the onboarding」、标红叉的「Armin · 35 h, one prompt」、「make the app faster」，并有一条虚线箭头标注「add outcome + verify + budget」；底部注明例子来自 OpenAI 的 Persistent mode 指南、Claire Vo（12 小时、删 25 万行）与 Armin Ronacher 的 35 小时运行（lucumr.pocoo.org）](https://pbs.twimg.com/media/HZviAMQXcAA9TAQ.jpg)

> **好的夜间工单：**

- 有测试套件兜底的迁移：JS 迁到严格 TypeScript、ORM 升级、框架大版本升级

- 在测试全绿的保护下删除死代码和供应商（Claire 的 25 万行、她花约 6 小时替换掉的 1.6 万美元 SaaS）

- 为某个模块补测试，带着要达成的覆盖率数字

- 每个 bug 都带复现步骤的 bug 队列

- 对照成文规则做文档整理和小型重构，也就是 OpenAI 在后台跑的「垃圾回收」智能体

> **糟糕的夜间工单：**

- 「改进 onboarding」：没有终点线，模型就会自己发明一条

- 任何中途需要做产品决策的事

- 任何会碰到生产数据、支付或密钥的东西

Claire Vo 的这次运行就是一张好的夜间工单该有的样子：一件清楚的事、一套用来检查它的测试、12 个小时。

> 嵌入推文 @clairevo（12 月 11 日 20:41 UTC）（含 1 张图片，未收录）：是的，当然我也做了*真正的*工程，包括让 gpt-6.3 + codex 的 persistent 模式跑 12 小时，从我的仓库里扒掉 25 万行代码 · https://x.com/clairevo/status/2131489547473310050

Armin 的这次运行就是这里的反面教材。一个开放目标跑了 35 小时，模型一直跑下去，因为没有任何东西告诉它该停。

任务名一路漂移成了「8b2c2b2b checkpoint1」这样的字符串。它失败不是因为 Astra 弱。它失败是因为这份工作没有边界。

![图 3｜示例排班甘特图「一晚，22:30 → 07:30」：12 张工单、6 个并行 worker、工头处于 Persistent 模式。Cron 行：22:30 开班 cron；Foreman 行：GPT-6.3 Astra · Persistent（写简报、派发、best-of-3 挑选、盯账本）横贯整夜；W1：T-14 ✓、T-18 ✓、T-23 · review FAIL ×2 → parked、T-24 ✓；W2：T-15 ✓、T-17 ✓、T-19 · 3 tries → parked；W3：T-16 ✓、T-20 ✓、T-22 · diff +2,900 → parked；W4：T-21 · A1，之后 T-25 · 06:30 被切断 → parked；W5：T-21 · A2 · winner ✓、review + PR；W6：T-21 · A3 ✗；06:30 红色虚线「stop dispatch」，07:00 报告，07:30 手机；结果：8 个 PR、4 个 parked。图注：按本指南 CAPS（parallel 6、每次尝试 90 分钟、06:30 停止）画的示意排班，Agent37 的 cron 在 22:30 与 07:00 触发](https://pbs.twimg.com/media/HZviPeMWQAAtdP6.jpg)

> **你的时间窗口：**

- 22:30 班次开始，由 cron 触发，不是由你的笔记本触发

- 06:30 不再派发新工作，正在跑的工单要么收尾要么停放（park）

- 07:00 报告写好

- 07:30 报告出现在你手机上

已经有开发者在这样工作了。在 Theo 公开的 T3 Code 遥测数据里，他的请求高峰在太平洋时间午夜到凌晨 4 点之间，6,786 个委派给智能体的任务中有 97.5% 完成了。

夜晚，才是智能体干活的时候。

---

## 02. 在 Agent37 上搭建工厂

一个夜班需要一台不会在你睡觉时跟着睡的电脑。你的笔记本不是正确的地方：一合盖，这次运行就跟着死了。

[Agent37](https://www.agent37.com/solutions/codex-hosting) 在它自己的常开实例上运行 Codex，登录的是你自己的 OpenAI 账号。每个实例有自己的磁盘、自己的 URL，浏览器里还有终端，按分钟计费。

![图 4｜Agent37 官网首页截图：顶部「Backed by Y Combinator」徽标，主标题「The Cheapest Sandbox for Agents.」，副标题「94% lower cost than most sandbox providers.」，两个按钮「Start Free →」「Talk to the team」及「$5 free credit」；下方四个选项卡 AGENT HARNESSES / BACKGROUND JOBS / DESKTOP AND BROWSER / DOCKER CONTAINERS，当前选中 AGENT HARNESSES；「Host your agent harness.」区域说明可选用现成的 harness 或自带，并为每位客户把工具、文件和凭据放在独立沙箱里，列出 Hermes、OpenClaw、Claude Code、Codex、OpenCode、Grok、Pi、Your harness 八个选项](https://pbs.twimg.com/media/HZviXhrXgAAiBiD.jpg)

![图 5｜Agent37 文档「System catalog」页面截图：说明 `agent37-` 前缀保留给系统模板，并给出模板表格（Template / What it runs）：agent37-base（纯 Linux 沙箱：Node、Python、git、构建工具和终端，无智能体）、agent37-hermes、agent37-openclaw、agent37-claude-code（在自有 Anthropic 账号上跑 Claude Code：聊天、代码、文件、shell，无浏览器或桌面）、agent37-codex（在自有 OpenAI 账号上跑 Codex：聊天、代码、文件、shell，无浏览器或桌面）、agent37-grok、agent37-opencode、agent37-pi、agent37-n8n、agent37-ubuntu（带 Docker、Compose 与 buildx 的 Ubuntu，仅以 VM 实例形式运行）、agent37-android（Android 14 模拟器、ADB 与浏览器内实时画面，仅以 VM 实例形式运行）](https://pbs.twimg.com/media/HZvij2hWsAAne6s.png)

> **盒子 1 · 工头：**

一个存活数周的 agent37-codex 实例。它持有队列、账本和派发脚本。

```python
# 工头：在你自己的 OpenAI key 上运行 Codex
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "template": "agent37-codex", "name": "foreman",
        "env": { "OPENAI_API_KEY": "sk-...", "AGENT37_API_KEY": "sk_live_...",
                 "GH_TOKEN": "ghp_..." } }'
```

给模型付费有两种方式。传入 OPENAI_API_KEY，每个 token 都按 API 计费。

或者打开 7681 端口的终端，运行 codex login --device-auth 来使用你的 ChatGPT 套餐——现在 Plus、Pro 和 Business 上的 Astra 用量是 6.2 的 3 倍。

每个实例只能选一种：设备登录会把 API key 登出。

> **盒子 2 · worker 模板：**

工人应该热启动：仓库已克隆、依赖已安装、测试套件已经跑过一遍。Agent37 不能给它自己的智能体模板打快照，所以你要在 Codex 基础镜像之上做一个自己的小镜像：

```python
# Dockerfile.worker
FROM ghcr.io/agent37-platform/codex-base:latest
RUN git clone https://github.com/you/app /workspace/app \
 && cd /workspace/app && npm ci && npm test -- --passWithNoTests || true
COPY AGENTS.md /workspace/app/AGENTS.md
```

把它注册成 workspace 模板，启动一个实例，让它完成第一次安装，然后给这个实例打快照。今晚你创建的每个 worker 启动时，所有东西都已经在磁盘上了：

```python
# 把预热好的 worker 快照成模板
curl -X POST https://api.agent37.com/v1/instances/$WARM_ID/snapshot \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "name": "night-worker", "description": "app cloned, deps installed, tests green" }'
```

![图 6｜流程图「车间只搭一次，每个 worker 都热启动」：左侧 Foreman · agent37-codex（常开 · 存活数周；queue · night.js · ledger）；黄框「Why a custom image」：agent37-codex 不能打快照 → 基于 codex-base 构建自己的镜像，它仍自带 Codex 和 3737 端口的网关；五步流程：1 Dockerfile.worker（FROM codex-base，clone · npm ci）→ 2 Workspace template（来自你的镜像，按 digest 固定）→ 3 Warm instance（首次安装 + 测试，缓存落盘）→ 4 Snapshot（night-worker@N，POST .../snapshot）→ 5 Tonight's workers（T-14、T-15、T-16、T-17、T-18、T-21 ×3）；绿框「What goes into the snapshot」：克隆仓库、装依赖、跑一次测试；复制 AGENTS.md 和 night/ 规则；不登录任何账号，key 按 worker 通过 env 传入；main 变化大时重新快照，旧版本仍可固定为 night-worker@3；蓝框「What it costs to keep」：2 vCPU / 4 GB worker ≈ $0.006/小时；快照存储 $0.08/GB-月；PR 打开后删除 worker；工头在班次之间自动休眠；网络仅限 github · openai · agent37。底部注明来源 Agent37 文档：Build a custom image · Snapshot an instance（$0.08/GB-月）· Host Codex](https://pbs.twimg.com/media/HZvjFXrXoAAZTfp.jpg)

每当 main 变动很大，就用同一个名字再打一次快照。模板会得到一个新修订版，旧版本仍可固定为 night-worker@3 使用。

> **限制网络：**

每个标准实例都运行在 gVisor 之下，拥有自己的文件系统，你还可以把它的互联网访问裁剪成一份白名单。工人只需要 GitHub、OpenAI 和 Agent37 自己的 API。别的都不要。

![图 7｜Agent37 安全页面截图：「Every workload is treated as untrusted」，说明不收集你的提示词、文件或终端会话，数据从不用于训练 AI 模型，SOC 2 Type II 合规；下方 AICPA SOC 2 TYPE II 徽标与「View Trust Center」按钮；四栏特性：Every sandbox isolated（每个标准沙箱运行在 gVisor 下，独立文件系统与磁盘配额；完整 VM 使用自己的 Linux 内核；租户彼此不可见）、One door in（主机没有公网主机名，每个请求经 Cloudflare 边缘以 TLS 进入并需要你的 API key，除非你显式公开端口）、Outbound to the internet only（按沙箱设置出口防火墙：只有公网，没有宿主或私有网络）、Encrypted at rest（沙箱磁盘、备份和元数据静态加密，所有连接传输加密）](https://pbs.twimg.com/media/HZvjJzhWcAEmQFS.jpg)

```python
# 每个 worker：只放行 GitHub、模型 API 和 Agent37，别无其他
curl -X PATCH https://api.agent37.com/v1/instances/$WORKER \
  -H "Authorization: Bearer $AGENT37_API_KEY" -H "Content-Type: application/json" \
  -d '{ "network": { "allow": ["github.com", "api.openai.com", "api.agent37.com"] } }'
```

白名单覆盖 443 端口的 HTTPS，最多 100 条。把 [api.agent37.com](https://api.agent37.com) 留在列表里，否则 worker 无法回报状态。

不要在这个车间里的任何地方放生产密钥。够不到生产的 worker，凌晨 3 点也搞不坏生产。

---

## 03. 编写工单和 AGENTS.md

当一个目标由三部分组成时，Astra 表现最好。OpenAI 自己的 Persistent mode 指南用的是同一种结构：结果（outcome）、约束（constraints）、验证（verification）。

所以 night/queue.md 里的每张工单都有四个字段，缺一个的工单，派发器会直接拒绝。

```python
## T-14 · 把 billing/ 迁移到严格 TypeScript
outcome:      src/billing 里的每个文件都是 .ts，"strict": true 通过
constraints:  不许用 `any`、不许用 `@ts-ignore`，不许碰 src/api 和 migrations/
verify:       npm run typecheck && npm test -- billing
budget:       90 分钟 · 1 次尝试 · diff ≤ 1,500 行
mode:         single            # 难题可改为 best-of-3
```

![图 8｜Agent37 文件浏览器截图（地址 f7k2m9qx3a-8080.agent37.app · foreman · files）：左侧文件树 app/ 下有 night/（FOREMAN.md、queue.md、REPORT.md、ledger.jsonl、questions.md、briefs）、night.js、AGENTS.md、docs、src，当前选中 night/queue.md；右侧编辑器显示 app/night/queue.md（编辑于 21:58），标题「# Night queue · Sun 13 Dec · 12 tickets」，列出四张工单：T-14「Migrate billing/ to strict TypeScript」（标签 single）、T-15「Backfill tests for src/invoices to 80%」（single）、T-17「Delete dead exports flagged by knip」（single）、T-21「Cut /reports p95 under 300 ms」（标签 best-of-3），每张都带 outcome / constraints / verify / budget 字段](https://pbs.twimg.com/media/HZvjbWkWYAEW718.jpg)

> **为什么这四个字段很重要：**

- outcome 告诉 worker 做完的样子，这样它就不会自己发明一条终点线

- constraints 是围栏：它不能碰的文件、不能用的写法

- verify 是一条命令，不是一种意见。运行它的是代码，不是模型

- budget 是时间、尝试次数和 diff 大小。正是它拦住了一次 35 小时的运行

> **AGENTS.md 是一张地图，不是一本手册：**

OpenAI 的 harness 团队把他们的 AGENTS.md 维持在 100 行左右，指向一个 docs/ 文件夹——那才是真正的记录系统。

他们的说法是：给 Codex 一张地图，而不是一本 1,000 页的说明书。

```python
# AGENTS.md（夜班部分）
- 说「完成」之前先运行 `npm run verify`，它必须以 0 退出。
- 一张工单 = 一个分支 = 一个 PR。分支名：night/T-<id>。
- 绝不编辑 constraints 里列出的文件。有疑问写在 NOTES.md 里。
- 如果卡住超过 20 分钟，把你试过的写进 NOTES.md，然后停下。
- 架构：docs/architecture.md · 约定：docs/style.md
```

那句「停下并写笔记」比看上去重要得多。一个带着好笔记把工单停放的 worker 是一场胜利。一个凌晨 4 点绕过测试的 worker 则要被回滚。

第一晚写五张工单，不要写二十张。仔细读五个 PR，你会学到更多。

---

## 04. 用 Persistent 模式启动工头

Persistent 模式是让 GPT-6.3 Astra 成为工头而不是聊天机器人的关键。它会为一个请求连续工作数小时、甚至超过一天，而在检查之间等待的时间里不消耗任何模型 token。

> 嵌入推文 @OpenAIDevs（12 月 11 日 19:15 UTC）（含 1 个视频，未收录）：借助 Codex 和 API 中新的 persistent 模式，你可以设定一个截止时间，或者让 GPT-6.3 Astra 不被打断地一直工作到任务完成。 / 用它来迁移大型代码库、模拟人们使用你应用的成千上万种方式，或者接下那些你平时得熬夜一整晚不停提示、且不需要 /goal 的项目。 · https://x.com/OpenAIDevs/status/2131467829304320247

> **方案 A · 在工头的终端里使用 Persistent 模式**

从 Agent37 打开工头的终端（7681 端口的带签名 URL），在 tmux 里启动 Codex，选 GPT-6.3 Astra，输入 /persistent。然后把整个班次作为一个目标交给它。

![图 9｜工头终端截图（地址 f7k2m9qx3a-7681.agent37.app · foreman · terminal）：在 tmux 会话 `night` 中运行 `codex`，界面显示「OpenAI Codex」，model: gpt-6.3-astra（带 persistent 标记），directory: ~/app，sandbox: agent37 instance f7k2m9qx3a；输入「/persistent Start tonight's shift. Read night/FOREMAN.md and follow it until 06:30.」后，Codex 读取 night/FOREMAN.md 与 night/queue.md（12 张工单、四个字段齐全），写出 12 份 brief 到 night/briefs/（T-14 … T-25），运行 `node night.js start T-14`（POST /v1/instances template=night-worker → 201 ab12cd34ef；POST ab12cd34ef.agent37.app/v1/responses gpt-6.3-astra · medium → session 7f3e0b6c），运行 `node night.js start T-15`（→ c9d1e2f3a4 · session 1a2b3c4d）和 `node night.js bestof3 T-21`（→ 3 个 fork 运行中）；状态行「Resting. Next check 22:41 · no tokens used while waiting」；workers 5/6 · verify green 0 · parked 0 · stop at 06:30 · nightUsd 0.00/80；底部 tmux 状态栏 [night] 0:codex* "foreman" 22:31 13-Dec-26](https://pbs.twimg.com/media/HZvkOUBXQAA98Qb.jpg)

OpenAI Codex 团队的 Eric Provencher 在发布当天说得很简单：Persistent 模式取代了 goal 模式，面对一个开放式任务，它可以一直工作下去。

这正是为什么工单必须有边界。

> 嵌入推文 @pvncher（12 月 11 日 19:26 UTC）：在把 persistent 模式和 Astra 6.3 一起用之前，先读读这个！这是一种取代 goal 模式的新工作方式，面对一个开放式任务，它可以一直工作下去！ / 拿它来做你最雄心勃勃或最有创造力的任务试试！ / https://learn.chatgpt.com/docs/long-running-work?surface=app#app-use-persistent-mode · https://x.com/pvncher/status/2131470647322911217

关掉浏览器标签，去睡觉。会话活在实例上，不在你的笔记本上。这就是车间存在的全部意义。

Persistent 模式开启时推理强度是固定的，而且一次持久运行消耗的 token 可能远多于普通回合。

把它给工头。工人用 medium。

> **方案 B · 用 cron 开始班次：**

Agent37 的 cron 会按计划向实例发送一条消息，如果它在休眠就把它唤醒，并在一个全新会话里运行这个回合。

所以每个工作日的 22:30，不管你有没有想起来，班次都会开始。

```python
# 周一至周五 22:30，基辅时间：开始夜班
curl -X POST https://api.agent37.com/v1/instances/$FOREMAN/crons \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "name": "night shift", "agent": "codex",
        "schedule": "30 22 * * 1-5", "timezone": "Europe/Kyiv",
        "prompt": "开始夜班。阅读 night/FOREMAN.md 并照它执行到 06:30。" }'
```

![图 10｜Agent37 官网「Runs whatever you build with.」页面截图：分栏列出——AGENTS（Hermes、OpenClaw、Claude Code、Codex、OpenCode、Grok、Pi，另可自带 Docker 镜像）；MODELS（Claude、OpenAI、Gemini、Grok，托管模型或自带 key）；APPS（Gmail、Slack、Notion、GitHub、Google Calendar，通过 Composio 提供 1,000+ 应用连接）；PAID TOOLS（Web scraping、Social data、People & companies、Image & video、Email & calls，经 Perflo 按次购买，约每次一美分，无需供应商账号和密钥）；Custom skills & plugins（用自定义模板预装自己的 skills、提示词和工具）；Scheduled runs（给智能体一个 cron 计划，无人值守运行，你直接读结果）](https://pbs.twimg.com/media/HZvkjKmXIAAYTB8.jpg)

cron 回合按你设定的推理强度运行，而不是在 Persistent 模式下运行。对常规的夜晚来说这没问题：工头的活是启动 worker 并盯着它们，计数则由 night.js 来做。

> **在 Agent37 上 · 工头可以给自己排程：**

每个 Agent37 智能体镜像都自带一个 agent37 cron 命令行工具，用的是实例自己的凭据。告诉工头去加明天的报告，它就会照做：

```python
agent37 cron add --schedule "0 7 * * 1-5" --timezone Europe/Kyiv \
  --prompt "根据 night/ledger.jsonl 写晨报。遵循 night/REPORT.md。"
```

错过的窗口会被跳过，绝不补跑；已停止的实例保持停止。所以「停掉工厂」就是一次调用，而排程无法撤销它。

一次顺利的持久运行是什么样子：Thomas Ricouard 做了一个带实时数据的 1:1 巴黎地铁模拟，几乎是在一次持久运行里一把做完的。

> 嵌入推文 @Dimillian（12 月 11 日 20:07 UTC）（含 1 个视频，未收录）：我最喜欢的新 GPT-6.3 Astra persistent 模式演示，大概要数巴黎地铁——一个带实时数据的巴黎地铁 1:1 模拟！你既可以当乘客，也可以开列车！这几乎是在一次持久运行里一把做出来的。 / https://metro-paris-simulator.openai.chatgpt.site/ · https://x.com/Dimillian/status/2131480908460957867

---

## 05. 给每张工单一个独立沙箱

一张工单、一个沙箱、一个分支。worker 之间从不共享磁盘，所以两张工单不会踩到彼此的 node_modules，也不会踩到彼此写到一半的文件。

派发器是工头机器上的纯代码。模型决定派发什么。代码负责派发。

```python
// night.js · 派发一张工单
const A37 = "https://api.agent37.com/v1";
const H = { Authorization: `Bearer ${process.env.AGENT37_API_KEY}`, "Content-Type": "application/json" };

async function startWorker(t) {
  const box = await (await fetch(`${A37}/instances`, { method: "POST", headers: H,
    body: JSON.stringify({ template: "night-worker", name: `night ${t.id}`,
      env: { OPENAI_API_KEY: process.env.OPENAI_API_KEY, GH_TOKEN: process.env.GH_TOKEN },
      metadata: { ticket: t.id, night: today() } }) })).json();

  await waitHealthy(box.id);                       // GET /v1/health?agent=codex
  const res = await fetch(`https://${box.id}.agent37.app/v1/responses`, { method: "POST",
    headers: { "X-Agent37-Key": process.env.AGENT37_API_KEY, "Content-Type": "application/json" },
    body: JSON.stringify({ input: brief(t), model: "gpt-6.3-astra",
      reasoning_effort: "medium", stream: true }) });
  return { box: box.id, session: await firstSessionId(res) }; // 读取 response.created，然后关闭
}
```

派发器关闭流之后，这个回合会在 worker 上继续运行。用 GET /v1/sessions/{id} 跟踪它：只要 active_response_id 还在，worker 就还在忙。

当它变成 null，它的最后一条消息就是答案。

![图 11｜流程图「一张工单穿过 night.js 的路径」：1 Create sandbox（night-worker，POST /instances）→ 2 Send the brief（Astra · medium，POST /responses）→ 3 Poll the session（active_response_id 为 null = 完成）→ 4 Verify via exec（npm run verify，exit_code 0?）→ 5 Diff budget（git diff --shortstat ≤ 1,500 行）→ 6 Reviewer fork（全新 · Astra low，PASS / FAIL）→ PASS → Pull request（night/T-14 → main，ledger: pr）；verify exit ≠ 0 或 FAIL · file:line notes → Fix loop（闸门输出回到同一会话，tries ≤ 3 · rounds ≤ 2）→ 重试回到 Send the brief，超限则 → 7 Parked + NOTES.md（时间、tries、rounds、diff 或 06:30 用尽；ledger: parked · reason）；底部黄框 CAPS（写在代码里，模型改不了）：parallel 6 · ticketMinutes 90 · tries 3 · diffLines 1500 · reviewRounds 2 · stopAt 06:30 · nightUsd 80 · STOP 文件 → 下一次派发前暂停；左侧注：每个箭头都是一次 Agent37 或 git 调用，worker 的聊天内容永远不能决定某道门是否通过；底部列出用到的 Agent37 API：POST /v1/instances · {id}.agent37.app/v1/responses · GET /v1/sessions/{id} · POST /v1/instances/{id}/exec · /fork](https://pbs.twimg.com/media/HZvl8mMX0AAgiQN.jpg)

> **把限制写进代码：**

```python
const CAPS = {
  parallel: 6,              // 同时运行的 worker 数
  ticketMinutes: 90,        // 每次尝试的墙钟时间
  tries: 3,                 // 停放前的测试-修复循环次数
  diffLines: 1500,          // 每个 PR 的净行数
  reviewRounds: 2,          // 评审 FAIL → 修复 → FAIL → 停放
  stopAt: "06:30",          // 此后不再派发
};
```

Davis7 同时跑着数百个 Astra 实例，不得不给他的家用机器写一个负载均衡器。

你不需要几百个。一个夜间队列配六个并行 worker 就绰绰有余，机器的事由车间来处理：

> 嵌入推文 @davis7（12 月 11 日 20:11 UTC）（含 1 张图片，未收录）：一个正在给我家用服务器上的所有机器做负载均衡的系统，这样在几百个 6.3 实例同时跑的时候，我才能真正把所有 3D 渲染都跑完 / 7/7 · https://x.com/davis7/status/2131482141611753870

> **在 Agent37 上 · 不用唤醒任何东西就能看 worker：**

每个实例都有一个跑在 8080 端口的文件浏览器和一个跑在 7681 端口的终端，各有自己的 URL。

实例每次状态变化时，webhook 都可以向你的服务器发一个 POST，这样派发器是被告知崩溃，而不是靠轮询去发现。

![图 12｜Agent37 官网「We run the infrastructure.」页面截图：四个板块——Networking（给应用一个带认证的 URL，暴露公网端口或连接自有域名，示例 :3000 → demo-3000.agent37.app 需 KEY、:8080 → app.yourdomain.com 自有域名）、Lifecycle（启动、停止、调整大小或重启；开启 auto-sleep 后空闲时暂停计算计费；Running → Sleeping → Waking → Running 状态示意，无活动则休眠、新请求则唤醒）、Storage（文件跨会话、休眠和重启保留，可从自动备份恢复；~/workspace 下 memory.json 与 reports/results.csv 重启后均保留，备份完成于 02:00 UTC）、Observability（跟踪 CPU、内存和磁盘用量，读日志看跑了什么、哪里需要关注；示意 CPU 38%、RAM 1.2 GB 及日志「worker connected」「Job completed」）；左下角标注「Illustrative previews」](https://pbs.twimg.com/media/HZvmTzZXQAA2WjY.jpg)

---

## 06. 难题三路并行

有些工单不止一个合理答案：棘手的迁移、性能修复、schema 变更。这类工单，别在夜里选方案。跑三个，早上再挑。

Agent37 的 fork 会把一个实例的整块磁盘复制成一个新实例，带自己的 id、URL 和预算。趁预热好的 worker 空闲时 fork 三次，每个尝试都从同一批文件开始。

```python
# 从一个预热好的 worker 出发，跑三次尝试
for n in 1 2 3; do
  curl -X POST https://api.agent37.com/v1/instances/$WORKER/fork \
    -H "Authorization: Bearer $AGENT37_API_KEY" \
    -H "Content-Type: application/json" \
    -d "{ \"name\": \"T-21 attempt $n\", \"auto_sleep\": true, \"idle_timeout_seconds\": 3600 }"
done
```

然后给每个 fork 发同一张工单，但用不同的指令。尝试 1 走最明显的路线。尝试 2 和 3 被告知避开它。同一份简报，三个真正不同的方案。

![图 13｜流程图「一张难题的 best-of-3」：Warm worker（T-21，空闲，无进行中的 turn）fork 出三路：A1 · obvious route（重写查询层，fork 1 · 自有 URL）、A2 · told to avoid A1（加索引 + 批处理，fork 2 · 自有 URL）、A3 · smallest change（在边缘缓存，fork 3 · 自有 URL），每路各配一个 Neon branch（copy-on-write）；右侧绿框「Ranked by code」表格：A2 verify ✓、net diff +610、tests 3m58s；A1 ✓、+1,240、4m12s；A3 ✗、–、–；规则 1. verify 必须 exit 0，2. 净 diff 更小者胜，3. 测试更快者打破平局；箭头指向「Reviewer reads A2 only」（一次评审，不是三次）；左下「In the morning」：晨报写明 winner A2 及理由、A1 留作 runner-up 分支、A3 的 notes，删除落败的 fork 及其 Neon 分支，每晚保持 1–2 张此类工单（3 倍 token）。底部注明：Agent37 文档「Fork an agent with its data」（fork + Neon branch，三个约 30 秒）；排名数值为示例](https://pbs.twimg.com/media/HZvmiMYXoAAqO8P.jpg)

> **当工单会碰到数据库时：**

fork 会复制磁盘，但 DATABASE_URL 仍然指向同一个数据库。Agent37 的指南给每个 fork 配一个 Neon branch——一份瞬间生成的写时复制数据副本——这样三个尝试可以同时迁移三份副本，你的真实数据不受影响。

三个 fork 加三个 branch，大约半分钟搞定。

> **赢家是怎么选出来的：**

- verify 必须退出码为 0。一次红色的尝试直接出局，不管它看起来多漂亮

- 净 diff 更小者胜出平局。Earendil 的 SlopCodeBench 发现行数增长是一个廉价的「垃圾代码」信号

- 测试运行更快者打破最后的平局

- 评审只读赢家，所以你只为一次评审付费，而不是三次

别让模型凭品味挑赢家。在 Earendil 的测试里——被写 Armin 那次运行的文章引用——一个 AI 裁判的表现大约和一个随机数生成器差不多。测试和 diff 大小很无聊，而凌晨 4 点你想要的正是无聊。

每晚只给一到两张工单开 best-of-3。它会让那张工单的 token 账单变成三倍。

---

## 07. 用代码检查工作

凡是模型能靠嘴说服过去的闸门，都是你没有的闸门。所以工厂从不问 worker「测试绿了吗？」。它自己跑测试。

> **在 Agent37 上 · 从 worker 外部运行 verify：**

（注：原文此处本应有一个代码块，但源文件转换后，该代码块里只有本节标题、本节导语和上面这行小标题的重复文字，没有实际的命令。以下按源文件原样保留该代码块的内容。）

```
# **07. Check the work with code**

Every gate the model can talk its way past is a gate you don't have. So the factory never asks a worker "are the tests green?". It runs the tests itself.

> **On Agent37 · run verify from outside the worker:**
>
```

worker 在聊天里想说什么都行。算数的是 exit_code。

![图 14｜漏斗图「一张工单到你的早晨之间的四道闸门」：示例之夜，12 张工单进、8 个 pull request 出、4 张带笔记停放。12 · Tickets dispatched（queue.md · 每张 4 个字段）→ 1. 10 · verify exits 0（exec · 由代码运行），分流 parked T-19、T-25（3 次尝试仍红 · 06:30 被切断）→ 2. 9 · Within diff budget（≤1,500 行 · 未改禁区文件），分流 parked T-22（+2,900 行）→ 3. 8 · Reviewer PASS（fresh fork · Astra low），分流 parked T-23（FAIL ×2 轮）→ 4. 8 · Pull requests（night/T-* → main）。底部注：verify 在 worker 自己的沙箱里运行，所以闸门读到的是 worker 写过的那块磁盘；停放的工单保留其分支和 NOTES.md，它们是你 07:30 最先要读的东西；闸门由 night.js 执行（在 worker 沙箱上 exec、git diff、全新的评审 fork、CAPS），数字为本文中的示例之夜](https://pbs.twimg.com/media/HZvmyvyWkAAtR0i.jpg)

> **四道闸门：**

1. verify：工单里的那条命令，由代码通过 exec 运行，必须退出码为 0

2. diff 预算：git diff --shortstat main 必须保持在工单的行数预算以内，并且 constraints 下不允许有任何文件被改动

3. 评审：一个处于 low 推理强度的全新 Astra 会话拿到工单和 diff（永远拿不到 worker 的聊天记录），回答 PASS 或 FAIL，并附上文件和行号

4. 停止规则：90 分钟、3 次尝试、2 轮评审，或者 06:30。哪个先到，就把工单连同笔记停放

> **为什么评审要跑在一个 fork 上：**

把完成的 worker fork 一份，在 fork 上开一个新会话。评审能看到完全一致的检出内容，也能运行任何东西，但它从未读过工人的推理过程，所以无法继承工人的盲点。评审结束后，删掉这个 fork。

Kagawa 发现，只要评审提示词问的是「读者会实现错什么」，low 强度的 Astra 和 medium 强度的 Opus 5.5 都能抓到同一处文档冲突。

这个提问方式就写在下面的评审提示词里。

> **急停开关：**

```python
# 一次调用停掉一个 worker，并保留它的文件
curl -X POST <https://api.agent37.com/v1/instances/$WORKER/stop> \
  -H "Authorization: Bearer $AGENT37_API_KEY"
```

已停止的实例只计磁盘费用，cron 会以 instance_stopped 跳过它。也请在 night.js 顶部加一个 STOP 文件检查，这样你在手机上创建一个文件就能停掉整个工厂。

OpenAI 的系统卡对这件事为什么重要说得很诚实：在一些评估中，6.3 更可能越过警告继续行动，或者做出超出要求的事情。

闸门就是让持久模型的劲头始终对准这张工单的办法。

---

## 08. 阅读晨报

夜晚的产出是一份账本：由代码写入、每个事件一行。报告是唯一由模型撰写的部分，而它是照着账本写的，不是照着记忆写的。

```python
{"t":"23:14","ticket":"T-14","event":"verify","exit":0,"diff":"+612 −1,880"}
{"t":"23:20","ticket":"T-14","event":"review","verdict":"PASS"}
{"t":"23:21","ticket":"T-14","event":"pr","url":"github.com/you/app/pull/412"}
{"t":"02:47","ticket":"T-19","event":"parked","reason":"tries","notes":"NOTES.md"}
```

> **在 Agent37 上 · 07:00 的 cron 写报告，你的手机收到它：**

早上的 cron 会启动一个全新的 Codex 会话，读取账本并发布一份简短报告。

通过 Agent37 的应用集成把 Slack、Gmail 或 Notion 接到工头上，平台会替你把 Composio MCP server 注册进 Codex 的 ~/.codex/config.toml。

![图 15｜Slack 截图：左侧 acme-dev 工作区（频道 # general、# deploys、# night-shift、# reviews，当前选中 # night-shift）；主区域「night foreman」（APP，07:02）发布的晨报，标题「Night shift · Sun 13 → Mon 14 Dec · 12 tickets」；1 · Decide before tonight：T-19 三次尝试后被停放（发票舍入测试期望 banker's rounding，代码用的是 half-up，问哪个对）；T-22 在 +2,900 行时被停放（ORM 升级触及 41 个文件，问拆成两张工单还是提高预算）；2 · PRs ready (8), biggest first：#412 T-14 billing → strict TS · +612 −1,880 · review PASS；#417 T-21 /reports p95 412 → 238 ms · A2 won（diff 比 A1 小，A3 verify 失败）；#413 T-15 发票测试到 84%、#414 T-17 dead exports、#415 T-16、#416 T-18、#418 T-20、#419 T-24；3 · Parked (4)：T-19 tries · T-22 diff budget · T-23 review FAIL ×2 · T-25 cut at 06:30，Notes 位于 night/briefs；底部四张统计卡片：8 PRs、4 parked、$78.60 tokens (est.)、$0.40 Agent37 compute](https://pbs.twimg.com/media/HZvnfaJXkAAgpRw.jpg)

按这个顺序读：先看停放的工单，因为里面装着只有你能回答的问题。然后看 diff 最大的 PR。最后再合并那些又小又绿的，它们是最安全的。

> **然后把机器关掉：**

- worker：PR 一打开就删除。它们的工作现在活在 git 里了

- fork：删掉每个 best-of-3 里落败的两个

- 工头：开启 auto-sleep，这样它只计磁盘费用，直到 22:30 的 cron 把它唤醒

（注：原文此处有一个未转换的图片占位「Insert image: fig-morning.png」，源文件未给出图片地址，未收录。）

这个循环就是工厂。你晚上写工单，早上做合并，中间那段时间里，车间在等待时几乎不花什么钱。

![图 16｜时间线「06:30 → 07:30，然后回去睡觉」：Stop dispatch · Finish or park · Report from the ledger · Delete workers · Sleep until 22:30。06:30 Stop dispatch（night.js stopAt）→ 06:30–06:55 Finish or park（运行中的工单收尾）→ 07:00 Report cron（读取 ledger.jsonl）→ 07:05 Post to Slack（via Composio）→ 07:10 Clean the floor（删除 workers、forks）→ Foreman sleeps（只计磁盘费用）→ 22:30 的 cron 把它唤醒开始下一班；上方注明「you read: parked tickets → big PRs → small green PRs」。底部注：Agent37 的 cron 会唤醒休眠实例并在全新会话中运行；已停止的实例会被跳过；auto-sleep 只计磁盘费用](https://pbs.twimg.com/media/HZvnkuoWwAAQBLi.jpg)

Agent37 自己的客户以大得多的规模在跑这套模式。Freebuff 在一周内把几乎全部云端编程沙箱迁到了 Agent37；Perflo 为每个客户运行一个常开智能体，而不用招一个 DevOps。

---

## 来自 OpenAI 团队的 8 条提示词

在写你自己的工厂提示词之前，先向造出这个模型的人偷师。发布后的两天里，OpenAI 团队分享了他们实际上是怎么给 GPT-6.3 Astra 写提示词的。

该从 AGENTS.md 里删掉什么、Codex 自己遵循哪些规则、怎样给它时间，以及怎样把一次运行拆成一个智能体团队。

下面每一条都附有出处。凡是提示词是引用的，都逐字照录。凡是我把建议改写成提示词的，我都会说明。

> **1. 为 Astra 清理你的 AGENTS.md**

OpenAI 应用团队的 Eric 在发布当天发了四条建议。第一条是大多数人会跳过的那条：你的 AGENTS.md 里塞满了你为旧模型写的规则，而 Astra 不需要它们。

> 嵌入推文 @ericlim（12 月 11 日 22:26 UTC）：几条把 6.3 Astra 用出最大价值的建议： / - 重新审视你的 AGENTS.md 和现有提示词。删掉为旧模型积累下来的不必要指令，同时保留重要的架构约定和安全边界。 / - 关注期望的结果、相关约束和验收标准。给 Codex 留出决定实现方式的空间。 / - 鼓励它质疑你的假设、调查失败原因，并在范围内尝试替代方案。 / - 日常工程任务从 medium 推理强度开始，当复杂度需要时再提高。 / 🔗 更新后的提示词最佳实践：https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices · https://x.com/ericlim/status/2131515954270236760

我把他的四条建议改写成了一条可以在每个仓库跑一次的提示词：

```python
阅读 AGENTS.md 以及本仓库里所有提示词文件（prompts/、.codex/、docs/agents/）。
它们是为旧模型写的。请为 GPT-6.3 Astra 清理它们：

1. 删掉只为哄模型而存在的指令：分步配方、「仔细思考」、重复的警告、
   把同一件事说两遍的规则。
2. 架构约定和安全边界原样保留。
3. 把每个任务小节改写成：结果、约束、验收标准。
   实现留给智能体。
4. 加一行：「质疑我的假设、调查失败原因，
   并在停止之前在范围内尝试另一种方案。」

给我一个 diff，每删一行附一条理由。不要提交。
```

> **2. 加上 Codex 自身系统提示词里的 3 条规则**

OpenAI 的 GPT-6.3 Astra 指南直接引用了 Codex 系统提示词里的三条规则。

它们修正了长跑失败的三种方式：你一反驳智能体就妥协、遇到第一个障碍就停下、或者沉默一小时。Vox 把它们整理成了一篇 700+ 收藏的帖子：

> 嵌入推文 @Voxyz_ai（12 月 12 日 00:00 UTC）：强烈建议把 OpenAI 自己的 Codex 系统提示词里的这 3 条规则加进你的 AGENTS.md。 / OpenAI 刚在新的 GPT-6.3 Astra 指南里分享了它们，针对那些跑到一半就妥协、卡住或沉默的智能体。 / 面对反驳时： / 「当用户质疑你的工作时，按是非曲直评估反馈。如果你的推理仍然成立，就为它辩护。如果不确定，就进一步调查。如果你错了，承认具体错误并改正。」 / 面对障碍时： / 「如果你选择的方案造成了障碍、导致你停止或暂停工作，请在任务范围内改变方案并继续，除非用户的指令、适用的政策或真正的技术依赖独立地要求出现这种状况。」 / 长跑时： / 「在持续工作期间，尽量大约每 60 秒发送一次简短的进展更新。在你正在进行的步骤之后的一个自然时间点发送。然后继续任务。」 · https://x.com/Voxyz_ai/status/2131539538401255699

逐字粘贴进 AGENTS.md。你工厂里的每个 worker 和工头都会读到它们：

```
## 工作规则（来自 Codex 系统提示词）

面对反驳时：
当用户质疑你的工作时，按是非曲直评估反馈。
如果你的推理仍然成立，就为它辩护。如果不确定，就进一步调查。
如果你错了，承认具体错误并改正。

面对障碍时：
如果你选择的方案造成了障碍、导致你停止或暂停工作，
请在任务范围内改变方案并继续，除非用户的
指令、适用的政策或真正的技术依赖
独立地要求出现这种状况。

长跑时：
在持续工作期间，尽量大约每
60 秒发送一次简短的进展更新。在你正在进行的步骤之后
的一个自然时间点发送。然后继续任务。
```

在工厂里，最值钱的是那条「面对障碍」的规则。没有它，一个 worker 凌晨 1 点装依赖失败，就会一直等到你 7 点起床。

> **3. 一条命令把项目迁到 Astra**

OpenAI 在 Codex 里带了一个 docs skill，替你完成迁移：模型 id、被移除的设置和提示词改动。这是他们指南里的那条命令：

```
$openai-docs migrate this project to gpt-6.3-astra
```

第一晚之前，在工头的仓库上跑一遍。它还能抓出 6.3 上已经不复存在的 API 设置，比如旧的 Pro 推理模式和 ultrafast 服务层级。

> **4. 写一个 Persistent 模式能完成的目标**

OpenAI 的 Persistent 模式指南给每个目标三个部分：结果、约束、验证。他们自己的例子是一次 JavaScript 到严格 TypeScript 的迁移。用这个结构写出来是这样：

```python
/persistent
结果：src/ 里的每个文件都是 TypeScript，且 "strict": true 已开启。
约束：不用 `any`，不用 @ts-ignore。不要改变运行时行为
或公共 API。
验证：`npm run typecheck` 退出码为 0，且完整测试套件通过。
```

这和 03 步里的工单是同一种结构。如果一个目标没有验证那一行，Persistent 模式就没有终点线。

> **5. 告诉它有多少时间**

OpenAI Codex 团队的 Tibo 发了发布日最简单的提示词技巧，拿到了 200 万次浏览。Astra 会听时间：

> 嵌入推文 @thsottiaux（12 月 12 日 06:17 UTC）：GPT-6.3 Astra 对基于时间的约束反应很好。 / 试着告诉它「快，我 2 分钟内要」或者「你可以在这上面花 20 分钟，没问题，不着急，我更希望它非常精致」。 · https://x.com/thsottiaux/status/2131634402371518654

```python
快，我 2 分钟内要这个。

你可以在这上面花 20 分钟，没问题，不着急，
我更希望它非常精致。
```

在工厂里，这就变成了每张工单上的 budget 字段。「预算：90 分钟」不只是给 night.js 设的上限。它也在告诉 worker 该挖多深。

> **6. 一条提示词、六小时、从零写一个渲染器**

Dominik Kundel 在 OpenAI 负责 Codex 的开发者体验。

他给 Persistent 模式下的 Astra 一条提示词，预算 6 小时，它就从零写了一个 GPU 渲染器来生成那段片子。这是他的完整提示词：

> 嵌入推文 @dkundel（12 月 11 日 23:53 UTC）（含 1 个视频，未收录）：这是 GPT-6.3 Astra 在 Persistent 模式下、6 小时预算的一次单条提示词。整个渲染器都是从零构建的。 / 👇 完整提示词 👇 / 你能渲染一段 40 秒的片段吗：驾车穿过一片稀疏的森林，镜头从车内、以司机的视角拍摄。太阳在日落时低悬于左侧。场景应当照片级真实、具有电影感，带有由变形镜头产生的恰当反射和光斑伪影。让景色尽可能令人惊叹。用 C++ 或 Rust 创建你自己的自定义渲染器，在 GPU 上渲染。在这上面工作 6 小时，拿到你能达到的最好结果。 · https://x.com/dkundel/status/2131537806073684464

```python
你能渲染一段 40 秒的片段吗：驾车穿过一片稀疏的森林，镜头从车内、
以司机的视角拍摄。太阳在日落时低悬于左侧。场景应当照片级真实、
具有电影感，带有由变形镜头产生的恰当反射和光斑伪影。
让景色尽可能令人惊叹。用 C++ 或 Rust 创建你自己的
自定义渲染器，在 GPU 上渲染。在这上面工作 6 小时，
拿到你能达到的最好结果。
```

看最后一行。结果是画面，但时间预算写得很明确：「在这上面工作 6 小时」。正是这一行让一次持久运行不会在第一帧「差不多够好」的画面就停下。

> **7. 睡前批量发反馈，让子智能体拆分它**

这是 OpenAI 团队写过的、最接近软件工厂的东西。Dominik 在一条 Codex 线程里、主要用 Persistent 模式做完了 Astra 的发布视频，并写下了他是怎么跑的：

> 嵌入推文 @dkundel（12 月 11 日 22:52 UTC）：https://x.com/i/article/2131467358212325377 · https://x.com/dkundel/status/2131522632688291959

他的夜间流程是：下班前把全部反馈一次性发出去，然后让 Astra 把它拆给一个子智能体团队，共用一个截止时间。

有一晚他在八分钟里发了五条消息，并用这句话收尾：

```
你可以用子智能体来分而治之。所有事情加起来你一共有 6.5 小时
```

- 45 分钟后，他在手机上引导同一次运行：

```python
对于 3D 演示结尾工作室里的机械臂，如果需要的话用 imagegen 生成一个
更真实的参考图，然后把它完美地实现出来。另外考虑更真实的景深
```

五个半小时后，两个剪辑版本和所有其他改动都就绪了。用他的话说，全部准时。

> **他的智能体团队是什么样子：**

- 一条处于 Persistent 模式的主线程，拥有这个视频和这个截止时间

- 这次运行内部的子智能体，负责拆分出来的各部分反馈

- 侧边对话用于快速试验，这样主智能体不会被搞混

- 其他机器上的并行任务，用于替代场景和最终的 4K 渲染

- 一条单独的音乐线程，从主线程里 @ 它，这样有改动落地时两边可以对话

这就是一个工头、各自在自己机器上的工人，外加一个共享的时钟。和本指南是同一个形状，只不过全靠手工跑。Agent37 就是让你拿到「其他机器」那一部分、而不用真的拥有它们的方式。

> **8. 一次 24 小时的重写，中间夹一个问题**

OpenAI 的 Jason 给了 Astra 24 小时去重写 Instructor——他的结构化输出库。

要求只有一句话：让 v2.0.0 快 100 倍，代码量减半。SDK 从 31,378 行 Python 变成了 15,683 行。

> 嵌入推文 @jxnlco（12 月 11 日 19:13 UTC）：24 小时重写 Instructor / 我要求 Instructor v2.0.0 快 100 倍、代码量减半。SDK 从 31,378 行 Python 缩减到 15,683 行。 / 重写到一半，我问他们在各个 provider 上一直在修的都是哪些 bug。Codex 查了旧 PR，然后立刻回去干活。 / 可引导性（steerability）已经变好了 / 关于成本的一点说明：Astra 和 Claude Fable 5.2 的基础输入输出 token 费率相同，但你会发现对许多任务来说，它可能比 fable 的任务少用 5–10 倍 token · https://x.com/jxnlco/status/2131467510889447474

有用的部分是那次引导。重写到一半，他问他们在各个 provider 上一直在修的都是哪些 bug。

Codex 翻了一遍旧 PR，回答了问题，然后立刻回去干活。写成提示词是这样：

```python
目标：把这个库重写为 v2.0.0。快 100 倍，代码量减半。
保留公共 API。完整测试套件是终点线。
你有 24 小时。

（运行中途的引导）
继续之前先回答：我们在各个 provider 上反复修的都是哪些 bug？
查一下旧 PR，列出来，确保 v2 不会再犯，然后继续。
```

这个问题是让一次长跑变聪明的最便宜的办法：在它重蹈覆辙之前，把它指向自己的历史。

> **OpenAI 团队的提示词有什么共同点：**

- 一份简短的 AGENTS.md，写约定和边界，而不是操作配方

- 一个结果和一种检查它的方式，而不是一串步骤

- 写进提示词里的时间预算

- 用子智能体做并行工作，所有子智能体共用一个截止时间

- 在运行中途引导，而不是把它停下来

下面的工厂，就是把这五条规则变成不需要你在场也能运行的样子。

---

## 12 条用于你的工厂的提示词

下面是我用来运行这个工厂的提示词。它们遵循上面 OpenAI 团队的那些规则。

前三条你每晚都会用，其余的按需取用。

**1 · 工头（Persistent 模式，night/FOREMAN.md）**

```python
你是夜班的工头。现在是 {time}。硬性停止：06:30。

读取 night/queue.md。对每张四个字段（outcome、constraints、verify、budget）齐全的工单：
1. 给 night/briefs/T-<id>.md 写一份简报：结果、可能涉及的文件、verify 命令、不能碰的东西。
2. 运行 `node night.js start T-<id>`（如果 mode 写明则用 `bestof3`）。同时运行的绝不超过 CAPS.parallel 个。
3. 每 10 分钟运行一次 `node night.js status`。不要读 worker 的代码。只相信 exit code 和账本。
4. 当一张工单被停放时，读它的 NOTES.md，并在 night/questions.md 加一行：人必须决定什么。

绝不自己编辑应用代码。绝不修改 CAPS。06:30 停止派发，等待运行中的工单，然后停下。
```

**2 · Worker 简报（由 night.js 发送，medium 推理强度）**

```python
工单 {id}：{title}
结果：{outcome}
约束：{constraints}
验证：{verify}   ← 它必须以 0 退出。运行它的是代码，不是你。
预算：{minutes} 分钟，diff ≤ {lines} 行。

在分支 night/{id} 上工作。先读 AGENTS.md。
循环：修改 → 运行 verify → 修复。如果 3 轮之后 verify 仍然失败，或者你需要一个这份简报里没有的决策，把你试过的和你需要的写进 NOTES.md，然后停下。
全绿之后：提交、推送，并用一段话回复：改了什么，评审应该先看什么。
```

**3 · 评审（fork 上的全新会话，low 推理强度）**

```python
你在评审一个 pull request。它不是你写的。
工单：{ticket}
运行：git diff main...night/{id}

回答一个问题：依赖这项改动的人，会实现错或测试错什么？
检查：约束是否遵守、没有弱化或删除测试、没有新增 `any` 或被跳过的测试、没有无关文件。
严格按此回复：
PASS
或
FAIL
- file:line · 哪里不对 · 应该怎么做（最多 5 条）
```

**4 · 工单撰写者（晚上运行，基于你的笔记）**

```python
把我下面的笔记变成 night/queue.md 的夜班工单。
每张工单需要：结果（一种状态，不是一个动作）、约束（不能碰的路径）、验证（一条 shell 命令，只有完成时才以 0 退出）、预算（分钟、尝试次数、最大 diff 行数）、模式（single 或 best-of-3）。
没有验证命令的一律拒绝：把它们列在「需要人类」下面，并写出要回答的问题。
最多 8 张工单。笔记：
{notes}
```

**5 · best-of-3 拆分（发给 fork 2 和 fork 3）**

```python
你是这张工单 3 次尝试中的第 {n} 次。尝试 1 走的是最明显的路线。
走一条真正不同的路：不同的库、不同的数据流，或者一个更小的改动来解决同一个结果。
同样的验证、同样的约束、同样的预算。在最终回复里说明你走的是哪条路，以及它为什么可能胜过那条明显的路。
```

**6 · 晨报（07:00 的 cron）**

```python
根据 night/ledger.jsonl 和 night/questions.md 写晨报。最多 25 行。
顺序：1) 我必须做的决定（来自 questions.md），2) 就绪的 PR，diff 最大的在前，附链接，3) best-of-3 的赢家以及它们为什么赢（验证、diff、运行时间），4) 停放的工单，每张一行，5) 合计：工单、PR、停放、token、计算分钟数。
事实只能来自账本。如果某个数字不在账本里，写「not logged」。发布到 #night-shift。
```

**7 · 解救停放的工单（早上，和你一起）**

```python
工单 {id} 昨晚被停放了。读取 night/briefs/{id}.md、分支 night/{id} 及其 NOTES.md。
用 5 行告诉我：试过什么、卡在哪里、需要我做的那一个决定，以及今晚能把它做完的最小工单。
```

**8 · 每周园艺（周日的 cron）**

```python
对照 docs/style.md 和 docs/architecture.md 扫描仓库。
最多找出 5 处小的漂移：死导出、重复的 helper、过时的文档、不一致的命名。
为每一处写一张夜班工单，含结果、约束、验证，预算 30 分钟、300 行。追加到 night/queue.md 的 "gardening" 下面。不要改代码。
```

**9 · 给工厂的 AGENTS.md（每个仓库运行一次）**

```python
为这个仓库写 AGENTS.md 的夜班部分。最多 40 行。它是一张地图，不是一本手册。
包括：
- 证明一项改动已完成的那条命令（在 package.json / Makefile / CI 配置里找）
- 分支和 PR 规则：一张工单 = 一个分支 night/T-<id> = 一个 PR
- 任何智能体都不能碰的路径（migrations、infra、secrets、生成的代码）
- Codex 系统提示词里的 3 条工作规则（反驳、障碍、长跑），逐字照录
- 「如果你卡住超过 20 分钟，把你试过的写进 NOTES.md，然后停下。」
- 指向 docs/architecture.md 和 docs/style.md 的链接，而不是复制它们
然后列出当前 AGENTS.md 里只为哄旧模型而存在的内容，并提议删掉它们。
```

**10 · 一条 Codex 线程里的智能体团队（白天，不需要工厂）**

```python
/persistent
你领导一个小型的子智能体团队来完成这个任务。你总共拥有 {hours} 小时。
任务：{outcome}
完成条件：{verify command} 退出码为 0。

拆分工作：一个子智能体梳理代码并把计划写进 PLAN.md，两个子智能体在各自的分支上
构建计划的不同部分，一个全新的子智能体评审每一份 diff 并试图攻破它。
你不写代码。你负责分配、合并分支、运行验证命令并做决定。
每 30 分钟，发一行：已完成什么、还剩什么、剩余时间。
如果两个子智能体需要同一个文件，先完成一个。在截止时间前 15 分钟停下并汇报。
```

**11 · 睡前反馈批次（下线前发送）**

```python
这是我今天的全部反馈。先别开始，先把它们全部读完。
{feedback 1}
{feedback 2}
{feedback 3}
把它们归组成相互独立的任务。用子智能体来分而治之。
所有事情加起来你有 {hours} 小时。先完成最小的任务，
这样即使某个大任务时间用尽，也总有些事做完了。
最后留一张清单：做完了、没做完、以及需要我决定什么。
```

**12 · 运行中途的引导（你在手机上查进度时用）**

```python
不要停，只是调整。
1. 还剩多少时间，到那时会完成什么？
2. 今晚哪个问题你修了不止一次？查一下账本和旧 PR。
   确保接下来的工单不会再撞上它。
3. {一条新的指令，如果有的话}
然后继续。
```

---

## 你的第一晚，一步一步来

1. 15 分钟：在 [Agent37](https://www.agent37.com/) 注册，用 agent37-codex 创建工头，连接你的 OpenAI key 或 ChatGPT 登录

2. 20 分钟：写 Dockerfile.worker，注册它，预热一个实例并把它快照为 night-worker

3. 15 分钟：复制 night.js 和 CAPS，把白名单设为 GitHub、OpenAI 和 Agent37

4. 20 分钟：用提示词 4 写五张工单，亲手把每条 verify 命令跑一遍

5. 5 分钟：加上 22:30 开班 cron 和 07:00 报告 cron

6. 2 分钟：或者打开终端，输入 /persistent 并粘贴提示词 1

7. 早上：先读停放的工单，再读 PR，然后合并

---

## 结语：

软件工厂不是一个模型。它是一个队列、一个车间和一组闸门。

GPT-6.3 Astra 带来了一个月前谁也买不到的那一部分：一个能整夜持续工作、写出来的代码仍然能让人合并的模型。Persistent 模式给了工头耐心。工单给了它边界。

[Agent37](https://www.agent37.com/docs/agents-api/crons.md) 带来了让它成为工厂而不是演示的那些部分：每个 worker 一台常开的机器、能唤醒沉睡车间的 cron、用于 best-of-3 的 fork、用于闸门的 exec，以及一份以美分计的账单。

Armin 的 35 小时和 Claire 的 12 小时跑的是同一个模型。差别在于边界。

今晚写五张工单。明天早上读五个 PR。

如果这篇帮你省下了一个周末的接线时间，关注我，看下一篇。

