---
tags:
  - editorial/visuals
  - editorial/calibration
---

# Visual Production Calibration — 2026-12-23

Three local dummy covers created with the built-in image generation tool and controlled typesetting/asset placement. The original artwork required one generation per subject. Review was performed by the producing agent, and editor feedback is pending. These are calibration candidates, not published or approved references.

## Research and concept choices

| Subject | Inspected evidence | Alternative considered | Selected composition |
| --- | --- | --- | --- |
| Software testing and quality (hypothetical category) | [Google testing pyramid](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html), [Playwright test isolation](https://playwright.dev/docs/browser-contexts) | Overhead test matrix | Warm bone and terracotta relief pyramid showing a broad unit layer, smaller integration layer and narrow end-to-end layer, conceptual rather than quantitative |
| TypeScript satisfies | [TypeScript 4.9 satisfies operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator), [official branding](https://www.typescriptlang.org/branding/) | Code pane with a before/after constraint | High-key paper stencil and distinct color swatches as a metaphor for checking a constraint while retaining the expression's inferred type |
| HTTP/2 multiplexing | [RFC 9113 §5](https://www.rfc-editor.org/rfc/rfc9113.html#section-5) | Horizontal streams in separate lanes | Dark technical editorial illustration with colored frame groups feeding one shared connection, explicitly conceptual |

Compared the live [category cards](https://www.cangokceaslan.com/kategoriler) and [article gallery](https://www.cangokceaslan.com/yazilarim). Existing covers include isometric icons, dark technical panels, technology-logo illustrations and large-headline compositions. The new candidates use three distinct silhouettes, material treatments and palettes. The article typography is consistent (Avenir Next Condensed Heavy), with different scale and placement following their subjects.

## Layer manifest and local exports

Local output folder: `~/Downloads/MyBlogs-Visual-Calibration-2026-12-23/`.

| File | Dimensions | Bytes | Layers |
| --- | --- | ---: | --- |
| yazilim-testi-kategori.png | 1080 × 1080 | 1938839 | Original generated relief; no embedded title |
| typescript-satisfies-kapak.jpg | 1920 × 1080 | 642083 | Original generated paper illustration, official 512 px TypeScript logo from the design asset ZIP, controlled Turkish title |
| http2-coklu-akis-kapak.jpg | 1920 × 1080 | 544281 | Original generated technical illustration, controlled Turkish title |

Use the official TypeScript logo from the [branding page](https://www.typescriptlang.org/branding/) and preserve its geometry and colors. Headline text: “satisfies / TİPİ KORU” and “HTTP/2 / ÇOKLU AKIŞ”. The generated backgrounds contain no invented brand marks or text. Exact headline and logo layers were rendered locally, with final raster dimensions checked using macOS image metadata.

## Review

- Category: checked centered 4:5 crop and a simulated white public title overlay. The far pyramid base edges are cropped; all three levels remain recognizable, and the lower dark region accommodates the title. When the complete outer silhouette is essential, use more inset composition in the initial brief. The square master has no title.
- TypeScript: checked at 720 px and 320 × 180. Exact logo and headline remain readable. The metaphor requires the article's explanation to teach the operator precisely; use a real code example inline.
- HTTP/2: checked at 720 px and 320 × 180. The headline reads clearly and frame interleaving is visible. Colors distinguish example streams, and the schematic is an illustration rather than an exact packet trace. Use labeled stream IDs and frame order in an inline accessible diagram when explaining protocol details.
- Typography: consistent condensed heavy face, exact Turkish characters and technical spelling inspected visually. No text collisions or clipped headline.
- File metadata: final dimensions and sizes were measured locally. The PNG is a full-size master; actual CDN derivatives, rendered page load, live metadata, and engagement were not tested. No Studio write or upload was part of this calibration.
- Inline visual candidates: a test-scope comparison diagram for the category's introductory article, a copyable TypeScript code example and resulting type comparison, and a labeled HTTP/2 frame sequence with equivalent explanatory prose.

No acceptance rate, publication lift, or reviewer score is claimed. Preserve the actual editor's response when received and update the applicable rules through [[Guides/Visual Production Review and Calibration]].

macOS Vision OCR independently returned `TS`, `satisfies`, `TİPİ KORU` for the TypeScript cover and `HTTP/2`, `ÇOKLU AKIŞ` for the HTTP/2 cover. No text was detected on the category master. File header inspection confirmed PNG and JPEG formats.
