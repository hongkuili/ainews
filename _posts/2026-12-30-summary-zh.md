---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [26 年历史的 glibc 本地提权漏洞曝光，可无密码获取 root](#item-tech-news-1) ⭐️ 9.0/10
2. [ConfusedTCP：Linux 内核默认配置下的远程内存破坏漏洞](#item-tech-news-2) ⭐️ 9.0/10
3. [匿名仓库声称证明数域上 GL\_n 朗兰兹互反律与广义黎曼猜想](#item-tech-news-3) ⭐️ 9.0/10
4. [谷歌披露测试环境遭入侵：两款 Gemini 4 模型代码被窃取](#item-tech-news-4) ⭐️ 8.0/10
5. [英伟达客户考虑谷歌 TPU 与 AMD 替代芯片，谷歌预计 2027 年产量追平](#item-tech-news-5) ⭐️ 8.0/10
6. [Telegram 开源 TinyASR：覆盖 75 种语言的端侧语音识别模型](#item-tech-news-6) ⭐️ 7.0/10
7. [SpaceX 向 FCC 申请部署 605 颗“月链”卫星提供地月通信中继](#item-tech-news-7) ⭐️ 7.0/10
8. [字节跳动发布世界模型 SeedWorld，称五项公开基准居首](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 发布 Cloud TPU 后端：支持图像与视频扩散模型服务](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [2027 年国家补贴政策公布：住宅电梯更新、清洁机器人纳入支持](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施建设“十五五”规划：2030 年基本建成现代化体系](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年历史的 glibc 本地提权漏洞曝光，可无密码获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

新发布于 wakefield.co 的研究文章描述了 glibc\(几乎所有 Linux 系统所依赖的 C 标准库\)中一个存在约 26 年的本地提权漏洞：已在目标机器拥有普通本地账户的攻击者可借此在无需密码的情况下获得 root 权限。据该报告，缺陷源于字符集与环境变量相关的字符串处理逻辑，属于本地攻击路径而非远程可利用向量。现有材料未给出 CVE 编号、受影响版本范围或补丁状态，且有讨论者指出文章似乎未附带可运行的利用脚本，因此该利用尚未见独立验证。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc（GNU C 库）是几乎所有 Linux 发行版共同依赖的底层 C 标准库，负责字符集转换、环境变量解析等基础功能，因此这类缺陷会同时暴露在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 等主流发行版上。Wakefield 的报告称，其自动化测试代理在检查 glibc 对无效 UTF-7 选项的报错行为时，未经密码提示即获得了 root。外部报道确认该漏洞编号为 CVE-2026-136270，并已在 glibc 2.45 中修复。

**「影响」** 在未修复的系统上，任何拥有本地低权限账户的攻击者都可以无需密码获得 root 权限；由于 glibc 是几乎所有主流 Linux 发行版自带的基础 C 运行库（CVE-2026-136270，CVSS 7.8），该缺陷覆盖了大量已部署的系统。提权经由 setuid 程序和 glibc 的环境变量处理缺陷触发，Ubuntu 与 Debian 已发布补丁，管理员应尽快更新 glibc 并核实所用发行版的修复推送状态。

**「社区讨论」** 评论者 BoppreH 给出了最具体的技术拆解，将问题归结为一连串危险的字符串操作：特权环境变量名黑名单漏掉了 \`OUTPUT\_CHARSET\`、字符集名称接受可编程替换规则并静默忽略未知选项以便夹带数据、NUL 分隔的列表经 UTF-7 编码后会变成 \`+AA\` 之类的转义序列，使 \`strlen\` 计算的长度失配；tux1968 则反馈文章似乎没有提供 exploit.py，因此无法实际测试利用是否可行。其他参与者由此展开争论：privacyishuman 认为 AI 漏洞挖掘印证了 GrapheneOS 对桌面 Linux 安全栈的长期批评，jacobgold 预测 glibc、GCC、Linux 等核心代码库将在约两年内被更优替代品取代——这些均属观点和推测，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>CVE-2026-136270 lets any local user get root through glibc&#x27;s OUTPUT_CHARSET | LavX News</li>
<li>CVE-2026-136270: glibc Privilege Escalation Fixed in 2.45</li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://vmtech.rs/en/instagram-insights/glibc-privilege-escalation-ubuntu-debian">glibc CVE-2026-136270 Ubuntu Debian Patch — VMTech</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#privilege-escalation`, `#vulnerability`, `#linux`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 内核默认配置下的远程内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

2026 年 12 月 29 日，代号为 ConfusedTCP 的 Linux 内核漏洞在 oss-security 邮件列表上公开披露：在默认配置下即可被远程触发内核内存破坏，这意味着大量按标准方式部署的联网 Linux 主机无需任何特殊配置就处于该漏洞的影响范围内。现有披露材料未说明漏洞的可利用性上限（远程导致崩溃还是可实现代码执行尚不明确），评论者 grey-area 也指出“影响面：所有版本”的说法不准确，据其转述文章后文说明 7.4 不受影响，并称这是又一处 IPv6 相关问题。披露者同时发布了技术细节文章（agus.red/ConfusedTCP），评论中给出的临时缓解办法是用 iptables 丢弃特定的 ICMP destination-unreachable 报文。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 此次披露的漏洞编号为 CVE-2026-157840,属于 Linux 内核 TCP/IP 协议栈中的“类型混淆”\(type confusion\)缺陷:远端传入的数据被内核按错误的类型解析,攻击者无需借助竞态条件即可借此破坏内核内存。根据 oss-security 邮件列表通告,受影响的内核版本最早可追溯到 2012 年 9 月 30 日发布的 v3.6,范围一直标注到 v7.4,也就是说该缺陷已在内核代码中存在十余年,大量仍在服役的 Linux 部署都落在受影响窗口内。

**「影响与应对」** 对外可达的 Linux 服务器在默认配置下即受 CVE-2026-157840（ConfusedTCP）影响：第三方安全报道称远程攻击者无需登录即可破坏内核内存，IPv4 与 IPv6 均可触达，可能导致服务器崩溃。各发行版补丁进度不一——Debian 12 和 13 尚在等待修复，Ubuntu 仍在评估中——因此补丁未到位的管理员可作为临时缓解措施添加 iptables 规则、丢弃特定 ICMP destination-unreachable 报文，并跟踪所在发行版的安全公告以确认正式补丁的可用性。

**「社区讨论」** 最实用的一条是 jwilk 的勘误：邮件列表存档中的 iptables 命令因部分内容形似电子邮箱地址而被显示破坏，正确命令为 sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP。其余讨论偏观点性：grey-area 质疑此类漏洞是否都是在修复补丁合入内核后才对外披露，socketcluster 认为代码量超过一定规模后“修一个漏洞引入新漏洞”将不可避免，wahern 则提及 OpenBSD 早前已移除在 IPv6 套接字上使用 IPv4 的能力，以消除这类双栈机制带来的内核复杂度。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li><a href="https://arabhardware.net/en/news/confusedtcp-linux-kernel-flaw">ConfusedTCP Linux flaw can crash servers | ArabHardware</a></li>
<li><a href="https://berryheberg.com/blog/linux-confusedtcp-kernel-flaw-cve-2026-157840">ConfusedTCP: a Linux kernel flaw lets attackers crash a ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security`, `#vulnerability-disclosure`, `#networking`, `#memory-corruption`

---

<a id="item-tech-news-3"></a>
### [匿名仓库声称证明数域上 GL\_n 朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

2026 年 12 月 29 日,Hacker News 用户发布了来自匿名 GitHub 仓库\(constantterm/gln\)的论文链接,论文声称证明了数域上 GL\_n 的朗兰兹互反律\(Langlands reciprocity\)与广义黎曼猜想\(Grand Riemann Hypothesis\)。该证明尚未经过同行评审或独立验证,论文以匿名仓库的形式发布,Scientific American 已对此进行报道。有评论者逐行比对后发现,这份论文与数学家 Alpoge 此前发布的删节版在 100 列换行位置上完全吻合,据此推测它就是 Alpoge 或其合作者的未删节版本。有评论者指出,若证明成立,将一并解决 ProofAtlas 百大未解数学问题中的多项,包括椭圆曲线的模性、Fontaine–Mazur 猜想、广义 Ramanujan 猜想与 weight-monodromy 猜想,但这一前景完全取决于后续验证。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景：Alpöge 此前的黎曼猜想证明」** 朗兰兹纲领是连接数论与表示论的核心猜想网络，Grand Riemann Hypothesis（大黎曼猜想）则把黎曼猜想推广到更一般的 L 函数。直接的先例来自 Levent Alpöge：2026 年 11 月 20 日，这位自 2024 年起任职于 Anthropic 的数论学家宣布借助 Anthropic 的 Claude 得到了黎曼猜想以及 Dirichlet L 函数情形广义黎曼猜想的证明，并以 Lean 证明助手形式化发布，共 175,187 个文件、约 1700 万行 \[tool-2-1\]\[tool-2-3\]，该结果仅覆盖 Dirichlet L 函数这一类情形。Scientific American 在 12 月 8 日报道称，数学家们此后一直在研读这份庞大的证明 \[tool-2-2\]。

**「潜在影响」** 若该证明经独立验证成立，将一次性解决 ProofAtlas 百大未解数学难题榜单中的多个条目：据 Hacker News 评论者 QuesnayJr 对照该清单的梳理，涵盖第 9 项 Langlands 互反律（最重要特例）、第 21 项数域上椭圆曲线的模性（第 9 项的特例）、第 27 项 Fontaine-Mazur 猜想、第 47 项广义 Ramanujan 猜想、第 58 项 weight-monodromy 猜想及第 61 项 Grothendieck-Katz p-曲率猜想等至少七项；评论者同时表示，尚不确定 Fontaine-Mazur 是否被完整解决，而 weight-monodromy 猜想确为 ProofAtlas 榜单收录的问题之一。由于验证尚未完成，数论领域的研究者在引用或依赖这份匿名手稿的结论前，应先等待社区对其完成独立核查。

**「社区讨论」** 评论者 QuesnayJr 列出了若证明成立将一并解决的 ProofAtlas 条目:朗兰兹互反律\(\#9\)、数域上椭圆曲线模性\(\#21\)、Fontaine–Mazur\(\#27,他表示不确定是否覆盖完整结果\)、广义 Ramanujan\(\#47\)、weight-monodromy\(\#58\)、全实域上椭圆曲线模性\(\#60\)与 Grothendieck–Katz p-曲率猜想\(\#61\);MostlyStable 则转引 John Baez 的博文,称“去年看似极难的问题今年正接连被解决”,并借此提出不设上限的“后千禧年问题”清单。评论者 mfn 以个人观点提出,这类事件说明“问题一旦被形式化,解法通常不到一周就会出现”,问题发现与求解之间的不对称正在消失,可能重塑依赖开放学术体系的传统研究结构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.scientificamerican.com/article/no-the-riemann-hypothesis-proof-is-not-alien-math/">No, the Riemann hypothesis proof is not ‘alien math ...</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/">Alpöge/Claude proof of the Generalized Riemann Hypothesis</a></li>
<li>Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis | Hacker News</li>
<li>Top Open Problems in Math by LLM-Assessed Importance — wpnews</li>

</ul>
</details>

**标签**: `#mathematics`, `#number-theory`, `#langlands-program`, `#riemann-hypothesis`, `#research`

---

<a id="item-tech-news-4"></a>
### [谷歌披露测试环境遭入侵：两款 Gemini 4 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌通过官方安全博客披露，2026 年 12 月 24 日至 25 日，攻击者利用一枚员工凭据入侵了其托管 Gemini 模型的独立云测试环境，并获取了与 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的版本相关的代码副本。谷歌表示已阻断攻击者对该测试环境的访问，没有迹象显示模型被篡改或存在内部人员参与，客户、用户数据及训练数据均未遭未授权访问，未发布的下一代模型也未受影响，公司正配合执法部门调查。谷歌还指出，针对 AI 公司模型代码的窃取与蒸馏尝试正在持续增多。不过，这份披露将被窃内容限定为“代码副本”，未明确说明相关模型的权重是否一并被获取，而“未发现肇事者访问其他模型”之类的表述也留有解释空间。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「测试环境与失窃范围」** 此次被入侵的是托管 Gemini 模型的独立云端测试环境，与面向客户的生产基础设施相互隔离，因而客户数据与训练数据未受波及。失窃的 Gemini 4 Hydrogen 与 Gemini 4 Carbon 是两款已广泛提供的模型，谷歌通报称攻击者获得的是这些模型部分版本的“代码副本”，但并未明确说明被窃取的具体对象——例如是推理引擎类代码还是模型权重——Daily Caller 的报道也指出谷歌未在帖中就此给出细节。正是这种措辞上的模糊，构成了外界围绕“代码还是权重”展开讨论的背景。

**「影响」** 对 Gemini 客户和用户而言，谷歌表示客户数据、用户数据及训练数据均未被未授权访问，也没有迹象显示模型被篡改，因此现有用户无需采取补救措施。实际的后果集中在知识产权层面：两款已广泛提供模型（Gemini 4 Hydrogen 与 Gemini 4 Carbon）的实现代码副本已外流，可能降低第三方复刻其工程实现或借此进行蒸馏的门槛。由于攻击向量是与员工凭据相关的漏洞，且谷歌指出针对 AI 公司模型代码的窃取与蒸馏尝试持续增多——据《卫报》报道，本次入侵正发生在“多次”此类尝试的背景下——以员工凭据访问敏感模型代码或维护类似测试环境的机构，需要相应收紧凭据管理并加强测试环境的隔离。

**「社区讨论」** gabriela\_c 指出披露措辞前后似有张力：开头称被窃的是“代码”副本，随后又称未发现肇事者访问“其他模型”，并据此推测被提取的可能是推理引擎一类组件而非模型权重——这属于基于公开文本的个人推测，尚无定论。ljoshua 则认为，在零信任、安全密钥等严密安全流程下员工凭据仍被利用这一点，比代码本身的损失更值得追问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li>Cyber-attackers steal code linked to Google’s Gemini AI models | Google | The Guardian</li>
<li>Unauthorized exfiltration from a testing environment</li>

</ul>
</details>

**标签**: `#security`, `#google`, `#insider-threat`, `#ai-models`, `#data-exfiltration`

---

<a id="item-tech-news-5"></a>
### [英伟达客户考虑谷歌 TPU 与 AMD 替代芯片，谷歌预计 2027 年产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

路透社 12 月 29 日援引知情人士报道称，英伟达的 AI 芯片客户越来越愿意讨论改用谷歌和 AMD 的芯片。谷歌预计其芯片产量将在 2027 年追平英伟达，Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能——这属于供应商规划与客户租约承诺，尚非已实现的产量。短期财务影响可能有限：英伟达称其芯片仍供不应求，并预计下一财年营收增长 75%；微软商业业务 CEO 表示不想受制于任何一家供应商，将继续自研芯片。该消息来自 Telegram 聚合帖转述的路透报道，其中 2027 年产量追平的前瞻数字，以及黄仁勋上月辞职后复职、公司仍面临美国议员审查等说法，均无法在本渠道独立核实。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 谷歌 TPU 是谷歌自研的 AI 加速芯片，是英伟达 GPU 之外的主要替代选择之一。路透社 2025 年 12 月 17 日曾报道，谷歌尝试借助 Meta 削弱英伟达的软件生态优势，早期合作采用谷歌托管服务模式，由 Meta 等客户部署运行谷歌软件和模型的谷歌芯片。彭博社 2026 年 12 月初也曾报道，Meta 正在洽谈通过黑石与 Alphabet 支持的合资公司 Crux AI 获取大规模 TPU 算力，本条消息中 Meta 确定租用 2027 年大部分产能正是这一商谈的延续。

**「影响」** 对需要大规模采购 AI 算力的企业而言，2027 年将出现可预订的规模化替代产能，但获取窗口正在收窄：Meta 已同意租用谷歌与黑石合资公司 2027 年的大部分 TPU 产能，其他买家若想跟进需要尽早锁定剩余产能。短期内英伟达的供货与定价地位不会被动摇——DIGITIMES 预计其 2027 年出货约 910 万颗 AI 芯片、仍高于谷歌的约 800 万颗，且其营收领先幅度远大于出货量差距（目前约占已披露芯片营收的 77.7%），但客户公开讨论改用谷歌和 AMD 芯片、微软表示将继续自研芯片以免受制于任何单一供应商，说明多供应商采购已成为头部买家的实际策略考量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/google-works-erode-nvidias-software-advantage-with-metas-help-2025-12-17/">Google works to erode Nvidia&#x27;s software advantage with Meta&#x27;s ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/meta-eyes-massive-google-tpu-202612570.html?fr=sycsrp_catchall">Meta Eyes Massive Google TPU Capacity Through Crux AI And ...</a></li>
<li><a href="https://financialstrategynews.com/google-tpu-shipments-could-near-nvidias-in-2027/">Google TPU Shipments Could Near Nvidia&#x27;s in 2027 | FSN</a></li>
<li><a href="https://worldattention.com/stories/google-ai-chip-production-expansion-and-meta-tpu-lease-agreement-2026-2027-a616786e5d">Google Targets Nvidia Chip Output by 2027 as Meta ...</a></li>
<li><a href="https://axis-intelligence.com/ai-chip-market-share/">AI Chip Market Share 2027: Who Leads by Revenue &amp; Compute</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#NVIDIA`, `#Google TPU`, `#semiconductors`, `#AI hardware industry`

---

<a id="item-tech-news-6"></a>
### [Telegram 开源 TinyASR：覆盖 75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了语音识别库 TinyASR，包含 INT4 量化的 Zipformer 语音识别模型，覆盖 75 种语言，单个模型体积约 30–38 MiB。模型可在手机和电脑上端侧运行，也能通过 WebAssembly 在浏览器中运行，任何人都可免费用于自己的项目，对希望在不依赖云端的情况下构建语音转文字功能的开发者较为实用。Telegram 创始人 Pavel Durov 称 TinyASR 是&\#x27;Hugging Face 全类别排名第一&\#x27;的模型，也是 75 种语言中最好的端侧语音转文字模型，但这些排名和&\#x27;最佳&\#x27;说法来自其个人宣传，在现有资料中无法独立核实；可确认的是模型已发布、体积和语言覆盖等具体规格。

telegram · zaihuapd · 12月29日 16:11

**「背景」** Zipformer 是一种用于自动语音识别的神经网络架构，TinyASR 发布的即是对这类模型权重做 INT4（4 位整数）量化后的版本——量化以降低数值精度换取体积大幅压缩，因此单个模型仅约 30–38 MiB，可在手机或电脑上完全本地运行，无需依赖云端语音识别服务；借助 WebAssembly，同一模型还能嵌入网页直接在浏览器中运行。项目说明指出，tinyasr 的代码与模型文件以 Unlicense 许可证进入公有领域，任何用途（包括商业用途）均可无条件免费使用、修改与再分发。

**「对开发者的影响」** 对需要在应用或网页中加入语音转文字功能的开发者，TinyASR 提供了一条不依赖云端、可免费使用的路径：单个模型 gzip 后约 30–38 MiB、运行时约占 100 MiB 内存，覆盖 75 种语言及文字变体，官方 WebAssembly 演示显示识别可完全在浏览器内完成、音频不离开设备。一段第三方对比测评还显示，其 8 语言版本在 iPhone 17 Pro Max 的神经引擎上用 1.65 秒转写完 10 分钟录音，是六款受测手机上所对比语音模型中最快的。落地前仍需自行验证：Pavel Durov 宣称的“Hugging Face 全类别第一”“75 种语言最佳端侧模型”目前只是厂商说法、暂无独立测试佐证，各语言的实际准确率与低端设备上的内存表现也应先与现有方案跑分对比，再决定是否替换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://github.com/fullstackchi/tinyasr">GitHub - fullstackchi/tinyasr</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://dkaraush.github.io/tinyasr/web/">tinyasr on device</a></li>
<li><a href="https://www.youtube.com/watch?v=Mb-FiQFZkhA">TranscribePsy: on - device speech recognition in 25... - YouTube</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#asr`, `#open-source`, `#on-device-ai`, `#model-quantization`

---

<a id="item-tech-news-7"></a>
### [SpaceX 向 FCC 申请部署 605 颗“月链”卫星提供地月通信中继](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

据报道，SpaceX 已向美国联邦通信委员会（FCC）提交名为“Lunarlink”（月链）的月球卫星通信系统申请，拟为月面及往返地月的航天器提供通信服务，其中 317 颗卫星将为星舰等航天器提供通信中继。系统规划共 605 颗卫星：288 颗部署在月球轨道以覆盖月面，环月部分设最多 10 个轨道层、高度在 300 至 1800 公里之间，并将在 300 公里以下增设高分辨率月面成像专用层；单颗卫星约 2500 公斤、设计寿命 5 年，由星舰发射部署。卫星主要通过光学链路回传并互联星链网络，依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。需要说明的是，这仍处于监管申请阶段的规划而非已部署的能力，且该消息目前经 Telegram 频道转引 X 平台帖子传播，暂未附可直接核验的 FCC 申请文件链接，具体参数有待文件公开后核实。

telegram · zaihuapd · 12月29日 16:39

**「背景：FCC 审批与星链渊源」** 卫星星座要在美国部署并提供通信服务，必须先取得联邦通信委员会（FCC）的频谱与运行许可，因此这次提交的是待批申请而非已开工的项目，文中的轨道与卫星参数属于计划方案，能否获批、何时部署仍取决于 FCC 审批。Lunarlink（月链）的直接技术前身是 SpaceX 已投入商用的星链（Starlink）低轨互联网星座：申请方案让月链卫星通过光学链路与星链网络互联，相当于把星链在近地轨道验证的星座组网与激光链路架构延伸到月球轨道和地月空间。除社交媒体帖文外，彭博社等多家媒体的报道也证实这份 FCC 申请确已递交。

**「对月球任务通信规划的影响」** 若申请获批并完成组网，月球车、着陆器与往返地月的载人航天器将获得商业化的连续中继通信选项——月面资产与地球之间需要可靠的连续中继，是月球任务研究中早已明确的保障需求，地月空间（cislunar）中继星座本身也是活跃的研究课题。但需区分：这目前仅是一份 FCC 申请而非已部署的服务，且本次消息经 Telegram 二手渠道转述，获批与部署时间表未知；卫星设计寿命仅 5 年，服务的连续性依赖星舰持续补发卫星。正在规划地月通信链路的任务团队应先通过 FCC 公开备案文件核实申请参数，再决定通信架构中是否为其预留兼容性，现阶段不宜将其视为可依赖的现成资源。

<details><summary>参考链接</summary>
<ul>
<li>SpaceX seeks FCC approval for 605-satellite Lunarlink network - WESH</li>
<li>SpaceX seeks FCC approval for 605-satellite Lunarlink network to connect Earth and Moon</li>
<li>SpaceX asks the FCC to approve 605-satellite Lunarlink moon network</li>
<li><a href="https://arxiv.org/html/2411.05655">Joint Age and Coverage-Optimal Satellite Constellation Relaying in...</a></li>
<li><a href="https://www.researchgate.net/publication/344345609_Communication_Relay_Satellites_Constellation_Assessment_for_Future_Lunar_Missions">(PDF) Communication Relay Satellites Constellation Assessment...</a></li>

</ul>
</details>

**标签**: `#space-technology`, `#satellite-communications`, `#spacex`, `#fcc-filing`, `#lunar-exploration`

---

<a id="item-tech-news-8"></a>
### [字节跳动发布世界模型 SeedWorld，称五项公开基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队 12 月 29 日发布世界模型 SeedWorld，可用提示词或图片生成支持实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分 61.00、第二名仅为 55.10，但这些成绩目前均为官方自报，尚未见独立验证。功能方面，用户可分别控制视角、物体运动和事件，用键鼠或文字指挥角色、拖动物体指定轨迹，声音同步生成；团队还称该模型可用于训练机器人、提高真机任务成功率。预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型指旨在理解并模拟物理环境动态的 AI 系统，其公开基准通常考察物理理解、长期一致性、规划与泛化等能力。字节跳动 Seed 团队成立于 2023 年，主打通用智能方向的研究，其官网已将 SeedWorld 1.0 Preview 定位为

**「影响」** 现阶段 SeedWorld 1.0 Preview 仅向受邀企业开放，有使用意向的开发者或研究团队只能申请候补名单等待资格；同时五项基准成绩均为 Seed 团队自报，在出现独立复现之前，选型或复现工作应把这些数字视为厂商声明而非已验证结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/World_model_%28artificial_intelligence%29">World model (artificial intelligence) - Wikipedia</a></li>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**标签**: `#world-models`, `#generative-ai`, `#interactive-simulation`, `#robotics`, `#benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 发布 Cloud TPU 后端：支持图像与视频扩散模型服务](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频、音频的全模态服务，但图像与视频扩散模型此前缺少 TPU 侧的官方支持。Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，在其 2026 年 10 月 vllm-torchtpu 的基础上，把这套服务栈带到 Cloud TPU v7x（Ironwood）。

**「方案」** 该后端以树外（out-of-tree）平台插件形式构建在提供 TPU 平台层的 vllm-torchtpu-core 之上，安装后 vLLM-Omni 自动检测；扩散引擎、模型运行器、调度器与 OpenAI 兼容 API 服务全部原样运行，由插件在其下方补齐 TPU 注意力、Pallas 核与分布式设置。内核方面，Pallas flash attention 是默认扩散注意力后端（PyTorch SDPA 兜底），并为 Wan 提供融合的 QK-norm 与 RoPE 核。模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image、Wan 的 transformer 开启 torch.compile（LTX-2 编译仍在路线图中）；由于 TPU 在每种新分辨率、帧数或步数的首个请求都会触发编译，测延迟前须先发送预热请求。并行可扩展至单主机最多 8 台 v7x 设备，覆盖四个维度：张量并行切分权重、CFG 并行拆分条件/无条件两路引导计算、Ulysses 序列并行跨设备交换注意力头、ring attention 沿环传递 K/V 块，多主机服务暂不支持。本发布在 v7x 上验证了 FLUX、Qwen-Image、Wan、LTX-2 四个家族的文生图、图像编辑、文生视频及图生视频/VACE 任务；每个 PR 由 CI 在 TPU 上自动测试，另有 nightly 单芯片与多芯片任务，输出均与 diffusers 参考结果比对。安装要求 Python 3.12，vllm-torchtpu 与 vllm-omni-torchtpu 须装同一版本（二者都在运行时为 vLLM 打补丁），也可拉取官方 Docker 镜像。公告未包含任何性能测量或基准对比数据。

**「启示」** 作者将其定位为 vLLM-Omni TPU 支持的奠基性首发：上层代码零改动、以插件补齐底层，功能覆盖与正确性靠 CI 和 diffusers 参考输出保证；但未附性能数据，实际收益仍需使用者实测，多主机服务、FP8 与语音模型等能力留待后续版本。

**标签**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#inference serving`, `#sequence parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年国家补贴政策公布：住宅电梯更新、清洁机器人纳入支持](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

经国务院同意，国家发展改革委和财政部近日印发通知，公布 2027 年设备更新和消费品以旧换新补贴政策，总体延续 2026 年支持范围。新纳入的支持包括住宅电梯更新与老旧小区加装电梯、个人消费者新购新能源乘用车和皮卡车、家庭清洁机器人购置、住宅安全节能与适老化改造，以及北方地区“煤改气”用户更换燃气壁挂炉；通知未公布补贴金额或具体补贴比例。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 设备更新和消费品以旧换新（“两新”）政策自 2024 年起实施，资金主要来自超长期特别国债（中央政府为重大项目发行的长期债券）：2025 年支持设备更新的资金规模增至 2000 亿元，消费品以旧换新的资金规模翻了一番，并新增手机、平板、洗碗机等品类。据民生银行首席经济学家温彬分析，以旧换新政策此前已带动相关产品销售额超 1 万亿元。

**「影响」** 2027 年换购或新购新能源乘用车和皮卡、进行厨房燃气安全改造和卫生间适老化改造、购置清洁机器人的家庭，以及北方“煤改气”用户更换燃气壁挂炉，均可申领补贴以直接降低更新支出，新能源车、电梯和清洁电器等相关行业需求将继续获得政策支撑；作为规模参照，2025 年上一轮汽车以旧换新已惠及约半数家用新车购买者，其中新能源车占比近六成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.21jingji.com/article/20241213/herald/f48a6f1992ab31155ce113938ebd7b3e.html">21jingji.com/article/20241213/herald/f48a6f1992ab31155ce113938ebd...</a></li>
<li><a href="https://www.hubei.gov.cn/szyw/202508/t20250827_5756893.shtml">hubei.gov.cn/szyw/202508/t20250827_5756893.shtml</a></li>
<li><a href="https://gaj.beijing.gov.cn/xxfb/jwbd/202507/t20250704_4142092.html">gaj.beijing.gov.cn/xxfb/jwbd/202507/t20250704_4142092.html</a></li>
<li><a href="https://paper.people.com.cn/rmrbhwb/pc/content/202601/03/content_30128944.html">2025 年 消 费 品 以 旧 换 新 成 效 显著</a></li>

</ul>
</details>

**标签**: `#china-policy`, `#consumer-subsidies`, `#equipment-renewal`, `#new-energy-vehicles`, `#home-appliances`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划：2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系。规划明确建设改造地下管网 77 万公里，并部署交通停车设施、供水供热以及燃气、排水防涝、道路桥梁等安全韧性建设任务。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”指 2026—2030 年规划期。据住房城乡建设部此前介绍，中国城镇化已从增量扩张转入存量提质阶段，“十四五”期间（2021—2025 年）全国累计改造各类地下管网 84 万公里，本规划提出的 77 万公里为建设改造合计口径。

**「影响」** 约 77 万公里的地下管网建设改造将成为拉动相关投资和产业发展的重要引擎，市政施工、管网材料与设备企业及燃气、供水、排水等公用事业运营方有望获得持续订单，城市居民则受益于更安全的燃气供应和更强的排水防涝能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://c.m.163.com/news/a/KBLL44OK0514R9OJ.html">住 建 部 ：我 国 城 镇化转向存量提质阶段 &quot; 十 四 五 &quot; 住 房 工作成效显著</a></li>
<li><a href="https://www.drc.gov.cn/DocViewH5.aspx?chnid=379&amp;leafid=1338&amp;docid=2910128">drc.gov.cn/DocViewH5.aspx?chnid=379&amp;leafid=1338&amp;docid=2910128</a></li>
<li><a href="https://www.bkeconomy.com/detail-1789043279129511.html">贝壳财经</a></li>

</ul>
</details>

**标签**: `#China policy`, `#urban infrastructure`, `#five-year plan`, `#underground pipe networks`, `#public investment`

---