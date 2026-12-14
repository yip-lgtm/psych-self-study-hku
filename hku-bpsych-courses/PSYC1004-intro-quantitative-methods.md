# PSYC1004 心理學量化方法導論 / Introduction to Quantitative Methods in Psychology

> 抽樣推論效應量與設計 / Sampling, inference, effect sizes and design

量化方法是把觀察轉為證據的語言。本章保留原文五個模型、三個分歧與十條問題，修正無關方程，補上計算例子與報告標準。目標不是按軟件按鈕，而是理解數字回答甚麼問題、依賴甚麼假設、會如何誤導。

Quantitative methods are the language for turning observation into evidence. This chapter retains the original five models, three disagreements and ten questions, corrects unrelated equations, and adds worked calculation examples and reporting standards. The goal is not to press software buttons, but to understand what question a number answers, what assumptions it depends on, and how it can mislead.

本教材採用中英對照寫法：先以中文建立直覺，再以英文術語對接國際文獻。This chapter is bilingual by design: Chinese prose builds intuition, while English terms connect the reader to the primary literature. 學習時請勿只背定義；每一個概念都要能回答三件事：它解釋甚麼現象、證據來自哪種設計、它在甚麼條件下會失效。

This textbook uses a Chinese-English bilingual format: Chinese first builds intuition, and English terminology then connects to the international literature. This chapter is bilingual by design: Chinese prose builds intuition, while English terms connect the reader to the primary literature. When studying, do not merely memorise definitions; for every concept you should be able to answer three things: what phenomenon it explains, what kind of design the evidence comes from, and under what conditions it fails.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| 中文術語 | English Term | 定義要點 Definition | 典型例子 Example |
|---|---|---|---|
| 總體 | Population | 完整群體 | 香港大學生 |
| 樣本 | Sample | 選出的子集 | 五百學生 |
| 隨機抽樣 | Random sampling | 被選機率已知 | 隨機抽選 |
| 抽樣分佈 | Sampling distribution | 統計量重複抽樣分佈 | 平均分佈 |
| 標準誤 | Standard error | 估計不確定程度 | 平均標準誤 |
| 零假設 | Null hypothesis | 無效應基準 | 兩組無差異 |
| 顯著性 | Statistical significance | 與零假設不相容程度 | 顯著檢定 |
| 效應量 | Effect size | 效應大小指標 | 組差大小 |
| 統計力 | Statistical power | 偵測真效應機率 | 設計計算 |
| 置信區間 | Confidence interval | 相容參數範圍 | 平均差區間 |
| 相關係數 | Correlation coefficient | 線性關聯強度 | 睡眠成績 |
| 迴歸 | Regression | 預測變量估計結果 | 動機預測成績 |
| 中介 | Mediation | 效應機制變量 | 壓力經失眠 |
| 調節 | Moderation | 效應依條件而異 | 支持緩衝壓力 |
| 內在效度 | Internal validity | 因果可信程度 | 控制混淆 |
| 外在效度 | External validity | 推廣程度 | 其他人群 |

詞彙表的使用方法不是背誦，而是做辨析練習：遮住定義欄，只看中英文術語，嘗試說出它與相鄰概念的差別。把相近概念放在一起比較，往往比單獨背誦更能暴露理解盲點。考試與實務真正獎勵的，是能在新情境中選對概念的能力。

The way to use the glossary is not memorisation, but discrimination practice: cover the definition column, look only at the Chinese and English terms, and try to state how each differs from neighbouring concepts. Comparing similar concepts side by side often exposes blind spots in understanding better than memorising them separately. What examinations and practice truly reward is the ability to choose the right concept in a new situation.

## 5個核心心智模型 / Five Core Mental Models

### 模型 1：抽樣推論 / Sampling

Ronald Fisher (1925) 建立實驗設計推論。推廣取決代表性非僅大小，大而偏樣本精確地錯。

Ronald Fisher (1925) established inference in experimental design. Generalisation depends on representativeness, not merely on size; a large but biased sample is precisely wrong.

隨機抽樣支持推廣，隨機分配支持因果，不可混淆。方便樣本須限定結論。

Random sampling supports generalisation, random assignment supports causal inference, and the two must not be confused. With a convenience sample, conclusions must be qualified.

**自我檢查 Self-check 1**：能否不用術語、用日常語言解釋這個模型？能否舉出支持與挑戰它的例子？若只能複述定義，理解仍停留在記憶層次。

**Self-check 1**: Can you explain this model in everyday language without using technical terms? Can you give examples that support it and that challenge it? If you can only repeat the definition, your understanding is still at the level of memory.

### 模型 2：概率思維 / Probability

顯著性問若零假設為真數據多不尋常，不是零假設為真機率。Jacob Cohen (1994) 批評把顯著當開關。

Statistical significance asks how unusual the data would be if the null hypothesis were true; it is not the probability that the null hypothesis is true. Jacob Cohen (1994) criticised treating significance as an on-off switch.

基率重要：罕見事件陽性篩查多假陽性，忽略基率是常見錯誤。

Base rates matter: for rare events, most positive screening results are false positives, and ignoring the base rate is a common error.

**自我檢查 Self-check 2**：能否不用術語、用日常語言解釋這個模型？能否舉出支持與挑戰它的例子？若只能複述定義，理解仍停留在記憶層次。

**Self-check 2**: Can you explain this model in plain, everyday words rather than jargon? Can you offer an example that supports it and one that challenges it? If you can only recite the definition, understanding remains mere memorisation.

### 模型 3：測量層次 / Measurement

Stanley Stevens (1946) 區分名目順序等距等比，決定可用運算。溫度可加減不可言倍數，金額可。

Stanley Stevens (1946) distinguished nominal, ordinal, interval and ratio scales, which determine what operations are permissible. Temperature can be added and subtracted but cannot be expressed in multiples; amounts of money can.

構念效度更重要：數字精確不代表測到目標。先問操作化與信度。

Construct validity matters more: precise numbers do not mean the target has been measured. Ask first about operationalisation and reliability.

