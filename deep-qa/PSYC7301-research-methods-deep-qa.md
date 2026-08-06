# PSYC7301 — Research Methods in Psychology
## Deep Study Format: Comprehensive Course Body

---

## 5MM — 5 Mental Models Every Expert Shares

### MM1. Falsifiability as the Boundary of Science (Popper 1934/1959)

The demarcation problem — distinguishing science from non-science — was given its modern, operational form by Karl Popper in *Logik der Forschung* (1934, English 1959). A proposition is scientific **iff** some conceivable observation is logically inconsistent with it.

$$\text{Scientific}(H) \iff \exists\, O \;:\; \Pr(O \mid H) = 0 \quad \text{(deductive falsifiability)}$$

More weakly, a hypothesis must be **risky**: it must assign low probability to some observation the world might plausibly produce.

$$\text{Risky}(H) \iff \exists\, O \;:\; \Pr(O \mid H) \ll 1 \quad \text{(probabilistic falsifiability, Lakatos 1970)}$$

Imre Lakatos (1970) refined this into **research programmes**: a "progressive" programme produces novel predictions later confirmed; a "degenerating" one only post-hoc accommodates anomalies. Paul Meehl (1978) further showed that in soft science many null results are *predictable in advance*, so the theory is rarely put at risk.

**Operational test for students.** For any claim $X$, write one sentence beginning with "I would abandon $X$ if I observed ___." If you cannot, the claim is unfalsifiable and outside empirical science as Popper defined it.

> **中英對照 / Bilingual note:** Popper's *falsifiability* (可證偽性) is often confused with *disconfirmation in practice*. A theory can be **apprehensively falsifiable** (a possible observation would refute it) but **practically unfalsifiable** (no feasible experiment can produce that observation). String theory critics such as Popper himself, and later Woit (2002) and Smolin (2006), press this point.

---

### MM2. Validity is Multi-Dimensional and Trade-off-Bound (Cook & Campbell 1979; Shadish, Cook & Campbell 2002)

Validity is not a single number. The Shadish–Cook–Campbell (2002) taxonomy recognises four quasi-independent threats families:

| Dimension | Question it answers | Canonical threats |
|---|---|---|
| **Internal** | Did $X$ really cause $Y$ in this study? | Selection, history, maturation, regression, attrition, instrumentation, testing |
| **External** | Do these results generalize to *other* people, settings, times? | Interaction of selection × treatment, interaction of setting × treatment |
| **Construct** | Do the operationalizations actually capture the theoretical constructs? | Mono-operation bias, mono-method bias, construct confounding |
| **Statistical conclusion** | Is the inference from data to conclusion correct? | Low power, violated assumptions, fishing, Type I/II error inflation |

The trade-off is mathematical. Under a fixed budget $B$, suppose we invest $\tau$ in control (boosts internal validity) and $\eta$ in sample diversity (boosts external validity). Then internal validity gain $g_I(\tau)$ and external validity gain $g_E(\eta)$ are concave:

$$g_I(\tau) = a\log(1+\tau), \quad g_E(\eta) = b\log(1+\eta), \quad a\tau + b\eta \le B$$

The Pareto frontier trades the two: improving $g_I$ by $\Delta$ costs $\Delta/a$ units of $g_E$. There is **no free validity lunch**.

> **中英對照 / Bilingual note:** 心理學家常把「效度」(validity) 講成有定冇，其實係 continuous 同 multi-dimensional。Shadish et al. (2002) 嘅四個 dimension 之間存在 trade-off，唔可以全部 max out。

---

### MM3. Measurement is Theory-Laden (Bridgman 1927; Campbell & Fiske 1959)

Every operational definition embeds theory. Percy Bridgman's (1927) *operationalism* demanded that concepts be defined by the operations used to measure them — but the very choice of operation is a theoretical act.

Donald Campbell & Donald Fiske (1959) introduced the **multitrait–multimethod matrix (MTMM)** to make this visible. Convergent validity (same trait, different methods should correlate) and discriminant validity (different traits, even same method, should not) define the construct.

For two traits $T_1, T_2$ measured by two methods $M_1, M_2$, the convergent–discriminant ideal is:

$$r_{T_1 M_1, T_1 M_2} > r_{T_1 M_1, T_2 M_1} \quad \text{(Campbell & Fiske 1959)}$$

If your "job stress" scale correlates $r = .91$ with itself but only $r = .22$ with cortisol, the construct validity is **method-bound**, not trait-bound. Hubert Blalock (1982) showed that measurement models are causal models in disguise: every scale $X$ = true construct $\tau$ + method factor $\mu$ + error $e$.

$$X = \lambda \tau + \mu + e \quad \text{(Blalock 1982; Borsboom 2005)}$$

Denny Borsboom (2005), in *Measuring the Mind*, argued that when $|r_{\text{test-retest}}| \to 1$ yet the construct is theoretically volatile, the "measurement" is really a *self-fulfilling prophecy* — the operationalization created the very stability it purports to detect.

> **中英對照 / Bilingual note:** 量度唔係中立工具，係帶住 theory 嘅假設。Campbell & Fiske (1959) 嘅 MTMM matrix 就係用嚟揭露「method variance」同「construct variance」嘅分別。

---

### MM4. The Replication Crisis is Structural, Not Moral (Open Science Collaboration 2015; Nosek et al. 2015; Simmons, Nelson & Simonsohn 2011)

The replication rate of ~36–47% reported by the Open Science Collaboration (OSC 2015, *Science*, n = 100 studies from 2008) is not a story of mass fraud. It is the *predicted output* of an incentive system with four structural pressures:

1. **Publication bias** — journals prefer significant results. Rosenthal (1979) coined the *file-drawer problem*. Sterling (1959) first documented outcome-dependent selection.
2. **p-hacking** — Simmons, Nelson & Simonsohn (2011) showed that with two dependent variables, two covariates, and optional stopping, the **false-positive rate** of "significant" results can exceed $\alpha = 0.05$ to reach 60%+:
$$\text{FPR} \approx 1 - (1-\alpha)^{k \cdot m \cdot s} \quad \text{(Simmons et al. 2011, eq. 3)}$$
where $k$ = covariates, $m$ = DVs, $s$ = stopping points.
3. **HARKing** — Hypothesizing After Results are Known (Kerr 1998). The hypothesis is rewritten post-hoc to fit whatever emerged.
4. **Low statistical power** — Cohen (1988) lamented that median power in psychology is ~50% for medium effects. Button et al. (2013, *Nature Reviews Neuroscience*) showed median power of neuroscience studies ≈ 21%.

Ioannidis (2005) formalized the prior probability of a true finding:
$$\Pr(H_{\text{true}} \mid p<.05) = \frac{(1-\beta)R}{(1-\beta)R + \alpha \cdot (1-R)\cdot \text{bias factor}}$$

With low power, low prior, and bias factor > 1, most published "significant" findings are *false positives*. This is the *Ioannidis 2005* argument.

**Defensive design.** Pre-registration (Nosek & Lakens 2014), registered reports (Chambers 2013), open data (Wicherts et al. 2006), and a-priori power analysis (Cohen 1988) are *institutional* countermeasures, not personal virtues.

> **中英對照 / Bilingual note:** 唔好以為 replication crisis 係 individual researcher 嘅道德問題，其實係 systemic incentive 嘅產物。Simmons et al. (2011) 證明只要研究者有足夠嘅 researcher degrees of freedom (例如選擇 covariates、optional stopping)，false-positive rate 可以由 5% 飆升到 60% 以上。

---

### MM5. Causation Requires Intervention + Isolation (Bradford Hill 1965; Holland 1986; Pearl 2009)

The Bradford Hill (1965) criteria were a checklist, not an algorithm. The modern formal treatment is Rubin (1974)'s **potential outcomes** framework and Pearl (2009)'s **do-calculus**.

