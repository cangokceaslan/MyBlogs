---
tags:
  - studio/schema
---

# Studio Schema Evidence Record

English translation of the initial verification evidence. On 17 December 2026, `studio-cangokceaslan` ran read-only `list_articles`, `get_articles`, and `get_article_preview`. Detail and preview returned matching title, subtitle, path, category, cover, and Markdown. The list omitted the body. Rule details below came from local Studio code at `f009494`. See [[Studio/Studio Article Schema]] and [[Studio/Read-only Studio Verification]] for the current schema and repeated checks.

**Existing Studio record:** “Next.js ve React: SSR, CSR ve ISR Arasındaki Farklar ve Doğru Kullanım Alanları” (“Next.js and React: Differences Between SSR, CSR, and ISR and When to Use Them”), `684f10e232a5b78a64d442e8`.

| Field | MongoDB type and default | MCP write contract | Observed behavior |
| --- | --- | --- | --- |
| Title · `title` | String, null | Required on create, 1–300 characters after trimming. Optional on update. | Existing record title above. |
| Subtitle · `subtitle` | String, null | Optional string, at most 4096 characters. | Populated. The form uses a five-row textarea. |
| Categories · `category` | Single ObjectId → `ArticleCategories`, null | Optional 24-digit hex string or null. | Single select. Reads return an expanded object. Observed category “Frontend Geliştirme” (Frontend Development), `688e11bd8d44ff42b43a4101`. |
| Article URL · `path` | String, empty | Optional, trimmed 1–250 characters, Unicode letters or digits, underscores, and hyphens. | `nextjs-react-ssr-csr-isr-karsilastirma`, on public route `/yazi/{path}`. |
| Keywords · `keywords` | String, empty | Optional string up to 4096 characters. | The form expects comma-separated text, such as `Next.js, React, SSR, CSR, ISR`. |
| YouTube embed · `youtubeEmbedUrl` | String, null | Optional string up to 4096 characters. The MCP schema does not validate a URL pattern. | Empty in the sample. The public page displays video when it resolves an ID. |
| Cover · `cover` | Single ObjectId → `Files`, no explicit default | Optional 24-digit hex string or null. The REST handler's `if (cover)` means null does not clear an existing cover. | Expanded file on read, `688d0bd8d2e3e6a09b04389b`. |
| Body · `content` | String, empty | Optional Markdown up to 250,000 characters. | The editor uses `articles` as its folder. Sample length: 5,910 characters with Markdown headings and bold text. |

The Mongo fields above have no `required` flag, and the form fields showed no HTML `required` flag. The MCP update requires a valid ID and at least one defined field. The REST create route passes through the title; MCP applies its stricter title rules.

## Cover

Cover Image → Edit opens `UploadFilePopup` for a single raster image. The picker accepts `image/jpeg`, `image/png`, `image/gif`, `image/webp`, and `image/avif`. UI metadata passes `file: {name: string, ext: MIME string, size: number}` and `folder: "articles"`. The article stores the file's `_id`. The file record stores `size` as a string byte count, with `ext` observed as a MIME type, and includes `name`, `key`, `folder`, `url`, `isUploaded`, `firestoreId`, timestamps and version. Observed filename: `next-js-react-csr-ssr-isr.png`; MIME `image/png`; size `"278308"`; folder `articles`; uploaded `true`. No image bytes were retrieved.

Source contract: filename, optional folder and numeric byte count (1–104,857,600), then raw PUT to signed destination, then ticket completion and size/MIME verification, then associate the file ID. No upload was run.

## System and publication fields

| Field | Contract and observed value |
| --- | --- |
| `_id` | Mongo ObjectId, JSON string, required for MCP detail and preview. |
| `index` | Number, default 0, with the next index assigned on create. Sample 127. |
| `education` | Optional ObjectId → `Educations`. Absent from the sample and unavailable in the detail form and article MCP update. |
| `isPublished` | Boolean, default false, observed true. Required on publish, optional on update with publish scope. |
| `publishedAt` | Date, default null, ISO timestamp in JSON. MCP accepts optional ISO datetime or null. Sample `2025-08-01T18:49:59.877Z`. |
| `createdAt`, `updatedAt`, `__v` | Mongoose timestamps and numeric revision. Sample returned two ISO strings and 0. |

Detail expands category without the category body; preview includes it. The category's own `cover` is its own file relation. JSON import populates local form state. Save is a separate action.

## Open points

Production/source version equality, production slug uniqueness, external publication rules, a populated live YouTube field, and deployed write behavior were unverified. A short unique slug and standard embed URL are editorial conventions.

## Local source trail

`src/services/Articles/database/Articles.ts`, `src/services/Files/database/Files.ts`, `src/services/StudioMcp/{tools,uploads}.ts`, `src/app/api/studio/articles/[_id]/route.ts`, `src/screens/Studio/ArticleDetails/index.tsx`, `src/popups/UploadFilePopup/`, `src/utils/Files/rasterImages.ts`, `src/app/www/yazi/[path]/page.tsx`.
