---
date: 2026-11-22
type: summary
tags: [oil-spill, lfmda, pcd, context, teacher-audit, preregistration]
---

# LFMDA × ctx K2／K4 S42 臺灣 target 油格稽核

**2026-11-22 事前凍結。** 執行識別 `LFMDA-CTX-TARGET-S42`。依使用者授權接續 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]，為獨立的無標註前向稽核。

## 1. Objective

量測固定 ctx 教師在 P49 實際使用的臺灣 target 池供應偽油格的頻率，供評估下一步 Stage 1 設計。

## 2. Problem

上次每景只取一個非 GoM P53 ROI 視窗。該組油格計數無法估計 P49 從臺灣 target 池抽樣時的油格供應。即使每窗接受覆蓋高，PCD 的 32×32 格仍須有足量像素同屬一類才能保留。

## 3. Research Question

固定 K2、K4 S42，各自在 512 個相同的 P49 臺灣 target 視窗上，經 τ＝0.90 與原 PCD 75% 多數降格後，含至少一個偽油格的窗占多少？在四窗 target 批次中，至少半數批次有偽油格的頻率基準能否成立？

**已否定路線檢查（R6-1）**。現況檔③第 15–17、21 項記錄 P38–43、P49 的訓練限制與結果。本次新增的是原 P49 臺灣 target 池的無標註訊號計數。訓練效果仍需另驗。

## 4. Hypothesis

預期兩組都可產生通過 τ 的偽油像素。參照前次降格後的稀少油格，預期兩組的含油格窗比例均低於 15.91%。K4−K2 配對差描述其方向與幅度。

## 5. Method

- **資料與配對。** P49 歷史 target 母池含臺灣 24 景、21,039 個符合 `invalid_frac <= 0.10` 的 256×256 ROI 視窗。用 `torch.randperm(21039, generator=Generator().manual_seed(2335))[:512]` 均勻不放回抽取 512 窗，涵蓋 24 景。凍結座標、來源與權重雜湊見 `/home/alanyh/oil_dataset/new/_lfmda_ctx_taiwan_target_audit_20261122/frozen_sample.json`，SHA-256 `759d12715efe927167b49494d79c4f2cd298c54ee10c6a0cca50bb117eb6fd27`。臺灣 roster SHA-256 `302ef181395fd2cd3215cf7540fd48048d5589c8a20bcca037fce04136501ab2`。本輪沿用 P49 歷史 ROI 座標，僅讀影像與取樣名冊，臺灣 GT 封存。ROI 母池範圍限於歷史 ROI。
- **固定教師與前向。** 使用 K2 S42 `best.pt` SHA-256 `1f823212ca28d90f88cd37f988a887b3b328f06755919c1dbbdec4b8c69bc629` 與 K4 S42 `best.pt` SHA-256 `7f0e9af3f44be15b0b52787b348fd3c4eaa3c3046792712e3c9f17ae73aa4716`。共同 256×256 local、座標、六模型波段、有效遮罩與正規化。以各自的中心 512 或 1024 範圍縮至 256 作 context。固定權重、eval、FP32 單次前向，無翻轉、TTA 或訓練。配對差為 K4−K2，對應兩個既有權重及各自尺度下的訊號。原 P49 target loader 的隨機翻轉和跨 epoch 重抽留在適用範圍之外。
- **標籤與聚合（`_kind=patch`）。** 融合 softmax 最大值達 0.90 才接受 argmax，有效像素分母排除任何模型波段無效者。以 P49 `DownscaleLabel` 32×32 不重疊格與 ≥75% 多數規則轉成每窗 8×8 格，類別為油、背景或 ignore。主指標 `p` 為 512 窗中至少一偽油格的窗比例。輔報 τ 接受覆蓋、偽油像素、低信心 ignore、零偽油窗、格計數、逐景分布與配對增減。四窗批次以 `1−(1−p)^4` 近似該歷史母池內均勻抽窗的油格出現率。
- **交付。** 保存雙組逐窗計數、凍結清單與 JSON，整理本機報告和三頁 Excel。臺灣 GT 封存，Oil IoU、Oil Precision、Oil Recall、Oil F1、mIoU、TP、FP、FN、TN 均標不可計算。Excel 路徑與開啟驗證由結案記錄。W&B 本輪未安排上傳。

## 6. Expected Evidence

- **技術檢查。** 兩組各有 512 窗、共 24 景。每個視窗的六波段 local 原值須與 P49 快取一致，配對 local 與有效遮罩須完全一致。logits 非有限值數為 0，每窗 `接受＋低信心 ignore＝有效像素`，油／背景／ignore 合計 64 格。任一核心檢查失敗即記錄原因，且不判定該組達標。
- **油格供應門檻。** 在四窗近似下，半數批次至少有一油格對應 `p*=1−0.5^(1/4)=0.1591036`。對每組窗比例計算雙側 Wilson 95% 區間。區間上界嚴格低於 `p*` 支持稀少假說，區間下界達 `p*` 則否定稀少假說，其餘為不可判定。此門檻是事前設定的診斷基準，區間是對既有有限 target 池窗比例的近似，不代表跨場景、跨 seed 或真實訓練的不確定性。
- **解讀範圍。** 油格屬教師偽標籤，表明加入 PCD 前的標籤供應。教師準確度、原型特徵是否相容、學生訓練效益各需其他證據。
