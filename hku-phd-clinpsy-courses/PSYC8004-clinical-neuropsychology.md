# PSYC8004 — Clinical Neuropsychology (PhD)
## Deep Study Format Course Body

---

# 5MM — Five Mental Models

> Five doctoral-level mental models that organize the chaos of clinical neuropsychology. Each model is anchored to a real scholar, a real year, a real equation or quantitative threshold, and a real clinical consequence. Memorize the *frame*, not the fact.

---

## MM-1: The Luria / Benton Brain-Behavior Taxonomy

**The model:** Alexander Luria's (Luria 1966, 1973) three-unit functional brain model — (1) brainstem/reticular (arousal/tonus), (2) posterior cortical (input/sensory), (3) anterior cortical (output/planning/executive) — combined with Arthur Benton's (Benton 1968, 1994) category-fluency × phonemic-fluency dissociation. The clinician who holds this model can predict *where* a deficit will land before seeing the scan.

**The equation (test-theoretic form):**

$$z_{ij} = \frac{X_{ij} - \mu_j}{\sigma_j}$$

where $X_{ij}$ is the raw score of patient $i$ on test $j$, $\mu_j, \sigma_j$ are age/education-corrected normative means and SDs (Wechsler 2008; Strauss et al. 2006). A domain is "impaired" when $z \le -1.5$ (per Heilman & Valenstein 2011; Lezak et al. 2012) and the pattern of $z$'s — not any single one — drives localization.

**Key numbers:**

| Threshold | Definition | Citation |
|---|---|---|
| $z \le -1.5$ | Mild impairment | Lezak et al. 2012 |
| $z \le -2.0$ | Definite impairment | Petersen et al. 1999 (MCI criteria) |
| $\Delta z \ge 1.0$ between two domains | Meaningful dissociation | Kaplan 1988 |
| Base rate of impairment, healthy adults, age 70 | ~13–22% expected $z\le-1.5$ |Binder et al. 2009 |

**Luria (1966)** *Higher Cortical Functions in Man*. Luria (1973) *The Working Brain*. **Benton (1968)** *Neurological Foundations of Psychiatry*. **Benton, Hamsher, Varney & Spreen (1994)** *Contributions to Neuropsychological Assessment*. **Wechsler (2008)** WAIS-IV Technical & Interpretive Manual. **Kaplan (1988)** "The process approach to neuropsychological assessment." **Heilman & Valenstein (2011)** *Clinical Neuropsychology* (5th ed.). **Lezak, Howieson, Bigler & Tranel (2012)** *Neuropsychological Assessment* (5th ed.). **Binder, Iverson & Brooks (2009)** "To err is human: 'Abnormal' neuropsychological test scores and base rates of low test scores in healthy adults."

**Clinical use:** A 60-year-old with $z=-2.4$ on phonemic fluency (FAS) but $z=-0.6$ on category fluency (animals) implicates dorsolateral prefrontal-subcortical dysfunction (left > right) more than temporal-lobe semantic breakdown — exactly the inversion Benton (1968) predicted for frontal vs. temporal patients.

---

## MM-2: The Heaton Normative-Comparison Engine

**The model:** Robert Heaton and colleagues' (Heaton, Grant & Matthews 1991; Heaton et al. 2004) demographically-corrected standard-score approach: every raw score must be passed through a regression on age, education, sex, and (often) race/ethnicity before it is interpreted. The clinician who does not hold this model will pathologize normal elderly, normal less-educated, and normal non-Western patients at alarming rates (see MM-2 base-rate problem in 5MR class diagram).

**The equation (demographic correction):**

$$z_{ij} = \frac{X_{ij} - (\beta_{0j} + \beta_{1j}\text{Age}_i + \beta_{2j}\text{Edu}_i + \beta_{3j}\text{Sex}_i + \beta_{4j}\text{Eth}_i)}{\sigma_{j|\text{demo}}}$$

The residual $z_{ij}$ is the "demographically-pure" deficit index. Note that $\beta_{4j}$ (ethnicity) is itself contested (see 3DG-2).

**Key numbers:**

| Effect | Magnitude | Citation |
|---|---|---|
| 1 year of age, WAIS-IV PSI | $r \approx -0.30$ to $-0.45$ across subtests | Wechsler 2008 |
| 1 year of education, RBANS | ~0.2 SD on index scores | Randolph et al. 1998 |
| Sex difference, CVLT-II Trial 1–5 | $d = 0.3$–$0.4$ female advantage | Delis et al. 2000 |
| Cross-cultural effect (HK Cantonese vs. US English, Boston Naming) | $d \approx -0.6$ to $-1.0$ | Cheung et al. 2018 |

**Heaton, Grant & Matthews (1991)** *Comprehensive Norms for an Expanded Halstead-Reitan Battery*. **Heaton, Miller, Taylor & Grant (2004)** *Revised Comprehensive Norms for an Expanded Halstead-Reitan Battery*. **Randolph, Tierney, Mohr & Chase (1998)** "The Repeatable Battery for the Assessment of Neuropsychological Status (RBANS)." **Delis, Kramer, Kaplan & Ober (2000)** *CVLT-II Manual*. **Cheung, Chan, Cheuk, et al. (2018)** "Cognitive assessment for older Chinese adults: a Hong Kong normative study."

**Clinical use:** A 78-year-old, 4-year-educated, Cantonese-speaking HK woman with raw CVLT-II Trial 5 = 52 is *not* impaired when demographically corrected; her $z$ may be $\approx -0.8$, within normal limits. This is the difference between an avoidable misdiagnosis and a defensible report.

---

## MM-3: The Lezak Performance-Validity Imperative

**The model:** Muriel Lezak (Lezak 1979, 1988; Lezak et al. 2012) formalized the requirement that no profile can be interpreted unless performance validity has been demonstrated. Failure on PVT (Performance Validity Test) at $\ge 50\%$ specificity threshold invalidates the entire battery — this is not optional, it is *epistemic*. The 2019 AACN/NAN position (Sweet et al. 2021) — which Lezak's principle enabled — codifies this into professional practice.

**The equation (Larrabee cut-score logic):**

$$\text{Test}_i: \text{Fail} \iff \text{score}_i \le \text{cut}_i$$

where $\text{cut}_i$ is set so that $\le 10\%$ of healthy simulators fail (high specificity). Empirical benchmarks per Larrabee (2014):

| PVT | Cut | Sensitivity (mTBI) | Specificity (simulation) |
|---|---|---|---|
| TOMM-1 | $\le 41/50$ | 0.45 | 0.94 |
| TOMM-2 | $\le 42/50$ | 0.40 | 0.95 |
| VSVT | $\le 16/18$ easy items | 0.65 | 0.90 |
| WMT | $\le$ specified | 0.50–0.65 | 0.85–0.95 |

A diagnosis reached *without* documented validity is not a diagnosis; it is a hypothesis.

**Key numbers:**

| Prevalence | Source |
|---|---|
| ~15–20% of medico-legal TBI examinees fail PVT | Larrabee 2012 |
| Base rate of poor effort in clinical samples | 5–10% |
| Specificity floor for acceptable PVT | $\ge 0.90$ |

**Larrabee (2012)** "Forensic neuropsychology." In *Handbook of Forensic Neuropsychology*. **Larrabee (2014)** "Performance validity and symptom validity in neuropsychological assessment." **Lezak (1979, 1988)** *Neuropsychological Assessment* (1st & 2nd eds.). **Sweet, Heilbronner, Morgan, et al. (2021)** "American Academy of Clinical Neuropsychology (AACN) 2021 consensus statement on the use of performance validity tests."

**Clinical use:** A patient with CVLT-II Trial 5 = 32, Rey-15 recognition false positives = 6, and TOMM-1 = 32/50 — every score is "impaired," but the entire profile is non-diagnostic until motivation is established. Without this model the clinician writes a fraudulent report.

---

## MM-4: The Petersen Mild Cognitive Impairment (MCI) Predictive Engine

**The model:** Ronald Petersen (Petersen et al. 1999, 2014) crystallized MCI as a clinicopathological stage — objective cognitive impairment ($\approx 1.5$ SD below norm) in $\ge 1$ domain with preserved activities of daily living and *not demented*. This is not a label; it is a *forecast engine* with empirically calibrated conversion rates.

