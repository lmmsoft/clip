---
title: "swyx | 如何创造运气"
date: 2020-08-30T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "个人成长", "职业发展", "思维模型"]
extra:
  source: https://swyx.io/luck
  hostname: swyx.io
  author: "swyx（Shawn Wang）"
  original_title: "How to Create Luck"
  original_lang: en
---

## 与 AI 研发效能的相关性

**较低相关（个人成长与机会管理的随笔，写于 2020 年，全文不涉及 AI、也不涉及软件研发流程）。** 这是 swyx 在个人网站 swyx.io 上写的一篇短论：先把「运气是一个二元随机量」的常识拆掉，再依次介绍三套已有模型——Jason Roberts 的「运气表面积」（Luck Surface Area，把幸运度类比成汇水面积，靠「做事 + 讲述」扩大接住随机事件的范围）、James Austin 1978 年提出、经 Marc Andreesen 与 Naval 转述的「四种运气」（意外、主动、有准备、磁性），最后给出他自己的二维改写：横轴是「主动习惯」（Hustle、Grinding、Exploring、Prospecting、Copywork、Claim a Domain），纵轴是「好策略」（从通用原则到只属于你个人位置的机会），并强调 **Prospecting（像石油勘探那样按概率估算、再移动到更可能「幸运」的地带）** 是最主动也最讲策略的一格。

与 AI 研发效能可迁移的连接点有三处：其一，「做事 + 讲述」的运气表面积与作者自己提倡的「Learn in Public」是同一件事——当 AI 把内容与代码的产出成本压到极低时，公开、可检索、可持续的个人产出反而成了稀缺的注意力入口，这与研发效能里「让工作可见」的判断相通；其二，Prospecting 的「先估概率再下注、把看起来像运气的结果还原成一串非随机的位移」与研发里先度量再投入的做法同构；其三，作者把抽象的运气观改写成一张可执行的动作清单，这个动作本身值得借鉴——效能改进要落地，同样需要从「信念」翻译成「今天做什么」。

需要注意：这是观点性随笔，不是实测报告或方法论验证；文中亚历山大·弗莱明发现青霉素的经过、费曼「同时把十二个问题放在脑子里」的轶事，以及「读这段文字的人里有 2021 年用视频可视化 LSA 的读者」等均为转述，**未验证**；作者对 Claim a Domain、Learn in Public、Copywork、Megatrends 的推荐属个人主张，文中未给出量化证据。

**出处：** 个人博客 swyx.io（作者 swyx，页面署名 by swyx，站点为个人技术写作站；原文同时提供 Markdown 版本 https://swyx.io/luck.md ，本条目以该 Markdown 源与页面 HTML 互校），发布于 2020 年 8 月 29 日 21:23 UTC（页面 `<time datetime="2020-08-29T21:23:06.846Z">`；折合香港时间为 2020 年 8 月 30 日 05:23，故 date 取 2020-08-30、路径 2020/08/30）。全文约 1,880 英文词；6 个 `##` 小节（二元运气 / 运气表面积 / 四种运气 / 习惯与策略 / 小结 / 延伸阅读）；8 个引用块（其中三种「有准备的运气」下连引 3 条）；2 个无序列表（2 项与 6 项）、2 个有序列表（4 项与 4 项，第二组内含 4 条嵌套引用）；正文配图 5 张，全部为作者早年发布在 dev.to 图床（dev-to-uploads.s3.amazonaws.com）的示意图，本条目按原文位置外链，封面用站点 og:image（swyx.io/og/article/luck.png）；正文与列表内共 36 条链接（西班牙语 / 法语 / 阿拉伯语三个译文版、Hacker News 讨论、各模型出处、7 本书与播客推荐等），全部保留。原文 5 张配图的 `alt` 均为占位文字「Alt Text」（图内文字为英文、无法从文档结构取得），本条目按所在小节给出中文说明，**图内文字未逐字核对**。页首的「Find the marked line」站内跳转功能、byline 中指向 `/about` 与 GitHub issue 的日期链接、以及页内一处高亮标记与一句旁注（「How much of luck is a skill?」，本条目以「（旁注：…）」形式并入正文），属站点组件或阅读辅助；文末「延伸阅读」是作者给的参考资料，属正文，照录未折叠。原文为英文，以下全文翻译为中文，保留原文全部段落、小标题、列表、引用块与链接，专有名词保留英文。

