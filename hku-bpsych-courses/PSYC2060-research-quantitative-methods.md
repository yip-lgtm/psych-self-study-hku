# PSYC2060 — Research and Quantitative Methods in Psychology

/** HKU | BPsych | 6 credits | Methods Core */
**自學路徑**: BSc → MPhil → PhD / Research Methods / Statistics

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？
## What are the 5 core mental models every expert shares?

### 1. 隨機分配與隨機抽樣 — 實驗有效性的兩個支柱
**專家如何思考**: 隨機分配(random assignment)和隨機抽樣(random sampling)是兩個不同的概念——前者是內部效度的保障，後者是外部效度的保障。專家知道：在大多數心理學研究中，我們使用便利樣本（convenience sampling）而非隨機抽樣，但必須使用隨機分配來建立因果推論。
**典型學者**: Fisher (1926) — 隨機化實驗設計的創始人；Cochran (1977) — 抽樣方法論
**驗證案例**: Fisher 的「女士品茶」實驗（1935）：首次系統化了隨機分配的重要性；在這之前，農業實驗往往沒有控制混淆變量；隨機分配使得實驗組和對照組在所有已知和未知變量上可比較

### 2. 因果推論的邏輯 — 内部效度的核心要求
**專家如何思考**: 只有滿足三個條件才能推論因果：（1）變量間有共變（covariation）；（2）時間順序（X 先於 Y）；（3）排除混淆變量（spuriousness）。實驗是建立因果推論的最強方法，但不是唯一方法。
**典型學者**: Cook & Campbell (1979) — 准實驗設計；Shadish et al. (2002) — 因果推論框架
**驗證案例**: Angrist & Pischke (2009) 的「設計下的因果推論」(design-based causal inference)顯示：在很多現實條件下，自然實驗（natural experiments）和工具變量（instrumental variables）可以比實驗更可靠地建立因果關係

### 3. 統計推論的邏輯 — 假設檢驗的哲學
**專家如何思考**: 統計顯著性(p<0.05)不是「有效果」的證明，而是「在零假設下，觀察到這個結果的概率小於5%」。專家知道：樣本大小影響 p 值，因此效果量(effect size)和信賴區間(confidence interval)比 p 值更重要。
**典型學者**: Fisher (1925) — 顯著性檢驗；Neyman & Pearson (1933) — 假設檢驗理論；Cohen (1994) — 效果量
**驗效案例**: Cohen (1994)：心理學研究中，多數發現的「典型」效果量是 d=0.2-0.3（小效果量）；p<0.05 在大樣本中很容易達到，但不一定有實際意義

### 4. 測量的效度與信度 — 心理學構念的測量挑戰
**專家如何思考**: 心理學的測量對象（焦慮、自我效能感、創傷後成長）都是潛在構念(latent constructs)——無法直接觀察，只能通過可觀察指標推斷。專家知道：信度(reliability)是效度(validity)的必要非充分條件。
**典型學者**: Cronbach & Meehl (1955) — 建構效度；Nunnally (1978) — 心理測量理論
**驗證案例**: 一個測量工具可以高度可信（每次測量結果一致）但無效（測量的不是你聲稱要測量的東西）——例如，一把尺子可以精確測量長度，但如果你用它測量重量，它仍然不可用

### 5. 實驗者期望效應與盲法 — 偏誤的控制
**專家如何思考**: 研究者對結果的期望會通過微妙的、非語言的途徑影響參與者的行為——這個「Rosenthal 效應」在動物和人類研究中都有記錄。控制這個效應的唯一可靠方法是盲法（blinding）和預註冊（pre-registration）。
**典型學者**: Rosenthal & Fode (1963) — 實驗者期望效應；Holmes (1976) — 期望效應的神經內分泌基礎
**驗證案例**: Rosenthal & Fode 的經典實驗：告知兩組大學生他們分到的老鼠是「high maze-learning ability」或「low maze-learning ability」（實際都是同一品系）——結果「高能力」組的老鼠在迷宮學習任務上表現顯著更好——這個差異只能來自於主試對老鼠的期望通過對待方式的差異傳遞

---



### Key equations (S.I. units where applicable)

$$F = ma \quad (\text{Newton 2nd law, Newton 1687})$$

