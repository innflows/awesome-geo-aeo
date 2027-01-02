# Awesome GEO & AEO（中文版） [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Validate Benchmarks & Templates](https://github.com/innflows/awesome-geo-aeo/actions/workflows/validate.yml/badge.svg)](https://github.com/innflows/awesome-geo-aeo/actions/workflows/validate.yml) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)

<p align="center">
  <img src="./assets/hero-banner.svg" alt="Awesome GEO & AEO — AI 搜索三道检索与引用门控架构图" width="100%">
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="./benchmarks/README.md">开源 CSV 基准数据集</a> · <a href="./reference/ai-crawlers-matrix.md">AI 爬虫技术矩阵</a> · <a href="./templates/">生产级配置模板</a> · <a href="https://www.innflows.com/tools/ai-readiness-checker">免费在线检测工具</a>
</p>

> 面向工程与增长团队的 **生成式引擎优化（GEO）** 与 **答案引擎优化（AEO）** 权威开源手册与实证数据仓库——系统梳理如何让品牌、产品与技术文档在 **ChatGPT Search、Google Gemini、Google AI Overviews、Google AI Mode、Perplexity、Claude、Copilot、Grok、DeepSeek、通义千问（Qwen）** 等生成式搜索中被准确发现、检索召回与引用。

---

## 目录

