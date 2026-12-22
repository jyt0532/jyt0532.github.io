---
layout: post
title: "CS329Z 筆記 L4 - Tool Use & Function Calling: 讓LLM學會用工具"
comments: True 
subtitle: 讓LLM學會用工具
tags: cs329z
author: jyt0532
date: 2026-12-19 22:00:00 -0800
excerpt: 本篇文章介紹LLM為什麼需要工具 模型怎麼學會用工具 工具變多之後怎麼辦 標準化的工具介面REST, function calling, MCP 以及怎麼評估工具用得好不好
description: "Stanford CS329Z第四堂課筆記: LLM為什麼需要工具 模型怎麼學會用工具 工具變多之後怎麼辦 三種標準介面REST, function calling, MCP 以及怎麼評估工具用得好不好"
---

這是Stanford CS329Z(Engineering AI Agents)的第四堂課: Tool Use & Function Calling

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)重畫的 課程影片在[這裡](https://youtu.be/s0S38lz6O7M) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/04-tool-use.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

整堂課一句話

> 早期 我們訓練模型去學會用工具 現在 我們把工具描述成標準格式 支援工具呼叫的模型讀了就能用

| 部分 | 回答的問題 |
| --- | --- |
| 為什麼需要工具 | 模型做不到什麼? |
| 怎麼學會用工具 | Toolformer, ToolkenGPT 怎麼教模型呼叫工具? |
| 工具變多之後 | ToolLLM, Gorilla 幾千個API(讓程式呼叫另一個服務的介面)怎麼選 怎麼寫對? |
| 標準介面 | REST, Function Calling, MCP 怎麼不用訓練就能接工具? |
| 評估 | 怎麼知道工具用得好不好? |

上一堂講的RAG(先撈出相關文件 再交給模型回答) 本身就是一種工具: 檢索 從RAG到工具 是能做的事變多了 不是二選一

### 為什麼LLM需要工具

GPT-4可以解很難的數學題 但多位數乘法 位數一多準確率就崩 邏輯謎題跟動態規劃也一樣 **步驟一多就錯** 模型還是很有能力 只是步驟很多的事 交給工具做比較可靠

LLM的限制有三類 每一類都有對應的工具

| LLM的限制 | 例子 | 交給什麼工具 |
| --- | --- | --- |
| **算不出來** | 大數乘法, 多步推理, 需要精確的操作 | 計算機, 程式直譯器, 驗證器 |
| **沒看過** | 冷門知識, 訓練截止後的事, 公司內部資料 | 網路搜尋, 即時API, RAG |
| **碰不到** | 要讀或改外部系統: 資料庫, 訂單, 瀏覽器, 實體裝置 | 資料庫查詢, 瀏覽器, 感測器 (透過後面講的function calling或MCP接上) |

第三類特別重要 使用者說要取消訂單 模型回一句「已經幫你取消了」 資料庫並不會自己更新 一定要有一個能對外執行的介面 所以工具不只補知識 還讓agent(會自己決定呼叫哪個工具的LLM系統)可以 **改變外面的世界**

#### 一次工具呼叫發生了什麼

> 工具是外部程式的函式介面 模型只負責寫出要呼叫什麼, 參數是什麼 真正執行的是外面的程式

使用者問 `17,423 × 892 是多少`

1.**模型寫出呼叫**: 不自己算 寫出 `calculate(17423 * 892)` 這時候 **還沒有任何計算發生**

2.**外面的程式執行**: 檢查有沒有這個工具, 參數對不對 真的去算 拿到 `15541316`

3.**模型讀結果回答**: 結果放回模型看得到的地方 模型回答 `15,541,316`

模型寫出來的工具呼叫只是一串文字 不保證型別跟格式對 還可能幻覺出不存在的函式名稱或參數 所以第2步的檢查很重要 **不能因為長得像程式碼 就放心執行**

<details markdown="1">
<summary>停下來想一想: 匯率換算</summary>

agent要先查今天的匯率 再算出總價

Q: 它需要哪兩類工具?

A: 「沒看過」那類(即時API或搜尋 查今天的匯率) 跟「算不出來」那類(計算機 算總價)

</details>

### 怎麼讓模型學會用工具

模型要學會四件事: **什麼時候** 該用工具, 用 **哪一個**, 參數 **怎麼填**, 結果 **怎麼用**

這部分的兩個做法 共同點是 **都要訓練**

| 做法 | 一句話 |
| --- | --- |
| Toolformer | 模型不動 改訓練資料: 在句子裡插入有幫助的API呼叫 |
| ToolkenGPT | 每個工具變成一個新的字 模型挑到它就去呼叫工具 |

<details markdown="1" class="example">
<summary>Toolformer: 留下有幫助的呼叫</summary>

重點: **模型本身完全不動 改的是訓練資料**

把API呼叫直接寫進訓練用的句子裡 例如

```
Out of 1400 participants, 400 (or [Calculator(400 / 1400) → 0.29] 29%) passed the test.
```

模型照平常的方式學猜下一個字 讀過夠多這種句子 就順便學會 **寫到這裡 該插一個呼叫**

上線時 模型自己寫出 `[Calculator(400 / 1400)` → 主程式停下來 真的去算 → 把 `→ 0.29]` 接回去 → 模型繼續往下寫

問題是 這種插好呼叫的句子 沒有人有現成的 所以讓模型自己造 分三步

1.**取樣**: 給幾個示範 讓模型在一般的句子裡 找可以插呼叫的位置 寫出候選呼叫

2.**執行**: 真的去呼叫 拿到結果

3.**過濾**: 算一個usefulness分數 超過事先設好的門檻(這裡假設是1.0) 才算 **有幫助** 寫進訓練資料

什麼叫有幫助? 用一個例子

原句是 `Pittsburgh is known as the Steel City.`

模型想在 `Pittsburgh is known as` 後面插一個問答工具(QA)的呼叫

我們比較三種情況下 模型猜後面的 `the Steel City` 有多難 用loss衡量(模型猜錯程度的分數 猜得越準 loss越低)

| 情況 | 模型看到的前文 | loss |
| --- | --- | --- |
| A 完全不呼叫 | `Pittsburgh is known as` | 2.5 |
| B 呼叫了 但不給結果 | `Pittsburgh is known as [QA("What other name is Pittsburgh known by?")]` | 2.1 |
| C 呼叫了 也給結果 | `Pittsburgh is known as [QA("What other name is Pittsburgh known by?") → Steel City]` | 0.8 |

```
usefulness = min(A, B) − C = min(2.5, 2.1) − 0.8 = 1.3
```

1.3超過門檻1.0 這個呼叫留下來

為什麼要有B? 因為光是多了那串問句 模型就比較好猜了(2.5降到2.1) 這跟工具無關 我們要量的是 **工具回傳的結果本身** 有沒有幫助 loss越低越好 所以拿C跟A, B裡比較低的那個比

原文後面不是已經寫了the Steel City嗎? 因為這是在 **造訓練資料** 正是知道答案 才能打分數 上線時就沒有答案可以看了

反過來 插一個「Pittsburgh在哪個國家」 工具回答United States也是對的 但對猜the Steel City沒幫助 這個呼叫就被丟掉 **工具答對 跟這次呼叫有用 是兩件事**

結果: 6B(60億個參數)的Toolformer 數學題答對率37.7% 贏過175B的GPT-3(14.7%) 小30倍的模型 會用計算機就贏了

代價: 訓練時要真的去打API 伺服器掛了或回傳格式錯了 都會影響

</details>

<details markdown="1" class="example">
<summary>ToolkenGPT: 把工具當成一個字</summary>

Toolformer要拿造好的資料重新訓練整個模型(fine-tune) 想加一個新工具 就要再造資料 再訓練一次整個模型 很貴

ToolkenGPT的想法: 模型是一個token(模型處理文字的單位)一個token往下寫 那就 **把每個工具變成一個新的token** 叫toolken(tool + token)

模型的字典其實是一張大表 一列一個字 每列是一排代表這個字的數字(embedding) 模型讀完前文 算出「接下來想說什麼」 拿去跟每一列比 最像的就是下一個字

ToolkenGPT在這張表的最後面 **每個工具多加一列** 挑下一個字時 工具跟一般的字一起比 例如 `[square]` 分數最高 就代表模型想用算平方的工具

挑到toolken之後

1.暫停生成 切換到工具模式

2.在工具模式裡 照示範填參數 例如 `square(16)`

3.工具執行 回傳 `256`

4.`256`放回文字 繼續寫「the area is 256 square feet」

怎麼訓練? 把原句的答案位置換成toolken

| | the | area | is | 2 | 5 | 6 | square | feet |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 訓練目標 | the | area | is | `[square]` | `[N/A]` | `[N/A]` | square | feet |

在答案出現的位置 改成要猜`[square]` 答案剩下的字標`[N/A]`不算loss 因為那是工具會給的

最大的好處: **只訓練新加的那幾列** 模型本體完全不動 所以加新工具很便宜 論文用到234個工具

</details>

<details markdown="1">
<summary>停下來想一想: 留不留</summary>

Toolformer取樣到一個呼叫 算出來 A(不呼叫) = 1.8, B(呼叫但不給結果) = 1.7, C(呼叫也給結果) = 1.6 門檻是1.0

Q: 這個呼叫會被留下來當訓練資料嗎?

A: 不會 usefulness = min(1.8, 1.7) − 1.6 = 0.1 小於門檻1.0 結果幾乎沒幫上忙

</details>

### 工具變多之後

Toolformer只有5個工具 ToolkenGPT有234個 但真實世界的API有上萬個 工具一多 會出現兩個新問題

1.**找不到**: 上萬個API 不可能全部塞進prompt(給模型的輸入) 怎麼找出這次用得到的那幾個?

2.**寫不對**: 找到了 函式名稱跟參數也可能寫錯 甚至呼叫一個不存在的API

ToolLLM跟Gorilla是 **同時期 各自發展** 的兩個做法 都會先檢索API文件 再寫呼叫 只是側重不同

| 做法 | 規模 | 側重 |
| --- | --- | --- |
| ToolLLM | 16,000多個真實API | 找到對的API 而且一次任務可以呼叫好幾次 |
| Gorilla | 約1,600個API | 參考文件把呼叫寫對 不要幻覺 |

<details markdown="1" class="example">
<summary>ToolLLM: 先檢索 再呼叫</summary>

1.**ToolBench**: 收集16,000多個真實API 產生指令跟解法 當訓練跟評估資料

2.**ToolLLaMA**: 用這些資料fine-tune的LLaMA

3.**API Retriever**: 新指令進來 先撈出相關的幾個API 模型只看這幾個 可以來回呼叫好幾次再回答

跟上一堂的RAG一樣 先找出有用的子集 再讓模型用 風險也一樣: retriever沒撈到 模型就永遠看不到那個API

</details>

<details markdown="1" class="example">
<summary>Gorilla: 照文件寫 但不要盲目相信文件</summary>

問題: 模型寫出來的API呼叫看起來很合理 但參數不存在 甚至整個library都錯

Gorilla收集了Hugging Face, PyTorch Hub, TensorFlow Hub的1,645個API 每個都有名稱, 參數, 範例, 說明 再用GPT-4產生「指令 → 正確API呼叫」的訓練資料

重點是 **retrieval-aware training**: 訓練時也附上撈回來的API文件 有些相關 有些不相關 但答案永遠是正確的呼叫 模型學會 **文件對就用 不對就忽略** API一直在改 不可能一直重新訓練 這樣只要換文件就好

怎麼檢查寫對沒? 把呼叫轉成語法樹(AST) 跟API清單比對 有兩種錯

1.**Hallucination**: 呼叫一個 **不存在** 的API

2.**Error**: API存在 但 **用錯了** 例如參數錯

一個呼叫可以是合法的Python 但兩種檢查都沒過

</details>

| 做法 | 工具怎麼表示 | 訓練什麼 | 工具數量 |
| --- | --- | --- | --- |
| Toolformer | 文字裡的API呼叫 | 整個模型 | 5 |
| ToolkenGPT | 每個工具一個特殊的字 | 只有工具的那幾列 | 234 |
| ToolLLM | 一步步的「想 → 呼叫 → 看結果」紀錄 | ToolLLaMA(檢索器另外搭配) | 16,000多 |
| Gorilla | API呼叫的程式碼 | 模型(可搭配撈回來的文件) | 約1,600 |

前兩個是一個接一個改進 後兩個是工具變多之後兩條平行的路

<details markdown="1">
<summary>停下來想一想: 兩種錯</summary>

Q: 呼叫一個不存在的API 跟 呼叫存在的API但參數錯 在Gorilla的評估裡分別叫什麼?

A: 前者是hallucination 後者是error

</details>

### 標準介面: 不訓練 改成描述工具

前面四個都要訓練模型 但API每天都在增加 不可能每次都重新訓練 所以換一個想法 **不改模型 把工具描述成標準格式** 支援工具呼叫的模型讀了就能提出呼叫 但還是可能選錯或填錯

![Alt text]({{ site.url }}/public/l04_interfaces.svg)

| 介面 | 例子 | 誰在用 |
| --- | --- | --- |
| REST API(程式直接呼叫服務) | `GET /v1/current?city=Stanford` | 程式直接打天氣服務 |
| Function Calling(模型提出要呼叫哪個工具) | 模型提出 `get_weather` 參數 `{"city":"Stanford"}` | 主程式檢查參數 執行 把結果給模型 |
| MCP(應用程式在執行時發現並呼叫工具服務) | `tools/list` 列出工具 `tools/call` 呼叫 | 主程式在執行時才發現有哪些工具 |

這三個不是互相取代 是可以疊在一起的: 一個MCP server提供`get_weather`工具 它裡面再去打天氣的REST API

<details markdown="1" class="example">
<summary>MCP: Host, Client, Server</summary>

![Alt text]({{ site.url }}/public/l04_mcp.svg)

1.**Host**: AI應用程式本身

2.**MCP Client**: Host裡面負責一條連線 處理握手, 列工具, 轉送呼叫

3.**MCP Server**: 提供工具 可以在本機(檔案系統, 資料庫) 也可以在遠端(例如Sentry)

Note: 圖上4個client是4條連線 不是4個使用者 兩條連線可以接同一個server

使用分兩步

1.**Discover**: `tools/list` 拿到每個工具的名稱, 說明, 參數格式

2.**Execute**: `tools/call` 指定工具 照格式給參數 結果經過Host回到模型

MCP只標準化 **怎麼發現 怎麼呼叫** 要接哪些server, 給模型哪些工具, 某個呼叫該不該執行 還是Host決定 參數格式對 不代表這個呼叫被允許

</details>

<details markdown="1" class="example">
<summary>Inbound vs Outbound: 兩道門</summary>

課程管理系統(LMS)有REST API: `GET /assignments` 讀取作業, `POST /grade` 寫入成績 把它包成MCP server 這兩個操作就變成agent可以呼叫的工具 問題是 任何人都能寫agent連上來 打分數這種工具不該人人都能用

所以有 **兩道門 兩把鑰匙**

![Alt text]({{ site.url }}/public/l04_auth.svg)

| 門 | 鑰匙 | 回答的問題 |
| --- | --- | --- |
| Agent → MCP server (inbound) | `AGENT_TOKEN` | **誰** 可以用這個server? |
| MCP server → LMS (outbound) | `LMS_TOKEN` | 這個server **可以對LMS做什麼**? |

兩把鑰匙都對 也不代表每個動作都該自動執行 打分數這種會改資料的工具 還是可以要求先驗證或給人確認

</details>

### 評估工具用得好不好

呼叫格式對 只是成功的一小部分 三套評測(benchmark 用來比較系統表現的一組測試)看的角度不一樣

| Benchmark | 考什麼 | 怎麼判對錯 |
| --- | --- | --- |
| BFCL | 選對函式, 一次呼叫好幾個, 沒有適合的就不要呼叫 | 比對呼叫的語法樹, 實際執行, 或看執行後的狀態 |
| ToolBench / ToolEval | 用大量真實API完成指令 單一或多個工具 | 自動評審判斷有沒有完成 |
| τ-bench | 跟模擬的使用者對話 用工具 而且要遵守規定 | 最後的資料庫狀態 跟正確的目標狀態比 |

<details markdown="1" class="example">
<summary>BFCL: 有時候正確答案是不要呼叫</summary>

使用者要算乘法 但手上只有 `add(a, b)` 題目設定是沒有適合的工具 這時候自己編一個`mult` 或硬塞給`add` 都是錯的 **正確答案是不呼叫**

另一題需要呼叫兩次`add` 只選對函式一次 還是不完整

</details>

<details markdown="1" class="example">
<summary>τ-bench: 對話結束後 資料庫對不對</summary>

航空公司的例子: 使用者要改航班 agent查了訂位 發現是basic economy不能改 告訴使用者可以取消 使用者說那就取消 agent才呼叫取消

好的評估要看三件事: 有沒有 **遵守規定**, 有沒有跟著 **使用者更新的要求**, 最後的 **訂位狀態** 對不對 不是只看`cancel_reservation`參數格式對不對

</details>

#### pass^k: 同一題跑好幾次

同一題跑好幾次 有兩種算法

1.**pass@k**: k次裡 **至少一次** 成功

2.**pass^k**: k次 **全部** 成功

假設agent每次跑 成功的機率都是p 而且每次互相獨立 那真正的值就是

```
pass^k = p^k
pass@k = 1 − (1 − p)^k
```

例如p = 0.75 pass^2 = 0.75 × 0.75 = 0.5625 pass@2 = 1 − 0.25 × 0.25 = 0.9375

問題是 **我們不知道p** 手上只有跑過的紀錄 所以要從紀錄去估

一題跑了4次 3次成功 1次失敗 把這4筆紀錄想成袋子裡有3顆白球(成功) 1顆黑球(失敗) 從裡面摸2顆 **不放回**

為什麼不放回? 因為同一筆紀錄不能用兩次 放回去就可能把同一次成功算兩遍 等於假裝跑了兩次 其實只跑一次 估出來會偏高

C(n, k)是從n個裡選k個的方法數 例如C(4,2)=6 C(3,2)=3 C(1,2)=0

```
pass^2 ≈ 摸到2顆都是白球的機率 = C(3,2) / C(4,2) = 3 / 6 = 0.5
pass@2 ≈ 1 − 摸到2顆都是黑球的機率 = 1 − C(1,2) / C(4,2) = 1 − 0 / 6 = 1
```

只有1顆黑球 不可能摸到2顆黑 所以pass@2是1 看起來很完美 但pass^2只估出0.5 代表 **從紀錄裡隨便挑兩次 有一半的機會不是兩次都成功**

最後再對所有題目取平均 使用者不會為了同一件事試好幾次 所以 **pass^k比較接近使用者感受到的可靠度**

<details markdown="1">
<summary>停下來想一想: 5次4次</summary>

一題跑了5次 4次成功

Q: 從這5筆紀錄估 pass^2是多少?

A: C(4,2) / C(5,2) = 6 / 10 = 0.6

</details>

#### 會怎麼壞掉

| 範圍 | 例子 | 要檢查的 |
| --- | --- | --- |
| 單一呼叫 | 選錯工具, 不需要卻呼叫, 參數亂編, 型別或單位錯, 呼叫不存在的API | 需要這個工具嗎? 它存在嗎? 參數對嗎? |
| 多步驟 | 跳過前置步驟, 順序錯, 同一個失敗的呼叫一直重試 | 有沒有先拿到需要的資訊? 出錯有沒有處理? |
| 整段對話 | 違反規定, 自己猜使用者要什麼, 這次過了下次失敗 | 該問的有沒有問? 最後狀態對嗎? 每次都成功嗎? |

### 結論

1.LLM需要工具有三個原因: 算不出來, 沒看過, 碰不到 模型只寫出呼叫 真正執行的是外面的程式

2.學會用工具的兩個做法: Toolformer(改訓練資料 句子裡插入有幫助的呼叫), ToolkenGPT(工具變成新的字 只訓練那幾列)

3.工具變多之後的兩條平行的路: ToolLLM(先檢索 再呼叫), Gorilla(照文件寫 分辨hallucination跟error)

4.標準介面有三種 可以搭配使用: REST, Function Calling, MCP 不用重新訓練 但該不該執行還是主程式決定

5.評估要看呼叫, 過程, 最後狀態 而且要用pass^k看可靠度
