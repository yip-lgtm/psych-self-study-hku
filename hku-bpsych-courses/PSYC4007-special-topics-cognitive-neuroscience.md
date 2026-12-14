# PSYC4007 — Special Topics in Cognitive Neuroscience

## 課程定位與學習目標 Course Orientation and Learning Goals

本課程以獨立實證研究為核心，學生在教師督導下提出可檢驗的問題、設計實驗、分析神經與行為資料，並以證據強度而非口號作結論。專題範圍橫跨記憶、意識、認知控制與腦網絡，真正的共同主線是推論紀律：任何腦區活化、連接或振盪，都必須說明它支持哪一個認知歷程、排除哪一個替代解釋，以及效果有多大、能否重現。

This course centres on independent empirical research: under faculty supervision, students formulate testable questions, design experiments, analyse neural and behavioural data, and draw conclusions calibrated to the strength of evidence. Its topics span memory, consciousness, cognitive control, and brain networks, but the common thread is inferential discipline: any activation, connection, or oscillation must specify which cognitive process it supports, which alternative it excludes, how large the effect is, and whether it replicates.

認知神經科學最容易犯的錯誤，是把相關當機制、把腦區名稱當解釋、把統計顯著當重要。反向推論尤其危險：某腦區在某任務中活化，不代表該腦區活化時受試者必定在進行同一歷程，因為多數腦區參與多種功能。本章因此反覆要求三件事：操作定義清楚、對照條件能隔離目標歷程、結論與測量層級相稱。

The most common errors in cognitive neuroscience are treating correlation as mechanism, a region's name as an explanation, and statistical significance as importance. Reverse inference is especially hazardous: activation of a region during a task does not imply that the same process is occurring whenever that region is active, because most regions serve multiple functions. This chapter therefore repeatedly demands clear operational definitions, control conditions that isolate the target process, and conclusions proportioned to the level of measurement.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 操作性定義 Operational definition |
|---|---|---|
| 長期增強 | Long-term potentiation (LTP) | 高頻或配對刺激後突觸反應持續增強 Synaptic responses remain strengthened after high-frequency or paired stimulation |
| 長期抑制 | Long-term depression (LTD) | 特定低頻或時序刺激後突觸反應持續減弱 Synaptic responses remain weakened after particular low-frequency or timing-dependent stimulation |
| 模式分離 | Pattern separation | 把相似輸入轉成較不重疊的表徵 Similar inputs are transformed into less overlapping representations |
| 模式完成 | Pattern completion | 由部分線索回復完整表徵 A complete representation is reinstated from partial cues |
| 再鞏固 | Reconsolidation | 記憶提取後短暫不穩定並需重新穩定 After retrieval, a memory may become labile and require restabilisation |
| 系統鞏固 | Systems consolidation | 記憶依賴由海馬逐漸轉向新皮層網絡 Dependence shifts gradually from hippocampus toward neocortical networks |
| 全域工作空間 | Global workspace | 資訊被廣播至多個系統而可供報告與控制 Information is broadcast to multiple systems for report and control |
| 整合資訊 | Integrated information | 系統整體因果效力超越其部分之和 A system's causal power exceeds that of its parts considered separately |
| 主動控制 | Proactive control | 刺激出現前持續維持目標與規則 Goals and rules are sustained before stimulus onset |
| 反應性控制 | Reactive control | 衝突出現後才即時招募控制 Control is recruited transiently after conflict appears |
| 衝突監測 | Conflict monitoring | 偵測互相競爭的反應表徵 Competing response representations are detected |
| 小世界組織 | Small-world organisation | 高局部群聚兼短全域路徑 High local clustering combined with short global path length |
| 豐富俱樂部 | Rich club | 高度連接節點彼此亦密集相連 Highly connected nodes are also densely connected to one another |
| 模塊性 | Modularity | 網絡可分成內部密集、外部稀疏的社群 A network divides into communities dense internally and sparse externally |
| 功能連接 | Functional connectivity | 腦區時間序列之間的統計依賴 Statistical dependence between regional time series |
| 有效連接 | Effective connectivity | 一個神經系統對另一個的因果影響模型 Modelled causal influence of one neural system on another |
| 多變量模式分析 | Multivariate pattern analysis (MVPA) | 以空間模式而非單一體素分類心理狀態 Mental states are classified from spatial patterns rather than single voxels |
| 表徵相似性分析 | Representational similarity analysis (RSA) | 比較腦模式相似性與模型相似性 Brain-pattern similarity is compared with model similarity |
| 預先註冊 | Pre-registration | 收集資料前公開假設與分析計劃 Hypotheses and analysis plans are specified before data collection |
| 效果量 | Effect size | 以標準化或原始單位量化差異大小 Difference magnitude expressed in standardised or raw units |

## 五個心智模型 Five Mental Models

### 心智模型一：方法先於發現——設計決定可推論的上限

任何神經影像結果的上限，在掃描開始前已由設計決定。任務對照若同時改變刺激、反應、難度與注意，活化差異便無法歸因於單一歷程；樣本若太小，估計的效果量會被贏家詛咒放大。Poldrack (2011) 強調，認知神經科學的推論需要把心理構念、任務操作與神經測量三者明確對齊，否則再精密的掃描儀也只會精確地量度混淆。

The ceiling of any neuroimaging result is set before scanning begins. If a task contrast simultaneously changes stimuli, responses, difficulty, and attention, activation differences cannot be attributed to a single process; if the sample is small, estimated effects are inflated by the winner's curse. Poldrack (2011) emphasised that inference requires explicit alignment among the psychological construct, the task manipulation, and the neural measure, otherwise even a precise scanner precisely measures confounding.

功效分析不是行政手續，而是誠實的預算。以雙樣本比較為例，中等效果 d = 0.50、雙尾 α = 0.05、功效 0.80 約需每組 64 人；每組 20 人只對大效果有合理功效。原稿「每條件至少 20 人」的說法只能視為歷史慣例，不能當作充分標準；正確做法是依最小有意義效果、設計型態與多重比較負擔逐案計算。

Power analysis is not paperwork but an honest budget. For a two-sample comparison, a medium effect of d = 0.50 with two-tailed α = 0.05 and power 0.80 requires roughly 64 participants per group; 20 per group is adequately powered only for large effects. The source claim of at least 20 per condition is at best a historical convention, not a sufficient standard; the correct approach calculates sample size case by case from the smallest meaningful effect, the design, and the multiple-comparisons burden.

預先註冊把探索與驗證分開：假設、排除標準、感興趣區與多重比較校正先寫明，事後發現則誠實標示為探索。報告時應給效果量與信賴區間，而非只給 p 值，因為 p 值混合了效果大小與樣本量。重現也不只是重跑同一管線，而是換樣本、換實驗室後結論仍站得住。

Pre-registration separates exploration from confirmation: hypotheses, exclusion criteria, regions of interest, and multiple-comparisons correction are specified in advance, while post hoc discoveries are honestly labelled exploratory. Reports should give effect sizes with confidence intervals rather than p-values alone, because p-values conflate effect magnitude with sample size. Replication likewise means the conclusion survives new samples and laboratories, not merely rerunning the same pipeline.

受試者內設計能消除穩定的個體差異、提高功效，卻引入練習、疲勞與順序效應，須以平衡順序處理；受試者間設計避開攜帶效應，卻需更大樣本。單一個案研究在病灶或罕見族群中極有價值，但其推論是存在性而非盛行率。選設計就是選你願意承擔哪一種誤差，沒有免費的選擇。

Within-subjects designs remove stable individual differences and increase power, but introduce practice, fatigue, and order effects that require counterbalancing; between-subjects designs avoid carry-over at the cost of larger samples. Single-case studies are invaluable for lesions and rare populations, but their inference is existential rather than about prevalence. Choosing a design means choosing which error you will bear; there is no free option.

### 心智模型二：記憶是突觸改變加系統重組

Kandel 以海兔 Aplysia 的簡單反射證明學習能改變突觸強度與連接數目，這項工作獲 2000 年諾貝爾獎。經典路徑是：NMDA 受體在突觸前釋放麩胺酸且突觸後去極化時開啟，鈣離子流入，活化 CaMKII 等激酶，促使 AMPA 受體插入突觸後膜，於是同一輸入引發更大反應。長期維持還需蛋白合成、CREB 轉錄與樹突棘結構改變。

