---
title: "SC26 论文解读：ORCA——万核 BSP 应用的常开可转向观测系统"
date: 2026-12-08T13:30
slug: orca-steerable-observability
categories: [论文研读]
tags: [可观测性, 性能分析, BSP, 高性能计算, 性能波动, 分布式追踪, 原位分析]
description: "把同步当作一致性边界：ORCA 用时间步数据帧 + 原位 SQL + 时间步一致控制，把万核 BSP 的追踪开销压到 2%，查询加速 7275 倍，数月难解的性能异常 27 分钟定位。"
---

块同步并行（BSP）撑起了科学模拟与大模型训练这两类最吃算力的负载，但它们也是最脆弱的一类：数万处理器锁步执行，一个 straggler（掉队进程）就能在每次同步点把全集群的进度卡住。CMU 与洛斯阿拉莫斯国家实验室的这篇 SC26 论文提出了 ORCA——一个面向 BSP 应用的常开、可转向观测系统，它把"同步"从性能问题的根源变成观测与干预的天然抓手：追踪开销压到约 2%（同类工具 56–81%），离线查询最快加速 7275 倍，原位数据削减最高 99.999%，而一个此前让作者团队排查了数月的性能异常，被一个 LLM 智能体在 27 分钟内定位。

<!-- more -->

