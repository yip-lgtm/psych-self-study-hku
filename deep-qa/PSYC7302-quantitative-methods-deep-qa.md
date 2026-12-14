# PSYC7302 Research and Quantitative Methods 量化研究方法

## 課程定位 / Course Orientation

量化方法不是把數據塞進軟件再抄下顯著星號。
它是一套把研究問題翻譯成模型、
把模型假設說清楚、
再把估計與不確定性誠實報告的語言。
同一批數據可以支持不同模型，
但不同模型回答的是不同問題。

Quantitative method is not feeding data into software
and copying significance stars.
It is a language for translating a research question
into a model, stating the model assumptions,
and reporting estimates with honest uncertainty.
The same data can fit several models,
but different models answer different questions.

本課程主線包括：
描述統計與抽樣分佈、
假設檢驗與信賴區間、
效應量與檢定力、
t 檢驗與變異數分析、
相關與迴歸、
交互作用與非線性關係、
多重比較、重複測量與多層次結構。
每一節都要問三件事：
估計的是甚麼，假設是甚麼，不確定性有多大。

The main thread of this course includes: descriptive statistics and sampling distributions, hypothesis testing and confidence intervals, effect sizes and statistical power, t tests and analysis of variance, correlation and regression, interactions and nonlinear relationships, and multiple comparisons, repeated measures and multilevel structures. In every section, ask three things: what is being estimated, what the assumptions are, and how large the uncertainty is.

原文後段與心理學量化方法無關的物理內容已剔除，
改以心理學設計與統計推論為中心，
保留原有十條深度問題並逐條詳解。

The physics content in the later part of the original text, which was unrelated to quantitative methods in psychology, has been removed. The focus has been changed to psychological design and statistical inference, while retaining the original ten deep questions and explaining each of them in detail.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| English | 中文 | 操作定義要點 |
|---|---|---|
| Population | 母群 | 推論目標的全部單位 |
| Sample | 樣本 | 實際觀察到的一組單位 |
| Sampling distribution | 抽樣分佈 | 統計量在重複抽樣下的分佈 |
| Standard error | 標準誤 | 估計量抽樣波動的標準差 |
| Null hypothesis | 零假設 | 通常表示沒有效應的模型 |
| Alternative hypothesis | 對立假設 | 與零假設相對的效應模型 |
| Type I error | 第一類錯誤 | 零假設真卻錯誤拒絕 |
| Type II error | 第二類錯誤 | 真效應存在卻未能拒絕零假設 |
| Statistical power | 統計檢定力 | 真效應存在時成功偵測的機率 |
| Effect size | 效應量 | 效應的標準化或原始單位大小 |
| Confidence interval | 信賴區間 | 與數據相容的參數值範圍 |
| Regression coefficient | 迴歸係數 | 其他變項固定時預測變項的邊際關係 |
| Multicollinearity | 多重共線性 | 預測變項彼此高度相關 |
| Interaction | 交互作用 | 一個變項的效應取決於另一變項 |
| Repeated measures | 重複測量 | 同一參加者在多個時間或條件被測 |
| Multiple comparisons | 多重比較 | 同時檢驗多個假設令錯誤率上升 |
| Homoscedasticity | 同質變異 | 殘差變異在各預測水平相近 |
| Residual | 殘差 | 觀察值減模型預測值 |
| Model assumption | 模型假設 | 推論成立所需的條件 |
| Pre-registration | 預先註冊 | 分析前鎖定假設與主要模型 |

使用術語時要落到數字：
不要只說「控制了年齡」，
要說年齡以甚麼形式進入模型、
係數如何解讀、是否檢查非線性。
不要只說「顯著」，
要報估計、區間、效應量與樣本量。

When using terminology, bring it down to numbers: do not merely say “age was controlled for”; say in what form age entered the model, how its coefficient should be interpreted, and whether nonlinearity was checked. Do not merely say “significant”; report the estimate, the interval, the effect size and the sample size.

## 5個核心心智模型 / 5 Core Mental Models

### 1. 統計是量化不確定性，不是製造確定性

Fisher (1925) 奠定現代顯著性檢驗實務，
Neyman & Pearson (1933) 建立錯誤率決策框架。
兩者都不把 p 值變成真理證書。
p 值是在零模型與設計假設下，
得到至少同樣極端數據的機率。

Fisher (1925) laid the foundations of modern significance-testing practice, and Neyman & Pearson (1933) built the error-rate decision framework. Neither of them turns a p value into a certificate of truth. A p value is the probability, under the null model and the design assumptions, of obtaining data at least as extreme.

專家讀結果時先看估計與區間，
再看 p 值。
區間很寬表示數據容許從有害到有益多種可能，
即使點估計看似吸引，也不能下強結論。
不確定性不是報告的附註，而是結論的一部分。

Experts reading results look first at the estimate and the interval, and only then at the p value. A very wide interval means the data allow many possibilities, from harmful to beneficial, so even if the point estimate looks attractive, no strong conclusion can be drawn. Uncertainty is not a footnote to the report; it is part of the conclusion.

### 2. 模型本身就是假設

選 t 檢驗、變異數分析、迴歸或多層次模型，
等於宣稱數據如何生成、單位如何相關、
效應以甚麼形式出現。
把連續變項切成高低兩組，
等於假設切點兩邊突然跳變；
只放線性項，等於假設關係近似直線。

Choosing a t test, analysis of variance, regression or a multilevel model amounts to declaring how the data were generated, how the units are related, and in what form the effect appears. Cutting a continuous variable into high and low groups amounts to assuming a sudden jump across the cut-point; including only a linear term amounts to assuming the relationship is approximately a straight line.

因此模型選擇是實質理論工作。
研究者要說明為何此模型對應研究問題，
檢查殘差與影響點，
並報告合理替代模型下結論是否穩定。

Model choice is therefore substantive theoretical work. Researchers should explain why this model corresponds to the research question, check residuals and influential points, and report whether the conclusion is stable under reasonable alternative models.

### 3. 效應大小與精確度比顯著更重要

