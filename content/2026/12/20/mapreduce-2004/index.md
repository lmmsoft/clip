---
title: "MapReduce：大规模集群上的简化数据处理"
date: 2026-12-20T00:00:00+08:00
draft: false
taxonomies:
  tags: ["分布式系统", "经典论文", "后端工程", "大数据"]
extra:
  source: https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/
  hostname: research.google
  author: Jeffrey Dean、Sanjay Ghemawat
  original_title: "MapReduce: Simplified Data Processing on Large Clusters"
  original_lang: en
---

## 与 AI 研发效能的相关性

**部分相关。** 这篇 2004 年的 OSDI 论文不是讲 AI 辅助研发的，而是讲分布式批处理：如何用 Map 和 Reduce 两个原语，在数千台普通机器上可靠、自动地并行处理 TB 级数据。它与 AI 研发效能的连接点主要有两层：第一，它把并行化、容错、数据分发和负载均衡这些分布式系统的繁琐细节收进一个库，让没有分布式系统经验的程序员也能写大规模数据处理程序——这与今天把复杂基础设施封装给业务开发者的平台工程思路一致；第二，数据并行执行、以重新执行实现容错、拖尾任务（straggler）备份、数据本地性调度等模式，仍是今天数据处理管道、特征工程与模型训练流水线的底层思想，很多分布式机器学习框架的数据并行与聚合过程仍能看到 Map/Shuffle/Reduce 的影子。需要结合当下重新评估的是：论文实现依托 Google 内部 GFS、批处理调度系统与 2004 年的集群硬件（IDE 磁盘、百兆/千兆以太网、单 master 状态常驻内存），中间结果落盘式 shuffle 在今天大多已被内存计算、对象存储与流式/迭代引擎替代；单 master、同步批次式的执行假设也与今天的弹性云原生架构不同。因此更适合把它当作「用受限编程模型换取自动化与容错」的设计范例来读，而不必照搬其实现细节。

**出处：** OSDI 2004（第 6 届操作系统设计与实现研讨会），Jeffrey Dean、Sanjay Ghemawat，2004 年，原文为 PDF，图 1–4，表 1；本文为全文中文翻译，覆盖原文全部章节、脚注与图注；原文为 PDF，无独立封面图，图 N 见原文 PDF 对应页码，图内文字保留英文并附中文说明。

原文链接：[论文页](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) · [原文 PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/4449.pdf)

---

# MapReduce：大规模集群上的简化数据处理

**Jeffrey Dean、Sanjay Ghemawat**
jeff@google.com, sanjay@google.com
Google, Inc.

## 摘要

MapReduce 是一个编程模型，以及与之配套的、用于处理和生成大规模数据集的实现。用户指定一个 map 函数，它处理一个键/值对以生成一组中间键/值对；再指定一个 reduce 函数，它合并所有与同一个中间键关联的中间值。如本文所示，现实世界中的许多任务都可以用这个模型来表达。

用这种函数式风格编写的程序会被自动并行化，并在一大群普通商用机器组成的集群上执行。运行时系统负责处理输入数据分区、在一组机器上调度程序执行、处理机器故障，以及管理所需的机器间通信等细节。这使得没有任何并行和分布式系统经验的程序员也能轻松利用大规模分布式系统的资源。

我们的 MapReduce 实现运行在一大群普通商用机器组成的集群上，并具有高度可扩展性：一次典型的 MapReduce 计算可以在数千台机器上处理数 TB 的数据。程序员发现这个系统易于使用：目前已经实现了数百个 MapReduce 程序，每天在 Google 的集群上执行的 MapReduce 作业超过一千个。

## 1 引言

在过去的五年里，作者以及 Google 的许多其他同事实现了数百个专用计算程序，用来处理大量的原始数据（例如抓取的文档、Web 请求日志等），以计算出各种派生数据（例如倒排索引、Web 文档图结构的各种表示、按主机统计的抓取页面数量摘要、某一天内最常见的查询集合等）。这些计算在概念上大多很直接。然而，输入数据通常非常大，计算必须分布到数百或数千台机器上才能在合理的时间内完成。如何并行化计算、如何分发数据以及如何处理故障，这些问题交织在一起，使原本简单的计算被大量处理这些问题的复杂代码所掩盖。

针对这种复杂性，我们设计了一个新的抽象：它让我们能够表达原本要执行的简单计算，同时把并行化、容错、数据分发和负载均衡的繁杂细节隐藏在库里。我们的抽象受到 Lisp 以及许多其他函数式语言中的 map 和 reduce 原语的启发。我们意识到，大多数计算都是对输入中的每个逻辑「记录」应用一个 map 操作，计算出一组中间键/值对，然后对共享同一键的所有值应用一个 reduce 操作，从而以恰当的方式合并派生数据。采用由用户指定 map 和 reduce 操作的函数式模型，使我们能够轻松地并行化大型计算，并以重新执行（re-execution）作为容错的主要机制。

本工作的主要贡献是一个简单而强大的接口，它支持大规模计算的自动并行化和分发；同时提供了该接口的一个实现，能在大型普通商用 PC 集群上取得高性能。

第 2 节描述基本的编程模型并给出若干示例。第 3 节描述针对我们的集群计算环境量身定制的 MapReduce 接口实现。第 4 节描述我们发现有用的若干编程模型改进。第 5 节给出我们的实现在多种任务上的性能测量。第 6 节探讨 MapReduce 在 Google 内部的使用，包括我们以它为基础重写生产环境索引系统的经验。第 7 节讨论相关工作和未来工作。

## 2 编程模型

该计算接受一组输入键/值对，并产生一组输出键/值对。MapReduce 库的使用者用两个函数来表达计算：Map 和 Reduce。

Map 由用户编写，它接受一个输入对，并产生一组中间键/值对。MapReduce 库把所有与同一个中间键 I 关联的中间值组合在一起，并传给 Reduce 函数。

Reduce 函数也由用户编写，它接受一个中间键 I 以及该键对应的一组值。它把这些值合并成一个可能更小的值集合。通常每次 Reduce 调用只产生零个或一个输出值。中间值通过迭代器提供给用户的 reduce 函数。这使我们能够处理大到无法放入内存的值列表。

### 2.1 示例

考虑这样一个问题：统计一大组文档中每个词出现的次数。用户会编写类似下面伪代码的代码：

