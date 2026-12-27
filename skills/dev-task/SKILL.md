---
name: dev-task
description: Use in the dev-flow chain to run each planned task only after explicit user authorization, orchestrating a fresh implementer subagent, fresh spec and quality reviewers, fix loop, main-agent fresh verification, commit, and a stop-and-report review gate before the next task.
---

# Dev Task

**Core principle:** One test → one implementation → independent review → fresh proof → commit. The main agent orchestrates; it does not implement task code itself.

Prerequisite: `dev-plan` completed (branch/worktree and task briefs exist). If not, load `dev-plan` first.

If the subagent tool is unavailable, stop and ask the user before doing inline work.

## Authorization gate — before every task

Before dispatching the implementer for a task, present:

- Task number and goal.
- Files/interfaces it will touch.
- Tests it will add or change.
- Acceptance criteria and commit scope.

Then wait for explicit user authorization such as "authorize Task N" or "go". Do not dispatch any implementer subagent until the user authorizes that task. If authorization is withheld or the user changes scope, update the plan/progress file and stop for further instruction.

## Delegation loop — run once per authorized task

1. **Implementer subagent (fresh context)** — dispatch with the task brief: goal, files/interfaces, acceptance criteria, required tests, relevant spec/plan excerpts, and these rules:
   - RED: write one failing test, run it, and watch it fail for the expected reason before any production code.
   - GREEN: write the minimum code to pass; run task tests, then the full suite.
   - Refactor only while green.
   - Touch only this task's scope; do not commit.
   - Report files changed, exact commands run with output, RED/GREEN evidence, and any concerns.
2. **Spec reviewer subagent (fresh context, not the implementer)** — give it the task brief, acceptance criteria, and diff range. It reads the actual diff/tests, not the implementer's justification, and returns PASS or FAIL with missing, extra, or incorrect items.
3. **Quality reviewer subagent (fresh context, only after spec PASS)** — give it the task brief and diff. It reviews correctness, test quality, edge cases, maintainability, and security, then returns findings as Critical / Important / Minor with file:line.
4. **Fix loop** — any spec FAIL or Critical/Important finding blocks completion. Dispatch a fresh fix subagent with the exact findings and task brief; require a reproducing test, then fix, then task tests plus full suite. Re-run the relevant reviewer on the fix diff. Record any declined finding and the reason for the user. Repeat until both reviewers pass.
5. **Main-agent verification** — after reviews pass, the main agent itself runs fresh commands for every claim (tests, lint, build), reads the full output, and checks the acceptance criteria and task diff. Never rely on a subagent's report as verification.
6. **Commit** — only then commit the verified task with a clear message.
7. **Stop and report** — do not start the next task. Present the task review package: commit hash, diff command/stat, files changed, exact fresh test/lint/build results, spec/quality verdicts, findings fixed or declined, and any risks or open questions. Ask for authorization to start the next task (or to begin `dev-finish` after the final task).
8. **Next task** — only after explicit authorization, repeat the loop for the next planned task. Do not batch tasks or skip review on small ones.

## Bug path

On an unexpected failure or bug, load `dev-debug` before any fix attempt. It returns to this loop for review, verification, and commit. Debugging stays within the authorized task's scope; if the root cause requires changing files or behavior outside that task, stop and ask for authorization before continuing.

## Non-negotiable rules

- No main-agent inline implementation of task code unless subagents are unavailable and the user approves the fallback.
- No production code before a test that failed.
- One test → one implementation per cycle; do not batch tests for imagined behavior.
- No reviewer in the same context as the implementer, and no implementer self-review as the only review.
- No commit before independent review passes and the main agent's fresh verification passes.
- No "done", "passing", or "fixed" claim without a fresh command run and its output read.

## Exit gate

Every authorized planned task has an implementer report, spec PASS, quality PASS, closed findings, main-agent fresh verification, a commit, and a review package presented to the user. Never auto-start the next task or load `dev-finish`; wait for explicit user authorization.
