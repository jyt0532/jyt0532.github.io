---
layout: post
title: Agent Design Pattern(5) - Evaluator-Optimizer
comments: True 
subtitle: agent design pattern - evaluator-optimizer
tags: agentDesignPattern
author: jyt0532
date: 2026-12-16 14:00:00 -0800
---

以下文章是Stanford CS329Z(Engineering AI Agents)第六堂課 還有Anthropic的[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)的筆記

### 上集回顧

[Routing]({{ site.url }}/2026/12/16/routing/)那篇 我們把email分成好幾種 送到不同的流程 其中客戶抱怨那條路 我故意沒寫

今天就來寫它

**Agent Design Pattern rule #0: 軟體開發的世界裡 唯一不變的真理就是需求一直在變 寫prompt也一樣**

### 新需求: 幫我草擬回信

老闆說 客戶的抱怨信 幫我先草擬一封回信 我看過沒問題再寄

很簡單嘛 一個prompt

```python
draft = llm(f"幫我回覆這封客戶的抱怨信 要有禮貌 {email}")
```

第一天 草稿冷冰冰的 連一句抱歉都沒有

好 加一句「一定要道歉」

第二天 草稿很誠懇 誠懇到直接答應客戶全額退款 公司根本沒有這種政策

好 再加一句「不能承諾政策以外的補償」

第三天 草稿寫了八百字 老闆說客戶不會看完

再加一句「200字以內」

第四天 草稿道歉了 也沒亂承諾 也很短 但通篇都在道歉 沒講接下來要怎麼處理

你發現了嗎 要求越加越多 但模型 **一次寫完** 的那份草稿 總是會漏掉其中一條 然後你只能每天自己看 自己抓

### 叫模型自己檢查?

那在prompt最後加一句「寫完之後 檢查一下有沒有符合上面所有的要求」呢

第六堂課講了一篇論文 標題直接把結論講完了 〈Large Language Models Cannot Self-Correct Reasoning Yet〉

他們做的就是這件事 叫模型檢查自己的答案 有問題就改 結果 **模型反而變差了**

問題不在「檢查」這個動作 而在 **用什麼標準檢查** 一句模糊的「檢查一下」 模型不知道要檢查什麼 只能憑感覺 憑感覺的檢查 常常把對的改成錯的

### 一個寫 一個改

那我們把它拆開

1.**Generator**: 只負責寫草稿

2.**Evaluator**: 只負責檢查 而且手上有一張 **寫得清清楚楚的評分標準**

沒過的話 Evaluator要講出 **哪一條沒過 為什麼** 然後Generator照著回饋改 再交給Evaluator 繞圈直到通過為止

![Alt text]({{ site.url }}/public/evaluator1.svg)

```python
RUBRIC = """
1.有道歉
2.不承諾政策以外的補償(退款政策: 7天內 未拆封 才能退)
3.講清楚接下來要怎麼處理
"""

draft = llm_write_reply(email)
for _ in range(3):                                      # 最多繞3圈
    problems = []
    if len(draft) > 200:                                # 字數用程式檢查 不用LLM
        problems.append(f"太長了 現在{len(draft)}字 要200字以內")
    verdict = llm_evaluate(draft, RUBRIC)               # 其他三條交給Evaluator
    if verdict.passed and not problems:
        return draft                                    # 通過 交給老闆
    problems += verdict.feedback                        # 例如「第2條沒過 你答應了全額退款」
    draft = llm_revise(email, draft, problems)          # 照回饋改
return draft + "\n(繞了3圈還沒全部通過 請人工確認: " + str(problems) + ")"
```

幾個細節

1.**字數那一條 我用程式檢查** 字數是數得出來的東西 不需要請LLM猜 能寫死的 就不要交給模型

2.**退款政策直接寫進評分標準裡** Evaluator不是憑感覺判斷「這樣承諾合不合理」 而是拿著政策條文對照

3.**最多繞3圈** 沒有上限的話 Generator跟Evaluator可能永遠談不攏 你的帳單會一直長

4.**3圈還沒過 就交給人** 而且把沒過的原因一起附上

這下high了 老闆每天收到的草稿 四條要求全部過了 他只要看語氣就好

### Evaluator-Optimizer

**一個LLM負責產生答案**

**另一個LLM負責照標準評估 給出具體的回饋**

**兩個在一個迴圈裡來回 直到通過為止**

Anthropic用了一個很好懂的比喻 這就像一個作家寫文章的過程 寫初稿 給編輯看 照編輯的意見改 再給編輯看 改到可以出版為止

### 什麼時候適合用

這個Pattern不是萬靈丹 講者在課堂上說要有 **三個前提**

1.**回饋講得清楚**: 你說得出「怎樣算好」 如果連你都講不出來 那靠回饋來改 根本沒有方向

2.**LLM真的給得出這種回饋**: 有些標準LLM根本判斷不了 例如「使用者會不會喜歡這個設計」 這種要找真人 不是找Evaluator

3.**Generator看了回饋 真的改得好**: 回饋再清楚 Generator改不動也沒用

