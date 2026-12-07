# 🤖 AI in Marketing

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) ![Prompts](https://img.shields.io/badge/Prompts-27-purple)

**Every way AI actually helps a marketer — the models, the APIs, the real costs, local AI you control yourself, ready prompts, and reusable skills. One repo, no hype.**

AI will not run your marketing for you. But used well, it drafts your ad copy in minutes, reads a competitor's landing page before your coffee cools, turns a messy metrics sheet into a clear insight note, and answers a lead at 11 pm while you sleep. This repo is the practical map: which model for which job, what it really costs, how to call it through an API, how to run models on your own machine when client data cannot leave the building — and where a human must always stay in the loop.

Built by **Pankaj Singh** — Performance & Growth Marketer since 2018 (Meta & Google Ads, luxury real estate, travel & B2B), Founder, Bargali AI.

> **Fact rule for this whole repo:** every price and model claim comes from [docs/research.md](docs/research.md), checked against official provider pages on 7 Dec 2026. Anything that could not be verified there is written as **"verify on site"** — never guessed, never filled in from memory.

## 👥 Who this is for

- Performance marketers running Meta and Google Ads who want AI speed without AI nonsense
- Solo marketers and small teams in India who need frontier quality on a sensible budget
- Real estate, travel and B2B marketers handling leads, copy and reports every single day
- Anyone confused by model names, token pricing and "which AI should I even use?"

## 📦 What's inside

| Path | What you get |
|---|---|
| [docs/models.md](docs/models.md) | The model map: OpenAI, Gemini, Claude, DeepSeek, Qwen, Kimi, GLM, Mistral, Llama and open-weight models — who is good at what, and at what price |
| [docs/costing.md](docs/costing.md) | What marketing tasks actually cost per run — an ad copy set, a competitor scan, a weekly report pass — worked out from verified per-token prices |
| [docs/api-usage.md](docs/api-usage.md) | Using models through APIs safely: keys, spend limits, rate limits, batch discounts and data-privacy rules |
| [docs/local-ai-hermes.md](docs/local-ai-hermes.md) | Running AI on your own machine with Ollama and LM Studio, including Nous Hermes models — full privacy, no per-token bill |
| [docs/use-cases.md](docs/use-cases.md) | Where AI earns its keep in marketing, job by job: ad copy, research, SEO, reporting, chatbots, lead scoring and more |
| [docs/research.md](docs/research.md) | The verified fact base behind this repo — every price checked on official provider pages, 7 Dec 2026, with an honest "could not verify" list |
| [prompts/](prompts/) | Copy-paste prompt files: [ad copy](prompts/ad-copy.md), [research](prompts/research.md), [SEO content](prompts/seo-content.md), [reporting](prompts/reporting.md), [creative briefs](prompts/creative-briefs.md) |
| [tools/TOOLS.md](tools/TOOLS.md) | The AI tools guide: chat apps, API platforms, routers, local runners and automation connectors — with USE / TRY / SKIP verdicts |
| [workflows/](workflows/) | Import-ready n8n workflows: AI ad copy pipeline, competitor scan to brief, reporting insights, SEO content prompt chain — all with human review built in |
| [skills/](skills/) | Muse skills that run this system: ai-in-marketing, ai-models, local-ai-hermes, prompt-engineering-marketers |

## 🚀 How to start (free first)

1. **Start in a free chat tier.** Google AI Studio's free tier covers Gemini 4 Hydrogen, Gemini 3.8 Flash and Gemini 3.5 Flash-Lite free of charge within free-tier limits (see [docs/research.md](docs/research.md)) — but read the privacy warning below before pasting anything client-related.
2. **Try a genuinely free API model.** Z.ai's GLM-4.7-Flash is listed as free on the official pricing page checked for this repo — good for testing and low-stakes bulk work.
3. **Run a model locally.** Install Ollama (free, open source) or LM Studio, download a 7–8B model (~4–5 GB), and you have private AI with no per-token cost. Ollama's own guidance: at least 8 GB RAM for 7B models, 16 GB for 13B models.
4. **Copy one prompt.** Take [prompts/ad-copy.md](prompts/ad-copy.md), feed it one real campaign brief, and review the output like a strict editor.
5. **Only then spend.** When a paid API makes sense, start with a cheap or mid tier — per-task costs at marketing volumes are often just cents (see [docs/costing.md](docs/costing.md)) — and set a spend limit on the key before you scale.

## ⚠️ Honest limits

- **AI hallucinates.** It invents prices, offers, statistics and testimonials with total confidence. Every number, claim and promise in AI output gets checked by a human before it goes anywhere public. The prompts and workflows in this repo are built around that rule.
- **Prices and models change fast.** On the very day this repo's facts were checked, one model was already scheduled for deprecation and another's price was set to rise within weeks. Re-check [docs/research.md](docs/research.md) sources before quoting any price.
- **Client data privacy is real.** Google's own pricing page states that Gemini **free-tier** content is used to improve Google's products; the paid tier is not. Never paste client-confidential data, customer lists or API keys into a free-tier tool. When data cannot leave your machine at all, local models are the only setup where privacy does not depend on a provider's policy.
- **Local is not magic.** Models you can realistically run on a normal laptop (7B–36B class) are weaker than the big frontier APIs on long, complex reasoning. Local wins on privacy and cost control, not on raw quality.
- **A human checks every output.** Nothing in this repo auto-publishes an ad, a post, a page or a client report. AI drafts; you decide.

## 🔗 Related Repositories

These repos are one family — **one system for running marketing with AI**:

- 🎯 [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers) — original marketing skills for AI agents, plus a verified tools guide
- 🏠 [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation) — WhatsApp flows, call flows, listing verification and n8n workflows for real estate
- 📱 [social-media-automation](https://github.com/Pankajsinghbargali/social-media-automation) — per-platform social media playbooks, tools and workflows
- ⚡ [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers) — the automation knowledge hub: triggers, webhooks, APIs and import-ready workflows
- 🧭 [marketing-ecosystem](https://github.com/Pankajsinghbargali/marketing-ecosystem) — the hub that routes every marketing task to the right repo, skill and tool

This repo is the AI brain of the family — models, costs and prompts. The others hold the skills, the automations and the vertical playbooks.

<p align="center">
  <img src="https://media.giphy.com/media/1xVhhfrZNVv2AEaYF6/200w.gif" width="220" alt="Celebration — huge shoutout to my brothers"/>
</p>

> 🙌 Huge Shoutout to My Brothers — [Bharat Singh](https://github.com/imbharat420) & [Techh Jork](https://github.com/techhjork) — the tech brains behind the scenes who patiently explain every tech bit to me and helped make all of this happen. Go follow them! ⭐

---

## ⭐ Make it yours

- ⭐ **Star this repo** if it helped you pick the right model or save money on the wrong one
- 🔔 **Follow [@Pankajsinghbargali](https://github.com/Pankajsinghbargali)** for new prompts, models and cost updates
- 🤖 **[Bargali AI](https://bargali.ai.studio)** — my performance marketing & growth studio
- 📸 **Instagram [@pankajsinghbargali](https://instagram.com/pankajsinghbargali)**

## 📄 License

MIT — see [LICENSE](LICENSE). Use the prompts, learn from the guides, build your own system.

---

*Built by Pankaj Singh — Performance & Growth Marketer since 2018 | Founder, Bargali AI*
