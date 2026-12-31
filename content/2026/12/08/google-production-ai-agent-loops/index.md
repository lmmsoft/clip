---
title: "Google 工程师如何构建生产级 AI agent 循环：四层 harness 工程｜中文全译"
date: 2026-12-08T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI 智能体", "Harness 工程", "上下文工程", "Agent 评测"]
extra:
  source: https://x.com/googlecloudtech/status/2129999268446400616
  hostname: x.com
  author: Logan Hennessy、Smitha Kolan
  original_title: "How Google engineers build production AI agent loops"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这篇文章把「模型好不好」和「harness 好不好」明确拆开，并给出一套可直接落地的四层结构：上下文管理、确定性护栏、语义与多模态评审、对 harness 自身的评测打分。对研发效能团队来说，它的价值不在于某个具体工具，而在于几个可迁移的判断：harness 决定 agent 在生产中的可靠性；让生成代码的模型自己判定「已经做完」会产生作者偏差；失败测试应当回灌进循环而不是终止运行；每次改 harness 都要用宏观基准和行为评测证明没有静默回归。文中「不错的模型配出色的 harness 胜过出色的模型配糟糕的 harness」属于作者的经验判断，没有给出可复现的量化数据，迁移到自己的代码库时需要重新测量。

**出处：** X（Twitter）长文，Google Cloud Tech（@googlecloudtech），作者 Logan Hennessy 与 Smitha Kolan（均为 Google Cloud 开发者关系高级工程师），2026 年 12 月 8 日（香港时间）。本文为全文中文翻译，覆盖原文全部章节、列表与图注；含 1 段介绍视频与图 1–4，图片引用原文地址，图内保留英文。

