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
- The subtitle is a self-contained, concise value statement. It adds the relevant outcome, conditions or what will be learned. Keep the central promise consistent with the opening and cover. Never introduce a claim absent from the article.
- Write H2/H3 headings in natural sentence case appropriate to the output language, with meaningful technical words up front. Use question headings when they naturally match a reader's problem. Do not add headings such as “Introduction”, “Benefits”, “Detailed explanation” or “Conclusion” automatically.
- Read only the title, subtitle, headings, first sentence of each section and captions. A scanning reader should be able to find the answer, example, constraints and result. Add a table of contents only if useful for a long piece and the actual anchors render correctly.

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
- Prefer one strong illustrative code example over many unrelated snippets. Explain the important lines, output and why the change works. The reader should know what to inspect before they run or compare the example.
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
