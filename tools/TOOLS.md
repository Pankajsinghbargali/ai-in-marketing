# 🛠️ AI Tools for Marketers — The Guide

Every AI tool a performance marketer actually needs, grouped by job: chat interfaces for daily work, API platforms and routers for building, local runners for privacy and control, and the automation layer that wires AI into your workflows.

**Fact rule:** prices come only from [docs/research.md](../docs/research.md) (official provider pages, checked 7 Dec 2026). Where research.md has no verified price, this guide says **verify on site** — that is deliberate, not lazy. Model prices change fast; a wrong number printed confidently is worse than an honest "check it".

**Verdicts** are for one reader: a solo performance marketer in India, running Meta + Google Ads for real estate, travel and B2B clients, who wants maximum output per rupee and zero client-data risk.

---

## 💬 Chat interfaces — where daily work happens

### ChatGPT (OpenAI)

- **What it is:** OpenAI's chat product; the same model family as the OpenAI API (gpt-6.2-astra at $8.00 / $40.00 per 1M tokens and gpt-6.2-sol at $2.00 / $10.00 on the API, per research.md).
- **Best for:** General-purpose drafting, brainstorming, quick analysis — the default all-rounder.
- **Pricing:** Chat plan prices — **verify on site**. API prices are in [docs/research.md](../docs/research.md) §1. Note: on the official model pages checked, the API **Free tier is listed as "Not supported"** for the main GPT-6 models — do not assume a free API allowance.
- **Verdict: USE** — as a daily chat tool. For API work, price it against Claude and Gemini below before committing volume.

### Claude (Anthropic)

- **What it is:** Anthropic's chat product and API. API lineup per research.md: Fable 5.2 ($8.00 / $40.00), Opus 5.5 ($4.00 / $20.00), Sonnet 5.5 ($2.00 / $10.00) and Haiku 5.5 ($0.10 / $0.50 for prompts up to 100K tokens).
- **Best for:** Long, careful writing and analysis; Haiku 5.5 is the standout cheap tier for classification, extraction and routing at scale.
- **Pricing (verified, claude.com/pricing, checked 7 Dec 2026):** Free $0; Pro $17/mo billed annually ($20 monthly); Max $100/mo (includes $100/mo in API credits); Ultra $200/mo (includes $200/mo in API credits). API billing is separate from chat plans except for those stated Max/Ultra credits. No free API tier was listed on the official pricing docs — **verify on site** for any trial credit.
- **Verdict: USE** — Sonnet 5.5 is a mid-tier workhorse at the same price as gpt-6.2-sol, and Haiku 5.5 is hard to beat for bulk cheap work.

### Gemini (Google)

- **What it is:** Google's chat product, Google AI Studio and the Gemini API. API lineup per research.md: Gemini 4 Carbon ($4.00 / $20.00), Gemini 4 Hydrogen ($1.50 / $7.50, 1M-token context), Gemini 3.8 Flash ($0.75 / $3.75 until 31 Dec 2026, then $1.50 / $7.50), Gemini 3.5 Flash-Lite ($0.30 / $2.50).
- **Best for:** Starting free, and long inputs — Hydrogen's 1M-token context window suits big competitor, review and transcript dumps.
- **Pricing:** Free tier exists with free input and output tokens on Hydrogen, 3.8 Flash and Flash-Lite within free-tier limits (exact rate limits shown per project in AI Studio — **verify on site**). Paid prices above. ⚠️ **Privacy:** Google's own pricing page states free-tier content is **used to improve Google's products**; paid tier content is not. Never paste client-confidential data into the free tier.
- **Verdict: USE (paid) / TRY (free, public data only)** — the best free starting point in this guide, with the privacy warning attached.

---

## 🔌 API platforms and routers — for building and automating

### Provider consoles (OpenAI, Anthropic, Google AI Studio, DeepSeek, Alibaba Model Studio, Z.ai, Mistral, Kimi)

- **What they are:** Each model provider's own console — where you create API keys, set spend limits and call models directly at the prices in research.md.
- **Best for:** Direct access at list price, with Batch discounts where offered (50% off Standard at OpenAI, Anthropic and Google on the models shown in research.md; Kimi batch at 60% of standard).
- **Pricing highlights (verified):** DeepSeek `deepseek-flash` is the cheapest verified API here — $0.15 input (cache miss) / $0.60 output per 1M off-peak, half the peak rate outside peak hours (01:00–04:00 and 06:00–10:00 UTC, Mon–Fri). Z.ai's GLM-4.7-Flash is listed **free**. Qwen Plus-tier models start at $0.40 / $1.20 (International, ≤256K input, non-thinking). Kimi per-token prices: **verify on site** — the official price table could not be verified for this repo.
- **Verdict: USE** — go direct when you know which model you want. One key per project, spend limits set, keys in environment variables — never in code, sheets or chats (see [docs/api-usage.md](../docs/api-usage.md)).

### OpenRouter

- **What it is:** A router that exposes many providers' models behind one API and one key.
- **Best for:** Testing several models quickly without opening an account with every provider, and swapping models without rewriting integrations.
- **Pricing:** **Verify on site** — OpenRouter's listings and prices were not checked on its official pages for this repo's research, so no number is printed here.
- **Verdict: TRY** — genuinely useful for model comparison and prototyping; confirm the exact per-model price on site before running volume through it, and compare against going direct.

---

