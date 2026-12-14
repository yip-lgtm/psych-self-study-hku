# PSYC2060 — Research and Quantitative Methods in Psychology 研究與量化方法

**HKU BPsych | 6 credits | Methods Core**

本課訓練把心理學問題轉成可檢驗設計：界定構念、選擇比較、控制混淆、估計效應與
不確定性，並誠實報告研究自由度。統計不是讀星號，而是設計邏輯的延伸。原稿無關
物理公式已移除。

This course trains you to turn psychological questions into testable designs: defining constructs, choosing comparisons, controlling confounds, estimating effects and uncertainty, and honestly reporting researcher degrees of freedom. Statistics is not about reading asterisks; it is an extension of design logic. Unrelated physics formulas from the original draft have been removed.

讀法：先用心智模型建立地圖，再用分歧檢驗證據強度，最後用深度問題與詳解把概念轉成可操作判斷。數字例子為教學演算；引用研究時須回查樣本、測量與不確定性，不可把相關直接讀成因果。

How to read this: first use the mental models to build a map, then use the disagreements to test the strength of the evidence, and finally use the deep questions and worked solutions to turn concepts into operational judgements. The numerical examples are teaching calculations; when citing research you must check the sample, measurement and uncertainty, and must not read correlation directly as causation.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| English | 中文 | 定義與判讀要點 |
|---|---|---|
| Random assignment | 隨機分配 | 隨機分到條件，支持因果比較 |
| Random sampling | 隨機抽樣 | 從母群選樣，支持推廣 |
| Internal validity | 內部效度 | 效果可否歸因處理而非混淆 |
| External validity | 外部效度 | 可推廣至哪些人與情境 |
| Construct validity | 建構效度 | 操作化是否代表目標構念 |
| Confound | 混淆變項 | 與處理及結果同時相關的替代解釋 |
| Reliability | 信度 | 測量一致性與誤差大小 |
| Effect size | 效應量 | 效果大小估計 |
| Confidence interval | 信賴區間 | 與數據相容的參數範圍 |
| Statistical power | 統計檢定力 | 真效應存在時正確拒絕零假設機率 |
| Researcher degrees of freedom | 研究者自由度 | 分析選擇空間可膨脹假陽性 |
| Preregistration | 預註冊 | 看結果前鎖定假設與分析 |
| Mediation | 中介 | 處理經機制影響結果 |
| Moderation | 調節 | 效應隨第三變項改變 |
| Quasi-experiment | 準實驗 | 無隨機分配但有比較結構 |
| Base rate | 基礎比率 | 目標狀況盛行率 |

## 5 個核心心智模型 / Five Core Mental Models

### 核心心智模型 1：隨機分配與隨機抽樣分工

Fisher (1935) 系統化隨機化實驗。隨機分配平衡已知與未知混淆，支
撐因果；隨機抽樣支撐推廣。便利樣本加隨機分配可估計樣本內因果，不能自動推廣全
港學生。

Fisher (1935) systematised randomised experiments. Random assignment balances known and unknown confounds and supports causation; random sampling supports generalisation. A convenience sample with random assignment can estimate causation within the sample, but cannot automatically generalise to all students in Hong Kong.

$$E[\bar X_1-\bar X_0]=\text{Average treatment effect}$$

### 核心心智模型 2：因果推論三條件

Cook 與 Campbell (1979)、Shadish、Cook 與
Campbell (2002) 強調共變、時間先後與排除替代解釋。專家先畫因
果圖，標示混淆、中介與碰撞變項；控制中介遮蔽總效應，控制碰撞打開虛假路徑。

Cook and Campbell (1979) and Shadish, Cook and Campbell (2002) emphasise covariation, temporal precedence, and ruling out alternative explanations. Experts first draw a causal diagram, marking confounders, mediators and colliders; controlling a mediator masks the total effect, while controlling a collider opens a spurious path.

### 核心心智模型 3：估計優先於顯著性

Fisher (1925) 與 Neyman、Pearson (1933)
傳統被混合成日常 NHST。p 值是零假設與模型下得到至少同樣極端結果的機率
，不是零假設為真機率。Cohen (1994) 批評把 p 當效應大小。
$$p=P(\text{extreme data}\mid H_0,\text{model})$$
報告原始效應、標準化效應、區間、樣本與精確 p。

The traditions of Fisher (1925) and Neyman and Pearson (1933) have been blended into everyday NHST. The p value is the probability, under the null hypothesis and the model, of obtaining a result at least as extreme; it is not the probability that the null hypothesis is true. Cohen (1994) criticised treating p as effect size. Report the raw effect, the standardised effect, the interval, the sample and the exact p.

### 核心心智模型 4：潛在構念與測量誤差

Cronbach 與 Meehl (1955) 提出建構效度，
Nunnally (1978) 系統化心理測量。信度高只代表一致，不保證測到
目標。
$$X=T+E,\quad \text{Reliability}=\frac{\sigma_T^2}{\sigma_X^2}$$
誤差衰減相關，效度不足令精確估計精確地答錯問題。

Cronbach and Meehl (1955) proposed construct validity, and Nunnally (1978) systematised psychological measurement. High reliability only means consistency; it does not guarantee that the target is being measured. Error attenuates correlations, and inadequate validity makes a precise estimate precisely answer the wrong question.

### 核心心智模型 5：期望效應與盲法

Rosenthal 與 Fode (1963) 顯示主試期望可影響學習結果。
控制包括雙盲、標準化、自動化施測、盲評與預註冊。不能盲法時測量期望，而非假裝
不存在。

Rosenthal and Fode (1963) showed that experimenter expectations can affect learning outcomes. Controls include double-blinding, standardisation, automated administration, blind scoring and preregistration. When blinding is impossible, measure expectations rather than pretending they do not exist.

## 3 個根本分歧 / Three Fundamental Disagreements

