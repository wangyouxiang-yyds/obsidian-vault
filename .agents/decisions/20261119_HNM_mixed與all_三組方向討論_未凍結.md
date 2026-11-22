---
date: 2026-11-19
type: summary
tags: [oil-spill, hnm, background-sampling, discussion]
validity: current
---

# HNM mixed與all：三組比較方向討論，正式細節未凍結

**狀態：方向同意，正式設計未收斂。** 使用者要求與Claude討論random＋HNM mixed或all HNM。R2接受三組方向，但保留非空BLOCKING；`direction_agreement=true`、`formal_launch_design_converged=false`。本頁不是新CARD，不代表正式共識通過或可啟動設計；未定新實驗編號，未授權mining、訓練、code/config變更或commit。P57配置關閉、P58不受本討論改動。

來源：`/home/alanyh/oil_dataset/new/_hnm_design_discussion_20261119/{DISCUSSION.md,metadata.json,claude_r1_result.md,claude_r2_result.md,claude_r1_response.json,claude_r2_response.json}`。`DISCUSSION.md`記錄主持對R2側論點的保留，不將R2每句當最終採納。

## 最新使用者接受：配置方向已同意，執行卡未凍結

2026-11-19使用者回覆「好吧，那我覺得可以這樣去擬定好了」，接受GoM10980整景池、oil1,280／總BG1,920含fixed457、A新增random/HNM=1,463/0、B=731/732、C=0/1,463，沿P56訓練規則、學生seed42／43／44的配置設計方向。總比例1:1.5與alpha約.5現在是已接受的首輪配置計畫，不是最佳比例宣稱；如可行性audit需改數字或比較問題，須明示修訂，不能悄悄另選比例。

這份同意僅授權設計，**未授權mining／GPU inference／train／commit／launch**；沒有新編號或凍結執行卡。正式miner／score／候選供給／baseline重用／數值判準及六或九新學生run預算仍待定。R4 REVISE與非空BLOCKING歷史保持原樣，不因使用者接受配置而倒寫成正式共識通過。已fresh read-back同目錄`RATIO_DESIGN_DRAFT.md`的User acceptance update及institution中按名稱辨識的HNM topic列，口徑一致。以下R3–R4「proposal／未核准」描述保留其當時語境，以本節最新配置接受為準。

## 後續更新：使用者已定來源，比例工作草案仍未凍結（R3–R4）

**使用者已確認延續P56 GoM 10,980×10,980整景候選池33,892張，非3840 ROI限定池。** 這只定案來源範圍，不等於選定總BG比例、miner或執行授權。最新草案來源：同工作目錄`RATIO_DESIGN_DRAFT.md`；R3／R4及provenance見`claude_r3_result.md`、`claude_r4_result.md`、`metadata_r3.json`、`metadata_r4.json`。

### 建議的工作預算（proposal，非最佳或已核准比例）

目標改寫為「在維持含油偵測前提下改善油／背景區辨」，不以FP最小化單獨作成功。暫建議油1,280、總BG1,920（1:1.5）、固定近油零窗457、flex1,463；A新增random/HNM為1,463/0，B為731/732，C為0/1,463。總比例1.5與alpha約.5仍是建議，並非使用者已選或已證最佳；理由只限P56同來源random可供條件重用且flex預算較大，不用舊全球版本或臺灣最佳作理由。正式凍結前仍需檢視GoM三比例的source-domain screening；VAL30也參與選模，不是獨立確認集。

使用者提出的另一種寫法，**若數字乘油數1,280，且非HNM部分含固定457**，實際是：

| 非HNM＋HNM寫法 | 固定BG | 新random | HNM | 總BG |
|---|---:|---:|---:|---:|
| 0.5＋0.5 | 457 | 183 | 640 | 1,280 |
| 1＋0.3 | 457 | 823 | 384 | 1,664 |
| 1＋0.5 | 457 | 823 | 640 | 1,920 |

這些同時改總BG與hard fraction，可作各自對應random對照的聯合政策，但不能單獨識別固定BG總量下的HNM劑量。固定457不能稱random。

### 探勘、報告及執行前仍待定事項

