# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-12-20（P94 Same-scene VSCP S42 已於 15:05:48 launch〔pid 1782409、W&B xehztons〕；NC Stage 1 S42 已於 14:59:22 正常早停結束〔VE14、best VE6 macro3 .3374〕；GPU 現由 P94 占用；SAM／LRH 12-15 使用者裁決關閉，見 `.agents/decisions/20261215_SAM路線收尾_不適用本任務.md`；P93 12-15 結案；P87 S42／S43／S44 皆否定；P92 中止未判定；P91／P90／P89 Card 1 已結案；P88 中止待決）。細項見 `log.md` 與各結果卡；W 根目錄 `/home/alanyh/oil_dataset/new/`。其他 session 程序未逐一核驗。

### 正在跑
- **P94 Same-scene VSCP S42（2026-12-20 15:05:48 起，pid 1782409）**：`python3 -I train_vscp.py train --config .../configs/raw1_or_255/p94_vscp_S42.yaml --out .../train_vscp_S42 --allow-train --expect .../simulate_raw1_or_255/simulate.json`，RTX 5090 單卡，W&B run `xehztons`（`oil-gt-expand/P94_VSCP_S42`）。log `/home/alanyh/oil_dataset/new/_p94_same_scene_vscp_20261219/logs/train_vscp_S42.log`。政策 C `raw1_or_255`、236 筆 plan、seed 42、從 Prithvi 預訓練權重重新開始，唯一變因為 VSCP；對照 `train_native_S42`（macro-3 .381962）。
  - **launch 三道閘全過**：四路徑（P94 目錄、`nc_common.py`、`train_nc.py`、`p76_v3plus_p71_20261129/`）乾淨於 HEAD `dade459`；GPU 137 MiB；smoke 4 步／1 景 VAL 通過。
  - **SHA 鏈相符**：`resolved_config.json` 記 `vscp_core.py c2b8ed0e…`、`vscp_dataset.py b9ba5cc0…`、`train_vscp.py 4da9de81…`、manifest `aab9bd98914bbb71…`；replay 標頭「40 virtual epochs, 4.08% effective overall」。
  - **launch 時唯一修正**：`launch.sh` 漏匯出 `CUBLAS_WORKSPACE_CONFIG`（`train_nc.py:98` 的決定性閘門），第一次嘗試在 smoke 前就 SystemExit；commit `dade459` 補上 `:4096:8`（與 baseline `run_seed.sh` 同值，未動任何控制變數）。實驗卡 §7 已填 launch 紀錄（commit `bf05074`）。
  - **smoke 的 16 個樣本未抽到 plan**（has_plan 8.216% 下屬常態），所以 GPU 端尚未實際走過貼上路徑；劑量由 `--expect` 在**每個 VE 結束時**與凍結重播逐項核對（`samples/has_plan/coin/effective/px_1024/px_256`），不符即 RuntimeError 中止。**VE1 落地是第一個真正的驗收點。**
  - 預估 41.9 min/VE；若如 baseline 於 VE13 早停約 9.1 h（12-21 00:10 前後），40 VE 上限約 28 h（12-21 19:00 前後）；peak 預估 22.8 GiB，啟動後實測 reserved 約 24.2 GiB、util 96%。
  - 事前凍結門檻（CARD §6）：進場線 effective ≥ 3.0%（重播 4.0797%、正樣本內 19.95%，已過）；訓練中劑量不符即中止；連兩 VE 全零預測＝塌縮（優先於 patience）；結案判定 Δ macro-3 ≥ +0.03 值得補 S43/S44、≤ −0.03 暫停此版本。
  - **守候**：主 session 掛了背景任務，條件為 `history.csv` 出現第一列資料或 pid 1782409 消失，會回報 history 首列、log 尾與 GPU。**session 結束即失效，接手者需自行重掛。**
- **GPU 占用**：RTX 5090 由 pid 1782409（P94）占用，**其他 session 勿啟動任何 GPU 工作、勿 kill 該 pid**。12-17／12-18 的 GPU 授權只針對已結束的 NC Stage 1 S42，不等於解除 GPU 禁令。

### 剛結束（12-20）
- **NC Stage 1 S42（pid 1391077）於 14:59:22 以 patience 8 正常早停**：VE 14 / step 56,000，best 仍是 **VE 6（macro3 0.3374144、step 24,000）**；`train_complete.json` `ok=true`、`stopped_early=true`、`teacher_frozen_unchanged=true`、`teacher_head_changed=true`、累計 `scale_drops` 25。VE8–VE14 無一刷新 best（VE13 macro3 .3143、VE14 .3210 為 VE7 之後最高，仍低於 VE6）。結束後 GPU 降至 137 MiB、無孤兒 worker、RAM available 58 GB。產物在 `W_new/_lfmda_native_context_20261215/stage1_S42/`。
- 因此「**是否提前停止這個 run**」（原待決 0i）已自然失效——它自己跑完了，主 session 未停、未 kill。
- **仍未裁決**：這個 run 算不算正式訓練（橫跨 VE1–2 舊碼／VE3 起 A1／VE5 起 A2+A7 三個碼版本、無凍結卡、launch 前 tree 不乾淨），按制度口徑不是，寫不進正式結果卡。
- 12-19 記錄的品質趨勢警訊（precision 單調升、recall 累計 −57%、pooled IoU 最高仍是 VE1 .4834、兩個 best 口徑指向不同 VE）維持有效，本次結束未推翻。
- 已交 ablation handoff 給 Codex 問第二意見（`analysis/p93_stage2_noSAM_20261214/HANDOFF_ablation_codex.md`，commit `645e6be`），**等回覆**。

