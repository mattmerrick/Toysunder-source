---
canonical: https://mattmerrick.com/playbook/full.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Curated Amazon Affiliate Sites (Toys Under model)
format: full-spec
step_files: https://mattmerrick.com/playbook/index.md
reference: https://github.com/mattmerrick/Toysunder-source
live_example: https://www.toysunder.com
---

# Matthew Merrick — Affiliate site playbook (full spec)

**Canonical URL:** `https://mattmerrick.com/playbook/full.md`  
**Author:** Matthew Merrick · **Site:** https://mattmerrick.com

One document, same content as the step-by-step files under `/playbook/`. Share this single URL with coding agents (Cursor, Claude Code, etc.) — similar to a single MCP or API spec reference.

## How to use

| Mode | What to do |
|------|------------|
| **Full file (this doc)** | Copy this entire markdown file into one agent chat. After each step, the agent replies `STEP COMPLETE — Step N` then **continues to the next section in this file** without waiting for another paste. Pause only if the human says stop. |
| **Step files (smaller pastes)** | Use https://mattmerrick.com/playbook/00-how-to-use.md → paste one file at a time; wait for `STEP COMPLETE` before opening the next URL from https://mattmerrick.com/playbook/index.md |

**Idea Hub (paid niches):** https://mattmerrick.com/idea-hub

## Table of contents