**The equation (progression model):**

$$P_{\text{convert to AD within t years}} = f(\text{baseline severity}, \text{biomarker status}, \text{age})$$

Petersen et al. (1999): ~12% per year conversion to AD for amnestic MCI in a clinical sample (vs. ~1–2% per year in healthy elderly). **Albert et al. (2011)** revised criteria added biomarker tiers (A/T/N).

**Key numbers:**

| Marker | Annual conversion to AD | Citation |
|---|---|---|
| Amnestic MCI, single-domain | 6–10%/yr | Petersen et al. 1999 |
| Amnestic MCI, multi-domain | 12–15%/yr | Petersen 2004 |
| MCI + CSF Aβ42 ↓ + tau ↑ | 20–25%/yr | Hansson 2006 |
| MCI + hippocampal atrophy (MTA score $\ge 2$) | ~15%/yr | Jack et al. 2018 |

**Petersen, Smith, Waring, et al. (1999)** "Mild cognitive impairment." *Archives of Neurology*. **Petersen (2004)** "Mild cognitive impairment as a diagnostic entity." *Journal of Internal Medicine*. **Albert, DeKosky, Dickson, et al. (2011)** "The diagnosis of mild cognitive impairment due to Alzheimer's disease." *Alzheimer's & Dementia*. **Hansson (2006)** "Biomarkers for Alzheimer's disease in clinical practice." *Lancet Neurology*. **Jack, Bennett, Blennow, et al. (2018)** "NIA-AA Research Framework." *Alzheimer's & Dementia*.

**Clinical use:** A 72-year-old man with WMS-IV LM-II $z=-2.0$, Category fluency $z=-1.2$, ADL preserved, MTA-2 on MRI — you are not "diagnosing MCI," you are issuing a probabilistic forecast with specific Bayesian inputs.

---

## MM-5: The Tombaugh Test-Selection Logic & The Dual Battery Trade-Off

**The model:** Tombaugh (Tombaugh & McIntyre 1992; Tombaugh 2005) crystallized the fixed-vs-flexible battery trade-off. The clinician who holds this model balances **standardization, comparability, and psychometric depth** (fixed) against **idiographic flexibility, time, and patient-specific hypothesis testing** (flexible). Every doctoral neuropsychologist lives in this tension.

**The equation (decision logic):**

$$\text{Choose battery} = \arg\max_{B \in \{\text{Fixed},\text{Flexible}\}} \left[ \alpha \cdot \text{Comparability}(B) + \beta \cdot \text{Hypothesis-fit}(B) - \gamma \cdot \text{TimeCost}(B) \right]$$

with weights $\alpha, \beta, \gamma$ set by *referral question*.

**Key numbers:**

| Battery | Time | Best for |
|---|---|---|
| Halstead-Reitan | ~4–6 hr | Fixed, medicolegal, research |
| WAIS-IV + WMS-IV + D-KEFS | ~3–4 hr | Comprehensive clinical |
| RBANS | ~30 min | Screening, bed-side |
| NAB | ~3 hr | Modular, flexible |
| Custom flexible (per Lezak) | Variable | Hypothesis-driven |

**Tombaugh & McIntyre (1992)** "The Mini-Mental State Examination: a comprehensive review." *JAGS*. **Tombaugh (2005)** "Test-retest reliable components of the RBANS." *Archives of Clinical Neuropsychology*. **Halstead (1947)** *Brain and Intelligence*. **Reitan & Wolfson (1993)** *The Halstead-Reitan Neuropsychological Test Battery*.

**Clinical use:** Medicolegal TBI → fixed (Halstead-Reitan or comparable) for comparability. Acute inpatient with rapidly changing course → flexible. Geriatric memory clinic → fixed core (memory battery) + flexible add-ons. This model governs all your report structure downstream.

---

# 3DG — Three Disagreements

> Three live, unresolved controversies in clinical neuropsychology. Each entry: Position A (with citation), Position B (with citation), and the *tension* — what the disagreement actually hinges on.

---

## 3DG-1: Localisationism vs. Network-Based Brain-Behaviour Mapping

**Position A — Classical Modular Localisationism (Benton 1968, 1994; Damasio et al. 1994):**
Specific cognitive functions map to specific, focal cortical regions; a deficit in function $X$ points to a lesion in region $R_X$. Evidence: classic stroke-syndrome dissociations (Broca 1861; Wernicke 1874); modern lesion-symptom mapping (Damasio et al. 1994 — visual naming to left basal temporal; Bates et al. 2003).

**Position B — Network / Connectionist Account (Mesulam 1990, 2000; Catani & ffytche 2005; Catani & Thiebaut de Schotten 2012):**
Behaviour emerges from *distributed networks*; no region works alone. Aphasia, amnesia, executive dysfunction arise from disconnection (e.g., Geschwind 1965 disconnection syndromes; Catani & ffytche 2005 arcuate fasciculus in conduction aphasia). Modern connectomics (Sporns 2011) and graph-theoretical analyses push this view.

**The tension:** The two views are not strictly incompatible — but they imply different clinical practices. Localisationism → focus on lesion overlap and volumetric maps. Network → focus on white-matter tractography and graph metrics. The dispute is sharpened by evidence that many "domain-specific" regions participate in multiple networks (e.g., left IFG in language *and* executive inhibition; Novick, Trueswell & Thompson-Schill 2005). What is the right unit of clinical inference — the **node** or the **edge**?

**Key citations:** Benton 1968/1994; Damasio, Grabowski, Damasio et al. 1994 *Cerebral Cortex*; Mesulam 1990 *Annals of Neurology*; Mesulam 2000 *Brain*; Catani & ffytche 2005 *Cerebral Cortex*; Catani & Thiebaut de Schotten 2012 *Atlas of Human Brain Connections*; Sporns 2011 *Networks of the Brain*; Novick, Trueswell & Thompson-Schill 2005 *Psychological Science*.

---

## 3DG-2: Demographic-Correction Norms vs. Race/Ethnicity-Free Norms

**Position A — Correct for ethnicity (Heaton et al. 2004; Manly 2008; Manly, Jacobs, Touradji, et al. 2002):**
Neuropsychological performance varies systematically with race/ethnicity and culture; norms must adjust for these variables to avoid systematic over-pathologisation of minority patients. Heaton et al. (2004) used ethnicity correction; Manly (2008) emphasized *quality of education* as a partial mediator.

**Position B — Race-norming is invalid and ethically harmful (forensic critics, e.g., Larrabee 2012; Ad Hoc Committee on race-norming in forensic contexts; civil-rights lawyers):**
Race-norming perpetuates the fallacy that biology underlies the observed group differences, hides impairment in minority patients whose profiles appear "normal" after correction, and is incompatible with individualized assessment. Some propose culture-free or culture-fair instruments (e.g., Salazar et al. 2007).

**The tension:** Empirical (true score distributions differ) vs. ethical (race-norming can be a form of group-level harm that masks individual disability). The 2024 US NCMHCE rule changes restricting race-norming in competency assessments illustrate the policy volatility. The same scientific observation supports contradictory ethical conclusions.

**Key citations:** Heaton et al. 2004; Manly, Jacobs, Touradji, Small & Stern 2002 *Journal of the International Neuropsychological Society*; Manly 2008 *Archives of Clinical Neuropsychology*; Larrabee 2012; Salazar, Palmer, Owen, et al. 2007.

---

## 3DG-3: Cognitive Rehabilitation — Does It Work, and What Counts as Evidence?

**Position A — Strong evidence (Cicerone et al. 2000, 2005, 2011, 2019; INCOG 2014, 2017):**
Cognitive rehabilitation improves function in TBI and stroke; evidence from RCTs and meta-analyses is robust for *compensatory strategy training*, attention training, and language therapy in aphasia. Cicerone et al. (2011) concluded Practice Standard for several interventions.

**Position B — Skeptical evidence-limited view (Carney et al. 1999; Koehler et al. 2010; Rohling et al. 2009):**
When effect sizes are aggregated across all cognitive rehab domains, gains are modest; "specificity" of training effects is questionable; spontaneous recovery confounds interpretation; blinding is often impossible. Rohling et al. (2009) showed effect sizes ~0.32 with substantial heterogeneity.

