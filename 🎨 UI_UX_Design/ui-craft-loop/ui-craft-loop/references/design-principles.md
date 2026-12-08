# Design Principles

Detailed guidance for Stage 2 (direction) and Stage 3 (implementation).
Read when creating a new interface or making substantial visual changes.
For work inside an existing design system, read `design-systems.md` first —
the existing system wins over anything here.

## Ground the design in the subject

Distinctive choices come from the product's own world: its industry,
materials, vocabulary, users, and the job the page does. A field-service
dispatch board, a children's reading app, and a law firm's intake page should
not be able to swap styles without anyone noticing. Before choosing anything,
name the product, the audience, and the page's primary job in one sentence
each. If you cannot, the brief is not understood yet.

## Typography

- Choose typefaces deliberately for this product. One family used well beats
  two used carelessly; if two, their roles must be clearly distinct
  (display vs. text, or text vs. data/mono).
- Define a scale before styling: a small set of sizes with a consistent ratio,
  distinct weights for hierarchy levels, and line-heights that loosen as size
  shrinks. Body text: 16px or larger, line-height roughly 1.5–1.7, measure
  (line length) under ~75 characters for Latin body text.
- Type is a design element, not a neutral container: size, weight, spacing,
  and case carry hierarchy. Do not rely on color alone to rank information.
- Defaults that signal an unconsidered design (avoid unless the brief makes
  them a real choice): accenting one random word of a headline in italic or a
  second color; tracked-out all-caps labels above every heading; oversized
  display type compensating for a weak layout.

## Color

- Build a small palette with named roles: page surface, raised surface, ink,
  muted ink, border, one accent, and state colors (success, warning, danger,
  info). 4–6 core colors is enough; more roles need more discipline, not more
  hues.
- Check contrast when choosing, not after: body text at least 4.5:1 against
  its background, large text and essential UI boundaries at least 3:1
  (WCAG AA). Muted text is the most common failure — muted is a role, not an
  excuse to go below the floor.
- Accent color does work: it marks the primary action and interactive
  affordance. If everything is accented, nothing is.
- Gradients, tinted neutrals, and dark themes are tools, not defaults. Use a
  gradient when it carries meaning (heat, depth, brand), not as decoration
  sprayed over a layout that has no other idea.

## Layout, spacing, rhythm

- Pick a spacing scale (for example 4/8-based) and use only its steps for
  padding, gaps, and margins. Inconsistent one-off values (13px here, 19px
  there) are the fastest way to make a page feel unmade.
- Alignment is structure: choose a grid or a clear alignment logic and let
  edges line up. Elements that almost align read as mistakes.
- Density is a decision: data-heavy professional tools want compact, calm
  density; marketing pages want air. Match density to how the page is used,
  and keep it consistent within a surface.
- Hierarchy through space and size first, boxes last. A section does not need
  a bordered, shadowed card to be a section; grouping and whitespace usually
  do the job with less noise.

## Surfaces, shape, depth

- Use one radius logic (sharp, slightly rounded, or fully rounded per element
  class) tied to the product's character — not one radius pasted onto every
  element regardless of size or hierarchy.
- Shadows and borders separate layers; use the lightest treatment that still
  reads. If every card has the same soft shadow, depth carries no information.
- Imagery and icons: prefer real, product-relevant visuals. One icon style,
  one stroke weight, consistent sizes. Decorative blobs, floating orbs, and
  stock-looking abstract art add nothing the layout is missing.

## Motion

- Motion answers an action: opening, expanding, saving, navigating. It shows
  what changed and where it went.
- Keep durations short (roughly 120–300ms for UI feedback), ease-out for
  entrances, and animate transform/opacity rather than layout properties.
- Orchestrate at most one non-triggered moment (for example a single load
  reveal). Scattered fade-ups on every section are a generated-design tell.
- Always honor `prefers-reduced-motion`: replace animation with instant state
  change or a gentle fade. See `responsive-accessibility.md`.

## Content and copy

- The content is the design. A page with real, specific content (a price, a
  lead time, a constraint, a name) is legible and hierarchical; the same
  layout filled with "Lorem ipsum" and "Some description text" cannot be
  designed at all, because hierarchy depends on what the content is.
- Write copy the way the product would say it. Use the vocabulary of the
  domain, not marketing filler. "Roasted Tuesday, shipped Friday" beats
  "Freshly roasted with care".
- Match length to meaning. Headings are short and specific, not poetic.
  Buttons name the action they perform ("Save changes"), and the same action
  keeps the same name everywhere — button, confirmation, and error.
- Number of items is a design decision: three real features beat six padded
  ones. If a section's content would look identical for any company, it is
  filler and should be cut or rewritten with specifics.

## Performance-aware styling

- Ship the layout first. A font swap that shifts text by 200ms of movement
  is worse than a slightly less distinctive typeface.
- Load one or two families, use `font-display: swap`, and set fallback
  metrics so text does not jump. Prefer system fonts when the design does
  not depend on a specific face.
- Images: size them to their rendered size, use modern formats, lazy-load
  below the fold, and always set dimensions so the layout does not shift.
- Animate `transform` and `opacity`. Animating width, height, top, or left
  forces layout on every frame.
- Keep CSS cost proportionate: avoid deep selectors, avoid animating large
  blurred or shadowed surfaces, and prefer a single transform for a
  hover effect over a stack of property changes.
- Respect `prefers-reduced-motion` (see `responsive-accessibility.md`), and
  never ship an animation that blocks the user's action while it runs.

## The generic-default traps

These patterns appear in generated UI regardless of subject. None is
forbidden; each is wrong when it is a reflex rather than a decision:

| Trap | Use it only when |
| --- | --- |
| Purple/blue gradient hero | The brand genuinely lives in that gradient |
| Glassmorphism cards everywhere | Layered translucency is the product's concept |
| Identical rounded card grid for all content | Content really is a uniform catalogue |
| Giant headline + tiny muted subtext hero | The headline itself is the product's message |
| Dark mode forced on every project | The audience/context favors it (tools, media, night use) |
| Decorative blobs, orbs, glow effects | They represent something real in the product |
| Numbered "01 / 02 / 03" markers | The content is genuinely a sequence or timeline |
| A pill badge above every heading | Badges carry real classification, not decoration |

Test: describe your design without naming the product. If the description
fits any SaaS landing page, start Stage 2 again with the subject's world.
