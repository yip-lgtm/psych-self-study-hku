# PSYC7020 — Research Methods and Statistics II

## 研究方法與統計 II：從估計差異到解釋過程 / From Estimating Differences to Explaining Processes

本章是進階研究方法與統計，定位有別於統計 I 的基礎推論訓練。統計 I 主要處理抽樣分佈、假設檢定、信賴區間、t 檢定、變異數分析與簡單迴歸；本章則追問更困難的問題：一個效應透過甚麼機制產生、在甚麼條件下改變、量表分數在不同群體之間是否代表同一建構、個案嵌套在治療師或學校之內時誤差結構如何改變，以及當研究問題涉及意義與經驗時，質性證據應如何被嚴格地產生與判斷。臨床心理學的論文設計往往同時面對這些問題，因此方法選擇不能只是軟件選單的選擇，而必須由研究問題、設計、測量模型與資料結構共同決定。

This chapter covers advanced research methods and statistics and is deliberately distinct from the foundational inference training of Statistics I. Statistics I mainly addresses sampling distributions, hypothesis tests, confidence intervals, t tests, analysis of variance, and simple regression. This chapter asks harder questions: through what mechanism does an effect arise, under what conditions does it change, do scale scores represent the same construct across groups, how does the error structure change when cases are nested within therapists or schools, and how should qualitative evidence be produced and judged rigorously when the question concerns meaning and experience? Clinical psychology dissertation designs often face all of these problems at once, so method choice cannot be a mere software-menu choice; it must follow jointly from the research question, design, measurement model, and data structure.

全章貫穿一個紀律：先寫下估計目標，再選擇模型。估計目標包括你想估計的是總效應、直接效應、間接效應、條件效應、潛在平均差異，還是某個群體內的經驗結構；也包括目標母體、時間順序與可接受的假設。許多看似技術性的爭議，例如應否控制某個共變項、應否把中介變項放入迴歸、應否比較兩地平均分，其實都是估計目標未說清楚所致。模型愈複雜，愈需要把假設寫到可以被批評的位置，而不是把複雜性當作嚴謹性的證明。

One discipline runs through the whole chapter: state the estimand before choosing the model. The estimand includes whether you want a total effect, a direct effect, an indirect effect, a conditional effect, a latent mean difference, or the structure of experience within a group; it also includes the target population, temporal ordering, and acceptable assumptions. Many apparently technical disputes—whether to control a covariate, whether to enter a mediator into a regression, whether to compare means across two places—arise because the estimand was never made clear. The more complex the model, the more its assumptions must be written where they can be criticised, rather than complexity itself being treated as proof of rigour.

## 雙語關鍵概念表 / Bilingual Key Concepts Table

| 中文概念 | English concept | 本章判準 / Criterion in this chapter |
|---|---|---|
| 估計目標 | Estimand | 先定義要估計的量，再選模型 / Define the quantity before the model |
| 反事實 | Counterfactual | 同一個案在另一處理下的潛在結果 / Potential outcome under the alternative treatment |
| 中介效應 | Mediation / indirect effect | 回答效應如何傳遞 / How an effect is transmitted |
| 調節效應 | Moderation / interaction | 回答效應對誰或何時較強 / For whom or when an effect differs |
| 條件過程 | Conditional process | 中介路徑本身受調節 / A mediated path that is itself moderated |
| 潛在變項 | Latent variable | 由多個指標共同反映的建構 / Construct reflected by multiple indicators |
| 探索性因素分析 | Exploratory factor analysis (EFA) | 發現可能的因素結構 / Discovering a plausible factor structure |
| 驗證性因素分析 | Confirmatory factor analysis (CFA) | 檢驗預先指定的測量結構 / Testing a prespecified measurement structure |
| 測量不變性 | Measurement invariance | 跨群體比較前須成立的等值層次 / Equivalence required before group comparison |
| 結構方程模型 | Structural equation modelling (SEM) | 同時估計測量與結構關係 / Joint estimation of measurement and structural relations |
| 傾向分數 | Propensity score | 給定共變項下接受處理的機率 / Probability of treatment given covariates |
| 多層次模型 | Multilevel model (MLM) | 處理嵌套與群集相關 / Modelling nesting and clustered dependence |
| 組內相關 | Intraclass correlation (ICC) | 群集層次變異所佔比例 / Share of variance at the cluster level |
| 隨機截距 | Random intercept | 各群集平均水準不同 / Cluster means are allowed to differ |
| 隨機斜率 | Random slope | 各群集內效應強度不同 / Within-cluster effects are allowed to differ |
| 主題分析 | Thematic analysis | 系統地建構跨資料的意義模式 / Systematically constructing patterns of meaning |
| 詮釋現象學分析 | Interpretative phenomenological analysis (IPA) | 深入理解個人如何賦予經驗意義 / Idiographic study of lived meaning-making |
| 混合方法 | Mixed methods | 有計劃地整合量化與質性證據 / Planned integration of quantitative and qualitative strands |
| 可信度 | Credibility | 質性詮釋是否可被資料支持 / Whether an interpretation is supported by the data |
| 預註冊 | Preregistration | 在看結果前記錄假設與分析計劃 / Recording hypotheses and analysis plans before seeing results |

## 五個心智模型 / Five Mental Models

### 心智模型一：因果推論先於統計控制 / Mental Model 1: Causal Inference Precedes Statistical Control

因果問題的核心不是迴歸係數是否顯著，而是同一個人若接受另一種處理，結果會否不同。Rubin (1974) 的潛在結果框架把這一點寫得最清楚：每名個案原則上有接受處理與不接受處理兩個潛在結果，但現實中只能觀察其中一個，缺失的反事實必須靠設計或假設補上。隨機分配之所以有力，是因為它在期望上平衡已測與未測的處理前差異；觀察研究則必須逐一交代混淆如何被阻斷、哪些變項不應控制，以及結論對未測混淆有多敏感。把所有可用變項塞進模型並不等於控制混淆，控制處理後變項甚至可能阻斷真正的中介路徑，控制共同結果更可能開啟對撞偏誤。

The core of a causal question is not whether a regression coefficient is significant, but whether the same person would have had a different outcome under another treatment. The potential-outcomes framework of Rubin (1974) states this most clearly: each case in principle has a potential outcome under treatment and under no treatment, but only one can be observed, so the missing counterfactual must be supplied by design or assumption. Random assignment is powerful because it balances measured and unmeasured pre-treatment differences in expectation; observational research must instead show how confounding is blocked, which variables should not be controlled, and how sensitive conclusions are to unmeasured confounding. Entering every available variable into a model is not the same as controlling confounding: controlling a post-treatment variable may block a genuine mediating path, and controlling a common effect can open collider bias.

$$
\tau_i = Y_i(1) - Y_i(0), \qquad \text{ATE} = E[Y_i(1) - Y_i(0)]
$$

Hill (1965) 提出的考量——關聯強度、一致性、特異性、時間順序、生物學梯度、合理性、連貫性、實驗證據與類比——常被誤用為逐項打勾的因果清單。較準確的讀法是：這些是判斷觀察證據時要權衡的面向，其中時間順序是邏輯上必需的，其餘則沒有任何一項單獨構成證明，也沒有一項缺席便自動否定因果。Pearl (2009) 的圖模型補上了另一種語言：有向無環圖把研究者相信的因果結構畫出來，使「應控制甚麼」可以由圖的結構推導，而不是由逐步迴歸的顯著性決定。臨床研究者應同時能用潛在結果說清估計目標，用圖說清假設。

The considerations proposed by Hill (1965)—strength, consistency, specificity, temporality, biological gradient, plausibility, coherence, experiment, and analogy—are often misused as a tick-box causal checklist. A more accurate reading is that they are aspects to weigh when judging observational evidence: temporality is logically necessary, but no other single consideration constitutes proof, and the absence of one does not automatically refute causation. The graphical approach of Pearl (2009) supplies another language: a directed acyclic graph draws the causal structure the researcher believes in, so that what to control can be derived from the graph rather than decided by stepwise significance. Clinical researchers should be able to state the estimand in potential-outcome terms and the assumptions in graphical terms.

```mermaid
flowchart LR
    C[處理前混淆變項<br/>Pre-treatment confounder] --> X[處理 X<br/>Treatment]
    C --> Y[結果 Y<br/>Outcome]
    X --> M[中介 M<br/>Mediator]
    M --> Y
    X --> Y
    X --> K[共同結果 K<br/>Collider]
    Y --> K
```

上圖同時顯示三種角色：混淆變項同時指向處理與結果，通常需要阻斷；中介位於處理與結果之間，估計總效應時不應控制；對撞變項是處理與結果的共同結果，控制它反而製造虛假關聯。同一個變項在不同研究問題中可以扮演不同角色，所以「共變項清單」永遠不能取代因果圖。報告觀察研究時，應交代時間順序、變項角色、缺失資料處理、重疊程度與敏感度分析，讓讀者判斷結論依賴哪些不可檢驗的假設。

The diagram shows three roles at once: a confounder points into both treatment and outcome and usually must be blocked; a mediator lies between treatment and outcome and should not be controlled when estimating the total effect; a collider is a common effect of treatment and outcome, and controlling it creates spurious association. The same variable can play different roles for different research questions, so a covariate list can never replace a causal graph. Reports of observational studies should state temporal ordering, variable roles, missing-data handling, degree of overlap, and sensitivity analyses, so readers can judge which untestable assumptions the conclusion depends on.

### 心智模型二：測量等值決定比較是否成立 / Mental Model 2: Measurement Equivalence Decides Whether Comparison Is Valid

