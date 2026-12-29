---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 35 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量安全修复并移除 SSH 层压缩](#item-tech-news-1) ⭐️ 8.0/10
2. [CCC 演讲详解 Starlink 用户终端破解，SpaceX 接报当日修复漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible 官方 Galaxy 仓库遭重大入侵，12 月 7 日以来的下载需核查完整性](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 项目因缺乏资金失去维护者](#item-tech-news-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请全国人大常委会初审](#item-tech-news-5) ⭐️ 8.0/10
6. [莫里斯蠕虫原始源代码时隔 38 年被找回并公开](#item-tech-news-6) ⭐️ 7.0/10
7. [Umber-Finch-check 工具检测 Claude Desktop 是否运行过隐藏设备检查](#item-tech-news-7) ⭐️ 7.0/10
8. [中国发现针对 AI 开发环境的 Windows 木马：窃取凭据并盗用算力挖矿](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-9) ⭐️ 7.0/10
10. [摩尔线程发布夸娥 3.0 十万卡智算集群，宣称支持 10 万亿参数训练](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 482B 参数 MoE 扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [CNBC 盘点 2026 年市场：美股创新高后回调，美联储重启加息](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量安全修复并移除 SSH 层压缩](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 发布 10.7 版本，官方发布说明称本版包含“前所未有的”大量缺陷修复，其中部分具有安全影响：在 10.6 与 10.7 之间的约两个半月内提交的改动数量，超过了 2025 年全年的总和。该版本移除了 SSH 协议层的压缩功能，并被官方定位为项目对经典密码学——尤其是有限域密码学与 256 位素数域椭圆曲线密码学——日益增长的不确定性所作出的初步回应。OpenSSH 几乎部署于所有服务器和开发环境，负责 SSH 服务运维的系统管理员与安全工程师需要关注此次更新。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 椭圆曲线密码学（ECC）是基于有限域上椭圆曲线代数结构的一类公钥密码学，其数字签名算法包括用于经典曲线的 ECDSA 与用于扭爱德华兹曲线的 EdDSA，这些算法同有限域密码学一起构成了 OpenSSH 长期依赖的经典公钥体系。OpenSSH 10.7 的官方发布说明正是将此版本定位为该项目“对经典密码学——尤其是有限域密码学和 256 位素数域椭圆曲线密码学——不确定性日益增长”的初步回应，意味着这一广泛部署的安全基础设施开始重新评估其沿用的核心算法。结合本条新闻的标签与社区讨论焦点（后量子密码），上述不确定性通常被理解为量子计算对经典公钥算法的潜在威胁所带来的迁移压力。

**「对运维的实际影响」** OpenSSH 是几乎所有 Linux 发行版、各 BSD、macOS 以及自 2018 年起 Windows 的默认 SSH 实现，运行在约 3200 万台面向互联网的服务器上，因此 10.7 中这批含安全影响的大规模修复值得管理员尽快安排升级。但历史补丁数据并不乐观：据 2025 年 8 月的统计，约 2000 万台暴露的 OpenSSH 服务器中运行 9.8 或更新版本的不足 50 万台，若此次升级同样迟缓，多数服务器将长期暴露在已修复的问题之下。另有兼容性变化需要评估：本版本移除了 SSH 层压缩，依赖其在低带宽链路上节省流量的部署需改用应用层压缩等替代方案；同时发行说明称这是项目对有限域与 256 位素数椭圆曲线等经典密码学不确定性的初步回应，维护大规模 SSH 密钥和算法配置的团队应着手审查自身的算法选型。

**「社区讨论」** 在这场 Hacker News 讨论（539 分、147 条评论）中，OneManHorde 认为在 SSH 层做压缩本就混淆了职责边界，后来又暴露出密码学层面的隐患，因此欢迎此次移除；throw0101c 分享了 Ubuntu 24.04 LTS 的后量子密码早期预览 PPA，以及提供 openssh-pq 软件包（当前为 10.6p2）的第三方 PPA。yayachiken 则提出运维疑问：在更多使用 ECDSA 签名的场景下是否需要重新警惕 nonce 重用，以及是否仍应遵循诸如为虚拟机启用 virtio-rng 之类的熵源实践；rao-v 询问是否存在剥离向后兼容、只保留现代密码与认证协议的精简维护分支，以便在小规模环境和 Tailscale 中最小化攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://github.com/eshellman/practical-cryptography-for-developers-book/blob/master/asymmetric-key-ciphers/elliptic-curve-cryptography-ecc.md">github.com/eshellman/practical- cryptography -for-developers-book...</a></li>
<li>Critical SSH vulnerabilities expose enterprise network infrastructure as patching lags | Network World</li>
<li>Technical Beauty: OpenSSH — Vivian Voss</li>

</ul>
</details>

**标签**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#release-notes`

---

<a id="item-tech-news-2"></a>
### [CCC 演讲详解 Starlink 用户终端破解，SpaceX 接报当日修复漏洞](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 2026 年混沌计算机大会（CCC）上，题为“A SpaceX Odyssey: Hacking the Starlink User Terminal”的演讲公开了安全研究人员破解 Starlink 用户终端的过程，该终端是广泛部署的联网设备。据 Hacker News 评论区对演讲内容的转述，在研究者向 SpaceX 提交漏洞报告的同一日历日，SpaceX 就修复了终端中的 tftp 守护进程，随后支付了 10 万美元赏金，并将两名学生研究者接到雷德蒙德，以 PAC、MDWE、seccomp 等机制加固终端软件栈的其余部分。目前公开材料尚未详述漏洞利用链的技术细节，此次攻击的实际影响范围仍不明朗。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 星链用户终端（俗称“Dish”，即“锅”）是用户设备接入 SpaceX 卫星互联网星座的地面入口。为防止未授权设备连入网络，SpaceX 在该终端上广泛采用了基于硬件级客户端凭证的 mTLS（双向 TLS）认证，这套硬件锚定的防御设计是理解“终端被研究人员攻破”这一消息的关键技术背景。该研究以演讲形式在 2026 年混沌计算机大会（40C3）上公开发表。

**「对星链终端用户的影响」** 对星链终端用户而言，漏洞公开并未带来新的紧迫风险：SpaceX 在 TU Wien 研究者 2026 年 3 月私下披露的当天就修复了被利用的 tftp 守护进程，比 12 月的 CCC 公开演示早了数月，并随后为终端软件栈加入栈保护（stack canaries）、seccomp 沙箱与指针认证等多层加固，固件保持最新即可覆盖该问题。需要注意的是，该攻击只要求接入终端所在的本地网络、无需对设备做物理改动即可取得完全控制；随着演示公开了攻击细节，仍在运行旧固件或允许不受信任设备接入同一局域网的部署存在被复现利用的现实风险，应确认终端固件已更新，并把星链终端所在的局域网当作安全边界严格管理。

**「社区讨论」** 讨论区的焦点是 SpaceX 的响应速度：walrus01 和 george\_max 都转述称报告提交当天 tftp 守护进程即被修复，george\_max 认为这种配合度远超一般物联网与路由器厂商——据其说法，后者往往九个月后才会回复首封邮件，不过这只是评论者的对比看法。另有评论者 solyin 质疑研究者为何向 SpaceX 而非“乌克兰方面”披露漏洞，这属于个人提出的疑问，评论中未给出依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User ... - media. ccc .de</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>
<li><a href="https://www.kucoin.com/news/flash/spacex-patches-starlink-terminal-exploit-months-before-public-demo">SpaceX Patches Starlink Terminal Exploit Months ... - KuCoin</a></li>
<li><a href="https://insight.tmcnet.com/insight/researchers-reveal-starlink-dish-flaw-spacex-fixed-in-a-day-604d5a">Researchers Reveal Starlink Dish Flaw SpaceX Fixed in a Day</a></li>
<li><a href="https://cryptonews.net/news/security/33958068/">SpaceX patched Starlink terminal exploit months before ...</a></li>

</ul>
</details>

**标签**: `#security`, `#hardware-hacking`, `#starlink`, `#embedded-systems`, `#responsible-disclosure`

---

<a id="item-tech-news-3"></a>
### [Ansible 官方 Galaxy 仓库遭重大入侵，12 月 7 日以来的下载需核查完整性](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 的官方内容仓库 Ansible Galaxy 遭遇重大安全入侵，自 12 月 7 日攻击发生以来，直接或经由镜像、缓存下载过集合（collections）的用户和组织可能接触到被篡改的内容，社区随即展开了完整性核查。这一事件影响所有通过 Galaxy 获取 Ansible 集合与角色的开发和运维团队，属于典型的开源供应链安全事件。需要说明的是，目前可获得的报道仅确认了攻击起始日期和核查建议，入侵手法、受影响集合的具体范围以及是否发现实际恶意代码等关键细节尚未披露。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方的 collections 与 roles 共享注册表，地位类似 npm、PyPI 等包管理仓库，用户直接从中下载可复用的自动化内容，因此注册表本身被入侵意味着攻击者可以借助官方来源的信任分发被篡改的内容，属于典型的软件供应链攻击面。安全厂商 StepSecurity 的核查显示，攻击者上传的内容针对的是 Galaxy 自身的凭据及其用户的 GitHub OAuth 令牌，并对暴露窗口内发布的 1,026 个 collection 版本进行了核验。入侵发生后，Galaxy 目前处于离线状态，这也解释了为何社区建议用户转而在本地核查已安装的 collections。

**「需审计 12 月 7 日以来的 Galaxy 下载内容」** 自 2026 年 12 月 7 日攻击发生以来,任何直接或通过镜像、缓存从 Ansible Galaxy 下载过 collection 的组织都可能已获取被篡改的内容,其中由 CI/CD 流水线自动拉取的副本同样在风险范围内。Lava 建议受影响组织列出 12 月 7 日以来的全部 Galaxy 下载清单,核对安装时间、版本与来源路径,并对这些 collection 进行完整性校验。

**「社区讨论」** 评论区最具操作性的是 andreashaerter 的排查指引：他转述建议称 12 月 7 日以来直接或经镜像、缓存下载过集合的组织应验证完整性，并在 Ansible 官方论坛发布了列出本机已安装集合与角色的名称、版本、路径、来源及安装日期的核查帖。此外，frostbyte64 认为软件包管理器仓库当前风险最高，bognition 则猜测 AI 让攻击者得以绕过既有防护体系，这些属于个人观点而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy outage was a security breach via a zero-day, researchers say | MLQ.ai</li>
<li>Major Breach of Ansible&#x27;s Official Registry | Tech Bytes</li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#security-breach`, `#devops`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 项目因缺乏资金失去维护者](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据报道，Linux man-pages 项目——Linux 系统调用与核心 API 的权威参考手册——因缺乏资金失去维护者，目前处于无人维护状态。社区评论回顾，该项目此前由 Michael Kerrisk 自 2004 年维护至 2021 年，其后继任者也已相继卸任。目前暂无接任者或过渡安排的进一步消息，这套 Linux 系统调用权威文档的后续维护前景不明。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景：man-pages 项目与其维护者」** Linux man-pages 项目汇集了描述 Linux 系统调用与核心 API 行为的手册页，是开发者查阅这些接口时的权威参考。该项目此前长期由 Alejandro Colomar 维护，他于 2026 年 12 月 25 日公开发文谈及 man-pages 项目的维护问题，随后经 LWN 报道而引发广泛关注。

**「对 Linux 开发者的实际影响」** man-pages 项目记录的正是用户态程序所依赖的 Linux 内核与 C 库接口，失去维护意味着新增系统调用的文档、错误码与边界行为的修正将无人跟进，现有页面会随内核演进而逐渐与实际行为脱节。依赖这些手册判断正确性细节的开发者，对较新或有疑问的接口应对照内核源码或其他渠道核实，不能默认手册内容仍与当前内核一致。短期内也缺乏现成替代：内核自带文档主要覆盖内核内部实现而非面向用户态的接口契约，社区中“可用 LLM 低成本补位 API 文档”的主张目前只是观点，尚无证据表明能替代持续的人工维护。

**「社区讨论」** 讨论焦点集中在 AI 能否填补空缺：据 wqtz 转述，已有人评论称“AI 可以做这件事”，他则回应说技术写作与文档岗位受 AI 裁员冲击最重、身边从业者大多已被迫转行谋生；NordSteve 分享的第一手经验也显示，用 Claude 生成的项目文档混杂无用信息与过度解释、甚至把疑似缺陷当特性记录，所需人工引导比被记录的功能本身还多。protortyp 认为维护良好的 man 页面那种清晰文风难以复制（尽管 LLM 有所助益），SEJeff 称维护者与继任者相继离开是“巨大损失”，jesol 更直言当前局面是一场“灾难”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-29-linux-man-pages-funding-crisis/">Linux man-pages Maintainer Pauses Work Over Funding: Who Pays ...</a></li>
<li><a href="https://techrights.org/n/2026/12/29/GAFAM_Wants_to_Sell_Slop_Trained_on_Linux_man_pages_Would_Rathe.shtml">GAFAM Wants to Sell Slop (&#x27;Trained&#x27; on Linux man-pages ...</a></li>
<li>Linux man-pages are no longer maintained due to lack of funding | Hacker News</li>
<li>The state of documentation for the GNU C library and kernel | Red Hat Developer</li>
<li>The Linux man-pages project</li>

</ul>
</details>

**标签**: `#linux`, `#open-source-sustainability`, `#documentation`, `#funding`, `#ai-impact`

---

<a id="item-tech-news-5"></a>
### [中国首部人工智能法草案提请全国人大常委会初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

据新华网报道，《中华人民共和国人工智能法（草案）》于 2026 年 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部专门规范人工智能的法律草案。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。在治理机制上，草案明确统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，建立分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为规定了法律责任。目前该草案仅处于初次审议阶段，尚未通过生效，具体条款在后续立法程序中仍可能调整。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 我国现行法律体系中此前没有专门规范人工智能的基础性法律，&quot;首部人工智能法&quot;的提法正源于这一立法空白。按照全国人大立法程序，法律案须经全国人大常委会审议并表决通过后才能成为法律，因此此次&quot;初次审议&quot;表明草案仍处于立法流程的早期阶段，最终条文和通过时间均未确定，在正式通过前对企业和开发者尚不产生实际的法律约束力。

**「境内 AI 企业将面临全生命周期安全合规义务」** 对在中国境内开展人工智能研发与应用的企业而言，草案一旦通过实施，将意味着覆盖研发到应用全生命周期的安全合规义务：企业需在国家人工智能协调机制下接受分级分类治理和动态监管，不履行安全义务并导致安全风险或严重后果的行为将被依法追究法律责任。草案同时规定了技术研发、应用推广及产业发展的促进措施，合规到位的企业也可能借此获得政策支持。由于草案尚在初次审议阶段、条文可能调整，现阶段可操作的准备是跟踪后续审议进程，对照分级分类监管框架梳理自身产品的风险等级定位，并提前盘点安全义务清单。

<details><summary>参考链接</summary>
<ul>
<li>人工智能法草案提请全国人大常委会会议初次审议 — KioskNews</li>
<li>人工智能法草案提请全国人大常委会会议初次审议|人大常委会法制_网易订阅</li>
<li><a href="https://finance.eastmoney.com/a/202612283965427194.html">人 工 智 能 法 草 案 提请 全 国 人 大常委会会议初次审议 _ 东方财富网</a></li>
<li><a href="https://t.me/xhqcankao/34007">风 向旗参考快讯 – Telegram</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#legislation`, `#AI safety`

---

<a id="item-tech-news-6"></a>
### [莫里斯蠕虫原始源代码时隔 38 年被找回并公开](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一名研究人员在 Stratosphere IPS 博客发文称，找回了失踪 38 年的 1988 年莫里斯蠕虫（Morris Worm）原始源代码，并以 morris\_worm\_source\_code\_release 为名将其公开发布在 archive.org 上。据其自述，他通读了 1988 年的原始分析报告和论文，整理出 30 多名当年参与蠕虫分析的人员名单并逐一写信联系。archive.org 的发布页面证实代码确已公开，但来源链条尚不透明：作者以“未获授权”为由拒绝说明代码出自哪份档案，其联系名单中也没有出现蠕虫作者 Robert T. Morris。该文随后在 Hacker News 上引发了讨论。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** Morris 蠕虫是 1988 年 11 月 2 日出现的一个自我复制程序,感染了运行 4.2 和 4.3 Berkeley UNIX 代码的 VAX 计算机与 SUN-3 工作站,是早期互联网最具标志性的安全事件之一。在此次寻回之前,公开渠道可查的主要是第三方反编译重建的源码版本,原始源代码的去向多年不明。

**「一手源代码可获取研究，出处需标注待核」** 对安全研究者与计算机安全史教学者而言，此次公开意味着 1988 年 Morris 蠕虫的原始源代码可以作为一手材料从 archive.org 的 morris\_worm\_source\_code\_release 条目直接下载和分析——该蠕虫当年经 fingerd、sendmail 等途径感染了约 10% 的互联网并促成 CERT 成立，事件还产生了美国依据 1986 年《计算机欺诈与滥用法》（CFAA）的首例重罪定罪。需要注意的是，评论者 sgnelson 与 bentley 指出作者未披露这些档案的实际来源（对为何“未获授权”说明来源提出质疑）且未联系 Robert Morris 本人，因此研究者在引用这批代码时应明确标注出处尚未经独立验证，避免将其当作经过权威确认的定本使用。

**「社区讨论」** 评论者的质疑集中在可验证性上：bentley 批评文章行文“被 AI 撑得臃肿”，并追问作者是否尝试联系过 Robert Morris（其列出的联系名单中此人明显缺席）；sgnelson 则质疑作者以“未获授权”为由拒绝透露代码出自谁的档案能否令人信服。另有评论建议作者向相关情报机构提交 FOIA 信息公开申请一试，并补充了 Robert T. Morris 曾与 Paul Graham 共同创办 Viaweb 和 Y Combinator 的背景信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://github.com/arialdomartini/morris-worm?ref=ciberseguridad.blog">GitHub - arialdomartini/ morris - worm at ciberseguridad.blog · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://breachroad.com/en/blog/morris-worm-1988/">Morris Worm ( 1988 ): How It Worked and What It Broke</a></li>

</ul>
</details>

**标签**: `#morris-worm`, `#security-history`, `#malware-analysis`, `#digital-archiving`, `#computer-security`

---

<a id="item-tech-news-7"></a>
### [Umber-Finch-check 工具检测 Claude Desktop 是否运行过隐藏设备检查](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一个社区制作的 GitHub 工具 Umber-Finch-check（仓库属于用户 LayoutXML）用于检测 Claude Desktop 应用是否曾在用户电脑上运行其未公开的“设备检查”。该工具于 2026 年 12 月 28 日由用户 prototo3 提交至 Hacker News，获得 786 分和 282 条评论，讨论集中在 AI 厂商未披露的遥测行为与隐私政策披露义务上。现有材料未说明该设备检查收集哪些数据、何时引入或如何运作，也没有记录 Anthropic 的任何回应；“隐藏”这一说法来自工具作者与评论者，尚未经过独立核实。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景：Umber Finch 模块的发现与移除」** 2026 年 12 月，用户 LiteLoaderCC 在 Claude Desktop 中发现一个名为 Umber Finch 的加密模块，它能够收集设备 ID 和网络数据，并可由 Anthropic 的服务器在用户登录后远程解锁和激活 \[tool-2-3\]\[tool-2-1\]。Anthropic 称这是一次反滥用测试，目前已将该检查关闭并从 Claude Desktop 中移除，但企业买家仍未获得关于其收集范围、数据保留及数据保护协议权利的公开说明 \[tool-2-1\]\[tool-2-2\]。

**「影响：隐藏设备检查已停用，用户可自查」** 此次曝光的直接后果是：Anthropic 已停用 Claude Desktop 中这一旨在识别账号转售商的隐藏设备检查模块，并承认该代码的范围超出了识别欺诈账号所需的程度；但关于这个检查能在用户电脑上查看什么、实际收集了哪些数据，目前仍没有明确答案。曾运行过 Claude Desktop 的用户若想确认自己是否被扫描过，可以使用社区工具 Umber-Finch-check 检查本机是否留有该设备检查的运行痕迹。

**「社区讨论」** 评论中最集中的分歧是“这与普通回传遥测有何区别”：risphere 认为隐私政策从未提及该设备检查，因此它很可能违法（属个人判断，未经核实），reluctant\_dev 则进一步将事件与 Anthropic 对用户一贯“家长式”态度的批评联系起来；puttycat（声明并非为其辩护）和 \_ink\_ 则认为任何应用在操作系统机制下都能收集并回传数据，其中 \_ink\_ 也承认该加密可执行文件确实可疑，但质疑是否值得如此愤怒。lacoolj 从实操角度建议，此类检测工具应公开说明受影响的位置和步骤，而不是只分发可下载的脚本，理由是如今很少有人有时间逐一审阅脚本源码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trustthebench.com/news/anthropic-claude-desktop-umber-finch-device-check">Anthropic pulls hidden Umber Finch check from Claude Desktop</a></li>
<li><a href="https://ctol.digital/news/anthropic-claude-desktop-umber-finch-device-check-enterprise-privacy-risks/">Anthropic Removed Claude’s Hidden Device Check. Enterprise ...</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/anthropic-quietly-spied-on-claude-desktop-accounts-to-hunt-resellers-and-now-its-in-damage-control-mode/">Anthropic quietly spied on Claude Desktop accounts to hunt ...</a></li>
<li><a href="https://www.msn.com/en-us/news/other/anthropic-removes-hidden-claude-desktop-module-after-privacy-backlash-over-device-checks/ar-AA2kvVCk">Anthropic removes hidden Claude desktop module after privacy ...</a></li>
<li><a href="https://www.macobserver.com/news/anthropic-quietly-tested-device-checks-in-claude-desktop-then-disabled-them-after-backlash/">Anthropic Quietly Tested Device Checks in Claude Desktop ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#claude-desktop`, `#anthropic`, `#vendor-trust`

---

<a id="item-tech-news-8"></a>
### [中国发现针对 AI 开发环境的 Windows 木马：窃取凭据并盗用算力挖矿](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心（CVERC）等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，借助延时休眠、反调试等手段规避检测，可运行 7 款挖矿程序挖掘 30 余个币种，盗用受感染设备的 CPU 和 GPU 算力；同时会窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据。通报认为其可能造成敏感信息泄露和经济损失，风险主要集中在 Windows 上使用 AI 编程工具的开发者。据中国新闻网对 CVERC 技术分析的报道，本次披露暂未附感染途径、失陷指标（IOC）等更深入的技术细节。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心（CVERC）是中国官方的计算机病毒监测与预警机构，本次预警由该中心与计算机病毒防治技术国家工程实验室依托国家计算机病毒协同分析平台联合发布。理解这一预警的关键在于：Claude Code、Cursor IDE 等 AI 编程助手通常需要开发者在本机登录或配置 API 密钥才能调用 AI 服务，此类凭据一旦失窃便可能被他人冒用账户及额度。而借助受害者 CPU/GPU 算力偷挖加密货币的&quot;挖矿木马&quot;本身是恶意软件中长期存在的类型，并非新现象，此次的特殊之处在于攻击目标延伸到了 AI 开发工具。

**「对 Windows 开发者的影响与应对」** 受影响最直接的是在 Windows 上进行 AI 开发的用户：一旦感染，本地保存的 Claude Code、Cursor IDE 凭据及 Telegram、Discord 和 18 款浏览器中的登录信息可能被窃取，AI 服务的账号与 API 配额存在被盗用风险；同时 CPU/GPU 将被长期占用运行 7 款挖矿程序、挖掘 30 余个币种，带来性能下降和经济损失。建议开发者排查系统中伪装成 Windows 服务的可疑进程，及时轮换 Claude Code、Cursor 等工具的密钥与登录会话，并减少在浏览器中保存凭据。另据报道，该木马具备较强的反检测能力，会在任务管理器打开时隐藏自身，因此仅凭任务管理器观察资源占用难以发现异常，宜使用独立的安全或监控工具核查 GPU/CPU 异常负载。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cverc.org.cn/head/zhaiyao/news20261228-fhxmmbd.htm">关于针对人工智能开发环境的复合型木马病毒攻击活动的预警报告</a></li>
<li>Trojan found in China steals Claude Code and Cursor logins and mines cryptocurrency on AI developers’ GPUs</li>
<li>China CVERC warns of Trojan stealing Claude Code, Cursor keys | MLQ.ai</li>
<li>Trojan steals Claude Code and Cursor logins and hides when Task Manager opens - MACCUS</li>

</ul>
</details>

**标签**: `#malware`, `#credential-theft`, `#ai-developer-tools`, `#cryptomining`, `#security`

---

<a id="item-tech-news-9"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

网络监控工具 Cacti 披露一个 CVSS 评分为 9.8 的严重漏洞（以 GHSA-qpc4-4j9q-wc9g 跟踪，暂无 CVE 编号），影响 1.2.0 至 1.2.31 版本：当 nginx 未先检查文件是否存在就把请求转发给 PHP-FPM 时，未认证攻击者无需登录即可创建永久管理员账户。概念验证代码已公开，但截至报道发布尚无修复版本，也暂无确认的在野攻击。研究人员已在实验室环境中复现该攻击，并验证了三种可阻止攻击的配置。建议管理员限制对 Cacti 的访问、为 PHP location 添加文件存在性检查（如 try\_files）或将 cgi.fix\_pathinfo 设为 0，并排查可疑账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「技术背景」** Cacti 是一款通过 Web 界面使用的网络监控工具，其 PHP 代码通常部署在 nginx 之后、由 PHP-FPM 执行，因此服务器的转发配置直接决定哪些请求能到达后端脚本。本次漏洞的触发条件对应 PHP 部署中与 cgi.fix\_pathinfo 相关的一类已知隐患：当 nginx 不先检查请求的文件是否真实存在就把请求交给 PHP-FPM 时，后端会处理指向磁盘上不存在脚本的请求路径，而公告给出的缓解措施中，为 PHP 位置添加文件存在性检查和将 cgi.fix\_pathinfo 设为 0 正是针对这一转发与路径处理机制。由于尚未分配 CVE 编号，该漏洞目前以 GitHub 安全公告编号 GHSA-qpc4-4j9q-wc9g 跟踪，公告发布在 Cacti 项目的 GitHub 页面上。

**「影响与应对」** 运行 Cacti 1.2.0 至 1.2.31、且 nginx 在未做文件存在性检查的情况下将请求转发给 PHP-FPM 的组织，面临攻击者免登录创建永久管理员账户的现实风险；由于修复版本尚未发布且概念验证代码已公开，管理员应立即采取临时缓解措施——在 nginx 的 PHP location 中添加 try\_files 等文件存在性检查或设置 cgi.fix\_pathinfo=0，限制访问，并排查现有管理员账户与 SNMP 字符串。需要留意的是，利用前提是该特定的不安全 nginx 配置：报告者指出若将此前置条件按高攻击复杂度计算，CVSS 评分将从 9.8 降至 8.1，不满足该配置条件的部署不受此攻击路径影响，且目前暂无在野利用的确认报告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts ...</a></li>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://intel.threadlinqs.com/threat/TL-2026-9073">GHSA-qpc4-4j9q-wc9g Cacti Auth Bypass: Detection &amp; IOCs</a></li>
<li><a href="https://fieldeffect.com/blog/two-unpatched-cacti-vulnerabilities-require-mitigation">Cacti flaws require immediate mitigation - fieldeffect.com</a></li>

</ul>
</details>

**标签**: `#security`, `#cacti`, `#nginx`, `#php-fpm`, `#vulnerability`

---

<a id="item-tech-news-10"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群，宣称支持 10 万亿参数训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥（KUAE）3.0 十万卡超级智算集群，宣称可提供 240 EFLOPS 的 AI 算力，并支持 10 万亿参数以上的大模型训练。该集群采用十万卡单体液冷超节点设计，官方给出系统内存 25PB、存储 350PB、运行稳定性 95% 以上、系统功率 185MW 等指标。摩尔线程同时发布了包含训练诊断工具 KUAE Insight、性能仿真工具 SimuMax 的 AI 训练套件，称其支持强化学习常用框架。上述规格均为发布会上的官方宣称数据，报道未附独立测试结果、交付时间或价格信息，实际性能与落地情况尚待验证。

telegram · zaihuapd · 12月29日 04:22

**「背景：夸娥平台从万卡到十万卡的演进」** 夸娥（MTT KUAE）是摩尔线程面向智算中心的全栈解决方案，据其官网介绍，该方案基于 MTT S5000 GPU 与双路 8 卡 GPU 服务器 MTT SGX5000 一体化交付，用于解决大规模 GPU 算力的建设和运营管理问题。2026 年 11 月下旬，摩尔线程发布了夸娥 AI 训练套件 v2.2.0，称其整合主流训练框架与训练辅助工具、覆盖预训练和后训练全流程，可支撑万卡规模的万亿参数模型训练。此次发布的夸娥 3.0 将单体集群规模从万卡量级扩展到十万卡液冷超节点，可支持的模型参数规模也由万亿级提升至 10 万亿级以上。

**「对机构与开发者的影响」** 对需要评估超大规模训练算力的机构而言，夸娥 3.0 提供了一个官方宣称支持 10 万亿参数以上训练的国产十万卡集群选项；但 240 EFLOPS 算力、95% 运行稳定性、185MW 系统功率等关键指标均出自摩尔线程自身发布，尚无独立基准测试，实际采购或选型前应要求第三方实测或已部署案例数据加以验证。对 MUSA 生态开发者而言，与集群一同发布的 KUAE Insight 训练诊断工具和 SimuMax 性能仿真工具支持强化学习常用框架，可用于大规模训练任务的诊断与性能评估。此次发布距摩尔线程 12 月 5 日登陆科创板（发行价 114.28 元/股、募资 80 亿元、开盘市值超 3000 亿元）仅三周余，后续实际部署数据将是检验上述官方规格的下一步观察点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.mthreads.com/product/KUAE">MTT KUAE | Moore Threads</a></li>
<li><a href="https://developer.mthreads.com/news/98">摩尔线程发布KUAE Training Suite v2.2.0，构建万卡万亿模型工厂训练...</a></li>
<li><a href="https://www.thepaper.cn/newsDetail_forward_32112216">摩尔线程市值3000亿，科创板今年最大IPO诞生_澎湃号·湃客_澎湃新闻-Th...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#GPU clusters`, `#Moore Threads`, `#AI training infrastructure`, `#China tech`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 482B 参数 MoE 扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 开源的 MAGI-2 是 482B 参数、能同时生成视频与立体声音频的 MoE 扩散 transformer,其中 36 层 MoE 含 4,096 个专家、共约 864 GiB 路由权重,远超单卡显存;vLLM-Omni 因此在发布当天给出了覆盖 NVIDIA、升腾与 Intel 硬件的完整服务实现。

**「方案」** 作者按路由头分片专家:8 路 Ulysses 下每个 worker 拥有 2 个头及其全部 512 个专家,all-to-all 每方向每头只需传一个 512 维向量,不受每头激活 8 个专家的影响。在 8×B300 上把 FlashInfer 路由专家从 BF16 换成 NVFP4,峰值显存从 173.42 降到 89.41 GiB、耗时几乎不变\(113.36→111.58 秒,单次计时\),但相对原生 BF16 的 RGB 误差从 1.44 升到 7.23,MXFP8 以 114.73 GiB、误差 2.37 居中。Sol-Attn 让音频、文本与参考 token 所在块保持稠密,长序列算子级测试加速 3.3–3.55 倍;卸载诊断显示更快的注意力会压缩预取窗口,而 B200 保留 22 层常驻虽使每步权重流量减少 43.6%,40 层耗时却仅快 0.9%,单次 trace 不足以判定端到端胜负。优化构建使 B300 延迟 8 卡降 8.0%、4 卡降 19.8%,但作者注明 4 卡结果与解码布局变化混淆,且未评分音频质量与唇形同步;8 卡对比中 45 组输出数组逐位一致。升腾 950 则由 MindIE-SD 的 EagleQBSA 稀疏注意力与融合 mhmoe 内核提供同类路径。

**「启示」** 作者的核心论点是:首日服务这类超大 MoE 扩散模型,关键在于按路由头分片专家并依据实测的显存、延迟与误差权衡做取舍,坦诚的测量方法比任何单一加速数字更具普适参考价值。

**标签**: `#mixture-of-experts`, `#diffusion-transformer`, `#video-generation`, `#expert-parallelism`, `#quantization`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 盘点 2026 年市场：美股创新高后回调，美联储重启加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 以六张图表盘点 2026 年的动荡行情：标普 500 指数 10 月 6 日创下 7,818.93 点的历史收盘新高后于 11 月步入回调，AI 芯片龙头英伟达股价截至 12 月 24 日全年累计下跌 24%。政策方面，美联储在 5 月上任的新主席凯文·沃什（Kevin Warsh）领导下转向紧缩，于 9 月实施 2023 年以来首次加息并在 12 月再度加息，将基准利率区间升至 4.00%至 4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 美联储政策逆转源于通胀顽固高于 2%目标：凯文·沃什（Kevin Warsh）5 月接任主席后，12 月 9 日联邦公开市场委员会一致投票加息 25 个基点（即 0.25 个百分点），为年内第二次加息，沃什在会后称“通胀过高，压低通胀是我们的职责”。油价冲击的机制是地理要道受阻：2 月 28 日美国与以色列对伊朗开战后，伊朗封锁了全球能源贸易咽喉霍尔木兹海峡，自冲突爆发至 3 月底布伦特原油价格累计上涨约 65%（约合每桶 46 美元），录得有史以来最大单月涨幅。IPO（首次公开募股）热潮的两个里程碑：SpaceX 于 6 月 12 日上市，Anthropic 随后在 11 月 18 日以每股 83 美元定价、募资约 813 亿美元、估值约 1.5 万亿美元，刷新纪录。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/09/fed-rate-decision-december-2026-live-updates.html">Fed interest rate decision December 2026: Live updates - CNBC</a></li>
<li><a href="https://www.reuters.com/business/fed-poised-unveil-rate-hike-updated-policymaker-projections-2026-12-09/">Fed raises rates, sees more hikes coming; Warsh says ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://blogs.worldbank.org/en/opendata/strait-of-hormuz-disruption-sends-oil-prices-surging">Strait of Hormuz disruption sends oil prices surging</a></li>
<li><a href="https://en.wikipedia.org/wiki/Initial_public_offering_of_SpaceX">Initial public offering of SpaceX - Wikipedia</a></li>
<li><a href="https://www.airosetta.com/en/news/anthropic-ipo-83usd-1-5-trillion">Anthropic Prices Record IPO at $83 a Share, Valued at About...</a></li>

</ul>
</details>

**标签**: `#S&amp;P 500`, `#artificial intelligence capex`, `#Federal Reserve`, `#oil prices`, `#Nvidia`

---