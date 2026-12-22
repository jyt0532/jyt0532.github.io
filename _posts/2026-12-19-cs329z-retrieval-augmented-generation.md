---
layout: post
title: "CS329Z 筆記 L3 - Retrieval-Augmented Generation (RAG): 先撈資料 再回答"
comments: True 
subtitle: 先撈資料 再回答
tags: cs329z
author: jyt0532
date: 2026-12-19 21:00:00 -0800
excerpt: 本篇文章介紹RAG為什麼需要 怎麼建索引 怎麼檢索跟排序 怎麼衡量檢索好不好 agent怎麼在迴圈裡檢索 以及RAG會在哪裡壞掉
description: "Stanford CS329Z第三堂課筆記: RAG是什麼 為什麼需要 怎麼建索引 怎麼檢索跟排序 怎麼衡量檢索好不好 agent怎麼在迴圈裡檢索 以及RAG會在哪裡壞掉"
---

這是Stanford CS329Z(Engineering AI Agents)的第三堂課: Retrieval-Augmented Generation (RAG)

每一堂課的筆記都整理在[CS329Z 筆記目錄](/toc/cs329z/)

本文的圖都是照[課程投影片](https://web.stanford.edu/class/cs329z/slides/lecture03.pdf)重畫的 課程影片在[這裡](https://youtu.be/psLc-46GqY0) 參考文獻包含[cs329z-learning-notes](https://github.com/bohr109/cs329z-learning-notes/blob/main/lectures/03-rag-and-agents.md)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) 部分例子經過改寫

另外參考了Gary Chen的影片[從零搞懂 RAG，要搭個人或企業知識庫必學！](https://www.youtube.com/watch?v=YM-6-QhGHgI) 文中巴菲特跟喜詩糖果的例子出自這支影片

### 前言

問模型「這禮拜哪個office hour人最少?」

1.**只靠模型**: 「試試星期三下午 週中通常比較空」 聽起來合理 但是猜的

2.**模型 + 檢索**: 先撈到最近三週的排隊紀錄「週二下午4點平均14人等 週四早上9點平均3人」 再根據紀錄回答「星期四早上9點 最近三週平均前面只有3個人」

> RAG(Retrieval-Augmented Generation) 就是在問問題的當下 把相關的資料找出來給模型 讓它根據資料回答

適合三種情況: 資料會變, 資料是私有的或很專門, 需要附上讓人查證的出處

那為什麼不把資料全部塞進context(送給模型的整段輸入)就好? 有兩個原因

1.**塞不下**: 例如想把巴菲特做成一個問答分身 他60年的股東信, 30幾年的股東會逐字稿 大約兩三百萬token 主流模型的上限大約一百萬

2.**塞得下也又慢又貴**: 模型不會記住讀過的資料 每問一題就要整包重讀一次 問十題就讀十次

但回答一個問題 真正用得上的常常只有兩三段 先把那幾段找出來 只給模型讀 這就是RAG

這堂課分成五個部分

| 部分 | 回答的問題 |
| --- | --- |
| RAG的流程 | 撈資料跟回答怎麼分工? |
| Indexing 建索引 | 資料要先怎麼整理 才找得到? |
| Retrieval 檢索 | 怎麼找 怎麼排序 怎麼知道找得好不好? |
| Agentic RAG 讓agent自己決定怎麼檢索 | 什麼時候該找 找到的夠不夠? |
| 會壞在哪 | 出錯時要查哪一段? |

### RAG的流程

![Alt text]({{ site.url }}/public/l03_pipeline.svg)

1.**Retriever**: 拿問題去資料庫裡找 回傳幾段最可能有用的文字

2.**Reader / Generator**: 拿問題跟這幾段文字 寫出答案 最好附上出處

Retriever只負責找資料 不負責下結論 以前言office hour的例子來說 如果撈回來的排隊紀錄都是上個月的 沒有最近幾週的 模型就不該很有自信地說哪個時段人最少

實際做系統時 可以再拆成四段

| 階段 | 做什麼 |
| --- | --- |
| Ingestion | 問題來之前 先收集資料, 切塊, 建索引 |
| Retrieval | 問題來了 找出候選的段落 |
| Augmentation | 挑出要給模型看的段落 保留出處 跟問題和指示組成prompt(送給模型的完整輸入) |
| Generation | 根據prompt回答 附上出處 或說證據不夠 |

Augmentation最容易被忽略: 對的段落找到了 但沒放進prompt 或出處被拿掉了 等於白找

Generation有兩個設定

1.**模型**: 知識庫問答通常不用最貴的模型 送進去的資料挑對了 中低階的模型就夠(Gary的經驗)

2.**Temperature**: 控制回答隨機性的參數 一般預設大約0.7 同一題問兩次答案不一樣, 或自己亂加內容時 先把它調低

<details markdown="1" class="example">
<summary>原始的RAG論文怎麼做</summary>

把RAG寫成兩個機率

1.**Retriever** `p(z | x)`: 給問題x 每一段文字z有多相關 取分數最高的K段(例如K=5)

2.**Generator** `p(y | x, z)`: 給問題x跟段落z 產生答案y

```
p(y | x) ≈ Σ_{z ∈ top-K} p(z | x) · p(y | x, z)
```

每一段產生的答案 依retriever對那一段的信心加權 不是只賭第一段一定對

1.**RAG-Sequence**: 以整個答案為單位 看每一段支持這個答案的機率 再依retriever對那段的信心加權加總

2.**RAG-Token**: 每產生答案的一個token(模型處理文字的單位 大約一個詞或幾個字) 都重新對K段加權 不同部分可以參考不同段落

Retriever跟Generator可以一起訓練 Retriever用的是DPR(把文字變向量來檢索的模型 後面會講) Generator用的是BART(一個會產生文字的模型)

</details>

RAG有三種組法: **Naive RAG**(建索引, 檢索, 塞進prompt), **Advanced RAG**(檢索前改寫問題 檢索後重新排序或過濾), **Modular RAG**(檢索, 改寫, 重排這些模組可以自由組合 重複執行) 這不是由差到好的排名 模組越多 能出錯的地方也越多

<details markdown="1">
<summary>停下來想一想: 文件明明在</summary>

正確的文件明明在資料庫裡 RAG還是答錯了

Q: 可能是哪兩個地方出問題?

A: Retrieval沒把它找出來 或是找出來了但Generator沒用對(或根本沒放進prompt)

</details>

### Indexing: 先整理好 才找得到

Indexing是在 **問題來之前** 就做好的事: 把文件切成小塊, 加上需要的背景, 再建成可以搜尋的索引 索引有兩種: 每塊算一個向量的向量索引, 跟記錄每個字出現在哪幾塊的字詞索引

**Embedding** 是用模型把一段文字變成一排數字(向量) 意思相近的文字 向量也會靠得很近 用cosine similarity或內積來比(兩種算向量有多像的方法 分數越高越像)

#### 切塊之前先清洗

以巴菲特的股東信跟股東會逐字稿為例 清洗有兩個目標

1.**提高資訊密度**: 刪掉頁首頁尾, 寒暄, 笑聲, 「請下一位股東到三號麥克風」這種過場話 不然會撈出沒用的段落 浪費context

2.**讓文字的指代清楚**: 口語常常省略主詞 要把代名詞換回原本的名字(「那家公司護城河很深」→「可口可樂護城河很深」) 並標出誰在發問, 誰在回答

做法分兩階段

1.**固定規則的程式**: 刪掉時間戳, 亂碼, 「嗯 啊」這種贅字

2.**便宜的小模型**: 還原代名詞 整理成一問一答

後面會講的Contextual Retrieval也是想讓每一塊離開原文也看得懂 差別是這裡直接改寫內容 Contextual Retrieval是在每塊前面加一段說明

清洗完 才切成檢索用的小塊

#### 切塊(Chunking)

文件太長或主題太多 整份變成一個向量會很模糊 所以要切成小塊 但切法會決定找不找得到

![Alt text]({{ site.url }}/public/l03_chunks.svg)

1.**固定長度**: 每幾個token切一刀 最簡單 但可能把「期中專題第6週截止」跟「不能用延遲繳交的額度」切開 只拿到一半就會答錯

2.**固定長度 + 重疊**: 相鄰兩塊重複一部分 邊界上的句子兩邊都有 代價是資料重複

3.**照結構切**: 照標題或段落切 文件結構清楚時最能保留意思 例如股東信照小標題切 股東會逐字稿用 **一輪問答** 當一塊 問題跟答案永遠綁在一起

4.**加背景**: 每塊附上說明或摘要 讓它離開原文也看得懂

5.**讓LLM(大型語言模型)決定在哪切**: 找出自然的斷點

後兩種可能比較好 但要多花成本

投影片給的參考值是每塊100到500個token 重疊10%到20% 但真正的標準是: **切出來的每一塊 有沒有保留回答需要的上下文**

#### 讓切出來的小塊不要失去背景

一塊只寫「公司營收比上一季成長3%」 問「ACME公司2023年Q2營收成長多少」時很難找到它 因為這塊裡根本沒有ACME也沒有Q2

有兩個做法 把背景補回去

| 做法 | 背景補在哪 | 要不要呼叫LLM |
| --- | --- | --- |
| Contextual Retrieval | 每塊前面多加一段 **文字** 說明 | 要 每塊呼叫一次 |
| Late Chunking | 藏在每塊的 **向量** 裡 | 不用 |

<details markdown="1" class="example">
<summary>Contextual Retrieval: 每塊前面加一段說明</summary>

建索引時 讓LLM讀整份文件 幫每一塊寫一兩句說明 加在前面

```
原本:   The company's revenue grew by 3% over the previous quarter.
加了之後: From ACME Corp's Q2 2023 SEC filing; Q1 2023 revenue was $314M.
         The company's revenue grew by 3% over the previous quarter.
```

加了說明的這一塊 同時拿去建向量索引跟BM25索引(BM25是比對共同字詞的搜尋 後面會講) 說明只在建索引時產生一次 不是每次搜尋都呼叫LLM

Anthropic的實驗結果(相關的段落有幾成沒出現在前20名 越低越好)

| 做法 | 沒找到 |
| --- | --- |
| 一般embedding | 5.7% |
| 一般embedding + BM25 | 5.0% |
| contextual embedding | 3.7% |
| contextual embedding + contextual BM25 | 2.9% |

說明的品質要夠 但不一定要用最強的模型 看成本跟效果取捨

</details>

<details markdown="1" class="example">
<summary>Late Chunking: 先讀整份 再切</summary>

一般做法是先切塊 每塊各自算向量 每塊只看得到自己

Late chunking反過來 先用能讀長文的encoder(把文字變成向量的模型)讀 **整份文件** 每個token的向量都是在讀過整份文件的情況下算出來的(文件長度不能超過encoder的上限) **然後** 才依切塊的範圍 把那塊裡的token向量平均起來 當作這塊的向量

跟Contextual Retrieval比 它不用呼叫LLM 也不會多加文字 背景是藏在向量裡

結果: 在投影片的實驗裡 幾個資料集都有進步 而且 **塊越小 進步越多** 因為小塊本身的背景最少 讀過全文能補回來的最多

</details>

#### 答案散在很多塊時

上面兩個做法 解決的是 **一塊裡缺背景** 但還有另一種問題: 有些問題問的是一個事實 有些問的是整份文件的主題 例如「灰姑娘的故事主旨是什麼」 答案散在很多段 再怎麼補背景 單一一塊還是回答不了

有兩個做法 不只存一塊一塊 而是再多建一層整理過的結構

| 做法 | 多建了什麼 | 適合問 |
| --- | --- | --- |
| RAPTOR | 一棵摘要樹 | 一份文件的主題 |
| GraphRAG | 一張知識圖譜 跟群組摘要 | 跨很多文件的主題或趨勢 |

![Alt text]({{ site.url }}/public/l03_raptor_graphrag.svg)

<details markdown="1" class="example">
<summary>RAPTOR: 一層一層往上摘要</summary>

1.把小塊分群(Clustering)

2.每群用LLM寫一段摘要 變成上一層的節點

3.重複 一路往上建成一棵樹

搜尋時 每一層的節點一起比 細節問題通常比到葉子(原始小塊) 主題問題通常比到上層的摘要 例如問灰姑娘「最後怎麼得到幸福」 找得到某一段 問「故事主旨」 找到的是上層的摘要

</details>

<details markdown="1" class="example">
<summary>GraphRAG: 建一張知識圖譜</summary>

1.**建索引時**: 用LLM從文字裡抽出實體跟關係 例如「ACME —收購→ Beta公司」 公司是實體 收購是關係 全部連起來就是知識圖譜 再找出關係密切的群組 每個群組寫一段摘要

2.**問問題時**: 用跟問題相關的群組摘要 各自產生部分答案 再合成最終答案

</details>

兩個都要多花建索引的成本 摘要或抽取也可能出錯 適合一般切塊真的回答不了這種問題的時候

#### Metadata: 每塊貼上標籤

每一塊貼上標籤(metadata) 例如年份, 出自哪一封信, 影片的時間戳 有兩個用途

1.**條件過濾**: 問「巴菲特2020年之後怎麼談通膨」 純語意搜尋看得懂通膨 但對「2020年之後」不敏感 可能撈出1980年代的段落 先用年份過濾 再搜內容 比較準也比較快

2.**權限過濾**: 公司的知識庫 在程式裡先用metadata濾掉使用者不能看的資料 再交給搜尋 可以預防權限洩漏(後面「RAG會壞在哪」的Permission leak)

#### 向量很多時怎麼找得快

N個向量 每個向量有d個數字 一個一個比 工作量跟N乘d成正比 寫成`O(N·d)` **ANN(Approximate Nearest Neighbor 近似最近鄰)** 犧牲一點準度 換很多速度

| 做法 | 想像成 |
| --- | --- |
| IVF | 先把向量分群 只搜最可能的那幾群 |
| PQ | 把向量壓縮成短短的代碼 省記憶體 |
| HNSW | 多層的圖 上層稀疏像高速公路 下層密集 從上面開始往目標跳 卡住就往下一層 通常大約log N步 不用一個一個比 |

ANN只是讓搜尋變快 文件沒建進去, 切得不好, 向量不準 它都救不了

Note: 索引是從原始文件產生的 文件改了索引沒改 就會很有自信地回傳過時的內容 換了切法或embedding模型 要重建索引

### Retrieval: 怎麼找 怎麼排

這堂課講了四種檢索方式 從快到慢排 越慢的通常越準 但能處理的候選越少

| 方法 | 比的是什麼 | 事先算好什麼 | 查詢延遲 | 擅長 | 弱點 |
| --- | --- | --- | --- | --- | --- |
| BM25 | 問題跟段落共同的字 | inverted index | 62 ms 快 | 名字, ID, 錯誤代碼 | 換句話說, 同義詞 |
| DPR | 問題向量跟段落向量 | 每段一個向量 | 幾十ms 快 | 意思一樣但用字不同 | 罕見字面, 要有訓練資料 |
| ColBERT | 每個token的向量互相比 | 每個token一個向量 | 458 ms 中等 | 段落裡的細節 | 索引很大 |
| Cross-encoder | 問題跟段落一起讀 | 什麼都不能事先算 | 每1,000段10,700 ms 慢 | 一小批候選的準確度 | 不能掃整個資料庫 |

延遲來自不同的研究跟硬體 看的是相對快慢 不是保證的數字

後面三種都用神經網路 差別在 **問題跟段落什麼時候開始互相比對** 下面這張圖畫了四種架構 (a)是DPR (c)是Cross-encoder (d)是ColBERT (b)是另一類早期做法 這堂課沒有細講

![Alt text]({{ site.url }}/public/l03_interactions.svg)

1.**(a) Representation-based**: 問題跟段落各自壓成 **一個** 向量再比 就是DPR 最快 但細節被壓掉了

2.**(b) Query-Document Interaction**: 先把問題的每個token跟段落的每個token配對 算出一張相似度表 再從這張表算分數

3.**(c) All-to-all Interaction**: 問題跟段落 **一起** 丟進模型 每一層都互相看 就是Cross-encoder 最準 但每個候選都要重算一次

4.**(d) Late Interaction**: ColBERT 問題跟段落各自編碼(段落可以事先算好) 但 **每個token保留一個向量** 打分數時才互動

<details markdown="1" class="example">
<summary>BM25: 比對共同的字</summary>

```
score(D, Q) = Σ IDF(qᵢ) · f(qᵢ, D)·(k₁ + 1) / ( f(qᵢ, D) + k₁·(1 − b + b·|D| / avgdl) )
IDF(qᵢ) = ln( (N − n(qᵢ) + 0.5) / (n(qᵢ) + 0.5) )
```

Q是問題 D是一個段落 qᵢ是問題裡的第i個字 Σ是把問題裡每個字的分數加起來 不用背公式 它在做三件事

1.**越罕見的字越重要(IDF)**: N是總文件數 n(qᵢ)是有這個字的文件數 「ERR-42」只出現在幾份文件 比「the」有用得多

2.**出現越多次越相關 但會飽和(k₁)**: f(qᵢ, D)是這個字在這份文件出現幾次 出現20次不會比1次有用20倍 k₁越小越快飽和 越接近「有沒有出現」 k₁越大 重複出現給越多分

3.**長文件要打折(b)**: |D|是這份文件長度 avgdl是平均長度 長文件字多 本來就容易命中 要打折

BM25不需要任何標註資料就能用 是很強的基準線 但問「記憶體用完」 找不到只寫「OOM」(Out Of Memory 記憶體不足)的段落

BM25背後的資料結構是 **inverted index**: 每個字對應到有這個字的段落 例如`timeout → {chunk 2, chunk 9}` 不用每段都掃

</details>

<details markdown="1" class="example">
<summary>DPR: 比對意思</summary>

DPR(Dense Passage Retrieval)用兩個encoder 一個把問題變向量 一個把段落變向量

![Alt text]({{ site.url }}/public/l03_dpr.svg)

1.**Offline**: 所有段落先算好向量 存進向量索引

2.**Online**: 問題來了 算出問題向量 跟段落向量做內積 取分數最高的k個

因為問題跟段落是 **分開** 算的(bi-encoder) 段落可以事先算好 所以很大的資料庫也搜得動

怎麼訓練? 給正確的「問題-段落」配對 跟一堆不該排前面的段落 讓正確的分數比其他高 不該排前面的段落有兩種來源: 同一批的其他段落 跟BM25找出來很像但其實不對的段落(hard negatives)

結果: 前20名的命中率 5個資料集裡4個贏BM25 而且只要1,000組「問題-段落」配對訓練就能贏

Note: 不代表每個資料庫都會贏BM25 尤其是充滿ID跟代碼的資料

</details>

<details markdown="1" class="example">
<summary>ColBERT: 每個token都保留</summary>

問題的每個token 去段落的所有token裡找最像的那一個(MaxSim) 把這些最高分加起來 qᵢ是問題第i個token的向量 dⱼ是段落第j個token的向量

```
S(q, d) = Σ_{i ∈ q} max_j qᵢ · dⱼ
```

保留了token層級的細節 段落又可以事先算好 代價是索引很大(每個token一個向量)

</details>

<details markdown="1" class="example">
<summary>Cross-encoder: 問題跟段落一起讀</summary>

把問題跟一個候選段落 **一起** 丟進模型 它能直接看到兩邊每個字之間的關係 很會分辨細微的差別

但每個候選都要重新跑一次模型 不能事先算 大型資料庫一段一段跑 延遲跟成本都太高 所以通常只拿來 **重新排序** 前面撈出來的一小批

Note: 相關不等於能回答 一段講「可退款的運費」的文字跟「退款要多久」相關 但沒有寫要多久 重排或檢查時要問的是: 這段能不能支持答案

</details>

#### 組合起來用

四種方式各有長短 常見的組法是

1.**撈候選**: BM25跟DPR各撈一批

2.**合併**: 用RRF把兩個清單合成一個

3.**重排**: 用Cross-encoder仔細排前幾名

第2步的 **RRF(Reciprocal Rank Fusion)**: BM25抓不到換句話說 DPR抓不到罕見的字面 兩個都跑之後要合併

```
RRF(d) = Σ_r 1 / (k + rank_r(d))     k = 60
```

合併的是 **排名** 不是分數 因為BM25的分數跟向量的分數根本不能比 一份文件在每個清單出現一次 就加 `1/(60 + 排名)`

| 文件 | BM25排名 | DPR排名 | RRF |
| --- | --- | --- | --- |
| A | 1 | 3 | 1/61 + 1/63 = 0.0323 |
| B | 沒出現 | 1 | 1/61 = 0.0164 |
| C | 2 | 沒出現 | 1/62 = 0.0161 |

A在兩個清單都有出現 所以排第一 60是一個平滑用的數字 讓第1名跟第2名的差距不會太大 不是要回傳幾筆(跟前k名的k無關) 投影片說它不需要依資料庫調整 幾個retriever都能合併

#### 怎麼知道retriever好不好

要先有一批問題 每題知道哪些段落是相關的

| 指標 | 意思 | 漏掉什麼 |
| --- | --- | --- |
| Hit@k | 每一題 前k名裡 **至少一個** 相關的就算1 再對所有題目平均 | 排第幾不重要 其他相關的有沒有找到 |
| Failed@k | 前k名 **一個相關的都沒有** 的題目比例 = 1 − Hit@k | 失敗有多嚴重 |
| Recall@k | **所有** 相關段落裡 有幾成出現在前k名 | 排在前k名的哪裡 |
| MRR@k | **第一個** 相關段落排第幾 取倒數 | 第一個之後的 |
| nDCG@k | 越相關的有沒有排越前面 而且相關可以分等級 | 最後答案好不好 |

<details markdown="1" class="example">
<summary>nDCG: 用一個例子算一次</summary>

每個段落有相關度 0到3分 一個問題前5名的相關度是 `3, 2, 0, 1, 0`

1.**CG(Cumulative Gain 累積增益)**: 直接加起來 3+2+0+1+0 = 6 不管排第幾

2.**DCG(Discounted Cumulative Gain 打折的累積增益)**: 排越後面打越多折 第i名除以log₂(i+1)

```
DCG = 3/log₂2 + 2/log₂3 + 0/log₂4 + 1/log₂5 + 0/log₂6
    = 3 + 1.262 + 0 + 0.431 + 0 = 4.693
```

3.**IDCG(Ideal DCG 理想的DCG)**: 假設這題所有相關的段落都在這5段裡 把它們照相關度排好 `3, 2, 1, 0, 0` 算出來 = 4.762

4.**nDCG(normalized DCG)** = DCG / IDCG = 4.693 / 4.762 = **0.985** 接近完美

如果排成 `0, 1, 0, 2, 3` 好的都排在後面

```
DCG = 0 + 1/log₂3 + 0 + 2/log₂5 + 3/log₂6 = 2.653
nDCG = 2.653 / 4.762 = 0.557
```

| 指標 | 好的排法 3,2,0,1,0 | 爛的排法 0,1,0,2,3 |
| --- | --- | --- |
| Hit@5 | 1 | 1 |
| Recall@5 | 3/3 = 1 (100%) | 3/3 = 1 (100%) |
| MRR | 1/1 = 1 | 1/2 = 0.5 |
| nDCG@5 | 0.985 | 0.557 |

Recall@5都是1 因為相關度大於0的3個段落都在前5名裡 Hit@5也都是1 因為前5名裡至少有一個相關的就算 中間有0分的段落不影響 MRR跟nDCG都看得出差別 但MRR只看第一個相關的排第幾 nDCG看整個排序跟相關度

</details>

除了檢索 也要評估答案: 必要的證據有沒有送到模型, 答案對不對, 引用的段落真的支持答案嗎, 資料庫裡沒有答案時 有沒有說證據不夠

<details markdown="1">
<summary>停下來想一想: 只撈到一部分</summary>

一個問題有3個相關的段落 前5名裡只出現了其中1個

Q: Hit@5跟Recall@5各是多少?

A: Hit@5 = 1 因為前5名裡至少有一個相關的 Recall@5 = 1/3 因為3個相關的只撈到1個

</details>

### Agentic RAG: 在迴圈裡檢索

前面講的流程都是固定的三步: 問題來了 → 找一次 → 回答

Agentic RAG不一樣 檢索變成agent(能看結果自己決定下一步的系統)可以採取的 **動作** 要不要找, 找幾次, 都由它決定

所以agent要做三個決定

1.**要不要檢索**: 還是直接回答

2.**要查什麼**: 問題要怎麼寫

3.**結果夠不夠好**: 可以回答了 還是要再找一次

不是找越多次越好 每多一步就多一點延遲 也可能帶進不相關或誤導的資料

| 做法 | 做什麼 | 要注意 |
| --- | --- | --- |
| Self-RAG | 訓練模型自己決定什麼時候要檢索 並批評撈回來的資料跟自己寫的內容 | 自我批評只是一個訊號 不是證明 |
| CRAG | 加一個評分器 評估撈回來的文件夠不夠相關 不夠就換一種檢索方式(例如上網搜尋) | 能發現證據太弱 但所有來源都沒有的東西還是找不到 |
| Search-R1 | 用強化學習(做對了給獎勵 讓模型自己學)訓練模型 在推理過程中多次搜尋 | 每次搜尋都要時間 錯誤也會帶到後面 |

<details markdown="1" class="example">
<summary>三個做法各自長什麼樣</summary>

**Self-RAG**: 問「美國各州的名字怎麼來的」 模型決定要檢索 撈回三段 平行寫出三個版本 每個版本附上模型自己產生的標記(訓練時就學會產生): 撈到的資料相不相關, 寫的內容有沒有被支持 最後根據標記挑出最好的那個版本

**CRAG**: 撈回文件之後 評分器打一個信心分數 分成三種: Correct(把文件拆小 過濾掉不相關的句子再用), Incorrect(丟掉 改成上網搜尋), Ambiguous(兩個都用)

**Search-R1**: 模型的輸出裡可以寫 `<search>查詢</search>` 系統去搜尋 把結果放在 `<information>` 裡接回去 模型繼續想 想到夠了才寫 `<answer>` 用強化學習訓練 訓練過程中 有效搜尋的次數跟拿到的獎勵一起上升

</details>

<details markdown="1">
<summary>停下來想一想: 上一季的資料</summary>

問題問的是某個服務 **這一季** 的數字 第一次搜尋撈回來的段落 服務是對的 但都是上一季的資料

Q: Agentic RAG的三個決定是「要不要檢索」「要查什麼」「結果夠不夠好」 這時候要做的是哪一個?

A: 「結果夠不夠好」 撈回來的是上一季的資料 不能回答這一季的問題 所以不夠 要再找一次 或說證據不夠

</details>

### RAG會壞在哪

#### 撈回來不代表會用

大家的直覺是 **只要把對的文件撈回來 模型就會答對** 第四堂課的投影片用四個實驗說明 不是這樣

<details markdown="1" class="example">
<summary>Lost in the middle: 答案放中間 模型就看不到</summary>

給模型一個問題跟20篇文件 只有1篇有答案 其他是相關但沒答案的文件 把有答案的那篇放在不同位置

1.答案放 **最前面或最後面** 答得最好 放 **中間** 答得最差 畫出來是U形

2.完全不給文件(閉卷) GPT-3.5大約56% 只給那一篇正確文件 大約88.5%

3.答案放在中間時 GPT-3.5的表現 **比閉卷還差**

可能的原因(推測 不是實驗證實的): attention(模型決定要注意哪些字的機制)比較難處理距離很遠的關係

</details>

<details markdown="1" class="example">
<summary>文件給越多越好嗎</summary>

撈回來的文件從5篇加到50篇

1.答案段落有出現在撈回來的文件裡的比例 一路往上升

2.模型實際答對的比例 大約10到20篇之後就不動了

中間的落差 大部分是 **模型拿到了 卻用不上的證據** 所以要撈幾篇要小心選 再用一個重新排序的模型(reranker)把最相關的排前面

</details>

<details markdown="1" class="example">
<summary>引用的來源不一定支持內容</summary>

RAG可以附出處 但 **出處也是模型寫出來的** 一份研究比較四個生成式搜尋引擎

YouChat的使用者評分最高 但它寫的句子裡 只有11.1%被它引用的來源完全支持

**看起來很順 跟 有來源支持 是兩回事**

</details>

<details markdown="1" class="example">
<summary>Needle in a haystack: 塞得進去不代表找得到</summary>

在一份很長的文件裡 藏一句跟上下文無關的話 問模型那句話是什麼 改變文件長度跟藏的深度

1.Claude 2.1 文件越長越常找不到

2.GPT-4 文件很長 而且那句話藏在10%到50%深度時 也開始出錯

**放得進context(模型一次能讀的輸入) 不代表用得到**

</details>

#### 錯誤從哪裡進來

依 **錯誤從哪裡進來** 分成三段 答案寫得很有說服力 也可能藏著這些問題 所以不能只看最後的答案 這是粗略的分類 同一個問題可能跨好幾段

<table>
<thead><tr><th>階段</th><th>錯誤</th><th>意思</th></tr></thead>
<tbody>
<tr style="background:#e8f5e9"><td>Retrieval</td><td>Recall ceiling</td><td>需要的證據根本沒被撈到 答案寫得再好也救不回來</td></tr>
<tr style="background:#e8f5e9"><td>Retrieval</td><td>Stale index</td><td>原始文件改了 索引沒更新 撈到的是過時的</td></tr>
<tr style="background:#e8f5e9"><td>Retrieval</td><td>Permission leak</td><td>撈到了使用者不該看的資料</td></tr>
<tr style="background:#fff8e1"><td>Reader</td><td>Lost in the middle</td><td>重要的證據在很長的context(送給模型的整段輸入)中間 被模型忽略</td></tr>
<tr style="background:#fff8e1"><td>Reader</td><td>Distraction</td><td>看起來很像但不相關的段落 把答案帶偏</td></tr>
<tr style="background:#fff8e1"><td>Reader</td><td>Evidence conflict</td><td>撈回來的資料互相矛盾 答案應該講出矛盾 不是偷偷選一個</td></tr>
<tr style="background:#fdecea"><td>Loop</td><td>Compounding error</td><td>一開始理解錯 後面的搜尋跟決定都跟著錯</td></tr>
<tr style="background:#fdecea"><td>Loop</td><td>No stopping rule</td><td>沒有規定什麼時候該回答, 繼續找, 或承認證據不夠</td></tr>
<tr style="background:#fdecea"><td>Loop</td><td>Prompt injection</td><td>撈回來的文字裡藏著指令 想操控agent 撈回來的內容是資料 不是命令</td></tr>
</tbody>
</table>

查問題時順著這個順序問: **對的, 最新的, 有權限看的資料有沒有拿到? 模型有沒有讀對? 後面的步驟有沒有把前面的錯放大?**

#### 答錯時 照順序排查

例子: 問「巴菲特哪一年買下喜詩糖果」 正確答案是1972年 卻回答1980年代 照資料流動的方向 由前往後查

| 順序 | 查什麼 | 怎麼修 |
| --- | --- | --- |
| 1.資料 | 講1972年的那段原文 有沒有被切壞 字幕有沒有辨識錯 | 修資料來源 調整切法 |
| 2.檢索 | 講1972年的那一塊 有沒有出現在候選名單裡 | 提高關鍵字搜尋的權重 候選從20個放寬到50個 |
| 3.組prompt | 講1972年的那一塊 重排之後有沒有擠進送給模型的前幾名 | 換更好的重排模型 送給模型的從3個放寬到5個 |
| 4.模型 | 那一塊明明在prompt裡 還是答錯 | 先改prompt(例如要求先引用年份再回答) 最後才換更大的模型 |

Gary的經驗是 八成以上的錯出在前三步 跟上面那張表的差別: 那張表是 **錯誤的分類** 這張是 **排查的順序**

還有一種情況: 資料庫裡根本沒有答案 但前k名還是會回傳「最接近的」那幾段 排第一只代表 **在這些候選裡最好** 不代表它有答案 要定義什麼時候該說「無法確認」

### 結論

1.RAG分兩段: Retriever負責找, Generator負責根據找到的回答 實作上再加上建索引跟組prompt兩段

2.Indexing決定 **找得到什麼**: 切塊方式(固定長度, 重疊, 照結構), 補背景(Contextual Retrieval, Late Chunking), 不只一塊一塊(RAPTOR, GraphRAG), 搜得快(IVF, PQ, HNSW)

3.檢索有四種 從快到準: BM25(比字), DPR(比意思), ColBERT(比每個token), Cross-encoder(一起讀) 常用BM25 + DPR撈候選 RRF合併 再用Cross-encoder重排

4.衡量檢索有五個指標: Hit@k, Failed@k, Recall@k, MRR@k, nDCG@k 而且要連答案一起評估

5.Agentic RAG要做三個決定: 要不要找, 查什麼, 夠不夠 例子是Self-RAG, CRAG, Search-R1

6.RAG的錯誤分三段: Retrieval, Reader, Loop 只看最後的答案不一定找得到原因

7.實作上: 先清洗再切塊, 用metadata先過濾再搜尋, 答錯時從資料, 檢索, 組prompt, 模型依序往後查
