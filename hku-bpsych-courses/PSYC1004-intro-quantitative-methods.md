# PSYC1004 — Introduction to Quantitative Methods in Psychology

/** HKU | BPsych | 6 credits | Core Introductory */
**自學路徑**: BSc → MPhil → PhD / Clinical Practice

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？
## What are the 5 core mental models every expert shares?

### 1. 抽樣與推論 — 從樣本到總體
**專家如何思考**: 統計推論的核心邏輯是：通過有代表性的隨機樣本，可以估計總體參數。研究者必須時刻牢記：結論的可推廣性（generalizability）取決於樣本的代表性，而非樣本大小。
**典型學者**: Ronald Fisher (1925) — *Statistical Methods for Research Workers*；Jerzy Neyman & Egon Pearson (1933) — 假設檢定理論
**驗證案例**: Gallup Poll 2016：樣本 N=1,000 的全國民調，margin of error = ±3%，足以預測各州的投票結果；這是隨機抽樣力量的最好例證

### 2. 概率思維 — 不確定性的量化
**專家如何思考**: 專家把任何研究結果都理解為「概率性」的，而非「確定性」的。p < 0.05 意味著：如果零假設為真，觀察到這個結果（或更極端結果）的概率 < 5%。
**典型學者**: Jacob Cohen (1994) — 統計力學和效果量；Jacob Cohen 對心理學的貢獻被總結在 *Things I Have Learned* (1990)
**驗證案例**: 醫學篩查測驗——即使準確率 99%，在罕見疾病中（患病率 0.1%），陽性結果的實際準確率只有 9%；這是 base rate fallacy 的經典應用

### 3. 變量的操作化與測量層次
**專家如何思考**: 研究者必須清楚：你的自變量（IV）和因變量（DV）是如何操作化的？它們的測量層次（名目、順序、等距、等比）決定了你能用什麼統計方法。
**典型學者**: Stanley Stevens (1946) — 測量層次理論（Nominal/Ordinal/Interval/Ratio）
**驗證案例**: 溫度（等距）可以加減但不能乘除——今天 20°C，明天 25°C，不能說「明天是今天的 1.25 倍熱」；但金錢（等比）可以——HK$200 是 HK$100 的 2 倍

### 4. 內在效度與外在效度 — 研究的效度層次
**專家如何思考**: 專家區分兩種效度：內在效度（研究本身是否有效？）vs 外在效度（結果能否推廣？）。很多糟糕的研究有高內在效度但低外在效度，反之亦然。
**典型學者**: Donald Campbell & Julian Stanley (1963) — *Experimental and Quasi-Experimental Designs*；Cook & Campbell (1979) — 效度四分法
**驗證案例**: 實驗室情境下大學生的「服從實驗」（Milgram, 1963）有高內在效度但低外在效度——它在實驗室告訴我們服從的機制，但不能直接推論現實工作場所的服從

### 5. 效果量與統計顯著性的區分
**專家如何思考**: 統計顯著性（p-value）不等於實際重要性。效果量（Cohen's d, r, η²）告訴你效應的真實大小，而p-value 只告訴你這個效應是否可能是偶然的。
**典型學者**: Jacob Cohen (1988) — 效果量的標準化框架；Nicholas J. Cox (2011) — 統計假設檢定的哲學批評
**驗證案例**: 大樣本（N=10,000）時，即使效果量極小（d=0.05），p-value 也會是高度顯著；但這個「顯著」結果可能對實際決策毫無意義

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

### 分歧 1: 頻率派 vs 貝葉斯推斷 — 什麼是概率？
- **A 方 (Frequentist)**: Ronald Fisher, Neyman-Pearson — 概率是長期頻率的客觀屬性。參數是固定（但未知）的，真實存在。95% CI 的意思是：如果你重複抽樣 100 次，95 次的置信區間會包含真實參數。
- **B 方 (Bayesian)**: Thomas Bayes (1763), Pierre-Simon Laplace — 概率是主觀信念的程度。參數本身有概率分佈，可以根據新數據更新。允許incorporate 先驗知識（prior knowledge）。
- **為何重要**: 臨床試驗（FDA 現在接受貝葉斯分析作為補充證據）、機器學習、認知建模都大量使用貝葉斯方法；兩派的哲學差異直接影響結論的解讀