Using the simple reflexes of the sea slug Aplysia, Kandel showed that learning changes synaptic strength and number, work recognised by the 2000 Nobel Prize. In the canonical pathway, NMDA receptors open when presynaptic glutamate release coincides with postsynaptic depolarisation; calcium influx activates kinases such as CaMKII, driving AMPA receptor insertion into the postsynaptic membrane so the same input evokes a larger response. Long-term maintenance additionally requires protein synthesis, CREB-mediated transcription, and structural change in dendritic spines.

原稿稱學習後棘密度約增 20%，這類數字只能作量級參考：增幅依物種、腦區、任務與量測時點而異，不能當通用常數。同理，「模式分離需 30% 差異」並非定律；齒狀迴以稀疏編碼降低相似輸入的重疊，CA3 的遞迴連接則支援由部分線索完成模式，兩者平衡決定我們分辨相似經驗又能以碎片回憶整體。

The source figure of roughly a 20 percent increase in spine density after learning is only an order-of-magnitude reference: the increase varies with species, region, task, and measurement time, and is not a universal constant. Likewise, there is no law that pattern separation requires a 30 percent difference; the dentate gyrus uses sparse coding to reduce overlap between similar inputs, while recurrent CA3 connections support completion from partial cues, and their balance lets us distinguish similar experiences yet recall wholes from fragments.

Squire (2004) 的系統觀點區分陳述性記憶與非陳述性學習：海馬對情節與事實記憶的編碼和早期提取至關重要，程序性技能更多依賴紋狀體與小腦，制約反應則牽涉杏仁核等迴路。標準鞏固模型主張記憶依賴隨時間由海馬轉向新皮層，但多重痕跡理論反駁說鮮活的情節細節可能永遠需要海馬，證據至今未完全裁決。

Squire (2004) distinguished declarative memory from non-declarative learning: the hippocampus is crucial for encoding and early retrieval of episodic and factual memories, procedural skills depend more on striatum and cerebellum, and conditioned responses involve circuits including the amygdala. Standard consolidation theory holds that dependence shifts over time from hippocampus to neocortex, whereas multiple-trace theory replies that vivid episodic detail may always require the hippocampus, an issue evidence has not fully settled.

提取不是唯讀操作。記憶被喚起後可能進入不穩定狀態，需再鞏固才能保存，原稿的約六小時窗口來自特定動物與人類範式，不應機械套用到所有記憶。睡眠亦非被動休息：慢波睡眠中的慢振盪、紡錘波與海馬尖波漣波協調重播，支援系統鞏固；快速眼動睡眠與程序及情緒記憶的關係則較複雜，不能簡化成單一功能。

Retrieval is not a read-only operation. A reactivated memory may enter a labile state and require reconsolidation to persist, and the roughly six-hour window in the source comes from particular animal and human paradigms rather than applying mechanically to all memories. Sleep is not passive rest either: slow oscillations, spindles, and hippocampal sharp-wave ripples coordinate replay during slow-wave sleep to support systems consolidation, while relations of REM sleep to procedural and emotional memory are more complex than any single function.

### 心智模型三：意識需要廣播、整合與遞迴的競爭解釋

全域神經工作空間理論主張，刺激只有被放大並廣播至額頂網絡、供多個系統使用時，才進入意識報告。Dehaene (2014) 提出意識通達的標誌包括晚期 P3b 波、額頂活化與長距離同步，但每一標誌都受任務與報告要求污染：P300 也反映目標偵測與決策更新，不能單獨證明意識本身。

Global neuronal workspace theory holds that a stimulus enters conscious report only when amplified and broadcast through a fronto-parietal network for use by multiple systems. Dehaene (2014) proposed signatures of conscious access including the late P3b wave, fronto-parietal activation, and long-distance synchrony, yet each signature is contaminated by task and report demands: the P300 also reflects target detection and decision updating, so it cannot alone prove consciousness itself.

整合資訊理論走另一條路：意識等同於系統整合資訊的能力，以 Φ 表示，強調因果結構而非單純活化量。必須糾正原稿的說法——Φ 在真實大腦中無法直接精確量測，研究者多用近似指標或擾動複雜度指數等替代量。因此「Φ 可由腦電圖量得並與意識相關」過度簡化，近似指標支持的是理論的某些預測，而非 Φ 本身已被量到。

Integrated information theory takes another path: consciousness is identified with a system's capacity to integrate information, denoted Φ, emphasising causal structure rather than mere activation magnitude. The source claim needs correction: Φ cannot be measured exactly and directly in a real brain, so researchers use approximations or proxies such as the perturbational complexity index. Saying Φ is measurable by EEG and correlates with consciousness is therefore an oversimplification; proxies test some predictions of the theory, not Φ itself.

遞迴加工理論則認為，感覺皮層內的前饋掃描只產生無意識表徵，意識需要回饋連接的遞迴加工。伽瑪同步（約 40–70 Hz）在意識知覺時常增強，但也隨注意、刺激能量與肌肉偽跡變化，不能當作意識的充分條件。原稿的 50–100 毫秒知覺閾值同樣只是粗略量級，實際取決於刺激強度、遮蔽方式與報告標準。

Recurrent processing theory holds that feedforward sweeps through sensory cortex produce only unconscious representations, while consciousness requires recurrent processing via feedback connections. Gamma synchrony around 40–70 Hz often increases during conscious perception but also varies with attention, stimulus energy, and muscle artefact, so it is not a sufficient condition for consciousness. The source threshold of 50–100 milliseconds is likewise a rough order of magnitude depending on stimulus strength, masking, and report criteria.

遮蔽啟動研究顯示，無意識刺激能影響反應時間與語意啟動，卻很少支援複雜規則學習、長時維持或靈活目標行為。這條界線正是各理論的試金石：工作空間理論預測無廣播即無靈活使用，整合資訊理論預測後部熱區的因果結構決定經驗內容，遞迴理論預測打斷回饋即打斷意識。好的實驗應讓三者預測分岔，而非各取所需地事後解釋。

Masked-priming studies show that unconscious stimuli can affect reaction times and semantic priming yet rarely support complex rule learning, sustained maintenance, or flexible goal-directed behaviour. This boundary is the touchstone for each theory: workspace theory predicts no flexible use without broadcast, integrated information theory predicts that causal structure in posterior hot zones determines experiential content, and recurrent theory predicts that disrupting feedback disrupts consciousness. Good experiments make the three predictions diverge rather than letting each explain results post hoc.


### 心智模型四：認知控制是目標維持與衝突調整的迴路

前額葉皮層的核心工作不是儲存所有內容，而是維持目標與規則，使後部表徵按當前任務被選擇和偏置。Miller and Cohen (2001) 的引導式活化模型指出，前額葉表徵向感覺與運動系統發出自上而下訊號；Baddeley (2003) 的中央執行系統則是功能層面的描述，兩者層級不同，不可互相取代。原稿「前額葉病灶使複雜任務受損 30–50%」缺乏任務與量尺定義，只能理解為病灶常造成顯著但不均一的缺損。

The prefrontal cortex does not store all content; it maintains goals and rules so posterior representations are selected and biased according to the current task. Miller and Cohen (2001) proposed guided activation, in which prefrontal representations send top-down signals to sensory and motor systems, while Baddeley (2003) described a central executive at the functional level; the two accounts sit at different levels and do not replace each other. The source claim of 30–50 percent impairment after prefrontal lesions lacks task and scale definitions and should be read only as indicating substantial but heterogeneous deficits.

Braver (2012) 的雙重控制機制區分主動與反應性控制：主動控制在刺激前持續維持目標，代價是耗能且不靈活；反應性控制在衝突出現後才招募，省力但較慢且易受干擾。情境提示範式顯示，線索可信度高時人偏向主動策略，線索不可靠時轉向反應性策略，這是策略適應而非能力高低的直接證據。

Braver (2012) distinguished proactive from reactive control: proactive control sustains goals before stimuli appear, at the cost of effort and inflexibility, while reactive control is recruited only after conflict, saving effort but responding more slowly and vulnerably. The AX continuous performance paradigm shows that people favour proactive strategies when cues are reliable and reactive strategies when cues are not, reflecting strategic adaptation rather than a direct index of ability.

