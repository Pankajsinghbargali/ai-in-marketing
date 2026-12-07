# What AI Actually Costs a Marketer — Costing Guide

> For a solo marketer running real campaigns, not a lab benchmark. By Pankaj Singh — performance marketer since 2018 (Meta + Google Ads; luxury real estate, travel, B2B; India NCR).
> Every price used below comes from `docs/research.md`, checked **7 Dec 2026** against official provider pages. Every cost figure is an **ESTIMATE** built from the stated token assumptions — your real bill will differ. Prices checked 7 Dec 2026 from official pages, re-check before paying.

---

## 1. The method (from research.md §7)

You do not buy "AI". You buy tokens — roughly, pieces of words. Every API call bills:

```
Cost = (input tokens × input price + output tokens × output price) / 1,000,000
```

Prices are per 1M tokens, Standard tier. Unless a row says otherwise, the estimates in this guide assume: **no caching, no Batch discount, no thinking-token surcharge.** Reasoning/thinking models can bill extra output (thinking) tokens, so real bills can be higher. Tool fees (web search, grounding, file search) are extra wherever you use them.

### Token assumptions — ESTIMATES, state them whenever you reuse these numbers

| Task | Input tokens (est.) | Output tokens (est.) | What it represents |
|---|---|---|---|
| One ad copy set | 2,000 | 1,500 | A set of ad variants for one campaign: brief + brand notes in, variants out |
| One competitor scan summary | 20,000 | 2,000 | Collected competitor pages/ads in, one summary out |
| One weekly report insight pass | 10,000 | 3,000 | Account data summary in, insights and recommendations out |

These are planning numbers, not measurements. A sloppy prompt that pastes an entire landing page, a full transcript, or a month of raw account exports will blow past the input assumptions — that is exactly how AI bills surprise people (see §5, cost traps).

---

## 2. Per-task cost table — ESTIMATES

*USD, ESTIMATE, computed only from verified prices in research.md §1–§5, using the assumptions in §1 above.*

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

**Read the table correctly:** at single-task level, even a flagship model costs cents. Nobody goes broke on one ad copy set. The real cost drivers are **volume** (thousands of tasks), **long inputs** (competitor scans, transcripts), **thinking-token output**, and **tool fees** — not the headline per-task price.

**Worked example (so you can check the maths):** one ad copy set on gpt-6.2-sol = (2,000 × $2.00 + 1,500 × $10.00) / 1,000,000 = ($4,000 + $15,000) / 1,000,000 = **$0.019 (ESTIMATE)**. Notice output is most of the bill even though output tokens are fewer — output is priced 5x input here.

---

## 3. Monthly budget scenarios — solo marketer, ESTIMATES

Three usage levels, built from the same three tasks. Volumes are assumptions — swap in your own counts and re-run the formula in §1.

| Scenario | Ad copy sets / month | Competitor scans / month | Weekly report passes / month | Total input tokens | Total output tokens |
|---|---|---|---|---|---|
| **Light** — testing AI on a few campaigns | 20 | 4 | 4 | 160,000 | 50,000 |
| **Regular** — AI in the weekly workflow | 100 | 20 | 12 | 720,000 | 226,000 |
| **Heavy** — multiple clients / accounts, daily use | 500 | 100 | 40 | 3,400,000 | 1,070,000 |

### Estimated monthly cost by provider — ESTIMATES

*USD per month, ESTIMATE. Standard tier, no caching, no Batch discount, no tool fees, no thinking-token surcharge.*

