# applejacksolutions.com

Static site for Applejack Solutions. The whole site is `public/index.html` — no build step. Only files in `public/` are published.

## Workflow
- `main` is the live site.
- Try changes on a branch; Cloudflare Pages gives each branch its own preview URL.
- Merge to `main` to publish.

## Hosting
Cloudflare Workers (static assets), connected to this repo. Deploy command: `npx wrangler deploy`. Settings live in `wrangler.jsonc`.
