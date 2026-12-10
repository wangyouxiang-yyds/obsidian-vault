---
date: 2026-12-06
type: experiment
stage: unsupervised
status: completed
tags: [p81, p77, LFMDA, PCD, tversky, single-seed, taiwan, bounded-exploration, dalin-collapse]
validity: current
---

# P81 PCD 損失改 Tversky：單 seed pilot，大林仍崩（Δ −.520）

> 結果卡（7–9）。啟動時為執行中紀錄卡，2026-12-06 結案後改為本結果卡（同檔改名，啟動資訊保留於下）。母實驗 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]；同線 [[20261205_P80_路線X_3seed_Inconclusive_結果]]；知識頁 [[LFMDA]]。來源：repo `analysis/p81_pcd_tversky_20261206/RESULT.md`（commit 419855f）。

## 啟動資訊
- 2026-12-06 11:16（+08）launch；tmux session `p81`；腳本 `analysis/p81_pcd_tversky_20261206/run_p81.sh`（repo `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand`），凍結 commit 5932800。產物 `/home/alanyh/oil_dataset/new/_p81_pcd_tversky_20261206/`。
- 使用者授權（原話 "do it"）涵蓋：launch、預測後讀臺灣 GT 一次、重確認 G5 覆寫（其他22 正樣本 footprint 14 < 16）。
- 本卡設計摘要記於 repo（無 vault 凍結決策卡）；未經三方共識。
- 結束：12:28 訓練停在 VE2（step 8000），12:53 推論與評分結束，EXIT=0；GPU 已釋放。

## 設計（與 P77 S42 的唯一差異）
- 凍結 P77 trainer 不變；只改 PCD 損失第 3–4 步：原「逐格 CE＋對全部格平均」改為**逐域 Tversky**，p_oil = softmax(cos/0.3)[oil]，L_d = 1 − TP/(TP + 0.3·FP + 0.7·FN)（無平滑 ε），loss = 0.5·L_GoM + 0.5·L_Taiwan，無油格的域貢獻 0。
- 其餘同 P77 S42：P76 S42 學生、P76 S43 老師、PCD_SEED 42、projection、mixed EMA 原型、λ=1 自 step 0、joint clip。Wrapper：不開 W&B、停在 VE2（step 8000）、prefetch workers 3。
- 動機：原 PCD 由背景主導（診斷 A1：臺灣背景權重 .509 vs 臺灣油 .003；repo `analysis/p77_diag_20261202/PCD_LOSS_EXPLAINED.md`，commit 4b7e2e9）。使用者選先試 Tversky、而非類別平衡平均。
- 事前判讀：大林 Δ vs D1 ≥ −.10＝未崩壞；≤ −.30＝仍崩壞。未崩壞才考慮後續；否則記錄後停止，不補 seed、不跑完整長度。

## 標籤（限制）
有界探索、單 seed、固定 VE2（非 best-by-VAL）、臺灣非盲（transductive）、G5 覆寫、無三方共識；PCD＋Tversky 為自行組合，無已知頂刊頂會先例。

## 結果（S42，step 8000，凍結算子；臺灣 pooled Oil IoU）

| 模型 | 大林 | 其他22 | 全24 | GoM macro-3 | 備註 |
|---|---|---|---|---|---|
| λ=0（D1） | .748 | .343 | .567 | .325 | 大林 R .961、pred/gt 1.25；其他22 P .526／R .497／pred/gt .95 |
| 原版 CE-PCD（P77） | .271 | .373 | .319 | .352 | 大林 R .334、pred/gt .57；其他22 P .522／R .566／pred/gt 1.08 |
| **Tversky-PCD（P81）** | **.228** | .333 | .280 | .311 | 大林 R .287、pred/gt .54；其他22 P .442／R .573／pred/gt 1.30 |

（同 seed 重跑數字；D1／P77 取自 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]。）

## 依事前讀法的判定
- 大林：Δ vs D1 = **−.520**（≤ −.30）→ **仍崩壞**；vs 原版 CE-PCD −.043，在同 seed 重跑雜訊範圍內。
- 其他22：vs D1 −.010、vs P77 −.040，皆在雜訊內；precision 降至 .442、pred/gt 升至 1.30，無增益。
- GoM：macro-3 vs D1 −.014（< .03）；未塌縮、健康。
- 依卡規定：「大林未崩」不成立 → **記錄後停止**，不補 seed、不跑完整長度。

## 機制紀錄（`tversky_trace.json`，不讀 GT）

| 階段 | 臺灣項有參與的步數 | 臺灣 TP／FP／FN | 臺灣 FP 佔分母 | GoM FP 佔分母 |
|---|---|---|---|---|
| 0–1000 | 16% | 21.9／160.3／7.2 | .76 | .42 |
| 1000–4000 | 16% | 27.4／55.1／6.0 | .63 | .31 |
| 4000–8000 | 15% | 24.5／51.4／4.8 | .63 | .29 |

- TP／FP／FN 為原型分類器在特徵層的軟計數，不是模型最後的分割輸出。
- 無臺灣油格的批次（約 84%）被跳過；已像背景的背景格幾乎退出 loss；臺灣項仍以 FP（像油的背景格被推回背景原型）為主。

## 解讀（推論，單 run）
1. **「背景主導是大林崩壞的充分解釋」被削弱（未被推翻）**：loss 端背景主導大幅降低後，大林仍崩、幅度與原版相近（.228 vs .271）。限制：僅一個 run；前期臺灣 FP 佔分母仍 .76（背景拉力未歸零）；GoM 端每步都有 Tversky 項。
2. 嫌疑轉向 P3（PCD 只約束 HR 尺度，LR context 分支共用 encoder 卻未被管到）與 P4（head 從未在臺灣上學過）；崩壞形態與原版相同（大林 recall .29、pred/gt .54）。**未證實**。
3. 其他22 沒有得到增益。

## 知識頁影響
- [[LFMDA]]：P77 段補 P81 結果；背景主導假說標為被削弱；「已有結果」表加一列；變更紀錄一行。
- [[研究問題與未解事項]]：「光學自訓練可穩定增益嗎？」列補 P81；變更紀錄一行。
- 無作廢項目：P81 不推翻既有已記錄結論，勘誤表不動（背景主導假說在 vault 知識頁原未成文，僅見 repo 診斷與本卡動機）。

## 後續（待使用者裁決，尚未開始）
- 零訓練 d2 拆解：用 `d2_decompose.py` 看 P81 在大林的 LR／HR margin 與 attention（不讀 GT、不訓練），確認是否同樣「LR 翻成背景」；若是，下一步改法應針對 LR 尺度（P3）而非 loss 類別權重。

## 相關頁面
[[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]、[[20261205_P80_路線X_3seed_Inconclusive_結果]]、[[LFMDA]]、[[研究問題與未解事項]]
