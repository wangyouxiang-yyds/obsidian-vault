# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-12-20 15:16（NC Stage 1 S42 12-20 14:59:22 早停結束並已回寫結果卡；P94 Same-scene VSCP S42 15:05:48 launch〔pid 1782409、W&B xehztons〕，GPU 現由它占用；SAM／LRH 12-15 使用者裁決關閉；P93 12-15 結案；P87 S42／S43／S44 皆否定；P92 中止未判定；P91／P90／P89 Card 1 已結案；P88 中止待決）。細項見 `log.md` 與各結果卡；W 根目錄 `/home/alanyh/oil_dataset/new/`。其他 session 程序未逐一核驗。

### 正在跑
- **P94 Same-scene VSCP S42（12-20 15:05:48 起，pid 1782409）**：RTX 5090 單卡，W&B `xehztons`（`oil-gt-expand/P94_VSCP_S42`）；log `/home/alanyh/oil_dataset/new/_p94_same_scene_vscp_20261219/logs/train_vscp_S42.log`。政策 C `raw1_or_255`（使用者裁決並授權）、seed 42、Prithvi 預訓練重新開始，唯一變因為 VSCP；對照 `train_native_S42`（macro-3 .381962）。凍結門檻與 launch 三道閘、SHA 鏈、劑量核對見 `.agents/decisions/20261220_P94_SamesceneVSCP_三方共識與落點政策裁決請求.md`；GT_expand 實驗卡 §7 已填 launch 紀錄（commit `bf05074`）；**VE1 結束時的 `--expect` 劑量核對是第一個真正驗收點**。預估 41.9 min/VE、早停約 9.1 h（12-21 00:10 前後）、上限約 28 h。守候背景任務隨主 session 失效，接手者需自行重掛。
- **GPU 占用**：由 pid 1782409（P94）占用，**其他 session 勿啟動 GPU 工作、勿 kill 該 pid**。NC Stage 1 的 GPU 授權只針對已結束的 run，不等於解除 GPU 禁令。

### 剛結束（12-20）
- **NC 原解析度 1024 context LFMDA Stage 1 S42（pid 1391077）14:59:22 以 patience 8 正常早停**：VE14／step 56,000，best VE6（GoM macro3 .3374144）；`ok`／`stopped_early`／`teacher_frozen_unchanged` 皆 true；GPU 已釋出、無孤兒 worker。產物 `W_new/_lfmda_native_context_20261215/stage1_S42/`。結果卡（臺灣 24 景描述性、A3 品質代價、未解事項）：`wiki/experiments/20261220_NC原解析度1024context_LFMDA_Stage1_S42_早停_描述性結果.md`；工程實測見 `wiki/pipeline/NC原解析度1024_Stage1工程實測與記憶體.md`。
- **A3（BF16 老師）12-19 20:00 使用者裁決正式採用、續跑、選擇不 commit**；VE10–14 實測 +38.26%，代價為偽標籤 IoU .98777（真取捨）。
- **未解**：A3 後 VAL 秒數 383.5→約 545 且不再遞減，原因不明（兩個解釋已被推翻）。
- ablation handoff 已交 Codex 問第二意見（`analysis/p93_stage2_noSAM_20261214/HANDOFF_ablation_codex.md`，commit `645e6be`），**等回覆**。

