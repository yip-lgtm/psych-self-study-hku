# PSYC4010 — Special Topics in Psychology IV (Quantitative and Computational Methods)

## 課程定位 Course Positioning

本章對應香港大學心理學學士課程 PSYC4010「心理學專題 IV（量化與計算方法）」，為六學分的四年級榮譽研討課，先修科目為 PSYC1004、PSYC2060 與 PSYC2061，評核為百分之百課業，內容隨開課學期而定，可涵蓋心理測量、量化心理學、計算建模、心理學中的機器學習、貝葉斯資料分析與網絡分析等前沿方法，並要求大量閱讀、原創研究與口頭報告。本章把這份大綱重寫成可自學的教科書章節：先建立測量與潛在變項的語言，再進入多層次與結構方程模型，然後討論貝葉斯推論、機器學習、網絡分析、計算認知模型與因果推論，最後以可重現性與開放科學收束，因為方法若不能被他人檢查、重跑與質疑，其結論便難以累積成知識。

This chapter corresponds to the University of Hong Kong BPsych course PSYC4010, Special Topics in Psychology IV (Quantitative and Computational Methods), a six-credit final-year honours seminar with prerequisites PSYC1004, PSYC2060, and PSYC2061, assessed entirely by coursework. Its topic varies by offering and may cover psychometrics, quantitative psychology, computational modelling, machine learning in psychology, Bayesian data analysis, and network analysis, with substantial reading, original research, and presentation. The chapter rewrites that outline as a self-contained textbook unit: it first builds the language of measurement and latent variables, then moves through multilevel and structural equation models, Bayesian inference, machine learning, network analysis, computational cognitive models, and causal inference, and closes with reproducibility and open science, because a method whose results cannot be checked, rerun, and challenged cannot accumulate into knowledge.

這門課的核心訓練不是背誦軟件按鈕，而是學會把心理學問題翻譯成可估計、可比較、可證偽的模型，並在模型假設、資料生成過程與研究設計之間來回核對。學生應能為量表發展進行項目反應分析、進行貝葉斯迴歸、把隨機森林等演算法應用於心理資料、估計並詮釋心理網絡、比較強化學習與漂移擴散等過程模型，並批判地評估每一種方法選擇所付出的代價，包括可詮釋性、預測力、因果識別與計算負擔之間的取捨。換言之，量化能力在此不是技術裝飾，而是理論澄清的工具：寫不出方程式的理論，往往尚未說清自己究竟主張甚麼。

The core training is not memorising software buttons but learning to translate a psychological question into a model that can be estimated, compared, and falsified, checking repeatedly among model assumptions, the data-generating process, and the research design. Students should be able to apply item response analysis to scale development, conduct Bayesian regression, apply algorithms such as random forests to psychological data, estimate and interpret a psychological network, compare process models such as reinforcement learning and drift diffusion, and critically evaluate what each methodological choice costs in interpretability, predictive power, causal identification, and computation. Quantitative skill is therefore not technical decoration but a tool for clarifying theory: a theory that cannot be written as an equation often has not yet stated what it actually claims.

原大綱的十一週安排依序為導論、高階心理測量、高階多層次模型、高階結構方程模型、貝葉斯資料分析、機器學習、網絡分析、計算建模、因果推論、可重現性與開放科學，以及研究項目，時數大致由三至五小時不等，總量反映這是一門以研討與項目為主、而非以講授覆蓋面取勝的課程。本章保留這個順序與其軟件生態，包括 R 的 lavaan、lme4、brms、qgraph 與 glmnet，Python 的 scikit-learn 與 PyMC，以及可選的 Mplus 與 JASP，因為方法的學習離不開實際估計、診斷與報告的完整流程，只讀概念而不跑模型，很容易把收斂警告、識別問題與過擬合誤當成次要細節。

The original eleven-topic outline runs from introduction through advanced psychometrics, multilevel modelling, structural equation modelling, Bayesian data analysis, machine learning, network analysis, computational modelling, causal inference, and reproducibility and open science, to a research project, with roughly three to five hours per topic, reflecting a seminar-and-project course rather than one won by lecture coverage. This chapter preserves that order and its software ecology, including R packages lavaan, lme4, brms, qgraph, and glmnet, Python libraries scikit-learn and PyMC, and optionally Mplus and JASP, because learning a method requires the full workflow of estimation, diagnostics, and reporting; reading concepts without fitting models makes it easy to mistake convergence warnings, identification problems, and overfitting for minor details.

## 雙語核心概念表 Bilingual Key Concepts

| 中文概念 | English term | 定義要點 Definition in brief |
|---|---|---|
| 項目反應理論 | Item response theory (IRT) | 以潛在特質與項目參數共同決定作答機率 |
| 拉希模型 | Rasch model | 區辨度固定為一的單參數邏輯斯模型 |
| 差異項目功能 | Differential item functioning (DIF) | 同等特質下不同群組答對機率不同 |
| 電腦化適性測驗 | Computerized adaptive testing (CAT) | 依即時特質估計挑選下一題 |
| 測量不變性 | Measurement invariance | 測量模型參數跨群組或跨時間等值 |
| 多層次模型 | Multilevel model (MLM) | 觀測巢狀於群組，截距與斜率可隨機 |
| 結構方程模型 | Structural equation model (SEM) | 測量模型與結構模型同時估計 |
| 潛在成長曲線 | Latent growth curve model | 以潛在截距與斜率刻畫個體軌跡 |
| 貝葉斯推論 | Bayesian inference | 先驗與似然結合為後驗分布 |
| 馬可夫鏈蒙地卡羅 | Markov chain Monte Carlo (MCMC) | 以抽樣近似後驗分布 |
| 監督式學習 | Supervised learning | 由標籤資料學習預測映射 |
| 隨機森林 | Random forest | 多棵去相關決策樹的集成預測 |
| 交叉驗證 | Cross-validation | 以留出資料估計樣本外誤差 |
| 正則化 | Regularisation | 以懲罰項收縮係數以控制過擬合 |
| 心理網絡 | Psychological network | 節點為變項、邊為條件關聯的圖模型 |
| 高斯圖模型 | Gaussian graphical model | 邊對應偏相關，精度矩陣編碼條件獨立 |
| 漂移擴散模型 | Drift diffusion model (DDM) | 證據累積至邊界而產生選擇與反應時 |
| 強化學習 | Reinforcement learning (RL) | 以預測誤差更新行動價值 |
| 有向無環圖 | Directed acyclic graph (DAG) | 編碼因果假設與調整集的圖 |
| 工具變項 | Instrumental variable (IV) | 經外生變異識別因果效應 |
| 預先註冊 | Pre-registration | 在看資料前公開登記假設與分析計劃 |
| 註冊報告 | Registered report | 結果未明前先審研究設計的出版格式 |
| 後驗預測檢查 | Posterior predictive check | 比較模型模擬資料與實際資料 |
| 模型比較 | Model comparison | 以預測表現或證據權衡模型取捨 |

上表刻意把中文術語與英文術語並置，因為香港學生在課堂、文獻與軟件之間移動時，真正困難的往往不是某個孤立名詞，而是同一概念在不同傳統中的邊界：例如「潛在變項」在因素分析中是共同原因，在網絡理論中卻可能被視為不必要的假設；「預測」在機器學習中指樣本外表現，在因果推論中卻不能代替干預效應。雙語表因此不只是翻譯清單，而是提醒讀者每引入一個術語，便同時引入一套關於資料如何生成、參數如何詮釋、結論能走多遠的承諾，後文每個心智模型都會把這些承諾攤開來檢驗。

The table deliberately juxtaposes Chinese and English terms because, as Hong Kong students move among lectures, literature, and software, the real difficulty is rarely an isolated word but the boundary of the same concept across traditions: a latent variable is a common cause in factor analysis yet may be treated as an unnecessary assumption in network theory, and prediction means out-of-sample performance in machine learning but cannot substitute for an intervention effect in causal inference. A bilingual glossary is therefore not merely a translation list; it reminds readers that importing a term also imports commitments about how data are generated, how parameters are interpreted, and how far conclusions may travel, commitments that each mental model below will unpack and test.

## 方法地圖 Method Map

```mermaid
flowchart TD
    A[心理學問題 Psychological question] --> B{問題類型 Question type}
    B -->|測量 Measurement| C[IRT / SEM / 不變性 Invariance]
    B -->|巢狀與軌跡 Nesting and trajectories| D[MLM / 成長曲線 Growth]
    B -->|不確定性 Uncertainty| E[貝葉斯 Bayesian / MCMC]
    B -->|預測 Prediction| F[機器學習 ML / 交叉驗證 CV]
    B -->|互相作用 Interactions| G[網絡 Network / GGM]
    B -->|認知過程 Process| H[DDM / 強化學習 RL]
    B -->|干預效應 Intervention| I[DAG / 工具變項 IV]
    C --> J[診斷與比較 Diagnostics and comparison]
    D --> J
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[開放報告 Open reporting]
```

這張地圖的要點是方法應由問題決定，而不是由流行程度或軟件熟悉度決定：想知道量表在不同群組是否量到同一構念，要問測量不變性與差異項目功能；想知道介入對未見過的學生是否有效，要問樣本外預測與因果識別；想知道反應時分布為何呈現某種形狀，要問過程模型而非只比較平均數。把問題先分類，再選模型，能避免最常見的量化錯誤——用一個估計得很精確的模型，回答一個它根本沒有被設計來回答的問題，並把統計顯著誤讀為理論成立。

The point of the map is that method should follow question, not fashion or software familiarity: asking whether a scale measures the same construct across groups calls for measurement invariance and differential item functioning; asking whether an intervention will help unseen students calls for out-of-sample prediction and causal identification; asking why a reaction-time distribution has a particular shape calls for a process model rather than a comparison of means. Classifying the question before choosing the model avoids the most common quantitative error, using a precisely estimated model to answer a question it was never designed to answer and misreading statistical significance as theoretical truth.


## 五個心智模型 Five Mental Models

### 心智模型一：測量是模型，不是讀數 Mental Model 1: Measurement Is a Model, Not a Reading