<style>
  .post-body .sc023-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc023-tbl { overflow-x: auto; }

  .sc023-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc023-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc023-notice::before { color: #d9a545; } }
  .sc023-notice p { margin: 0.35rem 0; }

  .sc023-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc023-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc023-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc023-toc li { margin: 0.15rem 0; }
  .sc023-toc a { color: var(--accent); text-decoration: none; }

  .sc023-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc023-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc023-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc023-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc023-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; word-break: keep-all; }

  .sc023-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc023-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc023-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc023-fig .sc023-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc023-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc023-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc023-key::before { color: var(--accent); } }
  .sc023-key p { margin: 0.3rem 0; }

  .sc023-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc023-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc023-school p { margin: 0.3rem 0; }

  .sc023-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc023-tbl td {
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

<section class="sc023-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>ORCA: Steerable Observability for Bulk-Synchronous Parallel Applications</em>（Ankush Jain、Sheng Jiang、Charles D. Cranor 等，卡内基梅隆大学与洛斯阿拉莫斯国家实验室，SC ’26；中文可译《ORCA：面向块同步并行应用的可转向观测》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc023-toc">
  <ol>
    <li><a href="#sc023-bg">观测难题</a></li>
    <li><a href="#sc023-design">系统设计与方法</a></li>
    <li><a href="#sc023-demo">能力演示</a></li>
    <li><a href="#sc023-limit">局限与代价</a></li>
    <li><a href="#sc023-end">小结</a></li>
    <li><a href="#sc023-authors">作者与团队</a></li>
    <li><a href="#sc023-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc023-stats">
  <div class="sc023-stat"><b>≈2%</b><span>常开追踪开销（对比 <span style="white-space:nowrap">56–81%</span>）</span></div>
  <div class="sc023-stat"><b>7275×</b><span>离线查询最快加速</span></div>
  <div class="sc023-stat"><b>99.999%</b><span>原位数据削减（源端）</span></div>
  <div class="sc023-stat"><b>27 分钟</b><span>数月难解异常的智能体定位</span></div>
  <div class="sc023-stat"><b>44×</b><span>trace 体积最大缩减</span></div>
  <div class="sc023-stat"><b>144×</b><span>回归基线后的数据量削减</span></div>
</div>

<h2 id="sc023-bg">一、观测难题：为什么万核 BSP 的性能问题如此难查</h2>

<p>BSP（块同步并行）是科学计算与大模型训练共同依赖的执行范式：作业被切成一连串的"时间步"（timestep），每个时间步内部各进程各自计算，步与步之间用一次全局同步（collective，如 barrier、allreduce）来对齐。这套范式简单而强大，却让系统变得异乎寻常地脆弱——在数万处理器的规模上，锁步执行意味着只要有一个 straggler 掉队，就会在每个同步点阻塞全集群的进度（§I）。而随着大模型训练把 BSP 一路推向 10 万 GPU 的规模 [2]，未被诊断出的性能病灶所累积的经济代价，已经变得难以承受。</p>

<p>麻烦之处在于，这些病灶的根源高度依赖上下文：负载不均衡、任务重叠不佳、硬件差异、调参引入的波动……它们随集群、负载与规模的不同而千差万别 [4–22]（§I）。传统观测手段在这里集体失语。论文把现有工具分成了几类逐一剖析（§II-B）：<strong>监控</strong>（Prometheus、LDMS）周期性地采集 CPU 利用率等固定指标，只能覆盖"已知的未知"（known unknowns），几乎没有承载工作负载结构的能力；<strong>剖析与追踪</strong>（TAU、Score-P、Kineto）能抓到细粒度的事件，却天生是事后（post hoc）的——它们无法对长跑作业提供常开可见性，而且在缺乏实时反馈引导采集的情况下，会同时"过度采集"与"采集不足"：既记录了每一个 MPI_Wait，又无法说清到底是异常 MPI_Wait 内部的哪个子函数导致了延迟尖峰；<strong>DataFrame 分析</strong>（Caliper、DFTracer、PyTorch HTA）虽然把 Pandas/Dask 搬进了追踪，却要支付昂贵的 ETL（抽取-转换-加载）成本，其工作集随"进程数 × 时间步数"线性膨胀。</p>

<p>作者此前一项关于 AMR（自适应网格细化）代码负载放置的研究 [8]，把这种结构性缺陷暴露得最彻底。原论文 Fig. 1 是其中的一个病理案例：一个波动的 MPI_Wait 恰好出现在 MPI_Allgather 之前，于是在聚合遥测里，它被误判成了 collective 通信成本升高；只有把同一时间步内<strong>所有 rank 的数据拼在一起</strong>做 rank 级检查，才能看清真正的元凶。论文坦言，在那项研究里，隔离若干性能伪迹的根因花了<strong>数月</strong>，而修复通常只要几天（§I）——"看得见却查不到"的反馈闭环，才是瓶颈所在。</p>

<p>作者由此点出一个关键类比：分布式追踪在微服务领域的演进 [30–32] 提供了一条可借鉴的路径——在那里，追踪通过为请求建立因果关系，让尾延迟得以被持续监控并归因到具体服务；而在 BSP 中，因果恰恰是由同步"诱导"出来的：性能异常会以阻塞 collective 的 straggler 形式显现。同步本身既制造了问题，也创造了观测与干预的天然窗口（§I）。这正是 ORCA 的出发点——不是再写一个更快的追踪器，而是为 BSP 负载补上一块缺失的通用观测基座。</p>

<h2 id="sc023-design">二、系统设计与方法：把"同步"变成一致性边界</h2>

<p>ORCA（Observability with Real-time Control and Aggregation）的设计有一个贯穿始终的洞见：<strong>把同步当作最基本的时序一致性边界</strong>。因为同步把 BSP 执行切分成彼此因果独立的窗口，于是每个时间步天然就是一个独立的分析单元（§I）。围绕这个洞见，ORCA 搭建了一个三层树状覆盖网络（TBON，tree-based overlay network）：叶子是应用进程（MPI rank），中间是聚合器（AGG，scale-out 层），根是控制器（CTL）；CTL 与 AGG 跑在 MPI 域之外的专用节点上，通过 fabric 上的 RPC 与应用通信（§IV，Fig. 2）。</p>

<figure class="sc023-fig">
  <img src="/assets/sc26comm/023/fig02-arch.png" alt="原论文 Fig.2 ORCA 系统架构" loading="lazy">
  <figcaption>图 1（原论文 Fig. 2）：ORCA 的三层 TBON 架构。应用 rank（MPI）在叶子层，中间是聚合器（AGG），根是控制器（CTL）；遥测以列式"时间步数据帧"的形式产生，在每一层被 SQL 计划算子变换，最终经 Parquet / DuckDB 落盘。它说明：遥测不是被"记录"下来，而是沿着一棵可编程的归约树被"分析"着流动。<span class="sc023-src">图源：Jain et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<p>数据模型是"<strong>时间步数据帧</strong>"（timestep dataframe，§IV-A）：在每个应用定义的时间步边界，各 rank 把本步产生的所有事件刷成一个固定 schema 的 Arrow 数据帧，组成一个"按 rank 分片、但作为单一逻辑单元被分析与落盘"的整体。每个同步窗口被赋予一个单调递增的标识符 swid，于是同一逻辑时间步内连续的同步窗口被归组在一起。传输途中用列式的 Arrow（利于零拷贝与 RDMA 注册内存），落盘用列式的 Parquet——这一"Arrow 在途、Parquet 在库"的组合，直接把传统追踪工作流里最耗时的 ETL 环节消掉了（§IV-A）。作者特别点出一个传统工具的软肋：TAU、Score-P 等产出的 rank-major 布局，会把一个时间步打散到成千上万个按 rank 拆分的日志文件里，事后必须重新关联；ORCA 则以（时间步，rank）为主键组织存储，让布局与 BSP 的因果结构对齐。</p>

<p>传输层（§IV-B）是为 RDMA fabric 优化的异步管道：接收方驱动（receiver-driven）、incast 优化，避免同步推送，并把数据搬移与应用执行重叠；聚合器以受控并发发起 RDMA GET，防止 NIC 资源耗尽导致的吞吐坍塌。分析层是 <strong>OrcaFlow</strong>（§IV-C，Fig. 3）：一个基于 Apache DataFusion 的 SQL 编程接口，把 TBON 变成一个可编程的归约树。每个 flow 被编译成各层的"层计划"（tier plan），规划器会自动把降数据量的算子（selection、projection、partial aggregation）<strong>尽可能下推到靠近源头的 MPI 层</strong>——大部分无关遥测在源头就被丢弃，只有真正需要的信息才继续向上流动；跨分片的 join 这类操作才落到根节点 CTL 上执行。</p>

<p>控制面（§IV-D，Fig. 4）补齐了从"看见"到"动手"的闭环。ORCA 用一套 <strong>TS2PC</strong>（timestep-linked two-phase commit，时间步链接的两阶段提交）协议，让干预命令——新增 flow、安装探针、修改参数——能在<strong>所有 rank 的同一时间步原子地生效</strong>。命令针对一个未来的时间步 T<sub>cmd</sub> = T<sub>app</sub> + Δ 提出，Δ 是自动学习的投机余量；rank 若尚未越过 T<sub>cmd</sub> 就投票提交并在该步之前应用，若已越过则投票中止、控制器自动加大 Δ 重试，若已 prepare 但未收到决议则短暂停顿以保证正确性。实现上，ORCA 约 4 万行代码（80% C++、20% Rust），经 Mercury RPC 走 libfabric，应用侧靠 OrcaClient shim 的 PostTimestepAdvance() 钩子激活，目前自带 MPI 与 Kokkos 两类 collector（§V）。</p>

<h2 id="sc023-demo">三、能力演示：真实 AMR 代码上的三组数字</h2>

<p>评估在真实的 AMR 代码上展开：来自 Parthenon / Phoebus 框架的 Sedov 三维冲击波算例，512–4096 CPU rank、每节点 16 rank，跑在 600 节点的 QLogic TrueScale fabric 集群上，每 1024 rank 配一个聚合器节点、外加一个控制器节点，统一 2000 个时间步、三次取平均（§VI）。作者强调这套环境刻意制造了"最严苛"的观测负载：CPU 代码让每一拍开销都直接暴露为运行时间、legacy fabric 没有 QoS 支持迫使 ORCA 走非原生的 verbs 接口、代码的多重通信模式使其对抖动高度敏感。</p>

<p>第一组数字回答"常开追踪到底贵不贵"（§VI-A1，Fig. 5）：ORCA 在所有规模、所有 profile 下保持 <strong>0.8–2%</strong> 的运行开销，而 TAU 与 DFTracer 从 512 rank 时的 18–20% 一路恶化到 4096 rank 时的 <span style="white-space:nowrap"><strong>56–81%</strong></span>。在 4096 rank 下，这 2% 的代价换来的是 1.8 GB/s 的遥测吞吐（308 秒内 550 GB 上线、压缩后 111 GB）；轻量 profile 与详细 profile 之间开销只差 0.4%，数据量却差 200 倍（524 MB vs <span style="white-space:nowrap">111 GB</span>）——这归功于 Arrow 的序列化效率与 TBON 优化的 RDMA 传输。</p>

<figure class="sc023-fig">
  <a href="/assets/sc26comm/023/fig05-overhead.png" target="_blank" rel="noopener"><img src="/assets/sc26comm/023/fig05-overhead.png" alt="原论文 Fig.5 运行开销对比" loading="lazy"></a>
  <figcaption>图 2（原论文 Fig. 5）：详细追踪 profile 在 512–4096 rank 下的运行开销对比。ORCA 保持 0.8–2%（额外的 minimal profile 显示常开开销），TAU 与 DFTracer 则从 512 rank 的 18–20% 恶化到 4096 rank 的 56–81%（* 表示由 200 时间步外推）。它说明：常开观测在 ORCA 这里是可行的，而在传统追踪器那里会随规模失控。<span class="sc023-src">图源：Jain et al., SC ’26, © IEEE（原论文 Fig. 5），中文说明由本文整理。</span><span class="sc023-src">本图为宽幅柱状图，点击图片可查看原始尺寸大图。</span></figcaption>
</figure>

<p>第二组数字关于存储与查询（§VI-A2/A3，Fig. 6、7）。因为采用 Parquet 列式布局 + 字典编码 + Snappy 压缩，并且把"派生事件"从采集里剥离、交给 OrcaFlow 现算，ORCA 的 trace 比其他格式小 <strong>3.6–44 倍</strong>（对比 TAU 小 3.6–3.8 倍、对比 Caliper 小至 44.3 倍），每记录约 10 字节，而其他工具即便采集配置相同也会多吐出 2.5–3.3 倍的记录数。在离线查询上，ORCA 的查询在几百毫秒内完成，比 DFTracer 和 Caliper 快 3–4 个数量级，最快 <strong>7275 倍</strong>——因为明文格式的性能瓶颈在"解析"而非"计算"，整个 trace 都得先被解析加载成 DataFrame，而 Parquet 的列式布局直接做到零 ETL。一个清醒的对照实验（§VI-A4，Fig. 8）也划出了代价边界：若给 DFTracer 开 gzip 压缩，它的 trace 会从 ORCA 的 12.2 倍缩到 1.6 倍，但开销从 18% 飙到 504%；若把 ORCA 的传输从 verbs 换成 TCP，开销也会从 1–2% 涨到 45–55%——专用聚合节点 + RDMA，才是低开销的前提。</p>

<figure class="sc023-fig">
  <img src="/assets/sc26comm/023/fig07-query.png" alt="原论文 Fig.7 事后查询延迟对比" loading="lazy">
  <figcaption>图 3（原论文 Fig. 7）：20 个时间步上的事后查询延迟对比，三个查询（Outlier Waits / Outlier Collectives / Timestamp Range）从简单到复杂。ORCA 的查询在 O(100 ms) 内完成，比 DFTracer 与 Caliper 快 3–4 个数量级（标 2820×–4694× 等倍率），且差距随规模扩大。它说明：明文格式的性能被"解析"而非"计算"卡死，Parquet 的列式布局让查询零 ETL。<span class="sc023-src">图源：Jain et al., SC ’26, © IEEE（原论文 Fig. 7），中文说明由本文整理。</span></figcaption>
</figure>

<p>第三组数字最有故事性。原位分析（§VI-B，Fig. 9）让算子下推把 MPI 层的数据移动削减 <span style="white-space:nowrap"><strong>98.5–99.999%</strong></span>，而所有 flow 的开销都压在 2% 以内——换言之，只有"故事"（materialized view）离开 fabric，原始数据几乎全部就地消化。在此基础上，作者用一个 LLM 智能体（Claude Code，<span style="white-space:nowrap">Opus 4.5</span>）端到端演练了"可转向"闭环（§VI-C，Fig. 10）：让它只盯着 collective 统计，发现离群点后再逐步安装更细的 Kokkos / MPI flow。结果是，智能体在 <strong>27 分钟</strong>内把这个此前花了数月才定位的 4096-rank AMR 异常追到了根因——AMR 重分布里一次 map.clear() 触发的缓冲区析构函数中的 MPI_Wait——并在回归基线监控后把数据量削减了 <strong>144 倍</strong>。</p>

<figure class="sc023-fig">
  <img src="/assets/sc26comm/023/fig10-agentic.png" alt="原论文 Fig.10 智能体调试时间线" loading="lazy">
  <figcaption>图 4（原论文 Fig. 10）：一次智能体调试会话的可视化转录。上排是用户与 LLM 的交互，下排是每个时间步的事件量。LLM 从高层指标起步，随假设演进逐步安装更细的 flow，最终在 27 分钟内复现了此前数月的人工排查（root cause 指向 map.clear() 引发的缓冲区析构 MPI_Wait），回归基线后数据量削减 144 倍。它说明：可转向采集 + 原位分析能把"数月级"的调查压缩到"分钟级"。<span class="sc023-src">图源：Jain et al., SC ’26, © IEEE（原论文 Fig. 10），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc023-limit">四、局限与代价：这块基座今天还欠什么</h2>

<p>ORCA 的收益不是免费的，作者也把边界交代得相当诚实。最直观的代价是<strong>额外资源与专用传输</strong>：每 1024 rank 需要一台聚合器、外加一台控制器，而且低开销高度依赖 RDMA——一旦退回 TCP，开销就从 1–2% 涨到 45–55%（§VI-A4，Fig. 8b）；在缺乏 QoS 的 legacy fabric 上，ORCA 甚至不得不走非原生的 verbs 接口来避免扰动（§VI）。</p>

<p>其次是<strong>集成的侵入性</strong>。要享受完整能力，应用需要链接 OrcaClient shim 并在每个时间步调用 PostTimestepAdvance() 钩子（不 preload 时这些钩子退化为 no-op，§V-A）；目前开箱即用的 collector 只有 MPI 与 Kokkos 两类，其他层（如 fabric 内部、更多编程模型）要么靠客户端自定义 collector，要么依赖 eBPF/DynInst 这类动态插桩去扩展。作者也承认，那次智能体调试之所以顺畅，部分依赖了代码里<strong>预先存在的注解</strong>；动态插桩能把同样的反馈闭环推进到 MPI 与 fabric 层，但在当前实现里尚属展望（§VI-C）。</p>

<p>在系统模型层面还有几处限制：跨分片的 join 必须在 CTL 单节点完成，这是过滤与预聚合之后"残余工作"才划算的设计（§IV-C）；为保证命令不乱序，控制面同一时刻只允许<strong>一个事务在途</strong>（单事务可打包多条命令，§V-B）；而多租户环境下运行时栈里"操作者-用户"的归属边界划分，被作者明确列为超出本文范围的问题（Table II 注）。</p>

<p>最后是<strong>评估的覆盖面</strong>。全部实测建立在一个 CPU-only 的 AMR 代码之上，GPU 与大模型训练场景（NCCL、数据/张量/专家并行的层次化 collective 域、对模型状态本身的下推分析）主要在讨论章节里论证其适用性（§VII-B），并未给出实测数字——作者自己也说，GPU 代码对传输开销的容忍度更高，但那是"留待验证"而非"已经证明"。对于想拿 ORCA 直接套用在自家 GPU 训练集群上的读者，这一点值得在采纳时打上折扣。</p>

<div class="sc023-key"><p>一句话记住：ORCA 没有发明新的观测手段，而是把 BSP 与生俱来的"同步"重新定义为观测与干预的一致性边界，并用"时间步数据帧 + 列式存储 + 原位 SQL + 时间步一致控制"四条腿，把"事后英雄式排查"改造成"运行中随时转向"的常开能力。英雄跑的后面，不必再跟一场英雄式的分析。</p></div>

<h2 id="sc023-end">小结</h2>

<p>这篇论文的价值，在于它戳中了一个长期被 HPC 社区默认接受的矛盾：性能问题越来越贵，观测反馈却越来越慢。传统追踪工具被困在"先全量采集、再昂贵 ETL、再事后分析"的范式里，注定无法支撑常开可见性与实时干预；ORCA 通过把分析下推到源头、把同步当成一致性边界，用一组漂亮的数字（2% 开销、7275 倍查询加速、99.999% 数据削减、27 分钟定位）证明了另一条路是走得通的。</p>

<p>它更大的野心藏在讨论章节里：ORCA 不只做观测，而是被表述为一个树形的 MapReduce 变体、一个通用的流式与原位分析模型——观测只是它的第一个应用。同步作为语义接口、Arrow-DLPack 互操作、Iceberg/Delta 这类开放表格式的元数据层，共同指向一张横跨"原位分析—观测—事后分析"的统一科学数据平台蓝图。当然，蓝图与落地之间还隔着 GPU 实测、动态插桩、多租户边界这些未竟之题；但至少这一次，"可转向观测"从一个口号变成了一套有具体机制、有实测数字支撑的系统。</p>

<h2 id="sc023-authors">作者与团队</h2>

<p>论文由卡内基梅隆大学（CMU）与洛斯阿拉莫斯国家实验室（LANL）联合完成，共 7 位作者。署名顺序依次为：<strong>Ankush Jain</strong>、<strong>Sheng Jiang</strong>、<strong>Charles D. Cranor</strong>（以上 CMU）、<strong>Qing Zheng</strong>、<strong>Brian Atkinson</strong>（LANL）、<strong>George Amvrosiadis</strong>（CMU）、<strong>Gary A. Grider</strong>（LANL）。论文致谢提到这项工作获得 PDL Consortium 多家成员公司的支持，稿件编号 LA-UR-26-27392（以上单位信息均据论文作者页与致谢）。</p>

<h2 id="sc023-ref">参考资料</h2>

<ol>
  <li>Jain, A., Jiang, S., Cranor, C. D., Zheng, Q., Atkinson, B., Amvrosiadis, G., &amp; Grider, G. A. <em>ORCA: Steerable Observability for Bulk-Synchronous Parallel Applications</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>ORCA 开源仓库（orca-umbrella）：https://github.com/pdlfs/orca-umbrella</li>
  <li>论文可复现性工件（Zenodo）：https://doi.org/10.5281/zenodo.22090146</li>
</ol>
