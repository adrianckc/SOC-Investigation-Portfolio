# SOC Investigation Portfolio

**English** · [香港繁體中文](README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)

I built eight Python tools to help security operations centre (SOC) analysts investigate alerts and hand over open cases. The tools share one dashboard.

**Offline simulation** · IBM QRadar · Microsoft Sentinel · Splunk · Elastic

I tested the tools with simulated data only. No live SIEM was connected.

## What does each tool do?

Select a tool for a worked example, or GitHub for its code, tests and Docker setup. To try all eight in one case, start [ClosureLens](https://github.com/adrianckc/ClosureLens-Public) and open `/workflow/interview`. Local AI is off by default.

| Tool | How it helps | Source & tests |
| --- | --- | --- |
| [**MissedSignal**](projects/MissedSignal/README.md)<br>[漏報排查](projects/MissedSignal/README.zh-HK.md) | Helps analysts find out why the SIEM did not trigger an alert. | [GitHub](https://github.com/adrianckc/MissedSignal-Public) |
| [**ClosureLens**](projects/ClosureLens/README.md)<br>[結案證據覆核](projects/ClosureLens/README.zh-HK.md) | Checks whether there is enough evidence to close a case. | [GitHub](https://github.com/adrianckc/ClosureLens-Public) |
| [**ExposureLedger**](projects/ExposureLedger/README.md)<br>[外寄電郵追查](projects/ExposureLedger/README.zh-HK.md) | Traces emails to confirm which ones reached an external address. | [GitHub](https://github.com/adrianckc/ExposureLedger-Public) |
| [**BlockImpact**](projects/BlockImpact/README.md)<br>[封鎖影響評估](projects/BlockImpact/README.zh-HK.md) | Shows which systems could be affected by blocking a domain or IP address. | [GitHub](https://github.com/adrianckc/BlockImpact-Public) |
| [**SightImpact**](projects/SightImpact/README.md)<br>[日誌保留試算](projects/SightImpact/README.zh-HK.md) | Shows which alerts could be missed if logs are deleted sooner. | [GitHub](https://github.com/adrianckc/SightImpact-Public) |
| [**QueueTwin**](projects/QueueTwin/README.md)<br>[人手與積壓試算](projects/QueueTwin/README.zh-HK.md) | Estimates how team size affects the number of alerts waiting for review. | [GitHub](https://github.com/adrianckc/QueueTwin-Public) |
| [**SecondLook**](projects/SecondLook/README.md)<br>[結案判斷演練](projects/SecondLook/README.zh-HK.md) | Tests whether pressure to close a case changes an analyst’s decision. | [GitHub](https://github.com/adrianckc/SecondLook-Public) |
| [**ShiftTrace**](projects/ShiftTrace/README.md)<br>[交更工作追蹤](projects/ShiftTrace/README.zh-HK.md) | Shows the next shift who owns each open task and when it is due. | [GitHub](https://github.com/adrianckc/ShiftTrace-Public) |

Each tool also works on its own. **ClosureLens** hosts the shared dashboard shown in the screenshots.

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
- **Hand over the work.** ShiftTrace records six tasks accepted by the next shift. One has proof of completion. Five still need attention.
- **Learn from the case.** SightImpact tests how long to keep logs, QueueTwin tests staffing, and SecondLook lets an analyst practise the closure decision. These exercises stay separate from the evidence.

![Finance mailbox workflow showing how the eight tools fit together and why five tasks remain open.](images/workflow-en.png)

## How I built and tested it

I connected the eight Python tools to a React and TypeScript interface through FastAPI. I reopened this case in each tool and rebuilt the dashboard from their exports. The findings matched for this case. Reports are available in English and Traditional Chinese. Local AI is optional and was off throughout this example.

**Four simulated exports** · [IBM QRadar](images/qradar-en.png) · [Microsoft Sentinel](images/sentinel-en.png) · [Splunk](images/splunk-en.png) · [Elastic](images/elastic-en.png). [Compare the rule replays in MissedSignal](projects/MissedSignal/README.md).

**My SOC experience** · IBM QRadar is the only SIEM I have administered in production. I lead Analyst Programmers in troubleshooting SIEM issues and handling security incidents. I use Elastic as an end user. Microsoft Sentinel and Splunk appear here only in simulations.

---

## Source and license

Each `-Public` repository includes the core source, tests, Docker setup and technical guides in English and Traditional Chinese. The originals and their development histories remain private. This portfolio hosts the case walkthroughs and watermarked screenshots.

The original code in the eight public editions is available under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Noncommercial use, modification and sharing are subject to its terms. Pass along the license or its URL and keep the required attribution in `NOTICE`. Third-party materials retain their own terms. For commercial use, contact [Adrian Choy (@adrianckc)](https://github.com/adrianckc) separately.