古典測驗理論把觀察分數寫成真分數加誤差，彷彿量表像溫度計一樣直接讀出心理量；項目反應理論則更誠實地承認，作答機率同時取決於受試者的潛在特質與題目的難度、區辨度乃至猜測參數，因此同一總分在不同題組下含義不同，同一特質水平在量表不同區段的測量精度也不同。拉希（Rasch, 1960）提出的單參數模型把區辨度固定，換取參數分離與特定客觀性的優美性質；洛德（Lord, 1980）系統化的雙參數與三參數模型則容許題目在區辨力與猜測上不同，換取更貼近資料的彈性。選擇哪一個，不只是擬合好壞之爭，而是願意為測量的可比性付出多少假設的抉擇。

Classical test theory writes an observed score as a true score plus error, as if a scale read off a psychological quantity like a thermometer; item response theory more honestly admits that response probability depends jointly on the respondent's latent trait and an item's difficulty, discrimination, and even guessing parameter, so the same total means different things on different item sets and measurement precision varies across the trait range. The one-parameter model of Rasch (1960) fixes discrimination in exchange for parameter separation and specific objectivity, whereas the two- and three-parameter models systematised by Lord (1980) allow items to differ in discrimination and guessing in exchange for flexibility closer to the data. Choosing between them is not only about fit but about how many assumptions one will pay for comparability of measurement.

$$P(X_{ij}=1\mid\theta_i)=\frac{1}{1+\exp[-a_j(\theta_i-b_j)]}$$

上式為雙參數邏輯斯模型：$\theta_i$ 為第 $i$ 人的潛在特質，$b_j$ 為第 $j$ 題難度，即答對機率為二分之一時的特質水平，$a_j$ 為區辨度，決定項目特徵曲線在 $b_j$ 附近的陡峭程度。當 $a_j$ 固定為一且採用邏輯斯尺度時，模型退化為拉希模型；加入下漸近線 $c_j$ 便成為三參數模型，用以刻畫低特質者靠猜測答對的機率。由此可定義測驗訊息函數，指出量表在哪個特質區段量得最準，這直接指導電腦化適性測驗的選題：每答一題便更新特質估計，再挑選在該估計附近訊息量最大的題目，以更少題數達到同等精度。

The equation is the two-parameter logistic model: $\theta_i$ is person $i$'s latent trait, $b_j$ is item $j$'s difficulty, the trait level at which the probability of a correct response is one half, and $a_j$ is discrimination, governing how steeply the item characteristic curve rises near $b_j$. Fixing $a_j$ at one on the logistic scale reduces it to the Rasch model; adding a lower asymptote $c_j$ yields the three-parameter model for guessing by low-trait respondents. From these parameters one derives the test information function, showing where on the trait continuum the scale measures most precisely, which directly drives item selection in computerized adaptive testing: after each answer the trait estimate is updated and the most informative item near that estimate is chosen, reaching equal precision with fewer items.

差異項目功能把測量公平性變成可檢驗的問題：若兩名特質相同的學生僅因性別、語言或文化背景不同而答對機率系統性不同，題目便可能量到了構念以外的東西，總分比較也隨之失真。檢驗方法包括 Mantel–Haenszel 程序、邏輯斯迴歸中群組與特質交互項，以及 IRT 參數跨群組等值性的似然比檢驗，但統計上的 DIF 不自動等於偏誤，仍需內容專家判斷差異來源是構念相關的真實差異，還是題幹措辭、情境熟悉度等構念無關因素。測量不變性在因素分析中扮演平行角色，依序要求形態、載荷與截距等值，否則跨群組平均數差異可能只是量尺原點不同。

Differential item functioning turns measurement fairness into a testable question: if two students with the same trait differ systematically in success probability only because of gender, language, or cultural background, the item may measure something beyond the construct and total-score comparisons become distorted. Detection methods include the Mantel–Haenszel procedure, group-by-trait interactions in logistic regression, and likelihood-ratio tests of IRT parameter equality across groups, yet statistical DIF does not automatically equal bias; content experts must still judge whether the difference reflects construct-relevant variation or construct-irrelevant features such as wording and contextual familiarity. Measurement invariance plays the parallel role in factor analysis, requiring configural, loading, and intercept equality in sequence, without which group mean differences may merely reflect different scale origins.

### 心智模型二：層級與時間是資料結構，不是 nuisance Mental Model 2: Hierarchy and Time Are Data Structure, Not Nuisance

學生巢狀於班級、班級巢狀於學校、重複測量巢狀於個人，這些結構若被當成獨立觀測處理，標準誤會被低估、效應會被錯置層級，結論也會在個體層次與群組層次之間偷換。多層次模型把迴歸係數本身寫成隨機變項，容許每所學校有自己的截距與斜率，再以第二層方程式解釋這些差異如何隨學校特徵變化；交叉分類模型進一步處理學生同時屬於班級與課外小組等非純巢狀結構，三層模型則把個人、班級與學校的變異同時分解。縱貫多層次模型與潛在成長曲線從兩個方向刻畫變化，前者把時間當作第一層預測變項，後者把截距與斜率當作潛在因子，兩者在線性情形下關係密切但詮釋角度不同。

Students are nested in classes, classes in schools, and repeated measures in persons; treating such structure as independent observations understates standard errors, misplaces effects across levels, and smuggles conclusions between individual and group levels. Multilevel models write regression coefficients themselves as random variables, allowing each school its own intercept and slope and then explaining those differences with school characteristics at level two; cross-classified models handle non-hierarchical memberships such as class and extracurricular group simultaneously, and three-level models decompose person, class, and school variation at once. Longitudinal multilevel models and latent growth curves describe change from two directions, the former treating time as a level-one predictor and the latter treating intercept and slope as latent factors, closely related in linear cases but differing in interpretation.

$$y_{ti}=\pi_{0i}+\pi_{1i}\,\text{time}_{ti}+e_{ti},\qquad \pi_{0i}=\gamma_{00}+\gamma_{01}X_i+u_{0i},\qquad \pi_{1i}=\gamma_{10}+\gamma_{11}X_i+u_{1i}$$

上式中 $\pi_{0i}$ 與 $\pi_{1i}$ 分別為個人 $i$ 的初始水平與變化速率，$u_{0i}$ 與 $u_{1i}$ 為個人偏離群體平均軌跡的隨機效應，其方差與共變異回答「起點差異有多大、成長差異有多大、起點高者是否成長較慢」等實質問題。結構方程模型把同一邏輯推廣到潛在變項：測量模型以因子載荷把觀察指標連到潛在構念，結構模型再寫構念之間的迴歸與中介路徑，多群組與縱貫版本則檢驗這些參數是否跨群組、跨時間穩定。克萊恩（Kline, 2016）提醒，SEM 的擬合指標只能說明模型與共變異結構相容，不能證明因果方向正確，因為等價模型可以給出完全相同的擬合卻講述相反的故事。

Here $\pi_{0i}$ and $\pi_{1i}$ are person $i$'s initial level and rate of change, while $u_{0i}$ and $u_{1i}$ are random effects capturing deviation from the average trajectory; their variances and covariance answer substantive questions about how much starting points differ, how much growth differs, and whether high starters grow more slowly. Structural equation modelling generalises the same logic to latent variables: a measurement model links observed indicators to latent constructs through factor loadings, a structural model writes regressions and mediating paths among constructs, and multi-group and longitudinal versions test whether parameters are stable across groups and time. As Kline (2016) warns, SEM fit indices only show compatibility with the covariance structure and cannot prove causal direction, because equivalent models can fit identically while telling opposite stories.

$$ \mathbf{y}=\boldsymbol{\nu}+\boldsymbol{\Lambda}\boldsymbol{\eta}+\boldsymbol{\varepsilon},\qquad \boldsymbol{\eta}=\boldsymbol{\alpha}+\mathbf{B}\boldsymbol{\eta}+\boldsymbol{\Gamma}\boldsymbol{\xi}+\boldsymbol{\zeta} $$

上式把 SEM 拆成測量與結構兩半：$\boldsymbol{\Lambda}$ 為載荷矩陣，$\boldsymbol{\eta}$ 為內生潛在變項，$\mathbf{B}$ 為潛在變項彼此的效應，$\boldsymbol{\Gamma}$ 為外生潛在變項 $\boldsymbol{\xi}$ 的效應。測量不變性檢驗正是逐一約束 $\boldsymbol{\nu}$、$\boldsymbol{\Lambda}$ 等參數跨群組等值，再看擬合惡化是否超出抽樣波動；若只達到形態不變而未達截距不變，比較潛在平均數便缺乏共同原點。此處最容易犯的錯誤是為了追求擬合而逐條加入修正指數建議的路徑，把樣本噪音寫進理論，再用同一個樣本宣稱模型得到支持，這正是後文交叉驗證與預先註冊要防範的循環論證。

The equations split SEM into measurement and structural halves: $\boldsymbol{\Lambda}$ is the loading matrix, $\boldsymbol{\eta}$ the endogenous latent variables, $\mathbf{B}$ the effects among latent variables, and $\boldsymbol{\Gamma}$ the effects of exogenous latent variables $\boldsymbol{\xi}$. Measurement invariance testing constrains parameters such as $\boldsymbol{\nu}$ and $\boldsymbol{\Lambda}$ to equality across groups step by step and asks whether fit deterioration exceeds sampling fluctuation; with only configural but not intercept invariance, latent mean comparison lacks a common origin. The easiest error here is adding paths suggested by modification indices one by one to chase fit, writing sample noise into theory and then claiming support from the same sample, the circularity that cross-validation and pre-registration below are designed to prevent.

### 心智模型三：不確定性要被建模，而不是被門檻切掉 Mental Model 3: Model Uncertainty Instead of Thresholding It Away

頻率學派的 $p$ 值回答「若零假設為真，看到如此極端資料的機率」，卻常被誤讀為「假設為真的機率」；貝葉斯分析直接把不確定性寫成分布，以先驗編碼看資料前的合理範圍，以似然編碼資料提供的訊息，兩者相乘並正規化得到後驗，之後所有推論——區間、機率陳述、預測——都從後驗讀出。格爾曼等人（Gelman et al., 2013）的《貝葉斯資料分析》與麥克爾里思（McElreath, 2020）的《統計再思考》雖風格迥異，卻一致強調先驗不是主觀污染而是模型的一部分，必須公開、必須做敏感度分析、必須用先驗預測檢查確認它沒有把荒謬的資料生成結果視為合理。弱訊息先驗的價值在於排除不可能的參數值，同時讓資料在合理範圍內主導結論。

