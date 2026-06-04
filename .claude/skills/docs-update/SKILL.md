---
name: docs-update
description: Use this skill when documentation has fallen out of sync with code, or after a change that affects setup, env vars, commands, or user-facing behavior. Triggers include "update the docs", "README is wrong", "document this", "the setup section is outdated". In Russian — "обнови README", "документация устарела", "опиши как это работает". Run as part of any feature/refactor that changes how someone runs or uses the project.
---

# Docs Update

## Purpose

Keep docs aligned with reality. Outdated docs are worse than no docs —
they actively mislead.

## When to use

- After change to: install steps, dev commands, env vars, config
  files, user-facing CLI/API, deployment process
- When you spot drift: README says X, code does Y
- Onboarding a teammate and seeing what's confusing
- Before public release

## When not to use

- Internal refactor with no user-visible change
- Trivial change (typo, dependency bump)

## What to update

### 1. README.md

Top of the project. Should answer in the first 30 seconds:

- **What is this?** One sentence.
- **Who is this for?** One sentence.
- **How do I run it?** Concrete commands.

Sections (only if applicable, in this order):

1. Title + short description
2. Status / version
3. Quick start — exact commands to get running
4. Prerequisites — node version, python, docker
5. Configuration — link to `.env.example`
6. Common commands — install / dev / build / test / lint / format
7. Architecture overview
8. Deployment — or link
9. Contributing
10. License

### 2. Setup instructions

Test by following your own README on a clean checkout.

```bash
cd /tmp && git clone <repo> && cd <repo>
# Run README's quick start verbatim
```

### 3. Environment variables

`.env.example` is the source of truth.

```env
# Database connection (required)
DATABASE_URL=postgresql://localhost:5432/myapp

# Anthropic API key (required for AI features)
ANTHROPIC_API_KEY=
```

For each var: required vs optional, what it does, example value (no
real secrets).

If you add a new env var to code — add it to `.env.example` in the
same commit.

### 4. Common commands

Show actual commands as they exist in `package.json` /
`pyproject.toml` / `Makefile`. Don't paraphrase.

### 5. Architecture notes

Non-obvious structural decisions in `README.md` (if short) or
`docs/architecture.md`.

For decisions worth preserving with reasoning — write an ADR:
`docs/decisions/ADR-NNN-slug.md`.

ADR format:
```markdown
# ADR-NNN: <Decision>

Status: Proposed | Accepted | Implemented | Superseded
Date: YYYY-MM-DD

## Context
Why is a decision needed?

## Decision
What did we decide?

## Consequences
What follows from this — good and bad?

## Alternatives considered
What did we reject and why?
```

### 6. Changelog

If the project has a `CHANGELOG.md`:
- Line for user-visible changes
- Group: Added / Changed / Deprecated / Removed / Fixed / Security
- Reference issue / PR numbers

Keep `CHANGELOG.md` only if you maintain it. A stale changelog is
worse than none.

## Process

```
1. Identify what changed in user-visible terms
2. Find docs touching that area:
   grep -r '<old behavior>' --include='*.md'
3. Update each — concise, executable
4. If structure changed, update navigation / index
5. Run setup yourself end-to-end on a fresh checkout
```

## Anti-patterns

- "I'll update docs later" — the change ships, docs never get updated
- Walls of text where 3 commands would do
- Docs duplicating code that drifts when scripts change
- `# TODO: write this section`
- Outdated screenshots
- Documenting internal implementation in user-facing README
- Missing `.env.example` updates
