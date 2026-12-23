---
tags:
  - editorial/writing
  - editorial/quality
---

# Technical Writing Craft

Apply this guide alongside [[Guides/Author Voice and Writing Quality]], [[Guides/Language and Communication]], [[Guides/Concise Communication and Grammar]] and [[Guides/Article Structure and Narrative]]. Keep vault guidance in English and published copy in the user's resolved output language. Use the source author's practical technical educator tone, not another writer's exact voice.

## Detailed staged technical explanation

Apply [[Guides/Long-form Article Development]] to article depth, prerequisites, staged mechanisms and implementation, examples, success checks and relevant failure handling. Clarify what changes and why at each stage. The final topic-specific process overview connects the reader journey and verification points. A full candidate must pass [[Guides/Article Evaluation and Rewrite]].

## Title, subtitle and visible structure

- Identify the specific technology or problem and the reader benefit. A result-based, question-led or specific explanatory title can all work. Avoid unproven superlatives, misleading scope, clickbait, arbitrary years and repeated keywords.
- The Studio subtitle is a self-contained summary of exactly **three or four complete sentences** in the resolved article language. Sentence one gives the central problem or answer and scope. The following sentences give the mechanism or distinctive contribution and reader outcome, with a fourth sentence for a meaningful limitation or decision when useful. Put the essential description in the first approximately 155 characters for Studio metadata. Do not repeat the title, use filler, or promise material absent from the body. The whole visible subtitle must pass the grammar gate and the truncated metadata preview. See [[Guides/Search Discoverability and Publication Readiness]].
- Write H2/H3 headings in natural sentence case appropriate to the output language, with meaningful technical words up front. Use question headings when they naturally match a reader's problem. Do not add headings such as “Introduction”, “Benefits”, “Detailed explanation” or “Conclusion” automatically.
- Read only the title, subtitle, headings, first sentence of each section and captions. A scanning reader should be able to find the answer, example, constraints and result. Add a table of contents only if useful for a long piece and the actual anchors render correctly.

### Subtitle calibration example

Illustrative Turkish summary for an article explaining API latency measurement. Use an actual verified example in the article.

> Bir API isteğinin süresi gecikmenin kaynağını her zaman göstermez. Bu yazıda istemci süresini sunucu ölçümünden ayırmayı öğreneceksin. Örnek isteklerle ölçüm noktalarını belirleyeceksin. Sonuçları aynı koşullarda karşılaştırabileceksin.

The four sentences form one concise summary. Each has a clear job. The opening identifies the mechanism within the metadata budget, and the last two sentences describe the practical work and outcome. An article-specific summary must match the actual verified body and chosen reader address.

## Paragraphs and sentence-level craft

- Give each paragraph one main idea or logical unit. Start with a meaningful claim, action, result, observation or relevant question. Follow it with the explanation, evidence, example or condition that makes it useful.
- Prefer active verbs, specific subjects and concrete actions. Split sentences when they contain multiple unrelated decisions, nested caveats or too many technical terms. Review unnecessary connectors, nominalized phrases and long participle chains to preserve one main thought per sentence. Perform the localized spelling and punctuation check in [[Guides/Concise Communication and Grammar]]. Vary sentence length naturally; avoid turning prose into disconnected fragments.
- Give enough context for a new term to make sense. Expand an unfamiliar acronym at first use, then use the same term consistently. Preserve exact API names, commands, filenames, flags, error strings and product casing in code formatting.
- State what changed, why it matters, and how the reader can verify or use it. Qualify claims where version, environment or configuration affects the outcome. When a comparison matters, name the alternatives and condition for choosing each.
- Use one consistent form of address within an article, appropriate to the audience. In Turkish, maintain natural fluent developer language, appropriate apostrophes and diacritics, and consistent second-person singular or polite plural. Do not translate terms literally if the normal technical name is clearer.
- Vary paragraphs, lists and examples according to meaning. Use bullets for independent scan-friendly items, ordered lists for actual sequences, and tables for comparable values or alternatives. Avoid an entire article of bold lead-ins, bullet lists, isolated one-line paragraphs or repeated identical section structures.
- Use bold sparingly to highlight actual key decisions or short labels, italic for limited emphasis, and inline code for code-related tokens. Prefer semantic Markdown and normal links over inline visual styling. Avoid unnecessary emoji, marketing adjectives, motivational endings and decorative separators.

## Writing with a human reasoning process

