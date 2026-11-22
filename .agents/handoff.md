# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-11-22（LFMDA × ctx 臺灣 target 油格稽核結案。其餘條目沿用 P62-D4 完成後快照，其中 P60／HNM 稽核／備份接手時再核對。）
- **LFMDA × ctx 臺灣 target 油格稽核已結案。** 結果見 `wiki/experiments/20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果.md`。Stage 1 設計待定。
- **新 NAS 搬遷完成（2026-11-20～21，使用者在主機跑 `/mnt/backup/alanyh/_migration_20261120_newnas/` 00→03 腳本）**：舊 NAS（140.115.59.152，`/mnt/nas/50901_143`）現為唯讀，寫入須使用者向管理員申請；agent 任何 NAS 上傳須使用者當次明說授權。每日備份 cron 停用（`.backup_status` 失敗屬預期；cron 由使用者在主機移除，是否已移除未確認，故上方「備份 11-19 rc=23」一條不再追）。新 NAS 主機路徑 `/mnt/Oil_new_nas/alanyh`（10T，用量約 2.4T）：`oil_dataset/new/`（舊 NAS P5–P26＋本機 A 類 38 項，維持原目錄名）、`oil_dataset/JSON/`、`local_dataset_copy_20261120/`（資料集副本，本機保留）、`old_nas_alanyh_backup_snapshot/`（舊 NAS 每日備份快照）。本機 `W_new` A 類 38 項（`_p38`–`_p55`、`_p57`、`_euda_*`、`_lfmda_*`、`_hnm_runs`、`_dads_sam_runs`、`_probe_runs` 等）checksum PASS 後已於 11-21 00:52 刪除，舊路徑改查新 NAS 同名目錄；對照表 `/mnt/backup/alanyh/_migration_20261120_newnas/MIGRATION_20261120.tsv`（58 PASS；`oldnas_alanyh_backup` 1 FAIL 為 socket 檔誤判，檔數 66240=66240）。**未搬（B 類，P60/P61 執行期引用或進行中）**：P56、P58、P59、P60、P61、ctx k2k4、P44、`_alpha_beta_sweep` 等，P60/P61 結案後再搬。**容器已切換（11-21）**：`oil_deeplab_v3` 改用 image `oil_deeplab:v6`（GT_expand commits a635f78、1127747、7c2c3da、419daee、c72b3bb），舊容器保留為 `oil_deeplab_v3_v5_old` 供回退；驗收通過：GPU 可用、`/mnt/backup/oil_dataset/new` = 新 NAS `140.115.59.135:/volume1/Oil/alanyh/oil_dataset/new`（rw）、`/mnt/Oil_new_nas` 唯讀、容器內已無舊 NAS 掛載、Codex daemon running 0.171.0。取代先前「容器看不到新 NAS」與臨時掛載 `/mnt/nas/oil_new_nas` 待辦。v6 新增 rsync、sqlite3、jq、column、zip/unzip、LibreOffice Calc、Noto CJK、xlsxwriter、python-pptx。切換後舊 tmux 全部結束；P61 H-B 當時有 `HOLD.txt`，已於 11-21 由使用者授權啟動、後於 22:16 停止（見 P61 條）。舊 NAS 依使用者決定先不動、未刪，要刪時使用者另說。三組報告模型 12 個 best.pt 已確認在新 NAS 且檔案大小正確；**sha256 比對未確認**（本 session 未見主機 `04_check_key_models.sh` 輸出）。規則正本見 institution `30_maintenance.md` §8 與現況檔 ①-5。
- **P62-D4 老師 stride 檢查已完成（不訓練、未經 Codex 審查）**：使用者 11-22「跑看看stride檢查吧」；commit 888177c；11:40–11:51 EXIT=0。P59 固定模型改外層 stride 1024/512/256：precision .5263/.5846/.6419、IoU .4397/.4686/.4986、FP 648,829/494,167/381,688；判讀 overlap_matters_512_partial（R512 .505）；事後拆解 FP 減少 93.3% 來自 20210609 15RVM 單張，其他 29 張 precision .6717→.6922。不可寫單窗是 UDA 失敗主因；EMA 老師未驗證（P62 checkpoint 無老師權重）。結果卡 `wiki/experiments/20261122_P62-D4_老師stride檢查_結果.md`。**目前無實驗在跑；UDA、P63、HNM 皆未授權，待使用者決定是否暫停 UDA、改接 HNM。**
- **P62-D2 老師偽油錯誤類型（blob_dominant，僅描述）**：commit 45a8bdd；GoM VAL、P59 best τ .968：FP 距 GT ≤16 px 比例 .2479。D3 圖庫（commit 9549b98）`/home/alanyh/oil_dataset/new/_p62d3_false_blob_gallery_20261122/`；使用者裁決 11-22「那些可能就算是誤報了，根據GT的話」：依 GT 算誤報，不改 GT 與評估口徑，未逐塊確認真無油。結果卡 `wiki/experiments/20261122_P62-D2_老師偽油錯誤類型_blob_dominant_結果.md`。
- **P62-D1 BN／教師稽核**（commit 7f0e518）：重估 BN 面積比 All24 1.034（未宣稱 BN 是或不是主因）；教師 τ 偽油 precision .532。結果卡 `wiki/experiments/20261122_P62-D1_BN與教師偽標籤稽核_結果.md`。
- **P62-D0 CE source-only 診斷（不可判定）**：commit b12aad7，VE2 recall .3889；結果卡 `wiki/experiments/20261122_P62-D0_CE_source-only診斷_不可判定_結果.md`。
- **HRDA UDA 失敗診斷／P63 候選（Claude×Codex 協商，三輪、方向一致、尚未正式收斂、全部未授權）**：主因偽標籤回饋失穩（P61 H-A 偽油 .015→.318、P62 .0115→.0004），無實作 bug 證據；候選 v2 與 R3 兩項 BLOCKING 見 `.agents/decisions/20261122_HRDA_UDA失敗診斷與P63候選設計_Claude×Codex協商_未收斂.md`。**無 P63 凍結卡、無 launch 授權；P63 老師 detail/stride（Claude 建議 256/192、使用者提 512/256）待決。**
- **P62 H-B 已由使用者中止（未完成、未判定）**：使用者 2026-11-22「停掉吧」，07:49:01 SIGTERM（launch EXIT=143），GPU 與 lock 已釋放；停在 VE4 中途（約 step 15200），VE4 無驗證。未跑 decide／臺灣推論／評估，CARD §6 未判定（非 pilot_negative、非 collapse），無臺灣結果。GoM VAL macro3 VE1/2/3 = .1749/.0816/.1032，偽標籤油比例 .0115/.0010/.0004，呈往背景塌縮趨勢（推論，未驗證；本卡同改四項，不可歸因單一因子、不能說明 MIC 影響）。保留 `/home/alanyh/oil_dataset/new/_p62_hrda_uda_nomic_20261121/`（best.pt=VE1、last.pt=VE3、history.csv、log、W&B）。紀錄 `.agents/decisions/20261122_P62_使用者中止_保留產物_未判定.md`；事前卡 `20261121_P62_HRDA_UDA_HB無MIC設計.md`（commit 9b74bfb，未經 Codex 審查）。**下一版未授權**（CE＋Dice 或 Tversky、師生同跑、無 MIC 僅為提案）。
- **P61 v2 H-B 已由使用者停止（無結果）**：11-21 22:16 停止（SIGTERM，EXIT=143），VE4 驗證階段，僅完成 VE1–3，無臺灣結果；使用者認為非正規跑法（需師生同跑），本機 `_p61_hrda_uda_20261119/HB/`（4.8G）已刪；W&B y871wrjt 未刪；P61 H-A 產物與 W&B y871wrjt 是否刪除待使用者決定。VE5 停損規則作廢；
- **P61 v2 H-A DONE（pilot_negative，結論不變）**：v2（commit 638cde1，student 與 EMA teacher 由 P58 H-A best 暖啟動；v1 5fa776d VOID、W&B zj40rpwc 作廢）H-A 2026-11-20 10:48 開訓、VE21 早停、11-21 06:57 GEOM_DONE，best VE13，W&B hqtea6iq；CARD §6 判 pilot_negative（臺灣其他 22 張 oil IoU .006 vs P58 .278，目標域大面積誤報）；結果卡 `wiki/experiments/20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果.md`。W = `/home/alanyh/oil_dataset/new/_p61_hrda_uda_20261119/`；repo 卡 `analysis/p61_hrda_uda_20261119/CARD.md`。
- **P60 已完成、待結案**：ROI 背景來源 vs P56（3 seed）2026-11-20 04:38 EXIT=0，預登記判定 inconclusive；由另一 session 負責結案，結果卡尚未寫。事前卡 `.agents/decisions/20261119_P60_GoM固定GT_ROI限制背景來源_事前設計.md`；W 目錄 `/home/alanyh/oil_dataset/new/_p60_roi_bg_source_20261119`。
- **GoM HNM 背景評分稽核已完成（2026-11-19 20:23），結果待看**：範圍 `/home/alanyh/oil_dataset/new/_hnm_design_discussion_20261119/AUDIT_EXECUTION_SCOPE.md`，只做 TRAIN 背景評分／可行性稽核，不組學生清單、不訓練、不定 HNM 門檻；產物在 `/home/alanyh/oil_dataset/new/_gom_hnm_audit_20261119/full/`。HNM 配置方向（使用者已同意、執行卡未凍結）：`.agents/decisions/20261119_HNM_mixed與all_三組方向討論_未凍結.md`；未授權 mining／train／launch，無新編號或凍結 CARD。P57 關閉、P56／P58／P59 不動。
- 備份 2026-11-19 03:00 失敗 rc=23（已告知使用者；11-20 起每日備份停用，見上方新 NAS 條）。
- **P59 DONE**：H-B S42 11-19 20:12 EXIT=0，不可判定；結果卡 `wiki/experiments/20261119_P59_HRDA式監督多解析度H-B_不可判定_結果.md`。
- **P58 DONE**：H-A S42 11-19 02:36 EXIT=0，不可判定；結果卡 `wiki/experiments/20261119_P58_HRDA式監督多解析度_不可判定_結果.md`。
- **P56 pipeline 已完成**（11-18 17:33）；P57 STOPPED_BY_USER、配置已關閉（見 `.agents/decisions/20261118_P57_*`）。P56 凍結卡 `.agents/decisions/20261117_P56_GoM_GTcentric_全池隨機背景比例_事前設計.md`。
- **P55 seed 擴充已完成**（11-17 15:09 全部 EXIT=0）；結果卡 `wiki/experiments/20261117_P55_seed擴充_三折各3seed_描述性_結果.md`。
- **其他待使用者決定**：
  1. P55 三折（3 seed）是否當後續 GoM 方法的三折對照。
  2. P53／P54 塌縮處理（不計／補 seed／查機制／改早停或選模規則）；P54 是否補 seed。
  3. ctx 推論加速是否採用（test 改 AMP 屬 operator 變更，須寫進新卡；需 VAL parity 檢查）。
  4. UDA（DACS＋MIC 接 P44 trainer）提案、Stage 1 自動找框 pilot：只有方向共識；P61 為 HRDA UDA 實作。
  5. P57／P58 報告是否接著寫（P56 報告草稿：GT_expand `analysis/p56_gtcentric_bg_ratio_20261117/REPORT_DRAFT.md`）。
- **未認領改動**：GT_expand `analysis/gom_size_balanced_3fold_v1_20261111/` 仍未被 git 追蹤；commit 與否待使用者／原作者決定。
- **Git**：vault HEAD 1a07a33，工作樹含他人既有未提交修改，本次未 add／commit／push。institution 現況檔由主 harness 維護。

## Harness continuity

- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法、agy 停用狀態都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-11-14（vault-manager 規則同步後）`PARITY AUDIT: PASS (agents=3 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
