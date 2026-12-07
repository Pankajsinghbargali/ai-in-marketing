# Prompt Engineering for Marketers

## When to use this skill

- Use this skill when the user wants a repeatable prompt system for a marketing task he runs every week.

- Use this skill when a one off prompt gave weak output and the task needs a system, not another retry.

- Use this skill to turn a proven manual workflow into a prompt chain another run can follow.

- Do not use this skill to write a single ad from scratch, which belongs to the ad creative skill found through `muse.skill_search`.

- Do not use this skill to hide missing data behind clever wording.

- Run product positioning work first through `muse.skill_search` so prompts carry real positioning and proof.

## Gather context and define the job

- Read the user saved context in `~/MEMORY.md` and pull only the facts that match this task.

- Anchor your lens in Pankaj Singh, a performance marketer since 2018 working in Meta Ads and Google Ads, luxury real estate, travel and B2B, and the India NCR and remote market.

- List the brand, the offer, the city, the audience and the goal in one short brief before you touch any tool.

- Write the job in one sentence, such as draft five Meta ad angles for a Gurgaon luxury project from a brief.

- Name the exact input the prompt will receive and the exact output shape it must return.

- Decide whether the job is drafting, judging, extracting, classifying or summarising, because each needs a different prompt shape.

- Fix the length limit up front so the output stays usable without heavy editing.

- Write MISSING beside any input you cannot find and ask for the live URL, the account access or the source file when the task needs one.

- Record one user approved past output as the quality bar whenever one exists.

- Work token minimal by reading narrowly, batching checks and saving proven templates in `~/workspace` for reuse.

## Build the prompt in layers with variables

- Start with a role line that names the marketing job and the market, not a generic expert label.

- Add a context block that carries brand facts, the offer and proven numbers only.

- Add an input block with clear labels so pasted data never mixes with instructions.

- Add a task block with numbered steps in the order the work should happen.

- Add a rules block that bans invented metrics, contacts, links, prices and claims.

- Add an output block that fixes headings, order and length.

- Add a self check block that makes the model verify links, numbers and names before it answers.

- Turn every changing value into a named variable, such as project, city, ticket size, audience, offer, deadline and proof point, and keep a variable list at the top of the template.

- Give each variable a short fill rule that states its source, such as brief, live page or ads export, so no variable gets filled from memory.

- Set a safe default for optional variables and force the word MISSING for required variables left empty.

- Keep each layer short and in plain words so the whole prompt stays easy to edit, reuse and audit.

- Store the prompt as a named template with version and date in the file name, and version it instead of overwriting a working copy.

## Build prompt systems and chains

- Build an ad copy system that takes a brief and returns angles first, then headlines, then primary text per angle, with one angle per audience pain.

- Build a competitor scan system that takes links and returns promise, offer, proof, price signal and call to action per rival, with a source line per rival.

- Build a reporting system that takes a GA4 or Ads export and returns results first, then drivers, then actions, then open questions, with a confidence word per insight.

- Chain the systems so a competitor scan feeds angles, angles feed ad copy and performance results feed the next reporting run.

- Split a chain at every point where a human decision changes the direction, and wait for approval there instead of running to the end.

- Pass only the approved output of one step as the input of the next step, and drop raw dumps that waste tokens.

- Add a judge step at the end of a chain that scores the output against the rules block and sends failures back with a named reason.

- Keep chains short, and merge steps that never change the outcome when they run apart.

- Test each system once on a real past task and compare the output with the result the user already accepted.

## Evaluation loops and scoring

- Write a small scoring sheet in words before you test, covering accuracy, rule following, tone, completeness and edit effort.

- Score each test output against the user approved quality bar and record the score beside the template version.

- Run at least three real inputs through a new template before you call it ready, including one messy input and one input with missing data.

- Change one layer at a time when output drifts, so you know which change fixed it.

- Keep a short failure log with the bad output, the cause and the rule you added.

- Remove rules that no longer change the output, to keep the prompt lean and token minimal.

- Retire a prompt that needs more editing than writing from scratch.

- Recheck a live template after any model change, because the same prompt can drift on a new model.

- Share the finished template with a one line note on when to use it, what input it needs and what score it earned.

## Anti hallucination and human check rules

- Ban invented performance claims, prices, offers, contacts and links inside the rules block of every template.

- Use only the user proven numbers as examples, which are minus 35 percent CPL, plus 42 percent ROAS, Rs 15 Cr plus pipeline, minus 28 percent CAC and 500 plus leads per month, and never extend them into a new claim.

- Force the word MISSING instead of a guess whenever a field, a link or a source cannot be verified.

- Require a source line for every competitor claim and every market claim, traced to a page opened in this run.

- Ban causal claims the data cannot support in reporting prompts, and require the model to say what extra data would prove the cause.

- Verify every link live before you share it, and check every number and name against its source character for character.

- Never put a real API key, password or token in a template, an example or a saved file.

- Hold every chain output at a human check gate, because the user approves copy before it goes live.

- Keep outputs professional and minimalist with no decorative clutter, no hype and no fake claim about a brand, a result or a client outcome.

- Close every run with a short list of what was checked, what stayed unverified and what is still MISSING.

## Available connectors

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for reading live ad account structure and results before AI writes or judges anything about a campaign.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for source briefs, exports and saved templates the workflow needs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
