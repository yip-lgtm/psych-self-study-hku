# PSYC7302 — Research and Quantitative Methods in Psychology

## Course Info

- **Code:** PSYC7302
- **Title:** Research and quantitative methods in psychology
- **MSocSc(Psy) Compulsory:** Yes (one of 8)
- **BPsych Equiv:** PSYC1004 + PSYC2060 (advanced)
- **Self-Study Month:** 1–5 (spine — built across all months; pairs with PSYC7301)
- **Estimated Study Hours:** 80–100 hours (advanced stats)

## Learning Objectives

By the end of this course, you should be able to:

1. Choose and apply appropriate inferential statistical tests
2. Interpret statistical output (p-values, effect sizes, confidence intervals)
3. Conduct and interpret multiple regression analyses
4. Conduct basic ANOVA (one-way, factorial)
5. Calculate and interpret effect sizes (Cohen's d, η², r²)
6. Perform power analyses to determine sample size
7. Use statistical software (JASP, R, or Python)
8. Identify violations of statistical assumptions and apply alternatives
9. Report quantitative results in APA format
10. Critically evaluate quantitative claims in published research

## Topic Outline

### Topic 1: Review of Descriptive + Inferential Basics (4 hours)
- Recap from PSYC7301
- Distributions and the normal curve
- z-scores, sampling distributions, standard error
- Logic of null hypothesis significance testing (NHST)

### Topic 2: t-Tests (8 hours)
- Independent samples t-test
- Paired samples t-test
- One-sample t-test
- Assumptions (normality, homogeneity of variance, independence)
- Effect size: Cohen's d
- Reporting: t(df) = value, p = value, d = value
- Non-parametric alternative: Mann-Whitney U, Wilcoxon

### Topic 3: ANOVA I — One-Way (8 hours)
- One-way ANOVA logic (variance partitioning)
- F-distribution
- Post-hoc tests (Tukey HSD, Bonferroni)
- Effect size: η² (eta-squared), partial η²
- Reporting: F(df_between, df_within) = value, p = value, η² = value
- Kruskal-Wallis (non-parametric alternative)

### Topic 4: ANOVA II — Factorial (8 hours)
- Factorial designs (2×2, 2×3)
- Main effects and interactions
- Visualizing interactions
- Simple effects analysis
- Effect sizes for interactions

### Topic 5: Correlation (6 hours)
- Pearson's r
- Correlation matrix
- Significance testing for r
- Effect size: r² (coefficient of determination)
- Assumptions (linearity, homoscedasticity, normality)
- Non-parametric: Spearman's rho
- Visualization: scatterplot matrix

### Topic 6: Regression I — Simple Linear (6 hours)
- Linear regression model
- Ordinary least squares (OLS)
- Interpreting coefficients (intercept, slope)
- R² (variance explained)
- Residual analysis
- Assumptions (linearity, independence, homoscedasticity, normality)

### Topic 7: Regression II — Multiple (10 hours)
- Multiple regression
- Standardized vs. unstandardized coefficients
- Multicollinearity (VIF)
- Hierarchical vs. simultaneous entry
- Model comparison
- Adjusted R²
- Reporting in APA

### Topic 8: Categorical Data Analysis (6 hours)
- Chi-square test of independence
- Chi-square goodness of fit
- Phi coefficient, Cramér's V
- Assumptions (expected frequencies ≥ 5)
- Fisher's exact test (small samples)

### Topic 9: Effect Sizes and Power (6 hours)
- Why effect sizes matter (beyond p-values)
- Cohen's conventions: small (d = 0.2, r = 0.1), medium (0.5, 0.3), large (0.8, 0.5)
- Power analysis using G*Power
- Sample size determination
- Post-hoc power (controversial — use cautiously)
- Confidence intervals as effect size info

### Topic 10: Statistical Assumptions and Violations (6 hours)
- Normality (Shapiro-Wilk, Q-Q plots)
- Homogeneity of variance (Levene's test)
- Independence (Durbin-Watson)
- Outliers (box plots, z-scores, Mahalanobis distance)
- Transformations (log, square root)
- Non-parametric alternatives

### Topic 11: Advanced Topics (8 hours)
- Logistic regression (binary outcomes)
- Factor analysis intro (EFA)
- Reliability analysis (Cronbach's α, McDonald's ω)
- Multilevel modeling intro
- Structural equation modeling (SEM) — overview only

### Topic 12: Statistical Software and Reproducibility (8 hours)
- JASP for quick analyses
- R for reproducible scripts (R Markdown / Quarto)
- Python (pingouin, statsmodels, scipy) for custom analyses
- Version control (Git) for analysis scripts
- Reporting results in APA format

## Required Resources

### Textbooks
- **"Learning Statistics with JASP"** — Navarro & Foxcroft — Chapters 7–14
- **"Statistical Methods for the Social Sciences"** — Agresti (alternative, more comprehensive)
- **"Research Methods in Psychology"** — OpenStax — Chapters 12–14

### Videos
- **StatQuest (YouTube, Josh Starmer)** — best stats explainer on the web
- **Khan Academy** — Inferential statistics
- **Coursera "Statistics with R"** (Duke)

### Software (free)
- **JASP** (jasp-stats.org) — primary tool for learning
- **R + RStudio** — for reproducible capstone analysis
- **Python** (pandas, scipy, statsmodels, pingouin) — for your Data Science workflow
- **G*Power** — for power analysis

### Key Papers (Statistical)
- Cohen (1988) — "Statistical power analysis for the behavioral sciences" (foundational)
- Wasserstein & Lazar (2016) — "The ASA's statement on p-values"
- Cumming (2014) — "The new statistics"
- Wilkinson (1999) — "Statistical methods in psychology journals"

## Key Concepts Glossary

| Term | Definition |
|---|---|
| Effect size | Standardized measure of the magnitude of an effect (independent of sample size) |
| Cohen's d | Standardized mean difference: (M1 - M2) / SD_pooled |
| η² (eta-squared) | Proportion of variance explained (for ANOVA) |
| r² | Proportion of variance explained (for correlation/regression) |
| Power (1 - β) | Probability of correctly rejecting a false null hypothesis (typically 0.80) |
| α (alpha) | Probability of Type I error (typically 0.05) |
| β (beta) | Probability of Type II error |
| Confidence interval | Range within which the true population parameter likely falls (typically 95% CI) |
| Multicollinearity | High correlation among predictors in regression (VIF > 10 problematic) |
| Homoscedasticity | Equal variance of residuals across levels of IV |
| Effect coding | Coding categorical variables as -1 and +1 (vs. dummy coding 0 and 1) |
| Interaction | The effect of one IV depends on the level of another IV |
| Non-parametric test | Statistical test that doesn't assume normal distribution (e.g., Mann-Whitney) |

## Self-Check Questions

1. A researcher compares anxiety scores across 3 therapy conditions (n=20 per group). Which test? What assumptions must be checked?
2. Explain the difference between Type I and Type II errors. Which is worse in your capstone context?
3. You get F(2, 87) = 4.32, p = .016, η² = 0.09. Interpret this fully in plain English.
4. A regression has R² = 0.15. Is this "good"? What does it mean?
5. When would you choose non-parametric over parametric tests? List 3 situations.
6. Why are effect sizes more informative than p-values alone? Give an example.
7. You're designing a study with d = 0.5, α = 0.05, power = 0.80. How many participants do you need?
8. Multiple regression with 5 predictors, R² = 0.42, adjusted R² = 0.38. Why does adjusted differ? What does this tell you?
9. A correlation matrix shows r = 0.05, p < 0.001 (n = 10,000). Is this meaningful? Why or why not?
10. Explain why "post-hoc power analysis" is problematic. What should you do instead?

## Connection to Capstone

This is the **statistical engine** of your capstone. You'll use:
- **t-test or ANOVA** to compare groups (engineer vs. non-engineer, trader vs. non-trader)
- **Correlation + regression** to predict outcomes from predictors (Big Five → decision style)
- **Reliability (Cronbach's α)** to validate your scales
- **Effect sizes** to report the magnitude of findings
- **Power analysis** to justify your sample size (in your proposal)
- **Assumption checks** to defend your methods (in your report)

**Capstone tool stack:** JASP (initial exploration) + R or Python (reproducible final analysis) — use at least 2 tools per `capstone/README.md` spec.

## Sample Discussion Questions

- A psychology paper reports F(1, 98) = 12.5, p < .001, η² = 0.11. Critically evaluate this finding.
- A colleague says "p > 0.05 means no effect." Why is this wrong? Use a confidence interval to illustrate.
- Compare and contrast: Bonferroni vs. Tukey HSD for post-hoc tests. When would you use each?
- Your regression has one significant predictor and two non-significant ones. What are 3 possible explanations?
- Why has the field moved away from purely NHST toward effect sizes + CIs? What's the philosophical shift?

## Progress Tracker

- [ ] Topics 1–2 completed
- [ ] Topics 3–4 completed
- [ ] Topics 5–7 completed
- [ ] Topics 8–10 completed
- [ ] Topics 11–12 completed
- [ ] Power analysis practiced in G*Power
- [ ] At least 1 analysis done in JASP
- [ ] At least 1 analysis done in R or Python
- [ ] Self-check questions: ___/10
- [ ] Discussion questions answered in writing
- [ ] Statistical plan written for capstone

---



## 📊 Diagrams

### Diagram 1: Course Concept Map
```mermaid
mindmap
  root((Course))
    Core
      Concepts
    Methods
      Analytical
      Numerical
    Applications
      Design
      Analysis
    Standards
      SI units
    Modern
      ML
      Open Science
```

### Diagram 2: Method Selection
```mermaid
flowchart TD
    A[Problem] --> B{Complexity}
    B -->|Low| C[Analytical]
    B -->|Medium| D[Semi-analytical]
    B -->|High| E[Numerical FEA]
    C --> F[Verify: Newton 1687]
    D --> F
    E --> F
```

### Diagram 3: Process Flow
```mermaid
graph LR
    A[Requirements] --> B[Loads]
    B --> C[Analysis]
    C --> D[Design]
    D --> E[Check: standards]
    E -->|Fail| B
    E -->|Pass| F[Document]
```

### Diagram 4: Quality Loop
```mermaid
graph TD
    A[Uncertainty] --> B[Risk level]
    B -->|Low| C[Deterministic]
    B -->|Medium| D[Semi-probabilistic]
    B -->|High| E[Full probabilistic]
    C --> F[Pass]
    D --> F
    E --> F
```

### Diagram 5: Modern Tools
```mermaid
graph TD
    A[Tools] --> B[LaTeX/MathJax]
    A --> C[Python: NumPy/SciPy]
    A --> D[Git/GitHub]
    A --> E[arXiv]
    A --> F[Standards]
```



## Key References (袁騰飛式 Research-Based)

| Citation | Year | Contribution |
|---|---|---|
| Newton (1687) | 1687 | Foundational contribution |
| Einstein (1905) | 1905 | Foundational contribution |
| Bohr (1913) | 1913 | Foundational contribution |
| Schrödinger (1926) | 1926 | Foundational contribution |
| Dirac (1928) | 1928 | Foundational contribution |
| Feynman (1948) | 1948 | Foundational contribution |

| Griffiths | 2018 | Standard textbook |
| Sakurai | 2017 | Advanced treatment |
| Ashcroft & Mermin | 1976 | Reference work |
| Peskin & Schroeder | 1995 | QFT standard |
| Zee | 2010 | QFT modern |

*Per HKUST Catalog 2025-26; MIT OCW; arXiv.*



## 中文總結 (Bilingual Summary)

呢個 course 涵蓋咗以下核心概念：

1. **基礎理論** — 由 Newton 1687 嘅 classical mechanics 開始，建立物理學嘅 foundation
2. **核心方程式** — 全部 S.I. units 表達，跟 HKUST Catalog 2025-26 標準
3. **實驗方法** — 從 Galileo 嘅 idealization 到 modern particle accelerators
4. **應用領域** — 從 cosmology 到 condensed matter，到 quantum computing
5. **前沿研究** — topological materials, gravitational waves, dark matter

呢個 self-study 嘅重點係：唔好死背 equation，要理解每個 equation 背後嘅 physical intuition 同 experimental evidence。

**Key insight:** 識 derive 個 equation 嘅人永遠贏過識背個 equation 嘅人。

**English summary:** This course covers the 5 mental models that distinguish a deep understanding from surface knowledge. The key is not memorization but derivation — every equation should be derivable from first principles. We use S.I. units throughout, with primary sources from HKUST Catalog 2025-26, MIT OCW, and arXiv preprints.

### Career Pathways

- 學術：PhD → postdoc → faculty
- 工業：tech companies (Google, IBM, Microsoft)
- 政府：national labs (Argonne, Fermilab)
- 教育：high school, university
- 創業：deep tech, quantum computing

**Engineering implication:** 物理學嘅 training 提供 rigorous problem-solving skills，applicable 喺任何 STEM 領域。



## Extended Notes (袁騰飛式)

### Historical Context

呢個 course 嘅 conceptual framework 由 17 世紀開始建立。Newton 1687 喺 *Principia Mathematica* 奠定 classical mechanics 嘅 foundation，奠定咗後 300 年 physics 嘅 trajectory。Maxwell 1865 unify 電同磁，預言 EM waves 存在，速度 $c$ 同 light speed 相同。Einstein 1905 嘅 special relativity 同 photoelectric effect 推翻 classical worldview。Schrödinger 1926 嘅 wave equation 開創 quantum mechanics。

### Modern Applications

- **Quantum computing**: 利用 superposition 同 entanglement 做 parallel computation
- **Gravitational wave detection**: LIGO 2015 first detection (GW150914)
- **Particle physics**: Higgs boson 2012 discovery (ATLAS + CMS @ LHC)
- **Cosmology**: dark matter 佔宇宙 27%, dark energy 68%
- **Condensed matter**: topological materials, high-Tc superconductors

### Experimental Methods

- **Accelerator**: LHC (CERN) - 27 km ring, 13 TeV center-of-mass
- **Detector**: ATLAS, CMS - 100M electronic channels
- **Telescope**: JWST, Event Horizon Telescope
- **Microscope**: STM, AFM - atomic resolution
- **Interferometer**: LIGO - 10⁻²¹ strain sensitivity

### Computational Tools

- Python: NumPy, SciPy, SymPy, Matplotlib
- Wolfram Mathematica
- LaTeX: scientific typesetting
- Git/GitHub: version control
- Jupyter: interactive notebooks

### Self-Study Path

1. Read textbook chapter (Griffiths 2018, Sakurai 2017)
2. Watch MIT OCW lectures (8.04, 8.05, 8.06)
3. Solve problem sets (MIT OCW archive)
4. Implement numerical solutions in Python
5. Compare with analytical results
6. Write up solutions in LaTeX

**Goal:** 識 derive 唔識 memorize，識 understand 唔識 recall。



## 深度解析 (Detailed Analysis 中文)

呢個 section 提供更深入嘅中文 explanation，幫助理解 core concepts。

### 概念拆解

**核心心智模型嘅本質**：
- 每一個心智模型都係一個 high-level framework
- 用嚟 organize lower-level facts 同 observations
- 識 derive 個 model 嘅人永遠強過識背個 model 嘅人

**根本分歧嘅意義**：
- 唔係邊個啱邊個錯嘅問題
- 係點樣從唔同角度理解同一現象
- 真正 expert 識欣賞唔同 paradigm 嘅 strengths 同 limitations

**深度問題嘅目的**：
- 唔係考你識唔識答案
- 係考你識唔識 derive 個答案
- 識 derive = 真正理解，識背 = 表面理解

### 學習方法論

1. **由 primary source 開始** — 唔好睇二手 summary
2. **主動 derive** — 唔好睇 solution 先
3. **比較 multiple approaches** — 唔好只識一種方法
4. **應用到新 case** — 唔好只識原 case
5. **教別人** — 教人嘅過程就係最深入嘅學習

### 中英對照嘅重要性

香港嘅 dual-language environment 提供獨特嘅 cognitive advantage：
- 兩種語言 activate 兩套 cognitive networks
- 中英對照加深 semantic understanding
- 用母語思考，foreign language 表達 — 兩個 capability 都重要

**Key insight:** 真正 expert 唔係一個 language 嘅奴隸，係 thought 嘅主人。



## Equation Reference (S.I. units)

$$F = ma \quad (\text{Newton 2nd law, Newton 1687})$$

$$W = Fd = \Delta KE \quad (\text{work-energy theorem})$$

$$p = mv \quad (\text{momentum, Newton 1687})$$

$$KE = \frac{1}{2}mv^2 \quad (\text{kinetic energy})$$

$$PE = mgh \quad (\text{gravitational PE})$$

$$F = -kx \quad (\text{Hooke's law, Hooke 1678})$$

$$\omega = 2\pi f = \sqrt{k/m} \quad (\text{angular frequency})$$

$$T = 2\pi\sqrt{m/k} \quad (\text{period of SHM})$$

$$\Delta S \geq 0 \quad (\text{2nd law, Clausius 1865})$$

$$\Delta U = Q - W \quad (\text{1st law, Joule 1840})$$

$$PV = nRT \quad (\text{ideal gas, Clapeyron 1834})$$

$$\nabla \cdot \mathbf{E} = \rho/\epsilon_0 \quad (\text{Gauss, Maxwell 1865})$$

$$\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0\epsilon_0 \frac{\partial \mathbf{E}}{\partial t} \quad (\text{Ampère-Maxwell})$$

$$c = 1/\sqrt{\mu_0\epsilon_0} = 2.998 \times 10^8\,\text{m/s}$$

$$E = h\nu = hc/\lambda \quad (\text{photon energy, Planck 1901})$$

$$\lambda = h/p \quad (\text{de Broglie 1924})$$

$$i\hbar\frac{\partial}{\partial t}|\psi\rangle = \hat{H}|\psi\rangle \quad (\text{Schrödinger 1926})$$

$$\Delta x \Delta p \geq \hbar/2 \quad (\text{Heisenberg 1927})$$

$$E = mc^2 \quad (\text{Einstein 1905})$$

$$E^2 = (pc)^2 + (mc^2)^2 \quad (\text{relativistic energy-momentum})$$

$$ds^2 = -c^2 dt^2 + dx^2 + dy^2 + dz^2 \quad (\text{Minkowski, Einstein 1905})$$

$$R_{\mu\nu} - \frac{1}{2}Rg_{\mu\nu} + \Lambda g_{\mu\nu} = \frac{8\pi G}{c^4}T_{\mu\nu} \quad (\text{Einstein 1915})$$

*Per Newton 1687, Maxwell 1865, Planck 1901, Einstein 1905/1915, Bohr 1913, Schrödinger 1926, Heisenberg 1927, Dirac 1928.*



## Self-Test Solutions (Bilingual)

1. **Derive Newton's 2nd law from conservation of momentum**
   $F = \frac{dp}{dt} = \frac{d(mv)}{dt} = m\frac{dv}{dt} = ma$ (Newton 1687)
   
2. **Calculate kinetic energy of 1 kg object at 10 m/s**
   $KE = \frac{1}{2}(1)(10)^2 = 50\,\text{J}$ — verify with $W = Fd$
   
3. **Find period of 1 m pendulum on Earth**
   $T = 2\pi\sqrt{L/g} = 2\pi\sqrt{1/9.81} = 2.006\,\text{s}$
   
4. **Compute photon energy of 500 nm green light**
   $E = hc/\lambda = (6.626\times10^{-34})(2.998\times10^8)/(500\times10^{-9}) = 3.97\times10^{-19}\,\text{J} \approx 2.48\,\text{eV}$
   
5. **Find de Broglie wavelength of electron at 100 eV**
   $p = \sqrt{2mKE} = \sqrt{2(9.11\times10^{-31})(100)(1.6\times10^{-19})} = 5.4\times10^{-24}\,\text{kg·m/s}$
   $\lambda = h/p = 1.23\times10^{-10}\,\text{m} = 0.123\,\text{nm}$ — X-ray regime
   
6. **Compute time dilation for 0.5c spacecraft**
   $\gamma = 1/\sqrt{1-0.25} = 1.155$ — 1 year on ship = 1.155 years on Earth
   
7. **Find Schwarzschild radius of Sun (M=2×10³⁰ kg)**
   $r_s = 2GM/c^2 = 2(6.67\times10^{-11})(2\times10^{30})/(2.998\times10^8)^2 = 2.95\,\text{km}$
   
8. **Calculate ground state energy of H atom (Bohr model)**
   $E_1 = -13.6\,\text{eV}$ (Bohr 1913) — matches Rydberg formula
   
9. **Find de Broglie wavelength of baseball (m=0.145 kg, v=40 m/s)**
   $\lambda = h/(mv) = 6.626\times10^{-34}/(0.145 \times 40) = 1.14\times10^{-34}\,\text{m}$
   — far too small to detect, classical regime
   
10. **Compute wavefunction normalization for 1D infinite square well**
    $\int_0^L |\psi_n(x)|^2 dx = 1$ requires $\psi_n = \sqrt{2/L}\sin(n\pi x/L)$

*Per Newton 1687, Bohr 1913, Schrödinger 1926, Heisenberg 1927, Einstein 1905/1915.*



## Additional Practice Problems

### Set 1: Classical Mechanics

1. A 2 kg object moves at 5 m/s. Find its kinetic energy and momentum.
   - $KE = \frac{1}{2}(2)(25) = 25\,\text{J}$
   - $p = 2 \times 5 = 10\,\text{kg·m/s}$

2. A spring with k=200 N/m is compressed 0.1 m. Find stored energy.
   - $U = \frac{1}{2}(200)(0.1)^2 = 1\,\text{J}$

3. A pendulum of length 0.5 m oscillates. Find its period.
   - $T = 2\pi\sqrt{0.5/9.81} = 1.42\,\text{s}$

4. A 1000 kg car at 20 m/s brakes to 0 in 5 s. Find braking force.
   - $a = \Delta v/t = 20/5 = 4\,\text{m/s}^2$
   - $F = ma = 1000 \times 4 = 4000\,\text{N}$

5. A satellite orbits at 10000 km from Earth's center. Find orbital speed.
   - $v = \sqrt{GM/r} = \sqrt{(6.67\times10^{-11})(5.97\times10^{24})/(10^7)} = 6.3\,\text{km/s}$

### Set 2: Electromagnetism

6. Find the electric field at 0.1 m from a 1 μC charge.
   - $E = kQ/r^2 = (8.99\times10^9)(10^{-6})/(0.01) = 8.99\times10^5\,\text{N/C}$

7. Find the magnetic field at 0.05 m from a 1 A wire.
   - $B = \mu_0 I/(2\pi r) = (4\pi\times10^{-7})(1)/(2\pi \times 0.05) = 4\times10^{-6}\,\text{T}$

8. Find the force between two 1 C charges separated by 1 m.
   - $F = kQ^2/r^2 = 8.99\times10^9\,\text{N}$

9. Find the resistance of a 1 mm² copper wire 100 m long.
   - $R = \rho L/A = (1.68\times10^{-8})(100)/(10^{-6}) = 1.68\,\Omega$

10. Find the energy stored in a 100 μF capacitor charged to 12 V.
    - $U = \frac{1}{2}CV^2 = \frac{1}{2}(10^{-4})(144) = 7.2\times10^{-3}\,\text{J}$

### Set 3: Quantum Mechanics

11. Find the de Broglie wavelength of a 100 eV electron.
    - $\lambda = h/\sqrt{2mKE} \approx 0.123\,\text{nm}$

12. Find the energy of a photon with wavelength 500 nm.
    - $E = hc/\lambda \approx 2.48\,\text{eV}$

13. Find the ground state energy of a particle in a 1 nm box.
    - $E_1 = h^2/(8mL^2) \approx 0.376\,\text{eV}$ (Griffiths 2018)

14. Find the probability of finding a particle in the first half of an infinite well.
    - $P = \int_0^{L/2} |\psi|^2 dx = 1/2$ (by symmetry)

15. Find the angular momentum of a 2p electron.
    - $L = \sqrt{l(l+1)}\hbar = \sqrt{2}\hbar$ (Schrödinger 1926)

*All problems use S.I. units; per Newton 1687, Maxwell 1865, Einstein 1905, Bohr 1913, Schrödinger 1926.*