| Provider / model | Light (est.) | Regular (est.) | Heavy (est.) |
|---|---|---|---|
| OpenAI gpt-6.2-astra | $3.28 | $14.80 | $70.00 |
| OpenAI gpt-6.2-sol | $0.82 | $3.70 | $17.50 |
| Google Gemini 4 Carbon | $1.64 | $7.40 | $35.00 |
| Google Gemini 4 Hydrogen | $0.61 | $2.77 | $13.12 |
| Google Gemini 3.8 Flash (price until 31 Dec 2026) | $0.31 | $1.39 | $6.56 |
| Google Gemini 3.5 Flash-Lite | $0.17 | $0.78 | $3.69 |
| Anthropic Claude Fable 5.2 | $3.28 | $14.80 | $70.00 |
| Anthropic Claude Sonnet 5.5 | $0.82 | $3.70 | $17.50 |
| Anthropic Claude Haiku 5.5 (≤100K prompt) | $0.04 | $0.18 | $0.88 |
| DeepSeek deepseek-flash (off-peak) | $0.05 | $0.24 | $1.15 |
| DeepSeek deepseek-v4-pro (off-peak) | $0.20 | $0.92 | $4.36 |
| Alibaba Qwen qwen4-max (Intl) | $0.47 | $2.10 | $9.91 |
| Alibaba Qwen qwen-plus (Intl, ≤256K, non-thinking) | $0.12 | $0.56 | $2.64 |
| Z.ai GLM-5.4 | $0.44 | $2.00 | $9.47 |
| Z.ai GLM-5.3-Flash | $0.05 | $0.22 | $1.04 |
| Mistral Large 4 | $0.22 | $0.98 | $4.63 |
| Mistral Small 4 | $0.05 | $0.24 | $1.15 |
| Google Gemini free-tier models / Z.ai GLM-4.7-Flash | $0.00 within limits | $0.00 within limits | Limits will bind — verify on site |
| Moonshot Kimi (all models) | verify on site | verify on site | verify on site |
| Local (Ollama / LM Studio) | $0.00 token cost* | $0.00 token cost* | $0.00 token cost* |

\* Plus hardware, electricity and your time — see §2 note.

**What the scenarios actually tell you:**

- **Light use is nearly free on any sensible model.** Even running everything on a flagship (Astra / Fable 5.2) is an estimated $3.28/month. If you are only testing, do not optimise price — optimise what you learn.
- **Regular use separates the field.** Flagship-everything is ~$14.80/month (ESTIMATE); a workhorse model (Sol / Sonnet 5.5) is ~$3.70; a budget model (DeepSeek Flash, GLM-5.3-Flash, Mistral Small 4) is under $0.25. All three are small money next to one hour of your time — pick on quality and workflow fit first.
- **Heavy use is where model choice becomes a real line item.** Flagship-everything reaches ~$70.00/month (ESTIMATE) before tool fees and thinking tokens; routing the same volume to a budget model brings it to ~$1–$5. The heavy-user skill is not finding a cheap model — it is **routing**: budget model by default, flagship only for the jobs that earn it.
- **A mixed route beats any single row.** Example, Regular scenario (ESTIMATE): run competitor scans and report passes on DeepSeek Flash off-peak, keep final ad copy on Claude Sonnet 5.5 / gpt-6.2-sol. You pay flagship prices only on the output the client actually reads.
- **Known price changes already on the calendar:** Gemini 3.8 Flash rises from $0.75 / $3.75 to $1.50 / $7.50 on 1 Jan 2027 — roughly double the Flash rows above. Budget for the new rate, not the promo rate.
- **Subscriptions are a separate decision.** Claude consumer plans were checked at Free $0, Pro $17/mo billed annually ($20 monthly), Max $100/mo and Ultra $200/mo (Max/Ultra include matching monthly API credits) — but API billing is otherwise separate from chat plans. OpenAI new-account credit, if any: **verify on site**. Do not double-count a chat subscription as API budget.

---

## 4. Cheapest-best pick per use case

"Cheapest-best" = the cheapest verified option that is genuinely suited to the job, not the cheapest row in the table.

