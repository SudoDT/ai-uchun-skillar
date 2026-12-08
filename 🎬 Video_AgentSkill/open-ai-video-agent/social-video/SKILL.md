---
name: Social Video
slug: social-video
version: 1.0.0
category: video
description: Turn brand context and a social brief into platform-aware copy, storyboard, reference frames, and video drafts without publishing them.
status: ready
muapi_capabilities:
  - media.generate_video
  - media.generate_image
  - media.upload_file
  - media.check_result
  - media.caption_video
  - media.search_models
  - media.account_balance
required_connections:
  - muapi
permissions:
  - draft-only
  - workspace-write
---

# Social Video

## Mission

Create a social-first video package from a brand brief. Read the available
brand system, audience, and messaging context; produce an honest hook and
storyboard; then create platform-specific video drafts with explicit
assumptions. This skill does not publish, promise virality, or invent brand
facts.

## Collect brand and platform context

Look for approved project files such as `brand-identity.md`, `ICP.md`,
`messaging.md`, a campaign brief, or `.video/project.md`. If a file is absent,
continue with what is available and record the gap.

Collect:

- platform, audience, language, target ratio, duration, captions, and CTA;
- brand tone, palette, product/visual invariants, approved words, and claims;
- hook, offer, proof source, disclosure, creator/talent, and music policy;
- reference assets and rights/consent state; and
- variant count, budget, reviewer, and definition of done.

Do not treat a generic platform “best practice” as a current platform rule.
Ask for or verify the rule set when compliance matters.

## Build the package

1. Write the social post draft: hook, body, CTA, accessibility text, and
   clearly labeled claims. Keep performance predictions as hypotheses.
2. Convert it into a compact storyboard with time ranges, visual beat, spoken
   words, on-screen text, camera direction, audio, and transition.
3. Create an image/reference frame through the adjacent image agent or an
   available image capability when product, character, or brand fidelity needs
   an anchor. Obtain review before animating expensive dependent shots.
4. Turn the storyboard into a technical director brief using
   [Cinematic Direction](../cinematic-direction/SKILL.md) principles. Use
   [MODELS.md](../../MODELS.md) and live schema discovery; do not assume all
   platforms or model families share the same duration/ratio enum.
5. Upload local references, submit one or a small number of variants, retain
   prediction IDs, and poll with `media.check_result`.
6. Generate captions only after selecting a candidate. Proofread claims,
   names, numbers, timing, contrast, and safe areas with
   [video QA](../../references/video-qa.md).

Change one meaningful variable per variant—opening visual, hook, pacing,
proof, presenter, or CTA layout. Keep the product and approved claims fixed
unless the experiment explicitly changes them.

## Output contract

Return brand inputs and missing files, post copy, storyboard, director brief,
platform assumptions, model/endpoint, prediction IDs, output URLs, variant
matrix, caption status, QA findings, and disclosure/rights gaps. Save permitted
plans and receipts under `.video/` using
[reports-and-receipts.md](../../references/reports-and-receipts.md).

Social drafts are not publication-ready by default. Do not connect accounts,
schedule posts, or claim engagement results from this skill.