### 近期完成（數字不在此，見各結果卡）
- **12-17 NC Stage 1 慢因三方診斷共識**：決策 `.agents/decisions/20261217_NC原解析度1024context_Stage1慢因診斷_三方共識.md`；A1 12-17～18 上線並實測，A2 否定、A7 有效；實測細節見 `wiki/pipeline/NC原解析度1024_Stage1工程實測與記憶體.md`。
- **12-16～17 native 幾何老師 S42／S43／S44**（純監督式；S43 VE15 早停、best VE7 GoM macro-3 .386）。**12-15 NC 實作**：CPU 19/19 PASS（`analysis/lfmda_native_context_20261215/`）。
- **P93 Stage 2 不用 SAM（12-15）**：SAM 非主要來源；卡 `wiki/experiments/20261215_P93_LFMDA_Stage2不用SAM_SAM非主要來源_結果.md`。**P87 S43（12-14）**、**P92（12-13）**、**P91／P90／P89 Card 1（12-12）**、**P87 S44／S42**、**PCD Stage 1 D1 探針與 A/A 重播（12-09）**：見各結果卡與 `analysis/pcd_stage1_design_20261207/RUN_RESULT_20261209.md`。

### 待使用者決定／授權
0j. **【已完成，12-20 15:05:48 已 launch】** P94 落點政策已裁決為 C 並授權，已由 `launch.sh` 啟動（pid 1782409、W&B xehztons）；決策與執行紀錄見 `.agents/decisions/20261220_P94_SamesceneVSCP_三方共識與落點政策裁決請求.md`。
0e. **NC 加速後續**：**GPU 對照測試（B/C 品質重播，`bf16_replay.py`）未授權**；**A3 上線未授權**（須先完成品質對照）；A4／A5／**A6 退回 P77 單路 PCD 或降原型更新頻率＝改方法本身，退回使用者裁決**；`MALLOC_ARENA_MAX` 已無必要（12-18 實測飽和、非洩漏）。A2 已否定、A7 已用。
0f. **commit 未授權**：A1（`nc_teacher.py`／`nc_pcd.py`）、A2／A7（`stage1_nc.py`）、A3（staging 三檔）全部未 commit；vault 與 GT_expand 的 push 亦未授權。
0i. **【已失效，12-20】** 是否提前停止 NC Stage 1 S42：該 run 12-20 14:59:22 自行以 patience 8 早停結束；主 session 未停、未 kill。
0h. **「這個 run 算不算正式訓練」仍待使用者裁決**（見「剛結束」該條；橫跨三個碼版本、無凍結卡），尚未授權為正式訓練。
0g. **授權紀錄（12-18）**：「清掉孤兒 然後幫我試試看 如果可以的話就繼續實驗吧」→ 清孤兒並以 A1+A2+A7 續跑；「最後得到一個結論就幫我繼續執行實驗吧」→ 取得 A2 結論後讓實驗繼續跑（未重啟）。
000d. **P92 後續**：單一 loss 順序待使用者決定（12-13 裁決不用綜合 loss）。
000a. **仍待決（SAM 已關閉）**：A7（Stage 2 關目標域 loss，需新卡與授權；與上列 NC 的 A7 `--low-ram-loader` 不同）；Table VII 無 PCD 兩列；C2 選標零訓練 CPU 檢查；公版 Excel 與 W&B 九項 Table 未交付。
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
- vault HEAD da47e60；P87 至 P94 結案／決策紀錄、NC 慢因決策紀錄等回寫見本次 local commit；均未 push。
- GT_expand 本機 commit 均未 push：P94 `7e29b31`／`486609a`／`dade459`（launch.sh 補 `CUBLAS_WORKSPACE_CONFIG`）／`bf05074`（CARD §7 填 launch 紀錄）、P93 `7e42c86`／`457098c`／`b18ee26`、ablation handoff `645e6be`、P87 `0fc937f`…`54072ee`、SEGB2 `2576419`…`e0b38ae`、P88 `3678fc3`、P91 `064b871`…`ab8bb83` 等。institution 新增 commit `52acc7b`（現況檔 0-64 改為訓練中、0-63 補記早停結束），亦未 push。**push 仍未取得使用者授權。**
- GT_expand `analysis/lfmda_native_context_20261215/` 下未 commit：A1（`nc_teacher.py`、`nc_pcd.py`）、A2／A7（`stage1_nc.py`）、`speed_consensus_20261217/` 12 個新檔；A3 staging `analysis/_a3_staging_20261218/`；均未授權 add／commit／push。
- institution 現況檔由主 harness 維護。

## Harness continuity

- **三方對等試行（2026-11-24 ～ 2026-12-24，使用者拍板）**：Claude Code × Codex × Antigravity（agy）三方為對等 primary harness；點子發想與重大決策走三方收斂（見 `.agents/consensus.md` v2.2-trial 與 `.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md`）；agy 端討論優先用 `gemini-4-neon-xhigh`，流量用完切 `claude-opus-5-5-high`。到期日 `2026-12-24` 由使用者決定轉正或回退。
- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-11-14（vault-manager 規則同步後）`PARITY AUDIT: PASS (agents=3 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
