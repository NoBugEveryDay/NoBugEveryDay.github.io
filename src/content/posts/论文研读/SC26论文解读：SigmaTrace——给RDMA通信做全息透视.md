---
title: "SC26 论文解读：SigmaTrace——给 RDMA 通信做全息透视"
date: 2026-12-04T14:15
slug: sigmatrace-rdma-observability
categories: [论文研读]
tags: [RDMA, 可观测性, 性能剖析, GPU, 高性能计算, 网络, NVSHMEM, InfiniBand]
description: "库无关的 RDMA 剖析框架：内存劫持门铃寄存器，首次无插桩看清 GPU 发起的 RDMA，NCCL AllReduce 开销仅 1.3%。"
---

在高性能计算与 AI 集群里，RDMA 网络早已是低延迟、高带宽的代名词，但一个尴尬的事实是：它快，却几乎“看不见”。更要命的是，随着 GPUDirect Async 这类技术把通信的控制权从 CPU 移交到 GPU，GPU 内核里发起的 RDMA 操作已经彻底绕开了主机侧所有软件拦截点，退化成一段普通的显存读写，对现有剖析工具完全隐形。这篇 SC26 论文《SigmaTrace：面向 CPU/GPU 发起的 RDMA 通信的库无关可观测性》给出的答案是：抓住 GPU 与网卡之间唯一无法绕过的硬件接口——门铃寄存器，用内存劫持的方式把每一次门铃写入“拦截、记录、再转发”。结果是，在 128 张 GPU 上跑 NCCL AllReduce 只付出 1.3% 的开销，就能看清原本隐形的 GPU 发起 RDMA；并在两个真实负载里挖出了现有工具看不见的问题——一次 BFS 里长达 30 秒的 barrier 抖动，以及 MoE 推理里 2.13 倍的节点间流量不均。

<!-- more -->

