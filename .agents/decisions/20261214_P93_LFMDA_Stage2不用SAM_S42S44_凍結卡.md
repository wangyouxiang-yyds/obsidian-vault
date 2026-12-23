---
date: 2026-12-14
type: decision
tags: [p93, lfmda, stage2, no-sam, lrh, attribution, frozen, s42, s44]
---

# P93 LFMDA Stage 2 不用 SAM（只關 SAM／LRH）S42／S44：凍結卡（步驟 1–6）

> 本頁照錄 repo 正本 CARD.md（不改動門檻）；第 7–9 步結案時寫入結果卡，不回頭改本卡。
> - 正本：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/p93_stage2_noSAM_20261214/CARD.md`；repo commit `7e42c86`（GT_expand 本機，未 push）。
> - launch：2026-12-14 23:59，`run_p93.sh`（PID 132806，W&B S42 `9rwzg4kg`）；順序 S42 → S44 → 臺灣預測 → 一次評分；預計 2026-12-15 約 07:00 結束。產物 `/home/alanyh/oil_dataset/new/_p93_stage2_noSAM_20261214/`，log `p93_chain.log`；中斷時重跑 `run_p93.sh` 自動 resume。
> - 使用者 12-14 授權覆寫 P89 D-BN 對 Stage 2 訓練的暫停，範圍只限本卡 2 個 run。
> - 論文對應：LFMDA Table X 的 τf=1.0（論文寫明此時 LRH 退化成一般偽標產生方式）。Table VII 的「Self-training」與「Self-training + LRH」（皆無 PCD）仍未跑、未授權。
> - 相關：[[20261213_SAM替代方法_三方共識定稿]]（歸因探針 A1「關 SAM」）、[[20261212_P91_雙尺度SAM接入LFMDA_Stage2設計]]。

# P93 LFMDA Stage 2 不用 SAM（P87 流程只關掉 SAM／LRH）— 九步驟卡 1–6

- 實驗編號：P93；凍結日期：2026-12-14；事後補寫：否；取代哪張卡：無
- 主持：Claude（單邊；使用者未要求協商）
- 程式：`p93_stage2.py`、`p93_eval.py`、`run_p93.sh`、`test_p93_cpu.py`（凍結 commit 見 git log）
- **使用者授權與覆寫（2026-12-14）**：
  - 主持提問：「要我解除 P89 對 Stage 2 實驗的暫停，寫好並凍結實驗卡，等 GPU 空出來後跑這兩個 run，最後用臺灣 GT 評分嗎？」
  - 使用者原話：「我覺得可以幫我補補看吧，感覺現在是一個好的時機」。
  - 覆寫 P89 依 D-BN 閘對 Stage 2 訓練（Card 2）的硬暫停。範圍只限本卡 2 個 run；P89 結論本身不改。

## 1. Objective

弄清楚 P87 Stage 2 讓臺灣「其他 22 張」變差，有多少來自 SAM／LRH，多少來自自訓練的其他部分，以決定後續要改 SAM 還是改自訓練本身。

## 2. Problem

- P87 Stage 2 後，其他 22 張 Oil IoU 從交接點 .366／.392 掉到 .158／.250（S42／S44），差 .208／.142。
- Stage 1 → Stage 2 同時改了自訓練、SAM／LRH、來源 loss（Tversky→CE）、來源 batch，無法歸因。
- 本專案從未跑過關掉 LRH 的 Stage 2。P91 換成較保守的雙尺度 LRH 後回升 +.087／+.032，仍低於交接點。

## 3. Research Question

P87 Stage 2 只關掉 SAM／LRH，其餘不變，step 6000 學生在臺灣其他 22 張的 pooled Oil IoU，能收回多少 P87 的下降？

**已否定路線檢查（R6-1）**：P89 關閉的是「用原版 SAM AMG 改善偽標」；本卡是把 SAM 拿掉的對照，不是再試 SAM。對應 LFMDA 論文 Table VII 有沒有 LRH 的比較，但起點含 PCD，論文沒有完全相同的一列。

## 4. Hypothesis

Claude 預期：**其他 22 張回升，但仍低於交接點**，判定多半是「不可判定」或「SAM 不是主要來源」。理由：
- P87 的 LRH 只在 11.5% 的步改標，擦掉選出油的 6.0%。
- P91 雙尺度 LRH 平均收回下降的 34%。
- P90 離線結果：不用 LRH 與雙尺度的偽標 IoU 幾乎相同（.395 對 .391）。

反向可能：擦油的步集中在少數其他 22 張場景，經兩輪軟標累積放大，拿掉後大幅回升。

## 5. Method

- **P93_S42／P93_S44**：
  - 起點：P87 同 seed 的 `stage1/best_bundle.pt`（SHA `cbe6457bef78…`／`2e3c1f1ccce3…`），與 P87、P91 相同。
  - `p93_stage2.py` 包裝 P87 `stage2_train.py`，只把 `FF.lrh_valid` 換成「選標結果原樣使用」（無效像素仍為忽略）。CPU 測試確認等同「LRH 沒有任何區域」。
  - P87 的區域快取仍由原 loader 讀入以保持資料路徑相同，但不進入任何標籤。
  - 參數同 P87：steps 6000、switch 3000、warmup 1500、`--val-at-start --teacher-val`，不用 `--sdpa-math`。
  - 註：`resolved_config.json` 仍會印出 P87 的 `lrh_percent .95`，本卡未使用；以 `stage2_p93.json` 為準。
- **對照組與 estimand（R6-2）**：
  - 主對照：`P87_S{42,44}_S2_step6000_student`（有 SAM／LRH），同 seed 配對。
  - 次對照：同 seed 的 Stage 1 交接學生。描述：P91（雙尺度）。
  - 對照用 P87 已存的臺灣預測重新計分，必須與 P87 紀錄相同。
  - 主指標：臺灣 Oil IoU，`_kind`＝recon（P87 `EP.OP`）；run 內像素加總，分「大林 2 張」與「其他 22 張」。
  - GoM：VAL macro-3，取 step 6000。
- **兩組間的不同**：只有 SAM／LRH 這一步。但偽標改變會經原型 EMA、老師更新與第二輪軟標累積，量到的是這條路徑的總效果。P87 的注意力運算不逐位元可重現（P89 D-DET），所以 run 間差異也含非決定性，本卡沒有重複 run 可估其大小。
- **評估**：兩 seed 都訓練並預測完後，才一次讀臺灣 GT 計分。九項指標照 `templates/result_reporting.md`。

## 6. Expected Evidence（數字門檻，R6-3）

其他 22 張 pooled Oil IoU：Δ_s = P93 − P87 終點；D_s = 交接點 − P87 終點（.208／.142）。Δ̄、D̄ 為兩 seed 平均，se = |Δ_42 − Δ_44|/2，收回比例 = Δ̄/D̄。

- **SAM 是主要來源**：Δ_42 > 0、Δ_44 > 0、Δ̄ > 2·se，且 Δ̄ ≥ D̄/2（約 +.088）。
- **SAM 不是主要來源**：Δ̄ + 2·se < D̄/2，包含變差。
- **不可判定**：其餘情形，逐項列出未達原因。

同時事先固定的兩項副判讀（不改上面的判定）：
- **拿掉 SAM 有沒有實務改善**：兩 seed Δ > 0、Δ̄ ≥ +.03、Δ̄ > 2·se（同 P91 門檻）。
- **自訓練不用 SAM 是否仍有害**：各 seed 對自己的交接點套用 P87 §6 judge（support／negative／undetermined 與塌縮旗標）。

描述（不參與判定）：大林、全 24、老師、與 P91 的差、每步偽油量、階段特徵圖的第 (d) 張。

限制：兩個 seed；臺灣 GT 為非盲、重複使用的測試集。

中止與預算：
- 非有限 loss 崩潰：記錄，不重跑（除非是程式錯誤）。程式錯誤或主機中斷：從 `ckpt_latest` resume 並記錄。
- 每 seed Stage 2 約 2.5–2.6 h（P87 實測），臺灣預測每 seed 學生＋老師約 0.8 h；合計約 6.5–7 h。
- smoke（S42，40 步、`--switch 40 --warmup 10 --val-scenes 1`，12-14 23:13–23:47，EXIT=0）：
  - 40 步的訓練標籤全部等於選標結果；source／target 資料列與 P87 S42 逐步相同；step 0 的選標與四個 loss 與 P87 完全相同；r0 軟標的油機率總量 24 景與 P87 相同。
  - P87 同樣 40 步中，LRH 在 step 2、10、11、38 改過標。
  - 評分程式以 P91 已評分的預測試跑，與 P91 紀錄逐項相同。
  - GPU 記憶體峰值 9.5 GiB；一輪軟標約 31 分鐘。
