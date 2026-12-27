---
name: plan-the-week
description: "Plan a week of organic posts in PreWiro: the content plan, approved reels and carousels on the calendar for Facebook, Instagram, LinkedIn, YouTube and more, and a check of each post before it goes out. Use when someone wants to plan, schedule, move or check posts."
---

# Plan the week's posts

1. Read the calendar with `prewiro_calendar` for the coming week: each entry's time (IST), destinations, approval and
   status, and anything that failed to post.
2. Read the content plan with `prewiro_content_plan`. If there is none for the week, offer `prewiro_write_content_plan`.
3. Plan posts from approved organic reels and carousels with `prewiro_plan_post`. Move one with `prewiro_move_post`,
   change its caption with `prewiro_edit_planned_post`, skip one with `prewiro_skip_planned_post`. An ad reel isn't
   on the calendar; `prewiro_set_reel_placement` makes it a post first.
4. **Check each post before it goes out**, and say what you find:
   - the caption matches the reel's language and the Brain's rules (no claims the business can't make);
   - every destination it posts to is connected and ready;
   - the time suits the audience, and two posts don't land on top of each other;
   - collaborators are right (`prewiro_set_post_collaborators`).
5. Posting is outward. `prewiro_post_now` and letting an entry post by itself (`prewiro_set_auto_post`) are previewed
   and confirmed first. A post that failed somewhere can be sent again there with `prewiro_retry_failed_post`.
