# QueueTwin · Alert backlog and staffing

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/QueueTwin-Public) · [License](https://github.com/adrianckc/QueueTwin-Public/blob/main/LICENSE)

**QueueTwin estimates how team size affects the number of alerts waiting for review.**

QueueTwin simulates an alert moving from initial triage (L1) to specialist review (L2). A shift lead can change staffing at either stage and see where work piles up.

- **Input** · When alerts arrive, which need escalation, time per review, staff per shift and the response target.
- **Output** · How many alerts are finished, still waiting or overdue at the end of the simulation.

## One change to the shift

The Splunk sample contains **two recorded alerts**. Both need specialist review in this exercise. I kept one L1 analyst and a 20-minute target, then changed L2 availability.

| Staffing | Completed | Waiting at the end |
| --- | ---: | ---: |
| One L1, no L2 | 0 | 2 |
| One L1, one L2 | 2 | 0 |

With an L2 analyst available, both alerts finish within the target. In this example, the delay is at specialist review. I would test busier shifts and different handling times before recommending staffing changes.

[MissedSignal](../MissedSignal/README.md) supplies the recorded alert counts. Counting every simulated rule match as a new alert would overstate the workload. [SecondLook](../SecondLook/README.md) explores a separate question about the effect of a busy queue on judgement.

![QueueTwin models the impact of second-level staffing on the two recorded alerts.](../../images/staffing-en.png)

[Next → SecondLook](../SecondLook/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
