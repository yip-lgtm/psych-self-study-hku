# Weekly Review — Week 2 (Mon 29 Jun — Sun 5 Jul 2026)

## 原文保留區（Preserved Original）

以下部分保留原文的第一人稱內容、日期、數字與意圖，放在深化內容之前；原文後段與本週回顧無關的物理學範本填充（通用圖表、物理方程式與練習題）已刪除，不視為本週紀錄的一部分。深化章節只解釋這份回顧所呈現的學習系統，不虛構新的個人經歷、分數或事件。

The section below preserves the original first-person content, dates, numbers, and intent before the deepening material; the unrelated physics template filler appended to the original file (generic diagrams, physics equations, and practice problems) has been removed and is not treated as part of this week's record. The deepening chapters only explain the learning system shown in this review and invent no new personal history, scores, or events.

> **Week of:** Mon 29 Jun — Sun 5 Jul 2026
> **Total hours studied:** 27.0 / 20 target (135% — over budget, mostly bootcamp setup)
> **PSY bootcamp Day 9-15 / 180** (8.3% complete)

### 1. Wins 🎉

- **AIRI installed and running** — `/app/airi/` cloned + `pnpm install` + Vite dev server on port 5173 (Thu 2 Jul 04:40 UTC)
- **4 bootcamp repos cloned** — HKU-BME-Bootcamp-OpenClaw, istructe-bootcamp, PhysicsSelfStudy, psych-self-study-hku
- **5 bootcamp crons active** — Master Orchestrator (06:00), iStructE Evening (20:00 Mon-Thu), BME Weekend (Sat 09:00), PHYS Weekend (Sun 09:30), PSY Lunch (Mon-Fri 12:30)
- **AIRI Daily Health Check cron** running — `b402411f-9203-485a-9082-f370f68f4469`
- **3.js physics-oscillator-viz** repo created — first visualization tool for PHYS damped & driven oscillator
- **First PSY Lunch Reading fired** — Fri 3 Jul, PSYC7303 Bio Topic 2 Neuroanatomy (CNS/PNS, 4 lobes, subcortical nuclei)

### 2. Misses 😞

- **PSY Lunch only fired 1/5 weekdays** (Fri 3 Jul) — Reason: Cron was set up Thu 2 Jul evening; missed Mon-Thu lunches
- **No JASP / R / Python install** — Reason: Bootcamp setup (AIRI + 4 repos) took entire week's bandwidth
- **No survey designed** — Reason: Month 1 milestone still open
- **iStructE Week 3 stalled** — session 7 (Wind Load + Client Letter) still pending since 11 May

### 3. Learnings 🧠

- **Container rebuilds wipe `/app/` clones** — first rebuild (Fri 3 Jul ~01:00 UTC) lost manual `git clone`s. Init script (`/app/airi-bootcamps/init.sh`) added for fast recovery
- **Long cron messages (>500 chars + file reads) timeout in isolated sessions** — Master Orchestrator first run stuck 12+ min; shortened message + removed file reads fixed it
- **BME Weekend Kickoff = 12h focus** (Sat 09:00 - Sun 13:00) — Phase 1 Life Sciences Foundations, Wk 2/24
- **PSY topic mapping cron → action**: PSYC7303 Bio Topic 2 Neuroanatomy auto-fired Friday lunch → sent to Telegram successfully

### 4. Stats Check

- Hours studied: **27.0h** (12h BME + 5.8h PHYS + 0.5h PSY + 9.7h iStructE/FSI/infra)
- Pages read: **0** (formal primary lit)
- Papers read: **0**
- Anki cards reviewed: **0**
- Survey responses (if collecting): **0**
- Repo activity: 3.js viz (1), AIRI install (1), 4 bootcamp repos cloned (4), 5 crons created (5)

### 5. Next Week's Plan (Week 3 — Mon 6 Jul — Sun 12 Jul)

Top 3 priorities (specific, achievable):

1. **Get PSY Lunch Reading firing every weekday** — verify the cron is on schedule and messages actually arrive in Telegram
2. **Install JASP** — 30 min, just download + first t-test on Noba sample data
3. **Read PSYC7301 Research Methods first chapter** — 45 min lunch slot, Intro to measurement + IV/DV

### 6. Mood / Energy / Health

- Mood (1–10): ~7
- Energy (1–10): ~8 (post-setup momentum)
- Sleep avg: ~7 hrs
- Workout sessions: 0 tracked

> Bootcamp automation is finally operational. Big infra week — energy was high because deliverables were tangible (cron fires → Telegram message → visible system). 27h is over target but mostly on infrastructure that compounds.

### 7. Open Questions / To Ask AI

- **Is 5 crons/day too many?** Master Orchestrator + 4 sub-crons all fire near 06:00 HKT → 5 messages within 4 hours. Might want to consolidate.
- **Should I lock the subfield lean NOW (engineering + data science + decision-making → JDM)?** Or wait till end of Month 1 as planned?

**Reflection:**

> Infrastructure payoff. 27h is over my 20h target, but 21h of it compounds (crones, repos, viz tool). PSY content finally touched Fri 3 Jul after 12 days of zero — that's the unlock. From Week 3 onward, PSY should hit ~0.5h/day via cron + ~2-3h on weekends. Realistic path to Month 1 milestone 1 (survey live + 5 pilot responses) by Day 30 = Tue 21 Jul.

---

## 雙語對照表（Bilingual Glossary）

| 中文概念 | English | 本週回顧中的對應 | 操作性定義 |
|---|---|---|---|
| 自我調節學習 | self-regulated learning | 週回顧、統計檢查、下週計劃 | 計劃—執行—監測—調整的循環 |
| 實施意圖 | implementation intention | PSY Lunch Mon-Fri 12:30 | 若情境 X 出現，則做行動 Y |
| 基礎設施投資 | infrastructure investment | AIRI、四個 repos、五個 crons | 先付出固定成本以降低未來邊際成本 |
| 複利效應 | compounding | 「21h of it compounds」 | 可重用資產令後續每小時產出上升 |
| 回饋迴路 | feedback loop | cron 觸發 → Telegram 訊息 | 行動結果迅速可見並可用於修正 |
| 機會成本 | opportunity cost | 未裝 JASP/R/Python、未設計問卷 | 選 A 即放棄同一時間可做的 B |
| 認知負荷 | cognitive load | 五個 crons 訊息集中 | 工作記憶同時處理的資訊量 |
| 提取練習 | retrieval practice | Anki 0 張、正式文獻 0 篇 | 不看答案主動回憶以鞏固記憶 |
| 分散學習 | spaced practice | 每日 0.5 小時 PSY 的計劃 | 將練習分散於多個時段而非集中 |
| 里程碑 | milestone | Day 30 問卷上線加 5 份試測回覆 | 有日期、可驗證的階段成果 |
| 執行落差 | intention–behaviour gap | PSY Lunch 只觸發 1/5 個工作日 | 意圖與實際行為之間的差距 |
| 後設認知監測 | metacognitive monitoring | 心情 7、能量 8、睡眠約 7 小時 | 觀察並記錄自己的狀態與理解 |
| 目標專一性 | goal specificity | 下週三大優先事項 | 目標寫明行動、時長與完成標準 |
| 系統韌性 | system resilience | init script 應對容器重建 | 故障後快速回復而非從零重做 |
| 子領域選擇 | subfield choice | engineering + data science → JDM | 在探索與承諾之間作時間上的取捨 |
| 可見進展 | visible progress | cron 觸發、訊息到達、系統可見 | 進展被外化為可檢查的訊號 |

