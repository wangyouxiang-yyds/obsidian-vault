---
date: 2026-11-25
type: decision
tags: [oil-spill, hrda, gt-centric, sampling, tri-party-consensus]
validity: current
---

# GT-centric HRDA 路線 1b 的 LR 1024 窗定位（1b-M）三方共識

> **狀態**：**三方收斂（R4）**。本頁**不是凍結的九步驟實驗卡**，不構成階段 A 執行、GPU 或訓練授權。
> **主持方**：Claude Code。
> **前序決策**：[[20261124_GTcentric_HRDA設計方向與前置閘門_三方共識]]。

## 1. 議題

使用者（2026-11-25）想做 GT-centric 版 HRDA：以 GT 為中心擴成 1024×1024 LR 窗，再在窗內做 HR 滑窗；硬偏好不用隨機偏移。問題：LR 1024 窗怎麼放。候選：A 單一置中／B 固定多位置／C 在 P70 stride 256 網格中選完整包住油的窗／D 其他。起因是 AGY 草案 `/home/alanyh/oil_dataset/new/_gtcentric_hrda_1b_draft_20261125/PLAN_DRAFT.md`（寫於 P70 結果核對前）經 Claude 審查。

## 2. 關鍵背景事實

- P70 S42 已完成：GoM VAL30 macro-3 .3908，vs P59 +.0555，判 inconclusive；P70−K4 S42 +.018，已觸發 11-24 共識反證條件「P70 已追平或超越 K4 .3733」。
- 11-25 CPU 稽核（`_p70_hrda_slide_20261124/diag_attention_20261125/train_context_distinct.json`，commit 8b518b6）：油佔比 ≥.20 的不同 context，P70 只有 67 窗（4 景），到 best 每窗重複約 39 次；P59 約 758 個（非因果證據）。
- `rois_train.csv` 187 ROI 的 n_comp 中位 1、平均 3.2、最大 32（主持方查證）。

## 3. 逐輪演變

- **R0**（主持方於讀對手前鎖定）：Claude 選 C。讀到 67 窗稽核後自承 C 不增加多樣性、A 更少，改支持多位置。
- **R1 盲提案**：Codex 選 B（置中＋十字 ±256、只留完整包住、128 吸附、背景 (i) pair 層級等距）ACCEPT；agy 選 D（first-fit 合併 bbox≤512 群組、5 對角、>1024 stride 512、128 吸附、背景 (i)）ACCEPT。
- **R2 候選稿 v1**（群組＋9 位置 {−256,0,256}²、>1024 ceil 錨點、G1 要求 ≥2×P70）：
  - Codex REVISE：B1 去重＋keep 後群組油像素覆蓋檢查；B2 背景按有效 pair 累積選取＋曝光率容差。
  - agy REVISE：B1 {−256,0,256} 全為 256 倍數鎖在同一子格，且「(i) 對齊＋背景不放回」代數上使正例 pair 總數 ≤ P70，G1 2× 與 G3/G4 三角矛盾；B2 9 位置擠壓 G2/G4，改 5 對角；非阻擋：背景改 sha256 排序避免欄位混疊。
- **R3 候選稿 v2**（5 對角、>1024 stride 512、G1 降為 ≥1.0× 安全線、納入 Codex 兩項）：agy ACCEPT；Codex REVISE（G5 加「未歸屬油元件數=0」）。
- **R4 候選稿 v3**（加 G5d、sha256 鍵格式、G1 未過不事後放寬）：Codex ACCEPT（HIGH）、agy ACCEPT（HIGH）、Claude ACCEPT → 收斂。
- **停止原因**：R4 三方 STANCE ACCEPT、BLOCKING []。

## 4. 最終決議（候選稿 v3，路線 1b-M）

