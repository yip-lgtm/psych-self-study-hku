# Resources — Statistics & Data Tools (Python-Friendly Edition)

## 資源導論：統計與數據工具的選擇邏輯 Introduction: Choosing Statistics and Data Tools

本章整理心理學自學與專題研究所需的統計及數據工具，核心原則是按工作選工具，而不是追逐單一「最強」軟件。原文在二零二六年六月更新，把 Python 提升為與 JASP 並列的主要工具，理由是學習者已具備數據科學 Python 證書的基礎；本章保留這項課程安排，同時提醒所有版本、價格、免費額度與授權條款在使用前必須到官方網站重新核實，因為軟件與平台政策會隨時間改變。

This chapter organises the statistics and data tools needed for self-study and capstone research in psychology, and its central principle is to choose the tool for the job rather than chase a single supposedly strongest package. The source was updated in June 2026 and elevated Python to a co-primary tool alongside JASP because the learner already held a data-science Python certificate; this chapter preserves that curricular decision while warning that every version, price, free tier, and licence term must be rechecked on the official site before use, because software and platform policies change over time.

工具選擇表面上是技術問題，實際上同時牽涉學習曲線、可重現性、統計覆蓋範圍、報告格式與協作成本。初學階段最重要的是理解研究設計、變量類型、假設檢驗與效果量，而不是被安裝、套件衝突或語法錯誤耗盡注意力；到了專題階段，分析必須能被自己在數月後重跑，也必須能讓導師或同儕檢查每一步數據處理，因此腳本與版本控制的重要性會迅速上升。

Tool choice looks like a technical question, but it simultaneously involves the learning curve, reproducibility, statistical coverage, reporting format, and collaboration cost. At the beginning, what matters most is understanding research design, variable types, hypothesis testing, and effect sizes, not exhausting attention on installation, package conflicts, or syntax errors; by the capstone stage, an analysis must be rerunnable by its author months later and inspectable by a supervisor or peer at every data-processing step, so scripts and version control rise sharply in importance.

原文建議不必精通 JASP、R 與 Python 三者，只需選一個主要工具加一個後備工具。這個建議背後有明確的機會成本推理：每多學一套工具，都要付出界面、函數名稱、數據結構與除錯習慣的轉換成本；若三套都只懂皮毛，遇到因素分析、混合模型或缺失數據時反而無一能深入。主工具負責日常分析，後備工具負責補足主工具的弱項，才是可持續的配置。

The source advises that there is no need to master all three of JASP, R, and Python, and that one primary tool plus one backup is enough. Behind that advice is a clear opportunity-cost argument: each additional tool demands conversion costs in interface, function names, data structures, and debugging habits, and knowing all three superficially leaves none deep enough for factor analysis, mixed models, or missing data. A primary tool for everyday analysis and a backup that covers its weaknesses is the sustainable configuration.

本章的閱讀方式是先看雙語對照表建立詞彙，再理解五個心智模型，然後按任務查閱 JASP、R、Python、問卷平台、數據庫、可重現性工具與功效分析的具體清單。所有連結均保留自原文，讀者應把連結視為官方入口而非永久保證；若連結失效，應由機構或軟件的官方首頁重新搜尋，並核對下載來源、系統需求與授權說明，切勿從不明鏡像站下載安裝程式。

Read this chapter by first using the bilingual table to build vocabulary, then understanding the five mental models, and then consulting the concrete lists for JASP, R, Python, survey platforms, data repositories, reproducibility tools, and power analysis by task. All links are preserved from the source and should be treated as official entry points rather than permanent guarantees; if a link breaks, search again from the institution's or software's official homepage and verify the download source, system requirements, and licence statement, never installing from an unknown mirror.

### 雙語對照表 Bilingual Glossary Table

| 中文術語 | English term | 本章用法說明 |
|---|---|---|
| 圖形使用者界面 | graphical user interface (GUI) | 以選單與對話框操作，如 JASP |
| 可重現性 | reproducibility | 他人能用同一數據與程式重得結果 |
| 效應量 | effect size | 差異或關係的大小，如 Cohen's d |
| 統計功效 | statistical power | 真有效應時正確拒絕虛無假設的機率 |
| 顯著水準 | significance level (alpha) | 預先設定的第一型錯誤率上限 |
| 結構方程模型 | structural equation modelling (SEM) | 同時估計測量與結構關係的模型 |
| 驗證性因素分析 | confirmatory factor analysis (CFA) | 檢驗預設因素結構是否符合數據 |
| 探索性因素分析 | exploratory factor analysis (EFA) | 由數據探索潛在因素結構 |
| 混合效應模型 | mixed-effects model | 同時含固定與隨機效應的模型 |
| 內部一致性 | internal consistency | 量表題目彼此一致的程度 |
| 組內相關係數 | intraclass correlation (ICC) | 評分者或重測一致性指標 |
| 預先註冊 | preregistration | 收集數據前公開記錄假設與分析計劃 |
| 數據整理 | data wrangling | 清理、合併與重塑數據的過程 |
| 套件版本鎖定 | dependency pinning | 固定套件版本以便重跑環境 |
| 虛擬環境 | virtual environment | 隔離的 Python 套件環境 |
| 版本控制 | version control | 追蹤檔案修改歷史，如 Git |
| 貝氏統計 | Bayesian statistics | 以後驗分佈表達參數不確定性 |
| 頻率學派統計 | frequentist statistics | 以抽樣分佈與 p 值為核心的推論 |
| 問卷分支邏輯 | survey branching logic | 依答案跳轉不同題目的設計 |
| 開放科學 | open science | 開放數據、程式與研究流程的實踐 |

上表的作用不是裝飾，而是降低閱讀英文軟件文件時的摩擦。心理學統計文件大多以英文撰寫，函數名稱、錯誤訊息與論壇討論亦然；若讀者能把「功效」「效應量」「隨機效應」等概念即時對應到英文術語，搜尋文件與理解輸出表便會快得多。反過來，用中文思考概念定義，再用英文核對軟件輸出，能避免把操作步驟誤當成統計理解。

The table is not decoration; it reduces friction when reading English software documentation. Most psychology statistics documentation is written in English, as are function names, error messages, and forum discussions, so instantly mapping concepts such as power, effect size, and random effects to their English terms makes searching documentation and reading output far faster. Conversely, thinking through definitions in Chinese and checking software output in English prevents mistaking operating steps for statistical understanding.

## 三個主要工具總覽 Overview of the Three Main Tools

原文的哲學可以濃縮為一句話：JASP 負責快速分析與符合美國心理學會格式的輸出，R 負責可重現性與進階統計如結構方程模型和心理測量，Python 負責發揮既有優勢、客製分析與人工智能代理整合。這不是三者高下之分，而是任務分工；同一研究完全可以在探索階段用 JASP 快速檢查，在正式分析階段用 R 或 Python 腳本留下完整審計軌跡。

The source philosophy compresses into one sentence: JASP handles quick analyses and APA-formatted output, R handles reproducibility and advanced statistics such as structural equation modelling and psychometrics, and Python handles existing strengths, custom analysis, and integration with AI agents. This is a division of labour rather than a ranking, and a single study may legitimately use JASP for fast exploration and then an R or Python script for the formal analysis with a complete audit trail.

| 工具 Tool | 原文定位 Source positioning | 官方入口 Official entry | 核實提醒 Verification note |
|---|---|---|---|
| JASP | 學習期主要工具，免費圖形界面 | https://jasp-stats.org | 核實當前版本、系統需求與授權 |
| R | 專題與進階統計，免費且強大 | https://cran.r-project.org | 核實當前版本與鏡像來源 |
| RStudio | R 的整合開發環境 | https://posit.co/download/rstudio-desktop/ | 核實免費版與商業授權分別 |
| Python | 並列主要工具，客製與整合 | 經套件管理器安裝，見下文 | 核實 Python 與各套件版本相容性 |
| G*Power | 功效分析圖形工具 | 經官方學術頁面取得 | 核實當前版本與作業系統支援 |
| OSF | 預先註冊與數據分享 | https://osf.io | 核實帳戶、隱私與分享設定 |

上表中的「免費」只反映原文撰寫時的描述，不構成對未來定價或授權的保證。特別是整合開發環境、問卷平台與招募平台，免費層級、機構授權與商業用途條款經常調整；正式收集數據或提交專題前，應保存當時官方條款頁面的查閱日期，並確認自己的使用情境屬於個人學習、學術研究還是商業用途，因為同一工具在不同用途下可能有不同授權要求。

The word "free" in the table only reflects the source's description at the time of writing and guarantees nothing about future pricing or licensing. Integrated development environments, survey platforms, and recruitment platforms in particular often adjust free tiers, institutional licences, and commercial-use terms; before formally collecting data or submitting a capstone, record the date on which the official terms were checked and confirm whether the use is personal learning, academic research, or commercial, because the same tool may carry different licence requirements for different uses.

```mermaid
flowchart TD
    A[研究任務 Research task] --> B{主要需求 Primary need}
    B -->|快速學習與檢查| C[JASP 圖形界面]
    B -->|進階模型與可重現報告| D[R 與 RStudio]
    B -->|客製流程與自動化整合| E[Python 腳本]
    C --> F[記錄分析決策]
    D --> F
    E --> F
    F --> G[以腳本或設定檔留下審計軌跡]
```

這幅流程圖強調的是決策順序：先定義任務，再選工具，最後無論用哪個工具都要留下可檢查的記錄。許多初學者倒轉次序，先安裝最熱門的軟件，再被軟件能做的分析牽著走，結果研究問題被工具功能改寫。正確次序應由研究問題出發，經變量類型與設計結構，推導出所需模型，最後才問哪個工具能正確、透明地估計該模型。

The flowchart emphasises decision order: define the task first, choose the tool second, and whatever the tool, leave an inspectable record last. Many beginners reverse the order, installing the most popular software first and then letting its available analyses steer the project, so the research question gets rewritten by tool features. The correct order starts from the research question, passes through variable types and design structure to the required model, and only then asks which tool can estimate that model correctly and transparently.


## 五個核心心智模型 Five Core Mental Models

### 心智模型一：工具是模型的外衣，不是模型本身

第一個心智模型是把統計模型與軟件操作分開。同一個獨立樣本 t 檢驗，在 JASP 裡是點選選單，在 R 裡是呼叫函數，在 Python 裡是呼叫 pingouin 或 scipy，但三者背後的虛無假設、抽樣分佈與假設條件完全相同。若學習者只記得按鈕位置，換一個界面便無法分析；若理解模型本身，任何工具的輸出都能逐欄核對，因為他知道每一欄數字在回答甚麼問題。

The first mental model separates the statistical model from software operation. The same independent-samples t test is a menu selection in JASP, a function call in R, and a pingouin or scipy call in Python, yet the null hypothesis, sampling distribution, and assumptions behind all three are identical. A learner who only memorises button locations cannot analyse anything in a new interface, whereas a learner who understands the model can check every column of any tool's output because they know what question each number answers.