## 導論：這是一份關於學習系統的紀錄，而不只是時數表

這份第二週回顧表面上記錄的是時數、安裝與排程，實際上記錄的是一個自我調節學習系統如何從意圖變成可運作的環境。總時數二十七小時超過二十小時目標，但心理學內容只佔零點五小時；若只看總量，這週顯得非常努力，若看組成，則會發現努力主要流向基礎設施。兩種讀法都沒有錯，它們回答的是不同問題：前者問投入多少，後者問投入改變了甚麼。成熟的週回顧必須同時保留這兩個問題，否則高時數很容易掩蓋目標內容尚未開始的事實。

On the surface, this Week 2 review records hours, installations, and schedules; in substance, it records how a self-regulated learning system turns intention into a working environment. The total of twenty-seven hours exceeds the twenty-hour target, yet psychology content accounts for only half an hour; read as a total, the week looks highly effortful, but read by composition, the effort flowed mainly into infrastructure. Neither reading is wrong, because they answer different questions: the first asks how much was invested, the second asks what the investment changed. A mature weekly review must keep both questions alive, or high hours will easily mask the fact that the target content has barely begun.

原文最有價值之處，是它沒有把未完成事項藏起來：JASP、R 與 Python 未安裝，問卷未設計，iStructE 第七節自五月十一日起停滯，Anki 與正式文獻均為零。這種誠實使回顧成為診斷工具而非自我表揚。心理學研究一再顯示，人對自己學習的判斷容易受熟悉感與努力感影響；把零寫下來，恰恰是對抗這種錯覺的方法，因為零是一個可以追蹤、可以解釋、也可以在下週改變的數字。

The most valuable feature of the original is that it does not hide unfinished work: JASP, R, and Python were not installed, no survey was designed, iStructE session 7 had been pending since 11 May, and both Anki reviews and formal literature reading were zero. That honesty makes the review a diagnostic tool rather than self-congratulation. Psychology research repeatedly shows that judgements of one's own learning are swayed by feelings of familiarity and effort; writing down the zeros is precisely a defence against that illusion, because a zero can be tracked, explained, and changed next week.

同時，這週也不能簡單判為偏離主題。五個排程、四個課程倉庫、視覺化工具與健康檢查，構成了一個把未來行動自動化的環境；週五心理學午間閱讀成功觸發並送達 Telegram，是這個環境第一次產出目標內容的證據。問題因此不是「基礎設施有沒有價值」，而是「基礎設施何時必須停止擴張，並開始以內容產出證明自己」。本章的深化部分圍繞這個轉折點展開。

At the same time, the week cannot simply be judged as off-topic. Five schedules, four course repositories, a visualisation tool, and a health check form an environment that automates future action; the successful Friday psychology lunch reading, delivered to Telegram, is the first evidence that this environment produces target content. The question is therefore not whether infrastructure has value, but when infrastructure must stop expanding and start proving itself through content output. The deepening material in this chapter revolves around that turning point.

形式上，本週的投入比率與內容佔比可以寫成兩個簡單但揭示力很強的量。前者顯示超額投入的幅度，後者顯示目標學科在總投入中的位置；把兩者並列，能避免「超額完成」一詞掩蓋組成問題。

Formally, the week's investment ratio and content share can be written as two simple but revealing quantities. The first shows the extent of over-investment, the second shows where the target discipline sits within total investment; placing them side by side prevents the phrase "over target" from masking a composition problem.

$$
\text{Investment ratio}=\frac{27.0}{20}=1.35,\qquad
\text{PSY share}=\frac{0.5}{27.0}\approx 0.019\;(1.9\%)
$$

## 五個核心心智模型（Five Mental Models）

### 心智模型一：自我調節學習是一個循環，不是一次決心

Zimmerman (2002) 把自我調節學習描述為前瞻、表現與自我反思三個互相回饋的階段：學習者先設定目標與策略，執行時監測自己，事後歸因並調整下一輪計劃。這份週回顧正好是第三階段的產物，而下週三大優先事項則是下一輪前瞻階段的輸入。把回顧看成循環的一環而非週末儀式，解釋了為何它必須寫得具體：模糊的反思無法餵給下一輪計劃，具體的數字與原因卻可以。

Zimmerman (2002) describes self-regulated learning as three mutually feeding phases — forethought, performance, and self-reflection: learners set goals and strategies, monitor themselves while performing, then attribute outcomes and adjust the next cycle. This weekly review is exactly the product of the third phase, and next week's top three priorities are the input to the next forethought phase. Seeing the review as part of a cycle rather than a weekend ritual explains why it must be specific: vague reflection cannot feed the next plan, whereas concrete numbers and causes can.

這個模型也提醒我們，監測的對象不只是成果，還包括策略本身。本週監測到「長訊息加檔案讀取會令隔離工作逾時」，於是縮短訊息並移除檔案讀取，問題隨即解決；這是對策略的監測。相比之下，心理學內容只有零點五小時，監測到的是成果不足。兩層監測缺一不可：只監測成果會令人自責，只監測策略會令人沉迷優化工具而忘記學科本身。

The model also reminds us that monitoring targets not only outcomes but the strategy itself. This week, monitoring detected that long messages plus file reads timed out in isolated sessions, so the message was shortened, file reads were removed, and the problem was solved; that is strategy monitoring. By contrast, psychology content totalling half an hour is outcome monitoring. Both layers are necessary: monitoring only outcomes invites self-blame, while monitoring only strategy invites endless tool optimisation at the expense of the discipline itself.

```mermaid
flowchart LR
    A[前瞻 Forethought<br/>目標與策略] --> B[表現 Performance<br/>執行與監測]
    B --> C[自我反思 Self-reflection<br/>歸因與調整]
    C --> A
    B --> D[可見訊號<br/>cron 觸發 / 訊息到達]
    D --> C
```

### 心智模型二：實施意圖把「想做」改寫成「若—則」

Gollwitzer (1999) 的實施意圖研究指出，把目標寫成「若情境 X 出現，我便做 Y」能顯著縮小意圖與行為之間的落差，因為情境線索會自動觸發預先決定的行動，減少當下意志力的負擔。PSY Lunch 排在週一至週五十二時三十分，正是這種結構的外部版本：時間成為線索，閱讀成為預設行動。原文說它只觸發五分之一個工作日，原因不是意志薄弱，而是排程在週四晚才建立，線索根本不存在於週一至週四。

