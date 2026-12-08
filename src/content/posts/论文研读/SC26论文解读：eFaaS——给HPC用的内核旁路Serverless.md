---
title: "SC26 论文解读：eFaaS——面向 HPC 的内核旁路 Serverless 框架"
date: 2026-12-08T15:00
slug: efaas-kernel-bypass-serverless
categories: [论文研读]
tags: [Serverless, 内核旁路, eBPF, HPC, 高性能计算, FaaS]
description: "用 eBPF 把 Serverless 的隔离与通信搬进内核旁路：冷启动 P99 从 2.4 秒压到 118 毫秒以内，三个 HPC 工作流端到端提速 1.27–3.74 倍，每实例内核内存开销仅 4 KB。"
---

HPC 工作流正在变得既细又密：一个基因组测序流水线，光是一个 Map 阶段就能同时爆发上千个任务。Serverless 按需扩容、细粒度弹性的特性，理论上正是这类突发并行负载的良配；可真把它搬上 HPC，传统容器隔离的锁竞争与 sidecar 通信栈的层层拷贝，会在高并发下把冷启动和跨实例通信拖成指数级的长尾。华中科技大学这篇 SC26 论文给出了一条新路：用 eBPF 把资源隔离与数据通信都搬进内核旁路，冷启动 P99 从 2.4 秒压到 118 毫秒以内，三个代表性 HPC 工作流端到端提速 1.27–3.74 倍，而每个函数实例的内核内存开销只有 4 KB。

<!-- more -->

