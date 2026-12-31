---
title: "Claude Code Mods 入门"
date: 2026-12-20T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "Claude Code Mods", "插件", "AI Agent"]
extra:
  source: https://x.com/addyosmani/status/2115326629488824753
  hostname: x.com
  author: Addy Osmani
  original_title: "Getting started with Claude Code Mods"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是一份面向 Claude Code Mods 的完整入门指南：作者先解释 mods 在技术上是「与插件打包在一起的 hooks」，可以观察、改写或应答 Claude Code 会话中的事件，或渲染自定义界面；接着用一个从零提示生成的 Token Weather 示例演示如何让 Claude 直接编写、迭代和持久化 mod，再以 Blast Radius 与 Replay Theater 两个更复杂的示例展示安全网与回放能力，并介绍发布、安装与安全注意事项及社区作品。对 AI 研发效能团队最有价值的，是把 mods 视为「让 Claude 自己扩展自己的工作台」的具体路径：用事件 hook 收紧验证与安全回路，把日常重复的可观测性做成界面和交互。

需要重新测量的是文中与产品 API 和权限行为绑定的细节：例如 mods 的 API 可能随版本变化、`~/.claude/dev-mods/<session-id>/` 的清理与持久化方式、`claude plugin validate` 的校验内容、Blast Radius 对命令文本的解析边界（拼接、别名和脚本可绕过），以及社区插件的第三方代码安全风险。它们对应当前版本的 Claude Code，迁移到其他团队或环境时应重新验证版本、权限模型与代码来源。

**出处：** X（Twitter）长文，作者 Addy Osmani，2026 年 10 月 28 日（香港时间）。本文为全文中文翻译，覆盖原文全部章节、列表、代码块、嵌入推文与图注；含封面、6 段视频/动图与图 1–5，图片与视频均引用原文托管地址，图内文字保留英文。

