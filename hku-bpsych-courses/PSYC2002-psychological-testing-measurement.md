# PSYC2002 — Psychological Testing and Measurement

/** HKU | BPsych | 6 credits | Advanced Core */
**自學路徑**: BSc → MSocSc ClinPsy/General → Clinical/Scientific Researcher

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型是什麼？
## What are the 5 core mental models every expert shares?

### 1. 古典測驗理論 (Classical Test Theory, CTT)
**專家如何思考**: 觀察分數 = 真分數 + 誤差分數。專家理解這個基本等式的所有含義，並知道其局限性。
**典型學者**: Spearman (1904) — General Intelligence; Novick (1966) — The Theory and Some Applications
**驗證案例**: CTT 仍是大多數心理測驗的基礎，假設觀察分數與真分數呈線性關係

### 2. 測量信度理論 (Reliability Theory)
**專家如何思考**: 信度是測量一致性的指標，不是「真實性」的指標。專家知道不同估計方法（重測、內部一致性、分半）測量不同類型的信度。
**典型學者**: Cronbach (1951) — Coefficient Alpha; Kuder & Richardson (1937) — Formula 20
**驗證案例**: 心理測驗的信度係數通常在 0.70-0.90 範圍；低於 0.70 的測驗臨床使用受限

### 3. 效度概念整合觀 (Unified Validity Concept)
**專家如何思考**: 效度不是「有」或「沒有」，而是程度問題。專家從多個來源收集效度證據，建構效度是核心。
**典型學者**: Messick (1995) — Validity of Psychological Assessment; Kane (2013) — Validating Interpretations
**驗證案例**: 現代效度理論認為所有效度都是建構效度，區別只是便利標籤

### 4. 因素分析思維 (Factor Analysis Thinking)
**專家如何思考**: 因素分析是探索和驗證心理結構的工具。專家知道探索性 (EFA) 和驗證性 (CFA) 的目的差異，並理解因素結構的穩定性問題。
**典型學者**: Thurstone (1947) — Multiple Factor Analysis; Jöreskog (1969) — Factor Analysis as a Theory
**驗證案例**: 在心理學中使用 EFA 的研究，僅 27% 報告因素結構穩定性檢驗 (Howard et al., 2016)

### 5. 測驗偏見與公平性 (Test Bias and Fairness)
**專家如何思考**: 測驗偏見不僅是統計問題，也是社會正義問題。專家關注測驗在不同群體中的功能同等性。
**典型學者**: Cleary (1968) — Test Bias; Reynolds & Suzuki (2013) — Should We Be Concerned?
**驗證案例**: 智商測驗的種族差異爭議持續，但研究者同意差異不等於偏見

---

## 問題 2：這個領域 3 最根本的分歧點是什麼？
## What are the 3 fundamental disagreements in this field?

### 分歧 1: CTT vs IRT 的實用價值
- **CTT 派**: CTT 足夠臨床使用，簡單易解釋
- **IRT 派**: IRT 提供更精確的測量，電腦化測驗必備

### 分歧 2: 智商測驗的合法性
- **支持派**: 智商測驗預測重要生活結果，有實用價值
- **批評派**: 智商測驗文化偏見，強化社會不平等

### 分歧 3: 效度證據的優先順序
- **內容優先派**: 專家 panel 確認內容效度是首要
- **效標優先派**: 預測效度才是測驗存在的理由

---

## 問題 3：10 個區分真實理解 vs 死記硬背的深度問題
1. 解釋為什麼「信度高的測驗不一定效度高，但效度高的測驗一定信度高」。
2. 什麼是「天花板效應」和「地板效應」？它們如何威脅效度？
3. 設計一個研究檢驗某測驗的跨文化等值性。
4. 比較 Spearman-Brown 公式和 Cronbach's alpha 的使用情境。
5. 什麼是「測量不變性」(measurement invariance)？為什麼它重要？
6. 解釋「內隱測驗」和「外顯測驗」的區別。
7. 在什麼條件下，「電腦化自適應測驗」(CAT) 比傳統測驗更優越？
8. 什麼是「建構效度」？它與「內容效度」的關係是什麼？
9. 描述「效標污染」和「效標污染」如何影響效度研究。
10. 設計一個完整的測驗建構過程，包括所有必要步驟。

