---
date: 2026-12-20
type: pipeline
tags: [lfmda, native-context, stage1, speed, memory, oom, engineering]
validity: current
---

# NC 原解析度 1024 context Stage 1：加速、記憶體與踩坑實測

## 定位與適用範圍

對象是 GT_expand `analysis/lfmda_native_context_20261215/` 的 Stage 1（`stage1_nc.py`，S42，`--teacher-run train_native_S44`）。診斷與加速優先序的三方共識見 [[20261217_NC原解析度1024context_Stage1慢因診斷_三方共識]]（零 GPU、收益為推估）；本頁收**之後的實測結果與工程事故**；run 結案描述與臺灣 24 景評估見 [[20261220_NC原解析度1024context_LFMDA_Stage1_S42_早停_描述性結果]]。這個 run 橫跨 VE1–2 舊碼、VE3 起 A1、VE5 起 A2＋A7、VE10 起 A3 四段碼版本，無凍結卡、launch 前 tree 不乾淨，**按制度口徑不是正式訓練**，只以描述性結果頁記錄、不當可報結果；使用者尚未裁決它算不算正式訓練。2026-12-20 14:59:22 以 patience 8 正常早停：VE 14／step 56,000，best 為 VE 6（macro3 0.3374144、step 24,000）。

## 加速方案實測

- **速度定案（12-19）**：VE6 it/s .22425959、VE7 .22396996；train 17,836／17,860 s、VAL 455.6／440.9 s、peak VRAM 24.375 GiB 不變。
- **A1（重用 teacher 特徵）有效，+13.67%**（0.19383069 → 0.22031659 it/s）；loss 連續性已驗證；FP32 老師 1024-context forward 每步 12→8 張。
- **A2（`--fast-source` 選擇性關閉梯度檢查點）否定**：早先穩態量測對 A1 僅 +1.77%（每 VE 5.20→5.08 h，36 個 VE 累計只省 4.3 h）；VE5 官方 `history.csv` 複核（A2＋A7 合計）it/s 0.22014151→0.22430080＝+1.889%，train 18,170→17,833 s，VAL 460.25→457.72 s（不受影響），peak VRAM 16.746→24.375 GiB（距 31.35 GiB 餘約 7 GiB）。推翻 agy 事前估的「A2 單獨 9–12%」。學生確有開 checkpointing（非 no-op）。
- **A7（`--low-ram-loader`）有效**：三組合計 PSS 50.37→26.8 GiB、主程序 Swap 3,622→0 MB；主因是 HEAD 版 `resume` 區域變數整個訓練迴圈存活，5.25 GB CPU bundle 全程 COW 共享進每個 worker。價值在壓低總 PSS，使存檔尖峰有 free＋swap 可退。對實驗設計中性：取樣 indices 由主程序 `PosSampler` 決定、augmentation RNG 為 `np.random.default_rng([seed, pos])`、`worker_init` 不碰亂數，workers 20→6 不改任何 batch 內容。（注意：與 Stage 2「A7＝關目標域 loss」同名不同物。）
- **A3（BF16-Hybrid teacher encoder，真取捨；12-19 20:00 使用者裁決正式採用、續跑、選擇不 commit、push 未授權）**：12-18 僅為隔離 staging（`analysis/_a3_staging_20261218/`，CPU 33/33 PASS）；12-19 20:13 另一 session 以含 A3 的碼重啟續跑，**自 VE10 起生效**（`resolved_config_resume_ve9.json` 新增 `teacher_encoder_bf16=true`、`fast_source`、`low_ram_loader`、`main_workers=6`，檔名雖為 ve9）。`history.csv` it/s 分四段：VE1–2 .193831／.193780；VE3–4 .220317／.220142；VE5–9 .224301／.224260／.223970／.223824／.223754；VE10–14 .309832／.309037／.310052／.309930／.310031；`peak_mem_gib` 自 VE5 起固定 24.375。A3 前後均值約 +38.3%。best 為 VE6，在 A3 之前，A3 未影響 best 權重。品質對照與採用裁決見 institution 現況檔 0-63 列（commit `548c48e` 之後的版本）。
  - 設計：只有凍結的 teacher encoder 走 CUDA BF16 autocast，taps 立即轉回 FP32。事前對照測 +38.58%（0.2238→0.3101 it/s）；VE10–14 正式訓練實測 +38.26%，單 VE 訓練 3.586 h vs 事前預測 3.583 h（差 0.08%），peak VRAM 24.375 GiB 不變，五個 VE 實省 6.86 h。
  - **品質代價（128 個真實 batch 對照）**：油偽標籤 pooled IoU .98777（1.21% 不一致）、油像素相對差 −0.303%、PCD loss 相對差 +0.310%（125/128 批系統性偏高）、原型 cosine 最低 .99998915。
  - **決定性教訓**：同一個 FP32 老師重跑兩次得 pooled IoU 1.000000、128/128 batch bitwise identical ⇒ 老師路徑（eval＋no_grad＋fp32_math＋`allow_tf32=False`）完全決定性。「flash-attention 非決定性可吸收 BF16 誤差」一說錯誤、已撤回；偽標籤不一致 100% 由 BF16 造成，不得推給雜訊。
  - 程式快照：W `_code_snapshots/pre_a3_fp32_20261219/`（A3 前）、`ve10_a3_20261219/`（A3 起），皆未進 git。