原文链接：[How to Create Luck](https://swyx.io/luck)

![封面｜白底插画：一株从书本里长出的四叶草，叶片上分别写有细小的英文单词；站点为该文配的社交媒体分享图](https://swyx.io/og/article/luck.png)

*译文：[西班牙语](https://blog.rauljimenez.info/es/c%C3%B3mo-crear-suerte)、[法语](https://www.ncartron.org/comment-provoquer-la-chance.html)、[阿拉伯语](https://youdo.blog/2023/10/16/swyx-io/)。[Hacker News](https://hn.algolia.com/?q=https%3A%2F%2Fwww.swyx.io%2Fcreate-luck%2F) 上的讨论。*

我的整个世界观，是在我意识到**运气是可以被创造的**那一刻改变的。（旁注：运气里有多少是技能？）

更准确地说，你可以主动**为「幸运的事情发生在你身上」创造最优条件**。我越往下研究，就越发现这不仅*不*新鲜，而且成功的人已经研究了*几十年*，我只是来晚了。

这篇文章里，我们先简要梳理一遍「运气的文献」，最后我会谈一些关于如何扩展它的个人想法。

## 二元运气

多数人对运气持一种二元看法：

![图 1｜「二元运气」示意图：多数人把运气理解为随机落在自己身上的东西（原文配图，图内文字为英文，未逐字核对）](https://dev-to-uploads.s3.amazonaws.com/i/kgd335km9x3ujfmhxnz7.png)

这大体没错。有人生来就有特权，有人就是中了字面或比喻意义上的彩票。

Guy Raz 的播客 [How I Built This](https://www.npr.org/podcasts/510313/how-i-built-this) 每集结尾都会问成功者一个问题：*「你的成功有多少来自技能，多少来自运气？」*

相信自己有能动性的人回答前者。另一些人——他们见过比自己更聪明、更努力的人失败——回答后者。政治上正确的人则用「一半一半」搪塞过去。

信奉二元运气模型会让人舒服。如果你只是骰子掷得不好，那你什么也做不了，你的不成功不是你的错。

但如果我告诉你，**有些人是拥有「为自己创造运气」这项技能的**呢？

## 运气表面积

Jason Roberts 造了「[运气表面积](https://www.codusoperandi.com/posts/increasing-your-luck-surface-area)」（Luck Surface Area）这个词，[Sean Murphy](https://www.skmurphy.com/blog/2019/04/03/increase-your-luck-surface-area-to-get-more-customers/) 做了扩展，[Patrick McKenzie](https://www.perell.com/podcast/patrick-mckenzie-internet-famous) 让它流行起来。

我把这种运气模型比作「汇水面积」（[一个城市与水文地理学的术语](https://en.wikipedia.org/wiki/Catchment_area)）。运气仍然随机发生，但你可以把自己摆到能接住更多运气的位置上：

![图 2｜「运气表面积」示意图：把幸运度类比成汇水面积，位置决定能接住多少随机落下的东西（原文配图，图内文字为英文，未逐字核对）](https://dev-to-uploads.s3.amazonaws.com/i/ogbkk8weenqb9nltrl34.png)

Jason 的模型非常简单——多做事情，并告诉更多人。**做事与讲述**（Doing and Telling）。这已经体现出一种更主动的态度：你能为自己的生活定向，让更多正面随机事件发生。它是把「[固定型 vs 成长型思维](https://www.brainpickings.org/2014/01/29/carol-dweck-mindset/)」迁移到了运气上。

> 2021 年更新：一位读者[用这段花哨的视频把 LSA 概念可视化了](https://twitter.com/elzr/status/1381105950602461189)！

## 四种运气

另一条更早的脉络可以追溯到 1978 年的 James Austin，2007 年由 [Marc Andreesen](https://pmarchive.com/luck_and_the_entrepreneur.html) 重新带火，十年后又由 [Naval 和 Nivi](https://twitter.com/nivi/status/1094940675353784320?lang=en) 讲了一遍。

这一支没有好用的图示。James Austin 只给了一份类型清单，Marc 逐字引用。[Naval 如此总结](https://twitter.com/naval/status/1093981014920052736) 这四种运气：

> 1. 希望运气找到你。
>
> 2. 拼命折腾，直到撞上它。
>
> 3. 准备好心智，对别人错过的机会保持敏感。
>
> 4. 成为你所在领域里最好的那一个。不断打磨，直到它成真。机会会来找你。运气成为你的命运。

这段话我跟朋友引用过很多次，却总记不住这四类究竟是什么。我想了想，把它们可视化并整理成这样：

![图 3｜「四种运气」示意图：把四类运气沿两条轴摆放（原文配图，图内文字为英文，未逐字核对）](https://dev-to-uploads.s3.amazonaws.com/i/5ycsicfgoxsvxoyys5ip.png)

1. **🌱 意外运气**：你拥有和植物一样的运气。植物不会移动。一株植物长得好不好，基本只取决于它的种子落在哪里。这一类不太有意思，因为按定义你对此无能为力——当然，特权在这里起着巨大作用。
2. **🏃🏽‍♀️ 主动运气**：你不断移动所获得的运气。心里没有特定方向，但比起待在原地等待，四处走动、探索更容易撞上好东西。掷的骰子越多，越可能掷出 6。

    > 「我从没听说过有谁是坐着不动撞上什么东西的。」——[Charles Kettering](https://due.com/blog/keep-going-charles-f-kettering/)

    > 「没有极端的行动，就没有极端的结果。」——[Derek Sivers](https://sive.rs/extremex)
3. **💊 有准备的运气**：你因为注意到「某件幸运的事已经发生」而获得的运气，而多数人会错过它。最经典的例子是亚历山大·弗莱明发现青霉素，那是一次巨大的医学突破。这个发现完全是意外（一些霉菌恰好落在合适的位置 + 弗莱明恰好看见了 + 他九年前有过一次类似的、当时什么也没发生的经历），但弗莱明不仅因背景而「被独特地装备成能观察到它的人」，他还采取行动去确认了这个观察。

    > 「运气就是准备遇上机会时发生的事。」——塞内卡

    > 「机遇偏爱有准备的头脑。」——路易·巴斯德

    > 「理查德·费曼喜欢给出下面这条关于「如何成为天才」的建议：你必须把十几个自己最喜欢的问题持续放在脑子里，尽管它们大体上会处于休眠状态。每当你听到或读到一个新技巧、新结果，就拿它逐一对照你那十二个问题，看它是否有帮助。每隔一段时间就会有一次命中，人们就会说：『他是怎么做到的？他一定是个天才！』」——[Gian-Carlo Rota](http://themattheweffect.org/tag/richard-feynman/)
4. **🧲 磁性运气**：*「第四种机遇到来时不请自来，因为你是谁、因为你如何行事。」* 所有资料都把它称作「个体化行动」，但我把它改名为「磁性运气」，强调的是最终结果，而不是你怎么走到那里。我对这个概念很熟，它就是我在「学习齿轮」里说的 [「矿工」这一挡](https://www.swyx.io/writing/learning-gears/#miner)（后来在[我的书](https://learninpublic.org/)里更新成四个齿轮）。这在互联网之前就已经存在，但搜索与社交媒体给了那些怪人和偏执者巨大的触达与影响力——他们成了每一个大大小小想法与志业的精神领袖。

这四类我很难记住，所以我用两条轴把它们组织起来——**主动 vs 被动**，以及**通用 vs 个人**。第一条轴和「运气表面积」是同一个领悟：你确实有力量去做一些事情，创造出比「被分配到的」更多的运气。

第二条轴才是洞见：有些运气形式适用于所有人，有些运气形式只属于处在你这个独特位置上的人。宇宙里有一个「你形状的洞」，你可以被动地占着它，也可以成为某个想法或志业的灯塔。

## 习惯与策略

我当然觉得「四种运气」很吸引人，毕竟我跟朋友引用太多次，才写下了这篇文章。但细读之后，我认为有一个*略微*不同的方向是「四种运气」没有覆盖的（我原本以为它已经内含在「四种运气」里，后来才发现源材料里并没有，是我把自己的想法读进去了）。

![图 4｜「习惯与策略」二维模型：横轴为主动习惯、纵轴为好策略，六个动作分布在不同位置（原文配图，图内文字为英文，未逐字核对）](https://dev-to-uploads.s3.amazonaws.com/i/poue5zg9homy1eo4ml05.png)

这个模型有两点不同。它把两条轴都当成连续的谱，而不是一个 2×2。它也把重点放在（你能采取的）**行动**上，而不是**分类**上（分类更抽象一些）。我还把「主动 vs 被动」换成「主动习惯」，把「个人 vs 通用」换成「好策略」。所以我的版本更关心「你如何去获得更多运气」。「变得更磁性」并不太可执行，但你可以「认领一个领域」，或者「去折腾」，并且对这两件事到底包含什么心里有数。

其中几个想法我在以前的文章里写过，这里不再展开：

- [认领一个领域，做个人品牌](https://www.swyx.io/writing/marketing-yourself/)
- 「抄写练习」（Copywork），我写在这本书的「克隆开源应用」一章里

我认为**探索**（Exploring）和**勘探**（Prospecting）值得在这里展开。

**探索**（以及程度更轻的「磨」和「抄写」）属于**主动成习惯、但不讲策略**的活动。这不代表它不好。我认为这恰恰是你吸收通用的人生与职业建议、再套用到自己身上时要做的：你知道有一份**原则**清单，它们就是人生里普遍该做的事，你相信只要照做就会不错（例如[公开学习](https://www.swyx.io/writing/learn-in-public/)）。持续做「对」的事，然后「相信这个过程」。

**勘探**是我[从石油勘探业借来](https://en.wikipedia.org/wiki/Prospecting)的词。**勘探是高度主动的习惯，也是高度讲策略的。** 如今找石油有一整套科学，用来判断一块地有多大可能有油。你并不是确知，你做的只是概率估计。说下去容易变成同义反复，但事实是：如果你能持续评估并朝着「更可能幸运」的区域移动，你就会更幸运。在别人看来那像是运气，但你为了把自己摆到能被运气找到的位置上而投入的位移与意图，远非随机。我也写过很多次，我认为为[「大趋势」做战略性布局](https://www.google.com/search?&q=swyx.io+%22megatrends%22&oq=swyx.io+%22megatrends%22)是个好主意。

## 小结

![图 5｜「小结」示意图：把「二元运气 → 四种运气 → 习惯与策略」的推演收在一张图里（原文配图，图内文字为英文，未逐字核对）](https://dev-to-uploads.s3.amazonaws.com/i/5075sq79y4pstxpp4pdk.png)

这就是我此刻对运气的思考状态。你刚读到的最后一段还相当新鲜，过几年我可能会回来修改它。欢迎任何反馈。

但总体而言，我真正想留给你的信息只有这一句：**你可以创造运气**。就这样。我不在乎你用什么方法、用什么心智模型、引用谁的说法，我只在乎你*去*做。**去让自己更幸运一些。**

> 通常我会祝你走运，但现在你手里有的东西，比一句祝愿更好 😂

## 延伸阅读

- 《The Serendipity Mindset: The Art and Science of Creating Good Luck》（[书](https://www.amazon.com/gp/product/B0818ZH58R/ref=as_li_tl)、[播客](https://www.artofmanliness.com/articles/podcast-662-the-art-and-science-of-creating-good-luck/)）
- 《纳瓦尔宝典》中的 [How To Get Lucky](https://www.navalmanack.com/almanack-of-naval-ravikant/how-to-get-lucky)
- David Perell 的 [How to Maximize Serendipity](https://www.perell.com/blog/serendipity)
- Richard Meadows - [Optionality: How To Make Your Own Luck In Life](https://modernwisdom.libsyn.com/269-richard-meadows-optionality-how-to-make-your-own-luck-in-life)
- GitHub ReadME 项目：[Publishing your work increases your luck](https://github.com/readme/guides/publishing-your-work)（另见 [HN 评论](https://news.ycombinator.com/item?id=32071137)）
- Richard Wiseman 的 [运气的 4 个前兆](https://www.youtube.com/watch?v=lKxFDqP1Yw4)（乐于接纳机会、直觉、乐观主义者、有韧性）
