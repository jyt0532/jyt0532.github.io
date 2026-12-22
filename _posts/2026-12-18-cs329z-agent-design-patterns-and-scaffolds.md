---
layout: post
title: "CS329Z 筆記 L6 - Agent Design Patterns & Scaffolds: 三類Agent設計模式"
comments: True 
subtitle: Workflow, Reasoning, Context三類設計模式
tags: cs329z
author: jyt0532
date: 2026-12-18 23:30:00 -0800
excerpt: 本篇文章介紹workflow跟agent的差別 以及三類設計模式 workflow patterns, reasoning/acting patterns, context management patterns
description: "Stanford CS329Z第六堂課筆記: workflow跟agent的差別 以及三類agent設計模式: 流程怎麼排 模型怎麼想怎麼做(ReAct, Reflexion) 每次給模型看什麼context"
---

這是Stanford CS329Z(Engineering AI Agents)的第六堂課: Agent Design Patterns & Scaffolds

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture06.pdf)重畫的 課程影片在[這裡](https://youtu.be/JC_pLC5EX_w) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/06-agent-design-patterns-and-scaffolds.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

做一個agent系統 要決定三件事: 任務怎麼切, **誰決定下一步**, 每一步看到什麼資訊

這堂課整理了三類設計模式 每一類回答其中一個問題

| 類別 | 回答的問題 |
| --- | --- |
| Workflow Patterns | 程式決定流程時 model call要怎麼排 |
| Reasoning/Acting Patterns | 模型決定流程時 它要怎麼想 怎麼做 |
| Context Management Patterns | 每一次呼叫模型時 要給它看什麼 |

> 設計模式是起點 不是照抄的食譜 要依自己的系統調整

### Workflow vs Agent

#### 控制流程在誰手上

![Alt text]({{ site.url }}/public/l06_spectrum.svg)

1.**Model**: 只是大系統裡的一小塊 例如單純呼叫一次模型

2.**Workflow / Compound AI System**: 流程寫在程式裡 例如Email分類器 新聞摘要

3.**Agent**: 流程由模型決定 例如客服agent coding agent

| | Workflow | Agent |
| --- | --- | --- |
| 誰決定下一步 | 程式 | 模型 |
| 怎麼應變 | 寫好的分支, 路線, 迴圈 | 看到結果再決定下一步 |
| 適合 | 結構清楚 會重複的任務 | 需要探索 要彈性決定的任務 |
| 例子 | 客服單: 分類 → 查政策 → 寫回覆草稿 | 客服單: 用工具自己去查 自己去解決 |

Workflow的優點是好預測, 好重現, 好debug Agent的優點是有彈性

![Alt text]({{ site.url }}/public/l06_wf_agent.svg)

左邊是workflow 每一步走哪條路是程式畫好的 就算`extract`裡面有呼叫模型 也只是在格子裡做事 右邊是agent 模型自己決定要不要呼叫工具 什麼時候結束

Note: 有呼叫LLM不代表就是agent 重點是 **模型被允許做哪些決定** 真實系統常常兩種混著用

### Workflow Design Patterns

流程由程式決定的時候 model call有五種常見的排法 來自[Anthropic的整理](https://www.anthropic.com/engineering/building-effective-agents)

| Pattern | 做什麼 | 什麼時候用 |
| --- | --- | --- |
| Prompt Chaining | 一步的輸出 接到下一步 | 任務可以拆成固定的幾步 |
| Routing | 先分類 再送到對應的路線 | 輸入分得出幾種類型 |
| Parallelization | 同時跑好幾個 再合起來 | 工作可以分開做 或同一件事想多做幾次 |
| Orchestrator-Workers | 一個模型拆子任務 分給worker | 事先不知道要拆成幾個 拆成什麼 |
| Evaluator-Optimizer | 一個產生 一個評分 不好就重來 | 評分標準講得清楚 |

<details markdown="1" class="example">
<summary>Prompt Chaining: 一步接一步</summary>

把大任務拆成幾個小步驟 上一步的輸出 當下一步的輸入 中間可以放一個 **Gate** 用程式檢查上一步的結果 不合格就直接結束

![Alt text]({{ site.url }}/public/l06_chaining.svg)

1.任務很複雜 拆開來每一步比較好做對

2.用延遲換準確度 步驟越多越慢

完整的例子看[Agent Design Pattern(1) - Prompt Chaining]({{ site.url }}/2026/12/16/prompt-chaining/)

</details>

<details markdown="1" class="example">
<summary>Routing: 先分類 再分流</summary>

先用一個LLM判斷輸入屬於哪一類 再送到專門處理那一類的prompt或模型

![Alt text]({{ site.url }}/public/l06_routing.svg)

1.不同類型用不同的處理方式 比一個prompt包山包海好

2.也可以省錢: 簡單的問題送給比較便宜的模型

完整的例子看[Agent Design Pattern(2) - Routing]({{ site.url }}/2026/12/16/routing/)

</details>

<details markdown="1" class="example">
<summary>Parallelization: 同時做 再合起來</summary>

好幾個LLM call同時跑 最後由Aggregator合起來 有兩種用法

![Alt text]({{ site.url }}/public/l06_parallel.svg)

1.**Sectioning**: 把**不同**的工作分開同時做 例如一個檢查問題安不安全 另一個同時回答問題

2.**Voting**: 把**同一件**工作做好幾次 再投票或彙整

每個call只專心處理一件事

完整的例子看[Agent Design Pattern(3) - Parallelization]({{ site.url }}/2026/12/16/parallelization/)

</details>

<details markdown="1" class="example">
<summary>Orchestrator-Workers: 一個人拆工作 分給大家</summary>

一個Orchestrator看了輸入之後 **當場決定**要拆成哪些子任務 分給worker做 最後Synthesizer合起來

![Alt text]({{ site.url }}/public/l06_orchestrator.svg)

跟Parallelization很像 差別是Parallelization的分工是事先寫死的 這裡的子任務是每次 **動態產生** 的 適合事先不知道要拆成幾個 拆成什麼的任務

完整的例子看[Agent Design Pattern(4) - Orchestrator-Workers]({{ site.url }}/2026/12/16/orchestrator-workers/)

</details>

<details markdown="1" class="example">
<summary>Evaluator-Optimizer: 一個寫 一個改</summary>

一個LLM產生答案 另一個LLM評分 不合格就附上回饋 退回去重寫 直到被接受

![Alt text]({{ site.url }}/public/l06_evaluator.svg)

要有用 需要三個條件

1.回饋講得清楚

2.評分的LLM有能力給出這種回饋

3.產生的LLM真的能照回饋改進

完整的例子看[Agent Design Pattern(5) - Evaluator-Optimizer]({{ site.url }}/2026/12/16/evaluator-optimizer/)

</details>

#### 真實系統是組合起來的

這五個可以組合 不用只選一個

<details markdown="1" class="example">
<summary>STORM: 給一個主題 寫出一篇維基百科式的文章</summary>

STORM的流程

1.先搜集相關主題的文章 從裡面找出幾個 **不同的觀點** 例如寫地震 可以從地質學家, 政治人物, 當地居民的角度

2.每個觀點 都讓一個「寫手」跟一個「專家」對話 寫手提問 專家去搜尋 整理出有來源的答案

3.先直接產生一份大綱草稿 再用這些對話跟資料 把大綱修好

對應到pattern: 整條是Prompt Chaining 多個觀點同時對話像Parallelization(也有點像Orchestrator-Workers) 寫手跟專家來回對話 接近Evaluator-Optimizer

結果: 拿掉大綱這一步 文章品質的分數明顯下降(ROUGE-1從45.82掉到26.77)

</details>

<details markdown="1" class="example">
<summary>Archon: 讓程式自己找出最好的組合</summary>

與其人工決定怎麼組合 Archon把它變成一個搜尋問題 給它目標benchmark, 呼叫次數的預算, 可用的模型, 可用的元件 它自己試出最好的組合

可用的元件有五種

| 元件 | 做什麼 |
| --- | --- |
| Generator | 產生候選答案 |
| Critic | 列出每個候選的優缺點 |
| Ranker | 挑出最好的幾個 |
| Fuser | 把多個候選合成一個 |
| Verifier | 檢查推理對不對 |

這些都是現成的LLM 用不同的prompt扮演不同角色 不是另外訓練的模型 結果是預算越多 分數越高 但呼叫越多也越貴

</details>

<details markdown="1">
<summary>停下來想一想: 客服系統</summary>

一個系統先把問題分成三類之一 再同時跑兩個獨立的檢查 最後寫回覆

Q: 用了哪幾個pattern?

A: Routing(分類) 加上Parallelization(兩個檢查同時跑)

</details>

### Reasoning/Acting Patterns

流程交給模型決定之後 新的問題是 **模型要怎麼決定下一步**

![Alt text]({{ site.url }}/public/l06_agents.svg)

工具給了還不夠 還要設計模型 **怎麼想 怎麼跟環境互動**

| Pattern | 下一個決定在哪裡做 | 多花的那一步換到什麼 |
| --- | --- | --- |
| ReAct | 每看到一個結果 模型重新決定一次 | 下一步可以根據新證據調整 |
| Reflexion / CRITIC | 失敗之後 用回饋修正下一次 | 有根據的回饋 讓下一次更好 |
| CodeAct | 用程式碼表達動作 | 迴圈跟計算一次寫完 |
| ReWOO / LLMCompiler | 先把計畫寫好 再執行 | 少呼叫幾次模型 互不相關的可以平行跑 |

<details markdown="1" class="example">
<summary>ReAct: 先想 再做 看結果 再想</summary>

模型每一步先寫想法(Thought) 再做動作(Action) 看到結果(Observation)之後 再決定下一步

例子: 問「除了Apple Remote 還有什麼能控制Apple Remote原本搭配的那個程式?」

1.想: 先查Apple Remote → 搜尋Apple Remote → 看到它原本是搭配Front Row這個程式

2.想: 那查Front Row → 搜尋Front Row → 看到Front Row也可以用鍵盤的功能鍵控制

3.回答: keyboard function keys

只推理不行動 可能建立在錯的假設上 只行動不推理 證據拿到了也不會用 ReAct兩個都要

原始論文發現 要另外訓練(fine-tune)模型才有最好的表現 現在的模型在訓練時 本來就會練習當agent 先想再做 到今天還是很常見

</details>

<details markdown="1" class="example">
<summary>Reflexion和CRITIC: 根據回饋修正</summary>

**Reflexion**: agent做失敗了 Evaluator給回饋 再由模型把這次的經驗寫成一段反省 下一次嘗試時放進context 模型的權重沒有變 學到的東西是用context帶過去的

結果: 試越多次越準 而且有用的是 **反省** 不是單純把上一次的紀錄塞回去

**但小心**: 叫模型在沒有新證據的情況下 自己檢查自己的答案 有研究發現準確度反而下降 Reflexion有用 是因為它的回饋來自環境或評分器

**CRITIC**: 再進一步 檢查的那一步可以 **呼叫外部工具** 例如搜尋, 計算機, 跑程式 先查證再修改

差別在於 **有查證的批評** 跟 **聽起來很有道理的第二意見**

</details>

<details markdown="1" class="example">
<summary>CodeAct: 用程式碼當動作</summary>

任務: 在美國, 日本, 德國, 印度四個國家裡 找出買某支手機最便宜的國家

**用JSON呼叫工具**: 一次只能呼叫一個工具 查德國匯率 → 查德國售價 → 換算含稅價 → 再換下一個國家 來回很多次

**用程式碼**: 一次寫完

```python
countries = ['USA', 'Japan', 'Germany', 'India']
final_prices = {}
for country in countries:
    exchange_rate, tax_rate = lookup_rates(country)
    local_price = lookup_phone_price("CodeAct 1", country)
    converted_price = convert_and_tax(local_price, exchange_rate, tax_rate)
    shipping_cost = estimate_shipping_cost(country)
    final_prices[country] = estimate_final_price(converted_price, shipping_cost)
most_cost_effective_country = min(final_prices, key=final_prices.get)
```

執行結果: Japan 904.0

迴圈, 變數, 取最小值 都是程式語言本來就會的 結果是成功率更高 來回的次數更少

Note: 這還是ReAct的迴圈 只是動作的形式從JSON變成程式碼 而且執行程式碼的環境 還是要限制能動什麼

</details>

<details markdown="1" class="example">
<summary>ReWOO: 先把計畫寫完 再執行</summary>

ReAct每看到一個結果 就要再問一次模型 ReWOO改成 **先規劃 再執行**

1.**Planner**: 一次寫好整個計畫 每一步的結果用代號存起來 後面的步驟直接引用代號

2.**Worker**: 照計畫呼叫工具 把代號填上真的結果

3.**Solver**: 拿計畫跟所有結果 寫出答案

```
Plan: 搜尋這個雞尾酒
#E1 = Wikipedia[The Hennchata]
Plan: 找出主要的成分
#E2 = LLM[這個雞尾酒的主要成分是什麼? 參考 #E1]
Plan: 搜尋這個成分
#E3 = Wikipedia[#E2]
Plan: 找出做這個干邑的酒廠
#E4 = LLM[做這個干邑的是哪家酒廠? 參考 #E3]
```

不用每一步都等模型重新想 所以 **用更少的token 拿到更高的準確度**

</details>

<details markdown="1" class="example">
<summary>LLMCompiler: 計畫變成可以平行的圖</summary>

跟ReWOO一樣先規劃 但多了兩件事

1.**平行執行**: 計畫是一張依賴圖 互不相關的步驟同時跑 例如問「Scott Derrickson跟Ed Wood是同一個國籍嗎?」 兩個人的搜尋可以同時做 ReAct要一個一個查

2.**動態重新規劃**: 執行完發現不對 可以回到規劃 重新產生計畫

結果: 這個例子快了1.8倍

Note: 現在的模型大多支援一次發出好幾個平行的tool call 這部分已經內建了 但先規劃再執行的想法 還是很有用 例如拿來安排sub-agent

</details>

### Context Management Patterns

agent跑久了 會累積一大堆東西: 指示, 對話, 撈回來的文件, 工具的結果, 自己做過的動作 每次呼叫模型時 要決定 **給它看哪些**

context越長 模型越容易漏看 用needle-in-a-haystack測試Claude 2.1 把一句話藏在很長的文件裡 文件越長 越常找不到

兩個原則

1.**Focus the Context**: 只放這次任務需要的 整段歷史不用每次都放 放太多就是context bloat

2.**Preserve Continuity**: 要求, 目標, 限制, 進度 不能弄丟 實務上也代表盡量不要改動context前面的內容 因為模型會把算過的前段存起來重用(KV cache) 前面一改 後面就要全部重算

| Pattern | 一句話 |
| --- | --- |
| Persistent Event Log | 完整紀錄存起來 每次從紀錄重建要給模型看的內容 |
| Memory Offloading | 把資訊存到外面 context裡就可以刪掉 |
| Compaction | 把前面的歷史摘要成一小段 |
| Observation Masking | 把舊的工具結果藏起來或截短 |
| Context Isolation | 交給sub-agent 每個只看自己需要的 |

<details markdown="1" class="example">
<summary>Persistent Event Log: 紀錄跟給模型看的分開</summary>

OpenHands把每一個動作跟觀察 都當成一個事件存起來 這份紀錄只會往後加 不會改

每次要呼叫模型 再從這份紀錄 **重建** 這次要給模型看的內容 例如篩掉不用給模型的事件 轉成訊息格式

1.給模型看的內容可以一直調整 但發生過的事完整保留

2.外部的監控 可以直接看這份紀錄 不用塞進模型的context

</details>

<details markdown="1" class="example">
<summary>Memory Offloading: 存到外面 context就能刪</summary>

把有用的資訊寫到記憶或檔案裡 context裡就可以把原本的對話刪掉 需要的時候再拿回來

例如MemGPT 使用者說男友James幫他烤了生日蛋糕 模型把「生日是2/7」「男友叫James」寫進記憶 之後聊到Six Flags 再去搜尋舊對話

風險在於 **之後找不找得回來**

</details>

<details markdown="1" class="example">
<summary>Compaction: 把前面摘要起來</summary>

叫LLM把前面幾輪的推理, 動作, 觀察 摘要成一小段 用更少的token代表前面的歷史 摘要這件事本身也可以讓agent來做

風險在於 **摘要有沒有留住之後需要的東西** 例如「刪信之前先問我」這種要求

</details>

<details markdown="1" class="example">
<summary>Observation Masking: 把舊的工具結果藏起來</summary>

agent的context裡 大部分都是工具回傳的結果 一個coding agent的token裡 Observation佔了83.9% Reasoning 9.6% Action 6.5%

所以不用叫LLM摘要整段歷史 直接把 **舊的Observation** 換成一個短短的標記就好 推理跟動作保留

![Alt text]({{ site.url }}/public/l06_masking.svg)

(a)是原本的 (b)把Observation 1, 2換成Mask (c)是把前兩輪摘要成Summary 1

結果: 成本比較低 解題率沒有變差 特別適合coding agent 因為它的工具結果常常很長

Note: 改了前面的內容 後面就要全部重算(KV cache失效) 所以可以每隔幾輪才遮一次 不用每次都改 舊的結果如果可能還會用到 要留一份查得到的

</details>

<details markdown="1" class="example">
<summary>Context Isolation: 交給sub-agent</summary>

把子任務交給sub-agent 每個sub-agent有自己的context 只看自己那份工作需要的東西 做完只把結果交回來 而且可以平行跑

相關的做法是 **Progressive Disclosure** 不用一開始就把所有工具跟說明放進prompt 例如skill檔 一開始只放名字跟描述 需要時才讀整份

兩者的差別: sub-agent是把不同agent的context分開 progressive disclosure是控制 **什麼時候** 把東西放進同一個agent的context

</details>

這五個可以一起用 例如先把知識存到記憶 再壓縮context 或用event log重建context 同時把舊的工具結果截短 真實系統通常是好幾個一起用

另一種分法是看你對context做什麼: **Write**(寫到外面), **Select**(挑進來), **Compress**(壓縮), **Isolate**(隔開)

<details markdown="1">
<summary>停下來想一想: 兩萬行的log</summary>

agent手上有一份兩萬行的工具結果 跟使用者一條「做任何動作之前要先經過我同意」的規定

Q: 哪個可以遮掉? 哪個一定要留在模型看得到的地方?

A: 兩萬行的工具結果可以遮掉 但原文要另外存一份查得到 使用者的規定一定要一直留在context裡 不能被遮掉或摘要掉

</details>

### 結論

1.先問控制流程在誰手上: 程式決定的是workflow 模型決定的是agent 真實系統常常兩個混用

2.Workflow Patterns有五個: Prompt Chaining, Routing, Parallelization, Orchestrator-Workers, Evaluator-Optimizer 可以組合 例如STORM

3.Reasoning/Acting Patterns有四組: ReAct(先想再做), Reflexion/CRITIC(根據有根據的回饋修正), CodeAct(用程式碼當動作), ReWOO/LLMCompiler(先規劃再執行)

4.Context Management Patterns有五個: Persistent Event Log, Memory Offloading, Compaction, Observation Masking, Context Isolation 兩個原則是Focus the Context, Preserve Continuity

