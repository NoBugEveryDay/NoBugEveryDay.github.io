---
title: "2026 Gordon Bell 入围解读：El Capitan 上的蛋白质结构“蒸馏”工厂"
date: 2026-11-27T16:00
slug: exascale-distillation-protein-structure
categories: [论文研读]
tags: [高性能计算, 超算, 深度学习, 蛋白质结构预测, Gordon Bell]
description: "AlphaFold 3 权重开源、许可证却严格受限，训练下一代蛋白质结构模型的真正瓶颈不再是训练而是“造数据”——用教师模型的输出蒸馏出下一轮训练集。2026 年 Gordon Bell 入围论文 ElMerFold 把这件“造数据”的活搬到 El Capitan 上，做到 6,718 结构/秒、比最先进快 45.4 倍。本文从应用用途、计算挑战、技术方法、实验解读四部分拆解。"
---

AlphaFold 3 权重开源、许可证却严格受限，训练下一代蛋白质结构模型的真正瓶颈不再是训练而是“造数据”——用教师模型的输出蒸馏出下一轮训练集。2026 年 Gordon Bell 入围论文 ElMerFold 把这件“造数据”的活搬到 El Capitan 上，做到 6,718 结构/秒、比最先进快 45.4 倍。本文从应用用途、计算挑战、技术方法、实验解读四部分拆解。

<!-- more -->

