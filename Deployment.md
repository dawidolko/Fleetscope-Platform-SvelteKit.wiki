# Deployment

Hosted on GitHub Pages at https://fleetscope.dawidolko.pl. The domain comes from `static/CNAME`, which SvelteKit copies into `build/`. The Pages source is "GitHub Actions".

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/Fleetscope-Platform-SvelteKit/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`, and a dispatch from `fetch-data.yml` after a data commit.

Node version: `24` (workflow `env.NODE_VERSION`). Concurrency group `pages-deploy`.

1. **verify** (10 min): `npm ci`, `check:secrets`, `typecheck`, `lint`, `format:check`, `npm test`.
2. **test** (needs verify, 20 min): installs Chromium for Playwright (cached by version), `npm run build`, checks that `build/CNAME`, `build/index.html`, `build/en/index.html` and `build/sitemap.xml` exist, serves `build/` on port 4791, runs `test:theme`, `test:interaction`, `test:a11y`, then uploads `build/` as the Pages artifact.
3. **deploy** (needs test): `actions/deploy-pages@v4`.

A failure in any gate stops the deploy.

## Workflow: `fetch-data.yml`

File: [.github/workflows/fetch-data.yml](https://github.com/dawidolko/Fleetscope-Platform-SvelteKit/blob/main/.github/workflows/fetch-data.yml)

**Triggers**

- `schedule`: `cron: '23 5 3 * *'` (05:23 UTC on the 3rd day of every month)
- `workflow_dispatch`

**Steps** (Node 24, 90 min timeout, concurrency group `fetch-data`)

| Step | Command | Source |
| --- | --- | --- |
| CEPiK statistics | `npm run fetch:cepik-stats` | dane.gov.pl datasets 487 and 440 (yearly CSV files) |
| Eurostat | `npm run fetch:eurostat` | Eurostat datasets `road_eqs_carhab`, `road_eqs_carpda`, `road_eqr_carpda`, `road_eqs_carage`, `tran_r_vehst`, `demo_r_d2jan` |
| CEPiK API | `npm run fetch:cepik-api` | api.cepik.gov.pl |
| Check | `npm run test:data` | shape check of `data/` |

Each fetch step has `continue-on-error`, so one failing source keeps its previous snapshot and does not block the others. If `data/` changed, the job commits `chore(data): refresh the CEPiK and Eurostat snapshots`, rebases on `main`, pushes, and starts `deploy.yml` with `gh workflow run deploy.yml --ref main`. A final step marks the run failed if any source failed.

Permissions: `contents: write`, `actions: write`. Uses `github.token` as `GH_TOKEN`.

## Environment variables

`.env.example` contains no variables: no source needs a key. Variables used by tooling only:

| Name | Purpose |
| --- | --- |
| `GITHUB_SHA` | Set by Actions; `stamp-sw.mjs` uses it to version the service worker (falls back to a timestamp) |
| `PORT` | Port for `.tools/scripts/serve.mjs` when no argument is given (default 4791) |
| `TEST_BASE_URL` | Base URL for the screenshot script (default `http://localhost:4791`) |
| `GH_TOKEN` | Set from `github.token` in `fetch-data.yml` to trigger the deploy |
