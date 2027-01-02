---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> 从 24 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [微软公开图像转 3D 模型 TRELLIS.3 项目页，权重尚未发布](#item-tech-news-1) ⭐️ 8.0/10
2. [Simon Willison 年度回顾：2026 年是 LLM 的“工具循环”之年](#item-tech-news-2) ⭐️ 8.0/10
3. [博客观点：AI 时代软件业的瓶颈可能是需求而非供给](#item-tech-news-3) ⭐️ 7.0/10
4. [18 KiB 的 C 代码实现无神经网络的语音活动检测](#item-tech-news-4) ⭐️ 7.0/10
5. [Godbolt 推出 OoOpsie:乱序 CPU 流水线交互式模拟器](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 承认误将 Claude 用户聊天标题及部分位置数据共享给反欺诈供应商 Sift](#item-tech-news-6) ⭐️ 7.0/10
7. [特斯拉首次公开演示第三代 Optimus：自主踢足球、协作抬沙发](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [对软件工程与 AI 保持乐观的十个理由](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 7.0/10
2. [比亚迪 2026 年销量超 460 万辆创新高，海外销量同比增长 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [微软公开图像转 3D 模型 TRELLIS.3 项目页，权重尚未发布](https://microsoft.github.io/TRELLIS.3/) ⭐️ 8.0/10

微软公开了其图像转 3D 生成模型系列下一代产品 TRELLIS.3 的项目页，该页面在 Hacker News 上获得 708 分、236 条评论的高热度讨论。截至讨论发生时，TRELLIS.3 的模型权重尚未发布，因此它目前是已公布的项目而非可直接下载使用的成果，实际能力尚待验证。评论区内围绕游戏资产制作和 3D 打印的实际工作流讨论，主要基于前代 TRELLIS 2 及其他现有工具的经验展开。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「TRELLIS 系列的前代模型」** TRELLIS 是微软此前推出的 3D 资产生成模型系列:第一代以文本或图像提示为条件,通过两阶段管线\(先生成稀疏结构、再为非空单元生成潜在向量\)输出网格、3D 高斯和辐射场等多种格式的高质量 3D 资产,代码已在 GitHub 开源。其上一代 TRELLIS.2 是一个 40 亿参数的开源图像生成 3D 模型,基于原生 3D VAE 与 16 倍空间压缩,可生成最高 1536³ 分辨率的 PBR 纹理资产,权重此前已可直接下载使用。

**「实际影响」** 由于权重未发布，游戏开发者与 3D 打印用户眼下无法实际使用 TRELLIS.3，基于 TRELLIS 2 的现有流程短期内也不会切换，有意采用者需关注权重发布节点。此外，参与讨论的开发者普遍反映，这类生成模型的直接输出通常面数偏高、效果略有偏差，需经低多边形化等整理流程才能作为游戏可用资产，规划接入时应预留该环节。

**「社区讨论」** 开发者 jjcm 详细描述了基于 TRELLIS 2 的生产管线：在其大逃杀游戏 promptknight 中让玩家用提示词生成皮肤，经图像生成模型、渲染 45 段动画视频再做骨骼映射，且该流程可适配任意身体结构而非仅限标准人形。kodefreeze 则表示其游戏开发工作流已可用 Astra 6.3 与 Fable 5.2 完全跳过这类 3D 生成模型，另有用户报告用 AI 为家人生成并打印 20 个带名牌的餐巾架、用 Astra 为孩子的玩具制作模型配件的经历，显示此类工具在业余 3D 打印场景已实际可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ...</a></li>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft/TRELLIS: Official repo for paper ...</a></li>
<li><a href="https://microsoft.github.io/TRELLIS.2/">TRELLIS.2: Native and Compact Structured Latents for 3D ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#3D generation`, `#game development`, `#computer graphics`, `#Microsoft`

---

<a id="item-tech-news-2"></a>
### [Simon Willison 年度回顾：2026 年是 LLM 的“工具循环”之年](https://simonwillison.net/2027/Jan/1/2026-in-llms/) ⭐️ 8.0/10

Simon Willison 于 2027 年 1 月 1 日发布其第四篇年度 LLM 趋势回顾，将 2026 年定性为“工具循环之年”：智能体已成为一种实用的软件类别，而“在多轮对话循环中运行工具以达成目标”被他视为 LLM 最重要的能力。他据此把前沿模型分为三级：2025 年 11 月的“智能体级”（GPT-5.1 与 Claude Opus 4.5，能可靠驱动 Codex、Claude Code 等编码工具循环）、2026 年 6 月的“目标级”（Claude Fable 5、Opus 5.5、GPT-6 Astra，给定工具即可强行达成目标），以及 2026 年 11-12 月的“想象级”（Claude Opus 5.6、GPT-6.3 Astra、Gemini 4 Neon，他称“只要能想象且可行，它们就能构建”）；SpaceX 于 12 月 31 日宣布的 Grok 5 尚未正式发售，其性能仅凭厂商自己的基准测试。文章还声称 AI 实验室找到了以代码为核心的业务模式（Anthropic 完成万亿美元 IPO）、软件工程实践已被改写（95% 代码由 AI 编写不再令人惊讶）、开放权重模型仅落后 3-6 个月，并讨论了智能体安全漏洞激增、密码学风险与“递归自我改进”的初步迹象。需要注意，所提供的原文在章节列表后即被截断，其中解决黎曼猜想、秘密破解现代密码学等惊人论断均属作者的个人判断，原文未附完整论证细节，应视为观点而非已独立核实的事实。

rss · Simon Willison · 1月1日 23:58

**「背景」** 西蒙·威利森\(Simon Willison\)自 2023 年起每年发布一篇 AI 年度总结，本文是该系列的第四篇，前三篇分别回顾了 2023、2024 与 2025 年，链接见原文。“工具循环”这一主线承接其此前论述：他在 2024 年的回顾中抱怨各方对“agent\(智能体\)”一词定义莫衷一是，又在 2025 年 9 月指出“智能体即循环运行工具以达成目标的系统”已成为一个可信的定义，本篇正是检验该模式在 2026 年的实际成效。文中“令 Anthropic 完成万亿美元 IPO”的说法有外部报道佐证：2026 年 11 月 18 日 Anthropic 以每股 83 美元定价上市、募资逾 810 亿美元，发行估值约 1.1 万亿美元\(完全稀释口径约 1.5 万亿\)，上市首日股价上涨 34%,收盘时完全稀释估值约 1.76 万亿美元。

**「编码代理选型面临密集换代」** 依赖编码代理的开发团队面临的直接后果，是前沿模型选型在约五周内被连续重排：11 月 18 日的 Gemini 4 Neon、12 月 11 日的 GPT-6.3 Astra、12 月 21 日的 Claude Opus 5.6 相继发布，另有 Grok 5 于 12 月 31 日公布但尚未正式开放。按独立机构 Artificial Analysis 的综合智能指数，Claude Opus 5.6 以 65 分登顶（GPT-6.3 Astra 61 分、Gemini 4 Neon 59 分、上一代 Opus 5.5 仅 55 分），且单 token 价格保持不变；OpenAI 自称 GPT-6.3 Astra 完成同等任务所需 token 减少近一半，但这属于厂商说法，尚缺独立验证。比较稳妥的做法是：在续订或绑定某家供应商之前，用自有工作负载重新跑分，并对照 12 月集中发布的各模型公开 API 定价（如 Sonnet 5.6、Gemini Helium、Mistral 5、GLM-5.4 等）核算成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.axios.com/2026/11/18/anthropic-ipo-1-trillion">Anthropic valued at over $1 trillion in historic IPO - Axios</a></li>
<li><a href="https://www.reuters.com/legal/transactional/anthropic-prices-blockbuster-ipo-83-share-source-says-2026-11-18/">Anthropic valued at $1.5 trillion as IPO raises record $81 ...</a></li>
<li><a href="https://www.cnn.com/2026/11/19/business/live-news/anthropic-ipo">Anthropic valued at $1.76 trillion after historic first day ...</a></li>
<li><a href="https://academy.codearia.com/en/articles/claude-opus-5-6-benchmarks-vs-astra-neon">Claude Opus 5.6 benchmarks vs GPT-6.3 Astra and Neon</a></li>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://limitdigest.com/guides/new-ai-models-december-2026/">New AI Models December 2026: Prices and Release Dates</a></li>

</ul>
</details>

**标签**: `#llms`, `#ai-agents`, `#software-development`, `#year-in-review`, `#ai-industry`

---

<a id="item-tech-news-3"></a>
### [博客观点：AI 时代软件业的瓶颈可能是需求而非供给](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 7.0/10

2027 年 1 月 1 日发表在个人博客上的一篇文章提出一个逆向命题：在 AI 代码生成工具大量产出代码的当下，软件业真正的约束可能不是代码供给，而是对软件的需求。这是一篇观点性文章而非实证研究，其针对性在于当前关于 AI 生成代码涌入市场的讨论——若瓶颈确在需求侧，单纯提高代码产能并不解决问题。该文在 Hacker News 上引发了 468 条评论的讨论，议题集中在应用商店饱和、B2B 与 B2C 需求差异以及“软件需求”到底指什么。

hackernews · lokicik · 1月1日 15:43 · [社区讨论](https://news.ycombinator.com/item?id=51147917)

**「供给侧瓶颈假设的由来」** 数十年来，业界的普遍假设是软件开发昂贵、缓慢且充满不确定性，构成供给侧瓶颈——只要能更快、更便宜地生产软件，未被满足的需求就会随之释放。近年快速兴起的 AI 代码生成工具正是这一思路的直接延伸，使“软件可以被大量低成本地生产”从设想变成需要检验的现实问题。

**「对开发者的影响」** 对开发者与软件公司而言，如果该论点成立，AI 编码工具压缩的是生产成本而并不自动创造市场空间，竞争重心将从“更快写出代码”转向识别未被满足的真实需求，选题与需求验证的重要性相应上升。不过这目前仍是观点而非经过验证的结论，具体决策还需结合自身市场的实际需求信号来检验。

**「社区讨论」** 评论区的核心分歧在于这一框架是否成立：duzer65657 反驳称“软件从来都是用软件解决问题，而非生产代码”，AI 出现之前应用商店就已被大量低价值山寨应用填满，因此供需框架并没有抓住要点。其他评论者则选择细化论点：vmg12 认为 B2B 软件对效率提升的需求近乎无限（每月花 20 美元能省 25 美元就值得采购）而 B2C 接近零和博弈，simonw 自述在让同事安装公司一款计划发布的消费级应用 alpha 版时发现部分人手机存储已满、需先删照片才能腾出空间，jppope 则认为这是“紫牛”式局面——与其下载不合用的现成应用，不如用 AI 为具体场景定制专属工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/">What If The Bottleneck Is Software Demand , Not Supply ?</a></li>

</ul>
</details>

**标签**: `#software-economics`, `#ai-code-generation`, `#industry-analysis`, `#app-market-saturation`, `#b2b-vs-b2c`

---

<a id="item-tech-news-4"></a>
### [18 KiB 的 C 代码实现无神经网络的语音活动检测](https://arxiv.org/abs/2612.49265) ⭐️ 7.0/10

一篇 arXiv 论文（编号 2612.49265）及其配套 GitHub 仓库 cnbeining/code-vad 展示了一个仅约 18 KiB 的语音活动检测器：它由手工编写的 C 语言数字信号处理（DSP）代码构成，不含神经网络，论文称其通过迭代式启发式学习流程、针对固定评估门槛反复精炼而成。这类非神经 VAD 面向嵌入式等资源受限音频系统，可作为 Silero VAD 等神经网络方案的轻量替代，但它检测的是“是否有人声”而非语音内容本身。需要注意的是，其相对神经网络方案的速度与精度优势目前尚无独立基准证实。

hackernews · freelaptops · 1月1日 20:54 · [社区讨论](https://news.ycombinator.com/item?id=51152038)

**「背景」** 语音活动检测（voice activity detection，VAD）是音频系统中的基础预处理环节，用于判断音频流中何时出现人声；它并不识别说话内容，实际作用更接近于把人声从背景噪声中区分出来。此前这一任务的主流方案是神经网络模型，例如广泛使用的 Silero VAD（其 v5 以 ONNX 权重形式发布），这类模型依赖外部运行时，内部决策难以审计或解释。能否用可读的显式代码而非不透明权重完成同样的检测，正是理解这项纯 C 实现受到关注的技术背景。

**「对嵌入式语音检测选型的影响」** 需要在资源受限设备上部署语音活动检测的开发者多了一个体积差距悬殊的备选：这个 18 KiB 的纯 C 实现已公开在 GitHub（cnbeining/code-vad），而常用神经方案 Silero VAD 的 JIT 模型约 2 MB，体积相差约百倍。但采用前应在目标平台上实测：一位 Hacker News 评论者的基准测试显示 Silero VAD 开箱即更快，这份 C 代码需要调整编译器选项后才获得 60% 的提速，说明默认构建的性能并不占优。同时要留意适用范围——评论者提醒它只判断是否有人声活动、不做语音识别，且这类检测本质上更接近把语音与背景噪声区分开，选型时需确认这符合应用需求。

**「社区讨论」** 用户 dangoodmanUT 的非正式基准给出喜忧参半的结果：他报告称开箱即用时 Silero VAD 更快（列出的数字为 180ms 对 150ms），且需要编译器调优才能让该实现提速 60%，但这只是单人测试而非严格评测。其他评论者则做了范围澄清：jstanley 提醒该项目做的是语音活动检测而非语音转文字，wodenokoto 结合自身研究经验指出，VAD 实质上更接近“对非背景噪声的判别”而非真正的语音识别；Britefury 还引用论文第一节的描述，预测未来几个月会出现更多这类基于启发式学习的论文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.49265">code-vad: Explainable Pure-Code Streaming Voice Activity ...</a></li>
<li><a href="https://github.com/snakers4/silero-vad">GitHub - snakers4/silero-vad: Silero VAD: pre-trained ...</a></li>

</ul>
</details>

**标签**: `#voice-activity-detection`, `#signal-processing`, `#embedded-systems`, `#machine-learning`, `#c-programming`

---

<a id="item-tech-news-5"></a>
### [Godbolt 推出 OoOpsie:乱序 CPU 流水线交互式模拟器](https://ooopsie.dev/) ⭐️ 7.0/10

Compiler Explorer 作者 Matt Godbolt 发布了 OoOpsie\(ooopsie.dev\),一个在浏览器中交互式可视化 CPU 乱序执行流水线的模拟工具,内置大量不同型号的 CPU 供用户实验对比。该工具已实际上线可用,并非仅停留在计划阶段;Godbolt 称它是自己“退休计划”的结晶,只是赶在退休之前完成了。他同时说明网站是在大量 AI 辅助下编写的,并在 xania.org 的博客文章中提供了更多细节。

hackernews · mattgodbolt · 1月1日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51146566)

**「什么是乱序执行」** 乱序执行（out-of-order execution）是现代 CPU 提高性能的关键微架构技术：处理器并不按程序书写顺序逐条执行指令，而是在数据和执行单元就绪时动态重排指令，以隐藏访存等延迟，因此仅凭源码或汇编很难推断指令在运行期的真实时序。这一主题此前主要以讲座和视频形式讲解，例如 Computerphile 的《How CPUs do Out Of Order Operations》一期，以及作者 Matt Godbolt 本人在 GOTO 2024 大会上的演讲《What Every Programmer Should Know about How CPUs Work》。

**「对开发者与教学场景的实际影响」** 对于需要理解或调优机器代码性能的开发者和讲授计算机体系结构的教师,OoOpsie 在现有工具生态之外提供了一个可直接在浏览器中交互观察乱序执行、并可在多种 CPU 类型间切换的可视化选择。已有工具仍各有分工:llvm-mca 基于 LLVM 的调度模型在命令行静态分析机器代码在特定 CPU 上的性能,适合脚本化工作流;uiCA 则基于 uops.info 数据与详细流水线模型,预测基本块在较新 Intel 微架构上的吞吐量。需要量化吞吐预测或命令行输出的用户可继续使用这两者,而以直观演示和教学探索为主要目标的场景是 OoOpsie 更直接的受益点。

**「社区讨论」** 有评论者指出,若只需要命令行形式的输出,llvm-mca 可以给出类似的流水线时间线信息\(并附上实际运行示例\),说明同类微架构分析工具此前已经存在;另有体验者认为该工具适合讲解乱序执行、是有价值的教具,但在手机屏幕上信息过于密集,并建议去掉在他看来既模糊又缓慢、也看不出必要性的 3D 界面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=BVNx3wtJ9vs">CPU Pipeline - Computerphile - YouTube</a></li>
<li><a href="https://llvm.org/docs/CommandGuide/llvm-mca.html">llvm-mca - LLVM Machine Code Analyzer - LLVM</a></li>
<li><a href="https://uops.info/uiCA.html">uiCA - uops.info</a></li>

</ul>
</details>

**标签**: `#computer-architecture`, `#out-of-order-execution`, `#developer-tools`, `#cpu-simulation`, `#visualization`

---

<a id="item-tech-news-6"></a>
### [Anthropic 承认误将 Claude 用户聊天标题及部分位置数据共享给反欺诈供应商 Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 7.0/10

Anthropic 在官方支持页面承认，曾无意中将用户的聊天、项目及 Artifacts 标题，并在部分情况下连同移动设备位置数据，发送给用于检测虚假账户与欺诈的外部供应商 Sift。受影响范围为 2024 年 6 月至 2026 年 12 月期间的 Claude 网页版和桌面版以及 Claude Code，Claude API 等入口未受影响。Anthropic 表示“Sift 不需要这些数据，我们本不应发送”，目前正与 Sift 合作从其系统中删除相关数据，Sift 也称不会用这些标题训练模型。首席技术官 Rahul Patil 已就过去一周披露的两起隐私事件公开道歉，并承诺在未来数天至数周内公布用户隐私工作原则、全面审查所有供应商合作并重新审视数据收集实践——这些属于公开承诺，而非已完成的工作。

telegram · zaihuapd · 1月1日 03:23

**「Sift 的风控角色与另一起隐私事件」** Sift 是 Anthropic 委托用于检测虚假账户与欺诈行为的第三方反欺诈供应商，Claude 网页版、桌面版、Claude Code 及移动端的数据会经过这条风控链路，而 Claude API 等入口未涉及，这构成理解本次共享范围的技术前提。需要说明的是，Anthropic 首席技术官 Rahul Patil 的公开道歉针对的是过去一周披露的两起隐私事件，本次来源仅详述了聊天标题与位置数据共享这一起，另一起事件的具体内容未在来源中说明。

**「影响与应对」** 在受影响时间段（2024 年 6 月至 2026 年 12 月）内使用过 Claude 网页版、桌面版或 Claude Code 的用户，其聊天标题可能已被传输给 Sift，部分移动端用户还涉及位置数据；移动端用户需将应用升级至 1.260709 或更高版本以完成修复。依赖 Claude API 的组织不受此事件影响，但在评估 Claude 的第三方数据共享风险时，可等待 Anthropic 承诺公布的供应商审查结果与数据收集披露作为依据。

**标签**: `#privacy`, `#Anthropic`, `#Claude`, `#data-security`, `#AI-industry`

---

<a id="item-tech-news-7"></a>
### [特斯拉首次公开演示第三代 Optimus：自主踢足球、协作抬沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉当地时间 12 月 31 日发布视频，首次公开演示第三代人形机器人 Optimus，画面中机器人完成了 1v1 踢足球，以及与同伴配合抬起三人座沙发的任务。特斯拉声称所有动作均由机器人依靠机载摄像头和本地 AI 算力自主完成、无人工远程操控，但这是厂商在自家演示视频中作出的声明，目前没有独立测试或第三方验证。马斯克预计该版本将于 2027 年底开始向外部企业客户交付；加州弗里蒙特工厂已在 2026 年 10 月启动早期生产，该版本暂未开放销售，售价也尚未公布。

telegram · zaihuapd · 1月1日 05:58

**「背景」** Optimus 是特斯拉的人形机器人项目，此次公开演示的是其第三代，说明该产品线已在前两代的基础上持续迭代。在这次演示发布之前，加州弗里蒙特工厂已于 2026 年 10 月启动该机器人的早期生产，但该版本暂未开放销售，也没有公布售价。

**「对采购方的影响」** 对有意引入人形机器人的企业客户而言，现阶段无法据此产品下单：第三代 Optimus 未开放销售、未公布售价，2027 年底向外部企业客户交付也只是马斯克给出的预期时间表，而非确定的出货承诺。其&quot;全自主、无远程操控&quot;的说法来自特斯拉自行发布的 159 秒演示视频，尚无独立验证，采购决策应等待第三方实测结果或官方规格与定价发布后再行评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://teslabytes.net/news/2026-12-31-tesla-flexes-optimus-gen-3-autonomy-with-soccer-demo-as-frem/">Tesla Debuts Optimus Gen 3 with Autonomous Soccer Demo as ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#humanoid-robots`, `#Tesla`, `#Optimus`, `#embodied-AI`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [对软件工程与 AI 保持乐观的十个理由](https://seangoedecke.com/reasons-to-be-optimistic/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月2日 00:00

**「背景」** 作者自述 2018 年的工作还是手写代码，到 2026 年亲手写的已不过几百行，照此推演 2030 年公司可能没必要再付他工资。面对这一悲观前景，他列出十个保持乐观的理由，但明言这些多为推理而非实证。

**「方案」** 结构性理由：国际象棋等领域 AI 超越人类后，人机组合仍在数十年内强于 AI 单独作战，软件若循同样路径，职业空间犹存；LLM 也奖励专业积累，正如数学突破来自用 AI 的数学家，最好的 vibe-coded 游戏出自 AI 出现之前的开发者。就工作本质，作者认为工程师的职责是让代码契合公司价值观而非产出“最优代码”，而 bug 是社会建构的，判断其轻重需要理解公司里的人，恰是 AI 欠缺的语境；AI 眼下也有明显品味短板，纯 vibe coding 作为多年期维护策略未被证明，首批尝试可能灾难性失败，不应被 Twitter 演示带偏。需求端他援引杰文斯悖论：即使 2028 年每百万行代码只需一名工程师，代码总量若增长数个数量级，工程师人数未必减少；AI 网络攻击还可能迫使传统上缺乏软件投入的公司养常备工程团队做灾备，他估计这或使行业规模翻倍。他另列三种 AI 进步受限的可能——训练撞墙（剩余技能偏品味、难建训练环境）、安全上限（工程能力与攻击能力耦合，过强的代理可能因危险不能放行）、监管冻结（美国舆论反 AI，AI 或像核电被冻结），并认为三者可能性都不大，最后提醒大变革时期几乎所有人的预测都以失败告终。

**「启示」** 作者并未断言乐观必然应验，而是指出“AI 取代工程师”的悲观叙事同样是缺乏证据的推演——工业革命时人们曾预言永久性大规模失业与饥荒，AI 对软件工程的冲击大概率也以难以预料的利弊交织收场。

**标签**: `#ai`, `#llms`, `#software-engineering`, `#career`, `#industry-outlook`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，OpenAI 第三季度运营亏损 135 亿美元（含股权激励支出），超过 Anthropic 自 2021 年成立以来的运营亏损总和。由于 OpenAI 尚未上市，该数据来自媒体报道、未经审计确认；公司仍计划于 2027 年上半年上市，并已于 2026 年 6 月秘密提交 IPO 申请文件。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 尚未上市，本次财务数据来自媒体报道、未经审计文件确认，公司已于 2026 年 6 月秘密提交上市申请文件。据《华尔街日报》此前报道，OpenAI 三季度收入约 100 亿美元、较二季度增长约 50%，但运营亏损规模仍超过当季收入。

**「影响」** 在 OpenAI 据报正以约 1.2 万亿美元估值洽谈上市前新一轮私募融资的背景下，潜在 IPO 与私募市场投资者将把这一未经审计的巨额亏损作为评估其估值合理性与烧钱速度的重要参照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wsj.com/business/earnings/openai-continues-to-suffer-heavy-losses-as-revenue-rises-to-10-billion-d2a96bbb">Exclusive | OpenAI Continues to Suffer Heavy Losses as ...</a></li>
<li><a href="https://www.ft.com/content/27509db8-b032-4437-9b2a-e909f466022f?syn-25a6b1a6=1">OpenAI weighs funding round at $1.2tn valuation before IPO</a></li>
<li><a href="https://www.fool.com/investing/2026/10/24/openai-nears-125-trillion-valuation-what-that-tells-investors-ahead-of-a-potential-2027-ipo/">OpenAI Nears $1.25 Trillion Valuation. What That Tells ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI industry`, `#operating loss`, `#IPO`, `#Anthropic`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量超 460 万辆创新高，海外销量同比增长 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪 1 月 1 日公布，2026 年累计销量达 4,605,774 辆，同比增长 0.073%，创历史新高并蝉联中国及全球新能源汽车销量冠军；其中乘用车及皮卡海外销售 1,852,552 辆，同比增长 76.5%，略超年内从 130 万辆上调至 180 万辆的目标。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 比亚迪 2026 年国内销量一度明显承压：2 月其销量曾同比下滑 36%，当月海外销量历史性反超国内。海外扩张也是当年中国车企的共同趋势，零跑全年全球交付超 100 万辆（同比增长超 68%）、海外出口超 24 万辆，中国汽车出口曾在 10 月创单月纪录。

**「影响」** 在国内销量近乎持平、市场竞争加剧的背景下，海外市场已成为比亚迪的主要增长引擎，其 76.5% 的海外增幅也将持续推高中国汽车出口的整体规模。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/050/695.htm">2026 年 全 年 及 12 月汽车 销 量 / 交付汇总： 比 亚 迪 460 万 辆 、吉利 312...</a></li>
<li><a href="https://post.smzdm.com/p/anvzezk3/">比 亚 迪 2月 销 19...</a></li>
<li><a href="https://chinaevpro.com/news/byd-overseas-sales-continue-strong-growth-as-global-expansion-accelerates">BYD Overseas Sales Continue Strong Growth as... | China EV Pro</a></li>
<li><a href="https://autossey.cn/blog/china-auto-export-surge-2026-07-02">China Auto Export Surge in June 2026 | BYD Overseas Sales</a></li>

</ul>
</details>

**标签**: `#BYD`, `#EV sales`, `#auto industry`, `#overseas expansion`, `#annual results`

---