```
map(String key, String value):
  // key：文档名
  // value：文档内容
  for each word w in value:
    EmitIntermediate(w, "1");

reduce(String key, Iterator values):
  // key：一个单词
  // values：计数列表
  int result = 0;
  for each v in values:
    result += ParseInt(v);
  Emit(AsString(result));
```

map 函数发出每个词以及与之关联的出现次数（在这个简单例子中只是 '1'）。reduce 函数把某个特定词发出的所有计数相加。

此外，用户还要编写代码，将一个 mapreduce 规范（specification）对象填写好，包括输入和输出文件的名称，以及可选的调优参数。然后用户调用 MapReduce 函数，把该规范对象传给它。用户的代码与 MapReduce 库（用 C++ 实现）链接在一起。附录 A 给出了这个例子的完整程序文本。

### 2.2 类型

尽管前面的伪代码是用字符串输入和输出写的，但从概念上说，用户提供的 map 和 reduce 函数有对应的类型：

```
map      (k1,v1)             → list(k2,v2)
reduce   (k2,list(v2))       → list(v2)
```

也就是说，输入键和值来自与输出键和值不同的域。此外，中间键和值来自与输出键和值相同的域。

我们的 C++ 实现向用户定义的函数传入和传出字符串，而把字符串和相应类型之间的转换留给用户代码。

### 2.3 更多示例

下面是一些有趣程序的简单例子，它们可以轻松地表达为 MapReduce 计算。

**分布式 Grep（Distributed Grep）：** 如果一行匹配给定的模式，map 函数就发出这一行。reduce 函数是恒等函数，只是把提供的中间数据复制到输出。

**URL 访问频率统计（Count of URL Access Frequency）：** map 函数处理 Web 页面请求日志，输出 ⟨URL, 1⟩。reduce 函数把同一个 URL 的所有值相加，并发出一个 ⟨URL, 总计数⟩ 对。

**反向 Web 链接图（Reverse Web-Link Graph）：** 对于一个名为 source 的页面中发现的每个指向目标 URL 的链接，map 函数输出 ⟨target, source⟩ 对。reduce 函数把与给定目标 URL 关联的所有 source URL 列表拼接起来，并发出这个对：⟨target, list(source)⟩。

**每主机词项向量（Term-Vector per Host）：** 词项向量把文档或一组文档中最重要的词概括为一组 ⟨word, frequency⟩ 对。对每个输入文档，map 函数发出一个 ⟨hostname, term vector⟩ 对（其中 hostname 是从文档 URL 中提取的）。reduce 函数接收某个给定主机的所有按文档计算出的词项向量。它把这些词项向量相加，丢弃不频繁的词项，然后发出最终的 ⟨hostname, term vector⟩ 对。

> **图 1｜执行概览**（见原文 PDF 第 3 页）
>
> 图内文字（保留英文）：`User Program`（用户程序）、`Master`（主节点）、`worker`（工作节点）、`(1) fork`（(1) 派生）、`(2) assign map` / `(2) assign reduce`（(2) 分配 map / 分配 reduce）、`Input files`（输入文件）、`split 0`–`split 4`（输入分片 0–4）、`Map phase`（Map 阶段）、`Intermediate files (on local disks)`（中间文件，位于本地磁盘）、`(3) read`（(3) 读取）、`(4) local write`（(4) 本地写入）、`(5) remote read`（(5) 远程读取）、`Reduce phase`（Reduce 阶段）、`(6) write`（(6) 写入）、`output file 0` / `output file 1`（输出文件 0/1）、`Output files`（输出文件）。图中编号与第 3.1 节执行步骤的编号对应。

**倒排索引（Inverted Index）：** map 函数解析每个文档，并发出一系列 ⟨word, document ID⟩ 对。reduce 函数接受某个给定词的所有对，对相应的文档 ID 排序，并发出 ⟨word, list(document ID)⟩ 对。所有输出对的集合构成一个简单的倒排索引。很容易扩展这个计算以记录词的位置。

**分布式排序（Distributed Sort）：** map 函数从每条记录中提取键，并发出一个 ⟨key, record⟩ 对。reduce 函数把所有对原样发出。这个计算依赖于第 4.1 节描述的分区设施以及第 4.2 节描述的顺序性质。

## 3 实现

MapReduce 接口可以有许多不同的实现。正确的选择取决于环境。例如，一种实现可能适合小型共享内存机器，另一种适合大型 NUMA 多处理器，还有一种适合规模更大的联网机器集合。

本节描述一种面向 Google 广泛使用的计算环境的实现：通过交换式以太网连接的大群普通商用 PC 组成的集群 [4]。在我们的环境中：

(1) 机器通常是运行 Linux 的双处理器 x86 处理器，每台机器有 2–4 GB 内存。

(2) 使用普通商用网络硬件——机器级别的带宽通常是 100 兆比特/秒或 1 吉比特/秒，但总体对分带宽的平均值要低得多。

(3) 一个集群由数百或数千台机器组成，因此机器故障很常见。

(4) 存储由直接连接到各台机器的廉价 IDE 磁盘提供。内部开发的分布式文件系统 [8] 用于管理这些磁盘上存储的数据。该文件系统利用复制在不可靠的硬件之上提供可用性和可靠性。

(5) 用户把作业提交给调度系统。每个作业由一组任务组成，调度器将其映射到集群内一组可用的机器上。

### 3.1 执行概览

Map 调用通过自动将输入数据划分为 M 个分片，分布到多台机器上执行。这些输入分片可以由不同的机器并行处理。Reduce 调用通过分区函数（例如 hash(key) mod R）把中间键空间划分为 R 块来分布。分区数（R）和分区函数由用户指定。

图 1 展示了我们实现中一次 MapReduce 操作的总体流程。当用户程序调用 MapReduce 函数时，会发生以下一系列动作（图 1 中的编号标签与下面列表中的编号对应）：

