# n8n Workflows — ai-in-marketing

Original, import-ready n8n workflows by **Pankaj Singh** (performance marketing — Meta + Google Ads, real estate / travel / B2B, India).

> **Safety rule (applies to every workflow): Human reviews before anything publishes.**
> No workflow in this folder publishes an ad, a post, a page, or a client report automatically. AI output lands in a sheet, doc, or internal email/Slack message marked for human review. A person must check facts, numbers, prices and claims — then approve — before anything goes public.

All credentials in these files are **placeholders only** (`YOUR_OPENAI_API_KEY`, `YOUR_GOOGLE_ACCOUNT`, `YOUR_GMAIL_ACCOUNT`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_SLACK_WEBHOOK_PATH`, etc.). No real keys, tokens, passwords, sheet IDs, or webhook URLs are included.

---

## How to import into n8n (same for all 4)

1. Open your n8n instance → **Workflows** → **⋯ / Import from File** (or drag the `.json` file onto the canvas).
2. Open each node marked with a placeholder and replace it (see “What to replace before running” per workflow below).
3. Create/select your own credentials inside n8n — never paste a real API key into the JSON file.
4. Test with one manual run on sample data.
5. Only then activate the workflow / schedule.

Requires: n8n (self-hosted or Cloud), an OpenAI API account (or swap the HTTP Request LLM nodes for another provider), a Google account for Sheets/Gmail, and optionally Slack.

---

## 1. `ai-ad-copy-pipeline.json` — AI Ad Copy Pipeline (6 nodes)

**What it does:** A brief submitted to a Webhook (`POST /ad-copy-brief` with `product`, `audience`, `offer`, `platform`) is normalised, sent to an LLM via HTTP Request, and returned as 5 ad-copy variants (headline, primary text, description, CTA). Variants are parsed and saved to Google Sheets with status `PENDING_HUMAN_REVIEW`, then a Slack notification tells the reviewer to approve/edit them.

**Credentials / accounts needed (all placeholders):**
- `YOUR_OPENAI_API_KEY` — HTTP Header Auth credential for the OpenAI API
- `YOUR_GOOGLE_ACCOUNT` — Google Sheets OAuth2
- Slack incoming webhook — `YOUR_SLACK_WEBHOOK_PATH` (or swap the last node for Gmail with `YOUR_GMAIL_ACCOUNT`)

**What to replace before running:** OpenAI credential, Google Sheet ID (`YOUR_GOOGLE_SHEET_ID`) and sheet/tab name, Slack webhook URL, webhook path if you want a private one, and the model name in the LLM node if needed.

**Human review:** Copy is never sent to Meta/Google Ads by this workflow. Approve it in the sheet first.

## 2. `competitor-scan-to-brief.json` — Competitor Scan to Brief (6 nodes)

**What it does:** On a weekly Schedule Trigger, fetches one public competitor landing page via HTTP Request, strips it to plain text (Code node, capped at 8,000 chars), and an LLM summarises the offer, CTA, angles and 3 test ideas. The brief is saved to Google Sheets and an internal Gmail alert is sent.

**Credentials / accounts needed (all placeholders):**
- `YOUR_OPENAI_API_KEY`, `YOUR_GOOGLE_ACCOUNT` (Sheets), `YOUR_GMAIL_ACCOUNT` (Gmail)

**What to replace before running:** Competitor page URL (a public page you are entitled to view — respect the site's terms and robots.txt; do not use login-walled/paywalled pages), Sheet ID/tab, Gmail recipient, schedule time/timezone.

**Human review:** Verify the summary against the live page before acting — AI can misread offers and prices.

## 3. `ai-reporting-insights.json` — AI Reporting Insights (6 nodes)

**What it does:** Weekly (Monday) Schedule Trigger reads campaign metrics from a placeholder Google Sheet (spend, impressions, clicks, leads, CPL, ROAS), a Code node aggregates totals and blended CPL, and an LLM writes wins, concerns and next actions — using only the numbers supplied. The digest is formatted as `DRAFT_FOR_HUMAN_REVIEW` and emailed internally via Gmail.

**Credentials / accounts needed (all placeholders):**
- `YOUR_GOOGLE_ACCOUNT` (Sheets), `YOUR_OPENAI_API_KEY`, `YOUR_GMAIL_ACCOUNT` (Gmail)

**What to replace before running:** Metrics Sheet ID (`YOUR_METRICS_SHEET_ID`) and column names to match your sheet, Gmail recipient (keep it internal by default), schedule/timezone, model name if needed.

**Human review:** Check every number in the digest against the source sheet / ad platform before forwarding to any client or stakeholder. Do not auto-send AI insights to clients.

## 4. `seo-content-prompt-chain.json` — SEO Content Prompt Chain (7 nodes)

**What it does:** Keyword input via Webhook (`keyword`, `audience`, `search_intent`) runs through a chain of 3 LLM steps — **(1) content brief → (2) outline → (3) first draft**. The draft (with uncertain facts marked `[VERIFY]`) is saved to Google Sheets for human editing, and a Slack notification alerts the editor.

**Credentials / accounts needed (all placeholders):**
- `YOUR_OPENAI_API_KEY` (used in all 3 LLM steps), `YOUR_GOOGLE_ACCOUNT` (Sheets), Slack webhook `YOUR_SLACK_WEBHOOK_PATH`

**What to replace before running:** OpenAI credential, Sheet ID/tab (or swap the save node for a Google Docs node), Slack webhook, webhook path, model name if needed. Note: each LLM step receives the previous step's raw response as JSON — map `choices[0].message.content` in the expressions if your provider returns a different shape.

**Human review:** A human must edit the draft, resolve every `[VERIFY]` item, and approve it before publishing. Nothing is auto-published.

---

## Notes

- Built in standard n8n export format (`name`, `nodes`, `connections`, `settings`) — import, don't copy-paste node code.
- Workflows are exported inactive (`active: false`) on purpose.
- Swap the OpenAI HTTP Request nodes for any other LLM provider by changing the URL, auth credential, and request/response mapping — keep the human-review steps.
