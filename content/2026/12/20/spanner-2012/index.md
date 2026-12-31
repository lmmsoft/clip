---
title: "Spanner：Google 的全球分布式数据库"
date: 2026-12-20T00:00:00+08:00
draft: false
taxonomies:
  tags: ["分布式系统", "经典论文", "后端工程", "分布式数据库"]
extra:
  source: https://research.google/pubs/spanner-googles-globally-distributed-database/
  hostname: research.google
  author: James C. Corbett、Jeffrey Dean、Michael Epstein、Andrew Fikes、Christopher Frost、JJ Furman、Sanjay Ghemawat、Andrey Gubarev、Christopher Heiser、Peter Hochschild、Wilson Hsieh、Sebastian Kanthak、Eugene Kogan、Hongyi Li、Alexander Lloyd、Sergey Melnik、David Mwaura、David Nagle、Sean Quinlan、Rajesh Rao、Lindsay Rolig、Yasushi Saito、Michal Szymaniak、Christopher Taylor、Ruth Wang、Dale Woodford
  original_title: "Spanner: Google's Globally-Distributed Database"
  original_lang: en
---

## 与 AI 研发效能的相关性

**部分相关。** 这篇论文不讨论 AI、自动化编码或研发流程本身，而是一篇分布式数据库与分布式系统的奠基性论文。它与研发效能的连接点在基础设施层：Spanner 用 TrueTime 把「时钟不确定性」显式暴露给系统，第一次在全球规模上实现了外部一致性（external consistency）的分布式事务、无锁只读事务和原子 schema 变更。今天许多团队用来承载研发平台、元数据、任务状态和构建系统的强一致存储（包括 Google Cloud Spanner 本身，以及 CockroachDB、YugabyteDB、TiDB 等受其启发的系统），在一致性模型、时间戳分配、两阶段提交与 Paxos/Raft 复制结合方式上都能看到这篇论文的影子。对构建大型工程平台或 AI 数据基础设施的团队来说，理解「为什么要为事务付出 TrueTime 的等待成本」「如何用时间区间换取一致性与可用性」仍然有直接价值。

需要结合当下重新评估的是：TrueTime 依赖 Google 数据中心内配备 GPS 接收机与原子钟的 time master 以及专用网络，这套前提在公有云和普通机房里难以原样复制；后续工业界更多采用混合逻辑时钟（HLC）、串行化快照隔离加时间戳等方式在成本与正确性之间折中。此外，论文中的性能数据来自 2012 年左右的硬件、SSD 尚未普及的机房环境，F1 的部署规模和延迟数字不能直接外推。论文中「大多数事务只涉及单个 Paxos 组」「写入延迟受提交等待支配」等结论，在今天云原生数据库与多区域部署的语境下应重新验证。

**出处：** 第 10 届 USENIX 操作系统设计与实现研讨会（OSDI 2012），Google（James C. Corbett、Jeffrey Dean 等 26 位作者），2012 年。原文为 PDF，共 14 页，含图 1–6 与表 1–6。本文为全文中文翻译，覆盖原文全部章节、脚注与图注；原文为 PDF，无独立封面图，图 N 见原文 PDF 对应页码，图内文字保留英文并附中文说明。

