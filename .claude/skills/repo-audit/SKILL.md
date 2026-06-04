---
name: repo-audit
description: Use this skill before making any non-trivial change to an unfamiliar repository. Triggers include "I just cloned this repo", "what does this project do", "first time looking at this codebase", or any request to modify code in a project Claude hasn't inspected yet. In Russian — "первый раз вижу проект", "разберись с кодом", "что тут вообще". Always run this before architecture-review or implementation-plan if Claude is new to the repo.
---

# Repo Audit

## Purpose

Map an unfamiliar codebase before changing anything. Output is a mental
model: stack, structure, commands, risks.

## When to use

- First time touching a repo
- Switching to a feature in a part of the codebase you haven't seen
- Before architectural changes or large refactors

## When not to use

- You already audited recently and the repo hasn't changed materially
- Single-file edit in code you wrote yourself
- Greenfield project (use `product-brief-to-tech-plan`)

## Process

### 1. Top-level scan

```bash
ls -la
cat README.md 2>/dev/null | head -100
cat package.json 2>/dev/null | head -50
cat pyproject.toml 2>/dev/null
cat Cargo.toml 2>/dev/null
cat go.mod 2>/dev/null
```

Note: package manager (npm/pnpm/yarn/uv/poetry/cargo), language,
runtime version requirement.

### 2. Map structure

```bash
tree -L 3 -I 'node_modules|dist|build|.next|__pycache__|.venv|coverage'
```

Identify: where the entry point is, where business logic lives, where
tests are, what's generated vs hand-written.

### 3. Build / test / lint commands

```bash
# Node
cat package.json | jq '.scripts'

# Python
grep -E '^\[tool\.|^\[project\.scripts' pyproject.toml

# Makefile
cat Makefile 2>/dev/null

# CI (often the source of truth)
ls .github/workflows/ 2>/dev/null
```

Record: install, dev, build, test, lint, typecheck, format.

### 4. Configs and conventions

```bash
ls -la | grep -E '^\.|rc$|config'
```

Look at: `.eslintrc*`, `.prettierrc*`, `tsconfig.json`, `pyproject.toml`,
`.editorconfig`, `.env.example`, `Dockerfile`, `docker-compose.yml`,
`.github/`, `.gitlab-ci.yml`.

### 5. Existing docs

```bash
find . -maxdepth 3 -name "*.md" \
  -not -path '*/node_modules/*' \
  -not -path '*/.next/*' \
  | head -30
```

Read: `README.md`, `CONTRIBUTING.md`, `docs/`, `CLAUDE.md`,
`docs/decisions/` (ADRs).

### 6. Risk surfaces

Flag for the user:

- **Hardcoded secrets** —
  `git grep -i 'api_key\|secret\|password' -- ':!*.lock'`
- **Duplicate logic** — same function name in multiple files
- **Stale dependencies** — `npm outdated`, `pip list --outdated`
- **Unused files** — directories with no recent commits
- **Mixed conventions** — different formatters fighting each other

### 7. Git context

```bash
git log --oneline -20
git branch -a | head -20
git status
```

### 8. Output: starter doc

```markdown
# <Repo> — Audit

## Stack
- Language / runtime: ...
- Package manager: ...
- Framework: ...
- Database: ...

## Structure
\`\`\`
<key directories>
\`\`\`

## Commands
| Action | Command |
|---|---|

## Conventions
- ...

## Existing docs
- README — covers X, missing Y

## Risk flags
- ...

## Next safe action
- ...
```

## Anti-patterns

- Reading only the README and assuming it matches reality
- Skipping test commands ("we'll figure it out") — they're the
  fastest signal of project health
- Ignoring CI configs — they have the real commands
- Recommending changes before identifying conventions
