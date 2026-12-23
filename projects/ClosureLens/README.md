# ClosureLens v2.0

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md)

[Source, tests and Docker guide](https://github.com/adrianckc/ClosureLens-Public) · [License](https://github.com/adrianckc/ClosureLens-Public/blob/main/LICENSE)

**ClosureLens checks whether there is enough evidence to close a case.**

The dashboard brings eight SOC tools together. A reviewer can trace a finding back to its sources, check what was available at the first review and see what changed when more evidence arrived.

**Four-platform offline simulation** · IBM QRadar · Microsoft Sentinel · Splunk · Elastic<br>
LAB-008 uses synthetic exports only. No live SIEM or AI model is required.

## Interactive Investigation Graph

**Could the sign-in explain the forwarded email?** The draft closure report for this finance mailbox says there were no successful sign-ins. Use the graph to check that claim.

<a href="../../images/graph-evidence-en.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SOC-Investigation-Portfolio/main/images/graph-evidence-en-mobile.png">
    <img src="../../images/graph-evidence-en.png" alt="Evidence view of LAB-008 in UTC. QRadar E2 and Elastic E3 both point to AR-11, one successful sign-in.">
  </picture>
</a>

1. Select **Sign-in** under **Evidence**. QRadar E2 and Elastic E3 both describe event `AR-11` at **10:01 UTC**. One observed sign-in is enough to contradict the claim. Open [MissedSignal](../MissedSignal/README.md) to inspect the rule replay.
2. Compare **Delivery** with **Sign-in**. Sentinel recorded the forwarding rule at 09:42 and Splunk recorded delivery at 09:47. The message arrived **14 minutes before** the sign-in. The sequence alone cannot identify who changed the rule.
3. Select **Destination**. [ExposureLedger](../ExposureLedger/README.md) confirms two external deliveries. Only one has a matching independent record. Message `M06` still needs corroboration.

**My decision** · Keep the case open. I would request earlier session records, check who changed the forwarding rule and ask the mail team to verify `M06`.

## Follow the case across eight tools

Switch to **Tools** and select **ExposureLedger**. Follow the shared domain to [BlockImpact](../BlockImpact/README.md). Two critical systems had contacted that domain, so I would check with their owners before proposing a block.

<a href="../../images/graph-tools-en.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SOC-Investigation-Portfolio/main/images/graph-tools-en-mobile.png">
    <img src="../../images/graph-tools-en.png" alt="Tools view before handover. ExposureLedger connects to ClosureLens through a matching trace and to BlockImpact through the destination domain.">
  </picture>
</a>

The graph starts **before handover**. [ShiftTrace](../ShiftTrace/README.md) records the follow-up tasks when the next shift takes over. [SightImpact](../SightImpact/README.md) models log retention, [QueueTwin](../QueueTwin/README.md) models staffing and [SecondLook](../SecondLook/README.md) lets analysts practise the decision. These simulations and exercises stay separate from case evidence.

## Try it locally

The screenshots are previews. [Start ClosureLens](https://github.com/adrianckc/ClosureLens-Public#readme), open `/workflow?case=05-soc&tab=graph` and choose **Evidence** or **Tools**. The **Graph** link in the local interview demo opens a fresh LAB-008 case. Local AI is off by default.

[90-second walkthrough](https://github.com/adrianckc/ClosureLens-Public/blob/main/INVESTIGATION_GRAPH.md) · [Masked report in English](https://github.com/adrianckc/ClosureLens-Public/blob/main/samples/workflow/eight-en.pdf) · [繁中報告](https://github.com/adrianckc/ClosureLens-Public/blob/main/samples/workflow/eight-zh-HK.pdf)

### Compare the two review times

![ClosureLens checks the claim of zero successful sign-ins against records available at two review times.](../../images/review-en.png)

[Next → ExposureLedger](../ExposureLedger/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
