# MissedSignal v1.1.0 · Missed alert analysis

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/MissedSignal-Public) · [License](https://github.com/adrianckc/MissedSignal-Public/blob/main/LICENSE)

**10:01 sign-in → 10:05 still unavailable → 10:08 searchable.** By 10:10, the five-minute window had moved past the sign-in.

![LAB-008 · MissedSignal replay in ClosureLens (UTC)](../../images/lab008-replay-en.png)

LAB-008 · MissedSignal replay in ClosureLens (UTC) · [Full desktop timeline](../../images/qradar-en.png)

[Full comparison gallery (desktop, tablet and phone)](../../images/missedsignal-ui-review-20261229.png)

Actual candidate captures before the v1.1.0 release-label update; no live SIEM data. [Public UI verification record](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/docs/UI_REVIEW_CANDIDATE.md).

**MissedSignal helps analysts find out why the SIEM did not trigger an alert.**

MissedSignal reconstructs what a detection rule could see each time it ran. An analyst can change the search window and compare the replay with the alerts in the original export.

- **Input** · When the event happened, when its log arrived and became searchable, the rule schedule, the search window and any recorded alerts.
- **Output** · A timeline showing which runs could find the event, which missed it and which counted it more than once.

**MissedSignal v1.1.0 Stable (29 December 2026):** the selected run and baseline/trial distinction stay visible; evidence search is scoped to display. A modeled match is not a recorded alert. [Main CI (6/6)](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209) and [release tag CI (6/6)](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511827943) passed. [Download the updated offline interview kit](https://github.com/adrianckc/MissedSignal-Public/releases/download/v1.1.0/MissedSignal-v1.1.0-interview.zip) · [Release](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [Three-page English speaking notes](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/samples/portfolio/MissedSignal-v1.1.0-interview-en.pdf).

## How a sign-in fell between two searches

In the IBM QRadar sample, the sign-in happened at **10:01 UTC**. The log arrived at 10:03 but only became searchable at **10:08**.

1. At **10:05**, the rule searched the right period. The log was still unavailable.
2. At **10:10**, the log was searchable. A five-minute search started at 10:05, after the sign-in.
3. Replaying the 10:10 run with a ten-minute window brought the sign-in back into view.

## Would a longer search help every rule?

I replayed nine scheduled runs across four rules. A **hit** means a rule matched an event during replay. A **recorded alert** is an alert already present in the sample. Select a platform to see its replay.

Replay hits are shown as **5 minutes → 10 minutes**.

- [IBM QRadar](../../images/qradar-en.png) · Sign-in<br>Replay hits **0 → 1** · Recorded alerts **0**
- [Microsoft Sentinel](../../images/sentinel-en.png) · Mailbox rule change<br>Replay hits **0 → 1** · Recorded alerts **0**
- [Splunk](../../images/splunk-en.png) · Mail forwarding<br>Replay hits **2 → 2** · Recorded alerts **2**
- [Elastic](../../images/elastic-en.png) · Same sign-in<br>Replay hits **1 → 2** · Recorded alerts **0**

The [Elastic timeline](../../images/elastic-en.png) shows the same sign-in was searchable at 10:04. With overlapping windows, both the 10:05 and 10:10 runs found it. **One sign-in produced two replay hits. The export still contained zero alerts for it.**

I would check alert logs and suppression settings before changing the rule. [ClosureLens](../ClosureLens/README.md) uses the sign-in evidence to check the case report. [QueueTwin](../QueueTwin/README.md) uses the two recorded alerts for its staffing exercise.

[Next → ClosureLens](../ClosureLens/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
