# SOC Investigation Portfolio

**English** · [香港繁體中文](README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)

I built eight tools for security operations centre (SOC) teams. An analyst can investigate a missing alert, check the evidence for closing a case and hand unfinished work to the next shift.

**Personal project · Offline simulation** using synthetic data. No live SIEM connection.

## What does each tool do?

Select a tool for an example and screenshot. Each Chinese title opens the guide in Traditional Chinese.

1. [**MissedSignal**](projects/MissedSignal/README.md) · [漏報排查](projects/MissedSignal/README.zh-HK.md) — Replay a rule to see why it missed a sign-in or counted it twice.
2. [**ClosureLens**](projects/ClosureLens/README.md) · [結案證據覆核](projects/ClosureLens/README.zh-HK.md) — Flag claims in a case report that lack evidence or conflict with the logs.
3. [**ExposureLedger**](projects/ExposureLedger/README.md) · [外寄電郵追查](projects/ExposureLedger/README.zh-HK.md) — Identify which forwarded emails reached an external address.
4. [**BlockImpact**](projects/BlockImpact/README.md) · [封鎖影響評估](projects/BlockImpact/README.zh-HK.md) — Find the services a proposed domain or IP block could disrupt.
5. [**SightImpact**](projects/SightImpact/README.md) · [日誌保留試算](projects/SightImpact/README.zh-HK.md) — Weigh storage savings against the detections that need older logs.
6. [**QueueTwin**](projects/QueueTwin/README.md) · [人手與積壓試算](projects/QueueTwin/README.zh-HK.md) — Test staffing options and count alerts still waiting at shift end.
7. [**SecondLook**](projects/SecondLook/README.md) · [結案判斷演練](projects/SecondLook/README.zh-HK.md) — Practise a closure decision with and without pressure to clear the queue.
8. [**ShiftTrace**](projects/ShiftTrace/README.md) · [交更工作追蹤](projects/ShiftTrace/README.zh-HK.md) — Track unfinished tasks, owners, deadlines and proof of completion.

Each tool works independently. The screenshots show the shared dashboard hosted by **ClosureLens**.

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

I can demonstrate the working tools in an interview. This public repository contains guides and watermarked screenshots only. The source code and runnable builds remain private. Please credit [@adrianckc](https://github.com/adrianckc) when sharing.