1. 用户程序中的 MapReduce 库首先把输入文件切分成 M 块，每块通常为 16 兆字节到 64 兆字节（MB，可由用户通过可选参数控制）。然后它在集群的一组机器上启动许多份程序副本。
2. 其中一份程序副本是特殊的——master。其余是 worker，由 master 分配工作。有 M 个 map 任务和 R 个 reduce 任务要分配。master 挑选空闲的 worker，给每个 worker 分配一个 map 任务或 reduce 任务。
3. 被分配 map 任务的 worker 读取对应输入分片的内容。它从输入数据中解析出键/值对，并把每个对传给用户定义的 Map 函数。Map 函数产生的中间键/值对缓冲在内存中。
4. 缓冲的对会周期性地写入本地磁盘，由分区函数划分为 R 个区域。这些缓冲对在本地磁盘上的位置会回传给 master，由 master 负责把这些位置转发给 reduce worker。
5. 当 reduce worker 从 master 收到关于这些位置的通知时，它使用远程过程调用从 map worker 的本地磁盘读取缓冲数据。reduce worker 读完所有中间数据后，按中间键对它排序，使同一个键的所有出现都分组在一起。需要排序是因为通常有许多不同的键映射到同一个 reduce 任务。如果中间数据量太大而无法放入内存，就使用外部排序。
6. reduce worker 遍历已排序的中间数据，对于遇到的每个唯一中间键，把该键及对应的中间值集合传给用户的 Reduce 函数。Reduce 函数的输出被追加到这个 reduce 分区的最终输出文件。
7. 当所有 map 任务和 reduce 任务都完成后，master 唤醒用户程序。此时，用户程序中的 MapReduce 调用返回给用户代码。

成功完成后，mapreduce 执行的输出可在 R 个输出文件中获得（每个 reduce 任务一个，文件名由用户指定）。通常用户不需要把这 R 个输出文件合并成一个文件——他们常常把这些文件作为输入传给另一次 MapReduce 调用，或者在另一个能够处理被划分为多个文件的输入的分布式应用中使用它们。

### 3.2 Master 数据结构

master 维护若干数据结构。对于每个 map 任务和 reduce 任务，它存储其状态（idle、in-progress 或 completed），以及执行该任务的 worker 机器的标识（针对非 idle 任务）。

master 是把中间文件区域位置从 map 任务传播到 reduce 任务的通道。因此，对于每个已完成的 map 任务，master 存储该 map 任务产生的 R 个中间文件区域的位置和大小。这些位置和大小信息的更新会在 map 任务完成时收到。这些信息会逐步推送给有进行中 reduce 任务的 worker。

### 3.3 容错

由于 MapReduce 库旨在使用数百或数千台机器处理非常大量的数据，该库必须优雅地容忍机器故障。

**Worker 故障**

master 会周期性地 ping 每个 worker。如果在某段时间内没有收到某个 worker 的响应，master 就把该 worker 标记为失败。该 worker 已完成的所有 map 任务都被重置回初始的 idle 状态，从而可以重新调度到其他 worker 上。同样，失败 worker 上任何进行中的 map 任务或 reduce 任务也会被重置为 idle，并可以重新调度。

已完成的 map 任务在故障时会被重新执行，因为它们的输出存储在失败机器的本地磁盘上，因而无法访问。已完成的 reduce 任务不需要重新执行，因为它们的输出存储在全局文件系统中。

当一个 map 任务先由 worker A 执行、后来因为 A 失败而由 worker B 执行时，所有正在执行 reduce 任务的 worker 都会收到重新执行的通知。任何尚未从 worker A 读取数据的 reduce 任务将从 worker B 读取数据。

MapReduce 对大规模 worker 故障具有恢复能力。例如，在一次 MapReduce 操作期间，一个运行中集群上的网络维护导致每次 80 台机器一组、持续数分钟无法访问。MapReduce master 只是重新执行了这些无法访问的 worker 机器所做的工作，继续向前推进，最终完成了这次 MapReduce 操作。

**Master 故障**

让 master 定期写出上述 master 数据结构的检查点很容易。如果 master 任务死亡，可以从最后一次检查点的状态启动一个新的副本。不过，鉴于只有一个 master，它发生故障的可能性不大；因此我们当前的实现在 master 失败时中止这次 MapReduce 计算。客户端可以检查这种情况，并在需要时重试 MapReduce 操作。

**存在故障时的语义**

当用户提供的 map 和 reduce 算子是其输入值的确定性函数时，我们的分布式实现产生的输出与非故障顺序执行整个程序所产生的输出相同。

我们依靠 map 和 reduce 任务输出的原子提交来实现这一性质。每个进行中的任务把输出写入私有的临时文件。一个 reduce 任务产生一个这样的文件，一个 map 任务产生 R 个这样的文件（每个 reduce 任务一个）。当 map 任务完成时，worker 向 master 发送一条消息，消息中包含这 R 个临时文件的名称。如果 master 收到一个已完成 map 任务的完成消息，它会忽略该消息。否则，它把 R 个文件的名称记录在 master 数据结构中。

当 reduce 任务完成时，reduce worker 以原子方式把它的临时输出文件重命名为最终输出文件。如果同一个 reduce 任务在多台机器上执行，会对同一个最终输出文件执行多次重命名调用。我们依靠底层文件系统提供的原子重命名操作，保证最终文件系统状态只包含该 reduce 任务某一次执行产生的数据。

我们的 map 和 reduce 算子绝大多数是确定性的，在这种情况下我们的语义等价于顺序执行，这一点使程序员非常容易推理程序的行为。当 map 和/或 reduce 算子是非确定性的，我们提供较弱但仍然合理的语义。在存在非确定性算子的情况下，某个特定 reduce 任务 R1 的输出等价于非确定性程序的一次顺序执行所产生的 R1 的输出。但是，另一个 reduce 任务 R2 的输出可能对应非确定性程序的另一次顺序执行所产生的 R2 的输出。

考虑 map 任务 M 与 reduce 任务 R1 和 R2。令 e(Ri) 为提交生效的 Ri 的执行（恰好有一次这样的执行）。较弱语义的产生是因为 e(R1) 可能读取了 M 某一次执行产生的输出，而 e(R2) 可能读取了 M 另一次执行产生的输出。

### 3.4 局部性

网络带宽在我们的计算环境中是相对稀缺的资源。我们通过利用以下事实来节省网络带宽：输入数据（由 GFS [8] 管理）存储在我们集群中各台机器的本地磁盘上。GFS 把每个文件划分为 64 MB 的块，并在不同机器上存储每个块的多个副本（通常 3 个副本）。MapReduce master 会考虑输入文件的位置信息，尝试把 map 任务调度到包含对应输入数据副本的机器上。如果做不到，就尝试把 map 任务调度到靠近该任务输入数据副本的位置（例如，与存放数据的机器位于同一网络交换机上的 worker 机器）。当在集群中相当大比例的 worker 上运行大型 MapReduce 操作时，大多数输入数据都是本地读取的，不消耗网络带宽。

### 3.5 任务粒度

