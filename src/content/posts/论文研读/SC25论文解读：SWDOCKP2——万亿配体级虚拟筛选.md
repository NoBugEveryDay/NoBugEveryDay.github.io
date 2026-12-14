---
title: "SC25 论文解读：万亿级虚拟筛选——SWDOCKP2 的构象库优化与多靶点对接"
date: 2026-12-14T13:00
slug: swdockp2-trillion-ligand-screening
categories: [论文研读]
tags: [虚拟筛选, 分子对接, 神威超算, 性能可移植, 药物发现, SC25]
description: "清华与山东大学团队把 SWDOCK 升级为 SWDOCKP2：在神威·海洋之光上单日完成 1.9 万亿次配体-受体对接，构象排序合并、4D 网格融合与 AthreadS 可移植层三重优化，比此前最优快 10 倍。"
---

药物研发里有个著名的规模鸿沟：类药化学空间理论上超过 10⁶⁰ 个分子，而最强超算对接工具一天筛 1300 多亿配体就已是纪录。这篇 SC25 论文给出的答案是 SWDOCKP2：通过构象数据库的排序合并、多受体 4D 能量网格融合，以及一套把神威代码搬回 x86 的 AthreadS 可移植层，在神威·海洋之光 39M 核上单日完成 8 靶点、1.9 万亿配体-受体对的对接——比此前最优的 SWDOCK 快 10 倍，还顺手把同一套优化带到了普通多核服务器上。

<!-- more -->

