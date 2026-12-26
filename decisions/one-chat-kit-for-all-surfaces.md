---
type: Decision
title: One chat kit for every chat surface (veloworkai/velo#301)
description: Every chat in the app uses one shared kit, so they all look and behave the same.
tags:
  - frontend
  - chat
  - design
  - decision
generated:
  by: process:velo-librarian
  at: 2026-12-21
sources:
  - resource: https://github.com/veloworkai/velo/pull/301
    title: veloworkai/velo#301
---
Every chat in the app uses one shared kit, so they all look and behave the same. This was product feedback on the agent builder's assistant, the Library (skills) assistant and Runs.

- **`ChatComposer`** draws one box on every surface (`ChatComposerBox`): the field over the paperclip, a status, and one round Send or Stop. The per-surface composer layouts, `ChatInsetWell` and the `text-prompt` design token were removed. Do not build a surface-specific composer.
- **`ChatTranscript`** is the one transcript for Memory and both assistants. The person's bubble sits at the right with their files, the time it was sent and their avatar. Answers are markdown and stop short of the right edge. A progress line shows while an answer streams. `FollowScroll` can pin the reader back to the newest message.
- **The run thread** reuses the shared bubble for a person's message. A run's box has no "Stopping" label: Stop is held until the agent stops.

Related: assistants can ask the person to choose with [chat-ask-options-tool](/engineering/api/chat-ask-options-tool.md), and agents in a run with [run-ask-question](/engineering/api/run-ask-question.md).

## Timeline
- 2026-12-21: PR #301 merged into main, replacing the per-surface chat layouts with the shared kit (nturov-codo-tech, [veloworkai/velo#301](https://github.com/veloworkai/velo/pull/301)).
