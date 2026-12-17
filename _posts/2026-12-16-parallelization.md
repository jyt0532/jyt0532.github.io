---
layout: post
title: Agent Design Pattern(3) - Parallelization
comments: True 
subtitle: agent design pattern - parallelization
tags: agentDesignPattern
author: jyt0532
date: 2026-12-16 12:00:00 -0800
---

以下文章是Stanford CS329Z(Engineering AI Agents)第六堂課 還有Anthropic的[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)的筆記

### 上集回顧

[第一篇]({{ site.url }}/2026/12/16/prompt-chaining/)用Prompt Chaining 把一件複雜的事拆成好幾步

[第二篇]({{ site.url }}/2026/12/16/routing/)用Routing 先分類 再把不同種類的email送到不同的流程

老闆用了一陣子 很滿意 然後

**Agent Design Pattern rule #0: 軟體開發的世界裡 唯一不變的真理就是需求一直在變 寫prompt也一樣**

### 新需求一: 詐騙信

某天老闆收到一封「您的帳戶已被凍結 請點此連結重新驗證」 我們的系統很盡責 把它分類成帳單 還幫他記了一筆帳

老闆說 以後先幫我檢查是不是詐騙信 是的話直接丟掉

很簡單嘛 在Router前面加一步

```python
if llm_is_phishing(email):     # 3秒
    return "詐騙信 丟掉"
return route_and_handle(email) # 4秒
```

但這樣 **每一封信都多等了3秒** 一天幾百封信 而且詐騙信其實很少 絕大部分的信 都白白多等了這3秒

那把檢查塞進Router的prompt裡呢? 一次呼叫順便問「是不是詐騙」

不行 還記得第一篇的rule #1嗎 一次呼叫只做一件事 檢查詐騙跟分類信件 是兩件完全不同的事 塞在一起 兩件都做不好

### 同時做就好了啊

仔細想想 「檢查是不是詐騙」跟「處理這封信」 **兩件事互相不需要對方的結果** 那為什麼要排隊?

![Alt text]({{ site.url }}/public/parallelization1.svg)

兩件事一起開始 總時間只要等最慢的那一個 4秒

詐騙檢查的結果出來 如果是詐騙 就把另一邊處理好的結果直接丟掉

```python
import asyncio

phishing, result = await asyncio.gather(
    llm_is_phishing(email),       # 這兩個同時跑
    route_and_handle(email),
)
if phishing:
    return "詐騙信 丟掉"          # 白做的那一邊 結果不用
return result
```

你可能會想 處理詐騙信的那4秒不就白做了? 對 但詐騙信很少 用少數幾封信的浪費 換所有正常信件都不用多等3秒 很划算

而且這兩件事都還是 **只做一件事** 詐騙檢查的prompt只管詐騙 處理信件的流程只管處理信件

講者在課堂上舉的就是同一種例子 聊天機器人一邊判斷使用者的問題安不安全 一邊就開始產生回答 判斷出來是不安全的 就不把回答秀出來 Anthropic也說 這樣分開做 通常比叫一個LLM同時做安全檢查跟回答還要好

### 新需求二: 帳單金額不能錯

又過了一陣子 老闆發現 有一筆帳單 1280元被記成128元

老闆說 其他的錯我可以忍 錢的事不能錯

你沒辦法保證模型每次都對 練習的時候我們看過很多次了 同一個問題問三次 模型可能有一次給你不一樣的答案

那就 **問它三次** 多數決

![Alt text]({{ site.url }}/public/parallelization3.svg)

```python
from collections import Counter

answers = await asyncio.gather(
    llm_extract_amount(email),
    llm_extract_amount(email),
    llm_extract_amount(email),
)
amount, votes = Counter(answers).most_common(1)[0]
if votes < 3:
    return "三次答案不一樣 交給人確認"   # 錢的事 寧可多問一次
return amount
```

三次都是1280 很有把握 有一次不一樣 就交給人看 這比只問一次 然後默默記錯帳好太多了

### 兩種Parallelization

你應該發現了 上面兩個需求 用的是兩種不一樣的平行

1.**Sectioning 分工**: 把 **不同的事** 拆開 同時做 例如一邊檢查詐騙 一邊處理信件

2.**Voting 投票**: 把 **同一件事** 做好幾次 再把結果合起來 例如帳單金額問三次

### Parallelization

**讓好幾個LLM呼叫同時跑**

**再由程式把它們的結果合起來**

**跑哪幾條 是你事先寫死的 每一條都會跑**

Anthropic給的使用時機是兩種 一種是拆開的子任務可以同時跑 為了速度 另一種是需要好幾個角度或好幾次嘗試 為了更有把握的答案 剛好對應Sectioning跟Voting