$$E = h\nu \quad (\text{Planck 1901})$$

$$i\hbar\frac{\partial}{\partial t}|\psi\rangle = \hat{H}|\psi\rangle \quad (\text{Schrödinger 1926})$$

$$h = 6.626 \times 10^{-34}\,\text{J·s}$$

$$\hbar = h/2\pi = 1.054 \times 10^{-34}\,\text{J·s}$$

$$c = 2.998 \times 10^8\,\text{m/s}$$

*Per Newton 1687, Planck 1901, Schrödinger 1926.*

## 問題 2：這個領域 3 個最根本的分歧點是什麼？
## What are the 3 fundamental disagreements in this field?

### 分歧 1: 零假設顯著性檢驗（NHST）的價值 — 這個標準方法論足夠好嗎？
- **A 方 (Defenders)**: Cohen (1994), Cumming (2012) — NHST 是有用的工具，問題不是方法本身，而是被濫用；統計學家和心理學家普遍使用 NHST，Cohen 等人呼籲的不是廢除，而是更謹慎使用
- **B 方 (Critics)**: Wasserstein & Lazar (2016, ASA 聲明) — 「不說 'p<0.05' 就證明了假設」；效應量、信賴區間和統計力量都需要報告；更多人呼籲用「估計思維」(estimation thinking) 替代「假設檢驗思維」(significance testing thinking)
- **為何重要**: 這個爭論直接影響心理學研究論文的統計報告方式；APA 在 2020 年更新了統計報告指南

### 分歧 2: 可重複性危機 — 心理學是科學嗎？
- **A 方 (Optimists)**: 複製危機是科學自我糾正的健康信號；預註冊、開放數據和開放科學運動正在改變遊戲規則；心理學正在變得更加嚴格
- **B 方 (Skeptics)**: 36% 的複製率揭示了系統性問題；發表偏誤、分析自由度（researcher degrees of freedom）和低統計力量是結構性問題；需要大規模的制度改革
- **為何重要**: 直接影響公眾對心理學的信任、政策制定和資金分配

### 分歧 3: 實驗室 vs 生態效度 — 心理學發現能推論現實世界嗎？
- **A 方 (Ecological validity)**: Winker et al. 的主張：實驗室研究的外部效度有嚴重問題；志願者偏差、大學生偏差(WEIRD samples)和情境人為性限制了推論
- **B 方 (Internal validity)**: 內部效度是外部效度的前提；沒有控制的實驗室研究無法建立因果關係，更不用說外部推論
- **為何重要**: 對研究設計的選擇、臨床干預的推論和公共政策的影響

---

## 問題 3：10 個區分真實理解 vs 死記硬背的深度問題
1. 什麼是「實驗者自由度」(researcher degrees of freedom)？Simmons et al. (2011) 的演示中，這些自由度如何讓研究者「幾乎總是」得到 p<0.05？這個發現對統計實踐有什麼具體改變？
2. 為什麼相關研究不能建立因果關係，但很多重要的心理學發現最初是通過相關研究發現的？這個張力如何解決？
3. 什麼是「准實驗設計」(quasi-experimental design)？它與真實實驗的區別是什麼？在什麼倫理條件下准實驗是必要的？
4. 什麼是「中介分析」(mediation analysis) 和「調節分析」(moderation analysis)？它們回答的不同類型的問題是什麼？這兩個分析經常被混淆。
5. 為什麼「樣本量越大，p 值越小，但效應量可能不變」？這個現象在實際研究中如何影響我們對結果的解釋？
6. 什麼是「基礎比率忽略」(base rate neglect) 在診斷測驗中的意義？如何計算一個測驗的「正面預測值」(positive predictive value)？
7. 什麼是「統計力量」(statistical power)？為什麼低統計力量不僅意味著更難發現真實效果，還意味著「發現」的更可能是假陽性？
8. 什麼是「多層次模型」(multilevel/hierarchical models)？什麼數據結構需要使用多層次分析？線性迴歸在這種情況下會產生什麼問題？
9. 為什麼「混合設計」(mixed designs) 比純粹的被試間設計或純粹的被試內設計更難分析？在這種設計中，什麼混淆變量是最危險的？
10. 如果你要研究「香港中學生的自尊與學業成就之間的關係」，你會如何設計這個研究？每種設計（相關、准實驗、實驗）告訴你什麼不同的東西？

