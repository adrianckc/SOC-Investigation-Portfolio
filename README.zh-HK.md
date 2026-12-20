# SOC 調查作品集

[English](README.md) · **香港繁體中文** · [@adrianckc](https://github.com/adrianckc)

**個人項目 · 離線模擬測試**

我透過 FastAPI 把八個 Python 工具整合至 React 和 TypeScript 儀表板，以 **IBM QRadar、Microsoft Sentinel、Splunk 和 Elastic** 的模擬匯出資料測試整個調查流程。測試全程離線，沒有連接任何 SIEM。

**我的 SOC 實戰經驗**　我帶領分析程式員排查 SIEM 故障及處理保安事故。我在正式環境管理過的 SIEM 只有 IBM QRadar。Elastic 方面，我只有用戶經驗。Microsoft Sentinel 和 Splunk 在這份作品集中只用於模擬測試。

## 這次登入能解釋第一封郵件為何外寄嗎？

這宗模擬個案中，財務郵箱有兩封郵件寄到外部。傳送紀錄顯示，第一封郵件早在**登入前 14 分鐘**已送達。我會繼續調查，先翻查更早的登入及工作階段紀錄。

以下展示由偵測規則重播到交更的過程。按工具或平台名稱，即可查看附有個人水印的示範圖。

![財務郵箱調查流程。八個工具分工核對證據、追查外寄影響、試算資源需求，最後把五項未完成工作交給下一更。](images/workflow-zh-HK.png)

## 四組模擬匯出資料顯示甚麼？

我用 [**MissedSignal**](images/qradar-zh-HK.png) 重播四條規則的九次排程執行紀錄，把回溯期由 5 分鐘延長至 10 分鐘，並保留模擬資料中原有的警報數目。QRadar 和 Elastic 的樣本記錄同一次登入，Sentinel 的樣本記錄郵箱規則變更，Splunk 的樣本則記錄郵件轉寄。

| 模擬匯出資料 | 重播命中次數（5 → 10 分鐘） | 已記錄警報數目 |
|---|---:|---:|
| [IBM QRadar](images/qradar-zh-HK.png) | 0 → 1 | 0 |
| [Microsoft Sentinel](images/sentinel-zh-HK.png) | 0 → 1 | 0 |
| [Splunk](images/splunk-zh-HK.png) | 2 → 2 | 2 |
| [Elastic](images/elastic-zh-HK.png) | 1 → 2 | 0 |

在這次模擬中，登入紀錄在香港時間 18:04 已可在 Elastic 樣本中搜到，在 QRadar 樣本中則要到 18:08 才搜到。因此，18:05 執行規則時，只有 Elastic 的規則能夠命中。延長回溯期後，QRadar 找回原先漏掉的事件，Elastic 則再命中同一事件。**同一次登入在 Elastic 命中兩次，已記錄警報仍是零。** 要查明原因，我會先核對警報日誌和抑制設定。

![Elastic 兩個回溯時段重疊，同一次登入命中兩次，已記錄警報仍然是零。](images/elastic-zh-HK.png)

## 新證據如何改變調查方向？

[**ClosureLens**](images/review-zh-HK.png) 對照原本覆核時可見的證據和其後收到的紀錄。QRadar 和 Elastic 記錄了同一次登入。即使只計一次，已足以推翻「沒有成功登入」的陳述。

> **17:42** 郵箱規則變更 → **17:47** 第一封郵件送達 → **18:01** 成功登入。以上均為香港時間。

[**ExposureLedger**](images/delivery-zh-HK.png) 追查郵件去向。傳送紀錄證實兩封郵件已送達外部，但只有 M02 有另一份覆核紀錄作獨立佐證，M06 仍需跟進。單靠送達紀錄，無法判斷收件人有否閱讀郵件。

[**BlockImpact**](images/impact-zh-HK.png) 把收件網域與歷史連線紀錄比對，發現兩部關鍵系統曾有 57 次獲准連線，另有一項生效中的例外安排。考慮封鎖前，我會先向財務部核實發票服務是否依賴該網域。

## 哪些因素會影響決定？

- [**SightImpact**](images/coverage-zh-HK.png) 試算身分驗證日誌的保留期。在相同取樣比例下，保留 7 日可覆蓋 11 組規則與資產配對中的 6 組，保留 30 日則可覆蓋全部 11 組。
- [**QueueTwin**](images/staffing-zh-HK.png) 用兩個已記錄警報試算人手。維持一名 L1 分析員，再加一名 L2 分析員，模擬積壓由兩項減至零。
- [**SecondLook**](images/practice-zh-HK.png) 保持證據不變，加入因工作繁忙而提早結案的建議。這次演練前後都選擇「繼續調查」。練習答案與個案證據分開處理。

## 下一更要跟進甚麼？

[**ShiftTrace**](images/handover-zh-HK.png) 記錄 Gold 更組確認接收六項工作。補回傳送證明後，完成了一項郵件跟進。**餘下五項工作，包括四項未通過的結案檢查，以及一項服務負責人核對工作。** Gold 更組仍須查證餘下的證據，並確認對業務的影響。

---

**驗證範圍**　我分別在八個獨立工具開啟這宗合成個案的輸入資料，再用匯出結果重建 Dashboard。重建前後的分析結果一致。演練全程沒有連接正式 SIEM，亦沒有啟用 AI。系統支援中英文報告，可按需要選用本機 AI。

**面試展示**　我可以即場操作完整系統。此作品集只提供介紹和水印圖片，原始碼和可執行版本均不公開。分享作品集時，請保留 [@adrianckc](https://github.com/adrianckc) 署名。
