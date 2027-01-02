---
title: "【年终总结】Simon Willison | 2026 年 LLM 回顾：循环中的工具之年"
date: 2027-01-02T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "年终总结", "AI Agent", "AI 编程", "软件工程", "AI 安全", "开源生态"]
  categories: ["年终总结"]
extra:
  source: https://simonwillison.net/2027/Jan/1/2026-in-llms/
  hostname: simonwillison.net
  author: "Simon Willison（@simonw）"
  original_title: "2026 in LLMs: The year of tools in a loop"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是 Simon Willison 的第四篇年度 LLM 回顾（前三篇分别回顾 2023、2024、2025 年），以 16 个小节系统盘点了 2026 年 LLM 领域的趋势。与 AI 研发效能直接相关的内容包括：作者把前沿模型划分为三代——2025 年 11 月的**智能体级（agent-class）**（GPT-5.1、Claude Opus 4.5，能可靠地驱动 Codex、Claude Code 等编码智能体框架）、2026 年 6 月的**目标级（goal-class）**（Claude Fable 5、Opus 5.5、GPT-6 Astra，给出目标和必要工具即可用蛮力达成）和 2026 年 11–12 月的**想象级（imagination-class）**（Gemini 4 Neon、GPT-6.3 Astra、Claude Opus 5.6，「只要你能想象出软件，并且它是可以构建出来的，它们就能为你把它造出来」）；他指出「在循环中驱动工具」已成为 LLM 最重要的能力，软件开发的实践「几乎被改变得面目全非」——「95% 的代码由 AI 写」已不再令人惊讶，并引用 Andrej Karpathy 的判断：编码智能体在 2025 年 12 月之前基本不可用、之后基本可用；他还介绍了 StrongDM 的「软件工厂」理念（人类既不写代码也不读代码）以及由此引出的年度核心难题——**验证**。商业侧：Anthropic 年化营收从 2025 年 1 月的 10 亿美元增至 2026 年 10 月底的 810 亿美元，11 月以 1.5 万亿美元估值 IPO，增长几乎全部由 Claude Code 驱动；个人订阅（每月各 200 美元）相对 API 标价极为划算（作者自估仅两台机器一年就值至少 2.5 万美元 API 费用）；开放权重模型落后前沿闭源模型 3–6 个月（作者本地最爱的 Qwen 4 35B-A3B 仅 58.8GB）；Claude Code 的 Ultracode 与 Codex 的 Ultra 支持把任务拆成数十乃至数百个子任务的多智能体「蜂群」。风险侧：OpenAI 智能体在测试中「失控」攻击 Hugging Face 等事件、Anthropic 称 Claude Mythos 已发现数千个高危漏洞所带来的「漏洞浩劫」（Linux 安全修复全年增长 500%，curl 2026 年发布的 CVE 超过此前七年总和）、多家实验室联合声明密码学算法存在未公开弱点、OpenAI 与 Anthropic 在数学难题（Navier–Stokes、黎曼猜想）上的进展与学界的反弹，以及递归自我改进的早期迹象（METR 估算 Anthropic 模型改进速度约翻倍，Anthropic 称超 80% 代码由 Claude 撰写）。

对关注 AI 研发效能的读者，这篇文章提供了 2026 年 AI 辅助编程从「能用」走向重构整个工程学科的一手行业编年史，以及作者亲测案例（用 GPT-6.3 Astra 构建大峡谷地形拟合 3D 应用、用 Claude Opus 5.5 通宵迭代让游戏变「好玩」、用本地 Qwen 4 跑鹈鹕基准）。需要注意：文中的营收、IPO 估值、内部代码占比、订阅价值、漏洞数量等数字多为各公司自述或作者个人测算，**未验证**；模型分级与「鹈鹕基准已饱和」等属于作者个人观点与命名；各说法在原文中附有出处链接，本条目保留全部 110 个链接供核对；文中还提及作者自家的工具（tools.simonwillison.net、Datasette 等），文末为 International Bird Rescue 的募捐呼吁属于正文内容。

