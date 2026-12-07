# AI Models for Marketers — Which One, For Which Job

> For marketers, not engineers. By Pankaj Singh — performance marketer since 2018 (Meta + Google Ads; luxury real estate, travel, B2B; India NCR).
> All prices in this file come from `docs/research.md`, checked **7 Dec 2026** against official provider pages. Prices change fast — verify on the provider's site before you buy. Anything not verified there is written as **verify on site** — no guessed prices, no guessed specs.

**How to read the prices:** USD per 1M tokens, input / output, Standard (real-time) tier unless stated. Output almost always costs more than input, so a model that writes long answers costs more than its input price suggests.

---

## 1. OpenAI (GPT)

**API access:** OpenAI API directly; also billed through Amazon Bedrock and Microsoft Azure when used on those platforms.

| Model | Input / Output per 1M | Role |
|---|---|---|
| gpt-6.2-astra | $8.00 / $40.00 | Flagship — top capability in this lineup |
| gpt-6.2-sol | $2.00 / $10.00 | Everyday workhorse on price |
| gpt-6.1-sol | $2.00 / $10.00 | Same price point as 6.2-sol |
| gpt-6-astra | $10.00 / $50.00 | Previous flagship |
| chat-latest (the ChatGPT model in the API) | $5.00 / $30.00 | ChatGPT-style behaviour via API |
| gpt-6.1-terra, gpt-6-luna | verify on site | Prices not readable on the official page when checked |

**Best for marketing:**
- **Ad copy and campaign angles:** gpt-6.2-sol is the sensible default — flagship-level tasks rarely need Astra pricing.
- **Hard, one-shot work** (a full funnel strategy doc, a difficult positioning rewrite): gpt-6.2-astra, used sparingly — it costs 4x Sol on both input and output.
- **Cheap bulk work:** Sol is OpenAI's budget point in this verified list; there is no verified cheaper OpenAI text model here. For true bulk, compare the budget models in §4–§5 and §9 first.

**Useful mechanics (verified):**
- GPT-6 Sol: Batch and Flex cost 50% of Standard; Fast mode costs 2x. Prompts over 272K input tokens are priced at 2x input/cache and 1.5x output for the full request — long dumps get expensive fast.
- Web search tool: $10.00 / 1k calls; file search: $2.50 / 1k calls plus storage. Tool fees sit on top of token costs.
- Regional processing endpoints: +10% uplift for models released on or after 5 Mar 2026.

**Free tier:** On the official model pages checked, the Free tier is listed as "Not supported" for GPT-6 Sol / GPT-5.2, and no free token allowance for the main text models was listed on the pricing page. Any new-account credit: **verify on site**.

**Hindi / Hinglish:** No verified claim about Hindi/Hinglish quality was found in the research — **verify on site** / test with your own brief before committing a Hindi campaign to any model in this guide.

---

## 2. Google Gemini

**API access:** Google AI Studio / Gemini API (ai.google.dev).

| Model | Input / Output per 1M | Free tier | Role |
|---|---|---|---|
| Gemini 4 Carbon | $4.00 / $20.00 | Not available | Google's "most capable reasoning model" (Google's words); 1M-token context |
| Gemini 4 Neon | $3.00 / $15.00 | Not available | Upper tier below Carbon |
| Gemini 4 Argon | $4.00 / $20.00 | Not available | **Deprecated** — from 15 Dec 2026 requests auto-route to Carbon at Carbon rates. Do not build on it |
| Gemini 4 Hydrogen | $1.50 / $7.50 | Free of charge | 1M-token context; aimed at everyday and agentic workflows |
| Gemini 3.8 Flash | $0.75 / $3.75 until 31 Dec 2026, then $1.50 / $7.50 | Free of charge | Budget workhorse — note the price doubles on 1 Jan 2027 |
| Gemini 3.5 Flash-Lite | $0.30 / $2.50 | Free of charge | Cheapest paid Gemini in this list |

