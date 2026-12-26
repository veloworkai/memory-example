---
type: System
title: PostHog webhook signing secrets
description: PostHog error-tracking alerts reach Velo at POST /webhooks/posthog?organizationId=<org>, signed with Standard Webhooks (5-minute timestamp tolerance).
tags:
  - posthog
  - connectors
  - webhooks
  - secrets
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-10
sources:
  - resource: https://github.com/veloworkai/velo/pull/267
    title: veloworkai/velo#267
  - resource: https://github.com/veloworkai/velo/commit/bcfcfdba974633ac6623cd82f916bba51d62141f
---
PostHog error-tracking alerts reach Velo at `POST /webhooks/posthog?organizationId=<org>`, signed with Standard Webhooks (5-minute timestamp tolerance). As shipped in PR #267 (merged 2026-12-10), each org has two signing secrets, and a delivery is authentic if either one signed it:

- `POSTHOG_WEBHOOK_SECRET` is minted at connect and used only in destinations Velo creates. No route returns it, and it is never shown. A reconnect keeps it.
- `POSTHOG_MANUAL_WEBHOOK_SECRET` is for destinations a person adds by hand in PostHog. It is made on demand by `POST /connectors/posthog/webhook-secret` and shown once, in the drawer. `GET /connectors/posthog/webhook` only reports whether one exists (`hasSigningSecret`).

Gotcha: making a new manual secret replaces the old one, so hand-added destinations holding the old secret get 401s until someone pastes the new one into them. Velo-created destinations keep working. The drawer asks for confirmation before replacing. The secret used to be readable on GET and was moved off it, because a readable secret is a security problem.

See [posthog-connector](/engineering/api/posthog-connector.md).

## Timeline
- 2026-12-09: A push to PR #267 split the signing secret into Velo's own and an on-demand manual one shown once, replacing a secret that was readable via GET (Nikita Turov / nturov-codo-tech, [commit bcfcfdba](https://github.com/veloworkai/velo/commit/bcfcfdba974633ac6623cd82f916bba51d62141f), [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-10: PR #267 merged; the two-secret design is live (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
