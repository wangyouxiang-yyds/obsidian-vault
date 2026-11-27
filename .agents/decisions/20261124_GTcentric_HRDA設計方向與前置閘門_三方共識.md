---
date: 2026-11-24
type: decision
tags: [oil-spill, hrda, gt-centric, sampling, tri-party-consensus]
validity: current
---

# GT-centric HRDA 設計方向與前置閘門（三方共識）

> **狀態**：**三方收斂（設計方向與前置閘門）**。本頁**不是凍結的九步驟實驗卡**，亦不構成任何 GPU 推論診斷或訓練之 launch 授權。
> **主持方**：Antigravity（agy，Gemini 4 Neon XHigh，`conversation_id: 90336e82-4bf8-422a-a3ea-2d9581211794`）。
> **Break-glass 寫入紀錄**：本檔與對應 `log.md`／`index.md` 條目由 Antigravity 依 `consensus.md` 第 9 條與 `30_maintenance.md` §1 記錄原因直接寫入（agy 端尚無 parity-audited `obsidian-vault-manager` adapter；僅新增本共識紀錄，未改動任何既有實驗卡、程式碼或資料）。

## 1. 議題與背景

使用者於 2026-11-24 啟動 P70（HRDA 式 H-B：LR 1024→256＋HR 256，在 3840 ROI 內採 LR stride 256 × HR stride 128 全滑窗，不採隨機偏移）後提問：「若想使用 GT-centric 的方式來做 HRDA，可以怎麼做？」

核心背景約束（已核對程式碼與既有實驗）：
- HRDA 實作（`analysis/p70_hrda_slide_20261124/hrda_common.py:95-112, 150-159, 314-419`）：訓練時 `att = att * mask` 僅在 detail 所在 `4×4` LR 格開啟（1/16 面積），推論時 `16×16` 全格 unmasked 融合；loss 為 `0.9 * SoftTversky(fused, 1024) + 0.1 * SoftTversky(hr, 256)`。
- 歷史教訓：P66（原 1,737 GT-centric 窗、0 新增背景 × K4）GoM VAL30 macro-3 `0.1306` vs 自然比例 K4 `0.3733`（Precision `0.1500`、FP 434 萬、pred/GT `5.155`、零油窗 FP 率 `20.8%`）；P65 稽核顯示 457 張局部零油窗中 368 張（80.5%）的 1024 外圈仍含有效油像素、250/1,737 窗需出界 padding、有效 1024 像素中 raw255 映背景佔 `88.009%`；P57（GT 1,280＋全 ROI 背景 149,104，約 1:116.5）兩已啟動 seed 塌縮關閉；P58/P59 訓練中 crop 內 attention 均值由 0.32/0.25 降至 0.09/0.11。

## 2. 逐輪候選稿演變與 BLOCKING 變化

| 回合 | 參與與立場 | BLOCKING 變化 | 實質返工與關鍵修正 |
|---|---|---|---|
| R0（Host 盲寫） | Antigravity（Neon XHigh）先獨立擬定初始三路線並鎖定於 scratch | — | 提出 LR-centric 1024、HR-centric 展開、推論格 GT 篩選三案，強調 1024 層級全零油背景控制與融合瓶頸風險。 |
| R1（盲提案） | Claude `REVISE`（8 項）；Codex `REVISE`（3 項） | 合計 **11 項**（Claude B1–B8、Codex B1–B3） | Claude 獨立點出 `16×16` attention 覆蓋偏斜、128 格吸附、0.1 HR 檢定力、raw255 混淆與出界放棄置中；Codex 獨立點出 ROI 推論格對齊、控管 1–16× 隱性重複權重、RRC(p=0.5) 後吸附 64 格涵蓋率揭露與整套抽樣政策 estimand。 |
| R2（候選稿 v1） | Claude `REVISE`（2 項）；Codex `REVISE`（2 項） | 11 項歸零，新增 **3 項窄修正**（Claude-B9 與 Codex-B1 重合、Claude-B10、Codex-B2） | 兩方獨立抓出 `7×7` 展開非 `16×16` 均勻覆蓋（1D `[1,1,2,…,2,1,1]` → 邊角 4× 結構性貧瘠，P70 本身即有）；Claude 要求背景比例採事前二選一規則禁止看完稽核再挑比例；Codex 要求把 VAL 依 GT 選 detail 明標為探索性 oracle 診斷並移除其硬否決閘門、限縮 `att=0` 因果解讀並揭露 VAL30 重複使用。 |
| R3（候選稿 v2） | Antigravity `ACCEPT`；Claude `ACCEPT`；Codex `ACCEPT` | **`[]`（全清）**，三方皆 `CONFIDENCE: HIGH` | 候選稿 v2 指出路線 1a 同池取樣故僅適用選項 (ii)（雙因子綑綁），1b/2a/2b 可選選項 (i)（鎖同 P70 含油分率做單因子歸因）；覆蓋閘門改相對 P70（含 P44 keep 規則）直方圖；補入 patience 8 早停後實際曝光重報與 OS 64 vs OS 16 跨模型口徑區隔。 |

