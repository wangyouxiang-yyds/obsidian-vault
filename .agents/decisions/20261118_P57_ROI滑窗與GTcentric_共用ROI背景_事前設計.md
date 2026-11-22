---
date: 2026-11-18
type: summary
tags: [oil-spill, gom, roi, gt-centric, p57, preregistration]
validity: current
---

# P57｜ROI滑窗 vs GT-centric 含油patch：相同ROI背景清單對照

**狀態：FROZEN v1，2026-11-18；1–6啟動前凍結。** 取代同目錄CARD_DRAFT.md r2作啟動正本；草案保留為歷史紀錄。 問題形成於已見P52與P56中途臺灣結果之後，為非盲探索性對照；僅新GT臂的訓練與判準在啟動前登錄，不稱全新盲測。設計方向已經Claude Opus 5/high同session R1–R2討論接受（R2 ACCEPT／BLOCKING=[]），主持方ACCEPT。使用者最新明確授權：「那我覺得OK的話就下去先跑實驗吧ˊ」。依此啟動3個新GT seed及後續臺灣推論／評分／報表；不重訓P52、不新增matched-count臂、不改P56。實作與驗證證據見下方、FROZEN.sha256與工作目錄各receipt；本機commit與啟動HEAD記於launch_provenance.json及狀態紀錄，不回改1–6。

## 1. Objective
在GoM訓練、臺灣GT位置輔助3840 ROI推論的既有流程下，判斷固定背景後，ROI滑窗與GT-centric兩套含油訓練patch生成政策的效果差別。

## 2. Problem
P52自然比例與P56同時改變含油patch、背景範圍、背景數量，不能據它們的分數歸因於取油方法。GT-centric對小油區常取一個中心窗、對大bbox分塊；ROI滑窗在ROI內固定stride128取所有含油視窗。兩者不只patch位置不同，清單數及均勻抽樣下的油曝光亦不同。

## 3. Research Question
在相同GoM TRAIN165景／VAL30景、相同149104張ROI純背景座標、相同模型與訓練／選模規則下，使用全部ROI滑窗含油patch（4749張）或GT-centric實際含油patch（1280張），對臺灣24景pooled OilIoU及FP／recall的淨效應為何？

已否定路線檢查：不重做P7逐景背景配額、P45每batch固定油窗或HNM。這是先前P52/P56尚未提供的相同背景正例政策比較。不是用不同訓練場景或不同模型重跑歷史結論。

## 4. Hypothesis
GT-centric可用較精簡、油區較集中的含油樣本訓練，但可能欠缺偏移／截斷油污上下文；ROI滑窗有較多位置及上下文，也會重複曝光同一油區。不從已見臺灣分數指定方向，預先採雙向較高／較低／不可判定規則。

## 5. Method
### 5.1 最小兩組
| 組別 | 實際含油patch | 背景patch | 總數 | 來源 |
|---|---:|---:|---:|---|
| A ROI-all | 4749 | 149104 | 153853 | P52原清單；須通過重用gate |
| B GT-oil＋ROI-BG | 1280 | 149104 | 150384 | P56稽核實含油座標＋A的逐座標背景清單 |

背景相同指完整(scene,x,y)清單及來源mask/VRT，不只是張數相同。A維持原P52 train排序，B按GT audit序取1280實含油座標，再接P52原序BG149104；兩組BG子序列逐行相同，整份清單排序差異也屬政策。背景取P52 train_windows對應keep==1、oil_px==0者（TSV欄oil_px是raw油統計）；不套P56原圖stride512的33892池或其標註比例門檻，否則背景就不再相同。P44/P52 mask raw255映背景的既有監督語義沿用；「純背景」指raw0油像素為零，不宣稱全景均經完整人工核實無油。

P56的457張GT零油窗與A背景座標完全無交集。本新GT臂只使用1280張實含油座標，457不另加；使兩組背景完全相同。這僅是新卡的清單定義，P56保留1737張的使用者裁決及所有產物不變；使用者已接受所呈現的設計並於2026-11-18授權新訓練。B不等於P56保留457近油窗的組成，不能重用P56任何run；亦不能用新B結果回溯解釋P56臂間差。

