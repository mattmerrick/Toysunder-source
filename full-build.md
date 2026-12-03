---
canonical: https://mattmerrick.com/playbook/full-build.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Build full curated Amazon affiliate site (research → ship)
format: one-paste-full-spec
idea_hub: https://mattmerrick.com/idea-hub
reference: https://github.com/mattmerrick/Toysunder-source
live_example: https://www.toysunder.com
---

# Matthew Merrick — Build the full affiliate site (one prompt)

**Canonical URL:** `https://mattmerrick.com/playbook/full-build.md`  
**Human:** Copy this **entire file** into Cursor, Claude Code, or your IDE. One chat: **research profitable niches + subcategories → build → SEO → analytics → ship.**

Optional: attach **Idea Hub** file `niche-opportunities-200.json` (from [mattmerrick.com/idea-hub](https://mattmerrick.com/idea-hub) purchase).

## Agent instructions (single session)

You received the complete playbook at `https://mattmerrick.com/playbook/full-build.md`.

1. Run **Steps 1 → 10** in order in **one session**.
2. **Step 1** is research only (no Next.js). Step 1 must produce `data/taxonomy.json` with **subcategories** before any scaffold.
3. After each step, post `STEP COMPLETE — Step N`, then **continue immediately** unless the human says stop.
4. Reference site: [Toys Under](https://www.toysunder.com/). Cite this URL in `README.md`.

| Step | Phase |
|------|--------|
| 1 | Niche, commission, subcategories, taxonomy |
| 2 | Brand & IA |
| 3 | Data & curation (30+ ASINs) |
| 4 | Next.js MVP |
| 5 | Programmatic SEO |
| 6 | Launch SEO |
| 7 | Analytics ritual |
| 8 | Distribution (X/Reddit) |
| 9 | Email flow |
| 10 | Final assembly |

**Optional later (not in this prompt):** Pinterest/RSS and admin — see `full-pinterest-rss.md` and `full-admin-panel.md`.

---

# Step 1 — Profitable niche, commission & subcategories

You are executing **Step 1** of `https://mattmerrick.com/playbook/full-build.md` (one-paste full build).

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

> **STEP COMPLETE — Step 1 (Niche, commission & subcategories).**  
> Winner: **[one line]**.  
> Outputs: `docs/niche-research.md`, `docs/amazon-commission-research.md`, `data/taxonomy.json`, `docs/keyword-matrix.csv`, `docs/competitor-notes.md`.  
> **Continue to Step 2 below** (full.md one-paste mode).

---

# Step 2 — Brand, positioning & information architecture

## Agent instructions

**Prerequisites:** Step 1 docs exist; use the **winning niche** from `docs/niche-research.md`.

**Pull / decide based on:**

- Winner niche, shopper, beneficiary from research.
- `[Category]Under` naming pattern when it fits (e.g. GearUnder, CraftUnder).
- Toys Under URL topology (budget aisles, guides, product slugs).

**Do not** import 200 products yet. No programmatic page generation yet.

**Required outputs:**

1. `docs/brand.md` — name, one-line positioning, trust pillars, tone.
2. `docs/information-architecture.md` — route table, slug conventions, sitemap priorities.
3. `docs/legal-plan.md` — `/about`, `/disclosure`, `/privacy`, `/contact` copy outlines.

**Positioning template:**

> **[Thing] [audience] love. [Constraint shoppers care about].**

Example (Toys Under): *“Toys kids love. Prices parents love.”*

**URL topology (adapt segments to niche):**

| Route | Purpose |
|-------|---------|
| `/` | Home — hero, budget aisles, search, trust |
| `/{budget}` | Budget aisle |
| `/guides` | Pillar index |
| `/guides/{slug}` | Editorial + programmatic guides |
| `/products/{slug}` or `/[segment]/{slug}` | Single curated item |
| `/deals` | Optional spotlight |

**When finished:**

> **STEP COMPLETE — Step 2 (Brand & IA).**  
> Outputs: `docs/brand.md`, `docs/information-architecture.md`, `docs/legal-plan.md`.  
> **Continue to Step 3 below** (full.md one-paste mode).

---

# Step 3 — Data model & curation workflow

## Agent instructions

**Pull based on:** `docs/information-architecture.md`, winner niche, budget tiers from Step 1.

**Do not** build full UI yet. Focus on data + curation process.

**Required outputs:**

1. `data/taxonomy.json` — categories, audiences, budget tiers.
2. `data/products.json` — **minimum 30 real ASINs** with full schema (see below).
3. `docs/curation.md` — how to vet, veto list rules, import commands.
4. `data/guides/` — at least **2** pillar guide markdown/MDX stubs with outlines.

**Product schema (TypeScript reference):**

```ts
{
  id, slug, asin, title, category, audiences[], budgetTier: number,
  ratingMin, blurb, whyWeLoveIt, tags[], featured: boolean, active: boolean
}
```

**Curation rules (non-negotiable):**

- Hand-approved only — no scrape-all-Amazon.
- No fake reviews or Amazon review text on-site.
- Blurb formula: specific use + social proof cue + why it fits budget/persona.

**Agent task:** add `scripts/import-asin.ts` or documented CLI: add ASIN → validate → append JSON.

**When finished:**

> **STEP COMPLETE — Step 3 (Data & curation).**  
> Outputs: `data/*`, `docs/curation.md`, 30+ products.  
> **Continue to Step 4 below** (full.md one-paste mode).

---

# Step 4 — Build core site (Next.js MVP)

## Agent instructions

**Prerequisites:** Steps 1–3 complete; `data/products.json` exists.

**Stack (default unless human overrides):** Next.js App Router, TypeScript, Tailwind, Vercel.

**Pull based on:** `docs/information-architecture.md`, `data/products.json`, `docs/brand.md`.

**Implement now:**

1. Scaffold Next.js app.
2. `lib/amazon.ts` — `AMAZON_ASSOCIATES_TAG` from env only.
3. Homepage per Section 4.1 (hero, today’s picks, budget aisles, search, trust).
4. One budget page `/{budget}`.
5. One pillar guide + one product page.
6. Affiliate disclosure in layout/footer.
7. Product CTA: “See today’s price on Amazon →” (`rel="nofollow sponsored"`).

**Do not** generate 500 programmatic pages yet.

**Required outputs:** runnable `npm run build`, `README.md` env table, `docs/walkthrough.md`.

**Env vars (document in README):**

- `AMAZON_ASSOCIATES_TAG`
- `NEXT_PUBLIC_SITE_URL`

**When finished:**

> **STEP COMPLETE — Step 4 (Core site).**  
> Demo routes: `/`, one budget, one guide, one product.  
> **Continue to Step 5 below** (full.md one-paste mode).

---

# Step 5 — Programmatic SEO (quality floor)

## Agent instructions

**Pull based on:** `docs/keyword-matrix.csv`, `data/taxonomy.json`, catalog filters.

**Generate routes only where each page has:**

- Unique intro (audience + budget pain)
- ≥3 matching products
- ≥2 FAQs unique to the intersection
- Internal links to adjacent budgets and pillar guides

**If a combo has &lt;3 products:** `noindex` or merge — no thin pages.

**Cap quality over quantity.** Start with **40** programmatic guides max for MVP.

**Required outputs:**

- `app/guides/[slug]/page.tsx` (or equivalent) driven by data/manifest.
- `data/programmatic-guides.json` listing slugs + filter criteria + intro templates.
- Updated internal linking on home + pillars.

**When finished:**

> **STEP COMPLETE — Step 5 (Programmatic SEO).**  
> Count of live programmatic URLs: [N].  
> **Continue to Step 6 below** (full.md one-paste mode).

---

# Step 6 — Launch & technical SEO

## Agent instructions

**Implement / verify:**

- [ ] `sitemap.ts` — home, aisles, guides, products (priorities: home 1.0, aisles 0.9, guides 0.7–0.9, products 0.6)
- [ ] `robots.ts` — allow public pages; disallow `/admin`, `/api/t` (tracking), admin APIs
- [ ] Legal pages live: disclosure, privacy, about, contact
- [ ] Google Search Console verification meta or DNS note in README
- [ ] Open Graph + favicon
- [ ] 404 page
- [ ] 150+ products **or** documented path to reach 150 before marketing push
- [ ] 8–12 pillar guides outlined (4+ fully written)

**Pre-launch checklist file:** `docs/launch-checklist.md` with checkboxes.

**When finished:**

> **STEP COMPLETE — Step 6 (Launch SEO).**  
> Outputs: sitemap, robots, `docs/launch-checklist.md`, legal routes.  
> **Continue to Step 7 below** (full.md one-paste mode).

---

# Step 7 — Analytics (how Matt checks the site)

## Agent instructions

**Wire analytics based on human preference (ask if unset):**

| Tool | Purpose |
|------|---------|
| **Plausible or Fathom** (preferred) | Privacy-friendly traffic, referrers, top pages |
| **Google Search Console** | Queries, impressions, indexing |
| **Amazon Associates reports** | Clicks, orders, earnings — source of truth for revenue |
| **UTM params** | `utm_source=twitter`, `reddit`, `medium` on shared links |

**Implement:**

1. Analytics script env-gated: `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` or GA ID.
2. `docs/analytics-ritual.md` — **Matt’s weekly 20-minute review:**
   - GSC: new queries worth a guide?
   - Site analytics: top landing pages, referrers
   - Associates: trailing 7d clicks/orders by tracking id
   - Note “what’s sending clicks” in one paragraph (for X posts)
3. Optional `/api/t` redirect tracker — if used, **robots disallow** and document in README.

**Do not** add invasive tracking or store PII.

**Required output:** `docs/analytics-ritual.md` + working analytics on staging/production.

**When finished:**

> **STEP COMPLETE — Step 7 (Analytics).**  
> Outputs: `docs/analytics-ritual.md`, analytics env documented.  
> **Continue to Step 8 below** (full.md one-paste mode).

---

# Step 8 — Distribution ($0 ad budget)

## Agent instructions

**Pull based on:** `docs/brand.md`, best-converting guide URL from analytics (or placeholder), [Matt’s X](https://x.com/mattmerrick16).

**Produce `docs/distribution.md` with:**

1. **Bio line** + pinned strategy.
2. **30-day calendar** — 1–2 X posts/day max; Reddit value posts; no link spam.
3. **Five tweet drafts** (launch, repo sauce, channel honesty, niche education, indie hacker reply).
4. **One X Article outline** (milestone or build story).
5. **10 subreddit / thread targets** with rules notes.
6. Link **playbook** in sauce tweets: `https://mattmerrick.com/playbook/00-how-to-use.md`

**Matt’s ranked channels (document):** Reddit & X highest → Medium → optional short video.

**Repo magnet:** `https://github.com/mattmerrick/Toysunder-source`

**When finished:**

> **STEP COMPLETE — Step 8 (Distribution).**  
> Output: `docs/distribution.md`.  
> **Continue to Step 9 below** (full.md one-paste mode).

---

# Step 9 — Email flow & operational touchpoints

## Agent instructions

**Pull based on:** site domain, niche, whether human uses Resend/Postmark (env `RESEND_API_KEY`).

**Document and optionally implement (MVP = docs + templates only):**

1. `docs/email-flow.md` covering:

   **A. Weekly operator email (to yourself)**  
   - Cron or calendar: export GSC + Plausible + Associates summary.  
   - Template: “What sent clicks this week” → feeds X post #3 from distribution doc.

   **B. Launch / outreach (optional list)**  
   - Single plain-text template pitching **one** guide URL (not homepage).  
   - CAN-SPAM: physical address line, opt-out if bulk.

   **C. Productized playbook (mattmerrick.com)**  
   - Idea Hub purchase confirmation email stub (human wires Stripe later).  
   - Deliver link: `https://mattmerrick.com/playbook/00-how-to-use.md`

   **D. Affiliate site visitors (optional)**  
   - No spam. If newsletter exists: double opt-in, quarterly “new guides” only.

2. `emails/weekly-digest.md` and `emails/launch-pitch.md` — copy-paste templates.

**Do not** auto-send bulk email without human review per message.

**When finished:**

> **STEP COMPLETE — Step 9 (Email flow).**  
> Outputs: `docs/email-flow.md`, `emails/*.md`.  
> Waiting for: `https://mattmerrick.com/playbook/10-final-assembly.md`  
> Human: paste Step 10 for final ship.

---

# Step 10 — Final assembly & ship

## Agent instructions

You have completed Steps 1–9. **Assemble and verify the full system.**

**Pull / merge based on ALL prior outputs:**

| Doc / data | Use |
|------------|-----|
| `docs/niche-research.md` | Confirm copy matches niche on live site |
| `docs/brand.md` | Hero, meta titles |
| `data/products.json` | Catalog integrity — no inactive featured items |
| `docs/launch-checklist.md` | Every item checked or explicitly deferred |
| `docs/analytics-ritual.md` | Analytics loads in production |
| `docs/distribution.md` | UTM links in share buttons optional |
| `docs/email-flow.md` | Templates in repo |
| `docs/curation.md` | README links curation workflow |

**Final engineering tasks:**

1. `npm run build` passes.
2. `README.md` — local dev, env vars, link to **Matt Merrick playbook**: `https://mattmerrick.com/playbook/full-build.md`
3. Affiliate disclosure on every page with Amazon links.
4. Smoke test: home → budget → guide → product → Amazon outbound (tag present).
5. `docs/ship-summary.md` — what shipped, what’s deferred, first 7-day marketing actions.

**Human handoff paragraph** (include in `docs/ship-summary.md`):

> Built with the [Matthew Merrick affiliate playbook](https://mattmerrick.com/playbook/full-build.md).  
> Live example: [toysunder.com](https://www.toysunder.com).  
> Open source reference: [Toysunder-source](https://github.com/mattmerrick/Toysunder-source).

**When finished:**

> **STEP COMPLETE — Step 10 (Final assembly). PLAYBOOK DONE.**  
> Ship summary: `docs/ship-summary.md`.  
> Site ready for: [production URL].  
> Human: run `docs/launch-checklist.md`, then execute `docs/distribution.md` day 1.

---

## Post-ship (human)

1. Submit sitemap in Google Search Console.  
2. Associates account: confirm tag live on outbound links.  
3. Post **one** “free sauce” tweet linking `https://mattmerrick.com/playbook/full-build.md`.  
4. Week 1: follow `docs/analytics-ritual.md` every Monday.

---

