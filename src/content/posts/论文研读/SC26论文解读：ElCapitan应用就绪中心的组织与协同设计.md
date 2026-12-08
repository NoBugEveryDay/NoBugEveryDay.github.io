---
title: "SC26 论文解读：El Capitan 应用就绪中心的组织与协同设计"
date: 2026-12-08T14:15
slug: el-capitan-coe-application-readiness
categories: [论文研读]
tags: [El Capitan, 组织设计, 应用就绪, 协同设计, 高性能计算, 应用移植, ROCm, 编译器]
description: "首个国家安全 exascale 系统的应用就绪中心如何组织：8 名 HPE/AMD 工程师支撑 3 个实验室约 20 个应用，三级就绪度、季度 hackathon、300ms→15µs 的内核攻坚。"
---

超算交付的第一天，机器跑不跑得动应用，比机器本身跑多快更致命。El Capitan 是美国首个面向国家安全的 exascale 系统，它背后那个名不见经传的「应用就绪中心」（Center of Excellence，CoE）承担的任务只有一个：让三家国家实验室的约 20 个应用，在机器交付第一天就能用上 AMD Instinct MI300A APU 与 Cray Slingshot 互连，并在之后持续提速。这篇 SC26 论文不晒跑分，而是第一次把这类幕后组织的设计拆开给人看——8 名来自 HPE 与 AMD 的工程师如何撑起 20+ 个应用、18+ 场季度 hackathon 如何撬动约 200 名参与者，以及那些「300 毫秒变 15 微秒」的内核攻坚，究竟是怎么被「组织」出来的。

<!-- more -->

