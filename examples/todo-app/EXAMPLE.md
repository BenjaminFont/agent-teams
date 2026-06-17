# Demo: Build a Simple Todo App

A ready-to-run showcase of the **`workflow`** blueprint. Everything the team
needs is already in this folder's `.claude/` directory — start Claude Code here
and paste the prompt below.

## Setup (already done)

This folder contains a copy of the `workflow` blueprint's `.claude/` directory:

```
todo-app/
├── EXAMPLE.md        ← this file
└── .claude/          ← the team: lead, agents, rules, skills, workflows
```

Nothing else to install. Just open Claude Code with this folder as the working
directory.

## How to run the demo

1. Open a terminal in this folder (`examples/todo-app`).
2. Start Claude Code.
3. Paste the prompt below.
4. The **lead** will clarify the task, write a plan, get it reviewed by the
   plan-reviewer subagent, and ask you to approve it.
5. When the lead presents workflow options, choose **Develop-Review
   (Supervised)** — see why below.
6. Watch the team work: the **developer** implements, the **reviewer** signs off,
   and the lead presents the result for your approval before committing.

## The prompt

> Build a simple command-line todo app in Python. It should let me add a task,
> list all tasks, mark a task done, and delete a task. Store the tasks in a
> local JSON file so they persist between runs. Keep it to a single file with a
> small test suite. No external dependencies.

## Which workflow to choose — and why

When the lead offers workflow options, pick **Develop-Review (Supervised)**.

| Workflow | Fit for this demo |
|---|---|
| **Develop-Review (Supervised)** ✅ | Best showcase — building new behavior needs tests, and the user checkpoints make each step visible. |
| Direct-Review | Designed for non-behavioral changes (typos, config). A brand-new app needs tests, so it doesn't qualify. |
| Develop-Review (Autonomous) | Skips per-task checkpoints — less to *show* in a live demo. |
| TDD User-in-the-Loop | Great workflow, but the example-mapping step adds ceremony beyond a quick showcase. |

Develop-Review (Supervised) gives the clearest live picture of the framework: a
real developer/reviewer handoff with you in the loop at each checkpoint.

## What to point out during the demo

- The lead **clarifies before acting** instead of jumping straight to code.
- The plan is **reviewed by a subagent** before you ever see it.
- The **developer and reviewer are separate agents** — independent
  implementation and quality review.
- Nothing is committed until **you approve** the final result.