<style>
  .post-body .emf-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .emf-tbl { overflow-x: auto; }

  .emf-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .emf-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .emf-notice::before { color: #d9a545; } }
  .emf-notice p { margin: 0.35rem 0; }

  .emf-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .emf-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .emf-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .emf-toc li { margin: 0.15rem 0; }
  .emf-toc a { color: var(--accent); text-decoration: none; }

  .emf-stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  .emf-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .emf-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .emf-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .emf-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .emf-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .emf-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .emf-fig .emf-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .emf-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .emf-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .emf-key::before { color: var(--accent); } }
  .emf-key p { margin: 0.3rem 0; }

  .emf-paper {
    border: 1.5px dashed var(--accent);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .emf-paper::before { content: "原文摘录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .emf-paper p { margin: 0.3rem 0; }

  .emf-formula {
    text-align: center;
    overflow-x: auto;
    padding: 0.7rem 0.5rem;
    margin: 0.8rem 0;
    font-family: 'Cambria Math', 'STIX Two Math', 'Latin Modern Math', 'Times New Roman', serif;
    font-size: 1.08rem;
  }
  .emf-formula sub, .emf-formula sup { font-size: 0.72em; line-height: 1; }

  .emf-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .emf-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .emf-school p { margin: 0.3rem 0; }

  .emf-tbl table { margin: 1rem 0; font-size: 0.88rem; }
  .emf-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .emf-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .emf-tbl tr.emf-hl td { background: color-mix(in srgb, var(--accent) 10%, transparent); font-weight: 600; }
  .emf-tbl .emf-num { white-space: nowrap; font-variant-numeric: tabular-nums; }
  .emf-note { color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  .post-title { word-break: keep-all; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="emf-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Exascale Distillation Workflows for Protein Structure Prediction on El Capitan</em>（Nikoli Dryden 等，SC ’26；中文译名《El Capitan 上蛋白质结构预测的 E 级蒸馏工作流》）。</p>
  <p>该论文<strong>入围</strong> 2026 年度 ACM Gordon Bell 奖（ACM 颁发、被誉为“超算应用领域的诺贝尔奖”，每年仅一项主奖）——2026 年度入围与颁奖在美国芝加哥 SC26 大会公布；当届获奖成果为 FeMoco 量子化学模拟，本文是入围成果之一，请注意区分“入围”与“获奖”。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="emf-toc">
  <ol>
    <li><a href="#emf-intro">引子：造数据的成本，正在超过训练本身</a></li>
    <li><a href="#emf-app">应用用途：开放模型缺的不是权重，是数据</a></li>
    <li><a href="#emf-challenge">计算挑战：一条流水线，四座大山</a></li>
    <li><a href="#emf-method">技术方法：推理、工作流、I/O、容错四线并进</a></li>
    <li><a href="#emf-exp">实验解读：6,718 结构/秒是怎么算出来的</a></li>
    <li><a href="#emf-end">结语：合成数据时代的燃料工厂</a></li>
  </ol>
</div>

<div class="emf-stats">
  <div class="emf-stat"><b>4,100 万</b><span>蛋白质（MGnify 单体）</span></div>
  <div class="emf-stat"><b>6,718 结构/秒</b><span>含 I/O 与启动时间</span></div>
  <div class="emf-stat"><b>45.4×</b><span>较最先进工作流加速</span></div>
  <div class="emf-stat"><b>1.99 Eflop/s</b><span>FP32 推理峰值（持续 1.81）</span></div>
  <div class="emf-stat"><b>11,200 节点</b><span>44,800 个 MI300A APU</span></div>
  <div class="emf-stat"><b>≈4 小时</b><span>全量数据集（原估计 8 天）</span></div>
</div>

<section id="emf-intro">
<p>把一条氨基酸序列翻译成三维结构，曾是生物学里最顽固的难题之一。2020 年底 AlphaFold 2 把它做到接近实验精度，DeepMind 团队因此在 2024 年拿下诺贝尔化学奖；2024 年发布的 AlphaFold 3 更进一步，把单体蛋白质、复合物、配体一网打尽。但 AlphaFold 3 只开源了权重，许可证严格受限，训练代码和训练数据集都不公开——外界想研究它的训练流程、塞进新数据、改造成新用途，都无从下手。</p>
<p>于是有了 OpenFold 这条“完全开放”的复刻路线。而开放模型要追上闭源前沿，卡脖子的往往不是训练本身，而是<strong>造数据</strong>：AlphaFold 3 当年训练，就用了约 4,100 万个单体蛋白质、由 AlphaFold 2 预测出的结构。论文给出一组反直觉的数字——训练 AlphaFold 3 本身（含超参调优）估计只需约 3 天（用满 El Capitan），但生产这批“蒸馏数据集”需要的算力是训练的好几倍。</p>
<p>这里出现了一个在深度学习里越来越常见的词：<strong>蒸馏（distillation）</strong>。它最早指把大模型（教师）的知识压缩进小模型（学生）；今天更宽泛的用法是——<strong>用预训练模型的输出，去当下一轮训练的数据</strong>。用 AlphaFold 2 的输出训练 AlphaFold 3，用大语言模型生成的合成数据与 AI 反馈训练下一代 LLM，都是同一件事：模型越好，造出来的数据越好；数据越好，训出来的模型越好。这是一条自我强化的正循环。</p>
<div class="emf-school">
<p><strong>名词课堂：蒸馏（distillation）。</strong>“蒸馏”在这里是个比喻：把教师模型里蕴含的“知识”提取出来，浓缩成一批可以喂给别的模型的数据。最经典的定义来自 Hinton 2014——让一个小模型去学大模型的输出概率，而不是直接学标签；这篇论文用的是更广义的“用预训练模型产出高质量数据供后续训练”。对蛋白质结构预测而言，教师模型的输出就是“这条序列长成什么样”的结构预测，这些预测被收集起来，成为下一代模型的训练燃料。顺带一提，让模型用自己之前预测的结构继续训练自己，叫自蒸馏（self-distillation），是这条正循环的极致形态。</p>
</div>
<p>这篇 SC’26 入围论文干的就是这件事。它把 OpenFold 3 单体蛋白质蒸馏数据集的生产，搬到 El Capitan（Top500 第 2）上，做成一个名叫 <strong>ElMerFold</strong> 的优化工作流，把吞吐推到 6,718 结构/秒——比现有最先进做法快 45.4 倍。怎么做到的？答案横跨推理、工作流、I/O、容错四个层面，本文逐一拆开。</p>

<figure class="emf-fig">
  <a href="/assets/protein-distillation/fig1-workflow.png" target="_blank" rel="noopener"><img src="/assets/protein-distillation/fig1-workflow.png" alt="原论文 Fig.1 蒸馏工作流与 OpenFold 2 架构总览（点击查看原尺寸）" loading="lazy"></a>
  <figcaption>图 1（原论文 Fig. 1）：工作流与模型总览。左：OpenFold 单体蛋白质蒸馏数据生成的完整流水线——从预计算 MSA、多样性过滤、模板搜索，到两个 OpenFold 2 模型（有无模板各一）的推理与结构精修，再到打分保存；右：OpenFold 2 模型结构（Evoformer 堆叠 + Structure module）。这张图是全文的“地图”，后面所有优化都挂在这条流水线的某个环节上。原图横跨双栏，在正文列里缩得较小，点击图片可在新标签页查看原尺寸大图。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>
</section>

<h2 id="emf-app">一、应用用途：开放模型缺的不是权重，是数据</h2>

<h3>1. 蛋白质结构预测为什么值钱</h3>
<p>理解蛋白质和生物复合物的结构，是药物、抗体、治疗设计等一系列应用的关键前提。问题在于：用实验手段（X 射线晶体学、冷冻电镜等）测定结构，费时、昂贵，常常要耗上几个月，这让“高通量设计—实验验证”的循环根本转不起来。因此，能用计算手段从氨基酸序列直接预测结构——即“蛋白质折叠问题”——一直是生物学的头号大挑战。AlphaFold 系列模型的突破，本质上是把这个过程从“几个月”压到了“几秒钟”。</p>

<h3>2. AlphaFold 3 的开源限制，与 OpenFold 的价值</h3>
<p>但前沿模型并不完全开放。AlphaFold 3 提供了公开权重和一个推理服务器，可它的权重和输出都放在一份严格受限的许可证下，训练代码与训练数据集干脆不可得。这直接堵死了三条路：研究不同的训练流程、融入新的训练数据、把模型适配到新应用。</p>
<p>OpenFold 是 AlphaFold 2 的完全开源复刻。它此前已经带来过实打实的洞见——比如关于模型到底需要多少数据、学习动态是怎么演化的——证明了把能力开放给整个社区的价值。本文要服务的最终目标 OpenFold 3，正是想把这份“开放”延续到 AlphaFold 3 那一代的能力上去。而要训出 OpenFold 3，第一步不是调模型，而是先造出一批和 AlphaFold 3 训练集同规格的数据。</p>

<h3>3. 蒸馏数据集：训练下一代开放模型的燃料</h3>
<p>AlphaFold 3 当年训练时，部分训练数据是约 4,100 万个来自 MGnify 库的单体蛋白质，其结构由 AlphaFold 2 预测得到。用公开的 OpenFold 蒸馏工作流去生产一批同规格的数据，估计要占用<strong>全部 El Capitan 超过一周</strong>；如果再把范围扩到多聚体等更多数据集，还得再搭进去一个月甚至更久。这种极端的算力需求，已经把蒸馏数据集的生产卡成了瓶颈——现有的 AlphaFold 3 复刻（Chai-1、Boltz-1 等）都只能退而求其次，用更小的数据集。</p>
<p>这篇论文要做的，就是以“单体蛋白质蒸馏数据集”为样板，把这件事的成本打下来，作为训练 OpenFold 3 的前奏。它同时也是一份宣言：随着蒸馏与合成数据越来越普遍，这类“造数据”的工作流，会反过来成为驱动科学进步的关键基础设施。</p>

<h2 id="emf-challenge">二、计算挑战：一条流水线，四座大山</h2>
<p>动身优化之前，先把三件事摊开说：<strong>要算什么、现在有什么做法、它们各自卡在哪。</strong></p>

<h3>1. 要算什么：一条多模型流水线</h3>
<p>这绝不是“把一张图丢进模型”那么单纯。完整的蒸馏流水线（见开篇图 1）以两个预训练 OpenFold 2 模型的推理为中心，前后串着一串传统生物信息学工具：约 4,100 万条 MGnify 序列，其<strong>多序列比对（MSA）</strong>要先用 jackhmmer 和 hhblits 预计算好、再用 MMseqs2 合并过滤；然后跑两个模型的推理——一个不用结构模板、一个用（模板来自对 PDB70 库的 hhsearch 搜索）；还要给 OpenFold 3 计算结构模板；最后对预测出的结构做力场精修（relaxation）、打分、落盘。整个工作流涉及多个 ML 模型与传统模拟工具链的深度耦合。</p>
<div class="emf-school">
<p><strong>名词课堂：MSA（多序列比对）。</strong>一条蛋白质序列单独看，信息有限；但把成千上万条进化上相关的同源序列排成一行行对齐，就能看出哪些位置“不能乱改”（保守位点）、哪些位置“常一起变”（共进化）。AlphaFold 系模型正是靠这种进化信号，推断出残基之间在空间上的接触。生成 MSA 要跑 jackhmmer、hhblits 这类数据库搜索工具，非常吃磁盘和内存——这也是为什么本文里 MSA 是预计算好的、塞满了 1.6 PiB。</p>
</div>
<p>真正让优化难以下手的，是输入尺度的极端不均匀。序列长度（残基数）分布见 Fig. 2：<strong>均值 231、中位数 146、众数 77</strong>，绝大多数蛋白质很短，但尾巴拖得极长——超过 10,000 残基的有 226 条。长度直接决定算力：短序列一次推理几秒，长序列一条就要几分钟到<strong>超过一小时</strong>。而每个预测还要访问约 380 GiB 的静态辅助数据（模板、模型参数、蛋白质数据库），预计算好的 MSA 数据集未压缩约 1.6 PiB、压缩后约 260 TiB。</p>

<figure class="emf-fig">
  <img src="/assets/protein-distillation/fig2-seqlen.png" alt="原论文 Fig.2 序列长度分布" loading="lazy">
  <figcaption>图 2（原论文 Fig. 2）：蒸馏数据集的序列长度分布。横轴是残基数，纵轴是（对数刻度的）数量；标出的各区间计数：0–100 有 1,220 万、100–200 有 1,580 万，而 10,000 以上只剩 226 条。这种“绝大多数很短、极少数极长”的分布，是后面所有 I/O、调度、内存优化的根源。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<h3>2. 现有做法：单机批推理与通用 MLOps</h3>
<p>OpenFold 2 自带一套优化得不错的 PyTorch 推理实现，还通过 DeepSpeed4Science 提供了手写 CUDA kernel。但这些 kernel 只针对 NVIDIA GPU、为 Ampere 架构调过优，放到 AMD 的 GPU/APU 上要么跑不动、要么性能惨淡。同样，FlashAttention 这类广泛使用的高效注意力实现，不支持 Evoformer 需要的特定注意力操作；FastFold、ScaleFold 聚焦的是训练阶段，也瞄准 NVIDIA。</p>
<p>那能不能套用现成的推理服务器？vLLM、Ollama、llama.cpp 这些为 LLM 打造的方案都不支持 OpenFold 2；PyTorch 的模型编译与导出，面对这个复杂的模型要么直接失败、要么毫无收益。更根本的是：现有推理方案都无法融进“蒸馏数据生成”这条更长的流水线。而 I/O 这边同样无解——1.6 PiB 的 MSA 数据集即使压缩也无法搬来搬去，必须放在一个支持快速随机读取的大型文件系统上，深度学习的标准套路（数据分片、预取）在这里统统不适用。</p>

<h3>3. 局限：四座大山</h3>
<p>把这些现状压缩成四个瓶颈，就是本文的靶子：</p>
<ul>
  <li><strong>推理吞吐低</strong>：注意力占约 61% 的推理时间，而内核与 AMD APU 不匹配，GPU 侧（XCD）利用率长期不足。</li>
  <li><strong>I/O 与调度开销吃掉算力</strong>：小文件随机访问是 Lustre 这类并行文件系统的克星，Python 进程启动的“文件风暴”更让大规模根本起不来。</li>
  <li><strong>故障重算</strong>：El Capitan 规模大、运行时间长，节点故障是必然事件；而启动开销巨大，出了故障不能简单推倒重来。</li>
  <li><strong>APU 异构利用率不足</strong>：CPU 核（CCD）与 GPU 核（XCD）的工作没能重叠起来，长序列把整块设备的内存占满时，短序列只能干等。</li>
</ul>
<div class="emf-school">
<p><strong>名词课堂：APU 与统一内存。</strong>普通服务器的 CPU 和 GPU 各有一块独立显存，数据要在两者之间来回搬。El Capitan 用的 AMD MI300A APU，把 CPU 核（CCD）和 GPU 核（XCD）做在同一颗芯片里、共享同一块 128 GiB 的 HBM3 内存——这就是“统一内存”：CPU 和 GPU 读写同一份数据，省掉了拷贝。代价是这颗芯片没有传统 DDR 内存，所以大块数据要靠外部的 Rabbit 近节点存储兜底。怎么把这种异构用好，正是本文的难点所在。</p>
</div>

<h2 id="emf-method">三、技术方法：推理、工作流、I/O、容错四线并进</h2>
<p>四座大山，对应四条战线。论文把整套优化命名为 <strong>ElMerFold</strong>，覆盖从单个 APU 的利用率、到节点怎么取数据、再到调度决策的完整层级。</p>

<h3>1. 推理侧：把模型“焊”进 APU，再让它并排跑</h3>
<p>原来的工作流每次推理都要拉起一个 Python 子进程，于是每一回都要重付 Python 初始化、库导入、ROCm 初始化、模型权重加载的成本，还在系统层面制造文件系统负载。论文的对策是<strong>持久化常驻推理服务器</strong>（Fig. 3）：节点启动时就把它拉起来，由它管理一组 C++ 移植的 of2.cpp 进程，覆盖四颗 APU，各自负责一个模型；模型权重常驻内存，启动成本被整个运行期的几千次推理摊薄，内存也被精心管理以防泄漏和跨推理污染。</p>
<p>一个关键的设计判断是：作者<strong>拒绝了批处理（batching）</strong>，改用并发超额订阅。批处理有三个硬伤——把长短不一的序列 padding 到等长会浪费算力；等一个批次凑齐的时间在“到达时间不可预测”的流水线里是不可接受的延迟；长序列本来就贴着内存容量跑，根本凑不成批。替代方案是让同一设备上最多跑 <strong>4 个并发推理进程</strong>：一个请求的 CPU 侧（数据摄取）可以和其它请求的 GPU 侧计算重叠，短序列填长序列的空档，显著提升 APU 的有效利用率。</p>
<p>kernel 层面则是真刀真枪地抠。OpenFold 2 有五种注意力变体，占了约 61% 的时间；团队发现 Triton 只支持五种 FP32 矩阵指令（MFMA）里的两种，导致 padding，于是改用 AMD 独有的 batched MFMA 写出无 padding 的注意力内核，再配合 LDS/DPP 两条归约路径、手工寄存器分配、指令减少与流水线（max3、exp2、log2 预缩放）。对内存受限的 pointwise attention，则用 DaCe 重写，达到 3.23 TB/s——正好是 STREAM 实测带宽峰值，比 Triton 版快 21.6 倍、比原始实现快 48.9 倍。最后还把整个模型从 PyTorch 移植成 C++（of2.cpp），把 kernel 间启动开销压到 1% 以下。精修同样没放过：移植到 C++/HIP、FP64 无原子保证确定性，做到 8.5–90 倍加速。所有改动都用 US-align 的 TM-Score 校验过——中位 1.00、恒大于 0.8，结构输出没有可见变化。</p>
<div class="emf-key"><p>推理侧一句话总结：<strong>常驻 + 并发 + 抠 kernel。</strong>常驻把启动成本摊薄到几千次推理；并发让短序列的 CPU 等待去填长序列的 GPU 空档；抠 kernel 则是把注意力这 61% 的时间用 HIP/DaCe 重写、榨到接近 roofline。</p></div>

<figure class="emf-fig">
  <img src="/assets/protein-distillation/fig3-server.png" alt="原论文 Fig.3 常驻推理服务器与任务调度示意" loading="lazy">
  <figcaption>图 3（原论文 Fig. 3）：节点上的常驻推理服务器与任务调度。每个节点启动时拉起持久推理服务器，管理四颗 APU 上的 of2.cpp 进程；在线内存估计器按序列长度与 MSA 深度预留内存、防止 OOM；CCD 池负责加载、过滤、模板搜索等 CPU 侧工作，与 XCD 上的推理并行。这是“推理侧 + 工作流侧”优化的交汇点。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<figure class="emf-fig">
  <img src="/assets/protein-distillation/fig5-timing.png" alt="原论文 Fig.5 推理计时分解堆叠柱状图" loading="lazy">
  <figcaption>图 5（原论文 Fig. 5）：按序列长度分箱的推理计时分解。柱子从左到右依次是 Base（基线）、XP（XCD 预处理）、Serv（推理服务器）、Kern（优化 kernel）、CPP（C++ 模型与精修）、Fin（最终 ElMerFold）；色块区分初始化开销、特征预处理、推理、精修四类耗时。可以看到每个阶段怎么被一步步压下去，长序列（右两箱）受益最明显。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span></figcaption>
</figure>

<h3>2. 工作流侧：资源感知的图调度</h3>
<p>原工作流是串行的，白白浪费了大量可并行、可重叠的机会。论文重写成一个<strong>资源感知的图调度器</strong>：每个任务由“操作 + 依赖（必须先完成的前置任务）+ 所需资源（CCD 核、内存、存储）”三元组描述，一个在线资源跟踪器只在依赖和资源都满足时才放行任务。调度分四级——启动前按长度把序列静态分配给节点，保证每个节点的长短混合均衡；每个节点贪婪地挑选序列开工；从就绪队列里任选任务执行以保证进展；再对因大内存需求而“饥饿”的任务放短暂的资源预留。于是长序列的高内存、长耗时，可以和多个短序列重叠着推进。</p>

<h3>3. I/O 侧：把数据搬到“家门口”</h3>
<p>I/O 的痛点很具体：MSA 太大不能复制，小文件随机访问又不适合 Lustre。论文的解法分两层。第一层是<strong>存储格式</strong>：MSA 用 Zstandard 从 1.6 PiB 压到约 260 TiB，再打包成约 15 GiB（未压缩）的档案——关键是把“压缩好的 MSA 打成 .tar”而不是“先 tar 再整体压缩”，配上把序列 ID 映射到“档案 + 字节偏移 + 大小”的预计算索引，一条 MSA 只需一次 seek 就能读出；预测出的结构也照此办理。第二层是<strong>近节点存储 Rabbit</strong>：720 个模块，每个 16 块 2 TiB NVMe，各连 16 个计算节点，提供 500 GiB 读共享文件系统 + 600 GiB 私有 XFS；静态辅助数据在启动时预填充、被挂到节点本地，省去重复存储。</p>
<p>还有一层看不见的功夫用在<strong>启动</strong>上：大规模 Python 工作流会因成千上万个进程同时去文件系统找模块和共享库而“文件风暴”，在 El Capitan 上甚至根本起不来。论文用 Spindle（拦截共享库加载、做负向元数据缓存）加上多进程预加载，把启动稳稳压住。</p>
<div class="emf-key"><p>I/O 侧一句话总结：<strong>数据不动，算力就空转。</strong>MSA 靠“压缩 + 索引”做到一次 seek 读出；静态数据放进离节点几步之遥的 Rabbit；启动用 Spindle 消掉文件风暴。后文会看到对照实验——不挂 Rabbit，128 节点时干脆一个结构都产不出来。</p></div>

<h3>4. 容错侧：故障了不重算</h3>
<p>El Capitan 的规模和运行时长意味着故障必然发生，而巨大的启动开销又让“重来”贵得不可接受。论文做了三件事：把 Flux 调度器的树形网络改成 “mincrit” 拓扑（最小化“不能挂”的关键节点数，关键节点最多 11 个、且只跑 Flux 不跑业务）；订阅节点故障事件，一有节点倒下，后台进程就识别它未完成的工作并自动重新分配到剩余节点；再叠加崩溃监控、任务重启、独立进程隔离 HIP 错误、启动早期失败的数据重试。这样，单节点故障只损失该节点未完成的那部分活，而不是整个作业。</p>

<h2 id="emf-exp">四、实验解读：6,718 结构/秒是怎么算出来的</h2>

<h3>1. 三个口径，先对齐</h3>
<p>性能数字最容易“注水”，论文先把尺子摆正。它定义了三个指标：<strong>结构/秒</strong>（每秒成功预测并写入 Lustre 的结构数，直接衡量数据集生产进度，但会被短序列抬高，每条序列最多出两个结构——两个模型各一）；<strong>原子/秒</strong>（每秒预测结构里的总原子数，更好反映真实序列长度）；<strong>推理 flop/s</strong>（只算模型推理、不含精修与其它环节）。除特别注明外，所有计时都含启动时间与 I/O。</p>

<h3>2. 45.4 倍：跟谁比，怎么比</h3>
<p>基线是公共 OpenFold 2 的 AMD 移植版，单节点中位吞吐是<strong>每 75.5 秒一个结构</strong>。要拿到大规模基线，论文假设它“完美扩展”到 11,200 节点——这是一个<strong>乐观假设</strong>，因为真实基线几乎不可能线性扩展；所以最终报出的 <strong>45.4 倍</strong>是一个<strong>保守下限</strong>，真实加速只会更高。值得注意的是，这 45.4 倍明显高于“推理 + 精修”单独优化带来的 15.2 倍（按长度分布归一化）——多出来的部分，正是工作流侧更激进的流水线与重叠换来的。</p>

<h3>3. 1.99 / 1.81 Eflop/s 的口径</h3>
<p>推理算力怎么量？大规模下无法精确测 FLOP，论文用自己写的符号性能模型（SymPy）估计，基础模型（带模板）的 FLOP 计数随序列长度 S 近似为：</p>
<div class="emf-formula">FLOPs(S) ≈ 347,904·S³ + 764,022,844·S² + 300,965,502,304·S</div>
<p>三次项主导——这正是长序列一跑一小时的原因。用 rocprof 实测校准，模型整体只低估约 1.8%（短序列最大 13.7%）。据此，本次 11,200 节点运行里，FP32 模型推理达到<strong>峰值 1.99 Eflop/s、含 I/O 持续 1.81 Eflop/s</strong>，并行效率 91%（结构/秒与原子/秒口径一致）。作为参照，El Capitan 全机 FP32 持续能力是 3.69 Eflop/s（HPL 是 1.809 Eflop/s）——1.81 大约是机器 FP32 能力的一半，另一半花在了精修、I/O 与工作流的其余环节上。</p>

<h3>4. Fig. 7：6 小时时间线里发生了什么</h3>
<figure class="emf-fig">
  <img src="/assets/protein-distillation/fig7-timeline.png" alt="原论文 Fig.7 11,200 节点 6 小时运行时间线与强扩展" loading="lazy">
  <figcaption>图 7（原论文 Fig. 7）：上图为 11,200 节点、6 小时运行的时间线，画出预测结构数与每 3 分钟一桶的 FLOP/s（接近峰值 1.99、持续 1.81 Eflop/s）；下图为结构/s 与原子/s 随节点数的强扩展，并标注了“完美扩展”的基线外推——ElMerFold 比它快 45.4 倍。所有数据都含启动与 I/O 时间。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 7），中文说明由本文整理。</span></figcaption>
</figure>
<p>这场 6 小时的全机运行，像一份“炼厂日志”。数据搬到 Rabbit 花了 125 秒（Lustre 聚合峰值 2.6 TiB/s），解包中位 174 秒；为避免压垮文件系统与 Spindle，作业启动被刻意错峰约 7 分钟，从提交到第一份结构输出约 20 分钟。之后吞吐稳定在 6,718 结构/秒，只有因序列长短混合带来的小幅波动。运行中发生 <strong>9 次节点故障</strong>，其未完成工作被自动重分配；约 1.5 小时处还撞上一次 Lustre 元数据服务器故障，短暂停滞了 MSA 加载与结构保存——整条曲线只在启动、收尾和这次文件系统停滞时跌落，其余时间贴着峰值。作业末尾会自动削减负载，因为检测到了分配额度即将用完。</p>

<h3>5. 单节点与延迟分布（Fig. 8 / Fig. 9）</h3>
<figure class="emf-fig">
  <img src="/assets/protein-distillation/fig8-single-node.png" alt="原论文 Fig.8 单节点运行时间线快照" loading="lazy">
  <figcaption>图 8（原论文 Fig. 8）：单个节点的运行时间线快照。不同色块代表过滤、模板搜索、推理、精修等不同任务；可以看到 CCD 与四个 XCD 上同时跑着大量任务，内存占用随长序列起落。核心信息是：在整个快照里，APU 从未空闲。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 8），中文说明由本文整理。</span></figcaption>
</figure>
<figure class="emf-fig">
  <img src="/assets/protein-distillation/fig9-latency.png" alt="原论文 Fig.9 推理与精修运行时分布箱线图" loading="lazy">
  <figcaption>图 9（原论文 Fig. 9）：单条推理与精修运行时分布的箱线图（带缺口）。模型推理的中位数约 0.3 秒，但最长单条超过 10,000 秒；精修最长约 500 秒。Model 3（无模板）比 Model 1 快约 3%；极重的长尾再次印证了序列长度分布的不均。<span class="emf-src">图源：Dryden et al., SC ’26, © IEEE（原论文 Fig. 9），中文说明由本文整理。</span></figcaption>
</figure>
<p>Fig. 8 的单节点快照，是把“利用率”讲透的一帧：CCD 和四个 XCD 上永远有活，在线内存估计器会在长序列吃内存时收紧并发。Fig. 9 则把长尾摆上台面——推理中位约 0.3 秒，最长的单条却要跑上 10,000 秒；Model 3（无模板）比 Model 1 快约 3%。这两张图合起来，正好对应“绝大多数很短、极少数极长”的分布：调度器必须同时伺候好这两种极端。</p>

<h3>6. 完成时间、成本，与作者交代的边界</h3>
<div class="emf-tbl">
<table>
  <thead>
    <tr><th>指标</th><th>数值</th><th>口径说明</th></tr>
  </thead>
  <tbody>
    <tr><td>结构吞吐</td><td class="emf-num">6,718 结构/秒</td><td>11,200 节点，含 I/O 与启动</td></tr>
    <tr><td>原子吞吐</td><td class="emf-num">≈1,480 万原子/秒</td><td>同上</td></tr>
    <tr><td>加速比</td><td class="emf-num">45.4×</td><td>相对“完美扩展”基线外推（保守下限）</td></tr>
    <tr><td>FP32 推理峰值</td><td class="emf-num">1.99 Eflop/s</td><td>仅推理，性能模型估计</td></tr>
    <tr><td>FP32 推理持续</td><td class="emf-num">1.81 Eflop/s</td><td>含 I/O，全运行</td></tr>
    <tr class="emf-hl"><td>全量数据集成时</td><td class="emf-num">≈4 小时</td><td>原“乐观”估计 8 天</td></tr>
  </tbody>
</table>
<p class="emf-note">数据整理自原论文 §VII 与 §VIII；加速比基线为公共 OpenFold 2 单节点中位吞吐（1 结构/75.5 秒）按完美扩展外推到 11,200 节点。原子吞吐由论文的 14.8M atoms/s 换算。</p>
</div>
<p>完成时间是最有体感的一栏：同一批数据，最初的乐观估计是“用满 El Capitan 也要 8 天”，ElMerFold 把它压到约 4 小时。这批数据随后真的被用来训练了 OpenFold 3（preview 2），其单体与多聚体结构能力可比 AlphaFold 3，抗体—抗原对接的 DockQ 从约 0.12 提升到约 0.21——蒸馏数据最难的模态受益最大。还有一个反差强烈的对照：把数据全放 Lustre、不挂 Rabbit，16 节点时只有 0.33 结构/秒，32 节点掉到 0.14，128 节点干脆一个都产不出来。</p>
<p>作者也如实交代了边界：当前只做 FP32（已验证的权重是 FP32，未为低精度推理调优；试过 TF32 会损害结构，Ozaki 的 BF16 仿真无显著收益）；性能模型只覆盖推理、不含精修与预处理；蒸馏不是一次性任务，ElMerFold 已被用于补充数据、并可推广到 OpenFold 3 等未来模型；更长的序列未来可上模型并行，短单体则可能从 APU 的分区模式（CPX/TPX）再榨出性能。把这些保留意见原样转述，比藏起来更有价值——它们正是下一轮工作的路线图。</p>

<section id="emf-end">
<h2>结语：合成数据时代的燃料工厂</h2>
<p>回到开头那句话：训练下一代模型的瓶颈，正在从“训练”转移到“造数据”。ElMerFold 的价值，不在于提出什么新的结构预测算法——它没有让预测更准——而在于把“造数据”这件事，从一笔“要用满 E 级超算一星期的天文账”，变成一门可以上机、可以优化、可以容错的系统工程。推理、工作流、I/O、容错四条线一起发力，才凑出了那个 45.4 倍。</p>
<p>它的意义也不止于蛋白质。科学机器学习普遍卡在“缺高质量数据”上，蒸馏（合成数据）是公认的解法；而 ElMerFold 证明了，El Capitan 这样为传统建模仿真设计的机器，也跑得动“深度模型 + 传统工具链”深度耦合的新负载。更有意思的是，论文自己披露，大量 kernel 优化是交给 agentic coding（Claude Fable 5、GPT-5.6 Sol）在专家指导下完成的——把原本要几天的活压到几小时。如此看来，未来每一代更强模型的背后，都站着一座像 ElMerFold 这样的燃料工厂；而这座工厂的流水线上，连“优化代码”本身，也已经开始自动化了。</p>
</section>
