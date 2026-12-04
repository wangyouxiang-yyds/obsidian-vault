---
date: 2026-11-11
type: model
tags: [lfmda, segformer, pcd, sam, domain-adaptation]
validity: current
---

# LFMDA 模型路線

## 架構與資料角色

這條線以六波段 SegFormer-B2 student 作 source-only 分割，再測固定 teacher／PCD 偽標籤及 SAM 區域的 LRH 自訓練。P37–P43 的 GT-centric 與 P49 的 ROI 資料、teacher、target 入口不同，沒有單一代表整條線的 checkpoint。來源：[P37 source-only](../experiments/20261101_P37_LFMDA_SegFormerB2_sourceonly_結果.md)、[P49 ROI](../experiments/20261110_P49_LFMDA搬到ROI_三seed_執行紀錄.md)。

## 已有結果

| 範圍與版本 | 結果及判讀 |
|---|---|
| P37 GoM source-only、臺灣 19 張 GT-aware，單 seed | final pooled OilIoU 0.3563；可作該流程後續基準，仍是單次描述。[P37](../experiments/20261101_P37_LFMDA_SegFormerB2_sourceonly_結果.md) |
| P38/P39 DINOv2 teacher、warmup/PCD、SAM/LRH | 兩階段完成；正式卡判 `not improved`，只適用於該版本與口徑。[P38](../experiments/20261103_P38_LFMDA_warmupPCD_結果.md)、[P39](../experiments/20261103_P39_LFMDA_stage2_SAM_LRH_結果.md) |
| P40–P43 六波段、固定 P15 teacher、臺灣 GT-aware | P41 T3 單 seed 24 張 OilIoU 0.4906；同 seed P42 0.4786，P43 補 seed 的 Stage 2 也未建立改善。此處是歷史 GT-aware 口徑。[P41](../experiments/20261104_P41_LFMDA_PCD_固定P15teacher_執行紀錄.md)、[P42](../experiments/20261104_P42_LFMDA_stage2_from_P41_T3_執行紀錄.md)、[P43](../experiments/20261105_P43_LFMDA流程補seed穩定性_執行紀錄.md) |
| P49 P44 ROI 資料、H1′ teacher、三 seed | 臺灣 24 張 GT 衍生 ROI 的 run 內 pooled OilIoU Stage 2 final 為 0.307／0.422／0.336；大林兩張主導全體值，其他 22 張與 Landsat 表現不足，且 Stage 1 有 seed 塌縮。這是 transductive、描述性結果。[P49](../experiments/20261110_P49_LFMDA搬到ROI_三seed_執行紀錄.md) |
| P77 HRDA 師生 PCD-enc、P76 stem V3+ 底座、單 seed S42 對 P76 S42 | 判 `undetermined`：臺灣其他 22 Δ +.035、大林 Δ −.356（護欄未過）；單 seed、臺灣非盲。[P77](../experiments/20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果.md) |

GT-aware 與 ROI 的區域、重建與取樣算子不同，分數不能互排；單 seed 差異不能歸因於架構。已測設定下的 SAM/LRH 多有擦除油預測的風險，並不證明其他 SAM 或域適應方法無效。12-03 的 SAM Stage 2 離線檢查（不訓練、GoM VAL30 窗，老師 P71 S43）進一步顯示：原版 ViT-H 的 AMG 在 95 窗中 71 窗只切出 1 個區域（與 P39 的單區域機制相同，LRH 退化成整窗多數決，thin8 擦掉 3,471 個真油像素），prompt 式補油的新增像素 precision 僅 .014–.029（門檻 .60），所有 SAM 組判「未顯示有用」，Stage 2 SAM 維持關閉；限制為單老師 seed、窗抽樣用 GT、只測 ViT-H、GoM 不等於臺灣，見 [[20261203_SAM_Stage2_離線檢查_GoM_VAL30_未顯示有用_結果]]。P49 沒有改變 [P44 自然比例基線](Prithvi_DeepLabV3.md) 的地位。

## Stage 1 訊號與教師診斷

P49 的 Stage 1 以 source GT 和 target 教師訊號一起做 PCD。固定 H1′ S43 教師提供無 TTA 的硬類別、τ=.9 信心篩選與 ignore，以及第 23 層原型特徵。Stage 2 才使用另外生成的 TTA 軟標籤快取。P49 把臺灣測試影像納入適配，解讀範圍為 transductive。CPU 譜系查核確認 GoM v6 VAL30 同時有 P15 S42 與 H1′ S43 的訓練／選模曝光，且供 ctx 選模。此集合僅供描述性診斷。依據 [[20261119_LFMDA_ctx_研究方向與教師稽核_共識]]。

