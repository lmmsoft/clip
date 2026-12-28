---
title: "2026 年度总结：稀缺性迁移"
date: 2026-12-28T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "年终总结", "AI Agent", "AI 编程", "Harness 工程", "AI for Science", "软件工程"]
extra:
  source: https://mp.weixin.qq.com/s/KF9S2YYhNbtMQjW7mxK50Q
  hostname: mp.weixin.qq.com
  author: phodal
  original_title: "2026 年度总结：稀缺性迁移"
  original_lang: zh
---

## 与 AI 研发效能的相关性

**高度相关。** 这是 phodal 的个人 2026 年度总结，以「稀缺性迁移」为主线，直接讨论 AI 研发效能正在发生的变化：家里的 Mac 变成 Agent 的 Worker、编码自动化之后的工作重心转向自动化验证与结果确认、多 Agent 协作下重新重视领域建模、用项目记忆承接跨会话经验，以及在 Qoder 研究 Harness Engineering、在 Inspire 探索数字员工和软件工厂。这些都是一线 AI 研发效能实践者的直接观察，适合作为 Agent 工程、验证、上下文与记忆、软件工厂等方向的参考样本。文中的职业变动（离开工作近 12 年的 Thoughtworks、先后到 Qoder 和 Inspire）、项目进展及个人感受均为作者自述，**未验证**；文中没有给出任务比例、效率提升幅度等量化数据，迁移到其他组织或团队时需要重新测量。研究一节还延伸到 AI for Science，讨论生产力与判断力的错位，对 AI 研发效能中的「验证能力」议题有旁证价值。

**出处：** 微信公众号「phodal」，作者 phodal；发布于 2026 年 12 月 28 日 20:58（香港时间）。全文含封面 1 张与正文图 1–3，图内文字为中英文。原文为中文，以下直接收录全文，未做翻译，保留原文全部章节与图片。

原文链接：

