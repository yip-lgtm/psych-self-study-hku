# PSYC7301 — Introduction to Research Methods in Psychology
## Deep Study Format (Enriched Edition)

**HKU | MSocSc(Psy) Compulsory | Year 1 | 6 credits | Instructor: Henry Ng & Wendy Lau**

**HKU Official Description**: This course adopts a practical approach to teaching the analytical aspects of research techniques in psychology. It is designed to provide students with the basic background in research design and data analysis. The logic of statistical inference and scientific explanation, the merits and limitations of quantitative approaches to the study of psychological phenomena, and research ethics will be discussed.

---

# 5MM — Five Mental Models (Five Core Mental Models / 五個核心心智模型)

## MM1. Falsifiability & the Logic of Scientific Inquiry (可證偽性與科學探究的邏輯)

**Expert mindset**: Experts do not ask "is this theory true?" — they ask "what observation would disprove it, and have we made that observation?" The asymmetry between verification and falsification (Popper 1959) is the structural backbone of demarcation between science and non-science.

**Key scholars & sources**:
- **Popper (1959)** — *The Logic of Scientific Discovery* (originally *Logik der Forschung*, 1934). Falsifiability as demarcation criterion.
- **Kuhn (1962)** — *The Structure of Scientific Revolutions*. Paradigm shifts, normal science, incommensurability.
- **Lakatos (1978)** — *The Methodology of Scientific Research Programmes*. Sophisticated falsificationism; protective belt vs hard core.
- **Feyerabend (1975)** — *Against Method*. "Anything goes" as descriptive (not prescriptive) account.
- **Open Science Collaboration (2015)** — *Science*, 349(6251). Estimating the reproducibility of psychological science: ~36% replication rate for classic studies, 47% for newer preregistered replications.

**Core equation** (Bayesian belief update, as a formal model of "evidence accumulation"):

$$P(H \mid E) = \frac{P(E \mid H) \cdot P(H)}{P(E)} \quad (\text{Bayes 1763})$$

The posterior $P(H \mid E)$ represents how a scientist should rationally update belief in hypothesis $H$ after observing evidence $E$. Crucially, no amount of confirming evidence can push $P(H \mid E) \to 1$ — only falsifying evidence can drive it toward 0.

**Verification case**: Bem (2011) "Feeling the Future" claimed psi evidence with p < 0.01 across 9 experiments. Wagenmakers et al. (2011) reanalyzed showing the alleged "pre-cognition" effect was statistically indistinguishable from standard extrasensory perception if one uses Bayes Factors (BF₁₀ ≈ 0.04 — substantial evidence *against* H₁).

---

## MM2. Validity Thinking & Research Integrity (效度思維與研究誠信)

**Expert mindset**: Validity is not a checkbox at the end of a study — it is the architectural constraint of the design itself. Cook & Campbell (1979) treat validity as a property of inferences, not of measures. Shadish, Cook & Campbell (2002) systematize four validity types as *plausible-rival-hypothesis* eliminators.

**Key scholars & sources**:
- **Campbell & Stanley (1963)** — *Experimental and Quasi-Experimental Designs for Research*. The canonical 12 internal-validity threats taxonomy.
- **Cook & Campbell (1979)** — *Quasi-Experimentation: Design & Analysis Issues for Field Settings*. Four validity types.
- **Shadish, Cook & Campbell (2002)** — *Experimental and Quasi-Experimental Designs*. Definitive modern treatment.
- **Simmons, Nelson & Simonsohn (2011)** — "False-Positive Psychology", *Psychological Science*. Identified 6 researcher degrees of freedom that inflate false-positive rate to ~60%.
- **John, Loewenstein & Prelec (2012)** — "Measuring the Prevalence of Questionable Research Practices", *PNAS*. 67% of surveyed psychologists admitted to at least one QRP.
- **Open Science Collaboration (2015)** — quantified reproducibility crisis.

**Core equation** (False-positive rate under researcher flexibility, Simmons et al. 2011):

$$\text{FPR} \approx \alpha + (1 - \alpha) \cdot P(\text{flexibility used} \mid \text{null true})$$

Simmons et al. (2011) demonstrated that combining optional stopping, covariate manipulation, and outlier exclusion can elevate FPR from 5% (nominal $\alpha$) to ~60% while holding effect size constant.

**Verification case**: Many pre-replication classics (e.g., Ego Depletion — Carter & McCullough 2014 vs Hagger et al. 2016 meta-analysis) failed to replicate when methodological constraints (pre-registration, large samples) were imposed — confirming the validity-threat hypothesis.

---

## MM3. Operationalization & Construct Validity (測量操作化與建構效度)

**Expert mindset**: Measuring a variable ≠ measuring the construct. Cronbach & Meehl (1955) introduced the nomological network — a web of converging operations that together validate a construct. Messick (1989, 1995) integrated validity into a unified framework with six facets.

**Key scholars & sources**:
- **Cronbach & Meehl (1955)** — "Construct Validity in Psychological Tests", *Psychological Bulletin*. The nomological network.
- **Loevinger (1957)** — Objective tests as instruments of psychological theory.
- **Messick (1989)** — Validity as integrative concept; "Meaning and Values in Test Validation".
- **Messick (1995)** — *Educational Measurement*. Six facets: content, substantive, structural, generalizability, external, consequential.
- **Borsboom, Mellenbergh & van Heerden (2004)** — "The Concept of Validity", *Psychological Review*. Formalized validity as correspondence between latent attribute and test performance.
- **Cronbach (1971)** — Test validation via inference networks.

**Core equation** (Classical Test Theory true-score model):

$$X = T + E$$

where $X$ = observed score, $T$ = true score, $E$ = random error with $E[T \cdot E] = 0$. Reliability = $\text{Var}(T) / \text{Var}(X)$:

$$\rho_{XX'} = \frac{\sigma_T^2}{\sigma_T^2 + \sigma_E^2} \quad (\text{Spearman 1904; Cronbach 1951})$$

But validity requires more than reliability — it requires that $T$ correspond to the theoretical construct, not just any stable attribute.

**Verification case**: The Stanford-Binet measured "intelligence" — but Borsboom et al. (2004) showed that many psychological "constructs" lack the coherence property (correlated items reflecting a single latent attribute) required for validity. Depression scales, for example, may measure *behavioral distress* rather than the depressive *construct*.

---

## MM4. Critical Use of Statistical Inference (統計推論的批判性使用)

**Expert mindset**: p < 0.05 is a *signal* about data–null compatibility, not a *decision* about truth. Cohen (1994) wrote "The earth is round ($p < .05$)" as a deliberate provocation. Wasserstein & Lazar (2016) reframe p-values as continuous evidence, not binary gates.

**Key scholars & sources**:
- **Fisher (1925)** — *Statistical Methods for Research Workers*. Original p-value as inductive inference tool.
- **Neyman & Pearson (1928, 1933)** — Hypothesis-testing framework with Type I/II errors.
- **Cohen (1988)** — *Statistical Power Analysis for the Behavioral Sciences*. Effect-size conventions: $d$ = 0.2/0.5/0.8 = small/medium/large.
- **Cohen (1994)** — "The earth is round (p < .05)", *American Psychologist*.
- **Cumming (2014)** — *The New Statistics*. Emphasis on CI and effect sizes.
- **Wasserstein & Lazar (2016)** — "The ASA's Statement on p-Values", *The American Statistician*.
- **Benjamin et al. (2018)** — Redefine $\alpha$ to 0.005 for new discoveries.
- **Wagenmakers et al. (2017)** — Bayesian inference as a coherent alternative.

**Core equations**:

$$t = \frac{\bar{X} - \mu_0}{s / \sqrt{n}} \quad (\text{Gosset/"Student" 1908})$$

$$d = \frac{\bar{X}_1 - \bar{X}_2}{s_{\text{pooled}}} \quad (\text{Cohen 1988})$$

$$\text{CI}_{95\%} = \bar{X} \pm t_{0.025, df} \cdot \frac{s}{\sqrt{n}} \quad (\text{Neyman 1937})$$

$$\text{Power} = 1 - \beta = P(\text{reject } H_0 \mid H_1 \text{ true})$$

For a two-sample $t$-test, power depends on $d$, $n$, and $\alpha$:

$$\text{Power} \approx \Phi\left(d\sqrt{n/2} - z_{\alpha/2}\right)$$

**Verification case**: Many cognitive psychology "discoveries" with $p \approx .04$ and $d \approx 0.15$ (a "barely-there" effect) fail to replicate. The combined criterion *p* < .005 *and* large effect, post-Benjamin et al. (2018), is now a candidate norm.

---

## MM5. Research Integrity & Open Science (研究誠信與開放科學)

**Expert mindset**: Pre-registration, open data, open materials, open code are not bureaucratic overhead — they are the *minimum* epistemic infrastructure for credible claims. Nosek et al. (2018) articulate the pre-registration revolution; the TOP Guidelines (Nosek et al. 2015) operationalize transparency.

**Key scholars & sources**:
- **Kuhn (1962)** — Paradigm shifts as opportunities for reform.
- **Stroebe & Strack (2014)** — "The Alleged Crisis and the Illusion of Exact Replication", *Perspectives on Psychological Science*.
- **Open Science Collaboration (2015)** — Empirical demonstration of crisis.
- **Nosek et al. (2015)** — TOP Guidelines, 8 transparency standards, 3 levels.
- **Nosek, Ebersole, DeHaven, & Mellor (2018)** — "The preregistration revolution", *PNAS*.
- **Munafò et al. (2017)** — A manifesto for reproducible science.
- **Nelson, Simmons & Simonsohn (2018)** — Psychology's Renaissance.
- **Kvarven, Stromland & Johannesson (2020)** — Comparing pre-registered and standard studies.

**Core equation** (effect of pre-registration on effect sizes, Stanley et al. 2018 meta-meta-analysis):

$$\bar{d}_{\text{pre-registered}} \approx 0.59 \cdot \bar{d}_{\text{non-pre-registered}}$$

Stanley, Spence & Hagger (2018, *Advances in Methods and Practices in Psychological Science*) showed pre-registered studies produce effect sizes roughly 60% as large as comparable non-pre-registered studies — direct evidence of publication bias / QRP inflation.

**Verification case**: Registered Replication Reports (RRRs) — coordinated multi-site replications of high-profile social-psychology findings (e.g., Inzlicht et al. ego depletion 2014) — routinely yield weaker effects than the originals, supporting the integrity-improvement thesis.

---

# 3DG — Three Fundamental Disagreements (三個根本分歧)

## DG1. Laboratory Control vs. Ecological Validity (實驗室控制 vs 生態效度)

**Position A (High Control / 高度控制)**:
Laboratory experimentation, by isolating variables and randomizing assignment, maximizes *internal validity*. Causal inference is the goal; ecological realism is sacrificed by design. Schultz & Schultz (2017) defend the laboratory as the gold standard for testing mechanism-level hypotheses. Example: Milgram (1963) obedience studies — extreme control but limited generalizability to "real" workplace authority.

**Position B (Ecological Validity / 生態效度)**:
Field studies (and "natural experiments") capture real-world complexity, enhancing *external validity*. Brunswik (1955) argued for representative design — sampling stimuli and contexts, not just subjects. Example: Levitt & List (2007) demonstrate that lab dictator-game behavior diverges sharply from field pro-social behavior.

**Tension / 張力**:
The internal–external validity trade-off is not a strict law but a design lever. Some designs (e.g., embedded experiments — Shadish, Galindo & Vandenbroucke 2012) embed randomized manipulations within naturalistic settings to simultaneously address both. The fundamental disagreement is philosophical: does psychology aim to explain mechanisms (lab) or behavior-in-context (field)?

---

## DG2. Quantitative vs. Qualitative Methodology (量化 vs 質性研究方法論)

**Position A (Quantitative / 量化派)**:
Psychology is (or should be) a natural science; quantitative methods yield objective, replicable, generalizable data. The positivist / logical-empiricist tradition (Feigl 1953; Popper 1959) requires intersubjective verification through numerical data. Cronbach (1957) famously listed "two disciplines of scientific psychology" — correlation-oriented and experiment-oriented, *both* quantitative.

**Position B (Qualitative / 質性派)**:
Human experience has meaning structures that numerical aggregation destroys. Phenomenology (Husserl 1900/1970; Giorgi 2009), grounded theory (Glaser & Strauss 1967), and discourse analysis (Potter & Wetherell 1987) argue that numbers can neither capture lived experience nor generate novel theory. Smith (2015) advocates qualitative-only psychology for many research questions.

**Tension / 張力**:
The "paradigm wars" (Guba & Lincoln 1994) have softened into a pragmatist synthesis (Maxcy 2003; Biesta 2010): mixed-methods designs use qualitative work to *generate* hypotheses and quantitative work to *test* them. Tashakkori & Teddlie (2010) systematize this in their mixed-methods handbook. But the underlying ontological disagreement (realist vs constructivist) remains.

---

## DG3. NHST vs Effect Sizes + Bayesian Inference (NHST vs 效應量+貝氏推論)

**Position A (NHST defense / NHST 辯護)**:
Null Hypothesis Significance Testing has decades of institutional infrastructure (APA Publication Manual pre-7th-ed.). The dichotomous reject/fail-to-reject decision, while coarse, enables scientific bookkeeping and pre-registered experimental protocols. Some defenders (e.g., Frick 1996; Nickerson 2000) argue the problem is misapplication, not the procedure.

**Position B (Modern statistics / 現代統計學派)**:
Cohen (1994), Cumming (2014), and Wasserstein & Lazar (2016) advocate replacing p-value gates with effect-size estimation, confidence intervals, and Bayesian inference. Bayes Factors quantify evidence *for* H₀, addressing the asymmetric "absence of evidence ≠ evidence of absence" problem (Dienes 2014).

**Core equations**:

$$\text{BF}_{10} = \frac{P(D \mid H_1)}{P(D \mid H_0)} \quad (\text{Jeffreys 1961})$$

$$\text{BF}_{10} > 3 \Rightarrow \text{moderate evidence for } H_1$$
$$\text{BF}_{10} < 1/3 \Rightarrow \text{moderate evidence for } H_0$$

**Tension / 張力**:
The disagreement is partly normative (what *should* we do?) and partly practical (institutional inertia vs methodological improvement). Benjamin et al. (2018) proposed a compromise: redefine $\alpha = 0.005$ for new discoveries while retaining NHST structure. Schimmack (2021) goes further, proposing "replicability indices" that integrate NHST, effect sizes, and replication priors.

---

# 10Q — Ten Probing Questions with Detailed Answers (十個深度問題與詳解)

### Q1. A study claims "personality traits cause career success." Identify the validity threats this causal claim faces. (一個研究聲稱「人格特質導致職業成功」。評估這個聲稱的效度威脅。)

**Answer**: The claim rests on at least four validity threats. **(1) Selection bias**: People with certain personality traits may select into (or be selected for) career tracks. Spengler et al. (2018) longitudinal data show reverse causation — career success *changes* personality via self-concept. **(2) Confounding**: Socioeconomic origin, parental investment, and education confound both personality and career success (Borghans et al. 2008). **(3) Construct validity of "career success"**: is it salary, prestige, satisfaction, or longevity? Judge et al. (1999) meta-analysis distinguishes extrinsic (pay, promotions) from intrinsic (satisfaction) success; the personality–success correlation differs across these facets. **(4) Temporal precedence**: causality requires trait measured *before* success measured. Cross-sectional data cannot establish this. Roberts et al. (2007) found personality changes through young adulthood, undermining simple "trait → success" arrow. The causal claim, in most observational datasets, is unfalsifiable without instrumental variables or longitudinal designs with lagged predictors.

### Q2. Why is replication so important in psychology, and when is it most likely to fail? (為什麼複印效應在心理學如此重要？什麼條件下複印最有可能失敗？)

**Answer**: Replication is the *only* method to estimate a finding's *generalizability* — across samples, materials, and operationalizations (Asendorpf et al. 2013; Zwaan et al. 2017). A single study's effect estimate has wide uncertainty; replication reveals whether the original estimate was inflated. Replication fails most often when: (a) the original relied on **underpowered samples** (Button et al. 2013 — median neuroscience sample = 12), producing noisy but "significant" estimates; (b) **questionable research practices** inflated the original (Simmons et al. 2011); (c) the **context** is unusual — gender ratios, WEIRD populations (Henrich et al. 2010), or culturally specific stimuli; (d) the **operationalization** is fragile — re-using the exact same materials is not always feasible (e.g., priming studies that depend on subtle cues); (e) **moderators** — subtle population or lab differences — are ignored. Ebersole et al. (2016) show that even when point estimates shrink on replication, conclusions often qualitatively survive — but the original magnitude rarely does. Klein et al. (2014, 2018) developed "Investigating Variation in Replication" designs that quantify moderator effects across many labs.

### Q3. Design a study on "Does sleep affect memory?" and list the validity threats you considered. (設計一個研究「睡眠是否影響記憶」，並列出你考慮的效度威脅。)

**Answer**: **Design**: A randomized between-subjects experiment with 60 participants randomly assigned to **Normal Sleep (8h)**, **Sleep-Restricted (4h)**, or **Sleep-Extended (10h)** conditions for 3 nights. Memory task: word-list recall (immediate + 24h delayed). **Validity threats addressed**: (a) **Selection bias** — random assignment addresses it; (b) **History** — all conditions tested on Day 4 in parallel; (c) **Maturation** — short window (3 days) limits it; (d) **Testing effects** — counterbalance order of immediate vs delayed tests; (e) **Instrumentation** — single recall protocol with standardized scoring by blinded rater; (f) **Regression to mean** — pre-screen memory baselines; (g) **Experimental demand** — cover story ("study of daily functioning"); (h) **Attrition** — over-recruit and analyze compliers-only; (i) **Statistical conclusion validity** — pre-register sample size via power analysis for $d = 0.5$, $\alpha = 0.05$, power = 0.80 ($n \approx 26$ per cell, over-recruited for attrition). **Threats still imperfectly addressed**: individual sleep chronotype differences (morningness-eveningness); subjective vs objective sleep measures (actigraphy); the ecological mismatch between lab sleep and home sleep (potential **external validity threat**).

### Q4. Compare true experiments and quasi-experiments, with psychological examples. (比較真實驗設計與准實驗設計的優劣，給出心理學例子。)

**Answer**: **True experiments** randomly assign participants to conditions — this is the only mechanism that, in expectation, balances all confounders (both observed and unobserved). **Quasi-experiments** lack random assignment but use design or statistical strategies to approximate causal inference: matched groups, interrupted time-series, regression-discontinuity, propensity-score matching, instrumental variables. **Psychological examples**: True experiment — Milgram (1963) obedience: random assignment to voltage condition; Zelazo et al. (2013) dual-task executive-function training: RCT with random assignment to training vs active control. Quasi-experiment — Shadish & Ragsdale (1999) studying psychotherapy effectiveness where pre-existing patient groups were compared; List (2001) using naturally-arising market participants as a quasi-random sample (e.g., sports-card dealers vs undergrads). **Trade-off**: True experiments maximize internal validity but often sacrifice realism; quasi-experiments extend to naturalistic settings but require modeling assumptions. Shadish, Cook & Campbell (2002) detail how *each* quasi-experimental design targets specific threats differently.

### Q5. Describe three sources of selection bias and how to control each. (描述三種選擇偏差的來源以及控制策略。)

**Answer**: **(1) Self-selection / volunteer bias**: Participants who volunteer for psychology studies differ systematically (e.g., higher openness, more curious) — Sears (1986) showed the "student-as-subject" problem. **Control**: use random sampling from defined populations; incentivize broad participation; weight analyses post-hoc to population demographics. **(2) Attrition bias**: Differential dropout across conditions biases observed effects; e.g., in longitudinal depression studies, more severe cases drop out, underestimating severity. **Control**: Intent-to-treat (ITT) analysis, multiple imputation, dropout sensitivity analyses (Bell, Kenward & Fairclough 2013). **(3) Berkson (1946) bias**: Hospital-based case-control studies over-estimate disease–exposure associations because both are conditioned on admission. **Control**: use population-based controls. **Additional source — non-response bias**: when survey respondents differ systematically from non-respondents. **Control**: weighting, follow-up of a non-response sample, sensitivity analyses. Heckman (1979) developed the classic selection-bias correction model:

$$E[Y \mid X, S=1] = E[Y \mid X] + \rho \cdot \sigma_{\varepsilon} \cdot \lambda(X)$$

where $\rho$ is the correlation between selection and outcome, $\lambda$ is the inverse Mills ratio.

### Q6. A study reports p = 0.04, d = 0.15. What is the clinical / practical significance? (一個研究報告 p = 0.04, d = 0.15。這個結果的臨床意涵是什麼？)

**Answer**: This is a paradigmatic case of *statistical significance without practical significance*. With $d = 0.15$, the two groups differ by 0.15 standard deviations — roughly a 6% non-overlap in distributions (Cohen's U₃). Cohen (1988) labels $d = 0.2$ as "small." Practical significance depends on cost-benefit analysis: $d = 0.15$ may be transformative for population-level interventions (e.g., a tiny effect of a national reading program applied to millions) but trivial for individual-level therapy (would you refer a patient for a treatment that produces a 0.15 SD change?). **Critical follow-up questions**: (a) What is the sample size? $p = 0.04$ with small effect requires large $n$ — if $n > 1000$, statistical significance is mechanical, not informative. (b) What is the 95% CI for $d$? A CI of [0.05, 0.25] is much more interpretable than a point estimate. (c) Is there a **Smallest Effect Size of Interest (SESOI)** — Lakens (2017) and Anvari & Lakens (2019) propose formal equivalence-testing. (d) Replication likelihood — Schimmack & Carlsson (2021) showed that p = .04 effects replicate ~50% of the time, whereas p = .001 effects replicate ~90%.

### Q7. Explain why "measuring a variable" is not the same as "measuring a real construct." (解釋為什麼「測量一個變項」不等於「測量一個真實事物」。)

**Answer**: This is the **construct validity** problem (Cronbach & Meehl 1955; Messick 1995). Consider the Beck Depression Inventory (BDI; Beck et al. 1961): it asks about sadness, sleep, appetite, guilt, etc. — but it doesn't directly access "depression." The BDI score is an *indication* of depression, conditional on the nomological network in which the test was validated. Borsboom, Mellenbergh & van Heerden (2004) formalized validity as: a test *measures* a construct if and only if (a) the construct exists, (b) variations in the construct cause variations in test scores, and (c) other things do not. This fails when (a) is denied (e.g., "depression" is a folk concept, not a natural kind) or when (c) fails (e.g., a depression scale also picks up anxiety, sleep deprivation, physical illness). The implication: a high score on the BDI means "this person reports many depressive symptoms" — *not* "this person is depressed" in any ontologically robust sense. Mixed-effects measurement models (McDonald 1999; Borsboom 2005) attempt to formalize the correspondence.

### Q8. What are the minimum standards of "research integrity"? Why? (什麼是「研究誠信」的最低標準？說明原因。)

**Answer**: At minimum, integrity requires **four commitments** (after Nosek et al. 2015; Munafò et al. 2017): **(1) Pre-registration** of designs, hypotheses, and analysis plans — separates confirmatory from exploratory claims. **(2) Open data and code** — enables verification and reuse (data citation: Wilkinson et al. 2016 — FAIR principles: Findable, Accessible, Interoperable, Reusable). **(3) Transparent reporting** — disclose all measures, exclusions, manipulations. **(4) Honest authorship** — credit those who contributed; no ghost or guest authorship (CRediT taxonomy, Brand et al. 2015). **Why these minimums?** Because science is a *public good* that depends on the trust of consumers (clinicians, policy makers, lay public). The replication crisis (Open Science Collaboration 2015) demonstrated that *without* these minimums, the literature accumulates false claims, and the public goods function fails. These standards are *epistemic infrastructure* — without them, the rate of true-to-false findings decays.

### Q9. Describe the six core principles of the APA Ethics Code (Standard 8: Research and Publication). (描述 APA 倫理原則的六項核心 — 標準 8：研究與出版。)

**Answer**: The APA Ethics Code (American Psychological Association 2017) Standard 8 enumerates nine standards, but six are widely taught as core: **(1) Institutional Approval** (8.01): research requires IRB/ethics committee approval before commencement. **(2) Informed Consent** (8.02): participants must understand the procedure, risks, benefits, and voluntary nature, with documented consent. **(3) Deception** (8.07): justified only when alternative procedures are unavailable and the deception is fully debriefed. **(4) Humane Care** (8.09): animals and humans treated humanely. **(5) Reporting Results** (8.10): no fabrication, falsification, or selective reporting — pre-registration, open data. **(6) Publication Credit** (8.12): authorship reflects substantive contribution; conflicts of interest disclosed. **Additional**: (8.05) client/patient consent for client-data research; (8.08) debriefing required after data collection; (8.11) plagiarism prohibition. **Historical context**: Belmont Report (National Commission 1979) crystallized these into three principles: Respect for Persons, Beneficence, Justice.

### Q10. A study reports "significant difference between treatment and control groups." What is your first critical question? (一個研究發現「治療組和控制組有顯著差異」。你的第一個批判性問題是什麼？)

**Answer**: My first question is: **"What is the effect size, and what is the 95% confidence interval?"** A *significant difference* alone tells me the difference is unlikely to be zero *in this sample* — it tells me nothing about magnitude, precision, or practical importance. The appropriate critical follow-ups are sequenced: **(1) Effect size** ($d$, $\eta^2$, $r$, OR) — Cohen (1988) conventions. **(2) CI precision** — Cumming (2014): a wide CI [0.1, 1.2] vs narrow [0.45, 0.55] conveys vastly different epistemic states. **(3) Sample size and power** — Button et al. (2013): underpowered studies overestimate effects. **(4) Pre-registration status** — was this confirmatory? **(5) Allocation method** — random assignment (with allocation concealment) vs convenience assignment. **(6) Attrition rate and ITT analysis** — Bell et al. (2013). **(7) Blinding** — of participants, providers, and outcome assessors. **(8) Replication evidence**. The *first* question (effect size + CI) is the most informative because it converts a binary claim into a graded quantitative one. A "significant difference" with $d = 0.15$ [0.10, 0.20] is fundamentally different from $d = 0.85$ [0.80, 0.90], yet both are reported identically in a typical results section.

---

# 5DD — Five Deep Dives in Bilingual Format (中英對照)

---

## DD1. The Replication Crisis and Methodological Reform (可複製性危機與方法論改革)

### 中 (Chinese)

心理學的可複製性危機始於 2011 年。Open Science Collaboration (2015) 的開創性研究測試了 100 個心理學經典發現，僅約 36% 能被成功複製。可複製率與以下因素密切相關：原始效應量大小、研究領域（社會心理學最低）、是否存在預注冊、是否使用了彈性分析策略。

這一危機催生了方法論改革的浪潮。預注冊（Nosek et al. 2018）將假設檢驗的時間點前移，從而把「探索性」與「驗證性」分析分開。開放數據（Wilkinson et al. 2016 FAIR 原則）使研究結果可供獨立檢驗。開放材料減少了操作化偏差。Registered Reports（Chambers & Tzavella 2019）將同行評審前移到數據收集前，根據研究問題的重要性與方法的合理性而非結果來決定是否發表。

然而，改革也面臨阻力。出版激勵仍偏愛「新穎、正向、有顯著結果」的研究。時間與資金成本阻礙了全面採用。Bayesian 與重複測量方法對許多研究者仍是技術障礙。最關鍵的是，「可複製」並非單一概念——直接可複製（同一材料、同一樣本）、概念可複製（不同材料、不同樣本）、以及概念泛化（不同情境、不同人群）有不同程度的證據強度（Asendorpf et al. 2013）。

### EN (English)

Psychology's replication crisis began in earnest around 2011. The Open Science Collaboration (2015) landmark study tested 100 classic psychological findings and successfully replicated only ~36%. Replication rates correlated with: original effect-size magnitude, research domain (social psychology lowest), pre-registration status, and use of flexible analytic strategies.

The crisis catalyzed a methodological reform wave. **Pre-registration** (Nosek et al. 2018) moves hypothesis testing earlier in time, separating *confirmatory* from *exploratory* analyses. **Open data** (Wilkinson et al. 2016 — FAIR principles: Findable, Accessible, Interoperable, Reusable) enables independent verification. **Open materials** reduces operationalization bias. **Registered Reports** (Chambers & Tzavella 2019) move peer review to before data collection, accepting/rejecting papers on the importance of the question and rigor of the method rather than on results.

Yet reform faces resistance. Publication incentives still reward "novel, positive, significant" findings. Time and funding costs hinder full adoption. Bayesian and meta-analytic methods remain technically demanding for many researchers. Most fundamentally, "replication" is not a unitary concept — *direct* replication (same materials, same sample), *conceptual* replication (different materials, same hypothesis), and *conceptual generalization* (different contexts, populations) provide distinct evidence types (Asendorpf et al. 2013). A mature replication ecosystem requires *all three*.

---

## DD2. Effect Size, Confidence Intervals, and the New Statistics (效應量、信心區間與新統計學)

### 中 (Chinese)

「p < 0.05」長期被誤用作「真實效應存在」的證據。Cohen (1994) 在《美國心理學家》中諷刺地指出，「地球是圓的（p < .05）」——一個無用論證，卻被當作真理。Wasserstein & Lazar (2016) 的 ASA 聲明將 p 值重新定義為「與數據不相容程度的連續度量」，而非二元決策規則。

新統計學（New Statistics; Cumming 2014）強調三個要素：(1) 效應量（$d$, $r$, $\eta^2$, OR）量化效應幅度；(2) 信心區間（CI）量化估計精度；(3) 元分析整合多項研究。Cumming 的「陰謀圖」（Cumming 2012）視覺化展示了 CI 重�如何反映「無顯著差異」的判斷。

計算層面，對獨立樣本 t 檢驗：

$$CI_{95\%}(\delta) = \hat{d} \pm t_{0.025, n_1+n_2-2} \cdot SE(\hat{d})$$

$$SE(\hat{d}) = \sqrt{\frac{n_1+n_2}{n_1 n_2} + \frac{\hat{d}^2}{2(n_1+n_2)}}$$

Lakens (2017) 進一步提出「最小感興趣效應量」(SESOI) 概念——臨床或實踐上重要的最小差異——並發展了等效性檢定（TOST）框架：

$$\text{TOST} = \max(p_{\text{lower}}, p_{\text{upper}})$$

### EN (English)

"p < 0.05" has long been misused as evidence that "a real effect exists." Cohen (1994) satirized this in *American Psychologist* with "The earth is round (p < .05)" — an uninformative argument treated as truth. Wasserstein & Lazar (2016) — the ASA Statement — reframed p-values as "a continuous measure of incompatibility between data and a statistical model," not a binary decision rule.

The **New Statistics** (Cumming 2014) emphasizes three elements: **(1) Effect sizes** ($d$, $r$, $\eta^2$, OR) quantify magnitude. **(2) Confidence intervals** quantify precision. **(3) Meta-analysis** integrates across studies. Cumming's *cat's-eye* or *Cumming plots* (Cumming 2012) visualize how CI overlap reflects "no significant difference" judgments.

Computationally, for an independent-samples t-test:

$$CI_{95\%}(\delta) = \hat{d} \pm t_{0.025, n_1+n_2-2} \cdot SE(\hat{d})$$

$$SE(\hat{d}) = \sqrt{\frac{n_1+n_2}{n_1 n_2} + \frac{\hat{d}^2}{2(n_1+n_2)}} \quad (\text{Hedges 1981})$$

Lakens (2017) introduces the **Smallest Effect Size of Interest (SESOI)** — the smallest difference of practical or clinical importance — and develops the **Two One-Sided Tests (TOST)** equivalence-testing framework:

$$\text{TOST} = \max(p_{\text{lower}}, p_{\text{upper}})$$

Rejecting the null in both one-sided tests establishes equivalence within a pre-specified equivalence margin.

---

## DD3. Bayesian Inference as a Coherent Alternative (貝氏推論——作為連貫的替代方案)

### 中 (Chinese)

NHST 的核心問題是：不拒絕 $H_0$ 不等於支持 $H_0$。Bayes 因子（Jeffreys 1961; Wagenmakers et al. 2017）直接量化數據對 $H_1$ 相對於 $H_0$ 的支持：

$$BF_{10} = \frac{P(D \mid H_1)}{P(D \mid H_0)}$$

Jeffreys (1961) 解釋標準：$BF_{10} > 3$ 為 $H_1$ 中等證據；$BF_{10} < 1/3$ 為 $H_0$ 中等證據。Morey, Rouder & Jamil (2014) 開發了 *BayesFactor* R 包，使計算常態化。

貝氏更新（Bayes 1763）：

$$P(H \mid D) = \frac{P(D \mid H) P(H)}{P(D)}$$

對於心理學應用，貝氏方法有三個獨特優勢：(1) 可以量化「支持虛無假設的證據」（NHST 不行）；(2) 可以結合先驗知識；(3) 可以更新信念隨著新數據累積。

例如，Wagenmakers et al. (2011) 對 Bem (2011) 預知實驗的貝氏再分析得出 $BF_{10} \approx 0.04$（即數據實際上支持虛無假設），這與原始 p < 0.01 結論截然相反。

### EN (English)

NHST's central problem: failing to reject $H_0$ does not constitute evidence for $H_0$. **Bayes Factors** (Jeffreys 1961; Wagenmakers et al. 2017) directly quantify evidence for $H_1$ versus $H_0$:

$$BF_{10} = \frac{P(D \mid H_1)}{P(D \mid H_0)}$$

Jeffreys (1961) interpretation scale: $BF_{10} > 3$ = moderate evidence for $H_1$; $BF_{10} < 1/3$ = moderate evidence for $H_0$. Morey, Rouder & Jamil (2014) developed the *BayesFactor* R package, normalizing computation.

Bayesian update (Bayes 1763):

$$P(H \mid D) = \frac{P(D \mid H) P(H)}{P(D)}$$

For psychology applications, Bayesian methods offer three unique advantages: **(1) They quantify evidence *for* the null** (NHST cannot). **(2) They incorporate prior knowledge formally.** **(3) They update beliefs sequentially as evidence accumulates.**

Wagenmakers et al. (2011) reanalyzed Bem's (2011) precognition experiments using Bayes Factors, finding $BF_{10} \approx 0.04$ — meaning the data actually supported the null — in direct contradiction to the original $p < 0.01$ "psi evidence" claim.

---

## DD4. Measurement, Reliability, and the Latent Variable Approach (測量、信度與潛在變項方法)

### 中 (Chinese)

經典測驗理論 (CTT; Spearman 1904; Lord & Novick 1968) 將觀察分數分解為真分數與誤差：

$$X = T + E$$

信度 = 真分數變異佔總變異的比例：

$$\rho_{XX'} = \frac{\sigma_T^2}{\sigma_T^2 + \sigma_E^2}$$

Cronbach's $\alpha$ (Cronbach 1951) 推廣至所有題項內部一致性：

$$\alpha = \frac{k}{k-1}\left(1 - \frac{\sum \sigma_i^2}{\sigma_X^2}\right)$$

其中 $k$ = 題項數。但 $\alpha$ 假設單向度——違反時高估信度（McNeish 2018; Sijtsma 2009）。McDonald's $\omega$ (McDonald 1999) 處理多向度情境：

$$\omega = \frac{(\sum \lambda_i)^2}{(\sum \lambda_i)^2 + \sum \theta_{ii}}$$

項目反應理論 (IRT; Rasch 1960) 進一步把每個題項的特性（難度、鑑別度）與受試者的潛在特質分開。Borsboom (2005) 將建構效度正式化為：測驗分數反映潛在特質的程度——這要求潛在特質本身具有心理學意義（即它不只是統計結構）。

### EN (English)

**Classical Test Theory** (CTT; Spearman 1904; Lord & Novick 1968) decomposes observed score into true score plus error:

$$X = T + E$$

Reliability = proportion of total variance attributable to true score:

$$\rho_{XX'} = \frac{\sigma_T^2}{\sigma_T^2 + \sigma_E^2}$$

**Cronbach's $\alpha$** (Cronbach 1951) generalizes to internal consistency across items:

$$\alpha = \frac{k}{k-1}\left(1 - \frac{\sum \sigma_i^2}{\sigma_X^2}\right)$$

where $k$ = number of items. But $\alpha$ assumes unidimensionality and overestimates reliability when violated (McNeish 2018; Sijtsma 2009). **McDonald's $\omega$** (McDonald 1999) handles multidimensionality:

$$\omega = \frac{(\sum \lambda_i)^2}{(\sum \lambda_i)^2 + \sum \theta_{ii}}$$

**Item Response Theory** (IRT; Rasch 1960) further separates item properties (difficulty, discrimination) from latent traits. Borsboom (2005) formalized construct validity as: the degree to which test scores reflect the latent attribute — which requires that the latent attribute itself has psychological meaning (i.e., it is not merely statistical structure).

---

## DD5. Ethics, IRB, and the Belmont Principles (倫理、IRB 與 Belmont 原則)

### 中 (Chinese)

機構審查委員會 (IRB) 是保護研究參與者的標準機制。其哲學基礎是 **Belmont Report** (National Commission for the Protection of Human Subjects of Biomedical and Behavioral Research, 1979)，確立三大原則：

**(1) 對人的尊重 (Respect for Persons)**：承認自主性，保護自主性受限者（如兒童、囚犯）。具體落實：知情同意、退出權、額外保護。

**(2) Beneficence (行善/不傷害)**：「不傷害」(do no harm) + 「最大化益處，最小化傷害」。具體落實：風險-益處分析、持續監測。

**(3) 正義 (Justice)**：研究的負擔與益處公平分配。具體落實：避免對弱勢群體的系統性剝削（如 Tuskegee 梅毒研究 1932-1972 的歷史教訓）；受試者招募反映人群多樣性。

APA 倫理規範 (2017) 進一步規範：知情同意書的內容（自願、研究目的、程序、風險、益處、保密、聯絡人）、欺騙的使用條件（必須有科學必要性，事後必須解釋）、資料保存與隱私、跨文化研究的倫理。

HKU 政策：所有涉及人類參與者的研究都必須經 HKU 機構審查委員會（HKU Institutional Review Board）審查。低風險研究可走加速審查（expedited review）。

### EN (English)

The **Institutional Review Board (IRB)** is the standard mechanism for protecting research participants. Its philosophical foundation is the **Belmont Report** (National Commission 1979), which establishes three principles:

**(1) Respect for Persons**: Acknowledge autonomy; protect those with diminished autonomy (children, prisoners). Operationalized via informed consent, withdrawal rights, additional protections.

**(2) Beneficence**: "Do no harm" + "maximize benefits, minimize harms." Operationalized via risk-benefit analysis and ongoing monitoring.

**(3) Justice**: Equitable distribution of research burdens and benefits. Operationalized by avoiding systematic exploitation of vulnerable groups (the historical lesson of the Tuskegee Syphilis Study, 1932–1972); recruiting subjects to reflect population diversity.

The **APA Ethics Code** (2017) further specifies: informed consent content (voluntariness, purpose, procedures, risks, benefits, confidentiality, contacts); conditions for deception (must have scientific necessity, must be followed by debriefing); data storage and privacy; ethics of cross-cultural research.

**HKU Policy**: All human-subjects research must be reviewed by the HKU Institutional Review Board. Low-risk research qualifies for **expedited review**.

---

# 10SL — Ten Self-Test Solutions with Full Derivations (十個自測問題詳解)

### SL1. Compute the Cohen's d for a study where the treatment group (n = 50) has M = 25, SD = 4, and the control group (n = 50) has M = 22, SD = 4.

**Solution**:

$$d = \frac{M_1 - M_2}{s_{\text{pooled}}}$$

First compute pooled SD:

$$s_{\text{pooled}} = \sqrt{\frac{(n_1-1)s_1^2 + (n_2-1)s_2^2}{n_1+n_2-2}} = \sqrt{\frac{49 \cdot 16 + 49 \cdot 16}{98}} = \sqrt{16} = 4$$

Therefore:

$$d = \frac{25 - 22}{4} = 0.75$$

By Cohen's (1988) conventions, $d = 0.75$ is a **medium-to-large effect** (between $d = 0.5$ and $d = 0.8$). The independent-samples $t$ statistic:

$$t = \frac{\bar{X}_1 - \bar{X}_2}{s_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}} = \frac{3}{4 \sqrt{1/25}} = \frac{3}{0.8} = 3.75$$

With $df = 98$, $p < 0.001$ (two-tailed). The 95% CI for $d$ (Hedges 1981):

$$SE(d) = \sqrt{\frac{n_1+n_2}{n_1 n_2} + \frac{d^2}{2(n_1+n_2)}} = \sqrt{\frac{100}{2500} + \frac{0.5625}{200}} = \sqrt{0.04 + 0.0028} \approx 0.207$$

$$CI_{95\%}(d) = 0.75 \pm 1.984 \cdot 0.207 \approx [0.34, 1.16]$$

This wide interval (because $n = 100$ is modest for $d$ estimation) underscores why reporting CIs — not just $p$ — matters.

---

### SL2. A pre-registration states a directional hypothesis (one-tailed). Why is the default alpha for a directional test 0.025, not 0.05?

**Solution**: The conventional $\alpha = 0.05$ is a *two-tailed* threshold — it allows 5% false-positive probability split between "falsely rejecting $H_0$ in the upper tail" and "falsely rejecting $H_0$ in the lower tail." A one-tailed test, by hypothesis design, only considers one tail. To keep the total Type I error rate at 5%, the per-tail $\alpha$ becomes 0.025.

Formally, if $H_0$ is true and the test statistic is symmetric (e.g., z, t under normality):

$$P(Z > z_{0.025}) = 0.025 \quad \text{(one-tailed)}$$

$$P(Z > z_{0.025} \text{ OR } Z < -z_{0.025}) = 0.05 \quad \text{(two-tailed)}$$

**Critical caveat** (Lakens 2016): directional hypotheses should be specified *a priori* on substantive grounds, not based on inspection of the data. Post-hoc directional testing (e.g., observing a positive effect then claiming directional $H_1$) inflates Type I error to ~5% in the *expected* direction, with no protection in the opposite direction — defeating the purpose.

---

### SL3. A study finds r = 0.30 between two variables (n = 50). Compute the 95% CI for $\rho$ using Fisher's z transformation.

**Solution**: Pearson's $r$ has a non-normal sampling distribution. Fisher (1921) proposed the *z*-transformation:

$$z_r = \text{arctanh}(r) = \frac{1}{2} \ln\left(\frac{1+r}{1-r}\right)$$

This is approximately normal with $SE(z_r) = 1/\sqrt{n-3}$.

For $r = 0.30$, $n = 50$:

$$z_r = \text{arctanh}(0.30) = \frac{1}{2}\ln\left(\frac{1.30}{0.70}\right) = \frac{1}{2}\ln(1.857) \approx 0.3095$$

$$SE(z_r) = \frac{1}{\sqrt{47}} \approx 0.1459$$

$$CI_{95\%}(z_r) = 0.3095 \pm 1.96 \cdot 0.1459 = [0.024, 0.595]$$

Back-transform to $r$:

$$r_{\text{lower}} = \tanh(0.024) \approx 0.024$$
$$r_{\text{upper}} = \tanh(0.595) \approx 0.534$$

So $CI_{95\%}(\rho) \approx [0.02, 0.53]$. Note this is asymmetric around the point estimate — reflecting $r$'s non-normal sampling distribution.

**Test of significance**: $z_r / SE = 0.3095 / 0.1459 = 2.12$, $p = .034$ (two-tailed). Significant but the CI reveals that $\rho$ plausibly ranges from near zero to moderate — a much richer interpretation than $p$ alone.

---

### SL4. A study uses a 2×3 factorial design. Compute the total df for the design and list the df partitions.

**Solution**: A 2×3 factorial has 2 × 3 = 6 cells. With $n$ per cell, total $N = 6n$.

- **Main effect of A** (Factor A with $a = 2$ levels): $df_A = a - 1 = 1$
- **Main effect of B** (Factor B with $b = 3$ levels): $df_B = b - 1 = 2$
- **Interaction A×B**: $df_{AB} = (a-1)(b-1) = 1 \cdot 2 = 2$
- **Within-cell error**: $df_{\text{error}} = ab(n-1) = 6(n-1)$
- **Total**: $df_{\text{total}} = N - 1 = 6n - 1$

**Verification**: $1 + 2 + 2 + 6(n-1) = 5 + 6n - 6 = 6n - 1$ ✓

**Example with $n = 10$ per cell** ($N = 60$):

| Source | $df$ |
|---|---|
| Factor A | 1 |
| Factor B | 2 |
| A × B | 2 |
| Error | 54 |
| Total | 59 |

The $F$ statistics:

$$F_A = \frac{MS_A}{MS_{\text{error}}}, \quad F_B = \frac{MS_B}{MS_{\text{error}}}, \quad F_{AB} = \frac{MS_{AB}}{MS_{\text{error}}}$$

---

### SL5. A meta-analysis combines 5 studies with effect sizes $d = [0.30, 0.50, 0.40, 0.60, 0.45]$ and sample sizes $n = [50, 100, 75, 80, 90]$. Compute the fixed-effect weighted mean $d$.

**Solution**: The fixed-effect inverse-variance weight for each study (assuming equal variances):

$$w_i = \frac{1}{SE(d_i)^2}$$

For equal variances and equal $n_i$, $SE(d_i) \approx \sqrt{4/n_i}$ (large-sample approx, ignoring Hedges correction). So $w_i \propto n_i/4$, i.e., $w_i \propto n_i$.

$$w = [50, 100, 75, 80, 90], \quad \sum w = 395$$

$$\bar{d}_{\text{fixed}} = \frac{\sum w_i d_i}{\sum w_i} = \frac{50 \cdot 0.30 + 100 \cdot 0.50 + 75 \cdot 0.40 + 80 \cdot 0.60 + 90 \cdot 0.45}{395}$$

$$= \frac{15 + 50 + 30 + 48 + 40.5}{395} = \frac{183.5}{395} \approx 0.465$$

**Variance of weighted mean**:

$$SE(\bar{d}_{\text{fixed}}) = \frac{1}{\sqrt{\sum w_i}} = \frac{1}{\sqrt{395}} \approx 0.050$$

$$CI_{95\%}(\bar{d}_{\text{fixed}}) = 0.465 \pm 1.96 \cdot 0.050 = [0.367, 0.563]$$

**Random-effects estimate** (DerSimonian & Laird 1986; using $Q$ statistic for heterogeneity):

$$Q = \sum w_i (d_i - \bar{d}_{\text{fixed}})^2 = 50 \cdot (0.30-0.465)^2 + \ldots \approx 4.27$$

With $df = 4$, $p = .37$ — no significant heterogeneity, so fixed-effect and random-effects estimates are similar.

---

### SL6. Compute the necessary sample size to detect $d = 0.5$ with power = 0.80, $\alpha = 0.05$ (two-tailed), using an independent-samples t-test.

**Solution**: Using Cohen's (1988) formula for two-sample t-test:

$$n_{\text{per group}} = \left(\frac{z_{\alpha/2} + z_{\beta}}{d}\right)^2 \cdot 2$$

For $\alpha = 0.05$ (two-tailed): $z_{0.025} = 1.96$
For power = 0.80: $z_{0.20} = 0.842$

$$n = \left(\frac{1.96 + 0.842}{0.5}\right)^2 \cdot 2 = \left(\frac{2.802}{0.5}\right)^2 \cdot 2 = (5.604)^2 \cdot 2 = 31.4 \cdot 2 = 62.8$$

Round up to **$n = 64$ per group**, $N = 128$ total.

**Note**: This formula is approximate. For exact power, use non-central t distribution. The non-centrality parameter:

$$\delta = d \cdot \sqrt{\frac{n_1 n_2}{n_1+n_2}}$$

For $n_1 = n_2 = n$: $\delta = d\sqrt{n/2}$.

Critical $t_{\text{crit}}$ at $\alpha = 0.05$ two-tailed, $df = 2n-2 = 126$: $t_{\text{crit}} = 1.979$.

Power = $P(T_{126,\delta} > 1.979)$. For $n = 64$ per group, $\delta = 0.5\sqrt{32} = 2.828$. Using non-central t distribution, this gives power $\approx 0.80$. ✓

**Software tools**: G*Power (Faul et al. 2007), R's `pwr.t.test` (Champely 2020), or simulation.

---

### SL7. A regression has $R^2 = 0.16$ with 4 predictors and $N = 100$. Compute the adjusted $R^2$ and interpret.

**Solution**:

$$R^2_{\text{adj}} = 1 - \frac{(1-R^2)(N-1)}{N-k-1}$$

where $k$ = number of predictors = 4, $N = 100$.

$$R^2_{\text{adj}} = 1 - \frac{(1-0.16)(99)}{95} = 1 - \frac{0.84 \cdot 99}{95} = 1 - \frac{83.16}{95} = 1 - 0.875 = 0.125$$

So adjusted $R^2 = 0.125$ vs unadjusted $R^2 = 0.16$. The shrinkage of 0.035 reflects the cost of 4 predictors relative to $N = 100$.

**Interpretation**: The 4 predictors jointly explain about 12.5% of the variance in the outcome (after penalizing for chance capitalization). The unadjusted 16% overstates the "true" predictive value. As a rule of thumb (Cohen 1988), $R^2 = 0.16$ would be considered *medium* in behavioral research.

**Significance test**:

$$F = \frac{R^2/k}{(1-R^2)/(N-k-1)} = \frac{0.16/4}{0.84/95} = \frac{0.04}{0.0088} = 4.52$$

$df = (4, 95)$, $p = .002$. Significant.

---

### SL8. A test has sensitivity = 0.85 and specificity = 0.90 in a population with disease prevalence = 5%. What is the positive predictive value (PPV)?

**Solution**: Use Bayes' theorem:

$$PPV = P(D \mid T+) = \frac{P(T+ \mid D) P(D)}{P(T+ \mid D) P(D) + P(T+ \mid \bar{D}) P(\bar{D})}$$

- $P(T+ \mid D) = 0.85$ (sensitivity)
- $P(T+ \mid \bar{D}) = 1 - 0.90 = 0.10$ (false positive rate)
- $P(D) = 0.05$, $P(\bar{D}) = 0.95$

$$PPV = \frac{0.85 \cdot 0.05}{0.85 \cdot 0.05 + 0.10 \cdot 0.95} = \frac{0.0425}{0.0425 + 0.095} = \frac{0.0425}{0.1375} \approx 0.309$$

**PPV ≈ 31%** — meaning only 31% of positive tests actually have disease. This counterintuitive result (sensitivity/specificity both >85%, but PPV only 31%) reflects the low base rate: in a rare-disease setting, even a small false-positive rate generates many more false positives than true positives.

**Implication**: Screening tests in low-prevalence populations require confirmatory testing. This is why diagnostic protocols often involve sequential tests.

---

### SL9. A within-subjects experiment has 30 participants measured at 3 time points. Compute the sphericity assumption and the Greenhouse-Geisser correction if needed.

**Solution**: In repeated-measures ANOVA, **sphericity** requires equal variances of all pairwise differences between conditions (Mauchly's 1940 test). Violation inflates Type I error.

Mauchly's $W$ test statistic:

$$W = \frac{\prod_{i<j} \text{Var}(X_i - X_j)}{\left[\frac{1}{k(k-1)/2} \sum_{i<j} \text{Var}(X_i - X_j)\right]^{k(k-1)/2}}$$

For our 3 time points ($k=3$), 3 pairwise differences: $(T_1, T_2)$, $(T_1, T_3)$, $(T_2, T_3)$.

**If sphericity violated**, apply Greenhouse-Geisser (1959) correction:

$$df_{\text{corrected}} = \epsilon \cdot df_{\text{numerator}}$$
$$df_{\text{denom,corrected}} = \epsilon \cdot df_{\text{denominator}}$$

where $\epsilon$ is the Greenhouse-Geisser estimate:

$$\hat{\epsilon} = \frac{(\sum \lambda_i)^2}{k \sum \lambda_i^2}$$

with $\lambda_i$ = eigenvalues of the variance-covariance matrix.

If $\hat{\epsilon} < 0.75$, Huynh-Feldt (1976) correction is preferred:

$$\tilde{\epsilon} = \frac{N(k-1)\hat{\epsilon} - 2}{(k-1)(N-1) - (k-2)\epsilon_{\text{lower}}} \quad \text{...with upper-bound of 1}$$

**Practical recommendation**: Always report $\epsilon$ and use the corrected $p$-values. Modern alternatives include linear mixed-effects models:

$$Y_{ij} = \beta_0 + \beta_1 \text{Time}_j + u_i + \varepsilon_{ij}$$

which model the within-subject correlation directly (Barr et al. 2013).

---

### SL10. A meta-analysis finds a heterogeneity index $I^2 = 78\%$. What does this mean, and what should you do?

**Solution**: The **$I^2$ statistic** (Higgins et al. 2003) quantifies the proportion of total variance attributable to between-study heterogeneity (rather than within-study sampling error):

$$I^2 = \frac{Q - df}{Q} \cdot 100\%$$

where $Q$ is Cochran's heterogeneity statistic and $df$ is degrees of freedom.

**Interpretation** (Higgins et al. 2003):
- $I^2 \approx 0\%–25\%$: low heterogeneity
- $I^2 \approx 25\%–50\%$: low-to-moderate
- $I^2 \approx 50\%–75\%$: moderate-to-high
- $I^2 > 75\%$: high heterogeneity

**$I^2 = 78\%$** indicates substantial heterogeneity — the studies do not estimate a common effect; they estimate *a distribution* of effects.

**What to do**:
1. **Report random-effects model** (DerSimonian & Laird 1986 or REML); the fixed-effect model is inappropriate.
2. **Investigate moderators** — meta-regression with study-level covariates (e.g., year, population, methodology):

$$\hat{\theta}_i = \beta_0 + \beta_1 X_i + \epsilon_i + u_i$$

where $u_i \sim N(0, \tau^2)$ is the random study effect.
3. **Subgroup analyses** for categorical moderators (e.g., pre-registered vs not).
4. **Consider publication bias** — funnel plot, Egger's test (Egger et al. 1997), PET-PEESE corrections (Stanley & Doucouliagos 2014).
5. **Don't compute a "summary effect"** — heterogeneity that large means reporting a single pooled estimate is misleading; report prediction intervals instead:

$$PI_{95\%} = \hat{\theta} \pm t_{df} \cdot \sqrt{\tau^2 + SE(\hat{\theta})^2}$$

This shows the range in which 95% of "true" effects in similar future studies are expected to fall.

---

# 5MR — Five Mermaid Diagrams (五個 Mermaid 圖解)

## Diagram 1: Flowchart — Research Design Decision Tree (流程圖：研究設計決策樹)

```mermaid
flowchart TD
    A[Start: Research Question] --> B{Question Type?}
    B -->|Causal/Mechanism| C{Random Assignment Possible?}
    B -->|Descriptive/Phenomenological| D[Qualitative or Survey]
    B -->|Predictive| E[Correlational/Regression]
    C -->|Yes| F[True Experiment RCT]
    C -->|No| G[Quasi-Experiment]
    F --> H[Pre-register Design]
    H --> I[Measure DV Pre + Post]
    I --> J[Analyze with NHST + Effect Size + CI]
    J --> K[Replicate]
    G --> L[Select Statistical Controls]
    L --> M[Propensity Score or IV Analysis]
    M --> N[Sensitivity Analysis]
    D --> O[Qualitative Coding/Theme Analysis]
    E --> P[Multiple Regression + Diagnostics]
    P --> Q[Cross-validate / Hold-out]
```

## Diagram 2: State Diagram — Research Process State Machine (狀態圖：研究過程狀態機)

```mermaid
stateDiagram-v2
    [*] --> HypothesisGeneration
    HypothesisGeneration --> DesignDraft: Formulate H1, H0
    DesignDraft --> PreRegistration: Submit to OSF
    PreRegistration --> DataCollection: IRB Approval
    DataCollection --> Analysis: Complete
    Analysis --> Reporting: Draft Results
    Reporting --> PeerReview
    PeerReview --> Revision: Major
    PeerReview --> Publication: Accept
    Revision --> Reporting
    Publication --> PostPublication
    PostPublication --> Replication: New Study
    PostPublication --> DataReuse: Secondary Analysis
    DataReuse --> [*]
    Replication --> [*]
    Publication --> [*]
```

## Diagram 3: Class Diagram — Construct Validity Hierarchy (類別圖：建構效度層級)

```mermaid
classDiagram
    class Construct {
        +name: String
        +nomologicalNetwork: Set
        +validate(): Bool
    }
    class Operationalization {
        +procedure: String
        +measurement: Instrument
        +yieldObservation(participant): Score
    }
    class Instrument {
        +items: List
        +reliability: Float
        +validityCoefficients: Dict
    }
    class Reliability {
        +testRetest: Float
        +internalConsistency: Float
        +interRater: Float
    }
    class ValidityEvidence {
        +content: Float
        +structural: Float
        +convergent: Float
        +discriminant: Float
    }
    Construct <|-- Operationalization : instantiates
    Operationalization --> Instrument : uses
    Instrument --> Reliability : assessedBy
    Instrument --> ValidityEvidence : assessedBy
    ValidityEvidence --> Construct : informs
```

## Diagram 4: ER Diagram — Study Data Schema (ER 圖：研究數據結構)

```mermaid
erDiagram
    PARTICIPANT ||--o{ SESSION : "attends"
    PARTICIPANT {
        string participantID PK
        string consent_status
        int age
        string gender
        string ethnicity
        datetime enrollment_date
    }
    SESSION ||--|{ MEASUREMENT : "produces"
    SESSION {
        string sessionID PK
        string participantID FK
        datetime session_date
        string condition
        string experimenter
    }
    MEASUREMENT {
        string measurementID PK
        string sessionID FK
        string construct_name
        float score
        string instrument
        datetime timestamp
    }
    EXPERIMENT ||--o{ CONDITION : "has"
    EXPERIMENT {
        string experimentID PK
        string preregistration_id
        string design_type
        datetime start_date
    }
    CONDITION {
        string conditionID PK
        string experimentID FK
        string label
        string manipulation
    }
    EXPERIMENT ||--o{ SESSION : "contains"
```

## Diagram 5: Sequence Diagram — Pre-registered Experimental Workflow (序列圖：預注冊實驗流程)

```mermaid
sequenceDiagram
    participant Researcher
    participant OSF as OSF
    participant IRB as IRB/Ethics
    participant Lab as Lab/Data
    participant Stat as Statistical Software
    participant Journal
    Researcher->>OSF: Submit Preregistration
    OSF-->>Researcher: Registration Timestamp
    Researcher->>IRB: Submit Protocol
    IRB-->>Researcher: Approval
    Researcher->>Lab: Begin Data Collection
    Lab-->>Researcher: Raw Data
    Researcher->>Researcher: Lock Database
    Researcher->>Stat: Execute Pre-planned Analysis
    Stat-->>Researcher: Results + Effect Size + CI
    Researcher->>OSF: Submit Final Report
    Researcher->>Journal: Submit Manuscript
    Journal->>Reviewers: Peer Review
    Reviewers-->>Journal: Feedback
    Journal-->>Researcher: Decision
    Researcher->>OSF: Share Data + Code
    Note over Researcher,OSF: Open Science Compliance
```

---

# Summary / 總結 (Bilingual)

### EN (English)

PSYC7301 builds the **core intuition of scientific inquiry** through five mental models:

1. **Falsifiability** — Science demarcated from pseudo-science by vulnerability to evidence.
2. **Validity thinking** — Internal, external, construct, and statistical-conclusion validity are architectural design constraints, not post-hoc checks.
3. **Operationalization** — Measuring a variable is not the same as measuring a construct; nomological networks and IRT formalize the gap.
4. **Critical statistics** — p-values are continuous evidence indicators; effect sizes and CIs are the primary inferential language; Bayes Factors quantify evidence for the null.
5. **Research integrity** — Pre-registration, open data, registered reports, and disclosure are epistemic infrastructure, not bureaucratic overhead.

**Ultimate question**: What counts as "good enough" scientific evidence? This threshold is set by community consensus (e.g., Benjamin et al. 2018's $\alpha = .005$ proposal), institutional review, and replication success.

**HKU Core References**:
- American Psychological Association (2020). *Publication Manual* (7th ed.).
- Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.).
- Cumming, G. (2014). *The New Statistics*.
- Field, A. (2018). *Discovering Statistics Using IBM SPSS Statistics* (5th ed.).
- Navarro, D. & Foxcroft, D. (2019). *Learning Statistics with Jamovi*.
- Open Science Collaboration (2015). "Estimating the reproducibility of psychological science." *Science*, 349(6251).
- Shadish, W., Cook, T. & Campbell, D. (2002). *Experimental and Quasi-Experimental Designs*.

### 中 (Chinese)

PSYC7301 透過五個心智模型建立科學探究的核心直覺：

1. **可證偽性** — 科學與偽科學的分界在於對證據的脆弱性。
2. **效度思維** — 內部、外部、建構、統計結論四種效度是研究設計的架構限制，不是事後檢查。
3. **測量操作化** — 測量變項不等於測量建構；nomological network 與 IRT 形式化了這個鴻溝。
4. **統計批判使用** — p 值是連續證據指標；效應量與 CI 是主要推論語言；Bayes Factor 量化對虛無假設的證據。
5. **研究誠信** — 預注冊、開放數據、Registered Report、披露是認識論基礎設施，不是官僚負擔。

**終極問題**：什麼是「足夠好」的科學證據？這個門檻由社群共識（例如 Benjamin et al. 2018 提出的 $\alpha = .005$）、機構審查、複印成功決定。

**HKU 核心參考文獻**：
- American Psychological Association (2020). *Publication Manual* (7th ed.).
- Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.).
- Cumming, G. (2014). *The New Statistics*.
- Field, A. (2018). *Discovering Statistics Using IBM SPSS Statistics* (