Cohen (1988) 推動效應量與檢定力分析，
指出小、中、大只是粗略慣例，
不能取代學科情境判斷。
大樣本可令微不足道的效應顯著，
小樣本也可令重要效應不顯著。

Cohen (1988) promoted effect sizes and power analysis, pointing out that small, medium and large are only rough conventions and cannot replace judgement in the disciplinary context. A large sample can make a trivial effect significant, and a small sample can make an important effect non-significant.

Cumming (2014) 提倡估計思維：
報告點估計、信賴區間與原始單位意義。
例如焦慮量表下降零點二分且區間很窄，
可能是精確地證明效應太小；
下降四分但區間由負一至九，
則是可能重要但證據不足。

Cumming (2014) advocates estimation thinking: report the point estimate, the confidence interval and the meaning in original units. For example, a fall of 0.2 points on an anxiety scale with a very narrow interval may precisely prove that the effect is too small; a fall of 4 points with an interval from -1 to 9 is possibly important but the evidence is insufficient.

### 4. 假設條件不是可選裝飾

獨立性、正態殘差、同質變異、線性與正確函數形式，
決定標準誤與 p 值是否可信。
軟件在假設被違反時仍會輸出數字，
但那些數字回答的已不是原問題。

Independence, normally distributed residuals, homoscedasticity, linearity and the correct functional form determine whether standard errors and p values can be trusted. Software will still output numbers when assumptions are violated, but those numbers no longer answer the original question.

例如同一班學生彼此相關，
卻把每人當獨立觀察，
標準誤會被低估，顯著性被誇大。
診斷不是事後儀式，
而是決定模型是否配得上結論的步驟。

For example, if students in the same class are related to one another yet each person is treated as an independent observation, the standard error will be underestimated and significance exaggerated. Diagnostics are not an after-the-fact ritual, but the step that decides whether the model deserves the conclusion.

### 5. 檢定力是設計決策，不是事後屬性

檢定力由效應大小、alpha、樣本量與設計噪音決定，
必須在收集數據前規劃。
先定最小有意義效應，
再計算需要多少參加者，
才能在效應真實存在時有合理機會偵測。

Power is determined by effect size, alpha, sample size and design noise, and must be planned before data are collected. First set the smallest meaningful effect, then calculate how many participants are needed so that, if the effect truly exists, there is a reasonable chance of detecting it.

事後用觀察效應計算「觀察檢定力」
通常只是 p 值的變形，沒有新增資訊。
研究完成後應看區間寬度，
判斷數據排除了哪些效應、仍容許哪些效應。

Calculating “observed power” after the fact from the observed effect is usually just a transformation of the p value and adds no new information. After a study is completed, look at the width of the interval and judge which effects the data have ruled out and which they still allow.

## 核心方程 / Core Equations

### 方程一：Cohen d 效應量

$$
d = \frac{M_1-M_2}{s_p}
$$

符號解釋：M1、M2 是兩組平均數，sp 是合併標準差。
例子：平均差二分，合併標準差十分，
d 等於零點二，屬小效應慣例範圍。
若量表本身一分已有臨床意義，
仍要結合原始單位判斷，不能只看慣例標籤。

Notation: M1 and M2 are the two group means, and sp is the pooled standard deviation. Example: with a mean difference of 2 points and a pooled standard deviation of 10 points, d equals 0.2, which falls in the conventional small-effect range. If 1 point on the scale itself already has clinical meaning, judgement must still incorporate the original units and not rely only on the conventional label.

### 方程二：獨立樣本 t 統計量

Gosset (1908) 以筆名 Student 發表 t 分佈工作。

Gosset (1908) published the work on the t distribution under the pen name Student.

$$
t = \frac{M_1-M_2}{s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}}
$$

符號解釋：n1、n2 是兩組人數，
分母是平均差的標準誤。
例子：平均差五，sp 為十，每組六十四人，
根號項為根號三十二分之一，約零點一七六八，
標準誤約一點七六八，
t 約五除一點七六八，即二點八三。
自由度約一百二十六，雙尾 p 約零點零零五。

Notation: n1 and n2 are the sizes of the two groups, and the denominator is the standard error of the mean difference. Example: with a mean difference of 5, sp of 10, and 64 people in each group, the square-root term is the square root of 1/32, about 0.1768, the standard error is about 1.768, and t is about 5 divided by 1.768, that is, 2.83. The degrees of freedom are about 126, and the two-tailed p is about 0.005.

### 方程三：信賴區間

$$
CI = \hat{\theta} \pm t_{crit} \times SE(\hat{\theta})
$$

符號解釋：theta 帽是參數估計，
SE 是其標準誤，t crit 由信心水平與自由度決定。
例子：估計效應四分，標準誤一點五，
臨界值約一點九八，
邊際誤差約二點九七，
區間約一點零三至六點九七分。
區間不含零與雙尾檢驗顯著大致對應，
但區間提供更多大小資訊。

Notation: theta-hat is the parameter estimate, SE is its standard error, and t crit is determined by the confidence level and the degrees of freedom. Example: with an estimated effect of 4 points and a standard error of 1.5, the critical value is about 1.98, the margin of error is about 2.97, and the interval is about 1.03 to 6.97 points. An interval not containing zero roughly corresponds to significance in a two-tailed test, but the interval provides more information about size.

### 方程四：簡單迴歸

$$
Y_i = b_0 + b_1 X_i + e_i
$$

符號解釋：b0 是截距，b1 是斜率，e 是殘差。
例子：壓力每升一分，表現平均降零點四分，
b1 等於負零點四。
若壓力由二十升至三十，
預測表現變化是負零點四乘十，即負四分。
這是模型內的平均關係，不是每個人必然下降四分。

Notation: b0 is the intercept, b1 is the slope, and e is the residual. Example: for each 1-point rise in stress, performance falls on average by 0.4 points, so b1 equals -0.4. If stress rises from 20 to 30, the predicted change in performance is -0.4 multiplied by 10, that is, -4 points. This is the average relationship within the model, not a necessary 4-point fall for every individual.

### 方程五：決定係數

