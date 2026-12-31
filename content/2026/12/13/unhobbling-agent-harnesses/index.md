---
title: "给 agent harness 松绑：应当避免的常见反模式｜中文全译"
date: 2026-12-13T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI 智能体", "Harness 工程", "上下文工程", "Prompt 工程"]
extra:
  source: https://claude.dev/blog/unhobbling-agent-harnesses/
  hostname: claude.dev
  author: Lance Martin
  original_title: "Unhobbling agent harnesses"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是 Anthropic 官方给出的 harness 反模式清单：过去为了补模型短板而加的验证仪式、逐调用评审、固定流程、强制委派、强化词等结构，在更强的模型上往往只增加成本、不提升效果。文章不只列观点，还用同一个客服工单基准逐项做了对照实验，给出每张工单的成本变化（如验证仪式 +23%、逐调用评审 +89%、强制委派 +55%），并给出可执行的 `prompt-audit` / `harness-audit` 命令。对研发效能团队来说，它提供了一套可迁移的「减法」方法：用评测证明某个结构是否还有必要，再决定删还是留。需要说明的是，所有数字都来自 Anthropic 自己的玩具级 support-desk benchmark 和特定 Claude 模型版本，并非通用结论；迁移到自己的 harness 时，应先用自有评测复测，再照单删改。

**出处：** claude.dev（Anthropic）博客 Playbooks 栏目，作者 Lance Martin（Member of Technical Staff），2026 年 12 月 8 日。本文为全文中文翻译，覆盖原文全部章节、列表、代码块与图注；含图 1–10（其中图 1、4、5、7 为动画视频，图 2、3、6、8、9、10 为静态图表），图片与视频引用原文地址，图内保留英文。

原文链接：[Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)

