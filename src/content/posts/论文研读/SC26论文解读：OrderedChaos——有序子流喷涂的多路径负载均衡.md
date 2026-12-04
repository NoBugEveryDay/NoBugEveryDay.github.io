---
title: "SC26 论文解读：Ordered Chaos——有序子流喷涂的多路径负载均衡"
date: 2026-12-04T16:30
slug: ordered-chaos-multipath-balancing
categories: [论文研读]
tags: [多路径, 负载均衡, 丢包检测, 数据中心网络, AI训练, 高性能计算, RDMA]
description: "有序子流喷涂 RSS 与精确丢包检测 PFLD 协同：尾流完成时间最高改善 3×、超时恢复最多消除 99%、集合与训练通信最多加速 35%。"
---

在大规模 AI 训练和紧耦合 HPC 里，动辄数万张加速器一跑就是几周甚至几个月，传输层“能不能及时发现并恢复丢包”直接决定结果产出时间和集群效率。但数据中心网络的多路径负载均衡长期困在一个两难里：ECMP 这类保序方案保住了丢失语义，却用不好路径多样性；逐包喷涂把负载摊匀了，却抹掉了快速、精确检测丢包所需的顺序信号。这篇 SC26 论文《Ordered Chaos：Towards Adaptive Multipath Load Balancing with Precise Fast Loss Detection》给出的解法是 Ordered Chaos：端侧把每条流确定性拆成少量“有序子流”喷涂到多条路径（Reactive Subflow Spraying，RSS），再配上接收端驱动的精确快速丢包检测（Precise Fast Loss Detection，PFLD），两者协同，在一个 RTT 内分清乱序与真正的丢包。论文给出的数字是——尾流完成时间最高改善 3 倍、超时恢复最多消除 99%、集合与训练通信最多加速 35%。

<!-- more -->

