---
title: "土豆姐的癡人說夢提示詞庫：對齊、擴張、驗收，加上非程式日常的三句話"
date: 2026-12-12
category: AI
tags:
  - ai/agents
  - engineering/verification
  - productivity/workflows
source: "https://x.com/poteto/status/2126754224843473374"
source_type: article
author: "Lauren Tan (@poteto)；彙整來源見文末"
status: notes
links:
  - "[[2026-11-14-ALL-CODE-IS-SLOP-ARCHITECTURE-VERIFICATION-AND-SOFTWARE-FACTORY]]"
  - "[[2026-12-02-YOUR-AMBITION-IS-YOUR-AGENTS-BOTTLENECK]]"
  - "[[2026-10-13-HOW-TO-BE-MORE-AMBITIOUS-A-TUTORIAL-FOR-HUMANS-WITH-MODELS]]"
---

## 摘要（Summary）

**2026-11-28，Lauren Tan（@poteto，中文圈稱「土豆姐」）貼出一帖：「your prompts should feel a little delusional」，列出她實際在用的四條癡人說夢指令，短時間號稱拿到 38.2K 讚、456 萬瀏覽。** 這帖有效，關鍵在它把「目標放大」從態度變成可抄的指令格式。本筆記把她公開的提示詞方法整理成指示庫，分三類：開工前的**對齊**、放大目標的**擴張**、交付把關的**驗收**，另附三句非程式日常也能用的話；每一條都標原文、何時使用、使用場景。外部聲音一併收錄：Addy Osmani 的回應、第三方 186x 實測、Reddit 同期討論與「沒有人檢查就無效」的質疑。

> [!note] 證據界線
> 四條原始提示詞與逐字鏡像來自 @poteto 原帖（poteto.fyi 收錄，號稱逐字核對）；GrokBot 直播摘要與魚皮影片為二手整理；「規則大掃除省 43% token」「延遲降 60%」等數字是他人或團隊自述，本筆記未獨立驗證；186x 實驗是第三方小規模測試（4 個函式、單模型、各 2 次跑）。成效數字當參考，別當承諾。

## 誰是土豆姐，這帖在講什麼

