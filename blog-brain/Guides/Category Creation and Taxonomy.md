---
tags:
  - editorial/taxonomy
  - studio/categories
---

# Category Creation and Taxonomy

Use this workflow when the user supplies a subject for a new MyBlogs category. Write the working evidence in English and the category's authored fields in the user's language, following [[Guides/Language and Communication]], [[Guides/Concise Communication and Grammar]] and [[Guides/Natural Technical Writing Standard]]. The category is a durable collection with a clear technical reader need. It introduces the topic and gives future articles a coherent home.

## 1. Interpret the subject and refresh evidence

- Resolve the requested subject, intended reader, core topic and related terms. Use the user's brief as the scope; choose a clear category title and editorial boundary within it.
- Retrieve every current category (published and draft) using the live Studio MCP list, paginating at 50. Read applicable category details. Compare with [[Studio/Studio Category Dataset]], then examine current article assignments and titles from Studio.
- Research authoritative technical materials for the subject. Consult [[Research/Research Index]] and [[Guides/Search Discoverability and Publication Readiness]]; use source evidence to establish scope and terminology. Keep the links and evidence in the run report.
- Identify exact title/path collisions, synonyms, neighboring categories, and overlap in reader intent. Inspect specific assigned articles where the boundary is uncertain. A low article count or new technology version alone is insufficient evidence of a separate category.

## 2. Decide whether the category is distinct

| Question | Acceptance criterion |
| --- | --- |
| Does the title represent the user's subject? | A durable domain or coherent set of closely related topics with a specific reader need. |
| Does a matching category exist? | If an exact or semantic equivalent exists, return its real ID and path. Avoid duplicate creation. A partially written draft for exactly the same subject can be reused after verifying identity. |
| What belongs here? | State inclusion boundaries and exclusions, identify neighboring live categories, and explain the primary assignment rule. |
| Is there a future article collection? | Propose at least three plausible, distinct article topics that follow from the domain. They are ideas, not existing posts or automatic article creations. |
| Can readers discover it? | Short recognizable title, descriptive unique path, useful introduction, relevant keyword set and distinct intent. |

When the brief is ambiguous enough that two distinct subjects or multiple existing records are equally plausible, request only the missing identity decision. Otherwise solve the decision internally and proceed. Keep research findings separate from inferred taxonomy choices.

## 3. Prepare category content and metadata

- Title: short, recognizable technical terminology; retain genuine product or technology names. Avoid keyword stuffing.
- Path: lowercase transliterated ASCII, words separated by hyphens, no leading slash; verify the full catalog immediately before creating. Do not change paths of existing records.
- Content: write an original two-to-three paragraph Markdown introduction informed by current category exemplars. The first sentence defines the domain and its reader benefit. The following paragraphs address key mechanisms, typical work, practical topics and boundaries. Give the collection a clear scope. Avoid generic promotional copy, long chained sentences and repetition. The category introduction serves collection navigation; the long-form article and article subtitle rules apply to articles.
- Keywords: comma-separated relevant Turkish and established English technical search terms, with duplicate and irrelevant variations removed. Use real terminology and user-facing language. Apply the Turkish alphabet policy throughout.
- Cover: inspect the actual current category card and relevant existing covers, then research the subject's real visual materials. Design an original category-specific cover that matches the existing collection's visual format and remains recognizable in card crops. Use [[Guides/Article Visual Research]], [[Guides/Visual Design System]], [[Guides/Cover Visual Quality Rules]] and [[Guides/Technology Icons and Brand Assets]]. Determine dimensions and crop from verified category covers or rendered surface. Use 1920×1080 only when the verified category presentation supports that ratio. Keep typography legible and authentic technical assets accurate. Record source provenance, alt-text considerations and actual file dimensions. Use real ImageGen output and upload to `article-categories`.

## 4. Evaluate, save and verify

Evaluate the complete category candidate against the live taxonomy and [[Studio/Studio Category Schema]]. Check title, path, language, content, search intent, keyword relevance, source evidence, overlap, cover quality and actual file relation. Apply the natural-writing review to all authored fields. Correct any defects and repeat the evaluation before writing. User-initiated creation authorizes creating the new unpublished category and attaching its necessary media. Perform the save directly, without editorial review pauses. When the user explicitly asks only for proposals, return the research instead.

Use Studio MCP first: create one category draft, update the actual returned ID with the validated fields and link the actual uploaded cover. Verify all persisted fields and the publication state by re-reading. If MCP fails technically, use the authorized Chrome Studio interface to create or complete the same draft; check current state before retrying. A text-only result, failed upload or unverifiable record is incomplete. Keep new records unpublished by default; an explicit publication request is required to change publication state. Never create additional categories, delete existing categories, alter article assignments or rename an existing category as a side effect.

Return the real category ID, path, title, keyword list, scope and neighboring-category distinction, proposed article topics, real cover ID/URL, verification outcome and any unresolved limitations. Report progress through actual workflow stages and mark a stage complete only after the corresponding result exists.
