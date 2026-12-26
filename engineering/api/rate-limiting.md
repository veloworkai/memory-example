---
type: System
title: API rate limiting
description: "Public endpoints are limited per API key: 100 requests per 10 seconds, 5,000 per hour."
tags:
  - api
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/283#issuecomment-7849121225
    title: veloworkai/velo#283
  - resource: https://github.com/veloworkai/velo/pull/283
    title: veloworkai/velo#283
  - resource: https://github.com/veloworkai/velo/pull/245
    title: veloworkai/velo#245
  - resource: https://github.com/acme/api/pull/922
    title: acme/api#922
---
Public endpoints are limited per API key: 100 requests per 10 seconds, 5,000 per hour. Search is stricter at 10 per 10 seconds. A limited request gets 429 with `Retry-After`. Owner: [dana-k](/people/dana-k.md).

Separately, veloworkai/velo has a per-person sustained limit on its own API: 6,000 requests per 10 minutes, raised from 1,200 in veloworkai/velo#245 (merged). Reason: one Runs tab polling a live run already used about 900 of the old limit, so a second tab locked the person out.

**A route with its own `@Throttle` limit counts in its own bucket** (veloworkai/velo#283, merged 2026-12-18). The throttler guard (`velo-throttler.guard.ts`) keys such a route by its handler. Before, the run-file download shared the caller's bucket, so its 429 blocked every later call from the container for a minute; mail attachments use the same download route, so this was live on main. The guard reads `@nestjs/throttler`'s internal metadata key `THROTTLER:LIMIT`, which the library does not export. `velo-throttler.guard.test.ts` applies the real `@Throttle` decorator and fails if an upgrade renames the key, so the risk shows up in CI, not in production. The same PR's frontend docs also cite a per-caller limit of 60 requests in 10 seconds, the reason the Runs page does not poll every section (see [runs-page-reads](/engineering/web/runs-page-reads.md)); how it relates to the 6,000 per 10 minutes above is not stated there.

## Timeline
- 2026-10-11: Search endpoint limit added; review asked for a cap on retries (Dana K, PR #922).
- 2026-11-30: Noted the per-person limit change proposed from 1,200 to 6,000 requests per 10 minutes (shahafa, veloworkai/velo#245, a PR description, no URL given).
- 2026-11-30: PR merged, so the per-person limit is now 6,000 requests per 10 minutes (shahafa, [veloworkai/velo#245](https://github.com/veloworkai/velo/pull/245)).
- 2026-12-18: PR #283 merged: a route with its own `@Throttle` limit gets its own bucket, so the run-file download's 429 no longer blocks the caller's other calls (Nikita Turov / nturov-codo-tech, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283), [comment](https://github.com/veloworkai/velo/pull/283#issuecomment-7849121225)).
