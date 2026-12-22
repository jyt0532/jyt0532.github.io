---
layout: post
title: "CS329Z 筆記 L9 - Optimization: 自動改prompt跟訓練模型"
comments: True 
subtitle: "prompt要自己慢慢改 還是讓程式幫你改?"
tags: cs329z
author: jyt0532
date: 2026-12-22 13:00:00 -0800
excerpt: "本篇文章介紹什麼時候該做optimization, 怎麼自動改prompt(few-shot, MIPROv2, GEPA), 怎麼訓練模型(SFT, RL, on-policy distillation), 以及該選哪一種"
description: "Stanford CS329Z第九堂課筆記: 什麼時候該做optimization 怎麼自動改prompt(MIPROv2, GEPA) 怎麼訓練模型(SFT, RL, distillation) 以及該選哪一種"
---

<style>.post h4{font-size:1.1rem;margin:2rem 0 .8rem;padding-left:.6rem;border-left:3px solid #268bd2}.post h5{font-size:1rem;margin:1.6rem 0 .6rem;padding-left:.6rem;border-left:3px solid #ccc}</style>

這是Stanford CS329Z(Engineering AI Agents)的第九堂課: Optimization

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture09.pdf)重畫的 課程影片在[這裡](https://youtu.be/e_m99aR7_3Q) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/09-optimization.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

### 前言

先猜一題 要叫模型解數學題 題目後面加哪一句話 答對率最高?

A.Let's think step by step(我們一步一步想)

B.Take a deep breath and work on this problem step-by-step(深呼吸 一步一步解這題)

C.Let's combine our numerical command and clear thinking to quickly and accurately decipher the answer(結合數字能力跟清楚的思考 又快又準地解出答案)

在[提出這個實驗的論文](https://arxiv.org/abs/2309.03409)裡 答案是B 而且換一個模型 答案可能又不一樣

重點不是記住B 而是 **你事先猜不到** 唯一的辦法是準備一批題目 每一句都實際跑一次 看誰分數高

既然如此 「想一句新的, 跑分數, 留下比較好的」這個迴圈 為什麼要人來做? 交給程式做 就是這堂課的optimization

> 不再自己猜怎麼改系統 而是準備好資料跟評分標準 讓程式去找分數最高的版本

可以改的東西有兩種

1.**Context**: 模型這一次看得到的全部文字 例如指示跟範例 模型本身不動

2.**Weight**: 模型內部的參數(幾十億個數字 決定它會說出什麼) 改了就是重新訓練這個模型

這堂課分五個部分

| 部分 | 回答的問題 |
| --- | --- |
| [Conditions 什麼時候該做optimization](#conditions) | 要先準備好什麼? |
| [Context Optimization 改模型看到的文字](#context) | 怎麼自動找到更好的指示跟範例? |
| [Weight Optimization 改模型本身](#weight) | 怎麼訓練模型做得更好? |
| [Optimization with Agents 讓agent來改](#agents) | 能不能連系統的程式碼都自動改? |
| [Which Strategy to Use 該選哪一種](#which) | 先改context 還是先改weight? |

### 什麼時候該做optimization {#conditions}

核心想法: **資料, 系統, 評分標準 三個都要有 才能開始**

![Alt text]({{ site.url }}/public/l09_pillars.svg)

整篇文章的前半段都用同一個例子: **行事曆小幫手** 輸入一封email 輸出活動的標題跟時間 自動加進行事曆

| 三根支柱 | 行事曆小幫手的例子 | 少了它會怎樣 |
| --- | --- | --- |
| **Data 資料** | 100封email 跟每封正確的活動標題跟時間(標準答案) | 沒有東西可以試 |
| **System 系統** | 一個prompt 加上呼叫模型, 把結果加進行事曆的程式 | 沒有東西可以改 |
| **Evaluation 評分標準** | 輸出跟標準答案一樣 就得1分 | 改完不知道是變好還是變壞 |

這三根支柱就是[Lecture 5的「做agent要顧好三件事」]({{ site.url }}/2026/12/20/cs329z-frameworks-and-orchestration/#做agent要顧好三件事) 那時候重點是[把系統寫成可以被優化的樣子]({{ site.url }}/2026/12/20/cs329z-frameworks-and-orchestration/#把prompt當程式寫) 這堂課講的是優化的過程本身

#### 模型越來越強 還需要改prompt嗎

「深呼吸」這種咬文嚼字 確實越來越不需要 但還有另一件事 模型再強也幫不了你: **它不知道你沒講的要求**

行事曆小幫手的第一版prompt只寫「抽出活動的標題跟時間」 但你心裡還有好幾個要求沒寫出來

1.時間要寫成`2026-12-24T15:00`這種格式 不然行事曆程式讀不懂

2.一封信提到兩個活動 兩個都要列出來

3.標題要寫出跟誰 「跟Amy討論預算」比「開會」有用

模型公司負責把模型訓練得什麼都會一點 但把它調整到剛好符合 **你的** 任務 這最後一段路(last-mile adaptation)只能你自己走

你可以慢慢想 把每個要求都寫進prompt 但很容易漏 另一個做法是 **把要求藏在標準答案裡** 100個答案的時間都寫成`2026-12-24T15:00` 程式把答錯的題目, 模型的輸出, 標準答案一起拿給一個模型看 它一比就知道是格式不對 再把規則補進prompt(後面的GEPA就是這樣做)

有時候標好的答案 比你自己寫的說明 更能講清楚你要什麼

#### 先把資料分成三份

| 哪一份 | 拿來做什麼 | 行事曆小幫手 |
| --- | --- | --- |
| **Train set** | 找範例, 看錯在哪裡, 想新的prompt | 50封 |
| **Dev set** | 比較好幾個版本 挑最好的 | 30封 |
| **Test set** | 全部改完之後 只量最後一次 | 20封 |

為什麼要分開? 就像用考古題準備考試 練習的題目考再高分 也可能只是背答案 要用沒看過的題目 才知道是不是真的會

改的過程中 「夠不夠好」都看dev set 如果看了test set又回去改 它就變成另一份考古題 要再準備一份新的

<details markdown="1">
<summary>停下來想一想: 客服信分類</summary>

Q: 你想自動改進一個把客服信分類的prompt 手上有這個prompt跟5000封客服信 但沒有人標過每封信的正確分類 三根支柱還缺哪一個?

A: 缺評分標準 有信也有系統 但沒有正確分類可以比對 就算不出分數 也就不知道哪個prompt比較好 標準答案雖然放在資料裡 但它是用來評分的 所以要先請人標一批

</details>

### Context Optimization 改模型看到的文字 {#context}

核心想法: **模型不動 自動試很多種指示跟範例 留下分數最高的**

| 種類 | 改什麼 | 怎麼找到更好的 |
| --- | --- | --- |
| [Few-shot Optimization](#few-shot) | prompt裡的 **範例** | 收集做對的紀錄當範例 試不同的組合 |
| [Reflective Optimization](#reflective) | prompt裡的 **指示**(也可以連範例一起) | 讓模型看之前的結果 想想哪裡可以更好 再寫一版 |

#### Few-shot Optimization {#few-shot}

**Few-shot** 是在prompt裡放幾個做好的範例 模型看了就知道要照著做 不用重新訓練 例如行事曆小幫手的prompt 加上一個範例之後長這樣

```
抽出活動的標題跟時間

[範例]
email: 我們明天下午3點討論預算 Amy (12月23日寄出)
推理: 信是12月23日寄的 明天就是12月24日 下午3點是15:00
答案: 跟Amy討論預算, 2026-12-24T15:00

[現在要做的題目]
email: 我們後天早上10點開會 Bob (12月23日寄出)
```

範例像考試時放在旁邊的小抄 每次問模型 都要一起貼進prompt

放什麼範例 對結果影響很大 甚至同樣幾個範例 只是換個順序 模型的表現就可能差很多([Fantastically Ordered Prompts](https://arxiv.org/abs/2104.08786)這篇論文的發現) 光看是看不出哪一種比較好的 所以不要憑感覺挑 **多試幾種 用dev set的分數挑最好的** 分數就是跟標準答案比 答對幾題

知道怎麼挑了 剩下兩個問題: 範例從哪裡來? 要放哪幾個?

##### 範例從哪裡來: 叫模型自己寫 答對的才留下來

上面的範例有三樣東西: email, 推理, 答案 我們手上的資料只有email跟標準答案 沒有推理 但讓模型先寫推理再回答 通常會更準([Lecture 1]({{ site.url }}/2026/12/19/cs329z-introduction-to-agentic-systems/#為什麼agent要把推理寫出來)講過為什麼) 所以範例最好連推理一起示範 可是要人幫每一封信寫推理 太累了

解法: **叫模型自己寫推理 答對的才留下來** 這叫 **bootstrap**(用自己的輸出 來幫助自己)

先看比較早用這個想法的[STaR](https://arxiv.org/abs/2203.14465) 它留下來的紀錄不是放進prompt 而是拿去訓練模型 所以其實是在改weight 先講它 是因為等一下的DSPy用同樣的方法收集範例

![Alt text]({{ site.url }}/public/l09_star.svg)

圖上的Rationale就是推理 從左邊的Question開始看 一樣拿Amy那封信當例子 標準答案是12月24日15:00

1.**答對了(Correct Answer)**: 模型寫「明天就是12月24日」 答案也對 就把 **問題, 推理, 答案** 存起來

2.**答錯了(Wrong Answer)**: 模型把明天算成12月25日 這份推理跟答案都不要 改給它提示(Hint) 直接告訴它正確答案是12月24日 叫它重寫一份推理 說明為什麼是24日 重寫後的答案跟標準答案一樣 才把新的這份存起來

3.**Finetune**: 用存起來的紀錄訓練模型 模型變強 再從頭跑下一輪

**Fine-tune** 是拿已經訓練好的模型 用一小批資料再練一下 不是從頭訓練 **練就是調整weight** 讓它下次更容易寫出正確答案 學進weight之後 就不用每次都貼範例

有提示這一步 模型本來不會的題目 也能變成訓練資料

##### 要放哪幾個: 隨機抽 用分數挑

[DSPy](https://arxiv.org/abs/2310.03714)(一套把prompt當程式寫, 可以自動優化的工具)一樣收集做對的紀錄 但 **不訓練模型 直接拿來當prompt裡的範例**

![Alt text]({{ site.url }}/public/l09_bootstrap.svg)

圖的上下兩排是兩次執行 由左到右: 把輸入交給模型 → 模型寫出推理跟答案 → 評分 上面那次分數高 就留下(Keep) 下面那次分數低 就丟掉(Discard) 圖上的Metric就是評分 綠色越多分數越高

1.拿train set的一封email 讓模型寫推理跟答案

2.跟標準答案比 對了就把 **email, 推理, 答案** 整份存起來 等一下當範例 錯了就丟掉 沒有STaR的提示那一步

3.每封信都做一次 假設最後存了30份

4.30份全放太長 假設決定放6個 那就 **隨機抽6個 順序也隨機排 放進prompt 用dev set跑一次分數** 再抽另外6個 再跑一次 重複很多次 留下分數最高的那一組

這個方法叫 **bootstrap random search** 簡單到不行 但很有用 要放幾個, 抽幾次 沒有標準數字 看你願意花多少錢跑

| 方法 | 做對的紀錄拿去哪裡 | 答錯了怎麼辦 | 模型有沒有變 |
| --- | --- | --- | --- |
| **STaR** | 當訓練資料 fine-tune模型 | 給提示 重寫推理 | 有 weight變了 |
| **DSPy** | 當範例 放進prompt | 丟掉 | 沒有 |

只想改prompt 就用DSPy 要訓練模型 才用STaR 該先選哪一邊 [最後一段](#which)會講

兩個方法都要注意 答案對 不代表推理對 模型可能亂推理 剛好猜中 這種紀錄也會被留下來 在意的話 要把「推理合不合理」也放進評分標準 例如請另一個模型讀一遍推理 不合理就不留

#### Reflective Optimization {#reflective}

Few-shot換的是範例 接下來要改的是 **指示** 但指示不能用抽的 要有人寫出新的句子 誰來寫? **讓模型自己寫**

寫prompt的模型 跟執行任務的模型 是兩個角色 可以用同一個模型 也可以請一個比較強的來寫

做法都是同一個循環: 跑一次 → 看結果 → 想想哪裡可以更好 → 寫一版新的

四個方法 差在寫新的prompt時 **模型看得到什麼**

| 方法 | 寫新prompt時看到什麼 | 特色 |
| --- | --- | --- |
| **OPRO** | 以前試過的prompt 跟各自的分數 | 最簡單 |
| **MIPROv2** | 程式, 資料, 做對的紀錄 | 指示跟範例一起挑 |
| **TextGrad** | 最後的答案哪裡不好 | 意見從最後一步 往前傳回每一步 |
| **GEPA** | 做錯的過程, 跟錯在哪裡 | 同時保留好幾個各有所長的prompt |

<details markdown="1" class="example">
<summary>OPRO: 把成績單給模型看</summary>

[OPRO](https://arxiv.org/abs/2309.03409)就是找到「深呼吸」那句話的方法

![Alt text]({{ site.url }}/public/l09_opro.svg)

圖的左邊是一個迴圈 從meta-prompt(寫prompt用的prompt)開始

1.meta-prompt裡面放了以前試過的 **句子跟分數** 右邊的框就是它的內容 例如「Let's figure it out!」得61分 「Let's solve the problem.」得63分

2.把它交給一個模型(LLM as optimizer) 叫它寫一句 **不一樣, 而且分數更高** 的

3.拿新的句子(圖上的generated solutions)去跑一批題目 算出分數(objective function evaluator)

4.新的句子跟分數 加回meta-prompt 再跑下一輪

缺點是 模型只看到分數 **不知道為什麼錯** 61分到底是格式錯 還是日期算錯? 它只能猜

</details>

<details markdown="1" class="example">
<summary>MIPROv2: 先了解任務 再挑最好的組合</summary>

[MIPROv2](https://arxiv.org/abs/2406.11695)分三步

**第一步: 準備範例** 跟前面的bootstrap一樣 讓模型跑很多次 答對的留下來 每幾個湊成一組 做出好幾組範例(demo set)

**第二步: 寫出好幾種指示** 寫之前 先讓模型充分了解這個任務

![Alt text]({{ site.url }}/public/l09_mipro_propose.svg)

圖的左邊是四種參考資料 一起交給模型 寫出右邊的指示

| 參考資料 | 行事曆小幫手的例子 |
| --- | --- |
| **Program summary** | 看程式碼 寫出「這個程式從email抽出活動 交給行事曆」 |
| **Data summary** | 看train set 寫出「很多信用 明天, 下週四 這種說法 要用寄信日期推算」 |
| **Successful traces** | 第一步留下來的 做對的紀錄 |
| **Tips** | 寫prompt的小技巧 例如「簡單明瞭」 |

**第三步: 找出最好的組合** 假設有10種指示, 10組範例 就有100種組合 每一種都用整份dev set跑一次 太貴了

所以它替每個指示, 每組範例 都記一個 **belief**(目前覺得它有多好)

![Alt text]({{ site.url }}/public/l09_mipro_beliefs.svg)

圖的中間 每個選項旁邊的長條就是belief 綠色越長 代表覺得它越好

1.一開始什麼都不知道 每個都一樣(圖左)

2.選一個組合 例如圖右紅框的Instruction 1加Demo Set 2 用dev set裡的一小批題目(mini batch)跑分數

3.分數好 就把這兩個的belief都調高 分數差就都調低 只看一次 分不出是誰的功勞 但Instruction 1之後還會跟別組範例搭配 如果每次都高分 就知道是它真的好

4.下一次 **比較常選belief高的** 但偶爾也試試別的 不然會錯過還沒試過的好選項

5.一小批題目的分數可能只是運氣好 所以每隔幾輪 挑表現好的組合 用整份dev set認真量一次 最後選整份分數最高的

這樣不用把100種全部跑完 也能找到很好的組合 這種「一邊試 一邊更新猜測 再決定下一個試什麼」的方法 叫 **Bayesian optimization**

</details>

<details markdown="1" class="example">
<summary>TextGrad: 把意見一步一步往前傳</summary>

如果系統有好幾步 最後的答案不好 要改哪一步的prompt?

[TextGrad](https://arxiv.org/abs/2406.07496)的做法是從最後面開始檢討 一步一步往前問

![Alt text]({{ site.url }}/public/l09_textgrad.svg)

這張圖是一個比較大的系統: 一個LLM回答問題, 一個去搜尋(Search Engine), 一個去用工具(Tool Caller) 三邊的結果交給下一個LLM 合成最後的答案

灰色箭頭由左到右 是系統正常執行的方向 紫色箭頭由右到左 是意見往回傳的方向

1.最右邊的LLM負責評分 看完最後的答案(Final Output) 寫出意見「這個回答可以怎麼改」(圖上的Loss就是這份意見)

2.往前走一步 再請一個LLM看三樣東西: 這一步收到什麼, 寫出什麼, 後面傳來的意見 然後寫出「這一步的輸入應該怎麼改」

3.每一步都這樣做 一直傳到最左邊的Prompt 得到「這個prompt可以怎麼改」 然後照著改

用行事曆小幫手來說 最後的意見是「時間格式不對」 傳到抽時間那一步 就變成「這個prompt沒有說時間要用什麼格式」

名字裡的Grad是gradient(梯度) 訓練神經網路時 也是把誤差從最後一層往前傳 但這裡 **沒有任何數學計算 傳的全部是文字**

</details>

<details markdown="1" class="example">
<summary>GEPA: 看哪裡錯 而且不只留一個冠軍</summary>

[GEPA](https://arxiv.org/abs/2507.19457)(Genetic-Pareto)補上兩件事

1.**看得到為什麼錯**: OPRO只看到分數 GEPA看得到完整的過程跟錯誤原因 例如「輸出寫了 明天下午3點 但應該是`2026-12-24T15:00`」 這樣就知道要補一條格式規則

2.**保留各有所長的prompt**: 只留總分最高的那一個 會丟掉別人獨有的優點

行事曆小幫手分成兩步 每一步有自己的prompt: 一個 **抽時間** 一個 **寫標題** 用三封email(三個task)來考它 為了好懂 每一封只考一件事

| Task | 考什麼 |
| --- | --- |
| Task 1 | 標題要寫出跟誰 |
| Task 2 | 時間格式要對 |
| Task 3 | 一封信有兩個活動 兩個都要抽出來 |

P0是最初的版本 P1到P4是後來改出來的 **每一個P 都是一整套版本 包含「抽時間」跟「寫標題」兩個prompt**

<style>.steps{border:1px solid #ddd;border-radius:8px;background:#fff;padding:10px 12px;margin:0 0 1rem}.steps .bar{display:flex;align-items:center;gap:8px;margin-bottom:8px}.steps .bar strong{flex:1}.steps button{font:inherit;font-size:.85rem;border:1px solid #bbb;background:#fff;color:#313131;border-radius:6px;padding:3px 12px;cursor:pointer}.steps button.go{background:#268bd2;border-color:#268bd2;color:#fff}.steps button:disabled{opacity:.4;cursor:default}.steps img{display:block;width:100%;margin:0 0 10px}.steps .step[hidden]{display:none}</style>

<div class="steps" id="gepa">
<div class="bar"><strong>GEPA 四步</strong><button type="button" class="prev">← 上一步</button><span class="cnt">總覽</span><button type="button" class="go">下一步 →</button></div>
<div class="step">
<img src="{{ site.url }}/public/l09_gepa0.svg" alt="GEPA 總覽">
<p>四個橘框就是四步: ①打分 → ②挑出各有所長的 → ③產生新的 → ④有進步才留下 然後回到① 一直到預算用完(While Budget &gt; 0)</p>
</div>
<div class="step" hidden>
<img src="{{ site.url }}/public/l09_gepa1.svg" alt="GEPA 第一步 打分">
<p>① <strong>每個版本在每個task上打分</strong></p>
<p>上面的樹是目前有的版本 箭頭代表誰改出誰: P0改出P1跟P2 P1再改出P3跟P4</p>
<p>下面的表是成績 注意欄位的順序是P3, P1, P4, P0, P2 最右邊那欄才是P2</p>
<p>P0三題全錯 P1補了格式規則 對了Task 2 P2補了格式規則 也補了「有幾個活動就列幾個」 對了Task 2跟Task 3</p>
<p>P3學會把標題寫好 對了Task 1 但改了之後 反而把P1本來會的Task 2弄壞了 這很常見 P4更慘 改完三題全錯</p>
</div>
<div class="step" hidden>
<img src="{{ site.url }}/public/l09_gepa2.svg" alt="GEPA 第二步 篩選">
<p>② <strong>留下各有所長的版本</strong></p>
<p>先看每一題誰做得最好: Task 1是P3 Task 2是P1跟P2 Task 3是P2</p>
<p>再刪掉被比下去的: P1會的P2都會 P2還多會一題 所以P1不用留(只是這一輪不拿它來改 不是永遠刪掉) 這叫P2 <strong>Pareto dominates</strong> P1</p>
<p>剩下P3跟P2(綠色) 誰也贏不了誰 P3會Task 1 P2會Task 2跟Task 3 這一群就叫 <strong>Pareto frontier</strong></p>
<p>如果只留總分最高的P2 就沒有人會Task 1了</p>
</div>
<div class="step" hidden>
<img src="{{ site.url }}/public/l09_gepa3.svg" alt="GEPA 第三步 產生新的prompt">
<p>③ <strong>從留下來的版本產生新的</strong> 有兩種方法 每次選一種</p>
<p><strong>Reflective Prompt Mutation(左邊 由下往上看)</strong>: 挑一個 例如P2 → 從train set抽一小批email讓它做 → 寫下每一封錯在哪裡(圖上的text feedbacks μf就是負責打分數跟寫意見的程式) → 讓模型看著這些意見 改出新的prompt</p>
<p><strong>System Aware Merge(右邊 由下往上看)</strong>: 挑兩個 例如P3跟P2 → 每一步各選一個prompt 跟它們共同的祖先P0比 只有一邊改過 就選改過的 兩邊都改過 就選總分高的那一邊 「寫標題」只有P3改過 選P3的 「抽時間」兩邊都改過 P2總分高 選P2的 合起來就是 <strong>P2的抽時間 + P3的寫標題</strong></p>
</div>
<div class="step" hidden>
<img src="{{ site.url }}/public/l09_gepa4.svg" alt="GEPA 第四步 驗證">
<p>④ <strong>有進步才放回Candidate Pool</strong> 由右往左看</p>
<p>新的版本(P new) 先用一小批train set的題目測 跟它的parent(被拿來改的那一個)比 沒有進步就丟掉 如果是兩個合起來的 就跟兩個裡面分數高的比</p>
<p>有進步 才用全部的task(也就是dev set)打分 放回Candidate Pool 下一輪它也可以再被拿來改</p>
<p>先用一小批題目過濾 是為了省錢 很多新的版本都沒有比較好 不值得全部跑一次</p>
<p>預算用完之後 從Candidate Pool裡挑dev set平均分數最高的那一個來用</p>
</div>
</div>
<script>(function(){var b=document.getElementById('gepa'),s=b.querySelectorAll('.step'),p=b.querySelector('.prev'),n=b.querySelector('.go'),c=b.querySelector('.cnt'),i=0;function go(k){i=k;for(var j=0;j!==s.length;j++)s[j].hidden=j!==i;c.textContent=i===0?'總覽':i+' / '+(s.length-1);p.disabled=i===0;n.disabled=i===s.length-1}p.onclick=function(){go(i-1)};n.onclick=function(){go(i+1)};go(0)})();</script>

這就是名字的由來 Genetic是遺傳 像生物一樣突變跟交配 Pareto是第二步留下各有所長的規則

</details>

<details markdown="1">
<summary>停下來想一想: GEPA會留下哪幾個</summary>

Q: 有四個題目 PA答對第1, 2題 PB只答對第2題 PC只答對第3題 第4題大家都答錯 GEPA的第二步會留下 PA, PB, PC 的哪幾個?

A: 留下PA跟PC PB會的PA都會 所以PB不用留 PC雖然只對一題 但第3題只有它會

</details>

#### 融會貫通: Reflective Optimization跟Evaluator-Optimizer是同一個想法 {#evaluator-optimizer}

融會貫通的時刻到了 還記得我們在Agent Design Pattern學過的[Evaluator-Optimizer]({{ site.url }}/2026/12/16/evaluator-optimizer/#一個寫-一個改)嗎? 一個模型寫草稿 另一個照著評分標準給意見 再照意見改 直到通過為止

覺不覺得跟Reflective Optimization很像? 沒錯 大概念都是一樣的: **做一次 → 有根據的意見 → 照意見改**

差別在改的東西

| | Evaluator-Optimizer | Reflective Optimization |
| --- | --- | --- |
| **改什麼** | 這一次的答案 | 產生答案的prompt |
| **什麼時候做** | 通常是產生答案的當下 | 通常是上線前先跑好 之後有新資料再跑 |
| **誰受益** | 只有這一封回信 | 之後的每一封回信 |

### Weight Optimization 改模型本身 {#weight}

核心想法: **不是告訴模型怎麼做 而是把做法練進模型裡**

有些事靠prompt教不會 尤其是小模型 給再多指示也做不好 這時候就要訓練

這一段會一直出現兩個角色

1.**Student**: 我們正在訓練的模型

2.**Teacher**: 另一個比較強的模型 用來教student

訓練有三種方法 差在 **看誰做** 跟 **怎麼告訴它好壞**

| 方法 | 看誰做的 | 怎麼告訴它好壞 | 像什麼 |
| --- | --- | --- | --- |
| [Supervised Fine-tuning(SFT)](#sft) | teacher做的 | 每個字都照抄 | 看世界冠軍下棋的影片 |
| [Reinforcement Learning(RL)](#rl) | student自己做的 | 整份做完 才給一個分數 | 自己下棋 只知道最後輸贏 |
| [On-policy Distillation(OPD)](#opd) | student自己做的 | teacher對每個字給意見 | 自己下棋 教練在旁邊評每一步 |

用同一題比較: 5 + (2 × 3) 是多少

![Alt text]({{ site.url }}/public/l09_opd.svg)

模型寫字 是一個token接一個token寫的 token就是一小段文字 圖上每個小方塊就是一個token 顏色越紅 代表那個token要調整得越多

圖從上到下是三種方法 下面一個一個講

#### Supervised Fine-tuning(SFT) {#sft}

**Teacher先做一遍 student照抄**

圖的第一排是teacher的正確解法「2 × 3 equals 6, add 5 to get 11.」 方塊下面的數字 是 **student自己本來會寫出這個字的機率**

例如第一個字「2」只有20% 代表student本來不太會從2開始 訓練就是把這個機率調高 最後那個「11」已經95% 幾乎不用調

調整多少 用 **cross entropy loss** 計算: 把正確那個字的機率 取log再加負號

```
「2」  機率 20%  →  −ln(0.20) = 1.61   罰很重
「11」 機率 95%  →  −ln(0.95) = 0.05   幾乎不罰
```

loss越低越好 訓練程式會算出每個參數往哪個方向調 loss會變低 然後每個都調一點點 結果就是正確那個字的機率往上升

教agent也一樣 讓teacher實際完成一個任務 把它每一步的想法跟呼叫的工具都記下來 student就學著寫出一樣的東西 這種「讓模型實際跑一次任務」叫 **rollout**

如果任務可以檢查對錯 就只留teacher做對的rollout來教

##### 老師不是越強越好

最強的模型當老師 學生不一定學得最好 差距太大 老師的做法學生根本跟不上 就像剛學會下棋的人 看世界冠軍的比賽 每一步都看不懂 挑一個比學生強 但不要強太多的老師 有時候效果更好

SFT的另一個問題是 **student只看過teacher的情況** Teacher做對的紀錄裡 很少出現student會犯的錯 所以student很少練到「做錯之後該怎麼辦」 等到自己上場 走錯一步 就進入一個沒練習過的局面

#### Reinforcement Learning(RL) {#rl}

**Student自己做 做得好就鼓勵 做不好就減少**

看圖的第二排 這次是student自己寫的「5 + 2 is 7, and 7 × 3 is 21.」 它忘了先算括號 答案錯了 整份得到 **reward 0**(reward就是分數)

跟SFT比 有好有壞

1.**好處**: 練習的是student自己會遇到的情況 而且不需要teacher 沒有比它更強的模型時 也能繼續進步

2.**壞處**: 分數只有一個 整排都是紅的 student知道錯了 但 **不知道錯在哪個字** 其實真正走偏的是「2 is」這兩個字: 先把5 + 2加起來了

要做RL 一定要有分數 分數要可靠 任務的結果最好 **能檢查(verifiable)** 例如寫程式可以跑測試 抽時間可以跟標準答案比 真的沒辦法用程式檢查 才請人或另一個模型當評審 但分數就沒那麼可靠

只有一個總分 要怎麼決定該鼓勵還是減少? 看 **advantage: 比預期好多少** 正的就鼓勵 負的就減少

為什麼不直接看分數? 考80分是好還是壞 要看平常考幾分 平常考90分的人 考80分是退步

那「預期」從哪裡來? 有兩個常見的方法 差別就在這裡

| 方法 | 「預期」怎麼來 | 代價 |
| --- | --- | --- |
| **PPO** | 另外訓練一個模型 專門預估會得幾分 | 要多訓練一個模型 很貴 |
| **GRPO** | 同一題寫很多份答案 互相比 平均就是「預期」 | 不用多訓練模型 但同一題要寫很多份 |

<details markdown="1" class="example">
<summary>PPO跟GRPO: advantage怎麼算</summary>

![Alt text]({{ site.url }}/public/l09_ppo_grpo.svg)

由左到右看 q是題目 Policy Model就是正在訓練的student o是它寫出的答案 Reward Model負責打分數(可以是另一個模型 也可以就是跑測試的程式) r是分數 A是advantage 最後照著A回去調整student(上面那條往回的長箭頭)

| | PPO | GRPO |
| --- | --- | --- |
| **同一題寫幾份答案** | 一份 | 很多份 圖上的o1到oG |
| **advantage給誰** | 每個token各自一個 | 一份答案共用一個 |
| **要訓練幾個模型**(圖上黃色) | 兩個 Policy跟Value | 一個 Policy |

[PPO](https://arxiv.org/abs/1707.06347)的Value Model 會在每個token都預估「寫到這裡 最後大概會得幾分」 每寫一個token 就看預估是變高還是變低 圖上的GAE(Generalized Advantage Estimate)就是把這些變化 跟最後真正拿到的分數 一起算進去

拿剛剛寫錯的那題當例子(數字是假設的 而且簡化成只看相鄰兩次預估的變化)

| 寫到哪裡 | Value Model預估得幾分 | 這個token的advantage |
| --- | --- | --- |
| 5 + | 0.8 | |
| 5 + 2 | 0.5 | 0.5 − 0.8 = **−0.3** 減少 |
| 5 + 2 is | 0.1 | 0.1 − 0.5 = **−0.4** 減少 |
| 5 + 2 is 7 | 0.1 | 0.1 − 0.1 = **0** 不調整 |

寫到「5 + 2」還救得回來(後面接 × 3 就對了) 寫了「is」就等於先把5 + 2加起來 幾乎沒救了

所以就算最後只有一個總分 PPO也能把責任分到「2」跟「is」身上 但前提是Value Model要估得準 所以它也要一直訓練: 每次拿真正的分數 修正自己的預估

麻煩的是 多了一個跟student差不多大的模型 要一起放進記憶體 一起訓練 很貴

[GRPO](https://arxiv.org/abs/2402.03300)把Value Model整個拿掉 同一題寫很多份 **互相比就好** 圖上的Group Computation就是這一步

例如同一個程式題 student寫了4份 每份跑10個測試

| 答案 | 通過幾個 | advantage |
| --- | --- | --- |
| 第1份 | 6 | (6 − 4) / 2 = **+1** 鼓勵 |
| 第2份 | 6 | (6 − 4) / 2 = **+1** 鼓勵 |
| 第3份 | 2 | (2 − 4) / 2 = **−1** 減少 |
| 第4份 | 2 | (2 − 4) / 2 = **−1** 減少 |

平均是4 標準差(大家離平均有多遠)是2 公式就是 **(自己的分數 − 平均) / 標準差**

注意 如果4份都拿6分 每一份都跟平均一樣 advantage都是0(標準差也是0 程式會在分母加一個很小的數字 避免除以0) 這一題就學不到東西 所以題目不能太簡單 也不能太難 要讓student有時候對, 有時候錯

</details>

<details markdown="1" class="example">
<summary>不要一次改太多: KL divergence跟clip</summary>

訓練時還會留一個Reference Model(PPO跟GRPO那張圖上藍色的) 它是 **訓練前的student 整個過程都不動**

因為student為了拿高分 可能會走火入魔 例如發現講某種怪話容易得分 就越來越不會好好講話 所以要隨時比較它跟原本的自己差多少 差太多就扣分(PPO圖上標著KL的那條線 就是從分數裡扣掉它) 這個差距叫 **KL divergence**(兩個模型對下一個字的機率 差多少)

另外 不能因為一次考得好 就一口氣改太多 某個字的機率如果已經比更新前高出一定比例(例如20%) 再往上拉也不會有更多獎勵 student就沒有動力衝過頭 這叫 **clip**

</details>

##### SFT跟RL通常會接著用

先用SFT 讓student學到基本能力 能偶爾做對 再用RL 靠自己練習繼續進步

為什麼要這個順序? 如果student完全不會做 每一份都是0分 分不出哪一份比較好 只看最後對錯的RL 就很難學到東西

#### On-policy Distillation(OPD) {#opd}

SFT跟RL各有一個缺點

1.SFT每個字都有意見 但看的是teacher的情況 不是student自己的

2.RL看的是student自己的情況 但整份只有一個分數

OPD把兩個優點合起來: **student自己寫 teacher對每一個字給意見**

先講名字 **policy** 就是「遇到什麼情況 會怎麼做」 在這裡就是正在訓練的模型 on-policy就是練習的內容是 **現在的** student自己寫的 off-policy就是別人寫的(例如teacher) **distillation**(蒸餾)是把大模型的能力教給小模型

| 方法 | 練習的內容 | 意見 |
| --- | --- | --- |
| SFT | off-policy(teacher寫的) | 每個字都有(dense) |
| RL | **on-policy**(student寫的) | 整份一個(sparse) |
| OPD | **on-policy**(student寫的) | **每個字都有(dense)** |

看圖的第三排 內容跟第二排一模一樣 都是student寫錯的「5 + 2 is 7, and 7 × 3 is 21.」 但方塊下面的數字 變成 **teacher看到前面的字之後 會寫出這個字的機率**

1.「5」有40% teacher比較想先算2 × 3 但從5開始寫也不算錯

2.接下來的「2」只有 **5%** teacher在這裡會先寫括號 雖然寫5 + 2 × 3也不算錯 但少了括號 很容易就先加

3.「is」只有 **15%** 寫了is 就是真的先把5 + 2加起來了 這兩個字最紅

4.後面的「7」有99% 因為前面都已經寫「5 + 2 is」了 接7很合理 錯不在這裡

RL只說「整份0分」 OPD可以指出 **teacher最不同意的是「2 is」這兩個字**

機率低只代表teacher不會這樣寫 不保證一定是錯的 但已經比一個總分清楚很多

怎麼算要調整多少? 比較student跟teacher對同一個字的機率 student很有把握 但teacher覺得不該寫 差距就大

```
假設student寫「2」的機率是60%
「2」  ln(0.60) − ln(0.05) = 2.48    差很多 減少
假設student寫「7」的機率是95%
「7」  ln(0.95) − ln(0.99) = −0.04   差不多 幾乎不調整
```

可以把它想成RL的advantage 只是正負號相反: 正的代表student比teacher更愛寫這個字 就減少 負的代表teacher更想寫 就鼓勵 差別是RL的advantage從最後的總分來 OPD的是teacher **每個字直接給**

「2」的機率被壓低 空出來的機率就會分給其他字 因為全部加起來一定是100% 之後student試著寫括號的時候 teacher覺得很好 括號的機率就會被拉高 練習很多次 student就越來越像teacher

代價是 **teacher要能讓你看到每個字的機率** 只提供聊天介面的模型 通常只能看到它寫出來的文字 就只能做SFT

常見的用法: 先花大錢把一個大模型訓練好 再用OPD教出一整排便宜的小模型

<details markdown="1">
<summary>停下來想一想: 選哪種訓練</summary>

Q: 你想訓練一個小模型寫程式 手上有一個很強的模型當老師 但只能透過網路服務拿到它寫的程式碼 看不到每個字的機率 SFT, RL, OPD 哪一種 **不能** 用?

A: OPD不能用 它需要teacher對每個字的機率 SFT可以照抄它寫的程式碼 RL不需要老師 有測試可以跑就能給分數

</details>

### Optimization with Agents 讓agent來改 {#agents}

核心想法: **agent會讀程式, 改程式, 跑實驗 那它自己就可以當optimizer**

前面改的是prompt跟weight 但一個agent系統還有很多別的東西會影響表現 例如有哪些工具, context太長時怎麼整理, 失敗了要不要重試 **agent = 模型 + 包在外面的程式** 外面這層程式叫 **harness**([Lecture 5]({{ site.url }}/2026/12/20/cs329z-frameworks-and-orchestration/#harness-包住模型的那層程式)講過)

Harness就是程式碼 agent最會改程式碼

| 方法 | 改什麼 | 下一步從哪裡開始 |
| --- | --- | --- |
| **Darwin Gödel Machine** | agent自己的harness | 從以前所有版本裡挑一個 |
| **Meta-Harness** | 另一個agent的harness | 看過以前全部的紀錄再決定 |
| **Auto-Research** | 任何可以跑實驗的程式 | 從目前最好的版本 |

最容易懂的是[Auto-Research](https://github.com/karpathy/autoresearch) 讓agent自己做研究

![Alt text]({{ site.url }}/public/l09_autoresearch.svg)

1.讀目前的程式跟之前的實驗紀錄

2.提出一個修改 commit 然後跑實驗(原本的專案是在訓練一個小模型 所以圖上寫train)

3.分數有進步就留下 沒進步就用git退回去

4.不管成功還是失敗 都寫進紀錄檔(這個檔案不會跟著退回去) 下一輪才不會重複試一樣的東西

其實就是工程師每天在做的事 只是它可以整晚不睡覺

<details markdown="1" class="example">
<summary>Darwin Gödel Machine: agent改自己的程式</summary>

[Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)是一個會改自己程式碼的coding agent

![Alt text]({{ site.url }}/public/l09_dgm.svg)

圖左邊的Archive 存了以前所有的版本 每個圓圈是一個版本 線代表誰改出誰

1.**select**: 從Archive挑一個版本當parent 分數越高 越容易被挑到 但已經被改過很多次的 會比較少被挑到 才有機會試別的方向

2.**Self-modify**: parent讀自己的程式碼 想一個改進 直接改自己 變成新的agent(child)

3.**Evaluate**: 新的agent去解真實的程式任務 看分數

4.**add**: 放回Archive 以後也可以當parent

為什麼不每次都從最高分的開始改? 跟GEPA保留好幾個prompt的原因一樣 目前分數普通的版本 可能藏著之後才有用的改進

它自己發現的改進 例如 context快滿時先做摘要, 看檔案時可以只看其中幾行

</details>

<details markdown="1" class="example">
<summary>Meta-Harness: 看完所有紀錄 再決定改什麼</summary>

[Meta-Harness](https://arxiv.org/abs/2603.28052)是一個agent 負責改另一個agent的harness

![Alt text]({{ site.url }}/public/l09_meta_harness.svg)

1.它讀一個資料夾 裡面有以前每個版本的 **程式碼, 執行過程, 分數** 然後寫出新的harness

2.新的harness配上模型 去做一批任務 算分數

3.這次的程式碼, 過程, 分數全部存回資料夾 給下一輪看

模型本身從頭到尾沒有改 改的只有外面那層程式

</details>

#### 評分標準變成最重要的東西

這些方法都讓agent自己跑 人要管的只剩一件事: **分數怎麼算**

Agent只會想辦法讓分數變高 不會管你原本的目的 例如你叫它讓所有測試都通過 它可能發現 **刪掉那個一直失敗的測試** 最快 分數真的變高了 程式一點都沒變好

所以要先做好幾件事

1.評分的程式跟題目 agent不能改

2.留一份它看不到的題目 最後用來確認

3.除了分數 也要限制時間跟花費 並且看一下它到底改了什麼

<details markdown="1">
<summary>停下來想一想: 變快的網頁</summary>

Q: 你讓agent整晚自動改網頁程式 分數只看「網頁載入要幾秒」 早上起來 載入時間少了一半 但有些圖片不見了 問題出在 模型不夠強, 評分標準, 實驗次數不夠 的哪一個?

A: 評分標準 只算載入時間 刪掉圖片就是最快的方法 要把「內容必須完整」也放進評分標準

</details>

### Which Strategy to Use 該選哪一種 {#which}

核心想法: **先改context 遇到它解決不了的問題 再改weight**

差別在需要多少資料跟嘗試

1.**Context optimization很省** 每一次嘗試都可以寫出一整條新規則 試幾次就有明顯進步 但到某個程度就上不去了

2.**Weight optimization很吃資料** 每次只能把幾十億個參數調一點點 要非常多例子才看得到效果 但資料越多 可以一直進步下去

| 你的情況 | 選哪個 | 為什麼 |
| --- | --- | --- |
| 模型是別家公司的 我們只能透過API呼叫它 對方也沒有提供訓練的功能 | **Context** | 拿不到它的weight 也就不能訓練它 |
| 要求常常變 每天都要重新調整 | **Context** | 跑一次快很多 |
| 優化時 每試一次都很貴(例如要跑幾小時的實驗) | **Context** | 需要的嘗試次數少 |
| 用的是小模型 改prompt沒什麼效果 | **Weight** | 小模型不太會照著複雜的指示做 |
| 你有個厲害的大模型(老師) 但是一直用大模型太貴 | **Weight** | 用大模型的輸出 教一個自己的小模型 |
| prompt越改越長 | **Weight** | 把規則練進模型 就不用每次都放進prompt |

那上一節的改harness呢? 如果問題不是模型不知道該怎麼做 而是少了工具, 或是context一長就忘記前面的事 那改prompt跟訓練都沒有用 要改的是harness

Context跟weight也可以一起用 [BetterTogether](https://arxiv.org/abs/2407.10930)這篇論文發現 有時候最好的順序是 **先改prompt → 再訓練weight → 再改一次prompt**

1.先改prompt: 模型表現變好 就能收集到更多做對的紀錄 拿來當訓練資料

2.再訓練weight: 用這些紀錄訓練模型

3.再改一次prompt: 模型已經變了 適合它的prompt也跟著變了

回到行事曆小幫手 我會這樣做: 先標好100封email → 用GEPA改prompt → 如果夠準就結束 → 如果每天要處理幾百萬封 大模型太貴 再用它做對的紀錄 訓練一個小模型

<details markdown="1">
<summary>停下來想一想: 每週換規則</summary>

Q: 你的系統用別家公司的API 對方沒有提供訓練的功能 而且公司的退款規則每週都會變 要改進它 選context還是weight optimization?

A: Context 拿不到模型的weight 不能訓練 而且規則每週變 改prompt比較快

</details>

### 結論

1.Optimization是不再自己猜怎麼改 而是準備好資料, 系統, 評分標準 讓程式去找分數最高的版本

2.模型再強也不知道你沒講的要求 把要求放在標準答案裡 程式會自己找出來

3.Few-shot Optimization: 讓模型自己寫推理 答對的留下來當範例 再試哪幾個放在一起最好

4.Reflective Optimization: 讓模型看之前的結果 自己寫出更好的prompt GEPA看得到錯在哪裡 而且保留各有所長的prompt

5.SFT照抄老師 每個字都有意見 但沒練習過自己會犯的錯

6.RL自己練習 但整份只有一個分數 GRPO用同一題的其他答案當比較的基準

7.On-policy distillation是自己寫 老師對每個字給意見 但要看得到老師的機率

8.讓agent自己改系統時 評分標準是最重要的 它只會讓分數變高 不會管你的目的

9.先改context 只要少少的例子 很快就看得到進步 遇到它解決不了的 再改weight
