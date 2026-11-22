---
date: 2026-11-18
type: summary
tags: [oil-spill, gom, roi, gt-centric, sampling, consensus, p57]
validity: superseded
superseded_by: "[[20261118_P57_ROI滑窗與GTcentric_共用ROI背景_事前設計]]"
---

# P57｜ROI滑窗與GT-centric：共用ROI背景的設計草案

> ⚠ 已作廢作為啟動正本（2026-11-18，正式卡凍結）：改看[[20261118_P57_ROI滑窗與GTcentric_共用ROI背景_事前設計]]；本頁保留兩輪設計歷史，並非撤銷該討論。

> 後續授權更新（2026-11-18 18:58）：使用者已明確說「OK就下去跑實驗」。主線正於獨立worktree實作與驗證，尚未launch、正式卡尚未凍結；以下保留設計討論當時的授權狀態。凍結與實際啟動另待正式CARD／FROZEN／commit及process證據。

**狀態：DRAFT r2，設計方向已協商，未凍結、未排程、未授權訓練。** 本頁不是 frozen prereg；使用者本輪授權設計與詢問Claude，沒有新訓練、kill、commit/push或修改P56授權。P57為暫編。問題形成於已見P52與P56中途臺灣結果後，屬非盲探索性設計，不能稱全新盲測。取代卡：無。

repo單一候選稿：`analysis/roi_vs_gtcentric_shared_bg_20261118/CARD_DRAFT.md`；討論紀錄：同目錄 `DECISION.md`。repo根目錄為 `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand`。

## 1. Objective

在GoM訓練、臺灣GT位置輔助3840 ROI推論下，固定背景清單，比較ROI滑窗與GT-centric兩套含油patch生成政策。

## 2. Problem

P52與P56同時改變含油清單、背景範圍與數量，不能由兩者分數歸因取油方式。本輪固定完整ROI背景，研究正例生成政策整包效果；不是單獨取窗位置的因果比較。

## 3. Research Question

相同GoM TRAIN165景／VAL30景、相同149,104張ROI背景座標、相同模型與訓練／選模規則下，全部ROI滑窗含油patch與GT-centric實含油patch對臺灣24景pooled OilIoU及FP／recall的淨效應為何？不重做P7逐景配額、P45每batch固定油窗，也不併HNM。

## 4. Hypothesis

GT-centric樣本較精簡且油區較集中，可能欠缺偏移／截斷上下文；ROI滑窗提供更多位置與重複曝光。不從已見臺灣分數指定方向，採雙向較高／較低／不可判定規則。

## 5. Method與已核對資料

| 組別 | 實含油patch | 背景patch | 總patch | 來源 |
|---|---:|---:|---:|---|
| A ROI-all | 4,749 | 149,104 | 153,853 | P52原清單；通過重用gate後沿用三seed |
| B GT-oil＋ROI-BG | 1,280 | 149,104 | 150,384 | GT實含油座標＋A完全相同的背景子序列 |

- 背景相同指 `(scene,x,y)`、順序、來源mask/VRT完全相同；取P52 `keep==1 && oil_px==0`，不套P56原圖stride512的33,892候選池。raw0為油、raw1/2/255沿P44映背景；零raw油不代表全景均經人工核實無油。
- 新B不額外加入457張GT零油近油窗，因它們與A背景的座標交集為0。**這只是新草案的清單定義，P56保留1,737座標的裁決及產物不動。** B不等於P56政策，不重用P56任何run，也不回溯解釋P56組間差。
- TRAIN165／VAL30（小中大各10）沿P52；Prithvi-EO-2.0 300M＋DLV3、6波段、Tversky0.3/0.7、原增強與AdamW、batch16。均勻清單輪抽，4,000步／VE、max40VE、patience8；GoM VAL stride256無TTA，macro-3選best，同分取較早者。
- Seed42／43／44。正常僅新增B三run；A重用失敗先停止回報，不自動重訓。P52 checkpoint／config／code／清單manifest／prediction identity與檔SHA三seed已通過；完整原始來源重hash仍是launch前gate。
- 臺灣24同GT-derived3840 ROI、stride128＋TTA、fp32；先image-only prediction與SHA驗證，再讀GT。不用臺灣調threshold／清單／選模。
- 九項結果（OilIoU、P、R、F1、mIoU、TP、FP、FN、TN）逐seed、all24／大林2／其他22／VAL大小分報，比率mean±sample SD。公版三頁Excel與W&B九項Table／summary須在新runner實作後驗證；目前未實作runner/config/launch腳本，不虛稱歷史A已補齊W&B。

### 稽核與歸因邊界

