---
date: 2026-11-29
type: experiment
stage: supervised
status: completed
tags: [p75, hrda, h-a, gt-centric, context-512, gom-only, no-decisive-difference, 2x2]
validity: current
---

# P75 HRDA H-A（context 512）GT 置中 context 窗三 seed vs P72 滑窗三 seed：結果（no_decisive_difference）

> 結果卡（7–9）。事前設計見 [[20261128_P75_HRDA_HA512_GT置中_三seed_事前設計]]（FROZEN v1，GT_expand 本機 commit f8086a3，不改判定規則）；正本 repo 卡 `analysis/p75_gtcentric_ha512_20261128/CARD.md` §6。判定只依 CARD §6；P72、P71 S42–S44 的 GoM VAL 與臺灣結果在凍結前已讀過（非盲）。比較是整包比較（清單約 P72 的 38%，與置中綁在一起），**不是純置中效應**。

## 7. Evidence / Result

**執行**：排在 P74 之後自動 launch；`[P75] EXIT=0 2026-11-29T13:50:01+08:00`（W `/home/alanyh/oil_dataset/new/_p75_gtcentric_ha512_20261128/launch.log`）。訓練 S42 11-28 18:28–11-29 01:23、S43 01:41–05:16、S44 05:34–13:31；best VE 19／6／23；三 seed 皆未塌縮。

**判定（CARD §6，3 對 3，獨立 SE ddof=1；來源 W `decision.json`）**：**`no_decisive_difference`**（此卡無平手規則，不做工程選擇）。

| 指標 | P75 均值±sd | P72 均值±sd | Δ（P75−P72） |
|---|---|---|---|
| macro-3 | .361±.010 | .351±.011 | +.010（獨立 SE .0086，未達 +.03） |
| 小 bin | .145±.015 | .136±.023 | +.009 |
| 中 bin | .438±.015 | .445±.023 | −.007 |
| 大 bin | .502±.046 | .473±.013 | +.029 |
| 大 bin 排除 15RVM | .496±.021 | .497±.015 | −.000 |

同 seed Δmacro-3（描述）：S42 −.002、S43 +.033、S44 −.001，即 +.010 的平均差主要來自 S43。描述性參考 P71（H-B 1024 GT 置中）三 seed macro-3 .354±.016（不進判定）。

**15RVM 單景 IoU（GoM VAL 大 bin 的主導景，各 seed 依 S42／S43／S44）**：P75 .567／.576／.372；P72 .387／.480／.459；P70 .638／.628／.671；P71 .402／.638／.371。P75 三 seed 範圍（.372–.576）本身就很寬，與 P72（.387–.480）重疊，單景不足以支持方向。

**臺灣 24 張（描述、非盲、不選模、不參與判定；oil IoU 像素加總、各 run best checkpoint；三 seed 平均±樣本 SD；只分大林 2／其他 22；來源 W `eval/taiwan_eval.json`、`eval/taiwan_per_scene.csv`）**

| 範圍 | P75 | P72 |
|---|---|---|
| 大林 2 張 | .508±.067（S42／S43／S44 .519／.437／.569） | .495±.061 |
| 其他 22 張 | .314±.022（.290／.333／.320） | .296±.006 |
| 全 24 張（合計 TP／FP／FN 重算） | .411 | .389 |
| 其他 22 張 pred/gt | 1.40 | 1.60 |

### 2×2 總表：context 尺度 × 訓練 context 窗位置（P70、P71、P72、P75，各 3 seed）

GoM v6 VAL（均值±sd；各卡 `decision.json`；描述，除下列正式判定外不構成判定）

| | context 窗 | macro-3 | 小 | 中 | 大 | 大（排除 15RVM） | 15RVM 平均 |
|---|---|---|---|---|---|---|---|
| P70 | 1024 滑窗 | .379±.016 | .131 | .442 | .563 | .500 | .646 |
| P71 | 1024 GT 置中 | .354±.016 | .154 | .436 | .471 | .473 | .470 |
| P72 | 512 滑窗 | .351±.011 | .136 | .445 | .473 | .497 | .442 |
| P75 | 512 GT 置中 | .361±.010 | .145 | .438 | .502 | .496 | .505 |

臺灣（描述、非盲，不用於設計）

