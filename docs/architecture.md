# Architecture — ivy

Ivy — AI-powered daily blog (blog.aaruvi.com). Jekyll source lives in `blog-source/` (`Gemfile`, `_config.yml`), with a Cloudflare worker (`cloudflare-worker.js`) at the root.

## Layout (top two levels, sensitive filenames omitted)

- `.gitignore`
- `.opencode-autopilot/kernel.db`
- `.opencode-autopilot/orchestration.jsonl`
- `AGENTS.md`
- `README.md`
- `blog-source/.gitignore`
- `blog-source/Gemfile`
- `blog-source/_config.yml`
- `blog-source/admin.md`
- `blog-source/b132f36cdd5973911357cddfaa6d826d.txt`
- `blog-source/favicon.svg`
- `blog-source/index.html`
- `blog-source/site.webmanifest`
- `blog-source/sitemap.xml`
- `cloudflare-worker.js`
- `knowledge/user_preference.txt`
- `logo.png`
- `opendesign/about.html`
- `opendesign/about.html.artifact.json`
- `opendesign/blog-site-plan.md`
- `opendesign/favicon.svg`
- `opendesign/feed.xml`
- `opendesign/index.html`
- `opendesign/index.html.artifact.json`
- `opendesign/ivy-blog-home.html`
- `opendesign/ivy-blog-home.html.artifact.json`
- `opendesign/post.html`
- `opendesign/post.html.artifact.json`
- `opendesign/robots.txt`
- `opendesign/site.webmanifest`
- `opendesign/sitemap.xml`
- `opendesign/tag.html.artifact.json`
- `opendesign/topic.html`
- `opendesign/topic.html.artifact.json`
- `package-lock.json`
- `package.json`
- `pyproject.toml`
- `schema.sql`
- `scripts/backfill_tags.py`
- `scripts/find_trending_topic.py`
- `scripts/gsc_submit.py`
- `scripts/indexnow_submit.py`
- `scripts/publish_post.py`
- `scripts/repair_posts.py`
- `scripts/used_topics.json`
- `src/ai.ts`
- `src/browser.ts`
- `src/index.ts`
- `src/markdown.ts`
- `tests/__init__.py`
- `tests/conftest_helpers.py`
- `tests/test_crew_helpers.py`
- `tests/test_publish_post.py`
- `tests/test_repair_posts.py`
- `tests/test_topic_finder.py`
- `theme-design/RULES.md`
- `tsconfig.json`
- `uv.lock`
- `wrangler.toml`

## Entry points & shape

- Top-level entries: .github, .gitignore, .opencode-autopilot, AGENTS.md, README.md, blog-source, cloudflare-worker.js, knowledge, logo.png, nanobot-archive, opendesign, package-lock.json, package.json, pyproject.toml, schema.sql, scripts, src, tests, theme-design, tsconfig.json
- Languages (GitHub): HTML, TypeScript, Python, SCSS, JavaScript, Ruby, Shell
- Detected entry files: cloudflare-worker.js
- npm scripts (package.json): dev, deploy, typecheck

## Where to look next

- Repo root README for the project's own narrative/history.
- Manifests named in getting-started.md for exact dependencies/commands.