**The tension:** The disagreement is partly about what counts — *transfer* of training to daily functioning vs. near-transfer on the trained task; part is about *ecological validity* of outcome measures. INCOG 2017 (Tate et al. 2017) updated practice standards; the skeptics reply that the standards inflate evidence from small trials. Pragmatically, the clinician must decide: do you order 40 hr of attention training (Practice Standard per Cicerone 2011) for a 35-year-old with chronic TBI, knowing the meta-analytic effect is moderate?

**Key citations:** Cicerone et al. 2000 *Archives of Physical Medicine and Rehabilitation*; Cicerone et al. 2005 *Neurology*; Cicerone et al. 2011 *Archives of Physical Medicine and Rehabilitation*; Cicerone et al. 2019 *Neurology*; Tate, Kennedy, et al. 2017 *INCOG 2.0 Guidelines*; Carney et al. 1999 *JAMA*; Rohling, Faust, Beverly, et al. 2009 *Neuropsychology*; Koehler, Wilhelm & Shohamy 2010.

---

# 10Q — Ten Probing Questions (with Detailed Answers)

> Each question requires derivation or synthesis. Each answer ≥ 10 lines. Cite primary sources.

---

## Q1. Why is demographically corrected normative comparison (MM-2) an ethical — not merely statistical — requirement in clinical neuropsychology? Derive a numerical scenario in which a 78-year-old HK woman with 4 years of education is wrongly labeled "demented" under uncorrected norms.

**Answer.** Demographic factors — age, education, sex, language, and (contestedly) ethnicity — explain a non-trivial proportion of variance in neuropsychological test scores. Without correction, the clinician conflates *cohort effect* with *pathology effect*, which is a Type I error with massive human consequence (inappropriate commitment to long-term care, denial of insurance claims, loss of testamentary capacity).

**Numerical derivation.** Suppose a 78-year-old HK Cantonese woman with 4 years of education produces:

- CVLT-II Trial 5 raw = 48 (Delis et al. 2000)
- WAIS-IV Digit Span Scaled = 6 (Wechsler 2008)
- Boston Naming Test (BNT) raw = 38 (Kaplan et al. 2001)

If interpreted against an unselected US English-speaking 25–35-year-old reference (M=100, SD=15 or z-scores calculated naïvely):

- CVLT-II Trial 5 z ≈ (48−55)/7 ≈ −1.0 (only mildly low; this is coarse, see full manual)
- Digit Span Scaled 6 → IQ-equivalent ≈ 80 → ≈ −1.33 SD
- BNT 38 → z ≈ −2.0 (Alves et al. 2008 BNT effects of age & education)

A *cluster* of $z \le -1.5$ across multiple domains under naive norms could trigger a "dementia" diagnosis. After **demographic correction per Heaton et al. (2004) and Cheung et al. (2018)**, the very same scores may rise to within $\pm 1$ SD of the age/education-appropriate mean, because age alone can drop BNT by ~1 SD between ages 30 and 80 (Alves et al. 2008), and low education adds another ~0.7 SD (Tombaugh & McIntyre 1992).

The ethical pivot: the difference between *normal* and *demented* in this scenario is not the patient's brain — it is the clinician's reference group. This is why Heilman & Valenstein (2011) and Lezak et al. (2012) treat demographic correction as an epistemic prerequisite, not a refinement.

**Sources:** Lezak et al. 2012; Heilman & Valenstein 2011; Heaton et al. 2004; Cheung et al. 2018; Alves, Pedroso, Yamada, et al. 2008 "Boston Naming Test performance in Brazilian older adults."

---

## Q2. Construct a domain-by-domain dissociative profile that supports a left frontal (Broca-area) stroke over an Alzheimer's disease profile, using $z$-score thresholds and dissociations.

**Answer.** Stroke (Broca area, inferior frontal gyrus pars opercularis/triangularis, MCA superior division) and early Alzheimer's disease (medial temporal, posterior cingulate, precuneus) can present similarly on cognitive screening (MMSE/MoCA), but their *profiles* should differ markedly if examined carefully.

**Broca-stroke profile (left IFG lesion, Broca 1861; Mohr 1976):**

| Domain | Expected $z$ | Reason |
|---|---|---|
| Phonemic fluency (FAS) | $-2.5$ to $-3.0$ | Left IFG involvement (Benton 1968) |
| Category fluency (animals) | $-1.0$ to $-1.5$ | Less dependent on left IFG; relies on temporal semantic store |
| WMS-IV Logical Memory I | $\pm 0$ | Medial temporal spared |
| WMS-IV Visual Reproduction I | $+0.5$ | Right hemisphere intact |
| BNT (confrontation) | $-1.5$ | Modest anomia |
| Token Test (auditory comprehension) | $-2.5$ | Left MCA territory comprehension disruption |
| Trail Making A | $-0.5$ | Speed preserved |
| Trail Making B | $-2.5$ | Set-shifting + verbal demands |
| Rey-O Copy | $+0$ | Visuospatial spared |

**Crucial dissociation:** $\Delta z \ge 1.5$ between verbal memory (preserved) and verbal fluency/executive (impaired), plus a *crossed* dissociation of phonemic > category fluency.

**Early Alzheimer (AD) profile (Petersen et al. 1999; Bondi et al. 2014):**

| Domain | Expected $z$ | Reason |
|---|---|---|
| WMS-IV Logical Memory II (delayed) | $-2.5$ to $-3.0$ | Medial temporal hallmark |
| WMS-IV Visual Reproduction II | $-1.5$ to $-2.0$ | Posterior cortical extension |
| Category fluency | $-1.5$ to $-2.0$ | Semantic store degradation (Chan et al. 2001) |
| Phonemic fluency | $-1.0$ to $-1.5$ | Less impaired early |
| BNT | $-1.5$ to $-2.5$ | Posterior cortical |
| Trails B | $-1.5$ | Posterior cingulate disconnection |
| CVLT-II intrusion errors | Elevated | +1–2 SD above norm (Delis et al. 2000) |

**Crucial dissociation:** memory *worse than* executive, category fluency (semantic) *worse than* phonemic — the *inverse* of the Broca pattern. Bondi et al. (2014) operationalised AD-specific "robust" criteria: $z \le -1.0$ in two memory measures plus $z \le -1.0$ in $\ge 1$ non-memory measure, drawn from a comprehensive battery.

**Sources:** Benton 1968; Broca 1861; Mohr 1976; Petersen et al. 1999; Bondi, Edmonds & Salmon 2014 "When is normal aging not normal?"; Chan, Butters, Salmon, et al. 2001 "Dimensionality and clustering in the semantic network of patients with Alzheimer's disease."

---

## Q3. Define and derive the logic of *Performance Validity Testing* (PVT). Show how a patient with severe TBI can have a fully invalid profile that nonetheless "looks" like severe cognitive impairment.

**Answer.** Performance Validity Tests (PVTs) are standalone or embedded measures designed to detect submaximal effort. The logic is **forced-choice at near-chance performance floor**: even patients with severe brain injury perform well above floor on tests like TOMM, VSVT, WMT, or Rey-15 because the perceptual/recognition demand is so low that only motivation, not ability, drives the floor (Larrabee 2012, 2014).

**Derivation of invalid profile mimics impairment:**

Suppose a 30-year-old severe TBI patient (GCS=5, PTA=28 days, post-acute) with genuinely impaired memory:

- WMS-IV LM-II: 4 → $z \approx -2.5$
- CVLT-II Trial 5: 22 → $z \approx -3.0$
- WAIS-IV Coding: scaled 3 → $z \approx -2.3$

This profile is "real-looking" severe impairment. But:

- TOMM Trial 1: 28/50 (cut $\le 41$ — fail)
- TOMM Trial 2: 30/50 (cut $\le 42$ — fail)
- VSVT easy items: 8/18 (cut $\le 16$ — fail)
- Rey-15 recognition: false positives = 7 (cut $\ge 3 — fail)