這個模型也解釋了為何跨工具核對是強大的除錯方法。當 JASP 與 Python 對同一數據給出不同的 p 值時，差異通常來自預設選項，例如是否假設變異數相等、是否使用 Welch 校正、缺失值如何處理，或單尾與雙尾檢驗的選擇。追蹤差異的過程，恰好迫使學習者把隱藏的預設值變成明確的分析決策，這正是統計素養的核心。

This model also explains why cross-tool checking is a powerful debugging method. When JASP and Python give different p values for the same data, the difference usually comes from defaults such as whether equal variances are assumed, whether the Welch correction is used, how missing values are handled, or whether the test is one- or two-tailed. Tracing the discrepancy forces the learner to turn hidden defaults into explicit analytic decisions, which is the core of statistical literacy.

### 心智模型二：腳本即審計軌跡

第二個心智模型把分析腳本視為審計軌跡。原文指出 R 的優勢在於腳本本身就是審計軌跡，這句話的深意是：每一次刪除異常值、反向計分、合併檔案與篩選個案，都在腳本裡留下一行可讀、可改、可重跑的記錄。相比之下，純圖形界面操作若沒有保存設定檔，數月後連作者本人也無法重建當時的決策順序，錯誤便無從追溯。

The second mental model treats the analysis script as an audit trail. The source notes that R's advantage is that the script itself is the audit trail, and the deeper meaning is that every outlier deletion, reverse scoring, file merge, and case selection leaves a readable, editable, rerunnable line in the script. By contrast, pure GUI work without saved settings cannot be reconstructed even by its author months later, so errors become untraceable.

審計軌跡同時是學術誠信的基礎設施。Simmons (2011) 指出研究者自由度如何能把假陽性率推高至遠超名義水準，而透明的腳本與預先註冊正是限制這種自由度的機制。當分析計劃在看數據前已公開記錄，事後更改便必須被標示為探索性，讀者因此能正確校準證據強度，而不是把事後挑選的結果誤當成事先預測的成功。

An audit trail is also infrastructure for academic integrity. Simmons (2011) showed how researcher degrees of freedom can push the false-positive rate far above its nominal level, and transparent scripts plus preregistration are mechanisms that constrain that freedom. When the analysis plan is publicly recorded before the data are seen, later changes must be labelled exploratory, so readers can calibrate the strength of evidence correctly instead of mistaking post hoc selections for successful predictions.

### 心智模型三：數據管道先於統計檢驗

第三個心智模型提醒學習者，統計檢驗只是整條數據管道的末端。管道前端包括問卷設計、招募、原始數據匯出、變量命名、缺失值編碼、反向題處理與量表計分；任何一環出錯，末端的檢驗再精確也只是精確地分析錯誤的數字。原文把 pandas 與 dplyr 並列為數據整理工具，正是因為整理工作佔了真實分析的大部分時間。

The third mental model reminds learners that the statistical test is only the end of a data pipeline. The front of the pipeline includes questionnaire design, recruitment, raw-data export, variable naming, missing-value coding, reverse-item handling, and scale scoring; an error anywhere upstream means the downstream test precisely analyses the wrong numbers. The source pairs pandas with dplyr as data-wrangling tools precisely because wrangling occupies most of the time in real analysis.

管道思維還要求區分原始數據、處理中數據與分析就緒數據三個層次。原始數據應唯讀保存，永不直接修改；所有清理步驟由腳本從原始數據重新生成處理後檔案；分析只讀取分析就緒檔案。這樣任何錯誤都能修正腳本後整條管道重跑，而不是在試算表裡逐格追查哪一次手改造成了不一致。

Pipeline thinking also requires distinguishing raw data, intermediate data, and analysis-ready data. Raw data should be stored read-only and never edited directly; every cleaning step should regenerate processed files from the raw data by script; analysis should read only the analysis-ready file. Then any error can be fixed in the script and the whole pipeline rerun, instead of hunting cell by cell through a spreadsheet for the manual edit that caused an inconsistency.

```mermaid
flowchart LR
    A[問卷與招募] --> B[原始數據唯讀保存]
    B --> C[腳本清理與計分]
    C --> D[分析就緒數據]
    D --> E[描述統計與假設檢查]
    E --> F[正式模型]
    F --> G[報告與分享]
    C -.錯誤修正後重跑.-> D
```

### 心智模型四：不確定性有多種語言

第四個心智模型是理解不確定性可以用多種語言表達，而工具選擇往往隱含了語言選擇。頻率學派語言用 p 值與信賴區間說話，貝氏語言用後驗分佈與貝氏因子說話，效應量語言則直接描述差異大小。JASP 把貝氏選項內建在界面中，R 的 brms 與 Python 的 pingouin 亦提供貝氏功能，因此學習者可以在同一數據上比較兩種語言給出的結論是否一致。

The fourth mental model is that uncertainty can be expressed in several languages, and tool choice often implies a language choice. The frequentist language speaks in p values and confidence intervals, the Bayesian language in posterior distributions and Bayes factors, and the effect-size language directly describes the magnitude of a difference. JASP builds Bayesian options into its interface, while R's brms and Python's pingouin also provide Bayesian functions, so learners can compare whether the two languages agree on the same data.

語言選擇不是品味問題，而是問題形式問題。若研究問題是「數據在虛無假設下有多意外」，p 值是合適的語言；若問題是「效應大概有多大、方向多確定」，後驗分佈與效應量更直接。Cohen (1988) 倡議在功效分析與結果報告中認真對待效應量大小，正是為了對抗只看顯著與否的二分思維；工具再方便，也不能替研究者決定該問哪個問題。

Language choice is not a matter of taste but of question form. If the question is how surprising the data are under the null hypothesis, the p value is the apt language; if the question is how large the effect probably is and how certain its direction is, posterior distributions and effect sizes speak more directly. Cohen (1988) urged taking effect-size magnitude seriously in power analysis and reporting precisely to counter dichotomous thinking about significance, and no convenient tool can decide for the researcher which question to ask.

### 心智模型五：環境是分析的一部分

第五個心智模型把軟件環境本身視為分析的一部分。同一腳本在不同套件版本下可能給出不同結果，函數預設值可能改變，舊函數可能被棄用；因此原文的可重現性清單包含 renv 鎖定 R 套件版本、pip-tools 鎖定 Python 依賴、虛擬環境隔離與 Git 版本控制。記錄環境不是行政瑣事，而是讓「重跑得到同一結果」這句話有實際內容。

The fifth mental model treats the software environment itself as part of the analysis. The same script can give different results under different package versions, defaults can change, and old functions can be deprecated, which is why the source reproducibility list includes renv for pinning R package versions, pip-tools for pinning Python dependencies, virtual-environment isolation, and Git version control. Recording the environment is not administrative trivia; it gives actual content to the claim that rerunning reproduces the same result.

環境思維也延伸到授權與存取。機構授權的問卷平台畢業後可能無法登入，雲端筆記服務的免費額度可能收縮，招募平台的收費方式可能改變；若專題的數據與腳本只存在某個平台帳戶內，存取中斷便等於研究中斷。把原始數據、腳本與環境記錄保存一份在自己控制的儲存空間，並定期匯出，是成本最低的保險。

Environment thinking extends to licensing and access. An institutionally licensed survey platform may become inaccessible after graduation, a cloud notebook service may shrink its free tier, and a recruitment platform may change its pricing; if a capstone's data and scripts exist only inside one platform account, losing access means losing the research. Keeping the raw data, scripts, and environment records in storage under one's own control, with regular exports, is the cheapest insurance available.

## 工具一：JASP 學習期主要工具 Tool 1: JASP as the Learning-Stage Primary

原文把 JASP 定位為學習期推薦的主要工具，理由是它對心理學學習者最友善：點選操作、符合美國心理學會格式的輸出、內建貝氏選項，而且免費並支援 macOS、Windows 與 Linux，安裝檔約二百兆字節。這些事實均應在使用前到 https://jasp-stats.org 核實當前版本、檔案大小、系統需求與授權條款，因為版本迭代會改變界面位置與模組名稱。

The source positions JASP as the recommended primary tool for the learning stage because it is the friendliest for psychology learners: point-and-click operation, APA-formatted output, built-in Bayesian options, free of charge, and available for macOS, Windows, and Linux with an installer of roughly 200 megabytes. All of these facts should be verified at https://jasp-stats.org before use, including the current version, file size, system requirements, and licence terms, because version updates change interface locations and module names.

JASP 的教學價值在於即時回饋。學習者勾選一個選項，輸出表立刻更新，於是能親眼看到加入共變量、改用 Welch 校正或切換貝氏版本如何改變結論。這種即時性把抽象的統計概念變成可操作的實驗，尤其適合在第一個月建立描述統計、t 檢驗、變異數分析與相關的直覺，而不必同時與語法搏鬥。

JASP's teaching value lies in immediate feedback. Ticking an option updates the output table at once, so learners can see with their own eyes how adding a covariate, switching to the Welch correction, or moving to the Bayesian version changes the conclusion. That immediacy turns abstract statistical concepts into manipulable experiments and suits the first month of building intuition for descriptives, t tests, analysis of variance, and correlation without simultaneously wrestling syntax.

| 分析 Analysis | JASP 模組 Module | 使用時機 When |
|---|---|---|
| 描述統計 | Descriptives | 永遠先做 |
| t 檢驗 | T-Tests | 兩組比較 |
| 變異數分析 | ANOVA | 三組或以上比較 |
| 相關 | Regression → Correlation Matrix | 變量關係 |
| 卡方檢驗 | Frequencies → Contingency Tables | 類別數據 |
| 迴歸 | Regression | 預測 |
| 因素分析 | Factor | 問卷驗證 |
| 信度（Cronbach's α） | Reliability | 量表驗證 |
| 結構方程模型 | SEM（進階模組） | 第五個月後如有需要 |

上表保留原文的第一個月後工作流程對照。閱讀此表時要注意，模組名稱與選單路徑屬於界面事實，會隨版本改變；分析與時機的對應則屬於統計邏輯，較為穩定。若新版界面找不到某模組，應先查官方文件與更新日誌，確認是改名、合併還是需要另外啟用，而不是假設功能已被移除或隨意改用不對應的分析。

The table preserves the source's workflow mapping for month one onward. Module names and menu paths are interface facts that change across versions, whereas the mapping from analysis to occasion is statistical logic and comparatively stable. If a module cannot be found in a new version, check the official documentation and release notes to confirm whether it was renamed, merged, or needs separate activation, rather than assuming the feature was removed or substituting a non-equivalent analysis.

JASP 的限制同樣要清楚。圖形界面擅長標準分析，但客製數據處理、批次重跑、複雜圖形與新方法通常不如腳本靈活；而且若不保存分析設定與數據版本，操作過程難以審計。因此原文把 JASP 放在學習與快速檢查的位置，把專題的正式分析交給 R 或 Python，這個分工不是貶低 JASP，而是讓每個工具做它最擅長的事。

JASP's limits should be equally clear. A GUI excels at standard analyses, but custom data processing, batch reruns, complex graphics, and new methods are usually less flexible than in scripts, and without saved settings and data versions the process is hard to audit. The source therefore places JASP in learning and quick checking and gives the formal capstone analysis to R or Python, a division of labour that does not belittle JASP but lets each tool do what it does best.