Gollwitzer (1999) showed that writing a goal as "if situation X arises, then I will do Y" substantially narrows the intention–behaviour gap, because the situational cue automatically triggers the pre-decided action and reduces the burden on momentary willpower. PSY Lunch scheduled Monday to Friday at 12:30 is an external version of this structure: time becomes the cue and reading the default action. The original notes it fired on only one of five weekdays, not because of weak will but because the schedule was created on Thursday evening, so the cue simply did not exist from Monday to Thursday.

這個模型對下週計劃的含義很直接：優先事項不應只寫「讀研究方法第一章」，而應寫明在哪個午間時段、用多少分鐘、讀到哪個小節、完成後留下甚麼可檢查的產物。原文已經寫了四十五分鐘與「測量入門加自變項／依變項」，方向正確；再補上完成標準，例如寫下三個測量層次的例子，實施意圖便完整了。

The implication for next week's plan is direct: a priority should not merely say "read the first chapter of research methods," but specify in which lunch slot, for how many minutes, up to which section, and what checkable product will remain afterwards. The original already specifies forty-five minutes and "introduction to measurement plus IV/DV," which is the right direction; adding a completion criterion, such as writing down examples of three measurement levels, would complete the implementation intention.

```mermaid
flowchart TD
    A[目標意圖<br/>我想學心理學] --> B{是否有若—則計劃?}
    B -->|否| C[靠當下意志力<br/>容易被其他事務擠走]
    B -->|是| D[線索出現: 12:30 午間]
    D --> E[預設行動自動啟動<br/>閱讀指定主題]
    E --> F[完成後留下可檢查產物]
```

### 心智模型三：基礎設施是固定成本，內容是邊際產出

經濟學的固定成本與邊際成本區分，可以清楚解釋本週的張力。安裝 AIRI、複製四個倉庫、建立五個排程，是一次性的固定成本；它們的價值不在當週，而在於降低未來每一次學習的啟動成本。當排程自動把閱讀材料送到 Telegram，未來每小時心理學學習所需的搜尋、決定與啟動時間都下降。原文說二十一小時「會複利」，正是這個意思。

The economic distinction between fixed and marginal cost clarifies this week's tension. Installing AIRI, cloning four repositories, and creating five schedules are one-off fixed costs; their value lies not in the current week but in lowering the start-up cost of every future study session. When a schedule automatically delivers reading material to Telegram, the searching, deciding, and starting time required for each future hour of psychology falls. The original's remark that twenty-one hours "compound" means exactly this.

但固定成本模型也有警告的一面：固定成本只有在被反覆使用時才划算。若排程觸發了卻無人閱讀，或倉庫複製了卻無人開啟，固定成本便變成沉沒成本。判斷標準因此是使用率而非建置量。下週驗證 PSY Lunch 每個工作日都觸發且訊息到達，本質上就是在量度這項固定投資的回收情況。

The fixed-cost model also carries a warning: fixed costs pay off only when used repeatedly. If schedules fire but nobody reads, or repositories are cloned but never opened, fixed costs become sunk costs. The criterion is therefore utilisation, not construction volume. Verifying next week that PSY Lunch fires every weekday and messages arrive is, in essence, measuring the payback on this fixed investment.

$$
\text{Value of infrastructure}=\sum_{t=1}^{T}\big(\text{saved start-up cost}_t\big)-\text{setup cost}
$$

### 心智模型四：回饋必須快速、可見、且指向下一步

Hattie & Timperley (2007) 指出，有效回饋要回答三個問題：目標是甚麼、現在在哪裡、下一步做甚麼。本週能量評分八分，原文歸因於「成果具體可見：排程觸發、訊息到達、系統可見」。這正是快速回饋的動機效應：行動與結果之間的距離越短，行為越容易被強化。相比之下，閱讀文獻的回饋慢而模糊，讀完一篇論文很難立刻知道自己進步了多少。

Hattie & Timperley (2007) argue that effective feedback answers three questions: where am I going, where am I now, and what is the next step. Energy was rated eight this week, which the original attributes to tangible deliverables: a cron fires, a message arrives, the system is visible. That is the motivational effect of fast feedback: the shorter the distance between action and result, the more easily behaviour is reinforced. Reading literature, by contrast, gives slow and fuzzy feedback; finishing a paper rarely tells you immediately how much you have improved.

危險在於，人會自然偏向回饋快的活動，於是建置系統的滿足感可能長期擠壓閱讀的沉悶感。對策不是壓抑對系統的興趣，而是為慢回饋活動設計人工的快速訊號：讀完一節便寫三行摘要、做五張提取卡、或在回顧中記錄頁數。原文統計中「頁數零、論文零、Anki 零」已經是這種訊號的雛形，只是下週需要讓它變成非零。

The danger is that people naturally gravitate toward fast-feedback activities, so the satisfaction of building systems can crowd out the dullness of reading over the long term. The remedy is not to suppress interest in systems but to design artificial fast signals for slow-feedback activities: write a three-line summary after each section, make five retrieval cards, or record pages read in the review. The original's statistics — zero pages, zero papers, zero Anki cards — are already the prototype of such a signal; next week it simply needs to become non-zero.

```mermaid
flowchart LR
    A[行動 Action] --> B[結果可見?]
    B -->|快: cron 觸發| C[強化 Reinforcement<br/>能量上升]
    B -->|慢: 閱讀文獻| D[進展模糊<br/>容易被擠走]
    D --> E[人工訊號: 摘要 / 提取卡 / 頁數]
    E --> C
```

### 心智模型五：注意力是稀缺資源，排程即是預算

本週二十七小時分佈在生物醫學工程十二小時、物理五點八小時、心理學零點五小時、其餘九點七小時。這組數字說明，稀缺的不是時間總量——總量甚至超標——而是分配。注意力預算模型把每週看成一份預算表：每個學科的時數是支出，目標是令支出比例與長期目標比例相符。當心理學的長期重要性高而當週佔比只有百分之二，預算表本身就發出了警號。

This week's twenty-seven hours were distributed as twelve for biomedical engineering, 5.8 for physics, 0.5 for psychology, and 9.7 for the rest. These numbers show that the scarce resource is not total time — the total even exceeded target — but allocation. The attention-budget model treats each week as a budget: hours per discipline are expenditures, and the aim is for spending shares to match long-term goal shares. When psychology matters greatly in the long term but receives only two percent in a given week, the budget itself raises the alarm.

Sweller (1988) 的認知負荷理論補充了另一面：同時維持多條戰線會佔用工作記憶，光是記住每個排程、每個倉庫、每個未完成事項，就消耗了本可用於理解概念的容量。原文問「五個排程一天是否太多」，正是預算與負荷兩個模型交匯之處：排程本是為了節省注意力，但過多的訊息本身又成為注意力的支出。

