# Design decisions

This document explains **why** the template is built this way. It exists to avoid re-arguing the same choices and to show what can change without breaking coherence.

## 1. Universal template, not a collection of starters

A single repository, used to create new projects. The agent adapts the structure to the real project during `project-init`.

Consequence: no `src/`, no stack, no framework in the template. A starter per language would be faster at the start, more expensive to maintain, and would eventually diverge.

## 2. Adaptive workflow

Three levels (touch-up, feature, structural). The method follows size and risk.

Consequence: `AGENTS.md` asks for the level to be announced, but never imposes a plan for a comma fix. A single heavy rule would be ignored; a proportionate rule is followed.

## 3. Systematic security

Security is present in every task, with depth proportional to risk.

Consequence: `security-baseline` is a skill in its own right, not an appendix. It never says "it is secure"; it says what was checked.

## 4. Simplicity

- One main agent. No mandatory subagents, no worktrees.
- Skills loaded on demand.
- KISS and YAGNI: no abstraction without demonstrated need.
- One source of truth per piece of information.

Consequence: the Superpowers skills that rely on parallelism (`dispatching-parallel-agents`, `subagent-driven-development`, `using-git-worktrees`) are not included.

## 5. What Did My AI Build?! ecosystem

Two independent repositories. What Did My AI Build?! is a companion skill, never a dependency. No code or rule from that skill is duplicated here.

## 6. Adaptive documentation

`PROJECT.md` holds durable context. `docs/plan.md` holds current state. The rest is created when a real decision justifies it.

Consequence: no complete documentation tree by default. An empty document is disguised debt.

## 7. Spec-Driven Development (added 2026-12-02)

For levels 2 and 3, a short spec precedes the plan. It carries the **what** and verifiable acceptance criteria; design carries the how, the plan carries the order.

Consequence: plan tasks reference the `AC` they cover, and `verification-before-completion` checks coverage. A requirement with no task is an orphan requirement.

This is not formalism: a clear spec reduces back-and-forth, which is the main source of wasted tokens. A spec is never written for a level-1 touch-up.

## 8. Documentation and language (added 2026-12-02)

Public documentation — `README.md` and `docs/` — is written in English, so the template can be read and adopted outside the author's language.

Agent instructions and skills (`AGENTS.md`, `CONTRIBUTING.md`, `skills/`, `.opencode/`) are written in French, the author's working language. They are the part a user reads and edits daily, and they stay easier to maintain in that language.

Consequence: the skill table and the workflow descriptions are translated, but the skill bodies are not. The split is deliberate, not an oversight: the public face is English, the operating instructions follow the team.

Each derived project then chooses its own working language at init. `project-init` asks a binary question — `Français` or `English` — and stores the answer in the `## Langue` section of `PROJECT.md`. That choice governs replies, generated deliverables (README, spec, plan, docs), and commit messages. It does **not** translate the skills or the rest of `AGENTS.md`: those are model-facing instructions, not project deliverables. If `PROJECT.md` says nothing, French is the default.

## Context economy

- Skill descriptions are sent at **every** model step: they stay short and trigger-oriented.
- Bodies and references cost only when loaded, so detail lives in `references/`.
- `project-init` is hidden from the permanent list (`metadata.opencode/autoinvoke: false`): `/init` and the `AGENTS.md` rule trigger it explicitly. It remains loadable by its ID.
- `docs/plan.md` is external memory: it lets a long task resume in a fresh session instead of carrying a saturated context.
- Command output is bounded and summarized; files are read in targeted slices.

Reference measurement (2026-12-02, level-2 `slugify` task, one run per condition):

| | Steps | Input | Output | Tool calls |
| --- | --- | --- | --- | --- |
| Before | 14 | 19,526 | 3,099 | 17 |
| After | 13 | 32,460 | 2,690 | 13 |

The result is **inconclusive** because the agent read extra context files, which outweighed the description savings. See the "Measured baseline" section of the [guide](guide.md#measured-baseline) for the interpretation. Treat a single run as noise.

## Inspiration: what is borrowed from Superpowers

[Superpowers](https://github.com/obra/superpowers) is a skill framework for coding agents. The structure borrows directly from it.

**Borrowed:**

- One self-contained folder per skill under `skills/`, with `SKILL.md` and its support files.
- A bootstrap skill (`using-ai-dev-workflow`) that routes to the right skill before acting.
- Process before implementation: clarify, plan, execute, verify.
- `description` fields written as situation triggers.
- The "evidence before conclusion" rule (`verification-before-completion`).
- The red-green-refactor cycle and root-cause debugging.

**Left out:**

- Multi-harness manifests, hooks, install scripts, infrastructure tests, and telemetry: this is not a distributed plugin, it is a project template.
- Subagents, worktrees, and parallel workflows: contrary to the simplicity decision.
- The extremely imperative tone of the Superpowers bootstrap: the frame must stay readable and proportionate.
- The Superpowers `AGENTS.md` is a contribution guide to its own repository. Here, `AGENTS.md` targets agents of derived projects; contribution rules live in `CONTRIBUTING.md`.

## Non-goals

- A quality or mastery score.
- A graphical interface.
- A multi-agent system.
- Full multi-tool compatibility from V1 (OpenCode first, with a portable format).
- Exhaustive documentation generated automatically.

## Open questions

- Exact first-run experience: this skill defines it, it still has to be tested on real projects.
- Specialized profiles: today simple hints in `project-init`, not templates.
- Claude Code / Cursor compatibility: the `skills/` layout makes it possible, it is not tested yet.
- Publication: repository name and license to confirm before publishing.