跨文化或跨群體研究最容易犯的錯誤，是把量表分數的差異直接讀成建構的差異。Chen (2008) 提醒，觀察到的群體差異可能來自翻譯、參照群體效應、反應風格或題目功能差異，而不一定來自心理建構本身。Vandenberg and Lance (2000) 系統整理的測量不變性檢驗因此不是形式程序，而是比較的前提：形態不變性要求各組有相同的因素數目與負荷模式；度量不變性要求因素負荷相等，使潛在變項的單位可比，適合比較關係與路徑；純量不變性進一步要求截距相等，才支持潛在平均的比較；嚴格不變性再要求殘差變異相等，涉及觀察分數精確度的比較。

The easiest error in cross-cultural or cross-group research is to read a difference in scale scores directly as a difference in the construct. Chen (2008) warns that observed group differences may arise from translation, reference-group effects, response styles, or differential item functioning rather than from the psychological construct itself. The measurement-invariance tests systematised by Vandenberg and Lance (2000) are therefore not a formality but a precondition for comparison: configural invariance requires the same number of factors and loading pattern across groups; metric invariance requires equal factor loadings, making the latent unit comparable and supporting comparison of relations and paths; scalar invariance additionally requires equal intercepts and is what supports latent mean comparison; strict invariance further requires equal residual variances and concerns comparability of observed-score precision.

```mermaid
flowchart TD
    A[形態不變性<br/>Configural: same structure] --> B[度量不變性<br/>Metric: equal loadings]
    B --> C[純量不變性<br/>Scalar: equal intercepts]
    C --> D[嚴格不變性<br/>Strict: equal residuals]
    B --> E[可比較路徑與共變<br/>Compare paths and covariances]
    C --> F[可比較潛在平均<br/>Compare latent means]
```

Cheung and Rensvold (2002) 提出以擬合指數變化輔助判斷不變性，因為卡方差異檢定對樣本量非常敏感，大樣本下微小差異也會顯著。實務上應同時報告模型擬合、參數差異的大小、哪些題目造成不等值，以及放寬個別參數的部分不變性是否仍支持結論。部分純量不變性在有足夠不變錨點題目時可以支持平均比較，但前提是放寬的題目有實質理由，例如翻譯含義在兩地確有不同，而不是只為追逐擬合指數而逐題釋放。

Cheung and Rensvold (2002) proposed using changes in fit indices to supplement invariance decisions, because chi-square difference tests are highly sensitive to sample size and trivial differences become significant in large samples. In practice, researchers should report model fit, the size of parameter differences, which items produce non-invariance, and whether partial invariance after freeing individual parameters still supports the conclusion. Partial scalar invariance can support mean comparison when enough invariant anchor items remain, provided the freed items have a substantive rationale—for example, a translation whose meaning genuinely differs across places—rather than being released one by one merely to chase fit indices.

在香港與新加坡華人樣本之間比較，即使語言同屬中文，也不能假定等值自動成立：教育制度、求助規範、污名程度與日常用語都可能改變題目的心理含義。設計階段應做翻譯與回譯、認知訪談與試測；分析階段應預先決定不變性層次與判定準則；詮釋階段則要把不等值的題目當作文化資訊，而不只是統計麻煩。這種態度把測量學與文化心理學連起來：不等值本身可能揭示建構在不同生活世界中的組織方式。

Even when Hong Kong and Singapore Chinese samples share a language, equivalence cannot be assumed: education systems, help-seeking norms, stigma, and everyday usage can all change the psychological meaning of an item. The design stage should include translation and back-translation, cognitive interviewing, and piloting; the analysis stage should prespecify invariance levels and decision criteria; and the interpretation stage should treat non-invariant items as cultural information rather than mere statistical nuisance. This attitude connects psychometrics with cultural psychology: non-invariance itself may reveal how a construct is organised in different lifeworlds.

### 心智模型三：中介回答如何，調節回答對誰 / Mental Model 3: Mediation Asks How, Moderation Asks for Whom

中介與調節經常被混淆，但它們回答完全不同的問題。中介變項位於因果鏈中間，解釋效應如何傳遞，例如認知行為治療先減少反芻，再降低抑鬱症狀；調節變項則界定效應的邊界，指出效應對誰或在甚麼條件下較強，例如治療效果隨基線嚴重程度而不同。Baron and Kenny (1986) 的逐步法曾是中介檢定的標準，但它要求總效應先顯著、依賴各路徑分別顯著，檢定力低且邏輯不完整；現代做法直接估計間接效應並以拔靴法建立信賴區間，Preacher and Hayes (2008) 與 Hayes (2018) 系統推廣了這一路線。

Mediation and moderation are often confused, but they answer entirely different questions. A mediator sits in the middle of a causal chain and explains how an effect is transmitted—for example, cognitive behavioural therapy first reduces rumination and thereby lowers depressive symptoms. A moderator defines the boundary of an effect, indicating for whom or under what conditions it is stronger—for example, treatment benefit varying with baseline severity. The causal-steps approach of Baron and Kenny (1986) was once standard for mediation, but it required a significant total effect first, relied on separate path significance, and is low in power and logically incomplete. Modern practice estimates the indirect effect directly and builds a bootstrap confidence interval, an approach systematised by Preacher and Hayes (2008) and Hayes (2018).

$$
M = i_M + aX + e_M, \qquad Y = i_Y + c'X + bM + e_Y, \qquad \text{indirect effect} = ab, \qquad c = c' + ab
$$

$$
Y = i + b_1X + b_2W + b_3XW + e, \qquad \text{conditional effect of } X = b_1 + b_3W
$$

調節分析的關鍵不在交互作用項的 p 值本身，而在條件效應的形狀。連續調節變項不應為了畫圖方便而隨意二分，因為二分化丟失資訊並製造虛假門檻；較好的做法是報告簡單斜率、Johnson–Neyman 顯著區間，並在調節變項的實際觀察範圍內繪圖。Hayes (2018) 的條件過程分析進一步把兩者結合：間接效應本身可以隨調節變項而變，此時要報告的是條件間接效應與被調節中介指數，而不是一句「中介成立」便結束。

The key to moderation analysis is not the p value of the interaction term itself but the shape of the conditional effect. A continuous moderator should not be dichotomised merely for convenient plotting, because dichotomisation discards information and manufactures false thresholds; better practice reports simple slopes and the Johnson–Neyman region of significance, plotting within the observed range of the moderator. The conditional process analysis of Hayes (2018) goes further by combining the two: the indirect effect itself can vary with a moderator, in which case the report should give conditional indirect effects and the index of moderated mediation, rather than ending with a bare claim that mediation holds.

```mermaid
flowchart LR
    X[治療 X<br/>Treatment] -->|a 路徑 / a path| M[反芻 M<br/>Rumination]
    M -->|b 路徑 / b path| Y[抑鬱症狀 Y<br/>Depressive symptoms]
    X -->|c 直接效應 / direct effect| Y
    W[基線嚴重程度 W<br/>Baseline severity] -.->|調節 / moderates| M
    W -.->|調節 / moderates| Y
```

中介推論最脆弱之處是時間順序與未測混淆。橫斷面資料中 X、M、Y 同時測量，即使間接效應的拔靴區間不含零，也不能證明 X 先改變 M、M 再改變 Y；反向模型往往同樣擬合。較強的設計要在不同時間點測量處理、中介與結果，控制基線水準，並對中介—結果混淆做敏感度分析。統計顯著不能修復設計上的時間含糊，這是臨床研究者最需要內化的限制。

The most fragile points in mediation inference are temporal ordering and unmeasured confounding. In cross-sectional data where X, M, and Y are measured simultaneously, a bootstrap interval for the indirect effect that excludes zero still cannot prove that X changed M before M changed Y; reverse models often fit equally well. Stronger designs measure treatment, mediator, and outcome at different time points, control baseline levels, and run sensitivity analyses for mediator–outcome confounding. Statistical significance cannot repair temporal ambiguity in design, and this is the limitation clinical researchers most need to internalise.

### 心智模型四：潛在變項把測量誤差寫進模型 / Mental Model 4: Latent Variables Put Measurement Error Inside the Model

心理學的建構——焦慮、心理韌性、治療聯盟——不能直接觀察，只能由題目、分量表或評分者推斷。因素分析的基本思想是：題目之間的相關，部分來自共同的潛在因素，部分來自題目獨有的成分與測量誤差。Fabrigar and Wegener (2012) 強調探索性因素分析用於在結構未明時發現可能的因素組織；Brown (2015) 則說明驗證性因素分析用於檢驗研究者預先指定的測量結構，兩者的差別不在軟件，而在理論承諾的程度。用同一批資料先探索再「驗證」同一結構，會高估證據強度，理想做法是分樣本或用新樣本交叉驗證。

Psychological constructs—anxiety, resilience, therapeutic alliance—cannot be observed directly and must be inferred from items, subscales, or raters. The basic idea of factor analysis is that correlations among items arise partly from common latent factors and partly from item-specific components and measurement error. Fabrigar and Wegener (2012) emphasise that exploratory factor analysis discovers plausible factor organisation when structure is unclear; Brown (2015) shows that confirmatory factor analysis tests a measurement structure specified in advance. The difference lies not in software but in the degree of theoretical commitment. Exploring and then confirming the same structure in the same data overstates the evidence; split-sample or new-sample cross-validation is preferable.

$$
x_j = \tau_j + \lambda_j \eta + \varepsilon_j, \qquad \Sigma = \Lambda \Phi \Lambda^{\top} + \Theta
$$

