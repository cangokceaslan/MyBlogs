---
tags:
  - research/writing
  - editorial/strategy
---

# Technical Blog Editorial Benchmarks

Studied on 2026-12-21 to improve MyBlogs writing, article structure, publishing craft and editorial review. The examples are primary sources from authors and engineering teams. Use the transferable editorial approaches. Do not reproduce their prose, proprietary designs, screenshots or brand identity. Distinguish observed article structure and an author's stated workflow from inferences about their broader editorial process.

## Observed articles (Chrome)

| Article and author | Observed structure and craft | MyBlogs application |
| --- | --- | --- |
| [Vercel — Patching the Linux kernel for 99% faster build cache initialization](https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization), Janos Szathmary and Eric Dodds | Explains the consequence early, states before/after results, shows the build pipeline, traces the anomaly, uses a hypothesis and experiment to isolate the cause, explains the kernel trade-off, then validates and links the upstream patch. Charts distinguish observations and a modeled benchmark. | Engineering investigation recipe: symptom → scoped evidence → hypothesis → experiment → mechanism → fix → validation → limits and follow-up. Include the method behind a claimed result. |
| [Stripe — Online migrations at scale](https://stripe.com/blog/online-migrations), Jacqueline Xu | Starts from the actual challenge and constraints of scale, uptime and accuracy. Introduces the general migration pattern, supplies a concrete data model, then walks through four staged transitions with diagrams and migration checks. | Architecture or migration recipe: context and constraints, current/proposed states, staged implementation, validation at transitions, trade-offs and recovery. |
| [Cloudflare — outage on June 21, 2022](https://blog.cloudflare.com/cloudflare-outage-on-june-21-2022) | States the affected scope and recovery early, gives technical background, incident timeline with UTC times, root cause, remediation and follow-up. | Incident/troubleshooting recipe: observed symptom and impact, evidence and timeline as relevant, cause, correction, verification and prevention. Keep observed facts and unknowns distinct. |
| [Josh W. Comeau — An Interactive Guide to Flexbox](https://www.joshwcomeau.com/css/interactive-guide-to-flexbox/) | Descriptive navigation, progressive concepts, examples/playgrounds close to the explanation, subtle distinctions and edge cases, such as minimum size behavior, after the mental model is established. | Teaching recipe: small working demonstration early, one changed variable at a time, expected versus observed result, explanation and failure case. Use accessible static examples if interactive rendering is unavailable. |
| [Linear — Building at the early stage](https://linear.app/now/building-at-the-early-stage), Karri Saarinen | Organizes around user needs, direction, prioritization, smaller work, feedback and actual team practice. Uses a clear point of view supported by examples. | Product/engineering decision recipe: decision, context, trade-offs, when it applies, counter-case, next action. Avoid generic best-practice lists. |
| [Julia Evans — Some tactics for writing in public](https://jvns.ca/blog/2023/08/07/tactics-for-writing-in-public/) | Explains why she writes, uses factual statements and concrete stories, openly mentions unknowns, corrects errors and asks for examples. | Ground voice in observed work. State the useful technical lesson, preserve uncertainty, invite specific evidence-backed reader feedback. |
| [GitHub — Documentation done right](https://github.blog/developer-skills/documentation-done-right-a-developers-guide/) | Describes clear, concise, structured documentation and links the Diátaxis framework and reusable templates. | Use headings that earn their place and choose a format from the reader's job. |

## How authors build their writing and publishing systems

These articles explain methods directly. They were inspected through web retrieval on 2026-12-21 unless marked Chrome above.

| Source | Stated method | Adoption |
| --- | --- | --- |
| [Vercel — How our agents build on-brand pages with design.md](https://vercel.com/blog/how-our-agents-build-on-brand-pages-with-design-md) | Uses guidance, reusable primitives, fixed scenarios, reviewer feedback and repeatable comparisons to distinguish mechanical failures from judgment. | Apply the equivalent to writing: genre recipes, semantic Markdown patterns, named failure checks, fixed article briefs and matched reviews. |
| [Vercel Web Interface Guidelines — Copywriting](https://vercel.com/design/guidelines#copywriting) | Brand-specific advice favors direct action, consistent nouns, concrete wording and clear next actions. | Adopt precision and consistency while preserving Can Gökçeaslan's established technical educator voice and first-person observations where real. |
| [Josh W. Comeau — How I built my blog](https://www.joshwcomeau.com/blog/how-i-built-my-blog-v2/) | Describes writing MDX directly with metadata in frontmatter, interactive React elements, source control and the trade-off of deployment for corrections. | Keep article metadata and publication body separate in Blog Brain. Plan useful demonstrations during outlining and use tested, renderer-compatible output. Studio's inspected Markdown renderer does not establish MDX support. |
| [Simon Willison — Twenty years of my blog](https://simonwillison.net/2022/jun/12/twenty-years/) | Describes lightweight dated discoveries, weeknotes and TILs as a low-friction way to retain what he learned. | Maintain short discovery/evidence records; promote them into a full article only when they support a durable reader question. Do not pad small insights. |
| [Julia Evans — Blog about what you've struggled with](https://jvns.ca/blog/2021/05/24/blog-about-what-you-ve-struggled-with/) | Describes using the part of a topic that caused confusion as the useful lesson. | Record the actual misconception and observation that resolved it. No invented personal story. |
| [Linear — Startups, Write Changelogs](https://linear.app/now/startups-write-changelogs) | Describes sharing meaningful user-visible changes, developing the voice for the audience and using visuals when they clarify the change. | Release articles focus on what changed for the reader, an example, compatibility and migration action where relevant. Do not reproduce a complete changelog. |
| [GitHub — How to communicate like a GitHub engineer](https://github.blog/engineering/how-to-communicate-like-a-github-engineer-our-principles-practices-and-tools/) | Describes written asynchronous communication, audience scope, authentic language and summaries for skimming longer posts. | Use one brief summary when useful, followed by the evidence and decisions. Separate reader-facing summary from internal metadata. |

## Supporting research

- [Diátaxis](https://diataxis.fr/) distinguishes learning, accomplishing a task, understanding and looking up facts. It is a documentation framework adapted here to select a blog article's main reader intent.
- [Google Technical Writing: audience](https://developers.google.com/tech-writing/one/audience) and [paragraphs](https://developers.google.com/tech-writing/one/paragraphs) support audience-specific vocabulary, focused paragraphs and clear opening sentences.
- [Google Technical Writing: self-editing](https://developers.google.com/tech-writing/two/editing) supports reading aloud, changing perspective and specific peer feedback.
- [NN/g: layer-cake scanning](https://www.nngroup.com/articles/layer-cake-pattern-scanning/) and [How people read online](https://www.nngroup.com/articles/how-people-read-online/) inform descriptive headings, usable hierarchy and a review by skimming.
- [Google people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) informs original value, trustworthiness and honest evidence.

## Identified gaps and adopted decisions

| Gap observed in the existing vault | Change |
| --- | --- |
| Workflow named article types without a practical distinct narrative recipe for each. | [[Guides/Article Structure and Narrative]] specifies the reader contract, suitable opening, sequence, evidence and ending by article intent. |
| Anti-slop voice rules were broad and lacked concrete micro-editing patterns, summary usage and paragraph transitions. | [[Guides/Technical Writing Craft]] gives an operational writing checklist and localized before/after examples. |
| Code testing was established, but benchmarks, investigations, migrations and product claims needed more specific evidence shapes and treatment of failed approaches. | [[Guides/Engineering Evidence and Examples]] supplements example validation with claim-specific methods, source boundaries and trade-off writing. |
| The peer review was qualitative; it lacked reusable comparison criteria and a final reader-outcome test. | [[Templates/Article Quality Review]] adds independent technical, reader, editorial and rendered checks with baseline comparison. |
| Existing benchmark sources described interactive articles but did not operationalize the supported publishing structures in one place. | The writing craft and workflow explicitly map a demonstration, illustration, table, code block, and heading links to the inspected Studio Markdown constraints, with verification before handoff. |

The new rules are an editorial improvement hypothesis derived from actual examples and existing vault gaps. They are not proof that future posts will improve until article outputs are reviewed.
