# retirementshirts.com — Claude Memory

## Store
- Shopify store: retirementshirts.com
- Lovable project ID: `658770c2-63e7-43c8-b043-f54f88f76e21`
- remove.bg MCP worker: `https://removebg-mcp.jordan-b59.workers.dev/mcp`

## Pricing (all 17 published products)
- Every variant: **price $39.99 / compareAtPrice $49.99**
- Last verified clean: 2026-08-05 (863 variants, 17 products)

## Discount Codes

| Code | Type | Value | Min Qty | Stacks | Status |
|---|---|---|---|---|---|
| SAVE10 | % | 25% off | None | No | ACTIVE |
| SAVE25 | Fixed | $25.00 off | 2 items | No | ACTIVE |
| SAVE45 | Fixed | $45.00 off | 3 items | No | ACTIVE |
| BUNDLE25 | % | 25% off | 2 items | No | ACTIVE — used by bundle pages |
| SAVE15 | % | 15% off | 2 | — | EXPIRED (superseded) |
| SAVE20 | % | 20% off | 3 | — | EXPIRED (superseded) |
| SUBSCRIBED10 | % | 10% off | None | No | ACTIVE — newsletter code |

## Checkout Ladder (what the site sends at checkout)
| Qty | Code | Cart | Off | Total |
|---|---|---|---|---|
| 1 | SAVE10 | $39.99 | −$10.00 | $29.99 |
| 2 | SAVE25 | $79.98 | −$25.00 | $54.98 |
| 3 | SAVE45 | $119.97 | −$45.00 | $74.97 |
| 2 (bundle page) | BUNDLE25 | $79.98 | −$19.99 | $59.99 |

## Pipeline
Higgsfield (gpt_image_2 model) → remove.bg MCP → Printify MCP → Shopify MCP → Meta PPE

## Notes
- BUNDLE25 gives 25% = $19.99 off two tees (not exactly $20 — Shopify rounds). Switch to fixed $20 if exact amount matters.
- Higgsfield: use `gpt_image_2` model, NOT `nano_banana_pro` (produces artifacts/lines)
- No automatic discounts exist on the store