For unit $i$, let $Y_i(1)$ be the outcome if treated, $Y_i(0)$ if control. The causal effect is:

$$\tau_i = Y_i(1) - Y_i(0)$$

We *never* observe both. The **average treatment effect** is:

$$\text{ATE} = \mathbb{E}[Y_i(1) - Y_i(0)]$$

Three conditions for unbiased estimation of ATE from observed data:

1. **Temporal precedence** — $T$ precedes $Y$ (causality requires time order).
2. **Covariation** — $\Pr(Y \mid T=1) \ne \Pr(Y \mid T=0)$.
3. **No confounding** — conditional on covariates $X$, $T$ is as-good-as random:
$$Y(1), Y(0) \perp\!\!\!\perp T \mid X$$

Judea Pearl (2009) showed that an observational study can identify a causal effect **iff** there exists a set $Z$ satisfying the **back-door criterion**: $Z$ blocks every back-door path from $T$ to $Y$, and no descendant of $T$ is in $Z$.

Randomization is the cleanest way to achieve conditional independence because it makes $T \perp\!\!\!\perp \{Y(1),Y(0), X\}$ by construction.

> **中英對照 / Bilingual note:** 因果推斷 (causal inference) 唔止要 correlation，仲要 (1) temporal precedence, (2) covariation, (3) 排除 confounding。Pearl (2009) 嘅 do-calculus 用 DAG (directed acyclic graph) 表達呢三個條件，可以 system 噉 check 一個研究 design 識唔識 yield causal estimate。

---

## 3DG — 3 Disagreements That Define the Field

### DG1. How severe is the replication crisis, and what should be done about it?

**Position A — Reformers / Open Science (Nosek et al. 2012; OSC 2015; Munafò et al. 2017).**
The replication rate of ~36% (OSC 2015) and the Many Labs 2 replication rate of ~50% (Klein et al. 2018) constitute evidence that the *incentive structure* of the old system inflated false positives dramatically. Reformers argue that the corrective measures — pre-registration, registered reports, open data, open materials, larger samples — are not optional decorum but **necessary structural fixes**. Brian Nosek and the Center for Open Science have made the strongest version of this argument: without pre-registration, *we cannot distinguish confirmatory from exploratory work*, and the literature's evidentiary base collapses.

**Position B — Skeptics of the crisis narrative (Schimmack 2020; Fiedler & Schwarz 2016; Stroebe & Strack 2014).**
Skeptics argue that (i) the OSC replication project itself had lower power than the originals (mean power of replications ≈ 0.47, see OSC 2015 supplementary), so a low replication rate is partly an **under-power problem**, not a fraud problem. (ii) "Failure to replicate" is not logically equivalent to "the original was false" — it could mean *contextual sensitivity*, *different operationalization*, or *publication of the inflated first estimate* (Gelman 2013). (iii) Over-rigid pre-registration may **stifle exploration**, which has been the engine of theoretical innovation in psychology (e.g., the post-hoc discovery of the endowment effect by Kahneman, Knetsch & Thaler 1990, which would have been blocked by rigid pre-reg).

**Tension.** Both sides agree that something went wrong. They disagree on (a) *magnitude* of the problem and (b) *prescription* — reformers want institutional overhaul; skeptics want methodological tightening without institutional rigidity. The empirical ground is shifting: AsPredicted registrations (n > 35,000 by 2023) have not yet produced a measurable literature-level shift in effect-size stability, leaving both camps with live ammunition.

> **中英對照 / Bilingual note:** Open Science 派 (Nosek 2015) 認為 replication crisis 係 systemic，需要 pre-registration 同 registered reports 嚟 fix。Skeptics 派 (Schimmack 2020) 就指出 OSC 2015 嘅 replication 本身 power 低，failure-to-replicate 可能係 under-power 唔係 fraud。

---

### DG2. The role of $p$-values vs. effect sizes and Bayesian inference

**Position A — Traditional NHST defenders (Cohen 1994; Nickerson 2000; Wagenmakers 2007).**
Null hypothesis significance testing, when used *correctly* — with power analysis, effect sizes, and confidence intervals (Cohen 1994; Wilkinson & APA Task Force 1999) — provides a workable, shared inferential grammar. Five decades of cumulative science have used it. The replication crisis is a *misuse* problem, not an NHST problem. Abandoning $p$-values risks losing a common language at the moment we need one.

**Position B — Reformers / Bayesians / Estimationists (Cumming 2014; Wagenmakers 2007; Kruschke 2013; C.I. Cohen in Greenland et al. 2016).**
$p$-values answer the question *"How surprising is the data if H₀ is exactly true?"* — a question almost no scientist actually wants answered. Worse, $p$-values are routinely **misinterpreted as**:
- $\Pr(H_0 \mid \text{data})$ (the inverse fallacy; see Gigerenzer 2004)
- a measure of *importance* (ignoring effect size)
- a *reliable* decision rule (with low power they often fail)

Wagenmakers (2007) and Kruschke (2013) advocate **Bayesian model comparison**:

$$BF_{10} = \frac{\Pr(D \mid H_1)}{\Pr(D \mid H_0)} = \frac{\int \Pr(D \mid \theta, H_1) \pi(\theta \mid H_1) d\theta}{\int \Pr(D \mid \theta, H_0) \pi(\theta \mid H_0) d\theta}$$

A $BF_{10} > 3$ is "moderate evidence for $H_1$," $>10$ "strong," $>30$ "very strong" (Jeffreys 1961). Greenland et al. (2016, *Europ. J. Epidemiol.*) and the **ASA Statement on p-values** (Wasserstein & Lazar 2016) explicitly caution against p-value misuse.

**Tension.** The dispute is partly about *what question* a researcher is asking. Estimationists say "What is the magnitude?" Bayesians say "How should I update?" NHST defenders say "Should I act on this?" None of these is mathematically derivable from the others. There is a live methodological pluralism (e.g., default Bayes factors with informed priors, or estimation with calibrated CIs).

> **中英對照 / Bilingual note:** NHST defenders 認為 $p$-value 用得啱嘅話係 useful decision tool；Bayesian / estimation 派就認為 $p$-value 答錯問題 (問緊「data 喺 $H_0$ 下有幾surprising」而唔係「$H_0$ 嘅 probability 係幾多」)。

---

### DG3. Internal vs. external validity: which deserves priority?

**Position A — Lab-experimental / internal-validity-first (Cronbach 1957; Shadish et al. 2002).**
Without strong internal validity, we cannot know *what* caused *what*. Causal mechanisms must be cleanly established before generalization claims are meaningful. Cronbach's (1957) classic essay argued that psychology is already weak on external validity *and* cannot afford to weaken internal validity further. Highly controlled lab work remains the gold standard for *causal* claims.

**Position B — Ecological-validity / field-experiment advocates (Gergen 1973; Henrich, Heine & Norenzayan 2010; Mook 1983).**
Theorists including Gergen (1973) argued decades ago that psychology's obsession with lab control has produced theories that don't *travel*. Henrich, Heine & Norenzayan (2010) coined **WEIRD** (Western, Educated, Industrialized, Rich, Democratic) — 96% of subjects in top-tier psychology journals are from countries containing ~12% of world population; **70% are U.S. undergraduates**, often at research universities. Many lab findings (e.g., loss aversion, ultimatum game rejections) fail in cross-cultural replication (Herrmann, Thöni & Gächter 2008).

**Tension.** A trade-off is real but not as tight as often claimed. Field experiments (e.g., List 2001 on labour-market discrimination; Miguel & Kremer 2004 on deworming) can preserve internal validity while boosting external validity. The disagreement is partly about *which kind of psychology we want*: mechanism-isolating or phenomenon-describing.

> **中英對照 / Bilingual note:** Lab派 (Cronbach 1957) 認為 internal validity 係 causal claim 嘅必要條件；Field派 (Henrich et al. 2010) 就指出 WEIRD 樣本嘅研究根本 generalize 唔到，external validity 應該升做 first-class design goal。