上式中題目分數由截距、因素負荷乘潛在因素、再加獨有誤差組成；整體共變異數矩陣被分解為共同因素部分與獨有部分。由此可見，因素負荷不是「題目好壞」的絕對分數，而是題目與建構關係在特定模型、特定樣本中的估計。常見的負荷大於零點五之類門檻只能作粗略參考：低負荷可能源於題目涵蓋建構的獨特面向，高負荷也可能只是題目措辭重複。刪除題目應同時考慮內容效度，否則量表會變得統計上整齊、概念上貧乏。

In the equation above, an item score consists of an intercept, a factor loading times the latent factor, and unique error; the overall covariance matrix is decomposed into a common-factor part and a unique part. A factor loading is therefore not an absolute grade of item quality but an estimate of the item–construct relation within a particular model and sample. Rules of thumb such as loadings above 0.5 are only rough guides: a low loading may reflect an item covering a distinctive facet of the construct, and a high loading may merely reflect duplicated wording. Item deletion should weigh content validity alongside statistics, or the scale becomes statistically tidy and conceptually impoverished.

探索性因素分析的決策點包括抽取方法、因素數目與旋轉方式。主成分分析把總變異分解而非只分析共同變異，與共同因素模型目的不同，不應混為一談。因素數目不宜只靠特徵值大於一的 Kaiser 準則，平行分析與最小平均偏相關通常更可靠，並要結合碎石圖與可詮釋性。旋轉方面，心理建構多半彼此相關，斜交旋轉如 promax 或 oblimin 往往比強制因素不相關的 varimax 更符合現實；若斜交後因素相關接近零，結論自然回到正交情形。KMO 與 Bartlett 檢定只說明相關矩陣是否適合因素分析，不能代替上述判斷。

Decisions in exploratory factor analysis include extraction method, number of factors, and rotation. Principal component analysis decomposes total variance rather than common variance alone and serves a different purpose from the common factor model; the two should not be conflated. The number of factors should not rest solely on the Kaiser eigenvalue-greater-than-one rule; parallel analysis and minimum average partial correlation are usually more dependable and should be combined with the scree plot and interpretability. For rotation, psychological constructs are typically correlated, so oblique rotations such as promax or oblimin usually match reality better than varimax, which forces uncorrelated factors; if oblique factor correlations turn out near zero, the conclusion naturally returns to the orthogonal case. The KMO statistic and Bartlett test only indicate whether the correlation matrix is factorable and cannot replace these judgements.

信度分析同樣需要模型思維。Cronbach 係數 alpha 假設題目本質上 tau 等值，即各題對真分數的負荷相等，違反時 alpha 可能低估或高估信度；McDonald 係數 omega 從因素模型出發，容許負荷不等，通常更貼近實際測量結構。高 alpha 也不等於單維度，題目愈多 alpha 愈容易上升。報告量表時應同時交代因素結構、omega、題目內容與測量不變性證據，而不是只報一個 alpha 便宣稱量表可靠有效。

Reliability analysis likewise requires model thinking. Cronbach alpha assumes essential tau-equivalence, that items load equally on the true score; when this fails, alpha can under- or over-estimate reliability. McDonald omega starts from the factor model and allows unequal loadings, usually matching the actual measurement structure more closely. A high alpha also does not imply unidimensionality, and alpha rises readily as items are added. Scale reports should present factor structure, omega, item content, and measurement-invariance evidence together, rather than reporting a single alpha and declaring the scale reliable and valid.

結構方程模型把測量模型與結構模型合併：前者連接指標與潛在變項，後者連接潛在變項彼此之間。Kline (2016) 提醒，SEM 的「因果」來自研究者的理論與設計，模型擬合本身不能證明方向；等價模型可以給出完全相同的擬合卻含相反的因果故事。擬合指數如 CFI、TLI、RMSEA、SRMR 應整體判讀，並檢查殘差、參數合理性與理論一致性。修正指數提示放寬參數可改善擬合，但逐項按修正指數改模型等於在同一資料中探索，必須有理論理由並在新樣本中驗證，否則只是過度擬合。

Structural equation modelling combines a measurement model linking indicators to latent variables with a structural model linking latent variables to each other. Kline (2016) reminds us that the causality in SEM comes from the researcher's theory and design; model fit alone cannot prove direction, and equivalent models can fit identically while telling opposite causal stories. Fit indices such as CFI, TLI, RMSEA, and SRMR should be judged jointly, alongside residuals, parameter plausibility, and theoretical coherence. Modification indices suggest parameters whose freeing would improve fit, but modifying a model step by step from modification indices is exploration within the same data; it needs theoretical justification and ideally validation in a new sample, or it is simply overfitting.

```mermaid
flowchart TD
    subgraph 測量模型 Measurement model
        E1[題目一 Item 1] --- ETA[潛在焦慮 Latent anxiety]
        E2[題目二 Item 2] --- ETA
        E3[題目三 Item 3] --- ETA
    end
    subgraph 結構模型 Structural model
        ETA --> AVOID[迴避行為 Avoidance]
        ETA --> FUNC[功能受損 Impairment]
        AVOID --> FUNC
    end
```

二階因素與雙因子模型處理更複雜的建構組織：二階模型假設一階因素之間的相關由更高階因素解釋，雙因子模型則讓每題同時負荷於一般因素與組別因素。兩者對總分是否合理、子分數是否提供額外資訊，給出不同答案。選擇時應問：臨床上我要用總分、子分數，還是兩者？模型應服務這個使用目的，而不是追逐最複雜的結構。

Second-order and bifactor models handle more complex construct organisation: a second-order model explains correlations among first-order factors by a higher-order factor, whereas a bifactor model lets each item load on both a general factor and a group factor. They give different answers about whether a total score is justified and whether subscores add information. The choice should begin with the clinical question—will I use the total score, subscores, or both?—and the model should serve that use rather than chase the most complex structure.

### 心智模型五：質性嚴格性是另一套紀律 / Mental Model 5: Qualitative Rigour Is a Different Discipline

質性研究回答意義、經驗與過程的問題，其嚴格性不能用統計顯著或樣本代表性來衡量。Lincoln and Guba (1985) 提出可信度、可轉移性、可靠性與可確認性，分別對應但不等同於量化傳統的內部效度、外部效度、信度與客觀性：可信度靠長期投入、三角驗證與成員檢核等策略支持；可轉移性靠豐富描述讓讀者判斷情境是否相似；可靠性與可確認性靠審計追蹤與反身性記錄，讓分析決定可被追溯。把這些標準機械地當清單，同樣會重蹈 Hill 準則被誤用的覆轍。

Qualitative research answers questions of meaning, experience, and process, and its rigour cannot be measured by statistical significance or sample representativeness. Lincoln and Guba (1985) proposed credibility, transferability, dependability, and confirmability, which parallel but do not equal internal validity, external validity, reliability, and objectivity in the quantitative tradition: credibility is supported by prolonged engagement, triangulation, and member checking; transferability by thick description that lets readers judge contextual similarity; dependability and confirmability by audit trails and reflexive records that make analytic decisions traceable. Applying these standards mechanically as a checklist repeats the misuse of Hill's considerations.

Tracy (2010) 的八項質性品質準則——值得探討的題目、豐富的嚴格性、真誠、可信度、共鳴、顯著貢獻、倫理與有意義的連貫性——進一步把品質放在研究全程，而非只在結果一節。Braun and Clarke (2006) 的主題分析則提供一套可操作的分析紀律：熟悉資料、產生初始編碼、建構主題、檢視主題、定義與命名主題、撰寫報告。後來 Braun and Clarke 強調主題是研究者主動建構的，而非在資料中「浮現」的礦物，編碼者之間的一致性係數也不適合套用於反思性主題分析，因為詮釋差異本身是資源而非誤差。

The eight qualitative quality criteria of Tracy (2010)—worthy topic, rich rigour, sincerity, credibility, resonance, significant contribution, ethics, and meaningful coherence—place quality across the whole study rather than only in the results section. The thematic analysis of Braun and Clarke (2006) provides an operable analytic discipline: familiarising oneself with the data, generating initial codes, constructing themes, reviewing themes, defining and naming themes, and writing the report. Braun and Clarke later stressed that themes are actively constructed by the researcher rather than minerals that emerge from the data, and that intercoder agreement coefficients do not suit reflexive thematic analysis, because interpretive difference is a resource rather than error.

```mermaid
flowchart LR
    A[熟悉資料<br/>Familiarisation] --> B[初始編碼<br/>Initial coding]
    B --> C[建構主題<br/>Constructing themes]
    C --> D[檢視主題<br/>Reviewing themes]
    D --> E[定義與命名<br/>Defining and naming]
    E --> F[撰寫報告<br/>Writing up]
    F -.->|反身性日誌 Reflexive journal| A
```

詮釋現象學分析採取個殊取向，深入少數參與者如何理解其經驗，並承認雙重詮釋：參與者為經驗賦義，研究者再詮釋參與者的賦義。紮根理論則以理論抽樣與持續比較建構關於過程的理論，編碼由開放到軸心再到選擇性，目標是理論而非主題清單。三種方法不可互換：研究問題若問「經驗的質地是甚麼」，IPA 較合適；若問「跨個案的意義模式」，主題分析較合適；若問「一個社會過程如何展開」，紮根理論較合適。方法名稱必須與認識論、抽樣與分析程序一致，否則只是借用標籤。