如上所述，我们把 map 阶段细分为 M 块，把 reduce 阶段细分为 R 块。理想情况下，M 和 R 应远大于 worker 机器的数量。让每个 worker 执行许多不同的任务可以改善动态负载均衡，并在 worker 失败时加快恢复：它已完成的许多 map 任务可以分散到所有其他 worker 机器上。

在我们的实现中，M 和 R 能有多大存在实际限制，因为 master 必须做出 O(M + R) 次调度决策，并如上所述在内存中保存 O(M × R) 状态。（不过内存使用的常数因子很小：O(M × R) 那部分状态对每个 map 任务/reduce 任务对大约只占一个字节数据。）

此外，R 常常受到用户的限制，因为每个 reduce 任务的输出最终会进入单独的输出文件。在实践中，我们倾向于选择让每个单独任务处理大约 16 MB 到 64 MB 输入数据的 M（这样上述局部性优化最有效），并让 R 是我们预期使用的 worker 机器数量的一个小倍数。我们经常使用 M = 200,000、R = 5,000、2,000 台 worker 机器来执行 MapReduce 计算。

### 3.6 备份任务

延长 MapReduce 操作总耗时的常见原因之一是「拖后腿者（straggler）」：一台机器完成计算中最后几个 map 或 reduce 任务之一的时间异常长。拖后腿者可以由各种各样的原因引起。例如，一台磁盘有问题的机器可能频繁遭遇可纠正错误，使其读取性能从 30 MB/s 降到 1 MB/s。集群调度系统可能在该机器上调度了其他任务，导致它由于争用 CPU、内存、本地磁盘或网络带宽而更慢地执行 MapReduce 代码。我们最近遇到的一个问题是机器初始化代码中的 bug，它导致处理器缓存被禁用：受影响机器上的计算速度慢了超过一百倍。

我们有一个通用机制来缓解拖后腿者问题。当一次 MapReduce 操作接近完成时，master 为剩余进行中的任务调度备份执行。主执行或备份执行任一完成时，该任务就被标记为已完成。我们对这个机制进行了调优，使该操作所使用的计算资源通常增加不超过几个百分点。

我们发现这显著缩短了大型 MapReduce 操作的完成时间。例如，第 5.3 节描述的排序程序在禁用备份任务机制时，完成时间延长 44%。

## 4 改进

尽管仅仅编写 Map 和 Reduce 函数所提供的基本功能对大多数需求已经足够，我们发现有一些扩展很有用。本节描述这些扩展。

### 4.1 分区函数

MapReduce 的用户指定他们想要的 reduce 任务/输出文件数量（R）。数据通过作用于中间键的分区函数在这些任务之间分区。库提供了一个默认分区函数，使用哈希（例如 "hash(key) mod R"）。这通常会产生相当均衡的分区。不过，在某些情况下，用键的某种其他函数来划分数据很有用。例如，有时输出键是 URL，我们希望单个主机的所有条目都进入同一个输出文件。为支持这类情况，MapReduce 库的用户可以提供特殊的分区函数。例如，使用 "hash(Hostname(urlkey)) mod R" 作为分区函数会使来自同一主机的所有 URL 进入同一个输出文件。

### 4.2 顺序保证

我们保证在给定分区内，中间键/值对按键的递增顺序处理。这一顺序保证使得为每个分区生成排序的输出文件很容易，这在输出文件格式需要支持按键高效随机访问查找、或者用户发现数据有序比较方便时很有用。

### 4.3 Combiner 函数

在某些情况下，每个 map 任务产生的中间键存在大量重复，并且用户指定的 Reduce 函数满足交换律和结合律。第 2.1 节的词频统计例子就是一个好例子。由于词频往往服从 Zipf 分布，每个 map 任务会产生数百或数千条形如 <the, 1> 的记录。所有这些计数都将通过网络发送到单个 reduce 任务，然后由 Reduce 函数相加得到一个数字。我们允许用户指定一个可选的 Combiner 函数，在数据通过网络发送之前对其做部分合并。

Combiner 函数在每个执行 map 任务的机器上运行。通常使用与 reduce 函数相同的代码来实现 combiner。reduce 函数与 combiner 函数的唯一区别在于 MapReduce 库如何处理函数的输出。reduce 函数的输出写入最终输出文件。combiner 函数的输出写入将发送给 reduce 任务的中间文件。

部分合并显著加快了某些类别的 MapReduce 操作。附录 A 包含一个使用 combiner 的例子。

### 4.4 输入和输出类型

MapReduce 库支持以几种不同格式读取输入数据。例如，"text" 模式输入把每一行视为一个键/值对：键是文件中的偏移量，值是行的内容。另一个常见的受支持格式存储按键排序的键/值对序列。每种输入类型实现都知道如何把自身切分成有意义的范围，以便作为单独的 map 任务处理（例如 text 模式的范围切分确保范围切分只发生在行边界处）。用户可以通过提供简单 reader 接口的实现来添加对新输入类型的支持，不过大多数用户只使用少数几种预定义输入类型之一。

reader 不一定需要提供从文件读取的数据。例如，很容易定义一个从数据库或内存映射数据结构读取记录的 reader。

类似地，我们支持一组用于以不同格式产生数据的输出类型，并且用户代码很容易添加对新输出类型的支持。

### 4.5 副作用

在某些情况下，MapReduce 的用户发现从 map 和/或 reduce 算子产生辅助文件作为额外输出很方便。我们依赖应用编写者使这类副作用原子且幂等。通常应用写入临时文件，并在文件完全生成后以原子方式重命名该文件。

我们不支持对单个任务产生的多个输出文件进行原子的两阶段提交。因此，产生多个具有跨文件一致性要求的输出文件的任务应当是确定性的。这一限制在实践中从来不是问题。

### 4.6 跳过坏记录

有时用户代码中的 bug 会导致 Map 或 Reduce 函数在某些记录上确定性地崩溃。这类 bug 会使 MapReduce 操作无法完成。通常的处理方式是修复 bug，但有时这不可行；也许 bug 出在源码不可用的第三方库中。另外，有时忽略少量记录是可以接受的，例如在对大型数据集做统计分析时。我们提供一种可选的执行模式，MapReduce 库检测哪些记录导致确定性崩溃，并跳过这些记录以继续向前推进。

每个 worker 进程安装一个信号处理器，捕获段错误（segmentation violation）和总线错误（bus error）。在调用用户 Map 或 Reduce 操作之前，MapReduce 库把参数的序列号存入一个全局变量。如果用户代码产生信号，信号处理器会发送一个包含该序列号的「最后喘息（last gasp）」UDP 包给 MapReduce master。当 master 已经看到某个特定记录失败超过一次时，它会在发出对应 Map 或 Reduce 任务的下一次重新执行时指出该记录应被跳过。

