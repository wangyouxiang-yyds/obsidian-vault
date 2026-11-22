---
type: concept
tags: [scale-adaptive, global-local, dynamic-routing, reinforcement-learning, semantic-segmentation, Prithvi]
related: [Liu2023_GeoAgent_尺度自適應分割, Szwarcman2026_PrithviEO2, 20260731_ASPP_rate適配實驗, GT_expand_pipeline]
---

# 尺度自適應 Global–Local 分割

## 一句話定義

同時以原解析度 local patch 保存邊界細節、以較大範圍的低解析度 context patch補足 patch 外空間資訊，並以固定、監督式或 RL router 為每個位置決定最適觀察尺度。

## 為什麼 ASPP 還不夠

ASPP、FPN、self-attention 可以擴張或聚合輸入 patch 內的 receptive field，卻不能看到 patch 邊界外沒有被讀進來的像素。Global–local 方法改變的是輸入資料範圍：local branch 看細節，context branch 真正讀取更大的地面 footprint。

這與 [[20260731_ASPP_rate適配實驗]] 的結論互補。該實驗顯示大型 diffuse 油膜受益於大 receptive field，但現行 ASPP 仍受限於 256×256 patch；global–local branch 是在此基礎上新增 patch 外資訊，不代表應縮小或移除 ASPP。

## GeoAgent 的原始機制

[[Liu2023_GeoAgent_尺度自適應分割]] 將一張完整影像視為 episode，每個 sliding-window patch 是 timestep：

- state：global thumbnail + 目前 patch 的 position mask。
- action：選擇 context 倍率；`1×` 為 local-only，較大倍率讀取較大區域並縮回固定尺寸。
- segmentation：local/context 共享同一網路權重；context feature 依地理位置裁出 local footprint，再與 local feature 融合。
- reward：所選尺度相對 local-only 的 `mIoU+mF1` 改善，整景完成後再給 whole-map improvement。
- optimization：先 random-scale 預訓練 segmentation network，再訓練 Scale Control Agent，最後交替 joint fine-tuning。

RL 的作用是免除「每個 patch 最佳尺度」人工標註，不是免除 segmentation GT。

## RL、supervised router 與 contextual bandit

GeoAgent 稱其為 MDP/A2C，但 action 不會改變下一個 state：滑窗仍按固定順序移到下一個 patch。序列耦合主要來自 episode 結尾的整景 reward，因此其局部決策結構接近 contextual bandit。

可依複雜度由低到高選擇：

1. **Fixed scale**：所有 patch 使用同一 context，最容易確認 context 是否有用。
2. **Oracle analysis**：在 train/validation 比較各尺度，估計理想 router 的上限與最佳尺度異質性。
3. **Supervised router**：用 oracle-best scale 或 scale gain 當 pseudo-label，訓練輕量分類器。
4. **Contextual bandit**：每個 patch 獨立選 action，以即時 reward 更新。
5. **Actor–critic RL**：只有 whole-scene reward 確實提供額外價值時，才值得承擔較高變異與訓練成本。

如果所有 patch 都偏好同一尺度，dynamic routing 沒有必要；如果 oracle headroom 很小，RL 也無法憑空創造增益。

## 在本專案的尺度對齊延伸

> 以下是由 GeoAgent 與 Prithvi 預訓練尺度導出的研究假說，不是 Liu et al. 原論文方法或結果。

現行輸入為 256×256、10m Sen2Like patch；[[Szwarcman2026_PrithviEO2]] 則以 30m HLS 預訓練。可建立：

| Scale | 讀取範圍 | resize 後 | 等效解析度 | 用途 |
|---|---:|---:|---:|---|
| 1× local | 256×256 | 256×256 | 10m | 保存細薄油膜與邊界 |
| 2× context | 512×512 | 256×256 | 20m | 中尺度過渡 |
| 3× context | 768×768 | 256×256 | 30m | 對齊 Prithvi HLS 預訓練尺度 |

```text
Local 256 @10m ───────→ shared Prithvi ─→ F_local ─────────────┐
                                                               ├→ align + fusion → ASPP → Oil mask
Context k×256 → resize256 → shared Prithvi ─→ F_context → ROI ─┘
```

3× branch 的 16-pixel Prithvi token 對應約 480m，與 30m HLS 預訓練時的物理 token footprint 對齊；local branch 則保留現行 10m 邊界。這是「尺度對齊」的具體含義，不只是一般 multi-scale augmentation。

## 對油污任務的 reward 與 state

