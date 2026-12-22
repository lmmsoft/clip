---
title: "我们正在进入软件奇点"
date: 2026-12-22T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI Coding", "Claude Code", "AI Agent", "软件工程"]
extra:
  source: https://borischerny.com/ai/2026/12/21/software-singularity.html
  hostname: borischerny.com
  author: Boris Cherny
  original_title: "We are entering the software singularity"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 作者是 Claude Code 的创造者，本文从编程语言抽象层级的演进出发，讨论「摩擦 / 交易成本」如何随机器码 → 高级语言 → Prompting AI 两次下降一个数量级，并给出 Anthropic 内部的一线观察：Claude 编写并合入代码的比例、单个工程师产出相当于过去 10–100 人、缺陷与交付时间的变化、团队从六个月路线图转为围绕流程迭代，以及「软件奇点」即软件构建速度快于规划速度这一定义。这些数据与结论只代表作者所在组织及其访谈对象的经验，迁移到其他团队时需要重新测量；文中提到的内部比例、产出倍数和事故复盘均来自作者转述的公开或官方材料，本文未逐项核验。

**出处：** Boris Cherny 个人博客（borischerny.com），作者 Boris Cherny，2026 年 12 月 21 日；正文图 1–5，图中文字为英文，另有封面图（即图 1）。原文为英文，以下按原文完整翻译，保留全部章节、链接与图注。

原文链接：[We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html)

