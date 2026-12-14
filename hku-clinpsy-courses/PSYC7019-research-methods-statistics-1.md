# PSYC7019 — Research Methods and Statistics I

## 研究方法與統計學 I：由問題到可信證據

本章是臨床心理學研究訓練的基礎，目標不是背誦檢定名稱，而是學會把臨床問題轉化為可檢驗的研究問題，再判斷證據究竟支持甚麼結論。一個好的設計要在資料收集前已決定研究對象、操縱或暴露、比較條件、結果測量、分析方法和推論邊界；統計分析只能處理已收集資料中的不確定性，不能挽救含糊的問題、偏差的抽樣或無效的測量。因此，研究方法與統計學必須一起學習，前者決定證據的來源與可信程度，後者量化隨機變異和估計精確度。

This chapter provides a foundation for research training in clinical psychology. Its aim is not to memorise the names of tests, but to learn how to turn a clinical problem into a testable research question and then judge what conclusion the evidence actually supports. A good design decides, before data collection, the population, manipulation or exposure, comparison condition, outcome measurement, analysis, and limits of inference; statistical analysis can only handle uncertainty in data already collected and cannot rescue a vague question, biased sampling, or invalid measurement. Research methods and statistics must therefore be learned together: the former determine the source and credibility of evidence, whereas the latter quantify random variation and estimation precision.

臨床研究常同時面對因果、測量和應用三種問題：某治療是否導致症狀改善，量表分數是否真正代表焦慮，以及結果能否用於香港的服務使用者。這三個問題分別涉及內部效度、建構效度和外部效度，不能用單一顯著性檢定一次回答。研究者須先說明估計目標，即希望估計的總體、對比、結果和時間範圍，再選擇能辨識該目標的設計與模型；若目標不清，即使樣本很大、p 值很小，結論仍可能答非所問。

Clinical research commonly faces causal, measurement, and application questions at the same time: whether a treatment causes symptom improvement, whether a scale score truly represents anxiety, and whether findings can be applied to service users in Hong Kong. These questions concern internal validity, construct validity, and external validity respectively, and no single significance test can answer all three at once. Researchers should first state the estimand—the population, contrast, outcome, and time frame to be estimated—and then choose a design and model capable of identifying that target; if the target is unclear, even a large sample and a very small p value may answer the wrong question.

本章依次討論效度、測量、抽樣、統計推論、組間比較、相關與迴歸，以及開放科學。閱讀時應不斷追問四件事：比較的是甚麼，偏差可能從何而來，估計有多精確，效應在臨床上是否值得重視。這四個問題比「是否顯著」更接近臨床科學家的日常判斷，也能把課堂統計連接到論文評讀、研究計劃和實證臨床決策。

This chapter discusses validity, measurement, sampling, statistical inference, group comparisons, correlation and regression, and open science in turn. While reading, keep asking four questions: what is being compared, where could bias arise, how precise is the estimate, and is the effect clinically worth caring about? These questions are closer to a clinical scientist's everyday judgement than “is it significant?”, and they connect classroom statistics to critical appraisal, research proposals, and evidence-based clinical decisions.

## 雙語關鍵概念表（Bilingual Key Concepts）

| 中文概念 | English concept | 核心意思 / Core meaning |
|---|---|---|
| 內部效度 | Internal validity | 觀察到的差異可歸因於研究操縱或暴露，而非替代解釋的程度 |
| 外部效度 | External validity | 結果可推廣至其他人、情境、時間和版本的程度 |
| 建構效度 | Construct validity | 分數與推論是否能代表理論建構 |
| 操作化 | Operationalisation | 把抽象建構轉化為具體程序與指標 |
| 隨機分配 | Random assignment | 以機會機制分配條件，以平衡已知與未知混雜因素的期望值 |
| 隨機抽樣 | Random sampling | 以機會機制從目標總體選取參加者，支持總體推論 |
| 混雜因素 | Confounder | 同時影響暴露與結果、造成非因果關聯的變項 |
| 準實驗 | Quasi-experiment | 有干預或比較但沒有完全隨機分配的設計 |
| 虛無假設 | Null hypothesis | 分析模型中用作參照的特定參數主張，常見為無差異 |
| p 值 | p value | 在虛無模型及假設成立下，得到至少同樣極端結果的概率 |
| 效應量 | Effect size | 差異或關聯的大小，須以原始或標準化單位表達 |
| 信心區間 | Confidence interval | 與資料及模型相容的一組參數值，並反映估計精確度 |
| 統計效力 | Statistical power | 當指定效應存在時，程序正確拒絕虛無假設的概率 |
| 第一類錯誤 | Type I error | 虛無假設為真時錯誤拒絕它 |
| 第二類錯誤 | Type II error | 指定替代效應存在時未能拒絕虛無假設 |
| 信度 | Reliability | 分數在相關重複測量下的一致性與精確度 |
| 測量不變性 | Measurement invariance | 測量模型在不同組別或時間下是否以相同方式運作 |
| 多重共線性 | Multicollinearity | 預測變項高度相關，令個別係數難以精確分辨 |
| 交互作用 | Interaction | 一個變項的效應隨另一個變項水平而改變 |
| 預註冊 | Preregistration | 在見到結果前公開記錄假設、設計和分析計劃 |
| 可複製性 | Reproducibility / replicability | 相同資料可重算結果，或新資料可得到相容證據 |
| 缺失資料 | Missing data | 本應觀察而未觀察到的值，其機制影響偏差與方法選擇 |

## 五個核心心智模型（Five Mental Models）

### 心智模型一：效度思維——先想替代解釋

專家設計研究時，會先列出即使治療毫無作用、結果仍可能出現差異的理由，包括自然復原、同時接受其他治療、期望效應、測量改變和組別原有差異。Campbell and Stanley (1963) 把歷史、成熟、測驗、儀器改變、統計迴歸、選擇、流失及交互作用等列為內部效度威脅；Shadish et al. (2002) 進一步區分統計結論效度、內部效度、建構效度和外部效度。效度不是研究完成後貼上的標籤，而是設計、執行、測量和分析共同決定的推論品質。

When designing a study, experts first list reasons why groups might differ even if the treatment had no effect, including natural recovery, concurrent treatment, expectancy effects, changed measurement, and pre-existing group differences. Campbell and Stanley (1963) identified history, maturation, testing, instrumentation, statistical regression, selection, attrition, and their interactions as threats to internal validity; Shadish et al. (2002) further distinguished statistical conclusion, internal, construct, and external validity. Validity is not a label attached after a study ends, but the quality of inference jointly determined by design, conduct, measurement, and analysis.

效度思維亦要求承認取捨。嚴格排除共病、由專家治療師在大學診所提供高度標準化治療，可能提高因果辨識，卻令樣本和情境遠離一般服務；相反，在社區診所納入複雜個案更貼近實務，卻增加異質性、依從性差異和失訪。成熟的研究者不會宣稱某設計在所有方面最好，而是說明它最能回答哪個問題、犧牲了甚麼，以及需要甚麼後續研究補足。

Validity thinking also requires acknowledging trade-offs. Strictly excluding comorbidity and delivering highly standardised treatment by expert therapists in a university clinic may improve causal identification while moving the sample and setting away from routine services; conversely, including complex cases in community clinics is closer to practice but increases heterogeneity, differences in adherence, and loss to follow-up. A mature researcher does not claim that one design is best in every respect, but explains which question it answers best, what it sacrifices, and what follow-up research is needed.

### 心智模型二：統計是估計與不確定性，而非真理印章

p 值回答的是一個狹窄問題：如果虛無模型和全部統計假設正確，觀察到至少同樣極端的資料有多不尋常；它不是虛無假設為真的概率，也不是效應重要性的量度。Cohen (1994) 早已批評把 p 小於 0.05 當作發現的儀式，Wasserstein and Lazar (2016) 的美國統計學會聲明亦強調 p 值必須連同效應量、信心區間、設計和先前證據解讀。臨床研究應報告估計值及其不確定性，讓讀者判斷可能效應範圍是否包括值得採用的益處或不可接受的傷害。

