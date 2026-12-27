---
name: revise-a-reel
description: "Change a reel or carousel in PreWiro: replace it with an edited file, fix its captions and texts, send it back with a note, or switch it between an ad and a post. Use when someone wants to edit, replace, correct or export a reel."
---

# Revise a reel

1. Open the reel with `prewiro_show`: its versions, its texts, who approved it, and where it runs.
2. Pick the change:
   - **Only the words**: `prewiro_draft_reel_texts`, then `prewiro_save_reel_texts` with the person's version.
   - **The video or slides**: the person edits the file in their own tools, then adds the new one with the
     `add-creatives` skill. It gets its own code and goes for approval; take the old one off the calendar with
     `prewiro_remove_post` if it was planned.
   - **It isn't right yet**: if it waits in the Inbox (`prewiro_inbox`), send it back with a note saying what to change
     (`prewiro_decide`), only by someone whose step it is.
3. Choose where it runs with `prewiro_set_reel_placement`.

To export, `prewiro_show` gives the reel's file link. An edit to a reel the client already approved goes back for
approval first.
