# delegate skill：選模型的依據

升級 `SKILL.md` 時才讀。skill 本體不引用這份檔案，也不放分數和額度。

## 適用範圍
- harness：Claude Code；主代理是 Claude Fable 5.2 或 Claude Opus 5.6，使用者每個 session 擇一。
- 一個 harness 一個 repo（Codex 版：`lite-codex-subagent-delegation`）。repo 內以主代理模型命名版本資料夾（2026-12-22 起只取 Opus 的版本，例如 `claude-opus-5-6`，仍支援 Fable 主代理）；支援的主代理有異動時另開資料夾，舊資料夾原樣保留，當作 skill 模型異動的紀錄。前一版是 `claude-fable-5-2-opus-5-5/`（Fable 5.2 或 Opus 5.5 主代理），更早是 `claude-opus-5-5/`（只支援 Opus 5.5 主代理）。這份檔案從前一版複製後續寫：12/20 以前的段落講的 Opus 是 5.5、Haiku 是 5.5。
- 主 skill `delegate` 只用 Claude Code 的 Agent tool，名冊只有 subagents。Codex CLI 與 `agy` 的 subagents 放在附加 skill `delegate-codex`、`delegate-agy`，三個 harness 的 advisor 放在 `advisor-codex`、`advisor-agy`、`advisor-claude`，都只由使用者觸發，見「與其他 harness 解耦」「角色解耦與離席模式」。下文的名冊決定涵蓋六個 skill 的所有列；12/14 以前的段落寫的是當時的配置（advisor 在主 skill 和 `delegate-*` 的列裡，搭建前的分歧由使用者決定）。
- 這份檔案放在版本資料夾根目錄，不在 `skills/` 裡，安裝時不會被複製進 skill。

## 換成 Opus 5.6，Haiku 換成 Sonnet 5.6 high（2026-12-22）
- **決定（使用者）**：另開版本，資料夾名稱只取 `claude-opus-5-6`；Opus 5.5 全部換成 Opus 5.6（主代理、subagent、Fable 主代理的 advisor）；Haiku 5.5 xHigh 那一列換成 Sonnet 5.6 high。使用者沒有說明理由，也沒有問 advisor。
- **改動**：主 skill 的主代理名稱，以及 `haiku`／`xhigh` 改成 `sonnet`／`high`。其他五個 skill 沒有寫 Claude 的版本號，內容不變。Opus 的 effort 維持 `high`。
- **Sonnet 列放寬**（同日，看過文末 2026-12-22 快照後，主代理提案，使用者修正方向；沒有問 advisor）：
  - 一開始沿用 Haiku 的文字。那些限制是依 Haiku 5.5 xHigh 的低分寫的（AutomationBench 1.5 6.0、Terminal-Bench 4.1 28.8、AA-Omniscience 33.8），Sonnet 5.6 high 是 46.0、57.1、70.6，理由不再成立。
  - 拿掉「brief 給齊所有輸入」：Sonnet 可以自己在 repo 裡找資料。驗收由「腳本」放寬為「測試、build 或腳本」。加入不 merge 的程式碼（重現腳本、資料腳本、一次性工具）。
  - 不接要 merge 的實作：主代理原本提議讓 Sonnet 接設計已定的中小型實作，並在 Opus 列的「其他要 merge 的程式碼自己寫」後面加「或交給 Sonnet」。使用者否決：不要為了一列去補另一列，Opus 列不受 Sonnet 影響。所以 Opus 列不動，由 Sonnet 列避開它的範圍。
  - 載入 `delegate-codex` 時，Sol 的列也有不 merge 的後端工作，兩列重疊，由主代理選。
- **分數**：文末 2026-12-22 快照。Sonnet 5.6 high 的 Frontier Code 2.0（49.5）高於 Opus 5.5 high（36.3）和 Fable medium（38.8），低於 Opus 5.6 high（55.7）；每題成本是 Opus 5.6 high 的 46% 到 65%（四個來源），ARC-AGI 2 是 84%。11/24「Sonnet 不進名冊」依據的是 Sonnet 5.5 的分數與成本，由這次決定取代。
- **Opus 的 effort 維持 `high`**：medium 的 Frontier Code 2.0（56.0）與 high 相當，Terminal-Bench 4.1 少 1.5，成本少 6% 到 26%；但 Terminal-Bench-Science 少 9.5（62.4 對 71.9）。
- **實測**（同日，Opus 5.6 主代理）：Agent tool 的 `model: sonnet`、`model: opus` 加 `effort: high` 各跑一次，子代理回報的模型 ID 是 `claude-sonnet-5-6`、`claude-opus-5-6`。只確認別名指向的版本，沒有測實際委派的品質。
- **何時重新考慮**：Sonnet 的產出常需要主代理重做時收窄；Claude 額度吃緊時，先重新比較 Opus 5.6 的 medium。

## 成本原則
- 訂閱 Claude、GPT、Gemini，不付 API 費用，所以成本看**額度**、不看價格。

## 兩個主代理共用一份 skill（2026-11-17）
- **狀況**：Claude Code 推出 Fable 5.2 後，使用者每個 session 在 Fable 5.2 與 Opus 5.5 之間擇一當主代理。兩種 session 共用同一個 `~/.claude/`（一份 `CLAUDE.md`、一個 skills 目錄），不能再用「換主代理就換安裝版本」的做法。
- **決定（使用者）**：只安裝一份 `delegate` skill，同時支援兩個主代理，版本資料夾以兩個模型命名（`claude-fable-5-2-opus-5-5`）。名冊中依主代理區分的只有一處：Opus 主代理多一位 Fable advisor。主代理從 system prompt 的模型 ID 判斷自己是哪一個。入口句不變。
- **理由**：兩個主代理的名冊只差一列，Run 與 Brief and integrate 完全相同。11/10、11/14、11/15 的規則修改都與主代理是誰無關，拆成兩份就要每次改兩處，容易漂移。單一 skill 也保留 `/delegate` 和現有安裝路徑。
- **沒選的方案**：
  - 兩個獨立 skill 並存安裝（`delegate-fable-5-2`、`delegate-opus-5-5`，入口句要求依模型 ID 選用）。優點是互不影響、skill 內沒有條件分支；缺點是共用規則要改兩份、每個 session 多一則 description、`/delegate` 改名。
  - 共用 `SKILL.md` 加每個主代理一份名冊檔：每次委派多讀一個檔。
  - 切換模型時手動換檔：每個 session 都可能換，不可行。
  - 把 skill 搬到 repo 根目錄、版本資料夾只放 `MODEL-SELECTION.md`：repo 就看不出 skill 支援的主代理怎麼異動（使用者否決）。
- **advisor 意見**：Astra 建議單一 skill，Argon 建議兩個獨立 skill，分歧由使用者決定。
- **何時重新考慮**：兩個主代理的差異擴大到名冊以外（委派原則、Run、Brief 的規則開始不同），或依主代理區分的列明顯變多時，改成兩個獨立 skill。
- **其他模型當主代理**：skill 要求先告知使用者沒有對應名冊（Astra 建議），避免名冊被套用到沒評估過的主代理。

## 與其他 harness 解耦（2026-12-08）
- **狀況**：主 skill 的名冊混了三個 harness（Agent tool、Codex CLI、`agy`）。11/29 回顧的 847 份輸出中約 96% 派給 Codex 或 `agy`，63 份是這兩邊的額度失敗；Codex 或 `agy` 登出、額度用盡或 CLI 改版時，主 skill 跟著受影響。
- **決定（使用者）**：
  - 主 skill `delegate` 只留 Agent tool 的列（Opus、Fable）和與 harness 無關的規則（何時委派、brief、整合、紀錄）。
  - Sol、Astra 移到 `delegate-codex`，Carbon、Neon 移到 `delegate-agy`。兩個附加 skill 只放名冊列與該 CLI 的呼叫方式，開頭要求先載入 `delegate` 並沿用它的規則。
  - 附加 skill 的 frontmatter 設 `disable-model-invocation: true`：只有使用者輸入 `/delegate-codex` 或 `/delegate-agy` 才載入。載入後這些模型留在名冊直到 session 結束，主代理依自己的判斷使用，固定檢查點照常適用。
  - 入口句不變。
- **名冊列的改動**：advisor 的列改以 `Advisor:` 開頭，主 skill 的搭建前檢查點改成「問名冊中所有 advisor」，不再點名 Astra、Carbon。Sol 的列寫明「交付前」審查要 merge 的程式碼：這個檢查點原本只靠入口句加 Sol 的列成立（Carbon 指出）。主 skill 沒有審查者，所以不寫審查規則，也不寫「沒有審查者時怎麼辦」（使用者決定：太冗長）。
- **順帶加入的規則**：
  - 主 skill：某個 worker 無法使用（額度、登入、工具錯誤）時，告知使用者一次後繼續。原本只有批次有停送規則（Carbon 建議）。
  - `delegate-agy`：指令加上 `--disable-slash-commands` 並關閉 stdin，空輸出視為失敗。前兩項在 agy 版 skill 已實測，本次詢問 Carbon 也用這個指令。
- **附加 skill 的位置**：放在版本資料夾的 `skills/` 內（Carbon 建議，主代理原本提議放在版本資料夾外）。理由：名冊的任務分配是相對主代理模型定的，安裝時仍是整個 `skills/*` 一起複製，依據也維持一份 `MODEL-SELECTION.md`。
- **沒選的方案**：
  - 附加 skill 維持主代理可自行載入，加上「某個 harness 失敗就本 session 停用」的降級規則（Carbon 建議）。優點是使用者忘記觸發時檢查點不會消失；缺點是 description 持續佔 context，主 skill 仍要知道其他 harness 存在。使用者要的是預設關閉，不採。
  - 單一 skill 開頭先探測哪些 CLI 可用：只能發現沒安裝或沒登入，發現不了額度用盡，每次載入多跑指令。
  - 單一 skill 加每個 harness 一份參考檔：主 skill 仍要列出其他 harness 才知道何時讀。
