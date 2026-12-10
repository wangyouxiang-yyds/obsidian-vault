# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-12-10（vault 回寫四張補建結果卡）；process 狀態仍為 2026-12-09 約 17:30 Asia/Taipei 的快照，**P87 S42 是否仍在跑本次未重驗，視為 STALE**；其他 session 程序未逐一核驗。已結案細項見 `log.md` 與各結果卡；W 根目錄 `/home/alanyh/oil_dataset/new/`。

### 正在跑
- **P87 LFMDA Prithvi 全流程 S42**：2026-12-09 16:24:52 launch，`setsid nohup ./run_p87.sh 42`（GT_expand `analysis/lfmda_prithvi_fullflow_20261209/`），持有 GPU flock `/home/alanyh/oil_dataset/new/.gpu_main_runner.lock`，一條鏈跑完 Stage 1 → plan → SAM1 → Stage 2。log `/home/alanyh/oil_dataset/new/_lfmda_prithvi_fullflow_20261209/P87_S42/p87_S42.log`；中斷可重跑同一指令（從 last_bundle／ckpt_latest 續跑）。預估 Stage 1 約 14 h（若如 P86 於 VE10 早停；跑滿 40 VE 約 58 h）＋SAM 約 3 h＋Stage 2 約 3 h。凍結卡 `.agents/decisions/20261209_P87_LFMDA_Prithvi全流程_S42_凍結卡.md`（`0fc937f`）。

### 近期完成（數字不在此，見各結果卡）
- **LFMDA Prithvi 全流程（12-09 agy 共識＋程式＋smoke 完成，已凍結為 P87，見「正在跑」）**：里程碑卡 `.agents/decisions/20261209_LFMDA_Prithvi全流程_agy共識與smoke.md`；僅與 agy 討論（未經 Codex）。smoke 產物 75 GB 已依使用者刪除，小型證據 392 KB 留於 GT_expand `smoke_evidence/`。
- **PCD Stage 1 雙尺度設計稿 D1 探針與 D0-2 GPU A/A 重播（12-09 14:01–14:32，零訓練診斷、非編號實驗、無凍結卡）**：結果 `analysis/pcd_stage1_design_20261207/RUN_RESULT_20261209.md`；GT_expand `945f65d`（程式）、`5286b0a`（結果與修正），未 push。
  - D1（64 批、無更新）：起點重建與歷史逐位元同；D(1) 起點 .362 → step 8000 短版 .013、完整版 .035；兩份歷史紀錄一致單選表 R2（外層 λ 前 1000 步 .5→1 暖身）。FP32 探針、AMP 跳步與 Adam 更新缺測。
  - A/A（兩獨立 process、各 1 步更新）：輸入、RNG、step 0 forward loss 全同；第一處差異是 step 0 source backward 梯度（非確定性 backward），step 1 loss 差約 1e−6，與 P86 S42 短版／完整版歷史分岔同量級。依 DESIGN「無法對齊不進入效果比較」，現行設定下效果比較前提不成立。
- **12-10 vault 補建四張結果卡並改寫知識頁**：P51（`wiki/experiments/20261111_P51_…_結果.md`）、P56（`…20261118_P56_…_結果.md`）、P60（`…20261120_P60_…_結果.md`）、P86（`…20261209_P86_…_結果.md`，P87 沿用其配方）；知識頁 `背景比例研究線`、`研究問題與未解事項`、`models/LFMDA` 已改寫；細節見 log.md 該日 `result` 條。
- P76 S42 HR 特徵 t-SNE 探索預覽已完成並驗收（結果卡 `wiki/experiments/20261208_P76_S42_HR特徵tSNE_探索預覽.md`，不改 P76 判定）。

