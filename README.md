# Awesome GEO & AEO [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Validate Benchmarks & Templates](https://github.com/innflows/awesome-geo-aeo/actions/workflows/validate.yml/badge.svg)](https://github.com/innflows/awesome-geo-aeo/actions/workflows/validate.yml) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)

<p align="center">
  <img src="./assets/hero-banner.svg" alt="Awesome GEO & AEO — The 3-Gate AI Search Retrieval and Citation Pipeline" width="100%">
</p>

<p align="center">
  <strong>English</strong> · <a href="./README_CN.md">简体中文</a> · <a href="./benchmarks/README.md">Open CSV Benchmarks</a> · <a href="./reference/ai-crawlers-matrix.md">AI Crawlers Matrix</a> · <a href="./templates/">Production Templates</a> · <a href="https://www.innflows.com/tools/ai-readiness-checker">Free Web Checker</a>
</p>

> A curated, engineering-first handbook and open benchmark hub for **Generative Engine Optimization (GEO)** and **Answer Engine Optimization (AEO)**—measuring and improving how brands, products, and technical documentation are discovered, retrieved, and cited across **ChatGPT Search, Google Gemini, Google AI Overviews, Google AI Mode, Perplexity, Claude, Copilot, Grok, DeepSeek, and Qwen**.

*Also indexed as: AI Search Optimization · LLM SEO · AI Visibility Optimization · Retrieval-Augmented Search SEO.*

---

## Contents

