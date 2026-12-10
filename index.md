# 油汙偵測研究 Wiki — 目錄

> 每個內容頁面一行；此頁只幫你找到筆記，不承載最新數字或執行狀態。研究即時狀態見 `.agents/handoff.md` 與 institution `research/oil_spill_project_status.md`。

## 研究問題與資料有效性

- [研究問題與未解事項](wiki/concepts/研究問題與未解事項.md) — 研究問題、已有證據與尚待驗事項的導覽。
- [來源分折與封存測試](wiki/datasets/來源分折與封存測試.md) — GoM 三折分案及選模口徑、全球來源草案與封存測試邊界。

## 實驗紀錄

- [P76 S42 HR特徵t-SNE探索預覽](wiki/experiments/20261208_P76_S42_HR特徵tSNE_探索預覽.md) — 質性視覺診斷的特徵接層、抽樣與證據限制。
- [P82 S42 Taiwan24 描述性外部評估補充記錄](wiki/experiments/20261206_P82_S42_Taiwan24描述性外部評估_補充記錄.md) — 臺灣ROI、固定dev5與P22 patch readout完整結果，附各scope及背景proxy限制。
- [P82 D2LS S42 FP32 完成：單 seed VAL 結果](wiki/experiments/20261206_P82_D2LS_S42_FP32完成_單seed_VAL結果.md) — 固定訓練與六範圍完整結果；單 seed 選模評估的證據範圍與限制。
- [P82 S42 AMP 非有限梯度技術中止](wiki/experiments/20261206_P82_S42_AMP非有限梯度_技術中止.md) — 首次嘗試的工程失敗、保留證據與恢復範圍；非科學結案。
- [P66 GT-centric K4 S42 結果](wiki/experiments/20261123_P66_GTcentric_K4低於歷史容忍_結果.md) — GoM 歷史容忍判定、誤報診斷及臺灣影像推論收據。
- [LFMDA × ctx K2／K4 S42 臺灣 target 油格稽核結果](wiki/experiments/20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果.md) — 既有臺灣 target ROI 取樣下的偽油格供應。
- [LFMDA × ctx K2／K4 S42 零訓練教師稽核結果](wiki/experiments/20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果.md) — 配對偽標籤、資料隔離和 PCD 特徵介面檢查。
- [20261113_P52_GoM_stratval_macro3_結果](wiki/experiments/20261113_P52_GoM_stratval_macro3_結果.md) — P52 GoM-only 分層 VAL＋macro-3 三 seed 的結果與判定邊界。
- [20261119_P58_HRDA式監督多解析度_不可判定_結果](wiki/experiments/20261119_P58_HRDA式監督多解析度_不可判定_結果.md) — P58 HRDA 式整包單 seed 對 ctx K2 S42 的 VAL 判定與臺灣描述性對照。
- [20261124_P70_HRDA式滑窗取樣_事前設計](wiki/experiments/20261124_P70_HRDA式滑窗取樣_事前設計.md) — P70 事前設計與結果：HRDA 式 H-B 只改訓練取樣為推論格全組合滑窗，單 seed 判 inconclusive。
- [20261127_P71補seed_S43_S44_inconclusive_結果](wiki/experiments/20261127_P71補seed_S43_S44_inconclusive_結果.md) — P71 補 seed S43／S44 vs P70 同 seed，判 inconclusive。
- [20261126_P71_GTcentric_LR窗置中_pilot負向_結果](wiki/experiments/20261126_P71_GTcentric_LR窗置中_pilot負向_結果.md) — P71 HRDA H-B 訓練 LR 窗改 GT 置中清單政策，單 seed 對 P70 S42 判 pilot 負向（不可歸因置中本身）。
- [20261125_P70補seed_S43_S44_事前設計](wiki/experiments/20261125_P70補seed_S43_S44_事前設計.md) — P70 補 seed S43／S44 事前設計與結果（探索性、主分類只用新 seed vs P59 S42；11-26 完成，判 inconclusive）。
- [20261126_P72_HRDA_HA512滑窗三seed_vs_P70_事前設計](wiki/experiments/20261126_P72_HRDA_HA512滑窗三seed_vs_P70_事前設計.md) — P72 HRDA H-A（context 512）沿用 P70 滑窗，三 seed vs P70 H-B 1024；FROZEN v1，事前設計；已完成，結果見下行。
- [20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_事前設計](wiki/experiments/20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_事前設計.md) — P73（H1-A-v3，ctx K4 特徵融合＋共享 LR 窗）S42 單 seed pilot 事前設計；FROZEN v1，已完成。
- [20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_結果](wiki/experiments/20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_結果.md) — P73 S42 結果：品質在容忍內、推論成本約 K4 的 .529 倍，分類值得考慮補 seed（非方法支持）。
- [20261128_P72_HRDA_HA512滑窗三seed_no_decisive_difference_結果](wiki/experiments/20261128_P72_HRDA_HA512滑窗三seed_no_decisive_difference_結果.md) — P72 H-A 512 滑窗三 seed vs P70 H-B 1024 三 seed，GoM VAL 判 no_decisive_difference，工程選擇 512。
- [20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_事前設計](wiki/experiments/20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_事前設計.md) — P74 P70 H-B 底模＋分波段底噪尺度訓練雜訊，單 seed S42 pilot 事前設計；已完成，結果見下行。
- [20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_inconclusive_結果](wiki/experiments/20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_inconclusive_結果.md) — P74 S42 pilot vs P70：ΔM −.019、Δ_dep −.012，判 inconclusive；臺灣未評，補 seed 未授權。
- [20261128_P75_HRDA_HA512_GT置中_三seed_事前設計](wiki/experiments/20261128_P75_HRDA_HA512_GT置中_三seed_事前設計.md) — P75 HRDA H-A 512 GT 置中訓練 context 窗三 seed vs P72 滑窗，補齊 2×2；FROZEN v1，已完成，結果見下一行。
- [20261129_P75_HRDA_HA512_GT置中_三seed_no_decisive_difference_結果](wiki/experiments/20261129_P75_HRDA_HA512_GT置中_三seed_no_decisive_difference_結果.md) — P75 H-A 512 GT 置中三 seed vs P72 滑窗，GoM VAL 判 no_decisive_difference；含 P70／P71／P72／P75 2×2 總表。
- [20261130_P76_P71加V3+像素stem三seed_inconclusive_結果](wiki/experiments/20261130_P76_P71加V3+像素stem三seed_inconclusive_結果.md) — P76 P71＋V3+ 像素 stem 三 seed vs P71 同 seed，thin8 判 inconclusive；臺灣非盲；附 attention 整景遠處 FP 診斷（事後探索）。
- [20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果](wiki/experiments/20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果.md) — P79 P71＋V3+（low-level 由 Prithvi tap 5＋反卷積）三 seed vs P71／P76，thin8 兩項皆 inconclusive；臺灣非盲描述；V3+ low-level 支線收線。
- [20261203_SAM_Stage2_離線檢查_GoM_VAL30_未顯示有用_結果](wiki/experiments/20261203_SAM_Stage2_離線檢查_GoM_VAL30_未顯示有用_結果.md) — 不訓練的離線診斷（0-45）：原版 SAM ViT-H 修補 P71 S43 老師偽標籤，LRH 與補油組在 thin8 四條件全未過（補油像素 precision .014–.029、LRH 擦掉真油、95 窗 71 窗單區域同 P39），t5 門檻可取代；Stage 2 SAM 維持關閉；限制含單老師 seed、窗抽樣用 GT、只測 ViT-H。
- [20261206_P81_PCD改Tversky_大林仍崩_單seed_pilot_結果](wiki/experiments/20261206_P81_PCD改Tversky_大林仍崩_單seed_pilot_結果.md) — P81：PCD 損失改逐域 Tversky 單 seed pilot，大林仍崩、其他22 無增益；有界探索、臺灣非盲、單 run。
- [20261205_P80_路線X_3seed_Inconclusive_結果](wiki/experiments/20261205_P80_路線X_3seed_Inconclusive_結果.md) — P80 路線 X 3-seed（S42／S44／S45）判 Inconclusive：大林崩壞修復、其他22 三 seed 同號增益但大林下界未過；覆寫下的有界探索、臺灣非盲。
- [20261204_P80_路線X_M2_X止步_大林修復_其他22未達門檻_結果](wiki/experiments/20261204_P80_路線X_M2_X止步_大林修復_其他22未達門檻_結果.md) — P80 路線 X M2：S42 單 seed 判 X_stops_at_M2；大林崩壞修復，其他22 未達 3-seed 門檻且在 seed 變異內，依共識收線；有界探索、臺灣非盲。
- [20261203_P80_路線X_M1_X組通過_止血與機制_結果](wiki/experiments/20261203_P80_路線X_M1_X組通過_止血與機制_結果.md) — P80 路線 X（PCD 本體修繕）M1：S42 單 seed 判 X_passes_M1（止血與機制成立）；覆寫下的有界探索、未讀臺灣 GT，臺灣 IoU 未知，M2 待授權。
- [20261203_P80_路線X_M0_老師G6參照閘未過_TierNoGo_結果](wiki/experiments/20261203_P80_路線X_M0_老師G6參照閘未過_TierNoGo_結果.md) — P77 路線 X（PCD 本體修繕）M0：M0-a 24/24 通過，M0-b 老師 GoM 參照閘未過（油格 δ>0 58.8%<75%），判 Tier-1 工程 no-go、X 組未訓練；結論限於「凍結 G6 單一原型當固定參照的前提不成立」，非路線 X 否定；G5 覆寫探索、不讀臺灣 GT。
- [20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果](wiki/experiments/20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果.md) — P77 LFMDA Stage 1（HRDA 師生 PCD-enc，P76 stem V3+ 底座）單 seed vs P76 S42，判 undetermined；臺灣非盲
- [20261119_P59_HRDA式監督多解析度H-B_不可判定_結果](wiki/experiments/20261119_P59_HRDA式監督多解析度H-B_不可判定_結果.md) — P59 HRDA 式 H-B（context 1024）單 seed 對 ctx K4 S42 的 VAL 判定與臺灣描述性對照。
- [20261122_P62-D4_老師stride檢查_結果](wiki/experiments/20261122_P62-D4_老師stride檢查_結果.md) — P62-D4 不訓練檢查：P59 固定模型改外層 stride，precision 落差主要來自 20210609 15RVM 單張。
- [20261122_P62-D2_老師偽油錯誤類型_blob_dominant_結果](wiki/experiments/20261122_P62-D2_老師偽油錯誤類型_blob_dominant_結果.md) — P62-D2 不訓練分析：GoM VAL 上 P59 老師 τ 偽油 FP 多離 GT 超過 16 px（整塊誤判為主，僅描述）。
- [20261122_P62-D1_BN與教師偽標籤稽核_結果](wiki/experiments/20261122_P62-D1_BN與教師偽標籤稽核_結果.md) — P62-D1 不訓練稽核：重估 BN 對臺灣判油面積影響小；P59 教師 τ 偽油 precision .532。
- [20261122_P62-D0_CE_source-only診斷_不可判定_結果](wiki/experiments/20261122_P62-D0_CE_source-only診斷_不可判定_結果.md) — P62 診斷：CE source-only 冷啟動 2 VE 的 GoM VAL，事前判定不可判定；P63 老師 detail/stride 待決。
- [20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果](wiki/experiments/20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果.md) — P61 v2 H-A（HRDA＋自我訓練 UDA）單 seed 對 P58 H-A S42 的判定與臺灣 transductive 描述。
- [20261115_P54_CROMA_global_結果](wiki/experiments/20261115_P54_CROMA_global_結果.md) — P54 CROMA-L＋DLV3 接 P53 全球流程單 seed 結果（VE1 後塌縮；大林 worth_more_seeds）。
- [20261117_P55_seed擴充_三折各3seed_描述性_結果](wiki/experiments/20261117_P55_seed擴充_三折各3seed_描述性_結果.md) — P55 每折補 S43／S44（9 run）的描述性結果，補充折間差與訓練長度。
- [20261116_P55_GoM_v1三折CV_描述性_結果](wiki/experiments/20261116_P55_GoM_v1三折CV_描述性_結果.md) — P55 GoM v1 大小平衡三折 CV 描述性結果（折間差 .056、最終模型 F3）。
- [20261115_P53_global_stratval_結果](wiki/experiments/20261115_P53_global_stratval_結果.md) — P53 自然比例全球 baseline＋分層 VAL＋macro-3 三 seed 結果（2/3 塌縮，不可判定）。
- [20261114_ctx_k2k4_補seed_探索性佐證_結果](wiki/experiments/20261114_ctx_k2k4_補seed_探索性佐證_結果.md) — context k2/k4 補 S43／S44 的結果：探索性 fresh-seed 佐證，15RVM 以外未獲支持。
- [20261112_ctx_k2k4_v6_pilot_不可判定_結果](wiki/experiments/20261112_ctx_k2k4_v6_pilot_不可判定_結果.md) — 固定倍率 context 單 seed pilot 的結果與判定邊界。
- [三策略比較實驗計畫](wiki/experiments/三策略比較實驗計畫.md) — 實驗方法、結果與解讀限制。
- [20261110_P50_H1prime_UperNet_三seed_執行紀錄](wiki/experiments/20261110_P50_H1prime_UperNet_三seed_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261110_P49_LFMDA搬到ROI_三seed_執行紀錄](wiki/experiments/20261110_P49_LFMDA搬到ROI_三seed_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261109_ROI_probe_既有LFMDA模型套ROI3840_執行紀錄](wiki/experiments/20261109_ROI_probe_既有LFMDA模型套ROI3840_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261109_P48_H1prime與P44補seed_結果](wiki/experiments/20261109_P48_H1prime與P44補seed_結果.md) — HNM 與自然比例三 seed 的穩定性及判讀。
- [20261109_P47_SpectralGPT_ROI_結果](wiki/experiments/20261109_P47_SpectralGPT_ROI_結果.md) — SpectralGPT+ 接 ROI 的單 seed 結果與限制。
- [20261108_P46_HNM_SI大圖版_結果](wiki/experiments/20261108_P46_HNM_SI大圖版_結果.md) — HNM 組裝 gate、版本修訂與臺灣對照。
- [20261107_P45_固定含油窗數_結果](wiki/experiments/20261107_P45_固定含油窗數_結果.md) — 固定 k 個含油窗的選擇、結果與感測器觀察。
- [20261106_P44_ROI自然比例基線_結果](wiki/experiments/20261106_P44_ROI自然比例基線_結果.md) — ROI 自然比例流程的首次結果與判定。
- [20261105_P43_LFMDA流程補seed穩定性_執行紀錄](wiki/experiments/20261105_P43_LFMDA流程補seed穩定性_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261104_P42_LFMDA_stage2_from_P41_T3_執行紀錄](wiki/experiments/20261104_P42_LFMDA_stage2_from_P41_T3_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261104_P41_LFMDA_PCD_固定P15teacher_執行紀錄](wiki/experiments/20261104_P41_LFMDA_PCD_固定P15teacher_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261104_P40_LFMDA_6波段_執行紀錄](wiki/experiments/20261104_P40_LFMDA_6波段_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20261103_P39_LFMDA_stage2_SAM_LRH_結果](wiki/experiments/20261103_P39_LFMDA_stage2_SAM_LRH_結果.md) — 實驗方法、結果與解讀限制。
- [20261103_P38_LFMDA_warmupPCD_結果](wiki/experiments/20261103_P38_LFMDA_warmupPCD_結果.md) — 實驗方法、結果與解讀限制。
- [20261101_P37_臺灣24景補充_LaneB結果](wiki/experiments/20261101_P37_臺灣24景補充_LaneB結果.md) — 實驗方法、結果與解讀限制。
- [20261101_P37_LFMDA_SegFormerB2_sourceonly_結果](wiki/experiments/20261101_P37_LFMDA_SegFormerB2_sourceonly_結果.md) — 實驗方法、結果與解讀限制。
- [20261030_P36_結果](wiki/experiments/20261030_P36_結果.md) — 實驗方法、結果與解讀限制。
- [20261030_P35_LFMDA凍結原型教師可行性_事前卡](wiki/experiments/20261030_P35_LFMDA凍結原型教師可行性_事前卡.md) — 實驗方法、結果與解讀限制。
- [20261028_P30_StageIII結果與診斷](wiki/experiments/20261028_P30_StageIII結果與診斷.md) — 實驗方法、結果與解讀限制。
- [20261026_DADS_SAM_全資料排除臺灣_臺灣19張](wiki/experiments/20261026_DADS_SAM_全資料排除臺灣_臺灣19張.md) — 實驗方法、結果與解讀限制。
- [20261024_P27_Wakashio比值診斷_否定單一比值優先Stage2候選](wiki/experiments/20261024_P27_Wakashio比值診斷_否定單一比值優先Stage2候選.md) — 實驗方法、結果與解讀限制。
- [20261024_DADS_SAM_Tversky_全資料3fold](wiki/experiments/20261024_DADS_SAM_Tversky_全資料3fold.md) — 實驗方法、結果與解讀限制。
- [20261019_DADS_SAM_公開碼loss_全資料3fold](wiki/experiments/20261019_DADS_SAM_公開碼loss_全資料3fold.md) — 實驗方法、結果與解讀限制。
- [20261016_DADS_SAM_B_只換loss_三seed_與B無可分辨差異](wiki/experiments/20261016_DADS_SAM_B_只換loss_三seed_與B無可分辨差異.md) — 實驗方法、結果與解讀限制。
- [20261015_DADS_SAM_B_公開碼訓練設定_三seed_臺灣皆低於B範圍](wiki/experiments/20261015_DADS_SAM_B_公開碼訓練設定_三seed_臺灣皆低於B範圍.md) — 實驗方法、結果與解讀限制。
- [20261014_DADS_SAM_B_公開碼訓練設定_臺灣低於B三seed範圍](wiki/experiments/20261014_DADS_SAM_B_公開碼訓練設定_臺灣低於B三seed範圍.md) — 實驗方法、結果與解讀限制。
- [20261011_P25_HNM背景替換在臺灣終點無效_GoM否定_全球不可判定](wiki/experiments/20261011_P25_HNM背景替換在臺灣終點無效_GoM否定_全球不可判定.md) — 實驗方法、結果與解讀限制。
- [20261011_DADS_SAM_GoM_only_正式C與B_皆不可判定](wiki/experiments/20261011_DADS_SAM_GoM_only_正式C與B_皆不可判定.md) — 實驗方法、結果與解讀限制。
- [20261005_台灣預測線寬量測與2x放大推論試探](wiki/experiments/20261005_台灣預測線寬量測與2x放大推論試探.md) — 實驗方法、結果與解讀限制。
- [20261004_P16_vs_P21_Tversky舊圖比較](wiki/experiments/20261004_P16_vs_P21_Tversky舊圖比較.md) — 實驗方法、結果與解讀限制。
- [20260925_P18_台灣holdout比例19_21_23_不可判定](wiki/experiments/20260925_P18_台灣holdout比例19_21_23_不可判定.md) — 實驗方法、結果與解讀限制。
- [20260915_P14_GoM_vs_NonGoM_full_ablation_主端點未計](wiki/experiments/20260915_P14_GoM_vs_NonGoM_full_ablation_主端點未計.md) — 實驗方法、結果與解讀限制。
- [20260913_P13海域來源敏感度_只部分回答](wiki/experiments/20260913_P13海域來源敏感度_只部分回答.md) — 實驗方法、結果與解讀限制。
- [20260904_P10油背像素比例六點格_峰位辨識但增益不足](wiki/experiments/20260904_P10油背像素比例六點格_峰位辨識但增益不足.md) — 實驗方法、結果與解讀限制。
- [20260831_週結_背景patch配額三部曲P7P8P9](wiki/experiments/20260831_週結_背景patch配額三部曲P7P8P9.md) — 實驗方法、結果與解讀限制。
- [20260831_P9油背像素比例bracket_inconclusive與凹性發現](wiki/experiments/20260831_P9油背像素比例bracket_inconclusive與凹性發現.md) — 實驗方法、結果與解讀限制。
- [20260827_P7背景patch配額政策實驗_r12_null與機制發現](wiki/experiments/20260827_P7背景patch配額政策實驗_r12_null與機制發現.md) — 實驗方法、結果與解讀限制。
- [20260806_P4操作點決策閾值_實質null](wiki/experiments/20260806_P4操作點決策閾值_實質null.md) — 實驗方法、結果與解讀限制。
- [20260805_巨型場景診斷與P4操作點實驗](wiki/experiments/20260805_巨型場景診斷與P4操作點實驗.md) — 實驗方法、結果與解讀限制。
- [20260731_ASPP_rate適配實驗](wiki/experiments/20260731_ASPP_rate適配實驗.md) — 實驗方法、結果與解讀限制。
- [20260724_Focal_Tversky小圖實驗可行性評估](wiki/experiments/20260724_Focal_Tversky小圖實驗可行性評估.md) — 實驗方法、結果與解讀限制。
- [20260718_訓練不可重現根因與決定性修復](wiki/experiments/20260718_訓練不可重現根因與決定性修復.md) — 實驗方法、結果與解讀限制。
- [20260716_資料溯源洩漏與評估合約v1](wiki/experiments/20260716_資料溯源洩漏與評估合約v1.md) — 實驗方法、結果與解讀限制。
- [20260709_baseline錯誤分析_GT過寬與方向二降級](wiki/experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) — 實驗方法、結果與解讀限制。
- [20260708_JM距離判別髒資料可行性診斷](wiki/experiments/20260708_JM距離判別髒資料可行性診斷.md) — 實驗方法、結果與解讀限制。
- [20260702_波段選擇消融實驗規劃](wiki/experiments/20260702_波段選擇消融實驗規劃.md) — 實驗方法、結果與解讀限制。
- [20260702_CV_358clean_gt_expand_進行中](wiki/experiments/20260702_CV_358clean_gt_expand_進行中.md) — 實驗方法、結果與解讀限制。
- [20260614_DeepRX_EM_v3_全場景實驗總結](wiki/experiments/20260614_DeepRX_EM_v3_全場景實驗總結.md) — 實驗方法、結果與解讀限制。
- [20260613_iForest_LocalContrast_B4B8B11_全場景實驗總結](wiki/experiments/20260613_iForest_LocalContrast_B4B8B11_全場景實驗總結.md) — 實驗方法、結果與解讀限制。
- [20260607_iForest_Pipeline精簡化與全場景執行](wiki/experiments/20260607_iForest_Pipeline精簡化與全場景執行.md) — 實驗方法、結果與解讀限制。
- [20260605_資料集修正與三策略重跑](wiki/experiments/20260605_資料集修正與三策略重跑.md) — 實驗方法、結果與解讀限制。
- [20260604_iForest全場景改進](wiki/experiments/20260604_iForest全場景改進.md) — 實驗方法、結果與解讀限制。
- [20260603_Unsupervised油汙偵測初探](wiki/experiments/20260603_Unsupervised油汙偵測初探.md) — 實驗方法、結果與解讀限制。
- [20260602_三策略前置作業執行紀錄](wiki/experiments/20260602_三策略前置作業執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20260530_實驗結果彙整](wiki/experiments/20260530_實驗結果彙整.md) — 實驗方法、結果與解讀限制。
- [20260527_CrossFoldHNM_執行紀錄](wiki/experiments/20260527_CrossFoldHNM_執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20260525_架構演進與差異彙整](wiki/experiments/20260525_架構演進與差異彙整.md) — 實驗方法、結果與解讀限制。
- [20260521_MS6_Pipeline執行紀錄](wiki/experiments/20260521_MS6_Pipeline執行紀錄.md) — 實驗方法、結果與解讀限制。
- [20260520_新批Sen2Like資料Pipeline重建計畫](wiki/experiments/20260520_新批Sen2Like資料Pipeline重建計畫.md) — 實驗方法、結果與解讀限制。
- [20260501_大圖重組效能優化](wiki/experiments/20260501_大圖重組效能優化.md) — 實驗方法、結果與解讀限制。
- [20260430_訓練效能優化](wiki/experiments/20260430_訓練效能優化.md) — 實驗方法、結果與解讀限制。
- [20260429_OSDMamba整合至0420](wiki/experiments/20260429_OSDMamba整合至0420.md) — 實驗方法、結果與解讀限制。

