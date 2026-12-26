---
type: System
title: Agent definitions name connector resources by external id, not row id
description: list_connector_resources (platform-api) returns each resource's external id as id and Velo's own row id as resourceId.
tags:
  - api
  - platform-api
  - agents
  - connectors
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/278
    title: veloworkai/velo#278
---
`list_connector_resources` ([platform-api](/engineering/api/platform-api.md)) returns each resource's **external id as `id`** and Velo's own row id as `resourceId`. An agent definition must use `id`: in `definition.context`, in a binding's `resources`, in `trigger.events[].resources` and in `get_credential`. Every reader of a definition (`resolveResources`, the preamble, the repo checkout, `get_credential`) resolves resources by external id. The tool's description used to say the reverse ("Their `resourceId` goes in `definition.context`"); that was wrong, and is corrected in the tool's docs and the OpenAPI document.

**What goes wrong with a row id.** One prod agent was built over `/mcp/platform` by following the old doc. Its runs had no checkout of either granted repo and no preamble line for the resource, and `get_credential` answered `resource "<uuid>" not found`: the grant check passes because it matches the raw string in `context`, and the lookup by `external_id` then misses. The agent builder in the app already writes the external id, so agents saved from the app are not affected.

**Refused on save (since PR #278, merged 2026-12-18).** Agent create and update (`agents/resource-grants.ts`) refuse a resource named by its row id, even one already saved, and the 400 names the external id to use. An entry that names no resource of the org is refused only when it is new, because 16 `context` entries and 4 binding entries in prod name repos the org no longer has (mostly the Acme demo agents), and refusing those would block every save of those agents. All problems are listed in one 400.

## Timeline
- 2026-12-18: The row-id-in-definition trap found on a prod agent; the docs correction and the refusal rule proposed (shahafa, [veloworkai/velo#278](https://github.com/veloworkai/velo/pull/278), open).
- 2026-12-18: PR #278 merged into main at 16:57 UTC; the refusal rule and the docs correction are live (shahafa / Shahaf Shaked, [veloworkai/velo#278](https://github.com/veloworkai/velo/pull/278)).
