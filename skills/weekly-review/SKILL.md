---
name: weekly-review
description: "Review a week of marketing in PreWiro and say what to change: spend against budget, leads and cost per lead, ad verdicts, post results and speed to lead. Use for a weekly review, a performance summary or \"what should we change?\"."
---

# Weekly review

1. `prewiro_brief`: the cycle, spend so far against the monthly media budget, leads and how fast they were called.
2. `prewiro_results` for the last 7 days against the 7 before: spend, leads, cost per lead and site visits by campaign.
3. `prewiro_ad_metrics`: each ad's numbers and PreWiro's verdict (keep, watch, pause, replace).
4. `prewiro_calendar` for last week's posts and their numbers; `prewiro_read_post_results_again` refreshes a post's.
5. `prewiro_leads`: leads not called within the hour.

Write the review in this shape:
- **The week in one line**: on track or not, and why.
- **What worked**: the two best campaigns or posts, with numbers.
- **What didn't**: the two weakest, with numbers.
- **What to change**: at most three changes, each tied to a number above, and the tool that makes it (a budget
  change, a paused ad, a new creative, a faster call).

Don't make the changes here. Offer each one; it runs only when the person asks, and spending changes are previewed
and confirmed first. Save a finding that should shape the next plan as a signal (`prewiro_add_signal`).
