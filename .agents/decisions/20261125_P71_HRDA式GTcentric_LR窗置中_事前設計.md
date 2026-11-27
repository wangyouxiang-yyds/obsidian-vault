---
date: 2026-11-25
type: decision
tags: [p71, oil-spill, gom, hrda, gt-centric, context, preregistration]
validity: current
---

# P71｜HRDA H-B 訓練 context（LR 1024 窗）改為 GT 置中（ROI 3840 內），單 seed pilot vs P70 S42

**事前卡 1–6，FROZEN v1（2026-11-25）。** 正本為 GT_expand repo `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/p71_gtcentric_hrda_20261125/CARD.md`，**凍結 commit `5bbb2a3`**；雜湊在同資料夾 `FROZEN.sha256`；本頁是搬入 vault 的副本，**以 repo 正本為準**。7–9（結果）結案時再填，寫入 `wiki/experiments/`。凍結後不回頭改，變更另立版本。
事後補寫：否。取代哪張卡：無（另見「與 1b-M 的關係」）。程式由 P70（`analysis/p70_hrda_slide_20261124`，FROZEN v1 c3792cc）複製，只改訓練 context 窗的位置、對照與命名。
工作目錄：`/home/alanyh/oil_dataset/new/_p71_gtcentric_hrda_20261125/`。
Codex 審查：gpt-6-sol／high，session `01a21126-a25b-7e71-8817-0c65f0f8d130`，R1 REVISE → R2 REVISE → R3 ACCEPT，BLOCKING=[]。

## 使用者裁決（2026-11-25，原話節錄）
- 退回 1b-M：「先不要跨成這樣好了，看起來好像意思又不一樣了 我覺得就是我們GT-centric先弄看看 如果我們就是以每一個抓到的GT-centric的部分為中心然後往外擴1024X1024的話 然後再以1024X1024LR裡面去滑窗這樣抓 你看如何?」
- 範圍：「先不要方法變動太大，先以我們用ROI 3840x3840的概念下去 先做做看」→ 只改 LR 窗位置，其他同 P70。
- 看過零訓練稽核（§5 數字，含「LR 窗數約 1/9、≥.20 高油窗只有 22 個、每窗重複約 357 次」）與四項待決後：「這樣子的做法應該還可以吧? 那我覺得就是我們Gt-centric的規則取油污」；背景比例對齊 P70、LR 窗不加隨機偏移（變動最小）。
- 授權：「好吧 照這樣去幫我跑」= 寫卡 → Codex 審 → 凍結 → 排在 P70 補 seed（S43→S44）之後自動開 P71 S42。

## 與 1b-M 的關係（揭露）
11-25 三方共識 1b-M（[[20261125_GTcentric_HRDA路線1bM_LR窗定位_三方共識]]）用 ±256 五位置抖動與 512 群組，並設階段 A 閘門 G1–G5。使用者認為 1b-M 偏離原意、改採本卡的簡單版。本卡**不是** 1b-M、不受其閘門約束；若套用 1b-M 閘門：G1（≥.20／≥.10 不同窗 ≥ P70 的 67／149）**不過**（22／34），G2 中央 8×8 比例 1.56× ≤ 1.75× 過，G3 單景最大 4.9% ≤ 2×2.6% 過，G4/G5 對應項過。使用者在知道多樣性較低後仍選本版。

## 1. Objective
同 P58/P59/P70：找出能同時用到大範圍脈絡與原解析度細節的輸入方式，提升 GoM→臺灣的油汙分割。

## 2. Problem
P70 S42（訓練 context = ROI 內推論格全部 1024 窗）vs P59 S42：VAL macro-3 .3908 vs .3353（Δ +.055），但排除 15RVM 大 bin .493（Δ −.011）→ inconclusive。P70 訓練的 1024 context 位置與油的位置無關（ROI 網格），油多半偏在 context 的某一側或被切開；同一塊油由很多個窗、從不同相對位置看到。使用者想試「以每塊油為中心取 1024 context」，讓 LR 分支每次都看到完整油塊與周圍海面。
（背景、非設計依據：P70 大林探索性診斷指出 LR 分支在 1024 窗油佔比高時判背景；依制度臺灣數字不用於設計或判定。）

## 3. Research Question
訓練 context 改為「以每個油元件為中心的 1024 窗」（HR 位置規則、背景比例、模型、loss、增強、排程、VAL 算子全同 P70）後，GoM v6 VAL macro-3 是否明顯高於 P70 S42？