A p value answers a narrow question: if the null model and all statistical assumptions were correct, how unusual would data at least as extreme as those observed be? It is neither the probability that the null hypothesis is true nor a measure of effect importance. Cohen (1994) criticised treating p below 0.05 as a ritual of discovery, and the American Statistical Association statement by Wasserstein and Lazar (2016) likewise emphasised that p values must be interpreted with effect sizes, confidence intervals, design, and prior evidence. Clinical research should report estimates and their uncertainty so readers can judge whether the range of plausible effects includes worthwhile benefit or unacceptable harm.

同一效應在不同樣本量下可得到截然不同的 p 值，因為 p 值同時受效應大小、變異和樣本量影響。很大的樣本能令微不足道的分數差異顯著，很小的樣本則可能令具臨床潛力的差異不顯著；因此「顯著」不等於「重要」，「不顯著」也不等於「沒有效應」。正確的語言是描述資料與不同參數值的相容程度，並避免把連續證據硬切成有或無。

The same effect can yield very different p values at different sample sizes because a p value is influenced by effect size, variability, and sample size together. A very large sample can make a trivial score difference significant, whereas a very small sample may make a potentially clinically important difference non-significant; thus “significant” does not mean “important”, and “non-significant” does not mean “no effect”. The appropriate language describes the compatibility of the data with different parameter values and avoids forcing continuous evidence into a binary present-or-absent verdict.

### 心智模型三：測量是理論主張，不是把數字貼在建構上

抑鬱、焦慮、復原力和治療聯盟都不能被直接觀察，研究者只能透過題目反應、臨床評分、行為記錄或生理指標推論。操作化把建構定義轉化為可觀察程序，但每一步都可能引入落差：題目可能測到語言理解或社會期許，評分者可能受期望影響，單一時間點亦未必代表穩定特徵。Messick (1995) 主張效度關乎分數推論及使用後果的證據，而不是量表本身永遠擁有的一個固定屬性。

Depression, anxiety, resilience, and therapeutic alliance cannot be observed directly; researchers infer them from item responses, clinician ratings, behavioural records, or physiological indicators. Operationalisation translates a construct definition into observable procedures, but every step can introduce slippage: items may measure language comprehension or social desirability, raters may be influenced by expectations, and a single time point may not represent a stable trait. Messick (1995) argued that validity concerns evidence for score interpretations and the consequences of their use, rather than a fixed property that a scale possesses forever.

因此，報告 Cronbach alpha 很高並不足以證明量表有效；alpha 反映題目間的平均相關與題數影響，不能證明單維度，更不能證明分數代表目標建構。研究者需要內容證據、內部結構、與其他變項的關係、跨組不變性和使用後果等多方面資料，並按研究目的選擇測量，而非只因某量表常用便自動採用。測量誤差通常會削弱關聯和降低效力，但在差異性誤差或共同方法偏差下，亦可能誇大甚至製造關聯。

Reporting a high Cronbach alpha is therefore not enough to prove that a scale is valid; alpha reflects average inter-item correlation and the number of items, and it proves neither unidimensionality nor that scores represent the target construct. Researchers need evidence about content, internal structure, relations with other variables, cross-group invariance, and consequences of use, and should choose measures for the study purpose rather than adopting a scale merely because it is common. Measurement error often attenuates associations and reduces power, but differential error or common-method bias can also exaggerate or even create associations.

### 心智模型四：可複製性與開放科學——讓別人能檢查你

單一研究即使設計良好，仍受抽樣變異、情境特殊性和未察覺錯誤影響。Open Science Collaboration (2015) 嘗試複製一百項心理學研究，發現只有百分之三十六的複製研究達到統計顯著，且複製效應量平均約為原研究的一半；這不等於其餘研究全屬虛假，卻顯示文獻中的效應常被高估，顯著結果亦不等於穩健知識。預註冊、開放材料、分析程式碼和資料共享能減少選擇性報告，並令錯誤更容易被發現和修正。

Even a well-designed single study remains affected by sampling variation, contextual particularities, and unnoticed errors. The Open Science Collaboration (2015) attempted to replicate one hundred psychology studies and found that only thirty-six percent of replications reached statistical significance, with replication effect sizes averaging about half the original size; this does not mean all remaining studies were false, but it shows that published effects are often overestimated and significant results are not necessarily robust knowledge. Preregistration, open materials, analysis code, and data sharing reduce selective reporting and make errors easier to detect and correct.

開放科學不是把所有探索都禁止，而是清楚區分驗證性與探索性分析。研究者可以在資料中尋找新模式，但若在看見結果後才選擇假設、結果變項或模型，再把分析寫成事前預測，錯誤率和證據強度便被誤述。Nosek et al. (2015) 提倡的透明度規範，核心在於讓讀者知道哪些決定在何時作出，從而正確校準對結論的信任。

Open science does not prohibit exploration; it distinguishes clearly between confirmatory and exploratory analysis. Researchers may search data for new patterns, but if hypotheses, outcomes, or models are chosen after seeing results and then written up as prior predictions, error rates and evidential strength are misrepresented. The transparency norms advocated by Nosek et al. (2015) are centrally about letting readers know which decisions were made when, so that trust in conclusions can be calibrated correctly.

### 心智模型五：理論與數據對話——預測要能失敗

理論的價值不只在於事後解釋任何結果，而在於事前限制可能結果，指出哪些觀察會削弱它。Popper (1959) 強調可證偽性：若一個主張無論出現甚麼資料都能被挽救，它便沒有冒經驗風險，也難以從檢驗中學習。臨床理論應預測效應方向、作用機制、適用人群、時間進程和邊界條件，而非只說治療「可能有幫助」。

The value of a theory lies not only in explaining any result after the fact, but in constraining possible results beforehand and identifying observations that would weaken it. Popper (1959) emphasised falsifiability: if a claim can be rescued whatever data appear, it takes no empirical risk and little can be learned from testing it. Clinical theories should predict effect direction, mechanisms, applicable populations, time course, and boundary conditions, rather than merely saying that a treatment “may help”.

同時，數據不會自己說話；同一模式可由多種機制產生，模型選擇和測量決定亦會塑造所見結果。Kuhn (1962) 提醒科學社群的範式會影響問題和證據標準，但這不表示所有解釋同樣可信。成熟的做法是比較競爭理論的獨特預測，尋找能區分它們的設計，並在結果不符合預期時修訂理論範圍或機制，而不是無限加入事後理由。

At the same time, data do not speak for themselves; the same pattern can arise from multiple mechanisms, and modelling and measurement decisions shape what is seen. Kuhn (1962) reminded us that scientific paradigms influence questions and evidential standards, but this does not make all interpretations equally credible. The mature approach compares the distinctive predictions of competing theories, seeks designs that can discriminate among them, and revises a theory's scope or mechanism when results disappoint, rather than adding post hoc excuses indefinitely.

## 三個根本分歧（Three Fundamental Disagreements）

### 根本分歧一：實驗控制與生態真實性，誰應優先？

支持實驗控制的一方最強論證是：若沒有隨機分配、對照條件和標準化程序，組間差異便可由選擇偏差、自然病程或共同干預解釋，臨床決策將建立在錯覺之上。隨機分配在期望值上平衡已測與未測混雜因素，盲法減少期望和評分偏差，操作手冊則令干預可被界定和複製。對於「某成分是否導致改變」這類因果問題，這些控制不是形式主義，而是辨識答案的必要條件。

The strongest argument for experimental control is that without random assignment, a comparison condition, and standardised procedures, group differences may be explained by selection bias, natural course, or co-interventions, leaving clinical decisions built on illusion. Random assignment balances measured and unmeasured confounders in expectation, blinding reduces expectancy and rating bias, and treatment manuals make the intervention definable and replicable. For causal questions such as whether a component produces change, these controls are not formalism but necessary conditions for identifying an answer.

支持生態真實性的一方回應：高度控制的研究可能回答了一個現實中不存在的問題。被排除的共病個案、受訓程度不同的治療師、輪候壓力和文化語言因素，正是服務成效的一部分；若治療只在理想條件下有效，推行到社區時可能消失甚至造成負擔。田野研究、實效性試驗和實施科學能揭示依從性、可接受性、成本與不均等影響，這些都是決策者真正需要的證據。

Advocates of ecological realism reply that a highly controlled study may answer a question that does not exist in reality. Excluded comorbid cases, therapists with varying training, waiting-list pressure, and cultural and language factors are part of service effectiveness; if a treatment works only under ideal conditions, its benefit may disappear or become a burden in community implementation. Field studies, pragmatic trials, and implementation science reveal adherence, acceptability, cost, and unequal effects—evidence decision-makers genuinely need.

