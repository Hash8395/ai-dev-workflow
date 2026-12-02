# AI Dev Workflow — Guide

This is the full documentation for the template. The [README](../README.md) is the landing page; this guide explains how the workflow actually works and how to adapt it.

## Contents

- [What this is](#what-this-is)
- [Requirements](#requirements)
- [Installation](#installation)
- [First run](#first-run)
- [Project files](#project-files)
- [Workflow levels](#workflow-levels)
- [Session rituals](#session-rituals)
- [Spec-Driven Development](#spec-driven-development)
- [Skills reference](#skills-reference)
- [Context economy](#context-economy)
- [Customizing](#customizing)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

## What this is

A **project template**, not a plugin. It gives a new repository a small set of agent instructions, a set of self-contained skills, and an initialization flow. It imposes no language, framework, or folder layout.

It is used **once**, when a project starts. The agent then adapts the repository to the real project. It is not meant to be injected into existing repositories, although the discovery flow can be used to backfill missing context.

What it deliberately does not include:

- a package, binary, or plugin to install;
- harness-specific manifests (Claude Code, Cursor, Codex, …);
- hooks or install scripts;
- subagents, worktrees, or parallel workflows by default;
- marketing scores or telemetry.

## Requirements

- [OpenCode](https://opencode.ai) installed.
- Git (recommended; the template uses `git status` as part of session context).
- A language runtime for the project itself. The template is language-agnostic.

No dependency is required to use the template. OpenCode discovers `skills/` through `opencode.json`.

## Installation

### From GitHub

1. Click **Use this template** on the repository, or clone it:

   ```bash
   git clone https://github.com/Hash8395/ai-dev-workflow my-project
   cd my-project
   ```

2. Remove the template's Git history if you cloned rather than used the template button:

   **macOS / Linux**

   ```bash
   rm -rf .git
   git init
   ```

   **Windows (PowerShell)**

   ```powershell
   Remove-Item -Recurse -Force .git
   git init
   ```

3. Open the directory in OpenCode.

### Verify skill discovery

Ask the agent:

```text
Which skills do you have available?
```

You should see the skills listed in the [reference](#skills-reference), except `project-init`, which is intentionally hidden from the permanent list and loaded explicitly.

## First run

Run the initialization command:

```text
/init
```

or simply ask:

```text
Initialize this project.
```

The `project-init` skill then follows this sequence:

1. **Inspect** the repository: files, Git state, existing README, manifests, CI.
2. **Detect state**: empty repository, partially started, or existing code without context.
3. **Ask the working language first**: `Français` or `English`, a binary choice. It is stored in `PROJECT.md` and drives the agent's replies and every generated deliverable.
4. **Ask 6 to 8 grouped questions** about the problem, users, MVP scope, out-of-scope, constraints, and definition of done. It skips anything the repository or your brief already answers.
5. **Suggest a profile** (web/API, automation, security, CLI) as a hint, not a constraint.
6. **Propose a minimal structure** and wait for approval on structural choices.
7. **Generate** the context files.

It does **not** write application code, create `src/`, or add a build configuration. That is the job of the first development task.

### Language

The template ships with English public documentation and French operating instructions. At init you pick the project language:

| Choice | Replies, `PROJECT.md`, README, spec, plan, docs, commits | Skill bodies and the rest of `AGENTS.md` |
| --- | --- | --- |
| `Français` | French | French |
| `English` | English (template headings translated) | French |

The split is deliberate: skills are instructions the model reads, not deliverables you maintain in the project language. If `PROJECT.md` says nothing, French is the default. Changing the language later is an explicit decision, not a drift.

### What gets generated

| File | Purpose |
| --- | --- |
| `PROJECT.md` | Durable context: working language, problem, users, scope, constraints, definition of done, decisions, assumptions |
| `AGENTS.md` | A short project-context block is added; the rest stays generic (in French, the operating language) |
| `README.md` | Replaced with a project README (name, purpose, getting started, structure) |
| `docs/plan.md` | Only if the project already has planned work |
| `docs/spec.md` | Only when a feature is specified |

Files are created lazily. An empty folder is silent debt.

### If the brief is incomplete

The agent proposes a default, records it as an assumption in `PROJECT.md`, and moves on. An explicit assumption is better than a blocked session.

## Project files

| File | Changes often? | Owns |
| --- | --- | --- |
| `PROJECT.md` | No | Working language, why the project exists, for whom, its constraints and decisions |
| `AGENTS.md` | Rarely | Permanent rules for agents; pointers to skills |
| `docs/spec.md` | Per feature | The what: requirements and acceptance criteria |
| `docs/plan.md` | Yes | The how and in what order: tasks, status, journal |
| `docs/design/` | Rarely | Design documents for structural work |
| `docs/decisions/` | Rarely | ADRs for decisions worth explaining later |

One piece of information lives in one place. If it is already in `PROJECT.md`, do not repeat it in the README or in `AGENTS.md`.

## Workflow levels

The level is announced at the start of the session. If it changes, say so and explain why.

### Level 1 — Touch-up

Trigger: one file, known behavior, no design decision.

Examples: fix a typo, rename a label, adjust a log line, update a dependency patch version.

Approach: inspect the relevant code, change it, run a targeted verification. No spec, no plan, no design document.

### Level 2 — Feature

Trigger: several files, new behavior, or a behavior that needs to be agreed on.

Examples: add an endpoint, a CLI flag, a validation rule, a small integration.

Approach: read the existing code, clarify what "done" means, write a short spec, produce a short plan, implement task by task, verify. The spec can be a single `docs/spec.md` with three to eight acceptance criteria.

### Level 3 — Structural

Trigger: new project, architecture choice, security boundary, heavy dependency, data migration.

Examples: choose a persistence model, introduce authentication, redesign a module boundary, add a third-party service.

Approach: frame the problem, write a spec and a design, get them approved, plan the work, record decisions as ADRs, then execute.

## Session rituals

### Start

The agent reads, in this order:

1. `PROJECT.md`
2. `docs/plan.md`, if it exists
3. `git status` and the files related to the request

Then it states, in two or three lines: the task it understood, the workflow level, and the files it intends to touch. It does not write code before that.

If `PROJECT.md` is missing, the repository is not initialized: the agent loads `project-init`.

### During

- One understandable change at a time.
- No unrequested refactoring, renaming, or cleanup.
- A new dependency requires a justification and explicit approval.
- Never rewrite a file without reading it first.

### End

The agent loads `verification-before-completion` and reports:

```text
Done:
- [change]

Verified:
- `command` → [result]

Not verified / risks:
- [what remains uncertain]

Remaining:
- [if any]
```

It updates `docs/plan.md` and records durable decisions in `PROJECT.md`.

## Spec-Driven Development

The spec is the contract for the **what**. It sits before design (the how) and before the plan (the order).

### When to write a spec

| Level | Artifact |
| --- | --- |
| 1 | None |
| 2 | One short `docs/spec.md`, with a `## Design` section if the how deserves two lines |
| 3 | One spec per feature under `docs/specs/`, plus a separate design |

### Spec contents

- Problem, in user terms.
- Users and real scenarios.
- Functional requirements, numbered `RF-1`, `RF-2`.
- Non-functional requirements, numbered `RNF-1`.
- Acceptance criteria, numbered `AC-1`, each verifiable.
- Out of scope.
- Open questions, with who decides.

### Acceptance criteria

Use a form that can be checked without interpretation:

```text
Given an empty string, when I call slugify, then I get an empty string.
```

Rules:

- One observable behavior per criterion.
- No implementation choice ("use a cache" is design, not acceptance).
- Include the edge cases that matter: empty, zero, one, many, invalid input, dependency failure.
- If no test can express it, describe the manual observation.

### Traceability

- Each plan task lists the criteria it covers: `Covers: AC-1, AC-3`.
- A criterion with no task is an orphan requirement: either a task is missing or it is out of scope.
- `verification-before-completion` checks coverage at the end.

A spec that appears in neither the plan nor the tests is a dead spec.

### Example

```text
docs/spec.md   → RF-1…RF-4, AC-1…AC-6
docs/plan.md   → T1 (AC-1, AC-2), T2 (AC-3), T3 (AC-4…AC-6)
verification   → each AC checked or explicitly waived
```

## Skills reference

Skills are discovered by OpenCode from `skills/` (configured in `opencode.json`). The model sees only their name and description at each step; the body loads on demand.

| Skill | Load it when | Produces |
| --- | --- | --- |
| `using-ai-dev-workflow` | Start of a session, or when unsure which skill applies | Routing, session ritual |
| `project-init` | `PROJECT.md` is missing or the repository is nearly empty | `PROJECT.md`, project README, structure proposal |
| `brainstorming` | A non-trivial feature needs intent and design clarified | Short design, agreed direction |
| `writing-specs` | A behavior must be formalized before planning | `docs/spec.md` with `RF` and `AC` |
| `writing-plans` | A validated need spans several steps | `docs/plan.md` with verifiable tasks |
| `executing-plans` | A plan is ready to run | Completed tasks, updated plan |
| `test-driven-development` | Code has testable behavior | Red, then green, then refactor |
| `systematic-debugging` | Something is unexpected: error, failing test, regression | Root cause and a regression test |
| `verification-before-completion` | Before saying "done" | Evidence report |
| `security-baseline` | Secrets, external input, dependencies, permissions, network | Risk-aware security checks |

### Typical chains

**New feature**

```text
brainstorming → writing-specs → writing-plans → executing-plans
                                             → test-driven-development
                                             → verification-before-completion
```

**Bug**

```text
systematic-debugging → test-driven-development (regression test)
                     → verification-before-completion
```

**New project**

```text
project-init → brainstorming (if the brief is incomplete)
             → writing-specs → writing-plans → executing-plans
```

## Context economy

Token cost is driven by what stays in the context window, not by the number of files in the repository.

### Rules

- Read files in targeted slices: search first, then read the relevant range.
- Do not re-read a whole file after a local edit.
- Bound command output (`head`, `tail`, `--stat`, filtered `--json`) and summarize it.
- Load a skill only when it applies; load its references only when it asks for them.
- One task per session when possible. Resume long work from `docs/plan.md` in a fresh session.

### What costs tokens at every step

Skill **descriptions** are sent to the model at every step. They are kept under 20 words. Skill **bodies** cost nothing until loaded, which is why detail lives in `references/`.

### Measured baseline

On a level-2 `slugify` task with a single run per condition:

| | Steps | Input | Output | Tool calls |
| --- | --- | --- | --- | --- |
| Before | 14 | 19,526 | 3,099 | 17 |
| After | 13 | 32,460 | 2,690 | 13 |

The result is **inconclusive**: the agent read extra context files, which outweighed the description savings. Descriptions dropped from 246 to 172 words (about −100 tokens per step). Treat single runs as noise; measure with at least three runs per condition.

## Customizing

### Add a skill

1. Create `skills/<id>/SKILL.md` with `name` and `description` (under 20 words).
2. Keep references and templates inside the skill folder.
3. Add it to `skills/using-ai-dev-workflow/references/skill-map.md`.
4. Test it on a real small project: does it trigger at the right moment?

### Hide a skill from the permanent list

Add frontmatter:

```yaml
metadata:
  opencode/autoinvoke: false
```

The skill still loads by exact ID, through the `skill` tool, or through an explicit instruction. Use this for skills that are only relevant once, like `project-init`.

### Change the workflow thresholds

Thresholds live in two places:

- `AGENTS.md` — the level table.
- `skills/writing-specs/SKILL.md` and `skills/writing-plans/SKILL.md` — when to produce a spec or a plan.

Keep them consistent. If you change one, change the other.

### Change the language

The template splits its languages on purpose:

- **Public documentation** (`README.md`, `docs/`) is in English so the template travels.
- **Operating instructions** (`AGENTS.md`, `CONTRIBUTING.md`, `skills/`, `.opencode/`) are in French, the author's working language.

Each project then chooses its own working language at init (`Français` or `English`), stored in the `## Langue` section of `PROJECT.md`. That choice governs replies, generated deliverables, and commit messages. To change it later, edit `PROJECT.md` and translate the existing deliverables; do not leave a project half-translated.

To localize the operating instructions themselves, translate `AGENTS.md`, the skill bodies, and the templates. Skill IDs stay lowercase kebab-case; they are derived from folder names. If you translate them, update decision 8 in [`design-decisions.md`](design-decisions.md) so the split stays documented.

## Troubleshooting

### A skill does not trigger

1. Check that the folder contains `SKILL.md` exactly.
2. Check that the skill has a `description`.
3. Check `opencode/autoinvoke` and skill permissions.
4. Ask the agent to load it by ID to confirm it is registered.

### `/init` is unknown

Confirm that `.opencode/commands/init.md` exists and that you opened OpenCode in the repository root.

### `project-init` is not in the skill list

Expected. It is hidden with `opencode/autoinvoke: false`. It loads through `/init` or the rule in `AGENTS.md`.

### The agent did not read `PROJECT.md`

Check that the file exists at the repository root and that `AGENTS.md` is still present. A missing `AGENTS.md` removes the startup routine.

## FAQ

**Is this a framework?**
No. There is no runtime, no dependency, and no API. It is a set of instructions and documents.

**Does it work with Claude Code or Cursor?**
The layout is portable, but only OpenCode is tested today. Other harnesses would need their own discovery path (for example `.claude/skills`).

**Do I have to use subagents?**
No. The workflow is single-agent by design. Subagent-driven development is not included.

**Is Spec-Driven Development mandatory?**
Only from level 2. A touch-up does not need a spec.

**What if I disagree with a decision in the template?**
Change it and record why in `docs/design-decisions.md`. The template is meant to be adapted, not obeyed.

## Design decisions

The reasoning behind the structure, the boundaries, and what was borrowed from Superpowers is documented in [`design-decisions.md`](design-decisions.md).
