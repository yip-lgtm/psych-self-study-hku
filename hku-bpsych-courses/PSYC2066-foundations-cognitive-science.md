# PSYC2066 — Foundations of Cognitive Science 認知科學基礎

HKU BPsych 6 credits，認知科學範疇。認知科學是跨學科研究心智的
綱領：認知心理學、神經科學、語言學、人工智能、哲學與人類學
共享一個問題——感知、記憶、語言、推理如何由物理系統實現？
本課程梳理其概念地基：表徵、計算、模組、學習與具身，
以及這些概念之間的張力。

HKU BPsych, 6 credits, in the area of cognitive science. Cognitive science is an interdisciplinary programme for studying the mind: cognitive psychology, neuroscience, linguistics, artificial intelligence, philosophy and anthropology share a single question — how are perception, memory, language and reasoning realised by a physical system? This course sets out its conceptual foundations: representation, computation, modules, learning and embodiment, together with the tensions among these concepts.

本教材保留原有骨幹：Newell 與 Simon（1972）的物理符號系統假說、
Rumelhart 與 McClelland（1986）的平行分佈加工、Kahneman（2011）
的雙歷程框架、Fodor（1983）的模組論、Lakoff 與 Johnson（1999）
與 Clark（1997）的具身與延伸認知。原稿無關的物理公式已移除，
改以認知科學自身的量化關係取代。

This teaching material retains the original backbone: Newell and Simon's (1972) physical symbol system hypothesis, Rumelhart and McClelland's (1986) parallel distributed processing, Kahneman's (2011) dual-process framework, Fodor's (1983) modularity thesis, and Lakoff and Johnson's (1999) and Clark's (1997) embodied and extended cognition. Unrelated physics formulae in the original draft have been removed and replaced with quantitative relations from cognitive science itself.

學習目標：能比較符號與連接主義的表徵觀、用 Marr（1982）三層
分析拆解一個認知能力、評估中文房間等哲學論證、並判斷深度學習
對認知理論的真正含義。

Learning objectives: to be able to compare symbolist and connectionist views of representation, to use Marr's (1982) three-level analysis to dissect a cognitive capacity, to evaluate philosophical arguments such as the Chinese Room, and to judge what deep learning truly implies for cognitive theory.

## 關鍵概念雙語對照表 / Key Concepts Bilingual Glossary

| 中文 | English | 定義要點 |
|---|---|---|
| 表徵 | Representation | 內部狀態承載關於世界的資訊 |
| 計算主義 | Computationalism | 認知是對表徵的規則化操作 |
| 物理符號系統 | Physical symbol system | 以符號結構與程序實現智能的系統 |
| 連接主義 | Connectionism | 知識分佈於神經網絡連接權重 |
| 平行分佈加工 | Parallel distributed processing | 大量簡單單位並行傳遞激活 |
| 系統性 | Systematicity | 理解一句話蘊含理解其結構變體 |
| 組合性 | Compositionality | 整體意義由部分與結構決定 |
| 模組論 | Modularity | 專門化、封裝的認知子系統 |
| 信息封裝 | Informational encapsulation | 模組不能取用中央知識 |
| 具身認知 | Embodied cognition | 認知依賴身體結構與感覺運動經驗 |
| 延伸心智 | Extended mind | 認知歷程可延伸至外部工具 |
| 雙歷程理論 | Dual-process theory | 快速直覺與慢速分析兩類歷程 |
| 認知架構 | Cognitive architecture | 固定結構加知識構成的統一理論 |
| 湧現 | Emergence | 高層性質由低層交互產生 |
| 中文房間 | Chinese Room | Searle 反對強人工智能的思想實驗 |
| 預測加工 | Predictive processing | 大腦以預測誤差更新世界模型 |

## 核心心智模型 1：計算主義——心智作為符號計算

Newell 與 Simon（1972）提出物理符號系統假說：具備符號結構與
操作程序的系統，足以實現一般智能行動。Chomsky（1965）把
語法寫成生成規則，展示語言能力可用形式系統刻畫。此綱領的
力量在於精確：理論必須能運行，含糊的直覺被迫變成算法。
1997 年 Deep Blue 以搜尋與評估函數擊敗國際象棋世界冠軍
卡斯帕羅夫，證明符號計算在封閉、規則明確的領域威力巨大。

Newell and Simon (1972) proposed the physical symbol system hypothesis: a system equipped with symbol structures and operating procedures is sufficient to realise general intelligent action. Chomsky (1965) wrote grammar as generative rules, showing that linguistic capacity can be characterised by a formal system. The strength of this programme lies in its precision: a theory must be able to run, and vague intuition is forced to become an algorithm. In 1997, Deep Blue, using search and an evaluation function, defeated the world chess champion Kasparov, proving that symbol computation is enormously powerful in closed domains with clear rules.

