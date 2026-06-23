# Launch PPE Test — Claude Skill

A Claude skill that launches a $5/day Facebook engagement test, capped at $10 lifetime, in 90 seconds. Run it on any product page and Claude builds the campaign, ad set, ad, and creative in your Meta ad account.

This is the cheapest signal you can buy on whether an ad creative + audience combo has legs. Run it on every new product before you commit serious money to a SALES campaign.

---

## What you need first

1. **Claude Code installed** on your computer ([claude.ai/code](https://claude.ai/code))
2. **A Facebook ad account** with a payment method on file
3. **A Facebook Page** linked to that ad account
4. **The official Meta Ads connector enabled** in Claude (instructions below — takes 60 seconds)

---

## Part 1 — Connect Facebook to Claude (one-time setup, 60 seconds)

1. Open Claude
2. Go to **Settings → Connectors → Browse** (or click **+ Add Connector**)
3. Find **Meta Ads** in the directory
4. Click **Connect**
5. A Facebook pop-up appears → log in → approve Pages + Ads Manager access
6. Done. You can now ask Claude things like "list my Facebook ad accounts" and it'll work

If you don't see Meta Ads in the directory, you may need to update Claude to the latest version.

---

## Part 2 — Install this skill (30 seconds)

### Option A — Mac / Linux

1. Unzip `launch-ppe-test.zip`
2. Move the unzipped `launch-ppe-test/` folder into `~/.claude/skills/`
3. Restart Claude Code (Ctrl+C in the terminal, then `claude` again)

In Terminal that's:
```
unzip ~/Downloads/launch-ppe-test.zip -d ~/.claude/skills/
```

### Option B — Windows

1. Unzip `launch-ppe-test.zip`
2. Open File Explorer and navigate to `C:\Users\<your-name>\.claude\skills\`
3. Drag the unzipped `launch-ppe-test\` folder in there
4. Restart Claude Code

### Verify it installed

Open Claude and type:
```
list my skills
```

You should see `launch-ppe-test` in the list.

---

## Part 3 — Use it

Type any of these into Claude:

- `launch a PPE for https://yourstore.com/products/your-product`
- `test this product on FB: <product URL>`
- `run a $10 engagement test for <product URL>`

Claude will ask you 4 questions about your audience:

1. **Country / geo** — where does your buyer live? (e.g. US, UK, US + CA, specific states)
2. **Age range** — min and max (e.g. 25-55)
3. **Gender** — all / women / men
4. **Interests** — name 1-3 things your buyer LIKES (e.g. "Yoga", "Patriotism", "BBQ"). Or say "broad" for no interest targeting.

Then Claude will show you the drafted ad copy and ask you to confirm or tweak it. Then it builds and (if you say go) activates the campaign.

90 seconds later you'll have a Facebook Ads Manager link with a live campaign that will spend exactly $10 over the next 48 hours.

---

## What you get

| Field | Value |
|---|---|
| Daily budget | ~$5/day (paced by Meta) |
| Lifetime cap | $10 (Meta-enforced hard stop, cannot run over) |
| Duration | 48 hours |
| Placement | Facebook Feed + Profile Feed only (no Instagram, no Reels, no Stories) |
| Objective | Engagement |
| Optimization | Post engagement at the cheapest cost |

---

## How to read the result after 48 hours

After the campaign closes, open Facebook Ads Manager and look at the **Cost Per Engagement (CPE)**. Same numbers work in any currency (cents, pence, whatever):

- **CPE ≤ 0.04** = WINNER. The audience is engaging cheap. Graduate this product to a SALES campaign.
- **CPE 0.04 to 0.07** = Inconclusive. Maybe refresh the creative and re-test.
- **CPE > 0.07** = LOSER. The audience isn't biting. Move on to the next product.

---

## What this skill will NOT do

- Won't run on Instagram, Reels, or Stories (Feed-only is intentional)
- Won't run SALES / conversion campaigns (different test, $20/day CBO × 4 audiences)
- Won't invent interest IDs (drops to broad geo if it can't verify what you named)
- Won't ever spend more than $10 per test (Meta-enforced cap)

---

## Troubleshooting

**"I can't see my ad in the Ads Manager preview"**
Meta reviews every new creative for 5-30 minutes. The campaign is live, the preview just hasn't rendered yet. Refresh in 15 min.

**"It says my ad account isn't queryable"**
The Ads MCP is in gradual rollout. Most accounts work; some don't yet. If your main account isn't in, try another, or wait a few weeks.

**"Claude can't find my product image"**
Check the product URL works in a browser. If the storefront is password-protected (a Shopify trial in preview mode), make the page public first.

**"How do I uninstall the skill?"**
Delete the `launch-ppe-test/` folder from `~/.claude/skills/` and restart Claude.

---

## Questions / feedback

If something breaks or you want a feature added, message me on WhatsApp: https://wa.me/message/V6CYDHE32EEYD1
