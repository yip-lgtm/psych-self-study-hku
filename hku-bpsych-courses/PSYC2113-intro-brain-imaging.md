# PSYC2113 — Introduction to Brain Imaging 腦成像導論

> HKU BPSych，6 學分，先修 PSYC1001 與 PSYC1004，授課 Dr. S. H. Cheung。本科訓練讀者判斷一幅腦圖到底證明了甚麼、沒有證明甚麼。

> HKU BPSych, 6 credits, prerequisites PSYC1001 and PSYC1004, taught by Dr. S. H. Cheung. This course trains readers to judge what a brain image actually proves and what it does not prove.

## 課程導讀

腦成像的誘惑在於圖片看似直接：哪裡亮起，哪裡就是思想所在。事實上每種技術量度的都是代理訊號，血氧、電位、磁場或水分子擴散，距離神經計算都有數步推論。本科的核心技能是追蹤這條推論鏈，指出每一步的假設與誤差，於是既能欣賞技術的力量，也不被彩色圖片催眠。

The temptation of brain imaging lies in how direct the pictures seem: wherever lights up is where the thought is. In fact, every technique measures a proxy signal — blood oxygen, electrical potential, magnetic field, or water-molecule diffusion — each several inferential steps away from neural computation. The core skill of this course is to trace that chain of inference and identify the assumptions and errors at each step, so that one can both appreciate the power of the techniques and not be hypnotised by colourful pictures.

第二條主線是權衡。功能磁振造影空間解像度佳而時間遲緩，腦電圖時間精確而空間模糊，擴散成像描繪白質方向卻不能證明解剖連接。沒有最佳技術，只有對問題最合適的技術；多模態結合的價值正在於讓不同誤差互相制衡。

The second main thread is trade-offs. Functional magnetic resonance imaging has good spatial resolution but is slow in time; electroencephalography is precise in time but blurred in space; diffusion imaging depicts white-matter direction but cannot prove anatomical connection. There is no best technique, only the technique most suited to the question; the value of multimodal combination lies precisely in letting different errors constrain one another.

本教材的閱讀方法不是背誦名詞，而是追蹤三件事：第一，某個主張用甚麼機制解釋現象；第二，證據來自甚麼設計、效應有多大、能否複製；第三，結論的邊界在哪裡，甚麼情況下會失效。心理學與神經科學的許多爭議，表面上是理論之爭，實際上是測量層次之爭：基因、迴路、認知、行為與社會情境各自提供一部分真實圖像，任何單一層次都不足以壟斷解釋。讀者應把每個模型都當作可檢驗的地圖，而不是標籤；地圖有用，正因為它簡化，但簡化同時必然遺漏細節。

The way to read this material is not to memorise terms, but to track three things: first, by what mechanism a claim explains a phenomenon; second, from what design the evidence comes, how large the effect is, and whether it can be replicated; third, where the boundary of the conclusion lies and under what conditions it would fail. Many controversies in psychology and neuroscience are superficially disputes about theory but are actually disputes about levels of measurement: genes, circuits, cognition, behaviour, and social context each provide part of the true picture, and no single level is enough to monopolise explanation. Readers should treat every model as a testable map rather than a label; a map is useful precisely because it simplifies, but simplification necessarily also omits detail.

學習時建議先讀核心心智模型，建立骨架；再讀根本分歧，理解為何專家仍未達成共識；最後用深度問題自我測試，能否在不看詳解的情況下，說出機制、證據與反例。考試與研究設計同樣重視這種能力：給定一個新情境，能否預測結果、指出混淆變項，並提出可行的驗證方法。

When studying, it is recommended first to read the core mental models to build the skeleton; then to read the fundamental disagreements to understand why experts have still not reached consensus; and finally to test oneself with the deep questions — whether, without looking at the detailed solutions, one can state the mechanism, the evidence, and the counterexamples. Examinations and research design value the same ability equally: given a new situation, can one predict the result, point out confounding variables, and propose a feasible way to verify it?

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| 中文概念 | English | 一句話定義 |
|---|---|---|
| 血氧水平依賴訊號 | blood-oxygen-level-dependent signal | 由含氧與脫氧血紅蛋白比例決定的磁振對比 |
| 血流動力反應函數 | haemodynamic response function | 刺激後血氧訊號隨時間變化的形狀 |
| 神經血管耦合 | neurovascular coupling | 神經活動引發局部血流增加的過程 |
| 一般線性模型 | general linear model | 以設計矩陣解釋訊號變異的統計框架 |
| 多重比較校正 | multiple comparisons correction | 控制大量檢驗下假陽性的程序 |
| 反向推論 | reverse inference | 由腦區活化反推心理過程的邏輯跳躍 |
| 事件相關電位 | event-related potential | 與刺激時間鎖定的平均腦電反應 |
| 體積傳導 | volume conduction | 電流經頭皮擴散造成空間模糊 |
| 分數各向異性 | fractional anisotropy | 水分子擴散方向性強弱的指標 |
| 纖維追蹤 | tractography | 由擴散方向數學重建白質路徑的方法 |
| 靜息態功能連接 | resting-state functional connectivity | 休息時腦區訊號的相關結構 |
| 預設模式網絡 | default mode network | 內省與走神時較活躍的網絡 |
| 多變量模式分析 | multivariate pattern analysis | 以分散模式解碼心理狀態的方法 |
| 預先註冊 | preregistration | 收集數據前公開假設與分析計劃 |

## 五個核心心智模型

以下五個模型構成全科骨架。每個模型都按同一邏輯展開：核心主張、運作機制、關鍵證據、應用含義與常見誤解。這種平行結構方便比較，也提醒讀者：模型的價值不在於名稱動聽，而在於它能否作出有風險的預測。

The following five models form the skeleton of the whole course. Each model unfolds according to the same logic: core claim, operating mechanism, key evidence, applied implications, and common misconception. This parallel structure makes comparison convenient and also reminds readers that a model's value does not lie in an attractive name, but in whether it can make risky predictions.

### 1. 血氧訊號：神經活動的血管代理

**代表學者與年份**：Seiji Ogawa 等（1990）；Kenneth Kwong 等（1992）；Peter Bandettini 等（1992）

**Representative scholars and years**: Seiji Ogawa et al. (1990); Kenneth Kwong et al. (1992); Peter Bandettini et al. (1992)

**核心主張**：功能磁振造影量度的不是放電，而是血流過度補償造成的脫氧血紅蛋白稀釋；訊號遲緩且受血管狀態影響。

