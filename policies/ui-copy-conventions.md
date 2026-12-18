---
id: ui-copy-conventions
title: "UI copy conventions"
tags: [copy, settings, frontend]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/288
  - https://github.com/veloworkai/velo/pull/247
  - https://github.com/veloworkai/velo/pull/243
---
Each settings row's (i) tooltip is capped at 16 words, about two lines a person reads without stopping, and the settings copy is kept short. This is stated in veloworkai/velo#247 (merged), and #243 set the same cap.

Proposed in #243 only. The unmerged #243 asked for two more conventions: the tooltip says what the setting does for the person rather than what the system does, and the app's copy carries no em-dashes. #247 does not restate either, so treat them as unconfirmed.

Proposed in open #288 (unmerged): a manual start is worded "Started by <name>", or "Started manually" when the start recorded no name. "By hand" and "Run by" are retired. #288 applies it to the run header and thread, the run graph's trigger card, the builder trigger card, the agent drawer ("Only when started manually"), a manual draft's test label, the agent's first prompt line and the API error. See [[manual-agent-start]]. Treat it as the intended wording until #288 merges.

## Timeline
- 2026-11-29: Conventions stated in the PR description (tomer-codo, [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243)).
- 2026-11-30: #247 merged: settings copy is shorter, with the (i) budget at 16 words (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)).
- 2026-12-18: PR #288 (open) proposes the "Started by <name>" / "Started manually" wording across the product, replacing "by hand" (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