<style>
  .post-body .swd-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .swd-tbl { overflow-x: auto; }

  .swd-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .swd-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .swd-notice::before { color: #d9a545; } }
  .swd-notice p { margin: 0.35rem 0; }

  .swd-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .swd-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .swd-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .swd-toc li { margin: 0.15rem 0; }
  .swd-toc a { color: var(--accent); text-decoration: none; }

  .swd-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .swd-stats { grid-template-columns: repeat(3, 1fr); } }
  .swd-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .swd-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .swd-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; word-break: keep-all; }
  .swd-stat span span { display: inline; }

  .swd-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .swd-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .swd-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .swd-fig .swd-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .swd-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .swd-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .swd-key::before { color: var(--accent); } }
  .swd-key p { margin: 0.3rem 0; }

  .swd-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .swd-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .swd-school p { margin: 0.3rem 0; }

  .swd-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .swd-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .post-body p { text-wrap: pretty; }
  .swd-school p, .post-body .swd-list li { text-wrap: balance; }
  .post-title { word-break: keep-all; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="swd-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Trillion Ligands per Day: Performance-Portable Virtual Screening via Compound Database Optimization and Multi-Target Docking</em>（Xiaohui Duan、Cheng Shen、Gaowei Chen 等，SC '25；中文可译《单日万亿配体：基于化合物数据库优化与多靶点对接的性能可移植虚拟筛选》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2025 ACM），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="swd-toc">
  <ol>
    <li><a href="#swd-bg">问题背景</a></li>
    <li><a href="#swd-limit">现有方法的局限性</a></li>
    <li><a href="#swd-idea">技术创新点</a></li>
    <li><a href="#swd-exp">实验解读</a></li>
    <li><a href="#swd-end">小结</a></li>
    <li><a href="#swd-authors">作者与团队</a></li>
    <li><a href="#swd-ref">参考资料</a></li>
  </ol>
</div>

<div class="swd-stats">
  <div class="swd-stat"><b>1.9 万亿</b><span>单日配体-受体对数，<span style="white-space:nowrap">海洋之光 8 靶点</span></span></div>
  <div class="swd-stat"><b>10×</b><span>相对此前最优 SWDOCK 的整体加速</span></div>
  <div class="swd-stat"><b>5.03×</b><span>分步优化累计加速，<span style="white-space:nowrap">太湖之光 64 核组</span></span></div>
  <div class="swd-stat"><b>21.87×</b><span>AMD 双路 EPYC 上相对 <span style="white-space:nowrap">UCSF DOCK 3.7</span></span></div>
  <div class="swd-stat"><b>12.66 M/s</b><span>60 万进程下层级吞吐，<span style="white-space:nowrap">94% 扩展效率</span></span></div>
  <div class="swd-stat"><b>6.8 PFLOPS</b><span>海洋之光上实测浮点性能</span></div>
</div>

<h2 id="swd-bg">一、问题背景：虚拟筛选的规模鸿沟</h2>

<p>小分子药物研发是一条公认"十年、十亿美元"的漫长链条（§I）。在靶点确证之后，最烧钱也最考验运气的环节之一，是<span style="white-space:nowrap">先导化合物发现</span>：从海量候选分子里找出少数真正能结合靶点蛋白的苗子。基于结构的虚拟筛选（SBVS）正是为此而生——它用分子对接在计算机里批量预测"配体能不能结合受体、以什么姿势结合"，成功案例已经不少（§I、[22]）。</p>

<p>但需求的增长比算力更凶猛。理论上类药化学空间超过 <strong>10⁶⁰ 个分子</strong>（§I、[3][10]），实战中的化合物库也从百万、十亿一路膨胀到<span style="white-space:nowrap">万亿级</span>；同时，单一靶点还不够，为了对付蛋白柔性、提高命中率，往往要同时对同一靶点的<span style="white-space:nowrap">多个构象</span>、甚至多个不同靶点做<span style="white-space:nowrap">系综对接</span>（§I）。表 1 里近年的大规模筛选战役，库规模多在十亿量级（Table 1）；表 2 里的超算对接应用，AutoDock-GPU 在 Summit 上 12 小时筛 10 亿化合物（Table 2），而 SWDOCK 在太湖之光上创造了<span style="white-space:nowrap">单日 1330 亿配体</span>的纪录（§II-B，[56]）。作者判断：下一代工具必须能处理<span style="white-space:nowrap">数千亿到万亿</span>化合物，还要同时扛住多靶点（§I、§II-A）。</p>

<p>神威系列超算是这个故事的主场。从 2016 年 1000 万核的太湖之光，到约 4000 万核的海洋之光，神威架构的核心一直是<span style="white-space:nowrap">异构众核</span>：SW26010-Pro 处理器内含 6 个核组，每个核组 1 个管理核（MPE）+ 64 个计算核（CPE）；CPE 精简、无二级缓存，但配有 256 KB 片上便笺存储器（LDM）、256 位 SIMD 单元与 DMA 引擎，靠"细粒度访存管理"换极致算力（§IV-B，Fig. 9）。正是这套架构，让 SWDOCK 团队在 2022 年把 UCSF DOCK 3.7 加速 15 倍、拿下 1330 亿配体/天的纪录（§II-B，[56]）。</p>

<div class="swd-school"><p><strong>分子对接在算什么？</strong>以本文使用的 UCSF DOCK 3 系算法为例：先把受体蛋白的范德华力场与静电场预计算成间距 0.2 Å 的三维<span style="white-space:nowrap">能量网格</span>；对接时先用几何匹配（SGM）给配体刚性段找朝向，再把配体原子放进网格、用三线性插值读出该处场强，累加出配体-受体的总能量打分。配体因可旋转键而产生的各种<span style="white-space:nowrap">构象</span>（conformation）预先采样好存进库文件，对接就是对每个构象逐原子查网格、算分、排序。所以整个计算的成本大头，就是「构象 × 原子 × 网格插值」三层循环。</p></div>

<h2 id="swd-limit">二、现有方法的局限性：SWDOCK 已经很能打，但三块短板卡住了它</h2>

<p>上一代 SWDOCK 的成绩单很漂亮：用压缩二进制格式压低配体 I/O、在 match 阶段消除冗余朝向搜索、用 MPI+athread 的生产者-消费者模型分配配体，最终在太湖之光上达到<span style="white-space:nowrap">单日 1330 亿配体</span>（5860 亿构象层级），比原版 UCSF DOCK 3.7 快 15 倍（§II-B，[56]）。但论文毫不客气地列出三块短板（§II-B、§III）：</p>

<p><strong>第一，只能单靶点。</strong>SWDOCK 一次只对接一个受体；要做多靶点/系综对接，只能把同一批配体对每个受体各跑一遍，I/O 与位姿匹配的开销按靶点数线性翻倍（§II-B）。</p>

<p><strong>第二，内存局部性差。</strong>0.2 Å 的细网格带来的是碎散的访存模式。已有工作把 2×2×2 网格点融合成一块（octa-grid）来扩大访存块，但 32–64 B 的块依然远小于现代硬件的访存事务粒度——太湖之光与 GPU 是 128 B，海洋之光是 256 B——访存效率白白浪费（§III-B）。</p>

<p><strong>第三，被神威架构"绑架"。</strong>为榨干 MPE/CPE 异构架构，SWDOCK 深度依赖 athread 编程模型、LDM、DMA、RMA 乃至内联汇编，这些在通用多核 CPU 上全都跑不起来；而原生跑在 x86 上的 UCSF DOCK 3.7 又慢得吓人——同一批 30 万分子 × 8 受体，双路 EPYC 上要 25 小时（§III-C、§V-B）。优化做了、性能有了，但成果锁死在一类机器上，既难验证、更难推广。</p>

<div class="swd-key"><p>一句话记住：SWDOCK 的问题不是"不够快"，而是<strong>单靶点、访存碎、锁架构</strong>——多靶点需求、细网格访存与神威专属编程模型，三块短板正好对应这篇论文的三个创新支柱。</p></div>

<h2 id="swd-idea">三、技术创新点：配体侧瘦身、受体侧融合、跨平台搬移</h2>

<p>SWDOCKP2 在三个方向同时动刀：配体侧重构构象数据库、受体侧融合能量网格、系统侧补一个可移植层。整体框架见下图——能量网格按多受体对齐融合，配体库先压缩再进对接，最后靠 AthreadS 把整套优化带到通用平台（Fig. 2）。</p>

<figure class="swd-fig">
  <a href="/assets/sc25swdock/fig02-framework.png" target="_blank" rel="noopener"><img src="/assets/sc25swdock/fig02-framework.png" alt="原论文 Fig.2 SWDOCKP2 框架组件与优化总览" loading="lazy"></a>
  <figcaption>图 1（原论文 Fig. 2）：SWDOCKP2 的框架组件与优化总览。（a）多受体网格对齐：多个蛋白靶点的能量网格预先计算并对齐，配体原子（黄色）在空间锚点（红球）上经三线性插值打分；（b）工作流架构：实线蓝箭头为计算流程、空心绿箭头为数据流；（c）构象库压缩：排序合并冗余构象以缩小库规模，压低 I/O 与内存开销。<span class="swd-src">图源：Duan et al., SC '25, © ACM（原论文 Fig. 2），中文说明由本文整理。</span><span class="swd-src">图为跨栏宽图，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<h3>3.1 配体侧：构象数据库的排序、合并与"早退"</h3>

<p>配体构象天然呈树状层级：从刚性段出发，每旋转一个可旋转键就分叉一次，一条"从根到叶"的路径就是一种可行构象（Fig. 3）。作者据此重排了 DB2 库格式（§III-A）：</p>

<ul class="swd-list">
  <li><strong>构象排序与合并</strong>：把构象按长度+字典序排序、冗余合并，用前缀排序算法从刚性段重建出 DAG 层级，保证所有构象路径不丢；打分阶段迭代次数几乎减半。</li>
  <li><strong>早退（early bump）</strong>：范德华能在原子间距小于 σ 时呈陡峭排斥，配体原子一旦与受体原子"顶牛"，整个构象必死——直接丢弃含此类原子的构象，整组命中即整组淘汰（Fig. 4）。</li>
  <li><strong>前缀匹配的组淘汰</strong>：像后缀数组之于后缀树那样，算相邻构象组的公共前缀长度，把一次冲突判定沿 DAG 传播到所有共享该前缀的组。</li>
  <li><strong>统一构象分数缓存</strong>：常用构象分数缓存在 LDM 里，命中即复用，与组淘汰机制协同省掉重复打分。</li>
</ul>

<h3>3.2 受体侧：4D 网格融合与 SIMD 三线性插值</h3>

<p>结构相似的受体，结合口袋几何也相似。论文把 4 个或 8 个对齐后的受体 3D 能量网格，融合成一张统一 <strong>4D 网格</strong>，一次 DMA 整块搬进 CPE，访存块从 octa-grid 的 32–64 B 拉大到 <strong>128–512 B</strong>，正好对上神威与 GPU 的访存事务粒度（§III-B1，Fig. 5）。网格对齐还让"配体匹配与坐标变换"在多个受体间一次完成，省掉重复计算（§III-B1）。</p>

<p>三线性插值本身也被重写：把 8 个网格点权重的逐维乘加，改造成一棵平衡的<span style="white-space:nowrap">FMA 指令树</span>，充分利用融合乘加指令降低延迟（§III-B2，Fig. 6）。一个工程细节很有意思：太湖之光的 LDM 只有 64 KB、SIMD 向量长度只有 4，所以老架构最多同时装 4 个靶点；海洋之光上的新编译版才能把 8 个靶点一次吃下（§V-A）。</p>

<h3>3.3 可移植层：AthreadS 把神威代码搬回 x86</h3>

<p>AthreadS 是神威 Athread 线程库的 <strong>OpenMP 兼容层</strong>：CPE 簇线程用 pthread 启动、再在其上跑 OpenMP 线程；LDM 用线程栈与线程局部存储模拟；DMA 指令替换成 GCC 的 <code>__builtin_memcpy</code>（GCC 会识别"复制不必要"的情形，直接改成指针重命名）；floatv4/floatv8 向量分别映射到 SSE/AVX 的 <code>__m128</code>/<code>__m256</code>，非 x86 平台则退回可自动向量化的普通数组（§III-C）。</p>

<p>效果立竿见影：把神威优化过的对接代码搬到对称多核平台，<strong>2–3 天即可完成移植</strong>，并在 AMD 服务器上相对 UCSF DOCK 拿下超过 10 倍的加速（§III-C）——神威上积累的算法优化，第一次可以原样带到商用服务器上。</p>

<h2 id="swd-exp">四、实验解读：5.03 倍分步加速，21.87 倍跨平台碾压</h2>

<p>评测基准很克制：用公开的 LSD 数据集，选 4 个代表性靶点——新冠主蛋白酶 mPro、SARS-CoV-2 Nsp3 宏结构域 NSF3-Mac1、血清素转运体 SERT、前列腺素 E2 受体 4（EP4R），配体来自含约 6 亿分子的 ZINC15 库；并沿用原数据集的对接参数与配体集（§IV-A2）。性能评测在太湖之光（64 核组）、海洋之光（64 核组与扩展测试）与一台双路 EPYC 9654（192 核 384 线程）三处进行（§IV-B，Table 3）。</p>

<p><strong>分步优化：每一步都算得出账。</strong>在太湖之光 64 核组上对接 30 万分子 × 8 受体（4 个 mPro 构象各两份），原始版要 376.20 核组·时；多网格对齐先砍到 150.72（2.50×）；构象排序合并后 131.94（2.85×）——这一步本身不惊艳，但它把构象平均体积几乎翻倍，喂饱了下一步；早退机制再砍到 88.01（4.27×）；分数缓存收尾，最终 <strong>74.82 核组·时，累计 5.03×</strong>（§V-A，Fig. 10）。</p>

<figure class="swd-fig">
  <img src="/assets/sc25swdock/fig10-stepwise.png" alt="原论文 Fig.10 分步优化性能柱状图" loading="lazy">
  <figcaption>图 2（原论文 Fig. 10）：太湖之光上 30 万分子 × 8 受体任务的分步优化评估。核组·时从原始版 376.20 依次降至 150.72（多网格对齐 2.50×）、131.94（构象排序合并 2.85×）、88.01（早退 4.27×）、74.82（构象分缓存 5.03×）。排序合并单看只有 2.85×，却把构象平均尺寸几乎翻倍，为后两步优化铺了路。<span class="swd-src">图源：Duan et al., SC '25, © ACM（原论文 Fig. 10），中文说明由本文整理。</span></figcaption>
</figure>

<p><strong>加速不是拿精度换的。</strong>合并构象后打分结果与原版的一致性偏差约 <strong>1/1000</strong>，来源是合并后构象变大、个别原子略超碰撞阈值却能被同构象内其他有利原子补偿；作者明确说这不算错误——这种宽容反而可能放过原版会误杀的潜在活性分子（§V-A，Fig. 11）。在科学验证上：mPro 的 14 个命中位姿与参照构象的 RMSD 全部 < 0.4 Å；NSF3-Mac1、SERT、EP4R 排名前 0.5% 的活性分子（22、11、5 个）位姿 RMSD < 0.5 Å；与实验解析的 PDB 结构对齐后 RMSD < 2.1 Å；区分活性/诱饵的能力（logAUC）与 UCSF DOCK 3.7 的差距 < 25%，质量等效（§IV-A3，Fig. 7、Fig. 8）。</p>

<p><strong>可移植性：同一份代码跑三种机器。</strong>30 万分子 × 8 受体的同一任务：太湖之光上 SWDOCKP2 用 1.17 小时，比 SWDOCK 的 5.88 小时快 5 倍；AMD 双路 EPYC 上 1.14 小时，比 UCSF DOCK 3.7 的 25.00 小时快 <strong>21.87 倍</strong>；海洋之光 64 核组上更是只要 <strong>0.39 小时</strong>（§V-B，Fig. 12）。</p>

<figure class="swd-fig">
  <img src="/assets/sc25swdock/fig12-portability.png" alt="原论文 Fig.12 三平台性能可移植性对比" loading="lazy">
  <figcaption>图 3（原论文 Fig. 12）：同一任务（30 万配体 × 8 受体）在三种平台上的墙钟时间。SWDOCKP2（蓝）在太湖之光 64 核组上比 SWDOCK（橙）快 5 倍（5.88→1.17 h），在 AMD 双路 EPYC 上比 UCSF DOCK 3.7（绿）快 21.9 倍（25.00→1.14 h），在海洋之光 64 核组上仅用 0.39 h。<span class="swd-src">图源：Duan et al., SC '25, © ACM（原论文 Fig. 12），中文说明由本文整理。</span></figcaption>
</figure>

<div class="swd-tbl">
<table>
  <thead>
    <tr><th>平台</th><th>基线耗时</th><th>SWDOCKP2 耗时</th><th>加速比</th></tr>
  </thead>
  <tbody>
    <tr><td>太湖之光 64 核组</td><td>SWDOCK 5.88 h</td><td>1.17 h</td><td>5.0×</td></tr>
    <tr><td>AMD 双路 EPYC 9654（384 线程）</td><td>UCSF DOCK 3.7 25.00 h</td><td>1.14 h</td><td>21.87×</td></tr>
    <tr><td>海洋之光 64 核组</td><td>—</td><td>0.39 h</td><td>—</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §V-B 与 Fig. 12（任务均为 30 万配体 × 8 受体）。</p>
</div>

<p><strong>扩展性：吞吐优先的度量方式。</strong>对接是高吞吐负载，论文不用传统的强/弱扩展，而是固定跑 10 分钟、数处理了多少构象层级（§V-C）。结果一路从 1K 进程的 0.08 M层级/s，爬到 <strong>60 万进程的 12.66 M层级/s，扩展效率仍有 94%</strong>（Fig. 13）；LWPF 硬件计数器给出的实测性能为 <strong>6.8 PFLOPS</strong>——考虑到对接是访存受限负载，这个算力水平相当合理（§V-C）。落到头条数字上：海洋之光 60 万核组一天对接 <strong>2440 亿配体、1.1 万亿构象层级</strong>（8 受体），即 1.9 万亿配体-受体对；全机 39M 核的产能下，这一吞吐相比此前最优实现整体快 <strong>10 倍</strong>（Abstract、§I）。</p>

<figure class="swd-fig">
  <img src="/assets/sc25swdock/fig13-scalability.png" alt="原论文 Fig.13 扩展性评估折线图" loading="lazy">
  <figcaption>图 4（原论文 Fig. 13）：SWDOCKP2 在海洋之光上的扩展性。横轴为进程数（1K→600K，对数坐标），纵轴为每秒处理的构象层级（百万）。数据点上方为实测吞吐、右侧为扩展效率：600K 进程时达到 12.66 M层级/s、94% 效率，全程几乎线性。<span class="swd-src">图源：Duan et al., SC '25, © ACM（原论文 Fig. 13），中文说明由本文整理。</span></figcaption>
</figure>

<p>作者在结论里还画了一张更大的饼：人类蛋白质组有 20,421 个蛋白，其中只有 704 个有已批准的小分子药物（§VI）。用 SWDOCKP2 对 50 亿小分子 × 全蛋白质组做一遍对接，将产出 <strong>10¹³ 量级的预测蛋白-配体相互作用数据集</strong>——这将成为公开可得的同类最大资源，直接喂给配体预测、生成化学与 AI 药物发现的下游模型（§VI、Abstract）。</p>

<h2 id="swd-end">小结</h2>

<p>SWDOCKP2 的贡献可以分成三层：配体侧用"排序合并 + 早退 + 缓存"把构象库冗余砍掉一半；受体侧用 4D 网格融合把多靶点对接的访存块对齐到硬件事务粒度；系统侧用 AthreadS 把神威专属优化变成跨平台可移植资产。三层叠加，在海洋之光上实现了单日 1.9 万亿配体-受体对的对接吞吐，同时把同一套优化带到双路 EPYC 上碾压原版 21.87 倍。</p>

<p>局限也要说清楚：激进的剪枝策略对富集后的活性分子排序有轻微影响（作者认为方向偏正向）；6.8 PFLOPS 的算力利用率受限于访存瓶颈；可移植性的验证目前主要停在单节点 x86 服务器，多节点通用平台的扩展性尚待检验；"10¹³ 数据集"目前还只是规划中的愿景。但对超算药物发现这条线来说，这篇工作把"单靶点纪录"升级成了"多靶点、可移植的万亿级框架"，意义已经足够扎实。</p>

<h2 id="swd-authors">作者与团队</h2>

<p>论文共 14 位作者。第一作者 <strong>Xiaohui Duan</strong>（山东大学、国家超算无锡中心）、<strong>Cheng Shen</strong>（清华大学、国家超算无锡中心）与 <strong>Gaowei Chen</strong>（北京生命科学研究所 NIBS）为共同第一作者（论文标注贡献等同）；通讯作者为 <strong>Weiguo Liu</strong>（山东大学、国家超算无锡中心）、<strong>Niu Huang</strong>（NIBS、清华大学）与 <strong>Guangwen Yang</strong>（清华大学、国家超算无锡中心）。其余作者来自 NIBS、山东大学、清华大学与上海科技大学（作者中文译名以拼音为准）。本文工作受国家自然科学基金资助（Grant No. 62472254，见论文致谢）。</p>

<h2 id="swd-ref">参考资料</h2>

<ol>
  <li>Xiaohui Duan, Cheng Shen, Gaowei Chen, et al. <em>Trillion Ligands per Day: Performance-Portable Virtual Screening via Compound Database Optimization and Multi-Target Docking</em>. SC '25, St. Louis, MO, USA, 2025. ACM. https://doi.org/10.1145/3712285.3759833</li>
  <li>论文可复现性工件（x86 版 SWDOCKP2 编译与示例，见论文附录）：https://github.com/hnlab/SWDOCKP2_example</li>
  <li>Kai Xu, et al. <em>Redesigning and Optimizing UCSF DOCK3.7 on Sunway TaihuLight</em>. IEEE TPDS, 2022. https://doi.org/10.1109/TPDS.2022.3194916</li>
</ol>
