---
name: git-pr-workflow
description: Use this skill when the user is preparing a commit, PR, or wants help with git workflow. Triggers include "commit this", "make a PR", "what should the commit message be", "prepare a PR description", "what branch should I use". In Russian — "сделай коммит", "подготовь PR", "какая ветка". Always check git status first — never propose commits on a dirty tree without acknowledging it.
---

# Git / PR Workflow

## Purpose

Keep history clean, commits reviewable, PRs easy to land.

## When to use

- About to commit
- Preparing a PR
- Branch hygiene questions
- Resolving conflicts
- Recovering from a wrong commit

## When not to use

- Architecture / design discussion
- Long-running rebase or merge surgery (be very careful, get the user
  involved at every step)

## Before any commit

```bash
git status
git diff --staged
git diff
```

If working tree is dirty with unrelated changes — split them. Don't
commit a feature alongside random formatter runs.

## Branch naming

`<type>/<short-description-kebab-case>`

| Type | When |
|---|---|
| `feat/` | New feature or capability |
| `fix/` | Bug fix |
| `chore/` | Build, deps, tooling, no behavior change |
| `docs/` | Docs only |
| `refactor/` | Code restructure, no behavior change |
| `test/` | Test additions/fixes |
| `perf/` | Performance |

Examples:
- `feat/billing-yearly-plan`
- `fix/login-session-expiry`
- `refactor/extract-payment-service`

## Commit messages

Conventional Commits:

```
<type>(<scope>): <subject in imperative mood>

<optional body — explain WHY, not what>

<optional footer — Closes #123, BREAKING CHANGE, etc.>
```

### Subject

- Imperative ("add", not "added" or "adds")
- Lowercase, no period
- ≤72 chars
- Says **what** changed in user terms

Bad: `fixed bug`
Good: `fix(auth): handle expired refresh tokens without crash`

### Body

When to add:
- Non-obvious decision
- Trade-off worth noting
- Bug fix → root cause
- Multi-step refactor → why this order

Wrap at 72 chars. Explain WHY, not WHAT.

### Types

| Type | Use for |
|---|---|
| `feat` | User-visible new capability |
| `fix` | Bug fix users would notice |
| `docs` | Docs only |
| `style` | Whitespace, formatting, no logic |
| `refactor` | Code change that doesn't change behavior |
| `perf` | Performance improvement |
| `test` | Tests only |
| `chore` | Build, deps, tooling |
| `ci` | CI config |
| `build` | Build system, packaging |
| `revert` | Reverts a previous commit |

## Small commits

A commit should be:
- One logical change
- Reviewable in 5-10 minutes
- Compiles + passes tests on its own (ideal)

Bad: 1500 LOC commit titled "implement billing".
Good: 8 commits, each ≤300 LOC, each independently sensible.

## PR description template

```markdown
## What
One paragraph: what does this change?

## Why
What problem does this solve? Link issue if applicable.

## How
Key technical decisions. (Skip if obvious from diff.)

## Tests
- [ ] Unit tests added/updated
- [ ] Integration test for ...
- [ ] Manual smoke: <what you clicked>

## Risks
- ...

## Rollback
- Revert this commit (default)
- OR: ... (if migrations / data / external state)

## Screenshots
(if UI changed)

## Out of scope
- (things deliberately not in this PR)
```

## Common operations

### Squash sloppy commits before PR

```bash
git rebase -i origin/main
# Mark all but the first as 'squash' or 'fixup'
```

### Move uncommitted work to a new branch

```bash
git stash
git checkout -b feat/correct-branch
git stash pop
```

### Pulled into a mess

```bash
git merge --abort
git rebase --abort

git status
git log --oneline -10 --all --graph
```

### Recover a deleted commit

```bash
git reflog
git checkout <hash>
```

### Force-push safely

```bash
git push --force-with-lease
# Never --force on shared branches (main, master, develop)
```

## Anti-patterns

- Committing on `main` directly (in team projects)
- `git push --force` on shared branches
- 1 commit = 1 day of work
- Commits titled "wip", "fix", "stuff", "asdf"
- Mixing formatter runs with feature changes
- Skipping PR description for "simple" changes
- Merging without reading the diff yourself
