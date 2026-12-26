---
type: System
title: "Agent composer: trigger filters and kept scope"
description: The builder's assistant (the agent composer) can add and remove trigger filters on an agent's trigger events.
tags:
  - agents
  - composer
  - triggers
  - builder
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-16
sources:
  - resource: https://github.com/veloworkai/velo/pull/273
    title: veloworkai/velo#273
  - resource: https://github.com/veloworkai/velo/pull/272
    title: veloworkai/velo#272
---
The builder's assistant (the agent composer) can add and remove trigger filters on an agent's trigger events. Before PR #272 it could not, and every answer it gave wiped the filters and scope already on the trigger.

- **Filters on the draft.** `emit_agent_draft` accepts `filters` on a trigger event. The tool normalizes the rules (`normalizeEventFilterRules`: trimmed, deduped, valueless ops emptied) and checks them with `eventFilterProblem`, the same as a save, so the form receives what Deploy stores. It reports a bad rule back to the model with the reason: an unknown field (naming the known ones), an op the field's type does not take, or a value outside an enum. A draft whose filters are an empty list carries none: the proposal leaves an empty list out.
- **The model sees what the builder shows.** The catalog in the composer's system prompt lists each trigger event's filter fields (key, label, type, an enum's values with their label where it says more than the value, and the field's (i) text), and the prompt says which ops each type takes (including `not_matches`, `is_set` and `is_empty`, added in PR #273) and when to use a filter. The filter system itself is [trigger-event-filters](/engineering/api/trigger-event-filters.md).
- **When no filter can say it, a step checks.** A condition on no listed field, an OR across different fields, or one that needs judgement ("only urgent-sounding mail") is not a filter: the composer must not invent a field. It makes the first step check the condition and stop when it does not hold, and the prompt has it tell the person that this starts a run, and costs one, for every event. Gotcha: in PR #273's manual test the composer placed such a check in a first step correctly but did not mention the per-event cost its prompt asks it to state.
- **Scope is never a filter.** Which repositories, projects or channels an event comes from is the person's to pick in the form, so the composer is told never to use a filter for it. See [trigger-follows-agent-reach](/engineering/api/trigger-follows-agent-reach.md).
- **Gotcha: the composer cannot see resource ids.** A composer draft carries no `context`, no `webPages` and no trigger-event `resources`; the client keeps the form's own. `proposalToDraft` in the builder takes the current draft and keeps the current binding's `resources` for every event the answer keeps (matched on connector and event). Filters come from the answer, so the composer can add and remove them. A change that let a draft replace these would widen a trigger to every repository on each answer and wipe hand-picked repos and channels.

Code: `packages/api/src/agents/composer/draft.tool.ts` and `prompts.ts`; `packages/frontend/app/agents/composer/draftBridge.ts`. The detail also lives in `packages/api/CLAUDE.md` and `packages/frontend/app/agents/CLAUDE.md`.

## Timeline
- 2026-12-15: PR #272 merged into main: the composer can add and remove trigger filters, drafts are checked with `eventFilterProblem`, and `proposalToDraft` keeps a kept event's `resources`. Live check in the local builder: a request for an email trigger with subject and sender conditions showed both conditions; "Rename it" kept both; "Drop the sender condition" left one (nturov-codo-tech, [veloworkai/velo#272](https://github.com/veloworkai/velo/pull/272)).
- 2026-12-16: PR #273 merged: the composer's catalog now carries each field's info text and enum labels and the new ops; the draft tool normalizes rules before checking; a condition no filter can state goes in a first step that checks and stops. Manual test: asked for "has files, no 'wip', author on the engineering team", it wrote `hasFiles is true` and `text not_matches *wip*` and put the team check in a first step, without stating the per-event run cost (nturov-codo-tech, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
