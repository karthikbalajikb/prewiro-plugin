---
name: update-references
description: "Keep a business's marketing references current in PreWiro. Use when someone shares a new brochure, price list, offer, testimonial, competitor move or market change, or wants to save an idea for later content."
---

# Update the marketing references

PreWiro plans from what it knows. New facts go in through three doors:

- **Sources for the Brain** (`prewiro_add_sources`): a website page, a brochure, a price list, a document. Use it when
  the business's own facts change. The Brain agent reads it; changes that matter come back for approval.
- **Signals** (`prewiro_add_signal`): something that happened outside, such as a competitor's offer, a festival, a
  rule change or what the sales team hears. A signal feeds the next plan and findings.
- **Ideas** (`prewiro_add_idea`, `prewiro_list_ideas`): a post or reel idea to use later in the content plan.

Steps:
1. Ask what changed, or take what the person shared, and pick the door that fits. Say which one and why in one line.
2. Save it. For a source, follow the job with `prewiro_job`.
3. If the change contradicts the current plan or a live campaign (an offer ended, a price changed), say so and offer to
   open the plan (`prewiro_show`) or the campaign. Don't change a live campaign from here without the person asking.