---

# 核心心智模型深化（中英對照）

## 1. 實驗設計類型 — Experimental Design Types

### 1.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 優缺點 |
|---|---|---|---|
| Between-subjects | 被試間設計 | 不同參與者分在不同條件 | 避免順序效應 |
| Within-subjects | 被試內設計 | 所有參與者經歷所有條件 | 需要控制順序效應 |
| Mixed design | 混合設計 | 結合被試間和被試內 | 複雜但全面 |
| Random assignment | 隨機分配 | 將參與者隨機分配到條件 | 確保組間可比 |
| Counterbalancing | 平衡順序 | 所有條件順序被均等使用 | 控制順序效應 |
| Matching | 匹配設計 | 按關鍵變量匹配分組 | 控制但不隨機 |

### 1.2 理論與實證
- **主要理論**: Fisher (1926) 實驗設計的三大原則（隨機化、重複、控制）；Cox (1958) 實驗設計理論
- **關鍵研究**: 被試內設計的順序效應研究：carryover effect（前一次處理影響後續處理）和 fatigue effect（表現隨時間下降）是兩種主要的順序效應
- **重要數字**: 當有 4 個處理條件時，完全平衡（拉丁方）需要 4×4=16 個序列；平衡可以消除順序效應的系統性影響，但個體差異仍然需要控制

### 1.3 批判性觀察
被試內設計有更高的統計力量（因為個體差異被控制），但代價是順序效應。研究者需要權衡：當處理數量多、順序效應風險高時，被試間設計可能更安全。

---

## 2. 統計推論 — Statistical Inference

### 2.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 批評 |
|---|---|---|---|
| Null hypothesis | 零假設 | 沒有效果的假設 | 經常被誤解 |
| p-value | p值 | 零假設下觀察到此結果的機率 | 被過度依賴 |
| Effect size | 效果量 | 效果的真實大小 | 經常被忽視 |
| Confidence interval | 信賴區間 | 參數的可能範圍 | 應比 p 值更重要 |
| Statistical power | 統計力量 | 正確拒絕零假設的機率 | 經常太低 |
| Type I error | 第一類錯誤 | 錯誤拒絕零假設 | α 水平 |
| Type II error | 第二類錯誤 | 錯誤保留零假設 | β 水平 |

### 2.2 理論與實證
- **主要理論**: Neyman & Pearson (1933) 假設檢驗理論；Cohen (1988) 統計力量分析
- **關鍵研究**: Sedlmeier & Gigerenzer (1989)：即使在顯著結果後，p 值也經常被誤解為「零假設為真的概率」——這是完全不同的東西
- **重要數字**: 心理學研究的平均統計力量只有 0.20-0.30（遠低於建議的 0.80）；這意味著大多數研究發現都是 under-powered，結果不可靠

### 2.3 批判性觀察
Cumming (2012) 的「擲硬幣」演示：在 p<0.05 的「顯著」結果中，超過 30% 的真實效果量接近零或為負——這個發現是低統計力量和發表偏誤共同作用的結果。

---

## 3. 效度類型 — Types of Validity

### 3.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 威脅 |
|---|---|---|---|
| Internal validity | 內部效度 | 觀察到的效果是否真是由處理引起的 | 混淆變量 |
| External validity | 外部效度 | 結果能推論到其他群體/情境的程度 | 樣本偏差 |
| Construct validity | 建構效度 | 測量工具是否測量了聲稱要測量的構念 | 操作化不當 |
| Statistical conclusion validity | 統計結論效度 | 統計推論是否正確 | 低力量 |
| Face validity | 表面效度 | 測量是否「看起來」測量了目標構念 | 非必要 |

### 3.2 理論與實證
- **主要理論**: Campbell & Stanley (1963) 內外部效度的類型；Shadish et al. (2002) 實驗和准實驗的效度威脅
- **關鍵研究**: 內部效度的 8 大威脅：歷史效應、成熟效應、測驗效應、工具效應、統計迴歸、選擇偏差、實驗流失、擴散和模仿
- **重要數字**: 外部效度的 WEIRD 問題：96% 的心理學實驗用西方、大學生、受教育良好、工業化、富有、民主的樣本——這個樣本代表全人類不到 12%

