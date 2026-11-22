---
date: 2026-11-21
type: experiment
stage: unsupervised
status: completed
tags: [hrda, uda, self-training, mic, classmix, ema-teacher, transductive, p61, single-seed, taiwan24]
validity: current
---

# P61 v2 H-A（HRDA 多解析度＋DAFormer/MIC 自我訓練）單 seed S42：結果（pilot 負向，部分結案）

> 結果卡（7–9）。設計與凍結（1–6）見 repo 卡 `analysis/p61_hrda_uda_20261119/CARD.md`（v2 凍結 commit 638cde1；vault 內未另建事前設計卡）。對照＝同幾何監督版 [[20261119_P58_HRDA式監督多解析度_不可判定_結果]]（P58 H-A S42）。單 seed，描述性之外的判定只依 CARD §6。**部分結案：H-A 已完成；H-B 暫停中，待使用者看完本結果再決定。**

## 7. Evidence / Result

**設計**：HRDA 多解析度幾何同 P58 H-A（context 512、×2、detail crop 256）＋DAFormer/MIC 式自我訓練（EMA teacher 偽標籤、ClassMix、強增強、MIC）。目標域＝臺灣 24 張 ROI 影像，只用影像（不開標註），transductive；ROI 依 GT bbox 放置（已揭露）。臺灣數字須標 transductive，不稱外部測試。

**版本**：
- v1（commit 5fa776d）VOID：H-A VE1 自我訓練鎖死（偽標籤油比例約 .50），W&B zj40rpwc 作廢，產物保留於 `W/void_v1_5fa776d/`。
- v2（commit 638cde1）：student 與 EMA teacher 由 P58 H-A best 暖啟動，其他設定不變。**estimand**＝「P58＋UDA 微調（含 source 延訓、cosine 重啟）」相對「P58 本身」；Δ 不能單獨歸因於目標域 loss。

**執行**：2026-11-20 10:48 開訓，VE21 早停（patience 8），2026-11-21 06:57 GEOM_DONE；best＝VE13。W&B hqtea6iq。W＝`/home/alanyh/oil_dataset/new/_p61_hrda_uda_20261119/HA/`（`eval/taiwan_eval.json`、`gom_result.json`、`P61v2_HA_restructured.xlsx`）。

**GoM VAL（source retention；best VE13 vs P58 best）**：macro-3 .356 vs .374（Δ −.018）；small Δ −.025、medium Δ −.031、large Δ +.001。GoM VAL 各 VE 高低交替（約 .24–.356）。

**臺灣（transductive，像素加總 IoU，best checkpoint；來源 `W/eval/taiwan_eval.json`）**：

| 範圍 | 指標 | P61 v2 H-A | P58 H-A |
|---|---|---|---|
| 大林 2 張 | oil IoU | .084 | .312 |
| | precision／recall | .084／1.00 | — |
| | pred/gt | 11.9 | — |
| 其他 22 張 | oil IoU | .006（Δ −.272） | .278 |
| | precision／recall | .006／.93 | — |
| | pred/gt | 152 | — |
| All24 | oil IoU | .014 | .295 |
| | recall／pred/gt | .97／70 | — |

last（VE21）與 best 幾乎相同（其他 22 張 .006）。

**機制證據**：偽標籤油比例 VE1 .015 → VE5 .090 → VE10 .254 → VE15 .296 → VE21 .318，單調上升（確認偏誤）；teacher 信心門檻 q 一直約 .99；mix／MIC loss 持續下降（student 越來越同意 teacher）。臺灣真實油比例約 .004，P58 在目標窗約判 .008；P61 v2 student 在臺灣判油約 27% 像素。

## 8. Answer / Finding

- **判定（CARD §6）：pilot_negative**（其他 22 張 Δ ≤ −.04；實際 Δ −.272）。
- 失敗型態不是 §6 定義的低 recall collapse，而是反方向：目標域大面積誤報（recall .93–1.00、precision .006–.084）。
- 偽標籤油比例單調上升與 loss 下降，與確認偏誤一致；v1 的鎖死（.50）在暖啟動後變成較慢的漂移（.015→.318），並未消除。
- 方法學觀察（單 seed、單幾何，僅此設定）：GoM VAL 選模看不到目標域的誤報漂移（GoM macro-3 只低 .018，臺灣其他 22 張崩到 .006）；以 source VAL 選 UDA checkpoint 在這個設定下無法防止目標域退化。

**限制**：單 seed S42、單幾何（H-A）；暖啟動 estimand 含 source 延訓與 cosine 重啟，無法拆開 UDA 損失的單獨貢獻；ROI 依 GT bbox 放置；臺灣為 transductive 使用，非外部測試。

## 9. Decision / Next

- H-B：使用者 2026-11-20 決定暫停，看完 H-A 臺灣結果再決定；以 `W/HB/HOLD.txt` 哨兵讓鏈在 H-A 後 EXIT=2 停止（預期行為；移除須使用者授權）。**補 seed、H-C 未授權。**
- 凍結卡不改；v1 作廢僅屬 P61 執行史（未曾成為被引用的結論），勘誤表不變。

**知識頁影響**
- [[尺度自適應_Global-Local分割]]：「本專案實測狀態」追加 P61 v2 H-A 行（HRDA 幾何＋自我訓練）。
- [[EUDA_IntraDA]]：已知失效與限制追加 P61 v2 H-A（DAFormer/MIC 式自我訓練的目標域誤報漂移；非 EUDA 原型，作對照邊界）。
- [[研究問題與未解事項]]：新增「HRDA 幾何＋自我訓練 UDA 能否改善臺灣」列，並含 source VAL 選模的方法學觀察。
- [[Prithvi_DeepLabV3]]、[[模型路線總覽]]：已檢查，無 UDA／HRDA 敘述需改寫。
- 被推翻的舊說法：無。

## 相關頁面

- [[20261119_P58_HRDA式監督多解析度_不可判定_結果]]、[[20261119_P59_HRDA式監督多解析度H-B_不可判定_結果]]
