# Language and Communication

The vault's working notes are in English. Resolve the output language from the user’s prompt for every task. An explicit output-language request takes precedence. Write all reader-facing content, including articles, titles, summaries, cover copy, diagram labels, captions and responses, in that language. Record its language code in the brief. Keep internal vault documentation in English and preserve exact product names, code symbols and quoted evidence. This guide records editorial preferences for blog copy, visual explanations, and communication about the work.

Apply [[Guides/Concise Communication and Grammar]] as a mandatory all-field gate. Minimize authored conjunctions, prepositions and postpositions, preserve essential grammatical and logical links, and rewrite defective sentences rather than deleting words mechanically. Apply the same rule to every output field, caption, table and metadata value. Use [[Guides/Author Voice and Writing Quality]] for the observed author profile and anti-AI-slop writing review.

## Clear sentences

- Start with the action, finding, or question the reader needs. Give each sentence one main job. Split a sentence when a condition, action, and result compete for attention.
- Prefer specific verbs. Say what was changed, measured, or observed. Name the conditions when they affect the outcome. Review nested clauses and redundant conjunction/postposition phrases. Split independent thoughts while retaining meaning and natural language flow.
- Use ordinary language that a technical reader would use in conversation. Keep author observations that explain a choice or reveal a surprise. Read the opening and transitions aloud in the target language.
- Put conditions before the instruction they affect. Give the next action or consequence immediately after the explanation.

For example, “Önbellek geçersiz kılma işleminin gerçekleştirilmesinin ardından görünümün yeniden değerlendirilmesi gerekmektedir” becomes “Önbelleği geçersiz kıldıktan sonra sayfayı yeniden kontrol edin.”

## Turkish alphabet policy

Use the 29-letter Turkish alphabet for authored Turkish words. The MyBlogs house style prohibits circumflex letters (â, î, û and their uppercase forms) and other non-Turkish letter variants in Turkish prose. Use forms such as “zeka”, “imkan” and “kağıt”. If removing a circumflex makes the meaning ambiguous, rewrite the phrase or choose an unambiguous Turkish expression, such as “devam ediyor” when describing an ongoing process. Keep standard Turkish letters ç, ğ, ı, İ, ö, ş and ü.

Apply this rule to every authored Turkish field, including headlines, subtitles, article body, keywords, captions, alternative text, cover copy, diagram labels and reader-facing messages. Preserve exact technical identifiers, URLs, established foreign technical terms, proper names and verbatim source quotations when their original spelling is necessary. Review the final rendered text and images for prohibited characters before acceptance.

## Turkish terminology

1. Use an established Turkish equivalent when it is natural for the intended reader and preserves the technical meaning.
2. When a suitable Turkish equivalent is unavailable, use the English term. Explain what it means briefly at first mention if the audience may be unfamiliar with it. Keep the same term throughout the article.
3. Preserve the exact spelling of API names, configuration keys, commands, code identifiers and quoted UI labels. Translate the explanation around them. Use backticks for code.
4. Define unfamiliar abbreviations on first use. Give the English equivalent in parentheses when readers are likely to encounter it in documentation or code. Keep one term for the rest of the article.
5. Match title, subtitle, body, captions and alt text to the article's language. In an English article, write idiomatic English throughout.

## Language pass for a technical article

| Text | Review decision |
| --- | --- |
| Explanations, instructions, title, subtitle, captions, and alt text | Write in the requested article language. Read a short section aloud and replace awkward translated phrasing with natural wording that keeps the same scope. |
| Commands, API symbols, filenames, and configuration keys | Copy spelling from the relevant version and use code formatting. Explain the role of the token in the surrounding sentence. |
| Interface labels and error output | Show the literal label or output from the observed version or locale, and explain what it means in the article language. Avoid translating text the reader must locate verbatim. |
| Terms with competing translations | Record the chosen form and the reason in the article brief if the choice affects a central claim. Use the same term in body copy, figures, and captions. |

The prompt-language policy is a Blog Brain editorial decision. Microsoft lists a Turkish localization guide as a product-language reference. Google Developer Documentation supports a conversational tone and distinct code styling. The source pages and the Turkish guide listing were checked in Chrome on 17 December 2026. [Microsoft localization style guides](https://learn.microsoft.com/en-us/globalization/reference/microsoft-style-guides), [Google voice and tone](https://developers.google.com/style/tone), [Google code in text](https://developers.google.com/style/code-in-text)

## Working with the reader

Address the reader directly where they have a choice to make or an action to take. Use first person for observations the author made. In project updates, state the result first, its evidence, and any decision or unresolved point that affects the next step. Choose the shortest complete answer, using [[Guides/Concise Communication and Grammar#4. Communication output structure]]. Give technical detail where it helps the reader verify or act.

When shortening a passage, confirm that versions, conditions, and limitations still apply to the same claim. See [[Research/Writing and Visual Source Checks|the directly verified guidance]] and [[Research/Communication-Style-Side|the communication research note]] for the Side chat’s review questions and existing source trail. Apply these checks with [[Research/Technical Blog Voice]] and record substantial terminology or clarity issues in [[Templates/Peer Review]].
