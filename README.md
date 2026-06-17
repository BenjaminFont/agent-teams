# agent-teams

Multi-agent orchestration blueprints for [Claude Code](https://code.claude.com/docs).

Each blueprint is a drop-in `.claude/` configuration — a lead, a set of role
agents, shared rules, skills, and workflows — that turns Claude Code into a
coordinated team. Pick the blueprint that matches how much control you want over
each step, copy its `.claude/` into your project, and start a session.

## Blueprints

| Blueprint | Style | Best for |
|---|---|---|
| [`blueprints/workflow`](blueprints/workflow) | Clarify-first, user chooses a workflow per task | Mixed workloads where you want to pick the level of oversight per task |
| [`blueprints/autonomous`](blueprints/autonomous) | Plan once, then run tasks without per-task checkpoints | Larger, well-scoped work you want executed end-to-end after approving a plan |

### Which one should I use?

Both blueprints share the same agents and the same clarify-then-plan opening.
They differ in **what happens after you approve the plan**:

| | `workflow` | `autonomous` |
|---|---|---|
| **Per-task control** | You pick a workflow (and oversight level) for each task | One plan approval covers the whole run; no per-task checkpoints |
| **Execution** | Lead presents Direct-Review / Develop-Review / TDD options | Lead dispatches tasks from a queue straight to the developer |
| **User checkpoints** | At workflow choice, and within supervised workflows | Only at plan approval (and any goal-completion check) |
| **Reviewer loop** | Reviewer signs off, lead commits | Developer ↔ reviewer reject loop runs opaque to the lead, then lead commits |
| **Commits** | Lead commits after reviewer sign-off | Lead squashes developer WIP commits per task into one commit |
| **Extra pieces** | `.claude/workflows/` variants, `test-list` + example-mapping TDD path | Plan queue with multi-plan ordering and supersession detection |
| **Best for** | Mixed workloads needing different oversight per task | Larger, well-scoped work you want executed end-to-end |

In short: choose **`workflow`** when you want to stay in the loop and decide how
much oversight each task gets; choose **`autonomous`** when you want to approve a
plan once and let the team run it to completion.

Both ship the same four role agents plus a lead:

- **lead** — clarifies the task, writes and revises the plan, coordinates the team
- **developer** — implements all code, source and tests
- **reviewer** — independent quality gate (scope + correctness)
- **test-engineer** — advisory test design and verification
- **security-engineer** — advisory security assessment

### Workflow blueprint

The lead clarifies the task, writes a plan (reviewed by a `plan-reviewer`
subagent and approved by you), then presents workflow options:

- **Direct-Review** — simple tasks
- **Develop-Review (Supervised / Autonomous)** — complex tasks
- **TDD User-in-the-Loop** — test-first development

```mermaid
flowchart LR
    U([User]) -->|task| L[Lead]
    L -->|clarify + plan| PR[Plan Reviewer]
    PR --> L
    L -->|user approves plan| W{Workflow choice}
    W --> D[Developer]
    D --> R[Reviewer]
    R -->|sign-off| L
    L -->|commit| U
    D -.consult.-> TE[Test Engineer]
    D -.consult.-> SE[Security Engineer]
```

### Autonomous blueprint

After clarification and plan approval, the lead feeds tasks to the developer
without user checkpoints between tasks. The developer implements and submits to
the reviewer for independent review.

```mermaid
flowchart LR
    U([User]) -->|task| L[Lead]
    L -->|clarify + plan| PR[Plan Reviewer]
    PR --> L
    L -->|user approves plan| Q[Plan queue]
    Q --> D[Developer]
    D --> R[Reviewer]
    R -->|reject loop| D
    R -->|sign-off| L
    L -->|commit + next task| Q
    D -.consult.-> TE[Test Engineer]
    D -.consult.-> SE[Security Engineer]
```

## Using a blueprint in your project

1. **Pick a blueprint.** Choose `workflow` if you want to decide the oversight
   level per task, or `autonomous` if you want to approve one plan and let the
   team run it. Start with `workflow` if you're unsure.

2. **Copy the `.claude/` directory** into your project root:
   ```sh
   cp -r blueprints/workflow/.claude /path/to/your/project/.claude
   ```
   This single directory carries everything the team needs — lead instructions,
   role agents, rules, skills, workflows, and `settings.json`. Don't copy the
   `tests/` directory; those test the blueprint itself, not your project.

3. **Review `settings.json`.** Confirm the permissions and paths in
   `.claude/settings.json` fit your project. The plans/memory directories
   (`.ai/plans/`, `.ai/memory/`) are created automatically by the
   `ensure-ai-dirs` skill on first run — you don't make them by hand.

4. **Generate a project `CLAUDE.md`** (recommended). Run `/project-init` in a
   session so the team learns your build/test commands, structure, and
   conventions rather than only the blueprint's.

5. **Start a session and give it a task.** The lead loads automatically and
   opens by clarifying your task. Answer its questions, review and approve the
   plan it writes (a plan-reviewer subagent checks it first), then — in
   `workflow`, pick a workflow when offered; in `autonomous`, the lead runs the
   plan to completion.

### Tips

- **Commit the `.claude/` directory** to your repo so everyone shares the setup.
- **Trim the rules** in `.claude/rules/` to your stack — e.g. delete the
  `lang-rust*.md` files if you don't write Rust. Conditional rules load by file
  extension, so extras are mostly harmless, but trimming keeps context lean.
- **Talk to the lead.** It spawns and coordinates the developer, reviewer, and
  advisors for you.

## Design principles

The blueprints follow a shared set of conventions, enforced by the rule files in
`.claude/rules/` and verified by each blueprint's test suite:

- **Agent files define role only** — team composition and coordination live in
  workflow files, keeping agents reusable across workflows.
- **Static configuration** — all agent-facing files are fully static so they
  stay in Claude Code's prompt cache (no dates, counters, or versions).
- **Reasoned instructions** — rationale is included only where it changes how an
  agent applies an instruction.
- **No silent target weakening** — quantitative acceptance targets are met or the
  user is explicitly asked to lower them.

See [`.claude/rules/`](.claude/rules) for the full set.

## Development

Each blueprint has a static test suite that checks structure, frontmatter,
caching compliance, and rule-file length:

```sh
uv run pytest blueprints/workflow/tests/ -m static -v
uv run pytest blueprints/autonomous/tests/ -m static -v
```
