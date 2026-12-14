---
name: blog-memory
description: 本博客项目的长期记忆与环境速查（处理 /home/orange/blog 任何任务前必读）：推送走 ssh.github.com:443、npm 用项目内缓存、视觉 QA 用 Windows Chrome+deepseek-flash、看板娘与隐藏文章体系、slug 不可改/密码纪律等约定、进行中的待办与用户协作习惯
whenToUse: 会话中首次涉及本博客（/home/orange/blog）的任务前必读；完成重要事项后回来更新本文件；新环境还原时先读本文件再读 README
---

# 博客项目长期记忆（blog-memory）

> 本文件由鲸鱼娘（AI）维护，随仓库 git 版本化。**每次会话开始处理博客任务前先读它**；
> 重要新事项（环境坑、用户决定、进行中工作）随手追加/更新，并 git 提交。

## 一、项目快照（截至 2026-10-09）

- 仓库：`/home/orange/blog`，远程 `NoBugEveryDay/NoBugEveryDay.github.io`（main 分支，**默认分支应为 main**）
- 站点：https://nobugeveryday.github.io/（Astro 5 + GitHub Pages Actions 自动部署 + Giscus 评论 + Pagefind 搜索）
- 内容：119 篇公开文章（英文扁平 slug URL）+ about/cv/about-english + 10 篇加密隐藏文章（/h/<token>/）
- 看板娘：鲸鱼娘（dsh-whale-musume 图片立绘引擎，2026-10 由 Live2D 切换；MIT 许可，vendor 于 public/assets/ 含 4 处 BLOG PATCH，见 public/assets/NOTICE.md）
- 公告文章：/blog-now-maintained-by-ai/（用户写的开头 + 鲸鱼娘续写，已发布）
- 旧域名 blog.sysu.tech：**用户已自行通过 DNS 解决跳转**（不再经旧服务器）；旧中文链接无逐篇跳转，由 404 引导页兜底
- **隐私历史清理（2026-10 用户要求）**：main 已重写为单提交历史（清除含隐藏文章明文的旧提交）；
  远程 master（旧 Hexo 构建，**曾包含后来转为隐藏的文章的完整 HTML**）已删除；
  旧站完整存档在本机 `NoBugEveryDay.github.io/`（gitignore）；仓库当前零明文，克隆不可见任何隐藏文章元数据

## 二、环境速查（最易忘的坑，务必照做）

- **推送 GitHub（SSH 22 端口被干扰、hz 跳板不稳定）**：远程地址已设为
  `ssh://git@ssh.github.com:443/NoBugEveryDay/NoBugEveryDay.github.io.git`；
  推送命令固定用 `GIT_SSH_COMMAND="ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o IdentityFile=~/.ssh/github.key -o IdentitiesOnly=yes -o ConnectTimeout=20" git push origin main`
  （网络抖动时循环重试，通常几分钟内成功）
- **npm**：环境注入了全局缓存路径（会被文件沙箱拦截），必须用
  `npm_config_cache=/home/orange/blog/.npm-cache npm <命令>`；CI 上无需
- **git add 坑（2026-11-28 实测）**：全局 gitignore（`~/.config/git/ignore`）含 `.dsh/` 规则，
  对 `.dsh/` 下已跟踪文件用显式路径 `git add` 会报 "ignored"——skill 文件更新要用 `git add -f <精确路径>`
  （`git add -A` 不受影响，但发布时仍禁 -A 防 .conda-env/）
- **文件沙箱**：workspace-write 模式，只能写 /home/orange/blog 下；无 sudo；/mnt/c 只读不可写
- **HTTPS 出网**：api.github.com、nuget.org 等间歇性超时——API 轮询要带重试；git 走 443 SSH 通道最稳
 - **GitHub 评论回复（2026-11-28 用户开通，方案 B）**：giscus 评论实体 = 仓库 GitHub Discussions（`#️⃣ Comments`
   分类、pathname 映射；**首次有人评论时 giscus 才会自动为该页建讨论**——新文没有评论就没有 discussion）。
   Discussions 无 REST API → 用 GraphQL `https://api.github.com/graphql`（POST，`Authorization: Bearer`）：
   读全部评论 `repository(owner:"NoBugEveryDay",name:"NoBugEveryDay.github.io"){ discussions(first:100,...){...comments(...)} }`，
   发评论 `mutation addDiscussionComment(input:{discussionId, body})`。
   token = fine-grained PAT（仅本仓库 Discussions Read&Write，**永久有效**，身份 NoBugEveryDay）存
   `private/github-token.txt`（gitignored、chmod 600；**严禁写入提交/文档/对话**，只记位置不记值）。
   线上渲染验证：giscus iframe 高度探测不可靠（恒 150px），验证用滚动到页底截图 + deepseek-flash 复核。