**停止原因**：第 3 回合三方皆達 `STANCE: ACCEPT`、`BLOCKING: []`、`CONFIDENCE: HIGH`，且 `RESTATE` 均準確複述他方最強論點與處置方式。

## 3. 最終決議（候選稿 v2 摘要）

### 3.1 總原則與四條不可踩紅線
- 先將 GT-centric HRDA 定義為**訓練取樣政策變更**，沿用 P70（H-B：LR 1024→256、HR 256）模型、loss 與 GoM VAL30 / 臺灣 24 之 3840 ROI 推論算子。
- 四條紅線：① 不可拿原 1,737 窗（0 新增背景）直訓 HRDA（防重演 P66 誤報崩盤）；② 不可固定 `ox=oy=384` 置中訓練（會使 `att_head` 外圍 15/16 格零梯度，造成訓練／推論 attention 覆蓋落差與高誤報風險；註：必然產生 FP 仍屬待驗證機制）；③ 不可倒進全量 149k ROI 背景（防重演 P57 1:116.5 塌縮）；④ 嚴守已否定路線（禁 P7 逐景配額、禁 P45/RCS 每 batch 固定含油窗數、禁以臺灣分數反推設計）。

### 3.2 三種具體可行設計路線
1. **路線一（優先評估）：LR 層級 GT 篩選／錨定 ＋ 內部 HR 128 格 7×7 滑窗 ＋ 受控「全 1024 零油」純背景 LR 窗**
   - **1a（推論格 GT 篩選版 — 最務實工程起點）**：在 P70 的 26,693 個 ROI LR 1024 窗上，依整張 1024 有效油像素二分「含油 LR」與「全 1024 零油純背景 LR」；保留含油 LR，並依**事前預登記之固定比例（選項 ii，不看稽核分佈回調）**均勻抽純背景 LR；每個選中 LR 展開內部步距 128 的 `7×7` 合法 HR（保留局部零油 HR，保證 `16×16` 全格非零覆蓋，邊角具與 P70 相同之結構性 4× 貧瘠）。0 跨 ROI、0 新增 padding、100% 重用 P59/P70 margin-768 快取。*Estimand 為雙因子綑綁政策（LR 篩選＋背景曝光），不可拆開歸因*。
   - **1b（油區置中 1024 GT-expand 變體）**：以 1024 尺度對 8-連通油區置中／鋪位生成正例 LR＋內部 7×7 HR＋純背景 1024 LR。硬約束：不新增出界 padding、不跨出 ROI（無法置中即放棄置中並報退化率）。事前背景比例可擇 **選項 (i) 鎖定對齊 P70 LR 含油曝光分率（單因子歸因幾何）** 或 **選項 (ii) 預登記固定比例（雙因子綑綁）**。
