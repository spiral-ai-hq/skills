---
name: paid-social-campaigns
description: Plans and builds paid social ad campaigns on Meta (Facebook and Instagram) Ads Manager and TikTok Ads Manager, covering campaign objective, campaign, ad set or ad group and ad structure, audiences, creative briefs and formats, naming conventions, UTM parameters, and conversion tracking with the Meta Pixel and Conversions API or the TikTok Pixel and Events API. Use when someone asks to "set up a Meta campaign", "build a TikTok ads launch", "plan our paid social structure", "write ad copy variants", "fix our pixel tracking" or "create a naming convention for ads".
---

# Paid Social Campaigns (Meta and TikTok)

Turn a marketing goal into a launch-ready campaign plan: structure, audiences, creatives, names and tracking.

## When to use
- New campaign or account restructure on Meta or TikTok.
- Creative testing plans, naming conventions, and tracking setup.

## When not to use
- Search ads, programmatic display, or LinkedIn and X campaigns (different structures).
- Setting bids or budgets without the user's figures. Do not quote costs or benchmarks; check the platform's own reporting.

## Before you start
Ask for:
1. Goal and the single primary metric (purchases, leads, app installs, reach).
2. Ad account access, Business Manager or TikTok Business Center setup, and who can approve spend.
3. Landing page or app, current tracking (pixel, server events, app SDK or MMP), and the conversion events already firing.
4. Existing audiences (customer lists, site visitors), markets, languages.
5. Whether the ads fall under a special category: on Meta, credit, employment, housing, and social issues, elections or politics limit targeting and need declaration. Check each platform's current policy.
6. Brand guidelines and available creative assets.

Customer lists are personal data. Hash and upload them only through the platform's own tools; never paste raw lists into other tools.

## Workflow
1. **Objective.** Meta campaign objectives: Awareness, Traffic, Engagement, Leads, App promotion, Sales. TikTok objectives are grouped under Awareness, Consideration and Conversion. Pick the one matching the primary metric, and the matching optimization event.
2. **Structure.**
   - Meta: Campaign (objective, budget if using campaign budget) > Ad set (audience, placements, optimization event, schedule) > Ad (creative, copy, URL).
   - TikTok: Campaign > Ad group (placement, targeting, budget, optimization goal) > Ad.
   - Keep the number of ad sets low enough that each can exit learning; consolidate rather than split by small audiences. Check each platform's current learning phase guidance.
   - Consider the automated options (Meta Advantage+ campaigns and audiences, TikTok Smart+) and run them against a manual control if the user wants to compare.
3. **Audiences.** Prospecting (broad or interest-based), lookalikes from customer lists or high-value events, and retargeting (site visitors, video viewers, engagers). Exclude existing customers from prospecting when the goal is new customers.
4. **Creatives.** Write a brief per concept: hook in the first seconds, message, proof, call to action. Plan formats per placement (vertical 9:16 video for Reels, Stories and TikTok; square or 4:5 for feed). Read the platform's current ad specs pages for sizes, lengths and text limits. On TikTok, Spark Ads promote organic posts with the creator's permission.
5. **Copy variants.** For each concept, three primary texts and three headlines, each meeting the platform's policies (no personal attribute claims like "Are you overweight?" on Meta).
6. **Naming convention.** One pattern for all levels, for example:
   `CMP_{market}_{objective}_{product}_{yyyymm}` / `ADS_{audience}_{placement}_{optimization}` / `AD_{concept}_{format}_{variant}`. Use underscores, no spaces, fixed vocab lists.
7. **UTMs.** `utm_source=meta|tiktok`, `utm_medium=paid_social`, `utm_campaign={campaign name}`, `utm_content={ad name}`. Meta and TikTok both support dynamic URL parameters; check the current macro names in their help docs.
8. **Tracking.**
   - Meta: Pixel in the browser plus Conversions API from the server, sending the same `event_name` and `event_id` so events deduplicate. Check Event Match Quality in Events Manager.
   - TikTok: Pixel plus Events API, with `event_id` for deduplication.
   - Verify domains where required, and set up consent handling for regions that need it.
   - Test with Meta Events Manager "Test events" and TikTok Events Manager test tools before launch.
9. **Launch checklist.** Policy review, links and UTMs, tracking test, budget and schedule, exclusions, comments moderation owner.

## Checks / Common mistakes
- Optimizing for an event that fires too rarely; use a higher-volume event until volume grows.
- Overlapping audiences across ad sets competing against each other.
- Mismatched names between platform and analytics UTMs.
- Duplicate counting when Pixel and server events lack a shared `event_id`.
- Special ad category not declared, leading to rejection.

## Output
1. Campaign plan table: level, name, objective or goal, audience, placements, optimization event.
2. Creative briefs and copy variants.
3. Naming and UTM sheet.
4. Tracking checklist with test results.