**自我檢查 Self-check 3**：能否不用術語、用日常語言解釋這個模型？能否舉出支持與挑戰它的例子？若只能複述定義，理解仍停留在記憶層次。

**Self-check 3**: Could you explain this model to someone using ordinary language and no technical terms? Could you give supporting and challenging examples? Merely reproducing the definition means understanding has not gone beyond memory.

### 模型 4：效度 / Validity

Donald Campbell 與 Julian Stanley (1963) 系統化效度威脅。實驗室提高內在效度可能降低外在效度。

Donald Campbell and Julian Stanley (1963) systematised threats to validity. A laboratory may increase internal validity while reducing external validity.

好設計取捨並明示，推廣需理論說明機制適用人群情境。

Good design makes trade-offs and states them explicitly; generalisation requires theory explaining to which populations and situations the mechanism applies.

**自我檢查 Self-check 4**：能否不用術語、用日常語言解釋這個模型？能否舉出支持與挑戰它的例子？若只能複述定義，理解仍停留在記憶層次。

**Self-check 4**: Can you put this model into everyday language without terminology? Can you think of examples that support it and examples that challenge it? If definition-recall is all you can do, your grasp is still at the memorisation level.

### 模型 5：效應量 / Effect size

Cohen (1988) 效應量框架。大樣本微小效應顯著，小樣本大效應不顯著。報告效應量區間精確顯著性。

Cohen (1988) provided the effect-size framework. With a large sample a tiny effect can be significant, and with a small sample a large effect can be non-significant. Report the effect size, the interval and the exact significance level.

實踐重要依脈絡：全人口小效應可能重要，昂貴治療小效應可能不值得。

Practical importance depends on context: a small effect across a whole population may matter, whereas a small effect of an expensive treatment may not be worthwhile.

**自我檢查 Self-check 5**：能否不用術語、用日常語言解釋這個模型？能否舉出支持與挑戰它的例子？若只能複述定義，理解仍停留在記憶層次。

**Self-check 5**: Are you able to explain this model in daily language, avoiding technical terms? Are you able to give examples for and against it? Being able only to repeat its definition shows understanding stuck at memory.

## 3個根本分歧 / Three Fundamental Disagreements

### 分歧 1：頻率貝葉斯

**甲方最強論點 Side A — strongest case**

頻率派參數固定數據隨機，區間是長期覆蓋率。Jerzy Neyman 與 Egon Pearson (1933) 建立檢定理論。

For frequentists, parameters are fixed and data are random, and an interval expresses long-run coverage. Jerzy Neyman and Egon Pearson (1933) established testing theory.

**乙方最強論點 Side B — strongest case**

貝葉斯參數有分佈，結合先驗數據得後驗，Thomas Bayes (1763) 定理核心，可信區間可直接解讀。

For Bayesians, parameters have distributions, and combining prior information with data yields a posterior, with Thomas Bayes's (1763) theorem at the core; a credible interval can be interpreted directly.

**裁決 Adjudication**

裁決：回答不同問題。明示假設而非門派忠誠，決策與先驗重要時貝葉斯更自然。

Adjudication: they answer different questions. State assumptions explicitly rather than showing loyalty to a school; when decisions and priors matter, the Bayesian approach is more natural.

### 分歧 2：顯著檢定價值

**甲方最強論點 Side A — strongest case**

支持者認為檢定是探索工具，配合效應量仍有用。

Supporters hold that testing is an exploratory tool and, combined with effect sizes, is still useful.

**乙方最強論點 Side B — strongest case**

Cohen (1994) 指二分思維分析彈性發表偏誤使檢定被濫用。

Cohen (1994) pointed out that dichotomous thinking, analytic flexibility and publication bias lead tests to be misused.

**裁決 Adjudication**

裁決：保留但降格為證據一環，預註冊報告效應區間做複製。問題在激勵制度。

Adjudication: retain testing but demote it to one link in the evidence, preregister, report effects and intervals, and replicate. The problem lies in the incentive system.

### 分歧 3：統計實踐意義

**甲方最強論點 Side A — strongest case**

顯著提供共同語言篩選效應。

Significance provides a common language for screening effects.

**乙方最強論點 Side B — strongest case**

實踐意義問是否值得行動，Jacobson 與 Truax (1991) 評估回到正常功能。

Practical significance asks whether something is worth acting on; Jacobson and Truax (1991) assessed return to normal functioning.

**裁決 Adjudication**

裁決：先確認可信，再以成本收益價值判斷行動。只報顯著不完整。

Adjudication: first confirm credibility, then judge action by costs, benefits and values. Reporting only significance is incomplete.

## 10條深度理解問題 / Ten Deep Understanding Questions

1. 顯著性剛低於與高於門檻解讀應否不同？
   Should interpretation differ for significance just below versus just above the threshold?
2. 為何增大樣本提高力不改變效應量？
   Why does increasing the sample size raise power without changing the effect size?
3. 小相關顯著大相關不顯著如何解釋？
   How can a small correlation be significant while a large correlation is not?
4. 兩類錯誤如何權衡？為何審判更不能容忍第一類？
   How should the two types of error be balanced? Why can a trial less tolerate a Type I error?
5. 置信與可信區間區別？舉例。
   What is the difference between a confidence interval and a credible interval? Give an example.
6. 方差分析邏輯與檢定關係？為何不能連續兩組檢定？
   What is the logic of analysis of variance and its relation to testing? Why can two-group tests not be run repeatedly?
7. 迴歸幾何解釋？標準化係數何時更有力？
   What is the geometric interpretation of regression? When is a standardised coefficient more powerful?
8. 中介調節如何區分？比較經典與自助法。
   How are mediation and moderation distinguished? Compare the classic approach with the bootstrap method.
9. 數據診斷從何開始？為何先探索分析？
   Where does data diagnostics begin? Why do exploratory analysis first?
10. 編輯要求哪些統計資訊？邏輯是甚麼？
   What statistical information do editors require? What is the logic?

建議先合上詳解，逐題寫下答案提綱，再對照後文。深度問題的價值在於暴露推理鏈缺失的一環：是概念混淆、證據類型判斷錯誤，還是忽略邊界條件？

