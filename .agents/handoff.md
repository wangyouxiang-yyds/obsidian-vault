# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-12-04 12:33（臺灣時間，vault-manager；CPU 準備收據已核對）；**SAM1＋LRH HRDA 實作與 CPU 準備已完成，狀態 `CPU_PREPARATION_VERIFIED`／`diagnostic_only/unfrozen`；GPU／正式訓練待另行授權。P80 3-seed 保守維持執行中**（主代理最新唯讀 ps 仍見 `run_s3_override`＋S44 CTRL，無結案確認）。M2 仍判 `X_stops_at_M2`；既有 SAM 離線版本結論不變，未有新 SAM 效益結果。
- 本快照 12-03 精簡過；已結案細項見 `log.md` 與各結果卡。W 根目錄 `/home/alanyh/oil_dataset/new/`。

### 進行中／等裁決
- **P80 3-seed 執行中（12-04 約 08:15 起；最新進度未核實）**：M2 判 `X_stops_at_M2`（大林 Δ +.093、其他22 Δ +.0286 未達 +.03、GoM macro-3 Δ −.006），依共識 3-seed 未自動啟動；使用者覆寫升階閘（原話「那就再幫我補跑」），GT_expand commit e164e13 `OVERRIDE_M2.md`／`run_s3_override.sh`；S44→S45，各 CTRL＋X 40k 步、各開一次臺灣 GT，任一 seed 大林 Δ<−.10 即停，判準同 S3_ADDENDUM。標籤：M0 老師參照覆寫＋G5 覆寫＋M2 升階閘覆寫下的有界探索、臺灣非盲；n=3 時 2×SE 約 .05，.03 左右效應多半不可判定。原預計 12-05 清晨完成，期間 GPU 保護、勿 launch 他案；本輪未確認結案。決策卡 §10 末行已追加覆寫紀錄。
- **SAM1＋LRH HRDA 實作／CPU 準備完成（12-04，未凍結、未開訓）**：`analysis/stage2_sam1_hrda_20261204/` 已建立；產物 `/home/alanyh/oil_dataset/new/_stage2_sam1_hrda_20261204/` 的 `verification.json`、`cpu_preparation.json` 為收據。CPU 18/18 PASS，獨立 code-reviewer 18/18 PASS、無未修 P1/P2；歷史 95 窗／380 列 parity 通過，`historical/{manifest.json,report.json,SAM1_historical_diagnostic.xlsx}` 已產出（16 組、公版三頁與九項核對）。僅工程與歷史診斷完成；未跑 SAM／P76 真推論、GPU preflight、臺灣 GT 或訓練。P80 X best 作學生起點、固定 P76 S43 老師，關閉原型 refine／update；非完整原 LFMDA 重現。
- **SAM1 討論來源與待收尾**：依使用者指定僅與 Claude Opus 5 同 session 三輪討論；`21010a19-1395-45d8-80ad-cfb2ac650446` 最後為 REVISE，主持方接受改稱「固定提示預算上下文方案」並加相對面積次報，尚未回送複核；非三方正式共識。原生紀錄 `/root/.claude/projects/-mnt-backup-alanyh-oil-IR-Fullband-OIL-PROJECT-MutiBand-GT-expand/21010a19-1395-45d8-80ad-cfb2ac650446.jsonl`；本輪未找 agy，CPU 準備完成不代表設計定案。
- **路線 X 共識與 S44 分流**：決策卡 `.agents/decisions/20261203_P77_PCD本體修繕路線X_三方共識.md`（§9 S44 分流、§10 執行結果）。S44 分流 S1（僅參考，Claude 端 10:47 已先看到 S44 結果）：Δ大林 −.621、LR_flip 重現、Δ其他22 +.0359。原「第二步三因素」提案已被路線 X 取代。
- **P77 本身已結案 `undetermined`**（結果卡 `wiki/experiments/20261202_P77_LFMDA_Stage1_PCDenc_P76stem底座_undetermined_結果.md`，§10 事後診斷、§11 A 階段、§12 S44 配對）：大林崩壞確為 PCD、兩學生 seed 皆重現（S42 .748→.271、S44 .736→.115），LR context 分支翻背景；其他22 +.035／+.030 在 P76 seed 變異內，不算增益。12-02 修復共識 A 階段（零訓練）建議不進 B，已由路線 X 共識接續。W `_p77_lfmda_hrda_teacher_student_20261130/`；P77 三頁 Excel 未製作。
- **P78 已停止**（12-01，無判定；卡 `analysis/p78_v3plus_seedext_20261201/CARD.md`）；**SAM Stage 2 離線檢查 0-45 已於 12-03 完成**（`analysis/sam_stage2_offline_20261201/RESULT.md`，b53b7ed；結果卡 `wiki/experiments/20261203_SAM_Stage2_離線檢查_GoM_VAL30_未顯示有用_結果.md`）：thin8 四條件全未過，該離線版本無待續跑，訓練維持關閉；新 SAM1 改裝僅按上列改碼授權進行，未改變既有結果。**attention 重訓線**依使用者同意規則建議收掉（HANDOFF §8–11）。
- **P79、P76 已結案（皆 inconclusive）**；V3+ 後續底座定為 P76 stem 版（使用者 12-02，非 stem 已證明較好）。**P79 舊位置 5 個臺灣影像 symlink（指向 `/home/alanyh/oil_dataset/new/full_band/MS6_sen2like/`）勿刪。** P71／P76 S42–S44 產物「勿動」限制是否解除待決（搬移需授權）。P75／P74／P73／P72／P71／P70 已結案（P72 平手規則選 512 待確認）。

