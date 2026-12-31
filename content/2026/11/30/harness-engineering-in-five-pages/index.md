---
title: "Harness 工程五页通：上下文、工具、反馈与长任务｜中文全译"
date: 2026-11-30T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI 智能体", "Harness 工程", "上下文工程", "Agent 评测"]
extra:
  source: https://x.com/vineerpasam/status/2127110215455985751
  hostname: x.com
  author: Vineer（@vineerpasam）
  original_title: "Harness Engineering in 5 pages"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这是一份把「agent 外围工程」压缩成五张图的速查：harness（模型外面的整套脚手架）如何决定同一个模型的表现，上下文、工具、反馈和长任务各自该怎么设计。对研发效能团队来说，它最有价值的判断是：模型能力的差距可以靠环境设计追平——把错误变成永久性的规则或检查，让 agent 自己验证，把长任务拆给规划、构建、评估三个角色。文中「OpenAI 团队五个月零手写代码」「Anthropic 示例应用 200 多项功能」都来自原文所引组织的具体案例，迁移到别的代码库、语言与模型时必须重新测量。

**出处：** X（Twitter）图文推文，作者 Vineer（@vineerpasam），2026 年 11 月 30 日（香港时间）发布。原文是 5 张英文信息图（第 1–5 页），本文按原图页码顺序逐页全文翻译，覆盖五页的全部章节、条目与图示文字；图片引用原文托管地址，图内文字保留英文原貌。

