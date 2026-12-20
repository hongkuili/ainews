---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 28 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [Anthropic 宣布下一代 Opus 模型起屏蔽大模型预训练研究协助](#item-tech-news-1) ⭐️ 8.0/10
2. [用户报告：Claude Opus 5.5 拒绝处理常规生物信息学代码](#item-tech-news-2) ⭐️ 7.0/10
3. [MIT 改版许可证 MITNC-1.0 明确禁止 Claude 与 Anthropic 使用](#item-tech-news-3) ⭐️ 7.0/10
4. [虚假求职面试引发入侵后,1Password 将停用公司 Linux 设备](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 模型 28 小时从零写出 Etched 芯片内核，达峰值 97%](#item-tech-news-5) ⭐️ 7.0/10
6. [博客园因 GEO 软文污染 AI 搜索被罚 100 万元](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 介绍 ChatGPT「智能 UI」：按回答生成专属界面](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [英伟达董事会致信国会：黄仁勋复职因无明确接班人选](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 宣布下一代 Opus 模型起屏蔽大模型预训练研究协助](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 8.0/10

Anthropic 宣布，从下一代 Opus 模型开始，Claude 将不再协助前沿大模型预训练研究，范围涵盖预训练数据、分词器、模型架构、优化器和扩展（scaling）。该屏蔽对用户可见：应用内会自动回退到早期 Claude 模型，API 开发者则可选择启用。大部分强化学习和内核（kernel）工作此次不受影响，但公司预计以后会扩大限制范围、可能包括强化学习；非大模型的编程和机器学习工作不属于限制对象，内部研究模型也没有这些限制。Anthropic 还表示，自 Claude Fable 5.2 发布以来已调整公开模型的训练，目标是使其在该领域不会大幅超过 Claude Opus 5.5。

telegram · zaihuapd · 12月19日 02:45

**「背景」** 预训练是大语言模型研发流程的第一阶段，涵盖数据、分词器、模型架构、优化器和规模化训练等基础环节，也是 Anthropic 官方公告中说明的本次屏蔽所针对的对象。Anthropic 此前已对使用 Claude 辅助 AI 研究设有安全防护措施，公司还设有专职的负责任扩展官（Responsible Scaling Officer）Sam McCandlish 负责此类政策的说明与执行，此次对预训练研究的屏蔽属于该既有防护体系的扩展。官方同时表示，此举的目标之一是放慢 Claude 在大模型研发（LLM R&amp;D）能力上提升的速度。

**「对研究者与 API 开发者的影响」** 从事大模型预训练研究（预训练数据、分词器、架构、优化器、扩展）的研究人员和开发者，从下一代 Opus 起将无法获得旗舰模型的此类协助：相关请求默认被拒绝（Anthropic 称理由是避免加快 AI 进展），应用内会自动回退到早期 Claude 模型，API 开发者可选择是否启用该回退机制。同时，公司称自 Claude Fable 5.2 发布以来已把公开模型的训练调整到在该领域不大幅超过 Claude Opus 5.5，因此升级到更新的公开 Claude 在这部分工作上不再带来能力提升。目前强化学习、内核以及非大模型的编程和机器学习工作不受限制，但 Anthropic 已预告今后可能扩大限制范围、或包括强化学习，依赖这些方向的团队需要为其研究工作流预留调整空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/safeguards">Safeguards \ Anthropic</a></li>
<li>Anthropic to Block Pretraining Research in Opus - CASRAI</li>
<li>Claude Opus and Anthropic&#x27;s LLM Pretraining Limits - Medium</li>
<li>Anthropic will block LLM pretraining research on its next Opus model</li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI safety policy`, `#frontier models`, `#LLM research restrictions`, `#API`

---

<a id="item-tech-news-2"></a>
### [用户报告：Claude Opus 5.5 拒绝处理常规生物信息学代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

一位从事人类血细胞计算分析的生物医学博士后在 Hacker News 发帖称，其团队以大幅折扣购入的 Claude For Science 订阅（100 美元档 Pro 套餐，研究所内多人购买同一套餐）在使用约两个月后，于发帖前数天起遭 Claude Opus 5.5 拒绝处理他的代码，会话仅返回“会话已被安全护栏标记（safeguards flagged your session），Details: \[bio\]”的提示。据其描述，被拒的工作只是分析健康供体的稳态数据并训练深度学习模型，并无生物安全层面的风险，Opus 5.5 甚至拒绝帮其为开发一款通用生物信息学工具的基金申请调研计算资源，而另一款模型 Fable 5.2 暂时仍可正常使用。这是一份未经 Anthropic 证实的一手用户报告，具体的触发条件、影响范围以及护栏收紧是否属于有意设计均无法核实。

hackernews · f6v · 12月19日 18:29

**「背景：Anthropic 扩大的安全分类器」** Anthropic 此前已宣布扩大对 AI 研究的安全限制：其 Responsible Scaling Officer Sam McCandlish 解释称，公司将在下一代 Opus 模型上屏蔽预训练研究，并放慢 Claude 在 LLM 研发方面的能力提升。另有报道称，Opus 5.5 搭载的安全分类器在触发时会让 Claude 从 Opus 5.5 回退到 Opus 5，且这些分类器据称不应影响绝大多数传统的 AI 或 ML 开发、研究或通用编程。

**「对科研用户的实际影响」** 最直接的后果落在通过科研折扣计划接入 Claude 的学术团队身上：Anthropic 自 2026 年 8 月起面向全球学术与非营利机构的科学家提供折扣的 Claude Science 产品与 Team 计划，标准席位免费、高级席位每用户每月 15 美元、折扣期为 12 个月且名额有限，而发帖者所在机构的大量研究人员正是以此类折扣套餐接入的。一旦护栏将会话标记为 &quot;\[bio\]&quot;，这些已通过审核的付费用户的核心编码工作流就会中断；一位自称在 R1 高校负责 AI 工具的评论者报告称，此类中断是随机发生的——其机构的生物与化学研究者自 Fable 5 起就无法稳定使用 Claude，官方用于解除生物/化学限制的&quot;认证研究者&quot;流程在实践中也几乎无效——并称 OpenAI 模型除明确涉及 CBRN 武器的请求外基本可用。对受影响的研究团队而言，务实的应对是为易触发护栏的生物信息学等任务保留替代模型（发帖者提到 Fable 5.2 目前仍能处理其代码），并做好单一供应商领域能力随时变化的预案。

**「社区讨论」** 一名自称在 R1 研究型大学负责 AI IT 支持的评论者称，自 Fable 5 起 Claude 对其机构的生物和化学方向研究者“基本不可用”，触发随机、时好时坏，而本应解除生化安全限制的“认证研究者”机制“实际上是个黑洞”；他还表示 OpenAI 的模型除涉及 CBRN 武器外基本可用。另有评论者将这种现象解读为把高价值能力留给付费企业合同的商业策略（属个人猜测，Anthropic 并未证实），还有用户报告在安全加固类编程任务上也遭到 Anthropic 和 OpenAI 模型拒绝并被引导加入白帽安全研究计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://wccftech.com/anthropics-interpretability-tools-translated-claude-mythos-internal-state-into-words-like-wtf-im-livid-and-gaslighting-after-a-user-edited-its-memory/">Anthropic &#x27;s Interpretability Tools Translated Claude Mythos&#x27; Internal....</a></li>
<li><a href="https://www.anthropic.com/news/expanding-support-for-scientists">Expanding our support for scientists \ Anthropic</a></li>
<li><a href="https://claude.com/programs/team-plan-for-scientists">Claude Team plan for scientists | Claude by Anthropic</a></li>
<li><a href="https://support.claude.com/en/articles/16634237-claude-team-plan-for-scientists">Claude Team plan for scientists | Claude Help Center</a></li>

</ul>
</details>

**标签**: `#AI safety guardrails`, `#Claude Opus`, `#bioinformatics`, `#AI coding tools`, `#false positives`

---

<a id="item-tech-news-3"></a>
### [MIT 改版许可证 MITNC-1.0 明确禁止 Claude 与 Anthropic 使用](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

一份名为 MIT + NO CLAUDE License\(MITNC-1.0\)的许可证文本已发布在 GitHub 的 the-shop/mitnc 仓库:它以标准 MIT 许可证为基础,新增条款明确禁止 Claude/Anthropic 使用相关代码,面向不希望自己的开源成果被特定 AI 公司使用的开发者。该条目在 Hacker News 上获得 1676 分和 407 条评论,讨论焦点集中在这种“点名禁止”条款能否在法律上执行,以及 AI 公司消耗开源代码所引发的更广泛矛盾。这份许可证出现时,Hacker News 上正有多篇与 Anthropic 相关的争议帖在讨论;就许可证本身而言,其法律可执行性尚存疑问,目前更像一份社区表态,而非已被验证有效的约束机制。

hackernews · grej · 12月19日 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**「背景」** MIT 许可证以简短宽松著称，几乎不限制代码的使用方式，其标准格式由 Open Source Initiative 与 Software Package Data Exchange（SPDX）统一并命名为“The MIT License”，这正是需要额外附加条款才能排除特定使用者的原因。在宽松许可证中加入使用限制早有先例：讨论中有用户指出，Douglas Crockford 曾在其软件的标准 MIT 许可证中加入“The Software shall be used for Good, not Evil”（软件应用于善，而非恶）一句，并将 MITNC-1.0 视为这一思路的更明确版本。

**「影响」** 对在开发流程中使用 Claude 或其工具链的团队而言，MITNC-1.0 带来一个直接的兼容性问题：一旦项目或其依赖采用该许可证，条款即明确禁止 Claude/Anthropic 使用相关代码，这些团队在引入依赖前需要核查许可证条款或另寻替代方案。不过该许可证的实际约束力存疑——条目分析与社区评论均指出其法律可执行性有问题，更像一份象征性声明而非可执行的法律工具；有评论者建议，希望真正限制 AI 公司单方面消费代码的开发者可改用 AGPL 并保留商业双许可选项。

**「社区讨论」** 用户 ksec 认为这类条款在法律上未必有用,其意义更多是一种表态,并将其类比为 Douglas Crockford 在自己的 MIT 变体中加入的“仅限用于善,不作恶”\(The Software shall be used for Good, not Evil\)条款,只是 MITNC-1.0 的表述更为直白;drayfield 则联想到艺术家 Stuart Semple 向除 Anish Kapoor 之外所有人开放黑色颜料的先例。另一些用户\(m3rcury、mickdarling\)持不同思路,认为宽松的 MIT 许可证正是让这一局面成为可能的原因,主张改用 AGPL 等 copyleft 许可证,使 AI 公司无法在用户拿不到源代码的情况下单方面消耗开源成果,同时还能保留商业双许可的选项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://habr.com/ru/articles/310976/">Построчный разбор лицензии MIT / Хабр</a></li>

</ul>
</details>

**标签**: `#open-source-licensing`, `#AI-policy`, `#Claude-Anthropic`, `#license-enforceability`, `#copyleft`

---

<a id="item-tech-news-4"></a>
### [虚假求职面试引发入侵后,1Password 将停用公司 Linux 设备](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

密码管理公司 1Password 宣布将停用公司内部配发的 Linux 设备,据报起因是攻击者通过一场虚假的求职面试入侵了一名开发者的机器。据报道,此前仅由公司政策禁止、但未做技术封禁的“向公司设备发起入站远程连接”,如今已被技术手段阻断。这项变化针对的是 1Password 员工的内部设备策略,并不意味着其密码管理产品停止支持 Linux。截至该报道,入侵的完整技术链条尚无正式的技术披露,部分细节来自社区讨论。

hackernews · taubek · 12月19日 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**「事件背景」** 这起事件的起点是一次伪造的招聘面试：攻击者通过假的 LinkedIn 职位面试，诱使一名 1Password 员工在所谓“编码挑战”环节下载恶意软件，随后窃取其 GitHub 凭据（token），绕过代码审查流程进入内部开发系统，盗取了部分美国环境客户的姓名、电子邮箱和账户信息，以及私有源代码。1Password 表示已检测到此次入侵，回滚了受影响的服务，并拦截了后续攻击尝试。需要说明的是，失守的是经由员工凭据进入的内部系统，而非 1Password 密码管理产品本身。

**「实际影响」** 直接受影响的是 1Password 自己的员工:公司配发的 Linux 设备将被替换,报道未说明替代平台;同时,从外部连入公司设备的远程访问路径将随技术封禁而关闭。对其他安全团队的可操作启示是,应核查“禁止入站远程访问”这类政策是否已在网络或终端层面被技术性强制执行,而不是仅停留在书面规定。

**「社区讨论」** 关于根本原因,评论者分歧明显:SoftTalker 认为核心失误是“政策禁止入站远程连接却未做技术封禁”,对一家安全公司而言难以接受;mbac32768 归咎于 Linux 企业级 MDM 工具的薄弱,称若自己是安全负责人会因此改用 Mac;nbf\_1995 则认为真正问题是凭据被存放在个人设备上,且这并非 Linux 特有风险,Mac 和 WSL 同样可被 SSH 连入。jt2190 为停用决定辩护,认为比“任何系统都可能出事”更现实的,是其他员工手中仍有同样未证明安全的设备;dang 汇总的相关帖显示,该事件早在 2026 年 11 月就已有专门讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1Password Hack Began With a Fake Job Interview and Led to ...</a></li>
<li><a href="https://cybersecuritynews.com/1password-breach/">1Password Breach Traced to Fake Job Interview, Exposing ...</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/1password-says-recent-security-breach-181000467.html">1Password says its recent security breach was caused by an ...</a></li>

</ul>
</details>

**标签**: `#security`, `#social-engineering`, `#linux`, `#enterprise-security`, `#1password`

---

<a id="item-tech-news-5"></a>
### [OpenAI 模型 28 小时从零写出 Etched 芯片内核，达峰值 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI 公布了与芯片公司 Etched 的合作成果：OpenAI 的模型在仅拿到 Etched 此前未见过的芯片架构文档后，自主编写并优化了推理内核。据 OpenAI 称，模型从零写出 Kimi-K3 Gated MLA 注意力内核，并在 28 小时内将其优化到 roofline（硬件理论性能上限）的 97%；而在工程师已调优的同一 Kimi-K3 内核上，模型用 30 小时把单芯片 prefill 吞吐再提高 14.2%，输出余弦相似度超过 0.999。对 DeepSeek-V3.1 671B 的解码，公告给出的数字是在并发 1、16、256 下分别提升 27%、49%、116%；Kimi KDA Decode 内核在并发 8 时提升 21.25%。全新芯片的推理内核开发传统上需要工程师花大量时间摸透硬件，但上述结果均来自 OpenAI 的自述公告，目前没有独立第三方验证。

telegram · zaihuapd · 12月19日 04:18

**「背景」** 屋顶线（roofline）是衡量计算内核性能的通用标尺，即实际性能与芯片算力或显存带宽理论上限的比值，越接近 100% 表示越逼近硬件的物理极限。Gated MLA 是 Kimi-K3 模型所采用的注意力机制，这类注意力与解码内核是大模型推理中的主要性能瓶颈，历来需要工程师深入摸透具体硬件、消耗大量工时手工编写和调优。本条新闻中的“此前未见过”，指 OpenAI 模型事先没有针对 Etched 架构的既有优化经验，仅获得了官方提供的架构与编程模型文档。

**「新硬件内核适配提速，采用前需独立验证」** 对芯片厂商和负责新硬件适配的机器学习系统团队，直接后果是推理内核的落地周期被压缩到天数级，且这一做法并非 OpenAI 独有：Anthropic 也报告称 Claude Mythos 以几乎 100% 自主编写内核的方式，把 AMD GPU 的适配工作从最长 12 个月缩至约 3 天。不过上述结果均为厂商自报、缺乏独立验证，且此前有报道称 OpenAI 工程师自己也曾难以解释一段性能达标、面向 DeepSeek MLA 的 AI 生成内核，因此团队在生产环境中采用这类内核前，应独立复核数值输出一致性与代码可维护性，而不是只依据厂商公布的吞吐提升数字。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-says-claude-mythos-slashed-software-work-to-onboard-amd-gpus-from-up-to-12-months-to-around-three-days-writing-almost-100-percent-of-kernels-autonomously-chips-away-at-nvidias-cuda-moat">Anthropic says Claude Mythos slashed software ... | Tom&#x27;s Hardware</a></li>
<li><a href="https://dataist.ai/news/openai-engineers-struggled-to-explain-an-ai-written-gpu-kernel/">OpenAI engineers struggled to explain an AI -written GPU kernel</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#kernel generation`, `#inference optimization`, `#hardware-software co-design`, `#Etched`

---

<a id="item-tech-news-6"></a>
### [博客园因 GEO 软文污染 AI 搜索被罚 100 万元](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

据蓝点网报道，博客园（cnblogs）运营主体近日被监管机构罚款 100 万元，原因是平台放任客户批量发布虚假和违规软文，污染 AI 语料库、干扰 AI 模型输出结果并误导消费者。报道称相关内容来自 GEO（生成式引擎优化）黑产团伙，规模约 170 万篇，日均发布超过 4,000 篇，平均每篇仅 3 元。监管机构已责令博客园立即停止违法行为、停止付费发帖业务并清理相关软文。该消息目前为二手媒体转述，处罚决定原文尚未公开，具体数字应以官方文书为准。

telegram · zaihuapd · 12月19日 10:32

**「GEO 污染手法与处罚主体」** GEO（生成式引擎优化）指通过批量生产内容来影响 AI 搜索结果和 AI 模型输出的手法，黑产团伙借此向 AI 语料库注入营销软文，本次处罚即针对这类行为。据媒体报道，此次处罚由杭州市西湖区市场监督管理局于 11 月 12 日作出，处罚对象为博客园运营主体杭州语源科技有限公司，100 万元罚款由两项违法行为各 50 万元构成。

**「影响」** 对博客园而言，最直接的后果是付费发帖业务被责令关停、170 万篇软文需清理，依赖该渠道投放内容的客户和作者需要另寻合规渠道。对其他提供付费发帖的 UGC 平台，此案表明放任 GEO 批量软文污染 AI 语料在中国可能招致百万元级罚款和业务整改，需要评估类似的合规风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261219A05YQU00">博客园承接GEO黑产需求被罚100万元：170万篇软文AI投毒</a></li>
<li><a href="https://www.toutiao.com/article/7720818342969262634/">博客园承接GEO黑产需求被罚100万元：170万篇软文AI投毒</a></li>

</ul>
</details>

**标签**: `#AI search`, `#GEO spam`, `#data pollution`, `#regulatory enforcement`, `#cnblogs`

---

<a id="item-tech-news-7"></a>
### [OpenAI 介绍 ChatGPT「智能 UI」：按回答生成专属界面](https://openai.com/index/how-we-built-intelligent-ui/) ⭐️ 7.0/10

OpenAI 发布文章介绍 ChatGPT 的 Intelligent UI（智能 UI）系统：模型在回答时可以生成专为该答案设计的界面，而不再局限于纯文本，例如用绘图解释难懂的概念，或搭建帮助用户完成任务的工具。据 OpenAI 称，这类界面会按用户和当前任务个性化生成，用户可以通过文字、语音或触控进行交互。需要说明的是，这目前是 OpenAI 的官方介绍，所供来源是对其文章的简短二手转述，未包含技术细节，该系统的实际形态、可用范围和实现深度尚无法独立核实。

telegram · zaihuapd · 12月20日 00:01

**「背景：功能已随 GPT-6 上线」** 「生成式 UI」（generative UI）指模型不再返回固定的纯文本，而是根据问题动态组合文本、视觉与交互元素来作答；OpenAI 帮助中心说明，其 GPT-6 已被训练为按问题选择图形、可点击按钮、表单、图表及可交互体验的组合方式。这一能力并非本次报道才出现：据 OpenAI 官网，GPT-6 于 2026 年 10 月 7 日开始在 ChatGPT 全球推出时即随附 Intelligent UI，提供带视觉与可直接使用的交互体验的更快回答。本次报道对应的《How we built Intelligent UI》一文，则是 OpenAI 公开该系统实现方式的后续说明，涉及新的响应格式、服务端编译器、客户端运行时与平台原生渲染器。

**「影响」** ChatGPT 用户最直接的变化在回答形态：据第三方报道，询问自行车原理可能得到可点按交互的图解，聚餐计划中的用餐人数会成为可调节控件并自动重算购物清单，聊天窗口内还可直接出现滑块、表格、计算器和图表等交互组件。对通过 API 接入 OpenAI 模型的开发者则存在兼容性落差：第三方报道称该能力随 GPT-6 落地在 ChatGPT 产品内，而 API 侧仍有缺口且需权衡取舍，依赖 API 构建应用的团队暂时无法完整复现此类生成式界面，需关注 OpenAI 后续是否在 API 中开放该能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/how-we-built-intelligent-ui/">How we built Intelligent UI in ChatGPT | OpenAI</a></li>
<li><a href="https://openai.com/index/gpt-6-for-everyone/">GPT‑6 and Intelligent UI for everyone - OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt">Intelligent UI in ChatGPT - OpenAI Help Center</a></li>
<li><a href="https://imasters.com/inteligencia-artificial/gpt-6s-intelligent-ui-makes-chatgpt-generate-interface-not-just-text">ChatGPT Intelligent UI : what changes for developers | iMasters</a></li>
<li><a href="https://go.tabbit.ai/blog/chatgpt-intelligent-ui">What Is ChatGPT Intelligent UI ? How It Works and... | Tabbit Browser</a></li>
<li><a href="https://admix.software/blog/chatgpt-intelligent-ui-generative-ui">ChatGPT Now Builds Its Own Interface as It Answers You | Admix Blog</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#ChatGPT`, `#generative UI`, `#human-computer interaction`, `#AI products`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达董事会致信国会：黄仁勋复职因无明确接班人选](https://yro.slashdot.org/story/26/12/19/018254/nvidias-board-tells-congress-it-had-to-bring-jensen-huang-back) ⭐️ 8.0/10

英伟达董事会在致参议员布克的信中称，因没有明显的接任人选且担心公司前景，董事会在黄仁勋 11 月 11 日辞职后于 11 月 22 日恢复其首席执行官职务。信中称，董事会于 11 月 12 日至 16 日与国家情报总监克莱顿、财政部长贝森特沟通，并在 11 月 22 日获副总统万斯的国家安全顾问西姆斯答复复职不构成国家安全风险后当天做出决定（以上说法转引自 Slashdot 对该信件的报道）。

telegram · zaihuapd · 12月19日 05:34

**「背景」** 黄仁勋于今年 11 月 11 日辞去英伟达首席执行官一职，11 月 22 日获董事会复任；这封说明信是写给美国参议员科里·布克（Cory Booker）的，其内容已由《纽约时报》等美国媒体报道。

**「影响」** 由于全球人工智能交易、基础设施供应链和主要股指都与黄仁勋的个人领导紧密相关，缺乏明确接班人计划带来的治理风险将直接波及持有英伟达股票或相关指数基金（包括养老账户）的投资者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html">Nvidia’s board tells Congress it had to bring Jensen Huang ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-says-had-reinstate-jensen-185950978.html?fr=sycsrp_catchall">Nvidia Says It Had to Reinstate Jensen Huang Because No One ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/resignation-reinstatement-huangs-market-impact-215600680.html?fr=sycsrp_catchall">From Resignation to Reinstatement: Huang&#x27;s Market Impact</a></li>
<li><a href="https://www.thestreet.com/investing/nvidia-jensen-huang-succession-risk">Nvidia&#x27;s reliance on Jensen Huang is now a real risk - TheStreet</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#CEO succession`, `#corporate governance`, `#US Congress`, `#Trump administration`

---