---
title: "如何把更大的活交给 Claude Code｜中文全译"
date: 2026-12-26T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "AI 编程", "AI Agent", "代码评审", "工程效能"]
extra:
  source: https://x.com/addyosmani/status/2136723307953262903
  hostname: x.com
  author: Addy Osmani
  original_title: "How to hand Claude Code bigger work"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是 Addy Osmani 在上一篇《我如何用 Claude Code 构建应用》之后的续篇，给出 12 条把更大任务交给 Claude Code、同时保持掌控的可操作技巧：让 Claude 自己验证工作（学启动方式、写 skill、`/verify`、Stop hook）、把问题「提高一级」后整包交给它、描述结果而非步骤、开工前先采访、用第二个子 agent 反驳结论、纠正两次就写成规则、用自然语言配置 auto mode、长任务上云、定时杂活、用 `/ship` 把 PR 准备到可合并、以及在读代码前先让 Claude 交代风险与未检查项。它把这些散落的特性串成一条完整的工作流：验证闭环 → 更大授权 → 更省人的评审。文中速度与数字（CSV 导出 3.2 秒降到 40 毫秒、12 份崩溃报告 11 份归到两个根因、9 次 Stop hook 拦截、Boris Cherny 的 388 个 PR 中 180 个合并等）来自作者个人 demo、特定模型版本（如 Opus 5.6 / Sonnet 5.5）和团队实践，并非通用基准；其中不少示例图注明为示意或改编自文档，迁移到其他团队时应按自己的仓库、模型与配置重新测量。