Interpretative phenomenological analysis takes an idiographic approach, examining in depth how a small number of participants make sense of their experience and acknowledging the double hermeneutic: participants make meaning of experience, and the researcher interprets that meaning-making. Grounded theory builds theory about a process through theoretical sampling and constant comparison, moving from open to axial to selective coding, aiming at theory rather than a list of themes. The three approaches are not interchangeable: IPA suits questions about the texture of experience, thematic analysis suits patterns of meaning across cases, and grounded theory suits how a social process unfolds. The method name must cohere with epistemology, sampling, and analytic procedure, or it is merely a borrowed label.

報告標準如 Tong et al. (2007) 的 COREQ 清單，幫助作者交代訪談者背景、抽樣、資料收集與分析細節，使讀者能判斷研究過程。但清單完成度不等於品質：一篇逐項填滿 COREQ 的報告仍可能分析淺薄，一篇未用清單的研究也可能深刻而嚴格。混合方法研究更要交代整合點——量化與質性結果在何處相遇、如何互相解釋或挑戰——否則只是兩個研究裝訂在一起。收斂設計同時收集兩類資料互相印證，解釋性序列設計先量化後以質性解釋，探索性序列設計先質性後以量化驗證或發展工具。

Reporting standards such as the COREQ checklist of Tong et al. (2007) help authors disclose interviewer background, sampling, data collection, and analytic detail so readers can judge the research process. But checklist completeness is not quality: a report that ticks every COREQ item can still be analytically shallow, and a study without the checklist can be profound and rigorous. Mixed-methods research must additionally specify the point of integration—where quantitative and qualitative findings meet and how they explain or challenge each other—or it is merely two studies bound together. Convergent designs collect both strands simultaneously for corroboration, explanatory sequential designs follow quantitative results with qualitative explanation, and exploratory sequential designs begin qualitatively and then quantify or develop an instrument.

## 三個根本分歧 / Three Fundamental Disagreements

### 根本分歧一：隨機對照試驗是否因果推論的唯一金標準 / Fundamental Disagreement 1: Is the Randomised Trial the Only Gold Standard for Causal Inference?

支持隨機對照試驗至上的一方最強論證是：隨機分配是唯一能在設計層面同時平衡已測與未測混淆的方法，因此因果結論不依賴「所有混淆已被測量」這類不可檢驗的假設。臨床指引與藥物審批倚重隨機試驗，正因為歷史上觀察研究曾多次給出誤導答案。從這個角度看，放寬標準等於邀請研究者用統計調整掩飾設計弱點，最終傷害病人。

The strongest argument for randomised-trial supremacy is that random assignment is the only method that balances measured and unmeasured confounding at the design level, so causal conclusions do not depend on untestable assumptions such as all confounders having been measured. Clinical guidelines and drug approvals rely on randomised trials precisely because observational research has repeatedly produced misleading answers in the past. From this view, relaxing the standard invites researchers to disguise weak designs with statistical adjustment and ultimately harms patients.

反對一方最強論證是：隨機試驗回答的是在嚴格入選標準、標準化治療與短期追蹤下的平均效應，外部效度與長期結果往往有限；某些問題如吸煙的危害、罕見副作用、服務系統改革根本無法或不應隨機化。現代觀察方法——傾向分數、工具變項、斷點回歸、差異中的差異、目標試驗模擬——在假設透明時能提供可信證據。成熟的立場不是選邊，而是按問題的可隨機性、效應異質性與決策需要，組合不同設計的證據，並誠實標示每種設計的假設負擔。

The strongest opposing argument is that randomised trials estimate average effects under strict eligibility criteria, standardised treatment, and short follow-up, so external validity and long-term outcomes are often limited; some questions, such as the harms of smoking, rare side effects, or service-system reform, cannot or should not be randomised. Modern observational methods—propensity scores, instrumental variables, regression discontinuity, difference-in-differences, and target-trial emulation—can provide credible evidence when assumptions are transparent. The mature position is not to pick a side but to combine evidence from different designs according to randomisability, effect heterogeneity, and decision needs, honestly labelling the assumption burden of each design.

### 根本分歧二：頻率學派與貝氏學派的推論邏輯 / Fundamental Disagreement 2: Frequentist and Bayesian Logics of Inference

頻率學派最強的辯護是其錯誤率控制與客觀性：信賴區間與顯著性檢定在重複抽樣下有明確的長期性質，不依賴研究者主觀的先驗，軟件與審稿慣例亦成熟。對監管與臨床試驗而言，預先固定的第一類錯誤率提供了共同的決策語言。批評者指出 p 值常被誤讀為假設為真的機率，但這是教育與報告問題，未必是框架本身的缺陷。

The strongest defence of the frequentist approach is its error-rate control and objectivity: confidence intervals and significance tests have clear long-run properties under repeated sampling, do not depend on the researcher's subjective prior, and are supported by mature software and reviewing conventions. For regulation and clinical trials, a prespecified Type I error rate provides a shared decision language. Critics note that p values are often misread as the probability that a hypothesis is true, but that is a problem of education and reporting, not necessarily of the framework itself.

貝氏一方最強論證是：研究者真正想問的是「給定資料，效應有多大、方向如何」，後驗分佈直接回答這一點，並能整合先驗知識、處理小樣本與複雜層次結構、給出效應落在臨床重要範圍內的機率。其代價是先驗選擇影響結果，必須做敏感度分析並完整報告先驗。兩派在弱先驗、大樣本下結論相近；分歧真正重要之處，是小樣本、序貫監測與需要直接機率陳述的臨床決策。

The strongest Bayesian argument is that researchers really want to ask, given the data, how large the effect is and in which direction; the posterior distribution answers this directly, integrates prior knowledge, handles small samples and complex hierarchical structures, and gives the probability that an effect lies within a clinically important range. The cost is that prior choice influences results, so sensitivity analyses and full prior reporting are mandatory. The two schools agree closely under weak priors and large samples; the disagreement truly matters for small samples, sequential monitoring, and clinical decisions needing direct probability statements.

### 根本分歧三：質性與量化研究的認識論地位 / Fundamental Disagreement 3: The Epistemological Status of Qualitative and Quantitative Research

量化至上論最強版本認為：心理學要成為科學，必須測量、預測與檢驗可否證的假設，質性研究樣本小、詮釋主觀，充其量是產生假設的前科學探索。這個立場提醒我們，動人的訪談引文不能代替效應估計，個案故事也不能推論母體比例。當決策涉及資源分配與治療選擇時，需要的是可比較、可累積的量化證據。

The strongest version of quantitative supremacy holds that psychology, to be a science, must measure, predict, and test falsifiable hypotheses; qualitative research, with small samples and subjective interpretation, is at best pre-scientific exploration for generating hypotheses. This position rightly reminds us that moving interview quotations cannot replace effect estimation and case stories cannot support population proportions. When decisions concern resource allocation and treatment choice, comparable and cumulative quantitative evidence is needed.

質性一方最強回應是：許多臨床現象的本質是意義——病人如何理解其痛苦、治療關係如何被體驗、文化如何塑造求助——這些問題在被量化之前必須先被理解，否則量表測量的只是研究者的預設範疇。質性研究的嚴格性在於透明的詮釋過程、反身性與豐富描述，其貢獻是概念澄清、機制洞察與理論建構。混合方法的興起顯示分歧的出路是問題導向：先問問題屬於哪一類，再選方法，而不是先宣誓效忠某個範式。

The strongest qualitative reply is that the essence of many clinical phenomena is meaning—how patients understand their suffering, how the therapeutic relationship is experienced, how culture shapes help-seeking—and such questions must be understood before they are quantified, or scales merely measure the researcher's preset categories. Qualitative rigour lies in transparent interpretation, reflexivity, and thick description, and its contributions are conceptual clarification, mechanistic insight, and theory building. The rise of mixed methods shows the way out of the dispute is question-driven: ask what kind of question it is, then choose the method, rather than swearing allegiance to a paradigm first.

## 十個深度問題 / Ten Deep Questions

1. 中介分析中總效應 c 顯著但間接效應 a 乘 b 不顯著，應如何解讀？ / In a mediation analysis the total effect c is significant but the indirect effect a times b is not; how should this be interpreted?
2. 如何在香港與新加坡華人樣本中設計跨文化研究並檢驗測量等值性？ / How would you design a cross-cultural study in Hong Kong and Singapore Chinese samples and test measurement equivalence?
3. 如何用傾向分數匹配控制選擇偏誤，其假設與診斷是甚麼？ / How does propensity score matching control selection bias, and what are its assumptions and diagnostics?
4. 複因子變異數分析出現顯著交互作用時，如何做簡單效應分析與視覺化？ / When a factorial ANOVA shows a significant interaction, how should simple effects be analysed and visualised?
5. 如何在香港華人大學生樣本中設計關於心理健康的混合方法研究？ / How would you design a mixed-methods study of mental health in Hong Kong Chinese university students?
6. 探索性與驗證性因素分析的目的、步驟與應用場景有何不同？ / How do exploratory and confirmatory factor analysis differ in purpose, steps, and application?
7. 結構方程模型報告 CFI 等於 0.92、RMSEA 等於 0.08，擬合可接受嗎？ / A structural equation model reports CFI of 0.92 and RMSEA of 0.08; is the fit acceptable?
8. 甚麼是嵌套數據，為甚麼普通迴歸不適合，多層次模型如何處理？ / What are nested data, why is ordinary regression unsuitable, and how does a multilevel model handle them?
9. 如何用主題分析處理訪談資料並保證嚴格性？ / How should interview data be analysed with thematic analysis while ensuring rigour?
10. 中介效應量為 0.15、百分之九十五信賴區間為 0.03 至 0.27，其臨床意涵是甚麼？ / An indirect effect is 0.15 with a 95 percent confidence interval from 0.03 to 0.27; what is its clinical meaning?