原文链接：[论文页](https://research.google/pubs/spanner-googles-globally-distributed-database/)　[原文 PDF](https://research.google.com/pubs/archive/39966.pdf)

## 摘要

Spanner 是 Google 的可扩展、多版本、全球分布式且同步复制的数据库。它是第一个在全局规模上分布数据并支持外部一致性（externally-consistent）分布式事务的系统。本文描述 Spanner 的架构、功能集合、各种设计决策背后的理由，以及一个暴露时钟不确定性的新式时间 API。该 API 及其实现对于支持外部一致性和多种强大特性至关重要：非阻塞的过去时间点读取、无锁只读事务，以及贯穿整个 Spanner 的原子 schema 变更。

## 1 引言

Spanner 是一个可扩展、全球分布的数据库，在 Google 内部设计、构建并部署。在最抽象的层次上，它是一个把数据分片到遍布世界各地的数据中心中的许多组 Paxos [21] 状态机上的数据库。复制用于提供全球可用性与地理局部性；客户端在副本之间自动故障转移。当数据量或服务器数量变化时，Spanner 会自动在机器之间重新分片数据，并自动在机器之间（甚至跨数据中心）迁移数据以均衡负载和响应故障。Spanner 被设计为可扩展到数百个数据中心中的数百万台机器以及数万亿行数据库记录。

应用程序可以通过在洲内甚至跨洲复制数据来使用 Spanner 获得高可用性，即使面对广域自然灾害也是如此。我们的第一个客户是 F1 [35]，它是对 Google 广告后端的重写。F1 使用了分布在 5 个位于美国的副本。大多数其他应用程序可能会把一个地理区域内的 3 到 5 个数据中心作为数据副本，这些数据中心具有相对独立的故障模式。也就是说，只要能够承受 1 或 2 个数据中心故障，大多数应用程序会选择更低的延迟而不是更高的可用性。

Spanner 的主要关注点是管理跨数据中心复制的数据，但我们也花了大量时间在分布式系统基础设施之上设计和实现重要的数据库功能。尽管许多项目乐于使用 Bigtable [9]，我们也一直收到用户的抱怨：Bigtable 对某些类型的应用程序来说很难使用，例如那些具有复杂、不断演进的 schema 的应用程序，或者那些希望在广域复制环境下获得强一致性的应用程序。（其他作者也提出过类似的观点 [37]。）Google 内部的许多应用程序选择了 Megastore [5]，因为它的半关系数据模型以及同步复制支持，尽管它的写入吞吐量相对较差。因此，Spanner 从一个类似 Bigtable 的带版本键值存储演化为一个时态多版本数据库。数据存储在带 schema 的半关系表中；数据是有版本的，每个版本都自动打上其提交时间的时戳；旧版本数据受可配置的垃圾回收策略约束；应用程序可以读取旧时间戳上的数据。Spanner 支持通用事务，并提供了基于 SQL 的查询语言。

作为一个全球分布式数据库，Spanner 提供了若干有趣的特性。第一，应用程序可以细粒度地动态控制数据的复制配置。应用程序可以指定约束来控制哪些数据中心包含哪些数据、数据距离用户多远（以控制读延迟）、副本之间相距多远（以控制写延迟），以及维护多少个副本（以控制持久性、可用性和读性能）。系统还可以动态且透明地在数据中心之间迁移数据，以均衡各数据中心的资源使用。第二，Spanner 具有分布式数据库中难以实现的两个特性：它提供外部一致性 [16] 的读写，以及基于时间戳的、跨整个数据库的全局一致读。这些特性使 Spanner 能够在全局规模上、甚至在存在正在进行的事务时，支持一致性备份、一致性 MapReduce 执行 [12] 以及原子 schema 更新。

这些特性之所以能够实现，是因为 Spanner 为事务分配具有全局意义的提交时间戳，即使事务可能是分布式的。时间戳反映了串行化顺序。此外，该串行化顺序满足外部一致性（等价地说，线性一致性 [20]）：如果事务 T1 在另一个事务 T2 开始之前提交，那么 T1 的提交时间戳小于 T2 的。Spanner 是第一个在全局规模上提供此类保证的系统。

这些性质的关键使能者是新的 TrueTime API 及其实现。该 API 直接暴露时钟不确定性，而 Spanner 时间戳的保证依赖于实现所提供的边界。如果不确定性很大，Spanner 会减速等待该不确定性过去。Google 的集群管理软件提供了 TrueTime API 的一种实现。该实现通过使用多个现代时钟参考源（GPS 和原子钟）将不确定性保持在很小（通常小于 10 毫秒）。

第 2 节描述 Spanner 实现的结构、功能集合以及进入其设计的工程决策。第 3 节描述我们新的 TrueTime API 并概述其实现。第 4 节描述 Spanner 如何使用 TrueTime 实现外部一致性的分布式事务、无锁只读事务和原子 schema 更新。第 5 节给出 Spanner 性能与 TrueTime 行为的一些基准测试，并讨论 F1 的经验。第 6、7、8 节描述相关工作和未来工作，并总结我们的结论。

## 2 实现

本节描述 Spanner 实现的结构及其背后的理由。随后描述 directory 抽象，它用于管理复制和局部性，是数据移动的单位。最后描述我们的数据模型、为什么 Spanner 看起来像关系数据库而不是键值存储，以及应用程序如何控制数据局部性。

一个 Spanner 部署称为一个 universe。鉴于 Spanner 在全球范围内管理数据，运行中的 universe 只会存在少数几个。我们目前运行着一个测试/游乐场（test/playground）universe、一个开发/生产（development/production）universe，以及一个仅生产（production-only）universe。

Spanner 组织为一组 zone，每个 zone 大致相当于一个 Bigtable 服务器部署 [9]。Zone 是管理部署的单位。zone 的集合也是数据可以被复制到的一组位置。随着新数据中心投入使用和旧数据中心退役，zone 可以被添加到运行中的系统或从中移除。Zone 也是物理隔离的单位：一个数据中心中可能有一个或多个 zone，例如，当不同应用程序的数据必须在同一数据中心内被划分到不同服务器集合时。

> **图 1｜Spanner 服务器组织架构**（见原文 PDF 第 2 页）
>
> 图顶部的单例组件为 `universemaster` 与 `placement driver`。下方是 `Zone 1`、`Zone 2`、……、`Zone N`，各 zone 在竖直方向上依次包含 `zonemaster`、`location proxy` 与多个 `spanserver`。图内文字保留英文：每个 zone 有一个 zonemaster、一个 location proxy 和一组 spanserver；跨 zone 的 universemaster 与 placement driver 当前均为单例。

图 1 展示了 Spanner universe 中的服务器。一个 zone 有一个 zonemaster 以及一百到数千个 spanserver。前者把数据分配给 spanserver；后者向客户端提供数据服务。每个 zone 的 location proxy 供客户端用来定位被分配来服务其数据的 spanserver。universe master 和 placement driver 目前都是单例。universe master 主要是一个控制台，显示有关所有 zone 的状态信息，用于交互式调试。placement driver 处理跨 zone 的数据自动移动，时间尺度为分钟级。placement driver 定期与 spanserver 通信，以找出需要移动的数据，目的是满足更新后的复制约束或均衡负载。出于篇幅原因，我们只详细描述 spanserver。

### 2.1 Spanserver 软件栈

本节聚焦 spanserver 的实现，以说明复制和分布式事务是如何分层构建在我们基于 Bigtable 的实现之上的。软件栈如图 2 所示。在最底层，每个 spanserver 负责 100 到 1000 个称为 tablet 的数据结构实例。Tablet 类似于 Bigtable 的 tablet 抽象，它实现一袋如下形式的映射：

    (key:string, timestamp:int64) → string

与 Bigtable 不同，Spanner 为数据分配时间戳，这是 Spanner 更像多版本数据库而不是键值存储的一个重要方面。tablet 的状态存储在一组类 B 树文件和一个预写日志（write-ahead log）中，这些文件都位于一个称为 Colossus 的分布式文件系统上（它是 Google File System [15] 的后继者）。

> **图 2｜Spanserver 软件栈**（见原文 PDF 第 3 页）
>
> 图分为三个数据中心列：`Data Center X`、`Data Center Y`、`Data Center Z`，每列底层是 `Colossus`，其上依次是 `tablet`、`Paxos`、`replica`。中间列（`Data Center Y`）的 `replica` 之上标为 `leader`，其上还有 `lock table` 和 `transaction manager`，再上方是 `participant leader`；左右两侧的 `replica` 通过双向箭头与中间的 `Paxos` 层相连。`participant leader` 与两侧的 `other group's participant leader` 之间也有双向箭头。图内文字保留英文：每个 spanserver 的每个 tablet 上运行一个 Paxos 状态机；作为 leader 的副本上另有锁表和事务管理器。

为了支持复制，每个 spanserver 在每个 tablet 之上实现一个 Paxos 状态机。（早期的 Spanner 形态支持每个 tablet 多个 Paxos 状态机，从而允许更灵活的复制配置。其设计的复杂性使我们放弃了这一方案。）每个状态机将其元数据和日志存储在其对应的 tablet 中。我们的 Paxos 实现支持长生命周期的 leader，使用基于时间的 leader 租约，租约长度默认为 10 秒。当前的 Spanner 实现对每次 Paxos 写入记录两次日志：一次在 tablet 的日志中，一次在 Paxos 日志中。这一选择是出于权宜之计，我们最终可能会加以修正。我们的 Paxos 实现是流水线化的，以便在存在广域网延迟时提高 Spanner 的吞吐量；但写入由 Paxos 按顺序应用（我们将在第 4 节依赖这一事实）。

Paxos 状态机用于实现一袋一致性复制的映射。每个副本的键值映射状态存储在其对应的 tablet 中。写入必须在 leader 上发起 Paxos 协议；读取则从任何足够新（up-to-date）的副本的底层 tablet 直接访问状态。副本的集合合称为一个 Paxos group。

在每个作为 leader 的副本上，每个 spanserver 实现一个锁表（lock table）来进行并发控制。锁表包含两阶段锁的状态：它把键范围映射到锁状态。（注意，拥有长生命周期的 Paxos leader 对高效地管理锁表至关重要。）在 Bigtable 和 Spanner 中，我们都针对长生命周期事务（例如报表生成，可能需要分钟量级的时间）进行设计，这类事务在存在冲突时在乐观并发控制下表现不佳。需要同步的操作（如事务性读）在锁表中获取锁；其他操作则绕过锁表。

在每个作为 leader 的副本上，每个 spanserver 还实现一个事务管理器（transaction manager）来支持分布式事务。事务管理器用于实现 participant leader；该组中其他副本称为 participant slave。如果一个事务只涉及一个 Paxos group（大多数事务都是这样），它可以绕过事务管理器，因为锁表和 Paxos 共同提供了事务性。如果事务涉及多个 Paxos group，这些组的 leader 会协调执行两阶段提交。其中一个参与者组被选为协调者：该组的 participant leader 称为 coordinator leader，该组的 slave 称为 coordinator slave。每个事务管理器的状态存储在底层 Paxos group 中（因此是复制的）。

### 2.2 Directory 与放置

在键值映射这一袋结构之上，Spanner 实现支持一种称为 directory 的分桶抽象，它是一组共享公共前缀的连续键。（选择 directory 这个词是一个历史偶然；更合适的词可能是 bucket。）我们将在第 2.3 节解释该前缀的来源。支持 directory 使应用程序能够通过谨慎选择键来控制其数据的局部性。

Directory 是数据放置的单位。一个 directory 中的所有数据具有相同的复制配置。当数据在 Paxos group 之间移动时，是以 directory 为单位移动的，如图 3 所示。Spanner 可能移动 directory 以减轻某个 Paxos group 的负载；把经常被一起访问的 directory 放进同一个组；或者把一个 directory 移到离其访问者更近的组。Directory 可以在客户端操作正在进行时移动。可以预期一个 50MB 的 directory 能在几秒内移动完成。

> **图 3｜Directory 是 Paxos group 之间数据移动的单位**（见原文 PDF 第 3 页）
>
> 图中有 `Zone 1` 到 `Zone 4` 四个 zone 列，以及 `Group 1` 和 `Group 2` 两个 Paxos 组。`Group 1` 位于 `Zone 1`、`Zone 2` 中，包含 `dir1` 与虚线框的 `dir2`；`Group 2` 位于 `Zone 3`、`Zone 4` 中，包含 `dir4` 与 `dir2`。一条箭头从 `Group 1` 中虚线框的 `dir2` 指向 `Group 2` 中的 `dir2`，表示整个 directory 在组之间移动。图内文字保留英文。

一个 Paxos group 可能包含多个 directory，这意味着 Spanner 的 tablet 与 Bigtable 的 tablet 不同：前者不一定是行空间的一个按字典序连续的分区。相反，Spanner 的 tablet 是一个可以封装行空间多个分区的容器。我们做出这一决定是为了能够把经常被一起访问的多个 directory 共置在一起。

Movedir 是用于在 Paxos group 之间移动 directory 的后台任务 [14]。Movedir 也用于向 Paxos group 添加或移除副本 [25]，因为 Spanner 尚不支持 Paxos 内部的配置变更。Movedir 没有实现为单个事务，以避免在笨重的数据移动过程中阻塞正在进行的读写。相反，movedir 会登记它开始移动数据这一事实，并在后台移动数据。当它已经移动了除名义上少量数据之外的全部数据时，它使用一个事务原子地移动这少量剩余数据，并更新两个 Paxos group 的元数据。

Directory 也是地理位置复制属性（简称放置，placement）可以由应用程序指定的最小单位。我们的放置规范语言的设计把管理复制配置的职责分离开来。管理员控制两个维度：副本的数量和类型，以及这些副本的地理位置。他们在这两个维度上创建一组命名选项菜单（例如：北美，复制 5 份加 1 个见证者）。应用程序通过用这些选项的组合标记每个数据库和/或各个 directory 来控制数据如何被复制。例如，应用程序可以把每个最终用户的数据存储在各自的 directory 中，这样用户 A 的数据可以在欧洲有 3 个副本，而用户 B 的数据可以在北美有 5 个副本。

为了叙述清晰，我们做了过度简化。实际上，如果一个 directory 增长得过大，Spanner 会把它分片为多个 fragment。Fragment 可以由不同的 Paxos group（因而不同的服务器）提供服务。Movedir 实际移动的是 fragment，而不是整个 directory。

### 2.3 数据模型

Spanner 向应用程序暴露以下一组数据特性：基于带 schema 的半关系表的数据模型、查询语言以及通用事务。转向支持这些特性的动力来自许多因素。对带 schema 的半关系表和同步复制的需求，由 Megastore [5] 的流行所印证。Google 内部至少有 300 个应用程序使用 Megastore（尽管其性能相对较低），因为它的数据模型比 Bigtable 更易管理，并且支持跨数据中心的同步复制。（Bigtable 只支持跨数据中心的最终一致复制。）使用 Megastore 的知名 Google 应用程序包括 Gmail、Picasa、Calendar、Android Market 和 AppEngine。鉴于 Dremel [28] 作为交互式数据分析工具的流行，在 Spanner 中支持类 SQL 查询语言的需求也很明确。最后，Bigtable 缺少跨行事务导致了频繁的抱怨；Percolator [32] 的部分构建目的就是解决这一缺陷。一些作者声称，通用的两阶段提交支持成本太高，因为它会带来性能或可用性问题 [9, 10, 19]。我们认为，让应用程序程序员在出现瓶颈时处理由于事务过度使用导致的性能问题，比总是围绕缺少事务来编写代码更好。在 Paxos 上运行两阶段提交可以缓解可用性问题。

应用程序的数据模型分层构建在实现所支持的、按 directory 分桶的键值映射之上。应用程序在一个 universe 中创建一个或多个数据库。每个数据库可以包含无限多个带 schema 的表。表看起来像关系数据库表，具有行、列和带版本的值。我们不会详细讨论 Spanner 的查询语言。它看起来像 SQL，并带有一些扩展以支持 protocol-buffer 值字段。

Spanner 的数据模型并非纯粹的关系型，因为行必须有名称。更精确地说，每张表都要求具有一个由一个或多个主键列组成的有序集合。这一要求正是 Spanner 仍然看起来像键值存储的地方：主键构成行的名称，每张表定义从主键列到非主键列的映射。只有当行的键定义了某个值（即使是 NULL）时，该行才存在。强加这一结构很有用，因为它让应用程序能够通过选择键来控制数据局部性。

图 4 包含一个 Spanner schema 示例，用于按用户、按相册存储照片元数据。该 schema 语言类似于 Megastore 的，附加要求是每个 Spanner 数据库必须由客户端划分成一个或多个表层级（hierarchy）。客户端应用程序通过数据库 schema 中的 INTERLEAVE IN 声明来声明这些层级。层级顶部的表是 directory 表。directory 表中键为 K 的每一行，以及后代表中以 K 开头的所有行（按字典序），共同构成一个 directory。ON DELETE CASCADE 表示删除 directory 表中的行会删除任何关联的子行。该图还说明了示例数据库的交错布局：例如，Albums(2,1) 表示 Albums 表中用户 id 为 2、相册 id 为 1 的那一行。这种把多张表交错形成 directory 的做法很重要，因为它让客户端能够描述多张表之间存在的局部性关系，这对于分片的分布式数据库获得良好性能是必要的。没有它，Spanner 将不知道最重要的局部性关系。

> **图 4｜照片元数据的 Spanner schema 示例，以及 INTERLEAVE IN 所隐含的交错布局**（见原文 PDF 第 5 页）
>
> 图上半部分为如下 schema 代码（代码保留原文）：

```sql
CREATE TABLE Users {
  uid INT64 NOT NULL, email STRING
} PRIMARY KEY (uid), DIRECTORY;

CREATE TABLE Albums {
  uid INT64 NOT NULL, aid INT64 NOT NULL,
  name STRING
} PRIMARY KEY (uid, aid),
  INTERLEAVE IN PARENT Users ON DELETE CASCADE;
```

> 图下半部分展示交错后的行布局：`Users(1)` 之下依次排列 `Albums(1,1)`、`Albums(1,2)`，这三行共同组成 `Directory 3665`；`Users(2)` 之下依次排列 `Albums(2,1)`、`Albums(2,2)`、`Albums(2,3)`，这四行共同组成 `Directory 453`。省略号表示图中未画出的其他行。图内文字保留英文：`Users` 表为主键 `uid` 的 directory 表，`Albums` 表通过 `INTERLEAVE IN PARENT Users ON DELETE CASCADE` 交错在 `Users` 之下，使得同一用户的相册行在物理上与其用户行相邻存放。

## 3 TrueTime

| 方法 | 返回 |
| --- | --- |
| `TT.now()` | `TTinterval: [earliest, latest]` |
| `TT.after(t)` | 如果 t 肯定已经过去则为 true |
| `TT.before(t)` | 如果 t 肯定尚未到来则为 true |

**表 1：TrueTime API。参数 t 的类型为 TTstamp。**

本节描述 TrueTime API 并概述其实现。我们把大部分细节留给另一篇论文：我们的目标是展示拥有这样一个 API 的力量。表 1 列出了该 API 的方法。TrueTime 显式地把时间表示为一个 TTinterval，即具有有界时间不确定性的区间（不同于标准时间接口，后者不给客户端任何不确定性的概念）。TTinterval 的端点是 TTstamp 类型。`TT.now()` 方法返回一个 TTinterval，保证包含调用 `TT.now()` 时所处的绝对时间。时间纪元类似于带闰秒涂抹（leap-second smearing）的 UNIX 时间。定义瞬时误差界为 ε，它是区间宽度的一半；平均误差界为 ε̄。`TT.after()` 和 `TT.before()` 方法是围绕 `TT.now()` 的便捷封装。

用函数 t_abs(e) 表示事件 e 的绝对时间。更形式化地说，TrueTime 保证对于一次调用 tt = TT.now()，有 tt.earliest ≤ t_abs(e_now) ≤ tt.latest，其中 e_now 是该调用事件。

TrueTime 使用的底层时间参考源是 GPS 和原子钟。TrueTime 使用两种形式的时间参考源，因为它们具有不同的故障模式。GPS 参考源的脆弱性包括天线和接收机故障、本地无线电干扰、相关故障（例如错误处理闰秒和欺骗等设计缺陷）以及 GPS 系统中断。原子钟可能以与 GPS 以及其他原子钟不相关的方式发生故障，并且在长时间内可能因频率误差而显著漂移。

TrueTime 由每个数据中心的一组 time master 机器和每台机器上的一个 timeslave 守护进程实现。大多数 master 配有带专用天线的 GPS 接收机；这些 master 在物理上相互分离，以减少天线故障、无线电干扰和欺骗的影响。其余的 master（我们称之为 Armageddon master）配备原子钟。原子钟并不那么昂贵：一台 Armageddon master 的成本与一台 GPS master 处于同一数量级。所有 master 的时间参考源都会定期相互比较。每个 master 还会对照自己的本地时钟交叉检查其参考源推进时间的速率，如果存在显著偏差就自我驱逐。在两次同步之间，Armageddon master 公布一个缓慢增长的时间不确定性，该不确定性由保守应用的最坏情况时钟漂移推导而来。GPS master 公布的不确定性通常接近于零。

每个守护进程都会轮询多个 master [29]，以降低对任意单个 master 错误的脆弱性。有些是从附近数据中心选出的 GPS master；其余是来自更远数据中心的 GPS master，以及一些 Armageddon master。守护进程应用 Marzullo 算法 [27] 的一个变体来检测并剔除说谎者，并将本地机器时钟同步到非说谎者。为了防止本地时钟损坏，如果某台机器表现出超过由组件规格和运行环境推导出的最坏情况界限的频率偏移，它会被驱逐。

在两次同步之间，守护进程公布一个缓慢增长的时间不确定性。ε 由保守应用的最坏情况本地时钟漂移推导而来。ε 还取决于 time master 的不确定性以及与 time master 之间的通信延迟。在我们的生产环境中，ε 通常是时间的锯齿函数，在每个轮询间隔内从大约 1 到 7 毫秒变化。因此 ε 大部分时间约为 4 毫秒。守护进程的轮询间隔目前为 30 秒，当前应用的漂移率设为 200 微秒/秒，二者共同造成了从 0 到 6 毫秒的锯齿界限。剩余的 1 毫秒来自与 time master 的通信延迟。在存在故障时，可能出现偏离该锯齿的变化。例如，偶尔的 time master 不可用会导致数据中心范围内 ε 增大。类似地，过载的机器和网络链路会导致偶尔的局部 ε 尖峰。

## 4 并发控制

本节描述 TrueTime 如何用于保证并发控制相关的正确性性质，以及这些性质如何用于实现外部一致性事务、无锁只读事务和非阻塞的过去时间点读取等功能。例如，这些特性使得「在时间戳 t 上进行全数据库审计读取时，将恰好看到截至 t 已提交的每个事务的效果」这一保证成为可能。

往后，区分 Paxos 视角的写入（除非上下文清楚，我们称为 Paxos 写入）与 Spanner 客户端写入将很重要。例如，两阶段提交为 prepare 阶段生成一次 Paxos 写入，它没有对应的 Spanner 客户端写入。

### 4.1 时间戳管理

表 2 列出了 Spanner 支持的操作类型。Spanner 实现支持读写事务、只读事务（预先声明的快照隔离事务）和快照读。独立写入实现为读写事务；非快照的独立读取实现为只读事务。两者都在内部重试（客户端无需编写自己的重试循环）。

一个只读事务是一种具有快照隔离 [6] 性能优势的事务。只读事务必须预先声明为不包含任何写入；它不简单地是一个没有任何写入的读写事务。只读事务中的读取在系统选择的时间戳上执行且不加锁，因此传入的写入不会被阻塞。只读事务中读取的执行可以在任何足够新的副本上继续进行（第 4.1.3 节）。

快照读是一次不加锁执行的过去时间点读取。客户端可以为快照读指定一个时间戳，或者指定所需时间戳陈旧度的上界，让 Spanner 选择一个时间戳。无论哪种情况，快照读的执行都可以在任何足够新的副本上进行。

对于只读事务和快照读，一旦选定了时间戳，提交就是必然的，除非该时间戳上的数据已被垃圾回收。因此，客户端可以避免在重试循环内部缓冲结果。当一台服务器发生故障时，客户端可以通过重复时间戳和当前读取位置，在内部继续在另一台服务器上执行查询。

| 操作 | 时间戳讨论 | 并发控制 | 所需副本 |
| --- | --- | --- | --- |
| 读写事务 | § 4.1.2 | 悲观 | leader |
| 只读事务 | § 4.1.4 | 无锁 | leader 负责时间戳；读取可在任意副本，受 § 4.1.3 约束 |
| 快照读，客户端提供时间戳 | — | 无锁 | 任意副本，受 § 4.1.3 约束 |
| 快照读，客户端提供上界 | § 4.1.3 | 无锁 | 任意副本，受 § 4.1.3 约束 |

**表 2：Spanner 中的读写类型及其对比。**

#### 4.1.1 Paxos Leader 租约

Spanner 的 Paxos 实现使用定时租约使 leader 长生命周期（默认 10 秒）。一个潜在的 leader 发送定时租约投票请求；在收到法定数量的租约投票后，该 leader 知道它拥有租约。副本在一次成功写入时隐式延长其租约投票，如果租约投票临近过期，leader 会请求延长。把 leader 的租约区间定义为：从它发现拥有法定数量的租约投票时开始，到它不再拥有法定数量的租约投票时（因为一些投票已过期）结束。Spanner 依赖以下不相交性不变式：对每个 Paxos group，每个 Paxos leader 的租约区间与其他任何 leader 的租约区间互不相交。附录 A 描述了如何强制这一不变式。

Spanner 实现允许 Paxos leader 通过释放其 slave 的租约投票来退位（abdicate）。为保持不相交性不变式，Spanner 对何时允许退位施加了约束。定义 s_max 为一个 leader 使用过的最大时间戳。后续小节将描述 s_max 何时被推进。在退位之前，leader 必须等到 `TT.after(s_max)` 为 true。

#### 4.1.2 为读写事务分配时间戳

事务性读写使用两阶段锁。因此，可以在所有锁都已获取之后、任何锁被释放之前的任意时刻为它们分配时间戳。对于给定事务，Spanner 为它分配 Paxos 分配给代表该事务提交的那次 Paxos 写入的时间戳。

Spanner 依赖以下单调性不变式：在每个 Paxos group 内，Spanner 以单调递增的顺序为 Paxos 写入分配时间戳，即使跨越多个 leader 也是如此。单个 leader 副本可以轻而易举地按单调递增顺序分配时间戳。跨越 leader 时，这一不变式通过利用不相交性不变式来强制：leader 只能在其 leader 租约区间内分配时间戳。注意，每当分配一个时间戳 s 时，s_max 都会推进到 s，以保持不相交性。

Spanner 还强制以下外部一致性不变式：如果事务 T₂ 的开始发生在其事务 T₁ 的提交之后，那么 T₂ 的提交时间戳必须大于 T₁ 的提交时间戳。用 e_i^start 和 e_i^commit 定义事务 T_i 的开始和提交事件；用 s_i 表示事务 T_i 的提交时间戳。该不变式变为 t_abs(e₁^commit) < t_abs(e₂^start) ⇒ s₁ < s₂。执行事务和分配时间戳的协议遵循两条规则，二者共同保证该不变式，如下所示。定义写入 T_i 的提交请求到达 coordinator leader 的到达事件为 e_i^server。

**Start**　写入 T_i 的 coordinator leader 分配一个提交时间戳 s_i，它不小于在 e_i^server 之后计算得到的 `TT.now().latest`。注意，participant leader 在这里无关紧要；第 4.2.1 节描述它们如何参与下一条规则的实现。

**Commit Wait**　coordinator leader 确保在 `TT.after(s_i)` 为 true 之前，客户端看不到任何由 T_i 提交的数据。提交等待确保 s_i 小于 T_i 的绝对提交时间，即 s_i < t_abs(e_i^commit)。Commit Wait 的实现描述在第 4.2.1 节。

证明：

```
s1 < t_abs(e_1^commit)                      （commit wait）
t_abs(e_1^commit) < t_abs(e_2^start)        （假设）
t_abs(e_2^start) ≤ t_abs(e_2^server)        （因果性）
t_abs(e_2^server) ≤ s2                      （start）
s1 < s2                                     （传递性）
```

#### 4.1.3 在某个时间戳上提供读取服务

第 4.1.2 节描述的单调性不变式使 Spanner 能够正确判断一个副本的状态是否足够新以服务一次读取。每个副本跟踪一个称为安全时间（safe time）t_safe 的值，它是副本足够新的最大时间戳。如果 t <= t_safe，副本可以满足时间戳 t 上的一次读取。定义 `t_safe = min(t_safe^Paxos, t_safe^TM)`，其中每个 Paxos 状态机有一个安全时间 t_safe^Paxos，每个事务管理器有一个安全时间 t_safe^TM。t_safe^Paxos 更简单：它是已应用的最高 Paxos 写入的时间戳。因为时间戳单调递增且写入按顺序应用，相对于 Paxos 而言，在等于或低于 t_safe^Paxos 的时间戳处将不再会发生写入。

如果某个副本上存在零个已准备（但未提交）的事务——即处于两阶段提交两个阶段之间的事务——则该副本上的 t_safe^TM 为 ∞。（对于 participant slave，t_safe^TM 实际上指该副本的 leader 的事务管理器，slave 可以通过 Paxos 写入传递的元数据推断其状态。）如果存在任何此类事务，那么受这些事务影响的状态是不确定的：participant 副本尚不知道这些事务是否会提交。正如我们在第 4.2.1 节所讨论的，提交协议确保每个参与者都知道已准备事务时间戳的一个下界。对于事务 T_i，每个 participant leader（属于某个组 g）为其 prepare 记录分配一个 prepare 时间戳 s_i,g^prepare。coordinator leader 确保该事务的提交时间戳 s_i >= s_i,g^prepare 对所有 participant group g 成立。因此，对于组 g 中的每个副本，在所有于 g 上准备的事务 T_i 上，t_safe^TM = min_i(s_i,g^prepare) − 1。

#### 4.1.4 为只读事务分配时间戳

只读事务分两个阶段执行：分配一个时间戳 s_read [8]，然后在 s_read 上把该事务的读取作为快照读执行。快照读可以在任何足够新的副本上执行。在事务开始后的任意时刻简单地分配 s_read = `TT.now().latest`，可以通过与第 4.1.2 节中针对写入给出的论证类似的论证来保持外部一致性。然而，这样的时间戳可能要求在 tsafe 尚未充分推进时阻塞在 s_read 上的数据读取执行。（此外注意，选择 s_read 的值也可能推进 s_max 以保持不相交性。）为降低阻塞的概率，Spanner 应该分配能够保持外部一致性的最旧时间戳。第 4.2.2 节解释了如何选择这样的时间戳。

### 4.2 细节

本节解释前面略去的读写事务和只读事务的一些实际细节，以及一种用于实现原子 schema 变更的特殊事务类型的实现。然后描述对上述基本方案的一些改进。

#### 4.2.1 读写事务

与 Bigtable 一样，事务中发生的写入在客户端缓冲直到提交。因此，事务中的读取看不到该事务自身写入的效果。这一设计在 Spanner 中运行良好，因为读取会返回所读任何数据的时间戳，而未提交的写入尚未被分配时间戳。

读写事务中的读取使用 wound-wait [33] 以避免死锁。客户端向相应组的 leader 副本发出读取请求，后者获取读锁，然后读取最新数据。当客户端事务保持打开期间，它发送 keepalive 消息，以防止 participant leader 将其事务超时。当客户端完成所有读取并缓冲所有写入后，它开始两阶段提交。客户端选择一个 coordinator group，并向每个参与者的 leader 发送一条提交消息，其中包含 coordinator 的身份以及所有缓冲的写入。让客户端驱动两阶段提交避免了在广域链路上发送两次数据。

非 coordinator 的 participant leader 首先获取写锁。然后它选择一个 prepare 时间戳，该时间戳必须大于它已分配给之前事务的任何时间戳（以保持单调性），并通过 Paxos 记录一条 prepare 记录。每个参与者随后把其 prepare 时间戳通知 coordinator。

coordinator leader 也首先获取写锁，但跳过 prepare 阶段。它在听到所有其他 participant leader 的回复后为整个事务选择一个时间戳。提交时间戳 s 必须大于或等于所有 prepare 时间戳（以满足第 4.1.3 节讨论的约束）、大于 coordinator 收到其提交消息时的 `TT.now().latest`，并且大于该 leader 已分配给之前事务的任何时间戳（同样是为了保持单调性）。coordinator leader 随后通过 Paxos 记录一条 commit 记录（如果它在等待其他参与者时超时，则记录 abort）。

在允许任何 coordinator 副本应用 commit 记录之前，coordinator leader 要等到 `TT.after(s)` 为 true，以遵守第 4.1.2 节描述的 commit-wait 规则。因为 coordinator leader 基于 `TT.now().latest` 选择了 s，而现在要等到该时间戳保证已经过去，所以预期等待至少为 2 * ε。这一等待通常与 Paxos 通信重叠。commit wait 之后，coordinator 把提交时间戳发送给客户端和所有其他 participant leader。每个 participant leader 通过 Paxos 记录事务的结果。所有参与者以相同的时间戳应用，然后释放锁。

#### 4.2.2 只读事务

分配时间戳需要在参与读取的所有 Paxos group 之间进行协商阶段。因此，Spanner 要求每个只读事务都有一个 scope 表达式，它是一个概括整个事务将要读取的键的表达式。Spanner 会自动推断独立查询的 scope。

如果 scope 中的值由单个 Paxos group 服务，那么客户端向该组的 leader 发出只读事务。（当前 Spanner 实现只在 Paxos leader 上为只读事务选择时间戳。）该 leader 分配 s_read 并执行读取。对于单站点读取，Spanner 通常比 `TT.now().latest` 做得更好。定义 LastTS() 为某个 Paxos group 上最后一次已提交写入的时间戳。如果没有已准备事务，分配 s_read = LastTS() 显然满足外部一致性：该事务将看到最后一次写入的结果，因此被排在它之后。

如果 scope 中的值由多个 Paxos group 服务，有几种选择。最复杂的选择是与所有组的 leader 进行一轮通信，基于 LastTS() 协商 s_read。Spanner 当前实现了一个更简单的选择。客户端避免协商这一轮，只让其读取在 s_read = `TT.now().latest` 上执行（这可能会等待安全时间推进）。事务中的所有读取都可以发送到足够新的副本。

#### 4.2.3 Schema 变更事务

TrueTime 使 Spanner 能够支持原子 schema 变更。使用标准事务将不可行，因为参与者数量（数据库中组的数量）可能达数百万。Bigtable 在单个数据中心内支持原子 schema 变更，但其 schema 变更会阻塞所有操作。

Spanner 的 schema 变更事务是一种通常非阻塞的标准事务变体。第一，它被显式分配一个未来的时间戳，并在 prepare 阶段登记。因此，跨数千台服务器的 schema 变更可以在对其他并发活动干扰最小的情况下完成。第二，隐式依赖 schema 的读写会与任何在时间 t 登记的 schema 变更时间戳同步：如果它们的时间戳早于 t，则可以继续；如果其时间戳晚于 t，则必须阻塞在 schema 变更事务之后。没有 TrueTime，定义 schema 变更在 t 发生将毫无意义。

#### 4.2.4 改进

上面定义的 t_safe^TM 有一个弱点：单个已准备事务会阻止 t_safe 向前推进。结果，即使读取与该事务不冲突，也不会有读取能在更晚的时间戳上发生。这种伪冲突可以通过用一个从键范围到已准备事务时间戳的细粒度映射来扩充 t_safe^TM 来消除。这一信息可以存储在锁表中，锁表本来就已经把键范围映射到锁元数据。当读取到达时，它只需要对照与读取冲突的键范围的细粒度安全时间进行检查。

上面定义的 LastTS() 有类似的弱点：如果某个事务刚刚提交，一个不冲突的只读事务仍然必须被分配 s_read 以排在那个事务之后。结果读取的执行可能会被延迟。这一弱点可以类似地通过在锁表中用从键范围到提交时间戳的细粒度映射扩充 LastTS() 来弥补。（我们尚未实现这一优化。）当只读事务到达时，可以通过取该事务与之冲突的键范围的 LastTS() 最大值来分配其时间戳，除非存在冲突的已准备事务（可以从细粒度安全时间判断出来）。

上面定义的 t_safe^Paxos 有一个弱点：在没有 Paxos 写入时它无法推进。也就是说，在 t 上的一次快照读无法在最后写入发生在 t 之前的 Paxos group 上执行。Spanner 通过利用 leader 租约区间的不相交性来解决这个问题。每个 Paxos leader 通过维护一个未来写入时间戳将高于的阈值来推进 t_safe^Paxos：它维护一个从 Paxos 序列号 n 到可能分配给 Paxos 序列号 n + 1 的最小时间戳的映射 MinNextTS(n)。当副本已应用到序列号 n 时，它可以把 t_safe^Paxos 推进到 MinNextTS(n) − 1。单个 leader 很容易履行其 MinNextTS() 承诺。因为 MinNextTS() 承诺的时间戳位于 leader 的租约之内，不相交性不变式会在跨 leader 时强制这些 MinNextTS() 承诺。如果 leader 希望将 MinNextTS() 推进到其 leader 租约结束之后，它必须首先延长租约。注意，s_max 总是推进到 MinNextTS() 中的最高值，以保持不相交性。

默认情况下，leader 每 8 秒推进一次 MinNextTS() 值。因此，在没有已准备事务时，一个空闲 Paxos group 中健康的 slave 在最坏情况下可以服务时间戳超过 8 秒以上的读取。leader 也可以根据 slave 的请求按需推进 MinNextTS() 值。

## 5 评估

我们首先测量 Spanner 在复制、事务和可用性方面的性能。然后提供有关 TrueTime 行为的一些数据，以及我们第一个客户 F1 的案例研究。

### 5.1 微基准测试

表 3 给出了 Spanner 的一些微基准测试。这些测量是在分时共享的机器上取得的：每个 spanserver 运行在 4GB 内存和 4 核（AMD Barcelona 2200MHz）的调度单元上。客户端运行在单独的机器上。每个 zone 包含一个 spanserver。客户端和 zone 位于一组网络距离小于 1 毫秒的数据中心中。（这种布局应该很常见：大多数应用程序不需要把全部数据分布到全世界。）测试数据库创建时有 50 个 Paxos group 和 2500 个 directory。操作是对 4KB 数据进行的独立读写。所有读取都在一次压缩（compaction）之后从内存中提供，因此我们只测量 Spanner 调用栈的开销。此外，先进行了一轮不计量的读取以预热任何位置缓存。

| 副本数 | 延迟（毫秒）写 | 延迟（毫秒）只读事务 | 延迟（毫秒）快照读 | 吞吐量（Kops/sec）写 | 吞吐量（Kops/sec）只读事务 | 吞吐量（Kops/sec）快照读 |
| --- | --- | --- | --- | --- | --- | --- |
| 1D | 9.4±.6 | — | — | 4.0±.3 | — | — |
| 1 | 14.4±1.0 | 1.4±.1 | 1.3±.1 | 4.1±.05 | 10.9±.4 | 13.5±.1 |
| 3 | 13.9±.6 | 1.3±.1 | 1.2±.1 | 2.2±.5 | 13.8±3.2 | 38.5±.3 |
| 5 | 14.4±.4 | 1.4±.05 | 1.3±.04 | 2.8±.3 | 25.3±5.2 | 50.0±1.1 |

**表 3：操作微基准测试。10 次运行的平均值和标准差。1D 表示一个副本且禁用 commit wait。**

在延迟实验中，客户端发出的操作足够少，以避免在服务器处排队。从 1 副本实验来看，commit wait 约为 5 毫秒，Paxos 延迟约为 9 毫秒。随着副本数量增加，延迟大致保持不变且标准差更小，因为 Paxos 在组的副本之间并行执行。随着副本数量增加，达到法定数量所需延迟对某一个 slave 副本的慢速变得不那么敏感。

在吞吐量实验中，客户端发出足够多的操作以打满服务器的 CPU。快照读可以在任何足够新的副本上执行，因此其吞吐量几乎随副本数量线性增长。单读取的只读事务只在 leader 上执行，因为时间戳分配必须发生在 leader 处。只读事务吞吐量随副本数量增长，因为有效 spanserver 的数量增加了：在实验设置中，spanserver 数量等于副本数量，而 leader 在各 zone 之间随机分布。写入吞吐量也受益于相同的实验特点（这解释了从 3 个副本到 5 个副本吞吐量的增加），但随着副本数量增加，每次写入所需工作量线性增长，这一好处被抵消了。

表 4 表明两阶段提交可以扩展到合理数量的参与者：它总结了一组在 3 个 zone 上运行的实验，每个 zone 有 25 个 spanserver。扩展到 50 个参与者在平均值和第 99 百分位数方面都是合理的，延迟在 100 个参与者时开始明显上升。

| 参与者数 | 平均延迟（毫秒） | 第 99 百分位延迟（毫秒） |
| --- | --- | --- |
| 1 | 17.0 ±1.4 | 75.0 ±34.9 |
| 2 | 24.5 ±2.5 | 87.6 ±35.9 |
| 5 | 31.5 ±6.2 | 104.5 ±52.2 |
| 10 | 30.0 ±3.7 | 95.6 ±25.4 |
| 25 | 35.5 ±5.6 | 100.4 ±42.7 |
| 50 | 42.7 ±4.1 | 93.7 ±22.9 |
| 100 | 71.4 ±7.6 | 131.2 ±17.6 |
| 200 | 150.5 ±11.0 | 320.3 ±35.1 |

**表 4：两阶段提交的可扩展性。10 次运行的平均值和标准差。**

### 5.2 可用性

图 5 说明了在多个数据中心运行 Spanner 的可用性收益。它展示了在存在数据中心故障时关于吞吐量的三次实验结果，三次实验叠加在相同的时间尺度上。测试 universe 由 5 个 zone Z_i 组成，每个 zone 有 25 个 spanserver。测试数据库分片为 1250 个 Paxos group，100 个测试客户端以总计每秒 50K 次读取的速率不断发出非快照读取。所有 leader 都被显式放置在 Z₁ 中。每次测试进行到第 5 秒时，一个 zone 中的所有服务器被杀死：non-leader 杀死 Z₂；leader-hard 杀死 Z₁；leader-soft 杀死 Z₁，但会通知所有服务器应首先移交领导权。

杀死 Z₂ 对读吞吐量没有影响。杀死 Z₁ 但同时给 leader 时间将领导权移交给另一个 zone 只有很小的影响：吞吐量下降在图中不可见，但大约为 3–4%。另一方面，毫无预警地杀死 Z₁ 具有严重影响：完成率几乎降到 0。不过，随着 leader 重新选举，系统的吞吐量上升到大约每秒 100K 次读取，这是因为我们实验的两个特点：系统中有多余容量，并且操作在 leader 不可用期间排队。结果，系统吞吐量先上升，然后再次稳定在稳态速率。

我们还可以看到 Paxos leader 租约被设为 10 秒这一事实的影响。当我们杀死该 zone 时，各组的 leader 租约过期时间应该均匀分布在前 10 秒内。每个来自已死亡 leader 的租约过期后不久，就会选举一个新的 leader。大约在杀死时间之后 10 秒，所有组都有 leader，吞吐量恢复。更短的租约时间会减小服务器死亡对可用性的影响，但会需要更多的租约续期网络流量。我们正在设计和实现一种机制，在 leader 故障时让 slave 释放 Paxos leader 租约。

> **图 5｜杀死服务器对吞吐量的影响**（见原文 PDF 第 10 页）
>
> 横轴为 `Time in seconds`（0 到 20 秒），纵轴为 `Cumulative reads completed`（0 到 1.4M）。图中三条折线分别对应 `non-leader`（红色虚线带圆圈）、`leader-soft`（绿色虚线带圆圈）与 `leader-hard`（蓝色虚线带圆圈）。第 5 秒杀死节点后，`non-leader` 与 `leader-soft` 的累计完成读取几乎重合地继续上升；`leader-hard` 在 5–10 秒间明显变平、累计读取落后，约 10 秒后恢复增长。图内文字保留英文。

### 5.3 TrueTime

关于 TrueTime 必须回答两个问题：ε 是否真的是时钟不确定性的一个界，以及 ε 会变得多糟糕？对于前者，最严重的问题将是本地时钟漂移大于 200 微秒/秒：这会破坏 TrueTime 所做的假设。我们的机器统计数据显示，坏 CPU 的可能性是坏时钟的 6 倍。也就是说，相对于严重得多的硬件问题，时钟问题极其罕见。因此，我们相信 TrueTime 的实现与 Spanner 所依赖的任何其他软件一样可信。

图 6 展示了在相距最远 2200 公里的多个数据中心的数千台 spanserver 机器上采集的 TrueTime 数据。它绘制了 ε 的第 90、99 和 99.9 百分位数，采样时间为 timeslave 守护进程轮询 time master 之后立即。这种采样省略了由本地时钟不确定性导致的 ε 锯齿，因此测量的是 time master 不确定性（通常为 0）加上与 time master 的通信延迟。

> **图 6｜TrueTime ε 值的分布，在 timeslave 守护进程轮询 time master 之后立即采样**（见原文 PDF 第 11 页）
>
> 图分左右两个面板。左面板横轴为 `Date`（`Mar 29`、`Mar 30`、`Mar 31`、`Apr 1`），纵轴为 `Epsilon (ms)`（2 到 10），三条线分别标注 `99.9`、`99`、`90`，对应第 99.9、99、90 百分位数；`99.9` 曲线在 3 月底明显回落。右面板横轴为 `Date (April 13)`（`6AM`、`8AM`、`10AM`、`12PM`）与 `Epsilon (ms)`（1 到 6），显示 4 月 13 日约 1 小时的 ε 升高尖峰。图内文字保留英文。

数据表明，确定 ε 基础值的这两个因素通常不是问题。然而，可能存在显著的尾延迟问题导致更高的 ε 值。从 3 月 30 日开始的尾延迟降低是由于网络改进减少了瞬态网络链路拥塞。4 月 13 日约持续一小时的 ε 升高，是由于一个数据中心的两台 time master 因例行维护而关闭。我们继续调查并消除 TrueTime 尖峰的原因。

### 5.4 F1

Spanner 于 2011 年初开始在 F1 [35]（对 Google 广告后端的重写）中作为生产负载进行实验性评估。该后端最初基于一个被手工分片成许多片的 MySQL 数据库。未压缩数据集有数十 TB，与许多 NoSQL 实例相比很小，但已大到足以让分片 MySQL 遇到困难。MySQL 分片方案把每个客户及其所有相关数据分配给一个固定分片。这种布局使得可以按客户使用索引和复杂查询处理，但需要应用程序业务逻辑对分片有一定了解。随着客户数量及其数据增长，对这个收入关键数据库重新分片极为昂贵。最后一次重新分片耗费了两年多的高强度工作，涉及数十个团队的协调和测试以最小化风险。这一操作过于复杂，无法定期执行：结果，团队不得不通过把一些数据存储到外部 Bigtable 中来限制 MySQL 数据库的增长，这损害了事务行为以及跨所有数据查询的能力。

F1 团队选择 Spanner 有若干原因。第一，Spanner 消除了手工重新分片的需要。第二，Spanner 提供同步复制和自动故障转移。使用 MySQL 主从复制时，故障转移很困难，并存在数据丢失和停机的风险。第三，F1 需要强事务语义，这使得使用其他 NoSQL 系统不切实际。应用语义需要跨任意数据的事务以及一致性读取。F1 团队还需要其数据上的二级索引（因为 Spanner 尚未提供对二级索引的自动支持），并且能够使用 Spanner 事务实现他们自己的一致性全局索引。

现在所有应用写入默认都通过 F1 发送到 Spanner，而不是基于 MySQL 的应用栈。F1 在美国西海岸有 2 个副本，在东海岸有 3 个副本。这样选择副本站点是为了应对潜在重大自然灾害导致的停机，同时也是根据其前端站点的选择。据传闻，Spanner 的自动故障转移对他们来说几乎不可见。尽管过去几个月发生过计划外的集群故障，F1 团队最多只需要更新其数据库 schema，告诉 Spanner 优先把 Paxos leader 放在哪里，以使其靠近前端迁移到的位置。

Spanner 的时间戳语义使 F1 能够高效地维护根据数据库状态计算出的内存数据结构。F1 维护所有变更的逻辑历史日志，该日志作为每个事务的一部分写入 Spanner 本身。F1 在某个时间戳上拍摄数据的完整快照来初始化其数据结构，然后读取增量变更来更新它们。

表 5 说明了 F1 中每个 directory 的 fragment 数量分布。每个 directory 通常对应 F1 之上应用栈中的一个客户。绝大多数 directory（因而绝大多数客户）只包含 1 个 fragment，这意味着对客户数据的读写保证只发生在单个服务器上。fragment 数超过 100 的 directory 都是包含 F1 二级索引的表：对这类表超过几个 fragment 的写入极其罕见。F1 团队只在把未经调优的批量数据加载作为事务执行时见到过这种行为。

| # fragments | # directories |
| --- | --- |
| 1 | >100M |
| 2–4 | 341 |
| 5–9 | 5336 |
| 10–14 | 232 |
| 15–99 | 34 |
| 100–500 | 7 |

**表 5：F1 中 directory-fragment 数量的分布。**

表 6 展示了从 F1 服务器测量的 Spanner 操作延迟。东海岸数据中心的副本在选择 Paxos leader 时具有更高优先级。表中的数据是从这些数据中心中的 F1 服务器测量的。写延迟的大标准差是由锁冲突造成的相当肥的尾部。读延迟更大的标准差部分是因为 Paxos leader 分布在两个数据中心，其中只有一个数据中心拥有配备 SSD 的机器。此外，测量包含了来自两个数据中心的系统中的每一次读取：所读字节数的平均值和标准差分别约为 1.6KB 和 119KB。

| 操作 | 平均值 | 标准差 | 次数 |
| --- | --- | --- | --- |
| 所有读取 | 8.7 | 376.4 | 21.5B |
| 单站点提交 | 72.3 | 112.8 | 31.2M |
| 多站点提交 | 103.0 | 52.2 | 32.1M |

**表 6：在 24 小时内测量的 F1 感知到的操作延迟（毫秒）。**

## 6 相关工作

跨数据中心的一致性复制作为存储服务，已经由 Megastore [5] 和 DynamoDB [3] 提供。DynamoDB 提供键值接口，并且只在一个区域内部复制。Spanner 遵循 Megastore 提供半关系数据模型，甚至采用相似的 schema 语言。Megastore 没有达到高性能。它分层构建在 Bigtable 之上，后者带来很高的通信成本。它也不支持长生命周期的 leader：多个副本可以发起写入。来自不同副本的所有写入必然在 Paxos 协议中冲突，即使它们在逻辑上不冲突：在一个 Paxos group 上，吞吐量在每秒几次写入时就崩溃。Spanner 提供更高的性能、通用事务和外部一致性。

Pavlo 等人 [31] 比较了数据库和 MapReduce [12] 的性能。他们指出其他一些探索在分布式键值存储之上分层构建数据库功能的工作 [1, 4, 7, 41] 是两个世界正在融合的证据。我们同意这一结论，但进一步展示整合多个层次有其优势：例如，把并发控制与复制整合在一起降低了 Spanner 中 commit wait 的成本。

在复制存储之上分层构建事务的概念至少可以追溯到 Gifford 的博士论文 [16]。Scatter [17] 是一个较新的基于 DHT 的键值存储，它在一致性复制之上分层构建事务。Spanner 专注于提供比 Scatter 更高层的接口。Gray 和 Lamport [18] 描述了一种基于 Paxos 的非阻塞提交协议。他们的协议比两阶段提交带来更多的消息开销，这会加重在广泛分布的组之间提交的成本。Walter [36] 提供了快照隔离的一个变体，它适用于单个数据中心内部，但不能跨数据中心。相比之下，我们的只读事务提供更自然的语义，因为我们支持所有操作的外部一致性。

最近有大量关于降低或消除锁开销的工作。Calvin [40] 消除了并发控制：它预先分配时间戳，然后按时间戳顺序执行事务。H-Store [39] 和 Granola [11] 各自支持自己的事务类型分类，其中一些可以避免加锁。这些系统都没有提供外部一致性。Spanner 通过提供对快照隔离的支持来解决争用问题。

VoltDB [42] 是一个分片的内存数据库，支持跨广域的主从复制以用于灾难恢复，但不支持更通用的复制配置。它是所谓 NewSQL 的一个例子，NewSQL 是市场推动支持可扩展 SQL 的一种趋势 [38]。许多商业数据库实现了过去时间点读取，例如 MarkLogic [26] 和 Oracle 的 Total Recall [30]。Lomet 和 Li [24] 描述了这类时态数据库的一种实现策略。

Farsite 相对于受信任的时钟参考推导了时钟不确定性的界限（比 TrueTime 宽松得多）[13]：Farsite 中的服务器租约以与 Spanner 维护 Paxos 租约相同的方式维护。松同步时钟在先前的工作中已被用于并发控制目的 [2, 23]。我们已经展示 TrueTime 让人能够跨一组 Paxos 状态机推理全局时间。

## 7 未来工作

过去一年我们大部分时间都在与 F1 团队合作，把 Google 的广告后端从 MySQL 迁移到 Spanner。我们正在积极改进其监控和支持工具，并调优其性能。此外，我们一直在改进备份/恢复系统的功能和性能。我们当前正在实现 Spanner schema 语言、二级索引的自动维护，以及基于负载的自动重新分片。更长远来看，我们计划研究几个功能。乐观地并行执行读取可能是一个值得追求的策略，但初步实验表明正确的实现并不简单。此外，我们计划最终支持直接修改 Paxos 配置 [22, 34]。

鉴于我们预期许多应用程序会把数据复制到彼此相对较近的多个数据中心，TrueTime 的 ε 可能会显著影响性能。我们没有看到将 ε 降低到 1 毫秒以下存在不可逾越的障碍。time master 查询间隔可以缩短，更好的时钟晶体也相对便宜。time master 查询延迟可以通过改进的网络技术降低，或者甚至通过其他时间分发技术避免。

最后，还有一些明显的改进领域。尽管 Spanner 在节点数量上可扩展，但节点本地数据结构在复杂 SQL 查询上性能相对较差，因为它们是为简单键值访问设计的。数据库文献中的算法和数据结构可以大幅提升单节点性能。第二，随客户端负载变化而自动在数据中心之间移动数据长期以来一直是我们的目标，但要使这一目标有效，我们还需要以自动化、协调的方式在数据中心之间移动客户端应用程序进程的能力。移动进程提出了更困难的问题：管理数据中心之间的资源获取与分配。

## 8 结论

总结来说，Spanner 结合并扩展了两个研究社区的思想：来自数据库社区的熟悉、易用的半关系接口、事务和基于 SQL 的查询语言；来自系统社区的可扩展性、自动分片、容错、一致性复制、外部一致性和广域分布。自 Spanner 诞生以来，我们花了 5 年多时间迭代到当前的设计和实现。这一漫长迭代阶段的部分原因是我们缓慢地意识到 Spanner 应该做的不仅仅是解决全球复制命名空间的问题，还应该关注 Bigtable 缺少的数据库功能。

我们设计的一个方面格外突出：Spanner 功能集合的关键支点是 TrueTime。我们已经展示，在时间 API 中把时钟不确定性具体化，使得构建具有更强时间语义的分布式系统成为可能。此外，随着底层系统对时钟不确定性强制更紧的界限，更强语义的开销会下降。作为一个社区，我们在设计分布式算法时不应再依赖松同步时钟和弱时间 API。

## 致谢

许多人帮助改进了这篇论文：我们的 shepherd Jon Howell，他做得远超其职责；匿名审稿人；以及许多 Google 同事：Atul Adya、Fay Chang、Frank Dabek、Sean Dorward、Bob Gruber、David Held、Nick Kline、Alex Thomson 和 Joel Wein。我们的管理层对我们的工作以及发表这篇论文给予了非常支持：Aristotle Balogh、Bill Coughran、Urs Hölzle、Doron Meyer、Cos Nicolaou、Kathy Polizzi、Sridhar Ramaswany 和 Shivakumar Venkataraman。

我们建立在 Bigtable 和 Megastore 团队的工作之上。F1 团队，尤其是 Jeff Shute，在开发我们的数据模型过程中与我们紧密合作，并在追踪性能和正确性缺陷方面提供了巨大帮助。Platforms 团队，尤其是 Luiz Barroso 和 Bob Felderman，帮助实现了 TrueTime。最后，许多 Google 同事曾经在我们的团队中：Ken Ashcraft、Paul Cychosz、Krzysztof Ostrowski、Amir Voskoboynik、Matthew Weaver、Theo Vassilakis 和 Eric Veach；或者最近加入了我们的团队：Nathan Bales、Adam Beberg、Vadim Borisov、Ken Chen、Brian Cooper、Cian Cullinan、Robert-Jan Huijsman、Milind Joshi、Andrey Khorlin、Dawid Kuroczko、Laramie Leavitt、Eric Li、Mike Mammarella、Sunil Mushran、Simon Nielsen、Ovidiu Platon、Ananth Shrinivas、Vadim Suvorov 和 Marcel van der Holst。

## 参考文献

[1] Azza Abouzeid et al. “HadoopDB: an architectural hybrid of MapReduce and DBMS technologies for analytical workloads”. Proc. of VLDB. 2009, pp. 922–933.

[2] A. Adya et al. “Efficient optimistic concurrency control using loosely synchronized clocks”. Proc. of SIGMOD. 1995, pp. 23–34.

[3] Amazon. Amazon DynamoDB. 2012.

[4] Michael Armbrust et al. “PIQL: Success-Tolerant Query Processing in the Cloud”. Proc. of VLDB. 2011, pp. 181–192.

[5] Jason Baker et al. “Megastore: Providing Scalable, Highly Available Storage for Interactive Services”. Proc. of CIDR. 2011, pp. 223–234.

[6] Hal Berenson et al. “A critique of ANSI SQL isolation levels”. Proc. of SIGMOD. 1995, pp. 1–10.

[7] Matthias Brantner et al. “Building a database on S3”. Proc. of SIGMOD. 2008, pp. 251–264.

[8] A. Chan and R. Gray. “Implementing Distributed Read-Only Transactions”. IEEE TOSE SE-11.2 (Feb. 1985), pp. 205–212.

[9] Fay Chang et al. “Bigtable: A Distributed Storage System for Structured Data”. ACM TOCS 26.2 (June 2008), 4:1–4:26.

[10] Brian F. Cooper et al. “PNUTS: Yahoo!’s hosted data serving platform”. Proc. of VLDB. 2008, pp. 1277–1288.

[11] James Cowling and Barbara Liskov. “Granola: Low-Overhead Distributed Transaction Coordination”. Proc. of USENIX ATC. 2012, pp. 223–236.

[12] Jeffrey Dean and Sanjay Ghemawat. “MapReduce: a flexible data processing tool”. CACM 53.1 (Jan. 2010), pp. 72–77.

[13] John Douceur and Jon Howell. Scalable Byzantine-Fault-Quantifying Clock Synchronization. Tech. rep. MSR-TR-2003-67. MS Research, 2003.

[14] John R. Douceur and Jon Howell. “Distributed directory service in the Farsite file system”. Proc. of OSDI. 2006, pp. 321–334.

[15] Sanjay Ghemawat, Howard Gobioff, and Shun-Tak Leung. “The Google file system”. Proc. of SOSP. Dec. 2003, pp. 29–43.

[16] David K. Gifford. Information Storage in a Decentralized Computer System. Tech. rep. CSL-81-8. PhD dissertation. Xerox PARC, July 1982.

[17] Lisa Glendenning et al. “Scalable consistency in Scatter”. Proc. of SOSP. 2011.

[18] Jim Gray and Leslie Lamport. “Consensus on transaction commit”. ACM TODS 31.1 (Mar. 2006), pp. 133–160.

[19] Pat Helland. “Life beyond Distributed Transactions: an Apostate’s Opinion”. Proc. of CIDR. 2007, pp. 132–141.

[20] Maurice P. Herlihy and Jeannette M. Wing. “Linearizability: a correctness condition for concurrent objects”. ACM TOPLAS 12.3 (July 1990), pp. 463–492.

[21] Leslie Lamport. “The part-time parliament”. ACM TOCS 16.2 (May 1998), pp. 133–169.

[22] Leslie Lamport, Dahlia Malkhi, and Lidong Zhou. “Reconfiguring a state machine”. SIGACT News 41.1 (Mar. 2010), pp. 63–73.

[23] Barbara Liskov. “Practical uses of synchronized clocks in distributed systems”. Distrib. Comput. 6.4 (July 1993), pp. 211–219.

[24] David B. Lomet and Feifei Li. “Improving Transaction-Time DBMS Performance and Functionality”. Proc. of ICDE (2009), pp. 581–591.

[25] Jacob R. Lorch et al. “The SMART way to migrate replicated stateful services”. Proc. of EuroSys. 2006, pp. 103–115.

[26] MarkLogic. MarkLogic 5 Product Documentation. 2012.

[27] Keith Marzullo and Susan Owicki. “Maintaining the time in a distributed system”. Proc. of PODC. 1983, pp. 295–305.

[28] Sergey Melnik et al. “Dremel: Interactive Analysis of Web-Scale Datasets”. Proc. of VLDB. 2010, pp. 330–339.

[29] D.L. Mills. Time synchronization in DCNET hosts. Internet Project Report IEN–173. COMSAT Laboratories, Feb. 1981.

[30] Oracle. Oracle Total Recall. 2012.

[31] Andrew Pavlo et al. “A comparison of approaches to large-scale data analysis”. Proc. of SIGMOD. 2009, pp. 165–178.

[32] Daniel Peng and Frank Dabek. “Large-scale incremental processing using distributed transactions and notifications”. Proc. of OSDI. 2010, pp. 1–15.

[33] Daniel J. Rosenkrantz, Richard E. Stearns, and Philip M. Lewis II. “System level concurrency control for distributed database systems”. ACM TODS 3.2 (June 1978), pp. 178–198.

[34] Alexander Shraer et al. “Dynamic Reconfiguration of Primary/Backup Clusters”. Proc. of USENIX ATC. 2012, pp. 425–438.

[35] Jeff Shute et al. “F1 — The Fault-Tolerant Distributed RDBMS Supporting Google’s Ad Business”. Proc. of SIGMOD. May 2012, pp. 777–778.

[36] Yair Sovran et al. “Transactional storage for geo-replicated systems”. Proc. of SOSP. 2011, pp. 385–400.

[37] Michael Stonebraker. Why Enterprises Are Uninterested in NoSQL. 2010.

[38] Michael Stonebraker. Six SQL Urban Myths. 2010.

[39] Michael Stonebraker et al. “The end of an architectural era: (it’s time for a complete rewrite)”. Proc. of VLDB. 2007, pp. 1150–1160.

[40] Alexander Thomson et al. “Calvin: Fast Distributed Transactions for Partitioned Database Systems”. Proc. of SIGMOD. 2012, pp. 1–12.

[41] Ashish Thusoo et al. “Hive — A Petabyte Scale Data Warehouse Using Hadoop”. Proc. of ICDE. 2010, pp. 996–1005.

[42] VoltDB. VoltDB Resources. 2012.

## 附录 A　Paxos Leader 租约管理

确保 Paxos leader 租约区间不相交的最简单方法，是让 leader 在每次要延长租约时，对租约区间发起一次同步 Paxos 写入。后继 leader 会读取该区间并等到该区间过去。

TrueTime 可以在没有这些额外日志写入的情况下用来确保不相交性。潜在的第 i 个 leader 为来自副本 r 的租约投票开始保持一个下界 v_{i,r}^leader = `TT.now().earliest`，它在 e_{i,r}^send（定义为 leader 发送租约请求的时刻）之前计算。每个副本 r 在事件 e_{i,r}^grant 授予租约，该事件发生在 e_{i,r}^receive（副本收到租约请求的时刻）之后；租约在 t_{i,r}^end = `TT.now().latest` + 10 结束，该值在 e_{i,r}^receive 之后计算。副本 r 遵守单票规则：在 `TT.after(t_{i,r}^end)` 为 true 之前，它不会授予另一张租约投票。为了在 r 的不同化身（incarnation）之间强制这一规则，Spanner 会在授予租约的副本处、授予租约之前记录一次租约投票；这次日志写入可以搭载在现有的 Paxos 协议日志写入上。

当第 i 个 leader 收到法定数量的投票（事件 e_i^quorum）时，它计算其租约区间为 lease_i = [`TT.now().latest`, min_r(v_{i,r}^leader) + 10]。当 `TT.before(min_r(v_{i,r}^leader) + 10)` 为 false 时，该租约在 leader 处被视为已过期。为证明不相交性，我们利用如下事实：第 i 个和第 (i + 1) 个 leader 的法定集合中必须有一个共同副本。称该副本为 r0。证明：

```
lease_i.end = min_r(v_{i,r}^leader) + 10                 （根据定义）
min_r(v_{i,r}^leader) + 10 ≤ v_{i,r0}^leader + 10        （最小值）
v_{i,r0}^leader + 10 ≤ t_abs(e_{i,r0}^send) + 10         （根据定义）
t_abs(e_{i,r0}^send) + 10 ≤ t_abs(e_{i,r0}^receive) + 10 （因果性）
t_abs(e_{i,r0}^receive) + 10 ≤ t_{i,r0}^end              （根据定义）
t_{i,r0}^end < t_abs(e_{i+1,r0}^grant)                   （单票规则）
t_abs(e_{i+1,r0}^grant) ≤ t_abs(e_{i+1}^quorum)          （因果性）
t_abs(e_{i+1}^quorum) ≤ lease_{i+1}.start                （根据定义）
```
