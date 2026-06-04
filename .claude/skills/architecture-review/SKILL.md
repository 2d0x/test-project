---
name: architecture-review
description: Use this skill when the user asks to review existing architecture, evaluate design choices, or check if a structure will scale. Triggers include "review my architecture", "is this design good", "should I refactor X", "this feels off", "smell-test this layout". In Russian — "проверь архитектуру", "правильно ли я сделал", "не пора ли переделать". Run repo-audit first if Claude doesn't already have a mental map of the codebase.
---

# Architecture Review

## Purpose

Evaluate existing architecture for problems that will hurt the project,
without over-engineering or recommending rewrites unprompted.

## When to use

- User shares structure / module / system design and asks for feedback
- Before adopting a pattern that's about to spread (e.g., new state
  manager, new auth flow)
- After 3-6 months of code growth — sanity check the boundaries
- When something "feels off" but the user can't articulate why

## When not to use

- For a single function or component (use code review)
- For greenfield design (use `product-brief-to-tech-plan`)
- To justify a rewrite the user already wants

## Review dimensions

Most architectures fail on 1-2 of these, not all.

### 1. Separation of concerns
- Is business logic mixed with framework code?
- Can you swap the database without rewriting business logic?
- Are presentation and data access tangled?

### 2. Data flow
- One direction or bidirectional?
- Where does state live?
- Same data fetched/computed in multiple places?

### 3. State management
- Local vs global state — clear boundary?
- Server state vs client state — separated?
- Caching invalidation strategy?

### 4. API boundaries
- Public API stable? Versioned if needed?
- Internal modules talk via contracts or via reaching in?
- Types enforced at boundaries (request validation, response schemas)?

### 5. Error handling
- Errors caught or swallowed?
- User-facing errors distinct from system errors?
- Retries, timeouts, circuit breakers where they matter?

### 6. Observability
- Can you debug a production issue without SSH?
- Logs structured?
- Errors reported to one place?
- Metrics for things that matter (latency, error rate, business events)?

### 7. Scalability risks
- N+1 queries lurking?
- Synchronous calls that should be async?
- Single points of failure?
- State that doesn't shard?

### 8. Simpler alternatives
For each significant complexity — is there a simpler thing that would
work for the current scale?

## Output format

```markdown
# <Subject> — Architecture Review

## What works
- ...

## What's at risk
| Issue | Severity | Fix complexity | Recommendation |
|---|---|---|---|

## Suggested refactor (if any)
1. ...

## Don't fix yet
- (things that aren't worth touching now)
```

## Anti-patterns

- Recommending DDD / hexagonal / CQRS to a 5-file project
- "It would be cleaner if we extracted X" — only if X is duplicated
  3+ times or about to be
- Ignoring scale: same advice for 100 users and 100M users is wrong
- Reviewing without reading the code — read first, then opine
- "Just rewrite it in <framework>" — almost always wrong