Even patients in coma recover to the point of performing these forced-choice tasks well above chance within weeks (Larrabee 2014). Failure on $\ge 2$ PVTs at specificity $\ge 0.90$ cut scores means the cognitive scores *cannot* be interpreted as valid ability estimates (Sweet et al. 2021).

**The logical inversion:** if a patient is so impaired that they cannot pass TOMM-1, they are also too impaired to engage in rehabilitation, employment, or self-care — yet the patient in this scenario is often walking, talking, and pursuing compensation. The PVT detects the *inconsistency between claimed deficit and observed effort*.

The clinician must distinguish:
1. **Genuine severe impairment** (TOMM pass + low cognitive scores) → interpret profile
2. **Invalid profile** (TOMM fail + low cognitive scores) → describe symptom level, not impairment level

This distinction is what makes PVT administration *ethical*: failing to administer PVT can lead to crediting a deceptive presentation and conversely, denying legitimate disability claims can result from misinterpreting low cognitive scores caused by depression, fatigue, or pain rather than fabrication (Heilbronner et al. 2009).

**Sources:** Larrabee 2012, 2014; Sweet et al. 2021; Heilbronner, Sweet, Morgan, et al. 2009 "American Academy of Clinical Neuropsychology Consensus Conference Statement on the neuropsychological assessment of effort, response bias, and malingering."

---

## Q4. Sketch the quantitative logic of the *Mild Cognitive Impairment* (MCI) concept as a forecast engine, including base rates of conversion and biomarker stratification.

**Answer.** MCI is not a diagnosis but a *staging designation* with an empirical *transition rate* to dementia. Petersen et al. (1999) originally reported ~12% annual conversion from amnestic MCI to AD in a clinical sample. This contrasts with the population base rate of ~1–2% annual conversion from cognitively normal elderly to dementia.

**Stratification with biomarkers (Albert et al. 2011; Jack et al. 2018 A/T/N framework):**

| Stage | Biomarker profile | Annual conversion to AD |
|---|---|---|
| Cognitively normal | A− T− N− | 1–2% |
| MCI | A+ T− N− | ~10% |
| MCI | A+ T+ N− | ~20% |
| MCI | A+ T+ N+ (hippocampal atrophy) | ~25–40% |
| AD dementia | A+ T+ N+ | n/a (defined) |

A = β-amyloid (CSF Aβ42↓ or amyloid PET+); T = tau (CSF p-tau↑ or tau PET+); N = neurodegeneration (hippocampal atrophy on MRI, FDG-PET hypometabolism, or CSF NfL↑).

**Forecast calculation (Bayesian form):**

$$P(\text{AD at } t+\Delta t | \text{MCI at } t) = \frac{P(\text{A+}|\text{MCI}) \cdot P(\text{convert}|\text{A+})}{P(\text{base})}$$

For HK Cantonese population (Cheung et al. 2018 norms), prevalence of MCI is ~15% in those $\ge 70$. Posterior probability of conversion to AD within 3 years for amnestic MCI with positive amyloid biomarker (Hansson 2006) is roughly:

$$P \approx 1 - (1 - 0.20)^3 \approx 0.49 \quad \text{(49% within 3 yr)}$$

**Clinical use:** This converts the MCI label from "watchful waiting" to a *probabilistic statement* the patient/family can act on. It also justifies amyloid-PET/CSF referral for biomarker confirmation.

**Sources:** Petersen et al. 1999; Albert et al. 2011; Jack et al. 2018; Hansson 2006; Cheung et al. 2018.

---

## Q5. Why does Tombaugh (2005) argue that even "screen" batteries like the RBANS must be normed with demographic correction? Demonstrate with a calculation that an uncorrected RBANS Total Score can over-pathologise a 75-year-old with 6 years education.

**Answer.** The RBANS (Randolph et al. 1998) was designed as a brief (~30 min) screen for five domains (Immediate Memory, Visuospatial/Constructional, Language, Attention, Delayed Memory) and was normed on ages 20–89 with stratification for age and education. Tombaugh (2005) showed that uncorrected interpretation yields inflated impairment rates in elderly.

**Calculation:**

A 75-year-old with 6 years education produces:
- Immediate Memory Index = 70
- Visuospatial Index = 78
- Language Index = 68
- Attention Index = 70
- Delayed Memory Index = 60
- RBANS Total = 65

Against a young, highly educated reference (M=100, SD=15):

- Total $z = (65 - 100)/15 = -2.33$ → flagged as severely impaired

But per RBANS age-normative data (Randolph et al. 1998), the *expected* mean for 75-year-olds with 6 years education is approximately 80 (SD=15). The *corrected* $z$:

$$z_{\text{corrected}} = (65 - 80)/15 \approx -1.0$$

i.e., *within normal limits for the demographic peer group*. Cheung et al. (2018) further note that Cantonese norms run ~1 SD below US norms even after age/education correction, suggesting that the *next* correction layer (cultural/linguistic) is needed.

Tombaugh's (2005) argument is that the rule "always correct before interpreting" protects against Type I errors regardless of which battery is used — the same logic as MM-2.

**Sources:** Tombaugh 2005; Randolph et al. 1998; Cheung et al. 2018.

---

## Q6. Use Luria's (1966) three-unit model to *predict* the neuropsychological profile of a patient with a right dorsolateral prefrontal lesion and contrast it with a subcortical-striatal lesion.

**Answer.** Luria's three-unit model (Luria 1966, 1973):

| Unit | Function | Anatomical |
|---|---|---|
| Unit 1 | Arousal, tone, wakefulness | Brainstem reticular |
| Unit 2 | Input — sensory, perceptual, mnestic | Posterior cortex (parietal, temporal, occipital) |
| Unit 3 | Output — programming, regulation, control | Anterior frontal + prefrontal + motor |

A *right DLPFC* lesion (Unit 3, anterior, lateralized right) predicts:
- Nonverbal fluency / design fluency impaired (Jones-Gotman & Milner 1977)
- Visuoconstructional planning impaired (Luria 1973 — programming deficit)
- Left-sided hemispatial attention deficits (Weintraub & Mesulam 1987)
- Perseveration on design tasks
- Reduced fluency on Five-Point Test (Goebel 1984)
- *Memory relatively preserved* (encoding of new info via Unit 2 intact)

A *subcortical striatal* lesion (caudate; Unit 1 + Unit 3 connections) predicts:
- Bradyphrenia, slowed processing (Mendez et al. 1997)
- Subcortical dementia pattern: retrieval deficit > encoding deficit (Butters et al. 1995)
- Effortful recall disproportionately impaired vs. recognition (Delis et al. 2000 subcortical profile)
- Mood flattening, depression (Cummings 1993)
- Procedural learning impaired (Squire & Zola 1996)
- *Dissociation*: delayed recall ≈ recognition (because retrieval not storage is the problem)

The contrast: DLPFC lesion = planning/programming deficit, slow only on complex tasks, retrieval intact. Striatal lesion = *bradyphrenic*, retrieval-failure pattern with mood flattening.

**Sources:** Luria 1966, 1973; Jones-Gotman & Milner 1977 "Design fluency"; Weintraub & Mesulam 1987; Butters, Salmon, Heindel & Granholm 1995 "Subcortical dementia"; Mendez, Adams & Lewandowski 1997; Cummings 1993 "Frontal-subcortical circuits and human behavior."

---

## Q7. Differentiate pseudodementia from true dementia on a quantitative basis using test scores, with citation of empirical sensitivities/specificities.

**Answer.** Pseudodementia is cognitive impairment arising from depression (or other psychiatric conditions) that mimics dementia. Wells (1979) and later Kiloh (1961) coined the term; modern usage is more cautious because some "pseudodementia" actually converts to dementia (Steffens et al. 2012).

**Empirical dissociations:**

| Feature | Pseudodementia (depression) | True dementia (e.g., AD) |
|---|---|---|
| Recall vs. recognition gap | Small gap; cues help | Wide gap; cues don't help (Buschke et al. 1997) |
| Effort on testing | Variable, "I don't know" answers | Consistent near-maximal effort |
| Awareness of deficit | Often preserved, distressing | Often reduced, anosognosia common (Mendez & Shapira 2011) |
| Variability across sessions | High | Stable |
| Language (semantic) | Preserved | Degraded |
| Executive function on simple tasks | Reduced by psychomotor slowing | Reduced by poor planning |
| Cortisol / Dexamethasone Suppression Test | ~50% non-suppression (Carroll 1982) | Normal |

