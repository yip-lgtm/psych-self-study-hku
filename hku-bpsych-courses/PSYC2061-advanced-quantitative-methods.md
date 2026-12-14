# PSYC2061 — Advanced Quantitative Methods in Psychology 高階量化方法

**HKU BPsych | 6 credits | Methods Core**

本課把 t 檢驗、ANOVA、迴歸、因素分析與多層次模型放回同一線性模型家族
，訓練診斷假設、解讀交互作用、控制多重比較與處理嵌套數據。目標是知道每個參數
回答甚麼問題。原稿無關物理公式已移除。

This course puts the t test, ANOVA, regression, factor analysis and multilevel models back into the same linear-model family, training you to diagnose assumptions, interpret interactions, control multiple comparisons and handle nested data. The goal is to know what question each parameter answers. Irrelevant physics formulae in the original draft have been removed.

讀法：先用心智模型建立地圖，再用分歧檢驗證據強度，最後用深度問題與詳解把概念轉成可操作判斷。數字例子為教學演算；引用研究時須回查樣本、測量與不確定性，不可把相關直接讀成因果。

How to read this: first use the mental models to build a map, then use the disagreements to test the strength of the evidence, and finally use the deep questions and solutions to turn concepts into workable judgements. The numerical examples are teaching calculations; when citing research you must check back on the sample, measurement and uncertainty, and must not read correlation directly as causation.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| English | 中文 | 定義與判讀要點 |
|---|---|---|
| General linear model | 一般線性模型 | 線性預測子與誤差結構統一多種方法 |
| Dummy coding | 虛擬編碼 | 以 0／1 表示類別 |
| Interaction | 交互作用 | 一效應隨另一變項改變 |
| Simple effect | 簡單效應 | 調節變項特定水準下效應 |
| Effect size | 效應量 | d、f、r 與 R 平方等 |
| Multicollinearity | 多重共線性 | 預測變項高度相關令係數不穩 |
| Variance inflation factor | 變異膨脹因子 | 共線性令變異增加倍數 |
| Factor loading | 因素負荷 | 題目與潛在因素關係 |
| Communality | 共同性 | 題目變異被共同因素解釋比例 |
| Intraclass correlation | 組內相關 | 總變異中組間比例 |
| Random intercept | 隨機截距 | 各組基線可不同 |
| Random slope | 隨機斜率 | 各組效應可不同 |
| Centering | 中心化 | 減平均改善截距解讀 |
| Familywise error | 家族錯誤率 | 一組檢驗至少一次假陽性機率 |
| False discovery rate | 錯誤發現率 | 拒絕中假陽性期望比例 |
| Bootstrap | 自助法 | 重抽樣估計區間 |

## 5 個核心心智模型 / Five Core Mental Models

### 核心心智模型 1：一切常用方法皆屬線性模型

Cohen (1968) 指出 ANOVA 可用虛擬變項迴歸表示；t 檢驗、
ANCOVA、相關與多元迴歸共享最小二乘與誤差假設。理解設計矩陣便看穿方法名
稱背後的比較。

Cohen (1968) pointed out that ANOVA can be represented by dummy-variable regression; the t test, ANCOVA, correlation and multiple regression share least squares and error assumptions. Understanding the design matrix lets you see through method names to the comparison behind them.

$$\mathbf{y}=\mathbf{X}\boldsymbol{\beta}+\boldsymbol{\varepsilon}$$

### 核心心智模型 2：效應量與不確定性並報

Cohen (1988, 1992) 提供 d、f 與檢定力框架，小中大門檻
須按領域成本解讀。Kelley 與 Preacher (2012) 強調定義
與設計匹配。

Cohen (1988, 1992) provided the framework for d, f and statistical power, and the small, medium and large thresholds must be interpreted according to the costs in the field. Kelley and Preacher (2012) emphasised that the definition must match the design.

$$d=\frac{\bar X_1-\bar X_2}{SD_{pooled}},\quad \eta^2=\frac{SS_{effect}}{SS_{total}}$$

### 核心心智模型 3：交互作用先於主效應

Aiken 與 West (1991) 系統化連續調節。交互作用存在時主效應
只是平均，可能掩蓋相反簡單效應。畫圖、中心化、簡單斜率與
Johnson-Neyman 區域缺一不可。

Aiken and West (1991) systematised continuous moderation. When an interaction is present, a main effect is only an average and may mask opposite simple effects. Plotting, centering, simple slopes and the Johnson-Neyman region are all indispensable.

$$Y=b_0+b_1X+b_2Z+b_3XZ+e$$

### 核心心智模型 4：共線性是精確度問題

Marquardt (1970) 與 Belsley、Kuh、Welsch
(1980) 提供診斷。預測變項高度相關時整體預測可仍好，個別係數標準誤膨脹
、符號易翻轉。

Marquardt (1970) and Belsley, Kuh and Welsch (1980) provided diagnostics. When predictors are highly correlated, overall prediction can still be good, while the standard errors of individual coefficients inflate and their signs flip easily.

$$VIF_j=\frac{1}{1-R_j^2}$$

### 核心心智模型 5：嵌套數據需要多層次思維

Raudenbush 與 Bryk (2002)、Snijders 與
Bosker (2012) 展示學生嵌套學校、重複測量嵌套個人。忽略群集低估
標準誤，混淆組內與組間效應。

Raudenbush and Bryk (2002) and Snijders and Bosker (2012) showed students nested in schools and repeated measures nested in individuals. Ignoring clustering underestimates standard errors and confuses within-group and between-group effects.

$$ICC=\frac{\sigma^2_{between}}{\sigma^2_{between}+\sigma^2_{within}}$$

## 3 個根本分歧 / Three Fundamental Disagreements

### 根本分歧 1：頻率論與貝葉斯

**甲方最強論點：**
頻率論重視長期錯誤率與不依賴先驗，適合預註冊決策。

**Strongest argument for Side A:** Frequentism values long-run error rates and does not depend on priors, making it suitable for preregistered decisions.

