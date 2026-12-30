---
title: "Akash 年终推荐｜2026：数据流之年"
date: 2026-12-30T00:00:00+08:00
draft: false
taxonomies:
  tags: ["AI 系统设计", "性能优化", "系统设计", "行业观察"]
extra:
  source: https://davidhdong.substack.com/p/2026-the-year-of-dataflow
  hostname: davidhdong.substack.com
  author: "David Dong"
  original_title: "2026: The Year of Dataflow"
  original_lang: en
---

## 与 AI 研发效能的相关性

**部分相关。** 这是一篇关于 AI 硬件与编译器架构的系统性长文（作者自述是一个系列的第一篇），核心论点是：从深度学习时代到推理时代，计算机系统正不断把「接缝」（seam）——跨越物理边界的生产者-消费者边——拉进架构设计之中。文章从 HBM→SRAM 的 FlashAttention 讲起，提出由内向外的五条接缝阶梯（S1 算子内、S2 芯片内、S3 算子/编程模型、S4 纵向扩展、S5 系统），再以 TPU、SambaNova、Groq、Cerebras 四种数据流加速器说明「四种架构消除四种税」，随后讨论推理负载（动态批次、可变序列长度、KV cache、MoE 路由）如何改变编译期静态特化与运行时的分工，并延伸到 GPU 内部的 TMA/warp 特化/Tensor Memory/Tile IR、TileRT 持久巨型内核、NVLink SHARP 网络内归约、TPU 8t/8i 的拓扑选择、NVIDIA Vera Rubin 与 LPX 的注意力-FFN 解耦、Etched 与 Taalas 的产品边界。它与 AI 研发效能的连接点在于：文章描述的正是承载 AI 训练与推理的底层系统，其目标指标（首 token 时间、每输出 token 时间、尾延迟、每美元/每瓦 token 数）直接决定 AI 应用与 Agent 的可用成本；而软件侧的趋势——分块级编程模型、持久内核、编译器统一调度计算/内存/通信——与 AI 工程从「逐算子优化」转向「整图与端到端流水线设计」的思路一致，对从事 LLM 推理服务、训练基础设施和 AI 系统设计的工程师有直接参考价值。文章不涉及研发组织流程、代码助手或 AI 编程实践本身，因此不归入 AI 研发效能主题。文中所有数字、估值、案例与判断（如 Cerebras 上市估值、TPU 8i 的 SRAM/带宽/跳数、WSE-3 的 44 GB SRAM、TileRT 的适配范围、AMD 收购 Taalas 等）均为原文作者自述，**未验证**；其中作者在 SambaNova 的亲历属于个人陈述。原文为英文，以下为全文完整翻译，保留原文段落顺序、图片与链接。