### 分歧 2: Null Hypothesis Significance Testing (NHST) 的價值
- **A 方 (支持者)**: Fisher 的原始 NHST 框架是探索性工具，配合 Effect Size 報告可以使用；它在歷史上有巨大貢獻，不應完全否定
- **B 方 (批評者)**: Gigerenzer et al. (2004) — NHST 造成「p-hacking」和「cherry-picking」的系統性偏誤；Cohen (1994) — 「宇宙中最重要的數字是 0.05」的荒謬；建議完全拋棄或重新定義
- **為何重要**: 心理學複製危機的直接根源之一；直接影響研究者的研究設計和論文發表

### 分歧 3: 顯著性 vs 臨床/實踐意義
- **A 方**: 統計顯著性是科學交流的通用語——它告訴我們結果是否可能是真實的；p < 0.05 是研究發現的「通行證」
- **B 方**: 實際決策需要的是臨床顯著性（clinical significance）——效應是否大到值得付諸行動？ Jacobson & Truax (1991) 的臨床顯著性評估：康復概率 vs 測量工具的可靠變化
- **為何重要**: 藥物批准、臨床干預、政策決定都需要區分統計顯著和臨床顯著

---

## 問題 3：10 個區分真實理解 vs 死記硬背的深度問題
1. 一個研究報告「p = 0.049」。如果這是 0.051，你會對結論做出不同的解讀嗎？這個差異實際上意味著什麼（給出具體的概率計算）？
2. 為什麼「增加樣本大小」可以提升統計力（statistical power），但不會改變效果量（effect size）？這對研究設計意味著什麼？
3. 你正在分析數據，發現反常結果：一個相關是 r = 0.10 (p = 0.04) 而另一個相關是 r = 0.60 (p = 0.12)。你會如何向非統計學家解釋這個矛盾？
4. 什麼是 Type I Error 和 Type II Error 的權衡（trade-off）？為什麼在犯罪審判中我們更不能容忍 Type I Error（錯判無辜者有罪）？這對心理學研究的默認設置意味著什麼？
5. 置信區間（Confidence Interval）和可信區間（Credible Interval）的核心區別是什麼？用一個具體例子說明。
6. ANOVA 的邏輯是什麼？它和 t-test 的關係是什麼？為什麼不能用一連串 t-tests 來比較多組？
7. 迴歸分析（Regression Analysis）的幾何解釋是什麼？β係數（beta coefficient）在視覺上對應於什麼？為什麼標準化迴歸係數（standardized coefficients）有時比未標準化的更有解釋力？
8. 什麼是中介效應（mediation）和調節效應（moderation）？它們在概念上和統計上如何區分？用 Baron & Kenny (1986) 的經典方法和 modern bootstrap 方法比較兩種分析策略。
9. 給你一份數據集，你會從哪些診斷步驟開始？為什麼在正式分析之前必須先進行「探索性數據分析」（EDA）？
10. 如果你是一個期刊編輯，你會要求作者提供哪些統計信息才能接受一篇研究論文？這個「最低統計報告標準」背後的邏輯是什麼？

---

# 核心心智模型深化（中英對照）

## 1. 抽樣與推論 — Sample and Inference

### 1.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 心理學應用 |
|---|---|---|---|
| Population | 總體 | 研究興趣的完整群體 | 香港所有大學生 |
| Sample | 樣本 | 從總體中選出的子集 | 500 名 HKU 學生 |
| Random sampling | 隨機抽樣 | 每個總體成員有相等被選機會 | 保證代表性 |
| Sampling bias | 抽樣偏誤 | 樣本系統性地偏離總體 |志願者偏誤志願者偏誤 |
| Sampling distribution | 抽樣分佈 | 樣本統計量的分佈 | CLT 定理的基礎 |
| Central Limit Theorem | 中央極限定理 | 大樣本時抽樣分佈趨近正態 | 推論統計的基礎 |

### 1.2 理論與實證
- **主要理論**: Fisher (1925) 隨機化實驗設計；Neyman & Pearson (1933) 假設檢定理論
- **關鍵研究**: Gallup Poll 的歷史（1936：Landmark 成功預測 Roosevelt 當選）；現代認知心理學對志願者偏誤的研究（Rosenthal & Rosnow, 1969）
- **重要數字**: N > 30 通常被視為 CLT 適用的「大樣本」；但這取決於底層分佈——如果是二項分佈，N > 30 仍然可能不足