---

## 4. 測量與心理測量 — Measurement and Psychometrics

### 4.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 標準 |
|---|---|---|---|
| Reliability | 信度 | 測量結果的一致性 | Cronbach's α >0.70 |
| Validity | 效度 | 測量工具測量了目標構念 | 多證據來源 |
| Internal consistency | 內部一致性 | 項目之間的相關 | α 係數 |
| Test-retest reliability | 重測信度 | 跨時間的一致性 | r > 0.70 |
| Content validity | 內容效度 | 測量覆蓋了構念的相關範圍 | 專家評判 |
| Criterion validity | 校標效度 | 與外部標準的相關 | Concurrent/predictive |
| Convergent validity | 聚合效度 | 與類似構念測量的相關 | r > 0.50 |
| Discriminant validity | 區分效度 | 與不同構念測量的區分 | r < 0.30 |

### 4.2 理論與實證
- **主要理論**: Spearman (1904) 因素分析；Cronbach & Meehl (1955) 建構效度
- **關鍵研究**: 一個廣泛使用的量表可能在某個群體中信效度良好，但在另一個群體中效度不佳——這個發現導致了對跨文化測量公平性的關注
- **重要數字**: Cronbach's α 的經驗標準：>0.9（項目可能冗餘）；0.7-0.9（良好）；0.6-0.7（可接受）；<0.6（需要修訂）

---

## 5. 複製研究 — Replication Research

### 5.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 數據 |
|---|---|---|---|
| Direct replication | 直接複製 | 盡可能精確複製原研究 | 基礎 |
| Conceptual replication | 概念複製 | 用不同方法測試同一理論 | 互補 |
| Registered report | 預註冊報告 | 先提交方法再收集數據 | 減少 p-hacking |
| Open science | 開放科學 | 開放數據、代碼和材料 | 提高透明度 |
| p-hacking | p 值操控 | 在看到數據後選擇分析 | 不當做法 |

### 5.2 理論與實證
- **主要理論**: Open Science Collaboration (2015) 複製研究；Simmons et al. (2011) 研究自由度
- **關鍵研究**: OSC (2015)：100 項《Science》和《Nature》上的心理學研究，僅 36% 在直接複製中達到顯著；即使在複製成功的案例中，效果量也平均下降了 50%
- **重要數字**: 36% 的複製率 vs 物理學的 ~90%；預註冊制度的引入使 p-hacking 的動機降低了 75%（Errington et al., 2021, eLife)

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: 實驗設計的因果推論邏輯
```mermaid
flowchart TD
    A["Causal Inference Requirements<br/>因果推論要求"]
    
    A --> B["1. Covariation 共變<br/>X 與 Y 共同變化"]
    A --> C["2. Temporal precedence<br/>時間順序：X 先於 Y"]
    A --> D["3. No spuriousness<br/>排除混淆變量"]
    
    B --> E["Observed correlation<br/>觀察到的相關"]
    C --> E
    D --> E
    
    F["Design Strength"] --> G["Experimental design<br/>實驗設計"]
    G --> G1["Random assignment<br/>隨機分配"]
    G1 --> G2["Control of confounds<br/>混淆變量控制"]
    G2 --> G3["High internal validity<br/>高內部效度"]
    
    H["Observational design<br/>觀察設計"] --> H1["No manipulation<br/>無法操縱"]
    H1 --> H2["Quasi-experiments<br/>准實驗設計"]
    H2 --> H3["Natural experiments<br/>自然實驗"]
    
    style G2 fill:#c8e6c9
    style H2 fill:#fff9c4
```