- [2026 年度总结：稀缺性迁移](https://mp.weixin.qq.com/s/KF9S2YYhNbtMQjW7mxK50Q)

![封面｜插画：书桌前的人与两个小机器人；天平一端是代码积木，另一端是指南针、靶心与大脑；远处一人走向岔路口](https://mmbiz.qpic.cn/sz_mmbiz_jpg/8EGPLjlFPVJaCJYEV2pFICnkewlefyuQecrjlDk8pWEbLMqq8YGMusmujL9oia2Fq67fpjIbiavVF31PGCRkxg7BGrkmSGWhZI4XLzztQyr6w/0?wx_fmt=jpeg)

今年，家里的几台 Mac 陆续变成了 Agent 的 Worker。睡前安排一些任务，第二天起来看看 PR，似乎已经成了一种新的工作方式。过去没时间实现的想法，如今都可以交给自动化。只是代码多了，PR 多了，等待确认的事情也多了，问题变成了：到底该做什么。

这一年，我离开工作了近 12 年的 Thoughtworks，先到 Qoder，再到 Inspire。换了两次工作，也经历了从技术咨询到 AI 产品研发的转变。做产品之后，除了考虑怎么实现，还得反复问一句：这件事究竟解决了谁的问题？

在去年的总结里，我还在问：当所有人都被 AI 放大时，如何找到自己的竞争力？今年，这个问题变得具体了一些：实现想法的门槛在降低，理解问题、确认结果和决定投入的成本，却没有以同样的速度下降。

我和 AI 把这种变化叫作：**稀缺性迁移**。

## 编程：完成编码之后的工作

今年大概是我工作以来**手写代码**最少的一年。年初还在折腾 AutoDev 和多 Agent 编排工具 Routa，年中在 Qoder 研究 Harness Engineering，为 Agent 接入上下文、工具和反馈，年底又在 Inspire 探索数字员工和软件工厂。

当编码基本实现自动化，我关注的自然就变成了：如何做好自动化验证？如何让人快速验证和确认 AI 写的代码、跑出来的程序？AI 并没有让需求变少，我们每天要处理的需求反而更多了。当整个行业都在加速，这个问题又被进一步放大。

另外，人与 AI、AI 与 AI 之间的协作还带来了另一层麻烦：几个 Agent 可以同时写代码，却未必对同一条业务规则有相同的理解。于是又得重新研究领域建模，关心同一条规则在数据库、后端和界面里分别如何表达、如何验收。

幸运的是，过去十几年积累的架构知识还用得上，只是现在更需要把那些默认存在于人脑中的判断说清楚。

## 开源：项目多了，经验留下了吗

过去做开源，最大的限制是业余时间。如今，从调研、设计到开发，越来越多的工作可以交给 Agent。尝试一个想法容易了，但长期维护哪些项目，依然需要自己决定。代码生成得快，评审、整合和维护的工作也会更早地涌到面前。

年底又开始折腾 Memora（[https://github.com/phodal/memora](https://github.com/phodal/memora)）:

![图 1｜Memora 项目页面截图：介绍本地上下文检索与 token 预算，并演示查询项目规则](https://mmbiz.qpic.cn/mmbiz_png/8EGPLjlFPVKtnkxU0xMXx0oSxHjEyoibsPtJiapnWsZNDW3cQbib9Tibdr7JwdWIsYAk6HFDu8gvhRpJZBZDdibicN9fbVHOPfUcGOzRuRP98RGss/640?wx_fmt=png&from=appmsg)

起初关注的是如何找到相关代码，后来问题变成了：当时为什么这样设计？哪些方案试过了？哪些结论已经不再适用？换一个 Agent，或者开启新的会话，这些理解能不能接着用？只保存更多对话还不够，AI 沉淀下来的经验也需要筛选、验证和修正。这是我想继续探索的事情，当然，也相当费 token。

坑自然也越挖越多。AI 降低了挖坑的成本，却没有消除填坑的必要。

## 研究：生产力与判断力的错位

从 Qoder 离职之后，我还开了一个新坑：Pero ([https://github.com/phodal/pero](https://github.com/phodal/pero))，尝试探索科研工作流。

![图 2｜Pero 目标流程图：从提出研究问题、明确任务契约、执行、记录到复核，底部为项目记忆](https://mmbiz.qpic.cn/sz_mmbiz_png/8EGPLjlFPVKibDEZvU5iauefY2Wcnia4iaFAfj74BVl8IdDJXzzgXiaX92LJnT3algAMRYGNm74YVvPyX44pAJ1saEbuJPlt6WGPyKicaD2BnoTrY/640?wx_fmt=png&from=appmsg)

过去几年，大部分业余时间都花在了 AI Coding 上，今年开始接触 AI for Science：从论文、实验复现，到前同事推荐的虚拟细胞、单细胞分析，再到材料科学、分子模拟。

有了 AI，我们拥有了超越自身知识边界的生产能力，却不一定拥有相应的判断能力。接触陌生领域容易了很多，真正做起来却依然很慢。除了换工作后时间有限，构建验证环境也是一道门槛。代码能运行，并不能说明数据选得对、实验方法合理，或者结果有科学意义，这些都需要领域知识来判断。

在熟悉的软件工程里，我还能凭经验发现一些问题；到了陌生领域，连应该先怀疑哪里都得重新学习。每个领域都有高昂的学习成本，所以进展并没有预期中那么容易。

## 写作：自己的判断

今年写文章的欲望进一步下降了。技术变化太快，刚总结出来的东西，过几个月可能就不适用了。AI 又能很快整理出一份像样的调研，让人忍不住把下一步也交给它。

每天和 Agent 讨论很多技术，拿到很多方案。但做了很多事情，并不意味着产生了很多新认知。读完一份 AI 生成的文档之后，能不能解释自己为什么接受其中的判断，又为什么放弃另一种方案？也许把这些选择写下来，正是检查自己究竟理解了多少的一种方式。

所以，偶尔停下来写点东西，还是有必要的。

## 生活：没有变多的时间

今年，我从高强度的工作状态中抽身，又回到了居家办公。原本以为 AI 提高生产力之后，能有更多时间做些与编程无关的事情，结果却是有时间折腾更多的 Agent，做更多以前没空做的项目。

最近也尝试用 Three.js 做动画（详细见： [https://huanghu.ink/](https://huanghu.ink/) ），让软件成为创作其他东西的工具。

![图 3｜「东坡行记」页面截图：苏轼行迹地图，左侧为眉山站介绍与时间轴](https://mmbiz.qpic.cn/mmbiz_png/8EGPLjlFPVJVvGUoDPnesbQ3XmLFHCOlwQoOTibyNAR96QCDryjlAVBNBvD2HCPibgD4ZbuoG1OvicknP5cEI6Nu9vxukj3aXibBNkMVwBc3OwM/640?wx_fmt=png&from=appmsg)

玩法变多了，时间还是那些时间。可以交出去的任务越来越多，把注意力留给什么，仍然得自己决定。

如何少花一点时间在电脑前，多睡几场大觉，大概要成为明年的一个目标。

## 2027：有限的注意力

今年，我开始关心一次任务留下的记录如何帮助下一次工作。我想记下设计理由、失败的尝试和验证结果，供以后处理相似问题时参考。这也是我希望继续投入项目记忆和评测研究的原因。

2027 年，我会继续探索 AI 与软件工程，也希望学一些软件工程之外的知识。开始新项目之前，我想先考虑它能积累什么经验，以及自己愿意为后续工作投入多少时间，再选择少数几个项目长期推进。

等到明年再写总结时，我想看看自己是否少开了一些新项目，以及留下的项目究竟走到了哪里。
