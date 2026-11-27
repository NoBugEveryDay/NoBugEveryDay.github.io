---
title: "2026 Gordon Bell 入围解读：E 级超算“逐星”模拟银河系"
date: 2026-11-27T13:00
slug: exascale-star-by-star-galaxy
categories: [论文研读]
tags: [高性能计算, 超算, 银河系模拟, 天体物理, 数值模拟, Gordon Bell]
description: "人类第一次在 E 级超算上把银河系级别的星系逐颗恒星地模拟出来：代码 PHEASANT 用最多 5.4 万亿粒子（论文称约为现有最先进模拟的 10,000 倍）实现“逐星”分辨率，在 Aurora 上用 60,236 个 GPU 每秒处理 1440 亿粒子、引力核 FP32 峰值达 976 PFLOP/s。本文从应用用途、计算挑战、技术方法、实验解读四个部分拆解这篇 2026 年 Gordon Bell 奖入围论文。"
---

人类第一次在 E 级超算上把银河系级别的星系逐颗恒星地模拟出来：代码 PHEASANT 用最多 5.4 万亿粒子（论文称约为现有最先进模拟的 10,000 倍）实现“逐星”分辨率，在 Aurora 上用 60,236 个 GPU 每秒处理 1440 亿粒子、引力核 FP32 峰值达 976 PFLOP/s。本文从应用用途、计算挑战、技术方法、实验解读四个部分拆解这篇 2026 年 Gordon Bell 奖入围论文。

<!-- more -->