- **S43 全程同一版程式的實測（12-21～22）**：A1＋A2＋A7＋A3 從第一步開啟，9 個 VE 的 it/s 為 .310–.311、peak VRAM 24.58 GiB，中途沒有中斷或續跑。依據 [[20261222_NC原解析度1024context_LFMDA_Stage1_S43_早停_描述性結果]]。
- tap-only 判定不做（只值 0.131%）。

### 老師 FP32 head 慢路徑（12-23 三方共識；高度支持、尚未直接證實）
- 現象：每步 3.23 秒中約 1.0–1.35 秒花在凍結老師的 FP32 head（V3+ head 與 attention head），A3 只處理 encoder，沒有碰到它。
- 觸發條件：嚴格 FP32 卷積（`cudnn.allow_tf32=False`）× 1024 輸入 × 批次 ≥2；每張約 .33 秒，批次 1 約 .02 秒。
- 兩個反例：純監督三 seed 與 P87 的 GPU 計數器都是 0.0%（沒有 DRAM 流量也沒有張量核心）。
- 定案：第一階段 P1（老師 head 逐張跑）、P4（評估端只正規化一次）；第二階段 P3、P2。預測每步 3.23→1.93–2.23 秒，為條件式預測，以端到端實測為準。
- 依據 [[20261223_NC_Stage1與評估加速_三方共識]]。

## 記憶體與 OOM 事故（12-18～19）

