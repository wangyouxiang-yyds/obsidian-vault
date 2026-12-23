---
date: 2026-11-11
type: model
tags: [prithvi, deeplabv3, roi, baseline]
validity: current
---

# Prithvi＋DeepLabV3

## 現行定位

Prithvi-EO-2.0-300M 第 23 層特徵接 DeepLabV3 ASPP(6,12,18) 二類分割頭，是 P44 **自然比例 ROI 滑窗**基線的模型。基線是模型、資料清單、取樣與評估算子的組合，不能把早期同架構的 GT-centric 成績視為同一基線。依據：[P44 結果](../experiments/20261106_P44_ROI自然比例基線_結果.md)、[P48 補 seed](../experiments/20261109_P48_H1prime與P44補seed_結果.md)、[P44 凍結設計](../../.agents/decisions/20261106_P44_ROI重疊滑窗全球排除臺灣設計.md)。

## 輸入與訓練

- VRT 保留八槽 B01/B02/B03/B04/B08/B8A/B11/B12；模型取 B02/B03/B04/B8A/B11/B12 六波段，除以 10000 後以 Prithvi 官方 mean/std 標準化。原始 DN 有 +1000 offset，計算光譜指數前須處理。來源：主線 repo `analysis/p44_roi_sliding_global_20261106/P44_CARD_DRAFT.md`、vault [資料頁](../datasets/資料集與物理標記.md)。
- P44 以每景 3840×3840 GT 衍生 ROI、256 窗、步距 128 訓練，背景不篩選；Tversky α=0.3、β=0.7。臺灣測試在 ROI 內步距 128，加翻轉 TTA。此為已知位置輔助測試，並非全景盲掃。來源：[P44 凍結設計](../../.agents/decisions/20261106_P44_ROI重疊滑窗全球排除臺灣設計.md)。

## 結果與限制

P44 S42 與 P48 補的 S43/S44 在臺灣 24 張 ROI 測試的 run 內像素加總 OilIoU 分別為 0.300／0.351／0.045，三 seed 平均 0.232±0.164；S44 塌縮，不能在比較時省略。這是 P44/P48 封存版本、臺灣 GT 衍生 ROI、24 張同一測試名冊的結果；跨 seed 先各自算 pooled OilIoU 再平均。依 2026-11-11 呈現規則，同一批測試後續分報大林 2 張及其他 22 張；舊卡的原判定不追改。來源：[P44 結果](../experiments/20261106_P44_ROI自然比例基線_結果.md)、[P48 補 seed](../experiments/20261109_P48_H1prime與P44補seed_結果.md)、institution `research/oil_spill_project_status.md`「臺灣結果呈現改為大林 vs 其他 22 張」。

GT-centric P12/P14/P15 屬同一模型家族、不同取窗及測試口徑；歷史結果見 [GT_expand 管線](../pipeline/GT_expand_pipeline.md)。P44 的單 seed best 與 last 差距大，且臺灣資料曾重複用於研究判讀；泛化到未見地點的程度未核實。

同流程換 encoder 的對照：P54 以 CROMA optical-large＋DLV3 接 P53 全球流程（單 seed），訓練 VE1 後塌縮；臺灣大林 .5975、其他 22 張 .094（P53 S42 .297／.199）。僅單 seed 探索，Prithvi 基線定位不變。來源：[[20261115_P54_CROMA_global_結果]]。

GoM v1 大小平衡三折普通 CV（P55，Prithvi＋DLV3、P52 流程，每折 1 run）：三折 GoM VAL macro-3 .2137／.2149／.2700（單 seed S42 折間差 .056；補 S43／S44 後三折各 3 seed macro-3 .206／.231／.247，seed 平均後折間差 .041，F3 跑滿 40 VE 是 seed 造成、非 F3 固有）；macro-3 最高的 F3 S42 為最終模型，臺灣大林 .0416、其他 22 張 .2506、24 張 .1523；F1 24 張 .2154、F2 .0764（collapse 旗標，屬少報）。GoM VAL 最高者在臺灣大林最低，補 seed 後 9 run 臺灣大林 .176±.156、其他 22 張 .175±.057、24 張 .181±.079（F3 三 seed 大林皆 ≤ .053、其他 22 張最高；F1／F2 大林 seed 間 .07–.45）。描述性、不判輸贏、不改基線定位。見 [[20261116_P55_GoM_v1三折CV_描述性_結果]]、[[20261117_P55_seed擴充_三折各3seed_描述性_結果]]。

