---
date: 2026-11-23
type: decision
tags: [p68, oil-spill, gom, hrda, context, preregistration]
validity: current
---

# P68｜固定 context 與 HRDA 式整包的 512／1024 尺度配對

**事前卡 1–6，2026-11-23 凍結，待 commit 與啟動檢查。** 使用者於 2026-11-23 授權啟動本實驗。這張卡延伸 P58／P59 的 S42 小試。repo 設計正本為 `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand_hrda_scale_seedext/analysis/p68_hrda_scale_seedext_20261123/CARD.md`，相鄰的 `FROZEN.sha256` 釘選程式、設定與輸入。輸出根目錄為 `/home/alanyh/oil_dataset/new/_p68_hrda_scale_seedext_20261123/`。

## 1. 目的

比較 GoM 訓練的光學油污分割使用 512×512 或 1024×1024 context 的表現，並評估固定置中 context 與 HRDA 式整包的取捨。模型基底為 Prithvi-EO-2.0-300M＋DeepLabV3，使用 Tversky α＝0.3、β＝0.7。比較範圍為這四組監督式實作。

## 2. 問題

256×256 的 local 窗可能看不到大片油污的邊界。固定 K2／K4 已有 S42／S43／S44，HRDA 式 H-A／H-B 各已有 S42，因此需要補齊同 seed 的比較。HRDA 式整包相對固定方法同時改變 detail 偏移、融合、loss 權重、增強範圍和推論算子，實驗差值估計整包在既有配方下的效果。

## 3. 研究問題

- **RQ1（context 範圍）**：同一配方下，1024 相對 512 的 macro-3 與大、中、小三層 OilIoU 有何差異？看 K4−K2 與 H-B−H-A。
- **RQ2（context 使用方式）**：同一範圍下，HRDA 式隨機 detail 位置與 scale attention 等整包改動相對固定置中方式有何差異？看 H-A−K2（512）及 H-B−K4（1024）。
- S42 四組及 K2／K4 的 S43／S44 已看過。臺灣 24 景已用於過往實驗，屬非盲、描述性資料。本案的主要新證據來自 H-A／H-B 的 S43／S44。GoM 選模與判讀使用 GoM 資料。
- 查過現況檔③。監督式 context 可續作，保留 GoM v6 自然比例清單，沿用原取樣。P45 的固定含油窗取樣與舊背景配額列入已否定路線檢查。

## 4. 假說

較大 context 可能補足大油區周圍線索，也可能因下採樣犧牲小油區細節。學得的 logit 融合與隨機 detail 位置可能改變這個取捨。歷史 S42 的 GoM VAL macro-3 差為 H-A−K2 −.002、H-B−K4 −.038。由新訓練的 S43／S44 檢查方向與幅度能否重現。[[20261119_P58_HRDA式監督多解析度_不可判定_結果]]、[[20261119_P59_HRDA式監督多解析度H-B_不可判定_結果]]

## 5. 方法與估計量

- 新訓練順序為 H-A S43、H-B S43、H-A S44、H-B S44。逐字沿用 P58 與 P59 v2 的 trainer、算子及來源程式。S42 設定只修改 `train.seed`、`paths.root` 與同 seed 參照的設定路徑及雜湊。配對共用 seed 與窗序列。P59 v2 以 Torch 產生高斯雜訊，H-A 以 NumPy 產生，因此資料增強結果有差異。重用 P58／P59 的 S42 與既有 ctx K1／K2／K4 的 S42／S43／S44。[[20261114_ctx_k2k4_補seed_探索性佐證_結果]]
- GoM v6 TRAIN 165 景、153,853 個自然比例窗。VAL 30 景，大、中、小各 10 景，依場景最大連通油區分層。Local/detail 為原解析度 256×256。H-A／K2 讀取 512 並縮成 256，H-B／K4 讀取 1024 並縮成 256。沿用各配方的快取與訓練設定。
- GoM 主指標為 `_kind=recon` 的 macro-3。用各 run 的既有 stride 256、無 TTA 算子評估。先在每個尺寸層內合併混淆計數算 pooled OilIoU，再對三層等權平均。同一指標選 best checkpoint，結論限於驗證集。另列全體及三個尺寸層的 pooled 九項結果，以及大油污層排除 `20210609_S2_15RVM` 的敏感度結果。
- 對每個 seed 計 H-A−K2、H-B−K4、H-B−H-A、K4−K2。以 S43／S44 為主判讀，S42 作歷史小試敏感度。K4−K2 僅描述。
- GoM 摘要寫出後，沿用各組凍結的 FP32／TTA 算子推論臺灣 24 景。臺灣以 Taiwan24 pooled OilIoU 為主要描述指標，列完整九項，並列大林 2 景／其他 22 景和原 19 景／新增 5 景。沿用既有標註多邊形外背景及無效像素規則。GoM 判讀與模型選擇不依賴臺灣 GT。
- 交付每個 run 的 pooled 九項（OilIoU、precision、recall、F1、mean IoU、TP、FP、FN、TN）、訓練總耗時、每 VE 步數、驗證秒數、顯存、臺灣推論耗時、三頁 Excel 與 W&B 結果表。交付前用混淆計數核對指標。W&B 群組沿用 P58／P59，P68 的輸出路徑和報表識別本次新 run。

## 6. 事前判準

H-A−K2、H-B−K4、H-B−H-A 各自用 **GoM VAL S43／S44 配對差值**，依下表順序判讀。差值為前者減後者。

| 標記 | 條件 |
| --- | --- |
| `inconclusive_collapse` | 任一相關 run 的 best pooled recall 或 pred/GT ≤ .01，報告保留該 seed。 |
| `exploratory_favors_first` | 兩個 seed 的 Δmacro-3 均 > 0、平均 ≥ +.03，且小／中／大各層平均差均 ≥ −.03。 |
| `exploratory_favors_second` | 兩個 seed 的 Δmacro-3 均 < 0、平均 ≤ −.03，且小／中／大各層平均差均 ≤ +.03。 |
| `inconclusive_or_size_tradeoff` | 其餘情況，逐層列出差值。 |

門檻供探索性判讀。設定、雜湊、前檢、smoke、exposure、計分或報表任一失敗即停止。遇失敗維持原 seed、loss、模型與門檻。