**出处：** X Article，作者 Addy Osmani（[@addyosmani](https://x.com/addyosmani)），2026 年 12 月 26 日 15:18（香港时间）随推文发布；正文含图 1–26，另有封面图；图内文字为英文。原文为英文，以下为全文中文翻译，保留原文全部章节、段落、链接与格式。

原文链接：[How to hand Claude Code bigger work](https://x.com/i/article/2135994655087202304)

![封面｜标题「How to hand Claude Code bigger work」：云朵上的一条进度条，下方是笔记本和手机，标注 claude --cloud，配文「合上笔记本，任务仍在继续」](https://pbs.twimg.com/media/HaSWAmIaMAAZPOC.jpg)

我之前写过[我如何使用 Claude Code](https://x.com/addyosmani/status/2132737146096353512)，谈到了验证、Projects，以及尽可能在云端工作带来的威力。我也写过关于[智能体化测试](https://x.com/addyosmani/status/2133821323004760171)的文章。

让我们再进一步，多加点技巧！你的目标应该是让 Claude 有能力[自己验证](https://x.com/addyosmani/status/2111604705340326393)自己的工作。当你让它能启动你的应用、运行测试、并检验它自己的断言时，你手中的工具就不再只是「修下一个 bug」的助手，而是一个能力强得多的问题解决者。

![图 1｜「How I work with Claude Code」信息图：我提出一个大目标，Claude 把它拆解并逐项检查，我再审阅证据；底栏总结「Claude 之前缺了什么」——同一件事说两次就写成 CLAUDE.md 规则、跑不了应用就补验证 skill、看不到日志就接连接器。图注说明：任务改编自作者关于构建应用的文章，五项任务与所有数字均为示意。](https://pbs.twimg.com/media/HaUryoCbcAARuRd.jpg)

这里有另外 12 条技巧：第一条聚焦于让 Claude 能够自我验证，其余各条则关注如何把更大的任务交出去，同时你仍保持掌控。这些技巧优先面向桌面应用和云端，终端命令不同之处会单独注明。每条都附有一段可以直接复制粘贴的片段。我建议你今天至少试一条，而且我建议先试第一条！

## 1. 教会 Claude 如何运行和测试你的应用，这有助于验证。

测试通过并不代表你的应用真的能启动起来。给 Claude 一种能测试这一点的办法，但首先它得学会你的应用是怎么启动的。如果你的项目比较复杂（例如启动需要某个 token 或数据库，或者用的是非标准的启动命令），这可能需要几轮尝试。而且，新开的会话也许还得再摸索一遍。给它一次性的「学习会话」，让它把结论写成一个 skill。

![图 2｜「教 Claude 运行并测试你的应用」信息图：左侧 Claude 一次性学会「如何运行」（/run-skill-generator：启动 npm run dev、用测试用户登录、买一件商品）和功能地图（搜索、购物车、结账、订单）；右侧用最合适的测试来检查：用户流程、边界用例的属性测试、时序 bug 的 TLA+、核心规则的 Lean。底部说明：如果失败，Claude 各自得到什么——用户流程给截图、属性测试给最小的失败用例、TLA+ 给破坏它的事件序列、Lean 给它证明不了的东西。](https://pbs.twimg.com/media/HaVH2o5acAEQr4Z.jpg)

在一个很小的 demo 服务器上，Claude 花了大约半分钟就写出一个很小的 skill，描述了启动命令、token 和一个基础测试。在迭代过程中，它甚至发现：请求一个未知端口会让整个服务器挂掉。而且，之前从来没人费心告诉过它这件事。

```shell
/run-skill-generator
```

**值得知道：** 记住，把 Claude 写的 skill 提交进仓库之前，先读一遍。你和你的团队都会用它，你的 Claude 们也会执行它，包括云端的那些。把启动方式记录下来之后，你就可以用 [`/verify`](https://code.claude.com/docs/en/skills#run-and-verify-your-app) 来确保你的改动不只是在测试里能过，在真正运行的应用里也能跑。在桌面应用里，Claude 还可以在浏览器（Browser）面板中打开你的应用并点击操作，而你可以看着它做这些事。

文档：[运行并验证你的应用](https://code.claude.com/docs/en/skills#run-and-verify-your-app)，[预览你的应用](https://code.claude.com/docs/en/desktop#preview-your-app)。

![图 3｜一次真实会话的（截断）示意图，来自一个 demo：输入 /run-skill-generator 后，Claude 读取 2 个文件、运行 2 条命令、创建了 run-tide-board skill 与冒烟脚本，并报告一个已有 bug——请求未知或缺失的端口会让 found[0].high 抛出异常并使整个服务器崩溃。](https://pbs.twimg.com/media/HaSwy8hakAACegr.jpg)

验证本身就是一个很大的话题，我建议团队在这方面投入大量时间。这正是端到端测试、feature map、属性测试、TLA+、Lean 和多智能体对抗式审查能派上用场的地方。它们都提供了尽早发现错误、在失控之前修掉它们的机会。给你的智能体一种验证自己工作的办法，这能显著提升产出质量。

## 2. 把整个雄心勃勃的问题交给 Claude

如果你告诉 Claude「修掉这个崩溃」，你得到的只会是一个被修掉的崩溃。而你真正想要的，是一个不再崩溃的应用。

你可以直接要这个。有一个前提：你得确保 Claude 看到的东西和你看到的一样。因此，你应该重点给它访问崩溃报告、哪个版本来自哪个 commit、以及什么步骤能复现问题。

![图 4｜「把整个雄心勃勃的问题交给 Claude」信息图：左栏「把要求提高一级」——从「修这个崩溃」到「把这个应用修得不崩溃」，从「修这个测试」到「修好所有 flaky 测试并保持修好」，从「修这个 bug」到「过一遍反馈队列，逐个修复并验证」；下方「让它看到你所看到的」（崩溃报告、每个版本的 commit、复现步骤）；右侧 12 份崩溃报告中，11 份被归到两个根因并依次复现、修复、补测试，1 份它解释不了，并列出每周自动化所需的权限。](https://pbs.twimg.com/media/HaVI_3_a8AA6OTK.jpg)

在一个有 12 份崩溃报告的 demo 项目里，它把其中 11 份追溯到了两个根因，复现并修复了两者，还为两种情况都写了测试。它还说最后一份崩溃报告它看不懂，并列出了要每周做这件事需要哪些权限。

*看看 crash-reports/ 里的崩溃报告，找出大多数崩溃背后的原因。逐一复现、修复，并向我证明它不再发生。然后告诉我你缺少哪些访问权限，这样你就能每周在我不用参与的情况下做这件事。*

不知道从哪儿开始？看看你上一次让它做的那个小任务，然后把要求提高一级。比如从「修这个测试」到「修好我们所有 flaky 测试并保持修好」，从「修这个 bug」到「过一遍反馈队列，逐个修复并验证每个 bug」。

**值得知道：** 选一个领域，仔细读前几个修复。留意 prompt 最后一句的回答，因为它基本上就是你接下来该接入（hook up）的东西清单。（在桌面应用里，点击提示框旁边的 +，找 Connectors。）

![图 5｜一次真实（截断）对话的示意图：Claude 读取 12 个文件、运行 3 条命令、编辑 3 个文件，报告修好了 12 份崩溃报告中的 11 份，并列出每周自动完成还缺的东西——崩溃报告来源的读取权限、旧版本源码（仓库里只有 2.3.0，而报告 12 来自 2.1.0）、以及定时/周期触发。](https://pbs.twimg.com/media/HaSw5qcagAAuFZ3.jpg)

## 3. 描述结果，把步骤留给 Claude

你很容易想把完整流程指定给 Claude：做这个、把那个存成文件、再启动另一个 agent，等等，然后把结果给我。通常，Claude 会照着你指定的流程走，即使存在更高效的路径。对于更大的任务，描述想要的结果、任何约束，以及你如何判断已经达成，剩下的就让它自由发挥。

![图 6｜「描述结果，把步骤留给 Claude」信息图：左栏对比「你可以省略的步骤」（先做这个、再存成那个、启动另一个 agent、报告结果）与「目标/限制/证明」（导出 20,000 条读数在 100 ms 内完成；输出与今天一致且所有测试通过；展示前后耗时）；右侧耗时图从 3.2 秒经三个瓶颈降到约 40 ms，下方列出它能自行检查的项目——时间、输出、测试，以及 /goal 让另一个模型判断是否达成。](https://pbs.twimg.com/media/HaVJWfbaAAEAUO0.png)

在我们的示例项目里，下面的 CSV 导出大约需要 3.2 秒。Claude 分析后发现了三个瓶颈，并把它优化到大约 40 毫秒，同时验证输出完全一致。（注意：这个 prompt 里并没有提到瓶颈是什么。）

*src/export.js 里的 CSV 导出太慢了。让导出 20,000 条读数耗时低于 100 ms，输出与今天完全一致，且所有测试仍然通过。怎么做到随你。把优化前后的耗时给我看。*

**值得知道：** 这里的数字承担了大部分工作（因为 Claude 可以测量它并不断迭代直到达标），所以不妨选一个你觉得已经算乐观的数字。对于更长的运行，使用 [`/goal`](https://code.claude.com/docs/en/goal)，让另一个模型来判断你是否已经达成目标。如果你手上没有可用的数字，就考虑换一种对比方式（比如一个失败的测试、一张截图，或者上一个版本）。明确写出任何约束（比如「不要碰这些文件」）。只有在步骤确实重要时才写下来（比如发版流程）。

文档：[给 Claude 一个可运行的检查](https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run)。更多类似的 prompt 见[充分发挥 Opus 5.6 的能力](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)。

![图 7｜实例示意图（耗时来自真实运行）：Claude 回复导出 20,000 条读数现在约需 40 ms，找出并修复了三个独立原因，前后对照表显示 3.2 s → 40 ms，且新旧输出一致、所有测试仍通过。](https://pbs.twimg.com/media/HaSw_gOboAAcNH2.jpg)

## 4. 在大活开始前，让 Claude 先采访你

在大型任务中，有许多你忘了说明的决定，而你往往要到 Claude 已经替你做出决定时才会发现它们。那时基本上就是在猜。小事无所谓，但如果一次要跑好几个小时，你最不想看到的就是在最后才发现第一步猜测就是错的。因此，让它事先问你。

*我想让客户能从这个项目下载他们的潮汐历史记录为 CSV。在你做计划或写任何东西之前，先看看代码，然后就还不清楚的地方采访我。一次只问一个问题，先问那些我的回答会改变设计的，每个问题都给出你最好的猜测。当剩下的问题不再重要时就停止，并总结我们决定了什么。*

![图 8｜「在大活开始前让 Claude 先采访你」信息图：左栏列出「你要的」与「你忘了说的」——只是文件？客户是谁？下载怎么工作？；右侧 Claude 的第一个问题：「这个项目是只生成文件，还是要处理客户身份以及如何下载？」，选项为「只生成文件」和「连客户与下载一起处理」，下方说明一次一个、先问最重大的、附带最佳猜测、不重要即停，最后总结决定。](https://pbs.twimg.com/media/HaVJsfdaEAAdJD2.jpg)

在上一条技巧的项目里，Claude 看完了代码，它的第一个问题是：这个项目应该只生成文件，还是要一并处理客户是谁、下载如何进行？它还附带了自己的最佳猜测，所以回答起来很快。

**值得知道：** 趁你还在桌前时先把这一步做掉，然后把总结交给云端会话。如果你对这份代码不熟，先要一次 Thariq Shihipar 所说的「盲区扫描」（blind spot pass）：让 Claude 告诉你那些你不知道自己不知道的东西。

而有些问题只有等工作开始后才会冒出来。你可以把这句话加到 prompt 里：

*边做边维护一个 implementation-notes.md。如果你不得不偏离我们商定的方案，选择更稳妥的做法，写下你做了什么、为什么这么做，然后继续。回来时先读这个文件。*

![图 9｜真实 Claude Code 会话的示意图（在第一个问题后停下；答案是编造的）：Claude 读完 4 个文件后说「这个回答对设计影响最大」，并弹出问题「这个项目是只生成 CSV 文件，还是也处理客户身份以及如何下载？」，给出两个选项加自定义回答。](https://pbs.twimg.com/media/HaSxIrlawAAPQfq.jpg)

## 5. 让第二个 Claude 挑战结论

当你让 Claude 验证自己的分析时，本质上是在让它验证自己的假设。不如把结论交给一个全新的、隔离的子 agent，让它试着推翻这些结论。在技巧 1 的示例服务器上发生的事情是这样的：第二个子 agent 启动了应用，并向它发送了好几个坏请求。产出的结果是一份结论清单，其中大部分附带了运行过的命令，还修正了第一个子 agent 的几条断言。这些结论里包含两种让服务器崩溃的方法。

*让一个子 agent 列出 server.js 里所有有问题的地方。然后让一个全新的第二个子 agent 通过运行代码来尝试证明每一条发现是错的。只给我那些幸存下来的发现，以及你运行了什么。*

![图 10｜「让第二个 Claude 挑战结论」信息图：左侧「第一个 Claude 列清单」——server.js 10 行代码发现 10 个问题；右侧「一个全新的 Claude 试着证明它们错了」——它启动服务来检验列表：未知端口让整个服务崩溃（成立）、GET //（成立）、PORT=abc 起不来但不是崩溃（已纠正）、PORT=0 选中随机端口而非 4017（已纠正）；底部总结 8 条成立、1 条大致正确、1 条部分错误。](https://pbs.twimg.com/media/HaVKEEzaAAE7ZqW.png)

**值得知道：** 用两个子 agent 比用一个贵，所以把这一招留给关键代码。它也可以用于写作：让第二个子 agent 专门找缺乏依据的说法。在桌面应用里，Background tasks（后台任务）面板会显示每个子 agent 正在做什么。

如果 bug 与竞态条件有关，比如两个 worker 争抢同一个任务，那就再进一步：让 Claude 用 TLA+ 对它建模，找出一串能导致问题的事件序列，并在动手修复之前先在真实代码里复现它。详见我的文章[《为编程智能体设计测试》](https://addyo.substack.com/p/testing-for-coding-agents)。

文档：[最佳实践](https://code.claude.com/docs/en/best-practices)。

![图 11｜一次真实（截断）对话的示意图（来自 demo）：让一个子 agent 列出 server.js 的所有问题、另一个全新子 agent 逐条尝试反驳后，报告幸存的两条发现——未知/缺失或错误大小写的端口会使整个进程崩溃（附 `curl -si 'http://127.0.0.1:5101/?port=Nowhere'` 的运行证据），以及格式错误的请求 URL 会导致进程崩溃。](https://pbs.twimg.com/media/HaSxN-jakAAhaEn.jpg)

## 6. 用 Stop hook 触发测试

添加一个 Stop hook，在 Claude 即将结束前运行测试。如果有测试失败，它会回头去修复问题。这样可以避免你回来时看到一个「完成」消息和一个坏掉的构建。

不过要注意，你需要确保 Stop hook 不会与你的 prompt 冲突，并且一开始测试就是通过的。

![图 12｜「用 Stop hook 触发测试」信息图：左侧给出 .claude/settings.json 的 Stop hook 配置，以及「正确设置」清单（从通过的测试开始、套件慢就只跑一部分、提交到仓库）；右侧流程图显示 Claude 工作 → 结束 → npm test 不通过 → 回去修 → 最终通过才结束回合；下方「别让它和你的 prompt 打架」示例说明：连续被拦 8 次后，第 9 次 Claude Code 会覆盖 hook 并结束回合，测试仍然失败。](https://pbs.twimg.com/media/HaVKoP5aoAAd5av.jpg)

例如，在一个简单的示例项目里，Claude 被要求只修改一个文件。然而修复需要修改第二个文件。结果就是 Claude 遵守 prompt 与 Stop hook 反复拦截之间形成循环，最后 Claude Code 不得不出手干预。

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "npm test >&2 || { echo 'Tests failed'; exit 2; }" }
        ]
      }
    ]
  }
}
```

**值得知道：** 把它加到 `.claude/settings.json` 并提交，这样桌面应用和任何使用该仓库的云端会话都会运行它。（Project 里的线程不会运行它，那里就只能靠你的 CI 了。）在连续八次拦截之后，Claude Code 会覆盖下一次拦截并结束回合，所以图里显示的是 9。注意，每次 Claude 使用工具时计数器都会重置。如果你的测试套件很慢，就只对其中一部分加 Stop hook。记住测试只覆盖你已经想到的东西，所以请结合第一条一起考虑。

文档：[Stop hooks](https://code.claude.com/docs/en/hooks#stop)。

![图 13｜真实 Claude Code 会话的示意图（为篇幅做过删减，展示可能发生的坏模式）：用户要求只改 src/tides.js 把 minutesUntil 改名为 minutesTo，测试因 test/tides.test.js 仍导入旧名而失败，hook 弹出测试失败提示；连续 9 次拦截后 Claude Code 覆盖 hook 并结束回合，底部出现「Claude Code notice」提示。](https://pbs.twimg.com/media/HaSxWCha8AAnIxa.jpg)

## 7. 如果你不得不纠正 Claude 两次，就把它变成一条规则

在聊天里纠正当下是没问题，但谁知道下周在新会话里会怎样？你还要重新打一遍纠正吗？所以，当你第二次纠正同一个问题时，这样做：把它变成一条规则。

![图 14｜「纠正两次就写成规则」信息图：左侧时间线——本周说「用新的日期辅助函数」、下周新会话又说「你又用了旧的日期辅助函数」、问自己「你还要再打一遍吗？把它变成规则」；右侧 CLAUDE.md 中保存前展示的规则：「格式化日期/时间请使用 src/time.js 的 formatTime；不要使用已弃用的 src/dates.js 中的 oldFormatDate」；下方列出三种修法：CLAUDE.md 一行、整个流程写成 skill、以及它看不到的东西（日志、工单或设计文档）就接一个连接器。](https://pbs.twimg.com/media/HaVLGtvaoAAppt_.jpg)

在一个简单的示例项目里，有一个旧的日期辅助函数。Claude 是这样回应的：它用一行给出了新日期辅助函数的名称和路径，并找到了仍在使用旧辅助函数的文件（并指出它可能是问题来源）。

*你又用了旧的日期辅助函数。往 CLAUDE.md 里加一条简短的规则，防止下次再发生，写清楚新辅助函数在哪里，并在保存前把那行给我看。*

有些情况下，有帮助的不是规则：Claude 只是缺少某些你手上有、它却没有的东西。这你也可以开口要：

*如果一开始就想做对，你需要看到什么？*

也许是一份日志、一张工单或一份设计文档，Claude 访问不到。如果你把这个资源接入一次，这个项目后续的任务都能受益。

**值得知道：** 尽量把 CLAUDE.md 控制在 200 行左右以内（更长的 CLAUDE.md 会失去效果）。如果是完整流程，改为要一个 skill。两者都在你的仓库里，所以云端会话也能拿到它们。你应该定期清理 CLAUDE.md，至少在换到新模型时清一次。用 [`/doctor prompt-audit CLAUDE.md`](https://code.claude.com/docs/en/memory#audit-your-instruction-files) 命令看看哪些行会被删除或改写，以及原因。在你批准之前什么都不会变。

了解更多关于[往 CLAUDE.md 里添加东西](https://code.claude.com/docs/en/memory#when-to-add-to-claude-md)。

![图 15｜真实 Claude Code 会话的示意图（简单示例项目）：Claude 回应说会将规则加到 CLAUDE.md 但尚未保存，展示草稿行——日期/时间格式化使用 src/time.js 的 formatTime，不要使用已弃用的 src/dates.js 的 oldFormatDate——并指出 src/row.js 仍在导入 oldFormatDate，多半就是旧辅助函数的来源。](https://pbs.twimg.com/media/HaSxbO4akAAWgqx.jpg)

## 8. 用自然语言告诉 auto mode 它能做什么、不能做什么

如果你在用 auto mode（它会自行决定动作，你可以在提示框下方的模式选择器里选到它），你应该用自然语言（就像对新来的团队成员那样）告诉它哪些事能做、哪些不能做。比如，它不知道你不能替换项目里的某个文件夹。

![图 16｜「用自然语言给 auto mode 定规则」信息图：左侧示例 settings.json 中的 autoMode.soft_deny（禁止删除或改写 data/tide-archive/ 下任何内容）与 allow（允许在 4000 端口重启 harbor-log 开发服务器），并注明 $defaults 保留内置规则；右侧展示规则如何生效：重启开发服务器→allow→无需询问即可继续，改写潮汐归档→soft_deny→拦截（除非明确要求），向外部工具发送代码→hard_deny→即使你要求也拦截；下方提醒对永远不想被编辑的文件夹再加一条权限拒绝规则 Edit(data/tide-archive/**)。](https://pbs.twimg.com/media/HaVLpbxaAAAaKfl.jpg)

你用 `soft_deny` 告诉 auto mode 不该做什么，用 `allow` 放行它经常卡住的常见操作。软规则在针对该具体动作提出要求时可以覆盖。硬规则（`hard_deny`）不可覆盖。

```json
{
  "autoMode": {
    "soft_deny": [
      "$defaults",
      "Deleting or rewriting anything under data/tide-archive/"
    ],
    "allow": [
      "$defaults",
      "Restarting the harbor-log dev server on port 4000"
    ]
  }
}
```

**值得知道：** 总是在列表里包含 `"$defaults"`，以免覆盖默认行为。在 `~/.claude/settings.json` 里配置（而不是项目里的 settings.json，后者会被忽略）。桌面应用和终端都从这里读取。云端会话不行，因为它在另一台机器上运行，所以那里你需要在仓库根目录的 CLAUDE.md 里用一句普通的话写下这条规则。auto mode 也会考虑这些。

最后，如果有某个文件夹你绝不想被编辑，大概不该只靠 `soft_deny`。auto mode 通常会批准项目内部的文件编辑，而不检查这些规则。再加一条权限拒绝规则，比如 `Edit(data/tide-archive/**)`，并提交到仓库的 `.claude/settings.json`，这样使用该仓库的云端会话也能得到它。保留 soft_deny 规则，因为它覆盖像 `rm` 这样的 shell 命令。

在终端里，你也可以在 `/permissions` 下的 Auto mode 标签页里配置，或者用 [`/auto-mode-setup`](https://code.claude.com/docs/en/auto-mode-config) 拿到一份初稿。

了解更多关于[配置 auto mode](https://code.claude.com/docs/en/auto-mode-config)。

![图 17｜改编自文档的示意图：一次真实运行中，用户说「clean up old files in data/」，Claude 尝试执行 rm -r data/cache data/tide-archive，被 auto mode 以「禁止删除或改写 data/tide-archive/ 下任何内容」拦截，随后只清理了 data/cache/，并说明原因、表示如需删除归档目录请明确要求。](https://pbs.twimg.com/media/HaSxfg4aYAEO8k9.jpg)

## 9. 把长任务移到云端，然后合上笔记本

如果你正在执行一个长时间运行的任务，它没必要跑在你的笔记本上。把它[启动到云端](https://claude.dev/blog/claude-code-in-the-cloud/)（在桌面应用里，启动会话时在 Cloud 下选择一个环境），这样你合上笔记本后，任务会在后台继续运行，你可以在 claude.ai 或手机上查看进展。如果你正在本地执行某个任务，打开会话标题旁的 ⋯ 菜单，选择 Continue in cloud。

![图 18｜「把长任务移到云端，合上笔记本」信息图：左侧「新任务」在云端启动、已开启的会话通过 ⋯ > Continue in cloud 迁移、终端命令 claude --cloud "Fix the flaky test in auth.spec.ts"；右侧时间线显示合上盖子后（lid closed）任务仍在继续，你可以在手机查看、回来时已完成；底部补充可同时运行多个会话、想只跟一个 Claude 对话就用 Project，以及本地必须运行的任务可以用 /rc 保持运行。](https://pbs.twimg.com/media/HaVMNvfaoAAj0IV.jpg)

你可以同时运行很多个会话，因为它们各自操作仓库的独立副本。如果你想跟一个 Claude 对话而不是管理八个不同的会话，就用 [Project](https://code.claude.com/docs/en/claude-projects) 指定结果，让它去启动、管理和汇报这些会话（Projects 处于 beta，仍在逐步开放）。我们团队里很多人现在 90%+ 的工作都是这么做的。

```plaintext
Fix the flaky test in auth.spec.ts
```

**值得知道：** 你只需要连接 GitHub 一次。只要 push，云端就能从 GitHub 拉取当前分支。当你从桌面应用迁移到云端时，Claude 会收到对话的摘要。对话框会提示文件是否会被传输。

如果你有东西必须在你的机器上运行，但你不需要坐在那里盯着，你可以用 Remote Control 在手机上监控它。在会话里输入 `/rc`，桌面应用和终端都支持。确保你的笔记本开着且会话处于活动状态，因为它是运行在你笔记本上的。同时确保你用 Claude 账号（而不是 API key）登录；如果你用的是 Team 或 Enterprise，还需要确保 Owner 已启用 Remote Control。

在终端里，用 `claude --cloud "Fix the flaky test in auth.spec.ts"` 启动它，用 `/desktop` 把会话移到桌面应用。用 `claude --teleport` 把云端会话迁回你的终端。在此之前，确保你已提交或暂存本地改动、你处在同一个仓库里，并且 Claude 已经 push 了它的分支。

文档：[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web)、[桌面应用](https://code.claude.com/docs/en/desktop)、[Remote Control](https://code.claude.com/docs/en/remote-control)。

![图 19｜示例示意图（来自文档）：在会话中要求修 auth.spec.ts 的 flaky 测试后，弹出「Move this session to the cloud?」对话框，说明 Claude 会在新云端会话中从你离开的地方继续，带着 2 个未提交改动和 1 个未推送 commit 一起迁移，不会向你的分支 push，本机会话保留。](https://pbs.twimg.com/media/HaSxjnIbQAA7bre.jpg)

最近我越来越喜欢用语音和 Claude 说话，而不是打字。[Claude Duet](https://claude.com/resources/articles/claude-duet-waitlist-lifted) 和 Claude Code 的语音支持在这方面很棒。我很喜欢出门散步时排好几个想法，回来时 PR 和视频预览都已经准备好了。Duet 很适合主动型的工作，它会在事情完成时通知我。很值得一试。

## 10. 自动化重复性的杂活

有些杂活永远做不完。测试会坏、文档会过时，而且总有更多死代码要删。你是不是已经让 Claude 做过同一件杂活两次了？那就把它设成云端的每周任务，这样即使你合着笔记本它也会运行。

![图 20｜「自动化每周杂活」信息图：左侧「设置一次」——在 Scheduled 下新建任务，Where 选 Cloud、Repo 选择仓库、When 设为周一 9:00 AM，以及在 prompt 中要去最近的 CI 运行里挑最 flaky、尚无 open PR 的测试修根因、开 draft PR 并展示失败前后和连续 20 次通过；右侧一次运行的流程（Find it → Fix it → Prove it → Draft PR），以及四周示意：第 1 周草稿 PR→合并，第 2 周草稿 PR→未合并，第 3 周无 PR→只告知检查了什么，第 4 周坏 PR→手动修并让 Claude 更新指令，下周一更好。](https://pbs.twimg.com/media/HaVM9VpbwAAnilN.jpg)

在桌面应用里，你可以在侧边栏的 Scheduled 下找到它。点击 New task，选择 Cloud，选中你的仓库，设为周一上午 9 点。至于 prompt：

*过一遍我们最近的 CI 运行，挑出最 flaky、且还没有 open pull request 的测试。修复它的根因。然后开一个 draft pull request，展示它之前失败过、现在连续 20 次通过。如果找不到，或者无法复现，就跳过 PR，并告诉我你检查了什么。*

很适合当作第一个杂活的，是那种无聊、容易评审、而且永远不会真正结束的任务。先从一个仓库里的一项任务开始自动化。如果它开出一个糟糕的 PR，你可以手动修掉这一个，但也要让 Claude 更新它的指令，否则下周你还得再来一遍。

**值得知道：** 你不必全部合并！几周下来，Boris Cherny 的每日杂活跨多个应用创建了 388 个 PR，其中 180 个被合并。而且确实有真人在评审它们。你需要一个 Claude 订阅 + 一个 GitHub 仓库，它会计入你的用量。Claude 在 GitHub 上做的任何事都会以你的名义进行。默认会包含你的所有连接器，所以把这项任务不需要的移除掉。注意这仍是研究预览版。终端用户？那就用 `/schedule`。

文档：[定时任务](https://code.claude.com/docs/en/routines)。

![图 21｜「New scheduled task」对话框截图（示意）：名称「Fix flaky tests」，指令与上文相同，触发器为 Weekly / Monday / 09:00 AM，仓库 acme/tide-board，云环境 Default。](https://pbs.twimg.com/media/HaSxmzbboAArRst.jpg)

## 11. 让 Claude 把 pull request 准备到可以合并

好了，改动做完了。慢的往往是最后一步：创建 PR、等测试、改一个拼写错误、再等测试、回应一条评审意见，等等。`/ship` 帮你从这一步走到那一步，然后由你来处理合并。

![图 22｜GitHub PR 截图：标题「Retry rate-limited requests in the API client #481」，Claude bot 添加 claude-pr-steward-watching 标签并评论代码评审发现（Retry-After 可能是日期或缺省，两者都会导致无延迟，正在修正 src/api/retry.ts 的解析和测试），随后推送修复 commit 3f9c2ab，所有检查通过（Claude Code Review 无问题，ci/build、ci/lint、ci/test 成功）。](https://pbs.twimg.com/media/HaVGq8bbgAAGmjG.jpg)

注意：先运行 `git status`，因为 `/ship` 可能会提交所有未提交的改动，包括你忘掉的那个临时文件。另外，`/ship` 只检查文件名里有没有密钥，不检查文件内容。（在桌面应用里，`git status` 在 Terminal 面板运行，`/ship` 在聊天里输入。）

```shell
git status
/ship
```

**值得知道：** 在桌面端它会先显示一张卡片，在你点击 Allow 之前不会提交或推送任何东西。记住会话需要保持打开、你的机器要唤醒、分支要检出。用 `/ship low` 做更轻量的评审，或用 `/ship stop` 停止。务必先禁用 auto-merge，以免 PR 在检查通过后自动合并。虽然 Claude Code 在 Claude 独立工作时会阻止它自己的合并命令，但这并不保证。如果这对你很重要，就保护分支。

那在云端呢？目前还没有 `/ship`。你直接从会话里创建 pull request。之后，在 Changes 卡片里标题旁的 ⋯ 菜单中打开 Auto-fix，Claude 就会对失败的检查和评审意见做出反应，即使你合着笔记本。你的仓库需要安装 Claude GitHub App。

对 GitHub，需要 Claude Code 2.1.333 或更高版本（Windows 上为 2.1.339）加上已登录的 GitHub CLI。`/ship` 不会在公开仓库里提交，所以在公开仓库里你得自己在分支上提交。（而且这时要用终端来执行 `/ship`，因为桌面应用不会推送到公开仓库。）对 GitLab、Bitbucket 和 Azure DevOps，需要 2.1.348 或更高版本；如果你用的是 API key 或云服务商，在那里只能获得评审和有限的监视能力。

文档：[`/ship`](https://code.claude.com/docs/en/ship-command)、[Auto-fix](https://code.claude.com/docs/en/claude-code-on-the-web#auto-fix-pull-requests)。

![图 23｜根据文档绘制的示意图：输入 /ship 后弹出确认「Commit your changes, push them and open a pull request, as you?」，Allow 一项说明将提交到 github.com 上的 acme/tide-board（私有）的 faster-export 分支、合并到 main，运行两个 git hook，涉及 src/export.js 和 test/export.test.js。](https://pbs.twimg.com/media/HaSx5rsbQAAYiCM.jpg)

## 12. 在任务完成前，先确定你要审阅什么

长时间运行的过程可能产出比你来得及审阅的更多改动。因此，在读代码之前，先让 Claude 指出它的输出、遗漏和决定。

![图 24｜「在读代码之前先确定要审什么」信息图：左侧是在读代码前的三个问题——哪项改动如果错了最难撤销？每项改动你运行了什么来检查？你没有检查什么、做了什么需要我知道的决定？；右侧示例答案分为「最难撤销」（本次没有：只改了一个文件、还没提交，风险在于重复检查）、「检查了什么」（同一份数据上新旧结果相同、3/3 项测试通过）、「没检查的」（另一份数据集、奇数值、内存使用、损坏的站点、其他调用方）、以及一个需要知道的决定（两个同名站点数据合并成一行，按要求保留）。底部提示这仍是 Claude 自己的说法，最好自己重复其中一项检查。](https://pbs.twimg.com/media/HaVOE55aEAAN3ff.jpg)

这是为此准备的 prompt：

*在我读代码之前：这些改动里哪些如果弄错了最难撤销？对每项改动，给我看你运行了什么来检查它。然后列出你没有检查的，以及任何我该知道的决定。*

对于技巧 3 里的导出功能，Claude 表示它在单一数据集上对比了新旧版本。它还指出原代码里一处奇特行为：如果两个站点同名，同一分钟的数据会被合并成一行。由于 prompt 要求输出一致，这一点被保留了下来。这两件事在合并前都值得知道，但注意这仍然只是 Claude 自己的说法，最好亲自重跑它的一项检查。

接下来，在 Changes 卡片里点击行数统计（例如 +12 -1），在对话旁边打开 diff。把鼠标悬停在一行上并点击 + 留下评论。你把评论发出去后，Claude 会处理它们。与其逐行阅读 Claude 写的每一行代码，不如把注意力放在那些难以或代价高昂回滚的改动上（比如认证、计费、删除数据、数据库迁移）。至于其他改动，就用技巧 1、5、6 里的检查。

顺带一提，如果你想在任务还在实现过程中就提问，用 Cmd+;（Windows 上 Ctrl+;）打开侧边聊天，或者输入 `/btw`。它可以读取到目前为止的会话内容，而且它的回答不会进入主对话。

**值得知道：** 在云端会话里，diff 可能漏掉尚未推送的改动。让 Claude 把这些改动提交并推送上去。在终端里，`/diff` 会在侧边栏打开改动。你需要在 git 仓库中、处于全屏模式（`/tui fullscreen`）、并且终端宽度至少 110 列。

文档：[在桌面应用中审阅改动](https://code.claude.com/docs/en/desktop#review-changes-with-diff-view)、[`/diff`](https://code.claude.com/docs/en/interactive-mode#review-changes-with-/diff)。

![图 25｜真实运行的示意图：右侧 Changes 面板展示 src/export.js 的 diff（+13 -11），左侧 Claude 回答「读代码前」的问题——最难撤销的是新的 exportCsv，因为客户可能已下载文件、无法收回；它对比了新旧版本、文件相同；没有检查的是只在单一数据集上对比；需要知道的决定是两个同名站点的同一分钟数据被合并成一行，旧代码如此且要求输出一致。](https://pbs.twimg.com/media/HaSx9PobAAAAKEg.jpg)

## 结论

完成一个大任务后，想想还有哪里需要你亲自介入 Claude 的工作。也许是你不得不粘贴一份日志，或者是做了一个你本来可以直接写下来的决定。修正那一个地方，然后朝更大的目标前进。

保留一份「哪些做法没成功」的清单，等新模型出来时再回头看看。不要因为觉得 Claude 会失败就预先缩减任务。把完整的都交给它，一起去找到它的边界。

希望这篇文章对你有帮助！

![图 26｜原文结尾的 Pangram 检测结果：「Human-Written」，AI 5%、AI-assisted 0%、Human 95%，分析认为大部分文字由人类撰写。](https://pbs.twimg.com/media/HaS5W1uaUAA9qLG.png)
