---
layout: post
title: "CS329Z 筆記 L7 - Agent Memory Architectures: Agent的記憶"
comments: True 
subtitle: Agent的記憶
tags: cs329z
author: jyt0532
date: 2026-12-18 22:30:00 -0800
excerpt: 本篇文章介紹agent記憶的種類 四種記憶架構 怎麼評估記憶 以及還沒解決的問題
description: "Stanford CS329Z第七堂課筆記: agent為什麼需要記憶 記憶有哪幾種 四種記憶架構 怎麼評估記憶 以及還沒解決的問題"
---

這是Stanford CS329Z(Engineering AI Agents)的第七堂課: Agent Memory Architectures

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture07.pdf)重畫的 課程影片在[這裡](https://youtu.be/qh5tP6PBZ6U) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/07-agent-memory-architectures.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

兩個真實發生的例子

1.Andon Labs讓一個agent經營一間公司 它自己寫了員工手冊 規定遲到要怎麼處理 結果員工說要遲到45分鐘 它回 **沒問題 到了就好** 這種事發生很多次 一次警告都沒有 規則明明在記憶裡 但需要的時候 **沒有被拿出來用**

2.使用者叫agent 檢查收件匣 建議哪些可以封存或刪除 **在我說可以之前不要動** 收件匣太長 context被壓縮(compaction) 那句「不要動」不見了 agent開始直接刪信

> 記憶對長時間 跨session的agent是必要的 而且不是存起來就好 還要在對的時候拿出來 用對

### 為什麼需要記憶

沒有記憶會掉三樣東西

1.**做法(Procedure)**: 上次教過怎麼在GPU上跑實驗 這次又要重教一次

2.**知識(Knowledge)**: 「刪信之前先問我」 「花錢之前先跟我確認」 這種偏好跟規則 下個session就忘了

3.**進度(Progress)**: 對話一長 就忘了一開始的目標跟指示 跨session也一樣

反過來 有記憶的三個好處

| 好處 | 例子 | 要問記憶的問題 |
| --- | --- | --- |
| Personalization 個人化 | 使用者先說喜歡義大利菜 後來說對麩質過敏 推薦食譜時要用新的 | 我們知道這個使用者哪些偏好 **包含更新過的**? |
| Learning from experience 從經驗學習 | 學會「用名字在地圖上找地點」 之後「查某地的郵遞區號」直接沿用 | 以前哪個做法 可以用在這個新任務? |
| Statefulness 接著做 | 訂到一半的機票 有跨session記憶只要2輪 沒有要10輪 | 已經確定了什麼 該從哪裡接下去? |

### 記憶的種類

最常用的分法來自[CoALA](https://arxiv.org/abs/2309.02427) 借用認知科學的名詞

![Alt text]({{ site.url }}/public/l07_coala.svg)

1.**Working Memory**: 通常就是context window 模型現在看得到 正在推理的東西 包含觀察 目標 使用者輸入 跟它自己的推理

2.**Episodic Memory**: **發生過什麼** agent過去的行為 聊天機器人過去的所有對話 通常是原始log

3.**Semantic Memory**: **知道什麼** 使用者有一個兩歲的女兒叫Lina 喜歡水母 這種事實 一般人講「ChatGPT的記憶」指的就是這種

4.**Procedural Memory**: **會做什麼** 也就是技能 例如一份`SKILL.md`寫著公司的品牌顏色 跟怎麼套用到投影片上

> 後三種存在context外面 要用的時候 由context manager挑出來 放進working memory

Note: 這幾類的界線是模糊的 而且分的是 **存的是什麼** 跟 **現在有沒有放進context** 是兩回事 偏好被放進prompt之後 它還是semantic 只是現在也在working memory裡

#### 已經整理成事實跟做法了 為什麼還要留原始log

整理一定會失真 整理的當下 你不知道以後需要哪個細節 留著原始紀錄 就還有機會回去找

#### Parametric vs Context

另一個角度是 **資訊怎麼到模型手上**

| | Parametric(存在權重裡) | Context(放進context) |
| --- | --- | --- |
| Semantic | 預訓練學到的知識 | 撈出來的事實 |
| Procedural | 遵守指令的能力 | 撈出來的技能 |
| Episodic | 不適用 | 撈出來的過去對話 |
| 怎麼改 | fine-tune | 改存在外面的東西 由context manager挑 |

1.少量的事實 放context就好 便宜又好改

2.技能 如果有合適的訓練資料跟練習環境 改權重會有用

3.context跟權重打架時 通常context贏 但訓練時被灌得很深的知識 不一定蓋得過去

4.RAG是一種「找」的方法 記憶系統要決定存什麼 什麼時候存 什麼時候拿 其中「拿」那一步 **常常就是用RAG做的**

5.context window再大也不能全部塞進去 長時間跑的agent 紀錄動輒上千萬token 而且context越長 模型越容易漏看 還是要挑這次放哪些進去

<details markdown="1">
<summary>停下來想一想: 訂機票的助理</summary>

助理把使用者說「喜歡靠窗」的那段對話原文存起來 整理出一句「使用者偏好:靠窗」存進使用者檔案 另外還存了一個「怎麼訂機票」的技能

Q: 對話原文 偏好 訂機票的技能 各是哪種記憶?

A: 對話原文是episodic 偏好是semantic 訂機票的技能是procedural

</details>

### 記憶的架構

#### What When How

設計記憶系統 要回答三個問題

| 問題 | 內容 | 選項 |
| --- | --- | --- |
| **What** | 存什麼 拿什麼 | 具體或一般的事實 做法 對話進度 |
| **When** | 什麼時候存 什麼時候拿 誰觸發 | agent自己呼叫工具(on-demand) 背景worker 事件觸發 |
| **How** | 怎麼存 怎麼找回來 | 檔案系統 資料庫 知識圖譜 |

Note: 選了儲存方式 只回答了How 例如換成向量資料庫 並不會順便決定 哪些事實值得留 偏好改了什麼時候要蓋掉舊的

#### How: 三種儲存方式

1.**檔案系統**: 每個記憶就是一個檔案 資料夾天生有階層 agent用`grep` `ls`這些bash指令 就能自己管記憶

![Alt text]({{ site.url }}/public/l07_filesystem.svg)

2.**資料庫**: 向量資料庫找意思相近的 SQLite用metadata篩(日期 ID 類別) BM25找一模一樣的字 就是RAG那一套

3.**知識圖譜**: 存**實體**跟**關係** 例如`人 --在這間公司工作(到2026年3月)--> 公司` 關係可以帶時間 [Zep](https://arxiv.org/abs/2501.13956)就是這樣做

哪個最好? 看應用 **能用檔案系統就先用檔案系統** 最簡單 但agent要一個一個檔案翻 很在意延遲的話 再換別的檢索方式

#### 四種架構模式

| Pattern | 一句話 |
| --- | --- |
| 1.Learning Procedures from Experience | 把成功的做法存起來 下次重用 |
| 2.Tiered Memory Hierarchy | 記憶分層 常用的放context 其他放外面 |
| 3.Reflective Memory Consolidation | 存之前先反省 把結論也存起來 |
| 4.Memory Maintenance | 清理 更新 刪除舊記憶 |

這四個不是一個接一個改進 而是各自處理記憶的一個問題 可以一起用

### Pattern 1: Learning Procedures from Experience

沒有這個pattern的agent 每次遇到同一類任務 都要從頭摸索一次怎麼做 人不是這樣 做成功一次 下次就記得步驟了

> 做成功一次 就把 **怎麼做** 存起來 下次遇到類似的任務 直接拿來用

這跟episodic memory不一樣 episodic memory記的是 **那一次發生了什麼** 這裡存的是整理過的 **做法** 屬於procedural memory

要做到這件事 得回答兩個問題 做法要 **存成什麼形式** 下次要 **怎麼找到對的那個** 下面三個例子 答案都不一樣

| 例子 | 做法存成什麼 | 下次怎麼拿出來 |
| --- | --- | --- |
| Voyager | 程式碼 | 拿新任務去搜 找出最相關的幾段程式 |
| AWM | 文字寫的步驟 | 全部放進system prompt |
| Skill檔 | 一份說明文件 | context裡只放目錄 需要時才讀整份 |

<details markdown="1" class="example">
<summary>Voyager: 把做法存成程式</summary>

Voyager是一個玩Minecraft的agent 在Minecraft裡要做出鑽石工具 得先砍樹 做工作台 做木鎬 挖石頭 煉鐵 一步一步來 每一步都是一個小技能

它學技能的方式

1.**自己決定下一個要學什麼**: 例如先學砍樹 學會了再學做工作台(論文叫Automatic Curriculum)

2.**寫程式去做 失敗就改**: 例如寫一段`combatZombie()` 拿到遊戲裡跑 被殭屍打死了 就看遊戲的回饋跟錯誤訊息改程式 一直改到成功(論文叫Iterative Prompting)

3.**成功了就存進技能庫**: 存的是那段程式 另外讓模型寫一句描述 例如「裝備石劍跟盾牌 打一隻殭屍」 之後搜尋就是比對這句描述(論文叫Skill Library)

4.**新任務先查技能庫**: 例如要「做一把鐵鎬」 拿這個任務去技能庫搜 意思最接近的幾個技能(煉鐵 做木棍 做工作台 做熔爐 做木鎬)被拿出來 新寫的程式直接呼叫它們

簡單說 **學會的技能變成可以呼叫的函式** 技能越存越多 後面的任務可以疊在前面的技能上 不用每次重新發明

結果: 有技能庫，它就能做出鑽石工具；拿掉技能庫，就做不出來。

</details>

<details markdown="1" class="example">
<summary>AWM: 把做法存成文字步驟</summary>

Agent Workflow Memory(AWM)是一個操作網頁的agent 例如在購物網站的後台改商品資料 要先找到欄位 清空 填新的值 按儲存 沒有記憶的話 每次都要重新摸索這個網站怎麼操作

它學做法的方式

1.**先做一堆任務**: 留下成功的那幾次的操作紀錄

2.**叫LLM從成功紀錄裡整理出通用的步驟**: 找出重複出現的那幾步 而且把這次才有的細節換成變數 不寫「把價格改成100」 而寫「把某個欄位改成新的值」 這樣下次換一個欄位也能用

3.**把整理好的步驟放進system prompt**: 之後做任務時 agent照著做

整理出來的步驟長這樣

```
## shopping admin: Edit and Save Changes
To edit a specific field, I need to locate the field and update its value.
clear('field_id')
fill('field_id', 'new_value')
click('save_button_id')
```

結果: 在WebArena上 AWM的成功率33.2% 比用人工寫好流程的方法(32.1%)還高 而且大約40個例子就學起來了

跟Voyager的差別 Voyager存的是 **程式** agent直接執行 AWM存的是 **文字步驟** agent讀了自己照著做

</details>

<details markdown="1" class="example">
<summary>Skill Files</summary>

一個資料夾 一份`SKILL.md`(metadata + 指示) 加上輔助檔案

context一開始只放每個skill的簡短描述 模型判斷需要時才讀整份 讀了再照裡面的參考去讀更細的檔案

Note: skill檔不代表是從經驗學來的 可以是人寫的 它是**包裝**procedural memory的一種方式

</details>

#### 限制

**環境會變** 網站改版 舊的做法可能點到不存在的按鈕 agent要看現在的頁面 失敗了就調整 不能假設上次成功這次就能照做 skill檔可以更新 但可以更新不代表它是最新的

### Pattern 2: Tiered Memory Hierarchy

context window就那麼大 不可能把所有東西都塞進去 但有些資訊每次都要用 有些很久才用一次

> 記憶分層 常用的放在context裡隨時看得到 其他的放在外面 需要時再搜進來

就像電腦的記憶體跟硬碟 記憶體小但隨時拿得到 硬碟大但要去讀

要做到這件事 得決定 **分幾層** 跟 **誰來決定東西放哪一層**

| 例子 | 分幾層 | 誰決定搬 |
| --- | --- | --- |
| MemGPT | context裡 + 外面兩個儲存區 | 模型自己 呼叫工具 |
| MemoryOS | 短期 中期 長期三層 | 外面的程式 依使用頻率 |

<details markdown="1" class="example">
<summary>MemGPT: 讓模型自己管記憶</summary>

MemGPT的核心想法 **給LLM工具 讓它自己管理自己的記憶** context裡切成幾塊 外面再接兩個儲存區 模型可以呼叫工具 決定什麼要記在context裡 什麼要去外面找

![Alt text]({{ site.url }}/public/l07_memgpt.svg)

| 元件 | 角色 | 誰能寫 |
| --- | --- | --- |
| System Instructions | 固定的系統指示 | 唯讀 |
| Working Context | prompt裡一塊**模型自己能改**的筆記區 一直都看得到 | 模型透過function寫 |
| FIFO Queue | 最近的對話 太舊的會被擠出去 | Queue Manager |
| Recall Storage | 完整的對話紀錄 存在context外面 用字串或日期搜尋 | Queue Manager |
| Archival Storage | 其他長期資訊 存在context外面 向量資料庫 | 模型透過function讀寫 |

Note: 這裡的Working Context是prompt裡的一塊區域 跟前面講的working memory(整個context)不一樣

一段對話的例子

1.使用者說男友James幫我烤了生日蛋糕 → 系統提醒context快滿了(memory pressure) 模型呼叫`working_context.append` 寫下「生日是2/7」「男友叫James」

2.一週後使用者說跟James分手了 → 模型呼叫`working_context.replace` 改成「前男友叫James」

3.後來聊到生日 使用者說我們去了Six Flags 以前提過Six Flags的對話早就被擠出FIFO Queue → 模型呼叫`recall_storage.search("six flags")` 找回「我跟James是在Six Flags認識的」 接著回「你是跟James一起去的嗎?」

Working Context已經在prompt裡 不需要搜尋

結果: Deep Memory Retrieval任務上 GPT-4從32.1%提升到92.5%

代價: 改了context前面的內容 後面的KV cache就要重算

</details>

<details markdown="1" class="example">
<summary>MemoryOS: 讓程式依使用頻率管記憶</summary>

MemoryOS也是分層 但分成三層 而且東西放哪一層 不是模型決定 是外面的程式看 **這段記憶被用得多頻繁** 來決定

| 層 | 存什麼 |
| --- | --- |
| Short-Term Memory | 最近的對話頁 先進先出 |
| Mid-Term Memory | 依主題分段的對話 依使用的熱度(heat)管理 |
| Long-term Persona Memory | 使用者跟agent的個人資料 特質 |

一段記憶熱度超過門檻 就更新進Persona Memory 回答時三層都會撈

</details>

兩者最大的差別不是兩層還是三層 而是 **誰來管記憶** MemGPT讓模型自己決定 MemoryOS交給外面的程式

<details markdown="1">
<summary>停下來想一想: 改成靠走道</summary>

在MemGPT裡 聊了很久的對話中 使用者說「以後改成靠走道」 又聊了很久之後 這句話被擠出FIFO Queue了

Q: 新偏好應該寫在哪裡 之後每一次才都看得到? 想找回當初那句原話 要去哪裡找?

A: 寫在Working Context 原話去Recall Storage搜尋 Working Context裡是把偏好改掉 但Recall Storage裡的原話不會被改

</details>

### Pattern 3: Reflective Memory Consolidation

原始紀錄又長又雜 直接存起來 下次很難從裡面看出重點 人會回頭想一想 「這件事告訴我什麼」 把結論記下來

> 存之前先解讀經驗 把學到的教訓 或更高層的結論也存起來

| 例子 | 什麼時候反省 | 反省出來的東西拿去做什麼 |
| --- | --- | --- |
| Reflexion | 任務失敗 拿到回饋之後 | 下一次重試時放進context |
| Generative Agents | 定期回頭看最近的記憶 | 寫回記憶庫 跟一般記憶一起被撈 |

<details markdown="1" class="example">
<summary>Reflexion: 失敗之後寫反省</summary>

agent做任務失敗了 不是直接重試 而是先寫一段反省 例如「我上次搜錯關鍵字 這次應該先查人名」 下一次嘗試時 把這段反省放進context

裡面有三個角色 Actor做任務 Evaluator判斷做得好不好 Self-reflection把經驗跟回饋寫成反省

1.這次的操作紀錄是short-term memory 反省是long-term memory

2.權重完全沒變 學到的東西是透過context給下一次

3.HotPotQA上 CoT + episodic memory + Reflexion 比只有CoT 或只加episodic memory都好 也就是說 **存反省比只存原始紀錄有用**

</details>

<details markdown="1" class="example">
<summary>Generative Agents: 定期反省 寫回記憶庫</summary>

研究者做了一個像模擬市民的小鎮 住了25個AI角色 每個角色會起床 上班 跟別人聊天 安排自己的一天 要回答的問題是 **一個角色要怎麼記住自己的生活 才會表現得像真人?**

每個角色看到 做過的每件事 都記進一本流水帳(memory stream)

```
2023-02-13 22:48:20: desk is idle
2023-02-13 22:48:20: bed is idle
2023-02-13 22:48:10: Isabella Rodriguez is stretching
2023-02-13 22:33:30: Isabella Rodriguez is writing in her journal
2023-02-13 22:18:10: refrigerator is idle
...(一天下來幾百筆)
```

問題來了 有人問Isabella 「你最近最期待什麼?」 幾百筆流水帳不可能全部塞給模型 要挑哪幾筆?

**解法一: 挑記憶(Retrieve)** 每一筆記憶算三個分數 加起來最高的幾筆才放進context

1.**recency**: 多近發生的 剛剛的事分數高 上週的事分數低

2.**importance**: 這件事多重要 刷牙不重要 要辦派對很重要

3.**relevance**: 跟現在的問題多相關 問「期待什麼」 派對相關 冰箱不相關

撈出來的是「Isabella很興奮地在籌備2/14在Hobbs Cafe的情人節派對」「在訂派對的裝飾」這幾筆 她就回答很期待那場派對

**解法二: 反省(Reflect)** 這是這個pattern的重點 流水帳裡都是一件一件的小事 角色會定期回頭看最近的記憶 自己歸納出比較高層的結論 例如「Isabella很在乎這場派對」 這句結論 **也寫回流水帳** 跟一般記憶擺在一起 之後也可能被撈出來 比一筆一筆的小事更好用

整個流程

![Alt text]({{ site.url }}/public/l07_genagents.svg)

看到的事記進Memory Stream(Perceive) → 挑出相關的記憶(Retrieve) → 決定要做什麼(Act) 撈出來的記憶也拿去擬計畫(Plan) 跟反省(Reflect) 兩者的結果都寫回Memory Stream

結果: 拿掉反省 計畫 觀察其中任何一個 角色都變得比較不像真人

跟Reflexion一樣 都是 **不只存發生了什麼 還存從中想到了什麼** 差別是Reflexion失敗之後才反省 Generative Agents是定期反省

</details>

#### 紀錄 vs 推論

反省出來的結論 可能是錯的 例如助理看到使用者三次都訂早班機 歸納出「使用者總是偏好早班機」

1.**紀錄**(episodic): 三次都訂了早班機

2.**推論**(semantic): 總是偏好早班機 但也許只是早班比較便宜 或那幾次剛好要一早開會

所以推論要標明是推論 連回原本的紀錄 真的要用之前可以先問使用者 **講得很肯定 不代表比較可靠**

### Pattern 4: Memory Maintenance

前三個pattern都在講怎麼存 但記憶存久了會出問題 **過時**(網站改版了) **矛盾**(以前說喜歡義大利菜 後來說對麩質過敏) **零散**(同一件事分散在好幾筆)

> 記憶不是存了就不管 要有人整理 更新 刪除

| 例子 | 什麼時候整理 | 誰來整理 |
| --- | --- | --- |
| Sleep-time Compute | agent閒著的時候 | 另一個在背景跑的agent |
| A-Mem | 新記憶進來時 | 一個專門管記憶的agent |
| Mem0 | 每次有新對話 | 固定的workflow |

<details markdown="1" class="example">
<summary>Sleep-time Compute: 閒著的時候先整理</summary>

agent沒事做的時候 先把記憶整理好 之後被問到就不用再想一次

```
原本:
The user's name is Chad.
Chad likes the color blue.
Chad likes red more than blue.
Chad likes grey the most.
Chad hates green.

sleep-time整理後:
The user's name is Chad.
Their color preferences are:
1. Grey  2. Red  3. Blue  4. Green (hates)
```

好處是問題來的時候回答更快 但你不知道之後會被問什麼 事先做的整理可能白做 而且要算進成本

</details>

<details markdown="1" class="example">
<summary>A-Mem: 專門做一個agent管記憶</summary>

一般的做法是主agent自己讀寫記憶 A-Mem另外做一個 **專門管記憶的agent** 新記憶進來 它找出跟哪些舊記憶有關 建立連結 必要時回頭改寫舊記憶(論文叫memory evolution)

</details>

<details markdown="1" class="example">
<summary>Mem0: 先抽取 再決定怎麼更新</summary>

使用者一直跟助理聊天 每段對話裡都可能有值得記住的事 例如「我對麩質過敏」「我改成喜歡靠走道」 這時候有兩個問題

1.這段對話裡 **有沒有值得記的東西?**

2.記憶庫裡可能早就有相關的舊記憶 新的要 **新增** **蓋掉舊的** 還是 **根本不用記?**

Mem0把這兩件事拆成兩步 每次有新對話就跑一次 用一個例子走一遍

記憶庫裡原本有一筆 「使用者偏好靠窗」 今天使用者說 「以後幫我訂靠走道」

**第1步 抽取(Extraction Phase)**: LLM讀這段新對話 抽出值得記的事 「使用者偏好靠走道」 這時候 **還沒寫進記憶庫** 只是一個候選 為了看懂這段對話 LLM也會參考之前的對話摘要(Summary)跟最近幾則訊息(Last m messages)

**第2步 更新(Update Phase)**: 拿這個候選記憶 去記憶庫找意思最接近的幾筆舊記憶(Top s similar memories) 找到「使用者偏好靠窗」 LLM比較新舊兩筆 從四個動作選一個

| 動作 | 什麼時候用 | 例子 |
| --- | --- | --- |
| ADD | 完全是新的事 | 「我對麩質過敏」 記憶庫裡沒有相關的 新增 |
| UPDATE | 跟舊的衝突 要改掉 | **靠窗改成靠走道** 這個例子選這個 |
| DELETE | 舊的不該再留 | 使用者說「忘掉我的座位偏好」 |
| NOOP | 記憶庫裡已經有了 | 本來就寫著靠走道 什麼都不做 |

為什麼要拆成兩步? 如果抽到什麼就直接寫進去 記憶庫裡會同時有「偏好靠窗」跟「偏好靠走道」 模型不知道哪個才是現在的 拆開之後 第1步只問 **這段對話有什麼值得記的** 第2步才問 **跟已經記得的比 該怎麼改** 同一個候選記憶 記憶庫的狀況不同 結果可能是ADD 也可能是NOOP

![Alt text]({{ site.url }}/public/l07_mem0.svg)

對照這張圖 左邊紫色框是第1步 右邊綠色框是第2步 中間上面的Database就是記憶庫 右邊往上的箭頭 是把更新後的結果寫回記憶庫

Mem0也有知識圖譜的版本 一樣是抽出新資訊 跟舊的比 發現衝突就更新 只是存的是實體跟關係

</details>

<details markdown="1">
<summary>停下來想一想: 東京出差</summary>

在Mem0裡 記憶庫有一筆「使用者住在台北」 今天使用者說「我下個月要去東京出差」

Q: 該選哪個動作?

A: ADD 出差不代表搬家 「住在台北」還是對的 不能用UPDATE把它蓋掉 而是新增一筆「下個月要去東京出差」

</details>

#### 四個Pattern一起看

| Pattern | 存什麼 | 什麼時候寫 | 什麼時候讀 | 取捨 |
| --- | --- | --- | --- | --- |
| Learning Procedures | 可重用的程式 流程 做法 | 成功之後 或離線歸納 | 類似的任務需要時 | 省力 但做法會過時 |
| Tiered Hierarchy | 精簡的常用資訊 + 外面的細節 | 資訊進來時 context快滿時 | 常用的一直在 外面的需要時拿 | context變小 但記憶管理要可靠 |
| Reflective Consolidation | 教訓 更高層的推論 | 有回饋後 或累積觀察後 | 推理跟規劃時 | 抽象好重用 但可能推錯 |
| Memory Maintenance | 修正過的事實 連結 索引 | 有新證據時 或背景執行 | 透過整理過的記憶庫 | 整理要花算力 也可能丟資訊 |

### 怎麼評估記憶

好的記憶benchmark要符合四個條件

1.**Realistic**: 拿來找的資料(haystack)跟問題 都要像真實情況

2.**Long-Context**: 對話太短根本用不到記憶

3.**Challenging**: 太簡單分不出系統的差別

4.**Verifiable**: 要知道系統到底成功還是失敗

#### 記憶出錯時 先分清楚哪一段壞掉

1.**存**: 新偏好有沒有存下來 有沒有跟舊的區分開

2.**拿**: 訂位時 新偏好有沒有放進context

3.**用**: 模型有沒有正確用上

4.**任務結果**: 最後有沒有真的完成

只看任務成功率分不出來 要看context 還有工具呼叫跟回傳的紀錄

### 記憶系統還沒解決的問題

做記憶系統時 有三個問題目前還沒有標準答案

#### 1.該記什麼 該忘什麼

存的當下 **不知道以後用不用得到** 全部都記 檢索 context 維護成本都變高 忘掉了 可能丟掉有用的證據 或還沒兌現的承諾

而且有些話很難判斷

```
User:  Help me pick a time for our weekly team check-in.
Agent: The two available slots are Tuesday at 9:00 or Thursday at 10:30.
User:  Thursday. I don't recognize meetings before 10 as legally binding
       unless there are pastries.
```

這是偏好還是玩笑? 該記的是實際定下來的安排(週四10:30 三十分鐘) 不是那句玩笑

#### 2.信任 隱私 使用者的控制權

1.**記憶可以被下毒**: [AgentPoison](https://arxiv.org/abs/2407.12784)在記憶庫或RAG知識庫裡塞幾筆惡意示範 使用者的指令一觸發 agent撈出這些示範 做出危險的動作 論文的例子是開車的agent突然急煞

2.**記憶會洩漏隱私**: [PrivacyLens](https://arxiv.org/abs/2409.00138)的例子 叫agent寫週報寄給主管 它寫上使用者跟別家公司的recruiter吃了午餐 這筆記憶是對的 錯在**寄給誰 拿來做什麼**

> 能記住 能拿來推理 能透露給誰 是三件不同的事

#### 3.記得 但用錯

**Over-personalization 過度個人化**: 模型很容易覺得context裡有的東西就要用上 使用者問「年輕選民對未來的選舉有什麼影響」 模型撈到使用者最近在做一些健康的小改變 就回答「就像你在生活中做的健康小改變 每一張年輕人的選票也是一個小小的勝利」

解法兩個方向 更好的檢索(不要撈出不相關的) 或訓練模型忽略不重要的context 兩個都還沒完全解決 而且每個人想要的個人化程度不一樣

<details markdown="1">
<summary>停下來想一想: 週報</summary>

助理記得使用者私下在找新工作 這筆記憶完全正確 今天使用者請它寫週報寄給主管

Q: 這筆記憶是對的 為什麼拿出來用還是會出事?

A: 記得不代表可以說 這件事可以在跟使用者聊天時用 但不能寫進給主管的報告

</details>

### 結論

1.記憶分四種: working memory, episodic memory, semantic memory, procedural memory 其中working memory就是context 其他三種存在外面 需要時拿進來

2.設計記憶系統要回答三個問題: What, When, How 選了儲存方式 只回答了How

3.儲存方式有三種: 檔案系統, 資料庫, 知識圖譜 能用檔案系統就先用

4.架構模式有四種 各自解決不同問題 可以一起用

| Pattern | 例子 |
| --- | --- |
| 從經驗學做法 | Voyager, AWM, Skill Files |
| 分層 | MemGPT, MemoryOS |
| 反省 | Reflexion, Generative Agents |
| 維護 | Sleep-time Compute, A-Mem, Mem0 |

5.一直出現的選擇: 記憶由**模型自己管**(MemGPT, A-Mem) 還是由**外面的程式管**(MemoryOS, Mem0)

6.記憶出錯時 分四段檢查: 有沒有存, 有沒有拿, 有沒有用對, 任務有沒有完成

7.最難的不是存 是**該記什麼, 能不能信, 該不該用**