**已否定路線檢查（R6-1）**：
- GT-centric 相關：P66（GT-centric 1,737 窗 K4、0 新增背景）`below_historical_tolerance`；P57（GT1280＋ROI 背景約 1:116.5）兩 seed 全背景退化、使用者以配置收線（非否定 GT 方法）。本卡不同處：HRDA 雙尺度（HR 仍是 P44 清單窗、7×7 全滑窗）；背景**不是**全倒也不是 0，而是取 P70 零油格窗到 pair 層級含油分率 = P70（.2044 vs .2045）；context 只在 ROI 內、128 格上。
- P45（每 batch 固定 k 油窗）worse than P44：本卡不改含油比例（對齊 P70）。
- P46 使用者裁決「不要從有標註背景挑額外背景」：本卡背景是 P70 既有零油格窗的**子集**（依 sha256 排序、確定性，非 hard-negative 挑選），不新增背景來源。
- 結構性改變：context 幾何（油置中）。這是取樣幾何變更，不是新資料／新表徵；依使用者裁決作單 seed pilot。

## 4. Hypothesis
P71 相對 P70 S42：macro-3 上升，大 bin 為主。機制：LR 分支每次都看到完整油塊置中＋周圍海面（增強前中央 8×8 LR 格的油佔 .394 vs P70 .253），學到整塊油的外形與邊界脈絡。
反向／無效風險（事前揭露，數字見 §5）：
- **LR 脈絡多樣性大降**：LR 窗 2,884 vs 26,588（約 1/9）；1024 油佔比 ≥.20 的不同窗 22 vs 67（≥.10：34 vs 149）。到 P70 best 的樣本數（1.024M）每個 pair 平均被看 7.3 次（P70 .79），每個 ≥.20 高油窗約 357 次（P70 約 39）→ 記住少數窗、過擬合的風險高於 P70。這與 P70 診斷中「多樣性不足」候選方向相反。
- 每樣本油像素比例 .68% vs .34%（2×）、單景佔正例 pair 最大 4.9% vs 2.6%。

## 5. Method（與 P70 相同處不重述，只列差異）
- **取樣單位**（`gtc_pairs.py` 建一次，`W/lists/gtc_pairs.json`，SHA 釘在 config 與 `FROZEN.sha256`；`train_hrda.load_gtc_pairs` 讀檔並驗 SHA、去重、HR 全在清單）：
  1. 每個 TRAIN 景（`rois_train.csv` 的 165 景）：油 = mask==0、8 連通（OpenCV）→ P44 分群（面積降序 first-fit、bbox ≤3430）；檢查分群重算 = `rois_train.csv`。每個油元件歸屬它的群 → 該群的 ROI 3840。
  2. 每個元件每軸：若有 ROI 128 格上的 1024 窗能整個包住 bbox → 取最接近置中的那個（平手取小，同 P44 `roi_start` 規則）；bbox 邊 >1024 → `starts(b0, b1, 1024, 512)` 向外吸附到 128 格（首個向下、末個向上、中間就近），多窗鋪滿；邊 ≤1024 但 128 格上沒有單窗包得住 → 兩窗分別貼齊 bbox 兩緣。窗一律在該 ROI 內。
  3. 1024 窗內油像素 = 0 的窗丟掉（大斜向元件鋪窗的空角，9 個）；同景去重。
  4. 每個 LR 窗內 HR 256 偏移 0..768 步 128（7×7），只留 HR 在 P44 TRAIN 清單（`train_windows.txt`）內者 = P70 規則。
  5. 背景：P70 推論格 LR 窗中 1024 窗油像素 = 0 者（21,146 個），依 sha256（`scene|lx|ly`）升冪逐窗加入（該窗全部清單內 pair），直到含油 pair 分率首次 ≤ P70 的分率。
  - 實數（CPU 稽核，兩次建置 SHA 相同 `297e7ecf…`）：油元件 598 個（165 景；bbox 邊中位數 118、p90 589、p99 1934、最大 3430；邊 >1024 的 25 個；面積 ≤10 px 的 2 個）。GT 窗去重前 705、去重且去零油後 588 個 LR 窗 → 正例 pair 28,770；背景窗 2,296 個 → 111,976 pair；合計 **LR 窗 2,884、pair 140,746**（P70：26,588／1,297,773）。含油 pair 分率 .20441（P70 .20448）。TRAIN 油像素 6,672,486 全部落在某個正例 LR 窗內（100%）；0 個 context 窗超出快取 bbox；全部窗在自己景的某個 ROI 內；用到的不同 HR 窗 88,000／153,853（57%）。
  - 描述（增強前，pair 加權，「正例」= 1024 窗油 >0）：中央 8×8 LR 格油比例 .394 vs .253；每樣本油像素比例 .68% vs .34%；1024 油佔比 ≥.05／.10／.20／.35 的不同窗 84／34／22／10（P70 352／149／67／27），景數 20／9／4／2（P70 19／9／4／2）。