**乙方最強論點：**
Kruschke (2015) 等主張後驗直接回答不確定性，貝葉斯因子可量化
支持零假設證據。

**Strongest argument for Side B:** Kruschke (2015) and others argue that the posterior directly answers questions about uncertainty, and that Bayes factors can quantify evidence in support of the null hypothesis.

**裁決：**
框架不如模型品質重要。先驗透明並做敏感度分析；兩者都不能挽救偏差設計。

**Verdict:** The framework matters less than model quality. Make priors transparent and conduct sensitivity analyses; neither approach can rescue a biased design.

### 根本分歧 2：門檻應否改為 .005

**甲方最強論點：**
.05 提供共同語言，改門檻降低發現率。

**Strongest argument for Side A:** .05 provides a common language, and changing the threshold lowers the discovery rate.

**乙方最強論點：**
Benjamin 等 (2018) 主張新發現用 .005 降低假陽性，尤其
低先驗領域。

**Strongest argument for Side B:** Benjamin et al. (2018) argued that using .005 for new discoveries reduces false positives, especially in fields with low priors.

**裁決：**
門檻隨主張強度與錯誤成本調整；重大主張需更強證據與複製。

**Verdict:** The threshold should be adjusted according to the strength of the claim and the cost of error; major claims require stronger evidence and replication.

### 根本分歧 3：SEM 驗證還是探索

**甲方最強論點：**
SEM 應由理論指定路徑，隨意加路徑是過度擬合。

**Strongest argument for Side A:** In SEM, paths should be specified by theory; adding paths arbitrarily is overfitting.

**乙方最強論點：**
嚴格驗證忽略誤設，探索性 SEM 與交叉驗證有發現價值。

**Strongest argument for Side B:** Strict confirmatory testing ignores misspecification, and exploratory SEM and cross-validation have discovery value.

**裁決：**
同一數據不能同時充分探索又驗證；探索後在新樣本確認並報告修訂。

**Verdict:** The same data cannot be used both to explore fully and to confirm; after exploration, confirm in a new sample and report the revisions.

## 10 條深度理解問題 / Ten Deep Understanding Questions

1. 主效應與簡單效應有何分別？顯著主效應為何不保證每對不同？
   How do a main effect and a simple effect differ? Why does a significant main effect not guarantee that every pair differs?
2. 如何偵測非線性？多項式與樣條代價何在？
   How is nonlinearity detected? What are the costs of polynomials and splines?
3. Bonferroni 邏輯與保守性？錯誤發現率如何計算？
   What is the logic of Bonferroni and why is it conservative? How is the false discovery rate calculated?
4. 截距理論應為零時顯著截距提示甚麼？
   When the intercept should theoretically be zero, what does a significant intercept indicate?
5. 混合效應處理甚麼結構？OLS 哪假設被違反？
   What structure do mixed effects handle? Which OLS assumption is violated?
6. 逐步計算偵測 d=.50 所需樣本。
   Calculate step by step the sample needed to detect d=.50.
7. 陡坡圖、平行分析與特徵值準則如何決定因素數？
   How do a scree plot, parallel analysis and the eigenvalue criterion decide the number of factors?
8. Baron 與 Kenny (1986) 中介步驟不足何在？自助法如何改善？
   Where are Baron and Kenny's (1986) mediation steps inadequate? How does the bootstrap improve on them?
9. 多變量離群值為何單變量看不出？Mahalanobis 如何判讀？
   Why can a multivariate outlier not be seen univariately? How is Mahalanobis distance interpreted?
10. 三層模型如何設定？組內相關告訴甚麼？
   How is a three-level model set up? What does the intraclass correlation tell you?

## Deep Dive 深度專題

### Deep Dive 1：ANOVA 分解

總平方和分解效應與誤差，F 是效應均方除誤差均方。顯著 F 只說至少一對比非
零。

The total sum of squares is decomposed into effect and error, and F is the effect mean square divided by the error mean square. A significant F only says that at least one contrast is non-zero.

$$F=\frac{SS_{effect}/df_{effect}}{SS_{error}/df_{error}}$$

### Deep Dive 2：調節與中心化

中心化令低階係數在平均水準解讀，減少非本質共線性，不改變交互檢驗。簡單斜率選
理論有意義水準，不機械用正負一標準差。

Centering lets lower-order coefficients be interpreted at the mean level, reduces nonessential collinearity, and does not change the interaction test. For simple slopes, choose theoretically meaningful levels rather than mechanically using plus and minus one standard deviation.

### Deep Dive 3：因素分析與主成分

Spearman (1904) 與 Thurstone (1947) 開創因
素分析。主成分是觀察變項組合，因素分析模型化共同與獨特變異；把主成分叫潛在因
素誇大理論含義。

Spearman (1904) and Thurstone (1947) pioneered factor analysis. A principal component is a combination of observed variables, whereas factor analysis models common and unique variance; calling a principal component a latent factor exaggerates its theoretical meaning.

### Deep Dive 4：多重比較

Bonferroni 控制家族錯誤率但保守；Benjamini 與
Hochberg (1995) 控制錯誤發現率，適合大量探索。選擇取決錯誤成
本。

Bonferroni controls the familywise error rate but is conservative; Benjamini and Hochberg (1995) control the false discovery rate, which suits large-scale exploration. The choice depends on the cost of error.

### Deep Dive 5：模型診斷

殘差、影響力、異方差與非線性診斷比單一常態檢驗重要。大樣本微小偏離亦令常態檢
驗顯著；穩健標準誤或廣義模型按生成過程選。

Diagnostics for residuals, influence, heteroscedasticity and nonlinearity matter more than a single normality test. In large samples even a tiny deviation makes a normality test significant; choose robust standard errors or a generalised model according to the generating process.

## 詳解 / Solutions

### 詳解 1 / Solution 1：主效應與簡單效應

逐步例子：甲組低壓 10、高壓 6；乙組低壓 6、高壓 10。平均皆 8，主
效應零，簡單效應相反。顯著主效應亦可能只由一對水準驅動，須計劃對比並校正。

