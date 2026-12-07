# AI in Marketing — Verified Fact Base

> Repo: `ai-in-marketing` by Pankaj Singh (performance marketer, India)
> **All facts checked 7 Dec 2026** against official provider pages/docs only, unless a row explicitly says **"verify on site"**.
> Prices are USD per 1M tokens (input / output), Standard / real-time tier, unless stated otherwise. Prices change often — re-check the source URL before publishing any number.
> Rule used throughout: if a price or fact could not be read on an official page, it is written as **verify on site** — never estimated or filled in from memory.

---

## 1. OpenAI

Source for all prices in this section: OpenAI API Pricing page, developers.openai.com/api/docs/pricing — checked 7 Dec 2026

### Model lineup (API, text models shown on the official pricing page)

| Model | Input / 1M | Output / 1M | Cached input / 1M | Checked |
|---|---|---|---|---|
| gpt-6.2-astra | $8.00 | $40.00 | $0.40 | 7 Dec 2026 |
| gpt-6.2-sol | $2.00 | $10.00 | $0.10 | 7 Dec 2026 |
| gpt-6-astra | $10.00 | $50.00 | $1.00 | 7 Dec 2026 |
| gpt-6.1-sol | $2.00 | $10.00 | $0.10 | 7 Dec 2026 |
| gpt-6.1-terra | verify on site | verify on site | verify on site | 7 Dec 2026 — row not readable in the official pricing table as fetched |
| gpt-6-luna | verify on site | verify on site | verify on site | 7 Dec 2026 — same as above |
| chat-latest (ChatGPT model in API) | $5.00 | $30.00 | $0.50 | 7 Dec 2026 |

Other facts from the same official page — checked 7 Dec 2026:
- Regional processing (data residency) endpoints: **+10% uplift** for models released on or after 5 Mar 2026. FedRAMP endpoints also +10%.
- "Priority processing was renamed Fast mode on July 30, 2026."
- Web search tool: $10.00 / 1k calls (incl. images) + search content tokens billed at model rates; web search preview (other models) $25.00 / 1k calls.
- File search: storage $0.10 / GB per day (1 GB free); tool call $2.50 / 1k calls.
- OpenAI models are also billed through Amazon Bedrock and Microsoft Azure when used on those platforms.

Model-page facts — source: OpenAI GPT-6 Sol model page, developers.openai.com/api/docs/models/gpt-6-sol — checked 7 Dec 2026:
- GPT-6 Sol: $2.00 input / $10.00 output per 1M; cached input $0.20 on that model page; prompts over 272K input tokens priced at 2x input/cache and 1.5x output for the full request; Batch and Flex at 50% of Standard; Fast mode at 2x.
- Note the cached-input figure differs between the model page ($0.20) and the pricing-page row for gpt-6.1-sol ($0.10) — different model generations. Do not mix them.

### Free tier
- On the official GPT-6 Sol and GPT-5.2 model pages, the rate-limit table lists the **Free tier as "Not supported"** for those models — source as above, checked 7 Dec 2026.
- No free token allowance for the main text models was listed on the official pricing page as fetched — checked 7 Dec 2026. Any new-account credit amount: **verify on site**.

### Marketer read
- Everyday workhorse on price: gpt-6.2-sol / gpt-6.1-sol at $2 / $10.
- Top capability: gpt-6.2-astra at $8 / $40 — 4x the Sol input and output price.

---

## 2. Google Gemini

Source for all prices in this section: https://ai.google.dev/gemini-api/docs/pricing — checked 7 Dec 2026

### Model lineup and pricing (Paid tier, Standard)

