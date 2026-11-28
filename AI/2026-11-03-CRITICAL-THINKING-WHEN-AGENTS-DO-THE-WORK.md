---
title: "當 Agent 接手工作，人如何保有判斷力？從 Addy Osmani 的批判思考到 V-Model 驗證"
date: 2026-11-03
category: AI
tags: [ai/agents, engineering/verification, engineering/observability, learning/critical-thinking]
source: "https://x.com/addyosmani/status/2117512471930167377"
source_type: article
author: "Addy Osmani"
discussion: "https://chatgpt.com/s/t_6b0b5841eac48191b5dd51ec3443dd01"
status: notes
links:
  - "[[2026-11-18-AGENTIC-V-MODEL-OBSERVABILITY-HITL-AND-SHARED-KNOWLEDGE]]"
  - "[[2026-10-21-MATT-POCOCK-SKILLS-V-MODEL-WORKFLOW-MAPPING]]"
  - "[[2026-10-15-HOW-THE-CLAUDE-CODE-TEAM-DOES-CODE-REVIEW]]"
---

## 原文節譯｜當 Agent 接手工作，如何保持批判性思考？

> 「當檢查亮起綠燈，問問它證明了什麼。然後再問，它還有哪些事沒證明？」（Addy Osmani，本文中譯）

