---
date: 2026-12-13
type: decision
tags: [p92, bridge, prithvi, frozen-backbone, peft, deeplabv3plus, frozen]
---

> 凍結卡全文搬入（以下「---」分隔線之後至「啟動記錄」之前與正本逐字一致，不改數字與門檻）。正本：GT_expand `analysis/p92_bridge_prithvi_20261213/CARD.md`；凍結 commit `87cedd2`。動機論文：[[Wang2026_Bridge_VFM跨域遙測分割PEFT]]。結果尚未產出，7–9 步留待結案（結果卡寫入 `wiki/experiments/`）。

---

# P92：凍結 Prithvi＋Bridge＋DeepLabV3+，單尺度，GoM 訓練、臺灣測試（S42）

**狀態**：FROZEN（2026-12-13）。使用者看過卡片重點後授權凍結、本機 commit、寫入 vault 並啟動 S42（原話：「可以 就做吧 然後執行實驗」）。
**事後補寫**：否。**取代哪張卡**：無。
**使用者裁決（2026-12-13）**：骨幹用 Prithvi、解碼頭用 DeepLabV3+；只跑「凍結＋Bridge＋V3+」這一組；不走三方討論；先做前置。

## 1. Objective
把 Bridge（Wang et al., IEEE TGRS 2026, DOI 10.1109/TGRS.2026.3673710）搬到本專案的 Prithvi 上走完一次，看「凍結骨幹＋輕量適配」能不能當後續跨域方法的底座。

## 2. Problem
P52（Prithvi 以 ×0.1 LR 微調＋DeepLabV3，GoM-only）在臺灣其他 22 張只有 .197。微調只看過 GoM 影像，可能讓特徵偏向 GoM；ViT 的 patch 16 又缺少細節。Bridge 凍結骨幹，另用 CNN 從像素抽空間先驗，每一層注入。

## 3. Research Question
同一份 GoM 資料、同一選模規則下，「凍結 Prithvi＋Bridge＋V3+」在臺灣的 Oil IoU 和 P52 差多少？

**已否定路線檢查**：有兩條相近。
- ③-8 SSL4EO 凍結骨幹 linear-probe（.203，顯著較差）。這次的結構改變：每一層都有可訓練的注入模組（836 萬參數），不是只訓練解碼頭；骨幹也換成 Prithvi。
- ③-7 smp DeepLabV3+ 解碼頭（淨負）。這次用的是 P76 的 PixelStem 版 V3+，P76 對 P71 為 inconclusive，沒有被否定。

## 4. Hypothesis
凍結骨幹保留預訓練特徵、Bridge 補空間細節，臺灣其他 22 張會高於 P52。
反向風險：Prithvi 是 MAE 預訓練，凍結特徵可能不夠好，GoM 與臺灣一起變差。

## 5. Method
| 項目 | 設定 |
|---|---|
| 骨幹 | Prithvi-EO-2.0 300M，303,886,336 參數全部凍結（含 patch embed、CLS、final norm） |
| Bridge | 官方程式（commit 97db8ce）改寫成純 PyTorch，8,356,864 參數；每層 100 個 token、LayerScale .15、24 層共用 DITA／DAI |
| 解碼頭 | P76 `V3PlusHead`（ASPP 6/12/18＋PixelStem，stride 4），9,285,218 參數 |
| 輸入 | 六波段、256 窗、單尺度；mean/std 同 P52 |
| 資料 | P52 v6 切分：GoM TRAIN 165 景／153,853 窗（自然比例）、VAL 30 景（大中小各 10） |
| loss／增強 | Tversky .3/.7；增強同 P52 |
| 優化 | AdamW，Bridge 與解碼頭都是 LR 5e-5；wd 1e-3、batch 16、FP16 AMP、clip 1、cosine 到 1%、無 warmup |
| 長度／選模 | 4,000 步為 1 VE，上限 40 VE，patience 8，GoM VAL macro-3 |
| 臺灣 | 24 景 27 ROI（3840），stride 128＋TTA、FP32；訓練與選模都不使用 |

**和官方不同之處**
1. 骨幹 DINOv2-L → Prithvi；輸入 RGB 512 → 六波段 256。
2. 解碼頭 Segmenter → V3+。
3. 官方是 UDA（DACS，用目標域無標註影像）；本卡只用 GoM 標註監督訓練。
4. loss CE → Tversky；解碼頭 LR 官方是 ×10（6e-4），本卡照 P52 用 5e-5；wd .05 → 1e-3；官方有 1,000 步 warmup，本卡沒有。
5. V3+ 保留自己的 PixelStem，和 Bridge 的 CNN 分支並存，之後的無 Bridge 對照才能用同一個解碼頭。