原文链接：[How Google engineers build production AI agent loops](https://x.com/googlecloudtech/status/2129999268446400616)

![封面｜Google Cloud：Google 工程师如何构建生产级 AI agent 循环](https://pbs.twimg.com/media/HY9HBmgWoAAEHb8.jpg)

一个不错的模型配上出色的 harness，始终胜过一个出色的模型配上糟糕的 harness。

AI 已经从补全单行代码，发展到像一个自主的软件工程师那样行动。驱动这一转变的，是循环工程（loop engineering）。

回想两三年前：你在聊天窗口里输入一段提示词，复制生成的代码，再粘贴进编辑器。遇到报错时，你把堆栈信息复制下来，原样贴回聊天窗口。你不断重复这个过程，直到代码能跑起来。换句话说，**你就是那个循环**。你是人类中间件，在模型和终端之间搬运状态、运行工具、检查输出，并决定什么时候停下。

大语言模型（LLM）本身是一个无状态的预测引擎：提示词进去，token 出来，状态随即重置。从提示词工程走向循环工程，意味着把你自己这个「复制粘贴的中间人」替换掉。

在这份指南里，我们会逐一走过四层结构，它们合起来构成一个你可以信任的生产级 agent 系统。

作者：Logan Hennessy，Google Cloud 开发者关系高级工程师；Smitha Kolan（[@smithakolan](https://x.com/smithakolan)），Google Cloud 开发者关系高级工程师。

![视频｜本文主题的出镜讲解](https://pbs.twimg.com/amplify_video_thumb/2129998336824401920/img/vOyIpl7bxtZaGFTh.jpg)

视频为出镜讲解，[点此观看 MP4](https://video.twimg.com/amplify_video/2129998336824401920/vid/avc1/1920x1080/DF7pWuvNhmYDfpNX.mp4?tag=29)。

## 什么是 agent 循环？

Agent 循环位于 agent harness 内部：harness 是夹在底层原始模型（如 Gemini 或 Gemma）与上层成品应用之间的软件层。harness 把模型当作一个固定的黑盒，围绕它构建系统，使其变得可靠。

打开 harness 往里看，位于中心的引擎其实很简单：取一个像 Gemini 这样的模型，为它配上工具（比如命令行、文件系统访问，或 Model Context Protocol（MCP）服务器），再把它包进一个 while 循环。

单看时，一个裸的 while 循环很脆弱。要把它变成生产环境中可信的系统，你必须在它周围工程化出四层，每一层解决引擎的一种特定失效模式：

- **第 1 层（Learn，学习）：** 解决无状态与上下文腐化
- **第 2 层（Guard，护栏）：** 解决作者偏差与假阳性的「绿色构建」
- **第 3 层（Review，评审）：** 解决隐蔽的技术债与视觉/UI 缺陷
- **第 4 层（Score，打分）：** 解决迭代 harness 时出现的静默回归

## 第 1 层：管理上下文窗口

![图 1｜第 1 层 · 学习：管理上下文窗口，解决无状态与上下文腐化。三路输入——简洁的上下文地图（AGENTS.md 仓库地图）、持久记忆（磁盘上的 Markdown 计划与任务列表）、模块化 agent 技能（按需加载的 Cloud Run 与 IAM 技能）——汇入组装好的上下文窗口，再交给 agent 循环（Gemini + 工具：CLI、文件、MCP）](https://pbs.twimg.com/media/HY9GkyoXQAAVEmP.jpg)

一个裸循环的第一种失效模式，是无状态与上下文腐化。

agent 循环的每一轮都从组装上下文窗口开始。给模型的上下文太少，它就会去猜无效的 CLI 参数或过时的 SDK；把一本上千页的手册一股脑塞进提示词，又会撑爆上下文窗口，同时模型还会跟丢任务。

第 1 层在 agent 行动之前管理上下文窗口。这分为三个部分：

1. **简洁的上下文地图：** 与其给一份会过时的大部头手册，不如给循环一张轻量的地图，比如 `AGENTS.md` 文件，告诉 agent 仓库如何组织、下一步该去哪里看。
2. **持久记忆：** 模型本身在两次运行之间会忘掉一切。对于长任务，循环用磁盘上的 Markdown 计划和任务列表，记录哪些做完了、哪些失败了、接下来做什么。
3. **模块化的 agent 技能与插件：** agent 不需要每一轮都带着 Cloud Run 或 IAM 的说明。相反，你把专门的工作流打包成磁盘上的 agent 技能。为了让这些技能的管理毫不费力，我们把它们打包成 [Google Cloud Developer Plugin](https://cloud.google.com/blog/topics/developers-practitioners/introducing-the-google-cloud-developer-plugin-for-ai-coding-agents)。直接安装进编码 agent（如 Claude Code、Antigravity 或 Codex）后，这个插件作为一个单一的包，为你的 agent 装上官方 Google Cloud CLI 护栏、认证模式，以及对 Developer Knowledge MCP 服务器的实时访问。harness 只在循环真正需要时，才动态拉入这些技能和文档。

这就是 agent 如何在不撑爆上下文窗口的前提下，即时学会新的领域专长。

## 第 2 层：确定性护栏与测试驱动开发

![图 2｜第 2 层 · 护栏：确定性护栏与 TDD，解决作者偏差与假阳性的绿色构建。agent 循环生成代码后，进入沙箱化执行环境，先过静态分析（linter、类型检查器、SAST/SCA），再过自动化测试套件（SDD 与 TDD、回归测试）；通过则「可进入评审」，失败则把错误回灌进循环，并更新技能、锁定回归测试](https://pbs.twimg.com/media/HY9GoxDXMAE4UiV.jpg)

第 1 层为你的循环提供了地图、记忆和技能。现在 agent 写代码、运行构建工具，看到零语法错误，然后停下了循环。任务完成，对吧？并不尽然。

执行时没有语法错误，并不意味着代码做了你想要的事。放任自流的话，裸循环会染上作者偏差：如果生成代码的模型同时决定什么算「足够好」，它会在第一次构建变绿时就宣布胜利。

第 2 层用快速、确定性的护栏把循环包起来：

- **沙箱化的执行环境**，让失控的命令碰不到生产环境。
- **静态分析工具**（linter、类型检查器、SAST、SCA 与结构化测试），强制执行你的架构约束。
- **自动化测试套件**，验证代码确实能工作。

所有这些护栏都与规格驱动开发（SDD）和测试驱动开发（TDD）结合在一起。当循环对着真实测试套件运行时，一个失败的测试不会终止这次运行，而是把错误直接回灌进循环，让 agent 修正自己的错误。当 agent 撞上盲区，你不要只是微调提示词，而要更新它的技能，并锁定一条回归测试，让这个错误不再发生。

## 第 3 层：语义与多模态评审

![图 3｜第 3 层 · 评审：语义与多模态批评，解决单元测试漏掉的技术债与 UI 缺陷。已通过第 2 层测试的绿色构建与 diff 进入解耦的批评环节：独立评审 agent（全新的 Gemini 上下文、标准审计）与多模态 UI 检查（无头浏览器、截图与视频）并行，结果送进评审门（语义与视觉检查）；通过则交由人类签核，发现问题则把诊断信息回灌进 agent 循环](https://pbs.twimg.com/media/HY9GtG2WgAAOqEi.jpg)

现在你的代码能编译、遵守模块边界，并通过第 2 层的每一个单元测试。可以合并了吗？还不尽然。

代码可以通过 100% 的单元测试，却依然是错的。也许它引入了某个 linter 抓不到的隐蔽技术债；也许这是一次前端改动，DOM 元素都在、测试因此通过，但真正的按钮渲染到了屏幕外五十像素处。

确定性测试只能抓住你想到要写断言的那些东西。第 3 层通过将生成与批评解耦，加入语义与多模态评审。做法如下：

- **独立的评审 agent：** 与其让编码 agent 给自己的作业打分，harness 会启动一个独立的评审 agent，对照你的工程标准来审阅 diff。例如，你可以在一个全新、无偏见的上下文窗口里提示 Gemini。
- **多模态 UI 检查：** 因为 Gemini 原生支持多模态，循环可以在无头浏览器里把应用跑起来，截取 UI 的截图或视频，并在人类工程师做最终签核之前，检查这个功能实际长什么样、行为如何。

如果这次评审标出了问题，这些诊断信息会直接回灌进循环，再走一轮。

## 第 4 层：评测并给 harness 本身打分

![图 4｜第 4 层 · 打分：评测并给 harness 打分，解决盲目迭代与静默回归。改动 harness（编辑 AGENTS.md、新增 MCP 工具、升级模型）后，运行第 1–3 层的 agent harness 会经过诊断测试台：宏观端到端基准（Terminal-Bench、DeepSWE、真实仓库）与快速行为评测（pytest 轨迹检查、工具调用序列）；最终汇成 harness 记分卡——E2E 解决率上升、轨迹检查通过、确认有增益](https://pbs.twimg.com/media/HY9GxJjW4AEYUow.jpg)

有了第 1、2、3 层，你就有了一个完整的运行时引擎，可以执行单个任务。第 4 层则像车库里的诊断测试台。

假设你调整了 `AGENTS.md` 文件、加了一个新的 MCP 工具，或者升级了模型。你测了一个特定任务，看到明显的改善。你怎么知道 agent 没有在另外十个任务上悄悄回归？

第 4 层在两个层面评测并给 harness 打分：

1. **宏观端到端基准：** 像 Terminal-Bench 或 DeepSWE 这样的套件，会把几十个真实的容器化仓库交给 agent，并给它端到端解决了多少任务打分。
2. **快速行为评测：** 宏观基准分数不会告诉你某处为什么回归。你还要对会话轨迹（agent 所做的确切工具调用序列）运行快速的、`pytest` 风格的检查。它在提示词含糊时有没有追问澄清？它在结束前真的调用了测试运行器吗？

没有第 4 层，迭代 harness 就是猜。有了它，你可以系统性地给每一次改动打分，并证明你的循环正在变好。

## 完整引擎：构建你自己的 agent 循环

一个不错的模型配上出色的 harness，始终胜过一个出色的模型配上糟糕的 harness。

当你把以下几件事组合起来——agent 如何通过上下文和技能学习、你如何用确定性测试为它设护栏、你如何评审它的工作，以及你如何随时间给 harness 打分——你就不再追逐那个完美的单条提示词，而是开始做循环工程。

你的团队现在在生产中使用 agent 吗？这四层里，哪一层在生产中最难做对？欢迎在回复里说说。