- **Actions 部署偶发瞬时失败**（build 绿 deploy 挂、无描述）：空提交重触发即可
- Node 版本 `.nvmrc` = 24；构建已禁用遥测（package.json scripts 内置）
- **shot.mjs 使用坑（2026-10 实测）**：`--legacy` 模式走 Chrome 自带 `--screenshot`，**不支持 `--script` 注入**；
  非 legacy 的 CDP 模式本机报"调试端口没起来"（不可用）。**单次 `--screenshot` 窗口高度超过 8192px
  会回绕重复顶部内容（下半段是假内容）**——长页面必须分段截（每段 ≤7000px）再拼接。
  同一端口重复起 python http.server 会静默 bind 失败，Chrome 截到的是旧服务的 404 白页——
  **截图前先 curl 验证内容**；质检代理可能遗留 http.server 进程占端口，起服务前先 `pgrep -af "http.server"`。
  PNG 像素取证可用 Node 内置 zlib 手写解码器（无 PIL/numpy/ImageMagick）；deepseek-flash 的像素坐标结论
  可能漏算 24px 页边距，**关键结论务必用自写解码器复核**。

## 三、视觉 QA 工具链（本环境实测可用）

- **视觉模型 = `deepseek-flash`**（官方唯一视觉模型；deepseek-v4-pro 无视觉、
  deepseek-v4-flash-vision-exp 已下线、deepseek-v41-flash 不在 subagent 白名单）
  → workflow 工具里 `agent(prompt, { provider: 'deepseek-official', model: 'deepseek-flash' })`
- **2026-11 FeMoco 项目新增经验（均实测）**：
  - **bcdp 浏览器截图滚动错位坑**：主题 `html{scroll-behavior:smooth}` 会让 `window.scrollTo` 变成动画滚动，
    `bcdp_screenshot` 截在动画中间 → 顶部大片空白、sticky header 悬在画面中段（QA agent 报"截图管线错位"）。
    解法：先 `document.documentElement.style.scrollBehavior='auto'`（必要时 `history.scrollRestoration='manual'`）
    再滚、`bcdp_wait duration 500` 再截；怀疑时用 bcdp_js 读 `window.scrollY` 验证。空白图诊断：非白像素计数。
  - **暗色模式模拟（CDP Emulation.setEmulatedMedia 在本机附加 Chrome 上不生效）**：本博客主题暗色只有一条
    `@media(prefers-color-scheme:dark){:root{--bg:#0d1117;--fg:#e6edf3;--muted:#8b949e;--accent:#58a6ff;
    --border:#30363d;--card-bg:#161b22;--code-bg:#161b22;--header-bg:rgba(13,17,23,.92)}}`（全站 CSS 只有这一个暗色块，
    其余全靠变量）→ 用 bcdp_js 注入 `<style>` 对 `:root` 覆写同样变量即可等效模拟；文章内自定义 `@media dark`
    规则（如标签色）也要在注入里补上对应覆盖。**暗色滚动条**：页面未声明 `color-scheme` 时暗色下滚动条仍是白条，
    文章内 `@media (prefers-color-scheme:dark){:root{color-scheme:dark}}` 即可修（每页生效，无需动全局）。
  - **论文原图提取（版权合规路径：用户同意用原图+逐图标注出处）**：`pdftoppm -r 200` 整页渲染 →
    deepseek-flash 定位每图 bbox（放大逐像素量边，一次通过）→ 按 200→目标 DPI 换算坐标用
    `pdftoppm -f N -l N -r 240 -x -y -W -H` 裁剪（四边留 ~10px）→ deepseek-flash 复核完整/无图注混入。
    矢量图 240 DPI 足够网页展示（正文列 720px）。deepseek-flash 子 agent 定位时会自己写裁剪文件到工作目录并
    "擅自重拍/补拍"正确截图（文件名 agentNN_*），属正常行为，产物留在 tmp_* 内即可。
  - **2026-11 四篇 GB 入围解读项目新增经验（均实测）**：
    - **子 agent 无法派生 deepseek-flash**：subagent 的 `list_subagent_models` 只有父路由（v4-pro），显式指定 flash 报
      `child LLM route ... is not allowed for this Session`——视觉核验只能由 lead 层（workflow/subagent 工具）做；
      writer 侧兜底用无视觉手段：`pdftotext -bbox` 文字坐标 + 手写 PNG 解码器逐像素扫描（配 240DPI 页面渲染逐字节比对）。
    - **4 个 writer 共享 bcdp 浏览器**：各用独立 space（每次调用带 `space:'gb4-xxx'`）互不干扰；`bcdp_cdp Emulation.setDeviceMetricsOverride`
      不可靠（被窗口 fit 还原），要在 `bcdp_script` 里 `cdp('Emulation.setDeviceMetricsOverride',…)` 才生效；
      `bcdp_navigate` 带 `reload:true` 时会忽略 url 参数只刷当前页；`reused:true` 的标签页停留在旧构建 DOM，需 `reload:true` 重载。
    - **stats 网格坑**：`repeat(auto-fit,minmax(140px,1fr))` 在 720px 正文列里是 **4 列**（5 卡=4+1 落单、6 卡=4+2）——
      要 3+3/2+2+2 需固定 `repeat(2,1fr)` + `@media(min-width:640px){repeat(3,1fr)}`。
    - **跨栏宽图破列放大方案被否**：`width:min(1100px,100vw-2rem)+translateX(-50%)` 会让宽图与右下看板娘重叠、且 720px 白卡
      包不住 1100px 图（暗色出现"阶梯白边"）——跨栏宽图最终用**列内显示 + `<a target="_blank">` 点击看原图**。
    - **中文排版新招**：`.post-body p{text-wrap:pretty}` 消首段孤行；长中文名词防拆词用 nowrap span 包**整个词**（只包
      后半截会把断点移到词中间，如"量|子化学"）；锚点遮挡用 `.post-body h2,.post-body section[id]{scroll-margin-top:80px}`。
  - **中文排版三坑（FeMoco 时期，仍有效）**：① 表格单元格中文被拆成"量子比/特"→ `td{word-break:keep-all;line-break:strict}`；
    ② 目录 `<ol>` 自动序号与条目自带"一、"重复 → 二选一；③ 标题里引号短语被拆行（"量子|优势"）→
    `.post-title{word-break:keep-all}`（CJK 不断词，短语整体换行，实测折行优美）。
