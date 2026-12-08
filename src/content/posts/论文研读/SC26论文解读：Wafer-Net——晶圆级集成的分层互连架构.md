---
title: "SC26 论文解读：Wafer-Net——晶圆级集成的分层互连架构"
date: 2026-12-08T14:45
slug: wafer-net-interconnect
categories: [论文研读]
tags: [晶圆级集成, 互连架构, 网络拓扑, 高性能计算, 体系结构, Chiplet, 路由算法, 数据中心网络]
description: "国防科大提出 Wafer-Net：用计算/交换两类晶圆级小芯片组重构 Fat-Tree、Megafly、HammingMesh。光缆成本最高省 62.6%，组内零负载时延降 50%，AllReduce 时延降 62%。"
---

当 HPC 与 AI 系统越做越大、交换机越堆越多，互连网络的时延、线缆成本与可扩展性正在悄悄变成天花板。国防科技大学这篇 SC26 论文提出 Wafer-Net：把晶圆级集成拆成"计算小芯片组（CCG）"与"交换小芯片组（SCG）"两类可组合积木，把 Fat-Tree、Megafly、HammingMesh 三种主流拓扑重构成"本地高带宽域 + 全局低时延交换"的分层结构。仿真结果显示，零负载时延组内最多降 50%、组间最多降 50.6%，FFT3D 与 AllReduce 时延分别降 53.6% 与 62.0%，光缆成本最高省 62.6%。

<!-- more -->