**Core claim**: Functional magnetic resonance imaging does not measure firing, but the dilution of deoxyhaemoglobin caused by the overcompensation of blood flow; the signal is slow and is affected by vascular state.

**運作機制**：

**Operating mechanism**:

- 脫氧血紅蛋白具順磁性，干擾局部磁場；含氧血紅蛋白近似組織。
  Deoxyhaemoglobin is paramagnetic and disturbs the local magnetic field; oxyhaemoglobin approximates tissue.
- 神經活動經星形膠質細胞鈣訊號、一氧化氮與前列腺素引發血管舒張。
  Neural activity triggers vasodilation through astrocyte calcium signalling, nitric oxide, and prostaglandins.
- 腦血流增幅大於氧消耗增幅，脫氧血紅蛋白被沖走，訊號上升。
  The increase in cerebral blood flow is greater than the increase in oxygen consumption, deoxyhaemoglobin is washed away, and the signal rises.
- 血流動力反應在刺激後約四至六秒達峰，腦區與個體差異明顯。
  The haemodynamic response peaks about four to six seconds after the stimulus, with marked differences across brain regions and individuals.

**關鍵證據與數字**：

**Key evidence and numbers**:

- 三特斯拉下訊號改變約百分之一至五，七特斯拉約百分之二至十。
  At three tesla the signal change is about one to five percent; at seven tesla about two to ten percent.
- 空間解像度約二至三毫米，時間解像度約一至兩秒。
  Spatial resolution is about two to three millimetres, and temporal resolution about one to two seconds.
- 視覺區達峰約四秒，運動區約五秒，前額葉約六秒。
  The visual region peaks at about four seconds, the motor region at about five seconds, and the prefrontal lobe at about six seconds.
- 血管病變可造成竊血效應，使訊號反常升高。
  Vascular lesions can cause a steal effect, making the signal rise abnormally.

**應用含義**：解讀活化圖必須同時考慮血管健康、藥物與年齡，臨床人群的耦合差異可偽裝成神經差異。

**Applied implications**: Interpreting activation maps must take vascular health, medication, and age into account at the same time; coupling differences in clinical populations can masquerade as neural differences.

**常見誤解**：亮起不等於該區在思考。訊號是血管代理，抑制性活動同樣耗能並可產生訊號。

**Common misconception**: Lighting up does not mean that region is thinking. The signal is a vascular proxy; inhibitory activity also consumes energy and can produce a signal.

**小結**：先問訊號的生理來源，再問心理含義。

**Summary**: Ask first about the physiological source of the signal, then about its psychological meaning.

### 2. 實驗設計與一般線性模型

**代表學者與年份**：Karl Friston 等（1994）；Rik Henson（2007）；Russell Poldrack 等（2017）

**Representative scholars and years**: Karl Friston et al. (1994); Rik Henson (2007); Russell Poldrack et al. (2017)

**核心主張**：設計決定可回答的問題：區組設計檢測力高，事件相關設計能分離試次，統計模型則把預期反應與噪聲分開。

**Core claim**: Design determines the questions that can be answered: block designs have high detection power, event-related designs can separate trials, and statistical models separate the expected response from noise.

**運作機制**：

**Operating mechanism**:

- 一般線性模型以設計矩陣預測訊號，係數代表條件效應，殘差代表未解釋變異。
  The general linear model predicts the signal with a design matrix; coefficients represent condition effects and residuals represent unexplained variation.
- 區組設計累積訊號，適合定位；事件相關設計隨機化試次，適合認知歷程分離。
  Block designs accumulate signal and are suited to localisation; event-related designs randomise trials and are suited to separating cognitive processes.
- 頭動、生理噪聲與掃描漂移是主要混淆，須在預處理與模型中處理。
  Head motion, physiological noise, and scanner drift are the main confounds and must be handled in preprocessing and in the model.
- 五萬個體素逐一檢驗必然產生大量假陽性，須作全腦校正。
  Testing fifty thousand voxels one by one inevitably produces many false positives, so whole-brain correction is required.

**關鍵證據與數字**：

**Key evidence and numbers**:

- 未校正門檻下約二千五百個體素可因機會達顯著。
  At an uncorrected threshold, about two thousand five hundred voxels can reach significance by chance.
- 典型認知任務效應量約零點三至一點零。
  The effect size of typical cognitive tasks is about 0.3 to 1.0.
- 個體差異研究需要較大樣本，早期小樣本研究效應普遍高估。
  Individual-differences research needs larger samples; effect sizes in early small-sample studies were generally overestimated.
- Eklund、Nichols 與 Knutsson（2016）顯示部分叢集推論假陽性率嚴重膨脹。
  Eklund, Nichols, and Knutsson (2016) showed that the false-positive rate of some cluster inference was severely inflated.

**應用含義**：讀論文先看設計、樣本、校正方法與效應量，最後才看活化圖；順序顛倒正是被圖片誤導的開始。

**Applied implications**: When reading a paper, look first at the design, sample, correction method, and effect size, and only last at the activation map; reversing the order is precisely where being misled by pictures begins.

**常見誤解**：顯著的彩色斑塊不等於效應大。門檻選擇能大幅改變圖的外觀，必須報告未閾值化效應圖。

**Common misconception**: A significant coloured blob does not mean the effect is large. Threshold choice can greatly change the appearance of the map, so unthresholded effect maps must be reported.

**小結**：統計紀律是腦成像的半壁江山。

**Summary**: Statistical discipline is half the battle in brain imaging.

### 3. 結構磁振造影與形態測量

**代表學者與年份**：Terry Jernigan 等（2001）；Jay Giedd 等（1999）；Anders Dale 等（1999）

**Representative scholars and years**: Terry Jernigan et al. (2001); Jay Giedd et al. (1999); Anders Dale et al. (1999)

**核心主張**：結構影像量度灰質體積、皮層厚度與表面積的發展與疾病軌跡，但體積差異的細胞含義並不單一。

**Core claim**: Structural imaging measures the developmental and disease trajectories of grey-matter volume, cortical thickness, and surface area, but the cellular meaning of volume differences is not unitary.

**運作機制**：

**Operating mechanism**:

- 縱向弛豫加權影像以約一毫米體素描繪解剖，分割為灰質、白質與腦脊液。
  Longitudinal-relaxation-weighted imaging depicts anatomy with voxels of about one millimetre and segments it into grey matter, white matter, and cerebrospinal fluid.
- 體素形態測量比較局部灰質密度，表面形態測量分開厚度與面積，兩者遺傳與發展軌跡不同。
  Voxel-based morphometry compares local grey-matter density, while surface-based morphometry separates thickness from area; the two have different genetic and developmental trajectories.