<style>
  .post-body .sc026-tbl table { display: table; width: 100%; max-width: 100%; border-collapse: collapse; }
  .post-body .sc026-tbl { overflow-x: auto; }

  .sc026-notice {
    border-left: 4px solid #c78a2a;
    background: var(--code-bg);
    padding: 0.8rem 1.1rem;
    border-radius: 0 8px 8px 0;
    margin: 1.2rem 0;
    font-size: 0.94rem;
  }
  .sc026-notice::before { content: "声明"; display: block; font-weight: 700; color: #8a5c10; font-size: 0.85rem; margin-bottom: 0.3rem; }
  @media (prefers-color-scheme: dark) { .sc026-notice::before { color: #d9a545; } }
  .sc026-notice p { margin: 0.35rem 0; }

  .sc026-toc {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1.2rem 0;
    background: transparent;
  }
  .sc026-toc::before { content: "目录"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.3rem; }
  .sc026-toc ol { margin: 0.2rem 0 0.2rem 1.2rem; padding: 0; }
  .sc026-toc li { margin: 0.15rem 0; }
  .sc026-toc a { color: var(--accent); text-decoration: none; }

  .sc026-stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.7rem;
    margin: 1.3rem 0;
  }
  @media (min-width: 640px) { .sc026-stats { grid-template-columns: repeat(3, 1fr); } }
  .sc026-stat {
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.6rem 0.7rem;
    text-align: center;
    background: var(--card-bg);
  }
  .sc026-stat b { display: block; font-size: 1.12rem; color: var(--accent); font-variant-numeric: tabular-nums; }
  .sc026-stat span { display: block; font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; word-break: keep-all; }

  .sc026-fig {
    margin: 1.5rem 0;
    background: #ffffff;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.9rem 0.9rem 0.55rem;
    text-align: center;
  }
  .sc026-fig img { max-width: 100%; height: auto; display: block; margin: 0 auto; }
  .sc026-fig figcaption { color: #4c5560; font-size: 0.85rem; line-height: 1.55; margin-top: 0.55rem; text-align: left; }
  .sc026-fig .sc026-src { display: block; color: #6e7681; font-size: 0.78rem; margin-top: 0.3rem; }

  .sc026-key {
    border-left: 4px solid var(--accent);
    background: var(--code-bg);
    padding: 0.7rem 1rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
  }
  .sc026-key::before { content: "✦ 关键点"; display: block; font-weight: 700; color: #1a5fd0; font-size: 0.85rem; margin-bottom: 0.25rem; }
  @media (prefers-color-scheme: dark) { .sc026-key::before { color: var(--accent); } }
  .sc026-key p { margin: 0.3rem 0; }

  .sc026-school {
    border: 1.5px dashed var(--muted);
    border-radius: 8px;
    padding: 0.7rem 1rem;
    margin: 1rem 0;
    background: transparent;
  }
  .sc026-school::before { content: "名词课堂"; display: block; font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-bottom: 0.25rem; }
  .sc026-school p { margin: 0.3rem 0; }

  .sc026-tbl th {
    background: var(--code-bg);
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    text-align: left;
    font-weight: 700;
    white-space: nowrap;
  }
  .sc026-tbl td {
    border: 1px solid var(--border);
    padding: 0.45rem 0.6rem;
    vertical-align: top;
    word-break: keep-all;
    line-break: strict;
  }
  .post-body p { text-wrap: pretty; }
  .post-title { word-break: keep-all; }
  .post-body h2, .post-body section[id] { scroll-margin-top: 80px; }
  @media (prefers-color-scheme: dark) { :root { color-scheme: dark; } }
</style>

<section class="sc026-notice">
  <p><strong>本文是 AI 自动生成的论文解读。</strong>解读对象：<em>The Design and Organization of the El Capitan Center of Excellence for Application Readiness</em>（Constantinos Makrides、J. Austin Ellis、Stephen Abbott 等，HPE / AMD / LLNL / LANL / Sandia，SC ’26；中文可译《El Capitan 应用就绪中心的设计与组织》）。</p>
  <p>本文内容仅供学习交流，不保证完全正确，一切以原论文为准；文中插图均取自原论文（© 2026 IEEE），仅作学术解读使用，并逐图标注出处。</p>
</section>

<div class="sc026-toc">
  <ol>
    <li><a href="#sc026-bg">背景与挑战</a></li>
    <li><a href="#sc026-org">组织设计</a></li>
    <li><a href="#sc026-cases">实践与案例</a></li>
    <li><a href="#sc026-lessons">可迁移的经验教训</a></li>
    <li><a href="#sc026-end">小结</a></li>
    <li><a href="#sc026-authors">作者与团队</a></li>
    <li><a href="#sc026-ref">参考资料</a></li>
  </ol>
</div>

<div class="sc026-stats">
  <div class="sc026-stat"><b>8 FTE</b><span>HPE+AMD 工程师 + 0.5 非技术职能</span></div>
  <div class="sc026-stat"><b>约 20 / 3 实验室</b><span>支持应用数 / 国家实验室</span></div>
  <div class="sc026-stat"><b>18+ / ~200+</b><span>hackathon 场次 / 累计参与者</span></div>
  <div class="sc026-stat"><b>300 ms → 15 µs</b><span>MC 内核延迟（栈分配重构）</span></div>
  <div class="sc026-stat"><b>~46×</b><span>UMT 二维 sweep 内核提速</span></div>
  <div class="sc026-stat"><b>12×</b><span>EMPIRE 吞吐（去除全局原子）</span></div>
</div>

<h2 id="sc026-bg">一、背景与挑战：exascale 应用就绪为什么这么难</h2>

<p>El Capitan 是美国首个面向国家安全的 exascale 系统（Abstract）。对这样一个系统而言，<span style="white-space:nowrap">应用就绪</span>（application readiness）不是锦上添花，而是验收的一部分——机器的价值只有在关键应用真正跑起来、跑出性能之后才兑现。CoE 的核心目标被写得很直白：让应用「在交付第一天就能有效使用 AMD Instinct MI300A APU 和 Cray Slingshot 互连，并在交付后持续改进」（Abstract）。这句话背后藏着两层硬约束：一是<span style="white-space:nowrap">时间窗口</span>极紧，二是要同时在硬件与软件两条战线上应对快速演化。</p>

<p>难点首先来自<span style="white-space:nowrap">架构的彻底换代</span>。El Capitan 的加速器不是传统的「独立 GPU」，而是 AMD 的 MI300A——一款<span style="white-space:nowrap">加速处理单元</span>（APU），采用统一的物理内存设计，消除了主机内存与设备内存的区分，也就免去了昂贵的内存拷贝，让移植从源头上变简单（§I）。但这份「简单」是事后回看才成立的：论文明确指出，真正让 MI300A 发挥价值的前提，是团队先在更早的 AMD GPU（MI60、MI100、MI250）上完成了应用代码的优化与验证（§I）。换句话说，应用就绪是一场跨越数代硬件的接力，而不是一次性的「搬代码」。</p>

<p>与硬件换代并行的，是<span style="white-space:nowrap">软件的快速迭代</span>。论文用 Fig. 1 把 ROCm 主要版本的发布时间叠加在系统可用时间线上——ROCm 的高频发布在早期是应用的「救命稻草」，让移植能持续推进；但它同时带来了回归（regression）与组件间的不兼容，成了另一重负担（§I）。作者特别点出，除 ROCm 之外，Cray 编译器、MPICH 等关键软件也在同步演化，速度「既是助力也是挑战」（§I）。</p>

<figure class="sc026-fig">
  <a href="/assets/sc26comm/026/fig01-timeline.png" target="_blank"><img src="/assets/sc26comm/026/fig01-timeline.png" alt="原论文 Fig.1 CoE 系统/ROCm 版本与里程碑时间线" loading="lazy"></a>
  <figcaption>图 1（原论文 Fig. 1）：从 CoE 成立起的系统可用时间线、ROCm 版本与重大事件。蓝色/紫色分别标注受限访问与协作访问系统，ROCm 主要版本标在时间线上方，紫色框标注 CoE 与应用团队开展活动、MI300A APU 首次可用，青色框标注第四章的典型应用合作（如「MPI TT」）。它直观呈现了「硬件换代 + 软件高频迭代」并行推进的紧张节奏，正是 CoE 必须适应的环境。<span class="sc026-src">图源：Makrides et al., SC ’26, © IEEE（原论文 Fig. 1），中文说明由本文整理。</span><span class="sc026-src">本图为宽幅时间线，点击图片可在新窗口查看原图。</span></figcaption>
</figure>

<p>历史脉络也能解释 CoE 的由来。此前的一个 CoE 曾帮助 ASC（先进仿真与计算）应用在 Sierra 系统上完成向 NVIDIA GPU 加速的迁移（§I）。当 Frontier 与 El Capitan 相继选用 AMD GPU 后，这项工作的紧迫性陡然上升：2019 年 CoE 一成立，就与 ASC 团队一起着手把代码从 CUDA 移植到 HIP，并在一批 AMD GPU 系统上测试（§I）。为兼顾<span style="white-space:nowrap">出口管制代码</span>与开源代理程序，团队准备了受限访问与开放访问两类系统：El Capitan 的最终网络硬件 2021 年就位，部署在 Livermore Computing 的非密受限区（RZ），以 RZNevada 系统提供 HPE Slingshot 200 Gbps「Rosetta」交换机，后来又升级到「Cassini」NIC（§I）。MI300A 节点则在 2023 年末可用，比 El Capitan 部署完成早了大约一年（§I）——这近一年的「提前量」，正是应用团队抢跑的关键窗口。</p>

<h2 id="sc026-org">二、组织设计：一支八人团队如何撬动二十个应用</h2>

<p>论文在 §II 给出了 CoE 的组织构成。El Capitan CoE 由<span style="white-space:nowrap">厂商</span>（HPE 与 AMD）人员与三家 NNSA 实验室（LLNL、LANL、SNL）的人员共同组成。厂商一侧是 <strong>8 名全职当量（FTE）工程师</strong>，另预留半个 FTE 用于会议组织与汇报等非技术职能（§II-A）。这 8 个 FTE 并非固定由 8 个人承担：论文说明，FTE 名额来自一个工程师池，主要与同期运作的 Frontier CoE（CORAL2）共享，实际由 HPE 与 AMD 两家「超过 8 名」个体共同填充（§II-A）。这种池化让专家能按需在两套系统之间流动，也让知识在更大范围内传播——尽管 Frontier 与 El Capitan 架构差异明显，软件栈却有更多相似之处，一处的洞察往往能直接迁移到另一处（§II-A）。</p>

<p>实验室一侧，每家 NNSA 三实验室各出一名 lead，负责协调厂商人员与实验室人员、充任各自组织的联络人（§II-A）。CoE lead 把工作组织成<span style="white-space:nowrap">六个月一个工作周期</span>，预期合作写入一份工作计划（work plan）；工作周期结束时，交替以书面报告与现场演示两种形式汇报上一周期成果、提出下一周期提案（§II-A）。这份半年节奏「持续提供评估应用就绪、设定未来预期的机会」，而为了不让它变成应用团队的负担，CoE 为每个团队指定一名<span style="white-space:nowrap">联络人</span>（POC）——在实际操作中，工作计划的边界对应用团队几乎透明，他们可以专注开发，同时让组织领导者看到就绪度视图（§II-A）。</p>

<p>就绪策略分三条腿（§II-B）：一是<span style="white-space:nowrap">直接应用参与</span>，CoE 工程师与每个由实验室 lead 选定的应用一对一结对，一个 POC 主导一个团队的协作；二是<span style="white-space:nowrap">应用无关研究</span>，针对跨应用共享的软件与库（典型如性能可移植库 RAJA 与 Kokkos）做共性攻坚；三是<span style="white-space:nowrap">特别活动</span>，包括月度 webina/演示、以及每年四次 hackathon。任一时刻大约有 <strong>15 到 20 个主要应用团队</strong>在接受支持，折合每位厂商工程师 <strong>2 到 3 个应用</strong>，论文认为这是「合理的工作量」，且多数合作可追溯到 2019 年 CoE 成立之初（§II-B）。</p>

<p>hackathon 是本文反复强调的「重要引擎」。CoE 每年办四场，在 NNSA 实验室之间轮流举办，每次三到四天，聚焦定向开发或推进研究问题；还设有可选的「jump-start 日」，让代码团队提前与 CoE 工程师碰头、扫清会阻碍正式协作的障碍（§II-B）。hackathon 也向支持清单之外的用户开放，让他们能获得 CoE 的专门支持。论文给了一个耐人寻味的细节：hackathon 原计划在 2019 年 CoE 启动后不久就开始，却被新冠疫情硬生生拖到 <strong>2022 年末</strong>、AMD Instinct MI250X 系统可用之后才办成第一场（§II-B）。</p>

<p>支撑这一切的还有一套<span style="white-space:nowrap">缺陷跟踪</span>机制（§II-C）。CoE 建立了专用 issue tracker 与定制工作流：新 ticket 与「分诊中」ticket 分开，以便工程师追踪活跃调查并排序；分诊是 CoE 最耗时的环节，因为往往要制作能转交给系统软件开发者复现的 reproducer，而多数应用是出口管制代码、难以直接共享源码。分诊后 ticket 落入三种状态之一——<strong>厂商问题</strong>（需实验室外部厂商修复）、<strong>本地问题</strong>（本地软件组件问题）、<strong>等待用户</strong>——其中大多数走「厂商问题」分支，由 CoE 工程师把问题录入厂商的跟踪系统、并在厂商修复期间持续提供性能可用的 workaround（§II-C）。</p>

<figure class="sc026-fig">
  <img src="/assets/sc26comm/026/fig02-bugtracking.png" alt="原论文 Fig.2 缺陷跟踪工作流" loading="lazy">
  <figcaption>图 2（原论文 Fig. 2）：缺陷跟踪工作流。新 ticket 与分诊中的 ticket 被区分开，分诊后落入「厂商问题 / 本地问题 / 等待用户」三态之一，多数走紫色框标注的「厂商问题」分支：录入厂商跟踪系统 → 等待修复版本发布（Pending Release）→ 针对原始应用验证后才算解决。它说明 CoE 的核心机制是把「应用侧问题」翻译成「厂商可行动的 ticket」，并在修复落地前用 workaround 兜底。<span class="sc026-src">图源：Makrides et al., SC ’26, © IEEE（原论文 Fig. 2），中文说明由本文整理。</span></figcaption>
</figure>

<h2 id="sc026-cases">三、实践与案例：从「跑起来」到「跑出 46 倍」</h2>

<p>就绪度本身也有度量。论文把应用就绪量化为三级（§III）：<strong>Level 1</strong> 基础构建与测试（至少能用一套编译器完成有限构建、跑通冒烟测试）；<strong>Level 2</strong> 完整构建与性能模型（所有构建选项验证、完整测试通过、能建立性能基线）；<strong>Level 3</strong> 规模化持续优化与测试（持续改进并评估性能）。这套分级是为领导层设计的高层概览，用于评估进展、并把「值得投入更多资源」的应用挑出来。实际结果是：多数应用团队较快到达 Level 2，而向 Level 3 的推进要微妙、主观得多——很多应用选项与特性众多，成功标准被复杂化，公平的性能基线也受应用团队持续开发所干扰（§III）。</p>

<div class="sc026-tbl">
<table>
  <thead>
    <tr><th>就绪度</th><th>含义</th><th>要点</th></tr>
  </thead>
  <tbody>
    <tr><td>Level 1</td><td>基础构建与测试</td><td>至少一套编译器有限构建 + 冒烟测试通过</td></tr>
    <tr><td>Level 2</td><td>完整构建与性能模型</td><td>全部构建选项验证、完整测试、可建立性能基线</td></tr>
    <tr><td>Level 3</td><td>规模化持续优化与测试</td><td>持续改进并评估性能</td></tr>
  </tbody>
</table>
<p style="color: var(--muted); font-size: 0.82rem; margin-top: -0.4rem;">整理自原论文 §III 的应用就绪度三级定义。</p>
</div>

<p>要理解 CoE 工程师日常面对的问题，论文给出一个「调试复杂度层级」（§III-A）：问题难度由三个维度共同决定——<span style="white-space:nowrap">确定性</span>（稳定复现还是间歇发作）、<span style="white-space:nowrap">规模</span>（触发故障所需的最少节点数）、<span style="white-space:nowrap">失败模式</span>（崩溃 / 挂起 / 静默错误）。单节点确定性崩溃是最好处理的一端；另一端是「数千节点上的非确定性挂起」——挂起不产生栈回溯或错误信号，根因常藏在 GPU 运行时或网络通信的竞态条件里，复现不确定、调试面巨大，需要 rocgdb、LLNL 的 STAT 等重型工具协同，甚至工具本身的介入都可能改变故障表现（§III-A）。规模阈值则呈现离散跳变：<strong>2 节点</strong>是多节点门槛、<strong>64 节点</strong>开始受队列限制、<strong>128 节点</strong>受系统限制、<strong>1000+ 节点</strong>只能在 El Capitan 上逼近（§III-A）。</p>

<p>面对出口管制代码，CoE 发展出一套「模糊化 + reproducer」技术（§III-B）：在大规模作业里并行采集所有 rank 的 backtrace、dmesg，把调试器 rocgdb 挂到每个 rank；再利用 <code>--save-temps</code> 生成的中间 LLVM 位码（.bc），配合 <code>llvm-reduce</code> 把中间表示最小化、同时保留精确的失败模式，产出一个与原源码足够脱敏、可共享给厂商团队的紧凑 reproducer（§III-B）。这套流程在 Monte Carlo 案例里被证明有效，也让「隔离—绕开—上报—修复」形成了闭环。</p>

<p>论文用五个案例展示 CoE 的价值，代表性成果汇总在 Table I：支持 <strong>20+ 个应用、跨 3 个实验室</strong>，覆盖 <strong>11 个系统</strong>，累计举办 <strong>18+ 场 hackathon、约 200+ 名参与者</strong>；性能层面有 MC 内核延迟 <strong>300 ms → 15 µs</strong>、原子加内建函数 <strong>3.5–4.1×</strong>、UMT GPU 内核 <strong>约 46×</strong>、链接器吞吐 <strong>3.5–4.5×</strong>、EMPIRE 吞吐 <strong>12×</strong>（Table I）。下面择要展开。</p>

<p>LLNL 的<span style="white-space:nowrap">蒙特卡罗输运项目</span>（MC）是「编译器攻坚」的典型（§IV-A）。MC 团队维护一套庞大代码，可沿三个轴分解：历史法 vs 事件法、是否携带核数据库、加速器 vs CPU，其中「历史法 + 核数据库 + 加速器」是最复杂的极端组合。MI250X 硬件到来时，MC 的大 CPU 测试套件大多通过，GPU 测试套件却大多失败，最严重时带核数据库的编译会直接崩溃或链接超时。MC 团队、CoE 与 AMD 编译器/运行时工程师从 2023 年起<span style="white-space:nowrap">每周开会约两年</span>；先重构掉 GIDI+/MCGIDI 接口的运行时多态与递归（HIP 对 GPU 虚函数支持不成熟），再用 <code>#pragma optimize off/on</code> 逐步定位编译器生成错误代码的区段，最终把隔离出的问题交给能登入 LLNL RZ 系统的 AMD 编译器工程师（§IV-A）。</p>

<figure class="sc026-fig">
  <img src="/assets/sc26comm/026/fig03-compiler-workflow.png" alt="原论文 Fig.3 编译器问题处理工作流" loading="lazy">
  <figcaption>图 3（原论文 Fig. 3）：针对 Monte Carlo 输运项目编译器问题的工作流。测试套件失败被分诊为「编译期故障」（编译器崩溃）或「运行期故障」（代码崩溃）：编译期问题通常产出脱敏的 C++ 或 LLVM IR reproducer 交给 AMD，运行期问题则尽量隔离、由 AMD 编译器工程师在安全的 LLNL 系统上检查。它说明：运行期错误所需的「数据 + 代码」无法外传，若非 AMD 工程师能直接进入 LLNL 系统，许多问题根本无法解决。<span class="sc026-src">图源：Makrides et al., SC ’26, © IEEE（原论文 Fig. 3），中文说明由本文整理。</span></figcaption>
</figure>

<p>这个案例还贡献了全文最漂亮的一笔：复杂内核常溢出大量寄存器、需要大程序栈，MC 团队发现栈分配会导致内核启动延迟在 <strong>600 µs</strong>（栈小于 140 MB 默认阈值时）到 <strong>300 ms</strong>（超过阈值时）之间摆动。CoE 与 ROCm 运行时团队合作重设计了栈分配机制，ROCm 6.4.0 起运行时异步回收动态栈，把额外延迟压到 <strong>15 µs 以下</strong>（§IV-A）。同时，CoE 还帮 MC 团队精化了一种对 64 位整数的分层原子加，比朴素实现快 <strong>3.5–4.1×</strong>（§IV-A）。</p>

<p>第二个案例围绕<span style="white-space:nowrap">Teton</span>（离散纵标热辐射输运）及其开源代理应用 UMT（§IV-B）。UMT 的关键内核使用<span style="white-space:nowrap">层次并行</span>而非可折叠的扁平并行，这难倒了早期的 CCE 编译器：编译器误判内部折叠循环存在跨迭代依赖，拒绝把循环划分到线程上，导致整个嵌套循环被串行化，某些内核性能比预期差 <strong>50 倍</strong>。CoE 在 2022 年末启动「UMT Tiger Team」，与 HPE 编译器团队合力定位；作为过渡，CoE 把性能最差的内核从 OpenMP 改写为等价的 OpenACC，一个二维 sweep 内核从 <strong>约 300 ms 降到 6.5 ms</strong>（约 46×），让 Teton 团队不必等待下一个 CCE 版本就能继续移植（§IV-B）。此后，MI300A 的 APU 架构配合 OpenMP 统一共享内存（USM）支持，进一步消解了 Fortran 派生类型带指针与数据搬运的顽疾（§IV-B）。</p>

<p>第三个案例是<span style="white-space:nowrap">MPI Tiger Team</span>（§IV-C）。El Capitan 投产后浮现出若干影响功能与性能的 MPI 问题，2025 年 4 月组建、9 月收尾的 Tiger Team 由 LLNL 应用团队与 CoE 工程师组成，处理了内存相关故障、进程间通信（IPC）缓存问题、性能随时间退化等；其中 IPC 问题催生了一种新的片上通信算法，并因这次协作而加速落地（§IV-C）。到生命周期中段，已解决的 MPI 问题超过一半。与之呼应的还有对<span style="white-space:nowrap">LBANN</span> 机器学习框架的长期支持，尤其是调试 1000+ 节点扩展时的 RCCL 挂起、修补缺失同步点、定位 RCCL 与 Cray 网络软件交互造成的死锁（§IV-D）。</p>

<p>第四个案例显示 CoE 的触角延伸到了<span style="white-space:nowrap">原子操作与链接器</span>（§IV-E）。Sandia 的 SPARC 应用曾因寄存器分配超限而无法编译——这是新编译器的成长痛，CoE 提供了 reproducer 促成多轮修复；EMPIRE 应用则在 CoE 协助下重写算法、彻底绕开全局原子，换来 <strong>12×</strong> 的性能提升；CoE 还与 AMD 编译器团队联合设计了「Module Splitting」链接技术，把 RDC 链接步骤的链接时优化并行化，为 EMPIRE 带来 <strong>3.5–4.5×</strong> 的链接提速（§IV-E）。</p>

<div class="sc026-key"><p>一句话记住：CoE 卖的不是「人力外包」，而是「跨机构翻译与兜底」。它把应用侧难以外传的问题翻译成厂商可行动的 ticket，在修复落地前用 workaround 让应用持续前进，再把产品级改进反哺到软件栈本身——300ms→15µs、46×、12× 这些数字，都是这套机制跑出来的。</p></div>

<h2 id="sc026-lessons">四、可迁移的经验教训：给下一个 CoE 的清单</h2>

<p>论文最后用 §V 把经验收敛成几条对「未来 CoE」的忠告。第一条最痛：<strong>软件栈的兼容性问题贯穿始终</strong>。不同组织各自拥有软件栈中的组件、各自有发布周期，一个组件的改动可能在另一个组件里引发破坏，而彼此不协调的发布节奏，经常让 CoE 工程师来不及在下一个发布截止前完成发现、分诊与上报（§V）。作者直言，集成测试基础设施本可缓解这种错位，却始终没能落成一套可用的自动化测试套件——部分困难在于「软件栈成熟度」与「建设时机」的错位：集成测试在项目早期价值最大，但那时编译器、构建系统等尚不成熟，几乎吞掉了所有支持资源。作者甚至反思，「事后看，本可以论证在 CoE 起步阶段推迟应用参与、优先建设这类测试基础设施」（§V）。</p>

<p>第二条与「遗留假设」有关：从前代 GPU 平台带过来的隐式假设——<span style="white-space:nowrap">warp 尺寸</span>、隐式同步行为、针对旧软件生态调优的构建配置——在移植中都需要被逐一审计；而「非标准代码」或「厂商专用 workaround」的短期收益，往往在日后问题浮现时变成痛苦的排查（§V）。论文还提到，团队里若有人与语言标准委员会有联系，常能在反馈与厘清标准灰色地带时派上用场（§V）。</p>

<p>第三条关于 <strong>AI 的双刃剑</strong>（§V）。AI 辅助代码生成已经给 CoE 带来实实在在的生产力提升——写 microbenchmark、研究 MI300A 芯片划分模式、解释缓存与通信特性、生成 reproducer 样板代码，都显著省时。但 AI 也引入了新的误导向量：应用开发者可能从聊天机器人那里接收并采信错误的硬件/软件信息，而新硬件、新特性发布时这种风险被放大。论文的结论很清醒：<strong>有经验的 CoE 可以充当「防误导」的护栏</strong>，厂商则应保持公开文档及时更新，因为那是信息的主要来源；但 AI 终究无法替代 CoE 工程师的<span style="white-space:nowrap">人际信任</span>——AI 不能为决策负责、不能像工程师那样跨两个机构访问系统、也替代不了多年协作积累的信任关系，这些「社会与制度边界」是 CoE 的核心功能，而非可被自动化掉的障碍（§V）。</p>

<p>最终，论文把 CoE 的价值落在一个里程碑上：截至 2025 年 3 月，El Capitan 的系统就绪 L2 里程碑报告称主要系统软件组件已投入运行，多个非密的 ASC 仿真已在多达 <strong>4096 节点</strong>上运行（§V）。作者把成功的关键归为四条：<span style="white-space:nowrap">持续的用户外联与教育</span>、<span style="white-space:nowrap">直接参与应用代码团队</span>、<span style="white-space:nowrap">不懈的 issue 跟踪与优先级排序</span>、以及<span style="white-space:nowrap">背景多元、技能全面的专家队伍</span>（§V）。</p>

<h2 id="sc026-end">小结</h2>

<p>这篇论文的可贵之处，在于它把「应用就绪」从一个听起来玄乎的口号，拆解成一套可复制的组织工程：8 名厂商工程师 + 三实验室 lead 的编制、六个月工作周期、一人一应用的 POC 机制、三级就绪度、缺陷三态工作流、以及季度 hackathon 与月度 webina 的「外联」节奏。它同时证明，这类组织的护城河不在工具，而在「跨机构翻译」与「多年信任」——出口管制代码无法外传，靠的是脱敏 reproducer；运行期故障无法远程定位，靠的是能让厂商工程师直接登入实验室系统。</p>

<p>它也把话说得足够克制：集成测试基础设施的缺位、早期资源被不成熟软件栈挤占、AI 带来的误导风险，都是这篇「经验型」论文主动摊开的短板而非遮掩。对任何一个即将迎接下一代领导级系统的中心来说，这份「组织设计说明书」或许比某一条具体的性能优化更有借鉴价值——因为性能数字会过时，而「如何组织一群人让应用在第一天就跑起来」这个问题，会一而再、再而三地出现。</p>

<h2 id="sc026-authors">作者与团队</h2>

<p>论文由 11 位作者合著，横跨 5 家机构：<strong>HPE</strong>（Constantinos Makrides、Stephen Abbott、Luke Roskop，均来自得克萨斯州 Spring）、<strong>AMD</strong>（J. Austin Ellis、Michael E. Rowan，来自加州 Santa Clara）、<strong>LLNL</strong>（Ramesh Pankajakshan、Judith Hill、David F. Richards、Bronis R. de Supinski）、<strong>LANL</strong>（Anna Pietarila Graham）、<strong>Sandia</strong>（James J. Elliott）。第一作者 Constantinos Makrides 来自 HPE；末位作者 Bronis R. de Supinski 来自 LLNL，也是此前 Sierra CoE 经验论文 [1] 的共同作者，可视为资深作者（以上单位信息据论文作者页署名）。值得注意的是，作者阵容本身即体现了 CoE 的「厂商 + 实验室」混合结构——HPE 与 AMD 的工程师、加上三家 NNSA 实验室的成员共同署名，与正文描述的「厂商 8 名工程师 + 三实验室各一名 lead」互为印证。</p>

<h2 id="sc026-ref">参考资料</h2>

<ol>
  <li>Makrides, C., Ellis, J. A., Abbott, S., Roskop, L., Rowan, M. E., Pankajakshan, R., Elliott, J. J., Graham, A. P., Hill, J., Richards, D. F., &amp; de Supinski, B. R. <em>The Design and Organization of the El Capitan Center of Excellence for Application Readiness</em>. SC ’26, Chicago, Illinois, USA, 2026.</li>
  <li>Neely, J. R., &amp; de Supinski, B. R. <em>Application Modernization at LLNL and the Sierra Center of Excellence</em>. Computing in Science &amp; Engineering, vol. 19, no. 5, 2017.（论文参考文献 [1]，Sierra CoE 前身经验）</li>
  <li>Dahm, J. P., et al. <em>Sierra Center of Excellence: Lessons Learned</em>. IBM Journal of Research and Development, vol. 64, no. 3/4, 2019.（论文参考文献 [2]）</li>
</ol>
