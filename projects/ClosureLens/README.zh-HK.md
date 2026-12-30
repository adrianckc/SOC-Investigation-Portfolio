# ClosureLens v2.2.0 Stable · 正式版

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md)

[**下載正式版原始碼 ZIP**](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip) · [SHA-256 校驗碼](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/SHA256SUMS.txt) · [中英文版本說明](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) · [原始碼、測試及 Docker 部署](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/NOTICE)

**ClosureLens 檢查現有證據是否足以結案。**

儀表板整合八個 SOC 工具。覆核員可以從調查結論追溯證據來源，比較首次覆核時已有的資料，以及補交紀錄後有甚麼改變。

**四平台離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic<br>
以下兩個示範只採用合成資料，毋須連接正式 SIEM 或啟用 AI 模型。

## 首次覆核後，哪項結論改變了？

在 [Late evidence（遲到的證據）](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/examples/01%20Late%20evidence.json) 個案中，分析員在首次覆核後，才於 10:08 UTC 收到 10:01 UTC 的登入紀錄。從收據 `E2` 追查至事件 `EV-01`，便可確認「沒有成功登入」已不成立。多重驗證（MFA）請求遭拒的次數則維持為零。

按[安裝指南](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.zh-HK.md)設定並啟用虛擬環境後，在解壓目錄執行 `python app.py "examples/01 Late evidence.json"`。預期結果為 **一項陳述仍獲支持、一項改判、兩項結案阻礙**。個案維持待覆核狀態，由人手決定是否結案。

下文用另一宗個案 **LAB-008** 示範八個工具如何配合。

## LAB-008

### 互動調查關聯圖 · Interactive Investigation Graph

圖解採用 **v2.0** 畫面。上方列出儀表板版本，兩者可獨立更新。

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

## 最新正式版驗收

**發佈驗證 · 2026 年 12 月 29 日：** 正式版本 Windows 本機通過 146 項回歸測試、完整瀏覽器／PDF 流程和七個離線引擎檢查。[main CI（5/5）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511162951)、[版本標籤 CI（5/5）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812340)，以及可選 [MCP（4/4）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812268) 和 [Event Gateway（3/3）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812227) 均通過；LAB-008 覆核結論不變。[詳細驗證](../../docs/VALIDATION.md)。

[![ClosureLens v2.2.0 實際覆核畫面：四項檢查未通過，結案決定仍待覆核（英文介面）](https://raw.githubusercontent.com/adrianckc/ClosureLens-Public/v2.2.0/docs/review-overview.png)](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/docs/review-overview.png)

## 歷史 v2.1.0 發佈驗證 · 2026 年 12 月 25 日

- [Windows 及 Linux 自動化測試](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705598828)均通過同一套 146 項 ClosureLens 測試。發佈流程亦驗證了 Docker、中英文 PDF 報告及離線儀表板。
- [CodeQL](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705191290) 掃描 Python、JavaScript/TypeScript 及 GitHub Actions，均無發現。Gitleaks 未發現外洩憑證，pip-audit 和 npm audit 在受檢套件中未發現已知漏洞。
- 發佈時，GitHub Code Scanning、Secret Scanning 和 Dependabot 的未處理警報均為零。結果只涵蓋[正式版提交](https://github.com/adrianckc/ClosureLens-Public/commit/e9c2765113527e4aa65a8103ef7f431a1d02c240)和當時執行的檢查。

## 在本機試用關聯圖

按[中文說明啟動 ClosureLens](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.zh-HK.md)，在本機開啟 `/workflow?case=05-soc&tab=graph&lang=zh-HK&zone=HKT`，選擇「證據」或「工具」。在本機面試示範按「關聯圖」，亦可另開原始的 LAB-008 合成個案。本機 AI 預設關閉。

[90 秒示範指南](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/INVESTIGATION_GRAPH.md) · [繁中遮蔽報告](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/samples/workflow/eight-zh-HK.pdf) · [English report](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/samples/workflow/eight-en.pdf)

### 比較兩次覆核的結果

![ClosureLens 比對兩個覆核時間點的證據，查核「沒有成功登入」的說法。](../../images/review-zh-HK.png)

[下一個項目 → ExposureLedger｜外寄電郵追查](../ExposureLedger/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