**Sensitivity/specificity:**
- Buschke et al. (1997) Cued-Recall dissociation: sensitivity ~0.80, specificity ~0.85 for distinguishing depression-related cognitive impairment from AD.
- Salmon et al. (2002) showed that *effortful* memory tests exaggerate pseudodementia (depressed patients give up early), while *cued* tests reveal preserved storage.

**Test the patient's reasoning:** Cued recall should rescue memory in depression (encoding intact, retrieval impaired by effort/motivation) but NOT in AD (storage impaired). Pseudodementia patients often show normal cued recall; AD patients do not (Buschke & Grober 2018 pattern separation).

**Sources:** Wells 1979 *American Journal of Psychiatry*; Kiloh 1961 *Lancet*; Buschke, Sliwinski, et al. 1997; Salmon et al. 2002; Carroll 1982 DST; Mendez & Shapira 2011 anosognosia; Steffens, Otey, et al. 2012 "Memory and brain findings in depression pseudodementia."

---

## Q8. Construct a CAP/FAB-style executive-function battery interpretation that distinguishes frontotemporal dementia (bvFTD) from Alzheimer's disease quantitatively, with at least 3 indices.

**Answer.** bvFTD (Rascovsky et al. 2011 revised criteria) presents with early behavioral disinhibition, apathy, loss of empathy, compulsive behavior, and dysexecutive cognition. AD presents with early episodic memory loss.

**Three discriminant indices:**

| Index | bvFTD expected | AD expected |
|---|---|---|
| Category fluency (animals/min) — phonemic ratio | Reduced in both; bvFTD drops *both* equally; AD drops category > phonemic | $z \approx -2.0$ category, $\approx -1.2$ phonemic (Chan et al. 2001) |
| Trail Making B/A ratio | Elevated ($>3$) | Moderately elevated |
| Frontal Systems Behavior Scale (FrSBe; Grace & Malloy 2001) — informant | Elevated disinhibition/apathy T-scores $> 65$ | Mild elevation |
| Iowa Gambling Task (Bechara et al. 1994) | Disadvantageous deck choices despite warnings | Less impaired early |
| Social cognition (Reading the Mind in the Eyes; Baron-Cohen et al. 2001) | Impaired ($< 22/36$) | Preserved early |
| Boston Naming Test | Relatively preserved (semantic spared early) | Impaired early |

**Quantitative rule (per Rascovsky et al. 2011):** $\ge 3$ of {disinhibition, apathy, loss of empathy, compulsive/ritualistic, hyperorality, executive dysfunction with relative sparing of memory/visuospatial} → probable bvFTD. AD typically fails in the opposite direction.

**Sensitivity/specificity:** Rascovsky et al. (2011) reported sensitivity 0.85, specificity 0.82 for the revised criteria against neuropathological confirmation. Rabinovici & Miller (2010) noted that the **frontal/executive vs. memory** dissociation is the most clinically robust single index.

**Sources:** Rascovsky et al. 2011 *Brain*; Chan et al. 2001; Bechara, Damasio, Damasio & Anderson 1994 *Cognition*; Baron-Cohen, Wheelwright, Hill, et al. 2001; Grace & Malloy 2001 FrSBe manual; Rabinovici & Miller 2010.

---

## Q9. Apply Heaton's (2004) regression-based demographic correction to a scenario where a bilingual (Cantonese-English) patient is tested in English but English is their second language. Show how this changes the diagnostic conclusion.

**Answer.** Bilingual patients are increasingly common in HK clinical practice (Luk & Yiu 2018). The Heaton (2004) regression model includes age, education, sex, and race/ethnicity — but **language of testing** is rarely a variable in US-validated norms. The clinician therefore must:
1. Use language-appropriate norms if available (Cheung et al. 2018 for HK Cantonese; Brazilian Portuguese Alves et al. 2008; Spanish Artiola et al. 2005).
2. Adjust interpretation of verbal subtests upward.

**Scenario:** A 65-year-old HK Cantonese woman, 12 years HK education, bilingual (L1 Cantonese, L2 English — fluent in conversation but limited academic English). Tested in English because she requested it.

- WAIS-IV Vocabulary Scaled: 7 → uncorrected $z \approx -2.0$
- WAIS-IV Similarities Scaled: 8 → $z \approx -1.67$
- BNT raw: 38 → against English norms $z \approx -2.0$ (Kaplan et al. 2001)
- HK Cantonese BNT (Cheung et al. 2018): expected for her age/education is ~50th percentile; the equivalent raw would be ~48–50 → $z \approx 0$

**Diagnostic consequence:**
- *Without* language correction: the patient looks "demented" on language tests; spurious co-diagnosis of language impairment.
- *With* language correction: the patient has age-appropriate language; the cognitive concern shifts to non-verbal domains (Rey Figure, BVMT, D-KEFS Trails).

Per Artiola et al. (2005) and Manly (2008), the safest practice is: *test in the language in which the patient is most proficient*, and apply norms from that linguistic community. If unavailable, score and interpret verbal measures cautiously and re-test in L1 if doubt persists.

**Sources:** Heaton et al. 2004; Cheung et al. 2018; Artiola, Hermosillo, Heaton & Pardee 2005 *Manual de Normas y Procedimientos para la Batería Neuropsicológica en Español*; Luk & Yiu 2018; Manly 2008.

---

## Q10. Why does Tombaugh's (2005) "test-retest reliability" constraint on batteries matter clinically for serial assessment of TBI recovery? Show with a derived example.

**Answer.** When assessing recovery (e.g., post-TBI at 6 months, 12 months, 24 months), the clinician must distinguish *true change* from *measurement noise*. The reliable change index (RCI; Jacobson & Truax 1991) sets the threshold:

$$\text{RCI} = \frac{(X_2 - X_1)}{\sqrt{2 \cdot \text{SEM}_1^2 + 2 \cdot \text{SEM}_2^2}}$$

with SEM = SD × √(1 − r_{xx}). For a test with r=0.80, SD=15, SEM = 15 × √(0.20) ≈ 6.7. Then $\sqrt{2 \cdot 6.7^2 + 2 \cdot 6.7^2} ≈ 13.4$.

A change of $\ge 1.96 \times 13.4 \approx 26.3$ points (95% confidence) is required for *statistically reliable* change.

**Implication for RBANS Total Score:** Tombaugh (2005) reports retest reliability $r \approx 0.80$ at 1-week; at longer intervals (1 year), practice effects inflate apparent improvement. Thus a 12-month gain of 10 RBANS Total points may fall *below* RCI and be inconclusive, while the same patient gaining 25 points is reliably improved.

**Clinical consequence:** Serial batteries should use tests with documented retest reliability; the MMSE (Folstein et al. 1975; Tombaugh & McIntyre 1992) has poor sensitivity to change due to ceiling/floor effects. The RBANS, MoCA, or full WAIS-IV/WMS-IV are preferred for TBI recovery tracking. Chelune (2014) provides a practical framework.

**Sources:** Tombaugh 2005; Jacobson & Truax 1991; Chelune 2014 "Assessing reliable neuropsychological change"; Folstein, Folstein & McHugh 1975 *Journal of Psychiatric Research*.

---

# 5DD — Five Deep Dives (Bilingual 中英對照)

> Each deep dive is presented bilingually. Left column English, right column 中文. Use this to test bilingual fluency and dual-network cognitive integration.

---

## DD-1: The Petersen MCI Framework in Depth

### English

**Petersen et al. (1999)** crystallised **Mild Cognitive Impairment (MCI)** as an intermediate stage between normal aging and dementia. The original Mayo Clinic criteria:

1. **Memory complaint**, preferably corroborated by an informant.
2. **Objective memory impairment** (typically 1.5 SD below age/education norms on a memory test).
3. **Normal general cognition**.
4. **Intact activities of daily living**.
5. **Not demented**.