符號觀的核心承諾是表徵的離散性與組合性：思想由可重組的
成分構成，故理解「狗咬人」者自動能理解「人咬狗」。
Fodor 與 Pylyshyn（1988）以系統性與生產性論證，任何認知
架構必須具備類似語言的組合結構，否則無法解釋思想的系統性。

The core commitment of the symbol view is the discreteness and compositionality of representation: thought is composed of recombinable constituents, so someone who understands "the dog bites the person" can automatically understand "the person bites the dog". Fodor and Pylyshyn (1988) argued from systematicity and productivity that any cognitive architecture must possess a language-like compositional structure, otherwise it cannot explain the systematicity of thought.

弱點在常識與感知：符號從何而來（符號接地問題）、框架問題
（行動後甚麼保持不變）、以及脆弱性——規則系統在訓練範圍外
崩潰。這些弱點催生了連接主義與具身轉向，但計算的抽象層次
並未被拋棄，而是被重新定位。

Its weaknesses lie in common sense and perception: where symbols come from (the symbol grounding problem), the frame problem (what remains unchanged after an action), and brittleness — rule systems collapse outside the range they were trained on. These weaknesses gave rise to connectionism and the embodied turn, but the abstract level of computation was not abandoned; rather, it was repositioned.

```mermaid
flowchart TD
    A["感知輸入"] --> B["符號表徵"]
    B --> C["規則操作與搜尋"]
    C --> D["決策"]
    D --> E["行動輸出"]
    E --> A
    F["知識庫"] --> C
```

## 核心心智模型 2：連接主義——分佈式表徵與學習

Rumelhart 與 McClelland（1986）的平行分佈加工（PDP）主張：
知識不存在於離散符號，而分佈於大量簡單單位的連接權重；
概念是激活模式，學習是權重調整。網絡的標準運算可寫為：

Rumelhart and McClelland's (1986) parallel distributed processing (PDP) holds that knowledge does not reside in discrete symbols but is distributed across the connection weights of large numbers of simple units; a concept is a pattern of activation, and learning is adjustment of weights. The standard operation of a network can be written as:

$$a_j = f\left(\sum_i w_{ij} a_i + b_j\right)$$

$$ \Delta w_{ij} = -\eta \frac{\partial L}{\partial w_{ij}} $$

前式是激活傳播，後式是誤差反向傳播的學習規則，$\eta$ 為
學習率，$L$ 為損失。Rumelhart 與 McClelland 的動詞過去式
網絡僅從例子學習，便重現兒童過度規則化（說出 goed）的
發展曲線，無需內置規則——這是連接主義的標誌性示範，
亦引發 Pinker 與 Prince（1988）的著名批評：網絡的輸入
表徵已偷偷編入語言學知識，且表現與兒童真實錯誤模式不完全吻合。

The first expression is activation propagation, and the second is the learning rule of error backpropagation, where $\eta$ is the learning rate and $L$ is the loss. Rumelhart and McClelland's verb past-tense network, learning only from examples, reproduced the developmental curve of children's over-regularisation (saying "goed") without any built-in rules — this is connectionism's signature demonstration, and it also provoked Pinker and Prince's (1988) famous criticism: the network's input representation had already quietly encoded linguistic knowledge, and its performance did not fully match children's real error patterns.

連接主義的優勢是優雅退化、模式補全、從例子學習與生物
合理性；弱點是系統性、變量綁定與一次性學習。當代深度學習
繼承 PDP 路線並以規模與數據突破感知與語言任務，但其
泛化方式與人類是否相同，仍是開放問題。

Connectionism's strengths are graceful degradation, pattern completion, learning from examples and biological plausibility; its weaknesses are systematicity, variable binding and one-shot learning. Contemporary deep learning inherits the PDP route and, through scale and data, has broken through on perception and language tasks, but whether its way of generalising is the same as humans' remains an open question.

```mermaid
flowchart LR
    A["輸入層"] --> B["隱藏層"]
    B --> C["輸出層"]
    C --> D["誤差"]
    D -.->|"反向傳播調整權重"| B
    D -.->|"調整權重"| A
```

## 核心心智模型 3：雙歷程——快速直覺與慢速分析

Kahneman（2011）以系統一（快速、自動、聯想）與系統二
（慢速、費力、規則化）總結數十年判斷與決策研究。
Evans 與 Stanovich（2013）澄清：這不是大腦中兩個器官，
而是兩類歷程的家族，關鍵區別在是否需要工作記憶與
去耦表徵。認知反思測驗（Frederick，2005）三道題誘發
直覺錯答，大學生全對比例甚低，顯示分析歷程常不介入。

