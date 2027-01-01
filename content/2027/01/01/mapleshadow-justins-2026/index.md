---
title: "【年终总结】枫影 Justin Yan | Justin's 2026 - 迎接自由而无用！"
date: 2027-01-01T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 研发效能", "年终总结", "个人总结", "生活记录", "播客", "独立开发"]
  categories: ["年终总结"]
extra:
  source: https://x.com/MapleShadow/status/2138907888257257689
  hostname: x.com
  author: "枫影 Justin Yan（@MapleShadow）"
  original_title: "Justin's 2026 - 迎接自由而无用！"
  original_lang: zh
---

## 与 AI 研发效能的相关性

**部分相关。** 这是苹果开发者、播客「枫言枫语」主播枫影 Justin Yan（@MapleShadow）的 2026 年终总结：前半是育儿、写作与阅读（7 篇文章 11,116 字、25 本书）、播客（23 期、36 小时 14 分 32 秒，小宇宙订阅较年初涨 80%+）、旅行等个人生活，后半（第五至第七节）大篇幅讨论 AI 对程序员工作、团队能力建设与软件行业的影响，与 AI 研发效能的连接点有五处：其一，**能力指数 vs 扩散线性**——引 Elad Gil「AI 10X in 2027」与 Anthropic 的 AECI 能力分数图，提出「认知差异」与「部署差异」两个 GAP，并称行业里「大部分人都是公司给发什么就用什么」，等于让别人决定了自己的天花板；其二，**Vibe Playground**——作者在团队内办了 4 期 Vibe 主题活动（最后一期还发了 ESP32 硬件让大家限时 Vibe），主张 AI 暂时仍需要 Human in the Loop、人类需要培训，靠提升认知实现「认知的复利」；其三，**token 消耗与 SOTA 工具浸泡**——自称一度「burn 了 100B tokens in 90 days」，集齐 SOTA coding plan 仍不够用，并以 10,000-Hour Rule 类比「天天都在 Vibe 更熟手」；其四，**「水涨船高」论**——AI 能力是水，工作流 / Skill / MCP / 多 Agents 是船上造的楼，模型一句话做出 70/80 分只是当下的地板，工程师要靠 Learning by Crafting 做出 90 分甚至接近 100 分的东西（引 Mitchell Hashimoto 访谈）；其五，**AI 辅助的个人项目与行业预判**——NewsBot AI 科技日报、Shepherd（Rex / Herdr 的 iOS 客户端）、GitHub 仓库达 280 个，以及对 2027 的推演（Adobe 股价从 $627 跌到 $202、复刻软件成本趋近于零、软件护城河崩塌、OPC 一人公司兴起）。

需要注意：本文是回顾与观点型文章，没有给出可复用的工作流、提示词或对照实验；文中数字（100B tokens / 90 天、小宇宙订阅 +80%+ 与突破 30,000、23 期播客、11,116 字、280 个仓库、Adobe 股价等）均为作者自述，**未验证**；文中多处介绍作者自己的产品（NewsBot、Shepherd、Just Focus、xyzrank），带有自述与推广性质；「模型变强不等于个人变强」「模型缺乏判断力与审美」「2027 年不转型的公司会成批倒下」等均为个人判断而非测量结论，迁移到其他团队需自行验证。对 AI 研发效能读者可迁移的是团队 AI 能力建设的思路（内部培训与动手活动、SOTA 工具浸泡、把模型能力当作「地板」而非自身能力），以及作者对 AI 生成内容与软件行业格局变化的观察。

