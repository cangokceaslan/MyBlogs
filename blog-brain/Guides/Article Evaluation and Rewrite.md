---
tags:
  - editorial/quality
  - editorial/workflow
  - editorial/writing
---

# Article Evaluation and Rewrite

This is the mandatory post-draft editorial process for every new MyBlogs article and every substantive update. The user's requirement is an evaluated, sufficiently detailed and usable article before delivery. Apply [[Guides/Long-form Article Development]], [[Templates/Article Quality Review]], [[Templates/Peer Review]] and [[Guides/Technical Example Validation]]. A generated draft or a completed writing task is an intermediate result.

## 1. Freeze the candidate and prepare review inputs

When the writer finishes, record the draft revision, title, subtitle, intended reader and language, article-type recipe, reader question map, outline, claim ledger, example validation, source links and visual state in the article brief. The reviewer receives the actual complete Markdown body, including its final narrative process overview and final public references table. Review the candidate as it will appear to the reader. Internal editorial notes cannot stand in for a missing explanation in the public body.

Use an independent editor/reviewer when that role is available. Give the reviewer authority to reject or return the draft for revision. If a separate role or delegation tool is unavailable, the coordinator must perform a distinct evaluation pass after writing the complete candidate, record that it was a self-review, and apply the same criteria. Never report an independent review that did not occur. A failed delegation is recoverable by completing the review locally.

## 2. Run the evaluation passes

Evaluate the actual draft before Studio delivery. Mark each applicable dimension `pass`, `revise`, or `blocker`. A genuinely irrelevant criterion may be marked `not applicable` with the reason. Each finding must identify a section, sentence, example, claim or observed issue, the effect on the reader, the evidence and a concrete correction. A bare assertion of quality or a numerical score cannot replace these findings.

| Pass | What to examine | Acceptance evidence |
| --- | --- | --- |
| Reader intent and scope | Title, subtitle, opening, audience, versions, promise and distinctive contribution | The stated reader question and scope are fulfilled by the body |
| Depth and coverage | Planned length and question map; whether important context, sections and examples are developed | Sufficient technical explanation and evidence for every essential reader question. Any compact format is justified |
| Staged explanation | Prerequisites, order, purpose, mechanism, inputs, outputs, reasoning, success check and transition for each meaningful stage | The reader can follow the process without guessing essential missing steps |
| Technical truth | Material facts, source locations, versions, conditions, inference, examples and observed results | Central claims have usable evidence. Relevant code and behavior are verified or precisely bounded |
| Independent reader simulation | Read the technical explanation alone, then inspect any examples, decisions and common failures | The reader can explain what to do, why it works, how to verify it and how to react to each relevant failure |
| Closing process overview | Last narrative section, heading, stages, checkpoints, decision and applicable boundaries | A topic-specific process overview precedes the final Sources/Kaynakça table; no generic Conclusion or Sonuç section |
| Language and narrative | Natural author voice, localization, sentence focus, logical order, headings, explanatory depth, repetition and filler | Complete, idiomatic sentences, mandatory Turkish alphabet policy and minimal necessary connectors in every authored field; precise terminology, understandable transitions and no invented claims or generic AI prose |
| Natural writing quality | Topic-specific reasoning, narrative rhythm, repeated patterns, idiomatic voice, evidence integrity and all authored fields | [[Guides/Natural Technical Writing Standard]] review recorded with zero unresolved required findings |
| Presentation and discoverability | Search intent, 3–4 sentence subtitle, metadata excerpt, final title/link bibliography, links, readable Markdown, visuals, accessible explanations and publishing requirements | Every applicable gate in [[Guides/Search Discoverability and Publication Readiness]] passes; actual preview findings recorded when available |

In the reader simulation, ask concrete questions for the target audience, such as: Which version do I use? Where do I add this code? What should I see after this command? Why is this choice made? What changes if the prerequisite is absent? What should I do when the documented operation or implementation fails? Which approach is appropriate for my project? Which result establishes completion? Use the article-specific question map as the authoritative set. Mark the exact unanswered questions and route them back to writing or research.

## 3. Make an editorial decision

