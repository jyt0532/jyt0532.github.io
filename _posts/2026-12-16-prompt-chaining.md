---
layout: post
title: Agent Design Pattern(1) - Prompt Chaining
comments: True 
subtitle: agent design pattern - prompt chaining
tags: agentDesignPattern
author: jyt0532
date: 2026-12-16 10:00:00 -0800
---

以下文章是Stanford CS329Z(Engineering AI Agents)第六堂課 還有Anthropic的[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)的筆記

### 前言

以前寫過一整個系列的[Design Pattern]({{ site.url }}/toc/design_pattern/) 鴨子會不會飛 麥當勞的套餐怎麼組 都是那時候的事了

現在寫agent 也有一套自己的Design Pattern

講者在課堂開頭引用了Martin Fowler的一句話

**模式都是半成品 你一定要自己把它做完 改成適合你的環境**

所以這個系列跟以前一樣 不是要你背名字 而是要你遇到問題的時候 知道有哪幾種現成的形狀可以挑

第一個要講的 是最簡單的一個 Prompt Chaining

### 一個email加進行事曆的需求

老闆說 我每天收一堆email 裡面一堆會議跟活動 你幫我寫個程式 自動把活動加進我的行事曆

很簡單嘛 現在有LLM了 一個prompt搞定

```python
prompt = f"""
讀下面這封email 如果裡面有活動
抽出活動名稱 日期 開始時間 長度
再幫這個活動挑一個emoji
用JSON輸出
email: {email}
"""
result = llm(prompt)
calendar.add_event(**json.loads(result))
```

試了幾封信 都對 收工

**Agent Design Pattern rule #0: 軟體開發的世界裡 唯一不變的真理就是需求一直在變 寫prompt也一樣**

隔天老闆說 時間都要換成PST 因為我常出差

再隔天又說 如果是會議 幫我附上Zoom連結

又再隔天 沒寫日期的那種「找時間喝咖啡」不要加進來 我的行事曆都被你塞爆了

好 那就一直往prompt裡面加

![Alt text]({{ site.url }}/public/prompt_chaining1.svg)

一個prompt現在要做六件事 然後問題來了

1.**錯了不知道錯在哪**: 活動的時間錯了 是日期抽錯 還是時區換錯 還是模型根本把「上週的會議紀錄」當成新的活動 你只看得到最後一包JSON

2.**改一個地方 全部都要重測**: 你只是想改emoji的挑法 結果改完之後 日期也開始抽錯了 因為它們全部擠在同一個prompt裡

3.**每件事都做得普普通通**: 一次叫模型做六件事 每一件分到的注意力就少了 任務越複雜越明顯

4.**該擋的擋不住**: 「沒有日期就不要加」這件事 你是在拜託模型 它這次聽 下次不一定聽

### 把問題拆開

**Agent Design Pattern rule #1: 一次呼叫只做一件事**

我們把這個大prompt拆成好幾個小步驟 每一步只做一件事 前一步的輸出 就是下一步的輸入

```python
# 第1步 叫LLM抽出活動 而且只做這件事
details = llm_extract_event(email)

# Gate 用程式檢查 不是用LLM
if details.date is None:
    return "這封信沒有活動"

# 第2步 叫LLM挑emoji 而且只做這件事
emoji = llm_pick_emoji(details.event_name)

# 第3步 寫進行事曆 這根本不需要LLM
calendar.add_event(details, emoji)
```

![Alt text]({{ site.url }}/public/prompt_chaining2.svg)

這下high了 剛剛四個問題全部解決

1.**錯在哪一目了然**: 每一步的輸入輸出都看得到 日期錯了就是第1步的問題 跟emoji無關

2.**改一步只要測一步**: 想換emoji的挑法 只動第2步 第1步完全不受影響

3.**每一步都很專心**: 第1步的prompt只管抽活動 寫得又短又清楚

4.**該擋的一定擋得住**: 中間那個Gate是 **程式** 不是模型 沒有日期就是不會往下走 不用拜託任何人

注意最後一步 寫進行事曆根本不需要LLM 能用程式做的事 就不要叫模型做

### Prompt Chaining

**把一個任務拆成一連串的步驟**

**每一步呼叫一次LLM 處理上一步的輸出**

