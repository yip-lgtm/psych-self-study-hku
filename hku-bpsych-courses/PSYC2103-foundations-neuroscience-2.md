# PSYC2103 — Foundations of Neuroscience 2

/** HKU | BPsych | 6 credits | Neuroscience Stream */
**自學路徑**: BSc → MPhil → PhD / Cognitive Neuroscience / Clinical Neuroscience

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？

### 1. 神經迴路作為信息處理的單位
**專家如何思考**: 認知功能不是單一腦區的產物，而是神經迴路中神經元群體的動態活動模式。迴路的組織原則——興奮/抑制平衡、層次結構、反饋連接——決定了迴路的信息處理特性。

### 2. 神經發育與修剪 — 經驗依賴的成熟
**專家如何思考**: 大腦在發育過程中首先過度生成神經元連接，然後在經驗驅動下進行「修剪」（pruning）。這個「先過度連接後修剪」的策略是發育的默認模式。

### 3. 神經精神疾病的神經迴路失調模型
**專家如何思考**: 很多神經精神疾病（如精神分裂症、抑郁癥）不是單一腦區的「故障」，而是神經迴路層面的功能失調。

### 4. 神經老化的多因素視角
**專家如何思考**: 認知老化涉及多種神經變化：灰質萎縮、白質完整性下降、神經傳導速度降低、神經發生減少。它們對認知功能的影響各不相同。

### 5. 情緒的神經回路基礎
**專家如何思考**: 情緒不是單一腦區的產物，而是涉及杏仁核、前額葉皮層、海馬、下丘腦等多個結構的分布式迴路。情緒調節依賴於前額葉對杏仁核的自上而下控制。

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

### 分歧 1: 單胺假說 vs 迴路失調
- 抑郁是否可以用單胺神經遞質失衡解釋？還是應該從更大的迴路失調來理解？

### 分歧 2: 神經發生 vs 替換
- 成年人大腦是否能生成新的神經元？這個問題對神經退行性疾病的治疗有重要意義。

### 分歧 3: 離子通道 vs 網絡動力學
- 精神分裂症等疾病是離子通道功能異常的結果，還是更大規模的網絡動力學問題？

---

## 問題 3：10 個深度問題
1. 什麼是「興奮/抑制平衡」(E/I balance)？為什麼它的失衡與多種神經精神疾病相關？
2. 什麼是「默認模式網絡」(DMN)？為什麼它在阿茲海默症中表現出連接性降低？
3. 什麼是「神經精神疾病的突觸假說」(synaptic hypothesis)？為什麼這個假說正在挑戰傳統的神經遞質失衡模型？
4. 什麼是「髓鞘可塑性」(myelin plasticity)？為什麼髓鞘化對認知速度如此重要？
5. 什麼是「神經炎症」(neuroinflammation)？它如何影響抑郁癥的病理生理學？
6. 什麼是「神經胃腸軸」(gut-brain axis)？腸道微生物群如何影響大腦功能和行為？
7. 什麼是「神經可塑性的治療靶點」？為什麼 ketamine 的抗抑郁效果與谷氨酸系統和神經可塑性有關？
8. 什麼是「神經老化的血管假說」(vascular hypothesis)？它如何解釋晚年認知下降的性別差異？
9. 什麼是「前額葉皮層」(PFC) 的層次組織？為什麼 PFC 的成熟是認知發展的最後一個階段？
10. 如果你要研究一個新的抗抑郁藥物對神經可塑性的影響，你會使用哪些神經成像和行为測量？

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: 情緒神經回路
```mermaid
flowchart LR
    A["Emotional Circuit<br/>情緒神經回路"]
    A --> B["Amygdala 杏仁核"]
    A --> C["PFC 前額葉皮層"]
    A --> D["Hippocampus 海馬"]
    B --> E["Fear response"]
    C --> F["Top-down regulation"]
    F -.->|"| B
    style B fill:#ffcdd2
    style C fill:#c8e6c9
```

## 📊 Diagram 2: 獎賞回路
```mermaid
flowchart TD
    A["Reward Circuit"]
    A --> B["VTA → NAcc"]
    A --> C["DA burst<br/>多巴胺爆發"]
    C --> D[""Wants"<br/>動機"]
    D --> E[""Likes"<br/>享樂"]
    style B fill:#fce4ec
    style E fill:#c8e6c9
```

## 📊 Diagram 3: 認知老化的神經變化
```mermaid
flowchart TD
    A["Neural Aging"]
    A --> B["↓ Gray matter"]
    A --> C["↓ White matter integrity"]
    A --> D["↓ Neurogenesis"]
    B --> E["Processing speed ↓"]
    C --> E
    D --> F["Memory ↓"]
    style A fill:#fff9c4
```

## 📊 Diagram 4: E/I 平衡
```mermaid
flowchart LR
    A["E/I Balance"]
    A --> B["Glutamate<br/>興奮性"]
    A --> C["GABA<br/>抑制性"]
    B -.->|balance| D["Normal function"]
    C -.->|balance| D
    style D fill:#c8e6c9
```

## 📊 Diagram 5: 抗抑郁藥物的神經可塑性效應
```mermaid
flowchart LR
    A["BDNF Hypothesis"]
    A --> B["↑ BDNF"]
    B --> C["↑ Neurogenesis"]
    C --> D["↑ Synaptic plasticity"]
    D --> E["↓ Depressive symptoms"]
    style E fill:#c8e6c9
```

---

## 總結
1. **神經迴路是認知功能的基本單位**: 迴路動力學決定了信息處理特性
2. **神經發育遵循「過度-修剪」策略**: 經驗依賴的修剪塑造了大腦迴路
3. **神經精神疾病是迴路失調**: 單一神經遞質失衡的解釋已不夠
4. **神經可塑性是治療的靶點**: 理解可塑性機制是開發新治療的基礎
5. **老化是多因素過程**: 沒有單一因素能解釋所有認知老化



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