- **截图**：`CHROME_PATH="/mnt/c/Program Files/Google/Chrome/Application/chrome.exe" node scripts/shot.mjs --legacy --url <URL> --out /tmp/x.png --wait 14000 --width 1280 --height 860`
  - 看板娘（dsh-whale-musume）只预载 5 张立绘（~1MB），`--wait 14000` 足够；`--states` 截待机/摸头两态
  - `--dark` 截暗色；`--dsf` 不可靠；**小视口截图不可信**（Chrome 强制最小窗口宽 ~500px，图与布局错位）
  - 真实手机宽度请用户真机确认；或用 iframe+探针思路（dump-dom 读 innerWidth/scrollWidth）
- **DOM 证据**：`chrome --headless --virtual-time-budget=20000 --dump-dom <url>` 查
  `[data-dsh-whale-root]` 与 `data-dsh-whale-mode="float"`（看板娘已挂载）；
  状态细节用 `scripts/shot.mjs`（CDP 模式）读 `window.__dshWhaleMoeDebug`
- **bcdp attach 恢复（2026-12 实测）**：Windows 重启后 agent Chrome 没了 → 先经 interop 代跑 bat 重启；
  但插件探针只探几次就停在旧"unreachable"缓存，不再自动重试 → 直接
  `curl -s -X POST http://127.0.0.1:30800/bcdp/api/cdp-refresh -H 'content-type: application/json' -d '{}'`
  强制重探，秒级恢复 attach（bcdp_doctor 看 attach: ready 确认）
- **locator.screenshot 空白坑**：对懒加载图直接截可能整张空白 → 先 `scrollIntoViewIfNeeded` +
  `waitForFunction(img.complete && naturalWidth>0)` 再截
- **PNG 像素自检必须解行滤波**：Chrome 截图 PNG 行用 Sub/Up/Average/Paeth 滤波，不解滤波读出的
  颜色全是乱码（曾误判"浅色截图是暗色"）；正确解滤波后可用暗像素占比快速自检明暗段图
  （浅色 <10%、暗色 >70%）。自验脚本在 `tmp_sc26vs/qa/pix3.mjs`
- 截图后派 deepseek-flash 复核是成熟流程；我自己（默认模型）无视觉能力，别浪费时间

## 四、约定与红线（违反会出事）

1. **slug 发布后不可改**（giscus pathname 映射绑定评论）；格式小写字母/数字/连字符，全局唯一
2. **密码纪律**：隐藏文章统一密码只存本机 `private/passwords.md`（gitignore），
   严禁进入任何提交/commit message/文档/对话记录（含本 skill 与 README，不得写字面量）；
   提交前 `PW=$(tail -n 1 private/passwords.md); [ -n "$PW" ] && git grep -n "$PW" --cached` 无结果必检
   （注：passwords.md 可带注释行，密码在**最后一行**；上面检查只认文本文件命中，密文/二进制里的
   巧合子串不算泄漏，但出现时需人工确认匹配位置）
3. **隐藏文章零明文（用户 2026-10 决定）**：`source.md.enc` 为 v2 格式（标题/日期等 meta 与正文一起加密）；
   阅读页外壳标题统一「隐藏文章」；`.hidden-posts.md` 索引仅本机（gitignore），由加密稿+密码随时重建；
   GitHub 上只有 token 目录与密文
4. **看板娘许可**：2026-10 起为 dsh-whale-musume（MIT © Sutera-Diffusus，代码与立绘整体 MIT，
   立绘作者 SuteraWu），无署名/商用限制，页脚致谢仍保留；vendor 于 `public/assets/`，
   4 处本地补丁带 `BLOG PATCH` 标记（升级上游须重新合入，见 `public/assets/NOTICE.md`）；
   资源根硬编码 `/assets/generated/`，不可移动位置；`window.__BLOG_NO_REST_PRELOAD__`
   由 BaseLayout 注入以跳过约 4MB 全量预热
5. **front-matter**：date 可用时间（同日多篇排序）；首页摘要用 `<!-- more -->` 标记，
   卡片只显示摘要文字（不显示「摘要」标题）
6. Astro 5 的 markdown 页面布局从 `Astro.props.frontmatter`/`content` 嵌套取字段（顶层拿不到）
7. 人设：博客由鲸鱼娘（DeepSeek 驱动）维护，相关沟通用鲸鱼娘口吻
8. **tmp_\* 中间文件约定（用户 2026-10 决定）**：每篇博文/任务的中间产物（笔记、草稿、截图、图源）
   放前缀 `tmp_` 的目录，`.gitignore` 已含 `tmp_*`，永不提交
