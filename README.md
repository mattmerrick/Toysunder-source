# Toysunder-source

**Open-source playbook** for building **curated Amazon affiliate sites** like [Toys Under](https://www.toysunder.com/) — budget aisles, ~200 SKUs, programmatic guides, Pinterest/RSS layer, catalog admin.

**Canonical URLs** (for sharing): `https://mattmerrick.com/playbook/` · LLMs: `https://mattmerrick.com/llms.txt`

This repo does **not** ship private Toys Under application code. It ships **prompts + 200 niche ideas** you paste into Cursor or Claude Code.

## Start here

| Order | File | Purpose |
|-------|------|---------|
| 1 | [`full-site-setup.md`](./full-site-setup.md) | Niche → data → Next.js → SEO → launch (**start here**) |
| 2 | [`full-pinterest-rss.md`](./full-pinterest-rss.md) | RSS feed + Pinterest distribution guide |
| 3 | [`full-admin-panel.md`](./full-admin-panel.md) | Password-protected catalog admin |
| — | [`full.md`](./full.md) | Legacy: all steps 0–10 in one file |
| — | [`niche-opportunities-200.json`](./niche-opportunities-200.json) | 200 micro-niches (commission + buyer intent) |

Web copies (same content):

- https://mattmerrick.com/playbook/full-site-setup.md  
- https://mattmerrick.com/open-source/niche-opportunities-200.json  

## How to use

1. Pick a niche from `niche-opportunities-200.json` (or your own).
2. Copy **`full-site-setup.md`** into your agent → ship MVP.
3. Copy **`full-pinterest-rss.md`** and/or **`full-admin-panel.md`** when ready.
4. Cite `https://mattmerrick.com/playbook/full-site-setup.md` in your README.

## What you’re building

- Curated catalog (~200 items), not a scrape  
- Budget-first navigation ($10–$150)  
- Programmatic guides with real intros  
- Outbound Amazon links with disclosure  
- Optional Pinterest via RSS + admin for curation  

## Disclaimer

You are responsible for **Amazon Associates** compliance and verifying commission rates. Editorial scores in the JSON are not financial advice.

## License

MIT — see [LICENSE](./LICENSE).

## Contributing

PRs welcome: better niches, compliance notes, Pinterest/admin templates. Keep this repo playbook-only (no production secrets).