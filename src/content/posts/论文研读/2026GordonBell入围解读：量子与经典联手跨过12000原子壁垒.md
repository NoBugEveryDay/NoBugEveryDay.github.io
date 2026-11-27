---
title: "2026 Gordon Bell 入围解读：量子与经典联手跨过 12,000 原子壁垒"
date: 2026-11-27T15:00
slug: crossing-12000-atom-barrier
categories: [论文研读]
tags: [高性能计算, 量子计算, 量子化学, 蛋白质, Gordon Bell]
description: "药物设计要算准蛋白-配体结合能，而高精度量子化学方法此前最远只推进到 303 个原子的 Trp-cage 迷你蛋白。这篇论文用量子嵌入把两个真实蛋白-配体复合物（最大 12,635 原子、31,795 个轨道）切成片段，片段电子构型在 156 量子比特的 IBM 量子处理器上采样，再交给 Fugaku、Miyabi-G、ROQUO 三台超算做子空间对角化，首次实现混合基组 + 端到端自动化工作流的 HQC 结合预测。本文从应用用途、计算挑战、技术方法、实验解读四个部分拆解这篇入围 2026 年 ACM Gordon Bell 奖的论文。"
---

药物设计要算准蛋白-配体结合能，而高精度量子化学方法此前最远只推进到 303 个原子的 Trp-cage 迷你蛋白。这篇论文用量子嵌入把两个真实蛋白-配体复合物（最大 12,635 原子、31,795 个轨道）切成片段，片段电子构型在 156 量子比特的 IBM 量子处理器上采样，再交给 Fugaku、Miyabi-G、ROQUO 三台超算做子空间对角化，首次实现混合基组 + 端到端自动化工作流的 HQC 结合预测。本文从应用用途、计算挑战、技术方法、实验解读四个部分拆解这篇入围 2026 年 ACM Gordon Bell 奖的论文。

<!-- more -->