| Use case | Pick | Why (verified facts only) | Estimated cost |
|---|---|---|---|
| Bulk ad variants, tagging, classification, extraction | DeepSeek deepseek-flash (off-peak) | $0.15 / $0.60 cache-miss; half price off-peak; 1M context | ~$0.001 per ad copy set (est.) |
| Same bulk work, inside Claude tooling | Claude Haiku 5.5 (≤100K prompt) | $0.10 / $0.50, positioned by Anthropic for high-volume classification/extraction/routing | ~$0.001 per ad copy set (est.) |
| Bulk work with zero spend | Z.ai GLM-4.7-Flash | Listed Free / Free / Free on the official Z.ai page | $0.00 |
| Free prototyping of a new workflow | Google Gemini free-tier models (Hydrogen / 3.8 Flash / Flash-Lite) | Free of charge within free-tier limits — **but free-tier content is used to improve Google's products; no client-confidential data** | $0.00 within limits |
| Free quota on a paid-grade model | Qwen (Singapore region) | 1M-token free quota on qwen4-max, qwen3.8-max, qwen3.7-plus — Singapore only, 90-day window | $0.00 within quota |
| Everyday quality copy and reports | gpt-6.2-sol or Claude Sonnet 5.5 | Both $2.00 / $10.00; Batch/Flex or Batch cuts that by 50% for non-urgent work | ~$0.019 per ad copy set (est.) |
| Long-document analysis on a budget | DeepSeek v4-pro (off-peak) or Gemini 4 Hydrogen | 1M context on both (verified); $0.66 / $1.98 and $1.50 / $7.50 respectively | Scan: ~$0.017 / ~$0.045 (est.) |
| Mid-price quality alternative | Mistral Large 4 | $0.70 / $2.10 — under every US flagship on both sides | ~$0.005 per ad copy set (est.) |
| Flagship quality, used sparingly | gpt-6.2-astra or Claude Fable 5.2 | $8.00 / $40.00 — reserve for the few jobs where output quality is the product | ~$0.076 per ad copy set (est.) |
| Very long briefs / transcripts | Kimi K3 series | Verified 1,048,576-token context; batch at 60% of standard | verify on site |
| Client-confidential data | Local models via Ollama / LM Studio | Data stays on your machine; no per-token cost | $0.00 token cost* |
| Non-urgent jobs, any provider | Batch / Flex tiers | Verified 50% of Standard on OpenAI (GPT-6 Sol), Gemini, Claude Batch, Qwen Batch; Kimi batch is 60% | Halves the relevant rows above (est.) |
| Off-peak scheduling | DeepSeek | Off-peak is half the peak rate; peak is 01:00–04:00 and 06:00–10:00 UTC Mon–Fri | Halves DeepSeek rows vs peak |

### Free tiers and free routes — summary (all verified in research.md)

- **Gemini free tier:** Hydrogen, 3.8 Flash and Flash-Lite free of charge within limits; AI Studio access. Exact RPM/TPM/RPD limits: **verify on site** (shown per project in AI Studio). Data trade-off above applies.
- **Z.ai:** GLM-4.7-Flash, GLM-4.5-Flash and GLM-4.6V-Flash (vision) listed free. Mistral Moderation 2 is also listed free (a moderation tool, not a copy model).
- **Qwen:** 1M-token free quota, Singapore region only, 90-day validity.
- **Kimi:** file content extraction and file storage APIs listed as temporarily free (the extracted content itself bills as tokens when passed to a model).
- **Local:** Ollama is free and open source (MIT runtime); LM Studio terms/price for commercial use: **verify on site**. Model weights still carry their own licences.
- **Not free (do not assume):** OpenAI main text models — Free tier listed as "Not supported" on the checked model pages, no free token allowance on the pricing page; any new-account credit: verify on site. Claude API — no free API tier listed on the official pricing docs; verify on site. DeepSeek — no free API tier stated on its pricing page; any granted balance: verify on site.

---

## 5. Cost traps