---

# 核心心智模型深化（中英對照）

## 1. 古典測驗理論 (CTT)

### 1.1 Bilingual 概念對照
| English | 中文 |
|---------|------|
| True score | 真分數 |
| Error score | 誤差分數 |
| Observed score | 觀察分數 |
| Parallel tests | 平行測驗 |
| Reliability coefficient | 信度係數 |
| Standard error of measurement | 測量標準誤 |

### 1.2 理論與實證
- **基本等式**: X = T + E（觀察 = 真實 + 誤差）
- **信度定義**: ρ² = σ²T / σ²X（真分數變異 / 觀察分數變異）
- **應用**: 計算測量標準誤 (SEM = SD × √(1-r))

### 1.3 批判性觀察
CTT 的「真分數」概念是理論建構，無法直接觀察。平行測驗假設在實踐中很少完全滿足。

### 1.4 Deep test question
一個測驗的 SD = 15, r = 0.85。計算 SEM，並解釋其臨床意義。

### 1.5 圖解
```mermaid
flowchart TD
    A[觀察分數 X] --> B{"是什麼？"}
    B --> C["X = T + E"]
    B --> D["觀察到的分數"]
    
    C --> E["T = 真分數<br/>（理論建構）"]
    C --> F["E = 誤差分數<br/>（隨機，不可預測）"]
    
    F --> G[信度 r = Var(T)/Var(X)]
    
    E -.->|"假設：<br/>誤差均值為0<br/>誤差與真分數無關"| C
```

---

## 2. 效度理論

### 2.1 Bilingual 概念對照
| English | 中文 |
|---------|------|
| Construct validity | 建構效度 |
| Content validity | 內容效度 |
| Criterion validity | 效標效度 |
| Convergent validity | 聚合效度 |
| Discriminant validity | 區別效度 |
| Face validity | 表面效度 |

### 2.2 理論與實證
- **Messick (1995) 統一效度觀**: 所有效度證據服務建構效度
- **效度證據來源**: 內容、內部結構、反應過程、與其他變項關係、後果
- **使用情境**: 效標效度用於預測；建構效度用於理論檢驗

### 2.3 批判性觀察
效度不是測驗的屬性，而是「對分數解釋」的屬性。同樣的測驗分數，針對不同群體或目的，效度可能不同。

### 2.4 Deep test question
一個憂鬱量表顯示與焦慮量表高相關 (r = 0.75)。這是聚合還是區別效度問題？如何解釋？

### 2.5 圖解
```mermaid
flowchart TD
    subgraph 效度證據來源
        A[內容效度<br/>專家審查]
        B[內部結構<br/>因素分析]
        C[反應過程<br/>認知訪談]
        D[聚合/區別<br/>相關研究]
        E[預測效度<br/>縱貫研究]
    end
    
    A --> F["建構效度"]
    B --> F
    C --> F
    D --> F
    E --> F
    
    F --> G["對分數解釋的論證"]
```

---

## 3. 因素分析

### 3.1 Bilingual 概念對照
| English | 中文 |
|---------|------|
| Exploratory factor analysis | 探索性因素分析 |
| Confirmatory factor analysis | 驗證性因素分析 |
| Factor loading | 因素負荷 |
| Eigenvalue | 特徵值 |
| Factor rotation | 因素旋轉 |
| Bifactor model | 雙因素模型 |

### 3.2 理論與實證
- **EFA**: 探索數據中的潛在結構
- **CFA**: 驗證預設結構
- **因素負荷解讀**: > 0.30 通常視為顯著

### 3.3 批判性觀察
因素數量的決定（特徵值 > 1、陡坡檢驗、理論驅動）沒有絕對標準，主觀判斷不可避免。