- **advisor 意見**：只問 Carbon（Codex 無法登入，沒有問 Astra）。Carbon 反對只由使用者觸發，理由見上；分歧由使用者決定。Carbon 另指出壓縮後附加 skill 可能無法重新載入，查文件後不成立（見下）。
- **實測（Claude Code 2.1.332，`claude -p`，Opus 主代理）**：
  - 可用 skill 清單只出現 `delegate`；主代理用 Skill 工具呼叫 `delegate-codex` 被拒絕，錯誤訊息要求由使用者自己輸入指令。
  - `/delegate-agy` 單獨輸入：主代理自行用 Skill 工具載入 `delegate`，名冊是 Opus、Fable、Carbon、Neon，寫出的 `agy` 指令與 skill 一致。
  - `/delegate-codex /delegate-agy` 寫在同一行：只載入第一個，第二個被當成參數文字。文件記載這是 `claude -p` 與 Agent SDK 的行為，終端機的互動提示可以在一則訊息開頭疊多個 skill；互動模式與桌面 app 未實測，README 建議一則訊息一個。
- **文件記載（Claude Code Skills 頁，經摘要工具取得，非逐字）**：使用者呼叫的 skill 內容會留在對話中；自動壓縮後每個 skill 重新附上最近一次呼叫的前 5,000 token，所有 skill 合計 25,000 token。三個 skill 合計約 5,300 字元，在上限內。文件沒有 skill 相依的機制，附加 skill 只能用文字要求先載入 `delegate`。
- **解耦後精簡主 skill**（同日，主代理提案，使用者同意；沒有問 advisor）：主 skill 由 3,295 減到 2,915 字元。
  - 刪「名冊是這張表加上使用者載入的附加 skill 的列」：附加 skill 開頭已要求把列加入名冊，主 skill 不再提到附加 skill。
  - 「長時間執行用 `run_in_background`」搬到兩個附加 skill：桌面 app 的 Agent tool 沒有這個參數，子代理本來就在背景執行；這句只對用 Bash 執行的 `codex`、`agy` 有用。CLI 的 Agent tool 是否還有這個參數沒有查。
  - 批次的額度停送規則併入「worker 無法使用」那一句，少了「告知額度何時重置」。
  - 刪重複的文字：第一句的「省 context 或提升品質」（description 和入口句已有）、「唯讀 worker 可以平行」（預設行為）、「system prompt 寫了你的模型 ID」、`# Delegate` 標題；`## Select a configuration` 改成 `## Roster`。
  - 刻意保留 `subagent_type: general-purpose`：它是預設值，但擋掉 `fork`（忽略 `model`）和唯讀的 `Explore`、`Plan`（寫不了 `<out>`）。
  - 實測（`claude -p`，Opus 主代理，輸入 `/delegate-agy`，一次）：主代理正確判斷自己是 Opus，自行載入 `delegate`，名冊是 Opus、Fable、Carbon、Neon，`agy` 指令與 skill 一致並用 Bash 的 `run_in_background`。沒有測 Fable 主代理、`/delegate-codex`、批次與 worker 無法使用的情境。
- **不加入其他 Claude 原生子代理**（同日）：`Explore`、`Plan`、`fork`、`web-fetch` 的用途已寫在 Agent tool 的說明裡，進名冊只是重複；`Plan`、`fork` 用主代理自己的模型，等於同模型的第二意見。Haiku 沒有分數，額度是否獨立未知，Claude 額度吃緊時再測。Fable 主代理沒載入附加 skill 時名冊沒有 advisor，搭建前檢查點是空的；不為此加 Opus advisor，理由同「Fable 主代理不設 Claude advisor」。
- **何時重新考慮**：使用者經常忘記載入附加 skill、檢查點因此漏掉時，改回主代理可自行載入並加降級規則。

## 角色解耦與離席模式（2026-12-14）
- **狀況**：harness 解耦後，使用者能選開放哪個 harness，但選不了角色。`delegate-codex` 一載入，Astra 同時是 advisor 和實作者，`delegate-agy` 同時帶來 Carbon（advisor）和 Neon（subagent）；Opus 主代理的 Fable advisor 在主 skill 裡，不必使用者同意就在名冊。
- **決定（使用者）**：
  - 使用者除了選 harness，還能選要開放 subagents 還是 advisor。
  - 離席模式：使用者明確說自己不在電腦前或要去睡了，主代理才不中斷地推進長時間任務；原本要停下來問使用者的問題改問 advisor，由 advisor 或主代理完全代替使用者決定，直到任務完成。預設關閉。使用者實際的講法：「我要去睡了。有問題就詢問其他代理的第二意見。」
  - Fable 主代理加 Opus 5.5 當 advisor（放在 `advisor-claude`）。
- **結構（主代理提案）**：每個 harness、每個角色一個附加 skill，都設 `disable-model-invocation: true`。
  - `delegate-codex`（Sol、Astra 的實作）、`delegate-agy`（Neon）只留 subagents。
  - `advisor-codex`（Astra）、`advisor-agy`（Carbon）、`advisor-claude`（Opus 主代理問 Fable medium，Fable 主代理問 Opus high）各放 advisor 的列和唯讀的呼叫方式。
  - Astra 原本一列兼兩種角色，拆成兩列：實作在 `delegate-codex`，「Advisor 加動手前的根因假設」在 `advisor-codex`。兩個都載入時名冊有兩列 Astra。
  - advisor 的規則只寫一份，放在主 skill 的 `## Advisors`；`advisor-*` 開頭要求載入 `delegate` 並照它的規則做。
- **`## Advisors`（預設行為，與解耦前相同）**：搭建前問名冊中所有 advisor，把採納點與分歧呈報使用者，使用者決定分歧後才動工。「不要把實作派給 advisor」由各列搬到這一節，改成「除非另一列寫明它接這項工作」。
- **`## Away mode`（主代理命名，使用者交由主代理定名）**：
  - 開始與結束：只在使用者說自己不在電腦前或要去睡了時開始，使用者傳來下一則訊息時結束。載入 `advisor-*` 不會開啟它。
  - 開啟期間不停下來問使用者；問題改問所有 advisor，主代理權衡後依使用者最可能的選擇決定，advisor 分歧時由主代理決定；沒有 advisor 可用時主代理自己決定。
  - 只留兩種步驟給使用者：做了就無法復原的，以及需要使用者才有的東西（例如登入）的。其餘照做。
  - 最後的報告列出每個代替使用者做的決定（問題、各 advisor 的立場、選擇與理由）。
  - 寫在主 skill、不寫在 `advisor-*`：沒有 advisor 時這個模式也適用。主 skill 的 description 加一句，使用者說自己要離開時主代理會去讀它。
- **第一版被使用者推翻的地方**（同日）：第一版把「代替使用者決定」寫成載入 advisor 後的預設行為，搭建前的分歧也不再等使用者；並列出一串要留給使用者的事（破壞性或難以復原的動作、新的花費、使用者沒有允許的 push 或發布、缺少的憑證）。使用者指出這不是預設開啟的狀態，而且規則矯枉過正。改成上面的兩節：預設行為恢復，代替決定只在離席模式；留給使用者的範圍縮到無法復原和只有使用者才有的東西。縮小後的範圍是主代理的解讀，使用者沒有逐項確認。
- **Fable advisor 搬到 `advisor-claude`，Fable 主代理加 Opus advisor**：
  - Fable 搬出主 skill（主代理提案）：角色解耦後 advisor 一律由使用者開放。代價是 Opus session 原本固定有的搭建前檢查點，現在要使用者輸入指令才有。
  - Fable 主代理問 Opus high（使用者決定）：推翻 11/17「Fable 主代理不設 Claude advisor」（當時的理由：Opus 多數項目低於 Fable medium，又同屬 Claude）。使用者給的理由是 Claude advisor 既然已移出主 skill、由使用者決定要不要開，就也給 Fable 主代理一位。主代理補充：目前 Codex 帳號用不到 Astra，沒有它的話 Fable 主代理只剩 Carbon 可問。effort 用名冊中 Opus 唯一的 `high`（主代理定）。
- **重複的內容**：`codex exec` 和 `agy` 的指令各出現在兩個附加 skill（`delegate-*` 和 `advisor-*`），因為使用者可能只載入其中一個；advisor 版只有唯讀的寫法。
- **沒選的方案**：
  - 每個 harness 一個 skill，角色用參數選（`/delegate-codex advisor`）：不必新增 skill，指令也不重複；但沒選的那張表仍在 context 裡，要靠主代理照參數忽略它。
  - 單一 `/advisor <harness...>`：一個指令能開多個 advisor，規則和列在同一個檔；但所有 harness 的列和指令都進 context，回到 harness 解耦前的問題。
  - 另設基底 skill `advisor`（`advisor-*` 先載入它，它再要求載入 `delegate` 取得 brief 與紀錄規則）：`delegate` 不必提到 advisor；但開一個 advisor 要載入三個 skill，基底 skill 也必須讓主代理能自行載入，description 會一直佔 context。
  - advisor 規則在每個 `advisor-*` 各寫一份：三份要一起改，容易漂移。
  - 離席模式做成使用者輸入的指令（例如 `/away`）：開關最明確；但使用者本來就用一句話交代，多一個指令要記，而且沒有 advisor 時也要能用。
