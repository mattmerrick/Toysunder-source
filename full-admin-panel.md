---
canonical: https://mattmerrick.com/playbook/full-admin-panel.md
author: Matthew Merrick
site: https://mattmerrick.com
playbook: Catalog admin (extension)
requires: https://mattmerrick.com/playbook/full-site-setup.md
format: full-spec
reference: https://github.com/mattmerrick/Toysunder-source
---

# Matthew Merrick — Admin panel (extension)

**Canonical URL:** `https://mattmerrick.com/playbook/full-admin-panel.md`

Run this **after** [full-site-setup.md](https://mattmerrick.com/playbook/full-site-setup.md). Adds **password-protected** catalog operations — not the mattmerrick.com local-business admin (different product).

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