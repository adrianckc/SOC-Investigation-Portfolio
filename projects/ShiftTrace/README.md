# ShiftTrace · Shift handover and follow-up

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/ShiftTrace-Public) · [License](https://github.com/adrianckc/ShiftTrace-Public/blob/main/LICENSE)

**ShiftTrace shows the next shift who owns each open task and when it is due.**

ShiftTrace follows outstanding work across shifts. It keeps a record of the owner, deadline and supporting evidence for each task, so an item left out of a later handover can still be found.

- **Input** · Unresolved checks, follow-up requests, the receiving shift, deadlines, acknowledgements and evidence of completion.
- **Output** · A handover record that separates accepted work from completed work and identifies the tasks still due.

## Six tasks accepted, five still open

The **Gold** shift accepted six tasks in the finance mailbox case.

| Source | Work handed over | Still open |
| --- | --- | ---: |
| [ClosureLens](../ClosureLens/README.md) | Resolve four failed checks, including gaps in the time period covered by the logs. | 4 |
| [ExposureLedger](../ExposureLedger/README.md) | Follow up on the delivery of message M06. | 0 |
| [BlockImpact](../BlockImpact/README.md) | Verify the domain exception with the service owner. | 1 |

New transport evidence completed the mail task. The four closure checks and the service-owner check remain open. Gold owns these five tasks, due at **03:00 UTC the next day**.

**The case stays open.** The transport record completes the assigned task. A reviewer must still check whether the evidence supports each claim before approving closure.

![ShiftTrace shows six tasks accepted by the Gold shift, one with completion evidence and five outstanding.](../../images/handover-en.png)

[Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