兩者的分歧通常不是要二選一，而是研究序列與問題配對。功效研究先確認干預在受控條件下能否產生效應，實效性研究再檢驗它在日常服務中是否仍有價值，機制和實施研究則解釋差異。評讀論文時應問作者宣稱的是功效、實效還是機制，並檢查設計是否與宣稱相符；用生態效度批評所有實驗，或用內部效度否定所有田野證據，都會錯失問題本身。

The disagreement usually does not require choosing one side, but matching designs to questions in a research sequence. Efficacy studies first establish whether an intervention can produce an effect under controlled conditions, pragmatic studies then test whether it remains valuable in routine services, and mechanistic and implementation studies explain differences. When appraising a paper, ask whether the claim concerns efficacy, effectiveness, or mechanism, and whether the design matches that claim; criticising every experiment for ecological validity, or dismissing all field evidence for internal validity, misses the question itself.

### 根本分歧二：顯著性門檻與估計取向，哪種更能支持決策？

支持虛無假設顯著性檢定的一方指出，科學和監管決策有時需要事前訂明的錯誤控制規則。預先指定顯著水準、主要結果和分析方法，可限制研究者事後挑選，並使第一類錯誤率在重複程序下有清楚含義。若沒有任何門檻，讀者可能把每個正向估計都當作進展，令噪音被包裝成發現，尤其在多重比較和選擇性報告盛行時更危險。

Supporters of null-hypothesis significance testing point out that scientific and regulatory decisions sometimes need pre-specified rules for error control. Specifying the significance level, primary outcome, and analysis in advance limits post hoc selection and gives the Type I error rate a clear meaning over repeated procedures. Without any threshold, readers may treat every positive estimate as progress and allow noise to be packaged as discovery, a danger that is especially serious amid multiple comparisons and selective reporting.

支持估計取向的一方則指出，0.049 與 0.051 之間沒有科學上的懸崖，門檻會鼓勵把連續證據二分，並掩蓋效應大小和精確度。臨床決策需要知道改善多少、可能範圍多寬、傷害和成本如何，而不是只知道資料在虛無模型下是否罕見。效應量、信心區間、預測區間、貝葉斯後驗分佈和決策分析能更直接連接證據與行動，但它們同樣依賴模型假設和價值判斷，並非自動客觀。

Supporters of an estimation approach note that there is no scientific cliff between 0.049 and 0.051, and thresholds encourage dichotomising continuous evidence while hiding effect size and precision. Clinical decisions require knowing how much improvement occurs, how wide the plausible range is, and what harms and costs arise, not merely whether data are unusual under a null model. Effect sizes, confidence intervals, prediction intervals, Bayesian posterior distributions, and decision analysis connect evidence to action more directly, although they too depend on model assumptions and value judgements rather than being automatically objective.

較穩健的立場是把門檻放回它應有的位置：它可以是事前決策規則的一部分，但不能代替估計、複製和臨床判斷。報告應同時給出原始單位效應、標準化效應、信心區間、確切 p 值、樣本量和缺失情況，並說明主要分析是否預先指定。這樣讀者既能檢查錯誤控制，也能判斷效應是否值得採用。

A more robust position puts thresholds back in their proper place: they may form part of a pre-specified decision rule, but they cannot replace estimation, replication, and clinical judgement. Reports should give effects in original units, standardised effects, confidence intervals, exact p values, sample sizes, and missing-data information, and state whether the primary analysis was pre-specified. Readers can then check both error control and whether the effect is worth adopting.

### 根本分歧三：理論先行演繹與數據驅動歸納，知識如何增長？

演繹取向最強之處在於紀律：理論先提出可證偽預測，研究者事前決定檢驗方法，失敗便真正構成壓力，迫使理論修訂或被放棄。這種流程特別適合驗證性臨床試驗和機制檢驗，因為它控制錯誤率並防止研究者在無數模式中挑選最漂亮的一個。若每項「發現」都來自事後搜尋，文獻將充滿無法複製的故事。

The greatest strength of the deductive approach is discipline: theory first makes falsifiable predictions, researchers decide the test in advance, and failure genuinely creates pressure to revise or abandon the theory. This workflow is especially suited to confirmatory clinical trials and mechanism tests because it controls error rates and prevents researchers from selecting the prettiest pattern among countless possibilities. If every “discovery” came from post hoc searching, the literature would fill with stories that cannot be replicated.

歸納取向的回應是：新現象往往在既有理論未預見之處出現，嚴格只檢驗舊假設會令研究者看不見意外模式。質性訪談、探索性資料分析、機器學習和臨床觀察可生成新概念與假設，尤其當領域測量粗糙、機制不明時更重要。問題不在探索本身，而在把探索結果冒充驗證證據；透明標示、交叉驗證和獨立複製能讓歸納保持創造力而不犧牲誠實。

The inductive response is that new phenomena often appear where existing theory did not foresee them, and testing only old hypotheses can blind researchers to unexpected patterns. Qualitative interviews, exploratory data analysis, machine learning, and clinical observation can generate new concepts and hypotheses, especially when measurement is crude and mechanisms are unclear. The problem is not exploration itself but passing exploratory results off as confirmatory evidence; transparent labelling, cross-validation, and independent replication preserve creativity without sacrificing honesty.

因此，成熟的研究計劃常把兩者安排在不同階段：探索階段容許開放，驗證階段要求紀律，兩者之間以預註冊和新資料分隔。論文寫作亦應如實呈現這條路徑，而不是把曲折的發現過程改寫成一開始便知道答案。知識增長既需要想像力，也需要讓想像接受可能失敗的檢驗。

A mature research programme therefore places the two approaches at different stages: exploration permits openness, confirmation requires discipline, and preregistration plus new data separate them. Scientific writing should also represent this path honestly rather than rewriting a winding discovery process as if the answer had been known from the start. Knowledge growth needs imagination, but it also needs imagination to face tests it might fail.

## 十個深度問題（Ten Deep Questions）

1. 一項研究報告 p = 0.06、Cohen d = 0.15，應如何同時考慮精確度、臨床重要性和複製需要來解讀？
2. 為甚麼相關不能自動支持因果？請設計一個容易被誤讀為因果的香港臨床相關研究，並指出反向因果與第三方變項。
3. 一個模型中有兩個顯著預測變項，可能有哪些不同解釋，包括混雜、抑制、中介與共線性？
4. 內部效度與外部效度如何互相拉扯？請以青少年焦慮治療試驗為例說明取捨。
5. 在香港華人大學生樣本中設計橫斷面研究時，抽樣、語言、測量和推論邊界有哪些效度威脅？
6. 甚麼是測量不變性？為甚麼沒有它，跨文化或跨時間的平均分比較可能誤導？
7. 預註冊如何減少可疑研究做法，又有哪些問題是預註冊本身不能解決的？
8. 統計假設是甚麼？違反常態性、獨立性或變異數同質性時，後果和補救方法有何不同？
9. 效應量與 p 值在臨床決策中的角色有何不同？請用原始分數單位說明。
10. 研究報告 η² = 0.06 時，這個數字表示甚麼，又不能直接表示甚麼？

```mermaid
flowchart LR
    A["臨床問題<br/>Clinical question"] --> B["估計目標<br/>Estimand"]
    B --> C["設計與抽樣<br/>Design and sampling"]
    C --> D["測量<br/>Measurement"]
    D --> E["分析模型<br/>Analysis model"]
    E --> F["效應與不確定性<br/>Effect and uncertainty"]
    F --> G["推論邊界<br/>Limits of inference"]
    G --> H["臨床決策<br/>Clinical decision"]
    H -. "新問題" .-> A
```

## Deep Dive 1：研究設計、隨機化與效度威脅

真實驗的核心是研究者操縱條件並隨機分配參加者；準實驗有干預或自然形成的比較組，但分配不是完全隨機；非實驗研究則觀察既有差異。隨機分配與隨機抽樣解決不同問題：前者支持組間因果比較，因為各組在期望值上可交換；後者支持由樣本推論至目標總體。一個隨機對照試驗若只招募單一大學的自願者，內部效度可以很高，外部效度卻有限；一個具代表性的調查若沒有操縱，則可準確估計盛行率，卻不能單憑相關證明因果。