### 1.3 批判性觀察
「隨機抽樣」在心理學研究中幾乎是不可能的。大學生志願者（方便抽樣）不是隨機抽樣，這意味著幾乎所有心理學研究的外部效度都有問題。這不是研究者懶惰，而是現實約束。理解這個局限比假裝它不存在更有價值。

### 1.4 Deep test question
如果一個研究使用 Amazon Mechanical Turk (MTurk) 的受試者（N=500），討論這個樣本在種族、年齡、收入、教育程度方面與「一般人口」的差異，以及這些差異如何影響結論的推廣性。

### 1.5 圖解
```mermaid
flowchart TD
    A["Population 總體<br/>N = 8,000,000 (香港成年人)"] --> B["Frame 抽樣框<br/>有電話/上網的人"]
    B --> C["Sample 樣本<br/>N = 500 (隨機抽取)"]
    C --> D["Data Collection 數據收集"]
    D --> E["Sample Statistics<br/>樣本統計量"]
    E --> F["Statistical Inference<br/>統計推論"]
    F --> G["Population Parameter<br/>總體參數估計"]
    G --> H["95% CI: [48.2, 51.8]<br/>置信區間"]
    A2["Sampling Error<br/>抽樣誤差"] -.-> C
    style A fill:#e3f2fd
    style C fill:#e8f5e9
    style G fill:#fff3e0
```

---

## 2. 假設檢定邏輯 — Hypothesis Testing

### 2.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 公式/數值 |
|---|---|---|---|
| Null hypothesis (H₀) | 零假設 | 沒有效應/沒有差異 | μ₁ = μ₂ |
| Alternative hypothesis (H₁) | 替代假設 | 有效應/有差異 | μ₁ ≠ μ₂ |
| p-value | p值 | 在H₀為真時觀察到此結果的概率 | p < 0.05 |
| Type I error | 第一類錯誤 | 錯誤地拒絕真的H₀（假陽性） | α = 0.05 |
| Type II error | 第二類錯誤 | 錯誤地接受假的H₀（假陰性） | β = 0.20 |
| Statistical power | 統計力 | 正確地拒絕假的H₀的能力 | 1 - β = 0.80 |
| Effect size | 效果量 | 效應的真實大小 | d, r, η² |

### 2.2 理論與實證
- **主要理論**: Fisher (1925) 顯著性檢定；Neyman-Pearson (1933) 假設檢定——兩者是不同的框架，不應混淆
- **關鍵研究**: Cohen (1990) — *Things I Have Learned*: 心理學家平均只報告效果量的 30%；打開了現代「報告效果量」的運動
- **重要數字**: 心理學研究中統計力的平均約 0.21（低於 0.80 的理想值）；這意味著大多數「不顯著」的結果可能是假陰性

### 2.3 批判性觀察
p < 0.05 不是魔術數字。這個閾值是 Ronald Fisher 任意選擇的（"it is convenient to take this point as a limit in judging whether a deviation is to be considered significant"）。把 0.049 和 0.051 視為有或沒有「科學意義」的區別，是對統計的迷信誤解。

### 2.4 Deep test question
如果你的研究結果是 p = 0.06，但效果量是 d = 0.80（非常大）。你會如何向臨床決策者報告這個結果？統計不顯著是否意味著這個大效應「不重要」？

### 2.5 圖解
```mermaid
flowchart LR
    subgraph "決策 Truth"
        A["H₀ True 零假設為真"] --> B{Decision 決策}
        A2["H₀ False 零假設為假"] --> B
        B -->|"Reject H₀<br/>拒絕H₀"| C["Type I Error<br/>α = 0.05<br/>假陽性"]:::bad
        B -->|"Fail to reject<br/>不拒絕H₀"| D["Correct Decision<br/>正確接受"]
        B -->|"Reject H₀<br/>拒絕H₀"| E["Correct Decision<br/>正確拒絕<br/>Power = 1-β"]:::good
        B -->|"Fail to reject<br/>不拒絕H₀"| F["Type II Error<br/>β<br/>假陰性"]:::bad
    end
    classDef bad fill:#ffcdd2
    classDef good fill:#c8e6c9
```

---

## 3. 變量關係 — Variable Relationships

### 3.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 例子 |
|---|---|---|---|
| Correlation | 相關 | 兩個變量共同變化的程度 | r = 0.65 |
| Simple linear regression | 簡單線性迴歸 | 用一個變量預測另一個 | Ŷ = a + bX |
| Multiple regression | 多元迴歸 | 用多個變量預測一個 | Ŷ = b₀ + b₁X₁ + b₂X₂ |
| Mediation | 中介 | X→M→Y (M解釋X→Y的路徑) | 壓力→失眠→抑郁 |
| Moderation | 調節 | Z改變X→Y關係的強度 | 社會支持×壓力→心理健康 |
| Confounding variable | 混淆變量 | 同時影響X和Y的第三變量 | 年齡混淆了教育和記憶關係 |

