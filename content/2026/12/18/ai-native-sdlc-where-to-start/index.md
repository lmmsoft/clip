---
title: "通往 AI 原生 SDLC 的路径：从哪里开始、如何开始"
date: 2026-12-18T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "AI 原生 SDLC", "代码评审", "工程效能"]
extra:
  source: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
  hostname: claude.com
  author: Louis Claxton、Reshmi Krishna、Bernard Park
  original_title: "The path to an AI-native SDLC: where and how to start"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 本文是 Anthropic 针对「AI 原生软件开发生命周期（SDLC）」给出的落地路线图：先列出开始前必须满足的五项前提，再用三步走——对齐整体目标、找到最长等待的瓶颈、修复这一个瓶颈——把一个团队真实发生的变更跑完整条流程。文中涉及 Claude Code 的团队使用习惯、代码评审与审批门禁、验证循环、影子模式、评测集和风险分级，都是 AI 研发效能建设中的通用抓手；其中的组织数字（如 Stripe 的 1,370 名工程师、内部沙箱降低 84% 权限提示、Claude Code 团队 PR 合并翻倍且回滚占比下降超过 40% 等）来自 Anthropic 自身或客户案例，换到其他组织时需要重新建立基线测量。

**出处：** Claude（Anthropic）文章，作者 Louis Claxton（Anthropic 前置部署工程师）、Reshmi Krishna（Anthropic 应用 AI 负责人）、Bernard Park（Anthropic 技术团队成员），2026 年 12 月 17 日发布。本文为全文中文翻译，覆盖原文全部章节、段落、表格、清单与常见问题；含封面与图 1–8，图片均引用原文托管地址，图内文字保留英文。

原文链接：[The path to an AI-native SDLC: where and how to start](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)

![封面｜通往 AI 原生 SDLC 的路径：从哪里开始、如何开始](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start/opengraph-image/og)

Claude.com 上最受欢迎的文章——[AI 原生 SDLC 手册](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)——为「当每个阶段（计划、设计、构建、测试、部署、维护）都由 AI 充分赋能时，企业软件开发生命周期是什么样子」给出了全面而务实的蓝图。它的目标是确保某个阶段的加速不会被另一个阶段卡住。

