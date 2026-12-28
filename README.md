# dev-flow-skills

![OpenCode](https://img.shields.io/badge/OpenCode-V2-111827)
![Skills](https://img.shields.io/badge/skills-5-2563eb)
![Commits](https://img.shields.io/badge/commits-Conventional%20Commits-f59e0b)
![License](https://img.shields.io/badge/license-Unlicense-blue)

Reusable agent skills for [OpenCode](https://opencode.ai), Claude Code, and Codex that run repository work through a disciplined development workflow: planning, small vertical tasks, TDD, independent subagent review, fresh verification, explicit human approval gates, and a controlled finish.

**Languages:** [English](#english) | [Português](#portugues)

## Index / Índice

### English

- [Overview](#en-overview)
- [Design goals](#en-design-goals)
- [Workflow at a glance](#en-workflow)
- [The five skills](#en-skills)
- [Skill reference](#en-skill-reference)
  - [`dev-flow`](#en-skill-dev-flow)
  - [`dev-plan`](#en-skill-dev-plan)
  - [`dev-task`](#en-skill-dev-task)
  - [`dev-debug`](#en-skill-dev-debug)
  - [`dev-finish`](#en-skill-dev-finish)
- [Non-negotiable rules](#en-rules)
- [Requirements](#en-requirements)
- [Installation](#en-installation)
  - [OpenCode](#en-install-opencode)
  - [Claude Code — manual](#en-install-claude-code)
  - [Codex — manual](#en-install-codex)
  - [Agent-assisted installation](#en-install-agent)
  - [Updating](#en-updating)
- [Usage](#en-usage)
- [Repository layout](#en-layout)
- [Tradeoffs](#en-tradeoffs)
- [Contributing](#en-contributing)
- [License](#en-license)

### Português

- [Visão geral](#pt-visao-geral)
- [Objetivos de design](#pt-objetivos)
- [Fluxo em uma visão geral](#pt-fluxo)
- [As cinco skills](#pt-skills)
- [Referência das skills](#pt-referencia-skills)
  - [`dev-flow`](#pt-skill-dev-flow)
  - [`dev-plan`](#pt-skill-dev-plan)
  - [`dev-task`](#pt-skill-dev-task)
  - [`dev-debug`](#pt-skill-dev-debug)
  - [`dev-finish`](#pt-skill-dev-finish)
- [Regras invioláveis](#pt-regras)
- [Requisitos](#pt-requisitos)
- [Instalação](#pt-instalacao)
  - [OpenCode](#pt-install-opencode)
  - [Claude Code — manual](#pt-install-claude-code)
  - [Codex — manual](#pt-install-codex)
  - [Instalação assistida por agente](#pt-install-agent)
  - [Atualização](#pt-atualizacao)
- [Uso](#pt-uso)
- [Estrutura do repositório](#pt-estrutura)
- [Tradeoffs](#pt-tradeoffs)
- [Contribuição](#pt-contribuicao)
- [Licença](#pt-licenca)

---

<a id="english"></a>

## English

<a id="en-overview"></a>

### Overview

`dev-flow-skills` is a small set of five composable skills that turn an AI coding agent into a gated development pipeline. Instead of asking one agent to "implement the feature" in a single pass, the skills split the work into explicit phases and enforce hard rules at every boundary:

- Understand the problem and write verifiable acceptance criteria before touching code.
- Split the plan into small, dependency-ordered vertical task briefs.
- Implement each task with strict TDD.
- Delegate implementation and review to fresh-context subagents.
- Require explicit user authorization before every task and stop after every task commit for human review.
- Prove every claim with fresh commands and full output before saying something passes.
- Finish with an independent whole-branch review, full test suite, requirements checklist, and cleanup.

The skills are plain `SKILL.md` files with no scripts, runtime dependencies, or bundled secrets.

<a id="en-design-goals"></a>

### Design goals

| Goal | How the skills achieve it |
| --- | --- |
| Avoid building the wrong thing | `dev-plan` runs a requirements interview, confirms stack/data decisions instead of guessing, and requires explicit goals, non-goals, acceptance criteria, and user approval for non-trivial specs. |
| Keep changes small and reviewable | `dev-plan` slices work into vertical task briefs; `dev-task` runs one task at a time. |
| Prevent skipped tests | `dev-task` enforces RED before GREEN and rejects "I'll test later" rationalizations. |
| Avoid self-review bias | Implementer, spec reviewer, and quality reviewer are separate fresh-context subagents. |
| Keep the human in control | Every task starts only after explicit authorization; work stops after each task commit for review. |
| Prevent false "done" claims | The main agent must run fresh verification commands and read their output before committing or reporting completion. |
| Protect long-running work | Progress and decisions are recorded in files so they survive context compaction. |

<a id="en-workflow"></a>

### Workflow at a glance

```text
@dev-flow
  |
  v
dev-plan
  - interview user: product, users, flows, stack, data, security, delivery
  - confirm decisions (never invent stack/DB/etc.)
  - clarify problem, goals, non-goals, acceptance criteria
  - design approach, files/interfaces, test seams, risks
  - split into vertical task briefs
  - create branch or worktree
  - present plan + Task 1 brief; wait for authorization
  |
  v
[user authorizes Task 1]
  |
  v
dev-task (for the authorized task)
  - fresh implementer subagent: RED -> GREEN -> refactor
  - fresh spec reviewer: PASS/FAIL
  - fresh quality reviewer (after spec PASS): findings
  - fix loop with fresh fix subagent + re-review
  - main agent runs fresh verification
  - main agent commits
  - stop and present review package
  |
  +--> [unexpected failure?] -> dev-debug -> back to dev-task
  |
  v
[user reviews and authorizes next task, or finishing]
  |
  v
repeat dev-task for Task 2..N
  |
  v
dev-finish
  - fresh whole-branch reviewer
  - fix findings through dev-task loop
  - main agent full suite + requirements checklist
  - merge / PR / keep branch
  - clean up worktree or temporary branch
```

<a id="en-skills"></a>

### The five skills

| Skill | Phase | Trigger | Primary output |
| --- | --- | --- | --- |
| `dev-flow` | Orchestrator | Start of a feature, bugfix, or multi-step change | Required phase chain, hard gates, and red flags |
| `dev-plan` | Plan | First phase; interview before design | Confirmed stack/scope decisions, acceptance criteria, task briefs, branch/worktree |
| `dev-task` | Execute | Once per authorized task | Reviewed, verified, committed task + review package |
| `dev-debug` | Recover | Unexpected failure or active bugfix | Root cause, regression test, reviewed fix |
| `dev-finish` | Close | After all tasks are complete and user authorizes finish | Whole-branch review, green suite, checklist, integration, cleanup |

<a id="en-skill-reference"></a>

### Skill reference

<a id="en-skill-dev-flow"></a>

#### `dev-flow` — orchestrator

`dev-flow` is the entry point and conductor. It does not implement code itself. It defines the required order of phases and the non-negotiable rules that apply throughout the workflow.

**What it does:**

- Declares the mandatory chain: `dev-plan` → `dev-task` (per task, with authorization) → `dev-debug` when needed → `dev-finish`.
- Requires the agent to load the relevant phase skill before acting in that phase.
- Makes fresh subagents mandatory for implementation and review; if the subagent tool is unavailable, the agent must stop and ask the user before falling back to inline work.
- Enforces human authorization before starting each task, starting the next task, or beginning `dev-finish`.
- Requires fresh command output before any "done", "passing", or "fixed" claim.
- Keeps planning and progress in files for multi-task work.
- Stops and asks before irreversible, security-sensitive, or shared-branch actions.

**Typical use:** start a full feature or bugfix with `@dev-flow` so the agent loads the complete conductor and cannot silently skip a phase.

<a id="en-skill-dev-plan"></a>

#### `dev-plan` — guided interview, spec, task split, and isolation

`dev-plan` is always phase 1. Its job is to understand the product and technology choices with the user, then make the work small, explicit, and provable before any production code exists.

**What it does:**

0. **Requirements interview** — never invents stack, framework, database, architecture, integrations, or scope. For an existing codebase it inspects manifests/configs first, summarizes what it found, and asks only unresolved decisions. For a greenfield idea or unclear request it runs short rounds of 3–5 questions covering product/users/flows/non-goals, platform and stack, data/storage, auth/security/integrations, delivery constraints, and acceptance criteria. It offers concrete options and recommendations, waits for answers, and records any explicit user delegation ("decide for me") as an approved decision. Trivial changes get a lightweight interview.
1. **Understand** — turns the answers into the problem, goals, non-goals, and checkable acceptance criteria.
2. **Design the approach** — identifies exact files, interfaces, test seams, key decisions, and risks; every decision must trace to existing code, an interview answer, or explicit user delegation.
3. **Write the short spec** — for non-trivial work, writes a concise spec/design covering confirmed stack/data/security/delivery decisions, acceptance criteria, non-goals, and risks, and gets user approval before coding.
4. **Split into tasks** — creates small vertical slices ordered by dependency. Each task is a self-contained brief for a fresh implementer subagent and includes files/interfaces, tests, acceptance criteria, and commit scope. Horizontal layer splits are reserved for mechanical wide refactors.
5. **Isolate** — creates a branch or worktree before the first implementation; never works directly on main.
6. **Record** — keeps interview answers, the decision log, plan, progress, and rulings in a file for multi-task work.
7. **Pause at the human gate** — presents the approved plan and Task 1 brief and waits for explicit authorization. It does not load `dev-task` or start coding until authorized.

**Decision log template** — kept at the top of the multi-task plan file and updated whenever a decision is made or a ruling changes the plan:

```markdown
## Decisions
- Confirmed:
  - <topic>: <choice> — source: <user answer | existing code | user-approved delegation>
- Delegated:
  - <topic>: delegated by user; choice: <choice> — approved: <when/how>
- Open:
  - <question> — owner: <user>; blocks: <decision/task>
```

Open items only move to Confirmed after a user answer or explicit approval of a proposed default; superseded rulings keep their replacement instead of being deleted silently.

**Exit gate:** interview complete with material product/stack/data/security/delivery decisions confirmed or explicitly delegated, decision log free of silently assumed entries, acceptance criteria explicit, every task has files/interfaces/tests/checkable result, spec approved for non-trivial work, branch or worktree exists, no production code written, and Task 1 authorization requested.

<a id="en-skill-dev-task"></a>

#### `dev-task` — authorized task execution loop

`dev-task` executes exactly one planned task after the user authorizes it. The main agent orchestrates; it does not implement task code itself.

**Authorization gate (before every task):** presents the task number and goal, files/interfaces to touch, tests to add or change, acceptance criteria, and commit scope. It waits for explicit approval such as "authorize Task N" or "go". If scope changes or authorization is withheld, it updates the plan and stops.

**Delegation loop (per authorized task):**

1. **Implementer subagent (fresh context)** receives the task brief and must follow TDD: write one failing test, run it and observe the expected failure, write the minimum code to pass, run task tests and the full suite, and refactor only while green. It touches only the task scope, does not commit, and reports files changed, commands run, output, RED/GREEN evidence, and concerns.
2. **Spec reviewer subagent (fresh context)** receives the task brief, acceptance criteria, and diff range. It reads the actual diff and tests — not the implementer's justification — and returns PASS or FAIL with missing, extra, or incorrect items.
3. **Quality reviewer subagent (fresh context)** runs only after spec PASS. It reviews correctness, test quality, edge cases, maintainability, and security, returning findings as Critical / Important / Minor with `file:line`.
4. **Fix loop** — any spec FAIL or Critical/Important finding blocks completion. A fresh fix subagent receives the exact findings and task brief, reproduces the issue with a test, fixes it, and runs task tests plus the full suite. The relevant reviewer re-reviews the fix diff. Declined findings are recorded with reasons for the user. Repeat until both reviewers pass.
5. **Main-agent verification** — the main agent itself runs fresh tests, lint, and build commands, reads the full output, and checks the acceptance criteria and task diff. Subagent reports never count as verification.
6. **Commit** — only after independent review passes and main-agent verification passes.
7. **Stop and report** — presents a review package with commit hash, diff command/stat, changed files, fresh test/lint/build results, spec/quality verdicts, fixed/declined findings, risks, and open questions. It waits for authorization before starting the next task or moving to `dev-finish`.

**Bug path:** on an unexpected failure, it loads `dev-debug` before any fix attempt. Debugging must stay within the authorized task's scope; if the root cause requires changes outside it, the agent stops for authorization.

**Exit gate:** every authorized task has an implementer report, spec PASS, quality PASS, closed findings, main-agent fresh verification, a commit, and a presented review package. It never auto-starts the next task.

<a id="en-skill-dev-debug"></a>

#### `dev-debug` — root-cause debugging and regression proof

`dev-debug` handles unexpected failures and bugfixes without guessing. The main agent orchestrates and a fresh fix subagent investigates.

**What it does:**

1. Dispatches a fresh fix subagent with the failure, relevant logs/output, and affected code context — without suggesting a fix or sharing a previous implementer's defense.
2. Builds a tight failing loop that reliably reproduces the bug.
3. Forms 3–5 falsifiable hypotheses and tests one variable at a time.
4. Confirms the root cause before editing anything.
5. Adds a regression test that fails because of the bug and observes that failure.
6. Makes the minimum fix to pass, then runs the focused test and full suite.
7. Returns to `dev-task` so fresh spec/quality reviewers inspect the fix diff and the main agent verifies and commits it.
8. Applies a three-strike rule: after three failed fixes, stop and question the design or assumptions instead of making random changes.

**Exit gate:** root cause recorded, regression test failed before and passes after, full suite green with fresh output, fix independently reviewed, and main agent has committed it.

<a id="en-skill-dev-finish"></a>

#### `dev-finish` — whole-branch review, verification, integration, and cleanup

`dev-finish` runs only after all tasks are complete and the user explicitly authorizes finishing.

**What it does:**

1. **Whole-branch review** — dispatches a fresh reviewer with the spec, plan, acceptance criteria, and full branch diff (never the implementers' reports). The reviewer checks integration between tasks, missing or extra requirements, leftover debug code, test quality, and regressions, returning PASS or FAIL with Critical / Important / Minor findings and `file:line`.
2. **Fix findings** — any FAIL or Critical/Important finding goes back through the `dev-task` fix loop: fresh fix subagent → fresh re-review → main-agent verification → commit.
3. **Full suite** — the main agent runs the complete test suite plus configured lint and build fresh and reads the full output.
4. **Requirements checklist** — verifies every acceptance criterion item-by-item with concrete evidence.
5. **Integrate** — merges, opens a PR, or keeps the branch as appropriate. Asks before irreversible, shared-branch, or destructive actions.
6. **Clean up** — removes the worktree or temporary branch only when safe and records final status and decisions.

**Exit gate:** whole branch PASS from a fresh reviewer, findings fixed/re-reviewed or explicitly declined with reasons, fresh green full suite, every requirement verified with evidence, integration carried out, and cleanup done or documented. Only then may the agent say the work is done.

<a id="en-rules"></a>

### Non-negotiable rules across the workflow

- No production code before a test that failed for the expected reason.
- No "done", "passing", or "fixed" claim without a fresh command run and its output read.
- No task finished while review findings are open.
- No main-agent inline implementation unless subagents are unavailable and the user explicitly approves a fallback.
- No reviewer in the same context as the implementer; the implementer's own report is not review evidence.
- No task starts, next task starts, or finishing begins without explicit user authorization.
- No skipping a phase because work seems small or the user is in a hurry; scale the content inside a phase, not the chain.
- If the user asks to skip tests, review, or verification, the agent refuses and continues; manual checks do not replace evidence.
- If the plan or spec contradicts reality, the agent decides, records the ruling, and continues — unless the action is irreversible, security-sensitive, or shared-branch, in which case it stops and asks.
- Multi-task progress and rulings are persisted in a file so they survive context compaction.
- If the subagent tool is unavailable, the agent stops and asks the user before doing inline work.

<a id="en-requirements"></a>

### Requirements

- OpenCode V2, Claude Code, or Codex CLI/IDE with `SKILL.md` discovery.
- A runtime with fresh-context subagent delegation; otherwise the skills intentionally stop and ask rather than silently degrading.
- Git repository workflows with branches or worktrees and a test suite.

<a id="en-installation"></a>

### Installation

The skills are plain `SKILL.md` files, and the same clone can serve OpenCode, Claude Code, and Codex on the same machine. All examples below assume the repository is cloned at `~/dev-flow-skills`.

Clone the repository:

```sh
git clone https://github.com/Gui-dev/dev-flow-skills.git ~/dev-flow-skills
```

<a id="en-install-opencode"></a>

#### OpenCode

Add the `skills` directory to `~/.config/opencode/opencode.json` (or `opencode.jsonc`), merging with any existing settings:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/dev-flow-skills/skills"]
}
```

Reload OpenCode or run `/reload`, then check `/skills`. The five skills should appear:

```text
dev-debug
dev-finish
dev-flow
dev-plan
dev-task
```

<a id="en-install-claude-code"></a>

#### Claude Code — manual installation

Claude Code loads personal skills from `~/.claude/skills/<skill-name>/SKILL.md` and supports symlinked skill folders. Create one symlink per skill:

```sh
mkdir -p ~/.claude/skills
for skill in dev-flow dev-plan dev-task dev-debug dev-finish; do
  ln -sfn ~/dev-flow-skills/skills/$skill ~/.claude/skills/$skill
done
```

- **Project-scoped alternative:** put the same skill folders under `.claude/skills/` in the project root and commit them if the team should share them.
- **Copy fallback:** if symlinks are not available on the system, copy the folders instead. Re-copy after updates.
  ```sh
  cp -r ~/dev-flow-skills/skills/dev-* ~/.claude/skills/
  ```
- **Verify:** run `/skills` to see the five skills. Invoke `/dev-flow`, `/dev-plan`, `/dev-task`, `/dev-debug`, or `/dev-finish`; Claude Code can also trigger them implicitly from their descriptions.

<a id="en-install-codex"></a>

#### Codex — manual installation

Codex loads user skills from `~/.agents/skills/<skill-name>/SKILL.md` and supports symlinked skill folders. Create one symlink per skill:

```sh
mkdir -p ~/.agents/skills
for skill in dev-flow dev-plan dev-task dev-debug dev-finish; do
  ln -sfn ~/dev-flow-skills/skills/$skill ~/.agents/skills/$skill
done
```

- **Project-scoped alternative:** place the skill folders under `.agents/skills/` in the repository or a parent directory up to the repository root.
- **Copy fallback:** if symlinks are not available on the system, copy the folders instead. Re-copy after updates.
  ```sh
  cp -r ~/dev-flow-skills/skills/dev-* ~/.agents/skills/
  ```
- **Verify:** run `/skills` or invoke `$dev-flow`, `$dev-plan`, `$dev-task`, `$dev-debug`, or `$dev-finish`. Recent Codex CLI versions omit skill descriptions from the model's initial skill list by default, so explicit `$dev-flow` invocation is the most reliable option.
- **Optional implicit triggering:** to include descriptions in the initial list, add the following to `~/.codex/config.toml` and restart Codex:
  ```toml
  [features]
  omit_skill_descriptions = false
  ```

<a id="en-install-agent"></a>

#### Agent-assisted installation (Claude Code and Codex)

Instead of running the commands manually, paste the prompt below into Claude Code or Codex. The agent installs the skills for its own runtime, safely handles existing entries, verifies the result, and reports what it did.

```text
Install the Agent Skills from https://github.com/Gui-dev/dev-flow-skills into my current agent environment.

Target directory:
- If you are Claude Code, use ~/.claude/skills/
- If you are Codex, use ~/.agents/skills/
- If you cannot determine which runtime you are, ask me before changing any files.

Follow these steps:
1. Ensure the repository exists at ~/dev-flow-skills.
   - If missing, clone https://github.com/Gui-dev/dev-flow-skills.git into ~/dev-flow-skills.
   - If it already exists and is a clean git checkout of that repo, run git pull --ff-only.
   - If the working tree is dirty or the pull fails, stop and report instead of overwriting anything.
2. Create the target skills directory if it does not exist.
3. For each skill directory: dev-flow, dev-plan, dev-task, dev-debug, dev-finish:
   - Create a symlink in the target directory pointing to ~/dev-flow-skills/skills/<skill-name>.
   - If the target entry already exists:
     * Keep it if it is already the correct symlink.
     * Replace it if it is a different symlink.
     * If it is a real directory or file, back it up as <skill-name>.bak.<timestamp> instead of deleting it.
   - If symlinks are not supported on this system, copy the skill directory instead and tell me updates will require re-copying after git pull.
4. Do not edit any SKILL.md files and do not touch unrelated skills.
5. Verify that all five <target>/<skill-name>/SKILL.md files exist and are readable.
6. Report:
   - repository commit hash
   - target directory
   - whether you used symlinks or copies
   - how to invoke the skills in this runtime:
     Claude Code: /skills and /dev-flow
     Codex: /skills and $dev-flow
```

The agent should not modify the skill files themselves. Updates continue to arrive through `git pull` in `~/dev-flow-skills`.

<a id="en-updating"></a>

#### Updating

```sh
cd ~/dev-flow-skills
git pull
```

OpenCode reloads local skill files on change; use `/reload` if the list does not refresh immediately. Claude Code and Codex follow symlink targets and detect local skill changes automatically; restart or reload if a change does not appear right away.

<a id="en-usage"></a>

### Usage

Invocation syntax varies by runtime:

| Runtime | Skill menu | Start full workflow | Phase examples |
| --- | --- | --- | --- |
| OpenCode | `/skills` | `@dev-flow` | `@dev-plan`, `@dev-task`, `@dev-debug`, `@dev-finish` |
| Claude Code | `/skills` | `/dev-flow` | `/dev-plan`, `/dev-task`, `/dev-debug`, `/dev-finish` |
| Codex | `/skills` or `$` picker | `$dev-flow` | `$dev-plan`, `$dev-task`, `$dev-debug`, `$dev-finish` |

Start a full workflow with the orchestrator:

```text
@dev-flow          # OpenCode
/dev-flow          # Claude Code
$dev-flow          # Codex
```

Or invoke a specific phase explicitly:

```text
@dev-plan    # interview, spec, task split, branch/worktree
@dev-task    # execute one authorized task
@dev-debug   # investigate and fix an unexpected failure
@dev-finish  # review, verify, integrate, and clean up
```

On Claude Code and Codex, replace the `@` prefix with `/` or `$` respectively.

Expected human interaction points:

1. Approve the spec/plan for non-trivial work.
2. Authorize Task 1 explicitly after reviewing its brief.
3. After each task commit, review the reported commit, diff, tests, and reviewer verdicts before authorizing the next task.
4. After the final task, authorize `dev-finish`.
5. Confirm merge/PR/keep choices and any cleanup actions.

<a id="en-layout"></a>

### Repository layout

```text
dev-flow-skills/
├── LICENSE
├── README.md
└── skills/
    ├── dev-debug/SKILL.md
    ├── dev-finish/SKILL.md
    ├── dev-flow/SKILL.md
    ├── dev-plan/SKILL.md
    └── dev-task/SKILL.md
```

<a id="en-tradeoffs"></a>

### Tradeoffs

This workflow is deliberately stricter and slower than a single-pass implementation:

- More subagent calls per task (implementer, spec reviewer, quality reviewer, fix agents) and a dedicated whole-branch reviewer.
- Explicit pauses for human authorization and review after every task.
- More up-front planning before any code is written.

The payoff is independent review, cleaner main-agent context, fewer unverified "done" claims, smaller commits, and a clear human decision point at every task boundary.

<a id="en-contributing"></a>

### Contributing

Issues and pull requests are welcome. Keep changes focused, preserve the hard gates and authorization checkpoints in the skill instructions, and use Conventional Commits for commits.

<a id="en-license"></a>

### License

This repository is released into the public domain under the [Unlicense](LICENSE). You may use, copy, modify, distribute, and sell it for any purpose, commercial or non-commercial, without attribution or restrictions.

See [`LICENSE`](LICENSE) for the full text.

---

<a id="portugues"></a>

## Português

<a id="pt-visao-geral"></a>

### Visão geral

`dev-flow-skills` é um conjunto de cinco skills componíveis que transformam um agente de código de IA em um pipeline de desenvolvimento com gates. Em vez de pedir para um único agente "implementar a feature" de uma vez, as skills dividem o trabalho em fases explícitas e impõem regras duras em cada fronteira:

- Entender o problema e escrever critérios de aceite verificáveis antes de tocar no código.
- Dividir o plano em tasks verticais pequenas, ordenadas por dependência.
- Implementar cada task com TDD estrito.
- Delegar implementação e revisão para subagentes em contexto fresco.
- Exigir autorização explícita do usuário antes de cada task e parar após o commit de cada task para revisão humana.
- Provar cada afirmação com comandos frescos e leitura da saída completa antes de dizer que algo passou.
- Finalizar com uma revisão independente do branch inteiro, suíte completa, checklist de requisitos e limpeza.

As skills são arquivos `SKILL.md` puros, sem scripts, dependências de runtime ou segredos embutidos.

<a id="pt-objetivos"></a>

### Objetivos de design

| Objetivo | Como as skills fazem isso |
| --- | --- |
| Evitar construir a coisa errada | O `dev-plan` faz uma entrevista de requisitos, confirma decisões de stack/dados em vez de adivinhar e exige objetivos, não-objetivos, critérios de aceite e aprovação do usuário para specs não triviais. |
| Manter mudanças pequenas e revisáveis | O `dev-plan` transforma o trabalho em briefs verticais; o `dev-task` executa uma task por vez. |
| Impedir pulo de testes | O `dev-task` exige RED antes de GREEN e rejeita racionalizações como "testo depois". |
| Evitar viés de auto-revisão | Implementador, revisor de spec e revisor de qualidade são subagentes separados em contexto fresco. |
| Manter o humano no controle | Cada task só começa após autorização explícita; o trabalho para após o commit de cada task para revisão. |
| Impedir falsas declarações de "pronto" | O agente principal precisa rodar comandos de verificação frescos e ler a saída antes de commitar ou reportar conclusão. |
| Proteger trabalho longo | Progresso e decisões são gravados em arquivos para sobreviver à compactação de contexto. |

<a id="pt-fluxo"></a>

### Fluxo em uma visão geral

```text
@dev-flow
  |
  v
dev-plan
  - entrevista o usuário: produto, usuários, fluxos, stack, dados, segurança, entrega
  - confirma decisões (nunca inventa stack/DB/etc.)
  - esclarece problema, objetivos, não-objetivos e critérios de aceite
  - desenha abordagem, arquivos/interfaces, pontos de teste e riscos
  - divide em briefs de tasks verticais
  - cria branch ou worktree
  - apresenta o plano + brief da Task 1; espera autorização
  |
  v
[usuário autoriza a Task 1]
  |
  v
dev-task (para a task autorizada)
  - implementer subagent fresco: RED -> GREEN -> refactor
  - spec reviewer fresco: PASS/FAIL
  - quality reviewer fresco (após PASS de spec): achados
  - fix loop com fix subagent fresco + re-review
  - agente principal roda verificação fresca
  - agente principal commita
  - para e apresenta o pacote de revisão
  |
  +--> [falha inesperada?] -> dev-debug -> volta ao dev-task
  |
  v
[usuário revisa e autoriza a próxima task, ou o finish]
  |
  v
repete dev-task para Task 2..N
  |
  v
dev-finish
  - whole-branch reviewer fresco
  - corrige achados pelo loop do dev-task
  - agente principal roda suíte completa + checklist de requisitos
  - merge / PR / manter branch
  - limpa worktree ou branch temporária
```

<a id="pt-skills"></a>

### As cinco skills

| Skill | Fase | Gatilho | Saída principal |
| --- | --- | --- | --- |
| `dev-flow` | Orquestrador | Início de feature, bugfix ou mudança multi-etapa | Cadeia obrigatória de fases, gates duros e red flags |
| `dev-plan` | Planejamento | Primeira fase; entrevista antes do design | Decisões confirmadas de stack/escopo, critérios de aceite, briefs de tasks, branch/worktree |
| `dev-task` | Execução | Uma vez por task autorizada | Task revisada, verificada e commitada + pacote de revisão |
| `dev-debug` | Recuperação | Falha inesperada ou correção de bug | Causa raiz, teste de regressão e correção revisada |
| `dev-finish` | Encerramento | Após todas as tasks e com autorização para finalizar | Revisão do branch inteiro, suíte verde, checklist, integração e limpeza |

<a id="pt-referencia-skills"></a>

### Referência das skills

<a id="pt-skill-dev-flow"></a>

#### `dev-flow` — orquestrador

`dev-flow` é o ponto de entrada e o maestro. Ele não implementa código sozinho. Define a ordem obrigatória das fases e as regras invioláveis que valem durante todo o fluxo.

**O que faz:**

- Declara a cadeia obrigatória: `dev-plan` → `dev-task` (por task, com autorização) → `dev-debug` quando necessário → `dev-finish`.
- Exige que o agente carregue a skill da fase antes de agir naquela fase.
- Torna subagentes frescos obrigatórios para implementação e revisão; se a ferramenta de subagente não estiver disponível, o agente deve parar e perguntar ao usuário antes de cair para trabalho inline.
- Impõe autorização humana antes de iniciar cada task, iniciar a próxima task ou começar o `dev-finish`.
- Exige saída fresca de comando antes de qualquer afirmação de "pronto", "passando" ou "corrigido".
- Mantém plano e progresso em arquivos para trabalhos com várias tasks.
- Para e pergunta antes de ações irreversíveis, sensíveis a segurança ou em branches compartilhadas.

**Uso típico:** começar uma feature ou bugfix completo com `@dev-flow`, para carregar o maestro completo e não deixar o agente pular uma fase silenciosamente.

<a id="pt-skill-dev-plan"></a>

#### `dev-plan` — entrevista guiada, spec, divisão em tasks e isolamento

`dev-plan` é sempre a fase 1. O trabalho dele é entender com o usuário as escolhas de produto e tecnologia, para então deixar o trabalho pequeno, explícito e comprovável antes de existir qualquer código de produção.

**O que faz:**

0. **Entrevista de requisitos** — nunca inventa stack, framework, banco de dados, arquitetura, integrações ou escopo. Para um código existente, inspeciona manifestos/configurações primeiro, resume o que encontrou e pergunta só as decisões em aberto. Para uma ideia greenfield ou pedido vago, faz rodadas curtas de 3–5 perguntas cobrindo produto/usuários/fluxos/não-objetivos, plataforma e stack, dados/armazenamento, auth/segurança/integrações, restrições de entrega e critérios de aceite. Oferece opções concretas e recomendações, espera as respostas e registra qualquer delegação explícita do usuário ("decide pra mim") como decisão aprovada. Mudanças triviais recebem uma entrevista leve.
1. **Entender** — transforma as respostas em problema, objetivos, não-objetivos e critérios de aceite verificáveis.
2. **Desenhar a abordagem** — identifica arquivos exatos, interfaces, pontos de teste, decisões principais e riscos; toda decisão precisa vir do código existente, de uma resposta da entrevista ou de delegação explícita do usuário.
3. **Escrever a spec curta** — para trabalhos não triviais, escreve uma spec/design concisa cobrindo decisões confirmadas de stack/dados/segurança/entrega, critérios de aceite, não-objetivos e riscos, e obtém aprovação do usuário antes de codar.
4. **Dividir em tasks** — cria fatias verticais pequenas ordenadas por dependência. Cada task é um brief autocontido para um implementer subagent fresco e inclui arquivos/interfaces, testes, critérios de aceite e escopo do commit. Divisões horizontais por camada ficam reservadas para refactors mecânicos amplos.
5. **Isolar** — cria branch ou worktree antes da primeira implementação; nunca trabalha direto na main.
6. **Registrar** — mantém respostas da entrevista, o decision log, plano, progresso e decisões em um arquivo para trabalhos multi-task.
7. **Parar no gate humano** — apresenta o plano aprovado e o brief da Task 1 e espera autorização explícita. Não carrega o `dev-task` nem começa a codar até ser autorizado.

**Template do decision log** — fica no topo do arquivo de plano multi-task e é atualizado sempre que uma decisão é tomada ou um ruling muda o plano:

```markdown
## Decisions
- Confirmed:
  - <topic>: <choice> — source: <user answer | existing code | user-approved delegation>
- Delegated:
  - <topic>: delegated by user; choice: <choice> — approved: <when/how>
- Open:
  - <question> — owner: <user>; blocks: <decision/task>
```

Itens em Open só passam para Confirmed depois de uma resposta do usuário ou de aprovação explícita de um default proposto; rulings substituídos mantêm o substituto em vez de serem apagados em silêncio.

**Exit gate:** entrevista completa com decisões materiais de produto/stack/dados/segurança/entrega confirmadas ou explicitamente delegadas, decision log sem entradas assumidas em silêncio, critérios de aceite explícitos, toda task com arquivos/interfaces/testes/resultado verificável, spec aprovada para trabalhos não triviais, branch ou worktree existente, nenhum código de produção escrito e autorização da Task 1 solicitada.

<a id="pt-skill-dev-task"></a>

#### `dev-task` — loop de execução de task autorizada

`dev-task` executa exatamente uma task planejada depois que o usuário a autoriza. O agente principal orquestra; ele não implementa o código da task sozinho.

**Gate de autorização (antes de cada task):** apresenta número e objetivo da task, arquivos/interfaces que serão tocados, testes que serão adicionados ou alterados, critérios de aceite e escopo do commit. Espera aprovação explícita como "autorizo a Task N" ou "pode ir". Se o escopo mudar ou a autorização não vier, atualiza o plano e para.

**Loop de delegação (por task autorizada):**

1. **Implementer subagent (contexto fresco)** recebe o brief da task e precisa seguir TDD: escrever um teste que falha, rodar e observar a falha esperada, escrever o mínimo para passar, rodar os testes da task e a suíte completa, e refatorar só enquanto estiver verde. Toca apenas o escopo da task, não commita e reporta arquivos alterados, comandos executados, saída, evidência RED/GREEN e preocupações.
2. **Spec reviewer subagent (contexto fresco)** recebe o brief da task, critérios de aceite e intervalo do diff. Lê o diff e os testes de verdade — não a justificativa do implementador — e retorna PASS ou FAIL com itens faltantes, extras ou incorretos.
3. **Quality reviewer subagent (contexto fresco)** roda só depois de PASS na spec. Revisa correção, qualidade dos testes, casos de borda, manutenibilidade e segurança, retornando achados como Critical / Important / Minor com `file:line`.
4. **Fix loop** — qualquer FAIL de spec ou achado Critical/Important bloqueia a conclusão. Um fix subagent fresco recebe os achados exatos e o brief da task, reproduz o problema com um teste, corrige e roda os testes da task mais a suíte completa. O revisor relevante re-revisa o diff da correção. Achados recusados são registrados com a justificativa para o usuário. Repete até os dois revisores aprovarem.
5. **Verificação do agente principal** — o próprio agente principal roda comandos frescos de teste, lint e build, lê a saída completa e confere os critérios de aceite e o diff da task. Relatórios de subagente nunca contam como verificação.
6. **Commit** — só depois de a revisão independente passar e a verificação do agente principal passar.
7. **Parar e reportar** — apresenta um pacote de revisão com hash do commit, comando/estatística do diff, arquivos alterados, resultados frescos de teste/lint/build, vereditos de spec/qualidade, achados corrigidos/recusados, riscos e perguntas abertas. Espera autorização antes de iniciar a próxima task ou passar para o `dev-finish`.

**Caminho de bug:** em falha inesperada, carrega o `dev-debug` antes de qualquer tentativa de correção. O debug precisa ficar dentro do escopo da task autorizada; se a causa raiz exigir mudanças fora dele, o agente para e pede autorização.

**Exit gate:** toda task autorizada tem relatório do implementador, PASS de spec, PASS de qualidade, achados encerrados, verificação fresca do agente principal, commit e pacote de revisão apresentado. Nunca começa a próxima task automaticamente.

<a id="pt-skill-dev-debug"></a>

#### `dev-debug` — debug por causa raiz e prova de regressão

`dev-debug` trata falhas inesperadas e correções de bug sem chutar. O agente principal orquestra e um fix subagent fresco investiga.

**O que faz:**

1. Despacha um fix subagent fresco com a falha, logs/saída relevantes e contexto do código afetado — sem sugerir a correção nem compartilhar a defesa de um implementador anterior.
2. Monta um loop de falha enxuto que reproduz o bug de forma confiável.
3. Formula 3–5 hipóteses falsificáveis e testa uma variável por vez.
4. Confirma a causa raiz antes de editar qualquer coisa.
5. Adiciona um teste de regressão que falha por causa do bug e observa essa falha.
6. Faz a correção mínima para passar e então roda o teste focado e a suíte completa.
7. Volta ao `dev-task` para que spec/quality reviewers frescos inspecionem o diff da correção e o agente principal verifique e commite.
8. Aplica a regra das três tentativas: após três correções falhas, para e questiona o design ou as premissas em vez de fazer mudanças aleatórias.

**Exit gate:** causa raiz registrada, teste de regressão falhou antes e passa depois, suíte completa verde com saída fresca, correção revisada de forma independente e commitada pelo agente principal.

<a id="pt-skill-dev-finish"></a>

#### `dev-finish` — revisão do branch inteiro, verificação, integração e limpeza

`dev-finish` roda só depois que todas as tasks estão completas e o usuário autoriza explicitamente finalizar.

**O que faz:**

1. **Revisão do branch inteiro** — despacha um revisor fresco com a spec, o plano, os critérios de aceite e o diff completo do branch (nunca os relatórios dos implementadores). O revisor checa integração entre tasks, requisitos faltantes ou extras, código de debug esquecido, qualidade dos testes e regressões, retornando PASS ou FAIL com achados Critical / Important / Minor e `file:line`.
2. **Corrigir achados** — qualquer FAIL ou achado Critical/Important volta pelo loop de correção do `dev-task`: fix subagent fresco → re-review fresco → verificação do agente principal → commit.
3. **Suíte completa** — o agente principal roda a suíte completa de testes mais lint e build configurados, de forma fresca, e lê a saída completa.
4. **Checklist de requisitos** — verifica cada critério de aceite item por item com evidência concreta.
5. **Integrar** — faz merge, abre PR ou mantém a branch conforme apropriado. Pergunta antes de ações irreversíveis, em branch compartilhada ou destrutivas.
6. **Limpar** — remove worktree ou branch temporária só quando for seguro e registra o status e as decisões finais.

**Exit gate:** branch inteiro com PASS de revisor fresco, achados corrigidos/re-revisados ou explicitamente recusados com justificativa, suíte completa verde e fresca, todo requisito verificado com evidência, integração realizada e limpeza feita ou documentada. Só então o agente pode dizer que o trabalho terminou.

<a id="pt-regras"></a>

### Regras invioláveis em todo o fluxo

- Nenhum código de produção antes de um teste que falhou pelo motivo esperado.
- Nenhuma afirmação de "pronto", "passando" ou "corrigido" sem rodar um comando fresco e ler sua saída.
- Nenhuma task concluída enquanto houver achado de revisão aberto.
- Nenhuma implementação inline pelo agente principal, a menos que subagentes estejam indisponíveis e o usuário aprove explicitamente o fallback.
- Nenhum revisor no mesmo contexto do implementador; o relatório do próprio implementador não é evidência de revisão.
- Nenhuma task começa, nenhuma próxima task começa e o finish não começa sem autorização explícita do usuário.
- Nenhuma fase é pulada porque o trabalho parece pequeno ou o usuário está com pressa; reduza o conteúdo dentro da fase, não a cadeia.
- Se o usuário pedir para pular testes, revisão ou verificação, o agente recusa e continua; checagens manuais não substituem evidência.
- Se o plano ou a spec contradizem a realidade, o agente decide, registra a decisão e continua — exceto se a ação for irreversível, sensível a segurança ou em branch compartilhada, quando para e pergunta.
- Progresso e decisões de trabalhos multi-task são gravados em arquivo para sobreviver à compactação de contexto.
- Se a ferramenta de subagente não estiver disponível, o agente para e pergunta ao usuário antes de fazer trabalho inline.

<a id="pt-requisitos"></a>

### Requisitos

- OpenCode V2, Claude Code ou Codex CLI/IDE com descoberta de `SKILL.md`.
- Runtime com delegação de subagentes em contexto fresco; caso contrário, as skills param e perguntam de propósito em vez de degradar silenciosamente.
- Fluxo com Git usando branches ou worktrees e uma suíte de testes.

<a id="pt-instalacao"></a>

### Instalação

As skills são arquivos `SKILL.md` puros, e o mesmo clone pode servir OpenCode, Claude Code e Codex na mesma máquina. Todos os exemplos abaixo assumem o repositório clonado em `~/dev-flow-skills`.

Clone o repositório:

```sh
git clone https://github.com/Gui-dev/dev-flow-skills.git ~/dev-flow-skills
```

<a id="pt-install-opencode"></a>

#### OpenCode

Adicione o diretório `skills` em `~/.config/opencode/opencode.json` (ou `opencode.jsonc`), mesclando com a configuração existente:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/dev-flow-skills/skills"]
}
```

Recarregue o OpenCode ou rode `/reload`, depois confira `/skills`. As cinco skills devem aparecer:

```text
dev-debug
dev-finish
dev-flow
dev-plan
dev-task
```

<a id="pt-install-claude-code"></a>

#### Claude Code — instalação manual

O Claude Code carrega skills pessoais de `~/.claude/skills/<skill-name>/SKILL.md` e aceita pastas com symlink. Crie um symlink por skill:

```sh
mkdir -p ~/.claude/skills
for skill in dev-flow dev-plan dev-task dev-debug dev-finish; do
  ln -sfn ~/dev-flow-skills/skills/$skill ~/.claude/skills/$skill
done
```

- **Alternativa por projeto:** coloque as mesmas pastas em `.claude/skills/` na raiz do projeto e commite se a equipe deve compartilhar.
- **Fallback com cópia:** se symlinks não estiverem disponíveis no sistema, copie as pastas. É preciso copiar de novo após atualizações.
  ```sh
  cp -r ~/dev-flow-skills/skills/dev-* ~/.claude/skills/
  ```
- **Verificação:** rode `/skills` para ver as cinco skills. Invoque `/dev-flow`, `/dev-plan`, `/dev-task`, `/dev-debug` ou `/dev-finish`; o Claude Code também pode acioná-las implicitamente pelas descrições.

<a id="pt-install-codex"></a>

#### Codex — instalação manual

O Codex carrega skills de usuário de `~/.agents/skills/<skill-name>/SKILL.md` e aceita pastas com symlink. Crie um symlink por skill:

```sh
mkdir -p ~/.agents/skills
for skill in dev-flow dev-plan dev-task dev-debug dev-finish; do
  ln -sfn ~/dev-flow-skills/skills/$skill ~/.agents/skills/$skill
done
```

- **Alternativa por projeto:** coloque as pastas em `.agents/skills/` no repositório ou em um diretório pai até a raiz do repositório.
- **Fallback com cópia:** se symlinks não estiverem disponíveis no sistema, copie as pastas. É preciso copiar de novo após atualizações.
  ```sh
  cp -r ~/dev-flow-skills/skills/dev-* ~/.agents/skills/
  ```
- **Verificação:** rode `/skills` ou invoque `$dev-flow`, `$dev-plan`, `$dev-task`, `$dev-debug` ou `$dev-finish`. Versões recentes do Codex CLI omitem descrições de skills da lista inicial por padrão, então invocar `$dev-flow` explicitamente é o mais confiável.
- **Acionamento implícito opcional:** para incluir descrições na lista inicial, adicione o seguinte em `~/.codex/config.toml` e reinicie o Codex:
  ```toml
  [features]
  omit_skill_descriptions = false
  ```

<a id="pt-install-agent"></a>

#### Instalação assistida por agente (Claude Code e Codex)

Em vez de rodar os comandos manualmente, cole o prompt abaixo no Claude Code ou no Codex. O agente instala as skills para o próprio runtime, trata entradas existentes com segurança, verifica o resultado e reporta o que fez.

```text
Install the Agent Skills from https://github.com/Gui-dev/dev-flow-skills into my current agent environment.

Target directory:
- If you are Claude Code, use ~/.claude/skills/
- If you are Codex, use ~/.agents/skills/
- If you cannot determine which runtime you are, ask me before changing any files.

Follow these steps:
1. Ensure the repository exists at ~/dev-flow-skills.
   - If missing, clone https://github.com/Gui-dev/dev-flow-skills.git into ~/dev-flow-skills.
   - If it already exists and is a clean git checkout of that repo, run git pull --ff-only.
   - If the working tree is dirty or the pull fails, stop and report instead of overwriting anything.
2. Create the target skills directory if it does not exist.
3. For each skill directory: dev-flow, dev-plan, dev-task, dev-debug, dev-finish:
   - Create a symlink in the target directory pointing to ~/dev-flow-skills/skills/<skill-name>.
   - If the target entry already exists:
     * Keep it if it is already the correct symlink.
     * Replace it if it is a different symlink.
     * If it is a real directory or file, back it up as <skill-name>.bak.<timestamp> instead of deleting it.
   - If symlinks are not supported on this system, copy the skill directory instead and tell me updates will require re-copying after git pull.
4. Do not edit any SKILL.md files and do not touch unrelated skills.
5. Verify that all five <target>/<skill-name>/SKILL.md files exist and are readable.
6. Report:
   - repository commit hash
   - target directory
   - whether you used symlinks or copies
   - how to invoke the skills in this runtime:
     Claude Code: /skills and /dev-flow
     Codex: /skills and $dev-flow
```

O agente não deve modificar os arquivos das skills. As atualizações continuam chegando via `git pull` em `~/dev-flow-skills`.

<a id="pt-atualizacao"></a>

#### Atualização

```sh
cd ~/dev-flow-skills
git pull
```

O OpenCode recarrega arquivos locais de skill quando mudam; use `/reload` se a lista não atualizar na hora. Claude Code e Codex seguem o destino dos symlinks e detectam mudanças locais de skill automaticamente; reinicie ou recarregue se uma mudança não aparecer de imediato.

<a id="pt-uso"></a>

### Uso

A sintaxe de invocação varia conforme o runtime:

| Runtime | Menu de skills | Iniciar fluxo completo | Exemplos de fase |
| --- | --- | --- | --- |
| OpenCode | `/skills` | `@dev-flow` | `@dev-plan`, `@dev-task`, `@dev-debug`, `@dev-finish` |
| Claude Code | `/skills` | `/dev-flow` | `/dev-plan`, `/dev-task`, `/dev-debug`, `/dev-finish` |
| Codex | `/skills` ou seletor `$` | `$dev-flow` | `$dev-plan`, `$dev-task`, `$dev-debug`, `$dev-finish` |

Comece um fluxo completo com o orquestrador:

```text
@dev-flow          # OpenCode
/dev-flow          # Claude Code
$dev-flow          # Codex
```

Ou invoque uma fase específica explicitamente:

```text
@dev-plan    # entrevista, spec, divisão em tasks, branch/worktree
@dev-task    # executar uma task autorizada
@dev-debug   # investigar e corrigir uma falha inesperada
@dev-finish  # revisar, verificar, integrar e limpar
```

No Claude Code e no Codex, troque o prefixo `@` por `/` ou `$`, respectivamente.

Pontos esperados de interação humana:

1. Aprovar a spec/plano em trabalhos não triviais.
2. Autorizar explicitamente a Task 1 após revisar o brief.
3. Após cada commit de task, revisar commit, diff, testes e vereditos dos revisores antes de autorizar a próxima task.
4. Após a última task, autorizar o `dev-finish`.
5. Confirmar escolhas de merge/PR/manter branch e qualquer ação de limpeza.

<a id="pt-estrutura"></a>

### Estrutura do repositório

```text
dev-flow-skills/
├── LICENSE
├── README.md
└── skills/
    ├── dev-debug/SKILL.md
    ├── dev-finish/SKILL.md
    ├── dev-flow/SKILL.md
    ├── dev-plan/SKILL.md
    └── dev-task/SKILL.md
```

<a id="pt-tradeoffs"></a>

### Tradeoffs

Este fluxo é deliberadamente mais rígido e lento do que uma implementação em uma única passada:

- Mais chamadas de subagente por task (implementador, revisor de spec, revisor de qualidade, agentes de correção) e um revisor dedicado ao branch inteiro.
- Pausas explícitas para autorização humana e revisão após cada task.
- Mais planejamento inicial antes de qualquer código ser escrito.

O ganho é revisão independente, contexto mais limpo no agente principal, menos declarações de "pronto" sem prova, commits menores e um ponto claro de decisão humana em cada fronteira de task.

<a id="pt-contribuicao"></a>

### Contribuição

Issues e pull requests são bem-vindos. Mantenha as mudanças focadas, preserve os gates duros e os checkpoints de autorização nas instruções das skills e use Conventional Commits nos commits.

<a id="pt-licenca"></a>

### Licença

Este repositório é liberado para o domínio público sob a [Unlicense](LICENSE). Você pode usar, copiar, modificar, distribuir e vender para qualquer finalidade, comercial ou não comercial, sem atribuição nem restrições.

Veja [`LICENSE`](LICENSE) para o texto completo.