### 4.7 本地执行

调试 Map 或 Reduce 函数中的问题可能很棘手，因为实际计算发生在分布式系统中，通常分布在数千台机器上，工作分配决策由 master 动态做出。为了便于调试、性能分析和中小规模测试，我们开发了 MapReduce 库的另一种实现，它在本地机器上顺序执行一次 MapReduce 操作的所有工作。为用户提供控制手段，使计算可以限制到特定的 map 任务。用户使用一个特殊标志调用他们的程序，然后就可以轻松使用任何他们认为有用的调试或测试工具（例如 gdb）。

### 4.8 状态信息

master 运行一个内部 HTTP 服务器，导出一组供人查看的状态页面。状态页面显示计算的进度，例如已完成多少任务、多少任务正在进行、输入字节数、中间数据字节数、输出字节数、处理速率等。页面还包含指向每个任务生成的标准错误和标准输出文件的链接。用户可以使用这些数据来预测计算需要多长时间，以及是否应该为计算添加更多资源。这些页面也可以用来弄清计算何时比预期慢得多。

此外，顶层状态页面显示哪些 worker 已失败，以及它们失败时正在处理哪些 map 和 reduce 任务。在尝试诊断用户代码中的 bug 时，这些信息很有用。

### 4.9 计数器

MapReduce 库提供一种计数器工具，用于统计各种事件的发生次数。例如，用户代码可能想统计处理的单词总数或索引的德语文档数等。

要使用该工具，用户代码创建一个有名称的计数器对象，然后在 Map 和/或 Reduce 函数中适当地递增计数器。例如：

```
Counter* uppercase;
uppercase = GetCounter("uppercase");

map(String name, String contents):
  for each word w in contents:
    if (IsCapitalized(w)):
      uppercase->Increment();
    EmitIntermediate(w, "1");
```

来自各台 worker 机器的计数器值会周期性地传播给 master（搭在 ping 响应上捎带传输）。master 汇总成功的 map 和 reduce 任务的计数器值，并在 MapReduce 操作完成时返回给用户代码。当前计数器值也显示在 master 状态页面上，以便人工观察实时计算的进度。汇总计数器值时，master 会消除同一个 map 或 reduce 任务重复执行的影响，以避免重复计数。（重复执行可能来自我们使用的备份任务以及因故障而重新执行的任务。）

某些计数器值由 MapReduce 库自动维护，例如处理的输入键/值对数量和产生的输出键/值对数量。

用户发现计数器工具对于检查 MapReduce 操作的行为是否正常很有用。例如，在某些 MapReduce 操作中，用户代码可能想确保产生的输出对数恰好等于处理的输入对数，或者已处理的德语文档所占比例在已处理文档总数的某个可容忍范围内。

## 5 性能

在本节中，我们在一大群机器组成的集群上，对 MapReduce 在两个计算任务上的性能进行测量。一个计算在约 1 TB 数据中搜索某个特定模式。另一个计算对约 1 TB 数据进行排序。

这两个程序代表了 MapReduce 用户所编写真实程序中的很大一部分——一类程序把数据从一种表示形式打乱转换为另一种表示形式，另一类程序从大型数据集中提取少量感兴趣的数据。

### 5.1 集群配置

所有程序都在一个由大约 1800 台机器组成的集群上执行。每台机器有两颗 2 GHz 的 Intel Xeon 处理器（启用了超线程）、4 GB 内存、两块 160 GB IDE 磁盘，以及一条千兆以太网链路。机器组织为两层树形交换网络，根节点可用的总带宽约为 100–200 Gbps。所有机器位于同一个托管设施内，因此任意两台机器之间的往返时间小于 1 毫秒。

在 4 GB 内存中，大约有 1–1.5 GB 被集群上运行的其他任务占用。程序是在一个周末下午执行的，此时 CPU、磁盘和网络大多处于空闲状态。

> **图 2｜数据传输速率随时间的变化**（见原文 PDF 第 8 页）
>
> 图内文字（保留英文）：X 轴为 `Seconds`（秒，刻度 20、40、60、80、100），Y 轴为 `Input (MB/s)`（输入速率，单位 MB/s，刻度 0、10000、20000、30000）。曲线表示随越来越多机器被分配，输入扫描速率逐步攀升并在约 80 秒时降至零。

### 5.2 Grep

grep 程序扫描 10^10 条 100 字节的记录，搜索一个相对罕见的三字符模式（该模式出现在 92,337 条记录中）。输入被切分成大约 64 MB 一块（M = 15000），全部输出放入一个文件（R = 1）。

图 2 展示了计算随时间的进展。Y 轴显示扫描输入数据的速率。随着更多机器被分配给这次 MapReduce 计算，速率逐渐上升，在分配了 1764 个 worker 时达到峰值，超过 30 GB/s。随着 map 任务完成，速率开始下降，并在计算开始约 80 秒时降到零。整个计算从开始到结束大约耗时 150 秒。这其中包括约一分钟的启动开销。该开销来自把程序传播到所有 worker 机器，以及与 GFS 交互以打开那 1000 个输入文件和获取局部性优化所需信息所带来的延迟。

### 5.3 排序

排序程序对 10^10 条 100 字节的记录（约 1 TB 数据）进行排序。该程序仿照 TeraSort 基准测试 [10] 建模。

排序程序由不到 50 行用户代码组成。一个三行的 Map 函数从文本行中提取一个 10 字节的排序键，并把该键和原始文本行作为中间键/值对发出。我们使用一个内置的 Identity 函数作为 Reduce 算子。该函数把中间键/值对原样作为输出键/值对传递。最终的排序输出写入一组 2 路复制的 GFS 文件（即程序作为输出写出 2 TB 数据）。

与之前一样，输入数据被切分成 64 MB 一块（M = 15000）。我们把排序输出划分到 4000 个文件（R = 4000）。分区函数使用键的起始字节把键划分到 R 块之一。我们用于该基准测试的分区函数内置了键分布的知识。在一般的排序程序中，我们会增加一遍预处理 MapReduce 操作，收集键的样本，并利用采样键的分布来计算最终排序轮的切分点。

图 3 (a) 展示了排序程序一次正常执行的进展。左上图显示读取输入的速率。速率在约 13 GB/s 处达到峰值，并相当快地降下去，因为所有 map 任务在 200 秒过去之前就全部完成了。注意输入速率低于 grep。这是因为排序的 map 任务花费大约一半的时间和 I/O 带宽把中间输出写入其本地磁盘。grep 对应的中间输出大小可以忽略不计。

