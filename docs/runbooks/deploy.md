---
type: runbook
title: Deploy and custom domain (draft)
updated: 2026-12-09
---

# Deploy and custom domain (draft)

Drafted from the README and `.github/workflows/deploy.yml`; review before relying on it.

## Normal deploy
1. Merge to `main` (via pull request). The workflow `Deploy to GitHub Pages` builds and publishes.
2. Check: the workflow run is green and the `github-pages` environment shows the new deployment URL.
3. Re-deploy without a change: run the workflow manually (`workflow_dispatch`).

## Local build
- `npm ci`, then `npm run build` (output in `./dist/`, not committed).
- Test the Pages sub-path: `BASE_URL=/yordan-website/ npm run build && BASE_URL=/yordan-website/ npm run preview`.

## Custom domain
1. Repo settings, Pages: enter the domain and follow GitHub's DNS instructions.
2. Settings, Secrets and variables, Actions, Variables: add `SITE_URL` (`https://<domain>/`) and `BASE_URL` (`/`).
3. Re-run the deploy workflow.
4. Check: the site loads on the domain with images and links working.
5. Rollback: delete the two variables and re-run the workflow; the site builds for the `github.io` sub-path again.

## Adding a project
See the README, "Adding a project".