### 根本分歧 1：NHST 應否保留

**甲方最強論點：**
共同閾值方便決策，問題在誤用而非工具，配合效應量與檢定力仍可篩選訊號。

**Strongest argument for Side A:** A shared threshold makes decisions convenient; the problem lies in misuse rather than in the tool, and combined with effect sizes and power it can still screen for signals.

**乙方最強論點：**
Wasserstein 與 Lazar (2016) 指出 p 常被誤讀，二
分思維誇大跨門檻的微小差異。

**Strongest argument for Side B:** Wasserstein and Lazar (2016) pointed out that p is often misread, and dichotomous thinking exaggerates tiny differences that cross the threshold.

**裁決：**
保留 p 作相容性指標，取消星號崇拜；結論以效應、區間、設計與複製為準。

**Verdict:** Keep p as an index of compatibility and abandon asterisk worship; conclusions should rest on the effect, the interval, the design and replication.

### 根本分歧 2：可重複性危機診斷

**甲方最強論點：**
Open Science Collaboration (2015) 低複製率
是科學自我修正，預註冊與開放數據改善誘因。

**Strongest argument for Side A:** The low replication rate in Open Science Collaboration (2015) is science correcting itself, and preregistration and open data improve incentives.

**乙方最強論點：**
低檢定力、發表偏差與分析自由度是結構問題，36% 顯著複製率揭示文獻膨脹。

**Strongest argument for Side B:** Low power, publication bias and analytic degrees of freedom are structural problems, and the 36% significant replication rate reveals an inflated literature.

**裁決：**
危機由方法與誘因共同造成，改革須提高樣本、透明度、複製獎勵與審查標準。

**Verdict:** The crisis is caused jointly by methods and incentives, and reform must raise sample sizes, transparency, rewards for replication and review standards.

### 根本分歧 3：實驗室控制與生態效度

**甲方最強論點：**
沒有內部效度，推廣只是推廣偏差；實驗室可隔離機制。

**Strongest argument for Side A:** Without internal validity, generalisation is merely generalising bias; the laboratory can isolate mechanisms.

**乙方最強論點：**
WEIRD 樣本與人為任務限制適用，Henrich、Heine 與
Norenzayan (2010) 顯示樣本不代表人類。

**Strongest argument for Side B:** WEIRD samples and artificial tasks limit applicability, and Henrich, Heine and Norenzayan (2010) showed that such samples do not represent humanity.

**裁決：**
機制問題重控制，政策問題重代表性；以實驗室、現場與觀察證據三角驗證。

**Verdict:** Mechanism questions emphasise control, policy questions emphasise representativeness; triangulate with laboratory, field and observational evidence.

## 10 條深度理解問題 / Ten Deep Understanding Questions

1. 研究者自由度如何令假陽性遠超名義水平？預註冊鎖定甚麼？
   How do researcher degrees of freedom make false positives far exceed the nominal level? What does preregistration lock down?
2. 相關為何不能單獨證明因果，卻仍重要？
   Why can correlation not by itself prove causation, yet still be important?
3. 準實驗與真實驗差異何在？何時只能用準實驗？
   What is the difference between a quasi-experiment and a true experiment? When can only a quasi-experiment be used?
4. 中介與調節回答甚麼不同問題？
   What different questions do mediation and moderation answer?
5. 樣本增大時 p 與效應量為何走勢不同？逐步計算。
   As the sample grows, why do p and effect size follow different trends? Calculate step by step.
6. 基礎比率如何影響陽性預測值？逐步計算。
   How does the base rate affect the positive predictive value? Calculate step by step.
7. 低檢定力為何增加假陰性與效應誇大？
   Why does low power increase both false negatives and effect exaggeration?
8. 嵌套數據為何需要多層次模型？
   Why do nested data require multilevel models?
9. 混合設計的順序與攜帶混淆如何控制？
   How are order and carryover confounds in mixed designs controlled?
10. 設計香港中學生自尊與成就研究，比較三種設計推論。
   Design a study of self-esteem and achievement in Hong Kong secondary school students, and compare the inferences from three designs.

## Deep Dive 深度專題

### Deep Dive 1：假陽性心理學

Simmons、Nelson 與 Simonsohn (2011) 演示可選
停止、選結果、選協變項與選子組如何推高假陽性。未披露選擇令名義 p 失真。預
註冊與註冊報告把探索與驗證分開。

Simmons, Nelson and Simonsohn (2011) demonstrated how optional stopping, choosing outcomes, choosing covariates and choosing subgroups push up false positives. Undisclosed choices distort the nominal p. Preregistration and registered reports separate exploration from confirmation.

### Deep Dive 2：效度威脅

Campbell 與 Stanley (1963) 及 Shadish 等
(2002) 分統計結論、內部、建構與外部效度。歷史、成熟、測驗、迴歸均值、
流失與選擇偏差都可模仿處理效應。設計時問：處理無效時甚麼能產生同樣圖案？

Campbell and Stanley (1963) and Shadish et al. (2002) distinguish statistical conclusion, internal, construct and external validity. History, maturation, testing, regression to the mean, attrition and selection bias can all mimic a treatment effect. When designing, ask: if the treatment were ineffective, what could produce the same pattern?

### Deep Dive 3：測量衰減

兩變項信度皆 .64、真相關 .50，觀察相關約 .32。改善題目與潛在變項
模型可減少誤差，不能修復構念定義錯誤。

If both variables have reliability .64 and the true correlation is .50, the observed correlation is about .32. Improving items and using latent variable models can reduce error, but cannot repair a wrongly defined construct.

$$r_{obs}=r_{true}\sqrt{r_{xx}r_{yy}}$$

### Deep Dive 4：檢定力與贏家詛咒

低檢定力研究只有估計偶然偏大才顯著，文獻效應系統誇大。以誇大效應規劃複製會再
次樣本不足。應以最小有意義效應規劃。