It is recommended that you first close the solutions, write an outline answer to each question in turn, and then compare it with what follows. The value of deep questions lies in exposing the missing link in the chain of reasoning: is it conceptual confusion, a mistaken judgement about the type of evidence, or neglect of boundary conditions?

## Deep Dive 專題深挖

### Deep Dive 1：中央極限

平均抽樣分佈隨樣本趨常態，標準誤隨平方根下降。樣本四倍標準誤才減半，精確度收益遞減。

The sampling distribution of the mean approaches normality as the sample grows, and the standard error falls with the square root. The sample must quadruple for the standard error to halve, so gains in precision diminish.

定理不修復抽樣偏誤，偏誤被更精確估計。

The theorem does not repair sampling bias; the bias is merely estimated more precisely.

### Deep Dive 2：統計力

力取決效應樣本水準設計。事前分析定樣本，事後以觀察效應算力是循環。

Power depends on the effect, the sample, the significance level and the design. A priori analysis determines the sample size; calculating power afterwards from the observed effect is circular.

低力漏真效應且顯著結果誇大效應。設計投資勝事後解釋。

Low power misses true effects, and significant results exaggerate effects. Investing in design beats explaining afterwards.

### Deep Dive 3：多重比較

比較越多假陽性越高。方差分析整體檢定再校正事後比較。

The more comparisons there are, the higher the false-positive rate. Analysis of variance gives an overall test, followed by corrected post-hoc comparisons.

探索可多重比較但標明探索，以新數據驗證。

Exploration may involve multiple comparisons, but label it as exploration and verify it with new data.

### Deep Dive 4：迴歸診斷

線性獨立等方差殘差假設影響推論。殘差影響點共線性診斷是分析部分。

Assumptions about linearity, independence, equal variance and residuals affect inference. Diagnosing residuals, influential points and collinearity is part of the analysis.

變量多不必然好，過度擬合新數據崩潰，交叉驗證評估推廣。

More variables are not necessarily better; overfitting collapses on new data, and cross-validation assesses generalisation.

### Deep Dive 5：缺失異常

缺失機制決定處理，刪除可能偏誤，多重插補假設下穩健。

The missing-data mechanism determines how missingness is handled; deletion may cause bias, and multiple imputation is robust under its assumptions.

異常先查輸入錯誤，刪除規則預先訂明做敏感度分析。

For outliers, first check for data-entry errors; specify deletion rules in advance and carry out sensitivity analysis.

## 形式模型與方程 / Formal Models and Equations

以下方程把文字理論壓縮成可檢驗關係。每條附符號說明與含義；讀者應能指出參數改變時預測如何改變，以及甚麼數據會推翻形式化。

The following equations compress verbal theory into testable relationships. Each is accompanied by an explanation of its symbols and meaning; readers should be able to indicate how predictions change when a parameter changes, and what data would overturn the formalisation.

$$SE = \frac{s}{\sqrt{n}}$$

標準誤是標準差除樣本平方根，樣本越大越精確但收益遞減。

The standard error is the standard deviation divided by the square root of the sample size; the larger the sample, the more precise the estimate, but with diminishing returns.

$$t = \frac{\bar{X}_1 - \bar{X}_2}{SE_{diff}}$$

檢定統計量是平均差除差標準誤，訊號對噪音比。

The test statistic is the mean difference divided by the standard error of the difference, a signal-to-noise ratio.

$$d = \frac{\bar{X}_1 - \bar{X}_2}{s_p}$$

效應量標準化差異，參考值須依領域解讀。

An effect size is a standardised difference, and reference values must be interpreted according to the field.

$$\hat{Y} = b_0 + b_1 X_1 + b_2 X_2$$

多元迴歸係數是控制其他變量時增加一單位預期變化。

A multiple-regression coefficient is the expected change for a one-unit increase when the other variables are held constant.

$$P(H \mid D) = \frac{P(D \mid H) P(H)}{P(D)}$$

貝葉斯後驗與似然乘先驗成正比，先驗是明示既有證據。

The Bayesian posterior is proportional to the likelihood multiplied by the prior, and the prior is explicit existing evidence.

$$F = \frac{MS_{between}}{MS_{within}}$$

方差分析比較組間組內變異，比值大表示差異超隨機波動。

Analysis of variance compares between-group with within-group variation; a large ratio indicates differences exceeding random fluctuation.

## 圖解總覽 / Visual Overview

### 圖一 概念地圖 mindmap

```mermaid
mindmap
  root((量化方法))
    抽樣
      代表性
      隨機化
    推論
      檢定
      區間
    效應
      大小
      精確度
    設計
      效度
      統計力
```

### 圖二 分析流程 flowchart

```mermaid
flowchart TD
  A[研究問題] --> B[設計抽樣]
  B --> C[收集數據]
  C --> D[探索診斷]
  D --> E[正式分析]
  E --> F[報告效應區間]
```

### 圖三 實驗程序 sequence

```mermaid
sequenceDiagram
  participant R as 研究者
  participant P as 參與者
  R->>P: 隨機分配
  P-->>R: 完成測量
  R->>R: 分析數據
  R-->>P: 說明結果
```

### 圖四 假設 state

```mermaid
stateDiagram-v2
  [*] --> 零假設
  零假設 --> 拒絕零假設
  零假設 --> 未拒絕零假設
  拒絕零假設 --> 複製驗證
  未拒絕零假設 --> 檢視統計力
```

### 圖五 變異 pie

```mermaid
pie title 變異來源示意
  "組間" : 30
  "組內" : 55
  "測量誤差" : 15
```

### 圖六 統計史 timeline

```mermaid
timeline
  title 里程碑
  1763 : Bayes 定理
  1925 : Fisher 設計
  1933 : Neyman Pearson
  1946 : Stevens 測量
  1988 : Cohen 效應量
```

## 詳解 / Solutions

### 詳解 1 / Solution 1

**題目回顧**：門檻解讀

**Question review**: Interpreting the threshold

門檻兩側證據幾乎相同，二分是慣例非斷裂。報告精確值效應區間，以複製累積。