1. **Long inputs are the silent bill.** Output gets the attention, but a competitor scan already assumes 20,000 input tokens (ESTIMATE) — paste a full website, a 2-hour transcript, or raw account exports and you can multiply that several times over. Worse, some pricing structures punish length directly: GPT-6 Sol charges 2x input and 1.5x output once a prompt passes 272K input tokens; Claude Haiku 5.5 jumps from $0.10 / $0.50 to $0.50 / $2.50 above a 100K-token prompt; Qwen bills *all* tokens in a request at the tier that the request's total input size triggers. Trim, summarise in stages, and never paste what the model does not need.
2. **Using a frontier model for bulk jobs.** Astra/Fable at $8 / $40 for tagging 5,000 reviews is paying 50–80x the budget-model rate for work a $0.10–$0.15-input model does fine. Route by job, not by habit (see §4).
3. **No caching.** If you re-send the same brand guidelines, brief template, or product catalogue with every call, you pay full input price every time. Verified cache economics: Claude cache reads are 0.1x base input on most models; Gemini cached input is a fraction of standard (e.g. Carbon $0.20 vs $4.00); OpenAI cached input on the checked rows runs well below standard input; DeepSeek cache-hit input is $0.003–$0.006 on Flash vs $0.15–$0.30 cache-miss. Cache the fixed context, send only the new part fresh.
4. **Retries and loops.** A failed automation that retries a long prompt 20 times bills 20 times. Set retry limits, log usage per key, set spend/usage limits in the provider console where offered, and check the usage dashboard weekly (research.md §8).
5. **Thinking tokens you did not budget for.** Gemini bills every token including thinking tokens; Qwen thinking-mode output bills higher than non-thinking ($4.00 vs $1.20 on qwen-plus ≤256K). Turn thinking off for mechanical jobs; reserve it for jobs that need reasoning.
6. **Ignoring Batch, Flex and off-peak discounts.** Non-urgent work at full Standard price is a self-imposed 2x cost: Batch/Flex is 50% on OpenAI, Gemini, Claude and Qwen; DeepSeek off-peak is half of peak. Weekly reports and bulk scans almost never need real-time pricing.
7. **Tool fees on top of tokens.** OpenAI web search $10.00/1k calls (preview $25.00/1k), file search $2.50/1k calls plus storage; Gemini grounding $14/1k requests after 5,000 free/month; DeepSeek Search/Fetch $0.75/1k each; GLM Web Search $0.01/use. A research workflow making hundreds of searches can cost more in tools than in tokens.
8. **Speed and region multipliers.** OpenAI Fast mode is 2x Standard; Claude Fast mode doubles Fable/Opus; OpenAI regional processing and Mistral EU regional inference add +10%; Claude US-only inference is 1.1x. None of these are defaults you should pay by accident.
9. **Promo prices treated as permanent.** Gemini 3.8 Flash doubles on 1 Jan 2027. DeepSeek shows some services at limited-time 50% prices. Build budgets on the ongoing rate.
10. **Deprecated models.** Gemini 4 Argon stops being selectable on 15 Dec 2026 and its API requests auto-route to Carbon at Carbon rates — a workflow built on Argon silently changes price. Pin model versions deliberately and re-check them.
11. **Free-tier data trap (a cost that is not money).** Gemini's free tier uses your content to improve Google's products (verified). Saving $2 by pasting a client's unreleased campaign or lead data into a free tier is the most expensive "saving" in this guide. Same caution, unverified either way, for every other provider: data policies for OpenAI, Anthropic, DeepSeek, Alibaba, Moonshot, Z.ai and Mistral were not verified in the research — **verify on site** before trusting any of them with client data.
12. **Counting tokens with the wrong tokenizer.** Claude 4.7+ produces roughly 30% more tokens for the same text (official note). Estimates ported from another provider's token counts will under-budget Claude work.
13. **Local is not $0.** Local models remove the token bill, not the cost: hardware that can run a useful model, electricity, setup and troubleshooting time, and slower output are real. Cost them honestly against a budget API that runs a Regular month for under $5 (ESTIMATE).

---

## 6. A sane starting budget

If you want one decision instead of a spreadsheet:

1. **Prototype free:** Gemini free tier (no client data) or GLM-4.7-Flash, until the workflow works.
2. **Default engine:** one budget model (DeepSeek Flash off-peak, GLM-5.3-Flash, Mistral Small 4, or Claude Haiku 5.5) for bulk and first drafts.
3. **Quality engine:** one $2 / $10 workhorse (gpt-6.2-sol or Claude Sonnet 5.5) for final copy and client-facing reports.
4. **Flagship by exception only:** Astra / Fable 5.2 when the job itself is high-value.
5. **Turn on Batch/Flex and caching from day one**, schedule bulk work off-peak where the provider rewards it, and review the usage dashboard weekly.

On the Regular scenario, that mixed setup lands in the low single-digit dollars per month (ESTIMATE, from the tables above) — the constraint for a solo marketer is almost never the token bill. It is your time, your prompts, and whether the output is good enough to use.

---

*Prices checked 7 Dec 2026 from official pages, compiled in `docs/research.md`. Re-check before paying — prices and lineups were already changing on the day of checking (Gemini 3.8 Flash price rises 1 Jan 2027; Gemini 4 Argon deprecated 15 Dec 2026; DeepSeek peak/off-peak rates change the same job's cost by 2x). All per-task and monthly figures in this file are ESTIMATES based on the token assumptions in §1.*
