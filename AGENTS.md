# yordan-website: portfolio site (Astro, GitHub Pages) for a costume designer. Docs map: [docs/README.md](docs/README.md)

## Rules
- Project photos go in `src/assets/work/<slug>/` (lowercase extensions) and are optimised at build; never link them directly. Videos go in `public/work/<slug>/`, re-encoded to H.264 (HEVC doesn't play in Firefox or most Chrome).
- `materials/incoming/` holds raw client deliveries (zips); don't open, unpack or publish them.
- Links must go through `src/lib/url.ts` so they work under the GitHub Pages sub-path.

## Verify
- `npm run build`: builds the site (CI runs it on push to `main`).

## Gotchas
- Without the `BASE_URL` / `SITE_URL` repository variables the site builds for `/<repo>/`; test with `BASE_URL=/yordan-website/ npm run build`.