- 縱向設計追蹤同一人變化，消除橫斷面世代混淆。
  Longitudinal designs track change within the same person, eliminating cross-sectional cohort confounds.
- 皮層表面積約十一至十二歲達峰，厚度約七至九歲達峰。
  Cortical surface area peaks at about eleven to twelve years of age, and thickness at about seven to nine years.

**關鍵證據與數字**：

**Key evidence and numbers**:

- 精神分裂症灰質差異效應量約零點五至零點八。
  The effect size of grey-matter differences in schizophrenia is about 0.5 to 0.8.
- 創傷後壓力海馬萎縮約每年百分之一至二，惟因果方向有爭議。
  In post-traumatic stress, hippocampal atrophy is about one to two percent per year, although the causal direction is disputed.
- 擴散分數各向異性在三十歲後約每年下降百分之零點五。
  Diffusion fractional anisotropy declines by about 0.5 percent per year after age thirty.

**應用含義**：結構差異適合作群體研究與軌跡監測，單人診斷價值有限，因為正常變異範圍寬闊。

**Applied implications**: Structural differences are suited to group research and trajectory monitoring; their value for individual diagnosis is limited because the range of normal variation is wide.

**常見誤解**：腦區較大不等於功能較強。修剪使體積下降同時效率上升，發展就是反例。

**Common misconception**: A larger brain region does not mean stronger function. Pruning makes volume fall while efficiency rises; development is the counterexample.

**小結**：形態是歷史的沉積，不是功能的直接讀數。

**Summary**: Morphology is the sediment of history, not a direct readout of function.

### 4. 腦電圖與腦磁圖：毫秒級時間解像度

**代表學者與年份**：Hans Berger（1929）；David Cohen（1968）；Steven Luck（2014）

**Representative scholars and years**: Hans Berger (1929); David Cohen (1968); Steven Luck (2014)

**核心主張**：腦電與腦磁直接量度突觸後電流的時間進程，能分辨認知歷程的先後，卻難以精確定位來源。

**Core claim**: Electroencephalography and magnetoencephalography directly measure the time course of postsynaptic currents and can distinguish the order of cognitive processes, yet have difficulty localising sources precisely.

**運作機制**：

**Operating mechanism**:

- 頭皮電位主要來自錐體細胞樹突的同步突觸後電位，經體積傳導擴散模糊。
  Scalp potentials come mainly from synchronous postsynaptic potentials in the dendrites of pyramidal cells, blurred as they spread through volume conduction.
- 事件相關電位以刺激鎖定平均提取成分，反映注意、語義與衝突監測等歷程。
  Event-related potentials extract components by stimulus-locked averaging, reflecting processes such as attention, semantics, and conflict monitoring.
- 腦磁量度細胞內電流產生的磁場，受組織扭曲較少，空間解像度較佳。
  Magnetoencephalography measures the magnetic fields produced by intracellular currents; it is less distorted by tissue and has better spatial resolution.
- 頻段振盪包括睡眠慢波、記憶相關節律、閒置節律與特徵綁定快波。
  Frequency-band oscillations include sleep slow waves, memory-related rhythms, idling rhythms, and fast waves for feature binding.

**關鍵證據與數字**：

**Key evidence and numbers**:

- 時間解像度約一毫秒，腦電空間解像度約二至三厘米，腦磁約二至三毫米。
  Temporal resolution is about one millisecond; electroencephalographic spatial resolution is about two to three centimetres, and magnetoencephalographic about two to three millimetres.
- 注意相關成分約三百毫秒，語義違例成分約四百毫秒。
  The attention-related component is at about three hundred milliseconds, and the semantic-violation component at about four hundred milliseconds.
- 注意力不足過動症的慢快波比值報告較高，惟診斷價值有限。
  A higher slow-to-fast wave ratio has been reported in attention-deficit hyperactivity disorder, although its diagnostic value is limited.

**應用含義**：研究歷程時序用腦電，研究定位用磁振，兩者結合才能同時回答何時與何處。

**Applied implications**: Use electroencephalography to study process timing and magnetic resonance to study localisation; only combining the two can answer both when and where.

**常見誤解**：腦電波形不是思想的直接錄音。成分標籤是功能假設，同一波形可由多種來源組合產生。

**Common misconception**: An electroencephalographic waveform is not a direct recording of thought. Component labels are functional hypotheses, and the same waveform can be produced by many combinations of sources.

**小結**：時間精度與空間精度是互補而非競爭。

**Summary**: Temporal precision and spatial precision are complementary rather than competing.

### 5. 擴散成像與白質連接

**代表學者與年份**：Denis Le Bihan（1985）；Peter Basser 等（1994）；Heidi Johansen-Berg 與 Timothy Behrens（2013）

**Representative scholars and years**: Denis Le Bihan (1985); Peter Basser et al. (1994); Heidi Johansen-Berg and Timothy Behrens (2013)

**核心主張**：擴散成像由水分子方向推斷白質走向，能描繪大尺度路徑，但流線是數學建構而非解剖纖維本身。

**Core claim**: Diffusion imaging infers white-matter orientation from the direction of water molecules and can depict large-scale pathways, but streamlines are mathematical constructions, not anatomical fibres themselves.

**運作機制**：

**Operating mechanism**:

- 白質中水沿軸突方向擴散快於垂直方向，各向異性反映密度、髓鞘與一致性。
  In white matter, water diffuses faster along the axon direction than perpendicular to it; anisotropy reflects density, myelin, and coherence.
- 張量模型假設每體素單一主方向，交叉纖維處必然失效。
  The tensor model assumes a single principal direction per voxel and inevitably fails where fibres cross.
- 高角解像度與神經突方向模型可分辨多方向與密度。
  High-angular-resolution and neurite-orientation models can resolve multiple directions and density.
- 纖維追蹤沿主方向積分生成流線，誤差隨距離累積。
  Tractography integrates along the principal direction to generate streamlines, and error accumulates with distance.

**關鍵證據與數字**：

**Key evidence and numbers**:

- 分數各向異性正常約零點三至零點八。
  Normal fractional anisotropy is about 0.3 to 0.8.
- 脫髓鞘使其下降約兩至三成，軸突流失下降約一至兩成。
  Demyelination makes it fall by about twenty to thirty percent, and axon loss by about ten to twenty percent.
- 多數白質體素含交叉纖維，單張量模型先天不足。
  Most white-matter voxels contain crossing fibres, so the single-tensor model is inherently inadequate.
