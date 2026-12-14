# PSYC6011 — Conceptual and Methodological Issues in Psychological Research II

> HKU | PhD/MPhil Psychology | Year 1–2 | 6 credits
> 自學路徑：BSc → MSocSc → PhD → Academic Researcher

本章是第二部分，定位為進階方法論：第一部分建立效度、測量、因果、質性與混合方法的基本詞彙，第二部分則追問當這些原則互相衝突時，研究者如何作出可辯護的取捨。重點不再是背誦設計名稱，而是辨識識別假設、測量假設與推論目標，並說明每個結論依賴哪些不可直接驗證的前提。

This chapter is Part II and is deliberately advanced: Part I establishes the basic vocabulary of validity, measurement, causation, qualitative inquiry, and mixed methods, whereas Part II asks how researchers make defensible trade-offs when those principles conflict. The emphasis is not memorising design names, but identifying identification assumptions, measurement assumptions, and inferential targets, and stating which unverifiable premises each conclusion depends on.

進階研究者的標誌，是能把一句含糊的主張拆成四個問題：目標母體是誰、estimand 是什麼，識別策略靠什麼假設，以及結果能運輸到哪個情境。若這四問答不清，再精緻的模型也只是把含糊包裝成數字；若答得清，即使設計簡單，結論的邊界也誠實可見。

The mark of an advanced researcher is the ability to decompose a vague claim into four questions: who is the target population, what is the estimand, on what assumptions does the identification strategy rest, and to which settings can the result be transported. If these are unclear, an elaborate model merely packages vagueness as numbers; if they are clear, even a simple design yields conclusions whose limits are honestly visible.

## 雙語概念對照表 Bilingual Concept Table

| English | 中文 | Advanced distinction 進階區分 |
|---|---|---|
| Estimand | 估計目標量 | 先定義要估計的量，再選估計方法 |
| Identification | 識別 | 由可觀測分佈推到因果量的邏輯橋樑 |
| Exchangeability | 可交換性 | 處理與未處理組在潛在結果上可比 |
| Positivity | 正值性 | 每層都有接受每種處理的非零機會 |
| Consistency | 一致性 | 處理版本定義清楚且觀測結果等於對應潛在結果 |
| Transportability | 可運輸性 | 效應能否搬到新母體或新情境 |
| Measurement invariance | 測量等值性 | 測量參數跨群組或跨時間是否相同 |
| Partial invariance | 部分等值性 | 容許少數參數不同，其餘仍可比 |
| Alignment | 對齊方法 | 近似等值下估計群組均值 |
| Differential item functioning | 項目功能差異 | 同能力者因群組而答題機率不同 |
| Directed acyclic graph | 有向無環圖 | 以圖形編碼因果假設 |
| Collider | 碰撞點 | 共同效應，條件化會開啟虛假路徑 |
| Instrumental variable | 工具變項 | 只經處理影響結果的外生變異來源 |
| Regression discontinuity | 迴歸不連續設計 | 利用門檻兩側的局部比較 |
| Difference-in-differences | 差異中的差異 | 利用平行趨勢假設的變化比較 |
| Sensitivity analysis | 敏感性分析 | 量化未測混淆需多強才能推翻結論 |
| Missing not at random | 非隨機缺失 | 缺失取決於未觀測值本身 |
| Multiverse analysis | 多重宇宙分析 | 系統呈現合理分析選擇的結果分佈 |
| Registered Report | 註冊報告 | 結果未知前先審查問題與方法 |
| Reflexivity | 反身性 | 研究者位置如何塑造知識生產 |
| Joint display | 聯合展示 | 把量化與質性結果並置整合的表格或圖 |
| Meta-science | 元科學 | 研究研究本身如何運作與出錯 |

上表不是詞彙表，而是檢查清單：寫方法部分時逐項問自己，論文是否已交代估計目標、識別假設、測量可比性、缺失機制與整合邏輯。博士階段的評審通常不要求完美設計，而要求作者知道自己的設計不能證明什麼。

The table is not a glossary but a checklist: when writing a Methods section, ask whether the paper has specified the estimand, identification assumptions, measurement comparability, missing-data mechanism, and integration logic. Doctoral examiners rarely demand a perfect design; they demand that authors know what their design cannot prove.

## 五個核心心智模型 Five Core Mental Models

### 心智模型 1：先定估計目標，再談方法 Mental Model 1: Estimand First, Method Second

專家先寫下「在何種母體、何種處理對比、何種結果與時間窗下，平均效應是多少」，然後才選隨機試驗、準實驗或觀察設計。Shadish (2002) 等人把效度威脅系統化，提醒我們設計服務推論，而非推論遷就現成數據。沒有 estimand，中介、調節與共變項調整都無從判斷對錯。

Experts first write down the average effect for which population, which treatment contrast, which outcome, and which time window, and only then choose a trial, quasi-experiment, or observational design. Shadish (2002) and colleagues systematised validity threats to remind us that design serves inference, not that inference should accommodate whatever data happen to exist. Without an estimand, mediation, moderation, and covariate adjustment cannot be judged right or wrong.

平均處理效應可用潛在結果寫成下式，其中每個個體只有一個潛在結果被觀測，另一個永遠缺失，這正是因果推論的根本困難。隨機化使兩組在期望上可交換，觀察研究則必須靠假設與設計去逼近可交換性。

The average treatment effect can be written with potential outcomes as below, where each person reveals only one potential outcome and the other is forever missing — the fundamental problem of causal inference. Randomisation makes groups exchangeable in expectation, whereas observational research must approach exchangeability through assumptions and design.

$$ \tau = E[Y(1)-Y(0)] $$

$$ Y = A\,Y(1) + (1-A)\,Y(0) $$

進階含義是：調整變項不是越多越好。調整混淆因子可減少偏差，調整中介會阻斷部分效應，調整碰撞點會製造偏差，調整處理的後果會扭曲總效應。因此共變項清單必須由因果圖與時間順序辯護，不能由逐步迴歸或顯著性挑選。

The advanced implication is that more adjustment is not better. Adjusting for a confounder reduces bias, adjusting for a mediator blocks part of the effect, adjusting for a collider creates bias, and adjusting for a consequence of treatment distorts the total effect. Covariate sets must therefore be defended by a causal graph and temporal ordering, not selected by stepwise regression or significance.

