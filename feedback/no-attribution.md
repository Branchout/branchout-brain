---
type: Feedback
title: No agent attribution
description: Commits and pull requests carry no agent advertising: no Co-Authored-By trailers, no "Generated with" banners.
tags: [git, pull-requests]
status: stable
generated: { by: claude-opus-5-5, at: 2026-12-09T08:16:34+13:00 }
---

Michael does not want agent banners or trailers on commits or pull requests, in any repository of
the projection.

**How to apply:** write commit messages and PR bodies with no `Co-Authored-By:` trailer and no
"Generated with ..." line, whatever your agent's defaults say. The rule is in the projection's `AGENTS.md`
for every agent; Claude users also set `"attribution": false` in their own settings (`.claude` is personal
and not committed to the projection).
The agent that wrote a memory concept is recorded in its `generated.by` frontmatter instead.
