---
name: pricing-funnel
description: The pricing, discount, and funnel-page operating system for retirementshirts.com (Shopify + the Lovable storefront). Use for ANY task touching prices, discount codes, bundle pages, the tier widget, or the price display on the site - launching products, changing prices, adding bundle pages, debugging wrong prices, creating or editing discounts. The numbers and rules in here are LOCKED; do not substitute sensible defaults.
---

# Pricing & Funnel System - retirementshirts.com

This store runs on a three-layer pricing system. Understanding it stops you from ever "fixing" the wrong layer:

1. **Shopify holds the RETAIL price** on every variant. This is the anchor everything derives from.
2. **The website (Lovable project "sell-shine-wiz", the retirementshirts.com storefront) derives every displayed price** from the live Shopify data. No displayed price is hand-typed anywhere in the site code.
3. **Discount codes carry every discount.** The site appends the right code to the checkout URL. Codes have minimum-quantity guards so the wrong order size can never catch the wrong discount.

**The golden rule: if a price looks wrong on the website, fix the Shopify variant or the discount code. Never edit a displayed number in the site code.**

## The locked numbers (as of Aug 2026)

Shopify base, EVERY variant of EVERY published tee: **price $39.99, compareAtPrice $49.99.** No exceptions, all colours, all sizes. A single variant left at another price makes that product's whole display go wrong (the site shows derived prices like $26.27, which looks broken to customers).

What the customer sees and pays:

| Surface | Displayed | Struck through | Saving shown | Checkout code | Pays |
|---|---|---|---|---|---|
| Single tee (grid card, PDP hero, 1-Tee tier) | $29.99 | $39.99 | Save $10 | SAVE10 | $29.99 |
| PDP tier: 2 Tees (same design) | $54.98 ($27.49/tee) | $79.98 | You save $25 | SAVE25 | $54.98 |
| PDP tier: 3+ Tees | $74.97 ($24.99/tee) | $119.97 | You save $45 | SAVE45 | $74.97 |
| Bundle funnel pages (two-design sets, /bundle/*) | $59.98 | $79.98 | Save $20 | BUNDLE25 | $59.98 |

Notes baked into these numbers:
- The single's $49.99 compareAt is NEVER displayed on singles. Singles show $29.99 vs $39.99 only.
- The ladder is cumulative: $10 saving per tee, plus an extra $5 at 2 tees, plus an extra $15 at 3. Per-tee price falls $2.50 per step ($29.99 / $27.49 / $24.99). That escalation is deliberate; do not flatten it and do not deepen it (deeper ladders like "2nd half price" and "3rd free" were explicitly rejected as too heavy).
- Bundle funnels stay at Save $20 exactly. They are a separate offer from the PDP tiers and do not need to match them.

## The discount code registry

These five codes must exist in Shopify at all times with EXACTLY these configs. All of them: applies to all products, NOT combinable with other product discounts, no end date, no usage limit.

| Code | Type | Value | Minimum | Used by |
|---|---|---|---|---|
| SAVE10 | Percentage | 25% | none | single-tee checkouts (PDP buy-now tier 1, 1-item cart checkouts) |
| SAVE25 | Fixed amount | $25.00 | 2 items | PDP 2-Tee tier |
| SAVE45 | Fixed amount | $45.00 | 3 items | PDP 3-Tee tier |
| BUNDLE25 | Percentage | 25% | 2 items | bundle funnel pages only |
| (retired) SAVE15, SAVE20 | - | - | - | deactivated, never re-enable |

Why the shapes matter:
- SAVE10 at 25% equals exactly $10 on one $39.99 tee. It has no minimum BECAUSE the single is meant to be discounted.
- SAVE25/SAVE45 are fixed amounts so the ladder totals land exactly on $54.98/$74.97 with no percentage rounding.
- The minimum-quantity guards are the safety net for Shopify's discount-in-session stickiness: once a customer touches a checkout URL carrying a code, Shopify remembers it for later checkouts in that session. Minimums make a remembered multi-item code harmless on the wrong order size.
- NEVER create an automatic discount on this store. Site-driven codes plus an automatic discount = double discounting.
- NEVER bake a discount into a variant price. The moment a variant price differs from $39.99 the derived displays break.

## How the website derives prices (Lovable project architecture)

The Lovable project is TanStack Start (SSR). The pricing brain lives in **`src/components/bundle-funnel/config.ts`** - the single source of truth:

- `getBundlePricing(retail)` - era detector and bundle maths. `retail >= 35` means the current era. (The old-era branch, 15%/SAVE15 style, only exists for safety if prices were ever reverted; you should never need it.)
- `getSingleTeeDisplay(retail, compareAt)` - the single-tee display: retail x 0.75 shown, retail struck. Used by the shop grid, homepage grid, and PDP hero.
- `getTierLadder(retail)` - the 2-tee and 3-tee tier maths and their codes, exactly the locked table above.
- `normalizeProduct(...)` - builds the funnel page product config (colours, sizesByColor, variantIds, priceMap and compareAtMap for the bundle display).

**If a price rule ever changes, change it in config.ts helpers only.** Nothing in a page or component may hardcode a dollar amount, a percentage, or a code name; components consume the helpers. If you find a hardcoded price anywhere in the site, that is a bug - route it through config.ts.

Where the helpers are consumed:
- `src/routes/shop.tsx` + `src/routes/index.tsx` - grid product cards.
- `src/routes/product.$handle.tsx` - PDP hero price, the "Pick your bundle & save" tier widget, and the buy-now checkout that appends SAVE10/SAVE25/SAVE45 by tier.
- `src/stores/cart-store.ts` - getCheckoutUrl appends SAVE10 when the cart totals exactly 1 item.
- `src/components/bundle-funnel/*` - the bundle funnel pages (hero, reviews wall, sticky CTA, builder dialog) and their checkout (cartCreate, then redirect with `channel=online_store` and `discount=BUNDLE25`).

## Bundle funnel pages - anatomy and how to add one

Every two-design set gets a funnel page at `/bundle/<slug>`. They all share the same architecture (the grandma-grandpa page is the reference implementation - clone its route file):

1. Route file `src/routes/bundle.<slug>.tsx`: two product handles, a `queryOptions` fetching both, `normalizeProduct` on each, neutral meta ("| Bundle & Save |" pattern - never bake a discount claim into meta), renders `BundleFunnelPage` with a content config.
2. Content config (in `src/components/bundle-funnel/content/`): page h1, description HTML (offer sentence is GENERATED from the pricing helpers, not written by hand), dialog header, step labels and captions, per-step `defaultColor`, review count, and 8 page-specific reviews in the established tone (gift-giver stories, spouse stories, fit/print/wash comments; vary the review counts across pages so they don't all match).
3. Hero pair-shot asset imported from `src/assets/bundles/`.
4. Builder dialog UX rules (locked, do not regress):
   - Colour first: colour selection starts EMPTY on every step, size grid sits dimmed (opacity-30, pointer-events-none) until a colour is picked. `defaultColor` drives the PREVIEW IMAGE only, never the selection.
   - Full-screen on mobile via the raw Radix DialogPrimitive composition (inset-0 on mobile, centered on sm+). Never swap back to the stock shadcn DialogContent wrapper - its baked-in translate breaks mobile.
   - Review step: shirt cards in a 2-column grid at ALL widths (2 side by side; 3 = 2+1; 4 = 2x2), min-w-0 on cards so nothing overflows a 375px phone.
   - The giant discount block (big red -% and Save $) sits directly above Go to Checkout, and any banner savings figure computes from the same shared helper as the review step - one source, never two.
   - Checkout: one cartCreate with both lines, redirect with `channel=online_store&discount=BUNDLE25`.
5. If two funnel pages would sell the SAME two products, keep one page and make the other route a redirect - never two live duplicates.
6. Performance rules (locked): QueryClient defaults staleTime 5min / gcTime 30min / refetchOnWindowFocus false; every Shopify CDN image goes through `optimizedImageUrl(url, width)`; slim queries for review widgets.

After editing the Lovable project, always deploy (publish) - edits are not live until deployed - and verify on the live domain, not just the preview.

## Launching a new product (pricing side)

1. Create/publish the product with EVERY variant at price $39.99, compareAtPrice $49.99 (Printify seeds price at create-time; compareAt is set Shopify-side after publish - it never pushes from Printify).
2. Query the variants back and confirm ALL of them stuck at $39.99/$49.99 - don't assume.
3. Check the live site: the product card and PDP must show $29.99 with $39.99 struck. If they show anything else, a variant escaped step 1.
4. No site code changes are needed for pricing - it derives automatically.
5. If the product will get a bundle funnel page, follow the funnel checklist above.

## Changing prices (rare - confirm with the owner first)

1. Change every variant in Shopify (all products, all variants - partial sweeps produce broken-looking derived prices).
2. If the RATIOS change (the 25% single discount, the $25/$45 ladder, the bundle 25%), update the helpers in config.ts AND the discount codes in Shopify to match, in this order: create the new codes first, then update config.ts and deploy, then deactivate the old codes. That order means there is never a moment where the site sends a code that does not exist.
3. Run the full verification matrix below before calling it done.

## Verification matrix (run after ANY pricing or discount change)

Real test checkouts, not assumptions:

1. 1 tee from a PDP: checkout shows $39.99 with SAVE10 taking off $10.00 = $29.99.
2. 2 tees via the PDP tier picker: $79.98 with SAVE25 = $54.98.
3. 3 tees via the tier picker: $119.97 with SAVE45 = $74.97.
4. A bundle funnel pair: $79.98 with BUNDLE25 = $59.98.
5. Anti-stacking: on any of the above, try typing a second code - it must be rejected or replace, never stack.
6. Session-stickiness: visit a bundle checkout (code attaches), abandon, buy 1 tee - it must get SAVE10's $29.99, not a multi-item code.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Grid card shows a weird price like $26.27 or $35.02 | One or more variants on that product are not $39.99 | Reprice ALL variants of that product in Shopify |
| A product shows $34.99 with old-style display | Its min variant price is under $35, so the era detector fell back to the legacy branch | Reprice the variants to $39.99 |
| Displayed price right, checkout charges full price | The discount code is missing, misconfigured, or its minimum is wrong | Recreate the code exactly per the registry table |
| Discount applying to the wrong order size | A code is missing its minimum-quantity requirement | Edit the code, add the minimum |
| Two discounts on one checkout | An automatic discount exists, or codes were made combinable | Deactivate the automatic discount / turn off combinability |
| Site edit not visible on retirementshirts.com | Lovable edit not deployed | Publish/deploy the project, then re-check the live domain |
