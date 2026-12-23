---
layout: post
title: "CS329Z 筆記 L2 - LLMs for Builders: 做agent之前要懂的LLM"
comments: True 
subtitle: "看前面的字 算下一個字的機率"
tags: cs329z
author: jyt0532
date: 2026-12-22 21:00:00 -0800
excerpt: "本篇文章介紹做agent的人需要知道的LLM: 語言模型是什麼, Transformer怎麼算出下一個token, 模型怎麼訓練, 推論時的prefill跟decode, 以及structured output跟context engineering"
description: "Stanford CS329Z第二堂課筆記: 語言模型是什麼 Transformer怎麼算出下一個token 模型怎麼訓練 推論時的prefill跟decode 以及structured output跟context engineering"
---

<style>.post h4{font-size:1.1rem;margin:2rem 0 .8rem;padding-left:.6rem;border-left:3px solid #268bd2}.post h5{font-size:1rem;margin:1.6rem 0 .6rem;padding-left:.6rem;border-left:3px solid #ccc}</style>

這是Stanford CS329Z(Engineering AI Agents)的第二堂課: LLMs for Builders

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture02.pdf)重畫的 課程影片在[這裡](https://youtu.be/Vr1NzH8bT44) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/02-llms-for-builders.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

### 前言

做agent的人 站在LLM這疊技術的最上面 我們不用自己訓練模型 但要知道模型底下怎麼運作 才知道它的強項跟弱點 才能把agent設計在它的強項上

整堂課一句話

> LLM只會做一件事: 看前面的token 算下一個token的機率 訓練, 推論, 怎麼餵資料給它 全部都從這件事長出來

這堂課分五個部分

| 部分 | 回答的問題 |
| --- | --- |
| 語言模型是什麼 | 模型輸出的到底是什麼? 怎麼變成一段文字? |
| 模型架構 | Transformer怎麼從前面的字 算出下一個字的機率? |
| 訓練 | 模型怎麼學會的? |
| 推論 | 叫模型回答時 時間花在哪? 怎麼變快 怎麼變準? |
| LLM用在agent | 怎麼讓輸出能被程式用? 要餵模型什麼? |

先講四個整篇都會用到的詞

1.**token**: 模型處理文字的最小單位 由tokenizer(切字工具)切出來 可能是一個英文單字, 單字的一部分, 一個標點 例如 `agents` 可能是一個token 也可能被切成 `agent` 跟 `s`

2.**prompt**: 我們給模型的輸入文字

3.**context**: 這次呼叫模型時 模型看得到的全部內容 包括prompt, 對話紀錄, 工具回傳的結果

4.**參數**(parameters 也叫權重weights): 模型裡面的一大堆數字 決定了怎麼從輸入的token算出機率 一開始是亂數 **訓練就是在調這些數字** 訓練完就固定不動

### 語言模型是什麼

核心想法: **語言模型給一串token算機率** 它真正的輸出 是 **下一個token的機率分布**

#### 一串token的機率

一句話的機率 = 每個token在前面那些token出現的條件下 出現的機率 全部乘起來

![Alt text]({{ site.url }}/public/l02_chain.svg)

例如 `The class was about agents .`

1.`The` 出現在句首的機率是 0.0377

2.`The` 後面接 `class` 的機率是 0.0001

3.`The class` 後面接 `was` 的機率是 0.0344

4.一路乘到句號 整句的機率是 1.2e-17

很多很小的數乘在一起 會小到電腦存不下 直接變成0 所以實際上都是把每個機率取 **log** 之後加起來 log可以把乘法變成加法: log(a × b) = log a + log b 例如0.001取log(以10為底)是 -3 十個0.001相乘 就只是 -30 電腦輕鬆存得下

#### 生成: 一直抽下一個token

語言模型是 **generative**(生成式) 模型 它學的是資料長什麼樣子 所以可以從它身上 **抽樣** 生出新的資料 相對的 **discriminative**(判別式) 模型只學怎麼分類 例如判斷一封信是不是垃圾信

生成的流程

前面的token → 模型算出下一個token的機率 → 挑一個 → 接到後面 → 再算下一個

![Alt text]({{ site.url }}/public/l02_next_token.svg)

`The class was about` 後面 最可能是 `to`(0.3171) 但 `how`(0.0124) 也有機會 挑了哪一個 後面整句就跟著不一樣

什麼時候停? 字典裡有一個代表 **結束** 的特殊token 模型在訓練時看過很多寫完的例子 覺得講完了 就會挑到它 程式看到就停 另外也會設一個長度上限 免得一直講下去

#### 解碼策略: 機率怎麼變成文字

先補一個小步驟: 機率是怎麼來的? 模型會先給字典裡每個token一個分數(叫 **logit** 可以是任何數字) 再用 **softmax** 把分數變成機率: 每個分數取e的次方(e ≈ 2.718) 再除以總和 這樣每個數都是正的 加起來剛好是1

例如只有兩個token 分數是2跟0 → e² ≈ 7.39, e⁰ = 1 → 機率是 7.39 / 8.39 ≈ 88% 跟 1 / 8.39 ≈ 12%

有了機率之後 從裡面挑token的方法叫 **decoding**(解碼) 方法有五種: greedy, temperature, top-k, top-p, beam search

| 方法 | 怎麼挑 | 代價 |
| --- | --- | --- |
| **Greedy** | 每一步都挑機率最高的 | 簡單快速 但每一步最好 不代表整句最好 |
| **Temperature** | 先把分布變尖或變平 再抽 | 溫度低 比較保守 溫度高 比較多樣 |
| **Top-k** | 只從機率最高的k個裡面抽 | 砍掉機率很低的尾巴 但k是固定的 |
| **Top-p**(nucleus) | 從機率最高的開始加 加到總和超過p為止 只從這些裡面抽 | 候選數量會跟著分布調整 |
| **Beam search** | 同時保留好幾個分數高的半句 一起往下長 | 看得比較遠 但比較花時間跟記憶體 |

![Alt text]({{ site.url }}/public/l02_temperature.svg)

<details markdown="1" class="example">
<summary>Temperature 跟 top-p 實際算一次</summary>

下一個token只有兩個選擇: A 80%, B 20%

**Temperature**: 在softmax之前 先把每個分數除以T 效果等於把每個機率取1/T次方 再重新讓總和等於1

T = 0.5 時 1/T = 2 兩個機率平方

1.A: 0.8² = 0.64

2.B: 0.2² = 0.04

3.總和 0.68 重新分配: A = 0.64 / 0.68 ≈ 94.1% B = 0.04 / 0.68 ≈ 5.9%

T = 2 時 開根號: A = √0.8 ≈ 0.894 B = √0.2 ≈ 0.447 重新分配後 A ≈ 66.7% B ≈ 33.3%

所以溫度越低 機率越集中在A 溫度越高 A跟B越接近

**Top-p**: 設 p = 0.9

1.T = 0.5: A 自己就有94.1% 超過0.9 只留A 一定挑A

2.T = 1: A 80% 不夠0.9 要把B也加進來 A跟B都可能被挑到

</details>

要用哪一種 看任務

1.數學 程式: 答案比較固定 用低溫

2.寫作 發想: 想要多樣 可以用高溫

<details markdown="1">
<summary>停下來想一想: 同一個prompt 兩次選了不同工具</summary>

Q: agent拿同一個prompt跑兩次 一次呼叫搜尋工具 一次呼叫計算機 為什麼?

A: 模型輸出的是機率分布 用抽樣的方式挑token 兩次抽到不同的token 後面就走向不同的工具

Q: 改成greedy之後 兩次都呼叫計算機 這代表呼叫計算機是對的嗎?

A: 不代表 greedy每一步都挑機率最高的 所以結果通常會固定 但固定地選錯也是錯 對不對要另外驗證

</details>

### 模型架構: Decoder-only Transformer

核心想法: **每個token變成一個向量 經過很多層Transformer block 讓每個位置吸收前面token的資訊 最後一個位置的向量 轉成下一個token的機率**

現在的LLM幾乎都是 **decoder-only Transformer** 這裡的decoder指的是模型的結構 跟上一段挑token的 decoding(解碼策略) 是兩件事 模型算出機率 解碼策略再從機率挑出token

#### 整體流程

![Alt text]({{ site.url }}/public/l02_decoder.svg)

1.**Embedding**: 每個token換成一個向量(一串數字)

2.**Positional embedding**: 加上位置資訊(例如再加一個代表位置的向量 也有其他做法) 不然模型分不出 `was` 在 `class` 前面還是後面

3.**Transformer block × N**: 同樣的結構疊很多層 每一層都讓每個位置 吸收前面token的資訊

4.**LM head**: 拿 **最後一個位置** 的向量 跟字典裡每一個token比 算出分數

5.**Softmax**: 把分數變成總和等於1的機率 就是前面 `The class was about` 後面接什麼 的那張機率圖

#### Attention: 每個位置要從誰拿資訊

Transformer block 裡最重要的是 **attention** 看這句

`The worker crashed because it ran out of memory`

要知道 `it` 指的是什麼 `it` 這個位置需要 `worker` 的資訊 attention就是讓一個位置 從其他位置拿資訊的機制

每個token的向量 會分別乘上三組參數 變成三個向量 這三組參數也是訓練出來的

1.**Query(Q)**: 我在找什麼

2.**Key(K)**: 我有什麼

3.**Value(V)**: 真的要拿走的內容

怎麼比? 用 **內積**: 兩個向量同一個位置的數字相乘 再全部加起來 例如Query是(1, 2) 跟Key(3, 1)的內積是 1×3 + 2×1 = 5 跟Key(-1, 0)的內積是 -1 **數字越大 代表越相關**

流程: `it` 的Query → 跟每個位置的Key做內積 → 除以一個固定的數字(向量長度的平方根 向量越長 內積容易越大 除一下才不會太極端) 得到相關分數 → softmax變成權重 → 照權重把每個位置的Value加起來 → 變成 `it` 新的向量

![Alt text]({{ site.url }}/public/l02_attention.svg)

<details markdown="1" class="example">
<summary>softmax怎麼把分數變成權重</summary>

`it` 的Query跟前面每個位置比 假設分數是

| The | worker | crashed | because | it |
| --- | --- | --- | --- | --- |
| 0.5 | 4.0 | 1.0 | 0.3 | 1.2 |

跟前面把分數變成機率 是同一個softmax: 每個分數取e的次方 再除以總和

1.e^0.5 ≈ 1.65, e^4.0 ≈ 54.6, e^1.0 ≈ 2.72, e^0.3 ≈ 1.35, e^1.2 ≈ 3.32

2.總和 ≈ 63.6

3.權重 ≈ 0.03, 0.86, 0.04, 0.02, 0.05

`worker` 比第二名高2.8分(4.0 vs 1.2) 取e的次方之後 變成大約16倍 所以拿到86%的權重 所以 `it` 新的向量 大部分是 `worker` 的資訊

</details>

還有三個細節

1.**Causal mask**: 每個位置只能看自己跟前面的token 不能偷看後面 因為生成的時候 後面的token根本還沒出現 訓練時也要遮住 訓練跟生成才會一致

2.**Multi-head attention**: 同樣的計算做好幾組 每組用不同的Q, K, V轉換 讓模型同時用好幾種方式看token之間的關係 最後再合起來

3.Transformer block 裡除了attention 還有 **feed forward**(每個位置各自過一個小的神經網路), **layer norm**(把數值調整到穩定的範圍), **residual connection**(把這一層的輸入直接加回輸出 讓很深的網路比較好訓練)

#### 為什麼是Transformer: 可以平行 但貴在長度

Transformer之前 主流是 **RNN**(recurrent neural network) RNN像是邊讀邊做筆記: 筆記的大小固定 每讀一個token 就更新一次筆記 所以一定要讀完前一個 才能讀下一個

| | RNN | Transformer |
| --- | --- | --- |
| 訓練時 | 一個token接一個token 沒辦法平行 | 整段一次算完 GPU可以平行 |
| 跟長度n的關係 | 一層的計算跟n成正比 | attention要讓每個位置跟前面每個位置比 attention的計算跟 n² 成正比 |

能平行訓練 是Transformer贏的主因 代價是 **context越長 attention越貴** 長度變兩倍 attention這部分的計算大約變四倍

#### Linear attention: 邊讀邊更新一份固定大小的筆記

核心想法: **full attention會回頭看前面每一個token 越長越貴 linear attention像RNN一樣 把前面的內容濃縮成一份固定大小的筆記 新的token只要讀筆記**

1.這份筆記叫 **狀態**(state) 大小固定 前面有100個token還是10萬個token 都一樣大

2.每來一個新token 就把它的資訊加進筆記 再從筆記讀出需要的東西

3.跟RNN不一樣的是 它可以改寫成能平行計算的形式 所以訓練時不用一個一個等

代價也很直覺: 筆記大小固定 記的東西越多 細節就越模糊

<details markdown="1" class="example">
<summary>為什麼可以變成一份筆記: 換個順序算</summary>

一般的attention 要先拿新token的Q 跟前面每個K做內積 算出權重 再把V加起來 每個Q的權重都不同 所以每來一個新token 就要從頭比一次

如果把中間的softmax拿掉 整個計算就只剩乘法跟加法 用普通的數字來看(前面有兩個token)

1.原本的順序: (Q × K1) × V1 + (Q × K2) × V2

2.換個順序: Q × (K1 × V1 + K2 × V2)

兩個答案一樣 但括號裡面 **完全沒有Q** 可以先算好存起來 這就是狀態 第三個token來了 只要再加上 K3 × V3

真實的K跟V是向量 所以狀態是一個表格(矩陣) 而不是一個數字 但大小一樣跟長度無關

實際的設計不會只是刪掉softmax 會換成另一種算權重的方式 有些還會讓舊的資訊慢慢淡掉 騰出空間

</details>

那full attention每次都要重算前面token的K跟V嗎? 不用 會存起來重複使用 這叫 **KV cache** 後面推論的段落會細講 但存的是 **每一個** token的K跟V 所以會越來越大

| | Full softmax attention | Linear attention |
| --- | --- | --- |
| 算完整段的計算量 | 跟長度 n² 成正比 | 跟長度 n 成正比 |
| 新token怎麼看前面 | 可以直接看前面每一個token | 只能看濃縮過的狀態 |
| 記憶體 | KV cache跟著長度一直長 | 狀態大小固定 |
| 長context | 比較好 | 通常比較差 很難精確找回很前面的細節 |

又快又省 但長context的表現通常比較差 所以實務上常常混著用: 大部分層用linear attention 少數幾層用full attention

#### Context window 吃得下 不等於用得好

Transformer本身沒有規定最長多長 實際的限制主要有兩個: 模型要在訓練時學會處理那麼遠的位置(訓練時沒看過那麼長 就用不好) 還有計算量跟記憶體撐不撐得住

所以 **吃得下**(context window多大), **花多少錢**(計算量跟記憶體), **用得好不好**(能不能找到藏在中間的細節) 是三個不同的問題 agent的context常常很長(工具結果, log, 前面的步驟) 這三個都要考慮

<details markdown="1">
<summary>停下來想一想: linear attention</summary>

Q: agent的對話從1千個token長到10萬個token full attention的KV cache 跟 linear attention的狀態 各會怎麼變?

A: KV cache要存每個token的K跟V 會跟著變成100倍大 linear attention的狀態大小不變 但要用固定的空間裝10萬個token的資訊 很前面的細節比較難精確找回來

</details>

### 訓練

核心想法: **拿真的文字當答案 模型給正確的下一個token的機率越低 罰越重 一直調整模型讓懲罰變小**

#### Loss: 猜錯罰多少

訓練資料是 `The class was about how agents work...`

在 `The class was about` 這個位置 正確答案是 `how` 但模型只給 `how` 0.0124的機率

懲罰叫 **loss** 這裡用的是 **cross entropy loss**: 正確token的機率取ln(以e為底的log) 再加負號

1.模型給正確答案 0.0124 → loss = -ln(0.0124) ≈ 4.39

2.如果模型給正確答案 0.9 → loss = -ln(0.9) ≈ 0.105

機率越高 loss越小 pretraining就是在所有位置, 所有資料上 把loss的總和壓低

怎麼壓低? loss可以告訴我們 每個參數往哪個方向調一點點 loss會變小 就往那個方向調一點 換下一批資料再做一次 重複非常多次 參數就從亂數 變成會寫文章的模型

跟生成的差別: 生成時要自己挑下一個token 訓練時下一個token已經寫在資料裡 直接拿來比

#### 訓練的三個階段

訓練分三個階段: pretraining, midtraining, posttraining 前兩個階段都是猜下一個token 差別在 **資料** posttraining一部分還是猜下一個token(學指令跟回答) 另一部分會換訓練方法: 用人的偏好或自動檢查的結果當獎勵

| 階段 | 做什麼 | 資料 | 資料有多可控 |
| --- | --- | --- | --- |
| **Pretraining** | 大量文字上猜下一個token | 網路上各種來源 混在一起 | 量最大 最難掌握裡面有什麼 |
| **Midtraining** | 一樣猜下一個token 但資料偏向目標領域 | 多放數學, 程式 | 大概知道 會抽樣檢查 |
| **Posttraining** | 把模型調成好用的助理 | 指令跟回答, 人的偏好, 可以自動檢查的題目 | 量最小 最清楚自己在訓練什麼 但品質跟偏差還是要檢查 |

**Pretraining的資料不是直接倒進去** 要先清理

![Alt text]({{ site.url }}/public/l02_data.svg)

HTML → 抽出文字 → 辨認語言 → 規則過濾 → 品質過濾 → 去掉重複 → 訓練資料

每種來源放多少比例(data mixing) 也是設計決策 決定了模型常看到什麼

**Midtraining** 是把資料的比例 往想要的能力(數學, 程式)移 還是在猜下一個token 只是換了練習的題材 還沒教它怎麼回答指令

**Posttraining** 有三種做法

| 方法 | 怎麼做 | 要注意的 |
| --- | --- | --- |
| **Instruction fine-tuning** | 拿 指令 + 好的回答 的配對來訓練 一樣是猜下一個token | 讓模型學會回答問題 而不是只會接著寫 |
| **Learning from human preferences**(RLHF) | 讓人比較兩個回答哪個好 用這些判斷來調整模型 | 人會不一致, 每個人偏好不同, 模型會學會討好(sycophancy) |
| **RL with verifiable rewards**(RLVR) | 答案可以自動檢查的題目 對了就給獎勵 | 檢查器(verifier)要檢查到真正在乎的事 通過很弱的測試 不等於解決問題 |

**RL**(reinforcement learning 強化學習): 模型自己產生答案 根據得到的獎勵調整 不是照著標準答案學

這三種做法 到了[Optimization那一篇](/2026/12/22/cs329z-optimization/)會再遇到 那時是拿來讓agent做得更好:

1.Instruction fine-tuning 就是那篇的[Supervised Fine-tuning(SFT)](/2026/12/22/cs329z-optimization/#sft) 都是照著好的示範學 只是示範從「好的回答」變成「老師模型做任務的紀錄」

2.RLHF跟RLVR 都屬於那篇的[Reinforcement Learning(RL)](/2026/12/22/cs329z-optimization/#rl) 差別在分數誰給: RLHF靠人的判斷 RLVR靠程式檢查 那篇會講拿到分數之後 怎麼用它調整模型

3.檢查器沒檢查到真正在乎的事會怎樣 看[評分標準變成最重要的東西](/2026/12/22/cs329z-optimization/#評分標準變成最重要的東西)

#### 為agent訓練

agent要在環境裡做事 訓練資料也要是 **環境 + 任務 + 檢查方法** 不只是一個漂亮的最終答案 例如SWE-smith 從真實的程式碼repo 自動做出很多 修bug任務 每個任務都有測試可以檢查修好了沒

<details markdown="1">
<summary>停下來想一想: 讓模型更懂法律</summary>

Q: 模型已經讀過大量的網路文字 現在想讓它更懂法律 做法是多放判決書跟法條 一樣猜下一個token 這是 pretraining, midtraining, posttraining 的哪一個?

A: Midtraining 訓練的方法沒變 只是資料的比例偏向法律

</details>

### 推論

核心想法: **一次回答分兩段 先讀完prompt(prefill) 再一個一個生token(decode) 兩段慢的原因不一樣**

**推論**(inference): 用訓練好的模型產生輸出 這時候模型不會再被調整

#### Prefill 跟 Decode

![Alt text]({{ site.url }}/public/l02_prefill_decode.svg)

1.**Prefill**: 把整個prompt(`The quick brown fox`) 一次算完 每個token的K跟V存進 **KV cache** 最後一個位置算出的機率 挑出第一個輸出token `jumps`

2.**Decode**: 把 `jumps` 接回去 只有 `jumps` 這一個位置要過整個模型 它的Query跟KV cache裡前面的K, V做attention 不用重算前面token的K跟V 挑出下一個token `over` 再把 `over` 接回去 一直重複

**KV cache**: 把前面每個token算好的K跟V存起來 生下一個token時直接用 不用重算 省了計算 但context越長 cache越大 吃越多記憶體

Note: 前面說attention跟 n² 成正比 指的是把整段n個token算完的總量 有了KV cache 生 **一個** 新token時 只要拿它的Query跟前面n個Key比 所以跟n成正比 context越長 每生一個token還是越貴

兩段慢的原因不一樣

| | Prefill | Decode |
| --- | --- | --- |
| 怎麼算 | prompt的token一次全部平行算 | 一次只算一個token |
| 常見的瓶頸 | **compute-bound**: GPU的計算量是瓶頸 | **memory-bandwidth-bound**: 每生一個token 都要把模型的參數跟KV cache從記憶體搬一次 搬資料的速度是瓶頸 |
| 使用者感覺到的 | **time to first token**: 等多久才看到第一個字 | **time per output token**: 開始之後 字出來得多快 |

**為什麼瓶頸不一樣?** GPU要計算 得先把模型的參數從記憶體搬過來 參數非常大 搬一次很花時間

1.Prefill: 搬一次參數 可以同時算prompt的1000個token 搬來的東西被用得很充分 時間主要花在計算

2.Decode: 搬一次參數 只算1個token 算一下就算完了 又要等下一次搬 時間主要花在等資料

就像開一台大貨車 prefill是一趟載滿1000箱 decode是一趟只載1箱 跑1000趟

實際瓶頸還是會隨prompt長度, 一次處理幾個請求, 硬體而變 但排查時可以從這裡開始: prompt很長 → 第一個字等很久 → 先查prefill 第一個字很快 但後面一個一個很慢 → 先查decode

#### Speculative decoding: 小模型猜 大模型檢查

核心想法: **decode一次只能生一個token 很慢 那就讓一個便宜的小模型先猜好幾個 大模型一次檢查**

大模型一樣要算這幾個token 為什麼會比較快? 因為decode慢在搬參數 不是慢在計算 用剛剛的貨車來想 **反正都要跑一趟 不如一次多載幾箱** 檢查四個token跟生一個token 大模型都只要跑一次

為什麼檢查可以一次做四個 生成卻要一個一個來? 因為生成時 下一個token還不知道 檢查時四個token都已經擺在那裡 跟讀prompt一樣 可以平行算

![Alt text]({{ site.url }}/public/l02_speculative.svg)

1.小模型(draft model) 一個一個猜: `upon a time there`

2.大模型(target model) 跑一次 同時算出這四個位置 它自己的機率分布 照接受規則決定收不收: 前三個接受 第四個 `there` 拒絕

3.收下前三個 第四個位置由大模型的結果重新挑一個token(挑的時候會修正小模型造成的偏差) 然後小模型從這裡繼續猜

本來大模型要跑四次 現在跑一次就前進了四個token(三個接受的 加一個重新挑的) 猜中的越多越快 很好猜的內容(例如程式碼的固定寫法) 加速最多 用正確的接受規則 輸出的機率分布跟大模型自己生的一樣 所以它只讓模型變快 不會讓模型變聰明

#### 推論時多花計算 換更好的答案

**Test-time scaling**: 不改模型 推論的時候多花計算 換更好的答案 做法有三種: chain of thought, 重複抽樣 + 驗證器, self-consistency

| 做法 | 怎麼做 | 要注意的 |
| --- | --- | --- |
| **Chain of thought / Reasoning模型** | 先寫出中間的推理 再給答案 | 想越多越花時間跟token 是預算的選擇 不保證對 |
| **重複抽樣 + 驗證器** | 生很多個答案 用驗證器(例如單元測試)挑出對的 | 兩關都要過: 有沒有生出對的, 挑不挑得出來 |
| **Self-consistency** | 沒有驗證器時 生很多條推理 答案投票 | 好幾條推理可能犯同一個錯 多數決不是外部證據 |

<details markdown="1" class="example">
<summary>Chain of thought 的例子</summary>

外套 $80 先漲價25% 再打75折(打25% off) 最後多少錢?

直覺: 漲25% 又降25% 抵銷 還是 $80 錯

一步一步算

1.漲價後: $80 × 1.25 = $100

2.打折是打在新價格上: $100 × 0.75 = $75

答案是 $75 為什麼寫出來有用? 因為模型只能看前面的token算下一個 寫出 漲價後是$100 之後 這句話就變成它看得到的內容 下一步只要接著算 $100 × 0.75 不用一口氣跳到最後答案

</details>

![Alt text]({{ site.url }}/public/l02_repeated_sampling.svg)

<details markdown="1" class="example">
<summary>用數字看圖上的兩關</summary>

圖上的兩關 用數字來看: 假設一題做對的機率是20% 每次互不影響 抽10次 至少有一次對的機率是 1 − 0.8¹⁰ ≈ 89% 這是第一關 第二關是挑出來 有驗證器就能確認哪個是對的 沒有的話只能投票 而這題大部分的答案都是錯的 如果剛好錯得一樣 投票就會選到錯的

</details>

<details markdown="1" class="example">
<summary>Reasoning模型: 把先想再答練成習慣</summary>

**Reasoning模型** 是把先想再答練成習慣 常用的訓練方法就是前面講的RLVR: 想完之後答對了就給獎勵 模型就慢慢學會檢查自己, 發現不對就重來

Reasoning模型常常可以設定 **想多少**(low, medium, high) 想越多 用的token越多 時間越長 簡單的問題用low 難的問題用high

</details>

<details markdown="1">
<summary>停下來想一想: 兩個慢的agent</summary>

Q: A agent讀一份500頁的合約 只回答 有 或 沒有 B agent看一句話的需求 寫一份20頁的報告 兩個都很慢 各要先查prefill還是decode? 哪一個用speculative decoding可能有幫助?

A: A先查prefill 時間花在讀很長的輸入 B先查decode 時間花在一個一個生token speculative decoding加速的是decode 所以可能幫得上B

</details>

### LLM用在agent

#### Structured I/O: 元件之間的合約

核心想法: **agent的輸出要給程式用 所以要有固定的格式 像一份合約 雙方照著格式溝通**

例如工具需要 `service_id` 跟 `time_range` 兩個欄位 模型回一句 幫我查一下付款服務昨天的狀況 程式很難用 回一個有欄位名稱跟型別的結構 程式就能直接讀 也能檢查

呼叫工具也是一樣 模型不會真的去執行工具 它只是一個token一個token 生出一段固定格式的文字 寫著要用哪個工具, 參數是什麼 程式讀到之後才去執行 所以格式一錯 工具就叫不動

跟格式有關的做法有三種 解決的事不太一樣: typed signature 定義合約, constrained decoding 在生成時強制遵守, classifier 用在只有固定選項的時候

| 做法 | 做什麼 | 例子 |
| --- | --- | --- |
| **Typed signature** | 定義要填哪些欄位, 型別 框架通常把它寫進prompt 模型照著寫 但不保證格式一定對 | 要模型填 `name`, `email`(可以沒有), `intent`(只能從幾個選項選) |
| **Constrained decoding** | 生成時 每一步把不符合格式的token 機率變成0 再從剩下的裡面挑 所以輸出一定照著格式走(但可能因為長度上限被截斷 收到後還是要檢查完不完整) | 規定輸出一定要是 `{"summary": "..."}` 這種JSON |
| **Classifier** | 不生成文字 直接對事先定好的每個選項打分數 挑分數最高的 | 把輸入分類成 幾個固定的標籤或動作 |

<details markdown="1" class="example">
<summary>Typed signature的例子</summary>

輸入的訊息: `I'm Sarah(sarah@acme.co). Meet Thursday?`

要模型輸出三個欄位

1.`name`: Sarah

2.`email`: sarah@acme.co(格式要是合法的email 沒有就留空)

3.`intent`: 從 `schedule_meeting`, `ask_question`, `other` 裡選一個 → `schedule_meeting`

框架會把這些欄位的名稱, 型別, 選項 寫進prompt裡 告訴模型照這個格式回答 模型還是可能不照做 所以程式收到後要解析跟檢查 或是搭配constrained decoding

</details>

格式對 不代表內容對 格式完美的工具呼叫 還是可能選錯工具, 填錯參數 程式還是要檢查

#### Context engineering: 決定模型看到什麼

核心想法: **context不是越多越好 要挑 這次任務需要的東西 放進去**

agent的context裡可能有五種東西: system prompt, 對話紀錄, 記憶, 工具回傳的結果, 附加的檔案

**為什麼不全部放進去?** 因為 **context rot**(context變長之後 模型表現變差): 塞進越多不相關的東西 模型越難找到, 組合需要的細節 就算還沒超過context window 而且越長越花錢 越慢

實務上的四個建議

1.**不要塞太多**(avoid bloat): 工具給這次需要的就好 檔案跟記憶用檢索(retrieval)撈最相關的 不要全部載入

2.**往後加 不要插在前面**: 新內容加在後面 前面不變 KV cache就能沿用(要模型服務有支援重用) 插在中間或前面 插入點之前的還能沿用 插入點之後的token 位置變了 看到的前文也變了 全部要重算

3.**用實驗驗證**: context的改動有沒有讓任務成功率變高 要測 不要假設長一點或短一點比較好

4.**壓縮要小心**(compaction): context太長時 要決定留下什麼 留太多 很快又要再壓縮一次 丟太多 可能丟掉完成任務需要的東西

![Alt text]({{ site.url }}/public/l02_kv_append.svg)

<details markdown="1" class="example">
<summary>壓縮丟掉關鍵指令的例子</summary>

使用者叫agent整理信箱 指令是: 先建議哪些信可以刪 **我同意之前不要動手**

信箱太大 context滿了 系統自動壓縮 壓縮後 我同意之前不要動手 這句被丟掉了

agent就開始自己刪信 使用者只好衝去電腦前把程式關掉

</details>

還有一種不同的思路: **Recursive LM** 大量的資料不塞進context 放在外面的環境裡 模型自己決定 要看哪一段, 要把哪個子問題交給另一次模型呼叫 而不是一次全部讀完

<details markdown="1">
<summary>停下來想一想: 在最前面加一句話</summary>

Q: agent已經跟模型來回很多輪 現在想在context的最前面 加一句新的提醒 對KV cache有什麼影響?

A: 加在最前面 等於插入點之後就是全部的token 它們的位置跟看到的前文都變了 KV cache全部作廢 要重算 如果提醒放最後面也有效 就放最後面 前面的cache都能沿用(提醒放哪裡比較有效 還是要測)

</details>

### 結論

1.語言模型只做一件事: 看前面的token 算下一個token的機率

2.解碼策略決定怎麼從機率挑token greedy讓結果通常固定 但固定不代表正確

3.Transformer用attention讓每個位置從前面的token拿資訊 可以平行訓練 但attention的計算跟長度的平方成正比

4.Linear attention把前面的內容濃縮成一份固定大小的筆記 又快又省 但很前面的細節比較難找回來

5.Context window吃得下 不等於用得好

6.Pretraining讓正確的下一個token機率變高 midtraining換資料比例 posttraining再用指令, 人的偏好, 自動檢查的獎勵 把模型調成好用的助理

7.推論分prefill跟decode 第一個字慢查prefill 後面慢查decode decode慢在每生一個token就要搬一次參數 speculative decoding就是讓一趟多載幾個

8.Test-time scaling用更多推論計算換更好的答案 有驗證器最好 沒有的話可以投票 但大家可能一起錯

9.Structured I/O讓輸出能被程式用 但格式對不代表內容對

10.Context要挑 不要塞 新內容往後加 保住KV cache 壓縮時小心丟掉關鍵指令