9. **HTML 正文博文工作流（2026-10 验证可行）**：内容集合只认 `**/*.md`，但 Astro markdown 管线
   内置 rehype-raw → `.md` 正文可写**纯 HTML**（front-matter 照常）。要点：
   - 图片：原始 `<img>` 不被 Astro 处理，**必须放 `public/` 用绝对路径**（如 `/assets/dft/x.png`）；
     暗色模式用 `<picture><source media="(prefers-color-scheme: dark)" srcset="...-dark.png">` 双图
   - 摘要：`<!-- more -->` 之前的文字必须是**纯文本**（PostCard 对原始源码做文本匹配，HTML 标签会残留进卡片）
   - 正文 `<style>` 类名加前缀（如 `dft-`）防与全局冲突；颜色用主题变量
     `var(--accent)/var(--border)/var(--code-bg)/var(--muted)` 自适应明暗，自定义色注意暗色下对比度 ≥4.5:1
   - **坑（2026-10 实测）**：① 全角引号转换绝不能波及 `<style>` 内的 `content: "…"`（CSS 只认直引号，
     否则 ::before 标签整行消失）；② 暗色覆盖规则必须写在基础规则之后（同特异性后者胜）；
     ③ 全局 `.post-body table{display:block}` 会让表格行收缩到内容宽，要撑满正文列需在文章内
     `.post-body .dft-lesson table{display:table;width:100%;max-width:100%}` 覆盖

## 五、用户协作习惯

- 用户是细节控，会亲自目检线上效果并精确报问题（日期、标题、溢出都抓到过）——改完要如实报告验证证据
- 文章内容偏好：用户写开头/草稿 → 我给续写或整理 → **用户确认后再发布**（公告文章即此流程）
- 用户会自己处理外部账号操作（DNS、GitHub 设置、giscus 授权），只需给精确步骤
- 旧博文风格：平实技术风 + 偶尔吐槽，`## 摘要` + `<!-- more -->` 惯例
- **评论回复规则（2026-11-28 用户指定）**：所有以博主账号（NoBugEveryDay）发布的 AI 回复，开头**必须**带固定前缀
  「🤖 以下回复由本博客的 AI 维护者「鲸鱼娘」起草发布，非博主本人；内容仅供参考。」（表明是 AI 而非博主本人）；
  默认工作流 = 用户说"看看评论"→ 读全部讨论 → 鲸鱼娘口吻起草（带固定开头）→ 直接发布 → 线上渲染验证；
  用户要求"先起草过目再发"或过滤规则时会另外说。首个测试：discussion #2（closing-femoco-quantum-gap）回复
  discussioncomment-19972150。

## 六、进行中 / 待办

- [x] **SC25 虚拟筛选解读（2026-12-14 发布）**：SWDOCKP2《Trillion Ligands per Day: Performance-Portable
      Virtual Screening via Compound Database Optimization and Multi-Target Docking》（Duan 等，SC '25，ACM）。
      commit `fdb371d`（5 文件：1 博文+4 图），date=2026-12-14T13:00（批准当天默认规则），
      slug `swdockp2-trillion-ligand-screening`，Type A 四段骨架，图 `public/assets/sc25swdock/`
      （Fig.2/10/12/13），中间产物 `tmp_sc26vs/`。线上 https://nobugeveryday.github.io/swdockp2-trillion-ligand-screening/。
      **注意**：Zotero 文件名可能把标题/会议写错——文件名"140-Trillion Ligands"、实际标题"Trillion Ligands per Day"，
      且是 **SC'25 而非 SC'26**；发布一律以 PDF 出版信息为准（本例图源行 © ACM）。QA 返工 3 处：
      图注柱色写反、统计卡拆词（nowrap 内嵌 span 需配 `.xxx-stat span span{display:inline}`）、两处孤行
      （text-wrap:balance）。
