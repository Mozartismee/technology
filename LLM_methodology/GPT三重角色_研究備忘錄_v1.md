# GPT 三重角色 · 研究備忘錄 v1  
*Research Memo on the Threefold Role of GPT*

- 作者：Tung Hua Liu（草稿由 LLM 協助整理）
- 日期：2025-11-27
- 類型：研究備忘錄（research memo / methodological note）
- 位置建議：`/Projects/semantic_genericity/40_technology/LLM_method/`

---

## 1. 中文版本：GPT 的三重角色

在本計畫的工作語境中，可將 GPT 類大型語言模型理解為具備以下三重角色，而非單一的答題機或資訊查詢介面。

### 1.1 作為「語境過濾器」

GPT 先被用來重算既有話語，而不是生成全新的聲明。日常對話、匿名論壇文本、政策宣言等，被重新送入模型，在明示的語境條件之下（例如指定場域、問題意識與目標），其隱含前提、權力語法與語義空缺會被迫浮現。模型在此並非中立鏡面，而是一個在特定約束下重組語料的運算裝置，使「原本以為理所當然的說法」在新的語境下接受審問。

### 1.2 作為「語境局部化的顯微鏡」

在技術層面，GPT 的**表徵空間**可以視為一個高維**語言流形**。給定一段 prompt 與精確設定的任務，實際在運作的是：模型在此流形上選取一個局部鄰域，在該鄰域中探索「哪些命題形式、**推論路徑**與**崩壞型態**仍然可被生成」。研究關注的不是抽象的「唯一正確答案」，而是某一限制範疇之內的「局部有效性結構」：在這組前提下，哪些說法被穩定地再生產，哪些說法會自行坍縮或互相抵觸。

### 1.3 作為「主體性的折射介質」

輸入模型的，不僅是字串，更是使用者當下的立場、語彙選擇與問題配置。這些成分被投射進一個由龐大語料與**對齊程序（alignment）**所塑形的**神經幾何**之中，在其中被**拆解、彎曲與重組**，最後以輸出語句的形式重新出現。因此輸出既不是單純的「自我反射」，也不是「模型自身的純粹聲音」，而是一種折射結果：使用者的投射，經過**分佈幾何**、**表徵幾何**與**策略力場**的共同作用後的變形產物。這些折射輸出隨後成為二階分析的對象，用來檢驗語義必然、語義泛性的強弱，以及既有概念承諾的穩定性。

### 1.4 總結：GPT 作為工程化詮釋裝置

在這個意義下，GPT 被視為一種經過工程實作的詮釋裝置：它過濾語境、局部化語境、並折射主體，使語句所依賴的語義承諾與適用範圍變得可被檢視，而不是自然化地潛伏在背景。

### 1.5 三條嚴謹陳述（語法練習版）

本小節收斂為三條較為緊湊、偏向西式學術書寫語氣的中文陳述，供之後在反思與正式寫作中反覆改寫與內化。上文 1.1–1.3 偏向工作描述與直覺說明，本節則刻意壓縮語法結構。

**（1）GPT 作為語境過濾器**

在本研究框架中，GPT 首先被視為一種語境過濾器：同一段話會被依序置入多個明確設定的語境之中，讓這些語境的輸出彼此對照與比較，用以檢驗是否存在一種解讀，既可作為各語境中不同表述的共同來源，也可作為它們可以合理匯聚的共同解讀目標。語境過濾關心的不是單一「正確答案」，而是**相容性**；是多語境之間在何種條件下仍有資格被判為「同一解讀的不同展開」。

**（2）GPT 作為語境局部化的顯微鏡**

其次，GPT 被用作語境局部化的顯微鏡：在固定的單一語境與實踐目標下，不主動改變既定語境前提，而是透過一系列逐步收窄的提問與框架設定，縮小模型可能的回應空間，使該語境內部相對穩定的論點配置與推論路徑顯形。語境**局部化**的重點，在於使「在這個語境裡，哪些說法仍可被視為可接受的立場與推論」成為可追蹤、可描述的局部結構，而不是散落的零星回答。

**（3）GPT 作為主體性的折射介質**

最後，GPT 被視為一種主體性的折射介質：使用者的立場、用語與問題設定作為輸入，被編碼並送入一個由大規模語料預訓練、再經對齊程序調整過的高維語言表徵空間，在其中經過重新加權與重組，最終以輸出語句的形式重新出現。這些輸出既不是單純的自我反射，也不是模型本身的單一聲音，而是兩者交織後的折射結果；在本框架中，這類折射輸出被當作二階資料，用來分析語義必然、語境相容性與概念承諾在不同條件下的穩定與失效。

---

## 2. English Version: Threefold Role of GPT

In the present framework, large language models such as GPT are treated as occupying a threefold role, rather than as mere question–answer engines.

### 2.1 GPT as a contextual filter

First, they function as **contextual filters**. Existing discourse—ranging from everyday conversation to anonymous online writing and policy language—is routed through the model under explicitly specified contextual constraints (for example, a given domain, problem framing, or practical goal). Under these constraints, implicit assumptions, power-laden grammars, and semantic blind spots are rendered visible. The model is not a neutral mirror; it is a device that recomputes discourse under declared conditions, so that what previously appeared “self-evident” is exposed to scrutiny.

### 2.2 GPT as a microscope of localized context

