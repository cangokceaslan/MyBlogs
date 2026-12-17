# Accessible Visuals

Reviewed on 17 December 2026. Apply these checks before approving a [[Templates/Visual Brief|visual brief]].

- Classify the image's purpose in context. A meaningful image needs an equivalent, a functional image needs the action or destination, and a decorative image can use empty alt text where supported. Put complex data or explanations in the surrounding text or an accessible table. [W3C WAI alt decision tree](https://www.w3.org/WAI/tutorials/images/decision-tree/)
- Design charts and diagrams so distinctions survive loss of hue. Check series labels and meaningful differences at the expected display size. [Lisa Charlotte Muth on how readers see chart colors](https://www.datawrapper.de/blog/colorblindness-part1)
- Check both narrow and wide previews before approving the export. Display size and pixel density affect legibility. Record any alternate crop as an editorial choice in the brief. [web.dev image sizing](https://web.dev/learn/images/descriptive)

Use [[Research/Visual-Storytelling-Side|the visual form decision guide]] to choose among a diagram, a comparison table and explanatory prose.

## Text equivalents and image search

Verified in Google Chrome on 17 December 2026.

- Give complex inline visuals two levels of description. The concise alt identifies the image and its purpose. Adjacent prose or a table conveys the relationships, values, conditions, or decision the reader needs. For a process diagram, spell out the sequence and any branch conditions. For a benchmark, include the comparison, units and test context. [W3C WAI Complex Images](https://www.w3.org/WAI/tutorials/images/complex/)
- Use short descriptive filenames and place visuals near relevant prose. Write alt text that helps the reader understand the visual in context. Put search terms in alt only when they describe what the image contributes. [Google Images SEO best practices](https://developers.google.com/search/docs/appearance/google-images#descriptive-alt-text)

For diagrams and charts, pair color with labels, symbols, or patterns so a branch or series remains identifiable without hue. W3C's Use of Color guidance and Google's illustration lesson were verified in Chrome on 17 December 2026. [W3C: Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html), [Google Technical Writing: Illustrating](https://developers.google.com/tech-writing/two/illustrations)

Use the [[Guides/Visual Production|visual review checklist]] and capture the decision in the [[Templates/Visual Brief|visual brief]].

## Narrow layout and keyboard review

W3C's reflow guidance uses a viewport equivalent to 320 CSS pixels for vertically scrolling content. Data tables and diagrams can require two-dimensional layout. Keep essential prose readable without horizontal page scrolling and use a local scrolling region where a genuinely wide element needs it. W3C's keyboard guidance calls for equivalent keyboard operation of content controls. Verified in Chrome on 17 December 2026. [WCAG Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html), [WCAG Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

In an authorized preview, check the headline, paragraphs, code, tables and images at a narrow width. Confirm that surrounding prose can still be read vertically and that all of a wide comparison remains reachable. Navigate with the keyboard to image preview, copy, and any scroll area needed to read the content. For a modal visual preview, check that focus enters on open, remains in the dialog with Tab, and returns to the opener after dismissal. [W3C APG modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)

Record actual behavior and any blocked step. Reading the component source or seeing a button in the accessibility tree does not establish keyboard operation. See [[Studio/Studio Handoff]].