### 3.4 Deep test question
比較最大似然估計 (MLE) 和主軸因子法 (PAF) 在因素分析中的適用情境。

### 3.5 圖解
```mermaid
flowchart LR
    subgraph EFA 流程
        A["數據輸入"] --> B["因素提取"]
        B --> C["決定因素數量"]
        C --> D["因素旋轉"]
        D --> E["解釋因素"]
    end
    
    subgraph CFA 流程
        F["理論設定模型"] --> G["參數估計"]
        G --> H["模型擬合評估"]
        H --> I["修正指標"]
        I --> J["最終模型"]
    end
    
    style A fill:#ffcccc
    style F fill:#ccffcc
```

---

## 4. 項目反應理論 (IRT)

### 4.1 Bilingual 概念對照
| English | 中文 |
|---------|------|
| Item response theory | 項目反應理論 |
| Latent trait | 潛在特質 |
| Item characteristic curve | 項目特徵曲線 |
| Item difficulty | 項目難度 |
| Item discrimination | 項目區分度 |
| Information function | 資訊函數 |

### 4.2 理論與實證
- **單參數 (Rasch)**: 僅難度參數
- **雙參數**: 難度 + 區分度
- **三參數**: 難度 + 區分度 + 猜測參數
- **優點**: 樣本獨立性、更精確的測量誤差估計

### 4.3 批判性觀察
IRT 模型假設（局部獨立性、單維性）在實踐中很少完全滿足。模型-數據擬合檢驗至關重要。

### 4.4 Deep test question
解釋為什麼 CAT（電腦化自適應測驗）使用 IRT 而非 CTT。

### 4.5 圖解
```mermaid
flowchart TD
    subgraph IRT 假設
        A[單維性<br/>測量單一建構]
        B[局部獨立性<br/>項目間無殘差相關]
        C[項目特徵曲線<br/>S型函數]
    end
    
    A --> D[ICC 形狀]
    B --> D
    C --> D
    
    D --> E["θ = 潛在能力"]
    D --> F["P(θ) = 正確反應概率"]
    
    E --> G[項目資訊函數]
    F --> G
    
    G --> H[總測驗資訊]
    H --> I[更精確的能力估計]
```

---

## 5. 測驗公平性與偏見

### 5.1 Bilingual 概念對照
| English | 中文 |
|---------|------|
| Test bias | 測驗偏見 |
| Differential item functioning | 差異項目功能 |
| Measurement invariance | 測量等值性 |
| Fairness | 公平性 |
| Validity generalization | 效度推廣 |
| Adverse impact | 負面影響 |

### 5.2 理論與實證
- **DIF 分析**: 識別在不同群體中功能不同的項目
- **等值性檢驗**: 多群組驗證性因素分析
- **Cleary (1968)**: 測驗預測相同標準時無偏見

### 5.3 批判性觀察
測驗偏見和測驗差異不是同一件事。差異可能反映真實群體差異，而非偏見。

### 5.4 Deep test question
設計一個 DIF 分析流程，檢驗某認知測驗在男性和女性間是否存在偏見。

### 5.5 圖解
```mermaid
flowchart TD
    A[DIF 分析目標] --> B{"什麼項目<br/>在不同群體中<br/>功能不同？"}
    
    B --> C[邏輯斯迴歸或<br/>項目分離分析]
    
    C --> D{結果}
    D -->|"DIF 存在"| E[檢查原因]
    D -->|"無 DIF"| F[項目保留]
    
    E --> G["內容不當？"]
    G -->|"是"| H[修訂/删除]
    G -->|"否"| I["真實差異<br/>保留"]
    
    style H fill:#ffcccc
    style F fill:#ccffcc
```

---

## 深度自測問題詳解（中英對照）

