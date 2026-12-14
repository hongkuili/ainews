---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 34 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Dropbear SSH 时序侧信道漏洞可致 ECDSA 私钥泄露（CVE-2026-146431）](#item-tech-news-1) ⭐️ 8.0/10
2. [GPT-6.3 Astra 实测：动画视频靠代码与静态图像生成](#item-tech-news-2) ⭐️ 8.0/10
3. [Rust 去中心化主张引发“单一实现”利弊之争](#item-tech-news-3) ⭐️ 7.0/10
4. [开源项目让 OnePlus Pad 2 Pro 原生启动 macOS](#item-tech-news-4) ⭐️ 7.0/10
5. [Gravity Linux 宣布支持 M4 Mac 与 Vulkan 1.4](#item-tech-news-5) ⭐️ 7.0/10
6. [Azure 多区域存储故障持续逾 8 小时，微软暂停常规部署](#item-tech-news-6) ⭐️ 7.0/10
7. [豆包手机助手今晚下线系统级智能体服务](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [三部门：2027 年起小汽车、摩托车等消费税改在零售环节征收](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Dropbear SSH 时序侧信道漏洞可致 ECDSA 私钥泄露（CVE-2026-146431）](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 8.0/10

被追踪为 CVE-2026-146431 的时序侧信道漏洞影响广泛部署于路由器与嵌入式设备的 Dropbear SSH 守护进程，报告称攻击者可利用计时差异远程提取 ECDSA 私钥。据 Hacker News 评论者的分析，泄漏对象似乎仅限主机（host）私钥，最坏情况是攻击者能够冒充服务器，而非直接获得系统的未授权访问。缓解因素是 OpenWrt 过去与现在的所有稳定版本默认均未启用 ECDSA（近期快照版本除外），因此默认配置下的 OpenWrt 设备不受影响；但评论者指出，大量不会获得固件更新的嵌入式设备仍构成难以修补的长期暴露。所提供材料未说明受影响版本、补丁状态或利用所需的具体条件，在启用 ECDSA 的 Dropbear 部署中应关注上游修复进展。

hackernews · cyphar · 12月14日 00:31 · [社区讨论](https://news.ycombinator.com/item?id=50883369)

**「背景」** Dropbear SSH 是一款为嵌入式和资源受限环境设计的轻量级开源 SSH 服务器，常用于路由器固件（如 OpenWrt）等场景，部署范围很广。ECDSA 是一种基于椭圆曲线的签名算法，常用于 SSH 的主机与用户身份验证；所谓时序侧信道（timing side-channel），是指运算耗时可能泄露与密钥相关的信息，攻击者通过测量大量连接的响应时间即可逐步还原私钥。本次漏洞位于 Dropbear 内置的 libtomcrypt 加密库，攻击者可借此恢复 P-256 ECDSA 密钥，2026.95 之前的版本受影响，修复随 2026.95 版本发布。

**「影响与应对」** 对在路由器、Yocto 构建的系统等嵌入式环境运行 Dropbear SSH 的运维者而言，该漏洞意味着攻击者可通过网络时序分析远程提取 ECDSA 主机私钥，有报道称约 1500 个连接即可完成提取；据社区分析，最坏后果是服务器身份伪造，而非直接获得未授权访问。由于大量老旧设备不再收到固件更新，这部分部署将长期处于无法修补状态，任何监听公网的 Dropbear 实例是首要风险点，报道特别提醒运行在 32 位硬件上的对外实例。可行措施是升级到 Dropbear 2026.95：修复已随 OpenWrt 软件包更新和 Debian LTS 进入主流嵌入式与 Linux 生态，OpenWrt 因捆绑 libtomcrypt 也会在更新中一并获得修复；对暂时无法升级的设备，可参照 OpenWrt 的做法关闭 ECDSA 主机密钥或不将 SSH 暴露在公网——社区讨论指出 OpenWrt 历来稳定版默认未启用 ECDSA，其稳定版用户受影响有限。

**「社区讨论」** 评论中的主要分歧在于实际暴露面：circularfoyers 查证称 OpenWrt 所有过去与现在的稳定版默认均禁用 ECDSA，更新该包的 PR 还顺带默认启用了 P-384；alde 则推测泄漏仅限主机私钥，最坏后果是服务器冒充而非直接入侵。与之相对，asveikau 强调 Dropbear 存在于大量永不会收到固件更新的设备中，cozzyd 担心此类系统（常经 Yocto 等构建）若在公网监听 SSH 风险更大——以上均为评论者的个人判断，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li>Dropbear CVE-2026-146431: ECDSA key leak and the 2026.95 fix</li>
<li>Dropbear SSH Flaw CVE-2026-146431 Exposes ECDSA Keys in 1,500 Connections — Chip Dispatch</li>
<li>Dropbear SSH timing flaw lets attackers extract ECDSA private keys over the network | MLQ.ai</li>
<li>Dropbear SSH Flaw CVE-2026-146431 Exposes ECDSA Keys in 1,500 Connections — Chip Dispatch</li>
<li>Dropbear SSH Bug CVE-2026-146431 Leaks Private Keys | The CyberSec Guru</li>

</ul>
</details>

**标签**: `#security`, `#cryptography`, `#side-channel`, `#ssh`, `#embedded-systems`

---

<a id="item-tech-news-2"></a>
### [GPT-6.3 Astra 实测：动画视频靠代码与静态图像生成](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

Simon Willison 在 12 月 13 日的博文中报告，OpenAI 的 GPT-6.3 Astra 开放使用约 48 小时，其 2D/3D 动画与建模能力迅速成为最受瞩目的亮点之一；他在 ChatGPT iOS 应用的全新 Work 会话中使用 GPT-6.3 Astra Ultra，复现了 Matthew Berman 的提示词「Make the most AI-slop video you possibly can」，生成了一段 30 秒动画视频。由于 OpenAI 已于今年早些时候退役专用视频模型 Sora，Astra 的实现方式是代码加静态图像生成：先用 image\_gen 工具生成六张三联画参考图（Willison 推测底层为 11 月 4 日发布的 ChatGPT Images 2.6，但该工具不暴露具体版本号），再编写定制动画引擎，共 1,635 行 C++、660 行 Python、158 行 JavaScript，包括眼泪流体模拟 tears.h、纯代码生成金币与钞票的 money.h、通过变形鹈鹕腿部图像模拟蹬车动作的 cycling.h，配音采用 CMU Flite、配乐采用 FluidSynth、字幕由 Node 脚本渲染。Willison 称这是他用过的模型中第一个主动倾向使用 C++ 的，而鹈鹕骑自行车的彩蛋源于 ChatGPT 记忆功能在未经询问的情况下隐式注入其个人上下文，他重申不喜欢该功能。需要说明的是，所提供的源文在字幕代码处被截断，文中预告的 3D 建模实验与更完整的技术分析并未呈现，上述能力判断来自 Willison 的单次上手体验，而非独立评测或基准测试。

rss · Simon Willison · 12月13日 22:16

**「背景：Sora 停用后，视频生成改走“代码 + 静态图像”路线」** 理解这则消息的前提是：OpenAI 已于今年早些时候正式停用其专门的视频生成模型 Sora，因此 Astra 的动画输出并非来自专用的端到端视频模型。据 Willison 的拆解，其实现路径是先用静态图像生成工具 image\_gen 生成多张参考图（他推测底层模型为 11 月 4 日发布的 ChatGPT Images 2.6，但该工具并未公开确切版本号），再由模型自行编写 C++、Python 和 JavaScript 代码来驱动画面动画、合成语音旁白与生成配乐。

**「对开发者的影响」** OpenAI 已于今年早些时候停用 Sora,Astra 的动画输出因此走的是“静态图像 + 自写代码”路线，而非原生视频模型：先由图像生成工具产出参考图（工具未暴露具体版本，Willison 推测是 11 月 4 日发布的 ChatGPT Images 2.6），再用模型生成的 C++、Python 和 JavaScript 代码完成动画、语音与字幕渲染。对开发者而言，这条路径完全可复现：Willison 已将全部构建脚本（1635 行 C++、660 行 Python、158 行 JavaScript）及提取出的图像生成提示词发布到 GitHub 的 zero-likes 仓库，可直接下载研究或复用。另有一个行为层面的提醒：Willison 发现 ChatGPT 的记忆功能会在用户未要求的情况下把个人上下文（如他惯用的“骑自行车的鹈鹕”基准）悄悄注入对话并影响输出，他重申对该功能的反感；在意输出可控性的用户应检查并管理记忆注入的内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/13/astra-is-a-beast/">GPT - 6 . 3 Astra is a beast at video creation and 3 D modeling</a></li>

</ul>
</details>

**标签**: `#openai`, `#gpt-6-3-astra`, `#generative-video`, `#3d-modeling`, `#llm`

---

<a id="item-tech-news-3"></a>
### [Rust 去中心化主张引发“单一实现”利弊之争](https://jyn.dev/rust-needs-to-decentralize/) ⭐️ 7.0/10

一篇题为《Rust Needs to Decentralize》的博文于 2026 年 12 月 13 日经 Hacker News 传播,主张 Rust 项目应将开发与治理去中心化;截至统计时该帖获得 237 分和 151 条评论。这是观点主张而非已落地的变更:目前没有任何新编译器、分叉或流程改动随之发布。争论的核心是 Rust 长期依赖单一官方编译器实现的“单一栽培”模式,究竟是这门语言最大的优势,还是治理与演进的隐患。

hackernews · emschwartz · 12月13日 15:46 · [社区讨论](https://news.ycombinator.com/item?id=50877748)

**「Rust 的集中式治理与 RFC 流程」** Rust 长期采用集中式的开发模式：rustc 是事实上的唯一主流编译器实现，语言层面的变更需以 RFC 提案形式提交，由官方语言团队 T-lang 审议决定。博文称，语言类 RFC（与工具链类 RFC 相对）的决策速度在各类提案中最慢且还在逐年变慢，这正是作者认为集中化拖慢语言演进、进而主张去中心化和鼓励多实现并存的直接依据。

**「影响」** 对 Rust 开发者而言，这场关于去中心化的争论已有一个具体的现实参照：GCC 项目下的替代编译器 gccrs 在 2024 年 11 月就由 Rust 官方博客正式介绍过，但该项目至今仍处于早期阶段，目标尚且只是能够编译 Rust 官方测试套件，还远未达到可替代 rustc 的成熟度。这意味着“鼓励分叉”的主张目前并不能立即给开发者带来一个可用的第二编译器，更现实的影响落在兼容性上：任何第二实现都需要以官方测试套件和现有 crate 生态作为兼容基准，而 LWN 的报道也显示，gccrs 团队仍在试图说服社区接受替代编译器的价值，说明这一方向本身就存在争议。

**「社区讨论」** 评论区以质疑为主:dboon 认为单一编译器的“单一栽培”正是 Rust 最大的优势,一旦出现第二个编译器或生态系统,这一特质便不复存在;Arch485 则以 C 语言“业已完成”仍可长期使用为例,质疑语言停滞是否真是问题。staplung 另外指出论证缺口:作者用 Swift、Go、Python 对比 Rust 的 RFC 决策速度,却未证明那些语言决策更快是因为去中心化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jyn.dev/rust-needs-to-decentralize/">Rust needs to decentralize</a></li>
<li><a href="https://rust-gcc.github.io/">GCC Front-End For Rust | Alternative Rust Compiler for GCC</a></li>
<li><a href="https://web.archive.org/web/20241107210109/https://blog.rust-lang.org/2024/11/07/gccrs-an-alternative-compiler-for-rust.html">gccrs : An alternative compiler for Rust | Rust Blog</a></li>
<li><a href="https://lwn.net/Articles/997483/">Cohen: gccrs : An alternative compiler for Rust [LWN.net]</a></li>

</ul>
</details>

**标签**: `#rust`, `#open-source-governance`, `#programming-languages`, `#compilers`, `#community`

---

<a id="item-tech-news-4"></a>
### [开源项目让 OnePlus Pad 2 Pro 原生启动 macOS](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 7.0/10

GitHub 用户 yzddmr6 开源的 onepluspad-2pro-macos 项目展示了在 OnePlus Pad 2 Pro（一款非苹果的 ARM 安卓平板）上原生引导启动 macOS，让这款设备的拥有者和硬件移植爱好者可以在其上尝试苹果桌面系统。据 Hacker News 评论区转述，该项目 README 的安装说明并非传统的 shell 命令，而是一条供 AI 智能体执行的提示词，暗示移植过程借助了 AI 辅助；这一细节以及项目的实际可用性目前都缺乏独立验证。提交者 subtlemuffins 另在评论中补充，同一台平板也可以运行社区 Linux 发行版 erhai-distro（JohnTheFarm3r 开发）。该项目仍是小众爱好者尝试：哪些硬件功能正常工作、系统是否稳定到可日常使用，均未在资料中说明。

hackernews · subtlemuffins · 12月13日 21:00 · [社区讨论](https://news.ycombinator.com/item?id=50881180)

**「背景」** ARM 版 macOS 此前只在苹果自研的 Apple Silicon 芯片上获得官方支持,把它移植到高通等第三方 ARM 平台一直是硬件移植领域难度很高的挑战。项目 README 介绍,本次的目标设备 OnePlus Pad 2 Pro 搭载的骁龙 8 Elite,CPU 性能介于苹果 M2 与 M3 之间,为运行 macOS 提供了相近的硬件基础。在此之前,同一款平板\(型号 OPD2413,代号 erhai,即 SM8750P\)已出现面向主线 Ubuntu/Linux 的移植工作,需要 ColorOS C.34 或 C.35 固件以及处于活动状态的 A 槽分区,说明该设备的第三方系统底层支持已有一定铺垫。

**「影响：新的移植工作流与硬件门槛」** 对想做类似移植的开发者，最直接的影响体现在工作流上：该项目 README 中的安装入口不是一条 shell 命令，而是一段 AI 代理提示词，这意味着复现这类系统移植需要搭建能让 AI 代理在目标硬件上自主执行测试的自动化环境，而非逐步手敲命令；评论中已有开发者（Wowfunhappy）询问这种硬件测试框架如何搭建，并表示对把旧版 Intel 版 macOS 移植到新 x86 系统感兴趣。可复现范围目前很窄：移植仅针对 OnePlus Pad 2 Pro 一款设备，且尚无证据表明各硬件功能已完整或稳定，另有用户反映在美国零售渠道几乎找不到这款平板在售，设备获取构成实际门槛。该新闻的提交者还在讨论中补充，同一台平板也能运行社区 Linux 发行版 erhai-distro，为拿到设备的人提供了第二条非安卓路线。

**「社区讨论」** 讨论中最受关注的是“安装说明是智能体提示词而非 shell 命令”这一点：Wowfunhappy 追问 AI 智能体在操作系统移植的早期阶段如何对目标硬件进行自主测试（他本人有意将旧版 Intel macOS 移植到新 x86 设备），mortenjorck 则称这种 README 写法是“时代的怪异信号”，并表示自己在美国找不到售卖 OnePlus Pad 2 Pro 的渠道。zakisaad 则感叹，这类项目虽然进展很快，但过去亲自动手调试、修复问题所带来的技术锻炼机会可能正在流失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md">onepluspad - 2 pro - macos /README.en.md at main...</a></li>
<li><a href="https://reporank.net/en/repo/yzddmr6-onepluspad-2pro-mainline.html">Ubuntu Desktop for OnePlus Pad 2 Pro - Open Source Project Profile...</a></li>

</ul>
</details>

**标签**: `#macOS`, `#ARM`, `#hardware-porting`, `#AI-agents`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [Gravity Linux 宣布支持 M4 Mac 与 Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux 项目在其自发布的博客公告中宣称,该发行版已可在搭载 Apple M4 芯片的 Mac 上运行,并提供 Vulkan 1.4 支持。由于消息仅来自项目方自身,所提供的材料中没有独立测试或第三方验证,实际支持范围与完成度尚待确认。公告标题同时包含“M5 发布在即”的字样\(很可能指 Apple 下一代 M5 芯片\),这部分说法在现有材料中同样无法核实。该帖子在 Hacker News 上引发 249 条评论,讨论集中于音频安全架构的对比以及代码能否进入上游内核等实质性问题。

hackernews · ADevWithAnIdea · 12月13日 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**「背景：苹果芯片 Mac 上的 Linux 支持脉络」** Gravity Linux 是一个基于 Fedora、面向 Apple Silicon Mac 的桌面发行版，其公告页面称本次支持覆盖全部 M4 系列设备和 MacBook Neo。在它之前，苹果芯片 Mac 上的 Linux 支持主要由 Asahi Linux 项目推动，该项目通过对苹果硬件进行逆向工程提供内核与驱动支持，评论中被反复对比的扬声器安全监控程序 speakersafetyd 就出自 Asahi。另外，Hacker News 上的讨论提醒，这份公告标题突出了 M4 支持，但正文说明相关支持仍处于 alpha 阶段，且有讨论称目前已出现三个相互竞争的 Mac Linux 项目。

**「实际影响」** 对持有 M4 Mac、希望运行全开源系统的用户,Gravity Linux 声称的 Vulkan 1.4 支持目前只能通过安装该项目自身的发行版获得:评论者指出其改动尚未进入上游主线、能否合并仍无定论,其他发行版暂时无法直接受益。鉴于该声明仅出自项目自发布博客、缺乏独立验证,准备将其作为日常系统的用户应等待第三方实测;作为参照,Asahi Linux 曾在 Vulkan 1.4 规范发布当日就提供通过一致性认证的实现\[tool-3-2\]。另有一位评论者报告此类方案目前似乎无法完全移除 macOS,迁移后仍需在设备上保留一份 macOS 环境。

**「社区讨论」** 评论者 amluto 认为 Gravity 的音频守护进程 beatdropd 是一个真正的内联 DSP,在处理输出采样的同时监测传感数据,这比 Asahi Linux 的 speakersafetyd——一个读取传感数据、在扬声器面临风险时切断或衰减音频的带外监控——“出色得多”,不过这只是个人技术判断,并非经过验证的结论。面对帖中不少对 Asahi 的负面评价,cavoirom 提醒这些“vibe-coded”\(主要由 AI 生成\)的发行版使用的正是 Asahi 上游的补丁,而 Asahi 的重心本就是将其工作上游化以惠及各发行版;ethin 等用户希望这些 Mac 相关成果进入上游主线,以便在任意 Mac 上运行任意发行版,另有评论者称从目前情况看似乎仍无法完全移除 macOS。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M 4 Class Macs with Vulkan ... — Gravity Linux</a></li>
<li><a href="https://news.ycombinator.com/item?id=50880229">Linux for M 4 Macs with Vulkan 1 . 4 ; M5 Launch Imminent; Gravity ...</a></li>
<li>Linux on Apple Silicon Macs: Asahi Makes It Possible</li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#vulkan`, `#open-source`, `#hardware-support`

---

<a id="item-tech-news-6"></a>
### [Azure 多区域存储故障持续逾 8 小时，微软暂停常规部署](https://m.sohu.com/a/1114383788_313745) ⭐️ 7.0/10

微软 Azure 的部分存储基础设施在多个区域出现故障，已持续超过 8 小时，导致部分存储资源无法访问，并波及依赖相关基础设施的其他云服务。微软表示目前没有证据表明事件与网络安全攻击有关，初步判断故障可能与近期的软件或配置变更有关，确切原因仍在调查中。作为应对措施，微软已暂停常规部署活动并启动服务器恢复程序，但全面恢复时间尚未确定。

telegram · zaihuapd · 12月14日 00:59

**「背景」** Azure 存储是 Azure 云平台的底层存储服务，大量其他 Azure 云服务依赖它存取数据，因此当这种基础组件在多个区域同时失效时，故障会沿依赖关系向上传导，这正是微软所称“多项依赖服务受影响”的技术背景。据 CNBC 报道，微软确认故障始于周日约 17:30（UTC），波及多区域的 Azure 存储基础设施及多项依赖服务；后续报道称微软表示故障在约 11 小时后已基本缓解，而印度最大航空公司 IndiGo 的官方清单显示已有 293 个国内航班因此取消。2024 年的 CrowdStrike 事件也曾造成与微软相关的大规模宕机，但其成因是第三方安全软件的错误更新触发 Windows 大面积蓝屏，与本次 Azure 自身存储组件故障的机制不同。

**「影响」** 影响已超出云平台范围:据 CNBC 同日报道,印度最大航空公司 IndiGo 因一场全球性微软服务中断取消了超过 250 个原定周一执行的航班,印度民航部称正在

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2024_CrowdStrike-related_IT_outages">2024 CrowdStrike-related IT outages - Wikipedia</a></li>
<li><a href="https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html">India&#x27;s largest airline cancels flights amid global Microsoft outage</a></li>
<li><a href="https://shiftdelete.net/en/azure-storage-outage-indigo-flights-cancelled">Azure Storage Outage Eases After 11 Hours; IndiGo... - ShiftDelete.Net</a></li>
<li><a href="https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html">India&#x27;s largest airline cancels flights amid global Microsoft outage</a></li>

</ul>
</details>

**标签**: `#azure`, `#cloud-outage`, `#microsoft`, `#infrastructure-reliability`, `#storage`

---

<a id="item-tech-news-7"></a>
### [豆包手机助手今晚下线系统级智能体服务](https://o.doubao.com/NaviX-Ultra) ⭐️ 7.0/10

豆包手机助手发布公告，称将于 12 月 14 日晚 22 点下线系统级智能体服务，涉及努比亚 M153 与 NaviX Ultra 两款机型，核心的读屏与模拟点击功能将随之停用。服务下线后，受影响用户只能改用普通豆包 App 和语音助手；公告未说明原因，也未提供退换货方案，仅让用户联系努比亚客服。据该 Telegram 频道所述，此前微信、淘宝、支付宝、美团、拼多多等主要应用已拒绝接入，另有大量 App 拒绝让豆包代替用户操作；新的接入文档转向 Android 系统接口，由应用方自行开放功能，账号、数据和交易留在原 App 内。该频道未附官方公告链接，下线原因未获证实，应用拒绝接入的说法目前也缺少独立来源。

telegram · zaihuapd · 12月14日 06:22

**「什么是豆包系统级智能体」** 豆包系统级智能体是约一年前随努比亚 M153 与 NaviX Ultra 两款机型上线的“代点代滑”功能：AI 读取手机屏幕内容并模拟点击、滑动，代替用户直接操作手机上的各类应用。此次被收回的正是这套系统级读屏与模拟点击能力，该功能自上线到停用仅存续一年左右。

**「对用户与生态的影响」** 努比亚 M153 与 NaviX Ultra 的用户是直接受影响方：今晚 22 点后机型上的系统级智能体（读屏加模拟点击）将停用，只能退回普通豆包 App 和语音助手，而公告未说明原因、也未提供退换货方案，仅为该功能购机的用户留下联系努比亚客服这一条路径，能否获得补偿需用户自行与厂商协商。兼容性方面，此前 10 月的多篇报道显示，微信、支付宝、淘宝、美团、快手、拼多多等 150 余款应用以及部分银行、运营商应用已明确拒绝接入，新接入文档转向由应用方通过 Android 系统接口自行开放功能、账号数据和交易留在原 App——在主流应用不配合的情况下，这类系统级智能体短期内难有可用的操作生态。

<details><summary>参考链接</summary>
<ul>
<li>上线刚满一年，豆包手机助手收回“代点代滑”功能|豆包手机助手团队|字节跳动|努比亚|系统级智能体_新浪新闻</li>
<li>上线刚满一年，豆包手机助手收回“代点代滑”功能|豆包手机助手团队|字节跳动|努比亚|系统级智能体_新浪新闻</li>
<li>豆包手机尴尬了！155款应用拒绝接入，包括微信支付宝</li>
<li>150多款App拒绝“豆包手机”，智能体争夺超级应用，从抢流量转向谈合作|gui|大模型_网易订阅</li>
<li>150余款应用拒绝接入，微信美团支付宝向豆包手机说“不”|自动化|AI|UI|曹操出行|语音助手_新浪新闻</li>

</ul>
</details>

**标签**: `#ai-agents`, `#doubao`, `#bytedance`, `#android`, `#platform-ecosystem`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [三部门：2027 年起小汽车、摩托车等消费税改在零售环节征收](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 7.0/10

财政部、海关总署、税务总局 12 月 14 日联合发布公告，自 2027 年 1 月 1 日起，小汽车、摩托车、游艇及贵重首饰和珠宝玉石的消费税由生产（进口）环节改至零售环节征收，消费者无需办理消费税纳税申报；烟花爆竹消费税改为在生产（进口）和批发环节分别按 10%和 5%征收，合计税率仍为 15%。

telegram · zaihuapd · 12月14日 09:34

**「政策背景」** 消费税的“征收环节”指商品在链条上哪个阶段缴税，目前小汽车等品目是在生产（进口）环节缴纳、收入主要归中央财政，这次把缴税时点从出厂端推迟到零售端，即“征收环节后移”。该调整源于国务院此前印发的调整中央与地方收入划分改革推进方案，方案要求将部分在生产（进口）环节征收的消费税品目逐步后移至批发或零售环节，并稳步下划地方，以拓展地方收入来源。

**「影响」** 自 2027 年起，小汽车、摩托车、游艇和贵重首饰的零售商将承担在销售环节征收消费税的义务，相关合规工作从生产企业转向零售端；有专家认为，征收环节后移并逐步下划为地方税种后，可能促使地方政府下更大力气刺激消费。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://food.cnr.cn/gstj/20260512/t20260512_527617253.shtml">寻找“ 消 费 ”的锚点：一场牵动万亿利益的 税 制突围_ 央 广网</a></li>
<li><a href="https://www.shui5.cn/article/a0/58017.html">shui5.cn/article/a0/58017.html</a></li>
<li><a href="https://m.mp.oeeee.com/a/BAAFRD000020240724978281.html">专家解读 消 费 税 改革：直播打赏等高端服务可探索纳入征 收 范围</a></li>

</ul>
</details>

**标签**: `#China tax policy`, `#consumption tax`, `#auto industry`, `#retail sector`, `#fiscal policy`

---