In low-power studies only estimates that happen to be large become significant, so effects in the literature are systematically exaggerated. Planning a replication around an exaggerated effect will again leave the sample too small. Plan instead around the smallest meaningful effect.

### Deep Dive 5：開放科學

開放材料、數據與程式碼令選擇可審計。透明不等於正確，錯誤構念公開後仍錯誤；價
值在可複製與可累積。

Open materials, data and code make choices auditable. Transparency does not equal correctness, and a wrong construct is still wrong once made public; the value lies in replicability and cumulation.

## 詳解 / Solutions

### 詳解 1 / Solution 1：研究者自由度

逐步計算：單一檢驗假陽性 .05，獨立嘗試 20 次只報顯著，至少一次假陽性
$$1-(.95)^{20}=.642$$。預註冊鎖定主要結果、排除、模型與
停止規則，偏離須披露。

Step-by-step calculation: a single test has a false-positive rate of .05; if you try independently 20 times and report only the significant result, the chance of at least one false positive is $1-(.95)^{20}=.642$. Preregistration locks down the primary outcome, exclusions, model and stopping rule, and deviations must be disclosed.

### 詳解 2 / Solution 2：相關與因果

相關顯示共變與預測，適合不可操縱變項。自尊與成績可互為因果，亦受家庭資源影響
。靠縱貫、因果圖、自然實驗與干預逐步排除替代解釋。

Correlation shows covariation and prediction, and suits variables that cannot be manipulated. Self-esteem and grades may cause each other, and both are also affected by family resources. Use longitudinal designs, causal diagrams, natural experiments and interventions to rule out alternative explanations step by step.

### 詳解 3 / Solution 3：準實驗

無隨機分配，如比較已實施新課程學校。不能隨機分配虐待或政策時可用。前測、配對
、傾向分數、差異中的差異與斷點迴歸可加強，但依賴假設。

There is no random assignment, as when comparing schools that have already implemented a new curriculum. It can be used when abuse or policy cannot be randomly assigned. Pretests, matching, propensity scores, difference-in-differences and regression discontinuity can strengthen it, but they rely on assumptions.

### 詳解 4 / Solution 4：中介與調節

中介問如何發生，調節問對誰較強。
$$M=aX+e_M,\quad Y=c'X+bM+e_Y,\quad \text{Indirect}=ab$$
調節含 $$X\times Z$$ 交互項，兩者不可互換。

Mediation asks how it happens; moderation asks for whom it is stronger. Moderation includes the $X\times Z$ interaction term, and the two are not interchangeable.

### 詳解 5 / Solution 5：p 與效應量

逐步計算：均值差 2、標準差 10、d=.20。每組 25 人標準誤 $$10\sqrt{2/25}=2.83$$，t=.71；每組 400 人標準誤
.71，t=2.83。效應不變，精確度上升，p 下降。

Step-by-step calculation: the mean difference is 2, the standard deviation is 10, and d = .20. With 25 people per group the standard error is $10\sqrt{2/25}=2.83$ and t = .71; with 400 people per group the standard error is .71 and t = 2.83. The effect is unchanged, precision rises, and p falls.

### 詳解 6 / Solution 6：陽性預測值

逐步計算：敏感度 .90、特異度 .95、盛行率 .01。真陽性 $$.90\times.01=.009$$，假陽性 $$.05\times.99=.0495$$，陽性預測值 $$.009/.0585=.154$$。低盛行率
下多數陽性是假陽性。

Step-by-step calculation: sensitivity .90, specificity .95, prevalence .01. True positives are $.90\times.01=.009$, false positives are $.05\times.99=.0495$, and the positive predictive value is $.009/.0585=.154$. At low prevalence, most positives are false positives.

### 詳解 7 / Solution 7：低檢定力

低檢定力增加假陰性；只有被高估結果易顯著，令文獻膨脹。先定最小有意義效應再算
樣本，不用觀察檢定力辯護。

Low power increases false negatives; only overestimated results easily become significant, inflating the literature. First set the smallest meaningful effect and then calculate the sample size; do not use observed power as a defence.

### 詳解 8 / Solution 8：多層次數據

逐步計算：每校 30 人、組內相關 .10，設計效應 $$1+(30-1)(.10)=3.9$$，有效樣本約名義除以 3.9，忽略群集把標
準誤低估約 $$\sqrt{3.9}=1.97$$ 倍。

Step-by-step calculation: with 30 people per school and an intraclass correlation of .10, the design effect is $1+(30-1)(.10)=3.9$, the effective sample is roughly the nominal sample divided by 3.9, and ignoring clustering underestimates the standard error by about $\sqrt{3.9}=1.97$ times.

### 詳解 9 / Solution 9：混合設計

危險混淆包括順序、練習、疲勞、攜帶與基線差異。平衡順序、洗脫期、隨機分配並把
順序納入模型；攜帶不可逆時改組間設計。

Dangerous confounds include order, practice, fatigue, carryover and baseline differences. Counterbalance order, use a washout period, randomly assign, and include order in the model; when carryover is irreversible, switch to a between-groups design.

### 詳解 10 / Solution 10：自尊與成就設計

相關估計關聯，準實驗比較課程學校，實驗隨機分配班級介入。逐步規劃：d=.30
、檢定力 .80，每組 $$2(1.96+.84)^2/.09=174.2$$，取 175 人，未計群集與流失。

Correlation estimates association, a quasi-experiment compares curriculum schools, and an experiment randomly assigns classes to the intervention. Step-by-step planning: with d = .30 and power .80, each group needs $2(1.96+.84)^2/.09=174.2$, so take 175 people, not yet counting clustering and attrition.

## 案例演練與實務檢查 / Case Practice and Checklist

