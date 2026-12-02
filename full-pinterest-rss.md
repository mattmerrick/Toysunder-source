---
canonical: https://mattmerrick.com/playbook/full-pinterest-rss.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Pinterest + RSS discovery layer
requires: https://mattmerrick.com/playbook/full-site-setup.md
format: full-spec
reference: https://github.com/mattmerrick/Toysunder-source
---

# Matthew Merrick — Pinterest & RSS feed (extension)

**Canonical URL:** `https://mattmerrick.com/playbook/full-pinterest-rss.md`

Run this **after** [full-site-setup.md](https://mattmerrick.com/playbook/full-site-setup.md) ships a live catalog.

## Why this exists

Pinterest is high-intent for gift and “under $X” niches. An **RSS feed** lets you syndicate new guides/products to IFTTT/Zapier, Pin scheduling tools, and newsletters without rebuilding the site.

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

> **STEP COMPLETE — Pinterest/RSS extension.**  
> Human: claim Pinterest business account, connect boards, subscribe to `/feed.xml`.