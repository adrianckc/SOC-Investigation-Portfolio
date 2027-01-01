# ClosureLens

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md)

<a id="human-validation"></a>

## Private v3.5 · Human validation

Can an analyst tell when two alerts describe one login? ClosureLens checks the records, and SignalGuard AI checks whether an AI recommendation cites evidence that supports it. The analyst decides whether to escalate, investigate further or request a closure review.

| Review mode | What the analyst sees |
| --- | --- |
| Manual | The original synthetic records |
| Evidence engine | The records plus checks for duplicates, missing evidence and late arrivals |
| Optional local AI | The same checks plus an AI recommendation and its supporting evidence |

Each participant reviews four cases per mode, eight with AI off or twelve with AI on. A separate scorecard tracks decision accuracy, investigation completeness and elapsed time including AI wait time. Reviewers can flag missed escalations and premature requests for closure review.

**All 248 automated tests passed in the private edition.** Human validation results are pending. The private software and assessment materials are not included in the public downloads.

## Public demo and source · v2.2.0 Stable

[**Download the source ZIP**](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip) · [SHA-256](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/SHA256SUMS.txt) · [Release notes](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) · [Source, tests and Docker guide](https://github.com/adrianckc/ClosureLens-Public) · [License](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/LICENSE)

**ClosureLens checks whether there is enough evidence to close a case.**

The dashboard brings eight SOC tools together. A reviewer can trace a finding back to its sources, check what was available at the first review and see what changed when more evidence arrived.

**Four-platform offline simulation** · IBM QRadar · Microsoft Sentinel · Splunk · Elastic<br>
Both examples use synthetic data. No live SIEM or AI model is required.

## What changed after the first review?

In [Late evidence](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/examples/01%20Late%20evidence.json), a sign-in at 10:01 UTC reached the analyst at 10:08, after the first review. Receipt `E2` links to event `EV-01`. The claim of zero successful sign-ins now fails. The count of denied MFA requests stays at zero.

After [setup](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.md), run `python app.py "examples/01 Late evidence.json"` from the extracted folder with the virtual environment active. Expect **1 supported claim, 1 changed claim and 2 blockers**. The review stays pending for a human decision.

The separate **LAB-008** case below shows how the eight tools work together.

## LAB-008

### Interactive Investigation Graph

The graph below shows **v2.0**. The dashboard release is listed separately above.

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

## Public v2.2.0 release verification

**Release checks · 29 December 2026:** The release-labeled Windows build passed 146 regression tests, full browser/PDF workflow and seven offline engines. [Main CI (5/5)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511162951) and [release tag CI (5/5)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812340) passed; [optional MCP (4/4)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812268) and [Event Gateway (3/3)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812227) also passed at the tag. LAB-008 review findings remained unchanged. [Detailed validation](../../docs/VALIDATION.md).

[![Actual ClosureLens v2.2.0 review: four failed checks, decision Pending](https://raw.githubusercontent.com/adrianckc/ClosureLens-Public/v2.2.0/docs/review-overview.png)](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/docs/review-overview.png)

## Historical v2.1.0 checks · 25 December 2026

- [Windows and Linux CI](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705598828) passed the same 146 ClosureLens tests on each platform. The release workflow also verified Docker, bilingual PDF reports and the offline dashboard.
- [CodeQL](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705191290) reported no findings for Python, JavaScript/TypeScript or GitHub Actions. Gitleaks found no secrets. pip-audit and npm audit reported no known vulnerabilities in the dependencies checked.
- At release, GitHub showed zero open code scanning, secret scanning or Dependabot alerts. These results cover the [release commit](https://github.com/adrianckc/ClosureLens-Public/commit/e9c2765113527e4aa65a8103ef7f431a1d02c240) and the checks run at that time.

## Try the graph locally

[Start ClosureLens](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.md), open `/workflow?case=05-soc&tab=graph` and choose **Evidence** or **Tools**. The **Graph** link in the local interview demo opens a fresh LAB-008 case. Local AI is off by default.

[90-second walkthrough](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/INVESTIGATION_GRAPH.md) · [Masked report in English](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/samples/workflow/eight-en.pdf) · [繁中報告](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/samples/workflow/eight-zh-HK.pdf)

### Compare the two review times

![ClosureLens checks the claim of zero successful sign-ins against records available at two review times.](../../images/review-en.png)

[Next → ExposureLedger](../ExposureLedger/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
