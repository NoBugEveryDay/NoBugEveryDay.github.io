---
title: "SC26 论文解读：一份以作业为中心的 Frontier 遥测数据集"
date: 2026-12-08T13:45
slug: frontier-job-telemetry-dataset
categories: [论文研读]
tags: [数据集, 遥测, Frontier, 高性能计算, 运维, 能耗, 作业调度, 匿名化]
description: "统一调度记录与节点遥测的 Frontier 数据集：152,400 个作业、570 GB 遥测，覆盖功率、温度与 Slingshot 网络，服务运维、能耗与异常检测研究。"
---

超算的性能、功耗与散热，最终都由跑在上面的作业塑造，可长期以来，调度器里的作业记录与节点上的遥测数据各走各的：一条功率曲线、一列温度读数，若不知道它属于哪个作业、跑在哪些节点、跑了多久，就只是一堆无标签的时间序列。美国橡树岭国家实验室（ORNL）这篇 SC26 论文，把 exascale 级超算 Frontier 的作业记录与节点级功率、温度、Slingshot 网络遥测首次对齐成一份公开数据集：152,400 个作业、135 个采样日、约 570 GB 遥测，覆盖 2024–2025 两年运行。它同时保留清洗前后的两种版本，并对用户与项目做了匿名化处理，为工作负载表征、能耗优化与异常检测研究提供了一条可复现的公共基线。

<!-- more -->