Evidence on the two sides of the threshold is almost identical; the dichotomy is convention, not a discontinuity. Report exact values, effects and intervals, and accumulate evidence through replication.

剛過稱發現剛不過稱無效應製造文獻扭曲。

Calling a result just over the line a discovery and one just under it no effect creates distortion in the literature.

### 詳解 2 / Solution 2

**題目回顧**：樣本效應

**Question review**: Sample size and effect

效應量是總體參數不含樣本，增大樣本降低標準誤提高偵測。先定最小有意義效應再算樣本。

An effect size is a population parameter that does not contain the sample; increasing the sample lowers the standard error and improves detection. First set the smallest meaningful effect, then calculate the sample size.

盲目增大使無意義效應顯著浪費資源。

Blindly increasing the sample makes meaningless effects significant and wastes resources.

### 詳解 3 / Solution 3

**題目回顧**：相關顯著

**Question review**: Significance of a correlation

顯著受效應與樣本影響，大樣本小相關顯著，小樣本大相關區間寬。

Significance is affected by both effect and sample: with a large sample a small correlation is significant, while with a small sample a large correlation has a wide interval.

報告相關樣本區間，不只顯著與否。

Report the correlation, the sample and the interval, not only whether it is significant.

### 詳解 4 / Solution 4

**題目回顧**：錯誤權衡

**Question review**: Balancing the errors

降第一類通常升第二類，除非增大樣本改善測量。審判寧縱勿枉是價值判斷，篩查寧假陽性不漏診。

Reducing Type I error usually raises Type II error, unless the sample is increased or measurement improved. In a trial, preferring to let the guilty go free rather than convict the innocent is a value judgement; in screening, false positives are preferred to missed diagnoses.

權衡依後果明示非自動慣例。

The balance should be stated explicitly according to the consequences, not left to automatic convention.

### 詳解 5 / Solution 5

**題目回顧**：兩區間

**Question review**: The two intervals

置信區間是程序覆蓋率，單一區間無參數機率。可信區間在先驗模型下是後驗機率。

A confidence interval expresses the coverage rate of a procedure, and a single interval carries no probability for the parameter. A credible interval, under a prior and a model, is a posterior probability.

數值可近含義不同，註明方法先驗。

The numbers may be similar while the meanings differ; state the method and the prior.

### 詳解 6 / Solution 6

**題目回顧**：方差分析

**Question review**: Analysis of variance

比較組間組內變異整體控制多重錯誤，兩組時與檢定等價。連續檢定膨脹假陽性。

Comparing between-group with within-group variation controls multiple errors overall, and with two groups it is equivalent to the test. Repeated testing inflates false positives.

整體顯著後校正事後比較報告效應。

After a significant overall result, use corrected post-hoc comparisons and report effects.

### 詳解 7 / Solution 7

**題目回顧**：迴歸幾何

**Question review**: The geometry of regression

迴歸線使殘差平方和最小。標準化以標準差為單位便於比較不同量尺。

The regression line minimises the sum of squared residuals. Standardisation uses the standard deviation as the unit, making different scales easier to compare.

標準化依樣本變異跨研究謹慎，原始單位貼近決策。

Standardisation depends on sample variation, so be cautious across studies; raw units are closer to decisions.

### 詳解 8 / Solution 8

**題目回顧**：中介調節

**Question review**: Mediation and moderation

中介回答機制經何傳遞，調節回答條件何時更強以交互表示。

Mediation answers through what mechanism an effect is transmitted; moderation answers under what conditions it is stronger, expressed as an interaction.

自助法估間接效應區間優逐步法，但因果需時間順序混淆控制。

The bootstrap method for estimating the interval of an indirect effect is superior to the stepwise method, but causality requires temporal order and control of confounding.

### 詳解 9 / Solution 9

**題目回顧**：探索分析

**Question review**: Exploratory analysis

查缺失輸入分佈異常線性殘差再正式檢定，發現問題模式。

Check missingness, data entry, distributions, outliers, linearity and residuals before formal testing, to discover problems and patterns.

探索假設標明探索，以新數據驗證避免雙重使用。

Label exploratory hypotheses as exploratory and verify them with new data to avoid double use.

### 詳解 10 / Solution 10

**題目回顧**：報告標準

**Question review**: Reporting standards

精確顯著效應區間樣本排除信度力依據數據可得性，讓讀者評估並複製。

Report exact significance, effects, intervals, sample, exclusions, reliability, the basis for power and data availability, so readers can evaluate and replicate.

透明把信任轉到可檢查證據。

Transparency transfers trust to checkable evidence.

## 學習計劃與練習 / Study Plan and Practice

以下計劃把本章轉化為四週可執行安排。重點是間隔提取練習，而非重讀劃線。

The following plan turns this chapter into an executable four-week arrangement. The emphasis is spaced retrieval practice, not rereading and highlighting.

### 第 1 週 Week 1

- 閱讀核心模型並合上教材默寫要點。
  Read the core models and, with the textbook closed, write out the key points from memory.
- 完成兩條深度問題的提綱。
  Complete outlines for two of the deep questions.
- 整理錯題與概念混淆清單。
  Organise a list of mistakes and conceptual confusions.
- 用新例子檢驗每個模型。
  Test each model with a new example.
- 與同儕互相提問並記錄分歧。
  Question each other with a peer and record disagreements.

### 第 2 週 Week 2

- 閱讀核心模型並合上教材默寫要點。
  Study the core models, then close the book and reproduce the main points from memory.
- 完成兩條深度問題的提綱。
  Write outline answers to two deep-understanding questions.
- 整理錯題與概念混淆清單。
  Compile your errors and the concepts you confuse into a list.
- 用新例子檢驗每個模型。
  Check every model against a fresh example.
- 與同儕互相提問並記錄分歧。
  Quiz one another with a partner and note where you disagree.

### 第 3 週 Week 3

- 閱讀核心模型並合上教材默寫要點。
  Go through the core models and, without looking at the text, set down their essentials.
- 完成兩條深度問題的提綱。
  Draft outlines answering a further two deep questions.
- 整理錯題與概念混淆清單。
  Sort out a list of wrong answers and muddled concepts.
