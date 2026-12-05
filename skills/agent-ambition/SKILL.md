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