## 實驗設計與逐案決策

- [P87 LFMDA Prithvi 全流程 S42 凍結卡](.agents/decisions/20261209_P87_LFMDA_Prithvi全流程_S42_凍結卡.md) — 12-09 凍結（GT_expand `0fc937f`）並 launch；單 seed pilot 判準（Δ＝Stage 2 step 6000 學生−Stage 1 交接學生，大林 2／其他 22 分列＋塌縮守門）；整包軌跡差、非單因子；S44 未授權。
- [LFMDA Prithvi 全流程：agy 共識與 smoke（未凍結）](.agents/decisions/20261209_LFMDA_Prithvi全流程_agy共識與smoke.md) — 12-09 僅與 agy 三輪收斂（R3 ACCEPT，未經 Codex）＋程式與 smoke 完成；無正式訓練、無結果數字；已凍結為 P87（見上一行）。
- [P82 S42 Taiwan24 固定 checkpoint ROI 評估 protocol](.agents/decisions/20261206_P82_S42_Taiwan24固定checkpoint_ROI評估protocol.md) — 外部推論的支持域、算子、標籤假設與交付邊界。
- [HRDA 原生 UDA 與 GT-centric 1024 套用老師端（三方共識）](.agents/decisions/20261206_HRDA原生UDA與GTcentric1024套用老師端_三方共識.md) — agy 主持四輪收斂（R4 三方 ACCEPT）：方法論評估與零訓練閘門 G0–G5 共識，非凍結卡、不授權訓練。
- [P84 HRDA 原生 UDA 套 P76（S44 暖啟動）啟動紀錄](.agents/decisions/20261206_P84_HRDA原生UDA套P76_S44_啟動.md) — 使用者覆寫 P83 G2 FAIL 後的整包 UDA 單 seed；事前判定與授權邊界，使用者 12-07 中止（VE1–4 GoM VAL 單調下降），無主判定。
- [P82 D2LS 原生六波段 GoM S42 事前設計](.agents/decisions/20261206_P82_D2LS原生六波段GoM_S42設計.md) — 原始 AMP 設計歷史卡；後續啟動正本見 v2 與 corrections。
- [P82 v2 D2LS S42 FP32 技術重試設計](.agents/decisions/20261206_P82_v2_D2LS_S42_FP32技術重試設計.md) — 數值精度恢復的事前卡，保留原科學設計與授權範圍。
- [P77 PCD 本體修繕（路線 X，三方共識）](.agents/decisions/20261203_P77_PCD本體修繕路線X_三方共識.md) — agy 主持 R5 收斂（皆 ACCEPT）：凍結 W=I 與 G6 原型、平方間隔 cosine loss、q 折減、λ 延遲 warmup、ρ=0.20 限幅與 D-arm 對照；M0-a/b/c→M1→M2→3-seed 分階閘門、S0a–S4 分流；揭露 S44 臺灣結果先於交接稿被讀（分流僅供參考）；設計共識、無執行授權、G5 須重簽。
- [P77 大林崩壞修復：A 診斷與 B 單一修法（三方共識）](.agents/decisions/20261202_P77修復_三方共識_A診斷B單一修法.md) — Claude 主持四輪收斂：先做零訓練、不讀臺灣 GT 的 A1–A5 診斷與 RC1／RC2／RC3 事前切點，B 最多一種單一修法；agy 少數意見主張收線轉 Rank 1／2；§7 12-03 A 階段已執行並三方判讀（建議不進 B，待使用者裁決）。
- [早停合理性、訓練品質與欠擬合／過擬合診斷（三方共識）](.agents/decisions/20261201_早停合理性_訓練品質與欠擬合過擬合診斷_三方共識.md) — agy 主持四輪收斂：35-run 訓練動態稽核，釐清早停與 Cosine 排程錯配、排除 `best_ve` 後之作業點漂移與少數退化候選，定出 D0→D1→D2/D3 診斷與 B0／T1–T4 單因子驗證優先序（無執行授權）。
- [P79 設計草稿：V3+ low-level 改由 Prithvi tap 5＋反卷積（使用者裁決與 agy 審查）](.agents/decisions/20261201_P79_V3plus_tap5反卷積_設計草稿討論_使用者裁決與agy審查.md) — 使用者要求做同骨幹版 V3+；agy R1–R5 審查（非三方）；12-02 結案 inconclusive（結果見下一行），經 symlink 修復臺灣影像路徑後續跑。
- [臺灣 Context 後續、1024／舊 GT-centric 導入 LFMDA 與 UDA 規劃、V3→V3+ 決策（三方共識）](.agents/decisions/20261130_臺灣Context後續_GTcentric導入LFMDA與UDA規劃_V3plus決策_三方共識.md) — agy 主持五輪收斂：評估舊 GT-centric 老師＋context 學生入 LFMDA 風險、提出 Rank 0–5 排序與分層零訓練 gate、P76 兩層決策與反向封閉（無執行授權）。
- [P76 P71＋V3+ 像素 stem 設計凍結：Claude×Codex×agy 三方共識](.agents/decisions/20261130_P76_P71加V3+像素stem設計_三方共識.md) — 實驗卡 1–6 凍結版與逐輪共識紀錄；以 P71 為底，主指標 GoM VAL 八細景 pooled IoU。
- [P74 物理底噪尺度雜訊：三方共識 v3 與底模改 P70 增修](.agents/decisions/20261128_P74_物理底噪尺度雜訊_三方共識與底模改P70.md) — agy 主持 v3（底模 ctx K4）＋Claude 主持 11-28 增修；設計簽核，不構成 launch 授權。
- [HRDA 與 ctx K4 融合架構可行性與前置閘門（三方共識）](.agents/decisions/20261125_HRDA與ctxK4融合架構可行性與前置閘門_三方共識.md) — 特徵層融合候選與零訓練前置驗證。H1 整景配對幾何見[勘誤](wiki/corrections.md)。
- [P71 補 seed S43／S44：授權與啟動紀錄](.agents/decisions/20261126_P71補seed_S43_S44_啟動.md) — 使用者裁決的探索性延伸，與 P70 做同 seed 配對比較。
- [P71 HRDA 式 GT 置中 LR 窗（事前設計，FROZEN v1）](.agents/decisions/20261125_P71_HRDA式GTcentric_LR窗置中_事前設計.md) — P70 H-B 只改訓練 LR 1024 窗為以油元件置中，單 seed S42 vs P70 S42。
- [GT-centric HRDA 路線 1b 的 LR 窗定位（1b-M，三方共識）](.agents/decisions/20261125_GTcentric_HRDA路線1bM_LR窗定位_三方共識.md) — Claude×Codex×agy 四輪收斂：群組錨定 5 對角位置、背景 pair 層級 sha256 對齊 P70、階段 A 硬閘門 G1–G5（非凍結卡、階段 A 待授權、未授權 GPU）。
- [GT-centric HRDA 設計方向與前置閘門（三方共識）](.agents/decisions/20261124_GTcentric_HRDA設計方向與前置閘門_三方共識.md) — Antigravity×Claude×Codex 三輪收斂：GT-centric 套入 HRDA 之三路線、四紅線、事前背景規則與零訓練稽核／推論診斷閘門（非凍結卡、未授權訓練）。
- [三方對等 Harness 試行：Antigravity 納入 Primary](.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md) — 2026-11-24～12-24 一個月三方對等試行、agy 模型優先序（Neon XHigh→Opus 5.5 High）與三方收斂規則。
- [P68 固定 context 與 HRDA 式整包尺度配對事前設計](.agents/decisions/20261123_P68_HRDA式與固定context尺度配對_事前設計.md) — 比較 context 範圍與使用方式的配對、尺寸分層及判讀規則。
- [P66 GT-centric 原窗與 K4 單組事前設計](.agents/decisions/20261123_P66_GTcentric1737_K4單組_事前設計.md) — K4 S42 名冊、歷史參照、GoM 判準與臺灣影像推論範圍。
- [P65 GT-centric 原窗與 K1／K4 事前設計](.agents/decisions/20261123_P65_GTcentric1737_K1K4_事前設計.md) — 名冊、標籤口徑、GoM 比較與臺灣影像推論範圍。
- [GT-centric K4 優先方向修訂](.agents/decisions/20261122_GTcentric_K4優先方向修訂.md) — K1／K4 配對小試、整包歸因與資料稽核條件。
- [GT-centric 取窗與 local/context 雙分支方向討論](.agents/decisions/20261122_GTcentric_local_context雙分支方向討論.md) — 固定訓練窗清單的 K1／K2 比較、歸因範圍與資料稽核條件。
- [P67 LFMDA 全自然比例 Stage 1 事前設計與共識](.agents/decisions/20261123_P67_LFMDA自然比例_事前設計.md) — SegFormer 學生＋固定 P52 S42 老師、CTRL／PCD 各一 run 的 Stage 1 設計、判讀與 Claude×Codex 三輪共識；已於 11-23 停止、執行無效（事前卡見 [[20261123_P67_LFMDA_自然比例_Stage1_事前設計]]）。
- [P64 LFMDA Stage 1 ctx學生 事前設計與結果](wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計.md) — K2／K4 × CTRL／PCD 單 seed pilot：事前卡與結案判定（K2 不可判定、K4 pilot 負向）。
- [P64 LFMDA Stage 2 ctx學生 事前設計與共識（DRAFT）](.agents/decisions/20261122_P64_LFMDA_ctx學生_Stage2_事前設計.md) — 自訓練＋SAM LRH 的 6 run（K2／K4 × A／B／C）設計、判讀與 Claude×Codex 六輪共識；未凍結、未開跑。
- [P64 LFMDA Stage 1 ctx學生 事前設計與共識](.agents/decisions/20261122_P64_LFMDA_ctx學生_Stage1_事前設計.md) — K2／K4 × CTRL／PCD 單 seed pilot 設計、判讀規則與 Claude×Codex 四輪共識；正式訓練未授權（卡全文見 wiki/experiments 同名頁）。
- [LFMDA × ctx K2／K4 S42 零訓練教師稽核](.agents/decisions/20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_事前設計.md) — 固定權重配對前向的取樣、隔離與技術判準。
- [LFMDA × ctx K2／K4 S42 臺灣 target 油格稽核](.agents/decisions/20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_事前設計.md) — P49 歷史 target 池的無標註抽樣、降格與頻率判準。
- [LFMDA × ctx 零訓練教師稽核首步](.agents/decisions/20261122_LFMDA_ctx_教師稽核首步_共識.md) — 技術驗證、資料隔離與配對教師訊號的首步規劃。
- [HRDA UDA失敗診斷與P63候選設計協商（未收斂）](.agents/decisions/20261122_HRDA_UDA失敗診斷與P63候選設計_Claude×Codex協商_未收斂.md) — Claude×Codex 三輪、方向一致、尚未正式收斂；共同診斷、候選 v2 與停止條件，全部未授權。
- [P62使用者中止，保留產物、未判定](.agents/decisions/20261122_P62_使用者中止_保留產物_未判定.md) — VE4 中途中止、僅 GoM VAL 描述、CARD §6 未判定；解讀邊界。
- [P62 HRDA UDA H-B 無 MIC 設計](.agents/decisions/20261121_P62_HRDA_UDA_HB無MIC設計.md) — 預訓練起點、師生同跑、CE、關閉 MIC 的 UDA 單 seed pilot：方法、estimand 與判準（九步驟卡 1–6）。
- [LFMDA × ctx 研究方向與零訓練教師稽核](.agents/decisions/20261119_LFMDA_ctx_研究方向與教師稽核_共識.md) — 資料隔離、配對教師稽核與續訓設計的協商紀錄。
- [P60 GoM固定GT與ROI限制背景來源事前設計](.agents/decisions/20261119_P60_GoM固定GT_ROI限制背景來源_事前設計.md) — 新增背景空間來源政策的配對方法、判準與溯源限制。
- [HNM mixed與all三組方向討論](.agents/decisions/20261119_HNM_mixed與all_三組方向討論_未凍結.md) — 背景來源與配比討論、條件式對照及歸因邊界。
- [P57使用者裁決關閉配置，HNM方向待議](.agents/decisions/20261118_P57_使用者裁決關閉配置_HNM方向待議.md) — 特定配比配置不再續跑，方法與後續方向的解讀邊界。
- [P58 HRDA式監督多解析度事前設計](.agents/decisions/20261118_P58_HRDA式監督多解析度_事前設計.md) — HRDA 整包 vs ctx K2 S42 的單 seed pilot：方法、estimand 與數字門檻（九步驟卡 1–6）。
- [P57停止後失敗檢討與後續原則](.agents/decisions/20261118_P57_停止後失敗檢討與後續原則_共識.md) — 兩輪反駁與撤回、候選機制限制及未定案的後續問題。
- [P57使用者停止並保留全部產物](.agents/decisions/20261118_P57_使用者停止_保留全部產物.md) — 程序停止證據、部分進度與未完成實驗的解讀邊界。
- [P57 ROI滑窗與GT-centric共用ROI背景事前設計](.agents/decisions/20261118_P57_ROI滑窗與GTcentric_共用ROI背景_事前設計.md) — 固定背景的含油patch政策比較、方法與判讀邊界。
- [P57 ROI滑窗與GT-centric共用ROI背景設計草案](.agents/decisions/20261118_P57_ROI滑窗與GTcentric_共用ROI背景_設計草案.md) — 已由正式卡取代作啟動正本；保留兩輪協商歷史。
- [P56 GoM GT-centric 全池隨機背景比例事前設計](.agents/decisions/20261117_P56_GoM_GTcentric_全池隨機背景比例_事前設計.md) — 三組背景比例的凍結方法、評估與數字判準。
- [GoM GT-centric 純隨機背景比例設計方向](.agents/decisions/20261117_GoM_GTcentric_純隨機背景比例_設計方向.md) — 三組純隨機背景比例的首輪探索方向與待凍結事項。
- [狀態檔拆分：現況快照與封存](.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md) — handoff／現況檔改可覆寫主題快照、歷史封存；C1–C6 與遷移驗證；未執行。
- [Stage 1 自動找框 pilot 方向共識](.agents/decisions/20261113_Stage1自動找框pilot方向共識.md) — 雙尺度找框、ROI 串接與觀察指標的 Codex×Claude 方法規畫。
- [光學油污 Stage 1 自動 ROI 方法方向](.agents/decisions/20261112_光學油污Stage1自動ROI方法方向.md) — 自動候選框與現有分割器串接的方向性方法協商。
- [GoM 大小平衡三折 CV 與選模規則](.agents/decisions/20261112_GoM大小平衡三折CV與選模規則.md) — 普通三折的資料角色、單一模型選擇與臺灣評估口徑。
- [ctx k2/k4 補 seed 卡決策](.agents/decisions/20261112_ctx_k2k4_補seed卡.md) — K1/K2/K4 × S43、S44 補 seed 的範圍、判讀規則與 Codex 審查；DRAFT 未 launch。
- [vault 知識庫修復 WP1 規則落地（共識）](.agents/decisions/20261111_vault知識庫修復_WP1規則落地_共識.md) — Claude×Codex 4 回合收斂；CLAUDE.md／AGENTS.md／vault-manager 兩份正本／實驗卡範本落地 D0–D5
- [vault 知識庫修復 WP0 目標設計](.agents/decisions/20261111_vault知識庫修復_WP0目標設計.md) — D0 index/log 只指路；D1 常青知識頁；D2 作廢可復原；D3 status 值域；D4 ingest 改寫知識頁；D5 半月 lint
- [handoff 封存檔 20261111](.agents/handoff_archive_20261111.md) — 2026-10-27 以前 STATUS 行與 09 月各 P 實驗小節、執行中程序、未償債務（WP6，原文搬移）。
- [handoff 歷史封存 20261114](.agents/handoff_history_20261114.md) — 2026-11-14 狀態檔拆分前 handoff.md 全文原樣（54 條 STATUS_AS_OF、Harness continuity、共識紀錄）。
- [20261111_ROI固定倍率context_k2k4實驗設計](.agents/decisions/20261111_ROI固定倍率context_k2k4實驗設計.md) — 固定倍率 context 實驗的對照、判準與前置驗收。
- [20261111_P51_GoM_only_ROI資料制度_設計](.agents/decisions/20261111_P51_GoM_only_ROI資料制度_設計.md) — P51 凍結設計卡的 vault 鏡像與原件指標。
- P51 完成（2026-11-11 18:44，見上一條設計卡）— 三 seed EXIT=0；大林 0.228±0.069 vs 0.258±0.222（Δ −0.031）、其他 22 張 0.209±0.052 vs 0.212±0.107（Δ −0.003），皆 no_decisive_difference；GoM-only 沒比全球好。細節見 `log.md` 與 `.agents/handoff.md`；結果卡待建。
- P52 設計卡凍結 v3（2026-11-11，commit 774d57f；**未 launch**）：P51 GoM-only 流程只換 ctx k2k4 v6 共用切分（GoM 195 景、VAL 30＝大中小各 10、TRAIN 165）＋macro-3 選模（train_p52.py 包凍結 train_p44），三 seed 42/43/44。判讀主要 vs 自然比例 baseline、次要 vs P51；臺灣只報大林／其他 22。Codex R1 REVISE 4 項→R2 ACCEPT／BLOCKING=[]。卡 GT_expand `analysis/p52_gom_stratval_20261111/P52_CARD.md`；institution 已回寫。launch：`bash analysis/p52_gom_stratval_20261111/launch.sh`，排在 k2k4 K1/K2/K4 之後（鎖內 ctx_gate 驗證 K1/K2/K4 完成；k2k4 重建共用切分則拒跑）。
- [20261108_P48補seed_H1與P44](.agents/decisions/20261108_P48補seed_H1與P44.md) — 事前設計、協商或研究裁決。
- [20261108_P47_SpectralGPT_ROI3840](.agents/decisions/20261108_P47_SpectralGPT_ROI3840.md) — 事前設計、協商或研究裁決。
- [20261107_P46大圖版配比與OOF探勘](.agents/decisions/20261107_P46大圖版配比與OOF探勘.md) — 事前設計、協商或研究裁決。
- [20261107_HNM_SI改寫到P45k4](.agents/decisions/20261107_HNM_SI改寫到P45k4.md) — 事前設計、協商或研究裁決。
- [20261106_P45_每batch固定含油窗數](.agents/decisions/20261106_P45_每batch固定含油窗數.md) — 事前設計、協商或研究裁決。
- [20261106_P44_ROI重疊滑窗全球排除臺灣設計](.agents/decisions/20261106_P44_ROI重疊滑窗全球排除臺灣設計.md) — 事前設計、協商或研究裁決。
- [20261105_P43_LFMDA流程補seed穩定性設計](.agents/decisions/20261105_P43_LFMDA流程補seed穩定性設計.md) — 事前設計、協商或研究裁決。
- [20261104_P42_LFMDA_stage2_from_P41_T3設計](.agents/decisions/20261104_P42_LFMDA_stage2_from_P41_T3設計.md) — 事前設計、協商或研究裁決。
- [20261104_P41_LFMDA_PCD_固定P15teacher設計](.agents/decisions/20261104_P41_LFMDA_PCD_固定P15teacher設計.md) — 事前設計、協商或研究裁決。
- [20261104_P40_LFMDA_6波段_C6T6設計](.agents/decisions/20261104_P40_LFMDA_6波段_C6T6設計.md) — 事前設計、協商或研究裁決。
- [20261103_P39_LFMDA_stage2_SAM_LRH設計](.agents/decisions/20261103_P39_LFMDA_stage2_SAM_LRH設計.md) — 事前設計、協商或研究裁決。
- [20261101_臺灣24景外部測試名冊擴充](.agents/decisions/20261101_臺灣24景外部測試名冊擴充.md) — 事前設計、協商或研究裁決。
- [20261101_P38_LFMDA_warmupPCD設計](.agents/decisions/20261101_P38_LFMDA_warmupPCD設計.md) — 事前設計、協商或研究裁決。
- [20261101_P38_LFMDA_warmupPCD事前卡協商](.agents/decisions/20261101_P38_LFMDA_warmupPCD事前卡協商.md) — 事前設計、協商或研究裁決。
- [20261101_P37_臺灣預測圖編碼勘誤](.agents/decisions/20261101_P37_臺灣預測圖編碼勘誤.md) — 事前設計、協商或研究裁決。
- [20261101_P37_臺灣24景補充推論設計](.agents/decisions/20261101_P37_臺灣24景補充推論設計.md) — 事前設計、協商或研究裁決。
- [20261101_P37_LFMDA_SegFormerB2_sourceonly設計_v2](.agents/decisions/20261101_P37_LFMDA_SegFormerB2_sourceonly設計_v2.md) — 事前設計、協商或研究裁決。
- [20261101_P37_LFMDA_SegFormerB2_sourceonly設計](.agents/decisions/20261101_P37_LFMDA_SegFormerB2_sourceonly設計.md) — 事前設計、協商或研究裁決。
- [20261030_P36_StageI判別器GoM含油範本設計](.agents/decisions/20261030_P36_StageI判別器GoM含油範本設計.md) — 事前設計、協商或研究裁決。
- [20261029_P33_光學IntraDA對照組設計共識](.agents/decisions/20261029_P33_光學IntraDA對照組設計共識.md) — 事前設計、協商或研究裁決。
- [20261029_P33_光學IntraDA對照組事前卡](.agents/decisions/20261029_P33_光學IntraDA對照組事前卡.md) — 事前設計、協商或研究裁決。
- [20261029_P32_光學EUDA_GTROI全流程設計](.agents/decisions/20261029_P32_光學EUDA_GTROI全流程設計.md) — 事前設計、協商或研究裁決。
- [20261029_P32_StageIII凍結addendum](.agents/decisions/20261029_P32_StageIII凍結addendum.md) — 事前設計、協商或研究裁決。
- [20261029_P32_StageIII_bugfix_addendum](.agents/decisions/20261029_P32_StageIII_bugfix_addendum.md) — 事前設計、協商或研究裁決。
- [20261029_P32_PhaseC延後聯合評估addendum](.agents/decisions/20261029_P32_PhaseC延後聯合評估addendum.md) — 事前設計、協商或研究裁決。
- [20261029_P31塌縮後續_V32V33共識](.agents/decisions/20261029_P31塌縮後續_V32V33共識.md) — 事前設計、協商或研究裁決。
- [20261028_P31_光學EUDA_GT位置ROI_StageIII設計](.agents/decisions/20261028_P31_光學EUDA_GT位置ROI_StageIII設計.md) — 事前設計、協商或研究裁決。
- [20261028_P30_光學EUDA_StageIII_EMA設計](.agents/decisions/20261028_P30_光學EUDA_StageIII_EMA設計.md) — 事前設計、協商或研究裁決。
- [20261028_P30_StageIII背景塌縮診斷](.agents/decisions/20261028_P30_StageIII背景塌縮診斷.md) — 事前設計、協商或研究裁決。
- [20261026_P29_光學EUDA_Stage1來源對抗設計](.agents/decisions/20261026_P29_光學EUDA_Stage1來源對抗設計.md) — 事前設計、協商或研究裁決。
- [20261025_耀光門檻與光學EUDA_Opus55討論](.agents/decisions/20261025_耀光門檻與光學EUDA_Opus55討論.md) — 事前設計、協商或研究裁決。
- [20261024_P28_B08_dip來源訓練集診斷設計](.agents/decisions/20261024_P28_B08_dip來源訓練集診斷設計.md) — 事前設計、協商或研究裁決。
- [20261024_P27_Wakashio比值來源端初步診斷設計](.agents/decisions/20261024_P27_Wakashio比值來源端初步診斷設計.md) — 事前設計、協商或研究裁決。
- [20261020_P26_SPOT6四波段雙模型設計](.agents/decisions/20261020_P26_SPOT6四波段雙模型設計.md) — 事前設計、協商或研究裁決。
- [20261018_DADS_SAM_B_固定LR_5e5_設計](.agents/decisions/20261018_DADS_SAM_B_固定LR_5e5_設計.md) — 事前設計、協商或研究裁決。
- [20261018_DADS_SAM_B_AdamW_同wd_設計](.agents/decisions/20261018_DADS_SAM_B_AdamW_同wd_設計.md) — 事前設計、協商或研究裁決。
- [20261015_DADS_SAM_B_只換loss_DiceCE_Focal_設計](.agents/decisions/20261015_DADS_SAM_B_只換loss_DiceCE_Focal_設計.md) — 事前設計、協商或研究裁決。
- [20261014_DADS_SAM_B_公開碼訓練設定_seed43_44_設計](.agents/decisions/20261014_DADS_SAM_B_公開碼訓練設定_seed43_44_設計.md) — 事前設計、協商或研究裁決。
- [20261013_DADS_SAM_B_公開碼訓練設定_設計](.agents/decisions/20261013_DADS_SAM_B_公開碼訓練設定_設計.md) — 事前設計、協商或研究裁決。
- [20261011_P25_HNM背景替換單seed_pilot設計](.agents/decisions/20261011_P25_HNM背景替換單seed_pilot設計.md) — 事前設計、協商或研究裁決。
- [20261010_DADS_SAM_GoM_C_B正式run設計](.agents/decisions/20261010_DADS_SAM_GoM_C_B正式run設計.md) — 事前設計、協商或研究裁決。
- [20261008_未來工項首波技術排序與文獻survey](.agents/decisions/20261008_未來工項首波技術排序與文獻survey.md) — 事前設計、協商或研究裁決。
- [20261006_P24_全球排除台灣_GoM增強曝光設計](.agents/decisions/20261006_P24_全球排除台灣_GoM增強曝光設計.md) — 事前設計、協商或研究裁決。
- [20261006_P23_GoM入口2x放大重訓設計](.agents/decisions/20261006_P23_GoM入口2x放大重訓設計.md) — 事前設計、協商或研究裁決。
- [20261002_P22_GoM大中小分組五run設計](.agents/decisions/20261002_P22_GoM大中小分組五run設計.md) — 事前設計、協商或研究裁決。
- [20261001_GoM台灣遷移機制分析與DG_survey方向](.agents/decisions/20261001_GoM台灣遷移機制分析與DG_survey方向.md) — 事前設計、協商或研究裁決。
- [20260930_P21_GoM_Tversky_a02設計](.agents/decisions/20260930_P21_GoM_Tversky_a02設計.md) — 事前設計、協商或研究裁決。
- [20260929_GoM大中小組BG配置與訓練控制](.agents/decisions/20260929_GoM大中小組BG配置與訓練控制.md) — 事前設計、協商或研究裁決。
- [20260929_GoM大中小分組規則與切點](.agents/decisions/20260929_GoM大中小分組規則與切點.md) — 事前設計、協商或研究裁決。
- [20260927_P20_P18_seed擴充設計](.agents/decisions/20260927_P20_P18_seed擴充設計.md) — 事前設計、協商或研究裁決。
- [20260924_P19_GoM形態分組獨立訓練設計](.agents/decisions/20260924_P19_GoM形態分組獨立訓練設計.md) — 事前設計、協商或研究裁決。
- [20260923_P18_台灣holdout背景配額rho19_21_23設計](.agents/decisions/20260923_P18_台灣holdout背景配額rho19_21_23設計.md) — 事前設計、協商或研究裁決。
- [20260921_雙harness降token消耗方案](.agents/decisions/20260921_雙harness降token消耗方案.md) — 事前設計、協商或研究裁決。
- [20260921_P17_GoM_val規模對齊設計](.agents/decisions/20260921_P17_GoM_val規模對齊設計.md) — 事前設計、協商或研究裁決。
- [20260920_P16_GoM等patch單seed設計](.agents/decisions/20260920_P16_GoM等patch單seed設計.md) — 事前設計、協商或研究裁決。
- [20260918_P15_GoM曝光量倍增設計_部分事前凍結](.agents/decisions/20260918_P15_GoM曝光量倍增設計_部分事前凍結.md) — 事前設計、協商或研究裁決。
- [20260914_P14_GoM_full-source_ablation設計](.agents/decisions/20260914_P14_GoM_full-source_ablation設計.md) — 事前設計、協商或研究裁決。
- [20260913_P13海域與資料量最終結論](.agents/decisions/20260913_P13海域與資料量最終結論.md) — 事前設計、協商或研究裁決。
- [20260911_P13_patch-balanced台灣source_sensitivity實驗設計](.agents/decisions/20260911_P13_patch-balanced台灣source_sensitivity實驗設計.md) — 事前設計、協商或研究裁決。
- [20260908_P11_GeoAgent_attempt1非執行判定與attempt2啟動](.agents/decisions/20260908_P11_GeoAgent_attempt1非執行判定與attempt2啟動.md) — 事前設計、協商或研究裁決。
- [20260902_GeoAgent_A2C尺度配置實驗設計與建碼](.agents/decisions/20260902_GeoAgent_A2C尺度配置實驗設計與建碼.md) — 事前設計、協商或研究裁決。
- [20260901_P10油背比例細格研究設計](.agents/decisions/20260901_P10油背比例細格研究設計.md) — 事前設計、協商或研究裁決。
- [20260831_GeoAgent_GlobalLocal油污分割應用設計](.agents/decisions/20260831_GeoAgent_GlobalLocal油污分割應用設計.md) — 事前設計、協商或研究裁決。
- [20260828_油背像素比例敏感度研究設計](.agents/decisions/20260828_油背像素比例敏感度研究設計.md) — 事前設計、協商或研究裁決。
- [20260827_P8背景座標池擴充實驗設計](.agents/decisions/20260827_P8背景座標池擴充實驗設計.md) — 事前設計、協商或研究裁決。
- [20260825_Alan專案退役與研究線統一回GT_expand](.agents/decisions/20260825_Alan專案退役與研究線統一回GT_expand.md) — 事前設計、協商或研究裁決。
- [20260727_Claude_Opus_5正式共識路由升級](.agents/decisions/20260727_Claude_Opus_5正式共識路由升級.md) — 事前設計、協商或研究裁決。
- [20260724_Focal_Tversky小圖實驗可行性](.agents/decisions/20260724_Focal_Tversky小圖實驗可行性.md) — 事前設計、協商或研究裁決。
- [20260724_Codex審查與決定性重跑優先序](.agents/decisions/20260724_Codex審查與決定性重跑優先序.md) — 事前設計、協商或研究裁決。
- [20260718_Codex預設入口與Claude雙向協商](.agents/decisions/20260718_Codex預設入口與Claude雙向協商.md) — 事前設計、協商或研究裁決。
- [20260716_全景移植amendment與外部效度包](.agents/decisions/20260716_全景移植amendment與外部效度包.md) — 事前設計、協商或研究裁決。
- [20260715_prithvi_upernet全景移植路線](.agents/decisions/20260715_prithvi_upernet全景移植路線.md) — 事前設計、協商或研究裁決。
- [20260715_prithvi_dlv3_head消融](.agents/decisions/20260715_prithvi_dlv3_head消融.md) — 事前設計、協商或研究裁決。
- [20260713_prithvi_eo2_接入方案](.agents/decisions/20260713_prithvi_eo2_接入方案.md) — 事前設計、協商或研究裁決。
- [20260711_研究路線重排與OOD_holdout](.agents/decisions/20260711_研究路線重排與OOD_holdout.md) — 事前設計、協商或研究裁決。
- [20260711_收斂驅動協商制度升級](.agents/decisions/20260711_收斂驅動協商制度升級.md) — 事前設計、協商或研究裁決。
- [20260711_harness結構改革](.agents/decisions/20260711_harness結構改革.md) — 事前設計、協商或研究裁決。