## 🏠 Local runners — AI on your own machine

### Ollama

- **What it is:** Free, open-source (MIT-licensed) tool to download, run and serve LLMs locally with one command (e.g. `ollama run llama3.1`). Provides a local REST API and an OpenAI-compatible endpoint, so automations can call your local model like an API.
- **Best for:** Private drafting, lead-data work, and offline use. Official RAM guidance: at least 8 GB RAM for 7B models, 16 GB for 13B, 32 GB for 33B. A Llama 3.1 8B download is 4.7 GB.
- **Pricing:** Free software; models such as the Hermes series (Nous Research fine-tunes — Hermes 4 14B is built on Qwen3-14B, Hermes 3 on Llama 3.1) are downloadable from Hugging Face, subject to each model's licence. Your real costs are hardware and electricity — local is $0 per token, not $0 overall.
- **Privacy:** Ollama states in its official FAQ that it does not see your prompts when you run models locally. (Its separate cloud-hosted models are not local and are not covered by that statement.)
- **Verdict: USE** — the default local route, especially if you want the local API endpoint for n8n workflows.

### LM Studio

- **What it is:** Desktop app (macOS, Windows, Linux) to discover, download and run local LLMs through a GUI — no terminal required. Runs GGUF models via llama.cpp (and MLX on Apple Silicon), searches Hugging Face, and serves a local OpenAI-compatible API on `localhost:1234`. Can operate entirely offline once models are downloaded.
- **Best for:** Marketers who want local AI without touching a command line.
- **Pricing:** The app is proprietary (not open source); price and commercial-use terms — **verify on site** at lmstudio.ai.
- **Verdict: USE** — pick this over Ollama if GUI matters more than scripting; pick Ollama if you want the open-source runtime and CLI. Either way, expect local models (7B–36B class) to sit below frontier APIs on hard reasoning — see the honest limits in [docs/local-ai-hermes.md](../docs/local-ai-hermes.md).

---

## ⚙️ Automation connectors — AI inside your workflows

### n8n AI nodes

- **What it is:** n8n is the automation platform behind this repo's [workflows/](../workflows/) — its AI/LLM nodes (and plain HTTP Request nodes) let a workflow call a model mid-flow: brief in → copy variants out → saved to a sheet for human review.
- **Best for:** Recurring AI jobs — the ad copy pipeline, weekly competitor scan, reporting digest and SEO prompt chain in this repo are all built this way, and every one stops for human approval before anything publishes.
- **Pricing:** n8n plan / self-hosting costs — **verify on site** (not covered in research.md). The model calls inside the workflow bill at the provider prices in research.md.
- **Verdict: USE** — this is where AI stops being a chat toy and becomes a system. Keep the human-review step; remove it and you have automated mistakes at scale. Flow patterns beyond AI live in [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers).

---

## 🔎 Research and writing tools — only where research.md backs the facts

These are model-provider tools verified in research.md — not standalone apps with invented prices.

| Tool | What it does | Verified price (7 Dec 2026) | Verdict |
|---|---|---|---|
| OpenAI web search tool | Model fetches live web results inside an API call | $10.00 / 1k calls incl. images, plus search content tokens at model rates (preview variant $25.00 / 1k calls) | **TRY** — useful for research flows; watch the per-call fee at volume |
| Gemini grounding (Google Search / Maps) | Grounds Gemini answers in live Google results | 5,000 free requests/month shared across Gemini 3+ models, then $14 / 1,000 requests | **USE** — generous free allowance; remember thinking and tool tokens also bill |
| GLM built-in Web Search (Z.ai) | Search tool inside GLM API calls | $0.01 / use | **TRY** — cheapest verified search tool here |
| DeepSeek Search / Fetch APIs | Standalone search and page-fetch endpoints | $0.75 per 1,000 successful requests each | **TRY** — cheap plumbing for competitor-scan pipelines |
| OpenAI file search | Search over your uploaded files in API calls | Storage $0.10 / GB per day (1 GB free); tool call $2.50 / 1k calls | **SKIP for now** — only worth it when a real document-Q&A workflow needs it |

Any other research or writing app you have heard of: its price is **verify on site** until it is checked against the vendor's own page and added to research.md. This guide does not print numbers it cannot source.

---

## 🚀 Start free — the shortlist

1. **Gemini free tier via Google AI Studio** — Hydrogen, 3.8 Flash and Flash-Lite free of charge within free-tier limits. Public or non-sensitive data only: free-tier content is used to improve Google's products.
2. **GLM-4.7-Flash API (Z.ai)** — listed as free on the official pricing page: a real free API model for testing and low-stakes bulk work.
3. **Qwen free quota (Alibaba Model Studio, Singapore region only)** — 1M free tokens on several models, valid within 90 days of activation; no free quota in other regions for the models listed in research.md.
4. **Ollama or LM Studio + an open-weight model** — free software, no per-token cost, full privacy; needs roughly 8 GB RAM for a 7B model.
5. **Claude Free plan ($0)** — for chat use; note the API has no verified free tier, so API experiments belong on items 1–4.

Start with 1 and 4, add 2 when you wire your first API call — and the day you paste client data anywhere, switch that work to a paid tier or a local model.

---

*All prices: [docs/research.md](../docs/research.md), checked 7 Dec 2026 against official provider pages. Anything marked "verify on site" was not verifiable there — check the vendor's own page before spending.*
