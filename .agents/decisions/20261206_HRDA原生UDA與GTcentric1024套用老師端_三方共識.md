---
date: 2026-12-06
type: decision
tags: [oil-spill, HRDA, UDA, GT-centric, tri-party-consensus, zero-training-gate]
validity: current
---

# 歸檔說明（vault 端加註，非來源正文）

> - **來源檔**：`/root/.gemini/antigravity/brain/0d67d222-c9f3-43e1-8a26-f34e4e81ba10/hrda_gtc_teacher_consensus_20261206.md`（以下正文自此忠實複製）。
> - **原始協商收據目錄**（只引用路徑，不複製）：`/root/.gemini/antigravity/brain/0d67d222-c9f3-43e1-8a26-f34e4e81ba10/scratch/triparty_hrda_gtc_teacher_20261206/`
> - **共識狀態**：三方 R4 全 `ACCEPT`，`BLOCKING: []`。
> - **性質**：方法論評估與零訓練閘門共識；**不是凍結九步驟實驗卡，不授權訓練**（亦不授權改碼、GPU、刪檔或 git 操作）。
> - **歸檔時唯一的措辭微調**：依 Claude R4 非阻擋註記，§5.2 G1 列「凍結准入門檻」欄的「有無洩漏同域參考上界時」改寫為「若有無洩漏之同域參考上界時」；除此之外正文與來源逐字一致。

---

# 三方共識定稿（v3）：將「GT-centric context 1024×1024」套用於 HRDA 原生 UDA 老師／Target 端之評估與後續規劃

> [!IMPORTANT]
> - **狀態**：**三方收斂完成（R4，對完全同一份候選稿 v3 三方皆 `STANCE: ACCEPT`、`BLOCKING: []`）**。
> - **性質與授權邊界**：本檔為**方法論評估、方向排序與零訓練前置閘門共識**；**不是凍結九步驟實驗卡**，亦**不授權**改碼、GPU、訓練、刪檔或 git 操作。
> - **參與方與模型**：主持方 **Antigravity**（Gemini 4 Neon XHigh）；**Claude Code**（`claude-opus-5-5` / high，CLI `2.1.334`，同 session `c9bfe68b-e5e3-4d46-98b4-df3341115a0c`）；**Codex**（`gpt-6.1-sol` / high，CLI `0.174.0`，同 session `01a24a0c-d4c4-7133-902b-746fafea76a7`）。無降級、無工具失敗。
> - **非阻擋文字註記（不改 v3 正文）**：Claude R4 提醒 §4.2 G1 欄「有無洩漏同域參考上界時」在未來寫入正式實驗卡時宜寫成「**若有**無洩漏之同域參考上界」，避免誤讀。

---

## 一、核心結論（三方一致收斂）

1. **三方一致不支持把「(c) Target 端 Pseudo-GT-centric 置中抽窗（以老師預測油元件建 1024 中心窗）」作為主線，更嚴禁未過零訓練閘門直接開訓。**
   - **結構與數值直覺**：Source 端 P71 係以**真 GT 元件**定位正例 context 錨點（完整訓練清單含油 pair 率 `.2044`，其餘為背景 pair，並非每個 pair 都含油），而 Target 端無 GT、只能依**老師預測**挑中心。在極低盛行率下（未加權數值直覺：油占比 `0.5%`、recall `0.6` 時要達 precision `0.8` 須背景 FPR `< 0.075%`；recall `0.5`、precision `0.75` 亦須背景 FPR `≤ 0.084%`），若老師存有整塊假油與小油漏檢，對預測中心置中只會反覆放大假油、對漏檢小油／跨感測器油毫無補救機制、壓縮多樣性；若中心隨 EMA 更新更會構成「取樣×預測」相互強化的回饋。
   - **文獻依據邊界**：本輪核對的文獻尚未提供該具體 target 置中政策的直接實證（亦不以 HRDA 之 source RCS 實作反推作者刻意禁止 target 過採樣）。
