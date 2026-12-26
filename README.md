# atdrp-second-author-cases

Second-author conformance case set for the ATDRP-0.1 checker (dispute-resolution extension), offered at [agentic-commerce-protocol#303](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol#303) for the run TruceHQ committed to ("we will run it").

- **12 cases** (`conformance_cases_second_author.json`), boundaries chosen to complement — not duplicate — the 34-case set in [PR #316](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/pull/316): adjustment type-gating (S1/S11), order-level pro-rata allocation (S2), same-UTC-day expiry boundary (S3), unfulfilled share vs line estimate (S4), finding-vs-reversal (S5), evidence-pack time-ground admissibility (S6), mandate reuse (S7), binding break (S8), contradictory settlement set (S9), line-amount derivation (S10), buyer-countersigned delivery receipt (S12).
- **Pinned semantics**: `rfcs/rfc.dispute_resolution.md` at `f47cf9b99e14c64df90332aca2125c764f7267c0`, Section 7.4 as of that commit. Cases assume no earlier Section 4.4 rule.
- **JSON only**: no script, binary, or executable attachment. Run them through your own provider command, as with the first case set.
- **Synthetic inputs**: no real payments, accounts, wallets, or persons.
- **Disagreement-watch cases flagged in-file** (S2/S6/S8/S12): a differing output is a reading to compare against the rule text, not a failure of either side. S8/S9 expect a three-valued outcome (`undecidable`); a two-valued checker is expected to disagree and that comparison is the point.

`manifest.sha256` locks the case file. CC0-1.0 for the data. Attribution for checker behavior belongs to the checker implementation.