### 待使用者決定／授權
0h. **NC Stage 1 S42 三項裁決**：(1) 這個 run 算不算正式訓練（四個碼版本、無凍結卡、launch 前 tree 不乾淨；在裁決前**不得當可報結果**）；(2) 要不要補做碼的版本溯源（快照在 W_new `_code_snapshots/pre_a3_fp32_20261219/`、`ve10_a3_20261219/`；A1／A2／A7／A3 碼皆未 commit）；(3) 要不要接 Stage 2。
0f. **push 未授權**（vault 與 GT_expand 皆是）；NC 相關程式 commit 使用者 12-19 選擇不做。
0e. **NC 加速後續**：A4／A5／A6（退回 P77 單路 PCD 或降原型更新頻率＝改方法本身）退回使用者裁決；A2 否定、A7 已用、A3 已採用。
000d. **P92 後續**：單一 loss 順序待使用者決定（12-13 裁決不用綜合 loss）。
000a. **仍待決（SAM 已關閉）**：Stage 2 A7（關目標域 loss，需新卡與授權；與 NC 的 `--low-ram-loader` A7 不同物）；Table VII 無 PCD 兩列；C2 選標零訓練 CPU 檢查；公版 Excel 與 W&B 九項 Table 未交付。
000b. **P90 W 產物清理待決**：`/home/alanyh/oil_dataset/new/_p90_dualscale_sam_20261212/`（teacher npz 308 MB）。**000c. P91 smoke 清理待決**：`_p91_dualscale_stage2_20261212/smoke_S42/`。
00. **P88（SEGB2）中止待決**：12-11 VE3 非有限 loss（FP16），根因未定；選項 (A) GPU 診斷重播、(B) 修正＋重凍結重跑、(C) 以執行失敗結案。凍結卡 `.agents/decisions/20261211_P88_LFMDA_SegFormer學生全流程_S42_凍結卡.md`。
0. **P87 後續**：是否收斂 LFMDA Stage 2 待決；公版 Excel 待補。
0b. **PCD 系工程改動**：`NUMPY_MADVISE_HUGEPAGE=0`、source workers 20→約 6＋fork 前 `gc.freeze()`；見 institution 現況檔 ⑤-N7。
1. **PCD Stage 1 設計稿後續**：確定性重跑 A/A、改配對多 seed、或停止；新訓練未放行。
2. **P84 後續（雙老師）待決**；未授權任何實驗。
4. **舊待辦**：P80／P81 後 Stage 2 設計、收線轉 Rank 1／2；P82 S43／S44 與選參未授權。
5. P74／P73 補 seed 未授權；P71 v2、P70 後續；P66 臺灣 GT 評分需授權；P64 Stage 2 擱置；P60／P61 產物搬 NAS 待決。
6. HRDA UDA：P61 H-A 產物與 W&B 刪除待決；GoM HNM 未授權 mining／train。
7. P55 三折對照；P53／P54 塌縮處理；ctx 推論加速須新卡；P57／P58 報告。
8. P71／P76 S42–S44 產物「勿動」限制待決；**P79 舊位置 5 個臺灣影像 symlink（指向 `/home/alanyh/oil_dataset/new/full_band/MS6_sen2like/`）勿刪**。

### 未認領改動（非本 session 所寫，未碰）
- institution `research/oil_spill_project_status.md`：⓪ 0-54～0-62 列與 ⑤-N7 有未 commit 修改。
- GT_expand `main/main_runner.py` 有未提交修改；未追蹤：`analysis/d2ls_native_20261203/`、`analysis/p80_stage2_sam2_design_20261204/`、`analysis/stage2_sam1_hrda_20261204/`、`wandb/`、`analysis/gom_size_balanced_3fold_v1_20261111/` 等。

### 儲存與環境（規則正本 institution `30_maintenance.md` §8、現況檔 ①-5）
- 記錄與舊產物查新 NAS `/mnt/Oil_new_nas/alanyh`（容器內唯讀）；舊 NAS 未刪；每日備份停用；NAS 上傳須當次授權。
- host THP defrag=never 12-10 永久化（下次重開機讀回才算確認，見 HOST_REBOOT_CHECKLIST 第三步）。
- 容器 image `oil_deeplab:v6`。未搬（B 類）清單見 `/mnt/backup/alanyh/_migration_20261120_newnas/MIGRATION_20261120.tsv`。

### Git
- vault 已 local commit 至 `598b985`（未 push）；本次 NC 結案回寫另有未 commit 改動（新結果卡、五個知識頁、勘誤表、index／log／handoff）。
- GT_expand 本機 commit 均未 push（P94 `7e29b31`…`bf05074`、P93、P87、SEGB2、P88、P91 等）；NC 的 A1／A2／A7／A3 與 `speed_consensus_20261217/`、`_a3_staging_20261218/` 未 commit（使用者 12-19 選擇不 commit）。institution 最新 commit `548c48e`（現況檔 0-63 補記早停）亦未 push。**push 仍未取得使用者授權。**
- institution 現況檔由主 harness 維護。

## Harness continuity

- **三方對等試行（2026-11-24 ～ 2026-12-24，使用者拍板）**：Claude Code × Codex × Antigravity（agy）三方為對等 primary harness；點子發想與重大決策走三方收斂（見 `.agents/consensus.md` v2.2-trial 與 `.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md`）；agy 端討論優先用 `gemini-4-neon-xhigh`，流量用完切 `claude-opus-5-5-high`。到期日 `2026-12-24` 由使用者決定轉正或回退。
- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-11-14（vault-manager 規則同步後）`PARITY AUDIT: PASS (agents=3 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
