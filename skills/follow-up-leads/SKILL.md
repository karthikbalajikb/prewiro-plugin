---
name: follow-up-leads
description: "Follow up leads in PreWiro: who came in, how fast they were called, WhatsApp replies, hand-offs to the telecaller and site-visit requests for people who asked to be contacted. Use when someone asks about leads, follow-ups or replies to enquiries."
---

# Follow up leads

1. List the leads with `prewiro_leads`: when each came in, from which campaign, the minutes to the first call and the
   status. Point out anyone not called within the hour.
2. Pick the follow-up the person wants:
   - **WhatsApp**: `prewiro_message_lead`. The message is previewed and confirmed before it is sent.
   - **The telecaller**, a person on the business's team: `prewiro_hand_lead_to_telecaller`, or ask for a site visit
     with `prewiro_ask_telecaller_to_book_visit`.
   - **The CRM**: `prewiro_push_lead_to_crm`.
   - **Stop contact**: `prewiro_mark_do_not_call`. Always do this when a lead asks not to be contacted.

Never message someone who is marked do-not-call or who didn't ask to be contacted. These tools place no calls.
