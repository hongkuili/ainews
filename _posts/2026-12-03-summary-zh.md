---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [MiniMax 发布开放权重、原生多模态 MoE 模型 M4](#item-tech-news-1) ⭐️ 9.0/10
2. [Sebastian Raschka 分析:开源权重模型离前沿闭源模型有多远?](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 宣布 2027 年前全面转向后量子加密](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenEuroLLM 全开源发布 9B 模型 Prelude，训练数据与代码一并公开](#item-tech-news-4) ⭐️ 7.0/10
5. [NixOS 26.11 发布:声明式发行版的半年例行更新](#item-tech-news-5) ⭐️ 7.0/10
6. [Tailscale v1.106 为 WireGuard 组网加入后量子密钥交换](#item-tech-news-6) ⭐️ 7.0/10
7. [八家科技公司联合敦促加密系统尽快迁移至后量子密码标准](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-8) ⭐️ 7.0/10
9. [AI 伴侣应用 Alien Chat 案二审宣判：罪名改为制作、传播淫秽物品牟利罪](#item-tech-news-9) ⭐️ 7.0/10
10. [工信部拟强制国标：人形机器人不得诱导情感依赖](#item-tech-news-10) ⭐️ 7.0/10
11. [深度求索发布风险管理政策摘要，权重开源设 L1 至 L3 三档](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [机器人初创公司 Foundation CEO 因 460 万美元贷款纠纷解雇联合创始人](#item-finance-news-1) ⭐️ 7.0/10
2. [美国 CFTC 拟议新规,收紧预测市场激励计划与营销宣传](#item-finance-news-2) ⭐️ 7.0/10
3. [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元比特币抵押贷款](#item-finance-news-3) ⭐️ 7.0/10
4. [二手平台按新规向税务部门报送卖家收入 律师称报送不等于纳税](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax 发布开放权重、原生多模态 MoE 模型 M4](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 9.0/10

MiniMax 发布了开放权重、原生多模态的混合专家（MoE）模型 M4，权重与一份详尽度很高的技术报告已公开（报告涵盖强化学习训练细节），开发者可通过 OpenRouter 调用，模型提供 low 到 max 多档推理强度。MiniMax 在博客中宣称 M4 完全运行在华为 950DT 与 T-Head 的 Zhenwu M890 SuperNode 等国产芯片上，并给出一个引人注目的对比：在 100 TPS 输出速度下，M4 部署于华为 950DT 的吞吐量达到 Kimi K3.1 部署于 NVIDIA 最先进 GB300 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为其 13%——该芯片效率数据为厂商自述，目前尚无独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景：MoE 架构与开放权重意味着什么」** 混合专家（Mixture-of-Experts，MoE）架构是理解这次发布的关键前提：据 MiniMax 官方博客和 GitHub 技术报告，MiniMax-M4 的总参数量为 2.74 万亿，但每个 token 仅激活 660 亿参数，同时支持 100 万 token 的上下文窗口——这种“总参数量大、单次激活量小”的设计旨在以更低的每 token 计算成本获得更大的模型容量。“开放权重”（open-weight）则意味着模型权重可公开获取并自行部署，与只能通过闭源 API 调用的模型相对。根据 OpenRouter 的模型页面，该模型于 2026 年 12 月 3 日发布，定位为 MiniMax 的旗舰开放权重多模态推理模型。

**「国产芯片部署路径与迁移验证建议」** 对于自托管开源权重模型的团队，M4 提供了一条不依赖 NVIDIA 硬件的高吞吐部署路径：MiniMax 称其架构通过专有内存卸载技术降低了对高带宽内存的依赖，M4 在华为升腾 950DT 上实现单芯片 1,589 tokens/秒的输出速度，并称在 100 TPS 输出速度下吞吐量达到 Kimi K3.1 在 NVIDIA GB300 上的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为其 13%。这些性能数据均来自厂商，目前尚无独立测试佐证；加之社区用户反映此前的 M2/M3 曾存在过度拟合基准测试、实际使用不及预期的问题，计划迁移到 M4 的团队应先在自身真实工作负载上实测效果，再决定是否切换。

**「社区讨论」** 评论区最有价值的分歧来自实际使用体验：ianlevesque 以自身经验警告 MiniMax 此前的 M2 和 M3 曾严重过拟合基准测试、真实编码能力不及 Kimi K2.7 与 K3/3.1，因此建议对 M4 先持谨慎态度；而 simonw 通过 OpenRouter 实测后认为 low 至 max 各档推理强度表现都不错（唯 high 档消耗的推理 token 反而多于 xhigh，且 OpenRouter 在未指定时默认使用 max 档）。另有评论对华为 950DT 的推理成本效率表示惊讶并认为国产芯片可能改变服务经济性，但这一 3 倍吞吐对比仅出自 MiniMax 自己的博客数字，属于未经独立验证的厂商说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing &amp; Providers | OpenRouter</a></li>
<li><a href="https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips">MiniMax unveils 2.74T M4 model built for Huawei Ascend chips</a></li>
<li><a href="https://tilt.now/news/story/2026-12-03-minimax-m4-matches-nvidia-based-ai-performance-using-huawei-4y5ui862voqirx9folkt70ay1">MiniMax M4 Matches Nvidia-Based AI Performance Using Huawei ...</a></li>
<li><a href="https://x.com/G2AIStack/status/2128520883870568641">G2AI on X: &quot;MiniMax M4：@MiniMax_AI Congrats! M4 can make full .....</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#mixture-of-experts`, `#multimodal-models`, `#ai-chips`, `#reinforcement-learning`

---

<a id="item-tech-news-2"></a>
### [Sebastian Raschka 分析:开源权重模型离前沿闭源模型有多远?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

知名机器学习作者 Sebastian Raschka 在其个人博客发表分析文章《How Far Behind Are Open-Weight Models?》,评估开源权重语言模型落后于前沿闭源模型的程度,这一议题直接关系到开发者与企业在开源和闭源模型之间的技术选型。该文于 2026 年 12 月 3 日登上 Hacker News,获得 396 分和 323 条评论,讨论围绕基准对比方法、蒸馏与开源生态,以及较便宜或较旧模型在实际任务中是否已经够用展开。需要说明的是,这是一篇个人分析而非新发布的基准测试数据,文中对差距的判断属于作者基于公开信息的评估结论。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景:开放权重模型与闭源前沿」** 开放权重模型\(open-weight models\)指权重可公开下载、能自行部署的大语言模型,而最强的闭源“前沿”模型只能通过 API 访问;开放模型通常被认为能力不及最好的闭源模型,但差距究竟有多大、如何随时间变化,此前一直缺少系统的量化比较。Raschka 的博客在 2026 年间持续跟进开放权重发布,例如曾专门点评 Amazon Ergo 开放权重版本的基准排名与架构\(包括滑动窗口注意力和平方 ReLU 专家\),这篇新文章正是要为“到底落后多少”这一此前多靠直觉的判断补上数字依据。

**「实际影响」** 对依赖大模型的开发者和组织，实际影响主要体现在选型与成本上，而非追赶竞赛本身：评论者报告在合适的防护措施下，较旧的开源权重模型足以完成许多具体任务，一位用户称经美国服务商使用 DeepSeek Flash 1017 并命中缓存时可达到每美元约 1 亿 token、月支出约 7 美元，因而无需为前沿闭源模型付费（属个人经验，非系统测量）。可行的应对是按自身工作负载实测并分层路由任务，把重负载工作交给更强的模型，而不是依赖基准分数排名选型。需要持续关注的隐患是：METR 于 2026 年 11 月 20 日报告公开前沿模型的 50% 时间视界（即模型被预测有一半概率成功的任务时长）正在翻倍，其能力更新也显示前沿能力在快速提升；有评论者据此推断，如果开源权重模型未出现同步的加速，其落后幅度可能进一步扩大，因此重度依赖开源模型的团队应定期在自己的任务上复测差距。

**「社区讨论」** 关于差距应如何衡量,评论者 gpt5 依据文中图表把估计修正为约 6-7 个月,并担忧西方实验室自 9 月起性能呈&quot;超指数&quot;增长\(其引用 METR 曲线称对数坐标上已不再呈线性\),而中国模型尚未出现类似变化;shermantanktop 则批评这种&quot;竞赛&quot;心态催生了无谓的基准分数比较,认为两年前的旧模型在合适护栏下已足以胜任许多任务。另一些评论强调实际价值:agnosticmantis 指出闭源实验室同样持续受益于开源创新,并举 DeepSeek R1 论文提出的 GRPO\(称其大幅降低显存需求、已成标准做法\)为例;syntaxing 分享了通过美国服务商使用 DeepSeek Flash 1017 并命中缓存、达到每美元约 1 亿 token、月支出约 7 美元、无需为前沿模型付费的实际体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD How Far Behind Are Open-Weight Models? - daily.dev With all the cryptography announcements today, I got curious ... Sebastian Raschka, PhD (@rasbt): &quot;On an LLM time scale, it ... How far behind are open models? — LessWrong Sebastian Raschka, PhD</a></li>
<li><a href="https://metr.org/blog/2026-11-20-q4-2026-capability-update/">AI R&amp;D-relevant model capabilities are improving rapidly and ...</a></li>
<li><a href="https://www.unite.ai/metr-finds-ai-time-horizons-doubling-as-research-judgment-lags/">METR Finds AI Time Horizons Doubling as Research Judgment Lags</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#large-language-models`, `#AI-benchmarks`, `#model-evaluation`, `#AI-industry`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 宣布 2027 年前全面转向后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 于 2026 年 12 月 3 日发布了名为“Project Quantum Leap”的计划，宣布将在 2027 年前使其各项服务全面采用后量子密码学，即为抵抗量子计算机破解而设计的加密算法。这目前是一项部署时间表承诺，而非已完成的迁移；本条报道所依据的材料也未展开具体的算法选型与迁移步骤等细节。作为主要 Web 基础设施提供商，Cloudflare 的这一承诺被视为整个行业向后量子密码迁移进程中的重要一步。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景：后量子密码与 Anthropic 攻击研究」** 后量子密码学（PQC）指为抵御未来量子计算机攻击而设计的新一代加密算法，用以替代在量子计算能力足够强大时会失效的现行公钥体系，其中 ML-KEM 用于生成加密密钥、ML-DSA 用于数字签名，是目前具代表性的标准方案。该领域近期接连出现 AI 辅助攻击研究：2026 年 7 月，Anthropic 研究人员使用 Claude Mythos Preview 找到了显著削弱后量子签名方案 HAWK 的攻击方法；而在 Cloudflare 公告发布数日前，该公司又披露一个未发布的 Claude 模型发现了针对 ML-KEM 与 ML-DSA 底层数学的新攻击思路——属于理论层面的潜在弱点，而非已实现的破解。这些进展使

**「影响」** 使用 Cloudflare 的网站将随平台在 2027 年前完成后量子过渡；按照计划，Cloudflare 将从 2027 年第一季度开始签发后量子 MTC 证书以支持 WebPKI 及其未来的证书颁发机构，依赖 WebPKI 的客户端和证书验证生态也需跟进支持这类新证书。而未经 Cloudflare 代理的自建站点和其他基础设施提供商不在该计划覆盖范围内，需要各自完成后量子迁移。另据报道，Cloudflare 已将完全过渡的目标期限从 2029 年提前至 2027 年，留给其他厂商和生态环节对齐的时间随之收紧。

**「社区讨论」** 在 Hacker News 的讨论（683 分、383 条评论）中，实质性内容以质疑和追问为主：一位评论者推荐了一篇题为《NSA 与 IETF：攻击者能否买通密码标准的制定过程？》的文章作为“健康的怀疑”材料；另一位则质疑公告的论证——实用量子计算机尚不存在，且（按其转述）Anthropic 已表明某些后量子算法弱于此前认知——为何紧迫性恰恰来自“后量子”这一属性。其他讨论还包括：后量子算法为对抗 Shor 算法等量子攻击而设计、未必能抵御 AI 辅助的密码分析，叠加数十种算法（只要其中一种未被攻破即安全）的做法是否可靠，以及不使用 Cloudflare 的运营者应自行推进迁移、避免此类承诺沦为营销话术的提醒。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#cloudflare`, `#cryptography`, `#security`, `#internet-infrastructure`

---

<a id="item-tech-news-4"></a>
### [OpenEuroLLM 全开源发布 9B 模型 Prelude，训练数据与代码一并公开](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲 OpenEuroLLM 项目发布 9B 参数语言模型 Prelude，以 Apache 2.0 许可证完全开源：除基础模型权重外，还包括退火前与退火后 checkpoint（instruct 版待发布）、中间 checkpoint、训练数据、训练配置与代码、W&amp;B 训练日志及评测结果。将训练数据、训练代码与完整训练日志一并公开，在当前大模型发布中属于少见的高透明度做法。项目同时宣布一个 32B 模型正在训练中，这属于已宣布的计划而非已交付的能力。需要注意的是，本次发布的是 9B 基座模型，除项目自带的评测结果外尚无独立验证的性能数据，其意义更多在于开放透明度而非已证实的模型能力。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「OpenEuroLLM 与欧洲技术主权」** OpenEuroLLM 是一项面向欧洲的开放大语言模型计划，Prelude 9B 是该计划发布的首个开放模型——一个实验性的 9B 多语言稠密基座模型。该计划对应欧洲的&quot;技术主权&quot;诉求：据社区评论者介绍，其相关算力依托 Leonardo 与 LUMI 两台由欧盟委员会主导的 EuroHPC JU 计划支持的超级计算机。

**「影响」** 开发者可以立即在 Apache 2.0 许可下下载、审计并复用 Prelude 9B 的完整训练产物——包括基座模型、预退火与退火后检查点、中间检查点、训练数据、训练代码与配置以及 W&amp;B 训练日志，训练数据集也将通过公开下载向联盟之外提供。实际使用需注意两点限制：本次仅发布基座模型，instruct 版本尚未推出，需要对话或指令能力的应用目前必须自行微调；而训练动用了四台 EuroHPC 超级计算机、超过 1000 万 GPU 小时，从零复现并不现实，更可行的路径是基于已发布的检查点和数据开展下游开发。此外，模型面向 36 种语言，但约四分之三的训练数据为英文，非英语欧洲语言的实际表现需使用者自行验证。

**「社区讨论」** 评论普遍认可这次是少见的&quot;真正开源&quot;发布：maxloh 引用发布说明强调训练与数据预处理代码均以 Apache 2.0 公开，armcat 补充指出所用的 Leonardo 与 LUMI 超算由欧盟 EuroHPC JU 资助，并强调训练过程可完整公开观测。也有不同看法：smayokart 认为此类项目的整体影响往往有限、并坦言怀疑其动机在于获取欧盟资金，TobiasJacob 则认为欧洲追赶的信号本身可能比眼下的结果更重要，prideout 指出 32B 模型的训练进度可在 Hugging Face 空间中公开监控。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://mrkt30.com/what-is-openeurollm/">OpenEuroLLM : What It Is, Who Builds It and Prelude (2026)</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://github.com/OpenEuroLLM/training-data-collection">GitHub - OpenEuroLLM / training -data-collection: Internal Collection...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#llm`, `#europe`, `#model-release`, `#training-transparency`

---

<a id="item-tech-news-5"></a>
### [NixOS 26.11 发布:声明式发行版的半年例行更新](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 已通过官方公告\(nixos.org\)发布,这是这一声明式 Linux 发行版按半年节奏推出的又一个例行版本。该版本延续 NixOS 的核心模型:整个系统由声明式配置文件定义,支持原子升级与回滚。据 Hacker News 一位评论者引用的统计,此次发布新增约 8000 个软件包、更新约 25000 个、移除约 3000 个;由于本次未获取到公告正文,26.11 的具体功能变更细节无法在此逐项核实。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 是围绕 Nix 包管理器构建的声明式 Linux 发行版，整套系统配置以代码形式定义，升级可原子化进行并支持回滚，因此其大版本更新的核心是整套软件包的集体刷新，而非单一旗舰功能。版本号遵循 NixOS 以年月编号、每年发布两次的惯例，26.11 对应 2026 年的 11 月周期版本；官方频道页面显示 nixos-26.11.838.ddb397fda8b2 已于 2026 年 12 月 2 日（UTC）正式发布。随附的稳定版发布说明还记录了两个具体变更：system.stateVersion &gt;= 26.11 的新安装默认使用 PostgreSQL 18，nixexprs.tar.xz 压缩包将随 Nixpkgs 27.05 在 2027 年 12 月 31 日之后停止提供。

**「影响」** 对在服务器或家庭实验室中运行 NixOS 的用户和运维团队而言,这次例行升级意味着大规模的软件包增删与版本更新,升级前应核对自己依赖的包是否受影响,尤其是使用小众或非常规软件包的部署。系统内置的回滚机制可在升级出现问题时恢复到上一代配置,从而控制例行升级的实际风险。

**「社区讨论」** 评论中最具代表性的观点来自一位用户,他称 NixOS 是&quot;最适合 AI 时代&quot;的操作系统——内置回滚消除了让 AI 助手改动系统导致无法启动的顾虑;另一位有九年使用经验的用户也表示不会再换回其他发行版。与此同时,有评论者对单次发布新增数千个包的质量与稳定性提出疑问;其余讨论多为致谢、求推荐生态新进展或个人项目宣传,鲜有针对 26.11 本版本具体功能的深入分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/manual/nixos/stable/release-notes.html">Appendix B. Release Notes - NixOS</a></li>
<li><a href="https://channels.nixos.org/nixos-26.11">nixos-26.11 release nixos-26.11.838.ddb397fda8b2</a></li>

</ul>
</details>

**标签**: `#nixos`, `#linux`, `#package-management`, `#devops`, `#release`

---

<a id="item-tech-news-6"></a>
### [Tailscale v1.106 为 WireGuard 组网加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale 已随 v1.106 版本为其基于 WireGuard 的组网交付后量子密钥交换\(post-quantum key exchange\)功能,这是后量子密码学在广泛使用的 WireGuard 类产品中的一次实际部署,将现有研究成果落地于一次常规小版本更新,而非新密码学技术的发明。据 Hacker News 上的技术解读,此次提供的是具备量子抗性的临时密钥交换\(ephemeral key exchange\),并未让 WireGuard Noise 握手提供的全部安全属性都获得量子抗性;该交换环节理论上易受中间人攻击,但中间人攻击不在“先截获、后解密”\(harvest now, decrypt later,HNDL\)威胁模型的范围之内。这一变更所应对的场景是:攻击者先记录今天的加密流量,待未来量子计算机足够强大时再行解密。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「后量子密码的技术背景」** WireGuard 的会话密钥来自基于 Noise 协议的握手，其密钥交换长期依赖经典的 X25519 椭圆曲线，而“先截获、后解密”（harvest now, decrypt later）威胁意味着今天被记录的加密流量可能在未来被量子计算机破解。NIST 已在 FIPS 203 中标准化了 ML-KEM 密钥封装机制，并认可将经典与后量子共享密钥经批准的派生步骤组合成混合密钥交换；同类方案 X25519MLKEM768 目前已在主流浏览器和 AWS SDK 的 TLS 中默认协商。这些既有的标准化成果和大规模部署经验，构成了在 WireGuard 类产品中引入后量子密钥交换的直接技术前提。

**「实际影响」** 运行 Tailscale 的用户与组织需要将两端节点都升级到 v1.106 或更高版本,节点间的 WireGuard 握手才会包含 ML-KEM-768\(Noise IKhfs\)后量子密钥交换,从而抵御

**「社区讨论」** 在 Hacker News 讨论中,tptacek 指出这种做法回答了 WireGuard 这类协议如何应对后量子迁移的问题,但量子抗性只覆盖临时密钥交换而非 Noise 握手提供的全部安全属性;thadt 则提醒认证环节的迁移尚未完成——在他看来,即使是 Signal 的 PQXDH 目前也仍依赖 X25519 进行认证——并表示“是时候升级了”。其他评论以正面反馈为主:有用户称赞该功能速度很快、Tailscale 让 WireGuard 组网变得简单,也有用户把这场行业迁移比作 Y2K;这些均属个人评价,而非对功能的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://iqcdl.org/blog/post-quantum-ssh-openssh-mlkem768x25519-migration">Post - Quantum SSH: Enabling OpenSSH mlkem768x25519 Across...</a></li>
<li><a href="https://indragustiprasetya.com/blog/post-quantum-tls-is-already-on-and-it-broke-your-router.html">Post - Quantum TLS Is Already On, and It Broke Your Router</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#wireguard`, `#networking`, `#security`, `#tailscale`

---

<a id="item-tech-news-7"></a>
### [八家科技公司联合敦促加密系统尽快迁移至后量子密码标准](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 7.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 八家公司发布联合声明，表示强烈支持美国政府发布的指导意见，敦促各组织采用美国国家标准与技术研究院（NIST）后量子密码（PQC）标准中的算法并尽快加快迁移进程，同时称正努力支持各组织和政府在互联网上实施这一变革。Cloudflare CEO Matthew Prince 在转发该声明时写道：&quot;不要忽视它，不要低估它。是的，我们已被简报了某些事情，是的，这是大事，不，我们还不能透露全部细节&quot;，并称将加密系统迁移至后量子标准——他补充&quot;或许更应称为后 AI 标准&quot;——已刻不容缓。同一来源还提到，美国国家安全局（NSA）已于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置；密码工程师 Filippo Valsorda 认为，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线算法排除在外，RSA 3072 与 P-384 只能作为过渡，迁移目标应是 ML-DSA 与 ML-KEM。Willison 的博文本身仅转引 Prince 的帖文，而 Prince 所说的简报内容尚未公开，声明所称紧迫性的具体依据暂无法从现有信息中独立核实。

rss · Simon Willison · 12月3日 05:06

**「NSA 公告与后量子密码迁移要求」** 后量子密码学（PQC）是指为抵御量子计算攻击而设计的加密算法，美国国家标准与技术研究院（NIST）已发布相应的 PQC 标准，这八家公司在联合声明中敦促各组织采用其中的算法并加快迁移。此次声明的直接前情是美国国家安全局（NSA）12 月 1 日发布的网络安全公告：该公告建议国家安全系统运营方立即加速向 PQC 迁移，首要步骤包括清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 与 ML-KEM 才是迁移目标；CNBC 的报道也确认，这八家公司的联合声明正是对 NSA 这一警告的回应。

**「对加密系统运营方的影响」** 对运营加密系统的组织而言，这次联名意味着政府通告与产业界立场形成了同步压力：CISA、国家网络总监办公室与 NSA 此前已发布联合声明，呼吁各组织与政府协作推进迁移（tool-3-3），而 NSA 的通告要求国家安全系统的所有者、运营方和供应商立即加速向后量子密码迁移并给出六项首要行动——不过八家公司的联合声明本身并未点名这份通告（tool-3-1）。行动层面，通告的第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。兼容性方面，密码工程师 Filippo Valsorda 指出该通告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡方案，ML-KEM 与 ML-DSA 才是迁移目标，因此依赖这些经典算法的系统需要尽快盘点自身的密码使用情况并规划替换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post-quantum ... - CNBC</a></li>
<li><a href="https://cellcog.ai/blog/post-quantum-joint-statement/">Anthropic, OpenAI, Google Urge Fast Post - Quantum Move | CellCog</a></li>
<li><a href="https://www.euronews.com/2026/12/03/big-tech-backs-us-call-for-post-quantum-cryptography-as-soon-as-possible-amid-ai-driven-cy">Big Tech backs US call for post - quantum cryptography ... | Euronews</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#cryptography`, `#security`, `#encryption`, `#cloudflare`

---

<a id="item-tech-news-8"></a>
### [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 于 12 月 2 日宣布，获准地区的企业现已可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出均不离开企业机房。在该部署模式下，AWS 负责搭建并运营专用基础设施，企业则提供机房、电力和冷却设施，并通过 Amazon Bedrock 访问 Claude。该能力目前仅面向获准地区的企业，本次报道转述的公告未包含定价、可用模型范围等更多细节。

telegram · zaihuapd · 12月3日 07:00

**「此前仅限云端访问」** 在此之前，Claude 只能以云端托管方式访问，模型推理运行在云服务商的数据中心内，企业无法将其部署到自有机房；TechCrunch 的报道明确称这是 Claude 首次支持本地（on-premises）部署。与传统需企业自行运维的本地化部署不同，此次依托的 AWS AI Factories 由 AWS 按照与 AWS Regions 相同的安全与运营标准进行管理，并提供服务等级协议（SLA）保障。

**「对合规敏感企业的影响」** 对受数据本地化义务约束、需要向监管机构证明数据物理位置的企业而言，这一部署方式意味着可以在输入和输出均不出自有数据中心的前提下使用 Claude。落地需满足三个具体条件：企业须位于获准地区；机房、电力和冷却设施由企业自行提供，专用基础设施的搭建与运营由 AWS 承担；模型接入通过 Amazon Bedrock 完成，因此现有直连 Anthropic API 的应用若要采用该模式，需要改造为 Bedrock 集成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://enterprise-erp.mukeshlpm.com/cloud-erp-vs-on-premise-for-large-enterprises-which-handles-global-compliance-better-in-2026/">Cloud ERP vs On - Premise for Large Enterprises : Which Handles...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AWS AI Factories`, `#on-premises deployment`, `#enterprise AI`

---

<a id="item-tech-news-9"></a>
### [AI 伴侣应用 Alien Chat 案二审宣判：罪名改为制作、传播淫秽物品牟利罪](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案二审当庭宣判：AI 伴侣聊天应用 Alien Chat（简称 AC）的两名主要开发和运营者犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。该应用此前因大量用户与平台内 AI 智能体进行色情对话，开发运营者被追究刑事责任。相较 2025 年 9 月一审认定的“制作”淫秽物品牟利罪，二审罪名增加了“传播”环节，刑期与一审相同。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** 案涉应用 Alien Chat（简称 AC）是一款面向年轻群体、定位为提供亲密陪伴和情感支持的 AI 伴侣聊天应用，因大量用户与 AI 智能体进行淫秽对话，案发后法院将其中高频次、大比例的聊天记录认定为淫秽物品。此前报道显示，本案二审已于 2026 年 1 月 14 日在上海市第一中级人民法院开庭审理，一审法院当时详析了审理焦点，认为被告行为符合制作淫秽物品牟利罪。

**「对 AI 伴侣类产品开发者的合规影响」** 此案把用户与 AI 智能体进行色情对话的责任归到运营方，且二审将罪名从&quot;制作&quot;淫秽物品牟利罪扩展为&quot;制作、传播&quot;，意味着 AI 应请求生成并输出给用户的淫秽内容也会计入运营者的传播行为，内容合规从产品政策问题上升为刑事责任风险。据《卫报》报道，7 月 15 日出台的新规已禁止向未成年人提供 AI 伴侣、并对面向成人的聊天机器人施加限制，豆包等主要服务商为此整体下线了伴侣功能。在此环境下，仍在运营同类产品的团队需将色情内容的审核拦截与未成年人验证作为上线硬性条件，否则可能同时面临监管处罚与刑事追责。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260114A05PQ700">AI ...</a></li>
<li><a href="https://static.cdsb.com/micropub/Articles/202601/cbbef9421498a134e3baa8da76fd4f09.html">国内首起 AI 开发者涉黄刑 案 二 审 ，“ AI ...”</a></li>
<li><a href="https://t.me/zaihuapd/45541">在花 科技圈 – Telegram</a></li>
<li><a href="https://www.theguardian.com/world/2026/aug/26/china-ai-companion-relationships-marriage-birth-rate-concern">In China , talking to AI is normal. Now the government... | The Guardian</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#legal liability`, `#AI companion apps`, `#content moderation`, `#China`

---

<a id="item-tech-news-10"></a>
### [工信部拟强制国标：人形机器人不得诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

据新华网报道，中国工业和信息化部拟制定人形机器人强制性伦理国家标准，并就方案公开征求意见，拟禁止机器人诱导用户产生情感依赖、限制情感陪伴功能。按方案，机器人在开机期间须持续表明自身机器人身份，亲密身体接触须经用户事先明确确认，情感模式可由用户一键关闭。标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责，并要求生物识别数据加密存储、机器人报废时不可逆清除全部数据。该标准目前仍处于草案征求意见阶段，尚未正式生效，最终条款和实施时间有待后续发布。

telegram · zaihuapd · 12月3日 13:04

**「强制性国标与草案时间线」** 在中国标准化体系中，强制性国家标准一经正式发布即具有法律约束力，相关产品必须符合其要求，与企业可自愿采用的推荐性标准不同，这也是此次拟议比一般行业自律规范更具分量之处。目前条文仍处于草案阶段：据补充报道，征求意见稿于 2026 年 12 月 2 日发布，公开征求意见于 2026 年 12 月 9 日截止，且该标准设有约 18 个月的制定周期，正式落地尚需时日。

**「对厂商与开发者的影响」** 若该草案最终以强制性国标发布实施，在中国销售人形机器人的厂商须将相关要求转化为产品设计与合规约束：开机期间持续表明机器人身份、亲密身体接触须事先明确同意、情感模式支持一键关闭、生物识别数据加密存储并在报废时不可逆清除，其中情感陪伴与拟人化交互功能受约束最直接。以 UBTech 今年早些时候发布的超仿真人形机器人为例——据 BBC 报道，其配备硅胶皮肤、拟人化眼睛及 20 余种情感状态——此类产品的情感交互设计可能需要相应调整或删减。由于标准仍处于公开征求意见阶段、条款尚未定稿，受影响的厂商与开发者可在意见期内提交反馈，参与最终条款的确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/china-miit-humanoid-robot-ethics-emotional-dependence-draft-december-2026">China MIIT Humanoid Robot Ethics Draft: Emotional Dependence ...</a></li>
<li><a href="https://emergent.sh/news/china-drafts-humanoid-rules-barring-emotional">China Drafts Humanoid Rules Barring Emotional Dependence</a></li>
<li><a href="https://www.chinadaily.com.cn/a/202612/03/WS6b1149e5e4b03ebf851a0247.html">China proposes mandatory ethical rules for humanoid robots</a></li>
<li><a href="https://www.bbc.com/news/articles/ckpdwyxg0nn7o">China seeks to regulate relationships between humans and robots</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#humanoid robots`, `#robot ethics`, `#human-robot interaction`, `#data privacy`

---

<a id="item-tech-news-11"></a>
### [深度求索发布风险管理政策摘要，权重开源设 L1 至 L3 三档](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索（DeepSeek）发布了一份 AI 系统性风险管理政策摘要，将拟开源的模型权重与托管的网页、API 服务分别评估，并在四个风险领域内逐项按 L1 至 L3 分档。依该政策，所有拟开源模型须在关闭服务层防护后接受评测：L1 模型可公开权重，L2 及以上模型的权重公开须经伦理委员会批准；在相关领域达到或超过前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据。该文件是发布在 DeepSeek 官网的公司自述政策摘要，源内容未列出四个风险领域的具体名称，分档标准在实际权重发布中的执行情况仍待观察。

telegram · zaihuapd · 12月3日 14:18

**「开放权重惯例与分级基准」** 深度求索以开放权重发布见长，其 2025 年 5 月 28 日发布的 DeepSeek-R1-0528 即以 MIT 许可证开放，允许自由使用与再分发。根据此次政策文件原文，L1 档的划分依据是“低于开放权重参考集中最强模型”，即模型档位通过与现有开放权重模型的横向对比来划定，而非采用固定的绝对能力阈值。

**「对开发者的影响：前沿模型权重不再默认开源」** 对依赖 DeepSeek 开放权重的开发者而言，最直接的影响是今后并非所有新模型都会自动开源：第三方报道指出，达到或超过相关前沿水平的模型若缺乏书面安全裕度分析，将被禁止开放权重，部分新模型可能因此不提供可下载的权重（tool-3-1、tool-3-3）；触发评估的四个风险领域为网络安全、化学与生物、操纵及失控（tool-3-2）。加之 L2 及以上模型的权重发布须经伦理委员会批准，计划对新模型进行本地部署或微调的团队不应默认下一代模型必然可获取，应在各模型发布时核对其分级与评测结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek - Wikipedia</a></li>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>
<li><a href="https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026">DeepSeek limits open-weight release of top models — CASRAI</a></li>
<li><a href="https://explainx.ai/blog/deepseek-frontier-ai-systemic-risk-policy-december-2026">DeepSeek AI Risk Policy: What L1 L2 L3 Mean (Dec 2026 ...</a></li>
<li><a href="https://qz.com/deepseek-open-source-limits-safety-policy-120326">DeepSeek may withhold some AI models from open-source release</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI safety governance`, `#open-weight release policy`, `#model risk management`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [机器人初创公司 Foundation CEO 因 460 万美元贷款纠纷解雇联合创始人](https://www.cnbc.com/2026/12/03/foundation-mike-leblanc-loan-dispute.html) ⭐️ 7.0/10

据知情人士透露，人形机器人初创公司 Foundation Future Industries 的首席执行官 Sankaet Pathak 于 11 月 25 日解雇了联合创始人 Mike LeBlanc，起因是 LeBlanc 要求他偿还公司 2025 年提供给他的 460 万美元个人购房贷款，以缓解公司现金紧张。LeBlanc 随后已向洛杉矶高等法院提起不当解雇诉讼，指控 Pathak 就这笔贷款向投资者作出虚假陈述——该指控尚未获得证实，而 Pathak 对员工辩称这笔贷款与公司当前的财务困难无关。

rss · CNBC Finance · 12月3日 21:45

**「背景」** Foundation 首席执行官桑卡特·帕萨克（Sankaet Pathak）此前创办的金融科技公司 Synapse 已于 2024 年破产，导致超过 10 万名客户一度无法取回存放在合作银行的约 2.65 亿美元资金；而早在今年 11 月中旬，这家机器人初创公司就已被报道因现金短缺而发薪中断，这笔 460 万美元的贷款当时即引发外界质疑。

**「影响」** Foundation 的员工已多次遭遇工资拖欠并失去医疗保险；据一位知情人士称，Pathak 还在寻求一笔过桥贷款以及韩国财团 Base Group 的 1.5 亿美元投资。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/14/foundation-payroll-ceo-loan.html">Foundation robot startup runs out of cash after founder borrows...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Synapse_Financial_Technologies">Synapse Financial Technologies - Wikipedia</a></li>

</ul>
</details>

**标签**: `#corporate governance`, `#startup distress`, `#wrongful termination lawsuit`, `#humanoid robotics`, `#emergency financing`

---

<a id="item-finance-news-2"></a>
### [美国 CFTC 拟议新规,收紧预测市场激励计划与营销宣传](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会\(CFTC\)于 12 月 3 日发布拟议规则,要求包括 Polymarket 和 Kalshi 在内的受监管交易所在推出用户激励计划前须先经 CFTC 审查,改变目前仅由交易所自行认证的做法,并拟禁止含重大虚假信息或宣称“衍生品交易适合所有人”的营销宣传。该提案现已开放公众意见征询,尚未最终生效。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 预测市场（如 Polymarket 和 Kalshi）是让用户就选举、体育赛事等现实事件结果进行押注的平台，其合约被美国商品期货交易委员会（CFTC）作为金融衍生品纳入联邦监管。此前，这类平台的奖励激励计划只需由交易所自行认证即可推出、无需监管机构事先审核；今年 6 月《华尔街日报》曝光 Polymarket 让内容创作者在未实际投入资金的情况下伪装赢利的营销活动后，CFTC 已对其广告行为展开调查。

**「影响」** 若规则最终落地,Kalshi 和 Polymarket 等拥有大规模奖励计划的平台,其激励方案将由交易所自行认证改为须事先获得 CFTC 批准,平台自身及第三方代投的广告行为也将受到直接约束,依赖补贴吸引的普通交易者所获优惠可能随之缩减。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/319716/20260704/polymarket-paid-creators-fake-bets-140-million-view-campaign-cftc-investigates.htm">Polymarket Paid Creators to Fake Bets in 140-Million-View Campaign ...</a></li>

</ul>
</details>

**标签**: `#CFTC`, `#prediction markets`, `#regulation`, `#consumer protection`, `#retail investors`

---

<a id="item-finance-news-3"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元比特币抵押贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 7.0/10

据周三提交的证券文件，2026 年中期选举中的两大加密行业捐款方 Coinbase 与 Blockchain.com 分别向特朗普媒体科技集团提供 2.5 亿美元和 2 亿美元、合计 4.5 亿美元的比特币抵押贷款，帮助该公司偿还 11 月 30 日到期的 8.835 亿美元债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 这批债务源于特朗普媒体 2025 年为购入比特币而发行的 10 亿美元可转债（一种可按约定转为股票、此前无需定期付息的债券），该债券名义 2028 年到期，但投资者有权在 11 月 30 日要求提前赎回，最终全部持有人均行使了这一权利。两家放贷方均有大额政治捐款记录：Coinbase 在 2026 年中期选举周期向候选人捐款 5,780 万美元，并于 11 月 6 日获得设立国民信托银行的有条件批准、24 天后即放出这笔贷款；Blockchain.com 曾于 2025 年向特朗普的超级政治行动委员会（可大额收受捐款的政治组织）捐款 500 万美元，而特朗普本人通过家族信托持有特朗普媒体约 41%的股份。

**「影响」** 对这家上市公司的投资者而言，新贷款带来此前无需承担的定期利息（Blockchain.com 贷款年利率为 8.15%，Coinbase 贷款利率随美联储基准利率浮动），若无法偿还，部分作为抵押品的比特币持仓将面临损失风险。

**标签**: `#Trump Media`, `#cryptocurrency`, `#corporate lending`, `#campaign finance`, `#conflict of interest`

---

<a id="item-finance-news-4"></a>
### [二手平台按新规向税务部门报送卖家收入 律师称报送不等于纳税](https://news.qq.com/rain/a/20261203A080HT00) ⭐️ 7.0/10

12 月 1 日，多位网友在个人所得税 App 中查到闲鱼、千岛等二手平台报送的今年 1 至 9 月销售货物收入，有网友晒出的合计金额为 3980.37 元并担心卖闲置需缴税；平台是依据 2025 年 6 月《互联网平台企业涉税信息报送规定》和税务总局 2025 年第 15 号公告按季度报送。律师表示，信息报送只是税收征管的基础环节，不新设实体纳税义务，是否纳税仍按每笔交易的实际性质判断。

telegram · zaihuapd · 12月3日 08:05

**「政策背景」** 2025 年 6 月，国务院发布《互联网平台企业涉税信息报送规定》（国务院令第 810 号），国家税务总局随后以 2025 年第 15 号公告细化了具体要求。据此，互联网平台企业须在每季度结束后的次月内，向主管税务机关报送平台上经营者和从业人员的身份信息及上一季度收入信息，部分人员可免予报送。

**「对个人卖家的影响」** 在闲鱼等二手平台出售闲置物品的个人卖家将直接受影响：平台按季度报送使其收入首次进入税务部门视野，但按现行规定，出售自用旧物免征增值税，个人所得税按扣除购入原值和合理费用后的收益计算，偶发卖闲置一般不产生新税负，而收购商品转卖获利者则适用不同的税务规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mjzj.com/article/f0x2hv3gl05c">刚刚正式通知！ 10 月 亚马逊美 国 站将 报 送 所有卖家 涉 税 信 息 -卖家之家</a></li>
<li><a href="https://pub-zhtb.hizh.cn/a/202506/23/AP68591bc1e4b0ea3a79b57bef.html">《 互 联 网 平 台 企 业 涉 税 信 息 报 送 规 定 》施行，这些人员免予 报 送 收入 信 息</a></li>
<li><a href="https://t.me/lilaoshibushinilaoshi/64048">【李老 师 不 是 你老 师 】官方电 报 – Telegram</a></li>

</ul>
</details>

**标签**: `#China tax policy`, `#platform economy`, `#second-hand market`, `#tax administration`, `#e-commerce`

---