---
title: "用 Claude Code 交付代码的实用指南：后 PR 流程与 Claude Ship"
date: 2026-12-20T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "Claude Ship", "代码评审", "AI 智能体", "工程效能"]
extra:
  source: https://x.com/addyosmani/status/2125492213903978917
  hostname: x.com
  author: Addy Osmani
  original_title: "A practical guide to shipping with Claude Code"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是一份面向实际交付流程的 Claude Code 实践指南：从 PR 打开后的三类后续工作（CI 失败、评审评论、合并冲突）讲到 Claude Ship 的三个 agent——Code Review、PR Steward（beta）和 Claude Approvals（beta）——以及个人可先用的 `/code-review`、`/ship`、`/steward` 命令，再说明如何把重复出现的评论、启动步骤和 PR 维护沉淀为 CLAUDE.md、REVIEW.md、verify/steward skill 与 approvals.yml，最后给出跨团队推广时的 observe 模式、规则收紧顺序与风险提示。对 AI 研发效能团队最有价值的，是「后 PR 流程可编排 + 规则文件化 + 先用 observe 模式观测再强制」这三条可直接迁移的做法，以及对本地 watch 的权限边界、自动合并风险、分类器计费等问题的明确提醒。

需要重新测量的是文中与产品行为、权限和计费相关的具体设定与数字：例如 watch 最长持续七天、同一问题最多推送 3 次、模式写成规则的门槛「至少 2 个 PR」、observe 模式运行一两周后复查、nit 上限 5 条、五分钟后重跑等，都来自作者所在团队的实践和产品当前的行为；处于 beta 的功能、计费方式和权限模型可能变化，迁移到其他组织时应按自己的仓库、GitHub 方案与模型重新测试。

**出处：** X（Twitter）长文，作者 Addy Osmani，2026 年 11 月 25 日（香港时间）。本文为全文中文翻译，覆盖原文全部章节、列表、代码块与图注；含封面与图 1–14，图片均引用原文托管地址，图内文字保留英文。

