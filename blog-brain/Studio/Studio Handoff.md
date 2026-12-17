# Studio Handoff

Prepare a local handoff in the [[Templates/Article Brief#Handoff record|article brief’s handoff record]]. Tie the decision to the reviewed revision and list any unresolved issues. Live draft work and publication are separately authorized operations.

1. **Identify the destination.** Record a new-draft request or an existing article ID. Use read-only list, detail, or preview to confirm an existing target and inspect path collisions. Stop on ambiguity.
2. **Map the fields.** Use [[Studio/Studio Article Schema]]. Copy title, subtitle, single category ID, path segment, comma-separated keywords, optional video URL and Markdown body. Move only the body from the article note into `content`. Exclude frontmatter, wikilinks, review notes, and local asset paths.
3. **Prepare media.** Use [[Guides/Visual Production]]. The cover picker attaches a completed file ID. The Markdown editor's image control inserts a CDN URL inside `![alt](<url>)` after it validates the source origin and completed upload status. Keep alt text descriptive and review any filename-derived default.
4. **Review the preview after any later authorized save.** Verify the same record ID, category, title, headings, code fences, notes on source versions, links, images, alt text, responsive crop and YouTube display. For an update, compare submitted fields and refreshed detail. Keep the result in the article note.
5. **Publication is a separate decision.** Leave the draft state in the handoff record until the user authorizes publication. A preview result only confirms what was previewed.

Review links before exporting the body. Keep Obsidian links to research and review notes in the vault. For public source citations and related articles, use readable Markdown link text and verify the destination, heading anchor, and version. In the inspected article renderer, absolute HTTP(S) links receive a new-tab target, including same-site absolute links. A verified root-relative public route avoids that rule for same-site article links. The live link behavior remains untested here. See [[Research/SEO and Content Quality#Links that help readers and support claims|the link review guidance]]. Source: `src/screens/Landing/Article/index.tsx`.

For same-page heading links, verify the rendered target. Browser fragments depend on an actual anchor or element ID. The inspected public renderer configures `rehypeRaw` and `remarkGfm` with no explicit heading-slug plugin. The [[Studio/Read-only Studio Verification#Rendered HTML follow-up|public sample]] also had no IDs on body headings. Verify any anchor against its rendered target before using it in a handoff. [MDN URI fragment reference](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment)

For tables, check on a narrow viewport and confirm that the essential conclusion is available in prose. The inspected article stylesheet wraps tables in horizontal overflow and gives the table a 680 px minimum width. In an authorized preview, verify actual header associations where comparisons depend on them. The inspected public sample had a column header row and no body-row headers or caption. See [[Studio/Read-only Studio Verification]] for current evidence limits.

Before handing off, use [[Research/Studio Search Metadata]] to check the subtitle summary, canonical path, and the site-wide metadata language limitation for English copy.

Prefer the Studio detail form for operator review. The source has a JSON import option that merges a parsed file into local form state before Save. Check the visible fields after import, especially the category and cover relation. For a future API/MCP handoff, supply only changed fields and use a verified ID. After an ambiguous response, read current state before repeating any write or upload. Signed addresses and upload tickets belong only to the authorized transfer session.

Source for inline image behavior: Studio `src/components/MarkdownEditor/index.tsx`. Upload and metadata evidence is in the schema note.
