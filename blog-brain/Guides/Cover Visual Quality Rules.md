---
tags:
  - editorial/visuals
  - workflow/image-production
aliases:
  - Anti-AI-Slop
---

# Cover Visual Quality Rules

Apply [[Guides/Visual Production Review and Calibration]] for the actual artifact and repair checks. Article-specific copy and dimensions below apply to article covers; category covers use [[Guides/Category Cover Art Direction]].

The user described version 04 of [[Guides/Examples/MCP Cover Example]] as still looking AI-generated, then rejected version 05 after its visual complexity was reduced. Preserve the reference’s rich technical visual context and strong headline while removing synthetic artifacts. Treat a sparse text poster or bare flowchart as a failed cover. Apply this rule set to every cover, including candidates inspired by the supplied dark technical reference. Retain the typography and evidence requirements in [[Guides/Cover Typography and Technical Schematics]].

## Production method

Begin with the actual article and the completed [[Guides/Article Visual Research|visual research board]]. Select real relevant material before writing the prompt or laying out the cover. Then choose a short headline. Lay out the headline, schematic and background as distinct design layers on a 1920 × 1080 canvas. Prefer controlled typesetting with a real heavy condensed sans serif for the headline and a readable sans serif for labels. Prefer actual authorized screenshots, source-derived diagrams and hand-arranged geometric elements for the background. Use image generation selectively for imagery that benefits from it. If generated typography or technical geometry is inconsistent, assemble those elements with a controlled layout and verify the final raster export.

Use the user's visual reference for hierarchy, composition and contrast. Choose rich, article-specific background detail from the actual subject and evidence. Compose several relevant layers using real screenshots, accurately rendered technical visuals and meaningful supporting textures. The background should feel like a purposeful editorial montage with sufficient visual depth even when the headline is hidden. Use the topic’s own visual materials and choose appropriate colors, light or dark background and varied panel positioning and shapes. Maintain the approved bold condensed headline typography, coherent editorial hierarchy and alignment. Repetition of colors, props and layout is a defect when unrelated to the topic.

## Reject these visual artifacts

