# Getting Started

## Prerequisites

- Node.js 24 (`engines.node` is `>=24.0.0`; `.nvmrc` contains `24`, so `nvm use` picks it up)
- npm (the README names npm 11)

## Clone and install

```bash
git clone https://github.com/dawidolko/Fleetscope-Platform-SvelteKit.git
cd Fleetscope-Platform-SvelteKit
npm ci
```

## Run and build

```bash
npm run dev        # vite dev
npm run build      # vite build into build/, then write-redirects and stamp-sw
npm run preview    # vite preview on port 4173
npm run serve      # serve build/ at http://localhost:4791
```

## Quality checks

```bash
npm run check:secrets   # credentials scan over tracked files
npm run typecheck       # svelte-kit sync + svelte-check --fail-on-warnings
npm run lint            # eslint .
npm run lint:fix
npm run format          # prettier --write .
npm run format:check
npm test                # test:unit (node --test tests/unit/*.test.mjs) + test:data
npm run verify          # secrets, typecheck, lint, format:check, test, build
```

Browser suites use Playwright against a running `npm run serve` on port 4791:

```bash
npm run test:browser      # test:theme + test:interaction + test:layout + test:a11y
npm run test:theme
npm run test:interaction
npm run test:layout
npm run test:a11y
npm run test:crawl
```

Playwright needs Chromium installed (`npx playwright install chromium`), as CI does.

## Refreshing data locally

```bash
npm run fetch:all          # cepik-stats, eurostat, cepik-api in order
npm run fetch:cepik-stats
npm run fetch:eurostat
npm run fetch:cepik-api
npm run test:data          # shape check of data/*.json
```

No API keys are needed; all sources are public.

## Other scripts

- `npm run geo:build` rebuilds the map outlines (`.tools/scripts/build-boundaries.mjs`, run by hand).
- `npm run brand:assets` regenerates icons.
- `npm run screenshots` takes README screenshots (`TEST_BASE_URL`, default `http://localhost:4791`).
