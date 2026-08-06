# Pricing & Funnel Skill: Installation

This one is knowledge and procedures only - no servers, no API keys. Two minutes.

## 1. Install the skill

Easiest route: paste this prompt into Claude Code (adjust the zip location if yours is elsewhere):

> Install a Claude Code skill for me. The file pricing-funnel-skill.zip is in my Downloads folder. Unzip it, then place the contents so that the file `~/.claude/skills/pricing-funnel/SKILL.md` exists at exactly that path. Watch out for double-nesting: if unzipping created a `pricing-funnel-skill` folder, its CONTENTS go into `~/.claude/skills/pricing-funnel/`, not the folder itself. When done, list `~/.claude/skills/pricing-funnel/` and confirm SKILL.md and INSTALL.md are present.

Manual route: unzip and copy the contents to `~/.claude/skills/pricing-funnel/` so `~/.claude/skills/pricing-funnel/SKILL.md` exists.

Then **restart Claude Code** (the skill list is read at startup).

## 2. Verify the connections it relies on

- Ask Claude "what's my Shopify store name?" - it should answer with your store. If not, add the Shopify connector and sign in.
- Ask Claude to "list my Lovable projects" - it should see the storefront project. If not, add the Lovable connector.

## 3. Test it

Say: **"Using the pricing-funnel skill, run the verification matrix."** Claude should walk the test checkouts (1 tee at $29.99, 2 at $54.98, 3 at $74.97, a bundle pair at $59.98) and report the totals. If those numbers come back right, everything is wired.

Use the skill any time you touch prices, discounts, or bundle pages - and especially before and after launching a new product.
