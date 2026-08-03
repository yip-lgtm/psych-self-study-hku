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
