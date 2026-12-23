---
tags:
  - editorial/visuals
  - workflow/image-production
aliases:
  - Article Image Production
  - Makale Görsel Sistemi
---

# Article Image System

Follow the mandatory [[Guides/Visual Production Review and Calibration]] for art direction, collection comparison, layer assembly, actual file evaluation, repair and calibration.

Category covers follow [[Guides/Category Cover Art Direction]], including their own dimensions, crop, typography and acceptance criteria.


Use this production system for every new article cover, existing-cover replacement, and useful inline image in MyBlogs. Begin with [[Guides/Visual Design System]], the approved [[Guides/Visual Reference Library]], and the article-specific research board. It establishes repeatable art direction and a verifiable handoff for the **Blog Yazısı ve Görsel Hazırlama** and **Makale Görseli Değiştirme** workflows.

> [!important] Before creating an image
> Read the article's current title, subtitle, body and target reader. An image brief must express an actual idea from the article. Complete [[Guides/Article Visual Research]] and record inspected topic-specific visual materials before any generation or composition. For an existing article, confirm its Studio record and current cover through a read-only lookup. Keep content changes, media replacement and publication as separately reviewed actions.

## 1. Identify the image's job

Record the article's topic and central takeaway in one sentence. Choose an editorial cover for recognition and interest, an explanatory illustration for a mental model, or a technical visual for an exact relationship or observed result.

| Article type | Primary cover subject | Useful inline visual |
| --- | --- | --- |
| Tutorial or implementation | A schematic of the actual implementation or deployment steps | A tested screenshot or step diagram |
| Architecture or system design | Two or three components and an identifiable relationship | An evidence-based architecture or sequence diagram |
| Concept or explanation | A grounded conceptual schematic of the technical mechanism | A simplified explanatory diagram |
| Comparison or performance | The meaningful contrast or constraint | A table or chart with verified values |
| Case study | The product, outcome or actual decision being discussed | A verified before/after state or result |

Use one decisive subject per cover. If the article has several unrelated sections, make the cover express their shared goal and make additional visuals only where they improve comprehension.

## 2. Default MyBlogs art direction

Build a consistent family of technical editorial images while allowing each topic its own subject.

