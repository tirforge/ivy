# Development — ivy

Ivy — AI-powered daily blog (blog.aaruvi.com). Jekyll source lives in `blog-source/` (`Gemfile`, `_config.yml`), with a Cloudflare worker (`cloudflare-worker.js`) at the root.

## Commands (from this repo's manifests)

- `npm run dev` — `wrangler dev`
- `npm run deploy` — `wrangler deploy`
- `npm run typecheck` — `tsc --noEmit`
- install first: `npm install`
- Cloudflare Worker: `cd worker && npx wrangler dev` (local) / `npx wrangler deploy` (publish)

## Editing

- Keep changes scoped; read the nearest README/manifest before editing a subsystem.
- Regenerate this docs folder when layout or run commands change (it mirrors the committed tree at generation time).
