# Master prompt: build a curated Amazon affiliate site (Toys Under playbook)

> **How to use this file**  
> Copy everything inside the fenced block labeled **“AGENT PROMPT (start here)”** into Cursor, Claude Code, or any coding agent. Fill in the `[BRACKETS]` at the top, then run phase by phase.  
> **Reference site:** [Toys Under](https://www.toysunder.com/) — kid gifts sorted by budget, hand-curated catalog, editorial guides, programmatic long-tail URLs, Amazon for live prices.

---

## What you are building (mental model)

Toys Under is **not** a price-comparison scraper or a thin “best X” listicle farm. It is:

1. **A finite, curated catalog** (~200 quality items) that a human (or human-in-the-loop agent) would actually recommend.
2. **A small number of shopper axes** parents already think in: budget ($10 / $25 / $50 / $100 / $150), age, occasion, category.
3. **Programmatic landing pages** for every meaningful combo (e.g. “toys under $25 for 5-year-olds”) — each page is real editorial + filtered catalog, not auto-generated fluff.
4. **Pillar guides** that rank and educate (“best toys by age”, “birthday gifts for kids”) and **fan out** internal links to long-tail pages.
5. **Product detail pages** (`/toys/{slug}`) with short, distinctive copy and an outbound Amazon link (affiliate tag).
6. **Trust positioning:** “If parents didn’t love it, it’s not here” — curation is the product.
7. **Live prices on Amazon** — the site shows budget *tier*, not stale scraped prices (optional: “See today’s price on Amazon”).
8. **SEO + AI discoverability** — clean sitemap, structured internal linking, `robots.txt` that allows search/AI crawlers on public pages, disallow admin/tracking APIs.

Replicate this **shape** in a new niche by swapping: audience, budget breakpoints, catalog items, and vocabulary.

---

## AGENT PROMPT (start here)

```markdown
You are a senior full-stack engineer and SEO-minded product builder. Your job is to research a niche, design the information architecture, and implement a production-ready affiliate site using the Toys Under playbook described below.

### Project inputs (fill these in)

- **Working name:** [e.g. GearUnder / SnacksUnder / ToolsUnder]
- **Primary domain (target):** [e.g. gearunder.com]
- **Niche / vertical:** [e.g. camping gear for families, keto snacks, garage tools]
- **Shopper:** [who is buying — parents, hikers, homeowners, etc.]
- **Beneficiary:** [who the gift/product is for — kids, self, partner, dog, etc.]
- **Amazon Associates tag:** [your-tag-20] (use env var in code, never hardcode in repo)
- **Locales (optional):** [en only | en + es + de + fr]
- **Budget tiers ($):** [e.g. 10, 25, 50, 100, 150] — adjust for niche (e.g. 15, 30, 75, 200)
- **Launch catalog size target:** [150–250 curated SKUs]
- **Tech preference:** Next.js App Router + TypeScript + Tailwind (default unless I say otherwise)
- **Hosting:** Vercel (default)

### Non-negotiables

1. **Curation over scraping:** Every product is hand-approved with metadata (age/skill/audience, category, budget tier, short blurb, Amazon ASIN).
2. **No fake reviews, no fake “editors”** — honest affiliate disclosures on every page with outbound commerce links.
3. **Amazon Operating Agreement:** no storing/displaying Amazon customer review text; no misleading pricing; clear disclosure; prices shown as “check Amazon for current price” unless you use PA-API correctly with refresh compliance.
4. **Performance & UX:** fast mobile UI, search over catalog, accessible components, Core Web Vitels-friendly.
5. **Programmatic SEO with quality floor:** auto-generate URL *routes* from data, but each template must render unique intro copy, FAQs, and filtered picks — not duplicate boilerplate across 500 pages.

---

## PHASE 0 — Niche research (do this before writing code)

### 0.1 Niche scoring rubric

Research and score 3–5 niche candidates. Pick the winner unless I override.

| Criterion | Weight | What to measure |
|-----------|--------|-----------------|
| **Search intent clarity** | 25% | Do people search “[thing] under $25”, “best [thing] for [audience]”, “gifts for [person]”? |
| **Amazon catalog depth** | 20% | Thousands of SKUs with 4★+ and stable availability — not fad junk |
| **Commission & AOV** | 15% | Amazon category rate × typical order (Toys = 3%; some niches 4–10%) |
| **Seasonality upside** | 10% | Christmas, back-to-school, summer — can you ride Q4? |
| **Curation moat** | 20% | Can you credibly filter “junk” and be better than raw Amazon search? |
| **Competition gap** | 10% | Incumbents are thin listicles or ugly affiliate spam — room for a clean UX |

**Output:** `docs/niche-research.md` with a table, winner rationale, brand name ideas, and 20 example keywords.

### 0.2 Keyword & URL matrix discovery

Use web search, Google autocomplete patterns, Also Asked themes, and (if available) keyword tools. Build:

1. **Budget keywords:** `[niche] under $10`, `$25`, `$50`, `$100`
2. **Audience keywords:** by age, skill level, persona, or use case (map to your niche)
3. **Occasion keywords:** birthday, Christmas, wedding, housewarming, “for beginners”, etc.
4. **Category keywords:** 6–12 taxonomy buckets (Toys Under uses: family games, building, STEM, outdoor, pretend play, etc.)

**Output:** `docs/keyword-matrix.csv` with columns: `keyword`, `intent`, `proposed_slug`, `page_type` (guide | programmatic | product), `priority`.

### 0.3 Competitor tear-down

Analyze 5 sites in the niche (and Toys Under as the UX reference). Document:

- Homepage hook (one sentence value prop)
- How they slice catalog (budget / persona / category)
- Catalog size (thin vs huge)
- Trust signals
- What they do poorly (your opportunity)

**Output:** `docs/competitor-notes.md`

### 0.4 Amazon commission sanity check

Look up current Amazon Associates **category commission rates** for your niche (US). Note cookie window (24h + 90-day cart rule). Factor this into expected revenue — do not overpromise.

---

## PHASE 1 — Brand, positioning, and domain strategy

### 1.1 Name pattern (optional but proven)

`[Category]Under` or `[Audience][Category]` — short, memorable, implies budget-sorted shopping:

- ToysUnder → toys by budget
- GearUnder → outdoor gear by budget
- PantryUnder → grocery/pantry staples by budget

### 1.2 One-line positioning template

> **[Thing] [audience] love. [Constraint shoppers care about].**

Toys Under: *“Toys kids love. Prices parents love.”*

Your version: *“[Products] [beneficiary] love. [Price/fit/simplicity] [shopper] love.”*

### 1.3 Trust pillars (homepage bullets)

Copy the **three-pillar** pattern:

1. **Top-rated only** — rating/review threshold + manual veto list
2. **Hand-checked picks** — you verified fit, safety, age/skill match
3. **Sorted by [axis]** — budget, skill level, room size, etc.

### 1.4 Legal pages

Plan routes: `/about`, `/disclosure`, `/privacy`, `/contact` (or footer modal). Affiliate disclosure visible wherever Amazon links appear.

---

## PHASE 2 — Information architecture (Toys Under map)

Implement this URL taxonomy; rename segments for your niche but keep the **topology**.

| Route pattern | Purpose | Example (toys) |
|---------------|---------|----------------|
| `/` | Home: hero, budget aisles, today’s picks, search, social proof strip | toysunder.com |
| `/{budget}` | Budget aisle listing | `/25` = under $25 |
| `/guides` | Pillar guide index | `/guides` |
| `/guides/{slug}` | Long-form editorial pillar | `/guides/best-toys-by-age` |
| `/guides/{programmatic-slug}` | Data-driven guides (budget × persona × category) | `/guides/toys-under-25-for-5-year-olds` |
| `/toys/{slug}` or `/products/{slug}` | Single curated item | `/toys/uno-classic` |
| `/deals` | Optional deals / price drops spotlight | `/deals` |
| `/gifts-for-{audience}` or master list slug | Complete ranked list page | `/gifts-for-kids` |
| `/{locale}/...` | i18n mirror (optional) | `/es/25`, `/de/guides/...` |

**Sitemap:** generate from static params + catalog + guides. Mark priority: home 1.0, budget aisles 0.9, pillars 0.8–0.9, long-tail 0.7, products 0.6.

**Robots.txt:** allow `/`, disallow `/admin`, `/api/admin`, `/api/t` (tracking). Explicitly allow major AI/search bots on public content if you want AI referral traffic (Toys Under pattern).

---

## PHASE 3 — Data model

### 3.1 Core entities

Store as JSON, SQLite, or Postgres — start with `data/products.json` + `data/guides.json` for speed.

**Product**

```ts
type Product = {
  id: string;
  slug: string;              // uno-classic
  title: string;
  asin: string;              // Amazon ASIN
  brand?: string;
  categories: string[];      // taxonomy slugs
  budgetTier: 10 | 25 | 50 | 100 | 150; // max aisle (recompute when Amazon price changes)
  audienceMin?: number;      // age or skill index
  audienceMax?: number;
  audienceLabel: string;     // "Ages 7–14" | "Beginner" | "2–4 person"
  tags: string[];            // lego, party-gift, outdoor
  blurb: string;             // 1–2 sentences, human voice, not manufacturer fluff
  whyWePicked?: string;      // optional longer note
  ratingFloorMet: boolean;   // passed curation
  featured: boolean;         // homepage / most-loved
  active: boolean;
  amazonUrl?: string;        // derived from ASIN + tag at runtime
  imageUrl?: string;         // your CDN or Amazon image policy compliant
  addedAt: string;
  updatedAt: string;
};
```

**Guide** (pillar or programmatic)

```ts
type Guide = {
  slug: string;
  title: string;
  metaDescription: string;
  pageType: "pillar" | "programmatic";
  intro: string;             // markdown
  quickAnswer?: string;      // featured snippet target
  faqs: { q: string; a: string }[];
  filters: ProductFilter;   // declarative filter for auto lists
  relatedGuideSlugs: string[];
  locale: string;
};
```

**ProductFilter** examples:

- `{ budgetTier: 25, audienceMin: 5, audienceMax: 5 }`
- `{ categories: ["family-games"], budgetMax: 25 }`

### 3.2 Taxonomy rules

- **6–12 categories** — enough for guides, not so many the nav is noise.
- **Budget tier** is the *primary* aisle key (like a grocery endcap).
- **Every product** must map to exactly one primary budget tier for aisle UX (use “usually under $X” logic).

### 3.3 Curation pipeline

Document in `docs/curation.md`:

1. **Source candidates** — Amazon bestsellers, Reddit/forum favorites, your expertise.
2. **Hard filters** — min Amazon rating (e.g. 4.3+), min review count (e.g. 100+), exclude obvious dropship trash.
3. **Human veto** — broken quality, wrong age, unethical brand, licensed knockoffs.
4. **Write blurbs** — 2 sentences max, parent/shopper voice, specific not generic.
5. **Assign metadata** — budget tier, audience band, categories, tags.
6. **Ongoing refresh** — monthly pass: deactivate discontinued, swap replacements.

**Agent task:** build a CLI or admin screen: `pnpm catalog import --asin B00...`, `pnpm catalog vet`, `pnpm catalog publish`.

---

## PHASE 4 — UI / UX requirements

### 4.1 Homepage sections (in order)

1. **Hero** — positioning line + subcopy + budget aisle cards with counts (`49 items →`)
2. **Today’s Picks** — deterministic daily rotation (seeded by date) from `featured` pool — 6–8 cards
3. **Search** — typeahead after 3 chars across title + tags
4. **Master list CTA** — “complete list” page for SEO hub
5. **Most-loved** — static curated strip
6. **Budget previews** — 3–4 products per tier with “See all →”
7. **Persona shortcuts** — age bands, use cases
8. **Trust pillars** — three icons
9. **Footer** — disclosure, legal, sitemap link

### 4.2 Budget aisle page `/{budget}`

- H1: “Under $[X]” with friendly subtitle (Toys: “birthday sweet spot” for $25)
- Sort: featured → rating → title
- Filters: category chips, audience, “top-rated only” toggle
- Empty state: rare — tiers should always have items if curated properly

### 4.3 Product page `/toys/{slug}`

- Title, audience band, category breadcrumb
- Blurb + “Why parents love it” (or niche equivalent)
- **CTA:** “See today’s price on Amazon →” (opens new tab, `rel="nofollow sponsored"` as appropriate)
- Price disclaimer: “Prices change often on Amazon.”
- Related products (same tier or category)
- JSON-LD `Product` with care (avoid violating Amazon review rules)

### 4.4 Guide template

- H1 with year when relevant: “Best [X] (2026)”
- **Quick answer** callout (40–60 words)
- Short sections with H2s; inline links to programmatic children
- **Quick list** numbered top 8 from filter
- **Parents also ask** FAQ block (use real questions from research)
- **In this guide** sidebar: auto-linked child guides

### 4.5 Design tone

- Warm, parent/shopper friendly, not tech-bro
- Generous whitespace, card-based catalog
- Mobile-first tap targets
- No dark patterns — don’t fake urgency

---

## PHASE 5 — Engineering stack & implementation plan

### 5.1 Default stack

- **Framework:** Next.js 14+ App Router, TypeScript
- **Styling:** Tailwind + small component library (shadcn optional)
- **Content:** MDX for pillar guides; JSON for catalog
- **Search:** client-side Fuse.js for MVP; upgrade to Meilisearch if needed
- **i18n:** next-intl or built-in `[locale]` segment (optional)
- **Images:** `next/image`, optimized thumbnails
- **Deploy:** Vercel
- **Analytics:** Plausible/Fathom/GA — env-gated
- **Affiliate redirect:** `/api/t?asin=...` or direct outbound — pick one; robots disallow tracking API

### 5.2 Key server features

1. **Sitemap.xml** — dynamic route generation from catalog + guides + locales
2. **RSS or deals feed** (optional)
3. **Daily picks** — `hash(date + slug) % pool` for stable rotation
4. **Admin** (behind auth): product CRUD, feature toggles, tier reassignment
5. **Open Graph** — dynamic OG images per guide/product (Toys Under uses `/opengraph-image`)

### 5.3 Amazon linking

- Build URLs: `https://www.amazon.com/dp/{ASIN}?tag={ASSOCIATES_TAG}`
- Centralize in `lib/amazon.ts` — never scatter tags
- Environment: `AMAZON_ASSOCIATES_TAG`, locale-specific tags if needed

### 5.4 Performance checklist

- Static generation for catalog pages where possible
- ISR revalidate for deals (if any)
- Lazy-load below-fold images
- Lighthouse 90+ mobile

---

## PHASE 6 — Programmatic SEO (the growth engine)

### 6.1 Which pages to auto-generate

Generate guides for **meaningful intersections only**:

```
For each budget tier B in [10,25,50,100]:
  For each audience segment A in [your segments]:
    Create slug: `[niche]-under-{B}-for-{A}`
```

Add category crosscuts sparingly:

- `family-board-games-under-25`
- `stem-toys-under-50`

**Cap:** quality > quantity. If a combo has <3 products, **noindex** or merge into parent guide.

### 6.2 Uniqueness requirements per programmatic page

Each page MUST differ by:

1. Custom intro paragraph referencing audience + budget pain
2. Filtered product grid (unique SKUs)
3. At least 2 FAQs unique to the intersection
4. Internal links to adjacent budgets (up/down sell) and related ages

### 6.3 Internal linking graph

```
Home → Budget aisles → Products
Home → Pillar guides → Programmatic long-tail → Products
Product → Related products + parent budget aisle
Every guide → 3+ sibling guides
```

### 6.4 Content calendar (optional blog)

Toys Under leans on **guides**, not blog posts. Prefer more `/guides/*` over `/blog/*` unless you have fresh news angle.

---

## PHASE 7 — Multilingual (optional, Toys Under pattern)

Locales: `en` (default at `/`), `es`, `de`, `fr` at `/{locale}/...`.

- Translate UI strings + guide intros; **product titles** can stay brand English with localized blurbs.
- `hreflang` alternates in `<head>`.
- Sitemap includes all locale URLs (Toys Under multiplies sitemap size by ~4).

**MVP recommendation:** ship **English only**, architect locale param for later.

---

## PHASE 8 — Launch checklist

### Pre-launch

- [ ] 150+ active products with blurbs
- [ ] 8–12 pillar guides written
- [ ] 40+ programmatic pages with unique intros (or noindex until ready)
- [ ] Disclosure + privacy published
- [ ] Amazon Associates account approved & tag live
- [ ] Google Search Console + sitemap submitted
- [ ] Bing Webmaster Tools
- [ ] Favicon, OG image, structured data sanity check
- [ ] 404 page, redirects for renamed slugs

### Post-launch (first 30 days)

- [ ] Weekly: add 10 products, 2 guides
- [ ] Monitor GSC queries — write guides matching impressions
- [ ] Fix thin pages (merge or noindex)
- [ ] Build 5–10 relevant backlinks (directories, niche communities, HARO) — no spam

---

## PHASE 9 — Repo structure (scaffold this)

```
/
  app/
    [locale]/
      page.tsx                 # home
      [budget]/page.tsx
      guides/[slug]/page.tsx
      toys/[slug]/page.tsx
      deals/page.tsx
    api/t/route.ts             # optional redirect tracker
    sitemap.ts
    robots.ts
  components/
    ProductCard.tsx
    BudgetAisleGrid.tsx
    GuideLayout.tsx
    SearchBox.tsx
  data/
    products.json
    guides/
      best-by-age.mdx
    taxonomy.json
  lib/
    catalog.ts
    filters.ts
    amazon.ts
    daily-picks.ts
  docs/
    niche-research.md
    curation.md
  public/
```

---

## PHASE 10 — Deliverables you must produce

When I run this prompt, complete in order:

1. `docs/niche-research.md` — unless I already picked a niche
2. Scaffold Next.js app with taxonomy above
3. Seed catalog JSON with **at least 30 sample products** (real ASINs in niche) and scripts to add more
4. Implement homepage + one budget page + one pillar guide + one programmatic guide + one product page
5. Sitemap + robots + metadata + affiliate disclosure in layout
6. `README.md` with local dev, env vars, and curation workflow
7. A short **Loom-style** walkthrough in markdown: `docs/walkthrough.md` with screenshots if possible

---

## Appendix A — Toys Under public sitemap patterns (clone the topology)

Use these as **templates** when choosing slugs in a new niche:

**Budget aisles:** `/10`, `/25`, `/50`, `/100`, `/150`

**Pillar guides (examples):**

- `best-toys-by-age`
- `gifts-by-budget`
- `birthday-gifts-for-kids`
- `christmas-gifts-for-kids`
- `educational-stem-toys`
- `family-board-games`
- `toddler-toys`

**Programmatic long-tail (examples):**

- `toys-under-25-for-5-year-olds`
- `toys-under-50-for-kids`
- `family-board-games-under-25`
- `stocking-stuffers-under-10`
- `magnetic-tiles-under-50`

**Products:** `/toys/{brand-or-product-slug}`

**Hub pages:** `/guides`, `/deals`, `/gifts-for-kids`

---

## Appendix B — Niche ideas workbook (research starters)

Score each with the Phase 0 rubric. Examples:

| Brand pattern | Niche | Shopper | Notes |
|---------------|-------|---------|-------|
| PantryUnder | Shelf-stable cooking staples | Home cooks | High volume, low commission |
| GearUnder | Family camping gear | Parents | Seasonal, good AOV |
| CraftUnder | Kids craft kits | Parents/grandparents | Toys-adjacent, Q4 gift |
| DeskUnder | WFH desk upgrades | Remote workers | 4% commission, evergreen |
| NurseryUnder | Baby gear under $X | New parents | Trust-heavy, liability care |
| BoardUnder | Board games by player count | Adults/families | Community passion |
| StitchUnder | Knitting/crochet supplies | Hobbyists | Repeat purchase |
| RunUnder | Running accessories | Runners | Clear personas |
| GardenUnder | Raised bed / patio gardening | Suburban homeowners | Seasonal |
| FishUnder | Aquarium starter kits | Beginners | Curation moat |

**Your agent must propose 3 custom niches** based on current Amazon trends + search intent, then recommend one.

---

## Appendix C — Copy templates

### Product blurb formula

`[Specific play/use] + [social proof cue] + [why it fits budget/persona].`

*Bad:* “Great toy for kids hours of fun.”  
*Good:* “Color matching, skip cards, and that one friend who forgets to yell UNO. The default card game for parties, camps, and rainy weekends.”

### Quick answer (guide) formula

`Match [product type] to [persona constraint]: [3 examples by segment].`

### FAQ questions

Mine from: People Also Ask, parent forums, Amazon Q&A themes. Always answer in **your** voice with **your** picks linked.

---

## Appendix D — Amazon Associates compliance reminders

- Disclose affiliate relationship clearly and conspicuously.
- Do not use Amazon customer reviews on your site.
- Do not imply you are Amazon.
- Price/display rules: safest MVP is **not** showing numeric price on-site; link out for current price.
- Keep Associates **operating agreement** link in internal docs; re-check quarterly.

---

## Appendix E — “Today's Picks” rotation (deterministic)

```ts
export function todaysPicks(products: Product[], date: Date, count = 8): Product[] {
  const pool = products.filter((p) => p.featured && p.active);
  const seed = `${date.getUTCFullYear()}-${date.getUTCMonth()}-${date.getUTCDate()}`;
  let hash = 0;
  for (const c of seed) hash = (hash * 31 + c.charCodeAt(0)) >>> 0;
  const sorted = [...pool].sort((a, b) => {
    const ha = (hash ^ a.slug.split("").reduce((s, c) => s + c.charCodeAt(0), 0)) >>> 0;
    const hb = (hash ^ b.slug.split("").reduce((s, c) => s + c.charCodeAt(0), 0)) >>> 0;
    return ha - hb;
  });
  return sorted.slice(0, count);
}
```

---

### END OF AGENT PROMPT

When phases complete, ask me for: niche confirmation, brand/domain, budget tiers, and whether to enable i18n on v1.
```

---

## Maintainer notes (for humans)

- This prompt intentionally describes **behavior and architecture** observed on [Toys Under](https://www.toysunder.com/), not private implementation details. Your codebase may differ; keep the **shopper UX and SEO graph**.
- Refresh Amazon commission rates and Associates policies before launch in a new locale.
- The highest-leverage work is **curation + internal linking**, not framework choice.