# Visual Storytelling for Technical Blog Posts

This note develops a decision guide from the existing Blog Brain visual-production, accessibility, visual-brief, and technical-blog voice notes. It is an English working note. It does not create an article topic or authorize Studio work.

## Start with the reader's question

Choose a visual form only when it helps the reader understand, compare, decide, remember, or reproduce something. A visual has a job when the draft can complete this sentence:

> After seeing or reading this, the reader can ___ more easily.

If the sentence cannot be completed, remove the asset or keep the explanation in prose. A visual should shorten a difficult explanation or expose a relationship that prose would hide. It should not repeat a heading, decorate an empty section, or carry a claim that the article does not explain.

## Choose the smallest useful form

| Form | Use it when | Minimum content | Avoid it when |
| --- | --- | --- | --- |
| Table | The reader must compare named items across the same dimensions, inspect exact values, or choose between options | A meaningful row label, a clear column purpose, units, version or test conditions, and a short interpretation below the table | The cells contain long paragraphs, the comparison has only one meaningful dimension, or a list would scan faster |
| Flowchart or architecture diagram | The reader must follow sequence, branches, ownership, data movement, or relationships | A defined start and end, labeled nodes, directional arrows, a legend when needed, and a prose summary of the path | The arrows are decorative, the sequence is linear and shorter as numbered steps, or the source does not support the relationships |
| Screenshot | The reader needs to recognize a real interface state, setting, error, or output | Product/version context, a crop around the relevant state, readable labels, and a caption that explains why the state matters | The interface changes frequently, the image contains sensitive data, or the reader needs copyable text rather than a picture |
| Inline explanatory image | A concept, mechanism, or visual pattern is easier to grasp spatially than verbally | One central idea, a descriptive filename, purpose-specific alt text, nearby explanation, and a caption or source when useful | It adds mood only, repeats the paragraph, or includes technical text that cannot be read at the intended size |
| Cover image | The article needs a recognizable visual identity in a listing, social preview, or video fallback | One clear subject, safe crop, strong thumbnail contrast, and provenance or generation record | It attempts to teach a multi-step mechanism or puts essential meaning in an unreliable crop |

When two forms would work, use the one with fewer interpretation steps. Keep the other only when it serves a different task, such as a concise table followed by a diagram that explains the process behind the comparison.

## Make the visual easy to read

- Put the visual immediately after the paragraph that frames its question. Refer to the relevant row, node, label, or trend in the surrounding text.
- Give every axis, unit, state, arrow, and comparison a name. Do not make color, position, or shape the only way to distinguish categories.
- Use a stable visual vocabulary within one article. The same color or symbol should keep the same meaning unless the legend says otherwise.
- Test the smallest expected display size. A diagram that works full-screen may fail in a card, mobile layout, or social crop.
- Remove detail that does not serve the reader's question. Split a dense diagram into sequential views or replace it with a table and prose.
- For screenshots, crop to the relevant state. Put commands, error text, and values that readers may need to copy into the article as text.
- For generated illustrations, keep technical labels in a controlled editing step. Inspect for invented interface details, unreadable text, inconsistent symbols, and accidental marks.

## Provide an accessible equivalent

Classify the visual in context before writing its alternative text.

| Purpose | Equivalent |
| --- | --- |
| Informative image | A short alt description that identifies the subject and the information it contributes |
| Functional image | Alt text that names the action or destination |
| Decorative image | Empty alt text where the renderer supports it, so it does not add noise |
| Complex chart, flow, or architecture diagram | Short alt that identifies the visual plus nearby prose, a table, or a linked long description containing the essential relationships, values, conditions, or trends |

The article must still make sense when the image is unavailable. A long description is not a filename or a visual inventory. It states the conclusion the reader should understand, then supplies the values or path needed to verify it. For a process diagram, describe the start, transitions, branches, and end. For a benchmark, state the compared items, units, environment, and result. Match the language of the article. Keep the technical terms in English when no precise, established Turkish equivalent exists, and explain the term at first use.

## Preserve evidence, rights, and provenance

Record the evidence behind every factual visual. For a screenshot or benchmark, keep the source URL or local observation, product version, environment, capture date, and any transformation. For a diagram, record which source supports each important relationship. For a generated or borrowed asset, record the tool or creator, prompt or adaptation, asset version, license, attribution, and permitted use. Do not use an image merely because a search result displays it. A source link does not by itself grant reuse rights.

Keep the asset's filename short and descriptive. Record MIME type, dimensions, byte count, crop variants, and review status. Store the visual brief with the article so a later editor can determine what changed and why.

## Visual brief fields

Use [[Templates/Visual Brief]] and fill these fields before production or selection:

1. **Reader job** — the question, decision, or relationship the visual supports.
2. **Placement** — cover, opening, explanation, comparison, procedure, result, or closing.
3. **Claim and evidence** — the exact claim, source, version, environment, and observation date.
4. **Form and composition** — table, diagram, screenshot, illustration, or cover; subject, hierarchy, crop, labels, and exclusions.
5. **Text equivalent** — alt text, caption, nearby prose or table location, and long-description plan for complex content.
6. **Rights and provenance** — creator, tool, prompt or transformation, license, attribution, and permitted use.
7. **Export and review** — filename, MIME, dimensions, byte count, narrow and wide checks, color distinction check, and reviewer decision.
8. **Handoff state** — proposed, in review, approved for the article, or blocked. A Studio file ID or CDN URL belongs here only after a separately authorized upload.

## Editorial decision record

| Decision | Record |
| --- | --- |
| Included | The reader job, evidence, form, equivalent, rights, and review result |
| Simplified | What was removed and why the remaining form still supports the claim |
| Replaced | The original form, the problem it caused, and the new form's advantage |
| Deferred | The missing evidence, rights, rendering check, or production input that blocks approval |

The visual review is complete when a reader can understand the intended claim from the article and its text equivalent, the visual does not introduce unsupported facts, and the provenance and reuse decision are recorded. This is a design and documentation gate. It does not upload, publish, or execute a workflow.