```mermaid
flowchart TD
    A["Research question 研究問題"] --> B["Estimand 估計目標量"]
    B --> C["Target population 目標母體"]
    B --> D["Treatment contrast 處理對比"]
    B --> E["Outcome and timing 結果與時間"]
    C --> F["Identification strategy 識別策略"]
    D --> F
    E --> F
    F --> G["Estimator and uncertainty 估計與不確定性"]
    G --> H["Transportability claim 可運輸性主張"]
```

### 心智模型 2：識別假設即結論的價格 Mental Model 2: Identification Assumptions Are the Price of a Conclusion

每種進階設計都用一組假設換取因果解讀：工具變項要求排除限制，迴歸不連續只給門檻附近的局部效應，差異中的差異要求平行趨勢，傾向分數要求條件可交換性與重疊。Pearl (2009) 的因果圖語言與 Rubin 的潛在結果框架表面不同，實質都在迫使研究者把假設寫明。

Every advanced design buys a causal interpretation with a set of assumptions: instrumental variables require an exclusion restriction, regression discontinuity yields only a local effect near the cutoff, difference-in-differences requires parallel trends, and propensity scores require conditional exchangeability and overlap. The graphical language of Pearl (2009) and Rubin's potential-outcomes framework look different, but both force researchers to state assumptions explicitly.

傾向分數是給定共變項下接受處理的機率，配對或加權後仍須檢查平衡與重疊，不能只報告模型顯著。更重要的是，它只能平衡已測變項；未測混淆不會因配對而消失，所以敏感性分析是結論的一部分，而非附錄裝飾。

The propensity score is the probability of treatment given covariates, and after matching or weighting one must still check balance and overlap rather than merely reporting model significance. Crucially, it balances only measured variables; unmeasured confounding does not vanish through matching, so sensitivity analysis is part of the conclusion, not appendix decoration.

$$ e(X)=P(A=1\mid X) $$

$$ \text{IPW weight}=\frac{A}{e(X)}+\frac{1-A}{1-e(X)} $$

Bradford Hill (1965) 的考量至今仍有用，但應理解為證據評估的面向，而非逐項打勾的證明程序。強度、一致性、時序與梯度能提高可信度，卻不能替代識別策略；同樣，單一隨機試驗也不能自動解決依從性、流失、測量與運輸問題。

The considerations of Hill (1965) remain useful, but they should be read as dimensions for appraising evidence, not a tick-box proof procedure. Strength, consistency, temporality, and gradient can raise credibility without replacing an identification strategy; likewise, a single randomised trial does not automatically solve adherence, attrition, measurement, or transport problems.

```mermaid
flowchart LR
    A["Design 設計"] --> B["Assumption 假設"]
    B --> C["What it buys 換得什麼"]
    B --> D["How it can fail 如何失敗"]
    D --> E["Diagnostic 診斷"]
    D --> F["Sensitivity analysis 敏感性分析"]
    E --> G["Bounded claim 有邊界的主張"]
    F --> G
```

### 心智模型 3：測量可比性先於群組比較 Mental Model 3: Measurement Comparability Before Group Comparison

跨文化、跨語言、跨性別或跨時間比較均值前，必須先問量表是否以同一方式測量同一構念。Vandenberg (2000) 與 Lance 的回顧，以及 Cheung (2002) 與 Rensvold 對因素等值檢驗的討論，奠定了組態、單位、尺度與嚴格等值的階梯；Chen (2008) 則提醒，等值不足可製造虛假的文化差異。

Before comparing means across cultures, languages, genders, or time, one must ask whether the scale measures the same construct in the same way. The review by Vandenberg (2000) and Lance, and the discussion of factorial invariance testing by Cheung (2002) and Rensvold, established the ladder of configural, metric, scalar, and strict invariance; Chen (2008) warned that insufficient invariance can manufacture spurious cultural differences.

進階實務很少全有或全無：部分等值容許少數截距或負荷不同，前提是其餘錨點足夠且放寬有實質理由；對齊方法在多群組近似等值下估計均值；項目反應理論則以項目功能差異定位問題題目。關鍵是報告哪個比較被許可：單位等值支持關係比較，尺度等值才支持潛在均值比較。

Advanced practice is rarely all-or-none: partial invariance allows a few intercepts or loadings to differ provided enough anchors remain and freeing them is substantively justified; alignment estimates means under approximate invariance across many groups; item response theory locates problematic items through differential item functioning. The key is to report which comparison is licensed: metric invariance supports comparing relationships, whereas scalar invariance is needed for latent mean comparison.

測量模型可寫成下式：觀測分數由截距、負荷、潛在構念與誤差組成。截距跨群組不同，意味同等構念水平者期望分數不同，均值差便混入測量偏差；負荷不同，則構念單位本身不一致。

The measurement model can be written as below: an observed score comprises an intercept, a loading, the latent construct, and error. If intercepts differ across groups, people at the same construct level have different expected scores and mean differences absorb measurement bias; if loadings differ, the unit of the construct itself is inconsistent.

$$ Y_{ijg}=\tau_{jg}+\lambda_{jg}\eta_{ig}+\varepsilon_{ijg} $$

縱貫研究還要面對反應轉移：治療後患者對「嚴重焦慮」的內在標準改變，分數變化可能混合真實改變與尺度重校準。此時回顧式前測、錨定情境或質性訪談能幫助分辨，而非只靠前後差的顯著性。

Longitudinal research also faces response shift: after therapy, a patient's internal standard for severe anxiety may change, so score change can mix genuine change with scale recalibration. Retrospective pre-tests, anchoring vignettes, or qualitative interviews can help separate these, rather than relying only on the significance of a pre–post difference.

```mermaid
flowchart TD
    A["Configural 組態等值"] --> B["Metric 單位等值"]
    B --> C["Scalar 尺度等值"]
    C --> D["Strict 嚴格等值"]
    B --> E["Compare relationships 比較關係"]
    C --> F["Compare latent means 比較潛在均值"]
    B -.-> G["Partial invariance 部分等值"]
    C -.-> G
    G --> H["Anchors and justification 錨點與理由"]
```

### 心智模型 4：質性嚴格性來自範式一致性 Mental Model 4: Qualitative Rigor as Paradigm Coherence

Lincoln (1985) 與 Guba 的可信度、可轉移性、可靠性與可確認性，適合自然主義探究；Tracy (2010) 的八項品質準則把嚴格性、真誠、共鳴與倫理並列；Tong (2007) 等人的 COREQ 則改善訪談與焦點團體報告。進階錯誤是把清單當儀式：做了成員檢核不等於可信，寫了反身性段落不等於已處理權力關係。

