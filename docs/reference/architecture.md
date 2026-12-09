---
type: reference
title: Architecture (draft)
updated: 2026-12-09
---

# Architecture (draft)

Drafted from the README and `.github/workflows/deploy.yml`; review before relying on it.

Portfolio site for a costume designer: a static [Astro](https://astro.build) site, built to `dist/` (not committed)
and deployed to GitHub Pages.

## Layout
- `src/data/projects.ts`: all portfolio projects and the two columns (`film`, `theatre`).
- `src/assets/work/<slug>/`: project photos, optimised at build (resized, converted to WebP); never link them directly.
- `src/assets/`: hero poster and portrait.
- `src/components/`: Hero (name and water reflection), Work (two card stacks), About, Contact.
- `src/pages/index.astro`: home page. `src/pages/work/[slug].astro`: one page per project.
- `src/lib/url.ts`: prefixes links with the deploy base path.
- `public/`: files served as-is (hero videos, project videos, favicon).
- `materials/incoming/`: raw client deliveries, not published.

## Base path and site URL
The build reads `BASE_URL` and `SITE_URL`. Without the repository variables of the same name they default to
`/<repo>/` and `https://<owner>.github.io/<repo>/` (the GitHub Pages sub-path). With a custom domain they are
`/` and `https://<domain>/`.

## Deploy
`.github/workflows/deploy.yml` runs on push to `main` and on manual dispatch: `npm ci`, `npm run build` (Node 22),
upload `./dist` as the Pages artifact, then deploy it to the `github-pages` environment.

Open work: [backlog](backlog.md).
