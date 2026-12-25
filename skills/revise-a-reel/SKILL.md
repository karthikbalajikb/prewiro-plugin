---
name: revise-a-reel
description: Change a reel in PreWiro or bring in your own video: make a reel again with notes, upload an edited video or carousel slides, fix its texts, and choose whether it runs as an ad or a post. Use when someone wants to edit, redo, replace or export a reel.
---

# Revise a reel

1. Open the reel with `prewiro_show`: its versions, its texts, who approved it, and where it runs.
2. Pick the change:
   - **Make it again with notes**: `prewiro_revise_reel` with what to change (hook, length, language, music, product
     shown). Follow the job with `prewiro_job`. A new version goes back for approval.
   - **Use the person's own video**: get a link with `prewiro_get_video_upload_link`, the person uploads the MP4 there,
     then add it with `prewiro_add_uploaded_video`. For carousel slides it is `prewiro_get_carousel_upload_link` and
     `prewiro_add_uploaded_carousel`.
   - **Only the words**: `prewiro_draft_reel_texts`, then `prewiro_save_reel_texts`.
3. Choose where it runs with `prewiro_set_reel_placement`.
4. If a creative run failed, retry it with `prewiro_retry_creative_run`.

To export, `prewiro_show` gives the reel's file link. An edit to a reel the client already approved goes back to them
first.