The core of a true experiment is that researchers manipulate conditions and randomly assign participants; a quasi-experiment has an intervention or naturally formed comparison groups without fully random assignment; a non-experimental study observes existing differences. Random assignment and random sampling solve different problems: the former supports causal comparison because groups are exchangeable in expectation, whereas the latter supports inference from sample to target population. A randomised trial recruiting only volunteers from one university may have high internal validity but limited external validity; a representative survey without manipulation may estimate prevalence accurately but cannot prove causation from correlation alone.

常見內部效度威脅包括歷史事件、自然成熟、重複測驗效應、儀器或評分標準改變、向平均迴歸、選擇偏差、差異流失，以及治療擴散或補償性競爭。向平均迴歸在臨床研究尤其重要：若參加者因症狀分數極高而入組，即使沒有治療，下一次測量也傾向較接近其長期平均。對照組、前測、盲法評分、標準化程序、意向治療分析和流失敏感度分析，分別針對不同威脅，不能互相替代。

Common threats to internal validity include historical events, natural maturation, repeated-testing effects, changes in instruments or rating standards, regression to the mean, selection bias, differential attrition, and treatment diffusion or compensatory rivalry. Regression to the mean is especially important clinically: if participants enter because symptom scores are extremely high, the next measurement tends to be closer to their long-run average even without treatment. Control groups, pretests, blinded rating, standardised procedures, intention-to-treat analysis, and attrition sensitivity analyses address different threats and cannot substitute for one another.

盲法亦須按角色說明。單盲、雙盲等標籤在不同領域含義不一，較好的報告會逐一交代參加者、治療師、結果評估者和分析者是否知道組別。心理治療通常無法令治療師不知道自己提供的治療，因此更應重視盲法結果評估、客觀或多來源結果、期望測量和治療忠誠度檢查。安慰劑或主動對照亦不是中性背景，它們本身包含關注、期望和結構，比較結果的含義取決於對照條件。

Blinding should also be specified by role. Labels such as single-blind and double-blind mean different things across fields, so better reports state separately whether participants, therapists, outcome assessors, and analysts knew group allocation. Psychotherapists usually cannot be unaware of the treatment they deliver, making blinded outcome assessment, objective or multi-source outcomes, expectancy measurement, and treatment-fidelity checks especially important. Placebo or active controls are not neutral backgrounds either; they contain attention, expectancy, and structure, so the meaning of a contrast depends on the comparison condition.

```mermaid
flowchart TD
    A["研究問題"] --> B{"能隨機分配嗎？"}
    B -->|"能"| C["隨機對照試驗"]
    B -->|"不能，但有干預"| D["準實驗"]
    B -->|"不能操縱"| E["觀察研究"]
    C --> F["檢查流失、盲法、依從性"]
    D --> G["檢查選擇偏差與平行趨勢"]
    E --> H["檢查混雜、反向因果、測量"]
    F --> I["因果推論仍受執行品質限制"]
    G --> I
    H --> J["以關聯語言報告"]
```

## Deep Dive 2：統計推論、效應量、信心區間與效力

統計推論把樣本估計連接到總體參數，同時量化抽樣不確定性。標準誤描述估計量在重複抽樣下的變異，信心區間則提供一組與資料和模型相容的參數值；在頻率學派框架下，百分之九十五信心區間的程序在長期重複中約有百分之九十五覆蓋真參數，但單一已實現區間不能簡單說成真參數有百分之九十五概率在其中。區間寬度比是否跨越零提供更多資訊，因為它顯示資料能否排除微小、重要或有害的效應。

Statistical inference connects sample estimates to population parameters while quantifying sampling uncertainty. A standard error describes variation of an estimator over repeated sampling, and a confidence interval provides a set of parameter values compatible with the data and model; in the frequentist framework, a ninety-five percent confidence procedure covers the true parameter in about ninety-five percent of long-run repetitions, but a single realised interval should not simply be described as containing the true parameter with ninety-five percent probability. Interval width conveys more than whether it crosses zero because it shows whether the data can rule out trivial, important, or harmful effects.

Cohen d 是兩組平均差除以合併標準差，適合跨研究比較，但會受樣本異質性和測量可靠性影響；同一原始改善在同質樣本中可產生較大 d，在多元臨床樣本中則較小。Cohen (1988) 提出的小、中、大參考點只是粗略慣例，不是臨床重要性的普遍門檻。報告時應先給原始單位，例如症狀量表相差多少分，再給標準化效應，並以最小重要差異、反應率、傷害和成本協助判斷。

Cohen's d is a mean difference divided by a pooled standard deviation and is useful for comparison across studies, but it is affected by sample heterogeneity and measurement reliability; the same raw improvement can produce a larger d in a homogeneous sample and a smaller d in a diverse clinical sample. The small, medium, and large reference points proposed by Cohen (1988) are rough conventions, not universal thresholds of clinical importance. Reports should first give original units, such as how many points differ on a symptom scale, then standardised effects, using minimal important differences, response rates, harms, and costs to aid judgement.

$$d = \frac{\bar{X}_1-\bar{X}_2}{s_p}, \qquad s_p=\sqrt{\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}}$$

統計效力是指定真效應、顯著水準、設計和分析下，正確拒絕虛無假設的概率；它受樣本量、效應量、變異、測量可靠性、流失和多重檢驗影響。低效力研究不只容易錯過真效應，當它偶然顯著時，估計亦傾向被誇大，甚至方向錯誤，這是 Button et al. (2013) 所討論的低效力問題。樣本量計算應基於臨床上值得偵測的最小效應和現實流失率，而非樂觀地採用小型先導研究中不穩定的效應估計。

Statistical power is the probability of correctly rejecting the null hypothesis given a specified true effect, significance level, design, and analysis; it is affected by sample size, effect size, variability, measurement reliability, attrition, and multiple testing. Low-powered studies not only miss true effects easily, but when they happen to reach significance their estimates tend to be exaggerated and may even have the wrong sign, a problem discussed by Button et al. (2013). Sample-size calculations should be based on the smallest clinically worthwhile effect and realistic attrition, not optimistically on unstable effect estimates from small pilot studies.

$$\text{Power}=P(\text{reject }H_0\mid \theta=\theta_1)=1-\beta$$

第一類錯誤是虛無假設為真時錯誤拒絕，第二類錯誤是指定替代效應存在時未能拒絕；兩者的代價須按情境權衡。篩查研究可能較怕漏診，確認新治療是否值得昂貴推行則可能較怕誤判有效。單尾檢定只有在方向、相反方向結果的處理和分析計劃事前明確時才可辯護，不能因雙尾結果接近顯著便事後改用單尾。

A Type I error is falsely rejecting a true null hypothesis, and a Type II error is failing to reject it when a specified alternative effect exists; their costs must be weighed by context. Screening research may fear missed cases more, whereas deciding whether an expensive new treatment should be implemented may fear false claims of effectiveness more. A one-tailed test is defensible only when the direction, handling of results in the opposite direction, and analysis plan are specified in advance; it must not be adopted after a two-tailed result narrowly misses significance.

```mermaid
sequenceDiagram
    participant R as 研究者 Researcher
    participant D as 設計 Design
    participant A as 分析 Analysis
    participant C as 臨床判斷 Clinical judgement
    R->>D: 指定最小重要效應
    D->>D: 計算樣本量與流失 allowance
    R->>A: 預註冊主要分析
    A-->>R: 估計值、信心區間、p 值
    R->>C: 連同傷害、成本、適用性解讀
    C-->>R: 採用、再研究或不採用
```

## Deep Dive 3：t 檢定、變異數分析與多重比較

獨立樣本 t 檢定比較兩組平均，配對 t 檢定分析同一單位前後差異，單樣本 t 檢定把樣本平均與指定參照值比較；三者都可理解為估計值除以其標準誤。Welch t 檢定不假設兩組變異數相等，在許多情況下比傳統合併變異數版本更穩健。選擇檢定前應先確認研究設計和獨立性單位，例如同一治療小組或學校內的參加者並非完全獨立，忽略叢集會令標準誤過小。