Kahneman (2011) used System 1 (fast, automatic, associative) and System 2 (slow, effortful, rule-based) to summarise decades of research on judgement and decision-making. Evans and Stanovich (2013) clarified that these are not two organs in the brain but two families of processes, the key distinction being whether working memory and decoupled representations are required. The three items of the Cognitive Reflection Test (Frederick, 2005) elicit intuitive wrong answers, and the proportion of university students answering all of them correctly is very low, showing that analytic processes often do not intervene.

雙歷程解釋啟發法與偏差：可得性、代表性、錨定是系統一
的捷徑，多數時候有效，特定情境系統性出錯。專家直覺
（棋手、消防員）亦是系統一，但經長期訓練校準；
直覺不可靠與直覺是專業的結論並不矛盾，關鍵在環境
是否提供有效線索與及時回饋（Kahneman 與 Klein，2009）。

Dual-process theory explains heuristics and biases: availability, representativeness and anchoring are System 1 shortcuts, effective most of the time but systematically erroneous in particular situations. Expert intuition (that of chess players and firefighters) is also System 1, but calibrated by long training; the conclusions that intuition is unreliable and that intuition is expertise do not contradict each other — the key is whether the environment provides valid cues and timely feedback (Kahneman and Klein, 2009).

批評指出二分過簡：歷程連續譜、系統二亦可自動化、
標籤有事後歸類之嫌。成熟用法是把它當分析工具，
指定任務中哪類歷程主導、如何用程序（清單、冷卻期、
獨立判斷）讓分析介入。

Critics point out that the dichotomy is oversimplified: processes form a continuum, System 2 can also become automated, and the labels look like post hoc classification. The mature use is to treat it as an analytic tool, specifying which kind of process dominates in a task and how procedures (checklists, cooling-off periods, independent judgement) can make analysis intervene.

```mermaid
sequenceDiagram
    participant S as 刺激
    participant F as 快速歷程
    participant A as 分析歷程
    S->>F: 自動產生直覺答案
    F->>A: 答案與信心
    alt 衝突被偵測且有資源
        A->>A: 去耦表徵與規則運算
        A-->>S: 修正答案
    else 無介入
        F-->>S: 直覺答案輸出
    end
```

## 核心心智模型 4：模組論——專門化與封裝

Fodor（1983）主張輸入系統（視覺、語言解析）是模組：
領域專門、強制運作、速度快、信息封裝——視覺錯覺明知
是錯覺仍持續，因為視覺模組取用不到中央知識。
Chomsky（1980）主張語法知識是專門模組，有別於一般認知。

Fodor (1983) argued that input systems (vision, language parsing) are modules: domain-specific, mandatory in operation, fast, and informationally encapsulated — a visual illusion persists even when one knows it is an illusion, because the visual module cannot access central knowledge. Chomsky (1980) argued that grammatical knowledge is a specialised module, distinct from general cognition.

模組論的證據包括雙重分離：腦損傷可損語言而保留其他能力，
或反之；以及發展障礙的選擇性受損。但封裝的強版本受
挑戰：注意力與期望確實影響早期感知，跨模態整合普遍存在。
Karmiloff-Smith（1992）提出發展性模組化：模組是發展的
產物而非先天給定，表徵重述使知識逐漸可及。

Evidence for modularity includes double dissociations: brain damage can impair language while sparing other abilities, or vice versa; and the selective impairment seen in developmental disorders. But the strong version of encapsulation is challenged: attention and expectation do affect early perception, and cross-modal integration is ubiquitous. Karmiloff-Smith (1992) proposed developmental modularisation: modules are products of development rather than innately given, and representational redescription gradually makes knowledge accessible.

當代共識偏向程度問題：專門化真實存在，封裝是相對的；
網絡神經科學顯示專門區域嵌在大型網絡中，功能由連接
模式決定。模組與分佈之爭，逐漸轉化為「專門化如何從
學習與演化中產生」的問題。

The contemporary consensus leans towards a matter of degree: specialisation is real, and encapsulation is relative; network neuroscience shows that specialised regions are embedded in large-scale networks, with function determined by patterns of connection. The dispute between modules and distribution is gradually turning into the question of how specialisation arises from learning and evolution.

```mermaid
classDiagram
    class 輸入系統 {
        領域專門
        強制運作
        信息封裝
    }
    class 中央系統 {
        信念固化
        跨域整合
        非封裝
    }
    class 視覺模組
    class 語言解析模組
    輸入系統 <|-- 視覺模組
    輸入系統 <|-- 語言解析模組
    輸入系統 --> 中央系統 : 輸出表徵
```

## 核心心智模型 5：具身、延伸與情境認知

具身認知主張認知依賴身體：Lakoff 與 Johnson（1999）論證
抽象概念以感覺運動隱喻為根；Glenberg 等人的實驗顯示，
句子描述的動作方向與讀者身體動作衝突時理解變慢，
提示語言理解涉及情境模擬。Clark（1997，2008）進一步
主張認知延伸至環境：筆記本、手機與工作空間若功能上
與內部記憶等同，便是認知系統的一部分（延伸心智論題，
Clark 與 Chalmers，1998）。