2026-11-22 固定 K2、K4 S42 權重在 P53 非 GoM VAL 24 景各一個中位 ROI patch 做配對前向。兩組都能從融合 logits 產生 τ=.9 偽標籤。有效像素接受率為 99.9893%／99.9705%，以 P49 的 32×32 像素格及 75% 多數門檻降格後，各僅 2／1,536 個油格。融合路徑的 256 通道特徵無法直接餵入預期 1024 通道的 P49 PCD 原型介面。現有 1024 通道 layer-23 tap 位於融合前。這批單 seed ROI 資料只支持訊號診斷，教師優劣仍不可判定。依據 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]。

在 P49 歷史臺灣 24 景 target ROI 母池均勻抽 512 窗，固定 K2／K4 S42 以 τ=.90 前向後，含至少一個 32×32、75% 多數偽油格的窗為 7／512（1.367%）和 9／512（1.758%）。兩組 Wilson 95% 上界均低於事前 15.9104% 基準，支持現有取窗方式下 target 偽油格供應稀少。兩組接受率仍超過 99.99%。本輪臺灣 GT 封存，教師準確度與學生效益仍待驗證。依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]。

2026-11-23 P64 Stage 1（ctx K2／K4 學生＋固定 H1′ S43 老師，PCD 包 vs CTRL，單 seed S42，各 40,000 步，transductive）：臺灣 pooled OilIoU（大林／其他22／All24）K2 CTRL .386/.239/.296、PCD .634/.167/.395；K4 CTRL .763/.218/.530、PCD .598/.183/.383。凍結判定 K2 不可判定、K4 pilot 負向，PCD 未顯示改善；估計量為 PCD 包整體。GoM VAL 老師看過，不作正向證據。見 [[wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]。Stage 2 未 launch。

P77（HRDA 師生 LFMDA Stage 1，PCD-enc λ=1；老師 P76 S43 best 凍結、學生 P76 stem V3+ 配方 S42 冷啟動，底座為使用者 2026-12-02 裁決，不是 stem 已證明較好）已於 2026-12-02 結案，判 `undetermined`（單 seed、對歷史參考 P76 S42）：臺灣 pooled OilIoU 其他 22 .373 vs .337（Δ +.035，過 +.03 門檻，增益來自 FP 減少、集中在少數景）、大林 2 .271 vs .627（Δ −.356，大林護欄 −.05 未過）、全 24 .319 vs .477；GoM VAL macro-3 .352 vs .339（Δ +.013）。PCD 讓學生在臺灣整體變保守，PCD 目標油格約 70–90% 來自大林兩景卻是大林受損最重；G5 未過（其他 22 陽性足跡 14＜16）由使用者覆寫照跑。這是臺灣非盲、單 seed 的描述，不建議據此排配對 CTRL，後續方向待使用者決定。事後診斷（12-02 晚）更正：其他 22 的 +.035 不成立（P77 .373 在 P76 三 seed .337–.399 內，λ=0 重跑 D1 為 .343），後段變保守也非 PCD 造成（P76 S42 自身 GoM recall 後段亦降）；大林崩壞確為 PCD 造成（D1 大林 .748 vs P77 .271），機制為 PCD 使 HR 分支在大林油上變對、但共用 encoder 的 LR context 分支翻成背景、融合≈LR 而整窗漏判，LR 為何翻未證實（假說：PCD 只約束 HR 尺度特徵）；僅一次重複 run、大林 GT 非盲。12-03 修復 A 階段（零訓練診斷，三方判讀）：RC2（分支 BN）未達、RC1（encoder 推向背景）不可判定（A3 交叉模型在 GoM 全判油，不可採信；A4 旁證不支持 encoder 推向背景）、RC3（共同 clip）僅 step 0 局部達線（27.4%）、step 8000 為 1.2%，翻轉原因仍未證實；建議不進 B。12-03 第一步 S44 配對（使用者授權、學生 S44 λ=0 vs λ=1 皆 VE2）：大林 .736 vs .115（S42 為 .748 vs .271），大林崩壞在兩個學生 seed（S42、S44）同 seed 配對皆重現，哪個實作因素造成仍未定；其他22 配對 +.036／+.030 兩 seed 同號但 n=2、臺灣非盲，不算增益證據；PCD 兩 seed 都變保守；下一步第二步（S42 一次改一個實作因素）已被路線 X 取代；12-03 P80 路線 X 的 M0（G5 覆寫、不讀臺灣 GT）中老師 GoM 參照閘未過（凍結 G6 單一油原型在 GoM VAL 油格僅 58.8% δ>0，門檻 75%），判 Tier-1 工程 no-go、X 組未訓練，結論為「凍結 G6 單一原型當固定參照的前提在本資料不成立」，不是路線 X 或 PCD 的否定，下一步待使用者裁決（見 [[20261203_P80_路線X_M0_老師G6參照閘未過_TierNoGo_結果]]）。使用者覆寫該閘後，12-03 P80 M1（S42 單 seed、M0 老師參照覆寫＋G5 覆寫的有界探索、未讀臺灣 GT）判 `X_passes_M1`：X 組在大林 dropped 區 LR 未翻背景（50QRK 15.5、51QTE 14.3；原版 PCD 為 −7 到 −13）、機制 G +.217（All）／+.243（Non-Dalin），但對老師 G6 原型違反率仍 .38／.44、油 attention a_o 為 CTRL 的 4–5 倍須監看；12-04 04:27 P80 M2（S42 單 seed、有界探索、臺灣非盲；CTRL／X 各 40k 步，封存前重驗全過）判 `X_stops_at_M2`：臺灣 pooled OilIoU（大林／其他22／全24）X .713／.383／.547、CTRL .620／.354／.496（Δ +.093／+.0286／+.051；參照 P76 S42 .627／.337／.477、P77 原版 PCD .271／.373／.319）；GoM macro-3 X .370 vs CTRL .377（Δ −.006）。其他22 Δ +.0286 差 .0014 未達 +.03 門檻，條件式 3-seed 未啟動（EXIT=5）。**目前現況：路線 X 已依共識收線；原版 PCD 的大林崩壞已修復（大林 .271→.713）；其他22 的 +.0286 在 seed 間 SD（約 .031）內且 X 判油偏多（pred/gt 1.46），不能據此判定增益；重開須結構性改變或由使用者裁決，PCD 線去留待使用者裁決**（見 [[20261204_P80_路線X_M2_X止步_大林修復_其他22未達門檻_結果]]、[[20261203_P80_路線X_M1_X組通過_止血與機制_結果]]）。依據 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]；底座裁決見 [[20261201_P79_V3plus_tap5反卷積_設計草稿討論_使用者裁決與agy審查]] §12。

