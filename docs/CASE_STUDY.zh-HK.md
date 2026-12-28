# 遲到的登入紀錄：漏報不代表可以結案

[English](CASE_STUDY.md) · [作品集](../README.zh-HK.md)

**合成 lab 案例 LAB-001。** 沒有正式 SOC 連線、僱主紀錄、客戶資料或 AI 模型參與。

## 發生了甚麼？

| 時間（2026 年 12 月 1 日，UTC） | 證據 |
| --- | --- |
| 10:01 | EV-01：成功登入，10:08 才可搜尋。 |
| 10:03 | EV-02：登入失敗，10:04 已可搜尋。 |
| 10:05 | 每五分鐘的規則記錄零宗警報；成功登入當時仍不可搜尋。 |
| 10:10 | 下一個五分鐘時段已排除 10:01 紀錄，再次記錄零宗警報。 |
| 10:15 | 第三次執行同樣記錄零宗警報。 |

規則模擬捕捉 (start, end] 內至少一次成功登入。失敗登入不符合條件。

## 重播結果

| 執行時間 | 原有五分鐘模型 | 十分鐘試算 |
| --- | --- | --- |
| 10:05 | LATE_ARRIVAL（遲到） | LATE_ARRIVAL |
| 10:10 | BELOW_THRESHOLD（未達門檻） | MATCH（符合 EV-01） |
| 10:15 | BELOW_THRESHOLD | BELOW_THRESHOLD |

延長試算時段預測 10:10 有命中，但不會改變原本的警報紀錄、建立工作單、證明真實事故的根因，或批准正式修改規則。

## 獨立結案覆核

另一個 ClosureLens 合成練習以 10:06 為原始覆核截止時間。認證匯出 E0 沒有事件，MFA 匯出 E1 沒有拒絕事件。10:08 收到局部匯出 E2，包含 10:01 成功登入 EV-01；在新截止時間 10:15，C0（零宗成功登入）需要修訂。該登入紀錄沒有直接推翻另一項 MFA 聲稱 C1。獨立引擎記錄一項獲支持、一項變更的聲稱、兩項阻塞原因及待覆核狀態。

**覆核建議：** 不單憑較早匯出的空白紀錄或試算命中結案。應獨立核對來源覆蓋、相關帳戶活動及較早的工作階段，再由獲授權覆核員判斷。

## 自行重現

- [MissedSignal 測試資料](https://github.com/adrianckc/MissedSignal-Public/blob/66c1c3e1adf6fa12ba3c4c114dfd33eacad7ed80/examples/01%20Late%20arrival.json) · [Regression 結果](https://github.com/adrianckc/MissedSignal-Public/blob/main/benchmarks/RESULTS.md)
- [ClosureLens Review Engine v2.1.1 測試資料](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.1.1/examples/01%20Late%20evidence.json) · [CLI 說明](https://github.com/adrianckc/ClosureLens-Review-Engine#quick-start)
- [SignalGuard AI 離線演練](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.9-demo)（預設 AI 建議）

以上是相關但獨立的合成教學案例，並非同一宗正式事故或證明所有紀錄來自同一真實系統。MissedSignal 公開版使用 PolyForm Noncommercial；獨立覆核引擎使用 Apache-2.0。其他版本保持原有條款。
