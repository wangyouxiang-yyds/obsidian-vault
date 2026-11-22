---
date: 2026-11-21
type: decision
tags: [oil-spill, gom, hrda, uda, self-training, preregistration, p62]
validity: current
---

# P62｜HRDA UDA H-B：預訓練起點、師生同跑、關閉 MIC（S42）vs P59 H-B S42

**狀態**：FROZEN（2026-11-21，啟動前）；事後補寫：否。取代卡：無（接續 P61）。本檔是九步驟卡 1–6 的 vault 記錄，正本為 repo 卡 `analysis/p62_hrda_uda_nomic_20261121/CARD.md`（GT_expand repo；啟動 commit 9b74bfb）。數字與門檻照卡原文，**凍結後不回頭改**，變更另立版本。
審查：**未經 Codex 審查**（使用者要求立即開跑）。CPU 檢查 `test_p62_cpu.py` 通過。
工作目錄：`/home/alanyh/oil_dataset/new/_p62_hrda_uda_nomic_20261121/HB/`。

## 使用者裁決(2026-11-21,原話)
- 「這樣不是他正宗的跑法」「我覺得要跑一版就是學生老師都有在跑的版本啦 這樣才符合正規作法」
- 「跑一次HA-B的版本連UDA也要做 現在開始跑」;版本選擇:「先幫我跑B版本好了 關掉MIC版本」
- 解讀(使用者未逐項指定):採上一題「正規版，關掉 MIC」的定義,只跑 H-B。

## 1. Objective
找出能把 GoM 監督模型遷移到臺灣影像的 UDA 訓練方式。

## 2. Problem
P61 v2 H-A(P58 warm start)為 pilot_negative:臺灣其他 22 張 oil IoU .006、pred/gt 152,偽標籤油比例 .015 → .318。P61 v1(預訓練起點、Tversky、teacher eval BN、有 MIC)VE1 鎖死(偽標籤約 .5)。warm start 不是 HRDA/MIC 原版跑法;MIC 可能助長塊狀誤報(未驗證)。

## 3. Research Question
採接近原版的 self-training(預訓練起點、師生第 0 步同跑、CE、teacher BN train mode),關閉 MIC 後,H-B 在臺灣其他 22 張的 pooled oil IoU 是否明顯高於監督版 P59 H-B S42?

**已否定路線檢查(R6-1)**:P61 v1/v2 未分離 loss、BN、MIC 的影響;本卡同時改變這些項目,是新設定的 pilot,不是單因子消融。RCS(P45)、P30 型(無 source 監督＋entropy)不採用。

## 4. Hypothesis
CE 不像 Tversky(α .3、β .7)偏向 recall,加上關閉 MIC,可降低偽標籤油比例失控。
反向風險:GoM 油只占約 0.26% 像素,CE 可能塌縮成全背景;預訓練起點也可能像 v1 一樣早期鎖死。

## 5. Method
**與 P61 相同**:H-B 幾何(S 1024、×4、detail 256)、GoM v6 資料與取樣、臺灣目標窗、EMA α .999、τ .968、ClassMix、強增強、AdamW、lr、batch 16、4000 步/VE、上限 40 VE、patience 8、GoM VAL macro-3 選模、臺灣推論與評估。

**與 P61 v2 不同(共四項)**
1. 起點:Prithvi 預訓練＋seeded head,不載入 P59 checkpoint。
2. 關閉 MIC:不做 MIC 前向、loss、反傳。
3. loss:source 與 ClassMix 改為 .9 fused＋.1 detail 的像素加權 CE。
4. teacher:train mode(BN 用目標 batch 統計,dropout/DropPath 關閉),EMA 只更新 parameters,同 mmseg DACS。

保留的非原版處:6 波段強增強(原版只支援 3 通道)、無 ImageNet feature distance、無 RCS。

**對照組與 estimand(R6-2)**
- 對照:P59 H-B S42(`_p59_hrda_hb_20261119/train_HB_S42`;臺灣 `predictions/P59_HB_S42`)。
- 主指標:臺灣其他 22 張 run 內 pixel-pooled oil IoU(best checkpoint),`_kind` = recon。
- 差異是整包 UDA 設定,結論不能歸因於單一因子(包含 MIC)。
- 所有臺灣數字標 transductive;ROI 依 GT bbox 放置。

## 6. Expected Evidence(單 seed,依序判定)
1. collapse:臺灣 24 張 pooled recall ≤ .01 或 pred/gt ≤ .01 → 不可判定(UDA collapse)。
2. 值得補 seed:Δ其他22 ≥ +.04 **且** GoM VAL Δmacro-3 ≥ −.05(Δ = P62 − P59)。
3. pilot 負向:Δ其他22 ≤ −.04。
4. 其餘:不可判定。

+.04 沿用 P61 §6(K2 三 seed 其他 22 張 sd .044)。描述:大林 2 張、All24、last checkpoint、偽標籤油比例。單 seed 結果不是效果宣稱,也不構成補 seed 授權。

## 啟動紀錄（2026-11-21）
23:03 啟動、23:06 開始 train；tmux `p62_hb`；使用者授權原話：「先幫我跑B版本好了 關掉MIC版本」「現在開始跑」。GPU preflight 通過（.786 it/s GPU-only、peak reserved 18.2 GiB）；smoke 通過流程，60 步 VAL macro3 0（冷啟動，不是判定）。H-A 版未授權；補 seed 未授權。
