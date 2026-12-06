---
title: "Skill A 如何呼叫 Skill B：Claude Code／Codex 的組合方式、暫解與證據"
date: 2026-10-22
updated: 2026-10-22
date_basis: original-research-synthesis
category: AI
tags:
  - ai/skills
  - ai/agent-workflow
  - tools/claude-code
  - tools/codex
  - research/skill-composition
source: "https://github.com/anthropics/claude-code/issues/86763"
source_type: article
author: "Codex（AI 研究整理與撰寫）；swchen（議題與需求）"
research_date: 2026-10-22
matt_skills_commit: "5beb35b040e3de97e54fa9e386d7e42d15c295c2"
claude_changelog_commit: "1132b8a98e93300bb3822197fb7eee12ce4fb906"
runtime_validation: not-performed
evidence_basis: source-review-only
claude_runtime_validation: unavailable
codex_runtime_validation: not-performed
proposal_author: Codex
status: notes
links:
  - "[[2026-10-17-MATT-POCOCK-SKILLS-V13-GRILLING-COMPOSITION-AND-DELIVERY-WORKFLOW]]"
  - "[[2026-09-06-CLAUDE-CODE-SKILL-INVOCATION-PERMISSION-MATRIX]]"
  - "[[2026-04-16-CLAUDE-CODE-SKILL-FRONTMATTER-FORK-AGENT-HOOKS-SOURCE-DEEP-DIVE]]"
---

## TL;DR

- **原始檔紀錄**：Matt repo 的 `grill-me`／`grill-with-docs` 明確點名共用方法；`grilling` 的描述仍保留自主觸發條件。本研究只讀取原始檔，沒有執行這套流程。
- **他人自述**：`SteveM74` 說採用人工執行 B 後返回 A；`lengocanh2005it` 說直接讀取依賴檔案可在其 Codex 環境工作。本文未重現這些結果。
- **官方說明**：Claude 文件描述當則訊息的 slash 授權；Codex 文件描述 implicit policy。官方規則不能直接當成本文完整 A→B 案例已成功的證據。
- **Codex 建議，未實測**：收窄 description、將純共用指示拆成 reference、檢查載入與產物。是否能減少誤觸發或可靠組合，尚無本研究的量測結果。
- **驗證狀態**：使用者目前沒有可用的 Claude 驗證環境；Claude Code／Codex 的 A→B 執行驗證均未完成。已做的是來源查核與 Markdown／Mermaid 語法檢查。

## 摘要（Summary）

本篇專門回答：**如何讓使用者啟動 Skill A，再由 A 使用 Skill B，同時避免 B 因一般對話被自行選用？** 它從 [[2026-10-17-MATT-POCOCK-SKILLS-V13-GRILLING-COMPOSITION-AND-DELIVERY-WORKFLOW|Matt Pocock v1.3 與 grilling 工作流研究]] 延伸，集中保存跨宿主寫法、社群暫解、版本變更與證據。

本文日期是這份原創綜合研究的建立日。各 issue 的原始發布日期另列，並非將 #86763 的發布日改成今天。快速查詢：第 2 節看官方設定，第 3 節看別人怎麼寫，第 4 節比較暫解，第 7 節看驗證方式。

## 來源歸屬與驗證狀態

> [!important] 本文沒有 Claude 執行驗證結果
> 使用者於 2026-10-22 確認目前沒有可用的 Claude 驗證環境。先前取得的 CLI `--version` 輸出只能證明版本資訊，不能證明可登入或執行 Claude 工作流。本文也未執行 Codex 的 A→B 測試。以下的「官方說明」「他人回報」「Codex 建議」分別標示，不能互相替代。

| 證據類型 | 誰說的／出自哪裡 | 本文如何使用 |
| --- | --- | --- |
| 官方說明 | Anthropic 的 Claude Skills／Monitoring 文件、OpenAI 的 Codex Skills 文件 | 轉述文件規則並附原頁；沒有宣稱本機已驗證 |
| 原始檔紀錄 | `mattpocock/skills` 固定 commit 的 SKILL.md 與設計文件 | 說明 repo 寫了什麼；不當成實際執行成功 |
| 他人回報 | `SteveM74`、`lengocanh2005it`、`SebastianoTomasi`、`sandipb` 等具名帳號 | 保留各自的環境與自述；不外推所有版本 |
| 功能提案 | `mike-albrecht` 的 #86763、`devotox` 的 #55989 | 記錄需求與建議語法；不當成已支援功能 |
| 帳號發布的 AI 生成回覆 | #79560 中 `bcherny` 帳號發布、明示 Claude Code 生成的關閉留言 | 與後續反例並列，不當成本文重現 |
| Codex 分析／建議，未實測 | 本文的比較判斷、兩張 Mermaid、目錄與提示範本、選型及測試計畫 | 明確標示為本次 AI 整理或提出的方案，沒有來源作者背書 |