- 用新例子檢驗每個模型。
  Try each model out on a new case.
- 與同儕互相提問並記錄分歧。
  Ask each other questions with a fellow student and record any differences.

### 第 4 週 Week 4

- 閱讀核心模型並合上教材默寫要點。
  Review the core models, shut the textbook, and recall the key points in writing.
- 完成兩條深度問題的提綱。
  Prepare outlines for two more of the deep questions.
- 整理錯題與概念混淆清單。
  Put together a list of mistakes and concepts that get confused.
- 用新例子檢驗每個模型。
  Use a novel example to test every model.
- 與同儕互相提問並記錄分歧。
  Take turns questioning a peer and write down points of disagreement.

### 練習原則 Practice principles

- 先提取後對照，錯誤最有學習價值。
  Retrieve first and compare afterwards; errors have the greatest learning value.
- 例子要換情境，避免只記原例。
  Change the context of examples, to avoid remembering only the original example.
- 每個主張標明證據類型。
  Label the type of evidence for every claim.
- 每個結論寫出邊界條件。
  Write out the boundary conditions for every conclusion.
- 定期回顧舊章節做間隔複習。
  Regularly revisit earlier chapters for spaced review.
- 把術語中英對照做成卡片。
  Turn the Chinese-English terminology pairs into cards.
- 練習向外行解釋專業概念。
  Practise explaining professional concepts to laypeople.
- 考試前以限時提綱代替重讀。
  Before an examination, replace rereading with timed outlines.

## 統計計算實作與實證錨點補充 / Worked Calculations and Empirical Anchors

### 先分清四種問題：描述、推論、預測、因果

量化方法最常見的錯誤不是算錯，而是用錯工具回答問題。描述統計回答「這批資料長甚麼樣」；推論統計回答「由樣本能對母群說甚麼」；預測模型回答「給新個案一個估計有多準」；因果推論回答「若介入改變，結果會否改變」。同一迴歸係數可以服務預測，卻不自動服務因果，因為混淆、反向因果與選擇偏差不會被顯著性消除。Fisher (1925) 建立顯著檢定與實驗設計傳統，Neyman and Pearson (1933) 補上兩類錯誤與檢定力框架，Cohen (1988) 把效應量與統計力帶入心理學日常；三者合起來才是完整判讀：證據強度、錯誤風險、效應大小缺一不可。

The most common error in quantitative methods is not miscalculation, but using the wrong tool to answer the question. Descriptive statistics answer "what does this batch of data look like"; inferential statistics answer "what can be said about the population from the sample"; predictive models answer "how accurate is an estimate for a new case"; and causal inference answers "if an intervention changed, would the outcome change". The same regression coefficient can serve prediction without automatically serving causation, because confounding, reverse causation and selection bias are not eliminated by significance. Fisher (1925) established the tradition of significance testing and experimental design, Neyman and Pearson (1933) added the framework of the two types of error and test power, and Cohen (1988) brought effect sizes and statistical power into everyday psychology; only the three together give a complete reading: strength of evidence, risk of error and size of effect are all indispensable.

### Worked example 一：平均、標準差與標準誤不要混淆

五名學生反應時間增益分數為 12、14、15、13、16。平均 $\bar{x}=(12+14+15+13+16)/5=70/5=14$。離均差為 -2、0、1、-1、2，平方和 $4+0+1+1+4=10$。樣本變異數除以 $n-1$ 而非 $n$，因為用樣本平均估計母群平均損失一個自由度：$s^2=10/4=2.5$，標準差 $s=\sqrt{2.5}\approx1.58$，描述個體之間散佈。平均數標準誤 $SE=s/\sqrt{n}=1.58/\sqrt{5}\approx0.71$，描述樣本平均作為母群估計的不確定性。報告時把 SD 與 SE 混用會嚴重誤導：圖中誤差棒若是 SE，看起來比個體散佈窄得多。寫作規範是圖註明誤差棒定義，正文同時給平均、標準差、樣本量與信賴區間。

The reaction-time gain scores of five students are 12, 14, 15, 13 and 16. The mean is $\bar{x}=(12+14+15+13+16)/5=70/5=14$. The deviations from the mean are -2, 0, 1, -1 and 2, and the sum of squares is $4+0+1+1+4=10$. The sample variance divides by $n-1$ rather than $n$, because estimating the population mean with the sample mean loses one degree of freedom: $s^2=10/4=2.5$, and the standard deviation is $s=\sqrt{2.5}\approx1.58$, describing the spread among individuals. The standard error of the mean is $SE=s/\sqrt{n}=1.58/\sqrt{5}\approx0.71$, describing the uncertainty of the sample mean as an estimate of the population. Mixing up SD and SE in reporting is seriously misleading: if the error bars in a figure are SEs, they look much narrower than the spread of individuals. The writing convention is to state the definition of the error bars in the figure note, and to give the mean, standard deviation, sample size and confidence interval together in the text.

### Worked example 二：獨立樣本 t 檢定全流程

假設新記憶訓練組 $n_1=20$、平均 52、標準差 8；對照組 $n_2=20$、平均 46、標準差 10。第一步算合併變異數：$s_p^2=[19(8^2)+19(10^2)]/38=(1216+1900)/38=82$，$s_p\approx9.06$。第二步算平均差標準誤：$SE_{diff}=9.06\sqrt{1/20+1/20}=9.06\times0.316\approx2.86$。第三步 $t=(52-46)/2.86\approx2.10$，自由度 38，雙尾 $p\approx0.043$。第四步效應量 $d=6/9.06\approx0.66$，屬中至大。第五步 95% 信賴區間：臨界值約 2.024，區間 $6\pm2.024\times2.86=6\pm5.80$，即約 $[0.20,11.80]$。完整結論不是「訓練有效，p 小於 .05」，而是「平均高 6 分，d 約 0.66，但區間下限接近零，估計仍不精確，需要更大樣本複製」。若兩組變異明顯不等或樣本量不等，應改用 Welch t 檢定；若分佈嚴重偏斜或有極端異常值，要檢查資料生成過程，考慮穩健方法而非機械刪除不順眼的數據。