- **不變**：模型、loss（0.9 fused＋0.1 HR Tversky）、增強（整個 1024 窗上 RRC／翻轉／rot90／雜訊／亮度，之後 LR 4×4 面積平均→256、HR 原解析度 256 裁切）、`VirtualEpochSampler`（對 pair 清單做 permutation 串流，無隨機偏移）、batch 16、排程（4000 步/VE、最多 40 VE、patience 8、cosine）、P59 margin-768 快取（manifest SHA 照釘）、VAL 算子與選模規則（macro-3，嚴格 >）。
- **訓練量揭露**：每 VE 64,000 筆，全清單一輪約 2.2 VE（P70 約 20.3 VE）。不改排程，讓「context 位置」（連同其帶來的清單縮小）是唯一改動的設定。
- 設定：`make_configs.py` = P70 S42 config 原樣，只改 `paths.root`、`hrda.variant`、`hrda.comparator_*`（改指 P70 S42 config）、新增 `hrda.gtc_pairs`／`gtc_pairs_sha256`。

**對照組與 estimand（R6-2）**
- 主對照：**P70 H-B S42**（`/home/alanyh/oil_dataset/new/_p70_hrda_slide_20261124/train_HBslide_S42`，best VAL macro-3 .39081，VE16；小 .152、中 .464、大 .556、大排除 15RVM .493）。不重跑。
- 兩組間不同的是：訓練 context 窗的位置規則。**連帶**改變（不可拆開歸因，事前揭露）：清單總量約 1/9、LR 脈絡多樣性下降、中央集中、每樣本油像素比例 2×、背景窗是 P70 零油窗的 10.9% 子集、用到的 HR 窗 57%。這是「GT 置中清單政策」整包對「ROI 網格清單政策」的比較，不是純幾何單因子。
- 描述性第二參考（不參與判定）：P59 H-B S42（VAL `train_HB_S42/val_best_per_scene.csv`、臺灣 `predictions/P59_HB_S42`）。P70 補 seed S43/S44 屆時若已完成，只在結案時當 seed 雜訊尺度描述，不進程式、不參與判定。
- 主指標：GoM v6 VAL macro-3（各 bin run 內像素 pooled Oil IoU 的平均），`_kind` recon；聚合 = 小/中/大三 bin 各自 pooled 後平均；各 run 用自己凍結的 VAL 算子（stride 256、無 TTA、AMP）。

## 6. Expected Evidence（單 seed，`eval_hrda.py decide`，依序判定；門檻數值與 P58/P59/P70 相同，Δ = P71 − P70 S42）
1. collapse（best checkpoint VAL pooled recall ≤ .01 或 pred/gt ≤ .01）→「不可判定（treatment collapse）」。
2. **值得補 seed**：Δmacro-3 ≥ +.05 **且** 排除 15RVM 後大 bin Δ ≥ +.03 **且** 中、小 bin 各 Δ ≥ −.03。
3. **pilot 負向**：Δmacro-3 ≤ −.05。
4. 其餘：「不可判定」。
- 判讀限制（事前寫死）：因清單縮小與多樣性下降和置中綑綁，「pilot 負向」只能說「GT 置中清單政策（本設定）比 P70 差」，不能歸因於置中本身；「值得補 seed」也不是效果宣稱、不是訓練授權。
- `pilot_result.json` 另附 P71 − P59 S42 的 macro-3 與各 bin Δ（描述，不參與判定）。
- 臺灣（描述，不參與判定、不選模）：`pilot_result.json` 寫出後才讀臺灣 GT；大林 2 張／其他 22 張／24 張合計各報九項，並列 P70 S42 與 P59 S42 及差值；support 必須與兩者相同。
- 呈現契約同 P70：`P71_restructured.xlsx` ＋ W&B（GoM VAL 全體／大／中／小＋臺灣三範圍）；W&B 上傳失敗時 `report` 非零結束。