### 案例一：手機使用與焦慮
橫斷相關 r=.28 不能證明手機造成焦慮。
焦慮者可能以手機迴避社交，睡眠不足亦可同時推高兩者。
改進設計包括縱貫測量、睡眠中介、校內手機政策自然實驗，
以及隨機鼓勵減少睡前使用的介入試驗。
每種設計回答不同因果問題，結論等級須分開寫。

A cross-sectional correlation of r = .28 cannot prove that phones cause anxiety. Anxious people may use phones to avoid socialising, and insufficient sleep may raise both at once. Improved designs include longitudinal measurement, sleep as a mediator, a natural experiment using in-school phone policy, and an intervention trial randomly encouraging reduced use before bed. Each design answers a different causal question, and the levels of conclusion must be written separately.

### 案例二：新教學法評估
兩班前測差異大，後測直接比較會混淆基線。
應報告前測、流失、實施忠誠度與班級群集，
以協方差或多層次模型估計，並做未測混淆敏感度分析。
若只報告 p 值而無效應量，校方無法判斷成本效益。

The two classes differ greatly at pretest, so directly comparing posttests would confound the baseline. Report the pretest, attrition, implementation fidelity and class clustering, estimate with covariance or multilevel models, and run a sensitivity analysis for unmeasured confounding. If only the p value is reported with no effect size, the school cannot judge cost-effectiveness.

### 案例三：量表信度高但效度低
自尊量表內部一致性 .92，卻主要測社會讚許。
提高題數只會更精確測錯構念。
須做內容審查、與行為效標相關、區分效度與測量等值，
必要時重寫題目並在新樣本驗證。

The self-esteem scale has internal consistency .92, yet mainly measures social desirability. Adding more items only measures the wrong construct more precisely. Content review, correlation with behavioural criteria, discriminant validity and measurement invariance are needed, and if necessary the items should be rewritten and validated in a new sample.

### 實務檢查清單
- 主要結果與分析是否預先定明？
  Are the primary outcome and analysis specified in advance?
- 隨機分配與抽樣是否分開報告？
  Are random assignment and sampling reported separately?
- 效應量、區間與原始單位是否齊全？
  Are the effect size, interval and raw units all present?
- 缺失、流失與排除是否透明？
  Are missing data, attrition and exclusions transparent?
- 測量信效度是否適合本樣本？
  Is the measurement reliability and validity suitable for this sample?
- 多重比較與子組分析是否披露？
  Are multiple comparisons and subgroup analyses disclosed?
- 結論是否超出設計可支持範圍？
  Does the conclusion exceed what the design can support?

## 常見誤解與修正 / Common Misconceptions

- 誤解：p 小於 .05 證明假設為真。
  修正：p 是零模型下數據極端程度。
  Misconception: p below .05 proves the hypothesis is true. Correction: p is the degree of extremeness of the data under the null model.
- 誤解：隨機分配保證樣本代表母群。
  修正：分配支撐因果，抽樣支撐推廣。
  Misconception: random assignment guarantees the sample represents the population. Correction: assignment supports causation; sampling supports generalisation.
- 誤解：信度高即效度高。
  修正：一致地測錯構念仍是無效。
  Misconception: high reliability means high validity. Correction: consistently measuring the wrong construct is still invalid.
- 誤解：相關弱即無因果效應。
  修正：測量誤差、範圍限制與非線性可掩蓋效應。
  Misconception: a weak correlation means no causal effect. Correction: measurement error, range restriction and nonlinearity can mask an effect.
- 誤解：控制愈多變項愈嚴謹。
  修正：控制中介或碰撞變項可製造偏差。
  Misconception: controlling more variables is more rigorous. Correction: controlling a mediator or a collider can create bias.
- 誤解：預註冊禁止探索。
  修正：探索可做，但須與驗證結論分開標示。
  Misconception: preregistration forbids exploration. Correction: exploration can be done, but must be labelled separately from confirmatory conclusions.

## 學習目標與自我評估 / Learning Outcomes

完成本課後，讀者應能：

After completing this course, readers should be able to:

1. 為問題選擇相關、準實驗或實驗設計。
   Choose a correlational, quasi-experimental or experimental design for the question.
2. 畫因果圖並識別混淆、中介與碰撞。
   Draw a causal diagram and identify confounders, mediators and colliders.
3. 報告效應量、區間與精確 p 值。
   Report effect sizes, intervals and exact p values.
4. 以基礎比率解讀篩查結果。
   Interpret screening results using the base rate.
5. 估計檢定力與群集設計效應。
   Estimate power and the clustering design effect.
6. 寫出可審計的預註冊與分析日誌。
   Write an auditable preregistration and analysis log.
自評方法：拿一篇論文，逐項標示構念、比較、
效度威脅與結論等級；標不出者即閱讀缺口。

Self-assessment method: take a paper and mark, item by item, the construct, the comparison, the validity threats and the level of conclusion; whatever you cannot mark is a gap in your reading.

## 報告範例 / Reporting Example

研究問題：睡前減少手機使用能否改善青少年睡眠？
設計：班級隨機分配，介入組兩週睡前一小時停用，
對照組維持日常；主要結果為睡眠時長與入睡潛伏期。
測量：腕動儀加睡眠日記，避免只靠回憶。
分析：預註冊主要模型、缺失處理與群集校正。
報告句式：介入組平均多睡 24 分鐘，
95% 信賴區間 8 至 40 分鐘，標準化效應 d=0.36。
解讀：效應具實務意義但區間寬，
且班級數目有限，推廣至全港需現場複製。
限制：參與者知悉分組，期望效應不能完全排除；
依從性以裝置紀錄核對，並報告意向治療分析。
倫理：不沒收手機，不以睡眠數據懲罰學生，
家長同意與學生 assent 分開取得。

