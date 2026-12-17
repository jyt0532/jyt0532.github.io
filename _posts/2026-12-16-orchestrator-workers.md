---
layout: post
title: Agent Design Pattern(4) - Orchestrator-Workers
comments: True 
subtitle: agent design pattern - orchestrator-workers
tags: agentDesignPattern
author: jyt0532
date: 2026-12-16 13:00:00 -0800
---

以下文章是Stanford CS329Z(Engineering AI Agents)第六堂課 還有Anthropic的[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)的筆記

### 上集回顧

前三篇我們學了三種形狀

1.[Prompt Chaining]({{ site.url }}/2026/12/16/prompt-chaining/): 一步接一步

2.[Routing]({{ site.url }}/2026/12/16/routing/): 挑一條走

3.[Parallelization]({{ site.url }}/2026/12/16/parallelization/): 好幾條一起走

三個有一個共同點 **形狀是你寫程式的時候就決定好的** 要拆幾步 有哪幾條路 要同時跑哪幾件事 都寫死在程式裡

**Agent Design Pattern rule #0: 軟體開發的世界裡 唯一不變的真理就是需求一直在變 寫prompt也一樣**

### 新需求: 週報

老闆說 每個禮拜一早上 幫我把上週所有的email 依照專案整理成一份週報 每個專案寫三行重點

你想 這不就是Parallelization嗎 一個專案一條路 同時跑 最後合起來

那問題來了 **一共有幾條路?**

![Alt text]({{ site.url }}/public/orchestrator1.svg)

這週有兩個專案 官網改版跟年度預算 你寫了兩條路

下週突然多了三個 新客戶簽約 伺服器搬家 尾牙 你的程式只有兩條路 剩下三個專案的信 不是被丟掉 就是被硬塞進前兩個專案

你總不能每個禮拜一 早上先改程式吧

那把140封信全部丟進一個prompt 叫模型自己整理呢?

一來信太多 每個專案分到的注意力很少 二來第二堂課講過 context一長 中間的東西模型會看不到 寫出來的週報 一定有專案被漏掉

### 讓模型決定要分幾份

分幾份 寫程式的時候不知道 但 **看了這週的信 就知道了**

所以我們讓一個LLM先看一遍 決定要分成哪幾份 再一份一份派出去做

![Alt text]({{ site.url }}/public/orchestrator2.svg)

```python
# 第1步 Orchestrator 看這週的信 決定有哪些專案 每個專案是哪幾封信
plan = llm_plan(emails)      # 例如 [{"project": "官網改版", "email_ids": [3, 8, 15]}, ...]

# Gate 用程式檢查這份計畫
assert len(plan) <= 10                       # 專案數量要有上限
assigned = [i for p in plan for i in p["email_ids"]]
assert sorted(assigned) == list(range(len(emails)))   # 每封信剛好被分到一次 不能漏也不能重複

# 第2步 每個專案派一個Worker 同時跑 每個Worker只拿到自己那個專案的信
summaries = await asyncio.gather(*[
    llm_summarize_project(p["project"], [emails[i] for i in p["email_ids"]])
    for p in plan
])

# 第3步 Synthesizer 把所有專案的重點合成一份週報
report = llm_write_report(summaries)
```

這下high了

1.**這週幾個專案 就幾個Worker**: 程式不用改 下週多三個專案 Orchestrator自己會多分三份

2.**每個Worker都很專心**: 官網改版的Worker只讀那32封 不用讀另外100多封

3.**還是可以同時跑**: Worker之間互相不依賴 跟上一篇一樣用`asyncio.gather`

注意中間那個Gate 它做的事 就是 **檢查Orchestrator寫的那份計畫** 計畫是模型寫的 可能會錯 但下面這三種錯 程式數一數數字就抓得到 不需要讀懂信的內容

1.**專案數量爆炸**: 模型把每封信都當成一個專案 切出80個 → `len(plan)`超過上限10

2.**有信沒被分到**: 第139封被漏掉了 → 把所有專案的信號碼倒在一起排好 少了139 跟0到139對不上

3.**有信被分兩次**: 第15封同時分給兩個專案 → 倒在一起會有兩個15 一樣對不上

計畫沒通過Gate 就不派Worker出去

### Orchestrator-Workers

