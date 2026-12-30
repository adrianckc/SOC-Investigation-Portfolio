# MissedSignal v1.1.0 · 漏報排查

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/MissedSignal-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/MissedSignal-Public/blob/main/NOTICE)

**10:01 登入 → 10:05 尚未可查 → 10:08 可查。** 10:10 再查前五分鐘，已錯過這次登入。

![LAB-008 · 漏報重播（UTC）](../../images/lab008-replay-zh-HK.png)

LAB-008 · 漏報重播（UTC） · [完整桌面時間線](../../images/qradar-zh-HK.png)

[完整介面對照圖（桌面、平板及手機）](../../images/missedsignal-ui-review-20261229.png)

改善前後實際瀏覽器截圖，攝於 v1.1.0 正式版本標籤更新前；合成資料，非真實 SIEM。[公開驗收記錄](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/docs/UI_REVIEW_CANDIDATE.md)。

**MissedSignal 協助分析員查明 SIEM 為何沒有發出警報。**

MissedSignal 重現偵測規則每次執行時能搜到的紀錄。分析員可以改變每次搜尋涵蓋的時間，再比較重播結果和原有警報。

- **所需資料**　事件發生、日誌到達和可供搜尋的時間，規則執行時間、每次往前搜尋多久，以及原有警報紀錄。
- **分析結果**　一條時間線，顯示哪次搜尋找到事件、哪次錯過了它，以及有沒有重複命中同一事件。

**MissedSignal v1.1.0 正式版（29/12/2026）：** 選定執行、原始與試行結果分開顯示，支援證據搜尋；模擬命中並非原有警報。正式版 [main CI（6/6）](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209)、[版本標籤 CI（6/6）](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511827943)。[下載新版離線面試套件](https://github.com/adrianckc/MissedSignal-Public/releases/download/v1.1.0/MissedSignal-v1.1.0-interview.zip) · [正式版](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [中文三頁面試講稿](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/samples/portfolio/MissedSignal-v1.1.0-interview-zh-HK.pdf)。

## 一次登入，為何兩次都搜不到？

在 IBM QRadar 的模擬資料中，帳戶於香港時間 **18:01** 登入。日誌在 18:03 到達，直到 **18:08** 才可供搜尋。

1. **18:05** 執行規則時，搜尋時段涵蓋這次登入，但日誌還未可供搜尋。
2. **18:10** 再執行時，日誌已可供搜尋，但往前查五分鐘只會查到 18:05，錯過了 18:01 的登入。
3. 把 18:10 這次搜尋改為往前查十分鐘再重播，便能找到這次登入。

## 每條規則都應該查得更久嗎？

我重播了四條規則的九次排程執行紀錄。**重播命中**指規則在重播時找到符合條件的事件，**已記錄警報**指模擬匯出資料原本已有的警報。按平台名稱可查看重播畫面。

重播命中次數按 **5 分鐘 → 10 分鐘** 排列。

- [IBM QRadar](../../images/qradar-zh-HK.png) · 登入<br>重播 **0 → 1** 次，已記錄警報 **0** 次。
- [Microsoft Sentinel](../../images/sentinel-zh-HK.png) · 郵箱規則變更<br>重播 **0 → 1** 次，已記錄警報 **0** 次。
- [Splunk](../../images/splunk-zh-HK.png) · 電郵轉寄<br>重播 **2 → 2** 次，已記錄警報 **2** 次。
- [Elastic](../../images/elastic-zh-HK.png) · 同一次登入<br>重播 **1 → 2** 次，已記錄警報 **0** 次。

[Elastic 時間線](../../images/elastic-zh-HK.png) 顯示，同一次登入在 18:04 已可供搜尋。延長搜尋時段後，18:05 和 18:10 兩次都找到它。**實際只有一次登入，重播命中兩次，匯出資料中相關警報仍是零。**

我會先核對警報日誌和抑制設定，再決定是否更改規則。[ClosureLens](../ClosureLens/README.zh-HK.md) 用登入證據覆核結案報告，[QueueTwin](../QueueTwin/README.zh-HK.md) 則用兩個已記錄警報試算人手。

[下一個項目 → ClosureLens｜結案證據覆核](../ClosureLens/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