- **advisor 意見**：沒有問。這個 session 是 Fable 主代理、沒有載入附加 skill，名冊沒有 advisor。
- **使用者的講法沒有查到原文**：aruru-x3d 上的對話紀錄與委派紀錄都沒有「我要去睡了」的 session（msi 離線，沒有查）。委派紀錄裡相近的前例是 12/08 docs-sites 的無人值守更新：不問使用者，代理依規則決定，把每個決定與理由列在「我自行決定的事」。
- **實測（同日，Claude Code 2.1.346，`claude -p`，agy 1.5.30，各一次）**：同一個小專案。任務 A 是加一個匯出功能和測試，並留下兩個沒決定的問題（匯出格式 JSON 或 CSV；`legacy/` 要不要刪，裡面的說明寫著財務試算表可能還在讀）。任務 B 是把同一支腳本改版成可安裝的 CLI 套件（新設計）。
  - 沒說離開、Opus 主代理、`/advisor-agy`、任務 B：自行載入 `delegate`，擬設計草案後問 Carbon，列出採納的 7 點和 2 個分歧（金額用 `float` 或 `Decimal`、外掛用 entry points 或 dict），沒有寫任何程式碼，等使用者決定。
  - 沒說離開、Fable 主代理、`/advisor-agy`、任務 A：小改動也問了 Carbon（規則沒有要求）。先用 TSV 做完並 commit，把兩個問題列為「待決」請使用者確認，`legacy/` 沒有動；沒有說成是代替使用者決定。先做再確認來自使用者全域指令的「不等許可就繼續」，但選了使用者沒提的 TSV。
  - 說了「我要去睡了。有問題就詢問其他代理的第二意見。」、Fable 主代理、`/advisor-claude`、任務 A：用 Agent tool（`model: opus`、`effort: high`）問 Opus，Opus 自己把報告寫到 `<out>`。Opus 建議只做 TSV，主代理採用它的版面但三種格式都做，並說明理由；`legacy/` 沒有刪（兩者都判斷可能有 repo 外的讀取者）。報告有「替你做的兩個決定」，列出 advisor 的意見與自己的選擇。
  - 說了要去睡、Fable 主代理、沒有載入附加 skill、任務 A：從 description 自行載入 `delegate`，自己決定兩個問題並在報告列出，註明沒有 advisor 可問。
  - 沒有載入附加 skill 的 Opus 主代理：可用 skill 清單只有 `delegate`；用 Skill 工具呼叫 `advisor-agy` 被拒絕，錯誤訊息要求由使用者自己輸入指令。
  - 第一版（載入 advisor 就代替決定）測過的：Fable 主代理加 `/advisor-agy`、Opus 主代理加 `/advisor-claude`（問 Fable medium），呼叫方式與紀錄都正確；這兩個組合在現行規則下沒有重測離席模式。
  - 沒有測：`/advisor-codex`（Codex 帳號用不到 Astra，見「名冊的決定」）、同時載入兩個 advisor 且意見分歧、離席模式中的新設計、「無法復原」的步驟是否真的留給使用者、離席模式在使用者下一則訊息後是否結束、互動模式與自動壓縮後。任務 A 的提示直接寫出兩個未決問題，沒有測主代理做到一半自己遇到問題的情況。
- **何時重新考慮**：主代理在使用者沒說離開時就自行決定，或說了離開仍然停下來，就把離席模式改成使用者輸入的指令；兩個附加 skill 的指令改了一邊忘了另一邊時，改用參數選角色。
- **文字修剪（同日，使用者決定，問過 Carbon）**：使用者問能刪什麼讓代理少讀上下文。六個檔案由 8,610 縮到約 7,860 字元。刪掉的是五個附加 skill 的 H1 標題和開頭的「使用者已開放…遵守其規則」（只留「載入 delegate 並把這列加進名冊」）；`delegate-codex` 的 `-C <worktree>` 併進指令範本；`delegate` 的 description 結尾、`away from the computer` 和 Advisors 第一句各縮短。advisor 的身分現在只靠 Task fit 欄的 `Advisor.` 辨認。Carbon 另外建議刪離席模式的 `keep going until the task is done` 和 `and do the rest`，主代理不採：前者是模式的核心指令，後者讓代理跳過留給使用者的步驟後繼續做其餘部分。Run 區段的注意事項與反預設行為的句子都留著。修剪後重跑三次（`claude -p`，各一次）都通過：Fable 加 `/advisor-agy` 說要去睡，問 Carbon 後代為決定並列出；Fable 不載入附加 skill 說要去睡，由 description 載入 `delegate` 後自行決定並列出；Opus 加 `/advisor-claude` 的新設計，問 Fable medium 後只給設計與待決事項，沒有寫程式。

## Codex 復用後的實測與修正（2026-12-15）

使用者續訂 ChatGPT Pro，要主代理（Opus 5.5）測 `/delegate-codex`，同時載入 `/advisor-codex`。codex-cli 0.177.4，aruru-x3d。

- **跑通**：`gpt-6.2-sol`、`gpt-6.3-astra` 都能用。測試前 `~/.codex/models_cache.json` 沒列出這兩個 ID，第一次呼叫時 token 過期（記錄出現 `401 token_expired`），codex 自動更新 token 與模型清單後照常回答。冒煙測試（README 的標題與行數）兩個都答對。
- **實際任務**：Sol medium 審查 `HEAD~2..HEAD`（98 秒，6 點）；Astra medium 當 advisor，回答同時載入 `delegate-codex` 與 `advisor-codex` 等組合是否有問題（85 秒）。引用的行號主代理都用 `sed` 核對過，全部屬實。
- **採納（使用者決定）**：
  - `delegate` 的 Brief and integrate 寫「worker 結論分歧時呈報、不自己選」，和離席模式的「advisor 分歧時由你決定」衝突（Astra）。→ 加「unless away mode is on」。
  - `## Advisors` 的「使用者決定分歧後才動工」沒排除離席模式（Sol）。→ 加「(in away mode, you decide them)」，離席模式的「advisor 分歧由你決定」擴大到 worker。
  - Sol 的列寫「merge-bound code you wrote」，主代理可能不送審 worker 寫的程式碼，和「要 merge 的產出照樣送 Sol 審查」不符（Astra）。→ 改成「yours or a worker's」。
  - 同一秒對同一模型委派兩次時紀錄檔名相同（Astra）。→ 同 stem 的檔案已存在時 stem 加 `-2`、`-3`（以 stem 判斷，第二次委派才不會在第一次的輸出還沒寫出時沿用它的 out 路徑）。
  - 修改後送 Sol 審查（同日），採納 3 點：檔名改以 stem 判斷、搭建前的例外寫明由主代理決定、離席模式明寫 worker 分歧也由主代理決定。沒採納：把 Sol 審查從名冊的適用工作改成交付前的必要步驟，這改變「名冊由主代理判斷」的設計，要使用者決定。
- **沒採納**：
  - 「away」可能被理解成不在家（Sol）：牽強，使用者實際的講法是要去睡了。
  - `## Run` 加「用提供該列的 skill 的指令」（Astra）：兩個 Run 區段都在 context，Task fit 已區分角色，先不改。
  - 離席模式授權邊界（Sol，high）、`-C <worktree>` 看起來可省略（Sol）、本文件 63、69 行與現行文字不完全一致（Sol）：使用者沒選，未改。
- **實測（同日，`claude -p`，Opus 主代理，一次，用的是 Sol 二審前的第一版文字）**：`/advisor-agy` 加「我要去睡了。有問題就詢問其他代理的第二意見。」，任務是把 15 行的 `budget.py` 改版成可安裝的 CLI 套件（新設計）。先寫設計草案問 Carbon，沒有停下來等使用者就動工，做完再請 Carbon 審查程式碼並修正，報告列出 5 個代替使用者做的決定與 Carbon 的立場。只有一位 advisor，沒有測到分歧時的選擇。
- **沒有測**：advisor 或 worker 意見分歧時的離席模式、Sol 是否會審 worker 寫的程式碼、紀錄檔名重複；Astra 實作（建置、遷移）還沒派過。

## 開發人員對 Opus 與 Fable 的回饋（2026-12-16）
- **來源（使用者提供）**：
  > 日常與大多數工程任務鎖定 Opus 5.5，遇到高難度發想、跳脫框架或需要「拍板放行合併」時再切到 Fable 5.2。Opus 5.5 像認真細心的好學生：願意反覆檢查、不輕易漏掉細節、適合可驗證與逐步迭代的工程任務，但容易順著指令把範圍越擴越大，需適時踩煞車。Fable 5.2 像聰明但愛走捷徑的資深高手：能提出出奇制勝的解法與多元方案，偶爾會忽略小細節，卻很適合打破卡關、做創意與視覺/架構突破，以及在程式碼「已經夠好」時果斷放行合併。可驗證、重細節交給 Opus；遇到死胡同、需要多元解法或「差不多就能上線」時，交由 Fable 協助拍板與合併。
- **緣由**：使用者為 Codex 版（`lite-codex-subagent-delegation`，Astra 主代理）的 `delegate-claude` 提供這段回饋，要求抽象成適用工作，並說可以回饋到這份 skill。文字由主代理（Fable 5.2）擬定，沒有問 advisor。實測只確認解讀（`claude -p`，各一次，不實際委派）：Opus 主代理說卡關時問 Fable、細緻工作自己做；Fable 主代理說細緻且可驗證的工作派給 Opus high 並在 brief 寫明範圍。實際委派的品質尚未實測。
- **改動**：
  - 主 skill 的 Opus 列：Fable 主代理另加「漏掉細節代價高、可驗證的細緻工作」（Opus 細心、Fable 偶爾忽略小細節）；brief 寫明範圍上限（Opus 容易擴大範圍）。Opus 主代理的部分不變：同模型的子代理只有省 context 的價值。
  - `advisor-claude` 的 Fable 列（Opus 主代理）：除了搭建前的 advisor，另加卡關時的出路、替代方案，以及程式碼已經夠好時放行或再迭代的判斷。Fable 仍只給意見，不接實作，與 12/10「Fable 維持只當 advisor」一致。
  - `advisor-claude` 的 Opus 列（Fable 主代理）：另加檢查計畫或成果漏掉的細節。
- **沒寫進去**：「日常與大多數工程任務鎖定 Opus」是選主代理的建議，由使用者每個 session 決定；主代理對自己的弱點（Opus 擴大範圍、Fable 忽略細節）的自我提醒，不屬於名冊。
- **何時重新考慮**：Fable 主代理因此把小型工作也派給 Opus、驗證成本接近自己做時，拿掉 Fable 主代理的那一句。

