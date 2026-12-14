# PSYC2102 — Seminar in Cognitive Neuroscience 認知神經科學研討

**HKU | BPsych | 6 credits | Neuroscience Stream**
**自學路徑：** BSc → MPhil → PhD / Cognitive Neuroscience Research
**研討課的任務：** 不是背誦結論，而是學會審問證據——訊號從哪裡來、分析如何做、結論能走多遠、樣本代表誰、數據能否被他人重用。

**Self-study path:** BSc → MPhil → PhD / Cognitive Neuroscience Research. **The task of the seminar course:** it is not to memorise conclusions, but to learn to interrogate evidence — where the signal comes from, how the analysis is done, how far the conclusion can go, whom the sample represents, and whether the data can be reused by others.


## 研討課如何工作

每週圍繞一篇或一組論文，學生要完成四件事：

Each week, centred on one paper or a set of papers, students must do four things:

- 重建研究問題：作者想區分哪兩個理論？
  Reconstruct the research question: which two theories does the author want to distinguish?
- 檢查設計：對照條件是否只差關鍵變量？
  Check the design: do the control conditions differ only in the key variable?
- 檢查分析：統計選擇會否製造或放大效應？
  Check the analysis: could the statistical choices manufacture or amplify the effect?
- 檢查泛化：樣本、任務與場景能推廣到哪裡？
  Check generalisation: to where can the sample, task and setting be generalised?
Seminar 的核心技能是「善意而嚴格」：先給作者最強的版本，再找最脆弱的一環。
本教材圍繞五個心智模型組織這種審問，並以 BOLD 訊號、解碼分析、腦網絡、樣本偏差與開放科學為主線。

The core skill of the seminar is to be "charitable yet rigorous": first give the author the strongest version, then find the most fragile link. This teaching material organises this interrogation around five mental models, with the BOLD signal, decoding analysis, brain networks, sample bias and open science as the main thread.


## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| 中文 | English | 一句定義 |
|---|---|---|
| 血氧水平依賴訊號 | BOLD signal | 血氧變化引起的磁共振訊號改變 |
| 血流動力學反應 | Hemodynamic response | 神經活動後血流變化的時間曲線 |
| 單變量分析 | Univariate analysis | 逐體素比較平均活動量 |
| 多變量模式分析 | MVPA | 用空間模式分類認知狀態的方法 |
| 編碼模型 | Encoding model | 由刺激預測腦活動的模型 |
| 解碼模型 | Decoding model | 由腦活動預測刺激或狀態的模型 |
| 表徵相似性分析 | Representational similarity analysis | 比較刺激間表徵幾何的方法 |
| 靜息態功能連接 | Resting-state functional connectivity | 休息時腦區訊號的相關結構 |
| 預設模式網絡 | Default mode network | 休息與自我參照相關的網絡 |
| 神經適配 | Neural adaptation | 重複刺激使反應減弱的現象 |
| 反向推論 | Reverse inference | 由腦區活躍推斷心理過程 |
| 經顱磁刺激 | Transcranial magnetic stimulation, TMS | 磁脈衝暫時干擾皮層活動 |
| 神經反饋 | Neurofeedback | 把腦訊號即時回饋給參與者學習調節 |
| 超掃描 | Hyperscanning | 同時記錄兩人或多人腦活動 |
| WEIRD 樣本 | WEIRD samples | 西方、受教育、工業化、富裕、民主樣本 |
| 預註冊 | Preregistration | 事先公開假設與分析計劃 |
| 開放數據 | Open data | 公開共享研究數據供重用 |
| 多重比較問題 | Multiple comparisons problem | 大量檢驗時假陽性累積的問題 |
| 效應量 | Effect size | 效應大小的標準化量度 |
| 可重現性 | Reproducibility | 他人用相同或相近方法得到相近結果 |

## 5 個核心心智模型

### 心智模型 1：沒有完美方法，只有取捨光譜

fMRI 空間分辨率約毫米級，時間受血流動力學限制約秒級。
EEG 與 MEG 時間分辨率毫秒級，空間定位受逆問題限制。
PET 可量度受體與代謝，但有輻射、時間慢、成本高。
TMS 與經顱電刺激可作因果干擾，但深度與聚焦有限。
顱內記錄精確，卻只能用於臨床病人且覆蓋稀疏。
專家先問問題屬於「在哪裡」「何時」「是否必要」「機制如何」，再選方法；方法先行、問題遷就，是研討課要糾正的習慣。

fMRI has spatial resolution of roughly millimetre scale, while its time is limited by haemodynamics to roughly second scale. EEG and MEG have millisecond temporal resolution, while spatial localisation is limited by the inverse problem. PET can measure receptors and metabolism, but involves radiation, is slow in time, and is costly. TMS and transcranial electrical stimulation can provide causal interference, but depth and focality are limited. Intracranial recording is precise, yet can only be used in clinical patients and coverage is sparse. Experts first ask whether the question is about "where", "when", "whether it is necessary" or "how the mechanism works", and only then choose a method; putting the method first and making the question accommodate it is the habit the seminar course aims to correct.


### 心智模型 2：從區域到網絡

早期成像研究尋找「某功能的腦區」，現代觀點把功能放在大規模網絡動力學中。
Menon（2011）提出三重網絡模型：預設模式網絡、突顯網絡與中央執行網絡的互動與多種精神疾病有關。
網絡觀改變了提問方式：不只問哪區更活躍，還問連接如何隨任務重組、網絡間如何切換、個體差異如何預測行為。
但網絡語言也有濫用風險：把相關矩陣命名為網絡，不等於理解機制；需要操縱、時序與行為匯聚。

