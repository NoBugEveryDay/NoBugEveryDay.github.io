---
title: "SC26 论文解读：HCCL——Meta 自研加速器的集合通信库"
date: 2026-12-04T14:00
slug: hccl-mtia-collectives
categories: [论文研读]
tags: [集合通信, 加速器, Meta, HCCL, 高性能计算, 深度学习, 推荐系统, 分布式训练]
description: "Meta 为自研加速器 MTIA 300 打造集合通信库 HCCL：片上消息引擎与近内存计算完全卸载，机架内带宽 940 GB/s，重叠计算损失不足 0.5%，推理侧集合延迟压到 6 µs 以内。"
---

在互联网规模的推荐与排序系统里，一张看不见的账单每天都在上涨：通信。这篇 SC26 论文《HCCL: Collective Communication for Meta Training and Inference Accelerators》给出的解法相当“硬核”——把集合通信整个搬进芯片里。Meta 为自研加速器 MTIA 300 配套的集合通信库 HCCL，借助片上专用的消息引擎（Message Engine，ME）与近内存计算（Near-Memory Compute，NMC）单元，把集合操作完全从计算阵列上卸载掉，并用一套“编译式通信模型”让主机一次生成整套通信子图、交给硬件自主执行。落到数字上：机架内集合通信带宽最高 940 GB/s，通信与计算重叠时计算吞吐损失不到 0.5%，推理侧集合延迟被压到 6 µs 以内——三个指标分别对应训练带宽、重叠效率与推理延迟，正是这篇论文对“通信不再是配角”的回答。

<!-- more -->