Sweller (1988) and cognitive load theory add the other side: maintaining many fronts at once occupies working memory, and merely remembering each schedule, repository, and unfinished item consumes capacity that could serve conceptual understanding. The original's question — is five crons a day too many — sits exactly where the budget and load models meet: schedules exist to save attention, yet too many messages themselves become an expenditure of attention.

```mermaid
pie title Week 2 hours by area (27.0h total)
    "BME 12h" : 12
    "PHYS 5.8h" : 5.8
    "PSY 0.5h" : 0.5
    "iStructE/FSI/infra 9.7h" : 9.7
```

## 三個根本分歧（Three Fundamental Disagreements）

### 根本分歧一：先建系統，還是先學內容？

主張先建系統的一方會說，沒有自動化環境，自學計劃遲早死於啟動摩擦：每天要決定讀甚麼、找材料、記進度，意志力很快耗盡。本週的證據支持這一點——心理學內容在第十二天才首次觸及，正是因為排程在那天才建立並觸發；系統一就位，內容立刻出現。從這個角度看，二十一小時基礎設施不是拖延，而是把未來一百六十五天的摩擦預先買斷。

Advocates of building the system first would argue that without an automated environment, a self-study plan eventually dies of start-up friction: deciding daily what to read, finding materials, and tracking progress exhausts willpower. This week's evidence supports them — psychology content was first touched on day twelve precisely because the schedule was created and fired that day; once the system existed, content appeared immediately. From this angle, twenty-one hours of infrastructure is not procrastination but a buyout of friction for the remaining one hundred and sixty-five days.

主張先學內容的一方則指出，系統的價值是假設性的，內容的價值是已實現的；每多建一個排程，就多一個需要維護、可能故障、會發訊息打擾的部件。原文同時記錄了容器重建抹除複製、長訊息逾時、五個排程訊息集中等維護成本，證明系統本身也在消耗注意力。若下週心理學時數沒有上升，這場爭論的裁決便很清楚：系統沒有兌現承諾。兩派真正的共識是需要一個兌現期限，例如以第三週的內容時數作為系統投資的驗收標準。

Advocates of content first reply that system value is hypothetical while content value is realised; every additional schedule is another component to maintain, another failure mode, another source of interrupting messages. The original itself records maintenance costs — container rebuilds wiping clones, long-message timeouts, five schedules bunching messages — proving the system also consumes attention. If psychology hours do not rise next week, the verdict is clear: the system has not kept its promise. The real consensus between the camps is a redemption deadline, such as using Week 3 content hours as the acceptance test for the infrastructure investment.

### 根本分歧二：超額時數是投入的證據，還是失衡的警號？

把二十七小時看成成就的一方強調，目標是二十小時，實際完成百分之一百三十五，而且心情七分、能量八分、睡眠約七小時，顯示這不是透支而是 momentum。Locke & Latham (2002) 的目標設定理論認為，具體而有挑戰性的目標能提升表現，超額完成可以強化自我效能感，為下一週提供動力。在自學這種無外部監督的情境中，願意投入本身就是稀缺資源。

Those who read twenty-seven hours as an achievement emphasise that the target was twenty hours, actual completion was one hundred and thirty-five percent, and mood was seven, energy eight, and sleep about seven hours — signs of momentum rather than overdraft. Locke & Latham (2002) and goal-setting theory hold that specific, challenging goals raise performance, and exceeding a goal can strengthen self-efficacy and fuel the following week. In self-study without external supervision, willingness to invest is itself a scarce resource.

把超額看成警號的一方則問：超額的部分流向了哪裡？答案是基礎設施與其他學科，而非本倉庫的主題心理學；而且工作坊次數為零、正式文獻為零，顯示超額並非全面推進，而是局部集中。從這個角度看，總時數目標設計本身有缺陷：它獎勵任何時數，不區分目標內容與周邊活動。修訂方法不是降低總目標，而是加上組成目標，例如心理學每週至少三小時，讓「超額」必須在正確的類別中發生。

Those who read the excess as a warning ask where the extra hours went. The answer is infrastructure and other disciplines, not this repository's subject, psychology; and with zero workouts and zero formal literature, the excess is local concentration rather than broad advance. From this angle, the total-hours target is itself flawed: it rewards any hours without distinguishing target content from peripheral activity. The fix is not to lower the total but to add a composition target, such as at least three psychology hours per week, so that exceeding the target must happen in the right category.

### 根本分歧三：現在鎖定子領域，還是等到第一個月結束？

主張現在鎖定的一方認為，工程、數據科學與決策研究的交匯指向判斷與決策（JDM）已經足夠清晰，提早承諾能令閱讀、問卷設計與工具學習全部對齊同一方向，避免在無關主題上分散。Deci & Ryan (2000) 的自我決定理論提示，當人感到自主選擇並認同目標時，內在動機更持久；一個自己選定的方向標籤，可能正是把零散午間閱讀黏合成計劃的東西。

Advocates of locking in now argue that the intersection of engineering, data science, and decision-making already points clearly enough toward judgment and decision making (JDM), and that early commitment aligns reading, survey design, and tool learning in one direction instead of scattering across unrelated topics. Deci & Ryan (2000) and self-determination theory suggest that intrinsic motivation endures when people feel autonomous and identify with their goals; a self-chosen direction label may be exactly what binds scattered lunch readings into a plan.

主張等待的一方則指出，目前心理學內容只觸及了神經解剖學一個主題，樣本太小，不足以判斷自己對 JDM 的興趣是真實的還是僅僅來自既有背景的熟悉感。原文原計劃是等到第一個月結束，這個計劃本身是在資訊更完整時作出的，推翻它需要新證據而非新熱情。折衷做法是把 JDM 設為「暫定假設」：用它來挑選本月的閱讀與問卷主題，同時記錄哪些內容真正引起興趣，到第三十天再以證據裁決。

Advocates of waiting note that psychology content so far covers only one topic, neuroanatomy — too small a sample to judge whether interest in JDM is genuine or merely familiarity from an existing background. The original plan was to wait until the end of Month 1, a plan made when information was fuller; overturning it requires new evidence, not new enthusiasm. A compromise is to treat JDM as a provisional hypothesis: use it to select this month's reading and survey topics while recording which content genuinely engages interest, then decide on evidence at Day 30.

```mermaid
flowchart TD
    A[子領域選擇 Subfield choice] --> B[現在鎖定 Lock in now<br/>方向清晰 / 動機黏合]
    A --> C[等到 Day 30 Wait<br/>樣本更大 / 證據裁決]
    B --> D[風險: 熟悉感誤判為興趣]
    C --> E[風險: 閱讀分散無主線]
    D --> F[折衷: JDM 作暫定假設]
    E --> F
```

## 十個深度問題（Ten Deep Questions）

