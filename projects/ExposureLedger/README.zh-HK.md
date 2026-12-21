# ExposureLedger · 外寄電郵追查

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/ExposureLedger-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/ExposureLedger-Public/blob/main/NOTICE)

**ExposureLedger 追查哪些電郵已送達外部地址。**

ExposureLedger 按每封郵件的時間，找出當時生效的轉寄規則，再查閱郵件傳送紀錄，核實是否送達外部地址。

- **所需資料**　郵箱規則的變更紀錄、郵件時間、傳送紀錄，以及同一郵箱和時段的獨立覆核紀錄。
- **分析結果**　逐封列出送達狀態、支持判斷的證據，以及哪些郵件仍有待獨立核實。

## 核對 12 封郵件，證實兩封已送達外部

| 郵件 | 紀錄顯示甚麼？ | 如何跟進？ |
| --- | --- | --- |
| **M02** | 傳送紀錄的識別碼、時間和轉寄動作均與另一份覆核紀錄吻合。 | 保留兩份紀錄作為佐證。 |
| **M06** | 傳送紀錄證實已送達，但另一份覆核紀錄未涵蓋這封郵件。 | 索取獨立證據核實這次送達。 |

其餘十封中，兩封被攔截、一封屬於內部郵件、三封在覆核時段以外，另外四封未能確認是否送達。即使 M02 和 M06 已確認送達，現有紀錄亦無法證明收件人曾經閱讀。

**下一步**　把收件網域交給 [BlockImpact](../BlockImpact/README.zh-HK.md)，檢查哪些業務服務依賴它。再用 [ShiftTrace](../ShiftTrace/README.zh-HK.md) 把 M06 的查證工作交給下一更。

![ExposureLedger 列出兩封已送達外部的郵件。畫面選中的 M06 有傳送紀錄，仍欠獨立佐證。](../../images/delivery-zh-HK.png)

[下一個項目 → BlockImpact｜封鎖影響評估](../BlockImpact/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