- Explain the concrete reason behind a recommendation, especially when a simpler or more familiar approach exists. Share a genuine observation or experiment when available; attribute another author's observation to that author.
- Expose the turning point in an investigation and the piece of evidence that changed the conclusion. If an attempted approach failed, describe what it taught and why it was discarded only when it actually happened.
- A useful analogy explains an unfamiliar behavior without inventing its internals. State the relevant mapping and important limit. Follow with the actual technical mechanism.
- Explain the technical concept and its behavior before introducing a supporting code example. Prefer a compact relevant example over many unrelated snippets or an extended fictional case. Explain the important lines, output and why the change works. The reader should know what to inspect before they run or compare the example.
- Do not write separate prose that merely paraphrases every code line or table row. Use prose to explain the result, implications, limits and relevant next decision.

## Worked micro-edits

The Turkish examples below are original illustrative editing exercises, not published author quotations or observed test outcomes.

| Weak draft | Stronger direction | Reason |
| --- | --- | --- |
| “Günümüzde modern uygulamalarda performans kritik bir öneme sahiptir.” | “Aynı sorgu her istekte veritabanına gidiyorsa, önce sorgunun ne sıklıkta tekrarlandığını ve ne kadar sürdüğünü ölç.” | Names the problem and next observation instead of a generic introduction. |
| “Bu, çok güçlü ve verimli çözüm sayesinde uygulamanızı daha iyi hale getirir.” | “Önbellekte bulunan sonuç için veritabanı sorgusunu atlayabilirsin. Sonucun ne kadar süre güncel kalması gerektiği ise ayrı bir karar.” | Explains behavior and constraint rather than promotional adjectives. |
| “Aşağıdaki kodu kullanarak bu işlemi gerçekleştirebilirsiniz.” | “Şimdi kayan kartların merkezde durmasını sağlamak için kapsayıcıya `scroll-snap-type` özelliğini ekle.” | Names the action and local code concept. |
| “Avantajları” | “Cache hit olduğunda hangi sorguyu atlıyoruz?” | Heading helps a scanning reader understand a concrete question. |
| “Sonuç olarak bu harika teknolojiyi kullanarak projelerinizi bir üst seviyeye taşıyabilirsiniz.” | “Bu yaklaşımı tekrarlanan sorgular için değerlendir. Verinin güncellik sınırını belirledikten sonra önbellek isabet oranını ve sorgu yükünü ölç.” | Ends with a concrete decision and verification. |

Examples use hypothetical contexts. Verify technical details in the actual article before publication.

## Formatting for the actual publishing system

- The Studio title becomes the visible article heading. Keep the publication Markdown body free of a repeated H1 and internal metadata. Start with the useful opening.
- Use ordinary Markdown headings, paragraphs, fenced code with appropriate language, numbered steps, lists and readable links. Review tables and code fences at a narrow viewport. Label code fragments and output. Include copyable commands rather than images containing the only copy.
- Link the specific supporting document or version using meaningful link text. Add a related article when it helps the reader continue or understand a prerequisite. Keep Obsidian-only wikilinks out of the Studio body.
- Place figures and captions beside the claim or concept they explain. Use alt text and adjacent explanation for technical visuals. For interactive examples, confirm available renderer support first or use an accessible static series, code-and-output pair, or link to an openly available verified demo. Do not presume arbitrary JSX/MDX, scripts or heading anchors work in Studio.

Use [[Templates/Article Quality Review]] to perform the separate skimming, paragraph, localization and rendered checks. Sources: [Google Technical Writing paragraphs](https://developers.google.com/tech-writing/one/paragraphs), [Google self-editing](https://developers.google.com/tech-writing/two/editing), [NN/g scanning](https://www.nngroup.com/articles/layer-cake-pattern-scanning/), [Vercel copywriting guidelines](https://vercel.com/design/guidelines#copywriting), [[Studio/Studio Handoff]].

## Public references table

Every complete article and substantive revision ends with a public bibliography section titled **Sources** in English, **Kaynakça** in Turkish, or its natural equivalent in the article language. Preserve the subject-specific process overview as the last narrative section. Put the bibliography immediately after it as the final body section. Do not add a generic Conclusion or Sonuç heading.

Use a simple Markdown table with exactly these two functional columns, localized to the article language. Give the verified source's accurate title or a faithful concise title and a working clickable Markdown link.

| Source title | Link |
| --- | --- |
| Google Technical Writing — Short sentences | [Short sentences](https://developers.google.com/tech-writing/one/short-sentences) |

This row illustrates the required format using a verified source. Include it in an article only if it actually supports that article. Use distinct, descriptive link text or the readable source URL in the Link column. Include every distinct external source used as article evidence, deduplicate identical destinations, preserve section/version anchors when meaningful, and order by first relevant use or logical reading order. Verify the title and destination together. Keep the source links near the supported claims as well. Internal editorial notes, access tokens, unverified URLs and unused sources stay outside the published table. Do not turn reader-facing related articles into evidence citations unless they support a claim. Review Markdown rendering and narrow layout through [[Studio/Studio Handoff]].