Suppose a new memory-training group has $n_1=20$, a mean of 52 and a standard deviation of 8, while the control group has $n_2=20$, a mean of 46 and a standard deviation of 10. In the first step, calculate the pooled variance: $s_p^2=[19(8^2)+19(10^2)]/38=(1216+1900)/38=82$, so $s_p\approx9.06$. In the second step, calculate the standard error of the mean difference: $SE_{diff}=9.06\sqrt{1/20+1/20}=9.06\times0.316\approx2.86$. In the third step, $t=(52-46)/2.86\approx2.10$, with 38 degrees of freedom and a two-tailed $p\approx0.043$. In the fourth step, the effect size is $d=6/9.06\approx0.66$, which is medium to large. In the fifth step, the 95% confidence interval: the critical value is about 2.024, and the interval is $6\pm2.024\times2.86=6\pm5.80$, that is, about $[0.20,11.80]$. The complete conclusion is not "the training works, p is less than .05", but "the mean is 6 points higher, d is about 0.66, but the lower bound of the interval is close to zero, the estimate is still imprecise, and replication with a larger sample is needed". If the two groups' variances clearly differ or the sample sizes are unequal, use Welch's t-test instead; if the distribution is severely skewed or there are extreme outliers, examine the data-generating process and consider robust methods rather than mechanically deleting data that look unpleasing.

### Worked example 三：相關、迴歸與殘差

設焦慮分數 $x$ 與表現 $y$ 相關 $r=0.60$，$SD_x=5$、$SD_y=10$、平均分別為 50 與 70。斜率 $b=r(SD_y/SD_x)=0.60\times2=1.2$，即 $x$ 每高 1 分，預測 $y$ 高 1.2 分；截距 $a=70-1.2\times50=10$，方程 $\hat{y}=10+1.2x$。當 $x=55$，$\hat{y}=76$。$R^2=0.36$ 表示模型解釋 36% 變異，殘差標準差 $10\sqrt{1-0.36}=8$，所以個人預測仍有約正負 16 分的 95% 粗略範圍。判讀陷阱有三：相關對異常值敏感，要看散點圖；關係可能非線性，例如焦慮與表現常呈倒 U 形，線性 $r$ 接近零不代表無關係；迴歸預測不證明焦慮造成表現改變，可能有睡眠、能力與考試難度等第三變量。報告迴歸時要給斜率單位、信賴區間、$R^2$、殘差診斷與預測範圍，而不是只給 p 值。

Suppose anxiety scores $x$ and performance $y$ correlate at $r=0.60$, with $SD_x=5$, $SD_y=10$ and means of 50 and 70 respectively. The slope is $b=r(SD_y/SD_x)=0.60\times2=1.2$, meaning that for each 1-point increase in $x$, predicted $y$ rises by 1.2 points; the intercept is $a=70-1.2\times50=10$, and the equation is $\hat{y}=10+1.2x$. When $x=55$, $\hat{y}=76$. $R^2=0.36$ means the model explains 36% of the variance, and the residual standard deviation is $10\sqrt{1-0.36}=8$, so an individual prediction still has a rough 95% range of about plus or minus 16 points. There are three interpretive traps: correlations are sensitive to outliers, so look at the scatterplot; the relationship may be non-linear, for example anxiety and performance often form an inverted U, and a linear $r$ near zero does not mean there is no relationship; and regression prediction does not prove that anxiety causes changes in performance, as there may be third variables such as sleep, ability and examination difficulty. When reporting a regression, give the units of the slope, the confidence interval, $R^2$, residual diagnostics and the prediction range, not only the p-value.

### Worked example 四：卡方檢定、勝算比與效應量

隨機試驗中治療組 50 人有 30 人改善，對照組 50 人有 20 人改善。總改善 50 人、未改善 50 人，每組期望次數都是 25。卡方 $\chi^2=\sum (O-E)^2/E$，四格各貢獻 $(5^2)/25=1$，總計 $\chi^2=4.00$，自由度 1，$p\approx0.046$。效應量 $\phi=\sqrt{\chi^2/N}=\sqrt{4/100}=0.20$。勝算比 $OR=(30/20)/(20/30)=2.25$，但風險比只是 $(30/50)/(20/50)=1.50$，絕對差是 20 個百分點，需治人數 $1/0.20=5$。同一結果用勝算比說「機會高 2.25 倍」容易誇大，因為勝算不等於概率。臨床與政策溝通應優先給絕對差與需治人數，再補相對指標與信賴區間。若期望次數太小，卡方近似不可靠，應考慮 Fisher 精確檢定或精確方法。

In a randomised trial, 30 of 50 people in the treatment group improve and 20 of 50 in the control group improve. In total, 50 people improve and 50 do not, and the expected count in each group is 25. The chi-square is $\chi^2=\sum (O-E)^2/E$; each of the four cells contributes $(5^2)/25=1$, giving $\chi^2=4.00$ in total, with 1 degree of freedom and $p\approx0.046$. The effect size is $\phi=\sqrt{\chi^2/N}=\sqrt{4/100}=0.20$. The odds ratio is $OR=(30/20)/(20/30)=2.25$, but the risk ratio is only $(30/50)/(20/50)=1.50$, the absolute difference is 20 percentage points, and the number needed to treat is $1/0.20=5$. Expressing the same result with the odds ratio as "2.25 times the chance" easily exaggerates it, because odds are not probabilities. Clinical and policy communication should give the absolute difference and the number needed to treat first, then add relative indices and confidence intervals. If expected counts are too small, the chi-square approximation is unreliable, and Fisher's exact test or exact methods should be considered.

### Worked example 五：多重比較與統計力

