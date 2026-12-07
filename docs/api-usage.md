# API Usage for Marketers — AI Without Opening Chat Every Time

> Part of **ai-in-marketing** by Pankaj Singh — performance marketer since 2018, Meta + Google Ads, real estate / travel / B2B, India NCR.
>
> Facts in this guide were verified on **7 Dec 2026** against official provider pages (see `research.md` in this repo). Prices and limits change often. Where a fact could not be verified, this guide says **verify on site** — check the provider's own page before you rely on it.

You do not need to be a developer to use AI through an API. You need three things: an **API key**, a **tool that can send a request** (a terminal, a small script, or n8n), and **discipline with cost and client data**. This guide covers all three in plain steps.

---

## 1. What an API is, in one paragraph

A chat app is a human typing into a box. An API is the same model, but a *program* sends the prompt and gets the answer back as data. That is why APIs matter for marketing work: you can summarise 500 reviews, classify 2,000 leads, or generate 100 ad variants in one run — work that would take days by hand in a chat window.

Every API call is billed by **tokens** — roughly, pieces of words. You pay for input tokens (your prompt + the data you send) and output tokens (the answer). Formula used across this repo:

```
cost = (input tokens × input price + output tokens × output price) / 1,000,000
```

At normal marketing volumes this is cheap. One ad copy set (estimated at 2,000 input / 1,500 output tokens) costs about **$0.019 on OpenAI gpt-6.2-sol ($2 / $10 per 1M)** and about **$0.001 on Claude Haiku 5.5 (≤100K prompt, $0.10 / $0.50 per 1M)** — estimates computed from prices verified 7 Dec 2026. The real cost drivers are volume, long inputs, thinking-token output, and tool fees — not the headline price of one task.

---

## 2. What an API key is

An API key is a long secret string that identifies *your account* to the provider. Whoever holds the key can spend your money. Treat it exactly like a bank password:

- It is created inside the provider's developer console, not inside the chat app.
- It is shown in full usually only once at creation — save it straight into a safe place (see §3).
- One key per project or client environment. Never one shared key across clients.
- If a key leaks, **revoke and rotate it** — deleting it from a file is not enough, because copies may already exist.

### Where to get a key, per provider

| Provider | Where you start | Notes from verified research (7 Dec 2026) |
|---|---|---|
| OpenAI | OpenAI developer platform — pricing/docs at developers.openai.com | Free tier is listed as "Not supported" for the main GPT-6 Sol models; any new-account credit amount: **verify on site** |
| Google Gemini | Google AI Studio / Gemini API — ai.google.dev | A free tier exists for some models (Gemini 4 Hydrogen, Gemini 3.8 Flash, Gemini 3.5 Flash-Lite are free of charge within free-tier limits). Top models (Gemini 4 Carbon, Neon) are **not** on the free tier. Exact free-tier RPM / TPM / RPD numbers: **verify on site** — they are shown per project in AI Studio |
| Anthropic Claude | Claude Platform — platform.claude.com | No free API tier was listed on the official pricing docs as checked; any trial credit: **verify on site**. API billing is separate from Claude chat plans |
| DeepSeek | DeepSeek API — base URL api.deepseek.com (OpenAI format); api.deepseek.com/anthropic (Anthropic format) | Billing is from a topped-up balance (granted balance, if any, is used first). No free API tier is stated on the pricing page — **verify on site** |
| OpenRouter (multi-model route) | OpenRouter — **verify on site** | OpenRouter is a single-key route to many models from different providers. It was **not** verified in this repo's research pass — its model list, prices, and terms are all **verify on site** before you publish or rely on any figure |

Why use a multi-model route like OpenRouter at all? One key and one billing account instead of five. The trade-off: you add a middleman, so its prices, data policy, and availability are separate from the model provider's — check all three on its site before sending client work through it.

Other verified routes worth knowing: Alibaba Qwen via Alibaba Cloud Model Studio (DashScope, OpenAI-compatible API), GLM via Z.ai, and Mistral via La Plateforme — Mistral's own pricing page also lists some third-party open models (DeepSeek, GLM), which makes it another single-key route for those models. Per-provider details: **verify on site** in each console.

---

## 3. Key discipline — the non-negotiable rules

These rules come from the verified fact base for this repo and apply to every provider:

1. **Never put a key in a file that gets shared** — not in code, not in a Git repo, not in a spreadsheet, not in a Google Doc.
2. **Never paste a key into a chat** — not WhatsApp, not email, not a chat with an AI assistant. If you already did, rotate it.
3. **Store keys in environment variables or a secrets manager / secret vault.** Your script or tool reads the key from there at run time; the key itself never sits inside the script.
4. **One key per project / environment.** If one client project leaks, only that key dies.
5. **Set a spend or usage limit per key or project** where the provider console offers one.
6. **Check the usage dashboard weekly** (see §6).
7. **Rotate keys when team members change**, and revoke keys you no longer use.
8. A key committed to a **public repo must be revoked and rotated immediately**, not just deleted from the file — the old value stays in the repo's history.

In every example below, the key appears only as a placeholder:

```
YOUR_API_KEY
```

Replace it locally, in your own environment — never in a copy you share.

---

## 4. Your first API call — three ways

The task in all three examples is the same marketer task: *write three short ad headline variants for a 3BHK project in Gurugram.* Same task, three routes. Pick the route that matches your comfort level.

### Route A — curl (terminal, no code)

`curl` is a built-in command that sends one web request. This example uses the OpenAI-format pattern; DeepSeek (`api.deepseek.com`) and other OpenAI-compatible providers follow the same shape — swap the base URL, model name, and key.

Step by step:

1. Get your key from the provider console (§2) and store it as an environment variable. On Mac/Linux:

   ```bash
   export OPENAI_API_KEY="YOUR_API_KEY"
   ```

   On Windows, **verify on site** for the current command for your terminal, or set it through your system's environment-variable settings.

2. Paste this command into the terminal:

   ```bash
   curl https://api.openai.com/v1/chat/completions \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer $OPENAI_API_KEY" \
     -d '{
       "model": "gpt-6.2-sol",
       "messages": [
         {"role": "user", "content": "Write 3 short ad headline variants, under 40 characters each, for a 3BHK residential project in Gurugram. Audience: working professionals. No hype words."}
       ]
     }'
   ```

   > The endpoint path and request format above follow the common OpenAI-compatible pattern. If a call fails, check the provider's current API docs — **verify on site** — because endpoints and model names change.

3. Read the reply. The answer text comes back inside a JSON block, in the message content field. The reply also carries a `usage` section with input and output token counts — note those numbers; they are what you are billed on.

4. Change only the `content` text to run your next task. Keep the key line untouched.

### Route B — Python (a small reusable script)

Use Python when you want to run the same task over a list — for example, one headline set per project, read from a spreadsheet.

1. Install Python, then install the provider's library. For OpenAI-format providers:

   ```bash
   pip install openai
   ```

   Library name and install steps for other providers: **verify on site** in that provider's docs.

2. Save this as `headlines.py`:

   ```python
   import os
   from openai import OpenAI

   # The key is read from the environment — it is NOT written in this file.
   client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

   response = client.chat.completions.create(
       model="gpt-6.2-sol",
       messages=[
           {
               "role": "user",
               "content": (
                   "Write 3 short ad headline variants, under 40 characters "
                   "each, for a 3BHK residential project in Gurugram. "
                   "Audience: working professionals. No hype words."
               ),
           }
       ],
   )

   print(response.choices[0].message.content)
   print("Tokens used:", response.usage)  # log this — see §7 on cost control
   ```

3. Set the environment variable (same as Route A, step 1), then run:

   ```bash
   python headlines.py
   ```

4. To reuse it: change the prompt text, or loop the call over rows from your sheet. Keep one rule — log the token usage of every run (§7).

For a different OpenAI-compatible provider (for example DeepSeek at `api.deepseek.com`), the usual change is the base URL and the model name — the exact client setting is in that provider's docs: **verify on site**.

### Route C — the same task inside n8n (no code)

n8n is a visual automation tool. The pattern below works for any provider that accepts an HTTP request.

1. Create a new workflow. Add a **Manual Trigger** node (or a Schedule Trigger if this should run weekly).
2. Add an **HTTP Request** node and connect it to the trigger. Set:
   - **Method:** `POST`
   - **URL:** the provider's chat/completions endpoint (for OpenAI-format providers, the pattern in Route A — confirm the exact URL in the provider's docs, **verify on site**)
   - **Authentication / Headers:** an `Authorization` header with value `Bearer YOUR_API_KEY` — in n8n, store this in n8n's **Credentials** store, not typed into a node you later export or share
   - **Body (JSON):** the same JSON body as Route A — model name plus your prompt in the messages field