### 5.2 不變規則
- TRAIN165／VAL30＝小中大各10，名單與ROI皆沿P52；TRAIN／VAL既有同地點跨日期重疊限制如實揭露。
- Prithvi-EO-2.0 300M＋DLV3、6波段、Tversky0.3/0.7、原增強、AdamW、batch16；所有train設定沿P52，僅清單路徑變動。
- VirtualEpochSampler整份清單均勻循環，4000步/VE、max40VE/160000步、patience8；GoM VAL stride256無TTA，以大小三組pooled OilIoU平均macro-3選best，同分取較早VE。共用上限／早停規則；實際更新步數可不同。
- Seed42/43/44；若A的歷史checkpoint、list、config、source/code及prediction證據全通過，重用A三run，只需新增B三run；任何gate失敗則先回報，不自動重訓A。
- 臺灣24原GT-derived3840 ROI、stride128＋TTA、fp32、相同valid&union unique-pixel support。先image-only prediction並封存SHA，再讀GT。不因新結果改threshold、清單或選模。

### 5.3 Estimand與限制
主比較為B−A正例生成政策的整體淨效應，包含正例數、位置、含油像素比例及重複曝光分布；背景來源與座標固定。不能稱「單純中央vs邊緣位置」因果效應。

背景清單相同不代表背景抽數或背景像素監督完全相同；不同正例窗也帶有不同背景像素及重疊。

已完成組成稽核：同165景、small/medium/large各55景；ROI含油窗為542/1141/3066，GT為119/270/891。每窗油像素中位數ROI2224、GT4117。unique有效油覆蓋ROI6669242、GT6672484，交集6669240，不能說油像素集合完全相同。GT-only3244像素在20220425_S2_15RVM，來自P52整窗invalid>10%剔窗所失去的覆蓋；ROI-only2像素在20200407_S2_16RCS，與歷史GT單row中心取整off-by-one一致。保留既有座標供政策比較、只揭露，不在此新設計悄悄修資料；也不把結果歸因到純幾何機制。詳AUDIT.json。

均勻抽樣含油窗機率：A=4749/153853≈3.0867%；B=1280/150384≈0.85115%。A/B每張含油窗油像素平均、各油區累積曝光不同。記錄實際更新步數、正例抽數及油像素曝光（若舊A缺逐步紀錄，期望值與實測必須區分、不可填假值）。不為對齊曝光改成每batch固定油窗。

本輪不另加matched-count第三臂。若要區分樣本數與幾何，需另卡提出固定數量／組成的ROI含油抽樣，不能從本輪直接判定。

### 5.4 Launch前gate
- 驗證P52 source hashes、所有TRAIN/VAL/臺灣清單、model/train code receipt、config、checkpoint與prediction manifest，逐seed核對。
- 從同一份P52 ordered train清單分出4749/149104，對應keep及source hashes。B與A的BG座標集、數量、排序、資料讀取完全一致；B1280座標唯一、有效含油、僅TRAIN。
- 1280 GT油窗全部落在單一P52 ROI內；額外逐窗讀六波段已確認1280窗invalid_frac皆為0，套同<=10%門檻後仍1280。詳AUDIT.json；launch仍要重驗共同網格／band／mask及原始來源SHA。
- P52現有TSV及兩張非零invalid窗的補讀，確認4749窗均含有效油、invalid油像素=0，有效油重複曝光sum仍26350353；GT有效油sum=10317265。詳AUDIT.json。
- 記錄新B實際環境指紋。歷史W&B requirements/metadata顯示三個P52 run與目前設計主機的Python3.11.13、torch2.7.1+cu128、numpy2.2.6及RTX5090相同；歷史cuDNN等細節未記錄，不能稱bitwise環境完全等價。缺項保留為歷史對照限制，不為此自行launch replay或重訓A；若要嚴格同期重跑A，另經使用者授權。詳ENVIRONMENT_AUDIT.json。
- 獨立read-back及列表清單測試；formal runner只能main/main_runner.py，共用GPU lock，不繞過dirty gate。

### 5.5 結果交付
所有all24／大林2／其他22／GoM VAL小中大範圍，逐seed輸出同範圍九項OilIoU、P、R、F1、mIoU、TP、FP、FN、TN；另報macro-3選模分數、collapse與步數。比率跨seed報mean±sample SD，counts保留逐seed整數。使用公版main/restructure_excel.py三頁Excel；自訂結果表／JSON是補充，不取代公版；在新runner凍結前接同main/result_metrics.py的W&B結果Table及summary。歷史A如缺W&B某欄，標未記錄／未上傳，保留本機完整表，不虛稱已補齊。

