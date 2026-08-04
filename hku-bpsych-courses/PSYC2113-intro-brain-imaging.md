# PSYC2113 — Introduction to Brain Imaging

/** HKU | BPSych | 6 credits | Prereq: PSYC1001 & PSYC1004 | Instructor: Dr. SH Cheung */

---

## 問題 1：5 個核心心智模型

### 1. The BOLD Signal — 血氧水平依賴信號
**學者**: Seiji Ogawa (1990, Bell Labs), Kwong et al. (1992), Bandettini et al. (1992)

**研究**: Ogawa discovered that deoxygenated hemoglobin (dHb) acts as an endogenous contrast agent. When neurons fire (increasing metabolic demand), cerebral blood flow increases disproportionately (↑CBF > ↑CMRO2), leading to local accumulation of oxygenated hemoglobin → reduced BOLD contrast on T2*-weighted images.

**核心數字**:
- BOLD signal change: ~1-5% at 3T, ~2-10% at 7T
- Hemodynamic response function (HRF) peaks ~4-6 seconds post-stimulus
- Delay to peak varies by brain region (visual: ~4s; motor: ~5s; PFC: ~6s)
- Spatial resolution: ~2-3mm voxel at 3T; temporal resolution: ~1-2 seconds
- The "vascular steal" effect: lesions can paradoxically INCREASE BOLD signal

**機制**: Neuronal activity → astrocyte Ca²⁺ → vasodilation (NO, prostaglandins) → increased CBF → BOLD fMRI signal increase. Neurovascular coupling is imperfect — vascular pathology can confound interpretation.

---

### 2. fMRI Experimental Design — fMRI實驗設計
**學者**: Karl Friston (UCL), Rik Henson (MRC CBU), Linda Buck (Nobel 2004)

**研究**: Block designs (simple, high power) vs. event-related designs (temporal resolution, trial-by-trial variability) vs. mixed designs. General Linear Model (GLM) is the workhorse analysis: Y = βX + ε, where Y = observed signal, β = effect size, X = design matrix, ε = error.

**核心數字**:
- Signal-to-noise ratio (SNR): ~100:1 for typical fMRI voxels
- Typical scan session: 10-20 minutes before head movement becomes problematic
- Multiple comparison problem: with ~50,000 voxels, p<0.05 by chance → ~2,500 false positives. Family-wise error (FWE) correction requires p<0.000001 or FDR q<0.05
- Effect sizes in fMRI: Cohen's d = 0.3-1.0 for typical cognitive tasks
- Minimum sample size for reliable individual differences: n≥20 (Poldrack & Mumford)

**問題**: Reverse inference fallacy — "if region X is active, the participant is doing Y." Region X may be active in many different tasks.

---

### 3. Structural MRI — 結構磁共振成像
**學者**: Jernigan, Dale, Giedd

**研究**: Voxel-based morphometry (VMB), cortical thickness measurements, surface-based morphometry (FreeSurfer). Longitudinal designs track developmental change: hippocampal atrophy in PTSD (1-2% per year), cortical thinning in schizophrenia (1% per year), enlarged ventricles in neurodegenerative disease.

**核心數字**:
- T1-weighted images: voxel size ~1mm³
- Gray matter density differences in schizophrenia: Cohen's d = 0.5-0.8
- DTI fractional anisotropy: normal aging decreases ~0.5% per year after age 30
- Cortical surface area peaks ~age 11-12; cortical thickness peaks ~age 7-9

---

### 4. EEG/MEG — 腦電圖與腦磁圖
**學者**: Hans Berger (1930, first human EEG), David Cohen (MEG discovery 1968)

**研究**: EEG directly measures postsynaptic potentials (dendritic currents) at millisecond resolution — far superior temporal resolution to fMRI. Event-related potentials (ERPs): P300, N400, mismatch negativity (MMN). MEG directly measures intracellular currents with superior spatial resolution (~2-3mm) to EEG.

**核心數字**:
- EEG temporal resolution: ~1ms
- EEG spatial resolution: ~2-3cm (blurred by volume conduction)
- MEG temporal resolution: ~1ms; spatial: ~2-3mm
- ERP latency P300: ~300ms post-stimulus (correlates with attention allocation)
- N400: ~400ms post-semantic violation (semantic processing)

**互補性**: EEG/MEG → millisecond temporal dynamics; fMRI → second-scale hemodynamic response. Combined EEG-fMRI = best of both worlds (though technically challenging).

---

