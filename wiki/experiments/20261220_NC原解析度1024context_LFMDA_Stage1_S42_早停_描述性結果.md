---
date: 2026-12-20
type: experiment
stage: unsupervised
status: completed
tags: [lfmda, native-context, stage1, s42, early-stop, taiwan24, descriptive, a3-bf16, not-formal-run]
validity: current
---

# NC 原解析度 1024 context LFMDA Stage 1（S42）：早停結案與臺灣 24 景描述性結果

> 結果卡（7–9），**描述性、非正式 run**。本 run **沒有凍結卡**（設計為三方診斷共識 [[20261217_NC原解析度1024context_Stage1慢因診斷_三方共識]]，非凍結卡）。數字來源：repo `analysis/lfmda_native_context_20261215/`、W `/home/alanyh/oil_dataset/new/_lfmda_native_context_20261215/stage1_S42/`；下列數字由主對話核對後交付，本頁照錄。
> **標籤與限制（必讀）**
> - **單 seed S42**，一次 run。
> - 這是 **Stage 1**；P87 三 seed §6 否定的是 **Stage 2**，兩者不是同一階段，不可互相援引。
> - 本 run 橫跨**四個碼版本**（VE1–2 舊碼／VE3 起 A1／VE5 起 A2＋A7／VE10 起再加 A3），無凍結卡，程式碼未進 git（快照存 W `_code_snapshots/pre_a3_fp32_20261219/` 與 `ve10_a3_20261219/`）。**「這個 run 算不算正式訓練」使用者尚未裁決，故不應視為可報結果。**
> - VE6 是 **GoM macro3 最佳，不是臺灣最佳**；臺灣 24 張為非盲、transductive、重複使用的測試集。

## 設定

- LFMDA Stage 1，原解析度 1024 context（`ctx_factor=1`，context model input 1024，非 legacy 的 256）；Prithvi EO v2 300M＋DeepLabV3+，雙尺度 PCD；老師 ＝ native S44（encoder 與注意力頭凍結、V3+ 頭線上更新；2026-12-23 更正，原寫「凍結」）。
- 工程面（加速、OOM、記憶體）見 [[NC原解析度1024_Stage1工程實測與記憶體]]。

## 7. Evidence / Result

**結束方式**：2026-12-20 14:59:22 以 patience 8 正常早停（`[early stop] 8 virtual epochs without improvement`），VE14／step 56,000；`stopped_early=true`、`ok=true`、`teacher_frozen_unchanged=true`。

**best 是 VE6**：GoM VAL macro3 .3374144、step 24,000、`best_student_sha256` 293b7dba86fe。十四個 VE 的 macro3 無一超過 VE6。`att_grad_rms` 自 VE1 的 5.507e-06 單調萎縮至 VE14 的 1.663e-09（四個數量級，僅 VE8、VE10 兩次微小回升）。

**臺灣 24 景（VE6 學生，與最終 best 為同一 checkpoint）**，口徑「大林 2 張 vs 其他 22 張」；comparator（P76 S42）重現記錄三組全 True。選模無偏差：VE6 由 GoM VAL macro3 選出，臺灣 GT 到 score 階段（`--allow-target-gt`）才開啟。

caliber1_pooled（run 內像素加總 IoU）：

| 組 | 學生（VE6） | 老師 native S44 | P76 S42 | Δ老師 | ΔP76 |
|---|---|---|---|---|---|
| 大林 2 張 | .8136 | .6571 | .6265 | +.1566 | +.1871 |
| 其他 22 張 | .4211 | .4021 | .3373 | +.0190 | +.0838 |
| all24 | .6340 | .5321 | .4773 | +.1020 | +.1567 |

**⭐ 重要修正（caliber2 per-scene mean，補上老師對照後才發現）**：

- 其他 22 張：老師 .3723 → 學生 .3698 ＝ **−.0025**（同組 pooled 卻是 +.0190）。差異來自 pooled 被三張大景主導（GT px 分別 127,893／113,963／83,121）。
- 逐景 12 勝 10 敗 2 平（其他 22 張為 10:10:2）；按 GT 面積切：GT<10k px 九景平均 Δ −.026、GT≥10k 十五景 +.033；整景歸零：學生 4 景 vs 老師 2 景；逐景 pred/GT 平均 1.345 → 1.036。
- ⇒ **「其他 22 +.0190」不應描述為穩定進步，真實增益集中在大林兩張與大面積油污。** 此修正不推翻「學生未在 target 退化、三組皆勝過 P76」。

