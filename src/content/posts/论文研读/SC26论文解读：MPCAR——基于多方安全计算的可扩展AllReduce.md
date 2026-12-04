---
title: "SC26 论文解读：MPCAR——基于多方安全计算的可扩展 AllReduce"
date: 2026-12-04T16:45
slug: mpcar-secure-allreduce
categories: [论文研读]
tags: [AllReduce, 安全多方计算, 同态加密, 秘密共享, 集合通信, 高性能计算, 隐私保护]
description: "把 AllReduce 拆成归约与分发两段，用秘密共享+一次性垫替代同态加密：五平台、8192 ranks 下延迟降 30.5%、吞吐提 41.2%。"
---

在分布式训练与科学计算里，AllReduce 是让多台机器把各自数据“归约并广播回所有人”的核心集合通信原语，几乎每一轮训练、每一次全局同步都要走一遍。但当数据变成隐私——模型梯度、受限的科学仿真状态、跨机构的敏感数据——这条通信路径本身就成了系统信任边界的一部分。过去主流的解法是用同态加密（Homomorphic Encryption，HE）在密文上直接归约，但它带来了复杂的密钥管理和 30%–1000% 的性能开销，在大规模集群上步履维艰。这篇 SC26 论文《MPCAR: Scalable and Secure Multi-Party Computation-Based AllReduce》给出了另一条路：把 AllReduce 拆成“归约”与“分发”两个阶段，归约阶段用秘密共享（secret sharing）、分发阶段用一次性垫（one-time pad，OTP），从而把安全 AllReduce 的额外开销压到原生 MPI 的 2.8%（Expanse）与 1.2%（AWS）的水平；在横跨 AWS 云与 HPC 集群、含 Frontier 与 Aurora 两台百亿亿次（exascale）超算、最高 8192 rank 的评测里，相对 SOTA 同态加密方案 HEAR 最多把延迟降 30.5%、吞吐提 41.2%。

<!-- more -->

