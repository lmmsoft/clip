---
title: "我如何用 Claude Code 构建应用｜中文全译"
date: 2026-12-15T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "AI 编程", "AI Agent", "工作流"]
extra:
  source: https://x.com/addyosmani/status/2132737146096353512
  hostname: x.com
  author: Addy Osmani
  original_title: "How I use Claude Code to build apps"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是一份来自一线的 Claude Code 工作流长文：作者用一个完整的圣诞滑雪小游戏，演示 10 条可迁移的实践——把任务整包交给模型、用协调者会话拆分线程、把应用改造成 agent 可验证的样子、用 artifact 做品味决策、控制子 agent 的上下文、用 TLA+ 检查状态机、把工作交给云端、本地会话当收件箱、主动管理上下文压缩，以及让 Claude 自己扩展和自动化自己的工具链。对 AI 研发效能团队最有价值的，是「验证循环」与「应用必须可被 agent 使用」这两个贯穿全文的底层思路。

需要重新测量的是文中所有成本与速度数字：36 次试玩约 10 秒、每帧渲染一到三秒、60 个线程做网站、TLA+ 写出 18 行模型并复现问题等，都来自作者个人的项目、模型版本和云端/本地配置，并非通用基准；迁移到其他团队时应按自己的仓库、工具与模型重新测试。

**出处：** X（Twitter）长文，作者 Addy Osmani，2026 年 12 月 15 日（香港时间）。本文为全文中文翻译，覆盖原文全部章节、列表、代码块与图注；含封面、1 段预告片视频与图 1–17，图内文字保留英文。原文中的图片与视频已保存到本条目目录。

