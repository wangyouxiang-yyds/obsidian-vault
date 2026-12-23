---
date: 2026-12-11
type: decision
tags: [p88, segb2, lfmda, segformer, mit-b2, fullflow, frozen, stage1, stage2, s42, agy]
---

# P88 LFMDA SegFormer-B2 學生全流程 S42：凍結卡（步驟 1–6）

> 本頁照錄 repo 正本 CARD.md 的凍結段（開頭說明與第 1–6 節，不改動）；第 7–9 步結案時寫入結果卡，不回頭改本卡。
> - 正本：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/lfmda_segformer_fullflow_20261211/CARD.md`；FROZEN v1 commit `3678fc3`，同資料夾 `FROZEN.sha256`（收 CARD、DESIGN、REVISIONS_20261211、segb2_student.py、stage1_segb2.py、stage2_segb2.py、seed_regions.py、run_segb2.sh）；GT_expand 本機未 push。
> - 編號：2026-12-11 正式給號 P88（先前稱「SEGB2（暫稱 P88）」）。
> - launch：2026-12-11 19:08，`run_segb2.sh 42`（commit `3678fc3`），只跑 S42。
> - 前置里程碑：[[20261211_SEGB2_LFMDA_SegFormer學生全流程_agy共識與設計]]；GPU smoke 證據在 repo `smoke_evidence/SUMMARY.md`（commit `4b83844`）。
> - 討論只經 agy（非三方、未經 Codex）。

**FROZEN v1（2026-12-11）**。第 1–6 步凍結，第 7–9 步結案時填寫。
- 正本由三份檔案組成，衝突時依此順序優先：本卡、`REVISIONS_20261211.md`（agy R1–R3 後的修訂）、`DESIGN.md`（12-11 設計稿，已同步修訂）。
- 程式行為以 `FROZEN.sha256` 所列檔案為準。
- 授權：
  - 使用者 12-11 要求「老師模型我們不使用DINOv2，而是使用我們的prithvi + deeplabv3+，學生模型就是對齊坐著使用的Segformer……這個實驗就是可以當作我們把學生換成與老師一樣的架構的前身」。
  - 使用者選方案 A（沿用 P87 流程，只換學生），看過設計稿後核可：「同樣的一個流程，學生使用segformer然後去跑」，不加 source-only 對照。
  - 之後又說「先做吧，我覺得樣讓他可以馬上接著繼續跑實驗」。
  - 依 PLAN Task 9 Step 4：smoke 全部通過，且使用者核可的 8 點沒有被改動時，直接 launch。
- 討論：只與 agy 討論（gemini-4-neon-xhigh，conversation `1917923a-3f77-44ad-8602-30a20cd53fe0`），R1 REVISE、R2 REVISE、R3 ACCEPT（`consensus/agy_R{1,2,3}.md`）。這不是三方正式共識，沒有經過 Codex。
- agy 提議修改早停規則（中途崩壞時改用最佳模型交接，並加上界）。這會改到使用者核可的第 6 點，所以未採用，本卡照核可原文。

## 1. Objective

老師固定為 P87 用的 Prithvi＋V3+，流程固定為 P87 S42，只把學生換成作者 LFMDA 的 SegFormer-B2（與老師異構），觀察兩件事：
- Stage 2 是否改變學生的臺灣油汙分割；
- 與同構學生（P87）相比，結果有何不同。

本案定位為 P87（學生與老師同構）的前身。本卡只跑 **S42**。

## 2. Problem

- P87 的兩個 seed 都是 §6 否定：Stage 2 使其他 22 下降（S42 −.208、S44 −.142），大林上升（+.040、+.156）。Stage 2 結束時老師與學生的分數幾乎相同。數字見 `../lfmda_prithvi_fullflow_20261209/{RESULT,RESULT_S44}.md`。
- 作者原版是異構師生（DINOv2 老師、SegFormer 學生）。我們沒有在 P87 的流程與算子下試過異構學生。
- 以往的 SegFormer 學生試驗口徑都和本案不同：
  - P41–P43：舊 306 窗口徑；
  - P49：ROI 1:1，有一個 seed 塌縮；
  - P67：GoM 自然比例，兩組都塌縮成全判背景。

## 3. Research Question

1. **J1**：同一條 P87 流程下，SegFormer-B2 學生的 Stage 2 step 6000 相對它自己的 Stage 1 交接點，臺灣 pooled Oil IoU 改變多少？
2. **J2**：同一個老師、同一條流程下，SegFormer-B2 學生與 P87 S42 的 Prithvi 學生在交接點與 step 6000 各差多少？

**已否定路線檢查**：
- 已查現況檔③與 P41–P43、P49、P64、P67、P87 的卡。
- 這次的結構性改變只有一項：學生的表徵，即架構與 ImageNet 起點。沒有新資料，也沒有新的監督訊號。
- 本案不主張修好 P87 的 Stage 2，只比較學生架構（DESIGN §8）。

## 4. Hypothesis

- **正向預期**：異構學生與老師的偏誤較不相關，比較不會跟著老師偽標一起塌縮。若成立，J1 的 Δ 會比 P87 S42 的 −.208 高，差中差為正。
- **反向預期**：有三種可能。
  - MiT-B2 從 ImageNet 起點適應 6 波段，source 擬合較差，交接點本身就較低。
  - 重演 P67 的全判背景塌縮。
  - 預測偏多：smoke 的 2,000 步探針中，GoM VAL（3 景）pred/gt 約 2、precision 約 .4（`smoke_evidence/SUMMARY.md`）。

## 5. Method

細節見 DESIGN §5，以及 REVISIONS 的 R1、R2。

- **與 P87 S42 相同**：
  - seed 42；
  - source 主串流、PCD 串流（PCD_SEED 42）、target NaturalTargetStream；smoke 已核對 source 串流與 P87 S42 相同前綴；
  - 老師由 P76 S43 best（`9d02f562…`）重新取一份，只訓練 `head.{aspp,stem,low,fuse,classifier}`；
  - P86 DualPCD（16 px／64 px 格、門檻 .9、EMA .99、溫度 .3、λ=1）；
  - Stage 1 選模與長度（4000 步／VE、最多 40 VE、GoM VAL macro-3、patience 8）；
  - Stage 2 作者路徑（兩輪軟標、refine、pseudo .8/.6、SAM1 LRH .95〔DN−1000〕、師生作者 CE、6000 步）；
  - 評估算子。
- **唯一改動是學生**：作者 SegFormer-B2，用 HRDA 包裝（`segb2_student.py`）。
  - 輸入：同一份正規化張量取 B04/B03/B02/B8A/B11/B12；第一層卷積照 P40 規則擴張。
  - PCD 特徵：作者的 mapper 接 MiT 最後一層，8×8 雙線性上採樣到 16×16。
  - att_head：MLP（不含最後的 linear_pred）→ 4×4 平均池化 → 1×1 conv，最後一層用 fan-in 初始化。
  - 學習率：
    - MiT＋mapper 6e−5、頭 6e−4，1500 步暖身後接 P86 cosine；
    - PCD 投影 5e−5；WD .001；
    - Stage 2 學生 LR 沿用 Stage 1 的峰值。
- **SAM**：從 P87 S42 的 `regions/` 唯讀複製（S44 完成後也作為第二來源），只補算新窗。
- **早停**：Stage 1 連續 2 個 VE 的 GoM VAL pooled pred/gt < .05（非有限值也算）→ 判執行無效，停止，不進 Stage 2，不開臺灣 GT。

**對照與 estimand**：
- J1 主對照：同 run 的 Stage 1 交接學生（`stage1/best_student.pt`）。
- J2 對照：P87 S42 的交接學生與 step 6000 學生，由已存的預測重算，須重現原紀錄。
- 主指標：臺灣 pooled Oil IoU（`_kind=recon`，ROI 內 unique-pixel，先合併 CM 再算比率），大林 2、其他 22 分列。
- 次要：P76 S42、P86 S42 由已存預測重算；GoM VAL macro-3。
- **J2 與 P87 不只一項不同**：除學生架構外，還有它的學習率與暖身、PCD 特徵上採樣、att_head 設計。交接步也可能不同。所以 J2 比的是「SegFormer-B2 連同隨架構而定的設定」，不是單因子。

## 6. Expected Evidence（S42 單 seed，絕對 IoU 差，不作顯著性推論）

**J1（規則逐字沿用 P87 §6）**：Δ = 本案 Stage 2 step 6000 學生 − 本案 Stage 1 交接學生。
- **塌縮**：Stage 2 學生任一項成立即算塌縮：
  - GoM VAL pooled 或臺灣全 24 pooled 的 pred/gt ∉ [.5, 2]；
  - 或兩側任一 recall 低於交接學生同側 recall 的一半。
- **支持（pilot）**：其他 22 Δ ≥ +.03、大林 Δ ≥ −.05、GoM macro-3 Δ ≥ −.03，且無塌縮。
- **否定**：其他 22 Δ ≤ −.03，或塌縮。
- **不可判定**：其餘情形，逐項列出未達原因。

**J2（描述性，有門檻）**：δ = 本案 − P87 S42，在交接學生與 step 6000 學生兩個端點各算一次。
- 其他 22 δ ≥ +.03 記「SegFormer 較高」，≤ −.03 記「較低」，其餘記「相當」。
- 大林與 GoM macro-3 另列，不參與判定。

**判讀補充（不改規則與門檻）**：
- 交接學生的 pred/gt（GoM VAL 或臺灣全 24）若已在 [.5, 2] 之外，J1 的塌縮旗標要註明「含交接時已有的偏態」。
- J1 一律並列其他 22 的 recall 與 pred/gt。大林占臺灣 GT 像素 58.2%，全 24 的檢查會被它掩蓋。
- Stage 1 判執行無效時，J1、J2 都不計算，記「執行無效」。
- J2 與兩案各自的 J1 判定一起讀；另列描述性差中差 =（本案 step6000 − 本案交接）−（P87 step6000 − P87 交接），不設門檻。

**限制**：
- 單 seed，只能判為 pilot；P86 S42 重播時 GoM 有 .100 的波動，J2 不作因果結論。
- 沒有 SegFormer source-only 對照，回答不了「學生有沒有從老師的特徵學到東西」（使用者裁決，DESIGN §9）。
- 結果限於這個 transductive 樣本：ROI 位置本身帶有歷史標註資訊；臺灣是重複使用的非盲測試。

**次要描述（不參與判定）**：
- 老師軌跡與 P87 S42 的差：每 VE 老師 loss；Stage 2 結束時老師 VAL。
- 偽標轉移矩陣與每景偽油供應。
- 對 P76／P86 S42 的差。

## 執行紀錄（不改凍結內容）

- 2026-12-11 19:08：launch `run_segb2.sh 42`（commit `3678fc3`）。GPU smoke（12-11 18:05–19:05，commit `4b83844`）全部 EXIT=0：Stage 1 中斷恢復逐位元相同；2,000 步塌縮探針 GoM VAL（3 景）pred/gt 2.04／1.93、recall .77／.78、precision .38／.41、macro-3 .276／.269，FP16 VAL 無非有限值，1.31 it/s、10.6 GiB；source 串流＝P87 S42 串流前綴（SHA 核對），pairs／cache／初始原型／老師起點 hash 皆同 P87 S42；Stage 2 12 步中斷恢復逐位元相同、偽標一致；SAM 快取 48/48 窗從 P87 S42 複製。觀察：探針預測偏多（pred/gt≈2；P87 S42 VE1 為 1.13，但口徑不同：3 景 VAL、壓縮排程）。W_new `/home/alanyh/oil_dataset/new/_lfmda_segformer_fullflow_20261211/SEGB2_S42/`，log `segb2_S42.log`，W&B Stage 1 https://wandb.ai/tree8454-national-central-university/oil-gt-expand/runs/3aqraria ；學生冷啟動 hash `dd8cf50769227996`（同 smoke）；step 200：1.22 it/s、8.3 GiB。
- 預估：Stage 1 每 VE 約 61 分鐘，總長看早停（P87 S42 15 VE、S44 12 VE → 約 12–15 h）→ plan → SAM 補窗 → Stage 2 約 2.5 h → 臺灣評估約 1.5 h。VE1 後核對 val_pred_to_gt、老師 loss 對 P87 S42 VE1、PCD target_views。
- 2026-12-11 21:38：**中止（執行失敗，非早停）**。Stage 1 VE3（step 10001–10200 之間）學生 source 前向 loss 非有限，`RuntimeError: P77 non-finite source loss`（AMP FP16；`p77_lfmda_hrda_teacher_student_20261130/stage1_step.py` source_backward 檢查），鏈 `EXIT=1 at stage1`；早停條件未觸發；無殘留程序、GPU 已釋放。已完成 VE（GoM VAL 完整）：VE1 macro-3 .289／IoU .470／P .667／R .615／pred/gt .92（老師 loss .149113、PCD target_views 與 P87 S42 VE1 逐位元相同）；VE2 macro-3 .325／pred/gt .96／R .619；best_bundle 在 VE2（step 8000）。CPU 診斷（不動凍結檔）：崩潰區間 3,232 個 source 樣本輸入 max|x| ≤ 9.8（中位數 1.9，非資料離群）；step 8000 權重全有限，該區間 batch 以 FP32 前向 loss 有限（.26–.39），但輸出 logit 已達 ±1,183、head linear_fuse BN running_var 14,119、att_head 4,768，GradScaler scale 降到 512（7＋1 次 scale drop）；作者 LFMDA 原始碼無 autocast（FP32），本案沿用 P87 的 FP16 AMP 配方。疑似 logit／特徵尺度持續增大後 FP16 溢位，**根因未定**。臺灣 GT 未開；W&B `3aqraria`。待使用者決定：(A) GPU 診斷重播（從 step 8000 last_bundle 決定性重跑至崩潰點、hook 找第一個非有限模組，約 35 分鐘，不改凍結檔）；(B) 依根因修正→REVISIONS＋重新凍結＋S42 從頭重跑；(C) 以執行失敗結案、不重跑。

## 相關頁面
- 設計共識 [[20261211_SEGB2_LFMDA_SegFormer學生全流程_agy共識與設計]]；P87 凍結卡 [[20261209_P87_LFMDA_Prithvi全流程_S42_凍結卡]]；結果卡 [[20261210_P87_LFMDA_Prithvi全流程_S42_否定_結果]]、[[20261211_P87_LFMDA_Prithvi全流程_S44補seed_否定_結果]]；知識頁 [[LFMDA]]。