- **兩次 OOM，皆在 VE 交界、checkpoint 落地之後**：第一次 03:50:31（VE3 後、VE4 第一個 `[train]` 前）；第二次 13:38:5x（VE4 VAL 存檔後、VE5 前）。證據：cgroup `oom_kill` 1→2、`memory.peak` 59.4→59.7 GiB（主機 62 GB、`memory.max` 無上限）、wandb 心跳止於 13:38:40、`finally` 三產物（`sampler_log.json`／`offset_hist.json`／`done.json`）全缺＝SIGKILL。第二次零損失：`history.csv` 13:38:41 已寫 VE4 列，`last_bundle.pt` 13:38:45 經 `os.replace` 落地（5,249,585,217 bytes、zip 2,028 entries、`testzip` 無錯、無 `.tmp`）；不是 VAL 掛掉。續跑前清掉 4 個 `PPid=1` 孤兒（預取程序＋resource_tracker），RAM available 51.9→60.2 GB。
- **worker 記憶體已飽和，非洩漏**：150 筆 PSS 取樣、五小時。fork 後首 60 分鐘 worker 總 PSS 7,058→11,057 MB（glibc arena 預熱）；之後 221 分鐘僅 +0.39 GB（約 1.8 MB/min）。先前拿初期 244 MB/min 線性外推「VE7 會逼近上限」是錯的；`MALLOC_ARENA_MAX` 無必要。
- **heap 位置**：全在 `[heap]` 私有髒頁（worker `[heap]` PSS 1,589 MB、`Private_Dirty` 六 worker 一致 1,429–1,568 MB、`AnonHugePages` 1,042 MB、`MALLOC_*` 全未設）。已排除 GDAL block cache（`GDAL_CACHEMAX`＝128 MiB，由 `train_hrda.py:43` `setdefault` 生效）與 P76 window cache。
- **存檔尖峰與 swap**：刷新 best 的 VE 要寫 `last_bundle`(5.25 GB)＋`best_bundle`(5.25 GB)＋`best_student`(1.29 GB)＝11.8 GB，未刷新只寫 5.25 GB。VE6 刷新把 swap 由 5.5 灌到 8.09 GB，VE7 之後 swap 8,189／8,191 MB 全滿；但 PSI memory full 0.00%、available 35.5 GB、`oom_kill` 仍為 2，未對 swap 採取行動（`swapoff/swapon` 風險高於現況）。
- 19:27:48 寫 5.25 GB bundle 時主程序 Swap 0→1,011 MB、6 個 worker 各約 1,010 MB，存檔完整、無 `.tmp`。

## 品質趨勢警訊（12-19 記錄；詮釋 12-20 已更正）

> **12-20 更正**：以下 GoM VAL 曲線（precision 升、recall 降、保守化）是 **source domain 上的現象**，不代表模型變差。臺灣 24 景（VE6 學生）上學生 recall 反而高於老師（all24 .7871 vs .6770、大林 .9412 vs .7319），為 UDA 應有行為；先前把它當成劣化是口徑錯置（~~標題「警訊」所隱含的「模型劣化」詮釋~~　2026-12-20 作廢：口徑錯置，見 [[corrections]]）。下列數字本身仍有效，僅作 GoM VAL 描述；臺灣結果見 [[20261220_NC原解析度1024context_LFMDA_Stage1_S42_早停_描述性結果]]。

- precision 單調升 .5777／.6008／.6928／.6571／.6620／.7402／.7780（VE1–VE7）；recall .7475／.6506／.4838／.4302／.5057／.4297／.3235（累計 −57%），pred/GT 1.294→.416。
- pooled IoU 最高仍是 VE1 的 .4834，VE7 掉到 .2961；macro3 看似持平是 medium bin（.3364→.4676）抵銷 large（.5185→.2832）。train_loss 單調降 .5844→.1311 卻換不到 VAL 改善。
- 兩個 best 口徑指向不同 VE：macro3 選 VE6、pooled IoU 選 VE1 → 報數字前先定口徑。
- VE6 small bin .1301→.1886 全部來自誤報減半（FP 17,528→8,041），recall 幾乎未動。
- 12-18 曾寫「`target_oil_cells_other` 7,924→5,873、PCD 訊號偏向大林」歸因已收回：該指標震盪，不構成單調趨勢，不得引用。
- `att_grad_rms` 自 VE1 5.507e-06 單調萎縮至 VE14 1.663e-09（僅 VE8、VE10 微升）。
- 早停後：VE8–VE14 無一刷新 best（VE13 macro3 .3143、VE14 .3210 為 VE7 之後最高，仍低於 VE6）；`teacher_frozen_unchanged=true`、`teacher_head_changed=true`、累計 `scale_drops` 25。

## PCD Detail 格規則（12-22 CPU 預篩；描述性）