$$
R^2 = 1 - \frac{SS_{residual}}{SS_{total}}
$$

符號解釋：SS residual 是殘差平方和，
SS total 是總平方和。
例子：總平方和一千，殘差平方和七百五十，
R 平方等於一減零點七五，即零點二五。
模型解釋約百分之二十五變異，
不表示因果關係佔百分之二十五。

Notation: SS residual is the residual sum of squares, and SS total is the total sum of squares. Example: with a total sum of squares of 1000 and a residual sum of squares of 750, R squared equals 1 minus 0.75, that is, 0.25. The model explains about 25% of the variance; this does not mean that the causal relationship accounts for 25%.

### 方程六：變異數分析 F 比

$$
F = \frac{MS_{between}}{MS_{within}}
$$

符號解釋：MS between 是組間均方，
MS within 是組內均方。
例子：組間均方九十，組內均方三十，
F 等於三。
F 大表示組間差異相對組內噪音較大，
但仍要看組平均、效應量與事後比較。

Notation: MS between is the between-groups mean square, and MS within is the within-groups mean square. Example: with a between-groups mean square of 90 and a within-groups mean square of 30, F equals 3. A large F indicates that the between-group differences are large relative to the within-group noise, but the group means, effect sizes and post-hoc comparisons still need to be examined.

### 方程七：eta 平方

$$
\eta^2 = \frac{SS_{between}}{SS_{total}}
$$

符號解釋：SS between 是組間平方和。
例子：組間平方和一百二十，總平方和六百，
eta 平方等於零點二。
即樣本中約百分之二十變異與組別相連。
小樣本時 eta 平方偏高，
可同時報告較保守的 omega 平方。

Notation: SS between is the between-groups sum of squares. Example: with a between-groups sum of squares of 120 and a total sum of squares of 600, eta squared equals 0.2. That is, about 20% of the variance in the sample is associated with group membership. With small samples eta squared is biased upward, so the more conservative omega squared can also be reported.

### 方程八：變異膨脹因子

$$
VIF_j = \frac{1}{1-R_j^2}
$$

符號解釋：Rj 平方是把預測變項 j
用其他預測變項迴歸時的決定係數。
例子：Rj 平方為零點八，
VIF 等於一除零點二，即五。
標準誤膨脹約根號五倍，即二點二四倍，
係數估計會變得不穩定。

Notation: Rj squared is the coefficient of determination when predictor j is regressed on the other predictors. Example: if Rj squared is 0.8, VIF equals 1 divided by 0.2, that is, 5. The standard error is inflated by about the square root of 5, that is, 2.24 times, and the coefficient estimates become unstable.

### 方程九：族系錯誤率

$$
FWER = 1-(1-\alpha)^m
$$

符號解釋：m 是獨立檢驗數目。
例子：做十次檢驗，每次 alpha 為零點零五，
至少一次假陽性機率約一減零點九五的十次方，
即約零點四零。
所以多次 t 檢驗不能假裝每次都是唯一檢驗。

Notation: m is the number of independent tests. Example: conducting 10 tests, each with alpha of 0.05, the probability of at least one false positive is about 1 minus 0.95 to the power of 10, that is, about 0.40. So multiple t tests cannot pretend that each one is the only test.

### 方程十：二次關係

$$
Y_i = b_0 + b_1 X_i + b_2 X_i^2 + e_i
$$

符號解釋：b2 捕捉彎曲程度。
例子：b1 為二，b2 為負零點一，
頂點在負 b1 除二 b2，
即負二除負零點二，等於十。
這對應壓力中等時表現最高，
太低或太高都下降的倒 U 形。

Notation: b2 captures the degree of curvature. Example: if b1 is 2 and b2 is -0.1, the vertex is at negative b1 divided by 2 b2, that is, -2 divided by -0.2, which equals 10. This corresponds to an inverted-U shape in which performance is highest at moderate stress and falls when stress is too low or too high.

## 圖解模型 / Visual Models

```mermaid
flowchart TD
    A[Research question] --> B[Define estimand]
    B --> C[Choose model]
    C --> D[Check assumptions]
    D --> E[Estimate effect]
    E --> F[Report interval]
    F --> G[Interpret in context]
```

```mermaid
sequenceDiagram
    participant Q as Question
    participant M as Model
    participant D as Data
    participant R as Report
    Q->>M: Translate into parameters
    D->>M: Estimate parameters
    M->>R: Effect and uncertainty
```

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> DataCollection
    DataCollection --> Diagnostics
    Diagnostics --> Modelling
    Modelling --> SensitivityCheck
    SensitivityCheck --> Reporting
```

```mermaid
mindmap
  root((Quantitative Methods))
    Estimation
      Effect size
      Interval
    Testing
      Alpha
      Power
    Modelling
      Regression
      ANOVA
    Diagnostics
      Residuals
      Influence
```

```mermaid
pie title Analysis effort allocation
    "Design" : 30
    "Diagnostics" : 25
    "Modelling" : 25
    "Reporting" : 20
```

```mermaid
timeline
    title Statistical milestones
    1908 : Student t distribution
    1925 : Fisher methods
    1933 : Error rate framework
    1988 : Power analysis
    2014 : Estimation thinking
```

```mermaid
graph LR
    X[Predictor] --> Y[Outcome]
    Z[Moderator] -.-> Y
    C[Covariate] --> X
    C --> Y
