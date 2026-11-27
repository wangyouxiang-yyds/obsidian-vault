---
date: 2026-11-22
type: summary
tags: [oil-spill, gt-centric, context, supervised-segmentation]
validity: current
---

# GT-centric 取窗與 local/context 雙分支方向討論

**方向草案收斂，未凍結。** Claude Code 與 Codex 同意以單 seed 監督式小試評估這個組合。配置待本案採納，尚無實驗編號，訓練、模型前向及臺灣 GT 評分皆未授權。本輪完成的查核限 CPU 清單與快取索引幾何。

## 候選比較

- 固定 GoM TRAIN 165 景／VAL 30 景。兩組各新跑一次 S42，使用同一份 GT-centric 與補充背景的 local 窗清單，配對共同步數內的取樣順序及增強。沿用 ctx v6 的共享權重、融合頭、主 loss 與雙支輔助監督。**GT-K1** 將同一個 256×256 窗送入兩支。**GT-K2** 保留同一 local 窗，另讀同中心的 512×512 並縮為 256×256，將 context 特徵對齊到 local 範圍。兩組都輸出 local 256×256。
- 以固定的 GT 定位 3840×3840 GoM ROI 做滑窗拼接並按重建結果的 macro-3 OilIoU 選模。臺灣 24 景沿既有 3840 ROI 滑窗，定位仍來自 GT，分大林 2 景與其他 22 景作描述性外部評估。倍率、配比、門檻和 checkpoint 在臺灣評分前決定。
- 比較量為 GT-K2 減 GT-K1，涵蓋周圍影像、尺度縮放與對齊、context aux 監督的空間範圍及尺度變化。即使 local 無油，K2 的窗外區域仍可能有油標籤。這個對照只估計 v6 整包差異。P56 單支與既有 ROI 滑窗 K1/K2 可作歷史描述，現有兩組不足以拆解額外影像、aux 或取窗策略的交互作用。
- 候選配置為 P56 r15 S42，含 1,280 個含油窗、457 個 GT-centric 近油零油窗及 1,463 個隨機背景窗，local 油窗與背景窗比 1:1.5。此配置沿用另案 HNM 的工作預算。Claude 仍弱偏好 r10（1:1），理由是固定步數時有較高的 local 含油窗曝光，也接受 r15。比例尚未採納，無最佳比例主張。兩組執行前固定同一個比例。[[20261117_P56_GoM_GTcentric_全池隨機背景比例_事前設計]]
- 候選判準為 GoM VAL Δmacro-3 ≥ +0.05 **且** Δ深處油像素 recall ≥ +0.10 才列為值得補 seed。Δmacro-3 ≤ −0.05 列為 pilot 負向，其餘原則上不可判定。優先檢查執行完整性與塌縮，沒有合格深處分母時深處增益不可判定。深處 EDT 口徑、主次推論算子及判準需執行前凍結。單 seed 僅作探索。[[20261111_ROI固定倍率context_k2k4實驗設計]]

## 逐輪紀錄與主持裁決

- R1 盲提案為 `REVISE / BLOCKING=[2, 3, 6-A0] / MEDIUM`。Claude 主張以 K1 identity 控制雙支結構，釐清 aux 標籤範圍與歸因，先處理現有快取的覆蓋。Codex 將這三項寫入候選稿，並以實際 r15 清單和舊索引核對幾何。
- R2 同一 session 為 `ACCEPT / BLOCKING=[] / MEDIUM`。Claude 接受相同清單的 K1/K2 整包比較、以 GoM 選模及事前稽核為落地前提，撤回 K2 比 K1 多可學參數的說法、以臺灣分數替 K2 背書，以及任意重疊／座標類別比例門檻。r10 的弱偏好保留。
- Codex 主持方接受此方向。選 K2 首試的理由是它提供較小的窗外視野、較低的縮圖幅度及較小的資料讀取足跡。512 能帶入多少油區邊界，以及隨機背景窗外圈是否與中心提供相同訊號，都需實測，兩項都未用來裁決倍率或比例。方向收斂後結束本輪，資料讀取方案、標籤支持、比例和執行預算仍待確認。

## 執行前待驗

- r15 S42 的 3,200 個 local 座標全唯一，固定 1,737 個 GT-centric 窗全數在名冊內，場景皆屬 TRAIN。按既有索引計，1,463 個新增隨機背景窗中有 1,241 個的 K2 影像足跡超出原 ROI 快取範圍。這是索引幾何檢查，影像內容與讀取等價性尚待驗。
- 按實際窗名冊及 K2 足跡估算快取容量或 VRT 直讀成本。兩組固定同一讀取方案，核對全部讀取足跡和六波段等價性、原圖與 mask 對齊、同步增強、K1 identity 與 soft target 口徑。按含油、近油零油及隨機背景三類查 context-only 有效油像素、影像 invalid、raw 255 與邊界 padding，確認周邊 aux 監督可用。
- 核對來源場景、duplicate group、取得日期、VRT 血緣與跨切分空間重疊。比對深處 recall 的 EDT 來源、分母及景／元件集中度。GPU preflight、訓練和臺灣 GT 評分各依本案授權與排程辦理，P64 是獨立工作。

## 原始證據與用量

工作目錄 `/home/alanyh/oil_dataset/new/_gtcentric_ctx_discussion_20261122/`。完整候選步驟 1–6、逐輪整合、靜態查核與機器證據見 `PLAN_DRAFT.md`、`DECISION.md`、`list_geometry_audit.json`、`metadata.json`、`claude_r{1,2}_response.json` 及對應 prompt、回覆與 CLI 收據。

- Claude Code CLI 2.1.330，session `baf9d722-87c7-43bc-9520-453236cae06a`，requested／actual `claude-opus-5`、high，兩輪成功，無降級。Codex 主持方 runtime 依環境聲明為 `gpt-6.1-sol`，往返子代理要求 `gpt-6.2-sol`、high，實際模型與 effort 未驗證。協商前 Codex CLI 0.171.0 讀檔 probe 通過。Codex 用量與費用未提供。

| 輪次 | Input | Cache read | Cache write | Output | Thinking | Session 累計 USD |
|---|---:|---:|---:|---:|---:|---:|
| R1 | 10 | 123,128 | 44,679 | 19,528 | 8,922 | 0.996604 |
| R2 | 2 | 47,902 | 20,369 | 4,034 | 2,038 | 1.325105 |

兩輪用量取各自 `usage`，費用取 session 累計 `total_cost_usd`。R2 新增 USD 0.328501。