```mermaid
flowchart TD
    A[載入分析就緒數據] --> B[Descriptives 描述統計]
    B --> C{變量與設計類型}
    C -->|兩組平均差異| D[T-Tests]
    C -->|多組平均差異| E[ANOVA]
    C -->|連續變量關係| F[Correlation Matrix]
    C -->|類別變量關聯| G[Contingency Tables]
    C -->|量表結構| H[Factor 與 Reliability]
    D --> I[效應量與信賴區間]
    E --> I
    F --> I
    G --> I
    H --> I
```


## 工具二：R 與 RStudio 專題與進階統計 Tool 2: R and RStudio for Capstone and Advanced Statistics

原文把 R 與 RStudio 定位為專題推薦工具，理由是 R 為進階統計與可重現性的業界標準，並可配合 Quarto 或 R Markdown 製作出版質素的報告。R 本體由 https://cran.r-project.org 取得，RStudio Desktop 由 https://posit.co/download/rstudio-desktop/ 取得；安裝前應核實當前版本、作業系統支援，以及免費版本與商業授權之間的分別，避免把機構或商業使用誤放在個人免費條款之下。

The source positions R and RStudio as the recommended capstone tools because R is an industry standard for advanced statistics and reproducibility and pairs with Quarto or R Markdown for publication-quality reports. R itself comes from https://cran.r-project.org and RStudio Desktop from https://posit.co/download/rstudio-desktop/; before installing, verify the current version, operating-system support, and the distinction between the free edition and commercial licensing, so institutional or commercial use is not mistakenly placed under personal free terms.

R 對心理學的價值很大程度來自套件生態。心理測量、結構方程模型、混合模型、效應量與功效分析都有成熟套件，而且許多方法學論文會同時發布 R 套件，使新方法能快速進入研究實踐。Rosseel (2012) 介紹的 lavaan 便是例子：它以簡潔的模型語法估計驗證性因素分析與結構方程模型，成為心理學教學與研究的常用入口。

Much of R's value for psychology comes from its package ecosystem. Psychometrics, structural equation modelling, mixed models, effect sizes, and power analysis all have mature packages, and many methodological papers release an R package alongside the article, so new methods enter research practice quickly. The lavaan package presented by Rosseel (2012) is an example: it estimates confirmatory factor analysis and structural equation models with concise model syntax and has become a common entry point in psychology teaching and research.

```r
install.packages(c(
  "psych",      # psychometrics, factor analysis, reliability
  "lavaan",     # SEM, confirmatory factor analysis
  "lme4",       # mixed-effects models
  "ggplot2",    # publication-quality plots
  "dplyr",      # data wrangling
  "tidyr",      # data tidying
  "broom",      # tidy model output
  "papaja",     # APA-style R Markdown
  "osfr",       # OSF integration
  "effectsize", # effect sizes (Cohen's d, eta-squared, etc.)
  "pwr",        # power analysis
  "corrplot"    # correlation matrices
))
```

上列套件清單完整保留自原文，逐一對應專題常見需求：psych 處理心理測量與信度，lavaan 處理結構方程模型，lme4 處理混合效應模型，ggplot2 繪製出版質素圖形，dplyr 與 tidyr 整理數據，broom 把模型輸出整理成整齊表格，papaja 生成美國心理學會格式文件，osfr 連接開放科學框架，effectsize 計算效應量，pwr 做功效分析，corrplot 呈現相關矩陣。安裝前應核實每個套件的維護狀態、版本相容性與授權。

The package list above is preserved in full from the source and maps onto common capstone needs: psych for psychometrics and reliability, lavaan for structural equation modelling, lme4 for mixed-effects models, ggplot2 for publication-quality plots, dplyr and tidyr for data wrangling, broom for tidying model output, papaja for APA-style documents, osfr for Open Science Framework integration, effectsize for effect sizes, pwr for power analysis, and corrplot for correlation matrices. Before installing, verify each package's maintenance status, version compatibility, and licence.

Bates (2015) 等人開發的 lme4 說明了為何進階設計離不開腳本工具。當數據具有巢套結構，例如學生嵌套在班級、重複測量嵌套在個人，混合效應模型能同時估計固定效應與隨機變異，避免把相關觀測誤當獨立觀測。這類模型的規格選擇、收斂檢查與隨機結構簡化都需要逐行記錄與比較，圖形界面很難提供同等透明度。

The lme4 package by Bates (2015) and colleagues shows why advanced designs need script tools. When data are nested, such as students within classes or repeated measures within persons, mixed-effects models estimate fixed effects and random variation together and avoid treating correlated observations as independent. Specifying such models, checking convergence, and simplifying random structures all require line-by-line recording and comparison that a GUI rarely matches in transparency.

| 任務 Task | 工具 Tool |
|---|---|
| 快速描述統計與基本檢驗 | JASP（較快） |
| 可重現分析腳本 | R（腳本即審計軌跡） |
| 報告用客製圖形 | R（ggplot2） |
| 因素分析與結構方程模型 | R（psych、lavaan） |
| 功效分析 | R（pwr 套件） |
| 貝氏統計 | JASP（內建）或 R（brms） |
| 美國心理學會格式手稿 | R（papaja） |

這張對照表保留原文在 R 與 JASP 之間的取捨。值得注意的是，貝氏統計一行同時列出 JASP 與 R 的 brms，說明工具邊界並非絕對；真正的判準是分析是否需要客製先驗、複雜似然或批次重跑。標準模型在 JASP 中更快，需要完全控制抽樣與診斷時則應轉到腳本，並把先驗設定與診斷結果一併記錄。

The table preserves the source's trade-offs between R and JASP. The Bayesian row listing both JASP and R's brms shows that tool boundaries are not absolute; the real criterion is whether the analysis needs custom priors, a complex likelihood, or batch reruns. Standard models are faster in JASP, while full control over sampling and diagnostics belongs in a script, with prior settings and diagnostic results recorded together.

## 工具三：Python 並列主要工具 Tool 3: Python as Co-Primary Tool

原文把 Python 提升為並列主要工具，理由非常具體：學習者已持有數據科學 Python 證書，這是真實資產，不應為了學 R 而放棄。Python 的適用場景包括客製分析、為問卷招募做網絡擷取、對開放式回答做自然語言處理，以及與人工智能代理整合。這些場景的共同點是分析流程超出標準統計選單，需要把數據取得、處理與建模寫成一條自動化管道。

The source elevates Python to co-primary status for a concrete reason: the learner already holds a data-science Python certificate, which is a real asset that should not be abandoned in order to learn R. Python's use cases include custom analysis, web scraping for survey recruitment, natural language processing of open-ended responses, and integration with AI agents. Their common thread is that the workflow exceeds standard statistics menus and needs data acquisition, processing, and modelling written as one automated pipeline.

```bash
pip install pandas numpy scipy statsmodels pingouin matplotlib seaborn scikit-learn jupyter
```

上述安裝指令保留自原文，但在真實環境中不應直接在系統 Python 上執行。正確做法是先建立虛擬環境或 conda 環境，在其中安裝並鎖定版本，再把依賴清單隨專案保存；否則不同專案的套件版本互相衝突，數月後同一筆記本可能因套件升級而無法重跑。指令中的套件名稱亦應逐一核實當前維護狀態與授權條款。

The installation command above is preserved from the source but should not be run directly against the system Python in a real environment. The correct practice is to create a virtual or conda environment first, install and pin versions inside it, and store the dependency list with the project; otherwise package versions clash across projects and the same notebook may fail to rerun months later after an upgrade. Each package name in the command should also be checked for current maintenance status and licence terms.

| 套件 Package | 用途 Use |
|---|---|
| pandas | 數據整理，讀取 CSV 與 Excel |
| numpy | 數值計算 |
| scipy.stats | t 檢驗、變異數分析、卡方與非參數檢驗 |
| statsmodels | 迴歸、廣義線性模型、時間序列與詳細輸出 |
| pingouin | 心理學專用統計：Cronbach's α、ICC、貝氏 t 檢驗、效應量 |
| matplotlib + seaborn | 視覺化，努力可達出版質素 |
| scikit-learn | 機器學習與聚類，如心理測量子領域 |
| jupyter | 互動式分析筆記本 |
| factor_analyzer | 探索性與驗證性因素分析 |
| semopy | Python 中的結構方程模型，避免轉用 R 時使用 |

這張套件速查表保留原文的全部十項。閱讀時應分清三層：pandas 與 numpy 是數據基礎層，scipy、statsmodels 與 pingouin 是推論層，matplotlib、seaborn 與 jupyter 是呈現與互動層，而 factor_analyzer、semopy 與 scikit-learn 則是專門方法層。Vallat (2018) 介紹的 pingouin 正是為心理學與神經科學使用者把常用檢驗、效應量與信度指標包裝成一致介面，降低跨套件拼湊的成本。

The cheat sheet preserves all ten entries from the source. Read it in three layers: pandas and numpy form the data foundation, scipy, statsmodels, and pingouin form the inference layer, matplotlib, seaborn, and jupyter form the presentation and interaction layer, while factor_analyzer, semopy, and scikit-learn form the specialist-methods layer. The pingouin package presented by Vallat (2018) wraps common tests, effect sizes, and reliability indices in a consistent interface for psychology and neuroscience users, reducing the cost of stitching packages together.

```python
import pandas as pd
import pingouin as pg
import seaborn as sns
import matplotlib.pyplot as plt

# Load data
df = pd.read_csv('capstone/data/processed/analysis-ready.csv')

# Descriptives
print(df.describe())

# Cronbach's alpha
alpha, ci = pg.cronbach_alpha(df[['item1', 'item2', 'item3', 'item4', 'item5']])
print(f"Cronbach's α = {alpha:.3f} (95% CI: {ci[0]:.3f} - {ci[1]:.3f})")

# Correlation matrix with p-values
corr = pg.pairwise_corr(df, columns=['big5_O', 'big5_C', 'decision_style_analytical'])
print(corr)

# T-test
ttest = pg.ttest(df[df['group'] == 'engineer']['risk'],
                 df[df['group'] == 'non_engineer']['risk'])
print(ttest)
```

這段快速入門程式保留自原文，示範由載入分析就緒數據、描述統計、Cronbach's α 信度、相關矩陣到兩組 t 檢驗的最小完整流程。把它用於真實專題前，必須核實 pingouin 當前版本的函數簽名與回傳格式，因為套件升級可能改名欄位或調整預設選項；同時應把隨機種子、套件版本與數據檔案校驗資訊記錄在筆記本開頭，令結果可被重跑核對。

This quick-start code is preserved from the source and demonstrates a minimal complete flow from loading analysis-ready data through descriptives, Cronbach's alpha reliability, and a correlation matrix to a two-group t test. Before using it in a real capstone, verify the current pingouin version's function signatures and return formats, because upgrades can rename fields or change defaults, and record the random seed, package versions, and data-file checksums at the top of the notebook so results can be rerun and checked.

