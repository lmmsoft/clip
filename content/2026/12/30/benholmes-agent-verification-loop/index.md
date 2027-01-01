---
title: "Ben Holmes | 是时候修复你的编码智能体的验证闭环了"
date: 2026-12-30T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI 编程", "AI Agent", "验证工程", "代码评审", "测试", "工程效能"]
extra:
  source: https://x.com/bholmesdev/status/2138010573598032078
  hostname: x.com
  author: "Ben Holmes（@BHolmesDev）"
  original_title: "It's time to fix your agent's verification loop"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是 Warp（Warp Factories）工程师 Ben Holmes 的长文，直指 AI 编程提效之后的新瓶颈——**验证**：团队已经把编码本身自动化了，但评审智能体产出时不敢点「合并」，根因是对测试套件不信任。文章给出一套可直接落地的验证闭环改进方案，分三层：**精简**（修剪测试套件：删掉与实现紧密耦合、mock 失真、没人同意要测的测试；作者团队营销站从 340 个测试减到 122 个，CI 从 102 秒降到 17.5 秒，提速近 6 倍）；**快速**（开启 ESLint 缓存、CI 分片并行、把 ESLint 迁到 Rust 实现的 Oxlint/Biome；最大代码库 lint 从 1 分 14 秒降到 50 秒，冷缓存，缓存后 2 秒）；**健壮**（合并前后用 computer-use QA 智能体走查应用并开 revert PR；用 fast-check / Go fuzzing 做属性测试，把「坏状态」覆盖率从 80–90% 推向更高；用 TLA+ 模型检查竞态条件，作者在自己的同步服务上跑了 46,826 个状态，抓到丢失编辑与本地保存抹掉远端编辑的竞态；再往前是 Bend、Rattle 等带数学证明的语言）。对 AI 研发效能的直接价值在于：它把「智能体写的测试不可信」这一常见问题拆成了可操作的清单，并给出了各项改动的实测数字。需要注意：文中除 State of JS 2026 调查的 82% / 78% 外，其余数字（测试数量、CI 耗时、状态数等）均来自作者所在团队 Warp 的具体项目，属于自述，**未验证**，迁移到自己的代码库需要重新测量；文中多处介绍 Warp Factories、Factory Blueprint、Warp Learn 等作者自家产品，带有推广性质；Bend、Rattle、Blood 等语言与 TLA+ 的适用边界作者也明确说明尚早、且模型可能与生产代码脱节。

