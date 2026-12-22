---
tags:
  - editorial/writing
  - editorial/quality
---

# Natural Technical Writing Standard

Apply this mandatory standard to new articles, updates, category descriptions, summaries, metadata, captions, alt text and other authored fields. It extends [[Guides/Author Voice and Writing Quality]], [[Guides/Concise Communication and Grammar]] and [[Guides/Technical Writing Craft]]. The research and observed MyBlogs examples are documented in [[Research/Natural Technical Writing Research]].

## From evidence to an individual article

1. Identify one concrete reader problem, the relevant technical context and the decision or result the reader needs. Inspect authoritative material before drafting. Record the scope, versions, claims, uncertainties and original contribution in the brief.
2. Choose the narrative structure appropriate to the problem. A debugging article follows symptoms, diagnosis, correction and verification. A tutorial follows prerequisites, implementation, observed or expected behavior and failure handling. A comparison explains criteria, trade-offs and the circumstances behind a choice.
3. Build each section around an actual mechanism, decision, example or reader question. Explain why the step matters, what changes and how the reader can verify it. Use real observations with their provenance, label hypothetical examples clearly and distinguish expected results from executed tests.
4. Develop the full article using [[Guides/Long-form Article Development]]. Give complex steps sufficient space. The length follows the technical scope and reader's needs.
5. Reread the complete draft from the reader's perspective. Compare its opening, structure and tone with relevant published MyBlogs examples. Preserve the author's practical teaching voice and adapt the structure to the new subject.

## Recognizable writing defects and corrections

| Review signal | Required editing action |
| --- | --- |
| Generic introduction about technology changing, growing importance or the modern world | Begin with the specific observable problem, requirement, decision or useful result. |
| Abstract praise, such as powerful, seamless, revolutionary, efficient or invaluable | Name the behavior, input, output, constraint or measured result that supports the claim. Remove praise without evidence. |
| Repeated canned transitions, rhetorical questions or formulaic contrast pairs | Use the actual logical relationship between ideas. Connect adjoining sentences through the subject or mechanism when it is clear. |
| Sections that all begin with a definition and end with a summary | Choose the explanation order that fits each section. Remove redundant recaps. |
| Mechanical sentence cadence or uniformly structured paragraphs | Read aloud. Split overloaded sentences and combine closely related fragments where grammar and reasoning permit. Paragraph length follows the idea. |
| Lists of three, repeated paired constructions or excessive headings used by habit | Use prose, steps, bullets or a comparison table according to how the reader uses the information. |
| Repetition of the title, subtitle, introduction or earlier claim | Give each passage a distinct job. Retain repetition only when needed to understand a later decision or procedure. |
| Vague nouns, passive actors, awkward word order or translated English idioms | Identify the actual actor and action. Rewrite in natural target-language syntax while retaining precise technical terms. |
| Unsupported anecdotes, invented measurements, first-person claims or fabricated sources | Recover the evidence, label a plausible example as hypothetical, or remove the claim. |
| Paragraph that could fit a completely unrelated technical topic | Replace it with topic-specific explanation, a supported example or a useful decision. |

These are contextual review signals. A phrase can be appropriate when it provides necessary meaning. Mechanical word substitutions, random punctuation, artificial mistakes, forced sentence-length patterns and fake anecdotes damage the writing. Preserve exact terminology and the author's genuine position. Use a consistent level of formality and direct address appropriate to the article.

## Turkish language pass

Apply the 29-letter alphabet and grammar rules in [[Guides/Language and Communication]]. Use the minimum conjunctions and postpositions required for clear, complete sentences. Preserve conditions, causality, exceptions and technical qualifications. Select natural Turkish predicates and established terminology. Exact source titles, product names and code identifiers follow their original spelling. Avoid literal English syntax, repeated sentence openings and unnecessary formal expressions.

The following are invented editing examples, with no claim of executed tests or personal experience.

| Generic draft | More specific Turkish wording |
| --- | --- |
| Günümüzde önbellekleme, modern uygulamalar için büyük önem taşımaktadır. | Bir ürünün detay sayfası aynı veriyi sık sık okuyorsa önbellek, veritabanına giden sorgu sayısını azaltabilir. |
| Bu sayede sistem daha verimli ve performanslı bir yapıya kavuşur. | Redis anahtarına 60 saniyelik TTL verildiğini düşünün. Anahtarın süresi dolduğunda sonraki okuma önbellekte değeri bulamaz. Uygulama bu durumda veriyi kaynaktan tekrar alabilir. |
| Prompt testleri sadece kaliteyi artırmakla kalmaz, aynı zamanda güvenilirliği de sağlar. | Bir prompt değişikliği örneklerden birini düzeltirken başka bir çıktıda zorunlu JSON alanını kaldırabilir. İki sürümü aynı test girdileriyle karşılaştırın. |
| Sonuç olarak, bu güçlü yaklaşım sayesinde daha sürdürülebilir bir sistem elde edebilirsiniz. | Önce beklenen çıktıyı tanımlayın. Test girdilerini sabitleyin. Her prompt değişikliğinden sonra önceki ve yeni sonuçları aynı ölçütlerle değerlendirin. Hata veren örnekleri sonraki test setine ekleyin. |

## Mandatory natural-writing review

Perform this pass on the actual full candidate before Studio handoff and after every material revision. Record the reviewed revision, examples examined and findings in [[Templates/Article Quality Review]] and [[Templates/Peer Review]]. Apply the same field-level checks to categories and other short content.

| Criterion | Evidence required for acceptance |
| --- | --- |
| Specificity and originality | Identify the reader problem, original contribution and article-specific explanations. General claims have a supporting detail or a reason to remain. |
| Evidence integrity | Verify material claims, examples and quotations. Clearly identify hypothetical, expected and observed behavior. |
| Narrative and rhythm | Read the full article aloud or perform a deliberate sentence-by-sentence reading pass. Inspect headings, paragraph openings and endings for unnecessary repeated patterns. |
| Author voice and localization | Compare with relevant author examples and inspect all authored fields for idiomatic phrasing, precise terms, sentence completeness and the applicable alphabet rule. |
| Economy and clarity | Flag every generic paragraph, unsupported promotional claim, redundant recap and syntactically overloaded sentence. Correct each required finding. |
| Reader-facing structure | Check the 3–4 sentence subtitle, complete staged explanations, topic-specific closing process overview and final source-title/link table for articles. |

Record exact locations and corrections. Use counts of unresolved defects to track the review: required unresolved findings must reach zero before acceptance. For material defects, return the candidate through [[Guides/Article Evaluation and Rewrite]], including another full review of the revised text.

AI-text classification research reports significant limitations across languages, domains, models and methods. Classifier scores are unsuitable as editorial acceptance criteria. Use the evidence-based writing checks above. Preserve accurate authorship and provenance when relevant; never manufacture a human writing history or guarantee a classifier outcome.