Early imaging research looked for "the brain region for a certain function"; the modern view places function within large-scale network dynamics. Menon (2011) proposed the triple-network model: interactions among the default mode network, the salience network and the central executive network are related to many psychiatric disorders. The network view changes how questions are asked: not only which region is more active, but also how connectivity reorganises with the task, how networks switch between one another, and how individual differences predict behaviour. But network language also carries a risk of misuse: naming a correlation matrix a network is not the same as understanding the mechanism; manipulation, temporal order and behavioural convergence are needed.


### 心智模型 3：編碼與解碼是兩個方向的推論

編碼模型問：刺激特徵如何預測腦活動？它檢驗表徵假設。
解碼模型問：腦活動模式能否預測刺激或心理狀態？它檢驗資訊是否存在。
Haxby 等人（2001）顯示，腹側顳葉活動模式可區分物體類別，即使平均活動相近，開啟 MVPA 時代。
Kamitani 與 Tong（2005）以模式分析解碼視覺朝向，顯示 fMRI 模式攜帶精細資訊。
關鍵紀律：解碼成功證明資訊存在，不自動證明大腦「使用」該資訊作行為；需要與行為錯誤、干擾實驗連接。

An encoding model asks: how do stimulus features predict brain activity? It tests representational hypotheses. A decoding model asks: can patterns of brain activity predict the stimulus or mental state? It tests whether information exists. Haxby et al. (2001) showed that activity patterns in ventral temporal cortex can distinguish object categories even when mean activity is similar, opening the MVPA era. Kamitani and Tong (2005) used pattern analysis to decode visual orientation, showing that fMRI patterns carry fine-grained information. The key discipline: successful decoding proves that information exists; it does not automatically prove that the brain "uses" that information for behaviour; it needs to be linked to behavioural errors and interference experiments.


### 心智模型 4：樣本代表性決定結論邊界

Henrich、Heine 與 Norenzayan（2010）指出，行為科學樣本高度集中於 WEIRD 人群，卻常被當成人類普遍心理。
神經成像成本高，樣本更集中於大學城、年輕、健康、能靜躺掃描的人。
文化、語言、教育、年齡、疾病與藥物都會改變腦功能組織；把大學二年級學生的網絡當成人類標準，是隱形假設。
專家讀論文時先看樣本表，再看結論句是否超出樣本所能支持的範圍。

Henrich, Heine and Norenzayan (2010) pointed out that behavioural science samples are highly concentrated in WEIRD populations, yet are often treated as universal human psychology. Neuroimaging is costly, so samples are even more concentrated in university towns and in people who are young, healthy and able to lie still for scanning. Culture, language, education, age, illness and medication all change the organisation of brain function; treating the networks of second-year university students as the human standard is a hidden assumption. When experts read a paper, they first look at the sample table, then at whether the concluding sentences go beyond what the sample can support.


### 心智模型 5：開放科學是品質控制，不只是美德

神經成像分析管線長、選擇多：預處理、平滑、模型、閾值、校正，每步都影響結果。
Button 等人（2013）指出低統計功效會降低發現為真的概率，並誇大效應量。
預註冊、開放數據與代碼、報告效應量與不確定性，能讓他人檢查分叉路徑。
OpenNeuro、NeuroVault 等平台使數據重用成為可能；二次分析亦要尊重同意範圍與私隱。
研討課的態度：可重現不是羞辱原作者，而是讓結論站得穩。

The neuroimaging analysis pipeline is long and involves many choices: preprocessing, smoothing, model, threshold and correction, and every step affects the result. Button et al. (2013) pointed out that low statistical power lowers the probability that a finding is true and exaggerates effect sizes. Preregistration, open data and code, and reporting effect sizes and uncertainty allow others to check the forking paths. Platforms such as OpenNeuro and NeuroVault make data reuse possible; secondary analysis must also respect the scope of consent and privacy. The seminar's attitude: reproducibility is not about shaming the original authors, but about making conclusions stand firm.


## 核心方程式

BOLD 訊號可粗略看成神經活動與血流動力學反應函數的卷積：

The BOLD signal can be roughly regarded as the convolution of neural activity with the haemodynamic response function:


$$y(t)=\int_0^{\infty} x(\tau)\,h(t-\tau)\,d\tau+\varepsilon(t)$$

一般線性模型是 fMRI 分析骨架，設計矩陣的每一列是一個條件：

The general linear model is the backbone of fMRI analysis, and each column of the design matrix is one condition:


$$\mathbf{y}=\mathbf{X}\boldsymbol{\beta}+\boldsymbol{\varepsilon}$$

功能連接以相關概括同步，但相關不蘊含因果：

Functional connectivity summarises synchrony with correlation, but correlation does not imply causation:


$$r_{xy}=\frac{\mathrm{cov}(x,y)}{\sigma_x\sigma_y}$$

解碼準確率要與機會水平比較，並報告置信區間；二分類時機會水平為：

Decoding accuracy must be compared with chance level, and a confidence interval reported; for binary classification, chance level is:


$$p_{chance}=\frac{1}{2},\qquad \text{effect}=p_{accuracy}-p_{chance}$$