### 5.6 執行與來源指紋
- 正式入口：獨立worktree `/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand_p57_20261118/main/main_runner.py`，持有共用GPU鎖並通過乾淨Git與已追蹤runner.yaml閘門後，dispatch本目錄pipeline.py。原repo的他人未提交改動不搬動、不還原。
- 新產物：`/home/alanyh/oil_dataset/new/_p57_gtcentric_roi_bg_20261118`；共享lists含150384張、configs/train_S42/43/44.yaml只改P52清單路徑。清單、每seed設定、來源清單等SHA鎖在build_receipt/build_manifest與本FROZEN。
- Frozen P44/P52數值訓練核心仍從原BASE_REPO唯讀import，維持來源registry路徑與原source_report；新train.py只替換W&B身份Board（新名P57_GT_ROIBG_Sseed、唯一run id、entity receipt），呼叫原P52 T.main/validate；數值運算不改。新wrapper、base wrapper、核心碼、config、checkpoint、最佳VAL明細與W&B id均有receipt。
- 本機full source重hash已PASS：canonical report `aae010f44c26289cd100acec4a277815c9fc6544c82ba9bdbcf9c233094d319f`，與P52三歷史run完全一致；每個新訓練仍執行原frozen source verify，最終評分前再次verify。
- pipeline依S42→S43→S44：訓練→核checkpoint→最佳GoM VAL完整九項本機/W&B→臺灣24 image-only預測→SHA驗證。全部完成後先驗6組共用support，才讀GT評分；產complete_metrics.csv與seed summary、科學判讀JSON、新GT同run的W&B結果Table/summary、六run×7scope公版三頁Excel。歷史A結果只在新work本機彙整、不回寫歷史資料/W&B。
- 實驗記錄入口依公版main/restructure_excel.py；為完整九項呈現，獨立worktree固定當前main/experiment_excel.py及main/result_metrics.py報表依賴快照，不改訓練數值。報表零分母=0慣例單獨標示，不回寫macro-3選模。
- 已存在的訓練/預測目錄只有完整驗證成功才skip；不完整或hash不符就失敗，不覆寫／不自動重訓。W&B上傳失敗會保留本機資料並讓pipeline非零結束，重跑僅在證據相同時略過已完成部分。

## 6. Expected Evidence（啟動前凍結，沿既有通用門檻）
主端點=Taiwan24 ROI unique-pixel pooled OilIoU，三seed逐一計d_s=B_s−A_s，Δ=mean(d_s)、se=sd(d_s,ddof=1)/sqrt(3)。門檻沿既有通用操作規則，不從目前臺灣數字反推：
- Δ≥+0.03且Δ>2se：B較高；Δ≤−0.03且−Δ>2se：B較低；其餘不可判定。這是啟發式操作規則，不是顯著性檢定。
- 「值得後續驗證」額外要求其他22景平均OilIoU不低於A超過0.03、collapse數不增加。大林與其他22各自完整呈現，all24不是兩組IoU算術平均。
- FP、P、R及固定門檻的混淆矩陣作預先指定輔助端點，只描述取捨，不把單純FP下降當成功、不另調臺灣threshold。
- Collapse沿P56：pred/GT<0.2或全油／全背景；正式比較包含全部seed，另報排除collapse的敏感度。
- 只有一個GoM split、三seed、臺灣已反覆使用且ROI位置由GT衍生；不宣稱獨立盲測或跨場景因果機制。GoM VAL參與checkpoint選擇，僅列internal_selected_score；若與臺灣方向相反，完整雙報並標記不一致，不挑有利端點。


## 凍結紀錄與來源

- 本頁為啟動前凍結的1–6；寫入時已收到訓練授權，尚未launch，本機commit明確授權仍待主線取得。後續commit／process狀態記handoff與log，不回改本頁。
- vault-manager逐檔核對FROZEN32檔SHA均PASS；repo CARD SHA=`bfc525f88933ecb0994b28d24b09c77726b740cf0f4a72dd06c0a4e99a63293a`，FROZEN SHA=`f9ee15c7fc419e72cc228b50b66d253a43990e245566fc52e2e65e0173396870`。
- 正本worktree：`/mnt/backup/alanyh/oil_IR_Fullband/OIL_PROJECT_MutiBand_GT_expand_p57_20261118/analysis/roi_vs_gtcentric_shared_bg_20261118`；`CARD.md`、`FROZEN.sha256`及`VALIDATION.md`已讀回確認存在。FROZEN列32檔，包括實際BASE seed入口、worktree launch入口、數值核心／模型／報表依賴及W列表／設定／歷史VAL明細；凍結驗證另見主線receipt。
- 驗證文件記12 integration、3 report、5 launch-gate案例PASS，真實source report `aae010f44c26289cd100acec4a277815c9fc6544c82ba9bdbcf9c233094d319f`與P52歷史一致。這些是啟動前驗證，不代表訓練或W&B結果已產生。
- 設計兩輪共識及raw usage完整保留於[[20261118_P57_ROI滑窗與GTcentric_共用ROI背景_設計草案]]與repo `DECISION.md`／`consensus/`；草案已被本卡取代作啟動正本，歷史內容不刪。後續結果7–9另建結果卡。

