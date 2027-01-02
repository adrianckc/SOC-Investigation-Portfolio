# SOC Investigation Portfolio

**English** · [香港繁體中文](README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)

**[55-second recruiter cut (MP4)](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_LinkedIn_55s.mp4)** · [Read the LAB-008 mailbox investigation](projects/ClosureLens/README.md#lab-008)

**[Download the ClosureLens offline interview demo (ZIP)](https://adrianchoy.xyz/assets/ClosureLens-Interview.zip)** · Unzip and open the HTML in a desktop browser.

**Public demo** · The video shows a synthetic investigation in ClosureLens v2.2.0. The offline ZIP does not include the private edition.

**[ClosureLens v3.5 · Private edition](projects/ClosureLens/README.md#human-validation)**

Would an analyst spot the same missing evidence working alone, with an evidence engine or with local AI assistance? The human validation workflow compares decision accuracy, investigation completeness and time per case. **248 automated tests passed** in v3.5. Human results are pending.

## Three independent investigation demos

**Offline simulation** · IBM QRadar · Microsoft Sentinel · Splunk · Elastic

All four sets of records are synthetic. No live SIEM was connected.

### 1 · Why was an alert missed?

[Start with LAB-001](docs/CASE_STUDY.md). Check whether logs arrived, compare parsed fields with the original records and inspect rule conditions. When a shared condition changes, identify the rules to retest. [Explore the three SIEM labs](#investigation-labs)

### 2 · Is there enough evidence to close the case?

In [ClosureLens LAB-008](projects/ClosureLens/README.md#lab-008), a message arrived 14 minutes before the first observed sign-in. QRadar and Elastic recorded the same sign-in. Count it once, check the earlier forwarding rule and identify what still needs corroboration. In a separate exercise, [SignalGuard AI](https://github.com/adrianckc/SignalGuard-AI-Public) lets you challenge scripted advice without running a model.

### 3 · Which process opened the connection?

Open ST-007 in [SentinelTrace](https://github.com/adrianckc/SentinelTrace). Follow six records to distinguish the parent that wrote the file from the child that read it and opened a TCP connection. [Follow the steps](#windows-case)

## Production experience · IBM QRadar Administration & Detection Engineering

I’m a SOC Systems Analyst. I administer **IBM QRadar** in production and lead four Analyst Programmers in SIEM troubleshooting and incident response. I wrote most of our SOC’s QRadar detection rules, from defining use cases with other teams to testing and tuning the rules to reduce false positives.

I worked with our vendor on two SIEM architecture upgrades that resolved an event processing bottleneck. QRadar is the only SIEM I administer in production. I use Elastic as an end user. Microsoft Sentinel and Splunk appear here only in offline simulations.

<details>
<summary>DFIR and AI validation tools · scope</summary>

## Independent projects · DFIR & AI Security Validation

I built eight Python tools around the ClosureLens dashboard. The following projects run independently of that dashboard and my employer’s systems.

- **Digital forensics and incident response (DFIR)** — Which process wrote a file or opened a connection? [SentinelTrace](https://github.com/adrianckc/SentinelTrace) traces these actions on Windows. [Linux DFIR Lab](https://github.com/adrianckc/DFIR-Lab-Rust) verifies exported Linux case records offline.
- **AI Security Validation** — Can a parser read a new log correctly? [AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab) checks for misread fields and false matches. In [SignalGuard AI](https://github.com/adrianckc/SignalGuard-AI-Public), analysts compare a scripted AI recommendation with a late record that contradicts it. The public demo runs no model.

</details>

<details>
<summary>Full walkthrough, captions and engineering evidence</summary>

[Full English narrated walkthrough (3:50, MP4)](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_Full_Demo.mp4) · [Captions and SHA-256 checksums](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/tag/closurelens-demo-v2.2.0-cinetic) · [Historical v2.1.0 demo](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/tag/closurelens-demo-v2.1.0)

**Technical article:** [When AI Says an Alert Is Safe: Why SOC Closure Still Needs Evidence](docs/WHEN_AI_SAYS_AN_ALERT_IS_SAFE.md)

**Engineering evidence:** [Version-pinned validation, CI and benchmarks](docs/VALIDATION.md)

</details>

<a id="windows-case"></a>

## From a Windows alert to the evidence

**[SentinelTrace](https://github.com/adrianckc/SentinelTrace) · Rust · Windows x64** · [v1.1.0 portable ZIP and checksum](https://github.com/adrianckc/SentinelTrace/releases/tag/v1.1.0)

Which process wrote the file, and which one connected to the network? I built SentinelTrace to put process, file, Registry, DNS and network events on one timeline.

1. Extract the full ZIP and open `sentineltrace-desktop.exe`. The demo opens without starting a capture.
2. In **Alerts**, choose **ST-007** and open all six evidence items.
3. Compare the parent process writing the file with the child reading it and opening a TCP connection. Cite the original events in the handover. The score alone cannot establish a compromise.

<a id="investigation-labs"></a>

## When a SIEM alert is missing

Before tuning a rule, check the data it depends on. Each lab below has its own synthetic case. Download any HTML report and open it locally without installing the tool.

### Did the logs arrive?

[SIEM Telemetry Health Auditor](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor) · [Download offline report](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/releases/download/v0.1.0-rc.1/synthetic-report.html)

Of 14 required sources, 10 matched a single inventory entry. Only one passed both source and collector health checks. Check the heartbeat and latest event time before treating silence as normal.

### Did the parser read the right fields?

[AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab) · [Download offline report](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/releases/download/v0.1.0-rc.1/synthetic-report.html)

Compare an AI draft with a manual parser on held-out examples and unrelated records. Both passed the supported cases. The result gives no reason to prefer the AI draft on accuracy alone.

### Which rules need another test?

[Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph) · [Download offline report](https://github.com/adrianckc/Detection-Engineering-Graph/releases/download/v0.1.0-rc.1/synthetic-report.html)

Compare two snapshots and follow dependencies back from changed building blocks. The example flags three rules to retest. The graph alone cannot tell you whether any of them failed.

All three are **v0.1.0-rc.1** release candidates. See the validation links below for test scope and limitations.

<details>
<summary>Offline demos, downloads, tests and release evidence</summary>

## Start here · selected projects

- [Why was an alert missed? Read LAB-001](docs/CASE_STUDY.md)

### Try a demo offline

- Does the evidence support the AI suggestion?<br>[SignalGuard AI v1.10-demo](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.10-demo) · [Offline HTML demo](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.10-demo/demo.html)

- Which vulnerability needs attention first?<br>[Signal Desk](https://github.com/adrianckc/SignalDesk-Public) · [Offline demo ZIP](https://github.com/adrianckc/SignalDesk-Public/archive/refs/heads/main.zip)

- Would a longer lookback help?<br>[MissedSignal v1.1.0](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [Offline interview kit](https://github.com/adrianckc/MissedSignal-Public/releases/download/v1.1.0/MissedSignal-v1.1.0-interview.zip)

### Verify the implementation

- How does the dashboard work?<br>[ClosureLens dashboard v2.2.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) · [Source ZIP](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip)

- Can I reproduce the review?<br>[ClosureLens Review Engine v2.2.0](https://github.com/adrianckc/ClosureLens-Review-Engine/releases/tag/v2.2.0) · [Local MCP + Skill](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.2.0/docs/MCP.md) · [Python CLI/library](https://github.com/adrianckc/ClosureLens-Review-Engine#quick-start)

- How can I query evidence read-only?<br>[SOC MCP Hub v1.0.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) · [Local MCP + Skill](https://github.com/adrianckc/ClosureLens-Public/blob/soc-mcp-v1.0.0/soc_mcp/README.md)

- How do I receive signed events?<br>[SOC Event Gateway v1.0.1](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1) · [Local signed webhook setup](https://github.com/adrianckc/ClosureLens-Public/blob/soc-events-v1.0.1/soc_events/README.md)

- How can I check Linux records?<br>[DFIR Lab Rust v0.3.1](https://github.com/adrianckc/DFIR-Lab-Rust/releases/tag/v0.3.1) · [MCP + Skill](https://github.com/adrianckc/DFIR-Lab-Rust/releases/tag/mcp-v1.0.0) · [Build from source](https://github.com/adrianckc/DFIR-Lab-Rust#build-and-try-the-offline-demo)

<details>
<summary>Public scope, licensing and verification</summary>

- SOC Investigation Portfolio<br>Eight tools under PolyForm Noncommercial; simulated evidence, no live SIEM
- SignalGuard AI v1.10-demo<br>Scripted suggestions; 120 offline functional combinations and [CI](https://github.com/adrianckc/SignalGuard-AI-Public/actions/runs/52511185314), not AI accuracy
- Signal Desk<br>No software license granted for public demo; six public historical recount tests; 251 tests and 23 sources refer to private v1.4.6 as reported
- ClosureLens dashboard v2.2.0<br>PolyForm Noncommercial; 146 local regressions and [main CI 5/5](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511162951); human review
- MissedSignal v1.1.0<br>Indexed Python, evidence search and baseline/trial separation; [main CI 6/6](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209)
- ClosureLens Review Engine v2.2.0<br>Apache-2.0 standalone source; [Windows/Linux, MCP and supply-chain checks](https://github.com/adrianckc/ClosureLens-Review-Engine/actions/runs/52415064509); [actual Codex invocation](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.2.0/docs/CODEX_SMOKE.md); separate from dashboard
- SOC MCP Hub v1.0.0<br>Four pinned standalone analyzers, eight read-only tools; [Windows/Linux CI](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52422402856), 17 full synthetic case comparisons and actual GPT-6.3 Astra calls; lab only
- SOC Event Gateway v1.0.1<br>Five pinned analyzers; 34 full synthetic HTTP cases, hardened private file access, [Windows/Linux exact-tag CI (27 applicable tests per OS)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/53144224558), HMAC, replay protection, durable deduplication, queues and native DFIR receipts; local lab only
- DFIR Lab Rust v0.3.1 · MCP + Skill<br>Apache-2.0 offline source-only lab; [Windows/Linux checks](https://github.com/adrianckc/DFIR-Lab-Rust/actions/runs/52346728368); bounded synthetic journal, auth and audit exports

</details>

All checks refer to the stated editions and test scenarios. They do not establish production effectiveness or a guarantee of security. No licensing changes are implied.

**Historical performance evidence (v1.0.1, 29 December 2026):** [MissedSignal v1.0.1](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.0.1) introduced indexed Python (no Rust). Windows replay-only benchmarks measured 9.90× sparse and 3.54× dense speedups; small cases are nearly unchanged. [192 regression tests per OS, 3,131 frozen report comparisons, browser and Docker](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52411118276). Synthetic results are not end-to-end speed claims.

## SIEM lab validation and release evidence

The following checks cover synthetic examples on Windows and Linux with Python 3.12 and 3.14. Each project is licensed under Apache-2.0.

- [SIEM Telemetry Health Auditor](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/releases/tag/v0.1.0-rc.1)<br>14 required expectations; 10 uniquely mapped and 1 healthy, not detection coverage. [37 tests per OS](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/blob/v0.1.0-rc.1/docs/VALIDATION.md) [4/4](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/actions/runs/52483075800)
- [Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph/releases/tag/v0.1.0-rc.1)<br>Five node and six relationship changes; three conservative rule review candidates, not causal impact. [36 tests per OS](https://github.com/adrianckc/Detection-Engineering-Graph/blob/v0.1.0-rc.1/docs/VALIDATION.md) [4/4](https://github.com/adrianckc/Detection-Engineering-Graph/actions/runs/52483213130)
- [AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/releases/tag/v0.1.0-rc.1)<br>Local Qwen3.8: 104/104 expected fields, 0/64 negative matches across two repeats; manual baseline also exact. 48 unique supported holdouts, not production accuracy. [33 tests per OS](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/blob/v0.1.0-rc.1/docs/VALIDATION.md) [4/4](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/actions/runs/52483439822)

Each release includes source ZIP, offline synthetic report and SHA-256 checksums. These are separate labs, not additional tools in the existing ClosureLens dashboard.

</details>

<details>
<summary>SignalGuard AI and Signal Desk walkthroughs</summary>

## [SignalGuard AI v1.10](https://github.com/adrianckc/SignalGuard-AI-Public) · Checking AI suggestions against evidence

**Can a gateway block justify closing an alert?** At 09:05, the analyst sees a block and a forwarded copy of the same decision. At 09:12, a late proxy record shows an allow. I built SignalGuard AI to help analysts check the suggestion against each record and explain what they still need to verify.

**[Download the bilingual offline demo](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.10-demo/demo.html)** and open the saved HTML file. Try the gateway and account cases, cite a record and save a bilingual handover. Choose an unaided review, evidence hints or a scripted AI example.

The public demo uses synthetic IBM QRadar, Microsoft Sentinel, Splunk and Elastic views. It runs no model and takes no action. The full implementation with optional local AI stays private. [Demo terms](https://github.com/adrianckc/SignalGuard-AI-Public/blob/v1.10-demo/NOTICE.md) · [Release and checksum](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.10-demo)

[![SignalGuard AI v1.10 showing a late record that changes the analyst's review. Offline simulation by Adrian Choy.](https://raw.githubusercontent.com/adrianckc/SignalGuard-AI-Public/v1.10-demo/preview.png)](https://github.com/adrianckc/SignalGuard-AI-Public)

## [Signal Desk](https://github.com/adrianckc/SignalDesk-Public) · Vulnerability review

**Which patch needs attention first?** I built Signal Desk to compare public advisories with authorised software inventories. It flags missing build details and helps analysts draft English and Traditional Chinese replies for management.

**Private v1.4.6 · Local validation on 27 December 2026.** I added checks for gaps and duplicates in NVD imports. Two reads of the same 90-day window with different page sizes returned the same **112,342 CVE IDs**. Across all **23 sources**, the full index held **137,401 distinct CVEs**. The build passed **251 automated tests**. Confirming exposure still requires local asset evidence.

**Try the separate public demo.** Download the [bilingual offline demo](https://github.com/adrianckc/SignalDesk-Public/archive/refs/heads/main.zip), extract the ZIP, open `demo.html` and switch between a known build, an incomplete record and a reported patch. Each fictional case shows what an analyst should verify next.

**59 → 283 of 392 notices.** On a fixed HKCERT and GovCERT.HK sample, I improved version-range coverage from **15.1% to 72.2%** between v1.3.1 and v1.3.2. A notice counts once when at least one product has a comparable range. [Recount the observations](https://github.com/adrianckc/SignalDesk-Public/blob/main/docs/method.md). The full implementation remains private. The [public demo has separate terms](https://github.com/adrianckc/SignalDesk-Public/blob/main/NOTICE.md).

</details>

<details>
<summary>ClosureLens and MissedSignal demos and release checks</summary>

## ClosureLens v2.2.0 Stable

**Can the evidence support closing the case?** ClosureLens shows which claims still hold when new records arrive, what is missing and what a reviewer needs to check next. The reviewer makes the final decision.

[**Download the source ZIP**](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip) · [SHA-256](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/SHA256SUMS.txt) · [Release notes](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) · [Windows and Linux setup](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.md)

**Release checks · 29 December 2026:** The release-labeled Windows build passed 146 regression tests, full browser/PDF workflow and seven offline engines. [Main CI (5/5)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511162951) and [release tag CI (5/5)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812340) passed; [optional MCP (4/4)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812268) and [Event Gateway (3/3)](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812227) also passed at the tag. LAB-008 review findings remained unchanged. [Detailed validation](docs/VALIDATION.md).

[![Actual ClosureLens v2.2.0 review: four failed checks, decision Pending](https://raw.githubusercontent.com/adrianckc/ClosureLens-Public/v2.2.0/docs/review-overview.png)](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/docs/review-overview.png)

**Historical v2.1.0 release checks · 25 December 2026** — The same [146 ClosureLens tests](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705598828) passed on Windows and Linux. [CodeQL](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705191290) and Gitleaks reported no findings. Neither pip-audit nor npm audit reported known vulnerabilities in the dependencies checked.

### Interactive Investigation Graph

The graph below shows **v2.0**. The dashboard release is listed separately above.

**Four records, three events.** In this finance mailbox case, Sentinel recorded a forwarding rule and Splunk recorded a delivery. QRadar and Elastic both recorded the **same sign-in**. The graph lets a reviewer follow that sign-in back to both records without counting it twice.

<a href="images/graph-evidence-en.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SOC-Investigation-Portfolio/main/images/graph-evidence-en-mobile.png">
    <img src="images/graph-evidence-en.png" alt="ClosureLens evidence view (v2.0 preview). The QRadar and Elastic lines meet at one sign-in at 10:01 UTC, 14 minutes after the 09:47 delivery.">
  </picture>
</a>

Switch from **Evidence** to **Tools** in the local dashboard to open any of the eight tools. For example, follow a delivered message from ExposureLedger to BlockImpact to see which services might be affected by blocking its destination.

[Follow the case](projects/ClosureLens/README.md) · [View all eight tools on the graph](images/graph-tools-en.png) · [Run the 90-second demo locally](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/INVESTIGATION_GRAPH.md)

## MissedSignal: detection replay workspace

**MissedSignal v1.1.0 Stable (29 December 2026):** the selected run and baseline/trial distinction stay visible; evidence search is scoped to display. A modeled match is not a recorded alert. [Main CI (6/6)](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209) and [release tag CI (6/6)](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511827943) passed. [Download the updated offline interview kit](https://github.com/adrianckc/MissedSignal-Public/releases/download/v1.1.0/MissedSignal-v1.1.0-interview.zip) · [Release](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [Three-page English speaking notes](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/samples/portfolio/MissedSignal-v1.1.0-interview-en.pdf).

**10:01 sign-in → 10:05 still unavailable → 10:08 searchable.** By 10:10, the five-minute window had moved past the sign-in.

![LAB-008 · MissedSignal replay in ClosureLens (UTC)](images/lab008-replay-en.png)

LAB-008 · MissedSignal replay in ClosureLens (UTC) · [Full desktop timeline](images/qradar-en.png)

[Full comparison gallery (desktop, tablet and phone)](images/missedsignal-ui-review-20261229.png)

Actual candidate captures before the v1.1.0 release-label update; no live SIEM data. [Public UI verification record](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/docs/UI_REVIEW_CANDIDATE.md).

</details>

## What does each tool do?

Select a tool for a worked example, or GitHub for its code, tests and Docker setup. [ClosureLens](https://github.com/adrianckc/ClosureLens-Public) hosts the dashboard and a guided interview at `/workflow/interview`. Local AI is off by default.

- [**MissedSignal**](projects/MissedSignal/README.md) · [漏報排查](projects/MissedSignal/README.zh-HK.md)<br>Helps analysts find out why the SIEM did not trigger an alert. [GitHub](https://github.com/adrianckc/MissedSignal-Public) · [v1.1.0](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [CI](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209) · [MCP + Skill](https://github.com/adrianckc/MissedSignal-Public/releases/tag/mcp-v1.0.0) · [Security maintenance](https://github.com/adrianckc/MissedSignal-Public/blob/v1.0.2/docs/DEPENDENCY_SECURITY.md) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)
- [**ClosureLens v2.2.0**](projects/ClosureLens/README.md) · [結案證據覆核](projects/ClosureLens/README.zh-HK.md)<br>Links each finding to its evidence so a reviewer can decide whether to close the case. [GitHub](https://github.com/adrianckc/ClosureLens-Public) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)
- [**ExposureLedger**](projects/ExposureLedger/README.md) · [外寄電郵追查](projects/ExposureLedger/README.zh-HK.md)<br>Traces emails to confirm which ones reached an external address. [GitHub](https://github.com/adrianckc/ExposureLedger-Public) · [v1.0.2](https://github.com/adrianckc/ExposureLedger-Public/releases/tag/v1.0.2) · [CI](https://github.com/adrianckc/ExposureLedger-Public/actions/runs/53286071073) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)
- [**BlockImpact**](projects/BlockImpact/README.md) · [封鎖影響評估](projects/BlockImpact/README.zh-HK.md)<br>Shows which systems could be affected by blocking a domain or IP address. [GitHub](https://github.com/adrianckc/BlockImpact-Public) · [v1.0.0](https://github.com/adrianckc/BlockImpact-Public/releases/tag/v1.0.0) · [CI](https://github.com/adrianckc/BlockImpact-Public/actions/runs/53287384254) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0)
- [**SightImpact**](projects/SightImpact/README.md) · [日誌保留試算](projects/SightImpact/README.zh-HK.md)<br>Shows which alerts could be missed if logs are deleted sooner. [GitHub](https://github.com/adrianckc/SightImpact-Public) · [v1.1.1](https://github.com/adrianckc/SightImpact-Public/releases/tag/v1.1.1) · [CI](https://github.com/adrianckc/SightImpact-Public/actions/runs/53287105861) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0)
- [**QueueTwin**](projects/QueueTwin/README.md) · [人手與積壓試算](projects/QueueTwin/README.zh-HK.md)<br>Estimates how team size affects the number of alerts waiting for review. [GitHub](https://github.com/adrianckc/QueueTwin-Public) · [v1.1.1](https://github.com/adrianckc/QueueTwin-Public/releases/tag/v1.1.1) · [CI](https://github.com/adrianckc/QueueTwin-Public/actions/runs/53286326026) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0)
- [**SecondLook**](projects/SecondLook/README.md) · [結案判斷演練](projects/SecondLook/README.zh-HK.md)<br>Tests whether pressure to close a case changes an analyst’s decision. [GitHub](https://github.com/adrianckc/SecondLook-Public) · [v1.0.1](https://github.com/adrianckc/SecondLook-Public/releases/tag/v1.0.1) · [Skill](https://github.com/adrianckc/SecondLook-Public/blob/v1.0.1/.agents/skills/secondlook-decision-rehearsal/SKILL.md) · [CI](https://github.com/adrianckc/SecondLook-Public/actions/runs/53286587393)
- [**ShiftTrace**](projects/ShiftTrace/README.md) · [交更工作追蹤](projects/ShiftTrace/README.zh-HK.md)<br>Shows the next shift who owns each open task and when it is due. [GitHub](https://github.com/adrianckc/ShiftTrace-Public) · [v1.0.1](https://github.com/adrianckc/ShiftTrace-Public/releases/tag/v1.0.1) · [Skill](https://github.com/adrianckc/ShiftTrace-Public/blob/v1.0.1/.agents/skills/shifttrace-handover/SKILL.md) · [CI](https://github.com/adrianckc/ShiftTrace-Public/actions/runs/53286841294) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)

Each tool also works on its own.

## One case, eight different jobs

A finance mailbox started forwarding email outside the company. The analyst found a successful sign-in. **Did that sign-in explain the first delivery?**

| Time (UTC) | Evidence from the simulated case |
| --- | --- |
| 09:42 | A mailbox forwarding rule changed. |
| 09:47 | The first forwarded message reached an external address. |
| 10:01 | The account signed in successfully. |

**Keep the case open.** The first message arrived **14 minutes before** the sign-in. I would look for an earlier session and check who changed the forwarding rule.

- **Investigate the timeline.** MissedSignal shows why a search could miss the sign-in. ClosureLens finds that the sign-in contradicts the claim that nobody signed in successfully. Two logs describe the same event.
- **Check the impact.** ExposureLedger confirms two deliveries out of 12 messages reviewed. BlockImpact finds that two critical systems also contacted the destination domain. I would check with Finance before proposing a block.
- **Hand over the work.** The graph shows the case before handover. Later in the walkthrough, the next shift accepts six tasks in ShiftTrace. One has proof of completion. Five still need attention.
- **Learn from the case.** SightImpact tests how long to keep logs, QueueTwin tests staffing, and SecondLook lets an analyst practise the closure decision. These exercises stay separate from the evidence.

![Finance mailbox workflow showing how the eight tools fit together and why five tasks remain open.](images/workflow-en.png)

## How I built and tested it

I connected the eight Python tools to a React and TypeScript interface through FastAPI. I reopened this case in each tool and rebuilt the dashboard from their exports. The findings matched for this case. Reports are available in English and Traditional Chinese. Local AI is optional and was off throughout this example.

**Four simulated exports** · [IBM QRadar](images/qradar-en.png) · [Microsoft Sentinel](images/sentinel-en.png) · [Splunk](images/splunk-en.png) · [Elastic](images/elastic-en.png). [Compare the rule replays in MissedSignal](projects/MissedSignal/README.md).

**My SOC experience** · IBM QRadar is the only SIEM I have administered in production. I lead Analyst Programmers in troubleshooting SIEM issues and handling security incidents. I use Elastic as an end user. Microsoft Sentinel and Splunk appear here only in simulations.

---

## Source and license

Each of the eight SOC tool repositories includes the core source, tests, Docker setup and technical guides in English and Traditional Chinese. The originals and their development histories remain private. This portfolio hosts the case walkthroughs and watermarked screenshots.

The original code in the eight public editions is available under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Noncommercial use, modification and sharing are subject to its terms. Pass along the license or its URL and keep the required attribution in `NOTICE`. Third-party materials retain their own terms. For commercial use, contact [Adrian Choy (@adrianckc)](https://github.com/adrianckc) separately.
