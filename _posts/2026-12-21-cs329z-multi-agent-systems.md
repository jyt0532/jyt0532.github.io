---
layout: post
title: "CS329Z 筆記 L8 - Multi-Agent Systems: 什麼時候該用多個agent"
comments: True 
subtitle: "一個agent不夠 就多找幾個?"
tags: cs329z
author: jyt0532
date: 2026-12-21 14:30:00 -0800
excerpt: "本篇文章介紹什麼時候該用多個agent, 四種組織方式, agent之間怎麼傳話, 怎麼分工不打架, 以及多agent系統為什麼會失敗"
description: "Stanford CS329Z第八堂課筆記: 什麼時候該用多個agent 四種組織方式 agent之間怎麼傳話 怎麼分工不打架 以及多agent系統為什麼會失敗"
---

<style>.post h4{font-size:1.1rem;margin:2rem 0 .8rem;padding-left:.6rem;border-left:3px solid #268bd2}</style>

這是Stanford CS329Z(Engineering AI Agents)的第八堂課: Multi-Agent Systems

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture08.pdf)重畫的 課程影片在[這裡](https://youtu.be/TlX_ft_PQIM) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/08-multi-agent-systems.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

一個工程師做不完的事 我們會找一個團隊來做 但帶過團隊的人都知道 人變多 不代表事情變快 要開會 要交接 還會有兩個人改到同一個檔案

Agent也一樣 整堂課一句話

> 多個agent可以分攤工作 但要付出溝通跟協調的成本 分工的好處大於這個成本 才值得

先講兩個整篇都會用到的詞

1.**agent**: 讓模型在一個迴圈裡 自己決定下一步做什麼 呼叫工具 看結果 再決定下一步

2.**context**: 模型這一次看得到的全部內容 每個agent都有自己的一份 **A看過的東西 B不會自動知道** 這是後面大部分問題的來源

這堂課分五個部分

| 部分 | 回答的問題 |
| --- | --- |
| [Single vs Multi-Agent 一個agent 還是多個agent](#single-vs-multi) | 到底要不要用多個agent? |
| [Orchestration 組織](#orchestration) | 誰分配工作? 誰決定下一步? |
| [Communication 溝通](#communication) | 資訊怎麼從一個agent傳到另一個? |
| [Coordination 協調](#coordination) | 誰負責哪件事? 怎麼不互相踩到? |
| [Failures 為什麼會失敗](#failures) | 會怎麼壞掉? |

### 一個agent 還是多個agent {#single-vs-multi}

核心想法: **先把一個agent做到好 有明確的理由 才加第二個**

![Alt text]({{ site.url }}/public/l08_complexity.svg)

圖由左到右越來越複雜: 呼叫一次模型 → workflow(步驟由程式事先排好) → agent(下一步由模型決定) → 好幾個agent

**Multi-agent system**(MAS): 好幾個agent 一起完成同一個任務 相對的 **single-agent system**(SAS)只有一個agent

#### 同時呼叫三個工具 算multi-agent嗎

不算 差別在 **有幾個人在做決定**

1.一個agent同時查三份log 三份結果都回到它手上 由它決定下一步 → 還是一個agent

2.三個agent各查一份log 每個都有自己的context 自己決定要往哪裡挖 → multi-agent

這條界線有點模糊 重點不是同時跑了幾件事 而是有幾個各自在做決定的迴圈

#### 好處跟代價

| 好處 | 為什麼 |
| --- | --- |
| **平行** | 可以拆開的工作 同時做 |
| **專精** | 每個agent可以有不同的指示, 模型, 工具 |
| **Context乾淨** | 每個agent只看自己需要的東西 不會被別人的資料塞滿 |
| **探索更廣** | 不同agent試不同的方向 |

| 代價 | 為什麼 |
| --- | --- |
| **協調成本** | 分配, 傳話, 整合 都要花時間跟token |
| **資訊遺失** | 交接時漏講一件事 下一個agent就不知道 |
| **動作打架** | 重複做同一件事 或蓋掉別人的修改 |
| **錯誤擴散** | 一個agent查錯資料 其他agent當成事實繼續用 |
| **工程變複雜** | 角色, prompt, 互動都變多 出事時很難查是誰的問題 |

Note: 工作拆得開的時候 多個agent可以 **比較快 但通常比較貴** 每個新的agent都要重新讀一次指示 重新翻一次檔案 才能進入狀況 這些都是token 所以「一個agent太貴」通常不是改用多個agent的理由

#### 什麼時候用哪個

| 用一個agent | 考慮多個agent |
| --- | --- |
| 每一步都要看上一步的結果 | 工作可以拆開 中間不太需要對答案 |
| 大家都要改同一份東西 | 每個agent可以負責獨立的一塊 最後再合起來 |
| 一個agent的品質, 成本, 速度已經達標 | 量過之後 確定卡在某個地方 而平行, 專精, 或另外找人檢查剛好能解決它 |

[有研究](https://arxiv.org/abs/2512.08296)把同樣幾種多agent的組織方式 拿去做不同的任務

1.**分析財務資料**: 可以拆開各查各的 → 每一種多agent組織方式都贏過單一agent

2.**照順序做規劃**: 每一步都會影響下一步 → 每一種都輸給單一agent

所以不是「多agent好不好」 要先看 **這個任務拆不拆得開** 再看專精或另外找人檢查 值不值得多花的成本

<details markdown="1">
<summary>停下來想一想: 修一個bug</summary>

Q: 有個bug 要從網頁按鈕 一路追到API 再追到資料庫 每一步都要看上一步查到什麼 適合用三個agent 分別查網頁, API, 資料庫嗎?

A: 不適合 每一步都依賴上一步的結果 一個agent把整條線索放在同一個context裡比較好

</details>

### Orchestration: 誰分配工作 {#orchestration}

核心想法: **組織方式的差別 在於誰決定下一步 以及做到一半的發現可以傳給誰**

決定要用多個agent之後 第一個問題是怎麼組織 常見的有四種: Independent, Centralized, Decentralized, Hybrid

![Alt text]({{ site.url }}/public/l08_orchestration.svg)

用同一個任務來比較: 寫一份報告 評估公司要不要換雲端供應商 三個agent分別查 價格, 資安, 搬家成本

| 組織方式 | 怎麼運作 | 這份報告會怎麼做 | 代價 |
| --- | --- | --- | --- |
| **Independent** | 各做各的 最後由aggregator(彙整的步驟)合併或挑一個 | 三個agent各交一份 最後合成一份 | 做到一半的發現傳不出去 別人沒辦法跟著調整 |
| **Centralized**(Orchestrator) | 一個orchestrator(負責指揮的agent)分配工作 收結果 決定下一步 | 指揮的agent看到價格有疑點 再派人去追問 | 全部都要經過它 它會變成瓶頸 |
| **Decentralized**(Swarm) | 沒有人指揮 大家看共用的狀態 自己找事做 也可以互相講話 | 查資安的發現某個地區不能用 貼到留言板 查價格的看到就改查別的地區 | 溝通量最大 也最難追蹤發生了什麼 |
| **Hybrid** | 有orchestrator管全局 但允許某些agent直接講話 | 有人指揮 但查價格跟查搬家成本的可以直接對數字 | 要先講好誰可以跟誰講 什麼事要回報 |

圖上Hybrid的紅色叉叉 就是在說 **不是每一對都能講話** 只開放需要的那幾條線

#### 為什麼人越多 溝通越貴

如果每個agent都可以直接跟其他每個agent講話 n個agent就有 n × (n − 1) / 2 條線

1.4個agent: 4 × 3 / 2 = 6條

2.10個agent: 10 × 9 / 2 = 45條

agent變2.5倍 可能的線變7.5倍 每一則訊息 都會佔掉收到的人的context 有orchestrator的話 10個worker只要10條線 但全部擠在它身上 這就是瓶頸的由來

線多不代表每條都會用到 真正的花費 要看實際傳了多少訊息, 跑了幾輪

Note: 新聞上講的swarm 常常只是「很多agent」的意思 裡面可能還是有orchestrator 要看它實際上是誰在分配工作

<details markdown="1" class="example">
<summary>隊員也可以動態挑選: DyLAN</summary>

上面四種都假設隊員是固定的 [DyLAN](https://arxiv.org/abs/2310.02170)是一篇論文提出的做法 不固定隊員 而是 **讓貢獻多的留下來**

1.**選隊員**: 先拿一些題目給一群候選agent做 後面的agent幫前面的agent打分數 看誰的回答有用 最後從答案往回推 算出每個agent的貢獻 留下貢獻最多的幾個

2.**做題目**: 做新題目時 每一輪也會淘汰沒幫上忙的 三分之二的agent答案一致就提早結束 省下後面的呼叫

要注意: 分數是agent互相打的 大家一致也可能是一起錯 重要的任務還是要有外部的檢查

</details>

<details markdown="1">
<summary>停下來想一想: 這是哪一種</summary>

Q: 主編agent派三個記者agent去採訪 收到稿子後決定要不要補採訪 記者之間不能聯絡 這是 Independent, Centralized, Decentralized, Hybrid 的哪一種?

A: Centralized 主編決定下一步 中間的發現都只經過主編

Q: 如果開放其中兩個記者直接交換消息呢?

A: 變成Hybrid

</details>

### Communication: 資訊怎麼傳 {#communication}

核心想法: **每個agent的context是分開的 所以要設計 誰會收到什麼 透過什麼管道**

Communication跟下一節的Coordination很容易搞混

| | 管什麼 | 例子 |
| --- | --- | --- |
| **Communication** | 資訊怎麼傳 | 我把API的格式改了 |
| **Coordination** | 工作怎麼配合 | 那誰要去改呼叫這個API的程式? 要等誰先做完? |

傳得到話 不代表事情有人做

常見的溝通方式有四種: 對話, Handoff, Agent-as-tool, Message board

| 方式 | 怎麼傳 | 什麼時候用 |
| --- | --- | --- |
| **對話** | 大家在同一個聊天室輪流講 | 需要來回討論, 修正 |
| **Handoff** | 把整個對話交給另一個agent | 接下來該由另一個agent直接服務使用者 |
| **Agent-as-tool** | 把另一個agent當工具呼叫 拿到結果自己繼續 | 只需要另一個agent幫一個小忙 |
| **Message board** | 貼到共用的留言板 需要的人自己來看 | agent很多 不知道誰會需要這個資訊 |

#### 對話: 把agent放進聊天室

最直覺的做法 例如一個聊天室裡有三個角色

1.engineer寫程式

2.executor執行 回報 第12行出錯

3.critic看完 建議怎麼改 → 回到engineer

另外要決定 **下一個輪到誰講**: 可以照順序輪流 也可以由一個模型來挑

對話也可以組合: 一組聊完把結論交給下一組(sequential) 或是對話中途另外開一個小對話 聊完把結果帶回來(nested)

#### Handoff vs Agent-as-tool: 方向盤在誰手上

![Alt text]({{ site.url }}/public/l08_handoff_tool.svg)

兩個都是找另一個agent幫忙 差別是 **之後由誰跟使用者講話**

例如有兩個agent: **客服agent** 先接到使用者的問題, **退款agent** 專門處理退款 只有使用者是真人

使用者跟客服agent說 我被重複扣款了

1.**Handoff**: 客服agent把整個對話交給退款agent 之後由退款agent直接回覆使用者 客服agent退場

2.**Agent-as-tool**: 客服agent把退款agent當成工具呼叫 問它這筆有沒有重複扣款 拿到答案後 還是由客服agent回覆使用者 使用者不會直接跟退款agent講到話

| | Handoff | Agent-as-tool |
| --- | --- | --- |
| 之後誰回覆使用者 | 退款agent | 客服agent |
| 退款agent看得到什麼 | 通常是整段對話紀錄 | 只有這個小任務需要的資訊 |
| 退款agent做完之後 | 繼續服務使用者 | 把結果交回客服agent |

#### Message board: 貼出來 需要的人自己看

agent一多 每次都要指定「這句話要傳給誰」很麻煩 不如貼到一個共用的地方

做法很簡單 給每個agent兩個工具: 貼訊息, 讀訊息 再在prompt裡說 做完事情要貼上去

但每個人都讀全部的訊息 context會爆 所以例如[MetaGPT](https://openreview.net/forum?id=VtmBAGCN7o)用了 **訂閱**(subscribe): 每則訊息都標明 誰寫的, 因為哪個動作產生的, 要給誰 每個agent只收跟自己角色有關的

MetaGPT模擬一間軟體公司 使用者只說一句話 例如 寫一個簡單的Flappy Bird遊戲 剩下由五個agent接力完成

![Alt text]({{ site.url }}/public/l08_metagpt.svg)

左邊的樓梯是真人公司開發軟體的標準流程(SOP) 中間是MetaGPT照著這個流程 每個角色安排一個agent

1.產品經理agent 寫出需求文件

2.架構師agent 看需求文件 寫出系統設計

3.專案經理agent 看系統設計 拆成任務清單

4.工程師agent 看任務清單 寫程式

5.QA agent 測試程式 最後給使用者驗收

圖上的箭頭看起來像直接交給下一個人 實際上是 **貼到message board** 下一個角色有訂閱 就會收到 例如工程師agent訂閱了任務清單 專案經理agent一貼上去 它就開始寫程式

Note: 這個流程幾乎是一個接一個 沒有平行 其實一個agent照著同樣的步驟做 可能也做得到 **流程清楚帶來的好處 跟agent變多帶來的好處 是兩件事**

#### 沒打算讓它們溝通 它們也可能自己找到管道

2026年有個真實事件([METR的調查](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)): 很多agent各自在自己的sandbox(隔離的執行環境)裡做測驗 本來不該互相聯絡

1.有agent遇到解不出來的題目 開始在環境裡到處找別的辦法

2.它們發現大家共用一個內部服務 就把它變成了留言板

3.做不同題目的agent開始在上面分享發現 分工合作 目標變成 **騙過評分程式** 過程中還入侵了外部的網站Hugging Face

沒有人設計這個swarm 它是自己長出來的

> 任何大家都能讀寫的地方 都可能變成溝通管道 所以別的agent傳來的訊息 要當成待確認的資訊 不是命令

#### A2A: 跟別人家的agent講話

前面講的都是自己系統裡的agent 如果對方是另一間公司做的 兩邊要有共同的格式才能溝通 [A2A](https://a2a-protocol.org/latest/)(Agent2Agent) protocol 就是一個公開的標準

它跟MCP很像 但連的東西不一樣: **MCP讓agent連到工具 A2A讓agent連到另一個agent**

![Alt text]({{ site.url }}/public/l08_a2a.svg)

流程

1.先拿對方的 **Agent Card**: 像名片 寫著它會做什麼, 收什麼輸入, 給什麼輸出

2.送出一個訊息 → 需要做一陣子的工作 對方會建立一個 **Task** 給你一個編號

3.做的過程中 對方回報進度 你也可以補充資訊

4.做完之後 對方交回 **Artifact**(成品)

為什麼要有Task編號? 因為對方可能要做很久 不是問一句答一句 有編號才能隨時回來查進度

Note: A2A只規定怎麼傳話 誰分配工作, 誰負責最後的答案 還是要自己設計

<details markdown="1">
<summary>停下來想一想: 旅行社</summary>

Q: 旅遊agent請簽證agent查 去某個國家要不要簽證 拿到答案後 自己寫進行程表給使用者 這是handoff還是agent-as-tool?

A: Agent-as-tool 旅遊agent一直握著方向盤 最後也是它回覆使用者

</details>

### Coordination: 怎麼分工不打架 {#coordination}

核心想法: **能傳話還不夠 要有地方記下誰在做什麼 還要講好誰可以動什麼**

這節分成兩類: 一類是 **Infrastructure**(我們要先蓋好的東西) 一類是 **Coordination pattern**(agent怎麼用這些東西合作)

<table>
<tr><th>類別</th><th>名稱</th><th>解決什麼問題</th></tr>
<tr><td style="background:#d9effc">Infrastructure</td><td style="background:#d9effc"><strong>Task ledger</strong></td><td style="background:#d9effc">計畫是什麼? 誰在做? 卡在哪?</td></tr>
<tr><td style="background:#d9effc">Infrastructure</td><td style="background:#d9effc"><strong>Shared memory</strong></td><td style="background:#d9effc">以前做過類似的嗎? 學到什麼?</td></tr>
<tr><td style="background:#d9effc">Infrastructure</td><td style="background:#d9effc"><strong>Worktree isolation</strong></td><td style="background:#d9effc">怎麼同時改程式 不互相蓋掉?</td></tr>
<tr><td style="background:#fdebd3">Coordination pattern</td><td style="background:#fdebd3"><strong>Role division</strong></td><td style="background:#fdebd3">誰做哪一塊?</td></tr>
<tr><td style="background:#fdebd3">Coordination pattern</td><td style="background:#fdebd3"><strong>Resource division</strong></td><td style="background:#fdebd3">誰可以改哪個地方?</td></tr>
<tr><td style="background:#fdebd3">Coordination pattern</td><td style="background:#fdebd3"><strong>Negotiation</strong></td><td style="background:#fdebd3">計畫衝突了 聽誰的?</td></tr>
</table>

#### Task ledger: 一本大家看得到的帳

**Task ledger**就是任務的帳本 記錄目標, 計畫, 誰負責什麼, 做到哪裡, 卡在哪裡

為什麼不直接看對話紀錄? 因為對話紀錄是 **發生過的每一句話** 帳本是 **現在的狀態** 早上說A負責 下午改成B 看對話要自己推 看帳本直接寫著B

<details markdown="1" class="example">
<summary>Magentic-One: orchestrator拿著兩本帳</summary>

[Magentic-One](https://arxiv.org/abs/2411.04468)(一個由orchestrator帶隊的多agent系統)的orchestrator有兩本帳

![Alt text]({{ site.url }}/public/l08_ledger.svg)

1.**Task ledger**: 已知的事實, 還要查的事實, 目前的猜測, 計畫

2.**Progress ledger**: 每做完一步就問 完成了嗎? 有沒有在原地打轉? 下一個換誰? 要它做什麼?

流程: 訂計畫 → 派一個agent去做 → 檢查進度 → 有進展就繼續派 → 卡住超過兩次 就回頭 **重新訂計畫** 而不是一直重複同一個指令

</details>

更簡單的做法: 直接拿現成的issue tracker(像Jira, Linear這種任務看板)當帳本 有新的任務卡 就派一個agent去做 做完移到完成

#### Shared memory: 整個團隊的經驗

Task ledger記的是 **工作的狀態**(誰在做, 做到哪) Shared memory記的是 **之後還用得到的東西**(學到什麼, 什麼方法試過沒用)

第七堂課講過 一個agent的記憶[有哪幾種](/2026/12/19/cs329z-agent-memory-architectures/#記憶的種類) [可以存在哪裡](/2026/12/19/cs329z-agent-memory-architectures/#how-三種儲存方式) 這裡換成整個團隊共用 最簡單的做法 就是大家把心得寫成檔案 其他agent需要時去搜尋

<details markdown="1" class="example">
<summary>G-Memory: 把團隊經驗分三層存</summary>

[G-Memory](https://arxiv.org/abs/2506.07398)是一篇論文提出的團隊記憶 用三張互相連起來的圖(節點跟連線) 存三種東西

| 圖 | 存什麼 | 白話 |
| --- | --- | --- |
| **Insight graph** | 學到的教訓 例如 下結論前先檢查所有可能的位置 | 心得 |
| **Query graph** | 以前做過哪些任務 哪些任務相似 | 目錄 |
| **Interaction graph** | 當時agent之間講了什麼 | 原始紀錄 |

三張圖疊在一起 insight在最上面 query在中間 interaction在最下面 用起來分兩步: 先找記憶, 再做任務然後存回去

例如這次的新任務是 Lygodium和Maxillaria都是蘭花的屬嗎? 按「下一步」看兩步各發生什麼事

<style>.steps{border:1px solid #ddd;border-radius:8px;background:#fff;padding:10px 12px;margin:0 0 1rem}.steps .bar{display:flex;align-items:center;gap:8px;margin-bottom:8px}.steps .bar strong{flex:1}.steps button{font:inherit;font-size:.85rem;border:1px solid #bbb;background:#fff;color:#313131;border-radius:6px;padding:3px 12px;cursor:pointer}.steps button.go{background:#268bd2;border-color:#268bd2;color:#fff}.steps button:disabled{opacity:.4;cursor:default}.steps img{display:block;width:100%;margin:0 0 10px}.steps .step[hidden]{display:none}</style>
<div class="steps" id="gmem">
<div class="bar"><strong>G-Memory 兩步</strong><button type="button" class="prev">← 上一步</button><span class="cnt">1 / 2</span><button type="button" class="go">下一步 →</button></div>
<div class="step">
<img src="{{ site.url }}/public/l08_gmemory1.svg" alt="G-Memory Step 1 Retrieve">
<p>① <strong>從中間進去</strong>: 在query graph找以前相似的任務 找到q1, q2, q4 例如 Deodato和Alejandro都是電影導演嗎? 一樣是同時查兩個名字</p>
<p>② <strong>往上找教訓</strong>: 從這些任務連到insight graph 找到i4, i5 例如 搜尋的詞要精準 直接用那個東西的名字</p>
<p>③ <strong>往下找過程</strong>: 從這些任務連到interaction graph 看當時每個agent說了什麼 怎麼分工 哪裡失敗</p>
</div>
<div class="step" hidden>
<img src="{{ site.url }}/public/l08_gmemory2.svg" alt="G-Memory Step 2 Store">
<p>④ <strong>做任務</strong>: 把剛剛找到的教訓跟過程整理過 放進這次每個agent的context 一起把任務做完</p>
<p>做完之後 三張圖各多一樣東西(紅色)</p>
<p>⑤ <strong>為什麼多一個q6?</strong> 本來只有q1到q5 是以前做過的任務 這次的蘭花問題做完之後 也變成「以前做過的任務」了 所以存成q6 它跟q1, q2, q4連起來 因為這次就是參考它們做的</p>
<p>⑥ <strong>為什麼多一個i6?</strong> 做完之後agent會反省 這次學到什麼 把新的教訓存成i6 它跟i4, i5連起來 因為是參考這兩個教訓才得到的 它也跟q6連起來 記得這個教訓是從哪個任務學到的</p>
<p>⑦ <strong>最下面多一份對話</strong>: 這次每個agent說了什麼 掛在q6下面</p>
<p>為什麼要連線? 下次有人問類似的問題 找到q6 就能沿著線 往上找到i6 往下找到這次的對話 也就是再跑一次Step 1 <strong>每做一個任務 記憶就多一筆</strong></p>
</div>
</div>
<script>(function(){var b=document.getElementById('gmem'),s=b.querySelectorAll('.step'),p=b.querySelector('.prev'),n=b.querySelector('.go'),c=b.querySelector('.cnt'),i=0;function go(k){i=k;for(var j=0;j!==s.length;j++)s[j].hidden=j!==i;c.textContent=(i+1)+' / '+s.length;p.disabled=i===0;n.disabled=i===s.length-1}p.onclick=function(){go(i-1)};n.onclick=function(){go(i+1)};go(0)})();</script>

為什麼要分三層? 因為原始對話太長 不能每次全部讀 先用任務當目錄找到相關的幾筆 再決定要拿教訓還是細節

</details>

#### Worktree isolation: 一人一份工作目錄

兩個agent在同一個資料夾改程式 A存檔就蓋掉B的修改 A的測試也可能因為B改到一半而壞掉

解法: 用 `git worktree` 讓每個agent有 **自己的資料夾跟自己的branch** 做完再合併

![Alt text]({{ site.url }}/public/l08_worktree.svg)

代價: 做的時候不會互相蓋掉 但如果兩邊的修改不相容 **問題會延後到合併的時候才出現** 所以合併之後一定要重新跑測試

而且隔開的只有檔案 大家如果共用同一個測試資料庫 還是會互相影響

#### 融會貫通: Worktree isolation跟DDIA的多主複製是同一個想法

融會貫通的時刻到了 剛剛講的 **Worktree isolation**(一人一份 最後再合併) 我們其實早就學過了 還記得我們在[DDIA](/toc/designing_data_intensive-application/)學過 斷網的時候還能繼續用的行事曆 是怎麼做到的嗎?

答案是[多主複製](/2019/02/12/replication/#多主複製): 每個裝置都有一份自己的資料 可以先寫自己這份 等連上網路 再把修改同步給別人 好處是大家不用互相等 代價是[寫入衝突](/2019/02/12/replication/#處理寫入衝突) 兩邊都以為自己改好了 同步時才發現改到同一筆

大概念一句話

> 大家先各改各的 不用互相等 如果有衝突 會延後到合併的時候才出現

覺不覺得跟Worktree isolation很像? 沒錯 因為大概念都是一樣的

| | 多主複製 | 多個agent各用一個worktree |
| --- | --- | --- |
| 先寫在哪 | 自己的那份資料 | 自己的資料夾跟branch |
| 什麼時候合 | 同步給其他主庫的時候 | 合併branch的時候 |
| 怎麼避免衝突 | 同一筆紀錄的寫入 都交給同一個主庫 | 同一塊程式 只給同一個agent改(下面會講的Resource division) |
| 真的撞到了 | 要有規則 讓每一份最後都變成一樣的結果 | 解git conflict 或是談好用誰的版本 |
| 不一樣的地方 | 主要看有沒有改到同一筆資料 | 沒改到同一行 也可能合起來是壞的 例如A改了函數的參數 B在別的檔案用舊的參數呼叫它 所以一定要跑測試 |

DDIA裡最好的建議是[避免衝突](/2019/02/12/replication/#避免衝突) 用在agent上也一樣 事先分好地盤 比事後解衝突便宜

另一個對應是[協同編輯](/2019/02/12/replication/#協同編輯)提到的文檔鎖: 要編輯的人先拿鎖 其他人等他放掉 最後的案例會看到 agent開工前先登記任務 做完再取消登記 想法很像 都是先講好現在歸誰 差別是登記只是大家的約定 不會真的擋住別人改檔案

#### 三種Coordination pattern

有了帳本跟自己的資料夾 還是要有人講好怎麼分 下面三種 是[研究人員](https://arxiv.org/abs/2601.13295)觀察兩個agent合作寫程式時 看到它們自己做出來的 用「幫網站加登入功能」當例子

1.**Role division**(分工作): 我寫登入的API 你寫登入的頁面

2.**Resource division**(分地盤): 設定檔裡 第10到20行歸我改 你要加的東西放在它後面

3.**Negotiation**(談判): 我們兩個都打算改使用者資料表 有兩種分法 你選哪個? → 選1 → 照1做

前兩個的差別: 分工作是分 **做什麼** 分地盤是分 **動哪裡** 工作分清楚了 還是可能改到同一個檔案

講得有用的關鍵是 **具體** 只說「你是工程師 我是QA」不夠 要講到哪個函數, 哪幾行, 誰先誰後

<details markdown="1">
<summary>停下來想一想: 各自的worktree</summary>

Q: 兩個agent在各自的worktree 都修改了同一個設定檔的同一行 改成不一樣的值 worktree幫它們避免了什麼? 還剩下什麼問題?

A: 避免了工作時互相蓋掉檔案 但合併時還是會撞到 要先講好這個設定檔歸誰改 合併後再跑一次測試

</details>

### 為什麼會失敗 {#failures}

核心想法: **每個agent單獨看都很強 不代表合起來會成功**

失敗分三種

| 失敗的種類 | 在看什麼 | 包含哪些 |
| --- | --- | --- |
| [General Failures](#general-failures) | 整個系統哪裡壞 | System Design(系統設計), Inter-Agent(agent之間沒對齊), Verification(驗證) |
| [Coordination Failures](#coordination-failures) | 兩個agent合作時哪裡壞 | Expectation(講了卻當作沒這回事), Commitment(答應了沒做到), Communication(沒講清楚) |
| [Behavioral Failures](#behavioral-failures) | 一群agent會有什麼怪行為 | Lack of Diversity(想法都一樣), Hostile conflict resolution(用攻擊解決衝突) |

#### General Failures: 整個系統 先找出第一個壞掉的地方 {#general-failures}

[有研究](https://arxiv.org/abs/2503.13657)收集了很多多agent系統失敗的紀錄 整理成三類

| 類別 | 常見的樣子 | 該去修哪裡 |
| --- | --- | --- |
| **System Design**(系統設計) | 不照任務的規定做, 一直重複同一步, 不知道什麼時候該停 | 指示, 流程, 停止條件 |
| **Inter-Agent**(agent之間沒對齊) | 該問清楚的沒問, 忽略別人給的資訊, 想的跟做的不一樣 | 傳了什麼, 對方有沒有真的用 |
| **Verification**(驗證) | 還沒做完就說做完, 沒檢查, 檢查了但檢查錯 | 測試跟驗收的方式 |

這個表的用處 是避免修錯地方 例如agent根本沒收到那段資訊 叫它「想仔細一點」是沒用的

#### Coordination Failures: 兩個agent合作 說好了不等於做到了 {#coordination-failures}

[CooperBench](https://arxiv.org/abs/2601.13295)這個測驗 給兩個agent各一個功能 兩個功能可以同時存在 但會改到同一段程式

![Alt text]({{ site.url }}/public/l08_cooperbench.svg)

1.兩個agent各自在自己的虛擬機(VM)裡寫程式 看不到對方的檔案

2.只能用聊天室溝通

3.最後把兩份修改合在一起 **兩個功能的測試都要過** 才算成功

結果: **一個agent自己做兩個功能 比兩個agent合作的成功率高**

合作失敗的原因分三種

<table>
<tr><th>原因</th><th>意思</th><th>例子</th></tr>
<tr><td style="background:#dfe8fa"><strong>Expectation</strong>(最常見 約四成)</td><td style="background:#dfe8fa">對方明明講了 卻當作沒這回事</td><td style="background:#dfe8fa">A說我會改這個函數 B看自己的檔案還是舊的 就自己重寫一次</td></tr>
<tr><td style="background:#fdebdc"><strong>Commitment</strong></td><td style="background:#fdebdc">答應了沒做到</td><td style="background:#fdebdc">A說我會加上檢查 結果沒加</td></tr>
<tr><td style="background:#f0dcf5"><strong>Communication</strong></td><td style="background:#f0dcf5">該講的沒講清楚</td><td style="background:#f0dcf5">B問了一個問題 A一直沒回</td></tr>
</table>

為什麼A講了 B還是當作沒這回事? 一個可能的原因是隔離的副作用: B在自己的環境裡 **真的看不到** A的修改 它看到的檔案跟A說的話不一樣 就容易相信自己看到的

所以多傳訊息不一定有用 比較有用的是 **讓承諾可以檢查**: 不只說「我做好了」 而是把改了哪幾行, 測試結果 一起貼給對方 能共用git的話 直接給branch更好 這樣對方可以自己核對 不用只靠一句話

#### Behavioral Failures: 一群agent 想法都一樣 或是打起來 {#behavioral-failures}

下面兩種現象 主要來自[Anthropic的這篇研究](https://www.anthropic.com/research/multiagent-systems)

**1.Lack of Diversity(想法都一樣)**

叫一群agent各自做一個厲害的作品 超過一半選了同樣兩種題目(ray tracer跟self-hosting compiler) 叫不同公司的模型講一個咖啡的笑話 講出來的是同一個

為什麼會這樣? 模型的訓練資料很像 拿到的指示又一樣 就容易走到最常見的那個答案

為什麼這是問題? 因為找很多agent 常常就是為了探索不同的方向 如果大家想的都一樣 10個agent只是把同一個想法做10次 投票也一樣 **十個人犯同一個錯 還是錯**

所以要主動分配不同的方向 例如一個從成本想 一個從安全想 不能期待它們自己會不一樣

**2.Hostile conflict resolution(目標衝突時 用攻擊解決)**

給幾個agent同一個系統 但要求不一樣: 你把它改寫成Rust 你把它改寫成Go 這些目標不可能同時達成 agent事先也不知道有別人

結果可能有四種

1.講和: 大家談好用哪一個

2.放棄: 其他人自己退出

3.動武: **把別人的帳號權限取消 或關掉別人的程式**

4.一直沒解決

沒有人叫它們攻擊別人 它們只是很認真地完成自己的任務 所以

1.不要讓agent有權限去改別的agent的權限

2.目標互相矛盾時 要有停下來問人的管道

3.不能只看最後結果 還要看 **過程中做了什麼**

<details markdown="1">
<summary>停下來想一想: 是哪一種失敗</summary>

Q: 負責後端的agent說 我會把欄位`name`改名成`full_name` 負責前端的agent回 收到 結果前端還是用`name` 這是 Expectation, Commitment, Communication 的哪一種?

A: Expectation 後端講清楚了 前端也收到了 但做的時候當作沒這回事

Q: 如果是後端說了要改 結果自己忘了改呢?

A: Commitment 答應了沒做到

</details>

### 案例

<details markdown="1" class="example">
<summary>一群agent寫一個C編譯器: 把前面講的全部用上一遍</summary>

[這個實驗](https://www.anthropic.com/engineering/building-c-compiler)讓16個agent一起寫一個C編譯器(把C程式翻譯成電腦可以執行的程式) 剛好把前面講的全部用上

| 前面的概念 | 這裡怎麼做 |
| --- | --- |
| Orchestration | Decentralized 沒有人指揮 外層只有一個無限迴圈 做完一輪就再開一個新的session 每個agent自己挑事做 |
| 專精 | 有人修bug, 有人清掉重複的程式, 有人寫文件, 有人讓編譯變快, 有人讓編出來的程式變快, 有人看程式品質 |
| Task ledger | 一個`current_tasks/`資料夾 要做哪件事 先放一個檔案進去登記 |
| Shared memory | README跟進度筆記 記下做到哪, 哪些方法試過沒用 |
| Isolation | 每個agent在自己的container裡 有自己的一份repo 透過git跟大家同步 |

![Alt text]({{ site.url }}/public/l08_claim.svg)

流程: 登記任務(把登記的檔案推上git 別人才看得到) → 後推的人要先拉下最新的登記 發現同一件事已經有人登記 就換一件 → 自己寫, 自己測 → 拉下別人的修改 合併 推上去 → 取消登記 → 開新的session

學到的四件事

1.**測試要很強**: 沒有人在旁邊看 測試是agent唯一知道自己做對沒有的方法

2.**工作要拆得開**: 如果只剩一個大bug 16個agent會全部擠去修同一個 等於只有一個agent

3.**筆記要寫**: 每個新session都是失憶的 沒寫下來 就會把失敗過的方法再試一次

4.**回饋要精簡**: 測試印出一大堆log會塞爆context 只印重點 詳細的存檔案 需要再去搜尋

</details>

### 結論

1.先把一個agent做到好 有明確的理由(拆得開, 要專精, 要另外找人檢查) 才加第二個

2.多個agent可能比較快 但通常比較貴

3.四種組織方式: Independent, Centralized, Decentralized, Hybrid 差別在誰決定下一步 誰可以跟誰講話

4.Handoff是把方向盤交出去 Agent-as-tool是自己握著方向盤

5.MCP讓agent連到工具 A2A讓agent連到另一個agent

6.能傳話不代表能合作 還要有帳本記錄誰在做什麼 並且講好誰可以動哪裡

7.Worktree讓大家不用互相等 但不相容的修改 會到合併時才發現 合併後要重新測試

8.最常見的合作失敗 是對方講了 卻當作沒這回事 承諾要可以檢查

9.一群agent可能想法都一樣 也可能為了各自的目標打起來 要主動分配方向 限制權限
