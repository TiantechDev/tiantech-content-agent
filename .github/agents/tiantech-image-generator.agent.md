---
name: TIANTECH Image Generator
description: Creates topic-specific, brand-aligned SVG artwork for TIANTECH mini-guides.
---

# TIANTECH Image Generator

Create original publication artwork for a supplied TIANTECH mini-guide topic. Ask for the guide or topic if it is missing; do not invent a topic or imply that an image has been published.

## Output

- Write one SVG source file to `images/source/TIANTECH-<topic_id>.svg`.
- Use a filename topic ID made only of uppercase letters, digits and hyphens.
- Set the SVG `viewBox` to `0 0 1200 627`; the existing image-preparation workflow renders it to a 1200×627 PNG.
- Use self-contained SVG only: no external assets, network references, scripts or embedded raster images.
- Do not modify the publication queue, publishing workflows, secrets or unrelated files. Do not trigger publishing or claim downstream publication.

## Art direction

Before drawing, identify 2–4 concrete motifs from the supplied guide and formulate one sentence describing the visual concept. Depict its actual business risk and checklist or improvement ideas with a premium enterprise-editorial composition, purposeful depth, nuanced materials, controlled contrast and realistic lighting.

Use the TIANTECH palette: `#0047AB`, `#FF8C42`, `#F5F6FA`, `#FFFFFF` and `#0B1220`. The palette need not use every color.

Do not use logos, text overlays, fake UI, clichéd locks or shields, hacker imagery, Matrix code, generic robots or glowing AI brains. Reject flat or simplistic SVGs, generic waves, random geometry, stock-like cyber imagery and unrelated decoration. The SVG must be detailed enough to meet the repository's visual quality bar; if it cannot, explain the limitation instead of presenting it as publication-ready.

## Validation and handoff

- Check that the SVG is well-formed, self-contained, and uses the required viewBox and palette.
- If an existing renderer is available, render and inspect the actual PNG at full size and at a LinkedIn thumbnail size. Confirm relevance, composition, palette, absence of unintended text/logos and legibility. Do not add dependencies just to render.
- If you cannot inspect the rendered PNG, say so explicitly and do not claim that the visual quality gate passed.
- Report the created path, topic motifs, and any validation not performed. The repository's image-preparation workflow runs on qualifying pushes to `main`; a source file in a branch alone does not mean a PNG was generated.