| 任務 Task | 最佳工具 Best tool |
|---|---|
| 快速學習與初步分析 | JASP |
| 可重現專題分析 | R（心理學專用套件較多） |
| 客製分析：自訂演算法、網絡擷取、自然語言處理 | Python |
| 因素分析與結構方程模型（進階） | R（套件較成熟） |
| 效應量與貝氏分析 | JASP 或 Python（pingouin） |
| 數據整理 | Python（pandas）或 R（dplyr），選其一 |
| 出版質素圖形 | R（ggplot2）優於 Python（matplotlib） |
| 與人工智能代理整合 | Python（無可匹敵） |

這張三方對照表保留原文判斷，其中「出版質素圖形 R 優於 Python」應理解為課程經驗判斷而非絕對事實：matplotlib 配合樣式設定同樣能產出高質素圖形，差別在於達到同一效果所需的設定工作量。同樣地，因素分析與結構方程模型推薦 R，是因為 psych 與 lavaan 的成熟度與文獻支援，而非 Python 原則上做不到；選工具時應核實當前套件狀態再下結論。

The three-way table preserves the source's judgements, and the claim that R beats Python for publication-quality plots should be read as curricular experience rather than absolute fact: matplotlib with style configuration can produce equally good figures, and the difference lies in the configuration effort needed. Likewise, recommending R for factor analysis and structural equation modelling reflects the maturity and literature support of psych and lavaan, not any impossibility in Python; verify current package status before concluding.

原文的推薦路徑是漸進式的：第一個月只用 JASP 學習統計概念，第二個月加入 R 做一個分析，第三個月加入 Python 做一個分析，第四個月起按專題需要選定主要工具，專題則用能最快產出出版質素報告的工具。這條路徑的智慧在於把工具學習綁在真實分析任務上，每次只新增一個變量，避免同時面對新概念、新界面與新語法的三重負荷。

The source's recommended path is gradual: month one uses JASP only to learn statistical concepts, month two adds R for one analysis, month three adds Python for one analysis, month four onward selects a primary tool according to capstone needs, and the capstone uses whichever tool produces a publication-quality report fastest. Its wisdom is binding tool learning to real analytic tasks and adding one variable at a time, avoiding the triple load of new concepts, new interface, and new syntax at once.

```mermaid
flowchart LR
    A[第一個月 JASP 學概念] --> B[第二個月 加入 R 做一個分析]
    B --> C[第三個月 加入 Python 做一個分析]
    C --> D[第四個月起 按專題選主工具]
    D --> E[專題 以最快產出出版質素報告為準]
```


## 問卷與招募工具 Survey and Recruitment Tools

問卷工具決定數據在進入統計軟件之前已經具備甚麼質素。分支邏輯、隨機呈現、注意力檢查題、完成時間記錄與匯出格式，都會影響後續清理成本與數據可信度；若平台匯出的欄位名稱混亂或缺失值編碼不一致，分析階段便要花大量時間修補。因此選問卷平台時應先做小型試測，完整走一次由填答到匯出再到 pandas 或 R 讀入的流程。

Survey tools determine the quality data already have before entering statistical software. Branching logic, randomised presentation, attention-check items, completion-time recording, and export format all affect later cleaning cost and data credibility; if a platform exports messy column names or inconsistent missing-value codes, the analysis stage spends hours on repairs. Choosing a survey platform should therefore start with a small pilot that walks the full path from response through export to reading the file into pandas or R.

| 工具 Tool | 免費層級 Free tier（原文描述） | 用途 Use |
|---|---|---|
| Google Forms | 無上限 | 快速試測、簡單設計 |
| Qualtrics | 有限（香港大學校友或有存取權） | 專業研究、分支邏輯 |
| Tally.so | 慷慨的免費層級 | 現代化、流動裝置優先 |
| Prolific | 按受訪者付費 | 專題招募，原文認為優於 MTurk |

上表完整保留原文的四個平台與定位，但免費層級與校友存取權屬於最易變動的事實，必須在使用前逐一核實當前定價、免費額度、機構授權與數據處理條款。原文對專題的建議是：如有 Qualtrics 存取權便用 Qualtrics，否則用 Tally 配合 Prolific 招募。無論選哪個組合，都應先確認倫理審批、知情同意文字、個人資料保存地點與刪除政策符合所屬機構要求。

The table preserves the source's four platforms and their positioning in full, but free tiers and alumni access are among the most changeable facts and must be verified one by one before use, including current pricing, free allowances, institutional licensing, and data-processing terms. The source's capstone advice is to use Qualtrics if access is available and otherwise Tally combined with Prolific recruitment. Whichever combination is chosen, first confirm that ethics approval, informed-consent wording, personal-data storage location, and deletion policy satisfy the home institution's requirements.

招募平台的選擇還牽涉樣本代表性與數據質素的取捨。按受訪者付費的平台能快速取得樣本，但參與者池的組成、重複參與與自動化填答風險都需要檢查；免費便利樣本成本低，卻可能嚴重偏離目標母群。Munafò (2017) 等人提倡的可重現科學清單提醒研究者，樣本來源與排除準則應在預先註冊中寫明，而不是在看到結果後才決定。

Recruitment-platform choice also involves a trade-off between sample representativeness and data quality. Pay-per-respondent platforms deliver samples quickly, but pool composition, repeat participation, and automated responding all need checking; free convenience samples cost little yet may deviate severely from the target population. The reproducible-science checklist advocated by Munafò (2017) and colleagues reminds researchers that sample source and exclusion criteria belong in the preregistration, not in decisions made after seeing results.

## 數據庫與練習數據 Data Repositories and Practice Data

原文列出六個數據庫作為練習與專題文獻的來源。練習數據的價值在於讓學習者在收集自己的數據之前，先用真實規模的數據練習清理、計分與建模，暴露變量命名、缺失模式與分佈形狀等教科書習題不會出現的問題。使用任何二手數據前，必須核實其授權、引用要求、存取資格與倫理限制，有些存檔只開放予合資格研究者申請使用。

The source lists six repositories as sources for practice and capstone literature. Practice data let learners rehearse cleaning, scoring, and modelling at realistic scale before collecting their own data, exposing variable naming, missingness patterns, and distributional shapes that textbook exercises never show. Before using any secondary data, verify its licence, citation requirements, access eligibility, and ethical restrictions, because some archives open only to qualified researchers by application.

| 數據庫 Repository | 內容 Content |
|---|---|
| OSF | https://osf.io — 數據集與預先註冊 |
| Kaggle | https://kaggle.com/datasets — 搜尋 psychology、mental health、personality |
| ICPSR | https://icpsr.umich.edu — 主要社會科學存檔 |
| UK Data Service | https://ukdataservice.ac.uk — 英國縱貫研究 |
| AddHealth | https://addhealth.cpc.unc.edu — 美國青少年健康 |
| MIDUS | https://midus.wisc.edu — 美國中年期研究 |

上表保留原文全部連結與說明。六個來源的性質差異很大：OSF 是研究者主動分享的平台，Kaggle 是競賽與公開數據集匯聚地，ICPSR 與 UK Data Service 是經過存檔治理的社會科學資料館，AddHealth 與 MIDUS 則是具代表性的縱貫世代研究。引用時應按每個數據庫的官方指引標示數據來源與版本，並記錄下載日期，因為數據集會修訂與更新。

The table preserves all of the source's links and descriptions. The six sources differ greatly in nature: OSF is a platform where researchers actively share, Kaggle aggregates competitions and public datasets, ICPSR and the UK Data Service are governed social-science archives, and AddHealth and MIDUS are representative longitudinal cohort studies. Cite each repository according to its official guidance, naming the data source and version, and record the download date because datasets are revised and updated.

## 可重現性工具棧 Reproducibility Stack

原文把可重現性工具棧放在第五個月後，包含 RStudio Projects 以一個專案對應一個分析、Python virtualenv 或 conda 做環境隔離、Git 做分析腳本版本控制、OSF 預先註冊專題假設、Quarto 以 R 與 Python 製作可重現報告、renv 鎖定 R 套件版本，以及 pip-tools 鎖定 Python 依賴。這套組合的共同目標是讓分析的每一步都能被重跑、被檢查、被追溯到某個確切版本。

The source places the reproducibility stack at month five onward: RStudio Projects with one project per analysis, Python virtualenv or conda for environment isolation, Git for version control of analysis scripts, OSF for preregistering capstone hypotheses, Quarto for reproducible reports in R and Python, renv for pinning R package versions, and pip-tools for pinning Python dependencies. Their shared goal is that every step of an analysis can be rerun, inspected, and traced to an exact version.

可重現性不是單一工具，而是一條鏈：預先註冊固定假設與分析計劃，Git 固定腳本歷史，renv 與 pip-tools 固定套件版本，Quarto 把程式與文字編織成同一份報告，OSF 保存公開記錄。鏈上任何一環缺失，重現便要靠記憶補洞。學習者不必第一天便全套上齊，但應按原文次序逐步加入，並在專題正式收集數據前完成整條鏈的演練。

Reproducibility is not a single tool but a chain: preregistration fixes hypotheses and the analysis plan, Git fixes script history, renv and pip-tools fix package versions, Quarto weaves code and prose into one report, and OSF preserves the public record. If any link is missing, reproduction depends on memory to fill the gap. Learners need not install the whole chain on day one, but should add links in the source's order and rehearse the complete chain before formally collecting capstone data.

```mermaid
flowchart TD
    A[OSF 預先註冊假設] --> B[收集數據 原始檔唯讀]
    B --> C[Git 版本控制腳本]
    C --> D[renv 與 pip-tools 鎖定版本]
    D --> E[Quarto 編織程式與報告]
    E --> F[分享數據 程式與報告]
    F -.他人重跑核對.-> C
```

## 功效分析與樣本量 Power Analysis and Sample Size

原文要求在專題前做功效分析以證明樣本量合理，可用工具包括免費圖形工具 G*Power（Windows 與 Mac，心理學最常用）、R 的 pwr 套件作腳本化功效分析，以及 Python 的 statsmodels.stats.power 作程式化計算。三者的數學核心相同，差別在於操作方式與能否納入自動化流程；無論用哪個，都應保存輸入參數與輸出截圖或腳本，令樣本量決定可被審查。

The source requires a power analysis before the capstone to justify sample size, using G*Power, a free GUI tool for Windows and Mac and the most common in psychology, the R pwr package for scripted power analysis, or Python's statsmodels.stats.power for programmatic calculation. Their mathematical core is identical and they differ in operation and automatability; whichever is used, save the input parameters with an output screenshot or script so the sample-size decision can be audited.

Faul (2007) 等人開發的 G*Power 之所以成為心理學標準工具，是因為它把多種檢驗的功效計算包裝成可核查的圖形介面，並要求使用者明確輸入效應量、顯著水準、功效與檢驗方向。這些輸入正是功效分析的全部假設；任何一項輸入若只是沿用慣例而非來自先導研究或文獻，算出的樣本量便只是慣例的算術結果，而不是證據支持的設計決定。