| | 大林 2 | 其他 22 | 全 24 | 其他 22 pred/gt |
|---|---|---|---|---|
| P70 | .572±.135 | .282±.046 | .432 | 1.07 |
| P71 | .634±.082 | .337±.024 | .479 | 1.52 |
| P72 | .495±.061 | .296±.006 | .389 | 1.60 |
| P75 | .508±.067 | .314±.022 | .411 | 1.40 |

**已有的正式判定（各自預註冊，各只管一對）**
- P72 vs P70：`no_decisive_difference`；平手規則選 512，使用者尚未確認。
- P71 vs P70（含補 seed）：`inconclusive`。
- P75 vs P72：`no_decisive_difference`（本卡）。
- P71 vs P75（GT 置中下 1024 vs 512）**從未預註冊，僅描述**，不得當成判定。

## 8. 觀察與結論

- 512 下，把訓練 context 窗由 ROI 滑窗改成 GT 置中清單，GoM VAL 沒有決定性差異：macro-3 +.010，大 bin 排除 15RVM −.000；三 seed 中只有 S43 超過 +.03。這是整包比較（清單約 38%、LR 窗多樣性下降、中央集中、背景為 P72 零油窗的 38% 子集），不能歸因於置中本身。
- **2×2 觀察**：
  - 排除 15RVM，四格在 GoM VAL 上無法區分（大 bin 排除 15RVM .473–.500；小、中 bin 差距 ≤ .023，且 seed sd 與之同級）。
  - 唯一一致的差異是 P70 在 15RVM（.646，其他三格 .442–.505）。但 15RVM 的姊妹景 20210607 15RVM 在 TRAIN，故這不能外推為「1024 對未見大油團較好」，也不能反推 512 較差。
  - GT 置中 vs 滑窗沒有一致主效應：1024 下 macro-3 −.025，512 下 +.010，符號相反。
  - 臺灣（僅描述，不用於設計）：兩個 context 尺度下，GT 置中的其他 22 張都略高（1024：.337 vs .282；512：.314 vs .296），主要來自 recall 較高並伴隨過度預測（pred/gt 1.52、1.40 vs 1.07、1.60 不成單調關係）；1024 在大林較高，但大林 seed sd 大（.061–.135），不可判讀。
- **未解**：目前沒有不洩漏的大油團驗證（GoM v6 VAL 大 bin 只由單一景主導，其姊妹景在 TRAIN），故 1024 vs 512 無法由現有 GoM VAL 判斷。要回答需另建能檢驗未見大油團的 held-out，屬待使用者決定事項。
- 本卡只寫結果，後續交使用者；不補 seed、不重跑。

## 9. 知識頁影響

- `wiki/concepts/尺度自適應_Global-Local分割.md`：追加 P75 證據行與 2×2 總覽，並更正 P72 行的 Δsmall（+.005→+.004）。
- `wiki/concepts/研究問題與未解事項.md`：context 問題列追加 P75 與 2×2 結論，並記錄「無不洩漏大油團驗證、1024 vs 512 無法解決」的未解事項。
- 被推翻的舊說法：無；P72 Δsmall 數字更正已登錄 `wiki/corrections.md`。
- 其他主題頁（評估口徑、pipeline、datasets、environment、models）：無新證據；15RVM 限制的既有描述不變。

## 檔案位置與限制

- W `/home/alanyh/oil_dataset/new/_p75_gtcentric_ha512_20261128/`：`decision.json`、`eval/{taiwan_eval.json,taiwan_per_scene.csv,report_S4x.json}`、`P75_S4x_restructured.xlsx`、`launch.log`。
- 限制：整包比較；P72／P71／P70 結果在凍結前已讀過（非盲）；臺灣為重用基準；2×2 交互作用只描述。
- P72、P71 的 best.pt／predictions 不再受「P75 結案前勿搬」限制，搬移仍需使用者授權。

## 相關頁面

- 事前設計 [[20261128_P75_HRDA_HA512_GT置中_三seed_事前設計]]；主對照 [[20261128_P72_HRDA_HA512滑窗三seed_no_decisive_difference_結果]]
- [[20261126_P71_GTcentric_LR窗置中_pilot負向_結果]]、[[20261127_P71補seed_S43_S44_inconclusive_結果]]、[[20261124_P70_HRDA式滑窗取樣_事前設計]]
- [[尺度自適應_Global-Local分割]]、[[研究問題與未解事項]]
