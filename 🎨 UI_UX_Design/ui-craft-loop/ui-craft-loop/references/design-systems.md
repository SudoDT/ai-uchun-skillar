# Working Inside a Design System

Read this reference for existing-improvement, component-refinement, and
design-system-repair work — any time the project already has a visual
identity. The rule that governs everything here: **improve the interface
within its system; do not invent a competing one.**

## Inventory before editing

Spend the first pass reading, not writing. Record what exists:

1. **Stack:** framework, router, styling method (CSS files, CSS modules,
   Tailwind, CSS-in-JS, a component library), and how components are usually
   written (naming, file layout, props style).
2. **Tokens:** CSS variables, theme files, Tailwind config, or a tokens
   package. List the actual token names and values for color, spacing,
   radius, shadow, and type. If values are hard-coded everywhere instead,
   that absence is itself a finding — note it, do not silently fix the whole
   codebase.
3. **Components:** the shared components near your target (buttons, inputs,
   cards, layout shells). Note their variants and states.
4. **Brand facts:** logo, brand colors actually in use, typefaces loaded,
   voice of existing copy. Screenshots or running pages beat guesses.
5. **Working behavior:** what the current UI does — routes, form flows,
   data states. Your change must not silently drop any of it.

## Rules for changes inside a system

- **Reuse first.** If a shared component or token covers the need, use it,
  even if you would have designed it differently from scratch.
- **Extend, don't fork.** A missing variant is added to the existing
  component in its existing style — not copied into a new, slightly different
  component in the page you are editing.
- **One scale each.** Never introduce a second spacing scale, radius set,
  shadow set, or palette next to the existing one. New values join the
  existing scale at a sensible step.
- **Local fix, local scope.** A page-level problem gets a page-level fix.
  Changing a global token to fix one screen is a system-wide decision: do it
  only when the drift itself is the bug, and say so in the report.
- **Match the neighborhood.** Code style, class naming, and file placement of
  your change should be indistinguishable from the surrounding code.

## Repairing drift

Drift looks like: the same button in four shades, three card paddings,
one-off hex values, a component re-implemented per page. Repair in this
order:

1. Pick the canonical value from the system itself — the token, or the
   most-used variant when no token exists. Majority usage and token files
   outrank personal taste.
2. Replace the one-off usages in the surface you were asked to fix.
3. Report remaining drift outside your scope as a listed follow-up with file
   locations, instead of expanding the change unasked.

## When there is no system

Small or young projects often have styles but no system. Then:

- Extract the de-facto system from the most polished, most representative
  screen: its colors, spacing steps, radius, and type choices become your
  working tokens for this task.
- Introduce tokens only where your change touches the code; a full token
  migration is a separate, explicitly-scoped task.
- Keep the result coherent enough that the next change has something to
  follow: consistent values in the files you touched, named sensibly.

## Extending a system without forking it

New needs are normal; a parallel copy of a component is not.

- **Find the nearest existing pattern.** Before writing a new button variant,
  a new card, or a new input, look for the component that already solves the
  problem. Add a variant to it rather than creating a look-alike nearby.
- **Variants belong to the component.** A new state or size is a new `variant`
  value on the existing component, following the existing prop-naming and
  variant conventions.
- **Tokens join the scale.** A new value is chosen from the existing scale
  (spacing step, radius step, palette role). If the scale genuinely lacks a
  step, add the step once, at the shared level, and use it everywhere.
- **Check the blast radius.** A change to a shared component affects every
  consumer. Either the change is backwards-compatible, or you scope the
  change to the surface that needs it and list the wider migration as a
  follow-up.
- **A shared component that is genuinely wrong is a system decision.** Fixing
  it means changing every page that uses it. Say that out loud, do it
  deliberately, and confirm the affected surfaces still work.

## What never to do

- Replace the whole application, framework, or styling method to improve
  one screen.
- Restyle global elements (body, headings, links) as a side effect of a
  component fix.
- Rename or move shared components while "improving" them, breaking imports
  you were not asked to touch.
- Remove a state (loading, error, empty) because the redesign forgot it.