The frequentist $p$-value answers how probable such extreme data would be if the null were true, yet is routinely misread as the probability that the hypothesis is true; Bayesian analysis writes uncertainty directly as a distribution, encoding the reasonable range before seeing data in a prior and the information in data in a likelihood, multiplying and normalising them into a posterior from which intervals, probability statements, and predictions are all read. Gelman et al. (2013) in Bayesian Data Analysis and McElreath (2020) in Statistical Rethinking differ greatly in style yet agree that the prior is part of the model rather than subjective contamination, to be disclosed, subjected to sensitivity analysis, and checked by prior predictive simulation so it does not treat absurd data as plausible. Weakly informative priors earn their keep by ruling out impossible parameter values while letting data dominate within the reasonable range.

$$p(\theta\mid y)=\frac{p(y\mid\theta)\,p(\theta)}{p(y)},\qquad p(y)=\int p(y\mid\theta)\,p(\theta)\,d\theta$$

上式中分母 $p(y)$ 為邊際似然或證據，在參數維度高時無法解析計算，於是需要馬可夫鏈蒙地卡羅方法以抽樣近似後驗：Stan 採用的哈密頓蒙地卡羅及其變體無掉頭抽樣器利用梯度在高維空間中有效移動，brms 把迴歸公式翻譯成 Stan 程式，JASP 則以圖形介面降低入門門檻，PyMC 在 Python 生態中扮演平行角色。抽樣不是按鈕：必須檢查鏈是否混合、有效樣本數是否充足、$\hat{R}$ 是否接近一、發散轉移是否出現，並以之後驗預測檢查比較模型模擬資料與實際資料的分布形狀、極端值與群組差異，否則後驗再精確也只是精確地描述一個錯誤的模型。

The denominator $p(y)$ is the marginal likelihood or evidence, analytically intractable in high dimensions, so Markov chain Monte Carlo approximates the posterior by sampling: Hamiltonian Monte Carlo and its no-U-turn variant in Stan use gradients to move efficiently through high-dimensional spaces, brms translates regression formulae into Stan code, JASP lowers the entry barrier with a graphical interface, and PyMC plays the parallel role in Python. Sampling is not a button press: one must check chain mixing, effective sample size, whether $\hat{R}$ is near one, and whether divergent transitions occur, and compare model-simulated data with actual data through posterior predictive checks of shape, extremes, and group differences, otherwise a precise posterior merely describes a wrong model precisely.

貝葉斯層級模型把部分匯聚變成自然結果：各群組參數被視為來自共同分布，資料少的群組被向整體平均收縮，資料多的群組則主要由自身資料決定，這同時解決多層次模型中的估計穩定性與多重比較中的極端值誇大。模型比較方面，留一法交叉驗證與其重要性抽樣近似估計樣本外預測表現，貝葉斯因子則比較邊際似然並對先驗尺度高度敏感，兩者回答不同問題，不可互換使用。瓦根馬克斯等人（Wagenmakers et al., 2018）推廣貝葉斯檢驗的同時也提醒，預設先驗只是約定而非真理，報告時必須交代先驗選擇如何影響結論，否則貝葉斯分析只是把任意性從 $p$ 值門檻搬到先驗設定。

Bayesian hierarchical models make partial pooling natural: group parameters are drawn from a common distribution, so data-poor groups shrink toward the overall mean while data-rich groups are governed mainly by their own data, simultaneously stabilising multilevel estimation and taming exaggerated extremes in multiple comparisons. For model comparison, leave-one-out cross-validation and its importance-sampling approximation estimate out-of-sample predictive performance, whereas Bayes factors compare marginal likelihoods and are highly sensitive to prior scale; they answer different questions and are not interchangeable. Wagenmakers et al. (2018), while promoting Bayesian testing, likewise warn that default priors are conventions rather than truths and that reporting must state how prior choice affects conclusions, lest Bayesian analysis merely move arbitrariness from the $p$-value threshold to the prior.

```mermaid
sequenceDiagram
    participant R as 研究者 Researcher
    participant M as 模型 Model
    participant S as Stan/brms 抽樣器 Sampler
    participant D as 資料 Data
    R->>M: 寫先驗與似然 Prior and likelihood
    M->>S: 編譯模型 Compile model
    S->>D: 計算對數後驗 Log posterior
    D-->>S: 梯度資訊 Gradients
    S-->>R: 後驗抽樣 Posterior draws
    R->>R: R-hat / ESS / 後驗預測檢查 Checks
    R->>M: 修訂模型 Revise model
```


### 心智模型四：預測與解釋是兩種不同的成功 Mental Model 4: Prediction and Explanation Are Different Successes

機器學習把重心從「係數是否顯著」移向「對未見過的資料預測得有多準」，監督式學習以標籤資料訓練映射、無監督學習尋找結構、集成方法把許多弱學習器合成強預測器。布雷曼（Breiman, 2001）的隨機森林以自助抽樣與隨機特徵子集去相關化決策樹，支援向量機以最大間隔超平面分類，神經網絡以多層非線性變換逼近複雜函數，glmnet 的彈性網絡則以懲罰項同時做收縮與變項挑選。詹姆斯等人（James et al., 2021）在《統計學習導論》中反覆強調偏差—方差權衡：模型越靈活，訓練誤差越低，但對訓練樣本噪音的擬合也越深，樣本外誤差因此呈 U 形，交叉驗證正是估計這條曲線、挑選複雜度的主要工具。

Machine learning shifts the centre of gravity from whether a coefficient is significant to how accurately unseen data are predicted: supervised learning trains a mapping on labelled data, unsupervised learning seeks structure, and ensemble methods combine many weak learners into a strong predictor. The random forest of Breiman (2001) decorrelates decision trees through bootstrap sampling and random feature subsets, support vector machines classify with a maximum-margin hyperplane, neural networks approximate complex functions with layered nonlinear transformations, and the elastic net in glmnet shrinks and selects variables through a penalty. James et al. (2021) in An Introduction to Statistical Learning stress the bias–variance trade-off throughout: greater flexibility lowers training error but fits sample noise more deeply, so out-of-sample error traces a U shape, and cross-validation is the principal tool for estimating that curve and choosing complexity.

$$\widehat{\text{Err}}_{\text{CV}}=\frac{1}{K}\sum_{k=1}^{K} L\!\left(y_{(k)},\ \hat{f}^{(-k)}(x_{(k)})\right),\qquad \hat{\beta}=\arg\min_{\beta}\left\{\|y-X\beta\|^2+\lambda\left[\alpha\|\beta\|_1+\frac{1-\alpha}{2}\|\beta\|_2^2\right]\right\}$$

上式左邊為 $K$ 折交叉驗證誤差，$\hat{f}^{(-k)}$ 表示不用第 $k$ 折資料訓練的模型；右邊為彈性網絡目標函數，$\lambda$ 控制懲罰強度，$\alpha$ 在 LASSO 的稀疏挑選與嶺迴歸的整體收縮之間插值。心理學應用中最常見的陷阱是資料洩漏：在切分訓練與測試集之前先做特徵挑選、標準化或填補缺失，等於偷看測試集，報告的準確率必然膨脹；另一個陷阱是把預測重要性讀成因果重要性，隨機森林指出哪個變項最能預測輟學，並不保證干預該變項便能減少輟學。巢狀交叉驗證、時間切分與群組切分等設計，都是為了讓驗證方式模仿真正的部署情境。

The left expression is $K$-fold cross-validation error, with $\hat{f}^{(-k)}$ denoting a model trained without fold $k$; the right is the elastic-net objective, where $\lambda$ controls penalty strength and $\alpha$ interpolates between LASSO sparsity and ridge shrinkage. The commonest trap in psychological applications is data leakage: selecting features, standardising, or imputing before splitting training and test sets peeks at the test data and necessarily inflates reported accuracy; another trap is reading predictive importance as causal importance, since a random forest identifying the best predictor of dropout does not guarantee that intervening on it reduces dropout. Nested cross-validation, temporal splits, and group splits all exist so that validation mimics the real deployment setting.

### 心智模型五：心理現象可以是系統與過程，而非單一潛因 Mental Model 5: Psychological Phenomena Can Be Systems and Processes, Not Single Latent Causes

網絡分析挑戰潛在變項的預設：憂鬱症狀之間可能互相強化——失眠導致疲勞、疲勞削弱專注、專注下降加深自我批評——而不需要一個共同的「憂鬱實體」在背後同時造成所有症狀。博斯布姆（Borsboom, 2017）的網絡理論把症狀視為互相作用的組成部分，艾普斯坎普等人（Epskamp et al., 2018）則提供估計工具，以正則化高斯圖模型估計偏相關網絡，並以自助法評估邊與中心性指標的穩定性。與此平行，計算認知模型把行為寫成隨時間展開的過程：漂移擴散模型以證據累積解釋選擇與反應時的聯合分布，強化學習模型以預測誤差更新價值，兩者都要求模型不僅擬合平均表現，更要重現分布形狀與逐試次變化。

Network analysis challenges the latent-variable default: depressive symptoms may reinforce one another, insomnia causing fatigue, fatigue undermining concentration, and poor concentration deepening self-criticism, without a common depressive entity behind them causing all symptoms at once. The network theory of Borsboom (2017) treats symptoms as interacting components, and Epskamp et al. (2018) supply estimation tools, fitting regularised Gaussian graphical models for partial-correlation networks and using bootstrapping to assess the stability of edges and centrality indices. In parallel, computational cognitive models write behaviour as a process unfolding over time: drift diffusion models explain the joint distribution of choice and reaction time through evidence accumulation, and reinforcement learning models update value through prediction error, both requiring a model to reproduce distributional shape and trial-by-trial change, not merely mean performance.

$$p(\mathbf{x})\propto\exp\!\left(-\tfrac{1}{2}\mathbf{x}^{\top}\mathbf{K}\mathbf{x}\right),\qquad \rho_{ij\cdot\text{rest}}=-\frac{K_{ij}}{\sqrt{K_{ii}K_{jj}}}$$

上式中 $\mathbf{K}$ 為精度矩陣，即共變異矩陣的逆矩陣，其非對角元素經正規化後給出控制其餘所有節點後的偏相關，邊不存在即代表條件獨立。實務上以圖形 LASSO 加上擴展貝葉斯資訊準則挑選稀疏程度，避免把每個微小偏相關都畫成邊；但正則化同時帶來收縮偏差，邊權重不可當作無偏效應量直接比較，更不可把橫斷面網絡的中心性讀成干預靶點的證據，因為中心節點可能只是測量最可靠的症狀，或是共同後果而非原因。縱貫網絡與時間序列模型能部分緩解方向問題，卻仍受取樣間隔與未測量混淆的制約。