- 現行 Detail 路格規則＝`majority_cells`（格內油占比 ≥75% 才算油格）。GoM VAL GT（30 景／33 ROI）當完美偽標籤時，5,639 個真油格（GT 占比 ≥.10）只有 50.6% 標成油、34.6% 成 ignore、14.8% 成背景；小油污只剩 11.0% 標成油。降格是規則本身造成，與老師好壞無關。
- 方案 1（共識 R4：僅臺灣 target、Detail 路、loss 格改 ≥10% 即油、權重＝占比，原型仍 ≥75%）在 GoM VAL 當假 target 的預篩中，假油權重占比 23.1→23.4%（+0.3 點，未過 +5 點淘汰線）（12-23 補充：這個增幅對「真油格」的定義敏感，改用油占比 ≥ .25 並去掉 15RVM 時是 12.4→19.5%，+7.1 點，不能當穩固結論）、真油格標成油 33.9→61.3%；上緣不穩（scene bootstrap 95% 區間 −0.70～+5.31）、老師漏檢 38.6%（小 72.8%）方案 1 救不了。**沒有 IoU 證據**、未訓練、未授權 GPU。細節與限制見 [[20261222_NC_PCD格規則預篩_方案1_GoMVAL_CPU檢查_描述性結果]]；方法共識見 [[20261222_NC_PCD格規則搜尋方法_三方共識]]。
- **10% 的出處**：不是論文值。2026-12-07 P85 零訓練調查時由 agy 單方提出，當時 Context 縮小 4 倍、一格 64×64 px；P85 只比了 75%／50%／10%；P86 採用 10% 的主要理由是目標域有油的批次最多（64 批中 17 批；50% 為 4、75% 為 2）。12-15 改成原解析度後一格變 16×16 px，10% 直接沿用，沒有重新檢查，也沒有單獨驗證過。
- **10% 和 25% 差別不大**：只看 S44 老師輸出、不開臺灣 GT，臺灣 24 景的油權重 10% 規則比 25% 規則多 1.2%（大林）／6.0%（其他 22）；GoM VAL 多 3.1%。
- 以上兩點的細節與來源見 [[20261222_NC_PCD格規則預篩_方案1_GoMVAL_CPU檢查_描述性結果]]「12-23 補充」。

## 雙尺度融合（12-23 CPU 檢查；描述性）

- 問題：偽標籤丟油是否出在「雙尺度融合」？S44 純監督老師、GoM VAL 33 ROI、CPU FP32 無 TTA，比較 D（只 Detail）、C（只 Context）、F（融合）偽標籤（油 p≥.90、背景 p≤.10）；判準事前寫死。
- 融合輸出幾乎等於只用 Context：像素油 IoU F .484／C .484／D .382（F−C ＝+.0005，區間 −.001～+.001）；Detail 油權重 a 在真油格平均 .029、a>.5 的格僅 7.0%。每 100 個真油格融合弄丟 7.4 格（區間 3.9～10.7，跨過事前門檻 5，**不能判定**）；假油占比 F−C ＝−.05 點。
- 每 100 個真油格的去向：兩路都沒看到 31.2、融合弄丟 7.4、75% 格規則弄丟 27.4、最後標成油 33.9；融合不是主因，較大的兩塊是 75% 規則與兩路都沒看到。方案 1（R4）只處理 75% 規則那一塊。
- 限制：只有 GoM VAL、S44 老師，**臺灣未驗證**；best.pt 以融合輸出在同份 VAL 選模、略偏向 F；小油污僅 228 格。沒有訓練、無 IoU 改善證據。細節見 [[20261223_NC_雙尺度融合檢查_S44老師_GoMVAL_描述性結果]]。

## 未解事項