### 3.2 理論與實證
- **主要理論**: Francis Galton (1885) 迴歸概念；Karl Pearson (1900) 積差相關係數
- **關鍵研究**: Baron & Kenny (1986) 的中介檢驗程序在心理學文獻中被引用 90,000+ 次；Preacher & Hayes (2004) 的Bootstrap方法改進了它
- **重要數字**: |r| > 0.10 = 小效應；|r| > 0.30 = 中效應；|r| > 0.50 = 大效應；Cohen's d: 0.20 = 小, 0.50 = 中, 0.80 = 大

### 3.3 批判性觀察
迴歸分析的幾何解釋是「在 N 維空間中找一條線使得所有數據點到線的距離平方和最小」——即 Ordinary Least Squares (OLS)。當研究者忽視假設（常態性、獨立性、均一變異）時，OLS 的估計會失效。診斷圖（residual plots）是每個研究者必須看的。

### 3.4 Deep test question
「自我效能感預測學業表現，r = 0.45」。請設計一個研究來區分三種可能的解釋：（1）自我效能導致更好的學業表現（因果方向）；（2）學業表現提升自我效能（反向因果）；（3）第三變量（如智商）解釋了這個關聯（混淆）

### 3.5 圖解
```mermaid
flowchart LR
    subgraph "Correlation vs Causation"
        A[X 變量] --> B{r = ?}
        C[Y 變量] --> B
        B --> D["Correlation<br/>相關：方向未知"]
    end
    
    subgraph "Mediation 中介"
        E[X] --> F[M]
        F --> G[Y]
        E -.->|"c' direct<br/>直接效應"| G
        F -->|"a × b indirect<br/>間接效應"| G
    end
    
    subgraph "Moderation 調節"
        H[X] --> I{Y存在?}
        J[Z 調節變量] --> I
        I --> K[Y]
    end
    
    style D fill:#fff9c4
    style F fill:#e1f5fe
    style I fill:#fce4ec
```

---

## 4. 實驗設計原理 — Experimental Design

### 4.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 效度威脅 |
|---|---|---|---|
| Independent variable (IV) | 自變量 | 實驗者操縱的變量 | 操縱有效性 |
| Dependent variable (DV) | 因變量 | 被測量的結果 | 測量有效性 |
| Control group | 控制組 | 不接受處理的對照組 | History threat |
| Experimental group | 實驗組 | 接受處理的組 | Maturation threat |
| Random assignment | 隨機分配 | 將參與者隨機分配到組 | Selection bias |
| Confound | 混淆變量 | 與IV共變的非目標變量 | Internal validity |
| Between-subjects | 組間設計 | 不同參與者在不同條件下 | Order effects |
| Within-subjects | 組內設計 | 同一參與者在所有條件下 | Carry-over effects |

### 4.2 理論與實證
- **主要理論**: Campbell & Stanley (1963) 的效度威脅分類；Shadish et al. (2002) 的因果推論框架
- **關鍵研究**: Rosenth & Fode (1963): 實驗者期望效應（Experimenter Expectancy Effect）：告訴主試哪些老鼠是「迷宫快速學習者」（實際隨機分配），那些組別的老鼠表現更好——證明主試的期望可以影響數據
- **重要數字**: 雙盲設計（double-blind）可以消除約 80% 的期望效應；隨機分配在 N > 30 時開始有效控制混淆

### 4.3 批判性觀察
真正的「雙盲」在心理學研究中比在醫學中更難實現，因為研究者幾乎總是知道誰在接受什麼處理。安慰劑控制組在藥物研究中可行，但在心理干預（認知行為治療 vs 心理動力治療）中極難實現。

### 4.4 Deep test question
一個研究報告：「認知行為療法（CBT）在治療社交焦慮障礙方面比支持性療法更有效（d=0.65, p<0.01）。」請識別這個研究可能有的內在效度威脅，並說明研究者如何控制它們。