Embodied cognition holds that cognition depends on the body: Lakoff and Johnson (1999) argued that abstract concepts are rooted in sensorimotor metaphors; experiments by Glenberg and others show that comprehension slows when the direction of movement described by a sentence conflicts with the reader's bodily movement, suggesting that language comprehension involves situated simulation. Clark (1997, 2008) further argued that cognition extends into the environment: if a notebook, a phone and a workspace are functionally equivalent to internal memory, they are part of the cognitive system (the extended mind thesis, Clark and Chalmers, 1998).

強具身主張（表徵根本不需要）證據薄弱，弱具身（身體影響
認知）證據扎實。預測加工框架嘗試整合：大腦是預測機器，
以生成模型預測感覺輸入，只傳遞預測誤差：

Evidence for the strong embodied claim (that representation is not needed at all) is weak, while evidence for weak embodiment (that the body influences cognition) is solid. The predictive processing framework attempts an integration: the brain is a prediction machine, using a generative model to predict sensory input and passing on only prediction error:

$$\varepsilon = sensory\ input - prediction$$

$$P(model \mid data) \propto P(data \mid model) \times P(model)$$

行動本身是改變輸入以符合預測的手段，感知與行動在
主動推論中統一。此框架有整合野心，亦面臨可證偽性的
質疑：任何結果似乎都能事後以預測誤差敘述。

Action itself is a means of changing the input so that it matches the prediction, and perception and action are unified in active inference. This framework has integrative ambitions, and it also faces questions about falsifiability: any result seems capable of being narrated after the fact in terms of prediction error.

```mermaid
stateDiagram-v2
    [*] --> 預測
    預測 --> 比較: 感覺輸入到達
    比較 --> 更新模型: 預測誤差大
    比較 --> 行動: 以行動改變輸入
    更新模型 --> 預測
    行動 --> 預測
```

## 根本分歧 1：符號還是分佈式激活？

甲方（符號主義）最強論點：系統性與組合性是思想的標誌，
只有具組合結構的表徵能解釋為何理解一句話蘊含理解其
變體；連接網絡的成功依賴設計者編入的結構，且在系統性
泛化測試中屢屢失敗（Fodor 與 Pylyshyn，1988）。

Side A (symbolism), strongest argument: systematicity and compositionality are the hallmarks of thought, and only representations with compositional structure can explain why understanding one sentence implies understanding its variants; the successes of connectionist networks depend on structure encoded by their designers, and they repeatedly fail systematic generalisation tests (Fodor and Pylyshyn, 1988).

乙方（連接主義）最強論點：大腦沒有符號處理器，知識的
分佈式儲存解釋優雅退化、相似性效應與學習發展；
深度網絡在語言與感知達到實用水平，證明分佈式表徵
足以承載複雜結構，符號或許是湧現的近似而非地基。

Side B (connectionism), strongest argument: the brain has no symbol processor, and the distributed storage of knowledge explains graceful degradation, similarity effects and learning development; deep networks have reached a practical level in language and perception, proving that distributed representations are sufficient to carry complex structure, and symbols may be an emergent approximation rather than the foundation.

裁決：混合架構是當前前沿——神經網絡學習表徵，
符號結構提供組合與推理的腳手架；或以注意力機制實現
變量綁定。爭論的焦點已從「哪個是真的」轉為「哪種
歸納偏置在何種任務、何種數據量下最有效」。

Verdict: hybrid architectures are the current frontier — neural networks learn representations, while symbolic structures provide a scaffold for composition and reasoning; or attention mechanisms realise variable binding. The focus of the debate has shifted from "which one is true" to "which inductive bias is most effective for which task and with how much data".

## 根本分歧 2：認知需要身體嗎？

甲方（具身）最強論點：概念源於感覺運動經驗，身體形態
塑造感知範疇，機器人學顯示脫離身體的智能在真實世界
脆弱；發展上，嬰兒先以身體探索世界，認知由此生長。

Side A (embodied), strongest argument: concepts originate in sensorimotor experience, bodily form shapes perceptual categories, and robotics shows that intelligence detached from a body is brittle in the real world; developmentally, infants first explore the world with their bodies, and cognition grows from this.

乙方（離身）最強論點：數學推理、邏輯與抽象規劃可在
純表徵層面理解，身體影響是調節而非構成；同一算法
可在不同基底運行，多重可實現性是認知科學的基石。

Side B (disembodied), strongest argument: mathematical reasoning, logic and abstract planning can be understood at a purely representational level, and bodily influence is modulation rather than constitution; the same algorithm can run on different substrates, and multiple realisability is a cornerstone of cognitive science.

