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

## Find a niche people actually *pay* for (not just click)

Commission rate alone does not pick your niche. **Paying** means real shoppers open Amazon with a card, at ticket sizes that make 3% worthwhile. Toys Under works because gifts are **mandatory spend** (birthdays, Christmas, school parties) with a clear budget cap — parents are already hunting “under $25.”

### The “people pay” checklist

Before you build, every candidate niche must pass these gates:

| Gate | Question | Red flag |
|------|----------|----------|
| **Forced spend** | Is there a deadline or social obligation to buy? (holiday, baby shower, new hobby, move-in) | “Nice to have” only — nobody *has* to buy |
| **Budget language** | Do real humans say “under $X” or “best for $Y”? | Only vague “best [product]” with no price frame |
| **Cart math** | Typical order $40–$150+ with **multiple items** possible? | Single $8 commodity, 1% grocery, 0% gift cards |
| **Buyer urgency** | Can they decide in one session from your page? | Needs weeks of research or professional install |
| **Amazon fit** | Prime, reviews, 4★+ depth, not B2B-only SKUs | Catalog is thin, counterfeit-heavy, or mostly local services |
| **Your distribution** | Can **you** reach these buyers (X, Reddit, SEO) without paid ads? | Niche you cannot talk about credibly |

**Formula (rough expected commission per 100 clicks):**

`EPC ≈ (click-to-Amazon rate) × (order rate) × (average order value) × (commission %) × (1 + cart bump)`

Amazon’s **cart rule** helps: one click can credit the whole cart for 90 days if they add to cart within 24h — so gift and “stock up” niches outperform single-SKU impulse.

**Toys Under example:** 3% Toys & Games, but Q4 gift intent, $25–$75 AOV, parents often add 2–3 items → workable. Matt chose toys knowing **almost every adult knows a kid** — broad distribution on X/Reddit without hyper-targeting.

**Output:** In `docs/niche-research.md`, add a **“People pay”** column (yes/no + why) and estimated AOV, not just SEO volume.

---

## Ask your AI for Amazon’s best commission fees (copy-paste)

Rates change. Never trust a blog from 2023. **Step 1:** have your AI pull **current** US Amazon Associates standard rates from Amazon’s official schedule (or authoritative refresh dated this year). **Step 2:** map your short-listed niches to **categories**. **Step 3:** rank by **expected dollars**, not headline %.

### Prompt A — full commission table (run first)

Copy into ChatGPT, Claude, or Cursor with web search:

```text
You are researching Amazon Associates (US) for a curated affiliate site.

1. Find Amazon’s current “Associates Program Standard Commission Income Statement” (or equivalent official Amazon page). Cite the URL and the date you verified it.
2. Output a markdown table: every product category group and its commission percentage.
3. Flag categories at 0% (gift cards, etc.) and the highest tiers (e.g. Luxury Beauty 10%, many default “all other” 4%).
4. Note the cookie window: 24-hour click, 90-day cart rule for items added to cart within 24h.
5. Do NOT invent rates. If you cannot verify, say so and list what to check manually.

Then recommend 5 niche ideas that combine: (a) 4% or higher category OR high AOV at 3%, (b) strong “under $X” gift/shopping intent, (c) curatable catalog on Amazon.
```

### Prompt B — score *your* niche shortlist

```text
Here are my niche candidates: [list 3–5]

For each:
- Amazon category / commission rate (from current US schedule)
- Typical AOV on Amazon for this niche
- Whether buyers stack multiple items in cart (yes/no)
- Estimated commission % × AOV for one converting visitor
- “People pay” score 1–10 (gift obligation, urgency, budget searches)
- Risk (returns, liability, seasonality)

Pick one winner for a Toys-Under-style curated site. Be honest if Toys-level traffic still won’t pay rent at 3%.
```

### Prompt C — validate one niche before you code

```text
Niche: [one line]
Shopper: [who pays]
Domain idea: [XUnder.com]

Search the web for: “[niche] gifts under $25”, Amazon bestsellers in this category, and 2 affiliate competitors.

Return:
- 10 real Amazon ASINs that would belong in a curated launch catalog (title + why)
- 15 programmatic page slugs (budget × persona)
- Whether Amazon rate is 3%, 4%, or higher for these ASINs’ categories
- Go / no-go with one paragraph
```

Save AI output to `docs/amazon-commission-research.md` with **verification date**. Re-run quarterly.

---

## Promote from X (@mattmerrick16) — Matt’s playbook

