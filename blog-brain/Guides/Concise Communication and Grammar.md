---
tags:
  - editorial/writing
  - editorial/communication
  - editorial/quality
---

# Concise Communication and Grammar

Use these rules for all human-facing Blog Brain outputs: blog articles, summaries, subtitles, instructions, responses, review notes and operational updates. The vault remains English; each output follows the user's prompt language or explicit language selection. Apply [[Guides/Language and Communication]] and [[Guides/Technical Writing Craft]]. Source basis and observed gaps are recorded in [[Research/Language and Communication Quality Research]].

## Mandatory all-field editorial gate

Use the smallest number of conjunctions, prepositions and postpositions needed for grammatically complete, idiomatic and technically unambiguous expression. This is mandatory across all authored article fields and reader-facing materials: title, subtitle, body, headings, captions, alt text, table cells, cover text, metadata, review notes, instructions and responses. No field is exempt from the language pass. Preserve official source titles, code, exact quotations, product identifiers and natural compact labels as literal evidence.

Before accepting a sentence, identify its subject or implied actor, finite predicate, intended object or complement, and the relation between clauses. Check meaning, subject–predicate agreement, word order, tense, case and pronoun references. If removing a connector would make the sentence incomplete, awkward, ambiguous or false, keep the minimum necessary connector or rewrite the whole sentence. Do not create meaningless fragments to meet an arbitrary word count. Labels and alt text may use short, natural descriptive phrases when their function calls for them.

Reject and rewrite any draft field with unnecessary connector chains, unclear syntax or weakened technical meaning. Re-read the corrected text aloud in the resolved language. Confirm causality, conditions, negation, alternatives and sequence survived. Mandatory grammar and connector checks must pass before delivery through [[Guides/Article Evaluation and Rewrite]].

## 1. Build a sentence around one thought

- Start with the subject or relevant context and a clear predicate. Place the action close to the actor. In Turkish, use natural language order rather than mechanically imposing English syntax.
- One main claim, action, result or question per sentence. If the sentence has a separate definition, reason, condition, action or consequence, separate the independent thoughts while making their relationship clear.
- Prefer a concrete verb over a chain of verbal nouns and passive verbs: “ölç”, “kaydet”, “gönder”, “doğrula”, “göster”, “değiştir” where these convey the actual action. Keep passive constructions when the actor is unknown or genuinely irrelevant.
- Avoid long strings of subordinate clauses, participles and nominalized forms that delay the predicate. Check chains such as “-dığı/-diği”, “-ması/-mesi”, “-arak/-erek”, “-dığı için”, and “-mış olması”. Split if they make the reader retain several facts before reaching the main action.
- Aim for a varied rhythm of short and moderately sized sentences. As an editorial screening cue, inspect prose sentences over about 20 words, and review any sentence near or beyond 25 words carefully. These are starting points for editing, not grammar laws or mandatory limits. Shorter sentences may still be overloaded; technical lists, definitions, quoted passages, code and absolute conditions may need longer treatment.
- Keep connected thoughts in a natural paragraph. Avoid a sequence of mechanical one-line sentences where two tightly related ideas are clearer together.

## 2. Reduce unnecessary conjunctions and postpositions

Conjunctions and postpositions express real relationships. The goal is fewer unnecessary connections and lighter syntax. During editing, identify what each connector contributes:

| Construction to inspect | Preferred treatment |
| --- | --- |
| Repeated “ve”, “ve ayrıca”, “ayrıca da”, “hem ... hem de”, “bunun yanı sıra” | Keep a meaningful simple coordination. Separate independent claims or use a short list for parallel items. Remove duplicate connectors. |
| “bu nedenle”, “dolayısıyla”, “bu sebeple”, “bu sayede” repeated in a paragraph | Name the actual cause and consequence once. Keep an explicit causal connector only when the relation needs it. |
| “ancak”, “fakat”, “bununla birlikte”, “öte yandan” stacked in one sentence | Identify the relevant exception or contrast. State it in a short separate sentence if it introduces a new decision. |
| “-dığı için”, “-mesi nedeniyle”, “nedeniyle ... dolayı” in multiple nested cause clauses | Identify the actual cause. Place the condition before the action or the evidence beside the result. Do not double-express the same causal relation. |
| “ile ilgili olarak”, “açısından ele aldığımızda”, “kapsamında değerlendirilecek olan” | Replace a long preamble with the most specific noun or direct action that preserves meaning. |
| “gerçekleştirilmesi sağlanır”, “yapılması gerekmektedir”, “işleminin gerçekleştirilmesinin ardından” | Use direct verbs and natural tense or imperative where appropriate. Preserve necessary obligation and sequence. |

