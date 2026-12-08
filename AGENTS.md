# AGENTS.md — orientation for agents working in this repo

This is the GitHub Pages **user site** repo (`madebydia.github.io`): a single
static landing page for Diana Park at [madebydia.com](https://madebydia.com).
No build step, no dependencies, no framework — `index.html` plus assets.

## Working here

- Edit `index.html` directly; there is nothing to compile.
- Test by serving the folder (`python3 -m http.server`) and checking desktop +
  mobile + dark mode. `llms.txt` summarizes the page for machines; keep it in
  sync with any link/title changes.
- Verify the live site after pushing: Pages deploys from `main`, and GitHub
  Pages builds can fail silently — confirm the deployed URL reflects the change
  before reporting done.

## Deploy

- Branch-based GitHub Pages from `main`; `CNAME` pins madebydia.com.
- No `.github/workflows/` — deployment is purely the Pages setting.
- Domain is behind the Cloudflare proxy: GitHub "Enforce HTTPS" is unavailable
  (`http://` serves 200, no redirect). Known; don't try to fix in-repo.
- Cloudflare manages robots.txt at the domain level and blocks GPTBot /
  ClaudeBot / Google-Extended, which conflicts with this repo's `llms.txt`.
  Owner decision; leave as-is unless she says otherwise.

## Directory map

- `index.html` — the whole page (Google Fonts, JSON-LD Person schema, OG/Twitter
  meta, Plausible). ~2KB of dead CSS remains from removed sections; harmless.
- `llms.txt` — machine-readable identity/link summary.
- `og.png`, `profile.png`, `rp-logo.png`, `bwyk-logo.png`, favicons — assets.
- `LICENSE` — repo license.

## Gotchas

- Project subpaths like `/codesnap/`, `/tdee/`, `/activity-dashboard/` are
  served from OTHER repos (GitHub project pages at the repo-name path). Don't
  add files here expecting them to appear at those paths.
- Keep the page minimal — it is intentionally concise; don't add sections.
