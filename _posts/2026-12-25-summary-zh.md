---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 31 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [荷兰法院以隐私为由责令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员披露针对 AirDrop 的零点击 TLS 攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [黄仁勋宣布英伟达将转型为前沿 AI 模型公司](#item-tech-news-3) ⭐️ 8.0/10
4. [上游 anacron 被植入后门，Ubuntu 26.10 与 Kali 受影响](#item-tech-news-4) ⭐️ 8.0/10
5. [Jeff Geerling 实现 Arm 黑苹果:为 AMD RDNA3 GPU 手写 Metal 驱动](#item-tech-news-5) ⭐️ 8.0/10

**财经新闻**
1. [路透社：地方国资收紧，追觅搁置港股 IPO 并获京东纾困](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [荷兰法院以隐私为由责令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

据路透社 2026 年 12 月 24 日报道，荷兰一家法院下令 Meta 停止在荷兰销售其智能眼镜，起因是对这类设备在公共场所进行隐蔽拍摄的隐私担忧。法院的核心理由是：这类外观与普通眼镜几乎无异、仅靠一枚 LED 指示灯提示拍摄状态的产品，会把判断“自己是否正在被拍摄”的负担转嫁给旁观者，旁观者不应被迫逐一辨别普通眼镜与拍摄设备。现有报道未说明该禁令是临时措施还是终局判决，也未提及 Meta 是否上诉或作出回应。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 涉案产品是 Meta 与眼镜行业巨头 Luxottica 合作、以 Ray-Ban 品牌销售的智能眼镜，外观与普通眼镜几乎没有差别，但内置可拍照和录像的摄像头，拍摄时仅以一枚小指示灯提示录制状态。有评论者引用荷兰刑法第 139a–b 条与第 441b 条指出，在公共场所用隐蔽摄像头偷拍陌生人或秘密录音在荷兰本已构成刑事犯罪，未经同意发布相关内容还可能附带民事责任。如何把这套既有规则适用于一款旁观者难以与普通眼镜区分、不易察觉是否在录制的消费级摄像设备，正是本案提出的新法律问题。

**「对荷兰市场的即时影响」** 荷兰零售商须立即停止销售 Meta 内置摄像头的智能眼镜（包括与 Ray-Ban 联名的产品），消费者将无法在荷兰通过正规渠道购买；法院认定该设备对隐私构成威胁，多家媒体报道确认禁令为即时生效。在荷兰销售或备货此类眼镜的商家应即刻下架并暂停相关进货，以遵守法院命令、避免违规。该命令由荷兰法院作出，其直接效力限于荷兰境内的销售行为。

**「社区讨论」** 在 Hacker News 逾千条评论的讨论中，有评论者赞许并引述判词，强调法院的顾虑是旁观者从此须自行判断眼前的“普通眼镜”是否为 Meta 眼镜、还要查看 LED 指示灯才能确认未被拍摄；另有评论者反驳称，商店摄像头和衬衫口袋里的手机同样在持续拍摄路人，质疑为何单独禁售这款产品。也有评论指出，荷兰刑法（第 139a–b、441b 条）本已将在公共场所隐蔽拍摄或录音定为刑事犯罪并附带民事责任，此类用法早已违法；还有人提到 Luxottica 与 Meta 一同被诉，而 Ray-Ban 品牌本身几乎未受声誉影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#smart-glasses`, `#meta`, `#regulation`, `#wearables`

---

<a id="item-tech-news-2"></a>
### [研究人员披露针对 AirDrop 的零点击 TLS 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员在 calif.io 发布研究,称在 Apple AirDrop 的 TLS 实现中发现漏洞,并以此构造出完整的零点击攻击链,该链还与一个 PDF 查看器漏洞串联利用。由于 AirDrop 在 Apple 设备上默认启用,若攻击成立,用户在无任何交互的情况下即可被触发,潜在影响范围覆盖大量 iPhone、iPad 和 Mac 用户。目前这是研究者一方的披露声明,所提供的材料中未包含 Apple 的回应或漏洞修复状态。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 在「仅限联系人」（Contacts Only）模式下依靠一条基于 TLS 的身份验证流程来确认发送者属于机主的通讯录，验证通过后文件才会被自动接收，这套机制正是本次攻击所绕过的信任基础。据后续报道，该研究针对 iOS 27.3，攻击者利用一张损坏的证书搭配真实的验证记录来伪造设备所有者身份，相关缺陷被第三方报道关联到苹果的 CVE-2026-114015，使恶意文件在零点击的情况下被自动接受并打开。

**「对用户的影响：锁定模式并非完整防线」** 对保持 AirDrop 默认开启的用户，这条零点击链意味着恶意文件可以在没有任何用户操作的情况下到达设备；讨论中引用的研究原文还指出，锁定模式（Lockdown Mode）只是把自动接收改为先询问，伪造的发送者身份依然有效——请求可以显示为来自你自己的设备或某个联系人，用户仍可能被诱导手动点按接受。因此不应把锁定模式当作针对此类攻击的完整防线：2026 年 11 月的研究者演示显示，通过恶意 AirDrop PDF 可以绕过 iPhone 18 Pro 上的锁定模式，且越狱在 iOS 27.2 更新后依然存活。可行的应对是：对任何 AirDrop 接收提示保持警惕，即使对方显示为本人设备或联系人，也不要确认接收来路不明的文件。

**「社区讨论」** 评论区围绕攻击面展开讨论:cromka 质疑 iOS 为何频繁出现 PDF 查看器类漏洞并怀疑相关组件的沙箱隔离,neverrroot 回应称此类 PDF 漏洞并非 iOS 独有,但认为 AirDrop 漏洞与 PDF 漏洞的组合后果尤其严重。另有用户 neuralkoi 依据研究原文推断研究者可能还掌握包括沙箱逃逸在内的三个 iOS 关键漏洞、并质疑是否已向 Apple 披露;他同时转述称 Lockdown Mode 下设备接收文件前会先请求用户确认,但攻击者伪造的发送者身份\(可伪装成用户自己的设备或联系人\)仍然有效——以上均为讨论者的解读或转述,未经独立证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://onejailbreak.com/blog/calif-research-details-0-click-airdrop-chain-on-ios-27-3/">Calif Research Details 0-Click AirDrop Chain on iOS 27.3</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>
<li><a href="https://www.gadgetreview.com/apples-lockdown-mode-was-supposed-to-protect-iphones-hackers-found-a-way-around-it">Apple&#x27;s Lockdown Mode Was Supposed to Protect iPhones ...</a></li>
<li><a href="https://dev.to/saeediphone/security-research-lockdown-mode-bypass-and-persistence-on-ios-27-2jb2">Security Research: Lockdown Mode Bypass and Persistence on ...</a></li>

</ul>
</details>

**标签**: `#security`, `#ios`, `#exploit-chain`, `#airdrop`, `#tls`

---

<a id="item-tech-news-3"></a>
### [黄仁勋宣布英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

英伟达 CEO 黄仁勋宣布公司将转型为“前沿 AI 模型公司”，并就芯片表示：“凡有疑问之处，我们将在整个供应链中保留对技术的所有权”“与其销售产品，我们基本上将改为出租产品”。据 12 月 24 日的报道，这一表态被解读为在芯片追踪等监管需求下，从出售芯片转向按订阅出租的硬件即服务模式，但目前仅为宣布的方针，报道并未说明“前沿 AI 模型公司”究竟指自研前沿大模型还是芯片订阅业务，也没有给出任何具体产品或时间表。若英伟达真的开始自训前沿模型，它将与 OpenAI、Anthropic 等既是其大客户、又依赖其 GPU 供应的实验室形成直接竞争。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达长期以来的核心角色是向 AI 行业供应 GPU,OpenAI、Anthropic 等前沿模型公司本身就是它的芯片客户。据 CNBC 报道,就在 2026 年 12 月 1 日,英伟达已发布开放权重的 Nemotron 4 模型,并将其称为公司最新的、面向编程与智能体的前沿模型。此次

**「影响」** 对英伟达的现有客户而言，最直接的后果是供应商与竞争者角色重叠：OpenAI、Anthropic 等既是其最大的芯片买家，又将成为其模型业务的竞争者，有讨论者援引 3dfx 因与自家客户竞争而最终被英伟达低价收购的历史提出警示。据该报道，黄仁勋还表示

**「社区讨论」** 讨论最集中的分歧是渠道冲突：一位评论者以 3dfx 最终被英伟达低价收购的历史为例，警告与自己客户竞争的风险，另一位则认为面对 OpenAI、Anthropic 等客户自研 GPU 和 ASIC 的计划，这一步可能是英伟达被迫的防守之举。其他有实质内容的意见还包括：前沿模型训练人才高度集中在现有头部实验室手中，英伟达未必能吸引到他们；以及机器人等场景因延迟、安全和连续性要求，推理硬件必须留在工厂本地，云端托管模式难以覆盖这类需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html">Nvidia announces Nemotron 4 open models with Huang back as CEO</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang: Nvidia Will Now Be a Frontier AI Model Company</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#ai-industry`, `#frontier-models`, `#business-strategy`, `#hardware`

---

<a id="item-tech-news-4"></a>
### [上游 anacron 被植入后门，Ubuntu 26.10 与 Kali 受影响](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

2026 年 12 月 24 日，oss-security 邮件列表披露上游 anacron 2.3-46 至 2.3-53 版本被植入后门；anacron 是针对挂起到内存（suspend-to-ram）场景做了适配的 cron 变体，其依赖方大多与桌面和笔记本环境相关。Ubuntu 26.10 和 Kali Linux 已随附受影响的包，其中 Ubuntu 26.10 桌面版默认安装 anacron，Ubuntu 27.04 日常构建版和 Debian testing live 镜像同样包含；Debian 稳定版用户不受影响（trixie 仅含 2.3-43），除非运行 testing 或 sid。后门载荷从 /tmp 读取，攻击者至少需要本地写文件权限，因此目前判断更接近本地提权而非远程入侵，完整影响细节尚未完全公开。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「anacron 与后门触发原理」** anacron 是对 cron 的补充，专为经常关机或休眠的桌面与笔记本设备补跑错过的定时任务；据披露信息，本次被植入后门的版本在 Ubuntu 26.10 这类非 LTS 桌面发行版中默认存在，并以 root 权限运行。后门的触发机制是：当 /tmp 目录中出现与特定 SHA-256 哈希匹配的 4KB 文件时，anacron 会以 root 身份执行该文件中的载荷，真实载荷内容尚未公开，推测是用于拉取后续代码的 stager。由于利用前提是攻击者已能在目标机器上写入文件，这次事件被普遍解读为本地权限提升而非远程入侵，手法与 2024 年 xz-utils 后门所揭示的上游开源供应链攻击风险相呼应。

**「Ubuntu 26.10 与 Kali 用户需排查本地提权后门」** oss-security 发布者已在本地实测确认后门可运行：把攻击者的哈希替换为自己的字符串后，anacron 会执行其中的载荷（测试中运行“id &gt; /tmp/backdoor”）。由于载荷从 /tmp 读取，攻击者至少需要本地写入权限，当前证据指向的是本地提权风险而非远程入侵。受影响范围集中在较新发行版：社区成员核对发行版软件包索引指出，Ubuntu 26.10 桌面版默认安装 anacron，Ubuntu 27.04 每日构建与 Debian testing live 镜像同样如此，Kali 也随附了受影响版本；Debian stable（trixie 仅 2.3-43）用户除非使用 testing 或 sid，否则不受影响。受影响用户应核对本机 anacron 版本是否落在 2.3-46 至 2.3-53 区间，并排查 /tmp/anacron-\* 是否残留载荷：有社区成员在虚拟机中以无害载荷实测发现，anacron 会给载荷文件附加邮件头使其约 4300 字节，仅查找 4096 字节文件会漏检，可改用“sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\*”匹配，但若后门已运行且文件已被删除，该方法无法检出。

**「社区讨论」** 评论者 dathery 澄清受影响版本均比任何 Debian 稳定版中的包更新，因此稳定版用户不受影响；shmulc 则在虚拟机中实测后提醒，若后门已运行，仅搜索 /tmp 下 4096 字节的文件会漏检——anacron 会给载荷文件附加邮件头使其达到约 4300 字节，他建议改用 grep 匹配特定 Message-ID 字符串（例如 sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\*）。其他评论质疑对一个老旧稳定包的大幅改写为何能通过审查合并，以及攻击者为何把后门限制在需要 /tmp 写权限的本地提权，而非更具野心的远程利用路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-tech-news-5"></a>
### [Jeff Geerling 实现 Arm 黑苹果:为 AMD RDNA3 GPU 手写 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 在博客中记录了一项罕见的黑苹果成果:macOS 成功运行在 Arm 架构的 Thelio Astra 工作站上,并为 AMD RDNA3 架构 GPU 手写了一个可工作的 Metal 显卡驱动。这是作者亲自跑通并公开记录的演示,而非厂商公告;由于 Metal 缺乏面向 GPU 驱动作者的公开规格文档,该驱动只能自行摸索实现。在 Apple 转向自研芯片并逐步淘汰 Intel 支持后,黑苹果生态一度被认为走向终结,这项工作表明在非苹果的 Arm 硬件上仍存在可行路线。该文章在 Hacker News 上引发大量关注,获得 426 分和 207 条评论。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「黑苹果传统与 Apple Silicon 转型」** 黑苹果（Hackintosh）指在苹果官方机型之外的硬件上安装并运行 macOS，这一玩法长期建立在 Intel 平台之上。苹果转向自研 ARM 架构的 Apple Silicon 芯片（自 M1 起）并逐步终止对 Intel Mac 的支持，而 macOS 的 ARM 版本此前只随苹果自家硬件提供，社区一度认为黑苹果会就此终结。

**「影响」** 对需要在 Apple 不售卖的 ARM 硬件上构建或测试 macOS 软件的开发者而言，这次验证给出了一套具体可行的硬件组合：System76 Thelio Astra（最高 128 核 Ampere Altra Max、支持 8 通道 DDR4 ECC 内存的 ARMv8 平台）已被证实能运行 macOS，并借助手写的 Metal 驱动在 AMD RX 6700 XT 上跑出 GPU Compute 成绩。不过跟进者面临明确的兼容性门槛：该驱动是针对没有公开规格的 Metal 接口逆向编写的，目前演示绑定 Thelio Astra 的 Ampere 处理器平台和特定 AMD 显卡，公开结果也集中在 GPU 计算跑分，因此这类机器短期内不能视为开箱即用的 macOS 工作站。

**「社区讨论」** metal2vulkan 作者 steelbrain 在评论中指出,Metal 相当复杂且不向 GPU 驱动作者提供规格文档,并向 Geerling 提供了自己的开源一致性测试套件用于验证驱动;matthewfcarlson 则回忆,过去排查 bug 报告时多次发现所谓“Mac Pro”其实是黑苹果\(评论者提到苹果从未推出过十核 Mac Pro\),原以为 Intel 支持终止后这类情况会消失,事实证明并非如此。评论中也有不同声音:georgeburdell 认为苹果硬件本身一流、受限制的反而是系统,多数用户想要的是在苹果硬件上获得更多自由,而非用第三方硬件复刻 macOS;orthogonal\_cube 则表示在 M1 推出后以为黑苹果技艺已走到尽头,如今虽仍可行,但硬件成本比以往更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD... - Jeff Geerling</a></li>
<li><a href="https://www.phoronix.com/review/system76-thelio-astra">System 76 Thelio Astra Reviewed: High-End ARM 64... - Phoronix</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#metal-driver`, `#arm`, `#gpu`, `#reverse-engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：地方国资收紧，追觅搁置港股 IPO 并获京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士及内部消息称，中国扫地机器人厂商追觅已搁置原定 2027 年的赴港上市计划（上一轮融资估值约 700 亿元），并陆续关停卫星、造车和航空等业务。报道称其扩张高度依赖地方政府资金：旗下关联的 29 只基金中有 23 只获地方政府累计承诺出资 142 亿元，今年 6 月此类审批收紧后追觅资金受限并遭遇追债，四个月内员工减少约 1 万人至约 1.3 万人，最终由京东出手纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅是一家总部位于苏州、以扫地机器人等智能清洁设备为主的科技公司。文中“地方国资”指地方政府出资参与、用于扶持本地科技企业的产业投资基金，这类政府背景资金近年是中国科技初创企业的重要融资渠道，追觅的激进扩张正是建立在这种持续注资之上。

**「影响」** 此次收缩直接波及约 1 万名员工，而地方政府经追觅旗下基金向 80 余家初创企业累计承诺的 142 亿元出资，其回收前景也因追觅资金受阻而面临不确定性。

**标签**: `#Dreame`, `#China state capital`, `#IPO shelved`, `#layoffs`, `#JD.com bailout`

---