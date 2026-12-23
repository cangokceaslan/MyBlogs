---
tags:
  - editorial/testing
  - editorial/writing
---

# Technical Example Validation

A technical article should give the reader a result they can reproduce when the article promises a runnable example. Prepare the proof along with the article, not after publication.

Use [[Guides/Engineering Evidence and Examples]] for claim-specific requirements, including benchmarks, incident reports, migrations, comparisons and architecture decisions.

## Build and validate

1. Identify the article's central claim and smallest useful working example. Record platform, version, required packages, configuration, permissions and any relevant browser or runtime support.
2. Check official documentation or implementation for the APIs used. Pin the tested compatible versions in the example or clearly state the version scope. Explain prerequisites and how to run.
3. Execute material runnable examples in an authorized isolated project or sandbox with appropriate test credentials and non-sensitive sample data. Keep writable files under an explicitly configured writable Source. Do not mutate production data to produce an example.
4. Compare expected and observed behavior, record exact commands and material output, and test a relevant edge or failure case when it affects the lesson. For frontend, use the actual rendered result at representative sizes and verify interactions or accessibility behavior covered by the article. For performance, record environment, units, workload and limitations.
5. If an example cannot run, mark it clearly as untested; investigate a supported replacement or narrow the claim. Label pseudocode and partial excerpts. Do not present screenshots or synthetic logs as observed results.
6. Retain the example location or minimal reproducible snippet, execution record, version and links. Review them with the article before handoff and revisit after a dependency or API changes.

| Content type | Minimum evidence |
| --- | --- |
| Tutorial | Setup, tested versions, sequence of commands, expected/observed result, key failure case |
| Frontend interaction | Actual component rendering, relevant viewport/interaction, verified behavior |
| API/backend | Sample request and response, status/error behavior, version and prerequisites |
| Comparison | Matched conditions, inputs, observed differences and limitations |
| Conceptual explanation | Correct technical model and source references; explicitly identify illustrative pseudocode |

Use [[Templates/Article Brief]] for the test record and [[Templates/Peer Review]] for acceptance. Prefer a small runnable demo over a long unverified code listing. Interactive demos or richer embeds require verified renderer support; if unsupported, provide the code, screenshot and associated explanation or a verified external demo link.

Sources: [Google Technical Writing: sample code](https://developers.google.com/tech-writing/two/sample-code), [Josh W. Comeau's interactive Flexbox guide](https://www.joshwcomeau.com/css/interactive-guide-to-flexbox/).