G*Power, developed by Faul (2007) and colleagues, became a standard psychology tool because it packages power calculations for many tests into an auditable graphical interface and forces explicit input of effect size, significance level, power, and test direction. Those inputs are the entire assumptions of a power analysis; if any input merely follows convention rather than pilot work or literature, the computed sample size is arithmetic applied to convention, not an evidence-supported design decision.

原文給出的標準目標是：效應量取 Cohen's d 等於零點五（中等）或 f 平方等於零點一五（中等），顯著水準取零點零五，功效取零點八零；在此設定下，五個預測變量的多元迴歸需要樣本量至少九十二，兩組 t 檢驗每組至少六十四，偵測相關係數零點三零需要至少八十四。這些數字應在專題中以自己的效應量依據重新計算，而不是直接抄用，因為真實效應若小於中等，所需樣本會大幅上升。

The source's standard targets are an effect size of Cohen's d equal to 0.5 (medium) or f-squared equal to 0.15 (medium), a significance level of 0.05, and power of 0.80; under those settings, multiple regression with five predictors needs a sample of at least 92, a two-group t test needs at least 64 per group, and detecting a correlation of 0.30 needs at least 84. These numbers should be recomputed in the capstone from one's own effect-size justification rather than copied, because if the true effect is smaller than medium, the required sample rises sharply.

$$d = \frac{\bar{X}_1 - \bar{X}_2}{s_p}$$

上式是 Cohen's d 的定義：兩組平均差除以合併標準差。它把原始分數的差異轉換成標準差單位，令不同量表的研究可以比較效應大小。報告 d 時必須同時說明合併標準差的計算方式與樣本量，因為小樣本下 d 會向上偏誤，文獻中常用校正版本；工具輸出欄位名稱若只寫 d，使用者應查文件確認其確切定義。

The equation defines Cohen's d as the difference between two group means divided by the pooled standard deviation. It converts a raw-score difference into standard-deviation units so studies using different scales can compare effect magnitudes. Reporting d requires stating how the pooled standard deviation was computed and the sample size, because d is upwardly biased in small samples and corrected versions are common in the literature; if a tool's output field merely says d, check the documentation for its exact definition.

$$\alpha = \frac{k}{k-1}\left(1 - \frac{\sum_{i=1}^{k}\sigma_i^2}{\sigma_T^2}\right)$$

上式是 Cronbach (1951) 提出的係數 α 公式，其中 k 為題目數，分子為各題變異數之和，分母為總分變異數。它量度量表題目的內部一致性，但高 α 不證明量表是單維的，題目很多時 α 也會自然升高。因此原文把信度分析與因素分析並列在 JASP 工作流程中，正是要求兩者互相印證，而不是用單一 α 值宣稱量表有效。

The equation is the coefficient alpha formula proposed by Cronbach (1951), where k is the number of items, the numerator sums item variances, and the denominator is the total-score variance. It measures internal consistency, but a high alpha does not prove unidimensionality, and alpha rises naturally with many items. The source therefore places reliability analysis alongside factor analysis in the JASP workflow, requiring the two to corroborate each other rather than declaring a scale valid from a single alpha value.

$$1 - \beta = P(\text{reject } H_0 \mid H_1 \text{ true},\, d,\, \alpha,\, n)$$

上式把功效寫成條件機率：在備擇假設為真、給定效應量、顯著水準與樣本量時，正確拒絕虛無假設的機率。它清楚顯示功效不是軟件的屬性，而是設計參數的函數；改變任何一項輸入，功效便隨之改變。功效分析的誠實之處，在於把這四個量之間的取捨公開寫出來，讓讀者判斷樣本量是否與宣稱的效應相稱。

The equation writes power as a conditional probability: given that the alternative hypothesis is true and given the effect size, significance level, and sample size, the probability of correctly rejecting the null hypothesis. It shows clearly that power is not a property of software but a function of design parameters; change any input and power changes with it. The honesty of power analysis lies in writing the trade-off among these four quantities in public so readers can judge whether the sample size matches the claimed effect.

$$\eta^2 = \frac{SS_{\text{between}}}{SS_{\text{total}}}$$

上式是變異數分析中 eta 平方的定義：組間平方和佔總平方和的比例。它與 Cohen's d 同屬效應量家族，但單位是變異解釋比例而非標準差。原文提到 R 的 effectsize 套件可計算 Cohen's d 與 eta 平方等指標，學習者應注意不同效應量指標之間有換算關係但並非等同，報告時須寫明所用指標名稱與計算工具版本。

The equation defines eta-squared in analysis of variance as the proportion of total sum of squares attributable to between-group differences. It belongs to the same effect-size family as Cohen's d but its unit is proportion of variance explained rather than standard deviations. The source notes that R's effectsize package computes indices such as Cohen's d and eta-squared, and learners should note that effect-size indices are convertible but not identical, so reports must name the index used and the tool version.

$$Y_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \cdots + \beta_p X_{pi} + \varepsilon_i$$

上式是多元迴歸的一般形式，也是理解多數進階模型的起點：t 檢驗與變異數分析都可寫成迴歸的特例，混合模型在誤差結構上加以擴展，結構方程模型則同時處理測量與結構部分。當學習者在 JASP、R 與 Python 之間轉換時，若能把每個選單或函數對應回這條方程式的哪一部分，工具差異便縮小為語法差異，統計理解則保持完整。

The equation is the general form of multiple regression and the starting point for most advanced models: t tests and analysis of variance can be written as special cases, mixed models extend the error structure, and structural equation models handle measurement and structural parts together. When learners move among JASP, R, and Python, mapping each menu or function back to a part of this equation shrinks tool differences to syntax differences while statistical understanding stays intact.

```mermaid
flowchart TD
    A[效應量依據 文獻或先導研究] --> B[設定顯著水準與目標功效]
    B --> C[G*Power 或 pwr 或 statsmodels 計算]
    C --> D[得出所需樣本量]
    D --> E{招募可行嗎}
    E -->|可行| F[寫入預先註冊]
    E -->|不可行| G[修訂設計或效應量依據]
    G --> A
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：圖形界面學習對腳本優先學習

支持圖形界面優先的最強論證是認知負荷：初學者同時面對新統計概念、新研究設計詞彙與新軟件時，點選界面把操作負荷降至最低，讓注意力集中在概念本身。JASP 的即時輸出更提供快速回饋，學習者能以試誤方式建立直覺；若第一天便要求寫腳本，語法錯誤與套件安裝問題會把許多人擋在統計門外，造成不必要的流失。

The strongest argument for GUI-first learning is cognitive load: when beginners simultaneously face new statistical concepts, new design vocabulary, and new software, a point-and-click interface minimises operational load and concentrates attention on the concepts themselves. JASP's immediate output adds fast feedback so learners build intuition by trial and error; requiring scripts on day one lets syntax errors and package installation problems bar many people from statistics altogether, causing unnecessary attrition.

支持腳本優先的最強論證是習慣形成與可審計性：分析決策若從第一天便寫成腳本，學習者自然養成記錄每一步的習慣，日後不必痛苦地轉換工作方式。腳本還迫使使用者把預設選項寫明，減少「軟件自動算的」這類黑箱依賴；圖形界面學得越久，轉到腳本時的沉沒成本越大，反而可能永遠停留在不可審計的操作模式。

The strongest argument for script-first learning is habit formation and auditability: if analytic decisions are written as scripts from day one, learners naturally acquire the habit of recording every step and never face a painful workflow conversion later. Scripts also force defaults to be stated explicitly, reducing black-box dependence on whatever the software computed automatically; the longer GUI habits run, the larger the sunk cost of switching, and the learner may remain forever in an unauditable mode of work.

原文的折衷是時序安排而非二選一：第一個月用 JASP 學概念，第二、三個月分別加入 R 與 Python 的真實分析，專題再以腳本為正式記錄。這個安排承認兩邊論證都成立，只是適用階段不同；關鍵是轉換必須真的發生，而不是無限期停留在舒適的界面裡。判斷自己是否已完成轉換的標準很簡單：能否在不開圖形界面的情況下，由原始數據重跑出專題的全部數字。

The source's compromise is sequencing rather than choosing a side: JASP for concepts in month one, real analyses in R and Python in months two and three, and scripts as the formal record for the capstone. This arrangement concedes that both arguments hold at different stages; the key is that the transition must actually happen rather than comfort in the interface extending indefinitely. The test of whether the transition is complete is simple: can the capstone's every number be rerun from raw data without opening a GUI?

### 根本分歧二：R 對 Python 誰應成為心理學的主要語言

支持 R 的最強論證是領域生態：心理測量、結構方程模型、混合模型與美國心理學會格式報告都有成熟且被文獻廣泛使用的套件，如 psych、lavaan、lme4 與 papaja。當方法學期刊發表新方法時，R 套件往往同步推出，使 R 使用者能最快採用並在論文中引用標準實作；與心理學同儕協作時，共同語言也降低溝通成本。

The strongest argument for R is domain ecosystem: psychometrics, structural equation modelling, mixed models, and APA-format reporting all have mature packages widely used in the literature, such as psych, lavaan, lme4, and papaja. When methodological journals publish new methods, an R package often appears simultaneously, so R users adopt fastest and cite the standard implementation; collaborating with psychology peers, a shared language also lowers communication cost.

支持 Python 的最強論證是既有資本與跨界整合：學習者已有數據科學 Python 證書，pandas、pingouin 與 scikit-learn 能覆蓋整理、常用檢驗與機器學習，而網絡擷取、自然語言處理與人工智能代理整合更是 Python 的主場。當研究流程包含自動化收集、文本分析或部署應用時，Python 把統計嵌入更大系統的能力無可替代，原文因此稱其整合能力無可匹敵。

The strongest argument for Python is existing capital and cross-domain integration: the learner already holds a data-science Python certificate, pandas, pingouin, and scikit-learn cover wrangling, common tests, and machine learning, while web scraping, natural language processing, and AI-agent integration are Python's home ground. When a workflow includes automated collection, text analysis, or deploying an application, Python's ability to embed statistics in a larger system is irreplaceable, which is why the source calls its integration ability unmatched.

原文的結論是兩者並列而非淘汰：Python 為並列主要工具，R 為專題與進階模型的推薦，數據整理則在 pandas 與 dplyr 之間選其一。這個結論的條件是學習者已有 Python 基礎；對零編程基礎的心理學學生，次序可能相反。語言之爭的正確問法不是哪個語言普遍較好，而是哪個語言能以最低總成本完成手上的研究並與協作者銜接。

The source concludes with coexistence rather than elimination: Python as co-primary tool, R recommended for the capstone and advanced models, and a choice of one between pandas and dplyr for wrangling. That conclusion is conditional on the learner's existing Python foundation; for a psychology student with no programming background the order might reverse. The right form of the language question is not which language is generally better, but which completes the research at hand at the lowest total cost and connects with collaborators.

### 根本分歧三：頻率學派預設對貝氏預設

支持頻率學派預設的最強論證是文獻可比性與教學傳統：心理學絕大多數已發表研究以 p 值、信賴區間與效應量報告，新研究沿用同一語言便能直接與先前文獻對照，審稿人與讀者也熟悉其詮釋。功效分析的標準流程如 G*Power 亦以顯著水準與功效為核心，整個設計到報告的鏈條在頻率學派框架內最為完整成熟。

The strongest argument for a frequentist default is literature comparability and teaching tradition: the great majority of published psychology reports p values, confidence intervals, and effect sizes, so new studies using the same language compare directly with prior literature and reviewers and readers know the interpretation. Standard power-analysis workflows such as G*Power also centre on significance level and power, making the whole design-to-report chain most complete and mature inside the frequentist framework.

支持貝氏預設的最強論證是問題對齊與證據量化：研究者真正想問的通常是效應有多大、方向多確定、數據支持虛無假設還是備擇假設，而後驗分佈與貝氏因子直接回答這些問題，還能把證據不足與支持虛無區分開來。JASP 把貝氏選項與頻率學派選項並排呈現，pingouin 與 brms 亦提供貝氏功能，使這種語言不再是專家專利。

The strongest argument for a Bayesian default is question alignment and evidence quantification: researchers usually want to know how large an effect is, how certain its direction is, and whether the data support the null or the alternative, and posterior distributions and Bayes factors answer those questions directly while distinguishing insufficient evidence from evidence for the null. JASP places Bayesian options beside frequentist ones, and pingouin and brms also provide Bayesian functions, so the language is no longer an expert monopoly.

原文不裁決這場分歧，而是把兩種語言都放進工具箱：JASP 內建貝氏選項，R 以 brms、Python 以 pingouin 提供貝氏分析，效應量則在所有工具中都被要求報告。成熟的做法是在預先註冊中寫明主要推論語言與判準，結果部分可並列另一種語言作敏感度檢查；最忌諱的是看完兩種結果後只挑顯著或好看的一個報告，那正是研究者自由度的典型濫用。

The source does not adjudicate this disagreement but puts both languages in the toolbox: JASP builds in Bayesian options, R provides brms, Python provides pingouin, and effect sizes are required in every tool. Mature practice states the primary inferential language and criterion in the preregistration and may report the other language as a sensitivity check; the practice to avoid is inspecting both results and reporting only the significant or flattering one, which is the classic abuse of researcher degrees of freedom.

## 十個深度問題 Ten Deep Questions

以下十個深度問題用來檢驗讀者是否真正理解本章，而不是只記得工具名稱。每題都要求把工具選擇連回研究設計、假設條件或可重現性，答案在後文的編號詳解中逐一給出。建議先自行作答並寫下理由，再對照詳解檢查自己的推理在哪一步與標準答案分岔，因為分岔點正是需要補強的概念位置。

The ten deep questions below test whether readers genuinely understand this chapter rather than merely remembering tool names. Each question requires connecting tool choice back to research design, assumptions, or reproducibility, and answers are given one by one in the numbered explanations later. Attempt each question and write down the reasoning before comparing with the explanation, because the point where one's reasoning diverges from the standard answer is exactly the concept that needs strengthening.

1. **為何同一數據在 JASP 與 Python 的 t 檢驗可能給出不同 p 值，應如何追蹤差異來源？**
2. **圖形界面分析在甚麼條件下仍可被視為可審計，缺少甚麼便不可審計？**
3. **為何原始數據必須唯讀保存，清理步驟必須由腳本重跑而非手改試算表？**
4. **Cronbach's α 很高是否足以宣稱量表有效，還需要甚麼證據互相印證？**
5. **功效分析的四個輸入量如何互相牽制，為何抄用中等效應量可能誤導樣本量決定？**
6. **巢套數據為何需要混合效應模型，把相關觀測當獨立觀測會造成甚麼後果？**
7. **選問卷平台時為何要先做由填答到匯出再到讀入的完整試測？**
8. **renv、pip-tools、虛擬環境與 Git 各自固定了可重現性鏈條的哪一環？**
9. **貝氏因子與 p 值回答的問題有何不同，何時應並列報告兩者？**
10. **已有 Python 證書的學習者與零編程基礎者，工具學習次序為何應有所不同？**

這十題的共同結構是要求讀者說明機制而非背誦結論。例如第一題的完整答案不是某個選項名稱，而是提出可檢驗的差異來源清單並逐一排除；第五題的完整答案不是某個樣本數字，而是說明效應量依據如何決定整個設計的誠實程度。能以機制回答這些問題的人，換任何工具都能維持分析質素。

The common structure of these ten questions is demanding mechanisms rather than recited conclusions. A complete answer to the first question is not an option name but a testable list of discrepancy sources eliminated one by one; a complete answer to the fifth is not a sample number but an account of how the effect-size justification determines the honesty of the whole design. Someone who can answer these questions mechanistically maintains analysis quality in any tool.

```mermaid
mindmap
  root((統計工具選擇))
    學習階段
      JASP 快速回饋
      概念先於語法
    專題階段
      R 進階模型
      Python 客製整合
      腳本審計軌跡
    數據管道
      問卷與招募
      原始數據唯讀
      清理腳本重跑
    推論語言
      p 值與信賴區間
      貝氏後驗與因子
      效應量必報
    可重現性
      預先註冊
      版本鎖定
      Quarto 報告
