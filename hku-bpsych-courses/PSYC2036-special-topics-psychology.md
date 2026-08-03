# PSYC2036 — Special Topics in Psychology

/** HKU | BPsych | 6 credits | Elective — Special Topics */

> **⚠️ 注意**: 本文件是**通用模板**。Special Topics 課程的具體內容每學期都不同。請根據 HKU 心理學系每學期公布的具體主題，將下面的框架應用於你的特定主題。

---

## 問題 1：這個領域所有專家共享的 5 個核心心智模型

### 這取決於具體主題。以下是通用模板：

### 1. 理論驅動 vs 數據驅動研究
**專家如何思考**: 所有心理學研究都在理論演繹（從理論推導假設）和數據歸納（從數據發現規律）之間來回擺動。好的研究需要兩者結合。
**典型學者**: Popper (1934) — 演繹；Gigerenzer (1991) — 歸納
**驗效案例**: 心理學的每一個重大進步都是理論和數據反覆交互的產物

### 2. 方法論的選擇決定你能回答的問題
**專家如何思考**: 實驗、相關、質性、計算、神經成像——每種方法都告訴你不同的東西，沒有「最好」的方法，只有「最適合」的方法。
**典型學者**: 視具體主題而定
**驗效案例**: 視具體主題而定

### 3. 可重複性是科學有效性的最終標準
**專家如何思考**: 任何發表在期刊上的發現，如果不會被其他實驗室獨立重複，就是可疑的。預註冊和開放數據是提高可重複性的工具。
**典型學者**: Open Science Collaboration (2015)
**驗效案例**: 36% 的心理學研究可重複

### 4. 測量的效度先於分析的複雜性
**專家如何思考**: 再複雜的統計分析也無法補救無效的測量。如果你的工具測量不是你要測量的東西，任何結論都是無效的。
**典型學者**: Cronbach & Meehl (1955)
**驗效案例**: 視具體主題而定

### 5. 學科交叉是前沿的孵化器
**專家如何思考**: 心理學最激動人心的發現往往發生在與其他學科的交叉點——神經科學、經濟學、計算機科學、人類學、哲學。
**典型學者**: 視具體主題而定
**驗效案例**: 認知神經科學、行為經濟學、計算精神病理學

---

## 問題 2：3 個根本分歧（視具體主題調整）

### 分歧 1: 實驗室 vs 現實世界 — 外部效度的邊界
### 分歧 2: 發現 vs 驗證 — 探索性 vs 驗證性研究
### 分歧 3: 單一學科 vs 跨學科 — 整合的利弊

---

## 問題 3：深度問題模板

使用這個模板來為你的特定主題生成 10 個深度問題：

1. 這個領域的核心理論和實證之間存在什麼張力？
2. 這個領域的主要方法論優缺點是什麼？
3. 什麼是這個領域最著名的「經典研究」，為什麼它經久不衰？
4. 這個領域的「複製危機」（如果有的話）揭示了什麼？
5. 這個領域如何與其他心理學分支互動？有什麼跨學科影響？
6. 這個領域對公共政策和社會有哪些影響？
7. 這個領域的核心概念在跨文化背景下如何？
8. 這個領域的最前沿研究問題是什麼？
9. 這個領域有哪些臨床或實際應用？
10. 如果你要在這個領域設計一個原創研究，你會做什麼？

---

# 核心心智模型深化（中英對照）

## 這個框架如何應用於任何特殊主題

### 步驟 1：識別你的具體主題
查看 HKU 心理學系本學期的公告，找到 PSYC2036 的具體主題。

### 步驟 2：映射到已有框架
使用以下 5 個「通用心智模型」來組織你的特定主題內容：
1. Nature vs Nurture in your topic
2. Scientific method in your topic  
3. Levels of analysis in your topic
4. Research methods in your topic
5. Individual differences in your topic