### 待使用者決定／授權
0. **P87 後續**：鏈跑完後寫評估（臺灣 GT 只開一次，`eval_p77` 算子，兩個 checkpoint：Stage 1 交接學生與 Stage 2 step 6000 學生）並結案；**S44 未授權**。
1. **PCD Stage 1 設計稿後續**：(a) 依 DESIGN「無法對齊不進入效果比較」，下一步選項＝開確定性設定重跑 A/A、接受非確定性改以配對多 seed 處理、或停止；(b) R2 是否立卡；(c) G5 處理。**新訓練未放行。**
2. **P84 後續方向（雙老師）待決**：P84 已由使用者 12-07 中止（VE1–4 GoM VAL macro-3 .382／.360／.320／.306，單調下降，無主判定；target-test 標註未讀；產物 `_p84_hrda_uda_p76_20261206/`）。瓶頸疑為老師目標域油 recall；提議 GoM-only GT-centric 256 油候選老師＋雙老師分歧處忽略，先零訓練量偽標籤品質；未授權任何實驗。
3. **push**：vault 與 GT_expand 的 commit／push 均未授權（GT_expand 本機未 push：P87 凍結 `0fc937f`、LFMDA 全流程 `ae93527`、P83 `44bc439`、P84 `73f97c4`／`02dad99`／`2629cbb`、PCD 設計稿 `945f65d`／`5286b0a`、P86 各 commit）。
4. **下一步與舊待辦**：P80／P81 後 Stage 2 設計、拆解消融、收線轉 Rank 1／2；SAM1＋LRH GPU 與正式訓練須另行授權（實作／CPU 準備完成於 `analysis/stage2_sam1_hrda_20261204/`，未凍結）；P82 S43／S44 與選參未授權。
5. P74／P73 補 seed 未授權；P71 v2、P70 後續；P68 已中止（紀錄見 `wiki/experiments/20261123_P68_HRDA式與固定context尺度配對_中止紀錄.md`）；P66 臺灣 GT 評分需授權；P64 Stage 2 擱置。（12-10 使用者裁決：P86 不補 S43；P56「以 P55 三折確認」不執行；P60／P61 產物搬 NAS 仍待決。）
6. HRDA UDA：P61 H-A 產物與 W&B 是否刪除待決；GoM HNM 稽核結果待看，未授權 mining／train。
7. P55 三折是否當對照；P53／P54 塌縮處理；ctx 推論加速須新卡；P57／P58 報告是否接著寫。
8. P71／P76 S42–S44 產物「勿動」限制是否解除待決；**P79 舊位置 5 個臺灣影像 symlink（指向 `/home/alanyh/oil_dataset/new/full_band/MS6_sen2like/`）勿刪**。

### 未認領改動（非本 session 所寫，未碰）
- institution `research/oil_spill_project_status.md` 的 0-54 列已就地更新為 P87 launch 狀態，但該檔在 institution repo 中混有他人未 commit 的改動，本 session 未 commit。
- GT_expand `main/main_runner.py` 有未提交修改；未追蹤：`analysis/d2ls_native_20261203/`、`analysis/p80_stage2_sam2_design_20261204/`、`analysis/stage2_sam1_hrda_20261204/`、`wandb/`、`analysis/gom_size_balanced_3fold_v1_20261111/` 等舊檔，commit 與否待使用者／原作者決定。

### 儲存與環境（規則正本 institution `30_maintenance.md` §8、現況檔 ①-5）
- 記錄與舊產物查新 NAS `/mnt/Oil_new_nas/alanyh`（索引 `README.md`；容器內唯讀）；舊 NAS 唯讀、**未刪**；每日備份停用；任何 NAS 上傳須使用者當次授權。
- 容器 image `oil_deeplab:v6`（舊容器 `oil_deeplab_v3_v5_old` 供回退）。
- 未搬（B 類）：P56、P58、P59、P60、P61、ctx k2k4、P44、`_alpha_beta_sweep` 等。對照表 `/mnt/backup/alanyh/_migration_20261120_newnas/MIGRATION_20261120.tsv`。

### Git
- vault HEAD c04541a；2026-12-10 lint 的修改（index、CLAUDE.md、lint 報告等）尚未 commit；未 add／commit／push。
- GT_expand HEAD `0fc937f`（未 push；其下含 `ae93527`、`5286b0a`）；P76 凍結／launch ce2a628（已結案）；P74 凍結 3b9e3b3（P73 747d1c4 在其下），僅本機未 push。
- institution 現況檔由主 harness 維護（⓪ 0-52 已更新）。

## Harness continuity

- **三方對等試行（2026-11-24 ～ 2026-12-24，使用者拍板）**：Claude Code × Codex × Antigravity（agy）三方為對等 primary harness；點子發想與重大決策走三方收斂（見 `.agents/consensus.md` v2.2-trial 與 `.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md`）；agy 端討論優先用 `gemini-4-neon-xhigh`，流量用完切 `claude-opus-5-5-high`。到期日 `2026-12-24` 由使用者決定轉正或回退。
- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-11-14（vault-manager 規則同步後）`PARITY AUDIT: PASS (agents=3 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