## 資料集

- [資料集與物理標記](wiki/datasets/資料集與物理標記.md) — 影像、標記、來源與風海流欄位的現行字典。
- [dataset_split_strategy](wiki/datasets/dataset_split_strategy.md) — 已作廢的 2026-07 資料分折策略頁，正文留存歷史。
- [ms6_sen2like](wiki/datasets/ms6_sen2like.md) — 資料範圍、處理及評估使用方式。

## Pipeline 與處理流程

- [P44 ROI 滑窗基線](wiki/pipeline/P44_ROI滑窗基線.md) — 自然比例 ROI 取樣、訓練與臺灣評估流程。
- [新資料處理路由](wiki/pipeline/新資料處理路由.md) — Sen2Like 入庫、標記稽核及 GT-centric／ROI 派生路線。
- [GT_expand_pipeline](wiki/pipeline/GT_expand_pipeline.md) — GT-centric 256 窗歷史工程流程與評估口徑。
- [GT_expand_workflow_onboarding](wiki/pipeline/GT_expand_workflow_onboarding.md) — 處理流程、輸入輸出與操作說明。
- [OIL_PROJECT_MutiBand_0422_VRT_training](wiki/pipeline/OIL_PROJECT_MutiBand_0422_VRT_training.md) — 處理流程、輸入輸出與操作說明。
- [OIL_PROJECT_VRT_0422](wiki/pipeline/OIL_PROJECT_VRT_0422.md) — 處理流程、輸入輸出與操作說明。
- [VRT_pipeline_01_前處理](wiki/pipeline/VRT_pipeline_01_前處理.md) — 處理流程、輸入輸出與操作說明。
- [VRT_pipeline_02_模型訓練](wiki/pipeline/VRT_pipeline_02_模型訓練.md) — 處理流程、輸入輸出與操作說明。
- [VRT_pipeline_03_重組評估](wiki/pipeline/VRT_pipeline_03_重組評估.md) — 處理流程、輸入輸出與操作說明。
- [add_new_data](wiki/pipeline/add_new_data.md) — 處理流程、輸入輸出與操作說明。
- [annotation_workflow](wiki/pipeline/annotation_workflow.md) — 處理流程、輸入輸出與操作說明。
- [project_overview](wiki/pipeline/project_overview.md) — 處理流程、輸入輸出與操作說明。
- [sen2like](wiki/pipeline/sen2like.md) — 處理流程、輸入輸出與操作說明。

