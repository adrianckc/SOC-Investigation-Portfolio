# SOC investigation portfolio

**English** · [香港繁體中文](README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)

**Two messages left a finance mailbox. Could the sign-in explain the first delivery?** The first confirmed delivery came 14 minutes before that sign-in. I would keep the case open and look for an earlier session.

I built eight Blue Team tools around one local dashboard. This walkthrough follows a synthetic case from rule replay to shift handover. Each project and SIEM link opens a watermarked screenshot.

![Finance mailbox investigation across eight projects, from verifying evidence to handing over five open tasks.](images/workflow-en.png)

## What the four SIEM exports show

[**MissedSignal**](images/qradar-en.png) replayed nine scheduled runs across four rules. I changed the lookback from five to ten minutes and kept the original alert counts. QRadar and Elastic tracked the same sign-in, Sentinel tracked a mailbox rule change, and Splunk recorded mail forwarding.

| SIEM | Replay hits | Alerts |
|---|---:|---:|
| [IBM QRadar](images/qradar-en.png) | 0 → 1 | 0 |
| [Microsoft Sentinel](images/sentinel-en.png) | 0 → 1 | 0 |
| [Splunk](images/splunk-en.png) | 2 → 2 | 2 |
| [Elastic](images/elastic-en.png) | 1 → 2 | 0 |

The sign-in became searchable at 10:04 UTC in Elastic and 10:08 in QRadar. Only Elastic could see it at the 10:05 run. The longer window recovered one QRadar hit and repeated the Elastic hit. **One sign-in, two Elastic hits, zero recorded Elastic alerts.** I would check alert logs and suppression settings before assigning a cause.

![Elastic replay with two overlapping windows, one unique event and zero recorded alerts.](images/elastic-en.png)

## How the evidence changed the investigation

[**ClosureLens**](images/review-en.png) checked the original review against evidence that arrived later. QRadar and Elastic described the same sign-in. Counting it once was enough to contradict the claim of zero successful sign-ins.

> **09:42** Mailbox rule changed → **09:47** First delivery → **10:01** Successful sign-in. All times UTC.

[**ExposureLedger**](images/delivery-en.png) followed the mail records. Transport traces confirmed two external deliveries. Only M02 also matched a separate review record. M06 needed a follow-up. The traces alone cannot tell us whether anyone read either message.

[**BlockImpact**](images/impact-en.png) checked the destination against connection history. Two critical systems had 57 permitted connections to that domain, and an exception was active. I would ask Finance to confirm the invoicing dependency before considering a block.

## What would change the decision?

- [**SightImpact**](images/coverage-en.png) tested identity log retention. With sampling held constant, coverage rose from 6 of 11 rule and asset pairs at 7 days to all 11 at 30 days.
- [**QueueTwin**](images/staffing-en.png) used the two recorded alerts for a staffing exercise. With one L1 analyst, adding one L2 analyst reduced the simulated backlog from two to zero.
- [**SecondLook**](images/practice-en.png) kept the evidence fixed while introducing pressure to close. In this rehearsal the decision stayed “Investigate”. Practice answers stay separate from case evidence.

## What the next shift owns

[**ShiftTrace**](images/handover-en.png) recorded six tasks accepted by the Gold shift. Transport proof cleared one mail task. **Five tasks remained, including four failed closure checks and the service-owner follow-up.** Gold still needed to verify the outstanding evidence and confirm the business impact.

---

**Validation** · I reopened the case inputs in all eight standalone tools and reassembled the dashboard from their exports. The findings matched for this case. I used synthetic data with AI off and no live SIEM connection. The dashboard supports English and Traditional Chinese reports. Local AI is optional.

**Interview preview** · I can demonstrate the working system live. This repository contains documentation and watermarked images only. The source and runnable builds remain private. Please credit [@adrianckc](https://github.com/adrianckc) when sharing this portfolio.