前扣帶皮層的衝突監測理論主張，競爭反應同時活化時產生衝突訊號，招募背外側前額葉加強控制。錯誤相關負波約在錯誤後 50–100 毫秒出現，與此迴路相符，但其來源定位與功能解釋仍有爭議，也可能反映錯誤偵測或動機顯著性。N2 成分約在 200–300 毫秒，常與反應衝突相關，同樣不是單一歷程的純粹標誌。

Conflict-monitoring theory proposes that the anterior cingulate cortex generates a conflict signal when competing responses are co-active, recruiting dorsolateral prefrontal cortex to increase control. The error-related negativity, roughly 50–100 milliseconds after an error, fits this circuit, although its source localisation and functional interpretation remain debated and may reflect error detection or motivational salience. The N2 component around 200–300 milliseconds is often linked to response conflict and is likewise no pure marker of a single process.

前額葉分工需謹慎陳述：背外側區偏向維持與操弄，腹外側區偏向選擇與抑制，額極區（布洛德曼 10 區）牽涉前瞻記憶與多工協調，前輔助運動區參與反應選擇。這些是梯度而非疆界，任務一變，參與組合便變。認知控制隨年齡的變化亦非原稿所說到七十歲一律下降 20–30%，而是依任務、健康與策略補償而異。

Prefrontal subdivisions must be stated carefully: dorsolateral regions favour maintenance and manipulation, ventrolateral regions selection and inhibition, the frontal pole in Brodmann area 10 prospective memory and multitasking, and pre-supplementary motor area response selection. These are gradients, not borders, and the participating combination changes with the task. Age-related change in control is likewise not a uniform 20–30 percent decline by age seventy, as the source implied, but varies with task, health, and strategic compensation.

### 心智模型五：腦是網絡，節點的意義來自連接

網絡神經科學把腦區視為節點、連接視為邊，以圖論量化組織。Sporns (2010) 與 Bullmore and Sporns (2009) 指出腦網絡兼具高群聚與短路徑的小世界特性，並有模塊與樞紐。原稿稱典型小世界指數 σ 約 1.5–2.5、模塊 4–6 個，這些數值強烈依賴節點劃分、閾值與解析度，跨研究比較前必須先對齊建構方法。

Network neuroscience treats regions as nodes and connections as edges, quantifying organisation with graph theory. Sporns (2010) and Bullmore and Sporns (2009) described brain networks as small-world, combining high clustering with short path length, together with modules and hubs. The source values of a small-world index σ around 1.5–2.5 and four to six modules depend strongly on parcellation, thresholding, and resolution, so construction methods must be aligned before cross-study comparison.

結構連接是白質纖維的物理通路，功能連接是時間序列的統計依賴，有效連接是模型化的因果影響，三者不可混用。功能連接高不代表有直接纖維，更不代表一方導致另一方；它可能來自共同輸入。預設模式網絡的樞紐包括後扣帶、內側前額葉、楔前葉與角迴，但樞紐排名隨指標而變，隨機攻擊與針對樞紐攻擊的差異也只在特定模型假設下成立。

Structural connectivity is the physical white-matter pathway, functional connectivity is statistical dependence between time series, and effective connectivity is modelled causal influence; the three must not be conflated. High functional connectivity implies neither a direct fibre nor causation, since it may arise from common input. Default-mode hubs include posterior cingulate, medial prefrontal cortex, precuneus, and angular gyrus, but hub rankings vary by metric, and the contrast between random and targeted attack holds only under particular model assumptions.

網絡在任務中會重構：模塊間連接的彈性招募與認知靈活性相關，動態功能連接的狀態轉換可能反映整合與分離的交替。然而滑動窗口分析對窗口長度、頭動與生理噪聲極敏感，所謂狀態有時只是噪聲的切分。網絡可控性把控制理論引入腦網絡，提示哪些節點適合推動狀態轉換，但線性模型與真實非線性腦動力學之間的距離必須明說。

Networks reconfigure during tasks: flexible recruitment of between-module connections relates to cognitive flexibility, and dynamic functional-connectivity state transitions may reflect alternation between integration and segregation. Sliding-window analyses are, however, highly sensitive to window length, head motion, and physiological noise, and apparent states are sometimes partitions of noise. Network controllability imports control theory to suggest which nodes might drive state transitions, but the distance between linear models and real nonlinear brain dynamics must be stated plainly.

臨床網絡研究的前景在於個體化，而非把組別平均套到個人。思覺失調、抑鬱與注意力不足過動症都報告過連接異常，但方向與位置跨研究不一致，部分源於藥物、症狀異質性與方法差異。把網絡指標用於診斷或刺激靶點選擇之前，需要前瞻驗證、校準與公平性檢查，否則精確的圖論數字只會包裝不精確的臨床推論。

The clinical promise of network research lies in individualisation, not in applying group averages to individuals. Altered connectivity has been reported in schizophrenia, depression, and attention-deficit hyperactivity disorder, but directions and locations are inconsistent across studies, partly because of medication, symptom heterogeneity, and methodological differences. Before network metrics guide diagnosis or stimulation targets, they need prospective validation, calibration, and fairness checks, otherwise precise graph numbers merely package imprecise clinical inference.

## 關鍵方程式與模型 Key Equations and Models

一般線性模型是功能磁振造影一級分析的骨幹：每個體素的時間序列被分解為任務迴歸量、干擾迴歸量與誤差。β 估計的是模型所定義對照下的反應幅度，不是神經活動的直接讀數；血流動力反應函數的假設、頭動校正與平滑程度都會改變 β。忘記這一點，就會把建模選擇誤讀成腦的性質。

The general linear model is the backbone of first-level functional MRI analysis: each voxel's time series is decomposed into task regressors, nuisance regressors, and error. The estimate β is response magnitude under the model-defined contrast, not a direct readout of neural activity; assumptions about the haemodynamic response function, motion correction, and smoothing all change β. Forgetting this turns modelling choices into supposed properties of the brain.

$$Y = X\beta + \varepsilon$$

效果量把差異放回可比較的尺度。Cohen d 是兩組平均差除以合併標準差；它不告訴我們差異是否重要，只告訴我們差異相對變異有多大。臨床或教育重要性還需原始單位、基準率與代價。報告 d 而不報告原始平均與標準差，等於只給比例不給分子分母。

Effect sizes place differences on a comparable scale. Cohen's d is the mean difference divided by the pooled standard deviation; it says how large a difference is relative to variability, not whether it matters. Clinical or educational importance additionally requires raw units, base rates, and costs. Reporting d without raw means and standard deviations gives the ratio while withholding numerator and denominator.

$$d = \frac{M_1 - M_2}{SD_{pooled}}$$

小世界指數比較真實網絡與隨機網絡的群聚係數與路徑長度。σ 大於一表示群聚相對隨機網絡的優勢超過路徑劣勢，但 σ 對閾值與節點數敏感，單一 σ 不能證明網絡是為效率而演化。模塊性 Q 則量化社群劃分超出隨機期望的程度，解析度參數決定能看見多大的社群。

The small-world index compares clustering and path length in a real network against a random network. A value σ above one means the clustering advantage over random networks outweighs the path-length disadvantage, but σ is sensitive to threshold and node count, and a single σ cannot prove a network evolved for efficiency. Modularity Q quantifies how far a community partition exceeds random expectation, with a resolution parameter setting the size of communities that can be seen.

$$\sigma = \frac{C / C_{random}}{L / L_{random}}$$

$$Q = \frac{1}{2m}\sum_{ij}\left[A_{ij} - \gamma\frac{k_i k_j}{2m}\right]\delta(c_i, c_j)$$

突觸可塑性的學習規則可用赫布式更新的簡化式表示：權重改變與突觸前後活動的乘積成正比，再以衰減項防止無限增長。這是教學模型而非生物定律；真實長時程增強依賴 NMDA 受體的時序、鈣濃度與樹突位置。模型的價值在於產生可檢驗預測，例如配對時序反轉時增強應轉為抑制。

Synaptic learning rules can be expressed by a simplified Hebbian update: weight change is proportional to the product of pre- and postsynaptic activity, with a decay term preventing unbounded growth. This is a teaching model, not a biological law; real long-term potentiation depends on NMDA-receptor timing, calcium concentration, and dendritic location. A model's value lies in testable predictions, such as potentiation reversing to depression when pairing order reverses.