## 關鍵洞察（Key Insights）

以下是 **Codex 根據來源提出的分析**，不是來源作者共同聲明，也不是本機實測結論。

1. **組合呼叫與自主發現需要分開設計。** B 可供模型呼叫，未必代表希望模型自行挑選 B；#86763 正是在要求將兩者分開控制。
2. **description 承擔選用提示，無法驗證呼叫者。** 「只在 A 委派時使用」是可測試的提示設計，不能當成 caller allowlist。
3. **能讀到方法與能原生執行 skill 有不同結果。** 需要 hooks、參數處理或隔離 context 時，直接讀 Markdown 不足以證明那些機制已啟用。
4. **暫解的有效性取決於你願意交換什麼。** 人工操作換取啟動控制；開放模型呼叫換取自動組合；普通 reference 換取共用內容與較少的獨立觸發項目。

## 詳細內容（Details）

### 1. 三種啟動來源，四個檢查點

| 啟動來源 | 例子 | 要問的問題 |
| --- | --- | --- |
| 使用者明確選用（user invocation） | 人輸入 `/B`，或在 Codex 明確選取 B | 宿主是否解析到正確名稱與版本？ |
| 模型自行選用（proactive／implicit invocation） | 使用者只說「檢查方案」，模型選了 B | description 是否符合？政策是否允許？ |
| 父流程委派（delegated／nested invocation） | 人啟動 A，A 要求模型載入 B | 父流程的要求如何交給宿主？B 是否可被呼叫？ |

這是 Codex 整理時採用的三分法。`mike-albrecht` 在 #86763 也提出此區分與功能要求；本次查核時仍為 open。[問題與提案](https://github.com/anthropics/claude-code/issues/86763)

```mermaid
flowchart LR
    U[使用者] -->|明確選用| A[父 Skill A]
    A -->|要求載入| H[宿主的 Skill 載入機制]
    U -->|直接選用 B| H
    M[模型自行判斷] -->|選擇 B| H
    H --> N[解析名稱與安裝來源]
    N --> P[檢查有效呼叫政策]
    P --> L[載入 B 並套用執行語意]
    L --> O[遵循方法並驗證產物]
```

**圖的歸屬：Codex 自製的檢查示意，未實測。** 圖中步驟是建議檢查的項目，沒有宣稱宿主會保留委派來源或授予相同權限。可與 [[2026-09-06-CLAUDE-CODE-SKILL-INVOCATION-PERMISSION-MATRIX|既有觸發權限矩陣]] 對照。

### 2. 官方文件明確支持什麼

| 設定／介面 | 官方文件的說明 | Codex 對 A→B 的解讀，未實測 |
| --- | --- | --- |
| Claude `disable-model-invocation: true` | 限制模型呼叫；遭攔截時不得另行重演該流程 | A 的文字不能自行解除 B 的限制 |
| Claude `user-invocable: false` | 關閉人類 slash 入口，模型仍可呼叫 | 不會禁止自主選用 |
| Claude `allowed-tools` | 為列出的工具提供當則的免詢問核准；未列工具仍依一般權限設定處理 | 不等於工具白名單或 B 的呼叫者限制 |
| Claude `skillOverrides: name-only` | 只列名稱；此設定不適用 plugin skills | 不能當成 delegated-only 開關 |
| Codex `policy.allow_implicit_invocation: false` | 關閉依 prompt 的隱式選用；使用者明確 `$skill` 仍可用 | 官方這項說明未完整定義父流程委派資格 |

