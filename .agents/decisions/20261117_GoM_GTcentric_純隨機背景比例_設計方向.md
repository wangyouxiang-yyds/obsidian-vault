---
date: 2026-11-17
type: summary
tags: [oil-spill, gom, gt-centric, background-sampling, consensus]
validity: current
---

# GoM GT-centric 純隨機背景比例：首輪設計方向共識

**狀態**：Codex 主持、Claude Code 第二意見已就首輪探索方向收斂。本頁**不是凍結的九步驟實驗卡**；候選池與訓練清單尚未實作、數字判準尚未凍結，也沒有訓練 launch 授權。

## 議題與已核對口徑

使用者要固定墨西哥灣（GoM）GT-centric 256×256 含油 patch，以純隨機背景測試含油 patch：背景 patch 張數 **1:1、1:1.3、1:1.5**。背景從 TRAIN 景完整原圖以 256×256、stride 512 取得合格純背景候選，跨 TRAIN 景合併後均勻隨機抽樣；**無逐景保底、無 HNM**。既有 P8 每景最多 22 張的清單不是此處的完整候選池，不能直接當「全池」。背景候選定義參考 repo `preprocess/generate_bg_patches.py`。

首輪沿用 P52 的 GoM 分切：195 景中 TRAIN 165 景、VAL 30 景（小／中／大各 10 景）；TRAIN 的 GT-centric 正例實查 1,737 張。三組 TRAIN 背景目標分別為 **1,737／2,258／2,606 張**（1.3、1.5 倍取最近整數）。同 seed 建一份全池隨機序，低比例背景集合嵌於高比例集合；模型架構、輸入、增強、loss、步數與 checkpoint 規則共用。規畫 seed 42／43／44，即三組各三次。P52 原 TRAIN 為 ROI 滑窗；本案改 GT-centric 正例與背景，因此歷史 P52 成績只作參考，不能當只差背景比例的受控組。來源：repo `analysis/p52_gom_stratval_20261111/P52_CARD.md` §2、`/home/alanyh/oil_dataset/new/_p52_gom_stratval_20261111/lists/split_scenes.csv` 與 `analysis/p12_taiwan_deploy/splits/patch_level/train_fold1.txt` 的 scene 交集計數；GT-centric patch 規則見 `preprocess/generate_patch_coords_gt_expand.py`。

GoM VAL 保持同一批 30 景與 P52 的 GT 衍生 3,840 ROI，stride 256、無 TTA，以小／中／大各自 pooled OilIoU 的平均（macro-3）選 checkpoint；臺灣 24 景使用同一 ROI **幾何規則**、stride 128＋TTA，報 ROI pooled OilIoU，並列大林 2 景與其他 22 景。VAL 與臺灣的推論算子不同是 P44 已明載的近似，不為本案單獨改選模。來源：repo `analysis/p44_roi_sliding_global_20261106/P44_CARD_DRAFT.md` §5.2–5.3、`analysis/p52_gom_stratval_20261111/P52_CARD.md` §2。

## 協商過程與修正

| 回合 | 立場、阻擋與候選稿變化 |
|---|---|
| Opus 5 嘗試 | 正式路由 `claude-opus-5`／high 兩次分別於 240 秒、120 秒逾時，沒有可用回覆或 session ID；不算有效回合。Sonnet 5 最小 `OK` 呼叫成功，證明 Claude harness 可用，按制度降至 Opus 4.8／high。 |
| R1（Opus 4.8） | Claude 把 patch 張數比誤讀成場景比，把 GoM VAL 與臺灣的 ROI 幾何誤判為不同，並認為所有 GT-centric 油恆置中；據此列三項 blocking。`STANCE` 未使用規定值，故不能算接受或有效否決。 |
| R2（同一 Claude session） | Codex 依 P44/P52 卡與 GT patch 程式指出：比例按 TRAIN patch 精確計數；VAL／臺灣都由 GT component/bbox 建 3,840 ROI，只是 stride/TTA 不同；大 bbox 會 tile。Claude 明確撤回上述錯誤，`STANCE: ACCEPT`、`BLOCKING: NONE`，接受 P52 單切×三 seed 作**探索性**首輪、P55 三折留待確認。Codex 接受這個限縮後的設計方向。 |

**停止原因**：R2 消除事實誤讀，雙方接受同一首輪方向且無方法方向 blocking。沒有改動既有 P52/P55 凍結卡、資料或訓練程序。

## 共同判讀邊界與待辦

- 固定訓練步數且沿用 P44 `VirtualEpochSampler` 對清單均勻輪抽時，背景增多會降低每步的含油 patch 曝光。Estimand 是**固定算力下整套 patch 配比政策的淨效應**（組成與油曝光共同改變），不能宣稱單獨識別背景數量的純效果；正式卡須寫明 sampler 與每組實際曝光。來源：repo `analysis/p44_roi_sliding_global_20261106/train_p44.py` `VirtualEpochSampler` 與 train loader。
- 全池均勻抽樣會使各景被選中的機會隨合格候選數變動。逐景背景覆蓋、感測器／地理組成、候選有效性與重複座標須事前稽核並在結果中揭露；**覆蓋率只作監測，不暗中改成保底配額**。
- P52 固定切分×三 seed 可探索方向與量級，不能消除分切變異；若要對比例排序提出較強主張，再以 P55 三折確認。P55 的各折 VAL 小中大約 21–22 景、TRAIN 130 景；不能把 P52 數字直接套到 P55。來源：repo `analysis/p55_gom_3fold_v1_20261115/P55_CARD.md` §5。
- 臺灣 24 景已反覆使用，而且 ROI 位置由完整 GT 決定；GoM VAL 是跨域 proxy。臺灣分數只解讀為既定 oracle ROI 基準上的探索性比較，不宣稱獨立盲測、未知位置自動偵測或泛化最佳比例。pooled 指標須與大林／其他 22 景分報，塌縮 seed 全數揭露。
- **下一步**：建立全量合格背景候選與 manifest 稽核，確認三組清單巢狀、資料角色無洩漏、模型／sampler 對清單格式相容；另立並凍結九步驟卡 1–6（包含數字支持／否定門檻）後，才可另依使用者明確授權 launch。本決議不構成 launch 授權。

## 協商 provenance

- 主持：Codex（本對話模型及 effort 未由此 vault 寫入流程取得可獨立驗證 metadata）；對手：Claude Code CLI **2.1.326**。正式請求 `claude-opus-5`／high，兩次超時無有效輸出；Sonnet 5 最小健康測試回 `OK`；有效討論改請求 `claude-opus-4-8`／high，兩輪沿用 session `236fef4c-5979-4308-b621-8eb4dcad6c84`。Claude JSON 未提供可獨立驗證的 actual model／effort 欄；未觀察到進一步降級。
- 可核實的 Opus 4.8 CLI JSON usage：R1 cache creation 15,242、cache read 9,065、output 4,819 tokens（其中 thinking 2,833）；R2 cache creation 5,421、cache read 24,307、output 3,786 tokens（其中 thinking 2,118）。各輪 `input_tokens` 均回報 2；未取得可核實 cost，不推算費用。超時呼叫的用量未知。
- 首輪事實誤讀促成一次有效返工；R2 的撤回及接受是本決議的有效 Claude 意見。Claude 未在回合內呼叫另一個 harness、agent 或訓練。
