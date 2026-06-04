---
name: security-review
description: Use this skill when the user asks to security-review code, before adding auth/payments/file-uploads/PII handling, or before deploying anything to production for the first time. Triggers include "is this secure", "review for security issues", "check for vulnerabilities", "audit auth flow". In Russian — "проверь безопасность", "нет ли уязвимостей", "ревью на безопасность". Run before merging anything that touches auth, payments, or user data.
---

# Security Review

## Purpose

Catch common product security risks before they ship. Covers ~80% of
real-world bugs.

## When to use

- Before merging code touching: auth, payments, file uploads, PII,
  email, webhooks, third-party callbacks
- Before going to production for the first time
- After a dependency update with known CVEs
- When a security report comes in

## When not to use

- Bug not security-related — use `test-and-debug`
- Feature still in design — note security in `implementation-plan`

## Checklist

### 1. Secrets

- [ ] No API keys, tokens, passwords, DB URLs in source files
- [ ] No secrets in commit history
  (`git log -p | grep -i 'key\|secret'`)
- [ ] All secrets via env vars, with `.env` in `.gitignore`
- [ ] `.env.example` exists
- [ ] No secrets in client bundle
- [ ] No secrets in logs, error messages, telemetry

Tools: `gitleaks detect`, `trufflehog`, `detect-secrets`.

### 2. Authentication

- [ ] Password storage: bcrypt / argon2 / scrypt (NOT md5, sha1,
  sha256, plain)
- [ ] Sessions / JWTs signed with a secret in env
- [ ] Session expiry is set
- [ ] Refresh token rotation if used
- [ ] Logout invalidates server-side state when applicable
- [ ] Password reset uses one-time, time-limited tokens
- [ ] Rate limiting on login + password reset
- [ ] No user enumeration (login error doesn't leak email existence)

### 3. Authorization

- [ ] Every protected endpoint checks identity AND permission
- [ ] No "trust the client" — server validates ownership
- [ ] Role / permission checks at the boundary, not deep inside
- [ ] Object-level access control (no IDOR)

Common bug: `/api/orders/:id` returns the order without checking it
belongs to the requesting user.

### 4. Input validation

- [ ] All request bodies validated with a schema
- [ ] Query params and path params validated
- [ ] File uploads: size limit, type check, content sniff (don't
  trust extension)
- [ ] Free-text: length limit, escape on output
- [ ] No `eval`, `Function()`, `exec`, `shell=True` on user input
- [ ] SQL: parameterized queries everywhere
- [ ] Path traversal: don't let user input become a file path

### 5. Output / encoding

- [ ] HTML escapes user content (templates do this — confirm not
  bypassed via `dangerouslySetInnerHTML`, `v-html`, `safe`)
- [ ] `Content-Type` correct
- [ ] JSON responses don't leak internal IDs / tokens / hashes
- [ ] Error responses don't leak stack traces in production

### 6. Dependencies

- [ ] `npm audit` / `pnpm audit` / `pip-audit` reviewed
- [ ] No critical vulnerabilities ignored without reason
- [ ] Lockfile committed
- [ ] No suspicious packages

### 7. File system / network

- [ ] No user input in file paths without strict whitelist
- [ ] Outbound HTTP: no SSRF
- [ ] Webhook handlers verify signatures (Stripe, GitHub, etc.)
- [ ] No XXE in XML parsing

### 8. Data privacy

- [ ] PII isn't logged at debug level
- [ ] Tokens / passwords / card numbers never in logs
- [ ] Database backups have access controls
- [ ] Personal data deletion flow exists if required

### 9. Environment / config

- [ ] Different secrets in dev / staging / prod
- [ ] CORS configured with specific origins, not `*` for credentialed
- [ ] CSP set on HTML responses
- [ ] Cookies: `Secure`, `HttpOnly`, `SameSite` set
- [ ] HTTPS enforced in production

### 10. Logging / monitoring

- [ ] Auth failures logged
- [ ] Authorization failures logged
- [ ] Suspicious patterns alert
- [ ] Logs don't leak secrets or full PII

## Output format

```markdown
# Security Review — <area>

## Critical (fix before merge)
- ...

## High (fix this sprint)
- ...

## Medium (track in backlog)
- ...

## Pass
- ...

## N/A
- ...
```

## Anti-patterns

- "We'll add security later"
- Trusting client for auth state
- Custom crypto — use established libraries
- Sanitizing on input only — escape on output
- Ignoring `npm audit` because "they're all transitive"