An independent-samples t test compares two group means, a paired t test analyses within-unit differences, and a one-sample t test compares a sample mean with a specified reference value; all can be understood as an estimate divided by its standard error. Welch's t test does not assume equal group variances and is more robust than the traditional pooled-variance version in many settings. Before choosing a test, confirm the design and unit of independence; for example, participants within the same therapy group or school are not fully independent, and ignoring clustering makes standard errors too small.

$$t = \frac{\bar{X}_1-\bar{X}_2}{\sqrt{s_1^2/n_1+s_2^2/n_2}}$$

單因子變異數分析把總變異分解為組間與組內部分，並以 F 比率檢驗各組平均是否全相等；顯著的整體檢驗只表示至少有些平均不同，不指出是哪一組或差多少。因子設計可同時估計主效應和交互作用，重複測量設計則利用同一人的相關資料，但須處理時間效應、缺失和相關結構。現代分析常以線性模型或混合模型統一處理這些設計，重點仍是正確表達設計與估計目標。

One-way analysis of variance partitions total variation into between-group and within-group components and uses an F ratio to test whether all group means are equal; a significant omnibus test only indicates that at least some means differ, not which groups or by how much. Factorial designs estimate main effects and interactions together, while repeated-measures designs use correlated data from the same person but must handle time effects, missingness, and correlation structure. Modern analyses often unify these designs with linear or mixed models, but the central task remains representing the design and estimand correctly.

$$F = \frac{MS_{\text{between}}}{MS_{\text{within}}}, \qquad \eta^2 = \frac{SS_{\text{between}}}{SS_{\text{total}}}$$

事後比較須控制多重檢驗帶來的錯誤膨脹。Tukey HSD 適合所有成對比較，Bonferroni 或 Holm 方法適合一組預先指定的檢驗，Scheffé 方法涵蓋更廣的對比家族因而通常較保守；選擇應取決於比較家族，而非哪個方法給出顯著結果。報告應列出調整後的信心區間和效應量，避免只用星號標示差異。

Post hoc comparisons must control error inflation from multiple testing. Tukey's HSD suits all pairwise comparisons, Bonferroni or Holm methods suit a set of pre-specified tests, and Scheffé's method covers a broader family of contrasts and is therefore usually more conservative; the choice should depend on the comparison family, not on which method yields significance. Reports should present adjusted confidence intervals and effect sizes rather than marking differences only with asterisks.

假設檢查不是機械地尋找 p 值大於 0.05。常態性主要關乎模型殘差而非原始結果的邊際分佈，Q-Q 圖和殘差圖能顯示偏離程度；Shapiro-Wilk 檢定在小樣本可能效力不足，在大樣本又可能把微小偏離判為顯著。變異數不同、偏態、離群值或序位結果可考慮 Welch 方法、穩健標準誤、轉換、置換檢驗或適當的廣義模型，但任何替代分析都應有事前理由並報告敏感度。

Assumption checking is not a mechanical search for p values above 0.05. Normality mainly concerns model residuals rather than the marginal distribution of the raw outcome, and Q-Q and residual plots show the degree of departure; the Shapiro-Wilk test may lack power in small samples and flag trivial departures in large samples. Unequal variances, skewness, outliers, or ordinal outcomes may call for Welch methods, robust standard errors, transformations, permutation tests, or suitable generalised models, but any alternative analysis needs a prior rationale and sensitivity reporting.

```mermaid
stateDiagram-v2
    [*] --> 檢查設計
    檢查設計 --> 兩組獨立: 獨立參加者
    檢查設計 --> 配對差異: 同一人前後
    檢查設計 --> 多組模型: 三組或以上
    兩組獨立 --> Welch_t
    配對差異 --> 配對分析
    多組模型 --> 整體檢驗
    整體檢驗 --> 計劃對比
    Welch_t --> 報告效應與區間
    配對分析 --> 報告效應與區間
    計劃對比 --> 報告效應與區間
    報告效應與區間 --> [*]
```

## Deep Dive 4：相關、迴歸、交互作用與模型診斷

Pearson r 量度兩個連續變項的線性關聯，Spearman 等級相關量度單調關聯，點雙系列相關則是 Pearson r 在一個變項為二分時的特殊情況。相關係數受範圍限制、離群值、非線性關係和測量誤差影響；散佈圖往往比單一 r 更能揭示資料結構。r 的平方在簡單線性模型中表示由線性關係解釋的變異比例，但「解釋」是統計用語，不自動表示因果機制已被解釋。

Pearson's r measures linear association between two continuous variables, Spearman's rank correlation measures monotonic association, and point-biserial correlation is the special case of Pearson's r when one variable is dichotomous. Correlation coefficients are affected by range restriction, outliers, non-linearity, and measurement error; a scatterplot often reveals data structure better than a single r. In a simple linear model, r squared is the proportion of variance explained by the linear relationship, but “explained” is a statistical term and does not automatically mean that a causal mechanism has been explained.

$$r = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum (x_i-\bar{x})^2\sum (y_i-\bar{y})^2}}$$

簡單線性迴歸以最小平方法估計截距和斜率，斜率表示預測變項增加一個單位時，結果平均值的估計改變；多元迴歸的係數則是在模型中其他變項固定時的條件關聯。加入控制變項不必然更接近因果真相：控制混雜因素可減少偏差，控制中介變項會阻斷部分效應，控制碰撞變項反而可製造偏差。變項選擇應由因果圖、時間次序和理論決定，而不是逐步迴歸的顯著性。

Simple linear regression estimates an intercept and slope by least squares, with the slope representing the estimated change in the mean outcome for a one-unit increase in the predictor; coefficients in multiple regression are conditional associations holding other model variables fixed. Adding control variables does not necessarily move estimates closer to causal truth: controlling a confounder can reduce bias, controlling a mediator blocks part of an effect, and controlling a collider can create bias. Variable selection should be guided by causal diagrams, temporal order, and theory rather than significance in stepwise regression.

$$Y_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \varepsilon_i, \qquad R^2 = 1-\frac{SS_{\text{residual}}}{SS_{\text{total}}}$$

標準化係數有助在同一樣本內比較尺度不同的預測變項，但它依賴各變項的樣本變異，不能直接當作因果重要性排名。多重共線性令個別係數的標準誤增大，變異膨脹因子可量化這種膨脹；傳統上大於十被視為嚴重，但這不是自然定律，判斷還要看研究目的、精確度和係數穩定性。階層迴歸的價值在於按理論分批加入變項並檢視增量預測，而非證明後加入的變項在因果上更重要。

Standardised coefficients help compare predictors measured on different scales within the same sample, but they depend on each variable's sample variability and cannot be treated directly as a ranking of causal importance. Multicollinearity increases standard errors for individual coefficients, and the variance inflation factor quantifies this inflation; values above ten are traditionally viewed as serious, but this is not a law of nature, and judgement should also consider purpose, precision, and coefficient stability. Hierarchical regression is valuable for entering variables in theory-based blocks and examining incremental prediction, not for proving that later variables are causally more important.

交互作用表示一個效應的大小或方向隨另一變項而變，例如治療益處可能在基線嚴重程度高者較大。顯著交互作用後應以簡單斜率、邊際效應圖和具臨床意義的調節變項水平呈現結果，並避免把連續調節變項任意切成高低組。模型診斷應檢查殘差模式、異方差、槓桿值、影響點如 Cook 距離，以及函數形式是否合理；刪除離群值須有資料品質理由並報告含與不含該值的敏感度分析。

An interaction means that the size or direction of one effect changes across another variable, for example when treatment benefit is larger among people with greater baseline severity. After a significant interaction, present simple slopes, marginal-effect plots, and clinically meaningful moderator values, and avoid arbitrarily splitting a continuous moderator into high and low groups. Model diagnostics should examine residual patterns, heteroscedasticity, leverage, influential points such as Cook's distance, and whether the functional form is reasonable; deleting outliers requires a data-quality rationale and sensitivity analyses with and without them.

```mermaid
mindmap
  root((迴歸 Regression))
    估計目標
      預測 Prediction
      條件關聯 Association
      因果效應 Causal effect
    變項角色
      混雜 Confounder
      中介 Mediator
      碰撞 Collider
      調節 Moderator
    診斷 Diagnostics
      殘差 Residuals
      槓桿 Leverage
      共線性 Collinearity
      函數形式 Functional form
    報告 Reporting
      原始係數
      信心區間
      模型比較
      敏感度分析
```

