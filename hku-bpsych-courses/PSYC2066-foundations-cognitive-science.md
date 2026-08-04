# PSYC2066 — Foundations of Cognitive Science

/** HKU | BPsych | 6 credits | Cognitive Science Stream */
**自學路徑**: BSc → MPhil → PhD / Cognitive Science / AI

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？
## What are the 5 core mental models every expert shares?

### 1. 計算主義 — 心智作為計算系統
**專家如何思考**: 認知科學的核心假設是：認知是計算——心智處理符號（symbols），執行操作（operations），產生輸出。這個比喻（心智如計算機）並非完美，但是組織認知研究的最有成效的框架之一。
**典型學者**: Newell & Simon (1972) — 物理符號系統假說；Chomsky (1965) — 語法作為計算
**驗效案例**: 國際象棋的計算機程序（Deep Blue, 1997）擊敗了世界冠軍卡斯帕羅夫——這是符號計算方法解決認知任務的里程碑

### 2. 連接主義 — 分佈式表徵
**專家如何思考**: 認知不是基於離散符號的操縱，而是基於神經網絡中激活模式的分佈式表徵。概念不是單一「節點」存儲的，而是分佈在整個網絡中。
**典型學者**: Rumelhart & McClelland (1986) — 平行分佈加工(PDP)；Elman et al. (1996) — RNN 用於序列加工
**驗效案例**: Rumelhart & McClelland 的動詞過去式網絡：網絡通過學習形成了分佈式表徵，而不是離散的「規則節點」——這模擬了兒童過度規則化（如 "goed"）的現象

### 3. 雙歷程理論 — 快速/慢速認知
**專家如何思考**: 人類認知有兩個不同系統：系統1（快速、自動化、直覺）和系統2（慢速、審慎、邏輯）。Kahneman 的框架是連接主義和計算主義的補充。
**典型學者**: Kahneman (2011) — 《思考，快與慢》；Evans & Stanovich (2013) — 雙歷程理論
**驗效案例**: Cognitive Reflection Test (CRT)：三道需要抑制直覺錯誤答案的數學題，只有 ~17% 的大學生全部答對——這揭示了系統2 的懶惰性

### 4. 模組論 — 認知功能的結構化
**專家如何思考**: 認知功能在某种程度上是模組化的——某些認知子系統（如語言）有專門的認知資源，不能被其他過程完全利用。這個觀點與連接主義的「分佈式」觀點形成張力。
**典型學者**: Fodor (1983) — 心智的模組性；Chomsky (1980) — 語法是模組的

### 5. 具身認知 — 認知不能脫離身體
**專家如何思考**: 認知不是發生在「頭腦中」的抽象計算——它深深依賴於身體結構、感覺運動經驗和環境交互。這個「具身」(embodied) 轉向是認知科學的重要發展。
**典型學者**: Lakoff & Johnson (1999) — 具身心智；Clark (1997) — 自然認知系統
**驗效案例**: Glenberg et al. 的「語言理解需要情境模擬」研究：當句子描述的動作與閱讀器的實際身體姿勢衝突時，理解速度顯著降低——證明語言理解是具身的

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

### 分歧 1: 計算主義 vs 連接主義 — 認知是符號還是分佈式激活？
- 連接主義認為認知是分佈式激活模式，沒有離散的符號表徵；計算主義認為認知需要離散的符號操作。

### 分歧 2: 具身 vs 離身 — 認知是否需要身體？
- 具身認知認為認知離不開身體結構；離身認知認為認知可以在純計算層面理解。

### 分歧 3: 強人工智能 vs 弱人工智能 — 計算機能有真正的認知嗎？
- 強 AI 認為計算機可以有真正的認知和意識；弱 AI 認為計算機只是人類認知的工具。

---

