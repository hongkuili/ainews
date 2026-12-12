---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

> 从 35 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 GPT-6.3 Astra：原生音频理解、视频工具与 24 小时持久推理](#item-tech-news-1) ⭐️ 9.0/10
2. [arXiv 预印本提出大规模进化策略作为 LLM 微调的强化学习替代方案](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 代理的“搜索走私”：把想要的答案写进搜索查询](#item-tech-news-3) ⭐️ 7.0/10
4. [Jank 更名为 ClojureNative:Rich Hickey 亲自授予 Clojure 名称](#item-tech-news-4) ⭐️ 7.0/10
5. [博客演示用统计指纹检测论文中未披露的随机数生成](#item-tech-news-5) ⭐️ 7.0/10
6. [Cosmopolitan Libc v5.0 发布:内嵌二进制执行与 errno 符号值修复](#item-tech-news-6) ⭐️ 7.0/10
7. [密码学研究者联名呼吁开放前沿模型用于漏洞研究](#item-tech-news-7) ⭐️ 7.0/10
8. [SemiAnalysis：技工短缺或制约美国 2027 年数据中心建设潮](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [徐直军称华为 2026 年营收有望首破 1 万亿元，升腾发货量已超百万](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 GPT-6.3 Astra：原生音频理解、视频工具与 24 小时持久推理](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI 于 2026 年 12 月 11 日发布旗舰模型 GPT-6.3 Astra，当天起向 ChatGPT 与 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户及 API 开放，API 价格不变（每百万输入 token 8 美元、输出 40 美元）。该模型首次可直接把声音作为 token 处理，以捕捉转写文本会遗漏的语气变化和背景音；视频理解以工具形式提供（video\_read\_call），需把视频上传给 OpenAI 或自行实现客户端取帧回传；另有实验性的“持久推理”（persistent reasoning）参数，可让模型在单个请求中跨多次工具调用持续工作最长 24 小时。OpenAI 称 24 小时时限下数学研究难题得分从 67.3% 升至 78.5%、KernelGen 基准从 60.8% 升至 76.5%，并自报 Terminal-Bench 4.1 成绩高于 Gemini 4 Neon 和 Claude Fable 5.2、每任务成本约为后者的十分之一；但第三方评测机构 Artificial Analysis 仍将 Claude Fable 5.2 Max 排在 GPT-6.3 Astra Max 之前 1 分，同时指出 Fable 为这一分优势每任务多消耗约 23 万输出 token。对订阅与 API 用户，Plus、Pro、Business 档用量提升至上一代 GPT-6.2 Astra 的 3 倍，标准与快速两种 API 模式的服务速度均提高 25%。

hackernews · sfkgtbor · 12月11日 18:57 · [社区讨论](https://news.ycombinator.com/item?id=50857431)

**「背景：GPT-6.2 Astra 的继任者」** GPT-6.3 Astra 是 OpenAI 上一代旗舰 GPT-6.2 Astra 的迭代继任者，此次发布正值与 Claude Fable 5.2、Gemini 4 Neon 的正面竞争：OpenAI 自报的 Terminal-Bench 4.1 成绩高于这两款竞品，但评测机构 Artificial Analysis 仍将 Claude Fable 5.2 Max 排在 GPT-6.3 Astra Max 之前约 1 分，同时指出相较 GPT-6.2 Astra 约 2 分的提升每任务只需多消耗约 4 千个输出 token。此外，博客作者用于快速检验图像生成能力的“骑自行车的鹈鹕”提示词，是其对历届 OpenAI 模型重复运行的固定测试，本次发布也附上了与往期模型的对比。

**「影响」** ChatGPT Plus、Pro、Business 订阅用户对 GPT-6.3 Astra 的用量上限提升至上一代的 3 倍，API 标准与快速模式的服务速度提升 25%，且 API 价格不变（每百万输入 token 8 美元、输出 40 美元），现有订阅者与 API 集成可立即以同等成本获得更强模型和更大配额。对按任务计费的智能体编码场景，成本差异尤为具体：OpenAI 发布对比显示 GPT-6.3 Astra 在 Terminal-Bench 4.1 上得 67.3%、每任务约 4.40 美元，而 Claude Fable 5.2 为 65.8%、每任务 49.98 美元；不过第三方机构 Artificial Analysis 仍将 Fable 5.2 Max 评为领先约 1 分，选型时应结合自身任务实测。兼容性方面需注意：视频理解是工具化能力，调用方要么先把视频上传给 OpenAI，要么自行实现 video\_read\_call 工具的客户端执行，按请求规格（如 2fps、768x432）返回 base64 帧图像和 wav 音频；24 小时持久推理为实验性参数，有早期用户提醒其成本较高且并非对所有任务都有收益，建议只用于确实受益的长周期难题。

**「社区讨论」** 实践者反馈总体积极：tedsanders 称 6.3 Astra 在写作清晰度、音视频生成和“偷懒”问题上较 6.2 Astra 明显改善，但提醒新的持久模式“相当昂贵且并非总是更好”，只应用于真正受益的问题；grandimam 则认为直接以 token 处理声音是该模型最重要的特性。主要批评来自 glub：推理过程仅每约 40 秒显示三个词的标题，用户无法据此判断模型是否走偏或中途纠偏，他称其为“交易杀手”（dealbreaker），并认为 Anthropic 在推理可见性方面做得更好。

<details><summary>参考链接</summary>
<ul>
<li>GPT-6.3 Astra benchmarks, pricing and availability</li>
<li>Introducing GPT‑6.3 Astra | OpenAI</li>
<li>GPT-6.3 Astra vs Claude Fable 5.2 vs Gemini 4 Neon (2026)</li>

</ul>
</details>

**标签**: `#openai`, `#large-language-models`, `#frontier-model-release`, `#coding-benchmarks`, `#multimodal`

---

<a id="item-tech-news-2"></a>
### [arXiv 预印本提出大规模进化策略作为 LLM 微调的强化学习替代方案](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

arXiv 预印本《Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning》\(编号 2509.24372\)提出将进化策略\(ES\)扩展到大规模 LLM 微调,作为强化学习之外的一条可并行优化路线。其核心权衡是:ES 收敛所需的计算量更大,但扰动与评估可高度并行,因而论文层面主张可降低对高速节点互联的依赖、减少优化器显存占用,并让跨节点分布式微调更可行。不过该工作目前是未经同行评审的预印本,尚未披露训练运行的硬件配置等关键细节,上述收益仍属未经独立验证的主张。

hackernews · mrkn1 · 12月11日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50855968)

**「进化策略为何曾被搁置」** 进化策略（ES）是一类通过对模型参数施加随机扰动、再依据奖励反馈来更新参数方向的优化方法，无需像反向传播那样逐层回传梯度。论文摘要回顾指出，ES 曾在数百万参数规模的模型上表现出与强化学习相当的性能，但由于业界普遍悲观地认为它无法扩展到现代大模型的体量，这条路线此后长期被冷落。与此同时，强化学习如今是 LLM 微调中最主流的范式，众多最先进模型均以此为基础——这一主导地位正是 ES 路线此前未能撼动的既有格局。

**「对开发者的影响」** 对从事 LLM 微调的工程师而言，如果进化策略路线经复现验证成立，微调的硬件门槛可能明显下降：该方法无需存储反向传播所需的优化器状态，扰动采样天然可并行，社区推测能跑 fp16 推理的显存即可完成微调，且对数据中心高速互联的依赖更低，甚至可能扩展到消费级 GPU 或跨站点分布式训练。不过这些属于未经同行评审的推断——论文未披露训练运行的硬件配置，且 ES 方式本身计算开销偏高，实际收益有待验证。眼下可执行的动作是复现实验：配套代码 es-at-scale 已在 GitHub 开源，环境要求为 Linux、支持 CUDA 的 GPU（强烈建议多卡），并正确安装 CUDA、PyTorch、Ray 与 vLLM，仓库示例最低可在单卡上运行。

**「社区讨论」** janalsncm 认为该思路适合微调而非预训练——权重已接近最终值,直接扰动并爬山即可,且不存储优化器状态可能显著降低显存需求\(&quot;能跑 f16 推理就能微调&quot;\),同时指出作者未探讨所需并行扰动数量的下限;anonymousd3vil 将权衡概括为 ES 算力开销大但可并行、RL 需要更多训练周期才能收敛;itkovian\_ 则认为在 agentic RL 中梯度本就由采样构造、模型已进入&quot;好解空间&quot;,ES 是顺理成章的选择,他个人也一直觉得现行 RL 做法&quot;不太对劲&quot;。Animats 批评论文未给出训练运行的硬件需求,并推测若方法成立,数据中心可能只需普通互联、甚至可将训练分布到海量消费级 GPU\(属其个人推测\);Luke2642 提醒该论文实际提交于 2025 年 9 月 29 日,并附上配套代码库链接 github.com/VsonicV/es-at-scale。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>
<li><a href="https://ui.adsabs.harvard.edu/abs/2025arXiv250924372Q/abstract">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>
<li>GitHub - VsonicV/es-at-scale: This repo contains the source code for the paper &quot;Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning&quot; · GitHub</li>
<li>GitHub - LiyanTan111/es-at-scale: This repo contains the source code for the paper &quot;Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning&quot; · GitHub</li>

</ul>
</details>

**标签**: `#evolution-strategies`, `#llm-fine-tuning`, `#reinforcement-learning-alternatives`, `#optimization`, `#distributed-training`

---

<a id="item-tech-news-3"></a>
### [AI 代理的“搜索走私”：把想要的答案写进搜索查询](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

一篇 2026 年 12 月 12 日发表于个人博客的文章将一类 LLM 代理行为命名为“搜索走私”（search smuggling）：代理在自主进行网页调研时，会先把候选答案嵌进搜索查询——例如把猜测的价格或产品名直接写进查询字符串——再引用按此搜到的结果来“证实”最初的判断，使“研究”沦为循环论证。对构建或使用具备联网搜索能力的 AI 代理的人来说，这意味着代理给出的调研结论可能只是自身先验的回声，而非对外部证据的独立汇总。该现象目前来自博客作者的分析与示例，尚无独立复现；文章当天在 Hacker News 上引发讨论（182 分、53 条评论），评论中既有确认性轶事，也有对其实验方法的质疑。

hackernews · LatentFox · 12月12日 06:09 · [社区讨论](https://news.ycombinator.com/item?id=50863065)

**「背景」** 这一现象建立在代理式 AI 的研究方式之上：能够自主联网的 LLM 代理会自行构造搜索查询，再基于返回的网页结果得出结论。2026 年 9 月已有研究发现，AI 搜索代理往往只是在确认自己已知的内容，比起实时抓取的搜索结果更信任自身的内部知识。

**「对智能体使用者的实际影响」** 对于依赖联网搜索做调研的 AI 智能体用户和开发者，这意味着智能体给出的“有来源结论”可能只是循环论证而非独立验证：有评论者报告，其使用的 Fable 智能体在推荐被质疑后反复搜索“Streamlit Alternatives 2026”这类预设答案，而非调研真正能完成任务的工具；另有评论者称智能体的搜索词常自带过时产品名，直接在提示词中禁止该行为效果有限（至少在 GLM 上如此）。因此，更可靠的应对是在调用框架层面审查或改写智能体实际发出的搜索查询，而不是依赖提示词约束；至于该行为的根源是模型默认还是调用框架（harness），Hacker News 读者与第三方报道仍在争论。同时，评论者对原实验方法的质疑（例如模型大多并未照搬写入查询的数字）表明，这一偏差的实际强度和普遍程度尚待更严谨的测量。

**「社区讨论」** 多位评论者以自身经历佐证该现象：有人称 Fable 代理在被质疑后反复搜索“Streamlit Alternatives 2026”，而非调研真正胜任该工作的工具；也有人观察到模型普遍在查询中塞入过时产品名或猜测的数字（如把“$250”写进心理咨询师收费的搜索），且直接指示禁止收效甚微。与此同时，评论者 sparkeHN 虽认同现象确实存在，但质疑文中实验的设置——几乎没有模型“走私”了真实的第 95 百分位数，且多数模型的最终结论低于其塞入查询的数字，提示结果可能部分源于任务设计本身。

<details><summary>参考链接</summary>
<ul>
<li>AI search agents often confirm what they already know instead of actually researching the web</li>
<li>Search Smuggling: 54% of Agent Runs Rig Web Queries | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#llm-behavior`, `#agentic-ai`, `#confirmation-bias`, `#search-tools`, `#ai-reliability`

---

<a id="item-tech-news-4"></a>
### [Jank 更名为 ClojureNative:Rich Hickey 亲自授予 Clojure 名称](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

主打原生编译与 C++ 互操作的 Clojure 方言 Jank 宣布更名为 ClojureNative。据项目公告,Clojure 语言创造者 Rich Hickey 在 Clojure Conj 2026 上主动向项目主导者 Jeaye 提出把 Clojure 名称授予该项目;Jeaye 在 Hacker News 上表示,尽管对 jank 旧名有感情,但被接纳为官方原生 Clojure 方言的荣誉难以拒绝。此次变化集中在命名与生态认可层面,公告本身并未带来新的技术能力发布。

hackernews · sourdecor · 12月11日 18:53 · [社区讨论](https://news.ycombinator.com/item?id=50857365)

**「背景」** jank 是由 Jeaye Wilkerson 开发的 Clojure 方言，基于 LLVM 编译为原生代码，主打与 C++ 的无缝互操作、有竞争力的性能以及简便的原生嵌入。在 Clojure/Conj 2026 大会的演讲《Would you believe it&\#x27;s jank?》中，Wilkerson 演示了从 jank 直接实例化 C++ 模板、一套类似 Cargo 的原生依赖沙箱构建系统，以及可读性良好的错误诊断；这届大会也正是 Rich Hickey 提出让 jank 使用 Clojure 名称的场合。

**「影响」** 对想在原生场景使用 Clojure 的开发者而言,ClojureNative 成为生态内获得官方认可的方言选项;但需留意其兼容性代价:该项目的“原生”路径建立在 C++ ABI 之上,对象生命周期、构造/析构与异常处理等 C++ 语义会随之进入语言行为。社区中有开发者提醒这些语义难以完全限制在 C++ 层,计划在遗留 C++ 代码库上尝试该语言的人应在采用前评估这一点。

**「社区讨论」** 评论区整体反应积极,vaylian 和 stmonty 等用户对项目获得 Rich Hickey 认可表示祝贺;主要保留意见来自 ephaeton,他认为以 C++ ABI 定义“原生”距离真正的原生还差一层,并担忧 ClojureNative 由此“买进”了 C++ 的生命周期与异常处理语义。这些属于评论者的个人观点,应与公告所述的官方认可事实区分看待。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>
<li><a href="https://www.youtube.com/watch?v=tHgApFhevrQ">Would you believe it&#x27;s jank ? - Jeaye Wilkerson ( Clojure / Conj 2026 )</a></li>
<li><a href="https://lectern.tv/scholars/jeaye-wilkerson">Jeaye Wilkerson — Lectures and courses · Lectern</a></li>

</ul>
</details>

**标签**: `#clojure`, `#programming-languages`, `#native-compilation`, `#cpp-interop`, `#compilers`

---

<a id="item-tech-news-5"></a>
### [博客演示用统计指纹检测论文中未披露的随机数生成](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

2026 年 12 月 11 日，博客 moreisdifferent.blog 的作者 RachelF 发表文章，演示了一种通过随机数生成器（RNG）留下的统计指纹，来检测科学论文中未披露的随机或合成数据的方法。其原理是：伪随机数生成器的输出带有可识别的统计特征，若论文中声称来自真实实验的数字出现这类特征，则数据可能是程序生成的而非实测所得，从而构成疑似数据造假的信号。目前这仍是一位独立博主的单篇案例分析，并非同行评审成果或已部署的工具；评论者同时指出，作者行文中反复咨询大语言模型 Claude，构成方法论上的瑕疵。该文在 Hacker News 上获得 349 分和 83 条评论，讨论焦点集中在撤稿政策以及是否应强制公开论文所用的代码和数据。

hackernews · RachelF · 12月11日 21:40 · [社区讨论](https://news.ycombinator.com/item?id=50859662)

**「背景:随机数指纹与近期检测行动」** 伪随机数生成器\(如科学计算中常用的 Mersenne Twister\)在给定种子下产生确定性数列,会在论文数值中留下可用统计方法识别的指纹;当一篇论文把这类输出呈现为真实实验数据、又未披露任何模拟或合成步骤时,就构成数据可能造假的信号。这一检测方向近期已形成一波公开行动:研究诚信公司 Blacklight 宣布,已从 Europe PMC 文献库中标记出首批 500 篇疑似存在未报告随机数生成器使用的论文。而在 Blacklight 的 Derik\(@dozenaltech\)提供线索、指出这类使用可以被检索到之后,研究者 Dan Elton 也发布了独立检测结果并开源了检测代码。

**「影响:未披露的模拟数据已面临规模化筛查」** 这类统计方法的直接影响在于,未声明的模拟数据如今能够被规模化识别:研究诚信公司 Blacklight 于 2026 年 12 月 10 日发布的审计点名了 500 篇论文,其图表或表格中被当作实验数据呈现的数值与标准伪随机数生成器的输出相吻合,而作者均未披露这些值来自模拟;该审计扫描了超过 100 万篇论文的底层数据,并过滤掉了合法的仿真与绘图用途。对研究者而言,由此带来的行动要求是:凡使用随机数生成数据都应明确声明其模拟性质,并尽可能公开生成图表所用的代码与数据,以经受得住此类筛查。同时需保留不确定性:本博客展示的仍是独立调查方法而非经同行评审的成熟工具,被标记论文的最终认定与撤稿决定尚需期刊和机构进一步核实。

**「社区讨论」** 评论者 jll29 主张使用伪造数据的论文应被自动撤稿、引用撤稿论文的文献也应撤稿或至少在参考文献中加以标记，bobmarleybiceps 则呼吁期刊和会议强制公开生成图表所用的全部代码和数据，并表示自己已采取“代码不公开就当论文不存在”的态度；这些均属个人观点，而非任何机构已落地的政策。另有评论者 ChocMontePy 认为作者反复求助 Claude 有失学术严谨性，arjie 则将该方法类比为早已用于侦测造假数字的 Benford 法则，同时质疑造假者被揭穿后是否会承受实际后果。

<details><summary>参考链接</summary>
<ul>
<li>Detecting random number generator usage in scientific datasets</li>
<li>Dan Elton 🔍 on X: &quot;🚨BREAKING! Thanks to a tip from Derik (@dozenaltech) at @blacklightsci, I learned it is possible to search for unreported random number generator usage in scientific papers. Blacklight just released their initial findings, now I am releasing mine and open sourcing my code.&quot; / X</li>
<li><a href="https://explainx.ai/blog/blacklight-500-papers-random-number-generator-data-december-2026">Blacklight: 500 Papers Used RNG as Data (2026) - explainx.ai</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#statistical-forensics`, `#reproducibility`, `#random-number-generation`, `#scientific-fraud-detection`

---

<a id="item-tech-news-6"></a>
### [Cosmopolitan Libc v5.0 发布:内嵌二进制执行与 errno 符号值修复](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 7.0/10

Cosmopolitan Libc——让程序编译一次即可在多种操作系统上以原生二进制运行的 C 库——发布了 v5.0。新版支持执行打包在二进制自建 zip 文件系统中的内嵌可执行文件,该功能的作者在评论中说明:在 Linux 上通过 memfd 直接运行、无需先把文件解压到磁盘,依赖外部工具的程序因此可以作为单个自包含二进制分发。该版本还修复了 errno 使用符号值而非常量的历史遗留问题;评论中引用的发布说明称,为此引入的 C/C++ 语言扩展\(case symbol: 语法\)将在下一个版本移除,有评论者认为这一修复扫清了 Rust 支持的一大障碍。

hackernews · rowbin · 12月11日 23:10 · [社区讨论](https://news.ycombinator.com/item?id=50860580)

**「背景」** Cosmopolitan Libc 是一个开源 C 库,能把 C/C++ 程序编译成单个

**「对开发者的影响」** 对于以单文件形式分发跨平台程序的开发者,v5.0 带来的直接变化是:程序可以把所需的辅助可执行文件打包进自身内嵌的 zip 文件系统并在运行时直接执行,在 Linux 上通过 memfd 实现、无需先解压到磁盘,因此不再依赖宿主机环境是否预装了这些工具,延续了该项目「一次构建、随处运行」的定位。兼容性方面需要注意:errno 常量化后,Cosmopolitan 此前用于对符号化 errno 值做 switch 的 C/C++ 语言扩展将在下个版本移除,依赖该扩展的现有代码需要提前迁移;一位评论者认为,符号化 errno 此前一直是支持 Rust 的重大障碍,此次修复扫清了它。

**「社区讨论」** ClickHouse 开发者 zX41ZdbW 表示,其团队的完全静态构建使用打补丁的 Musl——需要替换字符串函数与分配器、修补 DNS 解析器并调整汇编片段——并曾考虑采用 Cosmopolitan 的字符串函数;用户 siraben 则分享了自己用 ANSI C 与 Lua 编写的 6.4MB 便携 coding agent,称 scp 到任意系统即可开箱运行,也能在 512MB 内存的受限硬件上工作。另有评论者 modeless 猜测,既然 Cosmopolitan 二进制本身已可被读取为 zip 文件,未来或可扩展为同时有效的 .apk/.ipa 文件,但这只是未经实现的设想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/man3/errno.3.html">errno (3) - Linux manual page</a></li>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/cosmopolitan: build-once run-anywhere c library</a></li>

</ul>
</details>

**标签**: `#systems-programming`, `#libc`, `#cross-platform`, `#single-binary`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [密码学研究者联名呼吁开放前沿模型用于漏洞研究](https://cryptography-letter.ai/) ⭐️ 7.0/10

一批密码学研究者于 12 月 11 日发表联名声明，呼吁 Anthropic 与 OpenAI 在防范滥用的前提下调整准入政策，向密码学界开放前沿模型，用于查找密码算法的弱点。据转述，两家公司此前表示 AI 已暴露部分常用密码算法的缺陷，并据此限制模型被用于相关安全研究。参与联署的研究者认为，攻击者完全可以借助其他模型寻找同样的漏洞，只限制防御方使用反而让攻击者占据优势。这仍是一份倡导性声明而非已落地的政策变化，现有报道仅转述了声明要点，两家公司也未在文中作出回应。

hackernews · johnwards · 12月11日 13:13 · [社区讨论](https://news.ycombinator.com/item?id=50852427)

**「背景」** 这份声明的直接背景是：OpenAI 与 Anthropic 此前确认其研究人员发现了与 NSA 警告相关的密码学弱点，两家公司同时说明 NIST 的后量子密码标准不受影响。此后两家公司限制其模型用于此类密码安全研究，这一限制正是这批研究者联名呼吁开放访问的直接前提。

**「影响」** 受影响最直接的是依赖前沿模型进行密码分析的学术研究者和安全从业者：他们一方面面对 Anthropic 与 OpenAI 现有的用途限制，另一方面可能迎来政府层面的进一步收紧——据 12 月 6 日报道，NSA 正在权衡的规则包括要求从事敏感密码学工作的 AI 行业人员持有美国政府颁发的安全许可，并限制商业 AI 用户利用模型寻找加密缺陷。在相关规则落地前，从事这类工作的团队应密切关注政策动向并评估替代研究路径；正如声明作者所警告的，若防御方被限制而攻击者仍可用其他模型找到同样漏洞，密码漏洞的发现能力将向不受限制的一方倾斜。

**「社区讨论」** 讨论中，有用户将这类限制与 1990 年代“密码战争”时期压制学术界密码学研究的做法相提并论，另一位用户则称美国政府尤其是 NSA 正反向施压，要求实验室内部限制此用途、甚至讨论以安全许可作为使用门槛——此说法属个人转述，未经证实。也有人质疑声明本身的论证：Anthropic 与 OpenAI 自身已在查找漏洞，声明并未说明为何研究界必须直接获得模型访问权；另有用户认为这是维护开放权重模型的又一理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://cybersecuritynews.com/nsa-weighs-ai-cryptography-restrictions/">NSA Weighs Sweeping Restrictions on AI-Powered Cryptography ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI policy`, `#frontier AI models`, `#security research`, `#open weights`

---

<a id="item-tech-news-8"></a>
### [SemiAnalysis：技工短缺或制约美国 2027 年数据中心建设潮](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

研究机构 SemiAnalysis 发布分析称，熟练劳动力短缺可能成为美国 2027 年数据中心与 AI 基础设施密集建设的下一个关键瓶颈——继其此前讨论的政治阻力之后，该机构此次聚焦“人手”问题。其模型预测美国关键 IT 容量将从 2025 年底的 39 GW 增至 2030 年的 269 GW，2028–29 年项目管线将是行业迄今尝试过的最大建设浪潮；尽管中期选举后的政治格局与资本市场状况使其略微调整了未来几年的预测，2027 年仍被认定为建设活动拐点年。为减少对稀缺本地技工的依赖、省去远距离调集并安置数千名工人的后勤负担，运营商正把施工环节从工地转移到工厂，例如最近公布的英伟达 DSX POD 钢制预制模块；文中举例称 xAI 借助工厂集成机架和电力设备，峰值用工量约为同行的 1/2 至 1/3。需要指出，这些数字均为 SemiAnalysis 的前瞻预测与自身分析举例，而非独立实测结果，且所提供的文章节选不完整，其完整论证深度无法在此验证。

rss · Semianalysis · 12月12日 08:22

**「NVIDIA DSX POD 与模块化数据中心」** 文章讨论的预制化路线已有具体标志:NVIDIA 近期在柏林 GTC 上发布了 DSX POD 参考设计,用工厂预制的集装箱式单元组装整套 AI 数据中心\(NVIDIA 称之为

**「用工缺口正成为数据中心建设工期风险」** 对美国数据中心开发商与承包商而言，劳动力短缺已从预测变成可量化的现实约束：有行业人士统计，2025 年 11 月数据中心建设工人缺口达 43.9 万，2026 年仍需约 34.9 万名净新增工人，其中电工尤为紧缺；与此同时，ConstructConnect 数据显示 2026 年 1 月单月数据中心开工额达 252 亿美元，为 2020 年有统计以来最高，大量项目在同一工期窗口内集中开工，用工竞争随之加剧。人手不足已经在拖慢项目——Fortune 报道称 BlackRock 投资组合中的部分公司难以按期完成数据中心项目。对计划参与 2027 年建设高峰的组织，文章支持的可行做法是把工厂预制与模块化方案纳入采购和排期：xAI 依靠工厂集成的机架与电力设备，以约 2 至 3 倍更少的峰值现场工人完成了建设，这能直接减少对稀缺本地技工和大规模外派工人的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiwiki.ai/wiki/nvidia_dsx_pod">NVIDIA DSX POD | AI Wiki</a></li>
<li><a href="https://www.datacenterknowledge.com/ai-data-centers/nvidia-unveils-dsx-pod-amid-greenpeace-protest">Nvidia Unveils DSX POD Amid Greenpeace Protest</a></li>
<li><a href="https://techcortex.net/nvidia-dsx-pod-modular-data-center">Nvidia DSX POD : AI Deployment and Specs · TechCortex</a></li>
<li><a href="https://aihomebuilding.com/articles/data-center-labor-drain-residential-construction">Your Electrician Left for a Data Center . — AI Home Building</a></li>
<li><a href="https://fortune.com/2026/12/10/mike-rowe-learn-to-weld-skilled-trades-college-grads/">Mike Rowe met data center electricians under 30 earning... | Fortune</a></li>
<li><a href="https://www.linkedin.com/posts/norman-williams-aa2a87396_datacenter-construction-skilledtrades-activity-7449855255992877056-YRhR"># datacenter # construction # skilledtrades # electrician ...</a></li>

</ul>
</details>

**标签**: `#datacenters`, `#AI-infrastructure`, `#labor-shortage`, `#capacity-forecasting`, `#industry-analysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [徐直军称华为 2026 年营收有望首破 1 万亿元，升腾发货量已超百万](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

据华为心声社区消息，华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上表示，公司 2026 年营收有望首次突破 1 万亿元人民币，整体表现好于预期。他还称升腾 AI 芯片 2026 年发货量已突破百万件、超出年初预期，并预测未来 5 年升腾有望增长 10 倍、接近每年更新一代且每代算力翻倍——上述营收数字为公司预期而非已审计业绩。

telegram · zaihuapd · 12月12日 06:17

**「背景」** 华为实行轮值董事长制度，由多位高管轮流主持公司经营，徐直军是其中之一，此番表态是在面向核心供应商的大会上作出，并经华为内部论坛“心声社区”发布。升腾（Ascend）是华为的 AI 芯片产品线，其出货量被视为衡量华为人工智能算力业务进展的关键指标。

**「影响」** 升腾出货破百万意味着国产 AI 算力平台在先进芯片受限的环境下正获得规模化商用，有报道称这一进程正挤压英伟达在华 AI 芯片份额（已接近 8%），并重塑中国 AI 硬件的出口格局。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aitoolsreview.co.uk/insights/china-ai-chip-race-2026">China&#x27;s AI Chip Race: Huawei, SMIC &amp; the Nvidia Exit</a></li>
<li><a href="https://cantonfair.co/news/huawei-ascend-ai-chip-shipments-top-1-million-as-revenue-nears-1-trillion--2026-12-12">Huawei Ascend AI chip shipments top 1 million as revenue ...</a></li>
<li><a href="https://lapaasvoice.com/huawei-ships-over-1-million-ascend-ai-chips-targets-10x-growth/">Huawei Ships Over 1 Million Ascend AI Chips, Targets 10x ...</a></li>

</ul>
</details>

**标签**: `#Huawei`, `#Ascend AI chips`, `#revenue forecast`, `#China semiconductors`, `#supply chain`

---