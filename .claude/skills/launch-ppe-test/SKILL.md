---
name: launch-ppe-test
description: Launches a $5/day PPE (post engagement) test on Facebook, capped at $10 lifetime, following the canonical Will Jack PPE structure. The cheapest signal you can buy on whether an ad creative + audience combo has legs. Use when the user says "launch a PPE", "test this product on FB", "PPE for [product URL]", "run a $10 engagement test", or wants to validate a new product/creative for ~$10 before committing to a SALES campaign.
---

# Launch PPE Test

This skill launches one Facebook engagement test for a product. It runs at ~$5/day for ~2 days and HARD CAPS at $10 lifetime (Meta-enforced, not script-enforced). The goal is to learn whether the ad-creative + audience combo gets cheap engagement before you spend serious money on conversions.

## Prerequisites

Before the skill can run, the user must have:

1. **The official Meta Ads MCP connected** to their Claude (Settings → Connectors → Meta Ads → connect via OAuth).
2. **At least one Facebook ad account** with a payment method on file.
3. **A Facebook Page** linked to that ad account.

If `mcp__*__ads_get_ad_accounts` is not available, tell the user to install the Meta Ads connector first and stop. Don't try to fake it.

## The canonical PPE structure (DO NOT DEVIATE)

Every PPE built by this skill follows these exact specs:

| Field | Value | Why |
|---|---|---|
| Campaign objective | `OUTCOME_ENGAGEMENT` | The only objective that pairs with POST_ENGAGEMENT optimization |
| Campaign budget mode | ABO (no campaign budget) | Budget lives on the adset, not the campaign |
| Buying type | `AUCTION` | Standard auction, no reserved |
| Adset optimization_goal | `POST_ENGAGEMENT` | The cheapest engagement signal you can buy |
| Adset billing_event | `IMPRESSIONS` | Pay per impression, optimize for engagement |
| Adset lifetime_budget | `1000` (minor units) | $10 USD or £10 GBP — Meta enforces a hard stop here |
| Adset end_time | now + 48 hours, ISO 8601 with timezone | Lifetime budget REQUIRES end_time; combo paces at $5/day for 2 days = $10 cap |
| Adset destination_type | `ON_POST` | The KEY field — without this, FB rejects POST_ENGAGEMENT + page_id with "Performance goal isn't available" |
| Adset promoted_object | `{"page_id": "<page>"}` | The page that owns the post |
| Adset publisher_platforms | `["facebook"]` | FB only |
| Adset facebook_positions | `["feed", "profile_feed"]` | Feed + Profile Feed only. NO Instagram. NO Reels. NO Stories |
| Adset device_platforms | `["mobile", "desktop"]` | Both |
| Adset Advantage+ Audience | OFF (`targeting_automation.advantage_audience: 0`) | A+A pushes audience to 200M+ and burns budget |
| Creative call_to_action_type | `SHOP_NOW` | Direct response |

## The 8-step workflow

When the user invokes this skill (e.g. "launch a PPE for https://store.com/products/x"), execute:

### Step 1 — gather inputs

Ask the user (only what's missing, don't ask for things they already provided):

- **Product URL** — full link to the product page on their storefront
- **Ad account** — if they didn't name one, call `ads_get_ad_accounts` and show only ACTIVE + queryable accounts. Ask them to pick one
- **Page** — call `ads_get_ad_account_pages` for the chosen ad account; if more than one page is linked, ask which one
- **Audience (REQUIRED — never default, always ask)** — every store has a different buyer. Ask these 4 sub-questions explicitly, one shot, and wait for answers before continuing:
  1. **Country/geo** — which country (e.g. US, UK, CA) or specific states/regions? Default to single country if unsure.
  2. **Age range** — min + max (e.g. 25-55, 40-65). The product tells you a lot here; suggest a sensible range based on the product page but still ask for confirmation.
  3. **Gender** — all / women / men? Ask, don't assume.
  4. **Interests (1-3)** — name them by what the buyer LIKES (e.g. "Patriotism", "Barbecue", "Yoga"). The skill will look up Meta interest IDs by name. If the user says "broad" or "no interests", drop interest targeting and use geo-only.

  Do NOT proceed past Step 1 until the user has answered all 4. Do NOT silently default any of them. Re-prompt if any is missing.

- **Activate immediately?** — default YES. If user says "draft only" or "don't activate", leave PAUSED

### Step 2 — fetch the product page

Use `WebFetch` on the product URL and extract:
- Hero/featured image URL (look for the main PDP image)
- Product title (exact, as shown)
- Price + any compare-at/strikethrough price
- A short description angle (1-2 sentences about what the product is)

If the image URL is protocol-relative (starts with `//`), prepend `https:`. Always verify the image URL ends in a recognizable extension (.jpg, .jpeg, .png, .webp).

### Step 3 — draft the ad copy

Voice rule: clean, direct, no AI tells. NO em-dashes. Match the brand voice if obvious from the page.

**Headline** (max ~40 chars):
- If there's a compare-at price showing a $ discount: `Save $X on the <ProductName>` (use the integer dollar savings)
- If no discount: a benefit-led or identity-led hook based on the product's core message

**Body / message** (1-2 short sentences + URL):
- Open with the benefit or the line that defines the product
- End with the full product URL spelled out (Meta sometimes strips the link card, the URL in body is the fallback)