- 追蹤的假陽性與假陰性連接可達三至五成。
  False-positive and false-negative connections in tractography can reach thirty to fifty percent.

**應用含義**：手術規劃可用追蹤避開重要通路，但必須結合電刺激驗證，不能把流線當解剖真理。

**Applied implications**: Surgical planning can use tractography to avoid important pathways, but it must be combined with electrical-stimulation verification; streamlines cannot be treated as anatomical truth.

**常見誤解**：分數各向異性下降不等於髓鞘損傷。交叉、密度與方向一致性改變都能造成同樣下降。

**Common misconception**: A fall in fractional anisotropy does not mean myelin damage. Changes in crossing, density, and directional coherence can all cause the same fall.

**小結**：擴散指標是多因一果，解讀必須保留替代解釋。

**Summary**: Diffusion indices are many-causes-to-one-effect; interpretation must preserve alternative explanations.

## 量化表達：把主張寫成可檢驗的形式

公式在心理學中的作用不是裝飾，而是迫使研究者交代變項關係、誤差來源與假設。以下表達均直接對應本科核心問題，讀者應能逐一說明每個符號的操作定義，以及公式成立所需的條件。

The role of formulae in psychology is not decoration, but to force researchers to state variable relationships, sources of error, and assumptions. The following expressions all correspond directly to the core questions of this course; readers should be able to explain, one by one, the operational definition of each symbol and the conditions required for each formula to hold.

$$Y = X\beta + \varepsilon$$

一般線性模型中 $Y$ 是觀測訊號，$X$ 是設計矩陣，$\beta$ 是條件效應，$\varepsilon$ 是殘差。所有活化圖都是對 $\beta$ 的檢驗，設計寫錯，結論全錯。

In the general linear model, $Y$ is the observed signal, $X$ is the design matrix, $\beta$ is the condition effect, and $\varepsilon$ is the residual. All activation maps are tests of $\beta$; if the design is written wrongly, the conclusions are all wrong.

$$\text{FA} = \sqrt{\frac{3}{2}} \frac{\sqrt{(\lambda_1-\bar{\lambda})^2+(\lambda_2-\bar{\lambda})^2+(\lambda_3-\bar{\lambda})^2}}{\sqrt{\lambda_1^2+\lambda_2^2+\lambda_3^2}}$$

分數各向異性由擴散張量三個特徵值 $\lambda$ 計算，介乎零與一。它壓縮多種微結構資訊為單一數字，方便比較也必然遺漏資訊。

Fractional anisotropy is calculated from the three eigenvalues $\lambda$ of the diffusion tensor and lies between zero and one. It compresses many kinds of microstructural information into a single number, which is convenient for comparison and inevitably omits information.

$$P(\text{過程}\mid\text{活化}) = \frac{P(\text{活化}\mid\text{過程})P(\text{過程})}{P(\text{活化})}$$

反向推論的貝葉斯形式：腦區在某過程時活化的概率高，不代表活化時多半是該過程；分母包含該區參與的所有過程。

The Bayesian form of reverse inference: a high probability that a brain region activates during a process does not mean that, when it activates, it is mostly that process; the denominator includes all the processes in which that region participates.

$$t = \frac{\hat{\beta}}{\text{SE}(\hat{\beta})}$$

統計圖的每個體素值是效應估計除以其標準誤。樣本大時微小效應也可顯著，因此必須同時報告效應量。

Each voxel value in a statistical map is the effect estimate divided by its standard error. With a large sample, even a tiny effect can be significant, so effect size must be reported at the same time.

$$\text{SNR} \propto B_0 \cdot V_{\text{voxel}} \cdot \sqrt{N}$$

訊噪比隨磁場強度、體素體積與採樣數上升。提高解像度縮小體素，必然以訊噪比或掃描時間為代價。

Signal-to-noise ratio rises with magnetic field strength, voxel volume, and number of samples. Increasing resolution shrinks voxels and inevitably costs signal-to-noise ratio or scanning time.

## 三個根本分歧

根本分歧不是課堂辯論遊戲，而是證據尚未能裁決、且不同答案會導向不同研究與介入策略的問題。以下每一分歧都先給各方最強論點，再作裁決；裁決不是宣布勝負，而是說明目前證據把天平推向何處，以及甚麼新證據足以改變判斷。

Fundamental disagreements are not classroom debating games, but questions that evidence has not yet been able to decide and where different answers lead to different research and intervention strategies. Each disagreement below first gives the strongest argument of each side, then an adjudication; adjudication is not declaring a winner, but explaining where current evidence pushes the balance and what new evidence would be enough to change the judgement.

### 分歧 1：認知神經科學的洞見還是臨床轉化的過早承諾

**立場甲的最強論點**：肯定論的最強論點是成像已定位語言、視覺與獎勵系統，指導手術、刺激靶點與理論修正；沒有成像，認知模型缺少神經約束。

**Strongest argument for Position A**: The strongest argument of the affirmative view is that imaging has localised language, visual, and reward systems and has guided surgery, stimulation targets, and theory revision; without imaging, cognitive models lack neural constraints.

**立場乙的最強論點**：懷疑論的最強論點是訊號間接、樣本小、分析自由度大，Eklund 等（2016）顯示叢集假陽性膨脹，個體診斷準確率遠未達臨床標準。

**Strongest argument for Position B**: The strongest argument of the sceptical view is that the signal is indirect, samples are small, and analytic degrees of freedom are large; Eklund et al. (2016) showed inflated cluster false positives, and individual diagnostic accuracy is far from clinical standards.

**雙方共享的前提**：

**Premises shared by both sides**:

- 群體層次發現多於個體診斷價值
  Group-level discoveries outweigh individual diagnostic value
- 方法紀律近年大幅改善
  Methodological discipline has improved greatly in recent years
- 臨床轉化需要前瞻驗證
  Clinical translation requires prospective validation

**裁決**：裁決是分工：成像作為理論工具已成熟，作為個體生物標記多數仍未成熟。預先註冊、大樣本與區間估計是轉化門檻。

**Adjudication**: The adjudication is a division of labour: imaging as a theoretical tool is already mature, while as an individual biomarker most of it is still immature. Preregistration, large samples, and interval estimation are the thresholds for translation.

**甚麼證據會改變裁決**：多中心前瞻試驗證明影像標記改變治療決策並改善結果，轉化論將得分。

**What evidence would change the adjudication**: If multicentre prospective trials prove that imaging markers change treatment decisions and improve outcomes, the translation view will gain points.