想像一下，你同時開了四個 session，每個都送來一份寫得流暢的結案摘要。產出可以平行，人閱讀、追問與承擔後果的時間卻只有一份。原文關心的正是這個落差：模型愈少犯顯眼的錯，人愈少有理由停下來想，而偶爾那個不顯眼的錯仍可能改變整個決策。以下整理作者觀點；後半篇另接分享對話的工程提案。[Addy Osmani 原文](https://x.com/addyosmani/status/2117512471930167377)

![作者以三個點畫出從委派工作、讓渡判斷到放棄判斷的漸變](assets/2026-11-03-CRITICAL-THINKING/cover.jpg)

## TL;DR

- 可以把工作大量交給 agent。決定要解哪個問題、用什麼證據驗收，以及剩餘風險由誰承擔，仍需要有人能回答。
- 先寫自己的預測，完工時先讀實際指令和輸出，再讀摘要。兩個動作分別保護判斷的起點與終點。
- 分享對話把這個習慣延伸到 V-Model：每個節點交付需求來源、決策、證據與缺口，再用 OpenTelemetry（OTel）串起紀錄。這是一項待驗證的設計。

## 作者的論點｜哪一步開始把判斷也交了出去？

封面上的三個點描述的是漸變。**認知卸載（cognitive offloading）**時，人請工具做事，仍知道怎麼檢查；到了**判斷委讓（deferral）**，上一個 agent 的結論直接成為下一個步驟的前提；到**認知投降（cognitive surrender）**，人會把結論當成自己的意見，卻說不出它為何成立。低代價的選擇可以放手。若別人將維護這段程式或承受產品決策的後果，能否向那個人解釋取捨，就成了很實際的分界。[原文](https://x.com/addyosmani/status/2117512471930167377)

| 容易失去判斷的時刻 | 作者提出的練習 |
|---|---|
| 還沒形成想法，就讀到漂亮答案 | 先寫下暫時假設。想不到方向時，請模型找出資訊缺口，或請不同模型替反方辯護，再自己查證。 |
| 任務說得模糊，agent 卻交出完整成品 | 動手前先交代讀者、範圍外的工作與完成條件。多次修正仍偏題，就重新釐清原始請求。 |
| 實作與測試可能共享同一個錯誤理解 | 看它實際執行什麼，問哪個反例能推翻結論。文件與分析也適用，例如抽查原訪談及重算影響決策的數字。 |
| 大型差異檔看似合理，讀者略過其中的選擇 | 要求列出預設值、需求衝突與採用的假設。抽幾處自己解釋；讀完文件後，關掉它，重述論證。 |
| 交付堆積，或團隊開始看不懂自己的系統 | 留時間審查，必要時降低並行量。針對將修改的模組重新建立理解，定期親手練習仍需要用來監督 agent 的技能。 |

原文區分了兩種值得及早發現的缺口：團隊能執行系統卻解釋不了行為，會累積理解上的債；工具替人補上了從未講清楚的目的與限制，則會累積意圖債（intent debt）。更強的模型可以幫忙查錯，也能反問作者、提供證據或出題測驗，但誰受影響、什麼代價值得接受，仍要由決策者說清楚。[原文](https://x.com/addyosmani/status/2117512471930167377)

![原文末附 Pangram 分類圖，顯示 AI 10%、AI-assisted 0%、Human 90%](assets/2026-11-03-CRITICAL-THINKING/footer.png)

末圖呈現文字分類器的輸出。這個分數本身無法驗證文章裡的主張，也無法判定作者對內容理解多少。

## 分享對話的延伸｜把判斷留在 V-Model 的交接處

分享頁把原文帶回一個工程問題：如果需求、設計、實作、測試分別由不同 agent 接手，最後一站怎麼知道測試仍在驗最初的需求？對話把技術債、認知債與意圖債並列。第一種可能得改程式，第二種需要重建對系統的理解，第三種則要回頭找有權決定需求的人。接下來的欄位和指標是分享對話提出的設計。[ChatGPT 分享內容](https://chatgpt.com/s/t_6b0b5841eac48191b5dd51ec3443dd01)

### 九項交付資訊，用來回答三個交接問題

| 接手的人要問 | 分享對話建議保留的欄位 | 如何使用 |
|---|---|---|
| 這是誰要的，哪一部分是推論？ | Input References、Assumptions | 連到實際讀過的需求版本；把作者未明說的條件獨立列出。 |
| 做了哪些選擇？要怎麼驗？ | Decisions、Rationale、Verification Plan、Evidence | 設計選擇連到理由；預定驗法連到實際 UT、IT、log 或 trace。讓下一位能判斷測試是否答對問題。 |
| 還缺什麼，誰能接手？ | Unverified Items、Known Limitations、Human Review Required | 區分「還沒驗」、「已知只保證到這裡」與「需要人決定」。把最後一類交給具名角色。 |

實作時可讓 span event 記錄 artifact ID、需求版本及檢查結果，詳細證據留在有版本的產物中。若 trace 只有執行時長和 token 數，能定位耗時步驟，卻無法回答「超時後允許重送，是誰決定的？」[分享對話](https://chatgpt.com/s/t_6b0b5841eac48191b5dd51ec3443dd01)

### 七個候選指標，各自能回答什麼？

下列指標名稱來自分享對話，計算口徑是本筆記的試算建議。先固定一次發布的需求清單和抽樣範圍，跨版本比較才有意義。

| 指標 | 可操作的定義 | 看到異常後查什麼 |
|---|---|---|
| Requirement Traceability Coverage | 有連到實作及驗收案例的需求數／範圍內需求數 | 抽查連結是否真的對應同一項行為 |
| Verification Evidence Coverage | 能找到該版本執行證據的驗收項／全部必驗項 | 計畫存在但沒有結果，或結果已過期 |
| Unverified Assumption Count | 未有證據或負責人確認的假設數 | 先處理會改變對外行為的假設 |
| Undocumented Decision Count | 抽查 diff、設計稿時發現卻找不到決策紀錄的件數 | 記下抽樣量；紀錄裡的零無法涵蓋未被發現的決策 |
| Independent Verification Coverage | 使用獨立判準覆核的關鍵項／全部關鍵項 | 檢查判準是否和實作共用同一份錯誤假設 |
| Human Review Backlog | 已送人審、尚待決策的件數及最久等待時間 | 是缺領域知識、缺證據，還是沒指定決策者？ |
| Intent Drift | 逐項比對原始需求和目前行為，記錄未獲同意的偏離及影響 | 找出從哪次交接開始改寫目的，交還需求擁有者 |

> [!example] 編者練習：付款逾時後重送
> 需求是「同一筆訂單重送也只能扣一次」。實作與單元測試都假設逾時代表第一次扣款失敗，因此測試全綠。讓獨立案例模擬「款項已扣、回應遺失」再重送，最後直接數帳本紀錄。就算每個需求都有 trace，只有驗到這個分支，才能對重複扣款給出證據。若外部金流無法模擬，把這項限制交給維護者決定上線條件。本例為設計演練，尚無執行結果。

## 知識層次分析（Bloom's Taxonomy Analysis）

記憶三種委派程度；理解同一錯誤如何同時進入程式與測試；分析哪一個假設會推翻現有結論；應用時先寫預測、再用獨立資料驗一次；評估時依失敗代價決定是否增加人工覆核。

### 分析型追問與方案批判

「已驗證」涵蓋哪些輸入？誰決定成功條件？哪個觀察會推翻它？下一位維護者能否重建判斷？若明天關掉 trace，還剩哪些可獨立重跑的證據？最大風險是把欄位填滿當成已理解。若驗收者與實作者沿用同一摘要，流程就可能失效。低風險工作可以只留一個可反駁的假設與一筆驗收證據，減少紀錄負擔。

## 六頂思考帽回饋

藍帽先決定哪個判斷需要有人負責；白帽清點可重跑的證據；紅帽留意看到綠燈就想放行的衝動；黃帽看哪些例行檢查可交給 agent；黑帽找測試與實作共享的盲點；綠帽設計能推翻判斷的例子。最後由負責人決定接受、補驗或修改需求。

## 待補充（Open Questions）

- 如何抽樣才看得到「從未被記錄」的決策？追蹤詞：decision audit sampling。
- 哪些任務值得負擔獨立 oracle 的成本？追蹤詞：independent test oracle。
- 在事故率相近的情況下，如何量到團隊重建系統理解所需的時間？追蹤詞：comprehension debt recovery。

## 相關連結（Related）

- [[2026-11-18-AGENTIC-V-MODEL-OBSERVABILITY-HITL-AND-SHARED-KNOWLEDGE]] — 將驗證證據接回人員決策點。
- [[2026-10-21-MATT-POCOCK-SKILLS-V-MODEL-WORKFLOW-MAPPING]] — 用 V-Model 配對工作階段與驗收方式。
- [[2026-10-15-HOW-THE-CLAUDE-CODE-TEAM-DOES-CODE-REVIEW]] — 看團隊如何在需要修改某個模組時重建局部理解。
- [[2026-11-22-BUILD-THE-WORKSHOP-BEFORE-THE-SOFTWARE-FACTORY]] — 從 Pi 的工作軌跡對照人工介入、品質與維護成本。

## References

- [Addy Osmani 的 X 長文](https://x.com/i/article/2116367635365695488)，2026-11-03。原文與兩張圖片依貼文 ID 取得。
- [使用者提供的 ChatGPT 分享回覆](https://chatgpt.com/s/t_6b0b5841eac48191b5dd51ec3443dd01)，V-Model、OTel 與候選指標的討論來源。
