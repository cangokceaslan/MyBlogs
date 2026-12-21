---
tags:
  - editorial/visuals
  - workflow/image-production
---

# Visual Design System

Use this shared system for the visual identity of MyBlogs. The user approved the visual direction of [[Guides/Examples/View Transitions Cover Example]] on 2026-12-21. It is the primary visual reference. The earlier user-supplied dark, oversized-title thumbnail remains a supplementary art-direction reference. Follow [[Guides/Article Visual Research]] before choosing materials and [[Guides/Cover Visual Quality Rules]] for final review.

## Design tokens and layout

| Element | Default |
| --- | --- |
| Canvas | 1920 × 1080 px, 16:9 |
| Safe area | Start with 8% outer margins (154 px horizontally, 86 px vertically); increase where crop or copy requires it. Nonessential background can bleed. |
| Grid | 12 columns, 24 px base gutter, with a shared top/bottom alignment and consistent spacing increments of 8 px |
| Headline | Heavy condensed sans serif, preferably a real typeset face such as Barlow Condensed ExtraBold or Archivo Black when available. One or two lines; choose font size optically for the available width. |
| Supporting typography | Readable sans serif such as Inter or Source Sans 3; one secondary size and a small label size only where needed. Technical tokens use a legible mono face. |
| Default ground | Graphite or near-black (#101113 to #1D1B1A), with restrained texture or meaningful photographic detail |
| Primary text | Warm white (#F7F5F2) |
| Accent | Coral (#F16B52) for the approved direction; choose one topic-relevant alternative (for example violet for CSS or green for Node.js) when it improves recognition. |
| Lines and panels | Consistent restrained strokes, restrained corner treatment, contrast separated from the headline, precise anchors and endpoints |
| Readability | Headline remains immediately readable at 320 × 180; supporting labels are secondary and essential to the visual story. |

Tokens are starting points for building consistent covers. Adapt to the topic and verify actual pixel geometry, spacing and optical balance. Do not distort a font or use font size alone to force copy into the layout. If the headline is too long, shorten it without changing the promise.

## Composition recipes by article intent

| Article type or area | Background and schematic | Suggested composition |
| --- | --- | --- |
| Frontend, UI and CSS | Real interface, original rendered component or source-derived before/after | Paired aligned panels showing a visible behavior; reserve the bottom or middle area for the headline. |
| Backend, APIs and databases | Actual request/response, compact trace, source-derived architecture or relevant real code excerpt | A meaningful flow between two or three entities behind the headline; avoid decorative terminal windows. |
| AI and agents | Verified tool, context or model relationships; actual product UI where useful | Show the specific relationship with restrained technical layers; avoid generic glowing brains and unrelated network clouds. |
| DevOps and infrastructure | Real deployment stages, architecture, environment or observed operational state | A small pipeline or topology with meaningful visual hierarchy, no invented status or metrics. |
| Architecture and system design | Grounded components, dependencies and decision constraints | Layered cause-and-effect or architecture diagram with labels outside the title block. |
| Release and comparison | Actual before/after behavior or one changed feature | Use one representative mechanism; place detailed changelogs, version lists and comparison tables in the article. |

Choose the recipe from the takeaway and inspected materials. Vary arrangement, subject imagery and accent without losing the approved strong typography, coherent alignment, real technical meaning and intentional visual depth.

## Layered production recipe

1. Prepare the source board in [[Templates/Visual Brief]] and choose the article's one visual takeaway.
2. Choose an approved reference and a composition recipe. Set up the safe area and alignment anchors on the 1920 × 1080 canvas.
3. Assemble independent layers in order: background atmosphere, actual material or original subject illustration, evidence-based schematic, headline and optional essential labels, and contrast/readability adjustment.
4. Prefer image generation for the illustration or photographic layer. Use actual captures or controlled drawing/layout for exact code, diagrams, screenshots and typography. If a generator produces the whole composition, inspect each layer; rebuild the defective layer rather than reprompting everything when feasible.
5. Save versioned exports and record editable source or layer description when available. Keep the article, source board, candidate decisions and preview record connected.
6. Apply [[Templates/Cover Quality Review]] and the actual publishing-surface checks before approval.

See [[Guides/Visual Reference Library]] for approved and rejected directions.