Research question: can reducing phone use before bed improve adolescents' sleep? Design: classes are randomly assigned, the intervention group stops use for one hour before bed for two weeks, and the control group keeps its usual routine; the primary outcomes are sleep duration and sleep-onset latency. Measurement: actigraphy plus a sleep diary, avoiding reliance on recall alone. Analysis: preregister the primary model, missing-data handling and clustering correction. Reporting format: the intervention group slept on average 24 minutes more, 95% confidence interval 8 to 40 minutes, standardised effect d = 0.36. Interpretation: the effect is practically meaningful but the interval is wide, and the number of classes is limited, so generalising to all of Hong Kong requires field replication. Limitations: participants knew their group, so expectation effects cannot be fully ruled out; compliance is checked against device records, and an intention-to-treat analysis is reported. Ethics: phones are not confiscated, sleep data are not used to punish students, and parental consent and student assent are obtained separately.

## 覆檢問題 / Review Prompts

- 本課哪個主張證據最強？樣本與測量是甚麼？
  Which claim in this course has the strongest evidence? What are the sample and the measurement?
- 哪個主張最易被媒體誇大？誇大在哪一步？
  Which claim is most easily exaggerated by the media? At which step does the exaggeration happen?
- 若資源減半，應保留哪個機制或設計元素？
  If resources were halved, which mechanism or design element should be kept?
- 若對象換成香港本地群體，甚麼假設要重驗？
  If the target were changed to a local Hong Kong population, which assumptions would need retesting?
- 哪個數字必須同時報告基線或區間？
  Which number must be reported together with a baseline or an interval?
- 下一步複製或覆檢應在何時、用何指標？
  When should the next replication or review happen, and with which indicators?
答題時先寫證據等級，再寫結論，
避免以熟悉感代替證據強度。

When answering, write the level of evidence first and the conclusion second, avoiding substituting familiarity for strength of evidence.

## 一頁總結 / One-Page Summary

研究品質由問題、設計、測量與推論共同決定。隨機分配支撐因果，隨機抽樣支撐推廣
；p 只量度與零模型相容程度，效應量與區間回答大小與精確度。信度是效度前提非
保證，低檢定力與未披露自由度令文獻誇大。報告交代操作化、效度威脅、樣本、預註
冊偏離、缺失處理與複製可能性。

Research quality is determined jointly by the question, design, measurement and inference. Random assignment supports causation and random sampling supports generalisation; p only measures compatibility with the null model, while effect size and interval answer magnitude and precision. Reliability is a prerequisite for validity, not a guarantee, and low power and undisclosed degrees of freedom inflate the literature. Reports should state the operationalisation, validity threats, sample, preregistration deviations, missing-data handling and replicability.

## 延伸閱讀 / Further Reading

- Fisher, R. A. (1935). The Design of Experiments.
- Cronbach, L. J., & Meehl, P. E. (1955). Construct validity.
- Cohen, J. (1994). The earth is round (p < .05).
- Shadish, W. R., et al. (2002). Experimental and Quasi-Experimental Designs.
- Simmons, J. P., et al. (2011). False-positive psychology.
- Open Science Collaboration. (2015). Reproducibility of psychological science. Science.

## 圖解 / Diagrams

### 流程圖 Flowchart

