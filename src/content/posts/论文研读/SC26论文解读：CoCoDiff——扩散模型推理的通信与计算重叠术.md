---
title: "SC26 论文解读：CoCoDiff——扩散模型推理的通信与计算重叠术"
date: 2026-12-04T15:15
slug: cocodiff-dit-inference-collectives
categories: [论文研读]
tags: [扩散模型, 分布式推理, 集合通信, All-to-All, 序列并行, 推理优化]
description: "CoCoDiff 用 TAPA、V-First、V-Major 三个机制重叠并削减 DiT 推理的 all-to-all 通信，在 Aurora 上实现最高 8.4×、平均 3.6× 加速，图像质量几乎无损。"
---

图像生成模型这几年把生成式 AI 的体验推上了新台阶，但当 Diffusion Transformer（DiT）被搬上超算、用于科学任务时，一个出人意料的瓶颈浮出水面——不是算力，而是通信。这篇 SC26 论文《CoCoDiff: Optimizing Collective Communications for Distributed Diffusion Transformer Inference Under Ulysses Sequence Parallelism》给出了一组扎眼的数字：在 Aurora 超算上跑 Qwen-Image（20B）推理，all-to-all 集合通信在 768×768 分辨率下就吃掉 64% 的推理时间，分辨率升到 2304×2304 时超过 80%，跨两个节点时更飙到 96%。作者的解法 CoCoDiff 抓住 DiT 的两个应用层特性——V 张量只需线性投影、相邻去噪步的张量高度相似——用 TAPA、V-First、V-Major 三个机制把通信拆开、藏起、砍掉，最终在 4 个 DiT 模型、最多 96 个 Intel GPU tile 上拿到平均 3.6×、最高 8.4× 的端到端加速。

<!-- more -->

