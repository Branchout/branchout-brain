---
type: Decision
title: Memory lives in branchout-brain
description: The branchout projection keeps agent memory in the public branchout-brain repo as an OKF bundle, shared by Claude, Codex and Gemini.
tags: [memory, agents, claude]
status: stable
generated: { by: claude-opus-5-5, at: 2026-12-08T11:06:05+13:00 }
---

Agent memory belongs to the projection, not to one agent's private state, so work can move
between agents (Claude, Codex, Gemini) and every change is auditable in git.

- Claude reaches it through `BRANCHOUT_CLAUDE_MEMORY=branchout-brain` in the root Branchoutfile;
  `branchout claude` passes it as `autoMemoryDirectory`.
- Other agents reach it through the root `AGENTS.md` and `GEMINI.md`, which point at `MEMORY.md`.
- The format is [Open Knowledge Format](/references/open-knowledge-format.md), see
  [brain format](/conventions/brain-format.md).
- There is no `log.md`: the commit history is the change log, so
  [commits explain why](/feedback/commits-explain-why.md).
- The repo is public, so it never holds secrets or personal details.