Worked example: Group A scores 10 under low pressure and 6 under high pressure; Group B scores 6 under low pressure and 10 under high pressure. Both averages are 8, the main effect is zero, and the simple effects are opposite. A significant main effect may also be driven by only one pair of levels, so planned contrasts must be specified and corrected.

### 詳解 2 / Solution 2：非線性

畫散佈與殘差圖，比較線性、二次與樣條交叉驗證誤差。R 平方由 .30 升
.36，增量 .06；檢查區間與預測範圍避免外推。多項式邊緣搖擺，樣條參數更
多。

Plot scatterplots and residual plots, and compare the cross-validated error of linear, quadratic and spline models. R squared rises from .30 to .36, an increment of .06; check intervals and the prediction range to avoid extrapolation. Polynomials wobble at the edges, and splines use more parameters.

### 詳解 3 / Solution 3：多重校正

逐步計算：20 次檢驗 Bonferroni 門檻 $$.05/20=.0025$$。錯誤發現率看排序 p 是否滿足 $$p_{(k)}\le(k/20)(.05)$$。Bonferroni 保守因檢驗相關且錯誤定義最嚴。

Step-by-step calculation: for 20 tests, the Bonferroni threshold is $$.05/20=.0025$$. For the false discovery rate, check whether the ordered p values satisfy $$p_{(k)}\le(k/20)(.05)$$. Bonferroni is conservative because the tests are correlated and its definition of error is the strictest.

### 詳解 4 / Solution 4：截距診斷

截距是預測變項為零時期望。零點無意義或在範圍外，顯著無含義；理論預測過原點時
，顯著提示遺漏變項或形式錯誤。中心化後截距為平均水準期望。

The intercept is the expected value when the predictor is zero. If zero is meaningless or outside the range, its significance is meaningless; when theory predicts a line through the origin, a significant intercept suggests an omitted variable or a wrong functional form. After centering, the intercept is the expected value at the mean level.

### 詳解 5 / Solution 5：混合效應

同班殘差相關違反獨立性，標準誤低估。隨機截距容許基線不同，隨機斜率容許效應不
同。先估空模型組內相關，再加各層預測變項。

Correlated residuals within the same class violate independence, so standard errors are underestimated. A random intercept allows baselines to differ, and a random slope allows effects to differ. First estimate the intraclass correlation in an empty model, then add predictors at each level.

### 詳解 6 / Solution 6：檢定力與樣本

逐步計算：每組 $$n=2(1.96+0.84)^2/0.50^2=62.72$$，取 63 人，總 126。單尾、流失、群集與校正改變需求，收
集前定明。

Step-by-step calculation: per group, $$n=2(1.96+0.84)^2/0.50^2=62.72$$, so take 63 people, 126 in total. One-tailed testing, attrition, clustering and correction change the requirement, and these should be specified before data collection.

### 詳解 7 / Solution 7：因素數目

陡坡圖看拐點，平行分析比較真實與隨機特徵值，特徵值大於一常保留過多。生成隨機
矩陣取第 95 百分位門檻，再以理論與負荷核對。

A scree plot looks for the elbow, parallel analysis compares real and random eigenvalues, and the eigenvalue-greater-than-one rule often retains too many factors. Generate random matrices and take the 95th-percentile threshold, then check against theory and the loadings.

### 詳解 8 / Solution 8：中介與自助法

總效應不顯著仍可有間接效應，乘積分佈非常態。逐步例子 a=.40、b=.30
，間接 $$ab=.12$$，自助區間 [.04,.21] 不含零支持間接效
應；因果仍需時間順序與無混淆。

An indirect effect can exist even when the total effect is not significant, and the distribution of the product is non-normal. Worked example: a=.40 and b=.30, so the indirect effect is $$ab=.12$$, and a bootstrap interval of [.04,.21] that does not include zero supports an indirect effect; causality still requires temporal order and no confounding.

### 詳解 9 / Solution 9：多變量離群值

組合違反相關結構的點可極端。$$D^2=(x-\mu)'\Sigma^{-1}(x-\mu)$$。三變項 .001 門檻約 16.27；超過者查輸入與影
響力，不自動刪除。

A point whose combination violates the correlation structure can be extreme. $$D^2=(x-\mu)'\Sigma^{-1}(x-\mu)$$. For three variables, the .001 threshold is about 16.27; for points exceeding it, check data entry and influence rather than deleting them automatically.

### 詳解 10 / Solution 10：三層模型

學生在學校、學校在地區，各層隨機截距。逐步計算：地區變異 5、學校 15、個
人 80，地區組內相關 $$5/100=.05$$，累積 $$20/100=.20$$。數值顯示變異位置，不證明因果。

Students are in schools and schools are in districts, with a random intercept at each level. Step-by-step calculation: district variance 5, school variance 15 and individual variance 80, so the district intraclass correlation is $$5/100=.05$$ and the cumulative value is $$20/100=.20$$. The numbers show where the variance lies; they do not prove causation.

## 案例演練與實務檢查 / Case Practice and Checklist

### 案例一：交互作用解讀
訓練對新手有效、對專家無效，平均主效應只呈小效應。
正確報告是簡單效應與區間，並畫出原始均值，
而非宣稱訓練整體無效。調節變項若連續，
避免任意二分造成資訊損失與假門檻。

Training is effective for novices and ineffective for experts, so the average main effect shows only a small effect. The correct report gives the simple effects and their intervals and plots the raw means, rather than claiming that training is ineffective overall. If the moderator is continuous, avoid arbitrary dichotomisation, which causes information loss and false thresholds.

### 案例二：共線預測變項
教育年數與收入相關 .70，個別係數一正一負。
先查變異膨脹因子、理論次序與測量重疊，
再決定合併、保留其一或報告聯合檢驗。
逐步迴歸自動選變項會令推論失真，不作預設方法。

Years of education and income correlate .70, and the individual coefficients are one positive and one negative. First check the variance inflation factors, theoretical ordering and measurement overlap, then decide whether to combine them, retain one, or report a joint test. Stepwise regression's automatic variable selection distorts inference and should not be the default method.

