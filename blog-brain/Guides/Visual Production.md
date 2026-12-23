# Visual Production

Follow [[Guides/Visual Production Review and Calibration]] for all image placements, including the category-specific route.

A cover introduces the subject and may appear in listings, social previews, or as a video fallback. A body visual teaches a concept or shows evidence. Start with [[Guides/Article Image System]] for the shared MyBlogs visual direction, prompt and export standards, then complete [[Templates/Visual Brief]] when an image has a specific job.

| Visual | Production approach | Review |
| --- | --- | --- |
| Editorial cover | Stage a clear single subject. For article covers use the required 1920 × 1080 px size, headline-first typography in the resolved output language, and a cohesive evidence-grounded schematic. Follow [[Guides/Cover Typography and Technical Schematics]]. Use a future approved illustration or image-generation tool for conceptual art. | Legible at thumbnail size, accurate subject, useful mobile/social crop, appropriate provenance |
| Process or architecture diagram | Draft the entities, labels and arrow meanings from verified evidence. Render deliberately so names, directions and versions can be reviewed. | Each arrow and label matches the documentation or tested behavior. Include an equivalent explanation for complex diagrams. |
| Screenshot or benchmark | Capture a real authorized state or render the verified measurement with units, environment and source. | Remove sensitive or personal data, check attribution and ensure text remains readable at intended size. |

## Choose the form

Use a table for comparable options or exact values. Give it meaningful header labels, units and relevant version or test conditions. Use a diagram for branching, sequence or relationships. Put simple linear steps in a numbered list when it takes less effort to follow. Choose a screenshot when recognizing a real interface state matters, and keep copyable commands or error text in the article. Introduce each visual beside the question it answers, then tell the reader what to notice. See [[Research/Visual-Storytelling-Side|the visual storytelling note]] for the decision matrix and evidence checks.

For a narrow layout, write the key comparison in prose so readers can understand it before scrolling across the full table. Use comparable units and describe missing values. If each row needs several sentences or there is only one decisive difference, consider short subsections or bullets. See [[Research/Writing and Visual Source Checks#When a table earns its place|the table and list guidance]].

## Brief to approved asset

Complete [[Guides/Article Visual Research]] before writing the generation prompt or composing any visual candidate. Select a recipe and approved reference from [[Guides/Visual Design System]], assemble independent layers where possible, and finish with [[Templates/Cover Quality Review]].

Use [[Research/Accessible Visuals]] for source-backed design and export checks. Write the caption or takeaway before producing the visual. For a table, identify its subject and use clear headers. See [[Research/Writing and Visual Source Checks]] for directly verified sources.

1. Record the reader question, placement, key subject, visual reference or evidence, intended crop, and what should be absent. Keep prompts, source links, ownership or license, attribution, and tool/version in the brief when applicable. Use [[Research/Visual Provenance and Attribution]] to record the exact asset terms and where the credit will appear.
2. For a generated illustration, describe the subject, composition, viewpoint, palette, and crop in the prompt. Specify exact cover copy in the article language and review its spelling and contrast. Reserve legible technical labels for a controlled editing step. Review output for inconsistent UI, invented technical details, marks and unintended text.
3. Prepare a raster export. PNG suits sharp labels and diagrams. JPEG or WebP can suit photographs and illustrations. Article covers must export at 1920 × 1080 px. Category covers must export at 1080 × 1080 px PNG and satisfy [[Guides/Category Cover Art Direction]]. Inline image sizes and file budgets follow the brief. The Studio source confirms eligible MIME types, with no mandatory dimensions established by this inspection.
4. Write alt text for the image's purpose in context and match the article language. Use an empty alt for decorative images where the renderer supports it. For Studio inline images, the inspected renderer adds fallback alt and a preview button. Leave out purely decorative inline images when they add no reader value. Explain complex information in body text or a data table. Add a caption when readers need source, conditions, or interpretation. [W3C WAI Images Tutorial](https://www.w3.org/WAI/tutorials/images/)
5. Record review status, export filename, MIME, dimensions, byte count, alt, and rights. After a separately authorized upload, record the completed file ID for the cover and CDN URL for inline images. Verify the live draft layout and mobile crop during that authorized review.

Use [[Research/Blog Cover Art]] for the cover brief and prompt structure.

For a cover, record separately what survives the article-card crop and what needs checking in a share preview. The same cover is shared across surfaces in the inspected source. See [[Research/Studio Search Metadata#Share preview image|the share metadata mapping]].

A cover is attached through an article's file relation. An inline image travels inside Markdown. The public article source uses the cover as video fallback when a YouTube ID resolves, and displays the cover directly when there is no resolved video. See [[Studio/Studio Article Schema]] and [[Studio/Studio Handoff]].

## Verify a diagram or measured visual

Write the outcome the reader should understand before drafting the visual. For a diagram, give each meaningful connector a verb and record what its direction or line style means. Map consequential nodes, arrows, and branches to a source section or an observed test. Mark a planned state or inference directly where the reader could otherwise mistake it for production behavior.

For a benchmark, keep the original data or its source, units, environment, and relevant comparison conditions. Record transformations such as grouping or changing the scale. Keep one supported takeaway in the caption and enough detail in adjacent prose or a table for the reader to recover the result. Use text labels, symbols, or patterns alongside color. [Google Technical Writing: Illustrating](https://developers.google.com/tech-writing/two/illustrations), [W3C: Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)

## Review before handoff

| Check | What to verify |
| --- | --- |
| Editorial cover | The subject and title or summary are recognizable at thumbnail size and important content survives cropping. Keep any unique technical explanation in the article body. |
| Screenshot | The image shows the claimed state and version. Crop to the relevant UI. Inspect the export for identifiable or sensitive information. Put commands and messages the reader may need to copy in article text. |
| Diagram or benchmark | Compare labels, arrow directions, units, and values against the evidence. Read the text equivalent on its own and check that it explains the same relationship or result. |
| All assets | Confirm filename, file type, rights, and intended placement. Review narrow and wide layouts. For inline images, check the alt, any adjacent explanation, and the preview control’s action name in context. See [[Studio/Read-only Studio Verification#Inline image coverage|the inline verification procedure]]. |

The inspected Studio article page derives the cover alt from the title. Reserve author-written equivalents for inline Markdown or the surrounding article text. See [[Studio/Studio Article Schema]] for the observed boundary.
