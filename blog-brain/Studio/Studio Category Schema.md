---
tags:
  - studio/schema
  - studio/categories
---

# Studio Category Schema

Category cover production must pass [[Guides/Category Cover Art Direction]] before upload.


Verified on 23 December 2026 using read-only Studio MCP category list and detail responses for all seven live categories, current exposed create/update tool declarations, and the local Studio source at `44854fd`. See [[Studio/Studio Category Dataset]] for the complete baseline and [[Guides/Category Creation and Taxonomy]] for the workflow.

| Field | Current contract and editorial requirement |
| --- | --- |
| `title` | Required by the create tool. Trimmed string, 1–300 characters in inspected source. A clear durable domain title. |
| `path` | Unique, stable public route fragment used by `/kategori/{path}`. Current validator permits Unicode letters/numbers, underscore and hyphen, 1–250 characters; house style uses lowercase ASCII and hyphens. Check published and draft categories for collisions. The observed database index is not declared unique. |
| `content` | Markdown body, maximum 250,000 characters in inspected source. The public category metadata description uses this content. Write a self-contained introduction with useful first sentence and scope boundaries. |
| `keywords` | Comma-separated string, maximum 4,096 characters in inspected source. Use relevant natural search terms; avoid duplicate variants and unrelated brands. |
| `cover` | One verified uploaded file ObjectId, 24 hexadecimal characters. All seven observed covers are PNG files in `article-categories`. Use a category-specific cover and validate actual upload. |
| `isPublished` | Defaults false. All seven observed categories are published. Automatically create an unpublished category draft; publish only when explicitly requested. |
| `publishedAt` | Date. Creation model sets a default date even for an unpublished record; treat `isPublished` as the publication state. |
| `slug`, `sortValue`, `education`, `firestoreId` | System/optional fields. All current slugs and education relations were null, and sortValue was 0. Do not invent values or set fields unavailable in the live tool contract. |

The inspected source exposes more fields than the currently connected tool declaration. Use the live MCP tool parameter schema at execution time. The stable creation sequence is:

1. `list_article_categories`, up to 50 per page, until every record is read. Include drafts.
2. `get_article_categories({id})` for relevant overlaps; `list_articles` for actual assignments.
3. Research and prepare the complete category payload and original cover. Recheck for duplicates immediately before creating.
4. For a new category cover, `begin_file_upload` with the actual filename, byte count and folder `article-categories`; PUT real bytes using returned headers; `complete_file_upload`; verify the uploaded file using available file detail tools. Use its actual ID as `cover`. Keep signed URLs and tickets private.
5. Call `create_article_categories({title})` once, then `update_article_categories({id, fields:{title,path,content,keywords,cover}})` with the returned category ID. Do not send article-only fields such as subtitle, category or YouTube embed.
6. Read back with `get_article_categories({id})` and re-list categories. Compare every saved field, cover relation and unpublished state. If a write response is ambiguous, read before retrying and reuse the exact verified draft and uploaded file. If access fails technically, use the authorized Studio UI with the same identity and verify saved state.

Source evidence: local Studio `src/services/ArticleCategories/database/ArticleCategories.ts`, `src/services/StudioMcp/contentFields.ts`, `src/services/StudioMcp/tools.ts`, `src/screens/Studio/ArticleCategoriesDetail/index.tsx`, and `src/app/www/kategori/[path]/page.tsx`. Public route and metadata logic are source observations; live writes and publication were not tested in this research.
