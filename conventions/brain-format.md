---
type: Convention
title: Brain format
description: The OKF v0.3 rules and the branchout type vocabulary that every concept in this brain follows.
tags: [memory, okf]
status: stable
generated: { by: claude-opus-5-5, at: 2026-12-08T11:06:05+13:00 }
---

This repository is one [OKF v0.3](/references/open-knowledge-format.md) bundle rooted at the repo root.

# Schema

Only `type` is required by OKF; this brain also expects `title`, `description` and `generated`.

| Key | Use |
| --- | --- |
| `type` | `Convention`, `Decision`, `Project`, `Reference` or `Feedback` |
| `title` | Short name |
| `description` | One sentence, copied into the directory `index.md` |
| `tags` | Optional list |
| `status` | `draft`, `stable` (default) or `deprecated`, with `superseded_by` |
| `generated` | `{ by, at }`: the agent/model or `human:<id>`, and an offset timestamp of the last real change |
| `verified` | List of `{ by, at }`; only a person's confirmation adds a `human:<id>` entry |
| `stale_after` | Optional offset timestamp for facts that age |
| `sources` | Optional `[{ id, resource }]` for where a fact came from |
| `x-branchout-*` | Any extra key we invent |

# Layout

- One concept per file, in the directory matching its type: `conventions/`, `decisions/`,
  `projects/`, `references/`, `feedback/`.
- Each directory has an `index.md` (no frontmatter) listing its concepts with a one-line description.
- `MEMORY.md` and `README.md` have no frontmatter, so OKF does not treat them as concepts.
- Links are standard markdown with bundle-absolute paths, e.g. `[x](/decisions/x.md)`; no wikilinks.
- `bin/okf-check` validates the bundle; the `.githooks` run it and require a commit message body.
