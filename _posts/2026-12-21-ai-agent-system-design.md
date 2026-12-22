---
layout: post
title: "AI Agent系統設計: 一個退貨請求的旅程"
comments: True
subtitle: "從客人的一句話 到錢退回去 中間經過哪些元件"
tags: aiAgent
author: jyt0532
date: 2026-12-21 15:00:00 -0800
excerpt: "本篇文章用網路商店的AI客服當例子 從定目標開始 一路設計到gateway, router agent, planner agent, RAG, function calling, 轉真人, 跟observability"
description: "AI Agent系統設計: 用網路商店的AI客服當例子 跟著一個退貨請求 看gateway, router, planner, RAG, function calling, 轉真人怎麼串起來 附可以一步一步按的互動圖"
---

這篇整理自[You Can Learn AI Agent System Design In 19 Min \| RAG, Vector Database, Evals, Function Calling](https://www.youtube.com/watch?v=CyLYY_xb5bQ) 部分例子經過改寫

### 前言

要做一個AI agent產品 只會呼叫LLM(大型語言模型 讀一段文字 產生一段回覆的模型)是不夠的

以退貨為例 系統要: 收到客人的訊息 → 查訂單跟公司政策 → 真的去退款 → 回覆客人 中間還要知道什麼時候該交給真人 每一步都需要不同的元件

這篇用一個例子 從頭設計一整個系統: 一家網路商店的 **AI客服**

客服很適合讓AI處理一部分 因為退貨, 換貨, 查包裹這類問題量大又重複 小公司請不起一整個客服中心 但例外跟敏感的情況 還是要交給真人

這篇的 **agent** 指的是由LLM負責判斷的元件 它讀進一段文字 依情況決定接下來要做什麼(交給誰 呼叫哪個工具 回什麼話) 相對的是 **固定流程**: 每一步做什麼 是程式事先寫死的

整篇跟著同一個請求走: **客人**(真人)王小明在網頁聊天輸入「我想退貨 上週買的鞋子太小 只試穿過一次 訂單#1234」

<style>
.flow-pin{position:sticky;top:0;z-index:20;background:#fff;padding:8px 0;border-bottom:1px solid #e5e5e5}
.flow-pin iframe{display:block;width:100%;height:min(460px,52vh);border:1px solid #e5e5e5;border-radius:8px}
.flow-pin.off{position:static;border-bottom:0}
.flow-pin .flow-bar{display:flex;justify-content:space-between;gap:8px;font-size:14px;color:#999;margin-top:4px}
@media (min-width:64em) and (min-height:601px){.flow-pin{width:max(100%,min(1300px,calc(100vw - 25.5rem)))}.flow-pin iframe{height:min(660px,58vh)}}
@media (max-height:600px){.flow-pin{position:static;border-bottom:0}}
</style>
<div class="flow-pin" id="flow-pin">
<iframe src="{{ site.url }}/public/agent_system_design_flow.html?v=2" title="AI Agent 客服系統 一步一步跑一次"></iframe>
<div class="flow-bar"><span>捲動時固定在上方</span><span><a href="{{ site.url }}/public/agent_system_design_flow.html?v=2" target="_blank">開新視窗看大圖</a> · <a href="#" id="flow-pin-toggle">取消固定</a></span></div>
</div>
<script>
(function(){var b=document.getElementById('flow-pin'),t=document.getElementById('flow-pin-toggle');t.onclick=function(e){e.preventDefault();var off=b.classList.toggle('off');t.textContent=off?'固定在上方':'取消固定';};})();
</script>

### 先定目標(互動圖①)

核心想法: **畫架構之前 先寫下「做到怎樣算成功」** 後面每個設計都是為了這幾個數字

| 目標 | 數字 | 為什麼 |
| --- | --- | --- |
| 自動化 | 至少70%的請求從頭到尾沒有真人介入就結案 其餘(最多30%)轉真人 | 這是導入AI的理由 但不能為了自動化硬做 |
| 滿意度 | 對話結束後請客人打分 平均大於4.5分(滿分5分) | 自動化做得再多 客人不滿意也沒用 |
| p50回覆時間 | 小於1秒 | 客服回得慢 滿意度就掉 |
| p95回覆時間 | 小於2.5秒 | 不能只看平均 最慢的那群人也要顧到 |

這裡的回覆時間 指的是客人送出訊息後 收到 **第一句回覆** 的時間 不是整件事處理完的時間

p50跟p95的意思: 把所有回覆時間從短排到長 排在正中間的那個是p50 排在第95%的那個是p95

<details markdown="1" class="example">
<summary>例子: 算一次p50跟p95</summary>

假設今天有20個請求 回覆時間從短排到長(秒)

```
0.3 0.4 0.4 0.5 0.5 0.6 0.6 0.7 0.7 0.8
0.8 0.9 0.9 1.0 1.1 1.2 1.4 1.8 2.2 6.0
```

p50: 正中間是第10跟第11個 都是0.8秒 小於1秒 達標

p95: 20個的95%是19 取第19個 2.2秒 小於2.5秒 達標

平均是1.1秒 被最後那個6秒拉高了 平均會被少數特別慢的請求影響 p50看的是「一般人」的感受 p95看的是「比較倒楣的那群人」的感受 所以目標用這兩個

</details>

### 範圍跟規則(互動圖②)

核心想法: **範圍先縮小 規則照公司給真人客服的規定寫**

範圍只做三件事: 退貨, 換貨, 查包裹在哪

規則有四類

| 規則 | 內容 |
| --- | --- |
| 退貨 | 購買30天內 商品狀況良好(沒有損壞 沒有穿出門 試穿不算) |
| 退款 | 未滿$50自動退款 $50以上要 **經理**(真人)核准才退 |
| 換貨 | 商品狀況良好 部分品項不能換(例如拆封的食品) |
| 轉真人 | 客人要求找真人 客人情緒很差 或問題太複雜agent沒把握 |

為什麼一定要寫規則? 沒有規則 agent可能什麼東西 什麼時候都讓人退 LLM很會講話 但它不知道你公司的規定

退款金額那條 是在模仿真人客服中心本來的做法: 小額直接退 大額要主管簽

### 資料放哪裡(互動圖③)

核心想法: **格式固定的資料放表格 一段段的文字放向量資料庫**

| | 關聯式資料庫 | 向量資料庫 |
| --- | --- | --- |
| 長什麼樣 | 像Excel 一列一筆 每一欄是一個欄位 | 每段文字存成一串代表意思的數字(向量) |
| 放什麼 | 對話紀錄, 訂單, 物流狀態 | 退貨政策, 退款政策, 常見問題 |
| 怎麼找 | 照欄位查 例如「訂單#1234」 | 用意思相近來找 例如「鞋子 退貨」 |

為什麼政策放向量資料庫? 政策是一段段的文字 甚至是PDF 文字當然也能存進表格 但我們要的是 **用意思找**: 客人的說法千奇百怪(「可以退嗎」 「不想要了」) 用關鍵字比對會漏

向量資料庫的做法是 用一個專門的模型把每段文字轉成一串數字 意思越接近 數字就越像 搜尋時把問題也轉成一串數字 找最像的那幾段 就像手機相簿可以「找相似的照片」 照片存成數字之後 就能算兩張有多像 它挑的是「最像的」 不保證一定找對

這就是[CS329Z - RAG](https://www.jyt0532.com/2026/12/20/cs329z-retrieval-augmented-generation/#retrieval-怎麼找-怎麼排)講過的兩種搜尋方法: 用向量比意思的叫 **DPR** 用共同的字來比的叫 **BM25** 客人說「不想要了」 政策寫的是「退貨」 一個字都沒重複 BM25就找不到

### 入口: Gateway(互動圖④⑤⑥)

核心想法: **請求不直接進agent 先經過一個門口檢查**

客人從兩個管道進來: 網頁聊天 跟 email

所有請求先經過 **gateway**(所有請求的共同入口) 它負責四件事

1.驗證身分: 例如登入狀態 單一登入(一組帳號登入好幾個系統)

2.遮蔽個資(PII 例如電話, 信用卡號): 不需要的個資不要送進LLM

3.流量限制: 同一個人一分鐘最多送幾次 避免被灌爆

4.擋掉重複的請求: 客人連按兩次送出 不要處理兩次(退款工具本身也要防止同一筆退兩次 這裡只是第一道防線)

第4點在[CS329Z - Frameworks & Orchestration](https://www.jyt0532.com/2026/12/20/cs329z-frameworks-and-orchestration/#長時間任務的可靠性)叫 **冪等**: 同一個請求做兩次 結果跟做一次一樣 做法也相同: 客人打開退貨畫面時 網頁先產生一個編號 連按兩次送出 帶的都是 **同一個編號** gateway看到處理過的編號 就不再做一次 直接回第一次的結果

通過之後 從關聯式資料庫讀出這位客人之前的對話, email內容跟訂單紀錄 一起往下送 讀出來的紀錄一樣遮過個資

其中「之前的對話」 就是[CS329Z - Agent Memory](https://www.jyt0532.com/2026/12/19/cs329z-agent-memory-architectures/#記憶的種類)講的 **Episodic Memory**(發生過什麼): 平常存在外面 需要時才拿出來給模型看 例如客人說「跟上次一樣的問題」 沒有之前的對話 模型就不知道上次是什麼

<details markdown="1" class="example">
<summary>例子: 王小明的請求讀出了什麼</summary>

```
客人: 王小明
過去對話: 2段(上個月問過運費)
訂單#1234: 運動鞋 $35 6天前購買
```

後面判斷能不能退貨 用的就是這筆訂單資料

</details>

### 分工: 誰判斷 誰說話 誰做事(互動圖⑦⑧⑨)

核心想法: **不要讓一個agent做所有事 拆成幾個角色 每個只做一件事**

| 角色 | 是什麼 | 做什麼 | 為什麼要有它 |
| --- | --- | --- | --- |
| Router agent | agent | 判斷客人想做什麼 交給誰 | 退貨跟查包裹要做的事完全不同 |
| Q&A agent | agent | 自動處理期間 唯一跟客人說話的窗口 | 後面要跑好幾秒 不能讓客人乾等 |
| Planner agent | agent | 決定步驟 提出要呼叫哪個工具(由程式執行) | 讓事情真的被做完 |
| 真人客服 | 真人 | 接手agent處理不了的請求 直接跟客人溝通 | 守住滿意度 |

#### Router agent: 先判斷要做什麼(互動圖⑦)

Router agent負責判斷 **這個請求的下一站是誰** 它看兩件事

1.意圖: 退貨, 換貨, 還是查包裹 決定交給哪個planner

2.該不該交給真人: 客人很生氣 直接要求找真人 或問題複雜到agent沒把握

王小明這次: 意圖是退貨 語氣正常 請求單純 → 交給退貨planner

#### Q&A agent: 先回一句話(互動圖⑧)

Q&A agent專門跟客人對話

為什麼需要它? 後面要查政策 呼叫好幾個系統 可能要好幾秒 讓客人乾等 p50小於1秒的目標就做不到

所以請求到了Router 不用等它判斷完 就同時交給Q&A agent先回「收到 我幫你查一下」 並顯示目前在做什麼 客人一直看得到進度 對話感覺是連續的

這是[Agent Design Pattern(3) - Parallelization](https://www.jyt0532.com/2026/12/16/parallelization/#兩種parallelization)的 **Sectioning**: 判斷意圖 跟先回一句話 互相不需要對方的結果 那就同時做

注意這只解決 **第一句回覆** 的速度 整件事處理完還是要好幾秒 而且Q&A agent自己也要呼叫模型 要穩定在1秒內 第一句可以直接用固定的訊息

後面的planner做完事 **不直接跟客人講話** 而是把結果交回Q&A agent 由它回覆 就像一家公司對外只有一個窗口 其他人在後面做事

#### 真人客服: Human in the loop(互動圖「另一條路」)

Router agent判斷要轉真人時 請求交給 **真人客服** 由他接手跟客人溝通 處理這個例外 從這裡開始就是真人在回覆客人

這就是目標裡那最多30%: 寧可轉給人 也不要讓agent硬做 把滿意度拉下來

另外一種會用到真人的情況是規則規定的: $50以上的退款要經理核准 這種請求只有退款那一步要真人點頭 但它也算有真人介入 不算在70%的自動化裡

#### Planner agent: 決定步驟 呼叫工具(互動圖⑨⑫⑬)

每種請求有自己的planner: 退貨planner, 換貨planner, 查包裹planner Router決定交給哪一個

Planner靠 **function calling** 做事: 事先準備好一份工具清單(每個工具的名稱, 用途, 參數) 模型從裡面挑一個 輸出「用什麼參數呼叫哪個工具」 程式負責真的去呼叫 再把結果交回模型

重點跟[CS329Z - Tool Use](https://www.jyt0532.com/2026/12/20/cs329z-tool-use-and-function-calling/#一次工具呼叫發生了什麼)一樣: 模型只寫出「要呼叫什麼」 程式檢查有沒有這個工具, 參數對不對 才真的執行 (這裡檢查的是格式 符不符合退貨政策是下一節的事)

這個系統接了四個外部系統 每個系統提供幾個可以呼叫的操作(例如Stripe是金流服務 `refund`退款是它的一個操作)

| 系統 | 可以呼叫的操作 |
| --- | --- |
| Shopify(電商平台) | 查訂單狀態 建立退貨 換貨 |
| Stripe(金流服務) | 退款 |
| 物流(3PL 幫商店倉儲出貨的物流公司) | 查包裹現在在哪 |
| CRM(客戶關係管理系統 記每個客人的資料跟往來紀錄) | 建立或更新客服工單(一筆待處理事項的紀錄) |

<details markdown="1" class="example">
<summary>例子: 退貨planner的工具呼叫</summary>

政策檢查通過之後(下一節)

```
呼叫 shopify.create_return(訂單=#1234)
→ 退貨授權編號 RMA-5521

呼叫 stripe.refund(訂單=#1234, 金額=35)
→ 退款完成
```

RMA(Return Merchandise Authorization)是退貨授權編號 客人寄回商品時要附上

</details>

**能不用agent就不用**: 退貨的步驟其實很固定(檢查政策 → 建立退貨 → 退款) 步驟固定的話 直接寫成程式的固定流程就好 不需要讓模型決定下一步 用到agent的地方越少 系統越可靠 越好測

這篇為了示範function calling 把退貨planner當成agent 實作時可以把它換成固定流程 政策檢查就改由程式做: 把政策裡能明確判斷的條件(30天, $50)寫成程式裡的規則 政策文件改了 規則也要跟著改 這個觀念在[CS329Z - Frameworks & Orchestration](https://www.jyt0532.com/2026/12/20/cs329z-frameworks-and-orchestration/#誰決定流程-model-workflow-agent)也講過: 能用workflow就用workflow 下一步需要模型判斷 才用agent

<details markdown="1">
<summary>停下來想一想: 客人說「包裹三天都沒動 我很生氣 叫真人來」 Router agent會交給退貨planner, 換貨planner, 查包裹planner, 還是真人客服?</summary>

真人客服 雖然意圖是查包裹 但客人直接要求真人 情緒也很差 符合轉真人的條件

</details>

#### 融會貫通: 轉真人像Handoff 交給planner像Agent-as-tool

融會貫通的時刻到了 還記得我們在[CS329Z - Multi-Agent Systems](https://www.jyt0532.com/2026/12/21/cs329z-multi-agent-systems/#handoff-vs-agent-as-tool-方向盤在誰手上)學過 找另一個agent幫忙有兩種方式嗎? 那時候的例子是另一個系統 裡面只有客服agent跟退款agent兩個角色

1.**Handoff**: 客服agent把整個對話交給退款agent 之後由退款agent直接回覆使用者

2.**Agent-as-tool**: 客服agent問退款agent一件事 拿到結果後 還是由客服agent回覆使用者

大概念一句話

> 把工作交出去之後 誰跟客人講話?

覺不覺得跟這篇的分工很像? 沒錯 因為大概念都是一樣的 而且這篇兩種都找得到影子

| | 轉真人客服 | 交給退貨planner |
| --- | --- | --- |
| 比較像哪一種 | Handoff | Agent-as-tool |
| 之後誰跟客人講話 | 真人客服 | 還是Q&A agent |
| 做完之後 | 真人繼續服務客人 | 把結果交回Q&A agent |
| 跟原本不一樣的地方 | 接手的是真人 不是另一個agent | 派工作的是Router 收結果的是Q&A agent 原本這兩件事都是客服agent做的 所以只是像 不是標準的Agent-as-tool |

為什麼不都用同一種? 退貨可以照規則做完 客人只要知道結果 維持同一個窗口比較順 需要轉真人的 通常是客人不想再跟AI講話 或agent沒把握 這時候再由AI傳話 只會更糟

<details markdown="1">
<summary>停下來想一想: 如果改成退貨planner退完款 自己直接跟客人說「已退款」 之後客人的問題也由它回答 這比較像Handoff還是Agent-as-tool?</summary>

Handoff 因為之後跟客人講話的人換成了planner

</details>

### 查政策: RAG加政策檢查(互動圖⑩⑪)

核心想法: **planner動手之前 先把公司政策撈出來 逐條對過**

LLM不知道這家公司的退貨政策 這是公司自己的資料 所以要先查

1.**RAG**(Retrieval-Augmented Generation): 程式先用「鞋子 退貨」去向量資料庫搜尋 把撈到的政策段落連同客人的請求 一起放進context(這次送給模型看的全部內容) 讓模型根據這些段落判斷

2.**政策檢查**: 退貨planner拿訂單資料跟撈到的政策逐條對 分兩關

- 能不能退貨(30天內 狀況良好): 不符合 → 不呼叫任何工具 把原因交給Q&A agent跟客人解釋 符合 → 建立退貨

- 能不能自動退款(未滿$50): 符合 → 直接退款 $50以上 → 退款要等經理核准

<details markdown="1" class="example">
<summary>例子: 王小明的政策檢查(互動圖⑪到⑮)</summary>

撈到的政策

```
退貨: 購買30天內 商品狀況良好
退款: 未滿$50自動退款 $50以上需經理核准
```

逐條對

1.6天前購買 → 30天內 ✔

2.只試穿過一次 → 狀況良好 ✔

3.$35 → 未滿$50 可以自動退款 ✔

全部符合 → planner呼叫Shopify建立退貨 再呼叫Stripe退款 → 結果交回Q&A agent

Q&A agent回覆: 「已幫你建立退貨(編號RMA-5521) $35的退款已送出 會退回原付款方式」

</details>

兩個寫prompt的原則

1.**檢查要寫清楚**: 在planner的prompt(給模型的指示)裡明確寫出「呼叫工具之前 先做哪些檢查」 不寫 模型可能跳過檢查直接退款 但prompt只是指示 模型還是可能不照做 所以金額上限這種硬規則 要在退款工具的程式裡再擋一次

這跟[Agent Design Pattern(1) - Prompt Chaining](https://www.jyt0532.com/2026/12/16/prompt-chaining/#把問題拆開)的 **Gate** 是同一個道理: 沒過就不往下走 而且Gate要用 **程式** 寫 才一定擋得住 所以退款工具收到$50以上的請求時 要先去資料庫查有沒有經理的核准紀錄 沒有就不退

2.**做太多就拆開**: 一個agent要做的事太多 就拆成幾個 每個只做一件 例如一個prompt同時寫退貨, 換貨, 查包裹的規則 模型很容易把換貨的規則套到退貨上 拆開之後 每個agent只讀到自己需要的規則 比較不會hallucinate(講出看起來合理但不正確的內容)

<details markdown="1">
<summary>停下來想一想: 客人10天前買了一件$80的外套 狀況良好 想退貨 會發生什麼事?</summary>

符合退貨條件(30天內 狀況良好) 退貨planner照常建立退貨 但$80在$50以上 不能自動退款 退款這步要等經理核准 核准了才呼叫Stripe 被拒絕就由Q&A agent跟客人說明

</details>

### 上線之後(互動圖⑯⑰)

核心想法: **一直記下每個請求的結果 對照一開始定的目標**

系統要記下每個請求的結果(observability 可觀察性): 每一步花多久, 有沒有失敗, 失敗原因, 為什麼轉真人, 客人打了幾分 才能回答這幾個問題

1.自動處理的比例有沒有到70%?

2.滿意度有沒有超過4.5?

3.p50, p95有沒有在1秒, 2.5秒內?

沒達標時 看每一步的紀錄就知道要改哪裡 例如p95太慢 是哪一步特別慢 轉真人太多 是哪種原因最多 如果一開始沒定目標 這一步就沒有東西可以對

不過紀錄只告訴你 **發生了什麼** 做得 **好不好** 要另外評估([CS329Z - Frameworks & Orchestration](https://www.jyt0532.com/2026/12/20/cs329z-frameworks-and-orchestration/#看得到發生了什麼)也提過) 例如紀錄顯示退款成功 但客人其實是想換貨 光看紀錄看不出來 要靠客人打的分數, 抽幾段對話來看, 再對照一開始定的目標

另外 如果商店本來就用CRM管客服 退貨planner最後一步可以呼叫CRM 建立或更新一張工單 商店內部的人不用打開聊天紀錄 也知道發生了什麼

這個設計還沒處理的: 最忙的時候每秒有多少請求(例如黑色星期五跟聖誕節 網購的人比平常多很多) 系統怎麼擴充(scalability)撐住 這些要跟工程團隊一起決定

### 融會貫通: 跟Routing是同一個想法

融會貫通的時刻到了 還記得我們在[Agent Design Pattern(2) - Routing](https://www.jyt0532.com/2026/12/16/routing/#routing)學過什麼嗎?

email助理收到五種完全不同的信 擠在同一個prompt裡互相干擾 所以先做一件小事: **判斷這是哪一種信** 再送到專門處理那種信的流程 每條路有自己的prompt 自己的工具

大概念是: **先分類 再分流 每一類有專門的處理方式**

覺不覺得跟這篇的Router agent很像? 沒錯 因為大概念都是一樣的

| | Routing(email助理) | Router agent(AI客服) |
| --- | --- | --- |
| 分類什麼 | 信的種類: 活動, 待辦, 帳單, 其他 | 客人的意圖: 退貨, 換貨, 查包裹 |
| 分完交給誰 | 每種信一條專門的流程 | 每種請求一個專門的planner |
| 分不出來或不該處理 | 走「不處理」 | 轉真人客服 |
| 多了什麼 | | 還要判斷情緒跟有沒有把握 決定要不要轉真人 |

新增一種請求(例如「取消訂單」)也一樣輕鬆: Router多一個選項 多一個planner 其他planner一個字都不用改 只有Router的分類跟測試要更新

### 結論

1.畫架構之前先定目標 自動化比例, 滿意度, p50跟p95 後面每個設計都是為了這幾個數字

2.規則照公司給真人客服的規定寫 包含什麼時候一定要轉真人

3.格式固定的資料放關聯式資料庫 一段段的政策文字放向量資料庫 用RAG撈

4.請求先過gateway: 驗證身分, 遮蔽個資, 流量限制, 擋重複請求

5.分工: Router判斷意圖 Q&A agent是唯一對客人說話的窗口 planner用function calling呼叫工具 搞不定的轉真人

6.把工作交出去時 先想好之後誰跟客人講話: 換人接手比較像Handoff 做完交回原本的窗口比較像Agent-as-tool

7.planner動手之前先查政策 檢查要明確寫在prompt裡 步驟固定的流程直接寫成程式 不用agent

8.上線後一直記錄每個請求 對照一開始定的目標

這篇看的是整個產品的架構 下一篇會把鏡頭拉近到一個agent身上: 它怎麼記住客人, 包在它外面的程式怎麼控制它, 一直呼叫工具時怎麼知道該停, 以及上線後怎麼持續變好
