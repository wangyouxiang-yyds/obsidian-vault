---
date: 2026-11-17
type: decision
tags: [oil-spill, gom, gt-centric, background-sampling, preregistration, p56]
validity: current
---

# P56｜GoM GT-centric 正例 × 全池隨機背景比例

**狀態**：FROZEN v1（2026-11-17，啟動前）；事後補寫：否。取代卡：無。設計方向已經 Claude Opus 4.8 R2 接受，見 vault `20261117_GoM_GTcentric_純隨機背景比例_設計方向.md`。2026-11-17 使用者明確裁決保留 1,737 張 GT-centric 座標，把其中 457 張零油窗計入背景，再補全池隨機背景；Claude Opus 4.8 R6 對裁決後卡面 ACCEPT、BLOCKING=[]。

Claude R4 曾偏好排除 457 張零油窗，理由是讓全部背景都來自隨機池；使用者後續選擇保留，優先維持原 GT-centric 清單及其近油上下文。457 張在所有實驗臂固定，臂間比較只估計新增隨機 BG 張數的淨效應。

## 1. Objective

找出在固定 P52 GoM 訓練／驗證分割、模型與訓練規則下，保留全部 GT-centric 座標並補入多少全池隨機純背景 patch，較能在臺灣 GT 位置輔助的 3840×3840 ROI 推論得到較好的油污分割結果。

## 2. Problem

P52 自然比例 ROI 滑窗的 TRAIN 正例與背景同時不同於 GT-centric 設定；過去 P46 的 1:1.5 隨機組只有單 seed，無法回答 GT-centric 固定正例集下三種背景比例的差異。P7 逐景配額已出現不佳結果，故這輪只檢驗不設逐景保底的全池隨機政策。

## 3. Research Question

在固定 GoM TRAIN 的 1,737 張 GT-centric 座標（其中 1,280 張實際含油、457 張零油近油空窗）、P52 分割、三 seed、每 run 最多 160,000 更新的條件下，實際 oil:BG patch 張數為 1:1、1:1.3、1:1.5 時，臺灣24景 ROI pooled OilIoU 如何變化？

**已否定路線檢查**：P7 的逐景背景配額、P45 的每 batch 固定油窗已否定；本輪不採用這兩種規則。P46 1:1.5 隨機背景與本輪正例來源不同，不能當作受控對照。P52 歷史自然比例僅作描述性參考。

## 4. Hypothesis

比 1:1 略多的隨機背景可能降低純背景誤報，但共用上限預算下也會減少含油 patch 曝光，可能犧牲召回。因此三種比例有可檢驗的淨效應，不預設 1:1.5 最好。

## 5. Method

- **切分**：P52 v6 GoM 195 景；TRAIN 165、VAL 30（小／中／大各 10）。固定 P52 VAL ROI（GT-derived 3840）、stride 256、無 TTA；checkpoint 用 macro-3 OilIoU。
- **固定 GT-centric 清單與稽核**：舊版 canonical GT-centric 3-fold 清單 fold1 的 train/val/test 聯集，依 P52 TRAIN scene 篩出 1,737 unique 座標。逐座標讀原始 mask 與六模型波段有效性後，1,280 張有有效油像素、457 張零油；後者是大型油區 bbox tiling 的空格。本輪三組、三 seed 共同保留全部 1,737 張，其中 457 張零油按背景監督計入比例。逐座標明細與來源 SHA 在 `positive_audit.tsv`／`positive_audit.json`。
- **背景候選**：P52 TRAIN 165 景原圖 mask 的 256×256、stride 512 網格；零 raw mask oil、標註背景 ≥30%、raw ignore <50%；六模型波段無效像素 ≤10%。全池 33,892 個候選窗；逐景候選數與來源 SHA 見 `pool_audit.json`。其中一景零候選，不補配額。
- **抽樣**：每 seed 對全候選池做固定亂數 permutation，另取前 823／1,207／1,463 張純背景；加上固定的 457 張零油 GT-centric 窗，總背景為 1,280／1,664／1,920 張，與 1,280 張實際含油 patch 的比例精確為 1:1、1:1.3、1:1.5。同 seed 的**新增隨機 BG**三組巢狀；不逐景保底、不用 HNM。逐景隨機抽中數另存 `selection_audit_v3.json`，只監測、不回調。457 張零油窗是固定近油背景，不宣稱所有背景都經隨機抽取。
- **訓練**：Prithvi-EO-2.0 300M＋DLV3、六波段、Tversky α0.3／β0.7、增強、AdamW、batch16、4000 steps/VE、上限40VE、patience8，完全沿 P52/P44。seed 42／43／44，總共九 run。P44 virtual-epoch sampler 對整份 train 清單均勻循環；背景比例升高會改變每步正例曝光。效應定義為**共用上限預算、早停規則與 checkpoint 選擇下 patch 組成政策的淨效應**；實際更新步數可不同。
- **臺灣推論**：24 景相同 GT-derived 3840 ROI geometry，stride128＋TTA、fp32；每 run 24 景 image-only prediction 先驗證，再讀 GT。報 24 景 pooled OilIoU 主指標，並列大林2景／其他22景 pooled、逐景、TP／FP／FN、precision／recall、pred/GT、塌縮及 seed 散布。臺灣資料未用於選模；因反覆使用且錨點來自 GT，屬探索性非盲外部評估。
- **來源與資料鎖定**：P52 VAL 與臺灣清單從 P52 複製；P44/P52 凍結碼驗證；每臂設定、候選池、清單、權重、預測均有 SHA receipt。共用 GPU 鎖由 `main/main_runner.py` 持有；依 r10→r13→r15、每臂 S42→S43→S44 訓練並完成臺灣推論，最後統一評分。結果經共用 `main/restructure_excel.py` 產生三頁記錄表，研究判讀另在 `eval_result.json`；因共用資料組成統計尚未處理 P44 六波段 invalid mask，表內來源像素比例明標未記錄。失敗不得靜默略過或覆寫。

