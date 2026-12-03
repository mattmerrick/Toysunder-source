# Affiliate playbook — which file to paste

**Author:** [Matthew Merrick](https://mattmerrick.com) · **Example:** [toysunder.com](https://www.toysunder.com)

Copy **one** markdown URL into Cursor or Claude Code (select all → paste). The agent should run every step in **one chat** unless you tell it to stop.

---

## Pick your prompt

| You are… | Paste this URL | What happens |
|----------|----------------|--------------|
| **Idea Hub buyer** ($20) | [full-idea-hub-200.md](https://mattmerrick.com/playbook/full-idea-hub-200.md) | Attach `niche-opportunities-200.json`. **Agent picks** the best niche from 200, builds subcategories, ships site **with admin + RSS** (Toys Under style). |
| **You know your niche** | [full-your-niche.md](https://mattmerrick.com/playbook/full-your-niche.md) | Fill **Project inputs** at the top (niche, domain, Amazon tag). Agent researches **your** vertical and builds **Toys Under parity** + admin + RSS. |
| **General / flexible** | [full.md](https://mattmerrick.com/playbook/full.md) | Research + build + ship (Steps 1–10). Admin & Pinterest optional add-ons. |

---

## Idea Hub flow (agent picks everything)

1. Buy [Idea Hub](https://mattmerrick.com/idea-hub) → save `niche-opportunities-200.json` from email.
2. New repo in Cursor / Claude Code.
3. Paste **[full-idea-hub-200.md](https://mattmerrick.com/playbook/full-idea-hub-200.md)** + attach the JSON.
4. Say: *“Run all steps. You choose the niche from the JSON.”*
5. When the agent finishes **PLAYBOOK DONE**, follow **Your steps after the agent** below.

---

## Your-niche flow (you pick the area)

1. Open [full-your-niche.md](https://mattmerrick.com/playbook/full-your-niche.md).
2. Edit the **Project inputs** block (niche, domain, `AMAZON_ASSOCIATES_TAG`).
3. Copy the **entire file** into your agent.
4. Let it run Steps 1–13 (research → Toys Under–style site → admin → RSS → ship).

---

## Your steps after the agent (both full builds)

Do these yourself — the agent documents them in your project `README.md`:

| # | Task |
|---|------|
| 1 | Create [Amazon Associates](https://affiliate-program.amazon.com/) account; approve **your tag**. |
| 2 | Buy domain; set `NEXT_PUBLIC_SITE_URL` on Vercel. |
| 3 | Deploy; set env: `AMAZON_ASSOCIATES_TAG`, `ADMIN_PASSWORD`, analytics ID. |
| 4 | Log into `/admin` — add 3 products; confirm vet/publish flow. |
| 5 | Submit **sitemap** in Google Search Console. |
| 6 | Open Associates reports — confirm clicks use your tag. |
| 7 | Validate `/feed.xml`; set up Pinterest boards per `docs/pinterest-playbook.md`. |
| 8 | Week 1: run `docs/analytics-ritual.md` (Monday). |
| 9 | Execute `docs/distribution.md` (X/Reddit, no paid ads). |

---

## Optional add-ons (only if you used `full.md`)

- [full-pinterest-rss.md](https://mattmerrick.com/playbook/full-pinterest-rss.md)
- [full-admin-panel.md](https://mattmerrick.com/playbook/full-admin-panel.md)

---

## Step files (chunked paste)

`00-how-to-use.md` … `10-final-assembly.md` — one file per turn; wait for `STEP COMPLETE` between files.

---

## Support / sauce

- GitHub: [Toysunder-source](https://github.com/mattmerrick/Toysunder-source)  
- LLMs: [llms.txt](https://mattmerrick.com/llms.txt)