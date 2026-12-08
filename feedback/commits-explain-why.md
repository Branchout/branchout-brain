---
type: Feedback
title: Commits explain why
description: Every brain change is its own commit whose body explains why it was made; the git history is the audit log, so there is no log.md.
tags: [memory, git, audit]
status: stable
generated: { by: claude-opus-5-5, at: 2026-12-08T11:06:05+13:00 }
---

Michael wants the memory auditable through git alone rather than a separate `log.md`.

**How to apply:** one commit per change. The subject says what changed. The body says why: what
prompted it (a correction, a decision, a discovered fact) and what it replaces. No agent trailer
(see [no agent attribution](/feedback/no-attribution.md)). The `commit-msg` hook rejects messages without a body.
