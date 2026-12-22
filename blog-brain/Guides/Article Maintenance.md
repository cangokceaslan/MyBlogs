# Article Maintenance

Keep source checks and revisions with the original article brief. A review can be triggered by a reader correction, a changed dependency or platform behavior, a moved source, or an example that no longer reproduces. Check the affected claim and its environment before widening the review.

| Finding | Record | Editorial decision |
| --- | --- | --- |
| Source link moved | Old and replacement links, checked date, and whether the same claim is supported | Repair the reference in the next authorized revision |
| Example or recommendation changed | Previous and current behavior, versions checked, and resulting change for the reader | Revise the text and re-run the affected peer-review checks |
| Reader reports an error | Specific claim, reported conditions, and available evidence | Verify the issue and describe the material correction in a dated reader-facing note when helpful |
| Claim remains supported | Source checked, date, and relevant version | Record the review in Obsidian |

For a substantive revision, review the final complete article using [[Guides/Long-form Article Development]] and [[Guides/Article Evaluation and Rewrite]]. Resolve missing stages and reader questions, replace a generic conclusion with a subject-specific process overview, and send the rewritten candidate through the mandatory evaluation gate before authorized delivery.

Use the original publication date for the first release. Where a meaningful revision changes what readers should understand or do, record the actual revision date and its scope. Keep any equivalent visible and structured dates consistent. Google's guidance cautions against date changes that merely make content appear fresh. Sources checked in Chrome on 17 December 2026. [Google Search Central on publication dates](https://developers.google.com/search/docs/appearance/publication-dates), [Google Search Central on helpful content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)

## Freshness review

Record the technology/version, primary source, compatibility or support state, last verified date and next trigger in the article brief or published register. Use these triggers to prioritize work:

| Priority | Trigger | Response |
| --- | --- | --- |
| Urgent | Security or correctness advisory, broken central example, removed API or harmful incorrect recommendation | Verify immediately during an authorized maintenance review; prioritize a correction and evidence. |
| High | Major version release, support/EOL change, framework migration or compatibility shift that affects the reader task | Compare the specific article claims with the new version and reproduce affected examples. |
| Routine | Link changes, reader questions, clarified docs or meaningful improvements | Review the affected sections and related links; preserve verified text that remains useful. |
| Stable | Conceptual article with unchanged source and examples | Record the evidence check and defer revision until a change warrants it. |

Use dated signals from official release notes, primary documentation and reader feedback. Check actual article scope before marking it stale. Link meaningful revisions and affected covers to [[Articles/Published Article Register]], [[Guides/Content Relationships]], and [[Guides/Editorial Memory]]. Use performance observations as additional discovery signals, following [[Guides/Editorial Performance and Learning]]. Review on user request and when a relevant trigger arises; this guide does not start automated monitoring.

## Studio handoff

Local source maps article `publishedAt` to publication metadata and `updatedAt` to Open Graph modified time and `BlogPosting.dateModified`. An editorial check date in the vault is separate from Studio's saved record timestamp. Review visible and machine-readable dates in any future authorized preview and record discrepancies. See [[Research/Studio Search Metadata]] and [[Studio/Studio Handoff]].

Keep the current public path in the handoff. If a change would alter it, record migration as a separate decision. A revision note and its review status authorize no Studio action.