<style>
  .post-body .sbs-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sbs-tbl { overflow-x: auto; }

  .sbs-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sbs-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sbs-notice::before { color: #d9a545; } }
  .sbs-notice p { margin: 0.35rem 0; }

  .sbs-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sbs-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sbs-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sbs-toc li { margin: 0.15rem 0; }
  .sbs-toc a { color: var(--accent); text-decoration: none; }

  .sbs-stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  .sbs-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sbs-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sbs-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .sbs-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sbs-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sbs-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sbs-fig .sbs-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sbs-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sbs-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sbs-key::before { color: var(--accent); } }
  .sbs-key p { margin: 0.3rem 0; }

  .sbs-paper {
    border: 1.5px dashed var(--accent);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sbs-paper::before { content: "原文摘录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sbs-paper p { margin: 0.3rem 0; }

  .sbs-formula {
    text-align: center;
    overflow-x: auto;
    padding: 0.7rem 0.5rem;
    margin: 0.8rem 0;
    font-family: 'Cambria Math', 'STIX Two Math', 'Latin Modern Math', 'Times New Roman', serif;
    font-size: 1.08rem;
  }
  .sbs-formula sub, .sbs-formula sup { font-size: 0.72em; line-height: 1; }

  .sbs-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sbs-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sbs-school p { margin: 0.3rem 0; }

  .sbs-tbl table { margin: 1rem 0; font-size: 0.88rem; }
  .sbs-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sbs-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .sbs-tbl tr.sbs-hl td { background: color-mix(in srgb, var(--accent) 10%, transparent); font-weight: 600; }
  .sbs-tbl .sbs-num { white-space: nowrap; font-variant-numeric: tabular-nums; }
  .sbs-note { color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem; }
  .post-title { word-break: keep-all; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="sbs-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy</em>（Keiya Hirashima 等，SC ’26；中文可译《架构无关的 E 级超算“逐星”模拟银河系》）。作者来自 RIKEN、东京大学、神户大学、Preferred Networks、NVIDIA 等国际团队。</p>
  <p>该论文<strong>入围</strong> 2026 年度 ACM Gordon Bell 奖——ACM 颁发、被誉为“超算应用领域的诺贝尔奖”、每年仅一项主奖。2026 年的入围与颁奖在美国芝加哥 SC26 大会（2026 年 11 月 15–20 日）公布；当届主奖由 FeMoco 量子化学模拟论文摘得，本文为入围成果之一——请注意区分“入围”与“获奖”。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sbs-toc">
  <ol>
    <li><a href="#sbs-intro">引子：我们在银河系里，却从没见过它的全貌</a></li>
    <li><a href="#sbs-app">应用用途：为什么天文学家需要“逐星”</a></li>
    <li><a href="#sbs-challenge">计算挑战：为什么“逐星”至今没人做成</a></li>
    <li><a href="#sbs-method">技术方法：PHEASANT 的架构无关与 AI 加速</a></li>
    <li><a href="#sbs-exp">实验解读：1440 亿粒子每秒意味着什么</a></li>
    <li><a href="#sbs-end">结语：把银河系从照片变成电影</a></li>
  </ol>
</div>

<div class="sbs-stats">
  <div class="sbs-stat"><b>5.4×10¹²</b><span>最大规模粒子数（≈10,000× 现有最先进）</span></div>
  <div class="sbs-stat"><b>1440 亿/s</b><span>Aurora 全机吞吐（≈3× 最先进）</span></div>
  <div class="sbs-stat"><b>976 PFLOP/s</b><span>引力核 FP32（60,236 GPU）</span></div>
  <div class="sbs-stat"><b>0.22 M⊙</b><span>质量分辨率，实现“逐星”</span></div>
  <div class="sbs-stat"><b>1/76</b><span>AI 代理模型压缩的时间步</span></div>
  <div class="sbs-stat"><b>19 天</b><span>10¹¹ 粒子、100× 分辨率全程</span></div>
</div>

<section id="sbs-intro">
<p>我们住在银河系里，却从没见过它的全貌。太阳系深埋在银盘内部，我们只能“从盘里往外看”——地球上的望远镜永远只能拍到银河系的侧面剪影；而宇宙已经 138 亿岁，银河系自转一圈却要 2 亿年，我们能观测到的，只是它漫长演化史里的一个“瞬间快照”。</p>
<p>更要命的是，银河系不是一个静态旋转的盘子。旋臂在 1 亿年的时间尺度上不断重组，恒星形成、超新星爆发、暗物质晕的引力拉扯彼此耦合——想真正理解它怎么长成今天这副样子，光靠观测不够，还得“重演”它的演化，也就是做数值模拟。论文 Fig. 1 把这种“多尺度”摆得很直白：从 200 万光年尺度的暗物质晕，一路放大到 4 光年尺度的恒星形成区、20 光年尺度的超新星遗迹，横跨约 6 个数量级。</p>
<p>难点不在“要不要模拟”，而在“分辨率不够”。过去银河系模拟的粒子质量动辄比太阳质量粗上千倍，一颗“星”其实是几十上百颗恒星揉成的一团模糊。2026 年 SC26 的这篇入围论文给出了迄今最接近“逐星”的答案：用 5.4 万亿粒子、在 E 级超算上跑出一个银河系，让每一颗恒星（包括太阳这样的普通恒星）都成为可分辨的个体。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig1-multiscale.png" alt="原论文 Fig.1 盘状星系多尺度结构总览" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：盘状星系的多尺度结构。从左上到右下依次是哈勃望远镜拍的类银河系星系 NGC 4414、JWST 拍的带旋臂与“超级气泡”的 NGC 628、船底座恒星形成区、仙后座 A 超新星遗迹，以及 WISE 拍的星际气体；图中 ×20/×10/×5/×30 标注了相邻尺度间的放大倍数。它要说明的是：理解银河系必须同时处理横跨约 6 个数量级的尺度，这正是计算上最棘手的部分。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>
</section>

<h2 id="sbs-app">一、应用用途：为什么天文学家需要“逐星”</h2>

<h3>1. 观测已经“逐星”了，模拟也得跟上</h3>
<p>过去十年，天文学的多波段、多模态观测把银河系的细节越拍越清楚：ALMA 在射电波段揭示冷气体与尘埃的分布，JWST 的光学/近红外观测给出恒星分布与光谱，而 Gaia 更是给数十亿颗恒星测出了六维数据（三维位置 + 三维速度）。这些数据足以让天文学家在“单颗恒星”的尺度上拼出银河系的结构与动力学。</p>
<p>问题来了：观测给的是“现在”这一帧，而结构是怎么演化来的，只能靠模拟回答。要跟 Gaia 逐颗恒星的数据直接对照，模拟的粒子就必须小到“一颗恒星”的量级——粒子质量得接近 0.3 个太阳质量（银河系恒星的平均质量）。这就是“逐星”（star-by-star）的含义。</p>

<h3>2. 给谁用、能回答什么</h3>
<p>这篇论文的模拟产物，直接服务的是银河系天文学界——研究银河系结构、旋臂动力学、暗物质晕形状、元素增丰（化学演化）的人，都能拿它跟 ALMA/Gaia/JWST 的实测做“逐点对照”。论文里点明了它能揭示的科学问题：像太阳这样的单颗恒星，如何通过恒星形成、超新星反馈、元素抛洒这些过程，共同塑造出整个银河系的结构。</p>
<p>顺带一提，这也是“我们自己的星系”第一次在 E 级超算上被如此细致地重建——银河系是唯一一个能观测到单颗恒星的星系，对它研究的精度上限，就由这类模拟的分辨率决定。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig11-snapshot.png" alt="原论文 Fig.11 PHEASANT 模拟快照" loading="lazy">
  <figcaption>图 2（原论文 Fig. 11）：一次 34 亿粒子 PHEASANT 运行的快照。左上为银盘侧视，可见超新星驱动的外流；右上把模拟的中央区域（下）与赫歇尔望远镜观测（上）并列对照；左下为银盘俯视，等值线标出老年恒星构成的旋臂；右下放大一条旋臂，一个个点就是一颗颗可分辨的恒星。左右两套色标分别是气体密度与温度。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 11），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sbs-challenge">二、计算挑战：为什么“逐星”至今没人做成</h2>

<p>要把银河系逐星地模拟出来，得先把三件事摊开：<strong>要算什么、现在有什么方法、它们各自卡在哪。</strong></p>

<h3>1. 要算什么：引力 + 流体，横跨 6 个数量级的尺度</h3>
<p>银河系在物理上分两类“东西”：恒星和暗物质可以当作质点（N 体），只参与引力；星际气体则是连续介质，用 SPH（光滑粒子流体动力学）离散成会变形的“软球”。两者通过引力、恒星形成、超新星反馈紧紧耦合在一起。</p>
<p>引力是长程力——每个粒子要和其它所有粒子算作用，天真的做法是 O(N²)，好在可以用 Barnes–Hut 八叉树压到 O(N log N)；流体是短程力，只跟核半径内约 100 个邻居算。真正的麻烦是“多尺度”：整条银河横跨 200 万光年，恒星形成区和超新星壳却只有 10 光年量级；时间尺度上，银盘自转一圈 2 亿年，而超新星壳的膨胀却发生在 100 年量级——两者相差约 6 个数量级。</p>

<div class="sbs-school">
<p><strong>N 体与 SPH：把银河系拆成粒子的两种用法。</strong>N 体方法把恒星、暗物质当成一个个只有质量、位置、速度的“质点”，用牛顿引力定律算它们之间的拉扯；SPH（光滑粒子流体动力学）则把气体离散成一堆“软球”粒子，每个球携带密度、温度、内能，通过一个“核函数”把周围邻居的物理量平滑地叠起来，近似流体的压强与流动。前者管引力，后者管气体，银河系模拟 = 两者叠加。</p>
</div>

<div class="sbs-school">
<p><strong>引力软化与时间步：多尺度为什么“贵”。</strong>两颗粒子靠得越近，引力越强、越容易发散（r→0 时 1/r² 炸掉），所以引力公式里要塞一个“软化参数” ε 把近距离的奇点抹平。而时间步长随密度和粒子质量变化——质量越小、密度越高，所需时间步越短。最细的运行里，膨胀中的超新星壳只需要约 30 年的时间步，而整盘演化要积分 10⁹ 年：如果所有粒子都用最小步长，计算量会爆炸。</p>
</div>

<h3>2. 现在的方法：卡在 10⁸ 粒子上</h3>
<p>主流银河系模拟代码都用“分级时间步”（hierarchical/individual timestep）——让每个粒子有自己的时间步，慢的走大步、快的走小步，看起来聪明，却在几千核以上就撞墙：每步只有一小撮粒子被推进，但树构建和 MPI 通信的开销一点没少。这个问题在 GPU 上更严重。于是现有最先进模拟普遍停在 10⁸ 粒子量级（论文 Fig. 2），而银河系尺度的模型里，气体与恒星的最高分辨率也只能到 400 个太阳质量，暗物质更粗到约 10⁴ 个太阳质量。</p>
<p>这个“粗细不均”还有物理代价：暗物质晕（约 10⁴ M⊙）与盘（400 M⊙）之间差了约 25 倍，会带来数值加热，把盘“烘”得不像真的。对比一下就知道差距：这篇论文最大运行的粒子质量是 0.22 个太阳质量——论文称暗物质分辨率比现有最先进好约 10,000 倍、气体好约 1,000 倍。</p>

<h3>3. 现有方法的局限，各在何处</h3>
<ul>
  <li><strong>分级时间步</strong>：省了计算、亏了并行——树构建与通信开销与粒子数无关地存在，扩展到几千核以上就退化，GPU 上更糟。</li>
  <li><strong>规模天花板</strong>：现有 N 体/SPH 生产级模拟普遍止步 10⁸ 粒子，离“逐星”（需要粒子质量 ≈0.3 M⊙、总数 ~10¹¹–10¹²）差三四个数量级。</li>
  <li><strong>参考系不匹配</strong>：2025 年 Gordon Bell 入围的 CRK-HACC 做到了 4 万亿粒子、46.6 亿粒子/s，但它模拟的是均匀的宇宙学结构形成——可以把物理模型简化、把短程力关在单个节点内、全局步只要约 600 步；银河系这种高度不均匀的质量分布用不了这套简化。</li>
  <li><strong>负载均衡</strong>：银河系质量向中心高度集中，最外层域的体积可以比最内层大 8 个数量级，最小域只占全空间 10⁻¹²——比宇宙学模拟难均衡得多。</li>
</ul>

<h2 id="sbs-method">三、技术方法：PHEASANT 的架构无关与 AI 加速</h2>

<p>代码 PHEASANT（基于 ASURA-FDPS-ML）的对策可以概括成一句话：<strong>把最贵的引力计算搬到 GPU 上、用“架构无关”的方式写一次跑遍所有 GPU，再派一个 AI 代理模型把小步长的时间步整个跳过。</strong></p>

<h3>1. 架构无关：一次写，处处跑</h3>
<p>“架构无关”是社区软件的生命线——用户可能把代码跑在开发者够不着的机器上。PHEASANT 的引力核同时写了 CUDA 和 SYCL 两个版本：SYCL 用 Intel oneAPI 编 Intel GPU、用 AdaptiveCPP 编 NVIDIA/AMD GPU。更进一步的招数是 PIKG（粒子-粒子相互作用核生成器）：用一种领域专用语言描述相互作用核，自动生成 AVX2、AVX-512、Arm SVE、CUDA 等多种后端的优化代码。树构建与遍历则留在 CPU 上——因为这部分最难自动生成，而它恰恰是“写一次、处处跑”里最容易拖后腿的一环。这样切分的理由是：N 体/SPH 的瓶颈永远是相互作用核，把这块自动生成、把树留在 CPU，就能在保可移植的同时拿到接近峰值的内核性能。</p>

<h3>2. GPU 引力核：把“喂不饱”的 GPU 喂饱</h3>
<p>引力计算是单步里的最大瓶颈。直接的做法（一个粒子组一个 kernel）会让交互列表太短，GPU 被宿主–设备数据传输和并行度不足卡死。PHEASANT 用了两招：<strong>multiple-walk</strong> 把多个粒子组和它们的交互列表打包、一次性送上 GPU；再用<strong>多路 CUDA Stream（或 SYCL 队列）非阻塞地并发处理</strong>多个粒子组——OpenMP 线程在 CPU 上走树、生成交互列表，攒够了就丢给队列，然后回头检查 GPU 算没算完：算完就取回力、没算完就继续走树。这套“非阻塞”实现把引力核效率从 42% 提到 62%（GH200 上，1.5 倍提速）。</p>
<p>数据精度也有讲究：所有粒子数据（位置、速度、质量）在内存里存双精度，发送到 GPU 时才转成单精度——引力核跑 FP32，换来吞吐，长期演化仍靠双精度兜底。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig5-gravity-kernel.png" alt="原论文 Fig.5 GPU 引力计算示意" loading="lazy">
  <figcaption>图 3（原论文 Fig. 5）：GPU 引力计算的“多路走树”示意。每个 GPU（tile/GCD）备好至多 20 条 stream（队列）；每条 OpenMP 线程走树、生成要发送的粒子列表，攒够一批就丢给 stream，随后回头检查这批的力算完没有——算完取回、没算完继续走树。它的作用是让 CPU 走树与 GPU 算力始终“流水线式”重叠，避免 GPU 空等。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span></figcaption>
</figure>

<div class="sbs-key"><p>一句话记住：multiple-walk 解决“喂给 GPU 的活太碎”，非阻塞 stream 解决“喂的速度跟不上”，双精度存储 + 单精度计算解决“既要精度又要吞吐”。</p></div>

<h3>3. 负载均衡与域分解：最不均的问题</h3>
<p>银河系质量向中心高度集中，域分解后最外层域的体积比最内层大 8 个数量级，最小的域只占整个空间 10⁻¹²。更麻烦的是，域尺寸已经小到跟超新星气泡相当——效应经常跨域，短程力的计算每一步都躲不开 MPI 通信。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig3-domains.png" alt="原论文 Fig.3 域分解示例与域体积分布" loading="lazy">
  <figcaption>图 4（原论文 Fig. 3）：域分解示例（左）与域体积的概率分布（右）。左图从大到小依次是 500/60/20/4 千光年等尺度的域，上下两行分别是银盘侧视与俯视；右图横轴是归一化体积，从 10⁻¹³ 到 10⁻¹，跨越约 12 个数量级。它说明负载均衡是银河系模拟的核心难题，与均匀的宇宙学模拟完全不同。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<h3>4. 通信：短程力也要“精确换邻居”</h3>
<p>长程引力需要把所有域的“局部必要树”（LET）在全机交换，FDPS 用一个沿三个空间维度组织的三阶段 Alltoall 完成；短程流体则用点对点（MPI_Isend/Irecv）通信。关键的选择在于邻居怎么定义：与其按“域 + 最大核半径”的边界区一次性换一大坨（在盘状星系里，边界粒子会比域内粒子还多几倍），不如按“每颗粒子核半径内的真实邻居”精确交换两次——虽然要换两次，但换的粒子少得多，总时间反而更短。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig6-neighbor-exchange.png" alt="原论文 Fig.6 短程力邻居交换示意" loading="lazy">
  <figcaption>图 5（原论文 Fig. 6）：短程力邻居交换的两种策略。左：按“域坐标 + 最大核半径”的边界区一次性交换，只换一次但邻居多；右：按每颗粒子核半径内的真实邻居交换，要换两次但换得少。白色是目标域粒子、浅蓝圆是核半径、黄色是邻居域送来的粒子。盘状星系里右方案更快——这是论文实测得出的选择。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span></figcaption>
</figure>

<h3>5. 时间积分：AI 代理模型把小步长整段跳过</h3>
<p>最细的时间步是超新星壳膨胀逼出来的——约 30 年，而银河系里大约每 100 年就爆一颗超新星，一个全局步（2500 年）里就有 25 颗。论文没有去硬扛这些小步长，而是训练了一个 <strong>3D U-Net 代理模型</strong>：一旦探测到超新星爆发，就把它周围 200×200×200 光年立方体里的气体数据发给专门的“池进程”，让模型直接预测 0.1 Myr 之后（激波已减速到与周围气体相当）的密度、速度、温度，再把体素数据采样回 SPH 粒子。这样一来，所需时间步直接压到原来的 <strong>1/76</strong>。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig7-timestep-ai.png" alt="原论文 Fig.7 时间步对比" loading="lazy">
  <figcaption>图 6（原论文 Fig. 7）：演化 2500 年所需时间步的对比。传统（非 AI 辅助）模拟按 CFL 因子 0.3、最细质量分辨率估计需要约 76 步；AI 辅助的基准模型一步就能走完整个 2500 年，约为 1/76。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 7），中文说明由本文整理。</span></figcaption>
</figure>

<div class="sbs-key"><p>代理模型的妙处在于“时间尺度错位”：预测的时间窗口（0.1 Myr）比全局步长（2500 年）还长，所以主积分可以“假装没看见”这颗超新星，只管往前推。模型用 TensorFlow 在 A100 上训一天，推理却跑在 CPU 上——因为模型太小，反而不值得动用 GPU。</p></div>

<h2 id="sbs-exp">四、实验解读：1440 亿粒子每秒意味着什么</h2>

<h3>1. 三台 E 级超算，一套代码，接近一致的吞吐</h3>
<p>论文最硬的一张成绩单是“架构无关”兑现成了可移植性：同一套 PHEASANT 代码在 Intel（Aurora）、AMD（Frontier）、NVIDIA（JUPITER）三种 GPU 上各自跑满大半台机器，都拿到了百亿量级的吞吐。</p>

<div class="sbs-tbl">
<table>
  <thead>
    <tr><th>系统</th><th>GPU 架构</th><th>规模（节点 / GPU）</th><th>最大粒子数</th><th>粒子/s</th><th>引力核 FP32</th></tr>
  </thead>
  <tbody>
    <tr><td>Aurora</td><td>Intel Max 1550</td><td>10,040 节点 / 60,236 GPU</td><td>4.8×10¹²</td><td class="sbs-num">1440 亿</td><td class="sbs-num">976 PFLOP/s</td></tr>
    <tr><td>Frontier</td><td>AMD MI250X</td><td>9,477 节点 / 37,908 GPU</td><td>5.4×10¹²</td><td class="sbs-num">1010 亿</td><td class="sbs-num">847 PFLOP/s</td></tr>
    <tr class="sbs-hl"><td>JUPITER</td><td>NVIDIA GH200 (H100)</td><td>5,184 节点 / 20,736 GPU</td><td>2.3×10¹²</td><td class="sbs-num">1350 亿</td><td class="sbs-num">778 PFLOP/s</td></tr>
  </tbody>
</table>
<p class="sbs-note">数据整理自原论文摘要与 §VII-B/C。粒子数为各系统最大规模弱扩展运行的粒子总数，粒子/s 与引力核 FP32 为对应全机规模（10,040 / 9,477 / 5,184 节点）的实测吞吐。JUPITER 的 GPU 数只有 Aurora 的约 1/3，吞吐却只少 6%，靠的是单卡更强的 H100 与 NVLink 直连。</p>
</div>

<p>1440 亿粒子/s 是个什么水平？论文拿它跟 2025 年 Gordon Bell 入围的 CRK-HACC 比：后者在 Frontier 上用 9k 节点、36k MI250X 做到 46.6 亿粒子/s，本文的 Aurora 数字约为其 <strong>3 倍</strong>——而且本文模拟的是更难均衡的银河系，不是均匀的宇宙学场。另一个纵向对比：团队去年在 Fugaku 全机（148,900 节点）上模拟 3×10¹¹ 粒子的银河系模型、做到 15 亿粒子/s，这次粒子数多了 10 倍以上、吞吐也提了近 10 倍。</p>

<h3>2. 弱扩展与强扩展：规模涨，吞吐跟得上吗</h3>
<p>弱扩展测的是“每进程固定负载、规模翻倍时总吞吐是否线性翻倍”。论文把三台机器分别推到全机的 94.5%（Aurora）、96.2%（Frontier）、88.1%（JUPITER），最大运行分别有 4.8×10¹²、5.4×10¹²、2.3×10¹² 粒子——5.4 万亿这个“逐星”记录是在 Frontier 上拿下的。</p>

<figure class="sbs-fig">
  <img src="/assets/star-by-star-galaxy/fig8-weak-scaling.png" alt="原论文 Fig.8 弱扩展关系" loading="lazy">
  <figcaption>图 7（原论文 Fig. 8）：弱扩展关系——每秒处理的粒子数随 MPI 进程数增长（Aurora 蓝、Frontier 橙、JUPITER 绿）。虚线分别对应树码的 ∝N 与 ∝N/log N 理想关系；下方面板是相对两者的效率。三台机器都能在数万到十几万进程上保持接近理想的增长。<span class="sbs-src">图源：Hirashima et al., SC ’26, © IEEE（原论文 Fig. 8），中文说明由本文整理。</span></figcaption>
</figure>

<p>强扩展测的是“总负载固定、进程翻倍时单步墙钟时间降多少”（图 9）：在 JUPITER 上用约 8000 个 MPI 进程跑 10¹¹ 粒子，单步墙钟时间能压到 4 秒。逐阶段账单（图 10）进一步交代了钱花在哪：引力计算（含树构建、LET 交换、走树）是计算与通信双重最重的一头，但扩展性很好；流体计算扩展性差一些——瓶颈是负载不均和 MPI 等待，因为气体分布极不均匀，不可能找到一个同时平衡引力与流体的域划分；不过即便进程数超过 10 万，流体墙钟时间仍然足够短，不拖后腿。</p>

<h3>3. 时间到解：19 天跑完一个“百年分辨率”的银河系</h3>
<p>论文算了一笔“实用账”：以 10¹¹ 粒子（暗物质每粒 10 个太阳质量、恒星逐星）为例，单步 4 秒、步长 2500 年、总共要积分 10⁹ 年，于是 4 秒 × (10⁹/2500) ≈ 1.6×10⁶ 秒——一个分辨率比现有最先进高 100 倍的完整银河系模拟，<strong>约 19 天</strong>就能跑完。这对“逐星”从演示走向常规科研，是个决定性的数字。</p>

<h3>4. 边界与保留意见（作者自己交代的）</h3>
<p>作者没有把话说满，明确列出了还缺的物理与工程项：</p>
<ul>
  <li>流体（SPH）计算仍在 CPU 上跑、且扩展性弱于引力，瓶颈是负载不均与通信等待；未来可借助 PIKG 生成的 GPU 核切换到 GPU。</li>
  <li>代理模型已显著加速，但论文也提醒，更真实的未来模拟还要加入分子与尘埃形成、黑洞吸积、辐射、磁场等物理——目前的“多物理”还不是“全物理”。</li>
  <li>PIKG 的 SYCL 版本尚未完成，引力核的 SYCL 目前是手写的；跨架构的自动生成仍属“近期目标”。</li>
  <li>单卡效率数字上，AMD 的打包 FP32 与双发射让“理论峰值”不好定义，论文给出的约 40% 到 80–90% 是一个区间而非单点。</li>
</ul>

<section id="sbs-end">
<h2>结语：把银河系从照片变成电影</h2>
<p>回到开头那个“没见过的全貌”：观测给了我们一张分辨率极高、却只有一帧的照片；这篇论文做的事，是让这张照片动起来——用 5.4 万亿粒子把银河系逐星地“回放”一遍，还能快进到未来。</p>
<p>它当然是入围而非获奖，也离“把银河系完全还原”还有很远——磁场、辐射、黑洞、尘埃都还在待办清单上。但“架构无关”这条路线真正的分量在于：它证明逐星模拟不再被某一种超算架构绑架，Intel、AMD、NVIDIA 上都能跑，19 天出一个百年分辨率的银河系。当模拟从“能不能做”变成“今天就能做”，天文学界拿 Gaia 逐星数据去验算银河系历史的日子，也就不远了。</p>
</section>
