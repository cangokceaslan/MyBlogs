# Discovery Register

Keep a dated card here for each research signal. Move a card into its own note when it needs more space. Create an article brief only when the reader problem, evidence, and distinct contribution are established.

| Signal | What it can establish | What to record |
| --- | --- | --- |
| Official release notes or change log | A shipped change and the version it applies to | Release date, version, status, source, migration impact |
| Compatibility reference | Scope of browser support | Feature, status, browser or version scope, access date |
| Issue, discussion, support question | A concrete point of confusion or failure | Public permalink, observed question, context, whether it recurs |
| Search interest | Relative interest and the terms people use | Query or topic, geography, date range, surface, comparison terms |

For trending topics, separate a real change from reader demand. Google Trends uses normalized sampled interest from 0 to 100. Comparisons need the same filters, and two equal scores can represent different volumes. A spike is a reason to investigate. For web-platform readiness, record the exact feature's Baseline status and compare it with the intended browser audience. [Google Trends guide](https://developers.google.com/search/docs/monitor-debug/trends-start), [Trends data FAQ](https://support.google.com/trends/answer/4365533?hl=en), [Web Platform Baseline](https://web.dev/baseline)

## Next.js rendering follow-up

- **Logged:** 2026-12-17. **State:** reader question observed, reproduction pending.
- **Observed change:** Next.js 16 introduced Cache Components with partial prerendering and `use cache`. The current revalidation guide distinguishes setups with Cache Components enabled from the previous caching model. [Next.js 16 announcement](https://nextjs.org/blog/next-16), [Revalidating with Cache Components](https://nextjs.org/docs/app/getting-started/revalidating), [Caching without Cache Components](https://nextjs.org/docs/app/guides/caching-without-cache-components)
- **Reader question:** A developer using Next.js 16 and Cache Components reported an unexpected fetch after tag revalidation and inconsistent freshness on link navigation. This gives one concrete reader problem. The report does not establish frequency or a framework defect. Checked in Google Chrome on 2026-12-17. [Next.js discussion #91785](https://github.com/vercel/next.js/discussions/91785)
- **Scope:** Explain what data the user who performed a mutation should see immediately and what a later visitor may see during background revalidation. The official guide distinguishes immediate expiration with `updateTag` in Server Actions from stale-while-revalidate with `revalidateTag(tag, "max")`. The timing reported in the discussion still needs reproduction. [Next.js revalidation guide](https://nextjs.org/docs/app/getting-started/revalidating)
- **Overlap:** The read-only Studio example already covers SSR, CSR and ISR. Use the existing slug in [[Studio/Studio Article Schema]] when checking coverage. A candidate follow-up should contribute a versioned decision or reproducible comparison.
- **Promotion evidence needed:** Record the exact Next.js version, Cache Components setting, build mode, and deployment context. In a later authorized reproduction, compare the mutation response, first navigation, and later refresh for each tag API. Use request timestamps and observed rendered values to distinguish a background refresh from a browser navigation. Keep the candidate in discovery until the observed behavior is reproducible.

Use [[Research/Technical Blogging Practices]] for ways to turn discoveries into useful explanations and [[Templates/Article Brief]] when moving a candidate into editorial work.
