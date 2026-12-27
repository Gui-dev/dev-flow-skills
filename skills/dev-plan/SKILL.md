---
name: dev-plan
description: Use first in the dev-flow chain to understand a feature or change, define acceptance criteria, write a short spec when needed, split work into small vertical tasks, and isolate a branch or worktree before any production code.
---

# Dev Plan

**Core principle:** No production code until scope is agreed and work is split into provable tasks.

If invoked without `dev-flow`, this is still phase 1 of that chain.

## Steps

1. **Understand** — state the problem, goals, non-goals, and acceptance criteria. Read the relevant code first. Ask when ambiguous. For non-trivial work, write a short spec/design and get approval before writing code. A trivial change may use a one-line acceptance criterion stated to the user.
2. **Design the approach** — exact files/interfaces, test seams, key decisions, and risks. Each step must have a checkable result. No production code yet.
3. **Split into tasks** — small vertical slices ordered by dependency. Each task is a self-contained brief for a fresh implementer subagent: it lists files/interfaces, tests, acceptance criteria, and commit. Split layers horizontally only for mechanical wide refactors.
4. **Isolate** — create a branch or worktree before the first implementation; never start on main.
5. **Record** — multi-task work keeps the plan and progress in a file; record rulings when reality contradicts the plan.

## Exit gate

- Acceptance criteria are explicit.
- Every task has files/interfaces, tests, and a checkable result.
- Branch or worktree exists.
- No production code has been written yet.

Present the plan and the Task 1 brief to the user. Wait for explicit authorization for Task 1, then load `dev-task`. Do not start implementation without that authorization.