多重比較的 Bonferroni 校正把顯著水準除以檢驗數目：

The Bonferroni correction for multiple comparisons divides the significance level by the number of tests:


$$\alpha_{corrected}=\frac{\alpha}{m}$$

統計功效與樣本量、效應量、噪聲的關係提醒我們：小樣本研究即使顯著，效應量也常被高估，這是贏家詛咒。

The relationship among statistical power, sample size, effect size and noise reminds us: even when a small-sample study is significant, its effect size is often overestimated; this is the winner's curse.


## 3 個根本分歧

### 分歧 1：局部編碼 vs 分布式編碼

**局部編碼的最強論點：** 祖母細胞式假設有直覺吸引力：某些神經元對特定面孔或概念高度選擇，損傷小區域可造成範疇特異缺陷，顯示局部表徵的必要性。
**分布式編碼的最強論點：** 多數神經元參與多種表徵，群體模式攜帶的資訊遠多於單一細胞；MVPA 成功解碼正是利用分布式模式，局部損傷的效應也可由網絡斷連解釋。
**裁決：** 表徵是稀疏分布式：少數神經元強反應、多數弱參與，資訊在群體幾何中。研討時要問證據支持的是選擇性、必要性，還是資訊量，三者不同。

**The strongest argument for local coding:** the grandmother-cell style hypothesis has intuitive appeal: some neurons are highly selective for particular faces or concepts, and damage to a small region can cause category-specific deficits, showing the necessity of local representation. **The strongest argument for distributed coding:** most neurons participate in many representations, and the information carried by population patterns far exceeds that of a single cell; successful MVPA decoding precisely exploits distributed patterns, and the effects of local damage can also be explained by network disconnection. **Verdict:** representation is sparsely distributed: a few neurons respond strongly and most participate weakly, and information lies in population geometry. In seminar discussion, ask whether the evidence supports selectivity, necessity or amount of information; the three are different.


### 分歧 2：神經成像能否揭示意識機制

**能的一方最強論點：** 對比有意識與無意識知覺、清醒與麻醉、植物狀態與最小意識狀態，已找出與意識相關的網絡與複雜度指標；Tononi 等人的整合資訊理論與全局神經工作空間理論都產生可檢驗預測，Dehaene 與 Changeux（2011）總結全局點燃等證據。
**不能或未足的一方最強論點：** Chalmers（1995）提出困難問題：神經相關物不等於主觀經驗為何存在；成像相關無法單獨裁決理論，許多指標混淆意識與報告、注意或任務表現。
**裁決：** 成像能約束意識理論、發展臨床評估指標，但不能單獨解決困難問題。成熟立場是區分「意識的神經相關物」「機制」與「現象經驗解釋」三個層次。

**The strongest argument of the side that says it can:** contrasts between conscious and unconscious perception, wakefulness and anaesthesia, and vegetative state and minimally conscious state have identified networks and complexity indices related to consciousness; Tononi et al.'s integrated information theory and global neuronal workspace theory both generate testable predictions, and Dehaene and Changeux (2011) summarised evidence such as global ignition. **The strongest argument of the side that says it cannot, or not yet sufficiently:** Chalmers (1995) raised the hard problem: neural correlates are not the same as why subjective experience exists; imaging correlations alone cannot adjudicate between theories, and many indices confound consciousness with report, attention or task performance. **Verdict:** imaging can constrain theories of consciousness and develop clinical assessment indices, but cannot by itself solve the hard problem. A mature position distinguishes three levels: "neural correlates of consciousness", "mechanisms" and "explanation of phenomenal experience".


### 分歧 3：臨床轉化是承諾還是過度宣傳

**轉化樂觀派的最強論點：** 成像已用於術前功能定位、深部腦刺激靶點、藥物靶點參與驗證；生物標記若能分層病人，臨床試驗效率會大增。
**懷疑派的最強論點：** 多數精神疾病成像發現是群體平均、小效應、異質性高，個人層面分類準確率不足以診斷；商業「腦掃描診斷」常超出證據。
**裁決：** 轉化要逐項驗證：分析效度、臨床效度、臨床效用三關缺一不可。研討課應要求任何臨床宣稱提供個人層面準確率、對照人群與決策後果。

**The strongest argument of translation optimists:** imaging is already used for preoperative functional localisation, deep brain stimulation targets, and verification of drug target engagement; if biomarkers could stratify patients, clinical trial efficiency would increase greatly. **The strongest argument of sceptics:** most imaging findings in psychiatric disorders are group averages with small effects and high heterogeneity, and individual-level classification accuracy is insufficient for diagnosis; commercial "brain scan diagnosis" often goes beyond the evidence. **Verdict:** translation must be verified item by item: analytical validity, clinical validity and clinical utility are three hurdles, none of which can be missing. The seminar should require any clinical claim to provide individual-level accuracy, comparison populations and decision consequences.


## 圖解總覽

```mermaid
flowchart LR
    A[研究問題] --> B{問甚麼}
    B -->|在哪裡| C[fMRI]
    B -->|何時| D[EEG 或 MEG]
    B -->|是否必要| E[TMS 或損傷證據]
    B -->|受體機制| F[PET]
```

```mermaid
sequenceDiagram
    participant N as 神經活動
    participant V as 血管反應
    participant S as 掃描儀
    participant A as 分析
    N->>V: 代謝需求上升
    V->>V: 血流增加超過耗氧
    V->>S: 脫氧血紅蛋白下降
    S->>A: BOLD 訊號上升
    A->>A: 一般線性模型估計
```