### Pass — ready for delivery preparation

All applicable required dimensions must pass. The latest candidate must contain the complete reader-facing explanation and a topic-specific process overview. Technical evidence, code checks, important constraints, accessibility and links are supported. Record the passing revision and the reviewer's identity or self-review status. Prepare [[Studio/Studio Handoff]] only after this decision. Any separate live delivery, update, or publication follows the authorization already applicable to that workflow.

### Revise — correct and send the new draft through review

An explanation gap, missing stage, case-led narrative that displaces the technical explanation, weak example, generic closing narrative section, unnecessary brevity, inconsistent structure or material language defect requires revision. Return the candidate to the writer with an actionable findings list. Expand the affected explanation, replace the defective section, improve the worked example or rewrite the narrative as needed. Preserve correct facts and approved constraints, and verify changes against the evidence. Generate a new complete body suitable for review, even when the edits are targeted.

When the article is shallow overall, fails its reader promise, jumps across necessary stages or leaves many essential questions unanswered, require a new outline and substantial rewrite of the whole article. Cosmetic sentence changes, adding a few filler paragraphs or renaming the ending do not resolve those failures. Use the original brief and validated facts to rebuild a complete candidate.

### Blocker — research or resolve before redrafting

Unsupported central claims, a misleading example, missing source evidence, an unverified necessary action or a missing critical requirement prevents a pass. Return to the relevant research or validation stage, resolve the issue and then rewrite the affected material. If verification is genuinely impossible, record the unresolved fact, explain its impact and adapt the scoped promise only when this preserves a useful truthful article. If the central outcome still cannot be supported, record the blocker and ask for the specific missing decision or evidence. Do not deliver the failed draft as ready.

## 4. Repeat until the new candidate passes

1. The writer acknowledges each finding and records the sections to change.
2. The writer revises the article or rebuilds it. Recheck all changed claims, examples, prerequisites, decisions and relevant media.
3. The reviewer examines the entire revised body, not just a list of corrections. Verify that the prior findings are resolved, that the reader question map is covered and that no new technical, structural or language regressions were introduced.
4. Record a new revision and a fresh decision. If any mandatory dimension fails, return to writing or research again. Repeat while meaningful corrections are possible. A persistent concrete evidence or scope blocker must be reported honestly, with the missing information and next action.
5. When the current revision passes, record the review evidence and proceed to Studio handoff. Review findings and internal revisions remain outside the published Markdown body. A later material edit invalidates the earlier approval for the edited draft and its affected checks.

The coordinator owns this loop and keeps it moving. Do not stop after receiving the review report when the requested outcome is a finished article. Apply the corrections, verify the revised text and present the accepted result when possible. Avoid repeatedly issuing the same uncorrected draft or claiming success because the writer finished a task, a tool responded or a review checklist was created.

## 5. Review record and handoff gate

Use the following record in the article brief or in a linked review note. Keep it concise enough to inspect and detailed enough to reproduce the decision. Add a row for each actual review iteration.

| Revision | Reviewer and review mode | Failed dimensions and locations | Changes or research performed | Rechecked evidence and remaining issues | Decision |
| --- | --- | --- | --- | --- | --- |
| v1 | | | | | review pending |
| v2 | | | | | |

A draft is ready for delivery preparation when the exact revision passes the [[Templates/Article Quality Review]] hard gates, the [[Templates/Peer Review]] findings have been resolved or established as optional, the visual/metadata checks applicable to the draft have been completed, and no unresolved issue prevents the reader from achieving the declared result. Any pending live preview or media verification must be labeled accurately and followed as part of the authorized Studio handoff. After sending an authorized new draft or update, verify the saved body and relevant fields using the existing Studio procedure. The process overview and reviewer acceptance must belong to the version actually delivered.

For a user-requested substantive article update, read the existing article and confirmed version first. Assess its actual scope, missing explanations, outdated claims and reader questions. Apply the same depth, process-overview and evaluation/rewrite gate to the final revised article. Preserve valid existing material, public identity and the applicable Studio authorization. See [[Guides/Article Maintenance]] and [[Studio/Studio Handoff]].
