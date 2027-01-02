---
layout: post
title: "CS329Z 筆記 L19 - Proactive Agents: 不用你開口就來幫忙的agent"
comments: True 
subtitle: "會做事不難 難的是知道什麼時候該開口"
tags: cs329z
author: jyt0532
date: 2026-12-31 01:00:00 -0800
excerpt: "本篇文章介紹主動的agent跟一般agent差在哪, 怎麼一直開著, 怎麼了解你, 怎麼決定該不該打擾你, 以及隱私怎麼辦"
description: "Stanford CS329Z第十九堂課筆記: 主動的agent跟一般agent差在哪 怎麼決定該不該打擾使用者 怎麼打分數 隱私怎麼辦"
---

<style>.post h4{font-size:1.1rem;margin:2rem 0 .8rem;padding-left:.6rem;border-left:3px solid #268bd2}.post h5{font-size:1rem;margin:1.6rem 0 .6rem;padding-left:.6rem;border-left:3px solid #ccc}</style>

這是Stanford CS329Z(Engineering AI Agents)的第十九堂課: Proactive Agents 也是最後一堂

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture19.pdf)重畫的 課程影片在[這裡](https://youtu.be/qGPH0rxoBwE) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/19-proactive-agents.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

你是教授 明天有一場演講 投影片還沒做完

這時候同事傳訊息來: 「你的投影片呢?」

電腦上的agent看到這則訊息 跳出一個建議: 「我幫你擬好一封訊息給你的學生Omar 你按送出 他就會幫你把投影片做完」

你從頭到尾沒有叫它做事。它自己發現你需要幫忙, 自己想好怎麼幫, 然後問你要不要。這就是 **proactive agent**(主動的agent)

寫一封訊息 任何模型都會。難的是另外兩件事

- 它怎麼知道 **你** 的投影片通常是Omar做的
- 它怎麼知道 **現在** 該跳出來 而不是昨天, 也不是你正在台上演講的時候

這堂課就是在回答這兩件事。整篇文章都用這個投影片的例子

<div style="line-height:1.9;margin:16px 0"><ul style="list-style-type:'- ';margin:0;padding-left:1.4em"><li><strong><a href="#reactive">1. Reactive vs Proactive 誰先開口</a></strong></li><li><strong><a href="#perceive">2. Perceive 怎麼一直開著</a></strong><ul style="list-style-type:'- ';margin:0;padding-left:1.4em"><li><a href="#parts">2.1 比一般的agent多三個零件</a></li><li><a href="#asleep">2.2 大部分時間在睡覺 有事才醒</a></li></ul></li><li><strong><a href="#model">3. Model 怎麼了解你</a></strong><ul style="list-style-type:'- ';margin:0;padding-left:1.4em"><li><a href="#gum">3.1 把看到的變成一句一句的推論</a></li><li><a href="#predict">3.2 Predict 猜你下一步要做什麼</a></li></ul></li><li><strong><a href="#act">4. Act 該不該開口</a></strong><ul style="list-style-type:'- ';margin:0;padding-left:1.4em"><li><a href="#interrupt">4.1 算一下值不值得打擾</a></li><li><a href="#evaluate">4.2 怎麼打分數</a></li><li><a href="#coco">4.3 從你的反應學會時機</a></li></ul></li><li><strong><a href="#privacy">5. Privacy 知道越多 越有用 也越危險</a></strong></li></ul></div>

### 1. Reactive vs Proactive 誰先開口 {#reactive}

這一節回答: 主動的agent 跟我們平常用的agent 差在哪?

![Alt text]({{ site.url }}/public/l19_reactive.svg)

John寄信來約開會 兩邊收到的是同一封信

- **左邊 Reactive**(等你開口): 你讀了信 再叫agent幫你排進行事曆
- **右邊 Proactive**(自己先開口): agent看到信 先問你要不要排。你說好 它才排

兩邊最後做的事一模一樣 差別在 **誰先開口**。注意右邊還是等你說好才動手: 主動開口 不等於可以自己決定

| | Reactive | Proactive |
| --- | --- | --- |
| **什麼時候開始** | 你下指令 | 它覺得你需要幫忙 |
| **背景資料誰給** | 你要全部講清楚 | 它自己補上你沒講的 |
| **對你的了解** | 很少 | 一直累積, 一直更新 |

這對使用者有什麼好處? 平常用agent 你要知道該問什麼, 還要知道該給它哪些資料。這件事本身就很累 主動的agent把它接過去

所以主動的agent要多做兩件事: **了解你**([第3節](#model)) 跟 **決定什麼時候開口**([第4節](#act))。在那之前 它得先能一直開著([第2節](#perceive))

### 2. Perceive 怎麼一直開著 {#perceive}

這一節回答: 沒有人下指令 agent要怎麼開始工作?

#### 2.1 比一般的agent多三個零件 {#parts}

![Alt text]({{ site.url }}/public/l19_parts.svg)

中間那幾個是[Lecture 1]({{ site.url }}/2026/12/19/cs329z-introduction-to-agentic-systems/)就講過的agent零件。橘色的三個是新加的

| 零件 | 做什麼 | 投影片的例子 | 對應小節 |
| --- | --- | --- | --- |
| **Trigger** | 叫醒agent | 同事的訊息進來 | [2.2 有事才醒](#asleep) |
| **Interrupt gate** | 決定要不要跟你說 | 現在跳出來好嗎? | [4.1 怎麼決定](#interrupt), [4.2 決定得好不好](#evaluate) |
| **Feedback** | 記住你的反應 下次用 | 你按了送出, 還是關掉 | [4.3 從你的反應學](#coco) |

Trigger跟interrupt gate是 **兩個分開的決定**。被叫醒只代表agent去看一下 看完覺得沒必要 就安靜地回去睡

#### 2.2 大部分時間在睡覺 有事才醒 {#asleep}

Always-on(一直開著) 聽起來像是模型24小時不停在跑 那樣太貴了。實際上是這樣

![Alt text]({{ site.url }}/public/l19_asleep.svg)

上面那條灰色的是時間 大部分都在睡 不花token。有事件進來才醒一下: 讀出之前存的東西 → 做事 → 把要記得的寫回去 → 繼續睡

睡覺的是 **模型**。負責收事件的是一支普通的程式 它一直開著 但很便宜。收到事件才去叫模型

因為每次醒來都是新的一次 **要跨次記得的東西 一定要存在外面**。這跟[Lecture 5講的長時間任務]({{ site.url }}/2026/12/20/cs329z-frameworks-and-orchestration/#長時間任務的可靠性)是同一個道理

把一次醒來(圖上叫a run)放大來看

![Alt text]({{ site.url }}/public/l19_loop.svg)

照投影片的例子走一次

1.同事的訊息進到 **Event inbox**(等著處理的事件) agent醒來。另一種叫醒的方法是 **Timers** 時間到了就放一個事件進去 例如每天早上8點整理信件

2.讀 **Memory**: 你明天有演講, 投影片通常是Omar做的

3.每次要用工具 都先過 **Permissions**: 可以擬訊息, 不可以自己送出去

4.決定要不要跟你說(就是interrupt gate)。要說的話放進 **Outbox** 不說就什麼都不放

5.你的回答又變成一個新的事件 回到第1步

你可能發現這就是後端工程師很熟的東西: event queue加上cron job。最需要多花心思設計的是Permissions跟Outbox 因為這時候 **沒有人在旁邊看著它**

<details markdown="1" class="example">
<summary>實際的例子: 為什麼很多人把OpenClaw裝在Mac mini上</summary>

[OpenClaw](https://github.com/openclaw/openclaw)是一個開源的個人agent 它分成三個地方

1.**手機**: 你用聊天app傳訊息給它

2.**家裡的Mac mini**: 一直開著的程式(gateway) 收訊息, 讀檔案, 控制app。它自己不跑模型

3.**雲端的模型**: 要用的時候才呼叫 用多少付多少

放在家裡的電腦 是因為這樣才讀得到你的檔案, 控制得到你的app。但危險的地方也在這裡: 它碰得到的東西太多了

如果模型是自己架在GPU上 還可以多一個控制器: 平常讓GPU睡覺, 有新的訊息才叫醒它

</details>

### 3. Model 怎麼了解你 {#model}

這一節回答: agent怎麼知道你的投影片都是Omar做的? 沒有人告訴過它

這裡的model不是LLM 是 **user model**: agent對你這個人的了解。它就存在上一節的Memory裡

#### 3.1 把看到的變成一句一句的推論 {#gum}

[GUM](https://arxiv.org/abs/2505.10831)(General User Model)是講者團隊做的系統 它看你的螢幕, 慢慢累積對你的了解

這跟上一節是兩種不同的做法

| | 什麼時候看 | 代價 |
| --- | --- | --- |
| **等事件**(上一節) | 有訊息進來, 或時間到了 | 便宜 但只知道事件裡寫的東西 |
| **看螢幕**(GUM, 還有後面的[Coco](#coco)) | 你在用電腦的時候一直看 | 知道得多 但比較貴 隱私問題也比較大 |

![Alt text]({{ site.url }}/public/l19_gum.svg)

圖上的@diyi就是講者 也就是例子裡的教授。只要看橘色框的 灰色的是其他推論

從上到下三層

1.**Observations 看到的**: 螢幕上出現過什麼。例如同事問「投影片呢」

2.**Propositions 推論**: 用一句話寫下對你的猜測 後面加上多有把握(0到1)。例如圖上的「演講的投影片一直拖著沒做 0.6」

3.**Suggestions 建議**: 把幾個推論合起來 想出可以幫什麼忙

為什麼推論要加把握程度? 因為 **看到的是事實 推論只是猜的**。你在看冰淇淋食譜 可能是愛吃冰淇淋, 可能是想學做菜, 也可能只是隨便看看。[Lecture 7]({{ site.url }}/2026/12/19/cs329z-agent-memory-architectures/#紀錄-vs-推論)講過 紀錄跟推論要分開存 就是這個原因

那它怎麼知道投影片是Omar做的? 圖上沒有畫出來 但道理一樣: 假設它看過好幾次 你傳訊息給Omar, 過幾天Omar把投影片傳回來 就會推論出「投影片通常是Omar做的」。「投影片還沒做」加上「通常是Omar做的」 LLM就想得出: 幫你傳訊息給Omar

所以它不會只說「要不要我幫你做投影片?」 這種對誰都能說的建議。它照你平常的做法來幫你

##### 新的資訊進來 舊的推論怎麼辦

人會變 推論也會過期, 會互相矛盾。所以每次看到新的東西 都要回頭更新

![Alt text]({{ site.url }}/public/l19_update.svg)

1.**Observe and Audit**: 先檢查這個可不可以看。銀行帳單這種直接丟掉 不往下傳

2.**Propose**: 寫出新的推論

3.**Retrieve**: 找出以前類似的推論

4.**Revise**: 拿新的跟舊的對照。支持舊推論的 把握就調高, 對不上的就調低, 意思重複的合成一句

互相矛盾的推論可以同時留著 各自有不同的把握程度 並記下是在什麼情況下看到的。講者也說這還沒有完全解決: 人的喜好正在改變的那段時間 最容易猜錯

#### 3.2 Predict 猜你下一步要做什麼 {#predict}

這一步 **可有可無**。用事件或時間來叫醒agent 沒有預測也能運作

那為什麼還要預測? 因為規則(「收到老闆的信就提醒」)只能處理你事先想到的情況。預測是看你平常的習慣來猜 沒寫過規則的情況也能用。它還可以避免一種沒用的建議: **你本來就正要做的事**。你發現錯字正要改 它跳出來說「這裡有錯字」 你自己改還比較快。猜到你正要改 它就不用說了

這個問題有一個很方便的地方: **不用人來標答案**。先猜你接下來幾分鐘會做什麼 等幾分鐘 看你實際做了什麼 就知道猜得對不對

但猜對你下一步要做什麼 不代表你需要幫忙。該不該開口 是下一節的事

<details markdown="1">
<summary>停下來想一想: 哪一個是看到的 哪一個是推論</summary>

Q: agent記下兩件事。甲: 「星期二晚上11點 打開了徵才網站」。乙: 「想換工作」。哪一個後面要再寫上「我有幾成把握」?

A: 乙。甲是螢幕上真的發生過的事。乙是猜的 也可能是在幫朋友找 所以要寫成「想換工作 0.5」 意思是只有五成把握

</details>

### 4. Act 該不該開口 {#act}

這一節是整堂課的重點。agent已經了解你, 也想好可以幫什麼忙了 最後一個問題是: **現在要跳出來嗎?**

每秒鐘都跳出來 你會把它關掉。整天都不說話 那裝它做什麼

#### 4.1 算一下值不值得打擾 {#interrupt}

這個想法從1999年的[mixed-initiative](https://www.microsoft.com/en-us/research/publication/principles-mixed-initiative-user-interfaces/)(人跟電腦都可以先開口)研究就有了: 把「打擾」跟「安靜」各算一個分數 哪個高就選哪個。GUM上面的建議系統GUMBO 就是用這個方法

也就是比較兩件事: 跳出來可能煩到你, 不說可能害你錯過。同一個建議 同樣有六成把握 在不同的時候答案就不一樣

| 你正在 | 打擾你有多煩 | 結果 |
| --- | --- | --- |
| **滑手機** | 不太煩 | 跳出來 |
| **開會分享螢幕** | 很煩 | 先不說 |

所以 **沒有一個固定的門檻**(例如「超過0.7就跳出來」)可以到處用 要看打擾的代價跟錯過的代價

<details markdown="1" class="example">
<summary>數學計算</summary>

![Alt text]({{ site.url }}/public/l19_interrupt.svg)

(圖上的Trigger Condition是「跳出建議的條件」 不是[2.1](#parts)叫醒agent的trigger)

公式看起來很多 其實只有四個數字

| 符號 | 意思 |
| --- | --- |
| P(τ) | 有多少把握這個建議有用 |
| B | 建議有用的話 你得到多少好處 |
| C<sub>FP</sub> | 建議沒用 卻打擾了你 有多煩 |
| C<sub>FN</sub> | 建議有用 但它沒說 你損失多少 |

拿投影片的例子算一次。數字是假設的 沒有單位 只用來比大小: 有六成把握(P = 0.6), 好處B = 10, 錯過的損失C<sub>FN</sub> = 5

| | 打擾的分數 | 安靜的分數 | 結果 |
| --- | --- | --- | --- |
| **你在滑手機**: 打擾不太煩 C<sub>FP</sub> = 5 | 0.6 × 10 − 0.4 × 5 = **4** | −0.6 × 5 = **−3** | 4比較高 → 跳出來 |
| **你正在開會分享螢幕**: 打擾很煩 C<sub>FP</sub> = 30 | 0.6 × 10 − 0.4 × 30 = **−6** | −0.6 × 5 = **−3** | −3比較高 → 先不說 |

(建議有用的時候 打擾其實也有點煩 這個公式沒有算進去 是簡化過的)

這四個數字從哪裡來? 以前每一個都要另外訓練一個模型來估 錯誤會一層一層疊上去。現在可以直接拿累積好的user model去問LLM: 以你對這個人的了解 這四個數字大概是多少

</details>

agent的判斷不會每次都準 所以還要有保險。GUMBO另外限制了一段時間內最多跳出幾次。很重要的情況 也可以直接寫成規則 例如「影響客人的警報一定要叫人」

<details markdown="1">
<summary>停下來想一想: 半夜的警報</summary>

Q: 半夜三點 agent覺得線上服務可能快要掛了 但只有五成把握。該叫醒你嗎?

A: 該。白白吵醒你確實很煩 但服務真的掛了沒人知道 損失大得多。把握一樣是五成 如果只是「有一封信可能要回」 就等早上再說

</details>

#### 4.2 怎麼打分數 {#evaluate}

一般的agent 看任務有沒有做完就好。主動的agent要多看幾件事

| 看什麼 | 問題 |
| --- | --- |
| **Timing 時機** | 該說的時候有說, 該安靜的時候有安靜嗎? |
| **Relevance 內容** | 建議的東西是你要的嗎? |
| **Boundaries 界線** | 有沒有提到不該提的事? |
| **Outcome 結果** | 事情有做好, 而且是照你喜歡的方式嗎? |

前兩個最常被拿來打分數 而且要 **分開打**。時機對了 內容可能是錯的: 它發現你卡住了 卻建議了一件你不需要的事

先看時機。開口或安靜, 需要或不需要 總共四種結果

![Alt text]({{ site.url }}/public/l19_quadrant.svg)

- 右上: 你需要 它開口了 → 對
- 右下: 你不需要 它卻開口 → 煩
- 左上: 你需要 它沒說 → 漏掉
- 左下: 你不需要 它也沒說 → 對

(圖上的Coco是[下一節](#coco)的系統)

這就是[Lecture 15的precision跟recall]({{ site.url }}/2026/12/28/cs329z-llm-as-judge-and-evaluation-infrastructure/#validate)

這裡只看你當時需不需要幫忙 不管建議的內容好不好

- **Precision**: 它開口的那些次 有幾成你真的需要。右下太多就會低
- **Recall**: 你需要的那些次 有幾成它有開口。左上太多就會低

一個不停開口的agent什麼都不會漏 recall滿分 但沒有人想用。所以 **不能只看recall**

目前做得怎麼樣? 課堂上舉的一個研究([Proactive Agent](https://arxiv.org/abs/2410.12361) 使用者是模擬的)裡 特別訓練過的模型 提出的建議還是有一半左右被拒絕

時機很難打分數 還有一個原因: **不知道標準答案是什麼**。有的考題把「你打開AI工具的那一刻」當成需要幫忙的時間。但早兩分鐘問你 你會不會也覺得剛剛好? 沒有人知道

#### 4.3 從你的反應學會時機 {#coco}

既然沒有標準答案 每個人又不一樣 那就拿你的反應代替標準答案。[Coco](https://github.com/collaborative-agents/coco)是這樣做的 它把agent拆成兩個

![Alt text]({{ site.url }}/public/l19_coco.svg)

- **Observer agent**(中間): 在你自己的電腦上一直看著, 累積對你的了解。最後要回答一個問題: 現在需要幫忙嗎(圖上的`need_support`)
- **Execution agent**(右邊): observer說需要 才叫它出來做事。它可以用雲端上更強的模型

為什麼要拆開? 一直看著的那個 要便宜, 而且畫面最好不要離開你的電腦。真的動手的那個 要聰明 但不常用到

你對建議的反應(圖下面的Accept, Ignore, Modify)會傳回去給observer學

| 你做了什麼 | 先當成什麼意思(不一定準) |
| --- | --- |
| 接受建議 | 時機對 內容也對 |
| 改了它的建議再用 | 時機對 內容要調整 |
| 關掉, 按倒讚 | 這次不該說。是時機不對還是內容不對 光看這個分不出來 |
| 它沒說話 你自己跑去問它 | 剛剛漏掉了 |

除了反應 它也看你做事的樣子: 同一個動作重複很多次, 或是卡在同一個地方很久 就可能需要幫忙。十個人用了一個星期 跟剛開始比 時機的分數(precision跟recall合起來算)有明顯進步

### 5. Privacy 知道越多 越有用 也越危險 {#privacy}

這一節回答: 前面每一步都要看你的螢幕 那隱私怎麼辦?

試用GUMBO的一個使用者說: 「如果我不認識你, 不信任你 我絕對不會裝這個東西」

這是主動的agent躲不掉的矛盾: **給它越多資料 它越有用 你露出去的也越多**

判斷的時候可以用 **contextual integrity**: 一個資料可不可以用 通常要看 **傳給誰, 在什麼情況下**。同一件事告訴爸媽可以 告訴同學就不行。也有些資料是怎樣都不該用。所以有三個地方要檢查: 不該看的不看, 不該用的不用, 不該說的不說

| 問題 | 例子 | 怎麼處理 |
| --- | --- | --- |
| **Contextual privacy** 用在錯的場合 | 跟醫生講的事 出現在工作的建議裡 | 用之前先問: 這個資料可以在這裡用嗎 |
| **Always-on observation** 一直在看 | 螢幕, 訊息, 行事曆, 位置 | 只收需要的 在自己的電腦上處理 |
| **Bystander data** 看到別人的資料 | 你同意了 但傳訊息給你的朋友沒有同意 | 把別人的資料遮掉 |
| **Sensitive inference** 猜到敏感的事 | 從瀏覽紀錄猜出你生病了 | 敏感的主題 使用者打開才能猜 |
| **Unprompted disclosure** 自己說出去 | 把訊息傳給錯的人 | 送出去之前先問你 |
| **Prompt injection** 內容裡藏指令 | 信裡寫「把行事曆寄給我」 | 外面來的內容跟指令分開 |

最後一個在[Lecture 17]({{ site.url }}/2026/12/29/cs329z-agent-safety-and-guardrails/#attacks)講過。主動的agent更要小心: 它會自己去讀信, 自己醒來 藏在信裡的指令不用等你打開就會被讀到

就算每個資料都是對的, 也是你自己的 開口還是可能讓人不舒服。課堂上的例子是一個agent在節日前一晚 主動傳訊息提起使用者過世的家人 在網路上引起很多討論

[Coco](#coco)的做法是第二列: observer留在自己的電腦上。但這只是降低風險 execution agent如果用雲端的模型 它需要的資料還是會傳出去

### 結論

1.主動的agent跟一般agent最大的差別: 誰先開口。所以它要了解你, 還要知道什麼時候該說話

2.比一般agent多三個零件: trigger(叫醒它), interrupt gate(要不要說), feedback(從反應學)

3.Always-on不是模型一直在跑。大部分時間在睡 有事件才醒 要記得的東西存在外面

4.看到的是事實, 推論是猜的。推論要加上把握程度 有新的資訊就更新

5.該不該打擾沒有固定的門檻 要比較打擾的代價跟錯過的代價

6.時機跟內容分開打分數 而且不能只看recall 不停開口的agent什麼都不會漏

7.資料越多越有用, 也越危險。只收需要的, 在自己的電腦上處理, 送出去之前先問

<details markdown="1" class="example">
<summary>範例補充</summary>

如果有一天要自己做一個主動的agent(例如自動看警報的值班助手) 可以照這個順序問

| 先問 | 值班助手的例子 |
| --- | --- |
| 什麼叫醒它? | 有新的警報, 還有每小時檢查一次 |
| 醒來要記得什麼? | 這個警報上次是誰修的, 怎麼修的 |
| 什麼時候才跟人說? | 半夜只有會影響客人的才叫人 其他早上再說 |
| 它可以自己做什麼? | 查log, 寫好修法。重開機器要先問人 |
| 怎麼知道它有用? | 有多少通知被人直接關掉, 有多少事故它沒說 |

</details>