<style>
  .post-body .hqc-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .hqc-tbl { overflow-x: auto; }

  .hqc-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .hqc-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .hqc-notice::before { color: #d9a545; } }
  .hqc-notice p { margin: 0.35rem 0; }

  .hqc-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .hqc-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .hqc-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .hqc-toc li { margin: 0.15rem 0; }
  .hqc-toc a { color: var(--accent); text-decoration: none; }

  .hqc-stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  .hqc-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .hqc-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .hqc-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .hqc-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .hqc-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .hqc-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .hqc-fig .hqc-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .hqc-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .hqc-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .hqc-key::before { color: var(--accent); } }
  .hqc-key p { margin: 0.3rem 0; }

  .hqc-paper {
    border: 1.5px dashed var(--accent);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .hqc-paper::before { content: "原文摘录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .hqc-paper p { margin: 0.3rem 0; }

  .hqc-formula {
    text-align: center;
    overflow-x: auto;
    padding: 0.7rem 0.5rem;
    margin: 0.8rem 0;
    font-family: 'Cambria Math', 'STIX Two Math', 'Latin Modern Math', 'Times New Roman', serif;
    font-size: 1.08rem;
  }
  .hqc-formula sub, .hqc-formula sup { font-size: 0.72em; line-height: 1; }

  .hqc-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .hqc-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .hqc-school p { margin: 0.3rem 0; }

  .hqc-tbl table { margin: 1rem 0; font-size: 0.88rem; }
  .hqc-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .hqc-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .hqc-tbl tr.hqc-hl td { background: color-mix(in srgb, var(--accent) 10%, transparent); font-weight: 600; }
  .hqc-tbl .hqc-num { white-space: nowrap; font-variant-numeric: tabular-nums; }
  .hqc-note { color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem; }
  .post-title { word-break: keep-all; }
  .post-body p { text-wrap: pretty; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="hqc-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Crossing the 12,000-Atom Barrier with Heterogeneous Quantum-Classical Supercomputing: Quantum Chemistry of Protein-Ligand Complexes</em>（Kenneth M. Merz, Jr. 等，SC ’26；中文译名《跨过 12,000 原子壁垒：异构量子-经典超算的蛋白-配体复合物<span style="white-space:nowrap">量子化学</span>》）。</p>
  <p>该论文<strong>入围</strong> 2026 年度 ACM Gordon Bell 奖（ACM 于 1987 年设立，被誉为“超算应用领域的诺贝尔奖”，每年仅一项主奖）——2026 年入围与颁奖在美国芝加哥 SC26 大会（11 月 15–20 日）公布；当届获奖成果为 FeMoco 量子化学模拟（Shang 等，SC ’26）。本文解读的是入围成果之一，请注意区分“入围”与“获奖”。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="hqc-toc">
  <ol>
    <li><a href="#hqc-intro">引子：从“算不动”到“摆进流水线”</a></li>
    <li><a href="#hqc-app">应用用途：为什么要算准蛋白-配体结合能</a></li>
    <li><a href="#hqc-challenge">计算挑战：12,000 原子为什么这么难</a></li>
    <li><a href="#hqc-method">技术方法：量子管强关联，经典管大矩阵</a></li>
    <li><a href="#hqc-exp">实验解读：239 小时量子机时换来了什么</a></li>
    <li><a href="#hqc-end">结语：第一次把量子摆进真实药物问题</a></li>
  </ol>
</div>

<div class="hqc-stats">
  <div class="hqc-stat"><b>12,635</b><span>最大体系原子数（31,795 轨道）</span></div>
  <div class="hqc-stat"><b>94</b><span>最大线路量子比特（156 比特处理器）</span></div>
  <div class="hqc-stat"><b>3.0×10⁹</b><span>测量结果（21,006 线路、239 小时）</span></div>
  <div class="hqc-stat"><b>210×</b><span>片段精度提升（0.10 mHa vs 21 mHa）</span></div>
  <div class="hqc-stat"><b>72.5%</b><span>TrimSQD 强扩展并行效率</span></div>
  <div class="hqc-stat"><b>&gt;40×</b><span>体系规模较前纪录（303 原子）</span></div>
</div>

<section id="hqc-intro">
<p>先从一个很现实的落差说起。药物研发里最花钱、最费时间的环节之一，是判断一个小分子配体能不能稳稳“卡”进蛋白质的口袋里——这一步叫蛋白-配体结合，算得准不准，直接决定先导化合物筛选是省下几个月还是白跑一轮。可要“算准”它，需要的是量子化学精度：结合能动辄只差几个 kcal/mol，靠经验打分函数或半经验近似，很容易把“能结合”和“不能结合”的排序搞反。</p>
<p>麻烦在于，精度最高的那批波函数方法（能把电子相关算对的那类），成本随体系规模组合爆炸，此前最强的异构量子-经典（HQC）嵌入计算也只到 303 个原子的 Trp-cage 迷你蛋白——而真实的蛋白-配体复合物动辄上万原子。这篇论文做的，就是把这道门槛推过去：<strong>12,635 个原子、31,795 个轨道</strong>，比此前最先进大 40 倍以上。</p>
<p>它没有单靠量子计算机硬扛，也没有退回经典近似。思路是“分工”：用量子嵌入把大体系切成一个个小片段，强关联的片段交给两台 156 量子比特的 IBM 量子处理器采样电子构型，再把采样出的构型子空间交给 Fugaku、Miyabi-G、ROQUO 三台超算做子空间对角化。结果是迄今资源最重的量子化学 HQC 计算，也是第一次把这种算法摆进真实的药物结合问题。</p>

<figure class="hqc-fig">
  <img src="/assets/protein-ligand-12k/fig1-overview.png" alt="原论文 Fig.1 两个蛋白-配体复合物与整体算法总览" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：本文研究的两个体系与整体算法总览。(A) 系统 I trypsin–benzamidine（静电主导）与系统 II T4 溶菌酶–n-丁基苯（色散主导）；(B) 算法流程：三个 Hartree–Fock 计算 → EWF 片段构建 → 各片段独立求解（FCI / TrimSQD / CCSD）→ 能量重构，红框为本文自动化的工作流部分；(C) 一个 EWF 片段的构成（中心原子 + 与之纠缠的环境轨道“浴”）；(D) 本文引入的低标度片段构建（空间局域轨道截断 + 局域 ERI）。<span class="hqc-src">图源：Merz et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>
</section>

<h2 id="hqc-app">一、应用用途：为什么要算准蛋白-配体结合能</h2>

<h3>1. 药物发现里的“精确制导”</h3>
<p>结构导向药物发现（SBDD）的基本逻辑是：先拿到靶点蛋白的三维结构，再在计算里把成千上万个候选小分子一个个“塞”进口袋，按结合能排序，挑出最有希望的上实验台。实验筛选又贵又慢，所以算得准一点，就能少筛几个、少花几个月——这正是论文开头点出的意义：把量子化学精度带进这条流水线，能压低药物研发的时间与成本。</p>
<p>但这里有个硬指标，叫化学精度：算出的能量差要和实验对得上，误差压到 1 kcal/mol 量级。为什么这么苛刻？室温热能 kT 约 0.6 kcal/mol，而反应速率、结合常数对能量差是指数敏感的——差几个 kcal/mol，排序就可能整个翻掉。蛋白-配体结合能恰好就是这种“能量差”：E<sub>binding</sub> = E<sub>bound</sub> − E<sub>unbound</sub> − E<sub>ligand</sub>，是三个大数相减，任何一项的系统误差都会被放大。</p>

<h3>2. 为什么非要量子化学精度</h3>
<p>结合这件事由三类物理共同决定：<strong>色散</strong>（范德华吸引，疏水口袋靠它把配体“抱”住）、<strong>静电</strong>（带电残基与极性配体的吸引/排斥），以及<strong>电荷转移</strong>（配体与蛋白之间电子的部分迁移）。其中色散本质上是电子瞬时涨落的相关效应——单靠“把每个电子独立看待”的平均场近似（比如普通 DFT 用的半经验泛函）抓不准，这正是普通 DFT 在疏水结合上会给出假阳、假阴的原因。</p>
<p>论文特意挑了<strong>两个性格相反的体系</strong>来考这套方法：trypsin–benzamidine（带电配体卡进亲水口袋，静电主导）和 T4 溶菌酶–n-丁基苯（非极性配体卡进疏水腔，色散主导）。能同时把这两种结合机制都算对，才算得上“可移植”。</p>

<h3>3. 目标场景：从先导筛选到结合自由能</h3>
<p>论文的直接产出是结合能，并把它当作更大目标的第一步：先导化合物筛选里的相对排序、结合自由能的量子化学修正，以及共价药物、催化反应过渡态等同样“又大又强关联”的问题。作者在结尾把清单开得很清楚——共价药物的结合、催化反应及其过渡态、量子液体与固体的相图——这些都会给量子计算一个“不只在基础研究里打转”的用武之地。</p>

<h2 id="hqc-challenge">二、计算挑战：12,000 原子为什么这么难</h2>

<p>动手之前，先把三件事摊开：<strong>要算什么、现在有什么方法、它们各自卡在哪。</strong></p>

<h3>1. 要算什么：一个“算不动”的全体系</h3>
<p>严格说，我们要解的是整个复合物（上万原子、三万多轨道）的薛定谔方程，把基态能量和波函数算出来。但这根本不现实：精确求解（全组态相互作用 FCI）要求把所有电子构型叠加起来，构型数随轨道数呈组合爆炸式增长——即便只处理其中几十个电子的活性空间，构型数也能冲到 10²⁰ 量级（论文 Table VIII 里一个 66e、45o 的片段，FCI 维度约 8.27×10²⁰）。所以论文的结论很直白：波函数方法对蛋白尺度体系资源开销太大，必须靠嵌入把大体系切小。</p>
<div class="hqc-school">
<p><strong>量子嵌入与“分片”。</strong>把一个大分子切成许多小“片段”，每个片段单独做高精度量子化学计算，再把结果拼回整体性质——这就是量子嵌入（quantum embedding）的思想。它的物理依据是纠缠的局域性：在生物分子里，一个原子主要只和它周围的原子“量子纠缠”，远处的环境可以用简单得多的方式近似。本文用的 EWF（嵌入波函数）方法里，每个片段 = 一个中心原子 + 周围跟它纠缠的一小撮电子和轨道（叫“浴”，bath）；浴的规模由参数 η 控制，η 越小片段越大、越接近整体，η→0 时退化成全体系。片段之间近似独立，天然可以并行。</p>
</div>
<div class="hqc-school">
<p><strong>活性空间与基组。</strong>“活性空间”指真正参与化学反应、需要精确处理的那部分电子与轨道（比如过渡金属的 d 电子），其余电子被“冻结”当作背景；“基组”则是描述每个轨道形状的一组数学函数——基组越大越精确、也越贵。本文里最便宜的最小基组叫 STO-3G，片段活性空间最大到（66e, 45o），即 66 个电子摆进 45 个空间轨道；“混合基组”则是在配体及其附近残基上用更精细的 3-21G、其余地方用 STO-3G，用有限的额外成本换取结合区域更准。</p>
</div>

<h3>2. 现在有什么方法，各自局限</h3>
<p>把主流武器清点一遍：</p>
<ul>
  <li><strong>DFT</strong>：便宜、能算大体系，但交换关联泛函是半经验近似，在色散、强关联片段上会给出假阳、假阴，不足以支撑药物筛选的定量判断。</li>
  <li><strong>打分函数 / 分子力学（QM/MM 里的 MM）</strong>：更快，但纯经验参数，可靠性成问题，尤其在电荷转移与色散主导的结合上。</li>
  <li><strong>波函数方法（DMRG、SCI、CCSD 等）</strong>：精度系统可改进，但成本高。DMRG 迄今最大算到 (89e, 102o)，比本文的迷你蛋白还小一个数量级；SCI 最大 TrimCI 是 (114e, 73o)。</li>
  <li><strong>已有 HQC（量子-经典混合）</strong>：单独算分子最大到 (54e, 36o)（28 原子 [4Fe-4S]）和 (46e, 50o)；放进嵌入里，此前最高是 303 原子的 Trp-cage（EWF-ExtSQD），其最大片段能量距 DMRG 参考值约 21 mHa——离 CCSD/DMRG 还有距离。</li>
</ul>
<p>于是现状是一个“三难”：<strong>算得动的不够准（DFT/打分函数）、算得准的不够大（波函数方法）、量子-经典混合还不够准（ExtSQD 21 mHa）</strong>。这篇论文要同时破掉后两个：把 HQC 嵌入推到 12,000 原子，再把片段精度从 21 mHa 压到 0.1 mHa。</p>
<div class="hqc-key"><p>一句话：难点不在“大”，而在“又大又强关联”——真实蛋白里总有几个片段（金属中心、配体接触面）是强关联的，必须上高精度方法，而高精度方法恰好又算不大。</p></div>

<h2 id="hqc-method">三、技术方法：量子管强关联，经典管大矩阵</h2>

<p>整条流水线可以看成五步接力，图 1(b) 和 Fig. 2 画得很清楚。</p>

<h3>1. 切片段：把 O(M³) 压成 O(1) 的 EWF</h3>
<p>第一步是经典 Hartree–Fock 得到全体系的分子轨道，然后做 EWF 片段构建。传统 EWF 在这里有个坑：构建每个片段的“浴”要算全体系的电子排斥积分（ERI）并做 MP2 微扰，内存、运行时间、I/O 都是 O(M³)——在三万轨道的尺度上直接算不动。论文用两个创新把它压到<strong>每个片段 O(1)、且片段之间尴尬并行</strong>：</p>
<ul>
  <li><strong>空间局域轨道截断</strong>：MP2 只考虑以片段中心原子为球心、半径 7 Å 内的局域轨道（在 Trp-cage 上对 3/5/7/10 Å 做过基准验证）。</li>
  <li><strong>局域 ERI 构建</strong>：电子排斥积分只在 7 Å + 3 Å 缓冲区的局域轨道上构建，砍掉全体系四中心积分的转换。</li>
</ul>
<p>浴的精度由阈值 η 控制：蛋白和配体区域 η=10⁻⁵，周围的水分子 η=10⁻⁷（细化计算里结合区还用到 η=10⁻⁸）。</p>

<h3>2. 采样：QPU 负责“选构型”</h3>
<p>每个片段被映射成一条参数化的量子线路（ansatz），在 IBM 的 156 量子比特 Heron r2 处理器上执行、测量，得到一批电子构型 {x<sub>k</sub>}——这一步的意义是让量子处理器<strong>提出哪些构型值得留下</strong>。最大的一条线路用到 <strong>94 量子比特</strong>；21,006 条线路总计跑了 239 小时、收集 3.0×10⁹ 次测量。片段按轨道数分档、按档分配采样量（小片段每条跑 10 万次测量，大片段跑到 50 万次），并用校准数据挑低错误率的量子比特与耦合器布局。</p>
<div class="hqc-key"><p>量子在这里不是“答案”，而是“筛子”：它采样出一批重要构型作为候选，真正的能量求解交给经典侧的子空间对角化。这也是为什么它能在今天的噪声量子硬件上跑——它只要求采样分布别偏得太离谱，不要求每个门都完美。</p></div>

<h3>3. 求解：TrimSQD 在超算上对角化</h3>
<p>拿到构型后，要在这些构型张成的子空间里对角化哈密顿量，得到片段波函数与能量。本文把这一步的算法从 ExtSQD 升级成 <strong>TrimSQD</strong>，核心创新是“两级对角化”：把构型和 MPI 进程分成多个子组，各自先对角化、按贡献保留 top k1% 构型，再跨所有子组合并做一次全局对角化、保留 top k2%。相比 ExtSQD 各子空间“各算各的、互不交流”，TrimSQD 在子组之间引入了交互，选出的构型组合质量更高。</p>
<p>这一步是整条流水线最吃算力的环节，交给三台超算：CPU 风格的 <strong>Fugaku</strong>（A64FX，基线/细化计算，用到 152,064 节点的 95.7%）、GPU 风格的 <strong>Miyabi-G</strong>（GH200，可移植性计算）和 <strong>ROQUO</strong>（GB200，时间到解计算）。对角化内核是自研的 <strong>SBD-G</strong>（Selected-Basis Diagonalization，GPU 加速、分布式内存），矩阵-向量乘用数据并行原语重写、消灭了构型生成与缓存——这是它能跨 GPU 节点扩展的关键。</p>
<div class="hqc-formula">E<sub>binding</sub> = E<sub>bound</sub> − E<sub>unbound</sub> − E<sub>ligand</sub></div>

<h3>4. 组装与自动化：端到端</h3>
<p>最后一步“能量重构”把各片段的一体密度矩阵和双体累积量按局域量并行拼回总能量，再按上式算出结合能。整套流程用 Prefect 编排成一个<strong>端到端自动化工作流</strong>：常驻控制器协调 HPC 调度器与 IBM Quantum Runtime，以片段为粒度异步推进、动态路由（小片段 FCI、大片段 TrimSQD、超大片段 CCSD），失败任务可选择性重跑而不重算整条流水线——把“手工协调的一次性演示”升级成“可复现的生产能力”。</p>
<div class="hqc-key"><p>分工哲学一句话：量子处理器管“强关联片段该长什么样”（构型采样），经典超算管“把这些构型精确对角化”（大矩阵线性代数）。两边各干各擅长的事，再靠嵌入拼成整体。</p></div>

<figure class="hqc-fig">
  <img src="/assets/protein-ligand-12k/fig2-workflow.png" alt="原论文 Fig.2 ExtSQD 与 TrimSQD 工作流及核心创新" loading="lazy">
  <figcaption>图 2（原论文 Fig. 2）：ExtSQD（左）与 TrimSQD（中）的工作流，右侧淡黄高亮本文核心创新。两条流程都含：量子采样（浅蓝）→ 构型恢复循环 → 子空间扩展 → 对角化；TrimSQD 的中央创新是“两级对角化”（Two-Level Diagonalization）——子组内对角化 + 跨子组合并对角化，在原本互不相干的构型子组之间引入交互，得到更准的片段能量。<span class="hqc-src">图源：Merz et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="hqc-exp">四、实验解读：239 小时量子机时换来了什么</h2>

<h3>1. 成本结构：量子机时、节点时、核时</h3>
<p>先把账本摊开。量子侧：21,006 条线路、最多 94 量子比特、总计约 239 小时 QPU 时间、3.0×10⁹ 次测量——作者称之为“迄今资源最重的量子化学 HQC 计算”。经典侧：Fugaku 上基线计算 A、B 各烧掉 369,315 与 308,528 节点时，细化计算 E 高达 3,772,926 节点时；从 STO-3G 换到混合基组（B/D → E），结合能符号被“掰正”，代价是约 10 倍的节点时。</p>

<figure class="hqc-fig">
  <img src="/assets/protein-ligand-12k/fig3-timeline.png" alt="原论文 Fig.3 计算 F 的 GPU/QPU/CPU 资源使用时间线" loading="lazy">
  <figcaption>图 3（原论文 Fig. 3）：计算 F（T4 溶菌酶–n-丁基苯，混合基组）的 GPU / QPU / CPU 三类资源使用时间线。GPU 的 126 个节点全程接近满载（均值 122.1、96.9%）；QPU 由 ibm_c 与 ibm_k 各跑约 2,150 条线路、共约 50 小时收集 6.08×10⁸ 个样本；CPU 只做轻量活（192 核里平均只用 2.67 核）。整条流水线从片段生成到能量重构端到端 62.4 小时。<span class="hqc-src">图源：Merz et al., SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<p>图 3 是“时间到解”计算 F 的三条资源曲线，读起来很有信息量：GPU 那条线从头到尾贴着 126 节点的上限（96.9% 利用率），说明<strong>量子采样没有让经典侧空等</strong>——QPU 在跑的时候，GPU 在并行处理别的片段的子空间对角化，这正是异构调度的价值；QPU 那条线两段加起来约 50 小时；CPU 则只做了点碎片化、重构之类的轻活。整条流水线从第一个片段生成到最后一个能量重构，端到端 62.4 小时。</p>

<h3>2. 强扩展：72.5% 的并行效率</h3>

<figure class="hqc-fig">
  <img src="/assets/protein-ligand-12k/fig4-strong-scaling.png" alt="原论文 Fig.4 TrimSQD 的强扩展与时间分解" loading="lazy">
  <figcaption>图 4（原论文 Fig. 4）：TrimSQD 的强扩展（阈值 ε=5×10⁻⁶）。左/中：三个代表性片段（178、1098、3211）随节点数（16→256）增加求解时间下降、并行效率变化，64 节点处约 72.5%；右：atom 178 片段的时间分解，最终对角化是主导阶段。<span class="hqc-src">图源：Merz et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<p>图 4 的强扩展曲线说明了两件事。其一，在实用区间（64 节点，正是生产运行所用）并行效率约 <strong>72.5%</strong>，节点再多就逐渐偏离理想线性——对当前问题规模，中等节点数才是“效率 × 时间”的最优平衡点。其二，右图的时间分解里最终对角化阶段主导整体运行时间——所以作者才接着单独分析了对角化内核（矩阵-向量乘，原论文 Fig. 5）的扩展性，并把它定位为整条流水线的吞吐瓶颈。</p>

<h3>3. 精度：210× 与 40× 的口径要说清楚</h3>
<p>标题里两个数字要分开看口径。<strong>“大 40 倍以上”是体系规模</strong>：本文最大 12,635 原子 vs 此前 HQC 嵌入记录 303 原子（Trp-cage），12,635/303 ≈ 41.7。<strong>“最高 210×”是片段精度</strong>：此前 Trp-cage 的最大片段（34e, 33o）HQC 能量距 DMRG 参考值 21 mHa，而本文 trypsin 的最大片段（66e, 45o）只有 0.10 mHa——21/0.10 = 210 倍，且这个 0.1 mHa 已经和 CCSD 一个量级。也就是说：<strong>体系大了 40 倍的同时，最难的片段还准了 210 倍。</strong></p>
<p>图 6 把 TrimSQD 相对 ExtSQD 的进步画得很直观：在 trypsin 的 403 个非水大片段（Mc ≥ 27）上，TrimSQD 几乎全面更低（能量越低越准），且片段越大优势越明显。Table XII 的三个代表片段也印证了这一点：fragment 3211（66e, 45o）上，ExtSQD 距 DMRG 0.604 mHa，TrimSQD 压到 0.098 mHa，代价是 11 分钟 vs 39 分钟——更快还更准。</p>

<figure class="hqc-fig">
  <img src="/assets/protein-ligand-12k/fig6-accuracy.png" alt="原论文 Fig.6 TrimSQD 相对 ExtSQD 的精度提升" loading="lazy">
  <figcaption>图 6（原论文 Fig. 6）：TrimSQD 相对 ExtSQD 的精度提升。纵轴 E(TrimSQD)−E(ExtSQD) 为负表示 TrimSQD 能量更低、更准；在 trypsin 的 403 个非水大片段（Mc ≥ 27）上几乎全面为负，且片段越大（FCI 空间维度越大）优势越明显。<span class="hqc-src">图源：Merz et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span></figcaption>
</figure>

<h3>4. 两个体系，两种结论</h3>
<div class="hqc-tbl">
<table>
  <thead>
    <tr><th>体系（主导机制）</th><th>基组 / 处理</th><th>结合能 CCSD</th><th>结合能 TrimSQD</th></tr>
  </thead>
  <tbody>
    <tr><td>trypsin–benzamidine（静电）</td><td>STO-3G</td><td class="hqc-num">28.46 kcal/mol</td><td class="hqc-num">35.89 kcal/mol</td></tr>
    <tr><td>trypsin–benzamidine（静电）</td><td>STO-3G + 静电修正</td><td class="hqc-num">−130.59</td><td class="hqc-num">−131.32</td></tr>
    <tr><td>T4 溶菌酶–n-丁基苯（色散）</td><td>STO-3G</td><td class="hqc-num">10.45</td><td class="hqc-num">9.30</td></tr>
    <tr class="hqc-hl"><td>T4 溶菌酶–n-丁基苯（色散）</td><td>混合基组</td><td class="hqc-num">−17.31</td><td class="hqc-num">−21.07</td></tr>
  </tbody>
</table>
<p class="hqc-note">数据整理自原论文 Table IX，单位 kcal/mol。E<sub>binding</sub> = E<sub>bound</sub> − E<sub>unbound</sub> − E<sub>ligand</sub>；“静电修正”是对 trypsin 带电配体在结合/未结合态间的长程电荷涨落做的一项修正，“混合基组”指配体及其 3 Å 内残基用 3-21G、其余用 STO-3G。</p>
</div>

<p>这张表藏着这篇论文最诚实的一个结论。在最小基组 STO-3G 下，即便片段能量已经算到 CCSD 精度，两个体系的结合能仍是<strong>正的</strong>——而一个能自发结合的体系，结合能本该是负的（束缚态）。问题不在求解器，而在最小基组本身不够用：要么给 trypsin 加上静电修正（把配体电荷涨落按 1/r 长程项扣掉），要么像 T4 溶菌酶那样换混合基组，符号才被“掰”回负值。换句话说：<strong>HQC 求解器把片段能量算对了，但基组不完备是另一道独立的坎</strong>——这正是作者没吹、反而摊开讲的部分。</p>

<figure class="hqc-fig">
  <img src="/assets/protein-ligand-12k/fig7-tradeoff.png" alt="原论文 Fig.7 三个片段的精度-时间权衡" loading="lazy">
  <figcaption>图 7（原论文 Fig. 7）：三个代表片段的精度-时间权衡（128 个 GPU 节点）。纵轴是相对 DMRG 参考的能量差（越低越准），横轴墙钟时间；TrimSQD 以远短于 SCI/DMRG 的时间逼近 CCSD 精度，ExtSQD 在同时间下误差更大。<span class="hqc-src">图源：Merz et al., SC ’26, © IEEE（原论文 Fig. 7），中文说明由本文整理。</span></figcaption>
</figure>

<h3>5. 边界与保留意见（作者自己交代的）</h3>
<div class="hqc-paper"><p>“我们不把这里的结果当作量子优势的声明，而是视为两个信号：(i) HQC 方法正在变得更准更快，(ii) 计算实现的进步还能进一步提升经典方法的性能。”——译自原论文 Sec. VI-F，中文由本文整理。</p></div>
<ul>
  <li>0.1 mHa 是“与 DMRG 参考值的偏差”，针对的是最大片段，不是全体系的误差界。</li>
  <li>最小基组 STO-3G 下结合能符号不对；混合基组与静电修正只是初步对策，长程电荷涨落的系统处理“留待未来工作”。</li>
  <li>混合基组的结合能仍是初步结果，尚未与实验结合自由能做严格对照。</li>
  <li>早期容错 QPU 预计只有 200–2,000 个逻辑量子比特、能算 100–1,000 个轨道——作者据此判断，量子处理器的长期定位仍是在嵌入里当“片段求解器”，而不是替代经典超算。</li>
</ul>

<section id="hqc-end">
<h2>结语：第一次把量子摆进真实药物问题</h2>
<p>这篇论文的意义，不在于“量子赢了经典”——它自己都反复强调这不是量子优势声明，而是一条<strong>异构流水线</strong>的工程成立性证明。真正的第一次，是把量子处理器摆进了上万原子的真实蛋白-配体体系里：它不再算 [4Fe-4S] 这种 28 原子的基准簇，而是真的在替一个药物问题做片段构型采样，并且和 CCSD/DMRG 对得上账。</p>
<p>它也把两条边界交代得同样清楚：一端是“大”——12,635 原子、3 万多轨道，靠 O(1) 的嵌入与尴尬并行才够得着；另一端是“准”——0.1 mHa 的片段精度，靠 TrimSQD 的两级对角化与 SBD-G 的 GPU 扩展才压得下来。两端之间，是 239 小时量子机时与数百万节点时的真实账单。</p>
<p>回看它入围 Gordon Bell 奖这件事，分量不在“新纪录”本身，而在它示范了一种可能长期成立的格局：容错量子计算机还没到，但“量子提构型、经典算大矩阵”的混合范式，已经能进入真实药物发现的流水线。剩下要补的——基组完备性、长程静电、与实验结合自由能的对照——正是下一篇的路线图。</p>
</section>