```mermaid
stateDiagram-v2
    [*] --> 設計
    設計 --> 預註冊
    預註冊 --> 收集數據
    收集數據 --> 預處理
    預處理 --> 統計分析
    統計分析 --> 報告效應量
    報告效應量 --> 共享數據與代碼
    共享數據與代碼 --> [*]
```

```mermaid
mindmap
  root((腦網絡))
    預設模式
      自我參照
      心智遊移
    突顯網絡
      顯著事件偵測
      網絡切換
    執行網絡
      工作記憶
      目標維持
    感覺運動
      知覺
      行動
```

```mermaid
timeline
    title 認知神經科學方法里程碑
    1990 : Ogawa 等人 BOLD 對比
    2001 : Haxby 等人模式分析
    2005 : Kamitani 與 Tong 解碼朝向
    2010 : Henrich 等人 WEIRD 批評
    2013 : Button 等人功效問題
```

```mermaid
pie title 樣本來源的示意構成
    "大學學生" : 55
    "社區成人" : 25
    "臨床病人" : 12
    "兒童與長者" : 8
```

## 10 條深度理解問題

1. BOLD 訊號的生理基礎是甚麼？為何 fMRI 不是直接量度神經放電？
   What is the physiological basis of the BOLD signal? Why is fMRI not a direct measure of neural firing?
2. 神經適配是甚麼？重複抑制能與不能告訴我們甚麼？
   What is neural adaptation? What can and cannot repetition suppression tell us?
3. 靜息態功能連接如何量度？預設模式網絡的角色是甚麼？
   How is resting-state functional connectivity measured? What is the role of the default mode network?
4. MVPA 比單變量分析多了甚麼？它的推論限制在哪裡？
   What does MVPA add beyond univariate analysis? Where are its inferential limits?
5. 所謂「神經商數」或腦力分數是有效量度嗎？效度證據要看甚麼？
   Is a so-called "neuro-quotient" or brain-power score a valid measure? What validity evidence should be examined?
6. 神經反饋能否改善認知或治療疾病？安慰劑與練習效應如何控制？
   Can neurofeedback improve cognition or treat illness? How are placebo and practice effects controlled?
7. TMS 為何能提供因果證據？它的限制是甚麼？
   Why can TMS provide causal evidence? What are its limitations?
8. 超掃描如何研究社會認知？同步相關的解釋陷阱是甚麼？
   How does hyperscanning study social cognition? What are the interpretive traps of synchrony correlations?
9. 神經偏見與過度解釋如何發生？媒體報道常見錯誤有哪些？
   How do neuro-bias and over-interpretation arise? What are the common errors in media reporting?
10. 研究道德判斷的神經機制，應如何設計實驗與對照？
   To study the neural mechanisms of moral judgement, how should experiments and controls be designed?

## Deep Dive 1：BOLD 訊號逐步拆解

Ogawa 等人（1990）發現脫氧血紅蛋白的順磁性可作內源對比劑。
神經活動上升時，局部血流增加幅度超過耗氧增加，脫氧血紅蛋白濃度下降，磁共振訊號上升。
訊號峰值約在刺激後五至六秒，之後回落甚至低於基線。
因此 fMRI 的時間解析受血管反應限制，事件次序推論要非常小心。
血管反應亦受年齡、藥物、咖啡因與疾病影響，組間比較可能混淆神經與血管差異。

Ogawa et al. (1990) discovered that the paramagnetism of deoxyhaemoglobin can serve as an endogenous contrast agent. When neural activity rises, the increase in local blood flow exceeds the increase in oxygen consumption, deoxyhaemoglobin concentration falls, and the magnetic resonance signal rises. The signal peaks about five to six seconds after the stimulus, then falls back and may even go below baseline. Therefore fMRI's temporal resolution is limited by the vascular response, and inferences about event order must be very careful. The vascular response is also affected by age, medication, caffeine and illness, so between-group comparisons may confound neural and vascular differences.


## Deep Dive 2：MVPA 的正確讀法

MVPA 用多體素模式訓練分類器，再以交叉驗證測試未見數據。
成功解碼表示模式攜帶可區分資訊，即使平均活動無差異。
陷阱包括：數據洩漏、分類器利用頭動或眼動偽影、把解碼準確率誤讀為表徵強度、忽略類別基率。
報告應包括交叉驗證方式、機會水平、置信區間、搜尋燈或全腦分析範圍。
表徵相似性分析進一步比較模式幾何與行為或模型幾何，Kriegeskorte 等人（2008）奠定其框架。

MVPA uses multi-voxel patterns to train a classifier, then uses cross-validation to test on unseen data. Successful decoding means the pattern carries discriminable information, even if mean activity does not differ. Traps include: data leakage, the classifier exploiting head-motion or eye-movement artefacts, misreading decoding accuracy as representational strength, and ignoring category base rates. Reports should include the cross-validation method, chance level, confidence interval, and whether the analysis scope is searchlight or whole-brain. Representational similarity analysis further compares pattern geometry with behavioural or model geometry; Kriegeskorte et al. (2008) established its framework.


## Deep Dive 3：靜息態與網絡推論

