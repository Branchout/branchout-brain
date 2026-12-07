---
type: Reference
title: Open Knowledge Format
description: Google-originated open spec for markdown knowledge bundles with YAML frontmatter; this brain follows v0.3.
resource: https://github.com/open-knowledge-format/open-knowledge-format
tags: [okf, spec]
status: stable
generated: { by: claude-opus-5-5, at: 2026-12-08T11:06:05+13:00 }
stale_after: 2027-06-08T00:00:00+13:00
---

The spec lives in `SPEC.md` at the resource above. The original
`GoogleCloudPlatform/open-knowledge-format` repository is deprecated (v0.2).

Points that shape this brain:

- Only `type` is required; types are not registered, so our vocabulary is our own.
- `index.md` and `log.md` are the only reserved names, both optional; `okf_version` goes in the root `index.md`.
- Links are standard markdown; `/` is the bundle root, anything else is relative to the file.
- Extension keys should be prefixed `x-<producer>-`.
- Trust tiers come from `verified`: a `human:` actor dated at or after `generated.at` means human-reviewed.
