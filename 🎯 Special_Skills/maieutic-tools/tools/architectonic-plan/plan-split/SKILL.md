---
name: plan-split
description: >
  Start or amend a multi-repo project plan. Grills the plan owner on the project
  (repos, boundaries, cross-cutting constraints, anti-goals), then splits it into
  one-repo tasks joined by cross-repo contracts, with dependencies and effort
  estimates, written to a planning repo. Use when someone wants to plan a project
  that spans repositories, decompose a feature into tasks, fold plan-review
  meeting notes or a scope change into an existing plan, or invokes /plan-split.
version: 0.1.0
author: jpab
---

# plan-split

The first skill of architectonic-plan. It turns a project brief into a plan: what each repo must deliver, in what order, through which contracts, at roughly what effort. It plans at the **contract level** only. What crosses a repo boundary is decided here; how a task is built inside its repo is left to development.

## Invocation

```
/plan-split "<project brief>"                          — start a new plan
/plan-split --resume <project-id>                      — continue drafting (answer open questions)
/plan-split --resume <project-id> "<notes | path>"     — fold in plan-review meeting notes or a scope change
```

Run it from the root of the planning repo. That is any directory the plan owner keeps plans in: a dedicated repo or a folder in an existing one.

## Who runs it

The **plan owner** is the one person responsible for the project plan. It's a role, not a rank, and the team decides who holds it. Only the plan owner writes to the planning repo. Devs read it for context and deliver their work through PRs.

## Execution mode

Check whether the `repo-surveyor` subagent is available, either in `~/.claude/agents/` or in `.claude/agents/`.

