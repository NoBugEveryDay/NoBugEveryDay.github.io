---
title: "SC26 论文解读：DistFP——把浮点 AllReduce 塞进可编程交换机"
date: 2026-12-04T13:45
slug: distfp-in-network-fp-allreduce
categories: [论文研读]
tags: [高性能计算, 集合通信, 网络内计算, 可编程交换机, PISA, AllReduce, 浮点运算, SmartNIC]
description: "主机-交换机协同分解浮点 AllReduce 的状态依赖：本地函数下放 SmartNIC，Tofino 1 实现 32 路聚合并行，FP32 带宽达 NCCL Ring 的 1.3×、FPISA 的 6.7×。"
---

分布式训练的梯度 AllReduce，通信开销长期是个隐形瓶颈。这篇 SC26 论文《DistFP: Scaling Floating-Point In-Network AllReduce on In-Path Programmable Switches》给出的解法有点“另类”：不让交换机硬扛浮点运算，而是把浮点加法按“状态依赖”拆开——本地能算的留在主机端的 FPGA SmartNIC，只有跨节点的归约状态才保留在可编程交换机里。结果是：在真实 Tofino 1 原型上，FP32 聚合带宽达到 NCCL Ring 的 1.3×、FPISA 的 6.7×，端到端 Qwen-1.8B LoRA 微调加速最高 1.14×。

<!-- more -->