2. **「取消隨機」本身不能解決極度不平衡與自訓練退化**：P61（Tversky+MIC 誤報爆衝 `pred/gt=152`）與 P62（CE 往全背景塌縮）呈現兩種退化現象，**偽標籤語意錯誤、類別／條件分佈差異與機率飽和均為候選機制，現有結果尚未完成因果區分**；單純改取窗方式無法替代老師本身的辨識排序能力。
3. **本案風險導向優先序**：
   - **順位 1（非 UDA 強監督主線，亦作額外有標資源參考對照 `R1`）**：執行 **11-30 共識 Rank 1**——凍結 P71/P76 配方並增補真實 **L8/L9 與非 GoM 有標景**（嚴格控制曝光、更新預算與 P53 式塌縮風險，非回退 P44 全球自然比例；增補景須與 `target-dev`/`target-test` 群完全互斥）。
   - **順位 2（若走 UDA，必先零訓練稽核與診斷）**：凍結隔離評估協定與敏感度檢定力分析 → 以 **P76 正式算子**重核實際進 loss 之偽標籤品質，依預定順序對照「原始輸出 → BLDA（ICML 2025 主會）→ CBST（ECCV 2018 主會）」，先區分作業點／分佈偏移與語意排序失效。
   - **順位 3（僅當 G0–G3 過關且完成 G5 檢定力評估後才開首輪最小受控試驗）**：採**P76 底座上的 DACS 式分輪改造（首輪 ROI 層級固定快取 P76 老師圖＋clean-source P76 SoftTversky＋ClassMix 逐像素加權 CE）**，以三臂 `C0 / C1 / C2` 分別檢定外窗政策主假說（`C2−C1`）與套件增量假說（`C1−C0`）；**線上 EMA 老師（`E1`）**、學生 detail 排程、MIC、Prithvi-FD、`c-soft` 一律拆為後續獨立單因子消融。
   - **順位 4（非偽標 DG 路線）**：**Rein-G（CVPR 2024 主會）** 凍結 Prithvi 骨幹＋輕量 tokens（明確與依賴 SAM 的 Rein++ `Rein-A` 切割；本案已有 4 次 RGB SAM 負面紀錄，故 `Rein-A` 不列優先）。

---

## 二、事實與文獻核正（R1–R3 實碼與出版查證）

