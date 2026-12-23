# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-12-23 10:40。**GPU 上是別 session 的 LFMDA NC Stage 1 S43→S44 鏈**：外層 pid 1977967；S43 12-22 20:44 早停（VE9、best VE1，臺灣 24 景評分 21:37 完成，結果卡已寫）；S44 12-22 21:38 起跑，12-23 08:58 完成 VE3、best VE2；12-23 10:40 仍在 VE4（step 13800／16000）。**使用者 12-23 同意 VE4 存檔後暫停 S44**（約 12:45，由「討論 pseudo label的部分」session 的背景程序執行）；其他 session 不要停它，暫停後也不要重啟或接續；接續腳本 `analysis/nc_pcd_split_20261222/resume_stage1_seed.sh`。**P94 VSCP 暫緩（使用者 12-22；排隊已取消）**，沒有 P94 在跑或排隊。SAM／LRH 12-15 使用者裁決關閉；P87 三 seed 皆否定；P92 中止未判定；P88 中止待決。細項見 `log.md` 與各結果卡；W 根目錄 `/home/alanyh/oil_dataset/new/`。其他 session 程序未逐一核驗。

### 進行中
- 在跑：LFMDA NC Stage 1 S44（與 S43 同一條鏈，外層 pid 1977967，別 session 啟動；使用者 12-23 同意 VE4 存檔後暫停，由「討論 pseudo label的部分」session 執行，其他 session 不要停它、暫停後也不要重啟或接續）。P94 VSCP 暫緩（使用者 12-22；15:33 停止佇列，未跑訓練、未用 GPU）；授權隨取消失效，重啟須使用者重新指示；config／佇列腳本／凍結 SHA 保留，摘要 `.agents/decisions/20261222_P94_補seed_S43S44_凍結卡摘要.md`。啟動任何 GPU 工作仍須使用者授權。

### 近期完成
- **P94 Same-scene VSCP S42**（12-21 早停）：僅「值得補 S43／S44」，不是方法成立；12-22 更正兩個解讀作廢（baseline S42 是小油污最差 seed）；補 seed 暫緩。結果卡 `wiki/experiments/20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果.md`。
- **NC 原解析度 1024 context LFMDA Stage 1 S42**（12-20 早停，描述性、非正式 run）：結果卡 `wiki/experiments/20261220_NC原解析度1024context_LFMDA_Stage1_S42_早停_描述性結果.md`；工程實測 `wiki/pipeline/NC原解析度1024_Stage1工程實測與記憶體.md`。A3（BF16 老師）12-19 使用者裁決採用、選擇不 commit。**未解**：VAL 秒數波動與 A3 無關，瓶頸在主機端（12-23）。S43（12-22 早停）結果卡 `wiki/experiments/20261222_NC原解析度1024context_LFMDA_Stage1_S43_早停_描述性結果.md`。
- **ablation handoff 已交 Codex 問第二意見**（`analysis/p93_stage2_noSAM_20261214/HANDOFF_ablation_codex.md`，commit `645e6be`），**等回覆**。

