---
date: 2026-11-11
type: experiment
stage: evaluation
status: completed
tags: [p51, gom-only, roi3840, three-seed, taiwan24, no-decisive-difference]
validity: current
---

# P51 GoM-only ROI 資料制度三 seed：結果（no_decisive_difference）

> 結果卡（7–9）。**事後補寫**：P51 於 2026-11-11 18:44 結案，當時只在 index 與 log 留下數字，結果卡於 2026-12-10 依使用者裁決（「就把結果搬進去」，照原判定、不下新結論）補建。設計卡 [[20261111_P51_GoM_only_ROI資料制度_設計]]（FROZEN v3，Codex R3 ACCEPT）；repo 正本 `analysis/p51_gom_only_roi_20261111/P51_CARD.md`。後續同流程的 P52 見 [[20261113_P52_GoM_stratval_macro3_結果]]。

## 7. Evidence / Result

**設定**（來自設計卡）：P44 自然比例 ROI 流程，TRAIN 與選模 VAL 都只用 GoM（TRAIN 158 景／181 ROI、VAL 25 景／26 ROI），其餘與 P44 baseline 相同（Prithvi-EO-2.0 300M＋DLV3、六波段、Tversky .3／.7、40 VE×4,000 步、patience 8）；seed 42／43／44。對照組＝自然比例 baseline：P44 S42＋P48 S43／S44。臺灣 24 張 GT 衍生 ROI（stride 128＋TTA、fp32），run 內像素加總後跨 seed 平均，分大林（2 張）與其他 22 張。

**執行**：2026-11-11 09:54 起（`launch.log`，commit 9e85ed5），S42／S43／S44 訓練分別於 13:28／17:12／18:32 結束，18:44 評分完成，全部 EXIT=0。P51 三個 run 無塌縮（旗標：24 張合計 pred/gt <0.2 或單一類別）；**baseline S44 塌縮**（大林 .007、其他 22 .089）。GoM 25 景 VAL best（oil IoU，pooled）：S42 VE20 .173、S43 VE18 .193、S44 VE1 .143；baseline 用 P44 37 景 VAL，兩者**不可互比**。

**臺灣 oil IoU（run 內像素加總；S42／S43／S44 → 三 seed mean±sd）**

| 子集 | P51 GoM-only | 自然比例 baseline（P44 S42／P48 S43,S44） |
|---|---|---|
| 大林 2 張 | .209／.304／.169 → .228±.069 | .342／.427／.007 → .258±.222 |
| 其他 22 張 | .172／.187／.269 → .209±.052 | .267／.280／.089 → .212±.107 |

**預先登記判讀（Δ＝mean(P51)−mean(baseline)；Δ≥.03 且 >2·se 才判 higher／lower，se＝√(sd₁²/3+sd₀²/3)）**

| 子集 | Δ | se | 判讀 |
|---|---|---|---|
| 大林 | −.031 | .134 | no_decisive_difference |
| 其他 22 | −.003 | .069 | no_decisive_difference |

逐 seed 配對 Δ（不參與判讀）：大林 −.132／−.123／+.163；其他 22 −.095／−.093／+.180。

**敏感度（非判讀）**：排除塌縮的 baseline S44 後，baseline 大林 .384（n=2）、其他 22 .274（n=2），P51 兩欄皆低於之。

**九項指標（run 內像素加總；TN＝計分像素−TP−FP−FN）**

大林 2 張（計分像素 29,491,200，GT 油 849,893）

| run | OilIoU | Precision | Recall | F1 | mIoU | TP | FP | FN | TN |
|---|---|---|---|---|---|---|---|---|---|
| P51／S42 | 0.209 | 0.614 | 0.241 | 0.346 | 0.592 | 205,108 | 129,207 | 644,785 | 28,512,100 |
| P51／S43 | 0.304 | 0.576 | 0.391 | 0.466 | 0.639 | 332,663 | 244,648 | 517,230 | 28,396,659 |
| P51／S44 | 0.169 | 0.509 | 0.203 | 0.290 | 0.570 | 172,122 | 166,084 | 677,771 | 28,475,223 |
| baseline／S42 | 0.342 | 0.614 | 0.435 | 0.509 | 0.659 | 369,548 | 232,051 | 480,345 | 28,409,256 |
| baseline／S43 | 0.427 | 0.665 | 0.543 | 0.598 | 0.703 | 461,739 | 232,452 | 388,154 | 28,408,855 |
| baseline／S44（塌縮） | 0.007 | 0.544 | 0.007 | 0.013 | 0.489 | 5,628 | 4,716 | 844,265 | 28,636,591 |

