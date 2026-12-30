---
name: digiops-content-planner
description: Plan strategic 30-day social media content calendars in Nexspac DigiOps using brand context, products/services, past approved wins, and rejection learning.
---

# Nexspac DigiOps Content Planner

1. **Resolve the brand first:** Call `digiops_list_brands` to get the target `brand_id`.
2. **Load brand intelligence:** Call `digiops_get_brand_context` (includes `products_services`, target market, voice, audience/area, pillars, socials, competitors, recent `Approved`/`Scheduled`/`Posted` wins, and recent `Rejected` items).
3. **Check calendar & ideas:** Call `digiops_get_calendar` and `digiops_list_ideas` filtered by the brand's sector, category, or `media_type` (`Reel`, `Carousel`, `Post`, `Story`).
4. **Strategy rules:**
   - Tie every post to a specific product/service, Business Goal, Persona, Pillar, Funnel Stage (`TOFU`/`MOFU`/`BOFU`), and one clear CTA.
   - Avoid repeating angles/formats found in `recent_rejected`; double down on patterns from `recent_approved_or_scheduled`.
   - Tailor format craft for `Reel` (3s hook), `Carousel` (hook slide + save CTA), `Post` (proof/positioning), and `Story` (polls/BTS/urgency).
5. **Present table first, then save:** Show the plan table first, then after user approval call `digiops_create_content_package` (in-chat confirmation, max 30 drafts, capped at 15 credits).
6. **Publishing & deletion:** Moving content to `Scheduled` or `Posted` (`digiops_publish_content`) and single-entry permanent delete (`digiops_delete_content`, `admin`+) always require confirmation in `app.nexspac.com`.
