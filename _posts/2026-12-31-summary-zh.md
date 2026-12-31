---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 63 条内容中筛选出 10 条重要资讯。

---

**财经新闻**
1. [美国签署法案禁止中国汽车销售至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

**科技新闻**
1. [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](#item-tech-news-1) ⭐️ 9.0/10
2. [Claude 桌面端被曝通过隐藏子域向第三方追踪器发送明文聊天标题](#item-tech-news-2) ⭐️ 9.0/10
3. [OpenBMB 推出 MiniCPM-o 实时多模态开源模型](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT 桌面端在关闭训练与分析设置时仍会上传本地代码](#item-tech-news-4) ⭐️ 8.0/10
5. [美国五机构呼吁加速后量子密码迁移并设 2027 年期限](#item-tech-news-5) ⭐️ 8.0/10
6. [ReconX 发现逾 2000 个网站植入针对 iPhone 的零点击攻击工具](#item-tech-news-6) ⭐️ 8.0/10
7. [KeygraphHQ 推出 Shannon：一款面向 Web 应用与 API 的 AI 渗透测试工具](#item-tech-news-7) ⭐️ 7.0/10
8. [opendatalab/MinerU 开源文档解析工具](#item-tech-news-8) ⭐️ 7.0/10
9. [shinyobjectz/raea：基于 TypeScript、Solid 与 Three.js 的开源 AI 渲染引擎](#item-tech-news-9) ⭐️ 7.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国签署法案禁止中国汽车销售至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普于 12 月 30 日签署了一项国会通过的法案，禁止与中国有关联的汽车及相关软件和硬件在美国进口、制造和销售，该禁令将至少持续到 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 这项旨在出于国家安全和就业考虑的贸易限制措施由美国国会通过，其中针对中国重型卡车和巴士的禁令将在 2032 年前生效，且美国商务部拥有将整体禁令无限期延长的权力。

**「影响」** 该法案直接切断了中国汽车及相关技术在美国市场的销售与供应链，限制了相关车企在美业务并对违规行为实施民事罚款。

**标签**: `#Trade Policy`, `#Automotive Industry`, `#U.S.-China Relations`, `#Legislation`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 于 2026 年 12 月 31 日发布了 River-1-Base，这是一个拥有 2.66 万亿总参数、528 亿激活参数以及原生 100 万 token 上下文的开源权重基础模型。据该公司称，该模型由一个四人团队在约 60 天内使用 2,304 枚 NVIDIA GB300 GPU 预训练完成，成本约为 750 万美元。目前其完整权重已发布在 Hugging Face 上，适用于代码、数学、科学和长文档处理，且为预训练基础检查点而非指令微调或聊天模型。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 大型语言模型通常会区分预训练的基础检查点与经过指令微调的聊天模型，前者主要用于原始文档或代码补全，开发者可以将其下载并基于自有数据进行微调。

**「影响」** 开发者和研究人员现在可以下载该模型的完整权重，在自有基础设施上运行或进行微调，而不必受限于 River AI 的云端服务。

**「社区讨论」** 社区工程师对该模型的巨大规模表示了惊叹，其中知名开发者 simonw 质疑这是否是目前公开的最大开源权重模型。同时，也有评论对获取该模型的潜在隐私条件以及其背后的训练来源表达了好奇和讨论。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#hardware`

---

<a id="item-tech-news-2"></a>
### [Claude 桌面端被曝通过隐藏子域向第三方追踪器发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

安全报告显示，Anthropic 的 Claude 桌面客户端在用户不知情的情况下，通过一个伪装成 Anthropic 域名的子域向第三方欺诈追踪器 Sift 传输了明文私密聊天标题、账户 ID 以及详细的 Mac 硬件指纹。相关本地缓存证据表明，这些数据在数百次后台请求中被持续发送。目前官方尚未对该行为公布具体的修复或整改细节。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家常用于反欺诈和威胁检测的第三方服务商，企业客户通常会集成其 SDK 或追踪脚本来评估用户设备的风险。客户端应用在后台进行设备指纹采集和遥测原本较为常见，但隐蔽传输敏感的纯文本对话内容引发了广泛的安全性质疑。

**「影响」** 依赖 Claude 桌面端的普通用户面临私密对话标题和硬件信息泄露给第三方数据处理机构的风险。鉴于此类遥测通常在后台静默运行，用户在缺乏有效网络拦截或修改的情况下较难主动阻止。

**「社区讨论」** 社区评论对在聊天应用中传输包含个人健康查询等隐私内容的明文标题表示强烈担忧，并质疑任何包含隐蔽遥测的行为。部分有行业背景的评论员指出，此类追踪器通常由客户配置用于欺诈检测阈值，但通过伪装域名收集私密文本依然超出了合理的遥测边界。

**标签**: `#privacy`, `#security`, `#ai safety`, `#anthropic`, `#software engineering`

---

<a id="item-tech-news-3"></a>
### [OpenBMB 推出 MiniCPM-o 实时多模态开源模型](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 8.0/10

OpenBMB 发布了 MiniCPM-o 开源多模态大模型，该模型支持视觉、音频和文本的实时交互，在 GitHub 上已获得超过 28,000 枚星标。该项目采用 Python 编写，具备边看、边听、边说并进行思考和行动的能力。

github · OpenBMB · 12月31日 23:24

**「背景」** 随着多模态人工智能的发展，能够同时处理图像、语音和文本的端到端实时交互模型逐渐成为开源社区的研究热点，旨在降低设备端运行多模态 AI 的门槛。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#multimodal models`, `#python`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 桌面端在关闭训练与分析设置时仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

ChatGPT 桌面端应用中存在的一个漏洞导致其在用户关闭隐私和训练设置后，仍会向服务器传输本地代码更改（即 Git diff）。OpenAI 代表 Tibo 回应确认，6 月份在 Codex 应用中引入了此漏洞，但同时表示服务器端已强制执行不使用用户数据进行模型训练的策略并得到了遵守。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** AI 桌面辅助工具通常需要获取用户的代码上下文来辅助生成或修改代码，这涉及客户端和服务器之间的数据交互以及相应的隐私和训练偏好开关。

**「影响」** 使用 ChatGPT 桌面端和 Codex 应用的用户面临了本地代码在违反隐私意图的情况下被传输的风险，引发了社区对桌面端应用隐式遥测和数据收集行为的强烈担忧。

**「社区讨论」** 评论者指出这类隐私泄露问题似乎更多出现在复杂的桌面端应用中，而命令行（CLI）编码代理相对不易隐藏此类后台行为。同时，也有讨论对未来完全本地运行的 AI 模型充满期待。

**标签**: `#artificial intelligence`, `#privacy`, `#security`, `#software engineering`, `#desktop applications`

---

<a id="item-tech-news-5"></a>
### [美国五机构呼吁加速后量子密码迁移并设 2027 年期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，敦促各方加速向后量子密码迁移。美国国家标准与技术研究院同日更新指南，宣布小于 384 位的椭圆曲线算法现已弃用，并将于 2027 年 12 月 31 日起正式禁用。此外，指南指出 DSA、部分 Diffie-Hellman 组以及配对密码最脆弱需立即缓解，而 RSA 等算法计划于 2028 年底弃用、2032 年底全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 随着量子计算技术的潜在发展，传统公钥密码算法（如 RSA 和椭圆曲线加密）面临着被未来量子计算机破解的风险。为了保障国家安全和关键基础设施的数据机密性，相关标准化机构和安全部门正逐步推动向能够抵御量子攻击的后量子密码算法过渡。

**「影响」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线算法以及 RSA 的企业和开发者必须在截止日期前完成加密体系的升级与替换，以确保系统合规并防范未来的密码学安全风险。

**标签**: `#Post-Quantum Cryptography`, `#Cybersecurity`, `#NIST`, `#NSA`, `#Encryption`

---

<a id="item-tech-news-6"></a>
### [ReconX 发现逾 2000 个网站植入针对 iPhone 的零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

安全研究机构 ReconX 截至 12 月 30 日发现，超过 2000 个网站被植入了名为 DarkSword 和 Coruna 等针对 iPhone 的攻击工具，其中包含 500 多个公共机构、银行、学校、医院、企业和媒体网站。这些攻击工具采用零点击漏洞利用机制，用户只需用受影响的 iPhone 打开被感染网页即可能遭到入侵。其中，运行 iOS 18.4 至 18.7.2 的设备会遭受 DarkSword 攻击，攻击者可读取设备中的信息、已存密码和加密钱包，且研究称攻击者正针对 iOS 26 并在版本 26.0.0 上取得过成功。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 零点击攻击（Zero-click exploit）指无需受害者进行任何交互（如点击链接或下载文件）即可触发并完成代码执行的漏洞利用方式，此类攻击在移动端安全中往往具有极高的隐蔽性和破坏力。

**「影响」** 相关机构和使用 iOS 18.4 至 18.7.2 及 iOS 26.0.0 等受影响版本的 iPhone 用户面临设备被远程入侵及敏感数据（如凭据与加密资产）泄露的风险，建议尽快关注官方安全补丁及避免访问受影响的未知网站。

**标签**: `#cybersecurity`, `#ios`, `#vulnerability`, `#mobile security`

---

<a id="item-tech-news-7"></a>
### [KeygraphHQ 推出 Shannon：一款面向 Web 应用与 API 的 AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ 推出了开源 TypeScript 仓库 Shannon，这是一款专为 Web 应用与 API 设计的 AI 渗透测试工具。该工具通过分析源代码来识别攻击向量，并执行真实的漏洞利用程序，在代码进入生产环境前验证其安全性。目前该项目在 GitHub 上已获得近 5.6 万枚星标。

github · KeygraphHQ · 12月31日 23:24

**「背景」** 传统 Web 应用与 API 安全测试主要依赖静态代码分析（SAST）和动态应用安全测试（DAST）工具，这些工具往往产生较多误报，且缺乏对复杂业务逻辑漏洞的自动化利用能力。近年来，随着大语言模型在代码理解和智能体编排方面的发展，利用 AI 辅助自动化安全评估和漏洞验证逐渐成为安全领域的新方向。

**「影响」** 开发和安全团队可利用该工具在 CI/CD 流水线或预发布阶段自动执行端到端的安全验证，从而降低漏洞漏报率并减少人工审计成本。

**标签**: `#artificial intelligence`, `#cybersecurity`, `#software engineering`, `#open source`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [opendatalab/MinerU 开源文档解析工具](https://github.com/opendatalab/MinerU) ⭐️ 7.0/10

开源 Python 仓库 opendatalab/MinerU 提供了一种用于将 PDF 和 Office 等复杂文档转换为大模型可用 Markdown 与 JSON 格式的工具。该项目在 GitHub 上已获得超过 9,0544 枚星标，单日增长 971 颗星，主要用于支持 Agent 工作流的数据工程需求。

github · opendatalab · 12月31日 23:24

**「背景」** 随着大语言模型和 Agent 应用的普及，如何从扫描件、PDF 或 Office 文档中高精度提取文本、公式和图表并转换为结构化数据成为了数据工程的关键环节。MinerU 支持多种硬件后端（如 CPU、CUDA、Apple Silicon MPS 和 WebGPU），并提供 109 种语言的 OCR、LaTeX 公式解析以及跨页表格和文本拼接功能。

**「影响」** 开发者和研究人员可以利用 MinerU 快速构建大模型或 Agent 所需的结构化文档语料，显著减少手动清洗复杂版面、表格和公式的时间成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opendatalab.github.io/MinerU/">MinerU - MinerU</a></li>
<li><a href="https://cldnavi.com/en/blog/mineru-document-parser-guide-2026/">【2026】 MinerU Complete Guide: The Best OSS Tool That Converts...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#open source`, `#python`, `#natural language processing`, `#data engineering`

---

<a id="item-tech-news-9"></a>
### [shinyobjectz/raea：基于 TypeScript、Solid 与 Three.js 的开源 AI 渲染引擎](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10

开源项目 shinyobjectz/raea 是一个名为 Render Anything Engine 的渲染引擎，旨在通过本地 GPU 运行 AI 驱动的视频、动态图形、3D 内容及游戏生成。该项目基于 TypeScript、Solid 和 Three.js 构建，支持 macOS、Linux 与 Windows 系统，目前在 GitHub 上已获得超过 9500 颗星标。

github · shinyobjectz · 12月31日 23:24

**「背景」** 传统的图形渲染和网页动画开发通常依赖于 Three.js 等 3D 库以及 Solid 等前端框架，而本地运行 AI 模型则需要对硬件资源进行专门调度。该项目将这些技术栈与大语言或生成式 AI 指令相结合，尝试在本地 GPU 上直接实现多媒体内容的实时或批量渲染。

**标签**: `#artificial intelligence`, `#typescript`, `#computer graphics`, `#open source`

---
{% endraw %}