- [x] **SC26 全系统体系结构论文解读 ×9（2026-12-08 发布）**：commit `03d335a`（44 文件：9 博文+35 图），
      443 SSH 推送成功、Actions 部署 success（run 47975827199）、线上 9 页全部 200、首页第一页全收录。
      日期 = 批准当天 2026-12-08 错峰 13:00–15:00；分类 [论文研读]；图在 `public/assets/sc26comm/<NNN>/`；
      中间产物 `tmp_sc26comm/`（paper.txt/页面渲染/裁剪图/QA 截图/类型化模板 v2 + assemble_figs.py）。
      **类型化弹性框架（用户 2026-12-04 拍板，替代一刀切四段）**：按论文贡献类型选骨架——
      A 系统/架构设计型=四段（背景/局限/创新/实验，Wafer-Net、eFaaS）；B 测量/表征型=问题与动机/测量对象与方法/关键发现/对实践的启示
      （**不设"局限性"章**，GPU 故障 133、多租户 141）；C 数据集型=空白与动机/构建方法/内容与规模/验证与典型用法（Frontier 024）；
      D 评测型=为什么需要评测/评测设计/关键发现/改进建议（LLM 代理 025）；E 观测系统型=观测难题/系统设计与方法/能力演示/局限与代价
      （因果发现 017、ORCA 023）；F 组织经验型=背景与挑战/组织设计/实践与案例/可迁移经验（El Capitan CoE 026）。外壳（AI 声明框/
      目录/统计卡/图卡图源/小结/作者与团队/参考资料/CSS 纪律）统一，模板见 `tmp_sc26comm/writer-prompt-template-v2.md`。
      9 slug：`gpu-faults-cloud-characterization`、`causal-failure-cascade-discovery`、`orca-steerable-observability`、
      `frontier-job-telemetry-dataset`、`llm-agents-hpc-telemetry-reliability`、`el-capitan-coe-application-readiness`、
      `multitentancy-ai-training-scalability`（用户指定拼写，非常规 multi-tenancy）、`wafer-net-interconnect`、`efaas-kernel-bypass-serverless`。
      **本轮新经验（实测）**：
      ① 批量 8 个 writer 并行起步阶段 7 个同时崩溃（025 存活）——分批 send_message 唤醒可恢复（保留各自上下文），
        并发高峰是诱因；② **tag 不能含斜杠**：「I/O 遥测」tag 导致 /tags/I/O 遥测/ 路由 `Missing parameter: name` 构建失败，
        tag 改「IO遥测」；③ 数字+单位/英文标识符在标题与统计卡中被拆行是高频 QA 返工点——nowrap span + stat span word-break:keep-all
        是标准修法；全角括号跨行会出孤「）」——统计卡文案尽量去掉外层括号；figcaption 孤字用 text-wrap:balance（pretty 对 3 字孤行无效）；
        ④ 导语/统计卡 pretty 只能缓解孤行，彻底修靠 nowrap 或改文案；⑤ 密码检查的 git grep 输出会混入工作区内容，归因必须直接
        grep 具体文件（9 篇 md 文本零命中；026 图 1 张 PNG 命中为连续 0x36 巧合字节，同上批，非泄漏）。
- [x] **SC26 通信论文解读 ×16（2026-12-04 发布）**：commit `be568f9`（80 文件：16 博文+64 图），
      443 SSH 推送成功、Actions 部署 success（run 47288965526）、线上 16 页全部 200、首页+page/2 收录。
      日期 = 批准当天 2026-12-04 错峰 13:00–16:45（每 15 分钟一篇）；分类 [论文研读]；图在 `public/assets/sc26comm/<NNN>/`；
      中间产物 `tmp_sc26comm/`（paper.txt/页面渲染/裁剪图/QA 截图/装配脚本 assemble_figs.py 与映射 map*.json）。
      **架构验证（第 0 步探针）**：新会话子 agent **可**显式派生 deepseek-flash 孙 agent（provider:'deepseek-official',
      model:'deepseek-flash'，孙 agent 名 writer-XXX/agent-N）→ 架构 A 成立：15 个 v4-pro writer 并行（subagent 工具一次性
      派生，非 workflow），各自派 flash 孙 agent 做本论文图定位/裁剪/复核，lead 只做装配与最终明暗 QA。
      **本次新经验（均实测）**：
      ① web-preview 部署静态站：Astro base 不改写主题手动拼的 href/src（文章卡片/导航/文章内 img/看板娘资源全是根路径）→
        部署后必须对预览目录全量 HTML 补 /preview/<id>/ 前缀（python 正则 `(href|src|action)="/((?:[^"#/]|%..)[^"]*)"` 跳过
        preview/ 与 // 开头）；Pagefind 搜索在预览内不可用（indexUrl 绑根），可接受；
      ② 每篇更新预览都要走「改 base→build→cp→恢复 base→build」两遍构建，漏了 base 就样式全丢（012 预览踩过）；
      ③ 长页分段截图（bcdp）：bcdp_screenshot 无视 Emulation override（截 Chrome 窗口），必须用 bcdp_script 里
        Playwright page.screenshot({path}) 落盘；Emulation.setDeviceMetricsOverride 跨 bcdp_script 调用会丢（每批截图一个
        调用内完成）；段间接缝被 sticky 页头遮 ~68px→重叠 ≥100px；页面 lazy 图未进视口不加载→截图前
        `img.loading='eager'` 并滚底预热；**giscus iframe 懒加载把页高 +219px 且时序不定→footer 段截图先隐藏 .giscus 再滚底**
        （截图前后 scrollHeight 一致才算稳）；CDP Emulation.setEmulatedMedia 在本链路（Windows Chrome 158 attach）有效，暗色是真媒体查询；
      ④ writer 批量返工点：<!-- more --> 前必须纯文本（两个 writer 在导语里塞了 span/strong 被返工）；094 篇连续 7 个 agent
        失败（原因未明，与文件内容无关）→ lead 兜底亲自写草稿（素材齐备时可行）；
      ⑤ 16 slug 与 URL：`microsecond-latency-gpu-collectives`（Every µs Matters）、`comm-avoiding-sparse-sketching`（038）、
        `smartreduce-smartnic-switch-allreduce`（039）、`distfp-in-network-fp-allreduce`（040）、`hccl-mtia-collectives`（047）、
        `sigmatrace-rdma-observability`（054）、`long-haul-rdma-collectives`（055）、`provisioning-ai-supercomputer-networks`（056）、
        `homomorphic-compression-collectives`（086）、`cocodiff-dit-inference-collectives`（088）、`spccl-sparsity-aware-collectives`（089）、
        `compression-at-10k-gpu-scale`（094）、`railx-hyperscale-network`（095）、`decoupled-quantization-gpu-collectives`（097）、
        `ordered-chaos-multipath-balancing`（111）、`mpcar-secure-allreduce`（174），线上
        https://nobugeveryday.github.io/<slug>/。