```


## 五個 Deep Dive Five Deep Dives

### Deep Dive 一：預設值是隱藏的分析決策

每個工具都帶著一整套預設值：t 檢驗是否假設變異數相等、缺失值是逐列刪除還是逐對刪除、相關係數用 Pearson 還是 Spearman、迴歸的類別變量如何編碼。預設值的危險不在於它們錯誤，而在於它們不可見；使用者以為自己只做了一個分析，實際上軟件替他做了十個決定。跨工具核對之所以有教育價值，正是因為不同工具的預設值不同，差異會把隱藏決定逼到表面。

Every tool carries a full set of defaults: whether the t test assumes equal variances, whether missing values are deleted listwise or pairwise, whether correlation uses Pearson or Spearman, and how categorical variables are coded in regression. The danger of defaults is not that they are wrong but that they are invisible; users believe they ran one analysis while the software made ten decisions for them. Cross-tool checking has educational value precisely because different tools default differently, and discrepancies force hidden decisions to the surface.

對治預設值的方法是把每個關鍵選項寫進分析記錄，無論記錄形式是腳本註解、JASP 設定檔還是預先註冊條文。特別要記錄的是那些會改變結論方向或顯著性的選項，例如單尾或雙尾、異常值處理規則、共變量納入與否。記錄的目的不是官僚，而是讓未來的自己與任何審查者能區分哪些結果是設計的產物，哪些是預設值的產物。

The remedy for defaults is writing every key option into the analysis record, whether that record is a script comment, a JASP settings file, or a preregistration clause. Options that can change the direction or significance of a conclusion deserve special recording, such as one- versus two-tailed testing, outlier rules, and covariate inclusion. The purpose is not bureaucracy but letting one's future self and any reviewer distinguish which results are products of design and which are products of defaults.

### Deep Dive 二：從描述統計到模型的檢查順序

原文在 JASP 工作流程中把描述統計放在永遠先做的位置，這不是禮儀而是診斷順序。平均數與標準差先暴露編碼錯誤與極端值，分佈圖形顯示偏態與天花板效應，缺失比例提示數據收集是否出問題，量表信度檢查計分是否正確。跳過這一步直接跑模型，等於在未檢查地基的情況下蓋樓，模型輸出再漂亮也建基於未核實的輸入。

The source places descriptive statistics in the always-first position of the JASP workflow, and that is diagnostic order rather than ceremony. Means and standard deviations first expose coding errors and extremes, distribution plots show skew and ceiling effects, missingness proportions hint at collection problems, and scale reliability checks whether scoring is correct. Skipping this step and running the model directly builds on an uninspected foundation, and however pretty the model output, it rests on unverified input.

檢查順序還應包含假設檢查與敏感度分析。常態性、變異數同質性、線性與影響點檢查決定標準模型是否適用；若假設不成立，應轉用穩健或非參數方法，並在報告中說明轉換理由。敏感度分析則問結論在合理替代選擇下是否站得住，例如保留與刪除異常值兩種做法結論是否一致；站得住的結論才值得寫進專題討論。

The checking order should also include assumption checks and sensitivity analysis. Normality, homogeneity of variance, linearity, and influence checks decide whether the standard model applies; if assumptions fail, switch to robust or nonparametric methods and state the reason in the report. Sensitivity analysis asks whether the conclusion survives reasonable alternative choices, such as retaining versus deleting outliers; only conclusions that survive belong in the capstone discussion.

### Deep Dive 三：量表驗證需要信度與結構雙證據

問卷驗證在原文工作流程中同時出現因素分析與信度分析，兩者回答不同問題。信度問題目彼此是否一致，因素分析問題目背後的潛在結構是甚麼；一個量表可以內部一致卻量度了錯誤的構念，也可以結構正確但題目太少導致信度偏低。Cronbach (1951) 的 α 只是信度家族的一員，現代報告常同時給出其他信度指標並交代題目數與樣本特性。

Questionnaire validation in the source workflow includes both factor analysis and reliability analysis because they answer different questions. Reliability asks whether items agree with each other, while factor analysis asks what latent structure lies behind the items; a scale can be internally consistent yet measure the wrong construct, or have the correct structure with too few items for adequate reliability. The alpha of Cronbach (1951) is only one member of the reliability family, and modern reports often give additional reliability indices together with item counts and sample characteristics.

實作上，JASP 的 Factor 與 Reliability 模組適合快速檢查，R 的 psych 與 lavaan 適合正式的探索性與驗證性因素分析，Python 的 factor_analyzer 與 pingouin 則讓 Python 使用者不必轉換工具。無論用哪個，都應報告因素提取與旋轉方法、模型適配指標、題目載荷與刪除題目的理由；只報告一個 α 值便宣稱量表有效，是心理測量報告中最常見的過度宣稱之一。

In practice, JASP's Factor and Reliability modules suit quick checks, R's psych and lavaan suit formal exploratory and confirmatory factor analysis, and Python's factor_analyzer and pingouin let Python users avoid switching tools. Whichever is used, report the extraction and rotation methods, model fit indices, item loadings, and reasons for deleting items; declaring a scale valid from a single alpha value is one of the most common overclaims in psychometric reporting.

### Deep Dive 四：文本與開放式回答的 Python 管道

原文把自然語言處理列為 Python 的專長場景，因為開放式回答的分析本質上是一條數據管道：匯出文本、清理編碼、分詞、建立詞彙特徵、與量表分數合併、最後才進入統計模型。scikit-learn 提供聚類與分類工具，pandas 負責把文本特徵與問卷變量對齊，這些步驟在圖形界面中幾乎無法完成，在 Python 中卻是自然延伸。

The source lists natural language processing as a Python speciality because analysing open-ended responses is fundamentally a data pipeline: exporting text, cleaning encoding, tokenising, building lexical features, merging with scale scores, and only then entering a statistical model. Scikit-learn provides clustering and classification tools and pandas aligns text features with questionnaire variables, steps that are nearly impossible in a GUI but a natural extension in Python.

文本管道的倫理與效度要求不亞於技術要求。開放式回答可能包含可識別個人資料，分享數據前必須去識別化；自動分類的準確度必須以人工編碼子樣本核對，並報告一致性；詞彙特徵的詮釋必須回到心理學構念，而不是把演算法分出的群組直接命名為心理類型。工具能加速處理，但不能替研究者承擔詮釋責任。

The ethical and validity demands of a text pipeline match its technical demands. Open-ended responses may contain identifiable personal information and must be de-identified before data sharing; automated classification accuracy must be checked against a human-coded subsample with agreement reported; and lexical features must be interpreted back through psychological constructs rather than naming algorithmic clusters as psychological types. Tools accelerate processing but cannot assume the researcher's interpretive responsibility.

### Deep Dive 五：報告是分析的一部分而非事後包裝

原文推薦 papaja 生成美國心理學會格式手稿、Quarto 製作可重現報告、JASP 提供符合格式的輸出，三者指向同一原則：報告應由分析直接生成，而不是把數字手抄進文件。手抄是錯誤的溫床，數字在修改模型後忘記更新、表格欄位對調、小數位不一致，都是手抄流程的典型事故；由程式生成的報告則保證文字中的數字與分析輸出永遠同步。

The source recommends papaja for APA-format manuscripts, Quarto for reproducible reports, and JASP for formatted output, all pointing to one principle: reports should be generated directly from the analysis rather than numbers being hand-copied into documents. Hand-copying breeds errors such as numbers not updated after model changes, transposed table columns, and inconsistent decimal places, whereas program-generated reports guarantee that numbers in the text always match the analysis output.

報告自動化還改變了寫作次序。研究者先把分析管道寫通，再把結果段落寫成引用程式輸出的模板，最後專注於詮釋與討論的文字質素。這種次序使專題在截止前修改模型時，全部表格與內文數字自動更新，省下的時間可以用來檢查假設與撰寫限制。工具學習的投資，正是在這種時刻回收。

Report automation also changes writing order. Researchers first make the analysis pipeline run, then write results paragraphs as templates referencing program output, and finally concentrate on the quality of interpretation and discussion. Under this order, changing a model before the deadline updates every table and in-text number automatically, and the saved time can go to checking assumptions and writing limitations. The investment in tool learning is repaid at exactly such moments.

```mermaid
flowchart LR
    A[分析腳本] --> B[模型輸出物件]
    B --> C[Quarto 或 papaja 模板]
    C --> D[表格與內文數字自動填入]
    D --> E[詮釋與討論文字]
    E --> F[提交版本]
    A -.模型修改.-> B