![封面｜用字符数表达程序宇宙随时间变化的图表](https://borischerny.com/assets/images/2026-12-21-software-singularity/dots.png)

1948 年，软件时代开始了。从机器码起步，我们开始通过把虚拟指令载入计算机内存来编程，而不再像此前几十年那样使用物理打孔卡和开关。随后我们创造了第一批高级语言。在接下来的几十年里，这些语言的复杂程度不断提升：从 COBOL，到 Prolog，再到 Python、Haskell、Java 以及其间每一个语言家族。现在，我们编写提示词，由模型据此生成源代码。

如果我们按语言来[为程序的宇宙绘图](https://claude.ai/code/cshk_01VZTty4Yxz4ZChr33PmboDWT8MSEt2pkYuJSayKAV7jby)，就可以比较在不同时代表示同一个给定的程序需要写多少代码。横轴代表该语言被引入的年份。

![图 1｜用字符数表达程序宇宙随时间变化的图表](https://borischerny.com/assets/images/2026-12-21-software-singularity/dots.png)

这是对我所说的*摩擦*（friction）的一个不完美代理指标，经济学家或许会称之为*交易成本*（transaction cost）：即一个人的意图与机器执行它之间的开销。从这个视角来看，编程存在三个截然不同的时代：

1. 机器码与汇编（1948–1957）
2. 高级语言（1957–2024）
3. 提示 AI（2024 至今）

高级语言比计算机硬件的 0 和 1 更接近英语。与汇编相比，让一个程序从意愿变为现实所需的摩擦下降了一个数量级：不仅构建可用软件所需的击键更少，所需的专业教育和领域知识也更少。通过把一部分困难的工作交给编译器，程序员的效率变得更高。与此同时，更高的抽象层级让这个领域向更多人敞开。这增加了对程序员的需求，也让全球软件的体量膨胀，进而让我们更容易把软件作为更广泛问题的解决方案。在将近一个世纪的时间里，软件从一门聚焦政府与研究的细分技术，成长为支撑现代生活大部分领域的力量——从交通、金融、医疗，到商业与娱乐。然而，绝大多数本可以用软件解决的问题并没有被解决，因为世界上仍然只有相对少量的程序员。很多时候，成本就是太高，高到不值得去做。

![图 2｜世界上有多少人会编程，以及随时间变化的演化，以行星的形式可视化](https://borischerny.com/assets/images/2026-12-21-software-singularity/planets.png)

几年前，随着 LLM 变得足够强大，让我们可以通过提示词来创建程序、而不再手工编写源代码，摩擦*再次*下降，又降了一个数量级。摩擦仍在继续下降：今天写一个程序所需的提示比一年前更少。模型能够独立完成的任务长度（以熟练人类所需的时间衡量），在 2025 年 3 月[约为五十分钟](https://arxiv.org/html/2503.14499v1)，如今已[大约是三四十小时](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)，在实际使用中往往还要长得多。我们从硬件，走到机器码，走到高级语言，走到 Agent，再走到[管理 Agent 的 Agent](https://code.claude.com/docs/en/claude-projects)。

模型越来越擅长写代码，因此它们正在编写整个行业中越来越高比例的代码。2025 年 2 月 Claude Code 发布时，在 Anthropic 合入的代码中 Claude 编写的只占较低的个位数百分比。十五个月后，这一比例超过了 80%。如今已接近 [100%](https://www.youtube.com/watch?v=Ghu6Od2nCuA)，而我已经有一年多没有亲手写过一行代码了。在 Google，AI 编写的新代码占比在约一年半内[增长了两倍，达到四分之三](https://www.semafor.com/article/04/24/2026/google-ceo-says-75-of-companys-new-code-is-ai-generated)。由 LLM 编写更多代码已在[整个](https://techcrunch.com/2026/02/12/spotify-says-its-best-developers-havent-written-a-line-of-code-since-december-thanks-to-ai/)[行业](https://cointelegraph.com/news/over-95-of-coinbases-code-is-now-written-with-ai)中[变得](https://www.fool.com/earnings/call-transcripts/2026/05/05/shopify-shop-q1-2026-earnings-transcript/)[越来越](https://techcrunch.com/2026/05/08/airbnb-says-ai-now-writes-60-of-its-new-code/)[普遍](https://www.carscoops.com/2026/04/gm-ai-autonomy-code/)。

随着写代码的摩擦降低，软件开发的节奏也随之加快。在 Anthropic，一名产品工程师的产出相当于几年前 [10–100](https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/anthropicpbc-sx1ax1.htm#:~:text=the%20preceding%20quarter.-,Operating,-,Efficiency) 名工程师的产出，而产出增长的速度本身也在加快（这里说的不是[模型研究](https://www.anthropic.com/institute/recursive-self-improvement)的加速，而是我们为自己和客户构建产品的开发节奏）。而且，即便我们产出了更多代码，交付出去的缺陷却[大幅减少](https://claude.dev/blog/solving-code-review-at-anthropic/)，可靠性和性能也因此得到改善。在过去一年里，我们中的许多人已经不再手工编写、调试和优化代码；我们也越来越多地把引导代码进入生产的过程自动化了。Claude Code 是用 Claude 写出来的，我们发布代码到生产的工具链也是如此。

走到这一步并不是一条直线。今年三月，我发布了一个[让 Claude 变得健忘](https://www.anthropic.com/engineering/april-23-postmortem)长达两周的 bug，这个改动通过了我们所有的人工和自动化检查。事后我们在代码全部可见的情况下重放了这次评审，Opus 4.6 仍然没有发现它，而十周后发布的 Opus 4.7 发现了它。在从高级语言走向提示词的路上，我经历过许多类似的错误；每一次失败都成为我检查、迭代并自动化解决方案的测试用例，以免它再次发生。

![图 3｜先是语言，然后是印刷术，然后是软件，然后是 AI](https://borischerny.com/assets/images/2026-12-21-software-singularity/leverage.png)

产品开发的加速，部分来自反复识别并消除以下环节中的瓶颈：[设计](https://claude.com/product/design)、[编码](https://claude.com/product/claude-code)、[权限提示](https://claude.com/resources/articles/auto-mode-default-in-claude-code)、[代码评审](https://claude.com/product/code-review)、[合并代码](https://code.claude.com/docs/en/approvals)、[安全审查](https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code)以及其他流程。因为我们的基础设施是用代码表达的，模型获得了双重杠杆：它既编写代码，又通过更好的基础设施让把代码交付给用户变得更快、更便宜。这种提速在很大程度上也是文化层面的：在 Anthropic，个人被赋权去尝试新想法，去提出并拥有大型产品领域和业务线，并且能在几乎没有不必要的繁文缛节和官僚流程的情况下开展工作。因此，单个人负责的工作范围正在迅速扩大：经常出现一两名工程师就拥有一款以前需要几十甚至几百名工程师才能完成的产品和功能。非常小的团队——有时只有一两个人——正在构建新的[编程语言](https://github.com/anthropics/rattle)、[浏览器](https://github.com/senko/swb)和[操作系统](https://omarchy.org/)（这些是作为一个行业，我们构建过的最复杂的软件类型之一）。在越来越多的领域里，我们必须不断寻找更难的问题交给模型。

随着构建软件的摩擦减小，完成工作所需的时间正在坍缩。过去，我做过的软件项目以周、月甚至年为单位衡量。大型新产品、重大的基础设施迁移和新系统——这些有时需要成百上千名工程师花上多年才能完成。如今，一个项目需要这么长时间已经极为罕见。以前成百上千名工程师要花几年的事情，现在少数几名工程师几个月就能完成（参见 [API 迁移到 Rust](https://www.anthropic.com/research/migrating-api-to-rust) 的案例）。从想法到生产的距离持续缩短。我在自己的工作中、同事的工作中看到了这一点，也在与朋友、[客户](https://www.salesforce.com/news/stories/how-engineering-became-agentic/)和 [CTO](https://claude.com/office-hours) 的交流中听到了这一点。

当然仍有例外：一些大型基础设施项目依然需要耗时数月才能完成；影响大量用户、或需要跨许多团队协调的重大产品变更，仍可能耗费很长时间。大多数情况下，拖慢进度的是与非工程职能、其他团队和组织之间的协调，或者公司自身的流程。在某些情况下，仍然需要投入大量人力来引导模型产出正确的代码、一致的系统以及可用的产品——这是我仍然感到困难的地方，我预计更先进的模型很快会改善这一点。

![图 4｜正在接近事件视界](https://borischerny.com/assets/images/2026-12-21-software-singularity/inside.png)

越来越难看清前方了。我刚开始组建 Claude Code 团队时，我们会制定六个月的路线图来规划产品的发展方向。我们的第一份路线图花了 4–6 个月才完成；下一份用了 2–3 个月；再下一份用了一个月；此后我们放弃了长期路线图，转而专注于改进我们迭代和决定接下来做什么的*流程*。作为团队，我们设定一个目标，就共同的方法达成一致，然后让个人和子团队自行决定如何实现它。我越来越发现，构建软件所需的大部分工作不再是编码；相反，它是*阐明*应该构建什么：产品问题、高层系统设计、验证假设的流程。一旦我们能清楚地陈述这些，我们就把执行交给 Claude 去构建，同时自己构思下一个大想法。

我常常问自己，未来的软件会是什么样子。想象一下向 1950 年的一位程序员解释 Chromium，或者向 1970 年代的一位游戏开发者解释《侠盗猎车手》——因为当时抽象层级还没有积累到足够高，也因为创造软件是一个缓慢而乏味的过程，所以很难想象这样的大规模应用，更不用说市场会对更多的互联网应用和家用电子游戏产生需求。我也常常想到向我的祖父——一位 60、70 年代的程序员——解释提示词如今如何让非工程师也能在眨眼之间写出他们想要的软件。随着我们沿抽象阶梯向上走，我们有了一种新的更高级的语言来表达代码，而它恰好就是英语（或者日语、西班牙语……）！这两个想法在几十年前听起来一定都不可能。十年之后，会有什么东西对今天的我们来说听起来不可能？

作为程序员，很容易陷入日复一日的琐事，但退后一步看，过去几年代表了一次相变。一个小团队能完成一个数量级更多的工作，速度快一个数量级，去攻克过去如果你的团队太小、或者没有合适的教育或经验就无法触及的最难的软件项目。越来越难看清前方，是因为等到我们能想象出某样东西时，我们就能直接把它构建出来。每天，感觉限制不再是代码——而是我自己想象下一步的能力。

我们正在进入软件奇点：软件构建的速度开始快于规划的速度的那个点。它比 [Good](https://gwern.net/doc/ai/1966-good.pdf)、[Vinge](https://edoras.sdsu.edu/~vinge/misc/singularity.html)、[Kurzweil](https://www.thekurzweillibrary.com/images/SingularityisNear_Chapter1.pdf) 和 [Hanson](https://spectrum.ieee.org/economics-of-the-singularity) 所说的奇点是一个更窄的概念。它不要求机器比我们更聪明，只要求机器能把一个想法变成可运行的软件，其速度快于我们决定下一步做什么。而或许，它是正在形成的通用奇点的第一个迹象。

接下来会发生什么？这取决于我们所有人。

![图 5｜原文收尾图](https://borischerny.com/assets/images/2026-12-21-software-singularity/closing-4-prompt.png)
