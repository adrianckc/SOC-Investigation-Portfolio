# QueueTwin · 人手與積壓試算

[← 八個項目總覽](../../README.zh-HK.md) · [English](README.md) · **離線模擬，採用合成資料**

[查看原始碼、測試及 Docker 部署說明](https://github.com/adrianckc/QueueTwin-Public/blob/main/README.zh-HK.md) · [署名及授權](https://github.com/adrianckc/QueueTwin-Public/blob/main/NOTICE)

**QueueTwin 估算不同人手安排下，會有多少警報仍待處理。**

QueueTwin 模擬警報由第一線（L1）初步分析，到轉交第二線（L2）深入覆核的過程。更組主管可分別調整兩線人手，找出工作在哪個環節積壓。

- **所需資料**　警報到達時間、哪些警報需要升級處理、每次覆核需時、當值人數和處理時限。
- **分析結果**　列出模擬結束時已完成、仍然積壓和逾期的警報數目。

## 只改動第二線人手

Splunk 模擬資料有**兩個已記錄警報**。這次試算假設兩個都要轉交第二線。第一線維持一人，處理時限同為 20 分鐘。

| 人手安排 | 已完成 | 餘下積壓 |
| --- | ---: | ---: |
| 一名 L1，沒有 L2 | 0 | 2 |
| 一名 L1，一名 L2 | 2 | 0 |

加入一名 L2 後，兩個警報都在限時內完成。這次積壓出現在第二線覆核環節。提出人手建議前，我會再試算較繁忙的更次和不同處理時間。

[MissedSignal](../MissedSignal/README.zh-HK.md) 提供原有警報數目。如果把重播時每次命中都計作新警報，便會高估工作量。至於工作繁忙會否影響分析員的判斷，可用 [SecondLook](../SecondLook/README.zh-HK.md) 演練。

![QueueTwin 以兩個已記錄警報試算第二線人手對積壓的影響。](../../images/staffing-zh-HK.png)

[下一個項目 → SecondLook｜結案判斷演練](../SecondLook/README.zh-HK.md) · [返回八個項目總覽](../../README.zh-HK.md) · [@adrianckc](https://github.com/adrianckc)