以下十個深度問題不是測驗，而是把本週紀錄轉化為下週決策的工具；每個深度問題都對應原文中的一個具體數字或事件，並在後面的詳解中逐一回答。

The following ten deep questions are not a test but a tool for turning this week's record into next week's decisions; each deep question corresponds to a concrete number or event in the original and is answered in turn in the detailed solutions below.

1. 深度問題一：二十七小時中只有零點五小時是心理學，這週應該判為成功還是偏離？判準應該是總量、組成，還是系統是否已能產出內容？
   Deep question 1: With only half of twenty-seven hours spent on psychology, should this week count as success or drift? Should the criterion be total volume, composition, or whether the system can now produce content?
2. 深度問題二：PSY Lunch 只觸發五分之一個工作日，失敗原因是動機、能力，還是線索根本不存在？三種診斷對應的修法有何不同？
   Deep question 2: PSY Lunch fired on only one of five weekdays — was the failure one of motivation, ability, or a cue that did not exist? How do the remedies differ across the three diagnoses?
3. 深度問題三：「二十一小時會複利」這個主張如何驗證？需要觀察甚麼指標、觀察多久，才能區分複利與沉沒成本？
   Deep question 3: How can the claim that twenty-one hours will compound be tested? Which indicators, observed for how long, distinguish compounding from sunk cost?
4. 深度問題四：五個排程的訊息集中在數小時內，問題是數量太多、時機太集中，還是訊息內容缺乏優先級？
   Deep question 4: Five schedules bunch their messages within a few hours — is the problem quantity, timing concentration, or lack of priority in message content?
5. 深度問題五：能量八分來自可見成果，這種動機可否轉移到閱讀文獻這類慢回饋活動？需要設計甚麼人工訊號？
   Deep question 5: Energy at eight came from visible deliverables; can that motivation transfer to slow-feedback activities like reading literature, and what artificial signals would that require?
6. 深度問題六：Anki、頁數、論文三個零，哪一個最值得在下週先變成非零？為甚麼？
   Deep question 6: Of the three zeros — Anki cards, pages, and papers — which most deserves to become non-zero first next week, and why?
7. 深度問題七：問卷里程碑（第三十天上線加五份試測回覆）倒推回來，第三週必須完成哪一步，否則進度在數學上已不可能？
   Deep question 7: Working backwards from the survey milestone (live by Day 30 with five pilot responses), which step must Week 3 complete, without which the schedule becomes mathematically impossible?
8. 深度問題八：iStructE 第七節自五月十一日起停滯，這與心理學排程未建立是同一類問題還是不同類？停滯的任務需要甚麼不同的處理？
   Deep question 8: iStructE session 7 has been pending since 11 May — is that the same kind of problem as the unbuilt psychology schedule, or a different kind? What different treatment do stalled tasks need?
9. 深度問題九：心情七分、能量八分、睡眠七小時、工作坊零次，這組健康數據支持「可持續」還是「借來的 momentum」？
   Deep question 9: Mood seven, energy eight, sleep seven hours, zero workouts — does this health profile support sustainability or borrowed momentum?
10. 深度問題十：JDM 方向應該現在鎖定還是等到第三十天？甚麼證據出現時，等待的一方應該認輸，反之亦然？
    Deep question 10: Should the JDM direction be locked in now or deferred to Day 30? What evidence should make the waiting side concede, and vice versa?

## 五個 Deep Dive（Five Deep Dives）

### Deep Dive 1：從零到第一次觸及——啟動摩擦的解剖

心理學內容在第十二天才首次觸及，這個時間點本身就是數據。它說明在排程建立之前，計劃的存在形式是意圖而非環境：知道要讀、想讀，但每天都需要重新決定何時讀、讀甚麼，於是其他有明確線索的活動——週末生物醫學工程、物理視覺化、安裝任務——自然勝出。Wood & Neal (2007) 的習慣研究指出，重複的情境線索能令行為脫離目標的即時控制而自動啟動；在習慣形成之前，行為完全依賴目標與意志，脆弱得多。

Psychology content was first touched on day twelve, and that timing is itself data. It shows that before the schedule existed, the plan existed as intention rather than environment: knowing and wanting to read, but needing to decide afresh each day when and what, so activities with clear cues — weekend biomedical engineering, the physics visualisation, installation tasks — naturally won. Wood & Neal (2007) show that repeated contextual cues let behaviour start automatically, freed from immediate goal control; before a habit forms, behaviour depends entirely on goals and willpower and is far more fragile.

週五的成功因此不應解讀為「終於有動力」，而應解讀為「線索第一次存在」。這個解讀改變了下週的任務性質：要保護的不是動力，而是線索的可靠性——排程準時觸發、訊息確實到達、材料預先對應好主題。原文下週第一優先事項正是驗證這三件事，診斷與處方完全對齊。

Friday's success should therefore not be read as "motivation finally arrived" but as "the cue existed for the first time." That reading changes the nature of next week's task: what needs protecting is not motivation but cue reliability — the schedule firing on time, messages actually arriving, materials mapped to topics in advance. The original's first priority for next week is exactly to verify those three things, so diagnosis and prescription align perfectly.

形式化地說，每日行為可以看成線索存在與否的函數；當線索缺席時，行為機率由意志力決定且波動大，當線索存在時，機率由環境決定且穩定。五分之一的觸發率在這個模型下不是百分之二十的執行力，而是線索覆蓋率的直接量度。

Formally, daily behaviour can be seen as a function of cue presence; when the cue is absent, behaviour probability is set by willpower and fluctuates, and when the cue is present, it is set by the environment and is stable. Under this model, the one-in-five firing rate is not twenty percent execution but a direct measure of cue coverage.

$$
P(\text{read}\mid\text{cue present})\gg P(\text{read}\mid\text{cue absent}),\qquad
\text{cue coverage}=\frac{1}{5}=0.20
$$

### Deep Dive 2：容器重建與逾時——系統韌性的心理學

本週兩次系統故障——容器重建抹除手動複製、長訊息令工作逾時十二分鐘以上——表面是技術問題，深層是關於「把記憶外包給環境」的教訓。人的工作記憶有限，自學系統把進度、材料與排程存放在外部環境中，本質上是延展認知；但外部記憶若不可靠，學習者便要花注意力去擔心與檢查，反而增加負荷。init script 的加入，是把「回復程序」也外包出去，令故障從災難降級為例行公事。

This week's two system failures — a container rebuild wiping manual clones and a long message timing out a job for over twelve minutes — look technical but carry a deeper lesson about outsourcing memory to the environment. Working memory is limited, and a self-study system stores progress, materials, and schedules externally, which is extended cognition in essence; but if external memory is unreliable, the learner spends attention worrying and checking, increasing load instead. Adding the init script outsources the recovery procedure as well, downgrading failure from disaster to routine.

