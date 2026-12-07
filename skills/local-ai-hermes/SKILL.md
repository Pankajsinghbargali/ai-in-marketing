# Local AI with Hermes and Open Weight Models

## When to use this skill

- Use this skill when marketing work is private enough that the input should not leave the user machine.

- Use this skill when the user wants offline work, no per task API cost or a test bed for open weight models.

- Use this skill for lead notes, call summaries, client lists and unreleased campaign plans that carry personal data.

- Use the ai-models skill first when the choice is still open between local and cloud routes.

- Do not promise local quality on strategy or final client facing copy until a blind test against a cloud output passes.

## Choose the setup route

- Choose Ollama when you want a simple command line and API style route for scripts, automations and repeat jobs.

- Choose LM Studio when you want a visual route to browse, download, load and chat with models without code.

- Choose a Nous Hermes style open weight model when you want strong instruction following and function calling behaviour in a local chat or agent setup, and verify the exact model card live before you download it.

- Check the official page or model card for every tool and model in this run, and label any version, licence or requirement you could not verify as unverified.

- Check the model licence before any client or commercial use, because open weight does not always mean free for business use.

- Keep the setup on the user machine only, and never upload client files to a model hub, a demo space or a shared notebook to test a local model.

- Start with one small model and one real task before you download a large model library that eats disk and time.

## Size the hardware honestly

- Read the machine real memory, graphics memory, disk space and processor before you pick a model size.

- Match model size to free memory with room left for the operating system and the browser, and treat model file size as a floor rather than the full memory need.

- Prefer a smaller quantised build over a larger full precision build when memory is tight, and accept the small quality drop openly.

- Test load time and generation speed on a real brief, because a model too slow for daily work will not get used.

- Keep at least one small fast model installed for tagging and cleaning even when a bigger model handles drafting.

- Never quote a hardware figure, a model size or a speed claim from memory, and check the model card or the tool reading on this machine instead.

- Write the tested pairing of machine, model and task into `~/workspace` so the next run does not repeat the sizing work.

## Match marketing tasks to local models

- Give local models lead tagging, list cleaning, keyword sorting, call note summaries and first pass brief tidy up work.

- Give local models internal first drafts of ad variants, email outlines and content calendars that a human will rewrite.

- Give local models private document work such as summarising client contracts, proposals and meeting notes that must stay offline.

- Give local models bulk Hindi and English mix clean up and format conversion where tone risk is low.

- Keep luxury brand tone, final ad copy, pricing pages and public claims on a cloud frontier model or on full human writing.

- Keep live research, current prices and current competitor facts off local models, because a local model has no live knowledge.

- Score local output against the same quality bar you use for cloud output before you widen its task list.

## Privacy benefits and safe workflow

- Keep prompts, inputs and outputs on the machine, and confirm the tool is running offline before you paste sensitive text.

- Turn off telemetry and cloud sync options the tool offers, and note the setting you changed in the run log.

- Strip direct identifiers such as phone numbers and emails even in local work when the task does not need them.

- Store local outputs in `~/workspace` with clear file names, and keep client folders apart from test folders.

- Never put a real API key in a local config example, a script or a notes file, and use placeholders in every sample.

- Treat local as private from providers, not as magic, because the machine itself still needs normal password and disk protection.

## Honest limits and when to fall back to a cloud API

- Expect weaker reasoning, weaker long document handling and more invented facts from local models than from frontier cloud models.

- Expect no live search, no current platform rules and no current prices from a local model.

- Check every local output at the human check gate, and verify numbers, names and links against the source before any use.

- Fall back to a cloud API when the task needs frontier writing quality, long context, tool calling at scale or live facts.

- Fall back to a cloud API when the local run is slower than the deadline allows or the model fails the quality bar twice.

- Strip or mask private fields before any cloud fallback, and tell the user plainly what left the machine and why.

- Label every fact a local model produced as unverified until a source or a cloud check confirms it.

- Keep total cost honest by counting setup time, disk and edit time beside the zero API bill.

## Available connectors

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for reading live ad account structure and results before AI writes or judges anything about a campaign.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for source briefs, exports and saved templates the workflow needs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
