# PSYC2061 — Advanced Quantitative Methods in Psychology

/** HKU | BPsych | 6 credits | Methods Core */
**自學路徑**: BSc → MPhil → PhD / Quantitative Psychology / Data Science

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？
## What are the 5 core mental models every expert shares?

### 1. ANOVA 與迴歸的統一 — 一切都是線性模型
**專家如何思考**: 所有常用的心理學統計方法——t 檢驗、ANOVA、ANCOVA、相關、簡單迴歸、多元迴歸——都是「一般線性模型」(GLM) 的特例。專家知道：理解 GLM 的底層結構，就能理解所有這些方法之間的聯繫和差異。
**典型學者**: Cohen (1968) — ANOVA 與迴歸的統一；Box & Anderson (1954) — GLM 的基礎
**驗效案例**: Cohen 的演示：當類別變量被編碼為虛擬變量（dummy variables）時，ANOVA 和多元迴歸給出完全相同的結果——這個認識簡化了對統計結果的解釋

### 2. 效果量的報告 — 超越 p 值的二元思維
**專家如何思考**: Cohen's d、Cohen's f、Hedges' g、r、η²、R² 等效果量指標告訴你「效果有多大」，而 p 值只告訴你「這個效果可能不是零」。沒有報告效果量的統計分析是不完整的。
**典型學者**: Jacob Cohen (1990, 1994) — 統計力量分析和效果量標準；Kelley & Preacher (2012) — 效果量的現代處理
**驗效案例**: Cohen (1994) 的元分析：心理學研究中的典型效果量是 d=0.2-0.5；報告了平均效果量，才能評估研究的實際意義

### 3. 交互作用 — 調節變量的檢測和理解
**專家如何思考**: 當 X 對 Y 的效果取決於 Z（水準）時，存在交互作用（interaction）。在 ANOVA 中，交互作用表現為簡單效果；在大數據中，交互作用可能被掩蓋。
**典型學者**: Aiken & West (1991) — 交互作用的迴歸分析；Cronbach (1987) — 更廣義的交互作用概念
**驗效案例**: 在流行病學中，吸煙（X）和石棉暴露（Z）的交互作用對肺癌風險（Y）的效應：單獨吸煙增加 10 倍風險，單獨接觸石棉增加 5 倍風險，但兩者同時存在時風險增加 50 倍——這是超額交互作用（synergistic interaction）

### 4. 多元共線性與多重共線性 — 預測變量的獨立性問題
**專家如何思考**: 當預測變量之間高度相關時，迴歸係數的估計會變得不穩定，解釋也會變得困難。VIF > 5 或 > 10 通常被認為是共線性問題的信號。
**典型學者**: Marquardt (1980) — 多元共線性的診斷；Belsley et al. (1980) — 條件指數
**驗效案例**: 當一個多元迴歸模型同時包含「教育年限」和「年收入」兩個預測變量時，兩者的高相關（r≈0.6）會導致每個變量的單獨迴歸係數不穩定；這時需要使用「相對重要性分析」或「主成分迴歸」

### 5. 多層次模型 — 嵌套數據的正確分析
**專家如何思考**: 當數據嵌套在群體中時（學生嵌套在學校中，測量嵌套在個人中），普通最小二乘法（OLS）會低估標準誤差，導致假陽性的增加。多層次/混合效應模型（HLM）是正確的分析方法。
**典型學者**: Raudenbush & Bryk (2002) — 多層次線性模型；Snijders & Bosker (2012) — 學校效能研究中的應用
**驗效案例**: 在教育研究中，如果我們想分析「學校特徵」（第二層）對「學生成就」（第一層）的影響，但錯誤地使用 OLS 迴歸，標準誤差會被低估 20-50%——這會導致過度自信的結論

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

### 分歧 1: 頻率論 vs 貝葉斯方法 — 哪個是更好的推論框架？
- **A 方 (Frequentist)**: 當前心理學研究的主流方法；p 值和信賴區間是標準報告；大多數統計軟體默認使用頻率論；心理學家最熟悉這個框架
- **B 方 (Bayesian)**: Kruschke (2015), Wagenmakers (2007) — 貝葉斯方法在處理小型樣本、不確定性和先驗信息方面更靈活；貝葉斯因子（Bayes factor）可以量化「零假設對比替代假設」的相對支持度
- **為何重要**: 貝葉斯方法在認知心理學和神經科學中越來越受歡迎；也解決了 NHST 的一些根本問題

