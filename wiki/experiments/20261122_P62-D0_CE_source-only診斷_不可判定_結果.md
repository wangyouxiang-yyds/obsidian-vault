---
date: 2026-11-22
type: experiment
stage: unsupervised
status: completed
tags: [p62-d0, ce, source-only, diagnostic, hrda, uda, single-seed, gom-val]
validity: current
---

# P62-D0 CE source-only 診斷（H-B、S42、2 VE）：結果（不可判定）

> 結果卡（7–9）。診斷實驗，不用臺灣數字、無臺灣評估。程式 commit b12aad7（`analysis/p62d0_ce_source_only_20261122/{CARD.md,launch.sh,train_ce_source.py}`，GT_expand repo）；**未經 Codex 程式審查**。背景：[[20261122_P62_使用者中止_保留產物_未判定]]（P62 中止）、[[20261122_HRDA_UDA失敗診斷與P63候選設計_Claude×Codex協商_未收斂]]（步驟 0 即本診斷）。使用者授權（2026-11-22）：「同意就幫我開始跑吧」；範圍只有本診斷，BN 探針（0b）與 P63 **未授權**。

## 7. Evidence / Result
**設定**：與 P62 同 Prithvi 預訓練起點、S42、source 串流、CE、lr、cosine T_max 40 VE；移除整個 target 分支；跑 2 VE。W&B zhfprehk（attempt1 為 3l29kb00）。輸出 `/home/alanyh/oil_dataset/new/_p62d0_ce_source_only_20261122/`。

**執行**：attempt1 於 08:45 開始訓練、08:48 被 OOM kill（EXIT=137、cgroup oom_kill 1）。根因：停 P62 時只 SIGTERM launcher 與主程式，留下 20 個 forkserver／worker／tracker，占約 20.9 GB RAM＋5.8 GB swap；依 cwd 與 PPID 核對後清除，紀錄移到 `attempt1_oom`。08:49 同 commit 重跑，09:46 EXIT=0；記憶體峰值 used 35.9 GB、swap 2.7 GB。

**GoM VAL（`_kind` 依 GoM VAL 口徑；VE1／VE2）**：
| 指標 | VE1 | VE2 |
|---|---|---|
| macro3 | .0613 | .1525 |
| pooled IoU | .1649 | .3234 |
| precision | .4641 | .6574 |
| recall | .2036 | .3889 |
| pred/gt | .4388 | .5917 |
| small／medium／large IoU | 0／0／.1839 | 0／.104／.3536 |
非有限梯度 0／1，scale_drops 0／1；驗證耗時 387／402 秒。

**描述（不是判定）**：同 VE2，P59（Tversky source-only）macro3 .2746、recall .615、small .1115；P62 macro3 .0816、recall .1528、small 0。CE source-only 明顯低於 P59、高於 P62。單 seed、單 VE 波動大（P59 全程 recall .40–.74），不能歸因。非有限梯度在無 target 分支時也出現，故不是 target 分支專屬。

## 8. Answer / Finding
**不可判定。** 事前判定：VE2 recall ≤ .25 = CE＋冷啟動 source-only 足以重現嚴重低召回；≥ .40 = P62 target 整包分支有額外嫌疑；其間不可判定。實際 .3889，落在其間（略低於 .40）。缺什麼：單 seed、僅 2 VE，且 VE 間波動大，無法區分 CE／冷啟動／target 分支各自貢獻。不得寫成「CE 是主因」或「target 分支有嫌疑」。

## 9. Decision / Next
- 診斷路線：不再追加同診斷；下一步由使用者決定。
- 未排除的替代解釋：CE 與冷啟動的交互、2 VE 太短、target 分支的額外影響、BN 統計（0b 未授權未做）。
- **待使用者決定：P63 老師 detail／stride**。Claude 建議 256／192（每窗 25 塊、重疊 25%、attention 量約 .51 倍）；使用者提 512／256（每窗 9 塊、重疊 50%、attention 量約 2.9 倍，實際耗時未測；只改老師會造成學生老師輸入不一致，一起改則需新監督基線）。P63 與 BN 探針（0b）未授權。
- 下一張卡：無。

**知識頁影響**
- 要改寫：[[研究問題與未解事項]]（HRDA 自我訓練 UDA 列的「未決」欄：H-B 已由 P62 中止取代、補 D0 診斷結果與不可判定）。
- 其他知識頁（`wiki/models/EUDA_IntraDA.md`、`wiki/concepts/尺度自適應_Global-Local分割.md`）：無影響——D0 為 GoM VAL 診斷、不可判定，未改變其「現行理解」。
