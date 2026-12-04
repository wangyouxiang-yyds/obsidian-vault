---
date: 2026-12-02
type: experiment
stage: supervised
status: completed
tags: [p77, lfmda, pcd, hrda, teacher-student, v3plus, taiwan-non-blind, undetermined]
validity: current
---

# P77 LFMDA Stage 1（HRDA 師生 PCD-enc，P76 stem V3+ 底座）：結果（undetermined）

> 結果卡（7–9）。判定只依凍結卡 §6（GT_expand `analysis/p77_lfmda_hrda_teacher_student_20261130/CARD.md`，FROZEN v1，commit 3ef3d87）；vault 內的底座裁決與啟動紀錄見 [[20261201_P79_V3plus_tap5反卷積_設計草稿討論_使用者裁決與agy審查]] §11–13。**單一 run（S42）對歷史參考 P76 S42；臺灣為重複使用的非盲開發集**，不參與選模。

## 7. Evidence / Result

**設計**：老師＝P76 S43 best（凍結、FP32）；學生＝P76 配方 S42 冷啟動；λ=1 PCD-enc（HR encoder 第 23 層、16 px 格、溫度 .3、EMA .99）；參考＝歷史 P76 S42（臺灣預測於本鏈重算）。**G5 未過**（其他 22 張陽性足跡 14 ＜ 16），使用者覆寫「照跑」，報告須揭露；偽油格約 70–90% 來自大林兩景。

**執行**：2026-12-02 10:38 啟動（tmux `p77`），訓練 10:43–19:51，臺灣推論 P77 20:16、REF 20:41，decide 20:41:48，EXIT=0。W `/home/alanyh/oil_dataset/new/_p77_lfmda_hrda_teacher_student_20261130/`（`train_P77_S42/train_complete.json`、`eval/decision.json`、`eval/ref_check.json`、`eval/taiwan_per_scene.csv`）。

**訓練**：40,000 步、VE10 早停；best 在 VE2（step 8000），GoM VAL macro-3 .352（REF P76 S42 .339，Δ +.013；REF best VE4 step 16000）。PCD loss .107→.057，40,000 步皆有 PCD loss；老師狀態全程未變（`teacher_state_sha256` 核對通過）。VE2 後學生漸保守（VE10 recall .39、pred/gt .64）。速度 2.3 it/s（P76 為 4.46）；驗證因記憶體不足（20 訓練 worker＋6 PCD 預讀 worker 吃滿 62 GB、swap 用盡）由約 9 分鐘拉長到 25–49 分鐘。下次建議預讀 worker 6→3（已驗證預讀與逐步讀逐位元等價，結果不變）。

**參考資格**：`ref_check` PASS（24 檔重算與 P76 自有預測逐陣列相同）、G2 source parity PASS。

### 臺灣 24 張（HRDA slide、TTA、FP32；pooled OilIoU；來源 `eval/decision.json`；只分大林 2／其他 22，全 24 為合計 TP／FP／FN 重算）

| 範圍 | P77 Oil IoU | REF（P76 S42） | Δ | P77 P／R／pred/gt | REF P／R／pred/gt |
|---|---|---|---|---|---|
| 其他 22 | .373 | .337 | **+.035** | .522／.566／1.08 | .404／.671／1.66 |
| 大林 2 | .271 | .627 | **−.356** | .587／.334／.57 | .712／.839／1.18 |
| 全 24 | .319 | .477 | −.159 | .550／.431／.78 | .557／.769（來源檔） |

無塌縮（P77、REF 在 GoM／全 24／其他 22 皆未塌縮）；macro-3 護欄、pred/gt、無新增塌縮護欄皆過，**大林護欄（Δ ≥ −.05）未過**。

**逐景（`eval/taiwan_per_scene.csv`，只報不判）**：其他 22 的增益幾乎全來自 FP 減少，集中在少數景：帛琉 20230724 L8 50QRL 一景 +.324（FP 約 −99k）、51QUD 20260522 +.094；22 景中以 |Δ|>.01 計約 11 景下降、5 景上升；50QR 20260529 .569→0、50RPN 20261001 .305→.040。大林兩景 .635→.296、.618→.245。

