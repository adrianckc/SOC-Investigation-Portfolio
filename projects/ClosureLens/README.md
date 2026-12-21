# ClosureLens · Case closure review

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/ClosureLens-Public) · [License](https://github.com/adrianckc/ClosureLens-Public/blob/main/LICENSE)

**ClosureLens checks whether there is enough evidence to close a case.**

ClosureLens helps a reviewer check each claim against the records it cites. It shows what was available at the original review and what changed when more evidence arrived. It also hosts the dashboard that brings the eight tools together.

- **Input** · The proposed findings, the supporting records, the periods those records cover and the review times.
- **Output** · A list of supported claims, contradictions and gaps, with the evidence behind each finding and the checks still outstanding.

## Two log entries, one sign-in

In the finance mailbox case, the IBM QRadar and Elastic samples describe the **same successful sign-in at 10:01 UTC**. Counting that event once is enough to contradict the claim of zero successful sign-ins.

The timeline raises a second question. The first confirmed delivery was at 09:47, so the 10:01 sign-in cannot explain it. Gaps in the records also leave earlier activity unresolved.

**My decision** · Keep the case open. Request earlier session records, check who changed the forwarding rule and review the claim again. The reviewer makes the closure decision.

[ExposureLedger](../ExposureLedger/README.md) checks which emails reached the destination. [ShiftTrace](../ShiftTrace/README.md) carries open checks to the next shift. To practise the decision under pressure, use [SecondLook](../SecondLook/README.md).

![ClosureLens checks the claim of zero successful sign-ins against records available at two review times.](../../images/review-en.png)

[Next → ExposureLedger](../ExposureLedger/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
