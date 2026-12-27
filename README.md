# dev-flow-skills

Reusable [OpenCode](https://opencode.ai) skills for planning, implementing, reviewing, and finishing repository work with strict TDD, independent subagent review, fresh verification, and explicit human approval gates.

## Skills

| Skill | Purpose |
| --- | --- |
| `dev-flow` | Entry point that chains every phase and enforces the hard gates. |
| `dev-plan` | Clarify requirements, define acceptance criteria, split work into vertical task briefs, and isolate a branch or worktree. |
| `dev-task` | After user authorization, run one task with a fresh implementer subagent, fresh spec and quality reviewers, a fix loop, fresh verification, and a commit. Stops and reports for review after every task. |
| `dev-debug` | Reproduce failures, confirm root cause with falsifiable hypotheses, add a regression test, and return to the task loop. |
| `dev-finish` | Dispatch a fresh whole-branch reviewer, run the full suite, verify requirements, integrate, and clean up. |

## Workflow

```text
dev-flow
  -> dev-plan
  -> [user authorizes Task 1]
  -> dev-task (implement -> spec review -> quality review -> fix loop -> verify -> commit)
  -> [user reviews and authorizes Task 2, ...]
  -> dev-debug (only when something fails unexpectedly)
  -> [user authorizes finish]
  -> dev-finish
```

Each phase skill has an exit gate and hands off to the next skill in the chain. Every task requires explicit user authorization before implementation starts, and work stops after each task commit so the user can review the result before continuing.

## Requirements

- OpenCode V2 or another runtime that supports the `skills` directory layout and subagent delegation.
- Skills expect fresh-context subagents for implementation and review. If subagents are unavailable, the flow stops and asks the user before falling back to inline work.

## Installation

Clone the repository:

```sh
git clone https://github.com/Gui-dev/dev-flow-skills.git ~/dev-flow-skills
```

Add the skills directory to `~/.config/opencode/opencode.json` (or `opencode.jsonc`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/dev-flow-skills/skills"]
}
```

You can also clone directly into a directory already tracked by OpenCode, such as `~/.config/opencode/skills`, but pointing the `skills` array at this repository keeps the skills separate from other local skills.

Reload OpenCode or run `/reload`, then check `/skills`. The repository is designed to be the single source of truth for these skills.

## Usage

- Start a feature or bugfix with `@dev-flow` and let it chain through the phases.
- Or invoke a phase explicitly with `@dev-plan`, `@dev-task`, `@dev-debug`, or `@dev-finish`.
- Review the plan and task brief before authorizing Task 1.
- After each task, review the reported commit, diff, test evidence, and review verdicts before authorizing the next task.

## Updating

```sh
cd ~/dev-flow-skills
git pull
```

OpenCode reloads local skill files on change; run `/reload` if the list does not refresh immediately.