## Deep Dive 5：測量、抽樣、缺失資料與研究誠信

信度有多種形式：內部一致性關乎題目共同變異，重測信度關乎跨時間穩定性，評分者信度關乎不同評分者的一致程度；它們回答不同問題，不能互相代替。Cronbach (1951) 的 alpha 在題目等價等假設下估計內部一致性，但題目很多或內容重複時 alpha 可很高，量表仍可能狹窄或多維。選擇信度指標時應配合分數用途，例如篩查切點需要分類一致性和預測效度，而非只報告 alpha。

Reliability takes several forms: internal consistency concerns shared item variation, test-retest reliability concerns stability over time, and inter-rater reliability concerns agreement among raters; they answer different questions and cannot substitute for one another. Cronbach's (1951) alpha estimates internal consistency under assumptions such as equivalent items, but alpha can be high when there are many or redundant items while the scale remains narrow or multidimensional. Reliability indices should match score use; for example, a screening cut-off needs classification consistency and predictive validity, not merely a reported alpha.

$$\alpha = \frac{k}{k-1}\left(1-\frac{\sum_{i=1}^{k}\sigma_i^2}{\sigma_{\text{total}}^2}\right)$$

測量不變性檢驗量表在組別或時間之間是否以相同方式運作。形態不變性要求因素結構相同，度量不變性要求因素負荷相等以比較關係，純量不變性要求截距相等以比較潛在平均；Meredith (1993) 的框架顯示，跨文化平均差異可能只是翻譯、反應風格或題目功能差異，而非建構水平不同。即使統計不變性成立，研究者仍須論證建構在文化脈絡中的意義是否相同。

Measurement invariance tests whether a scale operates in the same way across groups or time. Configural invariance requires the same factor structure, metric invariance requires equal factor loadings for comparing relationships, and scalar invariance requires equal intercepts for comparing latent means; Meredith's (1993) framework shows that cross-cultural mean differences may reflect translation, response style, or differential item functioning rather than different construct levels. Even when statistical invariance holds, researchers must still argue that the construct has the same meaning in its cultural contexts.

抽樣方法決定結果能推論到誰。簡單隨機、分層和叢集抽樣屬於概率抽樣，可在正確執行和加權下支持總體估計；便利、配額和滾雪球樣本則依賴模型假設或審慎的推廣論證。樣本量大不能修正系統性抽樣偏差，一萬名自願網上受訪者仍可能不代表香港青少年。報告應交代抽樣框、招募渠道、回應率、排除標準和參加者與目標總體的差異。

Sampling methods determine to whom results can be generalised. Simple random, stratified, and cluster sampling are probability methods that can support population estimates when implemented and weighted correctly; convenience, quota, and snowball samples rely on modelling assumptions or careful arguments for generalisation. A large sample cannot correct systematic sampling bias, and ten thousand volunteer online respondents may still not represent Hong Kong adolescents. Reports should describe the sampling frame, recruitment channels, response rate, exclusion criteria, and differences between participants and the target population.

缺失資料的處理取決於缺失機制和研究問題。完全隨機缺失下完整個案分析可無偏但損失效力，隨機缺失下多重填補或最大似然方法在模型正確時可利用已觀察資訊，非隨機缺失則需要敏感度分析，因為資料本身不能證明機制。簡單刪除、平均填補或最後觀察值結轉常會扭曲變異和不確定性；臨床試驗尤其要追蹤流失原因，因為退出可能與惡化、副作用或康復有關。

Handling missing data depends on the missingness mechanism and research question. Under missing completely at random, complete-case analysis can be unbiased but loses power; under missing at random, multiple imputation or maximum-likelihood methods can use observed information when models are correct; missing not at random requires sensitivity analysis because the data alone cannot prove the mechanism. Simple deletion, mean imputation, or last observation carried forward often distort variability and uncertainty; clinical trials especially need to track reasons for attrition because dropout may relate to deterioration, side effects, or recovery.

研究誠信把上述技術連成可信流程：事前指定主要結果和分析，保存資料字典與程式碼，報告所有重要偏離，分享材料和去識別化資料，並區分探索與驗證。可疑研究做法包括只報告顯著結果、事後更改假設、任意停止收集資料和選擇性加入控制變項；它們即使沒有捏造資料，也會膨脹假陽性。預註冊不能挽救無效測量或偏差抽樣，但能令決策透明，讓讀者知道證據應被信任到甚麼程度。

Research integrity connects these techniques into a trustworthy workflow: pre-specify primary outcomes and analyses, preserve data dictionaries and code, report all important deviations, share materials and de-identified data, and distinguish exploration from confirmation. Questionable research practices include reporting only significant outcomes, changing hypotheses after seeing results, stopping data collection opportunistically, and selectively adding control variables; even without data fabrication, they inflate false positives. Preregistration cannot rescue invalid measurement or biased sampling, but it makes decisions transparent so readers know how far evidence should be trusted.

```mermaid
flowchart TD
    A["目標總體"] --> B["抽樣框"]
    B --> C["招募與同意"]
    C --> D["基線測量"]
    D --> E{"跟進完整？"}
    E -->|"是"| F["主要分析"]
    E -->|"否"| G["記錄流失原因"]
    G --> H["多重填補或似然方法"]
    H --> I["缺失機制敏感度分析"]
    F --> J["報告適用範圍"]
    I --> J
```

## 深度問題詳解（Worked Solutions）

### 詳解 1

p 等於 0.06 表示在虛無模型下資料並非極端罕見，但它與 0.04 的證據差異很小，不應被寫成「接近顯著的趨勢」來暗示發現。d 等於 0.15 是標準化小效應，然而臨床價值仍取決於原始單位、結果嚴重性、介入成本和可及人口；便宜而低風險的介入即使平均效應小，也可能在人口層面有意義，昂貴而有副作用的治療則未必值得。

A p value of 0.06 means the data are not extremely unusual under the null model, but its evidence differs little from 0.04 and should not be written as a “near-significant trend” implying discovery. A d of 0.15 is a small standardised effect, yet clinical value still depends on original units, outcome severity, intervention cost, and the population reached; a cheap, low-risk intervention may matter at population level despite a small average effect, whereas an expensive treatment with side effects may not be worthwhile.

下一步應看信心區間是否同時包括零、微小益處和臨床重要益處，並檢查樣本量、缺失、測量可靠性和分析是否預先指定。若區間很寬，結論是證據不足而非沒有效應，需要以最小重要效應為目標設計更大或更精確的研究；若區間很窄且排除重要益處，才可較有信心地說效應即使存在也不大。報告語言應描述估計與不確定性，而非把結果歸類為成功或失敗。

Next, examine whether the confidence interval includes zero, trivial benefit, and clinically important benefit, and check sample size, missingness, measurement reliability, and whether the analysis was pre-specified. If the interval is wide, the conclusion is insufficient evidence rather than no effect, and a larger or more precise study should be designed around the smallest important effect; if the interval is narrow and excludes important benefit, one can say more confidently that any effect is small. Reporting language should describe the estimate and uncertainty rather than classifying the result as success or failure.

### 詳解 2

假設香港大學生橫斷面調查發現每日手機使用時間與抑鬱分數相關為正，研究者不能直接宣稱手機導致抑鬱。抑鬱學生可能因失眠、退縮或尋求安慰而更常使用手機，這是反向因果；睡眠不足、學業壓力、家庭衝突或孤獨感亦可同時增加手機使用和抑鬱，形成第三方變項解釋。共同方法偏差亦可能存在，因為兩者都由同一人在同一時間自評。

Suppose a cross-sectional survey of Hong Kong university students finds a positive correlation between daily phone use and depression scores; researchers cannot directly claim that phone use causes depression. Depressed students may use phones more because of insomnia, withdrawal, or seeking comfort, which is reverse causation; insufficient sleep, academic pressure, family conflict, or loneliness may also increase both phone use and depression, creating third-variable explanations. Common-method bias is also possible because both measures are self-reported by the same person at the same time.

要加強因果推論，可用縱貫設計測量時間次序和個人內變化，控制基線抑鬱與睡眠，並以客觀使用記錄減少測量偏差；更強的證據來自隨機減少夜間手機使用的實驗，但須考慮依從性、期望和替代活動。即使如此，結論仍應限定於該介入、人口和時間範圍。相關研究本身適合描述共變、生成假設和評估預測，不應被貶低，只是不能承擔它沒有設計來回答的因果宣稱。

