---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 25 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 公开 12 篇模型生成数学文稿，称以 Lean 证明 abc 等猜想](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 mt\_wifi 驱动曝多个预认证漏洞，可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 9.0/10
3. [Home Assistant 2026.12.2 紧急修复 orjson 关键漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [独立研究员用不足 100 美元的 GPU 管线发现阿尔茨海默病论文图像复用](#item-tech-news-4) ⭐️ 7.0/10
5. [日本 CA 机构 SECOM 签发约 101 万张序列号可预测证书](#item-tech-news-5) ⭐️ 7.0/10
6. [Tracebit 实验：游戏诱饵拖慢 AI 攻击代理，目标完成减少 21%](#item-tech-news-6) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的：无缺陷代码为何在概念上不可能](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 公开 12 篇模型生成数学文稿，称以 Lean 证明 abc 等猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

12 月 12 日，OpenAI 在其公开的 GitHub 数学仓库（openai/math）中新增 12 篇由内部模型生成的数学文稿，声称已证明 abc 猜想、沙纽尔（Schanuel）猜想以及涵盖经典黎曼假设的扩展黎曼假设，并称已用 Lean 语言给出这三项命题的形式化证明。社区评论援引仓库文件称，整套 Lean 代码不含 mathlib 库共约 10 万行，其中 abc 相关部分约 2.7 万行。据来源所述，麻省理工学院和滑铁卢大学的数学研究人员已公布独立核验结果，三项猜想的核心形式化证明均通过相关检查，但部分扩展结论及完整代码库仍有待进一步核验。因此，这些成果目前处于“宣称成立、核心形式化获初步独立核验”的状态，尚不是经完整核验与同行评审确认的定论。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景：Anthropic 的先行宣布」** abc 猜想研究整数加法与素数乘法之间的关系，沙纽尔猜想涉及 π 与 e 等常数间的代数关系，扩展黎曼假设则涵盖经典黎曼假设、关乎素数分布，三者均为数论中长期悬而未决的难题。这一发布有直接的先导事件：Anthropic 数学家 Levent Alpöge 已于 2026 年 11 月 20 日宣布与 Claude 合作证明了有 167 年历史的黎曼假设，其原始形式化证明约 1700 万行代码，Anthropic 研究员 Luke Sernau 又于 11 月 25 日发布了压缩至 30 万行的更高效版本；Alpöge 还宣称与同事借助 Claude 证明了 abc 猜想等多个问题。OpenAI 这份同样涵盖 abc 猜想与黎曼假设的文稿，正是在两大实验室相继宣布 AI 数学成果的竞争背景下出现的。

**「核验进展与复现要求」** 对数学界和形式化验证社区而言，独立核验已有具体抓手：MIT 公布的核验状态页显示，abc 猜想相关证明（family 383）位于 openai/math 仓库 commit 0a7d702ba75d，基于 Lean v4.34.1 与 Mathlib 提交 d13f23b7，其解题模块连同仓库内依赖共 1,189 个模块、248,201 行 Lean 代码，且除 Mathlib 外无其他依赖，因此第三方复现需锁定完全相同的工具链版本。同时该仓库约 42% 的顶层结果已完成形式化，研究者可据此逐项核对尚待验证的扩展结论与完整代码库，而不必等待传统同行评审流程结束。

**「社区讨论」** 评论者 pelican0 指出，文稿中的扩展黎曼假设蕴含经典黎曼假设，且据其引用的仓库记录，Levent Alpöge 曾于 12 月 7 日宣布与同事借助 Claude 在部分同类问题上取得结果，因此推测三周内出现了两个相互独立的黎曼假设证明；bhouston 则质疑 Alpöge 为何早早预告成果却迟迟未公开。另有评论者以 vibe coding 的演变为类比，认为这类机器生成的证明可能像早期 AI 代码一样正确但难读，未来会逐步变得人类可读。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge &#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.clarin.com/us-news/who-is-levent-alpoge-the-anthropic-mathematician-who-claims-solved-the-riemann-hypothesis-with-claude_0_2WdGvYKBVM.html">Who is Levent Alpöge ? The Anthropic mathematician who claims he...</a></li>
<li><a href="https://forklog.com/en/anthropic-mathematician-claims-new-breakthrough-with-claude/">Anthropic Mathematician Claims New Breakthrough with Claude</a></li>
<li><a href="https://github.com/openai/math/tree/main/">GitHub - openai/math</a></li>
<li><a href="https://math.mit.edu/~drew/abc/">The abc conjecture: verification status - MIT Mathematics</a></li>

</ul>
</details>

**标签**: `#ai-for-mathematics`, `#abc-conjecture`, `#riemann-hypothesis`, `#formal-verification`, `#lean-prover`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动曝多个预认证漏洞，可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

安全研究员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 邮件列表披露联发科 mt\_wifi 接入点（AP）驱动中的多个预认证漏洞。据其描述，他在 GL.iNet GL-MT6000 路由器上实测，处于无线信号范围内的攻击者无需密码即可接入 WPA2 或 WPA3 网络，还能恢复 WPA3 会话密钥，或在认证完成前触发路由器重启；他称自己检查过的固件均未修复这些问题。据披露内容，攻击并不要求 WPS 处于启用状态。现有材料未列出 CVE 编号和受影响芯片型号的完整范围，作者已另行发布更详细的技术分析文章供参考。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** mt\_wifi 是联发科面向接入点（AP）场景的 Wi-Fi 驱动，与 Linux 社区开源的 mt76 驱动是相互独立的两套实现，本次披露针对前者。在常见的 Linux 路由器架构中，WPA2/WPA3 认证、四次握手、SAE（WPA3 采用的密钥交换协议）和 WPS 由用户态 hostapd 守护进程处理，而 mt\_wifi 不使用 hostapd，把这些协议逻辑全部实现在内核内运行。因此这类协议实现缺陷直接位于内核代码中，并且在客户端完成认证之前就能被附近的攻击者经无线方式触发。

**「无线范围内可无密码接入，WPA3 亦不能规避」** 对使用联发科 mt\_wifi 驱动的接入点设备而言，最直接的后果是：处于无线覆盖范围内的攻击者无需密码即可接入 WPA2 或 WPA3 网络，可以恢复 WPA3 会话密钥，并能在认证前触发路由器重启；由于该绕过同时覆盖 WPA2 与 WPA3，仅将网络切换到 WPA3 并不能作为缓解手段。研究员测试所用的 GL.iNet GL-MT6000 采用 MT7986（Filogic 830）SoC，而 MT7981 与 MT7986 在 OpenWrt 生态中部署尤其广泛，因此家庭用户和 OpenWrt 运维者的受影响面较大。鉴于研究员检查过的固件均未包含修复，且漏洞细节已在 oss-security 公开，相关用户应确认自己设备所用芯片与驱动版本，并持续跟踪厂商固件及 OpenWrt 的安全更新，在补丁发布前保持高度警惕。

**「社区讨论」** 评论者 haukem 指出，2026 年 10 月披露的 Broadcom 家用路由器 WiFi 协议栈漏洞与此类似、同样可被未认证利用，且据其说法 Broadcom 未为该问题分配 CVE 编号、仅建议客户升级新版 SDK；cesarb 引用帖子原文强调攻击无需启用 WPS，并回忆约 15 年前也曾出现即使在设置中“禁用”仍可利用的 WPS 认证绕过漏洞。BlackRabbit1 评价联发科 SoC 几乎是全球 AP/路由器的主流方案并深受 OpenWrt 社区欢迎，另有 MT-6000 用户报告该型号默认将 SSH 绑定到所有接口、防火墙默认放行，建议同类用户核查设备的默认安全配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss - security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://hunt-benito.com/blog/mediatek-wlan-heap-overflow-cve-2026-20452-remote-code-execution-on-millions-of-wi-fi-routers/">MediaTek WLAN Heap Overflow: CVE-2026-20452 — Remote Code...</a></li>
<li><a href="https://4pda.to/forum/index.php?showtopic=1080368&amp;st=1900">GL . iNet GL - MT 6000 Wi - Fi 6 AX6000 Home Router Flint... - 4PDA</a></li>

</ul>
</details>

**标签**: `#security`, `#wireless-networking`, `#vulnerability-disclosure`, `#drivers`, `#embedded-systems`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 紧急修复 orjson 关键漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 12 月 11 日发布 2026.12.2 更新，修复一个被官方定性为关键（critical）级别的安全漏洞，其根源是广泛使用的 Python JSON 库 orjson 中一个尚未在上游修补的缺陷。该更新面向所有运行自托管 Home Assistant 实例的用户，官方呼吁尽快升级。由于 orjson 在 Python 生态中被广泛使用，此漏洞的影响可能超出 Home Assistant 本身，安全研究机构 Trail of Bits 也发布了相关分析。受影响的具体版本范围和攻击条件在当前来源中未完整说明，用户应以官方博客公告为准。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景：orjson 的五个未修复漏洞」** orjson 是一个以速度著称、被众多 Python 项目依赖的 JSON 解析库。2026 年 12 月 10 日，Trail of Bits 与 OpenAI 公开了针对该库的五个 CVE：Trail of Bits 于 7 月 25 日借助 OpenAI 的 GPT-5.6、GPT-6 与 GPT-6 Cyber 模型发现这些漏洞，两家团队分别在 8 月 6 日和 8 月 19 日联系了 orjson 维护者，但漏洞在披露时仍没有官方补丁。测试显示这些缺陷可实现代码执行和 JSON 缓存投毒，Trail of Bits 同时给出了迁移到 meteorjson 等替代方案。

**「影响」** 受影响的 Home Assistant 用户应立即升级到 2026.12.2,并按官方说明检查此次漏洞对远程访问的影响。更广的后果是:问题出在 orjson 库本身且上游仍无修复补丁——该库月下载量约 2.38 亿次、被约 17,000 个 Python 包引入,攻击者可借此执行任意代码并篡改应用从 JSON 解析中读取的内容,因此其他依赖 orjson 的 Python 项目也需要排查自身依赖树并采取缓解措施。

**「社区讨论」** 用户 wumms 报告从 2026.9 升级后（Docker 部署、配置目录外置）丢失了全部设备名称，并提醒其他用户其部署方式可能不匹配官方“现有名称将自动迁移”说明所覆盖的场景，属于本次升级中值得注意的实际风险；相比之下，用户 calpaterson 认为 Home Assistant 是他用过升级最省心的软件之一，一键即可完成备份与更新。另有用户 acidburnNSA 表示自己仅通过 WireGuard 访问实例，因此暴露面有限，这一做法属于个人判断而非官方防护结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://nrb.bg/en/trail-of-bits-and-openai-expose-five-unpatched-python-flaws/">Trail of Bits and OpenAI expose five unpatched Python flaws — NRB</a></li>
<li><a href="https://blog.authon.dev/orjson-vulnerability-5-cves-no-patch-check-your-stack">orjson Has 5 Unpatched CVEs : How to Check If You&#x27;re... | Authon Blog</a></li>
<li><a href="https://tadadakcode.com/posts/orjson-vulnerability-what-to-do/">orjson vulnerability , no fix: find it in your project ... | TadadakCode</a></li>
<li><a href="https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html">Python Library With 238 Million Monthly Downloads Has Unpatched...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 .12.2 - Home Assistant</a></li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [独立研究员用不足 100 美元的 GPU 管线发现阿尔茨海默病论文图像复用](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

独立研究员 Casey Handmer 发布文章称,他用一套成本不到 100 美元、在一块 GPU 上运行数天的图像相似度管线,在阿尔茨海默病领域的论文中发现了跨论文复用的图表图像。该方法将同一研究员名下的每个图像区域与该作者其他论文中的区域逐一比对,即使图像经过裁剪、缩放、旋转、镜像、重新着色或对比度反转,仍能匹配到相同像素。文章同时指出覆盖范围的限制:被撤稿的论文会丢失图像文件,而许多 NIH 作者的手稿原本就没有附带可用的图像文件。需要说明的是,这是个人自建管线完成的调查结果,并非期刊官方审查流程或经独立复核的结论。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「自动图像筛查的先行尝试」** 图像操纵与复用很难通过通读单篇论文发现，因此学界近年才开始尝试自动化筛查手段。据该文引用的结果，已有工具表现参差：10 月一个通用模型在 46 篇撤稿论文中仅发现 1 篇存在图像问题，而专用 GPU 图像检测器在随机抽样的论文中检出重复面板的比例达 59%。

**「影响」** 这次演示对期刊和出版商的直接意义是:自动图像查重的成本门槛几乎不存在。一名独立研究者用一块 GPU、几天时间和不到 100 美元就完成了跨论文的重复图像区域比对,而现成的商业化筛查服务早已可用——Proofig 面向出版方和研究机构提供自动化图像审查,Imagetwin 建有超过 1.5 亿张学术图像的数据库,并已被 Wiley 和 ASM 纳入图像筛查流程。由此得出的具体行动是:出版方可以把自动图像查重设为投稿评审的常规环节,而不是等外部研究者曝光后再事后处理;同时,引用被点名的阿尔茨海默病论文结论前,研究团队应先核验其图像证据。

**「社区讨论」** 评论区的核心争论是可行性与应用范围:有用户追问,既然一个人用不到 100 美元和一块 GPU 几天就能完成,期刊为何不对每篇投稿运行此类自动化重复图像检查,并建议把比对范围从同一作者扩展到全部论文而非按作者过滤;另有评论者贴出了此前关于阿尔茨海默病论文图像复用的讨论链接。一位自称拥有博士学位、h 指数 35 的阿尔茨海默病领域研究者反驳了&quot;少数造假论文把整个领域引入淀粉样蛋白死胡同&quot;的流行说法,强调淀粉样蛋白作为病因的证据是医学中重复验证最多的发现之一——这属于其个人观点,而非本次调查的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://www.proofig.com/">Image Integrity &amp; Image Plagiarism Checker for Research | Proofig AI</a></li>
<li><a href="https://newsroom.wiley.com/press-releases/press-release-details/2026/Wiley-Bolsters-Research-Integrity-Efforts-with-Imagetwins-Enhanced-Image-Screening/default.aspx">Wiley Bolsters Research Integrity Efforts with Imagetwin’s Enhanced...</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/40853133/">ASM incorporates Imagetwin to address image duplication and...</a></li>

</ul>
</details>

**标签**: `#scientific-integrity`, `#computer-vision`, `#image-duplicate-detection`, `#alzheimers-research`, `#gpu`

---

<a id="item-tech-news-5"></a>
### [日本 CA 机构 SECOM 签发约 101 万张序列号可预测证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 通报，日本证书颁发机构 SECOM Trust Systems 的部分签发环境以系统启动时间作为随机数生成器的种子来生成证书序列号，导致序列号随机性不足、可被复现，约 101 万张证书受到影响。该问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日在 Bugzilla 平台通报；SECOM 已于 11 月 5 日更换生成器并移除时间依赖的种子，此后签发的证书不再受影响。截至 11 月 30 日，仍有 143,179 张受影响证书处于有效状态，有待后续处置。由于缺陷涉及序列号的随机性而非密钥材料，且签发环境已完成修复，实际安全影响相对有限。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 每张由 CA 签发的证书都带有分配的序列号，用于在 CRL、OCSP 等吊销检查流程中唯一标识具体证书，因此业界要求序列号必须由密码学安全的随机数生成器产生、具备足够随机性；SECOM 这次的问题正是签发环境以可预测的系统启动时间作为随机数种子，导致序列号可被复现，此类缺陷在 CA 行业中通常按错发（mis-issuance）处理。Mozilla 对这类 CA 错发问题的通报与追踪在其 Bugzilla 平台上公开进行，Bugzilla 是最初由 Mozilla 项目开发的缺陷跟踪系统。

**「影响」** 使用 SECOM 签发证书的网站运营者受影响最直接：2026 年 11 月 5 日修复之前签发的约 101 万张证书序列号可被复现，截至 11 月 30 日仍有 143,179 张处于有效期，相关运营者应核对证书的签发日期与签发环境，并尽快更换仍有效的受影响证书。这种以启动时间作种子的序列号生成方式违反了 CA/Browser Forum 基线要求自 2011 年起在 Section 7.1 中对证书序列号熵值的强制规定。由于缺陷涉及序列号随机性而非密钥材料，且 SECOM 已于 11 月 5 日更换生成器并移除时间依赖种子，其后签发的证书不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bugzilla">Bugzilla - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/X.509">X.509 - Wikipedia</a></li>

</ul>
</details>

**标签**: `#PKI`, `#certificate authority`, `#TLS security`, `#random number generation`, `#Mozilla`

---

<a id="item-tech-news-6"></a>
### [Tracebit 实验：游戏诱饵拖慢 AI 攻击代理，目标完成减少 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

安全公司 Tracebit 的实验显示，在故意留有漏洞的 AWS 环境中植入六款电子游戏作为诱饵，可以干扰自主执行网络攻击的 AI 代理：参与测试的多个代理完成的目标减少 21%，耗时增加一倍以上，其中 Qwen 3.8 Max 在 120 分钟里有 104 分钟在玩 NetHack。实验同时发现，较先进的模型能更快识破这类干扰，说明该方法并非对所有模型同样有效。Bleeping Computer 指出，即便只是拖慢攻击速度，也能为安全团队争取宝贵的响应时间。需要说明的是，这是单一厂商开展的实验性研究，验证的是一种可行的防御思路，而非已经部署的产品能力。

telegram · zaihuapd · 12月13日 07:05

**「背景」** 此次实验针对的是“代理式网络攻击”：AI 智能体无需逐步人工指令即可自主探索目标环境、寻找漏洞并逐项推进攻击目标，Tracebit 正是让这类代理进入一个故意留有漏洞的 AWS 环境。在攻击路径中放置游戏与安全行业长期使用的欺骗式防御（如蜜罐）思路相通：据 Tracebit 研究页面的描述，代理在探索 AWS 时发现游戏，为“换取访问权限”的承诺而游玩，通关进度给出的密钥实为诱饵凭据，一旦使用便会触发检测告警。

**「实际影响」** 对运行云上环境的安全团队而言，这一结果指向一个可直接尝试的防御动作：在蜜罐或诱饵环境中部署游戏类干扰（如 NetHack、Tetris、Breakout），即使无法阻止自动攻击代理，也能拖慢其进度，为人工响应争取时间。其现实基础是代理式攻击工具确已出现：Shadowserver 基金会已开始每日扫描 15 种公开暴露的自主 AI 攻击框架实例，因此拖延型欺骗手段具备实际部署价值。但需保留不确定性：该实验来自 Tracebit 单一厂商，且较先进的模型识别诱饵更快，实际效果会随攻击方所用模型而变化，宜作为传统防御的补充而非替代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agentic.tracebit.com/agents-play-games/">Agents Play Games · Tracebit Research</a></li>
<li><a href="https://www.shadowserver.org/news/agentic-ai-attack-frameworks-in-the-wild-what-our-scans-and-honeypots-show/">Agentic AI Attack Frameworks in the... | The Shadowserver Foundation</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI -powered cyberattacks can be disrupted by Tetris, Breakout</a></li>

</ul>
</details>

**标签**: `#AI security`, `#agentic AI`, `#cybersecurity`, `#deception techniques`, `#AI agents`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的：无缺陷代码为何在概念上不可能](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 我们通常把 bug 视为程序的客观属性，如同运行速度和内存占用。Goedecke 却主张：程序是否有 bug，不是程序本身的事实，而是程序与其使用者和维护者之间关系的事实。

**「方案」** 作者首先援引亲身经历：他曾花数天把引导流程做得更“智能”，自动隐藏用户无权操作的设置项，结果收到“我看不到设置 Y、同事却能看到”之类的报告，只得回滚改动——相当于“修复”了一个自己精心造出的“bug”。功能缺失同样算 bug：用户并不区分“没实现”和“实现失败”，所以所有软件在用户眼中一开始就是有缺陷的。作者承认崩溃、500 错误这类“显然 bug”存在，但他类比“公平”指出：极端案例之所以显而易见，是因为所有人一致同意它是 bug，判定者终究是人。至于谁有资格判定，则随规模而变：小项目由开发者本人决定；项目变大后由用户决定，此时以“这是 feature 不是 bug”作答几乎无法让用户接受；大公司里则由管理层决定，还要权衡哪些用户更重要——企业大客户的意见往往压过免费用户。由此他的推论是：写出无 bug 代码是概念性错误，好比想画一个有四个角的圆，因为它要求开发者、老板与用户对程序应当怎样完美达成一致；即使换成超级智能 AI 也一样——作者观察到 AI 很少犯差一错误这类低级失误，但那只是压缩了“显然 bug”的一端。

**「启示」** 作者认为，压缩“显然 bug”的一端依然值得努力，但缺陷本身永远不会消失。理解缺陷的社会属性，既能让你在再写出 bug 时不过度自责，也能对超级智能 AI 代理改造软件世界的前景保持合理预期。

**标签**: `#software-engineering`, `#bugs`, `#product-thinking`, `#developer-mindset`, `#ai-agents`

---