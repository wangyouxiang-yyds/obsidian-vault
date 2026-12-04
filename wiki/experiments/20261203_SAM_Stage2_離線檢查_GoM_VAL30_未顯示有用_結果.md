---
date: 2026-12-03
type: experiment
stage: unsupervised
status: completed
tags: [sam, stage2, LRH, offline-check, gom-val30, not-shown-useful, no-training]
validity: current
---

# SAM Stage 2 離線檢查（0-45，GoM VAL30）：所有 SAM 組「未顯示有用」，Stage 2 SAM 維持關閉

> 結果卡（7–9）。離線診斷，**不是實驗卡**：不訓練、不讀臺灣資料、不重開 Stage 2。使用者問「如果把 stage2 的 SAM 帶入，有沒有可能改善」，說明後回「先跑跑看吧」（12-03）。事前計畫 GT_expand `analysis/sam_stage2_offline_20261201/PLAN.md`（12-01 看任何 SAM 輸出前寫定；commit b53b7ed）；結果 `RESULT.md`。機制前例 [[20261103_P39_LFMDA_stage2_SAM_LRH_結果]]。

## 7. Evidence / Result

**設定（照 PLAN）**：輸入為老師 P71 S43 已存的 fused margin（sigmoid 當機率；油 ≥.9、背景 ≤.1、其餘 ignore）；256 網格窗，「老師油或真油 ≥16 px」的窗均勻抽（seed 20261201；thin8 每景至多 6、其他每景至多 3；共 95 窗）。組別：P（不用 SAM）；LRH（原版：AMG 32 點、面積≥1024、.95、固定 8-bit RGB）；B-keep；D-fix／D-str（老師油元件當 box＋點 prompt，只加不減）；BD（B-keep∪D-fix）；非 SAM 對照 dil2（油膨脹 2 px）、t5（門檻 .5）。執行 12-03 12:45–12:52（GPU，`SAM_GPU=1`，GPU 開關 commit 2356a8f）；產物 W `_sam_stage2_offline_20261201/gpu/`。12-01 CPU 做完的 8 個 D 窗保留在 `d/`，未併入。

**判讀（只看 thin8 共 8 景，四條件同時成立才值得進下一步）**

| 條件 | P（基準） | D-fix | D-str | BD | 門檻 |
|---|---|---|---|---|---|
| recall | .226 | .235 | .234 | .235 | ≥ .246 ✗ |
| 加進來的像素 precision | — | .014 | .029 | .014 | ≥ .60 ✗ |
| IoU | .127 | .097 | .115 | .097 | > P 且 > max(dil2 .126, t5 .128) ✗ |
| 逐景 IoU 升／降 | — | 0／2 | 0／2 | 0／2 | 升 > 降 ✗ |

- LRH（原版 AMG 區域多數決）：thin8 IoU .072、recall .117，擦掉 3,471 個真油像素；全 30 景 IoU .284（P 為 .376），18 景下降、2 景上升。
- AMG 每窗區域數（面積 ≥1024）：95 窗中 **71 窗只切出 1 個區域**，與 P39 失敗機制相同。
- D 組補進的像素絕大多數是誤判：全 30 景 addP 為 .07（D-fix）、.11（D-str）。
- t5（門檻 .5、不用 SAM）全 30 景 IoU 最高（.382），SAM 就算有一點增益也可由調門檻取代。

## 8. Interpretation

- 結論：原版 SAM ViT-H 在 GoM 上修不好老師的偽標籤；補油組補進來的多是誤判，LRH 會擦掉真油。照事前判準**不值得進下一步**，Stage 2 SAM 維持關閉。
- 與 P39 連結：P39 的 270 窗中 168 窗只有 1 個區域；本檢查 95 窗中 71 窗為單區域，LRH 實際退化成整窗多數決。D 組（prompt 式補油）也沒有救回，因為補進像素 precision 僅 .014–.029。
- 範圍：只否定「原版 ViT-H、此老師、GoM VAL30 抽樣窗、此事前判準」，不證明其他 SAM 變體或域適應方法無效。

### 限制（照 RESULT／PLAN）
- 老師用 P71 S43 單一 seed；選這個 checkpoint 時用的是同一份 VAL。
- 窗的抽樣用到了 GT（為了量到漏判），數字不是整景成績。
- GoM 的結果不能直接套到臺灣。
- 只測了 ViT-H（AMG 組與 D 組皆是）。
- dense 平均 margin 與訓練用單 crop 偽標籤不同；未經三方審查。

## 9. 知識頁影響
- [[LFMDA]]：補 Stage 2 SAM 離線檢查現況並連到 P39 的單區域機制。
- DADS-SAM 頁屬不同模型線（SAM 當分割 encoder），不受影響。

## 相關頁面
[[20261103_P39_LFMDA_stage2_SAM_LRH_結果]]、[[LFMDA]]