<style>
  .post-body .sc088-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc088-tbl { overflow-x: auto; }

  .sc088-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc088-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc088-notice::before { color: #d9a545; } }
  .sc088-notice p { margin: 0.35rem 0; }

  .sc088-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc088-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc088-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc088-toc li { margin: 0.15rem 0; }
  .sc088-toc a { color: var(--accent); text-decoration: none; }

  .sc088-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc088-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc088-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc088-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc088-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc088-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc088-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc088-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc088-fig .sc088-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc088-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc088-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc088-key::before { color: var(--accent); } }
  .sc088-key p { margin: 0.3rem 0; }

  .sc088-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc088-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc088-school p { margin: 0.3rem 0; }

  .sc088-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc088-tbl td {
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

<section class="sc088-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>CoCoDiff: Optimizing Collective Communications for Distributed Diffusion Transformer Inference Under Ulysses Sequence Parallelism</em>（Bin Ma 等，University of California, Merced / Argonne National Laboratory，SC ’26；中文可译《CoCoDiff：在 Ulysses 序列并行下优化扩散 Transformer 分布式推理的集合通信》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc088-toc">
  <ol>
    <li><a href="#sc088-bg">问题背景</a></li>
    <li><a href="#sc088-limit">现有方法的局限性</a></li>
    <li><a href="#sc088-method">技术创新点</a></li>
    <li><a href="#sc088-exp">实验解读</a></li>
    <li><a href="#sc088-end">小结</a></li>
    <li><a href="#sc088-authors">作者与团队</a></li>
    <li><a href="#sc088-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc088-stats">
  <div class="sc088-stat"><b>64% → 96%</b><span>all-to-all 占推理时间的比例</span></div>
  <div class="sc088-stat"><b>12×</b><span>GPU 内 vs GPU 间带宽差</span></div>
  <div class="sc088-stat"><b>8.4×</b><span>最高端到端加速</span></div>
  <div class="sc088-stat"><b>3.6×</b><span>平均端到端加速</span></div>
  <div class="sc088-stat"><b>3.9×</b><span>all-to-all 延迟降幅（48 MB）</span></div>
  <div class="sc088-stat"><b>≤2 dB</b><span>图像 PSNR 质量损失上限</span></div>
</div>

<h2 id="sc088-bg">一、问题背景：被通信卡住的扩散模型</h2>

<p>DiT 正从消费级的图像/视频生成，一路渗透到<span style="white-space:nowrap">科学计算</span>。论文开篇就举了一个具体例子（§I）：80B 参数的 Swin DiT 模型 AERIS 已经部署在 Aurora 超算上，用于高保真全球天气与次季节—季节（S2S）预报。这类工作负载的共同点是模型越来越大、图像分辨率越来越高，单卡已经装不下，多 GPU <span style="white-space:nowrap">分布式推理</span>成为刚需。</p>

<p>要跨卡跑 DiT，主流的做法是 Ulysses 序列并行。它把 token 序列沿着序列维切分到各设备上，从而支持更长的序列和更大的模型；但代价是每一层注意力计算前后都要做两次 all-to-all <span style="white-space:nowrap">集合通信</span>，在“序列并行布局”和“头并行布局”之间来回搬运 Q、K、V 张量（§II-A）。作者在 Aurora 单节点上对 Qwen-Image（20B）做的 profiling 显示，这套 all-to-all 是头号瓶颈：768×768 分辨率下占 64% 的推理时间，2304×2304 下超过 80%；一旦跨到两个节点、流量走上 Slingshot 织物，比例更飙到 96%（§I，Fig. 1）。</p>

<figure class="sc088-fig">
  <img src="/assets/sc26comm/088/fig01-overhead.png" alt="原论文 Fig.1 all-to-all 通信时间占比" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：Aurora 上 Qwen-Image（20B）推理中 all-to-all 通信占推理总时间的比例（batch size = 1）。单节点下 768×768 分辨率占 64%、2304×2304 分辨率超过 80%，跨两个节点后更高达 96%。它说明：分辨率越高、跨节点越远，all-to-all 越成为压倒性的瓶颈——这正是 CoCoDiff 要解决的核心问题。<span class="sc088-src">图源：Ma et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>

<p>这个问题的根源在于通信与计算的增长速率不对等。论文指出（§I），DiT 的 token 数量随图像分辨率<span style="white-space:nowrap">二次方</span>增长，而 Ulysses 每层、每一步都要通信 O(N·d) 体积的张量（N 为序列长度、d 为隐层维数），于是通信时间按二次方膨胀，计算却只按线性增长——分辨率越高，通信占比越难堪。</p>

<p>雪上加霜的是 Aurora 本身的互联结构（§II-D）。每个节点装 6 块 Intel Data Center GPU Max 1550（Ponte Vecchio），每块 GPU 分两个 tile、各带 64 GB HBM2e，软件视角下是 12 个独立计算单元。tile 之间走 GPU 内部高速互联，单向带宽 185 GB/s；GPU 之间走 Xe Link 网格，单向只有 15 GB/s——<strong>整整 12 倍的带宽落差</strong>。跨节点再走 8 个 HPE Slingshot-11 NIC（每 NIC 25 GB/s），构成 185 : 15 : 25 的三级层级。于是同一场 all-to-all 里，不参与跨 GPU 通信的 tile 早早干完活、干等别人，算力被白白浪费（§II-E）。</p>

<div class="sc088-school">
<p><strong>Ulysses 序列并行是什么。</strong>它由 DeepSpeed-Ulysses 命名并被 Megatron-LM、vLLM、Hugging Face Accelerate 等广泛采用。核心思想是把注意力拆成“序列维 + 头维”两套布局：计算 Q/K/V 投影时按序列维切分（每个 rank 拿 N/P 个 token），进入注意力前用一次 all-to-all 把布局换成“每个 rank 拿全部 N 个 token、但只负责 H/P 个注意力头”，算完注意力再用第二次 all-to-all 切回序列并行布局。好处是省显存、支持长序列，坏处是这“一来一回”两次 all-to-all 直接落在关键路径上（§II-A）。</p>
</div>

<h2 id="sc088-limit">二、现有方法的局限性：为什么重叠这么难</h2>

<p>“把通信和计算重叠起来”是分布式系统的老办法，但在 DiT 这里却处处碰壁。论文把障碍归纳成三条（§I）：<strong>其一，层内依赖</strong>——即便用了非阻塞的 MPI_Ialltoall，注意力也要等所有 rank 的数据到齐才能开始，all-to-all 与注意力之间的依赖天然存在；<strong>其二，层间依赖</strong>——扩散模型靠串行的去噪步骤一步步生成，每一步都依赖上一步的输出，激活值没法提前算，通信因此死死压在关键路径上；<strong>其三，通信又大又频繁且不衰减</strong>——每层每一步都要搬同样满额的 Q/K/V，哪怕相邻步骤的张量其实高度相似。</p>

<p>现有的<span style="white-space:nowrap">集合通信</span>库也没能对症下药（§II-E）。NCCL、MPICH 优化的是数据搬运本身，却不看数据的访问模式和计算语义；而且 NCCL 甚至没有专门的 all-to-all 原语，用户得用 ncclSend/ncclRecv 点对点拼，没有层级 staging。Intel oneCCL 倒是建了 tile/card/node 的通信子层级，但它把 GPU 内和 GPU 间通信一起触发、顺序交给硬件调度，且不支持异步 all-to-all——意味着它根本没法把通信藏进计算里。作者在 §IV-F 专门拿 oneCCL 的 all-to-all 做了对照。</p>

<p>再叠上前面说的 12 倍带宽差，问题就更尖锐：在一个扁平（flat）的 all-to-all 里，所有 tile 被当成地位平等的 peer，而那些只用高速内部链路的 tile 早早收工、只能干等走 Xe Link 的慢路径，大量 tile 计算周期被空耗（§II-E）。换句话说，缺的不是“更快的搬运”，而是一套能同时照顾到<strong>数据语义、依赖结构和拓扑层级</strong>的通信方案。</p>

<h2 id="sc088-method">三、技术创新点：拆开、藏起、砍掉通信</h2>

<p>CoCoDiff 的设计由两个观察驱动（§I、§III-A）。观察一是 <strong>QKV 处理不对称</strong>：Q、K 做完线性投影后还要再过 RMSNorm/LayerNorm 归一化和 RoPE 旋转位置编码，而 V 只做线性投影——于是三个张量的“出炉时间”天然错开，留出一段可以把 V 的通信塞进去的空档（§II-B）。观察二是 <strong>时序冗余</strong>：相邻去噪步产生的中间张量高度相似，跨步复用缓存就能少搬很多数据（§II-C）。围绕这两点，论文给出三个层层递进的机制。</p>

<figure class="sc088-fig">
  <img src="/assets/sc26comm/088/fig04-overview.png" alt="原论文 Fig.4 CoCoDiff 系统总览" loading="lazy">
  <figcaption>图 2（原论文 Fig. 4）：CoCoDiff 系统总览，三个组件一目了然——TAPA 把每层 all-to-all 拆成“GPU 内 Phase 1 + GPU 间 Phase 2”两阶段，V-First 调度利用 QKV 处理不对称提前发出 V 的通信，V-Major 选择性通信利用时序冗余只传活跃投影、其余复用缓存。它说明：三个机制分别对应“拆开、藏起、砍掉”通信三种手段，组合起来才把 all-to-all 从关键路径上挪走。<span class="sc088-src">图源：Ma et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>机制一：TAPA（Tile-Aware Parallel All-to-all，图块感知的并行 all-to-all）。</strong>它把一次扁平的 all-to-all 拆成对齐硬件拓扑的两阶段（§III-B）：Phase 1 只在每块 GPU 内部做 tile 对 tile 的交换，吃满 185 GB/s 的高速内部链路；Phase 2 再跨 GPU，而且不是跑一个 12-rank 的大 all-to-all，而是让 Xe Link 的两条独立环（Tile 0 环和 Tile 1 环）各自跑一个 6-rank all-to-all、完全并行、互不串扰，从而充分榨取聚合带宽。论文用 Qwen-Image（20B、60 层、1536×1536、batch 1、12 rank）作运行示例：Phase 1 交换 14 MB 消息只花 0.3 ms（§III-B）。更有意思的是，Phase 1 基于点对点通信、在 Intel 系统软件支持下可以异步执行，而原来的整块 all-to-all 受限于 Intel 系统软件无法异步——拆开之后，反而解锁了重叠通信的可能（§III-B）。</p>

<figure class="sc088-fig">
  <img src="/assets/sc26comm/088/fig06-tapa.png" alt="原论文 Fig.6 TAPA 两阶段分解" loading="lazy">
  <figcaption>图 3（原论文 Fig. 6）：Tile-aware parallel all-to-all（TAPA）示意。Phase 1 在每块 GPU 内部按“rank XOR 1”的 peer 配对做 tile 间交换（绑 185 GB/s 内部链路），Phase 2 则把 Tile 0（偶数 rank）与 Tile 1（奇数 rank）分成两组、各自在 Xe Link 环上并行跑 6-rank all-to-all（绑 15 GB/s）。它说明：两阶段 + 双环并行让通信流量与 Aurora 的层级带宽精确对齐，既避免了扁平 all-to-all 的双环多跳绕路，又最大化聚合带宽。<span class="sc088-src">图源：Ma et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>机制二：V-First 调度。</strong>它专门针对每层的第一次 all-to-all，利用 QKV 不对称把通信“藏进”计算（§III-C）。运行示例里，V 的投影只要 0.1 ms，而 Q、K 各要 0.5 ms（多出的就是 RMSNorm + RoPE），V 与 QK 之间留下 0.9 ms 的空档。V-First 的做法是：V 一投影完就立刻把它的 Phase 1 通信丢到后台线程跑，与此同时主计算线程继续做 Q 的投影/归一化/RoPE（0.5 ms）、再做 K 的（又一个 0.5 ms）。等到 Q、K 就绪，V 的 Phase 1 早已完成——1.0 ms 的 Q/K 处理时间把 0.3 ms 的 V Phase 1 完全盖住。论文给出一般化条件：当 Q/K 处理时间大于 V Phase 1 延迟时即可完全隐藏（式 4），且在 FLUX、SD3.5、Qwen-Image 上均成立（§III-C）。作者也提示了边界：batch 变大时 V 投影时间线性增长、可能快过 QK，此时只能部分隐藏（§III-C）。</p>

<p><strong>机制三：V-Major 选择性通信。</strong>它把“相邻去噪步相似”这个时序冗余，直接转化为“少搬数据”（§III-D）。具体做法是：每一步在 V 的 Phase 1 完成后，每个 GPU 用 L1 范数比较新投影与缓存投影的距离，选出变化最小的 r 比例向量视为“稳定”、不通信，只把剩下的 (1−r) “活跃”投影传出去；活跃索引通过一次只传整数索引的廉价 all-gather 广播给所有 tile 保持一致。收到活跃投影后，每个 tile 用一次“索引散射”把新值覆盖进上一时刻缓存的 Qt−1、Kt−1、Vt−1，就重建出了完整的 Qt、Kt、Vt。选 V 做判据而非 Q/K，是因为 V 投影最早出炉，可以把选择过程也藏进“norm+RoPE”里重叠掉（§III-D）。</p>

<p>为了平衡“省通信”和“保质量”，V-Major 还配了一套缓存管理（§III-D）：前 5 步 warmup 走完整 TAPA 把缓存填满；之后缓存比例 r 按线性调度从 0 一路升到 1——早期步骤全局变化大、多通信，后期只剩局部微调、激进缓存；每隔 10 步强制做一次全量同步，把陈旧缓存刷成精确值，防止近似误差跨层累积。缓存显存开销也经过精算：每层缓存 Vp1、Qp2、Kp2、Vp2 四个张量，Qwen-Image 在 1536×1536、batch 4、单节点 12 tile 下每 tile 需要 4320 MB，约占 64 GB 显存的 6.6%（§III-D）。</p>

<div class="sc088-key"><p>一句话记住：TAPA 把通信按拓扑“拆开”，V-First 借 QKV 不对称把 V 的通信“藏进”计算，V-Major 借时序冗余把没变的投影“砍掉”——三件套合力，才把 DiT 推理里的 all-to-all 从关键路径上真正挪开。</p></div>

<h2 id="sc088-exp">四、实验解读：4 个模型、最高 96 tile 的实测</h2>

<p>实验全部在 Aurora 上完成（§IV-A）。软件栈是 PyTorch 2.10 + Intel IPEX + oneCCL 2021.17，CoCoDiff 作为 xDiT 与 Diffusers 库的扩展实现，约 2 万行代码。测试覆盖 4 个 DiT：FLUX.1-dev（12B/57 层/24 头）、Qwen-Image（20B/60 层/24 头）、SD3.5（8B/38 层/48 头）、FLUX.2-dev（32B/56 层/48 头），分辨率取 768/1536/2304 三档、batch 最高到 32，去噪 50 步、warmup 5 步、每 10 步全量同步，结果三次取均值。对照基线是 xDiT 默认的扁平 Ulysses all-to-all（Flat）与只加 TAPA 的版本。</p>

<figure class="sc088-fig">
  <a href="/assets/sc26comm/088/fig07-speedups.png" target="_blank" rel="noopener">  <img src="/assets/sc26comm/088/fig07-speedups.png" alt="原论文 Fig.7 端到端加速对比" loading="lazy"></a>
  <figcaption>图 4（原论文 Fig. 7）：TAPA（蓝）与 CoCoDiff（橙）相对 Flat 基线的端到端加速，分单节点（batch ∈ {1,2,4}）与多节点（节点数 ∈ {2,4,8}，取能装进显存的最大 batch）两组，横跨三个分辨率、四个模型。“×”表示因模型显存或 CoCoDiff 缓存机制触发的 OOM。它说明：多节点下 CoCoDiff 相对 TAPA 的优势显著拉大（平均 5.1× 对 2.2×），因为跨节点 all-to-all 延迟成为主导，V-Major 的减流量收益最明显。<span class="sc088-src">图源：Ma et al., SC ’26, © IEEE（原论文 Fig. 7），中文说明由本文整理。</span><span class="sc088-src">图内子图文字较小，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<p>主结果在 Fig. 7（§IV-B）：所有配置平均下来，CoCoDiff 拿到 3.6× 端到端加速，对比只做 TAPA 的 2.3×；峰值是 SD3.5 在 2304×2304、4 节点下的 <strong>8.4×</strong>。把单节点和多节点分开看，故事更清楚：单节点上 CoCoDiff 与 TAPA 差别不大（平均 2.5× 对 2.3×），因为 V-Major 的选择、缓存管理、额外 all-gather 这些开销在“大家同在一台机器里”的小规模下会抵消掉它的省流收益；一到多节点，CoCoDiff 就把 TAPA 甩开（平均 5.1× 对 2.2×）——跨节点 all-to-all 延迟主导时，选择性通信的威力才真正释放（§IV-B）。</p>

<p>消融实验（Fig. 8，§IV-C）把加速拆成三块的贡献：TAPA 在所有规模下给出近乎恒定的 2.2× 基线；V-First 与 V-Major 在单节点上几乎无增益，但到 2/4/8 节点时成为主力，分别贡献平均 1.3× 和 2.9×。一个值得注意的“反常识”是加速并不随节点数单调上升（§IV-B）：Ulysses 并行度受注意力头数限制（每个 rank 至少一头），Qwen-Image 只有 24 头、在 2 节点就饱和，加到 4 节点时加速从 7.1× 骤降到 1.7×；SD3.5 有 48 头、饱和点在 4 节点，8 节点时从 8.4× 掉到 3.8×。超出 Ulysses 上限后，多出的 rank 只能去做未优化的 Ring 维，自然拉低整体收益。</p>

<p>单独看通信本身（§IV-F，Fig. 11）：在单节点 12 tile 上把每 rank 消息从 3 MB 拉到 48 MB，TAPA 的 Phase 1 全程稳定在 0.3–0.5 ms，印证内部链路带宽充足；瓶颈在 Phase 2。48 MB 时 TAPA 总延迟 6.0 ms，而 oneCCL 的 12-tile all-to-all 要 25.5 ms——<strong>3.9× 延迟降幅</strong>；且消息越大优势越明显（6 MB 时基本打平，24 MB 时 3.0×，48 MB 时 3.9×）。</p>

<p>那么“少传了这么多”会不会伤画质？作者用阿贡先进光子源（APS）的同步辐射 X 射线显微断层成像数据——小鼠脑组织切片——做科学 inpainting 任务来验证（§IV-A、§IV-D）。Table II 显示，FLUX.1-dev、SD3.5、Qwen-Image 三个模型在 Flat/TAPA/CoCoDiff 三种配置下，PSNR 差异在 2 dB 以内、SSIM 在 0.03 以内、MSE 在 2×10⁻³ 以内，全部落在生成过程的噪声底之内（§IV-D）。更有说服力的是 Fig. 10：用“时变缓存比例”（线性 0→1）对比“固定比例”，前者在同等加速下画质更高、同等画质下加速更大——因为它能随去噪阶段动态调节：早期保守、后期激进（§IV-E）。</p>

<p>作者也把话说得克制（§IV-B、§IV-C）：缓存机制会带来额外显存压力（FLUX.2-dev 这种 32B 大模型在大 batch 下会因缓存触发 OOM）；V-First 在 batch 过大时只能部分隐藏通信；多节点扩展受 Ulysses 头数上限的天然约束。但结论仍然清晰——把应用语义（QKV 不对称 + 时序冗余）与硬件拓扑一起塞进通信层，DiT 推理里的 all-to-all 就能被大幅拆解、隐藏和削减。</p>

<h2 id="sc088-end">小结</h2>

<p>CoCoDiff 本质上回答了一个问题：在 DiT 这种“算力充沛、通信卡死”的场景里，通信优化还能往哪使劲。它的答案是往应用语义里使劲——用 V 与 Q/K 的处理不对称去重叠通信，用相邻去噪步的时序冗余去削减通信，再用一个对齐硬件拓扑的两阶段分解把剩下要传的数据搬得又快又顺。最终在 Aurora 上、4 个模型、最多 96 tile 的规模里，拿到平均 3.6×、峰值 8.4× 的端到端加速，而图像质量几乎无损。</p>

<p>更值得留意的是它的普适性姿态：作者强调，QKV 不对称与跨步冗余是 DiT 的应用属性，TAPA 的两阶段分解也只要求一个“带宽不对称的层级互联”——这是超算里再常见不过的结构。当生成式 AI 从“单卡玩具”走向“超算基础设施”，这种把通信与计算语义、硬件拓扑协同设计（co-design）的思路，值得一路沿用。</p>

<h2 id="sc088-authors">作者与团队</h2>

<p>论文共 5 位作者。第一作者 Bin Ma 与 Xingjian Ding 均来自<span style="white-space:nowrap">加州大学默塞德分校</span>（University of California, Merced），Pengfei Su 同样来自 UC Merced；末位作者 Dong Li 亦来自 UC Merced；Tekin Bicer 来自<span style="white-space:nowrap">阿贡国家实验室</span>（Argonne National Laboratory）。研究获美国国家科学基金会（NSF）Grant 2411135、2316202 及阿贡国家实验室 LDRD 项目（2023-0104）资助，并使用了 APS 与 ALCF（Argonne Leadership Computing Facility）的 DOE 用户设施（以上信息均据论文作者页与致谢）。可以说，这是一篇“UC Merced 系统研究 × 阿贡超算设施”联手的论文。</p>

<h2 id="sc088-ref">参考资料</h2>

<ol>
  <li>Ma, B., Ding, X., Bicer, T., Su, P., &amp; Li, D. <em>CoCoDiff: Optimizing Collective Communications for Distributed Diffusion Transformer Inference Under Ulysses Sequence Parallelism</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>论文公开代码仓库（作者随论文公开）：xDiT-Intel —— https://github.com/PASAUCMerced/xDit-intel ；SP-Aurora —— https://github.com/PASAUCMerced/sp-aurora</li>
</ol>
