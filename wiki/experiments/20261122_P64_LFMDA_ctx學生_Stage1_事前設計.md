---
date: 2026-11-22
type: experiment
stage: unsupervised
status: completed
tags: [p64, lfmda, pcd, local-context, preregistration, single-seed]
validity: current
---

# P64 LFMDA Stage 1：ctx K2／K4 學生＋固定 H1′ 老師（單 seed pilot）事前設計

> vault 事前卡（1–6 凍結內容＋§8 preflight、§9 smoke）。正本為 repo 卡 `analysis/p64_lfmda_ctx_student_20261122/CARD.md`（GT_expand repo；卡 commit ef86ce2、程式 commit acf98de，皆只在本地、未 push），數字照原文。**正式訓練未授權、未啟動；沒有任何 P64 成效數字，也沒有開臺灣 GT；GPU 閒置。** 共識紀錄見 [[.agents/decisions/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]（decision record；兩檔同名，故用路徑連結）。此卡沒有結果段（7–9 待結案時另立結果卡）。

狀態:**FROZEN(2026-11-22,以 commit 為準;程式 commit acf98de)**。Claude×Codex 四輪收斂:R1 盲提案、R2 REVISE、R3 REVISE、**R4 ACCEPT、BLOCKING []**。正式訓練**未授權**,須使用者另行授權;凍結後不回頭改,變更另立版本。
使用者裁決(2026-11-22):第一步只換學生為固定倍率 local/context;「老師維持我們上次還可以的結果吧」;「那我覺得你這邊可以先幫我前置作業幫我用用看」。
共識紀錄:`consensus/`(Codex session `01a20253-52df-79e3-ae17-7799ac959070`)。

## 1. Objective
判斷在 K2、K4 學生上加入 LFMDA Stage 1 PCD 包,相對同設定、無 PCD 的對照,是否值得進一步驗證。

## 2. Problem
既有 ctx K2/K4 是純 source 監督;P49 的 LFMDA 學生是 SegFormer,沒有 context。兩者尚未結合。

## 3. Research Question
固定 H1′ S43 老師、冷啟動的 K2/K4 學生,加入「含油 source 半邊 + 臺灣 target 半邊」的 PCD 後,final checkpoint 在臺灣的 pooled OilIoU 相對配對對照如何變化?

## 4. Hypothesis
PCD 把融合特徵拉向老師的油/背景原型,可改善 target 表現。主要風險是老師只看 local,target 高信心油格很少,PCD 可能把融合特徵推向背景。

## 5. Method
**Run**:K2、K4 × {CTRL, PCD} × S42,共 4 run,依序執行。

**共同設定**:Prithvi 預訓練冷啟動;ctx v6 GoM TRAIN 165 景自然比例串流、batch 16、ctx 增強;`L = T(main) + .4·(T(aux_l)+T_soft(aux_c))/2`;AdamW、AMP、clip 1.0;固定 40,000 步、cosine T_max 40,000、無 early stop;取 **final**。兩組同 K 的學生初始權重、主監督窗序與增強相同。

**PCD 組多出**:`+ 1.0·PCD`。
- 老師:H1′ S43(`f36a81fc…`),eval、FP32、no_grad,只看 local。
- 接點:學生融合特徵(Conv3×3-BN-ReLU 後 256×16×16)經訓練專用 1×1 Conv → 1024×16×16;老師 layer-23 1024×16×16。
- 混合 batch:4 窗 v6 TRAIN **含油窗**(獨立決定性串流,循環 4,749 窗)+ 4 窗臺灣 target(21,039 窗,循環)。
- 標籤:source 用 GT;target 用老師偽標籤,τ .9,無效像素 ignore;16 px 格、75% 多數。
- 原型:老師在 4,749 含油窗 + 4,749 非油窗(seed 20261122 無放回)上的類別平均,之後 EMA .99。溫度 .3。
- BN:主監督 forward 用 train mode;PCD forward 切 eval,不更新 buffer。PCD forward 不消耗主 RNG。
- 增強:source 半邊學生用 ctx 幾何+光度,老師同幾何、無光度;target 只用作者的 HFlip/VFlip/Rot90,local、context、老師同參數。
- target 讀無損影像快取(`cache_target_zstd`,不含 mask)。

**估計量**:「PCD 包(含其含油 source 半邊與投影層)」相對對照的效果。不能單獨歸因於 target 對齊。若 pilot 有訊號,才另立「target 半邊換成 source GT」的對照組。

**資料隔離揭露**:學生只訓練在 v6 TRAIN,與 GoM VAL 30 景 scene ID 交集為 0。老師曾訓練 25/30、選模 3/30 的 VAL 景,因此 GoM VAL 對 PCD 有利,**不作正向證據**,只作監控與護欄。跨 TRAIN/VAL 同地點不同日期的重疊沿 ctx 卡揭露。

## 6. Expected Evidence(事前固定)
主要結果 = final checkpoint 的臺灣 pooled OilIoU(test operator:stride 128、TTA),報 **大林 2 張 / 其他 22 張 / All24**,全部標 transductive、GT bbox ROI。Δ = PCD − CTRL,K2、K4 各自判定。

## 7. 判讀(`evaluate.py classify`,依序)
1. 執行無效 → 不判讀、不開臺灣 GT。包含:未完成 40,000 步;final 或預測 SHA 不符;臺灣輸入與釘選 SHA 不符;權重或 BN 統計出現非有限值;**AMP 跳過的更新 > 100 次**(訓練當下即停止該 run)。門檻依既有 6 個 ctx K2/K4 run 前 40,000 步的 18–22 次事前固定,未使用任何臺灣結果。每 run 記 `skipped_updates` 與 `effective_updates`。
2. CTRL collapse(GoM VAL final recall ≤ .01 或 pred/gt ≤ .01)→ 不可判定。
3. PCD collapse,或 ΔAll24 ≤ −.03 → **pilot 負向**。
4. ΔAll24 ≥ +.03、Δ其他22 ≥ 0、GoM VAL macro-3 Δ > −.05 → **值得補 seed**。
5. 其餘 → 不可判定。

「值得補 seed」只是這次 pilot 的分類,意思是值得以事先固定的完整 K2+K4 計畫和獨立證據再驗證。**不得依臺灣結果挑倍率、改門檻,也不得把同一臺灣集上的追加 seed 當獨立確認。** 不授權 Stage 2。

## 8. 開跑前 gate(`preflight.py`,不做 optimizer step、不開臺灣 GT)
結果 `W/preflight/preflight.json`:**G1–G6 全過**(程式 commit acf98de)。
- G1 血緣:老師 SHA;ctx 快取 manifest;target 24 景快取 SHA、無 mask 檔;21,039 窗 local 與 P49 逐值相同(0 不符)。`taiwan_test_roster_current.json`、registry、target rows、臺灣 ROI、快取 index 的 SHA 釘在 `pcd_common.PINS`,四份清單須指向同一組 24 景;正式訓練、預測、讀臺灣 GT 前都重新核對,並寫入 run manifest。
- G2 context:K2/K4 × 24 景 × 3 窗(首/中/末)共 144 次,快取與 VRT 直讀相同,中心對齊 0 不符。
- G3 PCD 契約:16 px、75% 手算 fixture 相符;PCD loss fixture 有限。
- G4 訊號(**正式資料流**:target 翻轉 + 有效遮罩後由老師推論;source 增強後):target 前 512 位置 46 窗有油格、17 景(門檻 ≥32 窗、≥4 景),油格 1,084、背景格 129,443,最大單景佔油格 32.0%;source 含油半邊 98.4% 的步有油格(門檻 ≥90%),512 窗涵蓋 135 景、最大單景佔 3.7%。
- 原型初始化:9,498 窗;油格 79,639、背景格 2,307,497;油格來自 136 景,最大單景 19.4%;範數 17.03 / 25.55。
- G5 配對與隔離(K2、K4):同 K 初始權重相同;PCD forward 前後 RNG、BN buffer、train flag 不變;老師無梯度、雜湊不變。
- G6 前後向:學生/老師特徵 1024×16×16、原型 (2,1024);融合層 context 半邊與投影層梯度有限且非零;峰值 7.65 GiB。

## 9. Smoke(各 100 步,W&B 關閉,輸出 `W/smoke/`,不代表成效)
| run | it/s | 峰值 GiB | PCD 全 ignore 跳過 | AMP 跳過更新 | 有效更新 |
|---|---:|---:|---:|---:|---:|
| K2 CTRL | 5.34 | 13.0 | – | 0 | 100 |
| K2 PCD | 3.20 | 13.9 | 0 | 0 | 100 |
| K4 CTRL | 5.02 | 13.0 | – | 0 | 100 |
| K4 PCD | 3.07 | 13.9 | 0 | 0 | 100 |

PCD 組老師全程未變。臺灣預測路徑以 K4 PCD 的 smoke 權重測 1 景(只讀影像),約 1 分鐘。判讀規則通過 8 組 fixture。

## 10. 成本
訓練與每 VE 監控約 13.6 小時(K2 CTRL 2.5、K2 PCD 3.9、K4 CTRL 2.9、K4 PCD 4.3),臺灣預測 4 run 約 1–1.5 小時,合計**約 15 小時**。

## 11. 限制
單 seed;老師看過 GoM VAL;臺灣影像參與 PCD 組訓練(transductive),對照組沒有;ROI 由 GT bbox 放置;投影層與含油 source 半邊無法從 PCD 效果中拆開;target 油格僅佔已用格約 0.8%,最大單景 32%。

## 12. 檔案
`signal_check.py`、`build_target_cache.py`、`pcd_common.py`、`train_pcd.py`、`preflight.py`、`evaluate.py`、`launch.sh`(未執行)。輸出 `/home/alanyh/oil_dataset/new/_p64_lfmda_ctx_student_20261122/`。

---

# 結果與判定（結案補記，2026-11-23；上方設計內容未改）

## 7. Evidence / Result
**執行**：2026-11-22 17:43:30 啟動，2026-11-23 08:48:07 EXIT=0，launch commit b328f14。K2／K4 × CTRL／PCD 四個 run 各 40,000 步；AMP 跳步 K2 CTRL／PCD 21／22、K4 CTRL／PCD 21／19（門檻 100）；24 張臺灣預測全部完成。

**臺灣 GT 授權**：使用者 2026-11-23「臺灣GT也一起授權開吧」，並在決定 Stage 2 前要求先看 Stage 1（「先看一下好了」）。09:09–09:10 以凍結評分函式算出，輸出 `/home/alanyh/oil_dataset/new/_p64_lfmda_ctx_student_20261122/stage1_preview/eval/{pilot_result.json,taiwan_per_scene.csv}`；程式 `score_stage1_preview.py`，repo commit 109285a（`[claude] P64: score Stage 1 Taiwan preview at user request`）。

**臺灣 pooled OilIoU**（大林 2 張／其他 22 張／All24；transductive、GT bbox ROI、單 seed）：
| K | CTRL | PCD | Δ（PCD − CTRL） |
|---|---|---|---|
| K2 | .386／.239／.296 | .634／.167／.395 | +.248／−.073／+.098 |
| K4 | .763／.218／.530 | .598／.183／.383 | −.164／−.035／−.147 |

**GoM VAL macro-3**（只監控；老師看過這批 VAL，不作正向證據）：final K2 .2925→.3013、K4 .3000→.3145；最後 3 VE 平均 K2 .3120→.3062、K4 .3280→.2969。

## 8. Answer / Finding
凍結判定：**K2「不可判定」**（ΔAll24 ≥ +.03 但 Δ其他22 < 0）；**K4「pilot 負向」**（ΔAll24 ≤ −.03）。PCD 未顯示改善。不挑倍率；K4 CTRL 的 All24 較高也不可當作選模結論。估計量仍是「PCD 包」整體（含含油 source 半邊與投影層），不能單獨歸因於 target 對齊。限制：單 seed、transductive、GoM VAL 對 PCD 有利（老師看過）。

## 9. Decision / Next
- Stage 2 仍是 DRAFT，GPU preflight 與 smoke 尚未執行，**未 launch**，launch 需使用者確認（見 [[.agents/decisions/20261122_P64_LFMDA_ctx學生_Stage2_事前設計]]）。
- 因 Stage 1 已先評分，Stage 2 不再對 Stage 1 臺灣成效盲；判準不得依該分數修改；若是否開跑受該分數影響，結果須註明。
- 補 seed 未授權。

**知識頁影響**：[[研究問題與未解事項]]（光學自訓練列追加 Stage 1 結果）；[[LFMDA]]（追加 ctx 學生 PCD 的 Stage 1 結果）。
