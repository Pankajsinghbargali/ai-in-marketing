# 🎯 AI Use Cases in Marketing — Kahan Kahan Kaam Aata Hai

Where does AI actually earn its keep in a marketer's day? This guide goes job by job: what the task is, which model tier fits it, which tool or route to take, which prompt file in [prompts/](../prompts/) to use, and the human check that stays mandatory no matter how good the output looks.

**Model tiers used below** (prices per 1M tokens, input / output, from [research.md](research.md), checked 7 Dec 2026):

- **Cheap** — high-volume, simple work: Claude Haiku 5.5 ($0.10 / $0.50, prompts up to 100K tokens), DeepSeek `deepseek-flash` off-peak ($0.15 / $0.60 cache-miss), GLM-5.3-Flash ($0.15 / $0.50), Gemini 3.5 Flash-Lite ($0.30 / $2.50), Mistral Small 4 ($0.15 / $0.60). GLM-4.7-Flash is listed as **free**.
- **Mid** — the everyday workhorses: OpenAI gpt-6.2-sol ($2.00 / $10.00), Claude Sonnet 5.5 ($2.00 / $10.00), Gemini 4 Hydrogen ($1.50 / $7.50), GLM-5.4 ($1.40 / $4.40), Mistral Large 4 ($0.70 / $2.10).
- **Frontier** — hardest reasoning and final-quality writing: OpenAI gpt-6.2-astra ($8.00 / $40.00), Claude Fable 5.2 ($8.00 / $40.00), Gemini 4 Carbon ($4.00 / $20.00).
- **Local** — Ollama / LM Studio with open-weight models (Llama, Hermes and others): no per-token cost, data never leaves your machine, quality below frontier APIs on hard reasoning.

Per-task cost estimates below use the token assumptions in [research.md](research.md) §7 — they are estimates, not quotes.

---

## 1. ✍️ Ad copy

**The job:** Turn one campaign brief into a set of testable variants — different hooks, proof structures and CTAs for Meta and Google Ads — instead of five rewordings of the same line.

**Best tier: Mid** (cheap for bulk variants). Copy needs audience feel and variety more than deep reasoning. A mid model like gpt-6.2-sol or Claude Sonnet 5.5 (both $2.00 / $10.00) produces strong variants; an estimated ad copy set (2,000 in / 1,500 out) costs about **$0.019** on either. For dozens of variants at once, drop to cheap — about **$0.001** a set on Haiku 5.5 or DeepSeek flash off-peak. Reserve frontier for a hero campaign where the final polish matters.

**Tool / route:** Chat interface for one-off copy; API or the n8n workflow [workflows/ai-ad-copy-pipeline.json](../workflows/ai-ad-copy-pipeline.json) when copy is a recurring pipeline.

**Prompt file:** [prompts/ad-copy.md](../prompts/ad-copy.md)

**Mandatory human check:** Every claim, price, discount and testimonial in the output — AI invents these. Check platform policy fit and truncation (hook in the first two lines) before anything is uploaded to Ads Manager.

## 2. 🔍 Audience research

**The job:** Turn scattered inputs — reviews, sales-call notes, comments, survey answers — into clear audience segments, pain points, objections and the exact words customers use.

**Best tier: Mid, with a long context window.** The work is pattern-spotting over a lot of text, not hard reasoning. Gemini 4 Hydrogen ($1.50 / $7.50) offers a 1M-token context window per Google's pricing page, which suits long review and transcript dumps. DeepSeek models also offer 1M context at far lower prices for the same job.

**Tool / route:** Chat interface with pasted source material, or API when the corpus is large. The model can only find patterns in material you actually give it — it cannot research your audience from thin air.

**Prompt file:** [prompts/research.md](../prompts/research.md)

**Mandatory human check:** Segments and pain points must trace back to real input material. If the model states an audience "fact" that is not in your inputs, it is a guess — label it as one or delete it. Validate against your own CRM and sales knowledge before building campaigns on it.

## 3. 🕵️ Competitor scans

**The job:** Read competitor landing pages, ads and offers you supply, and summarise positioning, angles, CTAs and gaps — then turn that into test ideas for your own campaigns.

**Best tier: Mid for summaries, cheap for bulk.** Summarising collected pages is structured extraction. An estimated competitor scan summary (20,000 in / 2,000 out) costs about **$0.060** on gpt-6.2-sol, **$0.045** on Gemini 4 Hydrogen, and about **$0.004** on DeepSeek flash off-peak — cheap enough to scan weekly. DeepSeek's 1M context suits long competitor corpora. Note Qwen's tiered pricing: long inputs cost more per token, so budget long dumps by request size.

