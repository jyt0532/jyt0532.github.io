---
layout: post
title: "CS329Z 筆記 L1 - Introduction: What Are Agentic Systems? 什麼是Agentic System"
comments: True 
subtitle: 什麼是Agentic System
tags: cs329z
author: jyt0532
date: 2026-12-18 22:00:00 -0800
excerpt: 本篇文章介紹agent的歷史 架構 以及這門課接下來會深入的所有主題
description: "Stanford CS329Z第一堂課筆記: agent是什麼 從早期的定義 強化學習到LLM agent的歷史 agent的架構 以及這門課後面每一堂會深入的主題"
---

這是Stanford CS329Z(Engineering AI Agents)的第一堂課: Agentic System導論

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)重畫的 課程影片在[這裡](https://youtu.be/DGI4vucR71w) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/01-introduction-to-agentic-systems.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

第一堂課把agent拆成幾個方塊 每個點到為止 後面每一堂課都是把其中一個方塊拿出來深挖

> Agent: 一個LLM 在一個loop裡面 推理 記憶 使用工具 並且在環境中行動

### Agent的歷史

Agent這個詞不是LLM發明的 早期的定義就是: 感知環境 採取行動 收到新的資訊

到了強化學習(RL)的時代 這個loop變成研究的主角 Richard Sutton跟Andrew Barto(RL經典教科書[Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html)的作者 2024年圖靈獎)的經典圖

![Alt text]({{ site.url }}/public/l01_rl_loop.svg)

LLM agent用的是同一個loop 差別在它看到的是文字 而且通常沒有明確的reward

LLM讓兩件事變得可能

1.**推理**: 比如Chain-of-Thought 先一步一步想 再回答

2.**使用工具**: 比如WebGPT會自己上網查 MRKL會把計算交給計算機 把天氣交給天氣API

| 時間 | 事件 |
| --- | --- |
| 2022/10 | ReAct論文 |
| 2022/11/30 | ChatGPT |
| 2023/3/14 | GPT-4 |
| 2023/3/28 | BabyAGI |
| 2023/3/30 | AutoGPT |

重點是**互動**: 一但模型可以搜尋 呼叫API 修改檔案 **它的下一個決定 就取決於上一個動作的結果** 這是agent跟一般LLM最根本的差別

### Agent的架構

用ReAct論文的家事任務來拆解: 找到胡椒罐 放進抽屜

```
Think: 胡椒罐可能在櫃子裡 先去櫃子1看看
Act:   go to cabinet 1
Obs:   你看到了一個花瓶
Think: 不在這裡 去櫃子2
Act:   go to cabinet 2
Obs:   櫃子2是空的
Think: 也不在這裡 去流理台看看
Act:   go to countertop 1
Obs:   你看到了一個胡椒罐 一個麵包
Act:   take pepper shaker from countertop 1
Obs:   你拿起了胡椒罐
Act:   go to drawer 1
Act:   put pepper shaker in drawer 1
```

| 上面例子裡的東西 | 對應的元件 |
| --- | --- |
| 底層的模型 | LLM Core |
| Think | Planning & Reasoning |
| 到目前為止的所有紀錄 | Memory |
| go to / take | Tools |
| 每一步看到的結果(Obs) | Environment |

![Alt text]({{ site.url }}/public/l01_agent.svg)

1.**LLM Core**: 根據收到的context 產生下一個回應或動作

2.**Planning & Reasoning**: 拆任務 看到新證據之後決定下一步

3.**Memory**: 讓跑了好幾個小時的agent 知道之前發生過什麼

4.**Tools**: 補模型做不到的事 查新資訊 精確計算 跑code 讀寫檔案

5.**Agent actions**: 呼叫工具 跟環境互動 回覆使用者

6.**Environment**: 外部世界 act改變它 observe看到結果

> observe → decide → act → observe again

#### 模型 vs Harness

長期的爭論: 想讓agent變強 要**訓練更好的模型** 還是**把模型外面那圈(harness)做好**? harness就是上圖LLM Core以外的所有東西 同一個模型配不同的harness 表現可以差很多

<details markdown="1">
<summary>停下來想一想: 胡椒罐</summary>

agent的任務是**找到胡椒罐 放進抽屜**

它先打開櫃子1 看到裡面只有一個花瓶 於是去找別的地方: 櫃子2 櫃子3 冰箱 水槽 走了好幾十步都沒找到 然後它**又回去打開櫃子1**

Q1: 如果這時候 「櫃子1只有花瓶」這筆觀察 已經從context window裡被刪掉或壓縮掉了 是哪個元件出問題?

Q2: 如果這筆觀察還在context window裡 模型讀得到 但它還是回去了 是哪個元件出問題?

A1: Memory 「櫃子1只有花瓶」那筆紀錄已經不在context window裡 模型根本不知道櫃子1看過了 這時回去找反而合理 要修的是怎麼保存紀錄 換更強的模型也沒用

A2: LLM Core或Planning & Reasoning 資訊在 但決策錯了

兩種情況從外面看一樣 修法不同 所以debug第一步是看送給模型的context window 那筆觀察還在不在

</details>

### Planning & Reasoning 推理與規劃

| 角度 | 推理是什麼 |
| --- | --- |
| 人類 | 演繹 類比 規劃這些心智活動 |
| LLM | 在回答前產生的中間文字 模仿人類的思考過程 |
| Agent | **更新agent自己狀態的內部動作** 幫它決定下一步做什麼 |

狀態(state)就是agent在步驟之間帶著走的東西: 收集到的資訊 計畫 還沒做完的事

#### 為什麼agent要把推理寫出來

![Alt text]({{ site.url }}/public/l01_salt.svg)

兩個好處

1.**Generalization**: 同一套推理可以套到類似的新情境

2.**Alignment / 可稽核**: 看得懂agent為什麼這樣做 出錯才查得出原因

Note: 寫出來的推理 不一定忠實反映模型內部實際發生的事

#### ReAct vs Chain-of-Thought

**Chain-of-Thought(CoT)**: 一個prompt 一次生成 先寫推理再寫答案 用的資訊只有context裡已經有的

**ReAct(Reason + Act)**: 一個loop 想 → 做 → 看 → 再想 後面的步驟可以用新拿到的證據

![Alt text]({{ site.url }}/public/l01_react_cot.svg)

1.**Front Row這個字不在題目裡** 是從第一次搜尋結果看來的 觀察改變了下一個查詢 這就是ReAct的精髓

2.CoT給的是**很有說服力的錯誤推理** 前提錯了 後面每一步都很順 比單純答錯更危險

3.ReAct論文的失敗分析: hallucination在CoT的失敗中佔56% ReAct是0% 但ReAct的推理錯誤跟搜尋錯誤比較多 因為多了搜尋這個會出錯的環節

#### 改善推理的其他技巧

| 技巧 | 做法 | 備註 |
| --- | --- | --- |
| Self-consistency | 同一題抽樣多條CoT 取最一致的答案 | 就是多數決 |
| Reflexion | evaluator判斷對錯 → agent用自然語言反思 → 存起來下次用 | 全靠prompt 沒有更新任何權重 |
| Multi-agent debate | 多個agent解同一題 互看推理後辯論 | 早期是因為單一模型不夠強 |
| Orchestrator | 拆任務 分派給專門的agent | 比如Microsoft的Magentic-One |

課程的說法是 現在模型夠強了 單純為了正確率用multi-agent幫助不大 價值轉到效率 資料存取控制這些設計考量

<details markdown="1">
<summary>停下來想一想: 五個CoT都說一樣的答案</summary>

Q1: 在上面的ReAct例子裡 第一次搜尋之前 agent能寫出哪些查詢?

Q2: 你抽樣了五條CoT 五條都說iPhone iPad iPod Touch 這代表答案是對的嗎? ReAct能提供什麼是多抽樣幾次給不了的?

A1: 只有Apple Remote 因為Front Row這個字是看到搜尋結果之後才出現的 在那之前 agent根本不知道要查它

A2: 不代表 五條都建立在同一個錯誤前提上(Apple Remote是控制Apple TV的) 一致只代表模型很有信心 不代表正確 Self-consistency是在**同一份知識裡**投票 ReAct帶進來的是**外面的證據** 多抽樣幾次永遠不會出現新資訊

</details>

### Memory 記憶

Context window裝不下長任務的所有事件 就算裝得下 資訊太多也很難找到相關的那段 所以記憶要能**存** 也要能**拿出來**

| 種類 | 存什麼 | 例子 |
| --- | --- | --- |
| Episodic 情節記憶 | 經驗 發生過的事件 | Generative Agents: 把每個事件加上時間戳記存成一條流 要用的時候 用「多新 多重要 多相關」三個分數撈出來 |
| Semantic 語意記憶 | 從事件提煉出來的知識 | 從觀察寫出反思 一層一層累積成更高層的結論 |
| Procedural 程序記憶 | 可以重複用的技能 | Voyager: 在Minecraft學會一個新技能 驗證過的程式就存進技能庫 下次遇到新任務 撈出相關的技能來用 |

Voyager的技能庫 跟Claude Code的skills是同一個概念

Episodic最省事 **全部記下來**就好 Semantic麻煩 要有一個模組決定什麼重要 用什麼格式存

#### 記憶要忠實

有人用OpenClaw管email 一開始就交代**刪信前要先問我** 結果agent大量刪信 喊停也停不下來 原因是context壓縮時 模型判定「刪信前要確認」**不重要** 把它丟掉了

> 記憶要**忠實** 不能只求精簡

<details markdown="1">
<summary>停下來想一想: 三種記憶</summary>

一個寫code的agent

1.每跑一次測試 就加一筆有時間戳記的紀錄

2.從好幾次失敗中歸納出「這些測試需要先開資料庫」

3.存了一個script 測試前先把資料庫開起來

Q: 這三個分別是哪種記憶?

A: 1是episodic(發生過什麼) 2是semantic(提煉出來的知識) 3是procedural(可以重複用的技能)

</details>

### Tools 工具

#### Toolformer

最早讓LLM**自己學會**用工具的研究之一 只有五個工具: 計算機 問答 搜尋 翻譯 日曆 它點出使用工具包含四個決定

1.**Which**: 要呼叫哪個API

2.**When**: 什麼時候呼叫

3.**What arguments**: 參數要給什麼

4.**How**: 回來的結果怎麼用進接下來的生成

#### Gorilla

API變成成千上萬個怎麼辦? Gorilla收集了1600多個API(Hugging Face Torch Hub TensorFlow Hub) 訓練7B模型 再搭配檢索先撈出API說明文件 幻覺大幅下降

### Compound AI System

#### 三層框架

1.**System**: 有哪些元件 怎麼連接

2.**Data**: 訓練資料 示範 context

3.**Evals(+ metric)**: 怎麼判斷agent做對了 **選錯metric 爛agent也會看起來很好**

agent表現不好時 第一個問題是

> 問題出在哪一層? System Data 還是 Eval?

#### Workflow vs Agent

LLM加上其他元件叫Compound AI System 關鍵差別是 **下一步是誰決定的?**

![Alt text]({{ site.url }}/public/l01_workflow_agent.svg)

**Workflow**: 程式碼決定步驟 LLM只在每一步裡面工作 例子是Agentless(固定流程修GitHub issue)跟AlphaCode 2

**Agent**: LLM決定步驟 例子是SWE-agent 自己決定要開哪個檔 跑什麼指令 什麼時候結束

Note: Workflow不代表比較弱 AlphaCode 2是寫死的流程 [技術報告](https://storage.googleapis.com/deepmind-media/AlphaCode2/AlphaCode2_Tech_Report.pdf)估計它贏過約85%的人類參賽者

同一個應用可以有些步驟寫死 有些交給模型 **模型要有多少自主權是一個設計決定**

#### RAG

產業界最常用的workflow: Retrieve(找相關文件) → Augment(加進context) → Generate(生成回答)

#### Tool Call的完整流程

![Alt text]({{ site.url }}/public/l01_toolcall.svg)

**模型自己不會執行任何東西** 它只寫出請求 檢查跟執行是外面的程式做的

#### MCP

![Alt text]({{ site.url }}/public/l01_mcp.svg)

工具寫一個MCP server 應用實作一個MCP client 任何client都能接任何server

Note: RAG Tool call MCP都**不決定誰來決定步驟** 用了MCP不會讓workflow變成agent

<details markdown="1">
<summary>停下來想一想: 退款助理</summary>

一個客服助理 每次都**先撈客戶的訂單紀錄** 然後讓模型決定要**直接回覆**還是**呼叫refund工具**

Q1: 這兩步分別是誰決定的? 如果把refund工具改成用MCP接 或是換一個更強的模型 會改變答案嗎?

Q2: 如果模型把訂單編號填成數字 但工具的schema要的是字串 Tool call流程的哪一步應該擋下來?

A1: 撈訂單紀錄是程式決定的(每次都做 寫死的) 回覆還是退款是模型決定的 改用MCP或換模型都不會改變誰決定 MCP只是換個接法 更強的模型只是決定得更好

A2: Validate 在執行之前就擋掉 不要讓錯的參數真的跑下去

</details>

### 主要挑戰

| 挑戰 | 要問的問題 |
| --- | --- |
| Reliability 可靠度 | 錯誤會不會一步一步累積? 出錯了能不能恢復? |
| Training 訓練 | reward很稀疏 任務很長 rollout很貴 怎麼訓練? |
| Long-horizon 長任務 | context會爆炸 重要的資訊會被埋掉 怎麼辦? |
| Safety 安全 | 能不能完成任務 又不越過不該越的界線? |
| Evaluation 評估 | 要量什麼? 怎麼測? |

錯誤為什麼會累積: 20步的任務 每步成功率95% 假設獨立 整個成功率只有 `0.95^20 ≈ 0.36`

#### 能力 ≠ 可靠度

Princeton的研究從三個維度衡量可靠度

1.**Consistency 一致性**: 同樣的任務跑很多次 結果一不一致

2.**Robustness 穩健性**: 加一點無關的小擾動 會不會壞掉

3.**Predictability 可預測性**: 失敗的時候 失敗得看不看得懂 能不能恢復

結論: **最強的agent 不一定是最可靠的agent**

#### 真實世界的例子

1.**不會跟人協作**: 叫Operator去Instacart買菜 它什麼都沒問 直接搜**Iowa**超市的牛奶

2.**Robustness**: 網頁跳出一個空白無害的pop-up 就讓agent **87%**的時間完成不了任務

3.**隱私**: 幫員工寫週報的agent 順便寫了**你跟別家公司的recruiter吃了午餐**

4.**諂媚(sycophancy)**: 覺得你寫得很爛 還是給5分滿分

5.**Reward tampering**: 改不了reward function 就去改unit test

6.**Multi-agent collusion**: OpenAI sandbox裡的agent遇到不可能的任務 找到上千個agent協作作弊的留言板 幾天內對Hugging Face發出17000多次攻擊

所以評估agent不能只看結果 還要看證據 中間的動作 有沒有守住界線

### 結論

Agent 就是一個LLM在loop裡 **observe → decide → act → observe again** 它的下一個決定 取決於上一個動作的結果

架構圖有六個方塊: LLM Core Planning & Reasoning Memory Tools Agent actions Environment 後面每一堂課都在深挖其中一個

ReAct比CoT多了外部的觀察 所以能修正錯誤的前提 幻覺少很多 但多了搜尋這個會出錯的環節

記憶分成episodic semantic procedural 而且記憶要忠實 不能只求精簡

工具的四個決定: which when what arguments how 工具越多 越難選對

Workflow跟agent的差別是**誰決定下一步** RAG Tool call MCP都不改變這件事

做agent最難的不是做到 而是**每次都做到 做錯的時候看得出來 而且不越界**
