# PSYC2102 — Seminar in Cognitive Neuroscience

/** HKU | BPsych | 6 credits | Neuroscience Stream */
**自學路徑**: BSc → MPhil → PhD / Cognitive Neuroscience Research

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？

### 1. 神經影像技術的空間-時間分辨率权衡
**專家如何思考**: fMRI、EEG、MEG、PET、tDCS 各有優缺點。專家知道：沒有完美的神經成像方法——每種都涉及空間分辨率和時間分辨率的权衡。

### 2. 功能特化 vs 分布式加工
**專家如何思考**: 認知功能既涉及專門腦區，也涉及大規模腦網絡。現代認知神經科學從「區域論」轉向「網絡論」。

### 3. 解碼 vs 編碼模型
**專家如何思考**: 神經影像研究有兩種主要方法——編碼模型（如何刺激信息在大腦中被表徵？）和解碼模型（大腦活動模式能否揭示當前認知內容？）。

### 4. 種族代表性問題
**專家如何思考**: 90%+ 的神經影像研究使用西方、富裕、受教育良好、大學年齡的樣本。這個樣本偏差限制了研究發現的普遍性。

### 5. 開放科學與數據共享
**專家如何思考**: 神經影像數據量巨大，分享困難但越來越重要。NeuroVault、OpenNeuro 等數據庫正在改變這個領域的透明度。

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

### 分歧 1: 本地編碼 vs 分布式編碼
- 神經元群體的信息是分佈式存儲還是本地化存儲？

### 分歧 2: 神經影像能否揭示意識的機制？
- 神經成像能否幫助理解意識的神經基礎？或者意識是「困難問題」無法通過科學方法解決？

### 分歧 3: 臨床轉化可行性
- 神經成像研究能否轉化為臨床應用？目前的臨床應用是否過度承諾？

---

## 問題 3：10 個深度問題
1. 什麼是 BOLD 信號？它與神經活動的關係是什麼？為什麼 fMRI 不是直接測量神經活動？
2. 什麼是「神經適配」（neural adaptation）？為什麼重複呈現同一刺激會導致 fMRI 信號降低？
3. 什麼是「靜息態功能連接」（resting-state functional connectivity）？默認模式網絡（DMN）在認知中扮演什麼角色？
4. 什麼是 MVPA（多變量模式分析）？它比單變量分析有什麼優勢？
5. 什麼是「神經商」（neural商數）？它是有效的認知能力測量嗎？
6. 什麼是「神經反饋」（neurofeedback）？它能否改善認知功能或治療心理疾病？
7. 什麼是「跨顱磁刺激」（TMS）？為什麼它被認為是因果關係的測試而非僅僅相關？
8. 什麼是「超掃描」（hyperscanning）？它如何研究社會認知的神經基礎？
9. 什麼是「神經偏見」（neurobias）？為什麼神經影像研究結果容易被過度解釋？
10. 如果你要用神經影像研究「道德判斷」的神經機制，你會使用哪種方法？如何設計實驗？

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: 神經成像方法的光譜
```mermaid
flowchart LR
    A["Neuroimaging Spectrum<br/>神經成像方法"]
    A --> B["fMRI<br/>1-3mm / 1-2s"]
    A --> C["EEG<br/><1ms / poor spatial"]
    A --> D["MEG<br/><1ms / 2-3mm"]
    A --> E["PET<br/>5mm / minutes"]
    style A fill:#fff9c4
```

## 📊 Diagram 2: BOLD 信號生理學
```mermaid
flowchart LR
    A["BOLD Signal"]
    A --> B["Neural firing"]
    B --> C["↑ O₂ consumption"]
    C --> D["↑ Blood flow"]
    D --> E["↓ DeoxyHb"]
    E --> F["↑ MRI signal"]
    style F fill:#c8e6c9
```

## 📊 Diagram 3: 主要腦網絡
```mermaid
flowchart TD
    A["Brain Networks"]
    A --> B["DMN"]
    A --> C["FPN"]
    A --> D["SN"]
    B --> B1["Rest, self-reference"]
    C --> C1["Executive control"]
    D --> D1["Salience detection"]
    style B fill:#e3f2fd
    style C fill:#fff9c4
    style D fill:#c8e6c9
```

## 📊 Diagram 4: 解碼 vs 編碼
```mermaid
flowchart LR
    A["Encoding vs Decoding"]
    A --> B["Encoding models"]
    B --> B1["Stimulus → Brain"]
    A --> C["Decoding models"]
    C --> C1["Brain → Stimulus/content"]
    style B fill:#e3f2fd
    style C fill:#c8e6c9
```

## 📊 Diagram 5: 樣本偏差問題
```mermaid
flowchart TD
    A["WEIRD Bias in Neuroscience"]
    A --> B["Western samples"]
    A --> C["Educated"]
    A --> D["Industrialized"]
    A --> E["Rich"]
    A --> F["Democratic"]
    B --> G["96% of neuroscience"]
    style G fill:#ffcdd2
```

---

## 總結
1. **沒有完美的神經成像方法**: 每種都有分辨率的权衡
2. **從區域論轉向網絡論**: 大腦功能是分布式網絡的動力學
3. **神經影像的臨床轉化仍處早期**: 需要更多基礎研究
4. **開放科學是未來方向**: 數據共享和預註冊正在改變這個領域
5. **跨文化代表性是緊迫問題**: WEIRD 樣本限制了發現的普遍性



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
