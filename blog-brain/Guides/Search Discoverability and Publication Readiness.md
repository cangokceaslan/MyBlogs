---
tags:
  - editorial/seo
  - editorial/quality
  - workflow/publishing
---

# Search Discoverability and Publication Readiness

Apply this mandatory editorial standard to every new article and substantive update. Follow the verified findings in [[Research/Search Discoverability Evidence]], [[Research/SEO and Content Quality]] and [[Research/Studio Search Metadata]]. Search visibility depends on delivering useful, accurate material to a real reader, discoverable publication infrastructure and measured improvement. No ranking, indexing, Discover inclusion or AI-generated citation is guaranteed.

## 1. Choose a query and a reader outcome

- Record one primary search intent in the article brief: explanation, implementation, debugging, comparison, migration or decision. Use the reader's language and their likely level of technical knowledge.
- Inspect live search results for the main query in the resolved language. Record the date, locale, query, relevant result types, competing articles, unanswered questions and an original contribution. Search results differ by time and context. Do not invent keyword volumes, competition scores or ranking positions.
- Search Studio and the public article register for overlaps. Update an existing matching article when that better serves the reader. Create a separate article only when its intent or contribution is distinct. Map prerequisite, related and follow-up links using [[Guides/Content Relationships]].
- Plan the primary technical term and a short set of natural variants, entities, versions, error names or closely related concepts. Use them in meaningful places. Never set an artificial density, add irrelevant keyword variations or create multiple near-identical pages.
- Build the detailed staged outline around essential questions and a useful, original result. Keep verified code, observations, limitations and reproducible examples central. Follow [[Guides/Long-form Article Development]] and [[Guides/Technical Example Validation]].

## 2. Write search-ready article fields

| Field | Required editorial behavior |
| --- | --- |
| Title | Unique, descriptive, specific to the actual technology/problem and reader outcome. Put the identifying terms early. Preserve natural grammar and the actual version. Avoid clickbait, generic branding, repeated terms and an unsupported year. |
| Subtitle | Exactly three or four complete, concise sentences that summarize the article. Start directly with the central answer or problem and useful scope. State the method or distinctive finding, then the practical outcome or essential limitation. First approximately 155 characters must stand on their own as a useful metadata description because Studio shortens this field. Review the whole visible paragraph and the actual shortened preview. |
| Path | A unique, stable and descriptive slug, normally lowercase with hyphen-separated words. Verify the public route and collision status in Studio. Keep an existing article's URL unless a reviewed migration with redirects is needed. |
| Keywords | Distinct, relevant terms in Studio's comma-separated field. They support the site's taxonomy and metadata. Google web ranking ignores the meta keywords tag. Avoid padding and arbitrary keyword counts. |
| Category | Choose one verified existing category relevant to the primary intent. Record a missing category as unresolved. |
| Body | Give the useful answer early. Use one page H1 supplied by Studio, then descriptive H2/H3 sections in meaningful order, readable paragraphs, original examples and a topic-specific closing process overview. Place the final Sources table after the overview. |
| Visuals | Use the researched 1920 × 1080 cover and accessible, useful inline visuals. Use descriptive filenames, appropriate formats, natural alt text and contextual explanations. Verify actual crop, CDN access and readable share preview. |
| Video | Include only a relevant, verified YouTube embed when it adds value. Supply the written explanation in the article. |

The 3–4 sentence subtitle is a MyBlogs requirement. Google can generate a query-specific snippet from page content or metadata. A longer Studio summary is compatible with a useful short metadata excerpt when the first sentence makes the article's value clear. The 155-character cleaning limit and the 60-character brand-appending threshold observed in Studio source are local implementation behavior. They are not Google ranking limits.

## 3. Establish credibility, readability and links

- Apply the low-connector sentence standard in [[Guides/Concise Communication and Grammar]] across all authored fields. Check subject, predicate, agreement, natural word order, terminology and logical scope.
- Show actual author attribution where supported. Describe meaningful methodology, tested environments, versions and limitations. Distinguish direct observation from inference and documented behavior. Never fabricate tests, results, bylines, or endorsements.
- Put primary links beside material technical claims, then consolidate the exact used sources at the end as a title/link table using [[Guides/Technical Writing Craft#Public references table]]. Use verified internal links with descriptive anchors when they help the reader. Never publish internal vault links or unverified related article URLs.
- Write for people first. Google Search's AI Overviews and AI Mode build on normal search eligibility and quality practices. Favor unique explanations, clearly organized text and traceable evidence. Special AI-only markup, keyword stuffing, artificially chopped prose and unsubstantiated claims about llms.txt do not replace quality or indexing.

## 4. Verify technical publication readiness

Record actual observations, or mark checks pending when access or authorization is unavailable. These are website/platform checks, not extra Studio article fields. Route any implementation gap to the website owner. Do not change Studio or website configuration through an editorial handoff.

| Check | Evidence to capture |
| --- | --- |
| Crawl and index eligibility | Intended public article responds successfully, the main content is accessible, relevant crawler restrictions and noindex are compatible with intended publication. Use URL Inspection when authorized. Keep drafts private. |
| Canonical and discovery | Rendered canonical URL agrees with intended slug, internal links and sitemap. Published page appears in relevant navigation or related content. Check redirects before any URL migration. |
| Metadata and language | Inspect actual title, description, H1, lang, canonical, social card and Open Graph metadata. Check truncated subtitle against written summary. Record existing English article language limitations instead of claiming unsupported fields. |
| Structured data | Validate the actual BlogPosting/Article markup and relevant headline, image, author, dates and URL against visible page facts. Use Rich Results Test where appropriate. Do not invent properties or inject arbitrary JSON-LD into the Markdown. |
| Reader experience | Verify mobile and desktop layout, code blocks, tables, accessible images, readable headings, working links and no intrusive UI. Inspect page performance through PageSpeed Insights/Search Console when available. Good Core Web Vitals targets are LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1 at the 75th percentile where field data is available. |
| Discover and images | A meaningful high-quality image of at least 1200 px width and large image preview eligibility are useful. MyBlogs cover target already exceeds the width recommendation. Verify actual robots preview directive and image availability; no Discover inclusion is promised. |

Before handoff, review the exact accepted candidate against [[Templates/Article Quality Review]]. After an authorized save or publication, verify the rendered page, search metadata, source table and the actual saved fields following [[Studio/Studio Handoff]].

## 5. Measure after publication and maintain

Use [[Templates/Article Performance Review]] and [[Guides/Editorial Performance and Learning]]. Record an authorized Search Console baseline when data becomes available: query, page, impressions, clicks, CTR, average position, device/country filters and time period. Inspect indexing and canonical selection separately from traffic. Compare equivalent time windows after meaningful changes and identify seasonality, query mix, releases or site changes as possible confounders.

For an article with impressions but weak CTR, inspect the query intent and visible title/snippet first. For low visibility, inspect index eligibility, intent fit, originality, internal linking and technical barriers. For declining usefulness, verify affected versions, broken examples and outdated claims. Record the next check and relevant changes. Do not change publication dates without real content updates. Use [[Guides/Article Maintenance]].

Do not manufacture traffic data, rank guarantees or SEO scores. A quality review is a documented editorial decision. Visibility is an observed result after publication.