若做 20 次獨立檢定、每次顯著水準 0.05，即使所有虛無假設都真，至少一次假陽性的概率是 $1-0.95^{20}\approx1-0.358=0.642$，即約 64%。這就是 Simmons, Nelson and Simonsohn (2011) 指出研究者自由度危險的原因：多個因變量、多次窺看數據、選擇性報告條件，都會膨脹假陽性。修正方法包括預先指定主要結果、Bonferroni 或 false discovery rate 控制、以及把探索性分析明確標籤。統計力方面，雙組比較要偵測 $d=0.50$、顯著水準 0.05、力 0.80，每組約需 64 人；若每組只有 20 人，力約三成多，陰性結果幾乎不能排除中效應。Cohen (1988) 的核心警告正是心理學長期樣本太小，令文獻充滿不穩定估計。設計研究時應先定最小有意義效應，再算樣本量，而不是做完才用觀察效應做事後力分析。

If 20 independent tests are carried out, each at a significance level of 0.05, then even if all the null hypotheses are true, the probability of at least one false positive is $1-0.95^{20}\approx1-0.358=0.642$, that is, about 64%. This is why Simmons, Nelson and Simonsohn (2011) pointed to the danger of researcher degrees of freedom: multiple dependent variables, repeatedly peeking at the data, and selectively reporting conditions all inflate false positives. Remedies include specifying the primary outcome in advance, Bonferroni or false discovery rate control, and clearly labelling exploratory analyses. As for statistical power, a two-group comparison to detect $d=0.50$ at a significance level of 0.05 with power of 0.80 needs about 64 people per group; with only 20 per group, power is only a little over 30%, and a negative result can hardly rule out a medium effect. Cohen's (1988) central warning was precisely that psychology's samples have long been too small, leaving the literature full of unstable estimates. When designing a study, first set the smallest meaningful effect and then calculate the sample size, rather than doing a post-hoc power analysis with the observed effect after the fact.

### 實證錨點表：方法史上的關鍵教訓

| 文獻 | 教訓 | 對日常分析的要求 |
|---|---|---|
| Meehl (1967) | 大樣本下幾乎任何虛無假設都會被拒絕，因為真實世界效應很少恰好為零 | 問效應是否大到有理論或實務意義，而非只問是否顯著 |
| Cohen (1988) | 效應量與統計力是設計語言，不是事後裝飾 | 報告 d、r、勝算比等並解釋情境意義 |
| Ioannidis (2005) | 低先驗概率、小樣本、多重檢定與發表偏誤下，已發表顯著結果多數可為假 | 對驚人新發現要求獨立複製與預先註冊 |
| Simmons, Nelson and Simonsohn (2011) | 研究者自由度可把假陽性率推高至遠超 5% | 預先登記樣本量、排除準則與主要分析 |
| Open Science Collaboration (2015) | 100 項研究複製中約 36% 達顯著，效應平均減半 | 用統合分析與多實驗室複製估計真實效應 |
| Gelman and Loken (2014) | 即使無刻意 p-hacking，依資料選擇分析路徑也會造成分岔路徑花園問題 | 區分探索與驗證，報告分析選擇敏感度 |
| Lakens (2017) 等價檢定傳統 | 不顯著不等於證明無效應 | 要主張「無有意義差異」，用等價界限做 TOST 檢定 |
| APA Task Force on Statistical Inference (1999) | 顯著檢定只是工具箱一員 | 給效應量、信賴區間、圖形與假設檢查 |

### 雙語術語擴充

| English | 中文 | 判讀要點 |
|---|---|---|
| Sampling distribution | 抽樣分佈 | 重覆抽樣時統計量的分佈，推論的基礎 |
| Standard error | 標準誤 | 估計量的抽樣不確定性，不同於標準差 |
| Confidence interval | 信賴區間 | 與資料相容的參數值範圍，程序覆蓋率為 95% |
| Type I error | 第一類錯誤 | 虛無為真時誤拒 |
| Type II error | 第二類錯誤 | 真有效應時未能偵測 |
| Statistical power | 統計力 | 真有效應時正確偵測的概率 |
| Effect size | 效應量 | 差異或關係大小的標準化或原始單位度量 |
| P-hacking | p 值操弄 | 利用分析彈性追逐顯著 |
| Preregistration | 預先註冊 | 事先鎖定假設與主要分析 |
| Multiple comparisons | 多重比較 | 多次檢定膨脹家族錯誤率 |
| Regression to the mean | 向平均回歸 | 極端分數下次傾向較不極端 |
| Heteroscedasticity | 異質變異 | 殘差散佈隨預測值改變 |
| Multicollinearity | 多重共線性 | 預測變量高度相關令係數不穩定 |
| Missing at random | 隨機缺失 | 缺失可由已觀察變量解釋的假設 |
| Sensitivity analysis | 敏感度分析 | 換假設或方法看結論是否穩健 |
| Equivalence testing | 等價檢定 | 主動檢驗效應是否小於有意義界限 |

### 誤解澄清

第一，p 值不是虛無假設為真的概率，也不是效應為真的概率；它是假設虛無與模型正確時，得到至少同樣極端資料的概率。第二，95% 信賴區間不是「真值有 95% 概率在此區間」的頻率學派說法，正確理解是程序長期覆蓋率，實務上可讀作相容值範圍。第三，不顯著不等於無效應，可能只是力不足；要看區間是否排除有意義效應。第四，控制變量越多越好是錯的：控制中介變量會消去真效應，控制碰撞變量會製造假關聯，因果圖應先於迴歸。第五，異常值不可因「影響顯著」而刪除；先查記錄錯誤，再預先定穩健方法並報告含與不含異常值的結果。第六，量表分數是序數還是等距要論證，不能因軟件能算平均便假設間距相等；但亦不需教條，重點是結論對測量假設是否穩健。

First, a p-value is not the probability that the null hypothesis is true, nor the probability that the effect is true; it is the probability, assuming the null hypothesis and the model are correct, of obtaining data at least as extreme. Second, a 95% confidence interval is not, in the frequentist account, "a 95% probability that the true value lies in this interval"; the correct understanding is the long-run coverage rate of the procedure, and in practice it can be read as a range of compatible values. Third, non-significance does not mean there is no effect; power may simply be insufficient, so check whether the interval excludes meaningful effects. Fourth, it is wrong that more control variables are always better: controlling for a mediator removes a true effect, and controlling for a collider creates a spurious association, so a causal diagram should come before regression. Fifth, outliers must not be deleted because they "affect significance"; first check for recording errors, then specify robust methods in advance and report results both with and without the outliers. Sixth, whether scale scores are ordinal or interval must be argued; one cannot assume equal intervals merely because software can compute a mean, but there is no need for dogmatism either — the point is whether the conclusion is robust to the measurement assumptions.

