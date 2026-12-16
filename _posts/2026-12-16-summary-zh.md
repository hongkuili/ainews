---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [comma.ai 发布 OpenPilot 1.0:由约 1000 万分钟人类驾驶数据端到端训练](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌发布决策模型 Gemini Decision 2：指数得分升至 79，实测慢于竞品 Jev](#item-tech-news-2) ⭐️ 8.0/10
3. [分析:AI 攻击工具加速清算技术债务,防御仍以人工为主](#item-tech-news-3) ⭐️ 8.0/10
4. [研究者公开 iOS 零日漏洞，称苹果未回应报告](#item-tech-news-4) ⭐️ 8.0/10
5. [Go 项目要求贡献者完全理解 LLM 辅助代码后再送审](#item-tech-news-5) ⭐️ 8.0/10
6. [LG 电视固件被曝检测 RTINGS 测试画面以影响评测结果](#item-tech-news-6) ⭐️ 7.0/10
7. [公开信呼吁美国国会保护开源与开放权重 AI 模型](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 与 OpenAI 的 Go SDK 使二进制体积增加约 75 MB](#item-tech-news-8) ⭐️ 7.0/10
9. [新插件借助 Fly.io Sprites 2.0 为 Datasette Agent 提供沙箱代码执行](#item-tech-news-9) ⭐️ 7.0/10
10. [百度文心智能体平台宣布 12 月 31 日停止运营](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [英伟达股价 49 个交易日腰斩 市值蒸发约 2.9 万亿美元](#item-finance-news-1) ⭐️ 9.0/10
2. [纽约联储主席威廉姆斯:预计明年进一步加息,AI 涨价压力持续](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [comma.ai 发布 OpenPilot 1.0:由约 1000 万分钟人类驾驶数据端到端训练](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

12 月 15 日,comma.ai 在其官方博客发布了开源驾驶辅助系统 OpenPilot 的 1.0 版本。官方介绍称,该版本从约 1000 万分钟\(约合 19 年连续驾驶时长\)的人类驾驶数据中端到端学习而来,项目方将其视为该系统的重要里程碑。该发布在 Hacker News 上引发大量讨论\(870 分、311 条评论\),焦点集中在实际使用体验、安全记录以及训练数据规模是否足以覆盖边缘场景。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** openpilot 是 comma.ai 发起已有十年的开源驾驶辅助项目，源码托管在 GitHub，用户需在受支持的车型上加装 comma 硬件来使用，系统要求驾驶员保持注意力。comma.ai 在 1.0 的发布说明中将其定位为一个十年项目的集大成之作，即实现“把完整的端到端驾驶带入 openpilot”的目标：驾驶控制不再由人工设计的模块拼合而成，而是由神经网络直接从人类驾驶数据（官方称约 1000 万分钟）中学习得到。

**「发布正值联邦安全调查期间」** OpenPilot 1.0 发布之际，美国国家公路交通安全管理局（NHTSA）正在对 comma.ai 及 openpilot 进行联邦安全调查：该调查于 2026 年 9 月立案，涉及五起撞入静止或车道内慢速车辆的撞车事故，共造成 3 人死亡、11 人受伤。对现有车主和潜在购买者而言，这类场景的安全性尚无监管结论，在使用该系统时应保持人工监督，并跟踪调查进展与最终结果后再评估对系统的依赖程度。

**「社区讨论」** 用户反馈以正面体验为主但存在分歧:有用户称 OpenPilot 是按成本衡量最划算的驾驶辅助升级,一位已在三代硬件上使用了六年的用户也表示它省去了数百小时的枯燥驾驶,而另一位评论者则认为约 1000 万分钟的训练数据难以覆盖真实道路的边缘场景,需要指数级扩充。安全记录是争论焦点:一位评论者引用美国国家公路交通安全管理局\(NHTSA\)编号 PE26007 的调查文件,称该系统已涉及至少两起事故和三起死亡——这一说法出自评论者转述,本摘要无法独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1 . 0 : Release Notes - comma . ai blog</a></li>
<li><a href="https://github.com/commaai/openpilot">GitHub - commaai/ openpilot : openpilot is an operating system for...</a></li>
<li>NHTSA investigates comma.ai&#x27;s openpilot over 5 crashes that killed 3 | Electrek</li>
<li>NHTSA Opens Probe Into comma.ai openpilot Crashes - Self Drive News</li>
<li>Aftermarket driver assist under federal probe following fatal crashes - Ars Technica</li>

</ul>
</details>

**标签**: `#autonomous-driving`, `#open-source`, `#comma.ai`, `#machine-learning`, `#ADAS`

---

<a id="item-tech-news-2"></a>
### [谷歌发布决策模型 Gemini Decision 2：指数得分升至 79，实测慢于竞品 Jev](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 8.0/10

谷歌发布决策模型 Gemini Decision 2，面向多模态与长文本的批量判断任务：官方称其在 Artificial Analysis 决策指数上的得分从上一代的 66 分升至 79 分，API 端到端延迟降至 120–170 毫秒；单次请求可对同一份材料评估数百个问题，共享输入只计费一次，定价维持每百万输入 Token 0.10 美元、输出免费。谷歌同日还发布了音乐模型 Lyria 4，先按时间轴规划各段速度、配器与歌词，再生成 45 秒至 5 分钟、48 kHz 采样率的歌曲，并支持用对话指令改写一段歌词或替换单件乐器。不过 Hacker News 用户的实测显示，Gemini Decision 2 相比竞品决策模型 Jev 仅略更准确，但速度慢 3.3 倍、成本高约 60%。

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**「决策模型与 Jev 竞品背景」** 决策模型是一类被训练为直接输出校准判断而非生成文本的模型，谷歌新发布的 Gemini Decision 2 与 TypeSafe 的 System One 模型 Jev 同属这一类别。在本次发布之前，Modaic 于 2026 年 11 月发布分析称，基于延迟、分词器和自述测试，Jev 很可能是阿里巴巴 Qwen3.5-35B-A3B 的微调版本，但 TypeSafe 否认 Jev 是大语言模型。这一竞品及其架构争议，正是评论者在 Gemini Decision 2 发布后立即将其与 Jev 在准确率、速度和成本上直接对比的背景。

**「实际影响」** 对需要批量评估长文本或多模态任务的开发者，Gemini Decision 2 以 79 分并列 Artificial Analysis 决策指数榜首（第三方记录显示上一代为 66 分、每任务中位延迟 211 毫秒），API 端到端延迟降至 120–170 毫秒，官方称其在多步推理、256K 长文本评估、量规评分、多语言理解和原生多模态任务上提升最大；叠加每百万输入 Token 0.10 美元、输出免费且共享输入只计费一次的定价，值得将批量分类、评分类工作负载迁移过来测试。但社区实测提示切换前应先在自己的任务上做成本与延迟基准：有用户对比发现其准确率仅略高于竞品 Jev，而速度慢 3.3 倍、成本高 60%；另一位用户在硬币图像分类任务上测得约 93% 的准确率，但成本约为 gemini-2.5-flash-lite 的 2 倍。

**「社区讨论」** 实测方面，dgacmu 报告 Gemini Decision 2 在其硬币图像识别数据集上的年份与类型判断准确率约 93%（他自述把 130 个候选年份列表交给模型指派，可能并非标准用法），但成本约为 gemini-2.5-flash-lite 的两倍；spudlyo 则围绕拉丁语格位分类（如区分工具、方式、时间等不同类型的夺格）维护自有基准进行测试。观点方面，Alexander9 认为决策模型需要匹配“决策模型形态的问题”，并援引一篇第三方博客怀疑竞品 Jev 实为基于 Qwen 3.5 的换壳模型、过度针对基准调优而分布外表现不佳，ttul 则把谷歌的优势归因于自 1998 年以来积累的海量交互数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://modaic.dev/blog/latency-doesnt-lie">Latency doesn&#x27;t lie: Jev is (probably) Qwen3.5-35B-A3B! | Modaic</a></li>
<li><a href="https://rdltr.app/@eddie/76023-latency-doesn-t-lie-jev-is-probably-qwen3-5-35b-a3b-modaic">Latency doesn&#x27;t lie: Jev is (probably) Qwen3.5-35B-A3B!</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2: A frontier decision model - The Keyword</a></li>
<li><a href="https://vercel.com/i/what-is-gemini-decision-2">What is Gemini Decision 2? - Vercel</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#AI model release`, `#LLM benchmarks`, `#decision models`, `#machine learning`

---

<a id="item-tech-news-3"></a>
### [分析:AI 攻击工具加速清算技术债务,防御仍以人工为主](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 8.0/10

安全新闻网站 Krebs on Security 于 2026 年 12 月 16 日发表分析文章,称自动化 AI 攻击工具能够根据上一次利用尝试的反馈自适应地寻找下一个漏洞,正在让组织长期积累的技术债务被更快地暴露和利用。文章的核心论点是攻防不对称:攻击侧已经高度自动化,而防御响应在很大程度上仍依赖人工流程,防守方因此难以跟上;需要说明的是,这是作者的观点性分析,而非对某次具体攻击事件的独立测量结果。该文在 Hacker News 上引发了 222 分、142 条评论的讨论。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景」** 所谓 AI 攻击工具并非停留在概念层面：GitHub 上的开源项目 ARTEX 已经是一个 AI 自主渗透测试工具，可对授权目标自动执行攻击流程。就在本文发布前一周（12 月 9 日），FBI 官员 Jason Bilnoski 向 CNBC 表示，AI 工具正在把部分入侵过程从数周或数月压缩到数小时内，有些攻击在不到三小时内即可实现数据外泄。文中所说的

**「实际影响」** 对仍依赖人工响应流程的组织而言,最直接的后果是漏洞利用窗口被压缩到分钟级:据 Akamai 安全博客引用的 DARPA 挑战赛结果,AI 系统在几小时算力内即可发现数十个漏洞,自动化代理已能在不到 10 分钟内生成可用 exploit\(tool-3-2\),而防守侧的分诊与补丁流程在很大程度上仍是手动进行。这意味着长期积压的技术债更容易被链式利用为真实入侵事件,一位 Hacker News 评论者已报告其组织为此投入大量救火时间。可行的应对包括把积压漏洞修复提升为紧急工程任务、收紧对云与第三方服务的暴露面,并评估将 AI 用于预测性检测与自主实时响应——\(ISC\)² 指出防守方同样可以部署这类自动化能力\(tool-3-1\);系统性研究亦显示生成式 AI 正在重塑漏洞评估与风险管理的整个生命周期,防守侧的自动化建设因此变得更紧迫\(tool-3-3\)。

**「社区讨论」** 评论区最有实质内容的观点是攻防不对称:有评论者认同文章的论点,即 AI 攻击工具能依据上一次利用的反馈自动规划下一步攻击,而防御响应仍以人工为主,并称其所在组织最近不得不为几起类似事件花费大量时间救火。另一位评论者追问为何尚未出现与 AI 攻击工具 ARTEX\(其转述\)对等的自动化防御,猜测闭源的前沿安全模型限制了相关研究,并质疑为何 AI 只在加速攻击而非削减技术债务;还有人担忧五年后是否只能依靠气隙隔离、本地化部署以及减少对云和第三方方案的信任来保障安全,这些都是评论者提出的疑问与猜测,而非已确立的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BaaRai/ARTEX">GitHub - BaaRai/ ARTEX : ARTEX : AI autonomous penetration testing...</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/fbi-ai-cyberattacks-machine-speed.html">FBI warns hackers can strike in under three hours as AI speeds attacks</a></li>
<li><a href="https://krebsonsecurity.com/">Krebs on Security – In-depth security news and investigation</a></li>
<li><a href="https://www.isc2.org/insights/2026/04/ai-driven-defense-and-autonomous-attacks">AI-Driven Defense and Autonomous Attacks - (ISC)²</a></li>
<li><a href="https://www.akamai.com/blog/security/defensive-ai-outpace-offensive-ai">The Industrialization of Exploitation: Why Defensive AI Must ...</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0167739X25004017">Cybersecurity in the age of generative AI: A systematic ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI-security`, `#technical-debt`, `#offense-defense-asymmetry`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [研究者公开 iOS 零日漏洞，称苹果未回应报告](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

12 月 15 日，安全研究者 lostfnm 在 GitHub 仓库 hotd0g 中公开发布了一个 iOS 零日漏洞，并表示此前向苹果报告后未收到回应，也没有再跟进催促。评论区描述的技术影响——任何应用无需权限或授权即可读取其他应用乃至照片、文件等系统应用的数据，且锁定模式、卸载快捷指令或禁用 Siri 均无法缓解——均来自未经证实的社区评论与该仓库描述，尚未得到苹果或独立第三方的确认。截至帖子发布时，苹果未就此事作出公开回应，也未说明该漏洞是否属实。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「披露背景」** 负责任披露是安全研究的通行惯例：研究者先私下向厂商报告漏洞，等待其在约定时间内修复后再公开细节，而此次争议的核心正是研究者称 Apple 长时间未予回应。据 AppleInsider 报道，该漏洞被命名为 Hotd0g，可让恶意 iPhone 和 iPad 应用突破 Apple 的沙箱并访问、修改其他应用的私密数据，研究者称自己在公开前近五个月就已通知 Apple。沙箱是 iOS 用以隔离各应用数据的核心机制，一旦可被逃逸，应用之间的数据隔离就可能失效。

**「实际影响」** 由于漏洞利用代码已公开且苹果尚未发布修复，攻击者可以将 &quot;hotd0g&quot; 与 PhotosFileProvider 中的路径遍历缺陷结合，让恶意 App 绕过 iOS 系统限制、对其他 App 的容器数据（包括应用数据和媒体文件）获得读写访问，因此在补丁发布前，iOS 用户在各 App 中存储的数据面临真实的泄露风险。在苹果发布修复之前，用户应避免安装来源不可信的 App，开发者也不应再假设自己应用的沙盒数据对其他 App 保密。

**「社区讨论」** 披露伦理是讨论的核心分歧：研究者 lostfnm 本人回应称“不跟进催促并非我的义务”，苹果有足够资源让漏洞赏金计划正常运转；另一位评论者则援引 1983 年有人在 comp.sys.unix-wizards 公开 Berkeley Unix 键盘记录攻击、此后 /dev/kmem 对 root 改为只读的先例，支持这种公开“见光”式披露能推动安全改进。也有评论者认为苹果应当补发赏金并道歉，但帖中关于漏洞具体影响范围的描述仍属未经证实的社区观点，而非已确认的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple Hasn&#x27;t Fixed</a></li>
<li><a href="https://www.theregister.com/security/2026/12/15/researcher-forfeits-bug-bounty-publishes-ios-sandbox-escape-zero-day/5316850">Researcher forfeits bug bounty, publishes iOS sandbox escape ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#zero-day`, `#responsible-disclosure`, `#Apple`

---

<a id="item-tech-news-5"></a>
### [Go 项目要求贡献者完全理解 LLM 辅助代码后再送审](https://go.dev/blog/llm-era) ⭐️ 8.0/10

Go 项目于 2026 年 12 月 15 日在官方博客发表《Go Contributions in the LLM Era》一文，宣布今后贡献者在请求维护者审查代码或提交 bug 报告之前，必须先自查并完全理解自己的贡献，即使其中部分由大语言模型辅助生成。这项要求适用于所有 Go 贡献者，政策并未禁止使用 AI，而是把确认理解的责任明确归于贡献者本人。这是 Go 项目以官方身份公布的治理方针，博客原文将其表述为项目方的正式期望。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** 大模型辅助编程普及后,开源项目收到的代码贡献和 bug 报告中越来越多地包含 AI 生成的内容,如何审查这类贡献成为维护者面临的普遍难题,各项目也尚未形成统一做法。Flutter、LLVM 和 Bytecode Alliance 等其他大型开源项目此前已各自出台了对待 AI 生成代码的不同政策,取向并不一致;Go 项目正是在这种各项目自行摸索的背景下,通过官方博客明确了对 LLM 生成贡献的期望与要求。

**「对 Go 贡献者的影响」** 对 Go 项目的贡献者而言，这一政策转化为直接的行动要求：无论是代码改动还是 bug 报告、是否借助 LLM 撰写，提交者都必须在请求维护者审查之前完成自查并完全理解内容——政策并未禁止 LLM 辅助，但理解代码的责任完全落在作者身上。Go 官方博客将此举归因于贡献者与维护者之间日益扩大的失衡：大量 LLM 生成的贡献正显著加重负责保证架构一致性并长期维护代码的维护者的工作量。这一要求也嵌入了更广泛的政策化图景：RedMonk 截至 2026 年 2 月的分析已汇总 86 个开源组织（包括 Linux 基金会、Apache、Eclipse 以及 Linux 内核、curl、Matplotlib 等项目）的生成式 AI 贡献政策，社区也在维护此类政策的汇总清单；因此在多个项目间活跃的贡献者会面对各不相同的 AI 使用规则，提交前应逐一核对目标项目的具体政策。

**「社区讨论」** 在 Hacker News 的 153 条评论中，不少评论者认可该政策立场温和合理（既不禁止 AI 也强调人的理解），但可执行性成为主要质疑点：flowerthoughts 认为&quot;善意推定&quot;的审查文化意味着维护者往往在识别出低质量提交之前就已付出审查成本，审查方式可能需要变得更自上而下；theptip 则指出政策缺乏强制机制，&quot;与代理讨论过就算理解&quot;的心态难以借此阻止，可能还需要声誉系统配合。softwaredoug 进一步观察到基础开源设施与面向用户的应用开发在 AI 代码态度上的明显分化，并猜测长期可能演变为两种不同的工程学科，以上均为评论者个人观点而非项目方结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.elith.ai/en/knowledge/ai-generated-code-review-rules-go-llm-contributions">Go Contributions in the LLM Era: Self-Review and Explanation</a></li>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>
<li><a href="https://github.com/melissawm/open-source-ai-contribution-policies">GitHub - melissawm/open-source-ai-contribution-policies: A ...</a></li>
<li><a href="https://redmonk.com/kholterhoff/2026/02/26/generative-ai-policy-landscape-in-open-source/">The Generative AI Policy Landscape in Open Source</a></li>

</ul>
</details>

**标签**: `#go`, `#open-source-governance`, `#llm-generated-code`, `#code-review`, `#ai-policy`

---

<a id="item-tech-news-6"></a>
### [LG 电视固件被曝检测 RTINGS 测试画面以影响评测结果](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

电视评测机构 RTINGS 发现,LG 电视固件中存在检测其专属测试画面的代码,使电视能在识别出评测场景时改变行为\(如抖动处理\),从而在评测中获得与实际观看不一致的成绩。LG 随后回应称已于 12 月 1 日发布固件更新\(版本 43.22.38\);RTINGS 实测确认,该版本在播放真实内容时已修复抖动问题,固件中的抖动功能也不再引用 RTINGS。但该固件中的 SDR 亮度和白平衡功能仍引用 RTINGS,RTINGS 表示将对受影响的电视重新测试并更新相关评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「调查缘起」** RTINGS 是一家以标准化实验室测试为电视等消费电子产品打分的评测网站,其运动抖动\(judder\)等测试结果直接影响产品评分排名。本次争议源自几个月前 RTINGS 社区一名成员的发现:从一台 LG 电视固件中提取的代码片段明确引用了该评测网站,由此启动了正式调查;随后 RTINGS 在 LG、三星、TCL 和海信的电视固件中都发现了对其测试的引用,其中部分针对测试的优化并未改善真实观看时的画质。

**「对 LG 电视用户的影响」** 持有受影响机型的用户此前可能因评测高分而购入,却在日常内容中遭遇抖动:相关固件仅在识别到与 Rtings 抖动测试图案匹配的亮度直方图时才触发优化。LG 已于 12 月 1 日发布固件 43.22.38,Rtings 实测确认真实内容下的抖动问题得到修复,并计划重新测试受影响电视、更新抖动评测得分;用户应确认设备已安装该固件。但更新后固件的 SDR 亮度和白平衡功能仍引用 RTINGS,而据第三方报道,白平衡优化仅针对 8%–12% 的测试窗口、窗口外精度更低,因此消费者在参考这两项成绩时应留意评测所用的固件版本,实际观看条件下的表现可能低于评测分数所暗示的水平。

**「社区讨论」** 多位评论者虽不否认作弊行为本身,但将矛头指向 RTINGS 的测试方法:有用户详细解释称,抖动测试要求电视改变输入信号中本身就存在的 3:2 pulldown 节奏\(将 60Hz 流中的 24 帧内容改为另一种节奏\),&quot;客观上不照做反而更好&quot;,另有用户认为要求电视识别被上采样的 480p 内容、再降采样并重新上采样的测试&quot;近乎荒谬&quot;。也有评论者提出更根本的疑问:这类针对第三方基准的优化是否构成欺诈,还是厂商利用了未作承诺的灰色地带,并担忧多年来还有多少测试指标被厂商暗中针对性优化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://videocardz.com/newz/rtings-discovers-tv-firmware-designed-to-recognize-its-review-test-patterns">RTINGS discovers TV firmware designed to recognize its review ...</a></li>
<li><a href="https://www.techspot.com/news/114973-smart-tvs-caught-recognizing-review-site-benchmarks-adjusting.html">Smart TVs caught recognizing review site benchmarks and ...</a></li>
<li><a href="https://hothardware.com/news/lg-tv-review-benchmarks-hidden-firmware-code">Is LG Rigging TV Review Benchmarks? Hidden Firmware Code ...</a></li>
<li>RTINGS discovers TV firmware designed to recognize its review test patterns | VideoCardz.com</li>
<li>LG, Samsung Firmware Detects Rtings Tests, Real-World Gains Vanish – Archyde</li>

</ul>
</details>

**标签**: `#benchmark-gaming`, `#tv-firmware`, `#LG`, `#review-methodology`, `#consumer-electronics`

---

<a id="item-tech-news-7"></a>
### [公开信呼吁美国国会保护开源与开放权重 AI 模型](https://openintelligence.foundation/protect-open-models/) ⭐️ 7.0/10

一封发布在 openintelligence.foundation 的公开信呼吁美国国会采取行动,保护开源与开放权重 AI 模型;评论区援引的信件口号称&\#x27;保护开放模型、保护言论自由、保护美国创新&\#x27;。这是一项倡导行动而非已落地的政策变化,所提供的源页面内容有限,公开信的联署方与具体立法诉求均未在现有材料中得到证实,其实际影响尚不确定。尽管如此,该帖在 Hacker News 上引发了大量讨论\(802 分、274 条评论\),争论集中在开放权重模型背后的发布激励是否可持续,以及向国会施压的时机是否合适。

hackernews · blueSky1989 · 12月16日 00:36 · [社区讨论](https://news.ycombinator.com/item?id=50913048)

**「背景：开放权重模型与这封请愿的由来」** 开放权重（open-weight）模型是指把训练完成的模型参数公开发布、任何人都可以下载、本地运行和微调的 AI 模型，与仅通过云端接口提供、权重保密的闭源模型相对，而这类模型在美国能否继续自由发布，正是当前国会人工智能立法讨论中的一个争议点。这封公开信由 Open Intelligence Foundation 发起，是一项面向美国国会的公开请愿，其口号为“保护开放模型、保护言论自由、保护美国创新”。已知联署者包括 Yann LeCun、Andrew Ng、Eric Raymond、Clement Delangue、Jennifer Chayes 等 AI 与开源领域的知名人士。

**「影响」** 最直接的利害方是自托管开放权重模型的开发者与依赖模型可检视性的安全研究者:2026 年已有性能足够强、可完全自行部署的开放权重推理模型\(tool-3-2\),而开放权重允许对模型内部进行完整检视,例如有团队在 4 小时内定位有问题的注意力头、再用 8 小时完成针对性干预\(tool-3-1\)。这封信目前只是呼吁,尚无对应法案,但立法走向将决定下载、微调、本地部署及此类安全研究是否继续不受新限制约束。行动方面,前 OpenAI 与 Anthropic 的安全员工也在敦促议员立法放慢前沿 AI 开发\(tool-3-3\),依赖开放模型的团队若想保住自托管路径,需要在国会讨论期间主动表达立场,而非默认现状延续。

**「社区讨论」** 评论中的核心分歧在于开放发布模式能否自我维持:subygan 认为,目前只有 Nvidia、Thinking Machines、Baseten、Modal 等靠 GPU 销售或推理、后训练服务获利的公司有持续发布开放权重的动机,而 Meta、AWS、微软等巨头明显落后;siliconc0w 则反驳称现有机制类似版权——厂商短暂享有优势后,模型终会被蒸馏进入公共领域,无需额外干预。另有评论者 pythonRon 建议将游说推迟到 1 月之后,认为届时国会更有可能办成实事。

<details><summary>参考链接</summary>
<ul>
<li>Protect Open Models. Protect Free Speech. Protect American Innovation. - The Open Intelligence Foundation</li>
<li>Open AI Community Signs Letter to Congress… · AGI Hunt</li>
<li>Protect Open Models — open letter asks Congress… | AI/TLDR</li>
<li><a href="https://www.easyoutcomes.ai/open-weight-ai-models-under-fire-why-25-tech-giants-just-drew-a-line-in-the-sand/">Open - Weight AI Models Under Fire: Why 25 Tech... - Easy Outcomes</a></li>
<li><a href="https://gigagpu.com/open-weight-reasoning-models-2026/">Open - Weight Reasoning Models Go Mainstream – What You Can...</a></li>
<li><a href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/">Ex-OpenAI and Anthropic safety insiders turn to... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#open-source`, `#open-weight-models`, `#AI-policy`, `#regulation`, `#machine-learning`

---

<a id="item-tech-news-8"></a>
### [Anthropic 与 OpenAI 的 Go SDK 使二进制体积增加约 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

开发者 jo3\_l 撰文指出，在 Go 项目中引入 Anthropic 与 OpenAI 的官方 SDK 会使二进制体积增加约 75 MB，根源是这些 SDK 携带的依赖（如 html/template 和 gRPC 的 trace 包）会禁用 Go 编译器的方法剪枝，阻碍死代码消除。文章发布后，OpenAI API 团队迅速核查并提交代码，将 openai-go SDK 的二进制体积削减约 20%；团队表示正在评估更多修复，并讨论推出仅覆盖 Responses API 端点的精简包，后者仍处于讨论阶段，尚未发布。社区给出的替代方案显示，直接以 HTTP 调用 API 可把这部分体积压到约 0.2 MB。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景：Go 的方法剪枝机制」** Go 编译出的静态二进制默认包含死代码消除，其中的“方法剪枝”（method pruning）会把从未被调用的方法从产物中剔除以控制体积；但当依赖通过反射等方式在运行时动态调用方法时，编译器无法证明哪些方法不会被用到，只能将它们全部保留。这次的 html/template（标准库模板包）与 gRPC 所依赖的 x/net/trace 追踪包正属于会关闭方法剪枝的依赖，SDK 因此把大量本可删除的代码带进了最终二进制。

**「对 Go 开发者的可行应对」** 将 Anthropic 或 OpenAI 的官方 Go SDK 嵌入 CLI 工具、桌面应用等对分发体积敏感的项目，二进制体积可能因此增加约 75 MB。对体积敏感的开发者可以改用直接调用 REST API 的方案：社区开发者报告其覆盖七家提供商（含流式响应）的直连实现仅给二进制增加约 0.2 MB。希望继续使用官方库的用户可跟进 openai/openai-go 仓库——在 OpenAI 负责 API 的工程师确认问题后，已合入约 20% 的体积削减，并透露正在评估进一步修复以及仅包含 Responses API 端点的精简包（后者仍处于讨论阶段，尚未发布）。另外需要注意，移除这两个 SDK 未必能完全回收体积：有开发者发现其项目中除 html/template 外，gRPC 的 x/net/trace（由 Google genai SDK 引入）等多个依赖同样会禁用编译器的方法剪枝，应逐一排查全部依赖。

**「社区讨论」** 评论者 julesrms 称其 Go 桌面应用也遇到同样问题，且 html/template 只是禁用方法剪枝的四个因素之一，其他还包括由 Google genai SDK 引入的 gRPC x/net/trace 等；Alexander9 则建议干脆不用 SDK，他直接调用七家供应商的 API（含流式）仅约 4,331 行代码，二进制只增加约 0.2 MB。alerighi 和 bob1029 也倾向绕过官方 SDK 手写 HTTP 请求：前者指出 OpenAI 的 Python 包因文件过多拖慢安装（尤其在 Windows 上），后者称 .NET SDK 更新滞后、自行定义并序列化数据结构反而更省事——以上均为个人经验与观点。

<details><summary>参考链接</summary>
<ul>
<li>The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</li>
<li><a href="https://github.com/openai/openai-go">GitHub - openai/openai-go: The official Go library for the ...</a></li>

</ul>
</details>

**标签**: `#go`, `#binary-size`, `#sdk-bloat`, `#openai`, `#anthropic`

---

<a id="item-tech-news-9"></a>
### [新插件借助 Fly.io Sprites 2.0 为 Datasette Agent 提供沙箱代码执行](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Simon Willison 在其 Advent 系列第 15 期的演示视频中展示了新开源插件 datasette-agent-sandbox-sprites，它利用 Fly.io 同日发布的 Sprites 2.0 沙箱产品，为 Datasette Agent 提供沙箱化的代码执行后端。Sprites 是 Fly.io 的沙箱产品，Willison 曾于 2026 年 1 月撰文介绍其初版，2.0 是其升级版本。这一能力用于支持导入任意数据、执行无法仅用 SQL 表达的数据清理等任务；该插件是他规划中的通用 datasette-agent-sandbox 抽象的首个后端，抽象本身尚未定型。Willison 同时披露 Fly.io 过去曾赞助其工作，但声明这段视频并未收取报酬。

rss · Simon Willison · 12月15日 23:54

**「背景」** Fly.io 的 Sprites 是一套沙箱隔离产品，Willison 曾于 2026 年 1 月撰文介绍其初版，本次发布的 Sprites 2.0 是该产品的升级版本。Datasette Agent 是 Datasette 生态中的 AI 代理，此前主要依赖 SQL 查询来操作数据，而导入任意数据、执行数据清理这类任务难以仅用 SQL 表达，这正是 Willison 长期寻求沙箱代码执行方案的动机。

**「影响」** Datasette Agent 用户现在可以安装开源插件 datasette-agent-sandbox-sprites，让代理在 Fly Sprites 2 的硬件隔离沙箱中运行任意代码，从而处理纯 SQL 无法表达的数据导入与数据清理任务。要实际启用该功能，需要具备 Sprites 2 的访问权限：Fly.io 文档显示 Sprites 2 现已正式发布（GA），但文档同时列出了适用限制，部署前应先核对。该插件也是作者规划的通用沙箱抽象 datasette-agent-sandbox 的首个后端，其他沙箱实现未来可接入同一接口。

<details><summary>参考链接</summary>
<ul>
<li>Sprites by Fly.io | Linux computers for agents</li>
<li>Sprites 2 overview - Fly.io Docs</li>

</ul>
</details>

**标签**: `#sandboxed code execution`, `#AI agents`, `#LLM tooling`, `#Fly.io Sprites`, `#Datasette`

---

<a id="item-tech-news-10"></a>
### [百度文心智能体平台宣布 12 月 31 日停止运营](https://finance.sina.com.cn/roll/2026-12-16/doc-inkehukt1901298.shtml) ⭐️ 7.0/10

百度文心智能体平台于 12 月 16 日发布公告，宣布将于 2026 年 12 月 31 日 0 点停止运营，届时用户创建的智能体、插件、工作流、知识库及其他相关服务将全部无法使用。平台提醒用户提前备份和迁移相关内容，账户内有收益的用户需尽快前往百度交易平台完成提现。此次全面停运前，该平台已于今年 8 月 31 日关闭了智能体创建、做同款和工作流创建入口，此次公告意味着平台剩余功能也将全部下线。

telegram · zaihuapd · 12月16日 03:27

**「从功能收缩到全面停运」** 文心智能体平台是百度提供的智能体搭建服务，用户可在平台上创建智能体，并搭配插件、工作流、知识库等组件使用。此次全面停运并非毫无征兆：2026 年 8 月 31 日，平台已先行关闭智能体创建、做同款和工作流创建入口，即新建功能早已停止，本次公告意味着存量内容与服务也将随之全部下线。

**「开发者需在两周内完成数据迁移与提现」** 在文心智能体平台上构建了智能体、插件、工作流或知识库的开发者只剩约两周窗口期：2026 年 12 月 31 日 0 点起这些内容将全部无法使用，公告仅提醒用户&quot;提前做好备份及迁移&quot;，未提供官方迁移工具或承接平台，用户需自行导出数据并在其他平台重建。有收益的用户应在停运前尽快前往百度交易平台完成提现。由于平台早在今年 8 月 31 日就已关闭智能体创建、做同款和工作流创建入口，此次停运影响的是全部存量应用，开发者无法在原平台补救，只能迁移到其他智能体平台。

<details><summary>参考链接</summary>
<ul>
<li>百度文心智能体平台宣布 12 月 31 日停运，插件、工作流等将无法使用_新浪科技_新浪网</li>
<li>文心智能体平台AgentBuilder | 想象即现实</li>
<li>百度文心智能体平台官宣停运：还剩15天，你做的智能体和赚的钱先搬回家__什么值得买</li>

</ul>
</details>

**标签**: `#baidu`, `#ernie-wenxin`, `#ai-agent-platforms`, `#platform-shutdown`, `#china-ai`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达股价 49 个交易日腰斩 市值蒸发约 2.9 万亿美元](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 9.0/10

据 MarketWatch 援引道琼斯市场数据，英伟达股价美东时间 2026 年 12 月 15 日收报 119.22 美元，较 10 月 6 日 239.24 美元的历史收盘高点累计下跌 50.17%，仅用 49 个交易日便跌去一半，同期市值蒸发约 2.9 万亿美元。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 新闻中的“交易日”指剔除周末和节假日的股市交易时段，49 个交易日约合日历上的十周。费城半导体指数是衡量美国芯片股表现的常用基准，英伟达 2026 年以来累计下跌超 36%，在该指数成分股中跌幅排名第二，股价已创 2025 年 5 月 9 日以来新低；这一“49 个交易日腰斩”的速度最早由美国投资研究机构 Bespoke Investment Group 指出。

<details><summary>参考链接</summary>
<ul>
<li>In less than 50 days, NVIDIA’s stock has halved. Wall Street advises patience: “Hold your nose and stay invested.”</li>

</ul>
</details>

**标签**: `#NVIDIA`, `#stock-drawdown`, `#market-cap-loss`, `#semiconductors`, `#AI-trade`

---

<a id="item-finance-news-2"></a>
### [纽约联储主席威廉姆斯:预计明年进一步加息,AI 涨价压力持续](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 7.0/10

纽约联储主席威廉姆斯表示,通胀“仍然过高”,预计明年很可能需要进一步加息,而通胀回到美联储 2%的目标可能要到 2029 年。美联储基准利率在不到一周前加息 25 个基点后处于 4%—4.25%区间,决策层预计 2027 年至少再加息两次,市场定价显示 1 月 26—27 日会议再次加息 25 个基点的概率很高;威廉姆斯称,关税影响终将消退,但 AI 热潮引发的涨价压力已成为持续的通胀推手。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 纽约联储主席是美联储公开市场委员会（FOMC，即美联储负责设定利率的决策机构）的常任投票成员。就在本次讲话不到一周前，FOMC 批准将联邦基金利率（美联储的关键政策利率）上调 25 个基点，即 0.25 个百分点，目标区间升至 4%至 4.25%，官员们同时预计 2027 年至少还会加息两次。

**「影响」** 威廉姆斯称经济呈“双轨”格局:AI 热潮带动支出火热、推高通胀并已波及房地产市场,而住房和非 AI 相关建筑投资疲软。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#artificial intelligence`

---