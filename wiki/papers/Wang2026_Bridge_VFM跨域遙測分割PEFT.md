---
date: 2026-12-13
type: paper
title: "Bridge: Leveraging Vision Foundation Models for Efficient Cross-Domain Remote Sensing Segmentation"
authors: B. Wang, Z. Chen, Z. Li, L. Lei, Y. Liu
year: 2026
reading_status: full_text_partial_figures
tags: [PEFT, vision-foundation-model, domain-adaptation, UDA, remote-sensing-segmentation, DINOv2, Prithvi]
---

# Bridge: Leveraging Vision Foundation Models for Efficient Cross-Domain Remote Sensing Segmentation（Wang et al., 2026）

> 來源：IEEE TGRS, vol. 64, 2026, Art. 5800813, DOI 10.1109/TGRS.2026.3673710。PDF：`raw/papers/Wang_Bridge_VFM_CrossDomain_RS_Segmentation_TGRS2026.pdf`（期刊 PDF 只留本機，不入公開 repo）。程式碼 https://github.com/woldier/Bridge（Apache-2.0；讀的是 commit 97db8ce，2026-04-08）。
> 閱讀範圍：全文 12 頁文字；表 II、III、IV、V、VII、VIII、IX、X 以頁面影像逐格核對；表 VI 只看到前兩列（SiamSeg、Full Fine-Tune）；圖 1、5–9 未細看。
> 伴讀：Antigravity session 2ba3feab（2026-12-09～12-13）。本頁「與本專案的關係」為主 session 分析，**未經三方共識、未立卡、未授權任何訓練**。

## 研究問題

遙測的 domain adaptive semantic segmentation（DASS，即 UDA 語意分割）：有標註的內部來源域 t_s → 無標註的內部目標域 t_t；骨幹是自然影像預訓練的 VFM（以 DINOv2-L 為主）。作者主張有兩層落差：自然影像→遙測（Δ_bridge），加上遙測內部跨域（Δ_task）（原文 Eq. 3）。

## 方法（原文 §III–IV）

- 骨幹全凍結，只訓練 Bridge（8.3M 參數）與 decoder（Segmenter）。
- SPM（空間先驗模組）：CNN stem（3 層 3×3，第一層 stride 2）＋max-pool，再三個 stride-2 卷積塊，得 1/8、1/16、1/32 三尺度；1×1 投影到 d，展平並加位置編碼與 level embedding，串接成 f_sp。
- DITA：每層一組可學 token T_i（m=100），對 f_sp 做相似度加權後殘差更新成 T̄_i（Eq. 8–9）。
- DAI：骨幹特徵 f_i 對 T̄_i 做相似度，殘差注入（Eq. 10–12）；γ=0.15；MLP 跨層共用。
- UDA 外殼是標準 DACS：EMA teacher 偽標（門檻 0.968）＋ClassMix＋CE。創新在骨幹適配，不在 UDA 訓練迴圈。

## 主要結果（作者報告；mIoU %，P2V／V2P／R2U／Avg）

| 方法（表 II） | P2V | V2P | R2U | Avg |
|---|---|---|---|---|
| Frozen DINOv2-L | 21.0 | 7.2 | 21.5 | 16.5 |
| Full FT | 11.3 | 16.5 | 23.1 | 16.9 |
| Adapter | 66.4 | 59.3 | 55.9 | 60.5 |
| LoRA | 17.8 | 18.8 | 24.5 | 20.3 |
| VPT | 66.2 | 59.3 | 55.3 | 58.9 |
| Rein | 60.2 | 60.9 | 52.8 | 57.9 |
| Earth-Adapter | 67.7 | 62.2 | 55.9 | 61.9 |
| **Bridge** | 75.2 | 67.7 | 56.5 | 66.4 |
| DAFormer（MiT-B5） | 51.3 | 54.6 | 48.3 | 52.9 |
| SiamSeg | 55.1 | 55.7 | 51.7 | 54.1 |

