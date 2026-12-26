---
type: System
title: PostHog connector
description: "The PostHog connector is live: PR #267 merged to main on 2026-12-10."
tags:
  - posthog
  - connectors
  - oauth
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-12
sources:
  - resource: https://github.com/veloworkai/velo/commit/ae2d6ee4a34346e9bf79bb73a5e6bee6a81ebdc3
  - resource: https://github.com/veloworkai/velo/pull/267
    title: veloworkai/velo#267
---
The PostHog connector is live: PR #267 merged to main on 2026-12-10. Agents read a project's data through nine MCP tools, and PostHog error tracking can start an agent. It is seeded as a `connectors` row (`posthog`, category `observability`, `LIVE`) and is not behind a feature flag.

**Install.** OAuth with PKCE against PostHog's region-agnostic proxy `oauth.posthog.com`. The PKCE verifier is derived as HMAC(state secret, nonce), so it never rides in a URL and any replica can derive it. A state without the nonce is `invalid_state`. The base installer gains a generic `usesPkce` option for this.

**Region.** The region (US or EU) is found at sign-in. The token response's `posthog_base_url` is used only if it is one of the two allowlisted hosts (`us.posthog.com`, `eu.posthog.com`); any other host is refused and never called. Without one, Velo probes `GET /api/users/@me/` on US, then EU. `externalAccountId` is `<region>:<posthog organization id>`.

**Scoping.** The grant is project-scoped (`required_access_level=project`). Every project-scoped tool takes a `project_id` and refuses one outside the grant.

**Two OAuth clients, one per purpose and region.** Velo registers a base client and an optional alerts client that adds `hog_function:write`. The alerts client is registered in each region directly, and its consent, token exchange and revoke go to the connection's own region host. Gotcha: the proxy forwards a revoke with the wrong region's secret, so it cannot revoke a token for a client it registered. The alerts token is a one-time grant, held in memory for one callback and revoked afterwards. See [posthog-alerts-setup-flow](/engineering/api/posthog-alerts-setup-flow.md).

**Events.** Error-tracking alerts reach `POST /webhooks/posthog?organizationId=<org>`; there is one destination per project and one URL per org. Three events are emitted: `errorIssueCreated`, `errorIssueReopened` and `errorIssueSpiking` (from `$error_tracking_issue_created`, `_reopened` and `_spiking`). Any other event is acknowledged and ignored, and only a projection of the payload is emitted, so flattened `$exception` properties never reach `agent_events`. The dedup key is `posthog:<project>:<event.uuid>`, which survives PostHog's retries. All three events are `informative: false`, because anyone who can make the customer's app throw writes an issue's name, so the prompt treats it as data.

**HTTP client.** A 401 refreshes the token once (a second is an `AuthError`); a 429 waits once (`Retry-After`, capped at 10 s) before `RateLimitedError`.

**Gotcha: a just-opened issue can read empty.** `get_error_issue` on an issue that just opened can come back with no events for up to a minute, because PostHog raises the alert before its exception is queryable. The tool's own description tells the agent to wait and call again before concluding the issue has no stack.

Related: [posthog-setup](/ops/posthog-setup.md), [posthog-refresh-token-rotation](/engineering/api/posthog-refresh-token-rotation.md), [posthog-webhook-signing-secrets](/engineering/api/posthog-webhook-signing-secrets.md), [posthog-events-delivery-visibility](/engineering/api/posthog-events-delivery-visibility.md), [posthog-disconnect-leaves-destinations](/engineering/api/posthog-disconnect-leaves-destinations.md), [posthog-error-issue-tool-cannot-reopen](/decisions/posthog-error-issue-tool-cannot-reopen.md), [posthog-read-sanitization](/engineering/api/posthog-read-sanitization.md), [posthog-alerts-setup-flow](/engineering/api/posthog-alerts-setup-flow.md), [connector-events-unavailable](/engineering/api/connector-events-unavailable.md).

## Timeline
- 2026-12-09: PR #267 opened proposing the PostHog connector (OAuth+PKCE, region resolution, base and alerts clients) (Nikita Turov / nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-10: PR #267 merged to main; the connector is live and not behind a feature flag. Events section and HTTP client behaviour added from the PR's docs (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-12: Added the gotcha that `get_error_issue` can return no events for up to a minute on a just-opened issue (Nikita Turov, [commit ae2d6ee](https://github.com/veloworkai/velo/commit/ae2d6ee4a34346e9bf79bb73a5e6bee6a81ebdc3), seen in the diff of veloworkai/velo#261).
