---
date: 2026-12-21
type: experiment
stage: supervised
status: completed
tags: [p94, vscp, copy-paste, augmentation, native-context, small-oil, gom-source-only, single-seed, caliber]
validity: current
---

# P94 Same-scene VSCP（S42）：早停結案，「值得補 S43／S44」，增益是小 bin 重新分配

> 結果卡（7–9）。設計與凍結門檻見 [[20261220_P94_SamesceneVSCP_三方共識與落點政策裁決請求]]；實驗卡正本（§8 結果、§9 判定）為 repo `analysis/p94_same_scene_vscp_20261219/CARD.md`（GT_expand commit `7f1e58f`）。
> **標籤與限制（必讀）**
> - **單 seed S42**，不宣稱 SD；S43／S44 未授權。
> - **GoM source-only 結果，臺灣未開**（臺灣評分需另行授權）。
> - 判定只到卡 §6 允許的層級：**「值得補跑 S43／S44」，不是「方法成立」**。
> - **增益是重新分配，不是全面改善**：以 pooled Oil IoU 看，本 run 比 baseline 略差（−0.008344）。報數字前必須先定口徑。
> - 結論只限此複合政策（`raw1_or_255`＋12 px 環帶＋`anchor_then_largest`＋不做色調校正／縮放／旋轉／邊界混合）。

## 設定（7 Evidence 之前）

- 做法：在原解析度 1024 GT-centric context HRDA 管線上，把一個油元件以整數位移複製到**同一個 1024 窗內**另一個可放置位置（same-scene VSCP），置於 baseline 自己的增強之前；落點政策 C `raw1_or_255`（使用者裁決並授權；政策 A 未過 3.0% 線 No-Go，其產物僅留作佐證）。236 筆 plan、seed 42、從 Prithvi EO V2 300M 預訓練權重**重新開始**（非 baseline `best.pt` 的 fine-tune），**唯一變因為 VSCP**。
- 動機（使用者 2026-12-19）：增加油污空間多樣性與像素曝光以改善小油污偵測；跨影像 copy-paste 曾因影像間亮度、色調、光譜響應不同而被使用者否決，同景複製由構造上去掉此混淆。
- 對照：`train_native_S42`（native context 純監督 baseline，best VE5、macro-3 0.381962）。兩者選模端點同為 GoM VAL macro-3。
- 估計量：VSCP 複合政策的**打包效應**（落點政策、donor 規則、十道篩選閘與其常數、50/50 選用機率、每 context 一個固定版本同時變動），結果不能歸因到其中任何單一項。

## 7. Evidence / Result

**結束方式**：2026-12-21 05:03 在 **VE20 以 patience 8 早停**（2026-12-20 15:05:48 launch，pid 1782409），80,000 steps；`ok=true`、`collapsed=false`、`dose_matched_replay=true`、`stopped_early=true`。**best VE12、step 48,000**，`best_val_macro3=0.4167607839`，best.pt SHA256 `6d9462698d7e9691c3c99855746c4514cebfb09722b7247225656e895678b574`。

### 九項指標，GoM v1 VAL 30 景，pooled 像素，與 baseline 同一凍結評估算子

| 範圍 | 指標 | baseline S42（VE5） | P94 VSCP S42（VE12） | Δ |
|---|---|---:|---:|---:|
| all30 | Oil IoU | 0.545106 | 0.536763 | −0.008344 |
| | Oil Precision | 0.765398 | 0.759586 | −0.005812 |
| | Oil Recall | 0.654452 | 0.646615 | −0.007837 |
| | Oil F1 | 0.705591 | 0.698563 | −0.007028 |
| | mIoU | 0.771988 | 0.767804 | −0.004184 |
| | TP | 648,114 | 640,353 | −7,761 |
| | FP | 198,653 | 202,676 | +4,023 |
| | FN | 342,201 | 349,962 | +7,761 |
| | TN | 477,710,836 | 477,706,813 | −4,023 |
| small | Oil IoU | 0.100900 | **0.208536** | **+0.107636** |
| | Oil Precision | 0.250871 | 0.330782 | +0.079911 |
| | Oil Recall | 0.144411 | **0.360725** | **+0.216315** |
| | Oil F1 | 0.183304 | 0.345106 | +0.161801 |
| | mIoU | 0.550349 | 0.604160 | +0.053812 |
| | TP | 3,599 | 8,990 | +5,391 |
| | FP | 10,747 | 18,188 | +7,441 |
| | FN | 21,323 | 15,932 | −5,391 |
| | TN | 158,126,251 | 158,118,810 | −7,441 |
| medium | Oil IoU | 0.476113 | 0.485417 | +0.009304 |
| | Oil Precision | 0.712215 | 0.770339 | +0.058124 |
| | Oil Recall | 0.589527 | 0.567551 | **−0.021976** |
| | Oil F1 | 0.645090 | 0.653577 | +0.008487 |
| | mIoU | 0.737855 | 0.742522 | +0.004667 |
| | TP | 59,366 | 57,153 | −2,213 |
| | FP | 23,988 | 17,039 | −6,949 |
| | FN | 41,335 | 43,548 | +2,213 |
| | TN | 161,969,391 | 161,976,340 | +6,949 |
| large | Oil IoU | 0.568874 | 0.556329 | **−0.012544** |
| | Oil Precision | 0.781170 | 0.774224 | −0.006947 |
| | Oil Recall | 0.676714 | 0.664063 | −0.012651 |
| | Oil F1 | 0.725200 | 0.714925 | −0.010275 |
| | mIoU | 0.783034 | 0.776716 | −0.006318 |
| | TP | 585,149 | 574,210 | −10,939 |
| | FP | 163,918 | 167,449 | +3,531 |
| | FN | 279,543 | 290,482 | +10,939 |
| | TN | 157,615,194 | 157,611,663 | −3,531 |