- **VAL 秒數波動，確切主機端原因未定**：VAL 變慢與 A3 無關（S43 從 VE1 就開 A3，VAL 仍在 411–612 s 間跳動，沒有遞減也沒有固定跳升）。瓶頸在主機端：VAL 期間 GPU 使用率 29–55%，逐窗正規化等 CPU 工作約 309 秒/VE。各 VE 波動的確切主機端原因仍未定。「page cache 冷啟動」與「swap 搏鬥」兩個解釋仍維持已推翻（VE11 沒回落；VAL 期間 swap-in 尖峰僅 1,399 pages/min ＝ 5.6 MB/min，不足以解釋 165 秒），勿引用。依據 [[20261223_NC_Stage1與評估加速_三方共識]]。

## 踩坑紀錄

- 新訓練入口不會繼承 `CUBLAS_WORKSPACE_CONFIG`（原值 `":4096:8"`，見 `resolved_config.json` 的 `flags`）；重啟前先核對。P94 `launch.sh` 12-20 也漏匯出，已補（GT_expand commit `dade459`）。`flags` 不記 allocator 設定。
- 重啟前清 `PPid=1` 孤兒 worker，否則下一個訓練 OOM。
- 口徑同型問題：macro3 與 pooled IoU 指向不同結果，P94 同景 VSCP S42（12-21 結案）也出現——macro-3 +.0348 但 pooled Oil IoU −.0083；補了 `CUBLAS_WORKSPACE_CONFIG` 的 P94 `launch.sh` 跑完 20 VE、劑量逐 VE 與凍結重播相符。見 [[20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果]]、[[評估口徑]]。

## 變更紀錄

- 2026-12-20｜建立；自 handoff 快照搬入 12-17～19 的 A1／A2／A3／A7 實測、兩次 OOM、記憶體與品質趨勢紀錄，並補入 12-20 早停結果｜依據 [[20261217_NC原解析度1024context_Stage1慢因診斷_三方共識]]、`.agents/handoff.md` 12-19 快照、主 session 12-20 核對
- 2026-12-20｜A3 補實測採用結論（+38.26%、品質代價、決定性教訓）；品質趨勢警訊改標 source 端現象並登勘誤表；補未解 VAL 秒數｜依據 [[20261220_NC原解析度1024context_LFMDA_Stage1_S42_早停_描述性結果]]
- 2026-12-21｜踩坑段補 P94 結案的 caliber 同型問題與 launch.sh CUBLAS 修補已驗證｜依據 [[20261221_P94_SameScene_VSCP_S42_早停_值得補seed_結果]]
- 2026-12-22｜新增「PCD Detail 格規則」小節（規則降格事實與方案 1 預篩結論）｜依據 [[20261222_NC_PCD格規則預篩_方案1_GoMVAL_CPU檢查_描述性結果]]
- 2026-12-23｜新增「雙尺度融合」小節（融合不是丟油主因；臺灣未驗證）｜依據 [[20261223_NC_雙尺度融合檢查_S44老師_GoMVAL_描述性結果]]
- 2026-12-23｜定位段「不寫結果卡」與已連的描述性結果頁矛盾，改為「只以描述性結果頁記錄」｜依據 [[lint_20261223]]、[[20261220_NC原解析度1024context_LFMDA_Stage1_S42_早停_描述性結果]]
- 2026-12-23｜補 S43 同一版程式的速度與 VAL 秒數；方案 1 的假油增幅加註對定義敏感｜依據 [[20261222_NC原解析度1024context_LFMDA_Stage1_S43_早停_描述性結果]]、[[20261222_NC_PCD格規則預篩_方案1_GoMVAL_CPU檢查_描述性結果]]
- 2026-12-23｜新增「老師 FP32 head 慢路徑」小節；未解 VAL 秒數改為與 A3 無關、瓶頸在主機端｜依據 [[20261223_NC_Stage1與評估加速_三方共識]]
- 2026-12-23｜PCD Detail 格規則小節補 10% 的出處（非論文值、P85 agy 單方提出、沿用未重驗）與 10% 對 25% 的差別｜依據 [[20261222_NC_PCD格規則預篩_方案1_GoMVAL_CPU檢查_描述性結果]]
