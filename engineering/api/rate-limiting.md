---
id: rate-limiting
title: "API rate limiting"
tags: [api, architecture]
updated: 2026-10-11
sources:
  - https://github.com/acme/api/pull/922
---
Public endpoints are limited per API key: 100 requests per 10 seconds, 5,000 per hour. Search is stricter at 10 per 10 seconds. A limited request gets 429 with `Retry-After`. Owner: [[dana-k]].

## Timeline
- 2026-10-11: Search endpoint limit added; review asked for a cap on retries (Dana K, PR #922).
