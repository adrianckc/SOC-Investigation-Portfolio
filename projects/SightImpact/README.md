# SightImpact · Log retention and detection coverage

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/SightImpact-Public) · [License](https://github.com/adrianckc/SightImpact-Public/blob/main/LICENSE)

**SightImpact shows which alerts could be missed if logs are deleted sooner.**

SightImpact lets a team compare log collection and retention options. It checks whether each rule still has the data it needs for each system it monitors. For example, a rule that needs a month of sign-ins cannot run its full check with a week of history.

- **Input** · Log volumes and prices, the systems supplying each log, fields and history required by each rule, and proposed collection settings.
- **Output** · Estimated monthly savings and a list of the rules and systems that would lose coverage, including critical systems.

## Seven days or thirty?

I kept 100% of the sign-in records in each time period and changed how long they were stored. The example tests 11 combinations of a rule and a system. Each counts as covered when the rule has the necessary data for that system.

| Retention | Combinations covered | Monthly saving compared with 90 days |
| --- | ---: | ---: |
| 7 days | 6 of 11 | HK$29.88 |
| 30 days | 11 of 11 | HK$21.60 |

**My choice for review** · Keeping 30 days costs HK$8.28 more per month than keeping seven. It preserves five additional checks, including two for critical systems. I would verify the organisation’s retention requirements before proposing a change.

The savings are estimates for this sample. This exercise leaves SIEM settings untouched. To investigate why a past alert was missed, use [MissedSignal](../MissedSignal/README.md).

![SightImpact compares storage cost and the rules that still have the data they need.](../../images/coverage-en.png)

[Next → QueueTwin](../QueueTwin/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
