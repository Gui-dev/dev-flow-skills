---
name: dev-plan
description: Use first in the dev-flow chain to interview the user about an idea, feature, or change, confirm requirements and stack choices, define acceptance criteria, write a short spec when needed, split work into small vertical tasks, and isolate a branch or worktree before any production code.
---

# Dev Plan

**Core principle:** No production code until scope is agreed and work is split into provable tasks.

If invoked without `dev-flow`, this is still phase 1 of that chain.

## Step 0 — Requirements interview (never invent decisions)

Do not guess stack, framework, database, architecture, integrations, or scope. For a new app or non-trivial feature, interview the user before designing anything.

- **Existing codebase:** inspect the relevant files, configs, and manifests first. Summarize the stack and constraints you found, then ask only about unresolved product and design decisions.
- **Greenfield or a vague idea:** ask about product, users, flows, platform, stack, data, and constraints. Use short rounds of at most 3–5 questions; prefer concrete multiple-choice options with a recommendation and a short reason. Wait for answers before moving to the next round.

Topics to resolve, skipping what is already answered or irrelevant:

- **Product:** problem, users, core user flows, must-haves, non-goals.
- **Platform and stack:** web/mobile/desktop/CLI/API, language/framework, frontend/backend, package manager, UI/styling.
- **Data:** database/storage, data model, migrations, seed data.
- **Security and integrations:** auth/permissions, roles, external APIs/services, payments, email.
- **Delivery and quality:** hosting/deployment, expected scale, performance, offline/security/compliance needs, testing strategy.
- **Acceptance criteria and known risks.**

**Delegation rule:** if the user says "decide for me" or accepts a recommendation, record the choice as an explicit user-approved decision. Never silently fill a gap with an assumption. If an answer is unknown, mark it as an open question or propose a default and confirm it.

For trivial changes or bugfixes, use a lightweight interview: confirm only the decisions that affect behavior or implementation.

## Decision log

For multi-task work, start the plan file with this compact log and update it whenever a decision is made or a ruling changes the plan:

```markdown
## Decisions
- Confirmed:
  - <topic>: <choice> — source: <user answer | existing code | user-approved delegation>
- Delegated:
  - <topic>: delegated by user; choice: <choice> — approved: <when/how>
- Open:
  - <question> — owner: <user>; blocks: <decision/task>
```

Never move an item from Open to Confirmed without a user answer or explicit user approval of a proposed default. Record superseded rulings with their replacement instead of deleting them silently.

## Steps

1. **Understand** — turn the interview answers into the problem, goals, non-goals, and checkable acceptance criteria.
2. **Design the approach** — exact files/interfaces, test seams, key decisions, and risks. Every decision must come from existing code, an interview answer, or explicit user delegation. No production code yet.
3. **Write the short spec** — for non-trivial work, write a concise spec/design covering the problem, confirmed stack/data/security/delivery decisions, acceptance criteria, non-goals, and risks; get user approval before writing code.
4. **Split into tasks** — small vertical slices ordered by dependency. Each task is a self-contained brief for a fresh implementer subagent: it lists files/interfaces, tests, acceptance criteria, and commit. Split layers horizontally only for mechanical wide refactors.
5. **Isolate** — create a branch or worktree before the first implementation; never start on main.
6. **Record** — keep the interview answers, decision log, plan, progress, and rulings in a file for multi-task work; record rulings when reality contradicts the plan.

## Exit gate

- Interview is complete: product/scope and all material stack, data, security, and delivery decisions are confirmed or explicitly delegated.
- The decision log has no silently assumed entries; every Confirmed item has a source and every Open item names what it blocks.
- Acceptance criteria are explicit and checkable.
- Every task has files/interfaces, tests, and a checkable result.
- Spec/design is approved for non-trivial work.
- Branch or worktree exists.
- No production code has been written yet.

Present the approved plan and the Task 1 brief to the user. Wait for explicit authorization for Task 1, then load `dev-task`. Do not start implementation without that authorization.