### 分歧 2：單變量定位還是多變量模式

**立場甲的最強論點**：單變量論的最強論點是可解釋性：某區平均活化上升能連接損傷與刺激證據，建立因果鏈。

**Strongest argument for Position A**: The strongest argument of the univariate view is interpretability: a rise in a region's mean activation can connect lesion and stimulation evidence and build a causal chain.

**立場乙的最強論點**：多變量論的最強論點是資訊分散在模式中，平均值相同的兩種狀態可被解碼器分辨，表徵相似性分析能直接檢驗認知模型。Kriegeskorte 與 Kievit（2013）強調大腦沒有像素，只有模式。

**Strongest argument for Position B**: The strongest argument of the multivariate view is that information is dispersed in patterns; two states with the same mean can be distinguished by a decoder, and representational similarity analysis can test cognitive models directly. Kriegeskorte and Kievit (2013) emphasise that the brain has no pixels, only patterns.

**雙方共享的前提**：

**Premises shared by both sides**:

- 兩者回答不同問題
  The two answer different questions
- 解碼成功不等於理解機制
  Successful decoding does not mean understanding the mechanism
- 過擬合是多變量方法的核心風險
  Overfitting is the core risk of multivariate methods

**裁決**：裁決是互補：單變量問何處參與，多變量問表徵內容。交叉驗證與獨立測試集是多變量結論的入場券。

**Adjudication**: The adjudication is complementarity: the univariate approach asks where participates, the multivariate asks about representational content. Cross-validation and an independent test set are the entry ticket for multivariate conclusions.

**甚麼證據會改變裁決**：解碼模式若能預測行為與臨床結果並跨中心複製，其地位將超越定位圖。

**What evidence would change the adjudication**: If decoded patterns can predict behaviour and clinical outcomes and replicate across centres, their status will surpass that of localisation maps.

### 分歧 3：模組定位還是網絡連接組

**立場甲的最強論點**：模組論的最強論點是選擇性缺損與選擇性反應：面孔區、語言區的損傷造成相對專門的功能損失。

**Strongest argument for Position A**: The strongest argument of the modular view is selective deficits and selective responses: damage to face regions and language regions causes relatively specialised functional loss.

**立場乙的最強論點**：網絡論的最強論點是同一功能由分散網絡動態組合，連接模式比單區活化更能預測個體差異，靜息網絡結構跨任務穩定。

**Strongest argument for Position B**: The strongest argument of the network view is that the same function is dynamically assembled by dispersed networks, connection patterns predict individual differences better than single-region activation, and resting-network structure is stable across tasks.

**雙方共享的前提**：

**Premises shared by both sides**:

- 專門化程度是連續的
  Degree of specialisation is continuous
- 網絡由相對專門的節點組成
  Networks are composed of relatively specialised nodes
- 發展使網絡逐步整合
  Development gradually integrates networks

**裁決**：裁決是節點加網絡：節點有偏好，功能在互動中湧現。Friston 的挑戰提醒我們，定位圖只是網絡的一個切面。

**Adjudication**: The adjudication is nodes plus networks: nodes have preferences, and function emerges in interaction. Friston's challenge reminds us that a localisation map is only one cross-section of a network.

**甚麼證據會改變裁決**：擾動單一節點與擾動連接的對比實驗，能分辨兩者的因果權重。

**What evidence would change the adjudication**: Contrast experiments perturbing a single node versus perturbing connections can distinguish the causal weight of the two.

## 十條深度理解問題

先獨立作答，再對照後文詳解。好的答案必須包含機制、證據與邊界條件，單靠定義複述不足以得分。

Answer independently first, then compare with the detailed solutions later. A good answer must contain mechanism, evidence, and boundary conditions; merely restating definitions is not enough to score.

1. 血流動力反應因腦區與個體而異，如何影響功能磁振結論的可靠性？
   How does the variation of the haemodynamic response across brain regions and individuals affect the reliability of functional magnetic resonance conclusions?
2. 血氧訊號延遲一至兩秒，限制了哪些問題的研究？
   The blood-oxygen signal is delayed by one to two seconds; which questions does this limit the study of?
3. Eklund 等發現的高假陽性源於甚麼假設錯誤，方法如何改進？
   From what erroneous assumption did the high false positives found by Eklund et al. arise, and how have methods improved?
4. 腦電時間精確而空間模糊，根源與解決方案是甚麼？
   Electroencephalography is precise in time but blurred in space; what is the root cause and what are the solutions?
5. 纖維追蹤流線不是解剖現實，對臨床應用有何含義？
   Tractography streamlines are not anatomical reality; what implications does this have for clinical application?
6. 反向推論的邏輯問題如何以貝葉斯方式緩解？
   How can the logical problem of reverse inference be mitigated in a Bayesian way?
7. 功能活化與結構連接如何共同預測行為？
   How do functional activation and structural connection jointly predict behaviour?
8. 重測信度中等如何限制影像作為生物標記？
   How does moderate test–retest reliability limit imaging as a biomarker?
9. 高場磁振的安全與訊號權衡是甚麼？
   What are the safety and signal trade-offs of high-field magnetic resonance?
10. 開放科學如何回應神經成像的複製危機？
   How does open science respond to the replication crisis in neuroimaging?

## Deep Dive 1: 預處理與偽影：結論在統計前已決定一半

頭動半毫米即可製造邊緣偽影，生理噪聲與掃描漂移系統性污染訊號。兒童與病人動得更多，若不處理，組間差異可能只是動差異。幀間位移、嚴格審查與運動參數回歸是基本紀律。

Head motion of half a millimetre can already create edge artefacts, and physiological noise and scanner drift systematically contaminate the signal. Children and patients move more; if this is not handled, group differences may simply be motion differences. Framewise displacement, strict censoring, and motion-parameter regression are basic discipline.

訊號丟失集中於眶額與顳極等空氣組織界面，恰是情緒研究關心的區域。報告丟失範圍與使用適當採集序列，比事後統計補救更重要。

Signal loss is concentrated at air–tissue interfaces such as the orbitofrontal region and temporal poles, precisely the regions emotion research cares about. Reporting the extent of loss and using appropriate acquisition sequences matter more than after-the-fact statistical remedies.

**要點拆解**：

**Key points unpacked**:

- 頭動與診斷相關時最危險
  Most dangerous when head motion is related to diagnosis
- 生理噪聲可模仿網絡連接
  Physiological noise can mimic network connectivity
- 訊號丟失有系統性空間分佈
  Signal loss has a systematic spatial distribution
