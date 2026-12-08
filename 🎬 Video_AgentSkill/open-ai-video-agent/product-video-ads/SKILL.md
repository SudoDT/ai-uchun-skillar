---
name: Product Video Ads
slug: product-video-ads
version: 1.0.0
category: video
description: Produce product-led video ad concepts and variants while preserving approved product details, claims, and platform constraints.
status: ready
muapi_capabilities:
  - media.generate_video
  - media.edit_video
  - media.generate_image
  - media.upload_file
  - media.check_result
  - media.search_models
  - media.account_balance
required_connections:
  - muapi
permissions:
  - draft-only
  - workspace-write
---

# Product Video Ads

## Mission

Turn an approved product brief into reviewable video-ad variants. Protect the
product's geometry, packaging, label text, color, usage mechanics, and approved
claims while leaving room for camera, set, pacing, and art-direction choices.
This skill creates creative drafts; it does not make legal claims or launch a
campaign.

## Required inputs

- product/SKU identity, hero features, approved claims, and prohibited claims;
- authorized product images or videos, angles, dimensions, and packaging
  invariants;
- audience, offer, CTA, language, platform, duration, ratio, and caption needs;
- brand guide, visual tone, creator/presenter requirements, and music policy;
- desired variants, budget, review owner, and definition of done; and
- rights state for product, logo, talent, location, music, and supplied assets.

Never fill a missing benefit, price, testimonial, certification, or comparison
with plausible marketing copy. Mark it as `unapproved` and ask for the source.

## Phase 1: lock the product

Create a product preservation block:

```text
product_id / SKU:
approved reference roles:
must preserve: silhouette, proportions, materials, colors, labels, logo,
                 controls, ports, included parts, and orientation:
approved claims and exact wording:
prohibited or unverified claims:
allowed transformations: set, lighting, camera, motion, background:
rights / review owner:
```

Use one or more clear references and record their roles. If packaging text or
small label detail is essential, plan a composited text/packaging review rather
than trusting an unverified generated render.

## Phase 2: develop the hero

1. Normalize the ad into hook, product reveal, proof/demo, benefit, and CTA
   beats. Keep the actual claim source beside each beat.
2. If no adequate product reference exists, use the adjacent image agent or an
   available `media.generate_image` workflow to propose a still. Obtain review
   before animating it; do not silently replace a supplied product.
3. Choose an I2V or reference-capable video schema from
   [MODELS.md](../../MODELS.md) when product fidelity matters. Resolve its
   live fields through [muapi-video-tools.md](../../references/muapi-video-tools.md).
4. Generate the hero shot first. Review silhouette, label, scale, hand/product
   interaction, reflections, and motion before making variants.

Keep the product preservation block separate from style instructions. Prompt
for observable camera and action; do not rely on a model to infer the product
from a brand name alone.

## Phase 3: variants and delivery

Generate controlled variants by changing one meaningful factor at a time:
hook, setting, opening camera move, presenter treatment, proof beat, or CTA
layout. Keep the approved product parent fixed when making downstream edits.
Use [Video QA](../../references/video-qa.md) for product fidelity, claims,
temporal stability, text, audio, caption, and framing checks.

Create platform crops or captions only after selecting the hero. State whether
audio is native, supplied, separately voiced, or silent. If narration is
needed, hand off to the voice agent or use an explicitly available speech
capability; do not invent a voice authorization.

## Output contract

Return a variant table with hook, product reference roles, model/endpoint,
prediction ID, output URL, status, exact claim source, audio treatment, ratio,
QA findings, and parent asset. Include unapproved claims, failed jobs, and
remaining legal/brand review. Save manifests and receipts under `.video/` only
when permitted, following [reports-and-receipts.md](../../references/reports-and-receipts.md).

No output is a legal, performance, or platform-compliance guarantee. Do not
publish or launch spend from this skill.