## 技術概念

- [評估口徑](wiki/concepts/評估口徑.md) — run 內像素加總、跨 seed 平均與臺灣兩組呈現。
- [背景比例研究線](wiki/concepts/背景比例研究線.md) — 配額、曝光像素比、HNM 與 ROI 自然比例的證據邊界。
- [臺灣測試集演變](wiki/concepts/臺灣測試集演變.md) — 9、19、24 張名冊與 GT-aware／ROI 測試口徑的沿革。
- [acolite_vs_sen2like](wiki/concepts/acolite_vs_sen2like.md) — 概念定義、方法比較及本案應用。
- [cloud_optimized_geotiff](wiki/concepts/cloud_optimized_geotiff.md) — 概念定義、方法比較及本案應用。
- [deeplabv3plus_358clean_overfitting_改善方向](wiki/concepts/deeplabv3plus_358clean_overfitting_改善方向.md) — 概念定義、方法比較及本案應用。
- [deeprx_vae_架構與運作機制](wiki/concepts/deeprx_vae_架構與運作機制.md) — 概念定義、方法比較及本案應用。
- [hard_negative_mining](wiki/concepts/hard_negative_mining.md) — 概念定義、方法比較及本案應用。
- [iforest_架構與運作機制](wiki/concepts/iforest_架構與運作機制.md) — 概念定義、方法比較及本案應用。
- [parameter_efficient_fine_tuning_遙測](wiki/concepts/parameter_efficient_fine_tuning_遙測.md) — 概念定義、方法比較及本案應用。
- [self_supervised_pretraining_遙測](wiki/concepts/self_supervised_pretraining_遙測.md) — 概念定義、方法比較及本案應用。
- [unsupervised_oil_detection](wiki/concepts/unsupervised_oil_detection.md) — 概念定義、方法比較及本案應用。
- [分割損失函數與類別不平衡](wiki/concepts/分割損失函數與類別不平衡.md) — 概念定義、方法比較及本案應用。
- [尺度自適應_Global-Local分割](wiki/concepts/尺度自適應_Global-Local分割.md) — 概念定義、方法比較及本案應用。
- [跨海域_source-only_zero-shot油污偵測](wiki/concepts/跨海域_source-only_zero-shot油污偵測.md) — 概念定義、方法比較及本案應用。

