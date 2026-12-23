---
date: 2026-08-31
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
- 2026-11-24 取樣事實補充（P58／P59／P61／P62／P62-D0 source 端）：HR detail 本來就是 P44 清單全滑窗，只有 1024（或 512）context 相對 detail 隨機偏移（64 格 13×13，可超出 ROI）；P61／P62 臺灣 target 端才是整窗隨機。P70 改成推論格全組合取樣，結果見下條與 [[20261124_P70_HRDA式滑窗取樣_事前設計]]。
- 2026-11-25 證據（P70，HRDA 式 H-B 只改訓練取樣為推論格全組合滑窗；單 seed S42，主對照 P59 H-B S42）：CARD §6 判 inconclusive，未塌縮。GoM VAL macro-3 .3908 vs .3353（Δ +.0555）、小 +.028、中 +.108、大 +.031，但大 bin 排除 15RVM .493 vs .505（Δ −.011，未達 +.03），故不判 worth_more_seeds；對 K4 S42（.3733）描述性 macro-3 +.018、大 bin 排除 15RVM −.013。VAL 曲線整體高於 P59（VE≥8 中位數 .355 vs .296）、detail attention 約 .20–.28 未塌到 .1（描述）。取樣變更為整組（去隨機偏移＋限 ROI 內＋中央加權）不拆歸因。臺灣（描述性）大林 .426（P59 .678、K4 .705，recall .93→.53 漏報）、其他 22 張 .275（P59 .253、K4 .268）。單 seed，不宣稱 HRDA 取樣有效（11-26 補 seed 後的現行判讀見下條）。11-25 探索性 attention 診斷（卡 §7，非判定）：「P70 attention 較高 → 內部偏向 HR → 大林漏判」的事前假設被否定；內部漏判來自 P70 的 LR 分支本身在大林內部判背景（只用 LR 的 recall .27/.17 vs P59 .93/.75，融合 ≈ LR，油類 attention 內部僅 .05–.07），HR 單獨兩模型在內部都差；P70 的 LR 為何變差未查證。詳見 [[20261124_P70_HRDA式滑窗取樣_事前設計]]。
- 2026-11-26 證據（P70 補 seed S43／S44，探索性；Δ = P70 − P59 H-B S42，P59 僅單 seed）：兩 seed 皆未塌縮，CARD §4 判 **inconclusive**。macro-3 S43 .3846（Δ +.049）、S44 .3614（Δ +.026），兩 seed 平均 Δ +.038（未達 +.05）；大 bin 排除 15RVM .506／.500（平均 Δ −.002，未達 +.03）；中 bin 平均 Δ +.075、小 bin −.003。三 seed（S42–S44）macro-3 .379±.016、大 ex15RVM .500±.006（P59 S42 .505）；含 S42 的平均 Δmacro-3 +.044；P70−K4 同 seed 配對 macro-3 +.018／+.027／+.011。現行理解：P70 對 P59 的 VAL 增益穩定落在中 bin，大 bin 排除 15RVM 無增益。臺灣（描述）大林 2 張 oil IoU P70 .426／.599／.691（.572±.135；P59 .678；K4 .705／.761／.277），其他 22 張 .275／.240／.331（.282±.046；P59 .253；K4 .255±.026）；S42 的大林漏判在 S43／S44 明顯減輕，K4 S44 大林也掉到 .277，與大林對 seed 敏感相符，故上條大林診斷（只在 S42 做過）應視為單 seed 現象、未在新 seed 驗證。詳見 [[20261125_P70補seed_S43_S44_事前設計]] §8。
- 2026-11-26 證據（P71，HRDA 式 H-B 訓練 LR 1024 窗改為以油元件置中，ROI 3840 內；單 seed S42，主對照 P70 S42）：CARD §6 判 **pilot_negative**，未塌縮。GoM VAL macro-3 .337 vs .391（Δ −.054），小 +.042、中 −.075、大 −.128、大 bin 排除 15RVM −.040，best VE4；對 P59 H-B S42（.335）描述性 +.002。清單約為 P70 的 1/9，並與脈絡多樣性下降、油像素比例 2× 綑綁，故只能說「GT 置中清單政策（本設定）比 P70 差」，**不能歸因於置中本身**。臺灣（描述性、單 seed）大林 2 張 .545、其他 22 張 .357（P70 三 seed .426–.691、.240–.331）。未驗證假說：含油 LR 窗彼此高度重疊（80% 與同景另一含油窗重疊 ≥50%）；1024 尺寸在這條取樣線未掃描。（11-27 補 seed 後的現行判讀見下條。）詳見 [[20261126_P71_GTcentric_LR窗置中_pilot負向_結果]]。
- 2026-11-27 證據（P71 補 seed S43／S44，探索性；Δ = P71 − P70 同 seed）：三 seed 皆未塌縮（best VE 4／12／18），CARD §4 判 **inconclusive**。macro-3 Δ S43 −.015、S44 −.007，平均 −.011（未達 −.05）；平均 Δ 小 +.012、中 +.028、大 −.073、大排除 15RVM −.020。P71 三 seed macro-3 .354±.016 vs P70 .379±.016；含 S42 平均 Δ −.025（描述）。現行理解：S42 的 pilot 負向主要來自該 seed，GT 置中清單政策（本設定）在 GoM VAL 上略低於或接近 P70、差距與 seed sd 同量級，大 bin 較低、小中 bin 無穩定方向；清單約 1/9 與置中綑綁，仍不可歸因於置中本身。臺灣（描述）大林 2 張 P71 .545／.650／.707 vs P70 .426／.599／.691，其他 22 張 .357／.311／.344 vs .275／.240／.331；大林對 seed 敏感。詳見 [[20261127_P71補seed_S43_S44_inconclusive_結果]]。
- 2026-11-27 證據（P73，H1-A-v3：ctx K4 特徵融合＋first-containing owner 共享最近 LR 窗、推論按 (實體 LR, TTA view) 快取；單 seed S42，主對照 ctx K4 S42）：卡 §6 品質 within_pilot_quality_tolerance、成本 improvement，分類「值得考慮補 seed」，**不是方法支持**。未塌縮，best VE8、VE16 早停。VAL macro-3 .381 vs .373（Δ256 +.008）；stride 128＋TTA Δ128 −.006（小 +.069、中 −.027、大排除 15RVM −.025，後兩者近 −.03 容忍線）。臺灣 24 景 mosaic 推論秒數中位 854 s vs 1616 s，H1/K4 = .529。臺灣（描述）大林 2 張 .105（K4 .705，幾乎整片漏判、原因未查）、其他 22 張 .234（K4 .268）。S43／S44 未授權。詳見 [[20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_結果]]。
- 2026-11-28 證據（P72，HRDA 式 H-A：context 512→256＋detail 256，沿用 P70 滑窗取樣，S42／S43／S44 三 seed vs P70 H-B 1024 三 seed；整包比較，非純 context 因子）：CARD §6 判 **no_decisive_difference**，無塌縮。GoM v6 VAL macro-3 P72 .351±.011 vs P70 .379±.016（Δ −.028，獨立 SE .011，未過 ≥.03 且 >2·se）；小 ~~+.005~~ +.004（2026-11-29 更正：decision.json 為 +.0045）、中 +.002、大 −.090、大 bin 排除 15RVM −.003，故大 bin 差集中於 15RVM（GoM VAL 無法檢驗未見大油團）。工程選擇依事前登記的平手規則為 512，不是 512 優於 1024 的證據，1024 路線保留。臺灣（描述、非盲、不選模）大林 2 張 oil IoU .495±.061 vs P70 .572±.135（recall .62 vs .72）；其他 22 張 .296±.006 vs .282±.046（recall .59 vs .45、pred/gt 1.60 vs 1.07）。成本：訓練約 6.0 vs 4.9 it/s、VAL 秒數約 .6–.7 倍。詳見 [[20261128_P72_HRDA_HA512滑窗三seed_no_decisive_difference_結果]]。
- 2026-11-29 證據（P75，HRDA 式 H-A 512，訓練 context 窗由 ROI 滑窗改為 GT 置中清單，S42／S43／S44 三 seed vs P72 三 seed；整包比較，清單僅 P72 的 38%，非純置中效應；P72／P71 結果凍結前已讀，非盲）：CARD §6 判 **no_decisive_difference**，無塌縮。macro-3 P75 .361±.010 vs P72 .351±.011（Δ +.010，獨立 SE .0086）；小 +.009、中 −.007、大 +.029、大排除 15RVM −.000；同 seed Δ −.002／+.033／−.001。臺灣（描述、非盲）大林 .508±.067 vs .495±.061、其他 22 張 .314±.022 vs .296±.006（pred/gt 1.40 vs 1.60）。
  - **2×2 總覽**（context 尺度 × 訓練 context 窗，各 3 seed，VAL macro-3｜大排除 15RVM｜15RVM 平均）：P70（1024 滑窗）.379｜.500｜.646；P71（1024 GT 置中）.354｜.473｜.470；P72（512 滑窗）.351｜.497｜.442；P75（512 GT 置中）.361｜.496｜.505。排除 15RVM 四格 GoM VAL 無法區分；唯一一致差異是 P70 在 15RVM，而其姊妹景 20210607 15RVM 在 TRAIN，不能外推到未見大油團。GT 置中 vs 滑窗無一致主效應（1024 下 macro-3 −.025，512 下 +.010）。臺灣其他 22 張描述上 GT 置中在兩種尺度都略高（.337 vs .282；.314 vs .296），來自 recall 較高並伴隨過度預測；大林 1024 較高但 seed sd 大。正式判定只有 P72 vs P70（no_decisive_difference，平手規則選 512，使用者尚未確認）、P71 vs P70（inconclusive）、P75 vs P72（no_decisive_difference）；P71 vs P75（GT 置中下 1024 vs 512）未預註冊，僅描述。詳見 [[20261129_P75_HRDA_HA512_GT置中_三seed_no_decisive_difference_結果]]。
