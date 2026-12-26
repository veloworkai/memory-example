---
type: Runbook
title: "PostHog setup: operator and customer"
description: Operator (registering Velo's OAuth clients).
tags:
  - posthog
  - connectors
  - ops
  - oauth
  - setup
generated:
  by: process:velo-librarian
  at: 2026-12-10
sources:
  - resource: https://github.com/veloworkai/velo/pull/267
    title: veloworkai/velo#267
---
**Operator (registering Velo's OAuth clients).** PostHog has no app console. A client is registered by API (RFC 7591 dynamic client registration, `POST https://oauth.posthog.com/oauth/register/`), and the CLI does it: `pnpm cli` → `posthog`. The client secret is shown once. The redirect URI is fixed at registration, so each environment (prod, staging, each developer's tunnel) registers its own client. Registration is throttled to 60 a minute and 1000 an hour per IP. The CLI writes the Infisical `/global/posthog/` keys: `POSTHOG_CLIENT_ID`, `POSTHOG_CLIENT_SECRET`, and the optional `POSTHOG_ALERTS_US_CLIENT_ID`, `POSTHOG_ALERTS_EU_CLIENT_ID` and their secrets. Why there are two clients, and why the alerts client is registered per region: [posthog-connector](/engineering/api/posthog-connector.md).

Gotcha: until PostHog verifies the application (request by email to team-growth@posthog.com, per region), the consent screen shows an "unverified application" notice.

**Customer.** Connect PostHog as a dedicated member, such as `velo-bot@<company>` (it takes a free seat), because agents act as the member who consents and every agent change (an issue resolved, an annotation) shows in PostHog as that member. Give the member access to the projects agents should work in. In the browser that will connect, sign in to PostHog as that member first, then Connect in Velo and choose the projects on the consent screen. To receive alerts, either let Velo add the destinations ([posthog-alerts-setup-flow](/engineering/api/posthog-alerts-setup-flow.md)) or add an HTTP Webhook destination by hand in each project, using the URL, secret and body the drawer shows ([posthog-webhook-signing-secrets](/engineering/api/posthog-webhook-signing-secrets.md)).

## Timeline
- 2026-12-10: PR #267 merged with the operator and customer setup documented in `prerequisites.md` (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
