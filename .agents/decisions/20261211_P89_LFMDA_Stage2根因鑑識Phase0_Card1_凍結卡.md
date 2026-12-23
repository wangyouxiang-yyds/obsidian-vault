---
date: 2026-12-11
type: decision
tags: [p89, lfmda, stage2, rootcause, phase0, frozen, agy]
---

# P89 LFMDA Stage 2 根因鑑識 Phase 0（Card 1）：凍結卡

> 本頁全文照錄 repo 正本 CARD.md（不改寫判準數字）；第 7–9 步結案時寫入結果卡，不回頭改本卡。
> - 正本：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/p89_stage2_rootcause_phase0_20261211/CARD.md`
> - GT_expand commit：`60101ca`；CARD.md SHA256：`c49f19990464def7c9286b11f486606f349d612442ca3b6b643a0cd82b7bd31f`（照錄時已核對一致）。
> - 來源設計：agy × Claude 雙邊 v5（`/root/.gemini/antigravity/brain/93d6ffcf-770f-4f52-803b-9c3abf31ffbf/lfmda_stage2_rootcause_design_v5.md`），使用者指定雙邊，非三方共識。
> - 使用者 12-11 決定：只做 Card 1；GPU 全部授權（含 D-DET 4×300 步 smoke 訓練）；主持方補上的預設值經使用者確認後凍結（「就開始跑吧」）。
> - 執行順序：D-CAL → D-SAM-RAD-SCALE → D-SAM-OP → D-BN → D-LOSS-GRAD → D-DET；預估約 3.5 GPU-h；產物 `/home/alanyh/oil_dataset/new/_p89_stage2_rootcause_phase0_20261211/`。

---

# P89 — LFMDA Stage 2 根因鑑識 Phase 0（Card 1）九步驟卡（凍結 v1，2026-12-11，使用者「就開始跑吧」）

- 來源設計：agy × Claude 雙邊 v5（`/root/.gemini/antigravity/brain/93d6ffcf-770f-4f52-803b-9c3abf31ffbf/lfmda_stage2_rootcause_design_v5.md`），使用者指定雙邊，**非三方共識**。
- 使用者 12-11：只做 Card 1；GPU 全部授權（含 D-DET smoke 訓練）；v5 未寫死的細節由主持方補預設值，凍結前給使用者看。
- 本卡以下標 **〔補〕** 的地方，是主持方補上、v5 沒寫死的值。
- 事後補寫：否。取代哪張卡：無。Card 2（8 個訓練 run）不在本卡，等本卡結案後另立新卡。

## 1. Objective

找出 P87 Stage 2（S42、S44 兩 seed 皆否定）讓其他 22 張 recall 塌縮的原因，並決定 Card 2 該修哪些元件。

## 2. Problem

P87 Stage 2 同時改了軟標、LRH、作者 CE、師生同更新，無法歸因到單一元件；直接開 8 個消融 run 太貴。這張卡先用零訓練鑑識，排除或確認各候選原因。

## 3. Research Question

1. 塌縮是「操作點／先驗位移」（換門檻就救得回來），還是表徵被破壞（D-CAL）？
2. SAM 的輸入輻射或尺度改了之後，區域品質能不能過關（D-SAM-RAD-SCALE）？
3. 不改區域、只改 LRH 的操作方式（percent、先整窗再裁、保護油），能不能不劣於不用 LRH（D-SAM-OP）？
4. 端點模型的 BN 統計是否異常（D-BN）？
5. CE 對油 logit 的背景推力是否遠大於 Tversky（D-LOSS-GRAD）？
6. `--sdpa-math` 能否讓 Stage 2 逐位元可重現，且代價可接受（D-DET）？

**已否定路線檢查**：SAM 原版 AMG 在 P39、P42/P43、12-03 GoM 離線檢查皆未顯示有用。本卡的結構性改變是輻射（拉伸、固定增益）、尺度（直接用 256）與假彩色波段，而且是零訓練鑑識，不是再調一次。

## 4. Hypothesis

- D-CAL：預期落在 1 或 2（v5 硬事實 4：precision 守住、只有 recall 腰斬，像操作點位移；但 r1 跟著崩，可能已有表徵損傷）。
- SAM：預期 Stage-1 六格都不過閘（瓶頸在輸入）。
- LRH 操作子：預期保護型最可能不劣於 sel。
- D-BN：預期乾淨。
- 損失：預期 CE/Tversky ≥ 5×。
- D-DET：預期 MATH 可重現。

## 5. Method

### 共通

- **seed**：S42、S44 都做。只做 S42 的項目另外寫明。
- **GoM VAL30**：`rois_val.csv`，30 景（大、中、小各 10）。thin8 依 `_p76_v3plus_p71_20261129/lists/thin8.json`。
- **GoM 推論算子**〔補〕：用 Stage 2 監看 GoM VAL 的同一套（`H.predict_scene`，不做 TTA、開 AMP、batch 32）。
  - 理由：實測每個模型 6.8 分鐘；若用臺灣的 TTA＋FP32，每個模型約 30 分鐘以上，8 個模型超出預算。
  - 檢核：交接學生 GoM macro-3 須重現 val_history step 0 的 .372，差距 < .005。
- **臺灣**：只用 P87 已封存的 `prob_oil`（TTA、FP32），不重新推論。臺灣 GT 只在 D-CAL 讀，P87 已結案。
- **算子不一致**：GoM 與臺灣的推論算子不同，列為限制。
- **bootstrap**：逐景配對 10,000 次，seed 20261211，取 2.5／97.5 百分位。
- **臺灣分組**：大林 2 張只報兩景的值，不做 CI；其他 22 張做 bootstrap。

### ① D-CAL（GPU：8 個模型 GoM 推論；臺灣用 CPU）

- **模型**：每個 seed 4 個角色——交接學生（`stage1/best_student.pt`）、端點學生（`stage2/student_step6000.pt`）、交接老師（`stage1/best_bundle.pt` 的 teacher）、端點老師（`stage2/teacher_step6000.pt`）。載入方式沿用 `eval_p87.build`。
- **存檔**：逐景存 `prob_oil` float16、valid、union、origin、pred（npz 壓縮）。交接老師的 GoM 機率圖，就是 ②③ 的 GoM 軟標。
- **主指標**：逐景 oil PR-AUC。
  - 定義〔補〕：average precision，在計分像素（valid ∩ union）上以 float16 的相異機率值為門檻精確計算。
  - Δ = 端點 − 交接（學生對學生、老師對老師），對 GoM 30 景與臺灣其他 22 景做 bootstrap 95% CI。
- **δ 定義**〔補〕：加在油 logit 上的位移。判為油的條件是 logit(p) + δ > 0，等價於門檻 p > σ(−δ)。
  - 格點：δ ∈ {−6, −5.75, …, +6}，共 49 點。
  - 檢核：δ = 0 須重現 argmax pred，差異像素 < 0.01%。
- **留一（LOSO）**：每次留一景，在其餘 29 景上選使 macro-3 最大的 δ，套到留下的那一景。30 景各自的 confusion 合併後算 macro-3，稱為「LOSO-δ macro-3」。
- **δ\***：以全 30 景選出單一 δ\*，對每個模型各選一次，只套一次到該模型的臺灣 `prob_oil`。分別報大林與其他 22 的 pooled IoU、P、R。
- **δ\*_scene**：每景使 IoU 最大的 δ。同分取 |δ| 最小者；全格點 IoU 都是 0 的景排除並列出。
  - 分離度〔補〕：S = 其他 22 的 δ\*_scene 中位數 − 大林兩景 δ\*_scene 平均。
  - 「新增顯著分離」定義為 S_端點 − S_交接 ≥ 1.0 logit。
- **判讀**：對象是學生（交接 vs 端點），老師只作描述。每個 seed 各自判；兩 seed 不一致時取較嚴重者（1 最嚴重）並揭露。四格互斥，優先序 1 > 2 > 3 > 4，比較基準一律是同一 seed 交接學生的 LOSO-δ 或 δ\* 值〔補〕。
  1. **表徵／BN 實質破壞**，符合任一：
     - GoM ΔPR-AUC 的 95% CI 上界 < −.05，且點估計 ≤ −.08。
     - 端點 LOSO-δ macro-3 ≤ .250。
  2. **選擇性壓抑非大林**：未觸發 1，且下列皆成立：
     - 端點 LOSO-δ macro-3 ≥ 交接 LOSO-δ macro-3 − .03。
     - 臺灣其他 22 在 δ\* 下的 IoU < 交接（在其自己的 δ\* 下）− .03。
     - 有新增顯著分離。
  3. **全局先驗位移**：未觸發 1、2，且下列皆成立：
     - 兩 seed 的 GoM ΔPR-AUC 95% CI 都涵蓋 0。
     - GoM 與臺灣其他 22 都救回（≥ 交接 − .03）。
     - 沒有新增分離。
     - 此結果僅代表 Stage 2 中性至有害且被先驗位移掩蓋，**不代表 Stage 2 有效**。
  4. **不可判定**：其餘情況，逐項列出未達的原因。

### ② D-SAM-RAD-SCALE（GPU；固定 percent = .95；後處理固定為現行：不按面積排序、MIN_AREA = 1024、後畫蓋前）

- **窗**〔補〕：
  - 在 GoM VAL ROI 內以間距 256 取 1024 窗；候選須完全在 valid ∩ union 內，且 49 個 256 位移（間距 128）中至少一塊有 ≥ 16 個 GT 油像素。
  - 四層各抽 30 窗，seed 20261211：大、中、小（皆不含 thin8 景）與 thin8。每景最多 ⌈30／該層景數⌉ 窗，超過 30 窗就隨機刪到 30，不足就照實報。
  - 抽樣用到了 GT，所以數字只用於比較組別，不是整景成績。
- **評估 crop**〔補〕：每窗從 GT 油 ≥ 16 px 的位移中隨機取 2 塊，共約 240 塊。六格都在同一批 crop 上評估。另外對 1024 尺度的格子報 49 位移全取的單區比例（描述）。
- **六格** = 輻射 {未拉伸、逐窗 2–98% 拉伸、固定水體增益} × 尺度 {1024 跑 SAM 再裁 256、直接用 256 跑 SAM}。
  - 未拉伸：現行 `FF.sam_rgb`，offset 1000。
  - 逐窗拉伸：在送進 SAM 的那張圖（1024 窗或 256 crop）的 valid 像素上，各通道取 p2／p98 線性映到 0–255。
  - 固定水體增益〔補〕：在全部 120 個 GoM 窗的 valid 像素上，各通道合併算一次 p2／p98，所有窗用同一組常數。不看 GT，臺灣描述也沿用這組常數。
- **Stage-2（條件式）**：只有六格全未過閘才做。取 LOSO 選出的最佳輻射 × 尺度，加測假彩色 (B11, B8A, B02) 與 (B12, B11, B04)。
- **SAM 區域指標（每格）**：
  - 單區 crop 比例：crop 內 id > 0 的相異區域數 ≤ 1 的比例。
  - GT 油輪廓召回〔補〕：GT 油的內邊界像素（4 鄰有非油）中，距離區域邊界 ≤ 2 px 的比例。區域邊界指 4 鄰的區域 id 不同處，含與 0 的交界。
- **偽標指標**：
  - sel = `FF.pseudo_select`（.8, .6），套在交接老師 GoM 軟標的 crop 上（[p, 1−p] 兩通道），逐 crop 門檻。
  - 不做 `refine_soft`（v5 硬事實 1：位移約 7.5e-4）。
  - pseudo = `FF.lrh_valid`(sel, 區域 crop, .95)。ignore 算作非油。
  - 在中、小、thin8 三層合併的 crop 上算 pooled Oil IoU、R。兩個 seed 的交接老師各做一次。
- **LOSO 選格**〔補〕：每次留一景，以其餘景的中小／thin8 pseudo IoU 選出最佳格，套到留下的景；把各留出景合併後算三個閘門。
- **支持（准入 Card 2）**：LOSO 選出的變體三條全過，且兩 seed 都過：
  1. 單區 crop 比例 < 25%。
  2. GT 油輪廓召回比基線格（未拉伸 × 1024）高 ≥ +.10。
  3. 中小／thin8 的 pseudo IoU 與 R 都 ≥ sel。
- **否定**：Stage-1 與條件式 Stage-2 都未過 → 永久關閉本管線的原版 SAM AMG 路線。
- **臺灣描述**（不讀 GT）〔補〕：每景 1 窗，從 P87 S42 plan 隨機取，seed 20261211；每窗 1 塊 256。只報各格的區域數分布與單區比例。

### ③ D-SAM-OP（CPU；用 ① 的軟標與 ② 的基線區域圖）

- **crop**：120 窗 × 49 位移全取；計分範圍是中小／thin8 層；S42、S44 都做。
- **三種操作**：
  - (a) percent ∈ {.95, .99, .995, .999}。
  - (b) A2a：在 1024 整窗上做 sel 與 LRH(.95)，再裁 256。
  - (c) 保護型：LRH(.95) 後，凡是 sel 為油、結果被改成背景的像素，改成 IGNORE。
- **清零率**：sel 有油的 crop 中，pseudo 油為 0 的比例。
- **閘門**，兩 seed 都要成立：
  - pseudo Oil IoU **嚴格大於**同批 crop 的 sel，且 R ≥ sel。
  - (a) 另須清零率相對 .95 下降 ≥ 60%，並回報最佳 percent 是否落在格點內部；若落在 .999 端點、又沒有嚴格 > sel，判為無可救空間。

### ④ D-BN（GPU）

- **模型**：端點學生、端點老師 × 2 seed。
- **BN 重估**〔補〕：
  - 所有 BN 層重設統計並設 momentum = None（累計平均），只有 BN 用 train 模式，在 no_grad 下前向 200 個 source batch（每 batch 4 對，AMP 照訓練）。
  - batch 取自 Stage 2 source 串流第 6000 步之後的位置（`SourceStream(seed)`，位置 src_start + 24,000 起）。
  - 之後用 ① 的 GoM 算子算 macro-3 與 pred/gt，和 ① 的 eval-BN 值比較。
- **掃描**〔補〕：
  - 各 BN 層逐通道 (var_端點 + 1e-5)／(var_交接 + 1e-5) 的最大值。
  - 前 20 個 source batch 在 eval 模式下的 fused 油減背景 margin：分位數 0.1／50／99.9 與最大絕對值，端點與交接各算一次。
- **硬暫停閘**，任一成立就暫停 Card 2：
  - 重估後 macro-3 − eval-BN macro-3 ≥ +.05（任一模型）。
  - 逐通道比值 > 10×。
  - margin 出現非有限值，或端點的最大絕對值 > 交接的 10 倍。

### ⑤ D-LOSS-GRAD＋D-REFINE（GPU；S42、S44）

- **重播**：固定 step-0 權重（交接學生、交接老師、交接原型），step 0, 10, …, 5990 共 600 步，用 `StepData` 原 batch。全部用 r0 軟標，與 Card 2 固定 r0 一致。偽標照 `train_step` 算：refine → select → LRH。
- **兩種損失**：
  - CE：0.5[`ce_mean_all`(out1) + `ce_mean_all`(out2)]。
  - Tversky：0.5[SoftTversky(.3, .7, smooth 1, batch 加總)(out1) + 同式(out2)]。
  - target 端：out1 = fused 裁到該 256，out2 = detail，前向時 BN 凍結。source 端：fused 1024 與 detail 256，train 模式。
- **投影**〔補〕：對送進損失的 logit 求梯度 g，逐像素 u = ½(g_oil − g_bg)；梯度下降時 u > 0 代表把油 margin 往背景推。
  - 「負油梯度幅度」= Σ_步 Σ_像素 max(u, 0)。
  - 主比值 R = CE 的負油梯度幅度 ÷ Tversky 的負油梯度幅度，取 SB = 4 真實重播的 source＋target 合計。
  - 另報 target 單獨、source 單獨，以及標明為合成的 SB = 16：連續 4 個重播步的 source 合成一個 batch。
- **判定**：兩 seed 的 R 都 ≥ 5 → 支持 B1/B2；兩 seed 都 < 2 → 否定；其他 → 不可判定。
- **D-REFINE（描述）**：|soft_r − soft| 的分布，以及 refine 前後 sel 標籤不同的像素比例。

### ⑥ D-DET（GPU；S42；smoke 訓練）

- **執行**：P87 凍結的 `stage2_train.py train --mode smoke --steps 300 --val-scenes 1`，Flash 跑 2 次、`--sdpa-math` 跑 2 次，依序執行。
- **重用 r0**〔補〕：用一支 wrapper，把 `soft_labels.generate` 換成「複製 P87_S42/stage2/soft_r0，並以 `load_manifest` 驗證 teacher hash」。訓練程式本身不改。
- **比對**：各次 step 300 時 `ckpt_latest.pt` 的 `hashes.student` 與 `hashes.teacher`。
- **解鎖 `--sdpa-math` 的條件**：
  - 兩次 MATH 的兩個 hash 都逐位元相同。
  - MATH 平均 it/s 換算的牆鐘時間 ≤ Flash 的 1.5 倍。
- Flash 兩次是否相同只作描述，不外推到 6000 步。

### 對照與 estimand

- 對照：D-CAL 是端點 vs 交接；SAM 是基線格 vs 變體；LRH 操作是 sel vs 各操作；D-BN 是 eval-BN vs 重估；損失是 CE vs Tversky；D-DET 是 MATH vs MATH。
- 聚合：GoM 以逐景 confusion 合併後算 macro-3；PR-AUC 取逐景平均；臺灣分大林與其他 22 各自 pooled。

## 6. Expected Evidence（門檻見第 5 步各項，全部事前寫死）

- 各項的支持、否定、不可判定門檻如上，不再事後調整。
- **Card 2 准入**：D-BN 未觸發暫停，且 D-CAL 已出判讀。SAM 變體與 LRH 操作只有過閘的才併入 Card 2 的 A_best。

## 預算〔補，實測估計〕

| 項目 | 估計 |
|---|---:|
| D-CAL：8 個模型 × 6.8 分鐘 | 約 0.95 GPU-h |
| D-SAM：約 1,224 次 SAM × 3 秒；條件式波段另加約 0.3 | 約 1.0 GPU-h |
| D-BN | 約 0.5 GPU-h |
| D-LOSS-GRAD | 約 0.25 GPU-h |
| D-DET | 約 0.8 GPU-h |
| **合計** | **約 3.5 GPU-h**（v5 估 2.5） |

暫存約 7 GB，放在 W_new `_p89_stage2_rootcause_phase0_20261211/`。

## 限制（事前）

- GoM 與臺灣的推論算子不同。
- GoM 窗的抽樣用到 GT。
- 臺灣為非盲、重複使用的 transductive 測試集。
- 只有兩個 seed。
- refine 在 ② 中省略。
- D-DET 只測 300 步。

## 執行紀錄（不改凍結內容）

- 2026-12-12：已結案，結果見 [[20261212_P89_LFMDA_Stage2根因鑑識Phase0_Card1_結果]]（六項判定；Card 2 依 D-BN 硬暫停閘暫停，待使用者決定）。