- 原文 `mIoU+mF1` 容易受 background 主導；patch reward 可先用 `TverskyLoss(local)−TverskyLoss(action)`。
- terminal reward 可用所選尺度相對 local-only 的 scene Oil IoU 改善。
- 正式成敗仍依 Evaluation Contract：`S=(M1+M2)/2`、12-event cluster bootstrap，並拆 small/mid/large 的 FP/FN。
- 不建議把整張 10980×10980 場景直接縮成 policy thumbnail：縮至 256/512 後約為 429/214m per pixel，細薄油膜可能消失。優先使用 regional thumbnail、pooled local/context features 與場景內相對位置。
- 不餵真實經緯度或 event ID，避免約 12 個事件群下的事件記憶／捷徑學習。

## 採用閘門

1. Fixed 2×／3× 是否改善大型 diffuse 油膜 FN，且未造成 tiny/mid 或 FP 明顯惡化？
2. Oracle-best scale 是否隨 patch／size bin 改變，且 headroom 達到預先定義的實質門檻？
3. Supervised router 是否已能取得大部分 oracle gain？若是，就不必上 RL。
4. 所有比較固定 split、seed、loss、sampling、ASPP rates 與 evaluator；不得用 test GT 產生 action label、reward 或選尺度。
5. 另報 dual-branch 的 memory、latency 與失敗邊界；共享 encoder 權重不代表計算量不增加。

## 本專案實測狀態（fixed k=2／k=4）

單 seed（S42）GoM-only pilot（ROI 固定倍率 context，無 RL，branch aggregation 融合）：VAL macro-3 K1 .340／K2 .376／K4 .373，Δ +.036／+.033，未達預先門檻 +.05；Δrecall_>20px +.365／+.450 達 +.10，但 K1 的 >20px GT 約 90% 來自單一元件。依凍結規則判「不可判定」，採用閘門 1 既未通過也未被否定。描述性訊號：模型依賴 context 輸入（derangement 使 macro-3 降 .25–.32）；large bin IoU 上升、medium 不升、small 不穩。臺灣僅作描述：大林 K2 −.128／K4 +.415，其他 22 張 +.043／+.101。是否補 seed 待使用者決定。詳見 [[20261112_ctx_k2k4_v6_pilot_不可判定_結果]]。

- 2026-11-14 證據（補 seed S43／S44）：K2、K4 的 d_m 均值 +.035／+.032，判「探索性 fresh-seed 佐證」（探索性、同一 VAL 選模並評分、非 held-out）；large bin 排除 15RVM 後增益不明顯（d_Lx +.027／+.008），可能有小幅 medium 代價；採用閘門 1 仍未確認，閘門 2（oracle-k）尚未做。詳見 [[20261114_ctx_k2k4_補seed_探索性佐證_結果]]。

- 2026-11-19 證據（P58，HRDA 式整包 H-A：context 512→256＋detail 256、逐類 sigmoid scale attention 融合、0.9 fused＋0.1 detail loss；單 seed S42，vs ctx K2 S42）：預註冊 VAL 判定「不可判定」。macro-3 .3743 vs .3763（Δ −.002）；小 −.044、中 +.080、大 −.043、大 bin 排除 15RVM +.005，等於以小、大 bin 換中 bin。detail crop 內平均 attention 由 .32（VE1）降至約 .09（VE5 起），多數像素依賴 LR context 分支。臺灣（描述性）其他 22 張 IoU .278，在 K2 三 seed 範圍內（K2 S42 .211 為最弱 seed；K2 均值 .261、sd .044，差 +.017 < 1 sd）；大林 2 張 .312。採用閘門 1 仍未確認；補 seed、H-B／H-C、UDA 未授權。詳見 [[20261119_P58_HRDA式監督多解析度_不可判定_結果]]。

- 2026-11-19 證據（P59，HRDA 式整包 H-B：context 1024→×0.25→256＋detail 256，幾何同 ctx K4，其餘同 P58；單 seed S42，主對照 ctx K4 S42）：預註冊 VAL 判定「不可判定」，early stop 於 VE21、best VE13。macro-3 .3353 vs .3733（Δ −.038，未達 −.05 負向門檻）；小 −.033、中 −.043、大 −.038、大 bin 排除 15RVM −.002，無 collapse。VAL 各 VE 間劇烈擺盪（高 large IoU 的 VE 小 bin 近 0，pred:gt .67–1.73）；detail crop 內 attention 由 .25（VE1）降到約 .10–.14，與 P58 同型，多數像素依賴 context 分支。對 P58（描述）：macro-3 −.039、中 −.103、大 +.014、排除 15RVM 大 bin +.025。臺灣（描述性）大林 .678（K4 S42 .705；P58 的大林崩塌 .312 未重現）、其他 22 張 .253（K4 .268、P58 .278）。H-A 與 H-B 兩個 context 幾何都未在 VAL 勝過對應的 ctx 對照，detail 分支使用偏低；採用閘門 1 對 HRDA 整包仍未確認，不宣稱效果。H-C、補 seed、UDA 未授權。詳見 [[20261119_P59_HRDA式監督多解析度H-B_不可判定_結果]]。