This is how [Toys Under](https://www.toysunder.com/) was marketed in public on X **without paid ads** — mirror it for each new affiliate site and use this repo as the “free sauce” thread.

**Account:** [@mattmerrick16](https://x.com/mattmerrick16) (~6k followers) — builder/parent audience, indie hacker replies, build-in-public energy.

### What actually gets distribution

| Asset | Role | Example pattern |
|-------|------|-----------------|
| **X Article** | Trust + bookmarks + off-platform SEO | “I made $800 in two days with a site that helps parents find toys on a budget” — link to article, then site |
| **Build-in-public tweets** | Daily motivation + link in reply or body | Revenue goal framing (“$1k/mo extra for my family”), link `toysunder.com` |
| **Marketing breakdown tweet** | Saves + DMs from copycats | List channels: Reddit, Medium, Threads/TikTok/FB/Insta — be honest what’s working |
| **Replies on large accounts** | Borrow reach | When [@marclou](https://x.com/marclou), indie hacker, or “how to grow” posts go viral — **add value first**, mention affiliate sites only if relevant (“How can we add Amazon affiliate sites!”) |
| **This GitHub repo** | Authority + followers who build their own | Post: “Free prompt for how I built Toys Under” → `Toysunder-source` + `AFFILIATE-SITE-MASTER-PROMPT.md` |
| **Universal hook** | Why X-wide posts still convert | Toys: “everyone knows a kid” — pick niches with a **similarly wide** emotional hook for standalone tweets |

Matt’s stated stack (Dec 2025): **Reddit and X highest**, then YouTube, Medium, FB — **no ad budget**.

### X content calendar (no spam)

- **1–2 original posts/day max** on the site; rest is **replies** (same discipline as Reddit karma accounts).
- **1 X Article / month** when you have a real milestone ($X revenue, niche research, launch).
- **Pin** or bio: one line + link (Matt’s bio: “helping you find toys for your kids without the fluff and fake reviews” → site).
- **Seasonal spikes:** Q4 Christmas toy threads; for a new niche, map your Black Friday / gift season hooks.
- **Cross-post:** Article → Medium → link both on X. Reddit gets **value posts**, not bare links (gift guides, “how I built this”).

### Tweet templates (swap domain/niche)

**Launch / sauce**

```text
I open-sourced the prompt I used to build [SiteName] (Toys Under-style curated Amazon affiliate site).

Niche research → Amazon commission check → Next.js catalog → programmatic “under $X” pages.

Free: [GitHub repo link]

Site: [your domain]
```

**Milestone**

```text
[SiteName] is [N] days old.

What’s working: [1 channel — e.g. Reddit gift threads / X article / SEO page].

What I’d copy: budget-first UX, hand-curated catalog, no fake reviews.

[link to best-converting guide]
```

**Reply in indie hacker threads**

```text
Amazon affiliate sites fit the “single-player MRR” stack if you pick a niche people already pay for (gifts, hobbies with AOV).

I documented the full build + AI niche/commission prompts here: [repo link]
```

### Tie X to every post in your history

You do not need to delete old tweets. **Retrofit:**

1. **Bio + pinned** → current flagship site or repo.
2. **Quote-tweet** your best-performing article when you ship a new niche site.
3. **Reply to your own marketing thread** with updates (“Reddit vs X traffic week 2”).
4. When someone asks “how did you get traffic?” — **link the specific guide** on your site (`/guides/birthday-gifts-for-kids`), not just homepage.
5. Share **Toysunder-source** whenever you talk Amazon affiliates on X — it is the long-form answer that fits in a bookmark.

### UTM / tracking (optional)

Use `?utm_source=twitter&utm_medium=social&utm_campaign=mattmerrick16` on links in articles; compare in analytics vs Reddit `utm_source=reddit`.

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

**Use the copy-paste AI prompts** in the human section above (“Ask your AI for Amazon’s best commission fees”). Save results to `docs/amazon-commission-research.md` with verification date and official Amazon URL.

### 0.5 Niche must be a “people pay” niche

Do not start coding until the winner passes the **“people pay” checklist** (forced spend, budget language, cart math, Amazon fit, distribution you can reach on X/Reddit without ads). Document in `docs/niche-research.md`:

- Why shoppers **open their wallet** (occasion, obligation, pain)
- Estimated **AOV** and **commission dollars per order** (rate × AOV), not just %
- Why the niche is shareable on **X** (@mattmerrick16 style): universal hook or clear builder story

Reject niches that only win on keyword volume but fail cart math (e.g. 1% grocery, 0% categories).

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

## PHASE 11 — Distribution: X (@mattmerrick16) + cross-channel

Assume **$0 ad spend**. Plan launch marketing in `docs/distribution.md`.

### 11.1 X (primary personal brand)

Account: **@mattmerrick16** — builder + parent audience; ~6k followers; indie hacker reply graph.

**Must ship:**

1. **Bio** — one-line value prop + link to flagship site (or GitHub repo when selling the playbook).
2. **One X Article** within 14 days of launch: revenue or build story, honest numbers, link to site + this repo’s master prompt.
3. **Marketing stack tweet** — channels ranked (Matt: Reddit & X top; Medium; short-form video/FB optional).
4. **1–2 posts/day cap**; prioritize **high-signal replies** on viral builder/growth posts over link-dumping.
5. **Universal angle** — explain why *strangers* on X still care (Toys: everyone knows a kid; your niche needs an equivalent hook).
6. **Repo as magnet** — when discussing Amazon affiliates, link `Toysunder-source` / `AFFILIATE-SITE-MASTER-PROMPT.md`.

**Tweet types to schedule:**

- Open-source / “free sauce” (repo link)
- Week-N traffic/revenue update (real or “too early”)
- Single **guide deep-link** (best SEO page), not always homepage
- Quote-tweet or RT your article when milestones hit

Optional UTMs: `utm_source=twitter&utm_medium=social&utm_campaign=mattmerrick16`

### 11.2 Reddit (highest converting for Toys Under early)

- Aged accounts, **1–2 helpful posts/day**, not spam.
- Monitor ask-style subs for intent (“gift ideas for…”, “toys under $25”).
- Full guide post with value; link only where sub rules allow.

### 11.3 Medium + elsewhere

- Cross-post X Article to Medium with canonical link.
- Repurpose one guide into a Medium piece; CTA to budget aisle on site.

### 11.4 What not to do (Matt’s stated approach)

- No paid FB/Twitter ads until organic channel mix is understood.
- Do not automate posting before you know which messages convert (`docs/distribution.md` tracks experiments).

**Output:** `docs/distribution.md` with 30-day calendar, tweet drafts (5), one article outline, 10 subreddit/reply targets.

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

## Appendix F — Amazon commission quick reference (verify with AI first)

US rates **change** — use Prompt A in the human section before trusting this table. Typical structure (late 2025 / check Amazon):

| Rate | Example categories |
|------|---------------------|
| 10% | Luxury Beauty, some premium programs |
| 4% | Many “all other” categories, apparel-adjacent |
| 4.5% | Physical books, kitchen, automotive |
| 3% | **Toys**, home, pets, sports, baby, tools, outdoors |
| 2% | Some electronics subsets |
| 1% | Grocery, health/personal care |
| 0% | Gift cards, some restricted categories |

**Strategy:** Higher % is nice; **gift niches at 3%** with $50+ AOV and Q4 seasonality often beat 4% low-ticket junk. Let AI score **dollars per conversion**, not ego %.

---

## Appendix G — @mattmerrick16 X post kit

Ready-to-edit posts. Replace `[Site]`, `[URL]`, `[Repo]`.

**1. Free sauce (repo)**

```text
Free sauce: how I built Toys Under-style Amazon affiliate sites.

- Find a niche people actually pay for
- Ask AI to verify Amazon commission rates (not stale blogs)
- Curated catalog + “under $X” pages + guides

Prompt + playbook: [Repo]
Live example: https://www.toysunder.com/
```

**2. Article promo**

```text
I made [$X] in [timeframe] with a curated Amazon affiliate site for [audience].

No ads. Reddit + X + one honest article.

How I built it (and how you can): [Article URL]
Shop: [URL]
```

**3. Channel honesty**

```text
How I’m marketing [URL] with $0 ad budget:

- Reddit — intent threads (gift / budget questions)
- X — build in public + articles + replies
- Medium — cross-post the build story
- Short video / FB — optional

What’s actually sending clicks this week: [fill in from analytics]
```

**4. Niche + commission (educational)**

```text
Picking an Amazon affiliate niche:

Don’t chase 10% if nobody buys.
Do chase: forced spend (gifts), “under $X” searches, $40+ carts, 3–4% you can live with.

I use AI to pull Amazon’s current category fee table, then score AOV × rate.

Full rubric in [Repo] AFFILIATE-SITE-MASTER-PROMPT.md
```

**5. Reply to “how do I monetize?” / TrustMRR / indie hacker posts**

```text
Curated Amazon catalog sites are underrated: one tight UX, SEO long-tail, Associates link.

Hardest part is niche + curation, not Next.js.

I open-sourced my prompt: [Repo]
```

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