# Claude Subagent Delegation

讓 Claude Code 主代理透過 `CLAUDE.md` 的一句提示讀取個人全域 skill，主動把任務委派給內建 Agent tool 的子代理（Opus、Sonnet）。只在能省下主代理 context 或提升品質、且驗證成本低於自己做時委派。

主 skill `delegate` 只用 Claude Code 自己的工具，不依賴其他 harness，名冊裡只有 subagents。其餘由使用者在 session 中輸入附加 skill 的指令開放，主代理無法自行載入。附加 skill 依 harness 和角色各一個：

| | Subagents：接委派的工作 | Advisor：給第二意見 |
| --- | --- | --- |
| Claude Code（Agent tool） | 主 skill `delegate`，一律可用 | `/advisor-claude`（Opus 主代理問 Fable，Fable 主代理問 Opus） |
| Codex CLI（GPT） | `/delegate-codex` | `/advisor-codex` |
| Antigravity CLI `agy`（Gemini） | `/delegate-agy` | `/advisor-agy` |

Advisor 平常在搭建前給第二意見，分歧由使用者決定。使用者說自己不在電腦前或要去睡了，主代理才進入離席模式：不再停下來問使用者，有問題改問 advisor，代替使用者決定，把任務做完。

版本資料夾以主代理模型命名。`claude-opus-5-6` 是目前的版本：主代理可以是 Claude Fable 5.2 或 Claude Opus 5.6，每個 session 擇一，兩者共用同一份 skill。舊版原樣保留當紀錄：`claude-fable-5-2-opus-5-5`（Fable 5.2 或 Opus 5.5 主代理）與 `claude-opus-5-5`（只支援 Opus 5.5 主代理）。Codex 版見 [lite-codex-subagent-delegation](https://github.com/workingyuanyuan/lite-codex-subagent-delegation)，Antigravity 版見 [lite-agy-subagent-delegation](https://github.com/workingyuanyuan/lite-agy-subagent-delegation)。

## 檔案

```text
claude-opus-5-6/                目前的版本（Fable 5.2 或 Opus 5.6 主代理）
  CLAUDE.md
  MODEL-SELECTION.md
  skills/
    delegate/                   主 skill
      SKILL.md
    delegate-codex/             附加 skill：Codex CLI 的 subagents
      SKILL.md
    delegate-agy/               附加 skill：agy 的 subagent
      SKILL.md
    advisor-codex/              附加 skill：Codex CLI 的 advisor
      SKILL.md
    advisor-agy/                附加 skill：agy 的 advisor
      SKILL.md
    advisor-claude/             附加 skill：Agent tool 的 advisor
      SKILL.md
claude-fable-5-2-opus-5-5/      前一版（Fable 5.2 或 Opus 5.5 主代理）
claude-opus-5-5/                更早的版本（只支援 Opus 5.5 主代理）
```

- [CLAUDE.md](claude-opus-5-6/CLAUDE.md)：加入個人全域指令的英文入口句。
- [delegate/SKILL.md](claude-opus-5-6/skills/delegate/SKILL.md)：英文委派策略、advisor 與離席模式的規則、brief 與驗收規則、Agent tool 的呼叫方式。
- [delegate-codex/SKILL.md](claude-opus-5-6/skills/delegate-codex/SKILL.md)、[delegate-agy/SKILL.md](claude-opus-5-6/skills/delegate-agy/SKILL.md)：subagents 的名冊列與 CLI 呼叫方式，其餘規則沿用 `delegate`。
- [advisor-codex/SKILL.md](claude-opus-5-6/skills/advisor-codex/SKILL.md)、[advisor-agy/SKILL.md](claude-opus-5-6/skills/advisor-agy/SKILL.md)、[advisor-claude/SKILL.md](claude-opus-5-6/skills/advisor-claude/SKILL.md)：advisor 的名冊列與唯讀的呼叫方式，規則在 `delegate` 的 Advisors 與 Away mode 兩節。
- [MODEL-SELECTION.md](claude-opus-5-6/MODEL-SELECTION.md)：選模型的依據、實測紀錄與分數快照。只在升級 skill 時讀，不安裝。

## 前置需求

- 主 skill 只需要 Claude Code。
- `delegate-codex`、`advisor-codex` 需要已登入的 [Codex CLI](https://github.com/openai/codex)（已驗證 0.163）；`delegate-agy`、`advisor-agy` 需要已登入的 [Antigravity CLI](https://antigravity.google/docs/cli/reference/) `agy`（已驗證 1.5.30）。`advisor-claude` 只需要 Claude Code。
- 支援 Windows（PowerShell / Git Bash）與 WSL / Linux（bash）；skill 只描述指令參數，由主代理依當下 shell 寫出對應語法。

## 手動安裝

### 1. 複製 skill 資料夾

將 `claude-opus-5-6/skills/delegate` 整個資料夾複製到個人技能目錄；要用哪個附加 skill，就一併複製它的資料夾（`delegate-codex`、`delegate-agy`、`advisor-codex`、`advisor-agy`、`advisor-claude`）：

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
/advisor-agy
```

同一個 harness 的兩個角色分開載入：只輸入 `/advisor-codex` 時，主代理只能向 Astra 詢問意見，不能把實作派給它；要兩種都開就兩個指令都輸入。

依 Claude Code 文件，在終端機的互動提示可以把多個指令寫在同一則訊息開頭（`/delegate-codex /advisor-agy`）；`claude -p` 與 Agent SDK 只會載入第一個（已實測 `claude -p`，Claude Code 2.1.332）。

載入後，這些模型加入主代理的名冊直到 session 結束，主代理依自己的判斷使用。沒有載入時，主代理只用主 skill 的名冊。附加 skill 的 description 不佔 context。

載入 advisor 之後，新專案、新功能或改版開始搭建前，主代理會平行、唯讀地詢問名冊中所有 advisor，把採納點與分歧呈報使用者，分歧由使用者決定後才動工（離席模式除外）。

## 離席模式

預設關閉。使用者在訊息裡說自己不在電腦前或要去睡了才開始，例如：

```text
我要去睡了。有問題就詢問其他代理的第二意見。
```

使用者傳來下一則訊息時結束。開啟期間：

- 主代理不停下來等使用者，一直做到任務完成。
- 原本要問使用者的問題，改成問名冊中所有 advisor；主代理權衡回答、使用者說過的話和手上的證據，依使用者最可能的選擇決定。advisor 意見分歧時由主代理決定；搭建前的分歧與 worker 結論的分歧也一樣。
- 名冊中沒有 advisor，或都無法使用時，主代理自己決定。
- 只有做了就無法復原的步驟，以及需要使用者才有的東西（例如登入）的步驟留給使用者，其餘照做。
- 主代理在最後的報告列出每個代替使用者做的決定：問題、各 advisor 的立場、選擇與理由。

要有 advisor 可問，先輸入 `/advisor-*` 再說自己要離開；離席模式本身不會載入附加 skill。

## 委派策略

主 skill：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| Opus（Agent tool） | `high` | 要 merge 但大到會吃滿主代理 context 的程式碼；Fable 主代理另加漏掉細節代價高、可驗證的細緻工作。其餘要 merge 的程式碼由主代理自己寫。brief 要寫明範圍上限 |
| Sonnet（Agent tool） | `high` | 機械性編輯、大量文字或資料處理、不 merge 的程式碼（重現腳本、資料腳本、一次性工具）；只在測試、build 或腳本能驗收時 |

`delegate-codex`：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | 要 merge 的程式碼（主代理或 worker 寫的）交付前的 code review，含大型或高風險 diff；不 merge 的後端工作 |
| `gpt-6.3-astra` | `medium` | 從零到一的端到端開發（含前端視覺、3D 互動）；跨架構或跨引擎的遷移與重構 |

`delegate-agy`：

| 模型 | effort | 適用工作 |
| --- | --- | --- |
| `gemini-helium-medium` | ID 內 | 影音判斷 |

Advisor（各由一個附加 skill 提供，只回答問題，不接實作）：

| 附加 skill | 模型 | effort | 適用工作 |
| --- | --- | --- | --- |
| `advisor-codex` | `gpt-6.3-astra` | `medium` | Advisor；另加動手前的根因假設 |
| `advisor-agy` | `gemini-4-neon-medium` | ID 內 | Advisor；另加效能與體積優化的建議 |
| `advisor-claude` | Fable（Agent tool，Opus 主代理時） | `medium` | Advisor；另加卡關時的出路、替代方案，以及程式碼已經夠好時放行或再迭代的判斷 |
| `advisor-claude` | Opus（Agent tool，Fable 主代理時） | `high` | Advisor；另加檢查計畫或成果漏掉的細節 |

寫檔委派直接執行；只讀委派可平行，寫檔委派期間主代理不改同一工作目錄，平行寫檔用 git worktree。每次委派的 brief 與輸出存於 `~/.local/state/delegation-log/<專案>/`（專案是 git 根目錄的名稱，檔名已存在時加 `-2`、`-3`），採納與驗收結果記在同一資料夾的 `outcomes.md`。批次委派先試跑一份，遇到額度錯誤就停送；某個模型無法使用時，主代理告知使用者一次後繼續。委派結果一律視為未驗證，主代理負責最終驗收與整合。

## 授權

[MIT](LICENSE)