<style>
  .post-body .sc174-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc174-tbl { overflow-x: auto; }

  .sc174-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc174-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc174-notice::before { color: #d9a545; } }
  .sc174-notice p { margin: 0.35rem 0; }

  .sc174-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc174-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc174-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc174-toc li { margin: 0.15rem 0; }
  .sc174-toc a { color: var(--accent); text-decoration: none; }

  .sc174-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc174-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc174-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc174-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc174-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc174-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc174-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc174-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc174-fig .sc174-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc174-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc174-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc174-key::before { color: var(--accent); } }
  .sc174-key p { margin: 0.3rem 0; }

  .sc174-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc174-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc174-school p { margin: 0.3rem 0; }

  .sc174-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc174-tbl td {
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

<section class="sc174-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>MPCAR: Scalable and Secure Multi-Party Computation-Based AllReduce</em>（Hao Qi、Weicong Chen、Chenghong Wang、Caiwen Ding、Xiaoyi Lu，University of Florida / UC Merced / Indiana University / University of Minnesota，SC ’26；中文可译《MPCAR：基于多方安全计算的可扩展且安全的 AllReduce》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc174-toc">
  <ol>
    <li><a href="#sc174-bg">问题背景</a></li>
    <li><a href="#sc174-limit">现有方法的局限性</a></li>
    <li><a href="#sc174-method">技术创新点</a></li>
    <li><a href="#sc174-exp">实验解读</a></li>
    <li><a href="#sc174-end">小结</a></li>
    <li><a href="#sc174-authors">作者与团队</a></li>
    <li><a href="#sc174-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc174-stats">
  <div class="sc174-stat"><b>30.5%</b><span>延迟最大降幅（vs HEAR）</span></div>
  <div class="sc174-stat"><b>41.2%</b><span>吞吐最大提升（vs HEAR）</span></div>
  <div class="sc174-stat"><b>8192</b><span>最大扩展 rank 数</span></div>
  <div class="sc174-stat"><b>2.8% / 1.2%</b><span>MPCAR 相对原生 MPI 的开销</span></div>
  <div class="sc174-stat"><b>50.4%</b><span>HEAR 相对 MPI 的开销（Expanse）</span></div>
  <div class="sc174-stat"><b>21.3%</b><span>真实负载最大执行提速</span></div>
</div>

<h2 id="sc174-bg">一、问题背景：通信层正在成为信任边界</h2>

<p>论文开头就把场景摆得很清楚：现代分布式机器学习与科学应用越来越“数据驱动”，需要跨集群、云、机构之间大量交换数据；当这些数据是敏感的专有数据时，高性能、安全、可扩展的通信需求就变得前所未有的重要（§I）。而 AllReduce 正是其中最核心、也最耗通信的那一个——论文引用既有研究指出，它在大规模机器学习负载和科学计算应用中都占据主导地位（§I，参考文献 [12]–[14]）。</p>

<p>为什么通信层会成为安全问题？因为即使在传统 HPC 部署里，集合通信也可能承载专有的仿真状态、受监管的科学数据或模型更新，它们都流经共享的系统软件与高速互连（§I）。美国国家科学基金会（NSF）与能源部（DOE）已把“安全网络基础设施”列为优先事项，NSF 的 ACCORD 项目与 Trusted CI 框架都在朝这个方向用力（§I）。随着 HPC 设施越来越多地支持多租户、跨机构协作和“HPC-云”混合部署，通信层不再只是性能基座，而是系统信任边界的一部分（§I）。一句话：AllReduce 的安全，已经不能靠“信得过同事”来打发了。</p>

<p>作者指出，社区此前的安全化尝试主要押注在同态加密上。HE 能直接在密文上做加法与乘法，理论上无需解密中间结果、也就保护了数据机密性；但传统 HE 方法计算开销高、密文膨胀严重（参考文献 [20]–[23]），在性能敏感的场景里一直不实用（§I）。这构成了本文的出发点：有没有一种安全手段，既保住 HE 的隐私性，又不背 HE 的性能包袱？</p>

<figure class="sc174-fig">
  <img src="/assets/sc26comm/174/fig01-method.png" alt="原论文 Fig.1 从同态加密到多方安全计算的方法论转变示意" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：从 HE 到 MPC 的方法论转变示意。(a) 基于同态加密的 AllReduce：每个 rank 用 HE 加密自己的输入（4、3、6）并叠加噪声（5、2、8），AllReduce 之后再减去噪声总和（15）解出正确结果（13）；(b) MPCAR：每个 rank 生成一个秘密份额（如 s0=2、s1=1、s2=5），沿环形拓扑发给下一个邻居、接收上一个邻居的份额，这些份额在 AllReduce 中自然抵消（−s0+s2−s1+s0−s2+s1=0），无需重量级密钥管理与解密。它说明：MPCAR 用本地化的秘密份额交换替代了 HE 的全局密钥分发与解密，是整篇论文“方法转变”的总纲。<span class="sc174-src">图源：Qi et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc174-limit">二、现有方法的局限性：HE 的三个包袱</h2>

<p>作者把现有 HE 方案（尤其是 SOTA 的 HEAR [23]）的痛点归纳成三个问题（§I-A）：</p>

<ul>
  <li><strong>问题一：密钥管理昂贵且不可扩展。</strong>HE 方案依赖复杂的集体密钥生成、分发与同步，往往要在安全信道上再做一轮额外的集合通信；当 peer 之间并不完全互信（联邦学习、云、多租户集群的常态）时，这个假设常常不成立，维护大量安全信道的代价也随之飙升（§I-A）。</li>
  <li><strong>问题二：黑盒式 AllReduce，性能慢。</strong>现有 HE 方案把 AllReduce 当成黑盒，不区分其内部结构就统一加密，缺乏协同设计，在大规模、计算密集的 ML 应用里严重拖累性能与可扩展性（§I-A）。</li>
  <li><strong>问题三：HE 加解密开销过高。</strong>即便经过各种优化，SOTA 系统仍要付出 30%–1000% 的开销；所有 rank 都要做昂贵的加密与解密，频繁或大规模 AllReduce 时成为显著瓶颈（§I-A）。</li>
</ul>

<p>这三个问题落到实测上很刺眼。在作者的性能分解里（§V-B，Fig. 5），HEAR 相对原生 MPI 基线多出的时间，主要来自 HE 加密与 HE 解密两步：在 Expanse 上累计多出 50.4%，在 AWS 云上多出 18.4%。而 HEAR 的初始化开销更是随规模恶化——由于它靠 AllGather 式密钥交换，MPI_Init 阶段的额外开销从 128 rank 的 13.3 µs 一路涨到 8192 rank 的超 211 µs（§V-C，Fig. 6）。换句话说，HE 的可扩展性一部分被“转移”进了初始化阶段，这对需要频繁启停作业、弹性调度的生产环境尤其不友好（§V-C）。</p>

<p>还有一个容易被忽略、但对安全而言更关键的点：HEAR 的威胁模型只防“网络窃听者”（AT-1），却不防“内部半诚实 rank”（AT-2）——它允许相邻 rank 之间发生信息泄露（§III-A）。在联邦学习、多租户这类“同行也可能好奇”的场景里，这层防护缺失是硬伤。</p>

<h2 id="sc174-method">三、技术创新点：把 AllReduce 拆成两段，各用对的安全工具</h2>

<p>MPCAR 的核心洞察只有一句话：AllReduce 本质上可以拆成“数据归约（reduce）”加“数据分发（distribution）”两个阶段，而这两段的安全需求完全不同，应该各用各的手段保护（§I-B、§III-B）。基于这个洞察，作者给出三件武器（对应上面三个问题）：</p>

<figure class="sc174-fig">
  <img src="/assets/sc26comm/174/fig02-workflow.png" alt="原论文 Fig.2 MPCAR 五步工作流总览" loading="lazy">
  <figcaption>图 2（原论文 Fig. 2）：MPCAR 以 ReduceScatter + AllGather 为例的整体工作流，共五步：① MPC 加密 → ② 数据归约 → ③ 一次性垫（OTP）加密 → ④ 数据分发 → ⑤ OTP 解密，其中 Innovation 1/2/3 分别对应 §III-C/D/E。它在数据归约之前插入 MPC 加密、在数据分发前后夹上 OTP 加密/解密。它说明：MPCAR 把 AllReduce 严格拆成“归约”与“分发”两段，各用不同的安全手段保护。<span class="sc174-src">图源：Qi et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<div class="sc174-tbl">
<table>
  <thead>
    <tr><th>HE 的痛点</th><th>MPCAR 的解法</th><th>收益</th></tr>
  </thead>
  <tbody>
    <tr><td>复杂且不可扩展的密钥管理</td><td>基于秘密共享的 MPC 方案（§III-C）</td><td>可扩展 AllReduce、抗半诚实 rank</td></tr>
    <tr><td>黑盒式 AllReduce 性能慢</td><td>AllReduce 算法协同设计（§III-D）</td><td>可扩展、灵活</td></tr>
    <tr><td>HE 加解密开销高</td><td>一次性垫加/解密（§III-E）</td><td>低成本、有保证的数据分发</td></tr>
  </tbody>
</table>
<p class="sc174-note" style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 Fig. 1 与 §I-B 的三大创新对应关系。</p>
</div>

<p><strong>武器一：秘密共享式 MPC 加密（归约段）。</strong>每个 rank 用一个基于 AES 的伪随机数生成器，按“通信轮次 t、rank 号 r、元素下标 i”生成自己的秘密份额：SS(x) = PRNG(t, r, i)（§III-C）。其中 t 是每次 AllReduce 调用递增一次的 nonce，保证每一轮都用新鲜的份额与掩码。然后每个 rank 把份额发给下一个邻居、接收上一个邻居的份额，再用“自己的逆运算 + 邻居份额”对输入做掩码：</p>

<ul>
  <li><strong>求和（SUM）</strong>：e(r,i) = x − SS(r) + SS(r−1)，加密时减去自己的份额、加上上一邻居的份额（§III-C，Eq. 3）；</li>
  <li><strong>求积（PROD）</strong>：e(r,i) = x ÷ SS(r) × SS(r−1)，除以自己、乘以邻居（§III-C，Eq. 4）；</li>
  <li><strong>异或（BXOR）</strong>：e(r,i) = x ⊕ SS(r) ⊕ SS(r−1)，利用 XOR 的逆就是自身（§III-C，Eq. 5）。</li>
</ul>

<p>这些份额在 AllReduce 的归约过程中会自然两两抵消（如 Fig. 1 所示 −s0+s2−s1+s0−s2+s1 = 0），因此无需 HE 那套重量级解密。关键性质是：<strong>整数操作永远无损、且没有密文膨胀</strong>（§III-C）。作者用 10 万次整数加密的统计分布（Table III）验证了密文与明文在均值、方差、分位数上几乎不可区分。浮点数则沿用同一套逻辑，只是会因两次额外的浮点掩码引入一点标准舍入误差，不改变误差模型（§III-C）。</p>

<div class="sc174-school">
<p><strong>秘密共享（secret sharing）是什么。</strong>它是多方安全计算（MPC）的基础构件：每个参与方把秘密拆成若干“份额”（share）分给邻居，单看任何一个份额都只是随机数、看不出原值，只有把份额按规则合起来才能还原结果。MPCAR 让每个 rank 自己生成份额、只和前后两个邻居交换，既保护明文、又省掉 HE 的全局密钥分发——这正是它能摆脱“密钥管理”包袱的原因（§III-B、§III-C）。</p>
</div>

<p><strong>武器二：AllReduce 算法协同设计。</strong>MPCAR 不再把 AllReduce 当黑盒，而是显式支持两种标准分解（§III-D，Fig. 3）：一是 <strong>Reduce + Broadcast（R+B）</strong>——先把结果归约到 root，再广播回所有人；二是 <strong>ReduceScatter + AllGather（RS+AG）</strong>——先把结果分散归约到每个 rank 各持一部分，再 AllGather 分发。两种分解里，网络上传送的都只有 MPC 加密后的密文，rank 自己的贡献留在本地；归约段结束时没有任何 rank 能拿到全部明文结果，从而同时抵御网络窃听（AT-1）与内部 rank 窥探（AT-2）（§III-D）。</p>

<p><strong>武器三：一次性垫式分发（分发段）。</strong>分发阶段纯粹是“把已归约好的结果发给别人”，是单向通信、没有计算，不需要重量级密码保护。作者因此采用基于一次性垫（Vernam 密码）的按位掩码：分发前加密、分发后解密，明文从不暴露给网络（AT-1），而分发的是已经归约好的结果，任何 rank 的原始输入都无法被反推（AT-2）（§III-E）。一次性垫的难点在于“随机垫如何安全共享、如何保证所有 rank 用同一把垫”——MPCAR 用 RSA-2048 做一次性引导：root 生成 OTP，用 RSA 加密后分发给各 rank，各 rank 用自己的私钥解出（§III-E）。OTP 与秘密份额遵循同一套刷新节奏，从而保住全局、局部、时间三种安全（对应 HEAR 的三级安全）；同时 MPCAR 也开放了插件接口，用户可换成其它密码学上可靠的方案（§III-E、§IV）。</p>

<p>光有机制还不够，系统层面作者还叠了几层优化（§III-F、§IV）：<strong>流水线</strong>把消息分块，让某块的归约与下一块的 MPC 加密、上一块的 OTP 解密重叠执行；<strong>功能划分</strong>把“集合通信 + 简单步骤”放进主线程、“复杂加密计算”放进计算线程，规避传统非阻塞集合通信里反复 Test 调用的资源浪费；再加上页对齐内存池、SIMD（AVX2/AVX-512）向量化与循环展开。这套组合拳让 MPCAR 能以用户态运行时 mpcar 的形式，通过 LD_PRELOAD 拦截 AllReduce 调用透明生效，并可用环境变量切换 R+B / RS+AG 算法、开关流水线/功能划分（§IV）。</p>

<div class="sc174-key"><p>一句话记住：把 AllReduce 拆成“归约 + 分发”两段——归约段用秘密共享（无密钥管理、无密文膨胀、天然抗内部半诚实 rank），分发段用一次性垫（单向轻量、RSA 只做一次引导）；两段各用最适合的安全工具，才换来 2.8% 级别的低开销。</p></div>

<p>安全上，作者用通用可组合（UC）框架给出了形式化证明（§III-G，Theorem 1），在 F<sub>Clock</sub>、F<sub>Net</sub> 两个辅助理想功能下证明 MPCAR 安全实现了理想功能 F<sub>AllReduce</sub>。不过作者也如实标注了边界：当前分析聚焦半诚实对手，要扩展到完全恶意的参与者还需额外机制（§I-B）。</p>

<h2 id="sc174-exp">四、实验解读：五个平台、8192 rank 的答卷</h2>

<p>评测的广度是这篇论文的一大看点。作者在五个平台上一一做了对比（§V-A，Table IV）：校园级集群 Expanse（SDSC）、AWS 云的 hpc7a.96xlarge 实例，以及三台 DOE 超算 Perlmutter（NERSC）、Frontier（OLCF）与 Aurora（ALCF）——其中后两台是百亿亿次级系统，作者脚注注明截至 2026 年 8 月它们分别位居 Top500 第 3、第 4（§I 脚注）。基线是原生 MPI（无保护）与 HEAR（SOTA 同态加密方案，比通用 HE 方案快两个数量级以上）（§V-A）。</p>

<p>先看开销到底被压到了什么程度。作者用单个 block 关闭重叠来分解各步骤耗时（§V-B，Fig. 5）：HEAR 相对原生 MPI 多出的时间几乎全在 HE 加密/解密上（Expanse 累计 50.4%、AWS 18.4%）；MPCAR 用 OTP 加解密替代重量级 HE 解密、再叠加 SIMD，把额外开销降到 Expanse 2.8%、AWS 1.2%。这是整篇论文最有冲击力的一笔——安全 AllReduce 第一次摸到了“几乎等于裸跑”的门槛。</p>

<p>可扩展性是第二条主线。初始化上（§V-C，Fig. 6），HEAR 从 128 rank 的 13.3 µs 涨到 8192 rank 的超 211 µs，而 MPCAR 靠“环状邻居交换 + 单次广播”只从 3.4 µs 温和涨到 22.4 µs，曲线几乎平躺。稳态性能上（§V-C，Fig. 7、Fig. 8）：8 字节小消息延迟，MPCAR 在 Expanse 上最高降 30.5%、平均 16.0%，AWS 上最高 27.5%、平均 12.4%；8 MB 大消息吞吐，MPCAR 在 Expanse 上最高提 41.2%、平均 27.5%，AWS 上最高 17.1%、平均 11.3%。而且这种优势在更高 core 数下持续保持——这正是“本地掩码、数据移动仍走优化后的 MPI 集合调度”这一设计的直接回报（§V-C）。</p>

<figure class="sc174-fig">
  <img src="/assets/sc26comm/174/fig07-latency.png" alt="原论文 Fig.7 8 字节小消息 AllReduce 延迟随 rank 数扩展" loading="lazy">
  <figcaption>图 3（原论文 Fig. 7）：8 字节小消息 MPI AllReduce 延迟随 rank 数（Expanse 128–4096、AWS 192–6144）的变化，对比 MPI 基线、HEAR 与 MPCAR，共 10 万次迭代取均值。MPCAR 在各规模下都稳定优于 HEAR：Expanse 上最高降 30.5%、平均 16.0%，AWS 上最高 27.5%、平均 12.4%。它说明：在延迟敏感的小消息场景下，MPCAR 的轻量加密路径优势明显，且随规模扩大持续保持。<span class="sc174-src">图源：Qi et al., SC ’26, © IEEE（原论文 Fig. 7），中文说明由本文整理。</span></figcaption>
</figure>

<p>真实负载也兑现了。作者先用三个 AllReduce 密集的 DNN 代理应用做测试（§V-D，Fig. 9）：ResNet-152 上，MPCAR 把 HEAR 相对 MPI 的 25.0% 开销降到 16.2%（Expanse）、10.2% 降到 3.8%（AWS），最高加速 9.6%（2048 rank）；DLRM 与 CosmoFlow 里 AllReduce 占比随规模下降（AlltoAll、P2P、AllGather 逐渐成为瓶颈），收益相应收窄，但 MPCAR 始终优于 HEAR。最有代表性的是 DeepSeek 蒸馏模型的监督微调（§V-E，Fig. 10）：在 Perlmutter、Frontier、Aurora 三台超算上、最高 8192 rank 的数据并行规模下，MPCAR 相对 HEAR 的开销削减普遍在三到六成之间，Qwen-1.5B 在 Aurora 上更高达 70.6%、执行时间最多快 21.3%；LLaMA-70B 上最高快 14.5%、平均削减 49.4% 的开销。</p>

<figure class="sc174-fig">
  <img src="/assets/sc26comm/174/fig06-init.png" alt="原论文 Fig.6 MPI_Init 初始化开销随 rank 数变化" loading="lazy">
  <figcaption>图 4（原论文 Fig. 6）：MPI_Init 阶段额外初始化开销随 rank 数（128–8192，Perlmutter）的变化，对比 HEAR 与 MPCAR。HEAR 因 AllGather/Broadcast 式密钥交换，从 128 rank 的 13.3 µs 涨到 8192 rank 的超 211 µs；MPCAR 靠环状邻居交换 + 单次广播，仅从 3.4 µs 温和涨到 22.4 µs，曲线几乎平躺。它说明：HEAR 的可扩展性一部分被转移进了初始化阶段，而 MPCAR 的初始化几乎不随规模增长。<span class="sc174-src">图源：Qi et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span></figcaption>
</figure>

<p>需要冷静看待的一点是：这篇论文的可复现性评价并不理想。随文的 Reproducibility Report 显示，作者提供的 artifact 只有预编译的共享库与二进制，评测者在 Frontier 上因缺少 libcuda.so.1 等共享库无法运行，源码当时也未公开，最终“可用/功能/复现”三项徽章均未授予。这与论文本身的多平台结论无关，但对想自行验证的读者是个提醒：评测数字可信度需要谨慎，或等待源码开源后再复核。</p>

<h2 id="sc174-end">小结</h2>

<p>MPCAR 回答的是一个“安全与性能能否兼得”的老问题。它先论证 AllReduce 可以拆成“归约 + 分发”两段，然后用秘密共享护住归约段、用一次性垫护住分发段，把 SOTA 同态加密方案那套昂贵的密钥管理与加解密开销一次性绕过；辅以算法协同设计与流水线、功能划分等系统优化，最终在五个平台、最高 8192 rank 的规模上，把延迟最高降 30.5%、吞吐最高提 41.2%，并把相对原生 MPI 的开销压到 2.8%（Expanse）与 1.2%（AWS）。</p>

<p>更值得留意的是它的威胁模型升级：HEAR 只防网络窃听，MPCAR 额外防住了“内部半诚实 rank”——这对联邦学习、多租户集群这类同行不可信的落地场景，是质的差别。当然，半诚实假设本身仍是边界，恶意参与者的防御有待后续工作。若作者后续补上源码与可移植构建，这篇论文有望成为“安全集合通信”走向实用的一块重要垫脚石。</p>

<h2 id="sc174-authors">作者与团队</h2>

<p>论文共 5 位作者，分属四所美国高校。第一作者 Hao Qi 与通信作者（corresponding author）Xiaoyi Lu 同属<span style="white-space:nowrap">佛罗里达大学</span>（University of Florida, Gainesville）；Weicong Chen 来自<span style="white-space:nowrap">加州大学默塞德分校</span>（UC Merced），Chenghong Wang 来自<span style="white-space:nowrap">印第安纳大学</span>（Indiana University, Bloomington），Caiwen Ding 来自<span style="white-space:nowrap">明尼苏达大学</span>（University of Minnesota, Minneapolis）（以上单位信息均据论文作者页）。值得一提的是，Hao Qi、Weicong Chen、Chenghong Wang、Xiaoyi Lu 四人也是此前 SC ’25 差分隐私 AllReduce 工作 DPAR（本文参考文献 [19]）的作者团队，可见这是一个长期深耕“安全集合通信”方向的研究组。</p>

<h2 id="sc174-ref">参考资料</h2>

<ol>
  <li>Qi, H., Chen, W., Wang, C., Ding, C., &amp; Lu, X. <em>MPCAR: Scalable and Secure Multi-Party Computation-Based AllReduce</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>Chrapek, M., Khalilov, M., &amp; Hoefler, T. <em>HEAR: Homomorphically Encrypted AllReduce</em>. SC ’23, 2023.（MPCAR 的主要对比基线）</li>
  <li>论文 artifact 仓库（Zenodo DOI，随文附录提供）：https://doi.org/10.5281/zenodo.21545658</li>
</ol>
