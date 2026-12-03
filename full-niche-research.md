---
canonical: https://mattmerrick.com/playbook/full-niche-research.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Profitable niche + subcategory research (Idea Hub)
idea_hub: https://mattmerrick.com/idea-hub
data_file: niche-opportunities-200.json
next_prompt: https://mattmerrick.com/playbook/full-site-setup.md
format: full-spec
---

# Matthew Merrick — Niche research agent (full download)

**Canonical URL:** `https://mattmerrick.com/playbook/full-niche-research.md`  
**Human:** Copy this **entire file** into Cursor, Claude Code, or your IDE agent.

If you bought **[Idea Hub](https://mattmerrick.com/idea-hub)** ($20), also attach `niche-opportunities-200.json` from your purchase email. That file is **not** public on the web — only this prompt is.

## What the agent must do

1. **Verify Amazon money** — pull the current US [Associates commission schedule](https://affiliate-program.amazon.com/) (cite URL + date). Map each candidate to an Amazon **product category** and **rate**. Do not invent percentages.

2. **Find profitable niches** — niches where people **pay** (gift obligation, “under $X” search language, basket-friendly AOV $40–$150+, credibly reachable on Pinterest/X/Reddit without paid ads). Reject thin catalogs and 0%-category traps.

3. **Build a subcategory tree** — from one **winner** vertical, define:
   - **L1** — site niche (e.g. “board games for families”)
   - **L2** — catalog subjects (party games, cooperative, travel size…)
   - **L3** — shopper segments (age, occasion, persona)
   - **L4** — budget tiers ($10 / $25 / $50 / $100 / $150)
   - **L5** — programmatic combos only where ≥3 real SKUs exist

4. **Use Idea Hub rows (if attached)** — for each JSON row the human cares about, re-score with live web data; merge duplicates; shortlist **3–5** finalists; pick **one winner** with a one-paragraph “why this pays.”

5. **No app code** in this prompt — research and `docs/` + `data/taxonomy.json` only.

## Agent instructions (start)

You are running the [Matthew Merrick](https://mattmerrick.com) **niche research** prompt at `https://mattmerrick.com/playbook/full-niche-research.md`.

**Inputs:**

| Input | Source |
|-------|--------|
| Idea Hub JSON | Human attachment `niche-opportunities-200.json` (optional) |
| Human notes | Domain idea, audience, geo (default US) |
| Web search | Commission table, SERP samples, 2 competitors |

**Pull / research based on:**

- Attached JSON `opportunities[]` fields: `catalog_subject`, `shopper_persona`, `amazon_category`, `commission_pct_typical`, `budget_search_hook`, `people_pay_score`, `distribution_angle`
- Live search: `"[subject] gifts under $25"`, `"best [subject] for [persona]"`, Amazon bestseller depth
- **People pay** gates: forced spend, budget language, cart math, Amazon fit, your distribution

**Required outputs (commit to repo):**

1. `docs/niche-research.md` — finalists table + **winner** + people-pay rationale + estimated EPC (rough).
2. `docs/amazon-commission-research.md` — verified rate table + winner→category mapping.
3. `data/taxonomy.json` — structured tree:

```json
{
  "siteName": "",
  "winnerNiche": "",
  "budgetTiers": [10, 25, 50, 100, 150],
  "categories": [
    {
      "id": "party-games",
      "label": "Party games",
      "subcategories": [
        { "id": "family", "label": "Family", "audiences": ["parents", "game night"] }
      ]
    }
  ],
  "programmaticRules": {
    "minProductsPerCombo": 3,
    "slugPattern": "[subject]-under-[tier]-for-[audience]"
  }
}
```

4. `docs/keyword-matrix.csv` — columns: `keyword`, `intent`, `parent_category`, `subcategory`, `proposed_slug`, `page_type`, `priority`
5. `docs/competitor-notes.md` — 5 sites + what to copy/avoid from [Toys Under](https://www.toysunder.com/)

**Embedded research prompts (run with web search):**

### Commission + category fit

```text
Verify Amazon US Associates standard rates today. Map [WINNER NICHE] to the best-matching
fee category. Note cookie + 90-day cart rule. Output go/no-go on commission math at $50 AOV.
```

### Subcategory expansion

```text
For niche [WINNER], list 6–10 catalog subcategories a curated "[Brand]Under" site would use.
For each subcategory: 3 example ASINs, typical price band, gift vs self-purchase intent.
```

### Programmatic intersection audit

```text
From budget tiers [10,25,50,100] × top audiences, list 20 slug candidates.
Mark each: HIGH / MED / LOW priority based on search language + SKU depth. Drop LOW if <3 ASINs.
```

**When finished, reply exactly:**

> **STEP COMPLETE — Niche research (`full-niche-research.md`).**  
> Winner: **[one line]**.  
> Outputs: `docs/niche-research.md`, `docs/amazon-commission-research.md`, `data/taxonomy.json`, `docs/keyword-matrix.csv`, `docs/competitor-notes.md`.  
> Human: paste **`https://mattmerrick.com/playbook/full-site-setup.md`** to build the site (or Step 2 brand prompt if chunking).

---

## People pay checklist

| Gate | Pass? |
|------|--------|
| Forced spend or deadline to buy? | |
| Real “under $X” / gift queries? | |
| Multi-item cart plausible? | |
| Decides in one session from your page? | |
| Amazon catalog depth + reviews? | |
| You can distribute without ads? | |

## After this prompt

| Next | URL |
|------|-----|
| Build site | https://mattmerrick.com/playbook/full-site-setup.md |
| Pinterest | https://mattmerrick.com/playbook/full-pinterest-rss.md |
| Admin | https://mattmerrick.com/playbook/full-admin-panel.md |

**Idea Hub purchase:** https://mattmerrick.com/idea-hub