分割頭換成 V3+（HRDA H-B 1024 GT 置中底模 P71，三 seed，GoM 八細景 thin8 pooled Oil IoU，整包比較）：low-level 來源兩種都試過，皆與 V3（P71）無決定性差異。(a) 共享像素 stem＋stride-4 融合網格（P76）：Δ −.003，inconclusive，small 安全線未過；(b) 低層改由 Prithvi 本身 tap 5→LN→兩層反卷積（1024→256→64）提供（P79，即原版 V3+ 同骨幹 low-level 的對應做法）：vs P71 Δ −.011（se .022）、vs P76 Δ −.008（se .004），兩者皆 inconclusive、無新增塌縮，不得寫成等效、不得寫成 stem 較好或 tap 5 無用（四項綁定、n=3、僅限 GoM 八景）。P79 臺灣（非盲、描述）大林 2 張 .536±.116，低於 P71 .634／P76 .619，主因漏判（recall .649 vs .794）；其他 22 張 .327±.070（P71 .337／P76 .364）。Prithvi 時期的 V3+ 已試過，不再是「從未試過」；依卡不補 seed。**V3+ 說明以 stem 版（P76）為準，並由使用者 12-02 定為後續底座（DeepLabV3+ stem 版）**，這是使用者決策，不表示 stem 已證明較好（P76 vs P71、P79 vs P76 皆 inconclusive）。來源：[[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]、[[20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果]]。

## 變更紀錄

- 2026-11-11｜由日期快照整理現行模型、基線與三 seed 限制｜依據 [[20261106_P44_ROI自然比例基線_結果]]、[[20261109_P48_H1prime與P44補seed_結果]]
- 2026-11-11｜導覽句由已作廢快照改指現行知識頁｜依據 log.md 2026-11-11 harness WP3 收尾
- 2026-11-15｜補同流程換 CROMA encoder 的 P54 單 seed 對照，基線定位不變｜依據 [[20261115_P54_CROMA_global_結果]]
- 2026-11-16｜補 GoM v1 三折 P55 描述（三折 VAL macro-3 .214／.215／.270；最終模型 F3 臺灣 24 張 .152、大林最低），基線定位不變｜依據 [[20261116_P55_GoM_v1三折CV_描述性_結果]]
- 2026-11-17｜P55 段補三折各 3 seed（折間差 .056→seed 平均 .041；訓練長度差屬 seed；臺灣 9 run 描述）｜依據 [[20261117_P55_seed擴充_三折各3seed_描述性_結果]]
- 2026-11-30｜補 P76：Prithvi＋V3+ 像素 stem 頭的對照結果（inconclusive）｜依據 [[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]
- 2026-12-02｜V3+ 段補 P79（low-level 由 tap 5＋反卷積）：與 P71、P76 皆 inconclusive，兩種 low-level 來源都試過｜依據 [[20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果]]
- 2026-12-02｜V3+ 段補「說明以 stem 版為準」（使用者裁決，非證據結論）｜依據 [[20261201_P79_V3plus_tap5反卷積_設計草稿討論_使用者裁決與agy審查]] §11
- 2026-12-02｜V3+ 句改為使用者定 stem 版為後續底座（非證據結論）｜依據 [[20261201_P79_V3plus_tap5反卷積_設計草稿討論_使用者裁決與agy審查]] §11
- 2026-12-23｜刪「V3+ 作為後續底座與否由使用者決定」一句（與使用者 12-02 已定底座矛盾）｜依據 [[lint_20261223]]