**Best for marketing:**
- **Long-document analysis:** Carbon and Hydrogen both carry a verified 1M-token context — a full competitor site dump, a long brochure set, or months of reviews in one pass.
- **Research summaries with live web grounding:** Grounding with Google Search / Maps gives 5,000 free requests/month shared across Gemini 3 and newer models, then $14 per 1,000 requests. Remember: every token is billed, including thinking tokens.
- **Cheap bulk work and free testing:** Flash-Lite and 3.8 Flash on the free tier (within free-tier limits) are the lowest-risk way to prototype a workflow.
- **Ad copy:** Hydrogen is the balanced paid default; Carbon for the few jobs where reasoning quality matters more than cost.

**Watch out:** On the **free tier, your content is used to improve Google's products** (official wording, checked 7 Dec 2026). Paid tier: No. Never paste client-confidential data — lead lists, unreleased pricing, client account data — into the free tier.

Batch and Flex tiers are 50% of Standard on the models shown.

---

## 3. Anthropic Claude

**API access:** Claude Platform / Claude Console (platform.claude.com). Consumer plans (claude.com) are separate from API billing, except the stated API credits in Max/Ultra below.

| Model | Input / Output per 1M | Role |
|---|---|---|
| Claude Fable 5.2 | $8.00 / $40.00 | Demanding reasoning and long-horizon agentic work |
| Claude Mythos 5.2 | $8.00 / $40.00 | Also listed at this price; access conditions: verify on site |
| Claude Opus 5.5 | $4.00 / $20.00 | Long-running agentic coding and knowledge work |
| Claude Sonnet 5.5 | $2.00 / $10.00 | "The best combination of speed and intelligence" (Anthropic's words) |
| Claude Haiku 5.5 (prompts ≤100K tokens) | $0.10 / $0.50 | High-volume, latency-sensitive work: classification, extraction, routing |
| Claude Haiku 5.5 (prompts >100K tokens) | $0.50 / $2.50 | Same model, long-prompt rate — watch the jump |
| Legacy: Haiku 4.5 / Sonnet 4.6 / Opus 4.8–4.5 | $1.00/$5.00 · $3.00/$15.00 · $5.00/$25.00 | Still listed; rarely the right buy against the 5.5 line |

**Best for marketing:**
- **Long-document analysis:** Claude 4.6 and later models (except Haiku 5.5) include the full 1M-token context at standard pricing — long briefs, contracts, and research packs in one pass.
- **Writing-heavy work** (long-form content, detailed report narratives, careful rewrites): Sonnet 5.5 is the balanced pick at $2 / $10.
- **Cheap bulk work:** Haiku 5.5 at $0.10 / $0.50 is one of the cheapest verified rates in this whole guide — lead classification, tagging reviews, extracting fields from pages, routing queries.
- **Ad copy:** Sonnet 5.5 for quality variants; Haiku 5.5 when you need hundreds of mechanical variants to filter yourself.

**Useful mechanics (verified):**
- Batch API: 50% discount on input and output.
- Prompt caching: cache reads are 0.1x base input on most models (Sonnet 5.5 cache hit $0.10/MTok) — repeated briefs and brand guidelines get much cheaper when cached. Cache writes cost extra (5-min = 1.25x, 1-hour = 2x base input).
- Tokenizer warning: Claude 4.7+ uses a newer tokenizer producing roughly **30% more tokens for the same text** — your real per-request cost is higher than a naive token count suggests.
- US-only inference on Claude 4.6+ costs 1.1x. Fast mode doubles Fable/Opus prices — avoid unless speed is worth it.

**Plans (context, not API):** Free $0; Pro $17/mo billed annually ($20 monthly); Max $100/mo (includes $100/mo in API credits); Ultra $200/mo (includes $200/mo in API credits) — checked 7 Dec 2026. No free API tier was listed on the official pricing docs: **verify on site** for any trial credit.

---

## 4. DeepSeek

**API access:** api.deepseek.com (OpenAI format) and api.deepseek.com/anthropic (Anthropic format — useful if your tooling already speaks Claude's format).

| Model | Input (cache hit / miss) / Output per 1M | Notes |
|---|---|---|
| deepseek-flash — off-peak | $0.003 / $0.15 / $0.60 | Served by DeepSeek-V4.1-Flash-1017; supports vision |
| deepseek-flash — peak | $0.006 / $0.30 / $1.20 | Peak = 01:00–04:00 and 06:00–10:00 UTC, Mon–Fri, excl. Chinese public holidays |
| deepseek-v4-pro — off-peak | $0.022 / $0.66 / $1.98 | No vision support |
| deepseek-v4-pro — peak | $0.044 / $1.32 / $3.96 | Off-peak is half the peak rate; weekends are off-peak |

**Best for marketing:**
- **Cheap bulk work, full stop.** Flash off-peak is the cheapest verified frontier-adjacent API in the research. Bulk ad variants, review tagging, lead clean-up, first-pass summaries — this is the default budget engine.
- **Long-document analysis:** 1M context, max output 384K (verified) — long competitor, landing-page, and review corpora in one pass.
- **Research summaries:** v4-pro off-peak ($0.66 / $1.98) when Flash quality is not enough, still far below US flagship prices.
- **Timing trick:** schedule non-urgent batch jobs outside peak hours and pay half.

**Other verified facts:** Limits are concurrency-based, not RPM (2,500 concurrent for Flash, 500 for v4-pro). Standalone Search API and Fetch API: $0.75 per 1,000 successful requests each. Billing is from topped-up balance; no free API tier is stated on the pricing page — any granted balance: **verify on site**. Data-use policy: **verify on site** before putting client data through it.

---

## 5. Qwen (Alibaba)

**API access:** Alibaba Cloud Model Studio (DashScope), OpenAI-compatible API. Prices below are International (Singapore deployment) list prices; promotions are only visible inside the console.

| Model | Input / Output per 1M | Free quota (Singapore only) |
|---|---|---|
| qwen4-max | $1.50 / $4.50 | 1M tokens |
| qwen3.8-max | $2.00 / $6.00 | 1M tokens |
| qwen3.7-max | $2.50 / $7.50 | None |
| qwen-max (non-thinking only) | $1.60 / $6.40 | None |
| qwen3.7-plus (≤256K input, non-thinking) | $0.40 / $1.60 | 1M tokens |
| qwen-plus (≤256K input, non-thinking) | $0.40 / $1.20 | None |
| Qwen Flash models | verify on site | — |

**Best for marketing:**
- **Cheap bulk work:** the Plus tier ($0.40 input) is built for high-volume copy variants and classification.
- **Long-document summarisation:** the Max tier, with qwen4-max the cheapest Max on output ($4.50) in this list.
- **Free testing:** 1M-token free quota on several models — but **Singapore region only**, valid within 90 days of activation/release/approval. No free quota in other regions for the models listed.

**Watch out — tiered billing:** the unit price depends on the total input tokens in a *single request*, and all tokens in that request bill at that tier's price. Plus models cost more above 256K input. Thinking-mode output also bills higher than non-thinking (e.g. qwen-plus ≤256K: $1.20 non-thinking vs $4.00 thinking). Budget by request size, not by monthly average. Batch (where supported) is 50%; batch and cache discounts cannot combine.

---

## 6. Kimi (Moonshot AI)

**API access:** Kimi API Platform (platform.kimi.ai).

**Pricing: verify on site.** The per-model price table did not render on the official page when checked on 7 Dec 2026, so this guide publishes **no Kimi per-token price**. Check platform.kimi.ai/docs/pricing/chat in a browser before budgeting Kimi.

**Verified facts:**
- K3 series (`kimi-k3.1-pro`, `kimi-k3`): 1,048,576-token context window.
- K2 series: 262,144-token context window.
- Batch API for the K3 models is billed at 60% of the standard price.
- Context caching is automatic; cache writes are billed by TTL (5 min / 1 hour) on K3, cached input at the cache-hit price.
- File content extraction and file storage APIs are listed as temporarily free; extracted content passed to the model is billed as tokens.
- Access via third-party hosts (OpenRouter, Together, Fireworks): **verify on site** per provider.

**Best for marketing (based only on the verified facts above):**
- **Very long inputs:** a 1M-class context suits very long briefs, call transcripts, and competitor corpora in one pass.
- **Non-urgent bulk work:** the 60% batch rate helps — once you have verified the base price on site.

---

## 7. GLM (Zhipu AI / Z.ai)

**API access:** Z.ai direct API (international, USD, prices below). China platform (BigModel, CNY): **verify on site**. GLM models also appear on some third-party platforms.

| Model | Input / Cached input / Output per 1M |
|---|---|
| GLM-5.4 / GLM-5.3 / GLM-5.2 / GLM-5.1 | $1.40 / $0.26 / $4.40 |
| GLM-5 | $1.00 / $0.20 / $3.20 |
| GLM-4.7 / GLM-4.6 | $0.60 / $0.11 / $2.20 |
| GLM-4.5-Air | $0.20 / $0.03 / $1.10 |
| GLM-5.3-Flash | $0.15 / $0.03 / $0.50 |
| GLM-5.3-FlashX | $0.37 / $0.075 / $1.25 |
| GLM-4.7-Flash, GLM-4.5-Flash, GLM-4.6V-Flash (vision) | **Free / Free / Free** |

**Best for marketing:**
- **Free testing and low-stakes bulk work:** the Flash models above are listed as genuinely free on the official Z.ai pricing page — ideal for prototyping prompts and workflows before spending anything.
- **Quality work on a budget:** flagship GLM-5.4/5.3 output at $4.40/1M is well under the US frontier output prices in this guide.
- **Cheap bulk work (paid):** GLM-5.3-Flash at $0.15 / $0.50 sits in the same ultra-cheap band as DeepSeek Flash and Claude Haiku 5.5.

**Other verified facts:** Cached-input storage is listed as "Limited-time Free". Built-in Web Search tool: $0.01/use. GLM-Image: $0.015/image.

---

## 8. Llama (Meta)

**Access:** Open weights — self-host (Ollama / LM Studio / vLLM), or hosted APIs from third-party providers. Hosted per-token prices vary by provider: **verify on site** per provider (not checked in the research).

**Verified facts:**
- Latest open generation in Meta's official repo: **Llama 4** (released 5 Apr 2025) — Scout (17B-16E, 10M context) and Maverick (17B-128E, 1M context).
- Earlier generations still listed: Llama 3.3 70B (128K), Llama 3.2 1B/3B and Vision 11B/90B, Llama 3.1 8B/70B/405B (128K), Llama 3, Llama 2.
- Licence: **Llama Community License** — a custom licence with an Acceptable Use Policy, *not* Apache/MIT. Weights are licensed for researchers and commercial entities, but you must accept the licence before download (Meta's download form, or gated via Hugging Face `meta-llama`).
- Reality check: Llama 3.1 405B needs ~750 GB disk and multi-node inference per Meta's official docs — it is not a laptop model.
- Note: Meta's newer frontier line ("Muse") is separate from Llama — do not treat Llama 4 as Meta's current frontier model.

**Best for marketing:** the self-hosted route when data must stay on your machine, or as the base for local experiments (see §10). For hosted Llama, the buying decision is the *provider's* price and limits — verify on site.

---

## 9. Mistral

**API access:** Mistral's hosted API (La Plateforme / Mistral Studio), plus third-party hosted APIs and self-hosted weights where the licence allows. The same Mistral pricing page also hosts some third-party open models (e.g. DeepSeek and GLM listings) — a single-key route to those models. EU regional inference: +10%.

| Model | Input / Output per 1M |
|---|---|
| Mistral Large 4 | $0.70 / $2.10 |
| Mistral Small 4 | $0.15 / $0.60 |
| Ministral 3 — 14B / 8B / 3B | $0.20/$0.20 · $0.15/$0.15 · $0.10/$0.10 |
| Mistral 7B | $0.25 / $0.25 |
| Magistral Medium (reasoning) | $2.00 / $5.00 |
| Magistral Small (reasoning) | $0.50 / $1.50 |
| Mistral Moderation 2 | Free |

**Best for marketing:**
- **Mid-price quality work:** Mistral Large 4 at $0.70 / $2.10 undercuts every US flagship in this guide on both sides — worth testing for copy and summaries.
- **Cheap bulk work:** Small 4 ($0.15 / $0.60) matches the DeepSeek Flash price band.
- **Reasoning on a budget:** Magistral Small at $0.50 / $1.50 for jobs that need step-by-step thinking without flagship prices.

**Licence warning (verified caution):** Mistral releases models under *different* licences by model — some Apache 2.0, the flagship line under Mistral's own licences. Per-model licence for Large 4, Small 4 and Ministral 3: **verify on site** on each model card. Do not assume "all Mistral models are Apache 2.0".

---

## 10. Local / Open-Weight (Hermes etc.)

**Access:** Download weights (mainly from Hugging Face) and run them yourself. No per-token price. Two marketer-friendly runners, both verified in the research:

- **Ollama** — free, open-source (MIT-licensed runtime). One command, e.g. `ollama run llama3.1`. Local REST API on port 11434 plus an OpenAI-compatible endpoint. Ollama states in its official FAQ that it does not see your prompts when you run models locally. (Its separate cloud-hosted models require sign-in and are *not* local.)
- **LM Studio** — desktop app (macOS, Windows, Linux), GUI, no terminal needed. Runs GGUF models via llama.cpp (and MLX on Apple Silicon), local server on `localhost:1234`, and "can operate entirely offline" once models are downloaded (official docs). The app itself is proprietary; commercial-use terms and any price: **verify on site**.

**Hermes (Nous Research)** — the name to know in this section:
- Hermes models are **fine-tunes by Nous Research on third-party base models**, aligned for steerability, function calling / structured output, and multi-turn conversation — not base models trained from scratch by Nous.
- Hermes 4.3 36B: hybrid-reasoning, based on ByteDance Seed 36B; GGUF published by Nous. Hermes 4 14B: based on Qwen3-14B, model-card licence Apache-2.0; Hermes 4 also exists in 70B and 405B. Hermes 3: built on Llama 3.1 (e.g. Hermes-3-Llama-3.1-70B), with GGUF and FP8 variants.
- Hosted Hermes inference (Nous Portal and others): prices **verify on site**.
- Marketing fit: strong instruction-following for copy drafting and structured outputs when you want a local, steerable model.

**Hardware (Ollama's official guidance, plus labelled estimates):**
- Official: at least **8 GB RAM for 7B models, 16 GB for 13B, 32 GB for 33B**.
- Practical guidance (**estimate**): 7–8B models are comfortable at 16 GB RAM; 32–36B needs workstation-class memory; a 70B model (~40 GB download for Llama 3.1 70B) needs roughly 48 GB+ VRAM/RAM at 4-bit quantisation — not a typical laptop.

**Why go local:**
- Privacy that does not depend on any provider's policy — prompts and client data stay on your machine. This is the only setup in this guide where that is true by design.
- No per-token cost (hardware + electricity instead), no rate limits beyond your hardware, works offline, you pick the exact model version.

**Honest limits:**
- Quality gap: local models a marketer can realistically run (7B–36B class) are weaker than gpt-6.2-astra, Claude Fable 5.2 or Gemini 4 Carbon on long, complex reasoning and instruction-heavy multi-step work.
- Speed depends entirely on your GPU/RAM; CPU-only large models are slow. No built-in web search or grounding — you wire that yourself. You own updates, security and troubleshooting. Quantisation trades some quality for fit.
- "Open-weight" does not mean "no licence" — the Llama Community License and each model's own terms still apply.

---

## Comparison table — verified prices only

*Checked 7 Dec 2026, prices change, verify before you buy. USD per 1M tokens, input / output, Standard tier unless noted.*

| Family / model | Input | Output | Notes |
|---|---|---|---|
| OpenAI gpt-6.2-astra | $8.00 | $40.00 | Flagship |
| OpenAI gpt-6.2-sol | $2.00 | $10.00 | Workhorse; Batch/Flex 50% |
| Google Gemini 4 Carbon | $4.00 | $20.00 | 1M context; no free tier |
| Google Gemini 4 Hydrogen | $1.50 | $7.50 | 1M context; free tier available |
| Google Gemini 3.8 Flash | $0.75 | $3.75 | Until 31 Dec 2026, then $1.50 / $7.50 |
| Google Gemini 3.5 Flash-Lite | $0.30 | $2.50 | Free tier available |
| Anthropic Claude Fable 5.2 | $8.00 | $40.00 | Flagship |
| Anthropic Claude Sonnet 5.5 | $2.00 | $10.00 | Balanced pick |
| Anthropic Claude Haiku 5.5 (≤100K prompt) | $0.10 | $0.50 | $0.50 / $2.50 above 100K prompt |
| DeepSeek deepseek-flash (off-peak) | $0.15 | $0.60 | Cache-hit input $0.003; peak is 2x |
| DeepSeek deepseek-v4-pro (off-peak) | $0.66 | $1.98 | Cache-hit input $0.022; peak is 2x |
| Qwen qwen4-max (Intl) | $1.50 | $4.50 | Tiered billing by request size |
| Qwen qwen-plus (Intl, ≤256K, non-thinking) | $0.40 | $1.20 | Thinking output $4.00 |
| Kimi (all models) | verify on site | verify on site | Price table did not render when checked |
| GLM-5.4 / GLM-5.3 | $1.40 | $4.40 | Cached input $0.26 |
| GLM-5.3-Flash | $0.15 | $0.50 | GLM-4.7-Flash / 4.5-Flash are listed free |
| Mistral Large 4 | $0.70 | $2.10 | Cached input $0.07 |
| Mistral Small 4 | $0.15 | $0.60 | — |
| Llama (hosted) | verify on site | verify on site | Price depends on the hosting provider |
| Local (Hermes / Llama / Mistral weights via Ollama or LM Studio) | No per-token price | No per-token price | Hardware + electricity instead |

---

## Which model for which job — decision list

- **Everyday ad copy (Meta + Google variants):** gpt-6.2-sol or Claude Sonnet 5.5 ($2 / $10) — or Gemini 4 Hydrogen ($1.50 / $7.50) if you want it cheaper.
- **The one big, hard job** (positioning, full strategy doc, difficult rewrite): gpt-6.2-astra or Claude Fable 5.2 ($8 / $40) — deliberately, not by default.
- **Long-document analysis** (competitor dumps, brochures, review corpora): DeepSeek (1M context, cheapest), Gemini Carbon/Hydrogen (1M context), or Claude 4.6+ models (1M context at standard pricing). Kimi K3 also verifies a 1,048,576-token context — price: verify on site.
- **Research summaries:** DeepSeek v4-pro off-peak for value; add tool/search fees on top wherever you use them (OpenAI web search $10/1k calls; Gemini grounding $14/1k after 5,000 free/month; DeepSeek Search/Fetch $0.75/1k; GLM Web Search $0.01/use).
- **Cheap bulk work** (hundreds/thousands of variants, tagging, classification, extraction): DeepSeek Flash off-peak, Claude Haiku 5.5, GLM-5.3-Flash, or Mistral Small 4 — all verified in the $0.10–$0.15 input band. Use Batch tiers (typically 50% off) when the job is not urgent.
- **Free testing / prototyping:** Gemini free-tier models (Hydrogen, 3.8 Flash, Flash-Lite) — never with client-confidential data; GLM-4.7-Flash / GLM-4.5-Flash (listed free); Qwen's 1M-token free quota (Singapore region only, 90-day window).
- **Hindi / Hinglish copy:** No model in the research carries a verified Hindi/Hinglish quality claim — **verify on site** and, more usefully, run the same Hinglish brief through 2–3 budget models and judge the output yourself before scaling.
- **Client-confidential data, zero tolerance:** run it locally (§10), or use a paid API tier whose data policy you have verified on the provider's own page. Policies for OpenAI, Anthropic, DeepSeek, Alibaba, Moonshot, Z.ai and Mistral were **not** verified in the research — verify on site before relying on any of them. The one verified policy fact: Gemini free tier uses your content to improve Google's products; Gemini paid tier does not.
- **No budget, no problem:** start free (Gemini free tier, GLM Flash), prototype locally if your machine allows, and spend only when a workflow is already earning its keep.

---

*Prices checked 7 Dec 2026 from official provider pages, compiled in `docs/research.md`. Re-check before paying — lineups and prices were already changing on the day of checking (Gemini 3.8 Flash rises 1 Jan 2027; Gemini 4 Argon is deprecated 15 Dec 2026).*
