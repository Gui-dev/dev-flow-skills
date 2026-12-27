---
name: dev-finish
description: Use last in the dev-flow chain after all tasks are complete to dispatch a fresh whole-branch reviewer, run the full suite fresh in the main agent, verify requirements, integrate via merge/PR/keep, and clean up.
---

# Dev Finish

**Core principle:** The branch is not done until it is independently reviewed as a whole and freshly proven against the requirements.

Prerequisite: every task in `dev-task` is complete and the user has explicitly authorized starting `dev-finish`. If not, wait.

If the subagent tool is unavailable, stop and ask the user before doing inline work.

## Steps

1. **Dispatch a fresh whole-branch reviewer** — give it the spec, plan, acceptance criteria, and the full branch diff; do not give it the implementers' reports. It checks integration between tasks, missing or extra requirements, leftover debug code, test quality, and regressions, then returns PASS or FAIL with findings (Critical / Important / Minor, file:line).
2. **Fix findings** — any FAIL or Critical/Important finding goes back through the `dev-task` fix loop: fresh fix subagent → fresh re-review of the fix diff → main-agent fresh verification → commit. Repeat until the branch reviewer passes.
3. **Main-agent full suite** — the main agent runs the complete test suite (plus lint and build when configured) fresh and reads the full output. Never reuse an earlier run or a subagent's claim.
4. **Requirements checklist** — verify each acceptance criterion item-by-item with concrete evidence.
5. **Integrate** — merge, open a PR, or keep the branch as appropriate. Ask before irreversible, shared-branch, or destructive actions.
6. **Clean up** — remove the migrated worktree or temporary branch only when safe; record decisions and final status.

## Exit gate

- Whole branch reviewed by a fresh-context reviewer and passed.
- All findings fixed and re-reviewed, or explicitly declined with reasons recorded.
- Full suite green with fresh main-agent output read.
- Every requirement verified with evidence.
- Integration choice carried out.
- Cleanup done or documented.

Only after this gate may you tell the user the work is done.