左中图显示数据通过网络从 map 任务发送到 reduce 任务的速率。打乱（shuffling）在第一个 map 任务完成时就开始了。图中的第一个峰对应第一批约 1700 个 reduce 任务（整个 MapReduce 被分配了约 1700 台机器，每台机器一次最多执行一个 reduce 任务）。计算进行大约 300 秒时，第一批中有些 reduce 任务完成，我们开始为剩余的 reduce 任务打乱数据。所有打乱在计算进行约 600 秒时完成。

左下图显示 reduce 任务把排序后的数据写入最终输出文件的速率。第一段打乱期结束到写入期开始之间有一段延迟，因为机器忙于对中间数据排序。写入以大约 2–4 GB/s 的速率持续了一段时间。所有写入在计算进行约 850 秒时完成。

包括启动开销在内，整个计算耗时 891 秒。这与目前 TeraSort 基准测试报告的最佳结果 1057 秒 [18] 相近。

有几点值得注意：输入速率高于打乱速率和输出速率，这是因为我们的局部性优化——大部分数据从本地磁盘读取，绕过了我们带宽相对受限的网络。打乱速率高于输出速率，是因为输出阶段写出排序数据的两个副本（出于可靠性和可用性的考虑，我们对输出做两份复制）。我们写出两份副本，是因为这是底层文件系统提供的可靠性和可用性机制。如果底层文件系统使用纠删码 [14] 而不是复制，写入数据所需的网络带宽将会降低。

> **图 3｜排序程序不同执行方式下的数据传输速率随时间的变化**（见原文 PDF 第 9 页）
>
> 图内文字（保留英文）：三个子图 (a) `Normal execution`（正常执行）、(b) `No backup tasks`（禁用备份任务）、(c) `200 tasks killed`（终止 200 个任务）。每个子图包含上下排列的三张图：`Input (MB/s)`（输入速率）、`Shuffle (MB/s)`（打乱速率）、`Output (MB/s)`（输出速率）；X 轴为 `Seconds`（秒，刻度 500、1000），Y 轴刻度为 0、5000、10000、15000、20000，并标有 `Done`（完成）标记。

### 5.4 备份任务的效果

在图 3 (b) 中，我们展示了禁用备份任务时排序程序的一次执行。执行流程与图 3 (a) 所示的类似，只是存在一条非常长的拖尾，期间几乎没有写入活动发生。在 960 秒后，除 5 个 reduce 任务外的所有 reduce 任务都完成了。然而这最后几个拖后腿者直到 300 秒后才完成。整个计算耗时 1283 秒，实际耗时增加了 44%。

### 5.5 机器故障

在图 3 (c) 中，我们展示了排序程序的一次执行：在计算开始几分钟后，我们故意终止了 1746 个 worker 进程中的 200 个。底层集群调度器立即在这些机器上重启了新的 worker 进程（因为只有进程被终止，机器本身仍在正常工作）。

worker 的死亡表现为负的输入速率，因为此前已完成的部分 map 工作消失了（由于对应的 map worker 被终止），需要重做。这些 map 工作的重新执行相对较快。包括启动开销在内，整个计算在 933 秒内完成（仅比正常执行时间增加 5%）。

## 6 经验

我们在 2003 年 2 月编写了 MapReduce 库的第一个版本，并在 2003 年 8 月对它做了重大增强，包括局部性优化、跨 worker 机器的任务执行动态负载均衡等。从那时起，我们欣喜地看到 MapReduce 库对于我们所要解决的问题具有如此广泛的适用性。它已在 Google 内部被用于多种领域，包括：

- 大规模机器学习问题，
- 面向 Google News 和 Froogle 产品的聚类问题，
- 提取用于生成热门查询报告（例如 Google Zeitgeist）的数据，
- 为新实验和新产品提取网页属性（例如从大型网页语料中提取地理位置用于本地化搜索），以及
- 大规模图计算。

> **图 4｜MapReduce 实例数量随时间的变化**（见原文 PDF 第 10 页）
>
> 图内文字（保留英文）：X 轴为时间刻度 `2003/03`、`2003/06`、`2003/09`、`2003/12`、`2004/03`、`2004/06`、`2004/09`；Y 轴为 `Number of instances in source tree`（源码树中的实例数量，刻度 0、200、400、600、800、1000）。曲线从 2003 年初的 0 增长到 2004 年 9 月下旬的近 900 个独立实例。

图 4 展示了随时间推移，提交到我们主要源码管理系统中的独立 MapReduce 程序数量显著增长，从 2003 年初的 0 个增长到 2004 年 9 月下旬的近 900 个独立实例。MapReduce 之所以如此成功，是因为它使编写一个简单程序并在半小时内高效运行在 1000 台机器上成为可能，极大地加快了开发和原型设计周期。此外，它让没有分布式和/或并行系统经验的程序员也能轻松利用大量资源。

在每个作业结束时，MapReduce 库会记录该作业所用计算资源的统计信息。在表 1 中，我们给出了 2004 年 8 月在 Google 运行的一部分 MapReduce 作业的统计数据。

| 指标 | 数值 |
| --- | --- |
| 作业数量（Number of jobs） | 29,423 |
| 平均作业完成时间（Average job completion time） | 634 秒 |
| 使用的机器天数（Machine days used） | 79,186 天 |
| 读取的输入数据（Input data read） | 3,288 TB |
| 产生的中间数据（Intermediate data produced） | 758 TB |
| 写出的输出数据（Output data written） | 193 TB |
| 每个作业平均 worker 机器数（Average worker machines per job） | 157 |
| 每个作业平均 worker 死亡数（Average worker deaths per job） | 1.2 |
| 每个作业平均 map 任务数（Average map tasks per job） | 3,351 |
| 每个作业平均 reduce 任务数（Average reduce tasks per job） | 55 |
| 不同的 map 实现数（Unique map implementations） | 395 |
| 不同的 reduce 实现数（Unique reduce implementations） | 269 |
| 不同的 map/reduce 组合数（Unique map/reduce combinations） | 426 |

**表 1：2004 年 8 月运行的 MapReduce 作业**

### 6.1 大规模索引