- 質量控制報告是結果的一部分
  Quality-control reporting is part of the results

**研究設計提示**：預先註冊運動排除門檻，並作含與不含高運動者的敏感性分析。

**Research design tip**: Preregister motion-exclusion thresholds, and run sensitivity analyses with and without high-motion participants.

**與其他模型的連結**：連接模型二設計與統計紀律。

**Connection to other models**: Connects to Model 2's design and statistical discipline.

## Deep Dive 2: 靜息態網絡與預設模式

休息時血氧波動呈現一致網絡，預設模式網絡在走神、回憶與社會認知時活躍，任務時受抑制。抑制失敗與表現下降有關，提示內外注意的競爭。

At rest, blood-oxygen fluctuations show consistent networks; the default mode network is active during mind-wandering, remembering, and social cognition, and is suppressed during tasks. Failure of suppression is related to poorer performance, suggesting competition between internal and external attention.

靜息連接的吸引力是無需任務即可比較臨床群體，風險是頭動、呼吸與覺醒狀態的混淆。動態連接分析顯示網絡隨秒重構，靜態平均遺漏重要變異。

The appeal of resting connectivity is that clinical groups can be compared without a task; the risk is confounding by head motion, breathing, and arousal state. Dynamic connectivity analysis shows networks reconfiguring over seconds, so static averages omit important variation.

**要點拆解**：

**Key points unpacked**:

- 預設網絡不是閒置而是內向加工
  The default network is not idling but inward processing
- 任務抑制程度預測表現
  Degree of task suppression predicts performance
- 生理混淆是靜息研究的頭號敵人
  Physiological confounds are the number-one enemy of resting-state research
- 動態分析揭示狀態重構
  Dynamic analysis reveals state reconfiguration

**研究設計提示**：同步記錄呼吸心跳並量度覺醒，檢驗網絡差異是否在生理校正後保留。

**Research design tip**: Record breathing and heartbeat simultaneously and measure arousal, and test whether network differences survive physiological correction.

**與其他模型的連結**：連接網絡論分歧與模型一訊號來源。

**Connection to other models**: Connects to the network-view disagreement and Model 1's signal source.

## Deep Dive 3: 解碼、表徵相似性與過擬合

多變量解碼以模式預測刺激或狀態，搜尋光分析逐區檢驗資訊含量。表徵相似性分析比較腦模式相似結構與模型預測，直接檢驗認知理論。

Multivariate decoding uses patterns to predict stimuli or states, and searchlight analysis tests information content region by region. Representational similarity analysis compares the similarity structure of brain patterns with model predictions, directly testing cognitive theories.

小樣本高維度必然過擬合，交叉驗證必須把特徵選擇放在訓練折內。解碼準確率七至八成聽來驚人，但若洩漏資訊或基線未控，數字毫無意義。

Small samples with high dimensionality inevitably overfit; cross-validation must place feature selection inside the training fold. Decoding accuracy of seventy to eighty percent sounds astonishing, but if information leaks or the baseline is uncontrolled, the number is meaningless.

**要點拆解**：

**Key points unpacked**:

- 資訊在模式不在平均
  Information lies in patterns, not averages
- 相似性結構檢驗理論
  Similarity structure tests theory
- 交叉驗證紀律決定可信度
  Cross-validation discipline determines credibility
- 解碼不等於因果理解
  Decoding does not mean causal understanding

**研究設計提示**：以獨立中心數據作測試集，報告校準曲線而非只報準確率。

**Research design tip**: Use data from an independent centre as the test set, and report calibration curves rather than only accuracy.

**與其他模型的連結**：連接單變量與多變量分歧。

**Connection to other models**: Connects to the univariate-versus-multivariate disagreement.

## Deep Dive 4: 多模態融合與高場成像

腦電與磁振同步結合毫秒與毫米，技術挑戰是梯度與心跳偽影；正電子與磁振結合分子與結構；近紅外便攜適合兒童與自然情境。各模態誤差不同，融合的價值在交叉約束。

Simultaneous electroencephalography and magnetic resonance combine milliseconds with millimetres, with gradient and heartbeat artefacts as the technical challenge; positron emission combined with magnetic resonance combines molecules with structure; near-infrared is portable and suited to children and natural settings. Each modality has different errors, and the value of fusion lies in cross-constraint.

七特斯拉訊噪比約為三特斯拉的兩倍半，可達亞毫米解像度，但比吸收率隨場強平方上升，均勻性變差，植入物安全更嚴格。高場適合層狀與柱狀結構問題，不是所有問題的升級。

The signal-to-noise ratio at seven tesla is about two and a half times that at three tesla and can reach submillimetre resolution, but specific absorption rate rises with the square of field strength, homogeneity worsens, and implant safety is stricter. High field suits laminar and columnar-structure questions; it is not an upgrade for every question.

**要點拆解**：

**Key points unpacked**:

- 融合價值在誤差互補
  The value of fusion lies in complementary errors
- 同步採集偽影須專門處理
  Simultaneous-acquisition artefacts require specialised handling
- 高場增益伴安全與均勻性代價
  High-field gains come with safety and homogeneity costs
- 問題決定場強而非相反
  The question determines field strength, not the reverse

**研究設計提示**：同一任務跨模態預測：以腦電時序約束磁振模型，檢驗增益。

**Research design tip**: Predict across modalities with the same task: use electroencephalographic timing to constrain the magnetic resonance model and test the gain.

**與其他模型的連結**：連接模型一、四、五的權衡主題。

**Connection to other models**: Connects to the trade-off theme of Models 1, 4, and 5.

## Deep Dive 5: 發展與臨床成像的特殊挑戰

兒童掃描面對運動、鎮靜與任務理解問題，血氧基線隨發展改變，成人模板配準兒童大腦會系統性扭曲。年齡適配模板與模擬掃描訓練是發展成像的基本功。

Scanning children faces problems of motion, sedation, and task comprehension; the blood-oxygen baseline changes with development, and registering a child's brain to an adult template systematically distorts it. Age-appropriate templates and mock-scanner training are the fundamentals of developmental imaging.

大型開放數據集如青少年腦認知發展研究納入逾萬人，使小效應與個體差異研究成為可能，也帶來多中心校準與數據治理的新課題。

Large open datasets such as the Adolescent Brain Cognitive Development study include over ten thousand people, making small-effect and individual-differences research possible, while also bringing new issues of multicentre calibration and data governance.

**要點拆解**：

**Key points unpacked**:

- 運動與鎮靜是發展成像核心混淆
  Motion and sedation are core confounds in developmental imaging