原文链接：[How I use Claude Code to build apps](https://x.com/addyosmani/status/2132737146096353512)

![封面｜我如何用 Claude Code 构建应用](HZjIR-4bkAAiObf.png)

**TL;DR：大胆一点。挑一个你觉得对 Claude 来说太大的任务，把整个都交给它。然后给 Claude 一套能验证自己工作的办法，比如让它运行应用并亲自试玩。当 Claude 卡住时，问它缺了什么并补上，这样下次它就能在没有你的情况下走得更远。**

我刚用 Claude Code 做了一个圣诞主题的单板滑雪游戏，叫 [Shred The Halls](https://claude.ai/artifact/ACwVjAUcdEe4EzqNKdE4YD)。我想借这个机会，带你走一遍我用 Claude 构建应用的方法之一。希望其中一些建议对你有帮助。

![视频｜Shred The Halls 预告片封面](5DAwfJqOLhN_A0DX.jpg)

视频：Shred The Halls 预告片，[点此观看 MP4](H__-yPjoLoEaTvy6.mp4)。

在游戏里，你扮演 Claude Code 的吉祥物 Clawd，从阳光明媚的山顶一路滑下，跳过行驶中的火车，在冰洞里滑杆，最后降落在极光下的村庄，全程都在一个浏览器标签页里完成。

![图 1｜Clawd 正挂在「Clawdcopter」上。屏幕里是真正的 Claude Code，玩法也是真正的游戏。](HZjAkvybEAAvRat.jpg)

对我来说，这个游戏最酷的地方是 Claude 给了自己玩它的能力。这是我[验证](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)循环的一部分。

为了写这篇文章，它沿着山滑了 36 趟，总共用时约 10 秒，并发现四名骑手里有两位只要一直按住上方向键就能赢下比赛。通常我得自己发现这一点，然后再发第二条消息。

如果一个会话需要每五分钟给一次提示，你可以同时跑两三个。如果一天只需要打断几次，你可以同时跑几十个。所以每当我确实需要介入时，我会问自己：「Claude 刚才缺了什么？」然后在下次尽力补上。

下面是 10 条技巧，适用于终端和桌面应用、本地和云端。我会拿这个副业项目举例，因为我可以分享其中的全部内容。我们团队里每个人的工作流都略有不同，所以请挑对你有用的部分。

## 1. 大胆一点，要它交付整个成品

大多数人只让 Claude 做它实际能做的其中一小部分。

我之前写过如何[更有野心](https://x.com/addyosmani/status/2128026328871952420)地使用 agent。模型还比较弱的时候，我们学会了把工作拆成小块，这个习惯一直延续到现在。Shred The Halls 有四名骑手、三种模式和三公里长的雪山。但我不会为此来回往返 50 次，而是从一段这样的提示开始：

```text
Build a 3D Christmas snowboarding game where I can ride as Clawd.
Start on a sunny summit and finish in a village under the northern
lights. Carving should feel fast and big jumps should feel huge. It
has to work on my phone. Play it yourself, then cut me a trailer.


Keep in mind that I need this to have an incredibly high bar for
detail and quality. I want the sound effects and the music to be
amazing.
```

（译文：做一个 3D 圣诞单板滑雪游戏，我可以扮演 Clawd 滑行。从阳光明媚的山顶出发，在极光下的村庄结束。刻滑要感觉很快，大跳要感觉很大。必须在手机上能玩。你自己先玩一玩，然后帮我剪一个预告片。

请记住，我对细节和质量的要求标准极高。我希望音效和音乐都特别棒。）

注意这里面没有提任何框架或物理引擎。

提示词只描述「玩起来是什么感觉」，而一种感觉是由许多细小决策组成的。当你从最大的跳台飞出时，游戏会减速到大约一半，镜头拉远，音乐变闷。当你把优先级告诉 Claude 时，它就能自己做出这类决定。同样的方法也能用在已有 10 年历史的代码库里：

```text
Checkout feels slow on cheap Android phones. Find out why and get it
under two seconds without changing the payments API. Send me a
recording of before and after.
```

（译文：在便宜的 Android 手机上，结账流程感觉很慢。找出原因，在不改支付 API 的前提下把它降到两秒以内。给我一段改造前后的录屏。）

我喜欢在提示里要求录屏，因为这样 Claude 就必须真正使用应用来录制。

举例来说，Shred The Halls 的预告片用的是真实游戏的物理和渲染。所以不真正跳过那列火车，你就不可能拍出跳过火车的镜头。

我还会尝试要求超出你认为可能的东西。构建 Shred The Halls 时，我告诉 Claude，等它完成后，我想让它把游戏再提升 5–10 倍。拿一个你觉得不错、但本可以更好的东西试试：

```text
this page is fast, but I think there's a 10x speedup we've missed. Go
find it. Don't change the core functionality of the app and show me
the before/after timings
```

（译文：这个页面已经很快了，但我觉得我们漏掉了一个 10 倍的提速。去找出来。不要改变应用的核心功能，并把优化前后的耗时给我看。）

第一段还写不出来？让 Claude 采访你，然后把你的回答整理成文。那些你回答不上来的问题，正是应该在它动手构建之前先弄清楚的问题。

*注意：真正优秀的游戏需要有意设计——角色、世界、关卡设计，尤其当你想让人愿意反复玩的时候。这里的思路与这一点并不冲突，只取决于你愿意预先投入多少时间来提升结果。*

## 2. 和一个 Claude 对话，让它去调度其他 Claude

当你要构建更复杂的东西时，把它放进一个 Claude [项目](https://code.claude.com/docs/en/claude-projects)。项目是一段与某个协调者（coordinator）的长对话。协调者会把任务分派给多个线程，每个线程都是一个完整的 Claude Code 会话，默认运行在独立的云机器上。它会阅读线程的报告，并随时待命回应你。

这让你可以稍微更随性一点。举个例子：你可以把游戏跑几次，注意到一些问题（比如雪崩卡顿、极光太暗），然后决定怎么修（比如要不要和自己的幽灵回放比赛），再把这些全都放进一条提示里。之后当你发现烟花掉帧时，协调者会自己判断需要把更新交给哪个线程。

![图 2｜一条消息被拆成四个线程，后续追问被发给了已有上下文的那个线程。](HZjB3hWasAApsHw.jpg)

项目的指令让你能规定 Claude 什么时候应该打断你：

```text
If it's easy to undo, just make the call and let me know what it was.
If you want to change the save format, or merge, ask me first and say what you'd pick. Anything touching the same files, like board physics, stays in the same thread. Commit and push as you go, and leave me a build I can try.
```

（译文：如果很容易撤销，就自己决定并告诉我结论。如果你想改存档格式或者合并，先问我，并说明你会怎么选。任何会碰到同一批文件的事，比如滑板物理，都留在同一个线程里。边做边提交并推送，并留给我一个可以试玩的构建。）

[项目](https://x.com/ClaudeDevs/status/2108621476538781878)可在桌面、网页和移动端使用。在终端里，你可以让单个会话表现得非常像一个项目：「你是协调者。把每个任务交给一个后台子 agent，让它在自己的 git worktree 里执行，并检查返回的结果。」

## 3. 把应用建成 Claude 能用的样子

如果你只从这篇文章带走一条技巧，就带走这条。Shred The Halls 有固定随机种子的随机性、可单步推进的时钟，以及一个从对手骑手那里复制过来的自动驾驶逻辑。这意味着 Claude 可以把任意骑手放到山上的任意位置，并停在任意一帧。

![图 3｜为了检查 Santa's Leap，Claude 会直接跳过前两公里半。](HZj8Ibfa4AAB3CC.jpg)

它还能在不真正渲染任何画面的情况下「游玩」，因此能在 10 秒内完成 36 趟滑行，相当于大约一小时的滑雪。这使它能用三种不同的玩法测试每一种骑手与模式组合：

![图 4｜Claude 的 36 次试玩，以及由此得出的 /goal 目标：固定随机种子、可单步时钟与自动驾驶的组合，测试 3 种模式 × 4 名骑手 × 3 种玩法，约 10 秒跑完 36 趟，再据此设置 /goal 修改游戏并重玩。](HZjB-_AbIAAAJRj.jpg)

你的应用可能还需要带种子数据的数据库、测试用户，以及能直达每个冷门状态的链接。在你做下一个功能之前，先让 Claude 把这些建好，这样之后的所有会话都能受益。在桌面端，Claude 可以在 Browser 面板里验证改动。在终端里，试试 `/verify`。

要把「如何启动你的应用」固定下来，创建一个[名为 verify 的 skill](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)，放进 `.claude/skills/`。对这款游戏来说，就是如何启动、选一名骑手并跳到 Santa's Leap。Claude 知道在提交改动之前使用 verify skill。

当 Claude 能测量某件事之后，你就可以给它设一个目标：

```text
/goal no rider can win the race by only holding the up arrow, and the
autopilot still wins with all four. No edits to board handling or the test. Print the standings each round. Or stop after 25 turns.
```

（译文：/goal 不能有任何骑手只靠按住上方向键就赢下比赛，同时自动驾驶用全部四名骑手仍然都能赢。不要改动滑板操控逻辑或测试。每一轮都打印排名。或者在 25 轮后停止。）

设好[目标](https://code.claude.com/docs/en/goal)后，另一个模型会在每一轮结束时检查，如果目标没达成，就把 Claude 送回去重做。这个模型只能看到对话，所以一定要让 Claude 打印出证据。你还需要定义哪些东西不能改，因为最简单的漏洞就是一场根本赢不了的比赛。

而且别让 Claude 碰测试。如果一次改动能修改评判它的检查，那这个检查就是坏的。

![图 5｜三种玩法测试结果对照表：全自动驾驶 4/4 场获胜、4/4 次躲过雪崩、自由式最高分 621,510；只按上方向键 2/4、4/4、14,597；完全不操作 0/4、0/4、17,585。](HZjCFFfboAATZND.jpg)

## 4. 用 artifact 做决策

一份计划不会告诉我镜头应该放在 Clawd 身后 3.4 米还是 7 米。在滑板上试一下，我大概五秒就能知道。

所以每当遇到品味问题，就要求一个 [artifact](https://code.claude.com/docs/en/artifacts)——一个由 Claude 从终端或桌面端发布到私密链接的实时页面。

```text
Make an artifact with three cameras for Aurora Woods. Add sliders
for anything you had to guess, and a button that copies my choices
as a prompt.
```

（译文：为 Aurora Woods 做一个 artifact，放三个机位。任何靠猜的参数都加上滑块，再加一个按钮，能把我的选择复制成一段提示词。）

有些 artifact 可以长期存在，你构建的同时让 Claude 自动更新它；另一些则可以是一次性的，用来做快速决策。

![图 6｜为一个决策临时做的一次性工具。这是同一趟滑行同一时刻下，游戏的三个机位。](HZjCTU-asAAi8_r.jpg)

我的同事 Felix Rieseberg 重新设计他的网站时，做了大约 25 个原型，又对他喜欢的那些要求了 5 个额外变体。整个项目大约用了 60 个线程，而大部分工作他是在手机上完成的。

你仍然得亲自玩。Claude 可以告诉你按某一个键就能跑赢雪崩。但「这是不是太简单了，或者对一个在圣诞早晨玩的小孩刚刚好」，得由你来判断。

对一个全新的应用，先要求做一个页面，让你能点着走完主要界面的 UX，改到你满意，再让 Claude 照着它构建真正的版本。

## 5. 让子 agent 互相挑刺

我不需要 agent 组织架构图。Claude 能自己拆分工作，单个 agent 通常就足以把事做完。本文的整轮试玩就是在没有子 agent 的单个会话里完成的。当你想用多个 agent 时，考虑一下每个应该给多少信息：

- **如果是支线任务，就给它完整上下文。** 在终端里，`/subtask` 会启动一个知道你全部对话内容的子 agent，并把结果返回。或者，如果你想试试更陡的 U 型池，用 `/fork` 把对话克隆成一个新会话。
- **如果是审查，就几乎什么都别给它。** 全新的子 agent 根本不知道你的代码为什么应该能工作，所以把应用丢给它，让它想办法弄坏。一个从没见过我构建对话的 Claude 发现：按 V 切换到 Wide 模式后，暂停菜单里仍然显示「Chase camera」。`/code-review` 可以在 diff 上替你完成这件事。只是别让它无限循环。我们自己有一个 PR 在一夜之间经历了[五十多轮](https://claude.dev/blog/solving-code-review-at-anthropic/)审查和修复，最后作者才叫停。如果三轮之后它还在发现问题，就退一步重新考虑方法。
- **如果是大范围扫描，就只给它一个切片。** 「Use a workflow」会让 Claude [写一个脚本](https://code.claude.com/docs/en/workflows)去跑 agent，这样山脚的村庄也能得到和山顶一样多的关注。（在 Pro 上，请在 `/config` 中打开 Dynamic workflows。）

```text
Use a workflow to stress test all nine zones of the mountain: land
upside down, hit rails sideways, pause in midair. Delegate each finding
to a new agent that attempts to disprove it. Output only findings that
can be reproduced.
```

（译文：用一个 workflow 对雪山的全部九个区域做压力测试：倒着落地、侧着撞栏杆、在半空中暂停。把每个发现交给一个新的 agent，让它尝试推翻它。只输出可以复现的发现。）

保留最后两句话，否则你会花一下午去验证一堆看起来很像真的的 bug 报告。

![图 7｜每个子 agent 需要知道多少，取决于它的任务。左：支线任务给全部对话（/subtask）；中：审查几乎不给上下文，只给要弄坏的应用；右：大范围扫描拆成九个区域，每个区域一个 agent，并用其他 agent 交叉验证发现。](HZjCaPGa8AA5Q0P.png)

## 6. 把 TLA+ 对准你的状态机

有些 bug 只在某种此前没人试过的事件顺序下才会出现。

用 TLA+，你定义系统的状态，模型检查器会探索所有可能的顺序。我们很多人没时间学 TLA+，但现在可以让 Claude 替你写。

Claude Code 的创造者 Boris Cherny 用证明语言 Lean 为 Claude Agent SDK 做过类似的事。几条简短的提示词[带来了 16 个 PR](https://x.com/bcherny/status/2102543349102338309)，都是 bug 修复。

Claude 用 TLA+ 检查了本文的 Shred The Halls。它发现「跑完一局」和「保存成绩」之间存在一个缺口，于是写了一个 18 行的模型，其中有一条规则：跑完的一局永远要计入。检查器用四步就打破了这条规则。

![图 8｜Claude 在终端里用 TLA+ 为游戏的画面与存档建模、复现问题的过程：模型检查器报告不变量 FinishedRunsCount 被违反；Node 脚本复现「得到 496,682 分，却保存为最佳 0 分」；修复后检查器确认无错误。](HZjCfBtbAAAZuBa.png)

玩家完赛时，会有三秒的庆祝动画，之后成绩才保存。如果你在这段时间暂停并点击 Restart，成绩就会被删掉。在浏览器里，Claude 复现了这个问题，并以 496,682 分获胜，最终个人最佳却变成了 0。

![图 9｜在庆祝动画期间重启，分数永远不会被保存：预期流程是冲线后三秒庆祝再存档，Claude 发现的流程是在存档前暂停并重启，导致新一局开始前旧成绩从未写入。](HZjCoDPaEAA-VSp.jpg)

修复只需要一行。这个 bug 没有出现在 36 次测试里，因为自动驾驶从不急躁。如果你正在写类似自动存档、重试或同步的东西：

```text
Model the sync logic in TLA+. State the invariants in English.
Reproduce each counterexample in the actual implementation, and only then fix it.
```

（译文：用 TLA+ 给同步逻辑建模。用英文陈述不变量。先在真实实现里复现每个反例，然后才修复它。）

顺序问题用 TLA+，需要证明对所有输入都成立的性质时用 Lean（例如连击倍率永远不超过 10，或退款永远不超过收费金额）。这两种方式测试的都是你代码的模型，所以模型本身也可能出错。要读规则，并要求给出复现。

如果你不想碰 TLA+，[属性测试](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)也是让 agent 保持诚实的好方法。写下一个你认为不可能失败的断言（「跑完的一局永远计入」），再用 fast-check 或 Hypothesis 之类的库生成成千上万个输入，试图推翻它，包括暂停和重新开始的情况。

## 7. 合上笔记本

Shred The Halls 的预告片有 17 个镜头、1,400 帧，一帧一帧画出来。这不需要有人守着看。本文的所有试玩都是在云端跑的。

[云会话](https://claude.dev/blog/claude-code-in-the-cloud/)的好处是，合上笔记本它们也会继续运行，而且你可以从任何地方回复它们。我喜欢出门后还能用手机继续推进游戏。当你还在对已经构建出的东西做出反应时，继续推进；而当你知道「完成」意味着什么时，就可以把它交出去了。

![图 10｜先把刻滑手感调好，再把预告片渲染交给云端。](HZjCs86bUAAWlFm.jpg)

只要你的电脑保持唤醒，也可以在本地开发时离开。

![图 11｜终端与桌面端操作对照表：把工作交给云端、从手机启动本地工作、让本地工作保持运行（笔记本盖子开着）。](HZjDAGXbYAACgaw.jpg)

![图 12｜桌面端设置：让手机与 claude.ai 启动的会话在此电脑上运行、在 Claude 工作时保持电脑唤醒、允许 Remote Control 唤醒电脑等。](HZjDFrsawAAjaSX.jpg)

机器连接好之后，一个项目可以同时使用本地和云端两种环境。例如，如果某个任务需要你的 VPN 或模拟器来验证触控输入，你可以要求它的线程在你的机器上运行。

离开之前，一定要保护好 main 分支并设置好自动模式。云端项目线程不会应用你仓库的 hooks 或权限规则，所以要把必需的检查放进 CI，并尽量减少共享的密钥数量。配置的起点可以参考 Claude Code [最佳实践](https://code.claude.com/docs/en/best-practices)。

对本地会话，你还可以更进一步，为任何无法撤销的操作添加[拒绝规则](https://code.claude.com/docs/en/permissions)，比如丢弃未提交的更改。Claude Code 会在自动模式查看之前先检查这些规则。

## 8. 把本地会话当成收件箱

有时在本地运行最好。在我那个没有 GPU 的云会话里，Shred The Halls 每渲染一帧要一到三秒。用来截图足够了，但它没法告诉我雪崩动画是否流畅。

在终端里，你可以运行 `claude agents` 查看[所有后台会话的列表](https://code.claude.com/docs/en/agent-view)。你也可以输入一个任务来启动新会话，它会在做任何改动之前先切到一个新的 worktree。

![图 13｜claude agents 会话列表：分为等待审阅（Ready for review）、需要输入（Needs input）、进行中（Working）和已完成（Completed），展示多个并行会话的状态。](HZjDKh-bIAAZAxM.png)

在[桌面应用](https://code.claude.com/docs/en/desktop)中，Claude 可以读取并给你的其他本地桌面会话发消息，所以你可以问其中一个：「我的哪些会话需要我处理？幽灵骑手和对手配速这两项改动是不是要冲突了？」然后你可以 Option 点击一个会话（Windows 和 Linux 上是 Alt）在分屏中打开它。

![图 14｜Aurora 回答了问题，旁边打开的 iOS 触控会话已经带着自己的问题在等。](HZjDZaPbsAAcD-w.jpg)

还有几件事能让本地体验更好：

- 把开发用的 `.env` 文件列进 `.worktreeinclude`，这样[新建 worktree](https://code.claude.com/docs/en/worktrees) 时会自动带上它。
- 让 Claude 给每个 worktree 分配独立的端口和数据库，防止一个会话兴高采烈地验证另一个会话的雪崩。
- 如果你希望新的 worktree 基于你尚未推送的提交，而不是远端的默认分支，把 `worktree.baseRef` 设为 `"head"`。
- 如果你在一个信任的仓库里，可以运行 `/ship` 来结束一个前台终端会话。Claude 会[创建 PR](https://code.claude.com/docs/en/ship-command)、审查它，并一路处理 CI 失败和评论，直到可以交给你合并。

我仍然希望由[人来阅读](https://claude.dev/blog/solving-code-review-at-anthropic/)或用 Claude 的证据验证任何有风险的东西，以及其他代码会效仿的模式。

![图 15｜改动风险越高，越需要真人检查：菜单里的错别字可由测试、/verify、/code-review 覆盖后无需人看；新的刻滑手感需要你亲自试玩；新的存档格式需要你阅读代码并确认旧存档仍能加载。](HZjD1-aboAAFaJQ.jpg)

## 9. 让它自己压缩（compact）

当对话变长时，Claude 会用摘要替换它并继续工作。在当前的 1M token 模型上，默认[大约在 400k token 时](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)触发，我会保持这个设置不动。

摘要的问题是会丢失部分细节——不过大多数情况下问题不大。所以问问自己：一个新会话能不能仅凭磁盘上的东西接着做？我意外测试了这一点。给 Shred The Halls 做试玩的会话拥有全部游戏文件，但没有我们的任何对话，它几分钟内就能上手滑了。

它无法恢复的是原因。游戏存档用的名字是 `clawdmus`，而且没人记录过为什么。但如果你为了匹配标题把它「清理」掉，所有玩家的已解锁滑板都会丢失。你的根目录 `CLAUDE.md` 每次压缩后都会重新加载，所以我会在里面留一条备注：

```text
On long tasks, keep a NOTES.md with the goal, what we decided and why, what didn't work, and what's next. Go read it after you compact.
Don't rename the clawdmus save key. Existing saves depend on it.
```

（译文：在长任务里，维护一个 NOTES.md，写清目标、我们做了什么决定以及原因、哪些没成功、下一步是什么。压缩上下文后去读它。不要重命名 clawdmus 存档键，现有存档依赖它。）

这些笔记在你转向云端时、或者周一回来上班时也会有帮助。如果你想从一开始就避免把局面弄得一团糟，用 `/btw` 问支线问题，用 `/rewind` 撤销绕路，而不是和它争辩。你也可以告诉 Claude 你下一步打算做什么：`/compact 保留刻滑和机位的决策，接下来做预告片。`

有时一条弯路绕得太久，已经无法撤销。那我会把整个构建扔掉。让 Claude 写下你学到的东西，然后用更好的第一段话开一个新会话。

## 10. 让 Claude 搭建你的工作环境

当你希望 Claude Code 能做点额外的事情时，把它描述出来，然后[要求一个 mod](https://claude.dev/blog/getting-started-with-claude-code-mods/)。Mod 在终端和桌面端都能用。

例如，我让 Claude 做了 Blast Radius，它会暂停危险命令并告诉你这条命令会改变什么；还有 Token Weather，它是我上下文窗口的天气预报。（是的，我知道我刚说让它自己压缩。我只是喜欢在出发前先看看天气。）

![图 16｜提示框上方的 Token Weather。三个子 agent 正在处理雪崩问题，它们的工作不会进入主上下文。](HZjD-kqbIAArMm2.png)

如果你在重复做同一件事，就把它自动化。你同一个问题改过两次了吗？做成一条 lint 规则。当 bug 绕过你时，问一问本应由哪个检查抓住它，再让 Claude 在修复的同时加上那个检查。发现自己一遍又一遍地发同样的提示词？用一个定时任务，甚至连第一条提示词都不用你发。下面是一个为 Shred The Halls 设的滑雪巡逻：

```text
/schedule every night, ride Shred The Halls with every rider in every
mode. If anyone gets stuck or a high score doesn't save, open a PR
with a repro and a fix. Otherwise stop.
```

（译文：/schedule 每天晚上，用每名骑手、每种模式玩 Shred The Halls。如果有人卡住或最高分没有保存，开一个带复现步骤和修复的 PR。否则就停止。）

Claude 不会把每个修复都做对。如果你醒来看到一个不会合并的 PR，就把 Claude 缺的东西补进上面的提示词里，这样它第二天晚上就知道该怎么做。另外，当新模型发布时，运行 `/doctor prompt-audit`，找出可以从你的配置里删掉的旧指令。

## 今晚就试试

大胆一点！挑那个你一直拖着没做的更大任务。

给它一段解释，要求一个演示视频，然后去睡觉。第二天早上，想好第二条消息要发什么，并问 Claude，要它自己达到那里还需要什么。

![图 17｜原文结尾的 Pangram 检测结果：Human-Written，AI 3%，AI-assisted 0%，Human 97%。](HZkA0z4asAAdSbK.png)