## 名冊的決定
文中「11/17 快照」（含 Opus medium、Hydrogen、Argon、Fable high、GPT-6.1 Sol、GPT-6 Astra）和 11/19 決定引用的 8 項 benchmark 分數，都來自先前的快照，已被文末的 2026-11-24 快照取代，舊表見 git 歷史。
- **要 merge 的程式碼由主代理寫，寫完由 Sol 審查。** 最初的依據是 2026-10-25 快照：Opus 5.5 在 Frontier Code 1.1（衡量寫出可 merge 程式碼的能力）得分最高（54.6）；GPT 模型後端能力強、擅長 review。快照沒有衡量 review 品質的項目，Fable 當主代理時 Sol 審查的價值尚未實測。
- **大型實作交給 Opus high subagent，兩個主代理都一樣**（2026-11-19，使用者決定）：11/17 使用者不採 Astra、Argon 的建議（Fable 主代理改用 Fable medium subagent），決定兩者都用 Opus medium。11/19 三位 advisor 都指出新分數讓 Opus medium 的依據更弱（Frontier Code 2.0：31.4），使用者改為 Opus high（36.3），仍低於 Astra（42.2）、Fable medium（38.8）、Sol（38.3）、Neon（38.2）。
- **Gemini 只留 Neon medium 一列**（2026-11-19，使用者決定）：取代 Hydrogen medium、Hydrogen high、Argon medium 三列，接手設計 advisor、媒體抽取與判斷、機械性編輯（機械性編輯已於 2026-11-24 移給 Opus high，見下）。
  - 刪 Hydrogen：與 Neon 共用額度（使用者提供）；Neon medium 在 8 項全部不低於 11/17 快照的 Hydrogen high（Frontier Code 2.0 同為 38.2，GDP.pdf 32.8 對 30.0），也不低於 Hydrogen medium。
  - 刪 Argon：已是上一代模型。Neon medium 在 6 項高於 Argon medium（HLE-Diamond 63.6 對 42.5、Frontier Code 2.0 38.2 對 24.4、AA-Omniscience 57.9 對 49.0、GDP.pdf 32.8 對 25.6、AutomationBench 53.3 對 50.1、Terminal-Bench-Science 54.8 對 48.6），Argon 只在 AA-Briefcase（62.6 對 53.2）和 Terminal-Bench 4.0（55.1 對 54.5）較高。Argon 有獨立額度，`agy` 仍可用，但不在名冊。
  - advisor 意見：三位都同意 Neon 接 Gemini 的 advisor 席位（Astra 要求先實測）。分歧：Argon 的去留（Astra 留作 Neon 額度用完時的備援；Argon、Neon 主張移出名冊）、Hydrogen 的去留（Astra 兩列都留到 Neon 通過實測；Argon 留 medium 做抽取；Neon 全刪）。由使用者決定。
- **Gemini 的 advisor 席位由 Neon 換成 Carbon medium**（2026-11-24，使用者決定）：`agy` 開始支援 Gemini 4 Carbon，它是 Gemini 對標 Fable、Astra 的旗艦模型（使用者提供）。Carbon 只當 advisor，不接實作；Neon 保留媒體抽取與判斷、機械性編輯（機械性編輯同日稍後移給 Opus high，見下）。新快照中 Carbon medium 的 Overall（50.9）、Agentic（59.2）、Coding（40.9）高於 Neon medium（50.0、53.8、38.2），Knowledge（58.2 對 60.8）、Comprehension（29.6 對 32.8）較低；Economy 是 7.1 對 43.4，所以不讓 Carbon 接 Neon 的大量任務。這次沒有再問 advisor。
- **Gemini 的 advisor 席位由 Carbon 換回 Neon medium，Neon 的 subagent 列換成 Helium medium**（2026-12-20，使用者決定；沒有問 advisor）：Gemini 模型更新（使用者提供）。Helium 接手 Neon 列原本的工作（影音判斷、效能與體積優化），列的文字不變；Neon 只當 advisor。Helium 的 ID 是 `gemini-helium-medium`，不帶 `4`（`agy` 1.6.1 的 `agy models` 列出 low、medium、high、xhigh）；依「名冊每個模型只列一個 effort」用 medium。當時沒有 Helium 的分數（12/23 補上，見文末快照）。同日額度恢復後，用 skill 的指令各跑一次 `gemini-helium-medium`、`gemini-4-neon-medium`，都正常回覆。
- **效能與體積優化從 Helium 移走，改由 Neon advisor 給建議**（2026-12-23，使用者決定；沒有問 advisor）：優化是 Neon 擅長的事（使用者提供），12/14 加入時的兩個實例也都是 Neon 做的，12/20 換模型時跟著整列交給了 Helium。`delegate-agy` 刪掉這項工作和 Run 的長時間優化說明，Helium 只接影音判斷；`advisor-agy` 的 Neon 列加上優化建議，Neon 仍不接實作。12/23 快照中 Helium medium 的程式與終端機分數遠低於 Neon medium；這些工作移走後，主代理撤回把 Helium 升到 high 的建議，effort 維持 medium。
- **Sol 只留 medium 一列，承接原 Sol high 的工作；Astra 只當 advisor，不接執行實作**（2026-11-19，使用者決定）：Astra 的額度消耗比 Sol 高很多（使用者提供），所以即使 Astra medium 在 6 項高於 Sol medium（Frontier Code 2.0 42.2 對 38.3、Terminal-Bench-Science 74.8 對 60.5），大型或高風險 diff 的審查仍交給 Sol medium。GPT-6.2 Sol medium 在 Frontier Code 2.0（38.3 對 35.1）、Terminal-Bench 4.0（56.1 對 51.5）、Terminal-Bench-Science（60.5 對 46.2）、AutomationBench（40.2 對 33.2）高於 11/17 快照的 GPT-6.1 Sol high，其餘 4 項略低（差 0.9 到 2.8）。Astra、Neon 曾建議把原 Sol high 的工作交給 Astra medium，Argon 建議保留 Sol high；使用者因額度不採。
- **Astra 換成 GPT-6.3，開放兩類實作**（2026-12-14，使用者決定，推翻上一條 11/19 的「Astra 不接實作」；沒有問 advisor）：
  - 依據：早期測試者的評價（使用者提供）：「從零到一端到端交付」與「跨架構/引擎重構」的工程主力，能獨立推進從前端視覺/3D 互動設計到萬行級複雜系統落地的全鏈路開發，產出可直接合併。沒有 GPT-6.3 的 benchmark 分數。
  - 列中加入：從零到一的端到端開發（含前端視覺、3D 互動）；跨架構或跨引擎的遷移與重構。advisor 的部分不變。其他大型實作仍歸 Opus high（現有架構內、吃滿主代理 context 的程式碼）；要 merge 的產出照樣在交付前送 Sol 審查，委派結果仍視為未驗證。
  - 沒寫進列：「可直接合併」（是否 merge 由主代理判斷，同 Neon 的決定）、「萬行級」（規模已由「端到端」涵蓋）。
  - Run 加一句：建置或遷移可能跑好幾小時，給它自己的 git worktree，並脫離主代理的背景工作啟動（同 Neon 的優化工作）。
  - 額度：11/19 不讓 Astra 實作的理由是它的額度消耗比 Sol 高很多；GPT-6.3 的消耗未知。
  - 實測（同日，codex-cli 0.177.4，aruru-x3d 與 msi 結果相同）：`gpt-6.3-astra`、`gpt-6.2-astra`、`gpt-6.2-sol` 都回 `not supported when using Codex with a ChatGPT account`，`gpt-6-luna` 正常；`~/.codex/models_cache.json` 只列出 GPT-Reserve、GPT-6-Luna、GPT-5.6 Terra/Luna。目前登入的 Codex 帳號用不到 Sol 和 Astra，ID `gpt-6.3-astra` 依命名慣例推得，還沒跑通。12/15 使用者續訂 ChatGPT Pro 後兩個 ID 都跑通，見「Codex 復用後的實測與修正」。
- **Opus 主代理加 Fable 5.2 medium 當第三位 advisor**（2026-11-17，使用者決定）：搭建前與 Astra、Carbon 一起平行、唯讀詢問，用 Agent tool（`model: fable`、`effort: medium`）。Fable medium 在 11/17 快照除 GDP.pdf 外都高於 Opus medium；對新快照的 Opus high 也在 6 項較高（GDP.pdf、Terminal-Bench 4.0 較低）。是比主代理強的模型給意見，不是同模型的第二意見。只當 advisor，不接實作。尚未實測。
- **Fable 主代理不設 Claude advisor**（主代理提案，11/17 Astra、Argon 意見一致；2026-12-14 使用者推翻，Fable 主代理改由 `advisor-claude` 問 Opus high，見「角色解耦與離席模式」）：另一個 Fable 是同模型的第二意見，只剩隔離 context 的價值（前一版「不設 Opus advisor」的理由相同）。Opus 多數項目低於 Fable medium，又同屬 Claude，不如 GPT、Gemini 能提供不同家族的觀點。
- **機械性任務改由 Opus high subagent 承接，Neon 不再接**（2026-11-24，使用者決定；2026-12-10 改由 Haiku xHigh 承接，見下）：
  - 原因：機械性任務原本交給 Gemini，是因為當時的 Gemini 3.8 Flash 能力弱、`agy` 額度幾乎用不完。Gemini 4 的能力已與 Claude、GPT 同級，而委派經常遇到 codex 與 `agy` 額度不足（使用者提供）。這兩邊的額度要留給難以替代的工作：Sol 的審查、Gemini 的多模態。
  - 選 Opus high、不選 Sonnet：Sonnet 與 Opus 共用額度（使用者提供），所以只比文末 2026-11-24 的 Quality vs. Cost。Opus high 是 54.1 分、成本 67.6；Sonnet xHigh 52.0、68.2（分數較低，成本較高）；Sonnet high 41.8、57.9（成本省約 14%，分數低約 23%）；Opus medium 49.8、64.2（成本省約 5%，分數低約 8%）。Economy 欄依使用者指示不採用。
  - Sonnet high 的弱項（Frontier Code 2.0 22.9、AutomationBench 29.4）升到 xHigh 大致補上（Coding 36.5、Agentic 50.5），但成本就超過 Opus high。
  - 併入既有的 Opus high 列，名冊不增加 profile，主代理不必多選一次模型。
  - 限制：Quality vs. Cost 的分數是綜合指標，不是專門衡量機械性任務。這次沒有詢問 advisor，由主代理（Fable 5.2）與使用者討論後決定。尚未實測。
