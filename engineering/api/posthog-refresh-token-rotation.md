---
id: posthog-refresh-token-rotation
title: "PostHog refresh token rotation"
tags: [posthog, connectors, oauth, gotcha]
updated: 2026-12-09
sources:
  - https://github.com/veloworkai/velo/commit/863570f924201f423ecc63b8162f5cd771e91240
  - https://github.com/veloworkai/velo/pull/267
---
PostHog rotates the refresh token on every use and retires the old one after a short grace. Reusing a retired one revokes the whole grant. The API and the worker are separate processes and both reach the token (tool calls, and the 30-minute refresh sweep), so a plain refresh in either one can lose the connection.

As proposed in PR #267 (open and unmerged as of 2026-12-09), `PostHogTokenService.refresh` takes two locks: a single-flight per org inside the process, and a cross-process Postgres advisory lock (`pg_advisory_xact_lock(hashtextextended('posthog:refresh:<org>', 0))`, released at commit). Under the lock it re-reads the tokens, and if the vault already holds a fresh token other than the one that failed, it uses that with no call. Otherwise it refreshes and writes the rotated pair before returning the new access token, because the new pair exists nowhere else. The write is retried twice (250 ms, then 1 s). A write that still fails is a `ConnectorError` telling the person to sign in again, and an error is logged. `invalid_grant` is an `AuthError` (the connection reads `auth_failed`); a transport error or a 5xx stays a plain retryable error.

Known caveat: Velo's review bot left an open medium finding on the PR. If all three writes fail, the old refresh token is retired and the new one is lost, so the grant is still lost.

See [[posthog-connector]].

## Timeline
- 2026-12-09: PR #267 added the lock and the rotated-pair write; the push added two retries and the sign-in-again error. The review bot flagged the all-writes-fail case as an open medium finding (Nikita Turov / nturov-codo-tech, [commit 863570f9](https://github.com/veloworkai/velo/commit/863570f924201f423ecc63b8162f5cd771e91240), [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
