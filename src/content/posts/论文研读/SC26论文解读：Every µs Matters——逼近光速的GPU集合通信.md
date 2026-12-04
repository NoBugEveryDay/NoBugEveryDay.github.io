---
title: "SC26 论文解读：Every µs Matters——逼近光速的 GPU 集合通信"
date: 2026-12-04T13:00
slug: microsecond-latency-gpu-collectives
categories: [论文研读]
tags: [GPU, 集合通信, 高性能计算, 低延迟, 大模型推理, 互连网络, NCCL]
description: "无屏障同步、对称内存与组播逼近光速下界：GPU 集合通信小消息延迟 11.0→2.37 µs，大模型推理 ITL 最高降 13%。"
---

在 GPU 集群里，带宽通常是被优先优化的指标，但大模型推理正把另一件事逼到台前——延迟。这篇 SC26 论文《Every µs Matters：Achieving Near Speed-of-Light Latency in GPU Collectives》给出两个扎眼的数字：在 4 张 GB200 上，一次小消息 AllReduce 的延迟，标准 NCCL ring 需要 11.0 µs，作者的新内核把它压到 2.37 µs；而在 2 卡、128 字节的最小规模上，新内核距离实测 1.404 µs 的硬件“光速下界”只有约 7% 的开销。对 decode 主导的长上下文推理来说，每省下 1 µs 大约对应 0.9% 的成本下降——这正是论文标题“每一微秒都重要”的由来。

<!-- more -->