**由一個LLM(Orchestrator)看了輸入之後 決定要拆成哪些子任務**

**把子任務分派給好幾個LLM(Workers)去做**

**最後把所有結果合起來(Synthesizer)**

Anthropic的說法是 這適合那種 **你沒辦法事先預測需要哪些子任務** 的複雜工作 他們舉的例子是寫程式 改一個功能要動幾個檔案 每個檔案要怎麼改 都要看任務本身才知道

講者在課堂上舉的例子更誇張 「從零做一個Photoshop」 要做介面 要做調色盤 要做圖層 到底要拆成幾塊 你事先根本不可能知道

### 結構

![Alt text]({{ site.url }}/public/orchestrator3.svg)

- Orchestrator: 看了這次的輸入 決定要拆成哪些子任務 每個子任務要給什麼資料

- Workers: 每個Worker只做一個子任務 只拿到它需要的資料

- Synthesizer: 把所有Worker的結果合成最後的答案

- 你的程式: 檢查Orchestrator的計畫 照著計畫派工作 最後交給Synthesizer **整個流程的骨架還是你寫的** 只有「分成幾份 怎麼分」交給模型

### 優點

- **有彈性**: 輸入變了 分法就跟著變 不用改程式

- **每個Worker的context很乾淨**: 只放它那一份需要的東西 不會被不相關的資料淹沒

- **Worker可以同時跑**: 總時間不會隨著子任務變多而一直變長

### 缺點

- **Orchestrator可能分錯**: 漏掉一個專案 把一個專案拆成兩個 把兩個專案混成一個 後面的Worker做得再好也救不回來

- **花多少錢事先不知道**: 這週5個專案 下週可能50個 一定要設上限

- **比較難測試**: 前三篇的流程 每次跑形狀都一樣 這篇每次跑 形狀都可能不同 debug的時候要先看「這次Orchestrator分了什麼」

- **合起來可能有衝突**: 兩個Worker講同一件事 講法不一樣 Synthesizer要能處理

### 怎麼Apply

1.先問自己: 要分成幾份 能不能事先知道? 能的話 用上一篇的Parallelization就好 不需要這篇

2.Orchestrator的輸出要有固定格式 例如一個list 每一項寫清楚子任務是什麼 要給哪些資料

3.**計畫出來之後 先用程式檢查** 數量有沒有超過上限 有沒有漏掉 有沒有重複

4.每個Worker只給它需要的資料

5.**一定要設子任務數量的上限** 講者提到STORM也是這樣 要幾個觀點由模型決定 但程式裡有一個最大值

### 問問題時間

Q: 這跟Parallelization有什麼不一樣? 圖又長得一樣了

A: Anthropic自己也說兩個的圖長得幾乎一樣 差別只有一個 **彈性** Parallelization分幾條 是你寫死的 Orchestrator-Workers分幾條 是Orchestrator看了這次的輸入才決定的

講者的說法一樣 兩個都在分岔 但這個是LLM在動態決定要派幾個人出去

Q: 那這算workflow還是agent?

A: 站在中間 「分成幾份」是模型決定的 這點像agent 但分完之後 每個Worker做什麼 怎麼合起來 都是你寫死的流程 這點又像workflow

一個簡單的判斷方法 **模型做幾次決定**? 這篇的Orchestrator只在一開始決定一次 agent則是每做完一步 都要重新決定下一步

**Agent Design Pattern rule #5: 讓模型決定怎麼分 讓程式檢查分得對不對**

Q: Worker可以是一個agent嗎?

A: 可以 而且很常見 例如Claude Code派sub-agent去搜尋程式碼 每個sub-agent在自己的context裡做完 只回報一段摘要 這時候整個系統 其實已經是一個multi-agent系統了 那是第八堂課的主題

### 總結

| Pattern | 分幾條 誰決定 | 走幾條 |
|---|---|---|
| Routing | LLM挑一條 | 一條 |
| Parallelization | 你的程式寫死 | 全部 |
| Orchestrator-Workers | LLM看了輸入才決定 | 全部 |

這篇是前四篇裡面 第一個把「形狀」交給模型決定的Pattern 但交出去的只有「分成幾份」這一件事 其他的骨架還是你的

下一篇是這個系列的最後一篇 Evaluator-Optimizer: 一個寫 一個改 繞圈直到夠好為止
