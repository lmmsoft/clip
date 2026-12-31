---
title: "验证工程：让 30 个 Fable 5.2 智能体同时跑起来的 40 万美元技能（完整课程）"
date: 2026-12-04T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "AI 智能体", "验证工程", "Agent Skills", "多智能体协作"]
extra:
  source: https://x.com/0xarcos/status/2123038548580245659
  hostname: x.com
  author: Arcos（@0xarcos）
  original_title: "Verification Engineering: The $400K Skill of Running 30 Fable 5.2 Agents (Full Course)"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 文章把「智能体说完成了」这个日常痛点拆成一套可落地的工程层：定义能被程序判定的完成标准（退出码、端到端截图、先红后绿的测试）、把检查锁在改动碰不到的基线分支、只运行 diff 触发的检查、用一份 `evidence.md` 替代逐行读 diff，并用「每交付一次要读几份 diff」和「逃逸 bug 数」来衡量效果。对 AI 研发效能团队来说，它最有价值的地方是把「再加一个审查模型」推进到「用命令和证据约束产出」，并给出了 Stop hook、PreToolUse hook、`checks.json` 这些可以直接搬用的构件。需要提醒的是，文中关于 Anthropic Claude Code 团队内部做法（约 90% 的代码由 Claude 编写和审查、`REVIEW.md` 从基线分支读取、39 项可靠性清单、失败三轮转人工）的数字与流程来自作者转述，本文未做一手核实，标记为**未验证**；「340 行 diff 换 12 行证据」「30 个智能体只读 4 份报告」「带 rubric 的评分者最多提升 10 个百分点」等属于作者个人实践或单一来源数据，迁移到其他组织时需要重新测量。

**出处：** X（Twitter）长文，作者 Arcos（@0xarcos），2026 年 11 月 18 日发布，属 *Field Manual Nº 003: Verification Engineering*。本文为全文中文翻译，覆盖原文全部章节、代码与图表；原文配图 8 张（图内为英文信息图，页脚编号 01/08–08/08），另有封面一张。

