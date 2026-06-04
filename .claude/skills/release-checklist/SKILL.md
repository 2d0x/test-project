---
name: release-checklist
description: Use this skill before shipping a release — first production deploy, version bump, public launch, or weekly/sprint release. Triggers include "ready to ship", "release X", "deploy to prod", "v1.0", "go live", "publish to npm". In Russian — "готов к релизу", "деплой на прод", "выкатываем". Walks through gates that should be green before the change reaches users.
---

# Release Checklist

## Purpose

Last-mile gates before code reaches users. Catches "I forgot the
migration" / "env var isn't set" / "tests pass locally but not in CI".

## When to use

- First deploy to production
- Cutting a versioned release
- Sprint-end deploy
- Pre-launch hardening pass
- After significant infra change

## When not to use

- Mid-feature work — too early
- Pure docs / typo fix — overkill

## Checklist

Mark: ✅ pass / ❌ fail / ⏭ N/A.

### Code quality

- [ ] Test suite green (unit + integration)
- [ ] Lint clean
- [ ] Typecheck clean
- [ ] Build succeeds in production mode (`NODE_ENV=production`)
- [ ] No `TODO`/`FIXME`/`XXX` blocking the release
- [ ] No `console.log` debug calls left
- [ ] No commented-out code blocks
- [ ] No `--no-verify` commits

### Dependencies

- [ ] Lockfile committed and in sync
- [ ] `npm audit` / `pip-audit` reviewed; no unaddressed criticals
- [ ] No new deps with single contributor or no recent activity
- [ ] Production deps don't depend on dev tools

### Environment

- [ ] Required env vars listed in `.env.example`
- [ ] Required env vars set in deployment target (verify, don't assume)
- [ ] Different secrets in dev / staging / prod
- [ ] Feature flags configured for the right environment
- [ ] Third-party integrations using production credentials

### Database / migrations

- [ ] Migration runs cleanly on a copy of prod data
- [ ] Migration reversible OR you have a recovery plan
- [ ] No long-running locks on heavily-used tables
- [ ] Indexes created CONCURRENTLY where supported (Postgres)
- [ ] Backup taken before destructive migration
- [ ] Schema drift between code and prod DB checked

### Observability

- [ ] Errors reported to error tracker (Sentry / similar)
- [ ] Structured logs in production
- [ ] Metrics for things that matter
- [ ] Alerts configured for downtime / spike in errors
- [ ] Logs don't leak secrets or full PII

### Security

- [ ] `security-review` skill run on user-facing changes
- [ ] HTTPS enforced
- [ ] CORS narrowed to needed origins
- [ ] Rate limiting on public endpoints
- [ ] Auth / authz checks on every protected route
- [ ] Webhook signatures verified

### Performance

- [ ] No new N+1 introduced
- [ ] Heavy work behind background jobs
- [ ] Caching strategy documented
- [ ] Bundle size hasn't regressed unexpectedly

### Rollback plan

- [ ] Path to revert (git revert + redeploy)
- [ ] If schema changed: how to roll forward fast vs back
- [ ] If external state changed: documented
- [ ] Decision-maker available during deploy window
- [ ] Deploy not on Friday afternoon (unless urgent)

### Documentation

- [ ] README install / run instructions still work
- [ ] `.env.example` matches actual required vars
- [ ] CHANGELOG / release notes drafted
- [ ] Breaking changes flagged loudly
- [ ] User-facing docs updated

### Pre-deploy smoke (staging)

- [ ] Deploy to staging
- [ ] Smoke test critical user flows
- [ ] Verify external integrations work in staging
- [ ] Check logs / errors for warnings
- [ ] Sign-off from someone other than yourself if available

### Production deploy

- [ ] Deploy in low-traffic window if possible
- [ ] Watch logs / errors / metrics for 15-30 min after
- [ ] Smoke test critical flows on prod
- [ ] Announce to team / users if user-visible

### Post-deploy

- [ ] Verify monitoring shows healthy
- [ ] Update status page / changelog if public
- [ ] Close related issues / PRs
- [ ] Note learnings for next release

## Known limitations

```markdown
## Known limitations
- Feature X works for new users only; existing users keep legacy flow
  until next release
```

## Anti-patterns

- "It worked locally, ship it"
- Skipping staging because "it's a small change"
- Deploying right before going offline
- No rollback plan for schema migration
- Adding env vars without updating deployment configs
- Skipping the release notes