Subsequent work expanded the criteria. Petersen (2004) recognised four MCI subtypes: *amnestic single-domain*, *amnestic multi-domain*, *non-amnestic single-domain*, *non-amnestic multi-domain* — each with different conversion profiles (amnestic → AD; non-amnestic single-domain → DLB or FTD).

The **Albert et al. (2011)** NIA-AA criteria added biomarker tiers: amyloid-β (A), tau (T), neurodegeneration (N). This produced probabilistic statements: e.g., "MCI due to AD — high likelihood" requires A+ T+ or A+ T− with N+.

Empirical conversion rates:
- Amnestic MCI single-domain: 6–10%/yr to AD (Petersen et al. 1999)
- Amnestic MCI multi-domain: 12–15%/yr (Petersen 2004)
- MCI + CSF Aβ42 ↓ + p-tau ↑: 20–25%/yr (Hansson 2006)
- MCI + hippocampal MTA score ≥ 2: ~15%/yr (Jack et al. 2018)

The clinical implication is that MCI is not a static label but a *probabilistic forecast engine*. The clinician issues a Bayesian statement, not a categorical diagnosis.

**限階段 (staging extensions):**
- **Subjective Cognitive Decline (SCD)** — Jessen et al. (2014) — precedes MCI by years in some AD patients.
- **MCI-plus** vs **MCI-minus** biomarker stratification, per Jack et al. (2018).

### 中文

Petersen 等人 (1999) 將「**輕度認知障礙**」(MCI) 正式 crystallised 為正常老化與失智之間嘅中間階段。Mayo Clinic 原版五個 criteria：

1. **記憶主訴**，最好有 informant 證實。
2. **客觀記憶缺損**（一般比 age/education norms 低 1.5 SD）。
3. **整體認知正常**。
4. **日常生活功能保存**。
5. **未達失智**。

Petersen (2004) 後來再分四個 subtype：*amnestic single-domain*、*amnestic multi-domain*、*non-amnestic single-domain*、*non-amnestic multi-domain*，每個 conversion profile 唔同 — amnestic 通常轉去 AD；non-amnestic single-domain 可能轉去 DLB 或者 FTD。

**Albert 等人 (2011)** NIA-AA 標準加入 biomarker tiers：amyloid-β (A)、tau (T)、neurodegeneration (N)。可以發出 probability statements，例如「**MCI due to AD — high likelihood**」需要 A+ T+ 或者 A+ T− 加 N+。

實證 conversion rates：
- Amnestic MCI single-domain：6–10%/年 → AD (Petersen et al. 1999)
- Amnestic MCI multi-domain：12–15%/年 (Petersen 2004)
- MCI + CSF Aβ42 ↓ + p-tau ↑：20–25%/年 (Hansson 2006)
- MCI + 海馬迴 MTA ≥ 2：~15%/年 (Jack et al. 2018)

臨床意義係 MCI 唔係一個 static label，而係一個 *probabilistic forecast engine*。臨床心理學家發出嘅係一個 Bayesian statement，唔係一個 categorical diagnosis。

**進階 staging：**
- **Subjective Cognitive Decline (SCD)** — Jessen 等人 (2014) — 喺部分 AD 患者身上早於 MCI 幾年出現。
- **MCI-plus** vs **MCI-minus** biomarker stratification (Jack et al. 2018)。

**關鍵 citations：** Petersen et al. 1999 *Archives of Neurology*; Petersen 2004 *Journal of Internal Medicine*; Albert et al. 2011 *Alzheimer's & Dementia*; Hansson 2006 *Lancet Neurology*; Jack et al. 2018 *Alzheimer's & Dementia*; Jessen et al. 2014 *Alzheimer's & Dementia*.

---

## DD-2: Benton Aphasia and the Cortical Language Network

### English

**Benton (1968, 1994)** integrated decades of lesion-symptom mapping for language into a taxonomy that underpins modern aphasiology. The classical syndromes:

| Syndrome | Lesion | Core deficit |
|---|---|---|
| Broca (Broca 1861) | Left IFG (pars opercularis/triangularis), insula | Non-fluent aphasia, agrammatism, preserved comprehension |
| Wernicke (Wernicke 1874) | Left posterior superior temporal gyrus | Fluent aphasia, impaired comprehension, paraphasic |
| Conduction (Lichtheim 1885) | Arcuate fasciculus | Fluent aphasia, poor repetition, phonemic paraphasia |
| Anomic (Benson 1979) | Left basal temporal / angular gyrus | Word-finding difficulty |
| Global | Left MCA territory | All language functions impaired |

The **Catani & ffytche (2005)** longitudinal arcuate fasciculus model reconciles these with modern imaging: the long segment connects Broca to Wernicke (repetition/conduction); the posterior segment connects Wernicke to Geschwind's territory (semantic); the anterior segment connects Broca to inferior parietal (motor-speech planning).

**Assessment map:**

| Function | Test |
|---|---|
| Fluency | Cookie Theft picture description (Goodglass & Kaplan 1983) |
| Comprehension | Token Test (De Renzi & Vignolo 1962); commands |
| Repetition | Multilingual Aphasia Examination (Benton et al. 1994) |
| Naming | Boston Naming Test (Kaplan et al. 2001) |
| Reading | Nonsense word reading |
| Writing | Cookie Theft picture writing |

**Quantitative benchmark for aphasia recovery:** Hillis et al. (2006) showed that lesion volume on DWI within 24 hr predicts 90-day outcome: lesions $\le 15$ cm³ retain recovery probability; $>50$ cm³ have poor language outcome.

### 中文

**Benton (1968, 1994)** 整合咗幾十年嘅 lesion-symptom mapping 為現代 aphasiology 嘅 taxonomy。Classical syndromes：

| Syndrome | Lesion | Core deficit |
|---|---|---|
| Broca (Broca 1861) | Left IFG (pars opercularis/triangularis), insula | Non-fluent aphasia、agrammatism、comprehension 保存 |
| Wernicke (Wernicke 1874) | 左側 STG 後部 | Fluent aphasia、comprehension 缺損、paraphasic |
| Conduction (Lichtheim 1885) | Arcuate fasciculus | Fluent aphasia、repetition 差、phonemic paraphasia |
| Anomic (Benson 1979) | 左側 basal temporal / angular gyrus | Word-finding difficulty |
| Global | 左側 MCA territory | 所有 language functions 缺損 |

**Catani & ffytche (2005)** arcuate fasciculus 嘅 longitudinal model 同現代 imaging 整合：long segment 連 Broca 同 Wernicke (repetition/conduction)；posterior segment 連 Wernicke 到 Geschwind 嘅 territory (semantic)；anterior segment 連 Broca 到 inferior parietal (motor-speech planning)。

**Assessment map：**

| Function | Test |
|---|---|
| Fluency | Cookie Theft picture description (Goodglass & Kaplan 1983) |
| Comprehension | Token Test (De Renzi & Vignolo 1962)、commands |
| Repetition | Multilingual Aphasia Examination (Benton et al. 1994) |
| Naming | Boston Naming Test (Kaplan et al. 2001) |
| Reading | Nonsense word reading |
| Writing | Cookie Theft picture writing |

**Aphasia recovery 嘅 quantitative benchmark：**Hillis 等人 (2006) 指出 24 小時內嘅 DWI lesion volume 可以預測 90 日 outcome：$\le 15$ cm³ 有 recovery 機會；$>50$ cm³ language outcome 差。

**關鍵 citations：** Broca 1861; Wernicke 1874; Lichtheim 1885; Benson 1979; Benton 1968, 1994; Catani & ffytche 2005; Goodglass & Kaplan 1983 BDAE; De Renzi & Vignolo 1962 *Brain*; Hillis et al. 2006 *Neurology*; Kaplan, Goodglass & Weintraub 2001 BNT.

---

## DD-3: Lezak Performance Validity — Contemporary Standards

### English

The **AACN/NAN 2021 Position Paper** (Sweet et al. 2021) consolidated 30 years of effort-test research into a professional standard. Key positions:

