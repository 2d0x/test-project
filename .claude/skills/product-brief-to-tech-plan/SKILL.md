---
name: product-brief-to-tech-plan
description: Use this skill when the user has a confirmed product brief and asks to translate it into a technical execution plan. Triggers include "what stack should I use", "how would I build this", "help me plan implementation", "what's the architecture", or as a follow-up to project-intake. In Russian — "какой стек выбрать", "как это сделать", "набросай план". Skip if the brief is missing or contradictory — go back to project-intake first.
---

# Product Brief → Tech Plan

## Purpose

Convert a confirmed product brief into a technical execution plan.

## When to use

- A brief from `project-intake` has been confirmed
- User asks "how would I build this" or "what stack"
- Before scaffolding code or making architectural choices

## When not to use

- Brief is missing or vague — run `project-intake` first
- User is asking about an existing codebase — use `repo-audit`
- Implementation has already started — use `architecture-review`
  or `implementation-plan`

## Process

### 1. Re-read the brief

Don't infer the brief from memory — quote the relevant sections in your
plan so the user can verify.

### 2. Recommend a stack — with reasoning

For each major choice, explain in 1 sentence why this is right for
this project. Avoid "because it's popular".

Cover at minimum:

- **Language(s)** — runtime + version
- **Framework** — backend, frontend, full-stack
- **Database** — type + product
- **Auth** — provider or DIY
- **Hosting / deploy target** — where this runs
- **Background jobs / async** — if relevant
- **Storage** — files, blobs
- **External integrations** — payments, email, analytics
- **Observability** — logs, errors, metrics

### 3. Sketch app structure

Top-level folder layout. Don't over-decide.

```
project-root/
├── src/
│   ├── api/
│   ├── components/
│   ├── lib/
│   └── ...
├── tests/
├── docs/
└── ...
```

### 4. Data model assumptions

5-10 entities max for an MVP. Each: name, key fields, relationships.

### 5. Integrations

For each external service: what it's for, free tier limits, fallback
if it's down, who has the credentials.

### 6. Auth approach

Three concrete patterns to pick from. Recommend one with one-sentence
reasoning.

### 7. Deployment approach

How does code get from laptop to running. Include: where dev runs,
where staging runs (or none), where prod runs, how DB migrations
apply, rollback strategy in one sentence.

### 8. Milestones

Break MVP into 3-5 milestones, each ~1-2 weeks. Each: deliverable +
how to verify.

### 9. Risks

Technical risks specific to this stack/scope.

### 10. First implementation tasks

5-15 concrete tasks for the first milestone. Each task small enough
that Claude Code can do it in one session.

## Output template

```markdown
# <Project> — Tech Plan

## Stack
| Layer | Choice | Why |
|---|---|---|

## Structure
\`\`\`
project-root/
├── ...
\`\`\`

## Data model
| Entity | Key fields | Notes |
|---|---|---|

## Integrations
- ...

## Auth
- Recommended: ...

## Deployment
- ...

## Milestones
1. ...
2. ...

## Risks
| Risk | Severity | Mitigation |
|---|---|---|

## First tasks
- [ ] ...
```

## Anti-patterns

- Recommending the latest framework without checking what the user knows
- "We'll add microservices later" for an MVP — don't
- Skipping deployment because "we'll figure it out"
- Over-planning past milestone 2 (it'll change)
