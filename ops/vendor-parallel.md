---
type: Vendor
title: Vendor Parallel
description: Parallel provides the search API behind the agent web.search tool (see web-search-for-agent-runs).
tags:
  - vendor
  - parallel
  - aws-marketplace
  - web-search
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/242
    title: veloworkai/velo#242
---
Parallel provides the search API behind the agent `web.search` tool (see [web-search-for-agent-runs](/decisions/web-search-for-agent-runs.md)). Velo is billed through its AWS Marketplace Parallel subscription. The key (`API_KEY` at `/global/parallel/` in Infisical, Production) must come from the Marketplace "All APIs" listing, which uses `api.parallel.ai`. A key from the Search API listing works only against `api-aws.parallel.ai`, so using it with the wrong host fails. Check the listing and host match when rotating the key. See [runbook-rotate-api-keys](/ops/runbook-rotate-api-keys.md) for general rotation.

The key is written by the CLI's `parallel` connector (`packages/cli/src/connectors/parallel/`). It is not a customer-installable platform, in the same shape as the `anthropic` connector: one secret field, no install dance. Its install notes repeat the cost (about $1 per 1,000 searches, billed to Velo) and the "All APIs" listing requirement. PR veloworkai/velo#242 merged into main on 2026-11-30.

## Timeline
- 2026-11-29: Key and host gotcha recorded from the PR description (shahafa, veloworkai/velo#242 "Add web.search: Velo-paid web search for agent runs").
- 2026-11-30: CLI `parallel` connector added to the PR; it writes the key to `/global/parallel/` and its install notes repeat the cost and listing gotcha (Nikita Turov, commit 30ee6a3 on veloworkai/velo#242).
- 2026-11-30: PR #242 merged (nturov-codo-tech, [veloworkai/velo#242](https://github.com/veloworkai/velo/pull/242)).
