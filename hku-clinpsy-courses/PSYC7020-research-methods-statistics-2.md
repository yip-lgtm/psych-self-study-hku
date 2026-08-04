# PSYC7020 — Research Methods and Statistics II

/** HKU | MSocSc ClinPsy | Year 1 | 6 credits | Core Course | Instructor: Statistics Faculty */

/**自學路徑**: BSc → MSocSc ClinPsy → Advanced Stats → Dissertation → Researcher-Practitioner

---

## 問題 1：5 個核心心智模型

### 1. 因果推論的嚴格標準 (Rigorous Causal Inference)
**專家如何思考**: 因果推論需要時間優先、關聯、排除替代解釋三要素。專家不濫用「因果」語言，承認邊界條件。

**典型學者**: Hill (1965); Rubin (1974); Pearl (2009)

**驗證案例**: Bradford Hill 準則仍是觀察研究因果推論的標準框架

---

### 2. 測量等值與跨文化心理學 (Measurement Equivalence)
**專家如何思考**: 測量在不同文化、語言、群體間使用前必須檢驗測量等值性。否則比較是無意義的。

**典型學者**: Vandenberg & Lance (2000); Cheung & Rensvold (2002)

**驗證案例**: 跨文化研究中，等值性不足導致虛假文化差異結論 (Chen, 2008)

---

### 3. 調解與調節的過程分析 (Mediation-Moderation Analysis)
**專家如何思考**: 調解變項回答「如何」的問題；調節變項回答「對誰/何時」的問題。兩者不同但同樣重要。

**典型學者**: Hayes (2018) — PROCESS macro; Baron & Kenny (1986); Preacher & Hayes (2008)

**驗證案例**: 調解分析的Bootstrap CI 取代傳統 Sobel 檢定

---

### 4. 潛在變項與因素分析 (Latent Variables and Factor Analysis)
**專家如何思考**: 觀察變項是潛在建構的指標；因素分析幫我們確認這個對應關係是否成立。

**典型學者**: Kline (2016) — SEM; Fabrigar & Wegener (2012) — EFA; Brown (2015) — CFA

**驗證案例**: CFA 是結構效度驗證的金標準

---

### 5. 質性研究的嚴格標準 (Qualitative Rigor)
**專家如何思考**: 質性研究同樣需要嚴格的品質標準——可信度、可轉移性、可靠性、可確認性。

**典型學者**: Lincoln & Guba (1985); Tracy (2010) — BigQual; Braun & Clarke (2006) — Thematic Analysis

**驗證案例**: COREQ (Tong et al., 2007) 是質性研究報告標準；質性研究的報告品質普遍低於量化研究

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

### A. RCT 金標準 vs 観察研究
**立場 A**: RCT 是因果推論的金標準，沒有隨機化就無法推論因果。

**立場 B**: RCT 的外部效度嚴重受限，観察研究+統計控制也有重要價值。

---

### B. 頻率統計 vs 貝氏統計
**立場 A (頻率論)**: 當前多數研究使用，軟件成熟，結果解讀直觀。

**立場 B (貝氏)**: 提供完整後驗分佈、處理小樣本、整合先驗知識。

---

### C. 質性 vs 量化研究的認識論地位
**立場 A (量化論)**: 量化研究是心理學的科學基礎。

**立場 B (質性論)**: 質性研究回答量化無法回答的意義和經驗問題。

---

## 問題 3：10 個深度問題

1. 一個調解分析顯示總效果 c 路徑顯著，但 a×b 不顯著。這個結果如何解讀？
2. 在香港和新加坡華人樣本中設計一個跨文化研究，考慮測量等值性。
3. 描述如何使用傾向分數匹配 (propensity score matching) 控制選擇偏差。
4. 一個複因子 ANOVA 有顯著交互作用。描述你如何進行簡單效應分析並視覺化結果。
5. 在香港華人大學生樣本中設計一個混合方法研究，研究「心理健康」。
6. 比較 EFA 和 CFA 的目的、步驟和應用場景。
7. 一個結構方程模型 (SEM) 報告 CFI = 0.92, RMSEA = 0.08。這個模型擬合可以接受嗎？
8. 什麼是「多層次數據」(nested data)？為什麼普通迴歸不適合？
9. 描述如何使用主題分析 (thematic analysis) 處理訪談數據。
10. 一個研究報告中介分析的效應量是 0.15 (95% CI[0.03, 0.27]。這個結果的臨床意涵是什麼？

---

# 核心心智模型深化（中英對照）

## 1. 多元迴歸與交互作用

### 1.1 階層迴歸
理論驅動的變項加入層次。
每步 R² change 的顯著性檢定。
ΔR² 的效應量解讀。

### 1.2 調節分析
交互作用: 簡單斜率檢定。
連續 vs 類別調節。
視覺化: 簡單斜率圖。

### 1.3 調解分析
Baron & Kenny 步驟: 逐漸被 Bootstrap 方法取代。
Indirect effect: a×b 路徑。
Bootstrap CI: 5000 次重抽樣。

### 1.4 條件過程分析
Hayes PROCESS macro: 結合調解和調節。
Conditional effect plots: 不同調節水平下的效果。

### 1.5 迴歸診斷
Multicollinearity: VIF > 10 為問題。
Nonlinearity: 殘差圖。
Influential cases: Cook's D, Mahalanobis distance。

---

## 2. 因素分析

### 2.1 EFA 探索性因素分析
目的: 識別潛在因素結構。
樣本量: KMO 和 Bartlett 檢定。
因素數量決定: 崩石圖、平行分析、Eigenvalue > 1。

### 2.2 CFA 驗證性因素分析
目的: 驗證理論因素結構。
Model fit: CFI, TLI, RMSEA, SRMR。
因素負荷: > 0.5 為理想。

### 2.3 因素旋轉
Orthogonal (Varimax): 因素不相關。
Oblique (Promax): 因素允許相關。
選擇依據理論和實證考慮。

### 2.4 信度分析
Cronbach's α: 內部一致性。
McDonald's ω: 更準確的信度估計。
Item-total correlation: 刪除不良題目。

### 2.5 二階因素
高階因素: 因素的因素。
Bifactor 模型: 總因素 + 組因素。

---

## 3. 結構方程模型 (SEM)

### 3.1 路徑分析
路徑圖: 箭頭表示理論假設。
間接效果: 路徑乘積之和。
顯變量 vs 潛變量 SEM。

### 3.2 測量模型
測量模型: 觀察變項與潛變項的關係。
結構模型: 潛變項之間的關係。

### 3.3 模型擬合指數
CFI, TLI: > 0.95 理想。
RMSEA: < 0.06 理想。
SRMR: < 0.08 理想。
χ²: 受樣本量影響，報告並解讀。

### 3.4 模型修正
Modification indices: 建議的參數釋放。
理論合理性: 不要只看統計建議。
避免過度擬合。

### 3.5 多組 SEM
測量不變性: Configural → Metric → Scalar。
路徑係數比較: Wald 檢定。

---

## 4. 多層次模型

### 4.1 嵌套數據問題
ICC (組內相關): > 0.05 建議 MLM。
無視嵌套會導致第一類錯誤膨脹。

### 4.2 MLM 公式
隨機截距: 組均值差異。
隨機斜率: 組內迴歸係數差異。
Level-1 和 Level-2 預測變項。

### 4.3 軟件
R (lme4, nlme): 隨機效應。
SPSS MIXED: 簡單界面。
Mplus: 潛變量 MLM。

### 4.4 效應量報告
變異解釋: Pseudo-R²。
交叉層次效應: 跨層次交互。

### 4.5 設計考慮
叢集隨機化: 設計效應 Deff。
ICC 和設計效應的關係。

---

## 5. 質性研究方法

### 5.1 主題分析 (Thematic Analysis)
Braun & Clarke 六步驟。
識別主題: 收斂性和差異性並重。
主題地圖: 層次結構。
編碼過程: 收斂主題。

### 5.2 詮釋現像學分析 (IPA)
Idiographic: 深度理解個人經驗。
Double hermeneutics: 參與者赋义研究者赋義。
Three levels: 描述、呈現、抽象。

### 5.3 紮根理論 (Grounded Theory)
開放編碼 → 軸心編碼 → 選擇編碼。
理論抽樣: 資訊最大化的樣本選擇。
理論敏感性: 研究者的先入之見。

### 5.4 質性品質標準
Lincoln & Guba 四標準: Credibility, Transferability, Dependability, Confirmability。
Tracy 八項標準: 專題重要性、嚴格性、真誠、顯著性、道德、共鳴、表現豐富、貢獻。

### 5.5 混合方法
Convergent: 量化+質性同時收集。
Sequential explanatory: 量化 → 質性解釋。
Sequential exploratory: 質性 → 量化驗證。

---

## 深度自測問題詳解

**Q1: 調解分析結果解讀**
c 路徑顯著但 a×b 不顯著: 可能是因為 a 或 b 其中一條路徑不穩定，或樣本量不足。建議 Bootstrap CI 評估間接效果——如果 CI 包括零，結論是「間接效果不確定」。實際上，Bootstrap 結果才靠。

**Q2: 香港華人跨文化測量等值**
第一步: 使用香港華人樣本驗證西方測量工具的因素結構 (configural invariance)。
第二步: 檢定因素負荷相等 (metric invariance)。
第三步: 檢定截距相等 (scalar invariance) → 才能比較均值。
第四步: 如果需要均值比較，scalar 是最低要求。

**Q3: 傾向分數匹配**
計算每個個案的傾向分數: 根據混淆變項 X 估計進入處理的概率。
匹配: 傾向分數相近的個案配對。
分析: 配對後數據進行標準分析。
診斷: 匹配質量評估 (SMD < 0.1 為良好匹配)。

---

## 5 個 Mermaid 圖解

### 圖 1: 調解模型概念圖
```mermaid
flowchart LR
    A[X 自變項] -->|"a 路徑| B[M 中介變項]
    B -->|"b 路徑| C[Y 結果]
    A -->|"c' 直接效果| C
    A -->|"c 總效果| C
    A -.->|"a×b 間接效果"| D[效應量估計]
    B -.-> D
```

### 圖 2: 測量等值性層次
```mermaid
flowchart TD
    A[Configural<br/>相同因素結構] --> B[Metric<br/>相等負荷]
    B --> C[Scalar<br/>相等截距]
    C --> D[Strict<br/>相等殘差]
    
    B -->|"可比較路徑| E[均值比較]
    C --> E
    E -->|"解讀差異| F[結論]
```

### 圖 3: 質性研究品質標準
```mermaid
flowchart LR
    A[Credibility<br/>可信度] --> B[三角驗證<br/>成員檢核]
    A --> C[Transferability<br/>可轉移性]
    A --> D[Dependability<br/>可靠性]
    A --> E[Confirmability<br/>可確認性]
    
    D --> F[審計追蹤]
    E --> G[反身性日誌]
    C --> H[豐富描述]
```

### 圖 4: MLM 數據結構
```mermaid
flowchart TD
    subgraph Level 2 組
        A1[組均值]
        A2[組變異]
    end
    
    subgraph Level 1 個體
        B1[個體分數]
        B2[Within組變異]
    end
    
    A1 --> B1
    A2 --> B1
    
    subgraph 隨機效應
        A2 --> C1[隨機截距]
        A2 --> C2[隨機斜率]
    end
```

### 圖 5: 研究誠信光譜
```mermaid
flowchart LR
    A[無預註冊] --> B[預註冊]
    B --> C[預註冊+開放數據]
    C --> D[完全開放科學]
    
    A -.->|"低誠信| A1
    B -.->|"中等誠信| B1
    C -.->|"高誠信| C1
    D -.->|"最高誠信| D1
```

---

## 總結

PSYC7020 Research Methods and Statistics II 打開了高級統計的視角——讓你從簡單均值比較到複雜的因果推論和質性探索。核心心智模型：

1. **因果推論嚴格性** — 因果語言要謙遜，邊界條件要承認
2. **等值性** — 比較需要等值前提
3. **調解-調節過程** — 機制和邊界條件的區分
4. **潛在變項** — 觀測背後的理論建構
5. **質性嚴格性** — 質性研究同樣需要標準

**終極問題**: 你的 dissertation 設計適合用什麼統計方法？這個選擇如何服務你的研究問題？

**關鍵參考文獻**:
- Hayes, A.F. (2018). Introduction to Mediation, Moderation, and Conditional Process Analysis
- Kline, R.B. (2016). Principles and Practice of SEM (4th ed.)
- Brown, T.A. (2015). Confirmatory Factor Analysis
- Lincoln & Guba (1985). Naturalistic Inquiry
- Braun & Clarke (2006). Thematic analysis. Qualitative Research in Psychology
- Tracy, S.J. (2010). Qualitative quality. Qualitative Inquiry
- Pearl, J. (2009). Causality (2nd ed.)
- Hill, A.B. (1965). The environment and disease. Proceedings of the Royal Society of Medicine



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