- 成人模板不適用兒童
  Adult templates do not suit children
- 大樣本開放數據改變研究規模
  Large-sample open data change the scale of research
- 多中心校準決定可比性
  Multicentre calibration determines comparability

**研究設計提示**：以年齡適配模板與運動匹配子樣本作敏感性分析。

**Research design tip**: Run sensitivity analyses with age-appropriate templates and motion-matched subsamples.

**與其他模型的連結**：連接結構發展與開放科學主題。

**Connection to other models**: Connects to structural development and the open-science theme.

## 圖解總覽

以下六幅圖分別用流程、時序、狀態、分類、比例與心智圖呈現同一科的不同側面。圖是思考工具：箭頭代表假設的因果或時間關係，必須回到正文檢查證據，不能把圖本身當證據。

The following six figures use flow, sequence, state, classification, proportion, and mind map respectively to present different facets of the same course. Figures are thinking tools: arrows represent hypothesised causal or temporal relations and must be taken back to the main text to check the evidence; the figure itself cannot be treated as evidence.

### 血氧訊號生成流程

```mermaid
flowchart TD
 A[神經活動] --> B[星形膠質細胞訊號]
 B --> C[血管舒張 血流上升]
 C --> D[脫氧血紅蛋白被沖走]
 D --> E[磁振訊號上升]
```

### 掃描分析時序

```mermaid
sequenceDiagram
 participant R as 研究者
 participant S as 掃描儀
 participant A as 分析
 R->>S: 呈現任務
 S->>A: 原始影像
 A->>A: 預處理與模型擬合
 A->>R: 校正後統計圖
```

### 分析決策狀態

```mermaid
stateDiagram-v2
 [*] --> 假設
 假設 --> 預先註冊: 鎖定計劃
 預先註冊 --> 採集
 採集 --> 質量控制
 質量控制 --> 分析: 通過
 質量控制 --> 採集: 偽影過多
 分析 --> 報告
```

### 成像技術分類

```mermaid
classDiagram
 class 腦成像技術
 腦成像技術 : 功能磁振 空間佳時間慢
 腦成像技術 : 腦電 時間精確空間模糊
 腦成像技術 : 腦磁 時間空間居中
 腦成像技術 : 擴散 白質方向
 腦成像技術 : 結構 形態軌跡
```

### 解像度權衡示意

```mermaid
pie title 研究資源分配示意
 "空間解像度" : 30
 "時間解像度" : 30
 "樣本量" : 40
```

### 本科心智圖

```mermaid
mindmap
 root((腦成像))
  訊號來源
   血氧代理
   電流直接
  統計紀律
   多重比較
   預先註冊
  連接
   結構追蹤
   功能網絡
  解讀
   反向推論
   效應量
```

## 詳解 / Solutions

以下逐題完整解答深度理解問題。評分要點在於：先給結論，再給機制與證據，最後指出限制或替代解釋。

The following answers each deep-understanding question in full. The scoring points are: give the conclusion first, then the mechanism and evidence, and finally point out limitations or alternative explanations.

### 1. 血流動力反應因腦區與個體而異，如何影響功能磁振結論的可靠性？

反應形狀差異使固定模型低估某些腦區與個體的效應，甚至把血管差異誤作神經差異。年齡、藥物與血管疾病都改變耦合。

Differences in response shape make a fixed model underestimate effects in some brain regions and individuals, and even mistake vascular differences for neural differences. Age, medication, and vascular disease all change coupling.

緩解方法包括以基底函數彈性擬合、估計個體反應、校準血流測量，並在臨床比較中控制血管風險。結論應報告對模型選擇的敏感性。

Mitigation methods include flexible fitting with basis functions, estimating individual responses, calibrating blood-flow measurement, and controlling vascular risk in clinical comparisons. Conclusions should report sensitivity to model choice.

### 2. 血氧訊號延遲一至兩秒，限制了哪些問題的研究？

延遲與緩慢反應使磁振無法分辨一秒內的歷程先後，例如知覺形成、語言切分與決策階段。事件相關設計可估計相對時序，但絕對時間精度仍受血管動力限制。

The delay and slow response mean magnetic resonance cannot distinguish the order of processes within one second, such as perceptual formation, language segmentation, and decision stages. Event-related designs can estimate relative timing, but absolute temporal precision is still limited by vascular dynamics.

這類問題應以腦電或腦磁為主，磁振提供定位。把磁振峰值時間當認知時間是範疇錯誤。

Such questions should rely mainly on electroencephalography or magnetoencephalography, with magnetic resonance providing localisation. Treating the magnetic resonance peak time as cognitive time is a category error.

### 3. Eklund 等發現的高假陽性源於甚麼假設錯誤，方法如何改進？

叢集推論假設空間平滑性均勻且高斯，真实數據平滑性不均，獨立解析元素被低估，叢集門檻過寬，假陽性膨脹至遠超名義水平。

Cluster inference assumes spatial smoothness is uniform and Gaussian; in real data smoothness is uneven, independent resolution elements are underestimated, cluster thresholds are too lenient, and false positives inflate far beyond the nominal level.

改進包括非參數置換檢驗、正確平滑估計、無閾值叢集增強與預先註冊分析。軟件修正後假陽性接近名義水平，但小樣本問題仍在。

Improvements include nonparametric permutation testing, correct smoothness estimation, threshold-free cluster enhancement, and preregistered analysis. After software corrections, false positives approached the nominal level, but the small-sample problem remains.

### 4. 腦電時間精確而空間模糊，根源與解決方案是甚麼？

頭顱是體積導體，電流擴散模糊空間模式；由頭皮反推來源是欠定逆問題，無限多來源組合可產生同一頭皮分佈。

The skull is a volume conductor and current spread blurs spatial patterns; inferring sources back from the scalp is an underdetermined inverse problem, and infinitely many source combinations can produce the same scalp distribution.

解決包括高密度電極、個體頭模型、波束形成與貝葉斯先驗，以及與磁振定位結合。磁場受組織扭曲較少，故腦磁定位較佳。

Solutions include high-density electrodes, individual head models, beamforming and Bayesian priors, and combination with magnetic resonance localisation. Magnetic fields are less distorted by tissue, so magnetoencephalographic localisation is better.

### 5. 纖維追蹤流線不是解剖現實，對臨床應用有何含義？

流線誤差隨距離累積，交叉與急彎處系統性錯誤，假連接與漏連接並存。手術若只靠追蹤避開通路，可能誤判安全邊界。

