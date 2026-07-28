# PSYC7302 — Research and Quantitative Methods in Psychology
## Deep Understanding Q&A

---

## 1. 5 Core Mental Models Every Expert Shares

### 1. Statistics is a Language of Uncertainty, Not Certainty
Experts never treat a p-value or confidence interval as a binary "true/false" stamp. Every statistical result is a quantified statement of uncertainty under a model. The question is always "How uncertain are we, and under what assumptions?"

### 2. The Model is the Hypothesis
Choosing ANOVA, regression, multilevel modeling, or a Bayesian hierarchical model is itself a theoretical claim about the data-generating process. Experts treat model selection as substantive, not merely technical.

### 3. Effect Size + Precision > Statistical Significance
A tiny effect with p < .001 and a large effect with wide confidence intervals tell completely different stories. Experts prioritize the magnitude and the precision of the estimate over the arbitrary threshold of .05.

### 4. Assumptions are Never Optional
Independence, normality, homoscedasticity, linearity, no multicollinearity — these are not "nice-to-haves." When assumptions are violated, the numbers still print, but they answer a different question than the one the researcher thinks they are asking.

### 5. Power is a Design Decision, Not a Post-hoc Property
Statistical power is determined before data collection by effect size, alpha, and sample size. Experts plan sample size to detect the smallest effect they care about; they do not collect data first and then hope power is adequate.

---

## 2. 3 Places Where Experts Fundamentally Disagree

### Disagreement 1: Frequentist vs. Bayesian Foundations

**Side A (Frequentist mainstream)**  
Strongest argument: Frequentist procedures have well-understood long-run error rates. p-values and confidence intervals, when properly interpreted, provide a coherent decision framework that has supported cumulative science for a century. Switching the entire field to Bayesian methods would require re-training and re-interpreting decades of literature with little practical gain for most applied questions.

**Side B (Bayesian advocates)**  
Strongest argument: Frequentist inference answers a question scientists rarely care about ("How extreme is my data under a null I already know is false?"). Bayesian methods directly quantify uncertainty about parameters and hypotheses, incorporate prior knowledge transparently, and handle sequential sampling and complex models more naturally.

### Disagreement 2: How Strictly Should We Enforce Pre-registration and Open Data?

**Side A (Hard-line reformers)**  
Strongest argument: Without pre-registration, researchers can (and historically did) exploit researcher degrees of freedom until almost any dataset yields a significant result. Open data and code are the only practical ways to verify that analyses were conducted as claimed.

**Side B (Flexible / exploratory defenders)**  
Strongest argument: Rigid pre-registration freezes the analysis plan before the data can teach us anything unexpected. Many important discoveries in psychology came from exploratory analyses. The solution is transparent reporting of what was planned versus what was exploratory, not the abolition of exploration.

### Disagreement 3: The Role of Null Hypothesis Significance Testing (NHST) in the 21st Century

**Side A (Keep and improve NHST)**  
Strongest argument: NHST is a shared language. When combined with effect sizes, confidence intervals, and power analysis, it remains a practical tool. The problems are misuse and misinterpretation, not the logic of error control itself.

**Side B (Replace or heavily demote NHST)**  
Strongest argument: The binary reject/fail-to-reject decision encourages dichotomous thinking and publication bias. Estimation (point estimates + interval estimates) and model comparison better match the continuous nature of most psychological hypotheses.

---

## 3. 10 Questions That Expose Deep Understanding vs. Memorization

1. A study reports t(48) = 2.31, p = .025, Cohen’s d = 0.18. An expert looks at this and is only mildly interested. Why? What additional information would make this result more or less impressive?

2. You run a multiple regression and obtain a significant coefficient for X1. A reviewer asks whether multicollinearity is a problem. Explain (a) how multicollinearity can make a coefficient significant while the variable is almost useless for prediction, and (b) what diagnostics you would report.

3. Explain the difference between a Type I error and a Type II error in the context of deciding whether a new training program reduces engineer burnout. Which error is more costly in this applied setting, and why does that affect your choice of alpha and sample size?

4. A researcher says: "My p-value is .06, so the effect is almost significant; with a larger sample it would have been significant." Diagnose the conceptual errors in this statement.

5. You have a repeated-measures design with three time points. Why is it incorrect to run three separate paired t-tests without correction? What are two better analytic approaches and what assumption does each make?

6. Construct a concrete example in which a statistically significant interaction in a 2×2 ANOVA is more important than the two main effects. Then explain how a researcher who only reports main effects would mislead readers.

7. What does a 95% confidence interval actually mean? Give the correct frequentist interpretation and the common incorrect interpretation that even many published papers still use.

8. You plan a study expecting a medium effect (d = 0.5). Power analysis says you need n = 64 per group for 80% power at α = .05. After collecting data you find d = 0.25. What are the statistical and scientific implications of this discrepancy?

9. Explain why "the null hypothesis was not rejected" is not the same as "the null hypothesis is true." How should this distinction change the language you use in a Results section?

10. A dataset shows a clear non-linear relationship between stress and performance (inverted U). You fit a linear regression and obtain a non-significant slope. What has gone wrong conceptually, and what modeling approach would better capture the theory?
