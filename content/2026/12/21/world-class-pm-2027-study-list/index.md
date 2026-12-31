---
title: "2027 世界级产品经理必学清单｜原文全译与 27 项资料深度拆解"
date: 2026-12-21T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "产品管理", "AI 产品", "AI Agent", "学习路线"]
extra:
  source: https://lms.productfaculty.com/signup
  hostname: lms.productfaculty.com
  author: "未署名原帖（文末推荐 Rohan Varma / Product Faculty）"
  original_title: "If you want to be a world-class Product Manager in 2027"
  original_lang: en
---

## 与 AI 研发效能的相关性

**高度相关。** 这份清单把「2027 年世界级产品经理」所需的知识结构拆成三层：27 项必学资料、12 项核心能力，以及一个「从零做出产品并验证真实付费」的最小闭环。它与 AI 研发效能直接相通的地方在于，它没有把 AI 产品管理简化成「背几个提示词框架」，而是把经典产品基本功（1–18 项：用户倒推、PMF 引擎、增长实验、产品品味、战略与行为经济学）与 2025–2026 年最关键的 AI 工程实践（19–27 项：Software 3.0 与上下文工程、Uber Vibe 企业级 AI 应用平台、OpenAI 百万行 Codex Harness 工程、Anthropic 多 Agent 评测、Claude Code 精简系统提示词、OpenAI 内部 IT Agent 评测闭环）放在同一张学习地图里。随着编程 Agent 大幅拉低实现门槛，研发团队的瓶颈正从「写代码」转向「定义对的问题、快速原型验证、建设评测体系与控制单位经济效益」，这份清单恰好勾勒出 AI 时代产品与工程交界处的能力要求。

需要重新测量和审慎看待的是文中多组来自特定组织的数据与判断：例如 Duolingo 连胜实验对次 7 日留存的 +14% 提升、Uber Vibe 平台 30,000+ AI 应用的规模与效率、Anthropic 多 Agent 架构在内部评测中 +90.2% 的提升、Claude Code 移除 80%+ 系统提示词后编程评测无明显退化等。这些数字高度依赖各自的产品形态、模型版本与评测基准，迁移到其他团队时必须基于自身业务指标和自有评测集重新验证；同时原帖文末带有推广 Product Faculty 免费入门课的导流性质，学习时建议直接精读各项对应的一手原始文献与工程复盘。

**出处：** 英文社群贴文「If you want to be a world-class Product Manager in 2027」（本次输入未附原作者与原帖直链，公开检索未见该贴文独立索引；原帖文末仅附 Product Faculty 免费课程注册入口）。本文依次包含：**英文原文**、**原文中文全译**，以及整理者逐项检索并核验一手资料后补充的 **27 项必学资料详情与原始出处** 和 **12 项核心能力与实战闭环拆解**（后两部分为整理者扩展内容，不属于原文）。

