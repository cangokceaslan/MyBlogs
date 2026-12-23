---
tags:
  - editorial/visuals
  - workflow/image-production
---

# Visual Design System

Use [[Guides/Visual Production Review and Calibration]] for the mandatory concept comparison and production review.

Use this shared system for the visual identity of MyBlogs. The user approved the visual direction of [[Guides/Examples/View Transitions Cover Example]] on 2026-12-21. It is an approved quality and editorial-art-direction reference, not a mandatory color palette or layout. The earlier user-supplied dark, oversized-title thumbnail remains a supplementary art-direction reference. Follow [[Guides/Article Visual Research]] before choosing materials, [[Guides/Editorial Art Direction]] to select a compelling editorial concept and [[Guides/Cover Visual Quality Rules]] for final review. Learn transferable principles from the inspected Vercel, Linear and Stripe examples in [[Research/Editorial Design Benchmarks]].

## Design tokens and layout

| Element | Default |
| --- | --- |
| Canvas | 1920 × 1080 px, 16:9 |
| Safe area | Start with 8% outer margins (154 px horizontally, 86 px vertically); increase where crop or copy requires it. Nonessential background can bleed. |
| Grid | 12 columns, 24 px base gutter, with a shared top/bottom alignment and consistent spacing increments of 8 px |
| Headline | Keep the approved heavy condensed sans-serif typography consistent across the collection. Use one verified face such as Barlow Condensed ExtraBold or Archivo Black when available, and preserve the chosen family, weight and condensed character between covers. Adjust size and line breaks to the copy and position the headline according to the chosen composition; avoid arbitrary font changes. |
| Supporting typography | Readable sans serif such as Inter or Source Sans 3; one secondary size and a small label size only where needed. Technical tokens use a legible mono face. |
| Ground | Select dark, light, neutral, or topic-relevant color according to the material. Use restrained texture, authentic image crops or meaningful detail. |
| Primary text | Select an appropriately contrasting light or dark ink for the chosen background. |
| Accent | Select one or two compatible topic-specific colors from source materials or brand guidance. Coral, violet, blue, teal, green, amber, monochrome and other suitable palettes are available. Preserve official brand asset colors. |
| Lines and panels | Consistent restrained strokes, restrained corner treatment, contrast separated from the headline, precise anchors and endpoints |
| Readability | Headline remains immediately readable at 320 × 180; supporting labels are secondary and essential to the visual story. |

Tokens are starting points for building consistent covers. Adapt to the topic and verify actual pixel geometry, spacing and optical balance. Do not distort a font or use font size alone to force copy into the layout. If the headline is too long, shorten it without changing the promise.

## Composition recipes by article intent

| Article type or area | Background and schematic | Suggested composition |
| --- | --- | --- |
| Frontend, UI and CSS | Real interface, original rendered component or source-derived before/after | Paired aligned panels showing a visible behavior; reserve the bottom or middle area for the headline. |
| Backend, APIs and databases | Actual request/response, compact trace, verified technical visual or relevant real code excerpt | Use a distinctive editorial subject or one visually integrated relationship. Move full trees, traces or architecture to the body where needed. |
| AI and agents | Verified tool, context or model relationships; actual product UI where useful | Show the specific relationship with restrained technical layers; avoid generic glowing brains and unrelated network clouds. |
| DevOps and infrastructure | Actual deployment stages, architecture, environments or observed operational state | Show the central change through a compelling comparison or visual relationship. Integrate a small focused pipeline or topology if useful, avoiding generic rack imagery and prominent slide-like boxes. |
| Architecture and system design | Grounded components, dependencies and decision constraints | Layered cause-and-effect or architecture diagram with labels outside the title block. |
| Release and comparison | Actual before/after behavior or one changed feature | Use one representative mechanism; place detailed changelogs, version lists and comparison tables in the article. |

Choose the recipe from the takeaway and inspected materials. Preserve editorial quality, coherent alignment, readable dominant headline, real technical meaning and intentional visual depth across the family.

## Vary art direction deliberately

- Choose a topic-specific palette from real researched materials or the article's visual concept. A dark background and coral headline are options, never a default forced on every topic. Light paper, muted neutral, cool technical tones, vivid brand accents or monochrome can all work.
- Choose the composition that best communicates the subject: asymmetric text-and-image split, headline above a wide visual, central focal illustration with type on one side, full-bleed screenshot crop with a clear text region, storyboard, layered architecture, or centered poster. Make substantial, intentional changes to headline position, visual structure, panel arrangement, focal scale, shape, perspective and framing as the topic warrants. Keep the strong typographic identity, overall visual hierarchy, shared grid and safe margins recognizable.
- Before generation, inspect the current category-cover collection or the most recent article covers, including any adjacent articles on the same subject. Sketch at least two materially different concepts using the researched subject. Compare their focal silhouette, composition geometry, viewpoint, visual medium, background, palette and headline placement; select a concept whose structure is visibly distinct from the recent collection.
- Treat a recolor, different logo, changed headline or small panel movement on the same underlying scene as insufficient variation. Change the dominant arrangement and at least two other meaningful visual attributes where the topic allows. Explore full-bleed editorial photography, close-up material studies, asymmetric editorial crops, layered diagrammatic artwork, top-down or sectional views, narrative sequences, contrast-based comparisons and expansive single-subject compositions. The source material determines the visual form.
- Article and category covers share the same standard of polish and intentional arrangement. Category covers use the square composition and crop rules in [[Guides/Category Cover Art Direction]]; article covers use the 16:9 headline-led system. Retain the approved article headline font, weight, accessible contrast and clean alignment while allowing major compositional and color changes. A deliberate article series may share a structure when that choice serves a recognizable sequence.
- Use approved samples as quality references. Specify which qualities carry forward (for example typography scale, visual alignment and restrained detail). Exclude the reference’s literal props, backdrop, colors and exact same composition unless relevant to the new article; retain consistent headline typography. The previous generated cover is not a mandatory image-generator reference.
- Record the selected palette, composition, medium, technical asset sources and rationale in [[Templates/Visual Brief]]. Generate meaningfully different compositions for alternatives; each candidate should still serve the same takeaway.

## Real technology assets

Use [[Guides/Technology Icons and Brand Assets]] for actual product logos, database symbols and architecture icons. Include the verified recognizable official mark in an article cover when a named technology or product is central to its topic, provided the brand permits editorial use. Place verified original assets as independent layers with consistent sizing and alignment. Avoid generated replicas, improvised pseudo-logos or physical object renditions of software symbols.

## Layered production recipe

1. Prepare the source board in [[Templates/Visual Brief]], choose the article's visual takeaway and formulate a standalone editorial hero concept with [[Guides/Editorial Art Direction]].
2. Choose an approved quality reference and a topic-specific composition, palette and icon approach. Compare recent covers for unwanted repetition. Set up the safe area and alignment anchors on the 1920 × 1080 canvas.
3. Assemble independent layers in order: background atmosphere, actual material or original subject illustration, evidence-based schematic, headline and optional essential labels, and contrast/readability adjustment.
4. Prefer image generation for the illustration or photographic layer. Use actual captures or controlled drawing/layout for exact code, diagrams, screenshots and typography. If a generator produces the whole composition, inspect each layer; rebuild the defective layer rather than reprompting everything when feasible.
5. Save versioned exports and record editable source or layer description when available. Keep the article, source board, candidate decisions and preview record connected.
6. Apply [[Templates/Cover Quality Review]], including both mechanical/technical checks and the independent aesthetic gate, before publication-surface review and human approval.

See [[Guides/Visual Reference Library]] for approved and rejected directions.
