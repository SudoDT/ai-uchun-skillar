---
name: plan-refine
description: >
  Refine one task of an architectonic-plan project into a spec ready for
  development: lock its cross-repo contracts against what upstream produces and
  downstream needs, make acceptance criteria testable, and add delivery
  instructions for the dev. Contract level, grill-me style, run by the plan
  owner. Use when a planned task needs refining before development, a task is
  STALE, or someone invokes /plan-refine.
version: 0.1.0
author: jpab
---

# plan-refine

Turns a `DRAFT` (or `STALE`) task into a `REFINED` spec, the document a dev builds from. It works at the **contract level**: it decides what the task must produce and consume and what must be true when it's done. It leaves **how** to development. A dev using socratic-dev gets the code-level refinement there, against the code as it is when they start.

## Invocation

```
/plan-refine <project-id> <task-id>
```

Run it from the root of the planning repo. Running it again on a task with open questions resumes the refinement. Running it on a `STALE` task refines it again.

## Who runs it

The plan owner, who settles every doubt that comes up during refinement, if needed with the product side or other people. Whatever is agreed ends up in the spec. If development later shows the spec was wrong, that comes back through the PR handoff and plan-sync, not by editing the plan mid-flight.

## Execution mode

Check whether the `repo-surveyor` subagent is available, either in `~/.claude/agents/` or in `.claude/agents/`.

- **Available:** spawn one `repo-surveyor` per context the owner supplies, in a single message, with `purpose: refine`.
- **Not available:** read each context yourself and write the same structured summary before grilling.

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

## Refining a task

### Step 1 — Load the plan context

Read from disk, not from memory:

- `master_plan.md`: the brief, the architecture overview, and **locked constraints and anti-goals**. If `status: drafting`, stop and point the owner to `/plan-split --resume`.
- The task file, including its `estimate`.
- **Upstream:** every task in `depends_on`, meaning their `### Produces` sections, plus their archived handoffs in `handoffs/` if they are `COMPLETED`. Handoffs record what was actually built, which can differ from the spec.
- **Downstream:** every task whose `### Consumes` names this task. You are refining this contract for what they need, not just for this task.

If the task is `COMPLETED`, stop: there is nothing to refine. If it is `STALE`, show the owner its `stale_reason`. That reason is the focus of this refinement.

### Step 2 — Check readiness

A task is **ready** when every upstream task is `REFINED` or `COMPLETED`, because its contracts have been locked by their own refinement.

If it isn't ready, warn the owner. Name each blocking upstream task and say that its draft contract may still change. Then ask whether to continue. The owner may proceed: this is a warning, not a block. If an upstream refinement later changes a contract this task relied on, that task's refinement marks this one `STALE`.

### Step 3 — Gather context the owner chooses

Ask what to read beyond the planning repo: **nothing**, specific modules, a whole repo, or several repos. The owner decides how much context the task needs. For example, a brownfield contract is better grounded by reading the existing route or schema it extends.

Run `repo-surveyor` on each one (see Execution mode), passing the task's contracts as its focus.

### Step 4 — Grill the task

Interview the owner **one question at a time**. Each question comes with your recommended answer and a one-line reason. If the plan context or the surveyed context answers a question, don't ask it: state the answer and move on.

**Scope rule.** A question is in scope only if **a downstream task or an acceptance criterion depends on its answer**. Anything else, such as internal structure, in-repo error handling, or private schemas, is not asked. It goes under `## Deferred to development` so the dev, or socratic-dev's questions phase, picks it up.

Work through:

1. **Consumed contracts:** does upstream's `Produces` actually give this task everything it needs? If not, it is a gap in the upstream task. Record it under `## Open questions` for the owner to resolve on that task. This task does not silently assume it.
2. **Produced contracts:** the exact shape: fields and types, the errors consumers can observe, versioning and backwards compatibility. Check the shape against every downstream consumer's `Consumes`. When a contract is an interaction, not a payload, draw it as a Mermaid `sequenceDiagram`.
3. **Acceptance criteria:** each one observable and testable from outside the repo.
4. **Locked constraints that bite here:** auth, migrations, rate limits, breaking changes.
5. **Edge cases at the boundary:** what happens when the other side is slow, absent, or on an older version.

If the owner needs time, for example to check with the product side, record the unanswered questions under `## Open questions` in the task file, keep `status` as it is, and stop. Running `/plan-refine <project-id> <task-id>` again resumes from there.

**Estimate check.** If what you've learned suggests the task is bigger than its `estimate`, tell the owner and record a short `## Estimate note` in the spec explaining why, so the dev sees it. **Never change `estimate`**: estimates belong to plan-split, and the actual effort comes back through the handoff.

### Step 5 — Propose the spec

Present the following as a proposal, and write nothing yet:

1. **The full spec body:** Objective, Contracts (Consumes / Produces), Acceptance criteria, `## Deferred to development`, `## Estimate note` if there is one, and `## Delivery` (below).
2. **Contract changes from the draft:** every place this task's `Produces` now differs from the split-time draft.
3. **Ripple:** for each changed contract,
   - every downstream task already `REFINED` that consumes it becomes `STALE`, with a `stale_reason` naming this task and the change;
   - every downstream task still `DRAFT` gets its `### Consumes` line updated to the new shape.

The owner accepts, edits, or rejects each item.

The `## Delivery` section closes the loop with the dev. They may use any tooling, or none:

```markdown
## Delivery
- **Plan:** `<project-id>/master_plan.md` in <planning repo location> — read it for context.
- **PR tag:** put `[<project-id>/<task-id>]` in the PR title.
- **Handoff:** paste this into the PR description and fill in what applies:

  ### Handoff
  - **Decisions made:** …
  - **Contract changes vs. this spec:** … (or "none")
  - **Follow-up work discovered:** … (each becomes a proposed child task)
  - **Actual effort:** ~Nd
```

### Step 6 — Write

1. Write the spec body to the task file. Set `status: REFINED`, and remove `stale_reason`, the `> ⚠️ STALE` banner, and `## Open questions` if they were present.
2. Apply the approved ripple: `STALE` flags and updated `Consumes` lines.
3. Regenerate the views.
4. Tell the owner the spec is ready to hand to a dev. If they use socratic-dev, `/socratic-dev <path-to-spec>` treats it as a fully specified ticket. When the PR is open, `/plan-review <project-id> <pr>` checks it against this spec.

---

## Rules

- Only the plan owner runs this skill. Nothing is written without their approval.
- Contract level only. Apply the scope rule; everything below it goes to `## Deferred to development`.
- Never edit an upstream task's contract from here. A gap is an open question for the owner to resolve on that task.
- Never change `estimate` or `depends_on`. They belong to plan-split (and plan-sync for child tasks).
- One question at a time, each with a recommended answer.
- Regenerate the views after every write.