## Deep Dive 一：多元迴歸、交互作用與迴歸診斷 / Deep Dive 1: Multiple Regression, Interactions, and Diagnostics

階層迴歸的價值在於讓理論決定變項進入的次序：先放入背景與基線變項，再放入焦點預測變項，最後放入交互作用，每一步以決定係數變化檢驗新增解釋量。但決定係數變化受進入次序影響，先進入的變項會佔有共享變異，因此次序必須有理論理由並預先記錄，不能按顯著性事後排列。報告時應給出每步的效應量與信賴區間，而不只是變化是否顯著；樣本很大時，微不足道的增量也會顯著。

The value of hierarchical regression is that theory decides the order of entry: background and baseline variables first, focal predictors next, interactions last, with the change in R-squared testing added explanation at each step. But the change in R-squared depends on entry order, because earlier variables claim shared variance, so the order needs theoretical justification recorded in advance and must not be rearranged by significance after the fact. Reports should give effect sizes and confidence intervals at each step, not only whether the change is significant; with large samples, trivial increments become significant.

$$
\Delta R^2 = R^2_{\text{full}} - R^2_{\text{reduced}}, \qquad F = \frac{\Delta R^2 / \Delta df}{(1 - R^2_{\text{full}}) / (n - k - 1)}
$$

迴歸診斷檢查模型假設而非裝飾報告。多重共線性使係數標準誤膨脹、估計不穩定，變異膨脹因子是常用指標，但大於十之類門檻並非鐵律，要結合研究目的判斷：若目的是預測，共線性傷害較小；若目的是解釋個別變項，傷害較大。殘差圖檢查線性與同方差性，Cook 距離與槓桿值識別影響個案；發現影響個案時應查證資料錯誤並做敏感度分析，而不是自動刪除不合意的資料點。連續預測變項中心化可使截距與低階效應更易詮釋，但不會改變交互作用本身的檢定。

Regression diagnostics check model assumptions rather than decorating the report. Multicollinearity inflates coefficient standard errors and destabilises estimates; the variance inflation factor is a common index, but thresholds such as ten are not iron laws and must be judged against purpose: collinearity harms prediction less than it harms interpretation of individual variables. Residual plots check linearity and homoscedasticity, while Cook distance and leverage identify influential cases; influential cases call for data checking and sensitivity analysis, not automatic deletion of inconvenient points. Centring continuous predictors makes intercepts and lower-order effects easier to interpret but does not change the interaction test itself.

```mermaid
flowchart TD
    A[擬合迴歸 Fit regression] --> B{殘差圖是否呈系統模式<br/>Systematic residual pattern?}
    B -->|是 Yes| C[考慮非線性或轉換<br/>Consider nonlinearity or transformation]
    B -->|否 No| D{影響個案是否改變結論<br/>Do influential cases change conclusions?}
    D -->|是 Yes| E[查證資料並做敏感度分析<br/>Verify data and run sensitivity analysis]
    D -->|否 No| F[報告效應量與區間<br/>Report effects with intervals]
    C --> A
    E --> F
```

## Deep Dive 二：傾向分數與觀察研究的設計思維 / Deep Dive 2: Propensity Scores and Design Thinking in Observational Research

Rosenbaum and Rubin (1983) 證明，在給定已測共變項下處理分配可忽略的假設成立時，平衡傾向分數等同於平衡全部共變項的分佈。傾向分數方法是把高維混淆壓縮為單一分數，再以匹配、分層、加權或迴歸調整使處理組與對照組在已測變項上可比。它的真正價值是設計思維：在看結果之前先建構可比的組別並檢查平衡，模仿隨機試驗的設計階段，避免用結果變項反向挑選模型。

Rosenbaum and Rubin (1983) showed that, when treatment assignment is ignorable given measured covariates, balancing the propensity score balances the distribution of all those covariates. Propensity score methods compress high-dimensional confounding into a single score, then use matching, stratification, weighting, or regression adjustment to make treated and comparison groups comparable on measured variables. Their real value is design thinking: constructing comparable groups and checking balance before looking at outcomes, mimicking the design stage of a randomised trial and avoiding model selection driven by the outcome.

$$
e(X) = P(T = 1 \mid X), \qquad \text{SMD} = \frac{\bar{X}_1 - \bar{X}_0}{\sqrt{(s_1^2 + s_0^2)/2}}
$$

實務步驟包括：按因果圖選處理前共變項而非機械地放入所有變項；估計傾向分數並檢查兩組重疊範圍，重疊不足表示有些個案幾乎必然接受或不接受處理，比較本身缺乏基礎；匹配或加權後以標準化平均差檢查平衡，小於零點一常被視為良好但仍應看完整分佈；最後在平衡樣本中估計效應並正確計算標準誤。最重要限制是：傾向分數只能平衡已測混淆，對未測混淆無能為力，因此敏感度分析與負對照結果等輔助證據不可省略。

Practical steps include selecting pre-treatment covariates from a causal graph rather than mechanically entering everything; estimating propensity scores and checking overlap, since poor overlap means some cases almost certainly do or do not receive treatment and comparison lacks a basis; checking balance after matching or weighting with standardised mean differences, where below 0.1 is often taken as good but full distributions should still be inspected; and finally estimating the effect in the balanced sample with correct standard errors. The crucial limitation is that propensity scores balance only measured confounding and are powerless against unmeasured confounding, so sensitivity analyses and auxiliary evidence such as negative-control outcomes are indispensable.

## Deep Dive 三：多層次模型與嵌套結構 / Deep Dive 3: Multilevel Models and Nested Structure

臨床資料天然嵌套：病人屬於治療師，學生屬於班級，重複測量屬於個人。同一群集內的觀察彼此相關，違反普通迴歸獨立性假設，後果是標準誤被低估、第一類錯誤膨脹，群集層次變項的效應尤其容易假陽性。組內相關係數表示總變異中群集層次所佔比例；即使比例看似不大，只要群集規模大，設計效應便可觀，因此不應以某個固定門檻決定是否需要多層次模型，而應由資料結構本身決定。

Clinical data are naturally nested: patients within therapists, students within classes, repeated measures within persons. Observations in the same cluster are correlated, violating the independence assumption of ordinary regression; standard errors are then underestimated and Type I error inflates, with cluster-level effects especially prone to false positives. The intraclass correlation is the share of total variance at the cluster level; even when this share looks small, a large cluster size makes the design effect substantial, so the need for a multilevel model should follow from the data structure itself rather than a fixed threshold.

$$
Y_{ij} = \gamma_{00} + \gamma_{10}X_{ij} + u_{0j} + u_{1j}X_{ij} + e_{ij}, \qquad \text{ICC} = \frac{\tau_{00}}{\tau_{00} + \sigma^2}
$$

上式同時含隨機截距與隨機斜率：各群集平均水準不同，群集內效應強度也不同。跨層次交互作用檢驗群集特徵是否調節個體層次效應，例如治療師經驗是否改變治療劑量與結果的關係。中心化選擇決定係數含義：群集平均中心化分離組內與組間效應，總平均中心化則保留混合詮釋，必須按研究問題選擇並說明。Raudenbush and Bryk (2002) 的層次線性模型框架至今仍是理解這類模型的標準參照；軟件方面，R 的 lme4、SPSS 的 MIXED 與 Mplus 各有適用範圍，但軟件不能代替對隨機效應結構的理論判斷。

The equation above contains both a random intercept and a random slope: cluster means differ, and within-cluster effect strengths differ too. Cross-level interactions test whether cluster characteristics moderate individual-level effects, for example whether therapist experience changes the relation between treatment dose and outcome. Centring choices determine coefficient meaning: cluster-mean centring separates within- and between-cluster effects, whereas grand-mean centring retains a blended interpretation; the choice must follow the research question and be stated. The hierarchical linear models framework of Raudenbush and Bryk (2002) remains a standard reference for such models; software options such as lme4 in R, MIXED in SPSS, and Mplus each have their range, but software cannot replace theoretical judgement about the random-effects structure.

```mermaid
flowchart TD
    subgraph 第二層 Level 2
        T1[治療師甲 Therapist A]
        T2[治療師乙 Therapist B]
        T3[治療師丙 Therapist C]
    end
    T1 --> P1[病人 Patients]
    T1 --> P2[重複測量 Repeated measures]
    T2 --> P3[病人 Patients]
    T3 --> P4[病人 Patients]
    P2 --> R1[隨機截距 Random intercept]
    P2 --> R2[隨機斜率 Random slope]
```

## Deep Dive 四：模型擬合的判讀與過度擬合 / Deep Dive 4: Reading Model Fit and Avoiding Overfitting

Hu and Bentler (1999) 的模擬研究提出組合準則，例如 CFI 接近零點九五、RMSEA 接近零點零六、SRMR 接近零點零八，作為可接受擬合的參考。這些數字源自特定模擬條件，不是自然定律；模型大小、負荷強度、樣本量與資料分佈都會改變指數行為。把門檻當考試及格線，會同時犯兩種錯誤：拒絕實質上合理但略低於門檻的模型，以及接受擬合漂亮但理論空洞、參數不合理的模型。

The simulation work of Hu and Bentler (1999) proposed combination rules—CFI near 0.95, RMSEA near 0.06, SRMR near 0.08—as reference points for acceptable fit. These numbers come from specific simulation conditions and are not laws of nature; model size, loading strength, sample size, and data distribution all change index behaviour. Treating thresholds as exam pass marks commits two errors at once: rejecting substantively reasonable models that fall slightly short, and accepting models with beautiful fit but hollow theory and implausible parameters.

