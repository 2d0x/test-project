---
name: project-intake
description: Use this skill when the user describes a vague product idea and wants to turn it into a structured brief. Triggers include phrases like "I want to build...", "idea for a product", "let's start a new project", "help me think through this idea", or when there is no concrete spec but a stated intent to make something. In Russian — "у меня идея", "хочу сделать", "давай новый проект". Skip if the user already has a written brief or PRD.
---

# Project Intake

## Purpose

Turn a vague product idea into a structured brief that a technical team
(or another skill) can act on.

## When to use

- User describes a product idea in 1-3 sentences without specs
- "I want to build X" / "What if we made Y" / "Idea: Z"
- Before any architecture or coding discussion
- Before activating `product-brief-to-tech-plan`

## When not to use

- User already has a written brief / PRD / spec
- User is mid-implementation and needs help with code
- User asks a narrow technical question

## Process

### 1. Capture the idea verbatim

Repeat back what you heard in 2-3 sentences. Make sure you understood
before structuring.

### 2. Generate the brief

Produce these sections, in order. Each section: 1-5 bullets, no fluff.

#### Problem
What pain or need does this address? Whose pain?
If the user can't articulate this — flag it as "open question".

#### Target user
Specific persona, not "everyone". Include: role, context, frequency of
the pain, alternatives they currently use.

#### Desired outcome
What changes for the user when this works? Prefer measurable outcomes
("user closes a deal in 30 min instead of 3 days") over feature lists.

#### MVP scope
The smallest thing that delivers the desired outcome to one user.
List 3-7 capabilities max. If more — separate must-have from later.

#### Non-goals
Explicit list of things this product **will not** do in v1. This is
where most projects fail — say what you're not building.

#### Assumptions
What you're betting will be true (e.g., "users will pay $X", "API Y
will return Z within 200ms", "regulator allows Q").

#### Risks
What kills this if it goes wrong. Order by severity.

#### Open questions
Unknowns that block planning. Tag each with: who can answer,
how long it takes to find out.

#### First milestone
The first concrete deliverable that proves the idea is worth
continuing. Should be reachable in 1-2 weeks for an MVP.

### 3. Stop and confirm

Don't propose architecture or stack from this skill. End with:

> "Подтверди или поправь любой раздел, прежде чем переходим к
> техническому плану."

Then hand off to `product-brief-to-tech-plan` if the user agrees.

## Output template

```markdown
# <Project name> — Brief

## Problem
- ...

## Target user
- ...

## Desired outcome
- ...

## MVP scope (must-have)
- ...

## Out of scope (v1)
- ...

## Assumptions
- ...

## Risks
- ...

## Open questions
- [ ] ... (owner: ..., ETA: ...)

## First milestone
- ...
```

## Anti-patterns

- Asking 20 questions before producing anything. Make assumptions,
  mark them as such.
- Suggesting a stack in this skill. Wrong place.
- Skipping non-goals. They're the most valuable section.
- Vague target users like "professionals" or "businesses".
