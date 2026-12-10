---
date: 2026-12-09
type: decision
tags: [lfmda, prithvi, fullflow, agy, smoke, stage1, stage2, unfrozen]
---

# LFMDA Prithvi 全流程草案：agy 共識與 smoke（未編號、未凍結）

本頁是**共識＋程式＋smoke 完成的里程碑紀錄，不是實驗結案**：沒有正式訓練，沒有可判讀的結果數字。尚未凍結、無編號；正式卡待使用者授權後另立。

## 1. 來源檔
- GT_expand = `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand`；設計在 `analysis/lfmda_prithvi_fullflow_20261209/DESIGN.md`，修訂在同資料夾 `REVISIONS_20261209.md`（覆蓋 DESIGN 衝突處，凍結前須併入正式卡）。
- DESIGN.md 非撰寫本里程碑的 session 所寫，目前 untracked，列為未認領改動。

## 2. 討論形式
- 使用者指定只與 agy 討論，**非三方正式共識，未經 Codex**。
- agy `gemini-4-neon-xhigh`，conversation `c213a46d-1603-472f-86bb-0285d356b574`：R1 REVISE（5 BLOCKING）→ R2 REVISE（3 BLOCKING）→ R3 ACCEPT。

## 3. 使用者裁決（2026-12-09）
- Stage 1 教師頭用 P76 原生 Tversky 訓練。
- Stage 2 師生、兩域都用作者 CE。
- Stage 2 LR 沿用 Stage 1（學生 encoder 5e-6、V3+／attention 5e-5、教師頭 5e-5、WD .001），只採作者 warmup 1500＋poly 形狀。
- SAM RGB 用 (DN−1000)/10000。
- §6 判讀：大林 2 張／其他 22 張分列，加塌縮守門（2 seed 屬探索性）。
- C2／G5 沿用 P86：混合 EMA、接受 G5 未達並揭露。

## 4. 架構摘要
- **Stage 1**：P86 配方（P77 Stage1Step＋HR/LR 雙尺度 PCD）＋教師（P76 S43）的 V3+ 頭線上 Tversky 訓練（features／att_head 凍結）。交接＝學生 GoM VAL best 的完整 bundle。
- **Stage 2**：作者 LFMDA 自訓練。步 0 與步 3000 各產一輪軟標（當前教師、P76 3 視角 TTA、FP32）→ refine（原型 Pearson＋溫度 2 預測權重）→ pseudo_selection(.8,.6) → SAM1 LRH .95 → 原型 EMA → 師生各自作者 CE 更新。共 6000 步，主端點為 step 6000 學生。

## 5. smoke 結果（S42，W&B 關；工程驗證，非研究結果）
- CPU 單測 12/12 通過。
- 冷啟動學生 hash 與 P86 實際程式路徑相同。
- Stage 1 中斷（VE1）續跑 vs 一次跑完：學生／教師／原型／optimizer 逐位元相同。
- Stage 2 中斷（step 4）續跑 vs 一次跑完：逐位元相同。
- 目標 RGB 波段有效像素最小值 ≥1001（證實 +1000 偏移）。
- SAM 扣 1000 vs 不扣：區域數 13.2 vs 16.8、覆蓋率 .922 vs .866。
- agy 兩項非阻擋觀察實測：Stage 2 source 每步 4 pairs 時 40.0% 的步完全無油、79.4% HR 窗無油、油像素 0.79%（作者 CE 下 source 項以背景為主）；SAM 進料最小值見上。
- 冒煙學生只從冷啟動訓練 40 步，Stage 2 中 GoM VAL 很快全判背景；不代表正式品質，但支持塌縮守門的必要。

## 6. 預算（每 seed）
- Stage 1：1.49 it/s（P86 為 1.73）；若如 P86 於 VE10 早停約 14 h，跑滿 40 VE 約 58 h。
- SAM：3.0 s／窗 × 約 3,787 窗 ≈ 3.2 h。
- Stage 2：訓練 2.75 it/s ≈ 36 min；軟標 2 輪約 50 min；GoM VAL 1–3 h。
- 合計每 seed 約 20–25 h，2 seed 約 40–50 h。

## 7. Git 與產物
- GT_expand 本機 commit `ae93527`（程式＋REVISIONS），未 push；DESIGN.md 未 commit。
- smoke 產物：`/home/alanyh/oil_dataset/new/_lfmda_prithvi_fullflow_20261209/smoke_20261209/`（約 75 GB，是否刪除待使用者）。

## 8. 下一步（須使用者授權）
凍結正式卡（REVISIONS 併入）＋授權 2 seed 正式訓練。未授權前不得啟動訓練或刪除 smoke 產物。

## 後續（2026-12-09 稍晚）
- 已凍結為 P87（只跑 S42，S44 未授權）：[[20261209_P87_LFMDA_Prithvi全流程_S42_凍結卡]]；GT_expand `0fc937f`，2026-12-09 16:24:52 launch。
- smoke 產物（約 75 GB）已依使用者裁決刪除（`smoke_20261209/`）；小型證據（log、A/B 比對 JSON、complete JSON、SAM manifest，共 392 KB）保留於 GT_expand `analysis/lfmda_prithvi_fullflow_20261209/smoke_evidence/`。