**出处：** X（Twitter）长文（Article），作者 Ben Holmes（[@BHolmesDev](https://x.com/BHolmesDev)，简介「The Whiteboard Guy and Factory Foreman @warpdotdev」，Warp 工程师），文章发布于 2026 年 12 月 29 日 20:33 UTC（香港时间 12 月 30 日 04:33），随推文配文（节选）「It's time to fix your coding agent's verification loop. Here's how to make your tests: Lean / Fast / Robust…」。全文含封面 1 张与正文图 1–8（图 1–4 为 TL;DR 与三个章节的信息图，图 5 为 Warp Factories 流程图界面截图，图 6–8 为「坏状态」覆盖示意图、属性检查加入后的示意图与状态去重示意图；图内文字为英文，本条目在说明里给出中文译述）；正文含 TypeScript 与 Bend 两段代码，原样保留。原文为英文，以下全文翻译为中文，保留原文全部段落、小标题、列表、链接与代码块。

原文链接：[It's time to fix your agent's verification loop](https://x.com/i/article/2138005409021763584) · [作者发布推文](https://x.com/bholmesdev/status/2138010573598032078)

![封面｜黑色背景的迷宫示意图：左侧区域标「agent」、右侧区域标「verification」，一条白色虚线箭头路径在迷宫中蜿蜒穿行，最终从右侧出口穿出](https://pbs.twimg.com/media/Hau5S7jWEAMv-k4.png)

验证（verification）是代码评审瓶颈最大的单一贡献因素。

这是我们团队几个月前得出的结论。我们已经有效地实现了编码自动化，但在另一头评审产出时……仅凭智能体给我们的信息，我们就是没法放心点下「合并」。

主要原因是我们对测试套件缺乏信任。测试覆盖了正确的区域吗？智能体在把它给我看之前，真的试过吗？除了单元测试、集成测试和 E2E 之外，还有*更好*的方式来测试智能体的产出吗？

如果你也在琢磨这些问题，那么是时候改进你的智能体验证闭环了。本文会讲三个你今天就能改进的方面，让你的测试变得**精简（lean）、快速（fast）、健壮（robust）**：

- **精简（Lean）：** 围绕真正值得验证的行为来设计测试，把测试套件裁剪到只保留最核心的部分，并移除不必要的噪音。

- **快速（Fast）：** 优化 linter 和测试运行器的性能，让智能体在对话的每一轮都能低成本地验证自己的工作。

- **健壮（Robust）：** 用测试应用运行规则的多种方法来填补剩余的覆盖空白：从 QA 智能体到属性测试（property checking），再到形式化验证方法。

## 摘要（TL;DR）

![图 1｜信息图（TL;DR）三栏：「1 Make it lean」列出 Remove brittle tests（✗ Tightly coupled to implementation / ✗ Testing the wrong thing / ✗ Purely tautological）与 Test critical flows（✓ Model the environment closely / ✓ Use real E2E libraries, not brittle mocks）；「2 Make it fast」列出 Upgrade legacy libraries（Jest → Vitest、ESLint → Oxlint、TypeScript v5 → v7）与 Speed up the toolchain（Parallelize and shard test runners / Use caching / Rewrite lint checks for faster libraries）；「3 Make it robust」列出 QA agent、Property tests（fast-check, Go fuzzing）与 Model checkers（TLA+, TLA-ts），右侧配有小图：浏览器 → Preview / Staging、符号方块、Initial state 状态树与「Rule violated」](https://pbs.twimg.com/media/Hau48rHWMAAQx2O.jpg)

要在代码评审这一步信任智能体，你需要在各个环节都加强验证：单元测试、集成测试、E2E、QA 测试，以及形式化验证方法。我们会在文中逐一深入讲解每个部分，这里先给出一份可以分享给团队的检查清单：

- **修剪测试套件花园里的「杂草」。** 智能体会模仿它看到的测试做法，所以要确保代码库里的测试值得被复制。用 [Matt Pocock 的 /tdd skill](https://www.aihero.dev/skills-tdd) 找出不良模式，并把测试精简到核心。对我们来说，这意味着删除那些与实现紧密耦合的测试，并用 Playwright 这类好的 E2E 测试工具覆盖定价、注册等关键漏斗。

- **加速 linter 和测试运行器。** 智能体在对话的每一轮都会跑测试，所以要确保它们快到不打断你的心流。对 Web 应用尤其如此：先把 Jest 这类旧库迁移到 Vitest 这类现代工具。lint 方面，如果 linter 支持就开启缓存（见 [eslint --cache](https://eslint.org/docs/latest/use/command-line-interface#caching)），并把规则卸载到更快的选项上，比如 Web 开发中的 [Oxlint](https://oxc.rs/docs/guide/usage/linter) 或 [Biome](https://biomejs.dev/)。最后，让一个智能体对你的 CI 时间做爬山优化（hillclimb），找到合适的并行度来提速。

- **搭一个 QA 智能体。** 当智能体能自己 QA 自己的工作时，你就更容易信任智能体提的 PR。配置一个能访问预发环境（staging）的 computer use 智能体，让它点过常见用户流程，在上线前测试新功能、回滚问题。[Warp Factories](https://www.warp.dev/factories) 在 [computer use](https://docs.warp.dev/factories/use-cases/computer-use-verification/) 和 [cloud sandboxing](https://docs.warp.dev/factories/environments/configuring-environments/) 方面提供了支持。

- **使用健壮的验证工具。** 标准测试只能覆盖到你能想到的边界情况。现在有些工具能在你发布之前考虑成千上万种场景。像 [fast-check](https://fast-check.dev/) 和 [Go fuzzing](https://go.dev/doc/security/fuzz/) 这样的属性测试方法是很好的起点；而对于关键任务的后端，[TLA+](https://learntla.com/) 这类模型检查器值得一探，用来发现竞态条件。

- **了解编程语言的前沿。** 出现了像 [Bend](https://bend-lang.com/) 和 [Rattle](https://github.com/anthropics/rattle) 这样能构建更快、经数学验证的代码的新编程语言。在我看来，现在就迁移到这些语言还为时过早，但接下来一年，我猜大规模的语言迁移会排在大多数团队「值得调研」清单的前列。

## 让它精简：把测试套件裁剪到核心

![图 2｜信息图「1 Make it lean」：「Remove brittle tests」✗ Tightly coupled to implementation、✗ Testing the wrong thing、✗ Purely tautological；「Test critical flows」✓ Model the environment closely、✓ Use real E2E libraries, not brittle mocks](https://pbs.twimg.com/media/Hau8slsWUAA8CjN.jpg)

智能体爱写测试。更准确地说，它们爱复制你代码库里已有的任何测试模式。

最好的情况是，智能体模仿最佳实践，确保每个 PR 都有良好的测试。最坏的情况是，你会看到一堆嘈杂的单元测试和不准确的 mock 环境，拖慢你的智能体，却并没有*真正*验证代码是否按预期工作。

我们团队确实深受这种蔓延之苦。在我们的营销站点上，过去几个月非开发者一直在用智能体上线改动；一次审计翻出了数百个测试文件，它们几乎没带来什么价值，却让对话的每一轮多出 2–3 分钟的检查时间。

这导致我们的设计师不再用智能体尝试新想法；迭代闭环实在太慢了。

于是，我们着手把测试闭环瘦身到核心。以下是我们需要修复的最常见失败模式，你在自己的全栈 Web 应用里可能也会遇到：

- **与实现紧密耦合的测试：** 这是最大的一类，测试深入到应用函数的内部，而不是测试外部行为。对我们的营销站点来说，这些测试通常断言页面渲染出与 React 组件承诺完全一致的 HTML 和 CSS，像一种用 CSS 正则和 HTML 渲染器拼起来的[快照测试](https://jestjs.io/docs/snapshot-testing)。这些测试当然非常脆弱，每次页面内容演进都要重写。我们决定把它们全部删掉。

- **与生产行为不一致的 mock：** 在没有指导、也没有预装合适库的情况下，模型会变得……很有创意。比如，营销团队想为「入门」邮件引导流程这类关键流程做端到端测试。项目当时还没搭好端到端测试，智能体没有去用 [Playwright](https://playwright.dev/)（流行的 Web 应用 E2E 测试库），而是决定用它手头有的库自创集成测试。结果成了一场尴尬的 mock 大杂烩：用 ChiliPiper 这类第三方库的全局 stub 去*模拟*渲染网页，却并没有真的渲染，与真实世界相去甚远。用 Playwright 重写之后，断言更准确，也更短。

- **测试了未经同意要测的范围：** 包括那些*本可以*有价值，但覆盖的领域不值得为之付出运行时间的测试。一个例子是我们的品牌 playground，一个内部工具，不需要生产页面那样的测试严格度。

修剪之后，我们营销站点的测试套件从 340 个测试减到 122 个，CI 时间从 102 秒降到 17.5 秒（接近 6 倍提速）。102 秒听起来可能不算久，但想想一个智能体在对话中会*反复*重跑测试套件来验证自己的工作。对我们设计团队来说，这决定了他们到底用不用智能体。

我们用 [Matt Pocock 的 /tdd skill](https://www.aihero.dev/skills-tdd) 找出了这几类问题，并把它加成了一个供智能体参考的 skill。不过除了 skill 之外，我们更期待的好处来自代码库*本身*展示出我们想让智能体模仿的做法。

如果你也发现智能体在写没必要的测试，看看它们是不是在复制你自己都不会模仿的模式；在它们扩散之前删掉。[Lauren Tan](https://x.com/poteto) 把这叫做「[园艺（gardening）](https://x.com/poteto/status/2090546476464451907?wN=YOOGIdqiXnQDG3o5fYM&s=20)」和「拔草」，我很喜欢这个比喻。

## 让它快速：加速静态检查

![图 3｜信息图「2 Make it fast」：「Upgrade legacy libraries」Jest → Vitest、ESLint → Oxlint、TypeScript v5 → v7；「Speed up the toolchain」Parallelize and shard test runners、Use caching、Rewrite lint checks for faster libraries](https://pbs.twimg.com/media/Hau8vHuWYAEu9ya.jpg)

把测试套件裁剪到核心之后，就该优化它的速度，让协作闭环进一步收紧。

这归结为调优运行这些测试的工具，而在 Web 开发里，低垂的果实多得惊人。只看 JS 库：根据今年的 State of JS 调查，[82% 的开发者仍依赖 ESLint](https://2026.stateofjs.com/en-US/other-tools)，[78% 仍在使用 Jest](https://2026.stateofjs.com/en-US/libraries/testing/)，而不是 [Vitest](https://vitest.dev/) 这类更高效的运行器。

在我们的营销站点上，老旧的 TypeScript、ESLint 和 Prettier 配置让每次 pnpm lint 要花 40–50 秒，在支撑 [Warp Factories](https://www.warp.dev/factories) 的全栈应用上甚至长达 100 秒。智能体每一轮都爱跑这些检查，所以能省几秒就值得省几秒。下面是我们给自家 Web 应用用的清单：

首先，**开启 [ESLint 缓存](https://eslint.org/docs/latest/use/command-line-interface#caching)。** 如果还没开，这是最简单的改进。在我们的仓库里开启缓存后，重复运行从一分钟以上降到 2 秒以内。

其次，**在 CI 里分片并并行化测试运行器。** 如果你用的是 GitHub Actions 这类云 runner，需要平衡 CPU 和内存成本才能跑得好；在 TypeScript 里并行单元测试，比在 iOS 应用上并行原生端到端测试容易得多。可以让一个智能体来找合适的平衡点，把目标设为「在合适的并行度下最小化 CI 时间」，然后让它给一份对比报告，选一个基线。

最后，**把标准检查交给 [Oxlint](https://oxc.rs/docs/guide/usage/linter.html) 或 [Biome](https://biomejs.dev/) 这类 Rust 实现的 linter。** ESLint 跑在 JavaScript 上，大部分运行开销来自这里。现代 Rust linter 快上几个数量级。Oxlint（现已过 1.0）是最接近 ESLint 的直接替代品，尤其是如果你已经用 [Vite](https://vite.dev/) 打包应用。Biome 也是值得注意的选项，一个工具覆盖 lint 和格式化。

话虽如此，两者都还没覆盖 100% 的 ESLint 插件生态，尤其是 React Compiler 规则、Tailwind CSS 或内部自定义插件。要用 Oxlint 的类型感知规则，还需要现代版本的 TypeScript。在我们的代码库上，最终采用了混合方案：大部分 lint 规则用 Oxlint，其余的用 ESLint。

这些改动让我们最大代码库的 lint 时间从冷缓存下的 1 分 14 秒降到 50 秒，减少了 33%。[React 编译器最近移植到 Rust](https://github.com/react/react/pull/36173) 看起来有望进一步缩短；那 50 秒里光是 ESLint 的 React Compiler 检查就占了 30 秒。再加上开启 ESLint 缓存后的 2 秒缓存运行，智能体的后续轮次时间会大幅缩短。

把裁剪过的测试套件和带缓存的 linter 结合起来，一轮 15–20 分钟的智能体迭代可以降到几分钟。

## 让它健壮：QA 智能体、属性测试与形式化验证

![图 4｜信息图「3 Make it robust」三栏：「QA agent」Pre-merge: Use computer-use tools in mock environments to verify the full-stack experience works / Post-merge: Run agents in a production-like staging environment with test credentials. Issues lead to revert PRs；「Property tests」（fast-check, Go fuzzing）Define rules that must hold for all cases / Let the property checker generate cases to find ones that break the rule；「Model checkers」（TLA+, TLA-ts）Model your application as a state machine / Define rules that the machine must follow / Let the model checker walk through every sequence of events to find cases that break，配图分别为浏览器→Preview/Staging、符号方块、Initial state 状态树与「Rule violated」](https://pbs.twimg.com/media/Hau8xElWAAADl5G.jpg)

好了，我们加速了测试套件，也确保了所有覆盖都是高质量的。现在回到关于「信任」的那场对话。

如果你只做到静态检查，大多数智能体 PR 都会带上一行这样的说明：

> **测试：** 运行 141 个测试，100% 通过。

这足以让你放心点「合并」吗？对大多数改动来说，大概不够。我们当时有这样一些问题：

- 这些测试穷尽了所有可能的场景吗？

- 前端改动的设计符合我们的预期吗？

- 如果出了问题，有人能发现吗？

要解决这些，你需要超越老旧的测试金字塔「单元 → 集成 → E2E」。这里讲几个思路：

- **自动化 QA**：让智能体在合并前后探索应用，发现端到端流程里的 bug

- **属性测试**：从测试边界情况转向定义支配应用行为的「规则」

- **形式化验证**：让错误的结果在数学上不可能发生（没错，真的）

## 用 computer-use QA 智能体走查应用

收紧覆盖的第一步，是给智能体一条验证自己工作的路。这意味着在本地或云端提供沙箱，并在沙箱里搭好可预测的环境，配上让智能体能像工程师一样走查的工具。

对一个全栈 Web 应用来说，这意味着：

- 搭一个不介意让智能体访问的预发数据库。

- 给智能体点击已构建应用的认证权限，并把智能体测试账号隔离起来以管理其可访问范围。

- 提供浏览器和 computer use 工具，让它在站点里走动、截图，最好还能录下端到端用户流程供人工评审。大多数现代智能体 harness 都内置了这一点，包括 [Warp Factories](https://www.warp.dev/factories)。

最棘手的部分是给智能体一个生产级的环境，让它能像 QA 测试员一样测试应用。我们需要考虑认证网关，mock 对 Slack、Linear 等外部服务的调用，甚至通过 Stripe 给智能体发测试额度，让它能对我们的智能体功能发请求。

理想情况下，智能体会在合并前于这个生产级环境里运行它提议的改动，并贴出实时录屏来证明工作正常。对我们来说，为*每个* PR 分支都搭一份预发部署的预览太贵了，所以我们采用混合方式：

- **合并前，让智能体搭一个 mock 环境**（类似本地开发用的），验证其工作，并把截图和录屏发到每个 PR 上。这意味着认证和智能体功能都是 mock 的。尽管如此，它仍能验证前端符合设计预期、业务逻辑完全可用。

- **合并后，对线上预发部署跑一个智能体**，端到端验证这次改动。对我们来说，这一步会用到真实登录，并用 Stripe 测试账号使用应用的智能体功能。如果发现任何阻塞性问题，该智能体可以在预发改动进入生产之前，开一个干净的 revert PR。

对营销站点这类更简单的场景，可以把所有这些验证都放到合并前。目标是确保智能体 a) 有办法尽可能接近真实用户行为地做 QA，b) 有问题时能在进入生产前回滚。

我们团队用自己的配置把这个流程建模成了一个 [Factory Blueprint](https://demo.warp.dev/factory/acme-engineering/blueprint)，这是一种[开源规范](https://github.com/warpdotdev/open-factory-spec)，用来定义智能体应遵循的步骤以及任务如何在云沙箱间委派。PR 合并后，我们触发一个能访问预发环境的「post merge live QA」智能体，并允许它在发现问题时开 revert PR：

![图 5｜Warp Factories 界面截图：流程图画布上有 merge-gate（4 runs）、被选中的 post-merge-live-qa（0 runs）、prod-feature-flag-wakeup（0 runs）与 End 等节点；右侧面板标题 post-merge-live-qa，说明「Wait for staging rollout, verify the merged warp-server changes in isolation, report outcomes, and route confirmed eligible failures to auto-revert.」，Worker 为 foreman，Transitions 3 条](https://pbs.twimg.com/media/Hau5A30W8AAelI0.jpg)

[这里有一个交互式 Factory Blueprints 演示](https://demo.warp.dev/factory/acme-engineering/blueprint)，想了解更多可以看看。

## 用属性测试补上 90% 到 99% 的测试缺口

到目前为止，我们探索的一切都是用离散流程来验证应用是否按预期工作：

- 写一个单元测试，断言 X 情况总是通过

- 写一个 E2E 测试，断言 X 用户流程总是可用

- 对 X 用户流程做 QA，尝试几条不同的分叉路径，看会不会冒出 bug

当我们这样验证时，我们在慢慢发现应用可能处于的「坏状态」，从而阻止这些状态发生。

![图 6｜示意图「Bad states to verify」：4×5 的方格用字母标出各类状态，右侧图例统计 S Static tests 7、Q QA 3、U User feedback 2、– Uncovered 8](https://pbs.twimg.com/media/Hau5Da9WwAAa2Vn.png)

经过足够多的重复，我们可能发现其中 80–90% 的「坏状态」并在代码里修复。这是迄今为止软件开发的技术前沿（SOTA）。

但既然智能体已经足够强，能写出我们要求的任何代码……有没有办法更接近 100%？

事实证明，工程师们早就有不少工具来填补测试覆盖缺口——只是它们太贵或太复杂，大多数团队想都没想过。

其中最简单的是**属性测试（property testing）**，特别是使用 JavaScript 的 [fast-check](https://fast-check.dev/) 或 [Golang 的 fuzzing](https://go.dev/doc/security/fuzz/) 这类采样库。属性测试让你定义支配应用运行的「属性」或「规则」，一个属性必须对任何给定输入*始终*成立。

举个例子，一条可能支配 Markdown 编辑器行为的属性：

*序列化器应始终能把 Markdown -> HTML -> Markdown 转换而不丢数据。*

你可以手写数千个场景和边界情况来验证它是否成立。但无论对你还是对（至少今天的）智能体来说，手工穷尽都很难。你得考虑 Markdown 语法符号的每一种可能组合，支持越多符号，组合数就越指数级爆炸。

这就是 [fast-check](https://fast-check.dev/) 这类采样库的用武之地。它让你先定义像上面这样的规则，再交给它一本包含所有可能取值的「字典」去尝试「打破」这条规则。在我们的例子里，就是一组要尝试的 Markdown 语法符号、要考虑的特殊字符，以及要测试的文档总数。可以把它想成一个高级的单元测试生成器，能程序化地扫过成千上万种可能。随着检查运行，它会把宽泛的样本集收窄为违反规则的子集。

这个例子断言任何 Markdown 文档都能经受一次序列化往返，用多种格式标记和特殊字符采样 5000 份文档：

```typescript
import fc from "fast-check";
import { describe, it } from "vitest";

const literal = fc.string({
  unit: fc.constantFrom("a", "b", " ", "é", "📝", "*", "_", "~", "`", "[", "]", "(", ")", "#", "!"),
  minLength: 1,
  maxLength: 40,
});

describe("Markdown serialization properties", () => {
  it("preserves literal punctuation as text across a round trip", () => {
    fc.assert(
      fc.property(
        literal.map((v) => v.trim()).filter(Boolean),
        (value) => {
          expectInlineRoundTrip([text(value)]);
        },
      ),
      { numRuns: 5_000 },
    );
  });
});
```

拿它去跑[我做的一个真实的 Markdown 编辑器 Hubble.md](https://github.com/bholmesdev/hubble.md) 时，立刻发现了 8 个边界情况，其中一个简单得有点骗人：保存一个段落开头只有一个 # 字符的文件。

当然，fuzz 检查器的好坏取决于你定义的规则、字典的广度以及你测试的样本数量。但它们是一种无价且廉价的工具，可以对后端服务和像我们这样的离散函数做压力测试。这也是为什么 Golang 这类后端语言内置了这类工具；[Go fuzzing](https://go.dev/doc/security/fuzz/) 是我们安全团队的常备武器。

## 用 TLA+ 做竞态条件的模型检查

有了属性检查之后，我们的测试覆盖图应该能多揭开不少状态：

![图 7｜同一张「Bad states to verify」示意图，加入 P Property checks 7：原先 8 个 Uncovered 格子被填成 P，Uncovered 降为 1，图例为 S Static tests 7、Q QA 3、U User feedback 2、P Property checks 7、– Uncovered 1](https://pbs.twimg.com/media/Hau5Fn-XkAAoA25.png)

不过，仍然有一块「最后一公里」的逻辑缺口，成千上万个样本也抓不到。在关键任务系统上，通过了 10,000 个生成的用例，你可能还是会睡不着，担心生产事故就藏在第 10,001 个样本里。

这就是为什么 [AWS S3](https://www.amazon.science/publications/using-lightweight-formal-methods-to-validate-a-key-value-storage-node-in-amazon-s3) 这类基础系统会依赖**形式化验证（formal verification）**：一种从数学上证明某条规则对*每一个*可达状态都成立的方法，而不是依赖随机采样。

最经实战检验的做法之一是使用 [TLA+](https://lamport.azurewebsites.net/tla/tla.html) 这类工具做**模型检查（model checking）**。这个工具聚焦于事件序列，非常适合测试后端系统里的竞态条件。

和属性测试类似，模型检查让你定义支配应用的规则（在 TLA+ 里叫**不变量 invariants**），并用一个叫 TLC 的模型检查器找出违反这些规则的情况。但为了确保模型检查器能测试*每一种*情况，而不是任意抽样，我们需要引入一个新概念：**模型（model）**。

可以把模型想成状态机，配上一组可以从一个状态移动到下一个状态的**动作（actions）**。模型检查器会在给定边界内测试这些动作的所有可能序列，并检查应用的每个状态是否符合预期。

举个例子，假设给我们前面的 Markdown 编辑器加一个云同步服务，让笔记在多台设备间保持同步。每台设备可以在离线时本地编辑文件，重新联网后再把改动同步到中央服务器。

当两台设备编辑同一个文件时，有一条我们希望同步引擎始终遵守的不变量：

*同步一条笔记绝不应静默覆盖另一台设备上未被看到的编辑。用冲突文件保留两个版本。*

我们可以建模几个动作来测试它，其中 (client) 是发起动作的设备：

- Edit(client) - 在本地修改文件

- SyncRead(client) - 从服务器拉取最新改动

- SyncWrite(client) - 把更新后的状态推回服务器

还有几个这些动作可能影响到的应用状态：

- server { content, version } - 某条笔记在服务器上的状态

- local(client) { content, version, isDirty } - 某条笔记在客户端上的状态

- conflicts - 被记录的冲突版本集合

如果我们试着用 fast-check 这类属性检查器来验证，可以随机发出 Edit、SyncRead、SyncWrite 调用序列，检查结果状态看哪里会出错。但要试遍所有可能场景，需要生成多少随机样本？100 个？1000 个？100 万个？可以估算，但大概会比实际需要多出*很多*。

更好的思路是：把这些状态看成一张可以探索所有可能场景的「图」，而不是随机序列。在探索过程中记录应用所处的状态，借此对相似结果去重，并决定下一步测什么。

![图 8｜状态去重示意图：上排「Client A edits」→「Client B edits」与「Client B edits」→「Client A edits」两条路径汇入蓝色方块「A and B both have edits」，下方箭头指向「Explore once from here」；图注「A set of sequences that both land on the same state. When this happens, we can dedupe and continue exploring from that point.」](https://pbs.twimg.com/media/Hau5LAvXIAAnx5z.png)

这大幅缩小了问题空间，让穷尽每个场景而无需猜测成为可能。

像 TLA+ 这样的模型检查器会根据你指定的状态和动作自动生成并探索这张图。话虽如此，它只会穷尽你所设「边界」内的所有场景。我们可能为同步引擎设这样的边界：

- 我们想测试至少 **3 个客户端**同时连接并同步改动

- 我们要考虑不同的时序场景：一个客户端可能在另一个客户端完成一次「编辑 + 同步」周期之前，循环 **2 次**

你可以根据预期负载提高客户端数和循环数。但实践中，小范围就足以抓住生产故障。这遵循 AWS 等团队实践的「[小范围假设（small scope hypothesis）](https://protocols-made-fun.com/small-scope.html)」：几乎任何并发 bug 在 2–3 个客户端同时交互时就会暴露。

拿 TLA+ 模型去跑[我一直在做的一个真实同步服务](https://github.com/bholmesdev/hubble.md/pull/402)，我发现了几个应用在没有生成冲突文件的情况下错误丢失编辑的例子。它还抓到了一个竞态条件：一次本地保存可能悄悄抹掉远端的编辑，用户毫不知情。TLC 探索了 46,826 个状态才得出结论；否则我需要 46,826 个对应的单元测试，或者几十万次属性检查运行，才能得到同样的结论。

在马上采用 TLA+ 之前，有些缺点值得记住：

- **模型可能与生产代码脱节：** 像 TLA+ 这样的传统检查器使用自己的规约语言（.tla 文件跑在 Java 检查器上），与应用分离。这有点像检查应用的「蓝图」而不是底层代码，后端演进时你需要让两者保持同步。较新的项目如 [TLA-ts](https://www.tla-ts.com/) 开始为 Web 项目弥合这个差距，把应用代码直接转译成 TLA+。

- **检查器只守护你定义的规则：** 和 fast-check 一样，模型检查器的好坏取决于你想出的规则。不过，为系统*应该*如何行为定义高层规则，远比手工设想成千上万条失败序列容易。

## 经数学验证的代码

当你在应用里加上属性测试、为关键后端系统加上模型检查之后，测试覆盖应该已经绰绰有余了。

不过，你可能会想：如果把这件事推到自然结论——尽可能彻底地验证*一切*，让代码就是……不可能出错——编程的未来会是什么样？这就是 [Bend](https://github.com/bendlang/bend) 和 [Rattle](https://github.com/anthropics/rattle) 这类新编程语言的用武之地。

Bend 是一种新的编程语言，能以数学确定性验证一个函数对任何给定输入都按预期工作。和 TLA+ 类似，它用规则（在 Bend 里叫「定律 laws」）来理解什么必须成立，并考虑每一种可能场景来断言应用是健全的。

但与 TLA+ 不同的是，它不局限于对事件序列建模；它可以对你写的*任何*一行代码建模。Bend 用数学证明来实现这一点，把 [Lean](https://lean-lang.org/) 这类数学定理证明器所用的证明检查方法带到了整个软件程序的验证上。

实践中，Bend 让你用 .bend 文件写实现，并配有编译器把代码桥接到 JavaScript 这类常见应用语言。在这份代码旁边，你可以定义它应遵循的「定律」，用 law 块声明必须对所有输入成立的属性。

我得承认，*写*这些证明相当棘手，而且使用一种新的编程语法对人类的理解也没什么帮助。下面是一个智能体为我写的 LAWS.bend 示例文件，用来验证一个在文件系统里移动文件时更新 Markdown 文档反向链接的工具。这条定律断言路径*始终*会被正确更新，无论输入是什么：

```
import Base
import ./paths.bend as Paths

law source_move:
  for +oldSource: Paths.Path
  for +oldLink: Paths.Link
  for +newSource: Paths.Path
  {Paths.resolve(newSource, Paths.rebase(newSource, Paths.resolve(oldSource, oldLink))) == Paths.resolve(oldSource, oldLink) : Paths.Path}
```

迁移到这样抽象的系统需要我们对智能体有极大的信任。不过，只要基础设施到位（QA 测试、补充的测试覆盖、原始模型智能），我们也许能让智能体替我们写这些证明，并相信它们是可靠的。这样「定律」就成了最后一块需要人类判断的地方，其余代码都交给机器。

还有几种语言在把这个想法往前推，比如 Anthropic 的编程语言 [Rattle](https://github.com/anthropics/rattle)。这种语言在性能上比 Rust 更进一步，同时用自己的证明助手 AnTT 配合数学证明来验证正确性。还有 OpenCode 团队的语言 [Blood](https://blood-lang.org/)，承诺了类似的收益。我预计 2027 年会很有意思：全新的工具和大规模语言迁移都会变得触手可及。

## 从最低垂的果实开始

希望这篇文章让你对今天就能如何改进验证闭环有了想法——从最简单的改进到最复杂的都有。

我建议从最低垂的果实开始：跑一遍 [/tdd](https://www.aihero.dev/skills-tdd)，删掉一些糟糕的单元测试，把 linter 升级到更新的工具，试一个属性测试看看它能挖出哪些边界情况。然后，再试一些更深入的测试流程，比如用 QA 智能体点一点你的应用，以及对特别关键的系统做 TLA+ 这类模型检查。

如果你想深入了解 fast-check、TLA+ 和 Bend，我在 YouTube 上录了一整套[形式化验证教程](https://www.youtube.com/watch?v=V549brOY5ow)。如果你想自动化这些测试流程——特别是强制执行测试实践和搭建 QA 智能体——也可以看看 [Warp Factories](https://www.warp.dev/factories)（以及我们的实操课程 [Warp Learn](https://www.warp.dev/learn)）。