1. [SEO vs. AEO vs. GEO：底层检索架构差异](#1-seo-vs-aeo-vs-geo底层检索架构差异)
2. [2026 主流 AI 搜索爬虫与训练爬虫官方规范](#2-2026-主流-ai-搜索爬虫与训练爬虫官方规范)
3. [开源实证基准与可引用 CSV 数据集 (`benchmarks/`)](#3-开源实证基准与可引用-csv-数据集-benchmarks)
4. [顶会与同行评审学术论文精选 (2023–2026)](#4-顶会与同行评审学术论文精选-20232026)
5. [官方搜索文档与行业实证报告](#5-官方搜索文档与行业实证报告)
6. [GEO / AEO 工具与平台生态矩阵](#6-geo--aeo-工具与平台生态矩阵)
7. [可直接复用的生产级配置模板 (`templates/`)](#7-可直接复用的生产级配置模板-templates)
8. [10 项官网 AI 就绪度工程自检清单](#8-10-项官网-ai-就绪度工程自检清单)
9. [贡献指南与引用说明](#9-贡献指南与引用说明)

---

## 1. SEO vs. AEO vs. GEO：底层检索架构差异

联网大模型并非简单照搬传统搜索的“十条蓝链”，而是经过 **三道门控组成的检索增强生成（RAG）管线**：

1. **第一道门（抓取与边缘准入 Gate 01）**：非 JS 的 HTTP 检索器能否顺利读取页面（不被 `robots.txt` 误封、不被 Cloudflare / Vercel 防火墙返回 `403/429`，并能高效解析 `/llms.txt` 与 `/sitemap.xml`）。
2. **第二道门（查询扇出与候选召回 Gate 02 · Query Fan-Out）**：模型将用户提问改写为 `2–5+` 条底层搜索词——**ChatGPT 在 `44.5%` 的搜索中使用 `site:` 定向核验特定域名**，而 **Gemini `0%` 使用 `site:`，高达 `59.7%` 检索 `best/top/vs` 多品牌横评榜**，同时在无品牌品类词中受“预训练头部品牌先验门控（Brand Prior Gate）”强烈影响。
3. **第三道门（正文提取与实体采信 Gate 03）**：首屏 SSR HTML 是否直接输出规格参数表与定价（未藏在客户端点击 Tab 后），是否具备带稳定 `@id` 与 `sameAs` 互链的 `Schema.org` JSON-LD 实体图谱。

---

## 2. 2026 主流 AI 搜索爬虫与训练爬虫官方规范

各大模型厂商均已将 **「实时搜索与引用爬虫」** 与 **「基座模型预训练爬虫」** 拆分为不同的 `User-Agent`。切忌在 `robots.txt` 中一刀切屏蔽所有 AI 爬虫，否则即使本意只是拒绝语料训练，也会导致品牌在 ChatGPT / Perplexity / Claude 回答中彻底失去引用。

👉 **完整 18 款爬虫技术速查表与 WAF 放行指南**：[`reference/ai-crawlers-matrix.md`](./reference/ai-crawlers-matrix.md)

| 厂商 | 实时搜索与引用爬虫（**建议保持 `Allow`**） | 基座训练爬虫（*可按合规策略单独限制*） | 官方核验源 |
| :--- | :--- | :--- | :--- |
| **OpenAI** | `OAI-SearchBot`, `ChatGPT-User` | `GPTBot` | [OpenAI 官方爬虫文档](https://platform.openai.com/docs/bots) (`openai.com/searchbot.json`) |
| **Anthropic** | `Claude-SearchBot`, `Claude-User` | `ClaudeBot` | [Anthropic 爬虫说明](https://support.anthropic.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| **Google** | `Googlebot` | `Google-Extended` | [Google 常见抓取工具](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers) |
| **Perplexity** | `PerplexityBot`, `Perplexity-User` | *(与搜索索引独立)* | [Perplexity Bots 文档](https://docs.perplexity.ai/guides/bots) (`perplexity.ai/perplexitybot.json`) |
| **Microsoft** | `Bingbot` | — | [Bingbot 官方验证](https://www.bing.com/webmasters/help/verifying-bingbot-3905dc26) |
| **Apple** | `Applebot` | `Applebot-Extended` | [Applebot 官方文档](https://support.apple.com/en-us/119829) |

---

## 3. 开源实证基准与可引用 CSV 数据集 (`benchmarks/`)

本仓库开源托管三项大规模实证研究的脱敏宏观统计与逐站审计 CSV 数据集，方便研究人员、技术团队与行业媒体直接校验与引用（详见 [`benchmarks/README.md`](./benchmarks/README.md)）：

### 数据集 A — ChatGPT 与 Gemini 36,000+ 原生 Fan-Out 搜索词实证对比

- **数据文件**：[`benchmarks/fanout-query-mechanics-2026.csv`](./benchmarks/fanout-query-mechanics-2026.csv) · [`benchmarks/chatgpt-site-operator-targets-2026.csv`](./benchmarks/chatgpt-site-operator-targets-2026.csv)
- **完整英文报告**：[How ChatGPT and Gemini Actually Search the Web: Analyzing 36,000+ Native Fan-Out Queries](https://www.innflows.com/blog/seo/how-chatgpt-and-gemini-search-the-web-36k-query-study)

| 核心指标 | ChatGPT (OpenAI 联网搜索) | Gemini (Google Search Grounding) | 对 GEO 内容与工程的实战启示 |
| :--- | :---: | :---: | :--- |
| **样本规模** | `~6,100` 次回答 / `22,000+` 搜索词 | `~5,600` 次回答 / `13,000+` 搜索词 | 基于底层真实发出的原生 Web Search 检索词统计 |
| **平均每次回答搜索次数** | **`3.68` 次**（中位数 `3.0`） | **`2.32` 次**（中位数 `2.0`） | Gemini 超 `77%` 的回答只搜 2 次且无二次追查，首轮不进前排即出局 |
| **`site:` 域名限定符占比** | **`44.5%`**（其中 `62.8%` 指向品牌官网） | **`0.0%`** | ChatGPT 高频定向核验官网规格与价格，首屏 SSR 缺失会导致核验失败 |
| **`best` / `top` 榜单修饰词** | `19.2%` | **`42.7%`** | Gemini 高度依赖多品牌选型榜单页 |
| **`vs` / `comparison` 对比词** | `4.6%` | **`17.0%`** | 结构化竞品对比表在 Gemini 上的召回匹配率高出 `3.7 倍` |
| **显式年份词 (`2025`/`2026`)** | **`21.9%`** | `2.7%` | 标题与小节明确标注当前年份可精准承接超五分之一的 ChatGPT 检索 |

### 数据集 B — 100 家公开 B2B SaaS 官网 AI 搜索就绪度基准测试（2026 年 11 月）

- **数据文件**：[`benchmarks/b2b-saas-ai-readiness-2026.csv`](./benchmarks/b2b-saas-ai-readiness-2026.csv) · [`benchmarks/b2b-saas-schema-coverage-2026.csv`](./benchmarks/b2b-saas-schema-coverage-2026.csv)
- **完整英文报告**：[State of B2B SaaS AI Search Readiness (Nov 2026): Auditing 100 Public Websites](https://www.innflows.com/blog/seo/state-of-b2b-saas-ai-search-readiness-100-website-study)
- **核心结论**：
  - **`72.0%`（72/100）** 的 B2B SaaS 根域名已上线有效 `/llms.txt`（开发者工具赛道高达 **`90%`**，中位大小 `14.9 KB`、中位外链 `86` 条）；
  - **`0.0%`（0/95）** 在 `robots.txt` 中封禁 AI 搜索爬虫，但 **`7.0%`（7/100）在 Cloudflare / Vercel WAF 边缘层对非 JS HTTP 检索器误返回 `403/429`**；
  - 可达官网中 `79.6%` 部署了 JSON-LD，但 **`76.3%` 缺失 `SoftwareApplication` 结构化软件分类与定价声明**。

### 数据集 C — 5 大行业 250 家头部网站 AI 爬虫与搜索就绪度实测（2026 年 12 月）

- **数据文件**：[`benchmarks/cross-industry-ai-readiness-250-domains-2026.csv`](./benchmarks/cross-industry-ai-readiness-250-domains-2026.csv) · [`benchmarks/cross-industry-ai-readiness-summary-2026.csv`](./benchmarks/cross-industry-ai-readiness-summary-2026.csv)
- **完整英文报告**：[The 2026 State of AI Crawler & Search Readiness: Live Technical Audit of 250 Top Websites Across 5 Industries](https://www.innflows.com/blog/seo/state-of-ai-crawler-search-readiness-250-website-benchmark-2026)

| 行业分组（每组 `n = 50`） | 纯 HTTP `200` 可达 | 有效 `/llms.txt` | 禁 `GPTBot` 训练 | 禁 `OAI-SearchBot` 搜索 | 部署 JSON-LD（占可达站） | 可达站平均就绪分（`/100`） |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **B2B SaaS 与开发者工具** | **`92.0%`** (46/50) | **`72.0%`** (36/50) | `2.0%` (1/50) | `2.0%` (1/50) | **`84.8%`** (39/46) | **`93.8`** |
| **AI 与科技平台** | `84.0%` (42/50) | `40.0%` (20/50) | `4.0%` (2/50) | `2.0%` (1/50) | `64.3%` (27/42) | `82.9` |
| **金融科技、出行与企业服务** | `68.0%` (34/50) | `36.0%` (18/50) | `4.0%` (2/50) | **`0.0%`** (0/50) | `64.7%` (22/34) | `81.1` |
| **新闻媒体与内容出版** | `62.0%` (31/50) | `12.0%` (6/50) | **`40.0%`** (20/50) | **`20.0%`** (10/50) | `77.4%` (24/31) | `72.9` |
| **电商与消费零售** | `48.0%` (24/50) | `16.0%` (8/50) | `6.0%` (3/50) | `2.0%` (1/50) | `50.0%` (12/24) | `71.4` |
| **全部 250 家受测网站** | **`70.8%` (177/250)** | **`35.2%` (88/250)** | **`11.2%` (28/250)** | **`5.2%` (13/250)** | **`70.1%` (124/177)** | **`82.1`** |

> **跨行业关键发现**：`15` 家头部媒体与平台在 `robots.txt` 中精准屏蔽 `GPTBot` 预训练抓取、同时对 `OAI-SearchBot` 保持开放以保留实时引用；`8.0%`（20/250）在 `/llms.txt` 路径上错误返回 `HTTP 200` 的前端 SPA HTML 壳页；`23.6%` 对非浏览器纯 HTTP 请求返回 `401/403/405/429`。

---

## 4. 顶会与同行评审学术论文精选 (2023–2026)

> 📚 **完整 78 篇论文逐篇深度拆解、CSV/BibTeX 文献库与《2023–2026 体系化综述》**：请访问姊妹专仓 **[`innflows/geo-aeo-papers`](https://github.com/innflows/geo-aeo-papers)**（[中文体系化综述 `SURVEY_CN.md`](https://github.com/innflows/geo-aeo-papers/blob/main/SURVEY_CN.md) · [78 篇逐篇中文解析 `README_CN.md`](https://github.com/innflows/geo-aeo-papers/blob/main/README_CN.md)）

### 基础范式、检索引用机制与测量理论

- **[GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735)** *(KDD 2024 · Princeton / Georgia Tech / Allen AI)* — 提出首个系统化 GEO 框架与 `GEO-bench` 基准，证实补充权威引用、定量统计数据与引语可将生成式搜索可见度提升最高达 `40%`，而传统关键词堆砌反而负向降权。
- **[C-SEO Bench: Does Conversational SEO Work?](https://openreview.net/forum?id=oTeixD3oZO)** *(NeurIPS 2025)* — 在多方同时优化的博弈视角下评估对话式搜索改写，揭示底层检索排序位置与事实信息密度依然是不可绕过的基石。
- **[AutoGEO](https://openreview.net/forum?id=K8EinVWtUB)** *(ICLR 2026 · CMU)* — 从生成式引擎真实偏好中自动归纳文档重写规则，在保持事实一致性的前提下提升采信率。
- **[FeatGEO: Feature-Level Multi-Objective Optimization for Generative Citation Visibility](https://aclanthology.org/2026.acl-long.929/)** *(ACL 2026)* — 证明 AI 引用概率主要取决于文档级结构特征与信息完备度，而非黑盒字词扰动。
- **[E-GEO: A Testbed for Generative Engine Optimization in E-Commerce](https://arxiv.org/abs/2511.20867)** *(NeurIPS 2026 Evaluations & Datasets)* — 基于 `7,000+`（扩展版 `13,746`）条真实电商查询评估 15 种商品页 GEO 策略，发现不同优化路径最终收敛于可核验规格参数与适用边界说明。
- **[Optimizing Educational Content for AI Citation: A Multi-Design Field Study](https://doi.org/10.3390/bdcc10120423)** *(MDPI BDCC 2026 · 630 页 18 个月随机对照田野实验)* — 跨 4 大生成式 AI 官方 API 证实，组合式 GEO 改造（JSON-LD、实体锚定、引用补强与事实扩展）使精确 URL 月均引用量提升 **`+210.2%`**（`1.08 → 3.35` 次/页/月）。
- **[Generative AI Search Boosts Perceived Result Quality Regardless of Information Availability](https://arxiv.org/abs/2612.08402)** *(arXiv 2026 · Cornell Tech)* — 覆盖全美 `3,000+` 县的 Google AI Overviews 审计结合 `N = 1,971` 随机对照实验，证实 AI 概览显著提升用户感知可信度但降低了对原始出处链接的点击意愿。
- **[Form Bias in Information Retrieval and RAG](https://arxiv.org/abs/2612.24877)** *(AAAI 2027 FrontierIR 研讨会 · 港中深)* — 系统梳理检索与 RAG 中的“形式偏好”：神经检索器在 `16` 个数据集上普遍将 LLM 改写稿排在人工原文之前，`10` 种语言嵌入模型显著偏好文档前部证据，冗长改写使选中率每标准差最高提升 `38%`，但篡改事实的改写会导致回答准确率下降超 `10` 个百分点。
- **[What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO](https://arxiv.org/abs/2612.20318)** *(arXiv 2026 · `60,480` 次品牌判定)* — 预注册方差分解证实提及变异中 `51.4%` 来自品牌自身、`29.6%` 来自“品牌 × 具体问题匹配度”（日期仅占 `3.0%`）；20 题面板下固定题库需变动 `18.1` 个百分点（换题则高达 `30.6` 个百分点）才超出测量噪声，且模型小版本升级显著扰动排名（`τ_b = 0.78` vs `0.90`）。
- **[Query Trees: A Measurement Theory for Auditing Brands in Generative Answers](https://arxiv.org/abs/2612.22548)** *(arXiv 2026 · `11,376` 条跨引擎回答)* — 建立品牌审计查询树与层流族汇总定理：证明文本/向量相似度无法预测答案分布等价性，单题重复重跑无法突破“措辞间方差下界”，`±10` 分精度需在根节点与一级类目汇总层达成。
- **[Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations](https://arxiv.org/abs/2610.15382)** *(arXiv 2026 v2 · `GPT-5.2` 至 `GPT-5.5`)* — 追踪生产级 ChatGPT Web 检索到引用全链路：*Thinking* 模式多轮检索而 *Instant* 单轮检索，视频与论坛站在候选池中更少被最终引用；合并 Google Search 与 Responses API 外部代理仅能召回约 `25%` 的精确被引 URL，但在域名与品牌实体粒度吻合度显著更高（候选池内预测 `AUC > 0.74`）。
- **[What Drives AI Citations? Content, Retrieval and Model Knowledge in GEO](https://arxiv.org/abs/2610.15033)** *(arXiv 2026 · 多伦多大学，`158,099` 回答 / `468,037` 引用)* — 控制同站固定效应后，检索回放变量解释同域名页面引用差异的约 `32%`，而表面排版特征仅占约 `2.8%`，证实问题对齐的标题与检索覆盖度优先于单纯套用 FAQ/Schema 外壳。
- **[What does `utm_source=chatgpt.com` on a visit prove?](https://arxiv.org/abs/2612.28568)** *(arXiv 2026 · 受控归因实测)* — 证实 ChatGPT Web 在回答点击中 `20/20` 附加 `utm_source=chatgpt.com`（无 `Referer`），但对用户粘贴回显的未抓取页乃至 `HTTP 404` 链接同样 `5/5` 自动附加该参数；同期 Claude Web `0/35` 发送 UTM 或 `Referer`（落入 Direct 暗流量），Perplexity 与 Gemini 仅发 `Referer` 不加 UTM。
- **[Temporal Dynamics of Topical Relevance](https://arxiv.org/abs/2612.18447)** *(ECIR 2027 Full Paper · 科隆应用技术大学 / GESIS)* — 纵向对比 `20` 个动态与 `10` 个稳定话题：动态话题 SERP 一天后平均替换 `47.5%` 结果，且仅 `27%` 触发 Google **AI Overviews**（稳定话题高达 `73%`），同时 `3` 个大模型的合成评分均未能复现 `60%` 的人工时效相关性标签漂移。

### 知识冲突、证据问责与对抗鲁棒性

- **[ConflictBank](https://arxiv.org/abs/2408.12076)** *(NeurIPS 2024 · `740 万` 声明-证据对)* — 研究大模型在“预训练内部记忆”与“外部检索网页证据”冲突时的仲裁机制。
- **[TRIDENT: Post-Selection Evidence Accountability for Token-Efficient RAG](https://arxiv.org/abs/2612.25259)** *(arXiv 2026)* — 揭示离线随机样本校准的引用核验器在面对检索筛选后的高相似候选片段时会出现“选择后假阳性膨胀”，提出带显式弃权（Abstain）的查询级 Bonferroni FWER 支撑证书机制。
- **[A Legion of Unruly Robots! 商业聊天机器人 `robots.txt` 合规 120 天蜜罐审计](https://arxiv.org/abs/2612.05667)** *(arXiv 2026 · `51,302` 次探测)* — 覆盖 6 大商业聊天机器人 API 的受控蜜罐审计：首发即设 `robots.txt` 限制可使 4/6 家平台显著收敛（1 家仍无视），但**已索引后再撤回授权几乎无效**，根因在于读取 `robots.txt` 的爬虫与对话实时取数代理属于两套独立管线。
- **[When Retrieval Becomes Authority: RAG 检索诱导「认识论漂移」](https://arxiv.org/abs/2612.34833)** *(arXiv 2026 · Gemini / Perplexity / ChatGPT 受控审计)* — 污染检索在不触发安全/毒性信号的前提下使事实率从 `0.841` 跌至 `0.551`，并将 `46/90` 回答推向高风险虚假背书；引入 `Shielded RAG` 指令可将高风险背书降至 `0/90` 并恢复事实率至 `0.767`。
- **[GEO-Bench: Benchmarking Ranking Manipulation in Generative Engine Optimization](https://arxiv.org/abs/2605.29107)** *(arXiv 2026)* — 从有效性与隐蔽性双维度对比白帽结构化优化与对抗性操纵。
- **[GASLITE](https://arxiv.org/abs/2412.20953)** & **[Strategic Text Sequences](https://arxiv.org/abs/2406.18382)** *(arXiv 2024)* — 揭示稠密检索投毒与隐藏提示词注入风险，印证可持续的品牌 GEO 必须建立在透明白帽结构与权威域名共现之上。

---

## 5. 官方搜索文档与行业实证报告

### 官方标准与平台技术指南

- **[Google Search Central — 在 AI 搜索体验中取得成功](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search)** — Google 官方针对 AI Overviews 与 AI Mode 的抓取、结构化数据一致性与原创内容指南。
- **[OpenAI — 官方爬虫体系说明 (`OAI-SearchBot`, `ChatGPT-User`, `GPTBot`)](https://platform.openai.com/docs/bots)** — ChatGPT 搜索引用放行规则与官方可验证 IP 段列表。
- **[OpenAI — ChatGPT Search 网页推荐、排序与个性化官方说明](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization)** *(OpenAI Help Center, 2026-12)* — OpenAI 首次官方完整文档化 ChatGPT Search 排序三要素（**相关性 Relevance、时效性 Recency、意图 Intent**）、Query Fan-Out 与第三方搜索源协同机制，以及 Memory / 自定义指令 / 连接应用的个性化影响（官方建议使用 Temporary Chats 获取无偏基准）。
- **[Cloudflare — AI Bots 识别与边缘防护文档](https://developers.cloudflare.com/bots/concepts/bot/#ai-bots)** — 在 CDN/WAF 层区分“已验证 AI 搜索爬虫”与“未授权训练抓取器”、避免误拦实时搜索引用的官方配置说明。
- **[`llms.txt` 官方协议提案 (`llmstxt.org`)](https://llmstxt.org/)** — 面向大语言模型在 `/llms.txt` 与 `/llms-full.txt` 提供轻量级 Markdown 站点索引的社区标准。
- **[RFC 9309 — Robots 排除协议国际标准](https://www.rfc-editor.org/rfc/rfc9309.html)** — 包含最长路径匹配优先级、通配符与 `$` 结尾锚点规范。
- **[Schema.org 结构化数据词表](https://schema.org/docs/schemas.html)** — `Organization`、`SoftwareApplication`、`Product`、`Article`、`FAQPage` 与 `@id` 实体互链规范。

### 行业大规模实证报告

- **[2026 跨行业 250 家头部网站 AI 爬虫与搜索就绪度报告](https://www.innflows.com/blog/seo/state-of-ai-crawler-search-readiness-250-website-benchmark-2026)** *(Innflows Research, 2026-12)* — 横跨 5 大行业实测 `robots.txt` 搜索/训练分流、CDN/WAF 非浏览器拦截、`/llms.txt` SPA 软 404 与 JSON-LD 实体图谱。
- **[ChatGPT 与 Gemini 如何搜索互联网：36,000+ 原生 Fan-Out 查询实证](https://www.innflows.com/blog/seo/how-chatgpt-and-gemini-search-the-web-36k-query-study)** *(Innflows Research, 2026-11)* — 揭示搜索预算差异、`44.5%` vs `0.0%` `site:` 不对称性及头部品牌先验门控。
- **[B2B SaaS 官网 AI 搜索就绪度基准报告（100 家分层抽样审计）](https://www.innflows.com/blog/seo/state-of-b2b-saas-ai-search-readiness-100-website-study)** *(Innflows Research, 2026-11)* — 五大 SaaS 细分赛道的 HTTP、WAF、`/llms.txt` 与 JSON-LD 深度体检。
- **[Conductor 2026 AEO / GEO 行业基准报告](https://www.conductor.com/academy/aeo-geo-benchmarks-report/)** *(Conductor, 2026)* — 覆盖 `13,770` 个企业域名的 AI 引流占比与引用份额分析。
- **[Vercel 团队如何面向 LLM 与 AI 搜索改造技术 SEO](https://vercel.com/blog/how-were-adapting-seo-for-llms-and-ai-search)** *(Vercel Engineering)* — 一线工程团队关于 SSR 载荷精简、文档结构化与 AI 爬虫遥测的实战复盘。
- **[Staila 会计软件 AI 推荐实证研究（50 题 / 150 份回答）](https://staila.app/reports/accounting-software)** *(Staila, 2026-12)* — 基于 ChatGPT、Gemini 与 Claude 官方 API 评测 50 个中小企业采购问题：前五品牌占 `70%` 提及量，QuickBooks 在 `141` 份回答中 `88` 次居首；逐条回答 CSV 数据以 CC BY 4.0 开源发布于 [Hugging Face](https://huggingface.co/datasets/staila/ai-recommendations-accounting-software)。
- **[The Absence Index 软件品类推荐基准（140 题 / 2,095 份回答）](https://doi.org/10.5281/zenodo.22907695)** *(Broadcastwell, 2026-09)* — 横跨 `14` 个软件品类向 ChatGPT、Claude、Perplexity、Google AI Overviews 与 Google AI Mode 各运行 `3` 轮提问，统计 `286` 家软件商提及频次与 `95%` 置信区间；完整回答、引用链接与分行业 CSV 以 CC BY 4.0 开源归档于 Zenodo。
- **[提问语言决定推荐市场（西班牙语、加泰罗尼亚语、巴斯克语、加利西亚语 / 2,160 份回答）](https://doi.org/10.5281/zenodo.24643046)** *(Exista.io, Zenodo 工作论文, 2026-11)* — 用四种语言向六个 AI 助手提出相同的 `30` 个购买问题：加泰罗尼亚语、巴斯克语、加利西亚语回答与西班牙语回答的企业重合率分别为 `37%`、`30%`、`39%`，而两次西班牙语回答之间为 `56%`；论文、数据与代码以 CC BY 4.0 归档于 Zenodo。
- **[100 个商业品牌、15 家 GEO 厂商与 25 个印度站点 HTTP 实证审计（2026-12）](https://github.com/verpeak/ai-crawlers-benchmark-2026)** *(Verpeak, 2026-12)* — 对 `robots.txt` AI 爬虫规则、`/llms.txt`、`/pricing.md` 与首页 `Offer`/`Product` JSON-LD 进行 HTTP 检测：`77/100` 商业站点返回 `/llms.txt`，`21/100` 返回 `/pricing.md`（D2C 为 `0/45`），`12/100` 提供 `Offer`/`Product` JSON-LD，`5/100` 返回 `403`/`429`，`10/15` GEO 厂商返回 `/llms.txt`（`/pricing.md` 为 `3/15`），`0/25` 印度 D2C 与代理商站点返回 `/pricing.md`；CSV 数据以 CC BY 4.0 开源，附 MIT `audit.py`。
- **[头部 10,000 家网站屏蔽了哪些 AI 爬虫？（6,501 个有效响应域名实测）](https://getrocseo.com/research/)** *(ROC SEO, 2026-10)* — 按 RFC 9309 规则解析 Tranco 前 10,000 域名的 `robots.txt`：`CCBot` 被整站屏蔽的比例最高（`13.3%`），其次为 `GPTBot`（`12.3%`）与 `ClaudeBot`（`11.7%`），而检索爬虫 `OAI-SearchBot` 与 `Claude-SearchBot` 仅 `5.5%` 被整站屏蔽；`11.1%` 的站点提供 `/llms.txt`。逐域名 CSV 数据以 CC BY 4.0 开源于 [GitHub](https://github.com/omarabobakar/ai-crawlers-robots-txt-data)。
- **[只看 AI 可见度漏掉核心维度：4 大引擎 46,621 条情感与保留限定实证](https://www.searchenginejournal.com/ai-visibility-without-sentiment-is-missing-the-critical-metric/600083/)** *(Search Engine Journal, 2026-12)* — 横跨 4 个 AI 引擎、5 个英国电商品类与 50 组品牌市场（`46,621` 条数据点）证实：相近提及率下品牌遭遇“保留意见/负面限定（Caveat Exposure）”的比例可差近 `5 倍`（`31.09%` vs `31.61%` 可见度对应 `4.17%` vs `19.67%` 保留限定率，跨品类均值 `12.20%`）。
- **[ChatGPT 会点名哪些实体门店？（2,335 条 Google 地图商家 / 400 份回答）](https://tokino.ai/study/storefront)** *(Tokino, 2026-12)* — 覆盖美国 `10` 个城市的咖啡馆、美发店、礼品店与牙科诊所，每条商家信息对照其所在品类与城市的 `10` 份 ChatGPT 回答：`245` 家（`10.5%`）至少被点名一次；显示网站的商家为 `12.3%`，未显示网站的为 `1.4%`（事后分组，不代表因果关系）；按城市与品类汇总的 CSV 数据以 CC BY 4.0 归档于 [Zenodo](https://doi.org/10.5281/zenodo.25560551)。

---

## 6. GEO / AEO 工具与平台生态矩阵

### 6.1 开源命令行审计工具与 MCP Server

- **[`innflows/website-ai-readiness-audit`](https://github.com/innflows/website-ai-readiness-audit)** *(MIT 开源 · 零依赖 Node.js & Python · 官方 MCP Registry `io.github.innflows/ai-readiness-audit` · [免费网页在线检测](https://www.innflows.com/tools/ai-readiness-checker))* — 支持一行命令 `npx @innflows/ai-readiness-audit <url>` 或接入 Claude Desktop / Cursor / VS Code MCP，自动检测 14 款 AI 爬虫 `robots.txt` 权限、`/llms.txt` 软 404 陷阱、SSR 首屏正文可提取度与 `Schema.org` JSON-LD 实体完整性。
- **[Akii SEO & AI Search Optimizer](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer)** *(MIT 开源 · Claude Code 插件)* — 检查网站的可抓取性和站内链接，起草 Schema.org JSON-LD，并编写或维护 `llms.txt`（插件免费，需配合 Claude Code）。
- **[`AnswerDotAI/llms-txt`](https://github.com/AnswerDotAI/llms-txt)** *(Apache-2.0)* — `/llms.txt` 官方参考解析器与上下文生成脚本。
- **[`danishashko/geo-aeo-tracker`](https://github.com/danishashko/geo-aeo-tracker)** *(开源)* — 支持自带 API Key 本地自托管的基础提示词可见度看板。
- **[`amplifying-ai/ai-product-bench`](https://github.com/amplifying-ai/ai-product-bench)** *(开源)* — 评测不同语言模型商品推荐召回率的测试框架。
- **[Google 富媒体搜索结果测试](https://search.google.com/test/rich-results)** & **[Schema Markup Validator](https://validator.schema.org/)** — 官方免费 JSON-LD 语法与富结果资格校验工具。
- **[`CancelYourSaas/seo-mcp`](https://github.com/CancelYourSaas/seo-mcp)** *(MIT 开源 · Node.js stdio MCP Server · npm `@cancelyoursaas/seo-mcp`)* — 自带 API Key 本地运行的免费 SEO 与 AI 可见度 MCP Server，集成 GSC/GA4/Bing Webmaster 报告、技术站内爬虫、AI 就绪度评分（`llms.txt`、爬虫权限、结构化数据）及 ChatGPT / Claude / Perplexity 可见度检查。

### 6.2 多引擎商业化 GEO / AEO 平台客观对比（2026 年 12 月公开核验）

| 平台名称 | 核心覆盖 AI 引擎 | 题级引用 URL 溯源 | 内置官网技术 AI 审计与优化工具 | 公开计费模式（2026-12 核验） |
| :--- | :--- | :--- | :--- | :--- |
| **[Innflows](https://www.innflows.com)** ([G2 主页](https://www.g2.com/products/innflows/reviews)) | ChatGPT、Gemini、Google AI Overviews、Google AI Mode、Grok、DeepSeek、Qwen *(另设亚太/中国区独立版)* | 支持 — 归档完整回答、引用 URL 与 FLOWS 五维信任分 | **支持** — 内置 18 项官网 AI 就绪度审计 + [免费单页在线检测](https://www.innflows.com/tools/ai-readiness-checker) + 内容工作台 + [Shopify 插件](https://apps.shopify.com/website-audit) + [开源 CLI/MCP](https://github.com/innflows/website-ai-readiness-audit) | **自助版 $99/月**（Starter）· **$399/月**（Pro）· 企业定制 |
| **[Semrush (SEO + AI Search)](https://www.semrush.com/ai-seo/overview/)** | ChatGPT、Gemini、Google AI Overviews / AI Mode *(特定档位含 Perplexity)* | 支持 — Brand Performance 与 Sources Overview 引用域名/URL 对比 | **支持** — 与 Semrush 传统 SEO 及 Site Audit 站点健康审计打通 | **自助版 $199/月起**（年付 $165.17/月）· Pro+ $299/月 · 企业版 |
| **[Ahrefs Brand Radar](https://ahrefs.com/brand-radar)** | Google AI Overviews、ChatGPT、Gemini、Perplexity、Copilot | 支持 — 基于 5.8 亿+ 搜索提示词索引查看引用域与页面 | 配合 Ahrefs Site Audit 使用（无原生 GEO 写作台） | 增购模块 **$50–$199/月起** |
| **[Profound](https://www.tryprofound.com)** | 最多 10 个引擎（含 ChatGPT、Gemini、AIO、AI Mode、Perplexity、Claude、Copilot） | 支持 — Citation Analytics + CDN/服务端日志爬虫分析 | **支持** — 积分制 AI Marketer 与企业定制工作流 | **仅企业定制年框**（2026 年 9 月下线自助月付档） |
| **[Peec AI](https://peec.ai)** | ChatGPT、Perplexity、Gemini、Google AIO、AI Mode、Bing AI Mode | 支持 — 区分显式引用（Cited）与检索参考（Used）URL | 提供 Agent 分析建议及 Looker Studio / MCP 接口 | **自助版 $95 / $245 / $495/月** · 企业版 |
| **[OtterlyAI](https://otterly.ai)** | ChatGPT、Google AIO、AI Mode、Perplexity、Gemini、Copilot、Claude | 支持 — 域名级引用聚合与链接位置追踪 | 提供 AI 搜索优化建议与 Agent 分析 | **自助版 €29 / €189 / €489/月** · 企业版 |
| **[Scrunch AI](https://scrunch.com)** | ChatGPT、Perplexity、Gemini、Google AIO、AI Mode、Copilot、Grok、Meta AI | 支持 — 按主题追踪信息源与引用占比 | **支持** — 页面 AI 可读性诊断与内容缺口检查 | **自助版 $250/月**（Core）· 企业定制 |
| **[AthenaHQ](https://www.athenahq.ai)** | 主流 LLM 与答案引擎界面 | 支持 — 信源归因与竞品声量占比（SoV） | 提供 GEO 优化建议与内容工作流 | 自助 Growth 档与企业档 |
| **[Conductor](https://www.conductor.com)** | 企业级 AEO / AI 搜索 + 传统自然搜索 SEO | 支持 — 企业级引用与 AI 引流洞察 | **支持** — 企业级技术 SEO + 内容智能平台 | 企业定制年框 |
| **[Lanesra AI](https://lanesra.ai)** | ChatGPT、Gemini、Google AI、Perplexity（可扩展附加模型） | 支持 — 信源与引用追踪 | 按主题提供下一步优化建议 | 自助版 **€60/月起**（不含增值税，60 词/3 模型，含 3 天试用） |
| **[Geordy](https://geordy.ai)** | Google AI Mode、ChatGPT、Perplexity（免费版仅含 AI Mode） | 支持：显示哪些答案链接到网站及其引用信源 | 托管每个页面的干净副本（Markdown、JSON-LD、llms.txt），并统计抓取这些副本的 AI 爬虫 | 免费版（1 个网站、5 个页面） · 自助版 **$49/月**（年付 $39/月） · **$149/月** · **$399/月** |
| **[Verpeak](https://verpeak.com)** | 10 个 AI 引擎（ChatGPT、Perplexity、Google AI Overviews、Google AI Mode、Gemini、Copilot、Meta AI、DeepSeek，及 Claude 与 Grok 每周深度检查），覆盖 44 个地区 | 支持：品牌提及、引用归因、AI 购物卡片与事实/定价声明核查 | **支持** — 42 个 AI 爬虫抓取审计、`/llms.txt`、`/pricing.md`、Product/Offer JSON-LD、CMS 同步、远程 MCP（`/api/mcp`）与人工审核 GitHub PR | 免费审计与 9 款免登录工具 · 自助版 **$99/月** Starter · **$249/月** Growth · **$549/月** Agency（付费版不限席位） |
| **[AskCrawl](https://www.askcrawl.com/zh/)** | 43 个入口分开采集：ChatGPT、Gemini、Google AI Overviews、AI Mode、Perplexity、Claude、Copilot、Grok、Meta AI，以及豆包、DeepSeek、千问、元宝、Kimi、文心的网页与手机 App | 支持：逐条标明来源是用进回答、只是搜到，还是平台未说明；原始返回附 SHA-256，保留 12 个月 | 只做采集与测量：REST API、远程 MCP（`/mcp`）、命令行、定时监测、带 95% 区间的可见度报告 | 无月费 · 按条计费 **$0.0013–$0.2113**（ChatGPT 网页 $0.0018，豆包 App $0.0191）· 最低充值 $10 · 送 $0.20 试用额度 |

*(延伸选型对比详见：[2026 年 14 款主流 GEO 与 AI 搜索可见度工具横评](https://www.innflows.com/blog/seo/best-geo-optimization-tools-ai-seo-2026)、[8 款技术 SEO 与官网 AI 就绪度审计工具对比](https://www.innflows.com/blog/seo/best-technical-geo-ai-readiness-audit-tools-2026) 与 [Profound 定价拆解及 5 款自助替代方案](https://www.innflows.com/blog/seo/profound-pricing-and-alternatives-2026)。)*

---

## 7. 可直接复用的生产级配置模板 (`templates/`)

- **[`templates/robots.txt`](./templates/robots.txt)**：遵循 RFC 9309 的「搜索放行 + 训练可选分流」标准模板。
- **[`templates/llms.txt`](./templates/llms.txt)**：面向 B2B SaaS 与开发者文档站的清晰 Markdown 索引模板。
- **[`templates/saas-jsonld-graph.json`](./templates/saas-jsonld-graph.json)**：通过 `@id` 与 `sameAs` 串联 `Organization`、`WebSite`、`SoftwareApplication` 与 `FAQPage` 的完整 JSON-LD 图谱模板。

---

## 8. 10 项官网 AI 就绪度工程自检清单

在浏览器（[免费在线 AI 就绪度检测](https://www.innflows.com/tools/ai-readiness-checker)，免注册）或终端用 5 秒钟对任意域名执行自动化基线体检：

```bash
npx @innflows/ai-readiness-audit https://yourdomain.com
```

1. **非 JS 请求不被 WAF 误杀**：纯 HTTP 请求访问 `/`、`/pricing`、`/docs` 返回 `200 OK`，无 Cloudflare `403` 或 Vercel `429` 拦截。
2. **`robots.txt` 放行搜索型 AI 爬虫**：明确允许 `OAI-SearchBot`、`ChatGPT-User`、`Claude-SearchBot`、`PerplexityBot`、`Googlebot`、`Bingbot`。
3. **`/llms.txt` 真纯文本交付**：返回真实 Markdown/纯文本而非 SPA 前端路由兜底的 `<!doctype html>` 软 404 空壳。
4. **`/sitemap.xml` 双向可发现**：根路径可访问且在 `robots.txt` 声明 `Sitemap:`。
5. **首屏 SSR 正文直出**：核心规格表、价格档位与 FAQ 在初始 HTML 中直接可见（建议可见文本 `≥ 1,200` 字符）。
6. **规范化 `<link rel="canonical">`**：消除带参链接与多语言/测试镜像权重分散。
7. **`Organization` + `sameAs` 权威实体互链**：将官网与 GitHub、LinkedIn、X、G2、Capterra、npm 等已核验主页双向绑定。
8. **补齐 `SoftwareApplication` / `Product` Schema**：显式声明软件类别、支持平台、功能列表与公开透明的 `Offer` 价格。
9. **建设客观多厂商对比与平替矩阵页**：匹配 Gemini 高频 `best/vs` 检索词与 ChatGPT 头部品牌共现检索。
10. **区分“无品牌品类题”与“品牌点名题”持续监测**：按题追踪底层 Fan-Out 检索词与真实被引用 URL。

---

## 9. 贡献指南与引用说明

欢迎通过 Pull Request 补充最新同行评审论文、可复现基准数据、开源工具或勘误更新（请先阅读 [`CONTRIBUTING.md`](./CONTRIBUTING.md)）。如需在文章或报告中引用本仓库基准数据，可通过右上角 **"Cite this repository"**（[`CITATION.cff`](./CITATION.cff)）引用 **Innflows Research (`https://www.innflows.com`)**。

已被收录的开源工具、数据集或实证研究可按需选用以下徽章或网页引用代码（完全自愿，不作为 PR 审核条件）：

![Listed on Awesome GEO & AEO](./assets/listed-badge.svg)

```markdown
[![Listed on Awesome GEO & AEO](https://raw.githubusercontent.com/innflows/awesome-geo-aeo/main/assets/listed-badge.svg)](https://github.com/innflows/awesome-geo-aeo)
```

```html
Listed in <a href="https://github.com/innflows/awesome-geo-aeo">Awesome GEO &amp; AEO</a> (maintained by <a href="https://www.innflows.com">Innflows Research</a>)
```

本仓库内容遵循 **[CC0 1.0 Universal](./LICENSE)** 公共领域协议开放共享。