**出处：** Substack 博客（davidhdong.substack.com），作者 David Dong（[Substack 主页](https://substack.com/@davidhdong)），发布于 2026 年 8 月 19 日 15:00（UTC，即北京时间 23:00）；正文含图 1–11（其中图 8 为文内嵌入帖子的出版物标志，图 5、10、11 带有原站截图图注），另有封面图 1 张；图内文字为英文。原文为英文，以下为全文完整翻译，保留原文全部章节、段落、链接与格式。

原文链接：[2026: The Year of Dataflow](https://davidhdong.substack.com/p/2026-the-year-of-dataflow)

![封面｜黄仁勋身穿黑色皮衣站在一排服务器机柜前，画面下方有青色英文文字「it's all dataflow」](https://substackcdn.com/image/fetch/$s_!hl4P!,w_1200,h_675,c_fill,f_jpg,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2c8a1666-a2c3-4cc2-9228-45593f9cfa98_1792x1008.jpeg)

我在看 Eric Vishria 解释 Benchmark 为什么在回避硬件十年之后投资 Cerebras。他的论证很简单：随着算力增加，你也需要附近有更多内存，计算单元之间也需要更高带宽。这三者持续扩展，最终芯片边界就会挡路。Cerebras 的答案是让芯片大到一整片晶圆。

那是 2016 年，当时这看起来像是一种极端的立场。2026 年 5 月，Cerebras 以超过 560 亿美元的估值上市，并与 OpenAI 签订了一份多年协议，部署 750 兆瓦的晶圆级系统。

这笔押注经受住了时间检验，因为它从来就不是关于晶圆的。它关乎一条边界。算力越来越快，供给它的东西却没有跟上，而跨越二者之间的成本成了设计问题。Cerebras 很早就把这个观察推到了物理极限。此后所有人都在从别的方向抵达同一个地方。

大约在 2017 年，建造加速器的理由是深度学习。到了 2026 年，理由是推理。两者都把计算机系统推向数据流（dataflow）。

深度学习给了硬件一种异常规整的工作负载：大张量运算、已知的依赖关系、重复的层，以及足以支撑专用硬件和昂贵编译的复用率。推理把这一点推得更远。同一个模型可能要执行数十亿次，而延迟越来越取决于权重和 KV cache 存在哪里、激活值如何在各阶段之间流动，以及通信能否与计算重叠。

一旦这些成本变得重要，单独优化每一个算子就不再足够。生产者-消费者边必须保持可见：哪个算子产生一个值，这个值存在哪里，如何移动，以及消费者何时可以运行。

这就是本系列所说的数据流版本。观察它的最清晰方式，是看一个算法如何围绕一条单一边界被重写。

## **同样的数学，同样的硅片，不同的执行方式**

![图 1｜原文配图](https://substackcdn.com/image/fetch/$s_!gpEP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd9554949-d2e4-46fc-9121-1fa172e783a7_1400x788.png)

一个直白的实现会把注意力分数矩阵写到 HBM，读回来做 softmax，然后再写入并读取另一个大型中间结果，之后才乘以 V。FlashAttention 则以分块（tile）方式工作。Q、K、V 块被搬入 SRAM，计算出一个分数块，更新 softmax 状态，并在数据仍在片上时消费结果。完整的注意力矩阵永远不需要在 HBM 中存在。在反向传播时，它重新计算数值，而不是存储后再重新加载，因为在现代加速器上，额外的算术运算可能比再走一趟内存更便宜。

重要的不是数据不再移动。而是生产者-消费者链围绕内存层次被重新组织：值在足够靠近计算的地方停留足够久以便复用，并在不得不写回之前就被消费。同样的注意力，不同的物理执行。

这是一条边界：HBM 到 SRAM。另外还有四条。

## **接缝阶梯**

接缝（seam）是一条跨越物理边界的生产者-消费者边。边界可能位于一个算子内部、内存层级之间、算子之间、芯片之间或机架之间。对于每条边，系统必须决定值存在哪里、如何移动，以及它的消费者何时可以运行。放置与调度是耦合的：值存在哪里影响它何时到达，而它何时被消费影响它必须保持存活多久。

五条接缝组织了后面几乎所有的内容。在本系列余下的部分，我将用编号来指代它们。

![图 2｜原文配图](https://substackcdn.com/image/fetch/$s_!IHXl!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd4ef9291-a03b-4dc7-b6f5-b6bcb93cee51_1448x1086.png)

我用*接缝*这个词，是因为没有哪个现有的单一术语能覆盖全部五条边界。各个单独的想法已经有各自的文献——内存 I/O、避免通信的算法、布局与布线——但生产者-消费者路径是共同的研究对象。

沿这些接缝向外看，设计目标变得更大：从算子内部的移动，到算子与芯片之间的通信，最终到一个 token 穿越多种机器所走的路径。

## **为什么接缝重要**

**每一次依赖跨越接缝，它都会产生一笔物理账单。** 接缝伸得越远，能进入这笔账单的东西就越多：距离、序列化、缓冲、重定时（retiming）、交换、协议和同步。

![图 3｜原文配图](https://substackcdn.com/image/fetch/$s_!b6cM!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcadc25b6-5fb5-4697-af67-dba6d880c210_1168x784.jpeg)

成本并不随接缝编号严格递增——一条好的芯片间链路可能比一次 HBM 访问更便宜。真正增加的是**生产者和消费者之间隔了多少机械装置**。

随着算术变快，这些边界变得更加重要。这就是为什么 AI 系统不断把昂贵的接缝拉进架构里。

## **为什么深度学习让一个旧想法变得经济**

数据流比当前的加速器产业古老得多。在经典模型中，一个运算在它的输入可用时变得可执行。执行遵循生产者-消费者依赖，而不是由程序计数器走过一段固定的指令序列。

```
A ───┐
             ADD  ───► C
B ───┘
```

这条点火规则（firing rule）是关于因果性的陈述：在 A 和 B 存在之前，ADD 不能运行。数据流机器把这种依赖带入执行本身。值被产生、路由、存储、与消费者匹配，然后使能下一项工作。

几十年前，研究者就围绕这个想法建造机器。Dennis 的静态数据流模型、MIT 的带标签 token 架构，以及 Manchester Dataflow Machine，在如何表示和调度依赖上各不相同，但它们有同一个问题：工作单元太小。如果每个标量运算都需要操作数匹配、token 存储、路由和调度，那么围绕算术的机械装置可能和算术本身一样昂贵。

深度学习改变了这种经济学。如今，一次放置或调度决策所管辖的单元可以是一个张量分块、一个融合算子，或一个包含数百万次运算的完整流水线阶段。这些图异常规整，并以巨大的规模重复。当编译得到的映射要运行数十亿次时，花几分钟或几小时编译一个模型是合理的。

换一种说法就是改变视角。不要从一个单元出发问它执行什么，而是跟随值：它在哪里被产生、如何被变换和路由，以及接下来在哪里被消费。

所以本系列的工作定义是：面向数据流的系统把生产者-消费者依赖显式地带入执行，使放置、存储、移动和调度可以围绕这些依赖来组织。接缝阶梯追踪的是这种依赖在物理上延伸了多远。

## **四种架构，四种税**

2016 年之后出现的芯片被归为数据流加速器。这掩盖了有趣的部分。每一种都针对传统机器要缴纳的一种不同的税。

#### **TPU 把内层循环硬连线。**

![图 4｜原文配图](https://substackcdn.com/image/fetch/$s_!ewON!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F44d4e03d-3e32-425b-a986-3a533d7edf91_370x540.png)

一个 TPU 核心围绕矩阵乘法单元（MXU）构建。在每个 MXU 内部，操作数流经脉动阵列（systolic array），并在从一个乘累加单元移动到下一个时被复用。编译器把更大的张量运算分块映射到这些单元上，并让它们保持有数据可算。被消除的税是稠密矩阵乘法内部的操作数移动：值停留在靠近算术的地方，而不是反复穿越通用的内存层次。TPU 把 S1 变成了架构。

#### **SambaNova 把模型映射到空间机器上。**

![图 5｜SambaNova 对比 NVIDIA：AI 芯片组对比｜SambaNova](https://substackcdn.com/image/fetch/$s_!e0_d!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1bb64e6c-e3e0-4ebc-8a55-18ad3104eb58_1024x587.png)

RDU 是由计算单元、SRAM 存储单元和可配置开关组成的织网（fabric）。编译器决定每个运算在哪里运行、中间张量存在哪里，以及值如何在它们之间移动。芯片的不同区域同时执行模型的不同部分；一个激活值可以直接流入它的消费者，而不必先变成某个内核的输出、之后再被读回来。TPU 固定了一个主导算子内部的流动。SambaNova 让编译器负责跨算子的流水线——这换来了跨算子的局部性和重叠，也让物理放置成为编译的一部分。SambaNova 把 S3 变成了编译器目标。

#### **Groq 把模型变成一张时刻表。**

![图 6｜原文配图](https://substackcdn.com/image/fetch/$s_!cz20!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff86b86bd-0620-48a7-b63f-f0b94e8d3b89_800x386.jpeg)

Groq 给编译器类似的权限，并把它延伸到精确的时序。SRAM 是主存储而非缓存，计算、内存访问和芯片间通信都在执行之前被调度。编译器决定一个值何时被读取、一次矩阵运算何时开始、一个结果何时被传输，以及下一个芯片何时消费它。结果是确定性的延迟：缓存未命中、动态仲裁以及大部分运行时调度都离开了关键路径。SambaNova 让放置和路由显式化；Groq 更进一步，提前固定了到达时间表。

#### **Cerebras 把芯片间通信搬到晶圆上。**

![图 7｜原文配图](https://substackcdn.com/image/fetch/$s_!is1a!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4c457cb1-4cd5-4c85-ba8d-7ad67ae58ad2_2194x1243.jpeg)

Cerebras 也做编译期放置和路由，但基底不同。Wafer-Scale Engine 是一个由处理单元组成的大型二维网格，每个处理单元都有本地 SRAM 和一个路由器。传统的加速器集群反复离开一个封装、穿过 SerDes 和交换机、再进入另一个封装。Cerebras 把片上网格拉伸到整片晶圆上，把一大类原本属于网络通信的传输变成了晶圆上的短距离移动。Cerebras 把 S4 变成了一个硅片层面的决策。

值得注意 Cerebras 没有吸收什么。WSE-3 大约带有 44 GB 片上 SRAM，这不足以容纳一个前沿模型的权重，所以权重存放在外部的 MemoryX 设备中，逐层流式送入晶圆，而激活值保持常驻。业界最激进的 S4 答案刻意保留了一条 S2 风格的接缝。请记住这一点；这正是最后一篇文章要讨论的全部问题。

**四种税：**

- **TPU** → 减少矩阵计算周围的操作数移动
- **SambaNova** → 减少算子之间的内存和调度成本
- **Groq** → 消除运行时的时间不确定性
- **Cerebras** → 消除封装和网络距离

接缝各不相同。把它们拉进设计的理由是一样的。

*（本文不是关于硬件架构的，所以有很多细节我不会深入。想深入了解的话，[Irrational Analysis](https://open.substack.com/users/135313705-irrational-analysis?utm_source=mentions) 一直是个好来源。比如下面这篇）*

> **嵌入帖子｜Irrational Analysis**：［未完成草稿］是数据流，笨蛋。
>
> Irrational Analysis 重仓投资于半导体行业。…阅读更多
>
> 10 个月前 · 165 赞 · 11 条评论
>
> <https://irrationalanalysis.substack.com/p/unfinished-draft-its-the-dataflow?utm_source=substack&utm_campaign=post_embed&utm_medium=web&embedding_publication_id=6880266>

## **推理改变了平衡**

这些架构是在训练时代建造的，当时灵活性和总吞吐量占主导。推理改变了优化目标。

一个生产模型可以稳定数月不变，同时被执行数十亿次，这让更多的编译和特化变得值得。但它运行在动态需求之下，并以首 token 时间、每输出 token 时间、尾延迟、每美元 token 数和每瓦 token 数来评判。

自回归解码对每个 token 重复几乎相同的图。计算图高度可预测。流经它的状态则不是。请求在不同时间到达。输出长度未知。批次每次迭代都在变化。KV cache 增长又消失。前缀复用各不相同。MoE 路由取决于当前 token。

> **稳定的计算图 + 动态的状态与需求**

这造成了一种自然的张力。编译器可以特化张量布局、内核流水线、模型划分、通信调度和硬件放置。运行时仍然必须处理请求准入、批次组成、KV 分配、缓存路由、专家不均衡和故障。

业界并没有朝一个方向移动这条边界。它在重画这条边界，而画线的是工作负载。

## **这在 SambaNova 让我们付出了什么**

我在 SambaNova 花了多年时间研究这些问题，在那里我们的编译器把计算、内存和通信路由放置到一张物理织网上。空间布局布线（place-and-route）在静态形状下效果最好。生产推理带来了可变的序列长度、批大小和并行选择。

我们用一组预编译映射库来填补这个缺口。每一个新模型和上下文长度都会成倍增加我们必须生成并验证的组合数量。最终我们围绕动态张量重建，并把更多绑定和调度移到运行时，用静态效率换取一个能够自适应的系统。

这就是这个故事诚实的版本。把一条接缝拉进机器不是免费的，而生产中的动态性可能把它推回去。当时不寻常的做法如今随处可见，从 GPU 内核到机架级系统。

## **接缝移进了 GPU 内部**

GPU 仍然是一台 SIMT 机器。围绕它的性能关键路径，NVIDIA 一直在稳步把数据移动和张量执行变成显式的生产者-消费者流水线。

在 Hopper 上，Tensor Memory Accelerator 异步地在全局内存和共享内存之间移动多维分块；一个线程发起移动，而块的其余部分继续工作，warp 特化为生产者和消费者。Blackwell 扩展了这种分离：第五代 Tensor Core 操作可以由单个线程发起、异步执行，并把累加器存入专用的 Tensor Memory，相邻的 CTA 则在更大的矩阵运算上协作。

越来越少的线程发起异步内存和张量操作，由专用硬件引擎执行它们。编程模型也在跟随。CuTe 和 CUDA Tile 把分块、布局、拷贝、MMA 操作和流水线暴露为显式概念，Tile IR 让编译器选择 warp 特化、TMA 使用、预取深度、寄存器压力和共享内存暂存。有用的问题从「这个线程执行什么」变成了「这个分块如何穿越这台机器」。第 2 篇文章完全讨论这个。

软件正从上层汇聚到同一个答案。TileRT——来自 TileLang DSL 背后的团队——把 LLM 算子分解为分块级任务，并在多块 GPU 之间把计算、I/O 和通信放在一起调度，把解码图编译成一个单一的持久巨型内核（megakernel）。过去在 kernel 启动之间协调的工作，现在在一个长期运行的 GPU 程序内部被调度。它目前针对八卡 B200 系统上的特定前沿模型，并采用了一种分工：由 vLLM 处理 prefill，TileRT 处理对延迟敏感的解码。

这一点值得说得精确，因为它是整个系列的要点。TileRT 不是一颗数据流芯片。它是在 SIMT 基底上的数据流表示，做着空间编译器所做的事：让算子到算子的边显式化，并对照计算来调度移动。算子边界仍然存在；它不再必须是一个 kernel 启动边界。它仍然是一条 S3 边，只是现在从 GPU 内部被控制。

同样的转变更早地到达了网络，比大多数人以为的要早。SHARP 网络内归约在 2022 年随 Hopper 上的第三代 NVSwitch 进入 NVLink 域——all-reduce、reduce-scatter 和 all-gather 的部分在交换机织网内部执行。NVLink 6 对此做了扩展。交换机不再只是转发集合通信流量；它执行部分归约。

然后设计边界延伸到机架和建筑。NVIDIA 的 Vera Rubin DSX 参考架构把计算、网络、存储、电力、冷却、仿真和运维当作一个共同设计的系统，以每瓦 token 数和投产时间为目标指标。

把这一演进叠加起来：

![图 8｜原文配图（文内嵌入帖子的出版物标志）](https://substackcdn.com/image/fetch/$s_!hHWs!,w_56,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fba1efe89-1235-4b7c-8017-ab2c1ecf5526_521x521.png)

![图 9｜原文配图](https://substackcdn.com/image/fetch/$s_!qKrk!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2ff63b2b-1944-453f-b80b-e7c2e55570fb_1168x784.jpeg)

SIMT 仍然是灵活的控制基底，处理不规则的代码、动态行为和长尾运算。数据流机制塑造热路径，那里局部性、重叠和可预测的依赖占主导。这种汇聚是分层进行的，而不是整体取代。

## **计算图如今跨越处理器类型**

一旦生产者-消费者路径变得显式，就没有理由让每个阶段都运行在同一种处理器上。Prefill 看重稠密计算和内存容量。解码注意力反复读取不断增长的 KV cache。MoE 前馈执行看重低延迟的权重访问和快速的专家通信。Agentic 工作负载增加了基于 CPU 的工具、检索、存储和长期存活的上下文。一块同构加速器可以执行所有这些。但它们的物理需求正变得越来越不同。

Google 的第八代 TPU 在产品层面展示了这一点。TPU 8t 面向大规模训练。TPU 8i 面向采样、服务和推理。稠密训练偏爱环形（torus）中规整的邻居通信；MoE 服务和推理则受益于跳数更少的更扁平网络。于是 8i 把片上 SRAM 增加到三倍，达到 384 MB——足以把一个推理模型 KV 工作集的大部分放在硅片上——把 ICI 带宽翻倍到 19.2 Tb/s，用一个专用的 Collectives Acceleration Engine 取代上一代的 SparseCores，并放弃 3D 环形，改用一种名为 Boardfly 的、受 Dragonfly 启发的分层拓扑。四个芯片组成的构建块通过铜互连聚合成组；组之间通过光路交换机连接。在一个 1,024 颗活跃芯片的 pod 中，最大网络直径从十六跳降到七跳。这就是 S5 被拉进编译目标：拓扑是由模型通信图的形状选出来的。

![图 10｜TPU 8t 与 TPU 8i 技术深度解析｜Google Cloud Blog](https://substackcdn.com/image/fetch/$s_!IJjn!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa4a4e2bc-4c2d-4dbb-9608-471aeee9e625_1300x459.png)

最清晰的信号在于 8i 放弃了什么。它的峰值 FP4 吞吐低于 8t，10.1 PFLOPs 对 12.6 PFLOPs，而 HBM 更多，288 GB 对 216 GB。这颗推理芯片用算术换取了内存和集合通信。

NVIDIA 的 Vera Rubin 平台在单个解码循环内把工作拆分到不同的处理器类型上。Rubin GPU 处理 prefill 和解码注意力，那里内存容量和稠密吞吐量很重要。LPX 系统——32 个液冷托盘中分布 256 个 LPU，源自 Groq 的 LPU——处理对延迟敏感的 FFN 和 MoE 专家执行。NVIDIA 称之为注意力-FFN 解耦（attention-FFN disaggregation），并把 GPU 和 LPU 描述为对每个输出 token 共同计算模型的每一层。对于一个四十层的模型，这意味着每个 token 要跨越接缝往返四十次：NVIDIA 在押注，驻留在机架级 SRAM 中的 FFN 权重胜过跨越那条边界八十次的成本。看看能耗表，你就能确切看到用什么东西交换了什么东西。

![图 11｜深入解读 NVIDIA Groq 3 LPX：面向 NVIDIA Vera Rubin 平台的低延迟推理加速器｜NVIDIA 技术博客](https://substackcdn.com/image/fetch/$s_!IQN_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F93dc5727-2873-4b5b-8002-e099e2487607_1972x1560.webp)

有两个细节让这个押注变得清晰可读。Rubin CPX，NVIDIA 自己在 2025 年发布的长上下文推理 GPU，在 LPX 到来后被降低了优先级——这颗自研的、按阶段特化的芯片输给了获得授权的数据流硅片。而在 LPX 机架内部，八芯片全互联集群构成了 Dragonfly 拓扑的本地组。Google 在同一年也独立地为 MoE all-to-all 选择了 Dragonfly。当两个毫无共同点的团队选了同一种拓扑，做选择的是工作负载。

设计单元不再是一块加速器。它是一个 token 穿越多种机器所走的路径。

## **产品边界不断移动**

Etched 的产品反映了同样的运动。它现在是一个「前沿推理集群」，芯片、封装、板卡、冷却、互连、内存层次、软件和制造都针对 prefill 和解码共同设计——低电压推理和集群级 HBM/SRAM 内存系统，作为对功率密度、内存延迟和大模型容量的系统级回答。这些是公司声明，仍需独立验证，但产品的边界才是暴露问题的部分。Etched 卖的不是一块能插进传统机架的芯片。

在更极端的尽头，Taalas 把单个模型变成了定制硅片。它的论点是「模型即计算机」：编译器的输出变成硬连线硬件，通过微调保留一些适应性，每个模型只定制两三层金属层。2026 年 8 月，AMD 同意收购它。

AMD 实际想要什么尚不清楚，而这种模糊恰恰是有趣之处。可能是芯片——硬连线的解码硅片与 Instinct GPU 一起放在 Helios 机架中，成为同一种异构拆分的第三个实例。也可能是流程：一种把训练好的模型在大约两个月内变成流片硅片的设计方法学。第二种解读更具影响，因为那将意味着资产从来就不是硬件。它是编译器，一路延伸贯穿了制造。

无论哪种情况，在八个月内，两种激进的专化形态——计算和通信的编译期调度，以及模型专属硅片——被 GPU 厂商吸收，并瞄准了推理。NVIDIA 拿走了 Groq 的团队、资产和一份授权，而不是整个公司。AMD 直接收购了 Taalas。

## **数据流在哪里停下？**

并非每条接缝都应该被拉进机器。而且怎么拉也至关重要。更紧的耦合改善局部性和可预测性，代价是灵活性。推理让这种权衡变得棘手：序列长度未知，MoE 路由依赖 token，投机解码是随机的，架构不断变化。Cerebras 故意保留了一条 S2 接缝。我们在 SambaNova 放弃了静态效率以在生产中存活。停止条件应该可以从每条边的频率、数据量和可预测性计算出来——这是最后一篇文章的问题，也是这个系列必须有那一篇的原因。

让数据流在 2026 年成为一个有用的系统视角的原因在于，它不再标识某一类加速器。它描述的是 AI 把逻辑依赖转化为物理架构的反复过程。

第一个加速器时代问的是哪颗芯片应该运行这张图。下一个时代问的是这张图应该延伸到机器内部的什么程度。

## **系列文章**

五篇文章，沿着接缝从芯片一路走到数据中心。

**S2 — GPU。** 线程如何不再是工作单元：TMA、warp 特化、Tensor Memory、持久内核，以及分块级编程模型究竟改变了什么。

**S3 — 编程模型。** 为什么 AI 编译器越来越多地在执行之前就放置计算、内存和通信，什么可以静态决定，什么必须保持动态。

**S4 — scale-up（纵向扩展）。** NVLink、ICI、晶圆级织网、网络内计算，以及紧密耦合的加速器如何一起执行同一张图。

**S5 — 系统。** 解耦推理、动态路由、未知长度，以及停止条件：更紧的耦合何时有帮助，系统何时应该刻意保留一条接缝。