The credibility, transferability, dependability, and confirmability of Lincoln (1985) and Guba suit naturalistic inquiry; the eight quality criteria of Tracy (2010) place rigor alongside sincerity, resonance, and ethics; and the COREQ guidance of Tong (2007) and colleagues improves reporting of interviews and focus groups. The advanced error is treating checklists as ritual: doing member checking does not guarantee credibility, and writing a reflexivity paragraph does not mean power relations have been addressed.

不同質性取向有不同知識論：詮釋現象學分析追問生活經驗的意義建構，反思性主題分析承認主題由研究者詮釋生成，紮根理論要求理論抽樣與持續比較，批判實在論則區分經驗、事件與生成機制。嚴格性首先是問題、範式、抽樣、分析與主張形式互相一致。

Qualitative approaches carry different epistemologies: interpretative phenomenological analysis asks how lived experience is made meaningful, reflexive thematic analysis acknowledges that themes are generated through researcher interpretation, grounded theory requires theoretical sampling and constant comparison, and critical realism distinguishes experiences, events, and generative mechanisms. Rigor is first coherence among question, paradigm, sampling, analysis, and the form of claim.

因此「主題浮現」這類說法在反思性取向下不恰當，因為它掩蓋研究者的詮釋勞動；「飽和」也不能機械套用到所有設計。博士論文應交代編碼決策、負向個案、審計軌跡與研究者位置如何具體影響了某個詮釋選擇。

Thus language such as themes emerging is inappropriate within a reflexive approach because it conceals the researcher's interpretative labour, and saturation cannot be mechanically applied to every design. A doctoral thesis should show coding decisions, negative cases, an audit trail, and how researcher position concretely shaped a particular interpretative choice.

```mermaid
flowchart TD
    A["Paradigm 範式"] --> B["Question form 問題形式"]
    B --> C["Sampling logic 抽樣邏輯"]
    C --> D["Analysis 分析"]
    D --> E["Claim form 主張形式"]
    A --> F["Quality criteria 品質準則"]
    F --> E
    G["Reflexivity 反身性"] --> D
    G --> E
```

### 心智模型 5：整合與透明度是推論的一部分 Mental Model 5: Integration and Transparency as Part of Inference

Creswell (2017) 與 Plano Clark 的混合方法設計，以及 Johnson (2004) 與 Onwuegbuzie 的實用主義論證，核心不在同時做兩種研究，而在整合點產生單一方法得不到的推論。Greene (1989) 等人區分聚合、互補、發展、啟動與擴展等目的，至今仍可檢查整合是否名實相符。

The mixed-methods designs of Creswell (2017) and Plano Clark, and the pragmatist argument of Johnson (2004) and Onwuegbuzie, are not about merely doing two studies at once, but about producing at the point of integration an inference neither strand could yield alone. The purposes distinguished by Greene (1989) and colleagues — triangulation, complementarity, development, initiation, and expansion — still test whether integration matches its label.

透明度同樣不是行政手續：預註冊限制事後假設冒充先驗假設，註冊報告把審查提前到結果未知之時，開放數據與程式碼容許複核，多重宇宙分析呈現合理選擇下結果如何漂移。這些做法改變的是證據的校準，而非只改變論文外觀。

Transparency is likewise not administration: preregistration limits post hoc hypotheses masquerading as a priori ones, Registered Reports move review to before results are known, open data and code permit checking, and multiverse analysis shows how results drift across reasonable choices. These practices change the calibration of evidence, not merely the appearance of a paper.

當量化與質性結果不一致時，進階做法不是選邊站，而是把不一致當發現：可能是測量構念不同、子群體經驗被平均掩蓋、實施品質不一，或理論機制只在特定情境成立。聯合展示應並置結果、解釋與下一步檢驗。

When quantitative and qualitative findings diverge, the advanced move is not to pick a side but to treat divergence as a finding: constructs may differ, subgroup experience may be hidden by averages, implementation quality may vary, or a mechanism may operate only in particular contexts. A joint display should juxtapose findings, interpretation, and the next test.