1. **PVTs must be administered whenever the evaluation context raises the possibility of secondary gain** — medicolegal, disability, forensic, compensation cases (Larrabee 2012).
2. **Failure on $\ge 2$ PVTs** with specificity $\ge 0.90$ per test is the threshold for "invalid profile" determination (Larrabee 2014).
3. **Symptom validity tests (SVTs)** — MMPI-3 (Ben-Porath 2020) FBS-r, MMPI-2-RF (Tellegen & Ben-Porath 2008) RBS — complement PVTs.
4. **Embedded PVTs** — Reliable Digit Span, CVLT-II Forced Choice Recognition — provide convergent evidence but cannot stand alone (Schroeder, Twumasi-Ankrah, et al. 2012).
5. **False positive rate of any single PVT at optimal cut** is ~10%; combined batteries reduce it to ~1% (Larrabee 2014).

**Base rates of poor effort:**
- Personal injury medicolegal: 15–25% (Larrabee 2012)
- Disability evaluations: 10–20%
- Clinical referrals: 5–10% (Heilbronner et al. 2009)
- Compensation-seeking veterans (PTSD/TBI): 20–40% (Lange et al. 2013)

**Practice implication:** Failure on TOMM-1, TOMM-2, and VSVT is essentially diagnostic of submaximal effort at specificity $\ge 0.99$. The clinician *cannot* ethically interpret cognitive scores under these conditions; the report must state "profile not interpretable as a valid representation of ability."

### 中文

**AACN/NAN 2021 Position Paper** (Sweet et al. 2021) 將 30 年 effort-test research consolidate 成為 professional standard。主要立場：

1. **任何 evaluation context 一旦涉及 secondary gain 嘅可能性** — medicolegal、disability、forensic、compensation cases (Larrabee 2012) — 都要施測 PVT。
2. **每個 PVT 嘅 specificity $\ge 0.90$，有兩個或以上 fail** 先算 "invalid profile" 嘅 threshold (Larrabee 2014)。
3. **Symptom validity tests (SVTs)** — MMPI-3 (Ben-Porath 2020) FBS-r、MMPI-2-RF (Tellegen & Ben-Porath 2008) RBS — 補充 PVTs。
4. **Embedded PVTs** — Reliable Digit Span、CVLT-II Forced Choice Recognition — 提供 convergent evidence 但唔可以單獨使用 (Schroeder et al. 2012)。
5. **任何 single PVT 用 optimal cut 嘅 false positive rate 大約 10%；combined batteries 可以減到 ~1%** (Larrabee 2014)。

**Poor effort 嘅 base rates：**
- Personal injury medicolegal：15–25% (Larrabee 2012)
- Disability evaluations：10–20%
- Clinical referrals：5–10% (Heilbronner et al. 2009)
- Compensation-seeking veterans (PTSD/TBI)：20–40% (Lange et al. 2013)

**Practice 嘅 consequence：** TOMM-1、TOMM-2 同 VSVT 三個都 fail，specificity $\ge 0.99$，基本上係 submaximal effort。臨床心理學家 *唔能夠* 喺呢個情況下 ethical 地 interpret cognitive scores；report 必須寫「profile not interpretable as a valid representation of ability」。

**關鍵 citations：** Sweet et al. 2021 *Clinical Neuropsychologist*; Larrabee 2012; Larrabee 2014; Heilbronner et al. 2009; Ben-Porath 2020 MMPI-3; Tellegen & Ben-Porath 2008 MMPI-2-RF; Schroeder, Twumasi-Ankrah, et al. 2012; Lange, Iverson & Brooks 2013.

---

## DD-4: The Heaton Normative Correction — Mathematical Detail

### English

**Heaton et al. (2004)** derived regression-based norms for the Halstead-Reitan Battery using a stratified sample of $\sim 400$ healthy adults. The correction equation:

$$T_{i}^{\text{corr}} = \frac{(X_i - [\beta_0 + \beta_1 \cdot \text{Age} + \beta_2 \cdot \text{Edu} + \beta_3 \cdot \text{Sex} + \beta_4 \cdot \text{Eth}])}{\sigma_{X \cdot \text{demo}}} \times 10 + 50$$

where $T_i^{\text{corr}}$ is the demographically-corrected T-score (M=50, SD=10). The predicted raw $\beta_0 + \beta_1\text{Age} + \cdots$ is the *expected* score for a healthy person of the same demographics.

**Numerical example:** A 70-year-old Caucasian man, 16 years education, produces:
- Trails B raw = 78 seconds
- Heaton's predicted Trails B for healthy 70-year-old, 16 yr: ~75 seconds
- $\sigma$ for 70 yr/16 yr group: ~30 seconds

$$T = \frac{78 - 75}{30} \times 10 + 50 = 51$$

i.e., *average*. Without correction, naive $z = (78 - 40)/15 = +2.5$ (using adult 20–40 yr reference) would falsely flag him as severely impaired (slow). The correction reveals he is age-appropriate.

**Important features:**
- Multivariate regression handles demographic *interactions* better than stratified norms (e.g., age × education interactions on Trails B).
- Race/ethnicity correction is contested (see 3DG-2). Heaton includes it; Manly (2008) and modern forensic practice (Larrabee 2012) question its validity.
- Education correction has a quality-vs-quantity argument: 4 years of high-quality education $\ne$ 4 years of rural 1950s schooling (Manly 2008).

**Quality controls:**
- Use only norms with demographic-stratified samples of $\ge 100$ per cell.
- Heaton et al. (2004) used careful control of inclusion: no dementia, no stroke, no major psychiatric history.

### 中文

**Heaton 等人 (2004)** 為 Halstead-Reitan Battery derive 咗 regression-based norms，stratified sample 有大約 400 名 healthy adults。Correction 方程式：

$$T_{i}^{\text{corr}} = \frac{(X_i - [\beta_0 + \beta_1 \cdot \text{Age} + \beta_2 \cdot \text{Edu} + \beta_3 \cdot \text{Sex} + \beta_4 \cdot \text{Eth}])}{\sigma_{X \cdot \text{demo}}} \times 10 + 50$$

$T_i^{\text{corr}}$ 係 demographically-corrected T-score (M=50, SD=10)。$\beta_0 + \beta_1\text{Age} + \cdots$ 係相同 demographics 嘅 healthy person 嘅 *expected* raw score。

**數值例子：** 70 歲 Caucasian man、16 年教育：
- Trails B raw = 78 秒
- Heaton 嘅 predicted Trails B for healthy 70 歲、16 年：~75 秒
- 70 歲/16 年組嘅 $\sigma$：~30 秒

$$T = \frac{78 - 75}{30} \times 10 + 50 = 51$$

即係 *average*。如果唔 correct，用 20–40 歲 reference 嘅 naive $z = (78 - 40)/15 = +2.5$，會錯誤咁 flag 佢做 severely impaired（慢）。Correction 顯示佢 age-appropriate。

**重要特性：**
- Multivariate regression 處理 demographic *interactions* 比 stratified norms 好好多（例如 Trails B 嘅 age × education interactions）。
- Race/ethnicity correction 有爭議（見 3DG-2）。Heaton 包括；Manly (2008) 同 modern forensic practice (Larrabee 2012) 質疑佢嘅 validity。
- Education correction 有 quality-vs-quantity 嘅爭論：4 年高質素教育 $\ne$ 1950 年代鄉村 4 年教育 (Manly 2008)。

**Quality controls：**
- 用 demographic-stratified samples 每 cell $\ge 100$ 嘅 norms。
- Heaton 等人 (2004) 嚴格控制 inclusion：no dementia、no stroke、no major psychiatric history。

**關鍵 citations：** Heaton et al. 2004; Heaton, Grant & Matthews 1991; Manly 2008; Larrabee 2012.

---

## DD-5: Cicerone Cognitive Rehabilitation Evidence Pyramid

### English

The **Cicerone et al. (2000, 2005, 2011, 2019)** evidence-based reviews of cognitive rehabilitation constitute the field's reference standard for what works.

**Practice Standards (highest tier) — Cicerone et al. 2011, 2019:**
1. **Compensatory strategy training** for memory deficits post-TBI (e.g., memory notebook; internal strategies; Sohlberg & Mateer 1989).
2. **Speech-language therapy** for aphasia (e.g., constraint-induced; Bhogal et al. 2003).
3. **Attention training** post-TBI/stroke (e.g., APT, Sohlberg & Mateer 1987).
4. **Visuospatial and visual neglect remediation** (e.g., visual scanning training; Antonucci et al. 1995).

