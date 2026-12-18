---
id: connector-resource-ids-in-agent-definitions
title: "Agent definitions name connector resources by external id, not row id"
tags: [api, platform-api, agents, connectors, gotcha]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/278
---
`list_connector_resources` ([[platform-api]]) returns each resource's **external id as `id`** and Velo's own row id as `resourceId`. An agent definition must use `id`: in `definition.context`, in a binding's `resources`, in `trigger.events[].resources` and in `get_credential`. Every reader of a definition (`resolveResources`, the preamble, the repo checkout, `get_credential`) resolves resources by external id. The tool's description used to say the reverse ("Their `resourceId` goes in `definition.context`"); that was wrong.

**What goes wrong with a row id.** One prod agent was built over `/mcp/platform` by following the old doc. Its runs had no checkout of either granted repo and no preamble line for the resource, and `get_credential` answered `resource "<uuid>" not found`: the grant check passes because it matches the raw string in `context`, and the lookup by `external_id` then misses. The agent builder in the app already writes the external id, so agents saved from the app are not affected.

**Fix in progress.** veloworkai/velo#278 corrects the docs and makes create and update refuse a row id (even one already saved), naming the external id to use. Entries that name no resource of the org are refused only when new, because 16 `context` entries and 4 binding entries in prod name repos the org no longer has (mostly the Acme demo agents). As of 2026-12-18 that PR was open, so check whether it merged before relying on the refusal.

## Timeline
- 2026-12-18: The row-id-in-definition trap found on a prod agent; the docs correction and the refusal rule proposed (shahafa, [veloworkai/velo#278](https://github.com/veloworkai/velo/pull/278), open).