### 待使用者決定／授權
0j. **NC Stage 1 PCD 格規則：搜尋方法共識已定（12-22）；使用者 12-23 決定先跑方案 1（＝R4）的 S44 探索 run**（n=1、不占共識的確認名額），凍結卡 `.agents/decisions/20261223_NC_PCD格規則方案1_S44探索run_凍結卡.md`；獨立訓練入口 `stage1_split.py`、啟動腳本 `run_plan1_seed.sh` 已寫好並通過 CPU 測試，未 commit（使用者同意），GPU 短測試與正式 run 排在 S44 暫停之後；輸出目錄 `/home/alanyh/oil_dataset/new/_nc_pcd_split_20261222/`。決議見 `.agents/decisions/20261222_NC_PCD格規則搜尋方法_三方共識.md`。CPU 描述性預篩（方案 1＝R4）與雙尺度融合檢查見 `wiki/experiments/20261222_NC_PCD格規則預篩_方案1_GoMVAL_CPU檢查_描述性結果.md`、`wiki/experiments/20261223_NC_雙尺度融合檢查_S44老師_GoMVAL_描述性結果.md`（程式 `analysis/nc_pcd_split_20261222/` 未 commit；融合是否改動使用者未裁決）。待使用者決定：是否要求保住 GoM macro-3；約 208–264 GPU 小時終驗預算；先處理合併丟掉的油（方案 1／R4）還是老師漏檢的油（方案 2，不在共識搜尋範圍內）。
0k. **NC S44 完成後三個 seed 合讀**（S42／S43 已有結果卡），再決定接 Stage 2 或改 PCD 格規則。S44 暫停期間延後，等它接回跑完。
0m. **lint 其餘待決**見 `outputs/lint_20261223.md` §3、§5（P87–P93 等檔已於 12-23 提交並推送 `41cb469`；期刊 PDF 不入庫）。
0h. **NC Stage 1 S42 三項裁決**：(1) 這個 run 算不算正式訓練（四個碼版本、無凍結卡、launch 前 tree 不乾淨；在裁決前**不得當可報結果**）；(2) 要不要補做碼的版本溯源（快照在 W_new `_code_snapshots/pre_a3_fp32_20261219/`、`ve10_a3_20261219/`；A1／A2／A7／A3 碼皆未 commit）；(3) 要不要接 Stage 2。
0f. **push 須逐次授權**（12-21 授權已用完，見 Git 段；vault 與 GT_expand 皆是）；NC 相關程式 commit 使用者 12-19 選擇不做。
0e. **NC 加速後續**：12-23 三方共識已收斂，見 `.agents/decisions/20261223_NC_Stage1與評估加速_三方共識.md`（老師 FP32 head 慢路徑；未改碼、未用 GPU）。待使用者裁決：(1) 是否授權 V0 分層計時（約 3–4 分鐘 GPU，建議排在 S44 暫停後、方案 1 開跑前）；(2) 是否同意實作第一階段。A4／A5／A6（退回 P77 單路 PCD 或降原型更新頻率＝改方法本身）屬改方法，退回使用者裁決；A2 否定、A7 已用、A3 已採用。
000d. **P92 後續**：單一 loss 順序待使用者決定（12-13 裁決不用綜合 loss）。
000a. **仍待決（SAM 已關閉）**：Stage 2 A7（關目標域 loss，需新卡與授權；與 NC 的 `--low-ram-loader` A7 不同物）；Table VII 無 PCD 兩列；C2 選標零訓練 CPU 檢查；公版 Excel 與 W&B 九項 Table 未交付。
000b. **P90 W 產物清理待決**：`/home/alanyh/oil_dataset/new/_p90_dualscale_sam_20261212/`（teacher npz 308 MB）。**000c. P91 smoke 清理待決**：`_p91_dualscale_stage2_20261212/smoke_S42/`。
00. **P88（SEGB2）中止待決**：12-11 VE3 非有限 loss（FP16），根因未定；選項 (A) GPU 診斷重播、(B) 修正＋重凍結重跑、(C) 以執行失敗結案。凍結卡 `.agents/decisions/20261211_P88_LFMDA_SegFormer學生全流程_S42_凍結卡.md`。
0. **P87 後續**：是否收斂 LFMDA Stage 2 待決；公版 Excel 待補。
0b. **PCD 系工程改動**：`NUMPY_MADVISE_HUGEPAGE=0`、source workers 20→約 6＋fork 前 `gc.freeze()`；見 institution 現況檔 ⑤-N7。
1. **PCD Stage 1 設計稿後續**：確定性重跑 A/A、改配對多 seed、或停止；新訓練未放行。
2. **P84 後續（雙老師）待決**；未授權任何實驗。
4. **舊待辦**：P80／P81 後 Stage 2 設計、收線轉 Rank 1／2；P82 S43／S44 與選參未授權。
5. P74／P73 補 seed 未授權；P71 v2、P70 後續；P66 臺灣 GT 評分需授權；P64 Stage 2：SAM 步驟已關閉（12-23），不含 SAM 的自訓練擱置；P60／P61 產物搬 NAS 待決。
6. HRDA UDA：P61 H-A 產物與 W&B 刪除待決；GoM HNM 未授權 mining／train。
7. P55 三折對照；P53／P54 塌縮處理；ctx 推論加速須新卡；P57／P58 報告。
8. P71／P76 S42–S44 產物「勿動」限制待決；**P79 舊位置 5 個臺灣影像 symlink（指向 `/home/alanyh/oil_dataset/new/full_band/MS6_sen2like/`）勿刪**。

### 未認領改動（非本 session 所寫，未碰）
- institution `research/oil_spill_project_status.md`：⓪ 0-64 列有他 session 未 commit 的一行。
- GT_expand 未 commit：NC 的 `nc_pcd.py`／`nc_teacher.py`／`stage1_nc.py` 與新檔（使用者 12-19 選擇不 commit）、`analysis/_a3_staging_20261218/`、`bridge_dualscale_20261221/`、`nc_pcd_split_20261222/`、`nc_stage1_render_20261219/`、`slic_taiwan_preview_20261210/` 的大圖、`wandb/`。

### 儲存與環境（規則正本 institution `30_maintenance.md` §8、現況檔 ①-5）
- 記錄與舊產物查新 NAS `/mnt/Oil_new_nas/alanyh`（容器內唯讀）；舊 NAS 未刪；每日備份停用；NAS 上傳須當次授權。
- host THP defrag=never：12-10 永久化，12-14 重開機後讀回 [never]，已確認永久生效。
- 容器 image `oil_deeplab:v6`。未搬（B 類）清單見 `/mnt/backup/alanyh/_migration_20261120_newnas/MIGRATION_20261120.tsv`。

### Git
- 使用者 12-23 授權 vault push（已推送）；GT_expand 與 institution 未授權，之後的 push 須另行授權。
- 未 push（12-23 核對）：GT_expand 領先 5、institution 領先 7 個 commit；數量會變，以 `git status -sb` 為準。
- NC 的 A1／A2／A7／A3 與 `speed_consensus_20261217/`、`_a3_staging_20261218/` 未 commit（使用者 12-19 選擇不 commit）。
- institution 現況檔由主 harness 維護。

## Harness continuity

- **協商規則（使用者 2026-12-23）**：重大決策任兩方收斂即可回報，預設 Claude Code × Codex；agy 選擇性，AGY 訂閱快到期，之後只做使用者指派的低重要性工作。見 `.agents/consensus.md` v2.3、`.agents/decisions/20261223_三方試行結束_任兩方收斂即可.md`。
- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-12-23 `PARITY AUDIT: PASS (agents=4 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
