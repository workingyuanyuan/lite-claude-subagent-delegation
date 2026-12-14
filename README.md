# Claude Subagent Delegation

讓 Claude Code 主代理透過 `CLAUDE.md` 的一句提示讀取個人全域 skill，主動把任務委派給內建 Agent tool 的子代理（Fable、Opus、Haiku）。只在能省下主代理 context 或提升品質、且驗證成本低於自己做時委派。

主 skill `delegate` 只用 Claude Code 自己的工具，不依賴其他 harness。要讓主代理也能委派給 Codex CLI（GPT）或 Antigravity CLI `agy`（Gemini），由使用者在 session 中輸入附加 skill 的指令；主代理無法自行載入附加 skill。

版本資料夾以支援的主代理模型命名。`claude-fable-5-2-opus-5-5` 是目前的版本：主代理可以是 Claude Fable 5.2 或 Claude Opus 5.5，每個 session 擇一，兩者共用同一份 skill。`claude-opus-5-5` 是只支援 Opus 5.5 主代理的前一版，原樣保留當紀錄。Codex 版見 [lite-codex-subagent-delegation](https://github.com/workingyuanyuan/lite-codex-subagent-delegation)，Antigravity 版見 [lite-agy-subagent-delegation](https://github.com/workingyuanyuan/lite-agy-subagent-delegation)。

## 檔案

```text
claude-fable-5-2-opus-5-5/      目前的版本
  CLAUDE.md
  MODEL-SELECTION.md
  skills/
    delegate/                   主 skill
      SKILL.md
    delegate-codex/             附加 skill：Codex CLI
      SKILL.md
    delegate-agy/               附加 skill：agy
      SKILL.md
claude-opus-5-5/                前一版（只支援 Opus 5.5 主代理）
```

- [CLAUDE.md](claude-fable-5-2-opus-5-5/CLAUDE.md)：加入個人全域指令的英文入口句。
- [delegate/SKILL.md](claude-fable-5-2-opus-5-5/skills/delegate/SKILL.md)：英文委派策略、brief 與驗收規則、Agent tool 的呼叫方式。
- [delegate-codex/SKILL.md](claude-fable-5-2-opus-5-5/skills/delegate-codex/SKILL.md)、[delegate-agy/SKILL.md](claude-fable-5-2-opus-5-5/skills/delegate-agy/SKILL.md)：各自的名冊列與 CLI 呼叫方式，其餘規則沿用 `delegate`。
- [MODEL-SELECTION.md](claude-fable-5-2-opus-5-5/MODEL-SELECTION.md)：選模型的依據、實測紀錄與分數快照。只在升級 skill 時讀，不安裝。

## 前置需求

- 主 skill 只需要 Claude Code。
- `delegate-codex` 需要已登入的 [Codex CLI](https://github.com/openai/codex)（已驗證 0.163）；`delegate-agy` 需要已登入的 [Antigravity CLI](https://antigravity.google/docs/cli/reference/) `agy`（已驗證 1.5.25）。
- 支援 Windows（PowerShell / Git Bash）與 WSL / Linux（bash）；skill 只描述指令參數，由主代理依當下 shell 寫出對應語法。

## 手動安裝

### 1. 複製 skill 資料夾

將 `claude-fable-5-2-opus-5-5/skills/delegate` 整個資料夾複製到個人技能目錄；要用哪個附加 skill，就一併複製 `delegate-codex` 或 `delegate-agy`：

| 系統 | 個人技能目錄 |
| --- | --- |
| Windows | `%USERPROFILE%\.claude\skills` |
| macOS / Linux | `~/.claude/skills` |

完成後應為 `~/.claude/skills/delegate/SKILL.md`。在本機維護 repo 時，也可以改用 symlink 指向 repo 內的 `SKILL.md`。

### 2. 加入全域入口句

在 `~/.claude/CLAUDE.md`（Windows：`%USERPROFILE%\.claude\CLAUDE.md`）加入：

```text
Before delivering a design or merge-bound code, and whenever delegating would save your context or improve quality, read and follow the delegate skill and proactively delegate suitable tasks.
```

若已有其他委派 skill 的入口句，改成上句。附加 skill 不需要入口句。

### 3. 確認載入

開啟新對話，確認可用 skill 清單中出現 `delegate`，再以明確呼叫檢查：

```text
/delegate 請說明你讀取的 SKILL.md 路徑，以及各模型適合的任務。
```

## 使用附加 skill

在 session 中輸入指令，通常放在 session 開頭，一則訊息一個：

```text
/delegate-codex
```

```text
/delegate-agy
```

依 Claude Code 文件，在終端機的互動提示可以把兩個指令寫在同一則訊息開頭（`/delegate-codex /delegate-agy`）；`claude -p` 與 Agent SDK 只會載入第一個（已實測 `claude -p`，Claude Code 2.1.332）。

載入後，這些模型加入主代理的名冊直到 session 結束，主代理依自己的判斷使用，包含下方的固定檢查點。沒有載入時，主代理只用主 skill 的名冊。附加 skill 的 description 不佔 context。

## 委派策略

主 skill：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| Opus（Agent tool） | `high` | 要 merge 但大到會吃滿主代理 context 的程式碼，較小的由主代理自己寫 |
| Haiku（Agent tool） | `xhigh` | 機械性編輯、大量文字或資料處理；只在 brief 給齊輸入、腳本能驗收時 |
| Fable（Agent tool，僅 Opus 主代理） | `medium` | Advisor：搭建前的設計意見；不接實作 |

`delegate-codex`：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | 要 merge 的程式碼交付前的 code review，含大型或高風險 diff；不 merge 的後端工作 |
| `gpt-6.3-astra` | `medium` | Advisor：搭建前的設計討論與第二意見；動手前的根因假設。從零到一的端到端開發（含前端視覺、3D 互動）；跨架構或跨引擎的遷移與重構 |

`delegate-agy`：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| `gemini-4-carbon-medium` | ID 內 | Advisor：搭建前的設計意見；不接實作 |
| `gemini-4-neon-medium` | ID 內 | 影音判斷；效能與體積優化 |

新專案、新功能或改版開始搭建前，主代理會平行、唯讀地詢問名冊中所有 advisor，把採納點與分歧呈報使用者，分歧由使用者決定後才動工。

寫檔委派直接執行；只讀委派可平行，寫檔委派期間主代理不改同一工作目錄，平行寫檔用 git worktree。每次委派的 brief 與輸出存於 `~/.local/state/delegation-log/<專案>/`（專案是 git 根目錄的名稱），採納與驗收結果記在同一資料夾的 `outcomes.md`。批次委派先試跑一份，遇到額度錯誤就停送；某個模型無法使用時，主代理告知使用者一次後繼續。委派結果一律視為未驗證，主代理負責最終驗收與整合。

## 授權

[MIT](LICENSE)