<style>
  .post-body .sc054-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc054-tbl { overflow-x: auto; }

  .sc054-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc054-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc054-notice::before { color: #d9a545; } }
  .sc054-notice p { margin: 0.35rem 0; }

  .sc054-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc054-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc054-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc054-toc li { margin: 0.15rem 0; }
  .sc054-toc a { color: var(--accent); text-decoration: none; }

  .sc054-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc054-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc054-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc054-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc054-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc054-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc054-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc054-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc054-fig .sc054-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc054-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc054-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc054-key::before { color: var(--accent); } }
  .sc054-key p { margin: 0.3rem 0; }

  .sc054-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc054-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc054-school p { margin: 0.3rem 0; }

  .sc054-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc054-tbl td {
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

<section class="sc054-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>SigmaTrace: Library-Agnostic Observability for CPU/GPU-Initiated RDMA Communication</em>（Javid Baydamirli、Didem Unat，Koç University，SC ’26；中文可译《SigmaTrace：面向 CPU/GPU 发起的 RDMA 通信的库无关可观测性》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc054-toc">
  <ol>
    <li><a href="#sc054-bg">问题背景</a></li>
    <li><a href="#sc054-limit">现有方法的局限性</a></li>
    <li><a href="#sc054-method">技术创新点</a></li>
    <li><a href="#sc054-exp">实验解读</a></li>
    <li><a href="#sc054-end">小结</a></li>
    <li><a href="#sc054-authors">作者与团队</a></li>
    <li><a href="#sc054-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc054-stats">
  <div class="sc054-stat"><b>1.3%</b><span>NCCL AllReduce 开销（128 GPU / 32 节点）</span></div>
  <div class="sc054-stat"><b>&lt;2%</b><span>RCCL AllReduce 开销（1024 GPU）</span></div>
  <div class="sc054-stat"><b>2–4%</b><span>仅门铃转发本身的微基准开销</span></div>
  <div class="sc054-stat"><b>30 s</b><span>BFS 最坏 barrier 抖动（spread）</span></div>
  <div class="sc054-stat"><b>2.13×</b><span>MoE 节点间出口流量不均</span></div>
  <div class="sc054-stat"><b>2.7 M</b><span>BFS 单次记录的 doorbell 写入</span></div>
</div>

<h2 id="sc054-bg">一、问题背景：通信很快，但几乎“看不见”</h2>

<p>RDMA（远程直接内存访问）让网卡可以不经过操作系统、直接读写对端内存，从而带来低延迟、高吞吐的数据搬运能力。在 AI 训练/推理与科学计算的驱动下，<span style="white-space:nowrap">集合通信</span>库——NCCL、NVSHMEM、MPI、UCX 及其衍生——已经在大规模集群里无处不在（§I、§II）。</p>

<p>近几年更大的变化发生在“谁来发起通信”这件事上。传统上，CPU 线程代 GPU 管理网络缓冲区与操作；GPUDirect RDMA 先把数据路径搬到设备上，让网卡能直接读 GPU 显存；后来的 GPUDirect Async（IBGDA）更进一步，把控制路径也搬到设备上——GPU 线程在设备内存里构造 RDMA 消息、写网卡门铃（doorbell）发起通信、再轮询完成，全程无需 CPU 参与（§II-A）。这套“GPU 发起网络”（GPU-initiated networking，GIN）的范式被 NVSHMEM 的 IBGDA 传输、NVIDIA DOCA GPUNetIO、NCCL 新引入的 GDAKI 后端，以及 AMD 的 rocSHMEM 陆续采用，并逐步向延迟敏感负载渗透（§II-A）。</p>

<p>问题在于，<span style="white-space:nowrap">可观测性</span>没有跟上通信栈的演进。论文把病根点得很透：GPU 发起的 RDMA，本质上是把通信退化成了一段对映射地址范围的普通内存操作——GPU 线程用 STG 之类的全局内存写指令去敲网卡的门铃寄存器，在内核执行期间夹杂在成千上万次普通访存里。主机侧既看不到 API 边界，也没有可供挂钩的软件事件，于是“最影响性能的那部分操作，恰好是最不可见的那部分”（§I、§II-B）。</p>

<p>而论文之所以敢说“能看见”，源于一条朴素而关键的观察：无论 GPU 发起网络怎么绕，它都无法绕过 GPU 与网卡之间的硬件接口。每一个 RDMA 操作，最终都要被一次从 GPU 内核写到网卡门铃寄存器的 PCIe 写所触发，而这个门铃寄存器映射在网卡的 MMIO BAR 上、可以被 CPU 访问。这就给了整个通信栈“最底层、所有库之下”的唯一观测点（§I）。</p>

<h2 id="sc054-limit">二、现有方法的局限性：卡在“代理线程”和“二进制插桩”之间</h2>

<p>既然观测这么重要，为什么现有工具都“看不到”？论文把现有方案分成两类，各自的短板都很明确（§I、§VII）。</p>

<p>第一类是面向特定通信库的工具。Mycroft 和 NCCL Inspector 都只盯着 NCCL 的主机侧代理线程：前者靠源码补丁，后者靠 NCCL 插件 API，二者在 GPU 发起操作面前都“戛然而止于内核启动处”。NPKit 用编译期宏向 *CCL 的代理线程和 GPU 内核源码里插桩，覆盖 NCCL 和 MSCCL，但要求带着插桩宏重新编译目标库；Aegis 面向 AI 训练基础设施的故障诊断，同样需要改 NCCL 源码、且看不见 GPU 发起路径。ucTrace 插桩 UCX 的 UCT/UCP 层，比 *CCL 专用工具覆盖面广，但止步于 UCX 层，看不到底层 verbs 和门铃级活动；OSU INAM 面向 MPI 应用做跨栈关联，也只观察主机侧通信（§VII）。</p>

<p>第二类是二进制插桩与厂商剖析器。Snoopie 用 NVBit 动态二进制插桩追踪 GPU 侧内存操作，理论上能覆盖门铃写入，但要对内核里每一次 load/store 都注入汇编级代码，开销比 SigmaTrace 的选择性门铃级插桩高出好几个数量级。NVIDIA 的 Nsight Systems 与 AMD 的 ROCm Systems Profiler 只提供系统级聚合的网卡计数器，无法把指标归因到单个内核、GPU、甚至进程，也基本看不到真实执行的 RDMA 操作本身（§I、§VII）。</p>

<p>换句话说，现有工具要么“贴着某一家库、被绑死在代理线程这一层”，要么“用二进制插桩的暴力手段、付出不可接受的代价”。真正的病灶被论文一句话点破：GPU 发起 RDMA 缺乏 API 边界与软件事件作为观测点，所以必须在“硬件接口”这一层想办法（§I）。</p>

<h2 id="sc054-method">三、技术创新点：劫持门铃寄存器，把“看不见”变成“看得见”</h2>

<p>SigmaTrace 的做法可以浓缩成一个动词：<strong>劫持（hijack）</strong>。核心动作是，把本该映射进 GPU 地址空间的网卡 UAR 页，替换成一块钉在主机内存里的“假页”，让 GPU 敲门铃的写操作先落进这块假页，被一个轮询线程捕获、记录后再转发给真正的网卡。整个过程不修改目标应用的源码、不做二进制插桩（§I、§V）。</p>

<figure class="sc054-fig">
  <img src="/assets/sc26comm/054/fig03-hijack.png" alt="原论文 Fig.3 门铃劫持机制" loading="lazy">
  <figcaption>图 1（原论文 Fig. 3）：门铃劫持机制的高层概览。左侧是常规的 GPU 发起通信流程（GPU 写 UAR 门铃、数据经 DMA 到网卡）；右侧是本文的劫持线程：轮询假门铃页、检测到写入后读取发送队列（SQ）内容、再转发给真正的网卡。它说明：从 GPU 与网卡的视角看，执行与语义没有任何差别，却在中间多了一条完整的观测通道。<span class="sc054-src">图源：Baydamirli &amp; Unat, SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<p>这一机制背后有一个精妙的实现前提：GPU 发起网络的建立，必经一个“三步序列”。应用先调 <code>mlx5dv_devx_alloc_uar</code> 分配 UAR，再调 <code>cuMemHostRegister</code> 把门铃寄存器地址注册成 CUDA 内核可访问，最后调 <code>cuMemHostGetDevicePointer</code> 拿到 GPU 侧指针，供内核写门铃。SigmaTrace 在第三步分配一个 4KB 的 pinned 假页、返回指向它的设备指针——从 GPU 角度看，写 pinned 主机内存与写原 UAR 映射都是穿过 PCIe 的 posted write，语义完全一致，应用“无感”地收到了一个同样可写的设备指针（§V-A）。</p>

<p>为了让轮询线程既不空转、又不占核，SigmaTrace 用 <code>monitorx/mwaitx</code>（AMD）或 <code>umonitor/umwait</code>（Intel）指令阻塞等待被监控缓存行失效：GPU 的门铃写穿过 PCIe、以 posted write 进入 CPU 一致性域，恰好使那一行失效、唤醒轮询线程。由于 mlx5 门铃写恰好 8 字节、每个假页专供一个门铃，不会有杂散流量造成误唤醒；等待中的线程不消耗执行带宽，还能被固定到任意核心、避开应用线程（§V-B）。</p>

<p>真正棘手的，是“读完门铃还不够”。门铃里只编码了目标队列对（QP）号和一个单调递增的 producer 索引，要还原“这次通信是什么”，还得读回发送队列里的工作队列元素（WQE）——而这些 WQE 住在纯 GPU 显存里，CPU 一时读不到。SigmaTrace 把 WQE 恢复拆成“廉价的一步 + 延迟的批量一步”：每次门铃只记录时间戳和 producer 索引，把新 WQE 槽位的设备到主机拷贝异步丢给一条专用 CUDA 流，然后立刻转发门铃、不拖延关键路径；解析则攒够一批（默认 128 个槽位）再做一次同步拷贝与解析。因为门铃值携带单调递增的 producer 索引，即使背靠背的门铃在轮询线程醒来前合并成一次观测，也只会“看到最新值”，不丢信息（§V-B、§V-C）。</p>

<p>为了让这套机制“库无关”，SigmaTrace 把插桩点选在 libibverbs / mlx5dv 这一层——它是 InfiniBand 与 RoCE 上所有通信库的共同底座，再额外插桩 UCX 与 libfabric，把覆盖延伸到 HPE Slingshot 与 AWS EFA 网络（§I、§III-C）。对 CUDA 驱动，LD_PRELOAD/dlsym 那套常规手法并不奏效（CUDA 符号大多走内部未文档化的 dispatch 表），SigmaTrace 转而拦截 <code>cuGetProcAddress</code> 与 <code>cuGetExportTable</code> 这两个引导符号解析的入口，保存原函数指针、替换成自己的 wrapper，从而有选择地注入插桩（§IV-B）。</p>

<p>整体上，SigmaTrace 是“运行时捕获 + 离线重建”两段式架构：轻量的 Profiler 在热路径上只做最少的状态追踪，把记录分散到各线程私有的 ring buffer、互不同步；离线 Correlator 再合并各线程轨迹、用 RDTSC 与 PTP 校准统一时间戳、重建 QP 拓扑、把门铃与 WQE 关联、最终导出成 Perfetto 时间线或 JSON 聚合矩阵，可用 PerfettoSQL 做自定义查询（§III-B、§IV-D）。它还提供三种追踪模式：<strong>Aggregate</strong>（只记通信总量、无线程时间戳）、<strong>Simple</strong>（默认，省略 ibv_poll_cq 等高频事件）、<strong>Full</strong>（记录全部事件，含每次 ibv_post_send 工作请求），供用户在开销与保真度之间取舍（§III-C）。</p>

<div class="sc054-tbl">
<table>
  <thead>
    <tr><th>模式</th><th>记录内容</th><th>实测开销（NCCL 1 MB）</th><th>适用场景</th></tr>
  </thead>
  <tbody>
    <tr><td>Aggregate</td><td>仅通信总量 + 源/目的标记，线程本地聚合、无时间戳</td><td>&lt;1.5%</td><td>大规模生产运行</td></tr>
    <tr><td>Simple（默认）</td><td>精简事件集，省略 ibv_poll_cq 等高频操作</td><td>&lt;1.5%</td><td>网络流可视化</td></tr>
    <tr><td>Full</td><td>全部事件，含 ibv_post_send 工作请求、ibv_poll_cq 完成</td><td>8–13%</td><td>短时定向调试</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §III-C 与 §VI-C、Fig. 5。</p>
</div>

<div class="sc054-school">
<p><strong>门铃寄存器（doorbell）与 UAR 是什么。</strong>在 InfiniBand verbs 模型里，通信端点叫队列对（QP），由发送队列（SQ）和接收队列（RQ）组成。要发起一次 RDMA 操作，应用先在 SQ 里构造一个工作队列元素（WQE），写明操作类型（WRITE/READ）、本地/远端缓冲区标识与传输大小，然后向网卡的 UAR（User Access Region，暴露在网卡 PCIe BAR 上、被映射进进程地址空间的一页寄存器）写一次“门铃”，网卡随即把 SQ 里的 WQE 取走执行。一次门铃写可能批量携带多个 WQE 异步执行，网卡完成后向完成队列（CQ）写 CQE。数据搬运走网卡与 PCIe 子系统的 DMA 引擎，而门铃正是软件能触碰到的“发令枪”（§II）。</p>
</div>

<div class="sc054-key"><p>一句话记住：GPU 发起 RDMA 无法绕过“写门铃”这最后一次 PCIe 写，SigmaTrace 就用内存劫持把这次写拦下来——假页拦截 + 轮询转发 + 延迟批量解析 WQE，合起来就是首次无需改源码、无需二进制插桩的 GPU 发起 RDMA 可观测方案。</p></div>

<h2 id="sc054-exp">四、实验解读：1.3% 的开销，照亮三处失明</h2>

<p>评价一套剖析工具，先看“它自己有多重”。论文分两个层次量化开销：门铃拦截的每次操作代价，与多节点端到端应用开销（§VI）。测试平台有三套：单节点 4×A100-SXM4 配一张 ConnectX-5，故意禁用 NVLink 对等传输、把全部 GPU 间通信压到单张 HCA 上走 IBGDA，制造“最坏情况”的门铃率；多节点用每节点 4×H100 + 4×ConnectX-7、NDR 400 Gb/s InfiniBand；再有一套 HPE Slingshot、每节点 4×AMD MI250X 用于 RCCL（§VI-A）。</p>

<p>在门铃微基准上（§VI-B，Fig. 4），四种 GPU 发起的 NVSHMEM 操作（Put+Quiet、Get、Atomic FetchAdd、Ping-Pong）里，只做“门铃转发、不读 WQE”的 UAR forward 配置只增加 2–4% 开销——这主要是轮询线程唤醒延迟与多出的那一次 PCIe MMIO 写；加上“读回并解析 WQE、记录轨迹”后，相对开销升到 22–46%，其中 Ping-Pong 因去程 put 与回程响应都经过劫持路径而最高（46%）。论文强调这是最坏配置：单 HCA 承载了 4 张 GPU 的全部门铃，真实部署里门铃会被分散到多张 HCA、且有相当一部分流量走 peer 内存（§VI-B）。</p>

<figure class="sc054-fig">
  <img src="/assets/sc26comm/054/fig04-doorbell-bench.png" alt="原论文 Fig.4 门铃拦截微基准" loading="lazy">
  <figcaption>图 2（原论文 Fig. 4）：门铃拦截微基准。(a) 四种 NVSHMEM 操作的中位完成延迟（基线 vs UAR 转发 vs 转发+读 WQE）；(b) 相对基线的开销百分比——仅 UAR 转发 2–4%，转发并读回 WQE 22–46%。它说明：门铃转发本身代价很低，真正的开销来自把 WQE 从 GPU 显存读回并解析，而这可以通过延迟批量来摊薄。<span class="sc054-src">图源：Baydamirli &amp; Unat, SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<p>端到端扩展才是更贴近生产的口径。在标准 NCCL all_reduce_perf 上从 2 节点（8 GPU）扩到 32 节点（128 GPU）：1 MB 消息下，Aggregate 与 Simple 模式全程低于 1.5%、且随规模无上升趋势，Full 模式因要记录海量 ibv_poll_cq 完成与 ibv_post_send 工作请求而到 8–13%；128 MB 消息下三种模式全部落在 2% 以内（§VI-C，Fig. 5、Fig. 6）。表 I 给出了另一面的“重量感”：32 节点/128 GPU 时，1 MB 消息 Full 模式要记 305 M 个事件、产生 13 GB 轨迹，128 MB 消息 Full 模式更是 20 亿事件、81 GB——这也解释了为什么 Full 模式只该用于短时调试（§VI-C，Table I）。在 Slingshot 平台的 RCCL 上，128 MB 消息从 16 GPU 扩到 1024 GPU，三种模式始终低于 2%，落在基线 run-to-run 方差之内，同时验证了 libfabric 插桩链路在千卡规模可用（§VI-C，Fig. 7）。</p>

<p>有了“足够轻”这个前提，论文用两个真实负载展示观测的回报。第一个是分布式 BFS（§VI-D）：对 soc-LiveJournal1（480 万顶点、6800 万边）做 1D 顶点划分、4 张 GPU 上的持久化 NVSHMEM 内核。用 Nsight Systems 看，每个 GPU 上的持久内核只是一块几乎同时起止的连续色块，看不出任何通信特征；换成 SigmaTrace 后，时间线立刻暴露了结构性的失衡——1D 划分把高度数“hub”顶点集中在 GPU 0，它在早期层次爆发出大量 RDMA WRITE 与 ATOMIC 流量，让其余三张 GPU 空等。用 SQL 过滤出 barrier 后，最坏一次的 barrier 抖动（第一个到最后一个 GPU 到达的时间差）达到 30 秒，随后到达顺序随 frontier 迁移而反转。这一次追踪在 Simple 模式下端到端只花了 11.5% 开销，记录 114 MB 数据、包含约 272 万次门铃写（§VI-D）。</p>

<figure class="sc054-fig">
  <a href="/assets/sc26comm/054/fig08-bfs.png" target="_blank" rel="noopener">  <img src="/assets/sc26comm/054/fig08-bfs.png" alt="原论文 Fig.8 BFS 时间线对比" loading="lazy"></a>
  <figcaption>图 3（原论文 Fig. 8）：多 GPU 持久化 BFS 执行对比。(a) Nsight Systems 时间线：四个 GPU 上持久内核只是几乎同时起止的连续块，无任何通信信息；(b) SigmaTrace 时间线（Simple 模式）：按内核显示 RDMA 门铃流量与逐 GPU 带宽，三角标记即门铃，粉色为数据门铃（RDMA READ/WRITE）、棕色为控制门铃（ATOMIC 与 barrier），底部为只过滤控制门铃的放大视图。它说明：门铃级观测让“谁在何时发起了多少跨分区流量”从完全不可见变为一目了然。<span class="sc054-src">图源：Baydamirli &amp; Unat, SC ’26, © IEEE（原论文 Fig. 8），中文说明由本文整理。</span><span class="sc054-src">图内子图文字较小，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<p>第二个案例是 MoE 推理（§VI-E）。论文用 SGLang 在 4 节点 / 16 张 H200 上服务 DeepSeek-V3-0324（6710 亿参数，每 MoE 层 256 个路由专家 + 1 个共享专家、top-8 路由，配置为数据并行注意力 + 张量并行切分 MoE 层），打 200 条 ShareGPT 请求，用 Aggregate 模式追踪。生成的 4×4 节点通信矩阵揭露出明显的跨节点不均：各节点出口流量相差 2.13 倍，最重的一对——node2 → node1——承载了 15.9 GB，是“每对均值”的 2.15 倍；且 node2 在进出两个方向都是最重的节点。论文由此推断，各数据并行 rank 的 token 负载并不均匀——调度器虽然平均分配请求数或 token 数，但序列长度、dispatch/combine 负载、每节点网卡位置各不相同，最终落到网络上的实际负载并不平衡（§VI-E，Fig. 10）。</p>

<figure class="sc054-fig">
  <img src="/assets/sc26comm/054/fig10-moe-matrix.png" alt="原论文 Fig.10 MoE 节点通信矩阵" loading="lazy">
  <figcaption>图 4（原论文 Fig. 10）：DeepSeek-V3-0324 在 SGLang（4 节点 / 16 H200）上的节点级通信矩阵，已排除启动与权重分发流量。矩阵揭示跨节点失衡：总出口流量相差 2.13 倍，最重的 node2 → node1 达 15.9 GB、为每对均值的 2.15 倍，node2 双向都是最重节点。它说明：调度器“看起来平衡”，网络侧的真实负载却并非如此，而这正是平衡器最终想优化的目标。<span class="sc054-src">图源：Baydamirli &amp; Unat, SC ’26, © IEEE（原论文 Fig. 10），中文说明由本文整理。</span></figcaption>
</figure>

<p>论文也把局限交代得很诚实（§VIII）。硬件上，GPU 发起 RDMA 的追踪目前只支持 NVIDIA GPU 配 Mellanox 网卡；AMD 平台虽共享同一套 mlx5dv/libibverbs 底座（rocSHMEM 的 GPU-IB 后端与 NVSHMEM 的 IBGDA 几乎逐位相同），但 GPU 侧插桩需要换成等价的 ROCm/HIP 驱动钩子，作者预期这是工程量而非重设计。Broadcom Thor 2 与 AMD Pensando Pollara 400 的门铃布局、WQE 结构不同，尚需逐网卡适配。软件上，LD_PRELOAD 对静态链接与编译器内联的函数无能为力——例如 HPE Cray Slingshot 的底层接口 libcxi 大量使用 static inline，因而 SigmaTrace 在 Cray 系统上只能通过 libfabric 层提供部分观测（§VIII）。</p>

<h2 id="sc054-end">小结</h2>

<p>这篇论文的价值，首先是一条洞察：GPU 发起网络再怎么“去 CPU 化”，都必须在 GPU 与网卡之间的硬件接口处落一次“写门铃”，而这一次 PCIe 写是可以被 CPU 看见的。SigmaTrace 顺着这条线，用 UAR 内存劫持 + 门铃转发 + 延迟批量解析 WQE，做出了据作者所知首个无需改源码、无需二进制插桩的 GPU 发起 RDMA 可观测方案，且把库无关的多层追踪延伸到 libibverbs/mlx5dv 乃至 UCX、libfabric 之上（§I、§IX）。</p>

<p>落到数字上，是 128 GPU 上 NCCL AllReduce 仅 1.3% 的额外开销、1024 GPU 上 RCCL 低于 2%；落到价值上，是 BFS 里 30 秒的 barrier 抖动、MoE 里 2.13 倍的流量不均这类“现有剖析器彻底失明”的问题，第一次被摆上台面。当 GPU 发起网络成为延迟敏感负载的主流通信范式，SigmaTrace 补上的这块“可观测性拼图”，正是性能工程下一步最需要的地基。</p>

<h2 id="sc054-authors">作者与团队</h2>

<p>论文由<span style="white-space:nowrap">土耳其伊斯坦布尔</span>的 Koç University（科奇大学）计算机科学与工程系完成，共两位作者。第一作者 Javid Baydamirli 与资深作者 Didem Unat 均来自该校；Didem Unat 是高性能计算方向的资深学者，论文开源代码所在的 GitHub 组织 ParCoreLab 即其所在的实验室（以上单位信息均据论文作者页、致谢与开源仓库）。项目获得欧盟欧洲研究理事会（ERC）“地平线 2020”计划资助（项目号 949587）（致谢部分）。</p>

<h2 id="sc054-ref">参考资料</h2>

<ol>
  <li>Baydamirli, J., &amp; Unat, D. <em>SigmaTrace: Library-Agnostic Observability for CPU/GPU-Initiated RDMA Communication</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>论文开源代码（ParCoreLab/SigmaTrace）：https://github.com/ParCoreLab/SigmaTrace</li>
  <li>论文 Profiler/Correlator 构件（Zenodo，作者在附录中给出的 DOI）：https://doi.org/10.5281/zenodo.19859551</li>
</ol>