$$\Delta w_{ij} = \eta\, x_i y_j - \lambda w_{ij}$$

## 圖解一與圖解二 Figures One and Two

```mermaid
flowchart TD
    A[High-frequency stimulation 高頻刺激] --> B[NMDA receptor opens NMDA受體開啟]
    B --> C[Calcium influx 鈣離子流入]
    C --> D[CaMKII activation CaMKII活化]
    D --> E[AMPA receptor insertion AMPA受體插入]
    E --> F[Stronger synapse 突觸增強]
    F --> G[Protein synthesis and spine growth 蛋白合成與棘生長]
    G --> H[Durable memory trace 持久記憶痕跡]
```

```mermaid
flowchart LR
    Cue[Context cue 情境線索] --> Pro[Proactive control 主動控制]
    Conflict[Response conflict 反應衝突] --> Rea[Reactive control 反應性控制]
    ACC[Anterior cingulate 前扣帶皮層] -->|conflict signal 衝突訊號| DLPFC[Dorsolateral prefrontal cortex 背外側前額葉]
    Pro --> DLPFC
    Rea --> DLPFC
    DLPFC --> Bias[Top-down bias 自上而下偏置]
    Bias --> Out[Selected response 被選反應]
```


## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：功能定位對分布式加工

定位論的最強版本不是一區一功能，而是特化加約束：梭狀臉孔區對臉孔、視覺詞形區對文字、海馬對情節編碼的證據來自病灶、刺激與影像的匯聚，雙重分離難以用全腦均質解釋。特化使預測變得尖銳：損傷該區應選擇性損害該歷程，刺激該區應可預測地改變表現。沒有特化，任何結果都能事後說成網絡效應，理論便失去可證偽性。

The strongest localisationism is not one region per function but specialisation with constraints: evidence for the fusiform face area in face processing, the visual word form area in reading, and the hippocampus in episodic encoding converges across lesions, stimulation, and imaging, and double dissociations are hard to explain with a homogeneous brain. Specialisation sharpens predictions: damaging a region should selectively impair a process, and stimulating it should predictably change performance. Without specialisation, every result can be called a network effect post hoc and theory loses falsifiability.

分布式加工的最強版本指出，同一腦區參與多種任務，同一任務招募廣泛網絡，病灶後果取決於連接中斷而非局部組織喪失本身。臉孔辨識需要枕葉、梭狀迴、上顳溝與前顳葉的協同，任何節點的貢獻都由其連接定義。網絡病灶映射顯示，症狀常由共同連接迴路解釋得比病灶位置更好，這是定位論難以吸收的證據。

The strongest distributed account notes that each region participates in many tasks, each task recruits a broad network, and lesion consequences depend on disconnection rather than local tissue loss alone. Face recognition requires coordination among occipital cortex, fusiform gyrus, superior temporal sulcus, and anterior temporal lobe, with each node's contribution defined by its connections. Network lesion mapping shows symptoms are often explained better by a common connected circuit than by lesion location, evidence localisationism struggles to absorb.

綜合立場是特化的節點、分布的歷程：節點有計算偏好，但認知功能是網絡狀態而非節點財產。研究問題因此從「哪個腦區負責」改為「哪種節點組合與連接模式，在何種條件下，產生此行為」。這個改寫不是折衷辭令，而是改變實驗設計：需要擾動多個節點、量測連接改變，並預測行為的定量變化。

The synthesis is specialised nodes within distributed processes: nodes have computational preferences, but cognitive functions are network states, not node properties. The research question therefore shifts from which region is responsible to which combination of nodes and connections, under what conditions, produces the behaviour. This is not diplomatic compromise but a change in experimental design: perturb multiple nodes, measure connectivity change, and predict quantitative behavioural change.

### 根本分歧二：表徵主義對動態系統

表徵主義的最強版本有解碼證據支撐：多變量模式能分類受試者正在看的類別、回憶的項目甚至想像的內容，表徵相似性分析能檢驗腦的相似性結構是否符合某個認知模型。若模式攜帶可讀出的資訊且擾動模式改變行為，說神經活動表徵內容便不是比喻，而是因果主張。Kriegeskorte, Mur, and Bandettini (2008) 提出的表徵相似性分析正是為檢驗這類主張而設計。

The strongest representationalism rests on decoding evidence: multivariate patterns can classify the category a participant is viewing, the item being recalled, and even imagined content, while representational similarity analysis tests whether the brain's similarity structure matches a cognitive model. If patterns carry readable information and perturbing them changes behaviour, saying neural activity represents content is a causal claim, not a metaphor. Kriegeskorte, Mur, and Bandettini (2008) designed representational similarity analysis precisely to test such claims.

動態系統觀的最強版本反駁說，靜態模式是時間歷程的切片，認知本質在軌跡、振盪相位與狀態轉換之中。工作記憶的活動靜默表徵、決策的證據累積軌跡、語言理解的預測更新，都顯示同一內容可在不同時刻以不同形式存在。只看平均活化圖，就像只看長曝光照片來理解舞蹈：位置大致正確，動作全然消失。

The strongest dynamical-systems reply is that static patterns are slices of a temporal process, while cognition lives in trajectories, oscillation phase, and state transitions. Activity-silent working-memory representations, evidence-accumulation trajectories in decisions, and predictive updating in language comprehension all show the same content existing in different forms at different moments. Reading only mean activation maps is like understanding dance from a long-exposure photograph: positions roughly right, movement entirely gone.

綜合立場要求表徵主張附上時間座標：何種資訊、在何時、以何種格式、供哪個下游系統讀取。解碼成功只證明資訊存在，不證明大腦使用它；還需擾動證據與行為相關的試次層級分析。動態模型同樣必須預測可量測的軌跡而非只提供詞彙。兩邊的共同標準是：模型要能預測新資料的定量型態。

The synthesis requires representational claims to carry time coordinates: what information, when, in what format, read by which downstream system. Successful decoding proves information is present, not that the brain uses it; perturbation evidence and trial-level behavioural analyses are also needed. Dynamical models must likewise predict measurable trajectories rather than supply vocabulary. The shared standard is that a model must predict quantitative patterns in new data.

### 根本分歧三：神經還原對計算層級

神經還原的最強版本指出，心理歷程沒有脫離腦的實現，藥物、病灶與刺激能因果地改變記憶、意識與控制，任何計算模型若與神經事實矛盾便須修正。自由能原理等框架嘗試以單一原則統一知覺與行動，Friston (2010) 主張大腦是不斷最小化預測誤差的推論機器。這種還原的吸引力在於它承諾跨層級的統一解釋。

The strongest neural reductionism observes that mental processes have no realisation apart from the brain, that drugs, lesions, and stimulation causally change memory, consciousness, and control, and that any computational model contradicting neural facts must be revised. Frameworks such as the free-energy principle attempt to unify perception and action under one principle, with Friston (2010) proposing the brain as an inference machine continually minimising prediction error. The attraction of this reduction is its promise of unified cross-level explanation.

計算層級的最強版本援引多重可實現性：同一演算法可在不同神經基質上運行，理解排序演算法不需要電晶體物理。Marr 的層級區分提醒我們，計算問題、演算法與實現是三個不同問題，混為一談會產生範疇錯誤。純神經描述也面臨組合爆炸：十億個突觸狀態的清單不是理論，正如分子清單不是化學。

The strongest computational-level reply invokes multiple realisability: the same algorithm can run on different neural substrates, and understanding a sorting algorithm does not require transistor physics. Marr's levels remind us that the computational problem, the algorithm, and the implementation are three different questions, and conflating them commits a category error. Pure neural description also faces combinatorial explosion: a list of billions of synaptic states is not a theory, just as a list of molecules is not chemistry.

綜合立場是層級間的雙向約束：計算模型必須在神經上可實現，神經資料必須由計算問題組織才有意義。實務上，這意味著論文應明說自己在哪一層級提出主張、用哪一層級的證據檢驗。跨層級跳躍不是禁忌，但必須搭橋：說明演算法的每一步對應何種神經操作，以及橋樑失敗時哪個預測會先倒下。