### 案例三：學校嵌套數據
三千名學生來自三十所學校，有效資訊少於三千獨立觀察。
空模型先分變異，學校層預測變項以學校數目決定精確度。
把學生人數當學校效應證據強度是常見錯誤。

Three thousand students come from thirty schools, so the effective information is less than that from three thousand independent observations. An empty model first partitions the variance, and the precision of school-level predictors is determined by the number of schools. Treating the number of students as the strength of evidence for a school effect is a common error.

### 實務檢查清單
- 參數對應哪個實質比較？
  Which substantive comparison does the parameter correspond to?
- 殘差與影響力診斷是否完成？
  Have residual and influence diagnostics been completed?
- 交互作用是否畫圖並報簡單效應？
  Has the interaction been plotted and have simple effects been reported?
- 多重比較家族如何界定？
  How is the family of multiple comparisons defined?
- 因素保留是否有平行分析支持？
  Is factor retention supported by parallel analysis?
- 中介時間順序與混淆假設是否寫明？
  Have the temporal order and confounding assumptions for mediation been stated?
- 嵌套層級與中心化選擇是否交代？
  Have the nesting levels and centering choices been explained?

## 常見誤解與修正 / Common Misconceptions

- 誤解：ANOVA 與迴歸是完全不同方法。
  修正：兩者同屬一般線性模型。
  Misconception: ANOVA and regression are completely different methods. Correction: both belong to the general linear model.
- 誤解：主效應顯著代表每組都不同。
  修正：須看對比與簡單效應。
  Misconception: a significant main effect means every group differs. Correction: contrasts and simple effects must be examined.
- 誤解：共線性令整體模型無用。
  修正：預測可仍好，個別係數不穩。
  Misconception: collinearity makes the whole model useless. Correction: prediction can still be good, while individual coefficients are unstable.
- 誤解：特徵值大於一必保留因素。
  修正：平行分析通常更可靠。
  Misconception: an eigenvalue greater than one means a factor must be retained. Correction: parallel analysis is usually more reliable.
- 誤解：中介顯著即證明因果機制。
  修正：仍需時間順序與無混淆假設。
  Misconception: significant mediation proves a causal mechanism. Correction: temporal order and no-confounding assumptions are still required.
- 誤解：樣本大可忽略嵌套結構。
  修正：群集數目決定組層推論精確度。
  Misconception: a large sample lets nesting structure be ignored. Correction: the number of clusters determines the precision of group-level inference.

## 學習目標與自我評估 / Learning Outcomes

完成本課後，讀者應能：

After completing this course, readers should be able to:

1. 把常見檢驗寫成線性模型。
   Write common tests as linear models.
2. 解讀交互作用與簡單斜率。
   Interpret interactions and simple slopes.
3. 診斷共線性、殘差與影響力。
   Diagnose collinearity, residuals and influence.
4. 選擇多重比較校正方法。
   Choose a multiple-comparison correction method.
5. 決定因素數目並區分主成分。
   Decide the number of factors and distinguish principal components.
6. 設定多層次模型與中心化策略。
   Set up a multilevel model and a centering strategy.
自評方法：給定輸出表，先寫參數含義與假設，
再看 p 值；順序倒轉通常代表理解未穩。

Self-assessment method: given an output table, first write down the meaning of the parameters and the assumptions, and only then look at the p values; reversing this order usually means understanding is not yet secure.

## 報告範例 / Reporting Example

研究問題：回饋訓練效應是否隨經驗改變？
模型：結果迴歸於訓練、經驗與兩者交互，
連續變項中心化，班級隨機截距處理嵌套。
報告句式：交互係數 b=-0.42，
95% 信賴區間 -0.68 至 -0.16；
新手簡單效應 0.85 分，專家簡單效應 0.10 分。
診斷：殘差無明顯漏斗形，最大影響力點
刪除後結論不變，共線性指標在可接受範圍。
多重比較：三個主要對比以錯誤發現率校正，
探索性子組結果另行標示。
解讀：訓練資源優先投向新手，
專家需要進階內容而非重複基礎訓練。
限制：經驗未隨機分配，調節是描述性，
不能宣稱經驗本身造成效應差異。

Research question: does the effect of feedback training change with experience? Model: the outcome is regressed on training, experience and their interaction, continuous variables are centered, and a class random intercept handles nesting. Reporting sentence: the interaction coefficient is b=-0.42, with a 95% confidence interval from -0.68 to -0.16; the simple effect for novices is 0.85 points and the simple effect for experts is 0.10 points. Diagnostics: the residuals show no obvious funnel shape, the conclusion is unchanged after deleting the most influential point, and the collinearity indices are within an acceptable range. Multiple comparisons: the three main contrasts are corrected using the false discovery rate, and exploratory subgroup results are labelled separately. Interpretation: training resources should be directed first to novices, while experts need advanced content rather than repeated basic training. Limitation: experience was not randomly assigned, so the moderation is descriptive and one cannot claim that experience itself caused the difference in effects.

## 覆檢問題 / Review Prompts

- 本課哪個主張證據最強？樣本與測量是甚麼？
  Which claim in this course has the strongest evidence? What are the sample and the measurement?
- 哪個主張最易被媒體誇大？誇大在哪一步？
  Which claim is most easily exaggerated by the media? At which step does the exaggeration occur?
- 若資源減半，應保留哪個機制或設計元素？
  If resources were halved, which mechanism or design element should be retained?
- 若對象換成香港本地群體，甚麼假設要重驗？
  If the population changed to a local Hong Kong group, which assumptions would need to be retested?
- 哪個數字必須同時報告基線或區間？
  Which number must be reported together with a baseline or an interval?
- 下一步複製或覆檢應在何時、用何指標？
  When should the next replication or review take place, and with what indicator?
答題時先寫證據等級，再寫結論，
避免以熟悉感代替證據強度。

When answering, first write down the level of evidence and then the conclusion, avoiding the substitution of familiarity for strength of evidence.

## 一頁總結 / One-Page Summary