### 判定（CARD §6 機械規則）

**`undetermined`**。其他 22 Δ +.035 已過 +.03 門檻，但大林護欄（Δ ≥ −.05）未過（−.356），故不能判 `worth_paired_validation`；亦未達 pilot 負向（其他 22 Δ ≤ −.03）。

## 8. 解讀（解讀，非判定）

PCD 讓學生在臺灣整體變保守：其他 22 靠砍 FP 拿到 pooled 增益、多數景 TP 下降；大林大幅漏判（recall .839→.334）。PCD 目標油格約 70–90% 來自大林兩景，卻是大林受損最重。單一 seed，臺灣為重用的非盲開發集，GoM macro-3 差（+.013）在 seed 雜訊內。**不建議據此排配對 CTRL**；後續方向待使用者決定。

## 9. 知識頁影響

- [[LFMDA]]：改寫 P77 段（由「準備中」改為已結案結果）、已有結果表加一列、變更紀錄。
- [[研究問題與未解事項]]：「光學自訓練可穩定增益嗎？」列追加 P77 結果；變更紀錄。
- 作廢：無（沒有既有結論被推翻；P77 前述「準備中、未 launch」為進度敘述，已被改寫）。
- 其他：[[Prithvi_DeepLabV3]]（V3+ 底座句）無新證據，不改；[[評估口徑]] 無變動。

## 10. 事後診斷（2026-12-02 晚，使用者授權）

判定 `undetermined` **不變**。來源：GT_expand `analysis/p77_diag_20261202/DIAG.md`（commit b64e074）；產物 W `/home/alanyh/oil_dataset/new/_p77_lfmda_hrda_teacher_student_20261130/diag/`。

**更正前文兩點**
- §7／§8「其他 22 有增益」不成立：P77 其他 22 .373 落在 P76 三 seed .337–.399 內，且不加 PCD 的 D1 為 .343，Δ +.035 屬 seed 變異。
- 「學生越練越保守是 PCD 造成」不成立：P76 S42 自身後段 GoM recall 也下降（VE10 .34）。

**D1（λ=0 重跑）**：照 P76 S42 配方、λ=0 重跑到 step 8000（P77 best 同步數），不上 W&B。Flash attention backward 非決定性，為重複 run、非逐位元重現（VE1 macro-3 .327 vs 原 .288）。臺灣（讀 GT）：

| 設定 | 大林 2 | 其他 22 | 全 24 |
|---|---|---|---|
| D1（λ=0，step 8000） | .748 | .343 | .567 |
| P77 best（λ=1） | .271 | .373 | .319 |
| REF P76 S42 best | .627 | .337 | .477 |

大林崩壞是 PCD 造成，不是早期 checkpoint。

**D2（HRDA 融合拆 LR-only／HR-only／attention）**：FP32、無 TTA、不讀 GT，與封存預測一致率 99.6–99.8%。大林漏判區（REF 判油、P77 判背景，約 54 萬 px，兩景）平均 margin（>0 為油）：

| 設定 | HR margin | LR margin | attention |
|---|---|---|---|
| P77 | +13.9／+13.5 | −7.0／−6.9 | .05 |
| D1 | −11.6／−14.5 | +6.7／+5.4 | — |
| REF | +6.3／+2.6 | +14.2／+11.4 | — |

PCD 讓 HR 分支在大林油上變對，但 LR context 分支翻成背景；大片油內部 attention≈.05，融合≈LR，故整窗漏判、邊界呈窗格矩形。1001 50RPN 同型；20260529 50QRK 在 D1 也漏（seed／checkpoint 變異，非 PCD）。

**未證實**：LR 為何翻。假說：PCD 只約束 HR 尺度（原解析度 256 crop）的 encoder 特徵，encoder 由 LR／HR 共用，臺灣 LR 尺度（1024 降 4×）無約束而被帶偏；臺灣目標格 99.5% 為背景，PCD 對臺灣主要是拉向背景原型。

