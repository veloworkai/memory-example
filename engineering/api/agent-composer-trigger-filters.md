---
id: agent-composer-trigger-filters
title: "Agent composer: trigger filters and kept scope"
tags: [agents, composer, triggers, builder, gotcha]
updated: 2026-12-15
sources:
  - https://github.com/veloworkai/velo/pull/272
---
The builder's assistant (the agent composer) can add and remove trigger filters on an agent's trigger events. Before PR #272 it could not, and every answer it gave wiped the filters and scope already on the trigger.

- **Filters on the draft.** `emit_agent_draft` accepts `filters` on a trigger event. The tool checks them with `eventFilterProblem`, the same check a save runs, and reports a bad rule back to the model with the reason: an unknown field (naming the known ones), an op the field's type does not take, or a value outside an enum. A draft whose filters are an empty list carries none: the proposal leaves an empty list out.
- **The model sees the fields.** The catalog in the composer's system prompt lists each trigger event's filter fields (key, label, type, an enum's values), and the prompt says which ops each type takes and when to use a filter. The filter system itself is [[trigger-event-filters]].
- **Scope is never a filter.** Which repositories, projects or channels an event comes from is the person's to pick in the form, so the composer is told never to use a filter for it. See [[trigger-follows-agent-reach]].
- **Gotcha: the composer cannot see resource ids.** A composer draft carries no `context`, no `webPages` and no trigger-event `resources`; the client keeps the form's own. `proposalToDraft` in the builder takes the current draft and keeps the current binding's `resources` for every event the answer keeps (matched on connector and event). Filters come from the answer, so the composer can add and remove them. A change that let a draft replace these would widen a trigger to every repository on each answer and wipe hand-picked repos and channels.

Code: `packages/api/src/agents/composer/draft.tool.ts` and `prompts.ts`; `packages/frontend/app/agents/composer/draftBridge.ts`. The detail also lives in `packages/api/CLAUDE.md` and `packages/frontend/app/agents/CLAUDE.md`.

## Timeline
- 2026-12-15: PR #272 merged into main: the composer can add and remove trigger filters, drafts are checked with `eventFilterProblem`, and `proposalToDraft` keeps a kept event's `resources`. Live check in the local builder: a request for an email trigger with subject and sender conditions showed both conditions; "Rename it" kept both; "Drop the sender condition" left one (nturov-codo-tech, [veloworkai/velo#272](https://github.com/veloworkai/velo/pull/272)).