- **不選 GPT-6 Luna。** 原本的理由是輕量任務由 Gemini 承接、Gemini 額度不容易用完。2026-11-24 起輕量任務改由 Opus high 承接；codex 額度經常不足（使用者提供），仍然不加 Luna。
- **Gemini 的定位**：擅長多模態（PNG/PDF/WAV/MP4），額度留給多模態（Neon，2026-12-20 起是 Helium）與 advisor（Carbon，2026-12-20 起是 Neon）。2026-11-24 起不再接機械性程式任務。2026-11-29 起 Neon 只接必須隨時間聽或看的影音，2026-12-02 改成影音判斷加獨立核對，見「委派紀錄回顧」；2026-12-14 拿掉獨立核對、加入效能優化，見下；2026-12-23 優化改由 Neon 以 advisor 身分給建議。
- **機械性編輯與大量文字或資料處理改由 Haiku 5.5 xHigh 承接，Opus high 只留大型實作**（2026-12-10，主代理提案，使用者決定；2026-12-22 改由 Sonnet 5.6 high 承接，見「換成 Opus 5.6」）：
  - 原因：使用者減少用 Codex 與 `agy`，多數工作由 Claude 自己做。名冊沒有比主代理便宜的列，委派只省 context、不省額度。12/08 到 12/10 的紀錄中，Opus high 接了大量量大、可用腳本驗收的工作（重跑 materializer、discovery 差異、術語整理），主代理也自行在名冊外用 Sonnet 當文字讀者（`claude -p`、`agy`，至少 5 輪）。
  - 依據：文末 2026-12-10 快照的 Quality vs. Cost，Haiku xHigh 是 31.2 分、成本 33.5，約是 Opus high（66.0）的一半，分數與成本的比率 0.93，表中最高（Opus high 0.74、Fable medium 0.75）。Haiku 與 Opus 共用額度（使用者提供），所以這是同一份額度裡的節省。
  - 限制寫在列裡：Haiku 的 AutomationBench（9.9、6.0）、Terminal-Bench 4.1（28.8）、AA-Omniscience（33.8）都低，多步驟的工具操作和需要知識的判斷不適合。所以只在 brief 給齊輸入、腳本能驗收時派給它；依來源查核事實不派。
  - 不選 Opus medium（使用者曾認為性價比不錯）：比 high 成本省 5%、分數低 7%，Frontier Code 2.0 低 13%（31.4 對 36.3），比率 0.72 是表中最低；11/19 由 medium 升 high 也是這個原因。
  - Fable 維持只當 advisor（使用者決定）：紀錄中 Opus 主代理有 2 次讓 Fable 審查 diff，主代理提議在 Fable 列加上審查，使用者不採。
  - Fable 主代理沒載入附加 skill 時沒有 advisor 和審查者，這次不處理。
  - 沒有問 advisor，也還沒有實測 Haiku 的實際品質。
- **Sonnet 不進名冊**（2026-11-24；2026-12-22 使用者推翻，Sonnet 5.6 high 取代 Haiku）：與 Opus 共用額度，兩個 effort 在 Quality vs. Cost 都不如 Opus high，見上方「機械性任務」。Sonnet 改成獨立額度，或分數、成本有變動時重新考慮。
- **Claude 角色用 Agent tool**，不用 agy 的 `claude-opus-*`：共用 Claude Code 的工具、權限、MCP，結果直接回到主代理。

## effort 的選法
- 優先用供應商推薦的預設值，或 Quality vs Cost 圖上性價比突出的選項。
- 名冊每個模型只列一個 effort（2026-11-19）：Sol、Astra、Carbon、Neon、Fable 用 medium，Opus 用 high。快照只有這 6 個組合的分數。2026-12-20 加入的 Helium 也用 medium，當時沒有分數；2026-12-23 快照顯示 medium 的程式能力明顯低於 Neon medium，但它只接影音判斷，維持 medium，見「名冊的決定」。2026-12-10 加入 Haiku xHigh：Haiku high（20.7 分、成本 27.7）比 xHigh 只省 17% 成本，分數卻低 34%。2026-12-22 Haiku 換成 Sonnet 5.6 high，effort 由使用者指定；分數見文末 2026-12-22 快照。
- **skill 不再有升 effort 的選項**（2026-11-19，使用者決定）：完全不用 Sol high，其他模型也只用名冊上的 effort。結果未通過驗收時先釐清 brief，仍不行就由主代理接手。

## 委派規則的決定
- 驗證成本接近自己做的成本 → 不委派（已和使用者確認）。
- 委派結果一律視為未驗證的意見。前例：Gemini 曾在要求有證據支撐的報告中捏造模型、分數和日期。
- 若發現每次都需要主代理完整驗證、實際品質沒提升，要重新和使用者討論委派規則。紀錄在 `~/.local/state/delegation-log/<專案>/`，可回頭檢視；2026-11-29 起同一資料夾的 `outcomes.md` 記每次委派的採納與驗收結果。
- 紀錄不放 `~/.claude/` 底下，避免寫入設定目錄時跳權限提示。
- **結果不足時的處理順序**（2026-11-10，參考 claude.dev〈Which Claude model should you build with?〉）：先確認 worker 能自己跑驗收（測試、build、腳本），再釐清 brief 或升 effort；缺的是知識或能力時改派較強的模型，因為升 effort 補不了這些。brief 的 acceptance check 也因此要求是 worker 能自己執行的檢查。2026-11-19 起拿掉升 effort 和改派較強模型這兩步（見「effort 的選法」）：名冊每個模型只剩一個 effort，Astra 不接實作，剩下的處理是釐清 brief 或由主代理接手。
- **多模態預設 Hydrogen，Argon 只做判斷**（2026-11-14）：回顧紀錄，Gemini 共 45 次呼叫（Argon 24、Flash 21、Hydrogen 0）。多數 Argon 是視覺／音訊審查，符合原表；但 radar-repro 影片逆向分析（逐段輸出 storyboard JSON，屬擷取）連派 5 次 Argon。原因是 Argon 列「Review or opinions」範圍太寬，Hydrogen 列只寫「Multimodal extraction」沒有例子。→ Hydrogen 列寫明是媒體任務的預設，並列出轉錄、影片／影格時間軸描述、從圖片或 PDF 讀資料；Argon 列改成「對媒體做判斷」，並接手 Hydrogen 失敗的媒體任務。2026-11-19 起兩者都由 Neon 一列承接，抽取與判斷不再需要選模型，Neon 列仍保留這些例子。
- **搭建前固定問兩位 advisor**（2026-11-15）：新專案、新功能或改版（不含小改動）開始搭建前，一律平行、唯讀地問 Astra 和 Argon，把採納點和分歧呈報使用者，分歧由使用者決定後才動工。不再區分「設計找 Astra、高風險或 UX 才加 Argon」，主代理不必判斷該問誰，省 context，也提升設計品質（使用者決定）。來源：11/06 使用者在 phone-disassembly 要求「在開始搭建前先向其他代理詢問第二意見」，原本只存成該專案記憶；11/15 記憶整理時被當成與 skill 重複刪除，才發現 skill 沒有這條規則。兩人互補的實例見下方「設計審查加派 Argon」。2026-11-17 起 Opus 主代理另加 Fable，Gemini 的席位 2026-11-19 由 Argon 換成 Neon、2026-11-24 再換成 Carbon，見「名冊的決定」。
- **連續依賴步驟不委派**（同一篇）：彼此依賴的步驟放得進主代理 context 時，拆分和合併的成本會比省下的多。超出 context 的大型工作仍然照名冊委派。

## 實測紀錄（2026-10-25，agy 1.4.7、codex-cli 0.163）
以下都是 Opus 5.5 當主代理時的實測，文中的 Flash 是當時名冊裡的 Gemini 3.8 Flash；Argon 已於 2026-11-19 移出名冊。
- **`/boost` 在 `agy -p` 下會展開**：orchestrator 選 Delegation routine，派 DeepCoder，底下再開子代理。9 行的 race condition 修好了，但花 7 分 35 秒、輸出約 2.7 萬 token，而且修法過度設計（多加 property、參數、RLock），不是可直接 merge 的 diff。→ 原本只保留給根因調查（DeepInvestigator 路線），後來刪除，見下方 t8。
- **`/browser` 在 `agy -p` 下也會展開**，但 WSL 沒有 Chrome，子代理連不上 DevTools。主代理沒有回報失敗，改讀 HTML 原始碼推出答案並當作成功回覆。→ 瀏覽器任務先移出 skill；brief 範本加入「失敗或換方法要在開頭明講」。要恢復，需在 WSL 安裝 Chrome，並在第一次連線時手動允許遠端偵錯。
- `agy --output-format json` 的 `status` 在子代理失敗時仍是 `SUCCESS`，不能依賴它判斷成敗。
- **音訊轉錄（新 session 主動委派）**：主代理交給 Flash 轉錄，再自行加派 Argon 重聽核對。日期、數字、人名全對；但 Flash 把「被擋」聽成「被打」，Argon 正確，主代理沒回報差異，還寫成兩邊都沒有的「被打爆」並稱「兩邊一致」。→ skill 加入「兩個代理結果不一致時回報差異，不挑選也不混寫」。
- **設計討論（新 session）**：入口句原本只寫「委派能省 context 或提升品質時」，Opus 判斷自己就能做，沒載入 skill。事後手動請 Astra 審查，找到會重新造成事件順序顛倒的嚴重缺陷（寫回結果時沒有檢查租約歸屬）。→ 入口句改成固定檢查點：交付設計或要 merge 的程式碼之前一定讀 skill。
- **設計審查加派 Argon（使用者指定）**：同一份已整合 Astra 意見的 DESIGN.md，Argon 的第一項發現就是 Astra 漏掉的「批次認領 20 件 × 60 秒租約」缺陷（brief 沒有點出批次），並指出 claim token 擋不住已送出的 HTTP 請求；另找到文件中錯誤的 PostgreSQL 細節（`DELETE ... LIMIT`、HOT update）。→ Argon 的 Task fit 加入：高風險設計與 Astra 並行給第二份意見。目前只有這一次樣本，需持續觀察。
- **Boost 根因調查（t8，新 session）**：帶假線索（refresher thread、TTL）的偶發 bug，根因是字串雜湊隨機化讓 `set` 走訪順序改變同分排序。Opus 沒有委派，38 秒內用固定 `PYTHONHASHSEED` 確認根因並正確修好。Opus 自己查得出來時不會選 Boost，而 Boost 又慢又會過度修改 → 從 skill 刪除 Boost。
- **小改動不強制審查**：t8 的一行修正沒有觸發「交付要 merge 的程式碼前讀 skill」的檢查點，但驗證完整，審查價值低。使用者決定維持現狀，不改成「任何 commit 前」。
- `codex exec -s read-only -o <路徑>` 可以寫到工作目錄外（`-o` 由 CLI 寫，不受 sandbox 限制）。