### 應用題詳解

**應用題一：** 研究報告「介入組進步顯著，p=.04；對照組進步不顯著，p=.20，所以介入優於對照」。錯在哪？**詳解：** 顯著與不顯著之差本身未必顯著。正確做法是直接檢定組別乘時間交互作用或平均差，給差異估計與信賴區間。兩組 p 值受各自樣本量與變異影響，不能用來比較效應大小。這是心理學文獻最常見的推論錯誤之一。

**Applied question 1:** A study reports that "the intervention group improved significantly, p=.04; the control group improved non-significantly, p=.20, so the intervention is better than the control". Where is the error? **Solution:** The difference between significant and non-significant is not itself necessarily significant. The correct approach is to test the group-by-time interaction or the mean difference directly, and to give the estimate of the difference with its confidence interval. The two groups' p-values are affected by their respective sample sizes and variances and cannot be used to compare effect sizes. This is one of the most common inferential errors in the psychology literature.

**應用題二：** 問卷信度 Cronbach's alpha 為 0.95，作者宣稱效度極佳。請評估。**詳解：** Alpha 只反映題目內部一致，題目高度重覆亦可推高 alpha；效度需要內容、因素結構、與外在準則關係、區辨效度與測量恆等性證據。信度是效度的上限條件之一，不是效度本身。若量表量錯構念，量得再一致也只是精確地量錯。

**Applied question 2:** A questionnaire's reliability, Cronbach's alpha, is 0.95, and the author claims its validity is excellent. Evaluate this. **Solution:** Alpha only reflects the internal consistency of the items, and highly repetitive items can also push alpha up; validity requires evidence about content, factor structure, relationships with external criteria, discriminant validity and measurement invariance. Reliability is one of the ceiling conditions for validity, not validity itself. If a scale measures the wrong construct, measuring it consistently is merely measuring the wrong thing precisely.

**應用題三：** 學生用 30 個預測變量迴歸 60 名參與者的幸福感，$R^2=0.70$，宣稱模型極準。請評估。**詳解：** 預測變量相對樣本太多，模型會過擬合噪音，樣本內 $R^2$ 膨脹。應報告調整 $R^2$，更重要是交叉驗證或獨立測試集表現、預測變量預先選擇理據、多重共線性與殘差診斷。若交叉驗證 $R^2$ 跌至 0.10，結論應以泛化表現為準。預測與解釋也要分開：預測準不代表每個係數是因果效應。

**Applied question 3:** A student regresses the well-being of 60 participants on 30 predictor variables, obtains $R^2=0.70$, and claims the model is extremely accurate. Evaluate this. **Solution:** There are too many predictors relative to the sample, so the model will overfit noise and the in-sample $R^2$ is inflated. Report the adjusted $R^2$, and more importantly cross-validation or independent test-set performance, the rationale for selecting predictors in advance, multicollinearity and residual diagnostics. If the cross-validated $R^2$ falls to 0.10, the conclusion should be based on generalisation performance. Prediction and explanation must also be separated: accurate prediction does not mean every coefficient is a causal effect.

**應用題四：** 兩組平均差 2 分，95% 信賴區間為 [-1, 5]，最小有意義差異定為 4 分。結論是甚麼？**詳解：** 區間包含零，也包含 4 至 5 分的有意義效應，所以既不能宣稱有效，也不能宣稱無效；結論是證據不足、估計不精確，需要更大樣本。若區間為 [-1, 2] 且等價界限為正負 4，則可支持無有意義差異。這示範信賴區間比二分顯著判斷提供更多資訊。

**Applied question 4:** The mean difference between two groups is 2 points, the 95% confidence interval is [-1, 5], and the smallest meaningful difference is set at 4 points. What is the conclusion? **Solution:** The interval contains zero and also contains meaningful effects of 4 to 5 points, so one can claim neither that it works nor that it does not; the conclusion is that the evidence is insufficient and the estimate imprecise, and a larger sample is needed. If the interval were [-1, 2] with equivalence bounds of plus or minus 4, that would support there being no meaningful difference. This demonstrates that a confidence interval provides more information than a dichotomous significance judgement.


## 一頁總結 / One-Page Summary

- 代表性決定推廣，隨機分配支持因果。
  Representativeness determines generalisation, and random assignment supports causation.
- 顯著不是效應大小也不是假設機率。
  Significance is neither effect size nor the probability of a hypothesis.
- 效應量區間是報告核心。
  Effect sizes and intervals are the core of reporting.
- 先定有意義效應與力。
  Set the meaningful effect and the power first.
- 診斷透明不可省略。
  Diagnostics and transparency cannot be omitted.

一頁記住：每個數字問估計甚麼、不確定多少、假設甚麼。能回答才算讀懂量化結果。

Remember on one page: for every number, ask what it estimates, how uncertain it is, and what it assumes. Only when you can answer those have you understood a quantitative result.

## 延伸閱讀 / Further Reading

- Fisher, R. A. (1925). Statistical Methods for Research Workers.
- Neyman, J., & Pearson, E. S. (1933). Efficient tests of hypotheses.
- Stevens, S. S. (1946). On the theory of scales of measurement.
- Campbell, D. T., & Stanley, J. C. (1963). Experimental and Quasi-Experimental Designs.
- Cohen, J. (1988). Statistical Power Analysis.
- Cohen, J. (1994). The earth is round. American Psychologist.
- Baron, R. M., & Kenny, D. A. (1986). Moderator-mediator distinction.

閱讀建議：先讀教科書建立地圖，再讀經典原文感受研究者如何提出問題，最後讀當代評論或複製研究，觀察主張如何被修正。

Reading advice: first read a textbook to build a map, then read the classic originals to feel how researchers posed their questions, and finally read contemporary commentaries or replication studies to observe how claims are revised.

