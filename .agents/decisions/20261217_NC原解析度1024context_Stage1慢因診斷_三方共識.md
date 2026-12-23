---
date: 2026-12-17
type: decision
tags: [lfmda, native-context, stage1, speed, three-way-consensus, diagnosis]
---

# NC 原解析度 1024 context：Stage 1 慢因診斷與加速優先序（三方共識，2026-12-17）

本頁是**診斷共識紀錄**，不是凍結卡、不是結果卡：全程零 GPU 工作、未改任何檔、未動任何 process。**所有收益數字皆為推估，尚無計時歸因。**

- 對象：GT_expand `analysis/lfmda_native_context_20261215/`（使用者 12-15 交辦的「原解析度 1024 context ＋ 原解析度 256 HR crop」）。`ctx_factor=1`，context 的 model input 就是 1024（legacy／P76／P87 為 `ctx_factor=4`、input 256）；HR 仍為 256 原解析度 crop。
- 三方：Claude `claude-opus-5`/high（主持）× Codex `gpt-6.1-sol`/high × Antigravity `gemini-4-neon-xhigh`/xhigh。完整決議與六份對手原文：GT_expand `analysis/lfmda_native_context_20261215/speed_consensus_20261217/DECISION.md`（同目錄 `CODEX_R1-3.md`、`AGY_R1-3.md`、`00_BRIEF_claude.md`、`0x_PROMPT_*.txt`）。institution 現況檔 ⓪ 0-63 列記同一事。
- 呼叫紀錄：Codex CLI 0.178.0（`codex_probe.py` PASS）；agy conversation_id `2fb63555-930f-4c94-a3b9-80565b8c230d`；agy 首輪因 headless 無法批准 shell 工具而回空字串，改為停用工具重發。
- **授權經過未核對**：native 幾何老師與 Stage 1 的 launch 授權由其他 session 執行，本 session 未核對，不推測。

## 1. 實測數字

| 項目 | 數值 |
|---|---|
| NC Stage 1 S42 | 0.19 it/s（5.26 s/step、4000 步/VE，約 5.9 h/VE） |
| 同幾何純監督式 `train_native_S43`／`S44` | 2.03 it/s（1,970 s/VE ＋ VAL 約 550 s） |
| P87 legacy 256-context Stage 1 | 1.49–1.51 it/s |
| 系統側 | GPU util 97%、559 W／600 W；RAM 62 GB 用 42；swap 1／7；PSI memory／io／cpu 全 0.00；THP enabled=madvise、defrag=never |

## 2. 慢因三層

1. **幾何代價（消不掉）**：token 256→4096，attention 佔 encoder FLOPs 由 4.0% 升到 40.0%，單張 encoder FLOPs 25.6×。但純監督式 2.03 it/s 證明此幾何本身可承受。
2. **方法範圍（最大項）**：每個 training step 約 28 張 1024 影像過 encoder（老師偽標 B=4、老師原型 ctx_features B=8、學生 PCD ctx B=8、主監督 B=4、teacher_update B=4），純監督式每步只 4 張；其中 12 張為 FP32＋`allow_tf32=False`（`nc_teacher.py:69`，沿用 P77 strict_fp32 慣例）。背景：PCD 的 ctx 路不是這次新增，是 P86 `pcd_hrlr.py` 的 LR 路（LAMBDA_LR=1.0）、P87 沿用；legacy 下是 256 輸入的便宜配角，換成 native 後成為主要成本來源。
3. **可消除的浪費**：`main/prithvi_backbone.py:463-470` 與 `main/prithvi_upernet.py:331-337` 兩分支都 `out.append(x.clone())` 回傳 24 層，而本實驗走 DLV3、`feature_indices=[23]` 單 tap，前 23 層 clone 全不被使用（代價是 forward 峰值顯存與每層複製頻寬，非穩態保留）；`target.ctx` 同一步被 encode 兩次，而老師 encoder 全程凍結（`ff_common.py:149`：只有 `head.*` 可學）。

**資料前處理與 I/O 不是瓶頸**：改這段不會變快；降 worker 只省 RAM。

## 3. 收斂後優先序

1. tap-only（只保留需要的層）——嚴格等價。
2. A1 重用同一步已得的 target teacher tap，FP32 老師 12→8 張——嚴格等價。
3. A7 workers 20→6＋`gc.freeze()`——嚴格等價，只省 RAM 不省時間。
4. A2 先試選擇性 checkpointing，拆微批列後續——需數字。
5. A3 BF16-Hybrid：只有凍結 encoder 走 BF16、出口立即轉回 FP32，head／融合／偽標門檻／EMA 原型全程 FP32——改數值，需數字＋使用者授權。
6. A4 降級版有限 cache——需數字。
7. A5 VAL ctx_batch 2→4/8——需數字。
8. A6 退回 P77 單路 PCD 或降低原型更新頻率——**改方法本身，退回使用者裁決**。

明確不建議：`torch.compile`；改 batch size／steps_per_VE。

## 4. 已核實而否定的假設（避免重複討論）

- teacher_update 被壓成 FP32：否。
- PCD 與主監督的 source 重複 encode：否（兩條不同資料流）。
- 512 target views 會循環、可開跑前預算全部 tap：否（position=step*4 在完整母池 permute，512 是 preflight 稽核規模）。
- 迴圈內有 `empty_cache()`：否。
- 改 workers 會變動增強 RNG：否（worker_init 只設執行緒數，增強 RNG 是 `np.random.default_rng([seed, position])`）。

## 5. 主持方自我更正（如實記錄）

- Claude 一度推論廢 clone 會保留到 backward、使 gradient checkpointing 失效；經 Codex 指出 tap 取出後前 23 層即可釋放，已撤回。
- Claude 在核對完成前就認同 agy「改 workers 會變動增強 RNG」並把該錯誤傳給 agy；R3 已更正，agy 接受並把 A7 改回嚴格等價。

## 6. 殘餘分歧

- A2 與 A3 先後：Codex 主張不改數值者優先；agy 主張 A3 是撤掉 A4 後唯一超過 1.5× 的槓桿、A2 單獨只值約 9–12%。
- 可壓縮幅度：agy 修正後嚴格等價組合 1.25–1.45×、加 BF16 2.0–2.6×，硬下界約 1.9–2.1 s/step；Codex 不背書任何倍率；三方一致 4× 不成立。
- 老師那 12 張 FP32 落在哪個 attention backend（FlashAttention 不支援 FP32）：未證實。

## 7. 停跑建議（三方一致）

現在先讓它繼續跑，不因尚未驗證的加速推估停掉。agy 補充並獲採納：單卡已被此 run 佔用且使用者禁跑 GPU，不可能在停跑前先取得 tap-only／A1 的實測省時；建議續跑期間在 CPU 完成寫碼與續跑核對，待 VE1 存檔（10:41 起算約 5.9 h）後再請使用者授權短時 GPU 歸因。例外：若使用者決定走 A3（BF16）或 A6（砍 ctx 路）這類無法無損續跑的方向，現在停比跑完 VE1 少虧約 4.8 小時。

**待使用者決定**：停跑與否、A3 數值改動授權、A6／降原型更新頻率裁決。
