# BlockImpact · Business impact of a proposed block

[← All eight projects](../../README.md) · [香港繁體中文](README.zh-HK.md) · **Offline simulation with synthetic data**

[Source, tests and Docker guide](https://github.com/adrianckc/BlockImpact-Public) · [License](https://github.com/adrianckc/BlockImpact-Public/blob/main/LICENSE)

**LAB-008** · [Download a separate sample (繁中 ZIP)](https://adrianchoy.xyz/assets/BlockImpact-zh-HK.zip). Unzip and open the HTML in a browser. The sample uses a different dataset.

For the [HTML source](https://github.com/adrianckc/BlockImpact-Public/blob/main/samples/BlockImpact-zh-HK.html), select **Download raw file** on desktop or **⋯ → Download** in the file toolbar on mobile.

**BlockImpact shows which systems could be affected by blocking a domain or IP address.**

BlockImpact helps an analyst assess a proposed domain or IP block before requesting a change. It checks who has been connecting to the destination and whether an approved exception applies. It cannot apply a block.

- **Input** · A proposed destination, historical connection records, system criticality, service owners and exceptions with expiry dates.
- **Output** · A list of potentially affected systems, their past connections and the owners and exceptions to check.

## Two critical systems also used the domain

[ExposureLedger](../ExposureLedger/README.md) identified the destination of the forwarded mail. The connection history shows **57 permitted connections from two critical systems** to that same domain, with **one active exception**.

Those records establish past use. They cannot tell us whether blocking the domain today would interrupt invoicing or whether the destination is safe.

**My decision** · Ask Finance to verify the invoicing dependency and confirm the scope and expiry of the exception. Record the service-owner check in [ShiftTrace](../ShiftTrace/README.md) before making a recommendation.

![BlockImpact lists the systems that contacted the destination and the exception to review.](../../images/impact-en.png)

[Next → SightImpact](../SightImpact/README.md) · [Back to the portfolio](../../README.md) · [@adrianckc](https://github.com/adrianckc)