裁決：分層次回答。感知與行動控制深度具身；抽象推理
借用感覺運動資源但可部分去耦。具身是重要的約束與
來源，不是取消表徵的理由。

Verdict: answer by level. Perception and action control are deeply embodied; abstract reasoning borrows sensorimotor resources but can be partly decoupled. Embodiment is an important constraint and source, not a reason to abolish representation.

## 根本分歧 3：強人工智能——計算機能真正理解嗎？

甲方最強論點：若系統在所有行為測試上與理解者無異，
堅持它不理解只是生物沙文主義；功能主義主張心智狀態
由功能角色定義，基底無關。

Side A's strongest argument: if a system is indistinguishable from an understander on all behavioural tests, insisting that it does not understand is merely biological chauvinism; functionalism holds that mental states are defined by their functional roles, independent of substrate.

乙方最強論點：Searle（1980）的中文房間顯示，依規則
操作符號可產生正確輸出而操作者毫無理解，語法不等於
語義；意義需要因果接地與主觀體驗，模擬理解不等於理解。

Side B's strongest argument: Searle's (1980) Chinese Room shows that operating on symbols according to rules can produce correct output while the operator has no understanding at all — syntax is not semantics; meaning requires causal grounding and subjective experience, and simulated understanding is not understanding.

裁決：中文房間成功反駁「程序即理解」的粗糙版本，
但系統回應（理解在整個系統而非操作者）與機器人回應
（接地後語義浮現）使論證未成定局。當代大型語言模型的
表現迫使雙方更新：行為證據愈強，純哲學直覺的權重愈低，
但意識與理解的判準仍未有共識。

Verdict: the Chinese Room successfully refutes the crude version of "a programme is understanding", but the systems reply (understanding resides in the whole system rather than the operator) and the robot reply (semantics emerges once the system is grounded) leave the argument unsettled. The performance of contemporary large language models forces both sides to update: the stronger the behavioural evidence, the less weight pure philosophical intuition carries, yet there is still no consensus on the criteria for consciousness and understanding.

## 深度理解問題

1. 中文房間論證的結構是甚麼？主要回應有哪些？

   What is the structure of the Chinese Room argument? What are the main replies to it?

2. Marr 三層分析為何重要？舉一能力作三層拆解。

   Why is Marr's three-level analysis important? Take one capacity and dissect it at the three levels.

3. 認知架構是甚麼？ACT-R 與 SOAR 如何實現？

   What is a cognitive architecture? How do ACT-R and SOAR realise one?

4. PDP 為何難以處理層次結構與組合性？

   Why does PDP have difficulty handling hierarchical structure and compositionality?

5. Marr 的視覺框架內容與遺產是甚麼？

   What is the content and legacy of Marr's framework for vision?

6. 湧現是甚麼？認知是湧現性質嗎？

   What is emergence? Is cognition an emergent property?

7. Broca 區與 Wernicke 區在語言外有何功能？

   What functions do Broca's area and Wernicke's area have beyond language?

8. 工作記憶與情景記憶的神經基礎與計算對應是甚麼？

   What are the neural bases and computational counterparts of working memory and episodic memory?

9. 深度學習與符號人工智能的差異與局限是甚麼？

   What are the differences between, and limitations of, deep learning and symbolic artificial intelligence?

10. 如何設計模擬類比推理的認知架構？

   How would one design a cognitive architecture that simulates analogical reasoning?

## Deep Dive 1：Marr 三層分析

Marr（1982）區分計算層（解決甚麼問題、為何）、算法與
表徵層（如何解決）、實現層（何種物理基底）。視覺的
計算問題是從二維投影回復三維結構，這是逆問題，
須靠自然約束假設求解。三層區分的價值在防止層次混淆：
神經元放電不能直接回答算法問題，行為正確亦不證明
算法相同。同一計算問題可有多種算法，同一算法可在
不同基底實現——這是跨學科合作的共同語言。

Marr (1982) distinguished the computational level (what problem is being solved, and why), the algorithmic and representational level (how it is solved), and the implementational level (in what physical substrate). The computational problem of vision is recovering three-dimensional structure from a two-dimensional projection; this is an inverse problem and must be solved by relying on assumptions about natural constraints. The value of the three-level distinction lies in preventing confusion of levels: neuronal firing cannot directly answer an algorithmic question, and correct behaviour does not prove that the algorithm is the same. The same computational problem can have many algorithms, and the same algorithm can be realised in different substrates — this is the common language of interdisciplinary collaboration.

```mermaid
mindmap
  root((Marr 三層))
    計算層
      問題與目標
      約束假設
    算法層
      表徵格式
      運算程序
    實現層
      神經迴路
      硬件基底
```

## Deep Dive 2：認知架構 ACT-R 與 SOAR

