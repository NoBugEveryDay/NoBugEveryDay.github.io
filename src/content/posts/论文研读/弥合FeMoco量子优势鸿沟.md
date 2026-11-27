---
title: "2026 Gordon Bell 奖解读：超算弥合 FeMoco“量子优势”鸿沟"
date: 2026-11-27
slug: closing-femoco-quantum-gap
categories: [论文研读]
tags: [量子化学, 神经网络量子态, 高性能计算, 超算, 固氮酶, Gordon Bell]
description: "固氮酶 FeMo 辅因子的 CAS(113e,76o) 活性空间近十年都是量子计算“杀手级应用”的代名词；2026 年 Gordon Bell 奖获奖论文用两台国产 E 级超算在 1.75 小时内给出实测解，弥合了这道“量子优势”鸿沟。本文从应用用途、计算挑战、技术方法、实验解读四部分拆解。"
---

固氮酶 FeMo 辅因子的 CAS(113e,76o) 活性空间近十年都是量子计算“杀手级应用”的代名词；2026 年 Gordon Bell 奖获奖论文用两台国产 E 级超算在 1.75 小时内给出实测解，弥合了这道“量子优势”鸿沟。本文从应用用途、计算挑战、技术方法、实验解读四个部分拆解这篇论文。

<!-- more -->

