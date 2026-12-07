# AI in Marketing

## When to use this skill

- Start here when a marketing task could use AI help and you have not yet decided what kind of help fits.

- Use this skill as the router before you open a model, a prompt template or an automation tool.

- Route deep prompt design work to the prompt-engineering-marketers skill once the task and the route are clear.

- Route model choice questions to the ai-models skill when cost, quality or privacy decides the outcome.

- Route private or offline work to the local-ai-hermes skill when client data must stay on the machine.

- Route finished execution work to the marketing skills family through `muse.skill_search`, such as ad creative, SEO, analytics, competitor profiling and social media skills.

- Skip the router for a tiny one line task and just do the work with a human check at the end.

## Map the task before you pick AI help

- Write the job in one sentence with the brand, the offer, the city, the audience and the goal.

- Name the input you actually have, such as a brief, a landing page, an ads export or call notes.

- Name the output shape you need, such as five ad angles, a keyword map, a report summary or a chatbot flow.

- Mark the task as drafting, judging, extracting, summarising, classifying or generating media, because each type needs a different route.

- Mark the risk level before you start, with client facing and money facing work rated higher than internal drafts.

- Mark the privacy level before you start, and keep client lists, lead data and unreleased pricing off public tools.

- Write MISSING beside any input you cannot find instead of letting the model fill the gap.

- Keep the whole map short so the routing decision stays token minimal.

## Choose the route by task type

- Send copy work such as ad angles, headlines, landing page drafts and email sequences to a strong writing model with a layered prompt template.

- Send research work such as competitor scans and market scans to a model with live search, and require a source link for every claim.

- Send SEO work such as keyword grouping, brief building and internal link plans to a model fed with real search data from your own tools, never to a model guessing search volumes.

- Send reporting work such as GA4 and Ads summaries to a model fed with a clean export, and fix the output order as results first, then drivers, then actions.

- Send creative work such as image and video concepts to media tools, and keep brand facts and prices out of the generated asset itself.

- Send chatbot work to a flow first and a model second, with fixed answers for price, location and booking questions and a human handover path.

- Send automation work such as lead routing, follow up drafts and sheet updates to a workflow tool with a human approval step before any send.

- Send bulk low risk work such as tagging, cleaning and first pass sorting to a cheap or local model.

## Model choice quick rules

- Use a cheap or small model for sorting, tagging, reformatting and short rewrites where errors are easy to spot.

- Use a mid tier model for everyday drafts, summaries and briefs once a good template exists.

- Use a frontier model for strategy, positioning, offer design, final client facing copy and hard reasoning over messy data.

- Use a model with live search for anything that depends on current prices, current competitors or current platform rules.

- Use a local model when the input is private and the task is simple enough for open weight quality.

- Never quote a model price, a context limit or a feature from memory, and check the provider page live before you state it.

- Label any model fact you could not verify live as unverified in the output.

- Read the ai-models skill before a paid switch, a bulk job or a new tool subscription.

## Run the work in the Pankaj stack

- Pull performance truth from Meta Ads and Google Ads first, and treat AI commentary as a layer on top of real numbers.

- Pull behaviour truth from GA4 through GTM and present results in Looker Studio, and let AI explain the chart rather than invent the numbers.

- Feed CRM context from HubSpot or Zoho only in the fields the task needs, and strip names, phone numbers and emails before any cloud prompt.

- Feed email work through Mailchimp or Klaviyo drafts, and never let AI send a campaign without a human pressing send.

- Anchor every task in luxury real estate, travel or B2B and in India NCR unless the brief says otherwise.

- Use only proven numbers as proof points, which are minus 35 percent CPL, plus 42 percent ROAS, Rs 15 Cr plus pipeline, minus 28 percent CAC and 500 plus leads per month.

- Save the working prompt, the input and the approved output together in `~/workspace` so the next run starts from a proven base.

- Batch similar tasks into one run to stay token minimal and avoid repeat setup cost.

## Human check gate and safety rules

- Hold every AI output at a human check gate before it ships, with no exceptions for speed.

- Check every number against its source and delete any number with no source.

- Check every price, offer, possession date and project claim against the brief or the live page before copy goes live.

- Check every name, email, phone number and link character for character against the source.

- Never put a real API key, password or token in any file, prompt, sheet or chat output.

- Use placeholder names for keys in examples and keep real keys only in the approved secure store.

- Remove hype, fake urgency and claims the brand cannot prove before you hand work over.

- State plainly what you verified, what stayed unverified and what is still MISSING when you deliver.

## Available connectors

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for reading live ad account structure and results before AI writes or judges anything about a campaign.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for source briefs, exports and saved templates the workflow needs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