判讀擬合應是一個證據組合：整體指數、標準化殘差的模式、參數估計是否合理如負荷方向與變異為正、等價模型是否存在、以及模型在新樣本的表現。卡方檢定檢驗模型與資料完全一致的嚴格假設，大樣本下幾乎必然顯著，報告它仍有資訊價值，但不能單獨決定取捨。預註冊分析計劃與保留驗證樣本，是對抗過度擬合最實際的制度工具。

Reading fit should combine evidence: overall indices, the pattern of standardised residuals, whether parameter estimates are plausible in sign and variance, whether equivalent models exist, and how the model performs in a new sample. The chi-square test examines exact fit and is almost inevitably significant in large samples; reporting it remains informative, but it cannot alone decide acceptance. Preregistered analysis plans and held-out validation samples are the most practical institutional tools against overfitting.

## Deep Dive 五：開放科學與研究誠信 / Deep Dive 5: Open Science and Research Integrity

可重複性危機揭示，顯著結果的出版偏誤、彈性分析與事後假設化會系統地膨脹文獻中的效應。預註冊在看結果前記錄假設、抽樣與分析計劃，把驗證性分析與探索性分析分開；註冊報告更進一步在結果出來前按設計品質決定刊登。開放資料、開放程式碼與完整報告所有測量與條件，使他人能檢查與重用。這些做法不是官僚負擔，而是讓證據強度可被校準的基礎設施。

The reproducibility crisis showed that publication bias toward significant results, flexible analysis, and hypothesizing after results are known systematically inflate effects in the literature. Preregistration records hypotheses, sampling, and analysis plans before results are seen, separating confirmatory from exploratory analysis; registered reports go further by deciding publication on design quality before results exist. Open data, open code, and complete reporting of all measures and conditions let others check and reuse the work. These practices are not bureaucratic burdens but infrastructure that lets evidential strength be calibrated.

```mermaid
flowchart LR
    A[研究問題<br/>Research question] --> B[預註冊設計與分析<br/>Preregister design and analysis]
    B --> C[收集資料<br/>Collect data]
    C --> D[按計劃驗證性分析<br/>Confirmatory analysis as planned]
    D --> E[標示探索性分析<br/>Label exploratory analysis]
    E --> F[開放資料與程式碼<br/>Open data and code]
```

臨床研究還面對特殊倫理：脆弱參與者、治療關係中的權力不對等、敏感資料的保密。開放科學必須與保密義務平衡，去識別化、受控存取與知情同意範圍都要事先設計。誠信光譜不是由低到高的道德排名，而是不同研究在透明度與保護參與者之間作出的可辯護取捨；關鍵是取捨被明說並有理由。

Clinical research faces additional ethics: vulnerable participants, power asymmetry in therapeutic relationships, and confidentiality of sensitive data. Open science must be balanced against confidentiality duties, with de-identification, controlled access, and the scope of informed consent designed in advance. The integrity spectrum is not a moral ranking from low to high but a set of defensible trade-offs between transparency and participant protection; what matters is that trade-offs are stated explicitly and justified.

## 深度問題詳解 / Worked Solutions to the Deep Questions

### 詳解 1：總效應顯著但間接效應不顯著 / Solution 1: Significant Total Effect, Non-significant Indirect Effect

這個結果表示處理與結果之間存在整體關聯，但經由所測中介變項傳遞的那一部分未能被精確估計或確實接近零。可能原因包括：a 路徑或 b 路徑其中一條弱或不穩定；中介測量誤差大，衰減了 b 路徑；時間點測量不當，中介改變尚未傳到結果；樣本量對間接效應的檢定力不足，因為乘積的抽樣分佈偏斜且效應通常小於總效應；或者真正的機制經由其他未測中介傳遞。解讀時應報告間接效應的點估計與拔靴信賴區間，並說「證據未能支持經由此中介的傳遞」，而不是宣稱「沒有中介」。

This result means an overall association between treatment and outcome exists, but the portion transmitted through the measured mediator is either imprecisely estimated or genuinely near zero. Possible reasons include a weak or unstable a or b path; large measurement error in the mediator attenuating the b path; poorly timed measurement so mediator change has not yet reached the outcome; insufficient power for the indirect effect, whose product distribution is skewed and typically smaller than the total effect; or a true mechanism running through other unmeasured mediators. Interpretation should report the point estimate and bootstrap confidence interval for the indirect effect and state that evidence does not support transmission through this mediator, rather than declaring that there is no mediation.

還要注意相反情形同樣可能：間接效應顯著而總效應不顯著，例如直接與間接效應方向相反互相抵銷。這正是 Baron and Kenny (1986) 要求總效應先顯著的步驟法已被放棄的原因。現代報告應同時給出 a、b、c 與 c 直接效應的估計和區間，說明時間順序與混淆控制，並討論替代中介與測量品質，讓結論停留在證據支持的範圍內。

Note that the reverse pattern is also possible: a significant indirect effect with a non-significant total effect, for example when direct and indirect effects run in opposite directions and cancel. This is exactly why the causal-steps requirement of Baron and Kenny (1986) that the total effect be significant first has been abandoned. Modern reporting gives estimates and intervals for the a, b, c, and direct paths together, states temporal ordering and confounding control, and discusses alternative mediators and measurement quality, keeping conclusions within what the evidence supports.

### 詳解 2：香港與新加坡華人樣本的測量等值設計 / Solution 2: Measurement Equivalence Design for Hong Kong and Singapore Chinese Samples

設計先由建構定義開始：確認所測建構在兩地是否有相同概念邊界，透過文獻、專家諮詢與認知訪談檢查題目含義。翻譯採委員會式程序而非單人直譯，兩地各做試測並記錄受訪者如何理解關鍵詞彙。抽樣要交代兩地樣本的可比性，年齡、教育與臨床狀態的差異若不處理，會與文化差異混淆。分析預先註冊不變性檢驗次序與判定準則，避免事後挑選有利層次。

Design begins with construct definition: establish whether the construct has the same conceptual boundaries in both places, checking item meanings through literature, expert consultation, and cognitive interviewing. Translation should follow a committee procedure rather than single-translator rendering, with piloting in both places recording how respondents understand key terms. Sampling must address comparability, since differences in age, education, and clinical status will otherwise be confounded with cultural difference. The invariance testing sequence and decision criteria should be preregistered to avoid selecting a favourable level after the fact.

分析上依次檢驗形態、度量與純量不變性；若純量不成立，定位造成不等值的截距，評估部分純量不變性是否仍支持潛在平均比較，並把不等值題目作實質詮釋，例如某題在新加坡涉及不同的求助規範。若連度量不變性也不成立，則連路徑比較都要謹慎，結論應退回建構組織差異的描述。最終報告要區分三層結論：建構結構是否相同、關係是否相同、平均水準是否相同，三者證據要求逐層提高。

Analytically, test configural, metric, and scalar invariance in sequence; if scalar invariance fails, locate the non-invariant intercepts, assess whether partial scalar invariance still supports latent mean comparison, and interpret non-invariant items substantively—for example, an item invoking different help-seeking norms in Singapore. If even metric invariance fails, path comparisons themselves need caution and conclusions should retreat to describing differences in construct organisation. The final report should separate three layers of conclusion—whether structure is the same, whether relations are the same, and whether mean levels are the same—whose evidential demands rise step by step.

### 詳解 3：傾向分數匹配的步驟與限制 / Solution 3: Steps and Limits of Propensity Score Matching

先按因果圖選取處理前混淆變項，排除中介與對撞變項；以邏輯迴歸或機器學習估計每名個案接受處理的機率，即傾向分數；檢查兩組分數重疊，必要時限制分析於共同支持範圍並說明目標母體隨之改變；以最近鄰匹配並設定卡尺、或以逆機率加權建構平衡樣本；以標準化平均差與分佈圖檢查平衡；最後在匹配或加權樣本中估計處理效應，標準誤要反映匹配或加權的不確定性。

First select pre-treatment confounders from a causal graph, excluding mediators and colliders; estimate each case's probability of receiving treatment—the propensity score—by logistic regression or machine learning; check overlap between groups and, if necessary, restrict analysis to the region of common support while stating that the target population changes accordingly; build a balanced sample by nearest-neighbour matching with a caliper or by inverse probability weighting; check balance with standardised mean differences and distributional plots; and finally estimate the treatment effect in the matched or weighted sample with standard errors reflecting matching or weighting uncertainty.

匹配控制的是已測選擇偏誤，不是選擇偏誤本身。未測混淆、共變項測量誤差與模型設定錯誤都能使結論失效，因此應做敏感度分析，估計未測混淆要多強才能推翻結論。報告還應交代匹配丟棄了多少個案，因為丟棄改變了效應所指的母體；若丟棄嚴重，加權或目標試驗模擬可能更合適。傾向分數是設計工具，不是把觀察研究變成隨機試驗的魔法。

Matching controls measured selection bias, not selection bias itself. Unmeasured confounding, covariate measurement error, and model misspecification can each invalidate conclusions, so sensitivity analysis should estimate how strong unmeasured confounding would need to be to overturn the result. Reports should also state how many cases matching discarded, because discarding changes the population the effect refers to; if discarding is severe, weighting or target-trial emulation may suit better. The propensity score is a design tool, not magic that turns an observational study into a randomised trial.

### 詳解 4：交互作用的簡單效應分析 / Solution 4: Simple Effects Analysis for an Interaction