```mermaid
flowchart LR
    A["Quantitative strand 量化線"] --> C["Integration point 整合點"]
    B["Qualitative strand 質性線"] --> C
    C --> D["Convergence 聚合"]
    C --> E["Complementarity 互補"]
    C --> F["Divergence 分歧"]
    F --> G["New explanation or test 新解釋或新檢驗"]
    D --> H["Meta-inference 元推論"]
    E --> H
    G --> H
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：隨機對照試驗是否為因果證據的金標準 Fundamental Disagreement 1: Are Randomised Trials the Gold Standard for Causal Evidence?

支持金標準的一方最強論證是：隨機化在期望上同時平衡已測與未測混淆因子，這是其他設計無法保證的；若問題是某干預的平均效應，且干預可定義、可倫理地分配，隨機試驗給出最透明的識別。臨床指引因此合理地給予高品質試驗較大權重。

The strongest argument for gold-standard status is that randomisation balances measured and unmeasured confounders in expectation, which no other design can guarantee; if the question concerns the average effect of a definable intervention that can be ethically assigned, a randomised trial offers the most transparent identification. Clinical guidelines therefore reasonably give high-quality trials greater weight.

反方最強論證是：試驗的內部效度不自動換來外部效度或機制理解。樣本高度篩選、治療版本受控、依從性被監測、結果期短時，效應可能無法運輸到常規服務；對不可隨機的暴露、罕見傷害或長期發展問題，目標試驗模擬、自然實驗與縱貫設計反而更切題。

The strongest opposing argument is that internal validity does not automatically buy external validity or mechanistic understanding. With highly selected samples, controlled treatment versions, monitored adherence, and short follow-up, effects may not transport to routine services; for non-randomisable exposures, rare harms, or long-term developmental questions, target-trial emulation, natural experiments, and longitudinal designs may be more apt.

成熟立場是按 estimand 排證據等級，而非按設計標籤。先問要估計什麼，再問哪種設計的假設在此情境最可信，並用不同假設的設計三角驗證；若多種識別策略指向相近結論，信心來自假設多樣性，而非單一設計的皇冠。

The mature position ranks evidence by estimand, not by design label. Ask first what is to be estimated, then which design's assumptions are most credible in this setting, and triangulate across designs with different assumptions; if several identification strategies converge, confidence comes from diversity of assumptions rather than the crown of a single design.

### 根本分歧 2：質性研究應追求接近真實，還是理解建構的意義 Fundamental Disagreement 2: Should Qualitative Research Approximate Truth or Understand Constructed Meaning?

後實證主義一方認為，訪談與觀察雖有詮釋成分，仍指向可被更好或更差地把握的經驗與機制，因此三角驗證、負向個案與成員檢核能減少誤讀。這種立場便於質性結果與量化結果對話，也便於服務改進。

The post-positivist side holds that interviews and observations, though interpretative, still point to experiences and mechanisms that can be grasped better or worse, so triangulation, negative cases, and member checking can reduce misreading. This stance facilitates dialogue between qualitative and quantitative findings and supports service improvement.

建構主義一方認為，意義在訪談互動與文化語言中生成，研究者不是中立記錄者；要求「接近真實」會把一種知識論強加於另一種，並掩蓋權力與位置。此時品質在於詮釋的深度、透明度、共鳴與倫理，而非與某個外在真相的距離。

The constructivist side holds that meaning is generated within interview interaction and cultural language, and the researcher is not a neutral recorder; demanding approximation to truth imposes one epistemology on another and conceals power and position. Quality then lies in interpretative depth, transparency, resonance, and ethics, not distance from an external truth.

可操作的裁決不是折衷口號，而是範式一致性檢查：論文宣稱的知識論、抽樣邏輯、分析語言與結論動詞必須一致。用建構主義抽樣卻寫「發現客觀主題」，或用後實證主義準則評審反思性研究，都是範疇錯誤。

The workable adjudication is not a compromise slogan but a paradigm-coherence check: declared epistemology, sampling logic, analytic language, and the verbs of the conclusions must align. Claiming to discover objective themes from constructivist sampling, or judging reflexive research by post-positivist criteria, is a category error.

### 根本分歧 3：開放科學是修復誠信，還是過度規範 Fundamental Disagreement 3: Does Open Science Repair Integrity or Over-Regulate?

支持一方指出，發表偏差、選擇性報告與分析彈性會系統性誇大效應，預註冊、註冊報告、開放材料與數據能把事後選擇變得可見。臨床試驗註冊尤其重要，因為未註冊的結果切換會誤導治療決策與統合分析。

Supporters note that publication bias, selective reporting, and analytic flexibility systematically exaggerate effects, while preregistration, Registered Reports, and open materials and data make post hoc choices visible. Clinical trial registration matters especially because unregistered outcome switching misleads treatment decisions and meta-analysis.

批評一方指出，探索性研究、質性研究與理論建構本就需要迭代，僵硬預註冊可能懲罰正當學習；開放數據在臨床與弱勢群體研究中涉及再識別風險；行政負擔若無資源配套，會加劇機構間不平等。規範若只獎勵形式，還可能催生敷衍合規。

Critics note that exploratory research, qualitative inquiry, and theory building legitimately require iteration, so rigid preregistration may penalise genuine learning; open data in clinical and vulnerable-population research carries re-identification risk; and administrative burden without resourcing can widen institutional inequality. Rules that reward form alone may also breed perfunctory compliance.

區分確認性與探索性主張可化解多數張力：確認性主張要預先鎖定，探索性發現要標明並以新數據檢驗，敏感數據用受控存取而非全有全無。透明度的目標是校準讀者信心，不是消滅研究判斷。

Distinguishing confirmatory from exploratory claims dissolves much of the tension: confirmatory claims are locked in advance, exploratory findings are labelled and tested on new data, and sensitive data use controlled access rather than all-or-none openness. The goal of transparency is calibrating reader confidence, not eliminating research judgement.

## 十個深度問題 Ten Deep Questions

1. **深度問題**：內部效度與外部效度為何不是零和關係？請舉一個同時提高兩者的設計改動。
   **Deep question**: Why are internal and external validity not zero-sum? Give a design change that improves both.
2. **深度問題**：尺度等值不成立但單位等值成立時，哪些跨群組比較仍可做，哪些不可做？
   **Deep question**: When scalar invariance fails but metric invariance holds, which cross-group comparisons remain licensed and which do not?
3. **深度問題**：橫斷面中介分析為何常高估機制證據？縱貫設計還需哪些假設？
   **Deep question**: Why does cross-sectional mediation often overstate mechanistic evidence, and what further assumptions does a longitudinal design need?
4. **深度問題**：統計控制與因果控制有何不同？請以碰撞點為例說明。
   **Deep question**: How does statistical control differ from causal control? Illustrate with a collider.
5. **深度問題**：傾向分數配對後平衡良好，為何仍不能宣稱已排除混淆？
   **Deep question**: Why does good balance after propensity-score matching still not license a claim that confounding is eliminated?
6. **深度問題**：生態效度與外部效度有何區別？實驗室任務可以高生態效度而低外部效度嗎？
   **Deep question**: How does ecological validity differ from external validity, and can a laboratory task be high on one and low on the other?
7. **深度問題**：紮根理論、詮釋現象學分析與反思性主題分析在抽樣與主張上有何根本不同？
   **Deep question**: How do grounded theory, interpretative phenomenological analysis, and reflexive thematic analysis differ fundamentally in sampling and claims?
8. **深度問題**：混合方法何時只是並置而非整合？請提出可檢查的整合證據。
   **Deep question**: When is mixed methods mere juxtaposition rather than integration, and what checkable evidence of integration would you require?
9. **深度問題**：缺失非隨機時，多重插補與完整個案分析各自依賴什麼假設？
   **Deep question**: Under missing-not-at-random data, what assumptions do multiple imputation and complete-case analysis each rely on?
10. **深度問題**：預註冊如何改變一個顯著結果的證據價值？探索性結果應如何報告？
    **Deep question**: How does preregistration change the evidential value of a significant result, and how should exploratory findings be reported?

以上問題的共同點，是答案必須包含條件句：若假設成立則可主張什麼，若不成立則結論如何收縮。只給定義而不給邊界條件，屬於死記；能指出診斷、反例與補救，才是博士層次理解。

The common thread is that answers must contain conditionals: what may be claimed if an assumption holds, and how the conclusion shrinks if it does not. Definitions without boundary conditions are memorisation; naming diagnostics, counterexamples, and remedies is doctoral-level understanding.

## 五個深度探討 Five Deep Dives

### Deep Dive 1：因果圖、碰撞點與調整集 Deep Dive 1: Causal Graphs, Colliders, and Adjustment Sets

因果圖把「控制所有相關變項」的直覺推翻。混淆因子是處理與結果的共同原因，調整它阻斷後門路徑；中介位於因果路徑上，調整它改變 estimand；碰撞點是兩個變項的共同效應，本來阻斷路徑，條件化反而開啟路徑，製造本不存在的關聯。

Causal graphs overturn the intuition to control for everything correlated. A confounder is a common cause of treatment and outcome, and adjusting for it blocks a back-door path; a mediator lies on the causal path, and adjusting for it changes the estimand; a collider is a common effect of two variables, normally blocking a path, but conditioning on it opens the path and creates association where none existed.

臨床例子是只分析已求助者：求助同時受症狀嚴重度與求助意願影響，於是在求助樣本內兩者可能呈負相關，即使在母體中無關。這解釋了為何臨床樣本的相關結構不能直接推廣到社區，也提醒取樣本身就是條件化。

A clinical example is analysing only help-seekers: help-seeking is influenced by both symptom severity and willingness to seek help, so within the help-seeking sample the two may appear negatively related even if unrelated in the population. This explains why correlational structure in clinical samples does not transport directly to the community, and reminds us that sampling itself is conditioning.

實務流程是先畫圖、標時間順序、選調整集、再做估計，並報告未調整與調整結果的差異來源。若圖中有未測混淆，應做敏感性分析或尋找工具變項、負向對照，而非假裝迴歸已解決。

The practical workflow is to draw the graph, mark temporal order, choose an adjustment set, then estimate, and report why adjusted and unadjusted results differ. If unmeasured confounding remains in the graph, use sensitivity analysis or seek an instrumental variable or negative control, rather than pretending regression has solved it.

```mermaid
flowchart LR
    C["Confounder 混淆因子"] --> A["Treatment 處理"]
    C --> Y["Outcome 結果"]
    A --> M["Mediator 中介"] --> Y
    A --> S["Selection / collider 選擇或碰撞點"]
    Y --> S
