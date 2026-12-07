# AI Models

## When to use this skill

- Use this skill when a task needs a model choice and the wrong choice would waste money or quality.

- Use this skill before a bulk job, a new subscription, an API integration or a switch of default model.

- Use this skill when the user asks which model is best, cheapest or good enough for a marketing job.

- Use the ai-in-marketing skill first when the task itself is not yet mapped.

- Use the local-ai-hermes skill instead when the real question is running a model on the user own machine.

## Build the task profile first

- Write the task in one sentence with its input type, output shape and volume per week.

- Rate the task on reasoning depth, writing quality, data messiness and error cost.

- Note whether the task needs live search, long documents, images, structured output or tool calling.

- Note the privacy level of the input and rule out cloud models at once when the data cannot leave the machine.

- Note the deadline, because a slow cheap route loses to a fast route on launch day work.

- Set a quality bar from a past approved output so model trials can be judged against something real.

## Know the model families without memorising specs

- Treat OpenAI models as a broad general option with strong tooling, and check the current line up live because names and tiers change often.

- Treat Google Gemini models as a strong option for long documents, search linked work and work inside Google tools such as GA4 exports and Looker Studio reports.

- Treat Anthropic Claude models as a strong option for long form writing, careful editing and nuanced brand tone work.

- Treat DeepSeek, Qwen, Kimi and GLM models as value options worth testing on structured, coding and bulk tasks, and verify access, data terms and limits live before client use.

- Treat Llama and Mistral open weight models as the base for local or self hosted runs, and read the local-ai-hermes skill before you commit to them.

- Treat small local models as workers for tagging, cleaning and drafting, not as judges of strategy.

- Never state a parameter count, a context window, a benchmark rank or a release date from memory, and check the provider page live or label the fact unverified.

- Judge families by your own test on Pankaj tasks, such as a Gurgaon luxury ad set or a B2B report summary, rather than by public leaderboards alone.

## Compare cost per task, not cost per token

- Check the live price page for each model on the day you compare, and record the date beside every price you write down.

- Convert price into cost per finished task by counting the full prompt, the input data, the output and the retries a real run needs.

- Include the template and context block in the token count, because long standing prompts quietly dominate bulk cost.

- Include human edit time in the comparison, because a cheap model that needs a full rewrite is the expensive option.

- Run the same real task on two or three candidate models and score the outputs blind against the quality bar.

- Track cost per approved output for a week before you lock a default model for a repeated task.

- Watch for hidden costs such as search add ons, file tools, higher rate limits and team seats.

- Never copy a price from a blog, a video or an old chat, and never quote a price you did not check live in this run.

## When cheap models are enough and when frontier models earn their price

- Use a cheap model for tagging leads, cleaning lists, sorting keywords, reformatting tables in words and first pass summaries of clean data.

- Use a cheap model for variant generation inside a tight template, where a human picks the winner.

- Use a mid tier model for routine ad drafts, email drafts, briefs and report narration once the template carries the hard rules.

- Use a frontier model for positioning, offer design, pricing pages, sales decks and final client facing copy where tone and judgement carry revenue.

- Use a frontier model when the input is messy, conflicting or long and a wrong read would mislead a decision.

- Use a frontier model as the judge in an evaluation loop, even when a cheap model does the drafting.

- Step down a tier only after a blind test shows the cheaper output needs no extra human edit time.

- Step up a tier at once when a cheap model invents a fact, misses a rule or flattens luxury tone into generic hype.

## Verify pricing and facts live every time

- Open the official provider pricing page through `browser.open` before you quote any price, limit or plan detail.

- Record the page link and the date you read it beside the comparison so a later run can recheck it.

- Label every price or spec you could not open live as unverified and keep it out of any client facing document.

- Recheck prices before a bulk run even when you checked them last month, because tiers and rates change without notice.

- Never put a real API key in a comparison sheet, a prompt or a skill file while you test providers.

- Test with placeholder data first and add real client data only after the provider data terms are read and accepted.

- Keep a human check on the final recommendation, and present the trade off in plain words rather than a single winner with no context.

## Available connectors

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for reading live ad account structure and results before AI writes or judges anything about a campaign.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for source briefs, exports and saved templates the workflow needs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