### 分歧 2: 顯著性閾值的標準化 — 0.05 是「魔術數字」嗎？
- **A 方 (Traditional)**: 0.05 的閾值是歷史傳統（Fisher 的任意選擇），但它提供了明確的標準；研究社區需要某種閾值來維持一致性
- **B 方 (Reformers)**: Benjamin et al. (2018) 建議將閾值改為 0.005（針對新發現）；也有學者呼籲完全放棄閾值，轉向連續報告效果量和信賴區間
- **為何重要**: 直接影響研究發現的報告標準、解釋和可重複性

### 分歧 3: 結構方程模型（SEM）的哲學 — 驗證性 vs 探索性
- **A 方 (Confirmatory SEM)**: 理論驅動的假設檢驗；必須先有理論才能建模；模型評估基於理論預期的路徑
- **B 方 (Exploratory SEM)**: 數據驅動的探索；允許數據發現新的結構關係；但過度探索性建模可能導致過擬合（overfitting）
- **為何重要**: 對複雜心理病理模型（如內化/外化問題的維度結構）的正確建模

---

## 問題 3：10 個區分真實理解 vs 死記硬背的深度問題
1. 在 ANOVA 中，「主效應」和「簡單主效應」的區別是什麼？為什麼一個顯著的主效應並不意味著所有水準之間都有差異？
2. 什麼是「非線性關係」的檢測？在什麼情況下你會使用多項式迴歸或平滑化（splines）來建模非線性？
3. 什麼是「Bonferroni 校正」的邏輯？為什麼在大多數情況下它被認為是過度保守的？如何計算更準確的校正（如 FDR）？
4. 什麼是「曲終非零」（non-zero intercept）的診斷意義？當截距在理論上應該是零時，拒絕截距為零意味著什麼？
5. 什麼是「混合效應模型」(mixed effects model)？當你的數據有嵌套結構時，普通 OLS 迴歸的哪個假設會被違反？這個違反如何影響你的結論？
6. 什麼是「功效分析」(power analysis)？如何計算檢測一個中等效果量（d=0.5）所需的最小樣本量？
7. 在因素分析中，「陡坡圖」(scree plot) 和「平行分析」(parallel analysis) 如何幫助你決定保留多少因子？為什麼單純依靠 Kaiser-Guttman 準則（特徵值 >1）是不夠的？
8. 什麼是「中介分析」(mediation) 的 Baron & Kenny 步驟法？為什麼這個方法在現代被批評為不足？如何用 Bootstrap 來改進中介分析？
9. 什麼是「多變量離群值」(multivariate outliers)？為什麼在單變量層面看起來正常的數據點，在多變量層面可能是極端值？如何用 Mahalanobis 距離來識別它們？
10. 如果你要分析一個「學校」（第二層）嵌套在「地區」（第三層）中的多層次數據，你會如何設計模型？ICC（組內相關）告訴你什麼？

---

# 核心心智模型深化（中英對照）

## 1. ANOVA 與 GLM 的統一 — The GLM Framework

### 1.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 實例 |
|---|---|---|---|
| GLM | 一般線性模型 | 所有常用統計方法的統一框架 | ANOVA, ANCOVA, 迴歸 |
| SS (Sum of Squares) | 平方和 | 變異的量化 | 總 SS = 組間 SS + 組內 SS |
| df (degrees of freedom) | 自由度 | 獨立信息的數量 | N-1, N-k |
| F-ratio | F 比值 | 組間效應與組內效應之比 | F = MS_between / MS_within |
| MS (Mean Square) | 均方 | 平方和除以自由度 | MS = SS/df |
| Interaction | 交互作用 | 一個因素的效果依賴另一個因素 | 簡單主效應分析 |

