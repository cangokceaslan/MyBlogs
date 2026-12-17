# Writing and Visual Source Checks

Verified directly in Google Chrome on 17 December 2026. The separate [[Research/Communication-Style-Side]] and [[Research/Visual-Storytelling-Side]] notes are preserved as local syntheses. The language policy remains based on the user's editorial preferences.

| Verified guidance | Apply it in Blog Brain |
| --- | --- |
| Google Technical Writing advises one main idea per sentence and suggests turning suitable groups of items into lists. | Split a dense sentence by claim, condition, and consequence. Keep the condition next to the action it governs. Use a numbered list when the order matters. [Short sentences](https://developers.google.com/tech-writing/one/short-sentences) |
| Google Technical Writing advises using one unambiguous term consistently and expanding an unfamiliar acronym at first use. | For a Turkish article, choose the established Turkish term if it preserves meaning. Keep the English term when a precise equivalent is unavailable. In either case, introduce unfamiliar abbreviations once and preserve exact code names. [Words](https://developers.google.com/tech-writing/one/words) |
| Google's illustration lesson suggests writing the caption first so the image has a clear job. | Write a one-sentence takeaway in the visual brief. Draft the artwork only after the takeaway identifies what the reader can understand from it. Change the composition if the first draft communicates a different point. [Illustrating](https://developers.google.com/tech-writing/two/illustrations) |
| W3C WAI explains that accessible tables need structural headers tied to their data. A caption identifies the table's subject. | Prefer simple comparisons with clear column headers. Introduce the table by name and explain the conclusion in nearby prose. Complex header relationships need an authorized render check before relying on them. [W3C WAI Tables Tutorial](https://www.w3.org/WAI/tutorials/tables/) |
| Google's code style guidance marks omissions explicitly and advises against click-to-copy for incomplete blocks. | Keep runnable examples complete and label excerpts before the block. Put expected or observed output in a separate block. [Google Developer Documentation Style Guide: Code samples](https://developers.google.com/style/code-samples) |
| W3C WAI recommends using actual text where readers need to read text, and providing an equivalent when text must appear in an image. | Put commands, error messages, and essential labels in nearby copyable text. Keep the screenshot for recognition of the interface state. [W3C WAI: Images of Text](https://www.w3.org/WAI/tutorials/images/textual/) |

## When a table earns its place

Use a short paragraph for one finding, bullets for independent points, or numbered steps when order changes the result. Use a table when readers need to match rows to the same criteria repeatedly. Put the decision and units near the table. If headers must identify both a row and a column, W3C demonstrates using semantic header cells with explicit scope. A first column that looks like a header needs a render check when the relationship matters. Verified in Chrome on 17 December 2026. [Google Technical Writing: Lists and tables](https://developers.google.com/tech-writing/one/lists-and-tables), [W3C WAI: Tables with Two Headers](https://www.w3.org/WAI/tutorials/tables/two-headers/)

These checks cover writing and visual design practices. Studio's live rendered table semantics were not tested.
