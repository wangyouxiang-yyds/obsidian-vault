---
date: 2026-11-22
type: decision
tags: [p64, lfmda, pcd, local-context, preregistration, consensus]
validity: current
---

# P64 LFMDA Stage 1：ctx 學生＋固定 H1′ 老師 事前設計與 Claude×Codex 共識紀錄

**狀態**：卡片 FROZEN；repo commit ef86ce2（程式 acf98de），全部只在本地、未 push。**正式訓練未授權、未啟動；沒有任何 P64 成效數字，也沒有開臺灣 GT。GPU 閒置。** Stage 2、補 seed 未授權。卡片全文（1–6、preflight、smoke）見 `wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計.md`（同名，用路徑區分），repo 正本 `analysis/p64_lfmda_ctx_student_20261122/CARD.md`；數字以其為準，凍結後不回頭改。

## 使用者裁決（2026-11-22）
第一步只換學生為固定倍率 local/context；「老師維持我們上次還可以的結果吧」；「那我覺得你這邊可以先幫我前置作業幫我用用看」。授權範圍是前置與試跑，**不含正式 launch**。

## 設計摘要
K2、K4 × {CTRL, PCD} × S42，共 4 run，依序；Prithvi 預訓練冷啟動；ctx v6 GoM TRAIN 165 景自然比例主串流；ctx Tversky＋aux；固定 40,000 步、cosine T_max 40,000、無 early stop、取 final；GoM VAL 只監控。PCD 組多 `1.0·PCD`：老師 H1′ S43 固定；學生融合特徵 256×16×16 經 1×1 Conv 到 1024×16×16；16 px 格、75% 多數；τ .9；原型 EMA .99；溫度 .3；混合 batch = 4 窗含油 source＋4 窗臺灣 target。
- **估計量**：「PCD 包（含其含油 source 半邊與投影層）」相對對照，不能單獨歸因於 target 對齊。
- **隔離揭露**：學生只訓練在 v6 TRAIN，與 GoM VAL 30 景 scene ID 交集 0；老師 H1′ S43 曾訓練其中 25/30、選模 3/30，所以 GoM VAL 對 PCD 有利，不作正向證據，只作監控與護欄。
- **判讀**：見卡 §7。「值得補 seed」只是 pilot 分類，不得依臺灣結果挑倍率、改門檻，也不得把同一臺灣集追加 seed 當獨立確認。
- **前置結果**：preflight G1–G6 全過；target 前 512 位置 46 窗、17 景有偽油格，油格 1,084、背景格 129,443（約 0.8%），最大單景佔油格 32.0%；source 含油半邊 98.4% 的步有油格。四組各 100 步 smoke 正常（it/s：K2 CTRL 5.34、K2 PCD 3.20、K4 CTRL 5.02、K4 PCD 3.07；AMP 跳步 0），smoke 只驗證流程，不代表成效。預估正式 4 run 約 15 小時。
- **主要風險**：老師只看 local，target 高信心油格很少，PCD 可能把融合特徵推向背景。

## 共識紀錄
主持 Claude Code（Opus 5.5，claude-opus-5-5）；對手 Codex CLI 0.171.0，requested／actual gpt-6-sol、reasoning high，session `01a20253-52df-79e3-ae17-7799ac959070`。逐輪檔在 repo `analysis/p64_lfmda_ctx_student_20261122/consensus/`。
- **R1 盲提案**：Codex 提融合特徵接 PCD、16 px 格；但用既有 best.pt 暖啟動、H1′ source 流、CE、12 run。
- **R2**：Claude 改為冷啟動（使用者曾否決 UDA 暖啟動）、v6 TRAIN（H1′ 流含 25/30 VAL 景）、ctx loss、4 run、含油 source 半邊。Codex REVISE，blocking：B1 用正式資料流重算 target 油格 gate；B2 限定「值得補 seed」用途。兩項已處理。
- **R3**：Codex REVISE，blocking：B1 釘選臺灣 roster 與 target 輸入 SHA；B2 非有限梯度與 AMP 跳步要有失效規則。
- **少數意見與處理**：Codex 原建議任一跳步即停；Claude 依 6 個既有 ctx K2／K4 run 前 40,000 步有 18–22 次跳步，改為 >100 次判無效，並檢查權重與 BN 統計有限。
- **R4**：第一次因 Codex 用量額度中斷（無回覆，不算回應），額度恢復後重送同一輪：**ACCEPT、BLOCKING []、CONFIDENCE HIGH**。Claude 立場同為 ACCEPT、BLOCKING []，RESTATE：Codex 最強反對是固定老師只看 local、target 油格不足時 PCD 可能偏向背景，已用正式資料流 gate 驗證供應並列為主要風險，不靠調 τ 補救。
- **後續驗證點**：正式 run 的 `skipped_updates`、target／source 油格支持數、PCD 組是否 collapse。

相關：[[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]、[[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]、[[20261119_LFMDA_ctx_研究方向與教師稽核_共識]]。

## 啟動紀錄（2026-11-22）
- 使用者授權：「好的先幫我開始跑吧」。2026-11-22 17:43:30 啟動 `launch.sh`；launch commit b328f14（程式 acf98de 未變），本地 commit、未 push。上方「正式訓練未授權、未啟動」為凍結當時狀態，現已啟動。
- 順序：K2 CTRL → K2 PCD → K4 CTRL → K4 PCD（S42，各 40,000 步），接臺灣預測（只讀影像），預估約 15 小時。K2 CTRL W&B run `9nmtijwz`。啟動核對：前 400 步正常，約 6.08 it/s，GPU 記憶體 12.7 GiB。**目前沒有任何成效結果。**
- **這次不含 SAM／Stage 2，也不開臺灣 GT、不評分**；`launch.sh` 啟動前已移除最後的 score 步驟。
- **範圍更正**：「先只跑 Stage 1」原是 Claude 提的範圍，R1 提示中誤寫成使用者裁決。使用者既有規則是多階段方法「每一個步驟就都先走過一次」；使用者已同意的順序為 Stage 1 → Stage 2（自訓練＋SAM LRH）→ 最後一次評分 Stage 1 與 Stage 2，以避免先看臺灣分數再定 Stage 2。
- 下一步：訓練期間 Claude×Codex 定 Stage 2 卡；Stage 2 smoke 等 GPU 空出再跑（訓練不並行）。**Stage 2 launch 與臺灣 GT 評分仍需使用者確認。**
