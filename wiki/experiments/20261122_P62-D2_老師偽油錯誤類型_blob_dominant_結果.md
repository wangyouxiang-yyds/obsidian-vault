---
date: 2026-11-22
type: experiment
stage: unsupervised
status: completed
tags: [p62-d2, audit, teacher-pseudo-label, error-type, hrda, uda, no-training, gom-val]
validity: current
---

# P62-D2 老師偽油錯誤類型分析：結果（blob_dominant；僅描述 GoM VAL 上此模型的錯誤型態）

> 結果卡（7–9）。稽核，不訓練、不用臺灣資料。程式 commit 45a8bdd（`analysis/p62d2_error_type_20261122/{CARD.md,error_type.py}`，GT_expand repo）；輸出 `/home/alanyh/oil_dataset/new/_p62d2_error_type_20261122/error_type_result.json`。**未經 Codex 審查**（沿用 D1 已審的模型、算子與計數；總計數與 P59 VAL、D1 相符）。使用者授權（2026-11-22）：「跑吧， 這不確定了 這個不是問題的話 就接下來繼續」；操作定義寫在凍結卡：整塊誤判為主 → 停下回報，其餘 → 繼續準備 GoM→GoM UDA。
> 背景：[[20261122_P62-D1_BN與教師偽標籤稽核_結果]]、[[20261122_P62-D0_CE_source-only診斷_不可判定_結果]]、[[20261122_HRDA_UDA失敗診斷與P63候選設計_Claude×Codex協商_未收斂]]。

## 7. Evidence / Result
**設定**：P59 best、eval BN、GoM VAL、τ .968（單窗老師算子，同 D1）。接受偽油 1,340,449 px，FP 627,283 px，precision .532。

**FP 距 GT 的距離**：距 GT ≤ 4／8／16／32 px 的 FP 比例 .1358／.2008／.2479／.2690。事前指標 B = 16 px 內 FP 比例 = .2479；容差 16 px 下 precision .648。

**各 bin**：
| bin | B（16 px 內 FP 比例） | 容差 16 px precision |
|---|---|---|
| small | .2262 | .4471 |
| medium | .6240 | .8290 |
| large | .2234 | .6389 |
large 占接受偽油約 92%，整體判讀主要反映 large。

**元件（8 連通、容差 16 px）**：偽油塊 70，完全不靠近 GT 的 16 塊（22.9%），占接受偽油像素 25.15%；GT 油塊 92，沒有偽油靠近的 36 塊（39.1%），占 GT 油像素 15.8%；small 14／18、medium 16／33、large 6／41 沒被碰到。

## 8. Answer / Finding
- 事前判讀：B ≤ .40 → **blob_dominant（整塊誤判為主）**；實際 .2479，落在該側。
- 描述：GoM VAL 上這個模型被 τ .968 接受的偽油，FP 多數離 GT 超過 16 px，不是邊界貼近 GT 的誤差。
- **邊界／未知**：假油塊是真正誤判（look-alike 等）或 GT 漏標的油，未查；未做每景集中度；單 checkpoint、GoM VAL，不代表臺灣或冷啟動老師；**不是 UDA 失敗的已證實原因**；未經 Codex 審查。

## 9. Decision / Next
- 依使用者條件，GoM→GoM UDA **未啟動**，停下待使用者決定；P63 未授權。
- 未排除的替代解釋：假油塊為 GT 漏標；冷啟動老師與臺灣的錯誤型態可能不同；每景集中度。
- 下一張卡：無。

**知識頁影響**
- 要改寫：[[研究問題與未解事項]]（HRDA UDA 列追加 D2：GoM VAL 上 P59 老師的 τ 偽油 FP 以整塊誤判為主，僅描述）。
- 其他知識頁：無影響。

## 後續：P62-D3 圖庫（2026-11-22，不訓練）
使用者要求：「把圖做出來，順便告訴我位置在哪 我去看」。程式 commit 9549b98（`analysis/p62d3_false_blob_gallery_20261122/render_false_blobs.py`，GT_expand repo）；輸出 `/home/alanyh/oil_dataset/new/_p62d3_false_blob_gallery_20261122/`：`overview.png`、`blob_01.png`…`blob_16.png`、`false_blobs_index.csv`。
- 內容：D2 定義的 16 個完全不靠近 GT 的偽油塊，數量與像素 337,179 和 D2 相符。
- 集中度：20210609 15RVM 的 #01（194,050 px）與 #02（109,896 px）合占 90.1%。
- **使用者裁決（2026-11-22）**：「我只能說 那些可能就算是誤報了，根據GT的話」。處置：**依 GT 算誤報**，不改 GT、不改評估口徑；D2 的 blob_dominant 判讀維持。使用者沒有逐塊確認那些位置真的沒有油，**不寫成「已確認不是油」**；Claude 的目視印象不是標註結果，D2 的「假油塊是真誤判或 GT 漏標未查」仍未查。依先前條件 GoM→GoM UDA 未啟動；P63 未授權。