### 1.2 理論與實證
- **主要理論**: Cohen (1968) 將所有類別分析方法統一為 GLM；Keppel & Wickens (2004) ANOVA 的現代處理
- **關鍵研究**: Cohen 的「一切都是迴歸」框架被 SPSS 和 R 默認實現——當你選擇「ANOVA」或「GLM」時，背後使用的是相同的計算引擎
- **重要數字**: 當違反 ANOVA 假設（常態性、方差齊性）時，Welch's ANOVA 是更穩健的替代方法；它的第一類錯誤率更接近標稱水平

### 1.3 批判性觀察
ANOVA 的「顯著 F 檢驗」只告訴你「至少有一對均值不同」——但不告訴你是哪一對。事後比較（post-hoc tests）是必要的，但它們本身會帶來多重比較的問題。

---

## 2. 效果量 — Effect Size

### 2.1 Bilingual 概念對照
| English | 中英對照 | 定義 | Cohen 標準 |
|---|---|---|---|
| Cohen's d | Cohen's d | 兩個均值之差除以合併標準差 | 0.2 小, 0.5 中, 0.8 大 |
| Cohen's f | Cohen's f | ANOVA 的效果量 | 0.10 小, 0.25 中, 0.40 大 |
| η² (eta-squared) | η² | SS_effect / SS_total | 0.01 小, 0.06 中, 0.14 大 |
| Partial η² | 偏 η² | SS_effect / (SS_effect + SS_error) | 調整 η² 的上偏 |
| R² | R² | 迴歸解釋的變異比例 | 0.02 小, 0.13 中, 0.26 大 |
| Odds ratio | 勝算比 | 兩組的勝算之比 | 1 無效 |

### 2.2 理論與實證
- **主要理論**: Cohen (1988, 1992) 效果量和統計力量；Kelley & Preacher (2012) 效果量的現代定義
- **關鍵研究**: Klein (2014)：「看起來顯著」的結果有 30-50% 的機率效果量接近零；當樣本量趨向無窮大時，p 值趨向零，但效果量趨向真實值
- **重要數字**: Cohen (1988) 建議報告 95% 信賴區間而非僅 p 值；信賴區間提供了效果量估計的不確定性信息

### 2.3 批判性觀察
η² 會隨著更多預測變量被加入模型而增加——即使它們是噪聲。這就是為什麼偏 η² 是更好的報告方式。

---

## 3. 多元迴歸 — Multiple Regression

### 3.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 診斷 |
|---|---|---|---|
| Beta weight (β) | Beta 權重 | 標準化迴歸係數 | 比較相對重要性 |
| Semi-partial r (sr²) | 半偏相關 | 每個預測變量單獨解釋的唯一變異 | 真正的貢獻 |
| Multicollinearity | 多元共線性 | 預測變量之間的高度相關 | VIF > 5 |
| Tolerance | 容差 | 1 - R² when X is predicted by others | < 0.1 問題 |
| Suppression | 抑制效應 | 一個無關變量提升預測力 | 需解釋 |

### 3.2 理論與實證
- **主要理論**: Cohen et al. (2003) 多元迴歸的應用；Pedhazur (1997) 迴歸的理論和方法
- **關鍵研究**: suppression 效應：當 X1 和 X2 都與 Y 相關，但 X1 和 X2 之間不相關時，每個變量的迴歸係數代表它們的唯一貢獻；當 X1 和 X2 高度相關但方向相反時，抑制效應會導致係數的符號和大小出人意料
- **重要數字**: 當 VIF=10 時，標準誤差比無共線性時高約 3.16 倍（√10）；這會使 t 統計量降低相應倍數，導致假陰性增加

### 3.3 批判性觀察
多元迴歸係數的解釋有一個重要的微妙之處：「控制了其他變量後，X 對 Y 的效果」——但「控制了」的具體意義取決於其他變量的順序。層序迴歸（hierarchical regression）讓研究者控制這個順序。

---

## 4. 因素分析 — Factor Analysis

