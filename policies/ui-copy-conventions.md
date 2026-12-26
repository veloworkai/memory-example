---
type: Policy
title: UI copy conventions
description: Each settings row's (i) tooltip is capped at 16 words, about two lines a person reads without stopping, and the settings copy is kept short.
tags:
  - copy
  - settings
  - frontend
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/288
    title: veloworkai/velo#288
  - resource: https://github.com/veloworkai/velo/pull/247
    title: veloworkai/velo#247
  - resource: https://github.com/veloworkai/velo/pull/243
    title: veloworkai/velo#243
---
Each settings row's (i) tooltip is capped at 16 words, about two lines a person reads without stopping, and the settings copy is kept short. This is stated in veloworkai/velo#247 (merged), and #243 set the same cap.

Proposed in #243 only. The unmerged #243 asked for two more conventions: the tooltip says what the setting does for the person rather than what the system does, and the app's copy carries no em-dashes. #247 does not restate either, so treat them as unconfirmed.

**Manual starts (veloworkai/velo#288, merged 2026-12-18).** A manual start is worded "Started by <name>", or "Started manually" when the start recorded no name. "By hand" and "Run by" are retired. #288 applies it to the run header ("Run by Dana" became "Started by Dana"), the run thread's first line and the run graph's trigger card (the thread's detail no longer repeats the name as "From"), the builder trigger card, the agent drawer ("Only when started manually"), a manual draft's test label, the agent's first prompt line ("Dana started this run; no event arrived…") and the API error for a Velo agent that is not on a schedule ("…can be started manually"). See [manual-agent-start](/engineering/api/manual-agent-start.md).

## Timeline
- 2026-11-29: Conventions stated in the PR description (tomer-codo, [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243)).
- 2026-11-30: #247 merged: settings copy is shorter, with the (i) budget at 16 words (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)).
- 2026-12-18: PR #288 (open) proposes the "Started by <name>" / "Started manually" wording across the product, replacing "by hand" (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-18: PR #288 merged into main (19:41 UTC): the manual-start wording is in force across the product (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
