# SightImpact · Log retention and detection coverage

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/SightImpact-Public) · [License](https://github.com/adrianckc/SightImpact-Public/blob/main/LICENSE)

**LAB-008** · [Download a separate sample (繁中 ZIP)](https://adrianchoy.xyz/assets/SightImpact-zh-HK.zip). Unzip and open the HTML in a browser. The sample uses a different dataset.

For the [HTML source](https://github.com/adrianckc/SightImpact-Public/blob/main/samples/SightImpact-zh-HK.html), select **Download raw file** on desktop or **⋯ → Download** in the file toolbar on mobile.

**SightImpact shows which alerts could be missed if logs are deleted sooner.**

SightImpact lets a team compare log collection and retention options. It checks whether each rule still has the data it needs for each system it monitors. For example, a rule that needs a month of sign-ins cannot run its full check with a week of history.

- **Input** · Log volumes and prices, the systems supplying each log, fields and history required by each rule, and proposed collection settings.
- **Output** · Estimated monthly savings and a list of the rules and systems that would lose coverage, including critical systems.

## Seven days or thirty?

I kept 100% of sign-in records in LAB-008 and varied only the retention period. Each check covers one **asset × detection technique** pair. A pair is covered if at least one rule can still detect that technique on that asset. Multiple rules for the same pair count once.

Monthly savings are relative to 90 days.

- **7 days** · 6 of 11 covered · HK$29.88 saved.
- **30 days (recommended for review)** · 11 of 11 covered · HK$21.60 saved.
- **90 days** · 11 of 11 covered · HK$0.00 difference.

**My choice for review** · Keeping 30 days costs HK$8.28 more per month than keeping seven. It preserves five additional checks, including two for critical systems. I would verify the organisation’s retention requirements before proposing a change.

The savings are estimates for this sample. This exercise leaves SIEM settings untouched. To investigate why a past alert was missed, use [MissedSignal](../MissedSignal/README.md).

![SightImpact compares storage cost and the rules that still have the data they need.](../../images/coverage-en.png)

[Next → QueueTwin](../QueueTwin/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