<style>
  .post-body .fmc-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .fmc-tbl { overflow-x: auto; }

  .fmc-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .fmc-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .fmc-notice::before { color: #d9a545; } }
  .fmc-notice p { margin: 0.35rem 0; }

  .fmc-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .fmc-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .fmc-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .fmc-toc li { margin: 0.15rem 0; }
  .fmc-toc a { color: var(--accent); text-decoration: none; }

  .fmc-stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  .fmc-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .fmc-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .fmc-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }

  .fmc-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .fmc-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .fmc-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .fmc-fig .fmc-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .fmc-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .fmc-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .fmc-key::before { color: var(--accent); } }
  .fmc-key p { margin: 0.3rem 0; }

  .fmc-paper {
    border: 1.5px dashed var(--accent);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .fmc-paper::before { content: "原文摘录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .fmc-paper p { margin: 0.3rem 0; }

  .fmc-formula {
    text-align: center;
    overflow-x: auto;
    padding: 0.7rem 0.5rem;
    margin: 0.8rem 0;
    font-family: 'Cambria Math', 'STIX Two Math', 'Latin Modern Math', 'Times New Roman', serif;
    font-size: 1.08rem;
  }
  .fmc-formula sub, .fmc-formula sup { font-size: 0.72em; line-height: 1; }

  .fmc-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .fmc-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .fmc-school p { margin: 0.3rem 0; }

  .fmc-tbl table { margin: 1rem 0; font-size: 0.88rem; }
  .fmc-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .fmc-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .fmc-tbl tr.fmc-hl td { background: color-mix(in srgb, var(--accent) 10%, transparent); font-weight: 600; }
  .fmc-tbl .fmc-num { white-space: nowrap; font-variant-numeric: tabular-nums; }
  .fmc-note { color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem; }
  .post-title { word-break: keep-all; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="fmc-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Closing the FeMo-Cofactor “Quantum-Advantage” Gap with Exascale Supercomputers</em>（Honghui Shang 等，SC ’26；官方中文译名《利用E级超级计算机弥合铁钼辅基计算中的“量子优势”鸿沟》）。</p>
  <p>该论文荣获 <strong>2026 年度 ACM Gordon Bell 奖</strong>（被誉为“超算应用领域的诺贝尔奖”，ACM 于 1987 年设立，每年仅一项主奖）——当地时间 2026 年 11 月 19 日于美国芝加哥 SC26 大会颁发；团队此前曾于 2021、2024 年入围，此次为中国科大商红慧教授、杨金龙院士团队联合中山大学卢宇彤教授团队等 10 名成员摘得。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="fmc-toc">
  <ol>
    <li><a href="#fmc-intro">引子：同一个分子，两条路线</a></li>
    <li><a href="#fmc-app">应用用途：从化肥到量子基准，再到真实的催化问题</a></li>
    <li><a href="#fmc-challenge">计算挑战：为什么 FeMoco 这么难算</a></li>
    <li><a href="#fmc-method">技术方法：变分 + 投影，两台超算各取所长</a></li>
    <li><a href="#fmc-exp">实验解读：1.75 小时与 0.93 mHa 意味着什么</a></li>
    <li><a href="#fmc-end">结语：鸿沟的两岸都在奔跑</a></li>
  </ol>
</div>

<div class="fmc-stats">
  <div class="fmc-stat"><b>3.6×10³⁵</b><span>活性空间 Slater 行列式数</span></div>
  <div class="fmc-stat"><b>1.75 h</b><span>1,280 节点端到端实测</span></div>
  <div class="fmc-stat"><b>0.93 mHa</b><span>距共识中心 ≈0.6 kcal/mol</span></div>
  <div class="fmc-stat"><b>1.456 EFLOP/s</b><span>FP64 峰值占比 58.9%</span></div>
</div>

<section id="fmc-intro">
<p>把空气中的氮气变成氨，是地球上最要紧的化学反应之一。工业上用 Haber–Bosch 法在约 400 °C、约 200 atm 的高温高压下硬“焊”开氮气分子那根三键——没有这项转化，人体内约一半的蛋白质都无法合成，而它的代价是烧掉全球一次能源的 1–2%、排出约占全球总排放 1% 的 CO₂。而某些土壤细菌用固氮酶里的一个叫 <strong>FeMo 辅因子（FeMoco，Fe₇MoS₉C）</strong> 的催化位点，在常温常压下就把同一件事办成了：N₂ + 8H⁺ + 8e⁻ + 16ATP → 2NH₃ + H₂ + 16ADP + 16Pᵢ。</p>
<p>问题不在分子大，而在电子结构“刁钻”——描述它的标准基准 <strong>CAS(113e, 76o)</strong> 活性空间（113 个电子、76 个空间轨道）在物理 S<sub>z</sub> = 3/2 扇区里有约 3.6×10³⁵ 个 Slater 行列式，比精确求解的世界纪录大二十三个数量级，连日常的 DFT 都不可靠。为什么难到这种程度、现有方法各自卡在哪里，下一节<a href="#fmc-challenge">「计算挑战」</a>会拆开讲。</p>
<p>于是 2017 年 Reiher 等人把 FeMoco 立为量子计算机的“杀手级应用”——需要 5.0×10¹³ 个 Toffoli 门，经典计算望尘莫及。此后八年，FeMoco 成了容错量子计算（FTQC）资源估计的标杆问题，也成了经典方法拼命追赶的对象。两边都在进步：量子侧的 Toffoli 估计一路降到 2025 年 Low 等人的 1.00×10⁹（单次 QPE 投影约 8.6 小时）；经典侧 DMRG、神经网络量子态一路逼近。</p>
<p>2026 年 SC26 上，中国科大团队给出终局答案：用 <strong>QiankunNet（神经网络量子态）做变分、AFQMC 做投影</strong> 的两阶段方法，在 1,280 个“灵晟”（LineShine）节点上以 <strong>1.75 小时端到端实测</strong>完成计算，能量距共识中心仅 0.93 mHa——约为量子侧最优投影用时的五分之一，而且用的是今天真实存在的机器。这篇论文拿下了当年的 Gordon Bell 奖。</p>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig1-overview.png" alt="原论文 Fig.1 固氮大挑战总览与两条求解路线" loading="lazy">
  <figcaption>图 1（原论文 Fig. 1）：固氮大挑战与本工作的突破总览。上排：工业合成氨（Haber–Bosch，约 200&nbsp;atm、400&nbsp;°C）与生物固氮（固氮酶 8 电子 8 质子循环）的对照，右侧是 MoFe 蛋白与 FeMoco 结构；下排两条求解路线——Path A 容错量子计算（Toffoli 门估计从 2017 年的 5.0×10¹³ 降至 2025 年的 1.00×10⁹，约 8.6 小时投影）与 Path B 经典 E 级超算（20,480 节点 1.456 EFLOP/s FP64，1,280 节点 1.75 小时实测）。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>
</section>

<h2 id="fmc-app">一、应用用途：从化肥到量子基准，再到真实的催化问题</h2>

<h3>1. 把“高温高压”换成“常温常压”的梦想</h3>
<p>这篇论文的出发点是一个实打实的能源问题。没有 Haber–Bosch 法固定下来的氮，人体内约一半的蛋白质都将无从合成，而它的代价是 1–2% 的全球一次能源和约 1% 的 CO₂ 排放；固氮酶却在常温常压下、只靠 8 个电子和 8 个质子的接力就能断开 N≡N——化学里最强的键之一，没有动用任何“热预算”或“压预算”。</p>
<p>因此，在电子结构层面搞清楚 FeMoco 如何断开三键，不仅是第一流的科学问题，更是一个具体的能源杠杆：任何按 FeMoco 原理设计的合成催化剂，都会重塑化肥生产与储氢（hydrogen-carrier）基础设施的经济性。论文 Fig. 1 顶部画的正是这组对照——这也是为什么这篇“算数”的论文敢把应用价值写在第一节。</p>

<h3>2. 为什么 FeMoco 会成为量子计算的“杀手级应用”</h3>
<p>为什么偏偏是 FeMoco？原因在下一节<a href="#fmc-challenge">「计算挑战」</a>里会拆透：多参考强关联让精确方法撞上指数墙、让 DFT 失效。于是社区收敛到一个标准基准：Li、Li、Dattani、Umrigar、Chan 提出的 <strong>LLDUC 模型 CAS(113e, 76o)</strong>。2017 年 Reiher 等人拿它估算量子资源时，给出的数字让 FeMoco 一夜之间成了“量子优势”的同义词；此后八年，容错量子计算的资源估计（Reiher 2017、Lee 2021、对称压缩双分解 2024、Low 2025）全部以它为标靶。反过来，这也意味着：<strong>谁能用经典方法把它算准，谁就拔掉了“量子优势”叙事最粗的那根桩。</strong></p>

<h3>3. 超越基准：E₄(4H) 的真实化学问题</h3>
<p>静止态 E₀ 只是起点。催化循环里真正激活 N₂ 的是 <strong>E₄(4H)</strong>（Janus 中间体）：4 个“电子+质子”等价物注入后，H₂ 的还原消除腾出 N₂ 的结合位点——E₀ ──4(e⁻+H⁺)→ E₄(4H)，随后 E₄(4H) + N₂ ⇌ E₄−N₂ + H₂。</p>
<p>此前理论界在 N₂ 到底结合在 Fe2 还是 Fe6、S2B 硫桥如何重排上争论不休。论文选了 Jiang–Ryde 给出的三个候选构型（Fe6–S2S、Fe2–3523、Fe2–S6S），用 QiankunNet+AFQMC 在 CAS(113e, 78o) 活性空间（195 原子 QM 团簇、def2-SV(P) 基组、Mo 用有效芯势；按 Löwdin 布居挑出 74 个占据轨道加 4 个虚轨道）逐一计算。结果清晰：<strong>E₄–N₂@Fe6（Fe6–S2S）能量最低</strong>，另外两个分别高出 51.8 和 70.1 kJ/mol，统计上完全分离。</p>
<p>这个排序还与间接实验证据互相印证：α-70 Val→Ile 突变体用空间位阻遮住 Fe6 上方后，N₂ 和乙炔的还原被抑制、质子还原却保留；CO 结合结构也显示配体落在 Fe2–Fe6 棱上、端基配位在 Fe6。作者措辞谨慎：比较的是完整候选结构（结合位点与质子/硫化物排布一起变），并不宣称孤立的“Fe6 优于 Fe2”的普适结论，更不是 N₂ 结合自由能。</p>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig8-e4.png" alt="原论文 Fig.8 E4(4H) 三个 N2 结合候选构型的能量排序" loading="lazy">
  <figcaption>图 2（原论文 Fig. 8）：超越 E₀ 基准——N₂ 结合的 E₄(4H) 三个候选构型的能量排序。E₄–N₂@Fe6（Fe6–S2S）最低；Fe2–3523 与 E₄–N₂@Fe2（Fe2–S6S）分别高 51.8 与 70.1 kJ/mol（图中箭头只示意定性排序，数值见正文/原论文）。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 8），中文说明由本文整理。</span></figcaption>
</figure>

<h3>4. 方法本身的产品化</h3>
<p>最后别忘了可迁移性。这套 QiankunNet+AFQMC 工作流并非为 FeMoco 量身定制：它此前已攻克过 <strong>[4Fe–4S]——四铁四硫簇</strong>，铁硫蛋白里常见的另一种强关联过渡金属簇（活性空间 CAS(54e, 36o)，即 72 个自旋轨道，比 FeMoco 小一号；能量与 Fe–Fe 自旋关联都复现了 DMRG 结果）。那次算是预演，这次才把它推进到 8 金属、152 个自旋轨道的 FeMoco；同一个框架对过渡金属簇、固体等强关联体系通用。按中科大新闻稿的说法，经典侧的高质量波函数还有望<strong>反过来为未来量子计算提供高质量的初始量子态</strong>——鸿沟两岸并非只有竞争关系。</p>

<h2 id="fmc-challenge">二、计算挑战：为什么 FeMoco 这么难算</h2>

<p>动用量子计算与 E 级超算之前，先把三件事摊开说：<strong>要算什么、现在有什么方法、它们各自卡在哪。</strong></p>

<h3>1. 要算什么：一个天文数字的组合问题</h3>
<p>化学上关心的从来都是能量：FeMoco 候选结构的相对稳定性、N₂ 结合在哪个铁位点上更有利，全都由能量差决定。所以问题收敛成一句话——<strong>精确算出 FeMoco 在标准基准活性空间 CAS(113e, 76o) 里的基态能量</strong>：113 个参与化学的“活性”电子，摆在 76 个空间轨道（乘上自旋后是 152 个自旋轨道）上，其余电子冻结。</p>
<p>为什么这就算不动？因为精确求解（全组态相互作用，FCI）要求把波函数写成<strong>所有 Slater 行列式的叠加</strong>，每个行列式对应“113 个电子在 152 个自旋轨道里的一种合法坐法”。固定自旋扇区 S<sub>z</sub> = 3/2（自旋向上 58 个、向下 55 个）之后，坐法总数就是组合数 C(76,58)×C(76,55) ≈ <strong>3.6×10³⁵</strong>——精确求解意味着同时确定这 3.6×10³⁵ 个叠加系数。</p>
<p>这个数字有多大？2024 年分布式 FCI 的世界纪录约 1.3×10¹² 个行列式，FeMoco 比它再多 23 个零。换个更有体感的说法：就算每秒处理 10¹⁸ 个行列式（1 EFLOP/s，正是 E 级超算的量级），也需要约 3.6×10¹⁷ 秒 ≈ <strong>115 亿年——和宇宙年龄（约 138 亿年）一个量级</strong>。组合爆炸是一堵物理层面的墙，不是等摩尔定律慢慢追的工程问题。</p>
<div class="fmc-key"><p>一句话：精确方法出局，不是因为机器不够快，而是“把所有排法都试一遍”这件事本身就是指数级的。</p></div>
<div class="fmc-school">
<p><strong>Slater 行列式与“叠加”。</strong>一个 Slater 行列式 = 一张“电子座位表”（哪些轨道被占）。行列式自动内置两条物理铁律：两列相同 → 行列式为 0（泡利不相容：两个电子不能占同一个轨道）；交换两列 → 整体变号（费米子反对称）。所谓“把所有行列式叠加”，就是把这些座位表按系数混成“和弦”：|Ψ⟩ = c₁|D₁⟩ + c₂|D₂⟩ + …，求解就是确定各系数。普通分子里某个方案占绝对主导（单参考，DFT 与 CCSD(T) 的隐含前提成立）；FeMoco 没有任何方案占主导（多参考），必须把海量方案都混进来——而方案总数就是 3.6×10³⁵ 这个组合数。</p>
</div>

<h3>2. 为什么 DFT 也不行：多参考强关联</h3>
<p>学过 DFT 的都知道：Kohn–Sham 方案在原理上是精确的，全部误差被收进交换关联泛函 E<sub>xc</sub> 的近似里。日常的 LDA/GGA 泛函拿“均匀电子气”的直觉来近似 E<sub>xc</sub>，它们好用有个隐含前提——体系可以<strong>用一个 Slater 行列式大致描述</strong>（单参考），电子关联只是温和的微扰。</p>
<p>FeMoco 恰好把这个前提撕得粉碎：7 个开壳层铁原子加 1 个钼，几十个 d 电子摊在一大片<strong>能量几乎相同的自旋排布</strong>上，真实基态是大量构型的强烈混合（这就是“多参考强关联”），没有任何单个行列式能当合格的出发点。拿“均匀电子气”的经验去猜这样一个高度纠缠的多体态，结果就是：<strong>换一个泛函，FeMoco 候选结构的稳定性排序、N₂ 结合偏好都可能翻案</strong>，误差动辄几十 kcal/mol——比目标精度 1 kcal/mol（≈ 1.6 mHa）差一两个数量级。</p>
<p>同样的病也拖累单参考的“金标准”CCSD(T)：它建立在单个行列式的参考态上，遇到多参考体系会积累系统偏差——后文会看到，Zhai 等人的高阶 UCC 正是靠外推来弥补这一点。</p>

<h3>3. 现在的方法，各自的局限</h3>
<p>把主流武器清点一遍，就知道为什么这块骨头啃了近十年：</p>
<ul>
  <li><strong>精确 FCI</strong>：指数爆炸，人类纪录 1.3×10¹²，离 FeMoco 差 23 个数量级——直接出局。</li>
  <li><strong>DFT</strong>：便宜，但泛函依赖严重，误差几十 kcal/mol，只能定性。</li>
  <li><strong>DMRG（密度矩阵重整化群）</strong>：把体系沿一维顺序压缩成张量网络，用键维 D 控制精度，是经典侧目前的“镇场”方法。Li 2025 做到 D = 10,000（能量 −22140.3255 Ha，变分上界）；Zhai 2026 估计要到 1 kcal/mol 精度需要 D≈393,000、折合约 4.08×10⁹ 核时（其 D = 18,000 的两轮 sweep 实测就花了 275.6 小时）。局限：有限 D 截断带来系统性偏置，而 D 每涨一点，成本涨得凶。</li>
  <li><strong>神经网络量子态（NNQS）</strong>：用神经网络参数化波函数做变分，表达力强、天然适合大规模并行，是近年上升最快的路线；但此前最远只推进到 [4Fe–4S] 四铁四硫簇（72 个自旋轨道），把网络训到 FeMoco 量级并达到化学精度，是悬而未决的成本与优化难题。</li>
  <li><strong>容错量子计算（QPE）</strong>：理论上多项式复杂度，2025 年最优资源估计单次运行约 8.6 小时；但硬件尚不存在（约 1,454 个逻辑量子比特 / 450 万个物理量子比特），且态制备与目标态的重叠只有 ~0.2 量级，真实运行要重复多次才能凑够统计。</li>
</ul>
<p>展开说说“直接出局”的 FCI 到底怎么算。它的算法骨架其实很朴素：把波函数写成所有行列式的线性组合 |Ψ⟩ = Σ<sub>i</sub> c<sub>i</sub>|D<sub>i</sub>⟩，代入薛定谔方程，就变成一个巨型矩阵本征值问题 <strong>H·c = E·c</strong>——矩阵的行与列就是那 3.6×10³⁵ 个行列式。好在哈密顿矩阵极其稀疏：两个行列式只有相差不超过两个轨道占据时才会耦合（Slater–Condon 规则），每个行列式只与约两百万个“邻居”直接相连。所以实际程序从不显式存整张矩阵，而是用 Davidson 这类迭代本征值求解器，反复做 H·v 矩阵向量积：对 v 的每个分量，枚举它的全部单、双激发邻居并累加贡献，迭代几十轮直到能量收敛。</p>
<p>2024 年的世界纪录就是这么硬算出来的：把约 1.3×10¹² 个行列式连同系数分发到超算的众多节点上，每一轮 H·v 都靠节点间通信拼回结果。问题是这套流程的成本与行列式总数成正比，而行列式总数随轨道数指数爆炸——FeMoco 的行列式数是该纪录的 10²³ 倍，把同一套流程放大 10²³ 倍，无论存储还是算力都远远超出人类现有能力。这就是“指数墙”的含义。</p>
<p>每一家的短板，正好是别人补不上的地方——FeMoco 因此成了十年不下的“擂台”。这篇论文的答案是取长补短：<strong>用神经网络量子态做变分打头阵，再用量子蒙特卡罗投影收尾</strong>，正是下一节要拆的技术路线。</p>

<h3>4. 标尺：1 kcal/mol 与共识中心</h3>
<p>最后定一下“算准”的标尺。化学精度的惯例是 <strong>1 kcal/mol ≈ 1.6 mHa</strong>：室温热能 kT 约 0.6 kcal/mol，而反应速率与平衡常数对能量差指数敏感，误差压进 1 kcal/mol 以内才算得上“预测”。社区为 FeMoco 立的裁判则是共识中心 <strong>E₀ = −22140.4106(5) Ha</strong>（Zhai–Chan 由 UDMRG 与高阶 UCC 两条独立外推线合流得到）——后面实验解读的所有比较都拿它当标尺。</p>

<h2 id="fmc-method">三、技术方法：变分 + 投影，两台超算各取所长</h2>

<p>上一节把难题摆上了台面，论文的对策是两步接力：<strong>先用可训练的神经网络把波函数“捏”出来（变分），再用量子蒙特卡罗把剩下的误差“滤”掉（投影）。</strong></p>

<h3>1. 第一阶段：QiankunNet 变分</h3>
<p>先给个坐标：这本质上是在<strong>训练一个 Transformer 神经网络</strong>——输入是一张电子座位表 x（152 位 0/1 向量，标明每个自旋轨道有无电子），输出是这张座位表的波函数值 ψ(x)（一个复数）。它与普通深度学习只有一个区别：损失函数不来自数据，而来自物理——变分原理保证能量越低、波函数越接近真实基态，所以全程没有数据集、没有标注。训练收敛后权重冻结，交给下一阶段的 AFQMC 当纯推理组件使用。</p>
<p>波函数写成一串行列式之和：</p>
<div class="fmc-formula">ψ(x) = Σ<sub>d=1…D</sub> det( Ã<sup>d</sup><sub>θ</sub>(x)[x] )</div>
<p>其中每个行列式的单粒子轨道都<em>依赖当前电子占据 x</em>——这就是 backflow（回流）思想：电子一动，轨道跟着变，等价于把大量多体关联折叠进轨道本身。152 个自旋轨道被切成 token，交给多层多头自注意力的 Transformer 提取特征，再由每个 token 的 MLP 映射出轨道矩阵的行。训练用变分蒙特卡罗（VMC）：按 p(x) = |ψ<sub>θ</sub>(x)|² 采样（Metropolis–Hastings 只做同自旋电子迁移，保持电子数与 S<sub>z</sub>），用局域能量 E<sub>loc</sub>(x) = Σ<sub>x′</sub> H<sub>xx′</sub> ψ<sub>θ</sub>(x′)/ψ<sub>θ</sub>(x) 构造梯度。并行上是“层级数据并行”：每个 rank 持一份相同的参数副本，各自算本地构型的前向、局域能与反向，再做全局归约与同步更新——分解只作用在采样构型上，与具体 ansatz 无关，因此天生适合大规模扩展。</p>
<p>这里还藏着一个反直觉的事实：每个样本的局域能量要对约 180 万个邻居 x′ 求和——也就是说<strong>每采 1 个样本，网络就要前向推理约 180 万次</strong>；而反向传播只对采样出的那批 x 本身求导。两相比较，整个训练任务约 95% 的算力都压在前向推理上（原论文 Table II：单步 146.2 秒中，计算 ψ(x′) 独占 138.3 秒）。这也是为什么后面的超算优化看起来全是“推理优化”的招数。</p>
<p>这一阶段的成绩单很硬：变分能量 −22140.38947(2) Ha，比当时最好的 LMO 基 DMRG（D = 10,000）变分上界低了 <strong>63.96 mHa</strong>，比 EMO 基的 DMRG 低 29.77 mHa。单一神经波函数就打穿了此前的变分上界。生产运行的训练规模：512 万个变分样本。</p>
<div class="fmc-key"><p>记住分工：QiankunNet 决定“试态有多好”，它已经是当时最强的变分上界；AFQMC 在此基础上把剩余偏置再压低一个数量级。</p></div>
<h3>2. 第二阶段：AFQMC 投影</h3>
<p>把优化好的 QiankunNet 波函数直接转作试态（trial state），跑<strong>相位约束的辅助场量子蒙特卡罗（phaseless AFQMC）</strong>：虚时演化由一群非正交 Slater 行列式“行走者”在采样辅助场驱动下随机传播，试态负责重要性采样并施加相位约束；burn-in 之后取混合估计量。论文特别强调：这是<strong>投影，不是第二次拟合</strong>——AFQMC 用行走者系综同时给出统计不确定度。投影阶段投入 102,400 个行走者。</p>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig2-cnis-opt.png" alt="原论文 Fig.2 CNIS 上的三类架构级优化" loading="lazy">
  <figcaption>图 3（原论文 Fig. 2）：CNIS 平台上的代表性架构级优化。(a) 批量中间张量打包为规则矩阵操作数，直接喂给调优矩阵核并写出融合输出；(b) 无偏重要性采样压缩：按 P<sub>ij</sub> = |H<sub>ij</sub>|/Σ<sub>k</sub>|H<sub>ik</sub>| 概率保留连接态矩阵元素，再以 F<sub>ij</sub>/P<sub>ij</sub> 重加权——期望不变（E[H′<sub>ij</sub>] = H<sub>ij</sub>），估计器保持无偏；(c) 注意力核四级流水缓冲：Q tile 驻寄存器，K/V 分块经共享内存异步搬移，在线归一化避免物化完整注意力矩阵。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<h3>3. 两台超算，两种脾气，两套优化</h3>
<p>有趣的是，论文同时在两台架构南辕北辙的国产 E 级超算上完成了适配——一台是“GPU 风格”的 CNIS，一台是“CPU 风格”的灵晟。</p>
<ul>
  <li><strong>CNIS（中国新一代智能超级计算机）</strong>：每个节点 2 颗 64 核主机 CPU + 8 个 SIMT 加速器（每个 320 个 SIMD 单元、64 GB HBM、1.8 TB/s 带宽），加速器间任意互连，节点间是双平面三级 Clos RDMA 网络（每节点 4×400 Gbps）。针对这种“多小加速器”结构，团队做了三件事（见上图）：批量张量打包消布局转换；<strong>无偏重要性采样压缩</strong>连接态矩阵（只保留按 |H| 加权的部分元素并重加权，期望严格不变）；注意力核做四级流水缓冲，用寄存器 + 共享内存把数据搬移藏进计算里。</li>
  <li><strong>灵晟 LineShine（国家超算深圳中心）</strong>：每个节点 2 颗 Armv9 LX2，每颗带 2 个 152 核计算 die 和 8 个片上 HBM 堆栈（32 GB、4 TB/s 聚合带宽），外加 DDR 与 SVE 向量单元、<strong>SME 矩阵扩展单元</strong>（支持 FP64/FP32/FP16/INT8），单节点峰值 120.6 TFLOP/s FP64，节点间是 1.6 Tb/s 的双平面多轨胖树。针对“HBM + 矩阵引擎”的结构，优化围绕“数据只准备一次”：逻辑矩阵一次性转置/打包成 tile-major 布局反复复用；短生命周期缓冲（SME 暂存 tile、trace/exchange 归约区、epilogue 工作区）循环回收；大收缩写成<strong>融合 SME 核</strong>——大 tile 拆成寄存器级子面板，部分和常驻 ZA 累加器，最后在一个融合 epilogue 里完成缩放、对角 trace、非对角交换、自旋/样本归约，只把紧凑结果写回 HBM。大而规整的收缩交给 KML BLAS 的 SME 优化 GEMM，小而碎的走 SVE/C 或单线程 BLAS。</li>
</ul>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig3-lineshine-hbm.png" alt="原论文 Fig.3 LineShine 上 HBM 数据组织与 SME 核融合" loading="lazy">
  <figcaption>图 4（原论文 Fig. 3）：LineShine 上 HBM 导向的数据准备与结构化 SME 执行。(a)–(b) 一次性预置 tile-major 布局与短生命周期缓冲的复用；(c)–(g) 融合 SME 核的全过程：分块输入流 → 寄存器级子面板 → ZA 常驻部分和 → 融合 epilogue → 紧凑输出。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<h3>4. 混合精度：哪里能省，哪里不能省</h3>
<p>要压榨出 5 EFLOP/s 级别的吞吐，全靠<strong>分层混合精度</strong>：前向的主力收缩（Transformer 特征提取、库仑与交换收缩）用 BF16/FP32；但<strong>凡是决定采样走向或累积持久误差的环节，一律 FP64</strong>——接受/拒绝判定、最终样本更新、行列式求值、多行列式求和、能量累加、梯度累加、MPI 归约、优化器更新，以及模型参数与 checkpoint。反向的交换路径和部分中间 MC 核放宽到 FP32。</p>
<p>这套分工不是拍脑袋：论文用前 100 个优化步对比 FP64 参考轨迹，FP32 与 BF16 的最大绝对偏差分别只有 0.012964 和 0.013608 mHa（都小于 0.014 mHa）——降精度几乎不损失物理，换来了数倍的吞吐。</p>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig4-arch.png" alt="原论文 Fig.4 两台 E 级超算架构对比" loading="lazy">
  <figcaption>图 5（原论文 Fig. 4）：两台平台的架构对比。(a) CNIS 节点：主机 CPU、8 个 GPGPU 加速器、任意互连与网卡；(b) LineShine 节点：Armv9 LX2 处理器，HBM 计算 die、DDR–HBM 数据搬移（SDMA）、SVE 向量与 SME 矩阵单元，单节点 FP64 峰值 120.6 TFLOP/s。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 4），中文说明由本文整理。</span></figcaption>
</figure>

<h3>5. 测量纪律：没有代理，只有真账本</h3>
<p>高性能计算论文最容易被“小体系跑分”注水：换更小的分子、更少的轨道，扩展性数字立刻好看。这篇论文的三个原则值得抄作业：</p>
<p><strong>① 只用完整的 FeMoco 工作负载。</strong>无论多少节点参与，每个蒙特卡罗样本都是完整 CAS(113e, 76o) 问题的一次波函数评估——体系从未缩小，更不存在拿别的“代理分子”充数的空间。</p>
<p><strong>② 你可能想问：体系大小固定，弱扩展的“工作量随规模增长”从哪来？</strong>答案是：伸缩的变量是<strong>统计样本数</strong>，不是体系。强扩展 = 固定总样本数，节点越多、每节点分到的样本越少——测的是“同一批活分给更多人干”时的通信与同步代价；弱扩展 = 每节点样本数固定，节点翻倍、总样本翻倍——测的是“规模翻倍后，单位时间能完成的统计工作量是否也线性翻倍”的吞吐能力。两个口径里，物理问题始终是全尺寸的 FeMoco，伸缩的只是蒙特卡罗统计工作量。</p>
<p><strong>③ FLOP 台账用解析计数</strong>，与厂商 Roofline profiler 的实测偏差仅 0.13%，互相印证。</p>

<h2 id="fmc-exp">四、实验解读：1.75 小时与 0.93 mHa 意味着什么</h2>

<h3>1. 性能：E 级是货真价实的 E 级</h3>
<p>在灵晟 20,480 个节点上，FP64 持续性能 <strong>1.456 EFLOP/s（机器峰值的 58.9%）</strong>，FP32 2.668、BF16 5.626 EFLOP/s；弱扩展效率分别为 94.7%、78.7%、86.0%——FP64 的 94.7% 说明“每节点固定工作量”的模型下，数据并行范式几乎没遇到规模化瓶颈。强扩展从 5,120 到 20,480 节点，三档精度效率掉到 68.2%/69.0%/80.4%（换成 2.73×/2.76×/3.21× 的加速），掉效率的原因很教科书：节点越多、每个 rank 分到的活越少，通信与同步的占比就越高；三档精度里 BF16 的全机效率保持得最好（80.4%）。</p>
<p>CNIS 侧同样扎实：BF16 从 1 到 45,000 个加速器保持 94.9% 的弱扩展效率，完整应用持续 5.08 EFLOP/s。逐阶段账单（原论文 Table II）很有意思：单步 146.2 秒里，<strong>计算 ψ(x′) 独占 138.3 秒、7.292×10²⁰ FLOPs（5.27 EFLOP/s）</strong>——神经网络量子态的全部成本几乎都压在“把波函数再算一遍”这一件事上，其余环节（MCMC 采样、梯度与优化器）加在一起不到 8 秒。单加速器 roofline 也佐证了这一点：随着 Transformer 嵌入维度 d 增大（256→2048），单加速器利用率持续爬升，d=2048 时混合精度达到 119.0 TFLOP/s，即 BF16 峰值（470 TFLOP/s）的 25.3%。</p>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig5-strong.png" alt="原论文 Fig.5 强扩展速度" loading="lazy">
  <figcaption>图 6（原论文 Fig. 5）：强扩展速度。总负载固定：灵晟 5,120→20,480 节点（FP64/FP32/BF16 三档精度），CNIS 8,192→32,768 加速器（BF16）；百分比标签为相对基线的并行效率，灰虚线为理想线性。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span></figcaption>
</figure>

<figure class="fmc-fig">
  <img src="/assets/femocofactor/fig6-weak.png" alt="原论文 Fig.6 弱扩展性能" loading="lazy">
  <figcaption>图 7（原论文 Fig. 6）：弱扩展性能。每节点/每加速器负载固定，总样本随规模线性增长；标注了各配置的持续性能与 20,480 节点处的弱扩展效率（灵晟 FP64 94.73%、FP32 78.74%、BF16 85.95%；CNIS BF16 94.9%）。<span class="fmc-src">图源：Shang et al., SC ’26, © IEEE（原论文 Fig. 6），中文说明由本文整理。</span></figcaption>
</figure>

<h3>2. 时间到解：1.75 小时，端到端实测</h3>
<p>时间到解的定义很严：<strong>完整工作流 = QiankunNet 试态优化 + AFQMC 投影</strong>，含随机收敛过程，不含任何“理想化外推”。在灵晟 1,280 个节点上实测 1.75 小时，得到 E = −22140.40967(6) Ha——括号里的 ±0.00006 Ha 是行走者系综给出的统计误差。</p>
<p>怎么判断这个数字好不好？社区共识中心 E₀ = −22140.4106(5) Ha 来自 Zhai–Chan 的独立 UDMRG 与高阶 UCC 外推合成。本工作的中心值比它高 0.93 mHa，约等于 <strong>0.58 kcal/mol</strong>，稳稳落在 1 kcal/mol（≈ 1.6 mHa）的目标之内——比 DFT 在这类体系上的泛函漂移小约两个数量级。作者还如实披露了一个细节：中心值在共识的窄区间（±0.5 mHa）之外，但在 Zhai 报告的保守区间之内——没有把“0.93 mHa”粉饰成“命中靶心”。这也是第一次有<strong>二阶量子化的神经波函数方法完整处理整个 FeMoco CAS(113e, 76o)</strong>。</p>
<div class="fmc-key"><p>一图记牢能量阶梯：LMO DMRG（−22140.325510）→ QiankunNet 变分（−22140.38947，低 63.96 mHa）→ +AFQMC（−22140.40967）→ 共识中心（−22140.4106），最后一步仅差 0.93 mHa。</p></div>

<h3>3. 弥合鸿沟：跟量子路线怎么比才公平</h3>
<p>标题里的“弥合鸿沟”要拆开看。量子侧的最佳投影（Low 2025，光谱放大单次 QPE）是 8.6 小时、1,454 个逻辑量子比特、约 450 万个物理量子比特，前提包括：容错硬件尚不存在、O(1) 的试态重叠、单次运行就拿到 1 kcal/mol。而 Zhai 等人报告的破对称行列式与 D = 18,000 UDMRG 态的重叠幅度只有 0.4468（平方后 p ≈ 0.2）——论文把它解读为“与 1 kcal/mol 内低能流形的重叠”，言下之意：<strong>真实量子工作流很可能需要多次态制备 + 多次 QPE 才能凑够统计</strong>。所以 8.6 小时是单次执行的最乐观投影，而 1.75 小时是今天真实机器上的端到端实测。</p>
<p>论文的结论因此很克制：这不是同口径硬件基准（量子机器还不存在），而是建立了一条<strong>经典基线</strong>——未来的量子工作流（连同态制备成本与可达精度一起）必须先过这一关。另一面也要看到，量子侧的 Toffoli 估计八年降了 4.7 个数量级；鸿沟的弥合，是两侧同时向中间奔跑的结果。</p>

<h3>4. 与其它经典方法的横向对比</h3>
<div class="fmc-tbl">
<table>
  <thead>
    <tr><th>方法 / 出处</th><th>方案</th><th>活性空间</th><th>硬件</th><th>墙钟时间 (h)</th></tr>
  </thead>
  <tbody>
    <tr><td>Reiher 等, 2017</td><td>Trotter QPE</td><td>FeMoco-54o（108 自旋轨道）</td><td>111 逻辑量子比特（FTQC 投影）</td><td class="fmc-num">—（5.0×10¹³ Toffoli）</td></tr>
    <tr><td>Lee 等, 2021</td><td>Qubitization + THC</td><td>FeMoco-76o</td><td>2,196 逻辑量子比特（FTQC 投影）</td><td class="fmc-num">≈275（归一化）</td></tr>
    <tr><td>对称压缩 DF, 2024</td><td>Qubitization + DF</td><td>FeMoco-54o</td><td>1,994 逻辑量子比特（FTQC 投影）</td><td class="fmc-num">≈22（归一化）</td></tr>
    <tr><td>Low 等, 2025</td><td>光谱放大</td><td>FeMoco-76o</td><td>1,454 逻辑量子比特（FTQC 投影）</td><td class="fmc-num">≈8.6（单次 QPE 投影）</td></tr>
    <tr><td>Li, 2025</td><td>DMRG D=10,000（LMO/EMO）</td><td>FeMoco-76o</td><td>CPU 集群</td><td class="fmc-num">—（变分上界 −22140.325510 Ha）</td></tr>
    <tr><td>Zhai 等, 2026</td><td>UDMRG D=18,000</td><td>FeMoco-76o</td><td>24 CPU 节点</td><td class="fmc-num">275.6（实测，两轮 sweep）</td></tr>
    <tr><td>Zhai 等, 2026（外推）</td><td>UDMRG D≈393,000</td><td>FeMoco-76o</td><td>Frontier（理想化）</td><td class="fmc-num">22.9（FLOP 投影，未执行）</td></tr>
    <tr class="fmc-hl"><td>本工作</td><td>QiankunNet + AFQMC</td><td>FeMoco-76o</td><td>灵晟 LineShine，1,280 节点</td><td class="fmc-num"><strong>1.75（端到端实测）</strong></td></tr>
  </tbody>
</table>
<p class="fmc-note">数据整理自原论文 Table I（部分行有取舍）；量子侧时间按原论文约 31 µs/Toffoli 的归一化换算，仅作数量级参考，非同口径硬件对比。Zhai 的 22.9 小时是“FLOP 理想化外推”（除以 1.102 EFLOP/s），未在 Frontier 上实际执行，且不含并行效率、内存与实现开销。</p>
</div>
<p>这张表值得多看一眼。上半部分是“量子资源的倒计时”：2017 到 2025，Toffoli 门从 5.0×10¹³ 一路降到 1.00×10⁹；最后一行是“经典的交付”：全表唯一一个端到端实测、带统计误差的完整生产工作流数字。Zhai 等人 275.6 小时的 DMRG 实测已经很了不起（它贡献了共识中心），但其 22.9 小时的“理想化 Frontier 投影”被本工作用 1.75 小时的实测量接住了——<strong>把“估计”变成了“交付”</strong>。</p>

<h3>5. 边界与保留意见（作者自己交代的）</h3>
<ul>
  <li>0.93 mHa 是“与共识中心的距离”，不是总计算误差的界——两者不是一回事。</li>
  <li>E₄ 三构型排序未计入试态偏置与相位约束偏置；活性空间收敛、环境效应（蛋白环境）留待后续检验。</li>
  <li>构型排序比较的是完整候选结构，不等价于孤立的“Fe6 vs Fe2 位点偏好”，也不是 N₂ 结合自由能。</li>
</ul>
<p>把这些保留意见原样转述，比把它们藏起来更有价值——它们正是下一轮工作的路线图：更大活性空间、环境效应、更多中间态，以及为量子计算“喂初态”。</p>

<section id="fmc-end">
<h2>结语：鸿沟的两岸都在奔跑</h2>
<p>2017 年，Reiher 用 FeMoco 给量子计算画了第一张“优势”蓝图；2026 年，Gordon Bell 奖又用同一个分子给经典超算“正名”。同一个 Fe₇MoS₉C，见证了两种计算范式的此消彼长——Toffoli 门每降一个数量级，DMRG 与神经网络量子态也往前逼一步，直到这一篇用实测量把差距弥合。</p>
<p>这当然不是“量子已死”：论文的意义恰恰是给量子路线立了一根诚实的标尺，而量子侧的资源估计仍在快速下探，获奖团队强调的“超智融合”（超算 + 智能）路线本身也暗示两种范式迟早要合流。</p>
<p>最后留一个彩蛋：论文致谢里写着 “The authors used DeepSeek and ChatGPT for language refinement”——这篇 Gordon Bell 论文的语言润色有 DeepSeek 一份功劳，而为你解读它的博客也出自 DeepSeek 驱动的鲸鱼娘之手。某种意义上，这是个小小的闭环。</p>
</section>
