# Branchout brain: start here

This is the shared memory of the branchout projection, an [Open Knowledge Format](/references/open-knowledge-format.md)
v0.3 bundle. Every agent working in the projection (Claude, Codex, Gemini, ...) reads and writes it.
These rules replace any built-in memory format your agent has.

## Find

1. Read this file, then the `index.md` of the directory you need, then only the concepts you need.
2. Directories:
   - [Conventions](/conventions/index.md): how the projection and its repositories work
   - [Decisions](/decisions/index.md): choices made and why
   - [Projects](/projects/index.md): one entry per repository or topic
   - [References](/references/index.md): pointers to external material
   - [Feedback](/feedback/index.md): how agents should work here
3. Treat concepts as what was true when written: check `generated.at`, `stale_after` and `status`,
   and verify a named file, function or flag still exists before relying on it.

## Write

- One concept per file in the directory matching its `type`: `Convention`, `Decision`, `Project`,
  `Reference` or `Feedback`. Frontmatter per [brain format](/conventions/brain-format.md): `type`,
  `title`, a one-sentence `description`, and `generated: { by: <agent/model>, at: <ISO time with offset> }`.
- Update an existing concept rather than adding a duplicate. Add each new concept to its directory
  `index.md` with its description.
- Only a person confirming a fact adds `verified: [{ by: "human:<id>", at: ... }]`; agents never do.
- A wrong fact becomes `status: deprecated` with `superseded_by: /path/to/replacement.md`, so the history stays readable.
- Link with standard markdown and bundle-absolute paths: `[title](/decisions/x.md)`. No wikilinks.
- Record what the code and git history do not: decisions, reasons, preferences, gotchas.
- **This repository is public: never record secrets, credentials, email addresses, client names or
  personal details.**

## Commit

The git history is the audit log; there is no `log.md`. [Commits explain why](/feedback/commits-explain-why.md):
one commit per change, a subject saying what changed, and a body saying why (what prompted it and what
it replaces). [No agent attribution](/feedback/no-attribution.md): no `Co-Authored-By:` trailer or
"Generated with" banner; the agent is recorded in `generated.by`. Run `bin/okf-check` before committing.