這裡有一個值得記下的原則：自動化系統的設計目標不是永不故障，而是故障後回復成本低且可預測。縮短排程訊息、移除檔案讀取，是降低單次執行複雜度；init script 是降低回復成本。兩者都是在保護同一個稀缺資源——學習者的注意力——免於被系統維護吞噬。判斷任何新自動化是否值得，可以問：它節省的注意力，是否多於它故障時索取的注意力？

A principle worth recording follows: the design goal of an automated system is not never to fail, but to make recovery cheap and predictable when it does. Shortening schedule messages and removing file reads reduces per-run complexity; the init script reduces recovery cost. Both protect the same scarce resource — the learner's attention — from being swallowed by system maintenance. Any new automation can be judged by asking whether the attention it saves exceeds the attention it demands when it fails.

```mermaid
flowchart TD
    A[故障 Failure] --> B{回復程序已外包?}
    B -->|否: 手動複製被抹除| C[高回復成本<br/>注意力被維護吞噬]
    B -->|是: init script| D[低回復成本<br/>例行回復]
    D --> E[注意力回到內容學習]
    C --> F[檢查與擔心增加認知負荷]
```

### Deep Dive 3：零的資訊量——為甚麼記錄「沒有做」很重要

統計檢查中四個零——頁數、論文、Anki、問卷回覆——看似難堪，實則是整份回顧中資訊密度最高的部分。Dunlosky et al. (2013) 評估學習技巧時指出，提取練習與分散練習證據最強，而重讀與劃線效果微弱；Anki 為零意味著證據最強的技巧尚未啟動，這是一個可以立即行動的發現。沒有記錄，零只是一種模糊的內疚感；記錄下來，零變成下週計劃的輸入。

The four zeros in the stats check — pages, papers, Anki cards, survey responses — look embarrassing but carry the highest information density in the review. Dunlosky et al. (2013), evaluating study techniques, found the strongest evidence for retrieval practice and distributed practice, and weak effects for rereading and highlighting; zero Anki cards therefore means the best-supported technique has not started, an immediately actionable finding. Unrecorded, a zero is vague guilt; recorded, it becomes input to next week's plan.

零還揭示了計劃的階段性：問卷回覆為零不是失敗，因為問卷尚未設計，屬於前置步驟未完成；Anki 為零則不同，工具與材料早已存在，屬於執行未啟動。區分「前置未完成」與「執行未啟動」很重要，因為前者的解法是排程里程碑，後者的解法是建立線索。把所有零混為一談，會開錯藥方。

Zeros also reveal stage structure: zero survey responses is not failure, because the survey is not yet designed — a prerequisite step is incomplete; zero Anki cards is different, since tools and materials already exist and execution simply has not started. Distinguishing incomplete prerequisites from unstarted execution matters, because the first calls for milestone scheduling and the second for cue creation. Lumping all zeros together prescribes the wrong medicine.

### Deep Dive 4：午間三十分鐘的數學——分散練習的累積

原文計劃從第三週起心理學每日約零點五小時加週末二至三小時。Cepeda et al. (2006) 的分散練習統合分析顯示，把相同總時數分散到多個時段，長期保留顯著優於集中練習；午間短時段恰好是天然的分散結構。每日三十分鐘看似微小，但在一百八十天計劃的尺度上，它累積為可觀的總量，而且每次觸發都在強化線索與行為的連結。

The original plans roughly half an hour of psychology daily plus two to three hours on weekends from Week 3 onward. Cepeda et al. (2006), in a meta-analysis of distributed practice, showed that spreading the same total time across sessions yields markedly better long-term retention than massing it; short lunch sessions are a natural distributed structure. Thirty minutes a day looks small, but at the scale of a one-hundred-and-eighty-day plan it accumulates into a substantial total, and each firing strengthens the cue–behaviour link.

這裡的關鍵不是時數本身，而是「每日觸及」對身份與習慣的效應：一個每天都讀心理學的人，與一個週末才讀的人，對自己的描述不同，前者的行為更不容易被單日忙碌打斷。Bjork (1994) 所說的「合意困難」也適用於此：午間時段短、材料需要主動提取，這種輕微的不便若設計得當，正是鞏固記憶的條件而非障礙。

The key is not the hours themselves but the effect of daily contact on identity and habit: someone who reads psychology every day describes themselves differently from someone who reads only on weekends, and the former's behaviour is less easily broken by one busy day. What Bjork (1994) calls desirable difficulties also applies here: a short lunch slot requiring active retrieval is, if designed well, a condition for consolidating memory rather than an obstacle.

$$
\text{Weekly PSY}=5\times0.5\text{h}+2.5\text{h}=5.0\text{h},\qquad
\text{share}=\frac{5.0}{20}=25\%
$$

### Deep Dive 5：從神經解剖學到研究方法——內容順序的邏輯

第一次午間閱讀是 PSYC7303 生物心理學主題二神經解剖學（中樞與周邊神經系統、四個腦葉、皮質下核團），下週計劃則轉向 PSYC7301 研究方法第一章（測量入門、自變項與依變項）。這個順序有其邏輯：先建立「大腦如何組織」的地圖，再學習「如何測量心理現象」的工具。地圖提供具體意象，工具提供抽象框架；兩者交替，能避免純抽象帶來的漂浮感，也避免純事實帶來的碎片感。

The first lunch reading was PSYC7303 biological psychology Topic 2, neuroanatomy (central and peripheral nervous systems, four lobes, subcortical nuclei), while next week's plan turns to PSYC7301 research methods Chapter 1 (introduction to measurement, independent and dependent variables). The sequence has a logic: first build a map of how the brain is organised, then learn the tools for measuring psychological phenomena. The map supplies concrete imagery and the tools an abstract frame; alternating them avoids both the floatiness of pure abstraction and the fragmentation of pure fact.

研究方法的測量概念尤其值得在問卷設計之前學好。問卷里程碑在第三十天，而測量層次、信度與效度的基本概念，直接決定問卷題目是否可分析。若先設計問卷後學測量，很可能要推倒重來；先學測量再設計，則每道題目在寫下時就已考慮分析方式。這是本週計劃中一個安靜但正確的排序決策，值得在回顧中明確認可，以免下週被其他事務擠走。

Measurement concepts in research methods especially deserve to be learned before survey design. The survey milestone falls on Day 30, and basic ideas of measurement levels, reliability, and validity directly determine whether survey items are analysable. Designing the survey before learning measurement risks a teardown; learning measurement first means each item is written with its analysis already in mind. This is a quiet but correct sequencing decision in the plan, worth explicitly endorsing in the review so it is not crowded out next week.

```mermaid
flowchart LR
    A[PSYC7303 神經解剖學<br/>大腦組織地圖] --> B[PSYC7301 研究方法<br/>測量 / IV / DV]
    B --> C[問卷設計<br/>題目可分析]
    C --> D[Day 30 里程碑<br/>上線 + 5 份試測]
    B --> E[JASP 安裝<br/>首個 t 檢驗]
    E --> C
```

