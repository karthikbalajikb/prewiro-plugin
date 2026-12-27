---
name: add-creatives
description: "Bring finished reels and carousels into PreWiro: upload a video or slides you already have, write their captions and texts, send them for approval and choose whether each runs as an ad or a post. Use when someone has a video, reel, poster or carousel to add, or needs the words to go with one."
---

# Add finished creatives

PreWiro takes finished files. It checks them, sends them to the agency's reviewer and the client's approver, and puts
the approved ones on the calendar or in a campaign. These tools make no pictures, video or audio.

1. Agree what the file is for: the play it serves (`prewiro_show`), the language, and whether it is an ad or a post.
   `prewiro_show_brand_kit` has the logo, colours and typefaces to check it against.
2. Check the file before uploading it:
   - a video: an MP4, 9:16, 4:5, 1:1 or 16:9, 3 seconds to 2 hours;
   - a carousel: 2 to 20 JPEG slides, all one shape (4:5, 1:1 or 16:9).
3. Get a link and upload the file: `prewiro_get_video_upload_link` for a video, `prewiro_get_carousel_upload_link` for
   slides. A link lasts 15 minutes. If this app can't send a file, give the person the link and the command that came
   with it.
4. Add it: `prewiro_add_uploaded_video` or `prewiro_add_uploaded_carousel`. It gets a code and goes for approval.
5. Draft the caption and texts for each platform with `prewiro_draft_reel_texts`, show them, and save the person's
   version with `prewiro_save_reel_texts`.
6. Choose where a reel runs with `prewiro_set_reel_placement` (an ad, or an organic post). Once it is approved, the
   `plan-the-week` skill puts it on the calendar.

Only upload files the business has the right to use, and never one with a claim the Brain says it can't make.
