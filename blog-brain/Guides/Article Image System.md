---
tags:
  - editorial/visuals
  - workflow/image-production
aliases:
  - Article Image Production
  - Makale Görsel Sistemi
---

# Article Image System

Use this production system for every new article cover, existing-cover replacement, and useful inline image in MyBlogs. It establishes repeatable art direction and a verifiable handoff for the **Blog Yazısı ve Görsel Hazırlama** and **Makale Görseli Değiştirme** workflows.

> [!important] Before creating an image
> Read the article's current title, subtitle, body and target reader. An image brief must express an actual idea from the article. For an existing article, confirm its Studio record and current cover through a read-only lookup. Keep content changes, media replacement and publication as separately reviewed actions.

## 1. Identify the image's job

Record the article's topic and central takeaway in one sentence. Choose an editorial cover for recognition and interest, an explanatory illustration for a mental model, or a technical visual for an exact relationship or observed result.

| Article type | Primary cover subject | Useful inline visual |
| --- | --- | --- |
| Tutorial or implementation | The thing being built, connected, repaired or deployed | A tested screenshot or step diagram |
| Architecture or system design | Two or three components and an identifiable relationship | An evidence-based architecture or sequence diagram |
| Concept or explanation | One concrete metaphor tied to the technical mechanism | A simplified explanatory diagram |
| Comparison or performance | The meaningful contrast or constraint | A table or chart with verified values |
| Case study | The product, outcome or actual decision being discussed | A verified before/after state or result |

Use one decisive subject per cover. If the article has several unrelated sections, make the cover express their shared goal and make additional visuals only where they improve comprehension.

## 2. Default MyBlogs art direction

Build a consistent family of technical editorial images while allowing each topic its own subject.

- Use a restrained, purpose-built editorial composition with clean shapes, readable silhouettes, subtle material texture and intentional lighting. Favor tactile objects, dimensional technical illustrations or carefully composed realistic scenes where the topic benefits from them.
- Choose a dominant background, a supporting neutral and one meaningful accent. Choose the palette from the article's subject and mood. Keep saturation, contrast and depth controlled across the collection.
- Stage one identifiable subject in the center or slightly off center, with breathing room around its edges. Reserve the foreground and strongest contrast for the primary action or relationship.
- Incorporate a recognizable device, physical object, software concept or geometric form when it conveys the mechanism accurately. Avoid recurring stock AI faces, generic circuitry, random code and repeated unrelated icons.
- Every blog cover must include a short article-specific title or summary in the article language. Use the title as the primary text and an optional concise subtitle when it clarifies the takeaway. Keep the same essential information in the article HTML. Use a verified screenshot for genuine interface evidence, and diagrams built from evidence for exact architecture.
- Review the current article collection before replacing a cover. Preserve the recognizable visual identity, avoid duplicate compositions, and record any deliberate exception to the default direction.

These are editorial defaults. The article's subject and verified evidence determine the exact imagery.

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
| References | Authorized examples, factual sources, restrictions and attribution |
| Output | Intended format, dimensions, file name, alt text or caption |

### Reusable image-generation prompt

Fill in the placeholders from the article and brief. The prompt may use English for precise visual instructions. Specify the exact cover copy in the article language, including Turkish characters. Use a clear typeface, strong contrast, deliberate hierarchy and ample text-safe space. Review spelling and mobile legibility before export. Technical labels, when needed, should be added deliberately in a controlled editing step.

```text
Create an original editorial illustration for a technical blog article.

Article topic: [specific topic]
Reader takeaway: [one sentence grounded in the article]
Image assignment: [cover or inline explanation]
Subject: [one specific central object or meaningful relationship]
Scene and composition: [action, viewpoint, scale, framing, foreground/background]
Visual direction: [medium and material, restrained palette, one accent, natural lighting]
Cover copy: [exact short title or summary, optional subtitle in the article language]
Typography: [legible font, high contrast, hierarchy, text position and safe margins]
Crop: exactly 1920 × 1080 px for a cover; keep the subject and copy within the middle 80% of the frame.
Technical accuracy: [verified elements or relationships that must be represented]
Exclude: unrequested or illegible text, unrelated icons, generic AI motifs, inaccurate charts,
fabricated software interfaces, unintended logos or watermarks, decorative clutter.
Output: a clean, polished image with a strong thumbnail-safe silhouette.
```

