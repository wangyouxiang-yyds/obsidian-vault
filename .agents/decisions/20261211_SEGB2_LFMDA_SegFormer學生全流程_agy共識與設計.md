---
date: 2026-12-11
type: decision
tags: [lfmda, segformer, mit-b2, student-swap, fullflow, agy, unfrozen, segb2]
---

# SEGB2（暫稱 P88）：LFMDA 全流程只換學生為 SegFormer-B2——設計共識（未編號、未凍結）

本頁是**設計共識＋程式完成的里程碑紀錄，不是實驗結案**：沒有訓練、沒有可判讀的數字。

> **後續（12-11）**：GPU smoke 全過後已凍結並正式給號 **P88**，19:08 launch S42；見凍結卡 [[20261211_P88_LFMDA_SegFormer學生全流程_S42_凍結卡]]。本頁維持當時（未凍結、暫稱）的紀錄不改。

## 1. 來源檔
- GT_expand = `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand`；資料夾 `analysis/lfmda_segformer_fullflow_20261211/`：`DESIGN.md`、`PLAN.md`、`REVISIONS_20261211.md`、`consensus/agy_R1-3.md`、`segb2_student.py`、`stage1_segb2.py`、`stage2_segb2.py`、`seed_regions.py`、`eval_segb2.py`、`run_segb2.sh`、`smoke.sh`、`test_segb2_cpu.py`。
- GT_expand commits：2576419（設計）、88d9b10…5ead3d9（程式）、f87f311／fcf6d9c（agy 修正）、ed5c506／e0b38ae（ACCEPT）；CPU 測試 29/29。
- 輸出 W_new：`/home/alanyh/oil_dataset/new/_lfmda_segformer_fullflow_20261211/`（尚未建立）。

## 2. 動機與使用者裁決（2026-12-11）
- 使用者要求一個更接近 LFMDA 作者原架構的實驗：老師不用 DINOv2，改用我們的 Prithvi＋DeepLabV3+（P76 S43 V3+），學生用作者的 SegFormer（MiT-B2），SAM 照原方法。使用者說此實驗可當作「把學生換成與老師一樣的架構」（P87）的前身。
- 使用者選方案 A：沿用 P87 S42 流程、只換學生；核可設計 8 點，原話「同樣的一個流程，學生使用segformer然後去跑」。
- 使用者裁決：不加 SegFormer source-only 對照；只與 agy 討論（非三方、未經 Codex）；只跑 S42。

## 3. 設計要點（核可的 8 點與細節）
- 同 seed 42、三條資料流；老師 P76 S43 重新取一份；P86 DualPCD；Stage 2 作者路徑（6000 步）；SAM1 ViT-H（DN−1000）；評估算子 `eval_p77`。
- 學生 SegFormer-B2 HRDA 包裝；輸入同老師的正規化張量，取 B04／B03／B02／B8A／B11／B12。
- PCD 接 mapper 8×8 雙線性上採樣到 16×16（偏離作者 32 px 格）。
- 學習率：MiT＋mapper 6e−5、頭 6e−4、1500 步暖身＋P86 cosine；PCD 投影 5e−5；WD .001；Stage 2 學生 LR 沿用 Stage 1 峰值。
- SAM 快取從 P87 S42（及完成後的 S44）唯讀複製，只補算新窗。

## 4. 判準（預先登記，描述性）
- **J1**＝P87 §6 原文（Stage 2 step 6000 − Stage 1 交接）。
- **J2**＝本案 − P87 S42，在交接與 step 6000 兩端點，其他 22 δ ≥ +.03「較高」、≤ −.03「較低」、其餘「相當」；另列描述性差中差。
- **早停**：Stage 1 連續 2 次 VE 的 GoM VAL pred/gt < .05 判執行無效。
- **判讀補充**：一律並列其他 22 recall 與 pred/gt（大林占臺灣 GT 像素 58.2%；P87 S42 其他 22 recall .617→.180、pred/gt .32 時，全 24 塌縮旗標未觸發，故不能只看全 24）。
- 單 seed pilot，臺灣為重複使用的非盲測試，不參與選模。

## 5. 共識形式與過程
- agy `gemini-4-neon-xhigh`，conversation `1917923a-3f77-44ad-8602-30a20cd53fe0`，只與 agy 討論。
- R1 REVISE：att_head 初始化與冗餘層、`seed_regions` 可能寫回 P87 manifest、SAM 表頭驗證、文件不一致等；主持方核對後採用 10 項。
- R2 REVISE：att_head 最後 1×1 conv 用作者 fan_out 規則（std 1.0）造成初始注意力飽和（實測 logit std 2.73，僅 49% 格點在 (0.1, 0.9)；修正後 .181、100%）；DESIGN §10 trace 句主持方 R1 誤判為不屬實，已更正。
- R3 **ACCEPT**。
- 未採納的 agy 提議：早停區分「開局塌縮／中途崩壞」並加上界。會動到使用者核可的第 6 點（早停規則），主持方未採用，**交使用者決定**（agy 表示不阻擋 ACCEPT）。

## 6. 留待 GPU smoke 驗證
- MiT 自寫 attention 在 FP16 AMP 下的數值穩定性。
- head 6e−4 搭配 Tversky 在暖身期的 pred/gt。

## 7. 下一步
- 等 P87 S44 鏈（約 16:30）與其臺灣評估結束 → GPU smoke（含 2,000 步塌縮探測）→ 凍結九步驟卡並給號 → smoke 全過且 8 點未改，依使用者授權 launch，否則先問。**未授權任何 GPU 訓練。**

## 8. 同日附記
- P87 S44 評估入口 `eval_p87.py` 加 `--seed`（GT_expand commit 929cf0e，S42 行為不變）。S44 現況 12-11 11:56：Stage 1 VE12 早停（最佳 VE4 macro-3 .3856），SAM 1,480／3,778 窗。

## 相關頁面
- P88 凍結卡 [[20261211_P88_LFMDA_SegFormer學生全流程_S42_凍結卡]]（已給號、已 launch）。
- P87 結果卡 [[20261210_P87_LFMDA_Prithvi全流程_S42_否定_結果]]；P87 凍結卡 [[20261209_P87_LFMDA_Prithvi全流程_S42_凍結卡]]；先前同型共識 [[20261209_LFMDA_Prithvi全流程_agy共識與smoke]]；知識頁 [[LFMDA]]。
