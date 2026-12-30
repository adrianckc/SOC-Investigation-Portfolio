# BlockImpact · 封鎖影響評估

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/BlockImpact-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/BlockImpact-Public/blob/main/NOTICE)

**LAB-008**　·　[下載獨立繁中範例（ZIP）](https://adrianchoy.xyz/assets/BlockImpact-zh-HK.zip)，解壓後用瀏覽器開啟 HTML。範例使用另一組模擬資料。

另可從 [HTML 原始碼](https://github.com/adrianckc/BlockImpact-Public/blob/main/samples/BlockImpact-zh-HK.html) 下載單檔。電腦選 **Download raw file**，手機在檔案工具列選 **⋯ → Download**。

**BlockImpact 列出封鎖網域或 IP 地址後可能受影響的系統。**

BlockImpact 讓分析員在提出封鎖網域或 IP 的申請前，先查明哪些系統曾連接該目的地，以及有沒有適用的核准例外。工具本身不會執行封鎖。

- **所需資料**　擬封鎖的網域或 IP、歷史連線紀錄、系統重要程度、服務負責人，以及例外安排和到期日。
- **分析結果**　列出可能受影響的系統、過往連線次數、應聯絡的負責人和需要覆核的例外安排。

## 兩個關鍵系統也用過這個網域

[ExposureLedger](../ExposureLedger/README.zh-HK.md) 找出轉寄郵件的收件網域。歷史紀錄顯示，**兩個關鍵系統曾有 57 次獲准連線**到同一網域，另有**一項仍然生效的例外安排**。

這些紀錄說明過去曾經使用該網域。單憑連線次數，無法判斷今天封鎖它會否中斷發票服務，也無法證明這個網域安全。

**我的決定**　先向財務部確認發票服務是否依賴該網域，再核實例外安排的適用範圍和到期日。用 [ShiftTrace](../ShiftTrace/README.zh-HK.md) 記下由誰向服務負責人查證，取得回覆後才提出建議。

![BlockImpact 列出曾連接該網域的系統及需要覆核的例外安排。](../../images/impact-zh-HK.png)

[下一個項目 → SightImpact｜日誌保留試算](../SightImpact/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