統一視角是線性模型加誤差結構。先界定比較與參數，再查線性、獨立性、方差與影響
力；交互作用時解讀簡單效應；共線性影響係數精確度；嵌套數據分層變異。效應量、
區間與診斷比星號重要。多重比較、因素保留與中介推論預先定規則並報告敏感度。

The unifying perspective is a linear model plus an error structure. First define the comparison and the parameters, then check linearity, independence, variance and influence; when there is an interaction, interpret the simple effects; collinearity affects the precision of coefficients; nested data require variance to be partitioned by level. Effect sizes, intervals and diagnostics matter more than asterisks. Set rules in advance for multiple comparisons, factor retention and mediation inference, and report sensitivity.

## 延伸閱讀 / Further Reading

- Cohen, J. (1968). Multiple regression as a general data-analytic system.
- Cohen, J. (1988). Statistical Power Analysis.
- Aiken, L. S., & West, S. G. (1991). Multiple Regression.
- Raudenbush, S. W., & Bryk, A. S. (2002). Hierarchical Linear Models.
- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate.
- Kruschke, J. K. (2015). Doing Bayesian Data Analysis.

## 圖解 / Diagrams

### 流程圖 Flowchart

```mermaid
flowchart TD
 A["高階量化：界定問題"] --> B["設計與測量"]
 B --> C{"效度威脅可控？"}
 C -->|是| D["分析"]
 C -->|否| E["修訂設計"]
 E --> B
 D --> F["報告效應與不確定性"]
```

### 時序圖 Sequence

```mermaid
sequenceDiagram
 participant R as 研究者
 participant P as 參與者
 participant D as 數據
 R->>P: 知情同意
 P->>D: 提供反應
 R->>D: 檢查分佈
 D-->>R: 估計與區間
```

### 狀態圖 State

```mermaid
stateDiagram-v2
 [*] --> 假設
 假設 --> 預註冊
 預註冊 --> 收集
 收集 --> 分析
 分析 --> 複製檢驗
 複製檢驗 --> 修訂理論
 修訂理論 --> 假設
```

### 類別圖 Class

```mermaid
classDiagram
 class 構念 {
  +定義
  +操作化
 }
 class 測量 {
  +信度
  +效度
 }
 class 模型 {
  +參數
  +假設
 }
 構念 --> 測量
 測量 --> 模型
```

### 關係圖 ER

```mermaid
erDiagram
 PARTICIPANT ||--o{ OBSERVATION : provides
 CONTEXT ||--o{ OBSERVATION : shapes
 MEASURE ||--o{ OBSERVATION : records
 PARTICIPANT {
  string id
 }
 OBSERVATION {
  float score
 }
```

### 甘特圖 Gantt

```mermaid
gantt
 title 高階量化 研習進度
 dateFormat YYYY-MM-DD
 section 基礎
 概念與測量 :a1, 2026-01-05, 14d
 section 應用
 案例分析 :a2, after a1, 14d
 section 檢驗
 自測 :a3, after a2, 10d
```

### 心智圖 Mindmap

```mermaid
mindmap
 root((高階量化))
  理論
   機制
   邊界條件
  證據
   效應量
   複製
  應用
   倫理
   文化公平
```


## 補厚擴充一：迴歸、中介、調節完整 worked examples

以下數字全屬教學演算（worked example），目的是把係數讀法練到不用查表。
三個例子共用同一紀律：先寫模型方程，再逐個係數回答「其他變項固定時，
這個變項增加一單位，預測值變多少」，最後才看顯著性。

All the numbers below are teaching calculations (worked examples), intended to practise reading coefficients until no table needs to be consulted. The three examples share the same discipline: first write the model equation, then answer for each coefficient in turn, 'with the other variables held fixed, if this variable increases by one unit, by how much does the predicted value change?', and only at the end look at significance.

### 例一：簡單與多元迴歸係數怎樣讀

情境：溫習時數 X（SD = 4）預測考試分數 Y（SD = 12），兩者 r = .45。

Scenario: revision hours X (SD = 4) predict examination score Y (SD = 12), and the two correlate r = .45.

第一步，斜率不是 r 本身，要換回原始單位：
$b=r(SD_Y/SD_X)=.45\times(12/4)=1.35$。即溫習多 1 小時，預測分數高 1.35 分。
第二步，$R^2=.45^2\approx.20$，模型解釋約兩成分數變異；其餘八成是能力、試卷
狀態、測量誤差等未入模因素，不代表模型「失敗」。第三步，若截距為 38，方程是
$\hat Y=38+1.35X$；X = 10 時預測 51.5 分。截距是 X = 0 的預測值，若樣本無人
溫習零小時，截距只是定位線條的數學錨點，不要賦予實質故事。

First, the slope is not r itself; it must be converted back to the original units: $b=r(SD_Y/SD_X)=.45\times(12/4)=1.35$. That is, one more hour of revision predicts a score 1.35 points higher. Second, $R^2=.45^2\approx.20$, so the model explains about two-tenths of the score variance; the remaining eight-tenths are ability, examination state, measurement error and other factors not in the model, which does not mean the model has 'failed'. Third, if the intercept is 38, the equation is $\hat Y=38+1.35X$; when X = 10, the predicted score is 51.5. The intercept is the predicted value at X = 0, and if nobody in the sample revised for zero hours, the intercept is merely a mathematical anchor positioning the line and should not be given a substantive story.

加入前測成績後，模型 R² 由 .30 升至 .36（n = 120、完整模型 3 個預測變項）。
增量是否值得看 F 變化量：

After adding the pre-test score, the model's R² rises from .30 to .36 (n = 120, with 3 predictors in the full model). Whether the increment is worthwhile is judged by the F change:

$$F_{change}=\frac{(.36-.30)/1}{(1-.36)/(120-3-1)}=\frac{.06}{.00552}\approx10.87$$

p 約 .001，新增變項帶來統計上可辨的增量。調整後 R²
$=1-(1-.36)(119/116)\approx.34$，比原始 .36 低，差距就是參數數目對樂觀偏差
的懲罰；預測變項愈多、樣本愈小，兩者差距愈大。報告時三個數字分工明確：
R² 說樣本內擬合，調整後 R² 說扣除參數後的擬合，交叉驗證誤差說對新樣本的預測。