- Follow the approved visual direction in [[Guides/Examples/View Transitions Cover Example]] and choose the best topic recipe in [[Guides/Visual Design System]]. Use a typography-led editorial composition with a compelling article-specific focal subject and a polished concise technical schematic when helpful. Apply [[Guides/Editorial Art Direction]] before writing the generation prompt. The headline is the dominant element. Use purposeful vector-like shapes, precise spacing, restrained depth and a consistent visual language. Physical objects must be directly relevant to the article.
- Choose a topic-specific palette and background from inspected visual materials. Dark, light, neutral and colorful editorial compositions are all valid. Keep saturation, contrast and depth controlled across the collection.
- Give the headline the strongest contrast and largest visual weight. Keep the established bold condensed font consistent, while deliberately changing title placement, shapes, focal geometry, composition, perspective and framing according to the topic. Integrate a coherent supporting schematic, actual relevant screenshots or evidence-based technical panels around it. Preserve the user reference’s layered detail and visual richness. Keep essential labels and connectors visible. Follow the user-reference art direction in [[Guides/Cover Typography and Technical Schematics#Reference-driven art direction]].
- Represent real entities, mechanisms and relationships from the article with an evidence-grounded editorial subject or concise visual schematic. Avoid invented hardware, fictional interfaces, generic AI motifs, random code, arbitrary icons and unsupported connections. Avoid sparse slide-like boxes with arrows as the complete cover design.
- Every blog cover must include a short article-specific title or summary in the user’s resolved output language. Use the title as the primary text and an optional concise subtitle when it clarifies the takeaway. Keep the same essential information in the article HTML. Use a verified screenshot for genuine interface evidence, and diagrams built from evidence for exact architecture.
- Review the current article collection before creating or replacing a cover. Compare the latest covers and similar topics. Develop materially different composition concepts before generation and choose a distinct visual structure, subject treatment, palette and framing. Follow [[Guides/Visual Design System#Vary art direction deliberately]] and document differences from recent covers.
- When a named technology or product is central to the article, include its authentic, permissible official logo in a clear and intentionally integrated part of the cover. A TypeScript article should visibly incorporate the original TypeScript mark, for example beside the headline, in a relevant diagram or within a correctly proportioned source-derived composition. Keep its authentic shape and colors and do not turn the cover into a logo collage. Follow [[Guides/Technology Icons and Brand Assets]] for source verification, placement and exceptions.

Apply [[Guides/Cover Typography and Technical Schematics]] and [[Guides/Cover Visual Quality Rules]] as the detailed design and mandatory artifact review rule sets. The article’s subject and verified evidence determine the exact imagery.

## 3. Compose for the real surfaces

The Studio article card uses a 16:9 cover with object-fit cover. The article body and share preview have their own display behavior. See [[Research/Studio Search Metadata#Share preview image|the verified cover mapping]].

| Item | MyBlogs production default |
| --- | --- |
| Cover master | Exactly 1920 × 1080 px, landscape 16:9 |
| Critical image content | Keep the subject and all title/summary text within the central 80% of the frame, with generous margins. Avoid small details near edges. |
| Cover delivery | WebP for an optimized illustration or photo where suitable; JPEG when it better preserves the appearance. Aim for a clean export around 250–500 KB when feasible. |
| Inline diagram or screenshot | Size according to the reader's task. Use PNG for sharp labels or evidence, WebP where compression preserves the necessary detail. |
| Mobile review | Check the subject at small card size, a narrow article viewport and a separate share-preview crop. |
| File names | `<article-path>-cover-v01.webp`, `<article-path>-diagram-01-v01.png` |

The 1920 × 1080 cover size is a required MyBlogs editorial standard. Request it during generation and verify the final exported pixel dimensions; resize a near-16:9 master when necessary and inspect the resulting crop and text. File-size targets are editorial choices. Check the current Studio upload constraints and actual rendered crop before saving. Preserve the master on an authorized writable Source. Maintain versions by increasing the suffix; keep a previously published asset available until its replacement is approved and verified.

## 4. Prepare a generation-ready brief

Copy [[Templates/Visual Brief]] and populate the following fields with article-specific details.

| Field | Required information |
| --- | --- |
| Article | Exact title, path or verified Studio record ID, target language |
| Takeaway | One reader outcome grounded in the article |
| Image job | Cover, inline explanatory image, or technical evidence |
| Key subject | Concrete subject and visual action or relationship |
| Composition | Framing, focal point, scale, perspective, safe crop |
| Art direction | Medium, material texture, dominant palette, accent and lighting |
| Cover copy | Exact article-language title or concise summary, optional subtitle, typography, contrast and text placement |
| Accuracy | Technical details that must be correct and details to exclude |
| References | Reviewed visual research board with inspected topic-specific materials, source locations, roles, fit, restrictions and attribution |
| Output | Intended format, dimensions, file name, alt text or caption |

### Reusable image-generation prompt

Fill in the placeholders from the article and brief. Internal image-generation instructions may be in English. All visible cover copy and schematic labels must use the resolved user output language, with correct spelling and characters. Use a clear typeface, strong contrast, deliberate hierarchy and ample text-safe space. Review spelling and mobile legibility before export. Technical labels, when needed, should be added deliberately in a controlled editing step.

```text
Create an original editorial illustration for a technical blog article.

Article topic: [specific topic]
Reader takeaway: [one sentence grounded in the article]
Image assignment: [cover or inline explanation]
Subject: [one specific central object or meaningful relationship]
Scene and composition: [topic-specific layout, substantial variation in focal structure, title placement, panel shape, perspective, medium and framing, visible schematic, grid and safe margins; compare recent covers]
Research materials: [inspected topic-specific screenshots, diagrams, product assets and source links; exact references to use and their roles]
Editorial concept: [one visually compelling hero subject and how the title integrates; why it appeals even without text]
Schematic if useful: [minimal cover relationship, verified nodes and connectors; move detailed explanatory diagrams into the article]
Visual direction: [topic-specific palette and background, consistent approved condensed headline type, deliberate layout variation and grounded schematic; avoid copying literal props from the reference]
Technology assets: [mandatory original verified mark for the central named technology where editorial use is permitted; exact placement, source URLs and permitted use; compose exact logos, screenshots or licensed semantic symbols as separate layers]
Cover copy: [exact short title or summary, optional subtitle in the article language]
Typography: [one dominant concise headline, optional short subtitle, only essential schematic labels, legible font, strong contrast, shared alignment grid and safe margins]
Layout: [consistent outer margins, column widths, gutters, panel padding, shared baselines and separation between copy and visual elements; avoid text-heavy panels, skewed text and unintended overlap]
Crop: exactly 1920 × 1080 px for a cover; keep the subject and copy within the middle 80% of the frame.
Technical accuracy: [verified elements or relationships that must be represented]
Exclude: unrequested or illegible text, unrelated icons, generic AI motifs, inaccurate charts,
fabricated interfaces, placeholder UI bars, pseudo-code, generated logo lookalikes, improvised technology icons, unrelated networks and particles,
excessive neon bloom, synthetic plastic-like 3D, unintended logos or watermarks, decorative clutter,
and overly sparse text-only posters. Retain authentic, purposeful technical detail and depth.
Quality standard: [apply the artifact exclusions and controlled composition workflow in Cover Visual Quality Rules].
Output: a clean, polished image with a strong thumbnail-safe silhouette.
```

Construct every schematic from sourced technical relationships. Review every label, connector and direction against the evidence. Use a controlled diagram layout when generation cannot preserve these facts. Keep detailed implementation sequences in an inline evidence-based diagram.

## 5. Generate, compare and refine

1. Complete the visual research board and generation-ready brief. Choose the topic recipe, layout tokens, approved reference and independent design layers from [[Guides/Visual Design System]]. Start with one brief and two or three distinct compositions based on the selected materials if generation is authorized and a suitable tool is available. Record prompts and tool/version in the brief.
2. Inspect each output at full size and as a small thumbnail. Score the actual candidate and record surface checks in [[Templates/Cover Quality Review]]. Select the candidate with a distinctive, appealing editorial composition and a clear grounded takeaway. Technical correctness and layout mechanics alone do not establish aesthetic acceptance.
3. Resolve a failed art direction by changing the concept or actual material first; refine one issue per iteration (for example composition, crop, palette, perspective or a demonstrably incorrect element). Preserve the successful art direction and record the revision.
4. Export the chosen asset in the agreed shape and format. Check that the exported file matches the brief and has no compression artifacts that obscure the subject or labels.
5. Keep the image, brief and article linked. Record provenance and rights using [[Research/Visual Provenance and Attribution]]. Use a configured writable Source for generated files and retain the vault as editorial knowledge.

Do not represent generation, upload or approval as complete until the resulting asset or receipt exists. If the required generation tool or writable Source is unavailable, deliver the completed prompt and brief with the specific missing requirement.

## 6. Review the selected asset

| Criterion | Acceptance check |
| --- | --- |
| Relevance | A reader can identify how the visual relates to the article's main idea. |
| Composition | Headline has the strongest hierarchy and the schematic is visually cohesive with the title. |
| Consistency | Fits the editorial collection without copying another cover's composition. |
| Visual quality | Passes [[Guides/Cover Visual Quality Rules#Quality gate before handoff]] at full size and thumbnail. |
| Technical integrity | Every schematic entity, direction and relationship is grounded in the article or verified evidence. |
| Crop and legibility | Subject and cover copy remain recognizable in the card, narrow viewport and share crop. |
| Cover copy | Includes a relevant title or concise summary, correct language and spelling, clear hierarchy and contrast. |
| Accessibility | Inline alt describes the purpose in article language; technical meaning also appears in article text. |
| Provenance | Permission, source or generation record, credits and material changes documented. |
| Delivery | Correct name, MIME, dimensions, byte count, version and target article. |

An unresolved technical, rights, crop or delivery error blocks media handoff. Use [[Guides/Visual Production#Review before handoff|the existing visual review]] and [[Research/Accessible Visuals]] for diagrams, benchmarks and screenshots.

## 7. Studio handoff and existing-cover replacement

For a new article, prepare the selected cover separately from inline assets and map them to the reviewed Studio draft. For a replacement, establish the exact article ID and previous cover ID, document the visual change, and compare the new image to the existing title and content.

After upload and attachment are authorized, verify the completed Studio file ID and a refreshed article preview before replacing an existing cover. Use the file relation for the cover and the verified CDN URL for inline Markdown images. Record the accepted revision and preview evidence in the article brief. Do not alter the article body, category or publication state merely because the cover is being updated.

For an explicitly started article or category image-update workflow, the assigned visual Agent is the workflow coordinator and owns the complete authorized delivery. Verify the target ID, research and produce the actual image, pass visual checks, upload the real file with the appropriate Studio MCP method, verify the completed file ID, update the requested image relation, and reread the target. A user-initiated image-update workflow supplies authorization for that scoped save. Complete the save directly after the quality gate. For a dedicated cover workflow, change the cover field only. For an explicitly targeted inline image, change only the intended Markdown image reference and its necessary alt text. Preserve all other fields and publication state. If MCP delivery fails technically, check the recorded state before trying the authorized Studio browser route. A cover is delivered only when the refreshed target confirms its new file ID.

See [[Studio/Studio Handoff]], [[Studio/Studio Article Schema]], [[Research/Blog Cover Art]] and [[Templates/Visual Brief]].

## Calibration examples

Use [[Guides/Visual Reference Library]] to compare approved and rejected versioned samples, including the primary [[Guides/Examples/View Transitions Cover Example]]. Record user feedback against its version before changing the shared production defaults; keep example assets and decisions linked.

## Output checklist

- [ ] Article and image assignment verified
- [ ] Topic-specific visual research completed, selected materials inspected and source/permission/role recorded before generation
- [ ] Visual brief, prompt and candidate decision recorded
- [ ] Selected export visually reviewed, scored in [[Templates/Cover Quality Review]], and actual preview state recorded
- [ ] Exact 1920 × 1080 cover dimensions, format, bytes, name and version recorded
- [ ] Cover title or summary language, spelling, hierarchy and legibility reviewed
- [ ] Text density and optical alignment checked against [[Guides/Cover Typography and Technical Schematics#Text density and alignment]]
- [ ] Technical accuracy, design quality and visual integration verified; independent aesthetic gate passed
- [ ] Anti-AI-slop quality gate passed at full size and 320 × 180 thumbnail
- [ ] Alt text, caption or equivalent prose reviewed where applicable
- [ ] Provenance and allowed destination recorded
- [ ] Studio file ID and preview evidence recorded after authorized handoff