| Model | Input / 1M | Output / 1M (incl. thinking tokens) | Cached input / 1M | Free tier | Checked |
|---|---|---|---|---|---|
| Gemini 4 Carbon (`gemini-4-carbon`) | $4.00 | $20.00 | $0.20 | Not available | 7 Dec 2026 |
| Gemini 4 Neon (`gemini-4-neon`) | $3.00 | $15.00 | $0.15 | Not available | 7 Dec 2026 |
| Gemini 4 Hydrogen (`gemini-4-hydrogen`) | $1.50 | $7.50 | $0.075 | Free of charge | 7 Dec 2026 |
| Gemini 4 Argon (`gemini-4-argon`) | $4.00 | $20.00 | $0.20 | Not available | 7 Dec 2026 |
| Gemini 3.8 Flash (`gemini-3.8-flash`) | $0.75 until 31 Dec 2026, then $1.50 from 1 Jan 2027 | $3.75 until 31 Dec 2026, then $7.50 | $0.075, then $0.15 | Free of charge | 7 Dec 2026 |
| Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`) | $0.30 | $2.50 | $0.03 | Free of charge | 7 Dec 2026 |

Notes from the same official page — checked 7 Dec 2026:
- Gemini 4 Carbon is described by Google as "our most capable reasoning model"; 1M-token context window per the model description on the pricing page; **not available on the Free tier**.
- Gemini 4 Hydrogen: 1M-token context window, aimed at "everyday coding and agentic workflows".
- **Gemini 4 Argon is deprecated**: effective 15 Dec 2026 it will no longer be selectable in Google AI Studio, and API requests to `gemini-4-argon` automatically route to Gemini 4 Carbon at Carbon rates.
- Batch and Flex tiers are 50% of Standard on the models shown (e.g. Carbon Batch/Flex $2.00 / $10.00; Hydrogen Batch/Flex $0.75 / $3.75).
- Grounding with Google Search / Google Maps: 5,000 free requests per month shared across Gemini 3 and newer models, then $14 per 1,000 requests (daily cap 1,500/day noted on the page).
- Every token is billed, including thinking tokens and internal tool system instructions when using grounding.

### Free tier
- Free tier exists: "Limited access to certain models", "Free input & output tokens", Google AI Studio access — source as above, checked 7 Dec 2026.
- Free of charge (within free-tier limits) on: Gemini 4 Hydrogen, Gemini 3.8 Flash, Gemini 3.5 Flash-Lite (and other models listed on the page).
- **Not** on free tier: Gemini 4 Carbon, Gemini 4 Neon, Gemini 4 Argon.
- Exact free-tier RPM / TPM / RPD numbers: **verify on site** — Google does not publish a fixed per-model numeric table on the pricing page as fetched; limits are shown per project in Google AI Studio.
- Data trade-off (official, on the pricing page): Free tier content is **"Used to improve our products: Yes"**; Paid tier: **No**. This applies model by model in each pricing table — checked 7 Dec 2026.

---

## 3. Anthropic Claude

Source for all API prices in this section: https://platform.claude.com/docs/en/about-claude/pricing — checked 7 Dec 2026
Plan prices: https://claude.com/pricing — checked 7 Dec 2026

### Model lineup and pricing (API, per MTok = 1M tokens)

| Model | Positioning (official) | Input / 1M | Output / 1M | Checked |
|---|---|---|---|---|
| Claude Fable 5.2 | Demanding reasoning and long-horizon agentic work | $8.00 | $40.00 | 7 Dec 2026 |
| Claude Opus 5.5 | Long-running agentic coding and knowledge work | $4.00 | $20.00 | 7 Dec 2026 |
| Claude Sonnet 5.5 | "The best combination of speed and intelligence" | $2.00 | $10.00 | 7 Dec 2026 |
| Claude Haiku 5.5 — prompts up to 100,000 tokens | High-volume, latency-sensitive tasks: classification, extraction, routing | $0.10 | $0.50 | 7 Dec 2026 |
| Claude Haiku 5.5 — prompts over 100,000 tokens | Same model, long-prompt rate | $0.50 | $2.50 | 7 Dec 2026 |
| Claude Haiku 4.5 (legacy, still listed) | — | $1.00 | $5.00 | 7 Dec 2026 |
| Claude Sonnet 4.6 (legacy, still listed) | — | $3.00 | $15.00 | 7 Dec 2026 |
| Claude Opus 4.8 / 4.7 / 4.6 / 4.5 (legacy, still listed) | — | $5.00 | $25.00 | 7 Dec 2026 |

Other facts from the same official page — checked 7 Dec 2026:
- Batch API: **50% discount** on input and output (e.g. Fable 5.2 Batch $4 / $20; Sonnet 5.5 Batch $1 / $5; Haiku 5.5 Batch $0.05 / $0.25 up to 100K prompt).
- Prompt caching: cache read is 0.1x base input on most models; Fable 5.2 cache hit $0.20 / MTok; Opus 5.5 $0.20; Sonnet 5.5 $0.10. Cache writes: 5-minute = 1.25x base input, 1-hour = 2x base input.
- Claude 4.6 and later models (except Haiku 5.5) include the full **1M-token context window at standard pricing**.
- US-only inference (`inference_geo: "us"`) on Claude 4.6+ models: **1.1x pricing multiplier**. Global routing (default) = standard pricing.
- Fast mode: Fable 5.2 $16 / $80; Opus 5.5 $8 / $40 per MTok.
- Tokenizer note (official): Claude 4.7 and later models use a newer tokenizer producing **approximately 30% more tokens for the same text** — real cost per request rises even at the same per-token price.
- Claude Mythos 5.2 is also listed at $8 / $40 alongside Fable 5.2; access conditions: **verify on site**.

### Free tier / plans (context, not API)
- Claude API: no free API tier was listed on the official pricing docs page as fetched — **verify on site** before claiming any API trial credit.
- Consumer plans on claude.com/pricing — checked 7 Dec 2026: Free $0; Pro $17/mo billed annually ($20 monthly); Max $100/mo (includes $100/mo in API credits); Ultra $200/mo (includes $200/mo in API credits). API billing is separate from chat plans except for those stated Max/Ultra credits.

---

## 4. Chinese models

### 4.1 DeepSeek

Source: https://api-docs.deepseek.com/quick_start/pricing — checked 7 Dec 2026

| Model (API name) | Served by | Input cache hit / 1M | Input cache miss / 1M | Output / 1M | Checked |
|---|---|---|---|---|---|
| `deepseek-flash` — off-peak | DeepSeek-V4.1-Flash-1017 | $0.003 | $0.15 | $0.60 | 7 Dec 2026 |
| `deepseek-flash` — peak | DeepSeek-V4.1-Flash-1017 | $0.006 | $0.30 | $1.20 | 7 Dec 2026 |
| `deepseek-v4-pro` — off-peak | DeepSeek-V4-Pro-0813 | $0.022 | $0.66 | $1.98 | 7 Dec 2026 |
| `deepseek-v4-pro` — peak | DeepSeek-V4-Pro-0813 | $0.044 | $1.32 | $3.96 | 7 Dec 2026 |

Facts from the same official page — checked 7 Dec 2026:
- Peak hours: 01:00–04:00 and 06:00–10:00 UTC, Monday–Friday, excluding Chinese public holidays. Off-peak is half the peak rate; all other hours (incl. weekends) are off-peak.
- Context length 1M; max output 384K; both models support JSON output, tool calls, Responses API and Anthropic API format; `deepseek-flash` supports vision, `deepseek-v4-pro` does not.
- Base URLs: api.deepseek.com (OpenAI format) and api.deepseek.com/anthropic (Anthropic format).
- Concurrency limits (not RPM): 2,500 for `deepseek-flash`, 500 for `deepseek-v4-pro`.
- Standalone Search API and Fetch API: $0.75 per 1,000 successful requests each. File parsing / OCR: $0.225 per 1,000 pages. TTS $0.45 per 10,000 characters (list); ASR $0.116 per hour (list); both shown at 50% limited-time prices on the page.
- Since 18 Nov 2026, server-side search/fetch tool calls triggered by the model are no longer billed per call; their results are billed as model tokens.
- Billing is from topped-up balance or granted balance (granted balance used first). No free API tier is stated on the pricing page — **verify on site** for any new-account granted balance.
- Marketing strengths (use-case fit, not a provider claim): cheapest verified frontier-adjacent API in this file; 1M context suits long competitor / landing-page / review corpora; Anthropic-format endpoint eases swapping in existing Claude tooling.

### 4.2 Qwen (Alibaba)

Source: https://www.alibabacloud.com/help/en/model-studio/model-pricing (Alibaba Cloud Model Studio, International / Singapore deployment scope) — checked 7 Dec 2026

Access route: Alibaba Cloud Model Studio (DashScope), OpenAI-compatible API. Prices below are the page's "original" (list) prices; the page states promotional offers are only visible in the Model Studio console.

| Model ID | Input / 1M | Output / 1M | Free quota (Singapore only) | Checked |
|---|---|---|---|---|
| `qwen4-max` (International) | $1.50 | $4.50 | 1M tokens | 7 Dec 2026 |
| `qwen3.8-max` (International) | $2.00 | $6.00 | 1M tokens | 7 Dec 2026 |
| `qwen3.7-max` (International) | $2.50 | $7.50 | None | 7 Dec 2026 |
| `qwen-max` (International, non-thinking only) | $1.60 | $6.40 | None | 7 Dec 2026 |
| `qwen3.7-plus` (International, ≤256K input, non-thinking output) | $0.40 | $1.60 | 1M tokens | 7 Dec 2026 |
| `qwen-plus` / `qwen-plus-2025-12-01` (International, ≤256K input, non-thinking output) | $0.40 | $1.20 | None | 7 Dec 2026 |

Facts from the same official page — checked 7 Dec 2026:
- Tiered billing: the unit price depends on total input tokens in a single request; all tokens in the request bill at that tier's price (Plus models cost more above 256K input).
- Thinking-mode output on Plus models is billed higher than non-thinking output (e.g. `qwen-plus` ≤256K: $1.20 non-thinking vs $4.00 thinking, chain-of-thought + response).
- Batch calls, where supported: 50% of the real-time price. Context caching discounts input only; batch and cache discounts cannot combine.
- Free quota: only in the Singapore region, valid within 90 days of Model Studio activation / model release / approval (whichever is later). No free quota in other regions for the models listed.
- Qwen Flash model prices: **verify on site** — the Flash section of the official page was not fully read in this pass.
- Marketing strengths (use-case fit): low Plus-tier prices for high-volume copy variants and classification; Max tier for long-document summarisation; tiered pricing means long competitor dumps cost more per token than short prompts — budget by request size.

### 4.3 Kimi (Moonshot AI)

Source: https://platform.kimi.ai/docs/pricing/chat (Kimi API Platform, "Model Inference Pricing", page updated 2026-11-12 as shown on the page) — checked 7 Dec 2026

Verified on the official page — checked 7 Dec 2026:
- K3 series models (`kimi-k3.1-pro`, `kimi-k3`) support a **1,048,576-token context window**.
- K2 series models support a **262,144-token context window**.
- Batch API inference for `kimi-k3.1-pro` and `kimi-k3` is billed at **60% of the standard price**.
- Context caching is enabled automatically; cache writes are billed by TTL (5 min / 1 hour) on K3 series; cached input is billed at the cache-hit price only.
- File content extraction and file storage APIs are listed as **temporarily free**; extracted document content passed as model input is billed as tokens.
- 1 MTok = 1,000,000 tokens; prices exclude applicable taxes, calculated at checkout by jurisdiction.

**Could not verify:** the per-model price table itself (input / output / cached-input per MTok for `kimi-k3.1-pro`, `kimi-k3`, `kimi-k2.7-code`, `kimi-k2.6`) did not render in the text of the official page as fetched. All Kimi per-token prices in this file are therefore: **verify on site** at the Kimi pricing page above — do not publish a Kimi price from this file.
- Access routes beyond Moonshot's own API (OpenRouter, Together, Fireworks listings for Kimi models): **verify on site** per provider — not checked on those providers' official pages in this pass.
- Marketing strengths (use-case fit, based only on the verified facts above): 1M context for very long briefs / transcripts / competitor corpora; batch discount for non-urgent bulk jobs.

### 4.4 GLM (Zhipu AI / Z.ai)

Source (international platform): https://docs.z.ai/guides/overview/pricing (page updated 2026-12-02 as shown on the page) — checked 7 Dec 2026
China platform: BigModel (open.bigmodel.cn), prices in CNY — **verify on site**; only the USD Z.ai prices below were read on an official page.

| Model | Input / 1M | Cached input / 1M | Output / 1M | Checked |
|---|---|---|---|---|
| GLM-5.4 | $1.40 | $0.26 | $4.40 | 7 Dec 2026 |
| GLM-5.3 | $1.40 | $0.26 | $4.40 | 7 Dec 2026 |
| GLM-5.3-Flash | $0.15 | $0.03 | $0.50 | 7 Dec 2026 |
| GLM-5.3-FlashX | $0.37 | $0.075 | $1.25 | 7 Dec 2026 |
| GLM-5.2 / GLM-5.1 | $1.40 | $0.26 | $4.40 | 7 Dec 2026 |
| GLM-5 | $1.00 | $0.20 | $3.20 | 7 Dec 2026 |
| GLM-4.7 / GLM-4.6 | $0.60 | $0.11 | $2.20 | 7 Dec 2026 |
| GLM-4.5-Air | $0.20 | $0.03 | $1.10 | 7 Dec 2026 |
| GLM-4.7-Flash | Free | Free | Free | 7 Dec 2026 |
| GLM-4.5-Flash | Free | Free | Free | 7 Dec 2026 |
| GLM-4.6V-Flash (vision) | Free | Free | Free | 7 Dec 2026 |

Facts from the same official page — checked 7 Dec 2026:
- Cached-input storage listed as "Limited-time Free".
- Built-in Web Search tool: $0.01 / use. GLM-Image: $0.015 / image.
- Access routes: Z.ai direct API (international, USD) and BigModel direct API (China, CNY); GLM models are also hosted on some third-party platforms (e.g. Mistral's pricing page lists GLM-5.3 at $1.40 / $4.40 and GLM 5.3 Flash at $0.15 / $0.50 — source: https://docs.mistral.ai/inference/pricing, checked 7 Dec 2026).
- Marketing strengths (use-case fit): genuinely free Flash API models for testing and low-stakes bulk work; flagship GLM-5.4/5.3 output price ($4.40) is well under US frontier output prices in this file.

---

## 5. Open-weight models

### 5.1 Llama (Meta)

Sources: official Meta llama-models repo README and Meta's Llama getting-the-models docs page — checked 7 Dec 2026

- Latest open Llama generation in the official repo table: **Llama 4** (released 5 Apr 2025) — Scout (17B-16E, 10M context) and Maverick (17B-128E, 1M context), under the **Llama 4 Community License** (not Apache/MIT — a custom community licence with an Acceptable Use Policy).
- Earlier generations still listed: Llama 3.3 70B (128K), Llama 3.2 1B/3B and Vision 11B/90B, Llama 3.1 8B/70B/405B (128K), Llama 3 8B/70B, Llama 2 7B/13B/70B — each under its own Llama licence version.
- Licence basics (from the official repo/docs): weights are licensed for researchers **and commercial entities**; you must accept the licence before download; Meta distributes via its download form (signed URL by email, expires after 24 hours / limited downloads) and via Hugging Face (`meta-llama` org, gated by licence acceptance).
- Llama 3.1 405B needs ~750 GB disk and multi-node inference per the official getting-the-models page — it is not a laptop model.
- How accessed: self-host (Ollama / LM Studio / vLLM etc.), or hosted APIs from third-party providers — hosted per-token prices vary by provider: **verify on site** per provider (not checked in this pass).
- Note: Meta's newer frontier line ("Muse") is separate from Llama — do not describe Llama 4 as Meta's current frontier model without checking Meta's official pages again.

### 5.2 Mistral

Source: Mistral documentation pricing page, docs.mistral.ai/inference/pricing — checked 7 Dec 2026

Hosted API (La Plateforme / Mistral Studio), global endpoints; EU regional inference +10%:

| Model | Input / 1M | Cached input / 1M | Output / 1M | Checked |
|---|---|---|---|---|
| Mistral Large 4 | $0.70 | $0.07 | $2.10 | 7 Dec 2026 |
| Mistral Small 4 | $0.15 | — | $0.60 | 7 Dec 2026 |
| Ministral 3 (14B) | $0.20 | — | $0.20 | 7 Dec 2026 |
| Ministral 3 (8B) | $0.15 | — | $0.15 | 7 Dec 2026 |
| Ministral 3 (3B) | $0.10 | — | $0.10 | 7 Dec 2026 |
| Mistral 7B | $0.25 | — | $0.25 | 7 Dec 2026 |
| Magistral Medium (reasoning) | $2.00 | — | $5.00 | 7 Dec 2026 |
| Magistral Small (reasoning) | $0.50 | — | $1.50 | 7 Dec 2026 |
| Mistral Moderation 2 | Free | — | — | 7 Dec 2026 |

- The same official Mistral pricing page also hosts third-party open models (DeepSeek V4.1 Flash 1017 at $0.30 / $1.20; GLM-5.3 at $1.40 / $4.40) — a single-key access route for those models.
- Licence basics: Mistral releases models under different licences by model — some open-weight models are Apache 2.0 and the flagship line has used Mistral's own open-weight / research licences. Per-model licence for Mistral Large 4, Small 4 and Ministral 3: **verify on site** on each model's official model card before claiming a licence in the repo. Do not state "all Mistral models are Apache 2.0" — that is not safe.
- How accessed: Mistral hosted API, third-party hosted APIs, or self-hosted weights (GGUF via Ollama / LM Studio, or vLLM) where the model's licence allows it.

---

## 6. Local / self-hosted

### 6.1 Nous Hermes models (Nous Research)

Sources: official Nous Research model cards on Hugging Face (Hermes-4.3-36B-GGUF, Hermes-4-14B, Hermes-3-Llama-3.1-70B) — checked 7 Dec 2026

What they are:
- Hermes is Nous Research's fine-tuned assistant model series, built on third-party base models and aligned for steerability, function calling / structured output, roleplay and multi-turn conversation. They are **fine-tunes, not base models trained from scratch by Nous**.
- Hermes 4.3 36B: hybrid-mode reasoning model based on **ByteDance Seed 36B** base; GGUF version published by Nous Research; described as trained in a decentralised manner using Psyche.
- Hermes 4 14B: hybrid-mode reasoning model based on **Qwen3-14B**; model card metadata lists licence **Apache-2.0**; Hermes 4 also exists in larger sizes (70B, 405B per the model card).
- Hermes 3: built on Llama 3.1 (e.g. Hermes-3-Llama-3.1-70B), ChatML prompt format, function-calling support, GGUF + FP8 quantised variants published by Nous Research.
- Access: download weights from Hugging Face and run locally (GGUF in LM Studio / Ollama / llama.cpp), or via hosted inference providers listed on the model cards (Nous Portal and others) — hosted prices: **verify on site**.
- Marketing fit: strong instruction-following fine-tunes for copy drafting and structured outputs where a local, steerable model is wanted; quality is below the frontier API models in §1–§3 on hard reasoning (see honest limits below).

### 6.2 Ollama

Sources: Ollama library page and the official Ollama GitHub README — checked 7 Dec 2026

- What it does: free, open-source (MIT-licensed runtime) tool to download, run and serve LLMs on your own machine with one command, e.g. `ollama run llama3.1`. Provides a local REST API (default port 11434) and an OpenAI-compatible endpoint.
- Model library examples from the official README: Llama 3.1 8B download 4.7 GB; 70B 40 GB; 405B 231 GB; Mistral 7B 4.1 GB.
- **Official RAM guidance (from the Ollama README): at least 8 GB RAM for 7B models, 16 GB for 13B models, 32 GB for 33B models.**
- Privacy: Ollama states in its official FAQ that it does not see your prompts when you run models locally. Ollama also offers separate cloud-hosted models that require sign-in — those are **not** local and are not covered by the local privacy statement.

### 6.3 LM Studio

Source: official LM Studio docs index (lmstudio.ai) — checked 7 Dec 2026

- What it does: desktop app (macOS, Windows, Linux) to discover, download and run local LLMs through a GUI — no terminal required. Searches/downloads models via Hugging Face.
- Runs GGUF models via llama.cpp; on Apple Silicon also runs MLX models. Provides a local REST API / OpenAI-compatible server on `localhost:1234`.
- "LM Studio can operate entirely offline" once model files are downloaded (official docs).
- The app itself is proprietary (not open source); personal / internal business use terms and any price: **verify on site** at lmstudio.ai. A headless daemon (`llmster`) and `lms` CLI exist per the official docs.

### 6.4 Typical hardware needs (guidance, not a provider price)

Only the Ollama line is a provider-published figure; the rest is standard quantisation arithmetic — label it as guidance in any published copy.

| Model size | Ollama official RAM guidance | Practical guidance (estimate — label as such) |
|---|---|---|
| ~3–4B | — | Runs on 8 GB RAM machines at 4-bit quantisation |
| 7–8B | At least 8 GB RAM | Comfortable at 16 GB RAM; ~6–8 GB VRAM for full GPU offload at Q4 |
| 13–14B | At least 16 GB RAM | 16–24 GB unified RAM / VRAM at Q4 |
| 32–36B | At least 32 GB RAM (33B class) | 24–32 GB VRAM at Q4, or 32–64 GB system RAM with partial CPU offload (slower) |
| 70B | — | ~40 GB download for Llama 3.1 70B (Ollama library); needs ~48 GB+ VRAM/RAM at Q4 — workstation class, not a typical laptop |

### 6.5 Privacy, control, and honest limits

Benefits (factual):
- Prompts and data stay on the machine when running locally — no API provider receives them. This is the only setup in this file where privacy does not depend on a provider's policy.
- No per-token cost; cost is hardware + electricity. No rate limits other than your own hardware. Works offline. You choose the exact model version and quantisation, and can fine-tune / customise (subject to each model's licence).

Limits (honest):
- Quality gap: local models a marketer can realistically run (7B–36B class) are weaker than gpt-6.2-astra, Claude Fable 5.2 or Gemini 4 Carbon on long, complex reasoning, long-context coherence and instruction-heavy multi-step work.
- Speed: generation speed depends entirely on local GPU/RAM; large models on CPU-only machines are slow.
- No built-in web search, grounding or hosted tools — you must wire those yourself.
- You own updates, security, backups and troubleshooting. Quantisation (e.g. 4-bit) trades some quality for fit.
- Model licences still apply locally — "open-weight" does not mean "no licence" (see Llama Community License, §5.1).

---

## 7. Cost comparison

### Token assumptions (estimates — state these wherever the table is reused)

- **One ad copy set** (a set of ad variants for one campaign): **2,000 input / 1,500 output tokens** — ESTIMATE.
- **One competitor scan summary** (summarising collected competitor pages/ads into one summary): **20,000 input / 2,000 output tokens** — ESTIMATE.
- **One weekly report insight pass** (account data summary in, insights/recommendations out): **10,000 input / 3,000 output tokens** — ESTIMATE.
- Formula: cost = (input tokens × input price + output tokens × output price) / 1,000,000. Standard tier, no caching, no Batch discount, no thinking-token surcharge. Reasoning/thinking models can bill extra output (thinking) tokens — real bills can be higher.
- All per-task figures below are **ESTIMATES** computed only from the verified prices in §1–§5.

### Per-task cost table (USD, ESTIMATES)

| Provider / model | Price in / out per 1M (verified) | Ad copy set (est.) | Competitor scan (est.) | Weekly report pass (est.) |
|---|---|---|---|---|
| OpenAI gpt-6.2-astra | $8.00 / $40.00 | $0.076 | $0.240 | $0.200 |
| OpenAI gpt-6.2-sol | $2.00 / $10.00 | $0.019 | $0.060 | $0.050 |
| Google Gemini 4 Carbon | $4.00 / $20.00 | $0.038 | $0.120 | $0.100 |
| Google Gemini 4 Hydrogen | $1.50 / $7.50 | $0.014 | $0.045 | $0.038 |
| Google Gemini 3.8 Flash (until 31 Dec 2026) | $0.75 / $3.75 | $0.007 | $0.023 | $0.019 |
| Google Gemini 3.5 Flash-Lite | $0.30 / $2.50 | $0.004 | $0.011 | $0.011 |
| Google Gemini — free-tier models (Hydrogen / 3.8 Flash / Flash-Lite) | Free of charge within free-tier limits | $0.00 | $0.00 | $0.00 |
| Anthropic Claude Fable 5.2 | $8.00 / $40.00 | $0.076 | $0.240 | $0.200 |
| Anthropic Claude Sonnet 5.5 | $2.00 / $10.00 | $0.019 | $0.060 | $0.050 |
| Anthropic Claude Haiku 5.5 (≤100K prompt) | $0.10 / $0.50 | $0.001 | $0.003 | $0.003 |
| DeepSeek deepseek-flash (off-peak) | $0.15 / $0.60 | $0.001 | $0.004 | $0.003 |
| DeepSeek deepseek-flash (peak) | $0.30 / $1.20 | $0.002 | $0.008 | $0.007 |
| DeepSeek deepseek-v4-pro (off-peak) | $0.66 / $1.98 | $0.004 | $0.017 | $0.013 |
| Alibaba Qwen qwen4-max (Intl) | $1.50 / $4.50 | $0.010 | $0.039 | $0.029 |
| Alibaba Qwen qwen-plus (Intl, ≤256K, non-thinking) | $0.40 / $1.20 | $0.003 | $0.010 | $0.008 |
| Z.ai GLM-5.4 / GLM-5.3 | $1.40 / $4.40 | $0.009 | $0.037 | $0.027 |
| Z.ai GLM-5.3-Flash | $0.15 / $0.50 | $0.001 | $0.004 | $0.003 |
| Z.ai GLM-4.7-Flash | Free | $0.00 | $0.00 | $0.00 |
| Mistral Large 4 | $0.70 / $2.10 | $0.005 | $0.018 | $0.013 |
| Mistral Small 4 | $0.15 / $0.60 | $0.001 | $0.004 | $0.003 |
| Moonshot Kimi (all models) | verify on site | verify on site | verify on site | verify on site |
| Local (Ollama / LM Studio, open weights) | No per-token price | $0.00 token cost* | $0.00 token cost* | $0.00 token cost* |

\* Local token cost is $0; hardware purchase, electricity and your time are real costs but are not quantified here — do not present local as "free" without that note.

Reading the table: at marketing-task volumes, even flagship models cost cents per task. The real cost drivers are volume (thousands of tasks), long inputs (competitor scans, transcripts), thinking-token output, and tool fees (search/grounding) — not the headline per-task price.

---

## 8. API usage facts

### API key discipline (practice — applies to every provider above)
- One key per project / environment; never one shared key across clients.
- Store keys in environment variables or a secrets manager — never in code, Git repos, spreadsheets or chat messages. A key committed to a public repo must be revoked and rotated, not just deleted from the file.
- Set spend / usage limits per key or project where the provider console offers them, and check the usage dashboard weekly.
- Rotate keys on team changes; revoke unused keys.
- Never paste a client's API key or customer data into a free-tier tool whose terms allow training on inputs (see Gemini free tier, §2).

### Rate-limit tiers (only what was verified)
- OpenAI (GPT-6 Sol model page, developers.openai.com — checked 7 Dec 2026): Free tier "Not supported" for that model; paid usage tiers listed as Build 5,000 RPM / 1,000,000 TPM; Launch 10,000 RPM / 4,000,000 TPM; Grow 15,000 RPM / 40,000,000 TPM (Batch queue limits also listed). Tier qualification rules: **verify on site**.
- DeepSeek (official pricing page — checked 7 Dec 2026): limits are **concurrency-based**, not RPM — 2,500 concurrent requests (`deepseek-flash`), 500 (`deepseek-v4-pro`).
- Google Gemini: rate limits depend on usage tier and are shown per project in Google AI Studio; a fixed public numeric table was not found on the official pricing page — **verify on site** (AI Studio / rate-limits docs).
- Anthropic: usage tiers and spend limits exist in the Claude Console; exact current tier thresholds were not read on an official page in this pass — **verify on site**.
- Moonshot Kimi, Alibaba Model Studio, Z.ai, Mistral: tier thresholds **verify on site** in each console/docs.

### Data privacy — does the provider train on API data?
- **Google Gemini (verified)** — official Gemini API pricing page, ai.google.dev — checked 7 Dec 2026: Free tier = content **used to improve Google's products (Yes)**; Paid tier = **No**. Do not put client-confidential data on the Gemini free tier.
- **OpenAI API** — **verify on site** on OpenAI's official enterprise privacy / API data pages before publishing a claim in the repo. (The official data-policy page was not opened in this pass.)
- **Anthropic, DeepSeek, Alibaba, Moonshot, Z.ai, Mistral** — **verify on site** on each provider's official privacy/terms page before publishing a claim. Do not copy a "does not train on API data" claim for any of these from this file.
- General rule for the repo: free tiers across the industry commonly trade data for access; paid API tiers commonly do not train on inputs — but every provider statement in published copy must link to that provider's own current policy page.

---

## Could not verify

Everything below was attempted on official pages on 7 Dec 2026 and could **not** be confirmed there. Each item is marked "verify on site" wherever it appears above. Do not publish these numbers from secondary sources without re-checking the official page in a browser (some official price tables render via JavaScript and do not appear in plain text fetches).

1. **OpenAI gpt-6.1-terra and gpt-6-luna per-token prices** — rows not readable in the official pricing table as fetched. Verify on the OpenAI API pricing page (developers.openai.com).
2. **OpenAI free/new-account credit amount** (if any) and current usage-tier qualification spend thresholds. Verify on the OpenAI developer pricing/docs pages.
3. **OpenAI API data-use / training policy wording** — official policy page not opened in this pass. Verify on OpenAI's official enterprise privacy / API data pages.
4. **Google Gemini exact free-tier RPM / TPM / RPD numbers** — not published as a fixed table on the official pricing page; shown per project in AI Studio. Verify in Google AI Studio.
5. **Anthropic API free tier / trial credit, usage-tier thresholds, and data-training policy wording** — not read on an official page in this pass (model prices themselves were verified). Verify on the Claude Platform pricing docs (platform.claude.com) and Anthropic's official legal/privacy pages.
6. **Moonshot Kimi per-token prices** for `kimi-k3.1-pro`, `kimi-k3`, `kimi-k2.7-code`, `kimi-k2.6` (input/output/cached) — the price table on the Kimi pricing page (platform.kimi.ai/docs/pricing/chat) did not render in text form. Verify on site in a browser.
7. **Kimi access via OpenRouter / Together / Fireworks and their prices** — not checked on those providers' official pages in this pass. Verify per provider.
8. **Alibaba Qwen Flash model prices** (e.g. qwen-flash / qwen3.x-flash tiers) and Qwen context-window figures per model — Flash section of the Alibaba Model Studio pricing page not fully read. Verify on site.
9. **Zhipu BigModel (China) CNY prices** — only the international Z.ai USD page was verified. Verify on the BigModel pricing page (open.bigmodel.cn).
10. **Mistral per-model licences** (Apache 2.0 vs Mistral open-weight/research licences for Large 4, Small 4, Ministral 3) — verify on each official model card before stating a licence.
11. **Llama hosted-API prices** (any provider) and Meta "Muse" model facts — not checked on official pages in this pass. Llama licence/download facts in §5.1 were verified; hosted prices were not.
12. **LM Studio price/licence terms** for commercial use — verify at lmstudio.ai.
13. **Nous Hermes hosted inference prices** (Nous Portal etc.) — model facts verified from official model cards; hosted prices not checked. Verify on site.
14. **Data-training policies for Anthropic, DeepSeek, Alibaba, Moonshot, Z.ai and Mistral** — see §8. Verify on each provider's official policy page.
15. **Rate-limit tier thresholds for Anthropic, Moonshot, Alibaba, Z.ai and Mistral** — verify in each provider's official docs/console.

---

*End of fact base. Compiled 7 Dec 2026 from official provider pages listed inline. Re-verify all prices before any public launch — model lineups and prices in this file were already changing on the day of checking (e.g. Gemini 3.8 Flash price rises 1 Jan 2027; Gemini 4 Argon deprecated 15 Dec 2026).*
