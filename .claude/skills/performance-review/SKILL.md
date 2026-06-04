---
name: performance-review
description: Use this skill when the user reports slowness, asks to optimize, or wants a performance audit. Triggers include "X is slow", "optimize Y", "improve performance", "page loads in 3s", "API takes too long". In Russian — "тормозит", "оптимизируй", "ускорь", "медленно работает". Always measure first — don't guess where the bottleneck is.
---

# Performance Review

## Purpose

Find real bottlenecks. Fix them at the right layer. Don't optimize
what isn't slow.

## When to use

- User reports slowness with concrete numbers ("page takes 4s")
- Pre-launch performance pass
- After significant traffic / data growth

## When not to use

- "Feels slow" without measurement — measure first
- Architecture problem — use `architecture-review`
- Bug causing slowness (timeout, infinite loop) — use `test-and-debug`

## Principles

- **Measure before changing.** Without numbers you're guessing.
- **Fix the biggest thing first.** A 10x improvement on the slowest
  step beats 2x on everything else.
- **Don't trade clarity for negligible gains.**

## Checklist by layer

### 1. Network / API calls

- [ ] N+1 queries — one query per item in a loop
- [ ] Sequential calls that could be parallel (`Promise.all`,
  `asyncio.gather`)
- [ ] Calls returning more data than needed (pagination, fields)
- [ ] No timeout on outbound calls (will hang)
- [ ] No retry-with-backoff on flaky upstream
- [ ] Response not cached when it could be

### 2. Database

- [ ] Indexes on columns used in WHERE / JOIN / ORDER BY
- [ ] Composite indexes match actual query column order
- [ ] No `SELECT *` for wide tables
- [ ] EXPLAIN / EXPLAIN ANALYZE on slow queries — sequential scan on a
  large table is a red flag
- [ ] Connection pool sized correctly
- [ ] Bulk inserts use batching, not row-by-row
- [ ] Long transactions held open

### 3. Server-side compute

- [ ] Sync work blocking the event loop (Node.js)
- [ ] Heavy work on the request path that should be background
- [ ] CPU-bound work without worker threads / processes
- [ ] Memory leaks — RSS grows over time
- [ ] Streaming where possible vs buffering whole response

### 4. Client bundle

- [ ] Bundle > 500KB compressed — investigate
- [ ] Default-imports when only one helper needed
  (`import _ from 'lodash'` vs `import debounce from 'lodash/debounce'`)
- [ ] Code splitting at route boundaries
- [ ] Tree shaking enabled
- [ ] Source maps not shipped to production

### 5. Rendering (frontend)

- [ ] Re-renders triggered by stable data — check Profiler
- [ ] Large lists virtualized
- [ ] Images: webp/avif, correct size, lazy-loaded
- [ ] Fonts: subset, preloaded, swap fallback
- [ ] Layout thrashing in animations
- [ ] Critical CSS inlined; non-critical deferred

### 6. Caching opportunities

For each: where, what TTL, invalidation strategy.

- [ ] DB query results — read-heavy, rarely-changing data
- [ ] Computed responses — same input, same output
- [ ] CDN at the edge for static assets
- [ ] HTTP cache headers (`Cache-Control`, `ETag`)
- [ ] Memoization for pure functions called repeatedly

Always state cache invalidation strategy.

### 7. Background jobs

- [ ] Long work moved off request path
- [ ] Job queue has retry / dead-letter
- [ ] Idempotent — safe to retry
- [ ] Concurrency limits per job type
- [ ] Monitoring on queue length

## Process

```
1. Reproduce slowness with measurement
   (curl -w, browser DevTools, profiler, APM)

2. Identify top contributor
   - "API takes 4s" → which call?
   - "API call takes 2s" → which DB query?
   - "DB query takes 1.5s" → EXPLAIN

3. Hypothesis with measurement-based confidence

4. Apply minimum fix at the right layer

5. Re-measure — actually faster?

6. Stop when "fast enough"
```

## Output format

```markdown
# Performance Review — <area>

## Measurement
- Current: <metric>
- Target: <metric>
- Method: <tool / command>

## Top contributors
1. <issue> — <impact>

## Recommended fixes
| # | Fix | Expected gain | Cost |
|---|---|---|---|

## Don't optimize yet
- ...
```

## Anti-patterns

- Optimizing without measuring
- "Let's add Redis" before identifying the slow query
- Caching without invalidation strategy
- Premature parallelism
- "Throw more servers at it" — sometimes right, often delays the real fix
- Optimizing dev/test environments — production matters
- Changing 10 things at once
