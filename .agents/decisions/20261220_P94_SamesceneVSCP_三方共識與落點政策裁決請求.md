---
date: 2026-12-20
type: decision
tags: [p94, vscp, copy-paste, augmentation, native-context, three-way-consensus, decided, policy-C, frozen-card-1-6, authorized-not-launched]
---

# P94 Same-scene VSCP 資料增強：三方設計共識與落點政策裁決（使用者已裁決採政策 C）

- 日期：2026-12-20（臺北）
- 狀態（2026-12-20 更新）：**實驗卡 §1–6 已凍結（2026-12-20）、使用者已裁決採政策 C、已授權、未 launch、等 GPU**（等 NC Stage 1 S42 PID 1391077 結束）。本頁原為「裁決請求」，檔名沿用原名（改名須使用者同意，故未改）；請以本節與下方「使用者裁決」為準。本頁是設計共識與裁決紀錄，不是凍結卡本體（凍結的實驗卡為程式目錄內 `CARD.md`）、不是結果卡；未動 GPU、未改任何 baseline 檔案。
- 以下「待裁決事項」「後續」兩節保留原文作為裁決當時的選項紀錄，已被「使用者裁決」取代。

## 使用者裁決（2026-12-20）

- **採政策 C `raw1_or_255`**（放寬，允許複製體與 12 px 環帶落在未標註 raw255 區）。使用者原話：「好啊那就用C吧，但就是先計劃好，等現在這個實驗結束在安排進行」。
- **授權範圍**：已授權啟動 P94 S42，但**必須等現在占用 GPU 的 NC Stage 1 S42（PID 1391077）結束**才排程，不得中斷既有 run。
- **政策 A `raw1_strict` 的產物保留為佐證，不屬於本實驗**：其有效合成僅 0.879%、大型元件 0/58，未過事前凍結的 3.0% 進場線。
- **凍結後補做的一致性處理**（可重現性紀錄）：發現 manifest 內記錄的 `vscp_core.py` SHA 落後程式一版，於是用現行程式重建 manifest 比對——**236 筆 plan 位元完全相同、遮罩 npz SHA 相同**，只有記錄的 SHA 欄位不同，證明後續程式改動未改變篩選行為。已換上 SHA 正確的 manifest，並重生 config、重跑決定性重播與全量 CPU 測試。
- **啟動程序**：`analysis/p94_same_scene_vscp_20261219/launch.sh`，內含三道前置閘——(a) P94 及其 import 的 `nc_common.py`、`train_nc.py`、`p76_v3plus_p71_20261129/` 必須全部已 commit；(b) GPU 必須空出（>2 GiB 即拒絕）；(c) 先跑 4 步 smoke——再以 `--expect` 釘住每 VE 的 VSCP 劑量正式啟動。預估 9.1 小時（若如 baseline 在 VE 13 早停）至 28 小時（40 VE 上限），peak reserved 22.8 GiB。

## 一句話

在 NC 原解析度 1024 context 純監督流程上，把同一張 1024 窗內的一個完整油污連通元件以整數平移複製到窗內另一個合格海面位置（保留原油），接在既有 RRC/D4 增強之前；GoM source-only、單 seed S42、從 Prithvi 預訓練權重重新開始；唯一變因為 VSCP。

## 對照

`train_native_S42`：GoM VAL macro-3 = **0.381962**（best VE 5 / step 20,000；small .100900 / medium .476113 / large .568874；pooled .545106）。已逐欄核對 `resolved_config.json`，batch 4、4000 steps/VE、max 40 VE、patience 8、head LR 5e-5、backbone LR ×0.1、wd 1e-3、Tversky α.3/β.7、loss 0.9 fused + 0.1 HR、seed 42、AMP 全部相同。

## 三方共識

Claude Code（主持）× Codex `gpt-6.1-sol` high × Antigravity `gemini-4-neon-xhigh`，共六輪。Antigravity 第 4 輪 ACCEPT / BLOCKING []，Codex 第 6 輪 ACCEPT / BLOCKING []。

Codex 列為本案最大殘餘風險並經主持方接受：「局部光譜相似無法保證廣域背景一致，跨耀光梯度的複製痕跡可能影響學習，結果須限定為此複合政策的效果。」

## 篩選規則（十道硬閘）

G 幾何／A 油落點標籤／R 12 px 環帶標籤／V 六波段有效／Q QA 雲（膨脹 12 px）／W 固定水面 DN 上限＋粗陸域＋L8 water bit／B 亮端 p99.5／D 暗端 p0.5／E 紅邊 B8A−B04／S 光譜（參考環帶距離 ≤40 DN、逐波段 |Δmean| ≤60 DN、sd 比 ≤2）。12 px 安全環帶。油污與環帶像素必須全部落在合格海面。