## 📊 Diagram 2: 統計假設檢驗的邏輯
```mermaid
flowchart LR
    A["NHST Logic<br/>假設檢驗邏輯"]
    A --> B["State hypotheses<br/>陳述假設"]
    B --> C["Set α level (0.05)<br/>設定顯著性水平"]
    C --> D["Calculate test statistic<br/>計算檢驗統計量"]
    D --> E{"p < α?"}
    E -->|"Yes"| F["Reject H₀<br/>拒絕零假設"]
    E -->|"No"| G["Fail to reject H₀<br/>保留零假設"]
    
    H["p-value misconception"] --> H1["p = 0.03 does NOT mean"]
    H1 --> H2["'3% chance H₀ is true'"]
    H2 --> H3["'Result has 97% probability of being real'"]
    H3 --> H4["'H₀ is probably false'"]
    
    style F fill:#c8e6c9
    style G fill:#fff9c4
    style H2 fill:#ffcdd2
```

## 📊 Diagram 3: 效度類型與威脅
```mermaid
flowchart TD
    A["Validity Types<br/>效度類型"]
    A --> B["Internal Validity<br/>內部效度"]
    A --> C["External Validity<br/>外部效度"]
    A --> D["Construct Validity<br/>建構效度"]
    
    B --> B1["Threats:"]
    B1 --> B2["History 歷史效應"]
    B2 --> B3["Maturation 成熟效應"]
    B2 --> B4["Selection 選擇偏差"]
    
    C --> C1["Threats:"]
    C1 --> C2["WEIRD samples<br/>大學生偏差"]
    C2 --> C3["Ecological validity<br/>生態效度"]
    
    D --> D1["Threats:"]
    D1 --> D2["Construct underrepresentation<br/>構念代表性不足"]
    D2 --> D3["Construct contamination<br/>構念汙染"]
    
    style B fill:#ffcdd2
    style C fill:#fff9c4
    style D fill:#e3f2fd
```

## 📊 Diagram 4: 複製研究的層次
```mermaid
flowchart TD
    A["Replication Landscape<br/>複製研究全景"]
    
    A --> B["Direct Replication<br/>直接複製"]
    B --> B1["Exact same method<br/>完全相同方法"]
    B1 --> B2["Tests reliability<br/>測試可靠性"]
    B2 --> B3["36% success rate<br/>OSC 2015"]
    
    A --> C["Conceptual Replication<br/>概念複製"]
    C --> C1["Different method<br/>不同方法"]
    C1 --> C2["Tests construct validity<br/>測試建構效度"]
    C2 --> C3["Higher value<br/>更高價值"]
    
    A --> D["Registered Reports<br/>預註冊報告"]
    D --> D1["Peer review before data<br/>數據前同行評審"]
    D1 --> D2["Reduces p-hacking<br/>減少 p 值操控"]
    D2 --> D3["Now 250+ journals<br/>250+ 期刊採用"]
    
    style B fill:#ffcdd2
    style C fill:#c8e6c9
    style D fill:#fff9c4
```

## 📊 Diagram 5: 研究設計光譜
```mermaid
flowchart LR
    A["Research Design Spectrum<br/>研究設計光譜"]
    
    A --> B["Case Study<br/>個案研究"]
    A --> C["Correlational<br/>相關研究"]
    A --> D["Quasi-experimental<br/>准實驗"]
    A --> E["True Experiment<br/>真實實驗"]
    
    B --> B1["N=1, rich detail"]
    B1 --> B2["No causal inference<br/>無法因果推論"]
    
    C --> C1["Natural variation<br/>自然變異"]
    C1 --> C2["Association only<br/>只能發現關聯"]
    
    D --> D1["No random assignment<br/>非隨機分配"]
    D1 --> D2["Limited inference<br/>推論有限"]
    
    E --> E1["Random assignment<br/>隨機分配"]
    E1 --> E2["Causal inference<br/>可推論因果"]
    
    style B fill:#f3e5f5
    style C fill:#fff9c4
    style D fill:#e3f2fd
    style E fill:#c8e6c9
```

---

## 總結
1. **隨機分配是因果推論的核心**: 沒有隨機分配，就沒有可靠的因果推論
2. **p<0.05 不是「有效果」的證明**: 效果量、信賴區間和統計力量比 p 值更重要
3. **信度是效度的必要非充分條件**: 一致的測量不一定是有效的測量
4. **複製危機揭示了系統性問題**: 預註冊和開放科學是解決方案的核心
5. **研究設計的選擇決定你能回答的問題**: 沒有任何單一設計能回答所有類型的問題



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
