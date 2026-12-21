# ExposureLedger · Email delivery tracing

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/ExposureLedger-Public) · [License](https://github.com/adrianckc/ExposureLedger-Public/blob/main/LICENSE)

**ExposureLedger traces emails to confirm which ones reached an external address.**

ExposureLedger traces each message through the forwarding rule in effect at the time. It then checks mail transport records for evidence that the message reached an external destination.

- **Input** · Mailbox rule changes, message times, delivery traces and any independent review records for the same mailbox and period.
- **Output** · A message-by-message list showing which deliveries are confirmed, what evidence supports them and which still need independent verification.

## Twelve messages, two confirmed deliveries

| Message | What the records show | Follow-up |
| --- | --- | --- |
| **M02** | A delivery trace matches a separate review record by trace ID, time and forwarding action. | Keep both records with the finding. |
| **M06** | A trace confirms delivery. The separate review record does not cover it. | Request independent evidence for this delivery. |

The other ten include two blocked messages, one internal message, three outside the review period and four with uncertain delivery status. Even for M02 and M06, the records do not tell us whether anyone read the mail.

**Next step** · Pass the external domain to [BlockImpact](../BlockImpact/README.md) to check business dependencies. Send the M06 evidence request to [ShiftTrace](../ShiftTrace/README.md) so the next shift can follow up.

![ExposureLedger shows two confirmed deliveries. The selected message M06 has a delivery trace but no independent match.](../../images/delivery-en.png)

[Next → BlockImpact](../BlockImpact/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