To strengthen causal inference, a longitudinal design can measure temporal order and within-person change, control baseline depression and sleep, and use objective usage records to reduce measurement bias; stronger evidence would come from an experiment randomly reducing night-time phone use, while considering adherence, expectancy, and substitute activities. Even then, conclusions should be limited to that intervention, population, and time frame. Correlational research is valuable for describing covariation, generating hypotheses, and assessing prediction; it should not be disparaged, only prevented from carrying causal claims it was not designed to answer.

### 詳解 3

模型中有兩個顯著預測變項，只表示在該模型和樣本下，兩者的條件關聯與零的相容程度較低，並不自動表示兩者都是獨立原因。它們可能各自代表不同機制，也可能共同代理未測量的嚴重程度，或其中一個是中介、碰撞變項或測量誤差的產物。共線性下，係數分配會不穩定，某變項顯著可能取決於另一變項是否在模型中。

Two significant predictors in a model only mean that, in that model and sample, their conditional associations are relatively incompatible with zero; they do not automatically represent independent causes. They may reflect distinct mechanisms, jointly proxy unmeasured severity, or one may be a mediator, collider, or product of measurement error. Under collinearity, allocation of coefficients becomes unstable, and whether one variable is significant may depend on whether the other is in the model.

解讀時應先畫出假設的因果結構和時間次序，再比較係數在不同合理模型中的變化、信心區間、增量 R 平方和樣本外預測。若目標是預測，重點是校準和泛化；若目標是因果，重點是辨識假設和偏差來源。抑制效應亦可能令加入第二變項後第一變項變強，這在統計上合理，但需要理論解釋，不能只因顯著便編造機制。

Interpretation should begin with the assumed causal structure and temporal order, then compare coefficient changes across reasonable models, confidence intervals, incremental R squared, and out-of-sample prediction. If the goal is prediction, calibration and generalisation matter most; if the goal is causation, identification assumptions and sources of bias matter most. A suppression effect can also strengthen the first variable after adding a second; this is statistically possible but needs theoretical explanation, and significance alone does not justify inventing a mechanism.

### 詳解 4

青少年焦慮治療試驗若只在大學診所招募無共病、家長高度配合的青少年，由專家按手冊治療並以盲法評估，內部效度較高，但結果未必適用於社區服務中同時有抑鬱、學習困難和家庭壓力的個案。相反，社區實效性試驗更接近日常服務，卻面對治療師差異、輪候、共同干預和流失，令效應較難歸因於治療本身。

If an adolescent anxiety trial recruits only adolescents without comorbidity whose parents are highly engaged, delivers manualised treatment by experts in a university clinic, and uses blinded assessment, internal validity is high, but results may not apply to community cases with depression, learning difficulties, and family stress. Conversely, a community pragmatic trial is closer to routine services but faces therapist variation, waiting times, co-interventions, and attrition, making effects harder to attribute to the treatment itself.

取捨應由決策問題決定。若要知道治療成分是否有效，先做受控功效研究；若要決定服務是否推行，則需要實效、成本、公平和實施證據。研究者可透過分層招募、記錄情境因素、預先指定亞組分析和在多個場地複製，逐步連接兩端。外部效度不是樣本看起來多樣便自動成立，而是要論證效應修飾因素在目標情境中的分佈。

The trade-off should be decided by the decision question. To learn whether treatment components work, begin with a controlled efficacy study; to decide whether a service should implement them, effectiveness, cost, equity, and implementation evidence are needed. Researchers can connect the two ends through stratified recruitment, recording contextual factors, pre-specifying subgroup analyses, and replicating across sites. External validity is not established merely because a sample looks diverse; it requires arguing how effect modifiers are distributed in the target setting.

### 詳解 5

在香港華人大學生中做橫斷面研究，首先要界定目標總體是某一大學、所有大專院校，還是某年齡層青年；只在心理學課堂招募便利樣本會限制推論。語言版本、題目文化含義、社會期許、考試季節和網上招募渠道都可能影響回答。橫斷面設計亦不能確定時間次序，壓力與睡眠的關聯可能互為因果。

For a cross-sectional study of Chinese university students in Hong Kong, first define whether the target population is one university, all tertiary institutions, or young people in an age band; recruiting a convenience sample from psychology classes limits generalisation. Language version, cultural meaning of items, social desirability, examination season, and online recruitment channels may all influence responses. A cross-sectional design also cannot establish temporal order, and associations between stress and sleep may run in both directions.

設計上應使用清楚的抽樣框或分層招募，報告回應率和樣本組成，選用經本地驗證的量表並檢查信度與因素結構。分析前指定主要假設、控制變項的理由和多重比較處理，避免在大量相關中挑選顯著者。結論應寫成特定樣本和時間點的關聯，並提出縱貫或實驗研究來檢驗因果方向。

The design should use a clear sampling frame or stratified recruitment, report response rates and sample composition, and select locally validated scales while checking reliability and factor structure. Pre-specify primary hypotheses, reasons for control variables, and handling of multiple comparisons to avoid selecting significant results from many correlations. Conclusions should be written as associations in a specific sample at a specific time, with longitudinal or experimental research proposed to test causal direction.

### 詳解 6

測量不變性是指同一量表在不同組別或時間下，題目與潛在建構的關係是否相同。若香港與海外學生的焦慮量表截距不同，即使潛在焦慮相同，觀察平均分也可能不同；若因素負荷不同，同一分數變化所代表的建構變化亦不同。因此，未檢驗不變性便比較平均分，可能把測量差異誤認為心理差異。

Measurement invariance means whether items relate to the latent construct in the same way across groups or time. If anxiety-scale intercepts differ between Hong Kong and overseas students, observed means may differ even when latent anxiety is identical; if factor loadings differ, the same score change represents different amounts of construct change. Comparing means without testing invariance may therefore mistake measurement differences for psychological differences.

實務上應先做翻譯與文化適應、認知訪談和預試，再以多組因素分析檢驗形態、度量和純量不變性，並檢查個別題目的差異功能。若只有部分不變性，可釋放少數參數並做敏感度分析，但須有實質理由。統計等值之外，還要問建構本身在不同文化中是否以相同方式被理解和表達。

In practice, begin with translation and cultural adaptation, cognitive interviews, and pilot testing, then use multi-group factor analysis to test configural, metric, and scalar invariance and examine differential item functioning. If only partial invariance holds, a few parameters may be freed with sensitivity analyses, but substantive reasons are required. Beyond statistical equivalence, ask whether the construct itself is understood and expressed in the same way across cultures.

### 詳解 7

預註冊要求研究者在見到結果前記錄假設、主要結果、樣本規則、排除標準和分析方法，令事後更改假設、挑選結果和任意加入控制變項更容易被察覺。它保護驗證性推論的錯誤率，也令讀者能分辨哪些發現是事前預測、哪些是探索所得。註冊報告更進一步在資料收集前同儕評審設計，減少只發表顯著結果的誘因。

Preregistration requires researchers to record hypotheses, primary outcomes, sampling rules, exclusion criteria, and analyses before seeing results, making post hoc hypothesis changes, outcome selection, and opportunistic control variables easier to detect. It protects error rates for confirmatory inference and lets readers distinguish prior predictions from exploratory findings. Registered reports go further by peer-reviewing the design before data collection, reducing incentives to publish only significant results.

預註冊不能自動保證問題重要、測量有效、抽樣無偏或分析模型正確；含糊的註冊亦可留下大量研究者自由度。研究者仍可偏離計劃，但應公開說明時間、理由和對結論的影響，並把未預先指定的分析標示為探索性。它的價值是透明和紀律，而不是一張免除批判的證書。

Preregistration cannot guarantee that a question is important, measurement is valid, sampling is unbiased, or the analysis model is correct; a vague registration can also leave substantial researcher degrees of freedom. Researchers may still deviate from the plan, but should disclose timing, reasons, and effects on conclusions, and label unspecified analyses as exploratory. Its value lies in transparency and discipline, not in being a certificate that exempts a study from criticism.

### 詳解 8

統計假設是模型用來計算標準誤、p 值和信心區間的條件，例如觀察獨立、殘差變異結構、函數形式和分佈形狀。它們不是研究者希望為真的口號，而是推論成立所需的近似條件。違反獨立性通常最嚴重，因為叢集或重複測量若被當作獨立資料，標準誤會被低估，顯著結果可能只是重複計算同一資訊。