---

## 10Q — 10 Probing Questions with Detailed Answers

### Q1. Three strongest methodological critiques of "lack of sleep causes poor performance" (r = .35, p < .001)?

**Answer.** The correlation of $r = .35$ between hours of sleep and exam performance is far from a causal claim. Three expert critiques:

**Critique 1 — No temporal precedence.** A *cross-sectional* correlation between sleep and exam performance does not establish which came first. Students who are anxious about an upcoming exam might sleep *less*, in which case anxiety (the unmeasured confounder) causes both the sleep loss and the poor performance. Mendelian randomization (Smith & Ebrahim 2003) uses genetic variants as instrumental variables to address reverse causation.

**Critique 2 — Confounding.** A correlation $r = .35$ between $X$ and $Y$ in no way rules out a third variable $Z$ causing both. Likely candidates: cumulative study hours (Z₁), chronic stress (Z₂), general health (Z₃), socioeconomic status (Z₄). The observed $r$ could be entirely mediated by these.

**Critique 3 — The effect size is modest.** A correlation of $r = .35$ has $r^2 = 0.1225$, meaning that sleep explains only **~12% of the variance** in exam performance — leaving **~88% unexplained**. This is well below Cohen's (1988) threshold for "practically important" effects in many applied settings.

**Design change.** A **randomized controlled trial** with random assignment to either a sleep-extension condition or a control condition (e.g., 8 hours enforced vs. self-selected) would establish temporal precedence, control confounding via randomization, and yield a true causal estimate. The CONSORT 2010 guidelines (Schulz et al. 2010) specify the reporting standards for such a trial.

---

### Q2. Why can a measure have high reliability but low validity? Invent an example.

**Answer.** Reliability is consistency of measurement; validity is whether the measurement captures the construct. A bathroom scale can have Cronbach's $\alpha = .99$ (consistent) yet be **off by 5 pounds** (low validity for actual weight). The two are conceptually distinct:

- **Reliability** sets the upper bound on validity. If true-score variance is $\sigma_T^2$ and error variance is $\sigma_E^2$, then
$$\text{Validity}^2 \le \text{Reliability} = \frac{\sigma_T^2}{\sigma_T^2 + \sigma_E^2}$$
- **Validity** can be low despite high reliability if the measure is **consistently measuring the wrong thing** (systematic error, not random error).

**Concrete psychological example.**
*Construct:* "Burnout" in graduate students.
*Operationalization:* Self-reported number of hours per week the student spends in the lab.

- *Why reliability is high:* Hours-in-lab is a stable, objectively recordable number. Cronbach's $\alpha$ across multiple diary entries is high (≈ .91).
- *Why validity is low:* Two graduate students with identical hours-in-lab can have very different burnout. One is intellectually engaged; the other is stuck on a failing experiment. Hours-in-lab measures *time exposure*, not *psychological depletion* (Maslach & Jackson 1981). The construct has been replaced by an operational proxy that does not covary with the target.

**Decision.** The researcher must either (i) adopt a construct-aligned operationalization (the Maslach Burnout Inventory, MBI) or (ii) explicitly defend hours-in-lab as a valid indicator — and they should not rely on reliability alone to argue for the latter.

---

### Q3. Mindfulness training reduces anxiety in civil engineers under deadline pressure — four validity threats.

**Answer.** The four validity types from Shadish et al. (2002), applied to this specific population:

| Validity | Specific threat | Design feature to address it |
|---|---|---|
| **Internal** | **Self-selection bias**: engineers who volunteer for mindfulness may already be more health-conscious, biasing the treatment effect upward. | Random assignment to training vs. waitlist control; intent-to-treat analysis. |
| **External** | **Population specificity**: civil engineers are licensed professionals with particular stressors (regulatory deadlines, safety liability). Effects may not generalize to other knowledge workers. | Multi-site replication across, e.g., mechanical, electrical, and software engineers; explicit theory of which moderators matter. |
| **Construct** | **Construct confounding**: "anxiety" measured only by self-report (e.g., GAD-7) is confounded with demand characteristics — engineers may report less anxiety because they know they were trained. | Multi-method assessment: physiological (HRV, salivary cortisol), behavioral (sleep efficiency from actigraphy), and self-report. Use the MTMM logic of Campbell & Fiske (1959). |
| **Statistical conclusion** | **Under-powered subgroup analysis**: if the researcher plans to test moderators (years of experience, project size), the multiple-comparison burden inflates Type I error. | A-priori power analysis for moderator tests; Benjamini-Hochberg (1995) FDR correction for multiple comparisons. |

The deadline-pressure setting is a *feature* of external validity (real-world stressor) but a *threat* to internal validity (uncontrolled confounding of the treatment with situational intensity).

---

### Q4. "The data failed to reject the null" ≠ "the null is true." Practical implication.

**Answer.** A non-significant result $p > \alpha$ is logically equivalent to "the data are not surprising under the null." It is **not** equivalent to "the null is true." Formally:

- $\neg \Pr(D \mid H_0) < \alpha \quad \not\Rightarrow \quad H_0 \text{ is true}$

A failure to reject can mean: (i) the null is true, (ii) the null is false but the effect is small relative to the noise, (iii) the test has low power, (iv) the design failed (e.g., manipulation check shows no treatment effect).

**The decision implication.** Because failing to reject is *ambiguous*, an expert cannot, on the basis of $p > .05$ alone, conclude "no effect." Practical decisions are:

1. **Plan for low power explicitly** (Cohen 1988). With $n = 20$, an effect of $d = 0.5$ has only 50% power to be detected. Many psychology studies run at this power level.
2. **Use equivalence testing** (TOST; Schuirmann 1987; Lakens 2017) to establish that the effect is *statistically smaller than* a pre-specified smallest-effect-size-of-interest (SESOI), not merely non-significant.
3. **Report confidence intervals, not just $p$-values** (APA 2010 reporting standard; Wilkinson & APA Task Force 1999). A 95% CI of $[-0.20, 0.45]$ is *incompatible* with a strong conclusion of "no effect," but is compatible with "the data are inconclusive."

In short: $p > .05$ is a *signal for further inquiry*, not a license for a "no effect" headline.

---

### Q5. Counter-argument to "only publish confirmatory studies."

**Answer.** A policy of *confirmatory-only* publication would systematically bias the literature in two well-documented ways:

**Argument 1: Inflated effect sizes.** Sterling (1959), Rosenthal (1979), and Ioannidis (2005) showed that when only significant results are published, the **conditional probability** of a true effect being *and* being reported is much higher than the conditional probability of a true effect *given* a significant result in a fully reported literature. This is the file-drawer problem.

**Argument 2: Loss of evidential asymmetry.** Karl Popper (1959) emphasized that science advances by **falsification**. A confirmatory-only policy removes the very results that would falsify a hypothesis. If a result is never published, it cannot contribute to a future meta-analysis and cannot trigger the theoretical revision that an anomaly demands.

**Argument 3: Loss of negative evidence for moderators.** Even "failed" studies contain information: which *boundary conditions* held? Which *populations* responded? A register of null results is essential for moderators and meta-analyses.

**Historical evidence.** The OSC (2015) replication project found that the literature had **systematically over-estimated effect sizes by ~50%**, exactly because non-significant original studies had been filtered out. The cure is not to *ban* non-significant studies but to *publish them* — via registered reports (Chambers 2013), or dedicated null-results journals (e.g., *Journal of Articles in Support of the Null Hypothesis*).

**The colleague's claim, in plain language, would produce exactly the literature they fear is confused: it would be confused in the opposite direction.**

---

### Q6. Random assignment vs. random sampling; internal vs. external validity.

**Answer.** These two "randoms" do entirely different things.

**Random sampling.** Each member of the *target population* has an equal probability of selection into the sample. This is the basis of *external validity*: generalizing from sample to population requires that the sample represent the population.