Anthropic還提到一點 跟第一篇的rule #1是同一個道理 一個任務要考慮很多面向的時候 每個面向分開用一次呼叫 模型通常做得比較好 因為每次呼叫都能專心看一件事

### 結構

![Alt text]({{ site.url }}/public/parallelization2.svg)

- 你的程式: 事先決定要分成哪幾條 每一條都會跑

- LLM Call: 每一條各自做自己的事 Sectioning的話每一條做不同的事 Voting的話每一條做一樣的事

- Aggregator: 把結果合起來 通常是程式 不是LLM 例如「有一個說是詐騙就擋下來」「多數決」「全部一樣才採用」

### 優點

- **快**: 互相不依賴的事同時做 總時間是最慢的那一條 不是全部加起來

- **每一條都很專心**: 一次呼叫只看一個面向

- **更有把握**: Voting用多做幾次 抓出模型偶爾的失誤

### 缺點

- **貴**: 錢是全部加起來的 Voting問三次就是三倍的錢 Sectioning就算結果被丟掉 錢也付了

- **合起來不一定簡單**: 三個答案都不一樣怎麼辦? 兩個說是詐騙 一個說不是 要聽誰的? 這個規則要你事先想清楚

- **只能拆互相不依賴的事**: 如果B要用到A的結果 就不能同時做

- **Voting救不了穩定的錯**: 如果模型每次都錯在同一個地方 問三次 三次都錯得一模一樣 多數決只會讓你更有信心地拿到錯的答案

最後一點我自己練習的時候就看過 給小模型三個工具 問它「Say hello」 它三次都呼叫了搜尋 三次一模一樣 這時候投票 就會投出「要呼叫搜尋」 Voting只能抓 **偶爾的失誤** 抓不到 **一直犯的錯**

### 怎麼Apply

1.先畫出每一件事需要誰的結果 **沒有箭頭連在一起的 就可以同時做**

2.要快 用Sectioning 要有把握 用Voting

3.**彙整的規則要事先寫好** 而且要決定意見不一致的時候怎麼辦 重要的事 不一致就交給人

4.算一下錢 Voting問N次就是N倍的錢 只用在錯了代價很高的地方 像是錢 安全

### 問問題時間

Q: 這跟Routing有什麼不一樣? 圖看起來幾乎一樣

A: 差在兩件事 **走幾條** 跟 **誰決定**

| | Routing | Parallelization |
|---|---|---|
| 走幾條 | 只走其中一條 | 每一條都走 |
| 誰決定走哪條 | LLM看了輸入才決定 | 你的程式事先寫死 |

講者在課堂上特別強調這個差別 Routing是LLM在決定 Parallelization是你設計的workflow本來就會分岔

Q: 現在的模型不是可以一次呼叫好幾個工具嗎? 那算不算Parallelization?

A: 很像 但差在誰決定 模型自己一次提出好幾個工具呼叫 是 **模型** 決定要平行的 這篇講的是 **你的程式** 決定要平行的

模型自己決定 就有可能決定錯 我練習的時候看過一個小模型 要算「台北人口除以紐約人口」 它一口氣同時呼叫「查台北 查紐約 相除」 可是相除要用到前兩個的結果 根本不能同時做 它還沒拿到人口 就先拿1去除

所以哪些事可以同時做 能寫死的 就寫死在程式裡

**Agent Design Pattern rule #4: 互相不依賴的事 不要排隊**

Q: Voting一定要問一模一樣的prompt嗎?

A: 不一定 Anthropic的例子反而是用 **不同的prompt** 例如找程式碼的資安漏洞 用好幾個不同的prompt分別去看 任何一個找到問題就標記起來 或是判斷內容恰不恰當 用好幾個prompt 每個看不同的面向 不同的prompt 比較不會犯一模一樣的錯 剛好可以補上一題說的Voting的弱點

Q: Aggregator可以是LLM嗎?

A: 可以 例如三份不同的摘要 請一個LLM讀完 合成一份最好的 但能用程式合的 例如多數決 有一個說危險就擋下 就用程式 又快又不會出錯

### 總結

三篇講到這裡 你應該發現一件事

| Pattern | 解決什麼問題 |
|---|---|
| Prompt Chaining | 一件事太複雜 拆成好幾步 **一步接一步** |
| Routing | 好幾種事擠在一起 **挑一條走** |
| Parallelization | 好幾件事互相不依賴 **一起走** |

三個都是workflow 形狀都是你畫好的 模型只在格子裡做判斷 而且它們常常一起用 這篇的詐騙檢查 就是跟Routing那一整條流程平行跑

下一篇講Orchestrator-Workers: 如果要分成幾條 連你自己事先都不知道 該怎麼辦
