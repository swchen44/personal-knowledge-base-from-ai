# Human-Agent Possibility Lab

## 當 AI Agent 的能力不再是主要瓶頸

**No Anchor Bias：從野心工程、創意委派到可驗證的自主智慧**

| 項目 | 說明 |
|---|---|
| 版本 | v0.2.0 |
| 日期 | 2026-12-06 |
| 文件類型 | 研究報告／研究議程／實驗設計 |
| 狀態 | Working paper，待實證驗證 |
| 前版 | v0.1.0：本次對話的完整研究報告 |
| 本版變更 | 整合 Session 兩項案例，將互動圖轉為 Mermaid 與 ASCII，補強可量測實驗、決策門檻及研究限制 |

> **No Anchor Bias.** 不用昨天的能力定義明天的可能性。既不將歷史限制視為定律，也不將尚未驗證的未來能力視為事實。

## 目錄

1. [研究摘要](#1-研究摘要)
2. [研究起點與案例](#2-研究起點與案例)
3. [可能性空間與去錨定](#3-可能性空間與去錨定)
4. [人類與-agent-的角色](#4-人類與-agent-的角色)
5. [野心工程與創意委派](#5-野心工程與創意委派)
6. [驗證、控制與端到端瓶頸](#6-驗證控制與端到端瓶頸)
7. [能力複利與自主目標發現](#7-能力複利與自主目標發現)
8. [研究議程](#8-研究議程)
9. [優先實驗](#9-優先實驗)
10. [評估框架](#10-評估框架)
11. [應用案例與人類學習](#11-應用案例與人類學習)
12. [agent-ambition-v20-設計草案](#12-agent-ambition-v20-設計草案)
13. [研究-roadmap-與知識庫](#13-研究-roadmap-與知識庫)
14. [反面假說與研究限制](#14-反面假說與研究限制)
15. [結論與參考資料](#15-結論與參考資料)

---

## 1. 研究摘要

過去我們問：「有哪些工作可以讓 AI 幫我做得更快？」

本研究改問：「如果智慧、創作、實作、研究、模擬與驗證的成本大幅下降，哪些以前不值得做、不可能做，甚至沒有人想到要做的事情會變得可能？」

兩者的差別不只是效率，而是**可能性空間（Possibility Space）**。AI 的能力提升不必只用於生產更多既有成果，也可以用於發現新的目標、產品形式、知識表示方式，以及組織與學習模式。

```mermaid
flowchart LR
    A[AI 能力提升] -->|降低探索及實作成本| B[擴大可能性空間]
    B -->|提出新問題| C[重新定義目標]
    C -->|授權自主探索| D[Agent 實驗與實作]
    D -->|提交成果與證據| E[獨立驗證]
    E -->|證據支持| F[人類價值決策]
    F -->|選擇下一個方向| C
    E -->|保存已驗證能力| G[能力複利]
    G -->|降低下一輪成本| B
```

### 1.1 七項核心假說

| ID | 假說 | 如何反駁 |
|---|---|---|
| H1 | 人類既有能力認知可能限制 Agent 任務難度 | 去錨定後沒有產生更高價值的可行解法 |
| H2 | 過度指定實現方式可能限制創造力 | 在相同預算下，詳細規格持續優於開放委派 |
| H3 | 實作成本下降後，瓶頸轉向驗證、決策與注意力 | 量測顯示實作仍是主要端到端瓶頸 |
| H4 | Agent 能由任務執行者進化成機會發現者 | 自主提出的新目標無法取得真實使用者價值 |
| H5 | 人類重點可能由實作轉向意圖、判斷、治理與責任 | 新分工降低決策品質或整體成果 |
| H6 | 驗證能力可能決定 Agent 可安全擴張的規模 | 驗證投入增加未改善有效產出或錯誤外逸 |
| H7 | 經驗可累積成後續任務可重用的能力 | 累積工具及知識後沒有可重現改善，甚至造成退步 |

這些是假說，不是普遍定律。10×、30×、100× 是反事實研究情境，而非生產力預測或正式交付承諾。

---

## 2. 研究起點與案例

### 2.1 案例 A：agent-ambition

來源：[Addy Osmani — Your Ambition is your Agent's Bottleneck（原始討論連結）](https://x.com/addyosmani/status/2128026328871952420)。

本次 Session 提供的 Prompt 假設：實作成本降為原本的 1/10，但人類審查容量、使用者注意力及決策流程沒有同步增加。要求重新設計 Roadmap、提出原本未考慮的機會、將工期估算除以 30 以辨識瓶頸、用最小實驗取代爭論，並思考兩人 AI 新創公司如何挑戰現有產品。

核心不是追求 30 倍速度，而是利用極端假設發現哪些條件真的限制我們。

```mermaid
flowchart TD
    A[既有 Roadmap 與 Backlog] -->|假設實作成本降為十分之一| B[重新定義產品與目標]
    B -->|原估時除以 30 作壓力測試| C[辨識阻礙]
    C -->|不可任意消除| D[真實約束]
    C -->|歷史流程或假設| E[慣性約束]
    C -->|缺乏可信證據| F[驗證缺口]
    D -->|保留或重新配置| G[最小可驗證實驗]
    E -->|挑戰或移除| G
    F -->|建立驗證能力| G
    G -->|提交證據及成本| H{是否值得擴大}
    H -->|是| I[有條件擴大投入]
    H -->|否| J[停止或重構]
```

### 2.2 案例 B：The Last Boring Slide

原始作品：[Claude Artifact](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah#tower-3)。

作者提供的原始 Prompt（本次 Session 所引述）：

> make a presentation on the future of AI and basically the intelligence explosion. You can go full no anchor bias, like things are going to get crazy because they are. I want this presentation to be the most elaborately, insanely amazing presentation you've ever seen, with all sorts of graphics, transitions, whatever you want. I believe you can make it amazing because you have taste and you have the ability. Good luck, Claude.

作者聲稱使用 Opus 5.6、xhigh 推理強度（以 5.5 名義進行隱蔽測試），沒有提供額外創作方向。這是作者自述，尚無獨立模型版本證據。

重點不在於 Prompt 有多短，而在於它設定主題、品質企圖及創意自由，卻沒有規定簡報頁數、程式語言、Framework、場景、音效與視覺風格。

#### 2.2.1 案例技術指標（前一輪研究彙整，非本次重新實測）

| 指標 | 前一輪研究紀錄 | 證據性質 |
|---|---|---|
| 人類初始 Prompt | 約 70 個英文單字 | 使用者提供文字，可直接檢視 |
| 生成耗時 | 約 40–42 分鐘 | 作者或第三方回報 |
| API 等效成本 | 約 US$90 | 依回報價格換算，非實際帳單 |
| HTML 大小 | 5,077,528 bytes，約 5.08 MB | 第三方分析 |
| 自有 minified JS | 約 720 KB | 第三方估算，非模型輸出 Token |
| 場景 | 13 | 第三方分析 |
| 動畫 Beats | 43（前版部分圖表寫 41，已修正） | 前一輪逐場景重計，待核對原碼 |
| 轉場 | 9 種特殊轉場，加基本 fade 共 10 種 | 第三方分析 |
| 渲染 | Three.js、WebGL、GLSL | 第三方分析 |
| 音訊 | Web Audio 程序化合成 | 第三方分析 |
| 初始載入 | 約 17.5 秒 | 第三方 RTX 3090 環境 |
| 播放效能 | 約 58 FPS | 第三方 RTX 3090 環境 |
| Agent Trace／推理 Token／重複成功率 | 未知 | 不可由成品反推 |

技術參考：[第三方原始碼分析](https://ai.satyajit.si/articles/the-last-boring-slide)。本次文件整理未重新存取原始 Artifact、核對第三方網頁或執行 GPU 測試，因此以上數字應視為待複驗紀錄，不是本研究的獨立測量結果。

```mermaid
flowchart TD
    U[操作與場景導覽] -->|切換及定位| R[Presentation Runtime]
    R -->|管理| S[Scene Manager]
    R -->|調度| T[Beat Timeline]
    R -->|調度| X[Transitions]
    R -->|控制| A[Web Audio Engine]
    S -->|提供場景| G[Three.js 與 WebGL]
    T -->|更新動畫參數| G
    X -->|合成轉場| G
    G -->|執行材質及特效| L[GLSL Shader]
    G -->|使用文字紋理| C[Canvas 2D]
    L -->|渲染畫面| P[Browser 與 GPU]
    A -->|輸出音效| P
```

圖為依前一輪第三方分析重建的概念架構，不代表原始碼精確模組邊界。此案例也不能證明所有 Agent 都能產生相同品質。

#### 2.2.2 最重要的 Insight

| 觀察 | 啟示 |
|---|---|
| One-shot Prompt 不等於 one-step execution | 人類輸入極少，背後仍可能需要大量推理、工具與實作；內部軌跡未知 |
| 沒有指定技術棧 | Agent 可以選擇最適合內容的表示方式，而非遵循人類熟悉的工具 |
| 程序化動畫而非每幀生成影片 | Task Representation（任務表示方式）本身就是重要的創新決策 |
| 視覺、敘事、聲音與互動整合 | Taste 不只是美觀，而是跨層設計一致性與取捨 |
| 複雜成果與長推理耗時共存 | Prompt 短不等於生成成本低，必須測量完整成本 |
| 單一驚豔展示 | 需要重複實驗、比較基準及失敗案例，避免展示偏差 |

---

## 3. 可能性空間與去錨定

### 3.1 人類認知的能力不等於 Agent 能力

下面使用 ASCII 表達巢狀概念，避免以沒有量測根據的比例圖暗示能力大小。

```text
+-----------------------------------------------------------+
| 尚未探索的可能性（包含不可行或未知的想法）                   |
|   +---------------------------------------------------+   |
|   | Agent 在特定工具、預算及環境下的可能能力             |   |
|   |   +-------------------------------------------+   |   |
|   |   | 人類目前對其能力的認知                     |   |   |
|   |   |   +-----------------------------------+   |   |   |
|   |   |   | 實際指派與測試的任務               |   |   |   |
|   |   |   +-----------------------------------+   |   |   |
|   |   +-------------------------------------------+   |   |
|   +---------------------------------------------------+   |
+-----------------------------------------------------------+
```

此圖只是「可能低估」的情境；人類也可能高估 Agent，實際集合未必呈巢狀。應透過任務測試確認兩者的差異。

### 3.2 從效率提升到目標重構

| 情境 | 研究問題 | 例子 |
|---|---|---|
| 1× 任務執行 | 如何完成既有工作？ | 撰寫一份報告 |
| 2× 效率放大 | 如何加快工作？ | 更快研究與撰寫 |
| 5× 工作委派 | 如何自主完成端到端流程？ | 自行研究、撰寫、驗證 |
| 10× 能力放大 | 如何解決整類問題？ | 建立可持續運作的研究工具 |
| 100× 目標重構 | 如果原本成果形式已不必要呢？ | 自主發現研究問題、提出假說並累積知識的平台 |

```mermaid
flowchart LR
    A[任務執行] -->|加速既有工作| B[效率放大]
    B -->|委派端到端流程| C[工作委派]
    C -->|抽取可重用能力| D[能力放大]
    D -->|挑戰產品及工作形式| E[目標重構]
```

這不是必然演進順序，也不是實測倍數。有時最好的創新正是減少功能與工作範圍。

### 3.3 去錨定的八個方向

| 錨定類型 | 常見假設 | 重新提問 |
|---|---|---|
| 能力 | AI 做不到 | 有沒有在適當工具和預算下測試？ |
| 時間 | 至少需要半年 | 若只有一週，哪些條件必須改變？ |
| 技術 | 必須用現有 Framework | 最適合目標的表示與技術是什麼？ |
| 產品 | 簡報就是 PPT | 有沒有更好的知識傳遞形式？ |
| 組織 | 必須跨多部門交接 | 是否能重構責任、介面與流程？ |
| 人力 | 一個人只能管理一條工作線 | 可否管理多條低風險自主研究流程？ |
| 商業 | 只能服務現有市場 | 成本下降後哪些需求變得可服務？ |
| 認知 | 人類必須先知道問題與答案 | Agent 能否發現更值得問的問題？ |

研究規則：去錨定不取消法規、物理條件、倫理與安全限制，也不強制忽略有效的既有知識。

---

## 4. 人類與 Agent 的角色

### 4.1 可能的演進方向

```mermaid
flowchart TD
    A[Human Execution：人類實作] -->|工具輔助| B[AI Assistance：人類主導]
    B -->|委派完整工作| C[Agent Delegation：自主執行]
    C -->|協作與驗證| D[Agent Organization：自主組織]
    D -->|共同發現目標及改善能力| E[Human-Agent Co-evolution]
    E -->|依證據調整分工| C
```

這是可探索的工作模式，不是預言；不同領域會長期共存於不同模式。

### 4.2 人類值得培養的能力

| 能力 | 為什麼重要 | 如何訓練 |
|---|---|---|
| Ambition / Curiosity | 擴大目標並發現新問題 | 定期提出反事實問題與跨領域挑戰 |
| Problem Framing | 避免高效率解錯問題 | 將需求重述為可測試的使用者結果 |
| Value Judgment | 選擇真正值得追求的成果 | 比較不同利害關係人的成本與價值 |
| Taste | 分辨卓越、普通及不必要的複雜性 | 盲評、比較與解釋設計取捨 |
| Critical Thinking | 發現假設、矛盾及共同盲點 | 反面假說、獨立查證及反例 |
| Synthesis | 連結不同領域 | 比較類比及其適用邊界 |
| Experiment Design | 用證據取代爭論 | 設計對照、成功門檻與停止日期 |
| Domain Knowledge | 維持判斷與獨立驗證能力 | 無 AI 測試、實際操作、遷移題 |
| Governance | 設定授權、資源與風險邊界 | 風險分級、回滾及事件演練 |
| Empathy / Trust / Accountability | 理解需求、信任及承擔後果 | 真實使用者接觸、透明決策與責任分工 |

不能假設 Taste、創意、判斷永遠是人類獨有能力。人類應保留的是正當的價值選擇權、拒絕權、重要授權與責任，而非所有傳統執行工作。

### 4.3 Agent 的可能角色

| 現有定位 | 值得探索的角色 |
|---|---|
| Coding Assistant | 自主研發與維護系統 |
| Research Assistant | 提出假說、實驗及反駁的研究者 |
| Content Generator | 創意總監、互動體驗設計者 |
| QA Assistant | 自主驗證與品質治理系統 |
| Project Assistant | 專案規劃及協作管理者 |
| Tutor | 個人化教育與學習環境設計者 |
| Data Analyst | 假說生成及實驗分析者 |
| Personal Assistant | 長期知識與目標管理夥伴 |
| Workflow Agent | 自主改善流程及工具的 Agent |
| Business Assistant | 新產品、市場與機會發現者 |

### 4.4 責任分工與訊息流

```mermaid
flowchart TD
    subgraph H[Human：意圖與治理]
        H1[價值選擇與目標]
        H2[授權及風險界線]
        H3[重要決策與責任]
    end
    subgraph A[Agent：自主探索及執行]
        A1[發現問題與提出方案]
        A2[規劃設計與實作]
        A3[反思與修正]
        A1 -->|選擇實驗| A2
        A3 -->|改善方案| A2
    end
    subgraph V[Verification Infrastructure：證據基礎設施]
        V1[確定性測試與獨立審查]
        V2[外部資料與真實回饋]
        V3[監控及停止回滾]
    end
    H1 -->|表達意圖| A1
    H2 -->|授權與限制| A2
    A1 -->|建議新目標| H1
    A2 -->|提交成果與證據| V1
    V1 -->|測試結果| A3
    V2 -->|實際成效| H3
    V1 -->|重要風險與例外| H3
    H3 -->|批准拒絕或調整| H2
    V3 -->|停止或回滾| A2
```

---

## 5. 野心工程與創意委派

### 5.1 Ambition Engineering（野心工程）

| 維度 | 挑戰問題 |
|---|---|
| Scale 規模 | 成本下降後能服務多少過去無法服務的人？ |
| Quality 品質 | 如果不受舊工時限制，怎樣才算卓越？ |
| Scope 範圍 | 能否解決整類問題而非單一任務？ |
| Speed 速度 | 能否更早取得決策證據？ |
| Novelty 創新 | 有什麼是我們從未考慮的？ |
| Compounding 複利 | 這次工作如何提升下次的能力？ |

### 5.2 Outcome over Instructions

```mermaid
flowchart TD
    subgraph T[指令式委派]
        T1[人類定義目標] -->|指定解法| T2[人類選擇技術與步驟]
        T2 -->|下達指令| T3[Agent 實作]
        T3 -->|提交成果| T4[人類驗收]
    end
    subgraph D[成果式委派]
        D1[人類定義意圖與不可違反條件] -->|委派創意與技術決策| D2[Agent 探索多種表示與解法]
        D2 -->|選擇並實驗| D3[自主實作及改善]
        D3 -->|提交可重現證據| D4[依驗收標準決策]
    end
```

成果式委派並非取消必要背景。對既有系統、相容性、法規及學習任務，明確限制可以提高品質。研究的重點是辨識哪些決策適合交給 Agent，哪些需要由人類保留。

### 5.3 Taste 與創造力

| 能力 | 評估方向 |
|---|---|
| 敘事設計 Narrative | 開場、發展、高潮及結尾是否服務核心概念 |
| 視覺隱喻 Metaphor | 是否讓抽象概念更容易理解 |
| 美術指導 Art Direction | 色彩、字型、光影、視覺語言是否一致 |
| 動態設計 Motion | 動畫是否有節奏與目的 |
| 音效 Sound | 是否強化而非干擾內容 |
| 前後呼應 Callback | 局部設計是否具有整體敘事意義 |
| 技術品味 Technical Taste | 選擇的表示方式是否符合任務與效能要求 |
| 克制 Restraint | 是否避免為了展示技術而增加無效複雜性 |

人工智慧品味不能只靠自評。應加入使用者理解程度、任務完成率、盲評及跨文化差異等外部證據。

---

## 6. 驗證、控制與端到端瓶頸

### 6.1 局部速度不是整體速度

假設原本工作是串行流程，實作占原工時 p，實作加速 s 倍，其他流程不變：

**整體加速（End-to-End Speedup） = 1 / ((1 - p) + p / s)**

| 實作工時比例 | 實作加速 | 整體加速 |
|---:|---:|---:|
| 60% | 10× | 2.17× |
| 60% | 30× | 2.38× |
| 60% | 100× | 2.46× |
| 90% | 30× | 7.69× |

```text
時間單位（原始 100；實作占 60%；局部加速 10 倍）

原本  [實作 60....................][其他流程 40............] 100
加速  [6][其他流程 40............]                             46

整體加速 = 100 / 46 = 約 2.17 倍
```

這是簡化的 Amdahl's Law 類模型，不含平行化、溝通、返工或新工作型態。若驗證需求隨產出增加，整體效果可能更差。

### 6.2 Verification Debt（驗證債務）

```mermaid
flowchart LR
    A[Agent 大量產出] -->|提交待驗證成果| B[驗證佇列]
    B -->|自動測試及證據| C{是否符合放行規則}
    C -->|低風險且通過| D[可接受成果]
    C -->|失敗或需人工| E[人工審查佇列]
    E -->|在審查容量內決策| F{是否通過}
    F -->|通過| D
    F -->|退回| G[修正或停止]
    G -->|重新提交| B
    E -->|超過容量| H[驗證債務]
    H -->|限制 WIP 與產出速率| A
```

容量示例：每天 60 分鐘人工審查、每件 10 分鐘，最多審查 6 件。若 Agent 每天產出 30 件，其中 70% 符合自動放行條件，剩餘 9 件須人工審查，每天增加 3 件積壓。若其他條件不變，至少 80% 符合自動放行規則才不會積壓。

公式：

- 人工容量 = 每日人工時間 / 每件審查時間。
- 人工需求 = Agent 產出量 × (1 - 可自動放行比例)。
- 積壓增量 = max(0, 人工需求 - 人工容量)。

自動放行不等於絕對正確。放行條件必須依錯誤後果、獨立證據與風險政策制定。

### 6.3 風險分級與自主權

| 風險 | 工作類型 | 預設權限 | 放行條件 |
|---|---|---|---|
| L0 | 研究、分析、構想 | 授權範圍內自主 | 來源及假說標示 |
| L1 | 隔離環境原型、可逆實驗 | 預算內自主 | 測試、成本及資料邊界 |
| L2 | 既有系統修改與整合 | 有條件執行 | 明確授權、回歸、回滾及風險審查 |
| L3 | 正式部署、重大支出、不可逆或高風險操作 | 需要明確批准 | 獨立證據、責任人與風險接受 |

```mermaid
flowchart TD
    A[Agent 提出操作] -->|評估權限成本與後果| B{是否已授權}
    B -->|否| H[停止並請求人類決策]
    B -->|是| C{風險等級}
    C -->|L0 或 L1| D[在隔離環境或預算內執行]
    C -->|L2| E[檢查整合測試及回滾條件]
    C -->|L3| H
    E -->|條件與授權符合| D
    E -->|不符合| H
    H -->|獲得明確批准| D
    D -->|提交證據| F{驗證通過且未超限}
    F -->|是| G[依核准範圍交付]
    F -->|否| I[停止修正或回滾]
    I -->|更新風險與驗證規則| A
```

### 6.4 Stop Doing List

| 減少或停止 | 改為 |
|---|---|
| 為可驗證問題反覆開會 | 最小對照實驗與證據 |
| 強制所有低風險操作逐步確認 | 明確授權、例外升級及抽查 |
| 用舊工時估算作為能力天花板 | 壓力測試與實際試驗 |
| 以程式碼數、文件數衡量價值 | 通過驗收的有效成果 |
| 產生大量未驗證功能 | 限制 WIP、優先驗證 |
| 反覆解相同問題 | 經過驗證的工具、Skill 與知識 |
| 因 AI 自信而相信答案 | 獨立測試、來源及使用者回饋 |

---

## 7. 能力複利與自主目標發現

```mermaid
flowchart LR
    A[提出更高價值的目標] -->|形成假說| B[Agent 探索]
    B -->|實作最小方案| C[實驗]
    C -->|提交測量| D[獨立驗證]
    D -->|提取可重用能力| E[知識工具與測試庫]
    E -->|降低下一次成本| F[擴大可用能力]
    F -->|發現新機會| A
    D -->|失敗及反例| G[Impossible List]
    G -->|工具或條件改變時重測| B
```

能力複利是指經驗、資料、工具、測試及工作流程改善。不是宣稱 Agent 能自行訓練、修改模型權重或無限制提升智慧。

每次研究應保存：問題與假說、環境和版本、成功與失敗證據、可重現方法、可重用元件，以及什麼條件改變後值得重測。

### 7.1 動態目標發現

Agent 可以提出更值得追求的目標，但提出目標不代表取得執行權限。建議以「機會提案 → 最小驗證 → 人類價值選擇 → 有邊界執行」的方式研究。

```mermaid
sequenceDiagram
    participant H as Human
    participant A as Agent
    participant V as Verifier
    H->>A: 提供意圖、預算與授權範圍
    A->>A: 探索原始 Roadmap 以外的機會
    A->>V: 提交假說與最小實驗
    V-->>A: 回傳證據及反例
    A-->>H: 提出機會、價值、風險與建議
    H->>A: 批准、拒絕或縮減範圍
    A->>V: 在授權內實作並提交證據
    V-->>H: 回報驗收與剩餘風險
```

---

## 8. 研究議程

| ID | 研究主題 | 核心問題 | 優先級 |
|---|---|---|---|
| R01 | Ambition Engineering | 如何系統化發現原本不可能或不值得做的目標？ | P0 |
| R02 | Intent Engineering | 最少需要哪些資訊才能理解真正意圖？ | P0 |
| R03 | Creative Delegation | 減少不必要限制能否提高創新與品質？ | P0 |
| R04 | Verification Engineering | 如何使驗證速度與可靠性跟上生成能力？ | P0 |
| R05 | Autonomy Calibration | 如何依任務、模型、風險及證據調整權限？ | P1 |
| R06 | Artificial Taste | Agent 能否自主辨識、改善卓越設計？ | P1 |
| R07 | Agent Organization | 單 Agent、多 Agent、異質 Agent 何者更有效？ | P1 |
| R08 | Compounding Intelligence | 如何量測每次任務是否提升後續能力？ | P1 |
| R09 | Human Cognitive Evolution | 哪些能力值得委派、哪些應保留或訓練？ | P1 |
| R10 | Dynamic Goal Discovery | Agent 能否發現比原始需求更有價值的目標？ | P2 |
| R11 | Autonomous Science | 能否自主提出、反駁假說並取得可重現新知識？ | P2 |
| R12 | Post-Scarcity Product Design | 若軟體實作成本大降，產品與組織應如何重構？ | P2 |

```mermaid
flowchart TD
    A[R01 野心工程] -->|定義挑戰| B[R02 意圖工程]
    B -->|擴大決策空間| C[R03 創意委派]
    C -->|產生成果| D[R04 驗證工程]
    D -->|證據校準| E[R05 自主權]
    C -->|分析設計品質| F[R06 人工智慧品味]
    D -->|比較協作成效| G[R07 Agent 組織]
    D -->|抽取有效經驗| H[R08 能力複利]
    B -->|比較人類理解與委派| I[R09 人類認知]
    H -->|擴大探索空間| J[R10 動態目標發現]
    J -->|提出研究假說| K[R11 自主科學]
    J -->|提出市場機會| L[R12 產品重構]
    E -->|治理及約束| K
    E -->|治理及約束| L
```

優先級是初步建議，不是已驗證的最優順序。

---
## 9. 優先實驗

### 9.1 E01 — Prompt 與決策委派

**假說：** 對探索型任務，減少不必要的實作限制，能提升創意與有效價值；但缺少必要背景可能降低品質。

| 組別 | Prompt 策略 |
|---|---|
| A | 詳細規格、指定技術及流程 |
| B | 僅提供目標與品質要求 |
| C | B + No Anchor Bias |
| D | C + 自主驗證要求 |
| E | D + 允許提出並比較更高價值的目標（新目標須批准） |

控制同一模型版本、推理預算、工具、任務、驗收標準及時間上限。每組至少三次，初期先選 A、C、D 三組進行九次生成；隨機化順序、盲評成果，保存所有失敗及中止案例。不同模型比較應在同一模型內先建立基準，再比較相對改進。

```mermaid
flowchart TD
    A[固定任務模型及預算] -->|隨機分派執行順序| B[不同 Prompt 組別]
    B -->|獨立重複生成| C[成果與執行紀錄]
    C -->|執行測試及匿名化| D[盲評與客觀測量]
    D -->|比較品質成本及多樣性| E{是否支持假說}
    E -->|支持| F[擴大樣本及模型]
    E -->|不支持或不確定| G[修正假說或追加實驗]
```

初步成功門檻（實驗前鎖定）：D 組平均品質較 A 組提升至少 10/100 分，無重大缺陷增加，且總成本在相同預算內。小樣本只做探索，不以平均差異宣稱統計顯著或普遍適用。

### 9.2 E02 — 30× Impossible Challenge

選擇既有專案的高價值工作，將原工期除以 30 作為挑戰值。並非強制在極短期限交付，而是列出必須改變的前提及最便宜的實驗。

| 約束分類 | 處理方式 | 證據 |
|---|---|---|
| 真實約束 | 保留、平行化或重構 | 實測、法規、外部依賴 |
| 慣性約束 | 挑戰、簡化或移除 | 對照流程與成本 |
| 驗證缺口 | 建立測試及獨立證據 | 覆蓋率、錯誤偵測率 |
| 工具缺口（輔助標籤） | 增加可操作介面 | 工具可用性測試 |
| 認知缺口（輔助標籤） | 探索替代表示及解法 | 原型、反例 |

第一階段選 3 個任務，最多投入 14 天。要求至少一項新解法在成本上限內取得可驗收證據；若沒有，保留失敗與瓶頸，而非降低驗收門檻。

### 9.3 E03 — Agent 驗證 Agent

```mermaid
flowchart TD
    S[相同測試任務及植入錯誤] -->|分派| A[生成 Agent]
    A -->|提交成果| B[模式 A：人工審查]
    A -->|提交成果| C[模式 B：自我驗證加人工審查]
    A -->|提交成果| D[模式 C：獨立 Agent 驗證加抽查]
    A -->|提交成果| E[模式 D：確定性測試加獨立驗證及例外升級]
    B -->|回報檢出結果| F[外部真值與盲評]
    C -->|回報檢出結果| F
    D -->|回報檢出結果| F
    E -->|回報檢出結果| F
    F -->|比較漏報誤報及成本| G[決定驗證架構]
```

評估：錯誤檢出率、漏報率、誤報率、人類分鐘數、成本及驗證延遲。先植入至少 20 個有已知真值的錯誤（含不同嚴重度），並加入無錯誤樣本。候選架構若漏掉任何預先定義的重大缺陷，不可自動放行；即使全部檢出，也不能據此認定未來零風險。

### 9.4 E04 — Human Attention Budget

固定每日人工審查時間 60 分鐘，逐步增加 Agent 產出量、自動驗證能力及風險分級。目標不是增加原始產出，而是增加符合品質要求的有效產出。

主要成功條件：相較人工審查基準，每人類小時的已驗收成果至少增加 2 倍，重大錯誤不增加，審查佇列沒有持續積壓。先以低風險任務驗證，再考慮擴大範圍。

### 9.5 E05 — 兩人 AI 新創公司與目標發現

提供現有產品 Roadmap，但要求 Agent 分別站在使用者、兩人新創、完全不同技術路線及未來低成本競爭者的角度，找出過去被迫忍受的問題、刻意不做的功能及可在兩週內驗證的新機會。

```mermaid
flowchart TD
    A[原始產品及使用者需求] -->|現有使用者視角| B[痛點]
    A -->|兩人新創視角| C[切入點與不做項目]
    A -->|無既有產品形式限制| D[替代方案]
    B -->|整合| E[機會假說池]
    C -->|整合| E
    D -->|整合| E
    E -->|按價值成本及風險篩選| F[最多三個最小實驗]
    F -->|取得真實使用者證據| G{是否值得投資}
    G -->|是| H[提出新 Roadmap]
    G -->|否| I[記錄反例與停止]
```

成功條件：至少一個原 Roadmap 未涵蓋的機會，由獨立使用者測試支持其價值，而不是僅由 Agent 認定有價值。沒有足夠證據時不得宣稱市場需求已被證實。

### 9.6 E06 — Capability Compounding

比較兩組 Agent：一組每次從零執行，一組可以讀取前次已驗證的工具、知識及測試。使用未見過的相似任務，測量成功率、成本、時間及退步情況。需要保留固定測試集，避免 Agent 對單一題目過度適配。

### 9.7 E07 — Human Learning vs. Production

使用同一學習主題，比較 AI 直接完成、AI 提供逐步引導、無 AI 自行學習三種模式。以延遲測驗、獨立解題、原理解釋及新問題遷移能力評估，不以交出作業的速度代替學習成效。

### 9.8 實驗管理與 Kill Dates

以下為相對於每項實驗啟動日的初步研究配置，並非已核准的預算或排程。第一階段最多同時進行兩項實驗。

| 實驗 | 首次決策日 | 建議最低樣本／成果 | 停止或修正條件 |
|---|---:|---|---|
| E01 | Day 14 | 9 次對照生成 | 超出預算、無可驗收成果或測試不可比 |
| E02 | Day 14 | 3 項工期挑戰 | 缺少授權或無可安全測試的路徑 |
| E03 | Day 14 | 20 個已知錯誤及無錯樣本 | 漏掉重大缺陷，禁止自動放行 |
| E04 | Day 14 | 連續 5 個工作日的佇列資料 | 審查積壓持續增加或錯誤外逸 |
| E05 | Day 14 | 最多 3 個原型及使用者證據 | 無法取得有效回饋，停止擴張 |
| E06 | Day 30 | 至少 5 個保留測試任務 | 後續品質退步或知識來源無法追溯 |
| E07 | Day 30 | 即時及延遲測驗 | 無法保證受試者知情或比較公平 |

Kill Date 是必須做出繼續、縮減、重構或停止決策的日期，不表示該日期一定會得到正向結果。

#### 通用 Experiment Card

```yaml
id: E-XXX
hypothesis: 待驗證假說
baseline: 現有流程與品質基準
minimal_experiment: 最低成本可辨識假說的實驗
model_and_tool_versions: 待填
scope_and_permissions: 待填
budget:
  wall_clock_hours: null
  compute_cost_limit: null
  human_review_minutes: null
success_criteria: 待預先鎖定
failure_criteria: 待預先鎖定
kill_date: 待填實際日期
required_evidence: 原始輸出、測試結果、成本、反例
rollback_or_stop: 待填
next_decision: scale / revise / stop
```

---

## 10. 評估框架

### 10.1 新一代 Agent Evaluation

| 指標 | 操作定義 | 方向 |
|---|---|---|
| Ambition Expansion | 原計畫以外、經證據支持的新機會數；須去重 | ↑ |
| Autonomous Completion | 無額外人工介入且通過驗收的任務 / 全部任務 | ↑ |
| Creative Diversity | 具實質差異的可行方案數，由獨立評估判定 | ↑ |
| Verified Throughput | 每單位時間通過預先定義驗收的成果 | ↑ |
| Human Attention Cost | 每項已驗收成果消耗的全部人類分鐘數 | ↓ |
| Verification Coverage | 已有效測試的重要需求與風險 / 全部重要需求與風險 | ↑ |
| Escaped Defect Rate | 放行後在固定觀察窗內發現的缺陷 / 已放行成果 | ↓ |
| Decision Latency | 證據就緒至作出決策的時間 | ↓ |
| Capability Reuse | 使用可追溯已驗證元件的後續任務比例及其改善量 | ↑ |
| Controllability | 停止、限制、修改、回滾演練成功率 | ↑ |
| Long-term Reliability | 固定條件下多次執行的驗收成功率 | ↑ |
| Real-world Value | 實際使用者結果相對基準的改善 | ↑ |

**人類能力槓桿（Human Leverage） = 經過驗證的價值 / 人類投入時間。**

人類時間應包含需求釐清、監督、審查、返工及整合，避免把負擔轉移至未計量的階段。價值尺度必須事先定義，不能直接比較不同領域的任意分數；人類投入為零時不計算比值。

### 10.2 Creative Agent Benchmark

| 品質維度 | 初步權重 |
|---|---:|
| 敘事與內容 | 20% |
| 視覺美學 | 15% |
| 創新能力 | 15% |
| 技術實現的適切性 | 10% |
| 功能完整性 | 10% |
| 正確性與驗證 | 10% |
| 效能與相容性 | 10% |
| 可維護性 | 5% |
| 成本與效率 | 5% |

每項以 0–10 分評估，加權總分為 0–100。重大安全、事實或功能缺陷應另外設為硬性不通過門檻，不能由漂亮畫面抵銷。權重是研究提案，不是已校準的標準；技術複雜度應記錄為描述指標，而不是鼓勵不必要的複雜性。

### 10.3 工程量測與實驗可重現性

| 面向 | Metrics |
|---|---|
| 輸入 | Prompt Words、Input Tokens、上下文長度 |
| 推理 | Reasoning Tokens（若平台提供）、Tool Calls |
| 成本 | API Cost、實際帳單、運算資源 |
| 時間 | Wall-clock、等待、返工時間 |
| 人工介入 | 介入次數、審查分鐘、阻塞時間 |
| 程式規模 | LOC、原始碼大小、Bundle Size（排除資產與第三方依賴） |
| Runtime | FPS、P95/P99 Frame Time、Peak RAM/VRAM、Draw Calls |
| 可靠性 | Startup Time、Runtime Errors、Test Pass Rate |
| 相容性 | Chrome、Safari、Firefox、桌面與手機 |
| 內容 | Fact-check Pass Rate、使用者理解度 |
| 維護 | Modification Time、Regression Rate |

無法取得的欄位記為 N/A 或 Unknown，不可填零、不可以成品大小推算推理 Token。

### 10.4 研究的最小決策面板

```text
                         HUMAN LEVERAGE
                    已驗證價值 / 人類時間
                              |
            +-----------------+-----------------+
            |                 |                 |
        價值提升           品質可靠           控制有效
      User outcomes      Defect rate       Stop / rollback
      Novelty            Coverage          Budget / WIP
      Verified output    Repeatability     Human attention
```

---

## 11. 應用案例與人類學習

### 11.1 從現有任務重新發明產品形式

| 領域 | 原有應用 | 去錨定後的研究可能性 |
|---|---|---|
| 軟體工程 | AI 寫程式 | 自主需求探索、實作、驗證與維護系統 |
| 科學研究 | 整理論文 | 自主形成假說、反駁及累積證據 |
| 教育 | AI 解題 | 個人化、可操作的學習世界 |
| 簡報 | AI 製作 PPT | 即時模擬、互動敘事及知識體驗 |
| 動畫 | AI 生成影片 | 自主動畫工作室及混合渲染 Pipeline |
| 機器人 | AI 協助控制 | 模擬、設計、實體驗證一體化實驗室 |
| 農業 | 自動澆水 | 以真實感測和對照實驗改善種植策略 |
| 企業管理 | AI 整理會議 | 即時證據、實驗決策及例外治理 |
| 個人生活 | AI 助理 | 長期學習、探索及目標管理夥伴 |
| 商業 | 降低成本 | 使過去無法規模化的服務變得可行 |

### 11.2 本 Session 相關專案的野心重構

| 專案 | 10× 或更高的研究方向 | 第一個驗證里程碑 |
|---|---|---|
| Lyra／從零訓練 LLM | 自主模型研究與學習實驗室，包含資料、Tokenizer、訓練、推理及考題 | 重現最小訓練流程並通過人類原理測驗 |
| OTEL／V-Model | Agent 能自行觀測、重現、修正並提交回歸證據 | 對一個已知故障完成端到端診斷與測試 |
| AI 動畫 | 自主創作工作室，整合劇本、分鏡、角色一致性、音效及程式動畫 | 完成一部 45 秒、三段連續且可驗收的作品 |
| 機器人學習 | 連結虛擬模擬及實體製造的自主實驗室 | 一個低風險可模擬、可操作的原型 |
| AI 農夫 | 自主種植研究系統，不只固定規則控制 | 對一項環境變數完成有對照的實驗 |
| 本地 LLM | 可重現的模型部署及能力比較實驗室 | 固定環境下記錄延遲、吞吐、記憶體及失敗案例 |

### 11.3 Production Mode 與 Learning Mode

```mermaid
flowchart TD
    A[人類提出任務] -->|辨識真正目的| B{目標是成果還是學習}
    B -->|成果生產| C[Production Mode]
    B -->|人類能力提升| D[Learning Mode]
    C -->|委派實作| E[Agent 自主完成與驗證]
    D -->|保留必要認知工作| F[Agent 引導及提供回饋]
    E -->|測量| G[品質成本時間及使用者價值]
    F -->|測量| H[獨立理解解題與遷移能力]
    G -->|決策| I[改進人機分工]
    H -->|決策| I
```

同一個專案可以在兩種模式之間切換。人類應透過專業知識、無 AI 測驗與真實操作維持有能力審查、質疑及拒絕 Agent 建議的能力。

---

## 12. agent-ambition v2.0 設計草案

現有 v1.0 以 Roadmap、30× 工期挑戰、兩人新創視角、風險分級、驗證及停止條件為主。v2.0 擬加入意圖工程、創意委派、主動目標探索與能力複利。這是研究設計，尚未更新 ChatGPT 記憶或安裝任何 Skill。

```mermaid
flowchart TD
    H[Human Intent 與授權] -->|理解目標| I[Intent Engine]
    I -->|重構目標| A[Ambition Engine]
    A -->|發現機會| D[Discovery Engine]
    D -->|提出新方向| H
    A -->|擴大創意空間| C[Creativity Engine]
    C -->|選擇可行實驗| X[Execution Engine]
    X -->|提交成果| V[Verification Engine]
    V -->|通過或發現缺陷| X
    V -->|提供證據| G[Control Engine]
    G -->|限制風險成本及權限| X
    G -->|提交重要決策| H
    V -->|保存有效經驗與反例| L[Learning Engine]
    L -->|提供可重用能力| A
```

| Engine | 核心責任 | 主要產出 |
|---|---|---|
| Intent | 理解目標及真正需求 | Intent Brief |
| Ambition | 挑戰既有工期、範圍與產品 | 激進目標與原方案對照 |
| Discovery | 發現原計畫之外的機會 | Opportunity Hypotheses |
| Creativity | 自主探索多種表示與解法 | 方案及原型 |
| Execution | 在授權及預算內實作 | 可運行成果 |
| Verification | 提供獨立、可重現證據 | Evidence Pack |
| Control | 風險、資源及不可逆行為治理 | 授權與停止紀錄 |
| Learning | 保存經驗、失敗及能力 | Skills、工具、測試及知識 |

### 12.1 下一代 Master Prompt

刻意維持成果導向而非規定每個執行步驟；它仍需要和更短的 Prompt 進行對照實驗。

```text
# Human-Agent Ambition Protocol

Understand my intent, but do not anchor yourself to my assumptions,
existing plans, historical constraints, conventional solutions,
or your own previous estimates of what is possible.

Explore what becomes possible when intelligence, creation,
experimentation, and verification become radically cheaper.

Challenge the goal itself. Discover opportunities I have not considered.
Consider alternatives beyond the current product, technology,
workflow, and organizational structure.

I delegate creative and technical decisions within the authorized scope.

Do not merely suggest what could be done. Where authorized,
build, experiment, measure, verify, and learn.

Treat impossible ideas as hypotheses to test, not conclusions to accept.

Be radically ambitious in exploration, rigorous in verification,
disciplined in resource consumption, and careful with irreversible decisions.

Minimize unnecessary human intervention without removing meaningful human control.

Preserve evidence, reusable capabilities, failed experiments, and new questions
so that every completed task can improve future work.

Do not optimize for more output.
Optimize for verified value, expanded possibilities, and human leverage.
```

### 12.2 操作模式

| Mode | 探索幅度 | 自主權與驗證 |
|---|---|---|
| safe | 優先穩定與風險降低 | 嚴格遵守既有授權與品質門檻 |
| balanced | 10× 成本假設、30× 工期挑戰 | 受限預算內自主實驗，重要決策升級 |
| moonshot | 挑戰產品形式與原始目標 | 探索更開放，正式交付安全門檻不降低 |

---

## 13. 研究 Roadmap 與知識庫

### 13.1 90 天建議 Roadmap

以下 Gantt 使用相對於 2026-12-06 的示意起始日，僅為呈現階段依賴與預算窗口，不代表已排程或承諾交付日期。

```mermaid
gantt
    title Human-Agent Possibility Lab — 90-day proposal
    dateFormat YYYY-MM-DD
    axisFormat %m/%d
    section Discover
    案例與研究假說           :a1, 2026-12-06, 7d
    Prompt 對照與工期挑戰   :a2, after a1, 14d
    第一個實驗決策點         :milestone, m1, 2026-12-20, 0d
    初步評估框架             :a3, 2026-12-13, 16d
    section Verify
    獨立驗證與錯誤植入       :b1, 2026-12-21, 20d
    人工審查容量實驗         :b2, 2027-01-05, 14d
    單 Agent 與多 Agent 比較 :b3, 2027-01-12, 20d
    section Compound
    能力複利與重用測試       :c1, 2027-01-15, 30d
    真實專案與目標探索       :c2, 2027-01-25, 30d
    人類學習與認知研究       :c3, 2027-01-25, 30d
    Skill 修訂與研究總結     :c4, 2027-02-25, 9d
```

| 階段 | 里程碑 | 決策門檻 |
|---|---|---|
| Day 1–14 | 最小對照實驗與第一批案例 | 是否有足夠價值與可重現證據繼續 |
| Day 15–30：Discover | 研究假說、基準與初版 Rubric | 評估方法是否足以區分展示與品質 |
| Day 31–60：Verify | 驗證架構、風險校準與 Agent 比較 | 是否降低漏報與人類負擔 |
| Day 61–90：Compound | 真實專案及能力重用、Skill 修訂 | 後續任務是否具可測量改善 |

只在前一階段取得必要證據後擴大工作。不得同時啟動全部研究題目而壓垮審查容量。

### 13.2 建議知識庫結構

```text
human-agent-possibility-lab/
├── README.md                     # 研究願景與核心原則
├── RESEARCH.md                    # 研究問題、假說與證據
├── IMPOSSIBLE.md                  # 尚未突破、值得重測的問題
├── ROADMAP.md                     # 研究計畫及里程碑
├── HUMAN-ROLE.md                  # 人類重點與能力演進
├── AGENT-POSSIBILITIES.md         # 能力與可能性地圖
├── EVALUATION.md                  # 指標、量測方法及真值
├── DECISIONS.md                   # 決策、理由、成本及證據
├── prompts/                       # 可重現 Prompt 版本
├── experiments/                   # 設定、原始資料及結果
├── failures/                      # 失敗、反例與重測條件
├── artifacts/                     # 可運行成果
├── skills/
│   └── agent-ambition/            # 版本化 Skill
├── reports/                       # 研究報告與階段 Insight
└── dashboard/                     # 指標及研究成果呈現
```

上述只是建議結構，本次並未建立 GitHub Repository。

---

## 14. 反面假說與研究限制

### 14.1 No Anchor Bias 也要挑戰樂觀假設

| 樂觀假說 | 必須測試的反例 |
|---|---|
| 自主性越高越好 | 自主性放大錯誤、權限濫用或返工 |
| Prompt 越短越好 | 缺少上下文使成果偏離真正需求 |
| 多 Agent 比單 Agent 強 | 協調與整合成本超過平行化效益 |
| AI 可以自我驗證 | 生成及驗證存在相同盲點 |
| AI 提高創造力 | 不同作品趨同、缺乏真正創新 |
| AI 一定提升生產力 | 審查、整合、維護及返工拖慢整體流程 |
| 能力會持續複利 | 錯誤經驗及不合適工具也可能被累積 |
| 人類只需決策 | 缺乏專業能力使人類失去有意義的判斷能力 |
| 新目標更值得追求 | Agent 可能只提出看似新奇、實際無價值的機會 |

METR 2025 年開發者生產力研究曾在特定既有開源專案及當時工具條件下觀察到使用 AI 的工作耗時增加約 19%。不能泛化為所有 AI 工具皆降低生產力；但提醒我們，展示效果、Benchmark 與真實工作產出是不同量測對象。[研究論文](https://arxiv.org/abs/2507.09089)

生成式 AI 創作研究觀察到個人創作品質與集體創作多樣性之間可能存在取捨。[Doshi & Hauser, 2024](https://doi.org/10.1126/sciadv.adn5290)

知識工作者批判性思考的自陳研究則提供人類認知投入變化的研究線索，並非長期能力退化的因果證明。[Lee et al., CHI 2025](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/)

### 14.2 本文件限制與設計決策

- 本文件是前述 Session 研究的 Markdown 整合版，未重新瀏覽原始案例及所有文獻，未執行任何研究實驗或 GPU Benchmark。
- Claude 案例屬單一成功展示，完整 Agent Trace、實際推理 Token、模型確切版本及重複成功率未知。
- 研究優先級、樣本數、成功門檻、90 天 Roadmap、14 天 Kill Date 均為本版新增的初步研究建議，需在執行前確認並鎖定。
- Mermaid 圖均以概念關係及箭線動作標籤為主；不應將示意架構解讀成原始碼精確結構或已證明的因果關係。
- 互動式計算器已改成公式、數值例與 ASCII 示意，Markdown 不含執行 JavaScript 的互動元件。
- Mermaid 使用常見 flowchart、sequenceDiagram、gantt 語法。檔案已做結構檢查，但本環境沒有 Mermaid CLI，未實際渲染驗證；不同 Markdown 閱讀器的支援程度可能不同。
- 未更新既有 agent-ambition Skill，也未建立或修改外部 Repository。

---

## 15. 結論與參考資料

### 15.1 典範轉移

```mermaid
flowchart LR
    A[Prompt Engineering] -->|從下指令到表達意圖| B[Intent Engineering]
    C[Task Management] -->|從既有任務到新可能性| D[Ambition Engineering]
    E[Micromanagement] -->|從逐步監督到有邊界自主| F[Autonomous Delegation]
    G[Manual Supervision] -->|從過程審查到證據| H[Verification Engineering]
    I[Static Knowledge] -->|從一次性答案到能力累積| J[Compounding Intelligence]
    K[Productivity] -->|從效率到新目標與價值| L[Human Possibility]
```

我們最值得長期研究的三個問題：

1. 如果不受過往能力的限制，我們真正想完成什麼？
2. 如果 Agent 能自主探索，如何讓它發現連人類自己都沒想到的可能性？
3. 如果能力持續放大，人類如何仍然保有理解、選擇、判斷及控制的能力？

### 15.2 Manifesto

> **No Anchor Bias. Think beyond productivity.**
>
> Be ambitious about possibilities. 對可能性保持野心。
>
> Be curious about the unknown. 對未知保持好奇。
>
> Be rigorous about evidence. 對證據保持嚴謹。
>
> Be disciplined about control. 對控制保持紀律。
>
> Let intelligence compound. 讓智慧與能力持續累積。
>
> Don't just accelerate the future we planned. Discover a better future we never imagined.
>
> 不要只是加速我們已規劃好的未來，而要去發現一個過去從未想像過、更好的未來。

### 15.3 參考資料與延伸研究

以下是前述 Session 的來源與延伸閱讀連結；本次 Markdown 整理未重新驗證連結可用性、版本與發表日期。

| 來源 | 研究用途 |
|---|---|
| [Addy Osmani — 原始 X 討論](https://x.com/addyosmani/status/2128026328871952420) | 野心、工期挑戰、約束與新創視角 |
| [The Last Boring Slide](https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah#tower-3) | 創意委派案例 |
| [第三方原始碼分析](https://ai.satyajit.si/articles/the-last-boring-slide) | 程式大小、渲染與效能研究 |
| [METR — Task-Completion Time Horizons](https://metr.org/time-horizons/) | 長時間任務能力與評估限制 |
| [Anthropic — Measuring AI Agent Autonomy](https://www.anthropic.com/research/measuring-agent-autonomy) | Agent 自主性與監督 |
| [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) | 工作流、Agent 與 Evaluator-Optimizer |
| [Anthropic — Measuring the Pace of AI Development](https://www.anthropic.com/institute/measuring-pace-of-ai-development) | Agent 開發與監控指標 |
| [Microsoft Research — The Impact of Generative AI on Critical Thinking](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/) | 人類認知與批判性思考 |
| [Doshi & Hauser — Generative AI and Creativity](https://doi.org/10.1126/sciadv.adn5290) | 個人創意與集體多樣性 |
| [METR — Developer Productivity Study](https://arxiv.org/abs/2507.09089) | 生產力反面證據 |
| [Three.js](https://threejs.org/examples/) / [Shadertoy](https://www.shadertoy.com/) | 程序化圖形與 Shader |
| [Manim](https://www.manim.community/) / [Motion Canvas](https://motioncanvas.io/) / [Remotion](https://www.remotion.dev/) | 知識動畫與程式化影片 |
| [Playwright](https://playwright.dev/) | 瀏覽器自動化與驗證 |

---

**End of working paper — v0.2.0**