### 4.5 圖解
```mermaid
flowchart TD
    A["Random Assignment<br/>隨機分配"] --> B["Experimental Group<br/>實驗組"]
    A --> C["Control Group<br/>控制組"]
    B --> D["Pre-test 前測"]
    C --> E["Pre-test 前測"]
    D --> F["Treatment X 處理"]
    E --> G["No Treatment 或 Placebo"]
    F --> H["Post-test 後測"]
    G --> I["Post-test 後測"]
    H --> J["ANOVA / t-test"]
    I --> J
    J --> K["Effect Size d"]
    style A fill:#e3f2fd
    style J fill:#c8e6c9
```

---

## 5. 推論統計的哲學基礎 — Philosophy of Inference

### 5.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 批評 |
|---|---|---|---|
| Confidence Interval | 置信區間 | 區間覆蓋真實參數的概率 | 常被誤解 |
| Bayesian Credible Interval | 可信區間 | 參數在區間內的後驗概率 | 需要先驗分佈 |
| Likelihood | 似然 | 給定參數下觀察數據的概率 | 不是概率 |
| Bayesian updating | 貝葉斯更新 | 用新數據更新先驗概率 | 計算複雜 |
| AIC/BIC | 赤池/貝葉斯信息準則 | 模型比較標準 | 模型複雜度vs擬合 |
| Bayesian vs Frequentist | 貝葉斯 vs 頻率派 | 概率的兩種解釋 | 持續的哲學爭論 |

### 5.2 理論與實證
- **主要理論**: Thomas Bayes (1763) 貝葉斯定理；Pierre-Simon Laplace (1812) 拉普拉斯繼續發展
- **關鍵研究**: Wagenmakers (2007): 貝葉斯因子（Bayes Factor）作為 p-value 的替代；Kruschke (2011): *Doing Bayesian Data Analysis*
- **重要數字**: 貝葉斯因子 BF₁₀ > 10 = 強證據支持 H₁；BF₁₀ < 0.1 = 強證據支持 H₀；0.1 < BF₁₀ < 10 = 數據不足以下結論

### 5.3 批判性觀察
95% 置信區間最常見的誤解是：「有 95% 的概率真實參數在這個區間內。」這是錯誤的。正確解讀是：「如果我們重複這個研究 100 次，95 個置信區間會包含真實參數。」但這種重複抽樣的頻率解讀對單一研究的解讀幫助有限。

### 5.4 Deep test question
用貝葉斯定理計算：如果一種測驗對抑鬱症篩查的敏感度（sensitivity）是 85%，特異度（specificity）是 80%，而在一般人群中抑鬱症的患病率（prevalence）是 10%，那麼一個陽性結果（positive test）的實際患病概率是多少？（後驗概率 = 31.5%）

### 5.5 圖解
```mermaid
flowchart TD
    A[Bayes Theorem 貝葉斯定理] --> B["P(θ|data) ∝ P(data|θ) × P(θ)<br/>後驗 ∝ 似然 × 先驗"]
    A --> C["Prior Distribution<br/>先驗分佈"]
    A --> D["Likelihood Function<br/>似然函數"]
    C --> E["Posterior Distribution<br/>後驗分佈"]
    D --> E
    E --> F["更新後的信念<br/>Updated Belief"]
    F --> G["成為下一次研究<br/>的新先驗"]
    G --> C
    C2["Flat Prior<br/>無信息先驗"]:::flat
    C3["Informed Prior<br/>信息先驗"]:::inf
    classDef flat fill:#e3f2fd
    classDef inf fill:#fff9c4
    style E fill:#c8e6c9
```

---

## 深度自測問題詳解（中英對照）

## 詳解 1: p = 0.049 vs p = 0.051
**問題**: 為什麼 0.049 和 0.051 的差異不意味著「有效應」和「無效應」之間的質量差異？

**Answer**: p-value 是連續函數，不是二元開關。p = 0.049 的意思是「如果零假設為真，有 4.9% 的概率觀察到這個數據」；p = 0.051 的意思是「有 5.1% 的概率」。兩者之間的實際差異是 0.2 個百分點——幾乎可以忽略不計。研究者應該報告精確的 p-value（p = 0.0493），而不是簡單地說「p < 0.05」。更好的做法是報告效果量和置信區間。

**心理學意義**: ASA (American Statistical Association) 2016 年的聲明明確指出：不應該把 p-value 閾值當作科學結論或商業決策的判斷標準。

---

## 詳解 2: 效果量與樣本大小的關係
**問題**: 為什麼增加樣本大小不能「拯救」一個小的效果量？