Biswal 等人（1995）發現休息時左右運動皮層訊號低頻波動相關，開啟靜息態研究。
Raichle 等人（2001）提出預設模式概念。
靜息態優勢是不需任務、適合臨床與兒童；弱點是心理狀態不受控，頭動與生理噪聲影響大。
功能連接是統計依賴，不是解剖連接，也不是因果方向。
把連接差異直接說成「迴路損壞」需要額外證據。

Biswal et al. (1995) found that at rest, low-frequency fluctuations in left and right motor cortex signals were correlated, opening up resting-state research. Raichle et al. (2001) proposed the default mode concept. The advantage of resting state is that no task is needed and it suits clinical populations and children; the weakness is that mental state is uncontrolled, and head motion and physiological noise have large effects. Functional connectivity is statistical dependence, not anatomical connectivity, nor causal direction. Calling a connectivity difference directly "circuit damage" requires additional evidence.


## Deep Dive 4：功效、效應量與可重現性

Button 等人（2013）綜合指出，神經科學研究中位功效偏低。
低功效有三重後果：真效應易漏檢、顯著結果效應量被高估、發現為真概率下降。
Open Science Collaboration（2015）在心理學重現研究中顯示，顯著結果重現率有限，效應量平均縮小。
改進方法包括更大樣本、多中心合作、預註冊、報告所有條件、共享數據。
研討時不要只問 p 值，要問效應多大、不確定性多寬、樣本是否足夠。

Button et al. (2013) synthesised evidence that median power in neuroscience research is low. Low power has three consequences: true effects are easily missed, effect sizes of significant results are overestimated, and the probability that a finding is true decreases. The Open Science Collaboration (2015), in psychology replication research, showed that the replication rate of significant results was limited and effect sizes shrank on average. Improvements include larger samples, multi-centre collaboration, preregistration, reporting all conditions, and sharing data. In seminar discussion, do not only ask about the p value; ask how large the effect is, how wide the uncertainty is, and whether the sample is sufficient.


## Deep Dive 5：從相關到因果的工具箱

相關證據：fMRI、EEG、靜息態連接。
干擾證據：TMS 暫時抑制或興奮皮層，觀察行為改變。
損傷證據：中風或手術病人顯示某結構必要性，但有重組與斷連混淆。
藥理證據：受體拮抗或激動改變表現，但全身效應需控制。
最強結論來自匯聚：同一迴路在相關、干擾、損傷與行為層面一致。
單一方法再精美，也只能回答它能回答的那部分問題。

Correlational evidence: fMRI, EEG and resting-state connectivity. Interference evidence: TMS temporarily suppresses or excites cortex, and behavioural change is observed. Lesion evidence: stroke or surgical patients show the necessity of a structure, but there are confounds of reorganisation and disconnection. Pharmacological evidence: receptor antagonism or agonism changes performance, but systemic effects need control. The strongest conclusions come from convergence: the same circuit is consistent across correlational, interference, lesion and behavioural levels. However elegant a single method is, it can only answer the part of the question that it is able to answer.


## 詳解 / Solutions

### 詳解 1
BOLD 基礎見 Deep Dive 1。它量度血氧與血流的血管反應，間接、延遲、受血管因素影響。神經放電可在毫秒尺度變化，BOLD 在秒尺度；興奮與抑制活動都可能增加代謝需求，訊號上升不自動等於興奮輸出增加。

For the basis of BOLD, see Deep Dive 1. It measures the vascular response of blood oxygen and blood flow, indirectly, with delay, and affected by vascular factors. Neural firing can change on a millisecond scale, whereas BOLD is on a second scale; both excitatory and inhibitory activity may increase metabolic demand, so a signal increase does not automatically mean increased excitatory output.


### 詳解 2
神經適配指重複或持續刺激使神經反應減弱。fMRI 重複抑制常用來推斷神經元群體對某特徵的選擇性：若改變特徵後反應恢復，表示群體能區分兩者。限制是抑制也可能來自預期、注意或血管適應，需要控制刺激概率與任務。

Neural adaptation refers to repeated or sustained stimulation weakening the neural response. fMRI repetition suppression is often used to infer a neuronal population's selectivity for a feature: if the response recovers after the feature is changed, the population can distinguish the two. The limitation is that suppression may also come from expectation, attention or vascular adaptation, so stimulus probability and task need to be controlled.


### 詳解 3
靜息態功能連接通常計算腦區時間序列的相關，經頭動與生理噪聲處理後構建網絡。DMN 包括內側前額葉、後扣帶與頂下小葉等，與自我參照、回憶、未來想像與心智遊移相關，專注外在任務時多受抑。它不是「休息中心」，而是內在導向加工網絡。

Resting-state functional connectivity usually calculates correlations among brain-region time series, and builds networks after handling head motion and physiological noise. The DMN includes medial prefrontal cortex, posterior cingulate and inferior parietal lobule, among others, and is related to self-reference, recall, imagining the future and mind-wandering; it is mostly suppressed during focused external tasks. It is not a "rest centre", but an internally oriented processing network.


### 詳解 4
MVPA 利用空間模式資訊，能偵測平均量相同但模式不同的表徵，適合研究內容表徵。限制：解碼成功不證明大腦使用該資訊；分類器可能利用偽影；準確率受信噪比與體素選擇影響，不能直接比較腦區重要性。需要交叉驗證與行為連接。

