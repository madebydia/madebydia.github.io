# madebydia.com

Single-page identity and domain landing page for [madebydia.com](https://madebydia.com).

Built by [Diana Park](https://x.com/intent/user?screen_name=madebydia).

## Page

- `index.html` — concise homepage for Diana Park, with Build With Your Kid and an invitation to follow her work on X
- `llms.txt` — concise machine-readable identity and link summary

## Primary Links

- [Build With Your Kid](https://buildwithyourkid.com/12-weeks/) — 12-week computational thinking curriculum for ages 2–6
- [Shop](https://shop.buildwithyourkid.com) — Build With Your Kid books and resources
- [X / @madebydia](https://x.com/madebydia) — follow Diana’s work
- [Raising Pixels](https://blog.raisingpixels.dev) — occasional writing

## Tech

- Static HTML, no build step
- Google Fonts
- JSON-LD Person schema
- Open Graph and Twitter Card meta with `og.png`
- Plausible analytics
- GitHub Pages

## Deploy

- GitHub Pages **user site**: this repo is `madebydia.github.io`, so its output
  IS the root of madebydia.com (branch-based Pages deploy — no workflow file;
  Pages serves the tip of `main`). `CNAME` pins the custom domain.
- Everything else under madebydia.com (`/codesnap/`, `/tdee/`,
  `/pixelfoundery/`, ...) is a separate project-pages repo served at its
  repo-name path.
- madebydia.com resolves through the Cloudflare proxy, so GitHub's "Enforce
  HTTPS" is unavailable — `http://` serves 200 with no redirect. DNS-level
  fact, not fixable in this repo.
- Cloudflare also manages robots.txt for the domain and disallows GPTBot /
  ClaudeBot / Google-Extended — in tension with this repo's own `llms.txt`
  (owner decision, kept as-is).
- Known notes: sitemap.xml 404s (single page, near-moot); Plausible + the
  Cloudflare RUM beacon both fire (double analytics); ~2KB of dead CSS in
  `index.html` (dialog/vehicle/pdf-preview/.selected selectors with no markup).
- The page is deliberately concise (see README history) — keep edits minimal.

## Assets

- `og.png` — Open Graph image
- `profile.png` — avatar
- `rp-logo.png` — Raising Pixels logo
- `bwyk-logo.png` — Build With Your Kid logo
- `favicon.ico`, `favicon-*.png`, `apple-touch-icon.png` — favicons