Here $\mathbf{K}$ is the precision matrix, the inverse covariance matrix, whose normalised off-diagonal entries give partial correlations controlling for all remaining nodes, with an absent edge meaning conditional independence. In practice the graphical LASSO with the extended Bayesian information criterion selects sparsity so that every tiny partial correlation is not drawn as an edge; but regularisation also induces shrinkage bias, so edge weights cannot be compared as unbiased effect sizes, and cross-sectional centrality must not be read as evidence for an intervention target, since a central node may simply be the most reliably measured symptom or a common effect rather than a cause. Longitudinal networks and time-series models partly ease the direction problem yet remain constrained by sampling interval and unmeasured confounding.

$$Q_{t+1}(s,a)=Q_t(s,a)+\alpha\bigl[r_t+\gamma\max_{a'}Q_t(s',a')-Q_{t}(s,a)\bigr],\qquad P(\text{upper})=\frac{1}{1+\exp(-2av/\sigma^2)}$$

上式左邊為強化學習的 Q 學習更新：$\alpha$ 為學習率，$\gamma$ 為折扣因子，括號內為時間差分預測誤差，薩頓與巴托（Sutton and Barto, 2018）系統整理了這類演算法及其在動物與人類學習中的對應；右邊為漂移擴散模型在無偏起點下選擇上邊界的機率，$a$ 為邊界間距、$v$ 為漂移率、$\sigma$ 為擴散係數，拉特克利夫（Ratcliff, 1978）提出此模型後，它成為解釋速度—準確度權衡的標準工具，因為提高邊界同時預測更慢但更準的反應，只調漂移率則預測更快且更準，兩種操弄在反應時分布上留下可區分的指紋。模型比較在此應以參數恢復、模型恢復與後驗預測檢查為準，而非只看哪個模型擬合最佳。

The left expression is the Q-learning update of reinforcement learning: $\alpha$ is the learning rate, $\gamma$ the discount factor, and the bracketed term the temporal-difference prediction error, a family systematised by Sutton and Barto (2018) together with its correspondences in animal and human learning; the right gives the drift diffusion probability of choosing the upper boundary from an unbiased start, with boundary separation $a$, drift rate $v$, and diffusion coefficient $\sigma$, a model introduced by Ratcliff (1978) that became the standard account of the speed–accuracy trade-off because raising the boundary predicts slower but more accurate responses while changing drift predicts faster and more accurate ones, leaving distinguishable fingerprints in reaction-time distributions. Model comparison here should rest on parameter recovery, model recovery, and posterior predictive checks, not merely on which model fits best.

```mermaid
graph LR
    A[失眠 Insomnia] --- B[疲勞 Fatigue]
    B --- C[專注下降 Poor concentration]
    C --- D[自我批評 Self-criticism]
    D --- E[情緒低落 Low mood]
    E --- A
    B --- F[食慾改變 Appetite change]
    E --- F
    C --- G[興趣減退 Anhedonia]
    E --- G
```

```mermaid
stateDiagram-v2
    [*] --> 證據累積 Accumulating
    證據累積 Accumulating --> 上邊界 UpperBoundary: 漂移 drift
    證據累積 Accumulating --> 下邊界 LowerBoundary: 噪音 noise
    上邊界 UpperBoundary --> 反應 Response
    下邊界 LowerBoundary --> 反應 Response
    反應 Response --> [*]
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：潛在實體還是互相作用的網絡 Fundamental Disagreement 1: Latent Entity or Interacting Network

主張潛在變項的一方最強論證是簡約與測量紀律：若十個症狀的共變異可由一個因子加上局部獨立假設充分解釋，引入數十條邊只是把噪音參數化；因素模型還提供不變性檢驗、信度分解與跨研究可比的量尺，臨床與教育決策需要穩定分數而非每批樣本都重畫的圖。主張網絡的一方最強回應是，局部獨立正是待檢驗的理論主張而非免費假設：症狀之間的直接因果關係在臨床上可觀察、可干預，把失眠治好後疲勞與情緒隨之改善，若堅持共同潛因，便須解釋為何干預單一症狀能傳播至其他症狀。博斯布姆（Borsboom, 2017）進一步指出，潛因模型在解釋精神障礙的維持與復發上先天吃虧，因為它把動態回饋壓縮成靜態共變異。

The strongest latent-variable argument is parsimony with measurement discipline: if covariation among ten symptoms is adequately explained by one factor plus local independence, adding dozens of edges merely parameterises noise, and factor models supply invariance testing, reliability decomposition, and comparable scales across studies, while clinical and educational decisions need stable scores rather than a graph redrawn for every sample. The strongest network reply is that local independence is precisely the theoretical claim to be tested, not a free assumption: direct causal relations among symptoms are clinically observable and intervenable, and treating insomnia improves fatigue and mood in turn, which a common-cause account must explain as propagation from a single symptom. Borsboom (2017) adds that latent-cause models are structurally disadvantaged in explaining maintenance and relapse of mental disorders because they compress dynamic feedback into static covariation.

裁決不在口號而在設計：橫斷面資料中兩類模型常近乎等價，真正有區辨力的是縱貫密集測量、干預實驗與預測檢驗——網絡模型應預測症狀傳播的時序與干預的擴散範圍，潛因模型應預測指標在控制因子後不再互相預測未來變化。成熟的研究者會把兩者當作可比較的生成模型，用樣本外預測與參數穩定性說話，而不是把繪圖美學或因子熟悉度當作證據。對學生而言，這場分歧的價值在於示範：統計模型即理論，選模型之前先問自己願意主張世界如何運作。

Adjudication lies in design, not slogans: in cross-sectional data the two model classes are often near-equivalent, and discriminating evidence comes from intensive longitudinal measurement, intervention experiments, and predictive tests, where network models should forecast the timing of symptom spread and the reach of interventions while latent models should forecast that indicators no longer predict one another's future change once the factor is controlled. Mature researchers treat both as comparable generative models and let out-of-sample prediction and parameter stability speak, rather than treating graphical aesthetics or factor familiarity as evidence. For students, the value of the disagreement is demonstrative: a statistical model is a theory, so before choosing one, ask what you are willing to claim about how the world works.

### 根本分歧二：頻率學派門檻還是貝葉斯後驗 Fundamental Disagreement 2: Frequentist Thresholds or Bayesian Posteriors

頻率學派最強論證是誤差控制的客觀性：顯著性檢驗與信賴區間在重複抽樣下有明確的長期性質，不依賴研究者對先驗的品味，在藥物審批與政策決策等需要公共標準的場域，這種可審計性至關重要；貝葉斯方法若容許任意先驗，便可能把結論買進來。貝葉斯一方最強回應是，心理學真正想問的通常是效應有多大、方向多確定、預測多準，這些都是後驗分布直接回答的問題，而 $p$ 值把連續證據切成顯著與不顯著兩類，正是複製危機中「顯著性追逐」的溫床；弱訊息先驗加上敏感度分析，反而比假裝無假設更誠實。瓦根馬克斯等人（Wagenmakers et al., 2018）主張貝葉斯檢驗還能量化支持零假設的證據，這是頻率學派框架難以提供的。

The strongest frequentist argument is objective error control: significance tests and confidence intervals have explicit long-run properties under repeated sampling and do not depend on a researcher's taste in priors, an auditability that matters in drug approval and policy where public standards are required, whereas Bayesian methods that permit arbitrary priors might buy their conclusions. The strongest Bayesian reply is that psychology usually asks how large an effect is, how certain its direction is, and how accurate predictions are, all questions a posterior distribution answers directly, while the $p$-value slices continuous evidence into significant and not, the very hotbed of significance chasing in the replication crisis; weakly informative priors with sensitivity analysis are more honest than pretending to assume nothing. Wagenmakers et al. (2018) add that Bayesian tests can quantify evidence for the null, something the frequentist framework struggles to provide.

兩派的務實交集比修辭對立大得多：預先註冊分析、報告效應量與不確定性、做穩健性檢查、避免依結果挑選模型，這些紀律在兩種框架下同等重要；真正的分歧在於不確定性的詮釋與決策規則，而非計算技術。學生應能用 brms 擬合貝葉斯迴歸並報告後驗區間，也應能說明同一資料的頻率學派區間在重複抽樣意義下如何詮釋，並指出兩者在弱訊息先驗與大樣本下數值接近、詮釋卻不相同。把框架之爭還原為「我需要哪種保證」，比站隊更能提升研究品質。

The pragmatic overlap is far larger than the rhetorical opposition: pre-registering analyses, reporting effect sizes with uncertainty, running robustness checks, and avoiding outcome-dependent model selection matter equally in both frameworks, and the real disagreement concerns interpretation of uncertainty and decision rules rather than computation. Students should be able to fit a Bayesian regression in brms and report posterior intervals, explain how the frequentist interval for the same data is interpreted under repeated sampling, and note that the two agree numerically under weak priors and large samples while differing in meaning. Reducing the framework dispute to which guarantee one needs improves research more than taking sides.

### 根本分歧三：預測至上還是因果識別 Fundamental Disagreement 3: Prediction First or Causal Identification

機器學習一方最強論證是實用主義：若目標是及早識別有輟學風險的學生並提供支援，預測準確率與校準度就是成敗標準，要求每個特徵都有因果詮釋只會拖慢部署；靈活模型還能捕捉線性迴歸錯過的交互作用與非線性，在大資料下優勢明顯。因果推論一方最強回應是，政策問題幾乎總是干預問題——改變課程、增加輔導、調整評核——而預測模型在分布改變時可能崩潰，且會把代理變項與歷史不公寫進決策；珀爾（Pearl, 2009）的因果圖框架迫使研究者明說假設、推導調整集，並區分觀察到 $X$ 與動手設定 $X$ 的差別。沒有識別策略，再準的預測也不能回答「做甚麼才有效」。

The strongest machine-learning argument is pragmatism: if the goal is early identification of students at risk of dropping out so support can be offered, predictive accuracy and calibration are the success criteria, and demanding causal interpretation of every feature only delays deployment, while flexible models capture interactions and nonlinearities that linear regression misses, an advantage that grows with data. The strongest causal reply is that policy questions are almost always intervention questions, changing curricula, adding tutoring, adjusting assessment, and predictive models can collapse under distribution shift while encoding proxy variables and historical inequity into decisions; the causal-graph framework of Pearl (2009) forces researchers to state assumptions, derive adjustment sets, and distinguish observing $X$ from setting $X$. Without an identification strategy, however accurate a prediction, it cannot answer what to do.

$$\text{ATE}=E[Y(1)-Y(0)],\qquad \hat{\tau}_{\text{IV}}=\frac{E[Y\mid Z=1]-E[Y\mid Z=0]}{E[D\mid Z=1]-E[D\mid Z=0]}$$

上式左邊為平均處理效應，即同一批人在接受與不接受處理兩個潛在結果之間的期望差，其中只有一個能被觀察，這正是因果推論的基本問題；右邊為工具變項的 Wald 估計量，以外生工具 $Z$ 對結果與處理的效應之比識別遵從者的局部平均處理效應，前提是工具相關、獨立且只經處理影響結果。自然實驗、斷點迴歸與差異中的差異都屬於同一家族：尋找設計帶來的外生變異，而非在迴歸中盲目加入控制變項，因為控制中介變項會截斷效應、控制碰撞變項會製造虛假關聯，DAG 的價值正在於事前判定哪些變項該調整、哪些絕對不能碰。預測與因果並非敵人，成熟流程是先以預測找風險、再以因果設計驗證干預，兩步缺一不可。

The left expression is the average treatment effect, the expected difference between the two potential outcomes for the same people under treatment and control, only one of which is observable, the fundamental problem of causal inference; the right is the instrumental-variable Wald estimator, identifying the local average treatment effect for compliers from the ratio of the instrument's effects on outcome and treatment, provided the instrument is relevant, independent, and affects the outcome only through treatment. Natural experiments, regression discontinuity, and difference-in-differences belong to the same family: they seek design-based exogenous variation rather than blindly adding controls, because controlling a mediator blocks the effect and controlling a collider manufactures spurious association, and the value of a DAG is deciding in advance which variables to adjust and which never to touch. Prediction and causation are not enemies; the mature workflow uses prediction to find risk and causal design to verify intervention, and neither step can be skipped.

```mermaid
flowchart LR
    Z[工具 Instrument Z] --> D[處理 Treatment D]
    D --> Y[結果 Outcome Y]
    U[未測量混淆 Unmeasured U] --> D
    U --> Y
    D --> M[中介 Mediator M]
    M --> Y
```


## 五個 Deep Dive Five Deep Dives

### Deep Dive 一：從量表發展走完 IRT 全流程 Deep Dive 1: Walking the Full IRT Workflow in Scale Development

假設要發展一份大學生學業倦怠量表，流程不是寫二十條題目、算一個 Cronbach 係數便告完成，而是先界定構念與目標特質範圍、撰寫覆蓋不同難度位置的題目、進行認知訪談確認受試者理解一致，再以試測資料檢查單維性、局部獨立與項目擬合。單維性可用平行分析與雙因子模型評估，局部獨立違反常源於題幹重疊或子構面未被建模，項目擬合差則提示題目可能量到其他構念或措辭含混；刪除題目應同時依據統計證據與內容覆蓋，否則量表會變成只量最容易量的那一小塊構念。接著檢驗差異項目功能與測量不變性，確認跨性別、跨年級比較站得住腳，最後以測驗訊息函數報告精度隨特質水平變化的全貌，而非只報告單一信度數字。

Developing a university academic-burnout scale is not writing twenty items and computing one Cronbach coefficient; it begins by defining the construct and target trait range, drafting items covering different difficulty locations, and running cognitive interviews to confirm consistent interpretation, then checking unidimensionality, local independence, and item fit in pilot data. Unidimensionality can be assessed with parallel analysis and bifactor models, local dependence often stems from overlapping stems or unmodelled subfacets, and poor item fit suggests the item measures another construct or is ambiguously worded; item deletion must weigh statistical evidence against content coverage, lest the scale measure only the easiest slice of the construct. Differential item functioning and measurement invariance are then tested so comparisons across gender and year of study stand up, and precision is reported through the test information function across the trait range rather than as a single reliability number.

電腦化適性測驗把這套流程推向部署：題庫中每題的難度與區辨度已校準，系統由先驗出發、每答一題便以貝葉斯方法更新特質後驗、挑選訊息量最大的下一題、直至後驗標準誤低於門檻或題數上限。適性測驗的公平性不來自每人答同一批題，而來自每人的特質估計精度相當且題庫無差異項目功能，這正是測量模型思維取代「同卷即公平」直覺的典型例子。實務限制包括題庫曝光控制、內容平衡約束與校準樣本代表性，若校準樣本只來自一所大學，參數搬到其他院校時必須重新驗證，不能假設題目參數是自然常數。

Computerized adaptive testing carries this workflow into deployment: every bank item has calibrated difficulty and discrimination, the system starts from a prior, updates the trait posterior by Bayesian methods after each answer, selects the most informative next item, and stops when the posterior standard error falls below a threshold or an item cap is reached. Fairness in adaptive testing comes not from everyone answering identical items but from comparable estimation precision for everyone and a bank free of differential item functioning, a textbook case of measurement-model thinking replacing the intuition that identical papers mean fairness. Practical constraints include item-exposure control, content-balancing rules, and representativeness of the calibration sample; parameters calibrated at one university must be revalidated before transport to others, because item parameters are not constants of nature.

```mermaid
mindmap
  root((IRT 量表發展 Scale development))
    構念界定 Construct definition
    題目撰寫 Item writing
    認知訪談 Cognitive interviews
    試測 Pilot testing
      單維性 Unidimensionality
      局部獨立 Local independence
      項目擬合 Item fit
    公平性 Fairness
      DIF 檢驗 DIF testing
      測量不變性 Invariance
    部署 Deployment
      訊息函數 Information function
      適性測驗 Adaptive testing
```

### Deep Dive 二：貝葉斯迴歸的完整工作流 Deep Dive 2: The Complete Bayesian Regression Workflow

以 brms 擬合貝葉斯迴歸的正確順序是先寫生成模型、做先驗預測檢查、再看資料擬合、做後驗預測檢查、最後以留一法交叉驗證比較競爭模型，而不是把公式丟進軟件、讀出可信區間便寫結論。先驗預測檢查模擬「若先驗為真，資料會長甚麼樣」，若模擬出的焦慮分數大量超出量表範圍，先驗便太寬；後驗預測檢查則模擬「若模型為真，複製資料與實際資料差多少」，系統性偏差指出似然或連結函數選錯，例如計數資料誤用常態模型、零膨脹未被處理。麥克爾里思（McElreath, 2020）把這套流程稱為科學工作流而非統計儀式，因為每一步都在問模型是否仍配得上資料。

The correct order for Bayesian regression in brms is to write the generative model, run prior predictive checks, fit the data, run posterior predictive checks, and compare rival models by leave-one-out cross-validation, not to throw a formula into software and read off a credible interval. Prior predictive checks simulate what data would look like if the prior were true; if simulated anxiety scores mostly fall outside the scale range, the prior is too wide. Posterior predictive checks simulate replicated data under the fitted model and compare them with actual data, where systematic discrepancy indicts the likelihood or link, such as a normal model for counts or unhandled zero inflation. McElreath (2020) calls this a scientific workflow rather than a statistical ritual because every step asks whether the model still deserves the data.

層級結構讓貝葉斯迴歸在心理學中格外有用：學生巢狀於學校時，各校截距與斜率以部分匯聚估計，小樣本學校的極端估計被合理收縮，不確定性也誠實地反映在後驗寬度中；多重比較不再需要事後校正，因為階層先驗本身已對極端值施加紀律。報告時應給出後驗中位數、可信區間、效應方向的後驗機率與實際意義區域的比較，並交代先驗、抽樣診斷與敏感度分析，讓讀者能判斷結論有多少來自資料、多少來自假設。JASP 的預設分析適合教學與快速檢查，但正式研究應以可重跑的程式碼記錄全部設定，因為點選介面的歷史難以審計。

Hierarchical structure makes Bayesian regression especially valuable in psychology: with students nested in schools, school intercepts and slopes are estimated by partial pooling, extreme estimates from small schools are sensibly shrunk, and uncertainty is honestly reflected in posterior width; multiple comparisons need no post-hoc correction because the hierarchical prior itself disciplines extremes. Reporting should give posterior medians, credible intervals, posterior probability of direction, and comparison with a region of practical equivalence, together with priors, sampling diagnostics, and sensitivity analyses, so readers can judge how much of the conclusion comes from data and how much from assumptions. Default analyses in JASP suit teaching and quick checks, but formal research should record all settings in rerunnable code, because click histories are hard to audit.

### Deep Dive 三：機器學習的驗證紀律 Deep Dive 3: Validation Discipline in Machine Learning

心理學機器學習研究最常見的失敗不是演算法太弱，而是驗證設計太寬鬆：隨機切分重複測量資料讓同一受試者同時出現在訓練與測試集、特徵工程在切分前完成、超參數在測試集上挑選、只報告準確率而不報告校準與基率。正確做法是先定義部署情境——預測新學生、未來學期還是新學校——再讓切分方式模仿該情境，群組切分、時間切分與巢狀交叉驗證分別對應這三種泛化主張；前處理步驟必須封裝在管線內、只在訓練折上擬合，scikit-learn 的 Pipeline 正是為此設計。詹姆斯等人（James et al., 2021）強調，測試誤差的估計一旦被用來挑模型，便不再是無偏估計，必須再留一層外層驗證或獨立測試集。

The commonest failure in psychological machine learning is not weak algorithms but lax validation: random splits of repeated-measures data place the same participant in training and test sets, feature engineering is done before splitting, hyperparameters are chosen on the test set, and accuracy is reported without calibration or base rates. The correct approach defines the deployment setting first, predicting new students, a future term, or a new school, and lets the split mimic that setting, with group splits, temporal splits, and nested cross-validation corresponding to those three generalisation claims; preprocessing must be encapsulated in a pipeline fitted only on training folds, exactly what scikit-learn Pipelines are for. James et al. (2021) stress that once a test-error estimate is used to choose a model it is no longer unbiased, so an outer validation layer or an independent test set is required.

隨機森林與支援向量機各有適用邊界：前者在表格資料、混合型變項與交互作用下穩健，且幾乎不需調參，但機率校準常需額外處理，特徵重要性在相關特徵間會被稀釋；後者在小樣本、高維度與清晰間隔時表現出色，卻對尺度與超參數敏感。神經網絡在影像、語音與文本等非結構化資料上優勢明顯，但在數百人的問卷資料上通常輸給正則化迴歸與集成樹，因為參數數目遠超資料能支撐的程度。選演算法前先問樣本量、資料型態、部署約束與可詮釋性要求，並以簡單基準模型——多數類別、邏輯斯迴歸、彈性網絡——作為必須擊敗的門檻，擊敗不了基準的複雜模型沒有部署價值。

Random forests and support vector machines have distinct domains: the former are robust with tabular data, mixed variable types, and interactions and need little tuning, but probability calibration often needs extra work and feature importance is diluted among correlated features; the latter excel with small samples, high dimensions, and clear margins yet are sensitive to scaling and hyperparameters. Neural networks dominate unstructured data such as images, audio, and text but usually lose to regularised regression and ensemble trees on questionnaire data from a few hundred people, because parameter counts far exceed what the data can support. Before choosing an algorithm, ask about sample size, data type, deployment constraints, and interpretability requirements, and set simple baselines, majority class, logistic regression, elastic net, as thresholds that must be beaten; a complex model that cannot beat its baseline has no deployment value.

### Deep Dive 四：網絡估計的穩定性與詮釋邊界 Deep Dive 4: Stability and Interpretation Limits in Network Estimation

估計心理網絡的標準流程是先決定節點——題目、症狀還是構念分數——再以正則化高斯圖模型或混合圖模型估計邊，最後以自助法檢查邊權重與中心性排序的穩定性。艾普斯坎普等人（Epskamp et al., 2018）建議報告相關穩定性係數，若中心性排序在抽掉小比例樣本後便大幅改變，任何「核心症狀」的宣稱都站不住腳；邊的信賴區間通常寬得驚人，提醒讀者網絡圖的視覺清晰度遠高於統計確定性。節點選擇本身是理論決定：把高度重疊的題目同時放入會製造人造強邊，把構念總分與其組成題目混放則犯了部分—整體重疊的錯誤，這些問題無法靠更大的樣本自動解決。

The standard workflow for estimating a psychological network is to decide the nodes, items, symptoms, or construct scores, estimate edges with a regularised Gaussian or mixed graphical model, and check the stability of edge weights and centrality rankings by bootstrapping. Epskamp et al. (2018) recommend reporting the correlation-stability coefficient; if centrality rankings change drastically when a small fraction of the sample is dropped, any claim about a core symptom collapses, and edge confidence intervals are usually soberingly wide, reminding readers that a network plot's visual clarity far exceeds its statistical certainty. Node selection is itself a theoretical decision: including highly overlapping items manufactures artificial strong edges, and mixing a construct total with its constituent items commits part–whole overlap, problems no larger sample fixes automatically.

詮釋邊界必須寫進結論而非腳註：橫斷面網絡描述的是群體層次的條件關聯，不能直接推論個體內動態，因為群體結構與個體結構在非遍歷系統中可以完全不同；中心性高不代表干預該節點最有效，橋樑症狀的宣稱更需要縱貫或實驗證據支持。縱貫網絡以向量自迴歸估計時間滯後效應，能區分同時間關聯與預測關係，但結果對取樣間隔極為敏感，每日測量與每週測量可能給出不同方向的效應。成熟的網絡研究因此把圖當作假設生成器與模型比較對象，與因素模型、動態模型同場競技，而不是把圖本身當作發現。

Interpretation limits belong in the conclusion, not a footnote: a cross-sectional network describes group-level conditional associations and cannot directly imply within-person dynamics, because group and individual structures can differ completely in non-ergodic systems; high centrality does not mean intervening on that node works best, and bridge-symptom claims need longitudinal or experimental support. Longitudinal networks estimate lagged effects with vector autoregression and separate contemporaneous from predictive relations, but results are highly sensitive to sampling interval, with daily and weekly measurement potentially yielding effects in different directions. Mature network research therefore treats the graph as a hypothesis generator and a competitor against factor and dynamic models, not as the discovery itself.

### Deep Dive 五：開放科學是方法的一部分 Deep Dive 5: Open Science Is Part of the Method

複製危機揭示的問題不是個別研究者的品格，而是激勵結構：顯著結果較易出版、分析彈性巨大、陰性結果沉入檔案抽屜，於是文獻系統性地高估效應。諾塞克等人（Nosek et al., 2015）主持的大型複製計劃發現，心理學期刊中許多效應在重複時大幅縮水或消失，推動了預先註冊、開放資料、開放材料與註冊報告等改革。預先註冊在看資料前公開登記假設、取樣計劃與分析策略，把探索性與驗證性分析分開；註冊報告更進一步，在結果未明前先審查研究問題與設計，通過後原則上接受發表，切斷「結果決定出版」的誘因。香港與國際學界的開放科學倡議，包括大學圖書館的資料管理服務與學科儲存庫，都在把這些實踐從個人美德變成基礎設施。

The replication crisis exposed not individual character but incentive structure: significant results publish more easily, analytic flexibility is enormous, and null results sink into file drawers, so the literature systematically overstates effects. The large replication project led by Nosek et al. (2015) found many effects in psychology journals shrinking drastically or vanishing on repetition, spurring pre-registration, open data, open materials, and registered reports. Pre-registration publicly records hypotheses, sampling plans, and analysis strategies before data are seen, separating exploratory from confirmatory analysis; registered reports go further, reviewing the question and design before results exist and accepting in principle, severing the incentive for results to determine publication. Open-science initiatives in Hong Kong and internationally, including university library data services and disciplinary repositories, are turning these practices from personal virtue into infrastructure.

開放實踐與本章每個方法都直接相連：貝葉斯分析要公開先驗與程式碼、機器學習要公開切分種子與管線、網絡分析要報告正則化設定與穩定性、SEM 要交代修正路徑的加入順序、IRT 要公開題庫參數與校準樣本。課程的研究項目因此應以可重現報告為交付標準：資料字典、分析程式碼、軟體版本、隨機種子與決策日誌齊全，讓同學能一鍵重跑並得到相同數字。可重現不等於正確——錯誤的設計可以完美重現——但不可重現的研究連被糾正的機會都沒有，這是開放科學作為方法論底線的理由。

Open practices connect directly to every method in this chapter: Bayesian analyses disclose priors and code, machine learning discloses split seeds and pipelines, network analysis reports regularisation settings and stability, SEM accounts for the order in which modification paths were added, and IRT publishes item parameters and the calibration sample. The course research project should therefore be delivered as a reproducible report with a data dictionary, analysis code, software versions, random seeds, and a decision log, so classmates can rerun it in one step and obtain identical numbers. Reproducible does not mean correct, since a flawed design can reproduce perfectly, but irreproducible research cannot even be corrected, which is why open science is a methodological floor.

```mermaid
gantt
    title 研究項目時程 Research project timeline
    dateFormat YYYY-MM-DD
    section 設計 Design
    問題與 DAG Question and DAG :a1, 2026-09-01, 14d
    預先註冊 Pre-registration :a2, after a1, 7d
    section 分析 Analysis
    資料清理 Data cleaning :b1, after a2, 14d
    建模與診斷 Modelling :b2, after b1, 21d
    section 報告 Reporting
    可重現報告 Reproducible report :c1, after b2, 14d
    課堂報告 Presentation :c2, after c1, 7d
```


## 十個深度問題 Ten Deep Questions

1. **深度問題 1**：為何同一總分在不同題組下不能直接比較？IRT 如何用項目參數與訊息函數解決，又付出甚麼假設代價？ / Why can identical total scores on different item sets not be compared directly, how do IRT item parameters and information functions solve this, and at what assumption cost?
2. **深度問題 2**：差異項目功能與測量不變性有何異同？統計上顯著的 DIF 為何不等於量表偏誤？ / How do differential item functioning and measurement invariance differ, and why does statistically significant DIF not equal scale bias?
3. **深度問題 3**：學生巢狀於學校時忽略層級結構會如何扭曲標準誤與效應詮釋？部分匯聚如何同時處理小群組極端估計？ / How does ignoring nesting of students in schools distort standard errors and interpretation, and how does partial pooling handle extreme small-group estimates?
4. **深度問題 4**：SEM 擬合良好為何不能證明因果方向？等價模型與修正指數如何製造循環論證？ / Why does good SEM fit not prove causal direction, and how do equivalent models and modification indices create circularity?
5. **深度問題 5**：先驗是主觀污染還是模型的一部分？如何用先驗與後驗預測檢查及敏感度分析使貝葉斯結論可審計？ / Is the prior subjective contamination or part of the model, and how do prior and posterior predictive checks plus sensitivity analysis make Bayesian conclusions auditable?
6. **深度問題 6**：交叉驗證估計的究竟是甚麼？資料洩漏與在測試集上調參如何使報告準確率系統性膨脹？ / What exactly does cross-validation estimate, and how do data leakage and tuning on the test set systematically inflate reported accuracy?
7. **深度問題 7**：隨機森林指出某變項最能預測輟學，為何不能推出干預該變項能減少輟學？預測與因果之間還缺甚麼？ / Why does a random forest identifying the best predictor of dropout not imply that intervening on it reduces dropout, and what is missing between prediction and causation?
8. **深度問題 8**：橫斷面網絡的中心性為何不能直接指定干預靶點？需要甚麼設計才能支持症狀傳播的主張？ / Why can cross-sectional network centrality not directly nominate intervention targets, and what designs can support symptom-spread claims?
9. **深度問題 9**：漂移擴散模型如何用反應時分布區分「更謹慎」與「處理更快」？參數恢復與模型恢復在計算建模中扮演甚麼角色？ / How does the drift diffusion model use reaction-time distributions to distinguish greater caution from faster processing, and what roles do parameter and model recovery play?
10. **深度問題 10**：預先註冊與註冊報告分別切斷哪一種激勵扭曲？為何可重現不等於正確，卻仍是方法論底線？ / Which incentive distortions do pre-registration and registered reports each sever, and why is reproducibility a methodological floor even though it does not imply correctness?

## 詳解 Detailed Solutions

### 詳解 1

總分把每題等權相加，預設所有題目難度與區辨力相同且量尺間距相等，但答對五道難題與答對五道易題所反映的特質水平顯然不同，不同題組的總分更不在同一量尺上。IRT 以項目特徵曲線把作答機率寫成特質與項目參數的函數，經校準後不同題組的特質估計落在共同量尺，訊息函數進一步指出每個特質區段的測量精度，適性測驗正是據此選題。代價是單維性、局部獨立與參數不變性等假設必須成立且被檢驗，校準樣本不具代表性時參數亦不可搬運；換言之，IRT 用可檢驗的假設換取可比性，而總分只是把假設藏起來。

A total score weights every item equally, presuming identical difficulty, discrimination, and equal intervals, yet answering five hard items and five easy items clearly reflect different trait levels, and totals from different item sets are not even on the same scale. IRT writes response probability as a function of trait and item parameters through item characteristic curves, placing trait estimates from different item sets on a common scale after calibration, while the information function shows measurement precision at each trait region and drives adaptive item selection. The cost is that unidimensionality, local independence, and parameter invariance must hold and be tested, and parameters do not transport from unrepresentative calibration samples; IRT trades testable assumptions for comparability, whereas the total score merely hides its assumptions.

### 詳解 2

DIF 在題目層次檢驗同等特質下群組作答機率是否不同，測量不變性在因素模型層次檢驗載荷與截距等參數是否跨群組等值，兩者是同一公平性問題在不同建模傳統中的表述，前者定位到具體題目，後者決定潛在平均數能否比較。顯著 DIF 只說明差異超出抽樣波動，來源可能是題幹文化熟悉度等構念無關因素，也可能是構念本身在群組間的真實多維差異；是否構成偏誤須結合內容審查、效應大小與對總分的實際影響判斷。自動刪除所有 DIF 題目可能損害內容覆蓋，正確流程是統計篩檢、專家審查、影響評估三步並行。

DIF tests at item level whether groups with equal trait differ in response probability, while measurement invariance tests at factor-model level whether loadings and intercepts are equal across groups; they express the same fairness question in different modelling traditions, the former localising specific items and the latter deciding whether latent means can be compared. Significant DIF only shows a difference beyond sampling fluctuation, whose source may be construct-irrelevant features such as cultural familiarity in the stem or genuine multidimensional construct differences between groups; whether it constitutes bias requires content review, effect size, and actual impact on total scores. Automatically deleting every DIF item can damage content coverage, so the correct workflow combines statistical screening, expert review, and impact assessment.

### 詳解 3

同一學校的學生共享教師、資源與同儕環境，觀測彼此相關，有效樣本量小於人數，忽略巢狀會低估標準誤、誇大顯著性，並可能把學校層次的組成效應誤讀為個人層次效應，甚至出現辛普森悖論式的方向逆轉。多層次模型以隨機截距與斜率分解各層變異，貝葉斯部分匯聚再讓各群組參數向整體分布收縮，收縮程度由群組資料量與群組間變異自動決定：小學校的極端平均被拉回合理範圍，大學校則主要由自身資料說話。這同時是估計穩定化與誠實不確定性的來源，因為收縮後的後驗區間反映了借用資訊的程度。

Students in the same school share teachers, resources, and peer environments, so observations are correlated and the effective sample size is smaller than the headcount; ignoring nesting understates standard errors, exaggerates significance, and can misread school-level compositional effects as individual effects, even reversing direction in Simpson-like fashion. Multilevel models decompose variation across levels with random intercepts and slopes, and Bayesian partial pooling shrinks group parameters toward the overall distribution by an amount determined automatically by group data volume and between-group variation: extreme means from small schools are pulled to a reasonable range while large schools speak mainly through their own data. This is simultaneously stabilisation and honest uncertainty, because shrunken posterior intervals reflect how much information was borrowed.

### 詳解 4

SEM 擬合指標比較模型蘊含的共變異矩陣與觀察共變異矩陣，許多方向相反或結構不同的模型蘊含完全相同的共變異，即等價模型，擬合再好也無法在它們之間裁決；因果方向來自設計、時間順序與理論，而非擬合統計量。修正指數按樣本殘差建議加路徑，逐條加入等於用同一批資料既生成又檢驗假設，擬合改善可能只是擬合噪音，跨樣本時往往消失。防範方法是事前以理論與 DAG 定模型、把修正視為探索並在新樣本驗證、報告全部嘗試過的模型而非只報告最終版。

SEM fit indices compare the model-implied covariance matrix with the observed one, and many models with opposite directions or different structures imply identical covariances, the equivalent-models problem, so no fit value can adjudicate among them; causal direction comes from design, temporal order, and theory, not fit statistics. Modification indices suggest paths from sample residuals, and adding them one by one uses the same data to generate and test hypotheses, so fit improvement may be fitting noise that vanishes in new samples. Safeguards are fixing the model in advance from theory and DAGs, treating modifications as exploration to be validated on fresh data, and reporting all models tried rather than only the final one.

### 詳解 5

先驗是模型的一部分，因為任何估計都對參數合理範圍作了假設，頻率學派的無約束估計等於默許無限大的效應同樣合理，這在心理學中通常不成立；把假設寫成先驗反而使其可見、可爭論、可檢驗。可審計性來自三件套：先驗預測檢查確認先驗生成的資料落在合理範圍，後驗預測檢查確認模型能重現實際資料的關鍵特徵，敏感度分析報告換用更寬或更窄先驗時結論移動多少。若結論在合理先驗範圍內穩定，證據主要來自資料；若高度敏感，誠實結論是資料尚不足以裁決，這本身就是有價值的發現而非失敗。

The prior is part of the model because every estimate assumes something about the reasonable parameter range, and unconstrained frequentist estimation implicitly permits infinitely large effects as equally plausible, usually false in psychology; writing the assumption as a prior makes it visible, contestable, and testable. Auditability comes from a trio: prior predictive checks confirm the prior generates data in a reasonable range, posterior predictive checks confirm the model reproduces key features of actual data, and sensitivity analysis reports how far conclusions move under wider or narrower priors. If conclusions are stable across reasonable priors, evidence comes mainly from data; if highly sensitive, the honest conclusion is that data cannot yet adjudicate, itself a valuable finding rather than a failure.

### 詳解 6

交叉驗證估計的是模型訓練程序在未見資料上的期望表現，而非某個已擬合模型的固定屬性，因為每一折都重新訓練，估計對象是整個管線，包括前處理與超參數挑選。資料洩漏讓測試資訊提前進入訓練，例如先在全樣本挑特徵再切分，模型等於已看過答案的線索；用測試集挑超參數則把測試集變成訓練集的一部分，報告的誤差是多次嘗試中的最小值，必然樂觀。巢狀交叉驗證把調參與評估分層，獨立測試集只在最後用一次，群組與時間切分確保驗證模仿部署，缺了這些紀律，準確率數字只是自我安慰。

Cross-validation estimates the expected performance of a model-training procedure on unseen data, not a fixed property of one fitted model, because each fold retrains, so the estimand is the whole pipeline including preprocessing and hyperparameter selection. Data leakage lets test information enter training early, as when features are selected on the full sample before splitting, so the model has seen clues to the answers; tuning hyperparameters on the test set makes the test set part of training, and the reported error is the minimum over many tries, necessarily optimistic. Nested cross-validation separates tuning from evaluation, an independent test set is used once at the end, and group or temporal splits make validation mimic deployment; without this discipline, accuracy figures are self-consolation.

### 詳解 7

預測模型利用的是關聯結構，最能預測輟學的變項可能是結果的代理、共同原因的指標，甚至是輟學過程的早期症狀，干預它未必改變輟學本身，正如遮住溫度計不能退燒。從預測走向干預還缺三樣東西：明確的因果圖與識別策略，說明調整哪些混淆、避開哪些碰撞與中介；干預本身的可操作定義，確保「改變該變項」有具體對應的政策；以及在分布改變下仍成立的證據，最好來自實驗或自然實驗。預測的正當用途是風險分層與資源分配，干預效應則須由因果設計另行驗證，兩步混為一談是應用研究最昂貴的錯誤。

A predictive model exploits associational structure, and the best predictor of dropout may be a proxy for the outcome, an indicator of a common cause, or an early symptom of the dropout process, so intervening on it need not change dropout itself, just as covering a thermometer does not reduce fever. Moving from prediction to intervention still requires three things: an explicit causal graph and identification strategy stating which confounders to adjust and which colliders and mediators to avoid; an operational definition of the intervention so that changing the variable corresponds to a concrete policy; and evidence that survives distribution shift, ideally from experiments or natural experiments. Prediction legitimately serves risk stratification and resource allocation, while intervention effects must be verified by causal design, and conflating the two steps is the most expensive error in applied research.

### 詳解 8

橫斷面網絡的邊是控制其餘節點後的偏相關，中心性彙總這些關聯的強度與位置，但關聯不含方向，中心節點可能是原因、結果、共同後果或測量最可靠的症狀，干預它未必傳播至其他節點；此外群體層次結構不能自動推論個體內動態，非遍歷系統中兩者可以完全不同。支持症狀傳播需要時間或干預證據：密集縱貫測量以時間滯後模型檢驗先後關係，實驗操弄單一症狀觀察其餘症狀變化，或以個體層次時間序列估計個人網絡。艾普斯坎普等人（Epskamp et al., 2018）的穩定性檢查是最低門檻，連排序都不穩定的中心性更無資格指定靶點。

Edges in a cross-sectional network are partial correlations controlling for remaining nodes, and centrality summarises their strength and position, but associations carry no direction, so a central node may be a cause, an effect, a common consequence, or merely the most reliably measured symptom, and intervening on it need not propagate; moreover group-level structure does not automatically imply within-person dynamics, which can differ completely in non-ergodic systems. Supporting symptom spread requires temporal or interventional evidence: intensive longitudinal measurement with lagged models testing precedence, experimental manipulation of one symptom while observing others, or person-specific networks from individual time series. The stability checks of Epskamp et al. (2018) are the minimum threshold, and centrality whose ranking is unstable is doubly unqualified to nominate targets.

### 詳解 9

漂移擴散模型把選擇與反應時寫成同一累積過程的兩個輸出：邊界間距代表謹慎程度，提高邊界使反應更慢但更準，且正確與錯誤反應時分布同時拉長；漂移率代表證據品質，提高漂移使反應更快且更準，分布形狀的改變方式與邊界操弄可區分。只比較平均反應時與正確率無法分開這兩種機制，聯合擬合完整分布才有區辨力，這正是拉特克利夫（Ratcliff, 1978）模型的理論價值。參數恢復以已知參數模擬資料再擬合，確認估計能還原真值；模型恢復以各競爭模型模擬資料再互相擬合，確認比較程序能選出正確的生成模型，兩者缺席時，最佳擬合可能只是不可識別參數的假象。

The drift diffusion model writes choice and reaction time as two outputs of one accumulation process: boundary separation represents caution, and raising it makes responses slower but more accurate while stretching both correct and error reaction-time distributions; drift rate represents evidence quality, and raising it makes responses faster and more accurate, changing distributional shape in ways distinguishable from boundary manipulation. Comparing only mean reaction time and accuracy cannot separate these mechanisms, whereas jointly fitting full distributions can, which is the theoretical value of the model of Ratcliff (1978). Parameter recovery simulates data from known parameters and refits to confirm estimates recover truth; model recovery simulates from each rival model and cross-fits to confirm the comparison procedure selects the true generator; without both, best fit may be an artefact of unidentified parameters.

### 詳解 10

預先註冊切斷的是分析彈性被結果牽引的扭曲：假設、取樣與分析策略在看資料前公開登記，事後偏離必須申報，探索性發現不能偽裝成驗證性證據。註冊報告切斷的是出版決定被結果牽引的扭曲：問題與設計在結果未明前通過審查並獲原則接受，陰性結果與陽性結果有同等出版機會，檔案抽屜問題隨之緩解。諾塞克等人（Nosek et al., 2015）的複製證據顯示，缺乏這些約束的文獻效應系統性膨脹。可重現只保證他人能重跑得到相同數字，錯誤設計與錯誤理論照樣可以完美重現；但不可重現的研究連錯誤都無法定位與糾正，因此它是底線而非天花板，正確性還需設計品質與理論檢驗共同保證。

Pre-registration severs the distortion of analytic flexibility being pulled by results: hypotheses, sampling, and analysis strategies are publicly recorded before data are seen, deviations must be declared, and exploratory findings cannot masquerade as confirmatory evidence. Registered reports sever the distortion of publication decisions being pulled by results: question and design are reviewed and accepted in principle before outcomes exist, so null and positive results have equal publication chances and the file-drawer problem eases. The replication evidence of Nosek et al. (2015) shows effect inflation in literature lacking these constraints. Reproducibility only guarantees that others can rerun and obtain identical numbers, and flawed designs and theories reproduce perfectly; but irreproducible research cannot even have its errors located and corrected, making reproducibility a floor rather than a ceiling, with correctness additionally requiring design quality and theoretical testing.

## 結語 Conclusion

本章把 PSYC4010 的方法清單重組為一條推理鏈：先問測量是否成立，再問結構如何嵌套與變化，繼而以貝葉斯分布誠實表達不確定性，以交叉驗證紀律約束預測主張，以網絡與過程模型挑戰潛因預設，以因果設計回答干預問題，最後以開放實踐保證全部結論可被檢查與糾正。學生完成研究項目時，應能為每個模型選擇寫出假設、診斷、替代模型與結論邊界，並以可重跑的程式碼交付；能做到這一點，量化與計算方法便不再是課程表上的專題名稱，而是心理學家日常推理的一部分。下一代方法的名稱會變，這套紀律不會。

This chapter reorganises the PSYC4010 method list into a chain of reasoning: ask first whether measurement holds, then how structure nests and changes, express uncertainty honestly with Bayesian distributions, discipline predictive claims with cross-validation, challenge latent-cause defaults with network and process models, answer intervention questions with causal design, and finally guarantee through open practices that every conclusion can be checked and corrected. On completing the research project, students should be able to state assumptions, diagnostics, rival models, and conclusion boundaries for every modelling choice and deliver rerunnable code; once that is habitual, quantitative and computational methods are no longer a special-topics label on a timetable but part of a psychologist's daily reasoning. The names of the next generation of methods will change; this discipline will not.

## 附錄：軟件與自查清單 Appendix: Software and Self-Check

| 任務 Task | R | Python | 其他 Other |
|---|---|---|---|
| IRT 項目反應 | mirt | py-irt | Mplus |
| SEM 結構方程 | lavaan | semopy | Mplus |
| MLM 多層次 | lme4 | statsmodels | Mplus |
| 貝葉斯迴歸 | brms | PyMC | JASP / Stan |
| 機器學習 | tidymodels | scikit-learn | — |
| 正則化迴歸 | glmnet | scikit-learn | — |
| 網絡分析 | qgraph / bootnet | networkx | JASP |
| 漂移擴散 | RWiener | HDDM | — |
| 因果圖 | dagitty | dowhy | DAGitty 網頁版 |
| 可重現報告 | Quarto / rmarkdown | Jupyter | Git 版本控制 |

軟件選擇應服從可重現與診斷完整性，而非介面熟悉度：能輸出程式碼、記錄版本與隨機種子、提供收斂與擬合診斷的工具，優先於只能點選而無法審計的流程。原大綱列出的 lavaan、lme4、brms、qgraph、glmnet、scikit-learn、PyMC、Mplus 與 JASP 覆蓋本章全部方法，學生至少應精通其中一條完整鏈——例如以 R 完成 IRT、SEM 與貝葉斯迴歸，或以 Python 完成機器學習與計算建模——並能閱讀另一條鏈的輸出，因為合作研究中跨工具核對結果是發現程式錯誤最有效的方法之一。

Software choice should serve reproducibility and diagnostic completeness rather than interface familiarity: tools that emit code, record versions and random seeds, and provide convergence and fit diagnostics outrank click-only workflows that cannot be audited. The lavaan, lme4, brms, qgraph, glmnet, scikit-learn, PyMC, Mplus, and JASP listed in the original outline cover every method in this chapter, and students should master at least one complete chain, for example IRT, SEM, and Bayesian regression in R or machine learning and computational modelling in Python, while being able to read output from the other chain, because cross-tool verification in collaborative research is among the most effective ways to catch programming errors.

- [ ] 能擬合雙參數 IRT 模型並詮釋難度、區辨度與訊息函數 / Fit a two-parameter IRT model and interpret difficulty, discrimination, and information
- [ ] 能檢驗 DIF 與測量不變性並判斷實際影響 / Test DIF and measurement invariance and judge practical impact
- [ ] 能以 brms 進行貝葉斯迴歸並報告診斷 / Conduct Bayesian regression in brms and report diagnostics
- [ ] 能以巢狀交叉驗證評估隨機森林且無資料洩漏 / Evaluate a random forest with nested cross-validation and no leakage
- [ ] 能估計心理網絡並報告穩定性 / Estimate a psychological network and report stability
- [ ] 能比較漂移擴散與強化學習模型並做參數恢復 / Compare drift diffusion and reinforcement learning models with parameter recovery
- [ ] 能以 DAG 推導調整集並指出不可控制的變項 / Derive an adjustment set from a DAG and identify variables not to control
- [ ] 能交付預先註冊、可重跑的項目報告 / Deliver a pre-registered, rerunnable project report

自查清單的每一項都對應原大綱的自我檢核問題——擬合 IRT、貝葉斯迴歸、隨機森林、網絡估計與預先註冊討論——並補上不變性、計算模型與因果圖三項，使清單覆蓋全章方法鏈。勾選標準不是「跑得出結果」，而是能向同學解釋假設、診斷與結論邊界，並讓對方重跑程式碼得到相同數字；達不到這個標準的項目，應回到相應的心智模型與詳解重讀，再以新資料練習一次。方法學習的終點不是收藏工具，而是面對陌生問題時能冷靜地問：這是測量、結構、不確定性、預測、系統、過程還是干預問題？

Every item on the checklist corresponds to the original outline's self-check questions, fitting IRT, Bayesian regression, random forests, network estimation, and discussing pre-registration, supplemented by invariance, computational models, and causal graphs so the list covers the chapter's full method chain. The ticking standard is not obtaining output but explaining assumptions, diagnostics, and conclusion boundaries to a classmate who can rerun the code and obtain identical numbers; items falling short of that standard should send the reader back to the corresponding mental model and detailed solution, then to fresh practice data. The endpoint of method learning is not collecting tools but calmly asking, before an unfamiliar problem, whether it is a question of measurement, structure, uncertainty, prediction, system, process, or intervention.

## 參考文獻 References

- Borsboom, D. (2017). A network theory of mental disorders. *World Psychiatry*, *16*(1), 5–13.
- Breiman, L. (2001). Random forests. *Machine Learning*, *45*(1), 5–32.
- Epskamp, S., Borsboom, D., & Fried, E. I. (2018). Estimating psychological networks and their accuracy: A tutorial paper. *Behavior Research Methods*, *50*(1), 195–212.
- Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian data analysis* (3rd ed.). CRC Press.
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An introduction to statistical learning: With applications in R* (2nd ed.). Springer.
- Kline, R. B. (2016). *Principles and practice of structural equation modeling* (4th ed.). Guilford Press.
- Lord, F. M. (1980). *Applications of item response theory to practical testing problems*. Lawrence Erlbaum Associates.
- McElreath, R. (2020). *Statistical rethinking: A Bayesian course with examples in R and Stan* (2nd ed.). CRC Press.
- Nosek, B. A., et al. (2015). Estimating the reproducibility of psychological science. *Science*, *349*(6251), aac4716.
- Pearl, J. (2009). *Causality: Models, reasoning, and inference* (2nd ed.). Cambridge University Press.
- Rasch, G. (1960). *Probabilistic models for some intelligence and attainment tests*. Danmarks Pædagogiske Institut.
- Ratcliff, R. (1978). A theory of memory retrieval. *Psychological Review*, *85*(2), 59–108.
- Sutton, R. S., & Barto, A. G. (2018). *Reinforcement learning: An introduction* (2nd ed.). MIT Press.
- Wagenmakers, E.-J., Love, J., Marsman, M., Jamil, T., Ly, A., Verhagen, J., Selker, R., Gronau, Q. F., Dropmann, D., Boutin, B., Meerhoff, F., Knight, P., Raj, A., van Kesteren, E.-J., van Doorn, J., Šmídl, V., Bakker, M., Williams, D. R., Dablander, F., Stefan, A. M., & Derks, K. (2018). Bayesian inference for psychology. Part II: Example applications with JASP. *Psychonomic Bulletin & Review*, *25*(1), 58–76.