原文链接：[Harness Engineering in 5 pages](https://x.com/vineerpasam/status/2127110215455985751) · [作者主页](https://x.com/vineerpasam)

![封面｜Agent = 模型 + harness，三层工程嵌套关系](https://pbs.twimg.com/media/HYUDQqebYAEUycp?format=jpg&name=large)

## 一、关于 harness 本身

![图 1｜Agent 的构成与三层工程（原文第 1/5 页）](https://pbs.twimg.com/media/HYUDQqebYAEUycp?format=jpg&name=large)

### Agent = 模型 + harness

- 模型是大脑。harness 是它周围的一切。
- 指令、工具、记忆、循环、权限和检查，全都是 harness。
- 同一个模型可以因为 harness 不同而大放异彩，也可以彻底拉胯。
- Claude Code 和 Codex 就是包在模型外面的 harness。

### 三层工程

- Prompt engineering（提示工程）：写好一条指令。
- Context engineering（上下文工程）：决定模型每一步能看到的一切。
- Harness engineering（harness 工程）：设计 agent 工作的整个环境。

三层是嵌套关系：harness 工程在最外层，管的是工具、循环、权限和检查；往里一层是上下文工程，管模型每一步看到的内容；最内层是提示工程，也就是那一条好指令，指向模型本身。

### 每个错误都变成永久修复

- 当 agent 做错时，不要只把这一次改对。
- 要改 harness，让这个错误不可能再发生。
- 小修复：往 AGENTS.md 里加一行。大修复：造一个工具或一项检查。
- 久而久之，agent 第一次就能做对的事情会越来越多。

### 工程师的工作升了一级

- 在 OpenAI，一个团队五个月交付了一款产品，没有手写一行代码。
- 它的工程师设计环境、设定优先级、检查结果。
- 当 agent 失败时，他们问的是：缺了哪个工具、规则或文档？

### 好的 harness 不会把人去掉

- 它把人的注意力引向那些需要判断的决策。
- 而且它需要持续投入建设，从来不是一次性配置。

## 二、关于上下文

![图 2｜上下文预算与 AGENTS.md 作为地图（原文第 2/5 页）](https://pbs.twimg.com/media/HYUDV2-bsAAdrBB?format=jpg&name=large)

### 上下文就是模型能看到的一切

- 模型只知道此刻上下文窗口里有什么。
- 指令、文件、工具结果和历史，都在争夺这点空间。
- 太多会淹没重点；太少会留下空白，模型只能靠猜来填。
- 窗口越满，回忆越差。人们把这叫 context rot（上下文腐化）。
- 把上下文当作预算：每个 token 都应该挣得自己的位置。

### AGENTS.md 是地图，不是手册

- AGENTS.md（或 CLAUDE.md）是 agent 最先读的说明文件。
- OpenAI 把它保持在约 100 行，指向更深的文档。
- 一个巨大的单文件会失败：当一切都重要时，就什么都不重要。
- 每一行留在那里，都应该是因为 agent 曾经在这里出过错。

图示里，约 100 行的 AGENTS.md 说明「怎么构建和测试」「文档放在哪里」「从错误里学到的规则」，然后指向 `docs/architecture.md`、`docs/testing.md`、`docs/plans/checkout.md`、`skills/deploy/SKILL.md`——这些文件只在任务需要时才被打开。

### 不在仓库里，就不存在

- agent 看不到聊天线程、会议，或其他工具里的文档。
- 把计划、规格和决策作为文件放进仓库，就放在代码旁边。
- OpenAI 把设计文档、计划和技术债清单都版本化在仓库里。

### 只在需要时加载细节

- Skills 和工具文档可以按需加载，而不是一开始就全部塞进去。
- agent 先看到一行摘要，需要时再打开其余部分。
- Agent Skills 就是这样工作的：先给名称和描述，用到时再给细节。

### 保持窗口干净

- 当窗口开始填满时，compaction（压缩）会把旧历史总结掉。
- 大的输出写进文件，agent 只读它需要的那一部分。
- 子 agent 在自己的干净上下文里处理旁支任务，然后汇报回来。

## 三、关于工具

![图 3｜工具、沙箱、权限分级与 hooks（原文第 3/5 页）](https://pbs.twimg.com/media/HYUDZ8PasAA9DiO?format=jpg&name=large)

### 工具是 agent 的手

- 每个工具都是一个函数，有名称、描述和带类型的输入。
- shell 是最强大的工具：有了它，agent 几乎能运行任何东西。
- MCP 是把外部工具和数据接入 agent 的开放标准。
- 清晰的名字和描述，和背后的代码同样重要。

### 更少、更锋利的工具

- 功能重叠的工具会让模型困惑，不知道该选哪一个。
- 只返回 agent 需要的东西：简短的结果和清晰的错误。

### 在沙箱里运行

- agent 会运行自己写的代码，所以要把它隔离在容器或 VM 里。
- 给每个任务自己的副本，比如一个带着自己运行中应用的 git worktree。
- 任务完成后，把整个环境丢掉。

权限分为三档：

- **Always allowed（总是允许）**：读取和搜索文件；运行测试和 linter。
- **Ask a human first（先问人）**：安装、push、部署；发送消息、花钱。
- **Never（绝不允许）**：碰生产数据；读取密钥。

### 权限决定爆炸半径

- 安全操作放手允许，风险操作先问人。
- 永远不要给 agent 超过任务所需的权限。
- 记录每一个动作，让任何人都能回看发生了什么、为什么。

### 给 agent 眼睛

- 看不到结果的 agent 只能靠猜。
- 让它驱动浏览器、截图，并读取日志和指标。
- OpenAI 给每个任务配了自己的应用、日志和指标，供 agent 查询。
- 它的 agent 像工程师一样，用 LogQL 查日志、用 PromQL 查指标。

### Hooks 总会执行

- Hooks 是在固定时点运行的代码，比如工具调用之前，或编辑之后。
- 和指令不同，它们不能被跳过：格式化、lint、拦截某条命令。
- 对任何绝不能被打破的规则，就用它们。

## 四、关于反馈

![图 4｜事前指南与事后传感器的循环（原文第 4/5 页）](https://pbs.twimg.com/media/HYUDcBoagAA3MAm?format=jpg&name=large)

### Agent 必须知道自己在什么时候错了

- 没有反馈，agent 会把它第一次的猜测就直接交付出去。
- 快速、清晰的信号让它能在人看到之前修正错误。
- 反馈越快，同一段时间里能跑的循环就越多。

### 事前指南，事后传感器

- Guides（指南）在 agent 行动前引导它：指令、示例、模板。
- Sensors（传感器）在事后检查结果：测试、linter、类型检查、评审。
- Guides 防止错误；Sensors 抓住那些漏过去的错误。

图示的循环是：Guides →（before）→ Agent acts（写、运行、编辑）→（after）→ Sensors（测试、linter、评审）→ Done；失败会沿着箭头回到 agent，再来一轮。

### 优先用代码做检查

- 代码检查快、便宜，而且每次给出相同的答案。
- 基于模型的检查处理需要判断的问题，比如「这段可读吗？」
- 代码检查能覆盖的都用代码，其余交给模型。

### 让错误信息会教学

- 一个能说清「哪里错了、怎么修」的 linter，能让 agent 自己修好。
- 结构化测试可以强制架构，比如哪些层可以调用哪些层。
- OpenAI 的 lint 消息就是写给 agent 读的，连修复方法一起写进去。

### 把重复的评审变成规则

- 如果评审者两次指出同一个问题，就把它编码成测试或 lint 规则。
- 这样 agent 在评审之前就能抓住它，而不是之后。
- OpenAI 把它的「黄金原则」写进仓库，并用代码强制执行。

### 像用户一样测试

- 单元测试不够。让 agent 端到端地把应用点一遍。
- 在 Anthropic 的测试里，浏览器检查抓到了单靠代码漏掉的 bug。
- 绝不要让 agent 在检查之前，就把工作标记为完成。

## 五、关于长任务 agent

![图 5｜长任务的清单、交接与角色拆分（原文第 5/5 页）](https://pbs.twimg.com/media/HYUDXVHacAAdlUR?format=jpg&name=large)

### 每个会话都从失忆开始

- 长任务会横跨许多上下文窗口，而每一个新窗口都从空白开始。
- 放任不管，agent 会重复劳动、弄坏东西，或者过早宣布胜利。

### 给下一班留交接笔记

- 维护一个进度文件：做完了什么、下一步是什么、哪里坏了。
- 每一步之后都提交到 git，写清晰的提交信息。
- 每个会话都先读笔记和 git log，然后再运行应用。

### 把目标变成清单

- 把请求展开成一份功能列表，一开始全部标记为失败。
- Anthropic 的示例应用，清单上有 200 多项功能。
- 它用 JSON，因为模型不太可能像改 Markdown 那样去改写它。

```json
[
  { "feature": "sign up",  "passes": true  },
  { "feature": "log in",   "passes": true  },
  { "feature": "search",   "passes": false },
  { "feature": "checkout", "passes": false }
]
```

每项功能一开始都是失败；agent 只有在测试过之后，才把它翻成 `true`。

### 一次只做一项功能

- 想一次做完所有事情的 agent，会留下半成品。
- 完成一项功能、测试它、提交，然后再挑下一项。
- 一个 setup 脚本让每个会话不必再摸索怎么把应用跑起来。

### 拆分角色

- 规划者（planner）把请求变成清晰的规格。
- 构建者（builder）一次一块地把它做出来。
- 独立的评估者（evaluator）测试结果。agent 给自己的作品打分总是太宽容。

### 按计划对抗腐化

- agent 会复制它看到的模式，包括坏模式，所以质量会漂移。
- OpenAI 的团队起初每个周五手动清理 agent 写的代码。
- 后来后台 agent 接手，自动开一些小的清理 PR。
