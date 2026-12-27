---
name: market-research
description: "Research a business's market with PreWiro: the niche, what buyers ask, where the business is named in AI answers, and the Reddit threads worth replying to. Use for market research, competitor or audience questions, AI search visibility or community threads."
---

# Market research

1. **The niche** (`prewiro_research`): what buyers in this market look for, the questions they ask, the words they use
   and what competitors promise. Summarise the three findings that matter most for this business, each with what to
   do about it.
2. **AI visibility** (`prewiro_visibility`): which AI answers name the business and which name competitors, for the
   questions buyers ask. Point out the gaps. An article that answers a gap can be drafted with `prewiro_article`;
   publishing it is a separate step that is previewed and confirmed.
3. **Community threads** (`prewiro_reddit`): threads where a reply from the business would help. Draft a reply with
   `prewiro_draft_reddit_reply` if the person wants one. PreWiro never posts on Reddit: a person posts it by hand and
   marks it with `prewiro_mark_reddit_reply_posted`.
4. Save anything that should change the plan as a signal (`prewiro_add_signal`).

Report what the tools found, not general market knowledge, and say when a tool had too little data to say.