<style>
  .post-body .sc024-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc024-tbl { overflow-x: auto; }

  .sc024-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc024-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc024-notice::before { color: #d9a545; } }
  .sc024-notice p { margin: 0.35rem 0; }

  .sc024-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc024-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc024-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc024-toc li { margin: 0.15rem 0; }
  .sc024-toc a { color: var(--accent); text-decoration: none; }

  .sc024-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc024-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc024-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc024-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc024-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; word-break: keep-all; }

  .sc024-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc024-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc024-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc024-fig .sc024-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc024-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc024-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc024-key::before { color: var(--accent); } }
  .sc024-key p { margin: 0.3rem 0; }

  .sc024-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc024-tbl td {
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

<section class="sc024-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>Constructing a Job-Centric Frontier Telemetry Dataset to Accelerate HPC Operations, Systems, and Energy Research</em>（Leah Huk、Rachel Palumbo、Woong Shin 等，Oak Ridge National Laboratory，SC ’26；中文可译《构建一份以作业为中心的 Frontier 遥测数据集，加速 HPC 运维、系统与能耗研究》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc024-toc">
  <ol>
    <li><a href="#sc024-bg">空白与动机</a></li>
    <li><a href="#sc024-method">数据集构建方法</a></li>
    <li><a href="#sc024-content">数据集内容与规模</a></li>
    <li><a href="#sc024-use">验证与典型用法</a></li>
    <li><a href="#sc024-end">小结</a></li>
    <li><a href="#sc024-authors">作者与团队</a></li>
    <li><a href="#sc024-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc024-stats">
  <div class="sc024-stat"><b>152,400</b><span>作业数 / 135 个采样日</span></div>
  <div class="sc024-stat"><b>570 GB</b><span>遥测总量 / 118 万文件</span></div>
  <div class="sc024-stat"><b>6.8% / 17%</b><span>占全量作业 / 占合格候选</span></div>
  <div class="sc024-stat"><b>23,068</b><span>带 Slingshot 网络遥测（≈15%）</span></div>
  <div class="sc024-stat"><b>310 / 37</b><span>覆盖项目数 / 研究领域数</span></div>
  <div class="sc024-stat"><b>9,856</b><span>Frontier 计算节点 / 77 机柜</span></div>
</div>

<h2 id="sc024-bg">一、空白与动机：为什么“作业级”遥测如此稀缺</h2>

<p>对一台 HPC 系统做任何有意义的分析——诊断性能问题、管理容量、发现异常负载、理解应用如何与硬件互动——都绕不开一件事：把工作负载的执行与系统行为关联起来（§I）。可现实是，节点遥测数据与作业调度记录通常是两条并行的线：前者按节点、按时间序列采集存储，后者按作业记录归档，二者很少被打通。作者在摘要里就点破这个症结：<strong>节点遥测与调度器记录是“孤立采集、孤立分析”的，而应用识别还需要额外的定向努力</strong>。</p>

<p>为什么这类数据迟迟没能公开？作者梳理了三点原因（§I）。首先是<span style="white-space:nowrap">运营与组织的敏感性</span>：当遥测数据关联到具体用户、账号域乃至科研提案时，隐私与安全政策会成为公开的拦路虎。Patki 等人 [3] 就记录过 Summit 与 Sierra 因隐私政策无法公开运营数据；Borghesi 等人 [4] 释出的 CINECA Marconi100 约 49.9 TB 监控数据，为了绕开这个问题，只能按<span style="white-space:nowrap">时间窗口</span>组织、而非按作业组织。其次是<span style="white-space:nowrap">技术难度</span>：在近万台节点、成百上千个传感器的规模上连续采集、清洗并归档，本身就是一个庞大的工程。第三则是现有公开数据的<span style="white-space:nowrap">结构缺陷</span>：Sun 等人 [5] 公布的 Frontier 设施级指标只有 10–15 分钟粒度，没有每节点、每作业的归因。</p>

<p>与本文最接近的先例是富士通 Fugaku 的 F-DATA [6]：它提供了三年、2400 万个作业的作业中心数据，但底层架构是 Arm A64FX，与 Frontier 的 x86 + AMD Instinct 架构完全不同，且不包含每节点的时间序列遥测。换句话说，在 exascale 的 AMD 平台上，此前没有一份“既带作业元数据、又带每节点功率/温度/网络时间序列”的公开数据。</p>

<p>这个空白卡住了好几类研究。应用识别方向，Karimi 等人 [12] 用功率剖面把 6 万多个 Summit 作业分成 119 类，准确率 86%–93%；Jakobsche 等人 [13] 用系统指标指纹在作业开始后的两分钟内以超过 95% 的准确率识别应用——但两者都依赖<span style="white-space:nowrap">作业级遥测</span>，碎片化的时间窗数据集无法提供。数字孪生方向，Brewer 等人 [14] 的 ExaDigiT 框架回放 Frontier 生产遥测时功率预测误差仅 2%–5%，据此识别出每年近 90 万美元的功率转换损耗；Jadhav 与 Liu [15] 的冷却系统数字孪生在仿真中实现了 27.8% 的冷却节能——两者的输入都要求作业级功率与热数据。能耗方向，Shin 等人 [7] 对 Summit 做过全年系统级功率分析，Frontier 上的动态调压调频与功率封顶被估计可带来 8.5% 的节能 [10]，GPU 频率封顶则带来最高 34.7% 的每瓦性能提升 [11]，但把这些结论从“系统平均”细化到“单个作业”，同样需要作业级时间序列。Ott 等人 [16] 调研了 8 个 HPC 站点，把“缺乏标准化数据共享”列为跨设施研究的头号障碍。</p>

<p>正是为了补上这个缺口，作者给出四个贡献（§I）：发布一份含调度信息、温度、功率与网络遥测的 exascale 作业中心数据集；完整记录数据集的设计、采集、清洗与整理流程；用探索性分析展示数据的关键统计并对比全量作业；以及沉淀一套关于跨团队协作、协调与治理的<span style="white-space:nowrap">经验教训</span>。</p>

<h2 id="sc024-method">二、数据集构建方法：对齐、清洗与匿名化的三重工程</h2>

<p>数据集的组织遵循四个设计决策（§II）：以<span style="white-space:nowrap">作业为中心</span>组织、只精选特定作业、同时发布清洗与未清洗两种遥测、并把每个作业打包成自包含目录。其中“以作业为中心”是全文的灵魂——作者强调，HPC 的功率、热与网络测量通常被当作系统级时间序列存储，与产生它们的工作负载脱钩，这种数据“实际上是没有标签的”；而作业信息提供了“情境化的一层”，让一次功率尖峰终于可以被归因到“某个作业在已知节点上跑了一段已知时长”（§II-A）。</p>

<figure class="sc024-fig">
  <img src="/assets/sc26comm/024/fig02-platform.png" alt="原论文 Fig.2 数据平台架构" loading="lazy">
  <figcaption>图 1（原论文 Fig. 2）：OLCF Analytics &amp; Monitoring 团队的数据平台架构。HPCM 遥测经 Kafka Connect 镜像、增强与过滤后，与调度器数据一起流入 STREAM（Kafka），再分别路由到 DELTA（Druid）做短期查询、归档到 OCEAN（MinIO）。这张图解释了“作业记录”与“节点遥测”最终在哪里被对齐与取用。<span class="sc024-src">图源：Huk et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<p>数据的物理来源是 HPE Performance Cluster Manager（HPCM），它从 Frontier 的计算节点、部件以及 Slingshot 互连交换机采集带内与带外的瞬时遥测（§III）。Frontier 共 9,856 个计算节点、分布在 77 个机柜，且<strong>不做节点共享</strong>——这大大简化了把作业与特定节点遥测挂钩的工作（§III）。每个 AMD 计算刀片上有两个节点，每个节点含一颗 AMD “Trento” CPU 与四颗 AMD “Instinct” MI250X GPU；每颗 GPU 又含两个图形计算单元（GCD）与 128 GiB 高带宽内存，因此系统层面每个节点可见 8 个 GPU 处理器（§III）。遥测频率并不统一：节点/CPU/GPU 功率由电压调节器（VR）采样，分别每 2 秒与 15 秒一次；CPU 与各 GCD 的温度每 60 秒一次；网络端口指标每 60 秒一次；GPU 内存利用率每 60 秒一次（§III）。调度器元数据则来自 Slurm 的两条路径——作业完成时的 Kafka 插件与一个定时的 <code>scontrol show</code> 抓取脚本（§III）。</p>

<p>“选哪些作业”是一门精细活（§II-B、§II-D）。团队并非把所有作业的遥测都放出来，而是每个月选出 5–7 个采样日，并有意偏向“leadership-class”作业——即占用整机 20% 以上节点的作业，因为它们研究价值最高。选日采用打分制：占用 20%–40% 节点的作业记 1 分，占用超过 90% 的记 5 分；每日总分决定日期排序，取前 10 名构成候选池，再从所有可能的日期组合里挑出“总分最高、同时项目多样性最大”的那组。选定的日子里，作业还要过两道过滤：运行时长至少 70 秒（保证每个时间桶至少能报一次测量）；Slurm 结束状态必须是 COMPLETED、CANCELLED 或 TIMEOUT，且 CANCELLED 作业必须跑满 180 秒——以排除那些用户一开局就发现问题、随即终止的无效运行（§II-D）。</p>

<figure class="sc024-fig">
  <img src="/assets/sc26comm/024/fig01-selection.png" alt="原论文 Fig.1 日期选择流程示例" loading="lazy">
  <figcaption>图 2（原论文 Fig. 1）：2024 年 4 月的采样日选择示例。(a) 每日 leadership-class 作业数按占用机器比例分类；(b) 对应的项目类型分布，颜色代表不同研究子学科，红色星号标出候选采样日。它直观展示了“总分最大化 + 项目多样性最大化”的选日逻辑。<span class="sc024-src">图源：Huk et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span></figcaption>
</figure>

<p>遥测的采集与清洗是工程量最大的部分（§IV）。OCEAN 里的归档脚本每 5 分钟把遥测固化成压缩的 parquet 文件，一年 Frontier 运行大约产生 21 万个文件、约 40 TB（§IV-B）。团队用 Polars 做内存高效的 ETL、用 Dask 并行化那些“尴尬并行”的步骤，并采用“in-situ 扫描 + 采集”策略，只抽取与作业相关的节点、时间窗与列，避免整批搬运几十 TB 数据（§IV-B）。</p>

<p>清洗的核心是一个插值选择问题（§IV-C）。作者明确指出，三次样条（cubic spline）插值对功率与热遥测是“不合适的”：它对分段间二阶导数的连续约束会让插值在间隙处过冲、在陡峭边缘附近振荡；而 PCHIP（分段三次 Hermite 插值多项式）恰好避免了这些伪影，能保住信号的陡升陡降。对于更宽的间隙，团队改用“均值形状函数”来约束插值形状。同时，数据会先做物理合理性过滤：温度低于 20°C、高于 120°C 的值，以及超出 20–310 W（CPU）、50–615 W（GPU）、300–3200 W（节点）范围的功率值，会在未清洗版本中保留、但在清洗前被置空（§IV-C）。值得一提的是，Slingshot 网络遥测中的 null 值<strong>不做插值或填补</strong>——因为“合法的空闲”与“上游丢包”这两种 null 在观测上无法区分（§IV-C）。</p>

<p>匿名化是让这份数据得以公开的关键一环（§IV-E）。用户与项目 ID 用带密钥的哈希函数处理；原始 Slurm 作业 ID 被丢弃、代之以一个简单行索引；项目前缀用一把随机生成的加密密钥逐个加密映射，并确保结果不含常见英文单词、保持唯一；同一项目下的不同用户再被赋予通用递增编号，从而既保护了“同一用户跨项目”的关系，又保留了“同一项目内作业可关联”的分析价值（§IV-E）。像作业名（job_name）这样看似无害的字段，因为可能被用户塞入个人信息，也被整体删除——作者坦承，用正则表达式穷举所有可能的泄密模式并不现实，最安全的做法就是删掉那些无法可靠脱敏的字段（§IV-E）。</p>

<h2 id="sc024-content">三、数据集内容与规模：两年、15 万作业、570 GB</h2>

<p>最终的数据集包含 <strong>152,400 个 Frontier 作业，来自 2024–2025 年间的 135 个采样日</strong>（§V-A）。把这个数字放进系统整体看：两年里 Frontier 共执行了 2,253,900 个非零运行时长的作业，其中 883,335 个（39%）满足“项目 + 完成状态”的资格要求；也就是说，这份公开数据集相当于<strong>全量作业的约 6.8%</strong>，或<strong>合格候选作业的 17%</strong>，采样时间覆盖合格天数的 18%（§V-A）。其中 Slingshot 互连遥测可用于 23,068 个作业（约占数据集 15%）；数据涵盖 310 个独立项目（超过全部 339 个合格项目的 90%）与 OLCF 全部 37 个研究领域分类（§V-A）。</p>

<figure class="sc024-fig">
  <img src="/assets/sc26comm/024/fig05-size.png" alt="原论文 Fig.5 作业规模与 node-hours 分布" loading="lazy">
  <figcaption>图 3（原论文 Fig. 5）：按作业规模（占用 Frontier 节点比例）分类的作业数量与 node-hours 消耗，(a)(b) 为数据集子群，(c)(d) 为全量作业，纵轴均为对数尺度。小作业数量多，但 leadership-class 作业（≥20% 机器）主导了 node-hours 消耗；数据集有意提高了 leadership-class 作业的占比。<span class="sc024-src">图源：Huk et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span></figcaption>
</figure>

<p>数据的结构设计强调“自包含”与“可复现”（§V-B、§V-C）。每个作业被包成一个目录，内含功率、温度与网络遥测的 parquet 文件，并由一个共享的 Job Information 元数据表（Table I）用 <code>job_idx</code> 把它们串起来。Job Information 表共 26 列，绝大多数直接来自 Slurm 记录：节点数、提交/开始/结束时间、墙钟限制、排队与运行时长、node-hour 消耗、结束状态、退出码、优先级、队列、是否启用 GPU，以及从遥测派生出的峰值功率与平均功率（§V-C，Table I）。物理遥测层面，每个作业有清洗后的功率与温度两个文件、对应的两个数据统计文件，以及三个未清洗的原始文件（节点功率、CPU/GPU 功率、CPU/GPU 温度）；功率文件把不同频率的指标按 1 秒时间戳对齐并前向填充，同时给出按所有节点聚合的 total/min/max/mean 功率列，方便直接做整机或整作业的功率判断（§V-D）。</p>

<p>规模上，遥测总量约 <strong>570 GB</strong>，共 <strong>1,182,150 个文件</strong>，平均每个作业约 3.75 MB；Job Information 元数据文件压缩后仅 39 MB（读入内存约 500 MB、152,400 行 × 26 列）（附录 Table II）。数据集托管在 OLCF 的 Constellation 研究数据仓库，采用 <strong>CC BY-ND 4.0</strong> 许可证，通过 Globus 分发，并配有 DOI（10.13139/OLCF/3013979）与若干 Jupyter Notebook 用于数据探索与图例复现（§V-B）。所有 parquet 文件用 zstd 压缩，读取需要支持 zstd 的库，官方推荐 Polars 或 Pandas（附录）。</p>

<h2 id="sc024-use">四、验证与典型用法：这份数据能回答什么问题</h2>

<p>论文用一组探索性分析来“验收”数据集，也顺带示范了它能支持的研究类型（§VI）。第一条是<span style="white-space:nowrap">作业规模与 node-hours 的错位</span>：无论数据集子群还是全量作业，小作业在数量上都占绝对多数，但真正吃掉机器计算容量的，是那批占用 20% 以上节点的 leadership-class 作业——论文用 node-hours（而非作业数）作为衡量“谁在驱动整机需求”的标尺（§VI-A，Fig. 5）。第二条关于 GPU：在每一个规模类别里，启用 GPU 的作业数量都超过未启用的作业，且差距随规模扩大而愈发明显；GPU 作业也贡献了 node-hours 的大头（§VI-B，Fig. 6）。第三条是排队行为：最长的排队等待并不出现在最大的作业上，而是集中在中间规模的作业——排队延迟不仅由节点数决定，还受优先级分箱老化、回填资格与大块连续节点可用性共同影响（§VI-C，Fig. 7）。</p>

<p>最生动的演示是<span style="white-space:nowrap">功率指纹</span>（§VI-D）。团队挑出四个至少使用 9,000 个节点、峰值至少 2.25 MW 的大作业，画它们随运行时间变化的整机功率曲线。尽管规模相近，四条曲线形态截然不同：有的是一次短暂的高功率爆发后转为较低的持续消耗，有的是一波接一波的平台状脉冲，还有的是延迟过渡到持续且高度波动的功率——说明大作业没有统一的功率模式，每个应用都留下自己特有的、反映其计算阶段与资源利用方式的<span style="white-space:nowrap">功率指纹</span>（§VI-D）。这些指纹既能用于解读整机功率需求，也能用于识别应用行为、评估超大作业对整机的运维影响。</p>

<figure class="sc024-fig">
  <img src="/assets/sc26comm/024/fig08-power.png" alt="原论文 Fig.8 四个大作业功率曲线" loading="lazy">
  <figcaption>图 4（原论文 Fig. 8）：四个 2025 年高功率作业（各至少 9000 节点、峰值 ≥2.25 MW）的总计算功率随运行时间变化曲线，纵轴以兆瓦计。规模相近的作业呈现出迥异的功率剖面，说明大作业各有其“功率指纹”，可用于应用识别与整机运维影响评估。<span class="sc024-src">图源：Huk et al., SC ’26, © IEEE（原论文 Fig. 8），中文说明由本文整理。</span></figcaption>
</figure>

<p>清洗的价值也通过一个具体案例得到量化（§IV-C，Fig. 3）：对一个 2048 节点作业，用未清洗数据与清洗数据分别计算总功率，二者在高负载期相差可达约 80 kW，绝对百分比差平均约 2.5%。这说明在节点多、负载高的大作业上，缺测数据若不处理，会造成对整机功率的系统性低估——而这份数据集同时给出两种版本，让研究者可以自行评估、选择适合自己分析口径的表示（§II-B、§IV-C）。</p>

<p>作者也把未来的扩展方向讲得很清楚（§VII）：一是把网络行为与能耗挂钩，补上网络部件（变电站电压与功率）的能耗数据，回答“一个作业的能耗里有多少属于网络”；二是加入计算性能文件（DDR4 内存与 GPU 处理利用率），超越目前仅用“GPU 内存利用率是否非零”来判断是否启用 GPU 的粗粒度做法；三是配对与采样日重叠的设施级遥测（CDU、冷却塔、机柜级功率），帮助理解作业与系统状态如何相互影响。</p>

<div class="sc024-key"><p>一句话记住：一份遥测数据的价值，取决于它能否被归因到“谁、在哪些节点、跑了多久”产生它。这份数据集把 Frontier 的作业记录与节点级功率/温度/网络遥测对齐，并同步给出清洗前后的版本与匿名化的元数据，为工作负载表征、能耗与异常检测提供了一个可复现的公共基线。</p></div>

<h2 id="sc024-end">小结</h2>

<p>这篇论文的贡献不在于造出什么新算法，而在于补上了 exascale 时代最稀缺的一块基础设施：一份<strong>以作业为中心、可公开、带出处与清洗记录</strong>的生产遥测数据集。它把“作业记录与节点遥测各走各的”这条长期存在的裂缝填平了，并用 15 万作业、两年时间跨度的规模，加上调度器、功率、温度与网络四类数据，为工作负载表征、能耗优化、数字孪生与异常检测等多个方向提供了此前难以获得的原料。</p>

<p>作者同样把边界交代得诚实：数据集只覆盖精选采样日（6.8% 的全量作业），并非全量镜像；GPU 判定只依赖“GPU 内存利用率是否非零”，尚不能刻画 GPU 的实际利用效率；网络遥测的 null 值不做清洗，需要研究者自行判断其语义。这些取舍都是为换取“可公开”这一目标所做的必要妥协，也恰恰是作者在经验教训里反复强调的：把内部可用的运营数据变成可信的公共研究工件，靠的不仅是数据工程，更是跨团队的关系、治理与信任（§VIII）。</p>

<h2 id="sc024-authors">作者与团队</h2>

<p>论文由 <strong>Oak Ridge National Laboratory（ORNL）</strong> 的 7 位作者完成，署名单位均为橡树岭国家实验室下属的 Oak Ridge Leadership Computing Facility（OLCF，Frontier 的运营方）。第一作者为 Leah Huk，其余作者为 Rachel Palumbo、Woong Shin、Ryan Adamson、Tim Osborne、Michael A. Sandoval 与 Corwin Lester。多位作者此前共同参与了 OLCF 的 STREAM 遥测平台 [1] 与《Navigating Exascale Operational Data Analytics》[2] 等工作，说明本文的测量体系与团队长期建设的运营数据基础设施同源（以上单位信息均据论文作者页与致谢）。论文工作由 UT-Battelle, LLC 在 DOE 合同 DE-AC05-00OR22725 下完成。</p>

<h2 id="sc024-ref">参考资料</h2>

<ol>
  <li>Huk, L., Palumbo, R., Shin, W., Adamson, R., Osborne, T., Sandoval, M. A., &amp; Lester, C. <em>Constructing a Job-Centric Frontier Telemetry Dataset to Accelerate HPC Operations, Systems, and Energy Research</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>数据集（Frontier Job-Centric Telemetry Dataset，CC BY-ND 4.0，托管于 OLCF Constellation）：https://doi.org/10.13139/OLCF/3013979</li>
  <li>OLCF Frontier User Guide：https://docs.olcf.ornl.gov/systems/frontier_user_guide.html</li>
</ol>