- 2026-11-21 證據（P61 v2 H-A，HRDA 幾何同 P58 H-A＋DAFormer/MIC 式自我訓練，student 與 EMA teacher 由 P58 H-A best 暖啟動；臺灣 24 張影像 transductive；單 seed S42，對 P58 H-A S42）：CARD §6 判 pilot_negative。GoM VAL macro-3 .356 vs .374（Δ −.018）；臺灣其他 22 張 .006 vs .278（Δ −.272）、大林 .084 vs .312，recall .93–1.00 但 pred/gt 152（其他 22 張）／11.9（大林），為目標域大面積誤報（約 27% 像素判油，真實約 .004），偽標籤油比例由 .015（VE1）單調升至 .318（VE21）。這是自我訓練對此幾何的結果，不是 HRDA 幾何本身的新證據；H-B 暫停、補 seed、H-C 未授權。詳見 [[20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果]]。

- 2026-11-22 教師訊號稽核：K2、K4 S42 在同一批 P53 非 GoM VAL 24 景中位 ROI patch 都能產生 τ=.9 偽標籤。套用 LFMDA 的 PCD 標籤縮放後，每組 1,536 格各只有 2 格油。兩組的融合路徑特徵皆為 256 通道，現有 P49 原型介面要 1024 通道。教師排序及學生訓練效益仍未判定。詳見 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]。
- P49 歷史臺灣 target 池的 512 個同窗、無標註 patch 結果中，K2、K4 S42 各有 7 窗及 9 窗至少含一個偽油格。K2 的總格數較多（42 對 13），兩組都低於事前的含偽油格窗頻率基準。數字限於固定 checkpoint 與既有 ROI 取樣。依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]。

## 主要風險

- 大倍率降採樣會消除細長、低對比油膜，因此 context-only 不可作主架構。
- 只有約 12 個事件群，RL reward 方差與 policy overfit 風險高。
- local/context 同時 fine-tune 300M Prithvi 可能增加顯存與訓練不穩定，需考慮交替 forward、gradient accumulation 或先凍結 router／encoder。
- 原論文只在 1m/4m GF-2 多類別 LULC 驗證，不能直接宣稱可提高 Sentinel-2/Landsat Oil IoU。

## 相關頁面

- [[Liu2023_GeoAgent_尺度自適應分割]] — 方法、結果與完整批判性分析
- [[Szwarcman2026_PrithviEO2]] — 30m HLS 預訓練與水體表徵假設
- [[20260731_ASPP_rate適配實驗]] — patch 內大 receptive field 的既有證據
- [[GT_expand_pipeline]] — 現行 256×256 patch、Prithvi+DeepLabV3 管線
- [[20260716_資料溯源洩漏與評估合約v1]] — 正式評估單位與外推限制

## 變更紀錄

- 2026-11-12｜新增「本專案實測狀態」，記 fixed k2/k4 pilot 不可判定｜依據 [[20261112_ctx_k2k4_v6_pilot_不可判定_結果]]
- 2026-11-14｜「本專案實測狀態」追加補 seed 證據行｜依據 [[20261114_ctx_k2k4_補seed_探索性佐證_結果]]
- 2026-11-19｜「本專案實測狀態」追加 P58（HRDA 式整包）單 seed 結果：不可判定，閘門 1 仍未確認｜依據 [[20261119_P58_HRDA式監督多解析度_不可判定_結果]]
- 2026-11-19｜「本專案實測狀態」追加 P59（HRDA 式 H-B，context 1024）單 seed 結果：不可判定，H-A／H-B 皆未勝過對應 ctx 對照｜依據 [[20261119_P59_HRDA式監督多解析度H-B_不可判定_結果]]
- 2026-11-21｜「本專案實測狀態」追加 P61 v2 H-A（HRDA＋自我訓練 UDA）單 seed 結果：pilot 負向，目標域誤報｜依據 [[20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果]]
- 2026-11-22｜補固定倍率模型作為教師的偽標籤格支持及 PCD 介面限制｜依據 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]
- 2026-11-22｜補固定倍率教師在臺灣 target ROI 池的偽油格分布｜依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]
