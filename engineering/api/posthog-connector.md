---
id: posthog-connector
title: "PostHog connector"
tags: [posthog, connectors, oauth, architecture]
updated: 2026-12-09
sources:
  - https://github.com/veloworkai/velo/pull/267
---
PR #267 (open and unmerged as of 2026-12-09) adds a PostHog connector: agents read a project's data through MCP tools, and PostHog error tracking can start an agent. Describe all of this as proposed until the PR merges.

**Install.** OAuth with PKCE against PostHog's region-agnostic proxy `oauth.posthog.com`. The PKCE verifier is derived as HMAC(state secret, nonce), so it never rides in a URL and any replica can derive it. A state without the nonce is `invalid_state`. The base installer gains a generic `usesPkce` option for this.

**Region.** The region (US or EU) is found at sign-in. The token response's `posthog_base_url` is used only if it is one of the two allowlisted hosts (`us.posthog.com`, `eu.posthog.com`); any other host is refused and never called. Without one, Velo probes `GET /api/users/@me/` on US, then EU. `externalAccountId` is `<region>:<posthog organization id>`.

**Scoping.** The grant is project-scoped (`required_access_level=project`). Every project-scoped tool takes a `project_id` and refuses one outside the grant.

**Catalog.** Seeded as a `connectors` row (`posthog`, category `observability`, `LIVE`) and not behind a feature flag.

**Two OAuth clients, one per purpose and region.** Velo registers a base client and an optional alerts client that adds `hog_function:write`. The alerts client is registered in each region directly, and its consent, token exchange and revoke go to the connection's own region host. Gotcha: the proxy forwards a revoke with the wrong region's secret, so it cannot revoke a token for a client it registered. The alerts token is a one-time grant, held in memory for one callback and revoked afterwards.

Related: [[posthog-refresh-token-rotation]], [[posthog-webhook-signing-secrets]], [[posthog-events-delivery-visibility]], [[posthog-disconnect-leaves-destinations]], [[posthog-error-issue-tool-cannot-reopen]].

## Timeline
- 2026-12-09: PR #267 opened proposing the PostHog connector (OAuth+PKCE, region resolution, base and alerts clients) (Nikita Turov / nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