Statistical assumptions are conditions a model uses to calculate standard errors, p values, and confidence intervals, such as independence of observations, residual variance structure, functional form, and distributional shape. They are not slogans researchers hope are true, but approximations required for inference to hold. Violating independence is often most serious because clustered or repeated measurements treated as independent underestimate standard errors, and significant results may merely count the same information repeatedly.

常態性偏離的影響取決於樣本量、偏態和離群值；大樣本下平均估計常較穩健，但預測區間和極端分位數仍可能受影響。變異數不同可使用 Welch 方法或穩健標準誤，非線性關係需要更合適函數形式，序位結果可用序位模型。檢查假設的目的不是尋找一個能產生顯著結果的方法，而是選擇與設計和資料生成過程相符、且事前可辯護的模型。

The impact of non-normality depends on sample size, skewness, and outliers; mean estimates are often more robust in large samples, but prediction intervals and extreme quantiles may still be affected. Unequal variances can be handled with Welch methods or robust standard errors, non-linear relationships need a more suitable functional form, and ordinal outcomes can use ordinal models. The purpose of checking assumptions is not to find a method that produces significance, but to choose a defensible model matching the design and data-generating process.

### 詳解 9

p 值描述資料在虛無模型下的罕見程度，效應量描述差異或關聯有多大；兩者回答不同問題。某治療令抑鬱量表平均多改善零點五分，即使因樣本巨大而顯著，也可能低於個案能感受到的最小重要差異。相反，罕見病研究中平均改善八分但樣本小、p 值未達門檻，信心區間可能包括重要益處，值得進一步研究而非直接否定。

A p value describes how unusual data are under a null model, whereas an effect size describes how large a difference or association is; they answer different questions. A treatment improving a depression scale by an extra half point on average may be significant because the sample is huge, yet remain below the smallest difference patients can feel. Conversely, an eight-point average improvement in a rare-condition study may miss a p-value threshold because the sample is small, while its confidence interval includes important benefit and warrants further study rather than outright dismissal.

臨床判斷還需要基線風險、反應與緩解率、傷害、負擔、成本和個案偏好。標準化效應有助跨量表比較，但原始單位更接近臨床溝通；例如把 d 轉回量表分數、功能改善或需要治療人數時，必須交代所用假設和基線。最佳報告同時提供估計、區間、原始與標準化效應，讓證據能被不同讀者使用。

Clinical judgement also needs baseline risk, response and remission rates, harms, burden, cost, and patient preferences. Standardised effects help compare across scales, but original units are closer to clinical communication; when converting d back to scale points, functional improvement, or number needed to treat, state the assumptions and baseline used. The best reports provide estimates, intervals, and both raw and standardised effects so different readers can use the evidence.

### 詳解 10

η² 等於 0.06 表示在該樣本和模型中，組別或因子所關聯的變異約佔結果總變異的百分之六。它是變異比例，不是參加者改善百分之六，也不是治療成功率，更不表示效應在臨床上必然小或大。總變異包含個體差異和測量誤差；若結果本身異質性很高，即使平均差異具臨床意義，η² 仍可能不高。

An η² of 0.06 means that, in that sample and model, variation associated with the group or factor accounts for about six percent of total outcome variation. It is a proportion of variance, not a six percent improvement for participants, not a treatment success rate, and not proof that the effect is necessarily clinically small or large. Total variation includes individual differences and measurement error; if the outcome is highly heterogeneous, η² can remain modest even when the mean difference is clinically meaningful.

解讀時應同時報告各組平均、原始差異、信心區間、偏 η² 或 ω² 等較少偏差的估計，並說明設計中其他因子如何影響分母。偏 η² 的分母只包括該效應與誤差變異，不能與一般 η² 直接混用。最後仍要回到臨床問題：平均差異是否達到最小重要差異，哪些人受益或受害，以及結果能否在目標情境複製。

Interpretation should also report group means, raw differences, confidence intervals, and less biased estimates such as partial η² or ω², while explaining how other design factors affect the denominator. Partial η² uses only that effect and error variation in its denominator and must not be mixed directly with ordinary η². Finally, return to the clinical question: whether the mean difference reaches the smallest important difference, who benefits or is harmed, and whether results can be replicated in the target setting.

## 總結：把統計放回臨床科學

PSYC7019 的核心能力，是在設計、測量、分析和推論之間保持一致。研究問題決定估計目標，估計目標決定設計與模型，結果報告則應呈現效應大小、不確定性、偏差風險和適用邊界。當你評讀一篇論文時，不要先找星號，而要先問比較是否公平、測量是否可信、樣本代表誰、區間排除了甚麼，以及結論有沒有超出證據。

The core competence of PSYC7019 is maintaining coherence among design, measurement, analysis, and inference. The research question determines the estimand, the estimand determines design and model, and reporting should present effect size, uncertainty, risk of bias, and boundaries of application. When appraising a paper, do not look for asterisks first; ask whether the comparison is fair, measurement is credible, whom the sample represents, what the interval rules out, and whether conclusions exceed the evidence.

對臨床心理學家而言，統計不是研究結束後的外加程序，而是倫理與專業判斷的一部分。低效力、選擇性報告和誇大效應會浪費參加者時間、誤導服務資源，甚至令個案接受無效或有害介入；透明設計、精確估計和謙遜推論則保護個案與公眾。你的研究計劃若能清楚說明如何平衡內部效度、建構效度和外部效度，便已開始從「做分析」走向「做科學」。

For clinical psychologists, statistics is not an add-on after research ends, but part of ethical and professional judgement. Low power, selective reporting, and exaggerated effects waste participants' time, misdirect service resources, and may expose clients to ineffective or harmful interventions; transparent design, precise estimation, and humble inference protect clients and the public. If your research proposal can explain clearly how it balances internal, construct, and external validity, it has begun moving from “doing analyses” to “doing science”.

## 參考文獻（References）

Button, K. S., Ioannidis, J. P. A., Mokrysz, C., Nosek, B. A., Flint, J., Robinson, E. S. J., & Munafò, M. R. (2013). Power failure: Why small sample size undermines the reliability of neuroscience. *Nature Reviews Neuroscience, 14*(5), 365–376.

Campbell, D. T., & Stanley, J. C. (1963). Experimental and quasi-experimental designs for research on teaching. In N. L. Gage (Ed.), *Handbook of research on teaching* (pp. 171–246). Rand McNally.

Cohen, J. (1988). *Statistical power analysis for the behavioral sciences* (2nd ed.). Lawrence Erlbaum Associates.

Cohen, J. (1994). The earth is round (p < .05). *American Psychologist, 49*(12), 997–1003.

Cronbach, L. J. (1951). Coefficient alpha and the internal structure of tests. *Psychometrika, 16*(3), 297–334.

Kuhn, T. S. (1962). *The structure of scientific revolutions*. University of Chicago Press.

Meredith, W. (1993). Measurement invariance, factor analysis and factorial invariance. *Psychometrika, 58*(4), 525–543.

Messick, S. (1995). Validity of psychological assessment: Validation of inferences from persons' responses and performances as scientific inquiry into score meaning. *American Psychologist, 50*(9), 741–749.

Nosek, B. A., Alter, G., Banks, G. C., Borsboom, D., Bowman, S. D., Breckler, S. J., Buck, S., Chambers, C. D., Chin, G., Christensen, G., Contestabile, M., Dafoe, A., Eich, E., Freese, J., Glennerster, R., Goroff, D., Green, D. P., Hesse, B., Humphreys, M., … Yarkoni, T. (2015). Promoting an open research culture. *Science, 348*(6242), 1422–1425.

Open Science Collaboration. (2015). Estimating the reproducibility of psychological science. *Science, 349*(6251), aac4716.

Popper, K. R. (1959). *The logic of scientific discovery*. Hutchinson.

Shadish, W. R., Cook, T. D., & Campbell, D. T. (2002). *Experimental and quasi-experimental designs for generalized causal inference*. Houghton Mifflin.

Wasserstein, R. L., & Lazar, N. A. (2016). The ASA's statement on p-values: Context, process, and purpose. *The American Statistician, 70*(2), 129–133.
