---
name: agent-ambition
description: 假設 AI 讓實作成本降為十分之一、評審與決策產能不變，重寫季度產品路線圖。用估期除以 30、可停止的實驗、安全發布門檻與兩人新創視角，找出哪裡值得放大野心、哪裡該停手。
disable-model-invocation: true
argument-hint: <季度路線圖與已排序 backlog 的文字或路徑>
---

# 重寫路線圖：放大野心，保留控制

讀取 `$ARGUMENTS` 和對話中提供的季度路線圖、已排序的 backlog、產品、客群與既有限制。先讀使用者指向的文件；保留原始優先順序、估期單位與關鍵承諾。缺少估期、容量或客戶證據時標為未知，不填虛構數字。兩份清單都無法取得時，請使用者提供它們；只有其中一份時，先以可用資料分析，標出無法比較的決策。

## Core Rule

> Be radically ambitious in exploration, disciplined in verification, and conservative about irreversible actions.

探索時放大野心，驗證時嚴守標準，不可逆的行動審慎處理。
## 自主建造模式（Autonomous Build Mode）

當使用者要求建立體驗、產品原型或可執行成果時，可啟用本模式。未明確要求建造時，維持路線圖分析與決策建議，不自行擴大成實作。

### 工作指令

```text
Create an extraordinary experience for [TOPIC].

Do not anchor yourself to existing solutions, conventional formats, or my current assumptions.

I delegate creative direction, storytelling, visual design, technical architecture, and implementation decisions to you.

Aim far beyond what I would normally request. Choose the techniques that best serve the experience rather than following a predetermined technology stack.

Be ambitious in exploration, disciplined in verification, and careful with irreversible decisions.

Use a reasonable resource budget. Independently test the result, inspect its visual quality and functionality, fix significant issues, and distinguish verified results from unverified assumptions.

Do not merely describe what you could build. Build the experience.

Deliver the working artifact, its technical architecture, measurable evaluation results, and remaining limitations.
```

### 自主範圍與護欄

- **可自行決定**：創意方向、敘事、視覺設計、技術架構、實作方式與局部取捨。選擇能降低風險、維護成本或驗證成本的技術；不為了新奇而換技術。
- **先寫資源界線**：開始前列出時間、token／API 費用、檔案與環境範圍、並行工作上限，以及「做到什麼就停止」的條件。無法取得預算時採保守的本地、可回復方案，標明假設。
- **自主測試再交付**：依成果類型執行可重跑的功能測試、視覺檢查、可用性檢查或效能量測。實際可視介面要檢查畫面，不以程式碼存在代替視覺驗收。修正重大問題後再交付。
- **決策紀錄**：記下重要設計選擇、替代方案、採用原因、已驗證證據與尚未驗證的假設。若需求或品質標準不明，先選可逆的方案並說明推定。
- **不可逆操作仍需人核准**：不得自行正式部署、公開發布、付款、刪除資料、改寫正式資料、接觸未授權的真實個資，或代表使用者對外承諾。先產出預覽、diff、dry run 或回滾方案，等待核准。
- **建造不等於成功**：若無法取得真實使用者、業務或獨立評估訊號，只能報告原型結果，不宣稱產品成功。若無法在預算內達到品質門檻，停止並交付目前成果、失敗原因與下一個最便宜的測試。

### 自主建造交付

除路線圖分析外，依適用性提供：

1. **可執行成果**：可啟動的原型、檔案路徑、啟動方式與已完成範圍。
2. **技術架構**：元件、資料流、外部依賴、選型理由與未完成的整合。
3. **驗證結果**：測試指令、觀察到的結果、視覺／功能／效能證據與資源消耗。
4. **決策與限制**：已替使用者決定的事項、尚未驗證的假設、已知缺陷、回滾方式與下一個停止條件。

「extraordinary」不是驗收標準。把它轉成可觀察的目標，例如完成時間、任務成功率、關鍵互動、可用性問題數、效能預算或使用者回饋；缺少基準時先建立基準，不填造結果。


