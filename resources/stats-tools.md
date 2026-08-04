# Resources — Statistics & Data Tools (Python-Friendly Edition)

> **Updated:** June 2026 — Python elevated to co-primary tool alongside JASP, reflecting your Data Science Python certificate.

## Philosophy

Use the **right tool for the job**:
- **JASP** for quick analyses + APA-formatted output
- **R** for reproducibility + advanced stats (SEM, psychometrics)
- **Python** for your existing strengths + custom analysis + integration with AI agents

You don't need to master all three. Pick one primary + one backup.

---

## Tool 1: JASP (free, GUI) — RECOMMENDED PRIMARY FOR LEARNING

- **URL:** https://jasp-stats.org
- **Why:** Psychology's most user-friendly stats tool. Point-and-click, APA-formatted output, Bayesian options built-in.
- **Install:** macOS, Windows, Linux. ~200MB.

### JASP Workflow (Month 1+)

| Analysis | JASP Module | When |
|---|---|---|
| Descriptive stats | Descriptives | Always first |
| T-test | T-Tests | 2-group comparisons |
| ANOVA | ANOVA | 3+ group comparisons |
| Correlation | Regression → Correlation Matrix | Variable relationships |
| Chi-square | Frequencies → Contingency Tables | Categorical data |
| Regression | Regression | Prediction |
| Factor analysis | Factor | Questionnaire validation |
| Reliability (Cronbach's α) | Reliability | Scale validation |
| SEM | SEM (advanced module) | Month 5+ if needed |

---

## Tool 2: R + RStudio (free, powerful) — RECOMMENDED FOR CAPSTONE

- **URL:** https://cran.r-project.org + https://posit.co/download/rstudio-desktop/
- **Why:** Industry standard for advanced stats + reproducibility. Quarto/R Markdown for publication-quality reports.

### Key R Packages for Psychology

```r
install.packages(c(
  "psych",      # psychometrics, factor analysis, reliability
  "lavaan",     # SEM, confirmatory factor analysis
  "lme4",       # mixed-effects models
  "ggplot2",    # publication-quality plots
  "dplyr",      # data wrangling
  "tidyr",      # data tidying
  "broom",      # tidy model output
  "papaja",     # APA-style R Markdown
  "osfr",       # OSF integration
  "effectsize", # effect sizes (Cohen's d, eta-squared, etc.)
  "pwr",        # power analysis
  "corrplot"    # correlation matrices
))
```

### When to Use R vs JASP

| Task | Tool |
|---|---|
| Quick descriptives, basic tests | **JASP** (faster) |
| Reproducible analysis script | **R** (script = audit trail) |
| Custom plots for report | **R** (ggplot2) |
| Factor analysis / SEM | **R** (psych, lavaan) |
| Power analysis | **R** (pwr package) |
| Bayesian stats | **JASP** (built-in) or R (brms) |
| APA-formatted manuscript | **R** (papaja) |

---

## Tool 3: Python (you already know it) — CO-PRIMARY FOR YOUR WORKFLOW

- **Why:** Your Data Science Python certificate is a real asset. Don't abandon it for R.
- **Use cases:** Custom analysis, web scraping for survey recruitment, NLP on open-ended responses, integration with AI agents

### Key Python Packages for Psychology Stats

```bash
pip install pandas numpy scipy statsmodels pingouin matplotlib seaborn scikit-learn jupyter
```

### Package Cheat Sheet

| Package | Use |
|---|---|
| **pandas** | Data wrangling, CSV/Excel reading |
| **numpy** | Numerical computing |
| **scipy.stats** | t-test, ANOVA, chi-square, non-parametric tests |
| **statsmodels** | Regression, GLM, time series, detailed output |
| **pingouin** | Psychology-specific stats (Cronbach's α, ICC, Bayesian t-tests, effect sizes) |
| **matplotlib + seaborn** | Visualization (publication-quality with effort) |
| **scikit-learn** | ML, clustering (for subfield like psychometrics) |
| **jupyter** | Interactive notebooks for analysis |
| **factor_analyzer** | Exploratory + confirmatory factor analysis |
| **semopy** | SEM in Python (if you want to avoid R) |

### Python Quick-Start for Psych Stats

```python
import pandas as pd
import pingouin as pg
import seaborn as sns
import matplotlib.pyplot as plt

# Load data
df = pd.read_csv('capstone/data/processed/analysis-ready.csv')

# Descriptives
print(df.describe())

# Cronbach's alpha
alpha, ci = pg.cronbach_alpha(df[['item1', 'item2', 'item3', 'item4', 'item5']])
print(f"Cronbach's α = {alpha:.3f} (95% CI: {ci[0]:.3f} - {ci[1]:.3f})")

# Correlation matrix with p-values
corr = pg.pairwise_corr(df, columns=['big5_O', 'big5_C', 'decision_style_analytical'])
print(corr)

# T-test
ttest = pg.ttest(df[df['group'] == 'engineer']['risk'],
                 df[df['group'] == 'non_engineer']['risk'])
print(ttest)
```

### When to Use Python vs R vs JASP

| Task | Best Tool |
|---|---|
| Quick learning + first analyses | **JASP** |
| Reproducible capstone analysis | **R** (more psych-specific packages) |
| Custom analysis (your own algorithms, web scraping, NLP) | **Python** |
| Factor analysis / SEM (advanced) | **R** (more mature packages) |
| Effect sizes + Bayesian | **JASP** or **Python (pingouin)** |
| Data wrangling | **Python (pandas)** or **R (dplyr)** — pick one |
| Publication-quality plots | **R (ggplot2)** > Python (matplotlib) |
| Integration with your AI agents | **Python** (no contest) |

### Recommended Path

- **Month 1:** JASP only (learn stats concepts)
- **Month 2:** Add R for one analysis
- **Month 3:** Add Python for one analysis
- **Month 4+:** Pick your primary based on capstone needs
- **Capstone:** Use the tool that gets you a publication-quality report fastest

---

## Survey Tools

| Tool | Free Tier | Use |
|---|---|---|
| **Google Forms** | Unlimited | Quick pilots, simple designs |
| **Qualtrics** | Limited (HKU alumni may have access) | Pro research, branching |
| **Tally.so** | Generous free | Modern, mobile-first |
| **Prolific** | Pay-per-respondent | Recruitment for capstone (better than MTurk) |

For capstone: **Qualtrics (if available) or Tally + Prolific**.

---

## Data Repositories (for practice + capstone literature)

| Repo | Content |
|---|---|
| **OSF** | https://osf.io — datasets + preregistrations |
| **Kaggle** | https://kaggle.com/datasets — search "psychology", "mental health", "personality" |
| **ICPSR** | https://icpsr.umich.edu — major social science archive |
| **UK Data Service** | https://ukdataservice.ac.uk — UK longitudinal studies |
| **AddHealth** | https://addhealth.cpc.unc.edu — adolescent health (US) |
| **MIDUS** | https://midus.wisc.edu — midlife in US |

---

## Reproducibility Stack (Month 5+)

- **RStudio Projects** — one project per analysis
- **Python virtualenv / conda** — environment isolation
- **Git** — version control for analysis scripts (this repo!)
- **OSF** — preregister capstone hypotheses
- **Quarto** — reproducible reports in R + Python (best of both worlds)
- **renv** — R package version pinning
- **pip-tools** — Python dependency pinning

---

## Power Analysis (Before Capstone)

You'll need a power analysis to justify your sample size. Use:
- **G*Power** (free, GUI, Windows/Mac) — most common in psychology
- **R `pwr` package** — for scripted power analyses
- **Python `statsmodels.stats.power`** — for programmatic

Standard targets:
- Effect size: Cohen's d = 0.5 (medium) or f² = 0.15 (medium)
- Alpha: 0.05
- Power: 0.80
- For multiple regression with 5 predictors: N ≥ 92
- For t-test (2 groups): N ≥ 64 per group
- For correlation: N ≥ 84 to detect r = 0.30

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
