---
tags:
  - research/writing
  - editorial/quality
---

# Natural Technical Writing Research

Research and editorial comparison conducted on 2026-12-23. Primary technical writing guidance, research abstracts and published MyBlogs examples were inspected through web retrieval and Chrome. Apply the resulting [[Guides/Natural Technical Writing Standard]].

## Findings and editorial decisions

| Source | Evidence and limitation | Editorial application |
| --- | --- | --- |
| [Do LLMs write like humans? Variation in grammatical and rhetorical styles](https://arxiv.org/abs/2410.16107) | The study compares grammatical and rhetorical variation in human and model text across genres, including Llama 3 and GPT-4o. Its observations depend on the studied corpora and models. | Review repeated structural and rhetorical patterns in context. Choose the narrative form needed for each technical topic. |
| [Explaining Generalization in AI-Generated Text Detection](https://arxiv.org/abs/2601.07974) | This 2026 preprint investigates detection generalization across prompting strategies, models and writing domains. It does not establish a universal Turkish blog classification method. | Evaluate the actual prose and evidence. Avoid universal detector-based acceptance thresholds. |
| [Tüker, Sinecen and Eser — Turkish academic writing detection study](https://dergipark.org.tr/en/pub/sjmakeu/article/2033004) | The 2026 study examines Turkish academic texts, using 300 held-out human sources and 2,398 generated variants. One evaluated deployed system incorrectly classified 35% of human texts. Performance varied across the evaluated methods. Academic text results cannot be assumed to transfer to technical blogs. DOI 10.70030/sjmakeu.2033004. | Use Turkish-specific grammatical review and human-readable editorial evidence. Treat detector labels as uncertain and context-dependent. |
| [OpenAI's retired AI text classifier](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/) | The classifier was withdrawn on July 20, 2023 because of low accuracy. The historical evaluation reported particular limitations for non-English and code-containing text. The results concern that discontinued product. | A detector result cannot establish the origin or quality of a technical article. |
| [Google Search Central — Guidance on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) | Search guidance emphasizes accurate, relevant and useful content, including generated metadata and image descriptions. | Require substantive contribution, evidence and complete all-field review. |
| [Google Search Central — Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) | Guidance emphasizes originality, completeness, demonstrated expertise and reader value. | Ground the narrative in a reader question, verified examples and meaningful explanations. |
| [Google Technical Writing — Self-editing](https://developers.google.com/tech-writing/two/editing) | The lesson recommends iterative editing and considering the reader's perspective, including reading text aloud. | Perform a distinct full-draft natural-writing review and repeat it after revision. |
| [Google Technical Writing — Clear sentences](https://developers.google.com/tech-writing/one/clear-sentences) | The lesson emphasizes clear actors, specific verbs and meaningful details. | Replace vague praise and abstract claims with precise behaviors, conditions and verified outcomes. |

## MyBlogs voice comparison

These are editorial observations of two public articles inspected on 2026-12-23. The comparison establishes patterns to preserve and improve. The text alone cannot establish its production history.

| Published example | Useful qualities | Improvement opportunity |
| --- | --- | --- |
| [Node.js ve Sharp](https://www.cangokceaslan.com/yazi/nodejs-ve-sharp-goruntu-isleme) | Concrete image operations, file names, code and input/output explanations. | Replace generic introductions and redundant statements of the title or subtitle with the specific image-processing problem. Make claims about efficiency conditional on actual behavior or evidence. |
| [LLM eval seti](https://www.cangokceaslan.com/yazi/llm-eval-seti-prompt-regresyon-testi) | Opens with a practical prompt regression problem. Sections address distinct decisions, including schema checks, content scoring, timeouts and controlled version comparison. The closing narrative brings the process together. | Where reproducibility requires it, add a concrete test fixture and expected output with clearly stated validation status. |

The stronger reusable style is problem-led, specific, progressively explained and supported by examples. Each article needs its own structure. Technical language, sentence rhythm, transitions and the relationship with the reader deserve individual editing. See also [[Research/Technical Blog Voice]] and [[Research/Language and Communication Quality Research]].

## Validation limits

No detector benchmarking, generated-text classification experiment or readership measurement was performed for MyBlogs. Research supports context-dependent detection limitations and editorial quality practices. It does not establish a guaranteed method for making text pass an AI detector. The implemented review measures concrete writing defects and their correction. Validate the new standard in the next complete article and subsequent revisions.