## 執行（`launch.sh`；使用者已授權，凍結後啟動）
`launch.sh` 先驗 git 乾淨＋`FROZEN.sha256` → 等共用 GPU 鎖 `.gpu_main_runner.lock`（P70 補 seed 的 `launch_seedext.sh` 從 S43 到 S44、臺灣、報表全程持有，故 P71 自然排在它之後；預計 11-26 清晨釋放）→ 鎖後重驗（程式／凍結檔＋**P70 補 seed 的 `seedext/launch_seedext.log` 必須有 `[P70x] EXIT=0`**，否則停止、交使用者決定；Codex R1 B1）→ 輸出目錄 `smoke/`、`train_GTC_S42/` 已存在即停止（不刪檔；Codex R1 B2）→ `gpu_preflight.py` → smoke（2,048 pair、60 步、VAL 每 bin 1 景）→ 訓練 S42 → decide → 臺灣推論 → 臺灣評分 → Excel/W&B。任何一步失敗即停，不自動重跑。
non-executed：前檢失敗、exposure gate 未過、OOM 後要改 batch/loss/算子。失敗不得改 seed、batch、算子、取樣規則、背景比例、loss 權重或門檻。
預估：GPU 計算同 P70（約 4.9 it/s）；P70 S42 從開訓到 EXIT=0 約 10 h（24 VE，早停）。
排隊狀態：2026-11-25 13:46:14 起 tmux `p71_gtc`（launch.sh pid 176153）開始等 GPU 鎖；紀錄 `launch.log`、`launch.out` 在上列工作目錄。

## 驗證紀錄
- 清單重建：`python gtc_pairs.py build`（11-25）SHA `297e7ecf…` = 上午草稿稽核兩次建置的 SHA；設定檔 `configs/p71_GTC_S42.yaml` 釘選同一 SHA。
- CPU 單元測試 `test_hrda_cpu.py`（P70 15 項，T12 換成 T12a–c → 17 項）：17/17 PASS（紀錄 `cpu_tests.txt`、W `cpu_tests.log`）。P71 新增：
  - T12a `axis_starts` 單元案例：置中、平手取小、ROI 邊界、>1024 步距 512 鋪滿不留縫、≤1024 但 128 格包不住 → 兩窗貼緣（含邊長恰好 1024）。
  - T12b 釘選清單：SHA = config；140,746 筆不重複；每個 LR 窗在自己景某個 ROI 內且在該 ROI 128 格上；每窗偏移 = 7×7 中 HR 在清單者；含油 pair 分率 ≤ P70；稽核覆蓋率 1.0、快取 0 違規。
  - T12c 從頭重建 = 釘選檔（確定性）。
  - T8/T11/T3c 改讀 P71 清單與設定；T9 重評 P70 S42、P59 S42 臺灣預測 = 各自 `taiwan_eval.json`；T10 報表用 P71 命名。
  - 第一次全跑 T12a 失敗：測試案例本身超出 ROI（`r0+900+3430 > r1`），改為 ROI 內案例後通過；與程式無關。
- `freeze.py closure`：匯入＋CPU 建模型的 repo 模組全部在凍結清單內。`hrda_common.py`、`report_snapshot/` 與 P70 逐位元相同。
- Codex R1（gpt-6-sol/high，session `01a21126-a25b-7e71-8817-0c65f0f8d130`）REVISE：B1 鎖後沒確認 P70 補 seed 成功完成 → 加 `[P70x] EXIT=0` 檢查（現在 grep 回 1、假 log 回 0，已實測）；B2 `rm -rf smoke` → 改為存在即停。NB：邊長恰好 1024 且 128 格包不住時只回一窗 → 改 `<=`（598 元件無此邊長，重建 SHA 不變，T12a 加案例）；稽核 JSON/CSV 加入凍結；舊 log 的 T12a 失敗 → 全套重跑。Codex 重算確認：140,746 筆無重複、588 正例窗覆蓋全部 6,672,486 油像素、背景停止點（加最後一窗前 .20448197 > P70 .20447644，加後 .20441078 ≤）、卡片各數字與產物相符。原文在 repo `review/r1_*`。
- Codex R2（同 session）REVISE 1 項：輸出目錄存在檢查在 `gpu_preflight` 之後（會先用 GPU 再停）→ 移到 preflight 之前；另提醒兩個 review prompt 在 commit 後被改（填 commit hash）→ 一併 commit。NB：B1/B2、1024 邊界、凍結清單、17/17 皆確認。原文 `review/r2_*`。
- Codex R3（同 session）**ACCEPT**，BLOCKING=[]：確認檢查已移到 preflight 前、`bash -n` 通過、P71 資料夾 git status 為空。原文 `review/r3_raw.txt`。

## 檔案
`gtc_pairs.py`（新）、`hrda_common.py`（與 P70 逐位元相同）、`train_hrda.py`（`load_gtc_pairs`、命名）、`eval_hrda.py`（對照改 P70 S42、參考 P59 S42）、`gpu_preflight.py`、`make_configs.py`、`launch.sh`、`freeze.py`、`test_hrda_cpu.py`、`report_snapshot/`（P70 快照原樣）。皆在 repo `analysis/p71_gtcentric_hrda_20261125/`。與 P70 的差異：`diff -r analysis/p70_hrda_slide_20261124 analysis/p71_gtcentric_hrda_20261125`。

## 結果（7–9）
結案時再填，寫入 `wiki/experiments/`（尚無結果）。
