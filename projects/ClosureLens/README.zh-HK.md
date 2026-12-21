# ClosureLens · 結案證據覆核

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/ClosureLens-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/ClosureLens-Public/blob/main/NOTICE)

**ClosureLens 檢查現有證據是否足以結案。**

ClosureLens 協助覆核員逐項對照報告的說法和引用的證據。它會列出首次覆核時已有的資料，以及補交紀錄後有甚麼改變。八個工具的共用儀表板也設於 ClosureLens。

- **所需資料**　擬議結案理由、引用的紀錄、紀錄涵蓋的時段和覆核時間。
- **分析結果**　列出哪些說法有證據支持、哪些與紀錄矛盾、哪些仍欠資料，並顯示相關證據和未通過的檢查。

## 兩份登入紀錄，實際有幾次登入？

財務郵箱個案中，IBM QRadar 和 Elastic 的模擬紀錄都指向香港時間 **18:01 的同一次成功登入**。即使只計一次，也足以推翻「沒有成功登入」的說法。

時間線還帶出另一個問題。第一封郵件在 17:47 已送達，18:01 的登入解釋不了這次外寄。現有紀錄沒有涵蓋全部時段，較早的活動仍有待查證。

**我的決定**　繼續調查。先索取更早的工作階段紀錄，查明誰更改了轉寄規則，再重新覆核結案理由。最終由覆核員判斷應否結案。

[ExposureLedger](../ExposureLedger/README.zh-HK.md) 追查哪些郵件已送達，[ShiftTrace](../ShiftTrace/README.zh-HK.md) 把未通過的檢查交給下一更。如想練習在壓力下作出結案判斷，可使用 [SecondLook](../SecondLook/README.zh-HK.md)。

![ClosureLens 比對兩個覆核時間點的證據，查核「沒有成功登入」的說法。](../../images/review-zh-HK.png)

[下一個項目 → ExposureLedger｜外寄電郵追查](../ExposureLedger/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