p is about .001, so the added variable brings a statistically discernible increment. Adjusted R² $=1-(1-.36)(119/116)\approx.34$, lower than the raw .36, and the gap is the penalty that the number of parameters imposes for optimistic bias; the more predictors and the smaller the sample, the larger the gap between the two. In reporting, the three numbers have distinct jobs: R² describes in-sample fit, adjusted R² describes fit after deducting for parameters, and cross-validated error describes prediction for a new sample.

偏相關（partial correlation）示範「控制」到底做了甚麼：自尊與成就 r = .40，
兩者與家庭資源的相關分別為 .50 與 .60，控制家庭資源後

Partial correlation demonstrates what 'controlling' actually does: self-esteem and achievement correlate r = .40, and their correlations with family resources are .50 and .60 respectively; after controlling for family resources,

$$r_{xy.z}=\frac{.40-(.50)(.60)}{\sqrt{(1-.25)(1-.36)}}=\frac{.10}{.693}\approx.14$$

關聯由 .40 縮至 .14。這不自動證明家庭資源是混淆者——它也可以是中介或共同
結果的代理變項；統計只負責把數字算出，因果圖才負責決定應否控制。

The association shrinks from .40 to .14. This does not automatically prove that family resources are a confounder — they could also be a mediator or a proxy for a common outcome; statistics is only responsible for computing the number, while a causal diagram is responsible for deciding whether to control.

### 例二：中介效應逐步拆解

情境：介入 X 提升自我效能 M，自我效能再提升堅持行為 Y。路徑係數 a = .50
（SE = .10），b = .40（SE = .08），直接效應 c′ = .10。

Scenario: intervention X raises self-efficacy M, and self-efficacy in turn raises persistence behaviour Y. The path coefficients are a = .50 (SE = .10) and b = .40 (SE = .08), and the direct effect is c′ = .10.

第一步，間接效應（indirect effect）是兩段路徑相乘：$ab=.50\times.40=.20$。
第二步，總效應 $c=c'+ab=.10+.20=.30$，間接部分佔總效應約三分之二。
第三步，間接效應的抽樣分佈是兩個估計量乘積的分佈，通常偏斜；Sobel 近似
標準誤 $\sqrt{b^2SE_a^2+a^2SE_b^2}=\sqrt{.16\times.01+.25\times.0064}
=\sqrt{.0032}\approx.057$，z 約 3.54。但現代做法用自助法（bootstrap）重抽樣
數千次，直接取 ab 分佈的百分位區間，不依賴常態假設。第四步，解讀邊界：
即使區間不含零，也只證明數據與「經 M 傳遞」相容；若 M 與 Y 同日測量、且有
未測變項同時影響兩者，機制結論仍然脆弱。最強的機制證據來自實驗操縱 M 本身，
而非在觀察數據裏反覆跑中介模型。

First, the indirect effect is the product of the two path segments: $ab=.50\times.40=.20$. Second, the total effect is $c=c'+ab=.10+.20=.30$, and the indirect part accounts for about two-thirds of the total effect. Third, the sampling distribution of the indirect effect is the distribution of the product of two estimates and is usually skewed; the Sobel approximate standard error is $\sqrt{b^2SE_a^2+a^2SE_b^2}=\sqrt{.16\times.01+.25\times.0064}=\sqrt{.0032}\approx.057$, giving z of about 3.54. Modern practice, however, uses the bootstrap, resampling thousands of times and taking the percentile interval of the ab distribution directly, without relying on a normality assumption. Fourth, the interpretive boundary: even if the interval excludes zero, this only proves that the data are compatible with 'transmission through M'; if M and Y are measured on the same day and an unmeasured variable affects both, the mechanistic conclusion remains fragile. The strongest mechanistic evidence comes from experimentally manipulating M itself, not from repeatedly running mediation models on observational data.

### 例三：調節效應與簡單斜率

情境：訓練 X（0 = 對照，1 = 訓練）對表現 Y 的效應隨經驗 Z（已中心化，
單位為標準差）改變，模型為 $\hat Y=50+3X+2Z+1.5XZ$。

Scenario: the effect of training X (0 = control, 1 = training) on performance Y changes with experience Z (already centered, in standard-deviation units), and the model is $\hat Y=50+3X+2Z+1.5XZ$.

第一步，訓練效應是對 X 求差：$3+1.5Z$。第二步，代入三個經驗水準：
Z = −1（新手）效應 1.5 分；Z = 0（平均）效應 3.0 分；Z = +1（資深）效應
4.5 分。第三步，主效應係數 3 不是「訓練的整體效應」，只是 Z = 0 處的效應；
因為 Z 已中心化，這個位置有意義，若未中心化且 Z 原始零點在數據範圍外，
係數 3 就會變成外推。第四步，交互係數 1.5 的讀法是：經驗每高 1 SD，
訓練效應增加 1.5 分。報告時必須附簡單斜率表或圖，只報「交互顯著」等於
告訴讀者效應會變、卻不說變成怎樣。進階做法是 Johnson–Neyman 區域：
找出 Z 超過哪個值後訓練效應的區間不再含零，把「對誰有效」變成可操作的界線，
而不是機械地切高中低三組。

First, the training effect is obtained by taking the difference with respect to X: $3+1.5Z$. Second, substitute three levels of experience: at Z = −1 (novice) the effect is 1.5 points; at Z = 0 (average) the effect is 3.0 points; at Z = +1 (experienced) the effect is 4.5 points. Third, the main-effect coefficient 3 is not 'the overall effect of training' but only the effect at Z = 0; because Z has been centered, this position is meaningful, whereas if Z were not centered and its original zero point lay outside the data range, the coefficient 3 would become an extrapolation. Fourth, the interaction coefficient 1.5 is read as follows: for each 1 SD increase in experience, the training effect increases by 1.5 points. Reporting must include a table or plot of simple slopes; reporting only that 'the interaction is significant' tells the reader that the effect changes without saying what it changes to. An advanced approach is the Johnson–Neyman region: find the value of Z beyond which the interval for the training effect no longer includes zero, turning 'for whom is it effective?' into a workable boundary rather than mechanically cutting the sample into high, medium and low groups.