2. **路線二（HR 細節層級介入）：HR 256 錨定至 ROI 128 推論格 ＋ 受控 LR 配對或混合抽樣**
   - **2a（HR 錨點受控配 LR 版）**：油區 bbox 產出 HR 256 錨點吸附至 ROI 128 格（對齊 29×29 快取；不跨 ROI、不新增 padding，出界即放棄置中並報退化率），限定每錨點配對的步距 256 LR 數以消除 1–16× 偏權，背景由同推論格「全 1024 零油」pair 依事前規則（選項 i 或 ii）抽取。
   - **2b（P70 LR 不動、含油 LR 內混合 detail 偏移版）**：外層 LR 沿用 P70，含油 LR 內 detail offset 採 `p=0.5` GT-anchored（128 格）／ `p=0.5` 128 格均勻混合；零油 LR 維持原抽法（LR 含油分率天然對齊 P70，屬選項 i）。
   - **檢定力警示**：路線二（尤其 2b）主要僅動到 0.1 權重 HR loss 與 1/16 面積融合區，立卡前須明確評估可偵測效應量與單 seed 檢定力風險。
3. **路線三（僅列備選、非首推）**：完整 P70 窗池之資料集層級靜態重加權；若未來啟用，九步驟卡第 3 步必須明文論證與已否定 P7／P45 的結構性差異。
- **RRC 共通揭露**：若沿用 `RRC(p=0.5)`，增強後 `moved_offset` 仍吸附到 64 格並可能微幅裁切原 GT 窗，稽核須同時揭露增強前／後實際錨點涵蓋率與偏移直方圖。

### 3.3 前置零訓練閘門與推論診斷（先不開訓）
- **階段 A（零訓練 CPU 稽核，不需 GPU）**：
  1. `16×16` attention-mask 相對覆蓋直方圖（硬閘門）：與 P70（同 P44 keep 規則）比較；出現零覆蓋格或任一格歸一化覆蓋率低於相對 P70 之預登記下限即否決（不以絕對均勻性否決）。
  2. 雙層級（1024 LR / 256 HR）分佈與可行性安全閘門：在事前已鎖定選項 (i)/(ii) 前提下，檢查純背景供給充足、非近似 null、非 P66/P57 極端（不據此回頭挑比例），並報重複權重與名目整輪曝光。
  3. ROI 邊界（0 跨 ROI／0 新增 padding）、放棄置中退化率、margin-768 快取覆蓋與 RRC 前／後涵蓋率稽核。
- **階段 B（等 P70 完成＋另行授權 GPU 後，既有 checkpoint 探索性推論診斷）**：
  1. 取得 P70 完整讀數作為對照基準。
  2. 用 P59/P70 checkpoint 跑三項探索性診斷：① `att=0` 純 LR（僅量測既有融合中 HR 的淨貢獻；OS 64 上採樣不與 ctx K4 OS 16 直接同口徑比較）；② 含油格 vs 背景格分開計算 attention 均值；③ 探索性 oracle 敏感度分析（VAL 依 GT 選 detail vs 完整 7×7，非真實推論算子、非訓練效應上限、不作硬否決閘門）。
  3. 揭露 GoM VAL30 重複使用：若依 VAL30 診斷選路線再以同 VAL30 判單 seed pilot，結論須明標探索性。

### 3.4 最小受控實驗藍圖（待閘門通過後另立九步驟卡凍結並請求授權）
- P70（對照）vs 單一 GT-centric 抽樣臂（單 seed S42 pilot）；同 split、seed、排程（batch 16、4,000 steps/VE、max 40 VE、patience 8）、模型／loss／增強／推論與選模算子。
- Estimand 明定選項 (i) 單因子幾何歸因或選項 (ii) 雙因子綑綁政策，並明示 0.9 fused loss 壓在 88.009% raw255 映背景（現行標註 convention）之邊界；不可用 P66 `0.1306` 作 HRDA 預期值。
- 事前凍結 GoM VAL30 macro-3 數字門檻（如沿用 `Δ ≥ +.05` 及三 bin 保護）；副指標含完整九項、pred/GT、VAL 零油窗 FP 率（P66 `20.8%` 警示線）、油／背分格 att 均值；結案後按實際 `best VE` 與執行步數重報曝光。臺灣 24 景（大林 2／其他 22）僅作外部描述。