1. **實碼核正（[uda.py](file:///mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/p61_hrda_uda_20261119/uda.py#L148-L185)）**：
   - ① 老師在單一 1024 target 窗內部本即為 7×7=49 個 256 detail 框全滑窗融合（`hr_slide_inference=True`，非隨機），同 HRDA 原文 §4.1／§4.3；
   - ② P61 的 `.968` 僅計算全 target batch 單一純量權重 `q`，**低信心有效像素仍進入 loss**，故舊 P62-D1/D2「高信心偽油 precision `.532`」不可直接等同實際送入訓練的標籤品質，須以 **P76 正式算子**重核；
   - ③ `uda.py:185` 依 batch 類別集合建 ClassMix mask，HR pair 含油率不等於完整 1024 source 標籤含油率，亦不可由含油率反推「>85% detail 框切空」（改由零訓練重播量測）。
2. **骨幹核正**：現行主幹 **Prithvi-EO-2.0-300M** 為原生 6 波段 HLS（B02/B03/B04/B8A/B11/B12，含 NIR/SWIR）MAE 重建式預訓練 VFM，**非 RGB VFM**（僅舊 P38/P39 使用 RGB DINOv2 教師）；惟 MAE 預訓練異於判別式 DINOv2，VFM-FD 與 Rein-G 在多光譜油汙之效益仍屬未驗證，不得直接外推街景結果。
3. **發表場域核正**：**DACS**（WACV 2021, [arXiv:2007.08702](https://arxiv.org/abs/2007.08702)）、**DAFormer**（CVPR 2022, [arXiv:2111.14887](https://arxiv.org/abs/2111.14887)）、**HRDA**（ECCV 2022, [arXiv:2204.13132](https://arxiv.org/abs/2204.13132)）、**MIC**（CVPR 2023, [arXiv:2212.01322](https://arxiv.org/abs/2212.01322)）、**CBST**（ECCV 2018 主會, [arXiv:1810.07911](https://arxiv.org/abs/1810.07911)）、**CRST**（ICCV 2019 主會，§3–4）、**Logit Adjustment**（ICLR 2021 主會）、**Rein**（CVPR 2024 主會, [arXiv:2312.04265](https://arxiv.org/abs/2312.04265)）、**BLDA**（**ICML 2025 主會**, [PMLR v267](https://proceedings.mlr.press/v267/li25cc.html)）、**Rein++**（IEEE TPAMI 2026, [arXiv:2508.01667](https://arxiv.org/abs/2508.01667)）、**VFM-UDA++**（**ICCV Workshops 2025**, [arXiv:2503.10685](https://arxiv.org/abs/2503.10685)，非主會）、*What is the Added Value of UDA in the VFM Era?*（CVPR Workshops 2025, [arXiv:2504.18190](https://arxiv.org/abs/2504.18190)）。

---

## 三、將「GT-centric 1024×1024 用在老師／Target 端」拆解為四個獨立因子

所有後續討論與實驗卡**必須分離下列四因子，不得混包稱為「取消隨機」**：

| 因子 | 精確操作定義 | 能解決什麼 | 引入的風險與處置 |
|---|---|---|---|
| **(a) Source 底座與老師起點** | Source 監督與老師初始權重改用 **P76（或 P71）GT-centric 1024×1024 固定清單**（完整清單含油 pair 率 `.2044`；增強前、pair 加權像素油佔比 `.68%`，不代表增強後或 ClassMix 後像素先驗；見 [P71 CARD](file:///mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/p71_gtcentric_hrda_20261125/CARD.md#L44-L46)）。二項式獨立抽樣示例：`batch=16` 下，單窗含油率 2.7% 對應全無油批機率 64.5%、3.1% 對應 60.4%，但 HR pair 含油率不等於完整 1024 source 標籤含油率，亦不直接等同 ClassMix 空批率。 | 更換現行底座並改變 source 曝光與條件分佈。 | 改變 source 訓練條件分佈，且 P71 綑綁清單縮減（1/9）與多樣性下降，不能將結果單獨歸因於置中。**先於 G2 重核 P76 老師訊號，不預設新老師已可靠，亦不未驗即強制加校正。** |
| **(b) Target 1024 外窗改固定推論格清單** | 取消 64-px 隨機抽窗，改採與正式推論一致之固定 1024 滑窗格（ROI 3840 內 `OUT_STRIDE=256` 之 `12×12` 格點）為候選集；**每 epoch 洗牌（無放回抽樣）**，不固定 SGD 順序。 | 對齊部署推論幾何、確保完整空間覆蓋與可重播性；搭配首輪固定快取老師圖可乾淨隔離學生外窗政策。 | 不增加油語意資訊，也不會自動修正整塊假油或極低盛行率；重疊窗可能提高重複曝光。**透過 `C2 vs C1`（等更新數、等 draw、等 target 計算與曝光預算）單獨檢驗。** |
| **(c) Target Pseudo-GT-centric 置中 1024 窗** | 老師先掃 ROI 產出偽油連通元件，比照 P71 規則置中切 1024 窗並配比背景窗。 | 提高「老師認為有油」區域的曝光。 | 放大整塊假油、遺漏漏檢小油／L9、全背景老師無法自救、壓縮多樣性、若接 EMA 形成取樣回饋、缺直接文獻實證。**不支持作主線。** 任何軟分層變體（`c-soft`）均保留為**待立卡假說**，本共識**不批准任何富集比例上限**（如 ≤25%），僅於零訓練重播證明預期曝光改變並明標探索性設計後另作單因子審查。 |
| **(d) 學生 ClassMix / MIC 的 256 detail 框排程** | 嚴格區分：① **同位置集（169 格）去隨機循環覆蓋**（若改 49 格則同時改了位置集合，屬另一變因）；② **機率式對齊 source 真 GT 貼油區**（只在已混合圖內選 HR crop，不同於 P45 改變 batch 窗組成，但仍無法排除抽樣偏差、背景誤報或 HR head 捷徑先驗）。 | ① 提高空間覆蓋、降抽樣波動；② 減少中心依賴偽油的風險（假說，待零訓練重播量測實際空框率）。 | 永遠置中會漏看邊緣與多元件並誘發 detail head 捷徑。**① 限同位置集獨立消融；② 保留為待立卡假說，本共識不批准具體對齊機率 `p`**，須先由零訓練重播量化曝光變化並另行單因子審查（若未來消融退步則比照負面紀錄處置）。 |

---

## 四、論文依據與方法排序查核（分開檢視「文獻依據」與「本案實證」）

| 路線 | 正式發表依據與精確邊界 | 本案定位與判斷 |
|---|---|---|
| **11-30 Rank 1：P71/P76 配方增補真實 L8/L9 與非 GoM 有標景** | 標準跨海域／跨感測器監督擴增。註：*Added Value of UDA in the VFM Era?*（CVPRW 2025, `arXiv:2504.18190` §4.4、Table 6）僅支持資料多樣性與強 source-only 對照的重要性，**並未驗證 L8/L9 油汙增補為風險最低方案**；本案排第一係基於既有實證風險權衡。 | **順位 1**（兼作額外有標資源參考對照 `R1`）；嚴控更新預算與曝光以防 P53 式塌縮，並記錄標註與計算成本。 |
| **P76 底座＋DACS 式分輪自訓練＋單一文獻偽標校正／選取** | DACS（WACV'21）、DAFormer（CVPR'22）、HRDA（ECCV'22）、**CBST（ECCV'18 主會：類別內排名與類別閾值選偽標）**、**CRST（ICCV'19 主會，§3–4：交替產生偽標與固定偽標重訓）**、**BLDA（ICML 2025 主會：logit 分佈估計與 post-hoc／訓練內校正）**。註：**Logit Adjustment（ICLR'21）**係針對 balanced error，不等於估計未知 target prior、亦不保證最優 OilIoU，故不與 BLDA/CBST 混稱「先驗校正」、亦不列首選。 | **順位 2（零訓練稽核）→ 順位 3（過閘開訓）**。元件具頂會主會依據，惟整包與 Prithvi 六波段／P76 loss／ClassMix 組合屬本案改造，**必須明稱為「P76 底座上的 DACS 式分輪改造」**，不可宣稱原生 HRDA 完整重現。 |
| **Rein-G（參數高效 VFM 域泛化）** | **Rein（CVPR 2024 主會，`arXiv:2312.04265`）** 凍結 VFM＋輕量可訓練 tokens。 | **順位 4（非偽標 DG 候選）**；須驗證 MAE 預訓練 Prithvi 凍結後之細油表達力。明確排除依賴 SAM 之 **Rein++ `Rein-A`**（TPAMI 2026，`arXiv:2508.01667` §V）。 |
| **VFM-UDA++（無類別遮罩 FD 等）** | **ICCV Workshops 2025**（`arXiv:2503.10685`，非主會）。精確細節：①「無遮罩」僅指 FD 去除 stuff/thing 類別遮罩，原框架仍含 MIC 圖像遮罩；② FD 係對齊**凍結 DINOv2 reference**（非直接拉近 source/target、非對齊 EMA 分割老師）；③ 全像素 FD 無少數油類平衡機制；④ 容器無 `nvcc`，`ViT-Adapter` CUDA op 不直接編譯。 | **僅列後續獨立研究／技術參考**（若資格要求頂會主會／頂刊則不符）；換用凍結 Prithvi reference 須稱為「受其啟發之六波段變體」。 |
| **(c) Target Pseudo-GT-centric 置中抽窗** | 本輪核對文獻尚未見該具體 target 置中政策之直接實證。 | **不列主線**；`c-soft` 僅保留待立卡假說，不預先核准比例。 |

---

## 五、評估協定、零訓練閘門、首輪受控設計與三分法判定

### 5.1 評估與宣稱邊界（Step 0 阻擋項，開訓前必須凍結）
1. **GoM → 非 GoM 主試驗切分**：
   - GoM source train/dev 修正已知姊妹景洩漏（舊 GoM VAL30 含 `15RVM` 僅作歷史可比性補充）。
   - 非 GoM 152 景依**事件、姊妹景與空間重疊共同封鎖**切分為互斥之 `target-U`、`target-dev`、`target-test`；**重切 split 不能清除既有 checkpoint 曝光**——必須逐 checkpoint 核對 P53（128 train / 24 val）與 P71/P76 訓練／選模曝光；若新 `dev` 曾進入既有模型訓練，須從未見該 `dev` 之初始化重訓，否則降標為歷史曝光下之探索性分析。**`target-test` 標註嚴禁參與任何方法、切分、閘門或預算選擇。**
   - **R1 資料互斥**：Rank 1 增補之非 GoM 有標景只能取自 `target-U` 群或其他全新群，**與 `target-dev`、`target-test` 群交集必須為 0**（納入 G0 硬檢核）。
   - **Inductive vs Transductive**：主張 inductive 時 `target-test` 影像嚴禁進 `target-U`；若進入則明標 transductive。
2. **Oracle-ROI 與臺灣 24 景邊界**：
   - Target 3840 ROI 係依 GT bbox 放置時，即使零讀 mask 仍屬 **oracle-ROI 條件下之分割／UDA**；在獨立群組上的可靠改善可支持**條件式分割效益**，但不得延伸為自動定位或端到端部署效益。
   - 臺灣 24 景已反覆檢視非盲，**僅作最終描述性報告**（大林 2／其他 22／全 24 完整九項），不參與門檻、選模或方法選擇。

### 5.2 開訓前零訓練量化閘門（看新診斷結果前凍結，不得事後放寬）
> [!NOTE]
> 下列門檻均為本輪**保守之研究准入標準**，非文獻證明之通用安全界線；**通過閘門為進入訓練之必要條件，不等於自動核准未立卡之探索改法**。

| 閘門 | 檢查內容與操作口徑 | 凍結准入門檻 |
|---|---|---|
| **G0 曝光、互斥與幾何** | `source`／`target-U`／`target-dev`／`target-test` 及 `R1` 增補池之禁止群組交集；checkpoint 歷史曝光；有效評估像素正式推論覆蓋率；target ROI 來源 | 禁止群組交集 = **0**；覆蓋率 = **100%**；checkpoint 曝光與 inductive/transductive、oracle-ROI 狀態完整追溯 |
| **G1 適應需求與問題界定** | 事前明定研究對象為跨海域、跨感測器（如 S2→L8/L9）或兩者混合並分層報告；對照同評估集之無洩漏有標參考上界（若無可用無洩漏 checkpoint，則標 G1 為難度混淆之參考指標、不單獨作阻擋，因 source 與 target 直接相減混入難度差，不能單獨證明可由 UDA 修復的 domain gap） | 若有無洩漏之同域參考上界時，source-only 落差 ≥ **.03**；無上界時完整列報分層基準並明標「難度混淆、僅供參考」 |
| **G2 實際偽標籤品質（核心准入）** | 以 **P76 正式推論算子（ROI 層級重疊融合）**，與 `C1`/`C2` 偽標快取建立**完全共用同一程式路徑與 commit hash**（禁止以 P61 全批純量 `q` 稽核）。<br>**固定嘗試順序（防隱性多重比較）**：依「**原始輸出 → BLDA（ICML'25 post-hoc）→ CBST（ECCV'18 類別別閾值）**」依序檢查（不疊加多種方法），**第一個通過即採用並停止後續擇優**，且每一次嘗試結果皆完整報告；單一方法內作業點事前登記為「在 `target-dev` 滿足其餘 G2 條件下選有效 GT 油 Recall 最大者」。<br>**口徑嚴格定義**：CE 分支定義加權精度 $P_w = \frac{\sum_i w_i \mathbf{1}[\hat y_i=\text{oil}, y_i=\text{oil}]}{\sum_i w_i \mathbf{1}[\hat y_i=\text{oil}]}$；**Recall 與元件覆蓋之分母必含全部有效 GT 油（被拒收或 IGNORE 的真油不得移出分母）**；另並列**實際未加權 Precision、Recall、有效背景 FPR 與接受像素覆蓋率**；零油景另報**有效背景 FPR 與假油元件數**；分事件與感測器報樣本量與不確定性，支持不足分層標 `inconclusive`；報告完整 PR／coverage 曲線及 `.80` 嚴格敏感度點，**不以曲線嚴格單調或最低濾除比例作准入條件**。<br>**標註邊界**：用 `target-dev` 判定即明稱 *target-validation-informed UDA* 並保留獨立 `target-test`；若完全禁用 target 標註，source／代理集只稱**代理品質檢查**，不得宣稱通過 target G2。另揭露：G2 盛行率與精度係於 oracle-ROI 條件下量得，較全圖部署樂觀。 | 同時滿足：<br>① 凍結主閘門 **$P_w \ge .75$**（並列實際未加權 Precision、Recall、背景 FPR 與接受覆蓋率；註：`0.084%` 僅作未加權 Precision `.75`、Recall `.50`、盛行率 `0.5%` 之數值直覺，**不作加權門檻 $P_w$ 之數學推論結果**；另於 PR 曲線列報 `.80` 嚴格敏感度點）；<br>② 有效 GT 油像素 Recall **≥ .50**；<br>③ ≥ **70%** GT 油元件有 ≥ 10% 面積被偽油覆蓋，其中小油元件 **≥ 50%**；<br>④ 完全不接觸 GT 之假油元件面積占偽油 **≤ 10%**；<br>⑤ 有油景逐群 `pred/gt` 中位數 ∈ **[0.5, 2.0]** 且 `pred/gt > 10` 之景 **≤ 5%**（零油景併報背景 FPR 與假油元件數，不能只靠大油景過關）。 |
| **G3 取樣政策零訓練重播** | 等更新數／等 draw／等計算預算重播 `C1`（原隨機外窗）與 `C2`（固定推論格清單，每輪洗牌） | 報告 unique 有效面積、重複率、含油 detail 曝光、元件覆蓋與假油曝光；若 `C2` 僅增重複而無覆蓋或有效訊號改善，不具優先訓練理由 |
| **G4 選配組件前置核對**（首輪不啟用） | 僅未來另立單因子實驗卡時啟用：① `MIC`：source GT 模擬下 ≥ **90%** 小油元件保留 ≥ **25%** 未遮面積（測 block 16/32 而非 64）；② `Prithvi-FD`：完成 6 波段／normalize／凍結 Prithvi reference／空間對齊與純 PyTorch 執行核對；③ `c-soft`／`(d)`：依 §三須先重播曝光並另案審查，通過檢查不等於核准方法 | 未過者嚴禁混入 |
| **G5 可判定性／檢定力敏感度分析** | 僅使用 **`target-dev`、歷史獨立資料**（例如既有 P70 vs P71／P71 vs P76 逐群逐 seed 配對 Δ 代理）及**預先指定的差值方差／相關性假設**，對 **`C2−C1`、`C1−C0`** 分別進行 power／MDE 敏感度分析（同步檢查最大單群集中度）。**`target-test` 標註嚴禁參與任何方法、切分或預算選擇。** | 僅在具有可辯護之差值方差假設時，適用 MDE `.03` 評估／改採群組層級交叉驗證（折內嚴守隔離）之規則；否則完整報告估計範圍與不確定性，**不將單一 baseline 變異推得之 MDE 當成已識別之硬閘門**。已知檢定力明顯不足時，預設優先 Rank 1（由使用者裁決是否仍作探索性試跑）。 |

### 5.3 首輪最小受控設計（僅 G0–G3 過關且完成 G5 評估後另立凍結卡，3 seeds 配對）
- **命名定位**：**「P76 底座上的 DACS 式分輪改造」**（不冒稱原生 HRDA/EMA 完整重現）。
- **老師與共同快取方案**：首輪採**固定可稽核 P76 best 老師**（延續 2026-11-30 三方共識 §3.3 Rank 4「首輪固定可稽核老師、不先開 EMA」；後續若進第 2 輪換老師屬本次新增之分輪自訓練設計，對應 CBST／CRST §3–4，換老師前必先於 `target-dev` 重過 G2）。**每輪先以 P76 正式算子，對每個 `target-U` ROI 建立唯一的重疊融合偽標籤、權重與有效遮罩圖；`C1` 與 `C2` 皆裁切同一份快取**（凍結 checkpoint、輸入與前處理、推論算子、操作點及快取 hash；`C1` 僅沿用 P61 的外窗座標抽樣政策，不宣稱重現 P61 的逐外窗老師）。此設計**保證偽標生成規則與快取工件可追溯、可重現（不保證未標註 `target-U` 真實品質與 `target-dev` 相同）**，使 `C2 − C1` 純粹檢驗**共同固定教師圖下的學生外窗取樣政策**（不可歸因於老師看到不同 context）。**線上 EMA 老師（鎖定 EMA 更新與 BN buffer 規則）排為首輪之後的獨立單因子消融 `E1`**。
- **Loss 與偽標政策**：**clean-source loss 完全沿用 P76 正式 SoftTversky 配方**（維持與 `C0` 可比）；**ClassMix / target 偽標分支固定為逐像素加權 CE**（拒收像素設 `IGNORE`，**首輪禁止在偽標上用 Tversky、Dice 或區域型 loss**）；偽標依 G2 順序採用首個過關者（原始輸出、BLDA 或 CBST 擇一，嚴禁疊加）；首輪**關閉 MIC 與 Prithvi-FD**。
- **首輪最小三臂＋獨立資源參考對照**：
  - **`C0`（Source-only 對照）**：P76 source-only 等初始化、等更新數、等 source draw 續訓（另報總 GPU 成本，不宣稱與 `C1/C2` 總計算量完全相同）。
  - **`C1`（原隨機 target 外窗）**：P76 GT-centric source（a）＋ 原生隨機 target 外窗座標抽樣（裁切共同快取偽標圖）之 DACS 式分輪自訓練；`C1 − C0` 估計**整個 DACS 式分輪套件之淨效應**（不可宣稱單純來自加入無標 target 影像）。
  - **`C2`（固定推論格 target 外窗）**：與 `C1` 採**嚴格相同初始化、source 配方、共同快取偽標圖、更新數、source draw、target 計算與曝光預算**，僅將 target 外窗改為正式推論格固定清單＋每輪洗牌（b）；`C2 − C1` 隔離**共同固定教師圖下之學生外窗取樣政策效應**。
  - **`R1`（Rank 1 額外有標資源參考，獨立並行）**：凍結 P71/P76 配方＋與 `target-dev`/`target-test` 零交集之真實 L8/L9 與非 GoM 有標景，完整紀錄標註與計算成本。
- **固定監測與線上熔斷（Tripwire）**：在**固定 `target-U` sentinel panel** 上，以固定推論算子與操作點，**分別監測老師與學生的預測油面積率**（基準稱「模型初始預測面積率」，不稱真實先驗；固定老師輪次可由學生預測率偵測退化）；同步在**去洩漏之 `source-dev`**（非含 15RVM 洩漏之舊 GoM VAL30）監測退化。偏離（待凍結候選 `[0.3×, 3.0×]`）觸發**暫停診斷**（非直接科學否定）；監測頻率、warmup、連續次數與恢復規則於實驗卡凍結。

### 5.4 雙 Estimand 獨立三分法判定、資源收線與轉向規則
- **評估指標**：獨立 `target-test` 之 `recon` 大小分層 **macro-3 Oil IoU** 為主指標，併報 scene/event-macro、pooled、完整九項、感測器分層、群組層級不確定性與各 seed 失敗。
- **兩個 Estimand 分別獨立判定（嚴禁以 `C2 > C0` 代替外窗政策成立之證據）**：
  - **外窗政策主假說：`C2 − C1`**；**套件增量假說：`C1 − C0`**。
  - 兩者各自事前登記三分法判讀（實務門檻可沿用 `Δ ≥ +.03` 且 `> 2·SE` 為支持；可靠劣化 `Δ ≤ −.03` 且 `|Δ| > 2·SE` 或預定義重複塌縮［如 ≥ 2/3 seed 塌縮／不可恢復退化］為否定本配置；其餘含 underpowered 為**不可判定**），以配對 seed 與獨立群組估計差值 SE，並於正式實驗卡事前固定檢定順序或多重比較處理。
  - **三分法紀律**：不可判定可依事前預算停止投入，**絕不得改寫為「方法無效」**；oracle-ROI 下之獨立群組可靠改善僅支持**條件式分割效益**（不可延伸為自動定位或端到端部署效益），僅有非盲臺灣收益時維持描述性結論。
- **停止本輪自訓練 UDA 的操作條件**：
  1. **G2 依序檢查（原始→BLDA→CBST）仍全部不過**，且無新資料、新表徵或可靠新監督訊號 → 停止（不靠調門檻、loss 或油窗比例重試）。
  2. **`C2 − C1` 可靠劣化** → 否定本配置之外窗政策；**`C1`、`C2` 皆相對 `C0` 判否定本配置，或依事前預算於不可判定下收線** → 收線本輪自訓練套件（不再以取消隨機補救）。
- **與 `R1` 的資源排序規則（不混淆科學否定）**：UDA 未贏過額外有標的 `R1` 不足以否定 UDA 方法本身；惟若 `R1 ≥ 最佳 UDA`，實務資源優先給 `R1`，未來若重啟 UDA 須改以「`R1 底座 + UDA` 對 `R1`」檢定增量。
- **收線後預設轉向**：**11-30 Rank 1 真實跨域資料增補（P71/P76 配方）**，其次為有明確對照之 **Rein-G（CVPR 2024）**。

---

## 六、協商 Provenance 與逐輪收斂紀錄

| 回合 | 參與與立場 | BLOCKING 演變 | 關鍵實質修正 |
|---|---|---|---|
| R0（Host 盲寫） | Antigravity（Neon XHigh）鎖定 `host_r0_initial_idea.md` | — | 拆出四因子；主張 (c) 為確認偏誤放大器且不作主線；建議零訓練閘門＋Rank 1 權衡。 |
| R1（盲提案） | Claude `REVISE`（`B1–B5`）；Codex `REVISE`（`B1–B5`） | 合計 **10 項** | Codex 實碼核正 `uda.py:174` `.968` 為全批純量 `q`、驗證 BLDA (ICML'25)／VFM-UDA++ (ICCVW'25)／Rein++ (TPAMI'26 含 SAM)、補 oracle-ROI 與非 GoM 歷史曝光揭露及最小三臂 `C0/C1/C2`；Claude 點出 source GT-centric 先驗偏移、detail 置中捷徑、每輪洗牌與 Rank 1 對照；主持方核正骨幹為原生 6 波段 Prithvi-EO-2.0（非 RGB VFM）。 |
| R2（候選稿 v1） | Claude `REVISE`（`B1–B4`, `N1–N5`）；Codex `REVISE`（`B1–B8`） | 10 項歸零，新增 **12 項** | 鎖定首輪分輪固定老師（CBST/CRST）與 clean-source Tversky＋target 逐像素加權 CE；G2 門檻定死 `.75`（另報 `.80`）並刪去嚴格單調／最低濾除條件；改候選機制措辭、刪未核實之 `>85%` 空框估計；`c-soft`/`(d)` 降回待立卡假說；新增 G5、固定 sentinel panel Tripwire 與嚴格三分法；R1 與 `target-dev`/`target-test` 互斥納 G0。 |
| R3（候選稿 v2） | Claude **`ACCEPT`**（`[]`，附 `NB#1–3`）；Codex `REVISE`（`R3-B1–B4`） | 12 項歸零，剩 **4 項精度修訂** | Codex 接受首輪固定老師與 `.75` 門檻；修正 G5 為不含 `target-test` 之配對差值 MDE 敏感度分析、明定 ROI 層級共同快取偽標圖、分離加權 $P_w$ 與未加權 FPR 直覺、登記 G2 嘗試順序並拆出 `C2−C1`／`C1−C0` 雙 estimand 獨立三分法。 |
| R4（候選稿 v3） | Antigravity **`ACCEPT`**；Claude **`ACCEPT`**；Codex **`ACCEPT`** | **`[]`（全清）** | 三方對完全同一份候選稿 v3 無保留收斂（無少數意見）。 |

- **Antigravity（主持）**：requested/actual `gemini-4-neon-xhigh`（effort `xhigh`，對話 `0d67d222-c9f3-43e1-8a26-f34e4e81ba10`），無降級。
- **Claude Code**：CLI `2.1.334`；requested/actual `claude-opus-5-5`（`effort: high`）；同 session `c9bfe68b-e5e3-4d46-98b4-df3341115a0c` 四輪（R1 `REVISE` → R2 `REVISE` → R3 `ACCEPT` → R4 `ACCEPT`，`BLOCKING: []`，`CONFIDENCE: MEDIUM`；累計 cost `$1.2320`，無降級；**程序限定**：headless `-p` 模式未獲檔案讀取授權，實碼與行號係依主持方／Codex 核正之衍生信任）。
- **Codex**：CLI `0.174.0`（協商前 `codex_probe.py` PASS，`wc -l=57`）；requested/actual `gpt-6.1-sol`（`model_reasoning_effort="high"`，`danger-full-access`＋唯讀指令）；同 session `01a24a0c-d4c4-7133-902b-746fafea76a7` 四輪（R1 `REVISE` → R2 `REVISE` → R3 `REVISE` → R4 `ACCEPT`，`BLOCKING: []`，`CONFIDENCE: HIGH`；累計 tokens `163,753`，無降級）。
- **原始協商紀錄**：[scratch/triparty_hrda_gtc_teacher_20261206/](file:///root/.gemini/antigravity/brain/0d67d222-c9f3-43e1-8a26-f34e4e81ba10/scratch/triparty_hrda_gtc_teacher_20261206/)（含 `host_r0_initial_idea.md`、`r{1..4}_prompt.txt`、`r{2,3,4}_candidate_v{1,2,3}.md`、`claude_r{1..4}_{raw.json,response.md}`、`codex_r{1..4}_{last.md,stderr.txt}`）。
- **Vault 回寫註記**：依 `30_maintenance.md` §1 與 `40_harness_continuity.md` §6，agy 端無 parity-verified `obsidian-vault-manager` adapter，本輪不直接寫入 `/home/alanyh/obsidian-vault/`；若使用者決定將本共識歸檔至 vault `.agents/decisions/` 與 `log.md`，可交由 Claude／Codex 端 `obsidian-vault-manager` 回寫。

---

## 七、2026-12-06 執行結果（追記；共識本文不改）

- **G0 PASS**：U＝19TDE 整群 107 景，dev 6 群 23 景、test 6 群 22 景；禁止交集 0、覆蓋 100%、P76/P71 曝光 0。
- **G1 REFERENCE_ONLY**：P53 對 dev/test 有曝光，無無洩漏上界。老師 P76 S44 raw argmax 於 target-dev：Oil IoU .112、precision .280、recall .158、per-scene pred/gt 中位 .005（僅數值基線）。
- **G2 FAIL**：P82 v2 FP32 S42 結束後（約 21:47，GPU 鎖釋放）自動執行；source GoM VAL 30 景 21:48–22:19、target-dev 23 景 22:20–22:44、CPU evaluate 22:44–22:52。M1 raw／M2 BLDA／M3 CBST 共 40 個事前登記作業點，無一同時滿足 ①P_w≥.75、③components、④false components、⑤per-scene pred/gt，未選任何方法。最大 P_w：M1 .345（κ=.968，recall ≈.15）；M2 .281（τ=.1；τ=1.0 時 recall .446、component coverage .755、P_w .018、pred/gt 中位 57.7）；M3 .777 僅在 p=.1（recall .044、component coverage .056）。收據 `/home/alanyh/oil_dataset/new/_p83_hrda_uda_gate_audit_20261206/g2/teacher_P76_S44/g2_receipt.json`（sha256 5f80424cce3b4a1f1cc0304ee043598b8321f565b8111871db3bf54d712a4e11）。
- **G3**：C2 不具優先理由（含油 detail 曝光 −11～−13%，元件包含 −2.2～−2.6pp，重複率 98% vs 74%）。偽油／假油曝光未測。
- **G5**：Δ=.03 時 power 僅 .08–.34，C2−C1 的 MDE80 全部 >.10，實質 underpowered。
- **處置**：依 §5.4 停止條件 1，HRDA 原生 UDA 路線止於 G2；不建 target-U 偽標籤快取、不調門檻救援、不訓練。預設轉 11-30 Rank 1，**待使用者裁決**。
- 程式與 README（含 G2 結果節）：GT_expand `analysis/p83_hrda_uda_gate_audit_20261206/`；摘要 `/home/alanyh/oil_dataset/new/_p83_hrda_uda_gate_audit_20261206/p83_gate_summary.json`。

---

## 八、2026-12-06 使用者覆寫 → P84（追記；共識本文不改）

- 使用者 12-06 明確覆寫 §七 處置（止於 G2、轉 Rank 1）：「我還是我們完整跑一下一整個架構看看」；不救 G2 門檻，改以暖啟動 P76 S44 的整包 HRDA 原生 UDA 單 seed 實跑，記為 **P84**，經 Codex／agy 三方審（R2 ACCEPT）後凍結並 launch（只到 predict）。
- 啟動紀錄見 [[20261206_P84_HRDA原生UDA套P76_S44_啟動]]。G2 FAIL 結論與本共識 v3 的停止條件本身不變、不作廢；P84 是使用者覆寫下的探索，結果標註需對照 G2 FAIL 一併解讀。