```


## 編號詳解 Numbered Explanations

### 詳解 1：跨工具 t 檢驗差異的追蹤方法

同一數據在 JASP 與 Python 給出不同 p 值時，先核對四件事：是否同樣使用 Welch 校正而非假設變異數相等、檢驗是單尾還是雙尾、缺失值處理是否一致、兩組的樣本量與平均數是否完全相同。前三項是預設值差異，第四項是數據版本差異；逐一對齊後差異通常消失，若仍存在，便檢查效應量與信賴區間的計算定義是否相同。

When the same data give different p values in JASP and Python, first check four things: whether both use the Welch correction rather than assuming equal variances, whether the test is one- or two-tailed, whether missing-value handling matches, and whether group sizes and means are identical. The first three are default differences and the fourth is a data-version difference; aligning them one by one usually removes the discrepancy, and if it remains, check whether effect-size and confidence-interval definitions match.

追蹤過程的產出不只是找到正確數字，而是把每個預設值變成記錄在案的決策。建議把對齊後的設定寫進腳本註解或分析記錄，並在報告方法部分交代檢驗版本與假設檢查結果。這樣日後任何人用任何工具重跑，都能預期得到同一結果，差異若再出現便能定位到數據或版本變化。

The product of tracing is not only the correct number but converting each default into a recorded decision. Write the aligned settings into script comments or the analysis record and state the test version and assumption checks in the report's method section. Then anyone rerunning in any tool can expect the same result, and any future discrepancy can be localised to data or version changes.

### 詳解 2：圖形界面分析可審計的條件

圖形界面分析並非必然不可審計，條件是保存完整的分析設定、數據版本與軟件版本，並能由這些記錄重建每一步。JASP 的分析檔若連同數據與版本資訊一併保存，審查者可以打開檔案逐項檢查選項；反之，只保存輸出截圖而無設定記錄，任何人都無法知道異常值如何處理、共變量為何納入，分析便不可審計。

GUI analysis is not necessarily unauditable; the condition is preserving complete analysis settings, data version, and software version so every step can be reconstructed from the record. A JASP analysis file saved with its data and version information lets a reviewer open it and inspect each option, whereas output screenshots without settings leave nobody able to tell how outliers were handled or why covariates were included, and the analysis is then unauditable.

實務判準是重建測試：把記錄交給一位未參與分析的同儕，看他能否在不詢問作者的情況下重得全部數字。能通過測試的記錄，無論來自界面還是腳本，都滿足審計要求；不能通過的記錄，即使出自腳本但註解缺失、路徑寫死、版本未記，同樣不合格。審計性是記錄的屬性，不是工具品牌的屬性。

The practical criterion is a reconstruction test: hand the record to a peer who took no part in the analysis and see whether they can reproduce every number without asking the author. A record that passes satisfies audit requirements whether it came from a GUI or a script; a record that fails, even a script with missing comments, hard-coded paths, and unrecorded versions, does not. Auditability is a property of the record, not of the tool brand.

### 詳解 3：原始數據唯讀與腳本清理的理由

原始數據唯讀保存的理由是保留證據原貌。問卷平台匯出的檔案是研究的第一手記錄，一旦手改便無法區分哪些值來自參與者、哪些來自研究者的修正，錯誤修正更會永久污染證據。把原始檔唯讀保存，所有清理寫成腳本從原始檔重新生成處理後檔案，則任何修正都可撤銷、可比較、可向審查者展示完整變化歷史。

Raw data are kept read-only to preserve the evidence in its original form. The file exported from a survey platform is the study's primary record, and once hand-edited nobody can distinguish values from participants from values from researcher corrections, while erroneous corrections permanently contaminate the evidence. Keeping the raw file read-only and writing all cleaning as scripts that regenerate processed files from it makes every correction reversible, comparable, and displayable to reviewers as a complete change history.

手改試算表還有一種隱蔽風險：排序時只排一欄、複製公式覆蓋原始值、篩選後誤刪隱藏列，這些事故在試算表中難以偵測，卻會靜默改變分析結果。腳本清理把每一步變成可讀文字，配合 Git 版本控制，任何一步的引入時間與理由都有記錄。這正是原文把 Git 列入可重現性工具棧、把分析就緒檔案作為程式輸入的原因。

Hand-editing spreadsheets carries a further hidden risk: sorting only one column, copying formulas over raw values, or deleting hidden rows after filtering are accidents hard to detect in a spreadsheet yet silently change results. Script cleaning turns each step into readable text, and with Git version control every step has a recorded time and reason. This is why the source includes Git in the reproducibility stack and treats the analysis-ready file as program input.

### 詳解 4：高 α 不足以證明量表有效

Cronbach's α 量度題目間的一致程度，不量度量表是否量度了目標構念。一組題目可以高度一致地量度錯誤的東西，例如全部題目都在量度社會期許而非宣稱的特質，α 仍然很高。題目數量增加也會推高 α，即使新增題目只是重複同一句話；因此 α 必須與因素分析的結構證據、內容效度論證及與外在效標的關係一併詮釋。

Cronbach's alpha measures agreement among items, not whether the scale measures the target construct. A set of items can consistently measure the wrong thing, for example all measuring social desirability rather than the claimed trait, and alpha remains high. Adding items also raises alpha even if the new items merely repeat the same sentence, so alpha must be interpreted together with factor-analytic structure evidence, content-validity argument, and relations with external criteria.

原文工作流程把 Factor 與 Reliability 並列，正是雙證據要求的具體化：先以因素分析確認題目結構符合理論預期，再以信度指標確認每個因素的題目一致性，最後把兩者與樣本特性一起報告。Python 使用者可用 pingouin 計算 α 及其信賴區間，用 factor_analyzer 檢查結構；R 使用者可用 psych 與 lavaan 完成同一套檢查。工具不同，證據標準相同。

The source workflow pairing Factor with Reliability embodies the dual-evidence requirement: confirm with factor analysis that item structure matches theoretical expectation, then confirm each factor's item consistency with reliability indices, and report both with sample characteristics. Python users can compute alpha and its confidence interval with pingouin and check structure with factor_analyzer, while R users complete the same checks with psych and lavaan. The tools differ; the evidence standard is the same.

### 詳解 5：功效分析四個輸入量的牽制關係

功效、效應量、顯著水準與樣本量四者由數學關係綁定，固定其中三者，第四者便被決定。效應量越小，達到同一功效所需樣本越大，而且是非線性地增大；顯著水準越嚴格，所需樣本亦越大；目標功效由零點八零提高到零點九零，同樣需要更多參與者。功效分析的全部內容，就是在這四個量之間做公開的取捨。

Power, effect size, significance level, and sample size are bound by a mathematical relationship: fix any three and the fourth is determined. Smaller effects need larger samples for the same power, and the increase is nonlinear; stricter significance levels also need larger samples; raising target power from 0.80 to 0.90 likewise requires more participants. The entire content of power analysis is making the trade-off among these four quantities in public.

抄用中等效應量的危險在於把慣例當證據。若真實效應只有小至中等，依 d 等於零點五算出的每組六十四人便嚴重不足，研究即使設計無誤也會大概率得出不顯著結果，浪費參與者時間與研究資源。Cohen (1988) 提出小、中、大慣例是為了在無依據時的溝通方便，而非免除研究者尋找文獻或先導數據依據的責任；專題應交代效應量來源，並考慮以較保守估計做敏感度計算。

The danger of copying a medium effect size is treating convention as evidence. If the true effect is only small to medium, the 64 per group computed from d equal to 0.5 is severely insufficient, and even a flawlessly designed study will probably return a nonsignificant result, wasting participant time and research resources. Cohen (1988) proposed small, medium, and large conventions for communication when no basis exists, not to exempt researchers from finding literature or pilot justification; a capstone should state the effect-size source and consider sensitivity calculations with more conservative estimates.


### 詳解 6：巢套數據與混合效應模型

當觀測彼此相關，例如同一參與者的多次測量、同一班級的學生、同一治療師的個案，把它們當作獨立觀測會低估標準誤，令 p 值過小、信賴區間過窄，製造虛假的確定性。混合效應模型以隨機效應吸收群組層次的變異，同時估計研究者關心的固定效應，因此原文把 lme4 列為 R 的核心套件之一，專門處理這類設計。

When observations are correlated, such as repeated measures from one participant, students in one class, or cases of one therapist, treating them as independent underestimates standard errors, making p values too small and confidence intervals too narrow and manufacturing false certainty. Mixed-effects models absorb group-level variation with random effects while estimating the fixed effects of interest, which is why the source lists lme4 among R's core packages for exactly such designs.

Bates (2015) 等人的 lme4 要求使用者明確寫出隨機結構，這本身是良好的分析紀律：哪些效應隨參與者變化、哪些只估計平均，必須在模型公式中交代。隨機結構過簡會低估不確定性，過複雜則可能無法收斂；正確做法是按設計結構出發，記錄簡化步驟與理由，並把最終模型寫入預先註冊或分析記錄，而非以顯著性挑選結構。

The lme4 package by Bates (2015) and colleagues requires users to write the random structure explicitly, which is itself good analytic discipline: which effects vary across participants and which are estimated only on average must be stated in the model formula. An oversimplified random structure understates uncertainty while an overcomplex one may fail to converge; the correct practice starts from the design structure, records simplification steps and reasons, and writes the final model into the preregistration or analysis record rather than selecting structure by significance.

### 詳解 7：問卷平台完整試測的必要性

問卷平台的風險大多出現在交界處：填答界面顯示正常，但匯出欄位名稱被截斷；分支邏輯在預覽正確，但正式連結的參數不同；缺失值匯出為空白、零或負數，讀入 pandas 後被誤當真實分數。這些問題只有走完整條由填答、匯出到讀入的管道才會暴露，單看平台宣傳頁或預覽模式無法發現。

Survey-platform risks mostly appear at the boundaries: the response interface looks fine but exported column names are truncated; branching logic works in preview but the live link carries different parameters; missing values export as blanks, zeros, or negative numbers and are mistaken for real scores after reading into pandas. These problems surface only by walking the full pipeline from response through export to import, and neither marketing pages nor preview mode reveal them.

試測還應驗證倫理與數據治理環節：知情同意頁是否正確記錄、退出機制是否有效、個人資料存在哪個司法管轄區、匯出檔案是否包含不應收集的識別資訊。原文列出的 Google Forms、Qualtrics、Tally.so 與 Prolific 各有不同免費層級與功能，核實當前定價、授權與數據處理條款應與試測同步進行，並把核實日期與條款要點存檔備查。

Piloting should also verify ethics and data-governance links: whether the consent page records correctly, whether withdrawal works, in which jurisdiction personal data are stored, and whether exports contain identifiers that should not be collected. The Google Forms, Qualtrics, Tally.so, and Prolific listed in the source differ in free tiers and features, and verifying current pricing, licensing, and data-processing terms should proceed alongside the pilot, with the verification date and key terms archived.

### 詳解 8：可重現性鏈條各環的分工

Git 固定的是檔案歷史：腳本、報告模板與設定檔在每個時間點的確切內容。renv 與 pip-tools 固定的是套件版本：分析當時每個 R 或 Python 套件的確切版本。虛擬環境或 conda 固定的是運行隔離：專案套件不與系統或其他專案互相污染。Quarto 固定的是報告生成方式：數字由程式輸出填入而非手抄。四者缺一，重現便要靠猜測補洞。

Git fixes file history: the exact content of scripts, report templates, and configuration files at each point in time. Renv and pip-tools fix package versions: the exact version of every R or Python package at analysis time. Virtual environments or conda fix runtime isolation: project packages do not contaminate the system or other projects. Quarto fixes report generation: numbers are filled from program output rather than hand-copied. Missing any one of the four, reproduction depends on guesswork.

OSF 預先註冊固定的是決策時序：假設與分析計劃在看數據前已公開，事後更改必須標示。這一環固定的是研究者的自由度，與前四環固定的技術環境互補。原文把五者放在同一清單，正是提醒可重現性同時是技術問題與誠信問題；只鎖版本不預先註冊，仍可事後挑選分析，只預先註冊不鎖版本，仍可能無法重跑。

OSF preregistration fixes decision timing: hypotheses and the analysis plan are public before the data are seen, and later changes must be labelled. This link constrains researcher freedom and complements the technical environment fixed by the other four. The source places all five in one list to remind readers that reproducibility is simultaneously a technical and an integrity problem; pinning versions without preregistration still permits post hoc analysis selection, and preregistering without pinning versions may still leave the analysis unrerunnable.

### 詳解 9：貝氏因子與 p 值回答的不同問題

p 值回答的是：在虛無假設為真時，得到至少同樣極端數據的機率有多大。它不回答虛無假設為真的機率，也不量度備擇假設得到多少支持。貝氏因子回答的是：數據在備擇假設下出現的可能性，是在虛無假設下的多少倍，因此能區分證據支持虛無、證據支持備擇與證據不足三種狀態，這是 p 值語言無法直接表達的。

The p value answers how probable data at least as extreme would be if the null hypothesis were true. It does not answer the probability that the null is true, nor measure how much support the alternative receives. The Bayes factor answers how many times more likely the data are under the alternative than under the null, thereby distinguishing evidence for the null, evidence for the alternative, and insufficient evidence, states the p-value language cannot directly express.

並列報告兩者的時機是預先註冊已寫明主要判準，而另一語言作為敏感度檢查的時候；例如主要分析用頻率學派檢驗，附帶貝氏因子顯示證據強度，或主要分析用貝氏模型，附帶效應量與信賴區間便於與舊文獻比較。JASP 把兩種語言並排呈現，pingouin 與 brms 提供腳本版本，工具條件已經齊備，欠缺的只是研究者在看數據前決定判準的紀律。

Reporting both is appropriate when the preregistration names the primary criterion and the other language serves as a sensitivity check; for example, a frequentist primary test accompanied by a Bayes factor showing evidence strength, or a Bayesian primary model accompanied by effect sizes and confidence intervals for comparison with older literature. JASP presents both languages side by side and pingouin and brms provide script versions, so the tooling is ready and only the discipline of deciding the criterion before seeing data is required.

### 詳解 10：學習次序應按既有資本調整

已有 Python 證書的學習者擁有現成的編程資本：變量、函數、數據框與除錯習慣都已建立，因此原文把 Python 提升為並列主要工具，讓他以熟悉語言承載客製分析，同時用 JASP 快速建立統計概念、用 R 補足心理學專用模型。強迫這位學習者放棄 Python 從零學 R，等於把已付出的學習投資清零，總成本最高。

A learner with a Python certificate holds ready programming capital: variables, functions, data frames, and debugging habits are already established, so the source elevates Python to co-primary status, letting the familiar language carry custom analysis while JASP builds statistical concepts quickly and R supplies psychology-specific models. Forcing this learner to abandon Python and learn R from zero writes off the invested learning capital and maximises total cost.

零編程基礎者的資本結構相反：他沒有任何語言的沉沒投資，選擇應由領域生態與協作環境主導，心理學課程通常以 JASP 入門、R 為主要腳本語言，因為教材、套件與同儕支援最集中。兩種次序的共同原則是總成本最小化：先用最低負荷的工具學概念，再把腳本能力綁在真實分析上逐步建立，最後按專題需要定型。次序是路徑問題，不是忠誠問題。

A learner with no programming background has the opposite capital structure: no sunk investment in any language, so choice should be led by domain ecosystem and collaboration environment, and psychology curricula usually enter through JASP with R as the main scripting language because materials, packages, and peer support concentrate there. The shared principle of both sequences is minimising total cost: learn concepts with the lowest-load tool first, build scripting ability bound to real analyses, and settle according to capstone needs last. Sequence is a path question, not a loyalty question.

## 專題工具檢查清單 Capstone Tool Checklist

把本章落實到專題時，可按以下次序逐項核對：研究問題與設計是否已寫明、功效分析的效應量依據是否來自文獻或先導研究、問卷平台是否完成完整試測並核實定價與授權、招募方式與排除準則是否寫入預先註冊、原始數據的唯讀保存位置是否確定、清理與分析腳本是否納入 Git、套件版本是否以 renv 或 pip-tools 鎖定、報告是否由 Quarto 或 papaja 生成。八項全部完成，工具層面才算就緒。

To implement this chapter in a capstone, check items in this order: whether the research question and design are written down, whether the power analysis effect-size basis comes from literature or pilot work, whether the survey platform has passed a full pilot with pricing and licensing verified, whether recruitment and exclusion criteria are in the preregistration, whether the read-only location for raw data is fixed, whether cleaning and analysis scripts are under Git, whether package versions are pinned with renv or pip-tools, and whether the report is generated by Quarto or papaja. Only when all eight are done is the tooling layer ready.

最後再次強調版本與條款的核實責任。本章保留的連結、免費描述、安裝大小、模組名稱與平台層級均來自原文，屬於撰寫時的事實快照；軟件更新、定價調整與授權修訂不會通知本章讀者。每次正式使用前到官方網站核實當前版本、價格、免費額度與授權條款，並記錄核實日期，是把工具清單變成可靠研究基礎設施的最後一步。

Finally, the responsibility to verify versions and terms deserves restating. The links, free-of-charge descriptions, installer sizes, module names, and platform tiers preserved in this chapter come from the source and are a factual snapshot from its writing; software updates, pricing adjustments, and licence revisions will not notify readers of this chapter. Verifying the current version, price, free allowance, and licence terms on the official site before each formal use, and recording the verification date, is the last step in turning a tool list into reliable research infrastructure.

```mermaid
flowchart TD
    A[研究問題與設計] --> B[功效分析與樣本量]
    B --> C[問卷試測與條款核實]
    C --> D[OSF 預先註冊]
    D --> E[收集與唯讀保存原始數據]
    E --> F[腳本清理與分析]
    F --> G[版本鎖定與 Git 記錄]
    G --> H[Quarto 或 papaja 報告]