## 模型

- [模型路線總覽](wiki/models/模型路線總覽.md) — 現行基線與各模型主題頁的導覽。
- [Prithvi＋DeepLabV3](wiki/models/Prithvi_DeepLabV3.md) — 六波段模型家族與 P44 ROI 自然比例基線。
- [DADS-SAM](wiki/models/DADS-SAM.md) — 公開 DADS-SAM 與 Prithvi＋SAM hybrid 的區別和結果範圍。
- [LFMDA](wiki/models/LFMDA.md) — SegFormer-B2、PCD、SAM/LRH 及 ROI 搬移的證據。
- [光學 EUDA／IntraDA](wiki/models/EUDA_IntraDA.md) — 對抗對齊與自訓練光學原型的失效邊界。
- [SpectralGPT+／UperNet](wiki/models/替代模型_SpectralGPT_UperNet.md) — ROI 替代 encoder 與 head 的受限比較。
- [iForest／DeepRX](wiki/models/無監督_iForest_DeepRX.md) — 早期無監督候選提示模型與指標口徑。
- [早期 DeepLabV3+／OSDMamba](wiki/models/早期模型_DeepLabV3+_OSDMamba.md) — 0420／0422 工程路線及其歷史定位。
- [DeepLabV3+](wiki/models/DeepLabV3+.md) — 已作廢的早期工程頁；正文留存歷史。
- [OSDMamba](wiki/models/OSDMamba.md) — 已作廢的早期工程頁；正文留存歷史。