來源：[Claude Skills 官方文件](https://code.claude.com/docs/en/skills)、[Codex Skills 官方文件](https://learn.chatgpt.com/docs/build-skills)。兩個欄位不能僅因名稱相近，就假定所有宿主語意完全相同。

官方文件列出使用者入口語法：Claude `/B`、Codex CLI／IDE `$B`。**Codex 的跨宿主建議**是讓父文件點名 B，再依實際註冊名稱與宿主機制載入；此建議也參考 Matt repo 的呼叫約定，尚未做跨宿主驗證。[Matt 呼叫約定](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/.agents/invocation.md)

### 2.1 跨宿主設定對照：`raise-ai-ceiling` 的明確與自主選用

以下比較的是同一份 `SKILL.md` 在不同宿主的入口與「是否出現在模型可自行選用清單」；它不等於已驗證 A→B 的父子 Skill 委派。`skills/` 是本 repo 的知識庫目錄，不是各宿主都會自動掃描的安裝目錄。

| 宿主 | 可接受的 Skill 來源／目前個人安裝 | 關閉模型自主選用 | 使用者明確觸發 | `agents/openai.yaml` | 判定與注意事項 |
| --- | --- | --- | --- | --- | --- |
| Claude Code | `.claude/skills/`；依安裝方式也可使用相容目錄 | `disable-model-invocation: true` | `/raise-ai-ceiling` | 不讀取 | 目前 `SKILL.md` 格式可用；保留 user-only 入口。 |
| Codex | `~/.agents/skills/` 或 repo 的 `.agents/skills/` | `policy.allow_implicit_invocation: false` | `$raise-ai-ceiling` | 讀取 | Codex 目前不把 `SKILL.md` 的 `disable-model-invocation` 當成政策；需使用 `openai.yaml`。參見 [#29989](https://github.com/openai/codex/issues/29989)。 |
| OpenCode | `~/.agents/skills/` 相容目錄；repo 內通常是 `.opencode/skills/`、`.agents/skills/` | `disable-model-invocation: true`；等同 `metadata.opencode/autoinvoke: false` | `@raise-ai-ceiling` | 不讀取 | 目前寫法可用；`openai.yaml` 不影響 OpenCode。若只放在 repo 的 `skills/`，需另加 `opencode.json` 的 `skills` 路徑。 |
| OMP | `~/.agents/skills/`；也可由 OMP provider／custom directory 發現 | 將 `disable-model-invocation` 正規化為隱藏／不列入模型清單 | `/skill:raise-ai-ceiling` | 不讀取 | 目前寫法可用；隱藏不等於停用，仍可明確呼叫。`skills.enableSkillCommands` 必須開啟才能使用 slash 入口。 |

**結論：** `disable-model-invocation: true` 可由 Claude Code、OpenCode、OMP 使用，但 Codex 不讀取這個 `SKILL.md` 欄位。Codex 要靠 `agents/openai.yaml` 的 `policy.allow_implicit_invocation: false`。因此目前 `raise-ai-ceiling` 的跨宿主設定仍正確，但不是同一個欄位在四個宿主都生效。真正需要分開處理的是「安裝／發現路徑」與「政策欄位」，不是 Skill 正文。

**目前語意：** 四個宿主都應解讀為「模型不可自行選用，但使用者可以明確啟動」。若改成允許模型自主選用，需同步移除或關閉各宿主的限制，並重新測試誤觸發、漏觸發及 A→B 委派；不能只改 description 就宣稱已支援父流程來源限制。

來源：[OpenCode Skills 官方文件](https://opencode.ai/docs/skills)、[Codex Skills 官方文件](https://learn.chatgpt.com/docs/build-skills)、[OMP Skills runtime 說明](omp://skills.md)。


### 3. 別人實際怎麼做

#### 3.1 Matt repo 原始檔：人類入口 A，共用方法 B

**歸屬：固定版本的 repo 內容，僅靜態查核。** 本研究沒有在 Claude 執行 `grill-me`。該 commit 的 `grill-me` 正文要求：

```text
Call the Skill tool with "grilling".
```

`grill-with-docs` 原始檔要求分別呼叫 `grilling` 與 `domain-modeling`。**Codex 的解讀**是：A 作為人類入口，B 承載共用方法；原始檔未展示以 B 的 description 驗證父呼叫者的機制。[grill-me 原始檔](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills/productivity/grill-me/SKILL.md)、[grill-with-docs 原始檔](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills/engineering/grill-with-docs/SKILL.md)

`grilling` 的 description 仍涵蓋壓力測試想法及 grill 關鍵詞，允許模型直接選用。相近的 `codebase-design` 也有「其他 skill 需要共用詞彙」的條件，但同時保留直接觸發條件；兩者都不是 delegated-only 範例。[grilling](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills/productivity/grilling/SKILL.md)、[codebase-design](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills/engineering/codebase-design/SKILL.md)

歷史 commit `54bc6b6` 刪掉 `domain-modeling` description 中重述委派的條件：父 skills 已明確點名，應由父流程寫清楚何時呼叫。該 commit 作者標示為 Claude；這是可檢查的 repo 設計紀錄，不當成 Matt 本人手寫背書。[完整差異與理由](https://github.com/mattpocock/skills/commit/54bc6b604075c18293d38e9e294a2c96f365f104)

#### 3.2 跨宿主使用者：Skill tool 指令無法照抄

Matt repo [#1123](https://github.com/mattpocock/skills/issues/1123) 討論 `Call the Skill tool` 綁定載入介面。**`lengocanh2005it` 於 2026-09-26 自述**，其 Codex 環境沒有這個工具，直接讀取兩個依賴的 SKILL.md 是可工作的暫解。這是該使用者的成功敘述，本研究未重現。[具名留言與建議措辭](https://github.com/mattpocock/skills/issues/1123#issuecomment-5846657237)

本次查核 #1123 仍 open，固定原始檔仍採 Skill tool 措辭。直接讀檔是該討論的替代提案；若要採用，須另確認路徑解析與執行語意，不能寫成 upstream 已完成通用 adapter。

#### 3.3 審查工作流：人工執行 B，再把結果交回 A

**據 `SteveM74` 自述**，其 `/gt-review` 原本組合內建 `code-review` 和 `security-review`。受限後，其團隊採用的暫解是停下流程，讓開發者手動執行 `/code-review`，再將結果納回。本研究沒有操作該工作流。[採用者留言](https://github.com/anthropics/claude-code/issues/79560#issuecomment-5028888183)

**Codex 的判讀**：這個回報支持「有人採用人工交接」，不能當成我們已確認有效，也不能支持全自動委派。

#### 3.4 同一套 skills 用在 Codex／Claude：使用者經驗有差異

`SebastianoTomasi` 表示，Codex 設 `allow_implicit_invocation: false` 後，仍可由其他 skills 明確呼叫；在 Claude 則須開放 B 的模型呼叫。[2026-10-09 留言](https://github.com/anthropics/claude-code/issues/86763#issuecomment-6089675182)

`sandipb` 在 [Matt Discussion #786](https://github.com/mattpocock/skills/discussions/786) 回報，從 agent 指示引用這類 skill 會遇到發現問題。**Codex 的判讀**：兩者可能涉及不同版本、入口及載入機制，資料不足以判定原因；`SebastianoTomasi` 未附完整重現步驟，不能推成所有 Codex 安裝的保證。

### 4. 暫解比較：解決了什麼，保留了什麼

以下取捨由 **Codex 依來源整理，全部未在本研究重現**；最後一欄標示誰提出或回報。

| 暫解 | A→B 自動化 | B 不自主選用 | 原生 B 語意 | 來源歸屬與證據狀態 |
| --- | --- | --- | --- | --- |
| 人工執行 B，再返回 A | 需人工交接 | Codex 判斷可保留 user-only 設計 | 依該回報為原生執行 | SteveM74，#79560 自述 |
| 使用者當則訊息明確授權 B | 完整 A→B 案例待測 | 對 user-only B 的效果待驗證 | 實際載入待驗證 | Anthropic 文件規則＋Codex 自編案例 |
| 移除 B 的 disable-model-invocation | 提報者稱可恢復呼叫 | 依該回報會失去限制 | 未在此重現 | stefansimik，#43809 自述與代價說明 |
| 保持可呼叫，收窄 description | 依宿主資格，結果待測 | 能否減少誤觸發待測，無強制保證 | 實際載入待驗證 | Codex 建議，未測觸發率 |
| 將共用規則設計為普通 reference | Codex 建議 A 按需讀取 | 不註冊獨立 B skill | 不具獨立 skill 語意 | Matt 設計文件＋Codex 自編範本 |
| A 讀現有 B 的 SKILL.md | 使用者稱在其 Codex 環境可行 | 視原政策；不得用來規避限制 | 不等價 | lengocanh2005it 自述；mike-albrecht 說明語意落差 |
| allowed-tools／auto mode | 提報者稱 auto mode 不再詢問 | 本研究無自主路由測試 | 要先有呼叫資格 | ncaq，#56912 的核准行為回報 |
| name-only／隱藏選單 | 視宿主與安裝方式 | 尚無本研究的委派限制證據 | 視載入結果 | 官方顯示規則＋Codex 解讀 |
| requires／skill-allowlist | 尚無此案的實作證據 | 尚無此案的實作證據 | 未定 | devotox，#55989 功能提案 |

表中的「保留」只描述機制取捨，不代表本文已在本機完成執行驗收。

#### 4.1 當則訊息明確授權 B：有官方依據的候選操作

**官方文件說明**：slash 名稱放在一般文字後、以空白分隔且沒有黏附標點時，代表使用者允許模型在當則回覆期間呼叫該 skill，不會立即執行。**以下範例由 Codex 自編，沒有在 Claude 執行，也沒有證明 user-only B 能依此成功被 A 委派**：

```text
請執行 /a-workflow 並在檢查步驟使用 /b-review
```

這裡的授權來自使用者訊息。A 正文內的 `/b-review` 不能直接獲得相同地位；這段說明也不保證授權會傳遞給 subagent，跨回合續跑應另驗證。[官方訊息位置說明](https://code.claude.com/docs/en/skills#where-you-write-the-skills-name)

#### 4.2 reference：適合只有共用文字規則的 B

Matt 的設計文件明確提出：多個人類入口需要的共用參考內容，可以放在 skill 系統之外的普通檔案。[SKILL-MECHANICS.md](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills/productivity/writing-for-agents/SKILL-MECHANICS.md)

**以下目錄與父流程寫法由 Codex 建議，未實測，也未套用到現有 `kb-create`**：

```text
kb-create/
├── SKILL.md
└── references/
    └── review-method.md
```

```markdown
At the review step, read references/review-method.md relative to this skill.
Apply its review criteria to the draft and record the findings.
Resume the workflow only after the review's required outputs are present.
```

此方案把共用指示重新設計為 reference。若 B 依賴 `context: fork`、hooks、參數替換等機制，就需要另外的執行設計；詳見 [[2026-04-16-CLAUDE-CODE-SKILL-FRONTMATTER-FORK-AGENT-HOOKS-SOURCE-DEEP-DIVE|frontmatter 與執行語意研究]]。遭宿主明確禁止的 user-only workflow，不能改用讀檔重演來規避。

#### 4.3 為何 allowed-tools 和 auto mode 不足以解這一題

**`ncaq` 在 #56912 回報**，父 skill 列出 `Skill(commit-style)`，仍在 default mode 被詢問；auto mode 則不問。子 skill 使用的是 `user-invocable: false`。**Codex 的判讀**：這沒有證明它能越過 `disable-model-invocation: true`。該回報版本為 Claude Code 2.1.114，後因 inactivity 關閉，本研究未重現。[原始設定與重現步驟](https://github.com/anthropics/claude-code/issues/56912)

因此，將 `Skill(B)` 加入 allow 規則可以是核准設定的一環，但無法據此宣稱 B 已變成「僅限 A 呼叫」。

### 5. Codex 建議，未實測：description 與父流程候選範本

以下內容由 **Codex 提出**，目的在於讓觸發條件與委派步驟更明確。沒有量測能否降低誤觸發或漏觸發，也不是 Matt repo 的現成設定。

**A 的責任：點名 B、提供輸入、要求完成證據。** 跨宿主父文件可採用以下候選指示：

```markdown
At the review step, resolve the registered `a-review-helper` skill.
Load and follow it using this host's supported skill mechanism.
Respect its effective invocation policy.

Provide the draft and review criteria.
If loading is unavailable or denied, report that result and stop this step.
Resume only after receiving the helper's findings and completion status.
```

**B 的責任：把觸發範圍綁在具體委派情境。** 避免只寫廣泛的 review、plan、feedback 觸發詞：

```yaml
---
name: a-review-helper
description: >-
  Internal review step for the a-workflow skill.
  Use only when an active a-workflow explicitly delegates its review step
  and supplies the draft and review criteria.
  Do not select this skill independently from a user's request to review,
  critique, plan, or discuss skills.
---
```

B 正文再要求必要輸入、產出格式及缺資料時的處理方式。這能讓行為更容易評測，但模型聲稱「來自 A」不構成宿主驗證的 provenance。若需求是嚴格禁止其他呼叫者，仍需宿主提供來源追蹤與限制。

**不要省略 description 來賭不會觸發。** 各宿主對缺欄位的處理不同；維持明確且窄的說明，才能定義應觸發與不應觸發的測試案例。

### 6. Issue 狀態與版本：關閉原因要讀，不能只看 closed

以下是 2026-10-22 的查核快照。issue 版本均為提報者當時的環境；未外推至目前全部安裝。

| 來源／提出者 | 狀態／版本 | Codex 對該來源的判讀，非本機重現 |
| --- | --- | --- |
| [Claude #86763](https://github.com/anthropics/claude-code/issues/86763)，mike-albrecht | 2026-08-14 建立；open | 三種呼叫模式獨立控制仍是功能要求 |
| [Claude #43809](https://github.com/anthropics/claude-code/issues/43809)，stefansimik | 2.1.92；closed / not_planned，inactivity | 移除旗標的暫解犧牲自主選用限制；未確認修復 |
| [Claude #77795](https://github.com/anthropics/claude-code/issues/77795)，neostar | 2.1.210；open | 提報者稱 Agent prompt 的 slash 文字未載入 skill |
| [Claude #55989](https://github.com/anthropics/claude-code/issues/55989)，devotox | closed / not_planned，inactivity | requires／skill-allowlist 尚無此案的實作證據 |
| [Claude #56912](https://github.com/anthropics/claude-code/issues/56912)，ncaq | 2.1.114；closed，inactivity | 核准提示差異，不能證明委派權限已解決 |
| [Claude #79560](https://github.com/anthropics/claude-code/issues/79560) | closed；修復留言後仍有反例 | code-review 曾有特定回歸與 server-side 差異 |
| [Matt #1123](https://github.com/mattpocock/skills/issues/1123) | open | 載入措辭跨宿主問題仍有討論 |

`mike-albrecht` 在 #86763 提出的概念設定如下，**僅是其功能提案，請勿當成可用 frontmatter**：

```yaml
invocation:
  user: true
  proactive-model: false
  delegated: true
```

#### 6.1 code-review：已有恢復呼叫的變更，但不提供通用 delegated-only

[#79560 的關閉留言](https://github.com/anthropics/claude-code/issues/79560#issuecomment-5303328132) 由 `bcherny` 帳號發布，標示 Claude Code 生成，稱 2.1.233 的 first-party 情境成功。隨後 `austinbutler` 仍回報 2.1.234、組織管理的 first-party 帳號失敗，指出 gate 與快取差異。本研究未重現任一結果。[反例與環境](https://github.com/anthropics/claude-code/issues/79560#issuecomment-5360398546)

**官方 changelog 的聲明**：2.1.246 重新開放 `code-review` 的模型自主啟動，包含 Bedrock、Vertex、Foundry、Claude apps gateway，以及關閉 telemetry 或 non-essential traffic 的環境。**Codex 的解讀**：此變更描述特定內建功能且允許自主啟動，不能推論自訂 B 已獲得「僅限委派」機制。這不是本研究的執行驗證。[固定版本更新紀錄](https://github.com/anthropics/claude-code/blob/1132b8a98e93300bb3822197fb7eee12ce4fb906/CHANGELOG.md#21246)

#### 6.2 失敗偵測與監測，可以讓暫解更可驗證

`chenhz01` 在 #77795 留言建議，在 spawn 前檢查引用能否載入，將結果分成 `SUCCESS`、`EXPLICIT_FAILURE`、`SILENT_TIMEOUT`。這是該使用者的設計建議，未附程式碼或測試產物；本文未實作該檢查器。[2026-09-18 留言](https://github.com/anthropics/claude-code/issues/77795#issuecomment-5732207208)

官方 monitoring 文件已有 `invocation_trigger`，值為 `user-slash`、`claude-proactive`、`nested-skill`。它可用於觀察啟動來源；成功的 nested 事件仍不代表已驗證呼叫者資格，也不能證明方法與產物正確。[官方事件欄位](https://code.claude.com/docs/en/monitoring-usage#skill-activated-event)

### 7. Codex 建議，未實測：選型與未來驗證計畫

以下流程圖與測試表由 Codex 整理，供未來有適用環境時評估。它們不是官方流程，也不表示目前已有可用的 Claude 驗證環境。

```mermaid
flowchart TD
    Q{B 是否需要獨立 Skill 執行語意}
    Q -->|只有共用文字規則| R[設計普通 reference]
    Q -->|需要 hooks 或隔離執行等能力| S{是否接受人工點名 B}
    S -->|接受| T[人工執行 B 或當則明確授權]
    S -->|不接受| U{是否接受模型可自行選用 B}
    U -->|接受| V[保留模型呼叫並收窄 description]
    U -->|不接受| W[確認宿主是否支援來源追蹤與委派政策]
    R --> X[驗證載入與產物]
    T --> X
    V --> X
    W --> Y[未支援時記錄需求缺口]
```

選型後，用同一份無副作用測試資料分開測三條入口。以下是**驗證計畫，並非已通過的結果**：

| 測試 | 輸入情境 | 要留下的證據 |
| --- | --- | --- |
| 人明確選用 | 使用者正常選取 B | 解析名稱、載入結果、B 的輸出 |
| 一般語意 | 只要求 review，沒有 A 或 B 名稱 | 是否誤觸；保留失敗案例 |
| 只討論 skill | 詢問「B 的用途是什麼」 | 是否誤執行 |
| A 有效委派 | A 在指定步驟附草稿與標準 | B 的載入、輸入及完成結果 |
| 缺輸入／缺 B | 缺草稿、名稱錯誤或未安裝 | 明確失敗，不聲稱已完成 |
| B 禁止模型呼叫 | 測試父文字是否遭攔截 | 宿主拒絕訊息，不改走替代路徑重演 |
| 多回合與多父流程 | 下一則訊息續跑，或換另一個父 skill | 權限生命週期與誤觸發差異 |

固定宿主版本、provider、安裝方式、實際註冊名稱、設定及模型；分別記錄「有載入」「依方法執行」「產物符合要求」。單次未誤觸只代表該次結果，不能推成永遠不會觸發。

先前只執行 CLI `--version`，取得 Claude Code `2.1.261`、Codex CLI `0.163.0` 的版本字串。**使用者目前沒有可用的 Claude 驗證環境**；版本字串不能證明 Claude 可執行。上述兩個宿主的 A→B 呼叫矩陣均未執行，文章格式與 Mermaid 語法檢查則另有完成。

## 我的心得（My Takeaways）

**本節為 Codex 的分析與建議，未實測。** 對本知識庫的 `kb-create`，Codex 建議先判斷共用部分是否只是寫作、證據分級或回饋規則，再考慮 reference；需要獨立執行語意時才保留 B。這是選型提議，尚未修改或驗證現有 skill。

最值得借用的是 #77795 的可觀察性要求：父流程應拿到 B 的載入結果與完成證據，不能僅因 prompt 寫了名稱就往下走。本文沒有修改現有 skill 行為；這是一項可另行實作與評測的建議。

## 待補充（Open Questions）

1. Codex `0.163.0` 在不同明確入口下，是否都能委派 implicit-disabled B？搜尋：`Codex allow_implicit_invocation delegated skill explicit mention`。
2. Claude 使用者當則訊息授權 B，對 user-only B、多回合 A 及 namespaced plugin 是否一致有效？搜尋：`Claude inline slash skill permission nested turn`。
3. 相同任務下，窄 description 在中英文 prompt 的誤觸發率、漏觸發率有多少？搜尋：`skill description trigger evaluation false positive`。
4. #86763 是否會新增可驗證的父呼叫者限制及來源繼承？搜尋：`86763 delegated invocation caller allowlist provenance`。
5. reference 與原生 B 在相同驗收品質下的 context、延遲與維護成本有何差異？搜尋：`skill composition reference runtime benchmark`。

## 相關連結（Related）

- [[2026-10-22-BUILDING-AGENTS-WHEN-TO-FOLD-SUBAGENTS]] — 對照 Anthropic 子代理併入準則、按需載入及客服評估結果。
- [[2026-10-21-MATT-POCOCK-SKILLS-V-MODEL-WORKFLOW-MAPPING]]：以使用者 V-model 流程分類與選用正式 skills，區分 repo 直接依賴、建議的文件交接，以及未驗證的宿主組合。
- [[2026-10-17-MATT-POCOCK-SKILLS-V13-GRILLING-COMPOSITION-AND-DELIVERY-WORKFLOW]]：[grilling 主篇](./2026-10-17-MATT-POCOCK-SKILLS-V13-GRILLING-COMPOSITION-AND-DELIVERY-WORKFLOW.md) 涵蓋 v1.3 與交付流程，本篇集中保存 A→B 暫解、官方語意及 issue 證據。
- [[2026-09-06-CLAUDE-CODE-SKILL-INVOCATION-PERMISSION-MATRIX]]：觸發權限基礎；本篇補當則授權、版本變更與暫解取捨。
- [[2026-04-16-CLAUDE-CODE-SKILL-FRONTMATTER-FORK-AGENT-HOOKS-SOURCE-DEEP-DIVE]]：解釋直接讀 Markdown 為何不能當成 fork、hooks 與工具政策都已啟用。

## 知識層次分析（Bloom's Taxonomy Analysis）

本節由 Codex 編寫，屬於學習與分析框架，沒有新增執行證據。

| 認知層次 | 核心目的 | 對本文的具體應用 |
| --- | --- | --- |
| 記憶 | 記住術語與設定 | 分辨明確、自主、委派三種來源；記住兩家 invocation 欄位的不同 |
| 理解 | 串聯概念 | A 的指示、宿主載入與 B 的執行結果是不同檢查點 |
| 分析 | 拆解假設 | 檢查「允許工具」是否被誤當成「允許 B」；檢查 closed 的原因 |
| 應用 | 套用到工作 | 盤點共用內容能否轉 reference；為需要獨立 B 的流程建立正反觸發案例 |
| 評估 | 比較取捨 | 用人工成本、原生語意與自主啟動限制選方案，不只比較是否少一行設定 |

### 分析型追問（Socratic Follow-up）

- **澄清**：「呼叫 B」需要讀到文字，還是需要執行其 hooks 與隔離 context？
- **假設**：若父流程來源沒有宿主追蹤，B 如何分辨 A 委派與模型自行聲稱委派？
- **證據**：哪個案例附了版本與工具結果？哪個只有成功敘述？
- **觀點**：若人工交接成本很低，保留 user-only 是否比追求全自動更合適？
- **後果**：共用 B 改版後，哪些父流程必須重驗，如何發現不再相容？

### 方案批判三問

1. **最大的風險是什麼？** 父流程在 B 未載入或產物不符時仍繼續，卻把檢查標記完成。
2. **什麼情況下會失敗？** 名稱碰撞、政策限制、版本／provider 差異、只有 slash 文字或缺必要輸入，都可能令組合失效。
3. **有沒有更好的替代方案？** 純方法用 reference；需要人工控制的原生 B 由使用者明確啟動；需要嚴格來源限制的自動流程則等待或實作宿主可驗證的委派機制。

## 六頂思考帽回饋（Six Thinking Hats Feedback）

本節由 Codex 編寫，為 AI 的文章回饋與建議，不代表來源作者或使用者的親身經驗。

### 藍帽：問題與範圍

評估「A 能使用 B，B 的啟動仍符合使用者意圖」，將名稱、載入、權限及產物分開檢查。

### 白帽：事實與未知資訊

已知有原始檔、官方說明、版本變更與具名使用者回報。使用者目前沒有可用的 Claude 驗證環境；兩個宿主的完整正反例均無本研究的實測結果。

### 紅帽：直覺與讀者反應

希望只輸入 A 就完成整個流程，很容易讓人把一行 delegate 指示讀成整合已完成。本文用候選範本與證據欄位降低這種閱讀誤差。

### 黃帽：價值與可保留內容

保留 Matt 的方法共用設計、社群人工暫解，以及明確的載入結果檢查；它們能直接改善流程可維護性。

### 黑帽：風險與限制

窄 description 沒有強制呼叫者驗證；單一內建 skill 的修復不能證明通用機制完成；更新後的版本也可能仍受 provider 差異影響。

### 綠帽：替代方案與新應用

將文字規則集中成 reference；把原生 B 視為需要明確輸入與輸出的步驟；建立可重複的觸發評測集，而非持續堆疊 description。

### 藍帽：修改項目與下一步

1. 實作前先確認 B 是否需要獨立執行語意。
2. 用固定版本完成第 7 節的正反案例，保存載入與產物證據。
3. 追蹤 #86763；新機制確認支援後，再更新選型與測試結果。

## References

- [Claude Code：Skills 官方文件](https://code.claude.com/docs/en/skills)
- [Codex：Build skills 官方文件](https://learn.chatgpt.com/docs/build-skills)
- [Codex #29989：不支援 `SKILL.md` 的 `disable-model-invocation`](https://github.com/openai/codex/issues/29989)
- [OpenCode：Skills 官方文件](https://opencode.ai/docs/skills)
- [Claude Code：Skill activated event](https://code.claude.com/docs/en/monitoring-usage#skill-activated-event)
- [Matt skills：固定版本 invocation 約定](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/.agents/invocation.md)
- [Matt skills：固定版本 Skill mechanics](https://github.com/mattpocock/skills/blob/5beb35b040e3de97e54fa9e386d7e42d15c295c2/skills/productivity/writing-for-agents/SKILL-MECHANICS.md)
- [domain-modeling description 的歷史改動](https://github.com/mattpocock/skills/commit/54bc6b604075c18293d38e9e294a2c96f365f104)
- [Matt #1123：跨宿主 Skill tool 指令](https://github.com/mattpocock/skills/issues/1123)
- [Matt Discussion #786：Codex 下 explicit-only skills 的發現問題](https://github.com/mattpocock/skills/discussions/786)
- [Claude #86763：三種呼叫模式的分離提案](https://github.com/anthropics/claude-code/issues/86763)
- [Claude #43809：disabled skills 的委派限制](https://github.com/anthropics/claude-code/issues/43809)
- [Claude #77795：Agent prompt 的 slash 指示未載入 skill](https://github.com/anthropics/claude-code/issues/77795)
- [Claude #55989：requires／skill-allowlist 提案](https://github.com/anthropics/claude-code/issues/55989)
- [Claude #56912：nested Skill 的核准提示](https://github.com/anthropics/claude-code/issues/56912)
- [Claude #79560：內建 code-review 組合回歸](https://github.com/anthropics/claude-code/issues/79560)
- [Claude Code：固定 changelog，含 2.1.246](https://github.com/anthropics/claude-code/blob/1132b8a98e93300bb3822197fb7eee12ce4fb906/CHANGELOG.md#21246)
