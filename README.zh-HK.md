# SOC 調查作品集

[English](README.md) · **香港繁體中文** · [@adrianckc](https://github.com/adrianckc)

我開發了八個 Python 工具，讓資訊保安監控中心（SOC）的分析員在同一個儀表板調查警報，並把未完成的工作交給下一更。

**離線模擬**　IBM QRadar · Microsoft Sentinel · Splunk · Elastic

四個平台的測試都只用模擬資料，沒有連接實際運作的 SIEM。

## 八個工具各自做甚麼？

按工具名稱即可查看中文示範和個案截圖。

| 工具 | 解決甚麼問題？ |
| --- | --- |
| [**MissedSignal**](projects/MissedSignal/README.zh-HK.md)<br>漏報排查 | 協助分析員查明 SIEM 為何沒有發出警報。 |
| [**ClosureLens**](projects/ClosureLens/README.zh-HK.md)<br>結案證據覆核 | 檢查現有證據是否足以結案。 |
| [**ExposureLedger**](projects/ExposureLedger/README.zh-HK.md)<br>外寄電郵追查 | 追查哪些電郵已送達外部地址。 |
| [**BlockImpact**](projects/BlockImpact/README.zh-HK.md)<br>封鎖影響評估 | 列出封鎖網域或 IP 地址後可能受影響的系統。 |
| [**SightImpact**](projects/SightImpact/README.zh-HK.md)<br>日誌保留試算 | 指出提早刪除日誌可能令哪些警報無法觸發。 |
| [**QueueTwin**](projects/QueueTwin/README.zh-HK.md)<br>人手與積壓試算 | 估算不同人手安排下，會有多少警報仍待處理。 |
| [**SecondLook**](projects/SecondLook/README.zh-HK.md)<br>結案判斷演練 | 測試催促結案會否改變分析員的判斷。 |
| [**ShiftTrace**](projects/ShiftTrace/README.zh-HK.md)<br>交更工作追蹤 | 列出每項未完成工作的負責人和限期，方便下一更跟進。 |

八個工具也可以獨立使用。示範圖中的共用儀表板設於 **ClosureLens**。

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
- **交代未完成的工作。** ShiftTrace 記錄下一更接收了六項工作。其中一項已有完成證明，餘下五項仍須跟進。
- **用個案改善日常運作。** SightImpact 試算日誌要保留多久，QueueTwin 試算需要多少人手，SecondLook 讓分析員練習判斷應否結案。這三項試算和練習的結果分開處理，不會當作個案證據。

![財務郵箱調查流程圖，顯示八個工具的分工和五項尚待跟進的工作。](images/workflow-zh-HK.png)

## 我如何整合和驗證工具？

我透過 FastAPI 把八個 Python 工具接到以 React 和 TypeScript 建構的介面。我分別在八個工具開啟同一宗個案，再用各自的匯出結果重建儀表板。這宗個案重建前後的分析結果一致。系統支援中英文報告，可選用本機 AI，這次示範全程關閉 AI。

**四組模擬匯出資料**　[IBM QRadar](images/qradar-zh-HK.png) · [Microsoft Sentinel](images/sentinel-zh-HK.png) · [Splunk](images/splunk-zh-HK.png) · [Elastic](images/elastic-zh-HK.png) · [查看 MissedSignal 的規則重播比較](projects/MissedSignal/README.zh-HK.md)

**我的 SOC 實戰經驗**　我在正式環境管理過的 SIEM 只有 IBM QRadar。我帶領分析程式員排查 SIEM 故障及處理資訊保安事故。Elastic 方面，我只有用戶經驗。Microsoft Sentinel 和 Splunk 在這份作品集中只用於模擬測試。

---

面試時，我可以即場操作完整系統。這個公開作品集只提供介紹和水印示範圖。原始碼和可執行版本均不公開。分享時請保留 [@adrianckc](https://github.com/adrianckc) 署名。
