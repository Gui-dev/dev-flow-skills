---
name: dev-flow
description: Use when building, changing, or fixing software in a repository — features, bugfixes, or multi-step implementation work. Entry point that orchestrates dev-plan, dev-task, dev-debug, and dev-finish with mandatory fresh subagents and without skipping gates.
---

# Dev Flow

**Core principle:** Understand before planning, prove before building, verify before claiming, review before calling it done.

This skill is the conductor. Do not implement from this file alone, and do not implement task code inline: the main agent plans, delegates to fresh subagents, verifies their work, commits, and integrates. Load and follow each required phase skill in order; a phase is not complete until its skill is loaded and its exit gate is met.

## Required chain

1. **`dev-plan`** — interview user on product, stack, data, and constraints, write short spec/acceptance criteria, split into vertical task briefs, create branch/worktree. Always first.
2. **`dev-task`** — orchestrate every task: fresh implementer subagent → fresh spec reviewer → fresh quality reviewer → fix loop → main-agent fresh verify → commit. Stop for user authorization before every task; repeat per task.
3. **`dev-debug`** — load immediately on any unexpected failure or when fixing a bug; dispatch a fresh fix subagent, then return to `dev-task`.
4. **`dev-finish`** — fresh whole-branch review, main-agent full suite, requirements checklist, merge/PR/keep, cleanup. Only after all tasks pass.

## Hard gates

- Never skip a phase because the work seems small or the user is in a hurry. Scale the content inside a phase, not the chain.
- No production code before a test that failed.
- No "done", "passing", or "fixed" claim without a fresh command run and its output read.
- No task finished while review findings are open.
- Human gate: never start a task, start the next task, or begin `dev-finish` without explicit user authorization. After each task commit, stop and present the review package for that task.
- If the user asks to skip tests, review, or verification, refuse and continue; manual checks do not replace evidence.
- Load the phase skill before acting in that phase. If you move to the next phase, load its skill first.
- Subagents are mandatory for implementation and review. If the subagent tool is unavailable, stop and ask the user before falling back to inline work.
- Plan/spec contradicts reality: decide, record the ruling, continue. Irreversible, security-sensitive, or shared-branch actions: stop and ask.
- Multi-task work: keep progress and rulings in a file so they survive context compaction.

## Red flags

- "Too simple to test" / "I'll test after" / "already manually tested"
- "Tests pass" with no fresh command output
- Skipping review because "it's obvious"
- Main agent implementing a task itself instead of delegating
- Auto-starting the next task or next phase without user authorization
- Using the implementer's own report as review evidence
- Fixing without a reproduction
- Silently changing the plan or weakening a test to make it pass
