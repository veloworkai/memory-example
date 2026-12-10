---
id: posthog-read-sanitization
title: "PostHog reads are sanitized by allowlist"
tags: [posthog, connectors, privacy, policy]
updated: 2026-12-10
sources:
  - https://github.com/veloworkai/velo/pull/267
---
What a PostHog tool returns to an agent is built from allowlists (`posthog-sanitize.ts`), not by stripping fields, so a field PostHog adds later does not reach the agent. An exception event keeps its exception types, messages and frames, fingerprint, library, browser, OS, release, session id and page URL with its query removed. IP, geo, person properties and `distinct_id` are dropped. A person keeps email, name and initial browser, OS and referring domain, and at most 10 distinct ids.

In audit rows, error text, person properties and distinct ids, and `run_query` rows are redacted (`auditRedact`). `run_query` truncates to `max_rows`, and PostHog caps queries at 10 s and 3 concurrent.

See [[posthog-connector]].

## Timeline
- 2026-12-10: PR #267 merged with the allowlist sanitizer and audit redaction (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
