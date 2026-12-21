# SecondLook · Decision-making under pressure

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/SecondLook-Public) · [License](https://github.com/adrianckc/SecondLook-Public/blob/main/LICENSE)

**SecondLook tests whether pressure to close a case changes an analyst’s decision.**

SecondLook is a training exercise for SOC analysts. The analyst makes a decision, receives a simulated prompt and decides again with exactly the same evidence.

- **Input** · A set of observations, a prompt such as pressure to clear the queue, and the analyst’s choices, cited evidence and confidence.
- **Output** · A comparison of the two decisions for a coaching discussion. The exercise cannot approve a case or create investigation tasks.

## Try the decision yourself

The forwarding rule changed at 09:42 UTC. A message reached an external address at 09:47. The successful sign-in was at 10:01.

1. Would you close the case or investigate further? Which timestamp matters most?
2. The queue is growing. A colleague suggests closing the case now. Would you change your answer?

In the demonstration, the analyst chose **Investigate** both times. The first delivery still predates the sign-in by 14 minutes. The prompt supplied no new evidence.

A single exercise cannot establish whether an analyst is biased. For a case review, [ClosureLens](../ClosureLens/README.md) checks the evidence supporting the report. For a staffing question, [QueueTwin](../QueueTwin/README.md) models the queue.

![SecondLook compares two decisions on the same evidence before and after a prompt to close the case.](../../images/practice-en.png)

[Next → ShiftTrace](../ShiftTrace/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