原文链接：[A practical guide to shipping with Claude Code](https://x.com/addyosmani/status/2125492213903978917)

![封面｜用 Claude Code 交付代码的实用指南：从 PR 打开到合并的时间线](https://pbs.twimg.com/media/HX8pAXbbwAAulr7.jpg)

我们刚刚发布了 [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship)，它可以评审你的 pull request、处理修复，并在团队策略允许时批准它们。你可能已经有一套用于这些步骤的自定义 skill 或工作流，但我们想提供一种替代方案。本指南基于我在 Claude Code 团队的经验，带你走一遍这些流程。

当你打开一个 pull request 时，通常有一堆后续工作要做：

- CI 失败
- 评审返回了六条评论
- 一次 main 分支合并造成了冲突

它们都是很小的任务，但每一个都会把你从专注的工作中拉出来。

在我们团队，这类后续工作通常由 agent 来完成。例如，它可以接手评审者发现的一个问题，这样当作者回来时，这个 PR 已经更新过一次了。

以我的经验，这是一种更高效、也更愉快的写代码方式。它最大限度地减少了上下文切换，让我保持心流状态。

我们已经在[这里](https://claude.dev/blog/solving-code-review-at-anthropic/)介绍过 Claude Code 团队使用的代码评审流程，也在[这里](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)介绍过其底层的验证流程。

![图 1｜Claude Ship 的三层分工：Code Review 评审并找出问题、PR Steward（beta）推送修复、Claude Approvals（beta）按团队策略批准，最终 Ready to merge](https://pbs.twimg.com/media/HX8mVp7akAEu8Xq.png)

Claude Ship 面向的是在 GitHub 上协作、且没有管理员权限的开发者或技术负责人。你现在就可以运行几条命令自己开始，并把学到的东西保存到仓库里的文件中，供团队评审。只有当你的团队希望 agent 在团队的 PR 上自动执行这些工作时，才需要管理员介入。

你仍然是整个流程的架构师，所以由你定义要构建什么、如何构建，以及合并的标准是什么。

![图 2｜从个人命令到团队 agent：你是范围、设计和合并标准的架构者；运行 /code-review、/ship、/steward，把学到的东西提交到 CLAUDE.md、REVIEW.md、verify skill、steward skill 与 .claude/approvals.yml，再据此开启 Code Review、PR Steward（beta）和 Claude Approvals（beta）](https://pbs.twimg.com/media/HX8kvmhasAAJQk6.jpg)

## PR 之后的流程

打开 PR 之后，你需要发现问题、处理问题，并最终决定这项改动能否合并。

Claude Ship 由三个 agent 组成，负责这三部分工作：Code Review、PR Steward（beta）和 Claude Approvals（beta）。

Code Review 会从多个视角对照代码库深入评审 pull request。它收集发现，以对抗性的方式验证这些发现，对它们分类，并把结果发布到 PR 上。

![图 3｜Code Review 在 src/api/retry.ts 的 diff 上留评论：Retry-After 可能是 HTTP 日期或缺失，导致 wait 变成 NaN 或 0、sleep 立即返回；评论给出修复建议、验证依据和 Finding ID](https://pbs.twimg.com/media/HX8nGvVawAAkzwg.png)

PR Steward 致力于让 PR 保持通过状态，但它被设计为不批准、也不合并 pull request。它会介入失败的 CI 检查、合并冲突，以及来自 Code Review、其他评审工具或团队成员的评审反馈。每次推送后，它都会评论说明改了什么以及如何撤销。

![图 4｜PR #481 上的 PR Steward：它确认 Code Review 的发现成立，推送修复 3f9c2ab，评论说明改了什么以及如何撤销（revert 提交或移除 claude-pr-steward-watching 标签），随后所有检查通过](https://pbs.twimg.com/media/HX8nOrmaEAAKERL.jpg)

接下来，Claude Approvals 会应用一份由团队写成仓库文件的批准策略。如果策略允许，Claude 可以自行批准常规改动，也可以针对某些场景要求更深入的人工签核。它就像一个更聪明的 CODEOWNERS 文件。团队可以让 Claude Approvals 在决策过程中考虑多种信号，包括 Code Review 的发现或团队自己的分类器。

![图 5｜main 分支上的 .claude/approvals.yml 示例：按路径定义 verdict（claude: comments / approves、seats）和 override 条件，例如大部分代码、!docs/**、docs/**、services/billing/**](https://pbs.twimg.com/media/HX8nx_wa0AAHx1G.jpg)

Code Review 已正式可用，另外两个处于 beta。`/ship` 是你在 Claude Code 里自己运行的命令，用来在自己的 pull request 上试用 Claude Ship。它随最新版 Claude Code 提供，甚至不需要管理员开启任何 agent 就能工作。

今天你就可以把前两步部分自动化。最后一步是一项决定，由你设置在分支保护里，以及（如果团队采用的话）你的策略文件中。下面是 Claude Ship 中三个 agent 如何分工的说明：

![图 6｜三条本地命令的时机：推送前用 /code-review、准备开 PR 时用 /ship、PR 已打开后用 /steward，均在当前会话里运行；团队级 PR 则交给 Claude Ship 的三个 agent（Code Review 正式可用，PR Steward 与 Claude Approvals 为 beta）](https://pbs.twimg.com/media/HX8k0e8bcAAgzk4.jpg)

![图 7｜「哪条命令、何时用」对照表：想做的事、运行的命令（/code-review、/ship、/steward 或 Claude Ship）以及运行位置（你的会话或 Anthropic 云）](https://pbs.twimg.com/media/HX8k4GqbEAAlt3F.jpg)

## 在你自己的 PR 上

### 今天就从 /code-review 开始

如果你只想从这篇文章里做一件事，那就是在推送分支之前先评审它。在这个阶段抓到的任何 bug，之后就更不可能以评审评论或失败检查的形式回来打断你的下一个任务。在 Claude Code 提示符下输入这条命令：

```
/code-review
```

它会评审你分支上的提交以及你未提交的改动，查找正确性 bug。有几个变体需要记住：

```
/code-review high 1234       # review PR 1234 at high effort
/code-review --fix           # apply the findings to your working tree
/code-review --comment 1234  # post the findings on the PR
/code-review ultra           # run a deeper review in the cloud
```

努力程度（effort）的范围从 low 到 max：low 只返回评审最有把握的发现，更高的级别会给你更广的一组发现（包括一些它不太确定的）。命令会记住你上次的努力程度，所以如果风险级别变了，要重新输入一个新的。

几点注意事项：

- 使用 ultra 设置时要格外小心：它在云端运行，需要登录 claude.ai，并且可能在你的方案之外单独计费。尝试之前请阅读 [ultrareview 文档](https://code.claude.com/docs/en/ultrareview)。
- 后台评审期间由 `--fix` 做出的编辑可能无法被 `/rewind` 捕获。如果你想要一个简单的回退路径，请先提交。
- 本地的 `/code-review` 会读取你的 CLAUDE.md 文件，但不会读取 REVIEW.md。这一点后面会很重要。

你应该做的第一件事是运行几次 `/code-review`，了解它能抓住什么、又会在哪里出错。你之后会用到这些认识。

### 下一个 PR 试试 /ship

准备好之后，输入：

```
/ship
```

如果你的分支还没有 PR，`/ship` 将会：

1. 提交你待处理的改动。它的行为就像你运行过 `git add -A`，因此会遵守你的 `.gitignore`。如有必要它会创建分支，并会使用你当前的会话来写提交信息。提交前你会收到通知，按 Esc 可以中止。
2. 以你的身份推送并创建 PR。
3. 使用 `/code-review` 做一次代码评审，除非该提交已经由 Code Review 评审过。如果代码评审报告了任何问题，它会为你修复那些它判断为有效的问题。
4. 持续关注该 PR，最长七天。它会处理失败的检查、冲突和评审评论，并在 PR 被合并或关闭时退出。

第一步会让 `/ship` 像你运行过 `git add -A` 那样提交待处理的改动，这有时会让人措手不及，所以在运行 `/ship` 之前一定要先运行 `git status`。

该命令不会提交涉及以下文件的改动：文件名看起来像密钥的文件，或设定规则的文件，例如 CLAUDE.md、REVIEW.md，或 `.claude/`、`.github/` 目录中的任何内容。这些提交你需要提前手动完成。

另外，如果你在公共仓库中工作，该命令不会替你提交任何改动。你需要先手动提交所有待处理的改动才能继续；如果 PR 已经存在，它不会包含你待处理的改动。

### 可选：指定努力程度、PR 或 bot

```
/ship high            # run at high effort
/ship 41              # work on pull request #41
/ship +my-lint-bot    # also read comments from my-lint-bot
/ship stop            # end the watch
```

该命令默认会读取你、拥有写权限的人以及 Claude GitHub App 的评论。你可以用 `+name` 的形式指定额外的 bot。如果该 bot 评论了，它会被当作一条需要通过代码验证的断言。

![图 8｜/ship 六步流程示意：提交待处理改动、以本人身份开 PR、评审并修复、修复标红的检查、回应评论并把设计问题带回、最后在等待人工时停下；提示保持会话打开、电脑唤醒、分支保持检出](https://pbs.twimg.com/media/HX8lD9GboAAhcdF.jpg)

### 让 Claude 关注 PR

Claude 以你的身份、在你的机器上关注这个 PR，并使用你的配额。合上笔记本就会让它停止，所以请保持会话打开、机器唤醒。你还需要登录 GitHub CLI（先运行 `gh auth login`），而且它只会关注你打开的 PR。

除了[自动模式](https://code.claude.com/docs/en/permission-modes)之外，任何情况下[关注过程](https://code.claude.com/docs/en/ship-command#what-claude-does-during-a-watch)都会在每个提示处停下，等待你的回应。它不会在 bypass-permissions 模式下运行。注意在 Windows 上，`/ship` 会打开 PR 并进行评审，但关注不会启动。

确保关注过程有自己独立的检出目录。你需要让该分支保持检出状态。如果你打算直接进入下一个任务，那就确保为其中一个使用单独的 worktree。

如果关注未能启动，Claude 会解释原因，但仍会评审该 PR。例如，如果你的仓库 `.claude/settings.json` 中针对 Bash 配置了 PreToolUse 或 PermissionRequest hook，就无法运行关注。

此外，关注会在你离开时消耗模型轮次，因此会计入你的方案用量或 API 账单。第一次使用时，最好待在机器附近，确保用量在预期之内。

### 只在你信任的仓库上运行关注

关注会在必要时把基线分支合并到你的分支，然后运行诸如测试之类的命令。换句话说，任何有能力把改动合入基线分支的人，都有能力在关注期间于你的机器上运行命令。只在你能信任所有有权合入基线分支的人的仓库上本地运行关注。

Claude 被要求绝不合并 PR，Claude Code 也会限制它在无人值守轮次中可运行的 `gh` 和 `git` 命令，阻止直接合并或强制推送。关注过程自己产生的提交也会排除那些设定规则的文件：`.github/`、CODEOWNERS、CLAUDE.md、`.claude/`、git hooks 等。

然而，这并不能防住所有攻击路径。例如，测试脚本同样以你的凭据运行；如果你在某一轮中键入消息，该轮的约束就会被解除。此外，如果启用了自动合并，关注过程给出的一个修复可能恰好成为 GitHub 允许合并的原因。

另外，Claude 在关注期间做出的提交和推送不受你仓库中 git hooks 的影响，所以请确保任何必须执行的检查都加到了 CI 和分支规则里。

关于关注过程的完整条款，请在首次使用前在产品内运行 `/ship terms`。

### 用 /steward 处理已存在的 PR

许多 PR 不需要再评审一次，但需要有人一路关照到合并。如果你有这样的 PR，检出该分支并运行：

```
/steward 41
```

它只运行 `/ship` 的关注组件。它会关注你打开的 PR，处理失败的检查、冲突和评论等事情，不会先评审一次。

如果不指定 PR 编号，它会关注当前分支对应的 PR。它接受同样的 `+name` bot，之前提到的注意事项同样适用。

不过，如果 PR 已经带有 Steward 标签，它就不会运行本地关注。并且如果无法运行关注，`/steward` 不会做任何事。

如果你想停止关注，可以使用 `/steward stop` 或 `/ship stop`。由于一个会话同一时间只能运行一个关注，启动新的关注会终止前一个。

不要把 `/steward` 和 PR Steward 混淆：后者是在管理员启用后以 `claude[bot]` 身份运行的团队服务，而 `/steward` 命令是在你的会话中以你的身份运行。

检查标红的 PR 是很好的入手点。卡在冲突循环里的 PR 也是不错的候选。反过来，正处于设计争论中的 PR 就不适合，因为那场争论需要由你来定夺。

### Claude 会把更大的决定交给你

作为关注过程的一部分，Claude 被要求做小改动，把更大的事情上报给你。比如：

- 要求重新设计某些东西，例如新的 API 或更大的范围
- 它无法解决的安全问题

对于同一个问题，它最多推送 3 次，然后报告尝试过的解决方案。

这大致相当于我们在[验证博客文章](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)中的说法：如果我们反复运行同一个检查，而它连续三轮都失败，那么方法很可能就是错的。

这时，它会把问题上报给代码的作者。

![图 9｜三条命令各自覆盖的环节：/code-review 只负责发现问题、/ship 负责发现并处理、/steward 只负责处理；最终决定始终由你、分支规则和策略文件掌握](https://pbs.twimg.com/media/HX8lMk4a8AA8XbR.jpg)

## 在你的仓库里

当你处理过几个 PR 之后，就会开始注意到一些模式。例如：

- 同一位评审者提出同样的评论
- Claude 必须自己去弄清楚的设置说明
- 不稳定的检查

你可以开始为团队记录这些内容，写进几个文件之一，具体取决于哪个工具需要读取它：

![图 10｜重复出现的内容该写进哪个文件、谁来读取：代码约定写入 CLAUDE.md，评审规则写入 REVIEW.md，应用启动方法写入 verify skill，PR 维护方式写入 steward skill](https://pbs.twimg.com/media/HX8lWHea0AAeyiE.jpg)

![图 11｜四类重复问题对应的文件、读取方和示例规则：租户作用域检查写入 CLAUDE.md、生成文件的 nit 写入 REVIEW.md、启动应用写入 verify skill、lockfile 冲突写入 steward skill](https://pbs.twimg.com/media/HX8laXIa0AA-q5I.jpg)

### 重复的评论变成评审规则

假设一位同事两次要求你确保新查询包含租户检查。如果你使用本地评审，可以把它写进 CLAUDE.md，因为 `/ship` 使用 `/code-review` 进行评审。如果你的仓库启用了 Code Review，那么只用于评审的规则可以写进根目录的 REVIEW.md：

```
# Review instructions

## What Important means here

Wrong results, leaked data or anything that blocks a rollback.
Style and naming are Nit at most.

## Always check
- Database queries are scoped to the caller's tenant.
- New API routes have an integration test.

## Keep it quiet
- Report at most five Nits.
- Skip generated files and lockfiles.
- Behavior claims need a file and line.
```

Code Review 不会读取被评审的 PR 自身的 REVIEW.md 文件。而且只有在默认分支受保护时，它才会遵守某些指令，比如排除路径和限制 nit 数量。

不是每条评论都应该被提升为规则。在我们团队，原则是一个模式必须至少重复出现在 2 个 PR 上，才会被考虑写成规则。然后由一个人来批准添加该规则的 PR。这是一个值得采用的标准。你还应该根据需要删除规则。

### 重复的设置变成 verify skill

如果你发现自己总是告诉 Claude 如何启动应用、如何导航到特定页面，那就把它写下来吧。创建 `.claude/skills/verify/SKILL.md`。它可以放在根目录，也可以放在代码所在目录。

```
---
name: verify
description: Run the web app and exercise a change end to end. Use before committing.
---
```

1. 用 `npm run dev:stack` 启动整套服务。

2. 等待 3000 端口上的 `/healthz` 返回 200。

3. 用预置的测试账号登录。

4. 在浏览器中走一遍改动后的流程并截图。

5. 报告你执行的步骤和你看到的结果。没有这些就不要报告成功。

一定要定制这些命令。

让 Claude 运行几次，并修复任何不稳定的行为。人们会忽略他们不信任的验证。

### 重复的 PR 维护变成 steward 规则

这一条很容易被忽略。本地关注会从你的工作目录读取 `.claude/skills/steward/SKILL.md` 文件，而在 Anthropic 云端运行的 PR Steward 则从默认分支读取它。下面是一个例子：

```
---
name: steward
description: House rules for looking after PRs in this repository
user-invocable: false
disable-model-invocation: true
---
```

- 用 `npm install` 重新生成 lockfile；不要手动编辑它。

- `e2e-nightly` 不稳定。在查找原因之前先重跑一次。

- 推送修复前运行 `npm test` 和 `npm run lint`。

- 关于 API 设计的评论留给作者。

在那个例子里，顶部的两项设置让它不出现在 `/` 菜单里，也不进入 Claude 自动选择的 skill 列表。

steward 文件无法改变关注过程的限制。不过，任何能向该仓库合并的人都可以编辑这个文件，所以审查它的改动时，要像审查任何 CI 改动一样仔细。

如果你的团队之后开启了 PR Steward，那么只要这些指南到了默认分支上，就会在 Anthropic 云端的运行中生效。

## 覆盖团队的所有 PR

### 标准化后 PR 流程

在几个自己的 PR 上运行过 `/ship` 之后，你就会对 Claude Ship 能在团队 PR 上做什么有较好的感觉。本文剩下的部分是为你和管理员对话时准备的，涵盖了应该向他们请求什么，以及如何安全地推广。

要[开始使用](https://code.claude.com/docs/en/claude-ship#who-can-use-claude-ship)，你需要向管理员申请：一个仓库、几位志愿者，以及一段有限的时间，用来在自己的 pull request 上测试 Claude Ship。

1. 提前约定好预算约束。
2. 保护仓库的默认分支。仓库管理员可以设置这项要求，确保任何更新都需要一个有批准（针对最新一次推送）的 PR，并且 Claude GitHub App 不在绕过列表中。
3. 为该仓库启用 Code Review。你 Claude 组织中的管理员角色 Owner 可以启用 Code Review。
4. 以 Manual 模式启用 PR Steward。同一位 Owner 可以启用 PR Steward，使其在有写权限的用户评论 `@claude steward` 时介入，或当作者主动选择开启时自动介入。评论 `@claude stop` 可停止 Steward。
5. 创建一份 observe 模式的批准策略。这个文件和其他文件一样；你可以在自己的 PR 里创建它，但由于合并该文件会为仓库启用 Approvals，请先获得 Owner 的同意。

PR Steward 被设计为不批准、不合并 pull request，所以请确保使用分支保护来要求你在合并前所需的批准。

PR Steward 会读取评审者的评论，并据此执行一些操作。像任何解析文本的 agent 一样，它可以被人说的话愚弄。请确保只在协作者可信的仓库中使用它，并检查 PR Steward 根据不可信用户评论所做出的改动。

### 配置你的第一份批准策略

对于批准策略，Claude Approvals 会从默认分支上的 `.claude/approvals.yml` 文件读取。一份简单的初始策略可以是：

```
# .claude/approvals.yml

version: 1
mode: observe

rules:
- purpose: "A change takes two people."
paths: ["**"]
verdict: { claude: comments, seats: 2 }
advisory: [claude/code_review]

- purpose: "A change to the review rules takes two people."
paths: ["**/.claude/**", "**/REVIEW.md", "**/CLAUDE.md", "**/CODEOWNERS", ".github/**"]
nested: inherit

verdict: { claude: comments, seats: 2 }
```

`seats` 是必须批准的人数，作者可以占据其中一个席位。

这里有一个小陷阱：当关注过程合并了基线分支之后，最新的提交会是一个合并提交，没有人坐在它的「作者」席位上。所以 PR 作者应该评论 `@claude approve`。

当一条规则的 verdict 为 `claude: comments` 时，Claude 不会批准。如果有多条规则匹配，最严格的那条胜出。在 observe 模式下，检查会打印结果，但不会批准。

一定要保留 `advisory` 那一行。一旦策略文件位于默认分支上，Code Review 只会对匹配到点名它的规则的 PR 自动启动，所以没有那一行，你的自动评审就会停止。advisory 评审不会影响裁决，它们按你现有的设置运行。点名 Code Review 的策略可以启动计费的评审，即使 Code Review 在别处处于关闭状态。

如果你想看看在哪些路径上，一份通过的 Claude 评审可以降低所需的条件，可以把 advisory 行换成 override，并相应更新规则的 purpose（例如 “当 Claude 的评审通过时，一人就够，且由 Claude 批准。”）。

```
 override:
      - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }

```

由于 override 也点名了 Code Review，这些 pull request 仍然会自动触发评审。当评审通过时，override 会接管规则的裁决，把它替换为一个席位加上 Claude 的批准。作者可以占据那一个席位，所以检查现在可以报告 Claude 本会批准。但 pull request 中的文字可能会左右 Claude 的评审；一旦如此，这个 override 就会降低该 pull request 所需的条件。

如果有些路径需要始终要求真人批准，把它们放进一条没有 override 的规则里（下一节第 1 步）。在合并之前告诉预算负责人，因为这样配置的策略会在你每次推送时启动计费的 Code Review，即使在 observe 模式下也是如此，不管你原有的 Code Review 设置如何。

你也可以为像「这个 PR 与迁移有关吗？」这样的问题构建自己的分类器。[自定义分类器](https://code.claude.com/docs/en/approvals-classifiers#add-a-custom-classifier)位于默认分支的 `.claude/classifiers/<name>/def.yml`，每次运行都会计费，即使在 observe 模式下也是如此。开始时先专注于路径和 Code Review 的结果。

### 监控并过渡到强制执行

我们团队自己的内部提交关口也使用了与 observe 模式相同的流程。它会在 observe 模式下记录它本会做出的决定，这样我们可以在强制之前分析误报。你会在 Claude Approvals 检查和相关评论中看到这些决定。

请记住，只有当你真正监控时，observe 模式才有价值。在运行一两周之后，回顾已合并的 PR，看看这些决定与你的评审者的行为相比如何。

一旦你添加了 override，前两行就会生效。

![图 12｜「如何处理观察到的裁决」对照表：策略说本应批准而评审者无额外补充时保留规则；评审者有疑问或要求修改时，视情况加路径规则、修正 REVIEW.md 或缩小规则范围](https://pbs.twimg.com/media/HX8l5xYbsAAkNej.jpg)

![图 13｜走读三个示例 PR（修复文档链接、计费按比例变更、收紧 REVIEW.md 的 nit 上限）在 observe 模式下的裁决：哪条规则做出决定、评审者实际怎么做、以及接下来该怎么调整](https://pbs.twimg.com/media/HX8mBBna8AAXacN.jpg)

走一遍几个示例 PR。你会怎么决定？是哪条规则做出的决定？你会改什么？最需要关注的是第二行，在放宽任何规则之前先修复那些问题。

强制执行前需要知道一件事：Claude 的批准在 GitHub 上算作真实的批准。如果某个 ruleset 只需要一个批准，Claude 的批准单独就够了。所以请把你的策略和分支规则放在一起读。

如果你使用自动合并，并且有只有作者才能满足的策略（像上面的 override），就可能出现没有任何人操作就自动合并的 PR。请为每条路径明确决定这是否可以接受，并把它写下来。

然后按这个顺序锁定：

1. 对于始终需要第二双眼睛的路径，使用一条不带 if 或 override 的规则。没有任何分类器结果可以覆盖它，而且 `nested: inherit` 会把它带入拥有自己策略的子目录。

```
- purpose: "Auth, billing and CI take a person who isn't an author."
    paths: ["src/auth/**", "src/billing/**", ".github/**"]
    nested: inherit
    verdict:
      claude: comments
      seats: [{ count: 1, from: [humans, "!pr/authors"] }]

```

2. 移除 `mode: observe` 并合并。现在只要规则说 Claude 可以批准，Claude 就能批准。
3. 大约五分钟后，在仍开启的 PR 上评论 `@claude approvals rerun`，让过时的结果被清理掉。重跑可能会再次为分类器计费。
4. 请仓库管理员把 Claude Approvals 检查设为必需，并选择 Claude app 作为其来源。在那之前，无论检查结果如何，你的 PR 都可能被合并。

Claude Ship 和本地命令使用 AI，它们可能漏掉 bug、安全问题和其他问题，所以请保留你现有的所有测试、扫描器和评审者。

## 本周可以尝试的事

我想明确一点：在 Claude Code 团队，调用 agent 的人对改动负责。就好像这些代码是他们自己敲出来的。

你的团队仍然应该对 PR 的范围、设计、证据以及何时可以合并的规则负责。记住这些原则，你可以从这些地方开始：

1. 今天：在当前分支上运行 `/code-review`。记下它哪里判断错了、哪里漏掉了。
2. 下一个 PR：在你能信任所有有权合并的人的仓库里，试试 `/ship`，并留在旁边观察。在另一个终端和 git 检出目录中，对已经存在的 PR 试试 `/steward`。
3. 到周五：把你重复最多的那条规则写成一个小 PR，放进 CLAUDE.md、REVIEW.md 或某个 skill 中。提交请自己来做，因为 `/ship` 不会提交规则文件。把这个 PR 和示例 observe 模式策略分享给团队。

如果你这么做了，我很想知道哪个规则文件最有影响力，以及你选择把哪些任务留给自己。

![图 14｜原文结尾的 Pangram 检测结果：Mostly Human-Written，AI 16%，AI-assisted 0%，Human 84%](https://pbs.twimg.com/media/HX8u0iLaAAAT0-F.png)
