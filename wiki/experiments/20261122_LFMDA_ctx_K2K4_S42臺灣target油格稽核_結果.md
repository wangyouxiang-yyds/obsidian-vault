---
date: 2026-11-22
type: experiment
stage: evaluation
status: completed
tags: [lfmda, pcd, local-context, teacher-audit, no-training, taiwan]
validity: current
---

# LFMDA × ctx K2／K4 S42 臺灣 target 油格稽核

結果卡 7–9，執行識別 `LFMDA-CTX-TARGET-S42`。取樣、checkpoint SHA-256 與判讀門檻見 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_事前設計]]。

## 7. Evidence / Result

從 P49 歷史臺灣 target 母池的 21,039 個合格 ROI 視窗均勻不放回抽取 512 窗，涵蓋 24 景。兩組以固定 S42 checkpoint 對同一批視窗完成 512／512 次前向，使用 FP32、無翻轉及無 TTA。逐窗核對 VRT 的六波段 local 值與 P49 影像快取一致，兩組的 local 和有效遮罩一致。每組有 33,554,432 個有效像素及 32,768 個 PCD 標籤格。此處以視窗為單位（`_kind=patch`），沿用歷史 ROI 座標。

| τ＝.90 與 PCD 訊號 | K2 S42 | K4 S42 |
| --- | ---: | ---: |
| τ 接受率 | 99.9936% | 99.9956% |
| 低信心 ignore 像素 | 2,139 | 1,484 |
| 接受的偽油像素 | 72,413 | 44,999 |
| 有偽油像素窗 | 18／512 | 25／512 |
| PCD 油／背景／ignore 格 | 42／32,668／58 | 13／32,696／59 |
| 有 ≥1 偽油格窗 | 7／512 | 9／512 |
| 有 ≥1 偽油格窗比例（Wilson 95%） | 1.367%（0.664%–2.795%） | 1.758%（0.927%–3.307%） |
| 四窗 target 批次有 ≥1 偽油格的近似率 | 5.358% | 6.848% |

PCD 格計數使用 32×32 像素格及 75% 多數門檻。K4 相對 K2 新增 8 個偽油格、失去 37 個。K2 的 42 個偽油格有 34 個出自兩景，K4 的 13 個偽油格分布於六景。四窗機率以 `1−(1−p)^4` 估計，P49 實際訓練取樣還包含隨機增強。

| 模型／範圍 | Oil IoU | Oil Precision | Oil Recall | Oil F1-score | mIoU | TP | FP | FN | TN | W&B |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| K2 S42／臺灣 target 512 ROI 窗 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 未上傳 |
| K4 S42／臺灣 target 512 ROI 窗 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 不可計算 | 未上傳 |

本輪只讀臺灣影像與取樣名冊，九項 GT 指標缺少標註分母。來源為 `result.json` 和 `frozen_sample.json`，報告含逐景分布。Excel 已讀回確認三頁與兩組九項欄位。

- [報告](/home/alanyh/oil_dataset/new/_lfmda_ctx_taiwan_target_audit_20261122/REPORT.md)
- [Excel](/home/alanyh/oil_dataset/new/_lfmda_ctx_taiwan_target_audit_20261122/LFMDA_CTX_TAIWAN_TARGET_S42_restructured.xlsx)

## 8. Answer / Finding

**支持偽油格供應稀少的事前假說。** 兩組有油格窗比例的 Wilson 95% 上界均低於 15.9104%，即半數四窗 target 批次含油格所需的近似窗比例。適用範圍為這兩個固定 checkpoint、P49 歷史臺灣 ROI 母池及本輪固定前向設定。教師準確度、跨 seed 穩定性與學生訓練效益仍待驗證。

## 9. Decision / Next

- **改設計。** Stage 1 候選方案需同時處理稀少的 target 偽油格，以及 ctx 融合特徵 256 通道與 P49 原型介面 1024 通道的落差。若評估學生效益，須設定可區分 source PCD 與 target 訊號貢獻的對照。
- 本輪以既有 checkpoint 和固定無翻轉樣本測得供應頻率。模型權重、原始偽油區形狀、PCD 多數規則及取窗方式各自的影響仍待拆解。下一張卡未定。

**知識頁影響**

- [[LFMDA]] 更新 P49 實際 target 池上的油格供應及判讀範圍。
- [[尺度自適應_Global-Local分割]] 補上固定倍率教師在臺灣 ROI 取樣中的油格分布。
- [[研究問題與未解事項]] 將 target 偽油格供應列為已測得的 Stage 1 設計限制。
- 無作廢項目。
