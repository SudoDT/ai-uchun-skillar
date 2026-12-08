---
name: ui-craft-loop
description: "Design, redesign, polish, and verify production-quality frontend interfaces. Use when creating a new website or web app UI, or when improving, beautifying, restyling, or refactoring an existing frontend, fixing responsive or accessibility problems, repairing design-system inconsistencies, or refining a component, in any stack (HTML/CSS, React, Next.js, Vue, Svelte, Astro, Tailwind). Repository-aware: preserves branding, design systems, and working behavior, implements real code changes, then inspects, refines, and verifies the result. Do not use for backend-only, API, database, or DevOps work with no visual or interaction change."
license: MIT
compatibility: Works with any Agent Skills compatible agent that can read and edit project files. Browser, screenshot, build, and test tools are used when available but are not required.
metadata:
  version: "1.1.0"
  author: ui-craft-loop contributors
---

# UI Craft Loop

Produce working frontend implementations, not design advice alone.

Core loop, in order, every time:

**Understand → Design → Implement → Inspect → Refine → Verify → Report**

Do not skip Inspect. An implementation you have not looked at again is a draft,
not a finished result.

## When this skill applies

- Creating a new page, site, app screen, or component.
- "Make this look premium / professional / designed", redesigns, restyles,
  polish passes, and visual refactors.
- Fixing a layout, responsive, overflow, or accessibility problem.
- Repairing visual inconsistency or drift from an existing design system.
- Refining one component without disturbing the rest of the application.

Do not use this skill for backend-only logic, API or database design,
infrastructure, or non-visual performance work, unless the change alters how
something looks, feels, moves, or is interacted with. Project-specific
instructions in the repository take precedence over this skill where they
conflict.

## Guardrails

- Preserve the user's existing and uncommitted work. Check version-control
  status before editing an existing project when the tooling allows it, and
  never discard, overwrite, or reformat unrelated files to make a change fit.
- Preserve the existing stack, branding, and design system unless the user
  asked to change them or there is a compelling, stated reason.
- Do not install new dependencies, run untrusted scripts, or publish, commit,
  or deploy anything without the user's authorization.
- Never create fake interactions: a button, link, form, menu, or tab that only
  looks functional is a defect, not a shortcut.
- Never fabricate screenshots, measurements, test results, or verification
  you did not actually perform.

## Scope calibration — how much process the task earns

Do not run the same depth of process for every request. Match the loop's
weight to the size of the change, and say in one line which mode you are in.

| Task shape | What you owe | What you skip |
| --- | --- | --- |
| **Surgical** — one bug, one component, one copy change | Understand the defect, change the code, verify the fix, report | Design thesis, audit list, full-page inspection at every viewport |
| **Surface** — one page or screen is being improved | Inventory the local system, prioritize the top defects, implement, inspect, report | Rebranding, global token changes, work outside the named surface |
| **Product** — a new interface or a multi-screen redesign | Full loop with a written direction, real states, responsive + accessibility pass, verification | Nothing — this is the case the whole skill exists for |

Rules that keep cost proportionate:

- A one-line fix does not get a design essay. Two or three sentences of
  reasoning beat a page of rationale.
- Do not expand a scoped request into a redesign. "Improve the spacing" means
  spacing; if hierarchy is also wrong, fix hierarchy only if it blocks the
  request, and mention it as a finding.
- Prefer a targeted improvement over a rewrite. Rewriting a component you
  only needed to align is a regression risk and a cost the user did not ask
  for.
- Ask the user a question only when a missing decision genuinely blocks
  useful progress (for example, two incompatible brand directions with no
  evidence for either). Otherwise state your assumption briefly and continue.
- Use tools only when they contribute evidence. A screenshot that cannot show
  the defect is not worth taking; a build that was already failing is not worth
  rerunning without a change.

## Stage 1 — Understand

Classify the request before touching code. Exactly one primary type:

1. **New interface** — no existing UI to preserve.
2. **Existing improvement** — a working UI that needs to look or behave better.
3. **Focused component refinement** — one component, rest of the app is context.
4. **Responsive / accessibility fix** — a named defect class to remove.
5. **Design-system repair** — inconsistency, token drift, one-off styling.

Then gather only the context that changes decisions:

- What is the product, who uses it, and what is the page's one primary job?
- What is the most important action a visitor or user should take?
- For existing projects, read before editing: project structure, framework
  and routing, `package.json` or equivalent dependencies, global stylesheets,
  design tokens / theme / Tailwind config, and the reusable components near
  the target. Note the established spacing, radius, color, and type patterns.
  See `references/design-systems.md` for how to inventory a system.
- What content is real, and what must be written? Use realistic content that
  belongs to this product, never lorem ipsum or generic filler names.

## Stage 2 — Design direction and priorities

### New interface

Write a short design thesis before coding, in this form:

- **Audience & job:** who it is for, what the page must accomplish.
- **Personality:** 2–3 adjectives drawn from the product's world, not from a
  generic style menu ("precision instrument maker's catalogue", not "modern
  and clean").
- **Typography:** display and text typefaces and their roles, a type scale,
  line-height and measure rules. See `references/design-principles.md`.
- **Palette:** 4–6 named colors with hex values and the role of each
  (surface, ink, muted, accent, state). Check text contrast as you choose.
- **Layout concept:** one sentence plus, for a page, a quick ASCII wireframe
  of the composition and its alignment logic.
- **Motif:** the one memorable element. Spend boldness there; keep the rest
  disciplined.

Then self-check the thesis: if the same thesis would fit an unrelated product
with the nouns swapped, it is a default, not a direction. Revise the part that
is generic and note what changed.

### Existing interface

Write a shorter version — current identity (what to preserve), the specific
problems found below, and the smallest design moves that fix them inside the
current system.

### Prioritize (every mode except the most surgical)

Rank problems by user impact, and fix from the top:

1. Broken function, unreadable content, horizontal overflow, clipped UI.
2. Weak hierarchy — the primary action or content is not what the eye finds.
3. Layout, alignment, and spacing inconsistency.
4. Inconsistent components, tokens, or states.
5. Responsive failures at narrow and wide widths.
6. Accessibility fundamentals (focus, labels, contrast, touch targets).
7. Decorative refinement.

Keep the audit short and turn it into edits. A long report with no code
change is a failed run of this skill. If the scope is large, fix the top
items, say which remain, and stop — do not rewrite the whole application to
improve one screen.

## Stage 3 — Implement

- Make focused, coherent changes in the project's own conventions: its
  framework, component style, naming, and styling method (CSS, modules,
  Tailwind, styled components — whatever the repo already uses).
- Express repeated values as design tokens or reuse the existing token names.
  Do not introduce a second spacing scale, radius set, or palette alongside
  the existing one.
- Use semantic HTML first (`button`, `nav`, `main`, `label`, heading order)
  before reaching for ARIA; add ARIA only where semantics are insufficient.
- Every interactive element needs its states where relevant: default, hover,
  active, focus-visible, disabled, and for data UI also loading, empty,
  error, and success. Form fields validate and explain errors in place.
  See `references/interaction-states.md` for the full state set and the
  rules that make them real.
- Write real copy in the product's voice: name things by what the user
  understands, use active verbs on actions ("Save changes", not "Submit"),
  and keep an action's name identical from button to confirmation.
- Responsive by construction: fluid layouts, relative units, and content
  that reflows — then breakpoints where the design actually breaks, not a
  fixed device list. See `references/responsive-accessibility.md`.
- Respect `prefers-reduced-motion` whenever animation is present, and keep
  motion purposeful: motion should show what changed in response to an action.
- Add no dependency for something the platform or existing stack already does.

For a new build, deliver one complete, coherent experience — navigation,
content sections, states, and footer/end state that belong together — not a
hero section surrounded by stubs.

## Stage 4 — Inspect

Compare the result against the request and the Stage 2 direction.

**If browser or screenshot tooling is available:** run the app, view at least
one desktop viewport (~1280px wide) and one mobile viewport (~375px wide) —
more only if the request implies them. Look for overflow, clipping, awkward
spacing, weak hierarchy, misaligned baselines, inconsistent radii/shadows,
and text that wraps badly. Exercise the primary interaction and any form you
touched. Check the console for errors when the tooling permits.

**If no visual tooling is available:** re-read the rendered structure and CSS
statically, check widths and heights that can overflow, verify every asset
and link target exists, and run the project's build/lint/tests. Say plainly
in your report that visual verification was not performed.

Never describe an image you did not produce, or a viewport you did not open.

## Stage 5 — Refine

Fix what you verified is wrong, then repeat the relevant check once.

- Re-inspect the changed area only, not the whole page.
- Stop refining when the remaining issues are matters of taste you cannot
  verify — name them as open choices instead of churning.
- One restraint pass before finishing: remove one decorative element that
  does not serve the brief.

Use the checklist and rubric in `references/visual-quality-review.md` for
this stage. Scores support the review; they never replace looking, and they
are optional outside a redesign or improvement pass.

## Stage 6 — Verify

Run the strongest checks the project actually has, and record real results:

- Build or typecheck, if the project defines one.
- Existing tests that cover the touched area.
- Lint/format checks the project already uses.

Do not claim a check passed if it was skipped, not configured, or failed.
A failing pre-existing check is reported as pre-existing only if you verified
it fails without your change too.

## Stage 7 — Report

Report, briefly and honestly:

- **Changed:** files and what the change does, in user terms.
- **Design decisions:** the direction chosen and the one or two decisions
  that matter most, with the reason tied to this product.
- **Verified:** each check actually run and its result (build, tests, browser
  viewports, interactions exercised).
- **Not verified:** anything you could not check (no browser tooling, no test
  suite, untested device/browser) — stated explicitly, never implied away.
- **Left open:** remaining issues or choices for the user, if any.

Never claim perfect accessibility, cross-browser compatibility, or
production readiness without evidence that supports the claim.

## Reference files — read on demand

Read a reference only when its topic is actually in play; each one is
self-contained, so there is no need to load them all.

- `references/design-principles.md` — typography, color, layout, spacing,
  surfaces, and motion decisions for new designs; the generic-default traps
  to avoid and when each trap is actually the right choice.
- `references/design-systems.md` — inventorying an existing system, working
  inside it, token discipline, and repairing drift without a rewrite.
- `references/responsive-accessibility.md` — responsive construction rules
  and the accessibility fundamentals checklist (focus, labels, contrast,
  targets, reduced motion).
- `references/interaction-states.md` — the nine-state set for interactive
  elements, real form validation and submission behavior, and the empty,
  loading, error, and success states of data surfaces.
- `references/visual-quality-review.md` — the Stage 5 critique checklist and
  scoring rubric across ten quality dimensions.