For an exact diagram, build the diagram from the sourced technical relationships rather than relying on an image generator to invent labels or data. For example, an article about connecting an MCP client to a server might use an editorial cover depicting a purposeful connection between two physical forms. Its inline sequence diagram should show the verified request, authentication and tool-discovery stages using accurate, readable labels.

## 5. Generate, compare and refine

1. Start with one brief and two or three distinct compositions if generation is authorized and a suitable tool is available. Record prompts and tool/version in the brief.
2. Inspect each output at full size and as a small thumbnail. Select the candidate whose subject is clearest and whose relationship best conveys the article's takeaway.
3. Refine one issue per iteration (for example composition, crop, palette, perspective or a demonstrably incorrect element). Preserve the successful art direction and record the revision.
4. Export the chosen asset in the agreed shape and format. Check that the exported file matches the brief and has no compression artifacts that obscure the subject or labels.
5. Keep the image, brief and article linked. Record provenance and rights using [[Research/Visual Provenance and Attribution]]. Use a configured writable Source for generated files and retain the vault as editorial knowledge.

Do not represent generation, upload or approval as complete until the resulting asset or receipt exists. If the required generation tool or writable Source is unavailable, deliver the completed prompt and brief with the specific missing requirement.

## 6. Review the selected asset

| Criterion | Acceptance check |
| --- | --- |
| Relevance | A reader can identify how the visual relates to the article's main idea. |
| Composition | A single focal subject, controlled contrast and deliberate hierarchy. |
| Consistency | Fits the editorial collection without copying another cover's composition. |
| Technical integrity | No invented UI, labels, claims, measurements or unsupported relationships. |
| Crop and legibility | Subject and cover copy remain recognizable in the card, narrow viewport and share crop. |
| Cover copy | Includes a relevant title or concise summary, correct language and spelling, clear hierarchy and contrast. |
| Accessibility | Inline alt describes the purpose in article language; technical meaning also appears in article text. |
| Provenance | Permission, source or generation record, credits and material changes documented. |
| Delivery | Correct name, MIME, dimensions, byte count, version and target article. |

An unresolved technical, rights, crop or delivery error blocks media handoff. Use [[Guides/Visual Production#Review before handoff|the existing visual review]] and [[Research/Accessible Visuals]] for diagrams, benchmarks and screenshots.

## 7. Studio handoff and existing-cover replacement

For a new article, prepare the selected cover separately from inline assets and map them to the reviewed Studio draft. For a replacement, establish the exact article ID and previous cover ID, document the visual change, and compare the new image to the existing title and content.

After upload and attachment are authorized, verify the completed Studio file ID and a refreshed article preview before replacing an existing cover. Use the file relation for the cover and the verified CDN URL for inline Markdown images. Record the accepted revision and preview evidence in the article brief. Do not alter the article body, category or publication state merely because the cover is being updated.

See [[Studio/Studio Handoff]], [[Studio/Studio Article Schema]], [[Research/Blog Cover Art]] and [[Templates/Visual Brief]].

## Calibration examples

Use [[Guides/Examples/MCP Cover Example]] as the first pending-feedback sample. Record user feedback against its version before changing the shared production defaults; keep example assets and decisions linked.

## Output checklist

- [ ] Article and image assignment verified
- [ ] Visual brief, prompt and candidate decision recorded
- [ ] Selected export visually reviewed
- [ ] Exact 1920 × 1080 cover dimensions, format, bytes, name and version recorded
- [ ] Cover title or summary language, spelling, hierarchy and legibility reviewed
- [ ] Alt text, caption or equivalent prose reviewed where applicable
- [ ] Provenance and allowed destination recorded
- [ ] Studio file ID and preview evidence recorded after authorized handoff