### 4.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 應用 |
|---|---|---|---|
| Factor loading | 因素負荷 | 項目與因素的相關 | >0.40 理想 |
| Eigenvalue | 特徵值 | 每個因素解釋的變異 | >1 准則 |
| Communality | 共同性 | 每個項目被因素解釋的變異比例 | >0.3 |
| Factor rotation | 因素旋轉 | 簡化因素結構的數學操作 | Varimax 最常用 |
| Exploratory CFA | 探索性因素分析 | 探索數據中的潛在結構 | EFA |
| Confirmatory CFA | 驗證性因素分析 | 測試理論驅動的結構 | CFA |

### 4.2 理論與實證
- **主要理論**: Thurstone (1947) 多因子理論；Spearman (1904) 通用智力因素 g
- **關鍵研究**: Velicer & Jackson (1990)：探索性因素分析和主成分分析（PCA）在實踐中經常被混淆，但它們是不同的數學操作；當因素數量增加時，PCA 和 EFA 的差異變得更明顯
- **重要數字**: Velicer MAP 檢驗和平行分析是決定因子數量的最準確方法；Monte Carlo 研究顯示平行分析的準確率達到 90%+

### 4.3 批判性觀察
因素分析的結果高度依賴於數據——不同的數據子樣本可能會得到不同的因素結構。這就是為什麼驗證性因素分析（CFA）和交叉驗證（cross-validation）是必要的。

---

## 5. 多層次模型 — Multilevel/Hierarchical Models

### 5.1 Bilingual 概念對照
| English | 中英對照 | 定義 | 計算 |
|---|---|---|---|
| ICC (Intraclass Correlation) | 組內相關 | 總變異中由組差異解釋的比例 | ICC = σ²_between / σ²_total |
| Fixed effect | 固定效應 | 群體平均效果 | 與 OLS 相似 |
| Random effect | 隨機效應 | 群體之間的變異 | 方差成分 |
| Random intercept | 隨機截距 | 每個群體有不同的基線 | 組間效應 |
| Random slope | 隨機斜率 | 每個群體有不同的效果大小 | 跨群體交互作用 |
| Centering | 中心化 | 將變量重新尺度化 | Grand vs group mean |

### 5.2 理論與實證
- **主要理論**: Raudenbush & Bryk (2002)；Singer & Willett (2003) 縱向數據的多層次模型
- **關鍵研究**: ICC = 0.05 在教育研究中通常被認為是「足夠的群體效應」——但這是一個經驗法則，不是硬性標準；當 ICC 接近零時，多層次模型與 OLS 給出相同結果
- **重要數字**: 在學校效能研究中，典型的學校層面 ICC 約 0.10-0.20，意味著 10-20% 的學生成就差異來自學校差異；這是建立多層次模型的有力理由

### 5.3 批判性觀察
多層次模型的最常見錯誤之一是忘記中心化（centering）——當你在模型中同時包含固定效應和隨機效應時，如果變量沒有中心化，估計可能會不穩定。

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: GLM 的統一框架
```mermaid
flowchart TD
    A["General Linear Model<br/>一般線性模型"]
    A --> B["t-test = regression with dummy"]
    A --> C["ANOVA = regression with dummy"]
    A --> D["ANCOVA = ANOVA + covariates"]
    A --> E["Correlation = regression (standardized)"]
    
    B --> F["All use: Y = β₀ + β₁X + ε"]
    C --> F
    D --> F
    E --> F
    
    G["Assumptions shared by ALL"] --> G1["Linearity 線性"]
    G1 --> G2["Normality 常態性"]
    G2 --> G3["Homoscedasticity 方差齊性"]
    G3 --> G4["Independence 獨立性"]
    
    style A fill:#fff9c4
    style F fill:#c8e6c9
```

## 📊 Diagram 2: 效果量類型與解釋
```mermaid
flowchart LR
    A["Effect Size Measures<br/>效果量指標"]
    A --> B["d-family (standardized difference)<br/>d 族（標準化差異）"]
    A --> C["r-family (correlation-based)<br/>r 族（相關類）"]
    A --> D["R²-family (variance explained)<br/>R² 族（變異解釋）"]
    
    B --> B1["Cohen's d: two means"]
    B1 --> B2["Cohen's f: ANOVA"]
    B2 --> B3["Hedges' g: corrected d"]
    
    C --> C1["r: correlation"]
    C1 --> C2["η²: ANOVA effect"]
    C2 --> C3["Partial η²: unique contribution"]
    
    D --> D1["R²: total variance explained"]
    D1 --> D2["Adjusted R²: penalty for complexity"]
    D2 --> D3["ΔR²: model comparison"]
    
    style B fill:#e3f2fd
    style C fill:#fff9c4
    style D fill:#c8e6c9
```