**Practice Guidelines (moderate tier):**
1. **Metacognitive strategy training** for executive dysfunction (Kennedy et al. 2008 — goal management training).
2. **External aids** (smartphones, paging systems) for prospective memory.

**Practice Options / Consensus:**
1. **Comprehensive holistic programs** vs. focused modular programs.
2. **Group-based** interventions for executive/social skills (Cantor et al. 2014).

**Effect size summary (Rohling et al. 2009 meta-analysis):**
- Combined cognitive rehabilitation $d = 0.32$ across studies
- Specific domain training $d \approx 0.5$
- Active control conditions reduce apparent effects

**Mechanism debate:**
- Does training *transfer* to daily functioning (Ylvisaker & Feeney 2000)? Or does it only produce *near-transfer* (Gianutsos & Behn 2003)?
- Recent work (Engel et al. 2016; McDonald et al. 2017) emphasizes *strategy learning* over *drill*, with greater generalization.

**INCOG 2014, 2017** (Bayley et al. 2014; Tate et al. 2017) updated evidence-based recommendations specifically for TBI cognitive rehabilitation, with detailed algorithms per domain.

### 中文

**Cicerone 等人 (2000、2005、2011、2019)** 嘅 cognitive rehabilitation evidence-based reviews 係呢個領域嘅 reference standard。

**Practice Standards (最高 tier) — Cicerone et al. 2011, 2019：**
1. **Compensatory strategy training** for TBI 後 memory deficits (例如 memory notebook、internal strategies；Sohlberg & Mateer 1989)。
2. **Speech-language therapy** for aphasia (例如 constraint-induced；Bhogal et al. 2003)。
3. **Attention training** post-TBI/stroke (例如 APT，Sohlberg & Mateer 1987)。
4. **Visuospatial 同 visual neglect remediation** (例如 visual scanning training；Antonucci et al. 1995)。

**Practice Guidelines (moderate tier)：**
1. **Metacognitive strategy training** for executive dysfunction (Kennedy et al. 2008 — goal management training)。
2. **External aids** (smartphones、paging systems) for prospective memory。

**Practice Options / Consensus：**
1. **Comprehensive holistic programs** vs. focused modular programs。
2. **Group-based** interventions for executive/social skills (Cantor et al. 2014)。

**Effect size summary (Rohling et al. 2009 meta-analysis)：**
- Combined cognitive rehabilitation $d = 0.32$ across studies
- Specific domain training $d \approx 0.5$
- Active control conditions 減少 apparent effects

**Mechanism 嘅辯論：**
- Training 係咪真係 *transfer* 到 daily functioning (Ylvisaker & Feeney 2000)？定係淨係 produce *near-transfer* (Gianutsos & Behn 2003)？
- 近期研究 (Engel et al. 2016; McDonald et al. 2017) 強調 *strategy learning* 多過 *drill*，generalization 比較大。

**INCOG 2014、2017** (Bayley et al. 2014; Tate et al. 2017) 更新咗 TBI cognitive rehabilitation 嘅 evidence-based recommendations，每個 domain 有詳細 algorithms。

**關鍵 citations：** Cicerone et al. 2000, 2005, 2011, 2019 *Archives of Physical Medicine and Rehabilitation* / *Neurology*; Sohlberg & Mateer 1987, 1989; Bhogal, Teasell & Foley 2003 *Stroke*; Antonucci et al. 1995; Kennedy et al. 2008 *Neuropsychological Rehabilitation*; Cantor et al. 2014; Rohling et al. 2009 *Neuropsychology*; Ylvisaker & Feeney 2000; Engel et al. 2016; McDonald et al. 2017; Bayley et al. 2014 INCOG; Tate et al. 2017 INCOG 2.0.

---

# 10SL — Ten Self-Test Solutions

> Each problem has a full derivation. Use these to test mastery.

---

## SL-1. Compute the standardised score for a 70-year-old HK Cantonese man with 8 years education on a test where the demographically-corrected expected raw = 42 (SD = 9). He produces raw = 33. Convert to a $z$-score and a percentile. Is the score impaired by Petersen (1999) and Heaton (2004) criteria?

**Solution.**

$$z = \frac{X - \mu_{\text{demo}}}{\sigma_{\text{demo}}} = \frac{33 - 42}{9} = -1.00$$

Percentile: For $z = -1.0$, percentile $= 16\%$ (within normal limits; MMSE/MoCA-style threshold is often $<5$th$).

By Petersen (1999) MCI criteria: impaired if $z \le -1.5$. $-1.0 > -1.5$, so **not impaired**. By Heaton (2004) convention, impairment $z \le -1.0$ at the domain level requires multiple domains; isolated $-1.0$ is "low average."

**Answer:** Within normal limits — do not diagnose cognitive impairment on this test alone. Repeat with corroborating tests.

---

## SL-2. A 58-year-old right-handed woman has alexia without agraphia. Which artery territory is implicated, and what cognitive tests are likely to show her preserved abilities?

**Solution.**

Alexia without agraphia (Dejerine 1892) is the signature of a **left PCA territory infarct** with involvement of the splenium of the corpus callosum. The left visual cortex (V1, calcarine) cannot send visual information to the intact left angular gyrus (reading center) because the splenium is destroyed. Writing pathways (left motor cortex → left angular gyrus) are intact.

**Lesion:** Left PCA, splenium of corpus callosum.

**Tests showing preserved ability:**
- WAIS-IV Verbal Comprehension (Vocabulary, Similarities) — left lateralized verbal IQ preserved.
- WMS-IV Logical Memory — preserved.
- CVLT-II verbal list learning — preserved.
- Writing to dictation — preserved.
- Oral reading of words heard — preserved (because intact left angular gyrus).

**Tests showing impaired ability:**
- Reading silently or aloud — impaired.
- Color naming / Stroop word reading — impaired.
- BNT — mildly impaired for visual confrontation.
- Reading tests generally.

**Citation:** Dejerine 1892 *Comptes Rendus Hebdomadaires des Séances et Mémoires de la Société de Biologie*; Kolb & Whishaw 2009 *Fundamentals of Human Neuropsychology*.

---

## SL-3. Using MMSE = 23/30 in a 75-year-old with 6 years education, compute the age/education-corrected sensitivity and specificity relative to MCI criteria.

**Solution.**

MMSE = 23 falls just below the conventional 24/30 cut. Tombaugh & McIntyre (1992) meta-analysis: sensitivity for dementia at $\le 23$ cut is ~0.85, specificity ~0.85. However, for *MCI* the MMSE is poorly sensitive (0.18–0.50; Mitchell 2009).

For a 75-year-old with 6 years education: MMSE expected range due to age/education alone is ~24–26 (Crum, Anthony, Bassett & Folstein 1993). Observed 23 is therefore *consistent* with age/education effect, not necessarily dementia.

**Correct clinical inference:** MMSE = 23 in this demographic is **insensitive** to MCI and only modestly specific for dementia. Refer to formal neuropsychological battery (MMSE false-positive rate for dementia in low-education elderly ~20–40%; Mitchell 2009). Use MoCA (Nasreddine et al. 2005) which is more sensitive to MCI (0.83–0.90).

**Citations:** Crum, Anthony, Bassett & Folstein 1993 *JAMA*; Mitchell 2009 *Journal of Psychiatric Research*; Nasreddine et al. 2005 *Journal of the American Geriatrics Society*; Tombaugh & McIntyre 1992.

---

## SL-4. A 35-year-old severe TBI patient (PTA = 4 weeks) at 6 months post-injury produces TOMM-1 = 28, TOMM-2 = 30, and VSVT easy = 10. Use Larrabee's (2014) cut criteria and explain the clinical implication.

**Solution.**

Per Larrabee (2014):
- TOMM-1 fail cut $\le 41$; observed 28 → **FAIL**
- TOMM-2 fail cut $\le 42$; observed 30 → **FAIL**
- VSVT easy fail cut $\le 16$; observed 10 → **FAIL**

All three PVTs fail. Combined specificity $\ge 0.99$