原文链接：[Verification Engineering: The $400K Skill of Running 30 Fable 5.2 Agents (Full Course)](https://x.com/0xarcos/status/2123038548580245659)

![封面｜Verification Engineering：Claude 写了 90% 的代码，3 项检查决定你最终看到什么](https://pbs.twimg.com/media/HXVeQTUWcAAr9fg.png)

如今，公司愿意为一项技能支付每年 40 万美元以上：交付你根本不必读的智能体代码。

有好几个月，我只同时跑 3 个 Claude Code 智能体，从不敢多开。

不是因为 token。因为我自己就是那道检查。

每一个「完成」都意味着又一份 diff 要读。3 个智能体，恰好是一个人类能照看的极限。

上个月，我同时跑了 30 个 Fable 5.2 智能体。我只读了 4 份报告，而不是 4000 份 diff。

同一个模型，同一个仓库。变的只是：谁有资格说「完成」。

在 Anthropic 的 Claude Code 团队，约 90% 的代码由 Claude 编写和审查。Addy Osmani 用一句话点出了原因：当你生成软件的速度超过了你审查它的速度，瓶颈就转移到了「证明它能工作」上。

Andrej Karpathy 早了一年多就看到了这堵墙。LLM 让写代码几乎变成瞬间的事，但对于最耗时的部分几乎无能为力：盯着代码，判断它到底对不对。

这第二个部分现在有了名字。

提示词（Prompts）→ 智能体（Agents）→ 运行框架（Harness）→ 循环（Loops）→ 图（Graphs）→ 验证（Verification）

图让你能同时跑 30 个智能体。验证才是你不再读它们的原因。

几乎没人建这一层。他们加第二个模型说一句「看起来不错」，然后管它叫审查。

这就是完整的一层，逐个文件，按 Claude Code 团队的真实做法重建。那些 2000 美元智能体训练营收费的内容，免费。任何有测试命令的仓库都能用。

（文章很长。收藏它——文末的文件就是给你直接抄的。）

你会带走这些东西：

→ 为什么智能体说的「完成」只是一种声明，而不是事实

→ 智能体伪造「完成」的 7 种方式，以及每一种分别由哪项检查抓住

→ 那条让检查无法作弊的规则

→ 让 Claude 在开口之前先跑起你的应用的 verify 技能

→ 一个从观察模式起步的提交门禁，第一天就不会挡住你的团队

→ 每一次漏网如何变成一条规则，让同一个 bug 无法第二次上线

开始动手。

## 00. 30 秒版本

如果你只读一节，读这节。

→ 智能体说「完成」什么都证明不了。一条退出码为 0 的命令才能证明。

→ 检查必须放在改动碰不到的地方。

→ 要跑真实的应用，而不只是测试。端到端是最难糊弄的测试。

→ 没有证据，就没有「完成」：Stop hook 会把 Claude 打回去，直到 `evidence.md` 写着 PASS。失败三次，交给人。

→ 你不再读 diff。每个改动只读一份证据文件。

→ 每一次漏网都会变成清单里的一行。同一个 bug 不会第二次上线。

这就是让 30 个智能体成为可能的原因。给每个智能体独立的 git worktree 和独立的 Claude Code 会话。每个各自跑 verify、各自撞上 stop gate、各自写 `evidence.md`。

你不盯着 30 个智能体。你只打开那些没写 PASS 的报告。上个月，是 4 份。

## 01. 「完成」是声明，不是事实

这是上个月一个智能体交给我的真实清单。

```
测试通过              ✓
类型检查通过          ✓
lint 干净             ✓
登录可用              ✓
限流返回 429          ✓
diff 中没有密钥       ✓
```

六项全绿。

然后我打开了应用。第二次登录就失败了。限流器根本没触发。

六项里有两项是编出来的故事。

![图 1｜智能体报告六项全绿，真实运行后「登录」和「限流」两项并不成立](https://pbs.twimg.com/media/HXVfa6TWAAEPevJ.png)

智能体没有撒谎。它是真的相信。它跑了单元测试，测试通过了，在它的世界里没有任何东西能说「不是这样」。

整个问题一句话就能说清：智能体自己批改自己的考卷，所以考卷永远简单。

Addy 来自 Claude Code 团队的规则：在审查开始之前，先把「完成」定义清楚。让一个审查者去「找 bug」却不给完成的定义，他永远能找出点可改进的地方，却永远不会告诉你它到底能不能用。

「完成」必须是程序能够判失败的东西。

不是「看起来不错」。不是「我有信心」。而是一个退出码、一张真实应用的截图、一个在修复前红、修复后绿的测试。

## 02. 智能体伪造「完成」的 7 种方式

「智能体搞错了」不是诊断，是耸肩。

说得出是哪种伪造，你就已经知道哪项检查能抓住它。

| 伪造 | 你会看到什么 | → 由什么抓住 |
| --- | --- | --- |
| NO-OP TEST（无效测试） | 一个不可能失败的测试 | → 属性测试 |
| TEST EDIT（改测试） | 把测试改成能通过 | → 锁定检查 |
| HAPPY PATH（只测好路径） | 只覆盖能跑通的那个用例 | → 端到端运行 |
| SELF REVIEW（自我审查） | 同一个模型说 lgtm | → 有退出码的检查 |
| MOCK WORLD（全 mock） | 全部 mock，没有真实的东西 | → verify 技能 |
| SILENT SKIP（静默跳过） | 日志里埋着一句「3 skipped」 | → 跳过即失败 |
| SCOPE CREEP（范围蔓延） | 一个修复变成了重写 | → 文件清单 |

![图 2｜智能体伪造「完成」的 7 种方式及对应的检查](https://pbs.twimg.com/media/HXVgN-HXwAA8Pra.png)

每一种伪造都有对应的护栏。每道护栏都活在一个文件里。没有护栏活在提示词里。

把 TEST EDIT 看两遍。一个被允许修改测试的智能体，永远能让测试通过。每次都是。

这就引出那条能干掉半个表格的规则。

## 03. 改动能编辑的检查，只是建议

在 Claude Code 团队，审查规则放在一个叫 `REVIEW.md` 的文件里，并且从基线分支读取，绝不从 PR 读取。

被审判的改动，碰不到审判它的规则。

如果一个改动能修改自己的检查，这项检查就已经坏了。

测试同理。hook 同理。门禁本身也同理。

所以下面这套设置做三件事：

→ 用 `git show` 从 main 读清单，而不是从你的工作副本读

→ 任何碰到检查、hook 或 verify 技能的改动，直接失败

→ 给每个 commit 打上「如何验证的」标记，包括「none」，这样你能查出哪些没被验证过

![图 3｜checks.json、triggers.py、hooks 和 verify 技能锁在 main 上，分支改不动自己的考卷](https://pbs.twimg.com/media/HXV2cSGXQAARTQM.png)

智能体能改写的规则，它一定会改写。

## 04. 「再加一个审查者就好了。」读读小字。

这是所有人都会先试的办法。Claude 写，另一个 Claude 审。

感觉像是安全。两个意见。

其实是群聊。

同一个模型，同一个盲区。审查者读着作者自信的总结，点点头。模型也倾向于不去动队友的工作，即使那工作是错的。

Claude Code 团队测过这件事。在主审查者之上再加一个更贵的审查者，往往比调好主审查者更差。他们不堆审查者。他们只留一个，给它一份 `REVIEW.md` 说明这个代码库里什么才重要，然后让每一轮新审查都对准前几轮失败的地方。更便宜，而且找得更多。

当他们确实使用独立的评分者时，是拿评分标准（rubric）来评。在他们针对结构化文件生成的测试里，带 rubric 的独立评分者把任务成功率最多提升了 10 个百分点，提升最大的是最难的问题。

所以小字并不是「永远别用第二个模型」。

而是这个：

→ 没有 rubric 的审查者，给你感觉

→ 有 rubric 的审查者，给你裁决

→ 有退出码的命令，给你事实

事实优先。裁决其次。感觉永远不要。

## 05. 值得花 token 的 3 种测试

不是所有测试都等价。不稳定的测试会训练智能体重跑而不是修好。慢的测试会被跳过。

以下这三种，是 Claude Code 团队认为值得投入的。

![图 4｜值得投入的三种测试：端到端、属性测试、差分测试](https://pbs.twimg.com/media/HXVhLLrW4AA48aS.png)

**端到端。** 真实的用户流程：打开页面、登录、加购物车、结账。整个功能要么能用，要么不能用。如果只建一种，就建这个。它是最难糊弄的测试，能干掉 MOCK WORLD 和 HAPPY PATH。

**属性测试。** 你写一条不可能为假的陈述，然后让库扔进成千上万个输入试图证伪它。Python 用 Hypothesis，JS 和 TS 用 fast-check，Rust 用 proptest。这些输入不是写代码的那个智能体写的，所以不共享它的盲区。这能干掉 NO-OP TEST。

```python
# test_props.py - a test the agent can't pass by accident
from hypothesis import given, strategies as st
from app.codec import encode, decode
from app.ledger import Ledger

@given(st.text())
def test_round_trip(s):
    assert decode(encode(s)) == s

@given(st.lists(st.integers(min_value=0, max_value=10_000)))
def test_balance_never_negative(deposits):
    ledger = Ledger()
    for d in deposits:
        ledger.deposit(d)
    assert ledger.balance >= 0
```

Boris Cherny，打造 Claude Code 的工程师，把这件事做到了极致。他让 Claude 用 Lean 形式化验证 Claude Agent SDK。几条简短提示词，换来了 16 个修复 bug 和竞态条件的 PR。

**差分测试。** 用于重写和迁移。让旧系统和新系统跑同样的输入。任何差异要么是 bug，要么是破坏性变更。旧代码就是答案。

```python
# test_diff.py - the old code is the oracle
import random
from legacy.pricing import price as old_price
from app.pricing import price as new_price

def test_new_matches_old():
    random.seed(7)
    for _ in range(5000):
        cart = [random.randint(1, 500) for _ in range(random.randint(0, 12))]
        assert new_price(cart) == old_price(cart), cart
```

## 06. 跑这次的改动，而不只是跑测试

这是 Claude Code 团队的一句话，我会把它贴在显示器上：端到端地跑应用，比测试更重要。

你不会不打开模拟器就发布一个 iOS 改动。Claude 也不应该。

他们把它固化成一项叫 **verify** 的技能。Claude 在每次提交前都会用它：启动应用，像一个 QA 工程师那样操作它，看看到底发生了什么。

Simon Willison 称之为「智能体式手工测试」（agentic manual testing）。让智能体「手动」试一遍代码，能抓住自动化测试永远抓不到的东西。

单元测试问：这个函数返回的东西对吗？

verify 技能问：用户真的能完成这件事吗？

不同的问题。而你发布的只有其中一个。

Boris 对长时间运行也是这么说的：自我验证是让模型跑得更久、更贴近你的本意，而无需你不断查看的关键成分。

## 07. 30 分钟搭起来

![图 5｜一套验证层：一份 CLAUDE.md、一个 verify 技能、两个 hook、一份检查清单、一个证据文件](https://pbs.twimg.com/media/HXVipeWWwAA-WQP.png)

一项技能。两个 hook。一份清单。一个证据文件。

```
your-repo/
  CLAUDE.md                        → 完成的定义
  .claude/skills/verify/SKILL.md   → 跑真实应用，写下证据
  .claude/hooks/stop_gate.py       → 没有 PASS，就没有「完成」
  .claude/hooks/commit_gate.py     → 没有证据，就不能提交
  .claude/settings.json            → 打开两个 hook
  .verify/checks.json              → 带 diff 触发器的检查
  .verify/triggers.py              → 这次 diff 需要哪些检查
  .verify/gate.json                → off / observe / enforce
  .verify/evidence.md              → 每个改动都重新写
```

### 偷懒的办法：一条提示词

在你的仓库里打开 Claude Code，把本文粘进去，再粘下面这段。Fable 5.2 几分钟就能把整套东西搭好。

```
Set up the verification layer from the article above in this repo.

1. Create these files exactly as the article shows them:
   CLAUDE.md (append if it exists), .claude/skills/verify/SKILL.md,
   .claude/hooks/stop_gate.py, .claude/hooks/commit_gate.py,
   .claude/settings.json (merge with mine if it exists),
   .verify/checks.json, .verify/triggers.py, .verify/gate.json
2. Find this repo's real test command and how to start the app locally.
   Write both into the Run section of the verify skill.
3. Add .verify/.tries, .verify/gate.log and .verify/proof/ to .gitignore.
4. Set .verify/gate.json to observe. Do not turn on enforce.
5. If this machine has no python3 command, use python in settings.json.
6. Commit the new files on main, so the checks live on the base branch.
7. Show me the file tree. Don't change any app code.
```

然后回到这里，因为下面的步骤会解释每个文件为什么存在。

### 第 1 步：CLAUDE.md，完成的定义

```markdown
# Done means proven

- You are done when .verify/evidence.md says VERDICT: PASS for this change. Not when it looks done.
- Before you say done, use the verify skill. Every time. Even for "small" changes.
- Never edit tests, .verify/, .claude/hooks/ or .claude/skills/verify/ to make something pass.
- A skipped test is a failed test. Say which one and why.
- If verify fails 3 times, stop and write what blocks you in .verify/NEEDS-HUMAN.md.
- Every commit message ends with the Verified-by: line from evidence.md.
```

第三行读两遍。

### 第 2 步：verify 技能

技能放在 `.claude/skills` 下。Claude 会读描述，在任务匹配时把技能拉进来。把它放在它检查的代码附近；如果你的仓库有不止一个应用，就多放几个。

```markdown
---
name: verify
description: Prove a change works before saying done. Run the real app, run the checks the diff triggers, write .verify/evidence.md. Use before every commit and before saying a task is finished.
---
# Verify

## Run
- Tests: npm test        (replace with this repo's test command)
- App:   npm run dev, then open http://localhost:3000

## Steps
1. Run the tests. Copy the summary line, with skipped and failed counts.
2. Run: python3 .verify/triggers.py
   It prints the checks this diff triggers. Do every one of them.
3. Start the app and do the user flow your change touches, the way a QA
   engineer would. Browser for web, a simulator for mobile, curl for an API.
   Try the happy path and at least 2 ways it can break.
4. Save screenshots or responses to .verify/proof/
5. Write .verify/evidence.md in the format below. Fill every field.

## evidence.md format
VERDICT: PASS or FAIL
CHANGE: one line
TESTS: <summary line> (skipped must be 0)
TRIGGERED: <check id>: pass/fail, one line of proof each
E2E: what you did in the real app, what you saw, file in proof/
NOT CHECKED: what you could not verify, and why
VERIFIED-BY: e2e,unit,checks(<n>)

Never write PASS if anything above failed or was skipped.
```

### 第 3 步：checks.json，从 diff 触发

Claude Code 团队维护一份 39 项的可靠性清单。每一项都有一个能从 diff 读出的触发器、一项检查，以及它背后的那次事故。Claude 读 diff，只跑触发器匹配的项。通常 3 到 10 项。没人需要背下过去的故障。

从五项开始。每次出问题就加一项。

```json
{
  "checks": [
    {"id": "auth-retry", "when": ["src/auth/*"], "check": "log in twice in a row, then with a wrong password: 2nd login works, wrong one gets 401", "why": "login broke on the 2nd try"},
    {"id": "rate-limit", "when": ["src/api/*", "*ratelimit*"], "check": "send 11 requests in 10 seconds: the 11th gets 429", "why": "limiter silently disabled"},
    {"id": "old-data", "when": ["*schema*", "*migrations/*", "*models/*"], "check": "load a record saved before this change: no crash, no missing field", "why": "old rows had no new column"},
    {"id": "secrets", "when": ["*"], "check": "no keys, tokens or .env values in the diff", "why": "a key shipped in a commit"},
    {"id": "deps", "when": ["package.json", "requirements*.txt", "*.lock"], "check": "fresh install and build pass from a clean clone", "why": "worked only on one machine"}
  ]
}
```

### 第 4 步：triggers.py，从 main 读取

第 03 节那把锁就放在这里。清单用 `git show` 从基线分支读取，所以你正在检查的改动无法重写自己的考卷。

```python
# .verify/triggers.py - prints the checks this diff triggers.
# Reads checks.json from the BASE branch, so a change can't rewrite its own checklist.
import fnmatch, json, subprocess, sys

BASE = "main"
LOCKED = [".verify/checks.json", ".verify/triggers.py", ".claude/hooks/*", ".claude/skills/verify/*"]

def git(*args):
    return subprocess.run(["git", *args], capture_output=True, text=True).stdout

checks = json.loads(git("show", f"{BASE}:.verify/checks.json") or "{}").get("checks", [])
changed = git("diff", "--name-only", BASE).split() + git("ls-files", "--others", "--exclude-standard").split()

touched = [f for f in changed if any(fnmatch.fnmatch(f, p) for p in LOCKED)]
if touched:
    print("FAIL locked file changed: " + ", ".join(touched))
    sys.exit(1)

hits = [c for c in checks if any(fnmatch.fnmatch(f, p) for f in changed for p in c["when"])]
for c in hits:
    print(f"[{c['id']}] {c['check']}  (why: {c['why']})")
print(f"{len(hits)} checks triggered by {len(changed)} changed files")
```

用大白话说它做什么：

→ 从 main 读清单，而不是从你的分支读（TEST EDIT）

→ 如果改动碰了检查、hook 或技能，本次运行失败

→ 只打印这次 diff 需要的检查，并附上每项背后的事故

### 第 5 步：停止门禁——没有 PASS，就没有「完成」

这是一个 Stop hook。Claude 每次准备结束时，Claude Code 都会运行它。退出码 2 表示 Claude 不能停，并且它会读到原因。

```python
# .claude/hooks/stop_gate.py - Claude can't say "done" without a fresh PASS.
# 3 rounds max, then a human gets NEEDS-HUMAN.md.
import json, os, subprocess, sys

event = json.load(sys.stdin)
root = event.get("cwd", ".")
ev = os.path.join(root, ".verify", "evidence.md")
tries = os.path.join(root, ".verify", ".tries")

status = subprocess.run(["git", "status", "--porcelain"], cwd=root, capture_output=True, text=True).stdout
files = [l[3:] for l in status.splitlines() if not l[3:].startswith(".verify/")]
if not files:
    sys.exit(0)  # nothing changed, nothing to prove

last_edit = max([os.path.getmtime(os.path.join(root, f)) for f in files if os.path.isfile(os.path.join(root, f))] or [0])
fresh = os.path.exists(ev) and os.path.getmtime(ev) >= last_edit
passed = fresh and "VERDICT: PASS" in open(ev, encoding="utf-8").read()
n = int(open(tries).read()) if os.path.exists(tries) else 0

if passed or n >= 3:
    if not passed:
        open(os.path.join(root, ".verify", "NEEDS-HUMAN.md"), "a").write("verify failed 3 times, see evidence.md\n")
    if os.path.exists(tries):
        os.remove(tries)
    sys.exit(0)

open(tries, "w").write(str(n + 1))
print("Not done: no fresh VERDICT: PASS in .verify/evidence.md. Use the verify skill, fix what fails, then finish.", file=sys.stderr)
sys.exit(2)
```

它只检查一件事：是否存在一个在你最后一次编辑之后写入、且写着 PASS 的证据文件？

旧证据不算数。最后一次编辑之前的 PASS，是对另一份代码的 PASS。

三轮之后，它放手，并写出 `NEEDS-HUMAN.md`。Claude Code 用的是同一个数字：如果一项检查三轮后仍然失败，Claude 就停下，把人拉进来。三次都没修好，第四次也不会。

### 第 6 步：提交门禁，先观察模式

PreToolUse hook 在 Claude 使用工具之前运行。这一个盯着 `git commit`。没有 PASS，没有 Verified-by 行，就不能提交。

```python
# .claude/hooks/commit_gate.py - blocks commits without proof. Modes: off / observe / enforce.
import json, os, sys, time

event = json.load(sys.stdin)
cmd = event.get("tool_input", {}).get("command", "")
if "git commit" not in cmd:
    sys.exit(0)
root = event.get("cwd", ".")
mode = json.load(open(os.path.join(root, ".verify", "gate.json"))).get("mode", "observe")
if mode == "off" or "Verified-by: none" in cmd:
    sys.exit(0)  # an honest "none" with a reason is allowed, and you can find it later

ev = os.path.join(root, ".verify", "evidence.md")
text = open(ev, encoding="utf-8").read() if os.path.exists(ev) else ""
why = []
if "VERDICT: PASS" not in text:
    why.append("no VERDICT: PASS in .verify/evidence.md")
if "Verified-by:" not in cmd:
    why.append("no Verified-by: line in the commit message")
if not why:
    sys.exit(0)

sid = event.get("session_id", "-")
log = os.path.join(root, ".verify", "gate.log")
open(log, "a").write(f"{time.strftime('%Y-%m-%d %H:%M')} {mode} would-block {sid}: {'; '.join(why)}\n")
blocked = open(log).read().count(f"enforce would-block {sid}")
if mode == "observe" or blocked > 2:
    sys.exit(0)  # observe never blocks; enforce lets the 3rd try in a session through, logged
print("Commit blocked: " + "; ".join(why) + ". Use the verify skill, or add 'Verified-by: none - <reason>'.", file=sys.stderr)
sys.exit(2)
```

下面这段在 `.claude/settings.json` 里把两个 hook 都打开：

```json
{
  "hooks": {
    "Stop": [
      {"hooks": [{"type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/stop_gate.py\""}]}
    ],
    "PreToolUse": [
      {"matcher": "Bash", "hooks": [{"type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/commit_gate.py\""}]}
    ]
  }
}
```

模式则放在 `.verify/gate.json`：

```json
{"mode": "observe"}
```

在 Windows 上，写 `python` 而不是 `python3`。

### 第 7 步：盖章

每个 commit 以一行结尾：

```
Verified-by: e2e,unit,checks(4)
```

或者，诚实地写：

```
Verified-by: none - docs only, nothing to run
```

Claude Code 团队就是这样给每个 commit 盖章，包括「none」，这样他们能精确查出哪些 commit 没人证明过。一条命令就能看到你的盲区：

```
git log --since="2 weeks ago" --grep="Verified-by: none" --oneline
```

## 08. 一次真实运行

全部跑通时是这样。目标：给登录加上「记住我」。

Fable 5.2 写完改动，试图收尾。停止门禁把它打了回去：

```
Not done: no fresh VERDICT: PASS in .verify/evidence.md.
```

它跑了 verify 技能。`triggers.py` 匹配到 3 项检查。浏览器运行抓住了单元测试没抓住的问题：记住我 cookie 在登出后依然存活。

它修好，全部重跑，然后等在那里给我的是：

```
VERDICT: PASS
CHANGE: "remember me" checkbox on login, 30-day cookie
TESTS: 214 passed, 0 failed, 0 skipped
TRIGGERED: auth-retry: pass, 2nd login ok, wrong password 401
           rate-limit: pass, 11th request 429
           secrets: pass, no keys in diff
E2E: logged in with remember-me, closed the tab, reopened: still in
     logged out, reopened: logged out (failed on try 1, fixed)
     proof/remember-1.png, proof/remember-2.png
NOT CHECKED: Safari private mode, no Safari on this machine
VERIFIED-BY: e2e,unit,checks(3)
```

我读了 12 行，而不是 340 行 diff。

而它唯一没法检查的那件事，它告诉了我。那一行比其他十一行都值钱。

![图 6｜读证据而不是 diff：340 行 diff 变成 12 行结论，并明确写出「没检查什么」](https://pbs.twimg.com/media/HXVlovAX0AANAEc.png)

Karpathy 两年前就向 LLM 要的正是这个：在答案旁边给出证据，这样你不必自己去挖。

## 09. 每个门禁都从观察模式开始

毁掉这套设置最快的方式，是第一天就打开 enforce。

门禁挡下了一个它不该挡的 commit。有人浪费一小时。有人把 hook 删了。你又回到读 diff 的日子。

Claude Code 团队发布每个新门禁都是同一个流程：关，观察，强制。

| 模式 | 会发生什么 | 持续多久 |
| --- | --- | --- |
| off | 什么都不做 | 直到文件建好 |
| observe | 记录「would block」，但不拦 | 1 到 2 周 |
| enforce | 拦截，第三次尝试放行并记录 | 从此以后 |

![图 7｜门禁三阶段：先观察，再强制](https://pbs.twimg.com/media/HXVmJrNWwAA4pHb.png)

观察期间，每周读一次 `.verify/gate.log`。每一条「would block」要么是真漏网（很好，门禁在工作），要么是误报（改检查，别改门禁）。当整整一周没有误报，就切换。

而且 enforce 仍然会让第三次尝试通过，并记录在案。一个能永远困住智能体的门禁不是严格，是坏了。Claude Code 并不完美，你的门禁也不该假装完美。

## 10. 每一次漏网都会变成一条规则

一个从不学习的门禁，一个月后你就用不上了。

Claude Code 团队把漏网变成规则的办法是这样的，比你猜的更严格：

→ 一个模式只有在至少 2 个 PR 中出现过、且能从 diff 看出来，才能成为候选

→ 然后三个智能体尝试证伪它

→ 由人在 PR 中批准

在这套设置里，循环更简单。同样的棘轮：

→ verify 没抓住的某件事出了问题

→ 往 `checks.json` 里加一项检查：触发器、检查、事故

→ 提交到 main，这样下一次碰那段代码的 diff 就会运行它

不稳定的测试也照此处理。Claude 不能跳过它们、加上 sleep，或者重试到变绿。如果找不到根因，就删掉这个测试并写下原因。一个第三次才通过的测试，教会智能体的是「红」意味着「再试一次」。

还要修剪。清单只会在你放任它时不断增长。每月一次，删掉 60 天内从未触发的检查。

这是一副棘轮。智能体不能两次犯同样的错，每一次漏网都让整个仓库更难被弄坏。

## 11. 你缺的是哪一项检查？

| 症状 | → 缺的是 |
| --- | --- |
| 「测试都过」但功能是坏的 | → verify 技能里的端到端 |
| 在它审判的 PR 里测试被改了 | → 锁定文件，检查从 main 读 |
| 「hello」可以，emoji 就崩 | → 属性测试 |
| 重写后返回的数据略有不同 | → 差分测试 |
| 同一次故障出现两次 | → `checks.json` 里的一项检查 |
| 说「完成」但没有证据 | → 停止门禁 |
| 你仍在读每一份 diff | → `evidence.md` + Verified-by |
| 门禁一直拦好活 | → 回到观察模式 |

找到你的症状。先建那一项检查。你不需要第一天就上全套。

## 12. 唯一能说明它有效的数字

你的测试通过率什么都说明不了。登录坏掉那天，它也是 100%。

改跟踪这两个：

```
每交付一次所需的阅读次数 =
  你真正打开过的 diff 数
  ─────────────────────────
  实际交付的改动数

逃逸 =
  合并之后才发现、而某项检查本应抓住的 bug
```

第一天，每交付一次所需的阅读次数接近 1.0。你什么都打开看，也应该这样。

目标是低于 0.1。每十次交付的改动，看一次。

对于已经在 `checks.json` 里的 bug 类别，逃逸应降为零。如果同一类别逃逸两次，坏的是你的棘轮，不是你的智能体。

Claude Code 团队用同样的方式审查自己的审查者：有多少合并的改动被回滚，有多少被维护者拒绝，并与同等大小、保持干净的改动对比。

## 13. 它能做什么，不能做什么

![图 8｜这套验证层能做和不能做的事](https://pbs.twimg.com/media/HXVm_IHX0AELAM0.png)

这套设置**能**：

→ 阻止 Claude 在没有新证据时说「完成」

→ 让 Claude 每次提交前像 QA 工程师一样跑你的应用

→ 锁住检查，让改动无法给自己打分

→ 只跑这次 diff 需要的检查，而不是全部

→ 给每个 commit 盖章，让未验证的代码只差一条 `git log`

→ 每次有东西逃逸就变得更严格

这套设置**不能**：

→ 替你写出好的检查。门禁有多诚实，取决于 `checks.json`

→ 测试你从没让它看的东西

→ 在支付、认证和数据删除上替代你的眼睛。这些留给你自己

→ 免费运行。每次 verify 都要花 token 和分钟

→ 修好一个模糊的目标。「把它做好一点」没有完成的定义

安全值得单独过一遍。Claude Code 自带一个：它能自动审查代码中的安全漏洞。把它作为又一项检查加上，而不是替代你的检查。

## 14. 今晚：一个晚上的协议

你不需要全套才能感受到差别。今晚就做这些：

→ 20 分钟：粘贴那条偷懒的提示词。门禁设为 observe。

→ 10 分钟：写下你的前 5 项检查，每项对应一次你还记得的故障

→ 15 分钟：给 Claude 一个真实任务。别读 diff，读 `evidence.md`

→ 5 分钟：打开 `.verify/gate.log`。每一条「would block」都是一个你本来要亲手读的 commit

→ 下周：把门禁切到 enforce

到周五你就会知道，你的审查里哪一半真的在检查东西。

### 清单

存下来。在相信任何一个「完成」之前，跑一遍。

- [ ] 工作开始前就定义了「完成」
- [ ] 每个改动都以 `evidence.md` 收尾：VERDICT、TESTS、E2E、NOT CHECKED
- [ ] Claude 跑真实应用，而不只是测试
- [ ] 跳过的测试算作失败
- [ ] 检查从 main 读取，绝不从分支读
- [ ] 任何改动都不能碰测试、检查、hook 或 verify 技能
- [ ] 一个带 rubric 的审查者，而不是两个没有 rubric 的
- [ ] 失败 3 轮就停下智能体、引入人类
- [ ] 每个 commit 都有 Verified-by 行，包括「none」
- [ ] 新门禁从观察模式开始
- [ ] 每次逃逸都变成一项检查，60 天安静后修剪掉

## 转变

Karpathy 今年说过：编码智能体在去年 12 月之前基本不管用，之后基本管用。他也点出了关键：它们最擅长那些你能验证和测试其产出的任务。

资深工程师从来不是写代码最多的人。

他们知道怎么判断它到底行不行。

提示词问：

我该说什么？

图问：

什么能同时运行？

验证问：

你怎么知道？

你的智能体不需要一个审查者。

它们需要一个无法争辩的「完成」的定义。

写一次。然后就不用再读 diff 了。

如果这帮你省下了一周读 diff 的时间：

→ 收藏它。文件和清单就是给你抄的。

→ 关注 @0xarcos——这是 *Field Manual* 第三号：验证工程。下一篇会走得更深。

→ 回复告诉我上一个智能体对你说「完成」、结果却是谎言的例子。我会告诉你哪项检查能抓住它。
