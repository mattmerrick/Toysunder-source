# Toysunder-source

Public playbook for building **curated Amazon affiliate sites** in the style of [Toys Under](https://www.toysunder.com/) — budget-sorted catalogs, editorial guides, and programmatic long-tail landing pages without thin spam.

This repo does **not** ship the private Toys Under application code. It ships the **process and agent prompt** so you (or an AI coding agent) can research a niche and build a sister site from scratch.

## What’s in here

| File | Purpose |
|------|---------|
| [`AFFILIATE-SITE-MASTER-PROMPT.md`](./AFFILIATE-SITE-MASTER-PROMPT.md) | The full guide + copy-paste **master prompt** for Cursor, Claude Code, or similar tools |

### Highlights inside the master prompt

- **Niches people actually pay for** — forced spend, budget keywords, cart/AOV math (not SEO volume alone)
- **AI prompts for Amazon commission rates** — copy-paste Prompts A/B/C so your agent pulls **current** US category fees before you pick a vertical
- **X distribution (@mattmerrick16)** — articles, build-in-public, repo as “free sauce,” Reddit-first traffic, no paid ads; includes tweet templates and Phase 11 in the agent prompt

## How to use it

1. Open [`AFFILIATE-SITE-MASTER-PROMPT.md`](./AFFILIATE-SITE-MASTER-PROMPT.md).
2. Fill in the **Project inputs** section at the top of the agent prompt (niche, domain, budget tiers, Amazon tag, etc.).
3. Copy the entire fenced block labeled **“AGENT PROMPT (start here)”** into your agent.
4. Run **phase by phase** — start with **Phase 0 (niche research)** before any scaffold. Use the **“people pay” checklist** and **Amazon fee AI prompts** before picking a niche. The agent should produce `docs/niche-research.md`, `docs/amazon-commission-research.md`, and a keyword matrix before writing app code.
5. Use [Toys Under](https://www.toysunder.com/) as the UX/reference implementation while you build.
6. Plan launch distribution with **Phase 11** — promote on [@mattmerrick16](https://x.com/mattmerrick16) (articles, repo link, 1–2 posts/day) plus Reddit; see Appendix G for tweet drafts.

## What the Toys Under playbook actually is (short version)

- **Curated catalog** (~200 items), not an Amazon scrape.
- **Budget-first navigation** ($10 / $25 / $50 / $100 / $150 aisles).
- **Pillar guides** (“best by age”, “birthday gifts”) plus **programmatic guides** (budget × age × category).
- **Product pages** at `/toys/{slug}` with human blurbs and outbound affiliate links.
- **Live pricing on Amazon** — tiers on-site, “see today’s price” for accuracy and compliance.
- **SEO graph**: sitemap, internal links, optional locales (`/es`, `/de`, `/fr` on Toys Under).

The master prompt reverse-engineers that structure so you can swap niche, audience, and taxonomy and still get the same growth mechanics.

## Who this is for

- Builders cloning the **ToysUnder-style** affiliate model in another vertical (gear, crafts, pantry, tools, etc.).
- Anyone who wants the “free sauce”: research rubric, URL taxonomy, data model, curation workflow, launch checklist, and compliance reminders — in one long prompt.

## License / disclaimer

- You are responsible for your own **Amazon Associates** compliance, disclosures, and account approval.
- Commission rates and program policies change; verify on Amazon’s site before you rely on revenue math in the doc.

## Contributing

Improve the prompt if you find gaps: niche research steps, compliance notes, or templates that worked for your launch. Keep this repo focused on the playbook, not a specific production codebase.