```

### Deep Dive 2：中介、調節與機制證據 Deep Dive 2: Mediation, Moderation, and Mechanistic Evidence

中介回答效應經何路徑傳遞，調節回答效應對誰或在何條件下較大，兩者不可互換。總效應可分解為直接與間接部分，但分解的因果解讀要求處理與中介、中介與結果之間無未測混淆，且無處理引發的中介—結果混淆，這些假設比總效應更強。

Mediation asks through which pathway an effect travels, moderation asks for whom or under what conditions it is larger, and the two are not interchangeable. A total effect can be decomposed into direct and indirect parts, but a causal reading of that decomposition requires no unmeasured treatment–mediator or mediator–outcome confounding and no treatment-induced mediator–outcome confounder — stronger assumptions than for the total effect.

橫斷面數據同時測量處理、中介與結果，時間順序靠理論宣稱，間接效應很容易吸收反向因果與共同方法變異。較強設計包括縱貫測量、操縱中介的實驗、或多研究鏈：先證明處理改變中介，再證明改變中介改變結果。

Cross-sectional data measure treatment, mediator, and outcome together, so temporal order rests on theoretical assertion and the indirect effect readily absorbs reverse causation and common-method variance. Stronger designs include longitudinal measurement, experiments that manipulate the mediator, or a chain of studies showing first that treatment changes the mediator and then that changing the mediator changes the outcome.

$$ c = c' + ab $$

$$ \text{Indirect effect}=a \times b $$

調節分析則要預先指定子群體與方向，報告交互作用而非只比較各組顯著性，並警惕多重子群體搜尋。平均效應為零可能掩蓋方向相反的子群體效應，也可能只是噪音；區分兩者靠預註冊、功效與複製。

Moderation analysis should pre-specify subgroups and direction, report the interaction rather than merely comparing significance within groups, and guard against multiple subgroup searching. A zero average effect may hide opposite subgroup effects or may be noise; preregistration, power, and replication distinguish the two.

### Deep Dive 3：縱貫模型、缺失數據與測量誤差 Deep Dive 3: Longitudinal Models, Missing Data, and Measurement Error

縱貫設計的價值在分離個體間差異與個體內變化：長期焦慮較高的人睡眠較差，不等於某人焦慮上升的週睡眠變差。隨機截距交叉延遲模型等進階模型正為此區分而設，但模型複雜度不能補救測量等值不足或時間間隔與因果過程不匹配。

The value of longitudinal design is separating between-person differences from within-person change: people with chronically higher anxiety sleeping worse does not imply that in weeks when a person's anxiety rises, sleep worsens. Advanced models such as the random-intercept cross-lagged panel model exist for this distinction, but model complexity cannot rescue weak measurement invariance or a time lag mismatched to the causal process.

缺失數據要先分機制：完全隨機缺失最寬容，隨機缺失表示缺失可由已觀測資料解釋，非隨機缺失表示缺失取決於未觀測值本身。多重插補與全資訊最大概似在隨機缺失下有效；非隨機缺失需要選擇模型、模式混合模型或敏感性參數，並承認結論依賴不可驗證假設。

Missing data require naming the mechanism first: missing completely at random is most forgiving, missing at random means missingness is explained by observed data, and missing not at random means it depends on the unobserved values themselves. Multiple imputation and full-information maximum likelihood work under missing at random; missing not at random requires selection models, pattern-mixture models, or sensitivity parameters, with acknowledgement that conclusions rest on unverifiable assumptions.

測量誤差會衰減關聯、扭曲中介路徑，並在多變項模型中把效應轉移到測量較準的變項。潛在變項模型、信度校正與多方法測量能緩解，但前提是測量模型正確；把誤差「模型化」不等於誤差消失。

Measurement error attenuates associations, distorts mediation paths, and in multivariable models shifts effects toward better-measured variables. Latent-variable models, reliability correction, and multi-method measurement can help, provided the measurement model is correct; modelling error is not the same as eliminating it.

```mermaid
flowchart TD
    A["Missingness 缺失"] --> B["MCAR 完全隨機"]
    A --> C["MAR 隨機缺失"]
    A --> D["MNAR 非隨機缺失"]
    C --> E["Multiple imputation 多重插補"]
    C --> F["FIML 全資訊最大概似"]
    D --> G["Sensitivity parameters 敏感性參數"]
    D --> H["Pattern-mixture 模式混合"]
    G --> I["Range of conclusions 結論範圍"]
    H --> I
