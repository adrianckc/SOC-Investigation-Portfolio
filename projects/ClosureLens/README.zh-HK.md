# ClosureLens v2.0

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md)

[原始碼、測試及 Docker 部署](https://github.com/adrianckc/ClosureLens-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/ClosureLens-Public/blob/main/NOTICE)

**ClosureLens 檢查現有證據是否足以結案。**

儀表板整合八個 SOC 工具。覆核員可以從調查結論追溯證據來源，比較首次覆核時已有的資料，以及補交紀錄後有甚麼改變。

**四平台離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic<br>
LAB-008 只採用合成匯出紀錄，毋須連接正式 SIEM 或啟用 AI 模型。

## 互動調查關聯圖 · Interactive Investigation Graph

**這次登入能解釋郵件為何外寄嗎？** 財務郵箱個案的結案草稿寫道「沒有成功登入」。覆核員可以直接在圖上核對這個說法。

<a href="../../images/graph-evidence-zh-HK.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SOC-Investigation-Portfolio/main/images/graph-evidence-zh-HK-mobile.png">
    <img src="../../images/graph-evidence-zh-HK.png" alt="LAB-008 的證據圖。QRadar E2 和 Elastic E3 都指向同一次成功登入 AR-11，畫面使用香港時間。">
  </picture>
</a>

1. 在「證據」選取「成功登入」。QRadar 的 E2 和 Elastic 的 E3 都指向香港時間 **18:01** 的事件 `AR-11`。只計一次也足以推翻結案草稿的說法。按 [MissedSignal](../MissedSignal/README.zh-HK.md) 可查看規則重播。
2. 比較「送達」和「登入」。Sentinel 在 17:42 記錄了轉寄規則，Splunk 在 17:47 記錄了郵件送達。郵件比這次登入早 **14 分鐘** 送達。單憑時間先後，無法判斷誰更改了規則。
3. 選取「目的地」。[ExposureLedger](../ExposureLedger/README.zh-HK.md) 確認兩封外寄郵件已送達，當中只有一封有相符的獨立紀錄。另一封 `M06` 仍需佐證。

**我的決定**　暫緩結案。我會索取更早的工作階段紀錄，查明誰更改了轉寄規則，並請電郵團隊核實 `M06`。

## 八個工具如何配合？

切換到「工具」並選取 **ExposureLedger**，沿收件網域的連線前往 [BlockImpact](../BlockImpact/README.zh-HK.md)。兩個關鍵系統曾經連接該網域，建議封鎖前，我會先向系統負責人核實用途。

<a href="../../images/graph-tools-zh-HK.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SOC-Investigation-Portfolio/main/images/graph-tools-zh-HK-mobile.png">
    <img src="../../images/graph-tools-zh-HK.png" alt="交更前的八個工具。ExposureLedger 透過送達紀錄連到 ClosureLens，亦透過收件網域連到 BlockImpact。">
  </picture>
</a>

圖中顯示**交更前**的狀態。下一更接手時，[ShiftTrace](../ShiftTrace/README.zh-HK.md) 會記錄跟進工作。[SightImpact](../SightImpact/README.zh-HK.md) 試算日誌保留期，[QueueTwin](../QueueTwin/README.zh-HK.md) 試算人手安排，[SecondLook](../SecondLook/README.zh-HK.md) 讓分析員練習結案判斷。這些試算及演練結果不會當作個案證據。

## 在本機試用

以上圖片供預覽。按[中文說明啟動 ClosureLens](https://github.com/adrianckc/ClosureLens-Public/blob/main/README.zh-HK.md)，在本機開啟 `/workflow?case=05-soc&tab=graph&lang=zh-HK&zone=HKT`，選擇「證據」或「工具」。在本機面試示範按「關聯圖」，亦可另開原始的 LAB-008 合成個案。本機 AI 預設關閉。

[90 秒示範指南](https://github.com/adrianckc/ClosureLens-Public/blob/main/INVESTIGATION_GRAPH.md) · [繁中遮蔽報告](https://github.com/adrianckc/ClosureLens-Public/blob/main/samples/workflow/eight-zh-HK.pdf) · [English report](https://github.com/adrianckc/ClosureLens-Public/blob/main/samples/workflow/eight-en.pdf)

### 比較兩次覆核的結果

![ClosureLens 比對兩個覆核時間點的證據，查核「沒有成功登入」的說法。](../../images/review-zh-HK.png)

[下一個項目 → ExposureLedger｜外寄電郵追查](../ExposureLedger/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
