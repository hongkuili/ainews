---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 40 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [CVE-2026-86990:iOS 应用被拒后仍可访问摄像头,Apple 已修复](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌发布网络防御前沿模型 Gemini Titanium](#item-tech-news-2) ⭐️ 8.0/10
3. [美国四州总检察长起诉中美 AI 公司，请求叫停前沿模型训练](#item-tech-news-3) ⭐️ 8.0/10
4. [Oracle 修复潜伏 24 年的未认证远程代码执行漏洞 Oracle24Shell](#item-tech-news-4) ⭐️ 8.0/10
5. [吉林大学两团队独立测得 270K 以上超导转变，成果同期登《自然》](#item-tech-news-5) ⭐️ 8.0/10
6. [加拿大 C-22 法案被指允许秘密监控，Windscribe 宣布退出加拿大市场](#item-tech-news-6) ⭐️ 7.0/10
7. [“Own Your Phone”倡议主张用户购机后应保有手机软件控制权](#item-tech-news-7) ⭐️ 7.0/10
8. [Google 发布 Gemini Live 1 与 Duplex 1 实时语音模型](#item-tech-news-8) ⭐️ 7.0/10
9. [Allstate 披露持续遭 AI 工具攻击,承诺补偿受影响客户](#item-tech-news-9) ⭐️ 7.0/10
10. [影子图书馆 Anna’s Archive 宣布关停，馆藏数据幸存于社区备份](#item-tech-news-10) ⭐️ 7.0/10
11. [Redis 确认安全事件：26 个客户数据库约 8.4 MB 备份被窃取](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [银行股连跌 12 日创纪录，板块跌入熊市](#item-finance-news-1) ⭐️ 8.0/10
2. [司法部报告指控大型银行政治性&quot;断供&quot;特朗普账户，但称未违联邦法律](#item-finance-news-2) ⭐️ 7.0/10
3. [苹果与美光达成 85 亿美元协议，将在美国生产未来 5G 调制解调器内存](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [CVE-2026-86990:iOS 应用被拒后仍可访问摄像头,Apple 已修复](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一篇安全分析文章披露了编号为 CVE-2026-86990 的 iOS 漏洞:即使用户在权限弹窗中点击“不允许”,应用仍能访问设备摄像头。据讨论中引用的文章原文,Apple 已于 2026 年 10 月 26 日在 iOS 与 iPadOS 27.2、26.7.2 和 18.7.11、macOS 27.2 与 26.7.2 以及 visionOS 27.2 中修复该问题,仍在旧版本的用户应尽快升级系统。相关讨论还指出,用于提示摄像头使用状态的绿点指示并非由硬件强制执行,这一实现细节与漏洞本身同样受到关注。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景:iOS 摄像头权限的两道防线」** 在 iOS 的权限模型中,应用首次访问摄像头前必须通过系统弹窗征得用户同意,用户选择“不允许”后本应由操作系统拒绝访问;状态栏的绿点指示器则用于提示摄像头正在被使用,用户通常默认这两道防线均由系统强制执行,而非取决于应用自身。此次披露的 CVE-2026-86990 源于苹果多媒体框架 CoreMedia 中的架构缺陷,可使本地安装的应用绕过标准权限管控获取摄像头访问。苹果已于 2026 年 10 月 26 日的系统更新中修复该漏洞,当天这批覆盖 iOS、iPadOS、macOS、watchOS、tvOS、visionOS 和 Safari 的更新合计修复了至少 329 个独立安全漏洞。

**「影响与应对」** 在未修复的设备上，即使用户在权限弹窗中点了“不允许”，应用仍可能调用摄像头，这意味着在旧系统上“拒绝”权限不能作为可靠的隐私防线；受影响用户应尽快升级，讨论中引用的苹果公告称修复已于 2026 年 10 月 26 日随 iOS 与 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 以及 visionOS 27.2 发布，无法升级的老设备应谨慎安装来源不明的应用。缓解性事实是，外部 CVE 记录显示该漏洞严重程度为中等（CVSS 5.1），目前没有在野利用或公开利用代码的报告，未来 30 天内被利用的概率评估约为 0.21%，紧迫性相对有限。此外，评论区一位自称曾在苹果 FaceTime 团队工作的人指出相机指示绿点由应用层控制而非硬件强制，这意味着在旧系统上绿点不应被当作摄像头未启用的可靠信号。

**「社区讨论」** 一位自称曾在 Apple FaceTime 团队工作的评论者表示,显示绿点所需的权限由正在使用摄像头的应用自行掌控,拥有同级权限的进程即使不显示绿点也能访问摄像头;另一位评论者则引用 Apple 关于 Secure Exclaves 的博客,认为硬件级的指示器强制目前仅见于 iPhone 18 和 Duo 等较新设备——这些均为个人陈述,其中后者的设备范围未经独立证实。其他用户还报告了未授予定位权限的应用仍能推断所在国家、系统忽略“不允许”直接打开应用等情况,提示可能存在更广泛的权限问题,但均属未证实的个人经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/10/26/apple-addressed-at-least-329-unique-security-vulnerabilities-across-todays-system-updates/">Apple addressed 329 unique security vulnerabilities across... - 9to5Mac</a></li>
<li><a href="https://techbytes.app/posts/apple-addressed-at-least-329-unique-security-vulnerabilities-across-todays/">Apple addressed at least 329 unique security... | Tech Bytes</a></li>
<li><a href="https://valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://everycve.com/CVE-2026-86990">CVE - 2026 - 86990 : An access issue was addressed with improved...</a></li>

</ul>
</details>

**标签**: `#security`, `#ios`, `#privacy`, `#vulnerability`, `#camera-permissions`

---

<a id="item-tech-news-2"></a>
### [谷歌发布网络防御前沿模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

谷歌宣布推出专注网络防御的前沿模型 Gemini Titanium，称其在网络防御方面具备业界领先性能。该模型通过 Fairwind Program 新增的 Fairwind Beacon 层级，向通过额外审查的获批合作伙伴开放，目前已在谷歌部分内部团队部署，并与 Wiz、Mandiant 及谷歌安全运营团队开展测试。谷歌还宣称，早期测试中五组安全研究人员在 48 小时内借助该模型发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理；上述性能表现与测试结果均为谷歌自述，暂无独立验证。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「Fairwind Beacon 准入机制」** Fairwind Beacon 是 Google 既有网络防御合作计划 Fairwind Program 新增的访问层级，直接使用权限仅授予少数通过更严格审查的合作伙伴，外部报道称主要为关键基础设施与政府类机构，并需满足额外的安全控制要求。与可公开调用的通用模型不同，这类漏洞发现能力具有双刃属性——既能帮助防御者发现和修复漏洞，也可能被攻击者利用——因此 Google 未将该模型公开开放，而是通过申请与审查机制控制访问。

**「影响：仅向受审查伙伴开放」** 对大多数安全团队和开发者而言，Gemini Titanium 不是可直接使用的模型：谷歌仅通过 Fairwind Beacon 层级向经过额外审查的关键基础设施与政府合作伙伴开放，且攻击级漏洞发现能力配套人工补丁审批，而非开放访问。不在该名单内的中小团队短期内更可行的路径是关注 Wiz、Mandiant 等已参与测试的合作方是否将这项能力集成进其安全产品，或继续依赖可自由获取的通用模型开展安全审计；希望直接使用该模型的机构则需通过 Fairwind 计划申请并接受审查。

**「社区讨论」** 多位评论者质疑访问门槛设计：quibono 担忧此类安全模型普遍需要专门申请与审查、安全相关用途动辄被拦截（他提到 Z.ai 的 GLM 系列也开始如此），非企业开发者难以跟进，fabitosh 则认为门槛化方案主要面向大型机构，小型初创团队难以实际受益。r1ch 还质疑谷歌将逆向工程视为比渗透测试更危险的分级逻辑，认为对防御者而言快速解析恶意脚本与可执行文件正是关键能力，希望这只是营销页面的表述偏差。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber Defenders</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber Defenders</a></li>
<li><a href="https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz">Gemini Titanium : Frontier AI for Penetration Testing | Wiz Blog</a></li>

</ul>
</details>

**标签**: `#AI models`, `#cybersecurity`, `#Google Gemini`, `#model access and gating`, `#security industry`

---

<a id="item-tech-news-3"></a>
### [美国四州总检察长起诉中美 AI 公司，请求叫停前沿模型训练](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

据该报道（转引 CNBC）称，美国罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、谷歌母公司 Alphabet，以及中国的阿里巴巴、DeepSeek、月之暗面、智谱，指控这些公司竞相开发更先进模型却未妥善处理既有安全问题。四州请求法院强制设立独立安全监管、认定企业须为模型造成的损害担责，并保护举报人；同时申请初步禁令，要求在美国公司

telegram · zaihuapd · 12月16日 15:33

**「背景」** 在美国，州总检察长是各州的最高法律官员，历来有权代表州政府起诉涉嫌危害本州居民的企业。四州总检察长在起诉中针对的行业现状是：前沿 AI 公司的安全评估迄今主要依靠企业自行测试和自愿性的安全承诺，而非强制性的独立第三方监督。据《卫报》报道，四州并未寻求金钱赔偿，而是请求法院强制企业落实安全措施，因此本案属于以改变企业行为为目标的禁令式诉讼，而非损害赔偿纠纷。

**「对被告公司的影响」** 被列名的九家公司须在罗德岛联邦地区法院应诉；其中 OpenAI、Anthropic、谷歌、Meta 和 SpaceX 等美国被告还面临一项待裁决的初步禁令申请——若获法院批准，它们将被要求在证明系统足够安全之前暂停训练或发布前沿模型，并接受法院指定的安全监督员与强制性事故披露。中国被告（阿里巴巴、DeepSeek、月之暗面、智谱）同样被起诉并面临损害担责主张，但按诉状描述，暂停训练的禁令请求仅针对美国公司。原告以&quot;超危险活动&quot;（ultrahazardous activity）为由指控被告明知产品极端危险却未设置防护，若该归责理论被法院接受，可能为模型损害的责任认定确立先例；不过上述监督与禁令目前均属原告请求，尚未成为生效的法院命令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>
<li><a href="https://www.bbc.com/news/articles/c3pw4glkp202o">US states sue OpenAI , Anthropic and Google to stop &#x27;ultrahazardous...</a></li>
<li><a href="https://www.zerohedge.com/ai/states-sue-halt-frontier-ai-saying-unreleased-models-have-already-slipped-their-leashes">States Sue To Halt Frontier AI , Saying Unreleased Models Have...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt frontier AI</a></li>
<li><a href="https://www.nytimes.com/2026/12/16/technology/ai-lawsuit-states-new-mexico.html">States Sue A . I . Companies Over ‘Ultrahazardous Activity’</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#tech policy`

---

<a id="item-tech-news-4"></a>
### [Oracle 修复潜伏 24 年的未认证远程代码执行漏洞 Oracle24Shell](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新（CPU）中修复了 Oracle Database XML DB 组件的未认证远程代码执行漏洞 CVE-2026-127507（代号 Oracle24Shell），CVSS 评分为 9.8（满分 10），对运行 Oracle 数据库的企业管理员和安全团队构成紧迫的修补任务。据报告，该缺陷已存在约 24 年，源于解析 HTTP 认证头时整数下溢引发的越界写，攻击者无需账号即可经由网络执行系统命令，除常规 Web 接口外还可通过默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本为 19.3–19.32、21.3–21.24 及 23.4.0–23.26.3（含 Free 版），19c 需升级至 19.33 及以上、23ai 需升级至 23.26.4 及以上、21c 需安装 12 月补丁；已停止支持的旧版本（如 9.2、10.2）存在同源底层缺陷，但官方不再提供常规补丁。目前暂未发现明确的在野利用，不过已有技术分析与第三方利用代码流出，建议管理员尽快更新受支持版本，并为旧版本严格收紧 1521 端口的网络访问范围。

telegram · zaihuapd · 12月16日 16:25

**「背景」** XML DB 是 Oracle Database 内置的 XML 处理与 Web 服务组件，而监听 1521 端口的数据库监听器是 Oracle 数据库接受客户端连接的标准网络入口，漏洞正位于这条随数据库默认开启的访问路径上，这意味着正常联网运行的数据库无需额外配置即可能暴露攻击面。该缺陷能够潜伏约 24 年，与 Oracle Database 各版本底层代码同源的延续性有关：源内容附注指出，早已停止支持的 9.2、10.2 等老版本同样存在同源底层缺陷，只是不同版本的触发路径与完整利用链偏移存在差异，且官方已不再为这些版本提供常规补丁。Oracle 通过关键补丁更新（CPU）机制集中发布安全修复，据披露该漏洞的技术分析文章，CVE-2026-127507 的官方修复随 2026 年 12 月 15 日（UTC）发布的 12 月 CPU 公告一同推出。

**「实际影响与应对」** 对将 Oracle 数据库监听器暴露在不可信网络中的组织而言，风险最为直接：TCP 1521 是 Oracle TNS 监听器的默认端口，面向互联网开放的监听器本身即被视为关键暴露面，而该漏洞可经此入口无需凭据地在服务器上执行系统命令，且第三方利用代码已在流传。管理员应尽快将 19c 升级至 19.33、23ai 升级至 23.26.4、21c 安装 12 月补丁，并按安全建议将 1521 端口监听器的访问范围限制为可信客户端；仍在运行 9.2、10.2 等已停止支持版本的系统无补丁可用，只能升级到受支持版本或严格收紧网络访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre - Authentication RCE in Oracle...</a></li>
<li><a href="https://cidrcalculate.com/port/1521/">Port 1521 ( Oracle ) — Open Port Check and Listener Security</a></li>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24Shell Database Flaw Lets Attackers Run Server...</a></li>

</ul>
</details>

**标签**: `#security`, `#Oracle Database`, `#critical vulnerability`, `#remote code execution`, `#patch management`

---

<a id="item-tech-news-5"></a>
### [吉林大学两团队独立测得 270K 以上超导转变，成果同期登《自然》](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

据新华社报道，吉林大学物理学院刘广韬与黄晓丽两个团队分别独立观测到 270K（约 -3℃）及以上的超导转变，刷新此前纪录，两篇独立论文同期发表于《自然》。刘广韬团队基于马琰铭院士的设计思路与刘寒雨教授的理论预测，在高压下制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上的超导转变。黄晓丽团队证实立方结构 La-Sc-H 体系在高压下同样实现 270K 及以上超导转变，并通过氢氘同位素替换使转变温度降低约 72K，验证了氢原子振动在超导机制中的关键作用。需要保留的限制条件是：两个团队的转变目前均需在高压条件下测得，尚不涉及常压环境下的应用。

telegram · zaihuapd · 12月17日 00:46

**「高压富氢超导体的此前基准」** 富氢化合物被理论预测有望实现接近室温的超导，但这类超导电性迄今只在百万大气压量级的极端压力下出现，三元 La-Sc-H 体系中已报道的超导转变发生在 195–266 GPa 区间。在本项工作之前，该领域的最高基准是 LaH₁₀ 在高压下约 250 K 的超导转变温度，此番 270 K 及以上的结果正是在这一基准之上刷新纪录。这类化合物的超导被认为由氢原子振动（声子）介导，La、Sc 稳定的氢笼结构可提升费米面附近的态密度并增强电声耦合，因此氢-氘同位素替换成为检验该机制的关键实验手段。

**「对研究界的影响」** 对从事高压物理与富氢超导研究的团队而言，LaSc₂H₂₄ 及立方 La-Sc-H 体系提供了可在十余组样品中重复观测的新候选材料，氢氘同位素替换（转变温度下降约 72K）也可作为机制验证手段被后续研究直接借鉴。需要注意的限制是：转变仅在高压条件下出现，短期内不会转化为常压下的器件或工程应用；这一结果能否被其他实验室独立复现，是后续需要关注的关键检验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2510.01273">[2510.01273] Room-Temperature Superconductivity at 298 K in...</a></li>
<li><a href="https://www.researchsquare.com/article/rs-7755852/v1">Room-Temperature Superconductivity at 298 K in... | Research Square</a></li>
<li><a href="https://www.alphaxiv.org/abs/2510.01273">Room-Temperature Superconductivity at 298 K in Ternary... | alphaXiv</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials-science`, `#condensed-matter-physics`, `#high-pressure-physics`, `#research`

---

<a id="item-tech-news-6"></a>
### [加拿大 C-22 法案被指允许秘密监控，Windscribe 宣布退出加拿大市场](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

据 Hacker News 的一则帖子及其链接的加拿大公民自由协会（CCLA）警报，加拿大刚刚通过了 C-22 法案：政府可在无需司法授权且不公开的情况下，要求即时通讯应用、智能家居设备、笔记本电脑或手机等数字服务在产品中内置监控能力，相关企业或被强制记录用户位置、交互对象与所用应用并保存最长 6 个月。作为回应，加拿大 VPN 服务商 Windscribe 已在官方博客宣布不遵守该法案并退出加拿大市场。该帖还称，该法案在议会遭到所有反对党反对。上述条款细节目前主要来自 CCLA 的表述与该帖转述，尚无法独立核实。

hackernews · slopinthebag · 12月16日 23:44

**「立法背景：从 C-2 到 C-22」** 这项立法并非凭空出现。2025 年 6 月，加拿大曾以边境措施法案的形式推出 C-2 法案，却在条文末尾附带了一套大规模的合法访问（lawful access）制度。C-22 作为“合法访问法案”于 2026 年 3 月 12 日提交议会；今年 5 月下旬，政府方面还曾声称 C-22“不会为执法部门和加拿大安全情报局（CSIS）创造新的权力，例如监控权”，但有事实核查者指出，该法案实际上“为部长指定的检查员创设了新的无证进入、搜索和数据扣押权力”。

**「服务商撤出加拿大与合规两难」** 对加拿大用户和数字服务运营方而言，最直接的后果是服务商撤出：VPN 提供商 Windscribe 已宣布不遵守该法案并将总部迁出加拿大，而按 HyperSinc 的分析，坚持无日志政策的加拿大 VPN 提供商无法在继续保留加拿大境内服务器的同时拒绝记录，Signal 也表示宁可退出加拿大也不削弱其加密协议（tool-3-1、tool-3-2）。对消息应用、智能设备等服务的运营方来说，若如加拿大公民自由协会所述，该法案允许政府在无需司法授权、且可保密实施的情况下强制植入监控能力——记录用户位置、联系人及所用应用并留存最多六个月——运营方将面临“合规或退出加拿大市场”的抉择（tool-3-3）。在加拿大使用 VPN 或加密通信的用户可能需要重新评估所用服务商及其数据托管地点，因为本地运营的隐私服务选项预计会收缩（tool-3-1、tool-3-2）。

**「社区讨论」** 评论中较有分量的论点围绕强制接入的安全风险：有评论者引用 Salt Typhoon 经由 CALEA 法规要求运营商搭建的窃听系统入侵 AT&amp;T 和 Verizon 的案例，认为该法案强制企业内置监控能力同样会构成攻击面；另有评论者预期其最受争议的条款将依据《加拿大权利与自由宪章》第八条（免受不合理搜查或扣押）受到司法挑战。自称来自 Windscribe 的用户 Yegor 则在评论中表示，C-22 于今年 3 月提交后在媒体与公众几乎无关注的情况下走完众议院和参议院程序，并呼吁民众更早追踪政府立法动向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.michaelgeist.ca/2026/05/the-lawful-access-two-headed-surveillance-monster-how-bill-c-22-went-off-the-rails/">The Lawful Access Two-Headed Surveillance Monster: How Bill ...</a></li>
<li><a href="https://thedailybell.com/all-articles/editorials/canadas-bill-c22-the-backdoor-always-opens-both-ways/">Canada ’s Bill - C 22 : The Backdoor Always Opens Both... | The Daily Bell</a></li>
<li><a href="https://www.iphoneincanada.ca/2026/05/26/ottawa-says-bill-c-22-wont-spy-on-you-through-your-car-smart-tv-or-home-camera/">Ottawa Says Bill C - 22 Won’t Spy on You Through... | iPhone in Canada</a></li>
<li><a href="https://hypersinc.com/article/canadas-tech-exodus-vpn-giants-join-signal-in-threatening-to-leave-1779447689375">Canada &#x27;s Tech Exodus: VPN Giants Join Signal in... — HyperSinc</a></li>
<li><a href="https://www.techradar.com/vpn/vpn-privacy-security/meta-warns-it-may-pull-encrypted-services-from-canada-over-controversial-bill-c-22">Meta warns it may pull encrypted services from Canada ... | TechRadar</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Canada just passed privacy destroying Bill C - 22 , and... | Hacker News</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#canada`, `#legislation`, `#security`

---

<a id="item-tech-news-7"></a>
### [“Own Your Phone”倡议主张用户购机后应保有手机软件控制权](https://www.ownyourphone.org/) ⭐️ 7.0/10

倡导项目“Own Your Phone”（ownyourphone.org）登上 Hacker News 并引发大规模讨论，其核心主张是：用户在购机之后应继续保有对手机软件的控制权，且不因行使这一控制权而遭到应用与服务供应商的歧视。讨论参与者将倡议的理念归纳为两条原则：“权力对称”——售后阶段终端用户对代码执行的控制权不得少于制造商；“非歧视”——应用与服务不得因用户行使该权力而区别对待。需要指出，这是一份原则宣言而非已落地的技术产品或标准，公开材料对具体条款和实施方式着墨有限。该帖获得 752 分和 237 条评论，显示话题在工程师群体中引发了活跃争论。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**「背景」** 智能手机的

**「影响」** 对运行或考虑使用 LineageOS、GrapheneOS 等第三方安卓系统的用户来说，倡议提出的“权力对称”与“非歧视”原则针对的正是其现实痛点，但在原则落地之前，兼容性风险仍需自行规避：车钥匙、网约车（如 Uber）、停车等日常必备应用目前没有动力适配第三方系统，切换系统前应先核实必需应用能否正常工作。讨论中提出的融资购机问题——许多用户经运营商分期购机、尚未付清全款——也被认为削弱了“拥有手机”这一前提的普遍适用性。另据一则第三方报道，该组织已发布欧洲公民倡议草案，主张手机所有者有权更改所购手机的软件。

**「社区讨论」** 支持者认为“权力对称”与“非歧视”切中平台锁定问题的要害，有人还展望在手机本地运行机器学习模型实现“语义广告拦截”等用途；最具实质性的反驳来自一位评论者，其指出多数手机经运营商分期付款、购买者并未完全拥有硬件，且车钥匙、网约车、停车等日常必需应用缺乏为 LineageOS、GrapheneOS 等第三方系统做适配的动力。另有评论者从 LLM 降低开发门槛的角度支持该倡议，担心平台限制会扼杀个人创新，并有人注意到该网站自托管了公开的访问统计面板。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/ayMCKXKCslyphrt8">Own Your Phone опубликовала черновик европейской... | Дзен</a></li>

</ul>
</details>

**标签**: `#digital ownership`, `#smartphones`, `#platform lock-in`, `#android`, `#digital rights`

---

<a id="item-tech-news-8"></a>
### [Google 发布 Gemini Live 1 与 Duplex 1 实时语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 发布了两款面向开发者的实时语音模型 Gemini Live 1 和 Gemini Live Duplex 1,均可直接在 Google AI Studio 中试用。其中 Gemini Live 1\(模型 ID:gemini-live-1\)定位生产环境,供开发者在 Google AI Studio 和 Gemini API 中全球范围升级语音代理;Gemini Live Duplex 1\(模型 ID:gemini-live-duplex-1\)支持全双工实时对话与屏幕共享,可通过 Live Interactions API 经 WebRTC 和 WebSocket 接入,并配备异步工具调用和 Google Search grounding\(搜索结果增强\)能力。官方同步公布了开发者文档、完整模型对比指南和定价。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景：什么是全双工语音模型」** 全双工（duplex）指模型可以同时看、听和说，在用户尚未讲完时实时插话并作出反应，这有别于用户说完、助手再答的轮流式语音交互。据 Google 介绍，Gemini Live Duplex 1 是该公司首个全双工视听模型，主要针对英语优化，同时提供 2000 多种语音。根据其模型卡，该模型主要基于 Gemini 3 Pro 构建，并具备来自 Gemini 4 Hydrogen 的扩展能力，支持连续流式音频和视频输入，上下文窗口最高 64K token。

**「对开发者的影响」** 构建语音或实时 AI 应用的开发者现在可以通过 Live Interactions API 经 WebRTC 或 WebSocket 接入 gemini-live-duplex-1,利用双工对话、屏幕共享、异步工具调用和 Google Search grounding 开发实时语音产品;运营生产语音代理的团队则可在 Google AI Studio 和 Gemini API 中将现有服务升级到 gemini-live-1。计划迁移或接入的团队应先查阅官方开发者文档、模型对比指南和定价,以评估成本与接口兼容性。

**「社区讨论」** 在 Hacker News 的试用反馈中,用户 rahimnathwani 报告用 gemini-live-duplex-1 通话几分钟后出现音频滞后:屏幕上的文字转录始终实时更新,但语音比转录落后数句,他希望这只是 AI Studio 的界面问题而非模型缺陷。其他用户的初步印象则较为正面,用户 aiiotnoodle 试用 gemini-live-1 后称&quot;看起来不错&quot;。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>

</ul>
</details>

**标签**: `#google`, `#gemini`, `#voice-agents`, `#real-time-ai`, `#developer-apis`

---

<a id="item-tech-news-9"></a>
### [Allstate 披露持续遭 AI 工具攻击,承诺补偿受影响客户](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

美国保险公司 Allstate 在其服务状态页面披露,公司正遭受借助 AI 工具发起的近乎持续的网络攻击,并承诺补偿受影响客户。据评论者转引的声明原文,Allstate 表示已退还逾期费用、恢复已过期的保单,使客户免于经济损失或失去保障,即使部分损失与运营中断无关;对因攻击受到进一步影响的客户,公司将对相关损失进行赔付。目前关于攻击手法、规模和持续时间的公开技术细节有限,相关说法均出自 Allstate 自己的声明,尚无独立验证。该披露在 Hacker News 上引发 434 点、335 条评论的大规模讨论,焦点集中在 AI 驱动的攻击对 Web 基础设施与开放互联网的影响。

hackernews · deroe · 12月16日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**「披露背景」** Allstate 是美国主要保险公司之一，此次披露并未采用安全公告或新闻稿的形式，而是发布在其面向客户的服务更新页面上。目前关于攻击的公开信息几乎完全基于该公司自己的声明：攻击向量、所用 AI 工具、攻击者身份等关键细节均未公布，也尚无独立来源予以证实。理解这则新闻的前提概念是，暴露在公网上的服务长期持续遭受自动化爬虫与僵尸网络的攻击是行业常态，Allstate 声明的不同之处在于将近乎不间断的攻击归因于 AI 工具驱动的能力，而这一归因本身同样有待独立核实。

**「客户可申请赔付，企业可评估机器人防御」** 对客户而言，这一事件的实际后果是可以主动申请补救：Allstate 在服务更新声明中表示，公司已撤销滞纳金、恢复了过期保单（甚至包括与此次运营中断无关的保单过期），并承诺对因攻击受到进一步影响的客户赔偿损失，受影响的投保人可据此向 Allstate 主张补偿。对运营面向公众网站的企业而言，可操作的事项是借此检视自身的机器人防御方案：Cloudflare Bot Management、DataDome 以及 Kasada 的 BotID 等商业服务均宣称通过机器学习与行为分析自动识别并拦截恶意机器人流量，并能实时适应新的机器人行为，可作为评估时的对照选项。

**「社区讨论」** 讨论呈现明显分歧:一位自称同时服务小型零售商与大型企业的评论者称这类攻击“几乎所有公司都在经历”,并声称机器人已在许多情况下绕过 Cloudflare 的企业级边缘防火墙\(该说法未经证实\),预测各公司将在 2027 年转向运行时的动态 AI 防御;另有评论者转引 Allstate 的补偿承诺,猜测是否会像航空业那样出现针对服务中断的强制赔偿监管。持怀疑态度的评论者则反驳称,拥有公网 IP 的服务器几十年来一直遭受近乎持续的机器人攻击,这条新闻受到关注只是因为如今贴上了 AI 标签。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vercel.com/docs/botid">BotID</a></li>
<li><a href="https://www.cloudflare.com/products/bot-mitigation/">Cloudflare Bot Management - Stop Bad Bots</a></li>
<li><a href="https://datadome.co/">DataDome | Bot Management &amp; Agent Trust Platform</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#cybersecurity`, `#bot-attacks`, `#web-infrastructure`, `#incident-response`

---

<a id="item-tech-news-10"></a>
### [影子图书馆 Anna’s Archive 宣布关停，馆藏数据幸存于社区备份](https://annas-archive.gl/) ⭐️ 7.0/10

2026 年 12 月 16 日，知名影子图书馆 Anna’s Archive（安娜的档案）发布告别公告，称疑似因执法行动，运营团队已失去对服务器的访问权限，项目或将永久终止；该平台此前已因版权问题面临多起诉讼。公告称大部分馆藏数据已完成备份，但原平台能否恢复运营仍不可知，此次究竟是整体关停还是域名查封之类的处置，目前尚不完全明确。该站点聚合了 Sci-Hub、Libgen、Z-Library 等来源的资源，长期被研究人员和普通读者用作获取论文与书籍的渠道；在 Hacker News 上，题为“The end of Anna&\#x27;s Archive”的讨论已获得 2472 分和 599 条评论。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景」** Anna&\#x27;s Archive（安娜的档案）是 2022 年由化名「Anna」的运营者推出的影子图书馆搜索引擎，它索引 Sci-Hub、Library Genesis 和 Z-Library 等多个影子图书馆的馆藏记录，并引导用户跳转至第三方来源获取文献。由于聚合了大量处于版权灰色地带的学术与图书资源，该平台长期面临版权诉讼压力，据外部报道其在关停前已持续应对诉讼约一年，此次疑似执法行动正是这一法律风险的延续。

**「影响与应对」** Anna&\#x27;s Archive 关停后，依赖其统一检索入口的研究者和普通读者需要转向替代渠道，而馆藏数据能否长期留存取决于志愿者的分布式做种。讨论中有用户展示其花费约 1.1 万欧元购置搭载 18 块 22TB 硬盘的服务器，为 Sci-Hub、Z-Library 和 Libgen 的数据集做种（每月电费约 100 欧元），但另有用户指出其种子分类过粗、难以按内容挑选，导致自己不愿参与做种，这意味着部分类别的做种覆盖可能存在缺口。现阶段可用的替代包括 Z-Library 与 Libgen（有用户称两者已覆盖其所需的大部分内容），以及据 Anna&\#x27;s Archive 2025 年博客所述已镜像其大部分馆藏并复用其代码分支的 WeLib；也可借助实时监测 Anna&\#x27;s Archive、Z-Library、Library Genesis 和 Sci-Hub 等镜像状态与在线时间的索引站点查找仍可用的入口。

**「社区讨论」** 一位用户报告，他在一年前读到 Anna’s Archive 博客后，花约 1.1 万欧元购置一台配 18 块 22TB 硬盘的二手 Dell R740xd2 服务器，下载并做种了 Sci-Hub、Z-Library、Libgen 杂志等馆藏（每月电费约 100 欧元），如今庆幸数据副本仍在且有人继续做种；另一位用户则表示，种子分类过粗（混入旧成人杂志等材料）曾让他放弃参与做种。关于替代渠道，有用户推荐 open-slum.org，并认为 Z-Library 与 Libgen 已覆盖 Anna’s Archive 的大部分内容（至少就其个人需求而言）；另有用户引述 Anna’s Archive 2025 年的博客称，WeLib（welib.gl）已镜像其大部分馆藏并使用其代码的一个分支。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=GO21TahCwQE">Anna &#x27; s Archive Is Gone: Who Shut Down the Site No One... - YouTube</a></li>
<li><a href="https://annas-archive.info/?library=annas_archive">Anna &#x27; s Archive Mirror Index - Find working mirrors for shadow libraries</a></li>

</ul>
</details>

**标签**: `#shadow-libraries`, `#open-access`, `#digital-preservation`, `#torrents`, `#copyright`

---

<a id="item-tech-news-11"></a>
### [Redis 确认安全事件：26 个客户数据库约 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

数据库公司 Redis 于 2026 年 12 月 16 日在官方博客确认发生安全事件：约 8.4 MB、覆盖 26 个客户数据库的备份被窃取，披露文章的链接指向 Redis 的开发系统。上述数字来自 Redis 自身的披露，属厂商自述，目前没有经独立核实的攻击途径、入侵时间线或备份内容说明。受影响客户是否已被单独通知、备份中是否包含凭据等敏感信息也尚未说明，实际风险范围有待 Redis 的后续披露。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** 据安全媒体 The Hacker News 报道，这次入侵的切入点是两名 Redis 工程师的 GitHub 账户被劫持，攻击者随后利用一枚遭泄露的访问密钥读取了通过第三方服务购买的入门级 Redis 数据库的备份。Redis 在 2026 年 12 月 16 日发布的官方公告中确认了此次攻击，并表示暴露仅限于 26 个数据库、未波及其他服务层级。

**「影响」** 被窃取的是客户数据库的备份文件,因此对涉事客户而言,风险并不取决于数据量:备份中若保存了连接字符串、API 密钥或其他敏感配置,都应视为可能已经泄露。使用 Redis 托管云服务\(如 Redis Cloud\)的团队应根据 Redis 的官方公告确认自己的数据库是否在受影响的 26 个之列,并优先轮换任何可能出现在这些备份中的凭据。泄露总量约 8.4 MB 表明事件范围有限,但在备份的具体内容公开之前,不宜据此排除凭据暴露的可能。

**「社区讨论」** 在获 281 分、77 条评论的 Hacker News 讨论中，用户 koolba 建议为访问密钥增加按“数据量”限制的权限维度——类似现有的读写分离与短时效令牌——理由是许多访问场景本就大致知道要读取多少数据，临时令牌不应默认能下载全部历史数据；Lucasoato 则称赞 Redis 此番披露的清晰与透明，并称 HashiCorp（或 IBM）应当以此为参照。另有评论提出“为何不自行托管 Redis”的疑问，反映出部分用户对托管服务信任边界的顾虑；以上均为评论者个人观点，事件事实仍以 Redis 官方披露为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident : Redis development systems | Redis</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://cloud.redis.io/">Redis Cloud Console</a></li>

</ul>
</details>

**标签**: `#security`, `#redis`, `#data-breach`, `#incident-response`, `#cloud-infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [银行股连跌 12 日创纪录，板块跌入熊市](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 8.0/10

美国银行股周二录得创纪录的连续第 12 个交易日下跌，SPDR 标普银行 ETF（KBE）12 天内累计下跌 13%，从近期高点回落超过 20%、正式跌入熊市，为 2025 年 4 月以来最差的一轮 12 天表现。市场担忧集中在两点：2 年期与 10 年期国债收益率利差周三仅剩约 0.20 个百分点、曲线趋平并面临倒挂风险（叠加美联储预测 2027 年至少再加息两次），以及日益上升的网络安全风险正在推高银行成本。

rss · CNBC Finance · 12月16日 22:44

**「背景」** 银行的主要利润来自“借短贷长”的利差——以成本较低的短期存款支撑收益率更高的长期贷款，因此当 2 年期与 10 年期美国国债收益率之差收窄甚至倒挂（即短期利率反超长期利率）时，这一盈利模式会直接承压\[tool-2-1\]。上一次银行板块出现类似速度的抛售是在 2023 年 3 月硅谷银行倒闭引发的区域性银行危机期间，当时多家区域性银行遭遇存款外流，引发对其资金稳定性的质疑\[tool-1-1\]\[tool-1-2\]。

**「影响」** 网络安全威胁已在兑现:2026 年末,第三方供应商攻击波及摩根大通、Visa 和万事达,Chase、美国银行与富国银行同期出现登录故障,超过四成受访央行报告攻击上升——这意味着银行\(尤其是小型银行\)即便未被直接攻击也须增加安全投入、推高成本,而依赖线上支付的个人和企业则面临支付中断与数据泄露风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2023/03/10/silicon-valley-bank-collapse-how-it-happened.html">Silicon Valley Bank collapse : How it happened</a></li>
<li><a href="https://hotair.com/tree-hugging-sister/2023/05/04/ignore-that-smoke-coming-from-the-flaming-ruins-of-west-coast-banks-n548436">Ignore that smoke coming from the flaming ruins of West Coast banks</a></li>
<li><a href="https://modigin.com/yield-curve-monthly">10 Y- 2 Y Treasury Spread (Monthly) - Recession Signal &amp; Curve</a></li>
<li><a href="https://fortune.com/2026/12/05/central-banks-cyberattacks-payments-paychecks/">Central banks call a 24-hour payments outage a &#x27;critical or... | Fortune</a></li>
<li><a href="https://magamediahub.com/bank-outage-wave/">Wave of Multi- Bank Outages &amp; Payment Vendor Cyberattacks ...</a></li>

</ul>
</details>

**标签**: `#bank stocks`, `#bear market`, `#yield curve`, `#Federal Reserve`, `#cybersecurity risk`

---

<a id="item-finance-news-2"></a>
### [司法部报告指控大型银行政治性&quot;断供&quot;特朗普账户，但称未违联邦法律](https://www.cnbc.com/2026/12/16/jeanine-pirro-jpmorgan-chase-capital-one-debanking-trump.html) ⭐️ 7.0/10

美国哥伦比亚特区联邦检察官皮罗（Jeanine Pirro）周三在一份 38 页司法部报告中指控摩根大通、第一资本、美国银行、富国银行和道明银行等五家大型银行出于政治或宗教原因切断客户银行服务，其中包括特朗普及其企业 2021 年 1 月离职后被摩根大通和第一资本终止的账户，但她同时承认这些行为未违反任何联邦法律。报告已提交众议院金融服务委员会，是否就此设立新的客户保护措施将由国会决定。

rss · CNBC Finance · 12月16日 23:48

**「背景」** 本次调查源于特朗普 2025 年 8 月签署的“保障所有美国人公平银行服务”行政令，该行政令要求监管机构调查并处理可能违法的“去银行化”行为，即银行基于政治或宗教立场切断客户服务。此前，美国银行业监管机构货币监理署（OCC）已于 2025 年 12 月认定，九家最大的银行在对客户的处理上存在“不当区别对待”。

**「影响」** 由于司法部认定银行未违反现行联邦法律，摩根大通、第一资本等五家被点名银行目前不会面临执法或处罚，但报告已移交对银行体系拥有立法管辖权的众议院金融服务委员会，国会将决定是否为因政治或宗教立场被终止服务的客户设立新的法律保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/political/watch-pirro-says-five-big-banks-debanked-americans-over-their-beliefs-and-it-was">Watch: Pirro Says Five Big Banks Debanked Americans... | ZeroHedge</a></li>
<li><a href="https://financialservices.house.gov/">U.S. House Committee on Financial Services</a></li>

</ul>
</details>

**标签**: `#debanking`, `#JPMorgan Chase`, `#Capital One`, `#Department of Justice`, `#banking regulation`

---

<a id="item-finance-news-3"></a>
### [苹果与美光达成 85 亿美元协议，将在美国生产未来 5G 调制解调器内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

苹果与美光宣布达成一项 85 亿美元协议，美光将从 2028 年起在其弗吉尼亚州马纳萨斯工厂，为苹果未来的自研 5G 调制解调器生产 LPDDR5X 低功耗内存。生产预计持续至下个十年。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 美光本就是苹果的内存芯片供应商，两家公司称此次协议是对既有合作关系的扩展。LPDDR5X 是智能手机常用的低功耗内存，生产所用的 1-alpha 工艺属于成熟制程，而非最先进的芯片制造技术。

**「影响」** 美光将至少追加 10 亿美元扩建该厂，使弗吉尼亚州投资总额超过 35 亿美元，项目预计支持逾 3100 个岗位，并使该厂成为美国首家以 1-alpha 先进制程生产 LPDDR5X 内存的设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-16/apple-and-micron-enter-8-5-billion-partnership-for-memory">Apple (AAPL), Micron (MU) Announce $ 8 . 5 Billion Deal ... - Bloomberg</a></li>
<li><a href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal">Apple to use U.S.-made memory from Micron inside its modems .</a></li>

</ul>
</details>

**标签**: `#Apple`, `#Micron`, `#semiconductors`, `#US manufacturing`, `#supply chain`

---