```

每張圖都對應一個檢查動作：
流程圖檢查次序，狀態圖檢查階段，
心智圖檢查概念覆蓋，
因果圖檢查變項角色是否被模型正確處理。

Each diagram corresponds to a checking action: the flowchart checks sequence, the state diagram checks stages, the mind map checks concept coverage, and the causal diagram checks whether the roles of variables are handled correctly by the model.

## 3個根本分歧 / 3 Fundamental Disagreements

### 分歧 1：頻率學派與貝氏推論

**甲方最強論點：頻率學派主流。**
頻率學派程序有清楚的長期錯誤率，
在設計與模型正確時，
p 值與信賴區間提供共同語言。
大量既有文獻以此表達，
全面轉換有培訓與可比性成本。

**The strongest argument for Side A: the frequentist mainstream.** Frequentist procedures have clear long-run error rates, and when the design and model are correct, p values and confidence intervals provide a common language. A large body of existing literature is expressed in these terms, and a wholesale conversion would carry training and comparability costs.

**乙方最強論點：貝氏倡議者。**
Wagenmakers (2007) 指出，
研究者常想知道假設在數據後有多可信，
而不是數據在零假設下有多極端。
貝氏方法可納入先驗知識，
直接給參數後驗分佈，
亦較自然處理複雜階層模型與序貫設計。

**The strongest argument for Side B: the Bayesian advocates.** Wagenmakers (2007) pointed out that researchers often want to know how credible a hypothesis is after the data, rather than how extreme the data are under the null hypothesis. Bayesian methods can incorporate prior knowledge, directly give the posterior distribution of parameters, and also handle complex hierarchical models and sequential designs more naturally.

**裁決 / Adjudication：**
兩者不是真理與錯誤之爭，
而是問題與假設之爭。
貝氏結論必須報告先驗敏感度，
頻率結論必須報告設計與多重檢驗背景。
無論哪派，效應估計與不確定性都不可省略。

**Adjudication:** The two are not a contest between truth and error, but a contest over questions and assumptions. Bayesian conclusions must report prior sensitivity, and frequentist conclusions must report the design and multiple-testing background. Whichever school one belongs to, the effect estimate and its uncertainty must not be omitted.

### 分歧 2：預先註冊與開放數據應多嚴格？

**甲方最強論點：嚴格改革派。**
Simmons et al. (2011) 顯示研究者自由度
可大幅膨脹假陽性。
若主要結果與模型可在看數據後更改，
顯著性便失去校準意義。
開放數據與程式碼令分析可被核查。

**The strongest argument for Side A: the strict reformers.** Simmons et al. (2011) showed that researcher degrees of freedom can greatly inflate false positives. If the primary outcome and model can be changed after seeing the data, significance loses its calibrated meaning. Open data and code make analyses checkable.

**乙方最強論點：探索自由派。**
數據常揭示未預料的模式，
過早鎖死分析可能錯過重要發現。
Tukey (1977) 的探索性數據分析傳統提醒，
圖形探索與假設生成是科學的一部分，
不應被確認性規範窒息。

**The strongest argument for Side B: the exploration-freedom camp.** Data often reveal unanticipated patterns, and locking down the analysis too early may miss important discoveries. Tukey's (1977) exploratory data analysis tradition reminds us that graphical exploration and hypothesis generation are part of science and should not be suffocated by confirmatory norms.

**裁決 / Adjudication：**
最佳制度是分開標籤而非禁止探索。
確認性主張預先註冊，
探索發現誠實標明並以新數據確認。
開放材料是兩者共同底線，
因為沒有可核查性，標籤也無從驗證。

**Adjudication:** The best system is to separate labels rather than prohibit exploration. Confirmatory claims should be pre-registered, and exploratory discoveries should be honestly labelled and confirmed with new data. Open materials are the common bottom line for both, because without checkability, the labels cannot be verified either.

### 分歧 3：零假設顯著性檢驗的去留

**甲方最強論點：保留但改善。**
檢驗提供錯誤控制與決策規則，
配合效應量、區間與檢定力時仍有用。
問題主要來自誤讀與二元化，
不是錯誤控制邏輯本身。

**The strongest argument for Side A: keep it but improve it.** Testing provides error control and decision rules, and remains useful when combined with effect sizes, intervals and power. The problems mainly come from misreading and binarisation, not from the logic of error control itself.

**乙方最強論點：降級或取代。**
精確零效應在心理學通常不現實，
只問是否拒絕零，忽略大小與理論意義。
Cumming (2014) 主張以估計為中心，
模型比較與貝氏證據亦更貼近連續證據。

**The strongest argument for Side B: demote or replace it.** An exactly zero effect is usually unrealistic in psychology, and asking only whether zero is rejected ignores size and theoretical meaning. Cumming (2014) argues for centring estimation, and model comparison and Bayesian evidence also come closer to continuous evidence.

**裁決 / Adjudication：**
把顯著性檢驗由主角降為配角。
報告順序應是研究問題、效應估計、區間、
實際意義、模型診斷，最後才是 p 值。
若決策必須二元化，要預先說明錯誤成本，
而不是迷信零點零五界線。

**Adjudication:** Demote significance testing from the leading role to a supporting role. The reporting order should be the research question, the effect estimate, the interval, the practical meaning, model diagnostics, and only lastly the p value. If a decision must be binary, the costs of errors should be stated in advance, rather than superstitiously trusting the 0.05 boundary.

## 10條深度理解問題 / 10 Deep Understanding Questions

1. 研究報 t(48) 等於二點三一，p 等於零點零二五，d 等於零點一八，為何專家只感輕微興趣？
   A study reports t(48) = 2.31, p = 0.025, d = 0.18; why are experts only mildly interested?
2. 多元迴歸中某係數顯著，審稿人問多重共線性，應如何診斷與回應？
   In a multiple regression a coefficient is significant and a reviewer asks about multicollinearity; how should this be diagnosed and answered?
3. 新訓練能否減低工程師倦怠，第一類與第二類錯誤哪個代價較高？
   Can new training reduce engineers' burnout, and which of the Type I and Type II errors carries the higher cost?
4. 「p 等於零點零六，差一點顯著，樣本大些便會顯著」錯在哪裡？
   What is wrong with “p = 0.06, almost significant; with a larger sample it would become significant”?
5. 三個時間點重複測量，為何不能做三次配對 t 檢驗而不校正？
   With repeated measures at three time points, why can three paired t tests not be run without correction?
6. 二乘二變異數分析中，交互作用何時比主效應更重要？
   In a 2 x 2 analysis of variance, when is the interaction more important than the main effects?
7. 百分之九十五信賴區間的正確與常見錯誤解讀是甚麼？
   What are the correct and the common incorrect interpretations of a 95% confidence interval?
8. 預期 d 為零點五並按此招募，結果 d 為零點二五，有何含義？
   An expected d of 0.5 was used for recruitment, but the result was d = 0.25; what does this imply?
9. 未能拒絕零假設為何不等於零假設為真，寫作應如何改？
   Why does failing to reject the null hypothesis not mean the null hypothesis is true, and how should the writing be changed?
10. 壓力與表現呈倒 U 形，線性迴歸斜率不顯著，問題出在哪裡？
   Stress and performance show an inverted-U relationship and the linear regression slope is non-significant; where is the problem?

## 5個 Deep Dive / Five Deep Dives

### Deep Dive 1：抽樣分佈與標準誤

統計推論的核心不是樣本本身，
而是若重複抽樣，估計會波動多少。
標準差描述個人分數的分散，
標準誤描述平均數估計的波動。
混淆兩者會把個人差異誤當估計精確度。

The core of statistical inference is not the sample itself, but how much the estimate would fluctuate if sampling were repeated. The standard deviation describes the spread of individual scores, while the standard error describes the fluctuation of the mean estimate. Confusing the two mistakes individual differences for estimation precision.

平均數標準誤隨樣本量平方根下降。
樣本由二十五增至一百，標準誤約減半；
再增至四百，才再減半。
這解釋為何追求極窄區間成本急升，
也說明設計階段要先定所需精確度。

The standard error of the mean decreases with the square root of the sample size. Increasing the sample from 25 to 100 roughly halves the standard error; increasing it further to 400 halves it again. This explains why pursuing extremely narrow intervals becomes rapidly more costly, and also shows that the required precision should be set at the design stage.

中文要點：樣本大不自動代表樣本有代表性。
一萬名自願網上參加者可以估計得很精確，
但精確地估計錯誤母群。

Key point in Chinese: a large sample does not automatically mean a representative sample. Ten thousand voluntary online participants can estimate very precisely, but precisely estimate the wrong population.

### Deep Dive 2：迴歸係數的條件解讀

多元迴歸係數是「其他模型變項固定時」的關係，
不是現實中把其他因素真的凍結。
加入或移除共變項會改變係數，
因為問題本身改變了。
調整混淆變項、媒介變項與碰撞變項的後果完全不同，
不能只看係數是否顯著決定保留。

A multiple regression coefficient is the relationship “when the other variables in the model are held fixed”, not a real freezing of other factors in reality. Adding or removing covariates changes the coefficient because the question itself has changed. Adjusting for a confounder, a mediator and a collider have completely different consequences, and retention cannot be decided only by whether a coefficient is significant.

Aiken & West (1991) 強調交互作用解讀要看簡單斜率，
並對連續預測變項作有意義的中心化。
中心化不改變模型擬合，
但令截距與主效應在參照點上可解讀。

Aiken & West (1991) emphasised that interpreting interactions requires looking at simple slopes, and meaningfully centring continuous predictors. Centring does not change model fit, but makes the intercept and main effects interpretable at the reference point.

報告迴歸時要給非標準化係數與單位，
標準化係數作補充，
並交代共線性、殘差與影響點診斷。

When reporting regression, give unstandardised coefficients with their units, use standardised coefficients as a supplement, and report diagnostics for collinearity, residuals and influential points.

### Deep Dive 3：變異數分析是迴歸的特例

變異數分析比較組平均，
迴歸估計預測變項與結果的關係，
兩者在線性模型框架下相通。
組別可用虛擬變項編碼，
交互作用是乘積項，
主效應解讀取決於編碼與參照水平。

Analysis of variance compares group means, and regression estimates the relationship between predictors and the outcome; the two are connected within the linear-model framework. Groups can be coded with dummy variables, an interaction is a product term, and the interpretation of main effects depends on the coding and the reference level.

理解這一點可避免把方法當菜單背誦。
不平衡設計、連續共變項、重複測量，
都可在同一線性或混合模型語言中處理。
關鍵是寫清模型方程，
而不是只寫軟件菜單名稱。

Understanding this avoids memorising methods as a menu. Unbalanced designs, continuous covariates and repeated measures can all be handled in the same linear or mixed-model language. The key is to write out the model equation clearly, rather than only naming the software menu.

事後比較要控制錯誤率，
並優先報告預先計劃的對比。
所有兩兩比較都做又只報顯著者，
等於隱藏多重檢驗。

Post-hoc comparisons must control the error rate, and pre-planned contrasts should be reported as a priority. Doing all pairwise comparisons and reporting only the significant ones amounts to hiding multiple testing.

### Deep Dive 4：重複測量與多層次結構

同一參加者多次測量、學生嵌套在班級、
病人嵌套在治療師之下，
觀察之間不再獨立。
忽略群聚會低估標準誤。
Gelman & Hill (2007) 系統闡述多層次模型，
讓截距與斜率可隨群組變化，
並以部分匯聚平衡群組資訊。

When the same participant is measured multiple times, students are nested in classes, and patients are nested under therapists, the observations are no longer independent. Ignoring clustering underestimates standard errors. Gelman & Hill (2007) systematically set out multilevel models, allowing intercepts and slopes to vary across groups and using partial pooling to balance group information.

組內相關係數表示總變異中
有多少來自群組層次。
若班級差異大，有效樣本量遠小於學生人數，
招募更多班級通常比在同班加人更有效。

The intraclass correlation indicates how much of the total variance comes from the group level. If classes differ greatly, the effective sample size is far smaller than the number of students, and recruiting more classes is usually more effective than adding people to the same class.

選擇重複測量變異數分析、混合模型或增長曲線，
要看時間是否等距、缺失如何處理、
以及研究問題問平均差還是個人軌跡。

Choosing between repeated-measures analysis of variance, a mixed model or a growth curve depends on whether the time points are equally spaced, how missing data are handled, and whether the research question asks about average differences or individual trajectories.

### Deep Dive 5：多重比較與錯誤發現率

檢驗愈多，至少一次假陽性的機會愈高。
Bonferroni 校正把 alpha 除以檢驗數，
控制族系錯誤率，但可能過於保守。
Benjamini & Hochberg (1995) 的程序
控制錯誤發現率，
即被宣稱發現中假發現的期望比例，
適合大量探索檢驗。

The more tests there are, the higher the chance of at least one false positive. The Bonferroni correction divides alpha by the number of tests and controls the family-wise error rate, but may be overly conservative. The procedure of Benjamini & Hochberg (1995) controls the false discovery rate, that is, the expected proportion of false discoveries among the claimed discoveries, and is suitable for large numbers of exploratory tests.

校正方法要與主張相配。
若任何一個假陽性都會導致昂貴政策，
應嚴格控制族系錯誤；
若是篩選候選效應供後續確認，
錯誤發現率較合理。
最重要是預先定義檢驗族，
不能事後把不顯著檢驗排除在族外。

The correction method must match the claim. If any single false positive would lead to an expensive policy, the family-wise error should be strictly controlled; if the aim is to screen candidate effects for later confirmation, the false discovery rate is more reasonable. Most importantly, the family of tests must be defined in advance; non-significant tests cannot be excluded from the family after the fact.

## 詳解 / Solutions

### 1. 顯著但效應小的 t 檢驗

t(48) 表示自由度四十八，
在獨立兩組設計下總人數約五十。
p 等於零點零二五只表示數據與零效應模型
有一定不相容，不表示效應重要。
d 等於零點一八屬小效應，
兩組分佈大量重疊。

t(48) indicates 48 degrees of freedom, which in an independent two-group design means a total sample of about 50 people. p = 0.025 only indicates that the data are somewhat incompatible with the zero-effect model; it does not indicate that the effect is important. d = 0.18 is a small effect, and the two distributions overlap heavily.

逐步檢查：先看原始平均差與量尺意義，
再看信賴區間是否包含有實際價值的效應，
再看設計是否隨機、測量是否有效、
是否有多重檢驗與選擇性報告。
若區間由零點零一至零點三五，
結論是效應可能存在但大小未定，
而且即使取上限也未必值得介入成本。

Step-by-step check: first look at the raw mean difference and the meaning of the scale, then at whether the confidence interval contains effects of practical value, then at whether the design was randomised, whether the measurement is valid, and whether there was multiple testing or selective reporting. If the interval runs from 0.01 to 0.35, the conclusion is that an effect may exist but its size is undetermined, and even at the upper limit it may not be worth the cost of intervention.

令結果更可信的資訊包括預先註冊、
獨立複製、精確區間與理論預測的大小。
令其更不可信的包括事後挑選結果、
多個未校正檢驗與測量效度薄弱。

Information that makes the result more credible includes pre-registration, independent replication, a precise interval and a theoretically predicted size. Information that makes it less credible includes post-hoc selection of outcomes, multiple uncorrected tests and weak measurement validity.

### 2. 多重共線性診斷

多重共線性令預測變項共享資訊，
係數的獨特貢獻難以分離，
標準誤膨脹，係數可大幅波動甚至變號。
它主要傷害係數解讀與穩定性，
對整體預測的傷害通常較小，
所以「顯著但預測幾乎無增益」可以同時發生：
變項可能借用了與其他變項共享的變異，
或在特定樣本中偶然取得獨特顯著性。

Multicollinearity makes predictors share information, so the unique contribution of each coefficient is hard to separate, standard errors inflate, and coefficients can fluctuate greatly or even change sign. It mainly harms coefficient interpretation and stability, while the harm to overall prediction is usually smaller, so “significant but with almost no gain in prediction” can happen at the same time: a variable may have borrowed variance shared with other variables, or may have obtained unique significance by chance in a particular sample.

逐步診斷：看預測變項相關矩陣，
計算每個變項的 VIF，
檢查加入或移除變項時係數變化，
再看交叉驗證預測增益。
例子：某變項被其他變項解釋的 R 平方為零點八，
VIF 等於五，標準誤約膨脹二點二四倍。

Step-by-step diagnosis: examine the correlation matrix among predictors, calculate the VIF for each variable, check how coefficients change when variables are added or removed, and then look at the cross-validated gain in prediction. Example: if the R squared with which a variable is explained by the other variables is 0.8, the VIF equals 5 and the standard error is inflated by about 2.24 times.

回應審稿人時報告 VIF、容忍度、
係數穩定性與理論上保留變項的理由。
不要機械刪除相關變項，
因為刪除可能引入遺漏變項偏差。

When responding to the reviewer, report the VIF, tolerance, coefficient stability and the theoretical reasons for retaining the variables. Do not mechanically delete correlated variables, because deletion may introduce omitted-variable bias.

### 3. 兩類錯誤與成本

第一類錯誤是訓練其實無效，
卻宣稱有效並全面推行，
代價包括金錢、時間與員工信任。
第二類錯誤是訓練其實有效，
卻因證據不足而放棄，
代價是倦怠持續、流失與健康損害。

A Type I error is that the training is actually ineffective, yet it is claimed to be effective and rolled out across the board; the costs include money, time and employee trust. A Type II error is that the training is actually effective, yet it is abandoned for lack of evidence; the costs are continuing burnout, turnover and damage to health.

哪個較貴取決於情境。
若訓練便宜、低風險且倦怠嚴重，
第二類錯誤可能更貴，
可接受較高 alpha 或更重視檢定力。
若訓練昂貴且會取代有效措施，
第一類錯誤更貴，應要求更強證據。

Which is more expensive depends on the context. If the training is cheap and low-risk and burnout is severe, the Type II error may be more expensive, and a higher alpha can be accepted or power given more weight. If the training is expensive and would replace effective measures, the Type I error is more expensive and stronger evidence should be required.

逐步決策：先定最小值得效應，
再評估兩類錯誤成本，
然後選 alpha、檢定力與樣本量。
零點零五與零點八是慣例，不是自然定律。

Step-by-step decision: first set the smallest worthwhile effect, then assess the costs of the two types of error, and then choose alpha, power and sample size. 0.05 and 0.8 are conventions, not laws of nature.

### 4. 差一點顯著的謬誤

p 等於零點零六與零點零四證據強度相近，
把零點零五當懸崖是二元化錯誤。
「樣本大些便顯著」亦不成立，
因為新數據的效應估計可能變小或反向；
即使效應不變，顯著也不等於重要。

p = 0.06 and p = 0.04 have similar strength of evidence, and treating 0.05 as a cliff is a binarisation error. “With a larger sample it would become significant” also does not hold, because the effect estimate in new data may shrink or reverse; and even if the effect stays the same, significance does not equal importance.

逐步改寫：報告效應估計與區間，
例如 d 等於零點三，區間負零點零一至零點六一，
結論是數據容許零至中等效應，證據未定。
下一步是按最小有意義效應設計更高檢定力研究，
而不是把現結果稱為趨勢並當作支持。

Step-by-step rewriting: report the effect estimate and interval, for example d = 0.3 with an interval from -0.01 to 0.61, and conclude that the data allow effects from zero to medium, so the evidence is undetermined. The next step is to design a higher-powered study based on the smallest meaningful effect, rather than calling the current result a trend and treating it as support.

還要注意可選停止收集會破壞 p 值校準。
看到 p 接近界線便加人，
必須用序貫設計方法預先規劃。

Note also that optional stopping of data collection destroys the calibration of p values. Adding participants when p is close to the boundary must be planned in advance using sequential design methods.

### 5. 三個時間點的重複測量

三次配對 t 檢驗若各用 alpha 零點零五，
至少一次假陽性機率在獨立近似下
約一減零點九五三次方，即零點一四三。
而且三次檢驗忽略整體軌跡與相關結構，
效率與解讀都較差。

If three paired t tests each use alpha = 0.05, the probability of at least one false positive, under the independence approximation, is about 1 minus 0.95 cubed, that is, 0.143. Moreover, three tests ignore the overall trajectory and the correlation structure, so both efficiency and interpretation are poorer.

方法一是重複測量變異數分析，
檢驗時間整體效應，再作校正後計劃對比；
它假設球形性或需作校正，
缺失數據處理亦較僵硬。
方法二是線性混合模型，
把參加者隨機截距或斜率納入，
可處理不等距時間與部分缺失，
但要正確指定隨機效應與殘差結構。

Method one is repeated-measures analysis of variance, testing the overall effect of time and then conducting corrected planned contrasts; it assumes sphericity or requires correction, and its handling of missing data is also rather rigid. Method two is a linear mixed model, incorporating participant random intercepts or slopes; it can handle unequally spaced time points and partial missingness, but the random effects and residual structure must be specified correctly.

逐步選擇：先畫個人軌跡圖，
再定主要問題是整體變化、線性趨勢還是某時點對比，
最後選模型並報告效應與區間。

Step-by-step choice: first plot the individual trajectories, then decide whether the main question concerns overall change, a linear trend or a contrast at a particular time point, and finally choose the model and report effects and intervals.

### 6. 交互作用比主效應重要

例子：新教學法對初學者提升十分，
對進階者降低八分；
傳統法對兩組都約五十分。
平均而言新法主效應接近零，
能力主效應亦可能接近零，
但交互作用巨大，
政策含義是只應給初學者使用。

Example: a new teaching method raises beginners by 10 points and lowers advanced learners by 8 points; the traditional method gives both groups about 50 points. On average, the main effect of the new method is close to zero, and the main effect of ability may also be close to zero, but the interaction is huge, and the policy implication is that it should be used only for beginners.

逐步計算：初學者簡單效應為正十，
進階者簡單效應為負八，
交互作用對比是十減負八，即十八分。
只報主效應會誤導讀者以為教學法無效，
掩蓋受益與受害群組。

Step-by-step calculation: the simple effect for beginners is +10, the simple effect for advanced learners is -8, and the interaction contrast is 10 minus -8, that is, 18 points. Reporting only the main effects would mislead readers into thinking the teaching method is ineffective, concealing the groups that benefit and those that are harmed.

報告二乘二設計要給四格平均、標準差與人數，
畫交互作用圖，
再報簡單效應與區間，
不能只報變異數分析表。

Reporting a 2 x 2 design requires giving the four cell means, standard deviations and sample sizes, drawing an interaction plot, and then reporting the simple effects and intervals; one cannot report only the analysis-of-variance table.

### 7. 信賴區間的正確解讀

正確頻率解讀是程序性的：
若用同一方法重複抽樣與建構區間很多次，
約百分之九十五的區間會包含固定真參數。
眼前這一個區間要麼包含真值，要麼不包含，
在頻率框架下不能說真值有百分之九十五機率落在其中。

The correct frequentist interpretation is procedural: if the same method were used to repeat sampling and interval construction many times, about 95% of the intervals would contain the fixed true parameter. The interval at hand either contains the true value or it does not; within the frequentist framework one cannot say the true value has a 95% probability of falling inside it.

常見錯誤是把區間當後驗機率，
或說「效應有百分之九十五機會在此範圍」。
貝氏可信區間才在先驗與模型下作機率陳述。

A common error is to treat the interval as a posterior probability, or to say “the effect has a 95% chance of being in this range”. Only a Bayesian credible interval makes a probability statement, under the prior and the model.

實務解讀可說：
區間內的參數值與數據及模型較相容，
區間外的值較不相容。
區間寬度直接顯示精確度，
比只看是否包含零更有資訊。

A practical interpretation is: parameter values inside the interval are more compatible with the data and the model, and values outside the interval are less compatible. The width of the interval directly shows precision and is more informative than merely checking whether it contains zero.

### 8. 預期效應與觀察效應不一致

按 d 等於零點五、alpha 零點零五、檢定力零點八，
獨立兩組約需每組六十四人。
逐步驗算：z 總和約二點八，平方七點八四，
二乘七點八四除零點二五約六十二點七，
t 修正後約六十四。

With d = 0.5, alpha = 0.05 and power = 0.8, two independent groups require about 64 people per group. Step-by-step check: the sum of the z values is about 2.8, its square is 7.84, 2 multiplied by 7.84 divided by 0.25 is about 62.7, and after the t correction it is about 64.

若真效應其實是零點二五，
同樣檢定力所需人數約按效應平方反比上升：
零點五除零點二五等於二，平方為四，
即約每組二百五十六人。
原研究對零點二五的檢定力會明顯不足，
不顯著不能證明效應不存在。

If the true effect is actually 0.25, the sample size required for the same power rises roughly in inverse proportion to the square of the effect: 0.5 divided by 0.25 equals 2, squared is 4, that is, about 256 people per group. The original study's power for 0.25 would be clearly insufficient, and non-significance cannot prove that the effect does not exist.

科學含義是理論或先前文獻高估效應，
或操作化、母群與情境令效應縮小。
應報告區間，更新後續研究樣本量，
並把結果納入統合分析，而不是事後改稱探索成功。

The scientific implication is that theory or the prior literature overestimated the effect, or that the operationalisation, population and context shrank the effect. Report the interval, update the sample size for subsequent studies, and include the result in a meta-analysis, rather than re-labelling it after the fact as an exploratory success.

### 9. 未能拒絕不等於證明零效應

未能拒絕可能因真效應為零，
也可能因樣本太小、測量太噪或設計失敗。
p 大於零點零五不是零假設為真的機率，
更不是效應不存在的證書。

Failing to reject may be because the true effect is zero, or because the sample is too small, the measurement too noisy or the design failed. p greater than 0.05 is not the probability that the null hypothesis is true, still less a certificate that the effect does not exist.

寫作應避免「證明沒有效應」與「接受零假設」。
改寫為「未偵測到統計上顯著的差異，
效應估計為某值，區間由某值至某值」。
若區間很窄並排除有意義效應，
可說數據支持效應小於預定界限；
若要正式宣稱等效，使用等效檢驗。

Writing should avoid “proving there is no effect” and “accepting the null hypothesis”. Rewrite it as “no statistically significant difference was detected; the effect estimate is a certain value, with an interval from a certain value to a certain value”. If the interval is very narrow and excludes meaningful effects, one may say the data support an effect smaller than a pre-set bound; to formally claim equivalence, use an equivalence test.

逐步判斷：先看區間寬度，
再看它是否排除最小有意義效應，
最後決定結論是證據不足還是支持可忽略效應。

Step-by-step judgement: first look at the width of the interval, then at whether it excludes the smallest meaningful effect, and finally decide whether the conclusion is insufficient evidence or support for a negligible effect.

### 10. 倒 U 形與線性模型錯配

壓力太低時動力不足，
中等壓力時表現最佳，
壓力太高時焦慮損害表現，
關係是倒 U 形。
線性迴歸只估計平均直線斜率，
上升段與下降段可互相抵消，
斜率接近零且不顯著，
但這不表示壓力與表現無關。

When stress is too low, motivation is insufficient; at moderate stress, performance is best; when stress is too high, anxiety damages performance; the relationship is an inverted U. Linear regression estimates only the average straight-line slope, and the rising and falling segments can cancel each other out, so the slope is close to zero and non-significant, but this does not mean stress and performance are unrelated.

逐步建模：先畫散佈圖與平滑曲線，
再加入壓力平方項，
檢驗二次係數與整體擬合改善，
計算頂點位置並檢查它是否在觀察範圍內。
例子：線性係數二、二次係數負零點一，
頂點為十；若壓力範圍是零至二十，
解讀合理；若頂點在範圍外，
不能宣稱觀察到倒 U。

Step-by-step modelling: first draw a scatterplot and a smooth curve, then add a squared stress term, test the quadratic coefficient and the overall improvement in fit, calculate the position of the vertex and check whether it lies within the observed range. Example: with a linear coefficient of 2 and a quadratic coefficient of -0.1, the vertex is at 10; if the stress range is 0 to 20, the interpretation is reasonable; if the vertex lies outside the range, one cannot claim to have observed an inverted U.

亦可考慮分段模型或樣條，
但要預先說明理論形狀，
避免事後追逐噪音彎曲。

Piecewise models or splines can also be considered, but the theoretical shape should be stated in advance to avoid chasing noisy bends after the fact.

## 一頁總結 / One-Page Summary

量化方法的核心是估計加不確定性。
先定義要估計的量，
再選與設計相符的模型，
檢查假設與診斷，
報告效應大小、區間與實際意義，
最後才討論顯著性。

The core of quantitative methods is estimation plus uncertainty. First define the quantity to be estimated, then choose a model that matches the design, check assumptions and diagnostics, report the effect size, interval and practical meaning, and only lastly discuss significance.

記住五個對照：
標準差不等於標準誤，
顯著不等於重要，
不顯著不等於沒有效應，
相關與迴歸係數不等於因果，
模型擬合好不等於理論正確。

Remember five contrasts: the standard deviation is not the standard error; significance is not importance; non-significance is not the absence of an effect; correlations and regression coefficients are not causation; and good model fit is not theoretical correctness.

設計階段決定上限：
最小有意義效應、檢定力、樣本結構、
主要結果與多重比較規則應預先定明。
分析階段的技巧不能挽救
測量無效、樣本偏差或模型與問題錯配。

The design stage determines the ceiling: the smallest meaningful effect, power, sample structure, the primary outcome and the multiple-comparison rules should be specified in advance. Techniques at the analysis stage cannot rescue invalid measurement, sample bias, or a mismatch between the model and the question.

## 延伸閱讀 / Further Reading

- Fisher (1925), Statistical Methods for Research Workers.
- Neyman & Pearson (1933), On the problem of the most efficient tests of statistical hypotheses.
- Cohen (1988), Statistical Power Analysis for the Behavioral Sciences.
- Tukey (1977), Exploratory Data Analysis.
- Aiken & West (1991), Multiple Regression: Testing and Interpreting Interactions.
- Benjamini & Hochberg (1995), Controlling the false discovery rate.
- Gelman & Hill (2007), Data Analysis Using Regression and Multilevel/Hierarchical Models.
- Wagenmakers (2007), A practical solution to the pervasive problems of p values.
- Simmons et al. (2011), False-positive psychology.
- Cumming (2014), The New Statistics: Why and How.
