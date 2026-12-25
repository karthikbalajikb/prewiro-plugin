---
name: make-ad-creatives
description: Get ad creatives made in PreWiro: reels and carousels from PreWiro's Creative team, with their texts, for ads or posts. Use when someone wants visual ads, a reel, a carousel, ad copy for a reel, or creatives for an approved plan.
---

# Make ad creatives

PreWiro's Creative team makes reels and carousels from the Brain, the brand and the plan. Every creative goes to the
agency's reviewer and the client's approver before it can run or post.

1. See what a new reel can use with `prewiro_new_reel_options`: languages, product pictures, colours, fonts, logo.
   Say what's missing.
2. Agree the brief with the person: the play it serves, the audience, the offer, the language, ad or post.
3. Order it:
   - one reel: `prewiro_order_reel`;
   - every reel a plan's brief asks for: `prewiro_make_brief_reels`;
   - a carousel: `prewiro_draw_carousel`.
   Ordering uses the workspace's creative allowance, so it is previewed and confirmed first. Follow each with
   `prewiro_job`.
4. When it is ready, open it with `prewiro_show`. Draft the caption and on-screen texts with `prewiro_draft_reel_texts`
   and save the person's version with `prewiro_save_reel_texts`.
5. Decide where it runs with `prewiro_set_reel_placement` (an ad, or an organic post on the calendar).

If the person already has a video or slides, use the `revise-a-reel` skill to upload them instead.
