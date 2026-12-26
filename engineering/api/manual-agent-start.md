---
type: System
title: Starting any agent by hand (POST /agents/:id/run, dispatchManual)
description: Merged in veloworkai/velo#274 (2026-12-18).
tags:
  - agents
  - api
  - temporal
  - runs
generated:
  by: process:velo-librarian
  at: 2026-12-20
sources:
  - resource: https://github.com/veloworkai/velo/pull/298
    title: veloworkai/velo#298
  - resource: https://github.com/veloworkai/velo/pull/294
    title: veloworkai/velo#294
  - resource: https://github.com/veloworkai/velo/pull/289
    title: veloworkai/velo#289
  - resource: https://github.com/veloworkai/velo/pull/288
    title: veloworkai/velo#288
  - resource: https://github.com/veloworkai/velo/pull/283
    title: veloworkai/velo#283
  - resource: https://github.com/veloworkai/velo/pull/274#issuecomment-7843128279
    title: veloworkai/velo#274
  - resource: https://github.com/veloworkai/velo/pull/274#issuecomment-7842956676
    title: veloworkai/velo#274
  - resource: https://github.com/veloworkai/velo/pull/274
    title: veloworkai/velo#274
---
Merged in veloworkai/velo#274 (2026-12-18). `POST /agents/:id/run` starts any enabled authored agent once, whatever its trigger mode (`connector`, `schedule` or `manual`), with an optional `{ prompt? }` of instructions (strict, trimmed, capped at `MANUAL_START_PROMPT_MAX_CHARS`) and, since veloworkai/velo#283, an optional `name`. Secrets in the prompt are masked before anything is stored; the name is masked too and kept as `run_state.name`, and the run is listed by that name instead of "Manual". It calls `AgentOrchestratorService.dispatchManual` in the request, logs a `manualStart` event (never deduped, so each start is its own run) and opens a fresh instance whose first prompt says who started it. It answers `{ runId, masked }` (runId is null when nothing started; 409 while the agent is off). The platform API's `run_agent` names the caller the same way. A retry keeps the instructions. Only someone who reaches the agent can start it, see [agent-access](/engineering/api/agent-access.md).

In the app, an agent's card menu and drawer open a new run of it on the Runs page, and the Runs page has a Start agent button (page bar and each agent section heading). The page bar's picker (`StartRunPicker`) lists only agents that are on, A–Z like the Agents page (`sortAgents`); an agent that is off is not shown, and with agents but none on the empty list says to turn one on from the Agents page (since #289; before it, off agents were listed greyed out). Since #283 it opens a new run beside the list under a dialog headed by the agent's mark and name, with an optional name field whose placeholder is a ready-made name of three lower-case words joined by hyphens (adjective-colour-noun, e.g. `quiet-amber-harbor`; `utils/runName.ts`), which a blank field takes.

**Start vs Add instructions (since #298, merged 2026-12-20).** The dialog offers two buttons, the same for every agent, manual-trigger ones included. **Start** (the primary button, which Enter takes) creates the run in the background under its name alone (`POST /agents/:id/run` with `name`, no instructions), so the agent follows its workflow as set up with no extra instructions ("They gave no instructions beyond your steps"), and opens it as a chat. **Add instructions** starts nothing: the dialog gives way to an empty run and its message box, and the run starts on the first message, which (with its files) becomes the instructions; a refusal shows under the box with the message put back. Choosing Add instructions after a refused Start (a run limit, say) opens the box without the old refusal under it. #298 is frontend only: the API already started a run with no instructions. (History of the UI rule: #283 made Continue start every agent's run; #294 made manual-trigger agents wait for a first message; #298 replaced Continue with these two buttons for all agents.) Files can be attached to a run's messages, see [run-chat-files](/engineering/api/run-chat-files.md).

**Identity key.** The Temporal signal-with-start key is `manual:<agentId>:<ms>:<uuid>`. The random UUID suffix was added before merge (8ebb73ca) because `manual:<agentId>:<ms>` would collide for two starts in the same millisecond. The frontend matches on the `manual:` prefix, so keep that prefix if you change the key. Live workflows were unaffected by the new key.

**System agents keep the old path.** Only a schedule-mode system agent runs (Settings › Memory's Dream now), through `dispatchScheduled` under `manualFireKey` (`sched-<agentId>-manual-<ms>`); it takes no prompt (400) and any other system agent returns 400. See [run-now-dispatches-in-request](/decisions/run-now-dispatches-in-request.md).

**Wording (veloworkai/velo#288, merged 2026-12-18).** The first prompt line reads "Dana started this run; no event arrived…" instead of "…started this run by hand…", and the API error for a Velo agent not on a schedule ends "…can be started manually". The run's thread opens on "Started by Dana", or "Started manually" when no name was recorded. See [ui-copy-conventions](/policies/ui-copy-conventions.md).

## Timeline
- 2026-12-18: Manual start of any enabled authored agent shipped, with `dispatchManual`, the `manual:` identity key, and the Runs page Start agent flow (nturov-codo-tech, [veloworkai/velo#274](https://github.com/veloworkai/velo/pull/274), merged 2026-12-18; endpoint details from the PR's packages/api/CLAUDE.md).
- 2026-12-18: Identity key gained a random UUID suffix so same-millisecond starts stay apart (nturov-codo-tech, [PR comment](https://github.com/veloworkai/velo/pull/274#issuecomment-7843128279)).
- 2026-12-18: PR #283 merged: `POST /agents/:id/run` takes an optional `name` (kept as `run_state.name`), and Start agent opens a naming dialog instead of the focused message box (Nikita Turov / nturov-codo-tech, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283)).
- 2026-12-18: PR #288 (open) rewords manual starts from "by hand" to "started manually" / "Started by <name>" (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-18: PR #288 merged into main (19:41 UTC): the "Started by <name>" / "Started manually" wording is live in the first prompt line, the thread and the API error (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-19: PR #289 merged: Start agent lists only enabled agents, A–Z; the default run name became three lower-case hyphenated words (was two capitalised words, e.g. "Quiet Harbor") (shahafa / Shahaf Shaked, [veloworkai/velo#289](https://github.com/veloworkai/velo/pull/289)).
- 2026-12-19: PR #294 merged: manual-trigger agents start on the first message (and its files) again, with a refusal shown under the box; agents with their own trigger still start on Continue. Merged without a browser check, including the focus handoff from the name dialog to the message box (shahafa, [veloworkai/velo#294](https://github.com/veloworkai/velo/pull/294)).
- 2026-12-20: PR #298 merged: the start dialog's Continue became two buttons for every agent, Start (primary, Enter; starts the run at once with no instructions) and Add instructions (opens the empty run's message box, first message starts it). This supersedes #294's rule that only manual-trigger agents wait for a first message. A refused Start no longer leaves its refusal under the box after Add instructions. Frontend only; the PR said it was not yet clicked through in a running app (shahafa, [veloworkai/velo#298](https://github.com/veloworkai/velo/pull/298)).