The synthesis is bidirectional constraint between levels: computational models must be neurally realisable, and neural data become meaningful only when organised by a computational problem. In practice, a paper should state at which level its claim sits and with which level's evidence it is tested. Cross-level leaps are not forbidden but require bridges: specify which neural operation implements each algorithmic step, and which prediction falls first if the bridge fails.

## 十個深度問題 Ten Deep Questions

1. **抽象概念與具體物件的表徵有何神經差異？** What neurally distinguishes representations of abstract concepts from concrete objects?
2. **神經振盪的頻率與相位如何編碼認知內容？** How do oscillation frequency and phase encode cognitive content?
3. **腦網絡在任務中如何重構，重構的驅動力是甚麼？** How do brain networks reconfigure during tasks, and what drives reconfiguration?
4. **創意的新穎性與有用性分別由哪些迴路支援？** Which circuits support the novelty and the usefulness components of creativity?
5. **認知訓練的遷移上限由甚麼決定？** What determines the upper limit of transfer from cognitive training?
6. **預設模式網絡支持的是自我參照，還是一般的內部模擬？** Does the default mode network support self-reference specifically or internal simulation generally?
7. **迷幻狀態如何改變網絡整合與自我經驗？** How do psychedelic states alter network integration and self-experience?
8. **數字表徵是天生的量感，還是文化符號的產物？** Is number representation an innate sense of magnitude or a product of cultural symbols?
9. **睡眠不足先損害哪個認知成分，機制是甚麼？** Which cognitive component does sleep deprivation impair first, and by what mechanism?
10. **神經解碼的準確度到哪一點會威脅心理隱私？** At what decoding accuracy does neural decoding threaten mental privacy?

## 圖解三 Figure Three

```mermaid
flowchart TD
    Stim[Stimulus 刺激] --> Feed[Feedforward sweep 前饋掃描]
    Feed --> Uncon[Unconscious representation 無意識表徵]
    Uncon -->|recurrent processing 遞迴加工| Local[Local conscious content 局部意識內容]
    Local -->|global broadcast 全域廣播| Report[Reportable access 可報告通達]
    Report --> Action[Flexible action 靈活行動]
    Uncon --> Prime[Priming effects 啟動效應]
```


## 五個 Deep Dive Five Deep Dives

### Deep Dive 一：海馬迴路與記憶的兩種操作

齒狀迴、CA3 與 CA1 構成三突觸迴路：內嗅皮層輸入先經齒狀迴稀疏化，再由苔狀纖維投射至 CA3，CA3 經 Schaffer 側支投射至 CA1，最後輸出至下托與內嗅皮層。稀疏編碼使相似經驗的表徵重疊減少，遞迴的 CA3 則能在線索殘缺時補全。兩個操作方向相反，迴路的價值正在於依情境切換權重。

The dentate gyrus, CA3, and CA1 form the trisynaptic circuit: entorhinal input is first sparsified by the dentate gyrus, projected via mossy fibres to CA3, then via Schaffer collaterals to CA1, and finally output to subiculum and entorhinal cortex. Sparse coding reduces overlap between representations of similar experiences, while recurrent CA3 completes patterns from degraded cues. The operations pull in opposite directions, and the circuit's value lies in shifting their weights by context.

人類研究以高解析度功能磁振造影檢驗這些預測：相似誘餌被正確拒絕時，齒狀迴與 CA3 的模式較不重疊；把誘餌誤認為舊項目時，模式較像完成。這些結果與動物電生理方向一致，但人類影像的空間解析度與血流訊號的間接性意味著結論是匯聚而非直接觀察。把相關的模式差異說成已證明細胞機制，是層級跳躍。

Human studies test these predictions with high-resolution functional MRI: when similar lures are correctly rejected, dentate and CA3 patterns overlap less; when lures are mistaken for old items, patterns look more like completion. These results align with animal electrophysiology, but human imaging resolution and the indirectness of the blood-flow signal make the conclusion convergent rather than direct observation. Calling correlated pattern differences proof of a cellular mechanism is a level leap.

情緒調節記憶鞏固的路徑同樣需要分層：喚起引發去甲腎上腺素釋放，杏仁核活化增強海馬鞏固，於是情緒事件記得更牢。閃光燈記憶生動自信卻不保證準確，信心與準確度的分離提醒我們，主觀鮮活感是建構的產物而非錄影帶的回放。原稿說情緒增強以準確度為代價，較精確的說法是中央細節常增強、周邊細節常受損。

Emotional modulation of consolidation also needs layering: arousal triggers noradrenaline release, amygdala activation enhances hippocampal consolidation, and emotional events are retained more strongly. Flashbulb memories are vivid and confident without guaranteeing accuracy, and the dissociation between confidence and accuracy warns that subjective vividness is a construction, not a video replay. Where the source said emotional enhancement costs accuracy, the precise statement is that central details are often enhanced while peripheral details suffer.

### Deep Dive 二：工作記憶的三種維持機制

傳統觀點認為工作記憶由前額葉持續放電維持，延遲期間的神經活動承載內容。後續證據提出突觸機制：短暫活化留下突觸易化痕跡，內容以活動靜默方式保存，受到探測脈衝時才重新顯現。第三種觀點強調感覺皮層的表徵與注意刷新。三者並非互斥，不同負荷與干擾條件下主導機制可能不同。

The traditional view holds that working memory is maintained by persistent prefrontal firing, with delay-period activity carrying content. Later evidence proposed a synaptic mechanism: brief activation leaves facilitatory traces, content is stored in activity-silent form, and it re-emerges when probed by a pulse. A third view emphasises sensory-cortex representations refreshed by attention. The three are not mutually exclusive, and the dominant mechanism may vary with load and interference.

這場爭論的方法論教訓深刻：解碼不到不代表不存在，解碼得到不代表正在使用。活動靜默研究以經顱磁刺激脈衝把潛在表徵重新激活，證明資訊在無持續活動時仍存在。反之，持續活動可能反映預期、反應準備或時間流逝而非內容本身。每個主張都需要能區分替代解釋的操弄，而非更漂亮的解碼圖。

The methodological lesson is profound: failure to decode does not prove absence, and successful decoding does not prove use. Activity-silent studies use transcranial magnetic stimulation pulses to reactivate latent representations, proving information persists without sustained activity. Conversely, persistent activity may reflect anticipation, response preparation, or elapsed time rather than content itself. Every claim needs a manipulation that discriminates alternatives, not a prettier decoding plot.

臨床上，思覺失調的背外側前額葉工作記憶活化降低，但方向隨負荷而變：低負荷時過度活化、高負荷時活化不足，反映效率與容量曲線的移動而非簡單的不足。只報告單一負荷的組別差異，會把曲線問題誤述為點問題。這是認知神經科學的普遍陷阱：參數空間只取一點，結論卻寫成普遍性質。

Clinically, dorsolateral prefrontal activation during working memory in schizophrenia depends on load: hyperactivation at low load and hypoactivation at high load, reflecting a shifted efficiency-capacity curve rather than simple deficiency. Reporting a group difference at a single load misstates a curve problem as a point problem. This is a general trap in cognitive neuroscience: sampling one point in parameter space while writing conclusions as universal properties.

### Deep Dive 三：預設模式網絡的重新理解

預設模式網絡最初因在休息時活化、任務時受抑制而被稱為任務負性網絡。Raichle (2015) 回顧指出，這個命名誤導：該網絡支持自傳記憶、未來想像、心智漫遊與社會推論等內部導向認知。抑制程度取決於任務與內部歷程的競爭，而非網絡本身的開關。命名會塑造研究問題，錯誤命名能讓整個領域問錯問題十年。

The default mode network was first called task-negative because it activated at rest and deactivated during tasks. Raichle (2015) reviewed how the name misleads: the network supports internally directed cognition including autobiographical memory, future imagination, mind-wandering, and social inference. Deactivation magnitude depends on competition between task and internal processes, not on a network switch. Names shape research questions, and a wrong name can make a field ask the wrong question for a decade.

心智漫遊不是純粹的失敗：它與創意孵化、未來規劃和自我連續性有關，但也與任務錯誤和情緒低落相關。關鍵在於內容與控制的組合——自發且不自覺的漫遊不同於刻意的內部模擬。研究若只量漫遊頻率而不量其內容與元覺察，得到的相關將難以解釋。經驗取樣與神經影像結合，才能把主觀報告與網絡狀態對齊。

