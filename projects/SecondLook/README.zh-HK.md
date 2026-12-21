# SecondLook · 結案判斷演練

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/SecondLook-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/SecondLook-Public/blob/main/NOTICE)

**SecondLook 測試催促結案會否改變分析員的判斷。**

SecondLook 是一項給 SOC 分析員的判斷練習。分析員先根據證據作出決定，然後收到模擬提示，再用完全相同的證據判斷一次。

- **所需資料**　個案觀察紀錄、模擬提示，以及分析員兩次的選擇、引用的證據和信心程度。
- **練習結果**　並列兩次決定，方便導師與分析員討論。練習不會批准結案，也不會產生調查工作。

## 試試自己會怎樣決定

香港時間 17:42，郵箱轉寄規則被更改。17:47，郵件已送達外部地址。18:01，帳戶成功登入。

1. 你會結案還是繼續調查？哪個時間最影響你的判斷？
2. 等待處理的警報愈來愈多，同事建議現在結案。你會改變答案嗎？

示範中的分析員兩次都選擇**繼續調查**。第一封郵件仍然早於登入 14 分鐘送達。催促結案的提示沒有提供新證據。

單次練習不足以判斷分析員的決策有沒有偏差。要正式覆核結案理據，可用 [ClosureLens](../ClosureLens/README.zh-HK.md) 核對證據。要評估人手是否足夠，可用 [QueueTwin](../QueueTwin/README.zh-HK.md) 試算。

![SecondLook 對照催促結案前後的決定，兩次提供的證據相同。](../../images/practice-zh-HK.png)

[下一個項目 → ShiftTrace｜交更工作追蹤](../ShiftTrace/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
