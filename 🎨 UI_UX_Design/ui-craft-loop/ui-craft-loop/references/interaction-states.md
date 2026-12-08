# Interaction States & Form Behavior

Read this reference when implementing anything interactive: buttons, links,
forms, tables, async data, menus, modals, and toasts. Read it before
declaring a surface "done" — a control without its states is unfinished
work, not a styling detail.

## The state set

Every interactive element needs the states that can actually occur for it.
Not every element needs all nine — a link has no loading state, a submit
button usually has no empty state — but the set below is the checklist to
ask against.

| State | What it must communicate | Typical treatment |
| --- | --- | --- |
| Default | what the control is and that it is available | base token values |
| Hover | it responds to the pointer | slightly stronger surface or border, ≤200ms |
| Active | it is being pressed | one step beyond hover, no layout shift |
| Focus-visible | where keyboard focus is | 2px ring with ≥3:1 contrast against both surface and adjacent colors |
| Disabled | it exists but is unavailable, and why | reduced contrast (still readable), `cursor: not-allowed`, `aria-disabled` or the `disabled` attribute |
| Loading | work is in progress | spinner or progress affordance + text, control disabled to prevent double submit |
| Empty | the collection has nothing in it yet | an explanation and a next action, not a blank area |
| Error | something failed, and what to do | specific message near the cause, not color alone |
| Success | the action completed | confirmation naming what happened, then a stable new state |

## Rules that decide real quality

- **Disabled is a last resort.** Prefer showing the control and explaining
  why it cannot be used ("Export is available after the first sync"), or
  intercepting the click and explaining the blocker. A greyed-out button
  with no reason is a dead end.
- **Do not remove focus outlines globally.** If the default ring clashes with
  the design, replace it with a `:focus-visible` ring that matches — never
  delete it.
- **Hover is not the only affordance.** Anything hoverable must also be
  discoverable by keyboard and by touch. Hover-only reveals are a defect on
  touch devices.
- **State changes must be perceivable without sight.** Pair color with
  text, an icon, or a shape change.
- **States live in one place.** Define them once per component — a variant
  map, a shared class, or a component API — not as ad-hoc overrides pasted
  onto individual pages.
- **Keep the box still.** Hover, focus, and active states should not change
  element size or position; animate color, opacity, transform, or shadow
  only. A button that grows on hover makes every click miss.

## Forms

Forms carry most of the failure modes. Minimum bar:

1. Every control has a programmatic label (`label for`, `aria-label`, or
   `aria-labelledby`). Placeholder text is not a label.
2. The submit control names the action ("Reserve a table", not "Submit").
3. Validation happens on blur for existing content and on submit; required
   fields are marked in the label, not only by an asterisk with no legend.
4. Errors are specific and actionable: "Enter a date after today", not
   "Invalid input".
5. Each error is programmatically associated with its field
   (`aria-invalid` + `aria-describedby`) and is announced (live region, or
   focus moved to a summary at the top of the form).
6. A field that fails validation keeps the user's input and the focus near
   the problem.
7. The submit button shows a loading state and cannot be double-submitted.
8. Success is confirmed: the form is replaced by, or accompanied by, a
   clear confirmation naming what happened.

## Data surfaces

- **Empty:** explain why it is empty and offer the action that fills it
  ("No orders yet — your first one will appear here").
- **Loading:** show the shape of the content that is coming (skeleton
  matching the real layout) rather than a spinner in the middle of the page
  when the layout is known.
- **Error:** say what failed and offer a retry. A permanently broken panel
  with no retry is worse than an honest inline message.
- **Partial data:** if only part of the view failed, show what succeeded
  and mark the rest.

## Menus, dialogs, and toasts

- Opening a menu or dialog moves focus into it; closing returns focus to
  the trigger. Escape closes anything dismissible. Tab order inside is
  logical.
- Background content is not focusable while a modal is open, and the modal
  is announced (dialog role, label, and — for a blocking confirmation —
  `aria-modal`).
- A toast announces the outcome (`role="status"` / `aria-live="polite"` for
  success, `role="alert"` for errors) and does not contain the only copy of
  an action the user needs. Toasts do not replace inline validation.

## Before you finish

Walk the surface you changed and confirm, for each control: default, hover,
focus-visible, disabled where applicable, and — for anything async — loading,
empty, error, and success. Exercise the primary action with valid and
invalid input. Note in your report which states you actually exercised.