**recall 口徑更正**：GoM VAL 上觀察到的 recall 流失（.7475→.3235）與保守化全部發生在 source domain；臺灣上學生 recall 反而高於老師（all24 .7871 vs .6770、大林 .9412 vs .7319）。這是 UDA 應有行為；先前把 GoM 曲線當成「模型變差」是口徑錯置（舊說法已依 §3.6 登勘誤表）。

**加速主線（使用者 12-18 交辦，條件為維持原實驗設計）**：

- A1 重用 teacher 特徵：+13.67%，VE3 起上線。A2 選擇性關閉 gradient checkpointing：實測僅 +1.89%，已否定。A7 降 DataLoader RAM：不貢獻速度，但解 OOM 有效（PSS 50.4→25.4 GiB）。
- **A3 BF16-Hybrid**（只有凍結的 teacher encoder 走 CUDA BF16 autocast，taps 立即轉回 FP32）：事前對照測 +38.58%；VE10–14 正式訓練實測 +38.26%，單 VE 訓練 3.586 h vs 事前預測 3.583 h（差 0.08%），peak VRAM 24.375 GiB 不變，五個 VE 實省 6.86 h。使用者 12-19 20:00 裁決：A3 正式採用、續跑、**選擇不 commit**、push 未授權。
- **A3 品質代價（128 個真實 batch 對照）**：油偽標籤 pooled IoU .98777、油像素相對差 −0.303%、PCD loss 相對差 +0.310%（125/128 批系統性偏高）、原型 cosine 最低 .99998915。
- **方法論教訓**：同一個 FP32 老師重跑兩次得 pooled IoU 1.000000、128/128 batch bitwise identical ⇒ 老師路徑（eval＋no_grad＋fp32_math＋`allow_tf32=False`）**完全決定性**；「flash-attention 的非決定性可吸收 BF16 誤差」一說錯誤、已撤回，那 1.21% 偽標籤不一致 100% 由 BF16 造成。**A3 是真取捨而非免費加速。**

## 8. 觀察與結論

- 描述性：學生在臺灣三組皆高於 P76 S42 與 native S44 老師（pooled），未見 target 退化；但其他 22 張相對老師的增益在 per-scene 口徑下為 −.0025，不能寫成穩定進步，增益集中在大林與大面積油污。
- 2026-12-23 補註：「高於老師」的比較對象是純監督 native S44，它在大林是三個純監督 seed 中最低的；同 seed 純監督的比較與 S43 的結果見 [[20261222_NC原解析度1024context_LFMDA_Stage1_S43_早停_描述性結果]]。本卡數字不變。
- 選模（GoM VAL macro3 → VE6）與臺灣表現的關係不在本卡判斷範圍；VE6 非臺灣最佳。
- 單 seed、非正式 run、碼版本四段，**不判 higher／lower／no_decisive_difference，不補入任何跨實驗比較表**。與 P87 Stage 2 不可互相援引。

## 9. 知識頁影響與未解事項

**知識頁影響**（本次已改寫）：
- [[NC原解析度1024_Stage1工程實測與記憶體]]：A3 由「未核實」改為實測採用（含品質代價與決定性教訓）；品質趨勢警訊改以「source 端現象」重述；新增臺灣評估指標與未解 VAL 秒數。
- [[LFMDA]]：結果表加列、Stage 1 段補一段（單 seed、非正式、Stage 1 ≠ Stage 2）。
- [[模型路線總覽]]、[[研究問題與未解事項]]：各加一列／一句（指向本卡）。
- [[評估口徑]]：臺灣報告口徑補「pooled 與 per-scene mean 在其他 22 張可反號、報增益需並列」。
- 作廢：「GoM VAL recall 流失＝模型變差」的詮釋已登 [[corrections]]；凍結卡無需動。

**未解事項（如實記載，不代為解釋）**：
- VAL 秒數在 A3 上線後由 VE9 的 383.5 跳到 VE10–14 的 545／551／543／546／524 且不再遞減。先後提出「page cache 冷啟動」與「swap 搏鬥」兩個解釋，都被後續數據推翻（VE11 沒回落；VAL 期間 swap-in 尖峰僅 1,399 pages/min ＝ 5.6 MB/min，不足以解釋 165 秒）。**原因不明。**
- 待使用者裁決：這個 run 算不算正式訓練；要不要補做碼的版本溯源；要不要接 Stage 2。

## 相關頁面

[[NC原解析度1024_Stage1工程實測與記憶體]]、[[20261217_NC原解析度1024context_Stage1慢因診斷_三方共識]]、[[LFMDA]]、[[評估口徑]]、institution 現況檔 0-63 列（commit 548c48e，vault 外）