## 文獻

- [Cai2024_SinGAN_YOLOv8_油污框偵測](wiki/papers/Cai2024_SinGAN_YOLOv8_油污框偵測.md) — Landsat-8 小圖人工框、SinGAN 擴增與 YOLOv8 光學油污定位。
- [Chang2024_MorphologicalAttention_UNet_SAR](wiki/papers/Chang2024_MorphologicalAttention_UNet_SAR.md) — 論文方法、結果與本案關聯。
- [Chou2021_U-Net光學海上油污](wiki/papers/Chou2021_U-Net光學海上油污.md) — 論文方法、結果與本案關聯。
- [Du2022_CBF-CNN_HY1C](wiki/papers/Du2022_CBF-CNN_HY1C.md) — 論文方法、結果與本案關聯。
- [Du2025_MS3OSD](wiki/papers/Du2025_MS3OSD.md) — 論文方法、結果與本案關聯。
- [Duan2022_HOSD_IsolationForest](wiki/papers/Duan2022_HOSD_IsolationForest.md) — 論文方法、結果與本案關聯。
- [Fuller2023_CROMA](wiki/papers/Fuller2023_CROMA.md) — 雷達-光學對比＋MAE 預訓練的光學 encoder；P54 所用 encoder 的來源與基準數字。
- [IsolationForest_Liu2008](wiki/papers/IsolationForest_Liu2008.md) — 論文方法、結果與本案關聯。
- [Kang2024_PlanetScope_CNN_Transformer](wiki/papers/Kang2024_PlanetScope_CNN_Transformer.md) — 論文方法、結果與本案關聯。
- [Lee2025_NFINDR_SAM_小型油污](wiki/papers/Lee2025_NFINDR_SAM_小型油污.md) — 論文方法、結果與本案關聯。
- [Liu2023_GeoAgent_尺度自適應分割](wiki/papers/Liu2023_GeoAgent_尺度自適應分割.md) — 論文方法、結果與本案關聯。
- [MartiEscofet2025_PEFT_GeoFM](wiki/papers/MartiEscofet2025_PEFT_GeoFM.md) — 論文方法、結果與本案關聯。
- [OSDMamba_摘要](wiki/papers/OSDMamba_摘要.md) — 論文方法、結果與本案關聯。
- [Salehi2017_TverskyLoss](wiki/papers/Salehi2017_TverskyLoss.md) — 論文方法、結果與本案關聯。
- [Song_DeepRX_Hyperspectral_Anomaly](wiki/papers/Song_DeepRX_Hyperspectral_Anomaly.md) — 論文方法、結果與本案關聯。
- [Sun2024_中解析度光學油污分割](wiki/papers/Sun2024_中解析度光學油污分割.md) — 論文方法、結果與本案關聯。
- [Szwarcman2026_PrithviEO2](wiki/papers/Szwarcman2026_PrithviEO2.md) — 論文方法、結果與本案關聯。
- [Wang2023_SSL4EO-S12](wiki/papers/Wang2023_SSL4EO-S12.md) — 論文方法、結果與本案關聯。
- [Wang2024_中國海多感測器油污製圖](wiki/papers/Wang2024_中國海多感測器油污製圖.md) — 論文方法、結果與本案關聯。
- [柯弈仲2008_光學衛星影像海洋異常物偵測](wiki/papers/柯弈仲2008_光學衛星影像海洋異常物偵測.md) — 論文方法、結果與本案關聯。

