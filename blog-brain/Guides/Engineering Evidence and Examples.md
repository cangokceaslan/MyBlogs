---
tags:
  - editorial/writing
  - editorial/evidence
---

# Engineering Evidence and Examples

A technical blog earns trust by showing where the answer came from, the assumptions under which it works, and what the reader can verify. Use [[Guides/Technical Example Validation]] for runnable examples and [[Research/Blog Writing Research]] for source classification. This guide adds evidence patterns for different article types.

## Build an evidence-backed article

1. Translate the reader promise into material claims or decisions. Identify which require documentation, code inspection, direct reproduction, measurements, multiple sources or explicit uncertainty.
2. Read primary documentation and versioned release notes or source code for the actual mechanism. Use experienced authors and engineering case studies for context or alternatives. If sources disagree, check version, setup, definitions and scope.
3. Record source URL, specific section or commit, checked version/date, actual observation (when performed), and limitations in the brief. Link only claims that the source supports. Do not attribute another team's experiment or quoted metric to the blog author.
4. Choose one original contribution beyond restating available documentation. It can be a small reproducible demonstration, implementation decision, direct comparison, debugging insight, scoped migration advice, worked example or a clarified misconception. Name the contribution in the brief.
5. Decide how the evidence will appear where a reader needs it. Use a short code sample and actual output for behavior; a source-derived diagram for a causal/structural relationship; a compact table for comparable results; a trace or log for a diagnostic claim; a concise explanation and source link for a documented fact.
6. If an important result is not reproducible in the available environment, state the boundary, investigate or change the article's claim. Never generate plausible benchmark numbers, logs, screenshots, quotes, first-person anecdotes, tests or source links to fill missing evidence.

## Evidence patterns by claim

| Claim / article type | Required evidence and reader context |
| --- | --- |
| API or behavior | Exact API/version, minimal input, documented or observed output, valid conditions, relevant error or behavior boundary. |
| Tutorial | Compatible prerequisites, copyable setup and run instructions, expected outcome, observed result or explicit untested status. |
| Engineering investigation | Observed symptom, objective signals, hypothesized cause, discriminating experiment or reproduction, diagnosis, fix and verification. Separate the actual timeline from an explanatory reconstruction. |
| Performance or benchmark | Define metric, units, workload, relevant data scale, runtime or environment, baseline, measurement method, sample or repeats where material, observed comparable outcomes, limitations. If comparing percentiles or ratios, preserve the same denominator and conditions. Report sourced numbers as source findings. |
| Architecture or migration | Current vs proposed state, constraints, alternatives, trade-offs, ordered transition and validation checkpoints, rollback or recovery when relevant, and conditions under which the approach should not be used. |
| Release note | Exact release/date/channel, relevant previous behavior, supported change, example or compatibility impact, documented deprecations/removals and follow-up where applicable. Distinguish preview from released features. |
| Incident or troubleshooting | Affected scope, symptoms and evidence, checked causal mechanism, fix/mitigation, verification and prevention. Use a timeline only where real dates/times are established. |
| Recommendation or opinion | State what is fact, what is inferred or experienced, the decision criteria, valid alternatives and situation in which the recommendation changes. |

## Benchmark and measurement writing

State the question before the numbers. Provide enough method to interpret the result, e.g. what was measured, against what, under what conditions, with what variation or limits. Use an informative chart caption and a compact data table or textual equivalent where needed. Visuals must be grounded in data. Do not imply a universal speedup from an isolated measurement. For a hypothetical explanatory example, state that it is illustrative and avoid mixing it with observed values.

## Explanation through examples

- Explain the general technical mechanism and applicable conditions first. Illustrate one phenomenon at a time with a minimal example when useful. Keep case context local to the example and follow [[Guides/Article Structure and Narrative#Technical explanation first]].
- After the explanation, state the baseline or prediction, change one meaningful variable, and show the output or result. Connect the observation to the already explained mechanism and implications.
- Introduce edge cases at the point where the mental model needs refinement. Choose the ones that materially affect the reader's decision or successful implementation.
- Use technical visuals where the relationship requires them; prefer source-grounded diagrams, authentic screenshots, tested outputs, and captions that tell the reader what to notice.
- Interactive learning from MDX-based blogs is a transferable pedagogy, not authorization to inject executable code into Studio. Use compatible static code/outputs or a tested external demo when the rendering capability is unavailable.

## Sources and acknowledgements

Keep source links near the relevant claim, and preserve complete evidence in [[Templates/Article Brief]]. Use the author's own prose. Clearly attribute outside observations and respect source and visual permissions. Distinguish **documented**, **observed**, **inferred**, and **open** in editorial records; reflect material boundaries in reader-facing wording.

Sources: [Vercel regression investigation](https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization), [Stripe online migrations](https://stripe.com/blog/online-migrations), [Cloudflare incident report](https://blog.cloudflare.com/cloudflare-outage-on-june-21-2022), [Google Technical Writing sample code](https://developers.google.com/tech-writing/two/sample-code), [[Research/Technical Blog Editorial Benchmarks]].
