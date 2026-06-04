---
name: refactor-safely
description: Use this skill when the user asks to refactor, clean up, restructure, or improve code without changing behavior. Triggers include "refactor X", "clean this up", "this is messy", "extract Y", "simplify Z". In Russian — "перепиши", "почисти код", "вынеси в функцию". Distinct from feature work — refactor changes structure, not behavior. If behavior must change, that's a feature, use implementation-plan.
---

# Refactor Safely

## Purpose

Improve internal structure without changing observable behavior. Avoid
the broad-rewrite trap.

## When to use

- Code that works but is hard to read or extend
- Duplication that's about to spread further
- Naming that lies about what code does
- Pattern blocking a feature you're about to build

## When not to use

- Behavior change — that's a feature
- "It feels old" — not a reason. Have a concrete pain.
- Greenfield code — design correctly from start

## Principles

### 1. Identify current behavior

Before changing anything: what does this code currently do? Including
edge cases, error paths, side effects.

If you can't articulate current behavior — you can't refactor safely.

### 2. Tests first (when possible)

- Existing tests cover this code? — run them, confirm green
- No tests? — write characterization tests for **current** behavior
  (even the weird parts) before changing
- Can't test? — extra small steps, manual smoke between each

### 3. Small steps

Each step:
- Compiles
- Tests pass
- Could be committed independently
- Has one clear purpose

If a step takes 30+ minutes — break it down.

### 4. Preserve public APIs

Unless explicitly asked for breaking changes:
- Function signatures stay
- Exported types stay
- HTTP routes stay
- Schema stays
- CLI flags stay

If you must change a signature: keep the old one as a deprecated
wrapper.

### 5. Avoid broad rewrites

Resist whole-module rewrites. Causes:
- Long-running branches that can't merge
- Hidden behavior changes
- Lost git history
- Risk concentrated at the merge

Refactor in place, in small steps.

### 6. Explain tradeoffs

State the tradeoff:
- "Extracted helper — slight indirection cost, removes 4 duplications"
- "Moved validation to middleware — coupling to framework, but routes
  no longer repeat checks"

## Process

```
1. Define scope
2. List current pain
3. List current behavior to preserve
4. Verify or write tests
5. Plan steps
6. Execute one step
7. Verify (test + smoke)
8. Commit
9. Repeat from 6 until done
10. Run full test suite
11. PR with before/after summary
```

## Output format

```markdown
# Refactor: <area>

## Pain
- ...

## Behavior to preserve
- ...

## Out of scope
- ...

## Steps
1. ... (commit)
2. ... (commit)

## Tests covering this
- ...
```

## Anti-patterns

- "Let me also fix this unrelated thing" — stop. New PR.
- Renaming + moving + reformatting in one commit
- Skipping tests "because it's just a refactor"
- Changing a public API silently
- Long-running refactor branches
- Replacing one abstraction with another equally complex
- Extracting a "helper" used in only one place