## 環境

- [Claude_MCP_Docker_Fix](wiki/environment/Claude_MCP_Docker_Fix.md) — 環境設定與問題修復紀錄。
- [Docker_環境設定](wiki/environment/Docker_環境設定.md) — 主線容器持久化、遠端掛載與故障排查入口。
- [Gemini_MCP_Docker_Fix](wiki/environment/Gemini_MCP_Docker_Fix.md) — 環境設定與問題修復紀錄。

## 分析輸出

- [lint 2026-11-27](outputs/lint_20261127.md) — 首次雙週健檢：已修項、勘誤表作廢中 49 列、待使用者裁決清單。
- [20261111_AI協作Harness現況快照](outputs/20261111_AI協作Harness現況快照.md) — Claude／Codex 雙入口與現行容器狀態架構快照。
- [20261111_GT-centric階段結果快照](outputs/20261111_GT-centric階段結果快照.md) — 轉向 ROI 前的代表性結果與不可比口徑。
- [20260711_AI協作Harness現況快照](outputs/20260711_AI協作Harness現況快照.md) — 分析與背景資料。
- [20261111_研究問題與未解事項](outputs/20261111_研究問題與未解事項.md) — 已作廢的研究問題日期快照。
- [20261111_來源分折與封存測試稽核](outputs/20261111_來源分折與封存測試稽核.md) — 已作廢的來源分折日期快照。
- [20261111_資料集現況與物理標記清冊](outputs/20261111_資料集現況與物理標記清冊.md) — 已作廢的逐景資料清冊日期快照。
- [20261111_新資料處理路由_GT-centric與ROI](outputs/20261111_新資料處理路由_GT-centric與ROI.md) — 已作廢的新資料路由日期快照。
- [20261111_模型路線總覽](outputs/20261111_模型路線總覽.md) — 已作廢的模型導覽日期快照。
- [20261111_無監督候選模型_iForest與DeepRX](outputs/20261111_無監督候選模型_iForest與DeepRX.md) — 已作廢的無監督候選日期快照。
- [20261111_光學EUDA與IntraDA嘗試](outputs/20261111_光學EUDA與IntraDA嘗試.md) — 已作廢的域適應日期快照。
- [20261111_Prithvi_DeepLabV3主線](outputs/20261111_Prithvi_DeepLabV3主線.md) — 已作廢的主線模型日期快照。
- [20261111_DADS-SAM與SAM_decoder嘗試](outputs/20261111_DADS-SAM與SAM_decoder嘗試.md) — 已作廢的 DADS-SAM 日期快照。
- [20261111_LFMDA模型路線](outputs/20261111_LFMDA模型路線.md) — 已作廢的 LFMDA 日期快照。
- [20261111_替代模型SpectralGPT與UperNet](outputs/20261111_替代模型SpectralGPT與UperNet.md) — 已作廢的替代模型日期快照。
- [20261111_Docker升級與Codex遠端故障紀錄](outputs/20261111_Docker升級與Codex遠端故障紀錄.md) — 已作廢的容器故障日期快照。

## 協作導覽

- [作廢清冊](wiki/corrections.md) — 整頁與單項作廢紀錄的查閱入口。
- [README](.agents/README.md) — 協作文件、agent 與 skill 的入口。
- [handoff](.agents/handoff.md) — 目前進行中與待授權工作的可覆寫交接快照。
- [consensus](.agents/consensus.md) — 協商紀錄與逐案決議的入口。

## 舊版獨立筆記

- [sen2like](%20sen2like.md) — 舊版 Sen2Like 獨立筆記。