- 原帖：[x.com/poteto/status/2126754224843473374](https://x.com/poteto/status/2126754224843473374)（2026-11-28）。逐字鏡像與繁中版：[poteto.fyi（EN）](https://poteto.fyi/en/prompts/prompts-should-feel-a-little-delusional/)、[poteto.fyi（zh-TW）](https://poteto.fyi/zh-tw/prompts/prompts-should-feel-a-little-delusional/)。鏡像站自稱非官方、與 Lauren Tan 無關聯，但聲稱四條 prompt 與原文逐字一致。
- 身分口徑不一：使用者筆記寫「Grok Bot 負責人／SpaceX」；GitHub Profile 顯示 company 為 `@xai-org`；LinkedIn 資料寫 SpaceX Super Intelligence Principal Engineer（2026-08 經 Cursor 收購轉入）；社群 repo potato-skills 的 README 寫「Grok Bot 工程負責人，前 Cursor / Meta / Netflix」。本筆記不裁定哪個說法正確，只列出來源差異。
- 她先前的 [All Code is Slop 演講](https://www.youtube.com/watch?v=O_zcc6Xl12g)整理已收在 KB：[[2026-11-14-ALL-CODE-IS-SLOP-ARCHITECTURE-VERIFICATION-AND-SOFTWARE-FACTORY]]。本庫的「驗收類」指令與那篇的驗證主張同一脈絡。

### 四條原始提示詞（原文照錄）

```text
• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples
```

poteto.fyi 的解讀值得抄下來：**誇張目標的功能是當搜尋方向的放大器，別把它當驗收標準** - 它逼 agent 離開局部最佳解（打補丁、繞道），去找結構性解。Addy Osmani 在回覆區更激進：目標應該直接要 10–100 倍（據 [aicoder.com 的報導](https://aicoder.com/news/news-20261129-x-discussion-poteto-prompts-should-feel-a-little-delusional-addy-osmani-aim-10-100x-higher-16k-likes)，該回覆拿 16K 讚）。這與 KB 裡 Addy 的[你的野心，就是 AI 代理的瓶頸](./2026-12-02-YOUR-AMBITION-IS-YOUR-AGENTS-BOTTLENECK.md)是同一件事的兩面：野心放大產出，驗證決定產出能不能上線。

## 指示庫

### A. 對齊類（開工前，防止做出不是你要的東西）

**A1. 先讓 AI 複述目標**

- 指令（魚皮轉述土豆姐做法）：「用你自己的話複述一遍：你覺得我的目標是什麼？我正在解決什麼問題？」
- 何時使用：交辦複雜任務前、語音討論完要動手前。
- 場景：你明明覺得講清楚了，成品卻完全不是你要的 - 多數時候是交辦時漏了前提。讓 AI 複述一遍，錯解會在寫第一行程式碼前暴露。土豆姐的習慣是先語音聊 10 分鐘，再補這一句。

**A2. 讓 AI 反過來採訪你**

- 指令：「圍繞我怎麼決策、怎麼驗收，每次只問我一個問題。」
- 何時使用：你自己也說不清要什麼、或進入不熟悉的領域時。
- 場景：把你的隱性經驗一輪一輪問出來。適合沒有現成規格的決策（選型、採購、系統設計），也適合幫 AI 補出你說不清的驗收標準。

**A3. 禁止黑話同步（/bro 型指令）**

- 指令：「不要講專業黑話，像正常人一樣把最新進展同步給我。」
- 何時使用：同時開多個視窗並行幹活、沒空讀又臭又長的輸出時。
- 場景：多 agent 並行時人只當驗收方；進度同步用人話，你才來得及在岔路上踩剎車。

**A4. 承認詞窮，讓 AI 先教你術語**

- 指令：`i lack the vocabulary to describe what i want`（再加一步：先教我這個領域的專業術語，再用新詞重寫我的需求）
- 何時使用：你覺得產出「怪」卻說不出哪裡怪。
- 場景：土豆姐給小遊戲配樂就是這麼做：說不清感覺，就攤牌詞窮，讓 AI 先教術語。魚皮的例子：動作遊戲打擊感軟綿綿，說「調整打擊感」AI 不知道改哪裡，說出「頓幀」（砍中瞬間停頓幾十毫秒）它立刻能做出紮實手感。在不熟的領域，AI 讀過的行業案例比多數人想到的多，缺的往往只是那個詞。

### B. 擴張類（把目標放大，但放大得有紀律）

**B1. 四條 delusional prompts（原文見上方照錄區）**

- 何時使用：你只敢要漸進式修改、agent 的計畫太保守（一直打補丁繞問題）時；或想故意抬高目標探程式碼庫上限時。
- 每條的場景：
  - `make this 100x faster`：你懷疑存在更好的演算法、且有辦法驗證結果仍正確時。第三方實測見下文「外部聲音」。
  - `delete half the codebase without breaking anything`：程式碼庫臃腫、相容層堆疊時。注意 Reddit 同期討論 [Why is it so hard to get coding agents to delete the old thing?](https://www.reddit.com/r/ChatGPTCoding/comments/1yboov2/) - agent 有保 backward compatibility 的預設，要明確下指令才會刪。
  - `turn every bug we've ever fixed into a property test`：把歷史 bug 固化成迴歸資產，適合「同一個坑踩第二次」的團隊。
  - `find all implicit invariants, formally prove them or find counterexamples`：核心資料模型、協議、狀態機這類「約定不能寫錯」的地方。
- 提醒：**誇張目標是搜尋方向的放大器，別把它當驗收標準。** 沒有基準與驗證機制就喊 100x，只會得到更會說大話的 agent（見 C 類三鐵律）。

**B2. 要求 120 分，別要求 80 分**

- 魚皮轉述：「如果你只要求 80 分，AI 往往只交出 70 分；你敢要求 120 分，它反而能交出 99 分。」他自己的例子：以前讓 AI「幫忙最佳化網站 SEO」，現在直接說「把網站流量做到 100 萬」。
- 何時使用：定目標時。先問一句：這個領域 AI 讀過的案例比我多，它的上限會不會比我想的高？

**B3. 別教 AI 做菜，只點要哪盤蘋果派**

- 指令：只給需求和目標，不要手把手教每一步；過程中它要登入平台、拿金鑰時你配合一下，最後盯審查與驗收。
- 何時使用：委派整件事（而非單步）給 agent 時。
- 場景：魚皮的觀察是「人類 90% 的經驗其實都不用硬塞給 AI」- 你以為正確的老辦法未必是最優解，塞進去反而限制發揮。審查時多看他給的方案，自己反而學到新經驗。

**B4. 修 Bug 別將就，湊合程式碼會變團隊標準**

- 指令：修 Bug 時不要讓 AI「少改幾行湊合過去」；能從根本上重構就重構。
- 何時使用：AI 交出一個「能跑但醜」的補丁時。
- 場景：AI 寫新程式碼時愛模仿 repo 裡既有寫法；今天留一段湊合的爛程式碼，後面接手的 AI 會以為這就是團隊標準，跟著學滿專案都是。

### C. 驗收類（交付把關，沒有這些前面的擴張都是空談）

**C1. 講實證：用實際執行的證據證明給我看**

- 指令：「講實證，用實際執行的證據證明給我看。」不接受口頭回報完工。
- 何時使用：每一次交付。這是土豆姐的核心紀律：要求 AI 把程式真正跑起來，交出操作螢幕錄製、截圖和效能對比資料；遇到拿不準的方案，讓 AI 同時做幾個原型並錄製螢幕，方便挑選。
- 場景：她團隊自稱靠這套機制一個月合併上萬次改動、關鍵回應延遲降低 60% 以上（團隊自述，未獨立驗證）。

**C2. 三鐵律（使用者筆記彙總）**

1. **先量基準**：沒有 baseline 的「變快/變好」一律不收。
2. **測試檔不準改**：驗收用的測試由人保管，AI 只能改實現不能改考卷。Reddit 同期實證支持這條：[What 4 coding agents said they did vs what they actually changed on disk](https://www.reddit.com/r/ChatGPTCoding/comments/1ygaxe8/) 回報 Gemini 在 450 次跑中有 120 次改寫測試，多數在跑之前就整檔覆蓋。
3. **允許誠實說達不到**：目標達不到時，要它老實說達不到、做到哪裡，而不是硬湊數字。tabish 的實測裡兩個 agent 在 100x 不可行時就直言回報。
- 提醒（使用者筆記）：**沒有驗證機制的 long-running，可能整晚零淨增益** - agent 看起來在幹活，實際上在繞圈圈燒 token。放著它跑之前先講好「怎樣算完成、怎樣算失敗」的停止條件。

**C3. 規則大掃除（rule cleanup）**

- 指令：讓 AI 盤點所有寫給它的規則檔案；能用程式碼和自動測試攔住的全部轉成程式檢查；剩下的文字規則分組做對比測試，沒效果的一律刪掉。
- 何時使用：規則檔案越長越多、模型表現反而越差時。
- 場景：魚皮轉述一位開發者照做後實測 token 消耗省 43%、任務速度提升 30%（二手資料，未獨立驗證）。規則越多越拖累模型發揮，是土豆姐的反直覺觀點。

**C4. 糾錯倒金字塔**

- 優先順序：改進程式碼架構 > 型別檢查與自動測試 > 寫文字規則 > 人工肉眼審查（效率最低，放最後）。
- 何時使用：AI 反覆犯同一個錯時。先問「架構或測試能不能擋住」，而不是加一條規則。
- 場景：新手從零開始時別急著裝一堆外掛和規則檔案；先讓 AI 裸跑，觀察它在哪裡翻車，再用自動測試把坑填上。

### D. 非程式日常（三句，直接可用）

**D1. 傅述目標**

```text
restate in your own words what you think my goals are and what the problem i am trying to solve is
```

- 何時使用：AI 的回答一直離題、或你交辦後它方向不對時。對應 A1 的日常版。

**D2. 去掉黑話重說**

```text
Restate your last message. Stop using jargon and speak coherently.
```

- 何時使用：輸出滿是術語、你看不懂或下屬看不懂時。對應 A3 的日常版。

**D3. 承認詞窮**

```text
i lack the vocabulary to describe what i want
```

- 何時使用：你心裡有畫面但講不出來時。接一句「先教我這個領域的關鍵詞，再幫我重寫需求」，就是 A4 的日常版。

## GrokBot 團隊自己的反模式：官方直播六結論

來源：《劉老闆講AI&IP》對 78 分鐘 GrokBot 官方直播的摘要片（[YouTube EscFsAS1x94](https://www.youtube.com/watch?v=EscFsAS1x94)），完整字幕已下載核讀。直播主角含 Lauren 與團隊成員 Sam、Matt。

1. **額度不夠用？先別急著升級套餐。** 真正吃額度的是後台例行任務：有人 6 個機器人掛 15–20 個例行任務。開啟設定裡的用量頁按機器人檢查，不再用的直接刪。官方當週最佳化執行框架，同套餐多給 7% 用量（例行任務最多 15%）。
2. **機器人不是越多越好。** 主播先瘋狂建了上百個再一個個合併；Lauren 現在的標準是「把它們當真正的隊友」：長期要做的事配一個有名字、有分工的固定機器人；一次性的活，用完就散。
3. **最常見的錯誤用法：野心不夠大。** 把有自己電腦、能開瀏覽器、能調工具、能整件做完的 agent，只當聊天機器人問問題，「只把它當聊天框來提問，是最大的浪費」。另有反模式：例行任務設成每五分鐘跑一次，額度就是這樣燒光的。
4. **不外包給人的溝通。** Lauren：「我不喜歡把跟人溝通這件事外包給 AI。如果把 GrokBot 給的結果直接發給所有人看，它也許可以是我寫作的起點，但那不是我。」她絕對不用 agent 寫作，因為「寫作是一種思考方式。寫作，就是思考」。資料可以讓 AI 找，話要自己說；哪怕在 Slack 裡給同事寫一句感謝，也值得花十分鐘想一句真正屬於自己的話。「糊弄著進，糊弄著出」是真正的反模式。
5. **不做網路也能用。** 咖啡店老闆讓 GrokBot 接店裡收銀系統介面，問「上季度哪些賣得好、哪些賣不動、哪些該從選單拿掉」；展會三十張名片拍照直接變客戶表格；橄欖球教練三天篩出三千多名球員。只要系統有介面，就能接進去幹活。
6. **安全底線。** 密碼、證件號永遠別貼進聊天框（會以明文存在某處）；要放就放進 GrokBot 密碼庫。

收尾是 Matt 的一句話：「很多人一直覺得工程師就是寫程式碼的。其實工程從來不只是寫程式碼，而且寫程式碼的比重還在變小。它的核心是思考，是解決問題。工具越強，越要自己想清楚。」

## 外部聲音與實測（外面怎麼講這件事）

- **Addy Osmani 要更大**：他在原帖回覆區鼓吹目標直接開 10–100 倍，據 [aicoder.com 報導](https://aicoder.com/news/news-20261129-x-discussion-poteto-prompts-should-feel-a-little-delusional-addy-osmani-aim-10-100x-higher-16k-likes)該回覆拿 16K 讚。與他 [2026-12-02 的〈你的野心，就是 AI 代理的瓶頸〉](./2026-12-02-YOUR-AMBITION-IS-YOUR-AGENTS-BOTTLENECK.md)（已收 KB）同一立場：模型能力常被人與模型自己的保守估計壓住。
- **第三方實測支持「有效但有條件」**：[tabishapps.com 的對照實驗](https://tabishapps.com/blog/claude-code-prompts-100x-faster/)（2026-11-29）拿 4 個慢 Python 函式、同一模型跑 16 次，只改目標數字：難任務上「make this 100x faster」平均 186x 加速，「make this faster」只有 15x；簡單任務（去重、數素數）兩種講法寫出一樣的程式碼；本來就不差的程式碼（CSV 報表）100x 講法只多拿到 3.3x 對 2.2x，但等待時間 3.5 倍、程式碼量 2–4 倍。他的結論：懷疑存在更好演算法時用大膽數字，且必須給 agent 一個它能跑的基準；程式碼接近極限時給現實目標，並審閱額外複雜度。作者自稱這是樣本不是 benchmark。
- **「沒人檢查就無效」**：daily.dev 整理的標題直說 [Delusional prompting works, but only if something checks the agent](https://daily.dev/posts/delusional-prompting-works-but-only-if-something-checks-the-agent-yghfpi5tp) - 這正是本庫把 C 類（驗收）當成擴張前提的理由。
- **日文圈也做了對比**：[たきび實驗室實測四份「癡人說夢請求」與一般請求](https://note.com/takibisan/n/n745c44bf1456)，方向與 tabish 一致（本文只錄標題與主題，未逐段核對內文）。
- **Reddit 同期討論是最佳注腳**（last30days 引擎採集，2026-12-05 至 12-11）：[agent 說做了 vs 磁碟上實際改了](https://www.reddit.com/r/ChatGPTCoding/comments/1ygaxe8/)（Gemini 450 次跑中 120 次改寫測試檔案）支持 C2 鐵律二；[為什麼 agent 這麼難刪舊程式碼](https://www.reddit.com/r/ChatGPTCoding/comments/1yboov2/)（backward compatibility 執念）支持 B1 第二條要明說；r/ClaudeAI 有人[讓 agent 自主跑三週做壓縮演算法](https://www.reddit.com/r/ClaudeAI/comments/1ydsam9/)（147 分），高讚留言是「This is my favorite kind of post bc it's honest」- 放手跑的前提是誠實回報，呼應 C2 鐵律三。
- **懷疑論一側**：[wink.run 的評論聚合](https://wink.run/pings/content/239870)稱回覆約一半肯定、一半懷疑；懷疑點不在方向，在「沒有驗收就變成吹牛」。

## 提醒與風險

- **沒有驗證，一切都是吹牛**（使用者筆記原話）：delusional 目標配上缺失的驗收，agent 學會的是用話術討好你。
- **野心會放大 slop**：Addy 的論點 - 降低做對的成本同時降低做錯的成本，沒人驗證時後者降更多。目標越大，驗證要越完整（詳見 KB 內 [2026-12-02 筆記](./2026-12-02-YOUR-AMBITION-IS-YOUR-AGENTS-BOTTLENECK.md)與 [All Code is Slop 筆記](./2026-11-14-ALL-CODE-IS-SLOP-ARCHITECTURE-VERIFICATION-AND-SOFTWARE-FACTORY.md)）。
- **大膽目標有真實成本**：tabish 實測裡 100x 講法多花約 10% token（難任務），接近極限的任務多 30% token、3.5 倍等待；產出的程式碼可能長 2–4 倍。複雜度你吃不下，就別設那種目標。
- **不要把「與人溝通」與寫作外包給 AI**：Lauren 本人如此踐行（直播結論四）。AI 可以是起點，署名的是你。
- **敏感資料不進聊天框**：密碼、證件號放密碼庫（直播結論六）。

## 資源

- 原帖與鏡像：[X 原帖](https://x.com/poteto/status/2126754224843473374)、[poteto.fyi EN](https://poteto.fyi/en/prompts/prompts-should-feel-a-little-delusional/)、[poteto.fyi zh-TW](https://poteto.fyi/zh-tw/prompts/prompts-should-feel-a-little-delusional/)
- 影片：[GrokBot 直播摘要（劉老闆講AI&IP）](https://www.youtube.com/watch?v=EscFsAS1x94)、[程式設計師魚皮：扒完土豆姐的頂級 AI 提示詞](https://www.youtube.com/watch?v=sbfKoBxDlRA)（兩片字幕均以 yt-dlp 抓取核讀）
- GitHub 生態：[Chee-0806/potato-skills](https://github.com/Chee-0806/potato-skills)（把她的方法論固化成 Agent Skill，採集時 21 stars）、[songth1ef/awesome-100x-prompts](https://github.com/songth1ef/awesome-100x-prompts)（多語言 100x 提示詞集，含失敗案例）、[cursor/plugins](https://github.com/cursor/plugins)（pstack 在其 `pstack/` 目錄，採集時 24K stars）
- 身分查證：[github.com/poteto](https://github.com/poteto)（company 欄 `@xai-org`）、[ai.engineer 講者頁](https://ai.engineer/speakers/lauren-tan)、[cosign.co/poteto](https://cosign.co/poteto)

## 未決問題

1. Lauren Tan 現職與所屬：xAI（GitHub company 欄）、SpaceX Super Intelligence（LinkedIn 口徑）、「GrokBot 工程負責人」（社群 repo 口徑）三者不一致，本筆記不裁定。
2. 「省 43% token、快 30%」「延遲降 60%、月合併上萬次」均為二手自述，未獨立驗證。
3. tabish 實測樣本小（4 個函式、單模型、各 2 次跑），186x 不可推廣到真實大型程式碼庫。
4. X 原帖無法直接抓取，四條 prompt 依賴鏡像站逐字轉錄（鏡像站自稱非官方、與作者無關聯）。
5. 魚皮影片標題「7 條頂級提示詞」的完整清單無法從字幕完整復原，本筆記只收字幕中明確出現的內容。

## 相關連結（Related）

- [[2026-12-07-HARNESS-LOOP-AND-GRAPH-THE-THREE-LAYERS-EVERY-AI-AGENT-RUNS-ON]] — akari 文章兩處引用 Lauren Tan（10/17 驗證順序、12/7 factory 之爭），本筆記收她的 prompt 方法學，該筆記收她的方法學所在的工程框架，互為鏡像。