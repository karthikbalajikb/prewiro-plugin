---
name: get-started
description: Start with PreWiro. Use when someone first connects PreWiro, asks what it can do, or asks where their marketing stands. Shows who they are in PreWiro, which client workspaces they can open, where each is in the loop and what waits for them.
---

# Get started with PreWiro

PreWiro runs a business's marketing as a loop: the **Brain** (what the business sells and to whom), the **plan**,
**creatives**, **campaigns** and posts, **leads** and calls, then **findings** that feed the next cycle. People work in
one or more client workspaces; an agency often has many.

1. Call `prewiro_help`. It says who this person is in PreWiro, their role, what they can do here and where the
   workspace is in the loop. Say it back in two or three plain sentences.
2. If the connection covers more than one workspace, call `prewiro_workspaces` and ask which client to start with.
   Pass that name as `workspace` on later calls.
3. Call `prewiro_brief` for that workspace: the program, spend so far against the month's media budget, leads and how
   fast they were called, work running now and the decisions waiting.
4. If decisions are waiting, call `prewiro_inbox` and offer to open the first one with `prewiro_show`.
5. End with two or three next steps that fit where the workspace is, for example "answer the Brain's open questions",
   "review the plan", or "plan next week's posts". Each of the other PreWiro skills covers one of them.

## How PreWiro keeps the person in charge

Anything that spends money, posts publicly, messages or calls a lead, or sends work to an ad platform does not run
from the chat. The tool returns a preview card. Show it, and say the person confirms it on the card or in PreWiro.
Never say such a step is done until a later tool result says so. Every decision is recorded under the person's name
in History (`prewiro_history`).

If a step isn't available to this person or in this app, the tool says why. Say so and stop there; don't try the
step another way, such as in a browser.