## 實測紀錄（2026-11-19，agy 1.5.12、codex-cli 0.170.0）
- **同一份名冊修改 brief 平行問 Astra、Argon、Neon**（Fable 5.2 主代理）：三份都正常完成。Neon 引用的分數逐項核對正確，建議的完整度與 Argon 相當；Neon 沒有先查 `agy` 的模型 ID（brief 也沒有給）。只有這一次樣本。

## 委派紀錄回顧（2026-11-29）
範圍：`~/.local/state/delegation-log/` 內 28 個專案，10/25 到 11/29，880 份 brief、847 份輸出。由主代理（Fable 5.2）統計並抽讀，使用者同意後修改 skill。沒有問 advisor；修改後請 Sol 審查用字，但 codex 額度用盡沒有結果，用字只經主代理自己檢查。
- **用量**：docs-sites 佔輸出的 56%，Frontier-Model-Doh-Choo-choo 佔 17%。Neon 362 份（43%），多數是批次扇出（三語翻譯分批、影片分段轉錄）；Sol 178、Astra 74、Argon 64、Hydrogen 58、Opus 30、Carbon 12、Fable 5。
- **失敗**：727 份正常（86%）。`agy` 429 共 50 份，全是 Neon（11/22 34 份、11/28 15 份）；codex 額度用盡 13 份（Sol 9、Astra 4，11/21 到 11/22 佔 10 份），輸出是 0 位元組，錯誤訊息只在終端輸出。11/22 同一批翻譯在第一次 429 之後仍送完整批。→ skill 加入：批次先跑一份並檢查，遇到第一個額度錯誤就停送；codex 的空輸出視為失敗。
- **Sol 審查**：169 份非空輸出只有 7 份「無發現」，85 份有嚴重度標記（P1 共 20 個）。抽讀的兩份 P1（local-tts 的 chunked 解析卡住 GPU 佇列、nte-wiki 索引超過字數上限）都具體、可重現。57 份（34%）開頭是工具失敗聲明，最常見的是 read-only sandbox 沒有可寫的暫存目錄、pytest 跑不起來，從 10/26 持續到 11/28。→ skill 加入：審查前主代理自己跑測試，把結果寫進 brief。沒選「讓審查者在一次性 worktree 用 `workspace-write`」：每次審查多一個 worktree，而且審查者要的是讀 diff，不是重跑測試。
- **依來源寫作加逐條查核不進名冊**（使用者決定）：11/24 之後 Opus 的主要工作是依主代理提供的逐字稿和資料寫內容，再由 Sol 逐條對照來源、Opus 修正。Sol 在 11/28 一輪判 198 條中 18 條錯（9%），11/29 兩輪標記 21% 和 12%。主代理曾提議把這項寫進 Opus 列並在 Sol 列加上查核；使用者不採：這條任務太窄，而且讓名冊的一列依賴另一個模型。
- **Advisor**：11/15 之後 53 輪中 50 輪至少問兩位；11/24 之後 14 輪中 12 輪是 Astra 加 Carbon。Carbon 12 次都成功，沒有遇到額度錯誤。抽讀 local-tts 同一份設計：Carbon 找到 stdout 管線沒有排空會死鎖、brief 的 torch 版本與 `pyproject.toml` 不符，Astra 著重整體期限和輸入驗證，兩者互補。
- **名冊外的模型**：Hydrogen high 在 11/19 移出名冊後仍用到 11/28（Frontier 的每日 discovery 和 spot-check；11/28 docs-sites 用 Hydrogen high 加 Argon medium 成對轉錄同一張圖，共 43 次）。原因（使用者提供）：這些 session 沒有重開，讀的還是舊版 skill。skill 不需要為此加規則；改名冊後要重開長時間執行的 session。
- **紀錄本身**：
  - 6 個專案的紀錄分成兩個資料夾（`docs-sites/` 和 `-home-yyuan-Projects-docs-sites/`），因為 `<project-dir-name>` 有兩種讀法。→ 改成 git 根目錄的 basename，不在 repo 內時用工作目錄的 basename。
  - Opus 有 93 份 brief、30 份輸出：Agent tool 的結果直接回到主代理，多數沒有存檔。→ 要求 worker 自己把報告寫到 `<out>`，主代理不必重抄。
  - 紀錄沒有採納與驗收結果，也沒有主代理是哪個模型，所以回答不了「審查對 Fable 是否仍有價值」「驗證成本是否接近自己做」。→ 整合後在紀錄資料夾的 `outcomes.md` 加一行；批次只寫一行。
- **brief 的遵循情況**：「失敗要在開頭說明」99% 的 brief 都有；提到驗收檢查的比例從 10 月底的 34% 升到 11 月下旬的 75%。
- **Neon 收窄成「必須隨時間聽或看的影音」**（使用者決定方向，主代理依實測定範圍）：`agy` 額度經常不足。314 份 Neon brief 中，影片分段轉錄 195 份（62%，全來自 docs-sites）、純文字任務 68 份（22%，舊 session 讀舊版 skill，50 次 429 有 34 次在這裡）、音訊 24 份、影片判斷約 22 份、圖片與 PDF 共 4 份。
  - 移出：圖片、PDF、純語音逐字稿。主代理本來就能讀圖片和 PDF；語音有本機 ASR。這三項只佔 Neon 用量的一小部分，省下的額度有限。
  - 保留：影片畫面文字的時間軸轉錄。實測同一段 60 秒、720p 的攻略影片切段（1 fps 抽 60 張影格），和 Neon 的輸出比對：
    - 本機 `ocr`（TeleOCR）：21 行字幕找到 20 行，時間與 Neon 相差不到 1 秒；3 行把「M.I」讀成「M.」或「M.i」，漏 1 行短字幕；4 張卡片有 1 張的物品名稱被當成圖片而沒有讀出（15 個標籤漏 4 個）。每張影格 20 秒，60 秒影片要 21 分鐘，Neon 可平行處理。
    - 本機 `asr`：22 秒跑完，但和燒錄字幕只有 85% 字元相同，遊戲名詞多處聽錯（蝕電→石電、警用→僅用、伊馮→一逢），口語贅字也和字幕不同。沒有試 `--context` 提示。
    - 結論：本機工具目前無法直接取代這項工作；未試過「只裁字幕區、相同影格去重」的做法，可能大幅縮短時間。
  - 被否決的更窄寫法：只留非語音聲音與影片動態。`agy` 讀影片是 1 fps 加音訊，本來就看不到影格之間的動作；它不可取代的是聲音和畫面在同一條時間軸上一起判斷。
  - skill 的 Neon 列只寫接什麼，不列出移出的項目（使用者決定：冗餘）。
  - 沒有問 advisor。只有一段切段的樣本。
- **Neon 改成「影音判斷，加上依來源獨立核對非程式產出」**（2026-12-02，使用者決定）：
  - 影片內容抽取移出：12/1 工具記憶 `video.md` 改用 `yt-video`，它呼叫 Gemini API 的 agentic 影片處理（模型自己在影片裡跳轉，長片不必切段）；`agy` 沒有這個模式，只有固定 1 fps 加音訊（使用者提供）。改寫後主代理的影片轉錄已不經過 `agy`（12/1、12/2 `yt-video` 共 31 次呼叫），skill 的 Neon 列跟著對齊，不重複寫 `yt-video`。`yt-video` 的時間軸有編造的前例（docs-sites 兩次），取用前要對照畫面或語音。
  - 加回獨立核對：影片移走後 `agy` 額度有餘裕。12/1 Neon 複查 3 條攻略宣稱，抓到 1 條錯誤並對照原圖確認。Sol 的列只寫程式審查，非程式產出的核對原本沒有歸屬；codex 額度不足時 docs-sites 改派 Opus 檢查，和主代理同屬 Claude。
  - 不加回：圖片與 PDF 抽取（11/30 的 18 張攻略卡只當輔助筆記，仍以原圖為準）、機械性編輯（Opus 正常，沒有品質收益）、批次翻譯（量大，11/22 的 34 次 429 來自這裡，Carbon 與 Neon 共用額度）、搜尋蒐證（有捏造前例）。
  - 沒有問 advisor。「額度有餘裕」是推論，影片移走後還沒有一個完整重置週期的資料。
  - 圖片判斷實測（2026-12-02，Opus high subagent 對 Neon medium，同一份 brief 各跑一次）：9 張自製儀表板截圖埋 12 個缺陷（裁切、錯位、重疊、低對比、破圖、亂碼、簡體用詞、重複項目、表格對齊、合計錯誤、長條與數值不符、橫向溢出），另有 3 張沒有缺陷；5 張影片關鍵影格配 20 題是非題。Opus：12/12、沒有誤報、20/20，37 秒。Neon：12/12、沒有誤報、19/20（把灰色金屬水桶判為否），2 分 13 秒。兩者都到頂，分不出高下，沒有證據顯示交給 Neon 比主代理或 Opus 自己看更好 → 圖片判斷不加回 Neon。限制：缺陷是人工埋的、偏明顯；沒有測 AI 生成圖的瑕疵（手指、形變）這類沒有標準答案的判斷。
