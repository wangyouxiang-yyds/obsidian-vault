---
date: 2026-12-21
type: decision
tags: [native-context, cross-scale, bridge, three-way-consensus, prototype]
---

# NC 原解析度雙窗 Cross-Scale Bridge 工程設計

使用者指定獨立原型沿 NC 既有 HRDA 融合，在 1024×1024 大窗的 SPM 與 256×256 小窗的 Prithvi 之間加入 DITA／DAI。授權範圍為方法設計與原型實作。本次無訓練或資料變更。設計正本在 GT_expand 的 `analysis/bridge_dualscale_20261221/DESIGN.md`。

## 協商與停止原因

- 首輪獨立提案中，Claude 要釐清兩窗共享參數的範圍，Antigravity 要釐清兩窗座標與 PCD 配對，兩方均曾建議零初始化。
- 候選輪明定共享骨幹、位置插值與同外窗摘要使用範圍，補上精確貼回及 PCD 配對規則。採 P92 的 γ 初值，零 DAI 留作回歸驗收。Claude、Antigravity 各沿用原會話回覆 `ACCEPT / BLOCKING: []`，Codex 主持方同意，兩輪收斂。首輪疑點已在候選稿處理，無少數保留意見。此為可逆工程決議。

## 決議

- LR／HR 共用可微調的 Prithvi 與 V3+，Prithvi 原生位置編碼依兩窗各自插值至 64×64／16×16。LR 的 SPM 保留完整 21,504 個多尺度先驗 tokens。DITA 為 24 層各用一組獨立的 100 個摘要 tokens，跨層共用投影。HR 每層 block 後以對應摘要做一次 DAI，共 24 次，最後才執行 encoder norm。DITA 與 DAI 的逐通道 γ 依 P92 初始化為 0.15。
- DAI 不接收顯式小窗座標。offset 用於既有 stride-4 logit 網格的精確貼回與 HRDA 融合。摘要只在同一外窗的 HR 間重用。兩個外窗即使裁出同一全景座標的 HR，也要分別運算，不共用舊 HR logits 快取。
- PCD 的 source／target student det 各自配對同筆的 ctx 摘要。Student ctx 與 NC teacher 沿用原路徑，PCD 取 student 特徵時凍結 BN 統計並保留梯度。

## 驗收與殘餘風險

核對 P92 運算及反向梯度一致性、零 DAI 對 NC 的等價、24 層注入順序、跨外窗隔離、HR loss 到 SPM／DITA／DAI 的有限非零梯度，以及 PCD 配對和 BN 統計。另驗證 stride-4 遮罩與重疊平均、參數分組及 checkpoint 嚴格載入。原 NC runner 接入另案處理。精確定位、GPU 成本與學習效果待驗證。原型驗收結果另行回報。

## Harness 呼叫與用量

| 參與方 | Requested／actual model、effort | CLI 與會話 | Usage／cost |
| --- | --- | --- | --- |
| Codex 主持 | `gpt-6.3-astra`，effort 未驗證。往返 worker requested `gpt-6.2-sol`／medium，actual model 與 effort 未獨立驗證 | CLI 版本、會話 ID 未取 | Usage／cost 未取 |
| Claude Code | requested／actual `claude-opus-5`，requested high，actual effort 未驗證 | CLI 2.1.352，session `cb78dd7c-9ef9-4d42-9eab-f60cbcb96e07` | 首輪 1,816、續輪 1,166 output tokens，累計 USD 0.1402525 |
| Antigravity | requested `gemini-4-neon-xhigh`／xhigh，actual model 與 effort 未驗證 | CLI 1.6.1，conversation `a8b74ef6-32e3-4747-9b5d-62534f3fbbc1` | 最終回傳累計 52,416 input、20,930 output、73,346 total tokens，費用未提供 |

Antigravity 首次呼叫在 36 秒逾時、usage 為 0。同一 conversation ID 以 180 秒上限重試成功，候選輪沿用同一 ID，無模型降級。