- P56-r15-S42的原VAL選best僅為**候選in-sample audit probe**，不是已驗證正式miner；需事前訂probe取捨規則，實查pool中seen/unseen清單與分數分布、top-selection比例，不能假定457都在grid pool、unseen必較難或要求seen/unseen比例相同。未授權任何GPU評分／探勘。
- FP32 score、實際qualifying distinct供給、ties、近重複／景集中／疑似漏標audit仍未做；沒有採用p>.5、FP≥256等候選准入門檻。p≤.5的最高soft score不能稱已發生FP。不新增SI，不重複湊數、不默默random回填；C供給不足而只跑A/B，不能宣稱回答mixed-vs-all。
- 原擬FP下降20%、IoU容忍−.01、Recall容忍−.03及至少兩seed等門檻**已撤回**，不是成功標準；global P48變異不能直接用作GoM的power證據。不以尚未凍結P/R方向規則替代。正式launch前須以來源端理由／噪聲／預算另定practical／noninferiority margins與支持／否定／不可判定數字規則，不依新HNM學生結果反推；寫不出可辯護數字規則就不launch。
- 若HNM固定清單跨學生seed共用而random每seed重抽，A/B/C的seed SD含不同比例的背景抽樣變異；不能因C較小SD就歸因訓練較穩定，亦不能拿單一SD當共同噪聲尺度。這是報告限制，不單獨否定政策比較。
- 預算須明示：若三個P56-r15 random具exact數值／provenance／原VAL CM重用資格，九筆比較可只新增六個學生run；否則九個新學生run。OOF教師另加成本。任何預算、OOF訓練均未授權。
- 完整九項、原macro-3、paired seed差與sample SD、場景FP及TRAIN-probe難度分層僅按事前規格報告；失敗seed不填假0、不剔除或替換，完成的退化run保留真實指標。臺灣24仍只描述，不能選alpha／ratio／miner／score／threshold。

### R3–R4立場與raw用量

R3為REVISE，指出門檻無獨立依據、ratio理由、seen/unseen、FP分解與C供給問題；主線已修。R4接受修訂作「可交付使用者討論的草案」，但VERDICT仍`REVISE`且BLOCKING非空，並提出seed變異、目標措辭及六／九run預算披露；這三點已由主持加入最新草案。正式ratio／miner／score／quality gates／numeric margins及audit／random重用仍未凍結，**不是launch共識**。

延續R1–R2同session `868556da-65a0-4da7-9d9c-7da648307777`，requested／actual `claude-opus-5`、high，CLI本輪為2.1.328（前兩輪2.1.327）。R3初次CLI參數解析錯誤，修正順序一次後成功，非harness故障／無降級。以下raw response可能resume累計，不相加：

| 回合 | inputTokens | outputTokens | thinkingTokens | cacheReadInputTokens | cacheCreationInputTokens | reported_total_cost_usd |
|---|---:|---:|---:|---:|---:|---:|
| R3 | 6 | 17,264 | 10,001 | 9,565 | 62,658 | 1.0629925 |
| R4 | 8 | 19,964 | 11,365 | 54,813 | 72,135 | 1.2478965 |

以下R1–R2內容保留作當時討論歷史，來源範圍以本節使用者最新確認為準；其他未決條件仍保留。

## 同意的比較方向

固定GT實含油1,280張、近油零油457張、單一總BG量、共同candidate universe及資格、既有model/loss/sampler/訓練／選模／推論規則。只替換新增可調BG的選法：隨機對照、mixed主候選、全部可替換BG由HNM選的ablation。定義`alpha=N_HNM/N_新增可替換BG`，另報`N_HNM/N_總BG`；0／約0.5／1為探索性比較點，**0.5不是已證最佳**。

全hard陰性不能否定mixed；最大alpha不保證最大效益，也不預判all一定collapse或mixed必勝。舊P46 mixed＋SI的正例／資料與本案不同，不能當成這次mixed已測過。

### 只供演算的例子，不是已選總比例

若總油：BG為1:1.5，油1,280、總BG1,920＝固定457＋可替換1,463；每組總patch3,200。

| alpha | 新增隨機選BG | 新增HNM選BG | 固定近油BG |
|---|---:|---:|---:|
| 0 | 1,463 | 0 | 457 |
| 約0.5 | 731 | 732 | 457 |
| 1 | 0 | 1,463 | 457 |

alpha1僅占總BG約76.2%，不是所有BG皆HNM。舊「0.5倍含油數」在此油數為640張，分母不同。Random仍可自然抽到難例，不能暗中改成easy-only；HNM與random已選座標需去重、組裝規則須固定。

## R1–R2候選來源、礦工與重用條件（當時討論）