認知架構企圖以固定結構加知識，統一解釋多種任務。
Anderson 等人的 ACT-R 區分陳述性記憶（知識塊）與
程序性記憶（產生式規則），並以激活方程模擬提取速度：

A cognitive architecture attempts to explain many tasks in a unified way with a fixed structure plus knowledge. Anderson and colleagues' ACT-R distinguishes declarative memory (chunks of knowledge) from procedural memory (production rules), and models retrieval speed with an activation equation:

$$A_i = B_i + \sum_j W_j S_{ji}$$

知識塊激活由基礎激活與情境線索擴散決定，提取時間與
激活成反比，成功預測記憶與學習曲線。Newell 的 SOAR
以問題空間與組塊學習為核心，經驗自動編譯為新規則。
架構的價值在可證偽性：參數跨任務固定，錯誤預測
迫使理論修正，而非逐任務調整。

A chunk's activation is determined by its base-level activation and the spreading of activation from contextual cues, retrieval time is inversely related to activation, and this successfully predicts memory and learning curves. Newell's SOAR centres on problem spaces and chunking-based learning, with experience automatically compiled into new rules. The value of an architecture lies in its falsifiability: parameters are fixed across tasks, and failed predictions force the theory to be revised rather than adjusted task by task.

## Deep Dive 3：語言、模組與腦區再思考

Broca 區（左下額回）與語言產生、句法加工相關，
亦參與動作排序、工作記憶與音樂結構；Wernicke 區
（左後顳葉）與語音—意義映射相關，亦參與一般語義
整合。現代觀點是雙流模型（Hickok 與 Poeppel，2007）：
腹側流映射聲音至意義，背側流映射聲音至發音動作。
腦區不是功能標籤的住所，而是網絡節點；同一區域
多功能、同一功能多區域，是常態而非例外。

Broca's area (the left inferior frontal gyrus) is related to language production and syntactic processing, and also participates in action sequencing, working memory and musical structure; Wernicke's area (the left posterior temporal lobe) is related to mapping speech sounds to meaning, and also participates in general semantic integration. The modern view is the dual-stream model (Hickok and Poeppel, 2007): the ventral stream maps sound to meaning, and the dorsal stream maps sound to articulatory action. A brain region is not the residence of a functional label but a node in a network; one region serving many functions and one function involving many regions is the norm rather than the exception.

## Deep Dive 4：記憶系統與計算對應

工作記憶（Baddeley，2000）含語音環、視覺空間畫板、
情景緩衝與中央執行，容量約四個組塊（Cowan，2001），
對應計算上的暫存與操作空間。情景記憶依賴海馬體的
模式分離與補全：編碼時分離相似經驗，提取時由部分
線索補全整體——這正是連接網絡的聯想記憶運算。
遺忘不全是衰退，干擾與提取失敗佔重要部分；
間隔重複與提取練習的學習效應，可由激活與存儲強度
的區分解釋（Bjork，1994）。

Working memory (Baddeley, 2000) comprises the phonological loop, the visuospatial sketchpad, the episodic buffer and the central executive, with a capacity of about four chunks (Cowan, 2001), corresponding computationally to a temporary store and workspace for manipulation. Episodic memory depends on pattern separation and pattern completion in the hippocampus: similar experiences are separated during encoding, and at retrieval the whole is completed from partial cues — this is exactly the associative-memory operation of a connectionist network. Forgetting is not entirely decay; interference and retrieval failure account for an important part of it, and the learning effects of spaced repetition and retrieval practice can be explained by the distinction between activation strength and storage strength (Bjork, 1994).

```mermaid
timeline
    title 認知科學里程碑
    1956 : 達特茅斯會議與認知革命
    1972 : 物理符號系統假說
    1982 : Marr 視覺理論
    1986 : 平行分佈加工
    1998 : 延伸心智論題
    2012 : 深度學習突破圖像識別
```

## Deep Dive 5：類比推理與結構映射

Gentner（1983）的結構映射理論主張類比是關係結構的
對齊：原子如太陽系，映射的是「繞行」關係而非表面
相似。類比需要表徵對齊、推論投射與評估三步，
工作記憶負荷高，故兒童與新手易被表面相似俘獲。
設計模擬架構須含：關係式表徵、工作記憶中的對齊
搜尋、系統性原則（偏好深層關係系統）、以及從類比
學習新範疇的機制。此領域是符號與連接之爭的試金石：
純分佈式系統擅長相似性，卻難自發發現關係對齊。

Gentner's (1983) structure-mapping theory holds that analogy is the alignment of relational structure: the atom is like the solar system in that what is mapped is the "revolving around" relation rather than surface similarity. Analogy requires three steps — representational alignment, projection of inferences, and evaluation — and imposes a heavy working-memory load, so children and novices are easily captured by surface similarity. Designing a simulating architecture requires: relational representations, a search for alignments in working memory, the systematicity principle (a preference for deep systems of relations), and a mechanism for learning new categories from analogy. This domain is a touchstone for the symbol-versus-connection debate: purely distributed systems are good at similarity, yet find it hard to discover relational alignments spontaneously.

