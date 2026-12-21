# Communication Style for Technical Blog Writing

This note is based only on the existing local Blog Brain notes. Updated operational guidance and a source-verified grammar review are now in [[Guides/Concise Communication and Grammar]] and [[Research/Language and Communication Quality Research]]. No new source was verified in this session because Chrome automation was unavailable. The source links below are retained from the existing notes and should be rechecked in Chrome before they are treated as newly confirmed guidance.

## Editorial goals

Technical accuracy and a blog-like voice can work together. The explanation should feel like a knowledgeable person helping a reader understand a real problem. Keep the author's experience when it explains why a question matters, how an observation changed the understanding, or why one implementation choice was made. Remove personal detail that does not help the reader.

The original research assumed a Turkish-first policy. The current output-language policy is defined in [[Guides/Language and Communication]] and follows the user’s prompt. Keep technical terms in English when Turkish has no established or useful equivalent. When a Turkish term exists and is clear to the intended reader, prefer it and introduce the English term once in parentheses when the distinction matters.

## Short, explanatory sentences

- Give each sentence one main job. Split a sentence when it contains a definition, a condition, and a consequence that the reader must hold in memory at the same time.
- Put the actor and action close together. Prefer “Sunucu veriyi önbelleğe alır” over a longer passive construction when the actor is known.
- Put the important result near the beginning. Follow it with the reason, example, or limitation.
- Remove introductory phrases that delay the point. Keep a short transition when it shows the relationship between two ideas.
- Use a paragraph for one connected idea. Start a new paragraph when the question, evidence, or decision changes.

Example:

> Long, dense version: “Bu yöntemin, veri kaynağının güncellenme sıklığına ve kullanıcıların güncel veriyi görme gereksinimine bağlı olarak farklı sonuçlar üretebilmesi nedeniyle, önbellek süresini belirlemeden önce kullanım senaryosunu incelemek gerekir.”
>
> Clearer version: “Önbellek süresini kullanım senaryosuna göre belirleyin. Veri sık değişiyorsa kısa bir süre seçin. Kullanıcıların hemen güncel veriyi görmesi gerekiyorsa önbelleği ayrıca geçersiz kılın.”

The local Google Technical Writing note recommends reading a draft aloud, checking the reader's perspective, exposing assumptions, and shortening long sentences. See [[Research/Blog Writing Research]] and [[Research/Technical Blog Voice]].

## Natural conversation without losing precision

- Address the reader directly when giving an action or a check. “Önce sürümü kontrol edin” is clearer than an impersonal instruction.
- Use first person for an actual observation, test, or decision. Do not use it to make an unsupported general claim.
- Give the reader a reason to continue. Open with a result, a question they can test, or a concrete observation that explains the investigation.
- Anticipate a likely question after an example. Answer it briefly or link to the section that handles it.
- Treat feedback as evidence. Record a specific correction, configuration, or example a reader supplied. Do not turn an individual comment into a universal rule without checking it.
- Keep the tone warm and direct. Avoid sales language, exaggerated certainty, and conversational filler that does not move the explanation forward.

Julia Evans's existing local research emphasizes real conversations, useful examples, writing for actual people, and learning from corrections. The Blog Brain workflow already applies this through an opening observation, a reader payoff, and a two-pass technical/blog review. See [[Research/Technical Blog Voice]] and [[Research/Technical Blogging Practices]].

## Careful terminology

Use a term consistently after choosing it. Define an abbreviation at first use unless the intended reader is certain to know it. Do not alternate between a translated term and its English form without explaining whether they mean the same thing.

Use this decision order:

1. Is there a common Turkish term that accurately names the concept? Use it.
2. Is the English term the name of an API, product, protocol, file format, code symbol, or established technical concept? Keep the English form.
3. Would a translation hide an important distinction? Keep the English term and explain it in Turkish on first use.
4. Is the term still ambiguous? Give a short definition and a concrete example before using it repeatedly.

Examples:

- “önbellek (cache)” on first use when the article is aimed at readers who may know the English term.
- `revalidateTag` as the API name, followed by what it does in the surrounding Turkish sentence.
- “sunucu tarafında oluşturma (server-side rendering, SSR)” on first use, then “SSR” after the meaning is established.
- “build” can remain in English when it refers to a project command or pipeline stage. Explain the project-specific meaning instead of forcing an unfamiliar translation.

Avoid unexplained jargon, ornamental synonyms, and keyword repetition. A keyword belongs where it helps the reader understand the subject. It should not replace a precise sentence.

## Sentence and terminology review

Read the opening, headings, transitions, and examples aloud in the target language. Mark any sentence that needs to be read twice. For each mark, ask whether the problem is length, an undefined term, a hidden assumption, or a missing relationship between ideas.

| Check | Pass condition |
| --- | --- |
| Sentence purpose | Each sentence has one clear main action, claim, or explanation. |
| Reader direction | Instructions name the reader's next action and its reason. |
| Natural voice | First-person detail comes from an actual observation or decision. |
| Terminology | Turkish terms, English terms, and abbreviations are introduced and used consistently. |
| Scope | General claims are separated from one environment, version, or author's observation. |
| Flow | Each paragraph follows from the previous one without filler or abrupt jumps. |
| Technical truth | Shortening the prose has not removed a prerequisite, caveat, or important condition. |

Apply this note with [[Research/Technical Blog Voice]], [[Research/Blog Writing Research]], and [[Guides/Editorial Workflow]]. The translated source notes are [[Research/Source Notes/Blog Writing Side Chat]] and [[Research/Source Notes/Blog Writing Initial Research]].

## Existing local source trail

These links were already present in the local notes. They are listed here for traceability, not as sources newly verified in this session:

- [Google Technical Writing — Audience](https://developers.google.com/tech-writing/one/audience)
- [Google Technical Writing — Self-editing](https://developers.google.com/tech-writing/two/editing)
- [Google Technical Writing — Documents](https://developers.google.com/tech-writing/one/documents)
- [Julia Evans — Measuring a blog's success](https://jvns.ca/blog/2018/02/20/measuring-blog-success/)
- [Julia Evans — Some tactics for writing in public](https://jvns.ca/blog/2023/08/07/tactics-for-writing-in-public/)
- [Julia Evans — Blog about what you've struggled with](https://jvns.ca/blog/2021/05/24/blog-about-what-you-ve-struggled-with/)
- [Nielsen Norman Group — How users read on the web](https://www.nngroup.com/articles/how-users-read-on-the-web/)
