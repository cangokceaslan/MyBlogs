---
tags:
  - editorial/visuals
  - workflow/image-production
aliases:
  - Anti-AI-Slop
---

# Cover Visual Quality Rules

The user described version 04 of [[Guides/Examples/MCP Cover Example]] as still looking AI-generated. Apply this rule set to every cover, including candidates inspired by the supplied dark technical reference. Retain the typography and evidence requirements in [[Guides/Cover Typography and Technical Schematics]].

## Production method

Begin with the actual article and a short headline. Lay out the headline, schematic and background as distinct design layers on a 1920 × 1080 canvas. Prefer controlled typesetting with a real heavy condensed sans serif for the headline and a readable sans serif for labels. Prefer actual authorized screenshots, source-derived diagrams and hand-arranged geometric elements for the background. Use image generation selectively for imagery that benefits from it. If generated typography or technical geometry is inconsistent, assemble those elements with a controlled layout and verify the final raster export.

Use the user's visual reference for hierarchy, composition and contrast. Choose the background detail from the article's own subject and evidence. A dark graphite ground, white headline and warm accent can establish continuity while each cover has a distinctive subject, layout and technical detail.

## Reject these visual artifacts

| AI-generated artifact | Required design treatment |
| --- | --- |
| Random glowing networks, node clouds, floating particles, light trails or cyberpunk grids | Use a real graph or source-grounded relationship only when relevant. Keep connectors thin, precise and semantically clear. Use a quiet background with modest texture and contrast. |
| Neon outlines, excessive bloom, glow on every edge, lens flare, saturated gradients or glossy 3D | Use matte surfaces, restrained solid colors, crisp lines and subtle depth. Let typography and actual content establish emphasis. |
| Fake dashboard cards, meaningless placeholder bars, invented windows, unreadable pseudo-code, numbers or interface text | Use real screenshots with authorized content or construct a simplified schematic with exact labels. Omit filler elements and unverifiable metrics. |
| Generic stock imagery such as robot heads, glowing brains, circuit-board motifs, holograms, fictional devices or floating cubes | Use the actual software, system components, relevant objects or verified technical relationships from the article. |
| Identical decorative cards, arbitrary rounded rectangles, generic icons or repetitive symmetry | Use a deliberate visual hierarchy, grid and spacing. Choose shapes according to the actual content and vary layout when the topic warrants it. |
| Overcrowding, empty decoration, accidental overlap, awkward margins or excessive ornaments | Organize the cover around one takeaway. Remove any element that neither explains the topic nor supports meaningful visual hierarchy. |
| Scrambled text, inconsistent font weights, wobbly letters, distorted symbols or uneven baselines | Typeset the exact localized copy with consistent font metrics, spacing and alignment. Verify every Turkish or other language-specific character. |
| Misaligned columns, inconsistent corner radii, varied stroke weight, disconnected arrows or implausible shadows | Snap related elements to a coherent design grid and use consistent visual tokens; check connector endpoints and technical meaning. |

Avoid applying a single fashionable visual trope to the entire collection. The article title and relevant technical detail should make each cover recognizable.

## Generation and composition instructions

Use concrete art direction instead of relying on phrases such as futuristic, cinematic, hyper-detailed, or ultra-modern. Describe the actual subject, source-backed elements, layout, palette, and typography. For an image-generation prompt, include the applicable artifact exclusions explicitly:

> Clean human-designed editorial graphic; matte near-black or graphite surfaces; restrained warm accent; precise type and alignment; evidence-based technical elements. Avoid neon glow, random network lines and particles, meaningless placeholder UI, fictional hardware, pseudo-text, excessive shadows, generic AI motifs, stock decorations, arbitrary icons, and repeated visual filler. Use only the specified copy and verified schematic relationships.

Design the headline to remain immediately legible at card size. Preserve the article-specific diagram's essential connections and labels when typography overlaps background detail. Keep atmospheric background elements quieter than the text and schematic.

## Quality gate before handoff

Review the full-resolution export and a 320 × 180 thumbnail. Compare with the article, the user's preferred reference, and existing approved covers. Record pass or fail and material corrections in the visual brief.

- [ ] The cover reads like a deliberately designed technical publication at both scales.
- [ ] Exact title, localized characters, line breaks, baseline, spacing and contrast are correct.
- [ ] Every recognizable technical element is verified and relevant; charts and UI come from actual evidence.
- [ ] No meaningless placeholder UI, fabricated information, pseudo-text, decorative AI motifs or uncontrolled glow.
- [ ] Shapes, icons, strokes, spacing, connectors and lighting are coherent.
- [ ] The background supports the cover rather than competing with the headline.
- [ ] The output retains the required 1920 × 1080 dimensions and prompt-language copy.

Reject candidates with unresolved artifacts and fix or regenerate the affected layers before delivery. Keep rejected and accepted examples in the calibration history; user approval establishes a reusable direction.
