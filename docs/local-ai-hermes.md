# Local AI and Hermes — Models That Run on Your Own Machine

> Part of **ai-in-marketing** by Pankaj Singh — performance marketer since 2018, Meta + Google Ads, real estate / travel / B2B, India NCR.
>
> Facts in this guide were verified on **7 Dec 2026** against official sources (see `research.md` in this repo). Hardware figures beyond Ollama's own published guidance are labelled as estimates. Where a fact could not be verified, this guide says **verify on site**.

Cloud APIs (see `api-usage.md`) are powerful and cheap per task. But every cloud call sends your text to someone else's server, bills per token, and stops when the internet or your balance does. A **local model** runs on your own laptop or desktop: nothing leaves the machine. This guide covers when that trade is worth it, the two tools that make it practical — **Ollama** and **LM Studio** — and the **Nous Hermes** model family, a popular open-weight choice for marketing-style work.

---

## 1. Why run local — and the honest limits

### The four real benefits (verified in the research)

1. **Privacy that does not depend on a policy.** Prompts and data stay on your machine — no API provider receives them. This is the only setup in this repo where privacy does not depend on a provider's policy. Ollama states in its official FAQ that it does not see your prompts when you run models locally.
2. **No per-token cost.** Cost is hardware + electricity. Run a classification job 10,000 times and the token bill is still ₹0 — but do not call local "free": the machine, the power, and your time are real costs.
3. **Offline.** Once the model file is downloaded, it works without internet. LM Studio's official docs state it "can operate entirely offline" once models are downloaded.
4. **Full control.** You choose the exact model version and quantisation, there are no rate limits other than your own hardware, and you can fine-tune or customise — subject to each model's licence.

### The honest limits

- **Quality gap.** Local models a marketer can realistically run (7B–36B class) are weaker than frontier cloud models such as gpt-6.2-astra, Claude Fable 5.2, or Gemini 4 Carbon on long, complex reasoning, long-context coherence, and instruction-heavy multi-step work.
- **Speed is your hardware's problem.** Generation speed depends entirely on your GPU/RAM. Large models on a CPU-only machine are slow.
- **No built-in web search, grounding, or hosted tools.** If the job needs live web data, you must wire that up yourself — a cloud API gives it to you ready-made.
- **You are the IT department.** Updates, security, backups, and troubleshooting are yours.
- **Quantisation trades quality for fit.** Running a model at 4-bit (Q4) makes it fit in less memory, at some quality cost versus the full-precision version.
- **Licences still apply.** "Open-weight" does not mean "no licence" — see §4.

---

## 2. Ollama — local models from the terminal

### What it is

Ollama is a free, open-source (MIT-licensed runtime) tool to download, run, and serve LLMs on your own machine with one command. It also provides a local REST API (default port 11434) and an OpenAI-compatible endpoint — which means tools and scripts built for an OpenAI-style API (including the patterns in `api-usage.md`) can often be pointed at your own machine instead.

One caution from the research: Ollama also offers separate **cloud-hosted** models that require sign-in. Those are **not** local and are not covered by Ollama's local privacy statement. If privacy is the reason you are here, run the local models.

### Setup, at guide level

1. Install Ollama from its official site for your operating system. Current download and install steps: **verify on site** (ollama.com / the official Ollama GitHub README).
2. Open a terminal and pull + run a model in one command:

   ```bash
   ollama run llama3.1
   ```

   The first run downloads the model file, then opens a chat prompt in the terminal. Type your prompt, get the answer — all on your machine.
3. Check what you have downloaded:

   ```bash
   ollama list
   ```

4. To use it from other tools, leave Ollama running: it serves its local API on port 11434 by default. Other apps on your machine can send it prompts through that endpoint.

### Model download sizes (from the official Ollama library / README)

| Model | Download size |
|---|---|
| Mistral 7B | 4.1 GB |
| Llama 3.1 8B | 4.7 GB |
| Llama 3.1 70B | 40 GB |
| Llama 3.1 405B | 231 GB |

Download size is your first reality check: a 405B model is not a laptop model. Meta's own guidance notes Llama 3.1 405B needs ~750 GB disk and multi-node inference.

---

## 3. LM Studio — local models with a proper app window

### What it is

LM Studio is a desktop app (macOS, Windows, Linux) to discover, download, and run local LLMs through a graphical interface — **no terminal required**. It searches and downloads models via Hugging Face, runs GGUF models via llama.cpp, and on Apple Silicon also runs MLX models. It provides a local REST API / OpenAI-compatible server on `localhost:1234`, so other tools can talk to it the same way they talk to Ollama.