Mind-wandering is not pure failure: it relates to creative incubation, future planning, and self-continuity, but also to task errors and low mood. The key is the combination of content and control, since spontaneous unaware wandering differs from deliberate internal simulation. Studies measuring only wandering frequency without content and meta-awareness produce uninterpretable correlations. Combining experience sampling with neuroimaging aligns subjective report with network state.

冥想研究報告長期練習者預設模式活動降低、後扣帶與背外側前額葉連接改變。這些橫斷比較受自我選擇污染：能堅持多年冥想的人本來就不同。原稿稱冥想增加島葉與前扣帶灰質，證據多為小樣本橫斷研究，應降格為初步相關。隨機對照的縱貫設計與主動對照組，才是檢驗可塑性主張的最低門檻。

Meditation studies report reduced default-mode activity and altered posterior cingulate to dorsolateral prefrontal connectivity in long-term practitioners. Such cross-sectional comparisons are contaminated by self-selection: people who sustain years of practice differ from the outset. The source claim that meditation increases insula and anterior cingulate grey matter rests mostly on small cross-sectional samples and should be downgraded to preliminary correlation. Randomised longitudinal designs with active control groups are the minimum bar for plasticity claims.

### Deep Dive 四：分析管線如何製造與消除發現

功能磁振造影管線的每一步都是選擇：頭動校正、時間層校正、空間標準化、平滑核大小、高通濾波截止頻率。不同合理選擇能讓同一資料集的結論翻轉，多團隊分析研究已實證這一點。這不是造假，而是研究者自由度在複雜管線中的自然後果；解法是預先註冊、多管線規格曲線與公開程式碼。

Every step of a functional MRI pipeline is a choice: motion correction, slice-timing correction, spatial normalisation, smoothing kernel size, high-pass filter cut-off. Different reasonable choices can flip conclusions from the same dataset, as many-analysts studies have demonstrated. This is not fraud but the natural consequence of researcher degrees of freedom in complex pipelines; the remedies are pre-registration, multiverse specification curves, and open code.

多重比較校正決定假陽性的代價。全腦數萬體素逐一檢驗而不校正，必然產生大量假活化；族系錯誤率校正嚴格但可能過於保守，錯誤發現率校正控制的是發現中假陽性的比例。感興趣區分析若以同一資料定義區域再檢驗，便是循環分析，效果量必然膨脹。校正方法沒有唯一正確答案，但選擇必須事前說明並與主張強度匹配。

Multiple-comparisons correction sets the price of false positives. Testing tens of thousands of voxels without correction guarantees abundant false activations; family-wise error correction is strict but may be over-conservative, while false-discovery-rate correction controls the proportion of false positives among discoveries. Defining a region of interest from the same data used to test it is circular analysis and necessarily inflates effects. No correction method is uniquely correct, but the choice must be declared in advance and matched to claim strength.

機器學習把問題從何處活化改為模式攜帶甚麼資訊。多變量模式分析的交叉驗證若洩漏了測試資料的資訊，準確度會虛高；探照燈分析在每個體素鄰域重複分類，產生資訊地圖而非活化地圖。深度學習能捕捉非線性結構，卻以可解釋性與過擬合風險為代價。分類準確度是資訊存在的證據，不是機制的證據，這條界線在行銷語言中最常被抹去。

Machine learning shifts the question from where activation occurs to what information patterns carry. If cross-validation in multivariate pattern analysis leaks test-set information, accuracy is spuriously high; searchlight analysis repeats classification in each voxel neighbourhood, producing information maps rather than activation maps. Deep learning captures nonlinear structure at the cost of interpretability and overfitting risk. Classification accuracy is evidence that information exists, not evidence of mechanism, a boundary marketing language most often erases.

### Deep Dive 五：開放科學是認知神經科學的基礎設施

開放科學不是道德裝飾，而是錯誤修正的基礎設施。預先註冊在開放科學框架或 AsPredicted 上公開計劃，資料存入 OpenNeuro，活化圖存入 NeuroVault，分析以可重現管線公開。當資料與程式碼可被檢視，錯誤的半衰期縮短，累積科學才可能發生。封閉的流程則讓每個實驗室重蹈覆轍而不自知。

Open science is not moral decoration but error-correction infrastructure. Pre-registrations publish plans on the Open Science Framework or AsPredicted, data are deposited in OpenNeuro, activation maps in NeuroVault, and analyses are shared as reproducible pipelines. When data and code can be inspected, the half-life of errors shortens and cumulative science becomes possible. Closed workflows let every laboratory repeat the same mistakes unknowingly.

樣本量論證應從最小有意義效果出發，而非從慣例或經費倒推。序貫分析允許在預設規則下提前停止，能節省資源，但規則必須事前固定。貝葉斯方法提供證據支持虛無假設的量化，補足頻率學派只能拒絕或不拒絕的缺口。兩種框架回答不同問題，選哪一種應由研究問題決定，而非由哪個給出想要的結果決定。

Sample-size justification should start from the smallest meaningful effect, not from convention or budget backwards. Sequential analysis permits early stopping under pre-set rules and saves resources, but the rules must be fixed in advance. Bayesian methods quantify evidence for the null hypothesis, filling the frequentist gap of only rejecting or failing to reject. The frameworks answer different questions, and the choice should follow the research question, not whichever yields the desired result.

研究報告的寫作是推論的最後一關。摘要應含設計、樣本、主要效果量與區間；方法應詳盡到他人能重做；討論應區分資料支持的、資料提示的與純屬猜測的。原稿的篇幅與格式數字屬於課程慣例而非科學標準，真正的標準是可重現性：讀者能否僅憑報告與公開材料重建你的推論鏈。

Writing the report is the final stage of inference. The abstract should contain design, sample, primary effect size, and interval; methods should be detailed enough for others to repeat the work; discussion should separate what data support, what they suggest, and what is speculation. The source word counts and formats are course conventions, not scientific standards; the real standard is reproducibility: can a reader reconstruct your inferential chain from the report and public materials alone?

## 圖解四與圖解五 Figures Four and Five

```mermaid
graph TD
    PCC[Posterior cingulate 後扣帶] --- MPFC[Medial prefrontal 內側前額葉]
    PCC --- Prec[Precuneus 楔前葉]
    PCC --- AG[Angular gyrus 角迴]
    MPFC --- AG
    Prec --- AG
    PCC --- Hipp[Hippocampus 海馬]
    MPFC --- Hipp
```

```mermaid
sequenceDiagram
    participant R as Researcher 研究者
    participant P as Pre-registration 預先註冊
    participant D as Data 資料
    participant O as Open repository 公開倉庫
    R->>P: Specify hypotheses and plan 指定假設與計劃
    R->>D: Collect data 收集資料
    R->>D: Analyse as registered 按註冊分析
    R->>O: Share data and code 分享資料與程式碼
    O-->>R: Independent replication 獨立重現
```

```mermaid
stateDiagram-v2
    [*] --> Wake: 清醒 Wake
    Wake --> NREM: 入睡 Sleep onset
    NREM --> REM: 週期轉換 Cycle shift
    REM --> NREM: 週期轉換 Cycle shift
    REM --> Wake: 醒來 Awakening
    NREM --> Wake: 醒來 Awakening
```


## 深度問題詳解 Detailed Solutions to Deep Questions

### 詳解 1

抽象概念如正義、自由缺乏單一感官指涉，其表徵更依賴語言與情境，涉及前顳葉與下額迴的語意控制；具體物件則有豐富的感覺運動特徵，表徵分布於相應感覺皮層。雙重編碼理論預測具體詞因多一條意象路徑而記得更好。神經差異是梯度而非二分：抽象詞也有身體經驗根源，具體詞也需要語意整合。

Abstract concepts such as justice and freedom lack single sensory referents; their representations depend more on language and context, involving anterior temporal lobe and inferior frontal semantic control, whereas concrete objects have rich sensorimotor features distributed across corresponding sensory cortices. Dual-coding theory predicts concrete words are remembered better because of an additional imagery route. The neural difference is a gradient, not a dichotomy: abstract words have bodily roots and concrete words require semantic integration.