## 補厚擴充二：模型比較表與診斷數字

### 同一數據、三個模型的比較（教學演算）

n = 200，三個巢套模型（nested models）的殘差平方和 RSS 與參數數 k 如下。
AIC $=n\ln(RSS/n)+2k$，BIC $=n\ln(RSS/n)+k\ln n$，兩者都是愈小愈好，
BIC 對參數的懲罰隨樣本增大而加重。

n = 200, and the residual sums of squares RSS and numbers of parameters k for three nested models are as follows. AIC $=n\ln(RSS/n)+2k$ and BIC $=n\ln(RSS/n)+k\ln n$; for both, smaller is better, and BIC's penalty on parameters grows heavier as the sample increases.

| 模型 | k | RSS | AIC | BIC | 判讀 |
|---|---|---|---|---|---|
| M1 只有主效應 | 3 | 1800 | 445.4 | 455.3 | 擬合最差 |
| M2 加交互作用 | 5 | 1650 | 432.0 | 448.5 | 兩準則都選它 |
| M3 再加二次項 | 8 | 1620 | 434.4 | 460.8 | RSS 只降 30，不值 3 個參數 |

讀表要點：M3 在樣本內必然擬合最好（RSS 最低），但資訊準則判定增益抵不過
複雜度。AIC 與 BIC 不一致時，AIC 偏向預測、傾向保留較複雜模型，BIC 偏向
找「真」模型、傾向簡約；選哪個應由研究目的決定並預先寫明，而不是兩個都算
再挑對結論有利的一個。巢套模型亦可用似然比檢驗，但非巢套模型不能用該檢驗，
只能靠資訊準則或交叉驗證。

Key points for reading the table: M3 necessarily fits best in sample (its RSS is lowest), but the information criteria judge that the gain does not outweigh the complexity. When AIC and BIC disagree, AIC leans towards prediction and tends to retain the more complex model, while BIC leans towards finding the 'true' model and tends towards parsimony; which to use should be decided by the research purpose and stated in advance, rather than computing both and then picking the one favourable to the conclusion. Nested models can also be compared with a likelihood-ratio test, but non-nested models cannot use that test and must rely on information criteria or cross-validation.

### 共線性數字表

兩個預測變項相關 r 時，$VIF=1/(1-r^2)$，係數標準誤膨脹倍數為 $\sqrt{VIF}$：

When two predictors correlate r, $VIF=1/(1-r^2)$, and the factor by which a coefficient's standard error inflates is $\sqrt{VIF}$:

| 預測變項間 r | VIF | 標準誤膨脹 | 實務含義 |
|---|---|---|---|
| .50 | 1.33 | 1.15 倍 | 影響輕微 |
| .70 | 1.96 | 1.40 倍 | 個別係數開始不穩 |
| .90 | 5.26 | 2.29 倍 | 符號翻轉常見，宜合併或只報聯合效應 |

注意 VIF 門檻（如 10）是經驗慣例不是自然定律；r = .70 時整體預測可以很好，
只是「哪個變項的功勞」分不清。把兩個高度重疊的量表同時入模再逐個解讀係數，
是把測量重疊誤讀成理論發現。

Note that a VIF threshold (such as 10) is an empirical convention, not a law of nature; at r = .70 overall prediction can be very good, and it is only 'which variable deserves the credit' that cannot be separated. Putting two highly overlapping scales into a model together and then interpreting their coefficients one by one mistakes measurement overlap for a theoretical discovery.

### 邏輯迴歸係數換算

二元結果（如是否達標）用邏輯迴歸，係數在對數勝算尺度。b = 0.69 時
勝算比 $e^{0.69}\approx2.0$，即 X 增加一單位，達標勝算約變兩倍。若基線
達標率 25%（勝算 1:3 ≈ .333），勝算加倍至 .667，換回機率
$.667/1.667=.40$，即 40%——與 PSYC2060 列聯表例子同一組數字。永遠把勝算比
翻譯回某個基線下的機率變化，否則讀者會把「勝算兩倍」誤聽成「機率兩倍」。

A binary outcome (such as whether a standard is met) uses logistic regression, with coefficients on the log-odds scale. When b = 0.69, the odds ratio is $e^{0.69}\approx2.0$, meaning that a one-unit increase in X roughly doubles the odds of meeting the standard. If the baseline rate of meeting the standard is 25% (odds 1:3 ≈ .333), doubling the odds to .667 and converting back to a probability gives $.667/1.667=.40$, that is, 40% — the same set of numbers as in the PSYC2060 contingency-table example. Always translate an odds ratio back into the change in probability at some baseline, otherwise readers will mishear 'the odds double' as 'the probability doubles'.

### 診斷檢查對照表

| 假設 | 檢查方法 | 違反圖案 | 對策 |
|---|---|---|---|
| 線性 | 殘差對擬合值圖 | 殘差呈 U 形 | 加二次項或樣條，核對理論形狀 |
| 同方差 | 殘差散佈寬度 | 漏斗形張開 | 穩健標準誤或變換結果變項 |
| 獨立性 | 設計結構、ICC | 同班學生殘差相關 | 多層次模型或群集穩健標準誤 |
| 影響力 | Cook's D、槓桿值 | 個別點拉動斜率 | 查輸入錯誤，做含／不含敏感度分析 |
| 殘差常態 | Q–Q 圖 | 尾部偏離 | 大樣本影響小；小樣本考慮自助區間 |
| 共線性 | VIF、相關矩陣 | 係數符號反理論 | 合併量表、報告聯合檢驗 |

診斷的次序也有講究：先看設計結構（獨立性）與函數形式（線性），再看方差與
影響力，最後才看常態。許多人一開軟件就跑常態檢驗，卻對嵌套結構視而不見，
是把最不重要的假設檢查得最認真。