來源：同repo目錄 `AUDIT.json`、`P52_REUSE_GATE.json`、`ENVIRONMENT_AUDIT.json`、`DESIGN_RECEIPT.json`。

- 兩組含油窗均涵蓋165 TRAIN景，小中大各55景；ROI含油窗542／1,141／3,066，GT119／270／891。GT1,280窗全部完整落在某一P52 ROI內，且六波段invalid_frac均0；P524,749窗全部含有效油。
- 油像素重複曝光sum：ROI26,350,353，GT10,317,265；每窗油像素中位數2,224對4,117。均勻抽樣含油窗機率A3.0867%、B0.85115%。**背景清單相同不等於背景抽數或像素監督曝光完全相同。** 正例數、位置、含油比例、重複曝光、有效窗篩選與實際更新步數皆屬政策效應。
- unique有效油覆蓋ROI6,669,242、GT6,672,484、交集6,669,240，近乎一致但非同集合。GT-only3,244像素來自`20220425_S2_15RVM`被ROI整窗invalid>10%剔除的窗；ROI-only2像素在`20200407_S2_16RCS`，與歷史GT單row中心取整off-by-one一致。保留凍結座標並揭露，未修資料，不宣稱純幾何機制。
- 歷史P52與設計主機Python／torch／numpy／GPU型號已對到，但歷史cuDNN等細節未記錄，不稱完整環境或bitwise等價。新B需記實際環境指紋；若要同期重跑A或replay另經使用者授權。
- 不另加matched-count組；若要分離數量與幾何，另卡另授權。GoM VAL參與選模，列internal_selected_score；單split、三seed、同地點洩漏與臺灣非盲限制均保留。

## 6. Expected Evidence（啟動前隨正式卡凍結）

主端點Taiwan24 ROI unique-pixel pooled OilIoU，逐seed `d=B−A`、`Δ=mean(d)`、`se=sd(d,ddof=1)/√3`。沿既有通用門檻，不從目前臺灣數字反推：Δ≥+.03且Δ>2se為B較高；Δ≤−.03且−Δ>2se為B較低，其餘不可判定。這是操作判準，不是顯著性檢定。

值得後續驗證另需其他22景平均OilIoU不低於A超過.03、collapse數不增加。collapse沿P56：pred/GT<.2或全油／全背景；正式比較含全部seed，另報排除collapse敏感度。FP／recall作取捨描述，不把FP單獨下降當成功。GoM與臺灣方向相反時完整雙報並標不一致，不挑有利端點。第7–9步未有新實驗結果，不預寫優劣結論。

## 協商紀錄與provenance

| 回合 | 變化與立場 |
|---|---|
| R1盲提案 | Claude獨立推薦P56 r10少量背景方案；REVISE，blocking四項：estimand、457、W&B、資料有效性／覆蓋。 |
| R2同session | 主持明確採P52全ROI背景，內嵌已完成資料稽核；Claude撤回r10偏好，ACCEPT／BLOCKING=[]。主持亦ACCEPT設計方向。 |

停止原因：設計層收斂。A2 unique覆蓋在R2時尚待稽核，收斂後完成並補入草案，未改estimand或組別。殘餘限制及反證條件如上；共識不構成launch授權。

Requested／actual model均`claude-opus-5`，effort high，CLI2.1.327；同session `ed289224-e57b-441d-a02e-138953e9f251`，兩輪無fallback。Claude可讀repo、但R1 `/home`資料工具存取被拒；原始資料由主線與資料稽核agent核對後於R2內嵌，**不稱Claude直接驗過原始資料**，也未標整個harness不可用。Codex0.170.0讀檔probe與parity audit通過。

原始用量來源：`consensus/claude_r1.json`、`claude_r2.json`。下表保留各次CLI raw報值；resume可能為session累計，不相加推算總量或費用。

| 回合 | inputTokens | outputTokens | thinkingTokens | cacheReadInputTokens | cacheCreationInputTokens | total_cost_usd |
|---|---:|---:|---:|---:|---:|---:|
| R1 | 26 | 20,718 | 11,187 | 560,426 | 64,348 | 1.441773 |
| R2 | 28 | 23,895 | 12,863 | 624,774 | 82,699 | 1.736892 |

## 下一步與知識頁影響

使用者先審閱具體草案；新runner、共同背景清單、原始來源重hash、獨立驗證、公版Excel／W&B接線完成並凍結正式卡後，才可在另有明確訓練授權時launch。本次沒有新方法效能結果、不改基線或評估口徑，因此不改寫知識頁、不新增作廢勘誤。相關既有卡：[[20261117_P56_GoM_GTcentric_全池隨機背景比例_事前設計]]。
