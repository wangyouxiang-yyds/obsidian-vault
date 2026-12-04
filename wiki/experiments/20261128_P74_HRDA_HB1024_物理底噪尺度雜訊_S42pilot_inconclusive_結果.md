---
date: 2026-11-28
type: experiment
stage: supervised
status: completed
tags: [p74, hrda, h-b, noise-augmentation, sensor-floor, gom-only, s42-pilot, inconclusive]
validity: current
---

# P74 HRDA H-B 1024＋物理底噪尺度雜訊 `sensor_floor_v1`，S42 單 seed pilot vs P70 S42–S44：結果（inconclusive）

> 結果卡（7–9）。事前設計見 [[20261128_P74_HRDA_HB1024_物理底噪尺度雜訊_S42pilot_事前設計]]（FROZEN v1，GT_expand 本機 commit 3b9e3b3，不改判定規則）；正本 repo 卡 `analysis/p74_phys_noise_floor_20261128/CARD.md` §4。決策紀錄 [[20261128_P74_物理底噪尺度雜訊_三方共識與底模改P70]]。數字來自 W `/home/alanyh/oil_dataset/new/_p74_phys_noise_floor_20261128/{pilot_result.json, eval/P74_S42_dep.json, g6b/p70_dep_baseline.json}`。臺灣描述評估已於 11-29 完成（見 §8 末「臺灣描述評估」；W `eval/taiwan_eval.json`、`eval/taiwan_per_scene.csv`），僅描述、不改 GoM 判定。

## 7. 結果

**執行**：鏈 18:24:16 EXIT=0；訓練在 VE17（68,000 steps）早停，best 為 VE9（對照 P70 S42 best VE16，跑滿 24 VE）；AMP nonfinite-grad skip 共 30 次；無塌縮。

**VAL 算子（outer 256、detail 128、無 TTA、AMP）vs P70 S42**

| 指標 | P74 S42 | P70 S42 | Δ |
|---|---|---|---|
| M（macro-3） | .3718 | .3908 | −.019 |
| small pooled | .145 | .152 | −.007 |
| medium pooled | .419 | .464 | −.046 |
| large pooled | .552 | .556 | −.004 |
| large_ex15RVM | .494 | .493 | +.001 |

**部署算子（TTA、FP32）**：M_dep .3796 vs P70 S42 .3919（Δ_dep −.012）；medium −.033、large +.003、large_ex15RVM −.008。P70 部署三 seed mean .3802（sd .0143）。

**weak_18（低對比 18 景）**：W .264 vs .250（ΔW +.014；ex15RVM +.016），但 ΔW_ex_top1 −.016，n_pos 4／n_neg 7，pos→0 翻轉 1 景。增益幾乎由單一景 20190515_L8_17RLH（+.53）帶動，20190904_L8_17RLH 為 −.32。

**描述性**：P74 M .372 落在 P70 三 seed 範圍內（.391／.385／.361，mean .379、sd .016）。

## 8. 觀察與結論

- **判定（凍結規則，CARD §4）：`inconclusive`。** c1（ΔM ≥ +.03）不成立；c2（ΔW 門檻，含 ΔW_ex_top1 與 n_pos>n_neg）不成立；c3（小／中／large_ex15RVM pooled Δ 皆 ≥ −.03）不成立（中 bin −.046）；c4（Δ_dep ≥ −.010）不成立（−.012）。不是 `pilot_negative`（ΔM −.019 > −.030，且 ΔW 為正）；也不是「M 過、W 不足」。
- 單 seed 下，把訓練雜訊從六波段同一 σ 改為分波段感測器底噪尺度（淹沒率 69.7%→8.95%），**未見可測的 GoM 效果**：M 在 P70 三 seed 範圍內，中 bin 偏低，weak_18 的小幅正向由單一景驅動。依事前登記，W 檢定力低（P70 sd_W .038）、單 seed 無法區分 seed 變異，故不下「方法有害」或「方法無效」結論。
- 限制沿用事前設計 §5：正則移除與訊噪比改善綑綁（整包效果）；legacy 下 HRDA LR 合成雜訊已偏小，v1 幾乎移除 LR 分支雜訊正則，此為可能機制之一但**未檢驗**；VAL30 同時用於選模與判定；臺灣零參與。
- **後續：本卡結案。** inconclusive 不自動補 seed；S43／S44 補 seed 需使用者另行明確授權（目前未授權）；臺灣描述評估已於 11-29 完成（見下）。GPU 已交 P75（另一 session 排隊，非本卡）。

