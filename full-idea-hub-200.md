---
canonical: https://mattmerrick.com/playbook/full-idea-hub-200.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Idea Hub — agent picks niche from 200, full Toys Under build
format: one-paste-full-spec
requires: niche-opportunities-200.json
human_readme: https://mattmerrick.com/playbook/README.md
live_example: https://www.toysunder.com
---

# Idea Hub — full build (agent picks your niche)

**Canonical URL:** `https://mattmerrick.com/playbook/full-idea-hub-200.md`  
**For:** [Idea Hub](https://mattmerrick.com/idea-hub) buyers — attach **`niche-opportunities-200.json`**. Claude / Cursor **chooses** the niche, subcategories, and builds through admin + RSS like Toys Under.

## Agent instructions (single session)

1. Human attaches `niche-opportunities-200.json` — **you** pick the winning niche (Steps 1–12).
2. After each step: `STEP COMPLETE — Step N`, then **continue**.
3. Match [toysunder.com](https://www.toysunder.com/) architecture + admin + `/feed.xml`.
4. Write **`README.md`** for the human with post-ship steps (see [playbook README](https://mattmerrick.com/playbook/README.md)).

| Step | Phase |
|------|--------|
| 1 | **Agent** scores 200 rows → picks winner + taxonomy |
| 2–9 | Same as standard playbook |
| 10 | Launch SEO |
| 11 | Admin panel |
| 12 | Pinterest RSS |
| 13 | Final assembly (labeled Step 10 in doc merge) |

---


# Step 1 — Agent picks the niche (Idea Hub 200)

## Agent instructions

**Required:** Human attached `niche-opportunities-200.json` from [Idea Hub](https://mattmerrick.com/idea-hub). If missing, **stop** and ask for the file.

You are running `https://mattmerrick.com/playbook/full-idea-hub-200.md`.

**The human does NOT pick the niche. You (the agent) do:**

1. Load all `opportunities[]` rows.
2. With **web search**, verify current Amazon US commission rates; re-score each row's `people_pay_score` using live data (forced spend, budget keywords, AOV, catalog depth on Amazon).
3. Shortlist top **10** by expected commission dollars (rate × AOV × cart potential), not SEO volume alone.
4. Pick **one winner** + **one backup**; explain in `docs/niche-research.md` why the human should trust your pick.
5. Build **`data/taxonomy.json`** with L1–L5 subcategories for the **winner** only (see full-niche research schema).
6. Output: `docs/niche-research.md`, `docs/amazon-commission-research.md`, `docs/keyword-matrix.csv`, `docs/competitor-notes.md`. **No Next.js yet.**

**When finished:**

> **STEP COMPLETE — Step 1 (Agent-chosen niche from Idea Hub 200).**  
> Winner: **[brand + niche one line]**. Backup: **[one line]**.  
> **Continue to Step 2 below.**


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
> **Continue to Step 3 below** (full-idea-hub-200.md one-paste mode).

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
> **Continue to Step 4 below** (full-idea-hub-200.md one-paste mode).

---

# Step 4 — Build core site (Next.js MVP)

## Agent instructions

**Prerequisites:** Steps 1–3 complete; `data/products.json` exists.

**Stack (default unless human overrides):** Next.js App Router, TypeScript, Tailwind, Vercel.

**Pull based on:** `docs/information-architecture.md`, `data/products.json`, `docs/brand.md`.


**Toys Under parity (non-negotiable for this prompt):**

- Home: hero, **Today's picks** (deterministic daily rotation), budget aisles $10–$150, search (Fuse.js MVP), trust strip
- Routes per `docs/information-architecture.md` — same **topology** as [toysunder.com](https://www.toysunder.com/)
- Product pages with unique blurbs; **no** scraped Amazon reviews
- Dynamic **Open Graph** images per guide/product (`opengraph-image` pattern)
- Optional `/deals` spotlight; `lib/amazon.ts` centralizes affiliate tag
- Scale toward **~200** curated SKUs (document path in README if launching with 30+ MVP)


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
> **Continue to Step 5 below** (full-idea-hub-200.md one-paste mode).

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
> **Continue to Step 6 below** (full-idea-hub-200.md one-paste mode).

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
> **Continue to Step 7 below** (full-idea-hub-200.md one-paste mode).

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
> **Continue to Step 8 below** (full-idea-hub-200.md one-paste mode).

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
> **Continue to Step 9 below** (full-idea-hub-200.md one-paste mode).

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


---

# Step 11 — Admin panel (Toys Under–style curation)

## Agent instructions

**Pull based on:** `data/products.json` schema from Step 3, existing Next.js app.

### What to build

1. **Routes**  
   - `/admin` — UI (noindex).  
   - `/api/admin/*` or server actions behind auth.

2. **Auth**  
   - Single admin password: `ADMIN_PASSWORD` (hash in env, httpOnly cookie).  
   - `robots.txt` / `robots.ts`: disallow `/admin`, `/api/admin`.

3. **Catalog CRUD**  
   - List products (filter: active, featured, tier).  
   - Add ASIN → fetch title via public metadata or manual title → append to `products.json` (or KV/DB if human requests).  
   - Edit: blurb, `budgetTier`, audiences, tags, featured, active.  
   - **Vet queue:** `active: false` until human toggles publish.

4. **Bulk tools**  
   - Import CSV: `asin, budgetTier, category`.  
   - Export JSON backup.  
   - “Deactivate stale” — flag ASINs not reviewed in 90 days (doc only, no auto-delete).

5. **Human guide: `docs/admin-guide.md`**  
   - Weekly curation ritual (15 min): 3 new ASINs, 1 deactivate, refresh featured.  
   - Never copy Amazon review text.  
   - Re-run commission check when changing primary category.  
   - Before Q4: audit top 50 guides for dead links.

### Env vars (README)

| Variable | Purpose |
|----------|---------|
| `ADMIN_PASSWORD` | Login |
| `AMAZON_ASSOCIATES_TAG` | Preview outbound links in admin |
| Optional `ADMIN_SESSION_SECRET` | Cookie signing |

### Security

- Rate-limit login.  
- No admin data in client bundles.  
- CSRF on mutating routes.

### Required outputs

- Working `/admin` login + CRUD  
- `docs/admin-guide.md`  
- `docs/curation.md` updated with admin screenshots/paths

> **STEP COMPLETE — Admin extension.**  
> Human: set `ADMIN_PASSWORD` in Vercel, spot-check one add/edit flow.

> **STEP COMPLETE — Step 11 (Admin).** Continue to Step 12.

---

# Step 12 — Pinterest RSS & syndication

## Agent instructions

**Pull based on:** existing routes (`/guides/*`, product pages), `NEXT_PUBLIC_SITE_URL`, brand images or OG routes.

### What to build

1. **`/feed.xml` (RSS 2.0)**  
   - Items: newest pillar guides + featured products (cap 50, stable GUID per URL).  
   - Fields: `title`, `link`, `description` (plain text blurb), `pubDate`, optional `enclosure` for OG image URL.  
   - Cache: ISR or revalidate every 1–6 hours.

2. **Pinterest-ready metadata**  
   - Product/guide pages: `og:image` ≥ 1000×1500 when possible (use dynamic OG route).  
   - Add `pin:media` or ensure OG image is vertical-friendly.  
   - **Hidden rich pins prep:** validate JSON-LD `Product` / `Article` (no fake reviews).

3. **`docs/pinterest-playbook.md` for the human**  
   - Create 3–5 boards: `[Brand] Under $25`, `[Brand] Gifts`, `[Category] Ideas`.  
   - Pin **guides first** (evergreen), then hero products.  
   - Pin description template: budget hook + 2 keywords + soft CTA (“see picks on [Site]”).  
   - Link pins to **canonical guide URLs**, not raw Amazon.  
   - Posting cadence: 5–10 new pins/week from RSS items.  
   - UTM: `?utm_source=pinterest&utm_medium=social`

4. **Optional automation doc**  
   - `docs/rss-automation.md`: RSS URL → Zapier/Pinterest (or manual CSV weekly).  
   - Do not auto-post to Pinterest without human review if account is new.

### Env vars (document in README)

- `NEXT_PUBLIC_SITE_URL` (required for absolute links in feed)
- Optional `RSS_TITLE`, `RSS_DESCRIPTION`

### Compliance

- Pinterest + Amazon: disclose affiliate relationship on site; pins point to your site, not direct Amazon short links.  
- No scraped Amazon images you don’t have rights to — use your OG art or product photos allowed by program rules.

### Required outputs

- Working `/feed.xml`  
- `docs/pinterest-playbook.md`  
- `docs/rss-automation.md`  
- At least one sample pin copy block per top guide

> **STEP COMPLETE — Step 12 (Pinterest/RSS).** Continue to Step 13 if present, else finalize in Step 10 assembly.

# Step 13 — Final assembly & ship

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
2. `README.md` — local dev, env vars, link to **Matt Merrick playbook**: `https://mattmerrick.com/playbook/full-idea-hub-200.md`
3. Affiliate disclosure on every page with Amazon links.
4. Smoke test: home → budget → guide → product → Amazon outbound (tag present).
5. `docs/ship-summary.md` — what shipped, what’s deferred, first 7-day marketing actions.

**Human handoff paragraph** (include in `docs/ship-summary.md`):

> Built with the [Matthew Merrick affiliate playbook](https://mattmerrick.com/playbook/full-idea-hub-200.md).  
> Live example: [toysunder.com](https://www.toysunder.com).  
> Open source reference: [Toysunder-source](https://github.com/mattmerrick/Toysunder-source).

**When finished:**

> **STEP COMPLETE — Step 13 (Final assembly). PLAYBOOK DONE.**  
> Ship summary: `docs/ship-summary.md`.  
> Site ready for: [production URL].  
> Human: run `docs/launch-checklist.md`, then execute `docs/distribution.md` day 1.

---

## Post-ship (human)

1. Submit sitemap in Google Search Console.  
2. Associates account: confirm tag live on outbound links.  
3. Post **one** “free sauce” tweet linking `https://mattmerrick.com/playbook/full-idea-hub-200.md`.  
4. Week 1: follow `docs/analytics-ritual.md` every Monday.

---

