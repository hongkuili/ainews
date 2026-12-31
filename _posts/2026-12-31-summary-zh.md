---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 35 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [NIST 更新密码过渡指南：RSA 与椭圆曲线算法分阶段弃用](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器发布首个 Windows Alpha 版本](#item-tech-news-2) ⭐️ 8.0/10
3. [40C3 演讲：终端模拟器可通过构造转义序列被指纹识别](#item-tech-news-3) ⭐️ 7.0/10
4. [IBM 停止为咨询部门大多数职位提交或续签 H-1B 签证](#item-tech-news-4) ⭐️ 7.0/10
5. [深度解析 USB-C：线缆能力、PD 合规与静默失败](#item-tech-news-5) ⭐️ 7.0/10
6. [假日停运清单引出多起安全驱动的宕机报告](#item-tech-news-6) ⭐️ 7.0/10
7. [Helen Toner 批评 Google 含糊通报，呼吁澄清模型权重是否遭窃](#item-tech-news-7) ⭐️ 7.0/10
8. [Qwen 发布 Qwen-Image-3.5：支持多轮编辑与 RGBA 透明输出](#item-tech-news-8) ⭐️ 7.0/10
9. [小米发布具身模型 Xiaomi-Robotics-2，宣称可 20 小时连续作业](#item-tech-news-9) ⭐️ 7.0/10
10. [中国首个 L2 组合驾驶辅助强制国标发布，2027 年起实施](#item-tech-news-10) ⭐️ 7.0/10
11. [开源 UEFI 工具解锁 RTX 40 系被软屏蔽的 CUDA 核心](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [美联储 12 月纪要:官员预计继续加息,部分不排除单次加息 50 个基点](#item-finance-news-1) ⭐️ 8.0/10
2. [市场监管总局出台外卖补贴规范十条，禁止平台强制商家骑手承担补贴成本](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导账期管理](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 更新密码过渡指南：RSA 与椭圆曲线算法分阶段弃用](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家标准与技术研究院（NIST）于 12 月 30 日更新其密码算法过渡指南；同日，包括国家安全局（NSA）在内的五家美国政府机构发布联合声明，呼吁加速迁往后量子密码。根据指南，小于 384 位的椭圆曲线算法（如 P-256、Ed25519）即日起弃用，2027 年 12 月 31 日后禁用；RSA 及 P-384 及以上曲线的椭圆曲线密码自 2028 年 12 月 31 日起弃用，2032 年底后拟全面禁用。声明同时列出 DSA、已弃用的 Diffie-Hellman 组和配对密码三类算法，称其最为脆弱、需要立即缓解。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 曾于 2026 年 10 月发布 IR 8547 最终版，为经典公钥算法的退役设定了过渡时间表：RSA-2048 与 P-256 等 RSA 及椭圆曲线密钥计划在 2030 年后弃用，2035 年后在 NIST 标准中禁用。浏览器生态此前也已先行行动——Chrome 于 2026 年 12 月 3 日宣布，将自 2027 年 3 月起不再信任 P-256 CA 密钥。此次 12 月 30 日的指南更新在 IR 8547 框架基础上进一步收紧时间线，把部分经典算法的弃用与禁用节点明显提前。

**「对工程实践的影响」** 对开发者而言，直接后果是 SSH 密钥、TLS 证书、JWT 签名等日常依赖的算法进入明确倒计时：P-256、Ed25519 等小于 384 位的椭圆曲线算法现已弃用、2027 年 12 月 31 日后禁用，RSA 及 P-384 及以上曲线 2028 年 12 月 31 日后弃用、2032 年底后拟全面禁用，现有密钥与证书须在这一窗口内完成替换。可立即执行的动作是盘点代码与基础设施中的算法使用情况，并优先在负载均衡器、网关和服务网格上启用 X25519MLKEM768 混合密钥交换、将内部服务迁移到 TLS 1.3。美国联邦高影响系统面临的硬性截止更早：须在 2030 年 12 月 31 日前采用 PQC 密钥建立、2031 年 12 月 31 日前采用 PQC 签名，向其供货或集成的企业也需据此安排兼容性改造。

**「社区讨论」** 围绕时间表是否合理存在分歧：AnotherGoodName 认为到 2028 年底才弃用 RSA 与 P-384 以上椭圆曲线的期限过长，在当前快速变化的环境下不应提前两年设定此类截止日期；eterm 猜测更具体的公告将在 1 月中旬公布，并认为该页面除更激进的整体后量子时间表外新意有限，而 LawnGnome 反驳称此次指南对具体算法类别乃至具体算法给出了更明确的要求，并非对上月公告的简单重述。另有评论者 5G\_activated 猜测，此举背后的诱因可能是针对 256 位椭圆曲线的经典攻击而非量子计算威胁，NIST 只是借机推动整体转向后量子算法，此为个人猜测而非官方说明；一位非密码专业开发者则询问现在生成 SSH 密钥和 JWT 应改用哪些算法，反映出普通工程师对可操作迁移指引的需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cyberssl.com/blog/chrome-p256-ca-distrust-rsa-ecc-keys">Chrome Distrusts P - 256 CA Keys in March 2027 : RSA and ECC Key...</a></li>
<li><a href="https://postquantum.com/security-pqc/nist-ir-8547-final/">NIST IR 8547 Final: What Changed From the Draft</a></li>
<li>Post-Quantum Cryptography: Enterprise Auth Migration Guide</li>
<li>Post-quantum cryptography migration plan: 2026-2035</li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器发布首个 Windows Alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

从零编写、不基于 Chromium 的独立浏览器 Ladybird 发布了首个 Windows Alpha 版本，这是该引擎首次原生登陆 Windows 平台。公告发布于 ladybird.org 官方博客，项目目前仍处于 Alpha 早期阶段，实际采用率有限。据评论中引用的公告内容，Ladybird 承诺没有“默认搜索协议”、加密代币或其他形式的用户变现。早期用户实测显示其冷启动内存约为 112MB，但打开 5-6 个重型站点时可升至约 1.5GB。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个不基于 Chromium、完全从零编写的独立浏览器引擎，2026 年 9 月 30 日它首次发布了 macOS 和 Linux 的 alpha 版本，包含 JavaScript JIT、新的 WebAssembly 引擎和重新设计的界面。其后的 2026.51.0 版本加入了浏览器扩展、Service Worker 和 DNS over HTTPS 支持（扩展 API 尚不完整，但许多常用扩展已能运行）。截至 2026 年 11 月底，官方团队仍计划在项目后期才支持 Windows，当时用户只能通过社区的非官方构建在 Windows 10/11 上体验代码库中已有的原生移植版本。

**「影响」** Windows 用户现在可以直接下载并测试这款原生浏览器。对开发者而言，嵌入潜力是更实际的关注点：一位开发者已将 Ladybird 用作终端图形框架 tgk.dev 的网页渲染后端（渲染到共享内存缓冲区），并评价其运行时体积小、API 良好、许可证合适，预计会出现类似 Electron/Tauri 的 Ladybird 方案。需要注意它仍是 Alpha 版：用户测试显示打开多个重型站点时内存占用明显上升，部分重 Canvas 或 WASM 页面的性能也还落后于 Chrome。

**「社区讨论」** 讨论中最有价值的反馈来自实测数据：一位用户记录了从冷启动约 112MB、播放 YouTube 视频时 570MB、到打开 5-6 个重型站点约 1.5GB 的内存曲线，并指出关闭站点后内存迅速回落至 180MB；另一位 macOS 用户发现重 Canvas 页面略慢于 Chrome，一个 WASM 乐器比 Chrome 多出约 50-100ms 延迟。此外，有开发者看好其作为 Electron 替代品的嵌入前景，有用户确认可下载安装 uBlock Origin 的 Firefox 版 xpi 文件，还有人称赞它首次启动时没有立即发起任何对外请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/news/">News - Ladybird</a></li>
<li><a href="https://ladybird.org/index">Ladybird GitHub - ElRobaMichis/ladybird-browser-windows: Unofficial ... Releases · LadybirdBrowser/ladybird · GitHub Independent Engine Ladybird Lands on Windows—Can It Shake Up ... Ladybird Browser Launches for Windows in First Alpha</a></li>

</ul>
</details>

**标签**: `#browser-engines`, `#ladybird`, `#chromium-alternatives`, `#open-source`, `#windows`

---

<a id="item-tech-news-3"></a>
### [40C3 演讲：终端模拟器可通过构造转义序列被指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

混沌通信大会（CCC）40C3 的演讲《Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color》的视频于 2026 年 12 月 30 日发布在 media.ccc.de，探究终端模拟器在收到数 KB 精心构造的转义序列后会泄露哪些信息——据演讲内容与相关讨论，涉及终端软件身份、能力，甚至正在使用的字体。在配套的 Hacker News 讨论中，blessed 终端库维护者 jquast 给出了经其项目验证的识别手段：不同终端对 Unicode 字符宽度的测量结果各不相同（其 ttyscan 项目即据此识别终端），光标位置报告（CPR）的自动响应延迟也能有效区分终端软件。演讲包含一次客户端泄露演示，但演示所用指纹识别代码是否会开源，目前只是讨论中被观众提出的问题，尚无公开安排。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「终端转义序列的安全历史」** 终端转义序列（escape sequence）是应用程序发送给终端模拟器、用于移动光标或设置颜色等用途的特殊控制字符序列，终端对其中某些查询的自动应答（answerback）正是这类指纹识别手段所依赖的机制。转义序列有着长期的安全问题历史，此前的攻击与研究主要围绕借助恶意转义序列实现代码执行；据会议视频页面的介绍，这场演讲的思路转变在于把焦点从代码执行转向信息泄露。

**「实际影响与注意事项」** 对通过 SSH 等远程服务登录的隐私敏感用户而言，即使终端不主动上报身份，服务端也能借助精心构造的转义序列完成指纹识别：ttyscan 利用各终端独有的 Unicode 字符宽度测量辨别模拟器，通常在 200 毫秒内完成，而通过光标位置报告测量终端实际渲染行为的手法也已被用于构建 wcwidth 的宽度修正表。blessed 维护者 jquast 在评论中还指出，光标位置报告（CPR）的自动响应延迟同样是终端软件的独特指纹；Bender 则提到已在自己的 ssh 聊天服务器中内置了指纹功能，可见这类识别已有实际用途。想降低可识别性的用户可改用不响应此类探测的终端（如评论者 piekvorst 使用的 9term/Acme），开发者也可采纳评论者 nuc1e0n 的建议——展示输出并直接询问用户，而非依赖可能失准且涉及隐私的启发式自动探测。兼容性方面需注意探测本身的副作用：blessed 的 OSC 66 探针会在当前光标位置写入最多 2 个破坏性空格，而 ttyscan 若超过默认查询超时，终端响应还可能“渗入”后续程序（例如 shell 提示符）。

**「社区讨论」** 讨论中出现了实用与隐私的分歧：icecheese 给出良性用例——Durdraw 字符画编辑器若能得知用户所用字体，导出 PNG 和动画 GIF 时渲染会更精确，Bender 则称演讲中的客户端泄露演示是其最爱并追问代码开源时间。nuc1e0n 反对这种做法，认为对 256/24 位 ANSI 能力等特性的启发式自动检测“很可能根本不可靠”，且本身构成一种隐私侵犯，更好的做法是向用户展示输出并直接询问；piekvorst 表示自己使用 9term 和 Acme、不经过传统终端模拟器，因此不会泄露此类信息。

<details><summary>参考链接</summary>
<ul>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies | Tech Bytes</li>
<li>Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color - media.ccc.de</li>
<li><a href="https://deepwiki.com/jquast/wcwidth/3.3-terminal-corrections-and-override-tables">Terminal Corrections and Override Tables | jquast/wcwidth ...</a></li>
<li><a href="https://github.com/jquast/ttyscan">GitHub - jquast/ttyscan: Queries a terminal emulator for its ...</a></li>
<li><a href="https://blessed.readthedocs.io/en/latest/api/terminal.html">terminal.py — Blessed 1.53.0 documentation</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#privacy`, `#escape-sequences`

---

<a id="item-tech-news-4"></a>
### [IBM 停止为咨询部门大多数职位提交或续签 H-1B 签证](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

据 Law Commentary 发布的报道，IBM 将不再为其咨询部门（IBM Consulting）的大多数职位提交或续签 H-1B 工作签证申请，报道还提到了 12 月 31 日的截止期限；这一变化目前仅有媒体报道，尚无 IBM 官方声明佐证。Hacker News 上的热门评论指出，此前部分报道的表述有误：受影响的是 IBM Consulting——一个大致对标印度 TCS、Infosys 的咨询业务——其 H-1B 签证的提交与续签，而非 IBM 的所有签证担保。该评论者称 IBM Consulting 是 IBM 最大的部门，拥有超过 11.5 万名员工且多数在印度工作，并推测 IBM 的计划是更多依赖 L-1 签证，因为这类签证无需缴费、与雇主强绑定且持有人不能更换雇主。

hackernews · duhast · 12月30日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=51121758)

**「H-1B 担保机制与 IBM 此前宣布」** IBM 已于 2026 年 11 月 10 日公开宣布，将停止为旗下最大业务部门 IBM Consulting 的大多数职位提供美国签证和绿卡担保，据路透社报道该部门员工超过 15 万人。有移民法律界解读同时指出，这一决定限定于 IBM Consulting 内的大多数岗位，并不意味着全公司每份 H-1B 申请都被取消。H-1B 是美国企业雇用并留任外国技术人才的主要工作签证，由雇主提交申请并负责续签，持签者的合法工作身份与雇主绑定，因此雇主停止担保会直接关系到相关员工的去留。

**「受影响员工须在身份到期前另寻担保」** 对持 H-1B 在 IBM Consulting 美国岗位工作的员工,这一变化的后果直接且有时间压力:据报道 IBM 既不再为新员工提交申请,也不再为现有员工续签,需要续签者必须在身份到期前找到愿意接手担保的新雇主,否则将无法继续合法留在美国工作,应尽早核对各自的续签时间表。评论区有用户猜测公司将改用 L-1 签证补充人员,并称 L-1 无申请费、与雇主强绑定且持有人不能换工作——若成真,受影响员工即使留在体系内,跳槽空间也会被压缩;该转向属社区猜测,IBM 并未确认。政策成本环境也在反复:2025 年 9 月的总统公告曾对新提交的 H-1B 申请加收 10 万美元附加费,联邦法院已于 2026 年 6 月裁定撤销该费用,但上诉后续走向未定,受影响的员工与雇主仍需按规则可能再次变动来安排身份和招聘计划。

**「社区讨论」** 热门评论纠正了报道口径，认为受影响范围仅限 IBM Consulting 的 H-1B 提交与续签，并推测 IBM 会更多转向无需缴费、与雇主强绑定且持有人无法跳槽的 L-1 签证。其他评论者则批评美国技术移民体系的不可预测性：有人指出企业常钻“裁员超过一定数量后须经过冷却期才能招聘 H-1B”规则的字面空子、规避其本意，一位持移民身份的评论者与另一位讲述邻居在一夜之间被迫离国的用户都认为，官僚机构的小规模备忘录就足以颠覆普通人的生活规划，可预测性比政策细节本身更关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/technology/ibm-end-visa-green-card-sponsorship-most-roles-its-consulting-arm-2026-11-10/">IBM to end visa, green card sponsorship for most roles in its ...</a></li>
<li><a href="https://finance.yahoo.com/technology/articles/ibm-ending-immigration-sponsorship-majority-183718183.html?fr=sycsrp_catchall">IBM is ending immigration sponsorship &#x27;for the majority&#x27; of ...</a></li>
<li><a href="https://www.lawfirm4immigrants.com/ibm-ends-visa-green-card-sponsorship-consulting-2026/">IBM Ends H-1B &amp; Green Card Sponsorship: Worker Options</a></li>
<li><a href="https://www.alston.com/en/insights/publications/2026/06/federal-court-vacates-$100000-h-1b-fee">Federal Court Vacates $100,000 H-1B Fee | Alston &amp; Bird</a></li>
<li><a href="https://www.ebglaw.com/workforce-bulletin/new-100-000-h-1b-fee-proclamation-implications-and-action-steps">New $100,000 H-1B Fee Proclamation – Implications and Action ...</a></li>

</ul>
</details>

**标签**: `#tech-industry`, `#H-1B-visa`, `#immigration-policy`, `#IBM`, `#hiring`

---

<a id="item-tech-news-5"></a>
### [深度解析 USB-C：线缆能力、PD 合规与静默失败](https://chuck.is/usb-c/) ⭐️ 7.0/10

个人博客 chuck.is 刊出一篇题为《Down the USB-C rabbit hole》的深度文章，剖析 USB-C 生态中被隐藏的复杂性，主题涵盖线缆能力差异、USB Power Delivery（PD）合规性以及电阻信号等。这不是厂商公告或新品发布，而是一篇技术梳理，其价值在于解释为何看似通用的接口在线缆能力和充电行为上存在大量隐含差异。文章在 Hacker News 上引发大规模讨论（340 分、210 条评论），评论者补充了廉价设备无法从合规 PD 充电器充电等真实案例，并推荐了 whatcable（macOS）和 usbeehive/usbee（Linux、Rust 实现）等用于识别线缆实际能力的工具。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「USB-C:统一了插头，没统一能力」** USB-C 的统一主要停留在物理接口层面:插头正反对称、外形一致，但不同线缆和充电器在 Power Delivery 充电功率、数据传输速率和替代模式支持上差别很大，插得进去并不代表能正常工作。设备之间依靠线缆与插头内的电阻信号协商供电能力——评论中反复提到的&quot;two resistors&quot;指的就是这套机制——任何一方不合规范，往往表现为插上却毫无提示的静默失败，科技媒体甚至需要专门辟谣&quot;USB-C 两侧完全相同&quot;这类常见误解。据 Dzen 平台上的一篇介绍，引发讨论的博文出自 chuck.is 博主，他起初换用 USB-C 配件是为了享受单一接口带来的便利，结果反而在实际使用中掉进了兼容性的深坑。

**「实际影响」** 对用户而言,统一到 USB-C 并未真正消除不兼容,而是把不兼容变成了静默失败:讨论中有用户报告,大量廉价 USB-C 设备因两个电阻的信号不合规,无法用符合 PD 规范的充电器充电,且故障发生时难以分辨问题出在线缆、端口还是设备。可采取的措施是借助工具在插入后识别线缆的真实能力——macOS 上有 whatcable,Linux 上有以 Rust 编写的 usbeehive 及其 GNOME 扩展 usbee——并为这类设备备一根 USB-A 转 USB-C 短线作为变通。USB-IF 官方公开了 Type-C 与 Power Delivery 的测试规范及连接器与线缆组件合规文档\(v2.1b\),但讨论中有用户询问是否存在可按部件号查询产品合规性的公共注册库,暂无明确答案。

**「社区讨论」** 在讨论中，jwr 报告大量廉价设备虽有 USB-C 充电口却无法从合规 PD 充电器充电——他将原因归结为两个电阻的信号配置问题，暗示这类设备从未用合规充电器测试过，并分享了自己的变通办法：用短的 USB-A 转 USB-C 线从充电器的 USB-A 口供电；pixelmonkey 则列出了查询线缆能力的工具 whatcable（macOS）和 usbeehive/usbee（Linux 下的 Rust 实现，附 GNOME 扩展 usbee）。观点上存在分歧：at1as 抱怨 USB-C 只是把明显的物理不兼容“推深了一层”，变成难以判断是线缆、端口还是设备出问题的静默失败，blfr 则认为统一到 USB-C 带来了“一套充电器和线缆走天下”的实际便利并将其归功于欧盟统一充电器法规（此为个人观点），zackmorris 还提出希望有可按部件号查询合规性的注册库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/azVXV7BAfWb5Y4t1">Унификация разъёма USB - C не устраняет различия между... | Дзен</a></li>
<li><a href="https://www.slashgear.com/2065258/usbc-myths-that-you-need-to-stop-believing/">5 USB - C Myths That You Need To Stop Believing</a></li>
<li><a href="https://www.usb.org/usbc">USB Type-C | USB-IF</a></li>
<li><a href="https://www.usb.org/compliance">Compliance | USB-IF</a></li>

</ul>
</details>

**标签**: `#usb-c`, `#usb-power-delivery`, `#hardware`, `#developer-tools`, `#consumer-hardware`

---

<a id="item-tech-news-6"></a>
### [假日停运清单引出多起安全驱动的宕机报告](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

一篇罗列假日停运网站的清单在 Hacker News 引发热议，评论中的第一手报告显示，多起停运并非例行维护，而是安全事件所致。据订阅客户描述，DigitalOcean 旗下云 GPU 平台 Paperspace 自 12 月 22 日起主动将整个平台下线，仅保留落地页，数据中心虽在运行但控制台与 API 访问全部禁用，订阅客户同样受影响，官方邮件称此举是为调查“可疑活动”，截至清单发布时已持续超过八天。德国 Hanseatic Bank 的网上银行自 12 月 21 日起以“维护原因”停服，九天后才披露遭遇网络安全事件；清单中还出现多家澳大利亚政府网站。另有网站运营者报告，自 12 月 25 日上午 10 时（太平洋时间）起，大规模 AI 机器人攻击持续冲击小型网站，探测开放的 API 端点、尝试注册账号并测试各类表单漏洞，流量主要来自德国数据中心，也涉及荷兰、洛杉矶、Ashburn、俄罗斯和泰国等地；这些事件的具体原因与整体波及范围尚未获得独立证实。

hackernews · hubraumhugo · 12月30日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=51117176)

**「背景」** Paperspace 是 DigitalOcean 旗下的云 GPU 租赁平台，与 RunPod、LightningAI 属同类服务，订阅客户需要通过其控制台和 API 访问算力，因此跨多日的全平台下线对付费用户的影响远超普通网站的节假日闭站。其官方状态页显示，工程团队仍在调查影响 Paperspace 控制台访问与密码重置功能的问题，虽已排除部分可能原因，但根本原因尚未确认；这与评论者转述的“调查可疑活动”的说法一致，也表明该事件目前没有公开定论。

**「影响」** Hanseatic Bank 停机的后果已得到证实:该行确认一次涉及第三方供应商的网络攻击影响了部分客户的个人信息,并已为受影响客户屏蔽在线访问;据《时代周报》报道,目前未发现资金损失,银行已提出刑事控告。对云端 GPU 用户,评论中一位自称 Paperspace 客户的用户报告其付费订阅自 12 月 22 日起连续八天以上无法使用控制台和 API,依赖该平台运行任务的用户需要准备备用方案。

**「社区讨论」** 讨论的焦点是安全与可用性的取舍：px1999 认为“安全优先于可用性”正成为澳大利亚政府的取向并可能成为新常态，jrg\_ 进一步预测无力承担全天候防御的网站或将把在线时间与营业时间对齐。quietfox 则批评 Hanseatic Bank 先以“维护”为由回应、九天后才承认网络攻击的危机沟通不透明，认为这种处理损害了银行应有的用户信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://status.paperspace.com/">Paperspace Status</a></li>
<li><a href="https://hacked.com/news/hanseatic-bank-customer-data-online-banking/">Hanseatic Bank confirms customer data exposure after outage</a></li>
<li><a href="https://www.zeit.de/geld/2026-12/cyberangriff-hanseatic-bank-hamburg-online-banking-kundendaten">Hamburg: Hanseatic Bank meldet Cyberangriff - DIE ZEIT</a></li>
<li><a href="https://www.gizmotimes.com/news/hanseatic-bank-cyber-incident-online-banking-december-2026/61690">Hanseatic Bank confirms customer data affected by cyber ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#incident-response`, `#cloud-outages`, `#security-vs-availability`, `#bot-attacks`

---

<a id="item-tech-news-7"></a>
### [Helen Toner 批评 Google 含糊通报，呼吁澄清模型权重是否遭窃](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

Google 在官方博客发布了一份题为《Unauthorized exfiltration from a testing environment》（测试环境遭未授权外泄）的公告，但未明确说明被外泄的内容是否包括模型权重。AI 政策研究者 Helen Toner 随即公开批评：如果模型权重并未被窃取，Google 应当立即把这一点讲清楚；而目前的表述让人感觉权重可能确实已被带走，若属实，按她的说法这将是已知首例发生在头部 AI 公司身上的模型权重失窃事件。Simon Willison 于 12 月 30 日在其博客转引了这段评论，并形容 Google 的通报“令人沮丧地含糊”。就现有公开信息而言，权重是否真的被窃取仍没有明确答案。

rss · Simon Willison · 12月30日 12:44

**「背景」** 2026 年 12 月 24 日至 25 日，谷歌一个托管 Gemini 模型的独立云端测试环境遭外部网络入侵，公司随后在题为《测试环境遭未授权渗出》（Unauthorized exfiltration from a testing environment）的公告中披露了这起事件。所谓“模型权重”（model weights），指模型训练完成后承载其全部能力的参数文件——一旦被窃取，持有者即可据此复制出能力相当的模型，因此权重通常被视为 AI 公司最核心的机密资产之一。

**「Gemini 用户面临未决的安全不确定性」** 依赖 Gemini 模型的企业目前无法完成准确的安全评估：据 Tom&\#x27;s Hardware 报道，Google 已确认攻击者利用一名员工的凭证从测试环境窃取了与 Gemini 4 Hydrogen 和 Gemini 4 Carbon 相关的“代码副本”，但止步于此，并未说明这些模型的权重本身是否被访问。在 Google 明确澄清之前，基于 Gemini 构建产品的组织不应将“核心权重未被窃取”当作既定事实纳入威胁建模或安全承诺；若权重最终被证实外泄，Helen Toner 指出这将是已知首例发生在领先 AI 公司的权重失窃事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen">Hackers steal &#x27;copies of code&#x27; for Google &#x27;s Gemini... | Tom&#x27;...</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#google`, `#gemini`, `#model-weights`, `#generative-ai`

---

<a id="item-tech-news-8"></a>
### [Qwen 发布 Qwen-Image-3.5：支持多轮编辑与 RGBA 透明输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图与多轮编辑，并公布按张计价的定价：输入每张 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。官方称该模型经过 100 轮以上编辑仍能保持像素级一致，最多可参考 10 张图片，可原生输出 RGBA 透明图像，并支持数十种语言的文字渲染。上述关键能力目前均为官方宣称，本条消息是 Telegram 渠道对官方公告的转发，尚无技术报告、基准数据或第三方评测佐证，开源权重与具体获取方式也未见确认。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 多轮编辑指用户在同一张图像上逐轮追加修改指令，而不必每轮重新生成整幅画面，其难点在于保持未改动区域不发生变化，官方所称“100 轮以上编辑仍像素级一致”针对的正是这一稳定性指标。参考图机制则允许模型以用户提供的图片作为主体、构图或风格来源，把多张素材组合进同一输出。RGBA 是在红、绿、蓝三个颜色通道之外增加 Alpha 透明通道，使生成结果可直接用作需要透明背景的设计素材。

**「托管 API 低定价可用，自建部署尚无确认」** 对需要批量生图或多轮迭代修改的团队，Qwen-Image-3.5 的定价（输入每张 0.008 美元、1K 与 2K 同价，输出 1K 每张 0.012 美元、2K 每张 0.024 美元）把单张成本压到较低区间，第三方报道显示其目前以托管模型形式提供，原生 RGBA 输出和最多 10 张参考图的能力可直接服务于电商图合成、设计抠图等需要透明图层与多素材一致性的工作流。但官方所称“100 轮以上编辑仍保持像素级一致”属于厂商声明，暂无技术报告或第三方基准验证，公告也未确认开放权重，依赖自建部署的团队现阶段只能通过托管 API 接入，导入生产前应先实测多轮编辑的实际一致性表现。

<details><summary>参考链接</summary>
<ul>
<li>Alibaba Qwen Releases Qwen-Image-3.5 for 100+ Round Image Editing - MarkTechPost</li>
<li>Qwen-Image-3.5: From Generation to the 100th Edit</li>

</ul>
</details>

**标签**: `#image-generation`, `#Qwen`, `#Alibaba`, `#multimodal-models`, `#model-release`

---

<a id="item-tech-news-9"></a>
### [小米发布具身模型 Xiaomi-Robotics-2，宣称可 20 小时连续作业](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型。厂商自报的评测数据为：在 48 项开放任务上取得 78.1% 的平均任务进度和 54.2% 的成功率；实际部署方面，两台机器人在小米汽车工厂的拆料箱工位连续 20 小时自主作业，共折叠 3,294 个料箱，小米还称仅用五分之一的微调数据即可达到上一代模型全量数据的水平。开源模型与 API 服务目前只是计划，尚未落地。上述指标均来自小米方面经新浪财经转述的宣传口径，暂无独立验证，也未披露模型架构、任务列表等技术细节。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身基础模型（robot foundation model）是当前机器人领域的一个主流方向：不同于为单项任务单独训练专用模型，它依靠一套通用权重，让机器人在未经专门训练的场景中直接执行多种开放任务，因此“开箱即用”的泛化能力和所需微调数据量是衡量这类模型的核心指标。小米机器人官网称其致力于构建开放的具身基础模型，并称同一套权重可在未见过的场景中开箱完成 200 多项开放任务、适配一项新任务平均只需不到 2 小时的数据。Xiaomi-Robotics-2 的 GitHub 仓库目前已经上线，项目简介将其定位为“面向真实世界的通用机器人基础模型”。

**「对开发者的影响」** 对机器人开发者而言，若小米兑现计划中的开源与 API 服务，Xiaomi-Robotics-2 的权重将可直接获取，而厂商宣称的“用五分之一微调数据即可达到上一代全量数据表现”意味着把模型适配到新任务或新工位的数据采集成本可能明显降低。但开源目前只是公布中的计划，模型权重尚未发布；小米已在 Hugging Face 开设 XiaomiRobotics 组织并托管 Xiaomi-Robotics-U0-4B 等模型，关注该组织页面是确认 Robotics-2 权重实际上线与否的最直接途径。在第三方独立评测出现之前，20 小时工厂部署、3,294 个料箱等数字仍应视为厂商自报结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/">Xiaomi Robotics</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-2">XiaomiRobotics/Xiaomi-Robotics-2 - GitHub</a></li>
<li><a href="https://huggingface.co/XiaomiRobotics/Xiaomi-Robotics-U0-4B">XiaomiRobotics/ Xiaomi - Robotics -U0-4B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#industrial automation`, `#open source`

---

<a id="item-tech-news-10"></a>
### [中国首个 L2 组合驾驶辅助强制国标发布，2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布强制性国家标准《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026），自 2027 年 1 月 1 日起实施，这是中国针对 L2 级组合驾驶辅助的首个强制性国标。标准按功能将系统分为基础单车道、基础多车道和领航驾驶辅助三类。条款对驾驶员状态检测和人机交互作出明确规定，并厘清驾驶员与系统之间的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，同时规定了数据记录要求；作为强制性国标，相关 L2 辅助驾驶系统实施后须满足这些要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** L2 级组合驾驶辅助是指系统同时控制车辆横向（转向）与纵向（加减速）运动、驾驶员须持续监管路况并随时准备接管的辅助驾驶级别，

**「车企需限期完成合规对标」** 自 2027 年 1 月 1 日起，在中国市场搭载 L2 级组合驾驶辅助功能的车辆须符合强制性国标 GB 47955—2026，满足驾驶员状态监测、人机交互、数据记录要求，并通过施工区域识别与响应、环岛通行等国内典型场景的试验验证；整车企业及供应商需对照基础单车道、基础多车道、领航驾驶辅助三类功能分级完成产品设计与验证流程的对标。工信部数据显示，2026 年我国搭载组合驾驶辅助功能的乘用车新车渗透率已达 70%，其中领航辅助（NOA）车型超过 30%，标准实施后将覆盖绝大多数新上市的辅助驾驶车型。该标准已于 2026 年 6 月 27 日发布、距实施约半年，并与联合国 UN R171（DCAS）技术法规相衔接，相关企业需尽快核查在研及在售系统的合规差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/showGb?type=online&amp;hcno=A606486C4B8AFC2BE009FE3705E31B2E&amp;request_locale=zh">国家标准|GB 47955-2026</a></li>
<li><a href="https://www.catarc.org.cn/resources/file/2026/12/02/876818177192005.pdf">GB47955—2026 《智能网联汽车组合驾驶辅助系统安全要求》 应用指南</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>

</ul>
</details>

**标签**: `#ADAS`, `#autonomous-driving`, `#regulation`, `#automotive-industry`, `#safety-standards`

---

<a id="item-tech-news-11"></a>
### [开源 UEFI 工具解锁 RTX 40 系被软屏蔽的 CUDA 核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 通过在 UEFI 阶段修改临时寄存器，唤醒部分 RTX 40 系显卡中被软屏蔽的 CUDA 核心，全程无需刷写 VBIOS 或改动硬件，断电即恢复原厂状态。社区实测显示，RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升约 13%，逼近 RTX 4060；另有测试称 RTX 4080 解锁后可追平 4080 Super，RTX 4090 核心数增至 16896 个。这些数字均来自社区自测，尚未得到英伟达官方验证。该方法无法绕过物理熔断的芯片，显存规格保持不变，且需要调整安全启动（Secure Boot）设置，各型号收益差异较大，目前仍属实验性操作，仅适合愿意折腾的硬核玩家尝鲜。

telegram · zaihuapd · 12月31日 00:00

**「背景：核心屏蔽与“开核”往事」** GPU 厂商长期通过屏蔽部分流式多处理器（SM，即包含 CUDA 核心的计算单元）来在同一架构芯片上划分出不同档位的产品，RTX 40 系所采用的 Ada Lovelace 架构也不例外。屏蔽手段分为两类：物理熔丝在出厂时永久固化，软件无法绕过；另一类则是通过寄存器或固件设置实现的“软屏蔽”，不改动硬件本身。曾在早年硬件圈流行的“免费开核”利用的正是软屏蔽留下的空间，后来因厂商普遍改用熔丝等硬性手段而难得一见——这也是本次“重现江湖”说法的由来。

**「对玩家的影响与使用限制」** 对符合条件的 RTX 40 显卡用户而言，这意味着一次零硬件成本的免费性能提升：社区实测 RTX 4050 移动版解锁后核心数增加 20% 至 3072 个、跑分提升约 13%，性能直追而非完全等同 4060，RTX 4080 可达到接近 4080 Super 的水平，Tom&\#x27;s Hardware 等媒体也已跟进报道。想尝鲜的用户需要调整安全启动（Secure Boot）设置，并接受解锁的非永久性：修改发生在 UEFI 阶段的临时寄存器上，断电即恢复原厂状态，无法绕过物理熔断，显存规格也保持不变；高端型号的收益波动较大且幅度有限，因此更适合将其视为可随时回滚的实验性手段，而非稳定的永久升级。此外，GitHub 上已出现同类工具宣称把这一思路扩展到 RTX 20/30 系，并可直接搭配未经修改的官方驱动在 Windows、PyTorch、CUDA 及 WSL2 环境中使用，但其覆盖范围同样未经厂商验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techpowerup.com/356194/ada-lovelace-unlocked-modders-enable-disabled-cuda-cores-on-nvidia-geforce-rtx-40-series?cp=2">&quot;Ada Lovelace&quot; Unlocked: Modders Enable Disabled CUDA Cores ...</a></li>
<li><a href="https://github.com/BrightRaider/universal-gpu-unlock">GitHub - BrightRaider/universal- gpu -unlock: Universal UEFI pre-boot...</a></li>
<li><a href="https://www.youtube.com/watch?v=qo2iwnNlzB8">Free Tool Unlocks Disabled CUDA Cores on RTX 40 -Series GPUs</a></li>

</ul>
</details>

**标签**: `#gpu-hardware`, `#nvidia`, `#uefi-firmware`, `#open-source`, `#hardware-unlocking`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储 12 月纪要:官员预计继续加息,部分不排除单次加息 50 个基点](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储 12 月 8-9 日会议纪要显示,在通胀持续高于 2%目标的情况下,几乎所有官员判断基线情景下仍需进一步上调联邦基金利率,部分官员认为若通胀改善停滞,单次加息 50 个基点可能变得合适。会上委员会一致通过加息 25 个基点,将关键利率区间升至 4%-4.25%,点阵图预计 2027 年至少还有两次加息。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 凯文·沃什（Kevin Warsh）于 2026 年 5 月 22 日鲍威尔任期结束当天接任美联储主席。在他领导下，美联储 2026 年由维持利率不变转为重新加息：6 月还曾将基准利率保持在 3.5%至 3.75%区间，9 月 16 日上调 0.25 个百分点至 3.75%至 4%，12 月会议升至 4%至 4.25%是这一紧缩路径的延续。

**「影响」** 官员们将中性利率预估上调至 3.4%\(高于 9 月的 3.2%\),并认为需要更高的政策利率才能形成足够限制性的立场,这意味着依赖贷款的家庭和企业面临更长时间的高利率环境;市场普遍预计美联储将在 1 月 26-27 日会议上再加息 25 个基点。

<details><summary>参考链接</summary>
<ul>
<li>The Fed moved from holds to hikes in 2026 under Kevin Warsh</li>
<li>The Fed under Kevin Warsh raised rates twice in 2026 after cuts</li>
<li>Kevin Warsh: Fed Chair Since May 2026 and His Rate Moves</li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局出台外卖补贴规范十条，禁止平台强制商家骑手承担补贴成本](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家或外卖骑手承担补贴成本。平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则，且不得以长期、大额补贴排除或限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 2025 年中国外卖平台爆发大规模补贴竞争，美团、阿里、京东相继投入巨额补贴，进入“百亿对决”阶段；市场监管总局曾于当年 7 月约谈（监管部门约见企业负责人并提出整改要求）饿了么、美团、京东三家企业，要求遵守《电子商务法》《反不正当竞争法》等法规、理性参与竞争。此次出台《外卖平台补贴行为规范十条》，是该轮监管从约谈警示走向成文规则的延续。

**「影响」** 外卖商家和骑手将不再被强制承担补贴成本，补贴也不得导致商家以低于成本的价格销售商品；依赖大额补贴争夺市场的平台需相应调整补贴与竞争策略。

<details><summary>参考链接</summary>
<ul>
<li>饿了么美团京东被约谈，外卖大战到底咋开始的|美团_新浪财经_新浪网</li>
<li>市场监管总局约谈3家外卖平台企业，要求理性参与竞争|美团_新浪财经_新浪网</li>
<li><a href="https://www.cls.cn/detail/2577548">外 卖 补 贴 “ 十 条 ”落地 平 台 不得强制 商 家 骑 手 承担 补 贴 成本</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#food delivery platforms`, `#subsidy rules`, `#competition policy`, `#gig economy`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工信部和市场监管总局近期组织第三方机构专家，赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场督导账期管理，检查其货款支付方式和实际付款周期，督促企业按《保障中小企业款项支付条例》及时支付供应商账款。工信部表示，下一步将会同有关部门建立常态化监督检查机制，按&quot;企业报送、专班核查、专家评议、公开发布&quot;的思路，对汽车和动力电池企业的账款支付情况开展调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 此次督导针对的是 2025 年 6 月 1 日起施行的修订版《保障中小企业款项支付条例》，该条例要求大型企业自货物或服务交付之日起 60 日内向中小企业付款，且不得约定以收到第三方付款等不合理条件拖延或变相延长账期。

**「影响」** 整车及动力电池企业的付款安排将受到常态化核查和公开评估的约束，行业中小供应商的账款回款时效有望因此改善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>
<li><a href="https://www.gov.cn/zhengce/202503/content_7015644.htm">修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子...</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#auto industry`, `#supply chain payments`, `#EV and battery makers`, `#SME finance`

---