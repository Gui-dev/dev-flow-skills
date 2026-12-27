---
name: dev-debug
description: Use when something fails unexpectedly or when fixing a bug — dispatch a fresh fix subagent to reproduce, find the root cause with falsifiable hypotheses, and add a regression test, then return to dev-task for review, verification, and commit.
---

# Dev Debug

**Core principle:** Understand the failure before changing code. The main agent orchestrates; a fresh subagent investigates and fixes.

If the subagent tool is unavailable, stop and ask the user before doing inline work.

## Steps

1. **Dispatch a fresh fix subagent** with the failure, relevant logs/output, the affected code context, and the rules below. Do not suggest the fix or share a previous implementer's defense.
2. **Reproduce** — build a tight failing loop that reliably shows the bug.
3. **Hypothesize** — form 3–5 falsifiable hypotheses and test one variable at a time.
4. **Find the root cause** — confirm the cause before editing anything.
5. **Regression test** — write a test that fails because of the bug and watch it fail.
6. **Fix** — make the minimum change to pass. Run the focused test, then the full suite.
7. **Review and verify** — return to `dev-task`: fresh spec/quality reviewers inspect the fix diff, the main agent runs fresh verification, and only then commits.
8. **Stuck rule** — after three failed fixes, stop and question the design or assumptions; do not keep trying random changes.

## Exit gate

- Root cause is recorded.
- Regression test failed before the fix and passes after.
- Full suite is green with fresh output read.
- Fix is independently reviewed and committed by the main agent.
- Return to `dev-task` for the next planned task, or load `dev-finish` if the branch work is complete.
