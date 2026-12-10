---
date: 2026-11-20
type: experiment
stage: evaluation
status: completed
tags: [p60, gom, gt-centric, background-source, roi-restricted, three-seed, taiwan24, fp, inconclusive, exploratory-nonblind]
validity: current
---

# P60 GoM 固定 GT＋新增背景限制在 ROI 內 vs P56 r15：結果（inconclusive）

> 結果卡（7–9）。**事後補寫**：P60 於 2026-11-20 04:38（+08）完成，當時未建結果卡（handoff 長期標「待結案」）；2026-12-10 補建，結論由使用者授權主對話給定。設計卡 [[20261119_P60_GoM固定GT_ROI限制背景來源_事前設計]]（FROZEN v1，2026-11-19，Claude Opus5/high R4 與主持均 ACCEPT）；對照基礎 [[20261118_P56_GTcentric背景比例r10r13r15_背景放大壓低臺灣FP_結果]]。repo 卡在獨立 worktree：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand_p60_20261119/analysis/p60_roi_bg_source_20261119/`（含 `CARD.md`、`criteria.json`）。

## 7. Evidence / Result

**設定**（見設計卡）：與 P56 r15（油:總背景＝1:1.5）逐 seed 配對，固定 1,737 張 GT-centric 座標（1,280 含油＋457 零油）與新增背景 1,463 張；**唯一差別**是新增背景候選由「GoM TRAIN 整景 33,892 窗」縮為「完整落在凍結 TRAIN 3840 ROI 內」（3,805 窗／162 景；3 景零候選，不補配額）。訓練、選模（macro-3）、臺灣 24 張評估（GT 衍生 3840 ROI、stride 128＋TTA、fp32）皆同 P56；seed 42／43／44。

**執行**：2026-11-19 20:24（+08；pipeline.log UTC 12:24）起，11-20 04:38 完成，全部 EXIT=0；無塌縮（`collapse_contaminated=false`）。訓練長度／best：S42 104,000 步、best VE18；**S43 36,000 步、best VE1**；S44 92,000 步、best VE15（皆早停）；GoM VAL macro-3 best .227／.233／.229（P56 r15 .238／.244／.264）。

**主端點（凍結，臺灣 24 張 pooled FP 相對變化 r_s＝(FP_ROI−FP_P56)/FP_P56）**

| seed | P56 r15 FP | ROI FP | r_s |
|---|---|---|---|
| 42 | 1,232,516 | 895,187 | −27.4% |
| 43 | 740,667 | 2,520,171 | **+240.3%** |
| 44 | 963,449 | 866,610 | −10.1% |
| 平均 | 978,877 | 1,427,323 | mean +67.6%，se 86.5%（sample sd 150%） |

絕對 FP 差（敏感度尺度）：−337,329／+1,779,504／−96,839，平均 +448,445，se 669,140。兩尺度皆未達「三 seed 同號且 |mean|>2se」→ **相對、絕對判讀皆 inconclusive**，總判 `inconclusive`（`reports/decision.json`）。

**偵測代價（描述，工程旗標 mean(Δ)≤−.03 且 −mean>2se 皆未觸發）**：臺灣全 24 OilIoU Δ +.016（se .033）、Recall Δ +.090（se .073）；大林 IoU Δ +.073（se .054）、Recall Δ +.117；其他 22 IoU Δ −.017（se .036）、Recall Δ +.053；GoM VAL 大／中／小 IoU Δ +.013／−.076／+.005、macro-3 Δ −.019（se .008）。無額外塌縮 seed。

**臺灣 oil IoU（三 seed mean±sd）**：全 24 ROI .272±.042 vs P56 r15 .256±.031；大林 .378±.021 vs .305±.114；其他 22 .209±.039 vs .226±.031。ROI 組 FP（三 seed 平均）：全 24 1,427,323、大林 198,016、其他 22 1,229,307（P56 r15：978,877／110,302／868,575）。

**九項指標逐 run（全 24；TN＝計分像素−TP−FP−FN）**

| run | OilIoU | Precision | Recall | F1 | mIoU | TP | FP | FN | TN |
|---|---|---|---|---|---|---|---|---|---|
| ROI／S42 | 0.297 | 0.439 | 0.480 | 0.459 | 0.646 | 700,512 | 895,187 | 759,417 | 367,152,742 |
| ROI／S43 | 0.223 | 0.260 | 0.607 | 0.364 | 0.607 | 886,598 | 2,520,171 | 573,331 | 365,527,758 |
| ROI／S44 | 0.295 | 0.442 | 0.470 | 0.455 | 0.645 | 685,622 | 866,610 | 774,307 | 367,181,319 |
| P56 r15／S42 | 0.283 | 0.382 | 0.522 | 0.441 | 0.639 | 761,783 | 1,232,516 | 698,146 | 366,815,413 |
| P56 r15／S43 | 0.263 | 0.439 | 0.397 | 0.417 | 0.629 | 579,238 | 740,667 | 880,691 | 367,307,262 |
| P56 r15／S44 | 0.222 | 0.358 | 0.368 | 0.363 | 0.608 | 537,481 | 963,449 | 922,448 | 367,084,480 |

大林／其他 22 與 GoM VAL（整體與大中小）的逐 run 九項見 `reports/RESULTS.md`、`reports/complete_metrics.csv`；Excel `P60_restructured.xlsx`；W&B run 連結在 `RESULTS.md`（本卡未逐一核對）。

來源（`_kind`＝recon，ROI unique-pixel pooled）：`/home/alanyh/oil_dataset/new/_p60_roi_bg_source_20261119/{eval_result.json,reports/decision.json,reports/RESULTS.md,reports/paired_effects.json,pipeline.log}`；判準 `criteria.json`（sha256 `82128ce0…`）。

## 8. Answer / Finding

**不可判定。把新增背景來源限制在 ROI 內，未能穩定降低臺灣 FP**：三 seed 中兩個 seed FP 降低（−27%、−10%），S43 FP 大增（+240%，2.52M，使平均 FP 反升），方向不一致，n=3 下不構成 FP 下降的證據；亦不構成「ROI 限制使 FP 上升」的證據（兩尺度皆未達三 seed 同號）。偵測面沒有工程幅度的下降，但這不改變 FP 端點的不可判定。**此方向（限制新增背景來源）不再追**（使用者授權主對話給定的結論，2026-12-10）。

- 與第 6 步門檻對照：落在「支持 FP 下降」與「反向」之間，即不可判定；未達支持、不是否定。
- 重要限制：非盲、探索性；候選池縮小（162 景）、背景多樣性與跨 seed 重疊改變皆屬同一政策的組成，不能歸因為純 ROI 幾何；S43 best VE1／36,000 步的訓練長度差異未單獨拆解。
- 後續處理 FP 的工作已轉到其他路線（HRDA／ctx／V3+ 等，見 [[研究問題與未解事項]]）；**這不表示 FP 問題已解決**——P56 觀察到的「背景比例放大壓低 FP」仍屬待驗描述。

## 9. Decision / Next

- 這條路線：收線（新增背景限制在 ROI 內不再追）。
- 未被排除的替代解釋：S43 的 FP 暴增來自候選池縮小、單 seed 訓練動態或早期 VE1 checkpoint，皆未拆解；P56 r15 對照 seed 間 FP 本身就差 .74M–1.23M。
- 下一張卡：無。

**知識頁影響**
- [[背景比例研究線]]：新增「GoM GT-centric 固定正例下的背景張數與來源（P56、P60）」一節，其中 P60 條目記 inconclusive、S43 FP 大增、方向不再追。
- [[研究問題與未解事項]]：新增列「背景比例放大是否降低臺灣 FP」併入 P60 結果（方向收線、非 FP 問題已解）。
- 被推翻的舊說法：無，勘誤表不變。
