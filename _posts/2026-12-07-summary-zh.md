---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 31 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [匿名 Lean 证明声称解决奇点消解难题，有效性尚待检验](#item-tech-news-1) ⭐️ 8.0/10
2. [腾讯 HyMath 开源模型称解开 140 道公开数学难题中的 65 道](#item-tech-news-2) ⭐️ 8.0/10
3. [NSA 据报道正考虑限制 AI 驱动的密码学工作](#item-tech-news-3) ⭐️ 8.0/10
4. [LLM 生成 UI 的常见“异味”清单引发 HN 热议](#item-tech-news-4) ⭐️ 7.0/10
5. [ecdlp.live：交互演示模型曲线上 ECDLP 的破解速度](#item-tech-news-5) ⭐️ 7.0/10
6. [美商务部长卢特尼克被指干预英伟达出口管制调查，下属求助 FBI](#item-tech-news-6) ⭐️ 7.0/10
7. [天问二号成功完成小行星 2016HO3 首次采样](#item-tech-news-7) ⭐️ 7.0/10
8. [谷歌 DeepMind 开源 Formal Papers，Lean 4 形式化近 2.8 万篇论文](#item-tech-news-8) ⭐️ 7.0/10
9. [古尔曼称苹果内部讨论打造 AI 智能体应用商店](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [梅赛德斯-奔驰与劳方达成初步协议：保留德国全部工厂，员工每周无偿多工作 2.5 小时](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [匿名 Lean 证明声称解决奇点消解难题，有效性尚待检验](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

一份匿名提交、以 Lean 证明助手语言写成的证明，声称完整解决了代数几何中长期悬而未决的“奇点消解”（resolution of singularities）问题；该问题此前仅由 Heisuke Hironaka 因获菲尔兹奖的工作给出部分（受限）解答，据社区评论已开放约 60 年。该证明目前托管在美国高等研究院（IAS）一位数学家的个人页面（math.ias.edu/~bhatt）上，在 Hacker News 获得 153 分和 53 条评论，并已在 Lean Prover 社区的 Zulip 上引发讨论。由于证明以机器可检验的 Lean 语言形式化，若代码顺利编译且不引入额外公理，其正确性原则上可独立于传统同行评审进行机械验证；但截至该条目发布，没有任何来源确认检验已经完成，证明的有效性、覆盖范围与作者身份均未核实。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「背景」** 奇点消解（resolution of singularities）是代数几何中的基本问题，目标是把带有奇点的代数簇通过受控的变换化为光滑对象；据评论者提供的背景，Heisuke Hironaka 因证明该问题的限制版本获得菲尔兹奖，而一般情形此后约六十年仍未解决。此次声明之所以同时引起数学界与形式化验证社区的关注，是因为证明以 Lean 代码的形式匿名提交：Lean 是一种基于构造演算的开源证明助手和函数式编程语言，可让计算机逐步检验数学论证的逻辑正确性。围绕 Lean 的社区维护着统一的数学形式化库 mathlib，该项目日常活动活跃，为这类大型定理的形式化提供了基础设施。

**「繁重的代码验证负担」** 对数学界和 Lean 形式化社区而言,直接的后果是一项非常繁重的验证任务:据相关报道,匿名提交者交付了约 450 万行 Lean 代码,声称证明了正特征与混合特征下的奇点消解及半稳定约化,接收者于 2026 年 12 月 6 日公开了这些材料,但仅完整编译就在其计算机上耗时数天。在编译通过之外的独立数学审查得出结论之前,该证明的正确性、覆盖范围和作者身份仍未得到确认;有意评估的研究者需要自行编译并审查代码,相关技术讨论已在 Lean Prover Zulip 上展开。

**「社区讨论」** 评论者 pkoird 为非专业读者补充背景，指出 Hironaka 曾因证明该问题的受限版本获菲尔兹奖、一般情形已悬置约 60 年；mercurywells 给出 Lean Prover Zulip 上正在进行的讨论链接，表明专业社区已开始检验这份证明。评论者 Aboutplants 则猜测，若这份匿名证明出自非大型实验室之手、且可能花费数百万美元的模型推理成本，作者身份与制作方式本身将比结果更值得关注——这属于个人推测，目前没有证据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant) - Wikipedia</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>
<li><a href="https://leanprover-community.github.io/">Lean community</a></li>
<li><a href="https://todayforai.com/en/story/story-f7626b67-ffb">Anonymous Sender Submits 4.5 Million Lines of Lean Code ...</a></li>
<li><a href="https://tldr.tech/story/22d2fa3f-0622-492a-a2a0-e85c2289fd24">Anonymous Lean Proof of Resolution of Singularities | TLDR</a></li>

</ul>
</details>

**标签**: `#lean`, `#formal-verification`, `#theorem-proving`, `#algebraic-geometry`, `#mathematics`

---

<a id="item-tech-news-2"></a>
### [腾讯 HyMath 开源模型称解开 140 道公开数学难题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯在 HyMath 研究页面宣称，其开源数学模型系统在 140 道公开数学难题中解出 65 道：52 道由单独运行的 Hy4 模型直接完成，另外 13 道由 Hy4 搭配多智能体定理证明系统 HyProver 完成。Hacker News 讨论中转引的资料显示，Hy4 是 8000 亿参数、激活 500 亿的模型，在 Artificial Analysis 智能指数上仅得 35 分，而其用于对比的部分模型规模约为其三倍。上述结果出自厂商自述、尚无第三方复现；该发布旨在让开源模型成为数学家的可靠研究助手，在 Hacker News 上获得 822 分、297 条评论的讨论热度。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景：Lean 形式化验证与证明助手」** Lean 是一个开源的证明助手（交互式定理证明器），它要求把数学证明写成编译器可以逐步机器检查的形式，只有通过 Lean 验证的证明才算被形式化确认，因此这类结果原则上可被任何人独立复核，而非依赖模型的自由文本表述。这也是“解题”得以发生的机制：模型不必一次性写出完整证明，而可以把 Lean 当作试错反馈回路，反复提交证明草稿并根据编译报错迭代修改；据 Hacker News 讨论中转述的官方说明，本次的多智能体定理证明系统 HyProver 就是与独立的 Hy4 模型搭配、围绕这一流程工作的。评论中用于横向比较模型能力的 Artificial Analysis 智能指数则是第三方大模型评测基准，社区常以这类分数衡量开源模型与更大的闭源模型之间的通用智能差距。

**「开发者可自托管试用，复现需配套工具链」** 对于从事形式化验证或 Lean 相关工作的开发者，这套模型已可直接自托管试用：Hy4-preview 开放权重模型已上架 Hugging Face，另据一则评测视频，Hy4 Flash（220B 参数、混合专家架构）可在 64GB 内存的消费级 PC 上本地运行。但直接调用原始模型未必能复现所声称的结果——讨论帖显示，140 题中有 13 题是在 Hy4 搭配 HyProver 多智能体定理证明系统后才解决的，有评论者据此认为真正的关键在于以 Lean 为试错反馈回路的推理 harness，而非模型本身。选型方面，一位社区成员在 AutoFormBench Lean 形式化基准（74 题子集）上的独立测试显示，Hy4-Flash 得分 32%，高于 GLM5.3 Flash（9.5%）以及 GPT-5.6 Sol 与 Inkling 2 Mini（各 15%），但仍明显落后于 Astra 6.2（74%）和 6.0（63%）。

**「社区讨论」** 争论的核心是这套系统是否体现“真正的推理”：coffinbirth 认为模型只是把 Lean 当作可长时间运行的试错反馈回路，“真正的主角是 Lean”，解题更多取决于组织愿意投入的 token 和算力；lsb 则认为亮点在于效率——Hy4 的智能指数只有 35 分、对比模型规模是其三倍——并打赌本地 Qwen 模型配上合适的框架也能找到有趣的新结果，fireflysentinel 对此持保留态度，称多数开源模型智能不及 Claude Haiku，建议先用更便宜的模型验证这类任务。社区成员 buildbot 用独立基准 AutoFormBench 测试了 Lean 形式化能力：Hy4-Flash 在 74 题子集上得 32%，明显低于 Astra 6.2 的 74% 和 Astra 6.0 的 63%，但高于 GPT-5.6 Sol 与 Inkling 2 Mini 的 15% 以及 GLM5.3 Flash 的 9.5%（他部署的 Qwen4-35B-A3B 仅得 1/74，作者怀疑是部署问题）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight...</a></li>
<li><a href="https://www.youtube.com/watch?v=iNCf-UPiwwE">220B on a Gaming PC? Tencent Hy 4 Flash, Fact-Checked - YouTube</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-source models`, `#mathematics`, `#theorem proving`, `#LLMs`

---

<a id="item-tech-news-3"></a>
### [NSA 据报道正考虑限制 AI 驱动的密码学工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

据路透社 12 月 6 日报道，美国国家安全局（NSA）正在考虑对由 AI 驱动或 AI 辅助的密码学工作施加限制，目前仍处于

hackernews · m-hodges · 12月6日 20:29 · [社区讨论](https://news.ycombinator.com/item?id=50787397)

**「背景:AI 实验室与 NSA 的合作及 90 年代“密码战争”先例」** 此次消息的前提是前沿 AI 实验室与美国国家安全局\(NSA\)在密码学领域既有的合作关系:据路透社援引消息人士的报道,谷歌、OpenAI 和 Anthropic 此前开展 AI 密码学研究,并已应 NSA 的要求暂停相关工作。该报道也让人联想到 1990 年代的“密码战争”——当时美国政府曾将强加密技术视同军需品实行出口管制、限制其传播,这一历史先例正是当前讨论政府监管权限时最主要的参照。

**「对 AI 公司与密码学研究者的潜在影响」** 受影响最直接的是开展密码学研究的 AI 公司及其研究人员：据知情人士向 CNBC 透露，NSA 正在考虑对 AI 公司使用 AI 进行的密码学研究施加广泛限制；路透社的报道则称，提案之一是要求从事敏感密码学研究的 AI 行业人员持有安全许可。鉴于美国政府自 2022 年起已将出口管制从先进芯片逐步延伸至商业 AI 模型，存在可供沿用的既有管制路径，若提案落地，前沿实验室的密码学团队可能需要在人员许可和研究范围上接受政府审查。不过该计划目前仍处于“评估中”阶段，尚未成为正式政策；从事 AI 辅助加密开发或密码分析的团队无需立即调整，但应跟踪后续规则制定，并将可能的安全许可要求纳入人员与研究规划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-06/nsa-mulls-curbs-on-ai-powered-cryptography-work-reuters-says">NSA Weighs Limits on AI Cryptography Research, Reuters Reports</a></li>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-model-export-controls-20260618-csa-styl/">AI Model Export Controls: The Fable 5 Precedent – Lab Space</a></li>
<li><a href="https://www.unite.ai/nsa-considers-security-clearances-for-sensitive-ai-cryptography-work/">NSA Considers Security Clearances for Sensitive AI ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-policy`, `#NSA`, `#regulation`, `#security`

---

<a id="item-tech-news-4"></a>
### [LLM 生成 UI 的常见“异味”清单引发 HN 热议](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

一份题为《LLM UI smells and how to avoid them》的 GitHub gist 于 2026 年 12 月 6 日在 Hacker News 上引发广泛讨论，获得约 820 分和约 290 条评论。该文归纳了 LLM 生成界面中反复出现的俗套（“slop”）模式，并给出对应的规避建议，作者称其预期用途是在 agent 生成劣质 UI 时直接作为提示词素材投给 agent。自称作者的用户（HN 用户 taylorfinley）随后在评论区澄清，他并未主动提交此文，也从未打算让它被如此广泛地阅读，并强调这只是一份未完成的快速笔记，而非面向公众的正式写作。

hackernews · supermatt · 12月6日 13:36 · [社区讨论](https://news.ycombinator.com/item?id=50783703)

**「背景」** 当开发者让大模型或 AI 编码代理直接生成前端界面时，输出常出现模板化、千篇一律的设计模式，这类问题被称为 LLM 界面的“坏味道”（smell）或“slop”，本条目的清单正是一份针对这些模式的规避指引。作者在评论区说明，这份材料的用途是在代理生成劣质界面后，把清单直接“指给”代理，作为修正其输出的约束参考。载体上，它并非正式文章，而是 GitHub Gist 上的一份片段笔记——GitHub 将 Gist 定位为即时分享代码、笔记和片段的服务——页面标注日期为 2026 年 10 月 18 日且保留有修订历史，这一日期比它在 Hacker News 上引发讨论的发布时间（2026 年 12 月 6 日）早约七周，说明它在被广泛传播前已存在了一段时间。

**「影响」** 对日常使用 LLM 编码 agent 的开发者而言，这份清单的实际用法相当具体：当 agent 输出千篇一律的界面时，可以把此类“异味”清单作为提示词上下文投给 agent，用以约束其输出风格。但由于作者明确声明这是未经打磨的草稿，采用者应先自行甄别其中条目，不宜将其当作经过验证的设计规范来引用。

**「社区讨论」** 评论区一个有代表性的心智模型来自 bonplan23：让 agent“做一个专业好看的东西”只会得到该描述在语义簇中心的平均解，而创造者的任务是通过与 agent 迭代把输出推向簇的边缘，使其既好看又独特。观点分歧也存在：sunrunner 认为这类设计通病并非 AI 独有，苹果在人工决策下早已出现类似趋势；flufluflufluffy 则质疑 gist 中电影运镜的类比不够严谨，因为运镜本身有正当的叙事功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb">LLM UI Smells · GitHub</a></li>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb/revisions">Revisions · LLM UI Smells · GitHub</a></li>

</ul>
</details>

**标签**: `#llm-agents`, `#ui-ux`, `#ai-generated-code`, `#design-principles`, `#developer-tools`

---

<a id="item-tech-news-5"></a>
### [ecdlp.live：交互演示模型曲线上 ECDLP 的破解速度](https://ecdlp.live/) ⭐️ 7.0/10

ecdlp.live 是一个 2026 年 12 月 6 日登上 Hacker News（239 分、69 条评论）的网站，标题为“How fast can you break an elliptic curve?”，以交互方式演示在模型曲线上求解椭圆曲线离散对数问题（ECDLP）的速度。其展示对象是玩具级/模型曲线，而非 P-256 这类生产强度曲线，因此该演示本身的直接威胁有限，意义主要依赖评论区提供的背景。来源未附站点正文，评论中提到的“新攻击”及具体的破解成本度量方式均无法从现有材料核实。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**「背景：ECDLP 与曲线安全位数」** 椭圆曲线离散对数问题（ECDLP）是 P-256、Ed25519、secp256k1 等现役椭圆曲线签名安全性的数学基础，其攻破代价随曲线“安全位数”指数级上升，因此在小尺寸模型曲线上演示攻击并不等同于能破解生产曲线。据相关报道，ecdlp.live 由 Nick Sullivan 的 Cryptography Consulting LLC 推出，是一个开源的每日“速通”排行榜兼密码学金丝雀，覆盖从 36 位浏览器热身题到 P-256、Ed25519 和 secp256k1 共 10 条曲线，并借助 drand quicknet 信标和 RFC 9380 hash-to-curve 生成不存在已知私钥的挑战，使研究者能以可验证的方式证明密钥恢复。另有报道指出，目前经核验的解题记录集中在不超过 64 位的曲线上，而开放挑战可延伸至 384 位的生产级曲线，这种难度梯度正是用来直观展示攻击成本随安全位数变化的方式。

**「BN254 依赖方面临迁移压力」** 最直接的后果落在仍在生产环境使用 BN254 的项目上:以太坊基金会已于 2026 年 12 月 6 日发布安全警告,指出被 Tornado Cash 及以太坊和其他网络上多种基于 SNARK 的系统所依赖的 BN254 现在应被视为不安全,即使面对经典\(非量子\)攻击者也是如此。依赖该曲线的开发者和运维方应核实自身系统是否受影响,并规划向更强曲线的迁移;需要说明的是,该站点演示的破解针对模型曲线,而非 P-256 等生产级曲线。

**「社区讨论」** 评论者 tptacek 称该站点出自密码学研究者 Nick Sullivan 之手，并猜测其意图是沿一系列模型曲线展示一条“工作量—成本”梯度：他认为对约 80 位安全强度的曲线（如 P-256）做出一次可演示的破解约需八位数美元，若有 AI 辅助或可降至七位数。另一评论者引用了 URL 标注为 2026-12-06 的以太坊基金会博客链接，称生产环境仍以约 2^100 工作因子使用 BN254 曲线且基金会已警告其不再安全（该警告内容无法在此独立核实）；还有人据此推测财力雄厚的机构或 AI 实验室可能率先破解仅约 80 位强度的旧密钥（如 Satoshi 十八年前的 DSA-1024 PGP 密钥），这些均属评论者的观点与猜测，而非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.lavx.hu/article/new-leaderboard-tracks-real-time-elliptic-curve-discrete-log-breaks">New leaderboard tracks real-time elliptic curve discrete log ...</a></li>
<li><a href="https://aicrier.com/post/kfsf376z2ngazk8bhhx8">ecdlp.live launches live elliptic curve canary — AICrier</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve - blog.ethereum.org</a></li>
<li><a href="https://blockchain.news/news/ethereum-foundation-bn254-security-warning">Ethereum Foundation Issues Security Warning on BN254 Curve</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curves`, `#ECDLP`, `#security`, `#ethereum`

---

<a id="item-tech-news-6"></a>
### [美商务部长卢特尼克被指干预英伟达出口管制调查，下属求助 FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) ⭐️ 7.0/10

据美国政治杂志《新共和》（The New Republic）报道，商务部长霍华德·卢特尼克（Howard Lutnick）对英伟达（Nvidia）出口管制相关调查的干预程度之深，以至于其下属已转向联邦调查局（FBI）反映情况。报道据此提出利益冲突疑虑：卢特尼克家族持有与英伟达相关的金融资产，而商务部正是美国芯片出口管制执法的主管部门。需要注意的是，这一指控目前仅来自该政治媒体的单篇报道，尚未有独立机构或官方渠道予以证实，后续是否演变为正式调查或产生实质后果仍不确定。

hackernews · cdrnsf · 12月6日 20:21 · [社区讨论](https://news.ycombinator.com/item?id=50787332)

**「背景：商务部长职权与家族金融利益的交集」** 霍华德·卢特尼克（Howard Lutnick）自 2025 年起担任美国第 41 任商务部长，而商务部正是负责出口管制与实体清单决策的机构；他早在 1983 年就进入 Cantor Fitzgerald，该公司现任董事长则是他的儿子布兰登·卢特尼克（Brandon Lutnick）。围绕家族利益冲突的质疑此前已经浮现：据路透社与 Politico 报道，民主党议员拉斯金（Jamie Raskin）、米克斯（Gregory Meeks）和卡马拉格-多夫（Sydney Kamlager-Dove）曾于 11 月 17 日向布兰登·卢特尼克发出一封五页信函，质询其家族是否借英伟达相关事务获利。对此，商务部回应称卢特尼克已剥离其在 Cantor Fitzgerald、Newmark 和 BGC 的全部权益并遵守了伦理协议，Cantor Fitzgerald 也表示公司不持有英伟达重大头寸、不参与实体清单决策。

**「出口管制执法路径生变」** 据 CBS News 报道,受到最直接冲击的是英伟达芯片出口违规的执法:涉及英伟达对华芯片出口及第三方公司的约 50 至 60 起走私调查,据称在与英伟达首席法务官 Tim Teter 和 CEO 黄仁勋多次会面后被大幅削减,案件“死在商务部内部”,部门调查人员因此转而向 FBI 推进。由于出口管制违规通常由工业与安全局\(BIS\)自行处理,FBI 接手属于罕见渠道,这意味着涉事企业和个人面临的执法风险并未消失,只是可能从商务部内部程序转向 FBI 调查;相关各方不应默认商务部内部程序仍按常规运作。该报道援引匿名信源,具体影响范围仍需进一步核实。

**「社区讨论」** 评论者 jjcm 认为，报道中被引用的“总共有 50 或 60 项调查”一说表明这是系统性问题而非孤立事件，并补充称：卢特尼克出任商务部长前曾担任 Cantor Fitzgerald 董事长，该公司在 2025 年申报持有 350 万股英伟达股票，他卸任后现任董事长为其子布兰登·卢特尼克——这些持股细节出自评论者转述，未经独立核实。其他评论分歧明显：有人质疑限制中国获取芯片的实际意义，认为中国的开源模型远不及美国水平；也有人认为芯片应作为战略资产受到更严密的管控。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Howard_Lutnick">Howard Lutnick - Wikipedia</a></li>
<li><a href="https://backchannelnews.beehiiv.com/p/the-ceo-fell-over-an-alleged-affair-congress-asks-if-lutnicks-sons-made-money">Congress Asks if Lutnick &#x27;s Sons Profited Off Nvidia Cleanup</a></li>
<li><a href="https://flashnewsdaily.live/article/lutnick-probe-democrats-question-commerce-chief-over-nvidia-scandal">Lutnick Probe Over Nvidia Scandal and Cantor Fitzgerald | FlashNews</a></li>
<li><a href="https://www.cbsnews.com/news/lutnick-commerce-nvidia-chip-smuggling-cases-fbi/">Lutnick, deputies impeded probes into Nvidia chip smuggling ...</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/lutnick-meddled-nvidia-probes-much-191232112.html?fr=sycsrp_catchall">Lutnick Meddled in Nvidia Probes So Much That His Deputies ...</a></li>
<li><a href="https://aiweekly.co/alerts/lutnick-aides-stalled-50-60-nvidia-smuggling-probes-cbs-says">Lutnick aides stalled 50-60 Nvidia smuggling probes, CBS says</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#export-controls`, `#semiconductors`, `#government-policy`, `#ai-hardware`

---

<a id="item-tech-news-7"></a>
### [天问二号成功完成小行星 2016HO3 首次采样](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 7.0/10

据环球时报援引国家航天局确认的消息，天问二号探测器于周六首次完成对近地小行星 2016HO3 的采样：探测器从距小行星表面 30 米处自主对准采样区并垂直下降，于 11 时 59 分触地，采样结束后顺利升空。2016HO3 是迄今被采样探测的最小天体；自 2026 年 7 月 1 日与它交会以来，天问二号已获取该小行星的高分辨率图像、光谱和热辐射数据。探测器计划在 2027 年 4 月启程返回地球之前，继续开展采样和科学探测。

telegram · zaihuapd · 12月6日 07:39

**「任务背景」** 天问二号是中国首个小行星采样返回任务，于 2025 年 5 月 29 日发射，计划在为期约十年的探测中完成两大目标：采集近地小行星 2016HO3 的样本，并探访比火星更远的主带彗星 311P。为此，探测器经过约 400 天、约 10 亿公里的星际飞行，于 2026 年 7 月初与 2016HO3 交会，随后在不同高度对这颗小行星开展科学观测，获取了高分辨率图像、光谱和热辐射等关键数据。

**「样本返航时间与工程意义」** 对行星科学研究者而言，关键影响是样本的可得时间：样本需待探测器按计划于 2027 年 4 月启程返航后才能进入实验室，届时可首次对这颗直径约 27.4 米、每 28 分钟自转一周的最小采样目标开展实物成分分析，并检验其起源问题——包括这颗被称为

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnsa.gov.cn/english/n6465652/n6465653/c10820726/content.html">China&#x27;s Tianwen 2 probe retrieves samples from asteroid</a></li>
<li><a href="http://english.scio.gov.cn/chinavoices/2026-12/06/content_118802434.html">China&#x27;s Tianwen-2 probe conducts first asteroid sampling</a></li>
<li><a href="https://en.wikipedia.org/wiki/469219_Kamo%CA%BBoalewa">469219 Kamoʻoalewa - Wikipedia</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1375665.shtml">China&#x27;s Tianwen-2 probe successfully conducts first asteroid ...</a></li>
<li><a href="https://openthemagazine.com/world/chinas-tianwen-2-reveals-mysterious-second-moon-near-earth">Kamo &#x27; oalewa : Is Earth&#x27;s Quasi-Moon Actually a Piece of Moon?</a></li>

</ul>
</details>

**标签**: `#space exploration`, `#asteroid sample return`, `#Tianwen-2`, `#aerospace`, `#China`

---

<a id="item-tech-news-8"></a>
### [谷歌 DeepMind 开源 Formal Papers，Lean 4 形式化近 2.8 万篇论文](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

据 12 月 7 日 Telegram 渠道转载的消息，谷歌 DeepMind 已在 GitHub 开源 Formal Papers 项目，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，共 43 个仓库，初始版本覆盖近 2.8 万篇论文。其中 1,109 篇论文被标注为“关键结论被证伪”，这直接涉及相应论文的作者与引用者；不过 DeepMind 同时预计这批标注本身可能含有错误，因为形式化后的定理表述可能偏离原论文的主张。需要说明的是，该消息为未附官方公告的二手转载，项目是否实际上线以及上述数字均需访问 google-deepmind/formal-papers 仓库本身加以核实。

telegram · zaihuapd · 12月7日 00:19

**「Lean 4 与论文形式化」** Lean 4 是一门将编程语言与定理证明器结合起来的证明助手，其内核会像检查程序一样核验证明，只有每个推理步骤都符合形式规则时才判定通过；所谓“形式化”，就是把论文中的定义、定理与证明翻译成 Lean 4 代码并交由机器验证，本次被形式化的论文以 arXiv 来源为主。正确理解“关键结论被证伪”这一说法还需要 GitHub 仓库说明中的提示：各论文 README 记录的是把非正式表述翻译为 Lean 4 时遇到的差异，这些差异常源于省略的既有惯例、隐含的定义域假设或 AI 的翻译失误，不应被解读为断言原论文本身有错。

**「引用相关论文前可先核查标记与警告」** 对数学与计算机领域的研究者，这套机器校验库最直接的用途是文献引用前的可靠性核查：配套网页图谱支持检索论文并显示公理标签与错误警告，被标注“关键结论被证伪”的 1,109 篇论文的引用者应先核对其形式化条目再决定是否引用。同时需注意，Lean 4 内核检查只保证形式化命题本身成立，而 DeepMind 提示部分定理表述可能偏离原论文，因此通过内核校验并不等于原论文结论无误。对 Lean 4 开发者而言，随库发布的 PaperLib 提供可复用的定义、结构与定理，可直接作为后续形式化项目的共享基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers/tree/main/">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://vibemathlab.com/news/deepmind-formal-papers-lean-library-2026-12">DeepMind formal-papers: AI Lean formalizations of 28,000 papers</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google- deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://temavorobey.com/articles/google-deepmind-formal-papers-arhiv-statey-v-lean-4">Google DeepMind Formal Papers : 24 205 статей... | temavorobey</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#Google DeepMind`, `#AI for mathematics`, `#open source`

---

<a id="item-tech-news-9"></a>
### [古尔曼称苹果内部讨论打造 AI 智能体应用商店](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

彭博社记者马克·古尔曼 12 月 6 日报道称，苹果正在内部讨论为 AI 智能体打造专门的应用商店，目前仍属未经证实的传闻和内部构想，并非官方发布的功能。其中一种设想是：用户下载 iPhone 应用时自动附带安装配套智能体，类似现有应用可捆绑 iMessage 扩展的做法。报道称 iOS 27 已内置隐藏机制，可在安装应用时添加“Ask ChatGPT”之类的 Siri 扩展，苹果能通过配置更新远程封禁这些扩展，而目前白名单中仅有 ChatGPT。古尔曼认为，将智能体与应用捆绑能让苹果保留现有 App Store 商业模式——他估计该业务年收入超过 200 亿美元，若交互方式脱离传统应用，部分收入可能受到影响。

telegram · zaihuapd · 12月7日 02:01

**「背景」** 苹果现行的 App Store 机制本就允许应用捆绑扩展（例如随主应用一并安装的 iMessage 扩展），报告中的设想正是把这种“应用附带扩展”的模式延伸到 AI 智能体上。iOS 27 中的相关迹象早有铺垫：2026 年 3 月就有报道称，iOS 27 将让 Siri 以“智能体”（Agents）和“扩展”（Extensions）的形式覆盖 iPhone、iPad 与 Mac，如今披露的隐藏安装机制可视为这一方向的延续与具体化。

**「对开发者与用户的潜在影响」** 若古尔曼报道的机制随 iOS 27 落地，AI 智能体在 iPhone 上的分发将被纳入苹果现有 App Store 的审核与商业模式：据报告，隐藏机制的白名单目前仅含 ChatGPT，其他智能体厂商需获苹果批准才能随应用安装，且已安装的扩展仍可能被苹果通过配置更新远程封禁。开发者若计划提供 Siri 扩展或智能体，需跟踪白名单与远程管控规则的变化；用户则可能在下载应用时被自动附带「Ask ChatGPT」类扩展，并面临其被远程撤销的可能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.macobserver.com/news/ios-27-leak-shows-siri-agents-and-extensions-across-iphone-ipad-mac/">iOS 27 Leak Shows Siri ‘Agents’ and ‘Extensions’ Across ...</a></li>

</ul>
</details>

**标签**: `#apple`, `#ai-agents`, `#app-store`, `#ios`, `#platform-strategy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [梅赛德斯-奔驰与劳方达成初步协议：保留德国全部工厂，员工每周无偿多工作 2.5 小时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，将保留德国全部工厂，员工则放弃每周 35 小时工作制，改为每周无偿多工作 2.5 小时且不加薪。双方联合声明称，公司将向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前，奔驰与工会围绕人力成本和德国本土生产前景僵持数月，谈判期间爆发过警告性罢工（即工会组织的短期停工施压行动），管理层也曾一度将关闭部分德国工厂摆上谈判桌。这一僵局的背景是德国本土制造成本高企，公司此前已警告德国生产基地的竞争力正在下降。

**「对员工与行业的影响」** 该协议保住了奔驰德国员工的岗位，代价是每周无偿延长工作时间；而在同一行业，大众仍在推进裁员与关厂计划——拟到 2030 年裁员至多 10 万人，并考虑关闭四家德国工厂。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes-Benz to End 35-Hour Week, Invest €7 Billion to Keep ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/mercedes-benz-unions-agree-deal-170344684.html?fr=sycsrp_catchall">Mercedes-Benz and unions agree deal to keep German plants open</a></li>
<li><a href="https://www.detroitnews.com/story/business/autos/foreign/2026/12/05/mercedes-benz-reaches-labor-deal-in-germany-after-strikes/93102504007/">Mercedes-Benz reaches labor deal in Germany after strikes</a></li>
<li><a href="https://www.dw.com/en/mercedes-vw-investment-cuts-test-germanys-auto-future/a-79946928">Mercedes, VW investment cuts test Germany&#x27;s auto future</a></li>
<li><a href="https://www.ex1000.com/en/news/1763">German Auto Association Urges Opening Domestic Plants to Chinese...</a></li>

</ul>
</details>

**标签**: `#Mercedes-Benz`, `#labor agreement`, `#German auto industry`, `#manufacturing investment`, `#working hours`

---