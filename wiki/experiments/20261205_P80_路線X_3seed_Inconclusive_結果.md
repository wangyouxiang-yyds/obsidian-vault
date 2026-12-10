---
date: 2026-12-05
type: experiment
stage: unsupervised
status: completed
tags: [p80, p77, LFMDA, PCD, route-X, 3-seed, taiwan, bounded-exploration, inconclusive]
validity: current
---

# P80 路線 X（PCD 本體修繕）3-seed：判 Inconclusive（檢定力不足的結案），Stage 1 依共識結案

> 結果卡（7–9）。接續 [[20261204_P80_路線X_M2_X止步_大林修復_其他22未達門檻_結果]]（S42 單 seed）；設計共識見 [[20261203_P77_PCD本體修繕路線X_三方共識]]；前階段 [[20261203_P80_路線X_M0_老師G6參照閘未過_TierNoGo_結果]]、[[20261203_P80_路線X_M1_X組通過_止血與機制_結果]]；母實驗 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]。來源 GT_expand `analysis/p80_pcd_routex_20261203/S3_RESULT.md`（commit eb55508）；執行 `run_s3_override.sh`（commit e164e13），12-04 08:14 起跑、12-05 13:23 結束（EXIT=0）；W80 `s3/final.json`、`s3/s{44,45}/result.json`、日誌 `s3_chain.log`。

## 使用前須知（限制）
- **判定 `Inconclusive (underpowered closure; no extra seeds / tuning)`**：沒有否決（Rejected 未觸發：無 veto、無護欄失敗 seed）；Support 條件只差一道。
- 標籤：M0 老師參照覆寫＋G5 覆寫＋M2 升階閘覆寫（`OVERRIDE_M2.md`）下的有界探索；臺灣**不是盲測**；S42 是經 M2 選入（非獨立預登記 seed）。
- 不自動補 seed、不調參；Stage 2 或拆解消融需使用者另行裁決。GPU 已空出。

## 量化結果（照抄來源；臺灣 Oil IoU 為 run 內像素加總；GoM 為 VAL macro-3 best VE）

| seed | 組 | 大林 | 其他22 | 全24 | GoM macro-3（best VE） |
|---|---|---|---|---|---|
| S42 | CTRL | .620 | .354 | .496 | .377（VE9） |
| S42 | X | .713 | .383 | .547 | .370（VE10） |
| S44 | CTRL | .648 | .354 | .507 | .349（VE9） |
| S44 | X | .617 | .394 | .508 | .382（VE9） |
| S45 | CTRL | .677 | .323 | .501 | .369（VE8） |
| S45 | X | .640 | .356 | .497 | .389（VE6） |

**Δ（X − CTRL）**

| 指標 | S42 | S44 | S45 | mean | SE 獨立 | SE 配對 | 新 2 seed（S44+S45） |
|---|---|---|---|---|---|---|---|
| 其他22 | +.029 | +.040 | +.033 | +.034 | .015 | .003 | +.037 |
| 大林 | +.093 | −.031 | −.037 | +.008 | .033 | .042 | −.034 |
| 全24 | +.051 | +.001 | −.004 | +.016 | — | — | — |
| GoM macro-3 | −.006 | +.032 | +.020 | +.015 | — | — | — |

**Support 條件**：其他22 mean ≥ +.03 通過；其他22 mean > 2·SE 獨立（.0302）通過；GoM 條件通過；大林每 seed ≥ −.05 通過（最低 −.037）；無塌縮通過；**大林 mean − 2·SE 獨立 = −.058 < −.05，未過（唯一未過）**。

## 觀察與結論
1. **其他22 三 seed 同號且很一致**（+.029／+.040／+.033）。增益主要來自 recall（+.05～+.12）；pred/gt 升高或持平、precision 有升有降，FP 面積隨之增加（FP 就是 FP，不視為無害）。
2. **大林方向不一致**：S42 +.093，S44／S45 小降（−.031／−.037），但與原版 PCD 的 −.48／−.62 崩壞不同量級；大林只有 2 張，SE 大，下界因此越過 −.05。
3. **GoM 無傷害**：三 seed 平均 +.015。
4. **不能單項歸因**：X 是整包（凍結原型＋W=I＋平方 margin＋q 折減＋延遲暖身＋限幅）；實測平均 q≈.05，臺灣兩項實際權重小，增益來自臺灣域對齊還是 GoM 端原型 margin 正則，此設計無法分辨。
5. **與原版 PCD 的差別**：其他22 增益大小相近（原版 +.030／+.036，VE2），差別主要在大林沒崩。原版 PCD 當時「其他22 增益在 seed 變異內」的判斷仍成立；路線 X 的其他22 增益是三 seed 一致，但 n=3 下判 Inconclusive。
6. 與 M2 卡的關係：M2 卡「其他22 +.0286 不能當證據」針對單 seed 屬當時現況；本卡補上 3-seed 後的一致性，不作廢該說法。

## 知識頁影響
- 改寫 [[LFMDA]] P77／P80 段「目前現況」：路線 X 修好大林崩壞、其他22 +.034 三 seed 同號、3-seed 判 Inconclusive；改寫 [[研究問題與未解事項]] 光學自訓練列相同結論。
- 決策卡 [[20261203_P77_PCD本體修繕路線X_三方共識]] §10 追加結案一行（凍結卡只追加既有的執行結果節，不改共識文字）。
- 不作廢任何舊說法：原版 PCD「其他22 在 seed 變異內」仍成立；M2 卡的單 seed 結論為時序現況。未見其他知識頁有主題相關需改寫（`模型路線總覽`、`評估口徑`、`臺灣測試集演變` 檢查後不涉 P80）。

## 後續方向
待使用者裁決：Stage 2（以 X 當老師做偽標，需新設計卡與授權）／拆解消融（關掉臺灣項、只留 GoM 原型項，分辨增益來源）／收線轉 Rank 1／2。

## 檔案位置
GT_expand `analysis/p80_pcd_routex_20261203/S3_RESULT.md`；W80 `/home/alanyh/oil_dataset/new/_p80_pcd_routex_20261203/`（`s3/final.json`、`s3/s44/result.json`、`s3/s45/result.json`、`s3_chain.log`）。

## 相關頁面
[[20261204_P80_路線X_M2_X止步_大林修復_其他22未達門檻_結果]]、[[20261203_P77_PCD本體修繕路線X_三方共識]]、[[20261203_P80_路線X_M1_X組通過_止血與機制_結果]]、[[20261203_P80_路線X_M0_老師G6參照閘未過_TierNoGo_結果]]、[[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]、[[LFMDA]]