MVPA uses spatial pattern information and can detect representations whose mean magnitude is the same but whose patterns differ, making it suitable for studying content representation. Limitations: successful decoding does not prove the brain uses that information; the classifier may exploit artefacts; accuracy is affected by signal-to-noise ratio and voxel selection, so brain-region importance cannot be directly compared. Cross-validation and a link to behaviour are needed.


### 詳解 5
任何「神經商數」都要通過效度檢驗：量度是否可靠、是否預測真實認知與生活功能、是否超越廉價行為測驗、不同群體是否公平、商業宣稱是否有獨立驗證。腦訊號看起來客觀，不代表量度有效；這正是神經偏見的來源。

Any "neuro-quotient" must pass validity tests: whether the measure is reliable, whether it predicts real cognition and everyday functioning, whether it goes beyond cheap behavioural tests, whether it is fair across different groups, and whether commercial claims have independent validation. A brain signal looking objective does not mean the measure is valid; this is precisely the source of neuro-bias.


### 詳解 6
神經反饋讓參與者即時看見自身腦訊號並學習調節，理論上可訓練目標迴路。證據混合，許多研究樣本小、對照不足。嚴格設計需假反饋或 yoked 對照、雙盲、預先界定主要結果、檢查調節是否真的發生及能否遷移到行為。沒有這些，改善可能來自期望與練習。

Neurofeedback lets participants see their own brain signal in real time and learn to regulate it, and in theory can train a target circuit. The evidence is mixed, and many studies have small samples and inadequate controls. A rigorous design needs sham feedback or a yoked control, double-blinding, a pre-specified primary outcome, and checks on whether regulation really occurred and whether it transfers to behaviour. Without these, improvement may come from expectation and practice.


### 詳解 7
TMS 以磁脈衝在皮層誘發電流，暫時干擾或調節活動；若干擾某區使特定行為變差，支持該區在該時間窗的必要性。限制包括深度有限、空間擴散、感覺副作用、個體差異與安全篩查。它提供因果線索，但不是完整機制證明。

TMS uses magnetic pulses to induce current in cortex, temporarily interfering with or modulating activity; if interfering with a region worsens a specific behaviour, this supports that region's necessity in that time window. Limitations include limited depth, spatial spread, sensory side effects, individual differences and safety screening. It provides causal clues, but is not complete proof of mechanism.


### 詳解 8
超掃描同時記錄互動雙方腦活動，研究同步與社會互動。陷阱是共同刺激也會造成同步，不等於心靈感應或真互動機制。需要真互動與偽配對對照、行為同步量度、時間滯後分析，並區分感官共同輸入與社會耦合。

Hyperscanning simultaneously records the brain activity of both parties in an interaction, studying synchrony and social interaction. The trap is that common stimuli also cause synchrony, which is not the same as telepathy or a genuine interaction mechanism. True-interaction and pseudo-pairing controls, measures of behavioural synchrony, and time-lag analyses are needed, and common sensory input must be distinguished from social coupling.


### 詳解 9
Weisberg 等人（2008）發現，加入無關神經科學解釋會提高人們對弱解釋的接受度。媒體常見錯誤包括把相關說成因果、把群體平均說成個人診斷、用腦圖代替效應量、忽略樣本限制。研討課要練習把標題改寫成證據能支持的版本。

Weisberg et al. (2008) found that adding irrelevant neuroscience explanations increases people's acceptance of weak explanations. Common media errors include describing correlation as causation, describing group averages as individual diagnosis, using brain maps instead of effect sizes, and ignoring sample limitations. The seminar should practise rewriting headlines into versions the evidence can support.


### 詳解 10
道德判斷研究可用道德兩難、公平分配或傷害意圖判斷任務，對照非道德困難判斷，控制情緒喚起、閱讀難度與反應時間。fMRI 定位網絡，EEG 看時間進程，TMS 干擾候選區檢驗因果。結論要限於任務所操作化的道德面向，不能宣稱找到「道德中心」。

Moral judgement research can use moral dilemmas, fair allocation or harm-intention judgement tasks, with non-moral difficult judgements as controls, controlling emotional arousal, reading difficulty and reaction time. fMRI localises networks, EEG examines the time course, and TMS interferes with candidate regions to test causality. Conclusions must be limited to the aspect of morality operationalised by the task; one cannot claim to have found a "moral centre".


## 補充筆記：研討論文審問清單

### 問題與理論
- 作者要區分的理論是甚麼？
  What are the theories the author wants to distinguish?
- 預測是否在數據前已清楚？
  Were the predictions clear before the data?
- 結果有否同時支持多個理論？
  Do the results support multiple theories at the same time?

### 設計
- 對照條件差在哪裡？
  Where do the control conditions differ?
- 任務難度、注意與動機是否匹配？
  Are task difficulty, attention and motivation matched?
- 刺激材料是否代表目標概念？
  Do the stimulus materials represent the target concept?

### 樣本
- 人數、年齡、性別、文化與健康狀況？
  Number of people, age, sex, culture and health status?
- 排除標準是否製造偏差？
  Do the exclusion criteria create bias?
- 結論句是否超出樣本？
  Do the concluding sentences go beyond the sample?

### 分析
- 預處理與統計選擇是否報告完整？
  Are preprocessing and statistical choices reported completely?
- 多重比較如何校正？
  How are multiple comparisons corrected?
- 效應量與置信區間是多少？
  What are the effect size and confidence interval?
- 有否數據洩漏或循環分析？
  Is there data leakage or circular analysis?

### 解釋
- 相關被說成因果了嗎？
  Has correlation been described as causation?