### 5. Diffusion Imaging — 擴散磁共振成像
**學者**: Derek Le Bihan (1985, concept), Peter Basser (1994, DTI model)

**研究**: DTI measures water diffusion anisotropy — in white matter, water diffuses faster along axons (parallel) than perpendicular to them. Fractional anisotropy (FA) reflects axonal density, myelination, and coherence. Diffusion tensor model is oversimplified — newer models (NODDI, HARDI) model crossing fibers.

**核心數字**:
- FA normal range: 0.3-0.8 (higher = more directional)
- FA decreases in: demyelination (-20-30%), Wallerian degeneration (-15-25%), axonal loss (-10-20%)
- FA increases in: development (childhood to adulthood), some learning
- Typical diffusion sequence: b=1000 s/mm², ~60 directions
- Tractography: streamlines are mathematical constructs, NOT anatomical reality

---



### Key equations (S.I. units where applicable)

$$F = ma \quad (\text{Newton 2nd law, Newton 1687})$$

$$E = h\nu \quad (\text{Planck 1901})$$

$$i\hbar\frac{\partial}{\partial t}|\psi\rangle = \hat{H}|\psi\rangle \quad (\text{Schrödinger 1926})$$

$$h = 6.626 \times 10^{-34}\,\text{J·s}$$

$$\hbar = h/2\pi = 1.054 \times 10^{-34}\,\text{J·s}$$

$$c = 2.998 \times 10^8\,\text{m/s}$$

*Per Newton 1687, Planck 1901, Schrödinger 1926.*

## 問題 2：3 個根本分歧

### A. Cognitive Neuroscience vs. Clinical Translation — 認知神經科學 vs. 臨床轉化
**立場 A (認知神經科學)**: fMRI provides fundamental insights into brain-cognition relationships. Localization of function is the primary goal. Reverse inference is a useful heuristic.

**立場 B (懷疑論)**: fMRI is too noisy, too variable, too indirect (BOLD → neural activity is not 1:1). Most "findings" do not replicate (Eklund et al., 2016: ~50% of fMRI cluster-level inferences are wrong at p<0.05). Clinical translation is premature.

> Eklund, Nichols & Knutsson (2016): "Cluster failure: Why fMRI inferences for spatial extent have inflated false-positive rates." PNAS.

**調和**: Neuroimaging should be theory-driven, adequately powered (n≥30), preregistered, with ROI-based analyses rather than whole-brain.

---

### B. Univariate vs. Multivariate Patterns — 單變量 vs. 多變量模式
**立場 A (單變量)**: Average activity in specific brain regions explains cognitive processes. Mass univariate analysis (one voxel/region at a time) is sufficient.

**立場 B (多變量/機器學習)**: Distributed patterns across many voxels contain more information than any single region. MVPA (multivariate pattern analysis), RSA (representational similarity analysis), and pattern classifiers (SVM, RSA) reveal information not available in univariate maps.

> "The brain does not have pixels; it has patterns." — Kriegeskorte & Kievit (2013)

---