The order of diagnostics also matters: first look at the design structure (independence) and functional form (linearity), then at variance and influence, and only last at normality. Many people run a normality test as soon as they open the software yet turn a blind eye to nesting structure, checking the least important assumption most conscientiously.

## 補厚擴充三：雙語術語深化與誤解澄清

### 術語深化表（進階）

| English | 中文 | 一句判讀 |
|---|---|---|
| Partial regression coefficient | 偏迴歸係數 | 其他變項固定時的邊際效應，「固定」是統計操作非實驗控制 |
| Standardised coefficient (β) | 標準化係數 | 以標準差為單位，方便比較但受樣本變異影響 |
| Suppression | 抑制效應 | 控制第三變項後效應反而變大或翻號，需理論解釋 |
| Overfitting | 過度擬合 | 模型記住樣本噪音，樣本外表現崩落 |
| Cross-validation | 交叉驗證 | 輪流留出數據估計樣本外誤差 |
| Regularisation (ridge/lasso) | 正則化 | 以偏差換方差，收縮係數改善預測 |
| Fixed vs random effects | 固定與隨機效應 | 效應是逐組估計，還是假設來自某分佈 |
| Shrinkage / partial pooling | 收縮／部分匯聚 | 小組估計被拉向整體平均，借力於大組 |
| Measurement invariance | 測量等值 | 量表在不同組別是否量度同一構念、同一尺度 |
| Latent variable | 潛在變項 | 由多個指標共同定義，誤差被模型化分離 |
| Model identification | 模型識別 | 參數數目不超過數據提供的資訊，否則無唯一解 |
| Sensitivity to unmeasured confounding | 未測混淆敏感度 | 多強的隱藏混淆才足以推翻結論 |

### 誤解澄清（進階六則）

**誤解：R² 高代表模型正確。** 修正：R² 只量度樣本內擬合；把結果變項的
近義量表放進預測變項，R² 可以很高卻毫無理論內容。正確性來自設計、測量與
樣本外表現。

**Misconception: a high R² means the model is correct.** Correction: R² only measures in-sample fit; if a near-synonymous scale of the outcome variable is put among the predictors, R² can be very high yet have no theoretical content. Correctness comes from design, measurement and out-of-sample performance.

**誤解：逐步迴歸自動選出的變項就是重要變項。** 修正：自動選模利用樣本噪音，
選出的集合不穩定、p 值失效、係數膨脹。變項選擇應由理論與預註冊決定，
探索性選模的結果要在新樣本確認。

**Misconception: the variables automatically selected by stepwise regression are the important variables.** Correction: automatic model selection exploits sample noise, so the selected set is unstable, p values are invalid and coefficients are inflated. Variable selection should be decided by theory and preregistration, and the results of exploratory model selection must be confirmed in a new sample.

**誤解：標準化係數大，變項就更重要。** 修正：β 受該變項在樣本中的變異影響；
在同質樣本裏關鍵變項的 β 可以很小。重要性要結合原始單位、成本與可操縱性判斷。

**Misconception: a large standardised coefficient means the variable is more important.** Correction: β is affected by that variable's variance in the sample; in a homogeneous sample, the β of a crucial variable can be very small. Importance must be judged together with the original units, cost and manipulability.

**誤解：交互作用不顯著，所以效應對所有人相同。** 修正：交互檢驗通常檢定力
很低，不顯著多半是證據不足。主張效應一致同樣需要區間窄到排除有意義差異。

**Misconception: the interaction is not significant, so the effect is the same for everyone.** Correction: interaction tests usually have very low power, so non-significance is mostly insufficient evidence. Claiming that an effect is consistent likewise requires an interval narrow enough to exclude a meaningful difference.

**誤解：因素負荷高，因素就是真實存在的心理實體。** 修正：因素是共變結構的
摘要；同一共變可由不同生成機制產生。把因素命名（如「意志力」）不等于證明
腦內有對應模組。

**Misconception: a high factor loading means the factor is a real psychological entity.** Correction: a factor is a summary of a covariance structure; the same covariance can be produced by different generating mechanisms. Naming a factor (for example, 'willpower') does not prove that there is a corresponding module in the brain.

**誤解：貝葉斯分析不需要假設。** 修正：先驗就是假設，而且似然部分同樣依賴
模型形式。貝葉斯的優勢是把假設寫明並可做敏感度分析，不是免除假設。

**Misconception: Bayesian analysis needs no assumptions.** Correction: the prior is an assumption, and the likelihood part likewise depends on the model form. The advantage of the Bayesian approach is that assumptions are stated explicitly and sensitivity analyses can be conducted, not that assumptions are abolished.

### 方法選擇決策表

| 數據結構 | 合適模型 | 關鍵參數 | 最易犯錯 |
|---|---|---|---|
| 連續結果、獨立觀察 | 多元迴歸 | 偏係數與區間 | 亂加協變項、自動選模 |
| 二元結果 | 邏輯迴歸 | 勝算比加基線機率 | 把勝算比讀成風險比 |
| 學生嵌套班級 | 多層次模型 | ICC、隨機斜率變異 | 用學生 n 冒充班級證據 |
| 重複測量 | 混合效應模型 | 個體內變化斜率 | 當獨立觀察跑 t 檢驗 |
| 多題量表 | 因素分析／SEM | 負荷、測量等值 | 主成分冒充潛在因素 |
| 機制問題 | 中介加實驗操縱 | 間接效應區間 | 同日測量宣稱因果機制 |
| 效應因人而異 | 調節模型 | 簡單斜率、JN 區域 | 把連續調節變項任意二分 |

用表原則與基礎課一致：先認數據生成結構，再選模型。軟件選單的順序不是
方法論的順序；每個參數都要能用一句話說出它回答甚麼比較，說不出就不要報告。

The principle for using the table is the same as in the foundation course: first identify the data-generating structure, then choose the model. The order of a software menu is not the order of methodology; every parameter must be expressible in one sentence stating what comparison it answers, and if that cannot be said, it should not be reported.