## 詳解（Detailed Solutions）

### 詳解 1

判準應該是「系統是否已能產出內容」，總量與組成都是輔助指標。理由是本週在計劃中的位置特殊：第二週是建置期，用內容佔比判建置期必然不及格，用總量判又必然及格，兩者都沒有資訊量。真正有資訊量的是週五那次觸發——它證明管線已通。從第三週起，判準應切換為組成：心理學時數是否達到計劃的每週約五小時。判準隨階段切換，本身就是自我調節學習的一部分；用同一把尺量所有階段，會獎勵錯誤行為或懲罰正確投資。

The criterion should be whether the system can now produce content, with total volume and composition as supporting indicators. Week 2 occupies a special position as a construction phase: judging it by content share guarantees failure and judging it by total volume guarantees success, so neither carries information. Friday's firing carries the information, because it proves the pipeline works. From Week 3 onward, the criterion should switch to composition: whether psychology hours reach the planned roughly five per week. Switching criteria by phase is itself part of self-regulated learning; measuring every phase with the same ruler rewards the wrong behaviour or punishes the right investment.

### 詳解 2

診斷是線索不存在，而非動機或能力問題。證據很乾淨：排程週四晚建立，週五立刻觸發並成功送達；若是動機問題，建立排程不會立刻改變行為，若是能力問題，訊息到達後也讀不下去。線索診斷的修法是保護線索可靠性，動機診斷的修法是獎勵與意義，能力診斷的修法是降低難度或補前置知識。開錯藥方的代價是浪費一週去解決不存在的問題，所以回顧中寫明「Reason」欄位非常關鍵，它迫使診斷先於處方。

The diagnosis is a missing cue, not motivation or ability. The evidence is clean: the schedule was created Thursday evening and fired successfully on Friday; if motivation were the problem, creating a schedule would not change behaviour immediately, and if ability were the problem, the delivered message still could not be read. A cue diagnosis calls for protecting cue reliability, a motivation diagnosis for rewards and meaning, and an ability diagnosis for lowering difficulty or filling prerequisites. The wrong prescription wastes a week solving a non-existent problem, which is why the explicit "Reason" fields in the review matter: they force diagnosis before prescription.

### 詳解 3

驗證複利主張需要三個指標：心理學每週時數、每次學習的啟動時間、以及排程觸發成功率。觀察期至少三週，因為單週數據受偶然事件影響太大。若三週內心理學時數穩定在計劃水平、啟動時間接近零、觸發率接近百分之百，則二十一小時確實在複利；若時數仍低或維護時間持續上升，則應承認部分投資是沉沒成本並停止擴建。關鍵是預先寫下判準，避免事後用任何結果合理化原有主張。

Testing the compounding claim requires three indicators: weekly psychology hours, start-up time per session, and schedule firing success rate. The observation window should be at least three weeks, because single-week data are too noisy. If psychology hours hold at the planned level, start-up time approaches zero, and firing rate approaches one hundred percent, the twenty-one hours are indeed compounding; if hours stay low or maintenance time keeps rising, part of the investment should be admitted as sunk cost and expansion stopped. The key is writing the criteria in advance, so no outcome can be rationalised after the fact.

### 詳解 4

問題主要是時機集中與缺乏優先級，而非數量本身。五個排程若分散在一天不同時段、且每則訊息標明「需要行動」還是「僅供知悉」，負荷會小得多。原文指出主排程與四個子排程都在早上六時附近觸發，四小時內五則訊息，這是典型的通知疲勞結構。修法包括合併晨間摘要、把僅供知悉的訊息降級為每日彙總、只讓需要行動的訊息即時推送。數量是表象，注意力被打斷的次數才是成本。

The problem is mainly timing concentration and missing priority, not quantity itself. Five schedules spread across the day, each message labelled "action required" or "for information," would impose far less load. The original notes the master and four sub-schedules all fire near 06:00, five messages within four hours — a classic notification-fatigue structure. Remedies include merging the morning digest, demoting informational messages to a daily summary, and pushing immediately only messages that require action. Quantity is the surface; the number of attention interruptions is the cost.

### 詳解 5

可以轉移，方法是為慢回饋活動設計人工快速訊號，並把訊號與既有系統連接。具體做法包括：每次午間閱讀後寫三行摘要並存入倉庫、把新概念做成提取卡、每週回顧記錄頁數與卡數。這些訊號把「我讀了」變成「我產出了可檢查的東西」，複製了排程觸發帶來的可見性。需要注意的是，訊號應量度理解而非僅僅完成，否則會獎勵快速瀏覽；三行摘要若能用自己的話寫出因果關係，便同時是理解的證據。

Transfer is possible by designing artificial fast signals for slow-feedback activities and connecting them to the existing system. Concrete options include writing a three-line summary into the repository after each lunch reading, turning new concepts into retrieval cards, and recording pages and cards in the weekly review. These signals turn "I read" into "I produced something checkable," replicating the visibility of a schedule firing. The signal should measure understanding rather than mere completion, or it will reward skimming; a three-line summary that states a causal relation in one's own words is simultaneously evidence of comprehension.

### 詳解 6

最值得先變非零的是 Anki 提取練習，因為它的邊際成本最低、證據最強、且能與午間閱讀直接銜接：讀完神經解剖學主題後，把四個腦葉功能與皮質下核團做成卡片，隔天午間先複習再讀新材料。頁數與論文是產出指標，隨閱讀啟動自然變非零；Anki 是過程工具，需要刻意建立。Dunlosky et al. (2013) 的評估支持這個排序：提取練習與分散練習是少數獲得高實用評級的技巧，而午間排程恰好同時提供兩者所需的結構。

Anki retrieval practice most deserves to become non-zero first, because its marginal cost is lowest, its evidence strongest, and it connects directly to lunch reading: after the neuroanatomy topic, turn lobe functions and subcortical nuclei into cards, then review before new material at the next lunch. Pages and papers are output indicators that become non-zero naturally once reading starts; Anki is a process tool that must be deliberately established. Dunlosky et al. (2013) support this ordering: retrieval and distributed practice are among the few techniques rated highly useful, and the lunch schedule supplies the structure both require.

### 詳解 7

倒推第三十天里程碑：問卷上線加五份試測回覆，需要題目設計、平台設定、邀請發送與回覆等待四步。回覆等待不可壓縮，至少預留數天；因此題目草稿最遲應在第四週初完成，第三週必須完成的是測量概念學習加題目主題確定。原文計劃第三週讀研究方法第一章並安裝 JASP，正好對應這兩步。若第三週結束時題目主題仍未定，里程碑在時間上便高度危險，應立即縮小問卷規模而非推遲日期，因為日期是承諾裝置的一部分。