檢驗方法應控制詞頻、熟悉度與情緒效價，否則抽象與具體的差異只是這些混淆變項的影子。表徵相似性分析可檢驗抽象概念的相似性結構是否由社會與情緒特徵組織，具體概念是否由知覺特徵組織。若模型預測成功且跨語言一致，抽象表徵的組織原則便獲得實質支持。

Tests must control word frequency, familiarity, and emotional valence, otherwise abstract-concrete differences merely shadow these confounds. Representational similarity analysis can test whether abstract-concept similarity is organised by social and emotional features while concrete-concept similarity is organised by perceptual features. If such models predict successfully and consistently across languages, the organising principles of abstract representation gain substantive support.

### 詳解 2

振盪提供時間組織：θ 節律組織海馬序列與記憶編碼，γ 節律與局部加工及特徵綁定相關，θ 相位耦合 γ 幅度可能把多個項目嵌套進一個週期。相位編碼主張神經元放電的相位位置攜帶資訊，如海馬位置細胞的相位進動。這些機制把時間從背景變成編碼維度本身。

Oscillations provide temporal organisation: theta rhythm organises hippocampal sequences and memory encoding, gamma relates to local processing and feature binding, and theta-phase coupling of gamma amplitude may nest multiple items within one cycle. Phase coding holds that the phase at which neurons fire carries information, as in hippocampal place-cell phase precession. These mechanisms turn time from background into a coding dimension itself.

因果證據來自擾動：以節律性刺激同步或打亂特定頻率，若行為隨之可預測地改變，振盪便不只是伴隨現象。但刺激同時改變興奮性與注意，解釋須謹慎。頻率與功能的對應也不是一對一，同一頻段在不同迴路承擔不同工作，查表式解讀必然失敗。

Causal evidence comes from perturbation: if rhythmic stimulation entraining or disrupting a specific frequency predictably changes behaviour, the oscillation is more than an accompaniment. Stimulation also changes excitability and attention, however, so interpretation needs care. Frequency-to-function mapping is not one-to-one either; the same band does different work in different circuits, and lookup-table readings necessarily fail.

### 詳解 3

任務執行時，網絡由休息的模塊結構轉向任務特定的整合模式：額頂控制網絡與目標模塊的連接增強，預設模式活動相對降低。模塊間連接的彈性——節點跨時間改變社群歸屬的程度——預測學習與認知靈活性。重構的驅動力可能包括多巴胺調節、注意偏置與任務需求的預測訊號。

During task performance, networks shift from resting modular structure toward task-specific integration: frontoparietal control connections to target modules strengthen while default-mode activity relatively decreases. Flexibility of between-module connection, the degree to which nodes change community allegiance over time, predicts learning and cognitive flexibility. Drivers of reconfiguration may include dopaminergic modulation, attentional biasing, and predictive signals of task demand.

量測重構的困難在於時間尺度：血流訊號慢於神經動力學，滑動窗口的狀態可能混合真實轉換與噪聲。腦電圖與腦磁圖提供毫秒解析度，卻面臨來源定位的逆問題。多模態匯聚與生成模型是目前最可信的路徑，單一方法的重構主張應保持懷疑。

Measuring reconfiguration is hard because of timescales: the blood-flow signal is slower than neural dynamics, and sliding-window states may mix genuine transitions with noise. Electroencephalography and magnetoencephalography offer millisecond resolution but face the inverse problem of source localisation. Multimodal convergence with generative models is currently the most credible path, and single-method reconfiguration claims deserve scepticism.

### 詳解 4

創意需要產生與評估兩個階段的配合：預設模式網絡支援聯想生成與內部模擬，執行控制網絡支援篩選與修訂，顯著性網絡在兩者之間切換。新穎性偏向弱約束的聯想，有用性偏向強約束的評估，過早評估扼殺新穎，缺乏評估則只剩怪異。創意腦研究的一致結論是網絡合作而非單一創意中樞。

Creativity requires cooperation between generation and evaluation: the default mode network supports associative generation and internal simulation, the executive control network supports selection and revision, and the salience network switches between them. Novelty favours weakly constrained association, usefulness favours strongly constrained evaluation; premature evaluation kills novelty, while absent evaluation leaves mere oddity. The consistent finding is network cooperation, not a single creativity centre.

迷幻藥與創意的傳聞需要證據紀律：急性效應降低網絡分離、增加跨模塊連接，主觀新穎感上升，但受控任務的創意表現並未一致提升。主觀頓悟感與客觀產出品質是不同變項。把網絡熵增加直接等同創意提升，是把比喻當機制的典型錯誤。

Claims linking psychedelics and creativity need evidential discipline: acute effects reduce network segregation and increase cross-module connectivity, subjective novelty rises, but creative performance on controlled tasks does not consistently improve. Subjective insight and objective output quality are different variables. Equating increased network entropy directly with enhanced creativity is a textbook case of mistaking metaphor for mechanism.

### 詳解 5

認知訓練的證據型態清晰：近遷移可靠，遠遷移微弱且常在嚴格對照下消失。工作記憶訓練改善相似的工作記憶任務，卻很少提升智力測驗或學業成就。原稿說多成分執行功能訓練遷移較廣，證據至多是提示性；主動對照組、盲法與預先註冊的試驗給出的效果明顯較小。

The evidence pattern for cognitive training is clear: near transfer is reliable, far transfer is weak and often vanishes under rigorous controls. Working-memory training improves similar working-memory tasks but rarely raises intelligence-test scores or academic achievement. The source suggestion that multi-component executive training transfers more broadly is at best suggestive; trials with active controls, blinding, and pre-registration report markedly smaller effects.

遷移上限由歷程重疊決定：訓練改變的是任務特定的策略與表徵，而非通用容量。期待效應與安慰劑反應在商業訓練產品中尤其嚴重，因為使用者付費後傾向報告進步。誠實的結論不是訓練無用，而是收益的範圍必須如實標示，近遷移本身對特定復健目標仍有價值。

The transfer ceiling is set by process overlap: training changes task-specific strategies and representations, not general capacity. Expectancy and placebo effects are especially severe in commercial training products because paying users tend to report improvement. The honest conclusion is not that training is useless, but that the scope of benefit must be labelled truthfully; near transfer itself remains valuable for specific rehabilitation goals.


### 詳解 6

預設模式網絡在自我參照判斷、自傳回憶、未來想像與推測他人心智時都活化，共同點是建構脫離當前感官輸入的內部模型。自我只是最常被建構的模型之一，而非網絡的專屬功能。病灶與退化證據顯示，樞紐受損影響社會認知與自我連續性，支持其整合角色而非自我中樞說。

The default mode network activates during self-referential judgement, autobiographical recall, future imagination, and inferring others' minds; the common thread is constructing internal models decoupled from current sensory input. The self is merely the most frequently constructed model, not the network's exclusive function. Lesion and degeneration evidence shows hub damage affecting social cognition and self-continuity, supporting an integrative role rather than a self centre.

區分兩種解釋需要設計對照：自我參照但不需模擬的條件，對比非自我但需模擬的條件。若網絡追蹤模擬需求而非自我標籤，內部模擬說勝出。現有證據傾向後者，但自我相關刺激的情緒顯著性難以完全控制，結論應保留不確定性。

Distinguishing the accounts requires designed contrasts: self-referential conditions without simulation versus non-self conditions requiring simulation. If the network tracks simulation demand rather than self labelling, the internal-simulation account wins. Current evidence leans that way, but the emotional salience of self-related stimuli is hard to control fully, so uncertainty should be retained.

### 詳解 7

迷幻狀態的影像研究報告網絡分離降低、跨網絡連接增加、預設模式完整性下降，與自我消融的主觀報告相關。擾動複雜度與熵指標上升，提示腦動力學的可變性增加。這些是小樣本、急性給藥的研究，期望效應與生理變化難以排除，結論強度應與設計相稱。

Imaging studies of psychedelic states report reduced network segregation, increased cross-network connectivity, and decreased default-mode integrity, correlating with subjective ego dissolution. Perturbational complexity and entropy measures rise, suggesting increased variability of brain dynamics. These are small-sample acute-administration studies where expectancy and physiological changes are hard to exclude, and conclusion strength should match design.

