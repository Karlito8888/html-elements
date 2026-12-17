# html-elements

`https://html.charmaweb.com`, remote `Karlito8888/html-elements`, branch `main`. Project
card: `~/.omp/agent/bank/html-elements.md`. Sibling of `~/Bureau/css` with the same mechanics
(sync, previews, showcases, deployment).

## Commands

```bash
vp run sync     # download the sources, rewrite data/elements.json and data/sources.json
vp run validate # send every showcase to the W3C Nu HTML Checker (network; by hand, not in CI)
vp run dev      # http://localhost:4340
vp run gate     # astro check && vp check && astro build
vp run preview  # serve dist/ on 4340 (daemonized: `vpx astro preview stop`)
```

- `vp check` covers Oxfmt and Oxlint through `vite.config.ts` (`src/showcases/`, `data/` and
  `wrangler.jsonc` are left unformatted); `.astro` files are covered by `astro check` only.
- `scripts/*.ts` use Bun APIs, so the `sync` and `validate` scripts run them with `bun`.

## Data

- `scripts/sync.ts` is the only writer of `data/`; `src/data.ts` holds the types both sides share.
- `data/sources.json` changes on almost every run; the weekly `scripts/sync-pr.sh` (user timer
  `html-sync.timer`, Monday 06:00 UTC) opens a pull request only when `data/elements.json` changes.
- Read `docs/agents/showcases.md` when changing the sync parsing, a section showcase or the
  preview X-ray: it holds the source table, the showcase build contract and the `validate`
  tolerances.

## Deployment

Cloudflare Worker `html-elements` in the `charmaweb11@gmail.com` account, deployed by
Cloudflare Workers Builds on every push to `main` (build `vp run gate`, settings in the
dashboard, Settings > Build).

## Licences

Code MIT (`LICENSE`). Content quotes WHATWG (CC BY 4.0), MDN prose (CC BY-SA 2.5), MDN code
examples and browser-compat-data (CC0), web-features (Apache 2.0); the site content is
therefore CC BY-SA 2.5, credited in the footer.