迄今为止，我们对 MapReduce 最重要的一次使用，是完整重写了生产索引系统，该系统负责生成 Google Web 搜索服务所用的数据结构。索引系统以爬虫系统检索到的大量文档为输入，这些文档存储为一组 GFS 文件。这些文档的原始内容超过 20 TB。索引过程以 5 到 10 个 MapReduce 操作组成的序列运行。使用 MapReduce（而不是旧版索引系统中的临时分布式处理步骤）带来了若干好处：

- 索引代码更简单、更小、更容易理解，因为处理容错、分布和并行化的代码隐藏在了 MapReduce 库中。例如，计算中某一个阶段的代码规模在使用 MapReduce 表达后，从大约 3800 行 C++ 代码降到大约 700 行。
- MapReduce 库的性能足够好，我们可以把概念上无关的计算保持相互独立，而不是为了避免对数据进行额外遍历而把它们混在一起。这使得索引过程容易修改。例如，旧索引系统中需要几个月才能完成的一处修改，在新系统中只用了几天就实现了。
- 索引过程变得更容易运维，因为机器故障、慢机器和网络抖动引起的大多数问题都由 MapReduce 库自动处理，无需操作人员干预。此外，通过向索引集群添加新机器来提高索引过程的性能也很容易。

## 7 相关工作

许多系统提供了受限的编程模型，并利用这些限制来自动并行化计算。例如，使用并行前缀计算，可以在 N 个处理器上以 log N 时间计算 N 元素数组所有前缀上的结合函数 [6, 9, 13]。基于我们在大型真实世界计算中的经验，MapReduce 可以看作其中一些模型的简化和提炼。更重要的是，我们提供了一个可扩展到数千个处理器的容错实现。相比之下，大多数并行处理系统只在较小规模上实现，并把处理机器故障的细节留给程序员。

批量同步编程（Bulk Synchronous Programming）[17] 和一些 MPI 原语 [11] 提供了更高层次的抽象，使程序员更容易编写并行程序。这些系统与 MapReduce 的一个关键区别在于：MapReduce 利用受限的编程模型来自动并行化用户程序，并提供透明的容错。

我们的局部性优化从主动磁盘（active disks）[12, 15] 等技术中汲取了灵感：这类技术把计算推向靠近本地磁盘的处理单元，以减少通过 I/O 子系统或网络发送的数据量。我们运行在直接连接少量磁盘的普通处理器上，而不是直接运行在磁盘控制器处理器上，但总体思路是相似的。

我们的备份任务机制类似于 Charlotte 系统 [3] 中采用的急切调度（eager scheduling）机制。简单急切调度的一个缺点是，如果某个给定任务导致反复失败，整个计算就无法完成。我们通过跳过坏记录的机制解决了这一问题的一些实例。

MapReduce 实现依赖于一个内部集群管理系统，该系统负责在大量共享机器上分发和运行用户任务。虽然这不是本文的重点，但该集群管理系统在精神上与其他系统（例如 Condor [16]）相似。

作为 MapReduce 库一部分的排序设施，其运作方式类似于 NOW-Sort [1]。源机器（map worker）把要排序的数据分区，并发送给 R 个 reduce worker 之一。每个 reduce worker 在本地（如果可能就在内存中）对其数据排序。当然，NOW-Sort 没有用户可定义的 Map 和 Reduce 函数，而正是这些函数使我们的库具有广泛的适用性。

River [2] 提供了一种编程模型，其中各进程通过分布式队列发送数据来相互通信。与 MapReduce 一样，即使面临异构硬件或系统扰动引入的不均匀性，River 系统也试图提供良好的平均情况性能。River 通过对磁盘和网络传输进行仔细调度来实现平衡的完成时间。MapReduce 采取了不同的方法。通过限制编程模型，MapReduce 框架能够把问题划分为大量细粒度的任务。这些任务在可用的 worker 上动态调度，使更快的 worker 处理更多任务。受限的编程模型还允许我们在作业接近尾声时调度任务的冗余执行，这在存在不均匀性（例如慢或卡住的 worker）时大大缩短完成时间。

BAD-FS [5] 的编程模型与 MapReduce 非常不同，而且与 MapReduce 不同，它面向跨广域网执行作业。然而，两者有两个根本性的相似之处。(1) 两个系统都使用冗余执行来从故障导致的数据丢失中恢复。(2) 两者都使用局部性感知的调度来减少通过拥塞网络链路发送的数据量。

TACC [7] 是一个旨在简化高可用网络服务构建的系统。与 MapReduce 一样，它依赖重新执行作为实现容错的机制。

## 8 结论

MapReduce 编程模型已在 Google 成功用于许多不同目的。我们把这一成功归因于几个原因。第一，该模型易于使用，即使对于没有并行和分布式系统经验的程序员也是如此，因为它隐藏了并行化、容错、局部性优化和负载均衡的细节。第二，大量各种各样的问题都可以轻松表达为 MapReduce 计算。例如，MapReduce 被用于为 Google 的生产 Web 搜索服务生成数据，用于排序、数据挖掘、机器学习以及许多其他系统。第三，我们开发了 MapReduce 的一个实现，可扩展到由数千台机器组成的大型集群。该实现高效地利用这些机器资源，因此适用于 Google 遇到的许多大型计算问题。

我们从这项工作中学到了几点。第一，限制编程模型使得并行化和分发计算、以及让这类计算具备容错能力都变得容易。第二，网络带宽是稀缺资源。因此我们的系统中有许多优化旨在减少通过网络发送的数据量：局部性优化让我们能从本地磁盘读取数据，而把中间数据只写一份到本地磁盘则节省了网络带宽。第三，冗余执行可用于减少慢机器的影响，并处理机器故障和数据丢失。

## 致谢

Josh Levenberg 基于自己使用 MapReduce 的经验以及其他人对增强功能的建议，在修订和扩展用户级 MapReduce API 并加入若干新特性方面发挥了重要作用。MapReduce 从 Google File System [8] 读取输入并把输出写入其中。我们要感谢 Mohit Aron、Howard Gobioff、Markus Gutschke、David Kramer、Shun-Tak Leung 和 Josh Redstone 在开发 GFS 方面的工作。我们还要感谢 Percy Liang 和 Olcan Sercinoglu 在开发 MapReduce 所使用的集群管理系统方面的工作。Mike Burrows、Wilson Hsieh、Josh Levenberg、Sharon Perl、Rob Pike 和 Debby Wallach 对本文早期草稿提供了有益的评论。匿名 OSDI 审稿人以及我们的指导者（shepherd）Eric Brewer 就论文可以改进的方面提供了许多有用的建议。最后，我们感谢 Google 工程组织内所有 MapReduce 用户提供的有益反馈、建议和 bug 报告。

