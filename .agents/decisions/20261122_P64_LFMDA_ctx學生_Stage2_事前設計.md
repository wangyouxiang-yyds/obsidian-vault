---
date: 2026-11-22
type: decision
tags: [p64, lfmda, stage2, sam-lrh, self-training, local-context, consensus, draft]
validity: current
---

# P64 LFMDA Stage 2：ctx 學生的自訓練＋SAM LRH 事前設計與 Claude×Codex 共識紀錄

**狀態：DRAFT（設計與讀碼層級已收斂），尚未凍結、未開跑。** repo 正本 `analysis/p64_lfmda_ctx_student_20261122/CARD_S2.md`，程式 commit f8628ba，本地、未 push。**GPU preflight 與 smoke 尚未執行**，等 Stage 1 完成、通過後才凍結；Stage 2 launch 與臺灣 GT 評分都需使用者另行確認。**沒有任何 Stage 2 或 P64 成效數字，臺灣 GT 未開。** 以下卡片內文照 repo 原文，數字不改寫；凍結後才另立 wiki/experiments 卡。Stage 1 紀錄見 [[.agents/decisions/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]（Stage 1 於 2026-11-22 17:43:30 啟動，預計 11-23 上午 9 點左右完成；本檔不改 Stage 1 凍結卡）。

## 使用者指示
多階段方法「每一個步驟就都先走過一次」；順序 Stage 1 → Stage 2 → 最後一次評分兩階段。5 回合檢查點時使用者裁決：「那就繼續吧 再審依倫」（原文照錄）。
方法版本：作者官方腳本 `runs/lfmda/*.sh` 使用的 `tools/train_ssl_lfmda.py --sam-refine --percent 0.95`，Stage 2 不算 PCD loss。

## 共識紀錄
主持 Claude Code（Opus 5.5，claude-opus-5-5）；對手 Codex CLI 0.171.0，requested／actual gpt-6-sol、reasoning high，session `01a20253-52df-79e3-ae17-7799ac959070`（沿用 Stage 1 同一 session）。逐輪檔：repo `analysis/p64_lfmda_ctx_student_20261122/consensus/s2_r*`。
- **R1 盲提案**（Codex）：K2／K4 × A／B／C 共 6 run，A−B 為主要比較，沿用 P49 老師機率、2,500 窗子集與 SAM 區域。
- **R2**：Claude 查證官方腳本不算 PCD loss；調整原型 source 更新改用含油窗串流（只過老師）、作者 CE、VAL 每 2,000 步、判讀規則。Codex ACCEPT，要求卡片明示 A−B 是含該原型更新政策的整包估計量。
- **R3 實作審查 REVISE**，3 個 blocking：評分前未鎖定 10 組預測；G3 用靜態原型；preflight 快照未鎖原型。
- **R4 REVISE**，2 個 blocking：評分重試未綁定輸入指紋；快照未鎖 config 與清單。
- **R5 REVISE**，2 個 blocking：指紋漏 `p44_common.py`；快照漏實際載入的資料流、loss 與作者模組。已達 5 回合檢查點，回報使用者，使用者決定續審。
- **R6**：**Codex ACCEPT、BLOCKING []、CONFIDENCE MEDIUM**（只限設計與讀碼層級）。Claude 立場同為 ACCEPT、BLOCKING []，RESTATE：Codex 最強反對是評分與訓練實際依賴若未鎖定，配對與一次開 GT 的保證就不成立；已納入指紋與快照，實際 GPU 路徑仍待 gate 驗證。
- **少數意見**：無未解分歧。**殘餘風險**：偽標籤經 selection 與 LRH 後由背景主導，或 SAM 把錯誤擴大；A−B 無法拆解單一元件。
- **後續驗證點**：G1–G5、六組 smoke、`skipped_updates`、selected→LRH 類別轉換、全 ignore 批次比例。

## 卡片內文（repo CARD_S2.md，DRAFT）

狀態:**DRAFT(設計與讀碼層級已收斂)**。Claude×Codex 六輪:R1 盲提案、R2 設計 ACCEPT、R3–R5 實作 REVISE、**R6 ACCEPT、BLOCKING []**(程式 commit f8628ba)。**GPU preflight 與 smoke 尚未執行**,通過後才凍結。Stage 2 launch 與臺灣 GT 評分都須使用者另行確認。
使用者(2026-11-22):多階段方法「每一個步驟就都先走過一次」;同意順序 Stage 1 → Stage 2 → 最後一次評分 Stage 1 與 Stage 2。
前一階段:`CARD.md`(Stage 1)。共識紀錄:`consensus/s2_*`(Codex session `01a20253-52df-79e3-ae17-7799ac959070`)。

## 1. Objective
走完 LFMDA 第二階段,判斷「Stage 2 整包」在 K2、K4 學生上,相對只用 source 延續訓練的增量是否值得獨立驗證。

## 2. Problem
Stage 1 只做 PCD。作者完整流程還有 target 自訓練、原型 label refine、pseudo selection 與 SAM LRH,尚未接到有 context 的學生。

## 3. Research Question
從同一個 Stage 1 PCD final 出發,加入 Stage 2 target 流程(A)相對只延續 source 訓練(B),final 在臺灣的 pooled OilIoU 如何變化?

## 4. Hypothesis
老師偽標籤經 refine、selection、LRH 後可改善 target 表現。主要風險:偽標籤由背景主導,或 SAM 區域把錯誤擴大,固定且只看 local 的老師無法用 context 修正。

## 5. Method
**方法版本**:作者官方腳本 `runs/lfmda/*.sh` 使用的 `tools/train_ssl_lfmda.py --sam-refine --percent 0.95`(與 P39/P42/P49 相同),**Stage 2 不算 PCD loss**,不使用 Stage 1 的投影層。老師維持固定 H1′ S43,所以作者兩次偽標籤重生成相同,只用一份。

**Run(K2、K4 各三組,S42,共 6 run,依序)**

| 組 | Stage 1 起點 | 後續 6,000 步 |
|---|---|---|
| A 完整 Stage 2 | PCD final | source + target 流程 |
| B 配對延續 | 同一 PCD final | 只有 source |
| C 對照延續 | CTRL final | 只有 source |

**共同**:ctx v6 GoM TRAIN 自然比例主串流,從 Stage 1 之後的位置 640,000 接續,三組窗序與增強相同;source loss `T(main)+.4·(T(aux_l)+T_soft(aux_c))/2`;新 AdamW(encoder 5e-6、heads 5e-5、wd 1e-3);作者 warmup 1,500 步 + poly 6,300、power .9;AMP、clip 1.0;取 6,000 步 final;GoM VAL 每 2,000 步只作監控。

**A 組多出**:
- target:P49 的 2,500 窗子集(老師機率選 1,000 候選正窗 + 1,500 其他窗)、老師 TTA 機率與 SAM 區域,batch 4;local、context、機率、SAM、有效遮罩同一組翻轉。
- 偽標籤:老師 16×16 特徵 + Stage 1 PCD 原型 `label_refine(all, temp 2)` → `pseudo_selection(.8, .6)` → LRH .95 → 無效像素 ignore。
- 原型:每步一次 source EMA、一次 target EMA(.99)。**source 更新改用 4 窗 v6 TRAIN 含油窗**(接續位置 160,000,只過老師,不進學生、無 loss),取代作者的整個 source batch,因為自然比例主串流只有 29% 的步看得到油格。
- target loss:作者 `CrossEntropy`(ignore 像素計入分母)只作用在 main 輸出,權重 1.0;全 ignore 批次不反傳並計數。target forward 的 BN 用 eval,不更新 buffer,不消耗主 RNG。

**估計量**:A−B =「Stage 2 整包(含其原型更新政策)」的增量,不能歸因單一元件。A−C = 從 Stage 1 到 Stage 2 的累積差。B−C = Stage 1 差異延續後的情況。

**資料隔離**:沿 Stage 1 卡。學生不訓練 GoM VAL;老師曾訓練 25/30、選模 3/30,GoM VAL 只作負向護欄。

## 6. Expected Evidence(事前固定)
主要比較 = **A−B**,final checkpoint 在臺灣的 pooled OilIoU(test operator:stride 128、TTA),報大林 2 張 / 其他 22 張 / All24,標 transductive、GT bbox ROI。A−C、B−C 只描述。Stage 1 的 4 個與 Stage 2 的 6 個 checkpoint 都先完成預測;`evaluate_s2.py score` 在讀第一張臺灣 mask 前核對全部 10 組的 run 有效性、Stage 1→2 血緣、檔案 SHA、24 景集合與陣列格式,同一次評分算完兩階段(Stage 1 沿用其凍結分類函式),結果目錄整包發布。首次讀 GT 前把 10 組預測、checkpoint、推論設定、VAL 護欄值、評分程式與臺灣輸入的指紋寫入 `score_fingerprint.json`;中斷後只有指紋完全相同才能重算,否則拒絕再讀 GT。每次讀 GT 的評分都寫入 `score_attempts.jsonl`。不從 10 個模型挑最高者。

## 7. 判讀(`evaluate_s2.py`,每個 K 依序)
1. 執行無效(未完成 6,000 步、SHA 或輸入釘選不符、權重/BN/原型非有限、AMP 跳過更新 > 15 次)→ 不判讀、不開 GT。
2. B collapse(GoM VAL final recall ≤ .01 或 pred/gt ≤ .01)→ 不可判定。
3. A collapse,或 ΔAll24 ≤ −.03 → 負向。
4. ΔAll24 ≥ +.03、Δ其他22 ≥ 0、GoM VAL macro-3 Δ > −.05 → 正向。
5. 其餘 → 不可判定。

整體:K2、K4 都正向 =「值得獨立重複驗證」;都負向 =「pilot 負向」;其餘 =「異質/不可判定」。不挑倍率,正向不等於確認。Stage 1 仍用自己凍結的判準。Stage 2 只以 Stage 1 **執行有效**為前提,不看其成效。

## 8. 開跑前 gate
**CPU(`test_s2_cpu.py`,已通過,無 GPU、無臺灣 GT)**:LRH 與 P39 及逐區定義相同(50 組);LRH 會填回 ignore 像素,故最後重新遮罩;selection、CE ignore 分母與全 ignore、LR 排程手算 fixture;主串流從 640,000 無縫接續;機率與 SAM 的翻轉對齊;判讀規則 fixture。

**GPU(`preflight_s2.py`,待 Stage 1 完成、GPU 空出)**:
- G1 Stage 1 四個 run 有效、final 與原型 SHA/有限性、臺灣與 P49 快取釘選全檔核對。
- G2 P49 老師 TTA 機率在 64 窗重算,最大絕對差 ≤ .01。
- G3 正式 target 流程在固定 512 位置,**按正式順序逐批更新原型**(含油 source 一次、target 一次,不更新學生):≥ 32 窗、≥ 4 景有 LRH 後偽油,全 ignore 批次 ≤ 10%;記錄選取量、ignore→油與場景集中度。未過即停,不調門檻。
- G4 含油 source 串流的 k=1 讀取與 K2/K4 讀取的老師輸入、標籤相同;≥ 90% 的步有油格。
- G5 取正式串流第一個有監督像素的批次,單步不更新權重:每步恰好 2 次原型更新、BN/RNG/train flag 不變、老師不變且無梯度、target loss 對融合層 local 與 context 半邊梯度有限且非零、無效像素為 ignore。
- 快照:preflight 記錄 P64 程式、實際載入的資料流/模型/loss 模組(`ctx_common`、`train_ctx`、`p44_common`、`p44_roi`、`train_p44`、`deeplab_adapter`)與作者 `alignment`、`pseudo_generation`、`balance`、Stage 1 final 與原型、K2/K4 config、source/VAL 清單、輸入釘選的 SHA;正式訓練與評分開始時必須與快照完全一致,否則拒跑。

之後做 6 組短 smoke,修正成本估計。

## 9. 成本
暫估 A 約 0.9 小時、B 與 C 各約 0.55 小時,加 6 份臺灣預測約 2–2.5 小時,合計約 6–8 小時,待 smoke 修正。

## 10. 限制
單 seed;老師看過 GoM VAL;臺灣影像參與 A 組訓練(transductive);ROI 由 GT bbox 放置;SAM 只算 2,500 窗且只看 RGB local;原型的 source 更新與作者不同;A−B 無法拆解 refine、LRH、target loss 的個別貢獻。

## 11. 檔案
`s2_common.py`、`train_s2.py`、`evaluate_s2.py`、`preflight_s2.py`、`test_s2_cpu.py`、`launch_s2.sh`(未執行)。輸出 `W/stage2/`、`W/predictions_s2/`、`W/preflight_s2/`、`W/eval/`。

## 補記（2026-11-23）：Stage 1 已完成並已先評分
Stage 1 於 2026-11-23 08:48:07 完成（EXIT=0），使用者授權開臺灣 GT 並要求決定 Stage 2 前先看 Stage 1；凍結判定 K2 不可判定、K4 pilot 負向，PCD 未顯示改善，詳見 [[wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]。本卡仍是 DRAFT，GPU preflight 與 smoke 未執行，未 launch，須使用者確認。**因 Stage 1 已先評分，Stage 2 不再對 Stage 1 臺灣成效盲；判準不得依該分數修改；若是否開跑受該分數影響，結果須註明。** 上方設計與判讀內容未改。
