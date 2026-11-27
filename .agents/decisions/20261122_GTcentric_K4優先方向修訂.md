---
date: 2026-11-22
type: summary
tags: [oil-spill, gt-centric, context, supervised-segmentation]
validity: current
---

# GT-centric 取窗與 K4 優先方向修訂

使用者指示「先幫我弄k4的方法好了，擴大一點或許會比較有用」。首試改為 **GT-K1 對 GT-K4，各新跑一次 S42**。倍率方向已定，草案未凍結，訓練、模型前向及臺灣 GT 評分未授權。原先 K1／K2 的兩輪討論見 [[20261122_GTcentric_local_context雙分支方向討論]]。

## 比較與判讀

- 兩組配對同一份 GT-centric local 256×256 清單與補充背景、GoM TRAIN 165／VAL 30 切分及共同更新步數的樣本和增強串流。K1 的兩支讀同一窗。K4 另讀同中心的 1024×1024 影像，local 四邊各多 384 原圖像素。依有效像素以 4×4 面積平均縮至 256×256，再把 context 特徵對齊到 local。兩組各輸出 local 256×256。
- Δ＝GT-K4 減 GT-K1，估計 v6 整包差異，涵蓋新增視野、縮放與對齊，以及完整 context aux 的 soft 標籤監督範圍。較大視野可能帶入油區邊界，也可能因降採樣淡化小油斑。這對組別可測整包增益，K2 與 K4 的相對表現仍未知。
- 背景配置候選沿用 P56 r15 S42，即 1,280 個含油窗、457 個近油零油窗、1,463 個隨機背景窗，local 油窗與背景窗比 1:1.5。r10 的 1:1 為替代候選。比例待採納，兩組於凍結前固定同一份清單。
- GoM VAL 沿固定 GT 定位的 3840×3840 ROI 滑窗與 macro-3 OilIoU 選模。單 seed 候選判準為 Δmacro-3 ≥ +.05 且 Δ深處油像素 recall ≥ +.10 才列為值得補 seed，Δmacro-3 ≤ −.05 列為該次 pilot 負向，優先處理塌縮與空分母。深處口徑與規則未凍結。報大小分層與排除 20210609 15RVM 的敏感度。臺灣沿 3840 ROI，只在本案授權後作外部描述。

## 實作前稽核與範圍

r15 靜態索引比對顯示，舊快取未覆蓋 1,263／1,463 個新增隨機背景窗的裁邊後 K4 足跡，固定 1,737 個 GT-centric 窗皆在舊快取範圍。實作前按新清單估算快取或 VRT 直讀量，核對全窗覆蓋、六波段 VRT／快取讀取等價性、影像及 mask 幾何、同步增強、跨切分來源與足跡、實際讀取吞吐，並完成另行授權的模型 preflight。兩組採同一資料讀取策略，完成憑證逐項核對產物。

按固定含油、近油零油、隨機背景三類分列 context-only 油標籤、有效像素比例與 aux ignore，區分 raw 255、影像 invalid 與 padding。Claude 提出的「457 近油零油窗在 K4 下幾乎必然 context 含油」是待量測假說。當新增範圍的標註支持有疑義時，先釐清資料與 aux 監督政策。本輪完成範圍為讀碼及既有靜態證據核對。

## 協商收據

Claude CLI 2.1.330 續接同一 session `baf9d722-87c7-43bc-9520-453236cae06a`，requested／actual `claude-opus-5`、high，無降級。第三輪 `ACCEPT / BLOCKING=[] / MEDIUM`，Codex 主持方接受方向。原兩輪聚焦 K2，此輪針對使用者改選 K4 短審，納入較大降採樣、aux ignore、分層敏感度、新資料路徑吞吐及逐產物驗證。比例、門檻、資料路徑及工程驗收待完成。

Codex 主線 runtime 依環境聲明為 `gpt-6.1-sol`，effort 未驗。往返子代理要求 `gpt-6.2-sol`、high，實際模型及 effort 未驗。Claude R3 使用量為 input 2、cache read 68,271、cache write 5,512、output 2,639、thinking 987。Session 累計 USD 1.4803455，R3 新增 USD 0.1552405。Codex 費用未提供。

來源目錄 `/home/alanyh/oil_dataset/new/_gtcentric_ctx_discussion_20261122/`。草案 1–6 見 `PLAN_K4_DRAFT.md`。審查原文與證據見 `claude_r3_prompt.txt`、`claude_r3_result.md`、`claude_r3_response.json`、`metadata_k4.json` 及 `list_geometry_audit.json`。