## 問題 3：10 個深度問題
1. 什麼是「中文房間論證」（Chinese Room Argument）？它對計算主義人工智能的反駁是否有效？
2. 什麼是 Marr 的三層分析（computational, algorithmic, implementational）？為什麼這個區分對認知科學研究如此重要？
3. 什麼是「認知架構」（cognitive architecture）？ACT-R 和 SOAR 是如何實現這個概念的？
4. 什麼是「平行分佈加工」（PDP）的局限性？為什麼它難以解釋層次結構和組合性？
5. 什麼是「馬爾的視覺」（Marr's vision）框架？為什麼它仍然是計算視覺的基礎？
6. 什麼是「湧現」（emergence）？認知是否可以被理解為低層次過程的湧現特性？
7. 什麼是「認知與語言的橋樑」？Broca's area 和 Wernicke's area 在語言處理之外還有什麼認知功能？
8. 什麼是「工作記憶」和「情景記憶」的神經基礎？它們與計算模型中的相應概念如何對應？
9. 什麼是「深度學習」（Deep Learning）vs 傳統符號 AI？深度學習的局限性是什麼？
10. 如果你要設計一個「認知架構」來模擬人類的類比推理（analogical reasoning），你會包含哪些模組？

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: 認知科學的學科地圖
```mermaid
flowchart TD
    A["Cognitive Science<br/>認知科學"]
    A --> B["Cognitive Psychology<br/>認知心理學"]
    A --> C["Neuroscience<br/>神經科學"]
    A --> D["AI / Computer Science<br/>人工智能"]
    A --> E["Linguistics<br/>語言學"]
    A --> F["Philosophy of Mind<br/>心靈哲學"]
    A --> G["Anthropology<br/>人類學"]
    B --> H["Shared: Computation<br/>共同點：計算"]
    C --> H
    D --> H
    style A fill:#fff9c4
    style H fill:#c8e6c9
```

## 📊 Diagram 2: Marr 的三層分析
```mermaid
flowchart LR
    A["Marr's Levels<br/>Marr 三層分析"]
    A --> B["Computational Level<br/>計算層次"]
    B --> B1["What problem is solved?<br/>解決什麼問題？"]
    B1 --> B2["Goal: perception, language"]
    
    A --> C["Algorithmic Level<br/>算法層次"]
    C --> C1["How is it solved?<br/>如何解決？"]
    C1 --> C2["Symbol manipulation"]
    
    A --> D["Implementation Level<br/>實現層次"]
    D --> D1["What substrate?<br/>什麼基底？"]
    D1 --> D2["Neural networks"]
    
    style B fill:#e3f2fd
    style C fill:#fff9c4
    style D fill:#c8e6c9
```

## 📊 Diagram 3: 連接主義網絡
```mermaid
flowchart LR
    A["Connectionist Network<br/>連接主義網絡"]
    A --> B["Input Layer"]
    B --> C["Hidden Layer(s)"]
    C --> D["Output Layer"]
    B -.->|"Weights<br/>權重"| C
    C -.->|"Weights<br/>權重"| D
    style C fill:#fff9c4
    style B fill:#e3f2fd
    style D fill:#c8e6c9
```

## 📊 Diagram 4: 中文房間論證
```mermaid
flowchart TD
    A["Chinese Room Argument<br/>中文房間論證"]
    A --> B["Room contains rules<br/>房間包含規則"]
    A --> C["Human inside<br/>房間內的人"]
    B --> D["Receives Chinese input<br/>接收中文輸入"]
    C --> E["Follows rules mechanically<br/>機械地遵循規則"]
    E --> F["Produces Chinese output<br/>產生中文輸出"]
    D --> F
    G["Claim: No understanding<br/>結論：沒有理解"]
    G --> G1["Following rules ≠ understanding<br/>遵循規則 ≠ 理解"]
    style G fill:#ffcdd2
```

## 📊 Diagram 5: 雙歷程認知模型
```mermaid
flowchart LR
    A["Dual Process Theory<br/>雙歷程理論"]
    A --> B["System 1 系統1"]
    A --> C["System 2 系統2"]
    B --> B1["Fast 快速"]
    B1 --> B2["Automatic 自動化"]
    B2 --> B3["Heuristic 啟發式"]
    C --> C1["Slow 慢速"]
    C1 --> C2["Controlled 受控"]
    C2 --> C3["Analytic 分析性"]
    style B fill:#ffcdd2
    style C fill:#c8e6c9
```

---

## 總結
1. **認知科學是跨學科的**: 沒有任何單一學科能完整解釋心智
2. **計算主義是組織框架**: 心智作為計算機的比喻是有成效但有限的
3. **具身轉向改變了研究方向**: 認知不能脫離身體和環境
4. **湧現是認知系統的關鍵特性**: 整體大於部分之和
5. **人工智能是認知科學的實驗台**: 認知理論必須能夠在計算系統中實現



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