- **元件與群組**：8 連通油元件（raw mask==0）歸屬 CSV 順序第一個完整包住其 bbox 的 TRAIN ROI；ROI 內 P44 first-fit 合併成 bbox≤512 群組；單元件 >512 自成群組。
- **錨點**：群組 bbox≤1024 → bbox 中心置中 1024 窗；>1024 → bbox 上 stride 512 錨點（首尾貼齊，同 `starts()`）。
- **位置**：每錨點 5 個 {(0,0),(±256,±256)}；推回 ROI（0 padding、0 跨 ROI）→ 吸附 ROI 128 格 → 1024 內 oil_px==0 剔除 → 全清單去重；允許切邊。
- **HR**：每 LR 窗 7×7 stride 128，只留 P44 `train_windows.txt` 內者。模型／loss／增強／排程／推論／選模同 P70；S42；對照 P70 S42 不重跑；判定框架同 P70（Δmacro-3 ≥+.05 且 ex15RVM 大 bin ≥+.03 且中小 ≥−.03 值得補 seed；≤−.05 負向；其餘不可判定；collapse 先判）。
- **背景**：選項 (i) pair 層級。f_P70 = P70 1,297,773 pair 中所屬 LR 窗 1024 oil_px>0 的比例；背景候選 = P70 推論格中 1024 oil_px==0 且 ≥1 HR 在 keep 清單的 LR 窗，依 sha256(UTF-8 `f"{scene}|{lx}|{ly}"`，十進位無前導零) hexdigest 升冪排序，累加有效 pair 數至 f_1b 首次 ≤ f_P70；不放回、無隨機；容差 |f_1b−f_P70| ≤ .002；耗盡未達 = G4 失敗。
- **Estimand**：正例 LR 佈局由 ROI 256 推論格全窗改為 GT 群組錨定 5 對角位置（128 格；>1024 stride 512），背景依 P70 pair 層級含油分率對齊之整套取樣政策效應；連動揭露正例總 pair 數（≤P70）、1024 油佔比分布、HR 含油率、不同 LR 窗數／重複倍數、格密 128 vs 256。
- **階段 A 硬閘門**（數字於稽核前凍結）：
  - G1：≥.20 與 ≥.10 不同 LR 窗數各 ≥1.0×P70（67／149），另報新穎度、相鄰窗 IoU、pair 曝光重複倍數。
  - G2：油像素落 LR 16×16 中央 8×8 比例 ≤1.75×P70。
  - G3：單景佔正例 pair 最大比例 ≤2×P70。
  - G4：背景可在容差內對齊。
  - G5：(a) keep 100% 查表、m768 快取全涵蓋、0 跨 ROI、0 padding、清單建兩次 SHA 相同；(b) 正例總 pair ≤ P70；(c) 每群組油像素 100% 落在有 ≥1 有效 pair 的正例 LR 窗內，報 HR 覆蓋率；(d) 未歸屬油元件數 = 0。
  - 報告（非閘門）：16×16 att-mask 覆蓋 vs P70、位置坍縮率、尺寸三層曝光、每油像素覆蓋倍數、1024 油佔比分位數、RRC 前後涵蓋。
  - 任一失敗 → 不進訓練、不在本卡內改設計（另開新卡）、不放寬門檻。
- **排序**：只先做階段 A（需使用者授權）；GPU 先跑 1b-M S42 或 P70 補 seed 由使用者決定。

## 5. 殘餘風險與少數意見

- 1b-M 無法增加正例總曝光，只能重新分配；G1 只是安全線，通過不代表有效 LR 脈絡多樣性增加（Codex R4 RESTATE：新增窗可能高度重疊）。
- agy 預告：>1024 stride 512＋5 對角下 ≥.20 窗數可能貼近 67，未過即停損另卡。
- Codex 偏好 9 位置與 ceil 錨點（R2），在 R3 接受 5 對角與 stride 512（格密差異列入 estimand 揭露）。
- P70 本身單 seed inconclusive，1b-M 單 seed 對單 seed，+.05 門檻無雜訊參照；P70 已觸發 11-24 反證條件。
- **反證條件**：任一 G1–G5 失敗；或使用者決定優先 P70 補 seed／融合診斷。

## 6. Provenance

- 主持方 Claude Code CLI 2.1.332，model claude-opus-5-5（Opus 5.5），session bf90c254-2646-4a8a-ba97-f2e36b988090。
- Codex CLI 0.172.0（協商前 codex_probe PASS，wc -l=56），requested/actual gpt-6-sol，model_reasoning_effort high，danger-full-access＋唯讀指示，同 session 01a21065-6833-7b03-9c85-856920f6b2b5，R1→R4（REVISE 於 R2/R3）；tokens used（CLI 報累計）R1 81,630、R2 86,122、R3 89,651、R4 90,442；無降級。
- agy CLI 1.5.16，requested gemini-4-neon-xhigh effort xhigh（actual 未另行驗證，JSON 未回報模型名），同 conversation aae28209-d27a-44ee-bae6-ca6f6ae42236，四輪 status SUCCESS；duration 401/641/791/823 s；usage total_tokens 204,254／258,818／284,422／291,872（JSON 報值）；無切換至 Opus。
- 原始協商檔：`/home/alanyh/oil_dataset/new/_gtcentric_hrda_1b_draft_20261125/triparty_1bM_20261125/`（host_r0.md、r1–r4_prompt.md、codex_r1–r4.out、agy_r1–r4.json、route_1bM.html）。示意圖 artifact：https://claude.ai/artifact/6PjhyGc7cnfc8bjM6DKTzL（私人）。
- 試行觀察：收斂 4 輪；R1 三方選不同方案（C/B/D），R2→R3 由 agy 的代數約束觸發實質返工（G1 由 2× 降為安全線、9→5 位置），無工具失敗、無降級、無假收斂。
- institution 現況檔 ⓪0-34 已由主持方回寫本決議摘要。

## 後續（2026-11-25）

- 使用者認為 1b-M（±256 五位置、512 群組）偏離原意，改採簡單版 GT 置中（無抖動），立為 P71：[[20261125_P71_HRDA式GTcentric_LR窗置中_事前設計]]（FROZEN v1，repo commit 5bbb2a3）。
- 1b-M **未執行、未被實驗否定**；屬使用者未採用，非作廢。
- 若以 1b-M 閘門衡量 P71 清單：G1 不過（≥.20／≥.10 不同窗 22／34 vs P70 67／149），G2、G3 過。