The app itself is proprietary (not open source). Its personal / internal business use terms and any price: **verify on site** at lmstudio.ai. A headless daemon (`llmster`) and an `lms` command-line tool also exist per the official docs.

### Setup, at guide level

1. Download and install LM Studio from lmstudio.ai.
2. Open the app and use its model search (it searches Hugging Face) to find a model — for example a Hermes GGUF build (§4).
3. Download the model file the app suggests for your machine's memory. Bigger quantisation = better quality, more RAM; Q4 builds are the usual starting point (see §5).
4. Load the model in the chat view and test it with a real marketing task — a draft, a summary — before trusting it with bulk work.
5. If you want other tools to use it, start LM Studio's local server (it serves on `localhost:1234`) and point the tool at that address.

### Ollama or LM Studio — which one for you?

| | Ollama | LM Studio |
|---|---|---|
| Interface | Terminal / command line | Desktop app (GUI) |
| Best for | Automation, scripts, n8n-style flows calling a local endpoint (port 11434) | Trying models, reading outputs, non-technical daily use |
| Cost / licence of the tool | Free, open-source runtime (MIT) | Proprietary app; terms and any price: **verify on site** |
| Offline | Yes, for local models | Yes — "can operate entirely offline" once models are downloaded (official docs) |

Many marketers run both: LM Studio to evaluate a model by eye, Ollama to serve it to automations.

---

## 4. Nous Hermes and other open-weight models

### What Hermes is

Hermes is **Nous Research's** fine-tuned assistant model series. Two things to understand before you download one:

- Hermes models are **fine-tunes, not base models trained from scratch by Nous**. Each one starts from a third-party base model and is aligned by Nous for steerability, function calling / structured output, roleplay, and multi-turn conversation.
- That fine-tuning is exactly why marketers like them: strong instruction-following for copy drafting and structured outputs, in a model you control locally.

### The Hermes models in the verified research

| Model | Base model | Notes (verified 7 Dec 2026) |
|---|---|---|
| Hermes 4.3 36B | ByteDance Seed 36B | Hybrid-mode reasoning model; GGUF version published by Nous Research; described as trained in a decentralised manner using Psyche |
| Hermes 4 14B | Qwen3-14B | Hybrid-mode reasoning model; model-card metadata lists licence **Apache-2.0**. Hermes 4 also exists in larger sizes (70B, 405B per the model card) |
| Hermes 3 (e.g. Hermes-3-Llama-3.1-70B) | Llama 3.1 | ChatML prompt format, function-calling support; GGUF + FP8 quantised variants published by Nous Research |

Access: download the weights from Hugging Face and run locally (GGUF in LM Studio / Ollama / llama.cpp), or use hosted inference providers listed on the model cards (Nous Portal and others). Hosted prices: **verify on site**.

Licence caution: the Apache-2.0 note above is specific to the Hermes 4 14B model card as checked. A Hermes build based on Llama sits under Llama's licence terms as well — check the licence on the exact model card of the exact build you download, every time.

### Other open-weight families you will meet

- **Llama (Meta).** Latest open generation in the official repo: **Llama 4** (released 5 Apr 2025) — Scout (17B-16E, 10M context) and Maverick (17B-128E, 1M context). Earlier generations still listed include Llama 3.3 70B, Llama 3.2 (1B/3B, Vision 11B/90B), and Llama 3.1 (8B/70B/405B). Llama is under the **Llama 4 Community License** — a custom community licence with an Acceptable Use Policy, **not** Apache/MIT. Weights are licensed for researchers **and commercial entities**; you must accept the licence before download (Meta's download form, or Hugging Face's `meta-llama` org, gated by licence acceptance).
- **Mistral open-weight models.** Mistral releases models under **different licences by model** — some are Apache 2.0, the flagship line has used Mistral's own open-weight / research licences. Per-model licence for Mistral Large 4, Small 4, and Ministral 3: **verify on site** on each model's official model card. Never assume "all Mistral models are Apache 2.0."
- **Qwen, DeepSeek, GLM and other families** also publish open-weight builds alongside their APIs — availability, sizes, and licence for any specific build: **verify on site** on the model's official card.

### The licence check rule

Before any open-weight model touches client work:

1. Open the **official model card** for the exact model and version.
2. Read the licence named there — not a blog summary of it.
3. Confirm commercial use is allowed, and note any conditions (Llama's Acceptable Use Policy is the common example).
4. If the card is unclear, do not use that model for client work. Pick one whose licence you can actually read.

---

## 5. What hardware each size realistically needs

Only the Ollama line below is a provider-published figure. The rest is standard quantisation arithmetic — treat it as **guidance (estimate)**, not a guarantee for your machine.

**Ollama's official RAM guidance:** at least **8 GB RAM for 7B models, 16 GB for 13B models, 32 GB for 33B models.**

| Model size | Practical guidance (estimate — label as such) |
|---|---|
| ~3–4B | Runs on 8 GB RAM machines at 4-bit quantisation |
| 7–8B (e.g. Llama 3.1 8B, Mistral 7B, Hermes-class small builds) | Ollama official: at least 8 GB RAM. Comfortable at 16 GB RAM; ~6–8 GB VRAM for full GPU offload at Q4 |
| 13–14B (e.g. Hermes 4 14B) | Ollama official: at least 16 GB RAM. 16–24 GB unified RAM / VRAM at Q4 |
| 32–36B (e.g. Hermes 4.3 36B) | Ollama official (33B class): at least 32 GB RAM. 24–32 GB VRAM at Q4, or 32–64 GB system RAM with partial CPU offload (slower) |
| 70B (e.g. Hermes 3 Llama 3.1 70B, Llama 3.1 70B) | ~40 GB download for Llama 3.1 70B (Ollama library); needs ~48 GB+ VRAM/RAM at Q4 — workstation class, not a typical laptop |

Plain reading for a marketer: a normal 16 GB RAM laptop handles 7–14B models well. A 36B model wants a serious machine. A 70B model is a workstation purchase, not a weekend experiment. Start at 7–8B, judge the output on your real tasks, and only go bigger if the quality gap is actually hurting the work.

---

## 6. Which marketing jobs suit local models — and which do not

### Good fits for local

- **First drafts** — ad copy variants, email drafts, social captions that a human will edit anyway.
- **Summaries of private data** — lead notes, call summaries, internal reports, and client documents that should not leave your machine. This is local AI's strongest case.
- **Bulk classification** — tagging leads, sorting reviews by sentiment/topic, categorising enquiries. High volume, low risk per item, and the per-token saving is real.
- **Structured extraction** — pulling fields (budget, location, timeline) out of messy enquiry text into a table, where Hermes-style function calling / structured output helps.
- **Repetitive rewriting** — shortening, re-toning, and reformatting existing copy in bulk.

### Poor fits for local

- **Final client-facing copy.** The quality gap (§1) shows most on polished, nuanced, brand-critical writing. Draft locally if you like; finish on a frontier cloud model or by hand.
- **Deep research.** Local models have no built-in web search or grounding — anything needing current facts, competitor checks, or citations belongs on a cloud model with search, verified by you.
- **Long, complex multi-step reasoning** — long-context coherence and instruction-heavy chains are where the frontier gap is widest.
- **Anything where a wrong answer is expensive** and nobody will review it before it goes out.

---

## 7. The decision rule

> **Local first for private and bulk. Cloud for quality-critical.**

Run it as three questions, in order:

1. **Is the data private?** Client PII, lead sheets, internal numbers → **local**, or an anonymised cloud call only after the policy check in `api-usage.md` §6.
2. **Is it bulk and low-risk per item?** Hundreds or thousands of drafts, tags, summaries → **local** (or a cloud Batch job — compare the two; both beat real-time chat).
3. **Is the output going to a client, or does it need current facts or top reasoning?** → **cloud frontier model**, with a human review before it ships.

That one rule covers most of a marketer's week: the sensitive and the repetitive stay on your machine, at zero token cost — and the work your reputation rides on gets the best model you can call.

---

## Quick-start checklist

- [ ] Install LM Studio (GUI) or Ollama (terminal) — §2, §3
- [ ] Download a 7–8B model first; check your RAM against §5
- [ ] Test it on one real draft and one private-data summary
- [ ] Read the licence on the exact model card before any client work (§4)
- [ ] Apply the decision rule (§7) job by job — local for private/bulk, cloud for quality-critical

*Facts verified 7 Dec 2026 from official sources — see `research.md`. Hardware figures beyond Ollama's official guidance are estimates; where this guide says **verify on site**, the fact was not confirmed in the research pass.*