**macro-3**（大／中／小三個 pooled bin IoU 的算術平均，**不是** pooled Oil IoU）：baseline 0.381962 → P94 **0.416761**，**Δ = +0.034799**。

### 實際 VSCP 使用率

- 20 個 VE 的 `{samples, has_plan, coin, effective, px_1024, px_256}` 全部與凍結 CPU 重播位元相符（含像素數），`--expect` 未曾觸發。
- 全程：320,000 samples、has_plan 26,305（8.22%）、coin 13,075、**effective 13,028＝4.07125%**、invalid 47（隨機裁切把新增油污整個裁掉而退回原版，照設計）、新增油像素 1024 共 47,361,087／256 HR 共 3,627,851。
- best 權重當下：7,795／192,000＝**4.0599%**，過 §6 劑量下限（≥2.0% 且 ≥1,000 筆）。
- 逐 bin：small 10,332／medium 2,127／large 569。逐感測器：S2 8,283／L8 4,745。凍結 VAL 算子不按感測器分層，評估側沒有 S2／L8 可分。

### 成本

| | P94 | baseline |
|---|---|---|
| wall time | 13.96 h（訓練 10.94＋VAL 3.02） | 9.08 h |
| VE 數 | 20 | 13 |
| it/s | 2.031502 | 2.030272 |
| peak reserved | 22.80859375 GiB | 22.80859375 GiB |

VSCP 每步沒有可測開銷；多出的 wall time 只是多跑七個 VE。

### 交付物

- 公版 Excel `/home/alanyh/oil_dataset/new/_p94_same_scene_vscp_20261219/P94_VSCP_S42_restructured.xlsx`（共用 exporter 三頁「資料組成／實驗指標／時間與參數」，八欄＝兩個 run × 四個範圍，每欄記錄狀態「完成」，九項＋F1-macro＋Accuracy＋背景指標齊全）。
- 報表輸入 `/home/alanyh/oil_dataset/new/_p94_same_scene_vscp_20261219/report/<run>_gomval_<scope>/{run_metrics.json, record_config.yaml, result_metrics.json}`，由 repo `analysis/p94_same_scene_vscp_20261219/report.py` 從各 run 的凍結 `val_best.json` 產出；不重跑評估、未寫入 baseline 的 run 目錄。
- W&B run `xehztons`（`oil-gt-expand/P94_VSCP_S42`）：八張九項 Table＋summary scalar＋`final/*` 差值。
- commit（GT_expand，未 push）：`7e29b31`／`486609a`／`dade459`／`bf05074`／`7f1e58f`。

## 8. 觀察與結論（判定，依卡 §6 事前凍結門檻）

- **Δ macro-3 +0.0348 ≥ +0.03 ⇒ 「值得補跑 S43／S44」，僅此而已，不等於方法成立。** §6 把單一 seed 定義成要不要擴大實驗的 go/no-go。
- 劑量下限過、未塌縮 ⇒ 比較可採。
- **「宣稱小油污改善」兩道門檻都過**：Δ small IoU +0.1076（需 ≥ +0.02）、Δ small recall +0.2163（需 > 0）。混淆矩陣上的機制：small TP 3,599→8,990、FN 21,323→15,932，代價是 FP 10,747→18,188；precision 仍升是因 TP 增長快於 FP。
- **但這是重新分配，不是全面改善**：pooled Oil IoU −0.008344、large −0.012544、medium recall −0.0220。macro-3 上升是因為三個 bin 等權、小 bin 翻倍。**報數字必須先定口徑；以 pooled Oil IoU 看，這個 run 比 baseline 略差。** 與 NC Stage 1 的 caliber 問題同型（見 [[NC原解析度1024_Stage1工程實測與記憶體]]、[[評估口徑]]）。
- **單 seed**：未宣稱 SD；S43／S44 未授權。
- **選模端點雜訊**：兩個 run 都以 macro-3 選模，比較繼承該端點的選擇雜訊；baseline 逐 VE macro-3 在 0.202–0.382 擺盪、P94 在 0.298–0.417。
- **Codex R6 殘餘風險未被本結果回答**：局部光譜相似仍無法保證廣域背景一致、跨耀光梯度的複製痕跡可能影響學習；結論僅限此複合政策。
- **臺灣未開**，這是 GoM source-only 結果；與 P87 Stage 2、NC Stage 1 不互相援引。

## 9. 知識頁影響與後續

**知識頁影響**（本次已處理）：
- [[研究問題與未解事項]]：新增一列「同景 copy-paste 能改善小油污嗎」（單 seed 證據、重新分配、待決補 seed）。
- [[模型路線總覽]]：新增 P94 一列（資料增強、單 seed、判定層級）。
- [[評估口徑]]：macro-3 小節補「macro-3 與 pooled 可反向」的 P94 實例與報數字須先定口徑。
- [[NC原解析度1024_Stage1工程實測與記憶體]]：踩坑段補 P94 launch.sh 的 CUBLAS 修補已結案，並連到 caliber 同型問題。
- [[尺度自適應_Global-Local分割]]：「本專案實測狀態」加一行 P94（同一原解析度 1024 context 管線上的資料增強單變因）。
- **作廢／勘誤：無**。vault 內沒有任何頁面寫過「copy-paste 無效」或「小油污只能靠 X」；跨影像 copy-paste 是使用者以理由否決（未做實驗），institution 現況檔 ③ 亦無此類條目（卡 §2 已查）。單 seed、增益重新分配，也不足以推翻任何既有數字。

**後續（待使用者裁決）**：依同一凍結卡補 S43／S44，或停在此；臺灣評分需另行授權。