**參照與 estimand**
- 參照：P52 三 seed（`_p52_gom_stratval_20261111/eval_result.json`，SHA 釘在 `p92.py`）。
- 主指標：臺灣其他 22 張 pooled Oil IoU，`_kind`＝recon，run 內像素加總；Δ＝P92 S42 − P52 三 seed 平均（.197）。
- 次要（只描述）：大林 2 張、GoM VAL macro-3 與各大小 pooled。九項指標全列。
- **不是受控單因子實驗**：和 P52 同時差在「凍結 vs 微調」「有無 Bridge」「V3+ vs V3」。差異只能歸因於整包，不能說是 Bridge 的效果。

## 6. Expected Evidence（讀臺灣 GT 前寫定）
門檻 .064＝2×sd×√(1＋1/3)，sd 取 P52 三 seed 的 .0276（單 seed 對三 seed 平均）。

| 條件（主指標 Δ） | 判定 |
|---|---|
| Δ ≥ +.064（≥ 約 .261） | 支持 |
| Δ ≤ −.064（≤ 約 .133） | 否定 |
| 介於中間 | 不可判定 |
| GoM VAL 或臺灣 24 張的預測油／GT 油 < .2 | 塌縮：照實報，不下方法判定 |

- 大林不判定：P52 三 seed sd 是 .105，單 seed 分不出差異。
- 後續是否值得補「無 Bridge」對照，看 **GoM VAL macro-3 ≥ .278**（P52 平均 .315 − .037，sd 取 P76 的 .016）。只用 GoM 決定，不用臺灣數字；最後由使用者決定。

## 執行
`launch.sh`：檢查凍結 SHA 與 git → 拿 GPU 鎖 → 訓練 → 臺灣預測（不讀 GT）→ 評分（讀臺灣 GT 一次）→ 公版 Excel 與 W&B 九項表。任何一步失敗就停。
產物：`/home/alanyh/oil_dataset/new/_p92_bridge_prithvi_20261213/`。

## 前置檢查
- 官方程式 parity（`test_official_parity.py`，CPU，真實 Prithvi 權重）：特徵相對差 5.3e-7，梯度 1.5e-6，參數量相同。
- CPU 測試（`test_p92_cpu.py`）6/6 通過：設定和 P52 只差凍結開關與清單路徑；關掉 Bridge 時特徵和 P52 骨幹逐位相同；更新一步後骨幹不變、其餘參數都有更新；重載輸出一致；判定規則邊界。
- 來源影像雜湊和 P52 訓練時相同（`aae010f4…`）。
- 已知現象：Bridge 隨機初始化時，輸出特徵和凍結特徵的 cosine 約 .49，也就是訓練初期會先擾動特徵。這是官方設計，未更動。
- GPU smoke（1 VE＝4,000 步＋完整 VAL）：7.07 it/s、顯存 11.4 GiB；訓練 565 秒＋VAL 114 秒，約 11.3 分鐘／VE。非有限梯度 2 次（P52 同期 5–6 次），沒有非有限 loss。VAL macro-3 .172、pred/gt 1.47，沒有塌縮。smoke 的 cosine 在 4,000 步內就降完，這個數字不能和 P52 的 VE1 比。
- 訓練後流程演練（smoke 權重、假 GT，沒有讀臺灣 GT）：verify → predict（24 景，981 秒）→ evaluate → report 全部走通；評分分母和 P52 不同時會中止；Excel 三頁、六個範圍各九項齊全。演練的 W&B 是假物件，真實上傳沒有測。
- 預估正式訓練：P52 停在 20–35 VE，照此約 4–7 小時；跑滿 40 VE 約 7.6 小時。

## 限制
單 seed；P52 是參照不是對照；臺灣 ROI 位置由 GT 決定；臺灣 24 張已被多個實驗看過，不是盲測。

## 結案時知識頁影響（預定）
`wiki/concepts/parameter_efficient_fine_tuning_遙測.md`（本案實測結果）、Prithvi 模型頁（凍結骨幹表現）。

---

## 啟動記錄（vault 補寫）
- 2026-12-13 16:22:06 啟動 S42；`launch.sh` pid 639676；commit `87cedd2`；W&B project `oil-gt-expand`、run `66bh3y2a`；持有共用 GPU 鎖。
- 預估 4–7 小時（跑滿 40 VE 約 7.6 小時），之後自動接臺灣預測、評分、公版 Excel／W&B 九項表。
- log：`/home/alanyh/oil_dataset/new/_p92_bridge_prithvi_20261213/launch.log`、`train.log`。
- 上節「前置檢查」的 smoke 數字僅為前置檢查，不是實驗結果。