| AI-generated artifact | Required design treatment |
| --- | --- |
| Random glowing networks, unrelated node clouds, floating particles or cyberpunk grids | Use a verified graph or relevant technical network visualization when it serves the subject. Carefully controlled light and color accents can enrich an authentic diagram. Keep decorative effects subordinate to the main subject and title. |
| Excessive neon outlines, bloom on every edge, lens flare, generic gradients or plastic-looking 3D | Use lighting, color variation and depth selectively to distinguish meaningful layers. Keep details crisp and intentional; retain the warm reference accent and natural depth where useful. |
| Fake dashboard cards, meaningless placeholder bars, invented windows, unreadable pseudo-code, numbers or interface text | Prefer real authorized, legible screenshots or faithfully rendered source-grounded interface details. Combine those with an accurate schematic. Omit filler and unverifiable metrics. |
| Generic stock imagery such as robot heads, glowing brains, circuit-board motifs, holograms, fictional devices or floating cubes | Use the actual software, system components, relevant objects or verified technical relationships from the article. |
| Identical decorative cards, arbitrary rounded rectangles, generic icons or repetitive symmetry | Use a deliberate visual hierarchy, grid and spacing. Choose shapes according to the actual content and vary layout when the topic warrants it. |
| Overcrowding, sparse headline-only posters, empty decoration, accidental overlap, awkward margins or excessive ornaments | Balance a dense, meaningful technical background with an oversized foreground title. Use the reference’s layered composition, rather than replacing the background with empty space, grid lines or a basic flowchart. |
| Scrambled text, inconsistent font weights, wobbly letters, distorted symbols or uneven baselines | Typeset the exact localized copy with consistent font metrics, spacing and alignment. Verify every Turkish or other language-specific character. |
| Excessive text, multiple feature lists, repeated copy and dense explanatory panels | Preserve one dominant headline, an optional concise subtitle and a few essential labels. Move explanatory content to the article and let relevant visual material communicate the subject. |
| Misaligned columns, uneven margins, irregular gutters, mismatched baselines, tilted text, inconsistent panel padding, varied strokes or disconnected arrows | Snap related elements to a coherent design grid, establish shared alignment anchors and consistent spacing, and check connector endpoints. See [[Guides/Cover Typography and Technical Schematics#Text density and alignment]]. |

Avoid applying a single fashionable visual trope, palette, background scene or panel composition to the entire collection. Compare recent covers and record meaningful variation while keeping the typeface consistent. Apply [[Guides/Technology Icons and Brand Assets]] to every named technology and generic architectural symbol. The article title and relevant technical detail should make each cover recognizable.

## Generation and composition instructions

Use concrete art direction instead of relying on phrases such as futuristic, cinematic, hyper-detailed, or ultra-modern. Describe the actual subject, source-backed elements, layout, palette, and typography. For an image-generation prompt, include the applicable artifact exclusions explicitly:

> Rich editorial technical montage with precise typography, actual relevant technical screenshots or source-derived visualizations, credible layered detail and decisive focal hierarchy. Use controlled lighting and warm accents where appropriate. Preserve meaningful visual complexity. Exclude random network lines, excessive bloom, meaningless placeholder UI, fictional hardware, pseudo-text, generic AI motifs and repeated visual filler. Avoid reducing the reference to a text-only poster or bare flowchart.

Design the headline to remain immediately legible at card size. Preserve the article-specific diagram's essential connections and labels when typography overlaps background detail. Keep atmospheric background elements quieter than the text and schematic.

## Quality gate before handoff

Use [[Templates/Cover Quality Review]] to score the actual version and document full-size, thumbnail and actual publication-surface evidence. Review the full-resolution export and a 320 × 180 thumbnail. Compare background richness and the overall hierarchy to the user reference, not merely the absence of visual artifacts. Compare with the article, the user's preferred reference, and existing approved covers. Record pass or fail and material corrections in the visual brief.

- [ ] Research board contains inspected topic-specific materials and the composition uses their actual visual details.
- [ ] The cover reads like a deliberately designed technical publication at both scales. It has a distinctive editorial subject, not a mechanical assembly of presentation-style boxes. Apply [[Guides/Editorial Art Direction]].
- [ ] The title is dominant, while the background remains an interesting, coherent visual composition in its own right. A headline-only poster, bare grid or technically correct presentation-style diagram without a compelling editorial focal subject fails.
- [ ] Exact title, localized characters, line breaks, baseline, spacing and contrast are correct.
- [ ] Text density is controlled; a brief headline dominates, optional supporting copy adds meaning, and no unnecessary explanatory blocks or duplicate labels compete with it.
- [ ] Outer margins, column edges, baselines, panel padding, gutters, and spacing follow one deliberate grid. Important elements have adequate breathing room and no accidental overlap or clipping.
- [ ] Every recognizable technical element is verified and relevant; charts and UI come from actual evidence. A central named technology or product appears through its authentic official mark when editorial use is permitted. The logo is legible, exact and meaningfully integrated. Document any unavailable or restricted mark; never generate an approximation.
- [ ] Palette, dominant composition structure, focal subject treatment and framing visibly differ from recent covers. Compare the actual images; a recolored template or substituted logo fails. Headline typeface and editorial quality remain consistent.
- [ ] No meaningless placeholder UI, fabricated information, pseudo-text, decorative AI motifs or uncontrolled glow; purposeful depth, accent lighting and detail are preserved.
- [ ] Shapes, icons, strokes, spacing, connectors and lighting are coherent.
- [ ] The background supports the cover rather than competing with the headline.
- [ ] The output retains the required 1920 × 1080 dimensions and prompt-language copy.

Reject candidates with unresolved artifacts or inadequate aesthetic quality. Revise the underlying art direction when a diagram-only concept fails; fix or regenerate affected layers when the concept succeeds. Apply the separate aesthetic review in [[Templates/Cover Quality Review]]. Keep rejected and accepted examples in the calibration history; user approval establishes a reusable direction.
