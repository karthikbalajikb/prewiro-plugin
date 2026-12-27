---
name: draft-marketing-brief
description: "Draft a marketing brief in PreWiro: the month's program (goal, budget, dates, channels) and the plan PreWiro writes from it. Use when someone wants a campaign brief, a monthly plan, a launch plan or a new goal."
---

# Draft a marketing brief

In PreWiro a brief is the **program** (what this cycle is for, the all-in monthly budget and the part of it that goes
to paid media, the dates and the channels) and the **plan** written from it with the Brain.

1. Read where things stand with `prewiro_brief` and the current program with `prewiro_show`.
2. Ask what the brief is for: the outcome (site visits, enquiries, bookings, store visits), the budget, the dates, the
   places and anything that must or mustn't happen. Keep it to what the person knows; don't invent a budget.
3. Set it with `prewiro_set_program`. Read back what was saved.
4. Have the plan written with `prewiro_write_plan`. It is a job; follow it with `prewiro_job`, then open the draft with
   `prewiro_show` and summarise its plays, the split between channels and what each play needs (creatives, a landing
   page, a lead form).
5. The plan goes to the agency's reviewer and the client's approver. Approving is `prewiro_decide`, only by someone
   whose role allows it.

After approval, `build-ad-campaigns` drafts the campaigns and `add-creatives` brings in the finished reels and slides they need.
