---
date: 2026-12-12
type: decision
tags: [p91, sam, dual-scale, lfmda, stage2, frozen, user-override]
---

# P91：雙尺度 SAM 接入 LFMDA Stage 2——事前凍結卡（卡 1–6）

本頁是凍結卡全文搬入（R6），數字與門檻照正本，不改寫。結果尚未產出。

## 0. 凍結資訊
- 正本：GT_expand `analysis/p91_dualscale_stage2_20261212/CARD.md`；凍結 commit `064b871`；FROZEN.sha256 `f7ec7fbfbde377bd8fa46e60722548f87d98008ed2dac50cdbdf164de9e6d966`（已與 `FROZEN.sha256` 檔核對一致）。
- 執行鏈：同資料夾 `run_p91.sh`。
- **使用者覆寫**：使用者 12-12 原話「那如果可以把他接到我們後面的給學生對答案的階段呢? 可以跑跑看嗎?」、「阿我就是想要雙尺度的SAM去跑看看」。覆寫 (1) P89 依 D-BN 對 Stage 2 的硬暫停（Card 2）；(2) P90 卡「Q2 未支持就不導入訓練」。理由：P90 只檢驗離線偽標，訓練層級效果沒有被量過。
- **主持人：Claude 單邊，未協商**（使用者未要求協商）。

## 1. 執行紀錄（凍結後追加，不屬卡內容）
- 12-12 10:48 起大尺度 SAM 快取（L）；10:52 遇全無效窗中斷，修正 `677e17b` 後 10:53 接續。
- 10:58–11:42 smoke（S42，40 步），EXIT=0，與快取同 GPU、無鎖。
- 11:53 啟動 `run_p91.sh`：先等 GPU 鎖（由大尺度 SAM 快取持有，預計約 14:30 釋放），之後依序 S42 Stage 2 → S44 Stage 2 → 臺灣預測 → 計分（臺灣 GT 只讀一次）。

---

## 以下為 CARD.md 全文

# P91 雙尺度 SAM 接入 LFMDA Stage 2（P87 流程只換 LRH 為 P90 方法 A）— 九步驟卡 1–6

- 實驗編號：P91；凍結日期：2026-12-12；事後補寫：否；取代哪張卡：無
- 主持：Claude（單邊；使用者未要求協商）
- 程式：`p91_sam_L.py`（`3104edc`、全無效窗修正 `677e17b`）、`p91_stage2.py`、`p91_eval.py`、`run_p91.sh`（凍結 commit 見 git log）
- **使用者覆寫（2026-12-12）**：
  - 使用者原話：「那如果可以把他接到我們後面的給學生對答案的階段呢? 可以跑跑看嗎?」、「阿我就是想要雙尺度的SAM去跑看看」。
  - 本卡覆寫兩件事：
    - P89 依 D-BN 閘硬暫停 Card 2（Stage 2 訓練）。
    - P90 卡「Q2 未支持 → 本卡不導入雙尺度到訓練」。
  - 理由：P90 只檢驗離線偽標，訓練層級的效果沒有被量過。

## 1. Objective

讓 LFMDA Stage 2 的目標域偽標更可靠，使自訓練不再拉低臺灣「其他 22 張」。

## 2. Problem

- P87 的 Stage 2 用未拉伸 1024 單尺度 SAM 做 LRH。step 6000 學生的其他 22 從交接點 .366／.392 掉到 .158／.250（S42／S44），GoM macro-3 也下降。
- P89 顯示，未拉伸 1024 的 SAM 區域很粗：GoM 中小 crop 63% 只有單一區域。
- P90 離線結果（GoM E 集合）：
  - 雙尺度 A 比 LRH(.95) 單尺度高 +.013～+.035，CI 全正。
  - 但比不用 LRH 低 −.005，CI 上界 +.002，Q2 否定。
- 所以雙尺度 A 對**訓練**的影響未知。

## 3. Research Question

在 P87 Stage 2 流程中，只把 SAM LRH 從「未拉伸 1024 單尺度」換成「共用拉伸 1024＋256 兩尺度一致才改（P90 方法 A）」。這樣做之後，step 6000 學生在臺灣其他 22 的 pooled Oil IoU 是否高於 P87？

**已否定路線檢查（R6-1）**：是。
- 現況檔③ 23：P89 判定本管線原版 SAM AMG 路線關閉。
- P90 補充：雙尺度在離線偽標上也不優於不用 LRH。
- 這次的結構性改變是新表徵：共用拉伸輻射，加上 256 尺度一致性過濾。這也是雙尺度第一次在**訓練層級**檢驗。
- 依使用者覆寫開跑。

## 4. Hypothesis

Claude 預期**無決定性差異**（落在「否定」或「不可判定」），理由：
- P87 `steps.jsonl` 顯示，LRH 只在 690／696 步（11.5%）改標，擦掉選出油的 6.0%，補油 6.8 萬／3.5 萬 px。
- 雙尺度更保守，所以偽標差異只限於這一小部分。
- P87 其他 22 的下降（−.21／−.14）遠大於 LRH 能解釋的量。