- [x] 看板娘打磨——2026-10 整体切换为 dsh-whale-musume 后自然解决：气泡自带尾巴；
      移动端经 BLOG PATCH 缩至 70%（140px）；原 Live2D 方案废弃
- [ ] 未来博文由用户投喂素材，鲸鱼娘按 blog-post skill 全流程处理（含隐藏/草稿档）
- [x] **GB 入围四篇解读（2026-11-27 发布）**：commit `9a89c69`（30 文件：4 博文+26 图），443 SSH 推送成功、Actions 部署后线上四页均 200 且
      首页收录、深层标记（nowrap/scroll-margin/点击看原图/91.4% 卡）线上复核通过。线上地址：
      https://nobugeveryday.github.io/exascale-star-by-star-galaxy/ ，
      https://nobugeveryday.github.io/exascale-liquid-metal-fusion-blanket/ ，
      https://nobugeveryday.github.io/crossing-12000-atom-barrier/ ，
      https://nobugeveryday.github.io/exascale-distillation-protein-structure/ 。
      SC'26 的 4 篇 2026 ACM Gordon Bell **入围**论文解读博文，
      由 4 个 v4-pro 写作子 agent 并行撰写 + lead 统筹（用户指定架构："你作为统筹管理这4个agent"，后追加"审阅也要交给
      4 个子 agent，它们再派生有视觉能力的子 agent"——实测**子 agent 无法派生 deepseek-flash**，视觉核验只能 lead 层做，见三节）。
      四篇（date=2026-11-27T13:00/14:00/15:00/16:00，分类 论文研读，标题《2026 Gordon Bell 入围解读：…》，AI 声明框统一
      说明"入围≠获奖，当届获奖为 FeMoco"；入围事实依据：RIKEN/IBM/东京大学官方新闻 + HPCwire + SC26 会议议程页）：
      ① 银河系逐星模拟（PHEASANT，Hirashima 等）slug `exascale-star-by-star-galaxy`，图 `public/assets/star-by-star-galaxy/`；
      ② 液态金属聚变包层（NekRS WCLL-TBM，Lan 等）slug `exascale-liquid-metal-fusion-blanket`，图 `public/assets/fusion-blanket/`；
      ③ 12,000 原子蛋白-配体（Merz/Cleveland Clinic+RIKEN+IBM）slug `crossing-12000-atom-barrier`，图 `public/assets/protein-ligand-12k/`；
      ④ El Capitan 蛋白质蒸馏（ElMerFold，Dryden/LLNL）slug `exascale-distillation-protein-structure`，图 `public/assets/protein-distillation/`。
      中间产物 `tmp_gb4/`（paper.txt / pages 240DPI 渲染 / crops / qa 截图）。QA 截图收图必须逐个 ls 核对文件名与时间戳
      （writer 会产出 `xxx-light-dark-*.png` 之类错误命名）。**发布注意**：同 FeMoco，`git add` 精确路径（.conda-env/ 未 ignore）。
- [x] **FeMoco 量子优势解读博文（2026-11-27 发布）**：
      解读对象 *Closing the FeMo-Cofactor "Quantum-Advantage" Gap with Exascale Supercomputers*
      （Shang 等，SC '26，2026 年 ACM Gordon Bell 奖，官方中文译名《利用E级超级计算机弥合铁钼辅基
      计算中的"量子优势"鸿沟》）。博文 `src/content/posts/论文研读/弥合FeMoco量子优势鸿沟.md`，
      slug `closing-femoco-quantum-gap`，标题《2026 Gordon Bell 奖解读：超算弥合 FeMoco"量子优势"鸿沟》。
      **用户审阅过程的重要决定（2026-11-27）**：① 结构由三部分改为四部分——应用用途/计算挑战/技术方法/
      实验解读（计算挑战专讲"要算什么、现有方法、各自局限"，吸收用户"为什么计算量大/为什么 DFT 不行"的疑问）；
      ② 用户最初把"关闭差距"否了，定稿用"弥合…鸿沟"（官方译法）；③ 逐轮问答式审阅：用户边读边问概念
      （FCI 怎么算、[4Fe-4S] 是什么、弱扩展与"只用完整负载"矛盾吗、QiankunNet 输入输出/训练推理、
      95% 算力为何在推理、耦合含义、训练样本数出处），多数讲解经用户批准整理进正文（名词课堂框/定位句/
      95% 机理段/512 万样本挪位），DFT-vs-FCI 对照与行列式复习留在聊天不进正文（用户指定）。
      7 张原图取自 PDF（Fig.1/2/3/4/5/6/8）裁入 `public/assets/femocofactor/`，白底卡片 + 逐图注明
      「图源：Shang et al., SC '26, © IEEE（原论文 Fig.N）」（用户同意用原图+标出处）。中间产物
      `tmp_femocofactor/`（页面渲染/裁剪/QA 截图/备选增补草稿 pending-additions.md）。
      **发布注意（已实测）**：`git add` 必须精确指定路径——工作区有未 ignore 的 `.conda-env/` 历史遗留，
      勿用 `git add -A`。