其他 22 張（計分像素 340,016,658，GT 油 610,036）

| run | OilIoU | Precision | Recall | F1 | mIoU | TP | FP | FN | TN |
|---|---|---|---|---|---|---|---|---|---|
| P51／S42 | 0.172 | 0.326 | 0.267 | 0.294 | 0.585 | 163,118 | 337,414 | 446,918 | 339,069,208 |
| P51／S43 | 0.187 | 0.289 | 0.347 | 0.315 | 0.592 | 211,423 | 520,258 | 398,613 | 338,886,364 |
| P51／S44 | 0.269 | 0.465 | 0.390 | 0.424 | 0.634 | 237,661 | 273,608 | 372,375 | 339,133,014 |
| baseline／S42 | 0.267 | 0.326 | 0.599 | 0.422 | 0.632 | 365,427 | 756,514 | 244,609 | 338,650,108 |
| baseline／S43 | 0.280 | 0.371 | 0.532 | 0.438 | 0.639 | 324,836 | 550,029 | 285,200 | 338,856,593 |
| baseline／S44（塌縮） | 0.089 | 0.304 | 0.111 | 0.163 | 0.543 | 67,910 | 155,548 | 542,126 | 339,251,074 |

來源（`_kind`＝recon，ROI unique-pixel pooled）：`/mnt/Oil_new_nas/alanyh/oil_dataset/new/_p51_gom_only_roi_20261111/{eval_result.json,eval_per_scene.csv,launch.log}`（原 W 路徑 `/home/alanyh/oil_dataset/new/_p51_gom_only_roi_20261111/` 已於 11-20 搬 NAS）；圖 `figures/P51_taiwan_summary.png`、`figures/P51_taiwan24_roi_predictions.pdf`。Excel：依使用者 2026-11-11 裁決比照 P44～P50 豁免，未建共用 Excel；W&B 以 tag `P51_GoM_only` 區分（run 名稱沿用 `P44_S{seed}`），連結未逐一核對。

## 8. Answer / Finding

**不可判定（依預先登記規則為 `no_decisive_difference`，大林與其他 22 張皆是）。**

- 與第 6 步門檻對照：大林 Δ −.031 雖達 −.03 量級，但 −Δ（.031）遠小於 2·se（.269）；其他 22 的 |Δ|（.003）<.03。兩欄都落在「higher／lower 兩者之間」，故為 no_decisive_difference。
- 描述性：GoM-only 沒有比全球自然比例明顯好；其他 22 張平均兩者幾乎相同（.209 vs .212），P51 三 seed 的 sd（.052）小於 baseline（.107）。
- baseline S44 塌縮撐大其 sd 與 se，使規則在此設定下不易判出方向；配對 Δ 前兩 seed 為負、第三 seed 為正（S44 baseline 塌縮所致），不用於判讀。
- 不得寫成「GoM-only 較差／較好」；僅 3 seed、大林僅 2 張、臺灣為重用非盲基準。

## 9. Decision / Next

- 這條路線：收線；後續同流程只換 VAL／選模的 P52 亦為 no_decisive_difference（見 [[20261113_P52_GoM_stratval_macro3_結果]]）。
- 未被排除的替代解釋：TRAIN 範圍、VAL 選模（GoM 25 景）、單窗曝光量（總步數固定、資料少 44%，每窗曝光約 1.8 倍）、正負窗比例（1:36→1:32）同時改變，無法歸因單一因素；baseline S44 塌縮。
- 下一張卡：P52（已結案）。

**知識頁影響**
- [[研究問題與未解事項]]：「GoM-only 的資料制度有利臺灣嗎？」列把「P51 另有結果卡尚未建立」改為連到本卡，並標明 P51 數字來源為本卡。
- [[P44_ROI滑窗基線]]：無需改（該頁 P51 相關句已於 2026-11-15 移除；baseline 數字未變）。
- 被推翻的舊說法：無，勘誤表不變。
- index 的 P51 完成行（內含數字）改為一頁一行指向本卡，數字移除（CLAUDE.md §3.1）。