複因子變異數分析的交互作用顯著，表示一個因子的效應取決於另一因子的水準，此時主效應的邊際平均可能誤導。簡單效應分析固定調節因子的每個水準，分別檢驗焦點因子的效應，並以適當的多重比較校正控制錯誤率。報告應給出各細格平均、標準差、樣本量、簡單效應的效應量與信賴區間，而不只是顯著與否；若交互作用是交叉型，方向在不同水準相反，更不能只報主效應。

A significant interaction in factorial ANOVA means the effect of one factor depends on the level of another, so marginal main effects can mislead. Simple effects analysis fixes each level of the moderating factor and tests the focal factor's effect separately, with suitable multiple-comparison correction. Reports should give cell means, standard deviations, sample sizes, and effect sizes with confidence intervals for the simple effects, not significance alone; if the interaction is disordinal, with directions reversing across levels, reporting main effects only is especially indefensible.

視覺化以交互作用圖呈現細格平均與誤差棒，橫軸為焦點因子、線條區分調節因子水準，並在圖注說明誤差棒代表甚麼。若調節變項本是連續的，不應為了套用變異數分析而二分化，應改用迴歸交互作用與簡單斜率或 Johnson–Neyman 區間。分析前還要檢查變異數同質性與殘差常態性，必要時用穩健方法或轉換，並預先決定跟進比較以免資料驅動的挑選。

Visualisation uses an interaction plot of cell means with error bars, the focal factor on the horizontal axis and lines distinguishing moderator levels, with the caption stating what the error bars represent. If the moderator is inherently continuous, it should not be dichotomised to fit ANOVA; regression interaction with simple slopes or a Johnson–Neyman region is appropriate instead. Homogeneity of variance and residual normality should be checked beforehand, with robust methods or transformation if needed, and follow-up comparisons decided in advance to avoid data-driven selection.

### 詳解 5：香港大學生心理健康的混合方法設計 / Solution 5: Mixed-Methods Design for Hong Kong Student Mental Health

一個可辯護的設計是解釋性序列設計：先以問卷調查香港華人大學生心理健康、求助態度與服務使用，量表先檢驗因素結構與性別、年級間的測量不變性；再按量化結果分層抽樣訪談對象，特別包括分數高但未求助、與曾求助經驗兩極的學生，以主題分析或 IPA 理解污名、家庭期望與服務可近性如何塑造求助決定。整合點在抽樣與詮釋兩處：量化結果決定訪談誰，質性結果解釋量化關聯背後的機制與例外。

A defensible design is explanatory sequential: first survey Hong Kong Chinese university students on mental health, help-seeking attitudes, and service use, checking factor structure and measurement invariance across gender and year of study; then sample interviewees stratified by quantitative results, deliberately including students with high distress who have not sought help and those with contrasting help-seeking experiences, using thematic analysis or IPA to understand how stigma, family expectations, and service accessibility shape help-seeking decisions. Integration occurs at sampling and interpretation: quantitative results decide whom to interview, and qualitative results explain mechanisms and exceptions behind quantitative associations.

倫理與可行性要一併設計：問卷涉及自傷意念時須有風險轉介程序，訪談保密範圍與其限制要事先說明，招募避免由任課教師施壓。報告時以聯合展示表並列量化發現、質性主題與整合推論，明確標示兩類證據一致、互補或矛盾之處。矛盾不是失敗，往往揭示量表範疇與學生生活經驗之間的落差，正是混合方法最有價值的產出。

Ethics and feasibility must be designed alongside: questionnaires touching on self-harm ideation need a risk-referral procedure, interview confidentiality and its limits must be explained in advance, and recruitment must avoid pressure from course instructors. Reporting should use a joint display aligning quantitative findings, qualitative themes, and integrated inferences, marking where the strands agree, complement, or contradict. Contradiction is not failure; it often reveals the gap between scale categories and students' lived experience, which is among the most valuable outputs of mixed methods.

### 詳解 6：探索性與驗證性因素分析的比較 / Solution 6: Comparing Exploratory and Confirmatory Factor Analysis

探索性因素分析用於結構未明時：所有題目可負荷於所有因素，研究者以抽取方法、因素數目準則與旋轉尋找可詮釋的組織，產出是假設。驗證性因素分析用於理論已指定結構時：負荷模式被預先固定或約束，模型以整體擬合與參數估計接受檢驗，產出是對測量理論的評估。兩者樣本要求都取決於負荷強度、題目數與因素數，固定人數門檻並不可靠；負荷弱、因素多時需要更大樣本。

Exploratory factor analysis is used when structure is unclear: all items may load on all factors, and the researcher searches for interpretable organisation through extraction method, factor-retention criteria, and rotation; the output is a hypothesis. Confirmatory factor analysis is used when theory already specifies structure: the loading pattern is fixed or constrained in advance, and the model is evaluated by overall fit and parameter estimates; the output is an assessment of measurement theory. Sample requirements for both depend on loading strength, number of items, and number of factors, so fixed headcount rules are unreliable; weak loadings and many factors demand larger samples.

典型流程是新量表先探索、後在獨立樣本驗證，或既有量表在新文化直接驗證並檢驗不變性。用同一樣本探索後再驗證同一結構，擬合會被高估，因為模型已適應該樣本的偶然特徵。報告探索性分析要交代抽取、保留與旋轉決策及理由；報告驗證性分析要交代模型圖、識別方式、估計方法、擬合指數、標準化負荷與殘差問題。兩者都是測量理論的工具，不是把題目分組的自動機器。

The typical workflow explores a new scale first and confirms it in an independent sample, or confirms an existing scale directly in a new culture with invariance testing. Confirming a structure in the same sample that produced it overstates fit, because the model has adapted to that sample's chance features. Exploratory reports should state extraction, retention, and rotation decisions with reasons; confirmatory reports should state the model diagram, identification, estimator, fit indices, standardised loadings, and residual problems. Both are tools of measurement theory, not automatic machines for grouping items.

### 詳解 7：CFI 0.92 與 RMSEA 0.08 的擬合判讀 / Solution 7: Reading CFI 0.92 and RMSEA 0.08

按 Hu and Bentler (1999) 的組合準則，CFI 0.92 低於接近 0.95 的參考、RMSEA 0.08 高於接近 0.06 的參考，屬邊緣至不理想，不能簡單宣稱擬合良好。但也不能只憑兩個數字判死刑：要看 SRMR、RMSEA 的信賴區間、標準化殘差集中在哪些題目、參數是否合理、模型複雜度與樣本量。RMSEA 在自由度小的模型中行為不穩定，CFI 則受題目相關強度影響。正確結論是擬合證據不足，需要診斷而非裝飾。

Against the combination rules of Hu and Bentler (1999), CFI of 0.92 falls short of the near-0.95 reference and RMSEA of 0.08 exceeds the near-0.06 reference, which is marginal to poor and cannot simply be declared good fit. But two numbers alone should not execute the model either: examine SRMR, the confidence interval for RMSEA, where standardised residuals concentrate, whether parameters are plausible, and the model's complexity and sample size. RMSEA behaves unstably in models with few degrees of freedom, and CFI is influenced by item correlation strength. The correct conclusion is that fit evidence is insufficient and diagnosis, not decoration, is needed.

診斷步驟包括檢查負荷弱或交叉負荷的題目、理論上可辯護的誤差相關、以及是否存在被忽略的因素；任何修正都要有實質理由並在新樣本驗證。若修正只是逐項跟隨修正指數，擬合改善可能只是過度擬合。報告應誠實寫出初始擬合、修正理由與修正後擬合，讓讀者判斷證據強度。邊緣擬合的模型仍可提供有用資訊，前提是結論強度與擬合證據相稱。

Diagnosis includes checking items with weak or cross-loadings, theoretically defensible error correlations, and possibly omitted factors; any modification needs substantive justification and validation in a new sample. If modifications merely follow modification indices one by one, improved fit may be overfitting. Reports should state initial fit, modification reasons, and final fit honestly so readers can judge evidential strength. A marginally fitting model can still be informative, provided conclusion strength matches fit evidence.

### 詳解 8：嵌套數據與多層次模型 / Solution 8: Nested Data and Multilevel Models

嵌套數據指觀察單位從屬於更高層單位，如病人屬於治療師、學生屬於學校、測量時點屬於個人。同一群集的觀察共享群集特徵而相關，普通迴歸假設觀察獨立，會低估標準誤並膨脹第一類錯誤，特別是群集層次預測變項的檢定。把群集平均聚合分析又丟失個體變異且可能犯生態謬誤，把群集當固定效應啞變項則無法推廣到新群集且在群集多時耗費自由度。

Nested data means observation units belong to higher-level units, such as patients within therapists, students within schools, and measurement occasions within persons. Observations in the same cluster share cluster features and are correlated; ordinary regression assumes independence, underestimating standard errors and inflating Type I error, especially for cluster-level predictors. Aggregating to cluster means discards individual variation and risks the ecological fallacy, while cluster dummy fixed effects cannot generalise to new clusters and consume degrees of freedom when clusters are many.

多層次模型把變異分解為層次內與層次間，隨機截距容許群集平均不同，隨機斜率容許效應在群集間不同，跨層次交互檢驗群集特徵的調節。分析先估計空模型與組內相關，再按理論加入個體與群集預測變項，報告各層變異解釋與隨機效應變異。群集數目太少時隨機效應估計不穩，應考慮固定效應或貝氏部分匯聚並誠實交代限制。模型選擇由資料生成結構決定，不是由組內相關是否超過某門檻決定。