臨床主張需要另一套標準：抗抑鬱等療效主張須由隨機對照試驗、適當盲法與長期追蹤裁決，機制故事不能代替療效證據。網絡改變與症狀改善的相關也不證明因果中介。把基礎神經科學的興奮直接轉成治療承諾，是本領域最需要抵抗的誘惑。

Clinical claims require a different standard: antidepressant or other therapeutic effects must be adjudicated by randomised controlled trials, adequate blinding, and long-term follow-up, and mechanistic stories cannot substitute for efficacy evidence. Correlation between network change and symptom improvement does not prove causal mediation either. Converting basic-neuroscience excitement directly into treatment promises is the temptation this field most needs to resist.

### 詳解 8

數字認知有兩層：近似數量系統能不依語言比較大小，在嬰兒與動物中存在，依賴頂內溝；精確符號算術則是文化學習的產物，招募語言與工作記憶迴路。原稿把數字認知列為開放問題，關鍵在於兩層如何銜接：符號如何嫁接在量感之上，教育如何改變這條嫁接。

Number cognition has two layers: an approximate number system compares magnitudes without language, exists in infants and animals, and depends on the intraparietal sulcus, while exact symbolic arithmetic is a cultural product recruiting language and working-memory circuits. The key open question is how the layers connect: how symbols are grafted onto magnitude sense, and how education changes that grafting.

數學專家的腦研究顯示，訓練改變表徵的效率與自動化程度，而非長出數學器官。距離效應與大小效應等行為標誌提示類比量表徵持續參與符號任務。把數學能力歸因於單一腦區或先天量感，都忽略了符號系統與教學的建構作用。

Studies of mathematical experts show training changing representational efficiency and automaticity rather than growing a mathematics organ. Behavioural signatures such as distance and size effects suggest analogue magnitude representation continues to participate in symbolic tasks. Attributing mathematical ability to a single region or innate magnitude sense ignores the constructive role of symbol systems and teaching.

### 詳解 9

睡眠不足最先損害的是警覺與持續注意：精神運動警覺任務的反應遲滯隨清醒時間累積，微睡眠侵入清醒狀態。工作記憶、決策與情緒調節隨後受損，前額葉功能對睡眠剝奪特別敏感。主觀睏倦感與客觀受損程度分離，人們系統性低估自己的受損，這使自我評估成為危險的儀表。

Sleep deprivation first impairs vigilance and sustained attention: lapses on the psychomotor vigilance task accumulate with time awake, and microsleeps intrude into wakefulness. Working memory, decision-making, and emotion regulation follow, with prefrontal function especially sensitive to sleep loss. Subjective sleepiness dissociates from objective impairment, and people systematically underestimate their own impairment, making self-assessment a dangerous gauge.

機制涉及腺苷累積的睡眠壓力、晝夜節律的警覺訊號與突觸穩態的失衡。補眠能部分回復警覺，但慢性限制的認知債務不易一次還清。原稿把睡眠與鞏固相連是正確方向，但睡眠不足的認知後果應以劑量反應曲線陳述，而非有無二分。

Mechanisms involve adenosine-mediated sleep pressure, circadian alerting signals, and disturbed synaptic homeostasis. Recovery sleep partly restores vigilance, but the cognitive debt of chronic restriction is not repaid in one night. Linking sleep to consolidation, as the source did, is the right direction, but cognitive consequences of sleep loss should be stated as dose-response curves rather than binary presence or absence.

### 詳解 10

神經解碼已能從影像模式分類知覺類別、回憶內容與意圖的粗粒度版本，但準確度、泛化與所需合作程度遠未達到讀心。受試者必須主動配合、長時間掃描，解碼器多為個人專屬模型。隱私威脅因此是漸進的：先受影響的是臨床與司法情境中被迫接受檢測的人，而非街頭路人。

Neural decoding can already classify perceived categories, recalled content, and coarse versions of intention from imaging patterns, but accuracy, generalisation, and required cooperation fall far short of mind reading. Participants must cooperate actively through long scans, and decoders are mostly person-specific models. The privacy threat is therefore gradual: those first affected are people compelled to undergo testing in clinical and legal settings, not passers-by.

自由意志的討論需要區分神經預測與決定論：能在意識報告前預測選擇，不等於選擇被外力強迫，也不自動取消責任歸屬的社會實踐。倫理框架應聚焦同意、資料所有權、次級使用與申訴權，而非等待哲學問題完全解決才立法。技術能力每前進一步，治理就應同步前進一步。

Discussion of free will must separate neural prediction from determinism: predicting a choice before conscious report does not mean the choice was externally forced, nor does it automatically abolish social practices of responsibility. Ethical frameworks should focus on consent, data ownership, secondary use, and rights of appeal rather than waiting for philosophical questions to be fully solved before legislating. Each step forward in technical capability should be matched by a step forward in governance.

## 總結 Conclusion

本章的五個心智模型構成一條推論鏈：方法決定證據上限，突觸與系統解釋記憶，廣播與整合競爭解釋意識，目標維持與衝突調整解釋控制，網絡組織把節點放回脈絡。三個根本分歧提醒我們，定位與分布、表徵與動態、神經與計算都不是要選邊的隊伍，而是要標明層級與時間座標的分析工具。

The chapter's five mental models form an inferential chain: methods set the ceiling of evidence, synapses and systems explain memory, broadcast and integration compete to explain consciousness, goal maintenance and conflict adjustment explain control, and network organisation returns nodes to their context. The three fundamental disagreements remind us that localisation versus distribution, representation versus dynamics, and neural versus computational levels are not teams to join but analytical tools requiring stated levels and time coordinates.

獨立研究項目的成敗不在結果是否漂亮，而在問題是否可檢驗、設計是否能區分替代解釋、分析是否事前承諾、結論是否與證據相稱。陰性結果若設計嚴謹，比陽性結果若管線彈性更有科學價值。帶走這套紀律，比帶走任何單一腦區的功能標籤都更接近認知神經科學的核心訓練。

An independent research project succeeds not by pretty results but by testable questions, designs that discriminate alternatives, analyses committed in advance, and conclusions proportioned to evidence. A negative result from a rigorous design has more scientific value than a positive result from a flexible pipeline. Carrying away this discipline comes closer to the core training of cognitive neuroscience than carrying away any single region's functional label.

## 參考文獻 References

- Baddeley, A. (2003). Working memory: Looking back and looking forward. *Nature Reviews Neuroscience*, 4(10), 829–839.
- Botvinick, M. M., Braver, T. S., Barch, D. M., Carter, C. S., & Cohen, J. D. (2001). Conflict monitoring and cognitive control. *Psychological Review*, 108(3), 624–652.
- Braver, T. S. (2012). The variable nature of cognitive control: A dual mechanisms framework. *Trends in Cognitive Sciences*, 16(2), 106–113.
- Bullmore, E., & Sporns, O. (2009). Complex brain networks: Graph theoretical analysis of structural and functional systems. *Nature Reviews Neuroscience*, 10(3), 186–198.
- Dehaene, S. (2014). *Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts*. Viking.
- Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience*, 11(2), 127–138.
- Kandel, E. R., Schwartz, J. H., Jessell, T. M., Siegelbaum, S. A., & Hudspeth, A. J. (2013). *Principles of Neural Science* (5th ed.). McGraw-Hill.
- Kriegeskorte, N., Mur, M., & Bandettini, P. A. (2008). Representational similarity analysis: Connecting the branches of systems neuroscience. *Frontiers in Systems Neuroscience*, 2, 4.
- Miller, E. K., & Cohen, J. D. (2001). An integrative theory of prefrontal cortex function. *Annual Review of Neuroscience*, 24, 167–202.
- Oizumi, M., Albantakis, L., & Tononi, G. (2014). From the phenomenology to the mechanisms of consciousness: Integrated information theory 3.0. *PLoS Computational Biology*, 10(5), e1003588.
- Poldrack, R. A. (2011). Inferring mental states from neuroimaging data: From reverse inference to large-scale decoding. *Neuron*, 72(5), 692–697.
- Raichle, M. E. (2015). The brain's default mode network. *Annual Review of Neuroscience*, 38, 433–447.
- Sporns, O. (2010). *Networks of the Brain*. MIT Press.
- Squire, L. R. (2004). Memory systems of the brain: A brief history and current perspective. *Neurobiology of Learning and Memory*, 82(3), 171–177.
