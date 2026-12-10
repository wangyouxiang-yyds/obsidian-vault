---
date: 2026-12-09
type: decision
tags: [p87, lfmda, prithvi, fullflow, frozen, stage1, stage2, s42, agy]
---

# P87 LFMDA Prithvi 全流程 S42：凍結卡（步驟 1–6）

> 本頁照錄 repo 正本 CARD.md 的 1–6 節（凍結版，不改動）；第 7–9 步結案時寫入結果卡，不回頭改本卡。
> - 正本：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/lfmda_prithvi_fullflow_20261209/CARD.md`；FROZEN v1 commit `0fc937f`（程式 `ae93527`），同資料夾 `FROZEN.sha256`；GT_expand 本機未 push。
> - 正本優先序：CARD.md ＞ REVISIONS_20261209.md ＞ DESIGN.md。
> - launch：2026-12-09 16:24:52，`setsid nohup ./run_p87.sh 42`，只跑 S42；S44 未授權。
> - 前置里程碑：[[20261209_LFMDA_Prithvi全流程_agy共識與smoke]]（smoke 產物已依使用者裁決刪除，小型證據 392 KB 保留於 GT_expand `analysis/lfmda_prithvi_fullflow_20261209/smoke_evidence/`）。
> - 討論只經 agy（非三方、未經 Codex）。

**FROZEN v1（2026-12-09）**。第 1–6 步凍結，第 7–9 步結案時填寫。
- 正本由三份檔案組成，衝突時依此順序優先：本卡、`REVISIONS_20261209.md`（使用者 12-09 裁決與實作定案）、`DESIGN.md`（12-09 草案原文）。
- 程式行為以 `FROZEN.sha256` 所列檔案為準。
- 授權：使用者 12-09 先指定「只與 agy 討論→寫程式→跑 smoke」；看完 smoke 後回覆「跑一組就好 S42」，並要求把 REVISIONS 併入、凍結成正式卡。
- 討論：只與 agy 討論（gemini-4-neon-xhigh，conversation `c213a46d-1603-472f-86bb-0285d356b574`），R1 REVISE、R2 REVISE、R3 ACCEPT。這不是三方正式共識，沒有經過 Codex。

## 1. Objective

用同構的 Prithvi 師生走完 LFMDA 兩階段，看兩件事之後學生的臺灣油汙分割有何改變：
- 教師從已訓練好的分割頭繼續學習；
- 用教師軟標籤、類別原型與 SAM1 區域做自我訓練。

本卡只跑 **S42** 一條完整流程（Stage 1 → Stage 2）。S44 不在本卡範圍。

## 2. Problem

P86（固定 P76 S43 老師、雙尺度 PCD）兩 seed 合讀為**不可判定**：S42 通過，S44 的其他 22 低於門檻。P86 的老師全程固定，學生也從未接受 target 像素級監督。數字見 DESIGN §2 與 `../p86_pcd_hrlr_20261207/RESULT_FULL.md`。

## 3. Research Question

1. 固定 P86 學生配方，讓教師只更新 V3+ 頭（Tversky），Stage 1 學生相對歷史 P86 S42 有何不同？
2. 從同 run、同一步的 Stage 1 師生與 HR 原型接續標準 LFMDA Stage 2，step 6000 學生相對 Stage 1 交接學生，臺灣 pooled Oil IoU 改變多少？

已查現況檔③與既有卡（P38／P39、P41–P43、P49、P64、P77、P86）；與前案的差異見 DESIGN §3。這次的結構性改變有三項：
- 可學習的教師頭；
- 同構師生接續完整 Stage 2；
- 師生兩者都接收 target 像素級 CE。

## 4. Hypothesis

- **正向預期**：Stage 2 讓細於 token 的像素也能提供監督，其他 22 景的 pooled Oil IoU 高於 Stage 1 交接點。
- **反向預期**：有兩種可能。一是 SAM 區域在低對比油帶跨越油／海邊界，LRH 把油翻成背景；二是 source 端背景主導的 CE 讓學生塌縮成全判背景。smoke 實測：Stage 2 每步 4 組 source pair 時，40% 的步完全無油、油像素佔 0.79%。

## 5. Method

- **seed**：42。
- **教師起點**：P76 S43 best（SHA `9d02f562…`）。
- **學生起點**：P76 S42 配方冷啟動（smoke 已核對 hash 與 P86 程式路徑相同）。

**Stage 1**（`stage1_train.py train`）：P86 配方不變。
- 學生：Tversky 0.9 fused + 0.1 HR；HR+LR 雙尺度 PCD，λ=1 自 step 0；AdamW 5e-5／encoder 5e-6、WD .001、cosine、clip 1、AMP。
- 長度：4000 步／VE、最多 40 VE；GoM VAL macro-3 選模，patience 8。
- 額外：教師的 `head.{aspp,stem,low,fuse,classifier}` 用 P76 原生 Tversky 在同批 source 上線上訓練，有自己的 AdamW 與 cosine、GradScaler，Dropout 用獨立 RNG。`features.*`、`att_head.*` 凍結，並核對 hash。
- 交接：學生 GoM-best 那一步的完整 bundle。

**Stage 2**（`stage2_train.py train`）：作者 `--sam-refine --percent .95` 路徑，固定 6000 步、不早停。
- 軟標籤兩輪：step 0 與 3000，用當前教師、P76 HRDA 滑窗加 3 視角 TTA、FP32，涵蓋 24 景全部 ROI。
- 每步取樣：source 4 組 pair 接續 Stage 1 主串流；target 4 組 pair 接續 NaturalTargetStream（seed 42）。
- 偽標產生：refine（Pearson 原型權重＋溫度 2 預測權重）→ pseudo_selection(.8, .6) → SAM1 LRH .95。SAM 的 RGB 用 (DN−1000)/10000。
- 原型 EMA：先用 source GT 更新，再用 target 偽標更新。
- 損失：師生兩者、兩域都用作者 CE，0.5×[CE(fused crop)+CE(detail)]，分母為全部像素。
- 優化：LR 沿用 Stage 1，加作者的 warmup 1500 + poly(1.05×6000)^.9；clip 1、AMP；target forward 凍結 BN。
- 監控：每 1000 步看 GoM VAL（另在 step 0 量一次交接基準）。結束時以 FP32 量教師 VAL。
- **主端點 = step 6000 學生**；GoM-best 與教師只作次要描述。

**對照**：
- 主對照：同 run 的 Stage 1 交接學生（`stage1/best_student.pt`）。
- 次要描述：歷史 P86 S42 full best（`_p86_pcd_hrlr_20261207/train_hrlr_S42_full/best.pt`）與 P76 S42 best。

**評估算子**：與 P86 相同（`eval_p77` 的 OP）。
- 臺灣：HRDA 滑窗加原圖／水平／垂直 TTA、FP32；ROI 內 unique-pixel pooled（`_kind=recon`），先合併 CM 再算比率。
- GoM VAL：P76 算子，無 TTA，macro-3。
- 臺灣 GT 等 Stage 2 跑完、兩個 checkpoint 都鎖定後，才統一開啟評分一次。

**與主對照不只一項不同**：包含額外步數、target 像素級 CE、教師更新、SAM／LRH。這是整包軌跡差，不是受控單因子實驗，第 9 步須寫明。

## 6. Expected Evidence（S42 單 seed，絕對 IoU 差，不作顯著性推論）

Δ = Stage 2 step 6000 學生 − 同 run Stage 1 交接學生。主報大林 2、其他 22 分列，全 24 附表。

- **塌縮**：Stage 2 學生任一項成立即算塌縮：
  - GoM VAL pooled 或臺灣全 24 pooled 的 pred/gt ∉ [.5, 2]；
  - 或兩側任一 recall < 交接學生同側 recall 的一半。
- **支持（pilot）**：四項同時成立：
  - 其他 22 Δ ≥ +.03；
  - 大林 Δ ≥ −.05；
  - GoM VAL macro-3 Δ ≥ −.03；
  - 無塌縮。
- **否定**：其他 22 Δ ≤ −.03，或塌縮。
- **不可判定**：其餘情形，逐項列出未達原因。

限制：
- 單 seed 只能判為 pilot 等級，不推廣；補 seed 須另行授權。
- GoM Δ ≥ −.03 落在已知 P86 S42 重播波動（.100）之內，報告須註明。
- 結果限於這個 transductive 樣本（ROI 位置本身含歷史標註資訊）。

次要描述（不參與判定）：
- 新 Stage 1 − P86 S42 full best；
- Stage 2 − P86／P76 S42；
- Stage 2 的 GoM-best 學生與教師；
- 偽標轉移矩陣與每景偽油供應。