### 步驟 3：搜索具體理論和研究者
使用 `web_search` 搜索：
- `"{Your Topic}" psychology theories`
- `"{Your Topic}" psychology research methods`
- `"{Your Topic}" HKU psychology`

### 步驟 4：撰寫具體內容
將下面的模板填充進去：
```markdown
## 1. [你的核心心智模型] — 1.1-1.5
```

---

# 通用深度自測問題詳解

## 詳解 1: 如何批判性評估一篇論文
**問題**: 拿到一篇研究論文，你的第一步是什麼？

**Answer**: 批判性閱讀應該分三步：
1. **方法批判**：這是什麼類型的研究？（實驗、相關、質性、綜述）？樣本量是否足夠？控制組是否合理？
2. **結果批判**：效應量是多少？p 值背後的真實效果有多大？結果是否在樣本外可推論？
3. **理論批判**：這個發現對現有理論意味著什麼？支持還是挑戰了現有框架？

---

## 5 個 Mermaid 圖解

## 📊 Diagram 1: 批判性閱讀流程
```mermaid
flowchart TD
    A["Critical Reading Framework<br/>批判性閱讀框架"]
    A --> B["1. Methods critique<br/>方法批判"]
    A --> C["2. Results critique<br/>結果批判"]
    A --> D["3. Theory critique<br/>理論批判"]
    B --> B1["Design: RCT, correlational, case?"]
    B1 --> B2["Sample: N, demographics, bias?"]
    B2 --> B3["Controls: confounds managed?"]
    C --> C1["Effect size: large or small?"]
    C1 --> C2["p-value: but is it meaningful?"]
    C2 --> C3["Replication: has it been replicated?"]
    D --> D1["Theoretical implications?"]
    D1 --> D2["What does it challenge?"]
    style A fill:#fff9c4
    style B fill:#e3f2fd
    style C fill:#c8e6c9
    style D fill:#fff9c4
```

## 📊 Diagram 2: 研究類型的推論能力
```mermaid
flowchart TD
    A["Research Design → Inference Power"]
    A --> B["Case study → Description only"]
    A --> C["Correlational → Association"]
    A --> D["Quasi-experimental → Limited causation"]
    A --> E["RCT → Causation (if well-designed)"]
    style B fill:#f3e5f5
    style E fill:#c8e6c9
```

## 📊 Diagram 3: 閱讀層次模型
```mermaid
flowchart TD
    A["3-Pass Reading Method"]
    A --> B["Pass 1: Survey"]
    A --> C["Pass 2: Critical"]
    A --> D["Pass 3: Synthesis"]
    B --> B1["Title, abstract, intro"]
    C --> C1["Methods, results in detail"]
    D --> D1["Relate to your research"]
    style A fill:#fff9c4
```

## 📊 Diagram 4: 文獻搜索策略
```mermaid
flowchart LR
    A["Literature Search"] --> B["PsycINFO"]
    A --> C["Google Scholar"]
    A --> D["Cochrane"]
    A --> E["arXiv/medRxiv"]
    B --> F["Snowball"]
    F --> G["Citations forward"]
    F --> H["References backward"]
```

## 📊 Diagram 5: 專題研究工作流
```mermaid
flowchart LR
    A["Special Topic Research Flow"]
    A --> B["Identify topic"]
    B --> C["Build reading list"]
    C --> D["3-pass reading"]
    D --> E["Critical analysis"]
    E --> F["Synthesize"]
    F --> G["Present/write"]
    style A fill:#fff9c4
```

---

## 總結
1. **Special Topics 的價值在於深度**: 學期時間有限，聚焦一個主題比覆蓋廣泛更有價值
2. **通用框架適用於任何主題**: 5個核心心智模型是跨主題的
3. **批判性評估是核心技能**: 學會問「這個研究真的告訴我這個結論嗎？」
4. **前沿在交叉點**: 特殊主題往往在學科邊界——這裡是最激動人心的發現所在
5. **這個模板是你個人的定製起點**: 每學期的具體主題都是新的，都值得重新應用這個框架