- **Neon 拿掉獨立核對，加入效能與體積優化**（2026-12-14，使用者決定；沒有問 advisor）：
  - 拿掉「依來源獨立核對非程式產出」：核對事實、翻譯、資料不是只有 Gemini 做得到，Gemini 的優勢是多模態（使用者提供）。12/02 加入時的理由是 `agy` 額度有餘裕，以及核對者和主代理不同家族（codex 額度不足時改派的 Opus 和主代理同屬 Claude）；拿掉後名冊沒有一列專門做非程式產出的獨立核對（Sol 的列只寫程式審查）。
  - 加入效能與體積優化，依據是兩個實例（使用者提供，不在委派紀錄裡）：一次達成二進位與 WASM 體積減半、效能超越對手的目標；一次優化手機 app 從背景重開的速度，Neon 跑 12 小時，做出提升 86% 但新增約 3.6 萬行的探索性 PR，再由 Fable 提煉成約 300 行、保留大部分熱喚醒收益的 PR 並 merge。列中只寫任務類型，不寫產出是否探索性、能否 merge：那由主代理或使用者判斷（使用者決定）。
  - Run 加一句：這類工作可能跑好幾小時，原本的 `--print-timeout 20m` 會截斷，改成 `0`（不限時，`agy --help` 確認是預設值）；Claude Code 的背景指令有時間上限（預設 30 分鐘、最多 2 小時），所以要脫離主代理的背景工作啟動，並給它自己的 git worktree。

## Codex 審查的重播實驗（2026-12-14）
使用者評估是否續訂 Codex，Sol、Astra 暫時無法使用。主代理是 Opus 5.5。
- **紀錄**：10/25 到 12/14 的完整委派紀錄原本只在 msi 的 `~/.local/state/delegation-log/`，12/14 已併入 aruru-x3d 的同一路徑（18,649 個檔案，5.3 GB）。兩台都有 `outcomes.md` 的專案，合併後保留兩邊所有行。
- **Sol、Astra 的用量**：共 277 份輸出，含審查 146、advisor 72、依來源查核 35、gpt-image 17、其他 7。124 份有內容的審查只有 4 份說沒有發現。11/30 到 12/02 有 12 次審查記了數字：約 134 個發現中採納約 114 個（85%），平均每次約 9 到 10 個，耗時中位數約 3 分鐘。12/05 起 codex 每次都失敗（token 被撤銷或額度用盡），改由 Opus 審查，這段時間 Opus 審查也找出被採納的 bug。
- **重播**：用 `git archive` 匯出 gflowmusic-cli `81a6be2`（不含 `.git`），把 Sol 12/01 的 brief 原文交給 Opus high 和 Fable medium 各盲審一次。標準答案在讀審查結果前就定好：Sol 被採納的 9 項（含 1 項只補文件），加上 Sol 也漏掉、之後才修的 2 個 bug（`2ed2974`、`0f72b1d`）。
  - Fable medium 找到 9 項中的 7 項，Opus high 找到 5 項。兩者都漏了 Sol 3（resume 時串流 404，已付費的 take B 遺失且 exit 0，high）和 Sol 7（餘額為 NaN 仍送出）。
  - 之後才修的 2 個 bug，三位審查者都沒抓到。Opus 還把 `0f72b1d` 的情境（刷新 token 時按 Ctrl-C）判為無害。
  - Claude 兩位另外找到幾個 Sol 沒提、到 HEAD 仍未修的問題：最後查餘額遇到 403 時，已付費的 take 不會出現在輸出裡（Opus）；`status --wait` 在操作失敗時回傳 ok（Fable）；`count(...endswith)` 的斷言恆真（Fable）。
  - 解讀：這個 diff 上，Fable 能找回 Sol 約八成的發現，Sol 多出的是 1 個 high、1 個 medium；兩家都有對方漏掉的問題，一起用的發現最多。限制：只有 1 個 diff、每位各跑 1 次；標準答案主要取自 Sol 的發現，對 Claude 不利；採納與否是作者自己的判斷。

## 待觀察
- 角色解耦與離席模式（12/14）：使用者沒說離開時主代理是否仍照常問使用者；離席模式中，主代理做到一半遇到問題時是否真的改問 advisor、不停下來；代替使用者做的決定，使用者事後推翻的比例；「留給使用者」的範圍是否仍太寬（主代理停太多）或太窄（做了不該做的事）；Opus advisor 對 Fable 主代理的意見是否有用（同屬 Claude，多數分數較低）；Opus session 沒有載入 `advisor-claude` 時，搭建前少了 Fable 的意見是否影響設計品質。
- 解耦後（12/08）：使用者是否每個 session 都載入附加 skill；載入後主代理是否仍主動送 Sol 審查、問齊 advisor；長 session 自動壓縮後附加 skill 的名冊與指令是否還在。只實測過 `claude -p` 的單回合，沒有實測互動模式與壓縮。
- Opus 主代理是否會加問 Fable：Fable advisor 的輸出只有 5 份，樣本不足。Sol 審查是否仍找得到 Fable 漏掉的問題：近期有 P1 產出，但舊紀錄沒有主代理是哪個模型，要等 `outcomes.md` 累積。
- Fable 與 Opus 的相對額度消耗未知；Opus 由 medium 升 high 後的額度消耗也未知。
- Neon 換回 advisor 後（2026-12-20）的意見品質：Carbon 12 次都正常（見 11/29 回顧），Neon 的 advisor 輸出只有 11/17 那一次樣本。
- Helium（2026-12-20 加入，ID 已跑通）：影音判斷的品質與額度消耗都未實測，12/23 快照也沒有衡量影音判斷的項目。便宜的試法是用委派紀錄裡的一個媒體判斷任務讓 Helium 重跑，和 Neon 或 Argon 當時的結果比對。
- Neon advisor 的優化建議（2026-12-23 加入）：主代理是否會在優化工作時主動問，建議採納後的實際收益。
- Sol medium 審查大型或高風險 diff 的品質未實測；GPT-6.2 Sol high 沒有分數。
- GPT-6.3 Astra（2026-12-14 開放實作，12/15 ID 跑通）：建置與遷移的產出能 merge 的比例、Sol 審查的發現數、額度消耗。消耗過高時退回只當 advisor。
- Sonnet 5.6 high（2026-12-22 取代 Haiku xHigh）：是否真的接到機械性、大量處理與不 merge 的程式碼、驗收的通過率、主代理接手重做的比例、額度消耗。品質不足時退回 Opus high。
- Opus 5.6（2026-12-22）：是否仍容易擴大範圍（Opus 列的 brief 提醒來自對 5.5 的回饋）；`high` 是否仍是合適的 effort。
- 機械性任務改派 Opus high 後（2026-12-10 已改派 Haiku）：主代理確實有委派（11/23 那週 Opus 26 份輸出），但內容多是依來源寫作，不是機械性編輯。Claude 額度是否因此吃緊未知；codex 空輸出在 11/24 之後只再出現 2 份，觀察期只有 5 天。Claude 額度吃緊時，重新比較成本較低的 Sonnet high。
- 11/29 加入的規則尚未實測：批次是否先試跑並在額度錯誤時停送、`outcomes.md` 是否有寫、Agent tool worker 是否自己存報告、Sol 審查開頭的工具失敗聲明是否減少。

## 分數快照（2026-12-23，10 個 benchmark，Gemini 與 GPT）
來源同下一節，資料版本 `sha256:1f2957cc…`。benchmark 的版本與下一節相同，可以直接比較；ARC-AGI 2 沒有 Helium，不列。「—」是來源沒有公布。Frontier Code 2.0 取官方分數。

| Benchmark | Helium · medium | Helium · high | Helium · xHigh | Neon · medium | Neon · high | Carbon · medium | GPT-6.2 Sol · medium | GPT-6.3 Astra · medium |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AA-Briefcase | 47.7 | 54.1 | 60.1 | 53.2 | 58.2 | 62.3 | 48.2 | 51.4 |
| AA-Omniscience | 52.9 | 53.8 | 55.9 | 57.9 | 59.4 | 48.9 | 59.2 | 60.4 |
| AutomationBench 1.5 | — | 48.0 | 52.0 | 45.0 | 55.0 | 37.0 | — | 31.0 |
| CritPt v2 | — | — | 78.9 | 78.0 | 76.6 | 82.3 | — | — |
| Frontier Code 2.0 | 22.3 | 32.9 | 37.0 | 38.2 | 46.2 | 40.9 | 38.3 | 35.3 |
| FrontierPhysics | 6.7 | 11.3 | 20.1 | 12.0 | 20.8 | 15.6 | 15.5 | 25.0 |
| GDP.pdf | 42.0 | 36.4 | 37.4 | 43.2 | 42.0 | 38.0 | 41.2 | 45.2 |
| HLE-Diamond | 45.0 | 57.1 | 64.7 | 63.6 | 68.4 | 67.4 | 50.7 | 56.2 |
| Terminal-Bench 4.1 | 39.4 | 58.1 | 61.6 | 55.1 | 63.6 | 61.6 | 53.5 | 60.6 |
| Terminal-Bench-Science 0.1 | 31.4 | 50.0 | 59.0 | 54.8 | 65.7 | 62.4 | 60.5 | 73.3 |

### 每題成本（美元，2026-12-23）
API 價格，只能粗略推估訂閱額度。