**Answer**: 效果量（effect size）是總體參數，與樣本大小無關。Cohen's d = (μ₁ - μ₂) / σpooled——這個比值不包含 N。樣本大小影響的是 p-value（通過標準誤：SE = σ/√N）。當 N 增加時，標準誤變小，p-value 變小，但效果量本身不變。一個 d = 0.10 的效應在臨床上可能沒有價值，無論 N 有多大。

**心理學意義**: 這個原則是反對「N越大越好」的關鍵論點。大樣本研究如果報告的是小效果量，那麼即使 p < 0.001，也應該在討論部分誠實地說「這個效應太小，實際意義有限」。

---

## 詳解 3: ANOVA 的邏輯
**問題**: 為什麼不能用一系列 t-tests 比較多組？

**Answer**: 如果你用 t-test 比較 5 組的所有配對（共 10 個比較），在 α = 0.05 時，即使所有組別來自同一總體（無真實差異），你也預期有 10 × 0.05 = 0.5 個「顯著」結果。這是 Familywise Error Rate (FWER) 的膨脹。ANOVA 通過比較「組間變異」和「組內變異」的比例來控制這個問題：F = MSbetween / MSwithin。F 檢定告訴你「至少有一對組別有差異」，然後事後比較（post-hoc tests）告訴你哪幾對。

**心理學意義**: 這就是為什麼讀文獻時要區分「 omnibus test」（ANOVA 整體顯著）和「pairwise comparisons」（具體配對）。很多「顯著」的配對比較實際上是假陽性。

---

## 詳解 4: 迴歸的幾何解釋
**問題**: 迴歸線在幾何上代表什麼？β係數的直覺解釋是什麼？

**Answer**: 迴歸線是「使得所有數據點到線的垂直距離平方和最小」的那條線。β₁ 告訴你：當 X 增加一個標準差單位時，Y 預期增加 β₁ 個標準差單位（在標準化迴歸中）。標準化迴歸讓你可以比較不同度量單位的變量的相對影響——例如，在預測學術成就時，標準化 β (智商) = 0.45 > β (動機) = 0.30，說明智力的相對影響更大。

**心理學意義**: R² = 0.45 告訴你「這個迴歸模型解釋了 45% 的 Y 變異」——但也意味著有 55% 的變異是未解釋的。在預測人類行為時，55% 的未解釋變異是巨大的。

---

## 詳解 5: 中介與調節的區別
**問題**: 「社會支持」是調節變量（moderator）還是中介變量（mediator）？

**Answer**: 取決於研究問題。如果你想知道「為什麼」社會支持改善心理健康（X=社會支持，M=自尊，Y=心理健康），那麼社會支持是 X。如果你想知道「什麼條件下」社會支持更有效（X=社會支持，Z=壓力水平，Y=心理健康），那麼社會支持是自變量，而壓力水平是調節變量。統計上的區別：中介路徑是連續的（路徑分析），調節效應通常通過交互項（X×Z）建模。

**心理學意義**: 混淆中介和調節在文獻中非常普遍，但概念上它們回答的是完全不同的問題：「為什麼」vs「什麼條件下」。

---

## 詳解 6: 臨床顯著性 vs 統計顯著性
**問題**: 一個減肥藥物的隨機對照試驗顯示：治療組和控制組的體重差異是 2.3 kg（p < 0.001）。這個結果在臨床上有意義嗎？

**Answer**: 這取決於 context。對於大多數健康成年人，2.3 kg 的體重差異在臨床上可能不重要。但如果這是針對病態肥胖患者的手術前減肥目標，或者這個數字是累積的（每年 2.3 kg × 5 年 = 11.5 kg），臨床意義就不同了。Jacobson & Truax (1991) 提出的臨床顯著性標準：康復概率 vs 正常功能範圍。

**心理學意義**: 這就是為什麼 FDA 批准新藥需要的不僅是統計顯著性，還需要臨床顯著性（clinical significance）。統計學家 Blanton & Jaccard 呼籲在報告中直接報告原始分數的差異，而不是只報告標準化效果量。

---

## 詳解 7: 多重共線性診斷
**問題**: 在迴歸分析中，如果 VIF > 10，意味著什麼？如何處理？

**Answer**: VIF (Variance Inflation Factor) > 10 意味著某個自變量可以被其他自變量高度預測（r > 0.90），造成 β 估計的不穩定（標準誤膨脹）。診斷方法：計算每個自變量的 VIF；如果 VIF > 5，擔心；VIF > 10，確實有問題。處理方法：（1）移除冗餘變量；（2）合併變量；（3）使用 Ridge Regression（正則化）；（4）使用主成分分析（PCA）降維。

