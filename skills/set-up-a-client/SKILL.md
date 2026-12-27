---
name: set-up-a-client
description: "Set up a new client in PreWiro, the marketing space for one business. Use when an agency wants to add a client, start a workspace from a website, bring in the brand, or invite the client's people."
---

# Set up a client

A client workspace holds one business's Brain, plan, creatives, campaigns, calendar and leads.

1. Ask for the business's name and website if they weren't given. Add the client with `prewiro_add_client_workspace`.
2. Read the website into the Brain with `prewiro_add_sources`: the website, and any brochure or price list the person
   shares. PreWiro's Brain agent reads them; follow the job with `prewiro_job` and say when it is done.
3. Read the brand from the same website with `prewiro_read_brand_from_website`. It proposes colours, fonts and a logo.
   Show the proposal; use it with `prewiro_apply_brand_proposal` only when the person says so, or drop it with
   `prewiro_dismiss_brand_proposal`.
4. Show the Brain's open questions (`prewiro_inbox`) and offer to answer them now (see the `marketing-context` skill).
5. Offer to invite the client's approver and team with `prewiro_invite_member`. An invitation sends an email, so it is
   previewed and confirmed first.
6. Finish with what happens next: once the Brain is approved, set the month's program (`draft-marketing-brief`).

Only an agency's owner or admin can add a client. If the tool says this person can't, say so.