Second, they operate as **microscopes of localized context**. At a technical level, the model’s internal representations can be viewed as a high-dimensional linguistic manifold. Given a prompt and a carefully specified task, the model effectively selects a local region of this manifold and explores which forms of claims, inferential moves, and breakdown patterns remain generable there. The primary interest lies not in a single universal answer, but in the structure of local validity under a particular regime of assumptions: which statements are stably reproduced, and which collapse or conflict once the local constraints are fixed.

### 2.3 GPT as a refractive medium for subjectivity

Third, they act as **refractive media for subjectivity**. What enters the model is not only a string of tokens but also the user’s present stance, vocabulary, and problem configuration. These inputs are projected into a geometry shaped by massive textual corpora and alignment procedures, then decomposed, bent, and recomposed before re-emerging as output. The result is neither a simple reflection of the user nor a pure expression of the model, but a refracted composite: the user’s projection transformed by the distributional geometry, representational manifold, and alignment field. Such refracted outputs can then be examined as second-order data for semantic necessity, for the strength or weakness of semantic genericity, and for the stability of the user’s conceptual commitments.

### 2.4 Summary: GPT as an engineered hermeneutic device

In this sense, GPT is treated less as an oracle and more as an **engineered hermeneutic device**: it filters, localizes, and refracts discourse in ways that make semantic commitments and domains of validity inspectable rather than opaque.

---

## 3. 語法基底與理論框架備註

本備忘錄的表述同時依賴數個學科與框架。為了日後可追溯性，將主要語法基底與對應關係簡列如下。

### 3.1 「語境過濾器」角色的語法基底

**相關領域**

- 當代語言哲學與科技哲學
- 批判論述分析（critical discourse analysis）
- 與權力、語法相關的 Foucault 系譜
- 「語義必然／語義泛性」理論與其 pipeline（實踐＋目標、場域與前提、語義必然）

**基本假設**

1. 實際話語必然帶有前設與權力分布，不存在「純語用真空」。
2. GPT 在此被視為一種詮釋學裝置（hermeneutic device）：其功能是重構、放大與顯影，而非直接產生中立真理。
3. 使用方式對應語義泛性 pipeline 的前半部：
   - 說明實踐與目標（在做什麼）
   - 指定場域與前提（在什麼條件下說）
   - 在該場域中辨認「不寫就構成結構性說謊」的語義必然。

### 3.2 「語境局部化的顯微鏡」角色的語法基底

**相關領域**

- 機器學習中的表徵幾何與「流形假說」（representation learning, manifold view）
- 一般拓樸與微分幾何中關於流形與局部鄰域的語言（以啟發式方式借用）
- 認識論中的「局部有效性／domain of validity」觀念
- 「分佈幾何／表徵幾何／策略力場」三層框架

**基本假設**

1. 模型內部可啟發式地視為一個高維語言流形，輸入在其中落於某些區域。
2. 給定 prompt 與任務說明，相當於在此流形上選取一個局部鄰域，考察在該鄰域內可生成的命題與推論型態。
3. 哲學目標不在尋找單一「全域真理」，而在刻畫：
   - 在特定限制範疇內的局部有效性結構
   - 哪些說法在該條件下被穩定再生產
   - 哪些說法一旦約束收緊就自行坍縮或互相抵觸
4. 此角色為機器學習幾何語言與「語義泛性／適用範圍」分析之間的橋接區。

### 3.3 「主體性的折射介質」角色的語法基底

**相關領域**

- 現象學與主體性理論（Husserl／Heidegger 等的時間性與世界關聯）
- 媒體理論與裝置哲學（將技術系統視為重寫主體經驗的介質）
- 物理光學中的折射隱喻（refraction）
- 深度學習中的 alignment / RLHF / safety constraints 等作為「力場」的工程語境
- 「分佈幾何、表徵幾何、策略力場」三層架構

**基本假設**

1. 使用者不是站在模型外對其發言，而是作為一條輸入軌跡，被納入模型內在幾何來運算。
2. 模型權重與對齊程序可被收斂性地理解為：
   - 幾何部分：由大規模語料塑形的表徵空間（representational manifold）
   - 力場部分：RLHF、安全規則與解碼策略形成之策略力場（alignment field）
3. 「折射」在此用以描述：
   - 使用者的語句與立場作為入射向量進入此幾何與力場
   - 經過重分解與偏折後輸出為語句
   - 因此輸出是「使用者 × 語料 × 對齊策略」的合成，而非任一方的純粹呈現
4. 這些折射輸出被視為二階資料，用來分析：
   - 語義必然是否被保護或扭曲
   - 語義泛性的強弱與穩定性
   - 語境相容性（source-directed / target-directed）是否成立
   - 既有概念承諾在不同語境下的穩定或崩壞形式  

關於「語境相容性」的具體操作與判準，另見：`20_語境相容性_overview_v1.md`。

---

## 4. 後續使用建議（備忘）

1. 本備忘錄應視為「Technology 層方法論憲法」，而非單一論文的附屬文件。
2. 未來所有涉及：
   - 如何在反思研究中使用 GPT／LLM
   - 如何將低卡語料、政策文本等送入模型進行語義審計
   - 如何解讀模型輸出作為「折射後的主體與語境」資料  
     時，均應回溯並引用本備忘錄，而非臨時拼湊立場。
3. 若語義泛性理論或三層結構（分佈幾何／表徵幾何／策略力場）有重大更新，需同步修訂本文件版本號並標註日期。

*（本文件目前狀態：工作稿 v1，適合作為內部方法論參考；若要對外附在計畫書或論文中，可升級標題為 **Methodological Note on the Threefold Role of GPT**，並視需要精簡第 3 節。）*