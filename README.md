# branchout-brain

Shared, versioned memory for the [branchout](https://github.com/Branchout/branchout) projection.
Any agent working in the projection reads and writes it, so work can move between agents, and git
makes every change auditable.

It is an [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) v0.3
bundle: markdown files with YAML frontmatter, one concept per file, listed by each directory's
`index.md`. Agents start at [MEMORY.md](MEMORY.md), which holds the rules.

## How agents find it

- **Claude**: the projection's `Branchoutfile` sets `BRANCHOUT_CLAUDE_MEMORY=branchout-brain`, so
  `branchout claude` points Claude's auto memory at this repo.
- **Codex and other AGENTS.md agents, Gemini**: the projection root `AGENTS.md` / `GEMINI.md` point here.

## Auditing

There is no `log.md`. Every change is its own commit, and the body explains why it was made.

```bash
git log -p                      # every change and its reason
git log -p -- decisions/        # one area
bin/okf-check                   # validate the bundle
```

## Setup after cloning

```bash
git config core.hooksPath .githooks
```

The hooks run `bin/okf-check` and reject commit messages that have no body.

## Public

This repository is public. It never holds secrets, credentials, email addresses, client names or
personal details.
