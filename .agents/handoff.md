# handoff.md — 工作階段交接檔（可覆寫快照）

用途：任一 harness 接手時（例如 Claude token 用盡、使用者跳到 Codex 繼續），讀本檔即可掌握目前在跑什麼、等誰決定、下一步是什麼。
更新紀律（2026-11-14 起）：本檔是**快照**。每次交接事件（process 啟動/結束、fold 完成、共識收斂、待授權事項變動）就**覆寫**「目前狀態」整節，不追加、不保留舊行；目標 < 10 KB（開場健康檢查門檻 20 KB）。永久紀錄寫 vault `log.md`，共識詳情寫 `.agents/decisions/`，研究結論寫 institution `research/oil_spill_project_status.md`。交接前檢查 STATUS_AS_OF 與訓練 log/最近事件的時間差，逾時標 STALE，不得宣稱最新。
同機接手：Claude Code 與 Codex 都在這台 Linux server 上，讀寫同一份 vault，接手不需要 commit/push。只有要讓 Windows 端的 vault checkout 看到最新狀態時才需要 commit + push。
歷史原文：2026-10-27 以前見 `.agents/handoff_archive_20261111.md`；2026-11-14 遷移前全文（含 54 條 STATUS_AS_OF 與共識紀錄）見 `.agents/handoff_history_20261114.md`。決議：`.agents/decisions/20261114_狀態檔拆分_現況快照與封存.md`。

## 目前狀態（每次覆寫本節）

- STATUS_AS_OF：2026-11-27 16:30 Asia/Taipei（vault-manager 依主對話交辦回寫）。**P73（H1-A-v3 S42 單 seed pilot）已結案**（08:14:40 啟動，16:19:54 `[P73] EXIT=0`，分類「值得考慮補 seed」，非方法支持）。**P72（H-A 512 滑窗三 seed）執行中**（16:22 由 tmux `p72_queue` 自動 launch；S42 訓練 16:23 起）。P71、P70 補 seed 皆已結案。
- 本快照 11-26 精簡過；已結案細項見 `log.md` 與各結果卡。W 根目錄 `/home/alanyh/oil_dataset/new/`。

### 進行中
- **P72（institution 現況檔 0-38）**：HRDA H-A（context 512→256＋detail 256）沿用 P70 滑窗取樣，S42/S43/S44 三 seed vs P70 H-B 1024 三 seed；由 P70 fork 只改幾何常數。**FROZEN v1，commit 7a12544**；卡 `wiki/experiments/20261126_P72_HRDA_HA512滑窗三seed_vs_P70_事前設計.md`，repo `analysis/p72_hrda_ha_slide_20261126/CARD.md`。**執行中**：2026-11-27 16:22 tmux `p72_queue` 在 P73 `complete.json` 後自動 launch（launch 收據 commit 747d1c4eda4f、pid 491473；gpu_preflight PASS 16:22:37、smoke PASS 16:23:19；S42 訓練 16:23 起約 5.9 it/s、12.9 GiB；預估每 seed 約 5–9 h），流程 preflight→smoke→S42/S43/S44→decide→臺灣→報表；log W `_p72_hrda_ha_slide_20261126/launch.log`，完成標記 `[P72] EXIT=0`。使用者 11-26 拍板：平手（no_decisive_difference）工程預設選 512（卡片已註明 GoM VAL 無法檢驗未見大油團、不得據此關掉 1024）；launch 預先授權只限這三個 seed，任一閘門失敗即停、不重跑不補 seed。限制：整包比較不可宣稱純 context 因子；P70 S43/S44 已讀過，盲性不成立。
- **注意事項**：P72 decide 前勿把 P70 S42–S44、P58 S42 的 best.pt 搬去 NAS；P72 執行期間 GT_expand HEAD 不再受 P73 launch guard 限制，但 P72 自己的凍結 commit 7a12544 相關檔勿動。

### 剛結案
- **P73 結案（S42 單 seed）**：品質在容忍內（Δ256 +.008、Δ128 −.006）、臺灣 24 景推論成本 H1/K4 = .529，分類「值得考慮補 seed」，不是方法支持；臺灣（描述）大林 .105、其他 22 張 .234。`wiki/experiments/20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_結果.md`；W `_h1_a_v3_s42_20261126/`。
- **P71 結案**：S42 單 seed pilot_negative（VAL macro-3 .337 vs P70 S42 .391）；補 S43／S44 判 **inconclusive**（平均 Δmacro-3 −.011；三 seed .354±.016 vs P70 .379±.016；不可歸因置中本身）。`wiki/experiments/20261127_P71補seed_S43_S44_inconclusive_結果.md`（母卡 `wiki/experiments/20261126_P71_GTcentric_LR窗置中_pilot負向_結果.md`）；W `_p71_gtcentric_hrda_20261125/`（補 seed 在 `seedext/`）。
- **P70 S42 與補 seed S43／S44 皆 inconclusive**：`wiki/experiments/20261125_P70補seed_S43_S44_事前設計.md` §8；母卡 `wiki/experiments/20261124_P70_HRDA式滑窗取樣_事前設計.md`（§7 大林診斷只在 S42 做過）。