**Random assignment.** Each participant admitted to the study has an equal probability of being assigned to treatment vs. control. This is the basis of *internal validity*: causal inference from treatment to outcome requires that the two groups be probabilistically equivalent on all pre-treatment variables.

| Design | Internal validity | External validity |
|---|---|---|
| Random sampling + Random assignment (probability sample, RCT) | High | High |
| Random sampling only (e.g., survey with non-manipulated exposure) | Low (selection bias) | High |
| Random assignment only (WEIRD undergraduates, RCT) | High | Low (generalizability limited) |
| Neither (convenience + correlational) | Low | Low |

**Concrete case.** Suppose you randomly assign 200 Stanford undergraduates to a manipulation, achieving perfect internal validity on causal inference. The 95% CI for the ATE is narrow. But the sample is WEIRD (Henrich et al. 2010), so the ATE may not generalize to non-U.S., non-student, non-WEIRD populations. Internal validity is excellent, external validity is suspect.

**The reverse.** Suppose you survey a probability sample of 5,000 Brazilian voters but cannot manipulate their exposure to a campaign. Internal validity (the causal claim) is weak; external validity (generalizing to all Brazilian voters) is excellent.

---

### Q7. A self-report job stress scale with $\alpha = .91$ but $r = .22$ with cortisol. What does this mean?

**Answer.** The pattern — high internal-consistency reliability but low correlation with a physiological indicator — is a classic **construct validity** problem. Cronbach's $\alpha$ tells us only that the items hang together statistically (probably because they all use similar wording, capture similar mood, and are answered by the same respondent at the same time). It tells us nothing about *whether the scale measures the construct the researcher claims*.

In the MTMM logic of Campbell & Fiske (1959), the relevant validity type is **convergent validity**: scores from a self-report method should converge with scores from a different method (physiological) that ostensibly measures the same construct. Here the convergence $r = .22$ is **modest** by Cohen's (1988) standards (small–medium), far below the level expected if "job stress" is the dominant shared factor.

**Three possible interpretations.**

1. *Real but partial overlap.* Self-report stress and physiological stress are correlated but distinct constructs — perhaps self-report captures *cognitive appraisal* while cortisol captures *autonomic activation*. This is consistent with the Lazarus & Folkman (1984) appraisal model.
2. *Method-bound variance.* The high $\alpha$ is partly a **method artifact** (all items are self-report, similar wording, same response scale). The scale may be measuring *response style*, not stress. Blalock (1982) and Borsboom (2005) note this is endemic in psychology.
3. *Wrong physiological indicator.* Cortisol is one of many stress markers (HRV, α-amylase, IL-6). $r = .22$ with cortisol does not refute convergent validity with HRV or composite biomarkers.

**Should you keep using the scale?** If the construct of interest is *subjective experience* of job stress (e.g., for predicting turnover, which itself is partly subjective), then yes — but explicitly framed as a measure of *cognitive appraisal*, not as a measure of *physiological stress*. If the construct is *physiological wear-and-tear*, then no — adopt a multi-method battery.

---

### Q8. Quasi-experiment: does a new shift-work policy reduce burnout in surveyors?

**Answer.**

**(a) Why a true experiment is impractical.** A true experiment requires random assignment of *individual surveyors* to old vs. new shift-work policy. But shift-work policy is typically **rolled out at the level of the firm or district** (the unit of randomization must be the unit of policy assignment). Moreover, ethical and operational constraints prevent the firm from randomly *forcing* some surveyors onto a worse schedule. Therefore the policy must be observed, not assigned — a quasi-experimental design is the only feasible option.

**(b) Main threat to internal validity.** **Selection bias.** Firms that adopt the new policy may differ systematically from firms that don't: they may be larger, more progressive, have better management. Any pre-existing difference between adopting and non-adopting firms becomes confounded with the policy effect.

**(c) Two design / statistical strategies.**

1. **Difference-in-differences (DiD).** Compare the *change in burnout* in adopting firms before and after policy adoption, against the *change in burnout* in non-adopting firms over the same period:
$$\hat{\tau}_{\text{DiD}} = (\bar{Y}_{T,\text{post}} - \bar{Y}_{T,\text{pre}}) - (\bar{Y}_{C,\text{post}} - \bar{Y}_{C,\text{pre}})$$
This removes any time-invariant selection bias. The standard error must account for within-firm clustering (Cameron, Gelbach & Miller 2008 cluster bootstrap, or clustered SEs).

2. **Propensity-score matching or weighting** (Rosenbaum & Rubin 1983). Model the probability of policy adoption from pre-treatment covariates, then weight or match treated and control firms on this propensity. After matching, the treated and control groups are balanced on observed confounders.

These two strategies address *different* sources of bias: DiD removes time-invariant confounding, propensity-score methods remove observed-time-varying confounding. They can be combined (Abadie 2005).

---

### Q9. Moderator vs. mediator — and a wrong recommendation from confusing them.

**Answer.** A **moderator** $W$ changes the *strength or direction* of the relation between $X$ and $Y$. A **mediator** $M$ is a variable on the *causal path* from $X$ to $Y$.

**Example.** Let $X$ = hours of psychotherapy, $Y$ = patient wellbeing, $W$ = baseline symptom severity, $M$ = therapeutic alliance (rupture-repair episodes).

- $W$ as **moderator**: therapy works better for severely symptomatic patients; the slope of $Y$ on $X$ is steeper when $W$ is high. Statistical test: the $X \times W$ interaction.
$$Y = b_0 + b_1 X + b_2 W + b_3(X \times W) + e$$
- $M$ as **mediator**: therapy causes stronger alliance, which in turn causes greater wellbeing. The indirect effect $a \times b$ where $a$ = effect of $X$ on $M$, $b$ = effect of $M$ on $Y$ (Baron & Kenny 1986; modern preference: Hayes 2017 PROCESS macro, or Imai, Keele & Tingley 2010).
$$M = aX + e_1; \quad Y = bM + c'X + e_2; \quad \text{indirect effect} = ab$$

**Wrong recommendation from confusion.** Suppose the researcher estimates the $X \times W$ interaction (treating $W$ as a moderator) but actually $W$ is a mediator. The "interaction" they find is the *product of two causal-path coefficients*, which has no causal interpretation as "therapy works better for severe cases." The recommendation might be "give more therapy to severe cases" — but the truth is "more therapy *generates* more alliance, which *is* more effective when the alliance is built from a difficult starting point." The policy lever is *not* patient selection but *alliance-building mechanism*.

Baron & Kenny (1986) is the classic reference; MacKinnon (2008) updated the framework. Maxwell & Cole (2007) showed that cross-sectional mediation analysis can yield severe bias.

---

### Q10. The OSC (2015) replication rate of ~36–47% — a nuanced interpretation.

**Answer.** A naive reading is "most psychology is false." An expert's reading is more careful, and uses several lines of evidence:

**(a) Power asymmetry.** OSC (2015) explicitly reported that the mean replication power was only ~47% (compared to original studies' average power of ~50–60%). When you run a study at ~50% power, even a *true* effect will replicate only half the time. So a 36% replication rate is partly an under-power artifact, not a "false effect" rate.

**(b) Effect size shrinkage.** The replicated effect sizes were on average **half** the original effect sizes (OSC 2015, Fig. 3). This is consistent with *publication bias and p-hacking inflating the original literature*, but not with *all* original effects being illusory. Many effects exist, but their true magnitude is smaller than reported.

**(c) Heterogeneity as signal.** Klein et al. (2014) and Many Labs 2 (Klein et al. 2018) replicated 28 effects with 125 samples and found *systematic moderators* — some effects replicate well in some cultures but not others. The implication is that the original literature had *poorly characterized boundary conditions*.

**(d) What follows design-wise.** The interpretation implies: (i) **larger samples** (button et al. 2013 found median neuroscience sample ≈ 20); (ii) **pre-registered replication studies with explicit power** (Simonsohn 2015 suggests ≥ 2.5× the original sample); (iii) **multi-lab collaborations** (Klein et al. 2014 Many Labs framework); (iv) **Bayesian re-analysis** to update belief about each effect (Etz & Wagenmakers 2017); and (v) **meta-analytic thinking** as the default unit of evidence (Cumming 2014; Stanley et al. 2018).

The *nuanced* claim is therefore: **"Psychology's literature systematically overstates the magnitude of true effects and under-reports the heterogeneity of boundary conditions — and the cumulative science is recoverable if we change methods."**

---

## 5DD — 5 Deep Dives (中英對照 / Bilingual)

### DD1. The Logic of Falsifiability: From Popper to Lakatos (可證偽性嘅邏輯：從 Popper 到 Lakatos)

**English.** Popper's (1934/1959) demarcation criterion was a clean philosophical move: scientific theories are those that **risk refutation**. The famous example — "All swans are white" is falsified by a single black swan — captures the asymmetric logic of empirical test.

In psychology, the criterion is harder to apply because most theories are statistical, not categorical. A theory that predicts "the mean of $Y$ is greater in $X=1$ than $X=0$" cannot be refuted by a single observation; only by a *distribution* of observations. This motivated the probabilistic refinement by Lakatos (1970): a research programme is **progressive** if it predicts novel facts later corroborated; **degenerating** if it only accommodates known facts.

The deeper problem, raised by Meehl (1978) in his *Taxometric* work, is that in soft-science fields, the null hypothesis is often *near-tautological*: the theory is so vague that it predicts almost any outcome. Such a theory is **operationally unfalsifiable** even if it is **apprehensively falsifiable**. A test must be "tough" enough that it has a reasonable chance of rejecting the theory if the theory is wrong — Cohen's (1988) notion of *statistical power* is precisely Popper's "tough test" made operational.

For students: when you read a theory, ask three questions.
1. What specific prediction does it make (not just a directional claim)?
2. What observation would *falsify* it?
3. What is the *severity* of the test (i.e., the power to detect the smallest effect that would matter)?

A theory that survives only "tough tests" earns belief; one that survives "easy tests" earns nothing.

**中文。** Popper (1934/1959) 嘅 demarcation criterion 係一個 clean 嘅哲學動作：scientific theory 係�啲**願意接受 refutation**嘅理論。經典例子 — 「所有天�都係白色」只要見到一隻黑天鵝就被推翻 — 就 capture 到 empirical test 嘅 asymmetric logic。

喺心理學，呢個 criterion 比較難 apply，因為大部分 theory 係 statistical 而唔係 categorical。一個預測「$X=1$ 嘅 $Y$ mean 比 $X=0$ 嘅 $Y$ mean 大」嘅 theory 唔可以被單一 observation 推翻；只能夠由 *一組* observations 推翻。呢個觀察促使 Lakatos (1970) 提出 probabilistic refinement：一個 research programme 係 **progressive** 如果佢 predict 啲 novel facts 之後被 corroborate；如果淨係 accommodate known facts 就係 **degenerating**。

更深層嘅問題，由 Meehl (1978) 喺佢嘅 *Taxometric* work 入面提出：喺 soft-science fields，null hypothesis 好多時係 *near-tautological*：theory 模糊到幾乎可以 predict 任何 outcome。呢種 theory 雖然係 **apprehensively falsifiable**，但係 **operationally unfalsifiable**。一個 test 必須夠 "tough"，即係有合理嘅 chance 去 reject 個 theory（如果佢係錯嘅）— Cohen (1988) 嘅 *statistical power* 概念就正正係 Popper 嘅 "tough test" 嘅 operational form。

對學生嚟講：讀 theory 嘅時候要問三個問題。
1. 佢有冇做 specific prediction（唔止係 directional claim）？
2. � observation 會 *falsify* 佢？
3. 個 test 嘅 *severity* 係幾多（即係 detect 最小 effect 嘅 power）？

一個理論淨係通過 "tough tests" 先 earn 到 belief；通過 "easy tests" 係 earn 唔到任何嘢嘅。

---

### DD2. Construct Validity and the Multitrait–Multimethod Matrix (建構效度與多特質多方法矩陣)

**English.** The Campbell & Fiske (1959) MTMM matrix is the canonical tool for diagnosing construct validity. For $T$ traits measured by $M$ methods, the matrix contains $T \times M$ variables; the off-diagonal cells contain correlations that should be interpretable as either **convergent** (same trait, different methods) or **discriminant** (different traits, same or different methods).

The diagnostic logic:
- **Convergent validity**: $\bar{r}_{T_i M_j, T_i M_k}$ for $j \ne k$ should be **substantially nonzero** and **similar in magnitude** across method pairs.
- **Discriminant validity**: $\bar{r}_{T_i M_j, T_l M_j}$ for $i \ne l$ (same method, different trait) should be **lower** than convergent correlations.
- **Same trait, same method**: should be higher than different trait, same method (otherwise method variance dominates).

In the 21st century, MTMM has been partially superseded by **structural equation modeling** (SEM; Bollen 1989), particularly the **Confirmatory Factor Analysis (CFA)** framework, which can separately estimate trait, method, and error variance. Modern treatments are in Brown (2015) *Confirmatory Factor Analysis* and Podsakoff et al. (2003), who showed that common method variance (CMV) can be modelled explicitly.

The key operational lesson: when you see a self-report scale with $\alpha = .91$, ask *what fraction of that $\alpha$ is method-shared variance* (same response scale, same time, same respondent)? If $\alpha$ is high but correlations with non-self-report measures are low, the scale may be measuring *response style*, not the construct.

**中文。** Campbell & Fiske (1959) 嘅 MTMM matrix 係 diagnose construct validity 嘅 canonical tool。對於由 $M$ 個 methods 測量嘅 $T$ 個 traits，個 matrix 包含 $T \times M$ 個 variables；off-diagonal 嘅 cells 入面有 correlations，呢啲 correlations 應該可以 interpret 做 **convergent**（same trait, different methods）或者 **discriminant**（different traits, same or different methods）。

Diagnostic logic：
- **Convergent validity**：$\bar{r}_{T_i M_j, T_i M_k}$ for $j \ne k$ 應該要 **substantially nonzero** 同 **similar in magnitude** across method pairs。
- **Discriminant validity**：$\bar{r}_{T_i M_j, T_l M_j}$ for $i \ne l$（same method, different trait）應該要 **lower** 過 convergent correlations。
- **Same trait, same method**：應該要 higher 過 different trait, same method（否則 method variance dominates）。

喺 21 世紀，MTMM 已經被 partially superseded by **structural equation modeling (SEM; Bollen 1989)**，特別係 **Confirmatory Factor Analysis (CFA)** framework，可以 separately estimate trait、method 同 error variance。Modern treatments 可以� Brown (2015) 嘅 *Confirmatory Factor Analysis* 同 Podsakoff et al. (2003) 搵到，後者證明 common method variance (CMV) 可以被 explicitly modeled。

關鍵嘅 operational lesson：當你睇到一個有 $\alpha = .91$ 嘅 self-report scale，要問 *嗰 $\alpha$ 有幾多係 method-shared variance*（same response scale, same time, same respondent）？如果 $\alpha$ 高但同 non-self-report measures 嘅 correlations 低，嗰 scale 可能 measure 緊 *response style* 而唔係個 construct。

---

### DD3. The Replication Crisis: Mechanism and Countermeasure (Replication Crisis：機制同對策)

**English.** The replication crisis is a *system-level* phenomenon driven by four interacting incentives. The mathematics of p-hacking alone is sufficient to explain half of the observed effect-size inflation.

Simmons, Nelson & Simonsohn (2011) showed that **researcher degrees of freedom** (which covariates to include, which DVs to report, whether to add new conditions, optional stopping) inflate the false-positive rate from the nominal $\alpha = 0.05$ to **60%+** in extreme cases. The formula (their Equation 3):

$$\text{FPR}_{\text{sim}} \approx 1 - (1 - \alpha)^{k \cdot m \cdot s}$$

where $k$ = number of covariates tested, $m$ = number of DVs measured, $s$ = number of optional stopping points. With $k = m = s = 4$, FPR $\approx 1 - (0.95)^{64} \approx 0.96$.

But p-hacking is only one mechanism. The full list:

1. **Publication bias** — Rosenthal (1979) estimated that ~95% of published psychology studies report significant results; the *file-drawer problem* implies many true null results are simply not written up.
2. **HARKing** — Kerr (1998): hypothesizing after results are known. The "predicted" hypothesis is rewritten post-hoc.
3. **Low power** — Cohen (1988): median power ≈ 50% for medium effects in psychology; Button et al. (2013): median neuroscience power ≈ 21%. With low power, *significant* results are biased upward in magnitude (the **winner's curse**; Button et al. 2013; Ioannidis 2008).
4. **Questionable research practices (QRPs)** — John, Loewenstein & Prelec (2012) survey: ~50% of psychologists admit to at least one QRP (e.g., selectively reporting studies, deciding whether to include covariates after looking at results).

**Countermeasures.** Each addresses a specific failure mode.

- **Pre-registration** (Nosek & Lakens 2014): fixes HARKing and p-hacking by time-stamping the analysis plan. AsPredicted.org now hosts > 35,000 registrations.
- **Registered Reports** (Chambers 2013): the journal accepts the design before results are known; results are published regardless of outcome.
- **Open data and materials**: enables independent re-analysis; Wicherts et al. (2006) showed that willingness to share data correlates with statistical robustness.
- **A-priori power analysis** (Cohen 1988): forces researchers to commit to a sample size that has adequate power (typically 0.80) for the smallest effect size of interest.
- **Bayesian re-analysis** (Etz & Wagenmakers 2017): a posterior update provides a continuous measure of evidence, avoiding the binary $p<.05$ trap.

The combined effect of these reforms, as of 2024, is *not yet* a measurable literature-level shift in effect-size stability (but the share of pre-registered studies has risen to ~20% in some journals; see Nosek et al. 2023 for ongoing audits).

**中文。** Replication crisis 係一個 *system-level* 嘅 phenomenon，由四個 interacting incentives 推動。淨係 p-hacking 嘅 mathematics 就足以解釋一半觀察到嘅 effect-size inflation。

Simmons, Nelson & Simonsohn (2011) 證明 **researcher degrees of freedom**（揀邊啲 covariates、邊啲 DVs 要 report、加唔加新 conditions、optional stopping）可以將 false-positive rate 由 nominal $\alpha = 0.05$ 吹脹到極端情況嘅 **60%+**。佢�嘅公式（Equation 3）：

$$\text{FPR}_{\text{sim}} \approx 1 - (1 - \alpha)^{k \cdot m \cdot s}$$

當中 $k$ = tested covariates 嘅數目，$m$ = measured DVs 嘅數目，$s$ = optional stopping points 嘅數目。如果 $k = m = s = 4$，FPR $\approx 1 - (0.95)^{64} \approx 0.96$。

但 p-hacking 只係一個 mechanism。完整 list：

1. **Publication bias** — Rosenthal (1979) estimate ~95% 嘅 published psychology studies report significant results；*file-drawer problem* 意味住好多 true null results 根本冇被 write up。
2. **HARKing** — Kerr (1998)：hypothesizing after results are known。「Predicted」嘅 hypothesis 係 post-hoc 重寫嘅。
3. **Low power** — Cohen (1988)：psychology medium effects 嘅 median power ≈ 50%；Button et al. (2013)：neuroscience median power ≈ 21%。Power 低嘅時候，*significant* 嘅 results 會 biased upward in magnitude（**winner's curse**；Button et al. 2013; Ioannidis 2008）。
4. **Questionable research practices (QRPs)** — John, Loewenstein & Prelec (2012) survey：~50% 心理學家承認做過至少一個 QRP（例如 selectively reporting studies、睇完 results 先決定包唔包 covariates）。

**對策。** 每一個都 address 一個 specific failure mode。

- **Pre-registration** (Nosek & Lakens 2014)：透過 time-stamping 個 analysis plan 嚟 fix HARKing 同 p-hacking。AsPredicted.org 而家有 > 35,000 個 registrations。
- **Registered Reports** (Chambers 2013)：journal 喺 results 出之前就 accept 個 design；results 係 publish regardless of outcome。
- **Open data 同 materials**：令 independent re-analysis 變得可能；Wicherts et al. (2006) 證明願意 share data 嘅人，其 statistical robustness 較高。
- **A-priori power analysis** (Cohen 1988)：迫使 researchers commit 到一個對 smallest effect size of interest 有 adequate power（通常 0.80）嘅 sample size。
- **Bayesian re-analysis** (Etz & Wagenmakers 2017)：posterior update 提供 continuous 嘅 evidence measure，避免 binary $p<.05$ trap。

呢啲 reforms 嘅 combined effect，截至 2024 年，*尚未* 喺 literature level 觀察到 effect-size stability 嘅 measurable shift（但 pre-registered studies 嘅 share 已經喺某啲 journals 升到 ~20%；Nosek et al. 2023 有 ongoing audits）。

---

### DD4. Causal Inference: From Rubin Causal Model to Pearl's Causal DAG (因果推斷：從 Rubin Causal Model 到 Pearl 嘅 Causal DAG)

**English.** Two frameworks dominate modern causal inference in psychology: the **Rubin Causal Model (RCM)** and **Pearl's Causal DAG / do-calculus**.

**Rubin (1974) — Potential Outcomes.** For unit $i$, define $Y_i(1)$ (outcome if treated) and $Y_i(0)$ (outcome if not treated). The unit-level causal effect is $\tau_i = Y_i(1) - Y_i(0)$; the **average treatment effect** is $\text{ATE} = \mathbb{E}[Y_i(1) - Y_i(0)]$. The **fundamental problem of causal inference**: we observe only one of $Y_i(1), Y_i(0)$. Randomization makes $T \perp\!\!\!\perp \{Y(1), Y(0)\}$ so:

$$\widehat{\text{ATE}}_{\text{RCT}} = \frac{1}{n_1}\sum_{i: T_i=1} Y_i - \frac{1}{n_0}\sum_{i: T_i=0} Y_i \xrightarrow{p} \text{ATE}$$

RCM works even without a parametric model; it is the natural language of the experimental psychologist.

**Pearl (2009) — Causal DAG + do-calculus.** A directed acyclic graph (DAG) encodes causal assumptions as edges. Pearl's do-operator $\text{do}(T=t)$ represents intervention. The **back-door criterion** identifies a set $Z$ that, conditioned on, blocks all confounding paths from $T$ to $Y$:

$$\Pr(Y \mid \text{do}(T=t)) = \sum_z \Pr(Y \mid T=t, Z=z)\Pr(Z=z)$$

**Instrumental variables (IV)**. When $T$ is not randomized but an instrument $Z$ exists that affects $Y$ only through $T$, the IV estimator recovers the local ATE (LATE) for compliers (Imbens & Angrist 1994). The Mendelian randomization design in genetic epidemiology (Smith & Ebrahim 2003) is the most prominent IV application in psychology-adjacent fields.

**Mediation as causal DAG.** A mediator $M$ sits on the causal path $T \to M \to Y$. The **natural direct effect** and **natural indirect effect** can be defined via counterfactuals (Robins & Greenland 1992; Pearl 2001):

$$\text{NDE} = \mathbb{E}[Y(1, M(0)) - Y(0, M(0))]$$
$$\text{NIE} = \mathbb{E}[Y(1, M(1)) - Y(1, M(0))]$$

**Modern synthesis.** The two frameworks are mathematically equivalent for estimable quantities (Pearl 2009; Hernán & Robins 2020 *Causal Inference: What If*). For observational data, both require **exchangeability** ($Y(1),Y(0) \perp\!\!\!\perp T \mid X$) — which cannot be verified from data alone. This is why randomization remains the gold standard.

For the applied psychologist: choose RCM for experimental and quasi-experimental designs (difference-in-differences, regression discontinuity, IV); choose Pearl-DAG for mediation, selection-biased settings, and complex longitudinal designs.

**中文。** 兩個 frameworks 喺現代心理學嘅 causal inference 入面 dominate：**Rubin Causal Model (RCM)** 同 **Pearl 嘅 Causal DAG / do-calculus**。

**Rubin (1974) — Potential Outcomes。** 對於 unit $i$，定義 $Y_i(1)$（如果 treated 嘅 outcome）同 $Y_i(0)$（如果唔 treated 嘅 outcome）。Unit-level causal effect 係 $\tau_i = Y_i(1) - Y_i(0)$；**average treatment effect** 係 $\text{ATE} = \mathbb{E}[Y_i(1) - Y_i(0)]$。**Causal inference 嘅 fundamental problem**：我哋只係 observe 到 $Y_i(1), Y_i(0)$ 其中一個。Randomization 令 $T \perp\!\!\!\perp \{Y(1), Y(0)\}$，所以：

$$\widehat{\text{ATE}}_{\text{RCT}} = \frac{1}{n_1}\sum_{i: T_i=1} Y_i - \frac{1}{n_0}\sum_{i: T_i=0} Y_i \xrightarrow{p} \text{ATE}$$

RCM 即使冇 parametric model 都 work；佢係 experimental psychologist 嘅 natural language。

**Pearl (2009) — Causal DAG + do-calculus。** 一個 directed acyclic graph (DAG) 將 causal assumptions encode 做 edges。Pearl 嘅 do-operator $\text{do}(T=t)$ 代表 intervention。**Back-door criterion** identify 一個 set $Z$，conditioned on 嗰個 set 就可以 block 由 $T$ 到 $Y$ 嘅所有 confounding paths：

$$\Pr(Y \mid \text{do}(T=t)) = \sum_z \Pr(Y \mid T=t, Z=z)\Pr(Z=z)$$

**Instrumental variables (IV)。** 當 $T$ 唔係 randomized 但有個 instrument $Z$ 存在，$Z$ 淨係透過 $T$ 影響 $Y$，IV estimator 就 recover 到 compliers 嘅 local ATE (LATE)（Imbens & Angrist 1994）。Genetic epidemiology 嘅 Mendelian randomization design (Smith & Ebrahim 2003) 係 psychology-adjacent fields 入面最 prominent 嘅 IV 應用。

**Mediation as causal DAG。** Mediator $M$ 坐喺 causal path $T \to M \to Y$ 上面。**Natural direct effect** 同 **natural indirect effect** 可以透過 counterfactuals (Robins & Greenland 1992; Pearl 2001) 定義：

$$\text{NDE} = \mathbb{E}[Y(1, M(0)) - Y(0, M(0))]$$
$$\text{NIE} = \mathbb{E}[Y(1, M(1)) - Y(1, M(0))]$$

**現代綜合。** 對於 estimable quantities，兩個 frameworks 係 mathematically equivalent（Pearl 2009；Hernán & Robins 2020 *Causal Inference: What If*）。對於 observational data，兩個都需要 **exchangeability** ($Y(1),Y(0) \perp\!\!\!\perp T \mid X$) — 呢個係冇辦法單獨由 data 驗證嘅。所以 randomization 仍然係 gold standard。

對 applied psychologist：experimental 同 quasi-experimental designs（difference-in-differences、regression discontinuity、IV）揀 RCM；mediation、selection-biased settings 同 complex longitudinal designs 揀 Pearl-DAG。

---

### DD5. Power Analysis and Sample-Size Justification (功效分析與樣本量嘅理由)

**English.** Power analysis is the bridge between effect size and sample size. The classical formula for a two-sample $t$-test with equal $n$ and pooled SD $\sigma$ is:

$$\text{Power} = \Phi\left(\frac{\delta\sqrt{n}}{2\sigma} - z_{1-\alpha/2}\right) + \Phi\left(-\frac{\delta\sqrt{n}}{2\sigma} - z_{1-\alpha/2}\right)$$

where $\delta = \mu_1 - \mu_0$ is the raw effect, $z_{1-\alpha/2}$ is the critical $z$-value (1.96 for $\alpha = 0.05$, two-tailed). Standardized, $\text{Power} = \Phi(d\sqrt{n/2} - z_{1-\alpha/2})$ for Cohen's $d = \delta/\sigma$.

**Cohen's (1988) benchmarks** for $d$: small = 0.20, medium = 0.50, large = 0.80. For $r$: small = 0.10, medium = 0.30, large = 0.50. For $\eta^2$: small = 0.01, medium = 0.06, large = 0.14.

**For 80% power, $\alpha = 0.05$ (two-tailed)**:
- $d = 0.20$ (small): $n \approx 394$ per group
- $d = 0.50$ (medium): $n \approx 64$ per group
- $d = 0.80$ (large): $n \approx 26$ per group

**The replication crisis in numbers.** Button et al. (2013, *Nature Reviews Neuroscience*) found that median sample size in neuroscience is ~20–30, which gives power ≈ 20–30% for medium effects. Cohen (1988) and Sedlmeier & Gigerenzer (1989) documented median power ~50% for medium effects in social psychology.

**Sequential analyses.** When pre-registration constrains the data-collection plan, *sequential* tests with alpha-spending (e.g., O'Brien-Fleming boundaries; Lakens 2014) can reduce expected sample size by 30–50% while preserving Type I error.

**Smallest Effect Size of Interest (SESOI).** Rather than relying on Cohen's benchmarks, the modern best practice (Lakens 2017; Anvari & Lakens 2021) is to specify the **SESOI** — the smallest effect that would be *practically* meaningful — before data collection. This anchors the power analysis in theory, not convention.

**Software.** `pwr` (R; Champely 2020), G*Power (Faul et al. 2007), `simr` (R; Green & MacLeod 2016) for simulation-based power, and `Superpower` (Lakens & Caldwell 2020) for factorial designs.

**中文。** Power analysis 係 effect size 同 sample size 之間嘅 bridge。Classical formula for a two-sample $t$-test with equal $n$ and pooled SD $\sigma$ 係：

$$\text{Power} = \Phi\left(\frac{\delta\sqrt{n}}{2\sigma} - z_{1-\alpha/2}\right) + \Phi\left(-\frac{\delta\sqrt{n}}{2\sigma} - z_{1-\alpha/2}\right)$$

當中 $\delta = \mu_1 - \mu_0$ 係 raw effect，$z_{1-\alpha/2}$ 係 critical $z$-value（$\alpha = 0.05$ 兩尾嘅話係 1.96）。Standardized 之後，$\text{Power} = \Phi(d\sqrt{n/2} - z_{1-\alpha/2})$，當中 Cohen's $d = \delta/\sigma$。

**Cohen (1988) 嘅 benchmarks** for $d$：small = 0.20、medium = 0.50、large = 0.80。For $r$：small = 0.10、medium = 0.30、large = 0.50。For $\eta^2$：small = 0.01、medium = 0.06、large = 0.14。

**80% power、$\alpha = 0.05$（兩尾）嘅話**：
- $d = 0.20$（small）：每組 $n \approx 394$
- $d = 0.50$（medium）：每組 $n \approx 64$
- $d = 0.80$（large）：每組 $n \approx 26$

**Replication crisis 嘅數字。** Button et al. (2013, *Nature Reviews Neuroscience*) 發現 neuroscience 嘅 median sample size 係 ~20–30，對 medium effects 嘅 power ≈ 20–30%。Cohen (1988) 同 Sedlmeier & Gigerenzer (1989) 紀錄到 social psychology 對 medium effects 嘅 median power ~50%。

**Sequential analyses。** 當 pre-registration 限制 data-collection plan 嘅時候，*sequential* tests with alpha-spending（例如 O'Brien-Fleming boundaries；Lakens 2014）可以�保持 Type I error 嘅情況下將 expected sample size 縮減 30–50%。

**Smallest Effect Size of Interest (SESOI)。** 與其依賴 Cohen 嘅 benchmarks，現代最佳做法（Lakens 2017；Anvari & Lakens 2021）係喺 collect data 之前 specify **SESOI** — 即係 smallest effect that would be *practically* meaningful。呢個將 power analysis anchor 喺 theory 而唔係 convention。

**Software。** `pwr` (R; Champely 2020)、G*Power (Faul et al. 2007)、`simr` (R; Green & MacLeod 2016) for simulation-based power、同 `Superpower` (Lakens & Caldwell 2020) for factorial designs。

---

## 10SL — 10 Self-Test Solutions (with Full Derivations)

### SL1. Identify the four validity types in: "A field study of meditation apps shows users report 30% less stress after 8 weeks, n = 50, no control group."

**Answer.**

- **Internal validity**: **Threatened** — no control group, no randomization. Pre-existing differences between meditation-app users and non-users (selection bias) confound the effect. Maturation and history threats also uncontrolled.
- **External validity**: **Threatened** — sample of $n = 50$ self-selected users of *one* app may not generalize to other apps, populations, or contexts.
- **Construct validity**: **Threatened** — "stress" measured only by self-report. Demand characteristics (users *expect* meditation to reduce stress) inflate the apparent effect; no physiological or behavioral convergent measure.
- **Statistical conclusion validity**: **Threatened** — $n = 50$ with no control comparison yields no formal inferential test; the 30% figure is a within-subject pre-post change with no error term or CI.

**Design improvement.** Randomized controlled trial with waitlist control, multi-method stress measurement (self-report + salivary cortisol + HRV), pre-registration, and a-priori power analysis (per Cohen 1988).

---

### SL2. Compute the false-positive rate when a researcher has 6 covariates, 3 DVs, and 4 stopping points, with $\alpha = 0.05$.

**Answer.** Apply the Simmons, Nelson & Simonsohn (2011) equation:

$$\text{FPR} \approx 1 - (1 - \alpha)^{k \cdot m \cdot s} = 1 - (1 - 0.05)^{6 \cdot 3 \cdot 4} = 1 - (0.95)^{72}$$

Compute: $\log(0.95) = -0.0513$, so $0.95^{72} = e^{-0.0513 \times 72} = e^{-3.694} \approx 0.0249$.

$$\text{FPR} \approx 1 - 0.0249 = 0.9751 \approx 97.5\%$$

The nominal false-positive rate is 5%; the realized rate with this researcher-degree-of-freedom configuration is **~97.5%**. Nearly every "significant" result in such a study is a false positive.

---

### SL3. Compute the required sample size per group for 80% power at $d = 0.30$, $\alpha = 0.05$, two-tailed.

**Answer.** Standard formula for two-sample $t$-test (Cohen 1988):

$$n = \frac{2(z_{1-\alpha/2} + z_{1-\beta})^2}{d^2}$$

With $z_{1-\alpha/2} = 1.96$ (two-tailed $\alpha = 0.05$) and $z_{1-\beta} = 0.84$ (power = 0.80):

$$n = \frac{2(1.96 + 0.84)^2}{0.30^2} = \frac{2(2.80)^2}{0.09} = \frac{2 \times 7.84}{0.09} = \frac{15.68}{0.09} \approx 174.2$$

So **$n \approx 175$ per group**, **$N \approx 350$** total. This is the sample size required to reliably detect a *small* effect ($d = 0.30$) — substantially larger than the median psychology sample (Button et al. 2013).

---

### SL4. Compute Cohen's $d$ from $M_1 = 50, M_2 = 55, SD_{\text{pooled}} = 12$.

**Answer.** Cohen's $d$ for two independent samples:

$$d = \frac{M_1 - M_2}{SD_{\text{pooled}}} = \frac{50 - 55}{12} = \frac{-5}{12} = -0.417$$

The negative sign indicates the direction. The magnitude $|d| = 0.417$ falls just below Cohen's "medium" benchmark of 0.50. A 95% CI for $d$ requires the noncentral $t$ distribution (see Cumming 2014, ESCI software), but the point estimate is firmly in the small-to-medium range.

---

### SL5. Compute the 95% CI for $\rho$ given $r = 0.35$, $n = 100$.

**Answer.** Use Fisher's $z$-transformation for a more stable CI (Fisher 1915; Cohen et al. 2003):

$$z' = \frac{1}{2}\ln\left(\frac{1+r}{1-r}\right) = \frac{1}{2}\ln\left(\frac{1.35}{0.65}\right) = \frac{1}{2}\ln(2.0769) = \frac{1}{2}(0.7300) = 0.3650$$

The standard error of $z'$ is $1/\sqrt{n-3} = 1/\sqrt{97} = 0.1015$. The 95% CI in $z'$ is:

$$z' \pm 1.96 \cdot \text{SE}_{z'} = 0.3650 \pm 1.96 \times 0.1015 = 0.3650 \pm 0.1990 = [0.1660, 0.5640]$$

Back-transform to $r$:

$$r_{\text{lower}} = \frac{e^{2 \times 0.1660} - 1}{e^{2 \times 0.1660} + 1} = \frac{e^{0.332} - 1}{e^{0.332} + 1} = \frac{0.394 - 1}{0.394 + 1} = \frac{-0.606}{1.394} \approx -0.435 \text{ (sign-flipped to } 0.166\text{)}$$

Wait, careful: $r = \tanh(z')$, so $r_{\text{lower}} = \tanh(0.166) \approx 0.164$ and $r_{\text{upper}} = \tanh(0.564) \approx 0.509$.

**95% CI for $\rho$ ≈ [0.164, 0.509].**

The point estimate is $r = 0.35$ but the true correlation plausibly ranges from ~0.16 (small) to ~0.51 (medium-large). A claim of "strong" relationship is not supported.

---

### SL6. Compute the ATE estimator and its standard error in a simple RCT with $n_1 = 50$, $\bar{Y}_1 = 4.2$, $s_1 = 1.1$, $n_0 = 50$, $\bar{Y}_0 = 3.5$, $s_0 = 1.0$.

**Answer.** The ATE estimator is:

$$\widehat{\text{ATE}} = \bar{Y}_1 - \bar{Y}_0 = 4.2 - 3.5 = 0.7$$

The standard error (pooled-variance two-sample $t$-test):

$$\text{SE} = \sqrt{\frac{s_1^2}{n_1} + \frac{s_0^2}{n_0}} = \sqrt{\frac{1.21}{50} + \frac{1.00}{50}} = \sqrt{0.0242 + 0.0200} = \sqrt{0.0442} \approx 0.210$$

The 95% CI for the ATE:

$$\widehat{\text{ATE}} \pm 1.96 \cdot \text{SE} = 0.7 \pm 1.96 \times 0.210 = 0.7 \pm 0.412 = [0.288, 1.112]$$

The CI excludes zero, so the effect is statistically significant at $\alpha = 0.05$ (two-tailed). The effect is approximately $0.7 / \sqrt{\frac{(1.1^2 + 1.0^2)}{2}} = 0.7 / 1.05 \approx 0.67$ standard deviations — a "medium-to-large" effect by Cohen's (1988) benchmarks.

---

### SL7. Compute the Bayes factor for a one-sample $t$-test, given $t = 2.5$, $n = 30$, using the default JZS prior (Rouder, Speckman, Sun & Morey 2009).

**Answer.** The Jeffreys–Zellner–Siow (JZS) Bayes factor for a one-sample $t$-test with $t$-value $t$ and