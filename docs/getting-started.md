# Getting started — ivy

Ivy — AI-powered daily blog (blog.aaruvi.com). Jekyll source lives in `blog-source/` (`Gemfile`, `_config.yml`), with a Cloudflare worker (`cloudflare-worker.js`) at the root.

## Prerequisites (detected from this repo)

- Languages: HTML, TypeScript, Python, SCSS, JavaScript, Ruby, Shell
- Manifests present: /package.json, /wrangler.toml, blog-source/Gemfile, nanobot-archive/nanobot/requirements.txt

## Install & run

- `npm run dev` — `wrangler dev`
- `npm run deploy` — `wrangler deploy`
- `npm run typecheck` — `tsc --noEmit`
- install first: `npm install`
- Cloudflare Worker: `cd worker && npx wrangler dev` (local) / `npx wrangler deploy` (publish)

## Configuration (variable names only, from the repo's own template)

- No `.env.example`/config template detected — check the repo README for configuration.

Copy the template (e.g. `.env.example` → `.env.local`) and fill in your own
values locally. Never commit real secrets.