原文链接：[Getting started with Claude Code Mods](https://x.com/addyosmani/status/2115326629488824753)

![封面｜Claude Code Mods 入门](https://pbs.twimg.com/media/HVr9iXNbIAAB7Yn.jpg)

[Mods](https://code.claude.com/docs/en/plugins/mods/overview) 几周前在 Claude Code 中发布，我分享这份指南，帮你更容易地上手它们。

Mod 是你在 Claude Code 会话内运行的小型 JavaScript 或 TypeScript 文件。它们让你可以对事件作出反应、修改 Claude Code 的行为，或在终端和桌面应用中渲染你自己的界面。下面是 Lydia 做的一个约 3 分钟的 mods 介绍视频：

> **嵌入推文｜Lydia Hallie ✨**（2026 年 10 月 2 日）
>
> 有人问 mods 到底是什么，这里做一个快速走查！它们其实只是带有一些特殊函数的插件，让你的代码能像中间件一样在 Claude Code 里运行。
>
> （别担心，你直接让 Claude 帮你写就行 😛）
>
> [查看原推文](https://x.com/lydiahallie/status/2106127556491821499)（[视频](https://video.twimg.com/amplify_video/2106127176919666688/vid/avc1/1920x1080/VC0PxO6Vri-vG8Dq.mp4?tag=29)）

我最喜欢 mods 的一点是，无需学习它们的 API 就能创建。运行 `claude`，描述你想让它创建的 mod。在 Claude 写文件时批准，在被询问是否启用热重载时说是，然后你的 mod 就会在回合结束时显示出来。

在这份指南里，你会看到 mods 能力的高层概览，以及如何提示 Claude Code 创建一个 mod。你还会学到如何持久化、分发和安装你自己的 mod。顺便说一句，也有一份[更偏代码](https://claude.dev/blog/getting-started-with-claude-code-mods/)的版本文档，不过你也可以直接让 Claude 帮你构建 mods。

虽然 Claude Code 已经让你能自定义很多行为，比如配置设置、权限策略、斜杠命令、skills 和状态栏，mods 让你能做得更多。有了 mods，你可以修改或覆盖 Claude Code 的行为，或渲染你自己的自定义界面。大家已经在玩着构建各种 mod 了，包括多人在线 Doom！

> **嵌入推文｜Jarrod Watts**（2026 年 10 月 2 日）
>
> Claude Code 刚刚发布了 mods……
>
> 我做了一个 mod，能在 Claude 忙的时候把你连到一个多人在线 Doom 服务器。
>
> 对局里的其他每一位玩家，都是一个正在等自己 Claude 跑完的人。
>
> [查看原推文](https://x.com/jarrodwatts/status/2105858869482471602)（[视频](https://video.twimg.com/amplify_video/2105852510845992960/vid/avc1/1794x1080/SYtrkQypsElRMMLJ.mp4?tag=29)）

那挺酷的。有了 mods，你可以为自己的工作流量身打造体验：创建你持续监控的常驻显示，为危险命令加一道安全网，按你更喜欢的阅读方式设计自己的 diff 渲染器。

在我们的演示中，先从 **Token Weather** 开始，它会在提示框上方逐回合显示上下文窗口的天气预报。然后我们看两个更复杂的 mod：**Blast Radius** 和 **Replay Theater**，进一步探索 mods 的可能性。

如果你想随时查看这三个 mod 的完整代码，可以在 [anthropics/claude-code-playground](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods) 找到它们。

![视频 1｜Mods 演示：Token Weather、Blast Radius 和 Replay Theater](https://pbs.twimg.com/amplify_video_thumb/2115184658090721280/img/r8ZEWJu4urdi0gI8.jpg)

视频：[点此观看 MP4](https://video.twimg.com/amplify_video/2115184658090721280/vid/avc1/1280x720/FLkNYznmq3ZSkdkU.mp4?tag=29)。

## Mods 如何工作

从技术层面看，mod 是与插件打包在一起的 hooks。每个 hook 能看到会话内发生的所有事件，例如工具调用发生时、提示提交时、回合开始和结束时、会话开始和结束时、斜杠命令执行时，以及 UI 任一部分的每次渲染。

Hooks 像中间件一样串联。当一个事件发生时，它先经过你的 hook，再经过其他插件，最后到达 Claude Code 并执行其默认动作。

![图 1｜hook 链示意图——事件依次经过你的 hook、其他插件，然后进入 Claude Code，结果再沿原路返回](https://pbs.twimg.com/media/HVrxH0sb0AAoktz.jpg)

当事件发生时，一个 hook 可以做三件事之一：

- **观察（Observe）：** 允许事件继续并观察结果。例如，hook 可以在每次文件被修改时记录日志，或在每个回合后拍快照。

- **改写（Rewrite）：** 为后续 hooks 改变事件。例如，hook 可以往提示里加文字，或改变工具调用的输入。

- **应答（Answer）：** 自己处理事件，使默认行为不执行。例如，hook 可以拒绝一次工具调用，或回答一个命令。

这些术语有助于思考一个 mod 在做什么，以及怎样向 Claude 提需求：「拒绝这类命令」是应答，而「每回合结束后拍快照」是观察。

**Mods 与 settings hooks 有何不同**

[Settings hook](https://claude.com/resources/articles/how-to-configure-hooks) 是每次事件发生时会运行的一条 shell 命令。Mod 只加载一次进入会话，并维护自己的状态和 UI，可以响应事件进行更新。Mod 还可以回调 Claude Code。例如，它可以打开一个 pane、启动一个进程，或注册一个模型可调用的斜杠命令或工具。

我们用 mods 实现了 Claude Code 自身的一些功能，比如 AGENTS.md 支持和 `/diff` pane。代码和测试可以在公开的 [anthropics/claude-code](https://github.com/anthropics/claude-code) 仓库的 mods/ 目录中找到。

## 编写你的第一个 mod：Token Weather

Token Weather 在每个回合结束后告诉你上下文窗口有多满：它在提示框上方的条带中显示一行，包含一个天气图标和已使用的上下文窗口百分比。它还会显示上下文窗口已用了多少 token、一张展示最近几个回合上下文窗口变化的小型图表，以及上一个回合新增了多少 token。

![图 2｜按上下文使用量排列的 Token Weather 预报表](https://pbs.twimg.com/media/HVrx1v4aUAAeZfp.jpg)

下面是这个 mod 实际运行的演示。终端会话显示读入的文件越来越多，条带的颜色从 ☀ Clear 变为 ☂ Showers，再变为 ☇ Storm：

![视频 2｜Token Weather 三个回合：18%、67%、81%](https://pbs.twimg.com/amplify_video_thumb/2115184832108179456/img/p0iVnKYZEm_AaL1V.jpg)

视频：[点此观看 MP4](https://video.twimg.com/amplify_video/2115184832108179456/vid/avc1/1280x720/FERcu2hoQoUFXebR.mp4?tag=29)。

**告诉 Claude，然后看 Claude 构建它**

Claude Code 内置了创建 mods 的方式，所以你只需描述想要怎样的 mod，Claude 就会为你做出来。启动一个 `claude` 会话，把下面的内容粘贴进去：

```
Make me a Claude Code mod called token-weather: a live forecast of my context window, shown in the band above the prompt.

What it should show, on one line:

A weather icon and word for how full the context window is: 

under 25% ☀ Clear (yellow), 
25–49% ☁ Cloudy (cyan), 
50–74% ☂ Showers (blue), 
75–89% ☇ Storm (magenta), 
90% and up ↯ Compact soon (red).

The percentage used, then the tokens used out of the window, like "134.4k / 200k".

A small chart of the last 12 turns, drawn with ▁▂▃▄▅▆▇█.

How much the last turn added, like "▲ +98.3k last turn".
It should update after every turn.
```

（提示词译文：帮我做一个叫 token-weather 的 Claude Code mod：一个关于我上下文窗口的实时天气预报，显示在提示框上方的条带里。它应该在一行里显示：一个天气图标和词语，表示上下文窗口有多满——低于 25% ☀ Clear（黄色），25–49% ☁ Cloudy（青色），50–74% ☂ Showers（蓝色），75–89% ☇ Storm（品红），90% 及以上 ↯ Compact soon（红色）；已使用的百分比，接着是窗口内已用 token 数，比如 "134.4k / 200k"；最近 12 个回合的小图表，用 ▁▂▃▄▅▆▇█ 绘制；上一回合新增了多少，比如 "▲ +98.3k last turn"。它应该在每个回合后更新。）

在 Claude 写文件时批准，然后在 Claude Code 询问是否为会话启用热重载时回答是。回合结束时，条带会出现在提示框上方。

你会注意到，这段提示从未提到事件、状态或 API。它只说你想看到什么。Claude Code 自带一份编写 mods 的指南，所以它已经知道怎么做：状态放在哪里才能在重载后不被清掉、怎么用 `claude plugin validate` 检查插件、该 hook 哪些事件。

改一下「它应该显示什么」那部分，它就是你的 mod，而不是我们的。

**通过提问来迭代**

从那以后你可以随时改东西，不需要重启。要求「让 Storm 从 70% 开始」或「在末尾加上美元成本」，条带就会在你眼前更新。对我来说，这个快速循环正是 mods 大部分乐趣所在。

如果某个 mod 的视觉元素消失了，运行 `claude --debug`，找一行说某个 hook 返回了无法通过校验的树（a hook returned a tree that does not validate）的日志。

API 可能在不同版本之间变化。Claude Code 加载一个 mod 时，会把适用于你的构建的类型声明写进该 mod 的 `.claude-plugin/types/` 文件夹，所以请以这些作为你这个版本的参考。

**让它留下来**

以这种方式构建的 mod 只在当前会话中加载，它的文件夹之后会被清理。要保留它，把文件夹从 `~/.claude/dev-mods/<session-id>/` 复制出来，然后像安装任何其他插件一样安装它——下一节会讲。

如果你想看最终成品的示例，可以在 anthropics/claude-code-playground 中查看 [完整的 Token Weather mod](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/token-weather)。

## 发布与安装 mods

Mods 就是 Claude Code 插件，所以发布和安装它们与任何其他插件相同。发布一个 mod，只需把它放进 GitHub 仓库并在里面包含一个 marketplace 文件；这会让它成为你可以发布到的 marketplace，你可以用平常的方式推送更新。

要安装一个 mod，在 Claude Code 里使用三条命令：

- `/plugin marketplace add` 那个 GitHub 仓库（例如 `your-org/my-mods`）

- `/plugin install` 该 marketplace 中的 mod 名字（例如 `token-weather@my-mods`），然后选择一个 scope

- 如果 mod 没有自己启动，执行 `/reload-plugins`

如果你愿意，也可以把 mod 作为插件加入 Claude 目录；在 [claude.ai/directory/manage](https://claude.ai/directory/manage) 提交它，这样无需链接到你的仓库就能被找到。

**安全**

Mods 是在你本地机器上、以你的权限在 Claude Code 内运行的代码。Mods 没有沙箱：它们可以读取你的文件和密钥、启动进程、发起网络请求并批准工具调用。Mods 由其作者编写，而不是 Anthropic。

像对待任何软件包一样，阅读源码，只安装来自你信任的人的 mods。要在安装前查看一个 mod hook 了什么、调用了什么，在它的文件夹上运行 `claude plugin validate`。

## 另外两个示例

到目前为止，Token Weather 只涉及观察和渲染。接下来的两个 mod 涉及事件、panes 和用户交互。你可以在 anthropics/claude-code-playground 中看到两者的完整代码：[Blast Radius](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/blast-radius) 和 [Replay Theater](https://github.com/anthropics/claude-code-playground/tree/main/claude-code/mods/replay-theater)，各自都有解释其制作方式的 README。

**Blast Radius：预览危险命令会做什么**

Blast Radius 会拦截 Claude 发给 Bash 的潜在危险调用（例如 `rm -rf`、`git reset --hard`、`git clean`、强制推送、数据库迁移），并计算它们会产生什么影响。会打开一个 pane，上面有 **Proceed** 或 **Cancel** 按钮。

- 按 2，Claude 会收到一个带原因的拒绝。

- 按 1，命令照常运行。

![视频 3｜Blast Radius 演示](https://pbs.twimg.com/amplify_video_thumb/2115184950156935168/img/Ke4mQSOtbKlRVJel.jpg)

视频：[点此观看 MP4](https://video.twimg.com/amplify_video/2115184950156935168/vid/avc1/1280x720/1lHTCY1log1mE3bK.mp4?tag=29)。

实际上，这就是前面说的「应答」动作。Blast Radius 用每个工具的 dry run 输出（例如 `git status --porcelain`、`git clean -n`）汇编报告。它等待按钮按下，如果你按 Esc 就取消。

如果终端足够宽，pane 会停靠在对话记录的旁边。如果不够宽，Blast Radius 会把报告渲染在提示框上方。同一时间只有一个 mod 能使用那条带，所以如果另一个 mod 占着它，按钮可能不会出现，命令会在 10 分钟后被拒绝。

![图 3｜在 120 列宽下，Blast Radius 在提示框上方的条带中渲染 git reset --hard 报告](https://pbs.twimg.com/media/HVqlmfGagAAWV1g.jpg)

把这想成一张安全网，而不是真正的防火墙。它读的是命令文本，所以 `$(…)`、别名以及调用 `rm` 的脚本都能绕过去。如果你想要硬性拦截，使用 permission rules。

**Replay Theater：在回合结束时回顾发生了什么**

当一个回合运行时，Replay Theater 会观察所有 Edit 和 Write 调用，看哪些文件变了、变成了什么。回合结束时，你会在提示框上方看到一条消息，告诉你回放可用。输入 `/replay`（或按 ctrl+x，然后按 Tab 聚焦条带，再按 r），你会看到显示每次编辑差异的 pane。它会有一个步骤编号列表，以及 **Prev**、**Next** 和 **Close** 按钮。

![视频 4｜终端——5 次编辑、3 个文件之后出现的回放提示](https://pbs.twimg.com/amplify_video_thumb/2115185125340405760/img/kyIylh1kOXTfZXx5.jpg)

视频：[点此观看 MP4](https://video.twimg.com/amplify_video/2115185125340405760/vid/avc1/1280x720/2y3B73hrqsR-JGuf.mp4?tag=29)。

它从不阻塞或影响编辑，只是观察。

每个回合有自己独立的回放，子 agent 的编辑也包含在主回合的回放里。pane 放在哪里取决于空间：全屏时停靠在右侧，80 列宽时内联在提示框上方。

![图 4｜在 80 列宽下内联显示在提示框上方的回放](https://pbs.twimg.com/media/HVrzOgNagAAk0GT.png)

## 我喜欢的一些社区 mods

你可以想象，自发布以来出现了许多我绝不会想到的创作。这里只列几个我最喜欢的。

Daniel Avila 的 **Stack viewer**。一个 `/stack` mod，显示 Claude Code 会话里所有已安装和可用的工具：skills、子 agent、命令、hooks、MCP 服务器、插件。查看帖文里的视频和安装说明。

> **嵌入推文｜Daniel San**（2026 年 10 月 21 日）
>
> 每个 Claude Code 用户都需要安装 /stack……说真的！
>
> 收藏这条帖子，之后试试
>
> /stack mod 会显示 Claude Code 里已安装和可用的一切：
>
> Skills、子 Agent、命令、Hooks、MCP 服务器、插件、设置和输出样式
>
> 一切按作用域组织：Enterprise、User、Project、Plugin、CLI flags
>
> 它会执行一次完整扫描，并在交互面板中显示结果；在面板里你能看到哪些已激活、哪些被禁用，以及哪些组件正被其他组件覆盖
>
> 你终于能更好地理解为什么你的 Claude Code 会话消耗这么多 token，以及为什么 Claude 会以这种方式行事
>
> 你还可以探索 Claude Code 自带的所有内置命令、skills 和子 agent，包括一些官方文档里都没提到的！
>
> 用下面的命令安装：
>
> `npx claude-code-templates@latest --mod ui/stack-viewer`
>
> [查看原推文](https://x.com/dani_avila7/status/2113026278504755415)（[视频](https://video.twimg.com/amplify_video/2113023887894024192/vid/avc1/3386x2160/znH2BgE9jsrhojNq.mp4?tag=29)）

pro-vi 的 [cc-stretch](https://github.com/pro-vi/cc-stretch)。Claude Code 的 Stretchtext mod。当 Claude Code 回应时，它会简短回应，你点击的任何链接短语都会展开到完整长度。这是古老超文本概念的一种漂亮现代表达。

![视频 5｜cc-stretch：点击链接短语即展开为完整文本](https://pbs.twimg.com/tweet_video_thumb/HVrznQRaoAAAhyr.jpg)

视频：[点此观看 MP4](https://video.twimg.com/tweet_video/HVrznQRaoAAAhyr.mp4)。

halluton 的 [Mindful Claude](https://github.com/halluton/Mindful-Claude)。当 Claude 开始工作时，你会在提示框上方看到一个动画，帮你深呼吸。它还被一篇 [XDA 文章](https://www.xda-developers.com/tried-claude-code-mods-now-waiting-for-it-to-finish-is-actually-fun/) 报道过。

![视频 6｜Mindful Claude：Claude 工作时在提示框上方播放深呼吸动画](https://pbs.twimg.com/tweet_video_thumb/HVrzwY5aUAAPsiZ.jpg)

视频：[点此观看 MP4](https://video.twimg.com/tweet_video/HVrzwY5aUAAPsiZ.mp4)。

Federico Viticci 的 [RemCTL](https://github.com/viticci/remctl)。一个 Apple Reminders 的命令行工具和 Claude Code 插件。Today mod 会在提示框上方显示你今天的提醒事项。

![图 5｜RemCTL 的 Today mod 在提示框上方显示今天的提醒事项](https://pbs.twimg.com/media/HVrz5TZaYAA8Svs.png)

## 你会 mod 什么？

这里的三个演示都始于一个简单的问题：*我还有多少上下文？即将运行什么命令？Claude 刚刚改了什么？你的*问题很可能和我的不同，你的 mod 也会不同。

按照 Token Weather 演示里的同样流程：告诉 Claude 你想看到什么、在什么条件下，把实现细节留给 Claude。下面还有一个游戏 mod 和几个更多链接，祝你玩得开心！

> **嵌入推文｜Boris Cherny**（2026 年 9 月 14 日）
>
> Claude Mods 正在陆续上线。已经有人做出了一个 Claude 里玩俄罗斯方块的 mod 🤯
>
> 查看 issue 里的最新社区更新、技术细节和更多酷炫演示
>
> https://github.com/anthropics/claude-code/issues/91870#issuecomment-5666255143
>
> [查看原推文](https://x.com/bcherny/status/2099551291601248485)（[动图](https://video.twimg.com/tweet_video/HSMaUpXbwAAvdSL.mp4)）

**分享你的 mod！**

一旦你开发出一个日常使用的 mod，请花点时间发一段它运行时的视频，让其他开发者看到能做什么。（你也可以把插件加到 marketplace 并分享链接。任何喜欢你的 mod 的人都能用几条简单命令安装它。）

我们迫不及待想看到你构建的东西！
