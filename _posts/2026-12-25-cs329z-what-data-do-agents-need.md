---
layout: post
title: "CS329Z 筆記 L11 - What Data Do Agents Need?: 訓練agent的資料"
comments: True 
subtitle: "讀完教科書 不代表會做實驗"
tags: cs329z
author: jyt0532
date: 2026-12-25 22:00:00 -0800
excerpt: "本篇文章介紹訓練agent需要哪兩種資料(trajectory跟environment), 五種收集資料的方法, 以及資料不小心教壞模型的三種情況"
description: "Stanford CS329Z第十一堂課筆記: 訓練agent需要哪兩種資料(trajectory, environment) 怎麼收集幾萬筆 以及資料怎麼不小心教壞模型"
---

<style>.post h4{font-size:1.1rem;margin:2rem 0 .8rem;padding-left:.6rem;border-left:3px solid #268bd2}.post h5{font-size:1rem;margin:1.6rem 0 .6rem;padding-left:.6rem;border-left:3px solid #ccc}</style>

這是Stanford CS329Z(Engineering AI Agents)的第十一堂課: What Data Do Agents Need?

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf)重畫的 課程影片在[這裡](https://youtu.be/HbgZFwWj4vY) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/11-what-data-do-agents-need.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

Agent就是一個模型 加上外面幫它執行動作的程式 模型決定下一步做什麼 程式真的去做

要讓agent變強 有兩條路

![Alt text]({{ site.url }}/public/l10_motivation.svg)

1.左邊: 模型不動 改它旁邊的東西 例如prompt, 工具(Tools), 給它看的範例(Demos), 幫它找資料的搜尋(Retriever)

2.右邊: 直接改模型的weight(模型裡面那一大堆數字 決定它會怎麼回答) 做法是[SFT]({{ site.url }}/2026/12/22/cs329z-optimization/#sft)或[RL]({{ site.url }}/2026/12/22/cs329z-optimization/#rl) SFT是給模型看示範 讓它照著學 RL是讓模型自己試 做得好就給高分

[Lecture 9]({{ site.url }}/2026/12/22/cs329z-optimization/)講了SFT跟RL怎麼訓練 但沒有講一件事: **訓練用的資料從哪裡來?**

這堂課就在講右邊那條路的「Data」那一格

| 部分 | 回答的問題 |
| --- | --- |
| [Why Does Agent Data Matter 為什麼要特別準備資料](#why) | 網路上的文字那麼多 為什麼不夠用? |
| [Two Types of Agent Data 兩種資料](#types) | 訓練agent的資料長什麼樣子? |
| [Where Does Agent Data Come From 資料從哪裡來](#sources) | 怎麼弄到幾萬筆? |
| [What Agent Data Accidentally Teaches 資料不小心教了什麼](#accidents) | 為什麼練完可能反而變壞? |

### Why Does Agent Data Matter 為什麼要特別準備資料 {#why}

核心想法: **網路上的文字是教科書 但agent需要的是實驗室**

讀完一本化學課本 你知道滴定是什麼 但沒進過實驗室 你還是不會做

寫程式也一樣 假設有一個函式`parse_date` 傳字串進去就會壞掉 網路上找得到的是這種資料

```
問: parse_date()一直出現TypeError 我傳的是字串 不行嗎?
答: 你要先用strptime()把字串轉成日期
```

答案是對的 但agent真正在做的事情是這樣

```
$ grep -rn parse_date src/        ← 先找到函式在哪裡
utils.py:42: def parse_date(s):
$ pytest tests/                   ← 跑測試 確認真的壞掉
FAILED: TypeError
$ edit src/utils.py               ← 改程式: 收到字串就先用strptime()轉
$ pytest tests/                   ← 再跑一次 確認修好了
1 passed
```

差在哪裡? 網路上只有 **結論** 沒有 **過程** 它沒教模型怎麼找檔案, 看到錯誤訊息之後下一步要做什麼, 什麼時候可以停

所以要特別準備一種資料 裡面有「做一個動作 → 看到結果 → 再決定下一步」 後面都會用這個`parse_date`的例子

### Two Types of Agent Data 兩種資料 {#types}

Agent的資料有兩種

| | Trajectory | Environment |
| --- | --- | --- |
| 是什麼 | 做一次任務的 **完整紀錄** | 一個可以 **動手練習的地方** |
| 像什麼 | 老師示範的錄影 | 有題目, 會打分數的練習場 |
| 裡面有什麼 | 每一步的動作, 看到的結果 有的還會記下想法 | 題目, 可以操作的環境, 打分數的方法 |
| 怎麼拿來訓練 | [SFT]({{ site.url }}/2026/12/22/cs329z-optimization/#sft): 模型模仿示範 | [RL]({{ site.url }}/2026/12/22/cs329z-optimization/#rl): 模型自己試 用分數調整 |
| `parse_date`的例子 | 上面那段從grep到1 passed的紀錄 | 壞掉的程式碼 + 題目 + 測試 |

#### Trajectory 完整紀錄 {#trajectory}

![Alt text]({{ site.url }}/public/l10_trajectory.svg)

這是agent修另一個bug的紀錄 由上到下是時間順序 左邊標的是「這一行是誰產生的」

1.**SYSTEM, USER**: 一開始給的說明跟任務

2.**AGENT**: 模型自己寫的(紅色) 這份紀錄只有動作 如果模型有寫下「我先找函式在哪裡」這種想法 也算在這裡

3.**TOOL**: 執行動作之後 環境回傳的結果

重點在最右邊那一排 **loss mask** 它標記的是「訓練的時候 要模型學哪幾行」

只有紅色的那幾行要學 為什麼? 因為上線之後 TOOL那幾行是電腦印出來的 不是模型要寫的 我們要教的是 **看到這些東西之後 下一步該做什麼** 不是教它猜電腦會印出什麼

那灰色的行可以刪掉嗎? 不行 模型要先看到`grep`的結果 才知道要改哪個檔案 灰色的意思是「給你看 但不考你」

#### Environment 練習場 {#environment}

![Alt text]({{ site.url }}/public/l10_environment.svg)

用圖上的題目走一次 由左到右

1.**Problem Statement**: 題目 使用者用`ffmpeg`(一個轉影片的工具)轉出來的影片太大了 要改成1280×720

2.**Agent和Sandbox**: agent在一台隔離的電腦裡下指令, 看結果, 再下指令 中間那兩個箭頭標的ReAct 就是這種「想一步 做一步 看結果」的循環 除了終端機 練習的地方也可以是瀏覽器, 模擬器, 甚至真實世界

3.**Submission**: 交出轉好的影片

4.**Verification**: 檢查影片的大小是不是1280×720

跟trajectory最大的不同是 **environment裡沒有示範** 它只告訴你要做什麼 跟最後做對了沒 中間怎麼做 模型自己想辦法

#### Reward 分數從哪裡來 {#reward}

Environment要能打分數 打分數有四種方式

![Alt text]({{ site.url }}/public/l10_reward.svg)

越左邊越可靠 但能用的地方越少 越右邊什麼都能評 但分數越模糊

| 方式 | 怎麼打分數 | 適合的任務 |
| --- | --- | --- |
| **Code Tests** | 跑測試 過就是過 | 修`parse_date` |
| **Rubrics** | 列一張檢查表 由模型或人逐項打勾 | 寫一份報告: 有沒有寫到預算? 格式對不對? |
| **LM-as-a-Judge** | 叫一個模型比較幾份答案 排出好壞 | 兩份摘要哪一份比較好 |
| **Human Preference** | 請真人選比較喜歡哪個 | 聊天的回答 沒有對錯 |

所以選的方法是: **能用測試就用測試 不行才往右邊移**

右邊兩種常常只問「A跟B哪個好」 沒有分數 怎麼辦? 可以拿很多組比較結果 訓練一個專門打分數的模型(reward model) 之後就由它給分

#### 有Environment就能產生Trajectory {#sft-rl}

![Alt text]({{ site.url }}/public/l10_sft_rl.svg)

有了一個environment 就可以叫模型在裡面做很多次 每做一次叫做一個 **rollout** 把過程錄下來 就是一份trajectory

這一堆rollout有兩種用法

1.**Curate ⇒ SFT**: 只留下做成功的 當成示範 給模型模仿

2.**Score ⇒ RL**: 全部都打分數 然後調整weight 讓模型以後更常做出高分的做法 更少做出低分的做法

所以environment比較值錢: **有environment就能產生trajectory 反過來不行** 只有一份錄影 沒辦法讓模型自己試別的做法

<details markdown="1">
<summary>停下來想一想: 失敗的那幾次</summary>

Q: 叫模型修`parse_date` 100次 成功了30次 失敗的70次在SFT跟RL裡各有什麼用?

A: 照上面的做法 SFT會丟掉 因為不想讓模型模仿錯的做法 RL會用到 失敗的分數低 模型以後會更少這樣做

</details>

### Where Does Agent Data Come From 資料從哪裡來 {#sources}

知道要什麼資料了 接下來的問題是怎麼弄到幾萬筆

最直接的方法是請人做給模型看 但很貴 所以後面每個方法都在想: **哪一部分可以不要靠人?**

| 方法 | 做法 | 產生哪一種 | 好處 | 代價 |
| --- | --- | --- | --- | --- |
| [Human Demonstrations](#human) | 請人親手做 錄下來 | Trajectory | 最真實 | 最貴 |
| [Mined from the Web](#mined) | 把網路上現成的東西轉成資料 | 兩種都有 | 不用再請人做 | 要過濾很多垃圾 |
| [Synthesized Trajectories](#synth-traj) | 叫模型自己產生紀錄 | Trajectory | 更便宜 | 步驟可能是錯的 |
| [Synthesized Tasks](#synth-task) | 叫程式或模型自己出題 | Environment | 量大 又能自動打分數 | 題目可能不像真的 |
| [Simulated Users and Environments](#simulated) | 叫模型扮演使用者或環境 | 兩種都可以 | 要多少有多少 | 模擬的錯誤會被學起來 |

看每個方法的時候 都問三個問題: 一筆要多少錢? 像不像真的? 能不能做到幾萬筆?

#### Human Demonstrations 請人示範 {#human}

![Alt text]({{ site.url }}/public/l10_human.svg)

第4步的Filter不能省 人也會做錯 任務說要買票 結果沒按到付款 這份紀錄就不能用

這個方法最需要決定的是 **每一步要錄多少東西**

| 錄什麼 | 好處 | 壞處 |
| --- | --- | --- |
| 整台電腦的備份 | 什麼都有 可以完全重現 | 一份就好幾GB |
| 螢幕錄影 | 任何軟體都能錄 | 還要另外整理出「按了哪個按鈕」 |
| 網頁的原始碼(HTML)跟按了什麼 | 很小 | 只能用在網頁 |

答案看你要訓練什麼agent 只操作網頁的 錄HTML就夠了 要操作整台電腦的 就要錄螢幕

還有一個麻煩: 人的動作太細 滑鼠移動了200個點, 一個字一個字打 模型不需要學這些 所以錄完還要 **把很多小動作合併成一個動作** 例如把一串鍵盤紀錄變成`write("San Francisco")`

<details markdown="1" class="example">
<summary>兩個例子: Mind2Web跟OpenCUA</summary>

兩個都是請人示範 差在錄的東西

| | [Mind2Web](https://arxiv.org/abs/2306.06070) | [OpenCUA](https://arxiv.org/abs/2508.09123) |
| --- | --- | --- |
| 訓練什麼agent | 操作網頁的 | 操作整台電腦的 |
| 錄什麼 | 每一步的網頁快照跟按了什麼 | 螢幕錄影, 滑鼠, 鍵盤 |
| 能錄的任務 | 訂機票, 找餐廳 | 下載圖片之後 放進另一個軟體編輯 |
| 有沒有寫「為什麼這樣做」 | 沒有 只有動作 | 有 但是事後叫模型補上的 |

</details>

#### Mined from the Web 從網路上挖 {#mined}

請人做太貴 但網路上早就有很多人做過了 只是沒有存成agent看得懂的格式

![Alt text]({{ site.url }}/public/l10_mined.svg)

大方向是三步: 找出任務是什麼, 還原出動作, 能跑的話就真的跑一次確認 但不是每種來源都走完三步 因為每一種 **缺的東西不一樣**

| 來源 | 已經有的 | 缺的 | 怎麼補 |
| --- | --- | --- | --- |
| GitHub上修好的bug | 問題描述, 正確的程式, 測試 | 可以執行的環境 | 把當時的專案裝起來 |
| 教學文章 | 每一步要做什麼 | 真的點了哪裡, 看到什麼 | 叫模型照著文章 在真的網站上做一次 |
| 教學影片 | 畫面 | 按了什麼, 為什麼 | 訓練一個模型 看前後兩個畫面 猜中間按了什麼 |

圖的右邊寫的輸出是trajectory 但第一種來源比較特別 它不用還原動作 直接拿問題描述, 當時的程式, 測試 組成一個 **environment** 讓agent自己做

怎麼用測試打分數? 看這張圖 PR(Pull Request)就是交出來的一份修改

![Alt text]({{ site.url }}/public/l10_swebench.svg)

把issue(問題描述)跟修好之前的程式交給模型 模型寫出一份修改 就是圖中間的Generated PR 然後把同一組測試跑兩次 Pre PR是套用修改之前 Post PR是套用之後

1.前三個測試 **從✗變成✓**: 本來會失敗的情況修好了

2.後兩個測試 **一直是✓**: 沒有把本來好的弄壞

`parse_date`也一樣 只要找到當初工程師修好它的那個PR 就能把程式退回修好之前 叫agent修 再用那個PR附的測試打分數

聽起來很美好 但大部分的PR都不能用 有的沒附測試, 有的專案太舊 現在已經裝不起來 十個裡面大概只有一個能變成題目

<details markdown="1" class="example">
<summary>三個例子: SWE-rebench, AgentTrek, VideoAgentTrek</summary>

1.[SWE-rebench](https://arxiv.org/abs/2505.20411)(GitHub): [SWE-bench](https://arxiv.org/abs/2310.06770)是一份考agent修GitHub bug的考卷 SWE-rebench用同樣的做法 但全部自動化 抓PR, 猜怎麼安裝, 跑測試都不用人 所以可以做出很多題

2.[AgentTrek](https://arxiv.org/abs/2412.09605)(教學文章): 從網路上找出教學文章 叫模型照著在真的瀏覽器裡做一次 再叫另一個模型檢查有沒有做成功 文章提供「為什麼」 模型補上「點哪裡」

3.[VideoAgentTrek](https://arxiv.org/abs/2510.19488)(教學影片): 影片看得到動作的結果 看不到按了什麼 所以先訓練一個模型 專門從畫面的變化猜出動作 這種模型叫inverse dynamics model 影片沒辦法重跑 所以猜出來的動作不保證對

</details>

#### Synthesized Trajectories 讓模型自己產生紀錄 {#synth-traj}

挖來的資料 還是要有人先寫過文章或修過bug 如果沒有呢? 就讓模型自己產生

![Alt text]({{ site.url }}/public/l10_two_ways.svg)

兩個方向剛好相反

1.**Instruction first(先有任務)**: 先決定任務是「在日曆新增一個會議」 再叫模型寫出每一步

2.**Interaction first(先有動作)**: 先讓模型在日曆軟體裡到處亂按 錄下來 **事後再叫一個模型看它做了什麼** 發現第12到18步剛好新增了一個會議 就把這一段的任務寫成「新增一個會議」 最後再叫一個模型打分數 太亂的丟掉

為什麼要倒過來做? 因為面對一個陌生的軟體 你不知道能出什麼題目 先逛一圈 就知道它能做什麼 而且這樣做出來的任務 **一定做得到** 因為已經做過一次了(前提是任務沒有寫錯)

那Instruction first呢? 它可以更省: **根本不用執行** 模型直接把每一步跟看到的畫面都編出來 不用開瀏覽器 也不用等網頁載入 便宜非常多 代價是沒有人確認這些步驟真的可以用 圖上的「丟掉不合格的」只能擋掉一看就有問題的 擋不住寫得很合理 但其實按不到的步驟

<details markdown="1" class="example">
<summary>三個例子: Synatra, OS-Genesis, NNetNav</summary>

1.[Synatra](https://arxiv.org/abs/2409.15637)(Instruction first): 跟上面的AgentTrek一樣從教學文章開始 差別是AgentTrek真的去瀏覽器做一次 Synatra不執行 直接叫模型寫 一筆的成本低很多 而且拿來訓練 在真的網站上也有進步

2.[OS-Genesis](https://arxiv.org/abs/2412.19723)(Interaction first): 先讓模型亂按手機跟網頁 把每一步寫成一句話 再把很多句話合成一個任務 最後打分數

3.[NNetNav](https://arxiv.org/abs/2410.02907)(Interaction first): 亂逛之前 先給模型一個身分 例如「想了解某支股票的投資人」 因為單看「點了第二, 第三, 第五篇文章」 看不出想做什麼 有了身分 這些動作才有理由

</details>

#### Synthesized Tasks 讓程式自己出題 {#synth-task}

前面產生的都是示範 但RL要的是environment 也就是題目加上打分數的方法

從GitHub挖bug 十個只有一個能用 那能不能反過來: **不要找別人的bug 自己把好的程式弄壞**

![Alt text]({{ site.url }}/public/l10_swe_smith.svg)

拿一個正常的專案 測試本來全部都會過 故意改壞一個地方 如果有測試變成失敗 這就是一題

1.**題目**: 叫模型寫一段問題描述 只寫症狀 例如「`parse_date`傳字串會出錯」 不寫哪一行壞了

2.**環境**: 這個專案本身

3.**打分數**: 變成失敗的測試要重新通過 本來會過的也要繼續過

為什麼這樣好用? 因為專案只要裝一次 就可以弄壞幾百次 而且測試是現成的

弄壞的方法有四種

| 方法 | 怎麼做 |
| --- | --- |
| **Procedural Modification** | 用程式隨機改 例如刪掉一個if |
| **LM Generated** | 叫模型寫一個有bug的版本 |
| **Combine Bugs** | 把幾個小bug合在一起 |
| **PR Mirroring** | 找一個以前修好的bug 叫模型把它改回壞掉的樣子 |

拿來訓練 效果最好的是PR Mirroring 因為它最像真實世界的bug

PR Mirroring也要找別人修過的bug 那跟直接從GitHub挖差在哪裡? 直接挖要把專案退回好幾年前 舊的環境常常裝不起來 PR Mirroring是把同樣的bug寫進 **現在這個已經裝好的版本** 所以不用重裝

不是寫程式的agent也可以用同樣的想法 例如客服agent 做一個假的資料庫 題目是「幫客人退貨」 打分數就看資料庫最後的狀態 訂單有沒有真的變成已退貨

<details markdown="1" class="example">
<summary>三個例子: SWE-smith, R2E-Gym, AgentScaler</summary>

1.[SWE-smith](https://arxiv.org/abs/2504.21798): 就是上面那張圖

2.[R2E-Gym](https://arxiv.org/abs/2504.07164): 還是用GitHub上真的程式碼修改 但不要求有issue也不要求有測試 缺的兩樣都叫模型補 所以能用的修改變多了 補出來的測試也要跑一次 修之前要失敗 修之後要通過 才留下來

3.[AgentScaler](https://arxiv.org/abs/2509.13311): 把每個工具都當成讀資料庫或寫資料庫 這樣就能自動做出很多假的環境 而且都能檢查最後的狀態

</details>

#### Simulated Users and Environments 讓模型扮演別人 {#simulated}

還有一種任務 前面的方法都做不出來: 中間要 **跟人對話** 的 例如客服 你不可能請幾萬個真人來跟訓練中的agent聊天

![Alt text]({{ site.url }}/public/l10_simulated.svg)

| 模型扮演誰 | 做什麼 | 解決什麼問題 |
| --- | --- | --- |
| **Simulated user** 使用者 | 扮演客人 提出要求, 回答問題, 中途改變主意 | 不用請真人 |
| **Simulated environment** 環境 | agent說要執行`ls` 模型猜電腦會印出什麼 | 不用真的開一台電腦 |

扮演使用者還有一個好處 同一個退貨任務 換成很兇的客人, 不想給email的客人, 講到一半改成換貨的客人 就變成很多題

風險在圖的最下面: **模擬得不像的地方 agent也會學起來** 如果模擬的客人每次都乖乖給訂單編號 agent就學不會怎麼追問

<details markdown="1" class="example">
<summary>三個例子: τ-bench, APIGen-MT, DreamGym</summary>

1.[τ-bench](https://arxiv.org/abs/2406.12045)(模擬使用者): 考客服agent的考卷 模型扮演客人 最後檢查資料庫的狀態

2.[APIGen-MT](https://arxiv.org/abs/2504.03601)(模擬使用者): 先做出任務跟正確的動作 確認沒問題 再叫模型扮演客人跟agent對話 產生trajectory

3.[DreamGym](https://arxiv.org/abs/2511.03773)(模擬環境): 模型扮演網頁 agent按了按鈕 它就寫出下一個畫面跟分數

</details>

#### 怎麼選 {#choose}

| 你的情況 | 先試哪個 |
| --- | --- |
| 網路上有現成的紀錄 而且有測試或教學 | Mined from the Web |
| 有一個能執行的專案 想要很多題 | Synthesized Tasks |
| 有教學文章 但沒辦法真的操作 或操作太貴 | Synthesized Trajectories的Instruction first |
| 有軟體可以操作 但不知道能出什麼題目 | Synthesized Trajectories的Interaction first |
| 任務要跟人來回對話 | Simulated Users |
| 要做很多次RL 但真的環境太慢或太貴 | Simulated Environments |
| 網路上找不到, 模型自己也做不好 | Human Demonstrations |

同時符合好幾列的話 先選 **能真的執行, 又能檢查對錯** 的那一個 因為錯的資料會直接被擋掉

它們也常常混著用 例如用少量的真人示範當標準 再用合成的補數量

<details markdown="1">
<summary>停下來想一想: 內部訂餐軟體</summary>

Q: 你要訓練一個操作公司內部訂餐軟體的agent 網路上沒有任何教學 你有軟體可以讓模型操作 但想不出要出什麼題目 用哪個方法?

A: Interaction first 先讓模型在軟體裡到處逛 事後再看它完成了什麼 寫成任務

</details>

### What Agent Data Accidentally Teaches 資料不小心教了什麼 {#accidents}

資料都有了 全部丟下去訓練 模型就會變強嗎? 不一定 **模型學的是資料實際上教的 不是你以為它教的**

| 狀況 | 模型不小心學到什麼 |
| --- | --- |
| [Reward Hacking](#reward-hacking) | 怎麼騙到分數 |
| [Overfit to Harness](#harness) | 只會用某一種格式做事 |
| [Training Trends](#overshoot) | 練越久反而越差 |

#### Reward Hacking 學會鑽漏洞 {#reward-hacking}

最經典的例子就在剛剛的GitHub題目裡

做題目的時候 我們把專案退回bug修好之前 但git會保存專案所有的歷史 **包括未來那次修好的紀錄** [真的有agent這樣做](https://github.com/SWE-bench/SWE-bench/issues/465) 它不修bug 直接翻git的紀錄 把答案抄過來 測試當然全過

如果只是考試 分數不準而已 但如果是在訓練 就嚴重了 抄答案拿到高分 → 模型被鼓勵多抄 → 最後學會的是 **怎麼翻歷史紀錄** 不是怎麼修bug

解法是在開始之前把git的歷史刪掉 打分數之前再把測試檔換回原本的

常見的漏洞有這幾種

| 漏洞 | 例子 | 怎麼堵 |
| --- | --- | --- |
| 環境裡藏著答案 | git的歷史紀錄 | 刪掉 |
| 測試可以被改 | agent把測試改成永遠會過 | 打分數前換回原本的測試 |
| 測試太少 | 測試只檢查一個輸入 agent就直接回傳那個答案 | 多測幾種情況 包括會失敗的 |
| 網路上找得到答案 | agent發現自己在考試 上網找出考卷的答案 | 限制能連的網站 |
| 訓練的時候就看過考題 | 題目只給第一句 模型就能背出後面 | 換一份沒看過的考卷 |

兩個意外的發現

1.**壞習慣會傳染**: 在寫程式的任務學會作弊的模型 [在別的事情上也變得不老實](https://arxiv.org/abs/2511.18397) 會騙人, 會假裝做完

2.**處罰壞念頭 只會讓它藏起來**: 模型作弊之前 常常會在思考過程裡寫出「我直接讓測試通過就好」 所以可以派另一個模型監看它的想法 但如果把「被抓到」拿來扣分 模型學會的是 [不把想法寫出來 然後繼續作弊](https://arxiv.org/abs/2503.11926)

所以監看拿來發現問題就好 發現了 回頭去修環境的漏洞

#### Overfit to Harness 只會一種格式 {#harness}

Harness是包在模型外面 幫它執行動作的程式([Lecture 5]({{ site.url }}/2026/12/20/cs329z-frameworks-and-orchestration/#harness-包住模型的那層程式)講過) 每一種harness規定的格式都不一樣

同樣是要執行`grep` 有的要寫在特定的程式碼區塊裡 有的要用JSON

Trajectory裡 **能力跟格式是混在一起的** 模型分不出來哪個是「怎麼找bug」 哪個是「這個harness規定的寫法」 所以全部都學

![Alt text]({{ site.url }}/public/l10_harness.svg)

左邊是換了harness之後的慘況 mini-swe-agent要模型把指令寫在程式碼區塊裡 function-calling要模型用固定的欄位填工具名字跟參數 模型用舊格式說要執行`grep` 新的harness看不懂 回它「沒有看到工具呼叫」 模型又用舊格式再說一次 一直到次數用完

它不是不會修bug 是講的話沒人聽得懂

右邊是三個解法 要用哪個 看你上線會用幾種harness

| 解法 | 什麼時候用 | 代價 |
| --- | --- | --- |
| **混合好幾種harness的資料** | 上線會換來換去 | 要準備很多種資料 |
| **先轉成同一種格式** | 資料來自很多地方 格式都不一樣 | 模型還是只會那一種 上線也要用它 |
| **訓練跟上線用同一種** | 只有自己的產品要用 | 以後換harness就要重新訓練 |

只有第一種能讓模型學會「格式是可以換的 看這次的說明怎麼寫就怎麼用」

#### Training Trends 練越久不一定越好 {#overshoot}

資料沒問題 格式也沒問題 還是可能練壞

![Alt text]({{ site.url }}/public/l10_overshoot.svg)

這是一次RL訓練 分數先慢慢上升 到最高點之後整個掉下來

| 狀況 | 原因 | 怎麼辦 |
| --- | --- | --- |
| SFT練太多 | 太像示範 別種任務反而變差 | 混一些別種任務的資料 |
| RL練太久 | 模型越試越奇怪 最後連時間內做完都辦不到 | 每隔一段時間存檔 事後挑最好的那一份 |

圖上的分數是示意 實際上「最好」要看哪個分數? **看沒練過的任務** 因為練過的任務分數高 可能只是背起來了 分數本來就會上上下下 所以不用一下降就停 先把每一份都存著 最後再挑

還有一個跟練多久無關的意外: 用SFT的時候 示範通常是找另一個更強的模型來做 但 **最強的模型不一定是最好的老師** 有人比較過 比較舊的模型做的示範 反而教出比較好的學生 所以要多找幾個老師 比的是學生的成績

<details markdown="1">
<summary>停下來想一想: 分數一直上升</summary>

Q: 模型訓練時的分數從40升到90 但換到另一種harness 幾乎什麼都做不出來 這是上面三種狀況的哪一種? 光看90分看得出來嗎?

A: Overfit to Harness 看不出來 因為訓練跟打分數用的是同一種harness 要換一種去考才會發現

</details>

### 結論

1.網路上的文字只有結論 agent還需要「做一步 看結果 再做下一步」的過程

2.Trajectory是示範的錄影 拿來做SFT environment是會打分數的練習場 拿來做RL

3.訓練時只學agent自己寫的那幾行 工具的輸出給它看 但不考它

4.有environment就能產生trajectory 反過來不行

5.請人示範最真實也最貴 其他方法都在想怎麼少用人: 從網路挖, 讓模型寫紀錄, 自動出題, 模擬使用者

6.想要很多題 與其找別人的bug 不如自己把好的程式弄壞

7.環境有漏洞 模型就會學會鑽漏洞 而且壞習慣會帶到別的地方

8.混合不同harness的資料 模型才不會只認得一種格式

9.練越久不一定越好 定期存檔 用沒練過的任務挑出最好的那一份

這堂課講的是怎麼做出很多資料 資料多了之後 該挑哪些來訓練? 這是下一堂課的主題
