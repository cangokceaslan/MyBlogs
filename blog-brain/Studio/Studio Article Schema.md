---
aliases:
  - Studio Hub
tags:
  - studio/schema
---

# Studio Article Schema

Verified on 17 December 2026 with read-only `list_articles`, `get_articles`, and `get_article_preview`, and local Studio source at `f009494`. The example is “Next.js ve React: SSR, CSR ve ISR Arasındaki Farklar ve Doğru Kullanım Alanları” (`684f10e232a5b78a64d442e8`). See [[Studio/Studio Schema Evidence Record|the translated verification evidence]] for the full evidence record and source paths.

Repeat the field and relation checks using [[Studio/Read-only Studio Verification]].

| Field | MongoDB type and default | MCP and observed behavior |
| --- | --- | --- |
| Title · `title` | String, null | Required to create over MCP. Trimmed 1–300 characters. Optional on update. |
| Subtitle · `subtitle` | String, null | Optional string, up to 4096 characters. Studio uses a textarea. MyBlogs requires a 3–4 sentence article summary; this is an editorial requirement, not an MCP schema constraint. See [[Guides/Search Discoverability and Publication Readiness]]. |
| Categories · `category` | One ObjectId → `ArticleCategories`, null | Optional 24-digit hex string or null. Single selection. Expanded object on reads, with category body additionally included in preview. Example `688e11bd8d44ff42b43a4101`, Frontend Geliştirme. |
| Article URL · `path` | String, empty | Optional trimmed string, 1–250 characters, Unicode letters/numbers, underscores and hyphens. Public route `/yazi/{path}`. Example `nextjs-react-ssr-csr-isr-karsilastirma`. |
| Keywords · `keywords` | String, empty | Optional text up to 4096 characters. Studio expects comma-separated text. |
| YouTube embed · `youtubeEmbedUrl` | String, null | Optional text up to 4096 characters. MCP does not enforce a URL pattern. Example is empty. The public renderer needs a resolvable video ID. |
| Cover · `cover` | One ObjectId → `Files`, no explicit default | Optional 24-digit hex string or null in MCP. The REST handler checks truthiness, so null does not clear an existing cover. Expanded file on reads. Example ID `688d0bd8d2e3e6a09b04389b`. |
| Body · `content` | String, empty | Optional Markdown up to 250,000 characters. Example detail and preview returned 5,910 characters. List omits body. Images use the `articles` folder. |

These Mongo fields have no `required` flag, and the detail form has no HTML `required` on them. MCP updates require the article ID and at least one allowed field. REST creation passes the title through, while MCP applies its own stricter rules.

| System field | Contract |
| --- | --- |
| `_id` | Mongo ObjectId, JSON string, mandatory for detail/preview |
| `index` | Number, default 0, next value assigned at creation, observed 127 |
| `education` | Optional ObjectId → `Educations`; absent in example and unavailable in the detail form and article MCP update |
| `isPublished` | Boolean, default false, observed true, mandatory for publish tool and exposed on MCP update only with publish scope |
| `publishedAt` | Date, default null, optional ISO datetime with offset or null in MCP, observed `2025-08-01T18:49:59.877Z` |
| `createdAt`, `updatedAt`, `__v` | Timestamp strings in JSON and numeric document version |

**Cover data.** Studio's Cover Image picker allows one raster image in `articles`. MIME types are JPEG, PNG, GIF, WebP and AVIF. UI upload metadata contains `folder` and `file: {name, ext, size}`, with MIME in `ext` and byte count as a number. The file record stores byte count as a string and includes name, MIME/format, folder, key, CDN URL, upload state, legacy ID, timestamps and version. Example `next-js-react-csr-ssr-isr.png`, `image/png`, `"278308"`, `articles`, uploaded. The category's own cover is a separate file relation. No image bytes were retrieved.

**MCP upload contract.** Start with filename, optional folder and integer bytes in the range 1–104,857,600, PUT raw bytes to the signed destination with the returned headers, then complete with the ticket so size and MIME can be verified. Attach the resulting file ID to the cover field. The Studio JSON import merges parsed data into the form before a separate save.

**Open.** Live/source version equivalence, production `path` uniqueness, external publication requirements, and behavior with a populated live YouTube field or write request were untested. A short unique slug and standard YouTube embed URL are editorial conventions.

**Cover accessibility.** In the inspected source, the public article detail derives cover alt from the article title. The article card and YouTube fallback also compute their own title-based alt. The cover relation carries a file ID and the inspected field contracts expose no custom cover-alt property. Inline image alt belongs in Markdown. Source paths: `src/screens/Landing/Article/index.tsx`, `src/components/Landing/ArticleCard/index.tsx`, and `src/components/Landing/ArticleYoutubePlayer/index.tsx`. The live renderer was not tested in this review.

**Inline rendering.** The inspected public article uses `ReactMarkdown` with `remark-gfm`. Its image renderer wraps inline images in a preview button and replaces empty alt text with title-derived fallback text. Avoid relying on empty Markdown alt to make an inline Studio image decorative. Fenced examples mapped to `CodeBlock` expose a copy button for the rendered block text. Clearly identify excerpts and keep runnable examples complete. Sources: `src/screens/Landing/Article/index.tsx` and `src/components/CodeBlock/index.tsx`. These behaviors were inspected in source. A live preview was outside this review.

From the schema, open [[Studio/Studio Handoff]] to prepare a local package or [[Research/Studio Search Metadata]] to check how fields feed the public renderer.
