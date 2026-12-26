---
type: System
title: "PostHog alerts setup: Velo adds the destinations"
description: Velo can add its alert destination to PostHog projects itself, or remove it, after a one-time authorization with the alerts client (hog_function:write).
tags:
  - posthog
  - connectors
  - webhooks
  - oauth
generated:
  by: process:velo-librarian
  at: 2026-12-10
sources:
  - resource: https://github.com/veloworkai/velo/pull/267
    title: veloworkai/velo#267
---
Velo can add its alert destination to PostHog projects itself, or remove it, after a one-time authorization with the alerts client (`hog_function:write`). The routes are `POST /connectors/posthog/alerts-setup` (a session route that answers the consent URL) and `GET /connectors/posthog/alerts-callback` (public). One authorization covers at most 20 projects, for `purpose: 'setup'` or `'teardown'`.

- The state JWT carries `scope: 'posthog-alerts'` and lives 5 minutes. The base installer refuses it, and the reverse holds.
- The alerts token is kept in memory and never written to the vault. It is revoked right after use (refresh token, then access token, each retried once). If both revokes fail an error is logged naming the org, because the refresh token lives 30 days.
- Each project is handled on its own, so one failure does not stop the rest. Setup creates one HTTP Webhook destination with the same URL, secret and body as the manual setup, and skips a project that already has one. Teardown soft-deletes the destination (a 404 counts as removed).
- Each destination is recorded in `alertDestinations` as soon as PostHog creates it. If the record cannot be written, the destination is deleted again and the project reports failure, because unrecorded it would send unseen and a retry would add a duplicate. A removal whose record cannot be dropped also fails, and a retry removes it again.
- A grant in a different region than the connection's is `wrong_region`. Without the alerts client for the connection's region the setup route is a 422, and the manual webhook still works.

Use **Remove alerts** before disconnecting: [posthog-disconnect-leaves-destinations](/engineering/api/posthog-disconnect-leaves-destinations.md). See [posthog-connector](/engineering/api/posthog-connector.md).

## Timeline
- 2026-12-10: PR #267 merged with the alerts setup flow, including record-or-delete for destinations (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