Working backwards from the Day 30 milestone — survey live plus five pilot responses — requires item design, platform setup, invitation sending, and waiting for responses. Waiting cannot be compressed and needs several days reserved; item drafts must therefore exist by early Week 4, and Week 3 must complete measurement concepts plus topic selection. The original plan to read research methods Chapter 1 and install JASP in Week 3 matches those steps exactly. If the topic is still undecided at the end of Week 3, the milestone is in serious temporal danger, and the survey scope should shrink immediately rather than the date slipping, because the date is part of the commitment device.

### 詳解 8

兩者是不同類問題。心理學排程是「尚未建立線索」，建立後立刻運作；iStructE 第七節自五月十一日起停滯近兩個月，線索與材料想必早已存在，停滯更可能來自任務本身的阻力，例如風荷載計算加客戶信函這類複合任務的啟動成本高，或對該方向的優先級已悄悄下降。停滯任務的處理不是再加排程，而是拆小第一步、或誠實地重新評估它是否仍值得做。把停滯任務留在清單上不處理，會持續消耗注意力預算。

They are different kinds of problem. The psychology schedule lacked a cue and worked immediately once built; iStructE session 7 has stalled for nearly two months since 11 May, so cue and materials presumably exist, and the stall more likely comes from resistance within the task itself — a compound task such as wind-load calculation plus a client letter has high start-up cost — or from quietly declining priority for that direction. Stalled tasks need not another schedule but a smaller first step, or an honest reassessment of whether they remain worth doing. Leaving a stalled task on the list untreated continuously drains the attention budget.

### 詳解 9

這組數據大致支持可持續，但有一個明顯缺口。睡眠約七小時接近成人建議下限，心情與能量偏高，顯示本週投入未以透支為代價；但工作坊零次意味著身體活動完全缺席，而能量八分可能部分來自新系統上線的新鮮感，屬於不可重複的來源。判斷可持續性的正確方法是看下週：當新鮮感消退、內容閱讀成為主體時，能量是否維持。若下週能量大幅下跌，應把運動與睡眠視為學習系統的基礎設施，而非可有可無的附屬品。

The profile broadly supports sustainability, with one clear gap. Sleep of about seven hours sits near the lower bound of adult recommendations, and mood and energy are high, suggesting the week's investment was not bought with overdraft; but zero workouts mean physical activity is entirely absent, and energy at eight may partly come from the novelty of a new system, a non-repeatable source. The right sustainability test is next week: whether energy holds when novelty fades and content reading becomes the main activity. If energy drops sharply, exercise and sleep should be treated as infrastructure of the learning system rather than optional extras.

### 詳解 10

裁決證據應預先約定。支持鎖定 JDM 的證據包括：讀研究方法與決策相關材料時主動延伸閱讀、問卷主題自然落在決策情境、連續數週午間閱讀不需外力推動。支持等待的證據包括：對生物心理學或臨床主題出現同等強烈興趣、JDM 材料讀起來只剩熟悉感而無新奇感、問卷設計時發現自己更想研究其他構念。把 JDM 設為暫定假設並記錄這些證據，第三十天的決定便由數據而非當日心情作出；這本身就是把研究方法用在自己身上。

The deciding evidence should be agreed in advance. Evidence for locking in JDM includes voluntarily extending reading on research methods and decision topics, the survey topic naturally landing in a decision context, and several consecutive weeks of lunch reading needing no external push. Evidence for waiting includes equally strong interest in biological or clinical topics, JDM material feeling merely familiar without novelty, and discovering during survey design a stronger wish to study other constructs. Treating JDM as a provisional hypothesis and recording this evidence means the Day 30 decision is made by data rather than that day's mood — itself an application of research methods to oneself.

```mermaid
flowchart TD
    A[Week 3 驗收 Week 3 acceptance test] --> B{PSY 每週約 5 小時?}
    B -->|是 Yes| C[基礎設施兌現<br/>維持系統 / 擴內容]
    B -->|否 No| D[停止擴建<br/>查線索與負荷]
    C --> E[Day 30 里程碑<br/>問卷 + 5 試測]
    D --> E
```

## 結語：從建置週到內容週的交接

這份回顧記錄了一個系統的誕生週：工具就位、排程運作、第一次內容觸及、以及一串誠實的零。它的價值不在於二十七小時這個數字，而在於它把下週的驗收標準寫得足夠清楚——排程每日觸發、JASP 安裝並完成首個 t 檢驗、研究方法第一章讀完。當驗收標準清楚，下一份回顧便能裁決本週的主張：基礎設施究竟複利，還是只是忙碌。心理學自學的進步，很大程度上就是這種自我裁決能力的進步。

This review records the birth week of a system: tools in place, schedules running, first contact with content, and a string of honest zeros. Its value lies not in the number twenty-seven hours but in writing next week's acceptance criteria clearly enough — schedules firing daily, JASP installed with a first t-test completed, research methods Chapter 1 read. When acceptance criteria are clear, the next review can adjudicate this week's claim: whether infrastructure truly compounds or was merely busyness. Progress in self-studying psychology is, to a large extent, progress in exactly this capacity for self-adjudication.

## References（參考文獻）

- Bjork, R. A. (1994). Memory and metamemory considerations in the training of human beings. In J. Metcalfe & A. P. Shimamura (Eds.), *Metacognition: Knowing about knowing* (pp. 185–205). MIT Press.
- Cepeda, N. J., Pashler, H., Vul, E., Wixted, J. T., & Rohrer, D. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin, 132*(3), 354–380.
- Deci, E. L., & Ryan, R. M. (2000). The "what" and "why" of goal pursuits: Human needs and the self-determination of behavior. *Psychological Inquiry, 11*(4), 227–268.
- Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J., & Willingham, D. T. (2013). Improving students' learning with effective learning techniques: Promising directions from cognitive and educational psychology. *Psychological Science in the Public Interest, 14*(1), 4–58.
- Gollwitzer, P. M. (1999). Implementation intentions: Strong effects of simple plans. *American Psychologist, 54*(7), 493–503.
- Hattie, J., & Timperley, H. (2007). The power of feedback. *Review of Educational Research, 77*(1), 81–112.
- Locke, E. A., & Latham, G. P. (2002). Building a practically useful theory of goal setting and task motivation. *American Psychologist, 57*(9), 705–717.
- Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. *Cognitive Science, 12*(2), 257–285.
- Wood, W., & Neal, D. T. (2007). A new look at habits and the habit-goal interface. *Psychological Review, 114*(4), 843–863.
- Zimmerman, B. J. (2002). Becoming a self-regulated learner: An overview. *Theory Into Practice, 41*(2), 64–70.

本章以原文的事實為邊界、以學習科學為透鏡，完成了從建置週紀錄到可裁決主張的轉化；下一份週回顧將以第三週的實際數字，檢驗本章提出的每一個預測。

Bounded by the original's facts and using learning science as its lens, this chapter turns a construction-week record into adjudicable claims; the next weekly review will test each prediction made here against Week 3's actual numbers.
