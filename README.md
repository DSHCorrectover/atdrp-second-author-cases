# ATDRP Second-Author Conformance Cases

Independent second-author conformance case set for the ATDRP dispute-resolution
extension (agentic-commerce-protocol SEP#303). 12 synthetic cases targeting
rule boundaries and ambiguity surfaces the 34-case reference set does not
cover: type gates, pro-rata allocation, UTC day boundaries, unfulfilled vs
line estimates, findings vs overturns, time-ground admissibility, mandate
reuse, binding breaks, contradictory settlements, derived line amounts, and
missing countersignatures.

**Pinned to current text**: RFC `f47cf9b`, §7.4. Data-only (single JSON, no
scripts, no binaries), same schema as the reference conformance cases.

## Run record (official runs by TruceHQ, posted with sha256)

| Run | Anchor sha256 (first 8) | Match | Notable findings |
|-----|------------------------|-------|------------------|
| 1 | `58b3a07f` | 0/12 | 10 file-level gaps on our side (missing `claim`, non-canonical labels); checker accepted claim-less records with an empty list — tightened by TruceHQ |
| 2 | `a0c8ec01` | 7/12 | 5 differences, all itemized; **S9: checker silently decided duplicate-success-receipt records** (two different amounts, one payment) — acknowledged as a real gap, fix under consideration |

Current anchor: `81437f3ce21f3dace2ed5d53f78c66fcaf86d7c04d1ca9ceb5f30632177fdfe0`

Open questions queued for the text (@maximusrufus, per TruceHQ's run-2
summary): pro-rata allocation of order-level refunds (S2), a label for
mandate reuse (S7), two-valued vs three-valued dispositions (S8, S9), and
whether findings name a party or a cause (S5).

## Method

Expectations are written from the RFC text by an independent author, with a
symmetric caveat: the author can misread the rules too. Disagreements are
treated as questions for the text, not wins for either side. When a run
shows a file-level defect on our side, the file is fixed, re-anchored
(sha256 + CI), and the correction is posted publicly.

Author: Guigui Wang (Correctover). Determinations methodology background:
[mcp-session-audit](https://github.com/DSHCorrectover/mcp-session-audit).