<style>
  .post-body .sc175-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc175-tbl { overflow-x: auto; }

  .sc175-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc175-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc175-notice::before { color: #d9a545; } }
  .sc175-notice p { margin: 0.35rem 0; }

  .sc175-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc175-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc175-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc175-toc li { margin: 0.15rem 0; }
  .sc175-toc a { color: var(--accent); text-decoration: none; }

  .sc175-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc175-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc175-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc175-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc175-stat span { word-break: keep-all; display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; word-break: keep-all; }

  .sc175-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc175-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc175-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc175-fig .sc175-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc175-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc175-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc175-key::before { color: var(--accent); } }
  .sc175-key p { margin: 0.3rem 0; }

  .sc175-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc175-tbl td {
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

<section class="sc175-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>eFaaS: A Lightweight, Kernel-Bypass Serverless Framework for HPC Workloads</em>（Zhuo Huang、Hao Fan、Kun Wang、Hang Huang、Lin Gu、Chen Yu、Song Wu、Hai Jin 等，华中科技大学，SC ’26；中文可译《eFaaS：面向 HPC 负载的轻量级内核旁路 Serverless 框架》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc175-toc">
  <ol>
    <li><a href="#sc175-bg">问题背景</a></li>
    <li><a href="#sc175-limits">现有方法的局限性</a></li>
    <li><a href="#sc175-design">技术创新点</a></li>
    <li><a href="#sc175-eval">实验解读</a></li>
    <li><a href="#sc175-end">小结</a></li>
    <li><a href="#sc175-authors">作者与团队</a></li>
    <li><a href="#sc175-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc175-stats">
  <div class="sc175-stat"><b>1,252</b><span>1000Genome Map 阶段峰值并发任务</span></div>
  <div class="sc175-stat"><b>2,000</b><span>单节点压测并发实例数</span></div>
  <div class="sc175-stat"><b>46× / 55×</b><span>小包 / 高并发通信延迟改善</span></div>
  <div class="sc175-stat"><b>4 KB</b><span>每实例内核内存开销 4 KB：MicroVM <span style="white-space:nowrap">15 MB</span> vs Sidecar <span style="white-space:nowrap">50 MB</span></span></div>
  <div class="sc175-stat"><b>1.27×–3.74×</b><span>三个 HPC 工作流端到端提速</span></div>
  <div class="sc175-stat"><b>80 节点</b><span>大规模集群近线性扩展验证</span></div>
</div>

<h2 id="sc175-bg">一、问题背景：Serverless 为何难进 HPC</h2>

<p>高性能计算（<span style="white-space:nowrap">HPC</span>）的问题规模与算法复杂度逐年膨胀，传统单体应用正在让位于模块化、可扩展的<span style="white-space:nowrap">HPC 工作流</span>——由多达数千个细粒度任务、以复杂数据依赖串联而成的 DAG 结构流水线（§I）。这些工作流越来越多地采用突发、细粒度的执行模式，典型如<span style="white-space:nowrap">参数扫描</span>、<span style="white-space:nowrap">集成模拟</span>、数据预处理等；在这类负载下，海量短生命周期任务的快速启动，反而成了端到端性能的关键瓶颈（§I）。</p>

<p>而传统的批处理式 HPC 模型，是围绕粗粒度长运行作业优化出来的：它靠静态资源预留与队列式调度，在突发负载面前响应迟钝、资源利用率低下（§I）。相形之下，Serverless 按需调度、细粒度弹性、零维护的编程模型，天然契合这类高度动态的负载——把工作流的每个阶段封装成函数、按各阶段的并发强度动态伸缩实例数量，就能让资源供给精准对齐工作流内部不断变化的并行度，消除传统 HPC 模型里结构性的过度供给，甚至直接缩短整个工作流的 makespan（摘要 / §I）。</p>

<p>吊诡的是，现实中 Serverless 框架几乎都是为轻量的 web 与事件驱动应用而设计，其并发与性能目标同 HPC 工作流<span style="white-space:nowrap">根本不同</span>。论文的核心观察是：在 HPC Serverless 环境里，极端突发并发下的关键瓶颈，恰恰落在<span style="white-space:nowrap">实例隔离与资源供给的内核级控制路径</span>上——当同时启动上千个函数实例时，传统容器启动会触发大量 cgroup 操作（层级更新、任务绑定、控制器配置），带来冗长的执行路径、频繁的用户态与内核态切换，以及严重的同步开销（摘要）。这既抬高了单实例延迟，也直接限制了工作流的可扩展性、资源效率与求解时间。</p>

<p>这种极端并发并非设计缺陷，而是许多科学工作流的<span style="white-space:nowrap">固有算法特性</span>。论文举了一个具体例子：在基因组测序工作流 1000Genome 的 Map 阶段，任务的最大并发可高达 <strong>1,252 个</strong>（§I，引自 Mashup 研究）。这也是后文用 2,000 个实例做压测的由来——要看清瓶颈，得先把并发顶到远超主流运行时设计目标的量级。</p>

<h2 id="sc175-limits">二、现有方法的局限性：两条内核级瓶颈</h2>

<p>论文把现有 Serverless 系统在 HPC 并发下的瓶颈，收敛为两条（§I，贡献 1）：隔离侧的<span style="white-space:nowrap">锁竞争</span>，与通信侧的<span style="white-space:nowrap">网络 I/O 长路径</span>。两者都扎根于内核，也正因如此才难用上层补丁绕开。</p>

<h3>隔离侧：cgroup 的锁竞争</h3>

<p>主流容器运行时（Docker、Singularity 等）都靠 Linux 控制组（cgroup）来做 CPU、内存、网络与 I/O 的资源配额与隔离（§II-B）。为了保证并发正确性，cgroup 的实现大量依赖<span style="white-space:nowrap">互斥锁（mutex）</span>与 RCU 同步：层级修改操作、任务跨控制组的迁移，都需要粗粒度的全局锁来保护共享结构，在高并发下把控制面操作串行化，成为容器/Serverless 环境里的一处主要瓶颈（§II-B）。此外，基于 VFS 的资源配置路径会反复触发 openat、read、write 等系统调用，用户态与内核态之间的切换与数据拷贝，在高并发下进一步放大了控制面成本（§II-B）。</p>

<p>既有的冷启动缓解手段——沙箱池预热、快照/恢复——只在<span style="white-space:nowrap">低到中等并发</span>下有效：主流运行时（Firecracker、runc）本就针对数百并发实例优化，而 HPC 工作流动辄上千（§I）。论文用 Knative 实测（在单节点上压测到 2,000 个实例）发现：cgroups 显著抬高了创建时间，且恶化程度随并发上升（原论文图 2），进一步拆解出两处开销（原论文图 3）——一是保护全局层级与任务映射的粗粒度 mutex（如 cgroup mutex、css set lock）延长了关键路径并造成长尾；二是 RCU 的写操作需要 grace period，限制了并行度（§II-B）。</p>

<h3>通信侧：网络 I/O 长路径</h3>

<p>主流 Serverless 采用 sidecar 架构（如 Knative 的 Queue Proxy）：每个函数 Pod 都配一个常驻代理，一次调用要穿越入站网关、消息/前端代理、sidecar 代理等多层组件，每一跳都叠加数据拷贝、上下文切换、中断与协议处理的开销（§II-C）。论文在把网络拓扑简化为单网关 + 单函数链的条件下实测：一次请求的数据传输路径有 4 步，累计触发 <strong>7 次数据拷贝、7 次上下文切换、13 次中断</strong>（原论文图 4）；用 Redis 模拟跨函数数据交互、以 NPB IS 为负载压测时，2,000 并发下延迟达到基线的 <strong>50 倍</strong>，占执行时间的 <strong>50%</strong>（原论文图 5）（§II-C）。</p>

<p>既有优化（如 Redis 等分布式内存缓存取代 S3、Nightcore 的本地感知调度）主要解决的是<span style="white-space:nowrap">低中并发下的存储介质瓶颈</span>；一旦进入高并发、数据密集的 HPC 场景，瓶颈就从存储层转移到数据传输路径本身——数据拷贝、协议栈遍历、序列化/反序列化与上下文切换被并发放大，成为新的天花板（§II-C）。</p>

<h2 id="sc175-design">三、技术创新点：内核旁路、轻量启动与通信设计</h2>

<p>eFaaS 的思路，是把隔离与数据搬移这两件事都用 eBPF 重做一遍（图 1）：把 Linux 内核当作一块<span style="white-space:nowrap">可编程的资源管理基板</span>，用 eBPF 的可编程性、内核内安全校验与高效的内核态—用户态数据共享，在关键内核路径上嵌入可插拔的策略执行点，从而尽可能绕开内核的重型机制（§III-A）。</p>

<figure class="sc175-fig">
  <img src="/assets/sc26comm/175/fig06-overview.png" alt="原论文 Fig.6 eFaaS 系统总览" loading="lazy">
  <figcaption>图 1（原论文 Fig. 6）：eFaaS 系统总览。左侧是函数 Pod 的四个维度（网络、代码、数据、存储），中间经共享 BPF map 打通「函数资源」（CPU/内存/I/O）与「函数通信」（数据面/控制面）两条路径——资源侧在 CFS 调度器、缺页处理、BFQ 调度器上挂 eBPF 钩子，通信侧用 eSocket、共享内存与网络旁路实现。它说明 eFaaS 把隔离与通信同时下沉到内核，用 eBPF 取代 cgroup 与 sidecar 的重型机制。<span class="sc175-src">图源：Huang et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span></figcaption>
</figure>

<h3>轻量隔离：把内核当可编程基板</h3>

<p>与依赖层级抽象、偏静态的 cgroup 不同，eFaaS 在 CPU 调度、内存分配、块 I/O 调度三个关键内核路径上插入 eBPF 钩子，策略参数经共享 BPF map 下发，执行决策在调度/分配路径内联完成（§III-B）。CPU 侧定义了一个新的 eBPF 程序类型 <code>BPF_PROG_TYPE_SCHED</code>，挂在 CFS 的关键路径（任务执行、阻塞、唤醒、退出）上，通过动态调整函数实例的虚拟运行时间 vruntime，在既有 CFS 之上叠加一层可编程的"调度校正层"，既保留了 CFS 原本的数据结构与公平性，又免去了 cgroup 的层级抽象与额外开销（§III-B.1）。内存侧则把钩子插进缺页处理路径（<code>do_anonymous_page</code>、<code>do_wp_page</code>），在物理页真正分配之前核对配额，超限就经 ringbuf 异步上报到用户态执行驱逐或限流（§III-B.2）。I/O 侧扩展 BFQ 调度器，用 <code>BPF_PROG_TYPE_BFQ</code> 做权重更新钩子，并通过 <code>bpf_bfq_entity_to_tgidpid</code> 把 BFQ 调度实体间接解析回函数实例标识（§III-B.3）。</p>

<p>这样做的直接收益是：隔离域的创建被压缩为少量无锁、常数时间（O(1)）的 BPF map 更新，既消除了 cgroup 层级构建的重路径，也避免了策略更新反复穿越用户态与内核态的切换（§III-B）。</p>

<h3>数据通信：控制面与数据面分离</h3>

<p>通信侧 eFaaS 把控制面与数据面彻底分开，数据面奉行"最小化数据搬移"原则（§III-C）。节点内部，它用基于 HugePages 的共享内存作为函数实例间数据的主要载体：上游函数把中间结果写进共享内存后，数据就作为物理连续的页驻留原地，下游实例按预先约定的偏移或句柄直接访问，不再有额外的拷贝与序列化，函数间通信开销坍缩为<span style="white-space:nowrap">原始内存访问延迟</span>（§III-C.1）。跨节点通信则在 NIC 驱动层部署 XDP 程序，入向包在进入内核协议栈之前就被分类并重定向到目标容器的 veth 接收队列，绕开 sk_buff 分配、GRO/LRO 聚合与多层协议解析；出向则用 TC eBPF 在内核内直接路由与封装，旁路 Linux Bridge、Netfilter 与通用 QoS 队列（§III-C.1）。</p>

<p>控制面则把"发数据"替换成"发描述符"：eSocket 是一个驻留 socket 层的轻量 eBPF 程序，每次只发送 16 字节的描述符（仅含目标函数 ID 与数据位置），经 BPF Sockmap 直接重定向到目标的接收队列，全程不发生用户态与内核态的切换，端到端延迟达到微秒级，且严格事件驱动、无数据流时几乎零开销（§III-C.2）。安全上，eFaaS 用<span style="white-space:nowrap">以工作流为中心的隔离模型</span>取代重型沙箱：零拷贝共享仅限同一函数链内部，跨链用 DPDK 的 file-prefix 机制隔离 HugePage 命名空间，通信侧则在 eSocket 里做内核内 bitmap 访问控制（§III-C.3）。</p>

<h3>实现规模</h3>

<p>eFaaS 原型构建于 Linux 内核 v6.6 之上，启用 eBPF CO-RE、sockmap 与 HugeTLB；代码共计 <strong>9,925 行</strong>——其中 845 行内核补丁、2,310 行 eBPF C 代码、5,620 行 Go 编排代码。用户态运行时以 DaemonSet 形态部署在每个节点，负责桥接 Kubernetes 与内核 BPF 子系统；内核一旦重编译，所有策略都能通过 eBPF 动态下发，无需停机（§IV）。</p>

<h2 id="sc175-eval">四、实验解读：从微基准到 80 节点集群</h2>

<p>测试床为 8 个计算节点，每节点双路 Intel Xeon Gold 6248R（共 48 物理核）、512 GB DDR4 ECC 内存、12 TB NVMe SSD，经 Mellanox ConnectX-6 Dx 100 GbE 网卡与 Arista 7060CX 交换机组成全二分带宽拓扑，运行 Ubuntu 22.04 + 内核 6.6 + Crun 1.10 + Redis 7.0（§V-A）。对比基线包括：Mashup（构建于 Knative 1.11 之上的先进 HPC Serverless 系统，用 cgroup 池与快照加速启动）、无 cgroup 上限基线（no-cgroup，只测峰值启动性能）与共享内存上限基线（shared-memory，只测极致通信性能）（§V-A）。</p>

<p><strong>启动效率</strong>（图 2）最直观。100 并发实例时，Mashup 平均启动延迟约 258 ms，eFaaS 仅 106 ms，差距尚不明显；一旦超过 500 实例，Mashup 的延迟曲线出现拐点，1,000 实例时升至约 800 ms，呈近指数增长；而 eFaaS 全程近线性扩展，2,000 实例下平均启动延迟仍比 Mashup 低约 <strong>8 倍</strong>——靠的正是无锁、常数时间的 BPF map 更新（§V-B.1）。<strong>通信效率</strong>（原论文图 10）同样悬殊：小包（4–64 KB）场景 Mashup 延迟 120–2,670 ms，eFaaS 压到 58 ms，改善 <strong>46 倍</strong>；大包（10 MB）场景 Mashup 超过 2,973 ms，eFaaS 只需 66 ms，仅比本地共享内存基线慢 <strong>6.7%</strong>；2,000 并发下 eFaaS 维持 46 ms，比 Mashup 快 <strong>55 倍</strong>，远程通信相对本地内存仅多出约 8% 延迟（§V-B.2）。</p>

<figure class="sc175-fig">
  <a href="/assets/sc26comm/175/fig09-startup.png" target="_blank"><img src="/assets/sc26comm/175/fig09-startup.png" alt="原论文 Fig.9 函数实例启动延迟对比" loading="lazy"></a>
  <figcaption>图 2（原论文 Fig. 9）：函数实例启动延迟分布对比，覆盖五个微基准（OpenBLAS / FFTW / NPB IS / LAPACK / STREAM），横轴为并发容器数、纵轴为归一化时间开销。Mashup 在超过 500 实例后近指数恶化，而 eFaaS 与无 cgroup 基线全程近线性扩展——说明 eFaaS 用无锁 O(1) 的 BPF map 更新消除了 cgroup 层级构建的锁竞争瓶颈。（五栏宽图，点击图片可查看原图）<span class="sc175-src">图源：Huang et al., SC ’26, © IEEE（原论文 Fig. 9），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>隔离有效性</strong>（原论文图 11）说明 eFaaS 的轻量隔离并不牺牲精度：CPU 侧三实例按 1:2:1 配比、内存侧 32/64/96 MB 上限、磁盘 I/O 侧 1:2 权重，eFaaS 都能达到与 cgroup 相当的分配精度（§V-B.3）。<strong>开销</strong>（原论文图 12）则更低：每个函数实例仅增加 4 KB 内核内存，对比 Firecracker MicroVM 的 15 MB、Mashup Envoy Sidecar 的 50 MB；满载吞吐下，eFaaS 通过事件驱动执行与内核旁路，把 CPU 消耗比标准内核栈降低了 <strong>80%</strong>（§V-B.4）。</p>

<p><strong>真实工作流</strong>（原论文图 13–15）才是最终裁判。三个工作流的规模与端到端结果如下（§V-B.5）：</p>

<div class="sc175-tbl">
<table>
  <thead>
    <tr><th>工作流</th><th>峰值并发</th><th>数据规模</th><th>平均提速</th><th>P99 提速</th></tr>
  </thead>
  <tbody>
    <tr><td>1000Genome</td><td>1,252（Map 阶段）</td><td>500 GB 基因组数据</td><td>2.18×</td><td>3.74×</td></tr>
    <tr><td>Epigenomics</td><td>1,867</td><td>5 TB 表观基因组数据</td><td>1.97×</td><td>2.79×</td></tr>
    <tr><td>SRAsearch</td><td>1,000 并发查询</td><td>2.3 TB 索引数据集</td><td>1.27×</td><td>2.00×</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §V-B.5 与图 15（三个工作流的规模与端到端提速）。</p>
</div>

<p>细节更耐看。冷启动（原论文图 13）上，Mashup 因并发 cgroup 创建与 sidecar 初始化的锁竞争，平均冷启动延迟 850 ms–1.5 s、P99 高达 2.4 s；eFaaS 的平均冷启动稳定在 105 ms、P99 低于 118 ms，长尾被压掉一个数量级。I/O 延迟（原论文图 14）上，Mashup 平均 1,180 ms、P99 最高 3,180 ms；eFaaS 平均 62 ms、P99 低于 75 ms。端到端上，SRAsearch 因偏计算密集、平均提速"仅" 1.27 倍，但 P99 仍改善 2.00 倍——eFaaS 真正消灭的是长尾抖动，而非均匀地拔高吞吐（§V-B.5）。</p>

<figure class="sc175-fig">
  <img src="/assets/sc26comm/175/fig15-e2e-cdf.png" alt="原论文 Fig.15 端到端函数实例延迟分布" loading="lazy">
  <figcaption>图 3（原论文 Fig. 15）：三个真实工作流（1000Genome / SRAsearch / Epigenomics）端到端函数实例延迟的累积分布（CDF），虚线为 Mashup、实线为 eFaaS。eFaaS 的曲线更陡、整体左移，说明长尾大幅缩短：1000Genome 平均 2.18×、P99 3.74×；Epigenomics 1.97×/2.79×；SRAsearch 1.27×/2.00×。<span class="sc175-src">图源：Huang et al., SC ’26, © IEEE（原论文 Fig. 15），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>大规模扩展</strong>（图 4）把集群从 8 节点扩到 80 节点、负载按比例增加，eFaaS 仍保持近线性扩展，且优势随规模扩大而拉大——跨节点通信与全局调度成为主导后，Mashup 受 TCP/IP 开销与虚拟化隔离拖累、扩展效率走低，而 eFaaS 靠内核旁路与无锁隔离消除了协议开销与锁竞争（§V-B.6）。</p>

<figure class="sc175-fig">
  <img src="/assets/sc26comm/175/fig16-scalability.png" alt="原论文 Fig.16 大规模可扩展性" loading="lazy">
  <figcaption>图 4（原论文 Fig. 16）：8 到 80 节点的大规模扩展测试，纵轴为相对 Mashup 的归一化性能（执行时间倒数）。eFaaS 优势随集群规模扩大而拉大，Epigenomics 因跨节点数据量大受益最多——说明内核旁路与无锁隔离在跨节点通信与全局调度主导的大规模场景下优势更显著。<span class="sc175-src">图源：Huang et al., SC ’26, © IEEE（原论文 Fig. 16），中文说明由本文整理。</span></figcaption>
</figure>

<div class="sc175-key"><p>一句话记住：HPC Serverless 的瓶颈不在应用层，而在内核——cgroup 的锁竞争拖垮冷启动，sidecar 的多跳拷贝拖垮通信；eFaaS 用 eBPF 把两者都搬进内核旁路，换来的是隔离域 O(1) 创建、微秒级控制信令与接近共享内存的传输性能。</p></div>

<h2 id="sc175-end">小结</h2>

<p>eFaaS 的价值不在发明了 Serverless 本身，而在于它第一次系统性地把 HPC 高并发场景下 Serverless 的两大内核级瓶颈——隔离锁竞争与通信长路径——用同一把 eBPF 工具一并拆解：隔离侧以无锁、常数时间的 BPF map 更新取代 cgroup 层级构建，通信侧以 HugePages 零拷贝共享与 XDP/TC 内核旁路取代 sidecar 多跳拷贝，控制面则用一个 16 字节的 eSocket 描述符把"发数据"变成"发信号"。结果是在三个真实 HPC 工作流上端到端提速 1.27–3.74 倍、长尾延迟整体下移一个数量级，并能在 80 节点上近线性扩展。</p>

<p>作者同样把边界交代得清楚（§VII）：eFaaS 的部署范围限于"受管 HPC Serverless 执行域"——它假设资源池已由 HPC 调度器按用户/项目预分配，宏观隔离靠物理分区或虚拟机完成，因此并不试图对互不信任的租户或对抗性负载提供强安全隔离，也无意取代公有云 Serverless 的安全边界。运行时层面，eBPF 校验器能阻止注入程序拖垮宿主，但 BPF map 容量耗尽、突发丢包等异常仍可能发生，eFaaS 靠用户态 DaemonSet 的异步 ringbuf 健康监控来冲刷受损 map、驱逐卡死实例并重载字节码，做到不重启节点的快速恢复。这正是一个务实的取舍：把集成从中间件层下压到内核，换来极致的并发性能，同时把安全与容错的职责留在更成熟的边界上（§VI、§VII）。</p>

<h2 id="sc175-authors">作者与团队</h2>

<p>论文共有 8 位作者，绝大多数来自 <strong>华中科技大学</strong>（Huazhong University of Science and Technology）计算机科学与技术学院下属的<span style="white-space:nowrap">大数据技术与系统国家工程研究中心</span>、服务计算技术与系统实验室与集群与网格计算实验室。第一作者为 <strong>Zhuo Huang</strong>；通讯作者为 <strong>Hao Fan</strong> 与 <strong>Song Wu</strong>（据论文致谢）；末位作者 <strong>Hai Jin</strong> 为资深作者。另有一位作者 <strong>Kun Wang</strong> 来自第二署名单位「Information Support Force Engineering University in China」（信息支援部队工程大学），其邮箱域为 nudt.edu.cn（以上单位与署名信息均据论文作者页，未臆造头衔）。论文受教育部基础交叉学科突破计划（JYB2025XDXM103）、湖北省自然科学基金（2026AFA002）、湖北省科技计划项目（2025CSA056）与国家自然科学基金（62402192）资助（§IX）。</p>

<h2 id="sc175-ref">参考资料</h2>

<ol>
  <li>Huang, Z., Fan, H., Wang, K., Huang, H., Gu, L., Yu, C., Wu, S., &amp; Jin, H. <em>eFaaS: A Lightweight, Kernel-Bypass Serverless Framework for HPC Workloads</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>开源代码仓库（原论文 §I 给出）：https://github.com/CGCL-codes/eFaaS</li>
  <li>可复现性工件（原论文附录 Artifact Description 给出）：https://doi.org/10.5281/zenodo.19708935</li>
</ol>