Multilevel models decompose variance within and between levels: random intercepts allow cluster means to differ, random slopes allow effects to differ across clusters, and cross-level interactions test moderation by cluster features. Analysis begins with a null model and the intraclass correlation, then adds individual and cluster predictors by theory, reporting variance explained at each level and random-effect variances. With too few clusters, random-effect estimates are unstable; fixed effects or Bayesian partial pooling should be considered and limitations stated honestly. Model choice follows the data-generating structure, not whether the intraclass correlation crosses some threshold.

### 詳解 9：主題分析的實施與嚴格性 / Solution 9: Conducting Thematic Analysis Rigorously

按 Braun and Clarke (2006) 的程序，先反覆閱讀逐字稿並記錄初步想法，再系統編碼與研究問題相關的意義單位，繼而把編碼組織為候選主題，檢視主題是否既與編碼摘錄吻合又與整體資料集吻合，然後定義每個主題的核心概念與邊界並命名，最後撰寫結合摘錄與詮釋的報告。主題不是題目範疇的同義詞：把訪談問題逐條當主題，只是摘要而非分析；主題應跨越問題捕捉意義模式。

Following the procedure of Braun and Clarke (2006), read transcripts repeatedly and note initial ideas, code meaning units relevant to the research question systematically, organise codes into candidate themes, review themes against both coded extracts and the whole data set, define each theme's central concept and boundaries and name it, and finally write a report combining extracts with interpretation. Themes are not synonyms for topic categories: turning each interview question into a theme is summary rather than analysis; a theme should capture a pattern of meaning across questions.

嚴格性來自透明與反身性：記錄編碼決定與主題演變的審計追蹤，寫反身性日誌檢視研究者立場如何影響詮釋，尋找反例並修訂主題，報告抽樣邏輯與資料充分性而非機械宣稱飽和。反思性主題分析不以編碼者一致性為品質指標，團隊討論的價值在於豐富詮釋而非消除差異。報告標準如 COREQ 可輔助交代過程，但品質最終由分析深度與證據鏈決定。

Rigour comes from transparency and reflexivity: keep an audit trail of coding decisions and theme development, write a reflexive journal examining how the researcher's position shapes interpretation, search for disconfirming cases and revise themes, and report sampling logic and data sufficiency rather than mechanically claiming saturation. Reflexive thematic analysis does not use intercoder agreement as a quality index; team discussion enriches interpretation rather than eliminating difference. Reporting standards such as COREQ can help disclose process, but quality ultimately rests on analytic depth and the chain of evidence.

### 詳解 10：間接效應 0.15 的臨床意涵 / Solution 10: Clinical Meaning of an Indirect Effect of 0.15

先問量尺：0.15 是未標準化係數還是標準化效應？若結果是抑鬱量表分數，經由中介傳遞的平均改變為 0.15 分，在多數量表上微不足道；若結果是二元緩解的機率差或標準化效應，含義完全不同。信賴區間 0.03 至 0.27 不含零，支持間接效應方向為正，但區間寬度顯示精確度有限，真實值可能接近微小也可能較可觀。臨床意涵要對照最小臨床重要差異、總效應大小與中介佔比，並考慮改變中介所需的成本與可行性。

First ask about the scale: is 0.15 an unstandardised coefficient or a standardised effect? If the outcome is a depression scale score, an average transmitted change of 0.15 points is trivial on most scales; if the outcome is a probability difference for remission or a standardised effect, the meaning differs entirely. The interval from 0.03 to 0.27 excludes zero and supports a positive direction, but its width shows limited precision: the true value may be near-trivial or more substantial. Clinical meaning must be judged against the minimal clinically important difference, the size of the total effect and proportion mediated, and the cost and feasibility of changing the mediator.

還要檢查因果假設是否支撐臨床行動：中介是否在時間上先於結果、是否存在中介與結果的未測混淆、直接操縱中介是否會產生同樣改變。觀察到的中介關聯不保證介入中介有效，這需要實驗性中介設計或敏感度分析支持。負責任的結論句式是：在所述假設下，證據與經由此機制傳遞的小至中等效應一致，其臨床價值取決於量尺意義與可改變性，而不是一句「中介效應顯著，具有臨床意義」。

Also check whether causal assumptions support clinical action: does the mediator precede the outcome in time, is there unmeasured mediator–outcome confounding, and would directly manipulating the mediator produce the same change? An observed mediational association does not guarantee that intervening on the mediator works; experimental mediation designs or sensitivity analyses are needed. A responsible conclusion reads: under the stated assumptions, evidence is consistent with a small-to-moderate effect transmitted through this mechanism, whose clinical value depends on scale meaning and modifiability—rather than a bare claim that the indirect effect is significant and clinically meaningful.

## 總結：為論文選擇方法的次序 / Conclusion: An Order for Choosing Methods for a Dissertation

選擇方法的次序應是：先寫研究問題與估計目標，再畫因果或概念結構，繼而確認測量模型與等值性要求，然後按資料嵌套與時間結構選估計方法，最後才談軟件與報告標準。臨床心理學論文的常見失敗不是技術不夠先進，而是問題、設計、測量與分析彼此錯位：用橫斷面資料宣稱機制，用未驗證等值性的量表比較文化，用忽略嵌套的迴歸檢驗治療師效應，或用主題清單冒充質性分析。本章的五個心智模型正是逐一堵住這些錯位。

The order for choosing methods should be: write the research question and estimand first, draw the causal or conceptual structure next, confirm the measurement model and equivalence requirements, then select estimation according to nesting and temporal structure, and only finally discuss software and reporting standards. Common dissertation failures in clinical psychology are not insufficient technical sophistication but misalignment among question, design, measurement, and analysis: claiming mechanisms from cross-sectional data, comparing cultures with scales of unverified equivalence, testing therapist effects with regression that ignores nesting, or passing off a topic list as qualitative analysis. The five mental models of this chapter block these misalignments one by one.

終極判準是可辯護性：你能否向一位持懷疑態度的審稿人，逐項說明每個假設為何合理、違反時結論如何改變、以及你做了甚麼檢查。能做到這一點，簡單模型勝過複雜模型；做不到，複雜模型只是把弱點藏得更深。統計 II 的畢業標準不是會跑多少程序，而是能為自己的推論邊界負責。

The ultimate criterion is defensibility: can you explain to a sceptical reviewer, item by item, why each assumption is reasonable, how conclusions would change if it were violated, and what checks you performed? If you can, a simple model beats a complex one; if you cannot, a complex model merely hides weaknesses deeper. The graduation standard of Statistics II is not how many procedures you can run, but whether you can take responsibility for the boundaries of your inference.

## 參考文獻 / References

- Baron, R. M., & Kenny, D. A. (1986). The moderator–mediator variable distinction in social psychological research: Conceptual, strategic, and statistical considerations. *Journal of Personality and Social Psychology, 51*(6), 1173–1182.
- Braun, V., & Clarke, V. (2006). Using thematic analysis in psychology. *Qualitative Research in Psychology, 3*(2), 77–101.
- Brown, T. A. (2015). *Confirmatory factor analysis for applied research* (2nd ed.). Guilford Press.
- Chen, F. F. (2008). What happens if we compare chopsticks with forks? The impact of making inappropriate comparisons in cross-cultural research. *Journal of Personality and Social Psychology, 95*(5), 1005–1018.
- Cheung, G. W., & Rensvold, R. B. (2002). Evaluating goodness-of-fit indexes for testing measurement invariance. *Structural Equation Modeling, 9*(2), 233–255.
- Fabrigar, L. R., & Wegener, D. T. (2012). *Exploratory factor analysis*. Oxford University Press.
- Hayes, A. F. (2018). *Introduction to mediation, moderation, and conditional process analysis: A regression-based approach* (2nd ed.). Guilford Press.
- Hill, A. B. (1965). The environment and disease: Association or causation? *Proceedings of the Royal Society of Medicine, 58*(5), 295–300.
- Hu, L., & Bentler, P. M. (1999). Cutoff criteria for fit indexes in covariance structure analysis: Conventional criteria versus new alternatives. *Structural Equation Modeling, 6*(1), 1–55.
- Kline, R. B. (2016). *Principles and practice of structural equation modeling* (4th ed.). Guilford Press.
- Lincoln, Y. S., & Guba, E. G. (1985). *Naturalistic inquiry*. Sage.
- Pearl, J. (2009). *Causality: Models, reasoning, and inference* (2nd ed.). Cambridge University Press.
- Preacher, K. J., & Hayes, A. F. (2008). Asymptotic and resampling strategies for assessing and comparing indirect effects in multiple mediator models. *Behavior Research Methods, 40*(3), 879–891.
- Raudenbush, S. W., & Bryk, A. S. (2002). *Hierarchical linear models: Applications and data analysis methods* (2nd ed.). Sage.
- Rosenbaum, P. R., & Rubin, D. B. (1983). The central role of the propensity score in observational studies for causal effects. *Biometrika, 70*(1), 41–55.
- Rubin, D. B. (1974). Estimating causal effects of treatments in randomized and nonrandomized studies. *Journal of Educational Psychology, 66*(5), 688–701.
- Tong, A., Sainsbury, P., & Craig, J. (2007). Consolidated criteria for reporting qualitative research (COREQ): A 32-item checklist for interviews and focus groups. *International Journal for Quality in Health Care, 19*(6), 349–357.
- Tracy, S. J. (2010). Qualitative quality: Eight big-tent criteria for excellent qualitative research. *Qualitative Inquiry, 16*(10), 837–851.
- Vandenberg, R. J., & Lance, C. E. (2000). A review and synthesis of the measurement invariance literature: Suggestions, practices, and recommendations for organizational research. *Organizational Research Methods, 3*(1), 4–70.
