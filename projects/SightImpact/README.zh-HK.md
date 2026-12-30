# SightImpact · 日誌保留試算

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/SightImpact-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/SightImpact-Public/blob/main/NOTICE)

**LAB-008**　·　[下載獨立繁中範例（ZIP）](https://adrianchoy.xyz/assets/SightImpact-zh-HK.zip)，解壓後用瀏覽器開啟 HTML。範例使用另一組模擬資料。

另可從 [HTML 原始碼](https://github.com/adrianckc/SightImpact-Public/blob/main/samples/SightImpact-zh-HK.html) 下載單檔。電腦選 **Download raw file**，手機在檔案工具列選 **⋯ → Download**。

**SightImpact 指出提早刪除日誌可能令哪些警報無法觸發。**

SightImpact 比較不同的日誌收集和保留方案，逐一檢查規則在每個受監察系統上是否仍有足夠資料。例如，一條要翻查整個月登入紀錄的規則，只剩一星期資料便無法完成整項檢查。

- **所需資料**　日誌量和儲存單價、提供日誌的系統、各條規則需要的欄位和歷史紀錄涵蓋的日數，以及擬議收集方案。
- **分析結果**　估算每月節省的費用，列出會失去偵測覆蓋的規則和系統，並標明哪些涉及關鍵系統。

## 保留七日還是三十日？

LAB-008 收集全部登入紀錄，只改變保留日數。每項檢查代表一個**資產 × 偵測技術**組合。只要有一條規則仍可偵測該技術，就算覆蓋。同一資產上多條規則偵測相同技術，只計一次。

以下每月節省金額以保留 90 日為基準。

- **7 日**　覆蓋 6 / 11 組，每月節省 HK$29.88。
- **30 日（建議覆核）**　覆蓋 11 / 11 組，每月節省 HK$21.60。
- **90 日**　覆蓋 11 / 11 組，基準差額 HK$0.00。

**我的建議**　保留 30 日比保留 7 日每月多付 HK$8.28，便能多保留五項檢查，其中兩項涉及關鍵系統。我會先核實機構的日誌保留要求，再提交方案。

金額按這組模擬資料估算。試算不會更改 SIEM 設定。若要追查過去一次漏報的原因，可用 [MissedSignal](../MissedSignal/README.zh-HK.md) 重播當時的規則。

![SightImpact 比較儲存成本，並列出哪些規則仍有足夠日誌可用。](../../images/coverage-zh-HK.png)

[下一個項目 → QueueTwin｜人手與積壓試算](../QueueTwin/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