### 待使用者決定／授權
1. P71 是否另做 v2（去近重複窗／LR 尺寸）。1b-M 使用者未採用（不再待辦，除非另說）。
2. P70 後續：停在此／context 隨機抖動立卡／另建能檢驗大油團的 held-out；是否補 P59 S43／S44；agy 兩項推論診斷（P59 油／背 attention 分開、attention=0 的 macro-3）未授權。
3. **P73 S43／S44 未授權，待使用者決定**（是否補 seed、是否查大林漏判原因；結果卡 `wiki/experiments/20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_結果.md`）。
4. **P68 狀態待開它的 session 釐清**：11-23 21:03 H-A S43 開訓（launcher commit 56c1b2e），process 11-24 晚即不存在；本檔不判斷結果。卡 `.agents/decisions/20261123_P68_HRDA式與固定context尺度配對_事前設計.md`；紀錄 `_p68_hrda_scale_seedext_20261123/launch.log`。
5. **P60 已完成、待結案**（11-20 04:38 EXIT=0，預登記 inconclusive；由另一 session 負責，結果卡尚未寫）：`.agents/decisions/20261119_P60_GoM固定GT_ROI限制背景來源_事前設計.md`；W `_p60_roi_bg_source_20261119/`。
6. **P66** 臺灣 GT 評分需另行授權（`wiki/experiments/20261123_P66_GTcentric_K4低於歷史容忍_結果.md`）。
7. **P67 執行無效**（使用者停止；塌縮根因未確認），重跑／修正需另立版本並授權（`wiki/experiments/20261123_P67_LFMDA_自然比例_Stage1_事前設計.md`）。
8. **P64 Stage 2** 卡 DRAFT 擱置未跑（Stage 1 已評分：K2 不可判定、K4 pilot 負向）。
9. **HRDA UDA**：P61 v2 H-A pilot 負向、H-B 停止（P61 H-A 產物與 W&B y871wrjt 是否刪除待決）；P62 中止未判定（產物保留）；P62-D0～D4 已記卡；P63／UDA／HNM 未授權（`.agents/decisions/20261122_HRDA_UDA失敗診斷與P63候選設計_Claude×Codex協商_未收斂.md`）。
10. **GoM HNM 背景評分稽核**（11-19 完成）結果待看：`_gom_hnm_audit_20261119/full/`；配置方向未凍結（`.agents/decisions/20261119_HNM_mixed與all_三組方向討論_未凍結.md`）；未授權 mining／train。
11. P55 三折（3 seed）是否當後續 GoM 方法的三折對照。
12. P53／P54 塌縮處理（不計／補 seed／查機制／改早停或選模）；P54 是否補 seed。
13. ctx 推論加速（test 改 AMP 屬 operator 變更，須寫進新卡＋VAL parity）。
14. UDA（DACS＋MIC 接 P44 trainer）、Stage 1 自動找框 pilot：只有方向共識。
15. P57／P58 報告是否接著寫（P56 草稿：GT_expand `analysis/p56_gtcentric_bg_ratio_20261117/REPORT_DRAFT.md`）。

### 儲存與環境（規則正本 institution `30_maintenance.md` §8、現況檔 ①-5）
- 記錄與舊產物查新 NAS `/mnt/Oil_new_nas/alanyh`（索引 `README.md`；容器內唯讀）；舊 NAS 唯讀、**未刪**（要刪由使用者另說）；每日備份停用（主機 cron 是否移除未確認）；任何 NAS 上傳須使用者當次授權。
- 容器 image `oil_deeplab:v6`（舊容器 `oil_deeplab_v3_v5_old` 供回退）。
- 未搬（B 類）：P56、P58、P59、P60、P61、ctx k2k4、P44、`_alpha_beta_sweep` 等，P60／P61 結案後再搬。對照表 `/mnt/backup/alanyh/_migration_20261120_newnas/MIGRATION_20261120.tsv`。
- 12 個 best.pt 的 sha256 比對：使用者表示已跑 `04_check_key_models.sh`，輸出未經 agent 核對。

### Git
- vault HEAD 49698ef，工作樹含多個 session 的未提交修改，未 add／commit／push。
- GT_expand：P73 凍結 commit 747d1c4，其後 d104b2a（收進 AGENTS.md／CLAUDE.md agy 復用、experiment_excel／wandb_logging／universal_excel 11-18 修改，使用者同意），僅本機未 push；`analysis/gom_size_balanced_3fold_v1_20261111/` 未追蹤，commit 與否待使用者／原作者決定。
- institution 現況檔由主 harness 維護。

## Harness continuity

- **三方對等試行（2026-11-24 ～ 2026-12-24，使用者拍板）**：Claude Code × Codex × Antigravity（agy）三方為對等 primary harness；點子發想與重大決策走三方收斂（見 `.agents/consensus.md` v2.2-trial 與 `.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md`）；agy 端討論優先用 `gemini-4-neon-xhigh`，流量用完切 `claude-opus-5-5-high`。到期日 `2026-12-24` 由使用者決定轉正或回退。
- 程序正本：institution `40_harness_continuity.md`（接手順序、權限邊界、`--add-dir` 呼叫法都在那裡，本檔不重抄）。
- 最近一次 parity audit：2026-11-14（vault-manager 規則同步後）`PARITY AUDIT: PASS (agents=3 skills=4 projects=2)`；NOTE＝0422 專案層 `.codex/config.toml` 為 inert orphan（Codex 不讀），處置仍 open。
- Codex 協商呼叫式（2026-11-13 起 `danger-full-access`＋唯讀指示）與模型：見 institution `10_model_dispatch.md` §2。
