---
date: 2026-11-22
type: summary
tags: [oil-spill, hrda, uda, self-training, p61, p62, p63, claude-codex]
validity: current
---

# HRDA UDA 失敗診斷與 P63 候選設計：Claude×Codex 協商紀錄

**狀態：三輪、方向一致、尚未正式收斂、全部未授權。不是共識，不是事前設計卡。** P63 無編號凍結卡、無 launch 授權；以下為協商內容與候選，不得當作已採用。

## 緣起與參與
使用者 2026-11-22 原話：「問問codex吧 你把這些問題也一起問一下他那邊怎麼說，並結束後跟我講你們兩個覺得應該要怎麼做比較好 且問題出在哪裡」。
主持：Claude Opus 5.5；對方：Codex CLI 0.171.0，requested／actual gpt-6-sol、high，session `01a20091-aa8a-7013-bd61-bc4a0d645c3e`；tokens used 回報 110,418／133,297／155,735；讀檔 probe PASS；R1 為盲提案。
相關事實卡：[[20261122_P62_使用者中止_保留產物_未判定]]、[[20261121_P62_HRDA_UDA_HB無MIC設計]]、[[20261121_P61_v2_HRDA_UDA_H-A_pilot負向_結果]]（後者在 wiki/experiments/）。

## 共同診斷（有證據程度不一，皆非定論）
- **主因是偽標籤回饋失穩，方向相反**：P61 H-A 偽油比例 .015→.318（膨脹）；P62 .0115→.0004（塌向背景）。
- 未找到明確實作 bug。
- MIC 不是共同必要條件（兩種失敗方向都有），但不能排除放大效果。
- loss 方向（Tversky 偏油、CE 偏背景）有證據、未證實。
- **τ 擋不住錯油**：由 1−q 上界計算，通過 τ 的偽油下界 VE1 92.24%、VE13 99.37%、VE21 99.72%。
- warm start 方法上有效，但使用者已否決作主方案。
- 學生 BN running stats 受 Mix 影響，影響量未驗證。

## 逐輪
- **R1**：Codex 提 warm start＋逐像素遮罩＋3 VE 停止線。
- **R2**：Claude 反駁（τ 擋不住；停止線 .2853 會誤殺 P59 VE2／3；warm start 已被否決；P59 是現成對照）；Codex 接受，要求 top-k 改逐窗上限，提 3 VE burn-in。
- **R3**：Claude 否決 burn-in（等同使用者否決的先學生後老師）與跳過無偽油窗（會移除 FP 負樣本）；Codex 接受。Codex STANCE REVISE，BLOCKING：(1) 凍結 H-B 1024 窗一致的 GoM P95 口徑、數值與有效性；(2) 凍結 ClassMix source／target CE 歸約、空集合行為與 teacher BN／EMA buffer 語意。

## 候選設計 v2（未凍結、未授權）
- **步驟 0**：CE source-only H-B 2 VE（約 45 分鐘）。VE2 recall ≤ .25：CE＋冷啟動已足以重現低召回；≥ .40：target 整包分支有額外嫌疑；其間不可判定。
- **步驟 0b**：P62 best 原 BN vs source 重估 BN 的敏感度，不開臺灣 GT。
- **P63 H-B S42**：Prithvi 冷啟動、師生第 0 步同跑、source Tversky、ClassMix、強增強、無 MIC；target 偽標籤 argmax 且 p ≥ .968，其餘 ignore，不用 q；逐窗油面積上限 = GoM P95，可為零偽油；λ_target = .1×min((step+1)/12000, 1)，只乘 target 像素；6 VE 約 10.2 小時加驗證。
- **停止條件**：截斷後超限 = 實作錯誤；連 2 VE pred/GT ≤ .25；觸頂率連 2 VE ≥ .5；VE3 起最近 3 VE macro3 中位數比 P59 同窗低 > .05。
- **判定**：沿用 Δ其他22 ≥ +.04 且 GoM Δ ≥ −.05。
- **殘餘風險**：高信心系統性偽油可能落在上限內；低 λ 可能無改善。

## 待辦（均未授權）
先解 R3 兩項 BLOCKING 並凍結；使用者同意後才可跑步驟 0／0b 或建 P63 卡。