<style>
  .post-body .sc012-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc012-tbl { overflow-x: auto; }

  .sc012-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc012-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc012-notice::before { color: #d9a545; } }
  .sc012-notice p { margin: 0.35rem 0; }

  .sc012-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc012-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc012-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc012-toc li { margin: 0.15rem 0; }
  .sc012-toc a { color: var(--accent); text-decoration: none; }

  .sc012-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc012-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc012-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc012-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc012-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc012-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc012-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc012-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc012-fig .sc012-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc012-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc012-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc012-key::before { color: var(--accent); } }
  .sc012-key p { margin: 0.3rem 0; }

  .sc012-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc012-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc012-school p { margin: 0.3rem 0; }

  .sc012-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc012-tbl td {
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

<section class="sc012-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Every µs Matters: Achieving Near Speed-of-Light Latency in GPU Collectives</em>（Siyuan Shen 等，ETH Zürich / NVIDIA，SC ’26；中文可译《每一微秒都重要：逼近光速的 GPU 集合通信》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc012-toc">
  <ol>
    <li><a href="#sc012-bg">问题背景</a></li>
    <li><a href="#sc012-limit">现有方法的局限性</a></li>
    <li><a href="#sc012-method">技术创新点</a></li>
    <li><a href="#sc012-exp">实验解读</a></li>
    <li><a href="#sc012-end">小结</a></li>
    <li><a href="#sc012-authors">作者与团队</a></li>
    <li><a href="#sc012-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc012-stats">
  <div class="sc012-stat"><b>11.0 → 2.37 µs</b><span>4 卡 GB200 小消息 AllReduce 延迟</span></div>
  <div class="sc012-stat"><b>1.404 µs</b><span>实测光速（SoL）下界</span></div>
  <div class="sc012-stat"><b>≈7%</b><span>2 卡 128B 相对 SoL 的开销</span></div>
  <div class="sc012-stat"><b>13%</b><span>推理 ITL 最大降幅（4 GPU）</span></div>
  <div class="sc012-stat"><b>$11+</b><span>每 1M token 估算节省（8 GPU）</span></div>
  <div class="sc012-stat"><b>0.9%</b><span>每省 1 µs 的推理成本降幅</span></div>
</div>

<h2 id="sc012-bg">一、问题背景：为什么每一微秒都重要</h2>

<p>GPU 的<span style="white-space:nowrap">集合通信</span>（collective communication）——比如 AllReduce、AllGather 这类让多块 GPU 交换并归约数据的操作——长期以来都是围绕“带宽”来优化的。但随着工作负载的迁移，延迟开始取代带宽，成为真正卡脖子的那一环。论文在第一段就点明了这个转折（§I）：大语言模型推理，尤其是 decode（逐词生成）主导的长上下文场景，是延迟敏感性的最典型代表。</p>

<p>为什么是推理？因为大模型装不进一块卡。论文举的例子是 DeepSeek-V3 级别的模型，服务至少需要 8 张 H200（§I）。而在<span style="white-space:nowrap">长上下文</span>、小 batch 的<span style="white-space:nowrap">张量并行</span>（tensor parallel，TP）推理里，序列越长，KV-cache 占的显存越多，batch size 被迫调小；于是 decode 每一步都要频繁地做一次“消息很小”的 AllReduce。消息一小，传输时间就短，真正决定总耗时的就不再是带宽，而是每次通信“发起—同步—完成”的固定开销，也就是延迟。论文指出，代码生成、智能体式工作流这类应用，单次请求可能要生成数百万个 token，微秒级的开销会一次次累加起来，直接落到性能和成本头上（§I）。</p>

<p>这已经不是学术上的担心。vLLM、SGLang、TensorRT-LLM 这些主流推理框架，都早已把“通信延迟”当成一等优化目标，甚至各自手写了低延迟的 AllReduce 内核（§I）。换句话说，谁把这一微秒抠下来，谁就赢了。</p>

<p>延迟敏感也不只是 AI 的专利。论文补充道：许多传统科学与 HPC 应用——时间步进循环、粒子模拟——会在高度同步的相位里频繁做小规模的全局归约，通信延迟同样落在关键路径上，限制强扩展。此前的 LLAMP 工作就实测过，MILC、LULESH 这类广泛使用的 HPC 负载对集合通信延迟是“可测量的敏感”（§I）。</p>

<p>至于“每一微秒”到底值多少钱，论文算了一笔账：按 CoreWeave 按需价格 4 张 GB200 每小时 42 美元，把输出吞吐折算成每 100 万输出 token 的成本，则 AllReduce 延迟每减少 1 µs，推理成本大约下降 0.9%。单看这 0.9% 似乎不多，但在现代大模型服务“万亿 token”量级下，它会滚成可观的数字（§I）。</p>

<figure class="sc012-fig">
  <img src="/assets/sc26comm/012/fig01-intro.png" alt="原论文 Fig.1 长上下文 LLM 推理中的延迟敏感集合通信与微基准" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：长上下文、小 batch 张量并行（TP）LLM 推理中，许多小 AllReduce 落在词元生成的关键路径上，让集合通信延迟成为核心瓶颈；右侧微基准显示本文的 NCCL 低延迟内核把 4 张 GB200 上的小消息 AllReduce 延迟从 11.0 µs 压到 2.37 µs，逼近光速（SoL）下界。它说明：这一系列延迟敏感的小集合操作正是本文要优化的对象，也是“每一微秒都重要”的由来。<span class="sc012-src">图源：Shen et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc012-limit">二、现有方法的局限性：屏障同步卡在哪</h2>

<p>既然延迟这么重要，为什么现有实现“还留有余地”？论文作者在考察了 vLLM、TensorRT-LLM、NVSHMEM、MSCCL++ 等多个框架与库的 one-shot、two-shot AllReduce 实现后，发现它们有一个共同的拖累：<strong>显式的<span style="white-space:nowrap">内存屏障</span></strong>（memory barrier）（§III-B）。</p>

<p>所谓屏障，通俗说就是“所有人都到位了才往下走”的同步点。一次多 GPU 的 AllReduce，需要让每个 GPU 都确认自己拿到了所有 peer 的数据，这一步通常要靠一个“标志位（flag）传给所有人、每个人等到看到所有 peer 的信号为止”的机制来保证。作者用 NCCL 的 ncclLsaBarrierSession（针对 load/store 可访问设备的 barrier 实现）实测了这种同步的开销，结果很刺眼：在 GB200 上，<strong>每一次屏障都要超过 1 µs</strong>——2 卡约 0.85 µs，随规模增长到 32 卡约 1.68 µs（§III-B，Fig. 4）。而很多 AllReduce 内核一次就需要两次这样的屏障。论文算了一笔账：4 张 GPU 上一次小消息 AllReduce 总共才约 5 µs，两次屏障就吃掉约 40%（§III-B）。想逼近光速下界，这 40% 必须先砍掉。</p>

<p>除了屏障，算法结构本身也决定了延迟的量级。论文梳理了三种常见 AllReduce 的“同步轮数”（§III-A）：ring（环形）算法要 O(N) 轮同步，tree（树形）与 recursive-doubling（递归倍增）要 O(log N) 轮；而在 scale-up 网络（同一个 NVLink 域内）里，用 one-shot（一次完成）或 two-shot（ReduceScatter + AllGather 两阶段）可以把同步次数压到 O(1)。问题是，现有的这些 one-shot/two-shot 实现，仍然普遍依赖显式 barrier 来保证数据就绪。</p>

<p>还有一层“点对点 vs 组播”的差距（§II-B）：传统做法是一个 GPU 逐个 peer 地发起点对点远程写，而硬件组播（借助 NVSwitch / NVLink SHARP 的 multimem 指令）可以在网络里直接广播、甚至在网内做归约，省下一大截软件层面的内存操作与归约负担。对称内存（让所有 GPU 用统一虚拟地址直接 load/store 访问对方的对称堆）则是消掉地址翻译开销、实现低延迟交换的底座。这些硬件能力都在那里，缺的是一套把它们串起来、又不引入屏障的软件设计。</p>

<figure class="sc012-fig">
  <img src="/assets/sc26comm/012/fig04-barrier.png" alt="原论文 Fig.4 GB200 上 barrier 延迟随 GPU 数的变化" loading="lazy">
  <figcaption>图 2（原论文 Fig. 4）：GB200 上 barrier（内存屏障）延迟随 GPU 数量的变化，分别给出 unicast（单播）与 NVLS multicast（组播）两种实现。2 卡时约 0.85 µs，随规模增长最高约 1.68 µs——每一次屏障都超过 1 µs。它说明：一次小消息 AllReduce 若需要两次屏障，屏障本身就吃掉近 40% 的总延迟，是逼近光速下界路上的头号障碍。<span class="sc012-src">图源：Shen et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc012-method">三、技术创新点：无屏障、对称内存与组播</h2>

<p>论文的解法可以浓缩成三个关键词：<strong><span style="white-space:nowrap">无屏障同步</span>（barrier-free）、<span style="white-space:nowrap">对称内存</span>（symmetric memory）、组播（multicast）</strong>。核心动作是：彻底消灭全局内存屏障，同时充分吃透对称内存与硬件组播带来的低成本路径（§I、§IV）。</p>

<p>先定一个基调：既然目标是逼近光速下界，就选 push 模式。一次 AllReduce 里，push（把数据写进 peer 的缓冲）只需要大约半个 GPU 到 GPU 的往返时延（RTT），而 pull（远程读）需要完整一个 RTT；push 的代价只是要多备一块 scratch 缓冲，这笔“用空间换半程时延”的交易很划算（§IV）。</p>

<p>在这个基础上，论文给出了四件“无屏障”的武器，层层递进（§IV）：</p>

<ul>
  <li><strong>LL（低延迟标记）</strong>：把 8 字节的标志位和 8 字节的数据打包成 16 字节，用一次原子 store 一起写出去，收端直接看标志位就能判断数据是否就绪，省掉了单独的信号步骤。代价是有效带宽减半、scratch 翻倍，最适合极小消息（§IV-B1）。</li>
  <li><strong>Sentinel（哨兵）</strong>：把接收缓冲预先填成一个几乎不会出现的哨兵值（如浮点 -NaN），直接写数据进去，收端轮询到“值不再是哨兵”就代表数据到了。它保住了完整带宽、也省 scratch，但需要每次重置缓冲，且传输值永远不能等于哨兵，更适合中等偏大的消息（§IV-B2）。</li>
  <li><strong>双向通信 + 双缓冲</strong>：当消息大到一块缓冲放不下、必须分多轮迭代时，用“收到来自某 peer 的数据 = 获得下一次向它发送的许可”这种信用式流控，配合两块缓冲交替使用，让多轮迭代之间完全不需要 barrier（§IV-B3，Fig. 3）。</li>
  <li><strong>LL128 atomic（两阶段原子加）</strong>：这篇论文新提出的算法，长得像 NCCL 的 LL128 协议、但改用原子加法做同步（§IV-B4）。它在 ReduceScatter 阶段把线程分成 8 线程一组处理一个 128 字节缓存行，直接对目标 rank 的 scratch 做缓存行级的原子加——这依赖 NVLink 保证的 128 字节原子写；随后在 AllGather 阶段把结果广播回所有 rank。</li>
</ul>

<figure class="sc012-fig">
  <img src="/assets/sc26comm/012/fig05-ll128atomic.png" alt="原论文 Fig.5 two-shot LL128 atomic AllReduce 算法示意" loading="lazy">
  <figcaption>图 3（原论文 Fig. 5）：two-shot LL128 atomic AllReduce 算法的概览：CTA 内线程分成 496 个常规线程 + 16 个额外线程，8 线程一组处理一个 128 字节缓存行；上方面板 A 是 ReduceScatter 阶段，下方面板 B 是 AllGather 阶段。它说明：通过 NVLink 保证的缓存行级原子加，算法能直接往目标缓冲累加、几乎不占 scratch 空间，从而在无屏障的情况下完成归约。<span class="sc012-src">图源：Shen et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span></figcaption>
</figure>

<div class="sc012-tbl">
<table>
  <thead>
    <tr><th>技术</th><th>同步方式</th><th>优点</th><th>代价 / 局限</th></tr>
  </thead>
  <tbody>
    <tr><td>LL</td><td>16B 原子写 = 8B 数据 + 8B flag</td><td>省掉单独信号，收端直接看 flag</td><td>带宽减半、scratch 翻倍，适合极小消息</td></tr>
    <tr><td>Sentinel</td><td>预置 -NaN，轮询到值变化</td><td>保住带宽、scratch 更省</td><td>需重置缓冲；值不能等于哨兵</td></tr>
    <tr><td>双向 + 双缓冲</td><td>“收到即许可下次发送”流控</td><td>多轮迭代间无 barrier</td><td>需额外缓冲；每对 peer 每轮至多写一次</td></tr>
    <tr><td>LL128 atomic</td><td>缓存行级原子加（NVLink）</td><td>scratch 最小、带宽浪费少</td><td>仅 NVLink、仅单/半精度、仅加法、非确定</td></tr>
  </tbody>
</table>
<p class="sc012-note" style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §IV 与 Table I。</p>
</div>

<div class="sc012-school">
<p><strong>对称内存（symmetric memory）是什么。</strong>它源自 SHMEM 一族的 PGAS 模型：每个 GPU 上都放一个类型、大小、布局完全相同的“对称对象”，落在“对称堆”里，任何 GPU 都能用同一个逻辑地址加一个 peer 编号直接访问它，支持 get/put/atomic 等单边操作。在支持 CUDA 虚拟内存管理（VMM）的 PCIe/NVLink 系统上，对称内存可以映射进统一虚拟地址空间，变成 load/store 可访问（LSA）；有 NVSwitch 和 NVLink SHARP 时，multimem 指令还能进一步做组播与网内归约。它消掉地址翻译、开启低延迟交换，是本文所有内核的地基（§II-B）。</p>
</div>

<p>光有机制还不够，论文把它们封装成一套“低延迟 API”，让开发者能像搭积木一样拼自定义内核（§V）。核心是一个 ncclLLBuffer 对象：它把任意对称内存包起来，通过 ncclLLSyncMode 模板参数在 LL 与 sentinel 两种同步模式间一键切换，并提供 send / recv / bcast / reset 等线程级原语。刻意只暴露线程级接口，是为了给开发者最大控制权、拿到最低延迟（§V-d）。这套 API 已集成进 NCCL，可用环境变量 NCCL_SYM_KERNEL 选 one-shot / two-shot / LL128 atomic 三种内核、用 NCCL_SYM_LLBUFFER_SYNC 在 LL 与 sentinel 间切换（§V-e）。</p>

<p>作者也如实交代了 LL128 atomic 的边界：它要求 NVLink 保证缓存行级原子加，只支持单精度与半精度（受限于 CUDA 的向量化原子指令）、只支持加法（内嵌 flag 依赖交换律，而 CUDA 没有向量化原子乘法）、并且因浮点原子操作顺序不保证而<strong>非确定</strong>（§IV-B5）。数值上它服从标准的浮点求和前向误差界，FP32 在 64 个 rank 下最坏情况系数 γ63 ≈ 3.8×10⁻⁶，是“面向性能、容忍所选累加格式精度”的选项（§IV-B5）。</p>

<div class="sc012-key"><p>一句话记住：LL 与 sentinel 消掉“单次交换”的屏障，双向 + 双缓冲消掉“多轮迭代”的屏障，LL128 atomic 再用缓存行级原子加把 scratch 压到最小——四件套合起来，才让 AllReduce 真正贴到光速下界。</p></div>

<h2 id="sc012-exp">四、实验解读：从 11 µs 到光速下界</h2>

<p>要谈“逼近光速”，得先知道光速是多少。论文给出一个严谨的定义：忽略调度、指令等一切开销，只保留完成一次 AllReduce 所必需的最小数据移动——把数据装进 SM 寄存器（一次 L2 命中往返）、同时广播写进所有 peer 的 L2（一次远端 store 延迟）、再读回并归约（又一次 L2 命中往返）。于是光速下界 L<sub>SoL</sub> = 2·L(L2 RTT) + L(远端 store)（§VI）。在 2 张 GB200 上实测，L2 往返 0.306 µs、远端 store 0.792 µs，得到 <strong>SoL = 1.404 µs</strong>——这就是那条“再快也快不过它”的线（§VI）。</p>

<p>测试平台是 GB200 NVL72：每节点 4 张 Blackwell GPU，72 张 GPU 通过单一 NVLink 域互联、聚合带宽 130 TB/s（§VII-A）。对比对象相当全：NCCL 的 legacy ring / tree / 对称内存内核（v2.29.1）、NVSHMEM（3.5.21）、MSCCL++（0.8.0）、vLLM 自研 AllReduce（0.15.1），全部 10 次取均值（§VII-A）。</p>

<p>主结果在 Fig. 10（§VII-C）：本文的 LLBuffer one-shot 内核在小消息上、在所有 GPU 规模下都拿到最低延迟。最漂亮的一笔在底部子图——128 字节单缓存行时，2 卡上它只比 SoL 下界高约 7%，而其它实现明显更远；即便规模涨到 64 卡，组播版 one-shot 相对 SoL 下界的开销仍能控制在约 70% 以内。论文还观察到两个有趣的“换挡”：一是 LL 与 sentinel 之间存在交叉——极小消息 LL 略快，消息变大、rank 变多后 sentinel 反超；二是 LL128 atomic 在 GPU 少时优势有限（L2 原子操作有序列化开销），但随着 GPU 数增加，其可扩展性优势逐渐显现（§VII-C）。</p>

<p>真实负载上同样兑现。在 vLLM 推理里（100–200k 输入 token、16K 输出、batch 8），最佳配置把 inter-token latency（ITL）降低了 7–13%（4 GPU）和 9–11%（8 GPU），吞吐同步提升，覆盖 Llama、DeepSeek（MoE）、Qwen3（混合注意力）等不同架构（§VIII-A，Fig. 12）。成本账也更可观：在 8 GPU 上，DeepSeek-V3 这类大模型的吞吐提升折算下来，每 100 万输出 token 能省超过 11 美元（§VIII-A）。</p>

<p>传统 HPC 也没落下。论文用 cuSOLVERMp 的 mp_sygvd（广义对称特征值求解，电子结构计算的常用件）在 Alps 超算的 4 卡 GH200 节点上做了对照：矩阵规模 32768（2 GPU）提升 7.0%、65536（4 GPU）提升 1.5%（§VIII-B，Fig. 13）。提升幅度随规模下降，恰恰说明通信占比越大的场景收益越明显——与“延迟优化”的定位完全一致。</p>

<p>作者也把话说得克制（§IX）：当前内核选择依赖经验实测、缺乏精确的性能模型；API 只暴露线程级原语、可用性还有提升空间；比较对象里 SGLang、FlashInfer 因与 vLLM 自研内核高度相似而没纳入。这些都不妨碍一个清晰的结论——面向 scale-up 网络的小到中等消息 AllReduce，延迟可以被压到离硬件下界“一步之遥”。</p>

<figure class="sc012-fig">
  <a href="/assets/sc26comm/012/fig10-latency.png" target="_blank" rel="noopener"><img src="/assets/sc26comm/012/fig10-latency.png" alt="原论文 Fig.10 AllReduce 延迟随消息大小变化与 128B 相对 SoL 下界对比" loading="lazy"></a>
  <figcaption>图 4（原论文 Fig. 10）：GB200 上 out-of-place AllReduce 延迟随消息大小的变化（2–64 GPU），顶部逐子图对比 NCCL、NCCLX、NVSHMEM、MSCCL++、vLLM 等实现，绿色/蓝灰阴影标出本文内核最快的区间并给出相对最快现有实现的几何平均加速比；底部聚焦 128 字节单缓存行、各 one-shot 内核随 GPU 数的延迟，虚线为实测 SoL 下界（1.404 µs），百分比为相对下界的开销。它说明：本文的 LLBuffer one-shot 内核在小消息上全面领先，2 卡时仅比 SoL 高约 7%。<span class="sc012-src">图源：Shen et al., SC ’26, © IEEE（原论文 Fig. 10），中文说明由本文整理。</span><span class="sc012-src">图内子图文字较小，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<h2 id="sc012-end">小结</h2>

<p>这篇论文做的事，本质上是在回答一个“还有多少油水可榨”的问题。它先用量化证据证明：一次小消息 AllReduce 里，屏障同步这个“为了正确性而存在”的固定成本，竟然占到近四成；然后给出 LL、sentinel、双向双缓冲、LL128 atomic 四件套，把屏障从“显式同步”改造成“数据自证就绪”，再把对称内存与硬件组播用足，最终让 AllReduce 贴到离硬件光速下界约 7% 的位置。落到应用层，是长上下文大模型推理最高 13% 的 ITL 下降、每百万 token 超过 11 美元的成本节省，以及传统 HPC 特征值求解 7% 的加速。</p>

<p>更值得留意的是它的“普适性”姿态：作者强调，LL、sentinel、双缓冲这些机制并不依赖 NVIDIA 专属硬件，只要平台支持 GPU 发起对端内存访问、远端写对 GPU 侧轮询可见、以及设备侧定序，就能复刻这套协议（§II）。当推理从“带宽游戏”进入“微秒游戏”，这篇论文把那条理论上的光速下界，第一次画在了可触及的地方。</p>

<h2 id="sc012-authors">作者与团队</h2>

<p>论文由<span style="white-space:nowrap">苏黎世联邦理工学院</span>（ETH Zürich）与 NVIDIA 联合完成，共 14 位作者。第一作者 Siyuan Shen 与 Tiancheng Chen 来自 ETH Zürich，Torsten Hoefler 是 ETH Zürich 的高性能计算教授、MPI 与集合通信方向的资深学者；其余作者来自 NVIDIA 各团队——包括 NCCL 核心开发者 Anton Korzh、John Bachan、Sylvain Jeaugey 等人，以及 NVIDIA Helsinki Oy 的 Jeff R. Hammond（以上单位信息均据论文作者页）。可以说，这是一篇“学界系统研究 × NCCL 工程实现”联手的论文。</p>

<h2 id="sc012-ref">参考资料</h2>

<ol>
  <li>Shen, S., Korzh, A., Bachan, J., Chen, T., Goel, A., Schneider, L., Kousha, P., He, Z., Jeaugey, S., Iskra, K., Chandawala, N., Hammond, J. R., &amp; Hoefler, T. <em>Every µs Matters: Achieving Near Speed-of-Light Latency in GPU Collectives</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>论文开源代码（作者随论文公开的 NCCL 分支）：https://github.com/ss16118/nccl-ll-sc26</li>
  <li>NVIDIA Collective Communications Library (NCCL) 官方文档：https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/</li>
</ol>