```mermaid
gantt
    title 認知科學自學計劃
    dateFormat YYYY-MM-DD
    section 基礎
    表徵與計算 :a1, 2026-01-01, 30d
    section 進階
    連接主義與深度學習 :a2, after a1, 45d
    具身與預測加工 :a3, after a2, 30d
    section 整合
    架構設計練習 :a4, after a3, 30d
```

## 詳解 / Solutions

### 詳解 1
中文房間：不懂中文者依英文規則手冊操縱中文符號，
輸出以假亂真，但操作者不理解中文；Searle 推論程序
操作符號（語法）不足以構成理解（語義）。回應包括
系統回應（理解在整個房間系統）、機器人回應（接地
賦予語義）、以及直覺泵批評（規模放大後直覺失效）。

The Chinese Room: a person who does not understand Chinese manipulates Chinese symbols by following an English rule book, producing output that passes as genuine, yet the operator does not understand Chinese; Searle inferred that a programme operating on symbols (syntax) is insufficient to constitute understanding (semantics). Replies include the systems reply (understanding resides in the whole room system), the robot reply (grounding confers semantics), and the intuition-pump criticism (the intuition fails when the scale is enlarged).

### 詳解 2
以人臉識別為例：計算層是從光照與角度變化的影像
判定身份；算法層可用特徵比對或深度網絡表徵；
實現層是梭狀回等腦區或 GPU。三層分開使心理學、
計算與神經證據各就其位，避免以神經活動直接
「解釋」行為或反之。

Take face recognition as an example: at the computational level, the task is to determine identity from images varying in lighting and angle; at the algorithmic level, one can use feature matching or deep-network representations; at the implementational level, it is brain regions such as the fusiform gyrus, or a GPU. Separating the three levels puts psychological, computational and neural evidence each in its proper place, avoiding "explaining" behaviour directly by neural activity, or vice versa.

### 詳解 3
認知架構是關於心智固定結構的統一理論，知識在其上
運行。ACT-R 以知識塊與產生式規則加激活方程模擬
記憶與技能學習；SOAR 以問題空間搜尋與組塊學習
模擬通用問題解決。兩者都要求同一參數跨任務成立，
以此接受證偽。

A cognitive architecture is a unified theory of the mind's fixed structure, on which knowledge operates. ACT-R uses chunks and production rules together with an activation equation to model memory and skill learning; SOAR uses problem-space search and chunking-based learning to model general problem solving. Both require the same parameters to hold across tasks, and thereby expose themselves to falsification.

### 詳解 4
PDP 表徵是分佈式激活，缺乏離散變量與綁定機制：
難以表示「誰對誰做了甚麼」的角色—填充結構，
層次嵌套（關係中的關係）需要遞迴，傳統網絡以
固定深度近似，系統性泛化因而脆弱。注意力與
外部記憶等機制正是針對此弱點的修補。

PDP representations are distributed patterns of activation, lacking discrete variables and a binding mechanism: it is hard to represent role–filler structures such as "who did what to whom", and hierarchical nesting (relations within relations) requires recursion, which traditional networks approximate with fixed depth, so systematic generalisation is fragile. Mechanisms such as attention and external memory are precisely repairs aimed at this weakness.

### 詳解 5
Marr 主張視覺從影像經原始草圖、二點五維草圖回復
三維模型表徵，強調逆問題與約束假設。其遺產是
計算層思維：先問問題的數學結構，再談算法與神經。
深度學習雖不用手工草圖階段，仍在解同一逆問題，
並以數據學得約束。

Marr argued that vision recovers a three-dimensional model representation from the image via the primal sketch and the two-and-a-half-dimensional sketch, emphasising inverse problems and constraint assumptions. His legacy is computational-level thinking: first ask about the mathematical structure of the problem, and only then discuss algorithms and neurons. Although deep learning does not use hand-crafted sketch stages, it is still solving the same inverse problem, learning the constraints from data.

### 詳解 6
湧現指高層性質由低層交互產生且難以從單一成分
預測，如溫度之於分子運動。認知可視為神經交互的
湧現，但弱湧現（原則上可模擬推導）與強湧現
（不可還原）須分清；多數認知科學家接受前者，
以多層次解釋代替單層還原。

Emergence refers to higher-level properties arising from lower-level interactions and being hard to predict from any single component, as temperature is to molecular motion. Cognition can be regarded as emergent from neural interactions, but weak emergence (derivable in principle by simulation) and strong emergence (irreducible) must be distinguished; most cognitive scientists accept the former, replacing single-level reduction with multi-level explanation.