## 参考文献

[1] Andrea C. Arpaci-Dusseau, Remzi H. Arpaci-Dusseau, David E. Culler, Joseph M. Hellerstein, and David A. Patterson. High-performance sorting on networks of workstations. In Proceedings of the 1997 ACM SIGMOD International Conference on Management of Data, Tucson, Arizona, May 1997.

[2] Remzi H. Arpaci-Dusseau, Eric Anderson, Noah Treuhaft, David E. Culler, Joseph M. Hellerstein, David Patterson, and Kathy Yelick. Cluster I/O with River: Making the fast case common. In Proceedings of the Sixth Workshop on Input/Output in Parallel and Distributed Systems (IOPADS '99), pages 10–22, Atlanta, Georgia, May 1999.

[3] Arash Baratloo, Mehmet Karaul, Zvi Kedem, and Peter Wyckoff. Charlotte: Metacomputing on the web. In Proceedings of the 9th International Conference on Parallel and Distributed Computing Systems, 1996.

[4] Luiz A. Barroso, Jeffrey Dean, and Urs Hölzle. Web search for a planet: The Google cluster architecture. IEEE Micro, 23(2):22–28, April 2003.

[5] John Bent, Douglas Thain, Andrea C. Arpaci-Dusseau, Remzi H. Arpaci-Dusseau, and Miron Livny. Explicit control in a batch-aware distributed file system. In Proceedings of the 1st USENIX Symposium on Networked Systems Design and Implementation NSDI, March 2004.

[6] Guy E. Blelloch. Scans as primitive parallel operations. IEEE Transactions on Computers, C-38(11), November 1989.

[7] Armando Fox, Steven D. Gribble, Yatin Chawathe, Eric A. Brewer, and Paul Gauthier. Cluster-based scalable network services. In Proceedings of the 16th ACM Symposium on Operating System Principles, pages 78–91, Saint-Malo, France, 1997.

[8] Sanjay Ghemawat, Howard Gobioff, and Shun-Tak Leung. The Google file system. In 19th Symposium on Operating Systems Principles, pages 29–43, Lake George, New York, 2003.

[9] S. Gorlatch. Systematic efficient parallelization of scan and other list homomorphisms. In L. Bouge, P. Fraigniaud, A. Mignotte, and Y. Robert, editors, Euro-Par'96. Parallel Processing, Lecture Notes in Computer Science 1124, pages 401–408. Springer-Verlag, 1996.

[10] Jim Gray. Sort benchmark home page. http://research.microsoft.com/barc/SortBenchmark/.

[11] William Gropp, Ewing Lusk, and Anthony Skjellum. Using MPI: Portable Parallel Programming with the Message-Passing Interface. MIT Press, Cambridge, MA, 1999.

[12] L. Huston, R. Sukthankar, R. Wickremesinghe, M. Satyanarayanan, G. R. Ganger, E. Riedel, and A. Ailamaki. Diamond: A storage architecture for early discard in interactive search. In Proceedings of the 2004 USENIX File and Storage Technologies FAST Conference, April 2004.

[13] Richard E. Ladner and Michael J. Fischer. Parallel prefix computation. Journal of the ACM, 27(4):831–838, 1980.

[14] Michael O. Rabin. Efficient dispersal of information for security, load balancing and fault tolerance. Journal of the ACM, 36(2):335–348, 1989.

[15] Erik Riedel, Christos Faloutsos, Garth A. Gibson, and David Nagle. Active disks for large-scale data processing. IEEE Computer, pages 68–74, June 2001.

[16] Douglas Thain, Todd Tannenbaum, and Miron Livny. Distributed computing in practice: The Condor experience. Concurrency and Computation: Practice and Experience, 2004.

[17] L. G. Valiant. A bridging model for parallel computation. Communications of the ACM, 33(8):103–111, 1997.

[18] Jim Wyllie. Spsort: How to sort a terabyte quickly. http://alme1.almaden.ibm.com/cs/spsort.pdf.

## 附录 A 词频统计

本节包含一个程序，用于统计命令行指定的一组输入文件中每个唯一单词出现的次数。

```cpp
#include "mapreduce/mapreduce.h"

// 用户的 map 函数
class WordCounter : public Mapper {
public:
  virtual void Map(const MapInput& input) {
    const string& text = input.value();
    const int n = text.size();
    for (int i = 0; i < n; ) {
      // 跳过前导空白
      while ((i < n) && isspace(text[i]))
        i++;
      // 找到单词结尾
      int start = i;
      while ((i < n) && !isspace(text[i]))
        i++;
      if (start < i)
        Emit(text.substr(start,i-start),"1");
    }
  }
};
REGISTER_MAPPER(WordCounter);

// 用户的 reduce 函数
class Adder : public Reducer {
  virtual void Reduce(ReduceInput* input) {
    // 遍历所有具有相同 key 的条目并累加值
    int64 value = 0;
    while (!input->done()) {
      value += StringToInt(input->value());
      input->NextValue();
    }
    // 为 input->key() 发出总和
    Emit(IntToString(value));
  }
};
REGISTER_REDUCER(Adder);

int main(int argc, char** argv) {
  ParseCommandLineFlags(argc, argv);

  MapReduceSpecification spec;

  // 将输入文件列表存入 "spec"
  for (int i = 1; i < argc; i++) {
    MapReduceInput* input = spec.add_input();
    input->set_format("text");
    input->set_filepattern(argv[i]);
    input->set_mapper_class("WordCounter");
  }

  // 指定输出文件：
  //
  //   /gfs/test/freq-00000-of-00100
  //   /gfs/test/freq-00001-of-00100
  //   ...
  MapReduceOutput* out = spec.output();
  out->set_filebase("/gfs/test/freq");
  out->set_num_tasks(100);
  out->set_format("text");
  out->set_reducer_class("Adder");

  // 可选：在 map 任务内做部分求和，以节省网络带宽
  out->set_combiner_class("Adder");

  // 调优参数：最多使用 2000 台机器，每个任务 100 MB 内存
  spec.set_machines(2000);
  spec.set_map_megabytes(100);
  spec.set_reduce_megabytes(100);

  // 现在运行它
  MapReduceResult result;
  if (!MapReduce(spec, &result)) abort();

  // 完成：'result' 结构包含关于计数器、
  // 耗时、使用的机器数量等信息
  return 0;
}
```
