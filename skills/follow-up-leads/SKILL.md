---
name: follow-up-leads
description: Follow up leads in PreWiro: who came in, how fast they were called, WhatsApp messages, hand-offs to the telecaller, site-visit requests and call scripts for leads who asked to be contacted. Use when someone asks about leads, follow-ups or messages to prospects.
---

# Follow up leads

1. List the leads with `prewiro_leads`: when each came in, from which campaign, the minutes to the first call and the
   status. Point out anyone not called within the hour.
2. Pick the follow-up the person wants:
   - **WhatsApp**: `prewiro_message_lead`. The message is previewed and confirmed before it is sent.
   - **The telecaller**: `prewiro_hand_lead_to_telecaller`, or ask for a site visit with
     `prewiro_ask_telecaller_to_book_visit`.
   - **The CRM**: `prewiro_push_lead_to_crm`.
   - **Stop contact**: `prewiro_mark_do_not_call`. Always do this when a lead asks not to be contacted.
3. Calls by PreWiro's voice agent reach only leads who asked to be contacted. `prewiro_voice` shows the agents and
   campaigns. A call script is drafted with `prewiro_voice_agent_brief` and goes to the client for approval with
   `prewiro_send_call_script_to_client`. Calling a lead now (`prewiro_call_lead`) or launching a voice campaign
   (`prewiro_launch_voice_campaign`) is previewed and confirmed first.

Never message or call someone who is marked do-not-call or who didn't ask to be contacted.