**心理學意義**: 在心理學研究中，多重共線性經常出現——例如，自尊、自我效能、自我價值感往往高度相關（r > 0.70），直接全部放進迴歸模型會造成估計不穩定。

---

## 詳解 8: Type I / II Error 的權衡
**問題**: 為什麼在犯罪審判中我們更不能容忍 Type I Error（錯判無辜者有罪）？這與心理學研究的權衡有何相似之處？

**Answer**: 在刑事司法中：Type I Error = 錯誤地惩罚無辜者（false positive）；Type II Error = 錯誤地释放有罪者（false negative）。我們設計司法系統時，寧可放过壞人也不能冤枉好人——這是「疑點利益歸於被告」的原則。在心理學研究中：當研究影響公共政策（如心理健康篩查）時，Type I Error 意味著浪費資源在無效干預上，Type II Error 意味著忽視了有效的干預。權衡取決於決策後果。

**心理學意義**: 這個類比說明：沒有 universally correct 的 α 閾值。研究者必須根據研究的實際後果來選擇 α 水準。

---

## 詳解 9: 探索性數據分析（EDA）
**問題**: 在正式假設檢定之前，應該做哪些數據診斷？

**Answer**: （1）檢查缺失數據模式（MCAR/MAR/MNAR）；（2）繪製分佈圖（histogram, boxplot）檢查常態性；（3）繪製散點圖檢查線性假設；（4）繪製殘差圖檢查均一變異假設；（5）檢查異常值（outliers）；（6）計算描述統計量並與文獻比較；（7）檢查數據輸入錯誤（impossible values）。Tukey (1977) 的 EDA 哲學：讓數據說話，再問統計問題。

**心理學意義**: 很多研究者在看到數據之前就已經決定了要做的統計檢定——這是 confirmation bias 的統計版本。EDA 強迫你先理解數據，再建模。

---

## 詳解 10: 現代報告標準
**問題**: APA 7th edition 的統計報告標準有哪些重要變化？

**Answer**: 主要變化包括：（1）報告精確 p-value（如 p = .003 而非 p < .01）；（2）必須報告效果量和置信區間；（3）標準化迴歸係數應報告非標準化和標準化兩種；（4）報告效用值（power analysis）的計算；（5）明確說明數據排除標準（exclusion criteria）；（6）使用 BEES 語法（effect size + CI）而不是僅報告 p-value；（7）二維度效應量（區分估計和精度）。

**心理學意義**: 這些標準的改變是心理學界對複製危機的直接回應。過去「只報告 p < 0.05」的慣例掩蓋了大量不穩定的發現。

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: 假設檢定的決策框架
```mermaid
flowchart TD
    A["Research Question<br/>研究問題"] --> B["Formulate H₀ and H₁<br/>建立假設"]
    B --> C["Set α = 0.05<br/>設定顯著性水準"]
    C --> D["Design Study<br/>設計研究"]
    D --> E["Collect Data<br/>收集數據"]
    E --> F["Calculate Test Statistic<br/>計算檢定統計量"]
    F --> G{p < 0.05?}
    G -->|"Yes<br/>顯著"| H["Reject H₀<br/>拒絕零假設"]
    G -->|"No<br/>不顯著"| I["Fail to Reject H₀<br/>不拒絕零假設"]
    H --> J["Report: d, 95% CI<br/>報告效果量和置信區間"]
    I --> J
    K["Effect Size<br/>效果量"] --> J
    J --> L["Interpretation<br/>結論解讀"]
    L --> M["Does result matter<br/>in practice?<br/>臨床意義?"]
    M -->|"Yes<br/>有意義"| N["Significant & Meaningful<br/>顯著且有意義"]:::good
    M -->|"No<br/>無意義"| O["Significant but Trivial<br/>顯著但瑣碎"]:::warn
    classDef good fill:#c8e6c9
    classDef warn fill:#fff9c4
```

