# Technical Blog Voice

Sources verified in Google Chrome on 17 December 2026. These practices complement [[Research/Technical Blogging Practices]]. For an expanded trendsetter benchmark and actionable rules see [[Research/Technical Blog Editorial Benchmarks]], [[Guides/Article Structure and Narrative]] and [[Guides/Technical Writing Craft]].

| Practice | Apply in a draft |
| --- | --- |
| Write with a particular reader in mind. Julia Evans describes posts growing out of real conversations and values what readers learn and report back. | Name the reader's situation and expected payoff in the brief. During review, ask where this reader would need more context. Keep useful examples, corrections, and follow-up questions for later revisions. [Julia Evans on conversations and reader value](https://jvns.ca/blog/2018/02/20/measuring-blog-success/) |
| Put a lived observation alongside the technical explanation. Evans uses personal experiences and concrete facts, explains the situation, and invites examples relevant to it. | Open with a brief situation or surprising observation when it clarifies the problem. Follow it with the finding and why it matters. Use first person where the author actually observed or did the work. Label the environment and scope before generalizing. [Julia Evans on writing in public](https://jvns.ca/blog/2023/08/07/tactics-for-writing-in-public/) |
| Edit from the reader's perspective and listen for awkward phrasing. Google Technical Writing recommends surfacing assumptions, reading aloud, and seeking peer review. | Read the opening and transitions aloud in the target language. Split sentences that contain multiple decisions. Ask a peer to describe the takeaway and identify where they lost the thread. [Google Technical Writing on self-editing](https://developers.google.com/tech-writing/two/editing) |

## Open with a result or a question the reader can test

In his interactive guide, Josh W. Comeau shows a working result before explaining the rules, then asks the reader to predict changes as examples become more specific. Julia Evans uses a past point of confusion to identify the exact lesson that will help someone else. Both approaches give the author a reason to speak and the reader a reason to continue. Verified in Google Chrome on 17 December 2026. [Josh W. Comeau’s interactive guide](https://www.joshwcomeau.com/css/interactive-guide-to-flexbox/), [Julia Evans on finding the lesson in a struggle](https://jvns.ca/blog/2021/05/24/blog-about-what-you-ve-struggled-with/)

| Opening | Use when | Check before sign-off |
| --- | --- | --- |
| Show the result first | A small verified result makes the value apparent | Name the behavior, show only the setup needed to understand it, then explain the mechanism and its limits. |
| Start with an observed surprise | The author's expectation and the actual behavior differ in a way readers can recognize | State the expectation briefly, show the evidence that changed it, and explain what the reader can apply. |
| Ask for a prediction | A single changed input exposes a useful distinction | Tell the reader which input changes and which output to watch. In Markdown, give paired code and outcomes or a labeled visual with a text equivalent. |

Read the headline, subtitle, and first few paragraphs together. A reviewer should be able to name the question, the payoff, and what the first example demonstrates without reading the rest of the draft. Keep the first-person detail that explains a choice or observation. Move unrelated background out of the opening.

Pair a technical example with [[Research/Visual-Storytelling-Side|the visual storytelling decision guide]] when a reader needs to compare outputs or trace a mechanism. Keep the observation and its scope visible in text.

## Two review passes

1. **Technical pass:** Match findings to evidence and confirm versions, prerequisites, example output, caveats, and the boundary between observation and inference.
2. **Blog pass:** Read the opening and transitions aloud. Keep the author's reason for investigating, the turning point, and a takeaway the reader can apply. Use the vocabulary that feels natural to a technical reader in the requested language. Give examples space to answer the question they were introduced for.

If feedback is later available, log the specific question or correction, its evidence, and whether it calls for clarification or factual revision. Link any changed claim to the updated evidence. Use this with [[Guides/Editorial Workflow]] and the [[Templates/Peer Review|peer review template]].