Review a sentence that joins three or more separate propositions, uses several connectors to stack dependencies, or takes multiple rereads to locate the predicate. These are review signals, not a blanket ban or count limit. Preserve essential conjunctions such as “ve”, alternatives such as “veya” and “ya da”, and genuine conditions, scope, cause, concession or relationships. Never remove a connector if doing so changes the content or creates ambiguity. Avoid replacing every conjunction with a comma or semicolon.

## 3. Turkish grammar and punctuation pass

- Check subject and predicate agreement, tense consistency, object/case suffixes, possessive chains and the antecedent of pronouns. Correct ambiguous references such as “bu”, “bunun” or “onlar” when multiple entities could be meant.
- Distinguish the separate conjunction da/de from the locative suffix -da/-de/-ta/-te. Write “Sunucu da yanıt verir” and “Sunucuda veri bulunur”; the conjunction is never written ta/te or separated with an apostrophe. Write “ya da” separately.
- Write conjunction ki separately, and attached suffix -ki in its grammatical role. Preserve established combined forms such as “çünkü”, “belki” and “sanki”. Check the real function before editing.
- Write the question particle mı/mi/mu/mü separately and its following suffixes attached, such as “çalışıyor mu?” and “çalışıyor musun?”.
- Use periods between independent propositions. Follow TDK comma conventions around conjunctions such as ve, veya, yahut and ya … ya, repeated conjunction structures and bağlaç da/de. A comma does not repair an overly long sentence. Apply punctuation to actual grammatical structure; avoid English comma conventions in Turkish.
- Review apostrophes in proper names, abbreviations and foreign technical terms according to actual usage and spelling rules. Keep exact code, identifiers, product names, file paths, error messages, quotations and command syntax unchanged. Use code formatting for literal technical tokens instead of altering their spelling.
- Maintain consistent person, formality and technical terminology. Avoid switching between “sen”, “siz”, impersonal language and “biz” without a meaningful change of audience or author perspective.
- Enforce [[Guides/Language and Communication#Turkish alphabet policy]] across all authored Turkish fields. Flag circumflex letters (â, î, û, Â, Î, Û) and other non-Turkish variants; rewrite ambiguous phrases.
- Check Turkish characters (ı/i, İ/I, ş, ç, ğ, ö, ü), vowel harmony, spacing, repeated words and typographic punctuation. Use the spelling guide for the actual output language when not writing in Turkish.

See the official TDK sources in [[Research/Language and Communication Quality Research]]. Use the source rules for orthography; this guide's concision rules are editorial choices.

## 4. Communication output structure

Choose the shortest complete response that serves the actual user request.

| Output | Default structure |
| --- | --- |
| Direct question | Answer first in the opening sentence. Add only the reason, condition or example required to understand it. |
| Operational status | Observed result, relevant evidence or verification, then any unresolved issue or requested next action. |
| Decision / comparison | Recommended or selected option first, concrete rationale, meaningful alternatives and trade-offs where requested. |
| Technical guidance | State the task/result and conditions, give executable steps where appropriate, then how to verify and recover from failures. |
| Article title/summary | Say what the reader learns or achieves. Keep the summary concise and scoped, adding information beyond the title without repeating it. |
| Studio subtitle | Exactly three or four complete summary sentences. Give the central answer early, add the meaningful mechanism and expected outcome, then an essential constraint when useful. Check the actual metadata excerpt. |
| Review / feedback | State the material finding and its reader consequence, cite the evidence, then identify the specific correction. |

- Lead with the useful result, action or decision. Avoid restating the request, announcing the plan repeatedly, or filling an answer with general introductions.
- Remove duplicated conclusions, unnecessary context, nonessential examples, decorative headings and routine process narration. Keep necessary technical specifics, caveats and verified results.
- Use natural prose for reasoning; use lists for actual parallel items or steps; use tables for meaningful comparisons. Avoid a table or heading when a single sentence answers the question.
- Ask a concise question only when missing information materially changes the outcome. Keep other work moving when possible.
- Calibrate length to the task. A simple update usually needs one to three useful sentences. A technical explanation can be detailed when each paragraph advances the reader's task. Do not impose word-count targets that remove necessary evidence or context. For substantive blog articles, use the long-form planning ranges and reader-question coverage in [[Guides/Long-form Article Development]]. Keep sentences focused while expanding the overall article through necessary technical explanation, stages, examples, validation and failure handling.

## 5. Example rewrites

These are original illustrative exercises; none claims an actual test or live result.

| Overconnected / vague | Concise, natural Turkish |
| --- | --- |
| “Uygulamanın performansını artırmak amacıyla önbellekte verilerin saklanması ve bu sayede veritabanına yapılan sorguların azaltılması sağlanabilir.” | “Sık kullanılan verileri önbelleğe alabilirsin. Önbellek isabetinde veritabanını sorgulamazsın.” |
| “İstek başarısız olduğunda yeniden denenmesi ve aynı işlemin tekrar edilmesinin önüne geçilebilmesi için bir idempotency key kullanılması gerekmektedir.” | “İsteği yeniden deneyeceksen aynı idempotency anahtarını kullan. API destekliyorsa bu anahtar yinelenen işlemleri önler.” |
| “Veri güncellendikten sonra önbellek temizlenir ve böylece yeni isteğin geldiği sırada güncel verinin alınması sağlanabilir.” | “Veriyi güncelle. Ardından ilgili önbellek kaydını sil. Bir sonraki istek güncel veriyi kaynaktan okuyabilir.” |
| “React bileşenleri ile ilgili olarak state yönetimi açısından ele aldığımızda bu durumun karmaşık hale gelebileceğini söylemek mümkündür.” | “React bileşenlerinde birden fazla durum birbirine bağlıysa state yönetimi karmaşıklaşabilir.” |
| “Bu değişiklik kapsamında testlerin gerçekleştirilmesi ve başarılı olması durumunda ise yayına alınması planlanmaktadır.” | “Önce testleri çalıştır. Testler geçerse değişikliği yayın için değerlendir.” |
| “Belirli bir sürümde çalışıyor olması nedeniyle farklı sürümlerde de aynı şekilde çalışacağının düşünülmesi doğru olmayabilir.” | “Örnek yalnızca belirtilen sürümde doğrulandı. Diğer sürümlerde aynı davranış görülmeyebilir.” |
| “Bu noktada ayrıca belirtmek gerekir ki, bu işlemin başarılı olup olmadığını kontrol etmemiz gerekiyor.” | “İşlemin sonucunu doğrula.” |
| “Blog yazılmasıyla ilgili kuralların eklenmesi işlemi gerçekleştirilmiş olup ayrıca GitHub tarafında da push işlemi tamamlanmıştır.” | “Blog yazım kurallarını ekledim. Değişiklikleri GitHub'a push ettim.” |

When applying these patterns to real copy, verify the source and semantic conditions. For example, a cache can still return stale data under some concurrent updates or replication behavior. An idempotency key only provides guarantees supported by the specific API. Shortening cannot turn a qualified claim into an unconditional promise.

## 6. Final language review

1. Skim the first sentence of each section and read the draft aloud. Identify places where the predicate is delayed, the same connector recurs mechanically, or a reader must track multiple ideas.
2. Rewrite the heaviest sentences first. Remove empty lead-ins and redundant clauses. Retain conditions, cause, sequence, scope, modality and evidence.
3. Check spelling, grammatical role, punctuation, term consistency, person and natural localized phrasing. Recheck all technical strings against their sources.
4. Compare the original and edited passage. List any substantive claim or requirement lost or altered. Repair the rewrite if it changes behavior, certainty or authority.
5. Review the result from the reader's perspective. Can the reader find the answer sooner, understand it naturally and perform the required action? If yes, keep it concise. If additional explanation is needed to meet the promise, add it.

Record significant language problems and corrections in [[Templates/Article Quality Review]] and [[Templates/Peer Review]]. Apply the equivalent review to routine communication before responding. Do not claim an independent language review occurred unless it was actually performed.
