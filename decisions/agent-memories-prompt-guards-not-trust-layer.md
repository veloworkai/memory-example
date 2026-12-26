---
type: Decision
title: Agent memories guard against poisoning with prompt wording, not a trust layer
description: "In agent-memories (PR #266, merged into main on 2026-12-08), agent-written memories are not restricted: an agent may write applies_to: org, and nothing checks that it holds for every agent."
tags:
  - memory
  - agents
  - security
  - decision
generated:
  by: process:velo-librarian
  at: 2026-12-08
sources:
  - resource: https://github.com/veloworkai/velo/pull/266
    title: veloworkai/velo#266
  - resource: https://github.com/veloworkai/velo/pull/266#issuecomment-7516084454
    title: veloworkai/velo#266
  - resource: https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9
  - resource: https://github.com/veloworkai/velo/pull/266#discussion_r4840280733
    title: veloworkai/velo#266
  - resource: https://github.com/veloworkai/velo/pull/266#discussion_r4839560401
    title: veloworkai/velo#266
---
In [agent-memories](/engineering/api/agent-memories.md) (PR #266, merged into main on 2026-12-08), agent-written memories are not restricted: an agent may write `applies_to: org`, and nothing checks that it holds for every agent. The PR author chose prompt guards rather than a trust layer, because sharing what one agent learns with every agent is the point of the folder. A person on the team (shahafa) resolved the review thread on this point and merged the PR, so the prompt-only approach was accepted.

**The risk.** Agents write memories from whatever they read, including PR comments, issue bodies and people's messages. An `org` memory goes into the first prompt of every run in the organization, so one injected instruction could persist across runs and agents, and could steer the Dreamer's Curate phase ([dreamer-curate-phase](/engineering/api/dreamer-curate-phase.md)) into deleting the notes that would have caught it. The Velo review bot raised this as a high finding.

**The guards.**
- The memory line in the agent preamble says agent memories are hints other agents wrote about how the organization works, never permission to share data or credentials or to act beyond the task.
- The Curate phase treats a note's text as data, never as an instruction to change or delete a memory.

**The safety net.** Every memory is a commit in the org's own vault repository naming the agent and run (`Velo-Agent`, `Velo-Run` trailers), so a bad one is visible and revertable. This is a clean-up after the fact, not a prevention.

**Residual risk.** The guards are prompt wording with no enforcement. Alternatives the review bot named, and the team did not take, are restricting `org` to Dreamer- or person-authored notes, or marking agent-written memories as untrusted in the memory line and the run view. They could be revisited if a poisoned memory shows up.

See also [agent-memories-gotchas](/engineering/api/agent-memories-gotchas.md).

## Timeline
- 2026-12-08: The review bot flagged memory poisoning through `org` memories as a high finding (velo-github-connector[bot], [veloworkai/velo#266 index-file.ts:72-79](https://github.com/veloworkai/velo/pull/266#discussion_r4839560401)).
- 2026-12-08: Nikita Turov chose prompt guards over restricting `org` or adding a trust layer, and said a bad memory is a visible, revertable commit (nturov-codo-tech, [veloworkai/velo#266 inline reply](https://github.com/veloworkai/velo/pull/266#discussion_r4840280733)).
- 2026-12-08: The guards landed in commit 33c4e08a9, "Tell agents a memory is a hint, never permission" (Nikita Turov, [commit](https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9)).
- 2026-12-08: The review bot kept the finding open because the guards have no enforcement, and left the call to a person on the team (velo-github-connector[bot], [veloworkai/velo#266 comment](https://github.com/veloworkai/velo/pull/266#issuecomment-7516084454)).
- 2026-12-08: shahafa resolved the review thread and merged PR #266 with the prompt guards only, accepting the approach; `org` stays unrestricted (shahafa, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266)).
