# PreWiro

PreWiro is a marketing platform for Indian businesses and the agencies that serve them. This plugin connects your AI
app to your PreWiro account and adds 13 marketing skills that use it: briefs, plans, ad campaigns, approvals, the
content calendar, research and lead follow-ups.

You need a PreWiro account. Anything that spends money, posts publicly, messages a lead, or sends work to an
ad platform is never done from the chat alone: PreWiro shows a preview first, and the step runs only after you confirm
it. Every decision is recorded under your name in your workspace's History.

The plugin makes no images, video or audio. Reels and carousels come in as finished files, which PreWiro checks, sends
for approval and schedules.

## What it connects to

- **One server:** PreWiro's connector at `https://prewiro.copilotverse.io/mcp/directory` (MCP, Streamable HTTP). You sign in to
  PreWiro in your browser (OAuth 2.1 with PKCE); the app never sees your password. You choose the workspaces it may
  open, and full or read-only access, and you can disconnect it in PreWiro at any time.
- **What it sends:** only what you ask your AI app to read or change in PreWiro, as calls to that server. The skills
  are instructions to the AI app; they run no code, fetch nothing else and send nothing anywhere else.

Docs: https://www.copilotverse.io/products/prewiro/connect/claude ·
Privacy: https://www.copilotverse.io/privacy#privacy-ai-apps-connected-to-prewiro ·
Terms: https://www.copilotverse.io/terms#terms-ai-apps-connected-to-prewiro ·
Support: https://www.copilotverse.io/contact

## Skills

| Skill | Use it to |
|---|---|
| `get-started` | see what PreWiro can do for you and where each workspace stands |
| `set-up-a-client` | add a client, read its website into the Brain and the brand, invite its people |
| `marketing-context` | read and complete the business's Brain and answer PreWiro's open questions |
| `summarize-brand` | get a one-page summary of the brand, its voice, looks and rules |
| `update-references` | add new brochures, prices, offers, market signals and ideas |
| `draft-marketing-brief` | set the month's program and have the plan written |
| `market-research` | research the niche, AI search visibility and community threads |
| `add-creatives` | bring in finished reels and carousels, write their texts, send them for approval |
| `revise-a-reel` | replace a reel with an edited file, fix its texts, or send it back with a note |
| `build-ad-campaigns` | draft Meta, Google Search and LinkedIn campaigns, send them for review, go live |
| `follow-up-leads` | follow up leads on WhatsApp or through the business's telecaller |
| `plan-the-week` | plan and check a week of posts on the content calendar |
| `weekly-review` | review the week's numbers and decide what to change |

## Install

- **Claude:** add the PreWiro plugin from the plugin directory, then connect PreWiro under Connectors on the plugin's
  page.
- **Claude Code** (2.1.275 or later), straight from this repository:

  ```
  /plugin install prewiro --marketplace karthikbalajikb/prewiro-plugin
  ```

  On an older Claude Code: `/plugin marketplace add karthikbalajikb/prewiro-plugin`, then `/plugin install prewiro@prewiro`.
  Claude Code opens PreWiro's sign-in in your browser the first time a skill uses the connector.

Made by PreWiro By CopilotVerse. Licensed under the MIT License (see `LICENSE`).