Anthropic講的是同一件事 兩個訊號代表適合 一個是 **人給回饋的話 答案明顯會變好** 另一個是 **LLM也給得出那種回饋**

**Agent Design Pattern rule #6: 說不出怎樣算好 就不要叫模型來改**

### 結構

![Alt text]({{ site.url }}/public/evaluator2.svg)

- Generator: 產生答案 收到回饋之後修改

- Evaluator: 照評分標準評估 通過或不通過 不通過要給 **具體** 的回饋

- 你的程式: 控制迴圈 **最多繞幾圈** 超過了怎麼收尾 能用程式檢查的標準 直接用程式檢查

### 優點

- 每一條要求都會被明確檢查 不會再「總是漏掉一條」

- 回饋是具體的 Generator知道要改哪裡

- Generator跟Evaluator各做一件事 又回到第一篇的rule #1

### 缺點

- **貴又慢**: 每繞一圈 就多兩次呼叫 而且你事先不知道要繞幾圈

- **可能永遠不會通過**: 所以一定要有上限 跟超過上限之後的處理方式

- **Evaluator也會錯**: 它可能太鬆 讓不及格的過關 也可能太嚴 一直退件 Evaluator本身也要測

- **兩個用同一個模型的話 盲點可能一樣**: Generator沒注意到的問題 同一個模型當Evaluator 可能一樣沒注意到 可以讓Evaluator用不同的prompt 甚至更強的模型

### 怎麼Apply

1.先把「怎樣算好」寫成一條一條的評分標準 寫不出來 就不要用這招

2.評分標準裡 **能用程式檢查的 就用程式檢查** 例如字數 格式 有沒有包含某個欄位

3.需要事實的 把事實直接給Evaluator 例如政策條文 不要讓它憑印象判斷

4.Evaluator的輸出要有固定格式 例如 `{"passed": false, "feedback": ["第2條沒過 因為..."]}`

5.**一定要設最多繞幾圈** 還有繞完還沒過要怎麼辦

### 問問題時間

Q: 這跟Parallelization的Voting有什麼不一樣? 都是讓模型多做幾次

A: Voting是 **同時** 做好幾次 然後挑一個 每一次都是獨立的 互相不知道對方 Evaluator-Optimizer是 **一次接一次** 每一次都拿著上一次的回饋去改 一個是「多試幾次 挑最好的」 一個是「改到好為止」

Q: 這跟第六堂課講的Reflexion一樣嗎?

A: 很像 都是「做完 → 看哪裡不好 → 下次改進」 差別在Reflexion是 **agent** 每次嘗試完 把反省存進記憶 下一次整個任務重做的時候參考 這篇是 **workflow** 針對同一份答案 一改再改 而且Reflexion之所以有效 也是因為它的回饋來自外面 例如真的跑unit test 這跟這篇強調「要有明確的標準」是同一個道理

Q: Evaluator可以用工具嗎?

A: 可以 而且常常更好 第六堂課提到另一篇論文CRITIC 讓負責檢查的模型可以上網查證 跑程式 有工具的檢查者 比只靠自己想的檢查者好很多 以這篇來說 Evaluator可以直接去查這個客戶的訂單日期 看是不是真的在7天內

Q: 那我是不是每個輸出都要加一個Evaluator?

A: 不用 想想你要付的代價 每一圈兩次呼叫 只用在 **錯了很麻煩 而且標準說得清楚** 的地方 像這篇的客訴回信 錯一次可能就是一個客訴變兩個客訴

### 這個系列的總結

五篇寫完了 放在一起看

| Pattern | 一句話 | 形狀誰決定 |
|---|---|---|
| Prompt Chaining | 拆成好幾步 一步接一步 | 你的程式 |
| Routing | 先分類 挑一條走 | LLM挑走哪一條 |
| Parallelization | 互相不依賴的 一起走 | 你的程式 |
| Orchestrator-Workers | 看了輸入才決定分幾份 | LLM決定分幾份 |
| Evaluator-Optimizer | 一個寫 一個改 改到好為止 | LLM決定過不過 你的程式決定最多幾圈 |

五個都是workflow 共同點是 **骨架都是你寫的** 模型只在你允許的地方做決定

而且你應該發現了 我們這五篇的email系統 其實是五個Pattern全部拼在一起

1.詐騙檢查跟處理信件 **同時跑** (Parallelization)

2.處理信件之前先 **分類** (Routing)

3.活動信是一條 **一步接一步** 的流程 (Prompt Chaining)

4.週報是 **看了信才決定分幾份** (Orchestrator-Workers)

5.客訴回信 **寫完再改** (Evaluator-Optimizer)

真實的系統 就是這樣一塊一塊拼起來的

最後回到第一篇開頭 講者引用的那句話 **模式都是半成品** 這五篇不是要你背 而是下次遇到問題的時候 你知道手上有這五種形狀可以挑 挑完之後 再改成適合你的樣子

那如果連骨架都不能寫死呢? 例如「幫我把這個bug修好」 你不知道要查幾個檔案 要試幾次 什麼時候算修好 那就要把控制權整個交給模型了 那是agent 下一個系列再見