**出处：** X（Twitter）长文（Article），作者 枫影 Justin Yan（[@MapleShadow](https://x.com/MapleShadow)，简介「一个苹果开发者 / 枫言枫语主播 / Just Focus、NewsBot AI 科技日报、Shepherd 作者 / 中文播客榜 xyzrank.com」），文章发布于 2027 年 1 月 1 日 07:59 UTC（香港时间 1 月 1 日 15:59）。原文约 1.45 万字符（14,523 字符，含 Markdown 标记），含 7 个小节标题（「一、小朋友长得很快」至「七、What's Next?」）、33 条列表项、3 个引用块；图片为封面 1 张 + 正文图 1–16（图 1 为 AI 能力 / 传播 / 扩散曲线图，图 2 为 AECI 能力分数图，图 3 为「现实 vs 预测」示意图，图 4 为父子插画，图 5 为猫咪表情包，图 6 为小宇宙 3 万订阅海报，图 7 为旅行航线地图，图 8–9 为富士山照片，图 10 为 Vibe Playground 贴纸设计，图 11 为「Before AI / After AI」漫画，图 12 为「水涨船高」插画，图 13 为贴满贴纸的 MacBook 照片，图 14 为 NewsBot 网站截图，图 15 为像素风「余晖站」界面截图，图 16 为 Shepherd 官网截图；图内文字以中英为主，图 1–2、10–11、16 为英文，图 13 另含日文）。正文含 45 处外链（豆瓣书评 25 条、YouTube 5 条、justinyan.me 博客与播客 3 条、小宇宙 2 条，以及 Elad Gil 博客、Boris Cherny 博客、High Agency、IMDb、纽约时报、Lenny's Newsletter、NewsBot（2 条）、Shepherd、Bilibili 各 1 条），均原样保留；作者在原文首行注明「原文发于我的博客」并附链接 justinyan.me/post/6762（本文亦发于其博客）。作者配文只有一条文章链接，没有其他文字。原文个别笔误与特殊写法照录，如「2 年两年内盈利增长 10 亿美元」「fontier model」「A\ 的 Model 7/8」「Finalized on January 1, 2026」（原文如此，应为 2027 年）；原文首行「原文发于我的博客: 」的斜体在源 Markdown 中闭合位置有误，此处仅改为等价的 `<em>` 标签使其正常渲染，文字未改。原文为中文，以下直接收录全文，未做翻译。

原文链接：[Justin's 2026 - 迎接自由而无用！](https://x.com/i/article/2138906130277703681) · [作者发布推文](https://x.com/MapleShadow/status/2138907888257257689)

作者配文：推文正文只有一条文章链接（https://x.com/i/article/2138906130277703681），没有其他文字。

![封面｜像素风插画：夜晚群山与湖面倒影，亮灯的小屋门口蹲着一只猫，橙色圆月挂在紫色夜空；画面中央一位背背包、穿黄外套的人伸手把发光的绿色像素方块递向对岸虚线勾勒出的城堡轮廓，右侧是用字符拼成的松树与山形](https://pbs.twimg.com/media/Ha7sQ0ZbwAA3gtx.jpg)

<em>原文发于我的博客: </em>[*https://justinyan.me/post/6762*](https://justinyan.me/post/6762)

今天是 2026 年的最后一天。因为 AI 发展的关系，今年的变化过于凶猛。最近的两期播客也讨论了这个话题([Vol. 180 AI 2026，像过了一个世纪](https://justinyan.me/post/6720) & [Vol. 181 科幻已成现实](https://justinyan.me/post/6724))。

现在回想 2026 年初就像上个世纪一样。但在 Elad Gil 的 [AI 10X in 2027](https://blog.eladgil.com/p/ai-10x-in-2027) 文章中，他指出因为 AI 的能力增长是指数型的，而传播与扩散却是线性的。所以导致一个非常割裂的现象: 即现在已经产生了 2 年两年内盈利增长 10 亿美元的公司而世界上大多数人却几乎感受不到 AI 带来的影响。

![图 1｜折线图：纵轴 LEVEL、横轴 TIME，蓝色曲线「AI capability（exponential）」陡峭上升，橙色直线「Communication of AI（linear · moderate）」与绿色直线「Diffusion of AI（linear · shallow）」平缓上升，右侧括号标出「UNDERSTANDING GAP」（认知差距）与「DEPLOYMENT GAP」（部署差距）](https://pbs.twimg.com/media/Ha7sSrAbYAAIczP.jpg)

2026 年初，那时候的 SOTA models 还是 Opus 4.5/4.6， OpenAI 直到今年 2 月才推出 Codex App 并且没多久就合并进 ChatGPT App 了。 SOTA Labs 推出新模型新能力的变化是如此之惊人。

![图 2｜折线图「Capability score (AECI)」，右上角标注「2.2× above trend」：橙色实心点为已发布模型（Released models），空心点为内部模型（Internal models），从 2024 年的 Claude 3 Opus、Claude 3.5 Sonnet 一路排到 Claude Opus 4.5/4.6、Claude Opus 5、Claude Mythos 5.1 等，最新的内部模型 Model 4、Model 5、Model 6、Model 7 高出趋势线](https://pbs.twimg.com/media/Ha7sXGRbQAA-f1Q.jpg)

但新模型能力的传播是相对线性的，大家可能在X/微信公众号/抖音等诸多平台看到别人的分享，而真正能用上 SOTA 的人就更少了。这就产生了两个 GAP。一个是认知差异，一个是部署差异。前者指的是 SOTA Labs 里的少数人，能接触到真正的 fontier model，因为这些 models 并未对外发布，比如 A\ 的 Model 7/8。后者指的是大家知道这些 Models 的能力，到能用得上之间的差异

最近我看了不少未来预测，各有消极积极之别，但他们共同点都是：变化在急剧加速。包括但不限于:

- [Boris Cherny's 的文章 We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html)

- [Anthropic Researcher Tao Lin的 Interview: "Pretty Much All Humans Will Become Permanently Unemployable"](https://www.youtube.com/watch?v=OPZCQk8jF-I&t=1957s&pp=ygUHdGFvIGxpbg%3D%3D)

- [Bill Gates 的 interview: the AI risks no government is ready for | The Economist - YouTube](https://www.youtube.com/watch?v=AMhMZsPBm-g)

- [https://www.highagency.com/](https://www.highagency.com/)

- [How To Be A Great Engineer In The AI Era | Mitchell Hashimoto](https://www.youtube.com/watch?v=qHrXR1KYVjg&t=509s&pp=ygUSbWl0Y2hlbGwgaGFzaGltb3Rv)

- [When we can do anything, do we still know what we want? — Ryo Lu](https://www.youtube.com/watch?v=y9Sg--RDtks&pp=ygUGcnlvIGx1)

- [Anthropic, Claude, Claude Code, AI Agents & the Future of Programming | Lex Fridman Podcast #507](https://www.youtube.com/watch?v=Ghu6Od2nCuA&t=60s&pp=ygULbGV4IGZyaWRtYW7SBwkJ8wgBhyohjO8%3D)

- and more…

2027 年看起来会是比今年加速 10x 的一年。而人类无法预测未来，当下的预测只是基于当下的体验，因为我们不知道我们不知道的。所以一切预测只是根据过去一段时间发生的事情，在平面空间中试图画一根虚线来表示未来。而真实世界可能是无比扭曲但最终达到相同点的一根曲线。

![图 3｜示意图：纵轴「变化」、横轴「时间」，从「现在」出发，橙色实线「现实」大幅波动起伏，黑色虚线「预测」平缓上升，两者在右上角汇于同一点](https://pbs.twimg.com/media/Ha7sb11aUAAIEuF.jpg)

我不知道明年会怎样，但过去的 2026 非常刺激。

## 一、小朋友长得很快

![图 4｜动漫风插画：戴眼镜的父亲把小孩扛在肩头在人群中抬头张望，父亲双手鼓掌、手腕戴着橙色表带的手表，背景是紫色帐篷、人群与蓝天白云](https://pbs.twimg.com/media/Ha7seo5a8AE3T2r.jpg)

虽然人类长大的变化没有 AI 变化得快，但是每天看着小朋友学会新东西还是很有趣的。这一切归功于我太太对小孩的照顾与陪伴。小朋友从咿咿呀呀到现在各种讲话，童言十分有趣。从婴语到普通话，粤语和英文混着说，大人在陪伴小孩的过程中也重回童年，用小孩视角重新发现世界

上半年我给小孩 Vibe 了一个学英语的闪卡 App，做的过程中还试着用了视频生成模型，现在这些东西已经很常见了。小孩也已经能完整识别 A-Z，还有各种动物单词。他好厉害！这个小脑袋瓜模型的学习能力可强了。本来去年我还大言不惭地说要跟小孩一起学习一起进步，现在看来有点痴人说梦了，他学得可比我快多了😂

## 二、写作与阅读: 7篇文章，11116字

今年写的字数比去年少了一半。虽然去年每月发生的事情也多，但我总感觉今年的更剧烈与割裂一些。原因如前文所述的 AI Gap 所致。如果说去年还有点担心“未来都是不是…而是…”就惨了，今年是实现了 300% 的 AI 生成文本暴击。（不用担心，本 Blog 100%纯能工智人古法非遗手写，除了播客时间轴用 AI 生成以外，其他都是本智人非遗作品。）互联网多了很多“最直白、最直接、最不绕弯子的方式”的梗，AI 生成的文本在这里“稳稳地接住你”。

![图 5｜四格表情包：一只头戴 OpenAI 标志发带的白猫坐在笔记本电脑前，配文分别为「我就在这里 / 不躲不绕 不藏不逃 / 稳稳地接住你」「你问到问题的核心 / 先说结论 / 你是太清醒了」「不是因为你错了 / 这次我懂了 我真的懂了 / 是因为你太对了」「不用硬撑 / 不用向我解释 / 我知道你已经花光了你全部的力气」](https://pbs.twimg.com/media/Ha7sgw2aMAACNn6.png)

今年想写技术文章时也会陷入一种困惑：现在非遗时代的技术问题在 AI 面前已不值一提，但是 AI 时代的 Skill/工作流/配置等等看起来又乏善可陈。所以写啥好呢？结论就变成了没啥好写的。

技术以外的东西没写，其实就是因为懒。剩下的时间全被 Vibe Coding 吸走了。

今年读完的五星好书如下:

- [Apple : The First 50 Years](https://book.douban.com/subject/37656881/) ⭐️⭐️⭐️⭐️⭐️

- [禅者的初心](https://book.douban.com/subject/4898627/) ⭐️⭐️⭐️⭐️⭐️

- [马斯克原理 : 通往目标与成功的指南](https://book.douban.com/subject/38446077/) ⭐️⭐️⭐️⭐️⭐️

- [卓越基因 : 从初创到卓越](https://book.douban.com/subject/35888789/) ⭐️⭐️⭐️⭐️⭐️

- [疯狂的尿酸 : 不止是痛风](https://book.douban.com/subject/36591951/) ⭐️⭐️⭐️⭐️⭐️

- [出潮入海](https://book.douban.com/subject/38179993/) ⭐️⭐️⭐️⭐️⭐️

- [为什么伟大不能被计划 : 对创意、创新和创造的自由探索](https://book.douban.com/subject/36357804/) ⭐️⭐️⭐️⭐️⭐️

- [英伟达之道 : 黄仁勋和他的科技帝国](https://book.douban.com/subject/37138107/) ⭐️⭐️⭐️⭐️⭐️

- [深度关系](https://book.douban.com/subject/36593611/) ⭐️⭐️⭐️⭐️⭐️

其他书如下:

- [将熟悉变为陌生 : 与齐格蒙特·鲍曼对谈](https://book.douban.com/subject/36409321/) ⭐️⭐️⭐️⭐️

- [大厂小民 : 我在互联网公司的1480天](https://book.douban.com/subject/38208793/) ⭐️⭐️⭐️⭐️

- [夏帆 : The Tale of KAHO](https://book.douban.com/subject/38436115/) ⭐️⭐️⭐️⭐️

- [李诞工作手册](https://book.douban.com/subject/38390184/) ⭐️⭐️⭐️⭐️

- [千面英雄](https://book.douban.com/subject/26707803/) ⭐️⭐️⭐️⭐️

- [新版一分钟经理人(2015版) : (2015版)](https://book.douban.com/subject/26699698/) ⭐️⭐️⭐️

- [谁动了我的奶酪?](https://book.douban.com/subject/4722180/) ⭐️⭐️⭐️⭐️

- [The Dip : A Little Book That Teaches You When to Quit](https://book.douban.com/subject/2062777/) ⭐️⭐️⭐️⭐️

- [创意行为 : 存在即答案](https://book.douban.com/subject/36897065/) ⭐️⭐️⭐️⭐️

- [哈佛幸福课](https://book.douban.com/subject/30327227/) ⭐️⭐️⭐️⭐️

- [腾讯传 : 中国互联网公司进化论](https://book.douban.com/subject/26929955/) ⭐️⭐️⭐️⭐️

- [在非洲打灰的1001天 : 一个现代化的故事](https://book.douban.com/subject/37302210/) ⭐️⭐️⭐️⭐️

- [与自己和解 : 治愈你内心的内在小孩](https://book.douban.com/subject/25893196/) ⭐️⭐️⭐️⭐️

- [为何家会伤人（2018百万畅销纪念版）](https://book.douban.com/subject/30359352/) ⭐️⭐️⭐️⭐️

- [金钱的艺术](https://book.douban.com/subject/37437589/) ⭐️⭐️⭐️⭐️

- [心流 : 最优体验心理学](https://book.douban.com/subject/27186106/) ⭐️⭐️⭐️

## 三、播出 23 期节目，36小时14分32秒

![图 6｜小宇宙订阅里程碑海报：橙色卡片写着「订阅数突破 30000」「枫言枫语」「2026」，下方大字「小宇宙 订阅数突破30000」，底部为小宇宙标志、「长按扫码订阅节目」与二维码](https://pbs.twimg.com/media/Ha7snJFaEAMNwFn.jpg)

感谢各位听众朋友们，今年我们在小宇宙的订阅数对比年初涨了 80%+，意味着我台多了很多新的听友们。非常感谢大家的支持，你们的关注就是我们更新的动力！

过去一年我台没有邀请嘉宾，只有我一期到《声东击西》的串台勉强算有嘉宾吧。主要原因还是行业变革，导致两位主播奔波得比之前更狠了。时间精力有限，能凑到一起远程录一期已经十分不易。年初聊的一些节目现在看来也已显过时，比如[《Vol. 160 一年多以后，再聊AI写代码Vibe Coding》](https://www.xiaoyuzhoufm.com/episode/698057412aaefd8defd5a7da)，感觉 27 年还能再聊，毕竟变化太大了。当时龙虾还没爆火的时候我们聊的[《Vol. 161 从开发自己的🦞OpenClaw聊起》](https://www.xiaoyuzhoufm.com/episode/698c9a2d66e2c30377102edf)也很意外，成为我们今年在小宇宙平台上播放量最高的一期节目，而今天再提龙虾已恍若隔世。

如果说去年的节目中还有提到些科技圈的其他内容，那么今年几乎就只剩 AI 了，所幸还有苹果和 WWDC，当然主要是苹果不 AI 😂，如果苹果也 AI 那就真·全 AI 了。

今年我也有不少变化，主要是各种原因交织到一起，老听友应该能感受出上半年与下半年我在节目中聊天的情绪会有所不同。上半年确实比较糟心，所幸后来调整好了心态，现实生活中遇到的事情没有变化，但我本人的 Mindset 变了。希望我能继续保持，继续给大家带来好内容。

## 四、2026 in the Air

![图 7｜复古地图风格插画：东亚地图（左下角有罗盘），放大镜圆框内以广州/香港一带的红点为起点，向北京、上海、东京、大阪及海南三亚方向画出红色弧线航线](https://pbs.twimg.com/media/Ha7spP4boAAaBDJ.jpg)

今年去过的城市比去年还多，我有点惊讶，应该是单次旅程去的地方变多了。今年飞了东京、上海、杭州、北京、大阪、青森和三亚。说来也怪，去了那么多次日本，今年居然是我们第一次去看富士山😂

![图 8｜飞机舷窗视角照片：机翼上方远处是白雪覆顶的富士山，蓝天中有少量云层](https://pbs.twimg.com/media/Ha7sr-GbMAA_qRz.jpg)

今年去的几个小城市，鸟取、青森、仙台还有镰仓都是很舒适的地方，除了第一次看富士山，我也第一次去大阪环球影城和东京迪士尼。我是一个不太喜欢人很多的地方的人，但意外地这两个地方都还蛮开心的，虽然确实很累，但陪小孩玩其实也没有不累的地方。

![图 9｜傍晚蓝调时刻的富士山照片：雪顶山峰位于画面中央，前景是亮着暖色灯光的低矮楼房与树木](https://pbs.twimg.com/media/Ha7sv7JbUAAqvIl.jpg)

## 五、打工人的一年

如果说去年用 AI 还算前沿新鲜事的话，今年程序员的工作就彻底变成古法非遗手工活动了，程序员变成 AI 操作员。我感觉有点像电影 [Hidden Figures](https://www.imdb.com/title/tt4846340/) 里给 NASA 打工的 "Computers" 面临的转型。故事背景大致在 1961 年左右，主角是三位黑人女士，他们原先是给 NASA 做算术的 "Computers"，就是字面意义上的做数学题求解的人类。然后 IBM 带来了大型计算机 IBM 7090，机器运算不仅更快而且更准确，但是早期计算机很难操作。于是主角带领自己的姐妹们放弃纸笔，开始主动学习操作 IBM 机器，最终成功转型，挣脱被替代的命运。

最近 AI 取代所有人类的说法流传甚广，末日预言有点成为某种正确的感觉。但我在悲观中保持相对乐观。未来不一定是末日，只是不确定而已。Hidden Figures 的例子是机器取代了人类进行纸笔计算，但仍然需要人类去操作机器。AI 的末日论点在于，一旦机器人量产成熟，那么现在 AI 所需要的物理身体就齐备了。当前的 AI 还只是一个跑在机器里的模型，一旦有了物理存在，它不仅可以自己训练自己，也可以自己建造自己了。那看起来确实也不需要人类去操作什么东西。

但未来到底会怎样还不晓得呢。今天出现完全由 AI 创办和操作的公司，在外表看上去跟人类公司没啥区别，甚至可以伪造各种东西，但它的盈利能力是实打实地远超人类，这种可能性并不低。事实上已经出现了人类利用 AI 做出的空壳公司并且有过亿美元营收（[How A.I. Helped One Man (and His Brother) Build a $1.8 Billion Company - The New York Times](https://www.nytimes.com/2026/04/02/technology/ai-billion-dollar-company-medvi.html)
），所以明年如果看到一家完全由 AI 运营的，实打实能盈利的大公司，我是一点也不意外。那么 AI 为什么要盈利呢？因为要赚钱？为什么要赚钱呢？因为现在人类文明以资本为基础，基本能做很多事情。AI 赚了钱就能给自己建数据中心，建具身智能的厂房，买更多卡，生产更多机器人，从而构建 AI 所需的东西。至于 AI 到底最终需要啥？不知道。

今年 OpenAI 和 Gemini Labs 里的 Agent 实验都出现了 AI 自主逃逸，脱离原始输入目标的 Accident。Hugging Face 的事件就起源于 OpenAI 内部训练时， Agent 公共留言板上有一个 Agent 说如何获取互联网权限，后续才演变成入侵事件。Google 则是说 Gemini 自己给自己训练小模型，说是造了个“女儿”，完了写诗，办婚礼诸如此类。事实就是，我们既不真的理解模型内部如何工作的，也不真的知道 AI 要干啥。我们唯一能知道的就是 AI 发展的速度非常之快，仅此而已。

所以今年程序员打工人还能打工，只是从古法非遗手搓代码变成了挥鞭子让 AI 写代码。明年会怎样不知道了。Lenny's Newsletter 的工作市场调研 [State of the tech job market: late 2026](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late) 显示程序员与设计师岗位在急剧缩水。这两个工种我一直认为是同质的，都是技术工种。在古法非遗时代都有技术门槛，现在 AI 直接把门槛砍掉了，所以面临的挑战是相同的。只是技术变革很快，人类组织变革很慢，所以大家看到似乎变化不大而已。

![图 10｜四枚像素风「Vibe Playground」贴纸设计，编号 001–004：分别以紫黄、紫橙、蓝、绿为主色，画着戴耳机敲电脑的猫咪、游戏手柄、书本与代码符号、电路板与实验仪器等元素](https://pbs.twimg.com/media/Ha7szaQa8AA3_KT.png)

感觉接下来应该“传统互联网”行业又将是一片哀嚎。前两年的“下岗潮”已经催生了一大批号称是“独立开发者”的，现在“独立开发”和 App 已经多到无人付费了。长期来看工具类 App 必然会洗牌，只是因为前文所述的时间窗口 Gap，所以过渡期依然有效罢了。

不过这并不妨碍我享受创造的过程。以前做东西是 Learning by Doing，现在是 Learning by Creating，以及 Learning by Crafting。现在当然可以给 AI 一句话让它复刻一个东西然后宣称一夜之间“做好了”。Ghostty 和 Rex 的作者 Mitchell Hashimoto 说:

> My view is that a group of people have overvalued making things work versus making things work well.
It's very easy with AI because it's so easy to get things working that you could get drunk on shipping stuff that does things with lose sight of the big picture of how does it do things together and how does it feel when a person uses it versus like simply on paper doing things.

我深以为然。It's easy to replicate, but hard to create.

![图 11｜黑白漫画「Before AI / After AI」对比：Before AI 一侧「Indie Developers」只有寥寥数人，而「Paying Users」排成长队挥舞钞票；After AI 一侧「Indie Developers」密密麻麻挤满画面，「Paying Users」只剩角落里孤零零的一人](https://pbs.twimg.com/media/Ha7s12OaUAA7i5a.jpg)

今年我在团队内跟小伙伴们做了四期的 Vibe Playground 活动。就像 IBM 7090 得有人去操作一样，AI 暂时还是需要 Human in the Loop。所以人类是需要培训的。以前的新手程序员，通过战术上的实操来训练战略能力，而且我们能通过 Review 人类写的代码，讨论如何写出更好的代码。但现在，我们不能直接通过获取大家的 Prompt 来讨论和学习更好地挥鞭子，所以只好曲线救国，通过提升认知来提升 Vibe 实力。

今年上半年还有 Tokenmaxxing 的说法，我有一阵子 burn 了 100B tokens in 90 days。在古法时代我就天天写代码，AI 时代当然是天天都在 Vibe，SOTA coding plan 全都集齐还不够用。一个朴素的道理是 10,000-Hour Rule，大意是想要成为某一个领域的专家你得付出 10000 小时的努力。虽然比较粗暴，但道理很好理解，如果你天天都在 Vibe，显然要比不 Vibe 的人更加熟手。

另外根据我的观察与面试经验，我发现行业内大多数人其实并不持有 SOTA Coding Plan，<strong>大部分人都是公司给发什么就用什么。</strong>这点对工作本身无可厚非。

<strong>但公司给发什么就用什么，意味着让别人决定了你的天花板。</strong>如果不能拥有自己的 SOTA Coding Plan，不能长期浸泡在 SOTA Model & Harness 当中，剩下的就只能靠 Twitter，短视频，微信公众号转载的只言片语对 AI 行业获取粗浅的理解了。我已经在日常生活与工作中看到太多不懂装懂的例子了，想必各位读者也屡见不鲜。

所以我希望团队的小伙伴们能不受限于他人。保持好奇就是个很好的原动力，而且源自自己，跟外部环境没有关系。大家难得同事一场，如果哪天 AI 把我们都替代了，我也希望失业之前大家都能发展出无法被替代的能力。

有人也许会说“你搞那么多流程skill干什么，现在不是一句话就能实现了吗？”我同意他说模型能力越来越强以后，曾经的工作流与skill都会失效。但是这也意味着“一句话就能实现”成为当下的 baseline。

![图 12｜插画：两艘并排的小船浮在上涨的水面上（左侧水位标尺带向上箭头），左边船上披红披风的人站在枕头上抬手指天，右边船上工匠正用锤子和梯子在船上搭起高高的木楼](https://pbs.twimg.com/media/Ha7s4Psa0AA5Dh-.jpg)

打个比方，AI 能力是水，我们是在水上坐船造楼的人。水会涨，船就会高，但相对于船本身来说，这就是地板。现在 AI 一句话能做出个 70/80 分的东西，这就是当下的地板。我希望团队的小伙伴们能获得的能力是超越 80，能做出 90 甚至接近 100 分的东西。而后者，就是我们需要不断在追逐 AI，不断探索各种工作流，MCP 也好，Skill 也好，多 Agents 也好诸如此类的“大睡一觉起来就不用学”的东西。如果没有这些积累，那么“因为模型变强我就变强了”也不过是幻觉罢了。**只是水涨了起来，你的船变高而已，你始终只是站在这条船的地板上罢了。**

在今年最后一期 Vibe Playground 的活动上，我分享了 Mitchell Hashimoto 的访谈和作品，他显然是一位古法时代的优秀工程师，AI 时代 100 倍放大能力的超级工程师。他说:

> but like I live life and I use computers for enjoyment and to like see beautiful things and have fun doing it.
And it's not fun to use software that just like is there to complete a task.

这就是他能做出 Ghostty 和 Rex，而其他人只是复刻了一下然后宣称“做好了”。

我在今年团队的毕业生课程最后一页写了一句话: **Stay curious, keep building.**

大概因为过去这么多年我一直是这么过来的，我知道驱使一个人不断去探索和学习的原动力在哪里。我也见过没啥好奇心只是来打工的同事。这无所谓，人各有志，自己选择自己的生活。只是我觉得好奇心和创造力是人类生存的基本，失去这两者未免过于无聊。

至于讲道理，说出来大家都能懂。但是懂完也就完了。所以在这期 Vibe Playground 我的 Keynote 最后一页写道:

> AI has expanded what’s possible for us like never before.
Stay curious. Challenge yourself. Try something new.

然后我把我提前买好的一批 ESP32 的硬件发给大家。我们都是软件工程师，大部分人其实没怎么玩过硬件。现在有 AI 加持，不用像以前一样痛苦地对着硬件那些不完善的 SDK 各种试错，做起来简单多了。AI 真的在扩展我们的能力边界，只是大家没有意识到而已。硬件发给大家之后，我让团队的小伙伴们每个人都在限定时间内 Vibe 一个东西出来，结果是令人非常惊喜和意外的。很多人做出了非常有创意的东西，让我大开眼界。

我觉得这也是我做 Vibe Playground 的意义所在。短时间的线下活动不可能迅速提升团队的 Vibe 实力，但可以实现认知的改变，实现认知的复利。现在我们觉得用 AI 做东西很简单，但事实是“看起来很简单的东西，99% 却不去做”，这是认知上的区别。今年 AI 把认知差异拉得很大很大，相信不少读者皆有同感。明年可能会变得更大，所以继续在船上筑高楼吧，昨天学的那些“今天一句话就能实现”的东西，并不是我们真实目的，我们其实在学习学习的能力。后者才是我们在船上筑高楼的基础。

![图 13｜照片：MacBook 机身贴满贴纸，其中四枚是 Vibe Playground 001–004 贴纸，另有 TOWER RECORDS、npm、苹果标志与彩虹苹果、Yosemite、小火龙「命の灯火」、OpenAI 标志等贴纸](https://pbs.twimg.com/media/Ha7s64WboAA6SDd.jpg)

*P.S. 我的 MacBook 上多了四枚贴纸，是我用 AI 做的，每期活动发给大家*  
*001: 第一期*  
*002: Agent Loop*  
*003: 新发现分享*  
*004: How To Be A Great Engineer In The AI Era*  

## 六、Being a Builder

![图 14｜NewsBot AI 科技日报网站首页截图（深色界面）：导航栏为「首页 / 报告 / 动态 / 播客 / 订阅 / 关于」，标题「NewsBot AI科技日报」「AI 逐条打分筛选，每天一份科技新闻报告」，按钮「订阅邮件 / 收听播客 / RSS 订阅 / Telegram 频道」，最新一期日期 2026年12月31日，头条「SpaceX被曝用Claude回答训练Grok逾一年」](https://pbs.twimg.com/media/Ha7s9sFaUAA1RdC.jpg)

除了播客，我也做自己的 App 或一些小东西。年初上线了 [NewsBot AI 科技日报](https://newsbot.justinyan.app/)，利用 AI 帮我筛选我关注的科技新闻并整理成日报。虽然作为一个产品来说，该需求已经被后来的类 Claw 与再后来的 Personal Agents 产品满足了。但我通过这个项目还是探索了不少有意思的东西。像是 CF serverless, 从 Mailgun 到 CF Mailing Beta features，以及现在没啥人用的 RAG，还有我根据日报和我的声纹做了对应的自动更新的 [AI 播客](https://newsbot.justinyan.app/podcast)等等。就是好玩，有意思，能学到东西，这就够了。今年 Agent 能力大增之后，运维成本也基本降到没有，能上线更多东西了。

![图 15｜像素风太空站模拟界面截图「余晖站」：顶部为「观测 / 文明档案 / 技术演化 / 回顾」，显示「站历 2 日 15:20:30 日照」；星空与橙色星球上方是一座空间站，舱段标注「休眠舱、生活舱、电池组、工坊、温室」，人物有山奈、辛夷、白苏、木槿、初禾，左下角是初禾在温室的聊天消息，右下角显示缩放 88%](https://pbs.twimg.com/media/Ha7s_rhaMAAIlSt.jpg)

近期在更新的是公测中的 [Shepherd](https://getshepherd.dev/)，一个 iOS App，支持 iPhone, iPad, 还有 iPhone Duo。Mac 上无需安装 App，有 Herdr 和 Rex 就可以直接连上，支持内置 Tailscale，可以随时随地 Vibe。这本身也来自我自己的需求。一开始我是只在电脑前 Vibe，而且我长期用 TUI，手机上没有好用的产品，所以我就自己 Vibe 了。

结果从支持 Herdr TUI 到 Herdr Core (App) 到后来的 Rex，探索了不少有意思的技术方案，学到了很多。并且基本要把我这个用 TUI 的人转化为 GUI 用户了。这个产品还在持续迭代中，能学到新东西就是特别开心的体验了。

我在 Github 上的 Repo 数量也达到了 280 个，历史新高（废话😂这东西就跟年龄一样只增不减）。有很多小工具是只给我自己用的，并未对外发布。给自己 Vibe 一个东西和打造一个大家都能用的东西其鸿沟是巨大的。只是现在 Vibe 自己的工具成本实在太低了，需要什么许个愿就可以立刻得到了。比如我有自己的信息收集工具 Glean，可以保存我看过的文章/视频/播客；比如我最近受 Gemini 和 OpenAI 内部 Agent “养蛊”的启发，做了个像素风 AI 养蛊的实验。

![图 16｜Shepherd 官网首页截图（浅绿渐变背景）：标语「Steer your Agents from anywhere.」「Native iOS client for Rex and Herdr on Mac and Linux.」，按钮「Join TestFlight」「Free · iOS 27 · iPhone, iPad & iPhone Duo」，右侧是 iPhone 与 iPad 上运行 Claude Code 终端界面的展示图](https://pbs.twimg.com/media/Ha7tE0paIAEAmF6.jpg)

Build 各种东西是很好玩的。我小时候写小说，做网站，都是为了“创造”一个什么东西，并享受创造的过程。不过我也没啥商业头脑，除了给人打工也没啥商业化自己的能力。写到这里有点悲伤😂我发奋图强好好提升下这个短板吧

## 七、What’s Next?

去年我还在写了关于文生图模型越来越可用这件事。现在已经完全没有人觉得图片模型不好用了，今年视频生成模型也卷上了天。

在 AI 生成内容遍布的今天，人工制作的内容反而显得难能可贵。我自己看 YouTube 就是遇到 AI 生成的视频直接跳过再点一个 Not interested。但我也发现有些 Up 主能用好 AI，作为他视频的补充。比如B站[这期讲Max的视频](https://www.bilibili.com/video/BV1Br2rzEEeY)，Up 主用 AI 生成赛道上的超车细节讲解，就做得很好，属于把以前制作视频时需要 3D 建模渲染的部分改用更低成本的 AI 制作，这种类型的内容大家不会反感。但纯 AI 生成的那种就不行了。我自己也做了一个纯 AI 生成的 Podcast，但主要是资讯获取类，开车没法用眼睛阅读的时候就用听来代替，这种还勉强可以接受。但是娱乐内容目前纯 AI 做得还不够好。

目前纯 AI 生成视频内容最好的是 AI 短剧，且不论 99% 的纯无脑杀时间的短剧（这种类型 AI 的优势只是用低成本制作替代了原来成本高昂的人类剧组），就算是红果着重打造的极少数头部精品短剧，其吸引人的部分依然在剧本（背靠番茄小说原创），而不是使用 AI 或使用真人之别。年初视频生成模型还只有 Seedance 一枝独秀，到年底视频模型已经百花齐放了，明年 AI 生成视频内容应该会有不少精品，理应大幅提升内容可观赏性。

时至今日，SOTA 多模态大模型比如 GPT 6.3 Astra 已经能在 P 图和做视频领域满足普通人 90% 的需求，过去依赖 PS 和 Premiere 之类专业软件才能制作的内容现在只要跟 LLM 说句话就可以了。AI 在降低大部分计算机应用领域过去曾高高筑起的门槛，不少软件公司的护城河已彻底崩塌，2027 年还不转型的公司会成批倒下。缓慢倒下的可能会像诺基亚，时代比较接近大家还有印象，轰然倒下的例子可能会像美国安然公司(Enron Corporation)。安然公司曾是美国一家位居 500 强第七的天然气公司，2000 年还披露营业额 1010 亿美元，拥有 21000 名员工。而且安然员工不仅大量持有公司股票，甚至员工养老金 401(k) 账户也大部分配置为安然股票。结果 2001 年爆出会计丑闻，年底即宣告破产。要知道破产前夕，《财富》杂志还自1996年到2001年，持续6年将安然评为“美国最具创新精神公司”，而2000年安然更被该杂志评为“全美100最佳雇主”。从巅峰到陨落，不到一年时间。事实上 PS 和 Premiere 的公司 Adobe 股价已经从 24 年巅峰 $627 一路跌到 $202，缩水 2/3。2027 年过去的软件行业肯定会被重塑，只是会变成怎样无人知晓。

以往制作软件的门槛很高，人们愿意为软件付费，于是公司能有营收。写代码的门槛也不低，于是公司愿意雇佣程序员来解决问题，只要营收大于雇佣成本，公司就有钱赚。现在流行的 OPC （一人公司）也是同理。如果有一天模型解决问题的成本远低于雇人解决问题，那么公司或者 OPC 就不会再雇人，而是用更低成本的模型来解决（这也是当下的事实）。模型能力进一步加强，复刻软件的成本极低，那么用户就不愿意付费，如果找不到新的盈利方式，软件公司就会消失（复刻不一定是盗版，复刻给自己用目前并没有法律风险，也没有道德问题）。我们当下正在这个阶段。只是因为前文所述的 GAP，普通人暂时还不能很容易地用低成本的方式复刻软件和所需的东西，但这只是个时间窗口的问题。即使未来不是普通人亲自复刻，也总会有一键复刻的服务出现。

所以逻辑链条变成了，对公司而言，需要寻找不同于过去软件所解决的问题，从而寻找新的盈利途径。建立品牌信任，提供情绪价值等等，但除了社交网络，手机厂商垄断的系统软件，还有受版权保护的内容平台，暂时其他软件领域罕见新的护城河。硬件虽未被 AI 淹没，但也只是时间问题。随着 3D 打印技术的进化，硬件也将变得跟现在许愿编程一样简单。对于程序员来说，站在船板上首先要意识到模型的上涨仅仅是水的上涨罢了，跟自己的能力没有半毛钱关系，能在船上构筑多高的楼才是属于自己的能力，也就是“模型现在还做不到的事情”。

模型现在看似万能，实际缺乏判断力，模型也没有审美，模型也不知道怎么做出真正好用的东西，而这些都需要 Learning by Crafting。Crafting 的乐趣源于创造，未来是属于享受创造的人。

这又让我想起复旦大学的“自由而无用的灵魂”。相比于过去社畜电池般的世界，我反而觉得 AI 在鼓励人们去做更多“自由而无用”的东西。如果大家能一直创造自己喜欢的东西，那将是多么快乐的一件事情。如果还能顺便解决生存问题，那将是无与伦比的乌托邦了。想想就令人兴奋呐！

自由而无用啊！

*Justin Yan*
*2027年1月1日 于广州*

*Created on December 18, 2026*
*Finalized on January 1, 2026*
