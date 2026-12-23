# consensus.md — 跨 harness 共識協商制度（任兩方收斂；預設 Claude Code × Codex）

2026-07-10 建立；2026-07-11 v2 生效；2026-07-18 v2.1（Codex 常態入口與雙向 session 路由）經 Claude×Codex 共識生效；2026-07-27 Opus 5 正式共識路由升級；2026-11-24 v2.2-trial（三方對等試行，2026-12-23 結束，見 `.agents/decisions/20261124_三方對等Harness試行_agy納入Primary.md`）；**2026-12-23 v2.3（使用者裁決：任兩方收斂即可回報，見 `.agents/decisions/20261223_三方試行結束_任兩方收斂即可.md`）**。

## 定位
**現行規則（使用者 2026-12-23 裁決）**：重大決策與跨平台點子發想，**任兩方收斂**即可由主持方回報使用者。預設兩方是 Claude Code × Codex；Antigravity（agy）可以當其中一方或第三意見，但不是必要。AGY 訂閱即將到期，之後由使用者指派低重要性的工作，不主動排進重大決策。
主持方仍是使用者當下對話的 harness（常態入口仍預期 Codex，不改變任一方的主持資格或否決權）。Fable 5 僅是歷史 provenance，不是制度依賴。
- agy 參加時的模型優先序、呼叫式與記錄要求見 institution `10_model_dispatch.md` §2（本檔不重抄指令）。
- 歷史歷程：agy 曾於 2026-09-17 停用、2026-11-24 20:49 恢復為唯讀顧問，並於同日 21:32 由使用者開放三方對等試行，2026-12-23 結束。
使用者是最終仲裁：協商不收斂、或主持方與另一方對風險評估有分歧時，停下來交使用者裁決，不得擅自執行。第三方的異議照流程第 5 點列為少數意見一併回報，不擋回報；收斂只代表可以回報，能不能執行仍照授權規則。

## 什麼事情需要共識（觸發門檻）
需要協商：
- 方法論選擇與變更（模型架構、資料切分、評估指標的變動）
- 實驗設計（新實驗的假設、變因、驗收條件）
- 會寫進論文的結論或主張
- 對 wiki 方法論頁、`.agents/` 制度正本的結構性修改

不需要（直接做，避免協商變成每個小改動的稅）：
- 日常改檔、跑既定實驗、格式整理、錯字修正、既定計畫內的執行步驟

## 協商流程（v2.3 任兩方收斂；收斂判準沿用 v2）

1. **主持方** = 使用者當下對話的 harness；**至少另一方**以 headless 方式喚起（預設是 Claude 與 Codex 中不是主持方的那一個）。每案分別保存並沿用同一對手 session：Claude 用 JSON `session_id` + `--resume`，Codex 用 `codex exec resume`，Antigravity 用 `agy --resume <conversation_id>`；禁止每輪另開 fresh session 冒充多輪往返。點子發想由主持方先提出初始構想，必要時委派底下模型或另一平台分工。
2. **第 1 回合盲提案（防錨定）**：主持方只給「問題描述＋背景」，要求對方獨立提案，不透露主持方的傾向；有第三方參加時也分別要求、互不透露。
3. **之後每回合**：主持方維護**單一候選稿**，彙整各方立場、blocking 問題清單、修改建議、驗收條件，並回傳參與方往返修正。
4. **結構化訊號**：每輪回覆結尾附機器可解析區塊：
   ```
   ---VERDICT---
   STANCE: ACCEPT | REVISE | OBJECT
   BLOCKING: [編號清單，空=[]]
   RESTATE: <一句話複述對方目前最強論點>
   CONFIDENCE: HIGH|MEDIUM|LOW
   ---END---
   ```
5. **收斂的操作型定義**：**主持方與至少另一方皆 `STANCE: ACCEPT` 且 `BLOCKING: []`**，且 `RESTATE` 能準確複述他方最強反對意見與其處理方式，才算收斂並由主持方回報使用者。第三方有參加而不同意時，列為**少數意見**一併回報，不擋回報。`REVISE`（方向同意但候選稿需改）**不算收斂**；「都可以」等含糊回覆不接受，追問一次。
   VERDICT 區塊缺失或無法解析 = 未回應；追問一次仍缺失就 ESCALATE，不得由沉默推定同意。
