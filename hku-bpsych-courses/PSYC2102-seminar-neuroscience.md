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
