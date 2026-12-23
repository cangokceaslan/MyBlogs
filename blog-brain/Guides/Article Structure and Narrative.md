---
tags:
  - editorial/writing
  - editorial/workflow
---

# Article Structure and Narrative

Start from one reader job, one central question, a distinctive contribution and a verifiable result. Use [[Research/Technical Blog Editorial Benchmarks]] to choose the narrative approach. Preserve the author's practical teaching voice in [[Guides/Author Voice and Writing Quality]]. This is an adaptable editorial system. Apply [[Guides/Long-form Article Development]] to the depth, stages and closing process overview of each published article.

## Technical explanation first

For all ordinary technical articles and substantive revisions, organize the main narrative around the subject's concepts, mechanisms, APIs, implementation stages, constraints and decisions. Explain each relevant technical point in its own terms before illustrating it with a case, business scenario or fictional project. A brief opening example of one or two sentences may establish the problem when it genuinely helps; move immediately to the technical explanation.

Use compact, self-contained examples after the corresponding explanation or a clearly identified practical example section after the necessary concepts. Include only the context, code and result needed to demonstrate the point. Avoid carrying a single invented e-commerce, authentication, logistics or other domain scenario through the article, repeatedly referring back to it, or choosing headings and technical scope to serve that scenario. Use subject-specific headings that remain meaningful without any example. Readers should be able to skip the examples and still understand the technical explanation, its conditions and its practical implications.

An explicitly requested case study, project walkthrough or hands-on tutorial may use a central implementation because it is part of the reader's stated goal. Actual investigations may present their observed evidence and timeline. Even in those formats, explain the relevant technical concept before each application and keep incidental story context short. A topic that can be explained directly does not need a fictional case.

## Choose a primary reader intent

| Article type | Reader wants | Opening and suggested progression | Exit check |
| --- | --- | --- | --- |
| Tutorial | Learn a skill by completing an exercise | Show the result or target → prerequisites and tested version → small reproducible steps → verify result → explain key behavior and one useful variation | Reader can reproduce the stated outcome. |
| How-to / task guide | Complete a real task | State situation and answer → necessary setup → executable steps and decision branches → expected result → failure recovery or limits | Reader can apply the steps to the stated situation. |
| Concept / deep dive | Understand why something works | Concrete behavior or question → minimal mental model → mechanism → example that changes one input → boundary/edge case → implications | Reader can explain or predict the behavior. |
| Engineering investigation | Understand how a bug, bottleneck or unexpected result was diagnosed | Scope and outcome → symptom and evidence → hypotheses → experiments and discarded paths where verified → root cause → fix, validation and remaining limits | Reader sees the reasoning and can transfer the diagnostic method. |
| Architecture / migration | Choose or safely change a system | Context and decision criteria → before/current model → considered options and trade-offs → target model → staged change with invariants/verification → constraints, rollback or follow-up | Reader can explain when to use the approach and how to assess it. |
| Comparison / benchmark | Make a choice under known conditions | State decision and use case → define comparable options and test conditions → show results with units → explain differences → recommendation per scenario and caveats | Reader can understand the basis for the recommendation and its limitations. |
| Release / version change | Know what changed and whether action is needed | Exact version/date/release status → most relevant change for the reader → compact before/after code or behavior → compatibility, removed/deprecated APIs and migration action if relevant | Reader knows what applies to their version and what to do. |
| Troubleshooting / incident | Restore or understand a failure | Recognizable symptom and affected scope → diagnostic checks or observed timeline → verified cause or open possibilities → resolution and verification → prevention/follow-up | Reader can identify the conditions and test the outcome. |
| Product / engineering opinion | Decide how to approach a trade-off | Explicit position and reader situation → facts and direct experience → reasoning, alternatives and counter-case → practical decision or experiment | Reader can understand the author's rationale and decide for their own constraints. |
| Reference / short learning note | Find a precise fact or useful observation | Scope and answer → small verified example or structured information → source and relevant limitation | Reader retrieves the needed fact without filler. |

Do not invent a scenario, failure, research method, data, author experience or benchmark merely to fit a recipe. If an investigation was actually conducted only through documentation, present it as a source-based explanation. For a genuinely narrow insight or an explicitly requested short format, document the scope and keep it complete. Use the full long-form planning standard for substantive MyBlogs articles.

## Opening and promise

A useful opening answers what the reader gets and why it matters in their own situation. Start with a compact credible result, a concrete problem, a specific behavioral question, or an observed surprise. Technical terms belong in the opening when the reader needs them; lengthy background follows the main promise.

Choose headline, subtitle (Studio summary) and opening together. The headline carries the identifying technology, concrete outcome or question. The subtitle summarizes the article in exactly three or four complete sentences, leading with the central answer and useful scope. Apply the field rules in [[Guides/Technical Writing Craft#Title, subtitle and visible structure]] and [[Guides/Search Discoverability and Publication Readiness]]. The opening supplies the context and first useful finding. Avoid repeating the same sentence in all three.

For a substantial article, orient the reader to the key insight, scope and progression near the opening. A concise early summary is useful when the reader needs a map of several stages. Avoid a redundant TL;DR and generic introduction. Plan the distinct closing process overview using [[Guides/Long-form Article Development#Stage 5 — Close with a process overview]].

## Outline and narrative flow

1. Map the essential reader questions to planned sections, evidence and expected outcomes using [[Guides/Long-form Article Development#Stage 1 — Scope and reader questions]]. Put the first useful technical answer near the start. Place illustrative examples after the relevant explanation.
2. Choose the section order from the reader's knowledge dependencies. Each H2 answers one meaningful reader question; use H3 for genuine subdivisions. Avoid identical H2 titles across unrelated articles.
3. Introduce a concept with its behavior, then the term and the mechanism as needed. Explain relevant technical options and conditions, then use a brief example to make the difference tangible. Add a deliberately selected failure or boundary case where the reader could otherwise make the wrong choice.
4. Where an explanation becomes difficult to follow, identify the smallest source-grounded illustration, comparison table or code/output pair that clarifies it. Follow [[Guides/Article Image System]] and [[Guides/Engineering Evidence and Examples]].
5. Connect sections through real dependencies: the previous result raises the next question, or a limitation motivates the next experiment. Remove repetitive summaries and generic transitions.
6. Finish with a topic-specific process or reasoning overview that links the stages, verification points, boundaries and next decision. A section headed Conclusion, Sonuç or an equivalent generic conclusion is prohibited. Use a useful subject-specific heading.

## Small editorial example

Topic: CSS Scroll Snap. For a concept article, the reader wants to understand why a carousel aligns one card after scrolling.

Possible Turkish title: “CSS Scroll Snap ile kayan kartları nasıl hizalarsın?”

Opening approach (illustrative, not tested output): “CSS Scroll Snap, kaydırma alanındaki öğelerin tanımlanan snap noktalarına hizalanmasını sağlar. Hizalama, kaydırma kapsayıcısının ve içindeki öğelerin CSS özellikleriyle belirlenir.”

Possible sequence: mechanism → scroll container property → child alignment → center vs start comparison → overflow and accessibility considerations → compact carousel example → practical decision. Use a verified demo or code and output. Do not begin with the history of CSS, list every scroll property, or claim unsupported behavior.

Record the selected recipe, one-sentence reader promise, original contribution, planned depth, opening approach, staged reader-question map and closing overview in [[Templates/Article Brief]]. Evaluate the finished candidate using [[Guides/Article Evaluation and Rewrite]].
