# 作廢清冊

本表記錄整頁與單項作廢；原文保留。`作廢中`的項目不可當現行結論引用。復原須由使用者發起，依 [vault 規則](../CLAUDE.md) §3.6 更新原列。

| 日期 | 作廢項目 | 所在頁 | 原因 | 決定者 | 狀態（作廢中／已恢復 YYYY-MM-DD） |
|---|---|---|---|---|---|
| 2026-12-15 | 12-13 三方定稿「SAM 替代（B1／B2／SAM 2、HQ-SAM）暫緩、依探針重排」與歸因探針 A0 作為後續待辦的資格（不作廢其討論紀錄與事實更正） | [三方定稿 §3](../.agents/decisions/20261213_SAM替代方法_三方共識定稿.md) | 使用者裁決 SAM／LRH 不適用本任務、整條 SAM 路線關閉；取代卡 [新決策卡](../.agents/decisions/20261215_SAM路線收尾_不適用本任務.md)（A1 已由 P93 執行；A7、C2 仍待決） | 使用者 | 作廢中 |
| 2026-12-10 | 整頁：2026-07-11 AI 協作 Harness 現況快照 | [原頁](../outputs/20260711_AI協作Harness現況快照.md) | harness 制度已大幅變更，現行正本為 institution `README.md`；晚一版 vault 快照為 [20261111 快照](../outputs/20261111_AI協作Harness現況快照.md)；原文保留 | 使用者（2026-12-10 lint 裁決，授權由 vault 維護者決定） | 作廢中 |
| 2026-12-06 | P82 v1 作為後續 launch 正本的資格（不作廢歷史 smoke 或失敗證據） | [v1 凍結卡](../.agents/decisions/20261206_P82_D2LS原生六波段GoM_S42設計.md) | AMP attempt 1 第179次更新前非有限梯度中止；由 [v2 FP32 技術重試卡](../.agents/decisions/20261206_P82_v2_D2LS_S42_FP32技術重試設計.md) 取代，僅改數值精度及 attempt identity，原卡不改 | 主對話依本輪使用者 launch 授權作必要技術恢復裁決 | 作廢中（限後續 launch 正本資格） |
| 2026-11-25 | H1 §3.2、§3.3、§3.4 將第一個完整包含 ROI 歸屬、全部九種偏移及翻轉鏡像視為同時適用於整景清單 | [原決策 §3.2–§3.4](../.agents/decisions/20261125_HRDA與ctxK4融合架構可行性與前置閘門_三方共識.md) | 邊界裁齊可產生 7140 px 的 ROI 起點，與重疊 ROI 的 128 px 網格錯位。GoM v6 TRAIN 有 940／153,853 窗不在所屬 ROI 網格，候選配對共見 21 種偏移。VAL 有 60／7,425 窗，臺灣 stride 128 有 0／21,966 窗。九種偏移、841 HR、225 LR 及 1,066 次前向僅適用於孤立且完整的單 ROI 網格。整景須依實際唯一 HR 與實體 LR 窗計數，並驗證逐窗 TTA。證據見 GT_expand `analysis/hrda_ctx_h1_20261125/{DESIGN_DRAFT.md,A1_GEOMETRY.json,A1_A2_PAIRING.json,A1_PAIRING_VAL.json,A1_PAIRING_TAIWAN.json}` 及 institution 現況 0-35。初次稽核時，廣義最近配對（選項 A）待複審。Claude 續輪建議採用，agy 兩次逾時，修訂尚未達三方共識。GPU 診斷與訓練待授權。**同日複審進展**：Codex、Claude Code Opus 5（請求 high）與 agy Gemini 4 Neon XHigh（請求 xhigh）對同一 H1-A-v3 設計稿均回覆 `ACCEPT`、`BLOCKING: []`。原勘誤仍適用。H1-A-v3 是設計共識草案。A1 影像像素級 TTA、同步增強與 logits 驗證、A2 油背比與高油曝光、A3 驗證切分、B1／B2 及 K4 歷史設定等價性均尚未通過。實驗未凍結，GPU 診斷與訓練待授權。複審證據見 GT_expand `analysis/hrda_ctx_h1_20261125/{CONSENSUS_DRAFT.md,agy_v3_raw.json,claude_v3_raw.json}`。 | Codex CPU 清單稽核 | 作廢中（限本列所指整景主張） |
| 2026-11-18 | P57設計草案作為啟動正本的資格 | [草案](../.agents/decisions/20261118_P57_ROI滑窗與GTcentric_共用ROI背景_設計草案.md) | [FROZEN v1正式卡](../.agents/decisions/20261118_P57_ROI滑窗與GTcentric_共用ROI背景_事前設計.md)取代；保留草案與兩輪共識歷史，不改P56 | P57正式卡凍結；使用者已授權訓練 | 作廢中 |
| 2026-11-11 | 整頁：DADS-SAM 與 SAM decoder 日期快照 | [原頁](../outputs/20261111_DADS-SAM與SAM_decoder嘗試.md) | 已併入 [DADS-SAM](models/DADS-SAM.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：LFMDA 日期快照 | [原頁](../outputs/20261111_LFMDA模型路線.md) | 已併入 [LFMDA](models/LFMDA.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：Prithvi／DeepLabV3 日期快照 | [原頁](../outputs/20261111_Prithvi_DeepLabV3主線.md) | 已併入 [Prithvi_DeepLabV3](models/Prithvi_DeepLabV3.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：EUDA／IntraDA 日期快照 | [原頁](../outputs/20261111_光學EUDA與IntraDA嘗試.md) | 已併入 [EUDA_IntraDA](models/EUDA_IntraDA.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：SpectralGPT／UperNet 日期快照 | [原頁](../outputs/20261111_替代模型SpectralGPT與UperNet.md) | 已併入 [替代模型](models/替代模型_SpectralGPT_UperNet.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：模型路線日期快照 | [原頁](../outputs/20261111_模型路線總覽.md) | 已併入 [模型路線總覽](models/模型路線總覽.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：無監督候選日期快照 | [原頁](../outputs/20261111_無監督候選模型_iForest與DeepRX.md) | 已併入 [無監督候選](models/無監督_iForest_DeepRX.md) 常青頁 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：DeepLabV3+ 舊工程頁 | [原頁](models/DeepLabV3+.md) | 已整理入 [早期模型](models/早期模型_DeepLabV3+_OSDMamba.md) 常青頁，原工程配置僅作歷史 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：OSDMamba 舊工程頁 | [原頁](models/OSDMamba.md) | 已整理入 [早期模型](models/早期模型_DeepLabV3+_OSDMamba.md) 常青頁，原工程配置僅作歷史 | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：新資料處理路由日期快照 | [原頁](../outputs/20261111_新資料處理路由_GT-centric與ROI.md) | 已併入 [新資料處理路由](pipeline/新資料處理路由.md) | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：來源分折與封存測試日期快照 | [原頁](../outputs/20261111_來源分折與封存測試稽核.md) | 已併入 [來源分折與封存測試](datasets/來源分折與封存測試.md) | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：資料集與物理標記日期快照 | [原頁](../outputs/20261111_資料集現況與物理標記清冊.md) | 已併入 [資料集與物理標記](datasets/資料集與物理標記.md) | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：研究問題日期快照 | [原頁](../outputs/20261111_研究問題與未解事項.md) | 已併入 [研究問題與未解事項](concepts/研究問題與未解事項.md) | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：Docker 遠端故障日期快照 | [原頁](../outputs/20261111_Docker升級與Codex遠端故障紀錄.md) | 已併入 [Docker_環境設定](environment/Docker_環境設定.md) | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | 整頁：2026-07 資料分折策略頁 | [原頁](datasets/dataset_split_strategy.md) | 現行分折定位及 scene 獨立即可泛化的前提已被來源稽核和新名單取代；見[現行頁](datasets/來源分折與封存測試.md) | 使用者（WP3 裁決） | 作廢中 |
| 2026-11-11 | GT 過寬為 pooled IoU 主因的標題與 §5(b) | [原頁](experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) | 同頁 §10 的 51 景量化與使用者標註證詞改判真漏抓 | 研究證據（2026-07-09）；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | Gulf_20210607「GT 過寬／大片無訊號水」對照解釋 | [原頁](experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) | 同頁 §10 不支持以鬆標註解釋高準低召 | 研究證據（2026-07-09）；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | §5 兩景差異只由標註緊鬆造成 | [原頁](experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) | precision／recall 不能單獨分辨鬆標與真漏，使用者證詞支持後者 | 研究證據（2026-07-09）；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | cascade 降級理由中的「GT 過寬」 | [原頁](experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) | 同頁 §10 改判真漏抓；cascade 降級本身仍有效 | 研究證據（2026-07-09）；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | pooled 0.33 多為標註／指標假象的結論 | [原頁](experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) | 同頁 §10 指向真實召回不足 | 研究證據（2026-07-09）；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | extent-polygon GT 系統低估精準偵測器的論文主張 | [原頁](experiments/20260709_baseline錯誤分析_GT過寬與方向二降級.md) | 同頁 §10 已收回且與使用者標註證詞矛盾 | 研究證據（2026-07-09）；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | P37 source-only 頁「不合併為 24 景 IoU」 | [原頁](experiments/20261101_P37_LFMDA_SegFormerB2_sourceonly_結果.md) | 11-03 使用者改定新增五張標註外為背景；原 P37 判定不變 | 使用者（2026-11-03 裁決） | 作廢中 |
| 2026-11-11 | P37 source-only 頁「19 張與新增五張並列」呈現規則 | [原頁](experiments/20261101_P37_LFMDA_SegFormerB2_sourceonly_結果.md) | 11-11 使用者改為大林 2 張與其他 22 張 | 使用者（2026-11-11 裁決） | 作廢中 |
| 2026-11-11 | P37 Lane B 頁「不得合併 24 景 IoU」 | [原頁](experiments/20261101_P37_臺灣24景補充_LaneB結果.md) | 11-03 使用者改定新增五張標註外為背景；Lane B 結果不變 | 使用者（2026-11-03 裁決） | 作廢中 |
| 2026-11-11 | P37 Lane B 頁「19 張與新增五張並列」呈現規則 | [原頁](experiments/20261101_P37_臺灣24景補充_LaneB結果.md) | 11-11 使用者改為大林 2 張與其他 22 張 | 使用者（2026-11-11 裁決） | 作廢中 |
| 2026-11-11 | P37 Lane B 頁「24 景效益須補確認背景標註」待辦 | [原頁](experiments/20261101_P37_臺灣24景補充_LaneB結果.md) | 11-03 使用者已定標註外為背景；是否另立卡依新實驗規則 | 使用者（2026-11-03 裁決） | 作廢中 |
| 2026-11-11 | P7/P8/P9 週結「P7 證明配額不能綁油量」 | [原頁](experiments/20260831_週結_背景patch配額三部曲P7P8P9.md) | P7 同時改 BG index 順序與步數，只能作支持性機制證據 | P7 補充稽核；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁「每窗都含油」 | [原頁](pipeline/GT_expand_pipeline.md) | 實際另混入背景窗 | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁「不做重組」 | [原頁](pipeline/GT_expand_pipeline.md) | 已啟用 gt_aware 重組 | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁「油像素約 42:58、無需加權」 | [原頁](pipeline/GT_expand_pipeline.md) | 背景窗混入後油像素比例約 0.059 | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁原 patch 數 2897 | [原頁](pipeline/GT_expand_pipeline.md) | 2026-07-10 依程式校正為 2893 | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁「Tversky 唯一通過舊雙 gate」 | [原頁](pipeline/GT_expand_pipeline.md) | 舊雙 gate 與非決定性訓練失效 | [資料溯源評估](experiments/20260716_資料溯源洩漏與評估合約v1.md)；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁「per-patch OilIoU 為主要指標」 | [原頁](pipeline/GT_expand_pipeline.md) | 後續改用重組口徑 | 2026-07 評估修訂；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | GT_expand 頁「正式驗收雙 gate」 | [原頁](pipeline/GT_expand_pipeline.md) | 2026-07-18 改 Evaluation Contract v1.0 | [資料溯源評估](experiments/20260716_資料溯源洩漏與評估合約v1.md)；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | 0422 訓練頁「early stop 依 val OilIoU」 | [原頁](pipeline/VRT_pipeline_02_模型訓練.md) | 當時程式實依 val_miou | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | 0422 訓練頁「EMA decay 0.9997」 | [原頁](pipeline/VRT_pipeline_02_模型訓練.md) | 當時程式實為 0.0 | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | 0422 訓練頁「座標 TXT 是 x,y,w,h」 | [原頁](pipeline/VRT_pipeline_02_模型訓練.md) | 實際由檔名編碼座標 | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | 0422 訓練頁「best.pt 依 val OilIoU」 | [原頁](pipeline/VRT_pipeline_02_模型訓練.md) | 當時程式實依 val_miou | 2026-07 程式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | VRT 前處理頁「mask 與影像同目錄」 | [原頁](pipeline/VRT_pipeline_01_前處理.md) | 實際集中於 `full_band/mask/` | 2026-07 路徑核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | MS6 資料頁「JSON 只在 `full_band/JSON/`」 | [原頁](datasets/ms6_sen2like.md) | 實際分布集中與場景內兩處 | 2026-07 manifest 核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | MS6 資料頁「影像已是完整 COG」 | [原頁](datasets/ms6_sen2like.md) | 缺 overviews，嚴格為 tiled GeoTIFF | 2026-07 格式核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | MS6 資料頁「檔案已存反射率」 | [原頁](datasets/ms6_sen2like.md) | 檔案仍為 DN，讀取時才除 10000 | 2026-07 單位核查；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | 凍結卡 `20260715_prithvi_upernet全景移植路線` 的 external-84 最乾淨外部驗證定位 | [原卡](../.agents/decisions/20260715_prithvi_upernet全景移植路線.md) | 同卡 07-16 amendment 與[來源稽核](experiments/20260716_資料溯源洩漏與評估合約v1.md)改定 same-collection cohort；原卡不改 | 2026-07-16 來源稽核／Claude×Codex 共識 | 作廢中 |
| 2026-11-11 | 凍結卡 `20260711_研究路線重排與OOD_holdout` 的 36 景完整封存終評資格 | [原卡](../.agents/decisions/20260711_研究路線重排與OOD_holdout.md) | P44 VAL 至少用了灣流號 8 景選模，36 景整體不再完整未碰；原卡不改 | 2026-11-10 來源稽核；Codex WP3 登錄 | 作廢中 |
| 2026-11-11 | 凍結卡 `20261101_P37_臺灣24景補充推論設計` 的未標油拒算及不得合併 24 景 IoU 限制 | [原卡](../.agents/decisions/20261101_P37_臺灣24景補充推論設計.md) | 11-03 使用者改定標註外作背景；僅取代後續評估規則，Lane B 原結果不改；原卡不改 | 使用者（2026-11-03 裁決） | 作廢中 |
| 2026-11-11 | 整張凍結卡 `20261101_P37_LFMDA_SegFormerB2_sourceonly設計`（v1） | [原卡](../.agents/decisions/20261101_P37_LFMDA_SegFormerB2_sourceonly設計.md) | [v2 凍結卡](../.agents/decisions/20261101_P37_LFMDA_SegFormerB2_sourceonly設計_v2.md)在開跑前明定取代 v1；v1 的 mean/std 與 raw255 範圍有實質錯誤，原卡不改 | P37 設計 v2 裁決（2026-11-01） | 作廢中 |
| 2026-11-17 | 方向卡稱 TRAIN GT-centric「正例」1,737 張及據此換算 BG 1,737／2,258／2,606 張 | [原卡](../.agents/decisions/20261117_GoM_GTcentric_純隨機背景比例_設計方向.md) | [P56 凍結卡](../.agents/decisions/20261117_P56_GoM_GTcentric_全池隨機背景比例_事前設計.md)稽核：1,737 是 GT-centric 座標總數，其中 1,280 張含有效油、457 張零油；使用者選擇保留全部座標並將 457 張計入固定背景，另加隨機 BG 823／1,207／1,463 張；原卡不改 | P56 開跑前稽核與使用者 2026-11-17 裁決 | 作廢中 |
| 2026-11-29 | P72 結果卡與知識頁「Δsmall +.005」 | [結果卡](experiments/20261128_P72_HRDA_HA512滑窗三seed_no_decisive_difference_結果.md)、[尺度自適應_Global-Local分割](concepts/尺度自適應_Global-Local分割.md) | decision.json 為 +.0045，更正為 +.004（四捨五入筆誤，結論不變） | 使用者／主對話交辦 | 作廢中 |
| 2026-12-20 | NC Stage 1 工程頁「品質趨勢警訊」將 GoM VAL recall 流失（.7475→.3235）與保守化詮釋為模型劣化 | [NC 原解析度 1024 Stage 1 工程實測](pipeline/NC原解析度1024_Stage1工程實測與記憶體.md) | 這些現象全發生在 source domain；臺灣 24 景上學生 recall 反高於老師（all24 .7871 vs .6770），為 UDA 應有行為，先前是口徑錯置（數字本身仍有效，只作廢詮釋）；12-19 handoff 快照同述已被覆寫 | 主對話核對（Claude）；待使用者確認 | 作廢中 |
| 2026-12-21 | P94 結果卡「臺灣未開啟，這是 GoM source-only 結果」之說法（卡頭標籤與 §8） | [結果卡](experiments/20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果.md) | 使用者 12-21 授權臺灣 24 景評分，已補 §10；GoM 端數字不變，只作廢「臺灣未開」之說法；同日知識頁一併改寫 | 使用者（2026-12-21 授權）；主對話交辦 | 作廢中 |
| 2026-12-22 | 「P94 小油污增益成立且跨域也成立」及「GoM +.0348 ≈ 臺灣 +.0339 是跨域一致性的直接證據」之解讀（數字不變） | [結果卡 §11](experiments/20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果.md)、[評估口徑](concepts/評估口徑.md)、[研究問題與未解事項](concepts/研究問題與未解事項.md)、[模型路線總覽](models/模型路線總覽.md)、[尺度自適應_Global-Local分割](concepts/尺度自適應_Global-Local分割.md) | 補查 baseline 三 seed：S42 是小油污最差者；baseline S44 GoM small .2067≈P94 .2085、臺灣 small .3233>P94 .2807；P94 臺灣 macro-over-bins .4179 在 baseline 範圍 .3840–.4313 內；分不出 VSCP 效果與 seed 波動 | 主對話（Claude）自行更正 | 作廢中 |
| 2026-12-22 | 「P94 畫得更小、更緊，可解釋三種口徑的全部符號差異」之解讀（數字不變） | [結果卡 §11](experiments/20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果.md)、[研究問題與未解事項](concepts/研究問題與未解事項.md)、[模型路線總覽](models/模型路線總覽.md) | 只適用中、大油污；臺灣 small pred/GT 1.258→1.714、FP 83,189→94,954，是畫得更多 | 主對話（Claude）自行更正 | 作廢中 |
| 2026-12-22 | 「S43／S44 臺灣評分未授權／須另行授權」之說法 | [結果卡](experiments/20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果.md)、[研究問題與未解事項](concepts/研究問題與未解事項.md)、P94 補 seed 卡摘要、handoff | 使用者 12-22「都接著跑24 景預測和評分啦」授權 S43／S44 臺灣預測與評分（後續：同日實驗取消，授權隨之失效，見下一列；現況＝未授權） | 使用者（2026-12-22 授權） | 作廢中 |
| 2026-12-22 | 「P94 補 S43／S44 已授權並排隊」「S43／S44 臺灣評分已授權」之說法 | [補 seed 卡摘要](../.agents/decisions/20261222_P94_補seed_S43S44_凍結卡摘要.md)、[結果卡](experiments/20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果.md)、[研究問題與未解事項](concepts/研究問題與未解事項.md)、[模型路線總覽](models/模型路線總覽.md) | 使用者 12-22「幫我取消一下 這個實驗好了 VSCP這個先不要做」，15:33:28 停佇列，授權失效，未啟動任何訓練 | 使用者（2026-12-22） | 作廢中 |
| 2026-12-23 | P64 Stage 2 草稿 A 組的 SAM 區域與 LRH 步驟作為後續待辦的資格（不作廢其設計討論；不含 SAM 的自訓練維持擱置） | [P64 Stage 2 草稿](../.agents/decisions/20261122_P64_LFMDA_ctx學生_Stage2_事前設計.md) | 使用者裁決「關閉SAM的部分」，延續 12-15 SAM 路線關閉；見 [裁決頁 §5](../.agents/decisions/20261215_SAM路線收尾_不適用本任務.md) | 使用者 | 作廢中 |
| 2026-12-23 | 11-24 三方對等試行的「重大決策須經三方收斂後才回報」規則（不作廢試行期間各案的共識結論） | [試行決策](../.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md) | 使用者選擇任兩方收斂即可、agy 選擇性；取代卡 [新決策](../.agents/decisions/20261223_三方試行結束_任兩方收斂即可.md) | 使用者 | 作廢中 |
