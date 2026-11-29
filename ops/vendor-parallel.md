---
id: vendor-parallel
title: Vendor Parallel
tags: [vendor, parallel, aws-marketplace, web-search]
updated: 2026-11-29
---
Parallel provides the search API behind the agent `web.search` tool (see [[web-search-for-agent-runs]]). Velo is billed through its AWS Marketplace Parallel subscription. The key (`API_KEY` at `/global/parallel/` in Infisical, Production) must come from the Marketplace "All APIs" listing, which uses `api.parallel.ai`. A key from the Search API listing works only against `api-aws.parallel.ai`, so using it with the wrong host fails. Check the listing and host match when rotating the key. See [[runbook-rotate-api-keys]] for general rotation.

## Timeline
- 2026-11-29: Key and host gotcha recorded from the PR description (shahafa, veloworkai/velo#242 "Add web.search: Velo-paid web search for agent runs").
