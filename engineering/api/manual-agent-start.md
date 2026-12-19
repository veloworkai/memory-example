---
id: manual-agent-start
title: "Starting any agent by hand (POST /agents/:id/run, dispatchManual)"
tags: [agents, api, temporal, runs]
updated: 2026-12-19
sources:
  - https://github.com/veloworkai/velo/pull/294
  - https://github.com/veloworkai/velo/pull/289
  - https://github.com/veloworkai/velo/pull/288
  - https://github.com/veloworkai/velo/pull/283
  - https://github.com/veloworkai/velo/pull/274#issuecomment-7843128279
  - https://github.com/veloworkai/velo/pull/274#issuecomment-7842956676
  - https://github.com/veloworkai/velo/pull/274
---
Merged in veloworkai/velo#274 (2026-12-18). `POST /agents/:id/run` starts any enabled authored agent once, whatever its trigger mode (`connector`, `schedule` or `manual`), with an optional `{ prompt? }` of instructions (strict, trimmed, capped at `MANUAL_START_PROMPT_MAX_CHARS`) and, since veloworkai/velo#283, an optional `name`. Secrets in the prompt are masked before anything is stored; the name is masked too and kept as `run_state.name`, and the run is listed by that name instead of "Manual". It calls `AgentOrchestratorService.dispatchManual` in the request, logs a `manualStart` event (never deduped, so each start is its own run) and opens a fresh instance whose first prompt says who started it. It answers `{ runId, masked }` (runId is null when nothing started; 409 while the agent is off). The platform API's `run_agent` names the caller the same way. A retry keeps the instructions. Only someone who reaches the agent can start it, see [[agent-access]].

In the app, an agent's card menu and drawer open a new run of it on the Runs page, and the Runs page has a Start agent button (page bar and each agent section heading). The page bar's picker (`StartRunPicker`) lists only agents that are on, A–Z like the Agents page (`sortAgents`); an agent that is off is not shown, and with agents but none on the empty list says to turn one on from the Agents page (since #289; before it, off agents were listed greyed out). Since #283 it opens a new run beside the list under a dialog headed by the agent's mark and name, with an optional name field whose placeholder is a ready-made name of three lower-case words joined by hyphens (adjective-colour-noun, e.g. `quiet-amber-harbor`; `utils/runName.ts`), which a blank field takes. What starts the run depends on the agent's trigger (since #294, merged 2026-12-19): a **manual-trigger agent** starts on the first message (and its files) typed into the new run, not on the name dialog, and a refusal shows under the message box with the message put back; an agent with its own trigger (connector or schedule) still starts on Continue, which creates the run in the background and opens it as a chat. (Before #283 the new run opened with the message box focused and the first message started it; #283 made Continue start every agent's run.) Files can be attached to a run's messages, see [[run-chat-files]].

**Identity key.** The Temporal signal-with-start key is `manual:<agentId>:<ms>:<uuid>`. The random UUID suffix was added before merge (8ebb73ca) because `manual:<agentId>:<ms>` would collide for two starts in the same millisecond. The frontend matches on the `manual:` prefix, so keep that prefix if you change the key. Live workflows were unaffected by the new key.

**System agents keep the old path.** Only a schedule-mode system agent runs (Settings › Memory's Dream now), through `dispatchScheduled` under `manualFireKey` (`sched-<agentId>-manual-<ms>`); it takes no prompt (400) and any other system agent returns 400. See [[run-now-dispatches-in-request]].

**Wording (veloworkai/velo#288, merged 2026-12-18).** The first prompt line reads "Dana started this run; no event arrived…" instead of "…started this run by hand…", and the API error for a Velo agent not on a schedule ends "…can be started manually". The run's thread opens on "Started by Dana", or "Started manually" when no name was recorded. See [[ui-copy-conventions]].

## Timeline
- 2026-12-18: Manual start of any enabled authored agent shipped, with `dispatchManual`, the `manual:` identity key, and the Runs page Start agent flow (nturov-codo-tech, [veloworkai/velo#274](https://github.com/veloworkai/velo/pull/274), merged 2026-12-18; endpoint details from the PR's packages/api/CLAUDE.md).
- 2026-12-18: Identity key gained a random UUID suffix so same-millisecond starts stay apart (nturov-codo-tech, [PR comment](https://github.com/veloworkai/velo/pull/274#issuecomment-7843128279)).
- 2026-12-18: PR #283 merged: `POST /agents/:id/run` takes an optional `name` (kept as `run_state.name`), and Start agent opens a naming dialog instead of the focused message box (Nikita Turov / nturov-codo-tech, [veloworkai/velo#283](https://github.com/veloworkai/velo/pull/283)).
- 2026-12-18: PR #288 (open) rewords manual starts from "by hand" to "started manually" / "Started by <name>" (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-18: PR #288 merged into main (19:41 UTC): the "Started by <name>" / "Started manually" wording is live in the first prompt line, the thread and the API error (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-19: PR #289 merged: Start agent lists only enabled agents, A–Z; the default run name became three lower-case hyphenated words (was two capitalised words, e.g. "Quiet Harbor") (shahafa / Shahaf Shaked, [veloworkai/velo#289](https://github.com/veloworkai/velo/pull/289)).
- 2026-12-19: PR #294 merged: manual-trigger agents start on the first message (and its files) again, with a refusal shown under the box; agents with their own trigger still start on Continue. Merged without a browser check, including the focus handoff from the name dialog to the message box (shahafa, [veloworkai/velo#294](https://github.com/veloworkai/velo/pull/294)).
