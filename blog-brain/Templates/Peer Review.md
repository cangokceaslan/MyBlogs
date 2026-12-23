# Peer Review

Link the article brief and record the reviewed revision, review date, language, and scope. Complete [[Templates/Article Quality Review]] alongside this findings record; review actual output instead of merely asserting that the rules were followed. Use a separate review note if work is divided among reviewers. Apply [[Guides/Article Evaluation and Rewrite]] as a distinct post-draft review of every candidate, and record the reviewer and whether the review was independent or a self-review. Keep review material outside the article's Studio body.

## Technical pass

Apply [[Guides/Technical Example Validation]] plus [[Guides/Engineering Evidence and Examples]] and record the actual evidence, including any unrun cases. Verify method and conditions for measurements, migrations and troubleshooting claims.

- For material claims, read the cited section and check the version or environment.
- For each central code example, record prerequisites, expected output, observed output, and what was actually run. Mark an unrun example `not run`. Label fragments and pseudocode immediately before the block. Separate runnable source from output, and check that a screenshot does not contain the only copy of commands or errors.
- Point out important consequences a reader would need before applying an example. Include the exact location and the smallest change that would resolve the issue.

## Staged depth and reader simulation

- Read the body without access to editorial notes. Compare it with the planned reader-question map and locate each essential answer.
- Check depth, prerequisites, purpose, logical order, reasoning, examples, expected results and verification. Identify meaningful failure cases, diagnostics, recovery or decision branches the reader still needs.
- Check that a reader can follow the central process without filling in an unstated step. Record the location and precise unanswered question wherever they would have to guess.
- Evaluate the closing subject-specific narrative process overview and final title/link Sources table. It connects the actual stages, checkpoints, relevant conditions and next reader decision. Flag a generic Conclusion, Sonuç, or repetitive recap section for rewriting.

## Blog pass

Apply [[Guides/Article Structure and Narrative]], [[Guides/Author Voice and Writing Quality]] and [[Guides/Technical Writing Craft]]: check reader-intent recipe, original contribution, specificity, repeated claims, logical section order, meaningful headings, generic filler and natural author voice.

- Read the opening without the brief. Write one sentence describing who the article helps and what it promises.
- Verify that the technical explanation precedes illustrative cases and remains understandable when examples are skipped. Flag recurring fictional scenarios or headings organized around a case for revision. Identify where an example becomes useful and where the reader first needs context or has to reread. Keep specific author observations that explain the reasoning.
- Perform the [[Guides/Concise Communication and Grammar|language and communication pass]]: flag heavy sentences, redundant conjunction/postposition chains, unclear predicates, unnecessary repetition, and localized spelling or punctuation errors. Keep essential logical links and verify the rewrite against the source. Flag wording that feels translated, generic, or unexpectedly formal for the intended language. Check terminology and sentence clarity against [[Guides/Language and Communication]]. Apply [[Guides/Natural Technical Writing Standard]] to record repetitive patterns, transferable filler, rhythm, source integrity and corrections. Explain the effect on the reader.

## SEO and field pass

Check the actual title, three-to-four sentence subtitle, metadata excerpt, final bibliography and search intent against [[Guides/Search Discoverability and Publication Readiness]]. Verify field-wide grammatical correctness and minimal necessary connectors. Review bibliography titles and targets, internal links, and available rendered search metadata. Record unverified live checks as pending.

## Visual and publication preview pass

Verify the linked [[Templates/Cover Quality Review]], inspect actual screenshots or preview evidence where available, and check article-cover promise, source grounding and accessibility.

## Findings and decision

| Location | Effect on the reader | Evidence or observed result | Severity | Decision or follow-up |
| --- | --- | --- | --- | --- |
| | | | | |

Use **blocker** for material accuracy or a failed core example, **revision** when an issue affects understanding or usefulness, and **suggestion** for optional improvements. The editor records what was fixed, what remains open, and whether the draft returns to research, returns to writing, or passes for [[Studio/Studio Handoff|handoff preparation]]. All blockers and required revisions must be corrected. If the overall piece is shallow or incomplete, rewrite the full narrative and evaluate it again. Record the actual revised candidate, fixed findings and new pass/revise/blocker decision. Repeat the review and rewrite loop until the applicable quality gates pass or a genuine blocker prevents completion.

Google's peer-editing guidance asks for specific feedback. Its sample-code guidance emphasizes correctness, concision, and useful sequencing. These sources informed the review prompts and were checked in Chrome on 17 December 2026. [Peer editing](https://developers.google.com/tech-writing/two/editing#find_a_peer_editor), [Creating sample code](https://developers.google.com/tech-writing/two/sample-code)