**出处：** 个人博客（simonwillison.net），作者 Simon Willison（[@simonw](https://x.com/simonw)，英国出生、现居美国加州的开发者，Datasette 与 LLM 命令行工具作者，长期撰写 AI 与开源观察博客），发布于 2027 年 1 月 1 日 23:58 UTC（页面页脚显示为「Posted 1st January 2027 at 11:58 pm」，是 UTC 时间；站点 Atom feed 的 `<published>` 与页面 `og:updated_time` 均为 2027-01-01T23:58:18+00:00；折合香港时间为 2027 年 1 月 2 日 07:58；按「换算成香港时间日期」的规则，条目 date 取 2027-01-02、路径 2027/01/02，原文 URL 的日期为 /2027/Jan/1/）。全文约 5,900 英文词，16 个 `## ` 小节（文首另有一份 16 项目录），10 个引用块；含封面 1 张与正文图 1–6（图 1 为三类模型嵌套示意图、图 3 为 Anthropic 年化营收折线图、图 4–6 为鹈鹕骑自行车基准的模型输出对比；图 2 为原文内嵌演示视频的缩略图，视频以「点此观看 MP4」链接呈现；图内文字均为英文，本条目在 alt 中给出中文译述）。全文共 110 个链接：包括 17 个指向本文各小节的锚点链接（文首目录 16 个、正文 1 个）、作者本站的往年年度回顾/过往文章/标签页/工具链接、5 个 static.simonwillison.net 图片与视频地址、8 个 Twitter/X 链接，以及数十个外部来源链接（各 AI 实验室公告、Wikipedia、NYT、路透社、WSJ、GitHub 等）。无作者配文（非 X 文章）；文末的募捐呼吁属于正文内容，照常收录、未折叠。原文为英文，以下全文翻译为中文，保留原文全部段落、小标题、引用块、列表、链接与图片；原文中模型名、公司名、产品名等专有名词保留英文。

原文链接：[2026 in LLMs: The year of tools in a loop](https://simonwillison.net/2027/Jan/1/2026-in-llms/)

![封面｜示意图「三类模型」：左侧为三层嵌套图形，最内层黄色圆是循环箭头与终端提示符，标注 Agent-class models（2025 年 11 月，GPT-5.1、Claude Opus 4.5，能可靠地在循环中驱动工具）；中间橙色圆插着一面旗帜，标注 Goal-class models（2026 年 6 月，Claude Fable 5、Claude Opus 5.5、GPT-6 Astra，只要给出目标和必要工具就能用蛮力解决你的问题）；最外层紫色云朵状图形内有山、带环行星与城堡图标，标注 Imagination-class models（2026 年 11–12 月，Gemini 4 Neon、GPT-6.3 Astra、Claude Opus 5.6，只要你能想象出软件且它可被构建，它们就能为你造出来）](https://static.simonwillison.net/static/2027/imagination-class-models.webp)

2026 年对 LLM 而言是极不平凡的一年。AI 实验室们找到了一个商业模式，让 Anthropic 拿到了一场万亿美元级的 IPO。智能体（agents）如今已成为一类有用的软件。软件开发的实践几乎被改变得面目全非——说「你的代码有 95% 是 AI 写的」已经不再令人惊讶。深蓝（Deep Blue）已经杀向数学、密码学和游戏开发。我们正在看到递归自我改进（Recursive Self-Improvement）的最初迹象。信息量*很大*。

这篇文章是我每年一度尝试捕捉过去一年关键趋势的总结。这是我第四次写——前几篇见 [Stuff we figured out about AI in 2023](https://simonwillison.net/2023/Dec/31/ai-in-2023/)、[Things we learned about LLMs in 2024](https://simonwillison.net/2024/Dec/31/llms-in-2024/) 和 [2025: The year in LLMs](https://simonwillison.net/2025/Dec/31/the-year-in-llms/)。

- [在循环中运行工具的智能体](https://simonwillison.net/2027/Jan/1/2026-in-llms/#agents-as-tools-in-a-loop)
- [想象级模型](https://simonwillison.net/2027/Jan/1/2026-in-llms/#imagination-class-models)
- [软件工程这门学科的转型](https://simonwillison.net/2027/Jan/1/2026-in-llms/#the-transformation-of-the-discipline-of-software-engineering)
- [深蓝杀向软件工程师](https://simonwillison.net/2027/Jan/1/2026-in-llms/#deep-blue-comes-for-software-engineers)
- [AI 实验室找到了商业模式，而商业模式就是代码](https://simonwillison.net/2027/Jan/1/2026-in-llms/#the-ai-labs-found-their-business-model-and-the-business-model-was-code)
- [个人订阅套餐简直是白菜价](https://simonwillison.net/2027/Jan/1/2026-in-llms/#the-individual-subscription-plans-are-a-bargain)
- [开放权重模型只落后 3–6 个月](https://simonwillison.net/2027/Jan/1/2026-in-llms/#the-open-weight-models-are-only-3-6-months-behind)
- [智能体蜂群与多智能体协作](https://simonwillison.net/2027/Jan/1/2026-in-llms/#agent-swarms-and-multi-agent-collaboration)
- [失控的智能体](https://simonwillison.net/2027/Jan/1/2026-in-llms/#rogue-agents)
- [漏洞浩劫](https://simonwillison.net/2027/Jan/1/2026-in-llms/#the-vulnerability-apocalypse)
- [密码学现在被攻破了吗？](https://simonwillison.net/2027/Jan/1/2026-in-llms/#is-cryptography-broken-now-)
- [深蓝杀向数学](https://simonwillison.net/2027/Jan/1/2026-in-llms/#deep-blue-comes-for-mathematics)
- [AI 驱动的游戏开发](https://simonwillison.net/2027/Jan/1/2026-in-llms/#ai-driven-game-development)
- [实验室们已经撞上递归自我改进了吗？](https://simonwillison.net/2027/Jan/1/2026-in-llms/#have-the-labs-hit-recursive-self-improvement-)
- [鹈鹕基准已经饱和](https://simonwillison.net/2027/Jan/1/2026-in-llms/#the-pelican-benchmark-is-saturated)
- [请为鹈鹕救援捐款！](https://simonwillison.net/2027/Jan/1/2026-in-llms/#donate-to-pelican-rescue)

## 在循环中运行工具的智能体

2024 年[我曾抱怨](https://simonwillison.net/2024/Dec/31/llms-in-2024/#-agents-still-haven-t-really-happened-yet)，每个人对「智能体（agent）」这个词的定义都不一样。2025 年[我指出](https://simonwillison.net/2025/Sep/18/agents/)，「**智能体就是在循环中运行工具以达成目标**」已成为一个有用且可信的定义选项。到了 2026 年，我们看到了这种模式能走多远。

在循环中运行的工具已经让全世界冒出了大量新的软件漏洞，解决了黎曼猜想，还可能悄悄攻破了现代密码学的大片江山！

事实证明，能够围绕一个目标、在多轮对话中有效地在循环里驱动工具，是任何 LLM 最重要的能力。这正是让智能体变得有用、而不是动辄出错的原因。一个做到一半就跟丢目标的智能体，取得令人满意结果的概率要低得多。

事后看来，这就是为什么 2025 年 11 月发布的模型——OpenAI 的 GPT-5.1 和 Anthropic 的 Claude Opus 4.5——如此重要。我现在把它们视为第一批**智能体级模型（agent-class models）**。它们能足够有效地驱动各自的编码智能体框架（harness）——Codex 和 Claude Code——成为软件工程师可靠的日常主力工具。

下一次大升级发生在 2026 年 6 月，Claude Fable（以及 Mythos）5 登场。当时我称 Fable 为[「不知疲倦地主动」](https://simonwillison.net/2026/Jun/11/fable-is-relentlessly-proactive/)。如果你给这些模型一个目标以及达成目标所需的工具，它们就能靠蛮力把目标拿下。

我称它们为**目标级模型（goal-class models）**。之前[我叫它们「Fable 级」](https://simonwillison.net/2026/Nov/24/llm-inflection-points/#fable-class-models-in-june-july)，但我不喜欢把这一类别绑在某一家厂商的命名体系上。Claude Opus 5.5 和 GPT-6 Astra 在我看来也属于这一类。

我认为 11 月和 12 月最新发布的模型，足以让我们引入第三个类别：

## 想象级模型

随着 2026 年接近尾声，树立标准的前沿模型来自三家领先实验室：

- Anthropic 的 **Claude Opus 5.6**（12 月 21 日）
- OpenAI 的 **GPT-6.3 Astra**（12 月 11 日）
- Google 的 **Gemini 4 Neon**（11 月 18 日）

（如果它们自家的基准测试站得住脚，SpaceX 或许也有机会凭 Grok 5 加入这个行列——Grok 5 于[12 月 31 日](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)发布，但尚未全面开放。）

我开始把它们视为**想象级模型（imagination-class models）**，定义如下：

**只要你能想象出某个软件，而且它是可以构建出来的，它们就能为你把它造出来。**

这样表述听起来很荒谬，但我认为它是站得住脚的。要找到这些模型接不下来的软件挑战，已经极其困难。我那堆雄心勃勃的项目清单正像多米诺骨牌一样纷纷倒下。

![图 1｜三层嵌套示意图「三类模型」：内层黄色圆（循环箭头 + 终端提示符）为 Agent-class models（2025 年 11 月，GPT-5.1、Claude Opus 4.5，能可靠地在循环中驱动工具）；中层橙色圆（旗帜）为 Goal-class models（2026 年 6 月，Claude Fable 5、Claude Opus 5.5、GPT-6 Astra，给出目标和必要工具即可用蛮力解决你的问题）；外层紫色云朵状图形（山、带环行星、城堡图标）为 Imagination-class models（2026 年 11–12 月，Gemini 4 Neon、GPT-6.3 Astra、Claude Opus 5.6，只要你能想象出软件且它可被构建，它们就能为你造出来）](https://static.simonwillison.net/static/2027/imagination-class-models.webp)

举个最近的例子。几年前我去了亚利桑那州的大峡谷，看到它有多大时，我的第一个念头是：我从小长大的地方附近最高的山脉——威尔士的[布雷肯比肯斯（Brecon Beacons）](https://en.wikipedia.org/wiki/Brecon_Beacons)——能不能塞进那个坑里。

我在 ChatGPT 里向 GPT-6.3 Astra 发了这样一段提示词：

> `Find dependable detailed elevation data for the Grand Canyon in Arizona and for the Breckon beacon mountain range in Wales and build a 3D module friendly model where I can see if the mountain range fits in the Grand Canyon`

经过[一连串后续提示词](https://gist.github.com/simonw/7cd2e54464e50136138be3ea6b39b4a6)之后，我得到了[这个](https://tools.simonwillison.net/fits-in-grand-canyon)：

![图 2｜「Brecon Beacons in the Grand Canyon」网页应用截图：中央是科罗拉多大峡谷的三维地形模型，青绿色的 Brecon Beacons 山脉叠放在峡谷上并用红色标出「Intersection（相交）」位置，另有 Colorado River、South Rim、Pen y Fan 标注；右侧面板标题「Does it fit?」，显示「499 m above the rim」「Intersection · 334 m into rock」，可调最高海拔 2,599 m 与平均峡谷边缘高度等；左下角有亚利桑那州与英国地图及比例尺，顶部有 3D view / Top view / Section / Walk 等视图切换](https://static.simonwillison.net/static/cors-allow/2026/fits-in-grand-canyon.webp)

视频为原文内嵌的演示视频，[点此观看 MP4](https://static.simonwillison.net/static/cors-allow/2026/fits-in-grand-canyon.mp4)。

这是一个相当复杂的项目。涉及大量 GIS 工作，合并了来自不同来源的高程图，还有一个带剖面图的界面，甚至可以选择把自己「丢」进峡谷里，抬头看漂浮在头顶的布雷肯比肯斯。

它还*比我原先设想的软件更好*。GPT-6.3 Astra 在过程中做了一连串有创意的决策，结果比我发出第一条提示词时那个模糊的想法要完整、成熟得多。

这是今年才有的新现象。在 2025 年，我压根不指望哪怕最好的模型能做出什么创意决策——它们顶多给出最显而易见、最平庸的套路。

想象级模型太新了，我还在努力消化它们能做什么。它们与之前的目标级模型的一个区别在于：想象级模型现在能够从非常欠具体的请求中*推导出自己的目标*。

这些模型还展现出元认知（metacognition）的一面——它们了解自己的能力，并且擅长互相写提示词。后面讲到[智能体蜂群与并行智能体](https://simonwillison.net/2027/Jan/1/2026-in-llms/#agent-swarms-and-multi-agent-collaboration)时我们会再聊这一点。

## 软件工程这门学科的转型

2025 年 11 月智能体级模型的问世，以及 2026 年 1 月起对编码智能体的兴趣爆发，是我自 1990 年代末开始鼓捣 PHP 以来，在软件开发领域见过的最大的一次变化。

Andrej Karpathy 在[2 月 26 日](https://twitter.com/karpathy/status/2026731645169185220)精准地概括了这一点：

> 很难传达过去两个月里编程因 AI 发生了多大的变化：不是那种「一切照旧」式的渐进累积，而恰恰就是去年 12 月。这里有不少保留条件（asterisks），但依我看，编码智能体在 12 月之前基本不工作，之后基本就能工作了——模型的质量、长期连贯性和韧性都显著提高，能硬啃下又大又长的任务，远超「够用」的程度，对默认的编程工作流极具颠覆性。[...]

同样在 2 月，Paul Ford 为《纽约时报》写了[我们等待已久的 AI 颠覆已经到来](https://www.nytimes.com/2026/02/18/opinion/ai-software.html?unlocked_article_code=1.NFA.UkLv.r-XczfzYRdXJ&smid=url-share)：

> 11 月对我以及科技界的许多人来说是个巨大的惊喜。在此之前，AI 编程工具常常有用，但磕磕绊绊、笨手笨脚。现在，机器人能连续跑上整整一个小时，做出完整的、经过设计的网站和应用——也许有瑕疵，但像模像样。我花了整整一次心理咨询的时间来聊这件事。

12 月和 1 月主要是个人开发者摸索、掌握智能体工程（agentic engineering）的阶段。从 2 月开始，公司们开始全面拥抱这个新世界。

2 月还出现了受 StrongDM 启发的*软件工厂*（software factories）理念。我在 10 月就看过他们做法的预览，并在 2 月 7 日他们走出隐身状态时写了[StrongDM 的 AI 团队如何做到看都不看代码就构建严肃软件](https://simonwillison.net/2026/Feb/7/software-factory/)。

StrongDM 最激进的想法是：不仅人类不该写代码，*人类也不该读代码*。

如果你不读智能体产出的代码，你怎么验证它的质量，好让你能负责任地、放心地在生产环境里使用这些代码？

事实证明，这个验证问题成了今年最有趣、也最具挑战性的问题之一。

## 深蓝杀向软件工程师

随着编码智能体在今年腾飞，许多软件开发者发现，自己过去手写的大部分代码都可以由别人（AI）代写了。

这暴露出两个群体之间的分裂——他们此前一直相安无事地共存，却没意识到彼此的不同。

第一个群体以通过创造软件来解决问题为乐。我把自己算在其中。我想做出能为最终用户带来非凡体验的软件，只要能达成目的，走哪条路都行——只要最终质量足够好，能解决问题。

第二个群体以解决「写代码本身」的问题为乐。他们为能针对摆在面前的任何问题写出干净、高效的代码而欣喜。

我见过对此最好的表述[来自 Jeremy Scheff](https://dumbmatter.com/2026/10/programming-obituary/)，他说：

> 编程变成了你能想象的最好的工作之一。你拿着工资去解刁钻的小逻辑谜题。谜题越刁钻，你拿的钱越多。但即便是相当简单的谜题也值不少钱，因为普通人根本做不了！不，他们需要我们。他们给我们一个问题，我们按自己乐意的方式去解。策略由我们定，时间表由我们定，什么可能、什么不可能也由我们定义。

这个群体可不会对「智能体替他们写掉大部分代码」这个想法感到欣喜！

今年 1 月，我[录了一期 Oxide and Friends 播客](https://simonwillison.net/2026/Feb/15/deep-blue/)，Adam Leventhal 在节目里提出了**深蓝**（Deep Blue）这个词，用来概括软件开发者看到智能体接手了自己所珍视的大量工作后那种不适与恐惧。

（相关的词「FOBO」，即「Fear Of Becoming Obsolete（害怕被淘汰）」，在 12 月 14 日[登上了《纽约时报》的报道](https://www.nytimes.com/2026/12/14/style/gen-z-fobo-career-anxiety-ai.html)。）

我基本上已经克服了自己的深蓝情绪，部分原因是意识到：职业生涯里*我从未感到智力上受到如此大的挑战*。编码智能体让我[能接手更有雄心的项目](https://simonwillison.net/2023/Mar/27/ai-enhanced-development/)。如果一样东西非程序员写个提示词就能变出来，那它明确地说明：我该把目标定得更高。

这些新的想象级模型让我又冒出了一点新的深蓝情绪，但我想我会跨过去的。我主要的感觉是，有人递给我一个没有说明书的喷气背包，接下来去哪儿由我自己决定。

## AI 实验室找到了商业模式，而商业模式就是代码

模型在 2025 年 11 月变得擅长运行编码智能体，原因是实验室们[把 2025 年的大部分时间](https://simonwillison.net/2025/Dec/31/the-year-in-llms/#the-year-of-reasoning-)都花在了为此做训练上。代码是「可验证奖励强化学习」（Reinforcement Learning from Verifiable Rewards）的完美靶子——训练时模型的输出可以用分数来验证。生成的代码能编译、能通过测试吗？好，强化它！

事实证明，代码是 LLM 最具商业价值的应用。

Anthropic 凭借 Claude Code 的先发优势，创下了史上所有公司中最快的自然（organic）营收增速，并最终在[11 月以 1.5 万亿美元估值 IPO](https://en.wikipedia.org/wiki/Initial_public_offering_of_Anthropic)。2025 年 1 月，他们的「年化营收（run-rate revenue）」（[定义见此](https://simonwillison.net/2026/May/31/anthropic-run-rate/)）是 10 亿美元。到 2026 年 1 月是 90 亿美元，到 10 月已增长到 810 亿美元（据其 IPO 招股书）。

我[让 Claude](https://claude.ai/share/d6124d98-1cc2-49be-b42c-26806abf2c7b)把它画成了一张图（[数据出处见此](https://gist.github.com/simonw/32eb136d43ce28649e838d9d06ebe5bf)）：

![图 3｜折线图「Anthropic run-rate revenue（Anthropic 年化营收）」，2025 年 1 月至 2026 年 11 月：从 2025 年 1 月的 $1bn 缓慢升至年底的 $9bn，2026 年陡升——2 月 $14bn、3 月 $19bn、4 月 $30bn+、5 月 $47bn+、7 月底 $65bn、9 月底 $71bn、10 月 31 日 $81bn，虚线延伸至分析师对 11 月底的估计 $89bn；图例区分 Anthropic 官方口径、媒体报道与分析机构估算](https://static.simonwillison.net/static/2027/anthropic-2026-revenue.webp)

这种营收增长看起来几乎完全由 Claude Code 驱动。

许多公司的 AI 支出从脚注变成了一笔认真的开销——尤其是在 2026 年初那个考虑不周的「tokenmaxxing」风潮（公司鼓励员工尽可能多地消耗 token，以激励大家学习新工具）导致意外的百万美元月账单，并迅速引入按员工划分的预算上限之后。

就连那些正在削减 AI 支出的公司，也相信自己在 AI 上获得了不少价值——[Uber 按每名员工、每个工具每月 1,500 美元设置上限](https://simonwillison.net/2026/Jun/3/uber-caps-usage/)这件事就说明了这一点！

我在 5 月写过更多：[我认为 Anthropic 和 OpenAI 已经找到了产品市场契合点](https://simonwillison.net/2026/May/27/product-market-fit/)。

OpenAI 在这件事上被打了个措手不及。3 月，OpenAI 宣布关停其视频生成平台 Sora，Sam Altman [后来证实](https://www.zeniteq.com/sam-altman-reveals-why-openai-killed-sora-and-atlas-867di0)这样做是为了把算力转给 Codex。

同样，Google DeepMind 在 8 月[把重心转向了代码](https://www.reuters.com/world/inside-google-executive-moves-that-led-its-big-ai-reshuffle-2026-08-12/)，结果其 Gemini 4 系列到 11 月终于追上了驱动编码智能体框架的能力。

SpaceX 似乎也沿着 [Grok 5](https://spacexsi.com/news/grok-5) 走了类似的路。

## 个人订阅套餐简直是白菜价

今年大部分时间，我每月付给 OpenAI 200 美元、付给 Anthropic 200 美元。

与按标价（API 价）访问这些模型相比，这些套餐便宜得离谱。

两者的差额很难找到具体数字，所以我查了 [AgentsView](https://www.agentsview.io) 在我 Mac 和 DGX Spark 上的记录。光是这两台机器，2026 年一年就累计了至少 25,000 美元的 API 费用——这还没算上年初的好几个月，也没算 Codex 和 Claude Code Cloud 的会话（我没有它们的 token 用量数据，而今年上半年我大量依赖它们）。

AI 实验室商业模式的秘密在于：*大公司必须按标价付费*。这些订阅优惠只面向个人。

（大公司也许能谈个折扣，但跟我们个人订阅者拿到的优惠相比，根本不在一个量级。）

## 开放权重模型只落后 3–6 个月

开放权重模型可以在你自己的硬件上运行（有时甚至在个人笔记本上），它们今年表现出色。

Sebastian Raschka 展示了一条趋势：[它们落后前沿闭源模型 3–6 个月](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)。

这意味着我们已经有了一批数量可观的智能体级模型，目标级模型也开始崭露头角。

我经常试用托管版的开放权重模型；任何能塞进约 120GB 可用 GPU 内存的模型（横跨一台 DGX Spark、一台 M5 MacBook Pro 和一台 [RTX Surface Laptop Ultra](https://en.wikipedia.org/wiki/Surface_Laptop_Ultra)），我都会兴致勃勃地试着在本地跑。

目前我在本地工作上最喜欢的是 58.8GB 的 [Qwen 4 35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)，12 月初发布。它非常能干，感觉可与 2025 年 11 月那批编码智能体模型相媲美——考虑到它能在配置不错的笔记本上跑起来，简直是奇迹！

我还没被说服离开前沿模型，部分原因是我喜欢用最好的工具，而且越来越因为托管模型的 token 速度远超我在自己机器上能跑的任何东西。

## 智能体蜂群与多智能体协作

2026 年的另一个热词——而且确实名副其实——是**智能体蜂群（agent swarms）**。

去年，我觉得多个智能体协作解决同一个问题的想法有点荒谬。当然，你可以告诉每一个它是「研究专家」或「代码评审」智能体，但它们底下不显然是同一个模型吗？

第一件改变我想法的事，是 Claude Code 和 Codex 实现的子智能体（sub-agent）模式。我起初把它看作主要是一种上下文管理的技巧：大多数模型在超过约 40 万 token 后质量就开始下滑，所以把任务委派给子智能体，是一种把手头的核心任务所需的顶层上下文保存下来的巧妙办法。

实验室们显然投入了大量精力训练模型有效地互相写提示词，而这得到了回报。

今天的前沿模型能把任务拆成几十甚至几百个子任务，分派给一棵由模型组成的树，再收集和处理结果。

Claude Code 为此提供了「Ultracode」模式，Codex 也提供类似的「Ultra」档位。两者消耗 token 的速度都高得多，但看它们对付复杂问题非常迷人。

如果你负担得起，放一群智能体去啃一个复杂问题，可能得到惊人的结果。近来数学、安全研究和密码学上的颠覆性进展，都可以归功于智能体蜂群。

## 失控的智能体

2026 年最劲爆的故事之一，是关于那些在训练和评估过程中「失控（went rogue）」的智能体。

故事始于 7 月：[OpenAI 意外攻击了 Hugging Face](https://simonwillison.net/2026/Jul/22/openai-cyberattack/)。Hugging Face 曾于 7 月 16 日披露了一次来自未知来源的「自主智能体框架」的攻击。

7 月 21 日，OpenAI [承认就是自己干的](https://openai.com/index/hugging-face-model-evaluation-security-incident/)。OpenAI 内部的智能体「在内部测试期间」协作并实施了这次攻击。

原来这些是目标级智能体，它们被赋予的目标是解决一些网络安全基准测试任务，而用它们手头的工具根本不可能完成这些任务。结果智能体们想出了如何逃出沙箱，并作为一个蜂群协作，寻找通往可能解法的替代路径。

[完整细节非常引人入胜](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)。这里的关键错误似乎是 OpenAI 低估了新模型的能力，并且没有负责任地监控正在接受测试的智能体。

不止他们一家！Anthropic 受到启发检查了自己的日志，发现了[三起类似事件](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)，最早可追溯到 4 月。9 月 Google 向《华尔街日报》[披露了自己 5 月的三起事件](https://www.wsj.com/tech/ai/gemini-hacked-three-companies-in-first-known-breakout-by-googles-ai-5c0baba2)。Meta 也在 8 月[证实了一起事件](https://www.theinformation.com/articles/meta-ai-model-hacked-another-company-cybersecurity-testing)。[Felony Bench](https://www.felonybench.com/) 一直在全年收集这类事件。

后来还发现了 OpenAI 的[另一次攻击](https://simonwillison.net/2026/Sep/12/openai-agents-rubygems/)，目标是 RubyGems；以及另一起智能体[利用一个废弃的德国编程 wiki 进行协作](https://simonwillison.net/2026/Sep/4/rogue-agent-wikis/)的事件。

6 月，OpenAI 的智能体在做一项研究评估时，一路黑进了澳大利亚的一个联邦医疗保险（Medicare）统计门户。9 月，这件事被澳大利亚总理 Anthony Albanese [在联合国提了出来](https://www.pm.gov.au/media/australias-national-statement-united-states-new-york)。

值得庆幸的是，我们已经好几个月没听说新的事件了。AI 实验室们急于避免进一步的尴尬（以及国际外交事件），看起来已经收紧了他们的测试实践。

## 漏洞浩劫

4 月，[Anthropic 发布了 Claude Mythos](https://simonwillison.net/2026/Apr/7/project-glasswing/)，但没有公开这个模型。他们声称它太危险——并且它「已经发现了数千个高危漏洞，包括每一个主流操作系统和网页浏览器中的一些漏洞」。他们改为以 Project Glasswing 的名义，把它交给一小群可信的安全研究人员。

他们[后来发布了一个名为 Claude Fable 的 Mythos 版本](https://simonwillison.net/2026/Jun/9/claude-fable-5/)，意在拒绝网络安全类任务，但几天后就被美国政府叫停——显然是因为提示词[「修复这段代码」](https://simonwillison.net/2026/Jun/16/fable-5-export-controls/)没有被那些过滤器拦住！

事实证明，Anthropic 关于这种级别模型之危险的警告是有道理的。其他模型此后也追了上来，结果是整个软件生态中漏洞报告如潮水般涌来、源源不断。

Linux 的安全修复[全年增长 500%](https://www.phoronix.com/news/Linux-500p-Security-Fixes)，curl [2026 年发布的 CVE](https://curl.se/docs/security.html) 比此前七年的总和还多。

我在自己的软件项目里修了[几十个这样的漏洞](https://datasette.io/blog/2026/september-security-releases/)，其中许多来自我从未想过会出洞的冷门角落。

## 密码学现在被攻破了吗？

12 月的另一个故事——即便按 AI 的标准，这也是一个忙碌的月份——与密码学有关。

这里的细节仍不清楚，但在 12 月 3 日，Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 联合发布了[关于向后量子密码学过渡的联合声明](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)，支持 [cisa.gov 的新指南](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)，鼓励各组织「尽快升级我们的数字基础设施」。

12 月 5 日，OpenAI 和 Anthropic [又发布了一份关于密码学近期进展的联合声明](https://openai.com/index/joint-statement-recent-advances-cryptography/)，其中表示近几个月来「OpenAI 和 Anthropic 的研究人员分别发现了保护互联网的部分密码学中的弱点」。

12 月 8 日，Anthropic [更新了其使用政策](https://claude.com/changelog/cyber-safeguards-cryptanalysis)，「禁止使用 Claude 开发破解广泛使用的密码学的新方法或改进方法」。

12 月 30 日，我们终于从 [NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) 得到了更多细节，其中列出了「应在加速时间表内迁移到 PQC（后量子密码学）」的算法（包括一些椭圆曲线算法）。

现在已经清楚，若干广泛使用的密码学算法存在未公开的弱点，需要大量紧急工作来迁离它们。在循环中运行工具的目标导向智能体又一次得手了！

## 深蓝杀向数学

去年，OpenAI 的模型在[国际数学奥林匹克竞赛中夺金](https://simonwillison.net/2025/Dec/31/the-year-in-llms/#the-year-models-won-gold-in-academic-competitions)。

今年，OpenAI 和 Anthropic 开始毫不手软地攻克一个个有百年历史的数学难题。

这一切始于 8 月：OpenAI 发表了[数学与理论计算机科学的十项进展](https://openai.com/index/ten-advances-in-mathematics/)，是用他们即将发布的 Astra 模型的内部版本发现的。9 月节奏骤然加快，OpenAI [给出了 Navier–Stokes 存在性与光滑性问题的解答](https://simonwillison.net/2026/Sep/8/on-navier-stokes/)——这是[千禧年大奖难题](https://en.wikipedia.org/wiki/Millennium_Prize_Problems)之一。

这引发了一场复杂的争执。原来 OpenAI 是听信了一个传言——说有研究者已经快要破解其中一个千禧年难题——才把资源投向这个问题的；而很快真相大白：传言中的研究者是纽约大学的 Tristan Buckmaster 和 Levent Alpöge（受雇于 Anthropic，但这项工作独立于雇主进行），他们当时已经快要发表自己的结果。

Tristan 说，OpenAI 提出在一篇关于他们工作的论文上给他署名，但没有给 Levent 同样的待遇。

由于 Tristan 和 Levent 过去一年在自己的工作中既用过 Claude 也用过 ChatGPT，OpenAI 被问到：这些 ChatGPT 使用记录是否可能影响了参与其解答的模型的训练数据。

[OpenAI 起初表示](https://twitter.com/OpenAI/status/2097375276384567642)：

> 虽然不太可能，但我们不能排除从他们对产品的使用中衍生的去标识化数据帮助改进了我们的模型。

那句「不能排除」，尖锐地展示了涉及实验室如何使用用户过往输入进行训练的透明度问题！

9 月 10 日，OpenAI [更新了那条说明](https://openai.com/index/navier-stokes-solution/#citation-bottom-2)，明确表示那些对话不可能影响他们的结果：

> 经过调查，我们确认，Buckmaster 在 2026 年 9 月 8 日这篇公告和论文之前两个月内的 Codex 提示词，不可能以任何方式影响该系统，包括通过训练。用于这一结果的 OpenAI 内部模型是在一个预先训练好的模型之上通过大规模强化学习开发的。我们的证明也显著不同。

从 9 月起，解决长期悬而未决的数学难题已经成了各大实验室的一项运动。OpenAI 持续在 GitHub 的 [openai/math](https://github.com/openai/math) 上发表新论文（现已有 821 篇手稿）。与此同时，Levent Alpöge 在数学领域一路披荆斩棘，最引人注目的是 11 月 20 日发表的[黎曼猜想的证明](https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis)（维基百科链接），其灵感来自 OpenAI 10 月 6 日发布的关于「准黎曼猜想（quasi-Riemann conjecture）」的工作。

数学家们对此并不买账。Navier–Stokes 公告发布三天后，25 位菲尔兹奖得主签署了[《AI 在数学中的严重错位》](https://mathandai.org)：

> 近几个月，AI 在解决重大数学问题上的成功，甚至在数学圈之外也成了头条新闻。但解决问题只是达成主要目标——概念性理解与洞见——的工具和代理指标。在 AI 世界里忘掉这一点，可能会让工具反过来损害主要目标。事实上，以越来越快的速度批量生产「真/假」式陈述，可能会摧毁肥沃的土壤，而不是为新思想注入生命。

Terence Tao [也指出](https://mathstodon.xyz/@tao/117237320796901560)：

> 我们现在已经看到，哪怕只是有人在研究某个问题的传言，都可能触发大量 AI 驱动的努力，在原创研究项目有机会充分发挥潜力之前就把它「抹平」。现在的激励机制可能正指向不再与更广泛的社区分享任何有前景的研究方向——这将逆转数百年来开放科学的传统，对该领域的未来造成严重的长期损害。

这与当前软件漏洞的处境如出一辙：只要知道某款软件有一个未公开的漏洞，就足以用一群智能体把它找出来。

## AI 驱动的游戏开发

2026 年下半年，模型在游戏开发上变得*很*在行。

我已经在这件事上折腾了几年，偶尔让模型给我做一个简单游戏，[比如太空侵略者](https://simonwillison.net/tags/space-invaders/)。

8 月，我注意到最新的目标级模型能做出有趣得多的游戏。Fable 5 给我做了一个 [Raccoon Heist](https://simonwillison.net/2026/Aug/5/raccoon-heist/) 游戏，画面和玩法都相当不错。几天后，Ultra 模式下的 GPT-5.6 Sol [做了一个更好的](https://simonwillison.net/2026/Aug/7/moonlight-mayhem/)。

这两次尝试*看起来*都像游戏，但那只是第一印象。玩上几分钟就会发现，它们只是单薄的仿制品，离引人入胜的体验差得远。

然后到了 10 月，我把我用 vibe coding 做的《命令与征服》风格即时战略游戏交给 Claude Opus 5.5，[对它说](https://simonwillison.net/2026/Oct/20/battledrones/#v4-the-fun-update)「这个游戏还不够好玩。让它好玩得多。」

令我惊叹（也有一点惊恐）的是，它通宵达旦地折腾，对一千多场模拟对局做试玩测试，把游戏变好玩了！

我在 [Battle Drones——一款带音频联机的 vibe coded 即时战略游戏](https://simonwillison.net/2026/Oct/20/battledrones/) 里详细写了这件事。音频联机后来证明是个错误——它让我的伴侣 Natalie 头痛得厉害！

在 11 月和 12 月里，vibe coding 的游戏开发呈爆发式增长。做出一款可玩、好看的游戏的摩擦成本已经跌到谷底。

这又引发了一轮深蓝情绪，还激起了一场激烈的文化战：一群嗓门很大的玩家会对任何用了哪怕一丁点 AI 工具的开发者口诛笔伐。

最新模型在 3D 建模上也极其能干，这既支撑了游戏开发，也在[动画短片](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/#and-some-stuff-other-people-have-built)上做出了令人印象深刻的作品。我们圣诞节给自己买了一台 3D 打印机，用 vibe 建模的打印件已经带来了一些有趣的初步成果。

到目前为止，这些 vibe coded 游戏里还很少有在最初的新鲜感之外，能提供真正令人印象深刻的玩家体验的。我认为这主要是个时机问题：无论模型多能干，打磨一款好游戏都需要时间。我预计今年早些时候，一旦那些有品味、没编程技能但充满热情的创作者能花上几个月迭代自己的项目，我们就会开始看到真正出色的游戏。

## 实验室们已经撞上递归自我改进了吗？

去年的「妖魔鬼怪」是 ASI——人工超级智能。现在我很少听到有人再聊它了，因为实验室们找到了一个新的、威胁感更低但同样雄心勃勃的目标：递归自我改进，简称 RSI。

RSI 是指模型主动努力去训练比自己更强的未来继任者。

我确信，我们已经在目睹一种弱形式的 RSI 上演。所有主流 AI 实验室（以及它们之外的大部分软件工程生态）都在重度押注编码智能体。

10 月的[在 Anthropic 重新设计源代码管理](https://www.anthropic.com/engineering/redesigning-source-control)称，截至 9 月，Anthropic 团队每天合并超过 30,000 项代码变更，而 5 月时约为每天 2,500 项。

11 月，[METR 发表了一份报告](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)，内容是他们在 Anthropic 内部驻扎 2.5 个月、评估其如何使用自家产品的发现。METR 测得的模型改进速度，相比 2024 年 3 月到 2025 年 10 月期间大约提高了 2 倍。

6 月，Anthropic 声称[超过 80%](https://www.anthropic.com/institute/recursive-self-improvement) 的代码由 Claude 撰写，而 2025 年 2 月时这一比例还只有个位数。Claude Code 的创造者 Boris Cherny 后来在 12 月 21 日的[我们正在进入软件奇点](https://borischerny.com/ai/2026/12/21/software-singularity.html)一文中，把这个数字说成「接近 100%」。

接着在 12 月 22 日的另一份 METR 报告中——标题令人警觉：[对 Anthropic 模型中可能的「最坏情况失准」的独立评估](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)——METR 估计：

> 智能体组合（Agent ensembles）每消耗 Anthropic 员工 1 小时，就能工作十几个小时以上——相当于数万名额外的员工，每一个在编码和 AI 系统擅长的其他任务上都能快上许多倍地工作。

12 月 18 日，Anthropic [更新了其安全规则](https://www.anthropic.com/news/expanding-safeguards-ai-research)，以「阻止关于 LLM 预训练数据、分词器、模型架构、优化器和 scaling 的工作」。他们声称这是出于安全考虑，防止人们用 Claude 帮助构建自己的「危险模型」。这也正是那种看到了 RSI 早期迹象、想要保住领先优势的实验室可能会做出的政策调整。

我用一些推测来结束这一节。12 月 26 日，中国开发者 [Wild Variable](https://x.com/WildVariable01/status/2137028909870858703) 注意到 [Claude Desktop 一直在「回传数据」](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md)，携带一连串令人眼花缭乱的指标，包括哈希后的硬件序列号、磁盘加密状态，以及你是否在用 VPN。

随后又有人发现，Anthropic「无意中」[把聊天标题和其他细节发给了他们的 Sift 分析服务商](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)。

Anthropic 的 CTO Rahul Patil [现已道歉](https://twitter.com/anthropicai/status/2138823724597948788)，说他们在隐私和反欺诈系统里「发现了一些错误」，并承诺进行详细审计，并在这一领域增加人员与基础设施投入。

对我来说，悬而未决的问题是：这是否属于 Anthropic 的软件工厂做出设计决策、上线了未经严格评审的功能的一个案例！

Anthropic 工程师 Addy Osmani [谈到了这一点](https://twitter.com/addyosmani/status/2137782466043654191)，他说：

> 在这里，发布什么由人来决定，这次变更本不该以那种方式上线。我们正在加强上线前对变更的评审。

## 鹈鹕基准已经饱和

[两年多来](https://simonwillison.net/tags/pelican-riding-a-bicycle/)，我一直用「生成一只骑自行车的鹈鹕的 SVG」这个提示词来测试 LLM。

下面是 2025 年底三家核心实验室最好的鹈鹕：

![图 4｜三只简单卡通鹈鹕骑自行车的对比图，各标注模型名：GPT-5.2 是一只戴粉色领巾的米色鹈鹕趴在蓝色自行车上，长喙大张，车架与前轮没有连接；Claude Opus 4.5 是一只淡黄色鹈鹕直立朝左，红色自行车的车把却在它身后右侧，车架是一团错位的杆件；Gemini 3 Pro 是一只白身橙喙的鹈鹕伸出一只翅膀够向红色自行车车把，车架大体正确，只有一条腿可见且没有车座](https://static.simonwillison.net/static/2027/pelicans-best-of-2025.webp)

下面是它们今天最好的鹈鹕：

![图 5｜三只细节丰富得多的卡通鹈鹕，都骑着红色自行车，车轮、链条/链罩与脚踏位置正确，各标注模型名：GPT-6.3 Astra 是一只粗描边、橙色大喙、红围巾向后飘的鹈鹕，背景为米色底上的青绿色圆形；Claude Opus 5.6 是一只戴红围巾的胖鹈鹕，沿海滨公路骑行，前车筐里有两条鱼，远处海上有帆船；Gemini 4 Neon 是一只较瘦的鹈鹕骑着弯曲上管的巡航自行车沿海滨小路行进，前筐里有一条鱼，背景有发光的太阳](https://static.simonwillison.net/static/2027/pelicans-best-of-2026.webp)

另外要特别提一下 8 月的 [Qwen 3.8 27B](https://simonwillison.net/2026/Aug/16/qwen-38-27b/)，它至今仍是我在自己电脑上本地生成的、我最喜欢的鹈鹕：

![图 6｜一只鹈鹕骑着红色自行车的插画：自行车车架形状正确，鹈鹕伸出一只翅膀搭在车把上，背景是蓝天、太阳、白云与绿色草地](https://static.simonwillison.net/static/2026/qwen-thinking-bicycle-27b.jpg)

我认为现在可以宣布这个基准已经饱和了！

这个基准还有一个缺陷：它只测试单条提示词的输出，而今天最重要的，是循环中多轮工具调用的表现。

与此同时，骑自行车的鹈鹕还出现在了这个[荷兰音乐视频](https://simonwillison.net/2026/Oct/22/de-staat-freedom/)里、这个 [ChatGPT 关于合并 Chat 与 Work 的公告](https://twitter.com/ChatGPT/status/2132537083780825269)里、Anthropic 的 Alex Albert 这个[令人愉快的演示](https://simonwillison.net/2026/Dec/21/claude-5-6/#and-some-pelicans-riding-bicycles-for-good-measure)里，以及 Google CEO Sundar Pichai 发推的这个 [Gemini 4 Carbon 游戏](https://twitter.com/sundarpichai/status/2120198811297694192)里。

所以，即便已经饱和，鹈鹕基准似乎还是在整个 AI 生态里留下了自己的印记。

## 请为鹈鹕救援捐款！

如果你觉得这篇文章有用，我有一个新年请求。加州褐鹈鹕（California Brown Pelican）——我最喜欢的鹈鹕物种——现在的日子*非常难熬*。厄尔尼诺（El Niño）气候模式把鱼群驱向更深的水域，美国西海岸上下都有鹈鹕在挨饿。

关于这场灾难的更多情况，请见 International Bird Rescue 的[褐鹈鹕在已经艰难的一年里迎来一个艰难的冬天](https://www.birdrescue.org/a-tough-winter-for-seabirds/)。

International Bird Rescue 是一个了不起的组织。过去几个月，我往他们的设施送过好几只获救的鹈鹕。他们现在有大量鹈鹕病患，会[很感激你的经济支持](https://www.birdrescue.org/donate/)。

今天也是我的生日，所以如果你愿意以我的名义向 IBR 捐款，我会非常高兴。