```

### Deep Dive 4：複製危機、效應膨脹與元分析 Deep Dive 4: Replication, Effect Inflation, and Meta-Analysis

當研究功效低、分析彈性高、發表偏好顯著結果時，已發表效應會系統性膨脹，後續研究即使設計良好也會「複製失敗」。這不必然表示原效應為零，而表示原估計不可靠；用原效應做功效分析還會把膨脹傳給下一代研究。

When studies are underpowered, analytic flexibility is high, and publication favours significant results, published effects are systematically inflated, so later well-designed studies appear to fail to replicate. This does not necessarily mean the original effect is zero, but that the original estimate is unreliable; powering new studies on it propagates inflation to the next generation.

元分析若只平均已發表研究，會把發表偏差一起平均；進階做法包括搜尋未發表研究、檢查小樣本效應、選擇模型、預註冊元分析，以及區分平均效應與預測區間。異質性不是麻煩，而是提示效應可能隨母體、劑量或測量而變。

A meta-analysis that averages only published studies averages publication bias along with them; advanced practice includes searching for unpublished work, examining small-study effects, selection models, preregistered meta-analysis, and distinguishing the average effect from a prediction interval. Heterogeneity is not a nuisance but a signal that effects may vary by population, dose, or measurement.

$$ \hat{\theta}=\frac{\sum w_i\hat{\theta}_i}{\sum w_i} $$

博士層次的文獻回顧因此要評價證據生成過程：每項研究的識別、測量、功效、預註冊與選擇壓力，而非只數支持與反對的票數。票數法在偏差系統化時尤其誤導。

A doctoral literature review therefore appraises the evidence-generating process: each study's identification, measurement, power, preregistration, and selection pressures, rather than counting votes for and against. Vote counting is especially misleading when bias is systematic.

### Deep Dive 5：混合方法整合的實作 Deep Dive 5: Doing Mixed-Methods Integration in Practice

整合可發生在設計、方法、分析與詮釋四層：解釋性順序設計用質性追蹤量化異常值，探索性順序設計用質性發展量表再量化驗證，聚合設計把兩線結果並置比較，嵌入設計在試驗內加入過程評估。設計名稱必須對應實際整合點，否則只是標籤。

Integration can occur at design, methods, analysis, and interpretation levels: explanatory sequential designs use qualitative work to follow up quantitative outliers, exploratory sequential designs develop a scale qualitatively then validate it quantitatively, convergent designs juxtapose the two strands, and embedded designs add process evaluation within a trial. The design name must match the actual integration point or it is only a label.

以香港華人對心理治療態度的研究為例：問卷可估計污名、面子顧慮與求助意向的關聯，訪談可揭示「面子」在家庭、職場與診所情境中的不同含義。若訪談顯示面子主要是保護家人而非自我形象，量化構念便需要修訂，這正是發展與啟動目的的整合價值。

Consider attitudes toward psychological therapy among Hong Kong Chinese residents: a survey can estimate associations among stigma, face concerns, and help-seeking intention, while interviews can reveal different meanings of face across family, workplace, and clinic contexts. If interviews show face is mainly about protecting family rather than self-image, the quantitative construct needs revision — exactly the integrative value of development and initiation purposes.

報告時用聯合展示列出量化結果、質性結果、整合推論與未解分歧，並說明抽樣如何連接兩線，例如從問卷高污名但已求助者中抽訪談對象。沒有連接抽樣與聯合展示的混合方法，很難說服評審整合真的發生。

Report with a joint display listing quantitative findings, qualitative findings, the integrative inference, and unresolved divergence, and explain how sampling connects the strands, for example interviewing survey respondents with high stigma who nevertheless sought help. Without connected sampling and a joint display, a mixed-methods claim struggles to convince examiners that integration actually happened.

```mermaid
flowchart TD
    A["Survey 量化問卷"] --> B["Joint display 聯合展示"]
    C["Interviews 質性訪談"] --> B
    B --> D["Meta-inference 元推論"]
    B --> E["Divergence to resolve 待解分歧"]
    E --> F["Revised construct 修訂構念"]
    F --> A
