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

GT-aware 與 ROI 的區域、重建與取樣算子不同，分數不能互排；單 seed 差異不能歸因於架構。已測設定下的 SAM/LRH 多有擦除油預測的風險，並不證明其他 SAM 或域適應方法無效。P49 沒有改變 [P44 自然比例基線](Prithvi_DeepLabV3.md) 的地位。

## Stage 1 訊號與教師診斷

P49 的 Stage 1 以 source GT 和 target 教師訊號一起做 PCD。固定 H1′ S43 教師提供無 TTA 的硬類別、τ=.9 信心篩選與 ignore，以及第 23 層原型特徵。Stage 2 才使用另外生成的 TTA 軟標籤快取。P49 把臺灣測試影像納入適配，解讀範圍為 transductive。CPU 譜系查核確認 GoM v6 VAL30 同時有 P15 S42 與 H1′ S43 的訓練／選模曝光，且供 ctx 選模。此集合僅供描述性診斷。依據 [[20261119_LFMDA_ctx_研究方向與教師稽核_共識]]。

2026-11-22 固定 K2、K4 S42 權重在 P53 非 GoM VAL 24 景各一個中位 ROI patch 做配對前向。兩組都能從融合 logits 產生 τ=.9 偽標籤。有效像素接受率為 99.9893%／99.9705%，以 P49 的 32×32 像素格及 75% 多數門檻降格後，各僅 2／1,536 個油格。融合路徑的 256 通道特徵無法直接餵入預期 1024 通道的 P49 PCD 原型介面。現有 1024 通道 layer-23 tap 位於融合前。這批單 seed ROI 資料只支持訊號診斷，教師優劣仍不可判定。依據 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]。

在 P49 歷史臺灣 24 景 target ROI 母池均勻抽 512 窗，固定 K2／K4 S42 以 τ=.90 前向後，含至少一個 32×32、75% 多數偽油格的窗為 7／512（1.367%）和 9／512（1.758%）。兩組 Wilson 95% 上界均低於事前 15.9104% 基準，支持現有取窗方式下 target 偽油格供應稀少。兩組接受率仍超過 99.99%。本輪臺灣 GT 封存，教師準確度與學生效益仍待驗證。依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]。

2026-11-23 P64 Stage 1（ctx K2／K4 學生＋固定 H1′ S43 老師，PCD 包 vs CTRL，單 seed S42，各 40,000 步，transductive）：臺灣 pooled OilIoU（大林／其他22／All24）K2 CTRL .386/.239/.296、PCD .634/.167/.395；K4 CTRL .763/.218/.530、PCD .598/.183/.383。凍結判定 K2 不可判定、K4 pilot 負向，PCD 未顯示改善；估計量為 PCD 包整體。GoM VAL 老師看過，不作正向證據。見 [[wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]。Stage 2 未 launch。

## 變更紀錄

- 2026-11-11｜把 P37–P49 的不同資料制度收回同一模型主題｜依據 [[20261101_P37_LFMDA_SegFormerB2_sourceonly_結果]]、[[20261110_P49_LFMDA搬到ROI_三seed_執行紀錄]]
- 2026-11-19｜釐清 P49 Stage 1 target 路徑、Stage 2 快取與歷史教師的資料曝光｜依據 [[20261119_LFMDA_ctx_研究方向與教師稽核_共識]]
- 2026-11-22｜更新 K2／K4 固定教師的偽標籤診斷與 PCD 特徵介面限制｜依據 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]
- 2026-11-22｜補足 P49 實際臺灣 target 池的偽油格供應判定｜依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]
- 2026-11-23｜追加 P64 Stage 1（ctx 學生 PCD）臺灣結果：PCD 未顯示改善｜依據 [[wiki/experiments/20261122_P64_LFMDA_ctx學生_Stage1_事前設計]]