<style>
  .post-body .sc111-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc111-tbl { overflow-x: auto; }

  .sc111-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc111-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc111-notice::before { color: #d9a545; } }
  .sc111-notice p { margin: 0.35rem 0; }

  .sc111-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc111-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc111-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc111-toc li { margin: 0.15rem 0; }
  .sc111-toc a { color: var(--accent); text-decoration: none; }

  .sc111-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc111-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc111-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc111-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc111-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc111-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc111-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc111-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc111-fig .sc111-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc111-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc111-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc111-key::before { color: var(--accent); } }
  .sc111-key p { margin: 0.3rem 0; }

  .sc111-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc111-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc111-school p { margin: 0.3rem 0; }

  .sc111-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc111-tbl td {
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

<section class="sc111-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Ordered Chaos: Towards Adaptive Multipath Load Balancing with Precise Fast Loss Detection</em>（Tommaso Bonato 等，ETH Zürich / Microsoft 等，SC ’26；中文可译《有序混沌：面向自适应多路径负载均衡与精确快速丢包检测》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc111-toc">
  <ol>
    <li><a href="#sc111-bg">问题背景</a></li>
    <li><a href="#sc111-limit">现有方法的局限性</a></li>
    <li><a href="#sc111-method">技术创新点</a></li>
    <li><a href="#sc111-exp">实验解读</a></li>
    <li><a href="#sc111-end">小结</a></li>
    <li><a href="#sc111-authors">作者与团队</a></li>
    <li><a href="#sc111-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc111-stats">
  <div class="sc111-stat"><b>≤3×</b><span>尾流完成时间改善</span></div>
  <div class="sc111-stat"><b>99%</b><span>超时恢复消除（对比 ECMP）</span></div>
  <div class="sc111-stat"><b>35%</b><span>ring all-reduce 加速</span></div>
  <div class="sc111-stat"><b>28%</b><span>LLaMA-7B 通信时间降幅</span></div>
  <div class="sc111-stat"><b>&lt;20 µs</b><span>单 RTT 内丢包检测（RTO 60–80 µs）</span></div>
  <div class="sc111-stat"><b>&lt;100 KiB</b><span>PFLD 每 NIC 内存（1000 流）</span></div>
</div>

<h2 id="sc111-bg">一、问题背景：丢包，被低估的性能杀手</h2>

<p>论文开篇就把场景钉死在“规模”上：大规模 AI 训练与紧耦合 HPC 作业要占用数万张加速器、连续运行数周乃至数月，传输层检测并恢复丢包的能力，因此成了结果产出时间与集群效率的直接因子（§I）。而在这类环境里，丢包不是偶发事故，而是由多种原因共同造成的常态——瞬时拥塞、尾丢弃（tail drop）、链路故障，以及由老化光模块、硬件故障、链路劣化带来的持续报文损坏（packet corruption）都在其中（§I）。</p>

<p>这条判断有生产数据背书。论文引用已有测量指出，交换机间与板卡间的丢失事件（包括静默丢包与链路损坏后被丢弃的报文）约占网络性能异常相关丢包的 18%，这类事件平均要花约 161 分钟才能定位，且占了“定位耗时超过 180 分钟”的丢包中的一半（§II-A）。端到端丢包率则长期稳定在 10⁻⁵ 到 10⁻⁴ 量级（§II-A）。更麻烦的是，损坏丢包会沿着多跳路径复合：若单链路的损坏概率是 p<sub>link</sub>，一条 h 跳路径的端到端失败率近似为 h·p<sub>link</sub>。论文按单链路 5×10⁻⁵、典型 6 跳路径估算，端到端丢包率约达 3×10⁻⁴（§II-A）——这正好落在测量研究所报告的区间内，也意味着网络几乎“时刻”都在经历某种故障或恢复事件。</p>

<p>于是核心矛盾浮出水面：现代数据中心的无损/尽力而为网络为了吞吐和韧性，普遍暴露多条并行路径；但如何在“既有丢包又有乱序”的情况下，把路径多样性稳定地转化为应用性能，仍是一个悬而未决的问题（§I）。论文的切入点，正是“多路径负载均衡”与“快速精确丢包检测”这一对看似不可兼得的目标。</p>

<figure class="sc111-fig">
  <img src="/assets/sc26comm/111/fig01-overview.png" alt="原论文 Fig.1 Ordered Chaos 系统总览" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：RSS+PFLD 方案总览。左（a）展示 16 条子流在对称与非对称胖树拓扑下跑 tornado 模式时，RSS 如何把流量重新分配到各输出链路、收敛到理想分布（虚线）；右（b）比较不同方案在 incast 负载下第 99 百分位丢包检测延迟——含损坏丢包（约 10⁻⁵）时，RTO 恢复需 60–80 µs，而 PFLD 在一个 RTT 内（&lt;20 µs）即检测出拥塞与损坏两类丢包。它说明：PFLD 的检测速度比超时恢复快了一个量级，是全篇“精确快速”定位的由来。<span class="sc111-src">图源：Bonato et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc111-limit">二、现有方法的局限性：保序与喷涂的两难</h2>

<p>主流负载均衡方案大体分两派，各有代价（§II，Fig. 2）。第一派以 ECMP 为代表：它对流的五元组做哈希，为整条流选定一条固定路径。它的优点是保序、实现简单，但哈希的静态映射会碰撞——某些链路被过载、另一些却闲置，而且无法对非对称、拥塞或故障做出自适应（§I）。它的改良版 PLB 能通过偶尔重路由减少持续碰撞，但仍是粗粒度的“按流”操作，用不满路径多样性（§I）。</p>

<p>第二派是“逐包喷涂”（packet spraying），即 RPS 及其自适应变体 REPS、AR 等，把每个报文独立地摊到各路径上，负载均衡效果最好，却摧毁了传统传输层赖以实现快速丢包恢复的顺序信号：端侧无法立刻区分“真的丢了”和“只是慢到了”（§I）。产业界——Ultra Ethernet、Falcon、SRD、NVIDIA ConnectX-8 与 BlueField-3——都在拥抱支持乱序的传输与逐包喷涂，可乱序之后怎么办，恰恰是留白处（§I）。</p>

<p>针对乱序下的丢包检测，现代 DPU 常用硬件位图加每队列对（QP）的 gap 定时器，最终能靠超时兜底检测出所有丢包（含损坏丢包），但缺的是显式网络信号；于是近年不少系统转向交换机侧的“报文裁剪”（packet trimming）——队列满时把数据包的载荷剥掉、只把头发给接收端，让其立刻发 NACK（§II-B）。问题在于，损坏丢包发生在报文进入交换机队列之前的 PHY/MAC 层，交换机根本来不及产生裁剪头。因此，尽力而为传输只能退回保守的硬件超时，把损坏丢包的检测拖慢一个数量级，直接顶高 P99 尾延迟（§I、§II-B）。</p>

<p>一句话概括现状：ECMP/FlowBender 保住了顺序却用不好路径，RPS/REPS 用好了路径却丢了顺序——这正是论文要打破的“混沌”困局。</p>

<h2 id="sc111-method">三、技术创新点：有序子流喷涂 + 精确快速丢包检测</h2>

<p>论文的核心洞察是：<strong>只要保住“足够”的顺序结构，就能在不牺牲细粒度多路径利用率的前提下，实现快速、确定性的丢包信号</strong>。据此，Ordered Chaos 给出两个协同的贡献：<span style="white-space:nowrap">响应式子流喷涂</span>（RSS）与<span style="white-space:nowrap">精确快速丢包检测</span>（PFLD），且全部端侧部署、无需改动交换机（§I）。</p>

<h3>RSS：在“按流哈希”与“逐包喷涂”之间开新档位</h3>

<p>RSS 通过轮询映射，把一条流确定性拆成 σ 条<span style="white-space:nowrap">有序子流</span>，每条子流承载一段可预测的报文子序列，并在子流内部严格保序（§III-A）。σ 是一个可调的负载均衡粒度旋钮：σ=1 退化为静态 ECMP，σ 越大越接近逐包喷涂；论文固定取 σ=16，在高基数网络里平衡路径多样性与乱序开销（§III-A）。与 MPTCP 不同，RSS 在所有路径间共享同一份流状态，无需为每条子流维护独立状态机（§III-A）。</p>

<p>RSS 的“响应式”体现在：它按固定周期 τ 评估路径质量，在每个周期只把“表现最差”的那条子流迁移走，依据的是端侧就能拿到的信号——平均 RTT 或 ECN 标记比例（§III-B）。子流的去向由报文头里的 16 位<span style="white-space:nowrap">熵值</span>（EV）决定，RSS 通过改写这个 EV 来“借用”交换机现成的 ECMP 哈希，从而做到近即时换路、却无需任何交换机改动；以太网/RoCE 里的 UDP 源端口或 IPv6 流标签、Ultra Ethernet 的 entropy 字段都能充当这个 EV 来源（§III-B、§III-C）。更新周期 τ 配了一个小随机抖动，避免不同流之间全局同步引发网络振荡（§III-B）。</p>

<h3>PFLD：用“有序”换来的精确丢包检测</h3>

<p>PFLD 是接收端驱动的丢包检测机制。因为轮询喷涂把 PSN 为 p 的报文固定分给“p mod σ”那条子流，所以接收端可以为每条流维护一个 512 位位图，标记已收报文、发现“先到的后继报文露出了前面的空洞”即可确定丢包并立即发 NACK，请求精确重传（§IV-A）。关键巧思在于，RSS 重路由一条子流时，会把 EV 设为“下一条要发报文的 PSN 的低 16 位”——这样 EV 既保留了子流身份（低 log₂σ 位），又天然标记了这段新有序区间的起点，接收端无需额外握手就能恢复区间起点 PSN（§IV-A）。</p>

<p>这套“PSN 编码进 EV”的设计把状态压到了极致。论文对比了四种 PFLD 变体（Table I）：无限内存版要按带宽延迟积存每包 PSN；固定路径版要每条路径一个期望 PSN 计数器加位图；基于代际的版本还要再加每代计数器。而 PSN-Based 版只需一个 512 位位图——在 400 Gb/s、10 µs RTT、4 KiB MTU 下，即便 1000 条活跃流，单 NIC 内存也低于 100 KiB，而无限内存版要到约 480 KiB（§IV-A，Fig. 5）。</p>

<figure class="sc111-fig">
  <img src="/assets/sc26comm/111/fig04-psn-pfld.png" alt="原论文 Fig.4 PSN 与 PFLD 丢包检测" loading="lazy">
  <figcaption>图 2（原论文 Fig. 4）：PSN-Based PFLD 的操作原理示意（仅展示 4 条子流中的第一条）。发送端用 EV = bPSN 标记区段起点，接收端把收到的 PSN 抬升进绝对窗口、在位图（BitMap）里打标记，发现“最大已收 PSN 与首个未置位之间的空洞”即判定丢包并发送 NACK，发送端收到后重传（RTX）。它说明：PFLD 靠“子流内有序 + 位图”就能精确、确定性地定位丢失，而无需交换机协助或每包状态。<span class="sc111-src">图源：Bonato et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<figure class="sc111-fig">
  <img src="/assets/sc26comm/111/fig03-rss-pfld.png" alt="原论文 Fig.3 RSS 有序子流喷涂" loading="lazy">
  <figcaption>图 3（原论文 Fig. 3）：RSS+PFLD 的详细机制示意（σ=4 子流）。图中标注了数据包、尾探针（Tail Probe）、主动探针（Proactive Probe）、周期探针与消息结束探针在发送端与接收端之间的流动，以及每个 EV 值对应不同物理路径。它说明：RSS 的有序子流与 PFLD 的探针是如何配合，把“乱序喷涂”重新组织成可精确检测丢失的结构。<span class="sc111-src">图源：Bonato et al., SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<p>单纯靠“后续报文露出空洞”还不够，三种边界情况需要探针补齐（§IV-B）：</p>

<div class="sc111-tbl">
<table>
  <thead>
    <tr><th>探针类型</th><th>解决的场景</th><th>工作方式</th></tr>
  </thead>
  <tbody>
    <tr><td>尾探针（tail probe）</td><td>EV 变更前 / 子流末尾的“最后若干包”丢失，无后继包可露洞</td><td>每个子流末数据包后追加 header-only 探针，携带“应已收到的最后 PSN”，让接收端补齐 NACK</td></tr>
    <tr><td>主动探针（proactive probe）</td><td>连续丢包突发，检测被无限推迟到 RTO</td><td>周期性发送 header-only 低优先级探针同步 PSN，收到即 NACK 缺失报文</td></tr>
    <tr><td>重传探针（RTX probe）</td><td>重传包本身再丢，PSN 不再顺序</td><td>每个重传包配一个探针，探针到而数据包没到即 NACK</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §IV-B 与 Fig. 3。可选地，还可为探针保留不到低优先级队列 0.2% 的交换机缓冲余量，以避免探针自身被拥塞丢弃（§IV-B4）。</p>
</div>

<p>PFLD 放在接收端有两个好处：接收端是“第一个握有丢失实锤”的一方（同一条有序子流上，更晚的包或探针已经到了、更早的 PSN 却还没到）；而且它能立刻对精确的空洞发 NACK——发送端只能看到“缺了 ACK”，却可能误判为 ACK 合并、ACK 丢失或反向延迟（§IV-A）。探针或 NACK 本身若丢了，PFLD 会退回常规超时兜底，正确性不受影响、只影响及时性（§IV-B）。</p>

<div class="sc111-school">
<p><strong>熵值（EV）与 ECMP 哈希是什么关系。</strong>ECMP 靠对流五元组做哈希来选路，因此“改哪个字段能让报文走不同路径”就成了一把钥匙。RSS 直接改写报文头里一个 16 位的“熵字段”（可以是 UDP 源端口、IPv6 流标签，或 Ultra Ethernet 的 entropy 字段），让交换机原有的 ECMP 哈希自然地把该子流导向新路径——这就是它“不改交换机、端侧即可换路”的底层依据（§III-C）。</p>
</div>

<div class="sc111-key"><p>一句话记住：RSS 把流拆成少量<span style="white-space:nowrap">有序子流</span>、只重路由最差的一条，保留了“子流内有序”的结构；PFLD 再拿这份结构做接收端位图检测 + 三类探针，把拥塞、损坏、尾、重传四类丢包都在一个 RTT 内精确识别。两者互相成就——有序子流给 PFLD 提供信号，PFLD 的及时反馈又让 RSS 敢激进换路。</p></div>

<h2 id="sc111-exp">四、实验解读：从微基准到 DPU 原型</h2>

<p>实验基于 htsim 模拟器与 ATLAHS 工具链，跑在一个 1024 节点、64 口交换机的双层胖树拓扑上，MTU 4 KiB、链路延迟 1.5 µs（最小 RTT 12 µs）（§V-A）。设定了对称（全 400 Gb/s）与非对称（16 台聚合交换机中有 4 台的链路被压到 100 Gb/s）两种网络，拥塞控制统一用 MPRDMA，只替换各方案的选路逻辑；损坏丢包率默认 5×10⁻⁵，并在 10⁻⁶ 到 10⁻⁴ 区间验证过结论稳健（§V-A）。对比基线覆盖 ECMP、PLB、Flowlet、RPS、REPS，以及“RSS + RACK-TLP”这一近似 Falcon 架构的组合，用来单独剥离 PFLD 相对发送端启发式（RACK-TLP）的增益（§V-A）。</p>

<p>微基准结果很直白（§V-B，Fig. 7）：在 8:1 incast 下，开裁剪、无损坏时，REPS/RSS/RPS 等细粒度方案表现最好；一旦关掉裁剪，只有 RSS+PFLD 能维持同样性能，因为它靠探针更快发现丢失。含损坏丢包时，即便开着裁剪，其他方案仍受困于损坏丢包，而 RSS+PFLD 的第 99 百分位流量完成时间约是 ECMP 的一半。在 4 MiB tornado 模式下、关闭裁剪且含损坏时，RSS+PFLD 在 P99 上领先最高约 2.5×（§V-B）。更关键的是超时次数：PFLD 把超时重传相对 ECMP 削减了 99%，且无论开关裁剪都成立（§V-B）。</p>

<p>AI 集合通信的增益同样可观（§V-C）。8 MiB ring all-reduce 上，PFLD 与 RACK-TLP 因提供了精确丢包信号而显著优于其余方案，拿到约 35% 的加速；两者中位数几乎一致，P99 上 RACK-TLP 仅微弱领先（约 4.1 ms 对 4.2 ms）（§V-C，Fig. 8）。Fig. 9 展示了更微妙的收益：配 PFLD 时，各流的完成时间收敛到少数几个由跳数决定的稳定值；没有 PFLD 时则乱作一团，部分流超时卡住、拖累整环同步并诱发 incast（§V-C）。</p>

<figure class="sc111-fig">
  <img src="/assets/sc26comm/111/fig11-rto.png" alt="原论文 Fig.11 RTO 超时恢复对比" loading="lazy">
  <figcaption>图 4（原论文 Fig. 11）：128 节点 all-to-all（每方向 4 MiB、最多 32 个并发发送者）中，各方案每次运行的平均 RTO（重传超时）事件数（对数坐标）。无裁剪时 RSS+PFLD 仅 0.08 次、开裁剪 49.51 次；RSS+RACK-TLP 为 149.42/132.49 次；而 ECMP、PLB、Flowlet、RPS、REPS 等均超过 22 万次。它说明：PFLD 把“超时”从常态变成了例外，这是尾延迟改善的根因。<span class="sc111-src">图源：Bonato et al., SC ’26, © IEEE（原论文 Fig. 11），中文说明由本文整理。</span></figcaption>
</figure>

<p>all-to-all 的结果同样印证这一点：PFLD 把平均每轮的超时次数从其余方案的二十多万次压到个位数乃至趋近于零，让“超时”从常态变成例外——这正是尾延迟改善的根因（§V-C，Fig. 11）。端到端训练上，LLaMA-7B 的暴露通信时间相对 ECMP 下降 28%，相对 REPS/RPS 再快 10%（§V-C，Fig. 12）。</p>

<p>HPC 侧，论文回放了 ICON、LAMMPS、MILC 三类应用的 MPI 痕迹。真实痕迹留给“纯负载均衡”的空间有限，RSS+PFLD 的主要收益来自更快更准的丢包恢复，从而压短尾延迟、缩短通信阶段（§V-D，Fig. 13）。在通信占比最重的 MILC 上，PFLD 相对 RACK-TLP 把尾流完成时间提升约 1.6×，通信专用时间相对 ECMP 最多缩短 15%（§V-D）。数据中心风格的 Google RPC 负载（80% 负载、约 10 万条流）里，10 KiB–1 MiB 消息的 P99 流完成时间近乎减半，大于 1 MiB 消息的中位流完成时间再降约 41%（§V-E，Fig. 16）。</p>

<p>参数敏感性（§V-F，Fig. 14）显示，σ 取 16 或 32 收益趋平，τ 宜取 RTT 的小整数倍。最后，作者在一个可编程 DPU 原型上验证了可行性（§VI）：重传探针零开销，尾探针在 4 KiB 最小消息上约 6% 开销、超过 128 KiB 后收敛到零；在模拟 0.001 损坏率下，PFLD 的重传次数与丢包数完全相等、零虚假重传；加入尾探针后平均流完成时间对 1 MiB 消息最多缩短 2.48×（§VI，Fig. 17）。</p>

<h2 id="sc111-end">小结</h2>

<p>Ordered Chaos 回答的是一个看似无解的问题：多路径负载均衡与精确快速丢包检测，真的只能二选一吗？它的答案是“不必”——把流拆成少量有序子流，在“保序”与“喷涂”之间开出一个新档位，再用这份子流内有序的结构支撑接收端位图检测与三类探针，最终在一个 RTT 内分清乱序与丢失。落到数据上，是尾流完成时间最高 3 倍改善、超时恢复最多 99% 消除、集合与训练通信最多 35% 加速，且全程无需交换机改动。</p>

<p>更值得留意的是它的工程姿态：RSS+PFLD 把每流状态压到“几个子流计数器 + 一个接收端位图”的量级，并用 DPU 原型证明探针开销可忽略。当 Ultra Ethernet 等新规范把业界整体推向“性能优先的乱序传输”时，这篇论文补上的，正是这段“有序混沌”里最容易漏掉的可靠性一环。</p>

<h2 id="sc111-authors">作者与团队</h2>

<p>论文共 12 位作者。第一作者 Tommaso Bonato 来自<span style="white-space:nowrap">苏黎世联邦理工学院</span>（ETH Zürich）与 Microsoft（论文脚注注明其已离开 Microsoft）；资深作者 Torsten Hoefler 是 ETH Zürich 的高性能计算与网络方向教授，Abdul Kabbani 是 Microsoft 网络方向的资深研究者（PLB、FlowBender、REPS 等负载均衡工作的作者之一）。其余作者来自 Microsoft 各团队、ETH Zürich、MIT（Benoit Pit-Claudel，已加入 Amazon）与 Columbia University（Pei-Huan Tsai）（以上单位信息均据论文作者页）。这是一篇“学界系统研究 × 云厂商网络工程”联手之作。</p>

<h2 id="sc111-ref">参考资料</h2>

<ol>
  <li>Bonato, T., Ghalayini, A., Gebara, N., Pit-Claudel, B., Li, J., Khalilov, M., Piccolboni, L., Reda, W., Tsai, P.-H., Ji, T., Kabbani, A., &amp; Hoefler, T. <em>Ordered Chaos: Towards Adaptive Multipath Load Balancing with Precise Fast Loss Detection</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>论文开源与复现仓库（含 htsim 实现、实验清单与复现脚本）：https://github.com/tommasobo/SC26_OrderedChaos</li>
  <li>归档 Artifact（Zenodo DOI）：https://doi.org/10.5281/zenodo.21542397</li>
</ol>