- 反向推論有行為證據嗎？
  Does reverse inference have behavioural evidence?
- 替代解釋被排除還是被忽略？
  Have alternative explanations been ruled out or ignored?
- 臨床或教育含義是否超出證據？
  Do the clinical or educational implications go beyond the evidence?

## 補充筆記：方法速查表

| 方法 | 訊號 | 空間 | 時間 | 因果力 |
|---|---|---|---|---|
| fMRI | 血氧 | 毫米級 | 秒級 | 弱 |
| EEG | 電位 | 差 | 毫秒級 | 弱 |
| MEG | 磁場 | 中等 | 毫秒級 | 弱 |
| PET | 放射示蹤 | 毫米至厘米 | 分鐘級 | 弱 |
| TMS | 干擾效應 | 厘米級 | 毫秒至分鐘 | 中等 |
| 損傷研究 | 行為缺陷 | 依病灶 | 不適用 | 中等 |
| 顱內記錄 | 局部電活動 | 精細但稀疏 | 毫秒級 | 中等 |

## 常見誤解澄清

- **誤解：** 腦圖彩色區域就是思想位置。
  **澄清：** 彩色是統計閾值結果，取決於對照與校正。
  **Misconception:** the coloured regions on a brain map are the location of a thought. **Clarification:** the colour is the result of a statistical threshold, and depends on the contrast and correction.
- **誤解：** 解碼成功等於讀心。
  **澄清：** 解碼限於訓練過的類別與受控情境。
  **Misconception:** successful decoding equals mind-reading. **Clarification:** decoding is limited to trained categories and controlled situations.
- **誤解：** 靜息態就是腦在休息。
  **澄清：** 休息時內在加工活躍，狀態亦不受控。
  **Misconception:** resting state means the brain is resting. **Clarification:** internal processing is active during rest, and the state is also uncontrolled.
- **誤解：** 樣本偏差只是政治正確議題。
  **澄清：** 它直接決定結論能泛化到誰。
  **Misconception:** sample bias is only a political-correctness issue. **Clarification:** it directly determines to whom conclusions can generalise.
- **誤解：** 預註冊會扼殺探索。
  **澄清：** 探索仍可做，只是要標明探索性分析。
  **Misconception:** preregistration will stifle exploration. **Clarification:** exploration can still be done; exploratory analyses simply need to be labelled as such.
- **誤解：** 顯著就等於重要。
  **澄清：** 重要性看效應量、後果與可重現性。
  **Misconception:** significance equals importance. **Clarification:** importance depends on effect size, consequences and reproducibility.

## 補充筆記：如何做研討報告

一份好的研討報告有固定骨架，聽眾能在十分鐘內跟上推理。

A good seminar report has a fixed skeleton, so the audience can follow the reasoning within ten minutes.


### 開場兩分鐘
- 一句話說研究問題。
  State the research question in one sentence.
- 一句話說為何重要。
  Say in one sentence why it matters.
- 一句話說作者的主要發現。
  State the author's main finding in one sentence.
- 預告你將質疑哪一環。
  Preview which link you will question.

### 方法三分鐘
- 參與者是誰、有多少。
  Who the participants are and how many there are.
- 任務與對照條件。
  The task and control conditions.
- 量度訊號與主要分析。
  The measured signal and main analysis.
- 用圖重畫設計，不要照讀投影片。
  Redraw the design with a figure; do not read the slides aloud.

### 結果兩分鐘
- 先報效應量與不確定性，再報顯著性。
  Report effect size and uncertainty first, then significance.
- 指出哪個結果真正區分理論。
  Point out which result genuinely distinguishes the theories.
- 指出哪個結果只是附帶或探索性。
  Point out which result is only incidental or exploratory.

### 批評兩分鐘
- 選最重要的一個弱點深入講。
  Choose the most important weakness and discuss it in depth.
- 提出替代解釋與檢驗方法。
  Propose an alternative explanation and a way to test it.
- 說明若你重做研究會改甚麼。
  Explain what you would change if you redid the study.

### 結尾一分鐘
- 結論能走多遠、不能走多遠。
  How far the conclusion can go, and how far it cannot.
- 對理論或臨床的實際含義。
  The practical implications for theory or clinical practice.
- 留一個可討論的問題給全班。
  Leave one discussable question for the whole class.

## 補充筆記：統計詞彙速查

- **體素：** 三維影像的最小單位，類似像素的立體版。
  **Voxel:** the smallest unit of a three-dimensional image, analogous to a three-dimensional version of a pixel.
- **閾值：** 判定顯著的門檻，影響腦圖大小。
  **Threshold:** the cut-off for judging significance, which affects the size of the brain map.
- **簇校正：** 以連續體素簇大小控制假陽性。
  **Cluster correction:** controlling false positives by the size of contiguous voxel clusters.
- **感興趣區：** 事先界定的腦區，避免全腦多重比較。
  **Region of interest:** a brain region defined in advance, avoiding whole-brain multiple comparisons.
- **循環分析：** 用同一數據選區又檢驗，誇大效應。
  **Circular analysis:** using the same data to select a region and to test it, exaggerating the effect.
- **交叉驗證：** 訓練與測試數據分開，評估解碼泛化。
  **Cross-validation:** separating training and test data to evaluate decoding generalisation.
- **置換檢驗：** 打亂標籤建立虛無分佈。
  **Permutation test:** shuffling labels to build a null distribution.