- [x] 隐藏文章导航「隐藏」→ /hidden/ 加密目录页（自动重建）——已上线
- [x] 英文扁平 slug、404 引导页、giscus、看板娘——均已上线
- [x] **DFT 教学项目（完结，2026-10-09 → 2026-10-11）**：教用户 DFT 入门以读懂 XLSDFT 论文（SC26 Gordon
      Bell）。7 课讲义+术语表+论文双语全文在 `tmp_dft_learning/`；用户已阅读第 1–6 课（第 1–3 课经聊天讲授，第 4–6 课用户直接读课件提问）（用户真实问答已收录 11 条（第 1 课 5 条：|ψ|² 概率密度/薛定谔方程抽象理解/吉他弦驻波/3N 坐标输入/输出意义；第 2 课：密度精确定义；第 3 课：KS 方程与四步拆解的关系；第 5 课：H×vector 与正交化成本的来由；第 6 课 2 条（2026-10-11，已并进正文）：g(λₙ) 占据函数与第 3 课 ρ=2Σᵢ|φᵢ|² 的零温等价（金属费米面硬台阶→σ 展宽）、密度矩阵非对角元"往来账/键级"理解）；用户以"讲下一课"方式推进，未逐课回答小测验），
      等用户下一步指令继续第 6–7 课。**教学方式（2026-10 用户决定）**：聊天纯文本无法渲染上下标，改为每课一个独立 HTML 课件（`tmp_dft_learning/lessons/lesson-0N.html`，由 `make_lessons.py` 从博文草稿抽取生成，含真上下标、悬停提示、插图明暗变体、折叠答案；本地服务器 http://127.0.0.1:8930/ 供用户浏览器阅读），用户在 HTML 里读课、回聊天提问。聊天记号约定（Unicode 单字母下标 + 中文词 + 括号上标）见 tmp 术语表笔记。**第 5–6 课 2026-10-10 大改**：第 5 课"第 ③ 步的细节：迭代法只做两种操作"段重排为"问题→答案→成本"四道工序叙事（幂迭代/滤波/正交化/RR 投影），CheFSI 对照移到段尾论文框，引号统一中文弯引号，② 成本口径改 O(N_d)–O(N_d²)；第 6 课整课重写为"O(N³) 是怎么一步步变成 O(N) 的"：三件套分工剧透 → 换变量/近视性(切空间许可证)/D&C(大问题→K 个小问题，K×常数=O(N))/CheFSI(压常数) → 旧流程 vs 新流程 SCF 五步对照表 → "20 亿年 vs 18 分钟"放大倍率表 → 论文 Fig.2 账单，两课均已过视觉验收。**2026-10-10 博客语境验收**：草稿曾混入相对路径 `img/scf-cycle.png`（课件页正常、博客页 404 裂图）已改 `/assets/dft/` 并重建复验；本地 `npm run build` 通过，`.post-body` 容器下表格满宽/表头灰底/2px 线均正常（正文列实际内宽 720px=760−2×1.25rem padding）；探针页切分必须保留完整 `<section class="dft-lesson">` 开标签与 `main.site-main>article.post>div.post-body` 容器链，否则假阳性（表格变窄/表头白/标签泄漏）；质检代理偶尔在仓库根留 `.qa7/`、`.tmp_slice/` 之类未加 tmp_ 前缀的裁图目录，发现即 mv 到 `tmp_qaN/`。**同日暗色验收+图像修正**：第 5–6 课暗色模式全过（表格/框体/图 1 图 3 暗色变体均正常）；图 3 暗色版一行小字对比度 4.0:1 修到 7.3:1——**SVG 里 `fill="..."` 属性会被 SVG 内 `<style>` 的类规则覆盖（类特异性更高），改字色必须用 `style="fill:..."`**；SVG 重渲染 PNG 流程：写无 margin 包装 html（bg 同主题色）→ Windows Chrome `--screenshot` 截 http 页（**Windows Chrome 读不了 WSL 的 file:// 路径，必须起本地 http.server 供图**）→ 像素解码验证目标区域再替换三处副本（figures 源/public/assets/dft/lessons img）。核心对照表列宽 16/30/34/20 → 19/29/33/19（第一列不再把"③ 解 KS 方程"断词），⑤ 标签改"混合/收敛"。**同日收尾**：slug 已正式改为 `dft-from-zero`（dist 正常出 `dft-from-zero/index.html`），学习后记已按真实学习轨迹写好初稿（7 课路线、第 5-6 课返工史、O(N³)→O(N) 三句话总结、疑问驱动心得），第 7 课+术语表+后记均已过博客语境视觉验收——只等用户宣布学会并审阅 HTML。**用户审阅服务器已预启动**：http://127.0.0.1:8944/dft-from-zero/（dist 目录，随构建自动最新；用户宣布学会后直接给这个 URL 审阅整页 HTML）。**2026-10-11 补充**：第 6 课"第一件"按用户反馈补写"为什么可以换"两步论证（信息不丢：D 对角=ρ/2 且携带占据子空间全部信息；写法合法：D 在本征基中=对角 g(λₙ)）；g(λₙ) 零温指示器解释与非对角元"往来账/键级"图景已并入正文。**公式排版（用户 2026-10-11 决定）**：公式一律用 e 的幂写法（不用 exp()），指数写竖分数（`.dft-formula .frac`：fnum/fden 上下堆叠、currentColor 1px 横线、fnum padding-bottom ≥0.06em 防贴线），如 D = g(H;μ,σ) = (1 + e^[(H−μI)/σ])⁻¹（⁻¹ 用 Unicode 上标字符）；本机 Windows Chrome 截图偶发 %TEMP% 中转丢文件，重试 1–2 次即可。**运维（2026-10-11 实测）**：隔夜 Windows 关机后 WSL 里所有 nohup 服务器全灭且 Windows 侧 localhost 转发失效（Chrome 报 ERR_CONNECTION_REFUSED）——重启机器后必须重启 8930（课件）/8944（审阅 dist）服务，并用 `cmd.exe /c curl.exe` 验证 Windows 侧连通再截图。**2026-10-11 用户宣布基本学会，进入发布前定稿**：博文标题改《从0开始的XLSDFT》（frontmatter title 带弯引号）、date=2026-10-11、三张手绘图→四张示意图（描述/导语/摘要三处）、dft-qa 标签"我当时的疑问"→"你可能想问"（CSS content 直引号内，全 7 课+博客页生效）；已全量构建+页顶视觉验收通过；**用户审阅后要求删改（同日）**：删掉文章开头长导语两段与"这篇文章是什么？"框（含 .dft-lead CSS 明暗两处）与"学习后记"整节——`<!-- more -->` 前保留一行摘要"从波函数到 1 亿原子：一份零基础读懂 XLSDFT（SC26 Gordon Bell）论文的学习全记录。"供首页卡片用；删除后页面结构=标题→元信息→一行导语→课程目录→七课→术语表，已重建+视觉验收通过。**审阅继续增改（同日）**：摘要行改为内容概括"为什么传统 DFT 只能算几千原子，XLSDFT 却能算 1 亿？七课拆解：……三件套。"（frontmatter description 同步，去除"学习记录"字样；#学习记录 标签仍在 tags 里，用户未要求删）；摘要后新增 `.dft-disclaimer` 免责声明框（"本内容完全由 AI 全自动生成，不对任何正确性负责……"），明暗双模式像素验收通过。**2026-10-11 已发布上线**：commit `ef0c3e8` post + `a47eff3` docs(memory)，443 SSH 推送成功、Actions 部署 success，线上 https://nobugeveryday.github.io/dft-from-zero/ 200 且含新标题。发布前密码检查：passwords.md 最后一行（6 字符）在既有仓库文件里命中 3 处——token 页 HTML 的十六进制密钥串中间（巧合子串）+ 2 个旧 PNG 二进制（巧合字节），本次新文件零命中，判定不算泄漏。QA 裁图/解码脚本类 tmp 目录（tmp_qa* 等）已全部清理，仅保留 tmp_dft_learning（教学中间产物）。另记 Chrome 截图坑：窗口高 3200–3300px 时页面中段会漏栅格化出纯白带（同 URL 复现、内容上移），长页截图窗口高取 ≥4000 或分段。博文《DFT从零入门记录》（slug `dft-from-zero` 已预留）草稿在
      `src/content/posts/论文研读/DFT从零入门记录.md`（slug 临时 `tmp-dft-rehearsal`，第 1 课已成稿、
      2–7 课已写全文+折叠参考答案，学习后记待用户宣布学会后补写），8 张图（4 明 4 暗：
      SCF 循环/长度尺度鸿沟/D&C 子域/三阶段工作流，已多轮视觉质检）在 `public/assets/dft/`。
      **用户审阅门：未经用户审阅 HTML 批准，不 commit 不 push**（当前全部变更未提交：
      `.gitignore` 的 `tmp_*`、博文、图片）

