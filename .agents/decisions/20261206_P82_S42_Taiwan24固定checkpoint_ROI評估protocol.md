---
date: 2026-12-06
type: decision
tags: [p82, taiwan24, inference, roi-pooled, fixed-checkpoint, protocol]
---

# P82 S42 Taiwan24：固定 checkpoint ROI pooled 外部評估 protocol

> **推論／評分方法凍結；非新訓練或新科學假說卡。** 凍結後不改，執行狀態與結果另記。本卡不取代或修改 GoM v1／v2 訓練卡。授權與後續執行來源見 [[20261206_P82_S42_Taiwan24描述性外部評估_補充記錄]]。

## 授權與目的

使用者2026-12-06原話「阿我是要問台灣影像推論欸」，主端判定為本輪結果評估範圍澄清，涵蓋固定checkpoint的Taiwan24推論及外部評分。本次只取得描述性結果，不新增假說gate，不依target選參、不重訓、不補seed。

## 固定模型與資料身份

- S42，GoM VAL-selected best **step108000**：`/home/alanyh/oil_dataset/new/_d2ls_native_20261203/train_S42_fp32_attempt2/best.pt`，SHA256 `28ed546a8603d00dde863369e8f1e7d2d479ffd04c335df491c53f8a1ced00da`；不重新選checkpoint。
- Taiwan24 roster `analysis/taiwan_test_roster_current.json` SHA256 `302ef181395fd2cd3215cf7540fd48048d5589c8a20bcca037fce04136501ab2`。歷史306個256patch manifest只記身份，並非本次crop-only支持域或dense窗數。
- **ROI正本**：`/home/alanyh/oil_dataset/new/_ctx_k2k4_20261111/lists/rois_taiwan.csv`，SHA256 **`6ac67d1da063d0dba956076a78c848fc9bd7dd19c78a271bab3fac5cf0f61398`**；27個3840×3840 ROI、24scene、大林2景。scene集合與registry及歷史306patch manifest一致。

## 固定推論與計分

- 採現行P76／P44 **ROI pooled**：每景ROI union去重。D2LS native256、stride128、重疊mean logits、FP32、無TTA、固定argmax、oil class0；按景去重 **21,966個native視窗**。actual window_count仍須寫入執行收據並對帳，不能拿306或27代替。
- TRAIN-only六波段mean/std沿GoM訓練固定值，不從Taiwan重估；不調threshold、normalization、架構或超參數。
- GT沿現行P76正式 `C.confusion`：raw0=oil，其他原始值（含原19景的255）=background。六波段validity沿D2LS frozen規則：finite、各波段>0、abs≤1e6，不符合的影像像素排除。
- 新增5景polygon外原registry的255表示未知；按既有2026-11-03使用者政策在本評估算background，屬 **background proxy評估假設**，不可稱原始GT確認背景。本次不變更GT或政策。
- 主報大林2／其他22／全24各完整九項：OilIoU、OilPrecision、OilRecall、OilF1、mIoU、TP、FP、FN、TN，`_kind=recon`；各scope先合計CM再算比率，全24由CM合計重算，不平均兩組IoU。油為正類。保留完整精度、缺項與零分母依固定算子揭露，不自行變更。

## 核驗來源、輸出與邊界

主端交接獨立eo_decoder口徑核對已完成：ROI27／scene24／大林2、scene集合、21,966去重視窗，以及P76 `C.confusion` 與D2LS strict-positive validity等價已核查。vault本次另重算ROI檔SHA相符。**此為資料／方法核對通過，不代表adapter獨立核碼通過或GPU已啟動**；兩者執行狀態另記，不以本卡宣稱完成。

預期輸出子目錄：`/home/alanyh/oil_dataset/new/_d2ls_native_20261203/taiwan24_S42_best108000/`；獨立Excel：`/home/alanyh/oil_dataset/new/_d2ls_native_20261203/D2LS6_S42_Taiwan24.xlsx`。共享GPU鎖照常排隊、不繞鎖、不停他人工作。

單seed、固定GoM選模、重用臺灣基準／非盲的外部描述性評估；不做UDA、架構機制因果或穩健優越判定。結果完成後另記至既有結果卡與log／handoff，不回改本卡。無新知識頁影響：當前只固定方法、尚無臺灣評估結果，原GoM卡與歷史證據保留。