- 2026-11-30 證據（P76，P71 H-B 1024 GT 置中底模＋V3+ 解碼器：共享像素 stem、stride-4 融合網格，其餘不變，整包比較；S42／S43／S44 三 seed vs P71 同 seed）：CARD §6 判 **inconclusive**，無新增塌縮。主指標 GoM v6 VAL 八細景 thin8 整景 pooled Oil IoU Δ −.009／+.032／−.032，平均 −.003（se .019，門檻 +.05 且 >2se）；thin8 P76 .173±.004 vs P71 .176±.029（P76 較穩、均值未升）。安全線 small Δ −.037 未過（門檻 −.03），medium −.006、large +.055、macro-3 +.004。近處 FP（裁切範圍內）約減半、16RDU／15RXM 提升，但 20230909 兩景（同一油漬）每 seed Δ 為 0 或負、三低對比景維持 0；att_head 仍只讀 16×16 LR 特徵，未處理路由。臺灣（描述、**非盲**；S42／S43 臺灣分數在判定前已被檢視）三 seed 平均 P76 vs P71：大林 .619 vs .634、其他 22 張 .364 vs .337、鎖定 19 .503 vs .489、開發 5 .117 vs .102（0924 直接相關景仍 ≈0）。詳見 [[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]。
  - **方向 3 的「頭解析度」這一支依 repo 卡（`analysis/p76_v3plus_p71_20261129/CARD.md` §9）收線**（不補 seed）；下一個候選為 scale attention／路由（`analysis/scale_attention_lit_20261130/HANDOFF.md`），底模用 P71 或 P76 由使用者決定。LR／HR 共用 BN 為首要診斷項，未驗證。
  - **attention 診斷（2026-11-30，事後探索、非實驗卡）**：使用者裁決 attention 第一步改為整景遠處 FP 診斷（不做事後融合，只看 GoM VAL）。依執行前規則結果為「部分」：LR 鄰域 margin（lr256）在遠處 FP 的 pooled AUC .868／.741／.883（S43 差 .009 未達 .75），但敏感度檢查顯示 lr256 在全部 FP（.689／.459／.723）與 thin8 遠處 FP 的 S43（.465）失效，LR 在失敗景常整片無反應（以 LR 當 gate 會壓掉真油）；20230909 16RCT 一景佔 thin8 遠處 FP 63–86%；影像已於 12-01 看過，遠處 FP 依 GT 即為 FP（使用者 12-01 裁決；GT_expand `analysis/scale_attention_lit_20261130/HANDOFF.md` §10）。此段「最大遠處 FP 是共同誤判」僅限 20230909 16RCT 與 20210609 15RVM 的最大團塊（HR 與 fused 都誤判），不可外推 30 景。
  - **30 景 HR FP 拆分（2026-12-01，使用者同意門檻後執行，像素層級、CPU、只讀已存 maps；GT_expand `analysis/scale_attention_lit_20261130/HANDOFF.md` §11）**：跑前規則為遠處 FP 中「HR-only」（HR 判油、LR 判背景）佔比，四範圍×三 seed 皆 ≥ 50% 才有 gate 空間，皆 < 50% 收線，其餘不可判定。結果判讀 3（不可判定）。HR-only 佔比（S42／S43／S44）：all30 36.1%／23.0%／46.5%；thin8 77.3%／42.1%／71.5%；all30 排除 16RCT 與 15RVM 85.8%／72.1%／76.2%；thin8 排除 16RCT 91.5%／100.0%／88.0%。結論隨兩景翻轉：all30 < 50% 主要來自 15RVM，thin8 的 S43 < 50% 來自 16RCT。
    - fused 已擋掉多數 HR-only 遠處 FP（all30 剩 7.8%／4.8%／4.3%，thin8 剩 6.8%／6.7%／6.4%），但代價是 thin8 HR-only 判對的 GT 油（8,684／8,353／5,594 px）中 fused 漏掉 69%／92%／61%。thin8 另有 60.6%／57.6%／62.2% 的 GT 油 HR、LR 都判背景，任何在兩者間擇一的路由救不到。
    - 逐像素 oracle（分歧處看 GT 選邊，不可達到的上限）：all30 .573／.636／.558（fused .418／.524／.431）；thin8 .317／.292／.284（fused .182／.144／.201），僅作上限參考。
    - 依使用者同意的規則，attention 重訓線建議收掉（不讀 Qin／PIDNet、不重訓）；這不是「attention 被證明無效」，而是 gate 空間在 thin8 與排除兩景後存在、在 all30 不成立，且 fused 已擋遠處 FP、代價為漏 thin8 真油。限制：像素加總、同源 seed、規則寫定前已看過兩景框拆分故非完全盲、近處 FP 未入判讀。
- 2026-12-02 證據（P79，P71 H-B 1024 GT 置中底模＋V3+ 解碼器，low-level 改由 Prithvi tap 5→LN→兩層反卷積提供，stride-4 融合網格同 P76，其餘不變；整包比較，S42／S43／S44 三 seed 不補；對照 P71 為主、P76 為次）：CARD §6 兩項皆判 **inconclusive**，無新增塌縮。thin8 pooled Oil IoU P79 .165±.010／P76 .173／P71 .176；RQ1（vs P71）Δ −.015／+.029／−.048，平均 −.011（se .022）；RQ2（vs P76）Δ −.006／−.003／−.016，平均 −.008（se .004）。**不得寫成等效、不得寫成 stem 較好或 tap 5 沒用**；差異為四項綁定。GoM all30 .501／.504／.458 的差主要來自 15RVM 單景，排除後 29 景 Δ（vs P71）+.011／+.007／−.001。15RXM、16RDU 三 seed 皆升，20230909 16RCT −.118／+.019／−.076，三低對比景仍 0。臺灣（描述、**非盲**）大林 2 張 .536±.116（逐 seed .403／.585／.619，低於同 seed P71 .545／.650／.707，漏判為主，recall .649 vs .794）、其他 22 張 .327±.070（S44 .248，FP 集中 20230922 的 50QRK／50QRL；排除後 .388，事後描述）。S42 分數判定前應使用者要求看過；18:31 臺灣影像路徑中斷後以 symlink 續跑。V3+ low-level 支線（P76、P79）至此收線，後續底座由使用者決定。詳見 [[20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果]]。
- 2026-11-28 結果（P74，非 context 尺度實驗）：在 P70 H-B 1024 底模上只改訓練光度雜訊尺度（`sensor_floor_v1`），S42 單 seed pilot 判 inconclusive：M .3718 vs P70 S42 .3908（Δ −.019，在 P70 三 seed 範圍內）、Δ_dep −.012、中 bin −.046；weak_18 ΔW +.014 僅由單一景驅動；無塌縮；臺灣描述評估已於 11-29 完成（大林 .661、其他 22 .309，皆在 P70 三 seed 範圍內，不構成新證據，見 [[20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_inconclusive_結果]] §8）。單 seed 下未見可測的 GoM 效果；HRDA LR 雜訊先加後平均（σ/4）、legacy 下本就偏小，v1 幾乎移除 LR 分支雜訊正則，其影響未檢驗。不補 seed，補 seed／臺灣需另行授權。詳見 [[20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_inconclusive_結果]]。

- 2026-11-21 證據（P61 v2 H-A，HRDA 幾何同 P58 H-A＋DAFormer/MIC 式自我訓練，student 與 EMA teacher 由 P58 H-A best 暖啟動；臺灣 24 張影像 transductive；單 seed S42，對 P58 H-A S42）：CARD §6 判 pilot_negative。GoM VAL macro-3 .356 vs .374（Δ −.018）；臺灣其他 22 張 .006 vs .278（Δ −.272）、大林 .084 vs .312，recall .93–1.00 但 pred/gt 152（其他 22 張）／11.9（大林），為目標域大面積誤報（約 27% 像素判油，真實約 .004），偽標籤油比例由 .015（VE1）單調升至 .318（VE21）。這是自我訓練對此幾何的結果，不是 HRDA 幾何本身的新證據；H-B 暫停、補 seed、H-C 未授權。詳見 [[20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果]]。

- 2026-11-22 教師訊號稽核：K2、K4 S42 在同一批 P53 非 GoM VAL 24 景中位 ROI patch 都能產生 τ=.9 偽標籤。套用 LFMDA 的 PCD 標籤縮放後，每組 1,536 格各只有 2 格油。兩組的融合路徑特徵皆為 256 通道，現有 P49 原型介面要 1024 通道。教師排序及學生訓練效益仍未判定。詳見 [[20261122_LFMDA_ctx_K2K4_S42零訓練教師稽核_結果]]。
- P49 歷史臺灣 target 池的 512 個同窗、無標註 patch 結果中，K2、K4 S42 各有 7 窗及 9 窗至少含一個偽油格。K2 的總格數較多（42 對 13），兩組都低於事前的含偽油格窗頻率基準。數字限於固定 checkpoint 與既有 ROI 取樣。依據 [[20261122_LFMDA_ctx_K2K4_S42臺灣target油格稽核_結果]]。

P66 將相同 K4 幾何與完整 aux 用於原 GT-centric 1,737 個窗。GoM VAL30 的 macro-3 .130625 低於歷史自然比例 K4 S42 .373288，超過預先允許的下降，深處 recall 則高於歷史 .013768。兩次訓練清單不同，單 seed 結果限固定配方及 GT 定位 ROI，視野與 aux 的各自效益仍待受控比較。臺灣只完成影像預測。[[20261123_P66_GTcentric_K4低於歷史容忍_結果]]

## 主要風險

- 大倍率降採樣會消除細長、低對比油膜，因此 context-only 不可作主架構。
- 2026-12-21 證據（P94，原解析度 1024 context HRDA 監督管線 `train_native_S42` 上唯一變因加同景 VSCP 資料增強；單 seed S42、GoM source-only）：卡 §6 判「值得補 S43／S44」（Δ macro-3 +.0348）；小 bin IoU .1009→.2085、recall .1444→.3607，但 pooled Oil IoU −.0083、large −.0125，是重新分配；臺灣 24 景（同 S42）其他 22 pooled −.0486、小油污（n=8）IoU .1403→.2807（~~與 GoM 同型~~，12-22 更正：baseline S42 是三 seed 中小油污最差者，分不出 VSCP 效果與 seed 波動；見結果卡 §10、§11）。這是資料增強證據，不是 context／尺度機制本身的證據。見 [[20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果]]。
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
- 2026-11-23｜加入 P66 原 GT-centric 窗的 K4 單組結果及對照邊界｜依據 [[20261123_P66_GTcentric_K4低於歷史容忍_結果]]
- 2026-11-24｜補 HRDA 式 source 端取樣事實（HR 為滑窗、僅 context 隨機）；P70 啟動中、無結果｜依據 [[20261124_P70_HRDA式滑窗取樣_事前設計]]
- 2026-11-25｜追加 P70 單 seed 結果（inconclusive）並更正「啟動中」｜依據 [[20261124_P70_HRDA式滑窗取樣_事前設計]]
- 2026-11-25｜P70 條補大林 attention 診斷結論（假設否定、問題在 LR 分支）｜依據 [[20261124_P70_HRDA式滑窗取樣_事前設計]] §7
- 2026-11-26｜P70 補 seed 後仍 inconclusive、增益在中 bin、大林崩壞視為單 seed 變異｜依據 [[20261125_P70補seed_S43_S44_事前設計]] §8
- 2026-11-26｜追加 P71（GT 置中 LR 窗清單政策）單 seed pilot 負向與歸因邊界｜依據 [[20261126_P71_GTcentric_LR窗置中_pilot負向_結果]]
- 2026-11-27｜追加 P71 補 seed S43／S44 結果（inconclusive；S42 負向主要來自該 seed）｜依據 [[20261127_P71補seed_S43_S44_inconclusive_結果]]
- 2026-11-27｜追加 P73（H1-A-v3 共享 LR 窗）S42 單 seed：品質在容忍內、推論成本約 K4 的 .529 倍，值得考慮補 seed（非方法支持）｜依據 [[20261127_P73_H1-A-v3_ctxK4共享LR窗_S42_結果]]
- 2026-11-28｜追加 P72（H-A 512 vs P70 H-B 1024 滑窗三 seed）：no_decisive_difference，工程選擇 512（平手規則）｜依據 [[20261128_P72_HRDA_HA512滑窗三seed_no_decisive_difference_結果]]
- 2026-11-28｜補 P74 光度雜訊尺度「待驗」註記（無結果）｜依據 [[20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_事前設計]]
- 2026-11-28｜P74 光度雜訊尺度「待驗」改為 S42 pilot inconclusive 結果（單 seed）｜依據 [[20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_inconclusive_結果]]
- 2026-11-29｜追加 P75（H-A 512 GT 置中 vs P72 滑窗三 seed）與 P70／P71／P72／P75 2×2 總覽；更正 P72 行 Δsmall +.005→+.004｜依據 [[20261129_P75_HRDA_HA512_GT置中_三seed_no_decisive_difference_結果]]
- 2026-11-30｜追加 P76（V3+ 像素 stem，inconclusive）與 attention 整景遠處 FP 診斷（部分，事後探索）｜依據 [[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]
- 2026-12-01｜attention 診斷段：撤回「影像未看／可能有未標註油」，改為影像已看、遠處 FP 依 GT 即 FP（使用者裁決）｜依據 [[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]
- 2026-12-01｜attention 診斷段：追加 30 景 HR FP 拆分（判讀 3 不可判定，建議收掉重訓線），並限定「共同誤判」只適用 16RCT／15RVM 最大團塊｜依據 GT_expand `analysis/scale_attention_lit_20261130/HANDOFF.md` §11
- 2026-12-02｜追加 P79（V3+ low-level 由 tap 5＋反卷積，inconclusive），V3+ low-level 支線收線｜依據 [[20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果]]
- 2026-12-21｜「本專案實測狀態」追加 P94（同景 VSCP 單變因，單 seed）｜依據 [[20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果]]
- 2026-12-21｜P94 一行補臺灣 24 景結果、移除「臺灣未開」｜依據 [[20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果]]
- 2026-12-22｜P94 一行更正「與 GoM 同型」之解讀｜依據 [[20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果]] §11
- 2026-12-23｜P74 一條更正「臺灣未評」為 11-29 已完成描述評估｜依據 [[lint_20261223]]、[[20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_inconclusive_結果]] §8