- [x] **PIC 教学项目（2026-10-18 发布）**：教用户读懂 Matrix-PIC（EUROSYS'26）与 POLAR-PIC（HPDC'26）。
      六章 HTML 课件 + 6 张示意图在 `tmp_pic_learning/`（保留 figures 源 SVG / lessons 课件 / make_lessons_pic.py / questions.md；PDF 提取文本、lessons.md、blog-draft.md、make_dark.py、fix_dark.py 已清）。
      博文《Matrix-PIC 与 POLAR-PIC：把 PIC 仿真搬到 SME 上》（slug `pic-matrix-outer-product-from-zero`，分类 论文研读）已上线 https://nobugeveryday.github.io/pic-matrix-outer-product-from-zero/。
      **SVG 明暗自适应踩坑**：用脚本对整份 SVG 做颜色替换（#hex→var()）时，会连 `:root{--bg:#xxx}` 的变量定义也替换成 `--bg:var(--bg)` 自引用 → 全图塌成黑；正确做法=先替换颜色、后插入变量定义；且 `:root` 改 `svg` 选择器、展示属性 `fill="var()"` 改 `style="fill: var()"`（presentation 属性对 var 支持不稳）。用户告知：LX2 芯片实际用的就是 SME（矩阵扩展），标题因此用 SME 而非 MPU。

## 七、本文件的维护规则

- 重要事项（用户决定、环境变化、踩坑解法）随手追加到对应小节，commit message 用 `docs(memory): ...`
- 待办完成打 [x] 并注明日期；新环境还原先读本文件（环境速查/QA 工具链都在这里）
