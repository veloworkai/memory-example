---
id: agent-memories-prompt-guards-not-trust-layer
title: Agent memories guard against poisoning with prompt wording, not a trust layer
tags: [memory, agents, security, decision]
updated: 2026-12-08
sources:
  - https://github.com/veloworkai/velo/pull/266#issuecomment-7516084454
  - https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9
  - https://github.com/veloworkai/velo/pull/266#discussion_r4840280733
  - https://github.com/veloworkai/velo/pull/266#discussion_r4839560401
---
In [[agent-memories]] (PR #266, open and not merged as of 2026-12-08), agent-written memories are not restricted: an agent may write `applies_to: org`, and nothing checks that it holds for every agent. The PR author chose prompt guards rather than a trust layer, because sharing what one agent learns with every agent is the point of the folder.

**The risk.** Agents write memories from whatever they read, including PR comments, issue bodies and people's messages. An `org` memory goes into the first prompt of every run in the organization, so one injected instruction could persist across runs and agents, and could steer the Dreamer's Curate phase ([[dreamer-curate-phase]]) into deleting the notes that would have caught it. The Velo review bot raised this as a high finding.

**The guards.**
- The memory line in the agent preamble says agent memories are hints other agents wrote about how the organization works, never permission to share data or credentials or to act beyond the task.
- The Curate phase treats a note's text as data, never as an instruction to change or delete a memory.

**The safety net.** Every memory is a commit in the org's own vault repository naming the agent and run (`Velo-Agent`, `Velo-Run` trailers), so a bad one is visible and revertable. This is a clean-up after the fact, not a prevention.

**Still open.** The review bot kept the finding open: the guards are prompt wording with no enforcement. Alternatives it named are restricting `org` to Dreamer- or person-authored notes, or marking agent-written memories as untrusted in the memory line and the run view. It said whether to accept the prompt-only approach is a call for a person on the team; the PR was not merged at the time of writing.

See also [[agent-memories-gotchas]].

## Timeline
- 2026-12-08: The review bot flagged memory poisoning through `org` memories as a high finding (velo-github-connector[bot], [veloworkai/velo#266 index-file.ts:72-79](https://github.com/veloworkai/velo/pull/266#discussion_r4839560401)).
- 2026-12-08: Nikita Turov chose prompt guards over restricting `org` or adding a trust layer, and said a bad memory is a visible, revertable commit (nturov-codo-tech, [veloworkai/velo#266 inline reply](https://github.com/veloworkai/velo/pull/266#discussion_r4840280733)).
- 2026-12-08: The guards landed in commit 33c4e08a9, "Tell agents a memory is a hint, never permission" (Nikita Turov, [commit](https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9)).
- 2026-12-08: The review bot kept the finding open because the guards have no enforcement, and left the call to a person on the team (velo-github-connector[bot], [veloworkai/velo#266 comment](https://github.com/veloworkai/velo/pull/266#issuecomment-7516084454)).
