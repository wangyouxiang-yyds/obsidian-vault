---
date: 2026-11-15
type: experiment
stage: evaluation
status: completed
tags: [p54, croma, foundation-model, encoder-swap, global, roi3840, macro3, single-seed, taiwan24, collapse, worth-more-seeds]
---

# P54 CROMA optical-large＋DLV3 接 P53 全球流程：結果（大林 worth_more_seeds、其他 22 張 indistinguishable；單 seed 且用塌縮前 VE1 checkpoint）

> 結果卡（7–9）。P54＝P53 全球流程（TRAIN 293 景、VAL 54 景＝大／中／小各 18、macro-3 選模）不變，只把模型換成 CROMA optical-large（ViT-L/8、2D-ALiBi、官方 `CROMA_large.pt` 的 s2_encoder）＋DeepLabV3 head；輸入採 PANGAEA 式處理（TRAIN mean/std z-score，缺的 B05/B06/B07/B09 補 0）。單 seed 42，wandb run `zleitpvz`。設計卡在 repo：`analysis/p54_croma_global_20261113/P54_CARD.md`（FROZEN r3，GT_expand commit 0318a65；vault 無鏡像）。相關：[[20261115_P53_global_stratval_結果]]、[[P44_ROI滑窗基線]]、[[Fuller2023_CROMA]]。launch 2026-11-15 10:36，全部完成 15:01。

## 7. Evidence / Result

**訓練塌縮**：VE1 的 VAL macro-3 為 .0728（small .055／medium .071／large .092；P 0.361、R 0.105）；**VE2–VE9 VAL oil IoU 全為 0（整張預測背景）**，VE9 早停，best＝VE1（step 4,000）。對照 P53 S42 best VE37 macro-3 .242。因此臺灣評估用的是塌縮前的 VE1 checkpoint。

**臺灣 oil IoU（run 內像素加總；P54 S42 對 P53 S42）**

| 子集 | P54 | P53 S42 | Δ | τ | 判定 | 排除塌縮 seed 的敏感度 τ → 判定 |
|---|---|---|---|---|---|---|
| 大林 2 張 | .5975 | .2971 | +.300 | .252 | worth_more_seeds | .09 → worth_more_seeds |
| 其他 22 張 | .0943 | .1988 | −.105 | .153 | indistinguishable | .09 → not_worth_more_seeds |

- 大林：P 0.728、R 0.770。
- 其他 22 張：P 0.401、R 0.110、pred/gt 0.27。
- 描述性：24 張合計 .399；S2 .475、Landsat .156（P53 S42：S2 .277、Landsat .175）。
- τ 於看 P54 GT 前已固定，來源 P53 三 seed 的跨 seed 離散；P53 S43 塌縮墊高 τ，故另列排除塌縮 seed 的敏感度（各為 .09）。
- 塌縮頻率（自然比例全球流程，各設定 seed 中塌縮數）：P44/P48 1/3、P53 2/3、P52 GoM-only 0/3、P54 1/1。

來源：`/home/alanyh/oil_dataset/new/_p54_croma_global_20261113/eval_result.json`、`train_P54_S42.log`。

## 8. Answer / Finding

**值得補 seed（僅大林）；其他 22 張明顯較差，不可說 CROMA 優於 P53／baseline。**

- 單 seed 只能判「是否值得補 seed」，不能判優劣。
- 大林只有 2 張，且 .5975 來自會塌縮的 VE1 checkpoint；前例（P49）大林驅動的結果不穩健，須與其他 22 張一起讀。其他 22 張 .094 對 P53 S42 .199 下降約一半，且 recall 僅 0.110、預測量只有 GT 的 0.27，呈明顯漏判。
- 訓練在 VE1 之後即塌縮：CROMA 換 encoder 在此流程下訓練穩定性未改善（1/1 塌縮），原因未查（lr、輸入補 0 與正規化、head 初始化等皆未核實，不得歸因）。
- 因此「換 GFM encoder」目前只有一個單 seed、檢查點為塌縮前的證據，不改變現行基線（P44）。

## 9. Decision / Next

- 待使用者決定：（1）P53／P54 塌縮的處理（不計／補 seed／查機制／改早停或選模規則）；（2）P54 是否補 seed（大林判定 worth_more_seeds，其他 22 張敏感度判 not_worth_more_seeds）。未授權前不補跑、不改卡。
- GPU 閒置。下一張卡：無。

**知識頁影響**
- [[P44_ROI滑窗基線]]：塌縮頻率補入 P54 1/1。
- [[研究問題與未解事項]]：新增「換 foundation encoder 有利嗎？」列；基線穩定性列補塌縮頻率。
- [[模型路線總覽]]：新增 CROMA＋DLV3 探索列。
- [[self_supervised_pretraining_遙測]]：「在本專案的應用」補 CROMA 單 seed 結果（原寫「尚無結果」的變更紀錄已不適用）。
- [[Prithvi_DeepLabV3]]：補一句同流程換 encoder 的 P54 結果與基線定位不變。
- [[Fuller2023_CROMA]]（事件頁，最小修改）：更正「DRAFT r2，未 launch」過時句。
- [[評估口徑]]：未改（口徑未變）。
- 被推翻的舊說法：無，勘誤表不變。
