# Fleetscope

![Fleetscope: a picture of the project above a band with its logo, its name and fleetscope.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Fleetscope-Platform-SvelteKit/images/banner.jpg)

Fleetscope turns official vehicle registration statistics into maps, register cards and tables: how many cars Poland registers each month and where, how fast plug-in cars are growing, how the Polish fleet compares with the rest of Europe, and how many cars like yours were registered. It is published in Polish (at `/`) and English (at `/en/`).

There is no backend and no tracking. A scheduled GitHub Actions job fetches the sources once a month and commits JSON snapshots to `data/`; every page is prerendered from them by SvelteKit and served by GitHub Pages. Every screen names its source, the period it covers and the date of the last fetch.

**Live site:** https://fleetscope.dawidolko.pl

## Features

- **Dashboard** with a dial for the plug-in share of new cars against the EU average, an odometer of the Polish car fleet and two years of monthly registrations.
- **Poland map** of voivodeships coloured by first registrations, registrations per 1,000 inhabitants, change year on year, or cars per 1,000 inhabitants.
- **Registrations** for every month since January 2014, 17 vehicle types and 16 voivodeships.
- **The electric curve** (BEV, PHEV, non-plug hybrids) for any EU or EFTA country.
- **Europe side by side**: car density, fuel shares, fleet age for 31 countries and NUTS 2 regions.
- **Cars like mine** (make, model, year by voivodeship) from the CEPiK API, shown once that API responds (see [[FAQ]]).
- Filters live in the URL; `?embed=1` hides header and footer for an iframe.
- Every map and chart has a table with the same figures; WCAG 2.2 AA is checked with axe in CI.

![The Fleetscope dashboard in the light theme](https://raw.githubusercontent.com/dawidolko/Fleetscope-Platform-SvelteKit/main/docs/readme/home-light.webp)

![The electric curve for Poland with the dial, the readouts and the yearly chart](https://raw.githubusercontent.com/dawidolko/Fleetscope-Platform-SvelteKit/main/docs/readme/electric-light.webp)

## Data sources

CEPiK statistics on dane.gov.pl, the CEPiK API (api.cepik.gov.pl), Eurostat and Eurostat GISCO NUTS 2024 outlines. Details: [.docs/data-sources.md](https://github.com/dawidolko/Fleetscope-Platform-SvelteKit/blob/main/.docs/data-sources.md).

## Tech stack

From [package.json](https://github.com/dawidolko/Fleetscope-Platform-SvelteKit/blob/main/package.json):

- SvelteKit ^2.70.4 with `@sveltejs/adapter-static`, Svelte ^5.59.2, TypeScript ^5.9.3, Vite ^7.3.8
- MapLibre GL ^6.20.0 (choropleths from local GeoJSON, no tile server), Apache ECharts ^6.1.0
- ESLint 9, Prettier 3, svelte-check, `node:test`, Playwright with `@axe-core/playwright`
- Node.js >= 24 (`engines`, `.nvmrc` = 24)

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT for the code. The data belongs to its sources and is used under their terms.