**Tool / route:** The n8n workflow [workflows/competitor-scan-to-brief.json](../workflows/competitor-scan-to-brief.json) fetches a public page and drafts the brief; search-enabled routes (OpenAI web search tool, Gemini grounding, GLM's built-in web search — prices in [research.md](research.md)) help when you need the model to fetch fresh pages itself.

**Prompt file:** [prompts/research.md](../prompts/research.md) (Competitor Scan prompt — output split into VERIFIED FACT / INFERENCE / MISSING)

**Mandatory human check:** Verify every offer, price and claim against the live competitor page before acting. AI misreads pages, and a scan is only as honest as its fact/inference split — never present an inference as a fact.

## 4. 📝 SEO content

**The job:** The full chain — keyword to brief, brief to outline, outline to first draft, plus metadata, FAQs and refreshes of older pages.

**Best tier: Cheap-to-mid for briefs and outlines, mid for drafts.** Structure work is cheap; the draft itself benefits from a mid model's writing quality. Batch API calls (50% off Standard at OpenAI, Anthropic and Google, per research.md) suit non-urgent bulk content work. Frontier is rarely needed except for a flagship page.

**Tool / route:** Chat interface for single pieces; the n8n chain [workflows/seo-content-prompt-chain.json](../workflows/seo-content-prompt-chain.json) (brief → outline → draft, saved for human editing) for repeatable production.

**Prompt file:** [prompts/seo-content.md](../prompts/seo-content.md)

**Mandatory human check:** Every factual claim about the business, offer or location; every `[VERIFY]` marker resolved; no invented search volumes, rankings or statistics. A human editor passes the draft before publishing — always.

## 5. 📊 Reporting insights

**The job:** Turn an exported metrics table (spend, clicks, leads, CPL, ROAS) into a readable insight note — what happened, what it likely means, what to do next.

**Best tier: Mid.** This is careful reasoning over numbers, where a cheap model is more likely to misread a table or over-claim a cause. An estimated weekly report pass (10,000 in / 3,000 out) costs about **$0.050** on gpt-6.2-sol or Claude Sonnet 5.5 — trivial next to the ad spend it describes. Frontier only if the analysis is genuinely complex.

**Tool / route:** Chat interface with the pasted export for a one-off; the n8n workflow [workflows/ai-reporting-insights.json](../workflows/ai-reporting-insights.json) for a weekly digest drafted straight from a metrics sheet.

**Prompt file:** [prompts/reporting.md](../prompts/reporting.md)

**Mandatory human check:** Every number in the insight note against the source sheet or ad platform — the standing rule is that the analysis may only use numbers actually in the input. Causal claims stay labelled as hypotheses. Never auto-send an AI digest to a client.

## 6. 🎨 Creative briefs

**The job:** Convert research — audience findings, competitor scans, campaign goals — into a tight brief a designer, video editor or copywriter can execute without guessing: message, angle, format, proof needed, and what the creative must NOT claim.

**Best tier: Mid.** Brief-writing is synthesis, not frontier reasoning. A mid model fed with your verified research produces a usable brief; feed it guesses and it will brief the designer on fiction.

**Tool / route:** Chat interface, chaining from your research outputs. The competitor-scan workflow above ends in a brief for the same reason — research first, brief second.

**Prompt file:** No dedicated brief file yet — start from [prompts/research.md](../prompts/research.md) for the verified inputs, then brief from those outputs. (If you add a brief prompt, keep the same VERIFIED / INFERENCE / MISSING discipline.)

**Mandatory human check:** The brief's facts come only from checked research; the "must not claim" list is present and correct; brand and legal constraints are added by you, not assumed by the model.

## 7. 💬 Chatbots and lead replies

**The job:** First-response replies to enquiries — answering standard questions, qualifying the lead (need, budget, timeline, location), and handing over to a human at the right moment, on web chat or WhatsApp.

**Best tier: Cheap or local.** Replies must be fast, frequent and predictable — exactly what cheap models are built for. Haiku 5.5 is positioned by Anthropic for high-volume, latency-sensitive tasks like classification and routing ($0.10 / $0.50 up to 100K-token prompts); GLM-4.7-Flash is free for low-stakes volume. **Local** is the strong option when lead data is sensitive: with Ollama / LM Studio the conversation never leaves your machine. Frontier models are wasted here.

**Tool / route:** API wired into your chat or WhatsApp flow — the flow patterns themselves live in the sibling repos ([real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation) for property lead journeys, [social-media-automation](https://github.com/Pankajsinghbargali/social-media-automation) for click-to-WhatsApp funnels); this repo covers the model choice behind them.

**Prompt file:** No dedicated file yet in [prompts/](../prompts/) — draft the reply rules using the tone and no-invented-facts discipline of [prompts/ad-copy.md](../prompts/ad-copy.md), and keep a human approval step until the bot has earned trust on real conversations.

**Mandatory human check:** Review conversation logs regularly; the bot must never quote an invented price, availability or offer; a human takes over on complaints, negotiations and anything money-related. Test on sample conversations before any live lead touches it.

## 8. 🎯 Lead scoring

**The job:** Read lead data — source, responses, behaviour notes — and score or classify leads so the sales effort goes to the most likely buyers first.

**Best tier: Cheap.** Scoring is classification and extraction, the exact workload cheap models are priced for: Haiku 5.5 ($0.10 / $0.50), GLM-5.3-Flash ($0.15 / $0.50), DeepSeek flash off-peak ($0.15 / $0.60 cache-miss), Mistral Small 4 ($0.15 / $0.60). At these prices, scoring costs a fraction of a cent per lead on the task sizes in research.md §7. Run bulk scoring off-peak or on Batch (50% off where offered) when it is not urgent.

**Tool / route:** API called from your CRM or automation flow (see [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers) for the workflow patterns), with the score and its reasons written back to the lead record.

**Prompt file:** No dedicated file yet — apply the discipline of [prompts/reporting.md](../prompts/reporting.md): score only from data actually supplied, mark missing fields as MISSING instead of guessing them.

**Mandatory human check:** The scoring criteria are yours, defined in advance — the model applies them, it does not invent them. Audit a sample of scored leads weekly; a score is a sorting aid, never a reason to ignore a lead entirely.

## 9. 📱 WhatsApp campaign drafts

**The job:** Draft broadcast and campaign message variants — announcement, offer, reminder, re-engagement — in the short, personal format WhatsApp demands, ready for approval and sending through proper tools.

**Best tier: Cheap-to-mid.** Message drafts are short-form copy: cheap models produce plenty of variants for testing, mid models polish the final pick. Local models also work well here when the campaign is built from client list data that should not leave your machine.

**Tool / route:** Chat interface or API for drafting; the compliant sending flows, templates and lead journeys live in [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation) and [social-media-automation](https://github.com/Pankajsinghbargali/social-media-automation) — this repo does not duplicate them.

**Prompt file:** [prompts/ad-copy.md](../prompts/ad-copy.md) — same variant discipline, shortened for WhatsApp format.

**Mandatory human check:** Every draft approved by a human before sending; no invented offers, prices or deadlines; messages go only through approved templates and opt-in lists — bulk or spammy sending gets numbers restricted.

---

## ⚡ Quick routing table

| Use case | Tier | First-choice route | Prompt file | Non-negotiable human check |
|---|---|---|---|---|
| Ad copy | Mid (cheap for bulk) | gpt-6.2-sol / Sonnet 5.5; Haiku 5.5 for variants at scale | prompts/ad-copy.md | Claims, prices, testimonials, policy fit |
| Audience research | Mid, long context | Gemini 4 Hydrogen (1M context) or DeepSeek | prompts/research.md | Every "fact" traced to real input |
| Competitor scans | Mid / cheap | DeepSeek flash or gpt-6.2-sol; n8n scan workflow | prompts/research.md | Verify against the live page |
| SEO content | Cheap → mid | Batch API for bulk; mid for drafts | prompts/seo-content.md | Facts, `[VERIFY]` items, editor pass |
| Reporting insights | Mid | gpt-6.2-sol / Sonnet 5.5; n8n reporting workflow | prompts/reporting.md | Every number vs source data |
| Creative briefs | Mid | Chat, chained from checked research | prompts/research.md (inputs) | Facts sourced; "must not claim" list |
| Chatbots & lead replies | Cheap / local | Haiku 5.5, GLM-4.7-Flash (free), or local Ollama | prompts/ad-copy.md (tone rules) | Log review; no invented prices; human handover |
| Lead scoring | Cheap | Haiku 5.5 / GLM-5.3-Flash / DeepSeek flash via API | prompts/reporting.md (discipline) | Your criteria; weekly sample audit |
| WhatsApp campaign drafts | Cheap → mid | Chat or API; sending flows in sibling repos | prompts/ad-copy.md | Approval before send; opt-in lists only |

**One rule above all rows:** AI drafts, a human decides. The moment an output touches a client, a price or a public claim, it stops being the model's job and becomes yours.

*Prices and model facts: [research.md](research.md), checked 7 Dec 2026. Anything not listed there — verify on site.*