原文链接：[Product Faculty AI PM Foundations 注册入口（原文所附链接）](https://lms.productfaculty.com/signup)

## 英文原文

> If you want to be a world-class Product Manager in 2027, I'm politely asking you to study:
>
> → Paul Graham's “Do Things That Don't Scale”  
> → Steve Jobs' 1997 WWDC customer-first speech  
> → Amazon's PR/FAQ and six-page memos  
> → Brian Chesky's 11-star experience framework  
> → Google's Project Aristotle (180 teams studied)  
> → Netflix's personalized thumbnails experiment  
> → Duolingo's streak experiment (+14% Day 7 retention)  
> → Spotify's Discover Weekly origin story  
> → Superhuman's product-market fit engine  
> → Linear's internal feature roasts  
> → Stripe's API design philosophy  
> → Marty Cagan's Inspired  
> → Teresa Torres' Continuous Discovery Habits  
> → Clayton Christensen's Jobs to Be Done  
> → Richard Rumelt's Good Strategy Bad Strategy  
> → Don Norman's The Design of Everyday Things  
> → Kahneman's Thinking, Fast and Slow  
> → Gibson Biddle's DHM framework  
> → Karpathy's “Software Is Changing (Again)”  
> → Uber's Vibe platform (30,000+ AI-built apps)  
> → OpenAI's million-line Codex experiment  
> → Anthropic's multi-agent research (+90.2% on its eval)  
> → Why Claude Code removed 80%+ of its system prompt  
> → OpenAI's internal IT agent evaluation process  
> → Anthropic's “Building Effective Agents”  
> → OpenAI's “A Practical Guide to Building Agents”  
> → Rohan Varma's FREE AI PM Foundations course
>
> And while you're studying these, spend an equal amount of time mastering:
>
> • Product sense and judgment  
> • Consumer psychology  
> • AI-assisted product discovery  
> • Rapid functional prototyping  
> • Prompt and context engineering  
> • Agentic system design  
> • AI evals and error analysis  
> • Model selection and unit economics  
> • Data analysis and experimentation  
> • Distribution and growth  
> • Executive communication  
> • Strategic decision-making
>
> Then build something from scratch.
>
> Get 10 strangers to use it.  
> Get one of them to pay for it.  
> Figure out why the other nine didn't.
>
> Repeat.
>
> P.S. If you're wondering where to start, Rohan Varma, former OpenAI Codex PM and Cursor's first PM, has a FREE AI PM Foundations course that walks you through the new AI product stack: lms.productfaculty.com/signup?intent=…

## 原文中文全译

如果你想在 2027 年成为一名世界级产品经理，我诚恳地请你研读以下内容：

→ Paul Graham 的《做不可规模化的事》（*Do Things That Don't Scale*）  
→ Steve Jobs 1997 年 WWDC 客户优先演讲  
→ Amazon 的 PR/FAQ 与六页备忘录机制  
→ Brian Chesky 的「11 星体验」框架  
→ Google 的「亚里士多德计划」（Project Aristotle，研究了 180 个团队）  
→ Netflix 的个性化缩略图实验  
→ Duolingo 的连续打卡（Streak）实验（次 7 日留存率 +14%）  
→ Spotify「每周发现」（Discover Weekly）的诞生故事  
→ Superhuman 的产品市场契合度（PMF）引擎  
→ Linear 的内部「功能吐槽会」（Feature Roasts）  
→ Stripe 的 API 设计哲学  
→ Marty Cagan 的《启示录》（*Inspired*）  
→ Teresa Torres 的《持续探索习惯》（*Continuous Discovery Habits*）  
→ Clayton Christensen 的「待办任务」（Jobs to Be Done）理论  
→ Richard Rumelt 的《好战略，坏战略》（*Good Strategy Bad Strategy*）  
→ Don Norman 的《设计心理学》（*The Design of Everyday Things*）  
→ Daniel Kahneman 的《思考，快与慢》（*Thinking, Fast and Slow*）  
→ Gibson Biddle 的 DHM 框架  
→ Andrej Karpathy 的《软件正在（再次）变革》（*Software Is Changing (Again)*）  
→ Uber 的 Vibe 平台（30,000+ 个由 AI 构建的应用）  
→ OpenAI 的百万行代码 Codex 实验  
→ Anthropic 的多 Agent 研究系统（在内部评测中提升 +90.2%）  
→ 为什么 Claude Code 移除了 80% 以上的系统提示词  
→ OpenAI 内部 IT Agent 的评测流程  
→ Anthropic 的《构建高效 Agent》（*Building Effective Agents*）  
→ OpenAI 的《构建 Agent 实用指南》（*A Practical Guide to Building Agents*）  
→ Rohan Varma 的免费「AI 产品经理基础」（AI PM Foundations）课程

在学习这些内容的同时，请花同样多的时间掌握以下能力：

• 产品直觉与判断力  
• 消费心理学  
• AI 辅助的产品探索  
• 快速功能原型开发  
• 提示词与上下文工程  
• Agentic 系统设计  
• AI 评测（Evals）与错误分析  
• 模型选型与单位经济效益（Unit Economics）  
• 数据分析与实验设计  
• 分发与增长  
• 高管沟通  
• 战略决策

然后，从零开始亲手构建一个产品。

找 10 个陌生人来用它。  
让其中 1 个人愿意为它付费。  
搞清楚另外 9 个人为什么没有付费。

周而复始。

附：如果你不知道该从哪里开始，前 OpenAI Codex 产品经理、也是 Cursor 的首位产品经理 Rohan Varma 有一门免费的 AI PM Foundations 课程，会带你系统梳理全新的 AI 产品技术栈：`lms.productfaculty.com/signup?intent=…`

---

## 27 项必学资料详情与原始出处

> 以下内容为整理者按原清单 1–27 的原始顺序检索一手文献、工程博客与公开演讲后补充的深度拆解，不属于原文。每项包含原始出处、核心观点与对 AI 时代产品经理的实操启示。

### 第一部分：经典产品观、组织文化与增长案例（1–11）

#### 1. Paul Graham《Do Things That Don't Scale》（2013）

- **出处**：[Paul Graham 个人博客原文（2013 年 7 月）](https://paulgraham.com/ds.html)
- **核心内容**：Y Combinator 联合创始人 Paul Graham 在这篇创业经典中反驳了「好产品会自动病毒式传播」的迷思。早期创业公司必须像手动摇柄启动引擎一样，靠「不可规模化」的人肉动作完成冷启动——亲自逐个招募早期用户、提供好到「荒唐」的贴身体验（例如 Stripe 著名的 Collison Installation：当场拿过对方笔记本直接帮他集成代码；Airbnb 创始人亲自飞去纽约帮房东拍高质量房源照片），并把早期小规模样本里暴露的痛点迅速产品化。
- **对 AI PM 的启示**：AI 时代做原型太容易了，反而更容易陷入「只顾写代码/调 Prompt、不跟真实用户说话」的陷阱。早期用人工兜底（Wizard of Oz）去跑通前 10 个客户的真实工作流，比过早搭建全自动多 Agent 流水线更有价值。

#### 2. Steve Jobs 1997 WWDC 客户优先演讲

- **出处**：[WWDC 1997 Fireside Chat 视频片段（YouTube）](https://www.youtube.com/watch?v=T8J0deYDJC0)
- **核心内容**：1997 年刚回归苹果不久的乔布斯在 WWDC 炉边问答中被一位开发者当众尖锐质问苹果砍掉 OpenDoc 等技术项目、质疑他不懂技术。乔布斯没有陷入防御，而是平静地说出产品界最著名的原则之一：**「你必须从客户体验出发，再倒推回技术；绝不能从技术出发，再去想该卖给谁。」**（*You've got to start with the customer experience and work backwards to the technology.*）他指出自己曾多次犯过「拿着炫酷技术找场景」的错，强调战略本质是说「不」，聚焦真正能带来端到端体验跃迁的少数产品。
- **对 AI PM 的启示**：在「模型能力溢出、人人都在套壳」的阶段，这句话尤其刺耳——不要为了用 RAG、MCP 或多 Agent 而硬塞功能，必须先问：如果不提 AI 两个字，用户在这个场景里最痛的体验是什么？

#### 3. Amazon 的 PR/FAQ 与六页备忘录（Working Backwards）

- **出处**：[Working Backwards 官方介绍（Colin Bryar & Bill Carr）](https://workingbackwards.com/)
- **核心内容**：亚马逊从 2004 年起由贝索斯禁用 PowerPoint，要求重大立项与评审改用结构完整的 **六页叙事备忘录（Six-Page Memo）**，会议前 20–30 分钟全员静默通读再讨论，迫使作者暴露逻辑漏洞而非用项目符号糊弄。在产品立项环节，团队采用 **逆向工作法（Working Backwards / PR/FAQ）**：写代码之前先写一份面向未来发布日的 **新闻稿（Press Release）**（一页内讲清客户是谁、问题是什么、价值为何清晰）和 **常见问题（FAQ）**（外部客户视角 + 内部财务、技术、风控、依赖视角）。
- **对 AI PM 的启示**：当生成代码和做 Demo 只需要半小时，团队更容易陷入「做出来再看有什么用」的盲动。PR/FAQ 强迫 PM 在动工前想透价值假设、失败边界和商业闭环。

#### 4. Brian Chesky 的「11 星体验」框架

- **出处**：Reid Hoffman 播客 *Masters of Scale* 第一季第 1 集 *Handcrafted*（`mastersofscale.com/brian-chesky-handcrafted/`，源站开启防抓取保护，核心内容经公开访谈记录核对）
- **核心内容**：Airbnb CEO Brian Chesky 提出一种逆向设计极致体验的思维实验：把用户旅程从 1 星一路推演到 11 星。5 星只是「房东开门让你入住，符合预期」；6 星是房东准备了欢迎果篮和手写攻略；7 星是接机加定制体验；一路推到 10 星（私人飞机接送、全城为你举行欢迎游行）、11 星（Elon Musk 亲自接机带你去太空）。10–11 星显然无法规模化，但唯有把想象推到荒诞的极致，团队才看得到中间的空白地带，再往回退到「6–7 星」——既能制造强烈口碑、又具备工程和商业可行性的甜蜜点。
- **对 AI PM 的启示**：大多数 AI 功能停留在「4–5 星」（在旧界面塞一个聊天侧边栏）。用 11 星思维去推演「如果有一位世界顶级专家 7×24 小时替用户干完这件事会怎样」，能帮团队跳出旧交互范式。

#### 5. Google 亚里士多德计划（Project Aristotle，180 个团队研究）

- **出处**：[Google re:Work 官方指南：Understanding Team Effectiveness](https://rework.withgoogle.com/intl/en/guides/understanding-team-effectiveness)
- **核心内容**：Google 人才分析团队耗时数年研究了内部 **180 个团队**（覆盖工程与销售团队）的 250 多项变量，原本希望找到「把最聪明的人拼在一起」的完美公式，结果却发现**「团队里是谁」远不如「团队如何协作」重要**。研究总结出高效团队的五大核心要素，按重要度依次为：
  1. **心理安全感（Psychological Safety）**：成员敢于冒险、提问、暴露错误而不担心被嘲笑或惩罚（最重要的一条）；
  2. **可靠性（Dependability）**：成员按时高质量履约；
  3. **结构与清晰度（Structure & Clarity）**：目标、角色与执行计划清楚；
  4. **意义（Meaning）**：工作对个人有内在价值；
  5. **影响力（Impact）**：团队相信自己的工作真正带来了改变。
- **对 AI PM 的启示**：AI 产品的迭代高度依赖对坏案例（Failure Cases）和评测退化的诚实暴露；没有心理安全感的团队会藏匿失败轨迹、粉饰 Demo，导致评测体系形同虚设。

#### 6. Netflix 个性化缩略图实验（Artwork Personalization）

- **出处**：Netflix TechBlog 经典工程博文 *Artwork Personalization at Netflix*（2017 年 12 月，作者 Ashok Chandrashekar、Fernando Amat、Justin Basilico、Tony Jebara；`netflixtechblog.com/artwork-personalization-c589f074ad76`，Medium 托管页对自动请求返回 403，另见 [Netflix Research 推荐研究主页](https://research.netflix.com/research-area/recommendations)）
- **核心内容**：Netflix 发现用户浏览首页时在单部影片上停留决策的时间极短，封面图（Artwork）往往是决定点击的关键。团队没有给所有人展示同一张静态海报，而是引入**上下文多臂老虎机（Contextual Multi-Armed Bandits）**机器学习框架，根据每位用户的历史观影偏好，从同一部影片的候选剧照中动态匹配最能唤起兴趣的一张——例如《心灵捕手》会给偏好浪漫片的用户展示男女主拥吻画面，给偏好喜剧的用户展示罗宾·威廉姆斯；《低俗小说》则会按用户偏爱的演员突出展示约翰·特拉沃尔塔或乌玛·瑟曼。
- **对 AI PM 的启示**：它展示了如何把机器学习真正嵌入产品的核心分发漏斗，并建立「探索（Explore）与利用（Exploit）」兼顾的在线实验框架，而非停留在离线指标自嗨。

#### 7. Duolingo 连续打卡实验（次 7 日留存 +14%）

- **出处**：[Lenny's Newsletter：How Duolingo reignited user growth（前 CPO Jorge Mazal）](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth)；[Duolingo 官方博客：连胜机制如何帮助学习者坚持](https://blog.duolingo.com/how-streaks-keep-duolingo-learners-committed-to-their-language-goals/)
- **核心内容**：2018 年前后 Duolingo 遭遇增长停滞，团队先是模仿 Zynga 做游戏化却收效甚微，随后通过系统性的增长模型拆解，把核心发力点收拢到**留存（特别是当前活跃用户留存 CURR）**。在围绕连续打卡（Streak）的一系列 A/B 实验中，Duolingo 深入利用行为经济学的**损失厌恶（Loss Aversion）**——当用户连胜天数累积起来后，哪怕中断一天也会产生心理痛感——并配套推出 **连胜对赌（Streak Wager）**（相关实验中将次 7 日留存率提升约 14%）、**连胜冻结（Streak Freeze）**（防止一次意外断签导致用户彻底流失）、首日目标简化、连胜里程碑视觉反馈与通知优化，最终把 DAU 推入多年高速增长通道。
- **对 AI PM 的启示**：增长不是靠堆砌表面游戏化徽章，而是先用留存队列模型定位最高杠杆的指标，再通过小步快跑、严格对照的实验持续迭代核心习惯闭环。

#### 8. Spotify「每周发现」（Discover Weekly）诞生故事

- **出处**：[Quartz 深度报道：The magic that makes Spotify's Discover Weekly playlists so damn good](https://qz.com/571007/the-magic-that-makes-spotifys-discover-weekly-playlists-so-damn-good)
- **核心内容**：2015 年上线的 Discover Weekly 是 Spotify 历史上最具代表性的算法产品之一，由产品经理 **Matthew Ogle** 与主程 **Edward Newett** 等核心成员推动，脱胎于内部 Hack Week 实验以及收购音乐智能公司 The Echo Nest 后的技术积累。技术上，团队没有只依赖冷冰冰的曲风标签，而是把全球用户亲手创建的数十亿份歌单当作「人类品味信号」，通过**协同过滤**找出「喜欢同样几首歌的其他歌单里还藏着什么你没听过的歌」，再结合自然语言处理与音频特征模型补齐冷启动曲目。但真正让它爆火的是**产品包装**：团队没有做一个复杂的「AI 推荐探索界面」，而是把前沿算法装进了一个人类几十年来早已熟悉的容器——**每周一早上自动更新的 30 首歌私人混音带（Mixtape）**。
- **对 AI PM 的启示**：最好的 AI 产品往往隐藏了 AI 的存在感。把复杂非确定性模型封装进低认知门槛、有固定节奏预期、可建立信任感的产品容器，往往比炫技式交互成功十倍。

#### 9. Superhuman 的产品市场契合度（PMF）引擎

- **出处**：[First Round Review 原文：How Superhuman Built an Engine to Find Product Market Fit（Rahul Vohra）](https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit/)
- **核心内容**：邮件客户端 Superhuman 创始人 Rahul Vohra 借用了 Sean Ellis 的领先指标——问活跃用户「如果明天不能再用这款产品，你会有多失望？」，以选择**「非常失望（Very Disappointed）」的比例达到 40%** 作为跨过 PMF 门槛的参考线。Superhuman 早期测出来只有 **22%**。Vohra 没有盲目听所有人的意见，而是建立了一套四步循环引擎：
  1. **细分人群**：找出「非常失望」群体的共同画像，定义高预期客户（HXC）；
  2. **分析两类反馈**：看「非常失望」用户最爱什么核心价值，同时只看「有点失望」且符合目标核心价值的用户缺什么（果断忽略不认同核心价值的人和「不失望」用户）；
  3. **按 50/50 制定路线图**：一半资源加倍强化核心优势，一半资源系统性消除「有点失望」群体的转化阻碍；
  4. **持续复测**：几个季度内把「非常失望」比例从 22% 拉升至 **58%**。
- **对 AI PM 的启示**：AI 尝鲜期极容易制造「虚假繁荣」（大量围观试用但留存极低）。用 PMF 引擎把「真正离不开你的人」和「凑热闹的人」分开，能救产品于需求发散之中。

#### 10. Linear 的内部「功能吐槽会」（Feature Roasts）

- **出处**：[Linear Method 产品方法论](https://linear.app/method)；[Linear 官方博客：Designing Remote Work at Linear](https://linear.app/now/designing-remote-work-at-linear)
- **核心内容**：项目管理工具 Linear 以极致速度、克制设计与产品工艺（Craft）闻名。联合创始人兼 CEO Karri Saarinen 把「对细节的挑剔」变成了团队可重复执行的内部仪式。在重大功能进入公测或正式发布前，团队会举办开放的 **Feature Roasts（功能吐槽会）**：跨职能成员在真实环境里集中上手试用，同步把发现的每一个交互别扭处、边缘态 Bug、动画掉帧、文案歧义或视觉不统一全部汇总进一份「Roast 文档」，项目负责人逐项消化修磨后再上线。配合每周固定清理小瑕疵的 **Quality Wednesdays**，防止产品随规模扩张而劣化臃肿。
- **对 AI PM 的启示**：AI 生成让「做完 80 分功能」的成本趋近于零，但最后 20 分的边界体验与一致性恰恰成为差异化护城河。把品味落实到固定评审仪式，而非寄希望于个人自觉。

#### 11. Stripe 的 API 设计哲学

- **出处**：[Stripe 官方工程博客：Stripe's payments APIs: the first 10 years（Michelle Bu）](https://stripe.dev/blog/payment-api-design)
- **核心内容**：Stripe 长期被视为开发者体验（DX）的黄金标准。资深工程师与 API 治理负责人 Michelle Bu 总结了 Stripe 支付 API 十年演进的教训与原则：
  - **在便捷性与可扩展性之间拿捏抽象**：早期简洁的 `Token → Charge` 模型随着全球支付方式、强认证（SCA/3DS）和异步流程涌入而承受巨大压力；切忌为了表面简单而不断堆砌隐藏参数，落入「试图靠往汽车上加零件来造宇宙飞船」的窘境；
  - **深思领域模型，渐进暴露复杂度**：团队必须尽早把底层业务域建模清楚，但可以有意识地分阶段对外部开发者开放；
  - **把文档、命名、报错与向后兼容当成一等产品**：清晰的错误信息、幂等键（Idempotency Keys）、长期稳定的 API 版本升级机制，直接决定开发者是否敢把核心业务托付给你。
- **对 AI PM 的启示**：如今 API、SDK 和 MCP 工具的调用者不仅有开发者，还有 AI Agent——清晰的 schema 命名、确定性报错与幂等设计，同样决定了 Agent 能否稳定调用你的系统。

---

### 第二部分：经典产品、战略、设计与行为经济学著作（12–18）

#### 12. Marty Cagan《启示录》（*Inspired: How to Create Tech Products Customers Love*）

- **出处**：[Silicon Valley Product Group（SVPG）官方书籍页（第 2 版）](https://www.svpg.com/books/inspired-how-to-create-tech-products-customers-love-2nd-edition/)
- **核心内容**：现代互联网产品管理最广为流传的教科书。Marty Cagan 尖锐区分了**「特性工厂（Feature Teams）」**（只负责按高管或销售的路线图接单交付）与**「赋能型产品团队（Empowered Product Teams）」**（拿到明确业务问题而非预设方案，由 PM、设计师与工程师共同对结果负责）。全书最核心的框架是**产品探索（Product Discovery）必须在投入昂贵研发资源前提前验证四大风险**：
  1. **价值风险（Value Risk）**：用户是否真的想要、愿意用或付费？
  2. **可用性风险（Usability Risk）**：用户能否看懂并顺畅使用？
  3. **可行性风险（Feasibility Risk）**：工程师凭借现有技术、数据和时间能否做出来？
  4. **商业可行性风险（Business Viability Risk）**：是否符合财务、法务、合规、销售与品牌要求？
- **对 AI PM 的启示**：在 AI 产品里，四大风险依然成立，只是「可行性风险」高度绑定模型能力上限与评测准确率，「商业可行性风险」新增了推理 Token 成本与合规风险。

#### 13. Teresa Torres《持续探索习惯》（*Continuous Discovery Habits*）

- **出处**：[Product Talk 官方书籍页](https://www.producttalk.org/continuous-discovery-habits/)
- **核心内容**：如果说《启示录》讲的是「为什么必须做探索」，Teresa Torres 这本书则给出了可落地的周节奏作业方法。核心包括两点：一是产品三人组（PM、设计师、技术负责人）养成**每周至少直接访谈一位真实用户**的持续习惯，把探索变成呼吸而不是季度大项目；二是用**机会解决方案树（Opportunity Solution Tree, OST）**把抽象目标结构化——顶层是可衡量的**期望结果（Desired Outcome）**，向下拆出从用户故事中提炼的**机会空间（未满足的需求、痛点与渴望）**，再对应多个**候选方案（Solutions）**，最后通过**最小假设测试（Assumption Testing）**快速证伪，避免「想到第一个点子就闷头做完」。
- **对 AI PM 的启示**：借助 AI 转写、聚类访谈记录与快速生成可交互原型，PM 落实 OST 和每周假设验证的速度可以提升数倍，但前提是不能用「AI 模拟用户」替代「真实用户对话」。

#### 14. Clayton Christensen「待办任务」（Jobs to Be Done, JTBD）

- **出处**：[《哈佛商业评论》经典文章：Know Your Customers' "Jobs to Be Done"（2016 年 9 月）](https://hbr.org/2016/09/know-your-customers-jobs-to-be-done)（另见专著 *Competing Against Luck*）
- **核心内容**：哈佛商学院教授克莱顿·克里斯坦森提出，按年龄、性别、收入等人口统计学做用户画像，很难解释用户为什么真的掏钱。用户从来不是「买」一个产品，而是在特定生活情境下**「雇佣（Hire）」一个产品来完成某项「待办任务（Job）」**，任务同时包含**功能维度、情感维度与社交维度**。最经典的案例是快餐店的「早晨奶昔」：调研发现大量奶昔在清晨被独自驾车通勤的上班族买走，他们雇佣奶昔完成的工作是「在漫长无聊的单手开车路上打发时间、不弄脏衣服且能顶饱到中午」——因此它真正的竞争对手不是另一家店的奶昔，而是香蕉、贝果和甜甜圈。
- **对 AI PM 的启示**：很多 AI 工具只解决了「演示场景」，没嵌入用户真实的工作流触发点。用 JTBD 追问「用户原本雇佣什么替代方案来完成这项任务、切换成本和焦虑点在哪」，才能找到真实付费场景。

#### 15. Richard Rumelt《好战略，坏战略》（*Good Strategy Bad Strategy*，2011）

- **出处**：Richard P. Rumelt 专著 *Good Strategy Bad Strategy: The Difference and Why It Matters*（Crown Business，2011 年出版）
- **核心内容**：战略学泰斗理查德·鲁梅尔特指出，大多数公司所谓的「战略」其实是**坏战略**——充斥着空话套话（Fluff）、回避真正难题、把财务目标或愿望清单当成战略、以及提出彼此矛盾的「既要又要」目标。真正的**好战略必须包含「战略核心（The Kernel）」三要素**：
  1. **诊断（Diagnosis）**：一针见血地定义当前局面的本质与核心障碍；
  2. **指导方针（Guiding Policy）**：明确应对障碍的总体取舍方向与原则（决定做什么，更决定不做什么）；
  3. **连贯行动（Coherent Actions）**：一组相互协同、彼此放大的具体落地动作与资源聚焦。
- **对 AI PM 的启示**：面对「全员 All in AI」的口号风潮，PM 必须学会用「诊断—指导方针—连贯行动」过滤掉无意义跟风，把有限的算力、数据与工程资源集中到能形成复利的关键瓶颈上。

#### 16. Don Norman《设计心理学》（*The Design of Everyday Things*）

- **出处**：[Don Norman 官网修订扩展版书籍页](https://jnd.org/books/the-design-of-everyday-things-revised-and-expanded-edition/)
- **核心内容**：认知科学家与交互设计先驱唐·诺曼提出了「以人为本的设计（Human-Centered Design）」核心词汇体系：
  - **可供性（Affordances）**：物体与人之间可能发生的交互关系；
  - **意符（Signifiers）**：告诉用户「在哪里、该如何操作」的清晰线索（反之则是需要贴纸条写「推/拉」的「诺曼门 Norman Door」）；
  - **概念模型（Conceptual Models）**：用户脑中对系统如何运作的心智图景；
  - **映射（Mapping）、约束（Constraints）与即时反馈（Feedback）**：让操作结果符合直觉、从设计上预防误操作、每一步都有清晰状态回馈。
- **对 AI PM 的启示**：当前大量 AI 产品只有一个空白输入框，几乎没有任何意符和能力边界提示——这在诺曼框架下就是典型的「黑盒门」。设计良好的 AI 交互需要清晰展示系统能做什么、正在做什么、可否撤销以及出错如何恢复。

#### 17. Daniel Kahneman《思考，快与慢》（*Thinking, Fast and Slow*，2011）

- **出处**：诺贝尔经济学奖得主 Daniel Kahneman 专著 *Thinking, Fast and Slow*（Farrar, Straus and Giroux，2011 年出版）
- **核心内容**：卡尼曼与阿莫斯·特沃斯基数十年行为经济学研究的集大成之作，提出人类心智的双系统隐喻：**系统 1**（快速、直觉、自动、情绪化、省力）与**系统 2**（缓慢、审慎、耗费注意力、负责逻辑计算）。书中系统剖析了深刻影响用户决策的认知偏差，包括**前景理论与损失厌恶**（失去的痛苦约是同等获得快乐的两倍）、**锚定效应**、**可得性启发式**、**框架效应**、**沉没成本**以及**峰终定律**（体验记忆由高峰与结尾决定）。
- **对 AI PM 的启示**：无论是定价页设计、留存激励（如 Duolingo 连胜）、新用户引导降低系统 2 认知负荷，还是理解人类对 AI 幻觉的「过度信任（自动化偏见）」与「一次出错即永久弃用」，底层都是双系统心理机制。

#### 18. Gibson Biddle 的 DHM 产品战略框架

- **出处**：[Gibson Biddle 个人官网](https://www.gibsonbiddle.com/)（前 Netflix 产品副总裁、Chegg CPO，另在 Substack *Ask Gib* 连载产品战略专栏）
- **核心内容**：Gibson Biddle 提炼了他在 Netflix 实践多年的产品战略三问模型 **DHM**：你的产品如何以**难以复制（Hard-to-copy）**且**提升毛利（Margin-enhancing）**的方式**愉悦用户（Delight）**？
  - **D（Delight）**：哪些体验会让用户发自内心满意并持续留存？
  - **H（Hard-to-copy）**：依靠什么建立对手抄不走的壁垒（如品牌信任、网络效应、规模经济、反定位、独特专有数据/技术、高切换成本）？
  - **M（Margin-enhancing）**：如何通过定价、成本结构优化、商业模式或留存提升持续扩大毛利，以反哺下一轮创新？
- **对 AI PM 的启示**：当所有人调用的都是同几家基座模型 API 时，「纯靠 Prompt 换皮」既没有 H（极易复制），又可能因为高昂推理成本而毁掉 M（毛利承压）。DHM 是检验 AI 产品护城河最锋利的试金石。

---

### 第三部分：2025–2026 AI 原生产品、Agent 工程与 Harness 实践（19–27）

#### 19. Andrej Karpathy《软件正在（再次）变革》（"Software Is Changing (Again)"）

- **出处**：[Y Combinator AI Startup School 主题演讲（YouTube，2025 年 6 月）](https://www.youtube.com/watch?v=LCEmiRjPEtQ)
- **核心内容**：前 OpenAI 联创、特斯拉 AI 总监 Andrej Karpathy 系统阐述了软件范式的第三次跃迁：
  - **Software 1.0**：人类用 C++/Python 等编程语言编写确定性代码；
  - **Software 2.0**：通过数据与优化训练出的神经网络权重；
  - **Software 3.0**：以**自然语言为编程语言**，由大语言模型执行意图。
  他将 LLM 类比为 1960 年代分时计算时代的「新型操作系统」，同时兼具电力基础设施、晶圆厂与 OS 特征，并提出对产品设计影响深远的三大实操洞见：**LLM 心理学**（带有参差不齐的「锯齿状智能」与顺行性遗忘）、**部分自主性应用（Partial Autonomy Apps）**（核心交互不是全自动黑盒，而是给用户可控的「自主性滑块 Autonomy Slider」与极速的人类验收循环），以及「为 Agent 而不是只为人类设计文档与接口」。
- **对 AI PM 的启示**：重新定义了 AI 产品的交互架构——好产品的关键不是把自主度拉满，而是把「AI 生成 → 人类快速核验 → 纠偏」的循环做到丝滑。

#### 20. Uber 的 Vibe 平台（30,000+ AI 构建的内部应用）

- **出处**：[Uber Engineering 官方博客：From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber（2026 年 12 月，Jason Varbedian）](https://www.uber.com/us/en/blog/ai-vibe-coding/)
- **核心内容**：Uber 内部搭建了面向全员的 AI 应用构建平台 **Vibe**，员工只需用自然语言描述需求并附带截图或上下文，AI Agent 就能完成规划、开发、测试到部署的全流程。截至文章发布，平台已沉淀超过 **30,000 个 AI 构建的内部应用**，覆盖 **25,000+ 员工**，且**超过一半的构建者来自非工程部门**（运营、市场、供应链、客服等），例如供应链团队自建提前 180 天预测仓库设备短缺的工具，客户经理自建合作伙伴集成认证工具每月节省约 100 小时人工工单。但最值得 PM 与架构师学习的是它的**企业级护栏设计**：
  1. **身份透传（Identity Passthrough）**：应用本身不保存数据库凭证或主密钥，所有数据请求经由 Uber 的 MCP 网关按当前访问员工的真实身份实时鉴权；
  2. **无头浏览器自动验收**：上线前 Agent 先部署预发环境，并用无头浏览器对照规格说明遍历亮/暗模式、桌面/移动端布局与交互控件；
  3. **原生版本与回滚 + 高风险人工确认**：删除或转移应用等不可逆动作强制弹出人工确认；
  4. **Agent 自主运维**：Uber 用 Agent 在不到一周内自动完成了超过 15,000 个应用的目录结构迁移。
- **对 AI PM 的启示**：企业级 Vibe Coding 的真正壁垒不在代码生成本身，而在鉴权、沙箱、自动化验证、版本治理与生命周期运维这一整套平台基础设施。

#### 21. OpenAI 百万行代码 Codex 实验（Harness Engineering）

- **出处**：[OpenAI 官方工程博客：Harness engineering: leveraging Codex in an agent-first world（2026 年 2 月，Ryan Lopopolo）](https://openai.com/index/harness-engineering/)
- **核心内容**：OpenAI 内部一支从 3 人扩展到 7 人的小团队做了一项标志性实验：从空白 Git 仓库出发，在约 5 个月内仅靠 Codex 智能体构建并上线了一款内部生产软件，最终沉淀出**约 100 万行代码**、约 **1,500 个合并 PR**，全程**零行人类手写代码**。实验最核心的范式转变被称为 **Harness Engineering（驾驭工程 / 约束与反馈环境工程）**——「人类掌舵，Agent 执行」：
  - **仓库即唯一真相源**：把设计文档、规范与领域知识结构化沉淀在仓库里，把 `AGENTS.md` 保持为精简的「目录地图」而非臃肿的长篇大论；
  - **机械化架构约束**：通过自定义 Linter、结构测试与依赖边界规则约束 Agent，并且把错误提示写成「可直接指导 Agent 修复的说明书」；
  - **持续熵减治理**：运行后台清理 Agent 定期扫描过期文档、坏味道与风格漂移，防止代码库在高速生成下坍塌成「AI 垃圾（AI slop）」。
- **对 AI PM 的启示**：当编码本身不再是瓶颈，产品规格清晰度、验收标准可测试性与反馈闭环速度就成了组织产能的决定因素。

#### 22. Anthropic 多 Agent 研究系统（内部评测 +90.2%）

- **出处**：[Anthropic 官方工程文章：How we built our multi-agent research system（2025 年 6 月）](https://www.anthropic.com/research/multi-agent-research-system)
- **核心内容**：Anthropic 详细公开了 Claude 深度研究（Research）功能背后的多 Agent 架构与工程教训。系统采用**编排器—工作者（Orchestrator-Worker）**模式：由主 Agent（Claude Opus 4）拆解开放式研究问题并规划策略，动态派生多个拥有**独立上下文窗口**的子 Agent（Claude Sonnet 4）并行搜索不同线索，最后汇总验证并由引用 Agent 核对来源。在 Anthropic 内部研究评测中，该多 Agent 架构较单一 Opus 4 Agent 实现了 **90.2% 的性能提升**。文章同时给出了极为坦诚的成本与工程真相：
  - **Token 消耗解释了约 80% 的性能方差**，多 Agent 系统消耗的 Token 往往是普通聊天的数倍甚至十几倍，只适合高价值、可并行、上下文会撑爆单窗口的任务；
  - 必须显式教主 Agent 估算任务难度与预算（简单查询只派 1 个子 Agent，复杂调研才并行扩编）；
  - 工具描述的清晰度、状态检查点恢复与 LLM-as-a-Judge 评测体系直接决定线上稳定性。
- **对 AI PM 的启示**：多 Agent 不是免费的午餐，本质上是「用更多 Token 和更高延迟换取上下文隔离与并行探索能力」，PM 必须算清任务价值与单位经济账。

#### 23. 为什么 Claude Code 移除了 80% 以上的系统提示词

- **出处**：[claude.dev 官方博客：The new rules of context engineering for Claude 5 generation models](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)；另见本站已收录相关全文翻译：[给 agent harness 松绑：应当避免的常见反模式](/2026/12/13/unhobbling-agent-harnesses/index.html) 与 [你大概还在给 Claude 过度提示](/2026/12/20/youre-probably-overprompting-claude/index.html)
- **核心内容**：Anthropic 工程团队在面向 Claude Opus 5 与 Claude Fable 5 等新一代前沿模型迭代 Claude Code 时发现，**将历史积累的 80% 以上系统提示词直接删掉后，编程评测并未出现可测量的性能下降**。原因在于，许多冗长的系统规则其实是为弥补早期弱模型短板而打上的「历史补丁债」（例如强制规定「默认不要写注释」、强迫每步重复查证、硬编码固定流程步骤或强制委派子 Agent）。当模型本身变强后，这些过时的紧身衣反而会限制其结合代码库上下文做合理判断，甚至触发重复工具调用、大幅推高单任务 Token 成本。团队提出的新法则是**给 Harness 松绑（Unhobbling）**：每逢基座模型代际升级，应先主动删减旧指令，再通过真实评测只把模型确实漏掉的少数必要约束加回来。
- **对 AI PM 的启示**：提示词与工作流规则是会「折旧」的技术债。把昨天针对旧模型写的繁琐规则当成传家宝，反而会让产品在新模型时代变慢、变贵、变笨。

#### 24. OpenAI 内部 IT Agent 的评测流程

- **出处**：该案例源自 OpenAI 团队成员（Sahil Khoja 等）关于内部 IT 支持 Agent 的公开分享与社区复盘（未检索到 `openai.com` 独立官方博文直链，细节经多方技术纪要交叉核对）；官方通用评测方法论参见 [OpenAI 评测最佳实践文档](https://developers.openai.com/api/docs/guides/evaluation-best-practices) 与 [Agent 成本与质量优化 Cookbook](https://developers.openai.com/cookbook/examples/agent_optimization/optimizing_agents_for_cost_and_quality)
- **核心内容**：OpenAI 在内部部署了自主 IT 支持 Agent，每天处理数百条员工真实请求（如更换硬件、申请软件权限、账号配置等）。团队没有依赖纸上谈兵的合成基准，而是直接从**真实生产对话 Trace** 入手做人工错误分析，很快定位出一个致命的首要失效模式——**「过早升级转人工（Premature Escalation）」**：Agent 明明有能力自助完成，却过早把工单甩回给人工 IT 支持，彻底抵消了自动化价值。深挖失败轨迹后发现，根因往往不在模型笨，而在 Harness 与上下文缺陷：系统提示词过度臃肿、单个 Skill 里塞了过于曲折的生命周期指引、工具连接器鉴权静默失效或工具描述含糊，以及死板的通用等待超时逻辑迫使过早转交。团队随后将执行层重构迁移至 Agents API 上的 Codex 会话，并先用**人工标注的历史 IT 工单校准自动化 LLM Judge**，再推进大规模实验迭代。
- **对 AI PM 的启示**：看 Trace（读原始失败日志）是 AI PM 最不可外包的基本功；没有人工错误分析和经人类校准的评测器，盲目调提示词只是在黑暗里掷骰子。

#### 25. Anthropic《构建高效 Agent》（"Building Effective Agents"）

- **出处**：[Anthropic 官方文章：Building effective AI agents（2024 年 12 月，Erik Schluntz & Barry Zhang）](https://www.anthropic.com/research/building-effective-agents)
- **核心内容**：这篇被业内奉为 Agent 设计圣经的文章首先划清了一道关键界线：**工作流（Workflows）**是通过预定义代码路径编排 LLM 与工具，而**智能体（Agents）**是由 LLM 动态自主决定步骤与工具使用。作者强烈建议**从最简单、可组合的方案起步，避免过早引入重型框架**，并总结了五种高频工作流构建块：
  1. **提示词链（Prompt Chaining）**：把任务拆成串行子步骤，中间加确定性校验门控；
  2. **路由（Routing）**：先分类再分流给专用提示词或不同规格模型；
  3. **并行化（Parallelization）**：分片并行提速或多次投票提升置信度；
  4. **编排器—工作者（Orchestrator-Workers）**：由中心模型动态拆解子任务；
  5. **评估器—优化器（Evaluator-Optimizer）**：一个模型生成、另一个模型按标准打分迭代。
  文章还提出 **ACI（Agent-Computer Interface，智能体-计算机界面）**概念——设计给 Agent 用的工具参数、示例和防错格式，应投入与设计人类 UI 同等的心力。
- **对 AI PM 的启示**：提供了和研发团队对齐技术选型的共同语言——能用单次调用或确定性工作流解决的问题，绝不为了听起来高级而硬上全自主 Agent。

#### 26. OpenAI《构建 Agent 实用指南》（"A Practical Guide to Building Agents"）

- **出处**：[OpenAI 官方 PDF 白皮书：A practical guide to building agents（2025 年 4 月）](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)
- **核心内容**：面向企业产品与工程团队的落地手册。指南首先回答**「什么时候该建 Agent」**：只有当流程面临复杂决策判断、传统规则引擎难以维护、且高度依赖非结构化数据时，Agent 才比确定性自动化更有优势。接着将 Agent 拆为三大基石——**模型（Model）、工具（Tools：数据读取/动作执行/编排）、指令（Instructions）**，建议先用最强模型跑通基线与评测，再逐步替换更小模型降本提速。编排上主张先用单 Agent 循环，实在无法承受再演进到多 Agent（中心化的 **Manager 模式** 或去中心化的 **Decentralized 交接模式**）。最后重点强调**分层护栏（Guardrails）**——相关性分类器、安全防注入、PII 脱敏、工具风险分级与明确的人工介入条件。
- **对 AI PM 的启示**：与 Anthropic 第 25 篇高度互补，特别适合在企业级立项评审时用来制定安全边界、工具权限分级与模型降本路径。

#### 27. Rohan Varma 的免费 AI PM 基础课（AI PM Foundations）

- **出处**：[Product Faculty 学习平台注册入口](https://lms.productfaculty.com/signup)
- **核心内容**：Rohan Varma 曾任 OpenAI Codex 产品负责人、Cursor 首位产品经理，现为 Greptile 产品负责人。他在产品培训机构 Product Faculty 上开设了免费的入门点播课程 **AI PM Foundations**，主要覆盖 **LLM 基础原理、AI 影响地图（AI Impact Map）、Agent 编排（Orchestration）与 AI 产品技术栈（The AI Product Stack）**四个模块，旨在帮助传统产品经理快速建立 AI 原生产品认知框架，并衔接更深入的实战项目（如 Docs Copilot、受限边界 Agent 与基于评测集的可量化改进）。
- **备注**：该课程是 Product Faculty 商业训练营体系的免费入门漏斗，适合作为快速建立术语全景的起点，但核心深度仍需通过精读前述 1–26 项一手资料与亲手做项目来获得。

---

## 12 项核心能力与实战闭环拆解

> 以下为整理者对原文后半段 12 项核心能力与实战循环的补充说明，不属于原文。

### 12 项核心能力速览

原清单特意强调，研读案例之外要花**同样多的时间**打磨 12 项硬核实操能力，可归为三个维度：

**一、产品内核与用户洞察**
1. **产品直觉与判断力（Product sense and judgment）**：在信息不完整时辨别「真痛点 vs 伪需求」、感知交互细节好坏并做出高质量取舍的能力，只能靠大量拆解产品与亲身验证失败反复打磨。
2. **消费心理学（Consumer psychology）**：理解动机、习惯养成、损失厌恶、认知负荷与信任建立，让产品顺应而非对抗人性。
3. **AI 辅助的产品探索（AI-assisted product discovery）**：用 AI 高效整理用户访谈、工单与社区反馈、提炼机会假设，但保留由人主导的真实对话与价值判断。
4. **快速功能原型开发（Rapid functional prototyping）**：不再只写静态 PRD 或线框图，而是直接借助编程 Agent 快速做出能跑通真实数据与真实模型输出的可交互原型，把评审从「空谈文档」拉回「上手体验」。

**二、AI 工程与系统能力**
5. **提示词与上下文工程（Prompt and context engineering）**：核心已从「写花哨提示词」转向「在有限上下文窗口里精准供给恰当的检索信息、工具定义、记忆与示例，并定期做减法」。
6. **Agentic 系统设计（Agentic system design）**：合理选择确定性工作流、单 Agent 循环或多 Agent 编排，设计清晰的工具接口、状态管理、失败恢复与安全护栏。
7. **AI 评测与错误分析（AI evals and error analysis）**：把主观的「感觉好用」转化为可复现的数据集与评测指标；坚持人工阅读真实失败 Trace，建立与人类判断对齐的自动化评审循环。
8. **模型选型与单位经济效益（Model selection and unit economics）**：懂得按任务难度做模型路由与缓存优化，算清楚每用户、每任务的 Token 成本、延迟、推理毛利与定价结构，避免「用得越多亏得越多」。

**三、增长、商业与组织杠杆**
9. **数据分析与实验（Data analysis and experimentation）**：建立指标树、留存队列分析与严谨的 A/B 实验能力，分辨相关性与因果性，避免被虚荣指标误导。
10. **分发与增长（Distribution and growth）**：当 AI 让产品开发门槛骤降，分发渠道、留存闭环、产品内置传播与生态位卡位变得比单纯的功能领先更决定生死。
11. **高管沟通（Executive communication）**：用结构化叙事（如 PR/FAQ 与六页文档）清晰呈现诊断、权衡、风险与资源诉求，快速对齐高层共识。
12. **战略决策（Strategic decision-making）**：在高度不确定的模型演进周期中识别真正的护城河、果断说「不」，并在关键拐点做出聚焦资源的押注。

### 为什么最后的「10 人试用 → 1 人付费」闭环最关键

原文用最朴素的四句话收尾：**从零做点东西 → 找 10 个陌生人用 → 让其中 1 人付费 → 搞清另外 9 人为什么没付 → 重复。**

这四步直接击中了所有「收藏清单党」的软肋：
- **「陌生人」过滤掉了亲友的礼貌夸奖**，逼你面对真实冷启动与第一眼理解成本；
- **「让 1 人付费」是检验价值风险的终极试金石**，能瞬间击穿自嗨式 AI Demo 的幻觉；
- **「搞清另外 9 人为什么没付」迫使你把访谈、错误分析、定价、体验瑕疵与目标人群细分真正串成闭环**。

在 AI 工具让个人也能独立完成设计、编码、部署与评测的 2027 年，**亲手跑完哪怕一轮完整的「构建—分发—收钱—复盘」闭环，其含金量远胜于收藏一百份学习路线图。**