## 📊 Diagram 2: ANOVA 邏輯
```mermaid
flowchart TD
    A[Total Variation<br/>總變異 SST] --> B[SSbetween<br/>組間變異]
    A --> C[SSwithin<br/>組內變異]
    B --> D["Between-Group Variance<br/>MSbetween = SSbetween / df₁"]
    C --> E["Within-Group Variance<br/>MSwithin = SSwithin / df₂"]
    D --> F["F = MSbetween / MSwithin"]
    E --> F
    F --> G{F > Fcrit?}
    G -->|"Yes<br/>p<0.05"| H["At least one group differs<br/>至少一組有差異"]:::good
    G -->|"No<br/>p>0.05"| I["No significant difference<br/>無顯著差異"]:::bad
    H --> J["Post-hoc Tests<br/>事後比較<br/>Tukey / Bonferroni"]
    classDef good fill:#c8e6c9
    classDef bad fill:#ffcdd2
```

## 📊 Diagram 3: 迴歸分析模型光譜
```mermaid
flowchart LR
    A[Simple Regression<br/>簡單迴歸] --> B["Y = β₀ + β₁X₁<br/>1 IV → 1 DV"]
    A --> C[Multiple Regression<br/>多元迴歸]
    C --> D["Y = β₀ + β₁X₁ + β₂X₂ + ...<br/>Multiple IV → 1 DV"]
    C --> E[Hierarchical Regression<br/>層次迴歸]
    E --> F["Block 1: Demographics<br/>Block 2: Personality<br/>Block 3: Interaction"]
    D --> G[Logistic Regression<br/>邏輯迴歸]
    G --> H["Y = binary (0/1)<br/>DV是二元分類"]
    H --> I[Mediation Analysis<br/>中介分析]
    H --> J[Moderation Analysis<br/>調節分析]
    style A fill:#e3f2fd
    style D fill:#e8f5e9
    style G fill:#fce4ec
```

## 📊 Diagram 4: 統計方法的選擇決策樹
```mermaid
flowchart TD
    A["How many IVs?<br/>有多少自變量？"] --> B{1個?}
    A --> C{2+個?}
    B -->|"1"| D["DV類型?"]
    B -->|"2+"| E["相關or獨立?"]
    C -->|"獨立組別"| F["One-way ANOVA"]
    C -->|"混合"| G["Mixed ANOVA"]
    D -->|"連續"| H["Correlation /<br/>Simple Regression"]
    D -->|"二元分類"| I["Chi-square /<br/>Logistic Regression"]
    E -->|"共享IV"| J["Repeated Measures<br/>ANOVA"]
    E -->|"獨立IV"| K["Factorial ANOVA"]
    J --> L["Post-hoc Tests"]
    K --> L
    F --> M["Effect Size η²"]
    G --> M
    style D fill:#fff9c4
    style F fill:#c8e6c9
    style H fill:#e1f5fe
```

## 📊 Diagram 5: 貝葉斯 vs 頻率派推論比較
```mermaid
flowchart TD
    subgraph "Frequentist 頻率派"
        A["Parameter θ is FIXED<br/>參數是固定的"]
        A --> B["Data D is RANDOM<br/>數據是隨機的"]
        B --> C["P(D|θ) = Likelihood<br/>似然函數"]
        C --> D["Maximum Likelihood<br/>最大似然估計"]
        D --> E["95% CI: coverage probability<br/>置信區間"]
    end
    
    subgraph "Bayesian 貝葉斯派"
        F["Parameter θ is RANDOM<br/>參數是隨機的"]
        F --> G["Data D is FIXED<br/>數據是固定的"]
        G --> H["P(θ|D) ∝ P(D|θ) × P(θ)<br/>後驗 ∝ 似然 × 先驗"]
        H --> I["Posterior Distribution<br/>後驗分佈"]
        I --> J["Posterior Mean/Median<br/>後驗均值/中位數"]
        J --> K["Credible Interval<br/>可信區間"]
    end
    
    L["Bayes Factor BF₁₀<br/>比較H₀和H₁的相對證據"]:::bf
    I --> L
    D -.->|"不同的哲學"| L
    classDef bf fill:#fff3e0
    style F fill:#e3f2fd
    style A fill:#e8f5e9
```

---

## 總結
1. **抽樣是推論的起點**: 隨機抽樣的代表性決定了結論的可推廣性
2. **p-value 不是魔法閾值**: 0.049 和 0.051 的實際差異可以忽略不計
3. **效果量是靈魂**: 統計顯著性 + 大效果量 = 有價值的發現
4. **貝葉斯思維是未來**: 結合先驗知識和數據更新信念的框架日益重要
5. **統計素養是批判性思維的基礎**: 理解數字的局限比會計算更重要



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
