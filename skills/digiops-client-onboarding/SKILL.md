---
name: digiops-client-onboarding
description: Run a structured questionnaire to gather brand identity, products/services, socials, content pillars, audience, locations, and competitor research before onboarding in Nexspac DigiOps.
---

# Nexspac DigiOps Client & Brand Onboarding

1. **Load sectors:** Call `digiops_list_sectors` to map the brand to a real sector ID.
2. **Collect details in short grouped steps:**
   - **Core Identity:** Brand name, sector, market focus (`B2B` / `B2C` / `Hybrid`), description, mission & commitment.
   - **Voice & Audience:** Brand voice, target audience/ICP, target area/locations.
   - **Products & Services:** Capture items one by one (or from a pasted list) into `products_services`.
   - **Channels & Pillars:** Content pillars and social media URLs/handles.
   - **Competitor Research:** Identify 3–5 relevant competitors (`competitors`, `core_strength`, `niche_focus_on`, `primary_channel`) and confirm with the user.
3. **Review before creating:** Present a clean summary table marking any unconfirmed assumptions as `PROPOSED`.
4. **Onboard safely:** After confirmation, call `digiops_onboard_brand` (`admin`+ only, 5 credits, requires confirmation in `app.nexspac.com`).