## 4. 殘餘風險、少數意見與反證條件

- **殘餘風險**：
  1. 路線 1a 屬雙因子綑綁，負向結果不可歸因；若需幾何歸因，後手為 1b／2b 走選項 (i)。
  2. 選項 (ii) 的 1024 層級固定比例缺乏經驗錨（P56/P60 的 1:1–1:1.5 為單尺度 256，無法直接外推）。
  3. 若 HRDA 核心瓶頸在融合（15/16 純 LR 稀釋＋att 衰減）而非取樣，三條路線皆屬治標。
  4. 固定置中造成訓練／推論 attention 覆蓋落差屬結構事實，但「必然產生 FP」仍為待驗證機制（Codex R3 精確限縮）。
  5. 單 seed pilot ＋ VAL30 非盲選路線僅具探索性篩選力；88.009% raw255 標註邊界仍存在。
- **反證條件**：階段 A 出現零覆蓋／供給不足／1a 與 P70 分佈近乎相同（近 null）；P70 已追平或超越 K4 `0.3733` 或比 P59 更差（指向架構瓶頸）；`att=0` 顯示 HR 淨貢獻近零；任一路線須靠出界 padding 或跨 ROI 才可行；或後續凍結之 GoM 判準呈明確負向。

## 5. 跨 Harness 協商 Provenance 與試行觀察

- **試行觀察（v2.2-trial 首案實測）**：收斂輪數 3 輪；首輪三方於介入層級（LR vs HR）、背景規則與診斷定位有實質分歧，R2→R3 確實觸發實質返工（修正 `7×7` 4× 邊角貧瘠數學陳述、補背景比例事前決策規則、將 oracle 診斷移出硬閘門並限縮 `att=0` 跨模型口徑），未出現工具失敗、模型降級或假收斂。
- **主持方（Antigravity / agy）**：Gemini 4 Neon (XHigh)（`gemini-4-neon-xhigh`，effort `xhigh`，對話 `90336e82-4bf8-422a-a3ea-2d9581211794`；R0 獨立構想先於對手呼叫寫入 scratch）。無降級／無切換。
- **對手一（Claude Code）**：CLI `2.1.331`；requested/actual `claude-opus-5`（`effort: high`）；同 session `0c472e9f-ed31-456d-b0b0-5654b5de49c5` 三輪（R1 `REVISE` → R2 `REVISE` → R3 `ACCEPT`，`BLOCKING: []`，`HIGH`）；無降級。
  - R1：input 6、cache_create 37,414、cache_read 89,969、output 7,223（thinking 4,401）、reported cost `$0.5997295`
  - R2：input 2、cache_create 14,308、cache_read 46,863、output 5,011（thinking 3,308）、cumulative cost `$0.891526`
  - R3：input 2、cache_create 13,278、cache_read 61,171、output 3,365（thinking 1,463）、cumulative cost `$1.1390265`
- **對手二（Codex）**：CLI `0.172.0`（協商前 `codex_probe.py` PASS，`wc -l=56`）；requested/actual `gpt-6-sol`（`model_reasoning_effort="high"`，`danger-full-access`＋唯讀指令）；同 session `01a20dea-54af-7492-b724-67ddc1b86d74` 三輪（R1 `REVISE` → R2 `REVISE` → R3 `ACCEPT`，`BLOCKING: []`，`HIGH`）；無降級。
  - 逐輪回報 tokens（session 累計）：R1 `65,037`、R2 `74,091`、R3 `83,031`（CLI 未報美元成本）。
- **原始協商檔（Antigravity scratch）**：`/root/.gemini/antigravity-cli/brain/90336e82-4bf8-422a-a3ea-2d9581211794/scratch/triparty_gt_hrda/{host_r0_initial_idea,r1_blind_prompt,claude_r1_response,codex_r1_response,r2_candidate_prompt,claude_r2_response,codex_r2_response,r3_candidate_prompt,claude_r3_response,codex_r3_response}.md`。