- **貝葉斯因子：** 比較兩假設相對證據強度。
  **Bayes factor:** comparing the relative strength of evidence for two hypotheses.
- **功效分析：** 設計階段估計所需樣本量。
  **Power analysis:** estimating the required sample size at the design stage.
- **效應量：** 差異大小的標準化量度。
  **Effect size:** a standardised measure of the size of a difference.

## 寫作練習：改寫過度宣稱

練習把以下標題式宣稱改成證據能支持的版本：

Practise rewriting the following headline-style claims into versions the evidence can support:

- 原宣稱：科學家找到愛情腦區。
  改寫方向：某任務下，特定網絡活動與自報親密感相關，樣本為年輕情侶。
  Original claim: scientists have found the love brain region. Rewriting direction: under a certain task, activity in a specific network is related to self-reported intimacy, in a sample of young couples.
- 原宣稱：腦掃描可診斷抑鬱。
  改寫方向：群體平均差異存在，個人分類準確率尚未達臨床標準。
  Original claim: a brain scan can diagnose depression. Rewriting direction: group-average differences exist, but individual classification accuracy has not yet reached clinical standards.
- 原宣稱：訓練遊戲令大腦年輕十歲。
  改寫方向：訓練改善任務表現，遷移到日常生活功能的證據有限。
  Original claim: a training game makes the brain ten years younger. Rewriting direction: training improves task performance, but evidence of transfer to everyday functioning is limited.
- 原宣稱：雙語者大腦更強。
  改寫方向：特定控制任務表現與網絡招募有差異，取決於語言經驗。
  Original claim: bilinguals have stronger brains. Rewriting direction: performance on specific control tasks and network recruitment differ, depending on language experience.

改寫原則：

Rewriting principles:

- 寫明樣本與任務。
  State the sample and task clearly.
- 用相關語言描述相關證據。
  Use correlational language to describe correlational evidence.
- 報效應大小，不只報顯著。
  Report effect size, not only significance.
- 說明未檢驗的範圍。
  Explain the scope that has not been tested.


## 一頁總結 / One-Page Summary

- 方法選擇由問題決定：位置、時序、因果、機制各有工具。
  Method choice is determined by the question: location, timing, causation and mechanism each have their tools.
- BOLD 是血管訊號，間接而延遲，不是放電本身。
  BOLD is a vascular signal, indirect and delayed, not firing itself.
- 功能在網絡中實現，節點有偏好但不是中心。
  Function is realised in networks; nodes have preferences but are not centres.
- 編碼與解碼方向不同；解碼成功證明資訊存在，不證明使用。
  Encoding and decoding are different directions; successful decoding proves information exists, not that it is used.
- WEIRD 樣本限制泛化，Henrich 等人（2010）是必讀警告。
  WEIRD samples limit generalisation; Henrich et al. (2010) is a must-read warning.
- 低功效誇大效應，Button 等人（2013）說明其後果。
  Low power exaggerates effects; Button et al. (2013) explain its consequences.
- 預註冊、開放數據與效應量報告是品質控制。
  Preregistration, open data and effect-size reporting are quality control.
- 臨床轉化要過分析效度、臨床效度、臨床效用三關。
  Clinical translation must pass three hurdles: analytical validity, clinical validity and clinical utility.
- 神經解釋不自動更科學，Weisberg 等人（2008）證明偏見存在。
  Neuroscience explanations are not automatically more scientific; Weisberg et al. (2008) proved that bias exists.
- 研討技能：先給最強版本，再找最脆弱一環。
  Seminar skill: first give the strongest version, then find the most fragile link.

## 延伸閱讀 / Further Reading

- Biswal, B., et al. (1995). Functional connectivity in the motor cortex. *Magnetic Resonance in Medicine, 34*, 537–541.
- Button, K. S., et al. (2013). Power failure. *Nature Reviews Neuroscience, 14*, 365–376.
- Chalmers, D. J. (1995). Facing up to the problem of consciousness. *Journal of Consciousness Studies, 2*, 200–219.
- Dehaene, S., & Changeux, J.-P. (2011). Experimental and theoretical approaches to conscious processing. *Neuron, 70*, 200–227.
- Haxby, J. V., et al. (2001). Distributed and overlapping representations. *Science, 293*, 2425–2430.
- Henrich, J., Heine, S. J., & Norenzayan, A. (2010). The weirdest people in the world? *Behavioral and Brain Sciences, 33*, 61–83.
- Kamitani, Y., & Tong, F. (2005). Decoding the visual and subjective contents. *Nature Neuroscience, 8*, 679–685.
- Kriegeskorte, N., Mur, M., & Bandettini, P. (2008). Representational similarity analysis. *Frontiers in Systems Neuroscience, 2*, 4.
- Menon, V. (2011). Large-scale brain networks. *Trends in Cognitive Sciences, 15*, 483–506.
- Ogawa, S., et al. (1990). Oxygenation-sensitive contrast. *Magnetic Resonance in Medicine, 14*, 68–78.
- Open Science Collaboration. (2015). Estimating the reproducibility of psychological science. *Science, 349*, aac4716.
- Raichle, M. E., et al. (2001). A default mode of brain function. *PNAS, 98*, 676–682.
- Weisberg, D. S., et al. (2008). The seductive allure of neuroscience explanations. *Journal of Cognitive Neuroscience, 20*, 470–477.
