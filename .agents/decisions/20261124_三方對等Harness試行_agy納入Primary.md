---
date: 2026-11-24
type: decision
tags: [harness, consensus, antigravity, tri-party, governance]
validity: current
---

# 三方對等 Harness 試行：Antigravity（agy）納入 Primary（2026-11-24 ～ 2026-12-24）

> **決定者**：使用者直接拍板（2026-11-24 21:32 Asia/Taipei，Antigravity 會話）。
> **試行期間**：`2026-11-24` ～ `2026-12-24`（一個月；到期由使用者決定轉正或回退）。
> **Break-glass 寫入紀錄**：本檔與對應 vault 控制檔由 Antigravity（agy）依使用者明示指令直接寫入（agy 端尚無 parity-audited `obsidian-vault-manager` adapter，依 institution `30_maintenance.md` §1 記明原因）。

## 1. 制度變更摘要

1. **三方對等定位**：2026-11-24 ～ 2026-12-24 期間，**Claude Code × Codex × Antigravity（agy）** 三方同為對等 primary harness。
2. **agy 討論／發想模型優先序**（2026-11-24 經 `agy models` 與 `agy --help` 實查確認）：
   - **優先**：**Gemini 4 Neon (XHigh)**（`--model gemini-4-neon-xhigh --effort xhigh`）
   - **額度用完 fallback**：**Claude Opus 5.5 (High)**（`--model claude-opus-5-5-high --effort high`；互動模式以 `/model` 切換，headless 須明確記錄切換原因，禁止靜默換型號）。
3. **點子發想與三方收斂規則**：
   - 無論點子從哪一方發起，凡經過 agy 思考或參與討論，皆須依上述模型優先序進行思考。
   - 若由 agy 主持發想：先自行提出點子 → 視任務委派旗下模型或 Claude / Codex 平台分工 → 與另兩方同 session 往返（各用 `session_id` / `codex exec resume` / `agy --resume <conversation_id>`，最大呼叫深度為 1，禁止 headless 對手互相 fan-out）達成**三方收斂**後，再由主持方統一回報使用者。

## 2. 同步修改範圍

- **institution 正本**（`/home/alanyh/.agents/institution/`）：`README.md`、`00_diagnosis.md`、`10_model_dispatch.md`、`20_judgment_rubrics.md`、`40_harness_continuity.md`、`50_git_control.md`、`.githooks/commit-msg`、`indexes/agy_GEMINI.md`。
- **vault 與 runtime adapters**：`.agents/consensus.md`、`.agents/handoff.md`、`.agents/agents/antigravity-consultant.md`、`/root/.claude/agents/antigravity-consultant.md`、`.codex/agents/antigravity-consultant.toml`、`/root/.codex/agents/antigravity-consultant.toml`、`.codex/AGENTS.global.md`、`/root/.codex/AGENTS.md`、`index.md`、`log.md`。

## 3. 已知邊界與待驗證項

- **Capability parity 未自動擴及 agy**：`audit_harness_parity.py` 目前仍稽核 Claude × Codex 的四 agents／四 skills／兩專案；agy 尚無獨立 `obsidian-vault-manager`／`code-reviewer` runtime adapter，不可逆動作（kill/launch/刪檔/push git）仍須使用者明確授權。
- **GT_expand `.githooks/commit-msg` 未動**：為免在實驗期間更動專案工作樹，僅更新 `institution/.githooks/commit-msg` 支援 `[agy]` 前綴。
- **容器沙箱限制**：Docker 容器內無 unprivileged userns，`agy` 預設沙箱無法執行外部 CLI（同 Codex bwrap 問題）；agy 端呼叫本機 `claude`/`codex` CLI 需於單一指令獲使用者授權繞過沙箱，或改由 Claude/Codex 端發起三方往返。
- **待首案實測**：`gemini-4-neon-xhigh`、`claude-opus-5-5-high` 與 `agy --resume <conversation_id>` 的實際 headless 多輪往返將於首次三方共識時實測驗證並補記。