### 詳解 7
Broca 區參與句法、動作排序與工作記憶；Wernicke 區
參與語義整合。雙流模型把語言放回感知—行動網絡，
顯示「語言區」是相對專門化而非孤立模組，
損傷效應亦受網絡重組影響。

Broca's area participates in syntax, action sequencing and working memory; Wernicke's area participates in semantic integration. The dual-stream model places language back within perception–action networks, showing that "language areas" are relatively specialised rather than isolated modules, and that the effects of damage are also influenced by network reorganisation.

### 詳解 8
工作記憶依賴前額葉—頂葉網絡的持續激活與注意力
控制，對應暫存加操作；情景記憶依賴海馬體模式
分離與補全，對應聯想式內容尋址記憶。兩者在
計算上分別像寄存器與聯想數據庫，容量與遺忘
模式各異。

Working memory depends on sustained activation and attentional control in the prefrontal–parietal network, corresponding to temporary storage plus manipulation; episodic memory depends on hippocampal pattern separation and completion, corresponding to associative, content-addressable memory. Computationally, the two are respectively like registers and an associative database, differing in capacity and in their patterns of forgetting.

### 詳解 9
符號系統知識顯式、推理透明、數據需求低，但脆弱
且知識獲取昂貴；深度學習從數據學表徵，感知與
語言強大，但數據飢渴、推理不透明、系統性泛化
與因果理解弱。混合系統試圖兼得學習與結構。

Symbolic systems have explicit knowledge, transparent reasoning and low data requirements, but they are brittle and knowledge acquisition is expensive; deep learning learns representations from data and is powerful in perception and language, but it is data-hungry, its reasoning is opaque, and its systematic generalisation and causal understanding are weak. Hybrid systems try to obtain both learning and structure.

### 詳解 10
架構須含關係式表徵庫、工作記憶對齊引擎（依
系統性原則搜尋映射）、推論投射與一致性評估、
以及學習模組把成功類比編譯為範疇。評估標準是
能否在表面誤導下仍發現深層關係，並預測兒童
發展與錯誤模式。

The architecture must include a store of relational representations, a working-memory alignment engine (searching for mappings according to the systematicity principle), projection of inferences and consistency evaluation, and a learning module that compiles successful analogies into categories. The criterion for evaluation is whether it can still discover deep relations under misleading surface similarity, and whether it predicts children's development and error patterns.

## 一頁總結 / One-Page Summary

認知科學以表徵與計算為共同語言，內部張力構成其活力。
Newell 與 Simon（1972）的符號計算解釋系統性與推理，
Rumelhart 與 McClelland（1986）的連接主義解釋學習與
優雅退化，Fodor（1983）的模組論指出專門化，Kahneman
（2011）的雙歷程刻畫直覺與分析的分工，Lakoff 與
Johnson（1999）及 Clark（1997）把身體與環境拉回認知。
Marr（1982）三層分析是組織證據的紀律：計算、算法、
實現不可混淆。三個分歧的裁決：符號與分佈走向混合
架構；具身是約束與來源而非取消表徵；中文房間反駁
粗糙強人工智能，但理解判準未有定論。深度學習是
連接主義的勝利，亦重新提出系統性與接地的老問題。

Cognitive science takes representation and computation as its common language, and its internal tensions constitute its vitality. Newell and Simon's (1972) symbol computation explains systematicity and reasoning, Rumelhart and McClelland's (1986) connectionism explains learning and graceful degradation, Fodor's (1983) modularity thesis points to specialisation, Kahneman's (2011) dual processes characterise the division of labour between intuition and analysis, and Lakoff and Johnson (1999) and Clark (1997) bring the body and the environment back into cognition. Marr's (1982) three-level analysis is the discipline for organising evidence: computation, algorithm and implementation must not be confused. The verdicts on the three disagreements are these: symbols and distribution are moving towards hybrid architectures; embodiment is a constraint and a source rather than an abolition of representation; and the Chinese Room refutes crude strong artificial intelligence, but the criteria for understanding remain unsettled. Deep learning is a victory for connectionism, and it also raises afresh the old problems of systematicity and grounding.

## 延伸閱讀 / Further Reading

- Newell, A., & Simon, H. A. (1972). Human Problem Solving.
- Rumelhart, D. E., & McClelland, J. L. (1986). Parallel Distributed Processing.
- Fodor, J. A. (1983). The Modularity of Mind.
- Marr, D. (1982). Vision.
- Kahneman, D. (2011). Thinking, Fast and Slow.
- Clark, A., & Chalmers, D. (1998). The extended mind. Analysis.
- Gentner, D. (1983). Structure-mapping. Cognitive Science.
- Evans, J. St. B. T., & Stanovich, K. E. (2013). Dual-process theories. Perspectives on Psychological Science.