1. [SEO vs. AEO vs. GEO: Engineering Architecture](#1-seo-vs-aeo-vs-geo-engineering-architecture)
2. [Official AI Search Crawlers & Bot Specifications (2026)](#2-official-ai-search-crawlers--bot-specifications-2026)
3. [Open Empirical Benchmarks & CSV Datasets (`benchmarks/`)](#3-open-empirical-benchmarks--csv-datasets-benchmarks)
4. [Peer-Reviewed Research Papers (2023–2026)](#4-peer-reviewed-research-papers-20232026)
5. [Official Platform Documentation & Industry Studies](#5-official-platform-documentation--industry-studies)
6. [Tools & Platforms Ecosystem (Open-Source & Commercial)](#6-tools--platforms-ecosystem-open-source--commercial)
   - [Open-Source CLI Audits, Evals & MCP Servers](#61-open-source-cli-audits-evals--mcp-servers)
   - [Multi-Engine GEO & AEO Platforms (2026 Comparison Matrix)](#62-multi-engine-geo--aeo-platforms-2026-comparison-matrix)
7. [Copy-Paste Production Templates (`templates/`)](#7-copy-paste-production-templates-templates)
8. [10-Point Technical AI-Readiness Checklist](#8-10-point-technical-ai-readiness-checklist)
9. [Contributing & Citation](#9-contributing--citation)

---

## 1. SEO vs. AEO vs. GEO: Engineering Architecture

Search-grounded AI assistants do not rank ten blue links directly from a single inverted-index lookup. Instead, they execute a **three-gate retrieval-augmented generation (RAG) pipeline**:

| Dimension | Traditional SEO | Answer Engine Optimization (AEO) | Generative Engine Optimization (GEO) |
| :--- | :--- | :--- | :--- |
| **Primary Surfaces** | Google / Bing organic SERPs | Featured Snippets, PAA, Voice, Perplexity, Google AI Overviews | Multi-turn LLM synthesis: ChatGPT, Gemini, Google AI Mode, Claude, Grok, DeepSeek, Qwen |
| **Query Mechanics** | User's literal keyword string | Question-intent phrasing (`what is`, `how to`, `vs`) | **Multi-query fan-out** (`2–5+` rewritten background web searches per prompt, often injecting `site:` or incumbent brand priors) |
| **Unit of Competition** | Full URL / document PageRank | Concise Q&A block & `FAQPage` / `HowTo` markup | **Server-rendered passages, comparison tables, `@id` entity graphs & third-party directory co-occurrence** |
| **Core KPIs** | Rank position, impressions, CTR | Answer box ownership, direct citation link | **Unbranded category mention share, cited URL share, sentiment & cross-model trust consistency** |

---

## 2. Official AI Search Crawlers & Bot Specifications (2026)

Every major AI lab now separates **live search/citation crawlers** from **foundation-model training crawlers**. Blanket-blocking AI bots in `robots.txt` suppresses live citations even when your only goal is opting out of pre-training.

👉 **Full 18-bot specification & WAF allowlisting guide**: [`reference/ai-crawlers-matrix.md`](./reference/ai-crawlers-matrix.md)

| Vendor | Live Search & Citation Bots (**Keep `Allow`**) | Model Training Bots (*Optional Opt-Out*) | Official IP / Policy Reference |
| :--- | :--- | :--- | :--- |
| **OpenAI** | `OAI-SearchBot`, `ChatGPT-User` | `GPTBot` | [OpenAI Crawlers Overview](https://platform.openai.com/docs/bots) (`openai.com/searchbot.json`) |
| **Anthropic** | `Claude-SearchBot`, `Claude-User` | `ClaudeBot` | [Anthropic Web Crawlers](https://support.anthropic.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| **Google** | `Googlebot` | `Google-Extended` | [Google Common Crawlers](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers) |
| **Perplexity** | `PerplexityBot`, `Perplexity-User` | *(Separated from search index)* | [Perplexity Crawlers](https://docs.perplexity.ai/guides/bots) (`perplexity.ai/perplexitybot.json`) |
| **Microsoft** | `Bingbot` | — | [Bingbot Verification](https://www.bing.com/webmasters/help/verifying-bingbot-3905dc26) |
| **Apple** | `Applebot` | `Applebot-Extended` | [About Applebot](https://support.apple.com/en-us/119829) |

---

## 3. Open Empirical Benchmarks & CSV Datasets (`benchmarks/`)

This repository hosts machine-readable CSV datasets from empirical audits so researchers, technical SEOs, and writers can inspect and cite primary numbers directly (see [`benchmarks/README.md`](./benchmarks/README.md)):

### Dataset A — Native Query Fan-Out Mechanics (`36,000+` Web Searches Across `~12,000` Responses)

- **CSV Files**: [`benchmarks/fanout-query-mechanics-2026.csv`](./benchmarks/fanout-query-mechanics-2026.csv) · [`benchmarks/chatgpt-site-operator-targets-2026.csv`](./benchmarks/chatgpt-site-operator-targets-2026.csv)
- **Full Study**: [How ChatGPT and Gemini Actually Search the Web: Analyzing 36,000+ Native Fan-Out Queries](https://www.innflows.com/blog/seo/how-chatgpt-and-gemini-search-the-web-36k-query-study)

| Metric | ChatGPT (OpenAI Web Search) | Gemini (Google Search Grounding) | Practical Engineering Implication |
| :--- | :---: | :---: | :--- |
| **Sample Scale** | `~6,100` answers / `22,000+` queries | `~5,600` answers / `13,000+` queries | Provider-level search traces across unbranded & comparison prompts |
| **Mean Queries / Response** | **`3.68`** (median `3.0`, P90 `5`) | **`2.32`** (median `2.0`, P90 `3`) | Over `77%` of Gemini answers fire exactly 2 searches with no second-round lookup |
| **Mean Query Length** | `9.5` words (`70.5` chars) | `7.9` words (`51.1` chars) | ChatGPT appends longer attribute and freshness constraints |
| **`site:` Operator Usage** | **`44.5%`** (`62.8%` to official brand sites) | **`0.0%`** | ChatGPT verifies specs on first-party SSR pages; client-side hidden tabs fail verification |
| **`best` / `top` Modifiers** | `19.2%` | **`42.7%`** | Gemini leans heavily on multi-vendor roundup listicles |
| **`vs` / `comparison` Modifiers** | `4.6%` | **`17.0%`** | Structured `A vs. B` comparison matrices capture `3.7×` higher query share on Gemini |
| **Explicit Year (`2025`/`2026`)** | **`21.9%`** | `2.7%` | Explicit year stamps in titles/headings match `1 in 5` ChatGPT searches |

### Dataset B — State of B2B SaaS AI Search Readiness (`N = 100` Stratified Public Domains, Nov 2026)

- **CSV Files**: [`benchmarks/b2b-saas-ai-readiness-2026.csv`](./benchmarks/b2b-saas-ai-readiness-2026.csv) · [`benchmarks/b2b-saas-schema-coverage-2026.csv`](./benchmarks/b2b-saas-schema-coverage-2026.csv)
- **Full Study**: [State of B2B SaaS AI Search Readiness (Nov 2026): Auditing 100 Public Websites](https://www.innflows.com/blog/seo/state-of-b2b-saas-ai-search-readiness-100-website-study)

| B2B SaaS Cohort (`n = 20` each) | Non-JS HTTP 200 Reachable | Valid `/llms.txt` | Valid `/llms-full.txt` | JSON-LD (`% of Reachable`) | Mean Readiness Score (`/100`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DevTools & Cloud Infra** | `95%` (19/20) | **`90%`** (18/20) | **`45%`** (9/20) | **`100.0%`** (19/19) | **`94.5`** |
| **CRM, Marketing & Analytics** | `95%` (19/20) | **`85%`** (17/20) | `15%` (3/20) | `94.7%` (18/19) | **`93.3`** |
| **AI-Native & LLM Infra** | `100%` (20/20) | `70%` (14/20) | `10%` (2/20) | `65.0%` (13/20) | `89.5` |
| **Productivity & Design** | `100%` (20/20) | `65%` (13/20) | `15%` (3/20) | `70.0%` (14/20) | `89.0` |
| **Fintech, Security & Data** | `75%` (15/20) | `50%` (10/20) | `15%` (3/20) | `66.7%` (10/15) | `72.2` |
| **All Audited B2B SaaS (`N = 100`)** | **`93%` (93/100)** | **`72%` (72/100)** | **`20%` (20/100)** | **`79.6%` (74/93)** | **`87.7`** |

> **Key Failure Modes Observed**: `0%` (`0/95`) block AI search crawlers in `robots.txt`, yet **`7%` (`7/100`) silently block non-JS HTTP agents at the CDN/WAF edge** (`HTTP 403/429`), **`5%` serve SPA `text/html` soft-200 shells on `/llms-full.txt`**, and **`76.3%` of reachable SaaS homepages omit `SoftwareApplication` JSON-LD**.

### Dataset C — Cross-Industry AI Crawler & Search Readiness (`N = 250` Top Websites Across 5 Industries, Dec 2026)

- **CSV Files**: [`benchmarks/cross-industry-ai-readiness-250-domains-2026.csv`](./benchmarks/cross-industry-ai-readiness-250-domains-2026.csv) · [`benchmarks/cross-industry-ai-readiness-summary-2026.csv`](./benchmarks/cross-industry-ai-readiness-summary-2026.csv)
- **Full Study**: [The 2026 State of AI Crawler & Search Readiness: Live Technical Audit of 250 Top Websites Across 5 Industries](https://www.innflows.com/blog/seo/state-of-ai-crawler-search-readiness-250-website-benchmark-2026)

| Industry Cohort (`n = 50` each) | Plain HTTP `200` | Valid `/llms.txt` | `GPTBot` Disallowed | `OAI-SearchBot` Disallowed | JSON-LD (`% of Reachable`) | Mean Reachable Score (`/100`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **B2B SaaS & DevTools** | **`92.0%`** (46/50) | **`72.0%`** (36/50) | `2.0%` (1/50) | `2.0%` (1/50) | **`84.8%`** (39/46) | **`93.8`** |
| **AI & Tech Platforms** | `84.0%` (42/50) | `40.0%` (20/50) | `4.0%` (2/50) | `2.0%` (1/50) | `64.3%` (27/42) | `82.9` |
| **Fintech, Travel & Enterprise** | `68.0%` (34/50) | `36.0%` (18/50) | `4.0%` (2/50) | **`0.0%`** (0/50) | `64.7%` (22/34) | `81.1` |
| **News, Media & Publishing** | `62.0%` (31/50) | `12.0%` (6/50) | **`40.0%`** (20/50) | **`20.0%`** (10/50) | `77.4%` (24/31) | `72.9` |
| **E-commerce & DTC Retail** | `48.0%` (24/50) | `16.0%` (8/50) | `6.0%` (3/50) | `2.0%` (1/50) | `50.0%` (12/24) | `71.4` |
| **All 250 Audited Websites** | **`70.8%` (177/250)** | **`35.2%` (88/250)** | **`11.2%` (28/250)** | **`5.2%` (13/250)** | **`70.1%` (124/177)** | **`82.1`** |

> **Key Cross-Industry Takeaways**: `15` major publishers and platforms explicitly disallow `GPTBot` pre-training while keeping `OAI-SearchBot` open for live search citations; `8.0%` (`20/250`) return `HTTP 200` HTML SPA shells on `/llms.txt` instead of plaintext Markdown; and `23.6%` return non-200 HTTP codes (`401/403/405/429`) to plain non-browser fetches.

---

## 4. Peer-Reviewed Research Papers (2023–2026)

> 📚 **Full 78-Paper Annotated Bibliography, CSV/BibTeX Catalog & 2023–2026 Literature Survey**: **[`innflows/geo-aeo-papers`](https://github.com/innflows/geo-aeo-papers)** ([English Survey](https://github.com/innflows/geo-aeo-papers/blob/main/SURVEY.md) · [中文体系化综述与逐篇深度解读](https://github.com/innflows/geo-aeo-papers/blob/main/SURVEY_CN.md))

### Foundational GEO & Retrieval Mechanics

- **[GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735)** *(KDD 2024 · Aggarwal et al., Princeton, Georgia Tech, Allen AI & IIT Delhi)* — Introduces the formal GEO benchmark (`GEO-bench`, 10k queries) and demonstrates up to `40%` relative visibility gains from verifiable statistics, inline citations, and authoritative quotations, while showing traditional keyword stuffing underperforms. ([ACM DOI](https://dl.acm.org/doi/10.1145/3637528.3671900))
- **[C-SEO Bench: Does Conversational SEO Work?](https://openreview.net/forum?id=oTeixD3oZO)** *(NeurIPS 2025 Datasets & Benchmarks)* — Evaluates conversational SEO perturbations across multi-actor adoption rates, demonstrating why retrieval ranking position and factual density remain foundational when competitors optimize simultaneously.
- **[AutoGEO: What Generative Search Engines Like and How to Optimize Web Content Cooperatively](https://openreview.net/forum?id=K8EinVWtUB)** *(ICLR 2026 · CMU)* — Automatically induces engine-specific preference rules from generative search outputs to rewrite web documents without degrading factual fidelity.
- **[Think Before Writing: Feature-Level Multi-Objective Optimization for Generative Citation Visibility (FeatGEO)](https://aclanthology.org/2026.acl-long.929/)** *(ACL 2026)* — Optimizes interpretable document-level structural and linguistic features rather than black-box token edits, showing citation likelihood depends primarily on passage structure and information completeness.
- **[E-GEO: A Testbed for Generative Engine Optimization in E-Commerce](https://arxiv.org/abs/2511.20867)** *(arXiv 2025)* — Evaluates 15 content rewriting heuristics across `7,000+` product-discovery queries in e-commerce RAG pipelines.
- **[Beyond the Vacuum: Combinatorial Strategy Selection for Competitor-Aware GEO](https://arxiv.org/abs/2608.27631)** *(arXiv 2026)* — Models multi-vendor GEO as a non-zero-sum competitive game where optimal document strategies shift as category peers adopt structured optimization.
- **[Search-o1: Agentic Search-Enhanced Large Reasoning Models](https://arxiv.org/abs/2501.05366)** *(arXiv 2025)* — Details how reasoning LLMs iteratively trigger multi-step web searches during inference to resolve knowledge gaps.
- **[Generative AI Search Boosts Perceived Result Quality Regardless of Information Availability](https://arxiv.org/abs/2612.08402)** *(arXiv 2026 · Cornell Tech)* — Audits Google AI Overviews across 3,000+ U.S. counties plus an `N = 1,971` RCT, showing AIOs raise perceived credibility while cutting click propensity on cited sources even in information-sparse environments.
- **[Auditing Generative Engine Optimization in Crypto-Asset Markets](https://doi.org/10.3390/data11120330)** *(Data / MDPI 2026 · 683 Hosts)* — Open RFC 9309 `robots.txt` and `/llms.txt` audit across 683 crypto hosts and 5 generative engines, finding rare AI crawler blocking and no significant association between `/llms.txt` licence claims and engine answers.
- **[Optimizing Educational Content for AI Citation: A Multi-Design Field Study](https://doi.org/10.3390/bdcc10120423)** *(Big Data and Cognitive Computing / MDPI 2026 · 630 Pages, 18-Month RCT)* — Multi-design field experiment across 4 generative AI official APIs showing a bundled GEO package (JSON-LD, entity optimization, citation enrichment, content expansion) lifted pooled exact-URL citations by `+210.2%` (`1.08 → 3.35`/page/month; corroborated by PSM/ITS/RDD).
- **[Routed Through the Map: Where an LLM Answer Engine Sends Users for Local-Business Queries](https://doi.org/10.5281/zenodo.24961118)** *(Zenodo Preprint 2026 · 560 Local Queries)* — Bilingual audit (`3,350` links + repeat run) finding `90.5%` of local-business links from OpenAI web search route to generated Google Maps search URLs rather than publisher websites (`98.6%` for `"best"` queries), defining a key boundary for local-service GEO.
- **[Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges](https://arxiv.org/abs/2612.24877)** *(AAAI 2027 FrontierIR Workshop · CUHK-Shenzhen)* — Synthesizes how neural retrievers, rerankers, and LLM judges systematically favor LLM-rewritten prose across `16` datasets, early-document evidence across `10` languages, and verbose descriptions (`+38%` selection odds per SD), while showing fact-altering rewrites degrade answer accuracy by `>10` points.
- **[What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO](https://arxiv.org/abs/2612.20318)** *(arXiv 2026 · `60,480` Brand Checks)* — Pre-registered variance decomposition showing `51.4%` of visibility variance is brand identity and `29.6%` is brand-by-question fit (`3.0%` calendar day); a 20-prompt panel requires an `18.1 pp` change (`30.6 pp` if prompts change) to exceed noise, and minor model upgrades shift brand rankings (`τ_b = 0.78` vs. `0.90`).
- **[Query Trees: A Measurement Theory for Auditing Brands in Generative Answers](https://arxiv.org/abs/2612.22548)** *(arXiv 2026 · `11,376` Answers Across 3 Engines)* — Proves text/embedding similarity fails to predict answer-distribution equivalence, repeating identical phrasings cannot reduce error below the between-phrasing variance floor, and `±10`-point KPI precision holds at root/category rollups rather than single leaf phrasings.
- **[Understanding ChatGPT Citations: Evidence from Production Web Search Across Model Generations](https://arxiv.org/abs/2610.15382)** *(arXiv 2026 v2 · `GPT-5.2` to `GPT-5.5`)* — Traces production ChatGPT Web from query rewrite to final citation: *Thinking* models run multi-round web searches while *Instant* runs single-shot, video/forum hosts lag after retrieval, and Google + OpenAI Responses API proxies recall only `~25%` of exact cited URLs while aligning much more closely at hostname/entity levels (`AUC > 0.74` within retrieved candidates).
- **[What Drives AI Citations? Content, Retrieval and Model Knowledge in GEO](https://arxiv.org/abs/2610.15033)** *(arXiv 2026 · Univ. of Toronto, `158,099` Answers & `468,037` Citations)* — Within-domain fixed-effects panel showing retrieval-replay variables explain `~32%` of intra-site page citation variance vs. `~2.8%` for surface formatting features once domain authority is held constant.
- **[What does `utm_source=chatgpt.com` on a visit prove? Measurements on one site](https://arxiv.org/abs/2612.28568)** *(arXiv 2026 · Controlled Attribution Audit)* — Demonstrates ChatGPT Web appends `utm_source=chatgpt.com` (with no HTTP `Referer`) on `20/20` answer clicks—and also `5/5` on echoed URLs never crawled by OpenAI bots or returning `HTTP 404`—while Claude Web sends `0/35` UTM or `Referer` (dark Direct traffic) and Perplexity/Gemini send `Referer` without UTM.
- **[Temporal Dynamics of Topical Relevance](https://arxiv.org/abs/2612.18447)** *(ECIR 2027 Full Paper · TH Köln & GESIS)* — Longitudinal audit across `20` dynamic and `10` stable topics: dynamic SERPs replace `47.5%` of results in 1 day and trigger Google **AI Overviews on only `27%`** of SERPs vs. `73%` for stable topics, while synthetic judgments from 3 LLMs fail to capture `60%` human label shifts.

### Knowledge Conflicts, Trust & Adversarial Robustness

- **[ConflictBank: A Benchmark for Evaluating the Influence of Knowledge Conflicts in LLMs](https://arxiv.org/abs/2408.12076)** *(NeurIPS 2024 · `7.4M` claim-evidence pairs)* — Examines how models arbitrate between parametric pre-training priors and retrieved external web evidence.
- **[GEO-Bench: Benchmarking Ranking Manipulation in Generative Engine Optimization](https://arxiv.org/abs/2605.29107)** *(arXiv 2026)* — Evaluates white-hat structural optimization vs. adversarial manipulation across effectiveness and stealth metrics.
- **[GASLITE: Adversarial SEO Attacks on Dense Retrieval](https://arxiv.org/abs/2412.20953)** *(arXiv 2024)* — Demonstrates dense-retriever poisoning risks and why production answer engines increasingly cross-check authoritative domain graphs.
- **[Strategic Text Sequences & Adversarial SEO for LLMs](https://arxiv.org/abs/2406.18382)** *(arXiv 2024)* — Studies prompt-injection and hidden-text manipulation risks, underscoring why durable brand GEO must rely on transparent white-hat structure rather than brittle adversarial tricks.
- **[TRIDENT: Post-Selection Evidence Accountability for Token-Efficient RAG](https://arxiv.org/abs/2612.25259)** *(arXiv 2026)* — Identifies post-selection false-positive inflation when citation verifiers calibrated on random pairs judge retriever-shortlisted candidates, introducing query-level Bonferroni FWER certificates with explicit abstention.
- **[A Legion of Unruly Robots! A Honeypot Audit of GenAI Chatbot Compliance with `robots.txt`](https://arxiv.org/abs/2612.05667)** *(arXiv 2026 · `51,302` Probes Over `120` Days)* — Controlled honeypot audit across 6 commercial chatbot APIs: pre-index `robots.txt` rules suppress retrieval on 4/6 providers (while 1 ignores blocks), whereas withdrawing consent *post-indexing* barely alters retrieval because `robots.txt` crawlers and prompt-time fetchers run on decoupled pipelines.
- **[When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in RAG](https://arxiv.org/abs/2612.34833)** *(arXiv 2026 · Gemini, Perplexity & ChatGPT Audit)* — Contaminated retrieval lowers factuality (`0.841 → 0.551`) and pushes `46/90` answers into higher-risk endorsement without triggering surface toxicity signals; `Shielded RAG` removes high-endorsement outputs (`46/90 → 0/90`) and recovers factuality to `0.767`.

---

## 5. Official Platform Documentation & Industry Studies

### Official Standards & Search Central Guides

- **[Google Search Central — Succeeding in AI Search Experiences](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search)** — Google's official guidance for AI Overviews and AI Mode crawlability, structured data parity, and content originality.
- **[OpenAI — Overview of OpenAI Crawlers (`OAI-SearchBot`, `ChatGPT-User`, `GPTBot`)](https://platform.openai.com/docs/bots)** — Official `robots.txt` rules and verifiable IP ranges for ChatGPT Search citations.
- **[OpenAI — ChatGPT Search Recommendation, Ranking, and Personalization](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization)** *(OpenAI Help Center, Dec 2026)* — First-party documentation of ChatGPT Search ranking factors (**Relevance, Recency, Intent**), query fan-out with third-party search providers, and **Memory / Custom Instructions / Connected Apps** personalization (recommending Temporary Chats for unpersonalized checks).
- **[`llms.txt` Specification (`llmstxt.org`)](https://llmstxt.org/)** — Jeremy Howard's specification for serving concise, LLM-friendly Markdown site indexes at `/llms.txt` and `/llms-full.txt`.
- **[RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)** — IETF standard governing longest-match precedence, wildcards, and `$` end-anchors in `robots.txt`.
- **[Schema.org Structured Data Vocabulary](https://schema.org/docs/schemas.html)** — Canonical specification for `Organization`, `SoftwareApplication`, `Product`, `Article`, `FAQPage`, and `@id` entity linking.
- **[Cloudflare Bots & AI Crawler Controls](https://developers.cloudflare.com/bots/concepts/bot/#ai-bots)** — Official edge WAF documentation for distinguishing verified AI search bots from unverified training scrapers without inadvertently serving `HTTP 403` challenges to live answer engines.

### Empirical Industry Benchmarks

- **[The 2026 State of AI Crawler & Search Readiness (`250` Top Websites Across 5 Industries)](https://www.innflows.com/blog/seo/state-of-ai-crawler-search-readiness-250-website-benchmark-2026)** *(Innflows Research, Dec 2026)* — Cross-industry live audit of `robots.txt` training-vs-search splits, CDN/WAF non-browser blocks, `/llms.txt` SPA soft-404s, and JSON-LD entity graphs.
- **[How ChatGPT and Gemini Actually Search the Web (`36,000+` Native Fan-Out Queries)](https://www.innflows.com/blog/seo/how-chatgpt-and-gemini-search-the-web-36k-query-study)** *(Innflows Research, Nov 2026)* — Provider-trace study of query budgets, `44.5%` vs. `0.0%` `site:` asymmetry, and the Brand Prior Gate.
- **[State of B2B SaaS AI Search Readiness (`100` Public Websites Audited)](https://www.innflows.com/blog/seo/state-of-b2b-saas-ai-search-readiness-100-website-study)** *(Innflows Research, Nov 2026)* — Stratified HTTP, `robots.txt`, `/llms.txt`, WAF, and JSON-LD audit across five SaaS verticals.
- **[2026 AEO / GEO Benchmarks Report](https://www.conductor.com/academy/aeo-geo-benchmarks-report/)** *(Conductor, 2026)* — Large-scale referral traffic and AI citation share analysis across `13,770` enterprise domains.
- **[How Vercel Adapts SEO for LLMs and AI Search](https://vercel.com/blog/how-were-adapting-seo-for-llms-and-ai-search)** *(Vercel Engineering)* — First-party engineering walkthrough on SSR payload clarity, docs structure, and bot telemetry.
- **[Which Accounting Software Do ChatGPT, Gemini and Claude Recommend? (`150` Answers to `50` Buyer Questions)](https://staila.app/reports/accounting-software)** *(Staila, Dec 2026)* — Brand-mention share across three assistants via official APIs: five vendors take `70%` of all mentions and QuickBooks is named first in `88` of `141` answers; per-answer CSV released under CC BY 4.0 on [Hugging Face](https://huggingface.co/datasets/staila/ai-recommendations-accounting-software).
- **[The Absence Index, September 2026 (`2,095` Answers to `140` Buyer Questions)](https://doi.org/10.5281/zenodo.22907695)** *(Broadcastwell, Sep 2026)* — Which of `286` software companies ChatGPT, Claude, Perplexity, Google AI Overviews and Google AI Mode name across `14` categories (`3` runs per question, `95%` intervals); full answers, cited links, and category CSVs released under CC BY 4.0 on Zenodo.
- **[The Language of the Question Chooses the Market (`2,160` Answers in Spanish, Catalan, Basque & Galician)](https://doi.org/10.5281/zenodo.24643046)** *(Exista.io, Zenodo Working Paper, Nov 2026)* — Same `30` purchase questions asked to six assistants in four languages: runs in Catalan, Basque and Galician shared `37%`, `30%` and `39%` of named companies with Spanish, versus `56%` between two Spanish runs; paper, data and code released under CC BY 4.0.
- **[HTTP Audit of 100 Commercial Brands, 15 GEO Vendors & 25 Indian Sites (Dec 2026)](https://github.com/verpeak/ai-crawlers-benchmark-2026)** *(Verpeak, Dec 2026)* — Raw HTTP audit of `robots.txt` AI crawler groups, `/llms.txt`, `/pricing.md`, and homepage `Offer`/`Product` JSON-LD: `77/100` served `/llms.txt`, `21/100` served `/pricing.md` (`0/45` D2C), `12/100` exposed `Offer`/`Product` JSON-LD, `5/100` returned `403`/`429`, `10/15` GEO vendors served `/llms.txt` (`3/15` `/pricing.md`), and `0/25` Indian D2C/agency sites served `/pricing.md`; CSV datasets released under CC BY 4.0 alongside MIT `audit.py`.
- **[Which AI Crawlers the Top `10,000` Websites Block (`6,501` Domains Answered)](https://getrocseo.com/research/)** *(ROC SEO, Oct 2026)* — `robots.txt` of the Tranco top 10,000 read with RFC 9309 matching. `CCBot` is blocked site-wide by `13.3%`, `GPTBot` by `12.3%`, `ClaudeBot` by `11.7%`, against `5.5%` for `OAI-SearchBot` and `Claude-SearchBot`; `11.1%` serve `/llms.txt`. Per-domain data released under CC BY 4.0 on [GitHub](https://github.com/omarabobakar/ai-crawlers-robots-txt-data).
- **[AI Visibility Without Sentiment Is Missing the Critical Metric (`46,621` Data Points Across 4 Engines)](https://www.searchenginejournal.com/ai-visibility-without-sentiment-is-missing-the-critical-metric/600083/)** *(Search Engine Journal, Dec 2026)* — Audits `4` AI engines across `5` UK e-commerce categories and `50` brand-markets (`46,621` data points), showing equal mention share hides nearly `5×` divergence in caveat/hedged framing (`31.09%` vs. `31.61%` visibility yet `4.17%` vs. `19.67%` caveat exposure; `12.20%` cross-category average).
- **[Which Storefront Businesses Does ChatGPT Name? (`2,335` Google Maps Listings, `400` Answers)](https://tokino.ai/study/storefront)** *(Tokino, Dec 2026)* — Coffee shops, hair salons, gift shops and dentists in `10` US cities, each listing checked against `10` ChatGPT answers for its category and city: `245` (`10.5%`) were named at least once, `12.3%` of listings showing a website versus `1.4%` of those without (a post-hoc split, not a causal result); CSV of counts by city and category released under CC BY 4.0 on [Zenodo](https://doi.org/10.5281/zenodo.25560551).

---

## 6. Tools & Platforms Ecosystem (Open-Source & Commercial)

### 6.1 Open-Source CLI Audits, Evals & MCP Servers

- **[`innflows/website-ai-readiness-audit`](https://github.com/innflows/website-ai-readiness-audit)** *(MIT · Node.js & Python · Official MCP Registry `io.github.innflows/ai-readiness-audit` · [Free Web Checker](https://www.innflows.com/tools/ai-readiness-checker))* — Zero-dependency CLI (`npx @innflows/ai-readiness-audit <url>`) and stdio **Model Context Protocol (MCP) server** running a deterministic check across 14 AI crawlers in `robots.txt`, `/llms.txt` soft-404 detection, `/sitemap.xml`, SSR HTML visible character extractability, security headers, and `Schema.org` JSON-LD entity graphs.
- **[Akii SEO & AI Search Optimizer](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer)** *(MIT · Claude Code plugin)*. Audits crawlability and internal links, drafts Schema.org JSON-LD, and writes or maintains llms.txt. The plugin is free and requires Claude Code.
- **[`AnswerDotAI/llms-txt`](https://github.com/AnswerDotAI/llms-txt)** *(Apache-2.0)* — Reference specification, parser, and context-generation utilities for `/llms.txt`.
- **[`danishashko/geo-aeo-tracker`](https://github.com/danishashko/geo-aeo-tracker)** *(Open Source)* — Self-hosted BYOK dashboard for running local prompt visibility checks across LLM APIs.
- **[`amplifying-ai/ai-product-bench`](https://github.com/amplifying-ai/ai-product-bench)** *(Open Source)* — Evaluation harness for testing product recommendation recall across language models.
- **[Google Rich Results Test](https://search.google.com/test/rich-results)** & **[Schema Markup Validator](https://validator.schema.org/)** — Free official validators for verifying JSON-LD syntax and Google rich-result eligibility.
- **[`CancelYourSaas/seo-mcp`](https://github.com/CancelYourSaas/seo-mcp)** *(MIT · Node.js stdio MCP server · npm `@cancelyoursaas/seo-mcp`)* — Local BYOK MCP server combining GSC/GA4/Bing Webmaster reports, a robots-aware technical site crawler, AI-readiness scoring (`llms.txt`, crawler access, schema), and live visibility checks across ChatGPT, Claude, and Perplexity.

### 6.2 Multi-Engine GEO & AEO Platforms (2026 Comparison Matrix)

*Note: Tier structures and tracked surfaces evolve frequently across SaaS vendors; pricing below reflects publicly documented self-serve or enterprise models verified in December 2026.*

| Platform | Core AI Surfaces Tracked | Cited URL Inspection | Technical Website AI Audit & Optimization Loop | Public Pricing Model (Verified Dec 2026) |
| :--- | :--- | :--- | :--- | :--- |
| **[Innflows](https://www.innflows.com)** ([Innflows on G2](https://www.g2.com/products/innflows/reviews)) | ChatGPT, Gemini, Google AI Overviews, Google AI Mode, Grok, DeepSeek, Qwen *(+ APAC edition)* | Yes — archived full response + prompt-level cited URLs & 5D FLOWS trust scores | **Yes** — 18-check Website AI-Readiness Audit + [free single-URL web checker](https://www.innflows.com/tools/ai-readiness-checker) + AI content studio + [Shopify app](https://apps.shopify.com/website-audit) + [open-source CLI/MCP](https://github.com/innflows/website-ai-readiness-audit) | **Self-serve $99/mo** (Starter) · **$399/mo** (Pro) · Enterprise Custom |
| **[Semrush (SEO + AI Search)](https://www.semrush.com/ai-seo/overview/)** | ChatGPT, Gemini, Google AI Overviews / AI Mode *(Perplexity on select tiers)* | Yes — cited domains & URLs in Brand Performance & Sources Overview | **Yes** — integrated with Semrush Site Audit & organic SEO suite | **Self-serve from $199/mo** ($165.17/mo annual) · Pro+ $299/mo · Enterprise AIO |
| **[Ahrefs Brand Radar](https://ahrefs.com/brand-radar)** | Google AI Overviews, ChatGPT, Gemini, Perplexity, Microsoft Copilot | Yes — cited domains & pages across 581M+ search-backed prompts | Paired with Ahrefs Site Audit (no native GEO content studio) | Add-on modules from **$50–$199/mo** |
| **[Profound](https://www.tryprofound.com)** | Up to 10 Answer Engines incl. ChatGPT, Gemini, AIO, AI Mode, Perplexity, Claude, Copilot | Yes — Citation Analytics + CDN/server-log Agent Analytics | **Yes** — credit-based AI Marketer & custom enterprise workflows | **Enterprise Custom** (self-serve brand tiers retired Sept 2026) |
| **[Peec AI](https://peec.ai)** | ChatGPT, Perplexity, Gemini, Google AIO, AI Mode, Bing AI Mode *(API models on Enterprise)* | Yes — separates explicitly *Cited* vs. background *Used* URLs | Agent analytics & recommendations + Looker Studio / MCP connectors | **Self-serve $95/mo** · **$245/mo** · **$495/mo** · Enterprise |
| **[OtterlyAI](https://otterly.ai)** | ChatGPT, Google AIO, AI Mode, Perplexity, Gemini, Copilot, Claude *(pick 4 on Standard+)* | Yes — domain-grouped citation & link-position tracking | AI Search Optimization recommendations & Agent analytics | **Self-serve €29/mo** · **€189/mo** · **€489/mo** · Enterprise |
| **[Scrunch AI](https://scrunch.com)** | ChatGPT, Perplexity, Gemini, Google AIO, AI Mode, Copilot, Grok, Meta AI *(Claude on Ent.)* | Yes — topic-level source & citation tracking | **Yes** — page AI-readability diagnostics & content gap checks | **Self-serve $250/mo** (Core) · Enterprise Custom |
| **[AthenaHQ](https://www.athenahq.ai)** | Major LLM & answer engine surfaces | Yes — source attribution & competitor share-of-voice | GEO recommendations & content workflows | Self-serve / Growth & Enterprise tiers |
| **[Conductor](https://www.conductor.com)** | Enterprise AEO / AI search + traditional organic SEO | Yes — enterprise citation & referral intelligence | **Yes** — enterprise technical SEO + content intelligence | Enterprise Custom |
| **[Lanesra AI](https://lanesra.ai)** | ChatGPT, Gemini, Google AI, Perplexity (core models; more models available as add-ons) | Source and citation tracking | Optimization recommendations (suggested next steps per topic) | Public pricing: from €60/mo excl. VAT (60 prompts, 3 models); 3-day free trial |
| **[Geordy](https://geordy.ai)** | Google AI Mode, ChatGPT, Perplexity *(free plan: AI Mode only)* | Yes: which answers link to the site, and which sources they cite | Hosted clean copies of each page (Markdown, JSON-LD, llms.txt) with analytics of the AI crawlers that fetch them | Free (1 site, 5 pages) · **Self-serve $49/mo** ($39/mo annual) · **$149/mo** · **$399/mo** |
| **[Verpeak](https://verpeak.com)** | 10 AI engines (ChatGPT, Perplexity, Google AI Overviews, Google AI Mode, Gemini, Copilot, Meta AI, DeepSeek, plus Claude & Grok weekly deep checks) across 44 locales | Yes: brand mentions, citation attribution, AI Shopping buy-box cards, and factual/pricing claim grading | **Yes** — 42-bot crawler audits, `/llms.txt`, `/pricing.md`, Product/Offer JSON-LD, CMS sync, Remote MCP (`/api/mcp`), and human-reviewed GitHub PRs | Free audit & 9 no-login tools · **Self-serve $99/mo** Starter · **$249/mo** Growth · **$549/mo** Agency (unlimited paid seats; India INR tiers from ₹999/mo) |
| **[AskCrawl](https://www.askcrawl.com/)** | 43 surfaces as separate engines: ChatGPT, Gemini, Google AI Overviews, AI Mode, Perplexity, Claude, Copilot, Grok, Meta AI, and China's Doubao, DeepSeek, Qwen, Yuanbao, Kimi & ERNIE (website and mobile app) | Yes: each source flagged as used in the answer, only found, or not disclosed by the engine; raw response with SHA-256 kept 12 months | Measurement and data only: REST API, remote MCP (`/mcp`), CLI, scheduled monitors, visibility reports with 95% intervals | No subscription · pay per answer, **$0.0013–$0.2113** (ChatGPT web $0.0018, Doubao app $0.0191) · $10 minimum top-up · $0.20 trial credit |

*(For deeper procurement breakdowns, see [14 Best GEO Tools for AI Overviews & LLM Tracking (2026)](https://www.innflows.com/blog/seo/best-geo-optimization-tools-ai-seo-2026), [GEO Audit Tools for Technical SEO: 8 Platforms Compared](https://www.innflows.com/blog/seo/best-technical-geo-ai-readiness-audit-tools-2026), [7 GEO Platforms Compared](https://www.innflows.com/blog/seo/how-to-choose-geo-tools-for-ai-search-visibility-monitoring), and [Profound Pricing & 5 Self-Serve Alternatives](https://www.innflows.com/blog/seo/profound-pricing-and-alternatives-2026).)*

---

## 7. Copy-Paste Production Templates (`templates/`)

| Template File | Purpose | Key Pitfalls Solved |
| :--- | :--- | :--- |
| **[`templates/robots.txt`](./templates/robots.txt)** | RFC 9309 surgical AI crawler policy | Explicitly allows `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, and `PerplexityBot` while optionally restricting `GPTBot` / `ClaudeBot` / `Google-Extended` pre-training except on `/` and `/pricing` |
| **[`templates/llms.txt`](./templates/llms.txt)** | Clean Markdown machine summary for SaaS & docs | Structured `text/plain` / `text/markdown` overview with explicit pricing tiers, core docs links, and official entity URLs |
| **[`templates/saas-jsonld-graph.json`](./templates/saas-jsonld-graph.json)** | Connected Schema.org `@graph` (`Organization` + `WebSite` + `SoftwareApplication` + `FAQPage`) | Fixes the `76.3%` missing `SoftwareApplication` gap and links first-party entities to external profiles via stable `@id` URIs and `sameAs` |

---

## 8. 10-Point Technical AI-Readiness Checklist

Run an instant automated check in your browser ([Free Website AI-Readiness Checker](https://www.innflows.com/tools/ai-readiness-checker), no signup) or terminal before manual review:

```bash
npx @innflows/ai-readiness-audit https://yourdomain.com
```

- [ ] **1. Non-JS HTTP `200` at the CDN/WAF Edge**: Plain HTTP requests (`curl` without browser cookies/JS) to `/`, `/pricing`, and `/docs` return `200 OK`—not Cloudflare `403` or Vercel `429`.
- [ ] **2. Search vs. Training Bot Split in `/robots.txt`**: `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, and `Bingbot` are allowed on public product and documentation routes.
- [ ] **3. Valid Plaintext `/llms.txt` (No SPA Soft-404)**: `/llms.txt` serves `text/plain` or `text/markdown` (`5–25 KB` recommended); unused `/llms-full.txt` returns `404` rather than an `HTTP 200` `<!doctype html>` app shell.
- [ ] **4. Discoverable XML Sitemap**: `/sitemap.xml` returns valid XML `<loc>` entries and is declared via `Sitemap:` inside `/robots.txt`.
- [ ] **5. Initial SSR HTML Extractability**: Product specs, pricing tiers, comparison tables, and FAQ answers exist in initial server-rendered HTML (`≥ 1,200` visible characters)—never gated behind unmounted React/Vue click tabs.
- [ ] **6. Self-Referencing `<link rel="canonical">`**: Prevents UTM parameters, regional mirrors, or staging hosts from splitting citation authority.
- [ ] **7. `@id`-Linked `Organization` + `sameAs` Graph**: Connects your domain to verified GitHub, LinkedIn, X, G2, Capterra, npm, or marketplace listings so LLMs disambiguate your brand from lookalike names.
- [ ] **8. Explicit `SoftwareApplication` / `Product` Schema**: Declares `applicationCategory`, `operatingSystem`, `featureList`, and transparent `Offer` pricing in JSON-LD.
- [ ] **9. Multi-Vendor Comparison & `vs` Pages**: Publishes factual, dated comparison tables so Gemini (`42.7%` `best/top`, `17.0%` `vs/comparison`) and ChatGPT (`Brand Prior Gate`) retrieve your brand alongside category incumbents.
- [ ] **10. Prompt-Level Unbranded Monitoring**: Separates **unbranded category prompts** from **branded recall prompts** and tracks both query fan-out and cited URLs across engines over time.

---

## 9. Contributing & Citation

Contributions of peer-reviewed papers, reproducible benchmarks, open-source tools, and factual corrections to vendor specifications are welcome! Please read [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening a pull request.

If you reference the open benchmark datasets or framework in academic papers, blog posts, or industry reports, you can cite this repository via GitHub's **"Cite this repository"** button ([`CITATION.cff`](./CITATION.cff)) or attribute:

> **Innflows Research (2026).** *Awesome GEO & AEO: Generative and Answer Engine Optimization Research, AI Crawler Specifications & Open Benchmarks.* `https://github.com/innflows/awesome-geo-aeo` · `https://www.innflows.com`

### Listed Projects & Benchmarks (Optional Badge)

Projects, datasets, and studies included in this index are welcome to display the official listing badge or reference link:

![Listed on Awesome GEO & AEO](./assets/listed-badge.svg)

```markdown
[![Listed on Awesome GEO & AEO](https://raw.githubusercontent.com/innflows/awesome-geo-aeo/main/assets/listed-badge.svg)](https://github.com/innflows/awesome-geo-aeo)
```

```html
Listed in <a href="https://github.com/innflows/awesome-geo-aeo">Awesome GEO &amp; AEO</a> (maintained by <a href="https://www.innflows.com">Innflows Research</a>)
```

## License

Dedicated to the public domain under **[CC0 1.0 Universal](./LICENSE)** in accordance with Awesome list standards.