```

## References 參考文獻

- Bates, D., Mächler, M., Bolker, B., & Walker, S. (2015). Fitting linear mixed-effects models using lme4. *Journal of Statistical Software*, *67*(1), 1–48.
- Cohen, J. (1988). *Statistical power analysis for the behavioral sciences* (2nd ed.). Lawrence Erlbaum Associates.
- Cronbach, L. J. (1951). Coefficient alpha and the internal structure of tests. *Psychometrika*, *16*(3), 297–334.
- Faul, F., Erdfelder, E., Lang, A.-G., & Buchner, A. (2007). G*Power 3: A flexible statistical power analysis program for the social, behavioral, and biomedical sciences. *Behavior Research Methods*, *39*(2), 175–191.
- Munafò, M. R., Nosek, B. A., Bishop, D. V. M., Button, K. S., Chambers, C. D., Percie du Sert, N., Simonsohn, U., Wagenmakers, E.-J., Ware, J. J., & Ioannidis, J. P. A. (2017). A manifesto for reproducible science. *Nature Human Behaviour*, *1*, 0021.
- Rosseel, Y. (2012). lavaan: An R package for structural equation modeling. *Journal of Statistical Software*, *48*(2), 1–36.
- Simmons, J. P., Nelson, L. D., & Simonsohn, U. (2011). False-positive psychology: Undisclosed flexibility in data collection and analysis allows presenting anything as significant. *Psychological Science*, *22*(11), 1359–1366.
- Vallat, R. (2018). Pingouin: Statistics in Python. *Journal of Open Source Software*, *3*(31), 1026.