## 變更紀錄

- 2026-11-11｜把 P37–P49 的不同資料制度收回同一模型主題｜依據 [[20261101_P37_LFMDA_SegFormerB2_sourceonly_結果]]、[[20261110_P49_LFMDA搬到ROI_三seed_執行紀錄]]
- 2026-11-19｜釐清 P49 Stage 1 target 路徑、Stage 2 快取與歷史教師的資料曝光｜依據 [[20261119_LFMDA_ctx_研究方向與教師稽核_共識]]
- 2026-11-22｜更新 K2／K4 固定教師的偽標籤診斷與 PCD 特徵介面限制｜依據 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]
- 2026-11-22｜補足 P49 實際臺灣 target 池的偽油格供應判定｜依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]
- 2026-11-23｜追加 P64 Stage 1（ctx 學生 PCD）臺灣結果：PCD 未顯示改善｜依據 [[wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]
- 2026-12-02｜補 P77 底座改 P76 stem 版 V3+（使用者裁決，準備中）｜依據 [[20261201_P79_V3plus_tap5反卷積_設計草稿討論_使用者裁決與agy審查]] §12
- 2026-12-02｜P77 段由「準備中」改為結案：判 undetermined（其他 22 +.035、大林 −.356）；已有結果表加列｜依據 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]]
- 2026-12-02｜P77 段補事後診斷：其他 22 增益不成立、大林崩壞為 PCD 造成（LR 分支翻背景，原因未證實）｜依據 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]] §10
- 2026-12-03｜P77 段補第一步 S44 配對：大林崩壞在 S42、S44 兩個學生 seed 同 seed 配對皆重現（.736 vs .115），實作因素仍未定｜依據 [[20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果]] §12
- 2026-12-03｜P77 段補修復 A 階段判讀：RC2 未達、RC1 不可判定、RC3 局部達線，LR 翻轉原因仍未證實｜依據 [[20261202_P77修復_三方共識_A診斷B單一修法]] §7
- 2026-12-03｜P77 段補 P80 路線 X M0 結果：老師 G6 參照閘未過、X 未跑，單一固定原型前提不成立；第二步提案被取代｜依據 [[20261203_P80_路線X_M0_老師G6參照閘未過_TierNoGo_結果]]
- 2026-12-03｜補 SAM Stage 2 離線檢查：所有 SAM 組未顯示有用、AMG 單區域機制與 P39 相同、Stage 2 SAM 維持關閉｜依據 [[20261203_SAM_Stage2_離線檢查_GoM_VAL30_未顯示有用_結果]]
- 2026-12-03｜P77 段補 P80 M1 結果：路線 X 在 S42 通過 M1（止血成立、機制 G 成立），臺灣 IoU 效果未知，M2 待授權｜依據 [[20261203_P80_路線X_M1_X組通過_止血與機制_結果]]
- 2026-12-04｜P77 段補 P80 M2 結果：路線 X 依共識收線（X_stops_at_M2），大林崩壞已修復，其他22 +.0286 未達門檻且在 seed 變異內，不能判定｜依據 [[20261204_P80_路線X_M2_X止步_大林修復_其他22未達門檻_結果]]