### Q1: 信度估計方法選擇
**題目**: 一個性格量表（30題）報告 α = 0.65。你如何評估和改善這個信度？
**Solution/解答**:
```
信度評估與改善策略:

1. 信度解讀
   α = 0.65 低於臨床可接受標準 (0.70)
   可能原因：
   - 試題同質性低
   - 試題數量不足
   - 測量多個面向

2. 診斷步驟
   - 檢查試題-總分相關（刪除相關 < 0.20 的題目）
   - 檢查因素結構（是否有多個因素？）
   - 計算分半信度對比

3. 改善策略
   - 增加試題（Spearman-Brown 預測公式）
   - 刪除低相關題目
   - 修訂模糊試題
   - 考慮分量表

4. 計算示例
   若增加到 60 題：
   ρ_new = 2ρ_old / (1 + ρ_old)
   = 2(0.65) / 1.65 = 0.79
```

---

## 5 個 Mermaid 圖解

### 圖 1: 測驗建構流程圖
```mermaid
flowchart TD
    A[理論建構] --> B[項目生成]
    B --> C[專家審查]
    C --> D[預試]
    D --> E[項目分析]
    E --> F{達標？}
    F -->|"否"| G[修訂項目]
    G --> D
    F -->|"是"| H[正式版建構]
    H --> I[效度研究]
    I --> J{效度足夠？}
    J -->|"否"| K[修正重測]
    K --> H
    J -->|"是"| L[標準化]
    L --> M[建立常模]
    M --> N[發布使用]
```

### 圖 2: 效度證據來源圖
```mermaid
flowchart LR
    subgraph 效度證據類型
        A[內容]
        B[內部結構]
        C[反應過程]
        D[相關變項]
        E[後果]
    end
    
    A --> F["建構效度論證"]
    B --> F
    C --> F
    D --> F
    E --> F
    
    style F fill:#ccffcc
```

### 圖 3: 信度-效度關係圖
```mermaid
flowchart LR
    A["信度"] 
    B["效度"]
    
    A -->|"高信度"| C["可能有效度"]
    A -->|"低信度"| D["不可能有效度"]
    
    B -->|"有效度"| E["需要高信度"]
    B -->|"無效度"| F["信度可能高或低"]
    
    style C fill:#ffffcc
    style D fill:#ffcccc
    style E fill:#ccffcc
    style F fill:#ffcccc
```

### 圖 4: 測量標準誤圖
```mermaid
flowchart LR
    A["觀察分數 X = 100"] --> B["SD = 15"]
    
    B --> C["r = 0.85"]
    
    C --> D["SEM = SD × √(1-r)"]
    D --> E["SEM = 15 × √0.15"]
    E --> F["SEM = 5.81"]
    
    F --> G["95% CI: 100 ± 1.96×5.81"]
    G --> H["真實分數範圍: 88.6 - 111.4"]
```

### 圖 5: IRT vs CTT 比較圖
```mermaid
flowchart LR
    subgraph CTT
        A1["樣本依賴"]
        A2["固定測驗特性"]
        A3["簡單計算"]
    end
    
    subgraph IRT
        B1["樣本獨立"]
        B2["項目層次分析"]
        B3["支持 CAT"]
    end
    
    style A1 fill:#ffcccc
    style B1 fill:#ccffcc
    style A3 fill:#ccffcc
    style B2 fill:#ccffcc
```

---

## 總結

PSYC2002 讓你從「測驗使用者」變成「測驗評估者」。核心心智模型：

1. **CTT 框架** — 觀察分數是真相和誤差的混合
2. **信度理解** — 信度是一致性，不是真實性
3. **效度整合** — 所有效度都是建構效度的不同面向
4. **因素分析** — 統計工具揭示潛在結構
5. **公平性警覺** — 測驗不偏見是社會責任

**終極問題**: 當你批評一個測驗時，你是否有足夠的證據證明它「不夠好」？

---

## 附錄：HKU 官方描述

**PSYC2002 – Psychological testing and measurement**
- 6 credits, BPsych 高級核心
- 心理測驗主要概念和技術
- 實作經驗常用測驗
- 先修: PSYC1001, PSYC1004