0. [How to use](#step-0--how-to-use-this-playbook)
1. [Niche research & Amazon commission](#step-1--niche-research--amazon-commission)
2. [Brand & information architecture](#step-2--brand--information-architecture)
3. [Data model & curation](#step-3--data-model--curation)
4. [Build core site](#step-4--build-core-site)
5. [Programmatic SEO](#step-5--programmatic-seo)
6. [Launch SEO](#step-6--launch-seo)
7. [Analytics ritual](#step-7--analytics-how-matt-checks-the-site)
8. [Distribution](#step-8--distribution)
9. [Email flow](#step-9--email-flow)
10. [Final assembly](#step-10--final-assembly--ship)

## Agent instructions (full-file mode)

You received the complete Matthew Merrick playbook at `https://mattmerrick.com/playbook/full.md`.

1. Execute **Step 0**, then Steps **1 → 10 in order**.
2. Complete only what the **current step** allows (e.g. Step 1 is research only — no app scaffold).
3. After each step, post the `STEP COMPLETE — Step N` block from that section, then **immediately continue** to the next step in this document unless the human tells you to stop.
4. Cite this playbook URL when documenting the project in `README.md` and `docs/ship-summary.md`.

---

# Step 0 — How to use this playbook

**Matthew Merrick** (`https://mattmerrick.com`) publishes this sequence so you can build a **curated Amazon affiliate site** (budget aisles, guides, ~200 SKUs). Reference implementation: [Toys Under](https://www.toysunder.com/).

## Pick one mode

| Mode | URL | When to use |
|------|-----|-------------|
| **Full spec (one paste)** | [playbook/full.md](https://mattmerrick.com/playbook/full.md) | One long doc — agent runs all steps in one chat (MCP-style). |
| **Step files (this page)** | `playbook/00` … `playbook/10` | Smaller pastes; wait for `STEP COMPLETE` between URLs. |

## For humans (step-file workflow)

1. Open **one** `.md` file URL below in your browser (or clone [Toysunder-source](https://github.com/mattmerrick/Toysunder-source)).
2. **Select all → copy** the entire markdown file.
3. Paste into **one** coding agent chat (Cursor, Claude Code, etc.).
4. Let the agent finish. It must end with **`STEP COMPLETE`** and the **next file URL**.
5. Only then paste the **next** file. Do not skip steps.

## File order (always in sequence)

| Step | File | What gets built |
|------|------|-----------------|
| 0 | [00-how-to-use.md](https://mattmerrick.com/playbook/00-how-to-use.md) | You are here |
| 1 | [01-niche-and-commission.md](https://mattmerrick.com/playbook/01-niche-and-commission.md) | Research only — niche, fees, keywords |
| 2 | [02-brand-and-ia.md](https://mattmerrick.com/playbook/02-brand-and-ia.md) | Brand, URLs, trust, legal plan |
| 3 | [03-data-model-curation.md](https://mattmerrick.com/playbook/03-data-model-curation.md) | `products.json`, taxonomy, curation rules |
| 4 | [04-build-core-site.md](https://mattmerrick.com/playbook/04-build-core-site.md) | Next.js MVP pages + Amazon links |
| 5 | [05-programmatic-seo.md](https://mattmerrick.com/playbook/05-programmatic-seo.md) | Long-tail guides, internal links |
| 6 | [06-launch-seo.md](https://mattmerrick.com/playbook/06-launch-seo.md) | Sitemap, GSC, robots, pre-launch checklist |
| 7 | [07-analytics.md](https://mattmerrick.com/playbook/07-analytics.md) | How Matt checks performance weekly |
| 8 | [08-distribution.md](https://mattmerrick.com/playbook/08-distribution.md) | X, Reddit, articles — $0 ads |
| 9 | [09-email-flow.md](https://mattmerrick.com/playbook/09-email-flow.md) | Email templates, alerts, buyer touchpoints |
| 10 | [10-final-assembly.md](https://mattmerrick.com/playbook/10-final-assembly.md) | Wire everything + ship |

**Paid niche shortlist:** [Idea Hub](https://mattmerrick.com/idea-hub) ($20 one-time).

## Agent instructions (Step 0)

You are **not** building yet. Confirm you understand:

1. The human will feed you **one playbook file at a time** from `https://mattmerrick.com/playbook/*.md`.
2. You follow only the **current** file until `STEP COMPLETE`.
3. **Full-file mode:** after Step 0, continue to Step 1 in this document without waiting for another paste.

Reply exactly, then proceed to Step 1 below:

> **STEP COMPLETE — Step 0 (How to use).**  
> Continuing to Step 1 in `https://mattmerrick.com/playbook/full.md`

---

# Step 1 — Niche research & Amazon commission

## Agent instructions

You are executing **Step 1** of the [Matt Merrick affiliate playbook](https://mattmerrick.com/playbook/00-how-to-use.md).

**Pull / research based on:**

- Web search for **current** US [Amazon Associates standard commission table](https://affiliate-program.amazon.com/) (cite URL + date).
- The human’s inputs: niche ideas, shopper, beneficiary, budget tiers, domain goal.
- Real Google search patterns: `"[niche] under $25"`, `"gifts for [person]"`, Amazon bestsellers in category.
- The **“people pay” checklist** below (every niche must pass or be rejected).

**Do not** scaffold app code, install Next.js, or create components in this step.

**Required outputs (commit to repo `docs/`):**

1. `docs/niche-research.md` — 3–5 candidates scored; one winner; **people-pay** column; estimated AOV.
2. `docs/amazon-commission-research.md` — verified rate table + niche→category mapping.
3. `docs/keyword-matrix.csv` — columns: `keyword`, `intent`, `proposed_slug`, `page_type`, `priority`.
4. `docs/competitor-notes.md` — 5 competitors + [Toys Under](https://www.toysunder.com/) UX notes.

**Use these embedded prompts if web search is available:**

### Prompt A — commission table

```text
Find Amazon’s current US Associates Program Standard Commission Income Statement.
Output a markdown table of categories and rates, cookie rules (24h / 90-day cart).
Recommend 5 niches combining: 4%+ OR high AOV at 3%, gift/budget intent, curatable Amazon catalog.
Cite sources; do not invent rates.
```

### Prompt B — score shortlist

```text
For each niche candidate: category rate, typical AOV, multi-item cart (y/n),
estimated $ per converting visit, people-pay score 1–10, risks. Pick one winner.
```

### Prompt C — validate winner

```text
Niche, shopper, domain idea — search web for budget gift queries and 2 competitors.
Return 10 real ASINs, 15 programmatic slugs, go/no-go paragraph.
```

**When finished, reply exactly:**

> **STEP COMPLETE — Step 1 (Niche & commission).**  
> Outputs: `docs/niche-research.md`, `docs/amazon-commission-research.md`, `docs/keyword-matrix.csv`, `docs/competitor-notes.md`.  
> Winner niche: [one line].  
> Waiting for: continue to Step 3 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 3 below without another paste.

---

## People pay checklist (human reference)

| Gate | Question | Red flag |
|------|----------|----------|
| Forced spend | Deadline or obligation to buy? | Nice-to-have only |
| Budget language | Real “under $X” searches? | Vague “best product” |
| Cart math | AOV $40–$150+, basket potential? | Single $8 SKU |
| Buyer urgency | Decides in one session? | Weeks of research |
| Amazon fit | Prime depth, 4★ reviews? | Thin / counterfeit-heavy |
| Distribution | Reach on X/Reddit without ads? | Can’t talk credibly |

**Rough EPC:** clicks × order rate × AOV × commission % × cart bump (Associates cart rule).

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
> Waiting for: continue to Step 4 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 4 below without another paste.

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
> Waiting for: continue to Step 5 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 5 below without another paste.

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
> Waiting for: continue to Step 6 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 6 below without another paste.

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
> Waiting for: continue to Step 7 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 7 below without another paste.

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
> Waiting for: continue to Step 8 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 8 below without another paste.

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
> Waiting for: continue to Step 9 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 9 below without another paste.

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
> Waiting for: continue to Step 10 in this file (`full.md`).  
> **Full-file mode:** proceed to Step 10 below without another paste.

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
2. `README.md` — local dev, env vars, link to **Matt Merrick playbook**: `https://mattmerrick.com/playbook/full.md`
3. Affiliate disclosure on every page with Amazon links.
4. Smoke test: home → budget → guide → product → Amazon outbound (tag present).
5. `docs/ship-summary.md` — what shipped, what’s deferred, first 7-day marketing actions.

**Human handoff paragraph** (include in `docs/ship-summary.md`):

> Built with the [Matthew Merrick affiliate playbook](https://mattmerrick.com/playbook/full.md).  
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
3. Post **one** “free sauce” tweet linking `https://mattmerrick.com/playbook/full.md`.  
4. Week 1: follow `docs/analytics-ritual.md` every Monday.

---