- 承接P56整景33,892候選池只是預設建議，尚非使用者來源決策。若改3840 ROI來源，需matched ROI random control，不能同時改範圍／資格與選法再歸因HNM。
- 若要求全部訓練BG都限ROI，457張固定零油窗的ROI membership亦須另audit；已知1,280含油窗在ROI內，不代表457也都在。當前承接P56整景池的演算例不需先假定此資格，這是未決限制，不因此啟動新audit。
- P56原本已有raw油0、標註BG≥30%、rawignore<50%、六波段invalid≤10%四條資格。沿用它們不自動使P56 baseline失去重用資格；新增更嚴格共同filter或改來源／457／sampler才可能需新random對照。重用仍須exact原random座標、GT＋457與source/config/code/seed/budget/evaluation receipts。
- 三組×三seed是九筆比較紀錄，不必然九次新學生訓練；若三個random run可精確重用，可能僅六個新學生run。OOF教師若採用須另計工作與授權，總預算未接受。
- 共用的是mining/scoring recipe與candidate universe，不是所有組相同完整BG清單；每組／每seed各自固定清單與manifest。是否另用單一data seed會改估計量與baseline重用條件，不能默改。
- P56未退化模型可作in-sample probe，有hardness偏差但不等於VAL/test洩漏；group-aware OOF可減in-sample偏差，須另授權教師訓練及實查group／日期／空間重疊，不保證地點獨立。P57失敗模型不作預定礦工；歷史global礦工不得未稽核就重用，尤其需排除訓練曾用當前GoM VAL30。
- 先audit FP32 score分布、飽和／ties、distinct候選供應、景集中、近重複與疑似漏標樣例。logit、per-window loss、FP比例＋均值機率都尚非已驗證優選；不以既存飽和float16分數假裝精細難度排序。
- SI歷史目的為疑似漏標保護，非單純候選不足補救；首輪HNM比較先不新增SI因子。新共同品質／疑似漏標規則需一致並可能觸發新random對照，不只剔HNM候選後宣稱同資格。
- 候選不足只能在訓練前依明定可行性規則改設計並重凍結，或標cell不可行；不在結果後改配額，不放寬門檻／重複湊數／默默random回填仍宣稱原alpha。逐景上限與最低保底是不同政策，不必然互斥；兩者都不能未議定就加，先audit再決定。

## R1→R2變化與主持保留

R1主張先alpha1＋random，將最大劑量與效應方向連結，並用舊mixed＋SI支持不先做mixed；R2撤回此理由，接受三組方向。R1把P56四條既有資格誤讀為新filter、將SI說成候選不足補救、將同recipe混成所有seed同座標清單等亦已更正。

R2另提出precision／recall隨alpha單調的判讀建議，**主持不採納為成功條件**；應看完整IoU／P／R／FP／collapse與九項指標的取捨，不能要求單調，也不以區間重疊取代未來正式判準。無audit的ranking／gate新處方未採納。全背景FP0不是成功；失敗seed保留，工程小試不能當替換seed篩選器，不用臺灣選ratio／threshold／礦工。

### R1–R2保留的正式設計BLOCKING（歷史時點）

1. 來源整景或ROI未定。
2. 總油：BG比例未定，不能用臺灣最佳挑選。
3. 礦工provenance、in-sample或group-aware OOF與額外預算未定。
4. score／品質／多樣性／候選數量audit與事前gate、候選不足處置未凍結。
5. 實際學生run預算與舊random能否重用未核定；兩組預算替代方案答不了完整mixed-vs-all問題。

R2 raw訊號為`STANCE: ACCEPT(方向)`，BLOCKING仍非空；主持只接受條件式方向。停止原因：完成本次兩輪方向討論，留正式設計阻擋待決，**不冒稱共識收斂或啟動批准**。

## Provenance

Requested／actual均`claude-opus-5`、effort high、CLI2.1.327；同session `868556da-65a0-4da7-9d9c-7da648307777`兩輪，R1 REVISE、R2方向ACCEPT但BLOCKING非空。Peer tools disabled、事實由主持提供；沒有宣稱Claude另行讀原始資料。R2 confidence MEDIUM。

下表保留各response及metadata的raw報值，resume可能累計，不直接相加推算用量／費用。

| 回合 | inputTokens | outputTokens | thinkingTokens | cacheReadInputTokens | cacheCreationInputTokens | reported_total_cost_usd |
|---|---:|---:|---:|---:|---:|---:|
| R1 | 2 | 6,794 | 4,219 | 649 | 8,267 | 0.2528545 |
| R2 | 4 | 11,096 | 6,126 | 9,565 | 17,410 | 0.4563025 |

## 紀錄邊界

只留存方向討論與未決條件，不新增一般知識或效能主張；不改P57原卡／關閉決策或P58。後續另有具體來源／ratio／miner／score／gate方案與正式凍結卡、授權，才可執行。
