# Visual Quality Review

The Stage 5 (Refine) critique framework. Work through the checklist for the
surface you changed — not the whole product — and score with the rubric when
the task is a redesign or improvement pass. Scores organize the review; they
never replace looking at the result or running real checks.

For a surgical one-line fix, use the relevant section of the checklist
directly instead of running all ten dimensions.

## Checklist

### 1. Brief adherence & product relevance
- [ ] The design direction is traceable to this product and audience.
- [ ] The page's primary job and primary action are unmistakable.
- [ ] Content is realistic for this product (no lorem ipsum, no filler).

### 2. Distinctiveness & coherence
- [ ] No generic-default trap is present without a stated reason
      (see `design-principles.md`).
- [ ] One clear motif or memorable element; decoration beyond it is restrained.
- [ ] Every section belongs to the same visual identity.

### 3. Typography, spacing, alignment, hierarchy
- [ ] Type scale is consistent; hierarchy reads in the intended order.
- [ ] Spacing comes from one scale; no unexplained one-off gaps.
- [ ] Edges align; near-miss alignments are fixed.
- [ ] Body text measure and line-height are comfortable.

### 4. Usability & interaction clarity
- [ ] Interactive elements look interactive; non-interactive ones do not.
- [ ] Hover, active, focus-visible, and disabled states exist and read clearly.
- [ ] Loading, empty, error, and success states exist where data or forms
      are involved, and each tells the user what to do next.
- [ ] No fake interactions: every control does something real.

### 5. Responsive behavior
- [ ] No horizontal overflow or clipping at ~360px and ~320px widths.
- [ ] Layout holds at tablet and wide-desktop widths; line length is capped.
- [ ] Touch targets are comfortably sized and spaced on mobile.
- [ ] Navigation works fully at mobile widths.

### 6. Accessibility fundamentals
- [ ] Keyboard-only pass completed; focus visible everywhere.
- [ ] Semantic structure and labels are correct (see
      `responsive-accessibility.md`).
- [ ] Text and essential UI contrast meet WCAG AA floors.
- [ ] Reduced-motion preference is respected if animation exists.
- [ ] Errors are specific, associated with fields, and not color-only.

### 7. Component consistency & maintainability
- [ ] Existing components/tokens reused; no parallel one-off duplicates.
- [ ] New values joined the existing token scale rather than inventing one.
- [ ] Code style matches the surrounding project.

### 8. Performance & complexity
- [ ] No dependency added for something the platform already does.
- [ ] Images are appropriately sized/formatted; no layout-shifting media.
- [ ] Animation uses transform/opacity; no obvious jank sources introduced.

### 9. Functional correctness
- [ ] Links point to real destinations; no dead `#` placeholders left as
      finished work.
- [ ] Forms validate, submit, and report outcomes correctly.
- [ ] No previously working behavior was removed by the change.

### 10. Verification evidence
- [ ] Build/tests/lint that exist were run; results recorded accurately.
- [ ] Visual inspection actually performed (viewports listed), or its
      absence is stated in the report.
- [ ] Primary interaction exercised by hand or test, not assumed.

## Scoring rubric (optional, for redesign/improvement passes)

Score each dimension 0–3 after the checklist:

- **0 — Broken/absent:** harms users or fails the brief.
- **1 — Weak:** present but inconsistent or clearly below the project's bar.
- **2 — Solid:** meets the bar; a professional would ship it.
- **3 — Strong:** notably good; supports the design direction.

Dimensions: the ten checklist sections above. Total: /30.

How to use the total:

- Any 0 is a must-fix before reporting done, regardless of total.
- Below 20: another refine pass is expected.
- 20–26: shippable if remaining 1s are named in the report as left open.
- 27+: strong — but a high score never upgrades "not verified" into
  "verified". Evidence rules in Stage 6/7 still apply.

Do not score work you did not inspect. If visual inspection was impossible,
score only the dimensions assessable statically and mark the rest `n/a —
not visually verified`.
