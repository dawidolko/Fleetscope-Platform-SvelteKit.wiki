# FAQ

### Why are "Cars like mine" and the county views empty?

They depend on the CEPiK API. On 2026-12-01 every endpoint answered `504` (`API-ERR-100001`), so those views show a "not responding" notice with the date of the last attempt. The monthly job retries and fills them in on its first successful run. See [.docs/data-sources.md](https://github.com/dawidolko/Fleetscope-Platform-SvelteKit/blob/main/.docs/data-sources.md).

### How fresh is the data?

The fetch workflow runs at 05:23 UTC on the 3rd of each month. The ministry publishes a month's CEPiK statistics at the end of the following month, so the run on the 3rd picks up the month before last. Eurostat tables are mostly annual.

### Do I need API keys?

No. All sources are public and `.env.example` lists no variables.

### Which Node version is required?

Node 24 or newer (`engines` and `.nvmrc`). CI also runs Node 24.

### The browser tests fail with a connection error.

They expect the built site on http://localhost:4791. Run `npm run build` and `npm run serve` first, and install Chromium with `npx playwright install chromium`.

### Why does the CEPiK API fetch lower TLS security?

The api.cepik.gov.pl server negotiates TLS with a 1024-bit Diffie-Hellman key, which Node rejects by default. The job lowers the OpenSSL security level for that host only.

### What happens if a source changes its format?

`npm run test:data` runs before anything is committed, so the workflow fails and the previous snapshot stays live.

### Can I embed a view?

Yes. Filters live in the URL, and `?embed=1` hides the header and footer for use in an iframe.

### Which language is the default?

Polish at `/`, English under `/en/`. All strings are in `lang/pl.json` and `lang/en.json`; a unit test checks that both have the same keys.
