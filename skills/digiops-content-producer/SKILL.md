---
name: digiops-content-producer
description: Pull ideas from the DigiOps Content Ideas bank or pending/scheduled content, then run the server-side Content Production Brain Skill to get a brand-fit concept, script/text guide, and AI prompts (3 credits).
---

# Nexspac DigiOps Content Producer

1. **Resolve the brand first:** Call `digiops_list_brands` to get the target `brand_id`.
2. **Choose the entry path:**
   - **Ideas Bank:** Call `digiops_list_ideas` (filter by `sector`, `category`, or `media_type`). When the user picks an idea for the brand, call `digiops_create_content_from_idea` (1 credit) to add it as a draft.
   - **Pending / Scheduled:** Call `digiops_list_pending_content` (`scope`: `my_stage`, `pending`, `scheduled`, or `all`) and let the user pick one to work on.
3. **Proactively ask before spending credits:** Ask whether the user wants you to generate the visual concept, script/text guide, and AI prompts for the selected item tailored to the brand (3 credits).
4. **Run the private Brain Skill:** After confirmation, call `digiops_produce_content_guide` (3 credits, in-chat confirmation) with `brand_id` and `content_id` (or `idea_id`). Follow the `production_playbook` returned by the server verbatim.
5. **Hand off to DigiOps:** Remind the user to upload the finished asset directly into DigiOps, and offer to save the public caption or update workflow status via `digiops_update_content`.