## 待裁決事項（原裁決請求，已於 12-20 裁決為政策 C）：落點政策二選一

- **政策 A `raw1_strict`**（照使用者原文「排除 raw255 未標註區域作為貼上位置」）：合格 context 52/588 (8.8%)、有效合成 0.879%、**大型元件 0/58**、L8 僅 4/129 → 未過事前凍結的 3.0% 進場線，判 **No-Go、不啟動**。
- **政策 C `raw1_or_255`**（放寬，允許油污與環帶落在未標註區）：合格 context 236/588 (40.1%)、有效合成 4.080%、三個 size bin 與兩個感測器皆有樣本 → 過線。代價：複製體可能坐在標註者沒看過的背景上，而 baseline 的 `pixel_mapping` 已把 raw255 當非油計分。

## 已完成的驗收

- Phase 0 全量 588 正 context 盤點；決定性重播 640,000 sample。
- CPU 測試 17/17 PASS：含 236 筆 plan 全量重篩零違規、強制回退位元等價案例 `(idx, pos) = (65408, 14)`、`--no-vscp` 與抽中原版皆位元等價、pair permutation 未變。
- 33 組預覽全部目視判讀，陸域／雲／有效性違規 0 件。

## 未完成

GPU smoke 未跑：RTX 5090 被 PID 1391077 的 NC Stage 1 S42 占用 25.6 GiB（裁決後 launch 已獲授權，但須等該 run 結束，由 `launch.sh` 先跑 smoke）。

## 程式與產物

- 程式：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand/analysis/p94_same_scene_vscp_20261219/`（`CARD.md`、`vscp_core.py`、`build_manifest.py`、`vscp_dataset.py`、`train_vscp.py`、`simulate.py`、`preview.py`、`test_cpu.py`、`make_config.py`、`phase0.py`）。
- 產物：`/home/alanyh/oil_dataset/new/_p94_same_scene_vscp_20261219/`。

## 已知侷限（日後引用須附）

1. 光譜最相似排序系統性偏好近距離落點：位移量 p10/p50/p90 = 36 / 155 / 475 px，82/236 筆位移 <100 px（視覺上是緊鄰的複製影）。v1 未加最小位移約束。
2. 12–100 px 外圍環帶落差 p50 7.2 DN、p90 55.4 DN，>60 DN 者 23/236 (9.7%)，與位移量正相關 r=0.35。第一版不做色調校正的已知痕跡。
3. S2 的 `MSK_CLASSI_B00.jp2`（60 m）無雲影與水體旗標，實測在兩個明顯有小積雲的窗標記 0 個雲像素；實際擋下雲的是固定 DN 上限（其中一窗 19,084 px 超標）。L8 的 `QA_PIXEL.TIF` 完整（含 fill/cloud/shadow/cirrus/water）。
4. 規模偏差：元件合成成功率 小 805/1775 (45.4%)、中 82/196 (41.8%)、**大 14/58 (24.1%)**。
5. 整個訓練流的油像素曝光只增加 **+2.08%**（政策 C）；真正的改變是 4.08% 的樣本（正樣本的 19.95%）出現在新位置。

## 後續（原文，已被「使用者裁決」取代）

使用者裁決政策 A（No-Go 結案）或 C，並另行授權 launch（含 GPU smoke，須待 GPU 空出：P94 需 22.8 GiB，無法與現役 NC Stage 1 並行）。裁決前不凍結實驗卡。

## 執行紀錄（2026-12-20）

- P94 S42 於 **2026-12-20 15:05:48** 依 `launch.sh` 啟動（pid 1782409、W&B run `xehztons`），政策 C `raw1_or_255`；NC Stage 1 S42 已於 14:59:22 早停結束、GPU 空出。
- 三道閘通過：四路徑乾淨於 GT_expand HEAD `dade459`、GPU 137 MiB、smoke 4 步／1 景 VAL 通過。SHA 鏈相符（`resolved_config.json` 記 `vscp_core.py c2b8ed0e…`、`vscp_dataset.py b9ba5cc0…`、`train_vscp.py 4da9de81…`、manifest `aab9bd98914bbb71…`）。
- launch 時唯一修正：`launch.sh` 漏匯出 `CUBLAS_WORKSPACE_CONFIG`（`train_nc.py:98` 決定性閘門），第一次嘗試於 smoke 前 SystemExit；commit `dade459` 補 `:4096:8`（與 baseline `run_seed.sh` 同值，未動控制變數）。實驗卡 §7 launch 紀錄見 commit `bf05074`。
- smoke 的 16 個樣本未抽到 plan，GPU 端貼上路徑尚未實走；劑量由 `--expect` 每 VE 核對，VE1 為第一個驗收點。仍無結果、不建結果卡。