<style>
  .post-body .sc142-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc142-tbl { overflow-x: auto; }

  .sc142-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc142-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc142-notice::before { color: #d9a545; } }
  .sc142-notice p { margin: 0.35rem 0; }

  .sc142-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc142-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc142-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc142-toc li { margin: 0.15rem 0; }
  .sc142-toc a { color: var(--accent); text-decoration: none; }

  .sc142-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc142-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc142-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc142-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc142-stat span { word-break: keep-all; display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; word-break: keep-all; }

  .sc142-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc142-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc142-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc142-fig .sc142-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc142-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc142-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc142-key::before { color: var(--accent); } }
  .sc142-key p { margin: 0.3rem 0; }

  .sc142-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc142-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc142-school p { margin: 0.3rem 0; }

  .sc142-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc142-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .post-body p { text-wrap: pretty; }
  .post-title { word-break: keep-all; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="sc142-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Wafer-Net: A Flexible Hierarchical Interconnection Architecture Based on Wafer-Scale Integration</em>（Zhenghao Wang、Qiang Wang、Mingche Lai 等，国防科技大学，SC ’26；中文可译《Wafer-Net：基于晶圆级集成的灵活分层互连架构》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc142-toc">
  <ol>
    <li><a href="#sc142-bg">问题背景</a></li>
    <li><a href="#sc142-limit">现有方法的局限性</a></li>
    <li><a href="#sc142-idea">技术创新点</a></li>
    <li><a href="#sc142-exp">实验解读</a></li>
    <li><a href="#sc142-end">小结</a></li>
    <li><a href="#sc142-authors">作者与团队</a></li>
    <li><a href="#sc142-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc142-stats">
  <div class="sc142-stat"><b>62.6% / 54.5%</b><span>Hx4Mesh-WN / Fat-Tree-WN 光缆成本节省</span></div>
  <div class="sc142-stat"><b>50.0% / 50.6%</b><span>Fat-Tree-WN 组内 / 组间零负载时延降幅</span></div>
  <div class="sc142-stat"><b>53.6% / 62.0%</b><span>FFT3D / AllReduce 时延降幅 · <span style="white-space:nowrap">Fat-Tree-WN</span></span></div>
  <div class="sc142-stat"><b>40%</b><span>Fat-Tree-WN 交换机芯片数量减少</span></div>
  <div class="sc142-stat"><b>2 vs 6</b><span>Fat-Tree-WN vs Fat-Tree 有效网络直径</span></div>
  <div class="sc142-stat"><b>27 PB/s</b><span>WSE-3 片上互连带宽 vs NVL72 <span style="white-space:nowrap">130 TB/s</span></span></div>
</div>

<h2 id="sc142-bg">一、问题背景：交换机越堆越多，互连网络撞上天花板</h2>

<p>高性能互连网络是 HPC 与 AI 系统的关键基础设施，随着系统规模持续增长，它已经成了决定系统性能、成本与能效的胜负手（§I）。传统大规模系统普遍依赖<span style="white-space:nowrap">高基数路由器</span>（high-radix router）来构建直接或间接网络拓扑，而路由器引脚带宽的增长，催生了 Flattened Butterfly、Fat-Tree、Dragonfly、HyperX、Slim Fly、Megafly、PolarFly、Zettafly 等一系列拓扑（§I）。</p>

<p>在这些拓扑里，Fat-Tree 是当前 HPC 与 AI 系统的主导选择：它能提供全对分带宽、支持多条等价最短路，负载均衡表现好；但论文点出它的软肋——<strong>四层及以上的 Fat-Tree 网络，成本与功耗呈指数级增长</strong>（§II-A）。Dragonfly 同样被广泛部署，占据了当前 TOP500 前十系统里的近一半，成本和可扩展性都不错；但它的性能高度依赖全局带宽，需要精心设计的自适应路由算法才能做好负载均衡（§II-A、[5][12]）。而 3D-Torus 这类直接互连的拓扑，远距离通信要经过多跳转发，全局带宽受限，难以高效支撑全对全（all-to-all）通信，例如并行转置与快速傅里叶变换里出现的那些通信模式（§II-A）。</p>

<p>换句话说，论文的核心判断是：<strong>传统的"以交换机为中心"（switch-centric）扩展范式，在规模继续增长时会在时延、部署成本与可扩展性三个维度同时遭遇严重挑战</strong>（Abstract、§I）。这正是 Wafer-Net 的出发点。</p>

<h2 id="sc142-limit">二、现有方法的局限性：晶圆级集成的潜力尚未真正解锁</h2>

<p>近年来，晶圆级集成（WSI）技术（如 InFO SoW、Si-IF）与小芯片（chiplet）技术的快速发展，给了互连网络重新思考架构的机会——把大量小芯片集成到晶圆级基板上，就能获得短距离、高带宽密度、低能耗的互连（§I）。论文先承认 WSI 的可行性已经被业界证明：Cerebras 的 WSE-3 采用 field-stitching 技术把 84 个 die 组织成 2D-Mesh 结构，片上互连聚合带宽高达 <strong>27 PB/s</strong>，比采用 NVLink 5.0 的 NVL72（130 TB/s）高出两个数量级以上（§II-B）；特斯拉的 Dojo Tile 用 InFO SoW 把 25 个 D1 芯片集成成 2D-Mesh（§II-B）。</p>

<p>但作者随后逐一指出，现有晶圆级方案并没有真正把 WSI 的潜力用在互连网络上，问题集中在<strong>计算侧</strong>和<strong>交换侧</strong>两端（§II-D，Fig. 3）。</p>

<p>计算侧的问题在于拓扑形态。大多数晶圆级计算芯片围绕 <strong>2D-Mesh</strong> 构建，其网络直径随规模以 O(√N) 的速度增长、对分带宽又低，只能形成高带宽的"本地"通信域，很难支撑高效的系统级扩展（§II-D）。而 Switch-Less Dragonfly（Dragonfly-SL）虽然用分布式晶圆级片上网络去掉了交换机、提升了可扩展性，但它只适用于直接拓扑，难以推广到 Fat-Tree 这类间接拓扑；更关键的是，源计算小芯片拿不到传统交换机才能看到的<span style="white-space:nowrap">拥塞信息</span>，严重削弱了自适应路由的效果——论文在 §V-B3 的实验显示，在自适应路由下 Dragonfly-SL 相比传统 Dragonfly 吞吐会退化 <strong>5.7–41.9%</strong>（§II-D）。</p>

<p>交换侧的问题则出在"层级"上。另一类工作（[38][39]）把 Clos/Fat-Tree 等逻辑拓扑映射到整块晶圆上，把单个交换机的端口数做大（[38] 里约 2048 端口）。但在这种组织方式下，数据包要在晶圆级交换结构内部穿越多级小芯片转发，交换时延明显高于传统单芯片交换机；而一旦系统节点数超过单块晶圆交换机的端口数，就必须搭出多层结构——在传统 Fat-Tree 已经覆盖的规模区间内，数据包要经过近两倍的交换机芯片，层级更深、端到端时延更高（§II-D）。作者把根因归结为一句：<strong>交换资源的组织方式是固定的，WSI 的高带宽优势只被用在了"单个交换机内部"，而没有用于"系统级拓扑"的构建</strong>（§II-D）。</p>

<div class="sc142-key"><p>一句话记住：计算侧的晶圆级芯片困在 2D-Mesh 里（直径大、带宽低），交换侧的晶圆级交换机困在"单个大交换机"里（时延高、扩展不灵活）——两者都没有把 WSI 的高带宽密度真正转化为系统级互连的优势。</p></div>

<h2 id="sc142-idea">三、技术创新点：把晶圆拆成"计算组"与"交换组"两块积木</h2>

<p>Wafer-Net 的关键洞察，是不再把晶圆级芯片当成"更大的计算芯片"或"更大的交换机"，而是把它们抽象成两类<strong>独立又可灵活组合</strong>的积木（§I、§III-A）：</p>

<ul>
  <li><strong>计算小芯片组（CCG）</strong>：利用晶圆上网络（NoW）把大量计算小芯片紧密组织成 2D-Mesh 等拓扑，通过 UCIe 等 die-to-die 协议构建<span style="white-space:nowrap">本地高带宽通信域</span>，从而大幅减少对交换机芯片与外部线缆的依赖。</li>
  <li><strong>交换小芯片组（SCG）</strong>：把多个交换小芯片密集集成在同一块晶圆内，物理上呈 2D-Mesh，逻辑上却能按需映射成不同层数的交换结构——这让<strong>逻辑拓扑与物理布局解耦</strong>，一个积木就能顶替传统网络里连续好几级交换层，把全局网络的层级"压缩"掉，实现<span style="white-space:nowrap">全局低时延交换</span>。</li>
</ul>

<p>系统里的小芯片分三类：计算小芯片（四边各 n<sub>c</sub> 个互连接口、共 4n<sub>c</sub> 端口、支持 UCIe）、交换小芯片（四边各 n<sub>s</sub> 个接口、共 4n<sub>s</sub> 端口，可对应 Broadcom TH-6 或 NVIDIA Spectrum-6 这类芯片）、以及放在晶圆边缘、通过 SerDes 或光 I/O 提供片外连接的 I/O 小芯片（§III-B）。SCG 按压缩的交换层数 d 分为两种：<strong>SCG-a（d=1）</strong>由 2t 个交换小芯片组成、逻辑上是两级树；<strong>SCG-b（d=2）</strong>由 3t 个交换小芯片组成、逻辑上是三级无阻塞 Clos 交换结构（§III-B）。物理实现上，论文假设片内互连采用 4 µm 线距、最多四层金属、小芯片间距控制在 300 µm 内、最小芯片边长 26 mm，计算/交换小芯片间最大带宽密度 6400 Gbps/mm、光 I/O 为 3200 Gbps/mm（§III-B）。</p>

<figure class="sc142-fig">
  <a href="/assets/sc26comm/142/fig04-wafernet-architecture.png" target="_blank" rel="noopener"><img src="/assets/sc26comm/142/fig04-wafernet-architecture.png" alt="原论文 Fig.4 rail-optimized Fat-Tree 与 Wafer-Net 架构对比" loading="lazy"></a>
  <figcaption>图 1（原论文 Fig. 4）：rail-optimized Fat-Tree 与 Wafer-Net 互连架构的对比。左图（a）是传统 GPU 集群里 rail 优化的 Fat-Tree，扩展靠堆交换机与外部线缆；右图（b）是 Wafer-Net，用 CCG 构造本地高带宽域、用 SCG 组织全局低时延交换，二者协同重构了以交换机为中心的互连范式。<span class="sc142-src">图源：Wang et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span><span class="sc142-src">图为跨栏宽图，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<p>为了让这套"压缩"不是凭经验手拍，论文还给出了一套<strong>形式化的映射框架</strong>（§III-C）。它先把任意互连网络分解成层级模型 H(T)=⟨L₀, L₁, …, L_k⟩（L₀ 是终端层，其余是交换层），再把相邻两层的连接按"同构连接组"为单位做<span style="white-space:nowrap">分层压缩变换</span>：Φ<sub>CCG</sub> 把 [L₀,L₁] 压成一个 CCG，Φ<sub>SCG-a</sub> / Φ<sub>SCG-b</sub> 分别把某个 [Lᵢ,Lᵢ₊₁] 压成一个 SCG-a / SCG-b。由于相邻的层对共享同一个中间层、不能同时压进不同模块，这个问题正好等价于"路径图上的最大权独立集"，可以用经典的动态规划在 <strong>O(k)</strong> 时间内求出最优映射（§III-C，Algorithm 1）。优化的目标，是最大化"被消除的跳数"——因为片内一跳（C<sub>w</sub>）与片外一跳（C）的时延相差近 30 倍，把尽可能多的交换层压进晶圆内部，就等于把昂贵的片外跳转换成便宜的片内跳转（§III-C）。</p>

<p>基于这套框架，论文实例化了三种代表性拓扑（§IV-A）：<strong>Fat-Tree-WN</strong> 把 Agg 与 Core 两层压成 SCG-b、把 Edge 交换机与节点压成 CCG；<strong>Megafly-WN</strong> 把每组内部的交换层压成 SCG-a、节点组独立压成 CCG；<strong>HammingMesh-WN</strong> 把每行每列的 Fat-Tree 交换结构压成 SCG-b、把每块板卡压成 CCG。三种拓扑都配套了简洁高效的最小/非最小路由与自适应路由（Fat-Tree-WN、HammingMesh-WN 用 ANCA，Megafly-WN 用 UGAL），并保证死锁自由（§IV-D）。</p>

<figure class="sc142-fig">
  <a href="/assets/sc26comm/142/fig05-system-composition.png" target="_blank" rel="noopener"><img src="/assets/sc26comm/142/fig05-system-composition.png" alt="原论文 Fig.5 Wafer-Net 系统组成" loading="lazy"></a>
  <figcaption>图 2（原论文 Fig. 5）：Wafer-Net 系统的组成。从（a）计算/交换小芯片两种规格，到（b）CCG、（c）SCG-a 两级树、（d）SCG-b 三级 Clos，再到（e）晶圆级芯片与（f）机柜——展示了小芯片、积木、晶圆、机柜之间的层级装配关系。<span class="sc142-src">图源：Wang et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span><span class="sc142-src">图为跨栏宽图，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<h2 id="sc142-exp">四、实验解读：时延、吞吐与线缆成本的全方位改善</h2>

<p>论文用 cycle-accurate 仿真器 CNSim 做了系统评估，仿真配置里 1 个周期对应 10 ns、片内一跳约 10 ns、片外一跳约 150 ns，因此片内/片外链路时延分别设为 1 与 15 个周期（§V-A，Table III）。对比对象共 8 种拓扑：Dragonfly、Dragonfly-SL、Fat-Tree、Fat-Tree-WN、Megafly、Megafly-WN、Hx4Mesh、Hx4Mesh-WN，每种 Wafer-Net 拓扑都与节点规模相近的传统对应物做公平比较（§V-A）。</p>

<p>先看<span style="white-space:nowrap">组内通信</span>（Fig. 10，最小路由）：所有 Wafer-Net 拓扑的零负载时延都显著低于基线——Fat-Tree-WN、Megafly-WN、Hx4Mesh-WN 平均降幅分别为 <strong>50.0%、35.4%、36.3%</strong>。这直接来自"每组内压缩掉一层交换、路径少了 2 跳"。在饱和吞吐上，得益于 CCG 内部 4 倍的带宽优势，Fat-Tree-WN 与 Megafly-WN 在全部流量模式下平均提升 <strong>17.1% 与 16.9%</strong>（§V-B1）。</p>

<p>再看<span style="white-space:nowrap">组间通信</span>（Fig. 11，最小路由）：Fat-Tree-WN 与 Hx4Mesh-WN 各自沿着全局路径压缩了两层交换、消掉 4 跳，零负载时延平均降低 <strong>50.6% 与 34.4%</strong>；Dragonfly-SL 与 Megafly-WN 只压缩一层、消掉 2 跳，降幅相对小一些（§V-B2）。饱和吞吐上 Fat-Tree-WN 整体最好，Megafly-WN 提升最显著——因为它的 CCG 与所有 leaf 交换小芯片全连接，提供了比 Megafly 和 Dragonfly 更多的等代价最短路（§V-B2）。</p>

<figure class="sc142-fig">
  <img src="/assets/sc26comm/142/fig11-intergroup-perf.png" alt="原论文 Fig.11 组间通信性能" loading="lazy">
  <figcaption>图 3（原论文 Fig. 11）：最小路由下不同流量模式（uniform/mixed/bittranspose/randperm）的组间通信性能，横轴为注入率、纵轴为平均时延。Wafer-Net 拓扑（虚线）的零负载时延与饱和吞吐整体优于对应传统基线（实线），其中 Fat-Tree-WN 与 Hx4Mesh-WN 因压缩两层交换、时延降幅最明显。<span class="sc142-src">图源：Wang et al., SC ’26, © IEEE（原论文 Fig. 11），中文说明由本文整理。</span></figcaption>
</figure>

<p>自适应路由的实验进一步说明了 Wafer-Net 为何能保住负载均衡能力（Fig. 12、Fig. 13）：Wafer-Net 保留了全局路径上的交换小芯片，能直接拿到局部拥塞信息，因此 Megafly-WN 在对抗性流量下表现接近 Megafly、在热点流量下甚至反超；而 Dragonfly-SL 因为去掉了交换机、源小芯片拿不到拥塞信息，饱和吞吐比 Dragonfly 退化 5.7–41.9%（§V-B3）。</p>

<p>真实工作负载的结论同样成立。在 NERSC 的四条 HPC trace（Multigrid、CNS、Nekbone、MOCFE）上，Wafer-Net 拓扑一致地大幅降低零负载时延并整体提高吞吐容量；其中 Fat-Tree-WN 在 CNS、Multigrid、Nekbone 上零负载时延最低，MOCFE 下则由 Hx4Mesh-WN 拿下最低时延（仅 <strong>5.9 个周期</strong>），Megafly-WN 则在 CNS 与 Multigrid 上对 Megafly 的吞吐提升最明显（§V-B4，Fig. 14）。在两条通信 motif 上（Fig. 15）：FFT3D（All-to-All）下 Fat-Tree-WN 平均时延仅 <strong>44.9 个周期，比 Fat-Tree 降低 53.6%</strong>；DL（AllReduce）下 Fat-Tree-WN 时延 <strong>53.7 个周期，降低 62.0%</strong>（§V-B4）。</p>

<figure class="sc142-fig">
  <img src="/assets/sc26comm/142/fig15-motifs.png" alt="原论文 Fig.15 通信 motif 性能" loading="lazy">
  <figcaption>图 4（原论文 Fig. 15）：自适应路由下两条通信 motif 的性能——（a）FFT3D（All-to-All）与（b）DL（AllReduce）。Fat-Tree-WN 在 FFT3D 下平均时延仅 44.9 周期（降 53.6%）、在 DL 下 53.7 周期（降 62.0%），Megafly-WN 与 Hx4Mesh-WN 也相对各自基线大幅降低时延。<span class="sc142-src">图源：Wang et al., SC ’26, © IEEE（原论文 Fig. 15），中文说明由本文整理。</span></figcaption>
</figure>

<p>除了性能，论文还做了严格的成本核算（§IV-C，Table II，约 65K 节点、64 端口交换机）。因为晶圆级封装与传统系统在制造、供电、散热上的成本口径不同，论文只比较"外部线缆"与"机柜占用"这两项可同口径衡量的成本。按市场价格对 NVIDIA IB HDR 200 Gb/s 光缆做线性拟合得到单位带宽成本模型后，估计每根 5 m 铜缆约 $414.2、每根 30 m 光缆约 $2,117.8（§IV-C）。结果显示：Fat-Tree-WN 与 Hx4Mesh-WN 省下的光缆最多，分别节省 <strong>$165.94M（54.5%）</strong> 与 <strong>$138.79M（62.6%）</strong>；Dragonfly-SL 与 Megafly-WN 分别省 $27.36M（22.1%）与 $27.57M（21.9%）（§IV-C）。按每机柜每月 $599 的托管成本估算，Fat-Tree-WN、Megafly-WN、Hx4Mesh-WN 每年还能分别省约 <strong>$3.52M、$3.26M、$1.32M</strong>（§IV-C）。此外，Fat-Tree-WN 因为把 Edge 层吸收进了 CCG，交换机芯片数量减少了 <strong>40%</strong>（§IV-C）。</p>

<div class="sc142-tbl">
<table>
  <thead>
    <tr><th>拓扑</th><th>有效直径</th><th>交换机芯片</th><th>光缆</th><th>机柜</th><th>光缆成本节省</th></tr>
  </thead>
  <tbody>
    <tr><td>Fat-Tree</td><td>6</td><td>5,120</td><td>131,072</td><td>608</td><td>—</td></tr>
    <tr><td>Fat-Tree-WN</td><td>2</td><td>3,072</td><td>65,536</td><td>118</td><td>$165.94M（54.5%）</td></tr>
    <tr><td>Megafly</td><td>5</td><td>4,160</td><td>33,280</td><td>585</td><td>—</td></tr>
    <tr><td>Megafly-WN</td><td>3</td><td>4,160</td><td>33,280</td><td>131</td><td>$27.57M（21.9%）</td></tr>
    <tr><td>Hx4Mesh</td><td>8</td><td>3,072</td><td>98,304</td><td>301</td><td>—</td></tr>
    <tr><td>Hx4Mesh-WN</td><td>4</td><td>3,072</td><td>32,768</td><td>118</td><td>$138.79M（62.6%）</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 Table II（约 65K 节点、64 端口交换芯片的关键规格对比；有效直径为忽略片内跳后的口径）。</p>
</div>

<p>论文在讨论部分也把边界交代得清楚（§VI）：Wafer-Net 同时适用于间接与直接拓扑，Dragonfly-SL 正是"只用了 CCG 压缩"这一特殊情形；映射框架不依赖任何特定拓扑族，凡能分解成层级模型 H(T) 的网络都可套用。至于良率与容错，chiplet 式 WSI 可以在集成前筛选已知良品裸片（KGD），且分层交换结构天然容纳冗余小芯片与备用链路，为容错晶圆级系统提供了结构基础；散热方面则可通过限制单片晶圆上的 CCG/SCG 数量来约束功率密度（§VI）。</p>

<div class="sc142-school"><p><strong>CCG 与 SCG 为什么能互补？</strong>传统网络里"算"与"交换"是两套硬件：计算节点通过外接线缆连到交换机，级数越多、片外跳越多、线缆越贵。Wafer-Net 的思路是把"离算力最近的那一层交换"直接压进计算晶圆（CCG），把"离算力远的全局交换层"压进交换晶圆（SCG）——前者换来本地高带宽、少片外跳，后者换来全局低时延、少层级。二者一结合，就把"以交换机为中心"的重型拓扑，改造成了"本地紧、全局简"的分层结构。</p></div>

<h2 id="sc142-end">小结</h2>

<p>Wafer-Net 的价值，在于它把晶圆级集成从"更大的芯片 / 更大的交换机"这两个老思路里解放出来，转而用 CCG 与 SCG 两类可组合积木，把主流互连拓扑重构成"本地高带宽 + 全局低时延"的分层结构，并配了一套形式化的压缩映射框架和动态规划算法来保证映射最优。仿真与成本分析显示，三种实例化拓扑在零负载时延、饱和吞吐、真实工作负载与光缆成本上都一致优于传统对应物与晶圆级基线，最高把光缆成本省下 62.6%、把 AllReduce 时延压低 62.0%。</p>

<p>当然，正如作者在 §VI 所承认的，论文的成本比较只覆盖外部线缆与机柜占用两项，晶圆级封装自身的制造、供电、散热成本还没有统一口径可比；热管理需要靠限制单片晶圆上的积木数量来约束功率密度，代价是更多机柜与更低集成度。这些，都是这条技术路线走向真实落地前必须补齐的账。</p>

<h2 id="sc142-authors">作者与团队</h2>

<p>论文全部 5 位作者均来自<span style="white-space:nowrap">国防科技大学计算机学院</span>（College of Computer Science and Technology, National University of Defense Technology，长沙）。其中 <strong>Zhenghao Wang 与 Qiang Wang 为共同第一作者</strong>（论文标注二人贡献等同），<strong>Mingche Lai 为通讯作者</strong>（corresponding author），另两位作者为 Jiaqing Xu 与 Jinbo Xu（以上署名与分工信息据论文作者页，作者中文译名以拼音为准）。本文工作受国家重点研发计划资助（Grant No. 2025YFB3003102，见论文致谢）。</p>

<h2 id="sc142-ref">参考资料</h2>

<ol>
  <li>Wang, Z., Wang, Q., Lai, M., Xu, J., &amp; Xu, J. <em>Wafer-Net: A Flexible Hierarchical Interconnection Architecture Based on Wafer-Scale Integration</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>论文可复现性工件（基于 CNSim 仿真器的 Artifact A1）：https://doi.org/10.5281/zenodo.22091789</li>
</ol>
