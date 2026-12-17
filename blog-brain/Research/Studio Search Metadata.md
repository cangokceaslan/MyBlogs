# Studio Search Metadata

Use this note when reviewing the discoverability of an approved article handoff. The mapping below comes from local source inspection. Live rendered markup, indexing, and search result appearance were not checked.

| Input | Observed use | Editorial check |
| --- | --- | --- |
| Title | Article H1 and structured-data headline. The metadata helper appends the site name when the combined title fits its 60-character threshold. | Keep the promise clear near the beginning and consistent with the visible heading and opening. The local threshold governs whether the brand is appended. |
| Subtitle | Visible introduction and source for the metadata description, social description, and structured-data description. The SEO helper cleans and shortens it to at most 155 characters by default. | Put the useful distinction and scope early. Read it once as visible article copy, then check that its opening stands on its own as a summary. |
| Path | The canonical URL is built from the stored article path under `/yazi/`. | Confirm the intended slug and record any URL migration as a separate decision. |
| Keywords | Comma-separated input is trimmed and deduplicated for metadata and reused as article tags and structured-data keywords. | Use a short field value with distinct, relevant terms. Treat the site's metadata and Google web ranking as separate questions. |
| Cover | Supplies the Open Graph and structured-data image when present. | Use [[Guides/Visual Production]] to review the social crop and the body equivalent for any technical information. |
| Article language | The editorial brief can specify Turkish or English. The inspected article route uses the site-wide `tr-TR` constant for structured-data language and site-wide locale in Open Graph. | When English is requested, record this limitation in the handoff. Per-article language metadata would require a separate product change. |

Google can derive its title link from visible headings and other page text, and it builds snippets primarily from page content. It may choose the meta description when it describes the page more accurately for a query. Google’s own announcement says that the keywords meta tag is ignored for web ranking. Its supported-meta-tag reference lists the tags it recognizes. Keep visible title, subtitle, and opening aligned, and review them as promises to a reader. Sources verified in Google Chrome on 17 December 2026. [Google Search snippets](https://developers.google.com/search/docs/appearance/snippet), [Google on meta keywords](https://developers.google.com/search/blog/2009/09/google-does-not-use-keywords-meta-tag), [Supported metadata](https://developers.google.com/search/docs/crawling-indexing/special-tags), [Title link guidance](https://developers.google.com/search/docs/appearance/title-link)

Local evidence: `src/app/www/yazi/[path]/page.tsx`, `src/utils/Seo/index.ts`, and `src/screens/Landing/Article/index.tsx`. See [[Studio/Studio Article Schema]] and [[Studio/Studio Handoff]]. For publication and revision dates, see [[Guides/Article Maintenance]].
