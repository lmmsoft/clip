---
title: "你大概还在给 Claude 过度提示"
date: 2026-12-20T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "提示词", "AI Agent", "子 Agent"]
extra:
  source: https://x.com/addyosmani/status/2115688494865465370
  hostname: x.com
  author: Addy Osmani
  original_title: "You're probably overprompting Claude"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是一篇面向 Claude Code 日常使用的精简实践笔记：作者认为新模型需要的提示比大多数人的习惯少得多，给出了单条提示「清晰目标 + 验证方式」的写法，并围绕 Opus 5.5 展开讨论了删减旧指令、少用不必要的子 agent、云端会话、并行会话与 Projects 管理、以及自动化代码评审等做法。对 AI 研发效能的直接启发是：把复杂度从提示词和流程里拿掉，先测量模型真正需要什么；个人或团队可以把其中的做法直接用到自己的 CLAUDE.md 与工作流里。

需要重新测量的是文中一切与产品行为和团队数据相关的数字与判断：例如 Claude Code 系统提示词移除超过 80% 后编程评测无可测量下降、官方对 auto mode 的默认设置、Projects 的公开测试状态与配额等。它们来自作者所在团队在特定模型版本下的实践，产品和模型会变化，迁移到其他团队时应按自己的仓库、模型配置和权限方案重新验证。

**出处：** X（Twitter）长文，作者 Addy Osmani，2026 年 10 月 29 日（香港时间）。本文为全文中文翻译，覆盖原文全部段落与图注；含封面与图 1–3，图片均引用原文托管地址，图内文字保留英文。

原文链接：[You're probably overprompting Claude](https://x.com/addyosmani/status/2115688494865465370)

![封面｜你大概还在给 Claude 过度提示](https://pbs.twimg.com/media/HVxuqqUagAA_bVB.jpg)

**更新的模型需要的提示比我们大多数人现在还在写的要少。**

对于 [Opus 5.5](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/)，试着只给 Claude 一条提示：写清你想做什么这个**明确目标**，以及 Claude 应该如何**验证**自己已经达成目标，然后让它自己去干。先用 `/effort medium`，再按需调整。

如果你还不清楚自己想做什么，让 Claude 来采访你，直到它能写出一份规格说明。然后开一个新会话，用那份规格说明去构建你想要的东西。

![图 1｜一条提示包含一个清晰目标和验证完成的方法：Claude 工作、检查运行，未通过就继续，通过后汇报结果，并让它展示执行的命令与输出](https://pbs.twimg.com/media/HVxsQYpbEAES48q.jpg)

Claude 在认为自己完成时会自己停下来。

如果它能执行某种按通过/失败或以某个要超越的数字来判定的检查，并且能读到检查报告，那么 Claude 就能自己继续，不需要你在旁边盯着。

对于长时间运行的后台任务，你可以用 `/goal` 指定一个条件，让另一个模型在每一轮之后检查它。

最近版本的 Claude Code 还把 auto mode 设为交互式终端会话的默认起始模式。在这种模式下，由一个分类器来分析 Claude 的动作，而不是依赖通常的权限提示。这并不保证行为一定安全——盲目批准每一个提示也一样不保证。当 Claude 汇报结果时，让它给你看执行的命令和输出，或者截图。

**对于 Claude Opus 5 和 Claude Fable 5 这样的模型，超过 [**80% 的 Claude Code 系统提示词**](https://x.com/trq212/status/2080710971228918066) 被移除了，其编程评测没有出现可测量的退化。**

当像 Opus 5.5 这样的新模型发布时，你可以对自己的指令做同样的实验：先删掉一些，然后只把模型漏掉的部分加回来。`/doctor prompt-audit` 命令会标出那些为旧模型写的指令。

![图 2｜左侧：Claude Code 系统提示词中有超过 80% 被移除，编程评测没有可测量的下降，只保留底部少量内容；右侧：对自己的指令重复同样实验——先删掉一些，看它漏了什么，只把漏掉的加回来——并在每个新模型发布时重复；/doctor prompt-audit 会标出为旧模型写的指令](https://pbs.twimg.com/media/HVxshHaaUAAHco5.jpg)

另一个减少你自己工作量的领域是[子 agent](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)。

Claude 会自己委派给它们，所以你很少需要主动要求。只在做实质性的、独立的工作时才要求，比如长时间的审计或迁移，Opus 5.5 可以把这类工作分给并行的子 agent。对于小任务，子 agent 会成倍增加成本和延迟。子 agent 可以并行处理工作或提供第二意见，但默认情况下，它们不会让事情变得更聪明。

对于你自己构建的 agent，据我观察，一个带 skills 的单一 agent 在质量上常常能胜过子 agent 架构，而且成本和延迟通常更低。

如果你想合上笔记本，就用 [Claude cloud sessions](https://claude.dev/blog/claude-code-in-the-cloud/)。可以从 claude.ai/code、Claude 应用或通过 `claude --cloud` 启动一个。云端会话运行在一台独立虚拟机里，用的是你仓库的一份全新克隆，所以开始前务必先把提交推送上去。你可以在手机上查看进度，回答会话提出的问题，然后审查 diff 并开 PR。如果任务需要只有你机器上才有的资源，就让会话留在本地。

只有当单个会话能在没有你的情况下完成时，并行会话才划算。如果你在 Claude Code 里使用 [Projects](https://code.claude.com/docs/en/claude-projects)，我想你会觉得它们非常有用。没有 project 时，你就是多个会话的管理者，必须自己跟踪每个会话在做什么，以及哪些已经完成。

![图 3｜左侧无 project：你要自己追踪每一个会话，每个会话状态都是问号；右侧有 project：一个长期运行的聊天替你运行所有线程，并显示哪些已完成、PR 已就绪或需要你输入](https://pbs.twimg.com/media/HVxs35AboAA87A4.jpg)

Project 是一个长期运行的聊天，它会替你完成大部分项目管理：当问题和任务出现时，把它们贴进去，Claude 会为每个任务创建一个单独的线程（通常是一个云端会话）并并行运行。你只需要提供一次指令，它们就会应用到所有新线程。Overview 会显示哪些任务已经完成、哪些 PR 已就绪，以及哪些正等待你的输入。

Projects 正在 Pro 和 Max 上[公开测试](https://x.com/ClaudeDevs/status/2100633571543367691)，所以你也许还没有，但希望很快就能用上！

审查依然重要。不过在 Claude Code 团队里，大部分阅读已经自动化了：大多数变更在交给人看之前，至少会被 Claude 审查并修复一次。

你可以在 Team 和 Enterprise 方案中使用 [Code Review](https://claude.dev/blog/solving-code-review-at-anthropic/)，或者用更轻量的 `/code-review`，它会在一个没看过对话的子 agent 里审查你的 diff。你也可以干脆开一个新会话。如果这么做，把规格说明给它，并告诉它忽略风格上的问题。

**每隔几个月，审视一下你的工作方式，确保你没有在按照旧模型的工作方式来给自己搭流程。**
