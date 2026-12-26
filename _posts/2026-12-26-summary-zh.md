---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [谷歌称 Debian anacron 软件包被植入 root 权限后门](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 发布：新增多硬件模型支持与 FP8/NVFP4 KV cache 改进](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布:Rust 重写的去中心化 P2P 网络迎来里程碑版本](#item-tech-news-3) ⭐️ 7.0/10
4. [NixOS 用户发现伪装成 Nix 更新服务的后门，感染途径未明](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌称 Debian anacron 软件包被植入 root 权限后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

据 oss-security 邮件列表披露的信息，谷歌安全团队在审计 Debian 软件包时发现 anacron（定期执行计划任务的工具）的 2.3-46 至 2.3-53 版本被植入后门，可被用来以 root 权限运行一段约 4 KB 的未知载荷。报告称该后门自 2025 年 12 月起存在，隐藏在一处错误修复代码中，谷歌团队已在本地验证后门可以触发，并于 12 月 23 日通报 Debian。载荷的具体功能尚不清楚，报告推测其用于加载更多代码，消息中也未提及 Debian 的官方回应或修复版本。该信息目前经由 Telegram 频道转述，受影响用户需以 oss-security 原帖及 Debian 后续安全公告确认细节。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Debian、Ubuntu、Kali Linux 等多个 Linux 发行版随附的定时任务组件，本次发现的后门问题已被分配编号 CVE-2026-159651。根据漏洞描述，对系统只有有限访问权限、但能在 /tmp 目录创建出匹配特定 SHA-256 哈希内容的本地用户即可触发该后门，并将自身权限提升至 root；受影响版本还包括 Ubuntu 26.10（Stonking）中的 2.3-50ubuntu1。安全厂商 Tenable 的说明同时指出，Debian stable 与 Ubuntu LTS 等主流稳定版本并不受此后门影响。

**「影响与应对」** 运行 anacron 2.3-46 至 2.3-53 的 Debian 及 Ubuntu、Kali Linux 等衍生发行版系统面临本地提权风险：据 BleepingComputer 报道，已在系统上获得有限访问权限的攻击者可借助该后门以 root 权限运行特定代码。系统管理员应尽快核查本机 anacron 版本，通报方在公告中附带了可用于检测安装是否受影响的 Python 脚本。由于该后门自 2025 年 12 月起藏在一项错误修复中、已存在约一年且载荷用途不明，长期运行受影响版本的系统即使完成升级，也应对是否已被实际利用进行排查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://lwn.net/Articles/1116500/">Anacron backdoor discovered in Debian - lwn.net</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**标签**: `#security`, `#debian`, `#supply-chain`, `#backdoor`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：新增多硬件模型支持与 FP8/NVFP4 KV cache 改进](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

开源大模型推理引擎 vLLM 于 12 月 25 日发布 v0.36.0,包含来自 427 名贡献者\(其中 107 位新人\)的 1,055 个提交,新增 Qwen4 MoE\(覆盖 NVIDIA、AMD ROCm 与 Intel XPU\)、Amazon-FMR Ergo\(MI350X/MI355X 在列\)、Molmo3 多模态、Cohere Transcribe 2.0 与 Sirocco-ASR-v1、SigLIP2 NaFlex 等一批模型支持。效率方面,该版本在 Hopper SM90 上通过 FlashAttention 4 提供原生 FP8 KV cache 注意力,新增 NVFP4 KV cache\(全注意力层\)与 FP8 滑窗层的组合及 \`--attention-backend CAKE\` 选项,并据发布说明实现 GLM-5.3-Flash 专用解码 +11.8–12.0% 端到端吞吐、Humming WNA16 线性核 1.1–3.4 倍吞吐、约 3 倍提速的精确 Triton top-k/top-p 采样器等 NVIDIA 性能改进。服务端新增 Anthropic 兼容的 \`/v1/messages\` 端点、beam search 与 gRPC KV cache 事件流;发布物包括 CUDA 13.2 的 cp311-abi3 wheel\(\`pip install vllm\`\)、ROCm 10.1\(升级至 PyTorch 2.14\)与 XPU wheel,以及 \`vllm/vllm-openai:v0.36.0\` 等各平台 Docker 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是目前使用最广泛的开源大语言模型推理引擎之一，以较高的频率滚动发布次要版本，本次更新即由社区贡献者以大量拉取请求的形式合入。KV 缓存（KV cache）在自回归生成过程中保存注意力层的键（Key）与值（Value）张量，其显存占用随上下文长度和并发请求数增长，常成为限制吞吐量与最大上下文长度的瓶颈。因此，将 KV 缓存压缩为 FP8 或 NVIDIA 的 4 位浮点格式 NVFP4 等低精度格式，可以在不改动模型权重的情况下降低显存占用，进而在同等显存下支撑更长上下文或更大并发批量，这也是理解本版本 FP8/NVFP4 KV 缓存相关改进的技术前提。

**「影响与升级事项」** 对已在运行 vLLM 的团队,升级路径是现成的:执行 \`pip install vllm\` 或拉取对应平台的 v0.36.0 Docker 镜像即可;在 Hopper GPU 上希望压缩 KV cache 的部署现在可以使用原生 FP8/NVFP4 KV cache 支持,依赖 Anthropic SDK 的客户端则可直接对接新的 \`/v1/messages\` 端点。需要注意的兼容性变化包括:ROCm 用户需迁移到 ROCm 10.1 与 PyTorch 2.14 镜像,wheel 采用 cp311-abi3 标签\(面向 Python 3.11+ ABI\),且原生 gpt-oss Harmony 渲染器取代了原有的 \`oss-harmony\`。

**标签**: `#vllm`, `#llm-inference`, `#kv-cache`, `#quantization`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布:Rust 重写的去中心化 P2P 网络迎来里程碑版本](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 迎来了 1.0 版本,这一以抗审查为目标的去中心化点对点网络由此达到里程碑式的正式版。据社区讨论,新版由项目原始创始人 Ian Clarke 用 Rust 重写:此前的 Java 版 Freenet 已在数年前更名为 Hyphanet,而名为 Locutus 的项目则改用了 Freenet 这一名称。该发布在 Hacker News 上引发 775 分、266 条评论的热烈讨论,焦点集中在匿名性保证是否足够,以及软件安装与卸载行为的侵入性问题上。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「Freenet 名称的沿革」** Freenet 是 Ian Clarke 于 2000 年代初创建的老牌抗审查点对点网络，其原始项目后来更名为 Hyphanet，更名之前发表的学术与技术文献仍以 Freenet 指称这套系统。据官方历史页面记载，经过一年多争论，身为 Freenet 架构师和 Freenet 非营利组织主席的 Clarke 决定将新项目 Locutus 更名为 Freenet 2023，同时把原 Freenet 独立为 Hyphanet，以便把资源集中到新架构上。换言之，本次发布的 Freenet 1.0 是这套新架构的 1.0 版本——官方称其为“万维网的去中心化替代品”，开发者可在没有服务器、且包括应用创作者在内的任何人都无法对用户拥有固有控制权的情况下构建实时应用——而非许多读者记忆中早年的那套实现；据社区评论，旧版以 Java 编写，新实现则是 Rust 重写。

**「名称分裂与早期部署注意事项」** 对潜在用户而言,最直接的兼容性影响是名称分裂:新版 Freenet 1.0 定位为无中心服务器的实时去中心化应用\(dApp\)平台,而以静态网页和文件存储为主的经典版 Freenet 已于 2023 年更名为 Hyphanet,想继续使用原有匿名文件共享功能的用户需要转向 Hyphanet。此外,一位早期用户报告,执行 \`freenet service uninstall\` 并关闭 Mac 应用后服务进程仍未停止,最终需手动删除软件以 root 权限创建的符号链接才能彻底清理;考虑在自己机器上部署的用户应留意这一卸载体验问题。

**「社区讨论」** 提交者认为,如果不能提供强匿名性,Freenet 相对于它所依附的普通互联网就失去了独特卖点,并主张匿名性同时孕育非法内容与真正的自由言论,二者是&quot;同一枚硬币的两面&quot;。用户 nperez 则报告了糟糕的维护体验:执行 \`freenet service uninstall\` 并关闭 Mac 应用后服务仍在运行,最终需借助 Claude Code 才彻底清理,还发现需要手动删除的 root 权限符号链接,直言当前版本&quot;侵入性太强&quot;;另有评论者称项目白皮书晦涩难懂并请求更通俗的解释,还有人赞赏其基于 WebAssembly 的设计,但担忧各平台定制 ABI 造成的工具链碎片化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-freenet-1-0-decentralized-network/">Freenet 1.0 Released: A New Take on Decentralized Networks</a></li>

</ul>
</details>

**标签**: `#decentralization`, `#peer-to-peer`, `#privacy`, `#rust`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [NixOS 用户发现伪装成 Nix 更新服务的后门，感染途径未明](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 用户在官方 NixOS Discourse 论坛发帖，称在自己笔记本上发现了一个伪装成“Nix 更新服务”的后门；据社区讨论与分析，该恶意程序是一个静态链接的 Go 二进制文件。感染途径目前尚未确认，也没有证据表明攻击针对 Nix 官方渠道——社区猜测可能与 curl\|sh 安装脚本或可疑的 agent 代理有关，且不排除是用户自行安装了恶意软件，该后门与 NixOS 本身的关系同样存疑。该报告于 12 月 25 日经 Hacker News 传播，引发约 419 条评论的争论，核心分歧在于这是否反映 NixOS 特有的安全问题。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景：NixOS 与伪装的更新服务」** NixOS 是一个围绕 Nix 包管理器构建的 Linux 发行版，使用 Nix 函数式编程语言进行声明式配置，系统软件由该包管理器统一管理。根据原帖作者的排查记录，这个伪装成 &quot;nix-update&quot; 服务的恶意程序是位于 ~/.local/share/nix/ 目录下约 12 MB 的静态链接 Go 二进制文件，于 2026-10-22 22:04 至 22:07 间以脚本化方式写入（约 95 秒内写入二进制，随后创建定时器与服务并执行 chmod 和 daemon-reload），而 bash 历史、SSH 登录、cron 和代理日志中均无痕迹，机器上也未启用 auditd。

**「实际影响」** 由于该后门是静态链接的 Go 二进制,它同样可以感染其他 Linux 发行版,受影响面并不限于 NixOS 用户;据发帖人描述\(经 Huntress 的汇总报道转述\),它以用户级 systemd 定时器运行混淆的反向隧道程序,杀毒软件大多未能检出,且感染入口至今不明。受影响用户可采取的具体动作是检查本机的用户级 systemd 定时器与服务,不要仅凭名称\(如&quot;更新服务&quot;\)信任后台任务,并对 curl\|sh 式安装脚本保持警惕——社区将可能的感染途径归咎于这类习惯,但目前没有证据表明攻击针对官方 Nix 渠道。

**「社区讨论」** 讨论焦点集中在感染途径而非 NixOS 本身：wint3rmute 与 tiffanyh 认为静态链接的 Go 恶意程序同样能感染任何 Linux 系统，很可能是终端用户自行安装了恶意软件，与发行版无关；cromka 则将矛头指向 Linux 社区日益普遍的 curl\|sh 安装习惯（并称 VSCode、Claude 等厂商已不再提供发行版专用仓库），tescreal 猜测感染源自可疑的 agent 代理，并质疑传统分发渠道的失陷是否正在增多。另有评论者追问在当前威胁环境下，现有操作系统对普通用户是否还足够安全——以上均为个人观点，事件本身尚无定论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS - Wikipedia</a></li>
<li><a href="https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793">Found a backdoor on my NixOS laptop disguised as a &quot; nix - update ...&quot;</a></li>
<li><a href="https://www.huntress.com/blog/peerblight-linux-backdoor-exploits-react2shell">PeerBlight Linux Backdoor Exploits React2Shell CVE-2025-55182 Backdoor:Linux/Agent threat description - Microsoft Security ... NixOS user reports backdoor posing as a nix-update service AI-Powered Espionage Campaign Targets Government Linux ... BRICKSTORM Backdoor Another BRICKSTORM: Stealthy Backdoor Enabling Espionage into ...</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#nixos`, `#supply-chain`, `#linux`

---