<style>
  .post-body .sc047-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc047-tbl { overflow-x: auto; }

  .sc047-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc047-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc047-notice::before { color: #d9a545; } }
  .sc047-notice p { margin: 0.35rem 0; }

  .sc047-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc047-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc047-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc047-toc li { margin: 0.15rem 0; }
  .sc047-toc a { color: var(--accent); text-decoration: none; }

  .sc047-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc047-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc047-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc047-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc047-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc047-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc047-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc047-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc047-fig .sc047-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc047-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc047-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc047-key::before { color: var(--accent); } }
  .sc047-key p { margin: 0.3rem 0; }

  .sc047-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc047-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc047-school p { margin: 0.3rem 0; }

  .sc047-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc047-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .post-title { word-break: keep-all; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="sc047-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>HCCL: Collective Communication for Meta Training and Inference Accelerators</em>（Wesley Bland 等，Meta Platforms，SC ’26；中文可译《HCCL：面向 Meta 训练与推理加速器的集合通信》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc047-toc">
  <ol>
    <li><a href="#sc047-bg">问题背景</a></li>
    <li><a href="#sc047-limit">现有方法的局限性</a></li>
    <li><a href="#sc047-method">技术创新点</a></li>
    <li><a href="#sc047-exp">实验解读</a></li>
    <li><a href="#sc047-end">小结</a></li>
    <li><a href="#sc047-authors">作者与团队</a></li>
    <li><a href="#sc047-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc047-stats">
  <div class="sc047-stat"><b>940 GB/s</b><span>机架内集合通信带宽</span></div>
  <div class="sc047-stat"><b>&lt; 0.5%</b><span>重叠时计算吞吐损失</span></div>
  <div class="sc047-stat"><b>&lt; 6 µs</b><span>推理侧集合延迟</span></div>
  <div class="sc047-stat"><b>2.8 TB/s</b><span>NMC 归约聚合带宽</span></div>
  <div class="sc047-stat"><b>1 TB/s</b><span>聚合 NIC 带宽（可扩至 1.2）</span></div>
  <div class="sc047-stat"><b>16 个</b><span>片上消息引擎（ME）</span></div>
</div>

<h2 id="sc047-bg">一、问题背景：推荐系统把通信逼成了主角</h2>

<p>这篇论文的出发点不是通用 HPC，而是 Meta 最核心的一类负载——<span style="white-space:nowrap">排序与推荐</span>（ranking and recommendation）模型。论文开篇就交代：这类模型服务着数十亿用户，特点是超大的<span style="white-space:nowrap">嵌入表</span>（embedding table）、以 AllToAllv 为主导的不规则通信模式，以及要把训练扩展到成百上千个加速器的硬需求（§I）。随着模型复杂度一路走高，通信占训练总时间的比例越来越大，<span style="white-space:nowrap">集合通信</span>库的效率于是从"细节"上升为端到端性能的"一等大事"（§I）。</p>

<p>为此 Meta 走了自研芯片这条路，推出了 MTIA 芯片家族。MTIA 300 是这个系列的第三代，也是第一款把后端网络直接集成到芯片封装上的芯片（§I）。这个"集成"动作是整个故事的地基：传统的 GPU-NIC 架构里，数据要穿过"主机—设备—网卡"这条链，而 MTIA 300 把网卡（RDMA NIC）直接做进封装，从而让一种全新的集合通信范式成为可能——把整个集合操作卸载给加速器上的专用硬件，而不是像 NCCL、RCCL 那样当成一个跑在计算阵列上的设备内核来执行（§I）。</p>

<p>这里顺带点出一个容易忽略的分工前提：MTIA 300 是为推荐模型"量身定制"的，它刻意把资源天平偏向<span style="white-space:nowrap">高带宽内存</span>（HBM）与网络，而不是 FLOPS（§II-A）。也就是说，这块芯片从一开始就不是要跟通用 GPU 拼算力，而是要在"数据搬得动、通信跑得快"这件事上做到极致。理解了这一点，HCCL 的种种设计选择就有了统一的逻辑。</p>

<figure class="sc047-fig">
  <img src="/assets/sc26comm/047/fig01-package.png" alt="原论文 Fig.1 MTIA 300 封装架构图" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：MTIA 300 芯片封装的高层视图，包含计算 chiplet（12×6 PE 阵列与 96 MB SRAM/cache）、两个网络 chiplet（各含 6 个 800 Gb/s 的 RDMA NIC）与 HBM3 内存，后端网络直接集成在封装上。它说明：网络与内存被"焊"在同一颗芯片上，是后续"完全卸载集合通信"的硬件前提。<span class="sc047-src">图源：Bland et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc047-limit">二、现有方法的局限性：通信不该抢算力</h2>

<p>在 HCCL 之前，集合通信库的主流做法各有各的短板，论文在相关工作中逐一对照（§VI）。最直接的对比对象是 NVIDIA 的 NCCL：它采用<span style="white-space:nowrap">内核式</span>执行模型，把集合算法做成常驻 GPU 内核，通过 GPUDirect RDMA 直接向网卡投递工作请求。问题在于，这种方式把集合执行绑定到了 GPU 的计算资源上——跑 NCCL 内核的那些流多处理器（SM）在通信期间无法为应用算力所用；NCCL 用"只占少量 SM"来缓解，但算力与通信资源的耦合始终存在（§VI）。AMD 的 RCCL 与 Intel 的 oneCCL 走的也是同一套路，只是各自适配 Infinity Fabric、Gaudi 等不同互连（§VI）。</p>

<p>NVIDIA 也尝试过把集合操作从 SM 上搬走，但都"搬到了芯片外面"：SHARP 在 InfiniBand 交换机上做网内归约，BlueField DPU 则在与网卡同址的可编程网络处理器上跑通信逻辑（§VI）。它们和 HCCL 的<span style="white-space:nowrap">消息引擎</span>有共同的目标——减少通信对算力的占用，但关键区别是：SHARP 与 BlueField 都在加速器之外，需要穿越 PCIe 或主机接口；而 HCCL 的卸载引擎直接集成在芯片封装上，操作的是加速器本地内存（§VI）。</p>

<p>再往前看，MPI 生态（MPICH、Open MPI）语义完备、久经优化，但本质上是为 CPU 通信设计的，并不天然理解加速器的内存层级与设备侧执行模型（§VI）。微软的 MSCCL / MSCCLang 走编译器驱动路线，让用户把集合算法写成程序再编译下沉，与 HCCL 的"编译式通信"哲学相似，但目标仍是 GPU 内核，而非专用消息引擎（§VI）。</p>

<p>一句话概括这一节的结论：<strong>要么让通信抢走算力（内核式），要么把卸载放到芯片之外、多绕一层 PCIe（SHARP/DPU）</strong>。HCCL 要填的空缺，就是"片上、专用、彻底卸载"这三个词同时成立。</p>

<h2 id="sc047-method">三、技术创新点：片上卸载 + 编译式通信</h2>

<p>论文的核心贡献可以拆成两层：一层是硬件，一层是软件，两者是"共生"设计出来的（co-design）。硬件侧的关键词是<span style="white-space:nowrap">消息引擎</span>（ME）与<span style="white-space:nowrap">近内存计算</span>（NMC）；软件侧的关键词是<span style="white-space:nowrap">编译式通信模型</span>（compiled communication model）。</p>

<p><strong>硬件：一套专为集合操作打造的"通信副脑"。</strong>MTIA 300 上有两组、共 16 个消息引擎（ME），每个 ME 内部又分成三块（§II-A2）：一块 RISC-V 通信核 CPU-M，负责把主机交来的子图展开成工作队列元素（WQE）并调度；一块 NIC 接口，负责把 WQE 路由到正确网卡的 Express Doorbell；以及一块<span style="white-space:nowrap">近内存计算</span>单元 NMC，专门在缓冲上做"复制与求和"这类归约运算（如 S = A + B）。NMC 是这套设计的隐藏功臣：每个 NMC 每周期能处理 128 B，全部开动时聚合到 <strong>2.8 TB/s</strong>，是聚合 I/O 带宽的两倍多，足以在归约类集合操作（AllReduce、ReduceScatter）中维持线速（§II-A2）。</p>

<p>两个硬件细节值得单独提。一是 <strong>Express Doorbell</strong>：传统 RDMA 要先把 WQE 写进队列、再敲门铃让网卡去读，而 Express Doorbell 把"写 WQE"这个动作本身当成门铃，省掉了网卡从外部队列读 WQE 的那一次读取，显著压低启动延迟（§II-A3）。二是<span style="white-space:nowrap">非对称</span>的 scale-up/scale-out 网络：每颗 MTIA 300 的 12 个网卡可以按需接到 scale-up 或 scale-out 交换机，初始配置 2 个走 scale-out、8 个走 scale-up，共 <strong>1 TB/s</strong> 聚合带宽，还有 2 个网卡留作弹性扩容、可推到 1.2 TB/s（§II-A3）。</p>

<div class="sc047-school">
<p><strong>编译式通信模型是什么。</strong>传统的集合库是在"执行时才现算"：每次 AllReduce 都要在主机或设备上临时构造要发哪些消息、按什么顺序、等什么依赖。HCCL 反其道而行——主机在通信开始前，就把一个集合操作"编译"成一份完整的描述：一个工作包（work packet）拆成若干子图（subgraph），每个子图是一串 WQE，WQE 之间还带依赖关系（Fence / Sync / WQE Sync / Receive Sync / Send Sync 五种，以及只含依赖的 NOOP）。这些子图随后被分发给 16 个 ME 自主执行，计算阵列完全不参与（§III-B2）。本质上，它把"通信怎么走"从运行期搬到了编译期，为的是换取确定性与彻底卸载。</p>
</div>

<p><strong>软件：一套能"拼积木"的编译式数据通路。</strong>HCCL 的控制通路用标准 RDMA verbs 按需建 QP、注册内存区；数据通路则把 PyTorch 交来的通信语义翻译成硬件指令（§III-B）。其中动态 QP 管理在 HCCL 里还有一个额外作用：Express Doorbell 限制了系统能支持的 QP 总数，所以复用空闲 QP、压低单个集合所需的 QP 数量变得重要（§III-B1）。为了避免"收方未就绪"（RNR）引发的退避重传，HCCL 还设计了 SendSync 协议，让发送方在投递 SEND 前先等一个信号（§III-B2）。</p>

<figure class="sc047-fig">
  <img src="/assets/sc26comm/047/fig04-subgraph.png" alt="原论文 Fig.4 CPU-C 到 CPU-M 的工作映射示意" loading="lazy">
  <figcaption>图 2（原论文 Fig. 4）：编译式通信模型里"工作包 → 子图 → WQE → 消息引擎"的映射示意：控制核 CPU-C 把一个工作包拆成多个子图，分发给不同的消息引擎（ME）并行执行，子图内是一串带依赖关系的 WQE（Send / Recv / Reduce 等）。它说明：主机一次"编译"出整套通信描述，ME 拿到后自主执行，这是 HCCL 区别于内核式集合库的根本设计。<span class="sc047-src">图源：Bland et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>优化：训练吃满带宽，推理抠掉延迟。</strong>训练侧主打<span style="white-space:nowrap">并行消息引擎</span>：16 个 ME 让一个集合被拆成多个子图并行执行，例如一个 AllReduce 环形算法可以切分成多条 ring、数据分摊到不同子图上，从而最大化注入速率（§IV-A）。推理侧则有三板斧（§IV-B）：一是<span style="white-space:nowrap">单边通信</span>，让 PE 直接经 Express Doorbell 投递 WQE、由 ME 统一管理完成计数，省掉"每个 WQE 都走一遍子图调度"的开销；二是<span style="white-space:nowrap">设备常驻集合</span> AllToAllvDynamic，把元数据的最终落点指到设备内存，避免主机往返；三是<span style="white-space:nowrap">设备触发集合</span>，给集合挂一个比较器与一个内存地址，集合提前调度但"卡住"，直到前一个计算内核写完信号才真正开始，从而在图模式下保住"单个内核启动"、免去图断裂带来的调度开销（§IV-B3）。</p>

<div class="sc047-key"><p>一句话记住：HCCL 不是"把 NCCL 移植到新芯片"，而是借 MTIA 300 把网络集成进封装的机会，重写了集合通信的范式——通信从"跑在算力上的内核"变成"跑在专用副脑上的编译程序"，算力因此被完整地还给了应用。</p></div>

<h2 id="sc047-exp">四、实验解读：带宽、重叠、延迟三张成绩单</h2>

<p>评测平台的配置是：MTIA 300 加速器 + AMD EPYC 9334（32 核）主机（§V）。论文先做负载分析定方向：两个真实训练负载（40 卡与 256 卡规模）的集合调用分布显示，中到大尺寸的 AllToAllv（每次 batch 的嵌入交换）、AllReduce（反向传播的梯度累加）与 AllGather（损失优化器）占据主导（§V-A，Fig. 7、Fig. 8），于是这些操作成为优化与基准测试的重心。</p>

<p><strong>第一张成绩单：带宽。</strong>端到端测试在 4 到 128 卡规模、1 KB 到 2 GB 消息区间扫描了三种集合（§V-D，Fig. 11）。理论上 scale-up 有 800 GB/s、scale-out 有 200 GB/s、合计 1 TB/s；实测中，停留在单个 scale-up 域内的集合能冲到 <strong>940 GB/s</strong>。一旦集合跨出机架（rack），带宽就向 scale-out 上限靠拢——例如 32 卡的 AllToAllv 有 50% 的数据要流出机架。论文用<span style="white-space:nowrap">拓扑感知</span>的算法选择来平衡 scale-up 与 scale-out 的使用，最亮眼的一笔是 AllGather 在 128 卡规模仍拿到 <strong>838 GB/s</strong>，靠的是"把数据交换尽量留在超配的 scale-up 带宽里、少走 scale-out"（§V-D）。</p>

<figure class="sc047-fig">
  <img src="/assets/sc26comm/047/fig11-bw.png" alt="原论文 Fig.11 端到端带宽扫描" loading="lazy">
  <figcaption>图 3（原论文 Fig. 11）：HCCL 端到端带宽扫描，覆盖 AllToAllv / AllGather / AllReduce 三种集合、4 到 128 卡规模与 1 KB 到 2 GB 消息大小。单个 scale-up 域内的集合最高约 940 GB/s，接近 1 TB/s 理论带宽；跨机架时带宽随流出机架的数据比例下降。它说明：HCCL 的专用卸载通路足以打满系统带宽，拓扑感知算法让超配的 scale-up 带宽物尽其用。<span class="sc047-src">图源：Bland et al., SC ’26, © IEEE（原论文 Fig. 11），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>第二张成绩单：重叠。</strong>"卸载"最直接的收益体现在通信与计算重叠上。论文用 PARAM 基准，在 16 卡机架上让一个打满计算阵列的大 GEMM 与 100 个背靠背集合在并行流上同时跑（§V-E，Fig. 12）。结果是 GEMM 吞吐最多只波动 1 TFlop、约 <strong>0.5%</strong>，而集合带宽与"没有后台计算"时几乎一致。这点微小的下降被归因于网卡并发访存带来的 HBM 占用升高，而非算力被抢（§V-E）。这与内核式方案形成鲜明对照：如果通信跑在 SM 上，重叠起来就是此消彼长的零和游戏。</p>

<p><strong>第三张成绩单：推理延迟。</strong>推理侧关注的是小规模、小消息、延迟敏感的场景（§IV-B）。论文实测 PE 直接投递 WQE 的静态开销约 <strong>450 ns</strong>（§V-F1，Fig. 13）；设备触发集合则用一个生动的例子说明收益：一个 AllToAllvDynamic 在 trace 上显示执行了 123 µs，但在计算流上实际只占 31 µs，其余时间都在"等前一个计算内核就绪"里被重叠掉了（§V-F2，Fig. 15）。最终，PE 上实现的 AllReduce 与 AllToAllv 内核在 scale-up 域内拿到了 <strong>sub-6 µs</strong> 的集合执行延迟（§V-F3，Fig. 16）。</p>

<figure class="sc047-fig">
  <img src="/assets/sc26comm/047/fig16-put.png" alt="原论文 Fig.16 PUT 式集合内核性能" loading="lazy">
  <figcaption>图 4（原论文 Fig. 16）：基于 PUT（单边写）的集合内核端到端性能，在 scale-up 域内 8 卡与 16 卡规模、4 KB 到 64 MB 消息区间扫描 AllToAllv 与 AllReduce。两种集合都拿到了 6 µs 以内的执行延迟，AllReduce 因多了归约同步略高于 AllToAllv。它说明：绕过 ME 调度、由 PE 直接单边写，能把推理侧的集合延迟压到微秒级。<span class="sc047-src">图源：Bland et al., SC ’26, © IEEE（原论文 Fig. 16），中文说明由本文整理。</span></figcaption>
</figure>

<p>作者也把话说得克制。控制核 CPU-C 的调度开销并不免费：论文用微基准拆出一次集合调用的静态开销——主机到设备拷贝 <strong>17.1 ± 0.3 µs</strong>、事件处理 3.6 ± 0.1 µs、CPU-C 派发 2.9 ± 0.1 µs、CPU-M 执行 1.1 ± 0.1 µs（§V-C，Fig. 10）；事件计时器在真实负载里会引入约 6 µs 的非可忽略开销。好在这些在训练里能被流水线隐藏，推理侧则靠设备触发/常驻等设计绕开。另一个坦白是横向对比：从先前工作 [18] 的 Fig. 17 看，MTIA 300 相对 H100 的优势集中在"16 卡以上"或"消息大于 16 MB"时（归功于更大的 scale-up 域与 2.2× 的 scale-up 带宽），而在小消息上，H100 配 NCCL 目前仍略胜一筹（§VI）。这说明 HCCL 的强项在于"大而快"，小消息的延迟仍有追赶空间——但 sub-6 µs 的推理路径已经朝这个方向迈出了一步。</p>

<h2 id="sc047-end">小结</h2>

<p>这篇论文讲的是一个"范式切换"的故事：当通信成为推荐系统训练的第一等成本，与其在既有内核式方案上修修补补，不如借"芯片内集成网络"的东风，把集合通信彻底卸载到专用的<span style="white-space:nowrap">消息引擎</span>与<span style="white-space:nowrap">近内存计算</span>上，再用<span style="white-space:nowrap">编译式通信模型</span>把通信从"运行时现算"变成"编译期定型"。三张成绩单——940 GB/s 的机架内带宽、不足 0.5% 的重叠损耗、sub-6 µs 的推理延迟——分别证明了这套设计的带宽、卸载与延迟价值。</p>

<p>更值得留意的是它的方法论姿态：HCCL 是与芯片硬件共生设计出来的产物，而非事后移植的通用库。作者在结论里点明，随着 MTIA 家族向推理方向演进，HCCL 沉淀下来的单边通信与设备触发集合等原语，将成为下一代芯片继续优化的地基（§VII）。当自研加速器从"能跑"走向"跑得又快又省"，集合通信库的角色也从幕后工具，变成了芯片竞争力的直接组成部分。</p>

<h2 id="sc047-authors">作者与团队</h2>

<p>论文由 Meta Platforms 的团队完成，署名作者共 64 位，横跨 Menlo Park、Oslo、Bellevue、New York、London、Toronto、Austin 等多个地点，对应 Meta 的网络、硅、通信、计算等多个团队（据论文作者页与致谢）。第一作者 Wesley Bland（Menlo Park）与 Pavan Balaji 等都是在<span style="white-space:nowrap">集合通信</span>/MPI 方向长期深耕的研究者；共同通讯作者为 Wesley Bland、Lars Paul Huse 与 Chidambaram Muthu（署名区标注 † 为通讯作者，与其邮箱一一对应）；另有部分作者标注 *，表示相关工作在 Meta 任职期间完成。致谢中还特别提到 Minh Pham、Soumil Kanwal、Arvind Srinivasan 三位被遗漏的作者，以及 Muse Spark 1.1 与 Claude Opus 4.6 参与了部分文本撰写。这是一篇典型的"自研芯片 × 系统软件"工业界大作，体量与分工都相当可观。</p>

<h2 id="sc047-ref">参考资料</h2>

<ol>
  <li>Bland, W., Antunes, T., Huse, L. P., Muthu, C., et al. <em>HCCL: Collective Communication for Meta Training and Inference Accelerators</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>MTIA Team. <em>MTIA-3: Meta’s First Training Chip Featuring Built-in NICs and Collective Offloading Engines</em>. ISCA ’26, 2026.（论文 [18]，MTIA 300 芯片设计的姊妹篇）</li>
  <li>Meta Platforms. PARAM Benchmarks. https://github.com/facebookresearch/param （论文 [16]）</li>
</ol>
