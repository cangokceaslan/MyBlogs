# Read-only Studio Verification

Use this procedure when a Studio contract claim needs refreshing. The Studio tools are available in the Codex context that already exposes the server. See [[Guides/AgenticOS Integration]] for the separate AgenticOS execution boundary.

1. Use `list_articles` with a known title fragment. Confirm the intended match and record only the identity and fields needed for comparison. If the query is ambiguous, resolve the record before continuing.
2. Use `get_articles` and `get_article_preview` with the same ID. Compare field presence, primitive types, relation IDs, and body equality. Record types or lengths instead of copying private drafts or full article bodies.
3. Use `get_article_categories` and `get_files` with the linked record IDs when relation evidence is needed. For a cover, compare ID, MIME, size type and upload state. A file metadata response is sufficient for this check.
4. Inspect the local model, form, and MCP tool schema for defaults, constraints and required inputs. A read response establishes observed shape. Source inspection establishes the local implementation. Mark any differences, and keep deployed write behavior open when it has not been verified.
5. Log the date, source revision, calls used, observations, and open items in the vault. Keep credentials, signed links, and upload tickets out of the evidence record.

## Verified read sample

On 17 December 2026, all five read calls above succeeded against the existing example in [[Studio/Studio Article Schema]]. Detail and preview returned the same 5,910-character Markdown body. List omitted the body. Category and cover IDs matched between detail and preview and the separate entity lookups. The preview expanded the category body and detail omitted it. The file metadata reported `image/png`, a string byte count, and uploaded status. Local Studio HEAD was `f009494`. No cover bytes were retrieved. The sample confirms observed shapes for this record. Null, omitted fields and production-specific write behavior still need separate evidence.

## Public renderer check

Opened the already published [schema sample](https://www.cangokceaslan.com/yazi/nextjs-react-ssr-csr-isr-karsilastirma) in Google Chrome on 17 December 2026. The accessibility tree exposed the matching H1, the title-derived cover alt, the cover preview button, four code-copy controls, and a comparison table. This corroborates those visible features for that page.

The observed table's first row appeared as cells in Chrome's accessibility tree. Semantic header associations remain unverified. The sample also did not establish the empty-alt inline image fallback or clipboard behavior. Keep those distinct from the source findings in [[Studio/Studio Article Schema]]. No form or copy controls were used.

### Rendered HTML follow-up

A read-only DOM check in Chrome on 17 December 2026 confirmed one table with a single `thead` row and four `th` cells. The observed table has no `scope` attributes, body-row header cells, or HTML caption. The first row is marked as headers in the HTML despite the earlier accessibility-tree display. This check establishes the markup and does not establish how every assistive technology announces the table.

None of the ten H2–H4 headings in the article body had an ID, and the body had no fragment-only links. The published page included a canonical URL, `og:image`, `og:image:alt`, and a `summary_large_image` card. It had no Open Graph image width or height tags. Third-party card crops and clipboard behavior were not exercised. See [[Research/Studio Search Metadata]] for the local implementation.

### Published language signals

A read-only DOM check in Google Chrome on 17 December 2026 found `<html lang="tr">`, no `lang` on the article body element, Open Graph locale `tr_TR`, and `BlogPosting.inLanguage` of `tr-TR` on the existing Turkish sample. The local root and article layouts account for those values. A future English article can be authored in English in the vault, while the inspected public implementation has no per-article language field. The test does not establish behavior on a deployed English article. [W3C: Language of Page](https://www.w3.org/WAI/WCAG22/Understanding/language-of-page.html) explains how HTML language information helps user agents choose suitable processing and pronunciation.

### Narrow public rendering

In Chrome at a temporary viewport of 320 × 750 CSS pixels on 17 December 2026, the published sample's document width and scroll width were both 320 pixels. The article width and scroll width were both 288 pixels. The table wrapper was 288 pixels wide with 680 pixels of scrollable content and computed horizontal overflow set to `auto`. The wrapper exposed no explicit `tabindex`. That attribute observation does not establish keyboard reachability. The preview and clipboard controls were not activated, and the temporary viewport override was reset.

### Keyboard interaction at narrow width

A separate Chrome pass at 320 × 750 CSS pixels reached the cover preview button, all four code-copy controls, and the table wrapper using Tab. With focus on the table wrapper, one Right Arrow press increased its horizontal scroll offset from 0 to 40 pixels. Tab then moved focus out of the wrapper. The cover and copy buttons were not activated. These observations establish focus and table scrolling for this sample in the tested Chrome session. They do not establish control activation, focus visibility, or other browser behavior. The viewport override was reset.

### Cover preview keyboard activation

On the published sample in Chrome on 17 December 2026, Tab reached the cover button and Enter opened a dialog marked `aria-modal="true"`. Focus moved to the close button. Tab and Shift+Tab stayed on that button in the observed preview. Escape dismissed the dialog and returned focus to the opening button. These checks are consistent with the corresponding expectations in the [W3C APG modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/). They cover the existing cover preview in Chrome. Inline images and copy-button activation were not tested.

### Inline image coverage

On 17 December 2026, two additional published articles were inspected in Chrome to find a body image. Both returned zero images inside the article body. They therefore provide no live evidence about the inline renderer. The initial MCP list request was cancelled after it stopped producing results. No upload or article modification was attempted. [Public sample A](https://www.cangokceaslan.com/yazi/nextjs-ile-wordpress-api-kullanarak-blog-sitesi-nasil-yapilir), [public sample B](https://www.cangokceaslan.com/yazi/nextjs-full-stack-uygulama-rehberi)

When a suitable existing example is available, compare the authored alt text reported by a permitted read with the rendered image alt. Separately check the surrounding preview button's action name and keyboard behavior. An image with authored alt can verify preservation of that value. The empty-alt fallback requires an example with empty authored alt or a source-only finding. Link the exact checked example and state which cases it covers.
