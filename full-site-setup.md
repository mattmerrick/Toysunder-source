---
canonical: https://mattmerrick.com/playbook/full-site-setup.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Core site only (Toys Under model)
format: full-spec
niche_picker: https://mattmerrick.com/idea-hub
extensions:
  - https://mattmerrick.com/playbook/full-pinterest-rss.md
  - https://mattmerrick.com/playbook/full-admin-panel.md
reference: https://github.com/mattmerrick/Toysunder-source
live_example: https://www.toysunder.com
---

# Matthew Merrick — Affiliate site setup (core only)

**Canonical URL:** `https://mattmerrick.com/playbook/full-site-setup.md`  
**Open source:** same file in [Toysunder-source](https://github.com/mattmerrick/Toysunder-source)

Build the **public catalog site** only: niche research → data → Next.js → programmatic SEO → launch. **Do not** build Pinterest RSS or admin in this prompt — use the extension specs when the site ships.

## Prerequisites

1. Pick a niche: human input, web research, or **[Idea Hub](https://mattmerrick.com/idea-hub)** (paid — 200 scored opportunities; private JSON after purchase).
2. Clone [Toysunder-source](https://github.com/mattmerrick/Toysunder-source) for **free** setup/Pinterest/admin prompts.
3. **After core ship:** `full-pinterest-rss.md` (discovery traffic) · `full-admin-panel.md` (catalog ops).

## Agent instructions (this file)

1. Run **Steps 1 → 6** below in order.
2. After each step, print `STEP COMPLETE — Step N` and **continue** unless the human stops you.
3. **Out of scope for this prompt:** admin UI, Pinterest feed, email automation, paid ads.
4. Link playbook in README: `https://mattmerrick.com/playbook/full-site-setup.md`

---

## Step 1 — Niche & commission

**Pull based on:** human’s niche OR a row from the purchaser’s Idea Hub JSON (if provided) · current Amazon US commission table (cite source + date) · “people pay” checklist. **Do not** assume a public niche list exists.

**Outputs:** `docs/niche-research.md`, `docs/amazon-commission-research.md`, `docs/keyword-matrix.csv`, `docs/competitor-notes.md`. **No app code.**

> **STEP COMPLETE — Step 1.** Continue to Step 2.

---

## Step 2 — Brand & IA

**Outputs:** `docs/brand.md`, `docs/information-architecture.md`, domain/DNS plan, disclosure copy.

> **STEP COMPLETE — Step 2.** Continue to Step 3.

---

## Step 3 — Data & curation

**Outputs:** `data/taxonomy.json`, `data/products.json` (30+ real ASINs), `docs/curation.md`, 2 pillar guide stubs. Hand-curated only.

> **STEP COMPLETE — Step 3.** Continue to Step 4.

---

## Step 4 — Build core site (Next.js MVP)

**Stack:** Next.js App Router, TypeScript, Tailwind, Vercel.

**Implement:** homepage (budget aisles, trust), one budget route, one pillar guide, one product page, `lib/amazon.ts` + `AMAZON_ASSOCIATES_TAG`, disclosure footer, `npm run build`.

**Do not:** admin, Pinterest, 500 programmatic pages yet.

> **STEP COMPLETE — Step 4.** Continue to Step 5.

---

## Step 5 — Programmatic SEO

**Implement:** meaningful budget × audience intersections only; unique intros + FAQs; internal link graph; noindex thin combos.

> **STEP COMPLETE — Step 5.** Continue to Step 6.

---

## Step 6 — Launch SEO & ship core

**Implement:** `sitemap.xml`, `robots.ts` (allow public; disallow future `/admin`, `/api/t`), GSC checklist, `docs/launch-checklist.md`, smoke test home → guide → Amazon outbound.

**README must list next prompts:**

- Pinterest: `https://mattmerrick.com/playbook/full-pinterest-rss.md`
- Admin: `https://mattmerrick.com/playbook/full-admin-panel.md`

> **STEP COMPLETE — Step 6 (Core site). SITE MVP DONE.**  
> Human: paste **Pinterest** or **Admin** prompt when ready.

---

## People pay checklist (reference)

| Gate | Question |
|------|----------|
| Forced spend | Deadline or obligation to buy? |
| Budget language | Real “under $X” searches? |
| Cart math | AOV $40–$150+, basket potential? |
| Amazon fit | Prime depth, review quality? |
| Distribution | Credible reach without paid ads? |