<style>
  .post-body .sc040-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc040-tbl { overflow-x: auto; }

  .sc040-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc040-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc040-notice::before { color: #d9a545; } }
  .sc040-notice p { margin: 0.35rem 0; }

  .sc040-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc040-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc040-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc040-toc li { margin: 0.15rem 0; }
  .sc040-toc a { color: var(--accent); text-decoration: none; }

  .sc040-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc040-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc040-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc040-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc040-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sc040-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc040-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc040-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc040-fig .sc040-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc040-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc040-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc040-key::before { color: var(--accent); } }
  .sc040-key p { margin: 0.3rem 0; }

  .sc040-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc040-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc040-school p { margin: 0.3rem 0; }

  .sc040-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc040-tbl td {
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

<section class="sc040-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>DistFP: Scaling Floating-Point In-Network AllReduce on In-Path Programmable Switches</em>（Yingtao Li、Zihan Yang 等，浙江大学，SC ’26；中文可译《DistFP：在径可编程交换机上扩展浮点网内 AllReduce》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc040-toc">
  <ol>
    <li><a href="#sc040-bg">问题背景</a></li>
    <li><a href="#sc040-limit">现有方法的局限性</a></li>
    <li><a href="#sc040-method">技术创新点</a></li>
    <li><a href="#sc040-exp">实验解读</a></li>
    <li><a href="#sc040-end">小结</a></li>
    <li><a href="#sc040-authors">作者与团队</a></li>
    <li><a href="#sc040-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc040-stats">
  <div class="sc040-stat"><b>1.3×</b><span>FP32 聚合带宽 vs NCCL Ring</span></div>
  <div class="sc040-stat"><b>6.7×</b><span>FP32 聚合带宽 vs FPISA</span></div>
  <div class="sc040-stat"><b>16×</b><span>FP 聚合实例数（32 vs 2）</span></div>
  <div class="sc040-stat"><b>1.14×</b><span>端到端训练加速（8 节点）</span></div>
  <div class="sc040-stat"><b>98.6%</b><span>单个函数占满一级 VLIW</span></div>
  <div class="sc040-stat"><b>256 KB</b><span>algbw 饱和数据量（NCCL 需 64 MB）</span></div>
</div>

<h2 id="sc040-bg">一、问题背景：浮点梯度聚合为什么会卡住训练</h2>

<p>随着大模型规模一路膨胀，分布式训练里的通信需求水涨船高，跨节点聚合浮点梯度（gradient）渐渐成了训练的一块主要瓶颈（§I）。一次 AllReduce 要在所有 worker 之间交换并归约梯度，流量大、且落在每一步训练的关键路径上。</p>

<p>缓解这个问题的主流思路之一是<span style="white-space:nowrap">网络内聚合</span>（in-network aggregation，INA）：让交换机在转发数据的同时“顺手”把多路梯度加起来，从而少传一多半流量。论文算了一笔账（§II-B）：设节点数为 N、要聚合的数据量为 D，环形 AllReduce 的通信量是 2(N−1)/N·D，随 N 增大逼近 2D；而 INA 把交换机当作归约点，通信量直接压到 D——几乎省掉一半（§II-B）。这也解释了为什么 INA 在学界和工业界都吃得开。</p>

<p>论文把现有 INA 分成三类（§I）：一是 ASIC 专用芯片派，典型如 NVIDIA SHARP，直接在交换机 ASIC 里塞浮点单元（FPU），性能强、但一旦数值格式或聚合算子要变就得重新设计硬件；二是基于 PISA 可编程交换机的整数派，典型如 SwitchML 和 ATP，它们把浮点梯度先量化成整数再聚合；三是同样基于 PISA、但坚持做真·浮点的 FPISA。前两类各有短板，第三类又卡在一个“并行度”的硬伤上——这正是 DistFP 要解决的问题。</p>

<div class="sc040-school">
<p><strong>PISA 是什么。</strong>PISA（protocol-independent switch architecture，协议无关交换架构）是现代智能交换机的实际标准，基于 RMT 架构：一条由多级“流水线 stage”组成的可编程管线，每一级都有用于规则匹配的 SRAM/TCAM、做整数运算的算术单元（ALU）和维护跨包状态的寄存器。多级算力组合成若干“计算实例”（compute instance，CI）来处理自定义的交换机函数。可编程带来了灵活性，但它只提供整数运算，<strong>没有原生浮点数据通路</strong>——这是理解后面所有折腾的起点（§II-A，Fig. 1）。</p>
</div>

<h2 id="sc040-limit">二、现有方法的局限性：交换机“硬算”浮点有多贵</h2>

<p>既然 PISA 交换机只有整数运算，想在它上面做浮点聚合，就只剩两条路：要么量化成整数，要么用整数运算去“模拟”浮点加法。</p>

<p>第一条路的问题在于<strong>改变数值表示</strong>。SwitchML、ATP 这类整数 INA 会把浮点梯度量化后聚合，这就需要针对每个负载单独做收敛性验证，不能“开箱即用”（§I）。论文特别指出：OPT、Llama 3、Qwen 2.5、DeepSeek-V3、DeepSeek-R1 这些代表性大模型的公开训练配置里，都没报告采用整数量化梯度聚合（§I）。换句话说，整数路线与主流训练实践之间隔着一条验证鸿沟。</p>

<p>第二条路是 FPISA 的做法：把一次浮点加法拆成 9 个只含整数运算的交换机函数（拆分、加隐式前导 1、求最大指数、算指数差、对齐移位、有符号加法、转无符号、重规范化移位、合并位域，§II-C / Table I）。听着可行，但问题出在“贵”上——9 个函数里有两个特别吃资源：函数 4（对齐移位）和函数 7（重规范化移位）。论文实测，这俩函数各自吃掉一级流水线 128 条 VLIW 里的 126 条，利用率高达 <strong>98.6%</strong>，几乎把整级占满，没法和其他函数共享（§III-A，Table I、Fig. 3）。</p>

<p>后果是并行度被锁死：12 级的 Tofino 1 只能放下 2 个 FPISA 聚合实例，20 级的 Tofino 2 也只能放 6 个；即便用“包重循环”把重规范化挪到 egress 流水线的优化，Tofino 1 也只从 2 个涨到 3 个（因为 ingress/egress 共享硬件资源）。再算上可靠性、包过滤、结果广播等必需功能占用的资源，实际可部署的 FP 实例就是 2 个和 6 个，对应聚合吞吐分别只有理论峰值的 <strong>9.5% 和 26.6%</strong>（§I、§III-A）。</p>

<figure class="sc040-fig">
  <img src="/assets/sc26comm/040/fig05-switchml-vs-fpisa.png" alt="原论文 Fig.5 SwitchML 与 FPISA 的算法带宽对比" loading="lazy">
  <figcaption>图 1（原论文 Fig. 5）：在 100 Gb/s 网络上，整数 INA（SwitchML）与浮点 INA（FPISA）的算法带宽（algbw）对比，左为 12 级 Tofino 1 实测、右为 20 级 Tofino 2 建模。12 级时 SwitchML 每包能做 64 次整数运算、FPISA 只有 2 次 FP32，SwitchML 的 algbw 是 FPISA 的 20×；20 级时是 128 对 6，仍有 7.2×。它说明：交换机纯模拟浮点聚合的带宽效率低得不可接受，是推动“别让交换机硬算浮点”的直接动机。<span class="sc040-src">图源：Li et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span></figcaption>
</figure>

<p>FPISA 自己给出的解方是“下一代交换机加更复杂的算术单元（比如 fused-shift-add）”。但论文泼了盆冷水：交换机的带宽和 radix 增长得比芯片可用面积快，在固定的 die 面积预算下，把面积让给专用算术单元越来越难（§I）。换言之，指望硬件“长出”浮点单元不现实。</p>

<p>于是问题聚焦成三个挑战（§I）：<strong>C1</strong>——交换机端浮点聚合并行度太低；<strong>C2</strong>——把一些活挪到主机后，CPU/GPU 处理非字对齐的符号/指数/尾数字段效率又很差；<strong>C3</strong>——主机-交换机协同会引入额外的协议头和精度元数据开销。DistFP 就是围绕这三条逐一拆解的。</p>

<h2 id="sc040-method">三、技术创新点：按“状态依赖”把浮点加法拆成两半</h2>

<p>DistFP 的核心洞察是一句很朴素的话：<strong>浮点归约的 9 个函数，状态依赖并不相同</strong>。论文据此把它们分成两类（§IV-B）：一类是<span style="white-space:nowrap">worker 本地函数</span>（worker-local），它只对单个 worker 自己的数据做处理，不更新跨 worker 的归约状态；另一类是<span style="white-space:nowrap">集体函数</span>（collective），它合并多个 worker 的操作数、更新共享的归约状态。</p>

<p>对照 Table I 一数，9 个函数里<strong>只有 2 个是集体函数</strong>——函数 3-a（求所有 worker 的最大指数）和函数 5（有符号加法累加尾数）；其余 7 个全是 worker 本地操作。更要紧的是，那两个最吃资源、各占满一级 VLIW 的函数 4 和 7，恰恰都是 worker 本地函数（§IV-B）。既然它们的计算不涉及跨节点状态，把它们挪出交换机<strong>完全不影响浮点归约的语义</strong>。于是 DistFP 的策略水到渠成：交换机只保留集体函数（求最大指数、累加尾数），把 7 个本地函数统统下放到主机侧。原来只能放 2 个实例的 Tofino 1，现在能部署 <strong>32 个 FP 聚合实例、每包并行处理 32 个 FP 值</strong>，是 FPISA 的 16×（§I、§IV-B）。</p>

<figure class="sc040-fig">
  <a href="/assets/sc26comm/040/fig06-dataflow.png" target="_blank" rel="noopener"><img src="/assets/sc26comm/040/fig06-dataflow.png" alt="原论文 Fig.6 FPISA 与 DistFP-CPU、DistFP-SmartNIC 的数据流对比" loading="lazy"></a>
  <figcaption>图 2（原论文 Fig. 6）：跨 N 节点的三种 FP INA 数据流对比。(a) 原始 FPISA 把 9 个函数全放在交换机；(b) DistFP-CPU 把本地函数放主机 CPU、交换机只留“求最大指数”(3-a) 和“有符号加法”(5)；(c) DistFP-SmartNIC 进一步把本地处理挪到 FPGA SmartNIC 内联管线。它说明：状态依赖分解让交换机的每实例资源大幅下降，是并行度从 2 涨到 32 的关键。<span class="sc040-src">图源：Li et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span><span class="sc040-src">图内结构较密，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<p>但拆开之后，主机侧那 7 个本地函数成了新的瓶颈（挑战 C2）。这些函数要摆弄非字对齐的符号、指数、尾数字段（拼接、移位、端序转换），通用 CPU 对此天生不顺手。论文实测：即便用满 24 个 Xeon 核心、还用上 AVX 优化，DistFP-CPU 也只有 4.6 GB/s 的 algbw（约 57 Gbps），还占光 CPU；换成 GPU 上跑（DistFP-GPU）能到 7.4 GB/s（约 92 Gbps），但要占 12 个 SM（A100 共 108 个），且会让 BF16 GEMM 吞吐掉 11%（100 Gbps 场景）到 45%（400 Gbps 场景）（§IV-C，Fig. 7）。CPU 处理太慢，GPU 处理是“拿训练算力换通信”，两头都不划算。</p>

<p>DistFP 的答案是第三种硬件：<strong>FPGA SmartNIC 的内联处理</strong>。它把本地函数做成一串高频硬件管线，夹在 DMA 和网络传输模块之间，让数据在“从 GPU 显存搬到网线”的路上就被顺手处理完，不占 CPU 指令、也不抢 GPU 的 SM（§IV-D，Fig. 9）。这条管线分三块：Input Extract Unit 做拆分和补前导 1、Exp Diff &amp; Shift Unit 做指数差与对齐移位、Output Assemble Unit 做重规范化与合并输出。在 Alveo U50 原型上，整套聚合引擎只占 20.7% 的 LUT、18.1% 的 FF，却能顶到线速（§IV-D，Table II）。</p>

<div class="sc040-tbl">
<table>
  <thead>
    <tr><th>方案</th><th>处理位置</th><th>FP32 algbw / 网络吞吐</th><th>代价</th></tr>
  </thead>
  <tbody>
    <tr><td>DistFP-CPU</td><td>主机 CPU（24 核 + AVX）</td><td>4.6 GB/s（57 Gbps）</td><td>占满 CPU，吞吐最低</td></tr>
    <tr><td>DistFP-GPU</td><td>GPU SM（12 / 108）</td><td>7.4 GB/s（92 Gbps）</td><td>抢 SM，GEMM 掉 11%–45%</td></tr>
    <tr><td>SoC SmartNIC</td><td>BlueField-3 通用核</td><td>40 Gbps</td><td>仍有指令/调度开销</td></tr>
    <tr><td>DistFP-SmartNIC</td><td>FPGA（Alveo U50）</td><td>8 GB/s（线速）</td><td>占 20.7% LUT，不占 CPU/GPU</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §IV-C、§IV-D 与 Table II、Fig. 12。</p>
</div>

<p>最后是挑战 C3 的网络开销。浮点归约要先求最大指数、再按它对齐尾数、最后求和；本地对齐夹在交换机的两次归约之间，于是一次朴素实现会把每个 batch 拆成“指数包”和“尾数包”两次主机-交换机往返，多出一堆协议头和 padding，还要带精度元数据（§IV-C）。DistFP 用一招 <strong>SEMP</strong>（staggered exponent-mantissa pipeline，交错指数-尾数流水线）化解：第 i 批尾数的对齐，和第 i+1 批指数的求最大，彼此没有依赖，于是把“当前批的尾数”和“下一批的指数”<strong>塞进同一个包</strong>，让一次往返同时推进两个归约阶段，网络事务数几乎减半（§IV-E，Fig. 10）。首尾各有一半包作为边界，在张量足够大时被摊薄。</p>

<figure class="sc040-fig">
  <img src="/assets/sc26comm/040/fig10-semp.png" alt="原论文 Fig.10 SEMP 交错指数-尾数流水线的跨批包组织" loading="lazy">
  <figcaption>图 3（原论文 Fig. 10）：SEMP 的跨批包组织方式。(a) 不带 SEMP 时，指数包和尾数包分开、各自带协议头和 padding，交换机一半资源空闲；(b) SEMP 把当前批的尾数 Manti 和下一批的指数 Expi+1 装进同一个包，交换机同时激活“尾数求和”和“指数求最大”两组实例，资源利用率从 50% 提到 100%。它说明：SEMP 用跨批重叠摊薄了协议头开销，把主机-交换机协同多出来的那一次往返“藏”了起来。<span class="sc040-src">图源：Li et al., SC ’26, © IEEE（原论文 Fig. 10），中文说明由本文整理。</span></figcaption>
</figure>

<div class="sc040-key"><p>一句话记住：DistFP 没给交换机加浮点硬件，而是用“状态依赖分解”回答了一个取舍问题——交换机只该保留“跨 worker 共享状态”的那两个函数，其余 7 个本地函数交给 FPGA SmartNIC 内联处理，再用 SEMP 把拆包带来的网络开销补回来。三件事合起来，才把浮点 INA 从“2 个实例的玩具”变成“32 路并行的真系统”。</p></div>

<h2 id="sc040-exp">四、实验解读：1.3×、6.7× 与 1.14× 从哪来</h2>

<p>测试平台很“工整”：8 个节点，每节点双路 12 核 Xeon Silver 4214 + 一块 A100 GPU + 一块 Xilinx Alveo U50 FPGA SmartNIC，通过 100 Gb/s 链路连到一台 Tofino 1（Wedge100BF-32X）交换机；NCCL 基线跑在 Mellanox ConnectX-5 100 Gb/s 网卡上（§V 开头）。</p>

<p>先看精度，这是“动数值表示”类工作最容易翻车的地方。论文用 Llama-3.2-3B 在 Wikipedia 上微调时收集的 2516 万个梯度元素，在 8/32/128 节点、BF16/FP32 下让 DistFP 和 NCCL 聚合同样的输入，再和 FP64 累加的真值比绝对误差（§V-A，Fig. 11）。结论很干净：FP32 下 DistFP 精度与 NCCL 相当；BF16 下 DistFP 误差反而更低——因为 NCCL Ring 每一步中间舍入都累积误差，而 DistFP 只在尾数聚合完舍入一次（§V-A）。</p>

<p>带宽是重头戏。在 FP32 上，DistFP-32（每包 32 个 FP 值的实测版）拿到 NCCL Ring 的 <strong>1.3×</strong>、FPISA 的 <strong>6.7×</strong> 的 algbw（§V-D，Fig. 15）；按分析模型外推到一个“每包 256 个 FP 值”的假想交换机（DistFP-256），FP32 和 BF16 分别能到 NCCL 的 1.54× 和 1.49×。论文也如实指出：在 4 节点 BF16 这个点上，DistFP-32 反而略低于 NCCL，原因是 Tofino 1 的流水线级数限制了每包并行度、载荷太小（§V-D）。</p>

<figure class="sc040-fig">
  <img src="/assets/sc26comm/040/fig15-algbw.png" alt="原论文 Fig.15 DistFP 与 FPISA、NCCL 的算法带宽对比" loading="lazy">
  <figcaption>图 4（原论文 Fig. 15）：不同并行度与精度开销（PO）下，DistFP 与 FPISA、NCCL 的 algbw 对比，(a) 为 FP32（8-bit PO）、(b) 为 BF16（4-bit PO），4 节点与 8 节点各一组。DistFP-32 是实测，DistFP-256（Simulation）是分析模型外推。它说明：FP32 下 DistFP 达到 NCCL 的 1.3×、FPISA 的 6.7×，是本文最核心的性能结论。<span class="sc040-src">图源：Li et al., SC ’26, © IEEE（原论文 Fig. 15），中文说明由本文整理。</span></figcaption>
</figure>

<p>另一个有意思的细节是“饱和点”。论文测了 algbw 随 AllReduce 数据量的变化：DistFP 在 <strong>256 KB</strong> 就达到平台，而 NCCL Ring 至少要 64 MB（§V-D，Fig. 16）。原因在于 NCCL Ring 在 8 节点上要走 14 步通信、需要足够大的数据量才能摊薄延迟；DistFP 只用两次网络往返就完成聚合，小数据量下优势更明显——这对梯度切片、尤其小 batch 或小张量场景是实打实的利好。</p>

<p>落到真实训练上同样兑现。论文用 Qwen-1.8B 做 LoRA 微调（BF16 混合精度、batch 2、梯度累积 8、序列长 4096，Guanaco ShareGPT 式对话数据），DistFP 的平均迭代时间在 4 节点快 <strong>1.09×</strong>、8 节点快 <strong>1.14×</strong>，且训练 loss 曲线与 NCCL 几乎重合，说明收敛行为没有被破坏（§V-F，Fig. 18）。</p>

<p>作者也把边界讲清楚了（§VI）：一是节点数上限——当前 PISA 交换机的寄存器是 32 位，存完一个 FP32 尾数后只剩 7 位做进位，最多精确聚合 2⁷ = 128 个尾数，超过就可能溢出（BF16 位数更宽、能支持更大的组）；二是当前只实现了 AllReduce，ReduceScatter / AllGather 的适配留作未来工作；三是多机架扩展依赖分层 INA（每架 ToR 先归约再上送），会引入跨架延迟。这些都不影响一个清晰结论：在真实硬件上，浮点 INA 第一次摆脱了“并行度太低”的诅咒。</p>

<h2 id="sc040-end">小结</h2>

<p>DistFP 做的事情，本质是给“可编程交换机没有浮点单元”这个老问题换了个角度：不跟硬件对着干，而是承认浮点加法里只有极小一部分（求最大指数、累加尾数）真正需要“跨节点共享状态”，于是把其余部分下放给 FPGA SmartNIC，交换机只做它该做的那一点事。这一拆，把 Tofino 1 上可部署的 FP 聚合实例从 2 个提到 32 个，配合 SEMP 压掉协同带来的网络开销，最终换来 FP32 带宽对 NCCL Ring 的 1.3×、对 FPISA 的 6.7×，以及端到端训练最高 1.14× 的加速。</p>

<p>更值得玩味的是它的“可移植”姿态：论文强调这套分解并不依赖 Tofino 专属浮点硬件，只要目标交换机提供可编程解析、整数算术与比较、以及有状态寄存器，就能复刻（§VI-D）。当交换机芯片面积越来越不够分给专用浮点单元时，这种“主机-交换机按状态依赖分工”的思路，或许比等一颗带 FPU 的交换机来得更现实。</p>

<h2 id="sc040-authors">作者与团队</h2>

<p>论文由<span style="white-space:nowrap">浙江大学</span>团队完成，共 7 位作者（据论文作者页）。第一作者 Yingtao Li 与 Zihan Yang 贡献等同（署名处标注 * 表示 equal contribution），与 Mo Sun、Kaiqi Chen、Xuzheng Chen 同属浙江大学（杭州）；Jie Zhang 同时署名浙江大学宁波全球创新中心与浙江大学，Zeke Wang 属浙江大学，二人为通讯作者。这是一篇纯高校团队的硬件-系统类工作，全部作者邮箱均为 @zju.edu.cn。</p>

<h2 id="sc040-ref">参考资料</h2>

<ol>
  <li>Li, Y., Yang, Z., Sun, M., Zhang, J., Chen, K., Chen, X., &amp; Wang, Z. <em>DistFP: Scaling Floating-Point In-Network AllReduce on In-Path Programmable Switches</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>论文开源 artifact（Zenodo）：https://doi.org/10.5281/zenodo.19792058</li>
  <li>NVIDIA Collective Communications Library (NCCL) 官方文档：https://developer.nvidia.com/nccl</li>
</ol>