正向可能：擦油減少，使臺灣 recall 略為回升。

## 5. Method

- **P91_S42／P91_S44**：
  - 起點：P87 同 seed 的 Stage 1 交接點 `P87_S{seed}/stage1/best_bundle.pt`。
  - 程式：`p91_stage2.py` 包裝 P87 `stage2_train.py`，程式路徑不變，只在每步的 LRH 那一行把 `FF.lrh_valid` 換成方法 A。
  - 參數與 P87 相同：`train --mode train --allow-train --seed S --bundle … --regions <P91 L 快取> --out … --val-at-start --teacher-val`；steps 6000、switch 3000、warmup 1500；不用 `--sdpa-math`（P87 也沒有）。
  - **L**：共用拉伸 1024 SAM1 區域（`p91_sam_L.py`，P87 兩 seed plan 聯集 3,789 窗）。由 P87 loader 依視圖裁切並做 D4。
  - **S**：該視圖 256 HR crop 的 SAM1 區域。從同一張共用拉伸 1024 圖以原始方向切出，SAM 後做同一個 D4。只在 L 提議改標的視圖上即時產生。
  - **A**：`where(y_L ≠ sel 且 y_S = y_L, y_L, sel)`。CPU 測試確認與 P90 方法 A 在 118 個真實視圖逐位一致，D4 幾何 392 例一致。
  - SAM1 ViT-H、P87 AMG 設定、MIN_AREA 1024，兩尺度相同。
- **對照組與 estimand（R6-2）**：
  - 對照組：`P87_S42_S2_step6000_student`、`P87_S44_S2_step6000_student`，即 P87 已存的臺灣預測，用同一個 scorer 重新計分，必須與 P87 紀錄值相同。
  - 主指標：臺灣 Oil IoU。`_kind`：recon（ROI 全景預測，算子 = P87 `EP.OP`）。
  - 聚合：每個 run 內像素加總，分「大林 2 張」與「其他 22 張」，同 seed 配對算 Δ = P91 − P87，再跨兩 seed 平均。
  - GoM：VAL macro-3，取 `val_history.csv` step 6000。
- **兩組間的不同**：LRH 的區域與合併規則。這其實包含兩個成分，無法分開歸因：
  - 輻射拉伸；
  - 加入 256 小尺度。
  - 此外，P87 的 Flash 注意力不逐位元可重現（P89 D-DET：300 步兩次 student hash 不同），所以 run 間非決定性也是差異來源之一。
- **評估**：
  - 兩 seed 都訓練完，並對 step 6000 學生與老師做完臺灣預測後，才一次讀臺灣 GT 計分。
  - 九項指標照 `templates/result_reporting.md`。

## 6. Expected Evidence（數字門檻，R6-3）

以 Δ_s 表示 seed s 的其他 22 pooled Oil IoU 差（P91 − P87），Δ̄ = (Δ_42 + Δ_44)/2，se = |Δ_42 − Δ_44|/2。

- **支持**：以下全部成立。
  - Δ_42 > 0 且 Δ_44 > 0；
  - Δ̄ ≥ +.03 且 Δ̄ > 2·se；
  - 大林平均 Δ ≥ −.05；
  - GoM macro-3 平均 Δ ≥ −.03。
- **否定（無實務改善）**：Δ̄ + 2·se < +.03，包含變差。
- **不可判定**：其餘情形，逐項列出未達原因。

描述（不參與判定）：
- P91 相對自身交接點的 P87 judge，含 support／negative／undetermined 與塌縮旗標。
- 老師的結果。
- 每步機制，與 P87 `steps.jsonl` 對照：L 提議改標的視圖數、小尺度 SAM 呼叫數與秒數、A 保留的像素、單 L 與 A 的轉移矩陣、偽油量。

中止與預算：
- 非有限 loss 崩潰：記錄，不重跑（除非是程式錯誤）。
- 程式錯誤：修正後從 `ckpt_latest` resume，並記錄。
- 預算：
  - L 快取約 3.3 h，10:48 起跑，與 smoke 共用 GPU 時較慢。
  - 每 seed Stage 2：P87 實測 2.5 h，加上小尺度 SAM。
  - smoke（S42，40 步，`--warmup 10`，與 L 快取同 GPU、無鎖；commit `b58e2ea`；EXIT=0）：
    - 小尺度 SAM 40 步觸發 5 次，每次 8.9 s（共用 GPU 時量測）。
    - 外推 6000 步約 750–1,000 次 × 5–9 s，約 1–2.5 h。
    - 每 seed 約 4–5 h；正式鏈合計（含預測）約 10–12 h。
    - GPU 記憶體峰值 15.8 GiB。
  - smoke 的一致性：40 步的 source／target 列與 P87 S42 逐步相同；選標數在 step 0–1 相同，step 2 起因 smoke 暖身不同而分歧（預期）；5 次小尺度幾何檢查皆通過。

