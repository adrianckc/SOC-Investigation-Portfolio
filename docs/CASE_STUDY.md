# A late sign-in: why a missed alert is not the end of an investigation

[香港繁體中文](CASE_STUDY.zh-HK.md) · [Portfolio](../README.md)

**Synthetic lab case LAB-001.** No live SOC, employer records, customer data or AI model is involved.

## What happened?

| Time (UTC, 1 December 2026) | Evidence |
| --- | --- |
| 10:01 | EV-01: successful sign-in; searchable at 10:08. |
| 10:03 | EV-02: failed sign-in; searchable at 10:04. |
| 10:05 | The scheduled five-minute rule recorded zero alerts. The success was not yet searchable. |
| 10:10 | The next five-minute window excluded the 10:01 event. Again, zero alerts were recorded. |
| 10:15 | The third five-minute run also recorded zero alerts. |

The rule models one successful event within (start, end]. A failed sign-in does not satisfy the filter.

## Replayed decisions

- **10:05** · Both the five-minute model and the ten-minute trial returned `LATE_ARRIVAL`.
- **10:10** · The original five-minute model returned `BELOW_THRESHOLD`. The ten-minute trial returned `MATCH` (EV-01).
- **10:15** · Both returned `BELOW_THRESHOLD`.

The wider **trial** predicts a match at 10:10. It does not change the actual recorded alert counts, create a ticket, prove the cause of a real incident or authorize a production rule change.

## Independent closure review

In a separate ClosureLens synthetic example, the original cutoff is 10:06. Authentication export E0 has no events, and MFA export E1 has no denied events. A later partial export E2 arrives at 10:08 with the 10:01 successful sign-in EV-01. At the new cutoff of 10:15, the claim C0 (zero successful sign-ins) needs revision. The separate MFA claim C1 is not contradicted by that login record. The review engine documents one supported and one changed claim, two blockers and a pending review.

**Decision:** do not close solely on the earlier export or the modeled match. Verify source coverage, the relevant account activity and the earlier session, then obtain independent review in the authorized environment.

## Reproduce

- [MissedSignal fixture](https://github.com/adrianckc/MissedSignal-Public/blob/66c1c3e1adf6fa12ba3c4c114dfd33eacad7ed80/examples/01%20Late%20arrival.json) and [regression report](https://github.com/adrianckc/MissedSignal-Public/blob/main/benchmarks/RESULTS.md)
- [ClosureLens Review Engine v2.1.1 fixture](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.1.1/examples/01%20Late%20evidence.json) and [documented CLI](https://github.com/adrianckc/ClosureLens-Review-Engine#quick-start)
- [SignalGuard AI offline exercise](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.9-demo) (scripted suggestions)

These are related synthetic teaching cases, not a unified production incident or proof that all records came from one real system. The MissedSignal public edition is PolyForm Noncommercial; the standalone review engine is Apache-2.0. Other editions keep their own terms.