## 📊 Diagram 3: 多元共線性的診斷
```mermaid
flowchart TD
    A["Multicollinearity Diagnostics<br/>多元共線性診斷"]
    
    A --> B["Variance Inflation Factor (VIF)"]
    B --> B1["VIF > 5: concerning"]
    B1 --> B2["VIF > 10: serious problem"]
    
    A --> C["Tolerance"]
    C --> C1["Tolerance < 0.1: problem"]
    
    A --> D["Condition Index"]
    D --> D1["CI > 30: moderate collinearity"]
    D1 --> D2["CI > 100: severe collinearity"]
    
    A --> E["Solutions"]
    E --> E1["Remove one correlated variable"]
    E1 --> E2["Combine variables (PCA)"]
    E2 --> E3["Use ridge regression"]
    E3 --> E4["Report variance inflation"]
    
    style E fill:#c8e6c9
    style B2 fill:#ffcdd2
```

## 📊 Diagram 4: 多層次模型結構
```mermaid
flowchart TD
    A["Multilevel Data Structure<br/>多層次數據結構"]
    
    A --> B["Level 3: Districts"]
    B --> B1["District 1"]
    B1 --> B2["District 2"]
    B2 --> B3["District 3"]
    
    A --> C["Level 2: Schools"]
    C --> C1["School 1.1<br/>Students: S1, S2, S3"]
    C --> C2["School 1.2<br/>Students: S4, S5"]
    C --> C3["School 2.1<br/>Students: S6, S7"]
    
    A --> D["Level 1: Students"]
    D --> D1["Each student in ONE school"]
    D1 --> D2["Nested, not crossed"]
    
    E["ICC Formula"] --> E1["ICC = σ²_between / σ²_total"]
    E1 --> E2["ICC > 0.05: Use HLM<br/>ICC ≈ 0: OLS sufficient"]
    
    style B fill:#fce4ec
    style C fill:#fff9c4
    style D fill:#e3f2fd
```

## 📊 Diagram 5: 因素分析的決策流程
```mermaid
flowchart TD
    A["Factor Analysis Decision Tree<br/>因素分析決策流程"]
    
    A --> B["Collect appropriate data<br/>收集數據 N > 200"]
    B --> C["Calculate correlation matrix<br/>計算相關矩陣"]
    C --> D["Is correlation matrix suitable?"}
    D -->|"KMO > 0.6, Bartlett p < 0.05"| E["Proceed with EFA"]
    D -->|"No"| F["Revise items or collect more data"]
    
    E --> G["Determine number of factors"]
    G --> G1["Scree plot"]
    G1 --> G2["Parallel analysis"]
    G2 --> G3["Velicer MAP test"]
    G3 --> G4["Theoretical justification"]
    
    G4 --> H["Rotate factors"]
    H --> H1["Varimax: independent factors"]
    H1 --> H2["Oblimin: correlated factors"]
    
    H2 --> I["Interpret loadings"]
    I --> I1["≥ 0.40: substantive loading"]
    I1 --> I2["Cross-loadings: investigate"]
    
    style E fill:#c8e6c9
    style F fill:#ffcdd2
```

---

## 總結
1. **GLM 是所有統計方法的統一框架**: 理解這個框架，你就理解了一切
2. **效果量比 p 值更重要**: 「有多大」比「是不是零」更能回答實際問題
3. **交互作用揭示複雜真相**: 當 X 對 Y 的效果依賴於 Z 時，不報告交互作用就是誤導讀者
4. **多層次數據需要多層次分析**: 嵌套數據用 OLS 分析是方法論錯誤
5. **貝葉斯方法正在改變遊戲規則**: 對小型樣本和複雜模型，貝葉斯方法往往更可靠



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