![封面｜claude.dev：给 agent harness 松绑](https://claude.dev/blog/unhobbling-agent-harnesses/og.png)

Agent harness 需要在*增加结构*与*给 Claude 让路*之间取得平衡。

Harness 工程常常意味着*增加结构*，比如加入规定性的指令，去补模型的短板、修掉观察到的 agent 失败。但随着 Claude 变得更强，重要的是*给 Claude 让路*，把不再有帮助的结构移除（图 1）。

本文梳理了几种会束缚前沿模型的 harness 反模式。我们还分享了两条命令——[harness-audit 与 prompt-audit](https://claude.dev/blog/unhobbling-agent-harnesses/#applying-this-guidance)，它们位于 [claude-api skill](https://github.com/anthropics/skills/tree/main/skills/claude-api)，可以帮你找出并修复这些问题。

![图 1｜harness 结构的「刚刚好」区间会随模型而变](https://claude.dev/media/ebe264e4cde2863fffbbba4cb478494d09aaf7e87680652af6a991194de4e697.png)

图 1 为动画视频，[点此观看 MP4](https://claude.dev/media/ed673d996eff9552dbc1d0c6153c8fd47d3117c597fa7895be4d9cc88924e1a7.mp4)。画面是一张「性能 vs. harness 结构」的概念曲线图：较新模型的曲线峰值更高，且出现在结构更少的位置；因此，对旧模型刚刚好的 harness，如今反而会过度约束新模型。

## 修补一个 Claude 已不再存在的缺口

Claude 在检查自己的工作、以及执行更长周期任务方面都变强了，这让昨天的最佳实践变成了今天的反模式。下面这些补丁，现在往往只增加成本，而不带来任何性能收益。

### 验证仪式

早期的 Claude 模型[会在没有检查的情况下就宣称工作完成](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)。为了解决这个问题，harness 加入了结构，形式是「再检查一遍你的工作」这类规定性指令。

从 Opus 5 发布开始，更先进的模型会在没有被要求的情况下主动检查自己的工作。我们现在在文档中建议[移除这类验证仪式指令](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#task-scope-and-over-verification)。

为了演示负面影响，我们在一个玩具级的客服工单基准上使用了一种验证仪式。当我们注入一条指令，要求 Claude Opus 5.5 在任何退款或升级之后重新查询一次订单时，我们看到成本因不必要的查询上升了约 23%，而性能没有任何提升（图 2）。

![图 2｜提示词里的一句「再检查一遍」，会让 agent 重复查询订单；每张工单的成本从无仪式时的 1.59¢ 升到 1.95¢](https://claude.dev/media/fbc53c0bfb80918044c8b98c55bfa81508b3c8929aa96e10f5ab575d0bac8a46.png)

*在一个客服工单基准上，一条要求 agent 在任何退款或升级后重新查询订单的验证仪式，让全部 44 张工单的平均单票成本上升了约 23%。*

### 冗余的评审步骤

早期的 Claude 模型在长周期任务上不太可靠。可以通过在 harness 中增加结构来缓解，比如提示 Claude 评审*中间*动作或工作阶段，以引导它的下一步决策。例如，在用 Claude Opus 4.5 构建一个游戏生成器时，[我们加入了一个评估者 agent](https://www.anthropic.com/engineering/harness-design-long-running-apps)，在每个构建阶段之后测试应用。

到了 Claude Opus 4.6，我们把这个评估者从中间的构建阶段，改成对最终应用只做一次工作完成检查。现在你可以使用 harness 功能来完成这些最终的完成度检查，例如 Claude Code 中的 [`/goal`](https://code.claude.com/docs/en/goal) 和 Claude Managed Agents（beta）中的[动态工作流](https://platform.claude.com/docs/en/managed-agents/workflow-runs)。

在我们的客服工单基准上，一个检查每一次工具调用的评审者，让单票成本上升了约 89%，却没有提升准确率（图 3）。

![图 3｜由评审模型在每次工具调用到达工具之前先行检查；每张工单的成本从无评审时的 1.81¢ 升到 3.42¢](https://claude.dev/media/4ffaa369fd941d892651004b70f10d8c18b522f423e166ba43e8d024b20b9266.png)

*在我们的客服工单基准上，一个检查每一次工具调用的评审模型，让单票平均成本相对基线 harness 上升了约 89%。*

### 推理脚手架

在模型内置思考能力之前，Claude 只能在可见输出里推理。harness 于是加入结构，让 Claude 大声思考，或在特定的 `<brainstorm>` 标签里做头脑风暴。后来，harness 还可以使用专门的[「think」工具](https://www.anthropic.com/engineering/claude-think-tool)，让 Claude 在工具调用之间思考。

从 Claude 4 系列模型开始，[交错思考（interleaved thinking）](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)让 Claude 能够原生地在工具调用之间推理，专门的 think 工具在大多数场景下变得不再必要。到了 [Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)，要求 Claude 把推理过程写出来的指令，甚至可能导致请求被拒绝。

## 告诉 Claude 如何解决问题

结构可以规定 Claude 如何解决一个问题，但现在的 Claude 往往能自己找到更好的方案（图 4）。

![图 4｜harness 可以通过指定某种解题方式来约束 Claude](https://claude.dev/media/ec7caccfe909f3a9a364a67401c5bedb1181fdc055dee8941c3e4ef58390c193.png)

图 4 为动画视频，[点此观看 MP4](https://claude.dev/media/be194e02c6999b9f745be927c743ef70c5516f51234b81de6518c56cbce82017.mp4)。画面是一个 agent 循环，工具调用上挂着「固定步骤（Fixed steps）」的框；旁边一条五步长路线和 Claude 自己两步的短路线，都能从 Start 走到 Done。

### 固定的流程指导

早期的 Claude 模型常常需要被告知如何完成一项任务。harness 把这种结构加进代码里，比如一个步骤顺序固定的[工作流](https://www.anthropic.com/research/building-effective-agents)，或者写成规则。在我们的游戏生成器里，Claude Opus 4.5 需要把[长时间构建拆成多个冲刺](https://www.anthropic.com/engineering/harness-design-long-running-apps)才能保持连贯；Claude Code 也曾用规则来防止删除文件之类的错误。

对于 Claude Opus 5 和 Claude Fable 5 这样的模型，Claude Code 移除了[超过 80% 的系统提示词](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)，其中包括许多固定规则，而在编码评测上没有可测量的损失。这一改动把判断权从提示词交给了 Claude。

举个例子：旧的 Claude Code 系统提示词要求 Claude 默认避免写注释。这条规则是预先定死的，所以对于一个有着详细 docstring 的代码库来说就可能是错的。替换后的提示词要求 Claude 匹配周围代码的「注释密度、命名和惯用法」，让 Claude 根据代码库的上下文来做决定。

我们对[费马大定理](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)（FLT）的形式化工作也展示了类似的转变。在[第一次形式化](https://www.anthropic.com/research/formalizing-fermats-last-theorem)中，agent 在早期几次尝试里跟丢了项目。我们通过改用 Prove2Me 来增加结构——这是一个组织 agent 如何拆分和跟踪工作的平台。一个大致相当于 Claude Fable 5.1 的内部研究模型随后完成了证明。在[后来的一次运行](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)中，我们用 git 和 SQL 数据库这类通用工具替换了 Prove2Me。早期版本的 Fable 5.2 自己选择了如何协调团队（图 5）。从早先证明的部分成果出发，团队完成得更快，输出 token 只用了三分之一。

![图 5｜在 FLT 的形式化中，我们给了 Claude 一个数据库，但没有告诉它该怎么用](https://claude.dev/media/af1d3ca9824305d7bb0b845d3ff4e7f001c8032361b65aaebb5c58dc5de70902.png)

图 5 为动画视频，[点此观看 MP4](https://claude.dev/media/996a30494cb2f3ede1c24e67fe2c93f6e9129a71e844fe732131edd6a2acaf38.mp4)。画面是一段 30 小时运行的动画：数据库一开始是空的，主 agent 建起 announce、assign、notes、subtasks 和 landed 等表，随后还有其他表。一支 1,000 个 agent 的团队向这些表写入（红线从团队向下连到各表），也从这些表读取（绿线从各表向下连回同一团队）。到第 30 小时，累计 36,612 次写入和 311,734 次读取。notes 是最繁忙的表，有 20,625 次写入和 177,177 次读取。

### 窄口径工具

工具通过决定 Claude 能采取哪些动作，来塑造它解决问题的方式。窄口径工具可以帮助能力较弱的模型，因为它让某个特定动作容易被找到和使用。例如，一个消息工具给了 agent 一个清晰的沟通方式。

但随着 Claude 变得更强，窄口径工具可能变成天花板，因为它的作者预先决定了它能做什么。能力更强的模型能更好地利用通用工具——通用工具通常把 Claude 容易理解的简单接口，与广泛用途结合在一起。

在我们的 [FLT](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) 工作中，我们给 agent 的是一个共享 SQL 数据库，而不是消息工具。Claude 自己创建了用于公告、任务分配、笔记、子任务和已完成工作的数据库表（图 5）。

### 校准不当的子 agent

Harness 还可以通过拆分工作，来塑造 Claude 解决问题的方式。在早期模型上，harness 有时会增加结构，把上下文拆给预先定义好的子 agent 角色，并强制执行子 agent 的委派决策。

Claude 在上下文管理上已经变得更好，[会在没人要求的情况下委派给子 agent](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#subagent-orchestration)。在多个企业部署中，我们[发现](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)：一个使用 skills 管理自身上下文的单一 agent，往往胜过一个预先定义的专家子 agent 团队。

在我们的客服工单基准上，要求 Claude 必须把事实调查交给专家（而不只是提供一个专家），让单票成本上升了约 55%。专家会跑自己的查询，而 Claude 往往还是会把同一个订单再查一遍（图 6）。

![图 6｜提示词中的「必须委派」会把工作交给一个跑自己查询的专家 agent，而 Claude 自己的查询仍在继续；每张工单的成本从无强制要求时的 1.63¢ 升到 2.52¢](https://claude.dev/media/1b63d7d7ed649d4c7c889027c7753d56e502d66fd4c7e447df8554612f9aa46c.png)

*在我们的客服工单基准上，强制把事实调查委派给专家，相比「提供专家但不强制」的同一 harness，让单票平均成本上升了约 55%。*

## 隐藏或扭曲资源信号

为了决定如何解决问题，Claude 常常需要知道自己有多少时间、能花多少、该多努力。而 harness 可能隐藏或扭曲这些信号（图 7）。

![图 7｜Claude 无法围绕一个看不见的限制做计划，而过小的限制又会让它提前收工](https://claude.dev/media/e6b4d72f3bb3bdcc1262442f44a47ff982936b86c799a14eded00bfb6804fd7e.png)

图 7 为动画视频，[点此观看 MP4](https://claude.dev/media/9dba267cb8c0784bcc275a54cac28d852db79741caf18053a2f1eaf6b43e43b1.mp4)。画面是三条从 Claude 到 Done 的路径：隐藏的限制会把工作中途切断；可见但过小的限制会让 Claude 提前收尾；而按工作量设定大小的可见限制，能让它把活干完。

### 过小的 token 预算

Harness 可以增加结构来限制 Claude 的工作产出，比如固定的 token 预算。token 用量因模型而异，按某个模型定制的预算，对另一个模型可能就太小了。

例如，思考（thinking）可能增加[每次请求的输出 token](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide)，而它在 Claude Opus 4.8 及更早的 Opus 模型上默认关闭；到了 Opus 5.5，它始终开启。

当预算相对任务太小时，Claude 可能在活干完之前就停下。在我们的客服工单基准上，我们给 Claude 一个 6,000 token 的预算来处理一轮 12 张工单，并向它展示倒计时。

没有任何东西强制执行这个限制，但随着倒计时走低，Claude 停了下来，写了一份交接说明，而没有任何东西去接手。它在每一轮的最后五张工单里只解决了 41%，而 40,000 token 预算下是 100%（图 8）。

![图 8｜随工具结果一起送达的 6,000 token 倒计时，让 Claude 写下无人接手的交接说明；晚班工单解决率从 40,000 token 预算下的 100% 跌到 6,000 token 下的 41%](https://claude.dev/media/86ac4a3cbcd02a37894a06307736601a5238ccab6f9a39c66dbcd6bc27839c13.png)

*在我们的玩具级客服工单基准上，一轮 12 张工单配 6,000 token 预算，90 张晚班工单里只解决了 37 张（41%）；相比之下，同样显示倒计时但预算为 40,000 token 时，90 张全部解决。「晚班」指 18 轮中每轮的最后五张工单。*

### 没有时间感

Harness 可以增加结构来限制 Claude 能工作多久，比如超时。如果没有一个显示已用时间与限制之比的时钟，Claude 可能误判自己已经工作了多久：它可能开始一项在超时前做不完的工作，或者在还有时间检查工作时就停下。

当 harness 向 Opus 5.5 显示时间时，它[对已用时间高度敏感](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#time-signals-for-multi-agent-harnesses)。这在管理子 agent 时很有用——Claude 需要决定如何使用分配给自己的时间。有了时间预算，Claude 可以安排工作节奏，让更多子 agent 并行工作，从而更早完成。

### 强化词（Boosters）

早期的模型对指令的响应较弱。harness 于是增加结构来激发 Claude 的努力，包括 IMPORTANT、MUST、CRITICAL 这类强化词。

此后 Claude 对系统提示词变得[更敏感](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#tool-usage)，你也可以用[努力程度（effort）参数](https://platform.claude.com/docs/en/build-with-claude/effort)来控制它投入多少工作。强化词现在只是一个次要的、未经校准的努力信号。在我们的客服工单基准上，「对每张工单都要格外小心」会让它在退款工单上额外检查客户的退款历史，使成本上升约 11%（图 9）。

![图 9｜提示词中的「格外小心」会增加一次退款历史检查；每张工单的成本从无强化词时的 1.59¢ 升到 1.77¢](https://claude.dev/media/51df205dfbd50998dd82112ce4bb80eca5065849fb908c0acce8e404f4d9db61.png)

*在我们的客服工单基准上，一条要求 agent 对每张工单都格外小心的强化词，让单票平均成本上升了 11%。*

## 增加与移除结构

### 总体指导

以下是我们当前关于如何解决并避免这些反模式的指导。

**验证**

- 对已完成的工作[运行检查](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)，对照清晰的完成标准。
- 把具体的验证失败发回给 Claude，并限制重试次数。
- 避免冗余的验证指令或中间质量评审步骤。

**努力程度**

- 用[努力程度（effort）](https://platform.claude.com/docs/en/build-with-claude/effort)控制 Claude 投入多少。
- 避免强化词（IMPORTANT、MUST、CRITICAL）和脚本化的推理。
- 如果工作看起来浮于表面，先尝试提高努力程度，而不是增加指令。

**流程指导**

- 给 Claude 目标、[目标背后的原因](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#add-context-to-improve-performance)，以及完成标准。
- 除非步骤顺序或完整性很重要，否则不要规定步骤。
- 移除过时的规则。
- 对于保留下来的规则，说明它在什么时候适用、为什么适用。

**工具设计**

- 给 Claude 接口简单的通用工具（例如 shell 或 SQL）。
- 避免职责重叠的单一用途工具。
- 保留那些用于强制边界、或经测试证明有用的窄口径工具。

**多 agent**

- 告诉 Claude [子 agent 委派在什么情况下值得做](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#controlling-subagent-spawning)。
- 避免强制委派。
- 让 Claude [按照每个部分所需的上下文来拆分工作](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)。
- 避免固定的子 agent 角色（例如照搬组织架构图的角色）。

**资源信号与持续性**

- 向 Claude 展示它应当据以规划的、真实的时间和 token 限制。
- 说明是应该尽快完成，还是用满可用资源。
- 如果 Claude [提前停下](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)，点名要避免的停止类型，但保留必要的审批。
- 避免对任务来说过小的资源限制，但保留硬性上限作为兜底。

### 应用这份指导

我们也将这份指导固化进了一个可以在 Claude Code 中运行的 [skill](https://github.com/anthropics/skills/tree/main/skills/claude-api)。要审计你的 Claude Code 指令（例如 `CLAUDE.md` 和 skills），请在终端中更新，然后在会话里运行：

```text
$ claude update
$ claude
> /doctor prompt-audit
```

对于构建在 [Claude Platform](https://platform.claude.com/) 上的自定义 harness，请在 agent 的工作目录中运行以下命令，检查提示词、工具描述或 skills：

```text
$ claude update
$ claude
> /claude-api prompt-audit
```

你也可以检查 harness 代码本身是否存在反模式：

```text
> /claude-api harness-audit
```

我们在客服工单基准里一次植入一个反模式，共植入八个，并对每一个运行对应的审计。平均而言，审计命令让单票成本降低了约 23%（图 10）。这些模式是我们自己植入的，因此请把这组结果当作示意。

![图 10｜植入反模式时单票成本为 2.23 美分，审计后为 1.72 美分，下降 23%；准确率从 99.1% 升到 99.9%，提高 0.8 个百分点](https://claude.dev/media/ead32ed2119e1177324bddc8d671a485b83983c76fd2e916a39c7930a767d292.png)

*在我们的客服工单基准上，审计让单票成本降低约 23%，准确率提高约 0.8 个百分点。每根柱子平均了五个提示词模式和三个 harness 模式，每个模式都单独注入、单独测量。*

我们发现这些指导原则总体上有用，但它们未必适用于每一个 harness。要衡量它们对你自己的 harness 的影响，请在应用审计建议的改动前后分别运行评测，比较得分和成本。要发现这份指导范围之外的 harness 问题，让 Claude 自己告诉你。

在无人值守的运行中，给 Claude 一个工具，让它报告任务或环境的问题，例如文件缺失、凭据不可用，或者工具失败却没有报错。这些报告能揭示你原本可能错过的 harness 问题。`/claude-api harness-audit` 会建议给还没有这类工具的无人值守 harness 加上它。如果你的项目保存了这些报告，审计会把它们当作证据使用。

随着 Claude 变得更强，这份指导以及 harness 结构的「刚刚好」区间都会变化。这些命令会持续更新，以纳入我们当前最好的指导，因此你可以一直用它们来把提示词和 harness 校准到 Claude 的能力水平。