```mermaid
flowchart TD
 A["研究方法：界定問題"] --> B["設計與測量"]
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
 title 研究方法 研習進度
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
 root((研究方法))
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


## 補厚擴充一：三個完整 worked examples（逐步統計計算）

以下數字全屬教學演算（worked example），不是任何真實研究結果。演算次序固定為：
先寫研究問題與比較，再寫公式與代入，最後才解讀。考試與報告都應維持這個次序，
因為最常見的錯誤不是按錯計算機，而是未界定比較就先選檢驗。

All the numbers below are teaching calculations (worked examples), not results from any real study. The order of calculation is fixed: first state the research question and the comparison, then the formula and substitution, and only then the interpretation. Examinations and reports should both keep this order, because the most common error is not pressing the wrong calculator key, but choosing a test before defining the comparison.

### 例一：兩組均值差、t、Cohen's d 與信賴區間

情境：隨機分配 128 名學生，介入組與對照組各 64 人，專注測驗（滿分 80）均值
分別為 52 與 48，合併標準差（pooled SD）為 10。

Scenario: 128 students are randomly assigned, 64 each to the intervention and control groups, and their means on a concentration test (full mark 80) are 52 and 48 respectively, with a pooled standard deviation (pooled SD) of 10.

第一步，原始效應（raw effect）就是兩均值之差：$52-48=4$ 分。原始單位永遠先報，
因為「4 分」能直接對照測驗內容與介入成本，標準化效應不能取代它。

Step 1: the raw effect is simply the difference between the two means: $52-48=4$ points. Raw units are always reported first, because '4 points' can be compared directly with the test content and the cost of the intervention, and a standardised effect cannot replace it.

第二步，標準化效應 Cohen's d 把差除以合併標準差：

Step 2: the standardised effect, Cohen's d, divides the difference by the pooled standard deviation:

$$d=\frac{52-48}{10}=0.40$$

即介入組平均高出 0.40 個標準差。Cohen (1988) 的 .2/.5/.8 只是粗略參照，
0.40 是否「值得」要看 4 分換來甚麼、介入要花多少課時，而不是看它接近哪個標籤。

That is, the intervention group scores on average 0.40 standard deviations higher. Cohen's (1988) .2/.5/.8 are only rough reference points; whether 0.40 is 'worth it' depends on what 4 points buy and how many lesson hours the intervention costs, not on which label it is close to.

第三步，均值差的標準誤（standard error of the difference）同時受變異與樣本量影響：

Step 3: the standard error of the difference is affected by both variability and sample size:

$$SE=10\sqrt{\frac{1}{64}+\frac{1}{64}}=10\sqrt{\frac{2}{64}}\approx1.77$$

第四步，t 值是差除以標準誤：$t=4/1.77\approx2.26$，自由度 $64+64-2=126$，
雙尾 p 約 .026。注意 t 的分子是效應、分母是精確度，所以同一效應在更大樣本會
得到更大 t 與更小 p，這正是詳解 5 的道理，數字在此再走一遍是為了讓讀者親手核對。

Step 4: the t value is the difference divided by the standard error: $t=4/1.77\approx2.26$, degrees of freedom $64+64-2=126$, and the two-tailed p is about .026. Note that the numerator of t is the effect and the denominator is precision, so the same effect in a larger sample gives a larger t and a smaller p; this is exactly the point of Solution 5, and running the numbers again here lets readers check it by hand.

第五步，95% 信賴區間約為 $4\pm1.96(1.77)$，即約 $[0.54,\ 7.46]$ 分。正確讀法是：
與這批數據相容的真差異大致落在半分至七分半之間；區間下限接近零，代表「效應
可能很小」仍未被排除。報告句式應同時給三樣東西：差 4.0 分，95% CI [0.5, 7.5]，
d = 0.40，p = .026。只寫「顯著提升」把大小與不確定性都丟掉了。

Step 5: the 95% confidence interval is about $4\pm1.96(1.77)$, that is about $[0.54,\ 7.46]$ points. The correct reading is: the true difference compatible with these data lies roughly between half a point and seven and a half points; the lower limit being close to zero means 'the effect may be very small' has not been ruled out. The reporting format should give three things at once: a difference of 4.0 points, 95% CI [0.5, 7.5], d = 0.40, p = .026. Writing only 'significantly improved' throws away both magnitude and uncertainty.

### 例二：相關係數的檢驗與 Fisher z 區間

情境：102 名青少年，睡眠時數與翌日情緒評分 r = .30。

Scenario: 102 adolescents, with sleep hours and next-day mood ratings correlated at r = .30.

第一步，$r^2=.09$，即兩變項線性共享約 9% 變異。「共享變異」不是「睡眠解釋了
9% 情緒的成因」，方向與第三變項都未定。

Step 1: $r^2=.09$, meaning the two variables linearly share about 9% of their variance. 'Shared variance' is not 'sleep explains 9% of the causes of mood'; direction and third variables are both undetermined.

第二步，檢驗 r 是否異於零：

Step 2: test whether r differs from zero:

$$t=r\sqrt{\frac{n-2}{1-r^2}}=.30\sqrt{\frac{100}{1-.09}}\approx3.14,\quad df=100$$

p 約 .002。第三步，r 的抽樣分佈偏斜，不能直接用 r ± 1.96SE，要先做 Fisher z
轉換：$z=\text{atanh}(.30)\approx.310$，$SE_z=1/\sqrt{n-3}=1/\sqrt{99}\approx.101$，
z 的 95% 區間約 [.112, .507]，再以 tanh 轉回 r 尺度，得到約 [.11, .47]。區間
不對稱（下距 .19、上距 .17）正是轉換的結果。解讀：關聯方向為正的證據不弱，
但強度可以是弱（.11）也可以接近中等（.47），規劃介入時應按區間下限保守估計，
而不是按點估計 .30 樂觀承諾。

p is about .002. Step 3: the sampling distribution of r is skewed, so you cannot directly use r ± 1.96SE; first apply the Fisher z transformation: $z=\text{atanh}(.30)\approx.310$, $SE_z=1/\sqrt{n-3}=1/\sqrt{99}\approx.101$, the 95% interval for z is about [.112, .507], and transforming back to the r scale with tanh gives about [.11, .47]. The interval's asymmetry (lower distance .19, upper distance .17) is exactly the result of the transformation. Interpretation: the evidence that the association is positive is not weak, but its strength could be weak (.11) or close to moderate (.47), so when planning an intervention, estimate conservatively from the lower limit of the interval rather than promising optimistically from the point estimate .30.

### 例三：2×2 列聯表、卡方、風險比與勝算比

情境：200 名學生，介入組 100 人中 40 人達標，對照組 100 人中 25 人達標。

Scenario: 200 students, of whom 40 of the 100 in the intervention group meet the standard and 25 of the 100 in the control group meet the standard.

第一步，期望頻數（expected frequency）：總達標率 65/200 = .325，每組期望達標
32.5 人、未達標 67.5 人。第二步，卡方把每格「觀察減期望」平方後除以期望再加總：

Step 1, expected frequency: the overall rate of meeting the standard is 65/200 = .325, so each group is expected to have 32.5 meeting the standard and 67.5 not meeting it. Step 2: chi-square squares each cell's 'observed minus expected', divides by the expected value, and sums:

$$\chi^2=2\left[\frac{(40-32.5)^2}{32.5}+\frac{(60-67.5)^2}{67.5}\right]\approx5.13,\quad df=1$$

p 約 .024。第三步，效應量有三種讀法，必須分清：風險差（risk difference）=
.40 − .25 = .15，即每 100 人多 15 人達標，倒數約 6.7，意思是平均介入約 7 人
多換來 1 人達標（number needed to treat）；風險比（risk ratio）= .40/.25 = 1.60；
勝算比（odds ratio）= (40×75)/(60×25) = 2.00。勝算比 2.0 聽起來比風險比 1.6
「大」，但兩者描述同一批數據。媒體最愛報勝算比，讀者要追問基線率：達標率由
25% 升到 40% 與由 2.5% 升到約 4.9% 可以有相近勝算比，實務意義完全不同。

p is about .024. Step 3: the effect size has three readings that must be distinguished: the risk difference = .40 − .25 = .15, meaning 15 more people per 100 meet the standard, whose reciprocal is about 6.7, meaning on average intervening with about 7 people yields 1 extra person meeting the standard (number needed to treat); the risk ratio = .40/.25 = 1.60; and the odds ratio = (40×75)/(60×25) = 2.00. An odds ratio of 2.0 sounds 'bigger' than a risk ratio of 1.6, but the two describe the same data. The media love reporting odds ratios, and readers should ask about the baseline rate: a rate rising from 25% to 40% and one rising from 2.5% to about 4.9% can have similar odds ratios, yet their practical meanings are completely different.

## 補厚擴充二：效應量與檢定力數字表

### 樣本量與檢定力對照（兩組比較、雙尾 α = .05）

下表用常態近似 $n=2(1.96+0.84)^2/d^2$ 計算每組所需人數（檢定力 .80），並列出
每組只有 50 人時對各效應的檢定力。數字是規劃近似，正式申請要用專門軟件按設計
（配對、群集、流失）再算。

The table below uses the normal approximation $n=2(1.96+0.84)^2/d^2$ to calculate the number needed per group (power .80), and lists the power for each effect when there are only 50 people per group. The numbers are planning approximations; a formal application should use specialist software to recalculate for the design (pairing, clustering, attrition).

| Cohen's d | 每組所需 n（檢定力 .80） | 每組 n = 50 時檢定力 | 判讀 |
|---|---|---|---|
| 0.20 | 393 | 約 .17 | 小效應研究若只有百人，陰性結果幾乎不提供資訊 |
| 0.30 | 175 | 約 .32 | 心理學常見效應量級，多數小型研究檢定力不足 |
| 0.50 | 63 | 約 .71 | 中等效應也要每組六十多人 |
| 0.80 | 25 | 約 .98 | 大效應才容許小樣本 |

讀表要點有三。第一，所需樣本與 $d^2$ 成反比：效應減半，樣本要變四倍，不是兩倍，
這是預算規劃最常低估的一步。第二，檢定力 .17 的研究即使真效應存在，十次有八次
以上得不到顯著；此時「不顯著」不能讀成「無效應」，只能讀成「未有結論」。第三，
規劃時應代入最小有意義效應（smallest effect size of interest），而不是文獻裏
被贏家詛咒膨脹過的點估計，否則複製研究會系統性樣本不足。

There are three key points in reading the table. First, the required sample is inversely proportional to $d^2$: halving the effect quadruples the sample rather than doubling it, and this is the step most often underestimated in budget planning. Second, in a study with power .17, even if a true effect exists, more than eight times out of ten it will not reach significance; 'not significant' then cannot be read as 'no effect', only as 'no conclusion yet'. Third, planning should substitute the smallest effect size of interest, not a point estimate from the literature inflated by the winner's curse, otherwise replication studies will be systematically under-sampled.

### 效應量換算速查

| 指標 | 公式或定義 | 例：d = 0.40 時 |
|---|---|---|
| Cohen's d | 均值差 / 合併標準差 | 0.40 |
| 點二列相關 r | $r=d/\sqrt{d^2+4}$（兩組等大） | 約 .196 |
| 變異解釋比例 | $r^2$ | 約 .038，即約 3.8% |
| 兩分佈重疊 | 標準常態重疊面積 | 約 84% 重疊 |
| 隨機抽一對勝出機率 | $\Phi(d/\sqrt{2})$ | 約 .61 |

這張表專治「d = 0.40 好像很大、r² = 3.8% 好像很小」的錯覺：它們是同一效應的
不同尺度。介入令隨機一名介入組學生有約 61% 機會高於隨機一名對照組學生，同時
兩組分佈仍有約八成重疊。向決策者報告時，原始單位與達標率變化通常比任何標準化
指標都更能支持成本效益判斷。

This table is designed to cure the illusion that 'd = 0.40 seems large, r² = 3.8% seems small': they are the same effect on different scales. The intervention gives a randomly chosen intervention-group student about a 61% chance of scoring above a randomly chosen control-group student, while the two distributions still overlap by about 80%. When reporting to decision-makers, raw units and changes in the rate of meeting a standard usually support cost-effectiveness judgements better than any standardised index.

### 信度、測量標準誤與題數

Cronbach's alpha 在題目平均題間相關 $\bar r$、題數 k 時近似
$\alpha=k\bar r/[1+(k-1)\bar r]$。10 題、平均題間相關 .30 時
$\alpha=3.0/3.7\approx.81$；把題數減半至 5 題，$\alpha=1.5/2.2\approx.68$。
這說明 alpha 高有一部分只是題多、題目彼此重複，不等於構念覆蓋全面。測量標準誤
$SEM=SD\sqrt{1-\text{信度}}$：量表 SD = 10、信度 .84 時 SEM = 4 分，個人分數
的約 95% 區間寬達 ±8 分。用這種量表給個別學生貼「高焦慮」標籤，誤差遠大於
多數人想像；同一量表用於組均值比較時誤差被樣本平均掉，結論可以穩健得多。
信度是「對誰、作甚麼決定」的問題，不是量表的固定屬性。

Cronbach's alpha, given the average inter-item correlation $\bar r$ and the number of items k, is approximately $\alpha=k\bar r/[1+(k-1)\bar r]$. With 10 items and an average inter-item correlation of .30, $\alpha=3.0/3.7\approx.81$; halving the items to 5 gives $\alpha=1.5/2.2\approx.68$. This shows that a high alpha is partly just a matter of having many mutually redundant items, and does not mean the construct is covered comprehensively. The standard error of measurement is $SEM=SD\sqrt{1-\text{reliability}}$: with a scale SD of 10 and reliability .84, SEM = 4 points, and the roughly 95% interval for an individual score is as wide as ±8 points. Using such a scale to label an individual student 'high anxiety' involves far more error than most people imagine; when the same scale is used to compare group means, the error is averaged away by the sample and conclusions can be much more robust. Reliability is a question of 'for whom, and for what decision', not a fixed property of a scale.

## 補厚擴充三：雙語術語深化與誤解澄清

### 術語深化表（進階）

| English | 中文 | 一句判讀 |
|---|---|---|
| Standard error | 標準誤 | 估計量在重複抽樣下的波動，不是數據本身的標準差 |
| Sampling distribution | 抽樣分佈 | 假想重複做研究時估計值的分佈，區間與 p 都建基於此 |
| Type I / II error | 第一／二類錯誤 | 假陽性／假陰性；調低一個通常推高另一個 |
| Statistical vs practical significance | 統計與實務顯著性 | 前者問精確度，後者問值不值得，兩者獨立 |
| Regression to the mean | 迴歸均值 | 極端分數下次傾向回落，選低分者介入最易誤認療效 |
| Attrition | 流失 | 流失若與分組及結果相關，隨機分配的保護即失效 |
| Intention-to-treat | 意向治療分析 | 按原分組分析，保留隨機化；只分析完成者會引入選擇偏差 |
| Manipulation check | 操縱檢核 | 確認介入真的改變了目標心理狀態，而非只改了程序 |
| Demand characteristics | 需求特徵 | 參與者猜到假設後配合或抗拒作答 |
| Common method variance | 共同方法變異 | 同一問卷同日自評，相關可被方法本身膨脹 |
| Range restriction | 範圍限制 | 樣本太同質（如只收精英學生）會壓低相關 |
| Sensitivity analysis | 敏感度分析 | 換合理假設重算，看結論是否翻轉 |

### 誤解澄清（進階六則）

**誤解：信賴區間包含零，所以效應不存在。** 修正：區間同時包含零與有意義的數值
時，結論是證據不足；要主張「效應小到可忽略」，需要等值檢驗（equivalence test），
證明區間整段落在預先定明的無意義範圍內。缺席證據與證據缺席是兩回事。

**Misconception: the confidence interval includes zero, so the effect does not exist.** Correction: when the interval includes both zero and meaningful values, the conclusion is insufficient evidence; to claim 'the effect is small enough to ignore' requires an equivalence test, proving that the whole interval lies within a pre-specified range of meaninglessness. Absence of evidence and evidence of absence are two different things.

**誤解：p = .049 與 p = .051 是兩種結論。** 修正：兩者的證據強度幾乎相同，
跨門檻只是標籤翻轉。報告精確 p 與區間，讓讀者看到連續證據，正是為了避免這種
二分跳躍。

**Misconception: p = .049 and p = .051 are two different conclusions.** Correction: the strength of evidence in the two is almost identical, and crossing the threshold is only a label flipping. Reporting the exact p and the interval, letting readers see continuous evidence, is precisely how to avoid this dichotomous jump.

**誤解：控制了人口變項，觀察研究就等同實驗。** 修正：統計控制只處理已測量且
模型形式正確的混淆；未測混淆、測量誤差與錯誤函數形式都不會因「加了協變項」
消失。控制變項清單長，不代表因果假設強。

**Misconception: having controlled demographic variables, an observational study equals an experiment.** Correction: statistical control only handles confounds that are measured and whose model form is correct; unmeasured confounding, measurement error and wrong functional forms do not disappear because 'covariates were added'. A long list of control variables does not mean strong causal assumptions.

**誤解：前測分數最低的學生進步最多，證明介入對弱者最有效。** 修正：迴歸均值
保證極端低分者下次平均回升，即使介入完全無效。沒有對照組的「弱者進步」圖案
幾乎必然出現，不能作效應證據。

**Misconception: the students with the lowest pretest scores improved the most, proving the intervention works best for the weakest.** Correction: regression to the mean guarantees that extreme low scorers rebound on average next time, even if the intervention is completely ineffective. The 'weakest improve' pattern without a control group will almost inevitably appear and cannot serve as evidence of an effect.

**誤解：樣本很大，所以結果可信。** 修正：大樣本只縮小隨機誤差，不修復選擇偏差、
測量偏差與混淆；偏差不變而標準誤變小，結果是「非常精確地錯」，區間窄得令人
誤以為可信。

**Misconception: the sample is huge, so the result is trustworthy.** Correction: a large sample only shrinks random error; it does not repair selection bias, measurement bias or confounding. With bias unchanged and the standard error smaller, the result is 'very precisely wrong', with an interval so narrow it misleads people into trusting it.

**誤解：預註冊了就不能改分析。** 修正：預註冊鎖定的是驗證性結論的資格，不是
禁止學習；偏離可以做、可以報，但須披露並把新分析標為探索性，留待新數據驗證。

**Misconception: once preregistered, the analysis cannot be changed.** Correction: preregistration locks down eligibility for confirmatory conclusions, not a ban on learning; deviations can be made and reported, but must be disclosed and the new analysis labelled exploratory, to be validated on new data.

### 設計選擇決策表

| 問題類型 | 首選設計 | 主要威脅 | 結論等級 |
|---|---|---|---|
| 介入是否有效 | 隨機對照試驗 | 流失、期望效應、實施忠誠度 | 樣本內因果 |
| 政策已實施、不能隨機 | 差異中的差異／斷點迴歸 | 平行趨勢或斷點附近操縱 | 假設成立下因果 |
| 變項不能操縱（性格、家境） | 縱貫加因果圖 | 未測混淆、反向因果 | 關聯加方向證據 |
| 篩查工具是否可用 | 效標效度加基礎比率分析 | 盛行率低令陽性多為假 | 分類表現，非因果 |
| 機制如何運作 | 實驗操縱中介／調節設計 | 中介未隨機化 | 機制證據，強度視操縱而定 |

用表的方法是先認問題類型再選設計，而不是先有方便的數據再倒推問題。每行最後一欄
提醒：結論措辭必須與設計等級匹配，相關設計寫「預測」，準實驗寫「在假設下估計」，
隨機實驗才寫「造成」。

The way to use the table is to identify the type of question first and then choose the design, rather than having convenient data first and reasoning backwards to a question. The last column of each row is a reminder: the wording of conclusions must match the level of the design — correlational designs write 'predicts', quasi-experiments write 'estimated under assumptions', and only randomised experiments write 'causes'.