**Description** (1 short line under the image):
- Reinforces premium / shipping / origin without overpromising

**CTA**: `SHOP_NOW`

Show the user the drafted copy IN CHAT and ask them to confirm or tweak before continuing. This is the one moment that benefits from a human eye.

### Step 4 — compute the tag name

Use the format: `[Wk<ISO> N/?] PPE | <ConceptName> | L1-UNA`

- `Wk<ISO>` = current ISO week number (compute it from today's date)
- `N` = which PPE slot this is in the week (count existing PPEs for this account with `[Wk<ISO>` in the name; this one is N+1)
- `?` = leave as `?` if user hasn't said how many they plan this week; otherwise use that number
- `ConceptName` = short PascalCase tag derived from the product (e.g. WeThePeople1776, RepublicTee)
- `L1-UNA` = Eugene Schwartz awareness level "Unaware" — the default for a fresh PPE test on cold traffic

Use the SAME name for the campaign + adset + the ad (append ` | v1` for the ad).

### Step 5 — create campaign

Call `ads_create_campaign`:
```
ad_account_id: <account>
campaign_name: <the tag>
objective: OUTCOME_ENGAGEMENT
buying_type: AUCTION
special_ad_categories: []
```

Do NOT set `campaign_daily_budget` or `campaign_lifetime_budget`. Budget lives on the adset (ABO).

Capture the returned `campaign_id`.

### Step 6 — create adset

Compute end_time = now + 48 hours, ISO 8601 with the user's timezone (e.g. `2026-06-25T20:00:00+0700`).

Build the targeting JSON. Default shape:
```json
{
  "age_min": <user age min or 18>,
  "age_max": <user age max or 65>,
  "genders": <[1] male, [2] female, or omit for all>,
  "flexible_spec": [{"interests": [{"id": "<verified_interest_id>"}]}],
  "geo_locations": {"countries": ["<country>"], "location_types": ["home", "recent"]},
  "targeting_automation": {"advantage_audience": 0},
  "publisher_platforms": ["facebook"],
  "facebook_positions": ["feed", "profile_feed"],
  "device_platforms": ["mobile", "desktop"]
}
```

**Interest IDs**: NEVER invent. If the user named an interest by name (e.g. "Patriotism"), look it up via the Meta search endpoint or use a known ID. If you can't verify it, drop interests and run broad geo-only.

Call `ads_create_ad_set`:
```
ad_account_id: <account>
campaign_id: <from step 5>
ad_set_name: <the tag>
optimization_goal: POST_ENGAGEMENT
billing_event: IMPRESSIONS
lifetime_budget: 1000
end_time: <ISO 8601>
destination_type: ON_POST
promoted_object: {"page_id": "<page>"}
targeting: <the JSON above as a string>
```

Capture the returned `ad_set_id`.

### Step 7 — create creative + ad

Call `ads_create_creative`:
```
ad_account_id: <account>
page_id: <page>
image_url: <hero image from step 2>
link_url: <product URL>
headline: <from step 3>
message: <body from step 3, with URL appended>
description: <from step 3>
call_to_action_type: SHOP_NOW
name: <the tag + " | v1">
```

Capture the returned `creative_id`.

Then call `ads_create_ad`:
```
ad_account_id: <account>
ad_set_id: <from step 6>
ad_name: <the tag + " | v1">
creative: {"creative_id": "<from above>"}
```

Capture the returned `ad_id`.

### Step 8 — activate (or stay paused)

If the user said activate (default), call `ads_activate_entity` for the campaign, ad_set, and ad in parallel. All three must be ACTIVE for delivery.

If the user said draft only, skip activation.

### Step 9 — confirm and link

Reply with:
- The status of each layer (ACTIVE or PAUSED)
- The Ads Manager link: `https://adsmanager.facebook.com/adsmanager/manage/campaigns?act=<account>&selected_campaign_ids=<campaign_id>`
- A reminder that the creative may take 5-30 min to render in the manager preview while Meta reviews it
- The Meta-enforced $10 hard stop (so they know it can't run away)

## Sanity checks (before activating)

- If lifetime_budget < the ad account's `min_daily_budget_cents` × 2 (some currencies have higher floors), warn the user and bump to the floor
- If targeting audience is &lt; 500k, mention it (small audiences take longer to deliver)
- If the image URL returns a 404 on a quick HEAD check, stop and tell the user

## What this skill does NOT do

- Does NOT build SALES / OUTCOME_SALES campaigns — those use a different structure (1 CBO + 4 audience ad sets)
- Does NOT use Instagram, Reels, or Stories placements
- Does NOT set up a kill-switch — the $10 lifetime cap IS the kill-switch
- Does NOT touch existing campaigns
- Does NOT generate creative imagery — uses the product page hero image directly

## Hard rules

- NO em-dashes in any output text
- NEVER invent interest IDs — verify or drop to broad
- NEVER use Advantage+ Audience on a PPE test — it kills the signal
- NEVER skip `destination_type: ON_POST` — it's the field that unlocks POST_ENGAGEMENT + page_id
- NEVER silently default the audience — always ask the user for country, age range, gender, and interests by name. Different store = different buyer
- ALWAYS confirm ad copy with the user before creating the creative
- ALWAYS leave PAUSED if user says draft / don't activate