Streamline error accumulates with distance, with systematic errors at crossings and sharp bends, and false connections and missed connections coexist. If surgery relies only on tractography to avoid pathways, it may misjudge safety margins.

臨床使用必須結合解剖知識、術中電刺激與功能監測，追蹤只作輔助地圖。研究上應報告追蹤參數與不確定性。

Clinical use must combine anatomical knowledge, intraoperative electrical stimulation, and functional monitoring; tractography serves only as an auxiliary map. In research, tractography parameters and uncertainty should be reported.

### 6. 反向推論的邏輯問題如何以貝葉斯方式緩解？

活化推過程的概率取決於該區參與過程的多少與各過程基礎率。布羅卡區參與語法、音樂與動作，單憑活化斷言語法加工是邏輯跳躍。

The probability of inferring a process from activation depends on how many processes the region participates in and on each process's base rate. Broca's area participates in syntax, music, and action; concluding syntactic processing from activation alone is a logical leap.

貝葉斯緩解需要先驗數據庫與選擇性證據：該區對目標過程的反應須強於其他過程，且行為操弄與活化同步變化。

Bayesian mitigation requires prior databases and selectivity evidence: the region's response to the target process must be stronger than to other processes, and behavioural manipulation and activation must change in synchrony.

### 7. 功能活化與結構連接如何共同預測行為？

結構連接限定功能互動的可能路徑，功能活化顯示當下使用；兩者結合比單一模態更能預測行為與恢復。結構保留而功能失調提示可塑性介入空間，結構中斷則預後較差。

Structural connection constrains the possible pathways of functional interaction, and functional activation shows current use; combining the two predicts behaviour and recovery better than a single modality. Preserved structure with dysfunctional function suggests room for plasticity intervention, while structural interruption means a poorer prognosis.

預測模型須跨中心驗證並控制年齡與運動，否則高準確率多為過擬合。

Prediction models must be validated across centres and control for age and motion, otherwise high accuracy is mostly overfitting.

### 8. 重測信度中等如何限制影像作為生物標記？

組內相關約零點三至零點六表示同一人重測波動大，個體分類與治療監測的訊噪比不足，表觀改變可能只是測量誤差。

An intraclass correlation of about 0.3 to 0.6 means the same person fluctuates greatly on retest; the signal-to-noise ratio for individual classification and treatment monitoring is insufficient, and apparent change may be only measurement error.

提升信度靠更長掃描、任務優化與聚合指標。生物標記宣稱必須附重測信度與最小可檢測改變。

Improving reliability relies on longer scans, task optimisation, and aggregated indices. Biomarker claims must be accompanied by test–retest reliability and the minimum detectable change.

### 9. 高場磁振的安全與訊號權衡是甚麼？

高場提升訊噪比與對比，支援亞毫米與層狀研究；代價是比吸收率上升、磁場不均、偽影加重與植入物限制，成本亦高。

High field improves signal-to-noise ratio and contrast and supports submillimetre and laminar research; the costs are increased specific absorption rate, magnetic-field inhomogeneity, worse artefacts, and implant restrictions, and cost is also high.

選擇場強應由問題的空間尺度決定。常規認知問題三特斯拉足夠，高場保留給微結構問題。

Field strength should be chosen according to the spatial scale of the question. Three tesla is enough for routine cognitive questions; high field is reserved for microstructural questions.

### 10. 開放科學如何回應神經成像的複製危機？

預先註冊鎖定假設與分析，開放數據與代碼使複核成為可能，標準數據格式降低共享成本，未閾值圖共享支援統合分析。

Preregistration locks in hypotheses and analysis, open data and code make rechecking possible, standard data formats lower sharing costs, and sharing unthresholded maps supports meta-analysis.

開放科學不自動保證真理，但把分析自由度暴露於檢視，使錯誤可被發現與修正，這是複製危機的制度性回應。

Open science does not automatically guarantee truth, but it exposes analytic degrees of freedom to scrutiny so that errors can be discovered and corrected; this is the institutional response to the replication crisis.

## 一頁總結 / One-Page Summary

- 血氧訊號是血管代理，遲緩且受耦合影響
  The blood-oxygen signal is a vascular proxy, slow and affected by coupling
- 設計與校正決定結論，圖片只是最後一步
  Design and correction determine conclusions; pictures are only the last step
- 結構體積不等於功能強弱
  Structural volume does not equal functional strength
- 腦電贏時間，磁振贏空間，擴散描方向
  Electroencephalography wins on time, magnetic resonance wins on space, diffusion depicts direction
- 流線是數學建構，臨床須驗證
  Streamlines are mathematical constructions; clinical use requires verification
- 反向推論須貝葉斯紀律
  Reverse inference requires Bayesian discipline
- 模式與網絡補充定位，過擬合是共同敵人
  Patterns and networks complement localisation; overfitting is the common enemy
- 預先註冊與開放數據是可信度基礎
  Preregistration and open data are the foundation of credibility

讀懂腦成像的標誌，是看到彩圖時先問四句：訊號來源是甚麼、設計對比是甚麼、校正與效應量如何、替代解釋排除沒有。能堅持這四問，便不會被圖片牽著走。

The mark of understanding brain imaging is, on seeing a colour picture, first to ask four questions: what is the signal source, what is the design contrast, how are correction and effect size, and have alternative explanations been excluded? If one can persist with these four questions, one will not be led by the picture.

## 延伸閱讀 / Further Reading

- Huettel、Song 與 McCarthy，《Functional Magnetic Resonance Imaging》第三版
- Luck（2014），《An Introduction to the Event-Related Potential Technique》第二版
- Johansen-Berg 與 Behrens，《Diffusion MRI》第二版
- Eklund、Nichols 與 Knutsson（2016），PNAS，叢集推論假陽性
- Hagmann 等（2008），PLoS Biology，結構核心
- Poldrack 等（2017），Nature Reviews Neuroscience，成像推論紀律

閱讀建議：先讀教科書章節建立詞彙，再讀原始論文的方法與結果部分，最後才讀討論。遇到驚人結論時，先檢查樣本、測量信度與效應量，再決定是否相信標題。把每篇文獻壓縮成一句問題、一句方法、一句結果、一句限制，長期累積便形成自己的證據地圖。

Reading advice: first read textbook chapters to build vocabulary, then read the methods and results sections of original papers, and only last read the discussion. When encountering an astonishing conclusion, first check sample, measurement reliability, and effect size before deciding whether to believe the headline. Compressing each piece of literature into one sentence of question, one of method, one of result, and one of limitation will, accumulated over the long term, form one's own evidence map.

