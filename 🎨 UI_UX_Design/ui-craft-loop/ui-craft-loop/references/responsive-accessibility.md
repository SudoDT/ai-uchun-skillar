# Responsive Behavior & Accessibility Fundamentals

Read this reference for responsive/accessibility fixes, and skim it during
Stage 4 (Inspect) of any task. It covers fundamentals an implementation must meet —
not a full WCAG audit, and meeting this list does not justify claiming
"fully accessible" or "WCAG compliant" in a report.

## Responsive construction

Build fluid first; add breakpoints where the design breaks.

- Layouts use flexible grids, `minmax()`, flex wrapping, and relative units
  (%, rem, fr, vw/clamp) instead of fixed pixel widths for containers.
- Nothing the user needs may require horizontal scrolling at 320px wide.
  Common overflow causes to hunt: fixed-width children, `100vw` including
  the scrollbar, non-wrapping flex rows of long words/URLs, wide tables
  (give them a scrollable wrapper or a stacked layout), absolutely
  positioned decorations, and images without `max-width: 100%`.
- Text scales with the user's settings: use rem/em for type and spacing so
  200% text zoom does not clip or overlap. Avoid fixed heights on text
  containers.
- Touch targets: interactive elements at least ~44×44 CSS px (WCAG 2.5.8
  minimum is 24×24; 44 is the practical target for primary controls), with
  enough spacing that adjacent targets are not fat-finger traps.
- Check at minimum a narrow phone width (~360–390px), a tablet width
  (~768px), and a desktop width (~1280px+). Also check one very wide screen
  for runaway line lengths and stretched media.
- Images and media: correct aspect handling (`aspect-ratio` or width/height
  attributes) so loading media does not shift layout; `srcset`/sizes or
  framework image components where the project already uses them.
- Navigation must remain fully usable at mobile widths — a collapsed menu
  that actually opens, closes, traps or releases focus sensibly, and is
  reachable by keyboard.

## Accessibility fundamentals

### Structure and semantics

- One logical heading order (h1 → h2 → h3) that matches the visual
  hierarchy; headings describe content, not styling shortcuts.
- Landmarks: `header`, `nav`, `main`, `footer` (or their ARIA equivalents
  only when native elements are impossible).
- Links look like links and go somewhere real; buttons do actions. Never a
  `div` with a click handler standing in for either.
- Every form control has a programmatic label (`label for`, `aria-label`, or
  `aria-labelledby`). Placeholder text is not a label.

### Keyboard and focus

- Everything interactive is reachable and operable by keyboard alone, in a
  logical tab order that follows the visual order.
- Focus is always visible: a `:focus-visible` style with sufficient contrast
  (an outline or ring that is not removed by a global `outline: none`).
- Modals and menus manage focus: focus moves in on open, is contained while
  open, and returns to the trigger on close. Escape closes dismissible UI.
- Skip link ("Skip to content") on pages with repeated navigation.

### Color and text

- Text contrast ≥ 4.5:1, large text (≥24px, or 19px bold) ≥ 3:1, essential
  icons and control boundaries ≥ 3:1 (WCAG AA).
- Never communicate by color alone: errors, required fields, selected
  states, and chart series also need text, icon, shape, or position cues.
- Placeholder text and disabled text still need to be readable if the user
  must understand them.

### Interaction states and forms

- Errors are announced and explained: the field is marked invalid
  (`aria-invalid`), the message is specific ("Enter a date after today",
  not "Invalid input"), associated via `aria-describedby`, and focus or a
  summary lets keyboard and screen-reader users find the problem.
- Loading states do not leave controls ambiguous: disable the submitting
  control, label the progress, and do not allow double submission.
- Status changes that matter (saved, added, failed) are perceivable without
  sight: live regions (`aria-live`) or focus movement, not color-only toasts.

### Motion

- `@media (prefers-reduced-motion: reduce)`: disable or minimize
  non-essential animation, parallax, autoplay, and smooth scrolling.
- No flashing content. Nothing blinks more than three times per second.

## Quick verification moves

- Tab through the page top to bottom with the keyboard only.
- Zoom to 200% and to a 320px-wide viewport; look for clipping and overlap.
- Turn images off mentally: does alt text (or an empty `alt=""` for pure
  decoration) keep the page understandable?
- Submit each form empty and with bad data; read the errors as a new user.
