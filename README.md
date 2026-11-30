# applejacksolutions.com

Marketing site for Applejack Solutions. Plain static HTML — **no build step**.
The whole site is currently one file: `public/index.html`.

Set up 2026-11-29 (Scott + Claude). This README is the source of truth for how hosting, DNS
and the preview workflow are wired. Update it when any of that changes.

---

## Repo layout

| Path | What it is |
|------|------------|
| `public/` | **Everything that gets published.** Add pages, images, CSS here. Nothing outside this folder is served. |
| `public/index.html` | The home page (originally exported from a Claude artifact). Self-contained; only external dependency is Google Fonts (Geist). |
| `docs/` | Internal notes. Not published. |
| `docs/dns-backup-2026-11-29.md` | Snapshot of every DNS record *before* we pointed the domain at Cloudflare, plus rollback steps. |
| `wrangler.jsonc` | **Unused leftover** from a first attempt on Cloudflare Workers. Cloudflare Pages ignores it (build log warns "not valid… skipping"). Safe to delete. |

## How to make changes

1. Create a branch (e.g. `new-hero`) in GitHub Desktop or `git checkout -b new-hero`.
2. Edit files under `public/`, commit, push.
3. Within ~1 min Cloudflare publishes a **private preview** at `https://<branch>.website-59m.pages.dev`
   (branch names are lower-cased; `/` and odd characters become `-`).
4. Share that link with your partner. Sign in with an `@applejacksolutions.com` email (a login code is emailed).
5. When you're both happy, merge into `main` → it goes **live and public** within ~1 min.

**Merging to `main` = publishing.** Don't merge unfinished work.

## What's public vs. private

| URL | Who can see it |
|-----|----------------|
| `https://www.applejacksolutions.com` | Public — the live site (`main`) |
| `https://applejacksolutions.com` | Public — redirects to `www` |
| `https://website-59m.pages.dev` | Public — same live site on Cloudflare's address |
| `https://<branch>.website-59m.pages.dev` | **Sign-in required** (branch previews) |
| `https://<hash>.website-59m.pages.dev` | **Sign-in required** (per-deployment URLs) |

The GitHub repo's own visibility is separate — keep it private if drafts shouldn't be readable.

---

## Hosting: Cloudflare Pages

- Cloudflare account: `Scott@applejacksolutions.com`
- Workers & Pages → Pages project **`website`**, connected to GitHub `Applejack-Solutions/website`
- Build settings: framework **None**, build command **(empty)**, build output directory **`public`**, root directory (empty)
- Production branch: `main`, automatic deployments on
- Preview branches: **All non-production branches** get a preview deployment
- Custom domain on the project: `www.applejacksolutions.com` (Active, SSL by Cloudflare)
- Cost: free tier

### Preview access (Cloudflare Access / Zero Trust)
- Turned on via Pages project → Settings → General → **Preview access → Restrict previews**.
- This created an Access application *"website - Cloudflare Pages"* protecting `*.website-59m.pages.dev`
  (previews + deployment URLs; **not** the production `website-59m.pages.dev` or the custom domain).
- Policies on that application:
  1. *Allow Members - Cloudflare Pages* — anyone who is a member of the Cloudflare account (auto-created)
  2. *Applejack team emails* — Include: emails ending in `@applejacksolutions.com`
- Login method: one-time PIN emailed to the address.
- To allow someone outside the domain: Zero Trust → Access → Applications → *website - Cloudflare Pages* → add a policy (Include → Emails → their address).
- Note: Zero Trust showed a "choose a plan" prompt after setup. Access was already enforcing without it; the free plan (≤50 users) is enough if Cloudflare insists later.

---

## Domain & DNS: Squarespace

- **Registrar and DNS host: Squarespace** (account.squarespace.com → Domains → applejacksolutions.com). Changes need Scott's 2FA.
- Nameservers are Squarespace's own (NS1 `*.nsone.net` + `ns0X.squarespacedns.com`). Squarespace labels them "custom nameservers"
  and says records are inactive — **ignore that; the records on the DNS Settings page are live** (verified with dns.google).
- We did **not** move DNS to Cloudflare. That's why the bare domain uses Squarespace forwarding instead of pointing at Cloudflare directly.

### Records we changed (2026-11-29)
| Change | Record |
|--------|--------|
| Deleted | Preset **"Squarespace Defaults"** (4 × `A @` to Squarespace IPs + `CNAME www → ext-sq.squarespace.com`). Full values in `docs/dns-backup-2026-11-29.md`. |
| Added (custom record) | `CNAME www → website-59m.pages.dev` |
| Added (domain forwarding) | `applejacksolutions.com` → `https://www.applejacksolutions.com`, **302 temporary**, **paths kept**. Squarespace auto-created a *"Squarespace Domain Forwarding"* preset of 4 × `A @` records for this. |

Switch the forward to **301 permanent** once the site is final (Squarespace → Domains → Website → Domain forwarding → Edit → Advanced).

### Records we did NOT touch
- **Email is Zoho Mail**: MX `mx.zoho.com` / `mx2` / `mx3`, SPF TXT, DKIM (`zoho._domainkey`, `zoho2._domainkey`), `mail` and `zb14746651` CNAMEs.
  Never delete these when editing DNS.
- `_domainconnect` CNAME (Squarespace preset).

### Rollback
To put the old Squarespace setup back: delete the forwarding rule and the `www` CNAME, then Squarespace → DNS → Add Preset → *Squarespace Defaults*.

---

## Gotchas / history
- First deploy accidentally went to a Cloudflare **Worker** (Cloudflare's new default flow) and published repo files like `README.md`. That Worker was deleted; we use **Pages** because it supports a CNAME from Squarespace DNS.
- If Build output directory is ever blank, Pages publishes the repo root: the home page 404s and `README.md` becomes public. It must be `public`.
- Unknown paths currently serve the home page (Pages default for sites without a `404.html`). Add `public/404.html` if you want a real not-found page.
- The "Open the box" contact section has **no backend** yet — needs Formspree / similar or a `mailto:` before launch.