```

## 深度問題詳解 Detailed Solutions

### 詳解 1：內部與外部效度不是零和

提高內部效度的手段常縮窄樣本與情境，因而看似必然犧牲外部效度，但這是設計選擇而非邏輯必然。把招募擴到多個真實診所、同時保留隨機化與盲法結果評估，既減少選擇與測量偏差，又讓樣本更接近服務母體，兩種效度同時改善。

Means of raising internal validity often narrow samples and settings, so sacrificing external validity looks inevitable, but this is a design choice rather than a logical necessity. Recruiting across several real clinics while retaining randomisation and blinded outcome assessment reduces selection and measurement bias and brings the sample closer to the service population, improving both validities together.

另一個例子是預先指定運輸分析：報告試驗樣本與目標母體在效應修飾因子上的分佈差異，並以加權或標準化估計目標母體效應。此時外部效度不是含糊宣稱，而是可檢查的計算與假設清單。

Another example is pre-specifying a transport analysis: report how the trial sample and target population differ on effect modifiers, and estimate the target-population effect by weighting or standardisation. External validity then becomes a checkable computation with an assumption list, not a vague claim.

### 詳解 2：等值層次決定可比什麼

單位等值表示因素負荷跨群組相等，構念單位一致，因此潛在變項之間的迴歸或相關可比較。尺度等值不成立表示截距不同，同等構念水平者的期望分數不同，潛在均值差會混入題目偏差，故不可直接宣稱某群組憂鬱較高。

Metric invariance means factor loadings are equal across groups and the construct unit is consistent, so regressions or correlations among latent variables can be compared. Failure of scalar invariance means intercepts differ and people at the same construct level have different expected scores, so latent mean differences absorb item bias and one cannot directly claim a group is more depressed.

補救包括部分尺度等值、對齊方法、刪除或修訂偏差題目，並以質性認知訪談理解截距差異的來源。報告必須寫明放寬了哪些參數、錨點是否足夠、結論對放寬選擇是否穩健。

Remedies include partial scalar invariance, alignment, removing or revising biased items, and using qualitative cognitive interviews to understand why intercepts differ. Reports must state which parameters were freed, whether anchors suffice, and whether conclusions are robust to those choices.

### 詳解 3：橫斷面中介的弱點

橫斷面中介同時測量三個變項，統計上的間接效應顯著只表示共變結構與理論模型相容，不表示時間順序或因果傳遞成立。反向模型、共同原因與共同方法變異都可能產生同樣顯著的間接效應。

Cross-sectional mediation measures all three variables together, so a significant statistical indirect effect shows only that the covariance structure is compatible with the theoretical model, not that temporal order or causal transmission holds. Reverse models, common causes, and common-method variance can all produce an equally significant indirect effect.

縱貫設計至少要讓處理、中介、結果依序測量，控制基線，並處理中介—結果混淆；更強證據來自操縱中介或多研究鏈。即使如此，敏感性分析仍應量化未測混淆需多強才能解釋掉間接效應。

A longitudinal design should at least measure treatment, mediator, and outcome in sequence, control baselines, and address mediator–outcome confounding; stronger evidence comes from manipulating the mediator or a chain of studies. Even then, sensitivity analysis should quantify how strong unmeasured confounding would need to be to explain away the indirect effect.

### 詳解 4：統計控制不等於因果控制

統計控制只是把變項放入模型或分層，是否減少偏差取決於該變項在因果圖中的位置。控制混淆因子有益，控制中介改變問題，控制碰撞點製造偏差；三者在迴歸輸出中看起來同樣是「已調整」。

Statistical control merely puts a variable in a model or stratum; whether it reduces bias depends on that variable's position in the causal graph. Controlling a confounder helps, controlling a mediator changes the question, and controlling a collider creates bias; all three look identical as adjusted in regression output.

以只分析住院者為例，住院是疾病嚴重度與求助資源的共同效應，條件化後兩者在樣本內產生虛假關聯。解法是先畫圖再選調整集，並把取樣限制視為條件化的一部分。

Analysing only hospitalised patients illustrates this: hospitalisation is a common effect of illness severity and help-seeking resources, and conditioning on it creates a spurious association within the sample. The remedy is to draw the graph before choosing an adjustment set and to treat sampling restrictions as part of conditioning.

### 詳解 5：傾向分數的邊界

傾向分數配對或加權能平衡已測共變項，前提是模型設定合理、重疊充足、平衡診斷良好。它不能平衡未測變項，也不能修正處理定義含糊、測量誤差或處理後變項被誤納入模型的問題。

Propensity-score matching or weighting can balance measured covariates provided the model is well specified, overlap is adequate, and balance diagnostics are good. It cannot balance unmeasured variables, nor fix a vague treatment definition, measurement error, or mistakenly including post-treatment variables in the model.

因此報告應包括重疊圖、平衡表、有效樣本量、估計目標是全體平均還是處理組平均，以及未測混淆敏感性分析。平衡良好是必要條件，不是因果證明。

Reports should therefore include overlap plots, balance tables, effective sample size, whether the estimand is the average effect in the whole population or in the treated, and sensitivity analysis for unmeasured confounding. Good balance is necessary, not a causal proof.

### 詳解 6：生態效度與外部效度

生態效度指任務、刺激與情境是否捕捉真實生活中的心理過程，外部效度指結論能否推廣到其他人、地點與時間。一個高度逼真的虛擬實境社交任務可能生態效度高，但樣本只是單一大學學生，外部效度仍低。

Ecological validity concerns whether tasks, stimuli, and settings capture psychological processes as they occur in real life, whereas external validity concerns whether conclusions generalise to other people, places, and times. A highly realistic virtual-reality social task may be ecologically valid while its single-university student sample keeps external validity low.

反之，大型代表性調查外部效度高，但以單題自評測量複雜構念，生態與建構效度可能弱。進階設計要分別辯護三者，不能用一個「效度高」概括。

Conversely, a large representative survey may have high external validity while a single self-report item for a complex construct leaves ecological and construct validity weak. Advanced designs defend each separately rather than summarising with a single claim of high validity.

### 詳解 7：三種質性取向的差異

紮根理論以理論抽樣與持續比較發展解釋性理論，抽樣由新浮現的類別驅動，主張是關於過程的理論命題。詮釋現象學分析以小而同質的樣本深描生活經驗，主張是意義詮釋而非母體推論。

Grounded theory develops explanatory theory through theoretical sampling and constant comparison, with sampling driven by emerging categories and claims framed as theoretical propositions about process. Interpretative phenomenological analysis uses small homogeneous samples to describe lived experience in depth, with claims framed as interpretations of meaning rather than population inference.

反思性主題分析跨資料集建構模式，承認研究者詮釋是資源而非污染，品質在反身性與詮釋深度。把三者混寫成「主題分析加飽和加成員檢核」，通常表示範式未想清楚。

Reflexive thematic analysis constructs patterns across a dataset and treats researcher interpretation as a resource rather than contamination, with quality in reflexivity and interpretative depth. Blending all three into thematic analysis plus saturation plus member checking usually signals that the paradigm has not been thought through.

### 詳解 8：整合而非並置

並置是量化與質性各寫一章、結論各說各話；整合要求一線的結果改變另一線的設計、抽樣、分析或詮釋，並產生元推論。證據包括連接抽樣、聯合展示、修訂後的構念或新檢驗。

Juxtaposition writes quantitative and qualitative chapters that conclude separately; integration requires one strand's findings to change the other strand's design, sampling, analysis, or interpretation and to yield a meta-inference. Evidence includes connected sampling, a joint display, a revised construct, or a new test.

評審可追問：若刪去其中一線，結論會否改變？若不會，混合方法只是成本加倍。分歧結果尤其要交代處理過程，而非只報告聚合的部分。

Examiners can ask whether deleting one strand would change the conclusions; if not, mixed methods merely doubled the cost. Divergent findings especially require an account of how they were handled, not reporting only the convergent parts.

### 詳解 9：缺失機制與假設

完整個案分析在缺失與結果無關等強假設下才不偏，且浪費資訊、扭曲樣本代表性。多重插補在隨機缺失下借用已觀測變項預測缺失值，插補模型須包含分析變項與輔助變項，並正確合併不確定性。

Complete-case analysis is unbiased only under strong assumptions such as missingness unrelated to the outcome, and it wastes information and distorts representativeness. Multiple imputation under missing at random borrows observed variables to predict missing values; the imputation model must include analysis and auxiliary variables and pool uncertainty correctly.

非隨機缺失下兩者都依賴不可驗證假設，誠實做法是敏感性分析：假設流失者結果系統性較差若干幅度，結論在何幅度下翻轉。流失原因的質性追蹤也能幫助判斷假設是否合理。

Under missing not at random, both rest on unverifiable assumptions, and the honest approach is sensitivity analysis: assume dropouts' outcomes are systematically worse by varying amounts and find where conclusions flip. Qualitative follow-up on reasons for dropout can also inform whether those assumptions are plausible.

### 詳解 10：預註冊與證據校準

預註冊把假設、主要結果、樣本量與分析計劃在看數據前鎖定，使顯著結果較難由多重嘗試與選擇性報告製造，因此同一 p 值證據價值較高。它不保證理論正確，也不消除測量與識別問題。

Preregistration locks hypotheses, primary outcomes, sample size, and analysis plans before seeing data, making significant results harder to manufacture through multiple attempts and selective reporting, so the same p value carries more evidential weight. It does not guarantee the theory is correct or remove measurement and identification problems.

探索性結果應標明為探索性，報告搜尋範圍，並以新樣本或註冊報告確認。臨床試驗註冊還要核對註冊與發表的主要結果是否一致，結果切換必須解釋。

Exploratory findings should be labelled as such, the search space reported, and confirmation sought in a new sample or Registered Report. Clinical trial registration also requires checking that registered and published primary outcomes match, with any outcome switching explained.

## 設計實作檢查清單 Design Implementation Checklist

- **估計目標**：母體、處理對比、結果、時間窗與匯總量是否寫明？
  **Estimand**: Are population, treatment contrast, outcome, time window, and summary measure stated?
- **識別**：因果圖、調整集、重疊與敏感性分析是否齊全？
  **Identification**: Are the causal graph, adjustment set, overlap, and sensitivity analysis present?
- **測量**：等值層次、信度、反應轉移與構念定義是否交代？
  **Measurement**: Are invariance level, reliability, response shift, and construct definition addressed?
- **缺失與流失**：機制假設、插補模型與敏感性範圍是否報告？
  **Missingness and attrition**: Are mechanism assumptions, imputation models, and sensitivity ranges reported?
- **質性一致性**：範式、抽樣、分析語言與主張動詞是否一致？
  **Qualitative coherence**: Do paradigm, sampling, analytic language, and claim verbs align?
- **整合**：整合點、聯合展示與分歧處理是否可見？
  **Integration**: Are the integration point, joint display, and handling of divergence visible?
- **透明度**：預註冊、註冊、開放材料與探索性標示是否到位？
  **Transparency**: Are preregistration, registration, open materials, and exploratory labelling in place?
- **運輸**：結論適用於誰、不適用於誰，理由是什麼？
  **Transport**: To whom do conclusions apply, to whom not, and why?

把清單用在自己的提案上時，每一項都要寫出證據位置而非只打勾；找不到證據位置的項目，就是評審最可能追問的弱點。博士訓練的目標，是在別人指出弱點前先自己指出並收縮主張。

When applying the checklist to your own proposal, give the location of evidence for each item rather than merely ticking it; items without locatable evidence are exactly where examiners will press. Doctoral training aims to identify weaknesses and shrink claims yourself before others do it for you.

## 總結 Summary

第二部分的核心不是更多設計名稱，而是推論紀律：先定 estimand，寫明識別與測量假設，讓質性範式與主張一致，讓混合方法真的整合，讓透明度校準信心。能做到這些，研究結論即使保守，也可信、可複核、可累積。

The core of Part II is not more design names but inferential discipline: define the estimand first, state identification and measurement assumptions, keep qualitative paradigm and claims coherent, make mixed methods genuinely integrate, and let transparency calibrate confidence. Done well, conclusions may be conservative but they are credible, checkable, and cumulative.

終極問題仍然是誠信與便利的取捨：預註冊、開放數據、敏感性分析與收縮主張都會增加工作，卻是把「顯著」變成「可信」的代價。進階研究者不是避免代價，而是預先把代價編入設計。

The ultimate question remains the trade-off between integrity and convenience: preregistration, open data, sensitivity analysis, and shrinking claims all add work, yet they are the price of turning significance into credibility. Advanced researchers do not avoid that price; they budget for it in the design.

## References 參考文獻

- Campbell, D. T., & Stanley, J. C. (1963). *Experimental and Quasi-Experimental Designs for Research*. Rand McNally.
- Chen, F. F. (2008). What happens if we compare chopsticks with forks? The impact of making inappropriate comparisons in cross-cultural research. *Journal of Personality and Social Psychology, 95*(5), 1005–1018.
- Cheung, G. W., & Rensvold, R. B. (2002). Evaluating goodness-of-fit indexes for testing measurement invariance. *Structural Equation Modeling, 9*(2), 233–255.
- Creswell, J. W., & Plano Clark, V. L. (2017). *Designing and Conducting Mixed Methods Research* (3rd ed.). SAGE.
- Greene, J. C., Caracelli, V. J., & Graham, W. F. (1989). Toward a conceptual framework for mixed-method evaluation designs. *Educational Evaluation and Policy Analysis, 11*(3), 255–274.
- Hill, A. B. (1965). The environment and disease: Association or causation? *Proceedings of the Royal Society of Medicine, 58*(5), 295–300.
- Johnson, R. B., & Onwuegbuzie, A. J. (2004). Mixed methods research: A research paradigm whose time has come. *Educational Researcher, 33*(7), 14–26.
- Lincoln, Y. S., & Guba, E. G. (1985). *Naturalistic Inquiry*. SAGE.
- Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.
- Shadish, W. R., Cook, T. D., & Campbell, D. T. (2002). *Experimental and Quasi-Experimental Designs for Generalized Causal Inference*. Houghton Mifflin.
- Tong, A., Sainsbury, P., & Craig, J. (2007). Consolidated criteria for reporting qualitative research (COREQ). *International Journal for Quality in Health Care, 19*(6), 349–357.
- Tracy, S. J. (2010). Qualitative quality: Eight big-tent criteria for excellent qualitative research. *Qualitative Inquiry, 16*(10), 837–851.
- Vandenberg, R. J., & Lance, C. E. (2000). A review and synthesis of the measurement invariance literature. *Organizational Research Methods, 3*(1), 4–70.