### 待使用者決定／授權
1. **P80 3-seed 跑完前不裁決去留；SAM1 實作／CPU 驗證完成，GPU Step 0／preflight 與正式訓練待另行授權**。P80 完成後才考慮 GPU；science gate 限真 P76 單 crop＋主 SAM 1024／minarea 1024／原 RGB／AMG＋outer-window matched D，side 256／16384 僅診斷。缺凍結數字判準不得 PASS／launch；仍須事前卡定案與訓練授權，不得擠占 P80 GPU。P80 結果出來後再決定 PCD 線去留或其他研究方向。
2. P74 S43／S44、P73 S43／S44 補 seed：未授權。P73 是否查大林漏判原因。
3. P71 是否另做 v2；P70 後續（停在此／context 隨機抖動立卡／另建大油團 held-out；P59 S43／S44；agy 兩項推論診斷未授權）。
4. P68 狀態待釐清（11-23 H-A S43 開訓、process 11-24 晚消失；卡 `.agents/decisions/20261123_P68_HRDA式與固定context尺度配對_事前設計.md`）。
5. P60 已完成待結案（11-20 EXIT=0，預登記 inconclusive；結果卡未寫）。P66 臺灣 GT 評分需授權。P67 執行無效，重跑需另立版本。P64 Stage 2 擱置。
6. HRDA UDA：P61 H-A 產物與 W&B 是否刪除待決；P62 中止；P63／UDA／HNM 未授權。GoM HNM 稽核結果（`_gom_hnm_audit_20261119/full/`）待看，未授權 mining／train。
7. P55 三折是否當對照；P53／P54 塌縮處理（不計／補 seed／查機制／改早停）；ctx 推論加速（test 改 AMP 須新卡＋VAL parity）；UDA（DACS＋MIC）、Stage 1 自動找框僅有方向共識；P57／P58 報告是否接著寫。

### 儲存與環境（規則正本 institution `30_maintenance.md` §8、現況檔 ①-5）
- 記錄與舊產物查新 NAS `/mnt/Oil_new_nas/alanyh`（索引 `README.md`；容器內唯讀）；舊 NAS 唯讀、**未刪**（要刪由使用者另說）；每日備份停用（主機 cron 是否移除未確認）；任何 NAS 上傳須使用者當次授權。
- 容器 image `oil_deeplab:v6`（舊容器 `oil_deeplab_v3_v5_old` 供回退）。
- 未搬（B 類）：P56、P58、P59、P60、P61、ctx k2k4、P44、`_alpha_beta_sweep` 等，P60／P61 結案後再搬。對照表 `/mnt/backup/alanyh/_migration_20261120_newnas/MIGRATION_20261120.tsv`。
- 12 個 best.pt 的 sha256 比對：使用者表示已跑 `04_check_key_models.sh`，輸出未經 agent 核對。

### Git
- vault HEAD e7770ac，工作樹含本次與其他 session 的未提交修改，未 add／commit／push。
- GT_expand：P76 凍結／launch commit ce2a628（已結案）；P74 凍結 commit 3b9e3b3（P73 凍結 747d1c4 在其下），僅本機未 push；另 `analysis/gom_size_balanced_3fold_v1_20261111/` 等舊未追蹤檔 commit 與否待使用者／原作者決定。
- institution 現況檔由主 harness 維護。

## Harness continuity

- **三方對等試行（2026-11-24 ～ 2026-12-24，使用者拍板）**：Claude Code × Codex × Antigravity（agy）三方為對等 primary harness；點子發想與重大決策走三方收斂（見 `.agents/consensus.md` v2.2-trial 與 `.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md`）；agy 端討論優先用 `gemini-4-neon-xhigh`，流量用完切 `claude-opus-5-5-high`。到期日 `2026-12-24` 由使用者決定轉正或回退。
- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-11-14（vault-manager 規則同步後）`PARITY AUDIT: PASS (agents=3 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