3. Run the workflow once with **Execute Node** and check the output panel: you should see the same JSON reply as the curl route, with the headline text inside the message content.
4. Add a final node to send the result where you need it — for example a Google Sheets node to append the variants to your campaign sheet, or an email node to send them to yourself.
5. If the workflow will run on a schedule, add a usage-logging step (§7) before you switch it on and forget it.

> Many providers also offer a ready-made n8n node or a community node. Whether one exists and is current for your provider: **verify on site** (n8n's node library). The HTTP Request pattern above works regardless.

---

## 5. Rate limits and errors — what the failures actually mean

### What a rate limit is

Providers cap how much you can call in a period — by requests per minute (RPM), tokens per minute (TPM), requests per day (RPD), or, in DeepSeek's case, by **concurrent requests** (how many calls are running at the same moment). Verified figures from the research:

| Provider | Verified limit facts (7 Dec 2026) |
|---|---|
| OpenAI (GPT-6 Sol model page) | Free tier "Not supported" for that model. Paid tiers listed: Build 5,000 RPM / 1,000,000 TPM; Launch 10,000 RPM / 4,000,000 TPM; Grow 15,000 RPM / 40,000,000 TPM. Tier qualification rules: **verify on site** |
| DeepSeek | Concurrency-based, not RPM: 2,500 concurrent requests for `deepseek-flash`, 500 for `deepseek-v4-pro` |
| Google Gemini | Limits depend on usage tier and are shown per project in Google AI Studio — no fixed public numeric table on the pricing page. **Verify on site** |
| Anthropic Claude | Usage tiers and spend limits exist in the Claude Console; exact thresholds: **verify on site** |
| Kimi, Qwen (Alibaba), GLM (Z.ai), Mistral | Tier thresholds: **verify on site** in each console/docs |

### The errors you will actually see

- **429 — Too Many Requests.** You have hit a rate limit (RPM, TPM, or concurrency). The call did not run and normally is not billed as a completed call — confirm billing behaviour **on site** for your provider. The fix is not a different prompt; it is *slowing down* (see backoff below).
- **Quota / billing errors.** Your balance, granted credit, or project spend limit is exhausted — common on top-up-balance providers like DeepSeek, where billing comes from your topped-up balance. The fix is in the console: top up, or raise the limit you set in §3.
- **Authentication errors (401-style).** Wrong, expired, or revoked key, or the key was not picked up from the environment. Re-check §3 before you debug anything else.
- **Model errors.** The model name is wrong, deprecated, or not available on your tier. Example from the research: Gemini 4 Argon is deprecated — from 15 Dec 2026 API requests to it automatically route to Gemini 4 Carbon at Carbon rates. A silent model swap like that also changes your cost, which is one more reason to log usage (§7).

Exact error codes and messages differ per provider — **verify on site** in the provider's error docs when a specific code matters.

### Backoff — the polite retry rule

When you get a 429, wait, then retry — and make each wait longer than the last (for example 1 second, then 2, then 4, then 8). This is called **exponential backoff**. Practical rules:

- Retry a 429 a few times with growing waits; do not loop forever.
- Never retry in a tight loop — you make the limit worse and can get throttled harder.
- For bulk jobs (thousands of rows), spread the calls out or use a Batch route instead of fighting the real-time limit.

### Batch and off-peak discounts — verified

When the work is not urgent, do not pay real-time prices:

| Route | Verified discount (7 Dec 2026) |
|---|---|
| OpenAI Batch and Flex | 50% of Standard (per the GPT-6 Sol model page) |
| Google Gemini Batch and Flex | 50% of Standard on the models shown |
| Anthropic Claude Batch API | 50% discount on input and output |
| Alibaba Qwen Batch (where supported) | 50% of the real-time price. Note: batch and cache discounts cannot combine |
| Moonshot Kimi Batch (`kimi-k3.1-pro`, `kimi-k3`) | Billed at 60% of the standard price |
| DeepSeek off-peak | Off-peak is **half the peak rate**. Peak hours: 01:00–04:00 and 06:00–10:00 UTC, Mon–Fri, excluding Chinese public holidays; all other hours, including weekends, are off-peak |

Marketer translation: schedule the 2,000-lead classification, the review summaries, and the bulk ad-variant generation as batch or off-peak jobs. Save real-time calls for work someone is waiting on.

### Reading the usage dashboard

Every provider console has a usage/billing view. Weekly, check four things:

1. **Spend vs your limit** — are you anywhere near the cap you set?
2. **Which key / project spent it** — this is why §3 says one key per project.
3. **Which model spent it** — a workflow quietly running on a flagship model is the most common bill surprise.
4. **Token split (input vs output)** — long inputs (competitor dumps, transcripts) and thinking-token output are the real cost drivers in this repo's research.

Exact dashboard locations and names change — **verify on site** in your provider's console.

---

## 6. Data privacy — read this before any client data goes into a prompt

This is the section that protects your client relationships.

### What is verified

- **Google Gemini (verified on the official pricing page, 7 Dec 2026):** on the **Free tier, your content is used to improve Google's products — Yes**. On the **Paid tier — No**. Plain rule: **never put client-confidential data on the Gemini free tier.**
- **OpenAI API:** the data-use / training policy wording was **not** verified in this repo's research pass — **verify on site** on OpenAI's official enterprise privacy / API data pages before you rely on any claim.
- **Anthropic, DeepSeek, Alibaba, Moonshot (Kimi), Z.ai (GLM), Mistral:** data-training policy wording was **not** verified in this pass — **verify on site** on each provider's official privacy/terms page. Do not repeat a "they don't train on API data" claim for any of these until you have read that provider's own current page.

### The general pattern — and its limit

Across the industry, free tiers commonly trade data for access, and paid API tiers commonly do not train on inputs. Treat that as a *reason to check*, never as a guarantee: every statement you rely on must come from that provider's own current policy page.

### The client-data rule for this repo

1. **No client PII into a prompt without a policy check.** Names, phone numbers, email addresses, lead-sheet details, and CRM exports stay out until you have checked (a) the provider's current data policy and (b) your own agreement with the client.
2. **Anonymise first where you can.** A model classifying lead quality does not need the lead's name or phone number — strip identifiers before the call, re-join them locally after.
3. **Never paste a client's API key or customer data into a free-tier tool** whose terms allow training on inputs.
4. When in doubt, run it locally instead — see `local-ai-hermes.md`. Local models are the one setup where privacy does not depend on a provider's policy at all.

---

## 7. Cost control — five habits that keep the bill boring

1. **Set a token budget per job before you run it.** Decide the maximum tokens (and therefore the maximum cost, using the formula in §1) a workflow may spend, and stop the run when it crosses the budget.
2. **Log usage on every run.** The API reply includes token counts — save them with the date, model, and job name (in n8n, one extra node writing to a sheet is enough). No log = no idea where the money went.
3. **Cheap model first.** Start every new task on a cheap, fast model and move up only if the output is not good enough. Verified cheap starting points (7 Dec 2026): Claude Haiku 5.5 at $0.10 / $0.50 per 1M (≤100K prompt), Gemini 3.5 Flash-Lite at $0.30 / $2.50, DeepSeek `deepseek-flash` off-peak at $0.15 cache-miss input / $0.60 output, GLM-5.3-Flash at $0.15 / $0.50 — and GLM-4.7-Flash is listed as free. Reserve flagship models (gpt-6.2-astra $8 / $40, Claude Fable 5.2 $8 / $40, Gemini 4 Carbon $4 / $20) for work where quality is the point.
4. **Cache repeat inputs.** If the same long instruction block, brand guide, or project brief goes into every call, prompt caching cuts its repeated cost: verified cache-read pricing includes OpenAI cached input (for example $0.10 per 1M on gpt-6.2-sol on the pricing page), Gemini cached input (for example $0.075 per 1M on Gemini 4 Hydrogen), and Claude cache reads at 0.1x base input on most models (cache writes cost extra — 1.25x for a 5-minute cache, 2x for 1-hour, on Claude). DeepSeek bills cache hits far below cache misses (for example `deepseek-flash` off-peak: $0.003 cache hit vs $0.15 cache miss per 1M). Exact caching setup per provider: **verify on site**.
5. **Batch and off-peak by default** for anything not urgent (§5) — a flat 50% saving on most providers is the single biggest lever a marketer has.

And the dashboard habit from §5 ties it together: limits set per key, usage checked weekly, surprises caught in days — not in the month-end bill.

---

## Quick-start checklist

- [ ] Pick one provider and create one key for one project (§2)
- [ ] Store the key in an environment variable or vault — never in a file or chat (§3)
- [ ] Set a spend limit in the console (§3)
- [ ] Run the curl or n8n example with the headline task (§4)
- [ ] Log the token usage from the reply (§7)
- [ ] Read the provider's data policy before any client data goes in (§6)
- [ ] Move bulk jobs to Batch / off-peak (§5)

*Prices and limits verified 7 Dec 2026 from official provider pages — see `research.md`. Re-check before relying on any number; where this guide says **verify on site**, the fact was not confirmed in the research pass.*
