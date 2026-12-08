---
name: plan-review
description: >
  Review an open PR against its architectonic-plan task spec, its cross-repo
  contracts, and the project's locked constraints. Agrees or disagrees with each
  decision, posts the disagreements the plan owner approves, and keeps a ledger
  comment on the PR until every point is resolved as code changed, deviation
  accepted, or child task. Use when a PR for a planned task is open, or someone
  invokes /plan-review.
version: 0.1.0
author: jpab
---

# plan-review

Checks an **open** PR against the plan before it merges, so a contract break can still be prevented or turned into an approved deviation instead of being found afterwards. Every point it raises ends up in a single **ledger comment** on the PR. When the PR merges, plan-sync reads that ledger to update the plan.

Running a review is optional. A PR that merges without one is still synced, and plan-sync then runs its own contract check after the merge. Reviewing first gives **prevention**; skipping it still gives **detection**.

## Invocation

```
/plan-review <project-id> <pr>        — <pr> is a URL or owner/repo#number
```

Run it from the root of the planning repo. Running it again on the same PR updates the ledger: new findings are added and open points are re-checked.

## Who runs it

The plan owner. Comments are posted from their GitHub account, and **nothing is posted without their approval of each item**. This skill writes nothing to the planning repo. It writes only to the PR.

It never approves the PR or requests changes on it. How the team merges is its own process, and the ledger informs that process without gating it.

## Requirements

`gh`, authenticated with permission to comment on the target repo. If `gh` is unavailable or can't post, run the review anyway and hand the owner the approved comment text and the ledger body to paste themselves.

## Execution mode

Check whether the `pr-analyst` subagent is available, either in `~/.claude/agents/` or in `.claude/agents/`.

- **Available:** spawn `pr-analyst` with `mode: review` (Step 3).
- **Not available:** do Step 3 yourself, following the same rules: read-only, every finding quoted, and the same output shape.

---

## What it reads in the planning repo

- `<project-id>/master_plan.md`: **locked constraints and anti-goals**, and the repos table with GitHub slugs.
- `<project-id>/tasks/<repo>/<task-id>.md`: the spec under review. Its frontmatter holds `status`; its body holds Objective, Contracts (Consumes / Produces), Acceptance criteria, Deferred to development, and Delivery.
- The `### Produces` sections of upstream tasks (`depends_on`) and the `### Consumes` sections of downstream tasks that name this task.

---

## Reviewing a PR

### Step 1 — Resolve the PR and its task

```bash
gh pr view <pr> --json number,title,url,state,headRefName,baseRefName
```

- Find the task from the tag `[<project-id>/<task-id>]` in the title. If there's no tag, ask the owner which task it is and suggest adding the tag so plan-sync can find the PR later.
- If the PR is **merged**, stop: point the owner to `/plan-sync <project-id> <pr>`. If it's **closed** without merging, stop.
- If the task is `STALE`, warn that the spec the PR is measured against is itself out of date, and ask whether to continue.

### Step 2 — Find an existing ledger

List the PR's issue comments (`gh api repos/<owner>/<repo>/issues/<number>/comments`) and look for a body whose first line is:

```
<!-- architectonic-plan:ledger <project-id>/<task-id> -->
```

If one exists, keep its comment ID and its points. Point numbers are never reused.

### Step 3 — Analyse

Give `pr-analyst` (`mode: review`) a self-contained briefing, because it shares none of this conversation:

- the PR reference and the spec's path,
- inline: the locked constraints, the upstream `Produces`, and the downstream `Consumes`,
- the existing ledger's points, if any.

It returns:

- **New findings.** Each one has a position (**agree**: the decision fits the plan; **disagree**: it breaks or bends a contract, an acceptance criterion, a locked constraint, or an anti-goal), the quoted spec line, the diff location, and a draft comment for each disagreement.
- **Evidence on open points:** whether the code has since changed to address a point, and what the dev replied.

### Step 4 — The owner decides

Present everything as one numbered list:

- **New disagreements:** the owner chooses to **post**, **edit**, or **drop** each one.
- **New agreements:** recorded in the ledger and not posted as comments, to avoid noise. The owner can turn any of them into a disagreement.
- **Open points:** the owner picks a resolution for each:
  - ✅ **code changed:** only when the analyst confirmed the fix in the diff,
  - ✅ **deviation accepted:** the PR's version becomes the contract; plan-sync propagates the change after merge,
  - ✅ **child task:** the work moves to a follow-up; name it in a few words,
  - ⏳ **still open.**

### Step 5 — Post

1. Post the approved new disagreements as **one** PR review comment, numbered to match the ledger:

   ```bash
   gh pr review <pr> --comment --body-file <tmp-file>
   ```

2. Create or update the ledger comment:

   ```bash
   gh pr comment <pr> --body-file <tmp-file>                                                # first review
   gh api -X PATCH repos/<owner>/<repo>/issues/comments/<id> -F body=@<tmp-file>          # re-runs
   ```

Write the bodies to a temporary file outside the planning repo.

The ledger format:

```markdown
<!-- architectonic-plan:ledger <project-id>/<task-id> -->
## Plan review: <project-id>/<task-id>

**Spec:** `<project-id>/tasks/<repo>/<task-id>.md` · **Last review:** <date> · **<open> open of <total>**

| # | Finding | Resolution |
|---|---|---|
| 1 | Spec: `expires_in` in seconds. Diff: milliseconds (`src/token.ts`) | ✅ code changed |
| 2 | Adds `POST /refresh`, which the spec doesn't have | ✅ deviation accepted (contract change) |
| 3 | Retry logic beyond this task's scope | ✅ child task: client retry policy |
| 4 | Error shape doesn't match the Produces contract | ⏳ open |

<details><summary>Agreed with the plan (<n>)</summary>

- Token storage in httpOnly cookie, consistent with the locked constraint on XSS exposure
</details>
```

When no point is open, replace the counter with **All points resolved: ready for plan-sync after merge.**

### Step 6 — Report

Tell the owner how many points are open, and that `/plan-review <project-id> <pr>` re-checks them after the dev responds. Once the PR merges, `/plan-sync <project-id>` picks it up.

---

## Rules

- Nothing is posted without the owner's approval of each item. Agreements are never posted as standalone comments.
- Every finding quotes the spec or constraint it measures against and points to the diff. No quote, no finding.
- Never approve the PR, request changes, or touch the branch.
- Never write to the planning repo. The ledger on the PR is this skill's only output.
- "Code changed" needs evidence in the diff. A dev's reply alone is not enough.