**限制**：D1 僅一次重複 run；大林 GT 非盲。

## 11. 修復 A 階段摘要（2026-12-03）

判定 `undetermined` **不變**。零訓練、不讀臺灣 GT 的 A 診斷已於 12-03 00:00–01:02 執行（使用者 12-02 晚授權照共識執行；B 未執行）。三方判讀（R7 ACCEPT）：RC2 未達；RC1 不可判定（A3 交叉模型 GoM VAL macro-3 約 .005，不可採信）；RC3 僅 step 0 局部達線（27.4%，step 8000 為 1.2%），早期裁切與 LR 翻轉的因果未立。建議不進 B（資源配置決策，非已證明修法無效），待使用者裁決「收線轉 Rank 1／2」或「兩組配對 M1」。細節見 [[20261202_P77修復_三方共識_A診斷B單一修法]] §7；來源 GT_expand `analysis/p77_diag_20261202/A_REPORT.md`（a1bb0b4、c13e0f9）。P77 三頁 Excel 尚未製作。

## 12. 第一步：S44 配對（12-03）

判定 `undetermined` **不變**（事後診斷不改凍結判定）。使用者 12-03 說「先不要收線」並授權第一步：學生 S44（跳過 S43，與老師同 seed）λ=0 vs λ=1 兩組只差 λ、皆停在 VE2（step 8000，P77 S42 best 所在）；λ=1 用 P77 原 trainer、老師 P76 S43、PCD_SEED 42；外層只改 seed、關 W&B、預讀 worker 6→3（批次內容不變）。臺灣用凍結算子（HRDA slide、TTA、FP32、batch 32），讀了臺灣 GT（非盲）。commit 2727f70（腳本 5d315ed），07:56–10:46；來源 GT_expand `analysis/p77_diag_20261202/S44_RESULT.md`。

| 模型 | 大林 | 其他22 | 全24 | 大林 R | 其他22 pred/gt | GoM macro-3 |
|---|---|---|---|---|---|---|
| S42 λ=0（D1，VE2） | .748 | .343 | .567 | .961 | .94 | .325 |
| S42 PCD（P77 best＝VE2） | .271 | .373 | .319 | .334 | 1.08 | .352 |
| S44 λ=0（VE2） | .736 | .342 | .543 | .997 | 1.44 | .315 |
| S44 PCD（VE2） | .115 | .378 | .248 | .125 | 1.14 | .287 |
| P76 S44 best（歷史） | .605 | .399 | .505 | .728 | 1.21 | — |

判讀：
1. 大林崩壞在第二個 seed 重現且更嚴重：同 seed 配對 −.62（S42 為 −.48）；λ=0 兩 seed 大林都約 .74。
2. 其他22 同 seed 配對 +.036（S42 為 +.030），兩 seed 同號，但 n=2、臺灣非盲，不算增益證據。
3. PCD 兩 seed 都讓模型變保守（其他22 pred/gt 下降、大林 recall 大跌），與「臺灣目標格 99.5% 背景、PCD 拉向背景原型」假說方向一致，尚未證實；哪個實作因素造成仍未定。
4. GoM macro-3 在 VE2 一升一降，看不出 PCD 對 source 的一致影響。

下一步（第二步）：在 S42 上一次只改一個實作因素（分開裁切／λ 暖身／背景降權），待使用者授權並再確認 HR-PCD 的 G5 覆寫。GPU 空閒。

§12 之後：12-03 路線 X 三方共識與 S44 分流（S1，僅參考；Δ大林 −.621、LR_flip 重現、Δ其他22 +.036）見決策卡 [[20261203_P77_PCD本體修繕路線X_三方共識]] §9；上段「下一步（第二步）」已被路線 X 取代。

## 相關頁面

[[LFMDA]]、[[Prithvi_DeepLabV3]]、[[20261130_P76_P71加V3+像素stem三seed_inconclusive_結果]]、[[20261202_P79_V3plus_tap5反卷積三seed_inconclusive_結果]]