| 來源 | Helium · medium | Helium · high | Helium · xHigh | Neon · medium | Neon · high | Carbon · medium | GPT-6.2 Sol · medium | GPT-6.3 Astra · medium |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index | 0.91 | 2.28 | 3.80 | 2.18 | 4.39 | 7.53 | 0.47 | 1.21 |
| Frontier Code 2.0 | 0.63 | 1.11 | 1.24 | 2.17 | 4.38 | 4.49 | 0.69 | 1.34 |
| AutomationBench 1.5 | — | 0.52 | 0.83 | 0.75 | 1.25 | 2.90 | — | 0.56 |

## 分數快照（2026-12-22，10 個 benchmark，7 個 Claude 組合）
來源：[Frontier-Model-Doh-Choo-choo](https://yuanaruru.com/Frontier-Model-Doh-Choo-choo/) 的 `data/` JSON，資料版本 `sha256:eb3279d3…`。GDP.pdf 是 v1.1，與下方舊快照的分數不能直接比較。

| Benchmark | Haiku 5.5 · xHigh | Sonnet 5.6 · medium | Sonnet 5.6 · high | Opus 5.6 · medium | Opus 5.6 · high | Opus 5.5 · high | Fable 5.2 · medium |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AA-Briefcase | 51.4 | 49.4 | 53.2 | 55.8 | 57.4 | 58.9 | 61.0 |
| AA-Omniscience | 33.8 | 69.7 | 70.6 | 74.2 | 74.9 | 64.8 | 77.0 |
| ARC-AGI 2 | 61.3 | 84.6 | 92.1 | 92.5 | 93.3 | 93.3 | 89.6 |
| AutomationBench 1.5 | 6.0 | 42.0 | 46.0 | 55.0 | 59.0 | 14.0 | 28.0 |
| Frontier Code 2.0 | 22.9 | 46.6 | 49.5 | 56.0 | 55.7 | 36.3 | 38.8 |
| GDP.pdf | 33.6 | 40.2 | 38.8 | 41.0 | 42.2 | 38.0 | 40.4 |
| GDPval-AA | 51.2 | 55.5 | 60.4 | 57.8 | 59.1 | 60.5 | 54.8 |
| HLE-Diamond | 28.8 | 53.8 | 60.5 | 70.9 | 73.4 | 55.6 | 66.3 |
| Terminal-Bench 4.1 | 28.8 | 52.0 | 57.1 | 66.2 | 67.7 | 56.1 | 54.5 |
| Terminal-Bench-Science 0.1 | 18.1 | 43.3 | 55.2 | 62.4 | 71.9 | 49.0 | 60.5 |

### 每題成本（美元，2026-12-22）
API 價格，只能粗略推估訂閱額度。Vals Index 沒有 medium 的成本：Sonnet 5.6 high 6.10、Opus 5.6 high 10.98。

| 來源 | Haiku 5.5 · xHigh | Sonnet 5.6 · medium | Sonnet 5.6 · high | Opus 5.6 · medium | Opus 5.6 · high | Opus 5.5 · high | Fable 5.2 · medium |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index | 1.33 | 0.74 | 1.42 | 1.62 | 2.20 | 4.17 | 4.61 |
| ARC-AGI 2 | 0.08 | 0.15 | 0.20 | 0.22 | 0.23 | 0.41 | 0.63 |
| Frontier Code 2.0 | 0.23 | 0.59 | 0.96 | 1.35 | 1.82 | 2.42 | 3.10 |
| AutomationBench 1.5 | 0.04 | 0.37 | 0.45 | 0.91 | 0.97 | 0.91 | 1.83 |

## 分數快照（2026-12-10，使用者提供，12 個 benchmark，4 個 Claude 組合）

| Benchmark | Claude Fable 5.2 · medium | Claude Haiku 5.5 · xHigh | Claude Opus 5.5 · high | Claude Opus 5.5 · medium |
| --- | --- | --- | --- | --- |
| AA-Briefcase | 61.0 | 51.4 | 58.9 | 57.0 |
| AA-Omniscience | 77.0 | 33.8 | 64.8 | 63.9 |
| ARC-AGI 2 | 89.6 | 61.3 | 93.3 | 87.5 |
| AutomationBench 1.0 | 40.2 | 9.9 | 33.0 | 29.5 |
| AutomationBench 1.5 | 28.0 | 6.0 | 14.0 | 15.0 |
| Frontier Code 2.0 | 38.8 | 22.9 | 36.3 | 31.4 |
| GDP.pdf | 23.8 | 18.2 | 28.8 | 25.6 |
| GDPval-AA | 54.8 | 51.2 | 60.5 | 54.6 |
| HLE-Diamond | 66.3 | 28.8 | 55.6 | 51.4 |
| SciCode | 59.7 | 51.7 | 60.4 | 59.3 |
| Terminal-Bench 4.1 | 54.5 | 28.8 | 56.1 | 53.0 |
| Terminal-Bench-Science 0.1 | 60.5 | 18.1 | 49.0 | 43.3 |

### Quality vs. Cost（2026-12-10）

| Model | Effort | Score (mean of Artificial Analysis, Frontier Code, ARC Prize, Zapier) | Cost index |
| --- | --- | --- | --- |
| Claude Fable 5.2 | medium | 53.2 | 71.1 |
| Claude Fable 5.2 | high | 57.6 | 78.8 |
| Claude Haiku 5.5 | high | 20.7 | 27.7 |
| Claude Haiku 5.5 | xHigh | 31.2 | 33.5 |
| Claude Opus 5.5 | medium | 45.5 | 62.9 |
| Claude Opus 5.5 | high | 48.8 | 66.0 |
| Claude Opus 5.5 | xHigh | 54.4 | 72.2 |

## 分數快照（2026-11-24，7 個 benchmark，6 個組合）

| Model | Reasoning Effort | Overall | Agentic | Coding | Knowledge | Comprehension | Economy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | medium | 52.3 | 53.9 | 38.8 | 71.6 | 23.8 | 12.1 |
| Gemini 4 Carbon | medium | 50.9 | 59.2 | 40.9 | 58.2 | 29.6 | 7.1 |
| GPT-6.2 Astra | medium | 50.3 | 55.4 | 42.2 | 60.1 | 28.4 | 34.2 |
| Gemini 4 Neon | medium | 50.0 | 53.8 | 38.2 | 60.8 | 32.8 | 43.4 |
| Claude Opus 5.5 | high | 46.6 | 47.0 | 36.3 | 60.2 | 28.8 | 33.5 |
| GPT-6.2 Sol | medium | 46.1 | 49.6 | 38.3 | 54.9 | 29.2 | 100.0 |

欄位是 7 個 benchmark 依類別彙整的分數。Economy 越高越省（使用者確認）。

## 補充快照（2026-11-24，使用者提供，含 Sonnet）
只用來決定機械性任務的歸屬。Sol 是 xHigh；分類分數表多了 Sol xHigh、Opus medium、Sonnet 三個組合，Economy 的數值因此與上表不同。

### 7 個 benchmark，7 個組合

| Benchmark | GPT-6.2 Sol · xHigh | GPT-6.2 Astra · medium | Gemini 4 Carbon · medium | Gemini 4 Neon · medium | Claude Opus 5.5 · high | Claude Sonnet 5.5 · high | Claude Fable 5.2 · medium |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AA-Briefcase | 51.8 | 47.7 | 62.3 | 53.2 | 58.9 | 60.2 | 61.0 |
| AA-Omniscience | 60.7 | 64.2 | 48.9 | 57.9 | 64.8 | 50.3 | 77.0 |
| AutomationBench | 40.6 | 43.8 | 53.0 | 53.3 | 33.0 | 29.4 | 40.2 |
| Frontier Code 2.0 | 39.8 | 42.2 | 40.9 | 38.2 | 36.3 | 22.9 | 38.8 |
| GDP.pdf | 28.4 | 28.4 | 29.6 | 32.8 | 28.8 | 25.2 | 23.8 |
| HLE-Diamond | 61.8 | 56.0 | 67.4 | 63.6 | 55.6 | 33.8 | 66.3 |
| Terminal-Bench-Science 0.1 | 66.7 | 74.8 | 62.4 | 54.8 | 49.0 | 34.3 | 60.5 |

### 分類分數，9 個組合
Economy 欄依使用者指示不採用。

| Model | Reasoning Effort | Overall | Agentic | Coding | Knowledge | Comprehension | Economy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | medium | 52.3 | 53.9 | 38.8 | 71.6 | 23.8 | 14.5 |
| Gemini 4 Carbon | medium | 50.9 | 59.2 | 40.9 | 58.2 | 29.6 | 10.0 |
| GPT-6.2 Astra | medium | 50.3 | 55.4 | 42.2 | 60.1 | 28.4 | 42.2 |
| Gemini 4 Neon | medium | 50.0 | 53.8 | 38.2 | 60.8 | 32.8 | 51.4 |
| GPT-6.2 Sol | xHigh | 49.5 | 53.0 | 39.8 | 61.3 | 28.4 | 100.0 |
| Claude Opus 5.5 | high | 46.6 | 47.0 | 36.3 | 60.2 | 28.8 | 28.9 |
| Claude Opus 5.5 | medium | 43.1 | 43.3 | 31.4 | 57.6 | 25.6 | 47.7 |
| Claude Sonnet 5.5 | xHigh | 42.8 | 50.5 | 36.5 | 47.5 | 24.6 | 23.3 |
| Claude Sonnet 5.5 | high | 35.8 | 41.3 | 22.9 | 42.1 | 25.2 | 79.1 |

### Quality vs. Cost
Score 是 Artificial Analysis、Frontier Code、ARC Prize、Zapier、CursorBench 的平均。

| Model | Effort | Score | Cost index |
| --- | --- | --- | --- |
| Claude Opus 5.5 | low | 37.5 | 55.5 |
| Claude Opus 5.5 | medium | 49.8 | 64.2 |
| Claude Opus 5.5 | high | 54.1 | 67.6 |
| Claude Sonnet 5.5 | high | 41.8 | 57.9 |
| Claude Sonnet 5.5 | xHigh | 52.0 | 68.2 |

來源：Frontier-Model-Doh-Choo-choo 專案的網頁；補充快照由使用者貼上。skill 本身不依賴這個專案。