![图 1｜工作流经 SDLC 六个阶段的动画示意。在「构建」阶段，代码几分钟就能写完；随后在「部署」阶段要等上数天，被评审队列、变更委员会和发布窗口拖住](https://assets.claude.com/e06aa338c47e34675821feb136bfa08c9494c038.gif)

***只加速一个阶段是不够的。** AI 辅助编程让更多工作流动起来，但这些工作会堵在代码评审和发布证据上。*

这篇文章基于[我们在 Anthropic 的实践](https://claude.dev/blog/solving-code-review-at-anthropic/)（Anthropic 的节奏很快），也基于我们在大型受监管企业开展雄心勃勃转型过程中的经验。在每一个步骤中，治理和可审计性都是不可或缺的组成部分。

文章发布以来，有两件事促使我们进一步扩展这套指南：

1. 我们与更多团队合作，它们在成熟度、技术债、预算和组织结构上各不相同。
1. 我们推出了 [Claude Ship](https://claude.com/product/claude-ship)，并对 [Claude Security](https://claude.com/product/claude-security) 做了重大更新，为团队提供了更多选项，可以简化从构建到维护的流程。

原始文章和免费的 [Claude Academy 课程](https://academy.claude.com/courses/ai-native-sdlc-playbook)仍然是理解最终状态的最佳去处——本文则会更深入地回答我们最常从技术负责人和业务负责人那里听到的问题：「我们该如何开始？」

我们会介绍这场演进的先决条件，以及三个步骤：它们帮助你确定从哪里开始，从而展示有意义的进展（并在此基础上继续推进）。

![图 2｜从首次使用 Claude Code 到 AI 原生 SDLC 的三步路径。开始之前：把它变成团队习惯。第一步：就目标达成一致。第二步：找到瓶颈。第三步：修复你选定的瓶颈。第一个变更上线之后，清除一个瓶颈，再寻找下一个](https://assets.claude.com/b4b0f7cccf71c3fe4de56d7b8e7e831746480565.png)

你不必一次改变所有东西。找到工作等待时间最长的阶段，用一个团队把它修好，然后再转向下一个。让我们从先决条件开始。

## 开始之前：先决条件

当以下陈述对至少一个团队成立时，你就可以进入第一步了：

**1. 该团队每周都在真实工作中使用 Claude Code。** **换句话说，构建阶段最先开始。** 如果你是首次推广 Claude Code，先把安装配置做得足够简单。[Stripe 向 1,370 名工程师部署了 Claude Code](https://claude.com/customers/stripe)，采用零配置方案，在每位开发者的机器上开箱即用。

**2. 智能体能够读取并检查你的代码库和工单系统。** 先从一个能让 Claude 更容易带着完整上下文行动的仓库开始。例如，它有一份经过修正并已合并的仓库地图，以及一份简短的共享 `CLAUDE.md`。确保你能追踪那里的所有会话，这样你就能产出一套评测集，供后续迭代使用。Claude 还应当能够连接到你的编码团队所使用的工具，无论是内部工具还是第三方插件。

你还需要检查各项功能在你的技术栈中如何工作。例如，[代码评审（Code Review）](https://claude.com/resources/articles/code-review-is-now-generally-available)是 [Claude Ship](https://claude.com/product/claude-ship) 的一部分，后者需要 GitHub 仓库以及 Claude Team 或 Enterprise 方案。Claude Ship 不适用于零数据保留（Zero Data Retention）、HIPAA 配置或客户自管加密密钥。弄清你的团队是直接使用 Claude 还是通过云厂商使用。确定哪些内容必须留在你的网络内部。有些功能[取决于所使用的提供商](https://code.claude.com/docs/en/feature-availability)，所以要在选择工具之前先决定这一点。

![图 3｜Claude Ship 动画示意。代码评审在 PR 上发现问题，PR Steward（beta）推送修复，Claude Approvals（beta）按团队策略审批，直到 PR 可以合并](https://assets.claude.com/661fd2a607b0192047ecec819716174113fd5443.gif)

**3. Claude Code 会话**[**将遥测数据导出**](https://code.claude.com/docs/en/monitoring-usage)**到你已经在监控的系统中。** 你可以看到每个团队的使用量、成本和工具失败情况。这些数据帮助你识别瓶颈、论证业务价值，并快速发现技术问题。

**4. 在赋予智能体更多自主权之前，先限制它们能触达的范围**。Claude Code 的沙箱会限制 shell 命令可以写入的位置以及可以访问的站点。在我们的内部使用中，沙箱[将权限提示减少了 84%](https://www.anthropic.com/engineering/how-we-contain-claude)。Anthropic 的工程师在远程虚拟机（VM）上编码，智能体[只能访问一份经批准的地址清单](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)。[企业级编码智能体安全指南](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents)提供了详细的最佳实践指导。

**5. 你已经在技术上为成功做好了准备。** 测试和构建可以用一条命令运行，这样 Claude 就能检查自己的工作。如果你在手动重复某项代码检查，把它做成一个[验证技能（verification skill）](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills)。Claude 至少能通过你们团队设计的工具（例如一个 [MCP 服务器](https://code.claude.com/docs/en/mcp)）查询一个内部系统。这让 Claude 获得关于你的技术栈、公司和业务领域的内部知识。

**6. 有一位直接负责人**（DRI）或一个明确的团队对推广负责，并且有一位高层领导同意担任整个计划的倡导者。

## 第一步：就你的整体目标达成一致

工程、安全、产品和发布必须对齐到相同的目标和期望结果，否则各团队可能会各自为政、相互掣肘。虽然你也可以设定各阶段的具体目标，但整体目标有助于聚焦努力方向和范围。

### 设定可衡量的目标

为速度选一个数字，为质量选一个数字。前者用来识别瓶颈，后者用来确保额外的速度不是靠牺牲最终产出的完整性换来的。

**示例**

> **一个有效设定目标的示例｜在未来 30 天内，从工单到部署的中位天数将从 20 天降至 15 天，且回归率（被回滚的 PR 数除以合并的 PR 总数）不上升。**

Claude Code 团队的目标是让[大多数 PR 在最多一个人参与的情况下合并](https://claude.dev/blog/solving-code-review-at-anthropic/)（包括作者本人），同时不让回滚或事故增加。

从 6 月到 9 月，合并进 Claude Code 代码库的 PR 数量翻了一倍多，而我们不得不回滚的比例下降了超过 40%。

[Intercom](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe)采用的度量略有不同：研发部门人均合并 PR 数，以及破坏性代码变更造成的停机时间。

**注意**

> **用 PR 作为指标：利与弊｜PR 对大多数团队来说是一个容易获取的指标，能提供方向性的生产力感知，但并不完美。在速度方面，我们看到越来越多的组织开始关注「有效产出」这类指标，试图更好地衡量所交付代码的价值。例如 Salesforce 与斯坦福大学共同创造的[有效产出](https://www.salesforce.com/news/stories/agentic-shift-for-salesforce-engineers/)指标，会考察每次提交的质量、复杂度和投入程度。**

### 设定你的风险等级

每个组织在衡量和容忍风险方面都有自己的方式。这是不可或缺的一步，因为与质量目标一样，它为「你可以移除哪些瓶颈」设定了必要的约束。

请一位资深工程师和你的控制负责人（control owner）把近期的变更分成三类并说明理由：探索性（exploration）、常规（routine）和关键（critical）。这些决定最好基于对行业法规和影响范围的审视，以及过去事故、问题、回滚和向前修复（fix-forward）的数据。

说白了，如果团队不努力让更多变更走向「需要更少人工审批」，瓶颈就会一直存在。这应当成为明确的目标。不过，常见的误解是认为这意味着企业要承担更多风险。

如果每次变更都接受同等程度的评审，瓶颈就依然存在。目标是把评审人的注意力集中在风险最高的变更上，并在数据支持的情况下，减轻对低风险变更的评审。

要做到这一点，首先要建立更强的保障措施。在减少审批之前，先设置护栏来监控变更，并用 AI 减轻评审人的负担（例如通过代码评审）。

正如[《我们的 PR 每 45 天翻一番，代码评审如何跟上》](https://claude.dev/blog/our-prs-doubled-every-45-days/)所述，Claude Code 团队使用分类器，根据变更对产品和风险的描述来识别有风险的变更（目前你可以使用处于 beta 的 [Claude Approvals](https://code.claude.com/docs/en/approvals-classifiers)）。他们还做出了其他设计选择，例如开始缩短 Claude Code CLI 的启动路径，以把风险隔离到更小的组件中。

**注意**

> **仍然可以由一个人批准每一次变更｜这些清单告诉这个人应该看多仔细。同一次迁移在一个代码库中可能是低风险，在另一个代码库中却可能是高风险。在第三步中，你可以测试低风险变更是否可以安全地使用更少审批。｜例如，Block 可能在一次迁移中合并一千个由智能体编排的拉取请求（PR）。但他们的 AI 能力负责人表示：[「我们始终把合并到 main 和部署到生产留给人类。」](https://claude.com/resources/articles/how-block-orchestrates-claude-fable-across-thousands-of-pull-requests)**

![图 4｜团队代码的三级风险分层示意，从低风险到高风险。探索性（例如原型和一次性脚本）：人工审阅输出。常规（例如小型、测试充分的变更）：人工审阅测试结果和发现。关键（例如支付和身份认证）：人工审阅从规格到发布的每一步](https://assets.claude.com/e1f48a39ea7300e27e9cc7cde17a246f550807f7.png)

### 构建一个小型评测集

评测（eval）是为你的团队定义「正确结果」的测试用例。去你的仓库里寻找它们。我们[构建评审器评测集](https://claude.dev/blog/solving-code-review-at-anthropic/#how-we-make-the-reviewer-better)时，用的是过去引发事故的 PR，连同它们的回滚和向前修复。熟悉这些代码的工程师确认了每一个 bug。[`/eval-builder`](https://code.claude.com/docs/en/eval-builder)（beta）可以帮助你从自己的 PR 构建评测集。从以下内容开始：

- 事故、回滚和向前修复
- 评审漏掉的 bug
- 发现了真实问题的评审意见

如果你保存了会话记录，把 Claude 指向它们，问它工程师实际上是如何使用你想评估的技能或工作流的。它可以提取出人们交给它的任务、它在哪些地方被纠正，以及涉及的模型、设置和成本。这些纠正就是很好的测试用例。

先拿一个小样本作为你的第一个评测集。用你自己的代码和评审人去测试 Claude 的工作。这一步要保持简短。

### 明确各项负责人

大多数组织需要：

- **一位高管赞助人**，负责工程、安全和保障。此人是优先事项的直接负责人（DRI），并同意所有团队采用同一种方法。
- **一位产品负责人**，对规格和意图负责。意图说明要构建什么。
- **一位技术负责人**，负责撰写评审政策。
- **一位安全负责人**，从一开始就参与。Claude Code 的[安全工具](https://code.claude.com/docs/en/claude-security)是对你现有扫描器的补充。如果你无法使用我们的托管产品，这些做法依然适用。你可以自己运行 `/security-review` 以及开源的 security review GitHub Action。
- **一位平台工程师和一位发布或变更经理**，负责构建和运行审批关卡。

## 第二步：找到你的瓶颈

到这一步结束时，你应当已经识别出一个瓶颈，并且它有明确的负责人和基线数据。

### 描绘当前状态，找到最长等待

识别该团队产出的工作从想法到上生产的路径。收集每个阶段过去一个月到三个月的数据。

| **阶段** | **计量的时间范围……** | **数据来源** |
| --- | --- | --- |
| **计划** | 请求创建 → 需求获批 | 工单系统 |
| **设计** | 需求获批 → 规格获批 | 工单系统或设计文档 |
| **构建与测试** | 准备构建 → PR 可供评审 | 工单系统与 PR 历史 |
| **部署：CI** | CI 触发 → 最终结果（包括排队时间和重跑） | CI 历史 |
| **部署：评审** | PR 可供评审 → 所需审批完成 | PR 历史 |
| **部署：发布** | PR 合并 → 在生产环境上线 | PR 历史与部署日志 |
| **维护** | 问题被发现 → 修复在生产环境上线 | 事故工单系统与部署日志 |

找出等待时间最长的阶段。确保它有一位愿意投入的负责人，并且每周为其预留时间。

![图 5｜该先修复哪个阶段的图表。在一次变更的 20 天中，有 15 天花在等待上：计划 2 天、设计 2 天、构建无等待、测试 1 天、部署评审 7 天（最长等待）、部署发布 3 天。第二列按 crawl、walk、run 三档展示各阶段智能体承担多少工作，其中部署评审上升一档](https://assets.claude.com/6e87fe684a0d638014ae2a7f9205b4af408c9d37.png)

然后确定你目前处于哪个成熟度阶段，以及你期望的最终状态。一般而言：

- **爬（Crawl）**：人来提示
- **走（Walk）**：人来批准
- **跑（Run）**：人来设定限制和/或策略

### 诊断问题，规划你的 AI 原生解决方案

![图 6｜AI 原生 SDLC 中谁负责什么的示意。Claude 起草意图、撰写规格、先规划再写代码、运行测试并修复失败、评审每个 PR、诊断事故。人接受意图、批准规格、批准计划、检查结果、批准 PR 和发布，并决定修复什么。生产环境的问题会反馈回计划阶段](https://assets.claude.com/518503145eb631ee8c3c81c423694f0600216e79.png)

每个阶段和解决方案的实现细节可以在 [AI 原生 SDLC 手册](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)中找到，但概括来说：

| **阶段** | **常见问题** | **建议的推进路径** |
| --- | --- | --- |
| **计划** | 来自客户和一线团队的想法在到达产品负责人面前之前就丢失了上下文或停滞了。 | **爬**：产品负责人与 Claude 合作起草 PRD。**走**：一个人让 Claude 使用受治理的技能起草 [`intent.md`](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s1)，由产品负责人接受或关闭。**跑**：产品组织定义「意图」长什么样，并把它作为插件分发。当产品负责人带入业务上下文和需求时，`intent.md` 由 Claude 自动起草，并合并进 git 仓库的功能分支，供 Claude Code 作为事实来源引用。 |
| **设计** | 计划和设计阶段之间丢失了时间与细节。安全、合规、品牌或 UX 评估耗时很长，而且问题仍会在流程后期出现。团队在还没有任何可尝试的东西之前，就花了太久争论它应该如何运作。 | **爬**：工程师与 Claude 合作产出设计文档。安全、合规和隐私影响评估分开进行。**走**：Claude 以已接受的 `intent.md` 为触发，撰写一份涵盖需求与设计的 [`spec.md`](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s2)。Claude 在撰写规格时应用由安全、合规和隐私团队维护的策略。**跑**：对于 Claude Code，[我们现在在 PR 和原型中规划得更多](https://claude.com/resources/articles/running-an-ai-native-engineering-org)，在设计文档中规划得更少。许多内部用户会试用原型，我们根据他们的反馈行动。如果 Claude 把某次发布评为低风险，团队可以自行批准项目的安全评审。 |
| **构建** | 工程师必须引导并批准每一步，所以同时只能管理少量任务。代码质量和一致性参差不齐。 | **爬**：在写任何代码之前，工程师先与 Claude 商定方案，包括会改动哪些文件、要运行哪些测试。工程师在 Claude 工作时审查每一次编辑和命令。**走**：Claude 在自动模式下依据 `spec.md`，使用共享的技能、hooks 和维护良好的 `CLAUDE.md` 来构建。**跑**：工程师[同时运行多个会话](https://claude.com/resources/articles/projects-redesigned)，每个都在[你设定的限制](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents)内独立的环境中，并有明确的完成定义。 |
| **测试** | 缺陷发现得太晚，导致人们必须反复检查 Claude 的工作。 | **爬**：工程师在开 PR 前会做一些检查，但不一致也不成体系。**走**：`CLAUDE.md` 告诉 Claude 在说「做完了」之前运行[构建、测试和 lint](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s4)。Claude 修复任何问题并展示结果。如果 Claude 卡住或需要决策，工程师介入。**跑**：在 PR 打开之前，Claude 还会使用[验证循环](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills)，例如用 `/code-review` 发现 bug、用 `/verify` 检查变更在应用中确实可用。[评测](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s4)用真实任务来显示对 Claude 配置的调整是让它干得更好还是更差。 |
| **部署** | CI 耗时很长，因为它跑了超出必要的测试，或者任务在等可用的机器。PR 多到人评审不过来。 | **爬**：CI 在每个 PR 上运行相同的测试。工程师手动并用 Claude 评审同事的 PR。作者修改后再次请求评审。**走**：Claude [帮助诊断 CI 失败](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s5)，并使用团队的 `REVIEW.md` [评审每个 PR](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s5)。工程师运行像 [`/ship`](https://code.claude.com/docs/en/ship-command) 这样的斜杠命令来打开 PR，让 Claude 处理评审意见和失败的检查。代码所有者批准每一个 PR。一个 hook 会阻挡 Claude 的 Bash 部署命令，直到发布经理批准。**跑**：团队使用[测试影响分析](https://claude.com/resources/articles/agentic-coding-is-straining-ci-heres-how-we-scaled-test-impact-analysis-at-anthropic)来决定每个 PR 要跑哪些测试。[PR Steward](https://claude.dev/blog/the-work-after-you-open-a-pr/)（beta）处理评审反馈和失败的 CI 检查。[Claude Approvals](https://code.claude.com/docs/en/approvals)（beta）使用团队设定的规则和风险等级，决定每个变更需要谁来批准、何时可以由 Claude 批准。 |
| **维护** | 紧急事故要等人响应。新的漏洞在两次扫描之间被发现。 | **爬**：人们响应进来的告警和事故。安全扫描在发布或审计前运行。**走**：当某个指标超出正常范围时，脚本以只读权限[启动 Claude](https://claude.com/resources/articles/the-ai-native-sdlc-playbook#sd-s6)。Claude 进行调查并撰写 `intent.md`，然后由服务所有者或值班工程师决定是立即修复、排期还是忽略。[Claude Security](https://claude.com/product/claude-security)（beta）定期扫描代码、核实发现，并给出供人审查的补丁。**跑**：对于严重问题，Claude 可以打开 PR 供评审，或启动一个预先批准的 runbook。[Claude Tag](https://claude.com/resources/articles/ai-ci-cd-on-call) 是 Slack 中第一个响应事故的角色。人来引导它并授权它的操作。团队为他们修复的每一起事故和发现的每一类漏洞都增加一条评测。 |

## 第三步：修复你选定的瓶颈

把选定的解决方案应用到你自己的代码和控制流程中的一次真实变更上。到这一步结束时，该变更已经进入生产环境，你可以把结果与基线进行对比。

### 为新流程做准备

一种选择是举办工作坊，让团队一起构建一个功能。以下这些事项要尽早启动，因为有些耗时比工作坊还长：

- [ ] 在一个已有仓库上做一个核心功能，产品负责人到场。一个包含八个功能的产品需求文档（PRD）太大了。由一个人完成的变更对一个「小组（pod）」又太小，一个 pod 通常由四到六人组成。
- [ ] 真实、已脱敏的系统输入样例，以及至少 10 个带预期结果的验收用例
- [ ] 你的政策和标准放在仓库中，每一项都有明确的负责人
- [ ] 所有参与者都有仓库和 CI 访问权限，并且有部署到生产环境的方式
- [ ] 为你的工具和系统获得安全、单点登录和连接器审批
- [ ] 所有人都在现场。如果有人远程，就由一个人共享屏幕，并行工作会停下来。

在工作坊前两天一起检查这份清单。如果缺少文档或测试用例，就更换用例。工作坊期间你没有时间临时创建它们。

### 运行这次变更

按照第二步中为你所选阶段给出的推进路径来执行。先手动提示每一步，然后把运行可靠的步骤自动化。在强制执行某项政策之前，先把它写成一个技能。对每条没有例外的规则使用一个 hook。

![图 7｜自动化之前测试智能体的三种方式示意。手动：你提示每一步，直到它能抓住你过去的 bug。影子模式：Claude 只评审、不行动，直到它不会漏掉评审人能抓到的严重问题。自动化：Claude 在你批准前评审，回滚率上升时你暂停](https://assets.claude.com/5203a5b59b0831064286980f2756027c94051433.png)

**先让新智能体以影子模式运行：**

1. 用你的评测集给它打分。
1. 让它评估线上变更但不采取行动。
1. 把它的输出与你们团队的决定进行对比。

在 Anthropic，新的 AI 评审器[从影子模式开始](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)，在人们信任它之前，由人来批准它的评论。[Claude Approvals](https://code.claude.com/docs/en/claude-ship)（beta）也有一个仅观察模式（observe-only），用于同样目的。影子模式可以在你第一个变更上线后继续运行。每次修改规则、技能或模型时，都重新运行评测集。

### 对比并扩展

把你的结果与基线对比并记录差距。然后，如果你达到了速度目标且回滚率保持平稳，就可以加入更多团队。

![图 8｜上线 30 天后检查试点是否有效的 2×2 矩阵。15 天内上线且回滚率未上升：推广到更多团队。15 天内上线但回滚率上升：为漏掉的 bug 增加测试。耗时更长且回滚率未上升：重新检查瓶颈。耗时更长且回滚率上升：退回影子模式](https://assets.claude.com/0cfe6b77599c42167eff7cd77a8772832b014395.png)

**把你的第一批团队形成的标准分享出去。** 当他们就某个框架达成一致后，领导者应当支持它，并帮助新团队采用它。没有统一的标准，各团队就会用不同的方法。

让所有团队使用相同的意图格式、评审政策和审批关卡。在这些限制之内，团队可以自选工作方式，并对标准提出修改建议。

把你学到的东西记录在全公司都能使用的地方。要做到这一点，把私人的笔记本配置迁移到共享的技能、插件和托管设置中。

为共享插件指定明确的负责人。我们建议由来自不同团队的两到三位工程师担任，负责审批内容并保持更新。至少，[要赋予一个人对设置和插件的权限](https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)。[托管设置](https://code.claude.com/docs/en/plugins/org)可以为所有人安装这些插件。

## 这一切辛苦换来的回报？一个新的瓶颈。

修好一个瓶颈之后，往往会出现一个新的瓶颈。我们的副 CISO [写道](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)，根据他的经验，对于进行这一转变的工程团队来说，测试和 CI 是最痛苦的瓶颈。

这并不意味着你的努力白费了。每一个瓶颈都意味着你离完成向 AI 原生 SDLC 的演进更近一步。

## 致谢

*感谢 Andrei Korchagin、Bernard Park、Morgan Westlee Lunt、Tom Deaney 和 Akshay Surve 审阅并为本指南做出贡献。*

## 附录：常见问题

### 我们已经在其他工具中跟踪工作。必须把所有东西都搬到 git 里的 markdown 吗？

不需要。你可以把现有工具和 markdown 一起使用。对于每个产物（例如一份规格或一个工单），选择一个事实来源，并把两份副本链接起来。先从让每条记录链接到它的提交开始。

### 我们最终会停止阅读代码吗？

对某些代码来说，可能会。今天已经很少有工程师阅读汇编语言，有些源代码也可能走上同样的路。不存在放之四海而皆准的答案——每个组织和团队应根据自身需求决定。

### 如何让代码库容易被智能体读取和检查？

智能体需要两样东西。它们需要关于你代码的上下文，也需要确定性的检查（例如测试和 lint 规则）来表明它们的工作是否正确。根据你的代码库类型选择方法。

对于你的团队经常改动的现代应用，让 Claude 阅读仓库并起草仓库地图。仓库所有者修正并合并它，供后续步骤使用。地图应包含：

- 代码的主要区域
- 如何构建和测试每个区域
- 团队的约定
- 新工程师常遇到的问题

对于遗留应用和 monorepo，只有地图可能不够。把当前的技术和非技术文档放在 Claude 能访问的地方，例如 wiki。这些可以包括：

- API 文档
- 业务规则和逻辑
- 关键工作流如何运行

还要测量测试命令耗时。如果你的测试命令超过约两分钟，就为计划改动的区域找一个更快的子集。

### 我们的代码库有几十年历史了。从哪里开始？

这是我们见过的最难的情况。不要从最脆弱的系统开始。先做一个小任务，例如提升测试覆盖率、值班分诊或一次迁移。我们的[为 AI 驱动的代码现代化做准备](https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects)指南涵盖了更大的工程。

### 我们有一个非常大的 monorepo。Claude Code 能处理吗？

可以，但更大的仓库需要更仔细的设置：

- 从一个包或子系统开始。从该目录启动 Claude，这样它会加载本地的 `CLAUDE.md` 和共享的根文件。
- 为每个区域提供各自的测试和 lint 命令。
- 阻止读取生成代码和第三方 vendored 代码。
- 添加代码智能插件，让 Claude 无需扫描文件就能找到符号。
- 如果一次变更跨多个包，先做规划并放在同一个会话中完成。
- 为共享设置指定一位负责人。

[大代码库指南](https://code.claude.com/docs/en/large-codebases)里有相关设置。[我们关于大代码库的文章](https://claude.com/resources/articles/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)涵盖了推广和归属。

### 我们的工作分散在许多仓库和工具里。Claude 如何找到它需要的东西？

在调整评审之前，先把 Claude 接到一次变更会用到的系统上：

1. 选一次真实的变更。列出每个掌握它相关信息的地方，例如仓库、工单系统和设计文档。
1. 让 Claude 在你当前的访问规则下查询每一个地方。
1. 用你的资深工程师能够回答的问题来测试 Claude。如果回答不对，就修复工具或移除旧文档。

### 如果一次变更跨越多个服务和团队怎么办？

为规格指定一位负责人。每个团队写一份子规格，链接到主规格并说明该团队的职责。在构建开始之前，对比子规格以发现遗漏和重叠。[手册](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)建议只有在意图跨越许多仓库时，才使用专门的 intent 仓库。