**對照組與 estimand**：主對照 r10 同 seed；r13−r10、r15−r10。三組共同固定 1,737 張 GT-centric 座標（含 457 張近油零油窗）；唯一的政策變項是**另加全池隨機 BG 的張數**，且每 seed 巢狀抽樣。因此含油 patch 曝光比例也隨政策變化。主指標為臺灣24景 `recon`/ROI unique-pixel pooled OilIoU，三 seed 配對比較。457 張近油零油窗在九個 run 中固定，因此不造成臂間差的資料變項；其本身的絕對效應無法由本輪估計。P52 歷史結果不視為同條件對照。

## 6. Expected Evidence（開跑前數值判準）

- 逐 arm 與 r10 的主指標差值 Δ＝同 seed 臺灣24 pooled OilIoU 差值的平均；`se = sd(Δ_seed)/√3`。這是事前操作判準，**不是顯著性檢定**。
- 個別較好：Δ ≥ +0.03 且 Δ > 2se；個別較差：Δ ≤ −0.03 且 −Δ > 2se；其餘不可判定。
- 整體「較多背景值得後續驗證」：r13 或 r15 至少一組達個別較好、該組其他22景的三 seed 平均 OilIoU 不低於 r10 超過 0.03，且該組三 seed 塌縮數不多於 r10。
- 整體否定本輪「增加背景有益」：r13 與 r15 均達個別較差。其他情況為不可判定，不能把最高單 seed 當作最優比例。
- 塌縮旗標：臺灣24 pred/GT <0.2，或全背景／全油預測；三 seed 全列，另報排除塌縮的敏感度，正式判讀仍含塌縮。
- 限制：只有 P52 一個 split；VAL 與臺灣運算子不同；GoM VAL 有相鄰地點洩漏風險；三 seed 的功效有限。若有明確可重現改善，再以 P55 三折確認，不用本輪臺灣結果回調比例或選模。

## 凍結與協商 provenance

- 本頁是 P56 啟動前的九步驟卡第 1–6 步。repo 正本：`analysis/p56_gtcentric_bg_ratio_20261117/CARD.md`。第 7–9 步待九 run 與臺灣推論完成後另建結果卡，不回寫本頁。
- 延續方向卡 [[20261117_GoM_GTcentric_純隨機背景比例_設計方向]]；初步方向在 Claude Opus 4.8 R2 接受。候選數值與抽樣稽核完成後，Claude R4 偏好排除 457 張零油 GT-centric 窗，使用者明確選擇方案 A 保留全部 1,737 張 canonical 座標。457 張零油窗在三組固定，另補隨機背景 823／1,207／1,463 張。
- Claude Opus 4.8 R6 對方案 A 修訂卡回覆 `STANCE: ACCEPT`、`BLOCKING: []`；數字判準採同 seed 配對差分，estimand 已包含共用上限、早停與選模。此為設計審查，不代表效果已經成立。
- 此頁也更正方向卡的「1,737 張正例」稱法：1,737 是 GT-centric 座標總數，經 mask／六波段有效性稽核，只有 1,280 張含有效油像素；其餘 457 張零油、在 P56 比例中計背景。舊方向卡原文保留，作廢說法登錄 `wiki/corrections.md`。
