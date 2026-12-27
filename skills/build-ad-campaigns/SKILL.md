---
name: build-ad-campaigns
description: "Build ad campaigns in PreWiro from an approved plan: Meta, Google Search and LinkedIn drafts, the budget split, client approval, sending for the platforms' review and going live. Use when someone wants to create, launch or fix campaigns."
---

# Build ad campaigns

1. Check the plan is approved (`prewiro_brief`, `prewiro_show`). Campaigns are drafted from the approved plan only.
2. Draft them with `prewiro_draft_campaigns`. Add a channel the plan didn't have with `prewiro_add_ad_channel`, and set
   how the budget splits across channels with `prewiro_split_ad_budget`. Redraft one with `prewiro_redraft_campaign`.
   Lead forms need the business's privacy page: `prewiro_set_lead_form_privacy_url`.
3. Each draft goes to the client's approver (`prewiro_inbox`, `prewiro_decide`).
4. **Send the approved ones for review**: `prewiro_send_campaigns_to_meta`. They go paused, and nothing spends.
   This is previewed and confirmed first. Follow the platform's review with `prewiro_job`; if an ad is rejected, open
   it with `prewiro_show` for the platform's reason and PreWiro's suggested fix.
5. **Go live**: `prewiro_go_live` starts spending at each campaign's daily budget. The preview shows every budget;
   above the workspace's caps it is refused.
6. After launch, `weekly-review` reads the results.

Never describe a campaign as sent or live until the tool result says so. Spend caps and the approval mode are set by
a person in PreWiro's Settings, not from the chat.