**臺灣描述評估**（2026-11-29 完成；事後、僅描述，只分「大林 2 張」vs「其他 22 張」；不改 GoM 判定 inconclusive，不作任何設計決策依據）：
- 執行：tmux `p74tw`，P75 `launch.out` rc=0 後取 GPU 鎖，predict（1,453 s）→ eval → render，EXIT=0 於 2026-11-29 14:17:45；GT_expand 本機 commit 70e839b。算子同 P70 臺灣算子（outer 1024 stride 256、detail 256 stride 128、TTA、FP32、batch 32）；每組 pooled 混淆矩陣，scored support 與 P70 S42 相同（已 assert）。
- pooled oil IoU（pred/gt 為預測油像素／GT 油像素）：

| 組 | P74 S42 | P70 S42 | P70 S43 | P70 S44 | P70 三 seed 平均 |
|---|---|---|---|---|---|
| 大林（2 張） | .661（pred/gt 1.13） | .426（.76） | .599（.99） | .691（1.19） | .572 |
| 其他 22 張 | .309（pred/gt 1.25） | .275（.90） | .240（1.23） | .331（1.08） | .282 |

- 兩組 P74 S42 皆落在 P70 三 seed 範圍內；大林的 P70 seed 間散佈大（.43–.69），單一 P74 seed 無法與 seed 變異區分。
- 其他 22 張逐景對 P70 三 seed 平均（容差 ±.005）：7 張較高、12 張較低、3 張持平。最大降幅：天使輪 20230825_L8_51QTF .056（P70 .385／.381／.397）。最大增幅：taiwan_file 20261004_S2_50RRP .346（平均 .133）、20261004_S2_50RQP .520（.334）、20260522_L8_51QTD .427（.271）。
- 輸出：W `/home/alanyh/oil_dataset/new/_p74_phys_noise_floor_20261128/{eval/taiwan_eval.json, eval/taiwan_per_scene.csv, figures_taiwan_p70_vs_p74/（24 PNG＋index.csv）}`；檢視頁（私人 artifact）https://claude.ai/artifact/8G6FXtCtYniyS9jhvKiDtC 。
- 小註：`taiwan_queue.log` 起始行 commit 欄為空（rev-parse 呼叫遇 git dubious-ownership），不影響執行；P74 檔案 HEAD 為 70e839b。

## 9. 知識頁影響

- [[尺度自適應_Global-Local分割]]：把 P74「待驗」註記改為單 seed 結果（inconclusive）。
- [[研究問題與未解事項]]：「訓練光度雜訊改成感測器底噪尺度」列由待驗改為 S42 pilot 結果與剩餘未知。
- 臺灣描述評估（11-29）：無知識頁影響（單 seed、描述性、落在 P70 seed 範圍內，不構成新證據；GoM 判定不變）。
- 其他頁（`評估口徑`、`背景比例研究線`、`分割損失函數與類別不平衡`、models／pipeline／datasets）：無影響；無作廢事項，勘誤表無變動。

## 變更紀錄
- 2026-11-28｜新增結果卡｜依據 W `_p74_phys_noise_floor_20261128/pilot_result.json`、`eval/P74_S42_dep.json`、`g6b/p70_dep_baseline.json`
- 2026-11-29｜§8 臺灣描述評估由「排隊中」改為結果｜依據 W `_p74_phys_noise_floor_20261128/eval/taiwan_eval.json`、`eval/taiwan_per_scene.csv`；無知識頁變動