- **Available (Claude Code with this tool's agents installed):** spawn one `repo-surveyor` per context the owner supplies, all in a single message so they run in parallel.
- **Not available:** read each context yourself, one at a time, and write the same structured summary before moving on. The methodology is identical; it's just slower and done in one context.

---

## Planning repo format

> This section and "Regenerating the views" are mirrored in plan-split, plan-refine, and plan-sync. Keep them identical.

```
<planning-repo>/
└── <project-id>/
    ├── master_plan.md                  ← the owner's document; the task matrix inside is generated
    ├── dependencies.md                 ← generated, never hand-edited
    ├── tasks/<repo-name>/<task-id>.md  ← one task = one repo
    └── handoffs/<task-id>-handoff.md   ← archived by plan-sync
```

**Task frontmatter is the single source of truth** for status, estimate, and dependencies. Everything else is a view of it.

```yaml
---
id: task-2              # child tasks spawned during development: task-2.a, task-2.b
repo: web-client
title: Login flow UI
status: DRAFT           # DRAFT | REFINED | COMPLETED | STALE
estimate: M (2–4d)      # set by plan-split (plan-sync for child tasks); plan-refine never changes it
depends_on: [task-1]
parent: task-2          # child tasks only
actual: ~3d             # set by plan-sync from the handoff
stale_reason: <why>     # only while STALE
---
```

**Who writes what:**

| Field / file | Written by |
|---|---|
| Task files: creation, `estimate`, `depends_on` | plan-split |
| Task body (spec), `status` → `REFINED` | plan-refine |
| `status` → `COMPLETED` / `STALE`, `actual`, child tasks, `handoffs/` | plan-sync |
| PR comments only, nothing in the planning repo | plan-review |

**Statuses:** `DRAFT` (stub with draft contracts) → `REFINED` (contracts locked, ready to develop) → `COMPLETED` (merged and synced). `STALE` means a contract this task consumes changed, so it must be refined again. *In progress* is never stored: it is shown from the `## Open PRs` block that plan-sync maintains in `master_plan.md`.

### `master_plan.md`

```markdown
---
project: <project-id>
owner: <plan owner's name>
status: drafting            # drafting | active
---

# Project plan: <project-id>

## Brief
<the project in a few sentences: outcome, users, why now>

## Architecture overview
<cross-repo boundaries and how the repos relate>

| Repo | GitHub | Role in this project |
|---|---|---|
| auth-service | acme/auth-service | issues and refreshes tokens |

## Locked constraints
- <cross-cutting constraint: auth, migrations, rate limits, breaking changes, …>
- **Anti-goal:** <what this project will not build>

## Open questions
<!-- drafting only: unanswered grill questions, so --resume knows where to pick up -->

## Task matrix
<!-- generated:task-matrix -->
<!-- /generated -->

## Open PRs
<!-- generated:open-prs (plan-sync only) -->
<!-- /generated -->

## Plan reviews
- <date> — <changes adopted from team feedback>

## Sync log
- <date> — <PRs ingested, changes applied>
```

### Task spec body

plan-split writes the stub; plan-refine completes it.

```markdown
# task-2 — Login flow UI

## Objective
<what must be true when this task is done, in one paragraph>

## Contracts
### Consumes
- **from task-1 (auth-service):** <contract name and shape>
### Produces
- **<contract name>:** <shape — payload, signature, event, schema>

## Acceptance criteria
- [ ] <observable behaviour>
```

---

## Regenerating the views

> Mirrored in plan-split, plan-refine, and plan-sync. Keep identical.

Run this after **every** write to the planning repo. Never hand-edit the generated blocks; whatever is there gets overwritten.

1. **Read** the frontmatter of every file under `<project-id>/tasks/`. If `depends_on` forms a cycle, stop and report the cycle to the owner. Never write a cyclic plan.
2. **Task matrix:** replace the contents between `<!-- generated:task-matrix -->` and `<!-- /generated -->` in `master_plan.md` with:

   | Task | Repo | Title | Status | Depends on | Estimate | Actual |
   |---|---|---|---|---|---|---|

   Rows are in topological order. When a task appears in the `## Open PRs` block, its status reads `<status> · in progress (PR #n)`.
3. **`dependencies.md`:** rewrite the whole file:

   ````markdown
   <!-- Generated by architectonic-plan from task frontmatter. Do not edit — changes are overwritten. -->
   # Dependencies: <project-id>

   ## All tasks
   ```mermaid
   flowchart TD
     task_1["task-1 · auth-service<br/>Define auth tokens"]:::completed
     task_2["task-2 · web-client<br/>Login flow UI"]:::inprogress
     task_1 --> task_2
     classDef draft fill:#eee,stroke:#999,color:#333
     classDef refined fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
     classDef inprogress fill:#fef3c7,stroke:#d97706,color:#78350f
     classDef completed fill:#dcfce7,stroke:#16a34a,color:#14532d
     classDef stale fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
   ```

   ## Critical path
   task-1 → task-2 → task-4 · 6–12d remaining

   ## By repo
   ### web-client
   ```mermaid
   flowchart TD
     task_1["task-1 · auth-service"]:::external -.->|contract| task_2
     ...
   ```
   ````

   - Node IDs are the task ID with every non-alphanumeric character replaced by `_` (`task-2.a` → `task_2_a`). The label keeps the real ID.
   - Edges run from upstream to downstream (`depends_on`).
   - **Critical path:** the longest chain of tasks that are not `COMPLETED`, using each estimate's upper bound as its weight. Show the chain, then the summed low–high range. If an estimate can't be parsed, weight it 0 and say so.
   - **By repo:** one flowchart per repo with that repo's tasks. Upstream tasks from other repos appear as `:::external` nodes (`classDef external fill:#fff,stroke:#999,stroke-dasharray:4 3`) linked by dashed `contract` edges.

---

## Starting a new plan

### Step 1 — Name the project and its owner

Ask for a short slug for the project (for example `checkout-v2`) and the plan owner's name. If `<project-id>/` already exists, stop and point the owner to `--resume`.

### Step 2 — Gather context

Ask the owner which repos the project touches. For each repo, get its name as the tasks will use it, its GitHub slug (`owner/repo`) if it has one, and its role. Then ask what context they want read. It can be anything: a repo checkout, a module, a wiki, or nothing at all. The owner decides how deep to go.

For each context supplied, run `repo-surveyor` with `purpose: split` (see Execution mode). It returns the boundaries it found, the contracts that already exist, and size signals. You use these to answer questions yourself and to inform the estimates.

Create `<project-id>/master_plan.md` now with `status: drafting`, the brief, and the repos table. The draft is the session state: there are no hidden session files.

### Step 3 — Grill the project

Interview the owner **one question at a time**. Every question comes with your recommended answer and a one-line reason. If the surveyed context already answers a question, don't ask it: state what you found and move on.

Walk these branches, resolving dependencies between decisions in order:

1. **Boundaries:** which repo owns which part of the outcome, and where each part hands over to another repo.
2. **Contracts:** for each handover, what crosses it: an API shape, an event, a shared schema. Fix the draft shape, not the implementation.
3. **Cross-cutting constraints:** auth, data migrations, rate limits, backwards compatibility, breaking changes, rollout order.
4. **Anti-goals:** what this project explicitly will not build.

Record each answer as you go: constraints and anti-goals under `## Locked constraints`, boundaries in `## Architecture overview`. Keep every unanswered question under `## Open questions`. If the owner needs time, for example to check something with the product side, stop and tell them to run `/plan-split --resume <project-id>`.

Stop grilling when every branch is resolved and `## Open questions` is empty.

### Step 4 — Propose the split

Present the split as a **numbered proposal**. Write nothing yet. For each task, give:

- `id` (`task-1`, `task-2`, …), `repo`, `title`
- `depends_on`
- **Objective** (one paragraph), **Consumes / Produces** (draft contracts), and **acceptance criteria** written as observable behaviour
- **estimate:** `S (≤1d)`, `M (2–4d)`, or `L (5–10d)`, plus one line on what the estimate assumes

Splitting rules:

- **One task touches exactly one repo.** A change that spans two repos is two tasks joined by a contract.
- **Contract level only.** No module structure, internal schemas, or in-repo error handling. Those belong to development.
- **One task is roughly one mergeable PR.** Anything bigger than `L` gets split further.
- **The dependency graph must be acyclic.** A task depends only on the tasks whose contracts it consumes, or that must land first for a stated reason.

The owner accepts, edits, or rejects each item. Repeat until the owner accepts the whole proposal.

### Step 5 — Write the plan

1. Write each task to `<project-id>/tasks/<repo>/<task-id>.md` with `status: DRAFT` and the stub body.
2. Set `master_plan.md` to `status: active` and remove the `## Open questions` section.
3. Regenerate the views.
4. Tell the owner what comes next:
   - **Present the plan to the team** while it is still at the contract level, then fold their feedback in with `/plan-split --resume <project-id> "<notes>"`.
   - Refine tasks that are ready with `/plan-refine <project-id> <task-id>`. Tasks with no upstream dependencies are ready first.
   - Optionally, stress-test the plan with `/antilogy-verdict` on `master_plan.md` if antilogy-verdict is installed.

---

## Resuming (`--resume <project-id>`)

Read `master_plan.md` and every task file from disk. Never rely on an earlier conversation.

**`status: drafting`:** pick up the grill from `## Open questions` (Step 3), then continue to Steps 4–5.

**`status: active` with notes or a path:** the notes come from a plan-review meeting or describe a scope change.

1. Read the notes against the current plan and turn them into a **numbered change proposal**. Each item is one of: a new task, a dropped task, a changed dependency, a re-estimate, a changed draft contract, or a new or changed locked constraint. Quote the part of the notes each item comes from.
2. Flag any consequences inside the same proposal:
   - A changed contract that a `REFINED` task consumes sets that task to `STALE` (with `stale_reason`).
   - A `COMPLETED` task cannot be dropped or changed. Propose a new task instead.
   - Dropping a task removes it from every `depends_on` and deletes its file. If it is `REFINED`, say so explicitly.
3. The owner accepts, edits, or rejects each item.
4. Write the approved items, add a dated line to `## Plan reviews` (or the `## Sync log` for a scope change) summarising what was adopted, and regenerate the views.

**`status: active` without notes:** ask the owner what they want to change, then handle it as above.

---

## Rules

- Only the plan owner runs this skill. Nothing is written without their approval of the proposal.
- Contract level only. If a question is about how a repo builds its part, record it as a note for that task's refinement instead of answering it.
- One question at a time, each with a recommended answer. Don't ask what the context already answers.
- Estimates are made here (and for child tasks, in plan-sync). Refinement never re-estimates.
- Regenerate the views after every write. Never hand-edit generated blocks.
