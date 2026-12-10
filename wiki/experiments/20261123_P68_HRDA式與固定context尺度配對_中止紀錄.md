---
date: 2026-12-10
type: experiment
stage: supervised
status: abandoned
tags: [p68, hrda, context, aborted]
validity: current
---

# P68 固定 context 與 HRDA 式尺度配對：中止紀錄

> 事件頁（事後補寫，2026-12-10 使用者裁決補中止紀錄）。**無結果、無判定**；不得當作 P68 的實驗結論引用。

## 設計
- 事前卡（凍結）：[[20261123_P68_HRDA式與固定context尺度配對_事前設計]]（`.agents/decisions/`）。設計內容見該卡，本頁不重述。

## 執行與中止時間點
- 2026-11-23 21:01:20 啟動（commit `56c1b2e`）；smoke HA／HB 通過；21:03:08 開始 `train_HA_S43`（launch.log）。HB S43 與其餘組未開始。
- 最後可查紀錄：`train_HA_S43.log` 最後寫入 2026-11-24 01:24，停在 step 64400（VE16 的 GoM VAL macro-3 .3101，描述性、不作比較）。
- **中止的確切時間點與下達方式：未記錄**（log.md、handoff、現況檔都沒有停止紀錄；11-25 handoff 僅標「process 不存在，待釐清」）。2026-12-10 查證時主機無 P68 程序。
- 產物（未刪）：`/home/alanyh/oil_dataset/new/_p68_hrda_scale_seedext_20261123/`（`HA_S43/train_HA_S43/` 含 best.pt、last.pt、history.csv）。

## 中止理由
使用者 2026-12-10 裁決的原話：「決策突然中斷，覺得實驗設計不好而中止」。不推測其他原因。

## 相關頁面
- [[20261123_P68_HRDA式與固定context尺度配對_事前設計]]
- [[尺度自適應_Global-Local分割]]