6. **停止準則**（收斂之外的強制停止，防無限迴圈）：
   - **5 回合檢查點**：仍未收斂 → 主持方向使用者回報進度與分歧點，由使用者決定續打或直接裁決；續行仍受停滯準則約束
   - **10 回合硬上限**
   - **停滯偵測**：連續兩輪 blocking 數無減少、論點開始循環、或對手方工具失敗且沒有其他方可補（見第 10 點）→ 停止並標記 ESCALATE，整理各方立場交使用者裁決，**不得冒稱共識**
7. **反方終審（devil's advocate）**：僅對**不可逆決策**（會寫進論文的結論、刪資料、方法論翻案）強制加一輪反方審查；日常共識收斂即結束。一般案件的 RESTATE 已提供基本反方檢查。
8. **防假收斂與遞迴**：每次同意必附理由、殘餘風險、反證條件；主持人不得替他方宣告滿意。只有面對使用者的主持方可發起下一輪；headless 對手不得 fan-out 或在回合內反向喚起另一 primary，最大呼叫深度為 1。
9. **執行與紀錄**：收斂 → 主持方回報使用者並依權限執行（協商歸協商、執行歸執行）；每案建立 decision record 於 `.agents/decisions/YYYYMMDD_<議題>.md`，寫明**實際參與的是哪幾方**，只有兩方就寫「兩方共識」、不得寫成三方（另記：議題、逐輪候選稿演變、blocking 變化、停止原因、最終決議、少數意見、後續驗證點，以及跨 harness 的 requested/actual model、effort、CLI version、session/conversation id、usage/cost、降級／切換事件），並在 `log.md` 記一筆 `decision`。主持 harness 只有在 parity audit 通過後才能用自己的對應 adapter 執行；未通過時走已驗證 adapter、記錄 break-glass 或延後，主持權不得取代 capability parity。
10. 對手方不可用時（token 用盡、服務中斷、訂閱到期）：先由另一方補上；沒有其他方可補時依 `40_harness_continuity.md` 標注 `<HARNESS>_UNAVAILABLE`，可逆操作可先執行並在 handoff.md 標注「未經共識」；重大不可逆決策一律延後或交使用者仲裁。

## 共識紀錄
達成共識後：decision record（第 9 步）＋ `log.md` 一筆 `decision`（三行內）＋ index 一行；若影響進行中／待授權工作，覆寫 handoff「目前狀態」快照。2026-11-14 起 handoff 不再逐案記共識紀錄（舊紀錄原文在 `.agents/handoff_history_20261114.md`）。

## 喚起指令與模型路由（2026-07-18 Linux server 驗證；2026-07-27 Opus 5；2026-11-24 加入 agy）
- 呼叫式（Claude / Codex / Antigravity 首輪與續輪）、模型優先序（含 agy 的 Neon XHigh → Claude Opus 5.5 High）、推理強度、fallback 鏈與降級標記：**正本見 institution `10_model_dispatch.md` §2**，本檔不抄指令（依 `30_maintenance.md` §3 單一正本規則）。協商前先跑 `python3 /home/alanyh/.agents/institution/scripts/codex_probe.py` 確認 Codex 讀檔正常。
- 只要 Claude CLI/auth/service 健康就不標記 `CLAUDE_UNAVAILABLE`；整個 harness 不可用才依 `40_harness_continuity.md` 接手。
  注意：Linux server 的核心未開 unprivileged userns，codex 的 bubblewrap 沙箱與 agy 的預設沙箱皆建不了 namespace；`codex exec` 沙箱內喚起 claude 會失敗（互動模式下的 codex 可經使用者核准跳出沙箱執行；agy 端同見 `10_model_dispatch.md` §2）。三個 harness（Claude Code、Codex、Antigravity/agy）都安裝在這台 Linux server 上，協商互叫皆在本機完成。

## 試行評估附錄

- **三方試行（v2.2-trial，2026-11-24～12-23）已結束**：15 份設計走完三方共識，約 8 份只有兩方或單方；沒有量測三方是否比兩方更能抓錯。使用者 2026-12-23 選擇任兩方收斂即可。
- **2026-07-11 歷史觀察附錄（v2 時期保留）**：decisions/ 每案須記首輪分歧點、收斂輪數、是否產生實際返工；若連續無法收斂、主持方資訊優勢造成偏置或 VERDICT 區塊無法忠實表達異議，即觸發流程檢討。