- 消融（表 X，P2V）：只把 SPM 特徵簡單融合 50.3；只有 DAI（token 不經 DITA）60.2；三者齊全 75.2。
- 表 IV：f_sp 換成 ViT 淺層特徵 59.4（SPM 為 75.2）。表 VIII γ：.45→73.4、.30→73.8、.15→75.2、.015→74.0。表 IX Full FT：ViT-S 51.6、ViT-B 53.1、ViT-L 11.3。圖 4：token 長度 100 最佳。

## 引用前必須知道的問題

1. **公平前處理下增益小很多**：表 II 的 Bridge 在 Vaihingen 用 stride 256 切圖（訓練樣本較多）；表 VII 改用與 Earth-Adapter 相同前處理（stride 512）後，Bridge 為 69.3／63.4（平均 66.4），Earth-Adapter 67.7／62.2（64.9）→ 增益是 **+1.6／+1.2**，不是正文標題數字的 +7.4／+5.5。表 VII 的 Adapter／VPT／Earth-Adapter 在 P2V、V2P 的數字與表 II 完全相同。**推論（非作者明說）**：表 II 的基線很可能是 stride 512 的結果，與 Bridge 的前處理不同。
2. **表 V 疑有誤植**：EVA02-L 與 DINOv2-L 的 Full FT 兩列完全相同（11.3／16.5／13.9）；CLIP 三列與 EVA02 Frozen 列的 Avg 和兩欄平均不符（例：CLIP+Bridge 為 55.3、54.2，平均應為 54.75，表上寫 51.2）。
3. **全文未報 seed 數或標準差**。
4. **論文與官方程式設定不一致**：論文 lr 1e-4（decoder 與 Bridge）、40k steps、warmup 1500；程式 base lr 6e-5、head ×10、20k steps、warmup 1000。
5. 小筆誤：Potsdam GSD 寫 5 m（官方資料集為 5 cm；Antigravity 伴讀時指出）；寫「four tasks」實列三個；內文增益 +7.4／+0.4 與表 II 相減（7.5／0.6）略不符。
6. **作者自述限制**：失敗多在低類間對比的模糊區（陰影、遮蔽）；換目標域要重訓；未來方向是 DGSS。

## 與本專案的關係（主 session 分析，未共識、未立卡）

- **幾何相容**：官方設定 24 層、1024 維、patch 16，與 Prithvi-EO-2.0 300M 相同；SPM 輸入 3 波段改 6 波段即可。
- **前提不完全成立**：Prithvi 本來就是遙測（HLS 六波段）預訓練，論文要補的「自然影像→遙測」落差對我們大多不存在；P76（encoder lr = head ×0.1）也沒有發生論文所述的 Full FT 崩潰。
- **權重相對變化（12-13 CPU 唯讀量測，‖Δw‖/‖w‖，描述性；權重變化小不等於功能影響小）**：P87 Stage 2 交接→step 6000：encoder 0.41%（S42）／0.46%（S44），ASPP 18%／33%，att_head 30%／29%；P91 同型 encoder 0.42%／0.45%；P84 VE4 encoder 1.4%、ASPP 25%；P76 監督訓練相對預訓練權重 1.8%／2.5%／3.1%（S42／43／44）。→ 「凍結骨幹可修 P84／Stage 2 遺忘」（Antigravity 伴讀時提出）目前證據偏弱，需以「交換 encoder／head」的零訓練檢查確認。
- **工程注意**：P76 把 LR 與 HR 串成同一 batch 過 encoder（原本只有 LayerNorm）；SPM 有 BatchNorm，直接搬會混合兩尺度統計量。

## 相關頁面

- [[parameter_efficient_fine_tuning_遙測]] — PEFT 概念頁（本論文為其中一個 PEFT 變體）
- [[MartiEscofet2025_PEFT_GeoFM]] — GeoFM PEFT 比較論文
- [[Szwarcman2026_PrithviEO2]] — 本專案 Prithvi encoder 來源
- [[LFMDA]] — P87／P91 所屬路線
- [[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]、[[20261210_P87_LFMDA_Prithvi全流程_S42_否定_結果]]、[[20261207_P84_HRDA原生UDA套P76_S44_中止紀錄]] — 上述權重變化量測所對照的 run
