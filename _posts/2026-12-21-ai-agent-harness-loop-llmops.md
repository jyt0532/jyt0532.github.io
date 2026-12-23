---
layout: post
title: "AI Agent的四個關鍵字: Harness, Loop Engineering, LLM Ops, Eval"
comments: True
subtitle: "模型是一匹馬 harness是馬具 LLM Ops是定期體檢"
tags: aiAgent
author: jyt0532
date: 2026-12-21 16:00:00 -0800
excerpt: "本篇文章用一個網路商店處理退款的例子 從頭跑一次agent 解釋harness, loop engineering, LLM Ops, eval 這四個詞各自在管什麼 以及它們怎麼接起來"
description: "Harness, Loop Engineering, LLM Ops, Eval是什麼 用AI agent處理退款客訴的例子 從頭跑一次 看四個詞各自管什麼 怎麼接起來 附可以一步一步按的互動圖"
---

這篇整理自[You Can Learn AI Agent Harness & Loop Engineering In 19 Min \| LLM Ops, Eval, Tracing, RAG](https://www.youtube.com/watch?v=GrNbuWWJYiI) 部分例子經過改寫

### 前言

最近講agent一定會聽到四個詞: Harness, Loop Engineering, LLM Ops, Eval

這四個詞聽起來很玄 其實都在回答同一個問題

LLM(大型語言模型)像一顆很強的腦 從大量資料學到一般知識 但它 **完全不認識你** 不知道你的公司 你的客人 你的規則

AI agent就是讓LLM不只回答問題 還能自己決定要做哪些動作(查資料 退款 約會議) 一步一步把任務做完的系統 這四個詞講的都是 **怎麼把LLM包成一個靠得住的agent**

| 關鍵字 | 一句話 | 回答的問題 |
| --- | --- | --- |
| Harness | 包在模型外面的那層程式 | 怎麼讓模型照我要的方式做事? |
| Loop Engineering | 設計agent的loop什麼時候繼續 什麼時候停 | 模型要呼叫好幾次工具時 誰決定做完了? |
| LLM Ops | 讓系統上線後持續變好的流程 | 怎麼知道它跑得好不好 壞了怎麼修? |
| Eval | LLM Ops裡打分數的那一步 | 這一次跑得好嗎? 健康嗎? |

整篇用同一個例子: 一家網路商店的 **老闆**(真人) 請 **商店agent**(我們做的AI agent 包含LLM跟包在外面的程式) 處理退款客訴 客訴是 **客人**(真人) 留下的

<style>
.flow-pin{position:sticky;top:0;z-index:20;background:#fff;padding:8px 0;border-bottom:1px solid #e5e5e5}
.flow-pin iframe{display:block;width:100%;height:min(460px,52vh);border:1px solid #e5e5e5;border-radius:8px}
.flow-pin.off{position:static;border-bottom:0}
.flow-pin .flow-bar{display:flex;justify-content:space-between;gap:8px;font-size:14px;color:#999;margin-top:4px}
@media (min-width:64em) and (min-height:601px){.flow-pin{width:max(100%,min(1300px,calc(100vw - 25.5rem)))}.flow-pin iframe{height:min(660px,58vh)}}
@media (max-height:600px){.flow-pin{position:static;border-bottom:0}}
</style>
<div class="flow-pin" id="flow-pin">
<iframe src="{{ site.url }}/public/harness_flow.html?v=3" title="Agent Harness + LLM Ops 一步一步跑一次"></iframe>
<div class="flow-bar"><span>捲動時固定在上方</span><span><a href="{{ site.url }}/public/harness_flow.html?v=3" target="_blank">開新視窗看大圖</a> · <a href="#" id="flow-pin-toggle">取消固定</a></span></div>
</div>
<script>
(function(){var b=document.getElementById('flow-pin'),t=document.getElementById('flow-pin-toggle');t.onclick=function(e){e.preventDefault();var off=b.classList.toggle('off');t.textContent=off?'固定在上方':'取消固定';};})();
</script>

### 一次agent run長什麼樣子(互動圖①②⑩)

核心想法: **一次agent run = 使用者送出一個問題 → agent回覆** 中間呼叫幾次工具都算同一次

最陽春的版本只有三樣東西 這其實只是一次模型呼叫 還不算agent

1.system prompt(開發者事先寫好 告訴模型它是誰 要怎麼做事的那段文字)

2.這個對話到目前為止的聊天紀錄

3.使用者這次的問題

這三樣東西會被組成 **working memory** 也就是這一次要送給模型看的全部內容 也有人叫它context 後面會一直往裡面加東西(撈到的記憶 工具的結果)

模型讀完working memory 產生回覆 結束

<details markdown="1" class="example">
<summary>例子: 老闆問了一個問題</summary>

老闆輸入: 「找出最近兩個月要求退款的客訴 還沒退款的幫我處理」

working memory 長這樣

```
[system prompt] 你是網路商店的營運助理…
[對話紀錄] (這個對話剛開始 空的)
[問題] 找出最近兩個月要求退款的客訴 還沒退款的幫我處理
```

模型看到這三行 它不知道這家店的退款政策 不知道哪些客人抱怨過 也查不到誰已經退款了 只能回一些「建議您先檢查訂單系統」之類的空話

</details>

問題有兩個

1.**沒存就沒了** working memory是臨時的 這次run結束就丟掉 如果系統沒有另外把對話存起來 下次再問又是從零開始

2.**模型不知道你的事** 它的知識來自訓練資料 你家的退款政策跟客人不在裡面

所以要幫它補記憶

### 記憶: 補上模型不知道的事(互動圖③⑪⑫)

核心想法: **把模型需要但不知道的東西 存在檔案或資料庫裡 需要的時候撈出相關的放進working memory**

長期記憶分三種: Procedural, Episodic, Semantic

| 種類 | 存的是 | 例子 | 怎麼存 | 怎麼撈 |
| --- | --- | --- | --- | --- |
| Procedural | **怎麼做事** | 退款SOP(標準作業步驟) | 寫成檔案(skill) | 直接讀檔 |
| Episodic | **發生過什麼** | 某位客人上週三抱怨鞋子太小 | 每件事都記 帶時間戳記 | SQL + 語意搜尋 |
| Semantic | **知道什麼**(長期事實) | 退款政策: 購買30天內可全額退款 | 人寫進去 或從對話提煉 | RAG |

這三種記憶在[CS329Z - Agent Memory Architectures](https://www.jyt0532.com/2026/12/19/cs329z-agent-memory-architectures/)有更完整的介紹 這篇只看harness要怎麼 **存** 跟 **撈** Semantic放最後講 因為它有一部分是從Episodic整理出來的

#### Procedural: 寫成檔案(互動圖③)

procedural memory就是一份份的說明書 告訴agent遇到某種事情要怎麼做

現在常聽到的 **skill** 就是這個 一個純文字檔(通常是markdown格式) 寫著某件事的步驟

harness平常只把每個skill的名稱跟一句說明放進working memory 模型判斷這次用得到 才讀整份檔案 這樣skill再多 也不會把working memory塞爆

這就是[CS329Z - Agent Design Patterns](https://www.jyt0532.com/2026/12/19/cs329z-agent-design-patterns-and-scaffolds/#context-management-patterns)講過的 **Progressive Disclosure**: 先給名稱跟一句說明 用到才給全文

#### Episodic: 全部記下來(互動圖③⑪)

episodic memory的存法最簡單: 每一次對話 每一個事件 帶著時間戳記 接在一張表的最後面

撈的時候要看問題長什麼樣

1.**只跟時間或欄位有關**: 例如「這位客人最近10次對話」 一個SQL查詢就夠了(依客人跟時間篩選 排序 取前10筆)

2.**跟內容的意思有關**: 例如「最近兩個月 要求退款的客訴」 「最近兩個月」可以用SQL篩 但「要求退款」寫在對話內容裡 客人可能寫「我要退錢」 「可以退貨嗎」 「這東西爛掉了還我錢」 用關鍵字比對會漏掉

第二種要先用SQL把範圍縮小 再用 **語意搜尋**: 把每段對話跟「要求退款」這句話都轉成一串數字(向量) 意思越接近 這串數字就越像 算出每段對話跟「要求退款」有多像 留下最像的那幾段

這樣「我要退錢」跟「還我錢」雖然沒有「退款」兩個字 也會被找到 當然它是挑「最像的」 不保證百分之百正確

先篩條件 再比意思 就是[CS329Z - RAG](https://www.jyt0532.com/2026/12/20/cs329z-retrieval-augmented-generation/#metadata-每塊貼上標籤)講過的用 **metadata**(每段文字貼上的標籤 例如日期)過濾: 語意搜尋看得懂「退款」 但對「最近兩個月」不敏感 可能把去年的退款對話也撈進來 所以日期交給SQL

為什麼不全部塞進去? 最近兩個月可能有2,000段對話 你要的是其中20段 全部塞進working memory 又貴又慢 模型還容易被不相關的內容干擾 這也是同一堂課的原則 **Focus the Context**: 只放這次任務需要的

#### Semantic: 從對話裡提煉(互動圖③⑫)

semantic memory放的是長期成立的事實 有兩個來源

1.人直接寫進去 例如退款政策

2.從大量對話裡 **自動提煉** 出來

第二種的做法: episodic memory累積到一定量 就交給一個 **summarizer agent**(另一個專門做摘要的模型) 讀過一遍 把重複出現的內容寫成事實 存進semantic memory

<details markdown="1" class="example">
<summary>例子: 為什麼要設門檻 每2,000段對話才整理一次</summary>

假設商店有一百萬個客人 客服對話也是幾百萬段

如果每段對話結束都叫summarizer agent整理一次 就是幾百萬次模型呼叫 很貴

改成每累積2,000段對話整理一次 次數少很多 而且一次看2,000段 才看得出「退款客訴最常見的原因是尺寸不合」這種要看很多段才成立的規律

模型是按 **token**(模型處理文字的單位 中文大約一個字是一到兩個token)計費的 輸入跟輸出都算 summarizer agent一次要讀2,000段對話 輸入很長 所以通常用比較便宜的模型

</details>

提煉出來的事實不一定永遠成立(例如下一季最常見的原因變了) 所以也要定期更新

這兩件事在[CS329Z - Agent Memory Architectures](https://www.jyt0532.com/2026/12/19/cs329z-agent-memory-architectures/#pattern-3-reflective-memory-consolidation)各是一個Pattern

1.從一堆紀錄整理出結論: **Reflective Memory Consolidation**

2.定期更新整理出來的事實, 刪掉過時的: **Memory Maintenance**

刪的是semantic memory裡過時的事實 episodic memory裡原本的對話要留著 整理的當下 不知道以後會需要哪個細節

撈semantic memory用 **RAG**(Retrieval-Augmented Generation): 先用語意搜尋找出跟問題相關的事實 放進working memory 再讓模型根據這些事實回答 因為它存的是一段段文字 要找的是意思相關的那幾段 [CS329Z - Retrieval-Augmented Generation](https://www.jyt0532.com/2026/12/20/cs329z-retrieval-augmented-generation/)有完整介紹

<details markdown="1">
<summary>停下來想一想: 「列出上週三下午的所有對話」跟「找出上個月說想取消訂單的客人」 哪一個需要語意搜尋? 都是從哪一種記憶撈?</summary>

都從Episodic撈 因為是「發生過什麼」

第二個需要語意搜尋 「想取消訂單」寫在對話內容裡 客人可能說「不要了」 「可以不寄嗎」 第一個只跟時間有關 SQL就夠了

</details>

### Harness: 控制那匹馬(互動圖①到⑫)

核心想法: **模型是一匹很有力的馬 harness是馬具** 讓牠往你要的方向跑

harness這個字原本就是馬具 馬很有力 但沒有馬具 你不知道牠會跑去哪 自己還可能受傷

模型也一樣 它每次做的事是 **預測下一個字出現的機率** 再從機率裡挑一個 只要是用挑的 就有隨機性 寫詩的時候隨機是好事 但幫你退款的時候 你不希望它每次做法都不一樣

就算把隨機調到最低 模型還是可能誤解指令 或漏做一步 所以需要外面的程式來規定它能做什麼 檢查它做了什麼

所以harness就是包在模型外面 讓它照你的方式做事的那層程式 到目前為止講到的都是harness的工作

1.組working memory: 放system prompt 聊天紀錄 問題

2.管記憶: 存哪裡 怎麼撈 多久整理一次

3.接下來兩節的: 執行工具 跟決定什麼時候停

模型本身沒變 換一個harness 表現就不一樣 [CS329Z - Frameworks & Orchestration](https://www.jyt0532.com/2026/12/20/cs329z-frameworks-and-orchestration/#harness-包住模型的那層程式)有講到同一個模型配不同harness 分數差很多

市面上有很多框架幫你做harness的一部分(例如LangGraph) 但概念都是一樣的

### Loop Engineering: 什麼時候該停(互動圖④到⑨)

核心想法: **agent會一直「想 → 呼叫工具 → 看結果」 loop engineering就是設計這個loop怎麼跑 其中最關鍵的是怎麼結束**

模型除了讀記憶 還可以 **呼叫工具**(harness提供給模型的函式 例如查客戶資料 退款 約會議) 模型自己不會執行任何東西 它只輸出「我要呼叫哪個工具 參數是什麼」 真正去執行的是harness 執行完把結果接回working memory 模型再決定下一步

這種「想 → 呼叫工具 → 看結果 → 再想」的做法 就是[CS329Z - Agent Design Patterns](https://www.jyt0532.com/2026/12/19/cs329z-agent-design-patterns-and-scaffolds/#reasoningacting-patterns)的 **ReAct**

一個任務常常要呼叫好幾次工具 所以這是一個loop(互動圖的綠色虛線框) 模型每做一次決定叫做一輪 一輪可以要求呼叫一個或好幾個工具

<details markdown="1" class="example">
<summary>例子: 處理退款客訴的loop(互動圖③到⑩)</summary>

老闆的問題: 「找出最近兩個月要求退款的客訴 還沒退款的幫我處理」

商店agent有三個工具: CRM(客戶關係管理系統 記每個客人的訂單跟狀態) 金流(退款) 行事曆(約會議)

開始之前: 從episodic memory撈出最近兩個月20段要求退款的客訴 每段都有訂單編號 再先跟老闆確認結束條件(見後面「處理是什麼意思」的例子)

第1輪: 用這20個訂單編號查CRM → 12筆已退款 8筆還沒 這8筆都在購買30天內 符合退款政策

第2輪: 呼叫金流 → 8筆退款成功

第3輪: 要求呼叫行事曆8次(一次寄一位) → 8位客人都收到回訪邀請

條件都達成 → 停 → 回覆老闆

</details>

如果讓模型完全自己決定 有兩種壞結果

1.**停不下來** 一直呼叫工具 一直燒錢

2.**太早停** 只查了名單就回覆 該退的錢沒退

所以harness裡要有一個 **end-loop guardrail**(結束loop的檢查) 每一輪都問: 任務完成了嗎? 還沒 → 再跑一輪 完成了 → 停下來回覆 模型自己覺得可以回答時 也要先過這一關

檢查的依據是工具回傳的結果 不是模型自己說「我做完了」 例如harness記一張清單 8個訂單編號 每個都有「退款」跟「邀請」兩格 金流工具回傳某筆退款成功 就勾那筆的「退款」 16格全勾才算完成

這張清單由程式來勾 跟[Agent Design Pattern(1) - Prompt Chaining](https://www.jyt0532.com/2026/12/16/prompt-chaining/#把問題拆開)的 **Gate** 是同一個道理: 能用程式檢查的 就不要問模型 (後面LLM Ops的第四步也叫Gate 檢查的是「新版本能不能上線」 位置不同 道理一樣: 沒過就不往下走)

另外要有上限 例如最多跑10輪 或同一個工具連續失敗3次 就停下來回報老闆 不然遇到一直失敗的工具 loop會跑不完

最核心的guardrail是 **任務完成** 但「完成」的定義常常不清楚

<details markdown="1" class="example">
<summary>例子: 「處理」是什麼意思(互動圖④)</summary>

老闆說「還沒退款的幫我處理」 這有兩種解讀

1.直接退款 再約回訪

2.列出名單 老闆自己跟進

兩種的結束條件完全不同 所以agent在動手之前 應該先問老闆 老闆回「直接退款 然後寄回訪邀請」 結束條件就變成

1.還沒退款的都退款成功

2.這些客人都收到回訪邀請

agent等老闆回答 再把回答放進working memory繼續做 這樣中途問使用者 還是算同一次agent run

guardrail每一輪就拿這兩條去對

</details>

loop停下來的另一種情況是 **等人**

<details markdown="1" class="example">
<summary>例子: 寫程式的agent卡在等你按允許</summary>

寫程式用的agent(例如Claude Code) 要執行某些指令前會停下來 問你允不允許

如果你跑去做別的事 30分鐘後回來 才發現它25分鐘前就卡在等你按允許 這25分鐘就浪費了

解法: 設一個hook(在特定事件發生時自動執行的程式) 只要agent在等權限 就發通知到你的電腦

loop停下來的時候 不管是做完了還是等人 都要讓人知道

</details>

<details markdown="1">
<summary>停下來想一想: 老闆說「幫我整理這週的客訴」 agent動手之前應該先跟老闆確認什麼?</summary>

結束條件 也就是「整理」做到哪裡算完成: 列一張清單? 依原因分類統計? 還是要逐一回覆客人?

結束條件不清楚 guardrail就不知道什麼時候該停

</details>

### LLM Ops: 上線之後呢(互動圖⑬到⑰)

核心想法: **harness做好了 但你不知道它跑得好不好 所以要一個「記錄 → 打分數 → 找問題 → 修好」的loop**

harness上線之後 最大的問題是 **我們不知道它表現怎樣** 退款真的有退嗎? 回覆有沒有說錯? 每次要等多久?

改進的方法其實不多: 改system prompt 換模型或調模型設定 改撈記憶的方式 但要知道該改哪個 得先有資料

LLM Ops(LLM Operations) 就是這個持續改進的流程 有四步: Trace, Eval, Diagnose, Gate

| 步驟 | 做什麼 | 產出 |
| --- | --- | --- |
| Trace | 把一次agent run的每個事件記下來 | 一棵事件樹 |
| Eval(加Observe) | 用trace回答「做得好嗎」(eval) 「健康嗎」(observe) | 分數 指標 |
| Diagnose | 分數不好的 找出哪一步壞了 為什麼 | 原因 |
| Gate | 改完重跑eval 過了才上線 沒過就繼續修 | 新版本 |

#### Trace(互動圖⑬)

每一次agent run 在執行的過程中就一邊記 記成一棵事件樹 實際上會用現成工具記(例如Langfuse)

要記的東西

1.使用者問了什麼

2.撈了哪些記憶

3.呼叫了哪些工具 幾次 結果是什麼

4.每一步花多久

5.用了多少token(輸入加輸出)

<details markdown="1" class="example">
<summary>例子: 退款那次run的trace</summary>

```
run:「找出最近兩個月要求退款的客訴 還沒退款的幫我處理」 總共14秒 18,200 tokens
├ 撈記憶: skill 1份 過去對話 20段 事實 1筆
├ 第1輪 CRM查20個訂單 → 12筆已退 8筆未退(1.2秒)
├ 第2輪 金流退款 → 8筆成功(2.1秒)
├ 第3輪 行事曆寄邀請 × 8次呼叫(一次一位 一個接一個 共9.0秒)
└ 回覆
```

</details>

trace只是資料 本身不告訴你好不好 下一步才是打分數 [CS329Z - Frameworks & Orchestration](https://www.jyt0532.com/2026/12/20/cs329z-frameworks-and-orchestration/#看得到發生了什麼)也講過: 紀錄不等於評估

#### Eval(互動圖⑭)

這一步用trace回答兩個問題 影片的圖把第一個叫eval 第二個叫observe 這篇放在一起講

1.**做得好嗎**: 邀請真的寄出了嗎? 回覆的數字對嗎?

2.**健康嗎**: 花了幾秒? 用了多少token? 有沒有出錯?

能用程式檢查的就寫程式檢查 而且不能只看trace裡工具說「成功」 要去外部系統對一次(例如查行事曆 邀請是不是真的存在) 這跟[CS329Z - Tool Use](https://www.jyt0532.com/2026/12/20/cs329z-tool-use-and-function-calling/#評估工具用得好不好)的τ-bench(考客服agent的一套題目)一樣: 不看agent說了什麼 看最後資料庫的狀態對不對 沒辦法用程式檢查的(例如回覆語氣好不好) 可以叫另一個模型當裁判打分數 叫做 **LLM-as-a-judge**

#### Diagnose(互動圖⑮)

eval發現問題後 要找出 **哪裡壞了** 跟 **為什麼**

<details markdown="1" class="example">
<summary>例子: 太慢了</summary>

eval結果: 退款8/8 邀請8/8 但總共花了14秒 目標是5秒內

順著trace看: 行事曆那一步花了9秒

再往下看: 第3輪模型要求呼叫8次行事曆工具 一次只寄一位 8次一個接一個跑 但行事曆工具其實支援一次寄給多位

推測原因: system prompt沒告訴模型可以一次寄多位 這只是推測 要改完重跑才知道對不對(見下一節Gate)

如果工具不支援一次寄多位呢? 還有另一條路: 模型一樣要求呼叫8次 但harness同時執行 不要一個等一個 因為8封邀請互相不需要對方的結果 這就是[Agent Design Pattern(3) - Parallelization](https://www.jyt0532.com/2026/12/16/parallelization/#兩種parallelization)的 **Sectioning**

</details>

常見的慢的原因

1.某個工具本身很慢

2.working memory塞太多 模型要讀很久: 例如每個問題都把所有記憶撈一遍 但「現在幾點」這種問題根本不用撈記憶

3.不需要的工具呼叫 或重複的工具呼叫

不知道怎麼修的時候 也可以把trace丟給寫程式的agent 叫它幫忙找原因

如果問題不是慢 而是 **做錯決定** 第一步先看當時的working memory: 需要的資訊在不在裡面?

例如老闆的店規定30天內才能退 agent卻退了一筆45天前的訂單

1.working memory裡沒有退款政策 → 模型根本不知道有30天這條 要查的是 為什麼沒撈到 或工具為什麼沒回傳

2.政策在裡面 但還是退了 → 模型讀到了卻沒照做 先改prompt講清楚 不行再換模型

這是[CS329Z - Introduction to Agentic Systems](https://www.jyt0532.com/2026/12/19/cs329z-introduction-to-agentic-systems/#模型-vs-harness)胡椒罐那題學到的: 機器人找胡椒罐 打開過櫃子1 後來又回去開一次 要先看「櫃子1看過了」這筆紀錄還在不在 才知道該修記憶還是修模型

#### Gate(互動圖⑯⑰)

找到原因後先改 改法有兩種

1.**小修**: 改system prompt 調模型設定 調撈記憶的參數

2.**真的壞了**: 例如工具本身有bug 改prompt救不了 要修程式

改完拿同一批問題重跑一次eval **Gate** 只問一件事: 過了嗎?

1.**過了** → 上線(release) 新版回到harness 下一次run就用新版

2.**沒過** → 回去繼續修 → 重跑 → 重新trace → 重新eval 直到通過

再小的修改也要過Gate 因為修改不一定真的有改善

而且同一個問題最好多跑幾次 模型有隨機性 過一次可能只是運氣好 [CS329Z - Tool Use](https://www.jyt0532.com/2026/12/20/cs329z-tool-use-and-function-calling/#passk-同一題跑好幾次)的 **pass^k** 看的就是: 同一個問題跑k次 是不是每次都成功 一批問題就每題各跑k次 再取平均

退款那個例子屬於小修: system prompt加一句「寄給多位客人時一次送出」 在測試環境(假的金流跟行事曆 不會真的退錢寄信)重跑同一個問題 結果一樣正確 3.8秒 通過 上線

<details markdown="1">
<summary>停下來想一想: 某次run花了30秒 trace顯示撈記憶0.5秒 模型決定2秒 CRM查詢27秒(只呼叫一次) 應該先改prompt 還是先看CRM工具?</summary>

先看CRM工具 慢在工具本身 而且只呼叫一次 不是模型多呼叫了 改prompt幫不上忙

</details>

#### 融會貫通: LLM Ops跟Evaluator-Optimizer是同一個想法

融會貫通的時刻到了 還記得我們在[Agent Design Pattern(5) - Evaluator-Optimizer](https://www.jyt0532.com/2026/12/16/evaluator-optimizer/#一個寫-一個改)學過什麼嗎?

那時候要草擬一封回信 一個模型寫草稿 另一個模型拿著評分標準檢查(字數這種數得出來的 用程式檢查) 沒過就說哪一條沒過, 為什麼 寫草稿的模型照著改 再檢查 直到通過

大概念一句話

> 做一次 → 拿標準打分數 → 找出哪裡不好 → 改了再做一次

覺不覺得跟LLM Ops很像? 沒錯 因為大概念都是一樣的 差別在 **改的是什麼**

| | Evaluator-Optimizer | LLM Ops |
| --- | --- | --- |
| 改什麼 | 這一封回信 | 整個系統: prompt, 撈記憶的方式, 工具的程式 |
| 誰打分數 | 程式(字數) + 另一個模型 | 程式(退款有沒有成功) + LLM-as-a-judge |
| 怎麼知道哪裡不好 | 檢查的模型直接說 | 看trace一步一步找 |
| 什麼時候發生 | 回信寄出之前 | 上線之後 |
| 影響誰 | 這一封信 | 之後的每一次run |

所以那篇的教訓在這裡也成立: **說不出怎樣算好 就沒辦法改** Eval的標準要先寫清楚

<details markdown="1">
<summary>停下來想一想: 商店agent的回覆常常忘記附上退款金額 下面兩種做法 哪一個是Evaluator-Optimizer 哪一個是LLM Ops? (a)每次回覆送出前 請另一個模型檢查 沒附金額就說出來 叫原本的模型重寫 (b)從一百次run的trace發現這個問題 在system prompt加上「一定要附金額」</summary>

(a)是Evaluator-Optimizer 改的是這一次的回覆

(b)是LLM Ops 改的是system prompt 會影響之後的每一次run 所以上線前要先重跑eval 確認真的有變好

</details>

### 兩個loop接起來

現在回頭看整張圖 裡面有兩個loop

| | Agent loop | LLM Ops loop |
| --- | --- | --- |
| 在哪 | harness裡面 | harness外面 |
| 一圈是 | 組context → 模型決定 → 執行工具 → 結果放回去 | trace → eval → diagnose → gate → 上線 |
| 什麼時候停 | 任務完成 或碰到上限(等使用者只是暫停 回答後繼續) | 不停 持續收集trace 定期評估 |
| 目標 | 把 **這一個** 任務做完 | 讓 **整個系統** 越來越好 |

agent loop讓一次run能做完複雜的任務 LLM Ops loop讓整個系統越跑越好

### 結論

1.LLM有大量的一般知識 但不認識你 harness就是補上這個落差 讓它照你的方式做事的那層程式

2.一次agent run從使用者送出問題到回覆 中間呼叫幾次工具都算同一次

3.長期記憶分三種: Procedural寫成檔案(skill), Episodic每件事都記 用SQL加語意搜尋撈, Semantic存事實 用RAG撈

4.episodic記憶累積到一定量 交給summarizer agent提煉成semantic的事實 設門檻是因為每段都整理太貴

5.Loop engineering的重點是結束條件 依工具結果判斷完成 設上限防止跑不完 條件不清楚時先跟使用者確認

6.LLM Ops是trace → eval → diagnose → gate 先有資料才知道要改哪裡 改完要重跑eval才知道有沒有變好

7.Eval問兩件事: 做得好嗎 健康嗎 能用程式檢查的用程式(而且要對外部系統) 不能的用LLM-as-a-judge

8.LLM Ops跟Evaluator-Optimizer是同一個想法: 做 → 打分數 → 改 差別是一個改系統 一個改這一次的回答
