# SOC 調查作品集

[English](README.md) · **香港繁體中文** · [@adrianckc](https://github.com/adrianckc)

**[55 秒求職精華（MP4）](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_LinkedIn_55s.mp4)**　·　[閱讀 LAB-008 郵箱調查](projects/ClosureLens/README.zh-HK.md#lab-008)

**[下載 ClosureLens 離線面試示範（ZIP）](https://adrianchoy.xyz/assets/ClosureLens-Interview.zip)** · 解壓後用電腦瀏覽器開啟 HTML，再選「繁中」。

**公開示範**　影片以 ClosureLens v2.2.0 實際畫面展示合成案例，離線示範 ZIP 不包括私人完整版。

**[ClosureLens v3.5 · 私人完整版](projects/ClosureLens/README.zh-HK.md#human-validation)**

分析員靠自己查閱紀錄、使用證據引擎，或加上本地 AI 輔助，能否同樣找出缺漏的證據？真人驗收流程會比較判斷準確度、調查完整性及每宗個案所需時間。v3.5 已通過 **248 項自動化測試**，暫未有真人驗收結果。

## 三個獨立調查示範

**離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic

四組匯出紀錄均為合成資料，沒有連接實際運作的 SIEM。

### 1 · 為甚麼沒有警報？

[由 LAB-001 開始](docs/CASE_STUDY.zh-HK.md)。先查日誌有沒有送達，再核對解析欄位和偵測條件。修改共用條件後，找出需要重測的規則。[查看三個 SIEM 實驗](#investigation-labs)

### 2 · 證據足夠結案嗎？

[ClosureLens LAB-008](projects/ClosureLens/README.zh-HK.md#lab-008) 中，郵件比首次觀察到的登入早 14 分鐘送達。QRadar 和 Elastic 記錄了同一次登入，不能當作兩次獨立佐證。先查轉寄規則，再決定還要甚麼證據。另可用 [SignalGuard AI](https://github.com/adrianckc/SignalGuard-AI-Public) 練習覆核預設建議，公開示範不執行模型。

### 3 · 哪個程序建立了連線？

在 [SentinelTrace](https://github.com/adrianckc/SentinelTrace) 開啟 ST-007，沿六項證據分辨寫入檔案的父程序，以及讀取檔案並建立 TCP 連線的子程序。[查看操作步驟](#windows-case)

## 工作實績 · IBM QRadar 管理與偵測工程

我在 SOC 擔任系統分析員，負責管理正式環境的 **IBM QRadar**，帶領四位分析程式員排查 SIEM 故障及處理保安事故。我與各部門釐清偵測需求，編寫了 SOC 大部分 QRadar 偵測規則，並透過測試及調校減少誤報。

我與供應商合作，透過兩次 SIEM 架構升級解決事件處理容量不足的問題。我在正式環境只管理過 QRadar，使用 Elastic 的經驗限於用戶操作。Microsoft Sentinel 和 Splunk 只用於作品集的離線模擬。

<details>
<summary>鑑證及 AI 驗證工具 · 技術範圍</summary>

## 個人作品 · 數碼鑑證與 AI 安全驗證

我把八個 Python 工具整合到 ClosureLens 儀表板。以下個人作品可獨立運作，毋須連接儀表板或僱主的系統。

- **數碼鑑證及事故應變（DFIR）** — 哪個程序寫入檔案或建立網絡連線？[SentinelTrace](https://github.com/adrianckc/SentinelTrace) 可追查 Windows 上的相關程序。[Linux DFIR Lab](https://github.com/adrianckc/DFIR-Lab-Rust) 則可離線核對匯出的 Linux 個案紀錄。
- **AI 安全驗證** — AI 產生的解析器能否正確讀取新日誌？[AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab) 會找出讀錯的欄位及錯配的紀錄。[SignalGuard AI](https://github.com/adrianckc/SignalGuard-AI-Public) 讓分析員在收到新紀錄後，檢查證據是否仍然支持預設的 AI 建議。公開示範不會執行模型。

</details>

<details>
<summary>完整示範、字幕及技術驗證</summary>

[3 分 50 秒完整英文配音示範（MP4）](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/download/closurelens-demo-v2.2.0-cinetic/ClosureLens_v2.2.0_Cinetic_Full_Demo.mp4) · [字幕及 SHA-256 校驗碼](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/tag/closurelens-demo-v2.2.0-cinetic) · [歷史 v2.1.0 示範](https://github.com/adrianckc/SOC-Investigation-Portfolio/releases/tag/closurelens-demo-v2.1.0)

**技術文章（英文）：** [When AI Says an Alert Is Safe: Why SOC Closure Still Needs Evidence](docs/WHEN_AI_SAYS_AN_ALERT_IS_SAFE.md) · 以合成案例說明 AI 建議結案時為何仍須核對證據。

**驗收證據：** [固定版本、CI、基準及限制](docs/VALIDATION.md)

</details>

<a id="windows-case"></a>

## 從 Windows 警報追查原始證據

**[SentinelTrace](https://github.com/adrianckc/SentinelTrace) · Rust · Windows x64** · [v1.1.0 免安裝版及校驗碼](https://github.com/adrianckc/SentinelTrace/releases/tag/v1.1.0)

誰寫入檔案？之後是哪個程序連上網絡？我用 Rust 開發 SentinelTrace，把程序、檔案、登錄檔、DNS 和網絡事件放在同一條時間線上。

1. 解壓整個 ZIP，開啟 `sentineltrace-desktop.exe`。預設示範不會啟動擷取。
2. 在「告警中心」選取 **ST-007**，按「查看全部 6 項證據」。
3. 核對父程序寫入檔案、子程序讀取檔案及建立 TCP 連線的先後次序。交更時可引用原始事件，單憑分數不足以判定入侵。

<a id="investigation-labs"></a>

## SIEM 沒有發出警報，應該先查甚麼？

調校規則前，先核對規則依賴的資料。以下三個獨立工具各有合成案例，下載 HTML 報告後即可在本機開啟，毋須安裝工具。

### 日誌有沒有送達？

[SIEM Telemetry Health Auditor](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor) · [下載離線報告](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/releases/download/v0.1.0-rc.1/synthetic-report.html)

14 個必要來源中，10 個可配對到唯一的清單項目，但只有 1 個連同收集器一起通過健康檢查。先核對心跳訊號和最新事件時間，再判斷沒有警報是否正常。

### 解析器有沒有讀對欄位？

[AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab) · [下載離線報告](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/releases/download/v0.1.0-rc.1/synthetic-report.html)

用預留樣本和不應匹配的紀錄，比較 AI 草稿與人手編寫的解析器。兩者在支援的測試案例均通過，未見 AI 在準確度上有優勢。

### 哪些規則需要重測？

[Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph) · [下載離線報告](https://github.com/adrianckc/Detection-Engineering-Graph/releases/download/v0.1.0-rc.1/synthetic-report.html)

比較改動前後的快照，由有變動的共用條件反查依賴它的規則。示例列出 3 條需要重測的規則，實際有否失效仍要靠測試確認。

三個工具均為 **v0.1.0-rc.1** 公開候選版。測試範圍及限制見下方驗證紀錄。

<details>
<summary>離線示範、下載、測試及版本紀錄</summary>

## 快速入門 · 精選項目

- [為何漏報？閱讀 LAB-001](docs/CASE_STUDY.zh-HK.md)

### 離線體驗

- AI 建議有何證據？<br>[SignalGuard AI v1.10-demo](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.10-demo) · [離線 HTML 示範](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.10-demo/demo.html)

- 先修補哪個漏洞？<br>[Signal Desk](https://github.com/adrianckc/SignalDesk-Public/blob/main/README.zh-HK.md) · [離線示範 ZIP](https://github.com/adrianckc/SignalDesk-Public/archive/refs/heads/main.zip)

- 延長回溯有用嗎？<br>[MissedSignal v1.1.0](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [離線面試套件](https://github.com/adrianckc/MissedSignal-Public/releases/download/v1.1.0/MissedSignal-v1.1.0-interview.zip)

### 技術驗證及原始碼

- 儀表板如何運作？<br>[ClosureLens 儀表板 v2.2.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) · [原始碼 ZIP](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip)

- 如何重現結案判斷？<br>[ClosureLens Review Engine v2.2.0](https://github.com/adrianckc/ClosureLens-Review-Engine/releases/tag/v2.2.0) · [本機 MCP + Skill](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.2.0/docs/MCP.md) · [CLI／程式庫](https://github.com/adrianckc/ClosureLens-Review-Engine#quick-start)

- 如何唯讀查詢證據？<br>[SOC MCP Hub v1.0.0](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) · [本機 MCP + Skill](https://github.com/adrianckc/ClosureLens-Public/blob/soc-mcp-v1.0.0/soc_mcp/README.md)

- 如何接收已簽署事件？<br>[SOC Event Gateway v1.0.1](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1) · [本機簽署 Webhook](https://github.com/adrianckc/ClosureLens-Public/blob/soc-events-v1.0.1/soc_events/README.md)

- 如何核對 Linux 紀錄？<br>[DFIR Lab Rust v0.3.1](https://github.com/adrianckc/DFIR-Lab-Rust/releases/tag/v0.3.1) · [MCP + Skill](https://github.com/adrianckc/DFIR-Lab-Rust/releases/tag/mcp-v1.0.0) · [原始碼建置](https://github.com/adrianckc/DFIR-Lab-Rust#build-and-try-the-offline-demo)

<details>
<summary>公開範圍、授權及驗證紀錄</summary>

- SOC 調查作品集<br>八個工具採用 PolyForm Noncommercial；合成紀錄，沒有正式 SIEM 連線
- SignalGuard AI v1.10-demo<br>預設提示；120 種離線功能組合及 [CI](https://github.com/adrianckc/SignalGuard-AI-Public/actions/runs/52511185314)，非模型準確率
- Signal Desk<br>公開示範沒有授予軟件授權；六項歷史統計重算測試；私人版 v1.4.6 記錄的 251 項測試及 23 個來源另計
- ClosureLens 儀表板 v2.2.0<br>PolyForm Noncommercial；146 項本機回歸、[main CI 5/5](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511162951)；人工覆核
- MissedSignal v1.1.0<br>Python 索引、證據搜尋、原始與試行分隔；[main CI 6/6](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209)
- ClosureLens Review Engine v2.2.0<br>Apache-2.0 獨立原始碼；[Windows/Linux、MCP 和供應鏈驗收](https://github.com/adrianckc/ClosureLens-Review-Engine/actions/runs/52415064509)；[實際 Codex 調用](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.2.0/docs/CODEX_SMOKE.md)；與儀表板分開
- SOC MCP Hub v1.0.0<br>4 個獨立分析引擎、8 個唯讀工具；[Windows／Linux 驗收](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52422402856)、17 個完整合成案例比對及實際 GPT-6.3 Astra 調用；非正式環境
- SOC Event Gateway v1.0.1<br>5 個固定分析引擎；34 個合成 HTTP 案例、私有檔案存取補強、[Windows／Linux 精確標籤驗收（各 27 項適用測試）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/53144224558)，簽署、防重播、去重、持久佇列及 Rust 收據；僅限本機示範
- DFIR Lab Rust v0.3.1 · MCP + Skill<br>Apache-2.0 離線原始碼 lab；[Windows/Linux 檢查](https://github.com/adrianckc/DFIR-Lab-Rust/actions/runs/52346728368)；有限範圍的合成 journal、auth、audit 紀錄

</details>

以上驗證只適用所列版本及測試情境，並非正式環境成效或安全保證；原有授權不變。

**歷史效能證據（v1.0.1，2026-12-29）：** [MissedSignal v1.0.1](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.0.1) 採用 Python 索引，沒有加入 Rust。Windows 合成重播實測稀疏情境快 9.90 倍、密集快 3.54 倍，小型接近原速；[Windows/Linux 各 192 項測試、3,131 組完整報告對照，以及瀏覽器和 Docker 驗收](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52411118276)。並非整個應用程式速度保證。

## SIEM 實驗工具驗證及發佈紀錄

以下驗證使用合成案例，涵蓋 Windows、Linux 及 Python 3.12、3.14。三個項目均採用 Apache-2.0 授權。

- [SIEM Telemetry Health Auditor](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/releases/tag/v0.1.0-rc.1)<br>14 個必要預期來源，10 個唯一映射、1 個健康；並非偵測覆蓋。 [37 測試/平台](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/blob/v0.1.0-rc.1/docs/VALIDATION.md) [4/4](https://github.com/adrianckc/SIEM-Telemetry-Health-Auditor/actions/runs/52483075800)
- [Detection Engineering Graph](https://github.com/adrianckc/Detection-Engineering-Graph/releases/tag/v0.1.0-rc.1)<br>5 節點與 6 關聯變更、3 條保守覆核候選；非因果影響。 [36 測試/平台](https://github.com/adrianckc/Detection-Engineering-Graph/blob/v0.1.0-rc.1/docs/VALIDATION.md) [4/4](https://github.com/adrianckc/Detection-Engineering-Graph/actions/runs/52483213130)
- [AI Log Parser Evaluation Lab](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/releases/tag/v0.1.0-rc.1)<br>本地 Qwen3.8 兩輪 104/104 欄位、0/64 負例誤匹配；人工 baseline 同樣準確，48 個獨特支援 holdout，非正式環境準確率。 [33 測試/平台](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/blob/v0.1.0-rc.1/docs/VALIDATION.md) [4/4](https://github.com/adrianckc/AI-Log-Parser-Evaluation-Lab/actions/runs/52483439822)

每個 Release 均提供 source ZIP、離線合成報告及 SHA-256 校驗碼；這三個獨立 lab 不屬於 ClosureLens dashboard 原有八個工具。

</details>

<details>
<summary>SignalGuard AI 與 Signal Desk · 覆核步驟</summary>

## [SignalGuard AI v1.10](https://github.com/adrianckc/SignalGuard-AI-Public/blob/main/README.zh-HK.md) · 用證據覆核 AI 建議

**閘道顯示已攔截，足以結案嗎？** 09:05，分析員看到一條攔截紀錄和同一決策的轉送副本。到 09:12，遲來的代理紀錄卻顯示放行。我設計 SignalGuard AI，讓分析員逐項核對建議和證據，交代還需查證甚麼。

**[下載中英文離線示範](https://github.com/adrianckc/SignalGuard-AI-Public/releases/download/v1.10-demo/demo.html)**，在本機開啟 HTML 檔。試做網站閘道和帳戶兩宗案例，引用紀錄並匯出雙語交接摘要。可以自行分析、查看證據提示，或核對預設 AI 建議。

公開版以合成資料模擬 IBM QRadar、Microsoft Sentinel、Splunk 和 Elastic，不會執行模型或自動處置。支援選用本機 AI 的完整版維持私人。[示範使用條款](https://github.com/adrianckc/SignalGuard-AI-Public/blob/v1.10-demo/NOTICE.md) · [版本及校驗碼](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.10-demo)

[![SignalGuard AI v1.10 顯示遲來的紀錄如何改變判斷。Adrian Choy 製作的離線模擬。](https://raw.githubusercontent.com/adrianckc/SignalGuard-AI-Public/v1.10-demo/preview-zh-HK.png)](https://github.com/adrianckc/SignalGuard-AI-Public/blob/main/README.zh-HK.md)

## [Signal Desk](https://github.com/adrianckc/SignalDesk-Public/blob/main/README.zh-HK.md) · 漏洞與修補覆核

**應該先跟進哪項修補？** 我開發了 Signal Desk，比對公開保安公告與獲授權的軟件清單，指出欠缺哪些版本資料，並協助分析員草擬給管理層的中英文回覆。

**私人版 v1.4.6 · 2026 年 12 月 27 日本機驗證。** 我在 NVD 匯入流程加入漏項及重複紀錄檢查。以不同分頁大小讀取同一個 90 日時段，兩次均取得相同的 **112,342 個 CVE 編號**。同步 **23 個來源** 後，整體索引收錄 **137,401 個不重複 CVE**。私人版通過 **251 項自動測試**。實際受影響範圍仍需核對資產資料。

**公開版只提供獨立示範。** [下載中英文離線示範](https://github.com/adrianckc/SignalDesk-Public/archive/refs/heads/main.zip)，解壓後開啟 `demo.html`，比較已知版本、缺少版本及聲稱已修補三個虛構情境，了解分析員還需要甚麼證據。

**同一批 392 份 HKCERT 及 GovCERT.HK 公告，可比較版本範圍的公告由 59 份增至 283 份。** 由 v1.3.1 到 v1.3.2，覆蓋率由 **15.1% 提升至 72.2%**。每份公告只需一項產品具備可比較的範圍便計入一次。[查看計算方法](https://github.com/adrianckc/SignalDesk-Public/blob/main/docs/method.md)。完整版保持私人，[公開示範另有使用條款](https://github.com/adrianckc/SignalDesk-Public/blob/main/NOTICE.md)。

</details>

<details>
<summary>ClosureLens 與 MissedSignal · 示範及版本驗證</summary>

## ClosureLens v2.2.0 Stable · 正式版

**現有證據足夠結案嗎？** 補交紀錄後，ClosureLens 會指出哪些結論仍然成立、還欠哪些證據，以及下一步要核對甚麼。是否結案由覆核員決定。

[**下載正式版原始碼 ZIP**](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/ClosureLens-2.2.0-source.zip) · [SHA-256 校驗碼](https://github.com/adrianckc/ClosureLens-Public/releases/download/v2.2.0/SHA256SUMS.txt) · [中英文版本說明](https://github.com/adrianckc/ClosureLens-Public/releases/tag/v2.2.0) · [Windows 及 Linux 安裝指南](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/README.zh-HK.md)

**發佈驗證 · 2026 年 12 月 29 日：** 正式版本 Windows 本機通過 146 項回歸測試、完整瀏覽器／PDF 流程和七個離線引擎檢查。[main CI（5/5）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511162951)、[版本標籤 CI（5/5）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812340)，以及可選 [MCP（4/4）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812268) 和 [Event Gateway（3/3）](https://github.com/adrianckc/ClosureLens-Public/actions/runs/52511812227) 均通過；LAB-008 覆核結論不變。[詳細驗證](docs/VALIDATION.md)。

[![ClosureLens v2.2.0 實際覆核畫面：四項檢查未通過，結案決定仍待覆核（英文介面）](https://raw.githubusercontent.com/adrianckc/ClosureLens-Public/v2.2.0/docs/review-overview.png)](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/docs/review-overview.png)

**歷史 v2.1.0 發佈驗證 · 2026 年 12 月 25 日**　Windows 和 Linux 均通過同一套 [146 項 ClosureLens 測試](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705598828)。[CodeQL](https://github.com/adrianckc/ClosureLens-Public/actions/runs/51705191290) 和 Gitleaks 均無發現。pip-audit 和 npm audit 在受檢套件中未發現已知漏洞。

### 互動調查關聯圖

圖解採用 **v2.0** 畫面。上方列出儀表板版本，兩者可獨立更新。

**四份紀錄，三個事件。** 在這宗財務郵箱個案中，Sentinel 記錄了轉寄規則，Splunk 記錄了郵件送達。QRadar 和 Elastic 則記錄了 **同一次登入**。在互動調查關聯圖（Interactive Investigation Graph）選取「成功登入」，就能核對兩份紀錄，避免重複計算。

<a href="images/graph-evidence-zh-HK.png">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/adrianckc/SOC-Investigation-Portfolio/main/images/graph-evidence-zh-HK-mobile.png">
    <img src="images/graph-evidence-zh-HK.png" alt="ClosureLens 證據圖（v2.0 預覽）。QRadar 和 Elastic 兩條線都指向香港時間 18:01 的同一次登入，比 17:47 的郵件送達時間遲 14 分鐘。">
  </picture>
</a>

在本機儀表板由「證據」切換到「工具」，便可開啟八個工具。例如先用 ExposureLedger 核實郵件已送達，再到 BlockImpact 查看封鎖收件網域可能影響哪些服務。

[跟進這宗個案](projects/ClosureLens/README.zh-HK.md) · [查看八個工具的關聯圖](images/graph-tools-zh-HK.png) · [在本機試用 90 秒示範](https://github.com/adrianckc/ClosureLens-Public/blob/v2.2.0/INVESTIGATION_GRAPH.md)

## MissedSignal：漏報重播工作區

**MissedSignal v1.1.0 正式版（29/12/2026）：** 選定執行、原始與試行結果分開顯示，支援證據搜尋；模擬命中並非原有警報。正式版 [main CI（6/6）](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209)、[版本標籤 CI（6/6）](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511827943)。[下載新版離線面試套件](https://github.com/adrianckc/MissedSignal-Public/releases/download/v1.1.0/MissedSignal-v1.1.0-interview.zip) · [正式版](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [中文三頁面試講稿](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/samples/portfolio/MissedSignal-v1.1.0-interview-zh-HK.pdf)。

**10:01 登入 → 10:05 尚未可查 → 10:08 可查。** 10:10 再查前五分鐘，已錯過這次登入。

![LAB-008 · 漏報重播（UTC）](images/lab008-replay-zh-HK.png)

LAB-008 · 漏報重播（UTC） · [完整桌面時間線](images/qradar-zh-HK.png)

[完整介面對照圖（桌面、平板及手機）](images/missedsignal-ui-review-20261229.png)

改善前後實際瀏覽器截圖，攝於 v1.1.0 正式版本標籤更新前；合成資料，非真實 SIEM。[公開驗收記錄](https://github.com/adrianckc/MissedSignal-Public/blob/v1.1.0/docs/UI_REVIEW_CANDIDATE.md)。

</details>

## 八個工具各自做甚麼？

按工具名稱查看個案和截圖，或按 GitHub 閱讀原始碼、測試及 Docker 部署說明。[ClosureLens 公開版](https://github.com/adrianckc/ClosureLens-Public/blob/main/README.zh-HK.md) 提供統一儀表板及面試導覽 `/workflow/interview`。本機 AI 預設關閉。

- [**MissedSignal**](projects/MissedSignal/README.zh-HK.md) · 漏報排查<br>協助分析員查明 SIEM 為何沒有發出警報。 [GitHub](https://github.com/adrianckc/MissedSignal-Public/blob/main/README.zh-HK.md) · [v1.1.0](https://github.com/adrianckc/MissedSignal-Public/releases/tag/v1.1.0) · [CI 驗收](https://github.com/adrianckc/MissedSignal-Public/actions/runs/52511174209) · [MCP + Skill](https://github.com/adrianckc/MissedSignal-Public/releases/tag/mcp-v1.0.0) · [安全維護](https://github.com/adrianckc/MissedSignal-Public/blob/v1.0.2/docs/DEPENDENCY_SECURITY.md) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)
- [**ClosureLens v2.2.0**](projects/ClosureLens/README.zh-HK.md) · 結案證據覆核<br>把每項調查結論連到相關證據，讓覆核員判斷能否結案。 [GitHub](https://github.com/adrianckc/ClosureLens-Public/blob/main/README.zh-HK.md) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)
- [**ExposureLedger**](projects/ExposureLedger/README.zh-HK.md) · 外寄電郵追查<br>追查哪些電郵已送達外部地址。 [GitHub](https://github.com/adrianckc/ExposureLedger-Public/blob/main/README.zh-HK.md) · [v1.0.2](https://github.com/adrianckc/ExposureLedger-Public/releases/tag/v1.0.2) · [CI 驗收](https://github.com/adrianckc/ExposureLedger-Public/actions/runs/53286071073) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)
- [**BlockImpact**](projects/BlockImpact/README.zh-HK.md) · 封鎖影響評估<br>列出封鎖網域或 IP 地址後可能受影響的系統。 [GitHub](https://github.com/adrianckc/BlockImpact-Public/blob/main/README.zh-HK.md) · [v1.0.0](https://github.com/adrianckc/BlockImpact-Public/releases/tag/v1.0.0) · [CI 驗收](https://github.com/adrianckc/BlockImpact-Public/actions/runs/53287384254) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0)
- [**SightImpact**](projects/SightImpact/README.zh-HK.md) · 日誌保留試算<br>指出提早刪除日誌可能令哪些警報無法觸發。 [GitHub](https://github.com/adrianckc/SightImpact-Public/blob/main/README.zh-HK.md) · [v1.1.1](https://github.com/adrianckc/SightImpact-Public/releases/tag/v1.1.1) · [CI 驗收](https://github.com/adrianckc/SightImpact-Public/actions/runs/53287105861) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0)
- [**QueueTwin**](projects/QueueTwin/README.zh-HK.md) · 人手與積壓試算<br>估算不同人手安排下，會有多少警報仍待處理。 [GitHub](https://github.com/adrianckc/QueueTwin-Public/blob/main/README.zh-HK.md) · [v1.1.1](https://github.com/adrianckc/QueueTwin-Public/releases/tag/v1.1.1) · [CI 驗收](https://github.com/adrianckc/QueueTwin-Public/actions/runs/53286326026) · [MCP](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-mcp-v1.0.0)
- [**SecondLook**](projects/SecondLook/README.zh-HK.md) · 結案判斷演練<br>測試催促結案會否改變分析員的判斷。 [GitHub](https://github.com/adrianckc/SecondLook-Public/blob/main/README.zh-HK.md) · [v1.0.1](https://github.com/adrianckc/SecondLook-Public/releases/tag/v1.0.1) · [Skill](https://github.com/adrianckc/SecondLook-Public/blob/v1.0.1/.agents/skills/secondlook-decision-rehearsal/SKILL.md) · [CI](https://github.com/adrianckc/SecondLook-Public/actions/runs/53286587393)
- [**ShiftTrace**](projects/ShiftTrace/README.zh-HK.md) · 交更工作追蹤<br>列出每項未完成工作的負責人和限期，方便下一更跟進。 [GitHub](https://github.com/adrianckc/ShiftTrace-Public/blob/main/README.zh-HK.md) · [v1.0.1](https://github.com/adrianckc/ShiftTrace-Public/releases/tag/v1.0.1) · [Skill](https://github.com/adrianckc/ShiftTrace-Public/blob/v1.0.1/.agents/skills/shifttrace-handover/SKILL.md) · [CI](https://github.com/adrianckc/ShiftTrace-Public/actions/runs/53286841294) · [Webhook](https://github.com/adrianckc/ClosureLens-Public/releases/tag/soc-events-v1.0.1)

八個工具也可以獨立使用。

## 同一宗個案，八個工具如何分工？

財務部的郵箱開始自動把電郵轉寄到公司以外。分析員找到一次成功登入的紀錄。**這次登入能解釋第一封郵件為何外寄嗎？**

| 香港時間 | 模擬個案的證據 |
| --- | --- |
| 17:42 | 有人更改了郵箱的轉寄規則。 |
| 17:47 | 第一封轉寄郵件已送達外部地址。 |
| 18:01 | 帳戶成功登入。 |

**我會繼續調查。** 第一封郵件在這次登入前 **14 分鐘** 已經送達。我會翻查更早的登入及工作階段紀錄，追查當時由誰更改轉寄規則。

- **還原事發經過。** MissedSignal 解釋規則為何可能漏掉這次登入。ClosureLens 核對兩份日誌，發現兩者記錄同一次登入。即使只計一次，已足以推翻「沒有成功登入」的說法。
- **查明外寄及封鎖影響。** ExposureLedger 核對 12 封郵件，證實其中兩封已送達外部。BlockImpact 發現兩個關鍵系統也曾連接收件網域。建議封鎖前，我會先向財務部核實用途。
- **交代未完成的工作。** 關聯圖顯示交更前的狀態。示範進入交更階段後，下一更在 ShiftTrace 接收了六項工作。其中一項已有完成證明，餘下五項仍須跟進。
- **用個案改善日常運作。** SightImpact 試算日誌要保留多久，QueueTwin 試算需要多少人手，SecondLook 讓分析員練習判斷應否結案。這三項試算和練習的結果分開處理，不會當作個案證據。

![財務郵箱調查流程圖，顯示八個工具的分工和五項尚待跟進的工作。](images/workflow-zh-HK.png)

## 我如何整合和驗證工具？

我透過 FastAPI 把八個 Python 工具接到以 React 和 TypeScript 建構的介面。我分別在八個工具開啟同一宗個案，再用各自的匯出結果重建儀表板。這宗個案重建前後的分析結果一致。系統支援中英文報告，可選用本機 AI，這次示範全程關閉 AI。

**四組模擬匯出資料**　[IBM QRadar](images/qradar-zh-HK.png) · [Microsoft Sentinel](images/sentinel-zh-HK.png) · [Splunk](images/splunk-zh-HK.png) · [Elastic](images/elastic-zh-HK.png) · [查看 MissedSignal 的規則重播比較](projects/MissedSignal/README.zh-HK.md)

**我的 SOC 實戰經驗**　我在正式環境管理過的 SIEM 只有 IBM QRadar。我帶領分析程式員排查 SIEM 故障及處理資訊保安事故。Elastic 方面，我只有用戶經驗。Microsoft Sentinel 和 Splunk 在這份作品集中只用於模擬測試。

---

## 原始碼及授權

上述八個 SOC 工具的公開版本各自提供核心原始碼、測試、Docker 部署及中英文技術文件。原有儲存庫及提交歷史維持私人。這個作品集保留個案解說和有個人水印的示範圖。

八個公開版本中的原創程式碼採用 [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)。在條款許可的範圍內，可作非商業使用、修改及分享。分享時請附上條款或網址，並保留 `NOTICE` 中的指定署名。第三方內容沿用各自的授權。商業用途請先與 [Adrian Choy（@adrianckc）](https://github.com/adrianckc) 另議。