**步驟之間可以放程式寫的檢查(Gate) 確保流程走在正軌上**

又連用三行粗體字了 但這三行真的就是全部

講者給它的一句話評語是

> 用延遲換準確度

呼叫兩次LLM 一定比呼叫一次慢 這是你付出的代價 換來的是每一步都更容易做對

### 結構

![Alt text]({{ site.url }}/public/prompt_chaining3.svg)

- Step(LLM Call): 每一個步驟都有自己的prompt 只負責一件事 輸出要有固定的格式 下一步才接得起來

- Gate: 夾在步驟之間的檢查 通常是程式 不通過就提早結束 不讓垃圾往下傳

- 你的程式: 決定步驟的順序 這才是重點 **下一步要做什麼 是寫死在你的程式裡的 不是模型決定的**

最後這點 就是workflow跟agent的分界線

### 優點

- 每一步的prompt又短又專一 比較容易做對

- 可以一步一步測試 一步一步debug

- 每一步可以用不同的模型 挑emoji這種小事 給便宜的小模型就好

- Gate讓錯誤在第一時間就被擋下來 不會一路錯到最後

- 流程是寫死的 每次跑都走一樣的路 好預測 好重現

### 缺點

- 慢 呼叫幾次LLM就要等幾次 (例外是 如果你原本一次呼叫就要開很長的推理 拆成兩次不開推理的小呼叫 反而可能比較快)

- 錯誤會往下傳 第1步抽錯了日期 後面每一步都在錯的基礎上做事 所以Gate很重要

- **只適合步驟事先就知道的任務** 如果你連要做幾步都不知道 例如「幫我把這個bug修好」 那Prompt Chaining就不適合了 那是之後會講的Orchestrator-Workers跟Agent的工作

### 怎麼Apply

1.先問自己: 這個任務的步驟 能不能事先列出來? 能的話 恭喜你 你不需要agent

2.每一步只做一件事 而且規定好輸出格式(例如JSON或structured output) 下一步才吃得進去

3.能用程式做的 就不要叫LLM做 例如檢查有沒有日期 呼叫行事曆API

4.在容易出錯的步驟後面加Gate

5.每一步分開寫測試

### 問問題時間

Q: 這跟Chain-of-Thought有什麼不一樣? 名字都有chain

A: Chain-of-Thought是 **一次呼叫裡面** 模型自己一步一步想 想幾步 怎麼想 都是模型決定的 Prompt Chaining是 **你的程式** 把任務拆成好幾次呼叫 每一次做什麼 是你決定的 一個控制流在模型手上 一個控制流在你手上

Q: 那這跟agent有什麼不一樣? agent不也是一步一步做嗎

A: agent每一步做完 是 **模型** 看了結果之後決定下一步要幹嘛 Prompt Chaining是 **程式** 早就把順序寫好了 

我自己就踩過這個雷 有一個練習是「台北人口除以紐約人口 再轉成百分比」 四個步驟寫死的任務 練習故意做成agent 讓一個3B的小模型自己決定每一步 結果它一口氣同時呼叫四個工具 還沒查到人口就先拿1去除 跑了八次全錯

這個任務如果寫成Prompt Chaining 程式依序呼叫 查台北 查紐約 相除 轉百分比 根本不會錯 因為順序不歸模型管

**Agent Design Pattern rule #2: 步驟固定的任務 就做成workflow 不要做成agent**

Q: 那我是不是拆得越細越好?

A: 不是 每多拆一步 就多一次延遲 多一份錢 任務簡單到一次呼叫就能穩定做對 就不要拆 拆的理由應該是「這一步太複雜 常常做錯」 而不是「拆起來比較好看」

Q: 真實的系統會只用這一招嗎?

A: 很少 真實的系統都是好幾個Pattern拼起來的 例如Stanford的STORM 自動寫一整篇維基百科式的文章 裡面「主題 → 調查 → 大綱」就是Prompt Chaining 但它同時也用了其他幾個Pattern 等這個系列寫完 我們再回來拆它

### 總結

Prompt Chaining是agent的Design Pattern裡面最簡單的一個 簡單到很多人寫了也不知道它有名字

但它背後的觀念 是整個系列最重要的一個

**能寫死的 就不要交給模型**

下一篇講Routing: 如果不同的輸入要走不同的流程 該怎麼辦