### C. Localization vs. Network View — 功能定位 vs. 網絡視角
**立場 A (模塊化)**: Specific brain regions subserve specific functions. Lesion studies + fMRI converge on modular organization (Fusiform Face Area, Broca's area, etc.)

**立場 B (連接組學)**: Cognitive functions emerge from dynamic interactions between distributed networks. The connectome (White et al., 1986) — patterns of structural and functional connectivity — determines function, not localization.

> "Everything is everywhere in the brain." — Karl Friston's parcellation challenge

---

## 問題 3：10 個深度問題

1. **If the hemodynamic response function varies across brain regions and individuals, how does this affect the reliability of fMRI findings?**
2. **Why does the BOLD signal have a 1-2 second delay from neural activity, and what does this limit us from studying?**
3. **What explains the high false positive rates in fMRI cluster inference reported by Eklund et al. (2016), and how have methods improved?**
4. **How do we reconcile the excellent temporal resolution of EEG with the poor spatial resolution, and what are the solutions?**
5. **If DTI tractography produces "mathematical streamlines" rather than anatomical reality, what are the implications for clinical applications?**
6. **How does the concept of "reverse inference" create logical problems for interpreting fMRI activation patterns?**
7. **What is the relationship between functional activation (fMRI) and structural connectivity (DTI) in predicting behavior?**
8. **How does test-retest reliability of fMRI (ICC = 0.3-0.6) affect its use as a biomarker?**
9. **What are the specific absorption rate (SAR) safety concerns for high-field MRI (7T, 11.7T)?**
10. **How does the open science movement (OSF, preregistration) address the replication crisis in neuroimaging?**

---

# 核心心智模型深化（中英對照）

## 1. fMRI Physics and Signal — 1.1 磁共振成像物理學

MRI physics: hydrogen nuclei (protons) align with main magnetic field (B0). Radiofrequency (RF) pulse tips protons into transverse plane. When RF is turned off, protons relax back to equilibrium, emitting signal detected by receiver coils. T1 relaxation (spin-lattice): protons give energy to surrounding lattice. T2 relaxation (spin-spin): protons interact with each other, dephasing. T2* includes inhomogeneity effects (including BOLD signal).

### 1.2 BOLD Contrast Mechanism

BOLD = Blood Oxygen Level Dependent contrast. Oxyhemoglobin is diamagnetic (like tissue); deoxyhemoglobin is paramagnetic (distorts magnetic field). Increased neuronal activity → increased oxygen consumption → compensatory ↑CBF (2-3x metabolic demand) → washout of dHb → increased T2* signal. The coupling between neural activity and hemodynamic response is mediated by astrocytes via nitric oxide and prostaglandins.

### 1.3 前額葉皮層fMRI的特殊挑戰

PFC challenges: (1) larger HRF latency variation (~5-7 seconds); (2) higher susceptibility artifacts (air-tissue interfaces in sinuses); (3) more variable inter-subject anatomy; (4) stronger aging effects. Solution: longer trials, region-of-interest analyses, higher spatial resolution at 7T.

### 1.4 Statistical Analysis: GLM

General Linear Model: Y = Xβ + ε. The design matrix X models expected hemodynamic response for each condition. β parameters are estimated using ordinary least squares. Statistical maps (β maps) are thresholded using random field theory or permutation tests. Key confound: head motion (even 0.5mm can create artifacts). ICA (Independent Component Analysis) can separate signal from artifact.

### 1.5 Multiple Comparisons Correction

With ~50,000 voxels, chance alone produces thousands of voxels at p<0.05. Solutions: (1) Bonferroni: too conservative for neuroimaging; (2) Random Field Theory: accounts for spatial smoothness; (3) FDR (Benjamini-Hochberg): controls proportion of false positives among rejections; (4) AlphaSim (Monte Carlo simulation); (5) Threshold-free cluster enhancement (TFCE): more sensitive to spatially distributed effects.

---

## 2. EEG — 2.1 Event-Related Potentials (ERPs)

ERPs: averaging EEG time-locked to stimulus onset reveals components reflecting specific cognitive processes. Key components: N100 (sensory processing), P200 (attention), N200 (conflict monitoring), P300 (attention/working memory update), N400 (semantic integration), P600 (syntactic processing). Each component has specific generators (brain regions) and peaks (timing), providing millisecond-resolution markers of cognitive processes.

### 2.2 Frequency Bands and Oscillations

EEG oscillations: Delta (1-4 Hz): deep sleep; Theta (4-8 Hz): memory consolidation, meditation; Alpha (8-13 Hz): idling, relaxation, sensory inhibition; Beta (13-30 Hz): active thinking, motor planning; Gamma (30-100 Hz): feature binding, consciousness. Phase-amplitude coupling (PAC): low-frequency phase modulates high-frequency amplitude, linking theta phase to gamma amplitude during memory encoding.

### 2.3 EEG的空間分辨率問題

Volume conduction: currents spread through the skull and scalp, blurring spatial signal. Inverse problem: from scalp EEG potentials, we must estimate brain sources — this is mathematically underdetermined (many possible source configurations produce identical scalp potentials). Solutions: dipole modeling, beamforming (LCMV), minimum norm estimation, Bayesian methods.

### 2.4 認知負荷的神經標誌

EEG markers of cognitive load: (1) frontal midline theta (4-8 Hz) increases with working memory load; (2) alpha suppression (8-13 Hz) reflects disengaged attention; (3) gamma synchronization (30-100 Hz) reflects feature binding. P300 amplitude decreases with increasing working memory load (resource allocation model).

### 2.5 臨床EEG

Clinical EEG applications: (1) epilepsy: seizure detection, focus localization; (2) sleep disorders: sleep staging; (3) coma: brain death confirmation; (4) ADHD: increased theta/beta ratio (theta/beta ratio = 4.4 ± 1.4 in ADHD vs. 2.1 ± 0.5 in controls); (5) TBI: reduced alpha variability predicts poor outcome.

---

## 3. Diffusion Imaging — 3.1 DTI模型的局限性

DTI (Diffusion Tensor Imaging) assumes Gaussian diffusion, but in white matter, water follows complex non-Gaussian paths (crossing fibers, bending fibers). The tensor model produces only one principal direction per voxel — inadequate for voxels containing crossing fibers (up to 60-90% of white matter voxels). Q-ball imaging, HARDI (High Angular Resolution Diffusion Imaging), and NODDI (Neurite Orientation Dispersion and Density Imaging) address this limitation.

### 3.2 白質追蹤與追蹤術的局限性

Tractography: mathematical integration of principal diffusion directions to reconstruct white matter pathways. Limitations: (1) streamlines are NOT anatomical fibers — they are mathematical constructs; (2) current algorithms produce ~30-50% false positive and false negative connections; (3) spatial resolution (2mm³ voxels) cannot resolve individual axons; (4) deterministic tractography underestimates connectivity; probabilistic tractography provides confidence intervals but is not probability of anatomical connection.

### 3.3 白質發育與老化

White matter development: myelination proceeds from central to peripheral, posterior to anterior, sensory to motor to association areas. DTI shows: FA increases from childhood to adulthood; RD (radial diffusivity) decreases (reflecting myelination); AD (axial diffusivity) remains relatively stable. Aging: FA decreases ~0.5% per year after age 30; myelin breaks down (increased RD); Wallerian degeneration in prefrontal tracts.

### 3.4 臨床擴散成像

Clinical applications: (1) stroke: reduced ADC (apparent diffusion coefficient) within minutes of ischemia; (2) multiple sclerosis: T2 hyperintensities + reduced FA in lesions; (3) traumatic brain injury: DAI (diffuse axonal injury) → reduced FA in corpus callosum and corona radiata; (4) psychiatric: reduced FA in frontal white matter in schizophrenia; (5) surgical planning: tractography of motor pathways.

### 3.5 結構連接組學

Structural connectomics: whole-brain white matter tractography → connectivity matrix → graph theory analysis. Key metrics: degree (number of connections), betweenness centrality (importance for network communication), clustering coefficient (local efficiency), modularity (community structure). Small-world networks: high clustering + short path length (efficient information processing). Hub regions: high degree + high betweenness (critical for integration).

---

## 4. Network Neuroscience — 4.1 靜息態功能連接

Resting-state fMRI: blood oxygen fluctuations at rest (no task) show coherent patterns — "intrinsic connectivity networks" (ICNs). Default Mode Network (DMN): medial PFC, PCC, angular gyrus — active during mind-wandering, social cognition, episodic memory. Task-positive networks: fronto-parietal control network — active during externally directed tasks. Negative correlation between DMN and task networks suggests competitive interaction.

### 4.2 圖論分析

Graph theory in network neuroscience: brain network = graph (nodes = brain regions, edges = structural/functional connections). Small-world organization: high clustering + short path length → efficient information processing with minimal wiring cost. Hub nodes (high degree, high betweenness centrality): PCC, mPFC, precuneus, angular gyrus, pulvinar — form the "structural core" (Hagmann et al., 2008).

### 4.3 功能連接的動態性

Static functional connectivity (average over scan session) misses important dynamics. Dynamic functional connectivity: sliding window analysis reveals reconfiguration of networks over seconds. States: some subjects show more "variable" states; greater dynamic variability is associated with creativity and flexible behavior; reduced variability is associated with ADHD, schizophrenia, aging.

### 4.4 任務-誘發與任務-陰性激活

Task-evoked activations: increases in BOLD signal during task performance (regions recruited for task). Task-negative activations: decreases below baseline during task performance (regions suppressed during external focus). Default mode interference hypothesis: difficulty suppressing DMN predicts worse task performance. Practice leads to reduced DMN suppression and increased efficiency.

### 4.5 發育中的連接組

Developmental connectomics: from childhood to adulthood, functional networks show "segregation → integration" shift. Young children: highly modular, localized networks; adults: distributed integration, long-range connections. Pruning: elimination of weak/surplus connections; myelination: speed up of remaining connections. This is consistent with the "developmental mismatch" model of adolescent cognition.

---

## 5. Advanced Methods and Open Science — 5.1 多模態成像

Multimodal integration: (1) EEG-fMRI: EEG provides millisecond temporal resolution, fMRI provides centimeter spatial resolution; combination allows tracking of neural dynamics with high spatial precision; (2) MEG-fMRI: MEG's superior spatial resolution complements fMRI's whole-brain coverage; (3) PET-MRI: simultaneous measurement of molecular (dopamine synthesis, receptor binding) and structural/functional information; (4) NIRS-fMRI: portable near-infrared spectroscopy combined with fMRI.

### 5.2 超高場磁共振 (7T, 11.7T)

High-field MRI advantages: (1) higher SNR (7T ~2.5x 3T); (2) greater BOLD sensitivity; (3) better spectroscopic resolution; (4) submillimeter resolution possible. Challenges: (1) SAR (Specific Absorption Rate) increases quadratically with field strength; (2) B0 inhomogeneity worsens; (3) RF coil design more complex; (4) safety concerns for implants.

### 5.3 神經影像的開放科學

Open science in neuroimaging: (1) OSF (Open Science Framework): pre-registration of hypotheses, data sharing; (2) Brain Imaging Data Structure (BIDS): standardized format for neuroimaging data; (3) NeuroVault: repository for unthresholded statistical maps; (4) COINSTAC: decentralized analysis for multi-site studies; (5) ABCD data release: adolescent brain cognitive development dataset (n>10,000). Benefits: increased transparency, reproducibility, secondary analysis.

### 5.4 神經影像的偽影與質量控制

Common artifacts: (1) head motion (can mimic or obscure true activation); (2) physiological noise (cardiac, respiratory); (3) gradient artifacts in EEG-fMRI; (4) susceptibility artifacts near air-tissue interfaces; (5) signal dropout in orbitofrontal and temporal poles. Quality control: manual inspection, automated QA pipelines (MRIQC), framewise displacement for fMRI, channel rejection for EEG.

### 5.5 解碼神經科學

Brain decoding: using machine learning to predict mental states from brain activity. Multivariate pattern analysis (MVPA): (1) searchlight analysis (classify at each voxel neighborhood); (2) whole-brain patterns; (3) ROI-based. Representational similarity analysis (RSA): compare brain patterns to model similarity matrices. Deep learning on fMRI: convolutional neural networks can decode mental states from fMRI with ~70-80% accuracy for many contrasts, but overfitting is a major concern with small samples.

---

## 深度自測問題詳解

**Q1: BOLD信號延遲1-2秒對研究有什麼影響？**
This limits fMRI to studying processes on timescales >2-3 seconds. Rapid cognitive events (<1s) like conscious perception, decision-making stages, and language processing can only be studied with EEG/MEG or event-related optical signals (NIRS). For fMRI, designs must account for HRF variability — visual cortex HRF peaks at ~4-5s, PFC at ~6-7s.

**Q2: 為什麼Eklund等人發現50%的fMRI結果是假陽性？**
The original SPM/FSL/AFNI cluster-wise inference algorithms used incorrect assumptions about smoothness (infinite smoothness required for RFT). More specifically: non-stationary smoothness in real fMRI data → actual number of independent resolution elements is higher → cluster p-values are underestimated. Solutions: non-parametric methods (permutation tests), proper smoothness estimation, TFCE.

**Q3: 為什麼EEG的空間分辨率差？**
Volume conduction — the head is a volume conductor. Currents from brain sources spread through the skull and scalp according to Poisson/Laplace equations, blurring spatial patterns. The inverse problem (from scalp potentials to brain sources) has no unique solution — infinite configurations of sources produce identical scalp potentials. This is why MEG (measuring magnetic fields, which pass through tissue unattenuated) has better spatial resolution.

**Q4: 什麼是"reverse inference"謬誤？**
"Region X was active → participant was doing Y." This is logically invalid because region X is not exclusively involved in Y — it may be involved in many processes. Example: "Broca's area was active → the participant was processing grammar." But Broca's area is also involved in music perception, tool use, and action recognition. Reverse inference can be made more valid by considering the probability of Y given X, using Bayes' theorem with prior knowledge.

---

## 5 個 Mermaid 圖解

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a2e', 'primaryBorderColor': '#0288D1'}}}%%
graph TB
    subgraph "BOLD Signal Generation BOLD信號產生"
        A["Neuronal Activity<br/>神經元放電"] --> B["↑Metabolic Demand<br/>代謝需求增加"]
        B --> C["Astrocyte Ca²⁺<br/>Astrocyte<br/>NO + PGs<br/>血管舒張"]
        C --> D["↑CBF > ↑CMRO₂<br/>腦血流量增加<br/>超過氧耗"]
        D --> E["↑OxyHb / ↓DeoxyHb<br/>氧合血紅蛋白↑<br/>脫氧血紅蛋白↓"]
        E --> F["↑T2* Signal<br/>BOLD信號增加"]
    end
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#F3E5F5', 'primaryTextColor': '#1a1a2e', 'primaryBorderColor': '#7B1FA2'}}}%%
graph LR
    subgraph "EEG Frequency Bands EEG頻段"
        A["Delta 1-4Hz<br/>深度睡眠<br/>🔴"] --> G["Slow Waves"]
        B["Theta 4-8Hz<br/>記憶/冥想<br/>🟡"] --> G
        C["Alpha 8-13Hz<br/>閒置/放鬆<br/>🟢"] --> G
        D["Beta 13-30Hz<br/>主動思考<br/>🔵"] --> G
        E["Gamma 30-100Hz<br/>特徵綁定<br/>⚪"] --> G
    end
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F5E9', 'primaryTextColor': '#1a1a2e', 'primaryBorderColor': '#388E3C'}}}%%
graph TB
    subgraph "Intrinsic Connectivity Networks 內在連接網絡"
        A["Default Mode Network<br/>DMN 默認模式網絡<br/>mPFC, PCC, Angular Gyrus<br/>Mind-wandering, Self"] --> D["Opposition<br/>抑制"]
        B["Fronto-Parietal Network<br/>FPN 額頂網絡<br/>DLPFC, IPL<br/>Executive Control"] --> D
        C["Salience Network<br/>SN 顯著性網絡<br/>AI, ACC, SMA<br/>Salience Detection"] --> B
    end
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FFF3E0', 'primaryTextColor': '#1a1a2e', 'primaryBorderColor': '#FF8F00'}}}%%
graph TB
    subgraph "DTI Limitations & Solutions DTI局限與解決方案"
        A["DTI Model<br/>Gaussian Diffusion<br/>❌ One fiber direction"] --> B["Crossing Fibers<br/>交叉纖維問題<br/>60-90% of WM voxels"]
        B --> C["HARDI / Q-ball<br/>Multiple Directions<br/>✅ Better modeling"]
        B --> D["NODDI<br/>Neurite Orientation<br/>Dispersion<br/>✅axon density + orientation"]
        A --> E["FA: simplified metric"]
        E --> F["Clinical: useful<br/>Research: insufficient"]
    end
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#FBE9E7', 'primaryTextColor': '#1a1a2e', 'primaryBorderColor': '#D84315'}}}%%
graph TB
    subgraph "fMRI Analysis Pipeline fMRI分析流程"
        A["Raw fMRI Data<br/>原始fMRI數據"] --> B["Motion Correction<br/>頭動校正<br/>Realign to mean"]
        B --> C["Slice Timing<br/>Slice Acquisition<br/>時間校正"]
        C --> D["Spatial Normalization<br/>標準化到MNI模板"]
        D --> E["Smoothing<br/>平滑 (FWHM~6-8mm)"]
        E --> F["GLM Analysis<br/>一般線性模型<br/>Y = Xβ + ε"]
        F --> G["Multiple Comparison<br/>Correction<br/>FWE/FDR/TFCE"]
        G --> H["Statistical Maps<br/>統計圖"]
    end
```

---

## 總結

PSYC2113 **Introduction to Brain Imaging** 系統介紹了神經影像學的主要方法及其在心理學研究中的應用：

1. **fMRI/BOLD** — 最廣泛使用但有時間分辨率限制
2. **EEG/MEG** — 毫秒級時間分辨率但空間分辨率差
3. **DTI** — 白質結構追蹤但追蹤術有局限性
4. **網絡神經科學** — 從定位論到連接組學的範式轉變
5. **開放科學** — 可重複性危機與質量控制的解決方案

**關鍵參考文獻**:
- Huettel, Song & McCarthy. *Functional Magnetic Resonance Imaging* (3rd ed.)
- Luck. *An Introduction to the Event-Related Potential Technique* (2nd ed.)
- Johansen-Berg & Behrens. *Diffusion MRI* (2nd ed.)
- Eklund, Nichols & Knutsson (2016). Cluster failure. *PNAS*
- Hagmann et al. (2008). Mapping the structural core. *PLoS Biology*
- Poldrack & Mumford (1999). Independence in ROI analysis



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