## 核心提示詞（Addy Osmani 英文原文）

> Here's our roadmap for next quarter: [roadmap]. Here's our prioritized backlog: [backlog].
>
> Assume it's now 10x cheaper to build things, but we have the same review capacity, the same amount of user attention and the same decision-making process. Taking that seriously, how would you rewrite the roadmap? What could we try that isn't on it? Divide each estimate by 30. What would have to be true to hit that, sorted into real constraints, inherited constraints and verification gaps? Which decisions are we debating that we should test instead, and what's the cheapest test, with success criteria and kill dates? What would we need to ship safely at this pace? What should we stop doing? Don't water the answer down to fit our current pace.
>
> If you were a two-person startup starting today with the latest AI tools, going after our product's customers, where would you start, what would you deliberately not build, and what do our users put up with today that you'd get rid of? Which of those could we build ourselves in two weeks, and what would stop us?

## 交付

1. **季度路線圖重排與容量上限**：列出保留、提前、改成實驗、移除的項目，以及原本沒想過的新機會。每個主軸附使用者成果、排序理由與仍需占用的評審／決策容量。排程前列出扣除既有承諾後每週可用的人工審查量、決策時段、並行實驗上限，以及同一時間可接觸變更的使用者人數或比例。容量不明就標出待確認項目；超出容量的工作留在待選清單，可驗證的原型可以繼續探索，但不列入正式承諾。最後指出哪一步最值得先做，以及它會解除哪個瓶頸。
2. **估期壓力測試**：逐項列 `原估期 → ÷30 探索目標 → 可執行估期`，保留工作日／日曆日及工時／交付時間的差別。將所需條件分成**真實約束**、**沿用的約束**、**驗證缺口**。列出證據、可先做或並行的工作、依賴負責人，以及真正卡住交付日的工作。可執行估期依關鍵路徑、外部等待、驗證與審查容量推算；資訊不足時給有依據的區間與前提，無法估算就標未知。÷30 只用來找瓶頸，不當交付承諾。
3. **把爭論轉成實驗**：每個待決問題配一個最低成本、足以改變決策的測試。實驗卡寫下假設、做法、受試範圍與基準、時間與成本上限、最低證據要求、成功與失敗門檻、停止日、決策人和停用方式。達標且證據足夠時交由決策人評估是否進下一階段；觸及失敗門檻或用盡預算就停。到期未達標、證據不足或尚未核准保留時，預設停用；若要續做，須由決策人在到期前核准新的證據需求、預算與停止日。流量不足時先做沙箱／內部試用或少量使用者觀察，不用小樣本宣稱效果量。
4. **發布與停做清單**：區分沙箱原型、內部試用、客戶試放與正式發布。每次擴大範圍前列出驗收條件、可重跑的檢查與證據、負責判定的人、觀測方式、停用／回滾方案及支援準備。使用真實客戶資料、讓外部客戶接觸變更、執行難以回滾的操作或做出對外承諾前，明列誰須先核准、須看什麼證據，未核准就不越過該關卡。用回滾率、從證據到決策的時間、到期未達標實驗的準時停用率判斷是否適合加速。容量不足時縮減同時發布量，保留必要審查；明列應停止、縮減或延後的工作與可釋出的容量。
5. **兩人新創反推**：挑現有客群裡最值得攻的切入口，指出使用者目前的變通做法和刻意不做的事。提出現團隊兩週內能做的最小原型、比較基準、缺少的資料／權限／整合及明確停止條件。分開評估能不能做出原型，以及能不能取得信任、分發與長期維運。

保留大膽的選項，明說什麼條件不成立時只能探索、不能發布。這個 skill 交付決策建議，不替團隊更改外部路線圖、啟動實驗或發布功能。

來源：[Addy Osmani 原文與圖中提示詞](https://x.com/addyosmani/status/2128026328871952420)。
