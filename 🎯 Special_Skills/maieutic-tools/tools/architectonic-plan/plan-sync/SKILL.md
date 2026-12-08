---
name: plan-sync
description: >
  Bring an architectonic-plan project up to date with merged work. Collects the
  merged PRs tagged for the project, reads each one's handoff and plan-review
  ledger (or writes a handoff from the PR when there isn't one), checks contract
  changes, and proposes the plan updates: completed tasks, STALE downstream
  specs, child tasks. Writes only what the plan owner approves. Use after PRs for
  planned tasks merge, or when someone invokes /plan-sync.
version: 0.1.0
author: jpab
---

# plan-sync

The plan changes after code exists through this skill and no other. It reads what was actually merged, works out what that means for the rest of the plan, and proposes the changes to the plan owner. Nothing is written until the owner approves each item.

## Invocation

```
/plan-sync <project-id>                    — every merged, not-yet-synced PR tagged for the project
/plan-sync <project-id> <pr>               — one PR (URL or owner/repo#number), tagged or not
/plan-sync <project-id> <handoff-path>     — a handoff file, without GitHub
```

Run it from the root of the planning repo. The batch form is the normal one: a week of merges becomes one proposal, reviewed in one sitting.

## Who runs it

The plan owner, who is the only person who writes to the planning repo. Devs deliver their part through the PR: the tag in the title and the handoff in the description, as each spec's `## Delivery` section asks.

## Requirements

`gh` with read access to the target repos. Without it, only the `<handoff-path>` form works.

## Execution mode

Check whether the `pr-analyst` subagent is available, either in `~/.claude/agents/` or in `.claude/agents/`.

- **Available:** spawn one `pr-analyst` per PR with `mode: sync`, all in a single message so they run in parallel. Fifteen merged PRs means fifteen diffs. Checking them one after another in a single context is where things get dropped.
- **Not available:** analyse each PR yourself, one at a time, writing each result out in full before starting the next.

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

## Syncing

### Step 1 — Collect

**Batch form.** For each repo in the `master_plan.md` repos table that has a GitHub slug:

```bash
gh pr list --repo <slug> --state merged --search "<project-id> in:title" --json number,title,url,mergedAt --limit 100
gh pr list --repo <slug> --state open   --search "<project-id> in:title" --json number,title,url
```

- Keep only PRs whose title contains an exact `[<project-id>/<task-id>]` tag.
- Skip merged PRs that are already synced, meaning a file in `handoffs/` lists that PR in its `prs:` frontmatter.
- The **open** PRs become the new `## Open PRs` block (Step 4).
- If a tag names a task that doesn't exist, list it for the owner. Don't guess.

**Single-PR form.** Resolve the PR with `gh pr view`. If it has no tag, ask the owner which task it delivers.

**Handoff-path form.** Ask which task the handoff belongs to. Without a diff there's no contract check, so the owner is told the result relies on the handoff alone.

If nothing new has merged, say so, refresh the `## Open PRs` block, and regenerate the views.

### Step 2 — Analyse each PR

Give each `pr-analyst` (`mode: sync`) a self-contained briefing, because it shares none of this conversation:

- the PR reference,
- the task spec's path, and inline: its Contracts, Acceptance criteria, and `estimate`,
- inline: the `### Consumes` sections of downstream tasks that name this task,
- the locked constraints.

Each returns:

- **Handoff:** taken from the PR description, or **synthesized** from the description, comments, and review threads when there isn't one (marked `source: synthesized`). That happens when the dev used other tooling, nothing notable happened, or the dev is away.
- **Ledger:** the plan-review ledger and its resolutions, if one exists. Any point still ⏳ open at merge is reported.
- **Contract check (only when there is no ledger):** the merged diff compared with the spec's Contracts, in three groups. **Declared and detected**: propagate normally. **Detected, not declared**: propagate, and tell the owner the handoff missed it. **Declared, not detected**: the owner should look; the claim may be wrong, or the change may live somewhere the check can't see.
- **Child task candidates:** from the handoff's follow-up work and the ledger's child-task resolutions. Each has a repo, a title, a reason, a proposed estimate, and proposed dependencies.
- **Actual effort:** from the handoff. If it's synthesized and says nothing, `unknown`, with the PR's open-to-merge time given for reference.

### Step 3 — Propose

Merge every analyst result into **one numbered proposal**, grouped by PR:

1. **`<task-id>` → `COMPLETED`**, actual vs. estimate.
2. **Contract changes**: declared in the handoff, accepted as a deviation in the ledger, or detected by the check. For each one:
   - downstream tasks that are `REFINED` and consume it → `STALE`, with `stale_reason` naming the task, the PR, and the change;
   - downstream tasks that are `DRAFT` → their `### Consumes` line is updated to the new shape.
3. **Check findings** that aren't contract changes: "declared, not detected" points, and ledger points left open at merge.
4. **Child tasks**, as `<parent>.a`, `<parent>.b`, … in the target repo:
   - `depends_on: [<parent>]` and **blocking nothing** by default;
   - added to a downstream task's `depends_on` **only** if the child changes a contract that task consumes;
   - a proposed `estimate` in the same `S/M/L (range)` form plan-split uses;
   - a repo not yet in the repos table gets a new row.

The owner accepts, edits, or rejects each item.

### Step 4 — Write the approved items

1. **Tasks:** `status: COMPLETED` and `actual` in the frontmatter.
2. **Handoff archive:** `handoffs/<task-id>-handoff.md`:

   ```markdown
   ---
   task: <task-id>
   prs: [<pr url>]
   merged: <date>
   source: pr | synthesized | manual
   ---
   # Handoff: <task-id>

   <the handoff>

   ## Review ledger
   <copied from the PR, or "No plan-review ran.">

   ## Contract check
   <the three groups, or "Covered by the review ledger.">
   ```

   If a later PR delivers more of the same task, append to this file and add the PR to `prs:`.
3. **Stale tasks:** `status: STALE`, `stale_reason`, and a banner as the first line of the body: `> ⚠️ STALE (contract): <reason>`.
4. **Child tasks:** new files with `status: DRAFT`, `parent`, `estimate`, `depends_on`, and a stub body. The stub's Objective comes from the reason the child task exists.
5. **`## Open PRs` block** in `master_plan.md`, between `<!-- generated:open-prs (plan-sync only) -->` and `<!-- /generated -->`: one line per open tagged PR, `- <task-id> · PR #n (<repo>) · as of <date>`.
6. A dated line in `## Sync log`: PRs synced and changes applied.
7. **Regenerate the views.**

### Step 5 — Report

Give the owner three short lists:

- tasks that just became **ready to refine** because their upstream tasks are now `REFINED` or `COMPLETED`,
- tasks now **`STALE`** that need `/plan-refine`,
- child tasks added.

---

## Rules

- Nothing is written without the owner's approval of each item.
- Sync merged PRs only. An open PR describes code that review may still change, and that is plan-review's job.
- Never trust a handoff alone when a diff is available and no review ran. The contract check runs.
- Child tasks block nothing unless they change a contract something downstream consumes.
- Estimates for child tasks are proposed here and approved by the owner. Existing estimates are never changed; actual effort goes in `actual`.
- Regenerate the views after every write.
