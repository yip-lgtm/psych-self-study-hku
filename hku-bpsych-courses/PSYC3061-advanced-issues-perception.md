# PSYC3061 — Advanced Issues in Perception

## 課程定位與學習路線 Course Orientation and Roadmap

進階知覺研究的核心問題，不是感官器官接收了多少物理能量，而是神經系統如何從含糊、嘈雜、永遠不完整的輸入中，建構出一個足夠穩定、可以用來行動和溝通的世界。視網膜影像是二維的，聲音波形在時間中重疊，皮膚訊號亦沒有現成的物體標籤；然而我們經驗到的卻是立體物體、說話的人、正在接近的車輛和自己的身體。這種由低層訊號到高層知覺結果的跨越，涉及特徵偵測、注意選擇、跨模態整合、先驗知識、學習歷史和行動目的。本章因此不把知覺視為被動攝影，而把它理解為受約束的推論：系統既要尊重感官證據，也要利用過去經驗填補缺口，同時承認任何知覺結論都可能出錯。

The central question in advanced perception is not how much physical energy the sense organs receive, but how the nervous system constructs a sufficiently stable world for action and communication from ambiguous, noisy, and permanently incomplete input. The retinal image is two-dimensional, sound waves overlap in time, and skin signals carry no ready-made object labels; yet we experience solid objects, speaking people, approaching vehicles, and our own bodies. This leap from low-level signals to high-level percepts involves feature detection, attentional selection, multisensory integration, prior knowledge, learning history, and the goals of action. This chapter therefore treats perception not as passive photography but as constrained inference: the system must respect sensory evidence, use past experience to fill gaps, and accept that any perceptual conclusion can be wrong.

學習本章時，學生應反覆區分三個層次。第一是計算層次：知覺系統要解決甚麼問題，例如把紅色和垂直方向正確地歸給同一個物體。第二是演算法層次：系統用甚麼程序解決問題，例如平行特徵地圖、顯著性競爭或貝葉斯加權。第三是實作層次：哪些腦區、神經元群和時間尺度支持這些程序。許多看似互相矛盾的爭論，其實是不同層次的答案被誤放在同一平面比較。把三個層次分開，能避免把腦區啟動直接等同於心理功能，也能避免把成功的計算模型誤認為已證明大腦真的使用同一程序。

When studying this chapter, students should repeatedly distinguish three levels. The first is the computational level: what problem must the perceptual system solve, such as assigning redness and vertical orientation to the same object? The second is the algorithmic level: what procedure solves it, such as parallel feature maps, saliency competition, or Bayesian weighting? The third is the implementational level: which brain regions, neural populations, and timescales support those procedures? Many apparently contradictory debates arise when answers at different levels are mistakenly compared on the same plane. Separating the levels prevents equating regional activation directly with a psychological function and prevents treating a successful computational model as proof that the brain uses exactly that procedure.

本章的五個心智模型彼此互補。特徵整合理論解釋注意如何把分散特徵綁成物體；捆綁問題追問這種綁定在神經層面如何標記；預測編碼把知覺重構為主動生成和誤差修正；跨模態整合說明不同感官如何按可靠性加權；知覺學習則揭示系統如何因經驗而改變其敏感度和表徵。五者合起來描繪一幅動態圖像：知覺不是單向流水線，而是一個在毫秒到多年多個時間尺度上同時運作的適應系統。

The five mental models in this chapter complement one another. Feature integration theory explains how attention binds distributed features into objects; the binding problem asks how that binding is marked neurally; predictive coding recasts perception as active generation and error correction; multisensory integration shows how different senses are weighted by reliability; and perceptual learning reveals how experience changes sensitivity and representation. Together they depict a dynamic system: perception is not a one-way assembly line but an adaptive process operating simultaneously across timescales from milliseconds to years.

## 雙語關鍵概念表 Bilingual Key Concepts Table

| 中文概念 | English concept | 操作性定義 Operational definition | 經典證據 Classic evidence |
|---|---|---|---|
| 特徵整合 | Feature integration | 注意把顏色、方向、運動等特徵綁到同一物體 | 錯覺性合取與結合搜尋斜率 |
| 前注意加工 | Preattentive processing | 平行、快速、容量較大的初步特徵登記 | 單一特徵目標的彈出效應 |
| 顯著性地圖 | Saliency map | 按局部對比和目標相關性排序位置的優先地圖 | 引導搜尋模型 |
| 捆綁問題 | Binding problem | 分散神經表徵如何被標記為屬於同一對象 | 同步活動與特徵錯誤之爭 |
| 預測編碼 | Predictive coding | 高層預測與低層輸入比較，誤差向上傳遞 | 錯覺輪廓、填充與重複抑制 |
| 預測誤差 | Prediction error | 實際輸入與預測之間經精密度加權的差異 | 意外刺激引起的神經反應 |
| 跨模態整合 | Multisensory integration | 不同感官訊號合併為共同事件的估計 | McGurk 效應與聲音誘發閃光錯覺 |
| 貝葉斯加權 | Bayesian cue weighting | 按各線索可靠性分配權重的整合方式 | 視聽與視觸線索組合實驗 |
| 知覺學習 | Perceptual learning | 練習後辨別或偵測能力的持久改善 | 紋理辨別與方向辨別訓練 |
| 逆向層級理論 | Reverse hierarchy theory | 學習先在高層抽象表徵，再逐步下達低層 | 遷移與特異性隨訓練改變 |
| 腹側流 | Ventral stream | 支持物體和面孔辨認的視覺通路 | 視覺失認症與梭狀回面孔區 |
| 背側流 | Dorsal stream | 支持空間定位與視覺引導行動的通路 | 抓握與知覺大小的解離 |
| 完形補全 | Amodal completion | 物體被遮擋時仍被知覺為完整連續 | 遮擋物體與 Kanizsa 輪廓 |
| 恆常性 | Perceptual constancy | 照明、距離或角度改變時物體屬性保持穩定 | 顏色、大小與形狀恆常性 |
| 訊號偵測敏感度 | Sensitivity, d-prime | 區分訊號與噪音的能力，與反應偏向分開 | 命中率與虛報率分析 |

## 五個心智模型 Five Mental Models

### 心智模型一：特徵整合理論 Mental Model 1: Feature Integration Theory

Treisman 與 Gelade (1980) 提出的特徵整合理論，源於一個簡單卻深刻的觀察：我們能在擁擠畫面中立即發現唯一的紅色物體，卻需要逐一檢查才能找到唯一的紅色垂直物體。前者只靠單一特徵便能彈出，後者要求把顏色和方向的組合與其他物體區分。理論主張，早期視覺系統先以平行方式登記顏色、方向、大小和運動等基本特徵，形成各自的特徵地圖；聚焦注意隨後選定一個位置，把該位置的特徵綁成一個物體檔案。沒有足夠注意時，特徵仍然存在，卻可能被錯誤配對，產生錯覺性合取，例如把鄰近物體的顏色安到另一個形狀上。

Feature integration theory, proposed by Treisman and Gelade (1980), grew from a simple but profound observation: we can immediately spot the only red object in a crowded display, yet must inspect items one by one to find the only red vertical object. The former pops out through a single feature, whereas the latter requires distinguishing a conjunction of colour and orientation from other objects. The theory proposes that early vision first registers basic features such as colour, orientation, size, and motion in parallel feature maps; focal attention then selects a location and binds the features there into an object file. Without sufficient attention, features remain available but may be miscombined, producing illusory conjunctions such as assigning a neighbouring object's colour to another shape.

視覺搜尋的反應時間斜率，是檢驗這套說法的經典指標。若目標靠單一特徵定義，增加干擾物數目通常只輕微延長搜尋時間，斜率接近每項零至數毫秒；若目標需要結合兩個或更多特徵，反應時間往往隨集合大小近似線性上升，斜率可達每項十多至數十毫秒，實際數值取決於刺激相似度、目標出現與否和練習程度。源稿提及的十五至二十五毫秒差距應理解為典型量級，而非跨任務不變的常數。Wolfe (1994) 的引導搜尋模型進一步指出，注意並非盲目逐項掃描：自下而上的局部對比和自上而下的目標模板共同形成優先地圖，令最可能的位置先被檢查。

Reaction-time slopes in visual search provide the classic test of this account. When a target is defined by a single feature, adding distractors usually lengthens search only slightly, with slopes near zero to a few milliseconds per item; when the target requires a conjunction of two or more features, reaction time often rises approximately linearly with set size, reaching tens of milliseconds per item depending on stimulus similarity, target presence, and practice. The fifteen-to-twenty-five-millisecond difference mentioned in the source should be read as a typical magnitude, not a constant across tasks. Wolfe (1994) further proposed in guided search that attention does not scan blindly item by item: bottom-up local contrast and top-down target templates jointly form a priority map so that the most likely locations are inspected first.

這套理論的價值不只在實驗室搜尋。半側忽略患者可能漏掉左側空間的物體，Bálint 綜合症患者難以同時知覺多個物體，偏盲患者則因視野缺損而在導航和閱讀中反覆遺漏資訊。這些臨床現象顯示，特徵登記、空間選擇和物體綁定可以分別受損。相反，變化盲與不注意盲提醒我們，即使特徵已被登記，若注意和意識存取不足，人仍可能錯過明顯變化。注意因此不是知覺完成後的聚光燈，而是參與決定哪些特徵成為可報告、可記憶、可行動對象的建構機制。

The value of this theory extends beyond laboratory search. Patients with hemispatial neglect may miss objects in left space, patients with Bálint syndrome struggle to perceive more than one object at once, and patients with hemianopia repeatedly miss information in navigation and reading because of visual-field loss. These clinical patterns show that feature registration, spatial selection, and object binding can be damaged separately. Conversely, change blindness and inattentional blindness remind us that even registered features may be missed when attention and conscious access are insufficient. Attention is therefore not a spotlight added after perception is complete; it helps determine which features become reportable, memorable, and actionable objects.

$$RT(N) = RT_0 + sN$$

上式把搜尋反應時間寫成基礎時間與集合大小效應之和，其中斜率是理解搜尋效率的關鍵。斜率接近零表示目標特徵足以引導選擇，系統無需逐項核對每個干擾物；斜率明顯為正則表示選擇受到相似干擾物競爭，檢查過程更接近序列取樣。可是，斜率本身不能單獨證明加工是完全平行或完全序列，因為容量有限的平行模型、優先排序和提前終止規則也能產生相似曲線。嚴謹的推論需要同時考察錯誤率、眼動軌跡、目標缺席條件和刺激相似度，避免把描述性斜率誤作機制的直接照片。

The equation above expresses search reaction time as a baseline plus a set-size effect, with the slope as the key index of search efficiency. A slope near zero indicates that target features guide selection strongly enough that each distractor need not be checked individually; a clearly positive slope indicates competition from similar distractors and a more serial-like sampling process. Yet slope alone cannot prove that processing is wholly parallel or wholly serial, because capacity-limited parallel models, priority ordering, and early-termination rules can generate similar curves. Rigorous inference also requires error rates, eye movements, target-absent trials, and stimulus similarity, so that a descriptive slope is not mistaken for a direct photograph of the mechanism.

```mermaid
flowchart LR
    A[視覺輸入 Visual input] --> B[平行特徵地圖 Parallel feature maps]
    B --> C[優先地圖 Priority map]
    D[目標模板 Target template] --> C
    C --> E[聚焦注意 Focal attention]
    E --> F[物體檔案 Object file]
    B -. 注意不足 .-> G[錯覺性合取 Illusory conjunction]
```

### 心智模型二：捆綁問題 Mental Model 2: The Binding Problem

捆綁問題問的是：當顏色、形狀、運動和位置由不同神經元群編碼時，大腦如何知道哪些特徵屬於同一個物體，而不是鄰近的另一個物體？這不只是哲學難題。假設畫面中有紅色圓形和綠色方形，系統必須避免形成綠色圓形和紅色方形的錯誤組合。當場景擁擠、呈現短暫或注意被佔用時，健康受試者確實會報告這類錯覺性合取。捆綁因此是知覺組織的日常工作，也是理解物體檔案、意識存取和神經編碼的核心入口。

The binding problem asks how the brain knows which features belong to the same object rather than to a neighbouring one when colour, shape, motion, and location are encoded by different neural populations. This is not merely a philosophical puzzle. Given a red circle and a green square, the system must avoid forming the erroneous combinations of a green circle and a red square. When scenes are crowded, presentations brief, or attention occupied, healthy observers do report such illusory conjunctions. Binding is thus the everyday work of perceptual organisation and a central entry point for understanding object files, conscious access, and neural coding.

一種有影響力的假說是同步綁定：編碼同一物體特徵的神經元以相近的節律同步放電，特別是伽馬頻段活動，因而向下游讀出機制標記它們屬於同一群組。源稿給出的三十至七十赫茲和約二十至五十毫秒窗口，反映了這類研究常用的量級。支持者指出，物體知覺、注意選擇和跨區溝通常伴隨同步增強；批評者則提醒，同步可能只是共同輸入、注意增益或刺激鎖定的副產品，未必是綁定的因果標籤。Shadlen 與 Movshon (1999) 等批評尤其質疑，下游神經元如何能在嘈雜的皮層網絡中可靠解讀精細時間標籤。

One influential hypothesis is binding by synchrony: neurons encoding features of the same object fire in coordinated rhythms, especially in the gamma band, thereby marking themselves as a group for downstream readout. The thirty-to-seventy-hertz range and roughly twenty-to-fifty-millisecond window given in the source reflect magnitudes commonly used in this literature. Supporters note that object perception, attentional selection, and interareal communication often accompany increased synchrony; critics reply that synchrony may be a by-product of common input, attentional gain, or stimulus locking rather than the causal label for binding. Critics such as Shadlen and Movshon (1999) ask especially how downstream neurons could reliably read fine temporal tags within a noisy cortical network.

現代觀點通常不把同步視為唯一答案。空間位置本身就是強大的綁定線索，因為同一位置的特徵較可能來自同一表面；物體檔案、遞迴處理、注意增益、共同命運和學習到的物體先驗也共同參與。換言之，綁定可能不是單一標籤，而是一組互相支持的約束：位置接近、時間同時、運動一致、形狀合理和任務相關性共同提高某些組合的概率。這個多元觀點更能解釋為何綁定通常可靠，卻在擁擠、外圍視野和雙重任務下系統性失敗。

Contemporary views usually do not treat synchrony as the sole answer. Spatial location is itself a powerful binding cue because features at the same location are more likely to come from the same surface; object files, recurrent processing, attentional gain, common fate, and learned object priors also contribute. Binding may therefore be not a single label but a set of mutually supporting constraints: spatial proximity, temporal simultaneity, coherent motion, plausible shape, and task relevance jointly raise the probability of some combinations. This pluralistic view better explains why binding is normally reliable yet fails systematically under crowding, in peripheral vision, and during dual tasks.

```mermaid
sequenceDiagram
    participant V1 as V1 特徵
    participant V4 as V4 顏色形狀
    participant MT as MT 運動
    participant A as 注意與物體檔案
    V1->>V4: 邊緣與位置訊號
    V1->>MT: 方向與速度訊號
    V4->>A: 候選表面特徵
    MT->>A: 共同運動證據
    A-->>V4: 增益與選擇回饋
    A-->>MT: 增益與選擇回饋
```

### 心智模型三：預測編碼 Mental Model 3: Predictive Coding

預測編碼把知覺方向倒轉過來理解：高層皮層並非被動等待低層把完整影像送上來，而是根據情境、記憶和當前假設，向下生成對即將到來的感官輸入的預測；低層主要把預測未能解釋的部分，即預測誤差，向上傳遞。Rao 與 Ballard (1999) 以此類模型解釋視覺皮層的反應特性，Friston (2010) 則把自由能原理擴展為感知、學習和行動的統一框架。若預測準確，誤差小，系統維持現有解釋；若誤差大且可信，系統必須更新假設、移動眼睛取樣，或採取行動改變輸入。

Predictive coding reverses the usual direction of explanation: higher cortex does not passively wait for lower levels to deliver a complete image, but generates predictions of incoming sensory input from context, memory, and current hypotheses; lower levels mainly send upward what the prediction cannot explain, namely prediction error. Rao and Ballard (1999) used such a model to explain visual cortical responses, while Friston (2010) extended the free-energy principle into a unifying framework for perception, learning, and action. If predictions are accurate, error is small and the current interpretation is retained; if error is large and trustworthy, the system must revise its hypothesis, move the eyes to sample differently, or act to change the input.

這個模型擅長解釋填充和錯覺輪廓。盲點處沒有光感受器，視野中的小缺損也未必被經驗為黑洞，因為系統以周圍表面和物體連續性的最佳解釋填補缺口。Kanizsa 三角形中，受試者在沒有實際邊線的位置看見明亮輪廓，較高層的物體假設似乎把邊界證據投射回較早視覺區。可是，解釋力強也帶來可證偽性的挑戰：若任何結果都能事後說成某個先驗或精密度設定，理論便失去約束。成熟的預測編碼研究必須預先指定層級、時間尺度和精密度調節方式，並以神經時序和行為預測接受檢驗。

This model excels at explaining filling-in and illusory contours. The blind spot has no photoreceptors, and small visual-field defects are not necessarily experienced as black holes, because the system completes the gap with the best explanation based on surrounding surfaces and object continuity. In the Kanizsa triangle, observers see a bright contour where no physical edge exists, as if a higher-level object hypothesis projects boundary evidence back to earlier visual areas. Yet explanatory power brings a falsifiability challenge: if any result can be explained after the fact by some prior or precision setting, the theory loses constraint. Mature predictive-coding research must specify levels, timescales, and precision modulation in advance and test them against neural timing and behaviour.

精密度是預測編碼中常被忽略的關鍵。誤差本身並不自動等於重要訊息；系統還要估計這份誤差有多可靠。在霧中，視覺輸入模糊，先驗和聽覺線索應獲得較高權重；在清晰光線下，強烈的視覺誤差應迅速推翻錯誤預期。注意在這個框架中可理解為提高某些誤差通道的精密度增益，令它們更能影響後續推論。這種說法把注意、學習和不確定性連成一體，但也要求研究者區分真正的精密度調節與一般的反應增強，否則只是換了詞彙重述舊現象。

Precision is the often-neglected key in predictive coding. Error does not automatically equal important information; the system must also estimate how reliable that error is. In fog, visual input is blurred, so priors and auditory cues should receive greater weight; in clear light, strong visual error should rapidly overturn a false expectation. Attention in this framework can be understood as increasing the precision gain of selected error channels so that they influence subsequent inference more strongly. This account unifies attention, learning, and uncertainty, but it also requires researchers to distinguish genuine precision modulation from generic response enhancement, lest old phenomena merely be redescribed in new vocabulary.

$$\varepsilon = \Pi \left(y - g(\mu)\right)$$

上式中，感官輸入與由內部狀態生成的預測相減，差異再乘以精密度權重，得到能驅動更新的加權預測誤差。這個寫法提醒我們，知覺更新取決於三件事：世界提供了甚麼、系統預期甚麼、以及系統多信任這次差異。相同的物理刺激在不同情境下可產生不同神經反應，因為預測和精密度不同；相同的誤差在疲勞、噪音或注意分散時也可能被忽略。預測編碼因此不是宣稱大腦忽略感覺，而是宣稱感覺證據總在一個有先驗、有權重的推論架構中被使用。

In the equation above, sensory input minus the prediction generated from internal states is multiplied by a precision weight to yield the weighted prediction error that drives updating. This notation reminds us that perceptual updating depends on three things: what the world provides, what the system expected, and how much the system trusts the discrepancy. The same physical stimulus can evoke different neural responses in different contexts because predictions and precision differ; the same error may be ignored under fatigue, noise, or divided attention. Predictive coding therefore does not claim that the brain ignores sensation; it claims that sensory evidence is always used within an inferential architecture equipped with priors and weights.

```mermaid
stateDiagram-v2
    [*] --> 預測: 情境與先驗
    預測 --> 比較: 生成預期輸入
    比較 --> 維持: 誤差小或不可靠
    比較 --> 更新: 誤差大且精密度高
    更新 --> 預測: 修正內部模型
    維持 --> 預測: 下一時刻
    更新 --> 行動: 主動取樣
    行動 --> 比較: 改變感官輸入
```

### 心智模型四：跨模態整合 Mental Model 4: Multisensory Integration

真實事件很少只刺激一個感官。說話者的嘴唇動作與聲音同時到達，敲擊桌面同時產生視覺、聽覺和觸覺訊號，身體位置則由視覺、前庭和本體感覺共同估計。跨模態整合研究的核心，是大腦何時把來自不同感官的訊號視為同一事件，何時把它們分開，以及合併時各感官佔多大權重。時間接近和空間一致通常促進整合；若訊號相差太遠，系統較可能推斷它們來自不同來源，避免把無關事件錯誤綁在一起。

Real events rarely stimulate only one sense. A speaker's lip movements and voice arrive together, tapping a table generates visual, auditory, and tactile signals at once, and body position is estimated jointly from vision, vestibular input, and proprioception. The core of multisensory integration research is when the brain treats signals from different senses as one event, when it keeps them apart, and how much weight each sense receives when they are combined. Temporal proximity and spatial congruence usually promote integration; if signals differ too much, the system is more likely to infer separate sources and avoid binding unrelated events.

McGurk 效應是最著名的例子：McGurk 與 MacDonald (1976) 發現，當聽覺音節與不相容的視覺口型同時呈現時，許多人聽到的既不是純聽覺音節，也不是純視覺口型，而是融合或組合的知覺結果。源稿所說六至八成參與者出現效應，只能視為依刺激、語言經驗和任務而變的量級，不能當作固定人口比例。聲音誘發閃光錯覺則顯示，兩個短促聲音可令一次閃光被看成兩次，說明聽覺在時間判斷上常較視覺可靠。橡膠手錯覺進一步顯示，同步觸摸可改變身體擁有感和手部位置感，揭示身體表徵同樣是多感官推論的產物。

The McGurk effect is the best-known example: McGurk and MacDonald (1976) found that when an auditory syllable is paired with an incompatible visual lip movement, many listeners hear neither the pure auditory syllable nor the pure visual articulation, but a fused or combined percept. The sixty-to-eighty-percent figure in the source should be treated as a magnitude that varies with stimuli, language experience, and task, not as a fixed population proportion. The sound-induced flash illusion shows that two brief sounds can make one flash appear as two, indicating that audition is often more reliable than vision for timing. The rubber hand illusion further shows that synchronous touch can alter body ownership and felt hand position, revealing that body representation is also a product of multisensory inference.

貝葉斯線索組合理論主張，整合權重應與各線索的可靠性成正比，可靠性通常以變異數的倒數表示。視覺在空間位置上通常較精確，聽覺在快速時間變化上較精確，因此同一系統會在不同屬性上信任不同感官。Ernst 與 Banks (2002) 的視觸整合研究顯示，人類判斷可接近統計最優的加權方式。然而，最優並不意味永遠正確：若先驗假設兩個訊號來自同一事件，而實際上它們無關，整合便會產生錯覺。錯覺因此不必然是系統愚蠢，而是合理推論在人為安排的異常條件下付出的代價。

Bayesian cue-combination theory proposes that integration weights should be proportional to cue reliability, usually expressed as inverse variance. Vision is typically more precise for spatial location and audition for rapid temporal change, so the same system trusts different senses for different attributes. Ernst and Banks (2002) showed in visual-haptic integration that human judgments can approach statistically optimal weighting. Optimality does not mean always being correct, however: if the prior assumes that two signals share a source when they are actually unrelated, integration produces an illusion. Illusions are therefore not necessarily signs of a foolish system, but the cost of reasonable inference under artificially arranged abnormal conditions.

$$\hat{x} = \frac{\sigma_v^{-2}x_v + \sigma_a^{-2}x_a}{\sigma_v^{-2} + \sigma_a^{-2}}$$

上式以視覺和聽覺估計為例，說明可靠性加權的邏輯：某感官的估計變異越小，權重越大，合併結果越接近該感官的估計。把視覺弄模糊，聽覺權重應上升；加入噪音令聲音定位不可靠，視覺權重應上升。這個模型的可貴之處在於它作出定量預測，而不只是說大腦會整合訊息。它的限制在於，現實系統還要推斷共同原因、處理相關噪音和非高斯不確定性，單一加權平均只是入門近似。

The equation above uses visual and auditory estimates to illustrate reliability weighting: the smaller a sense's estimation variance, the larger its weight and the closer the combined estimate lies to that sense. Blurring vision should increase auditory weight; adding noise that makes sound localisation unreliable should increase visual weight. The model's value lies in making quantitative predictions rather than merely saying that the brain integrates information. Its limitation is that real systems must also infer common causes and handle correlated noise and non-Gaussian uncertainty, so a single weighted average is only an introductory approximation.

```mermaid
graph TD
    V[視覺線索 Visual cue] --> C{同一事件? Common cause?}
    A[聽覺線索 Auditory cue] --> C
    T[觸覺與本體感覺 Touch and proprioception] --> C
    C -->|時間空間一致| I[可靠性加權整合 Weighted integration]
    C -->|差異過大| S[分離來源 Segregated sources]
    I --> P[統一知覺 Unified percept]
    S --> P
```

### 心智模型五：知覺學習與可塑性 Mental Model 5: Perceptual Learning and Plasticity

知覺學習是指練習使人更能偵測、辨別或分類感官模式，而且改善在訓練結束後仍可保留。放射科醫生更快辨認影像異常，音樂家更敏銳地區分音高和音色，品酒師能分辨初學者覺得相同的氣味。實驗室中，受試者經過大量試次後，紋理辨別、方向辨別或在噪音中辨認字母的門檻可明顯下降。源稿提及一萬次以上試次和中至大效應量，反映部分訓練研究的量級，但學習速度深受反饋、注意、睡眠、刺激變異和任務結構影響，不能把單一數字推廣到所有技能。

Perceptual learning means that practice improves detection, discrimination, or classification of sensory patterns, with gains retained after training ends. Radiologists spot image abnormalities faster, musicians distinguish pitch and timbre more finely, and wine tasters separate aromas that novices judge identical. In the laboratory, thresholds for texture discrimination, orientation discrimination, or letter identification in noise can fall markedly after many trials. The source's mention of more than ten thousand trials and medium-to-large effects reflects magnitudes in some training studies, but learning rate depends heavily on feedback, attention, sleep, stimulus variability, and task structure, so no single number generalises to all skills.

知覺學習最引人注目的特徵是特異性。訓練某個視網膜位置的方向辨別後，改善可能不完全遷移到另一位置或另一方向；這種狹窄遷移曾被視為早期感覺皮層改變的證據，因為早期神經元的感受野小且調諧精細。然而，後續研究顯示，當訓練安排、任務難度或注意要求不同，學習也可表現出較廣泛遷移。特異性因此不是固定標籤，而是表徵層級、讀出權重和訓練條件共同作用的結果。把特異性直接等同於某個腦區，是本領域常見的過度推論。

The most striking feature of perceptual learning is specificity. After training orientation discrimination at one retinal location, improvement may not transfer fully to another location or orientation; such narrow transfer was once taken as evidence for change in early sensory cortex, whose neurons have small receptive fields and fine tuning. Later work shows, however, that learning can transfer more broadly when training schedules, task difficulty, or attentional demands differ. Specificity is therefore not a fixed label but the joint outcome of representational level, readout weights, and training conditions. Equating specificity directly with one brain region is a common over-inference in this field.

Ahissar 與 Hochstein (2004) 的逆向層級理論試圖調和特異性與遷移：學習起初依賴高層、較抽象和位置容忍的表徵，隨著練習和任務要求精細化，系統逐漸招募較低層、較精確但也較特異的表徵。這個觀點預測，簡單任務可能廣泛遷移，困難的精細辨別則逐漸變得狹窄。與此同時，成年視覺皮層並非僵固不變；訓練、失明、長期環境改變和損傷後復康都可引發重組。關鍵問題不是可塑性是否存在，而是哪種可塑性在甚麼條件下有益、能保留多久，以及會否干擾既有能力。

The reverse hierarchy theory of Ahissar and Hochstein (2004) attempts to reconcile specificity and transfer: learning initially relies on higher-level, more abstract and position-tolerant representations, and as practice and task demands become finer, the system progressively recruits lower-level representations that are more precise but also more specific. This view predicts broad transfer for easy tasks and increasingly narrow learning for difficult fine discriminations. Meanwhile, adult visual cortex is not rigid; training, blindness, long-term environmental change, and rehabilitation after injury can all induce reorganisation. The key question is not whether plasticity exists, but which kind helps under which conditions, how long it lasts, and whether it interferes with existing abilities.

$$d' = Z(H) - Z(F)$$

訊號偵測論的敏感度指標把命中率與虛報率轉換為標準分數之差，幫助研究者區分真正的辨別能力改善與單純變得更願意回答有訊號。若訓練後命中率上升而虛報率也同幅上升，受試者可能只是改變了反應標準；若命中率上升而虛報率下降或維持，敏感度才真正提高。這個區分對臨床和教育應用尤其重要，因為鼓勵、獎勵和期望都能改變反應偏向，卻未必改變知覺表徵。任何宣稱訓練提升知覺能力的方案，都應同時報告敏感度、偏向、遷移和保留效果。

The signal-detection sensitivity index converts hit and false-alarm rates into a difference of standard scores, helping researchers separate genuine discrimination improvement from merely becoming more willing to say that a signal is present. If hits rise after training but false alarms rise equally, the observer may only have shifted response criterion; if hits rise while false alarms fall or stay constant, sensitivity has truly improved. This distinction matters especially for clinical and educational applications, because encouragement, reward, and expectation can change response bias without changing perceptual representation. Any programme claiming to improve perceptual ability should report sensitivity, bias, transfer, and retention together.

```mermaid
mindmap
  root((知覺學習 Perceptual learning))
    訓練條件 Training
      反饋 Feedback
      注意 Attention
      睡眠 Sleep
    表徵改變 Representation
      早期皮層 Early cortex
      讀出權重 Readout weights
      高層先驗 Priors
    結果 Outcomes
      特異性 Specificity
      遷移 Transfer
      保留 Retention
```

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧一：學習由高層下達，還是由低層特異性主導？ Fundamental Disagreement 1: Top-Down Learning or Low-Level Specificity?

支持逆向層級的一方認為，初學者先用粗略、抽象、可遷移的表徵理解任務，注意和任務規則決定哪些資訊值得學習；只有當表現需要更精細的區分時，低層感覺表徵才被逐步招募和修整。這一立場最強的證據，是學習遷移會隨訓練階段和任務難度改變，而且高層指導、語言提示和範例比較能在早期大幅加速學習。若學習一開始就只改寫早期皮層，便難以解釋為何理解任務結構本身已能改變表現，也難以解釋跨位置或跨刺激的初期遷移。

Supporters of reverse hierarchy argue that beginners first use coarse, abstract, transferable representations to understand a task, with attention and task rules determining what is worth learning; only when performance requires finer distinctions are low-level sensory representations progressively recruited and refined. The strongest evidence for this position is that transfer changes with training stage and task difficulty, and that high-level instruction, verbal cues, and example comparison can greatly accelerate early learning. If learning rewrote early cortex from the outset, it would be hard to explain why understanding task structure alone changes performance or why early transfer crosses locations and stimuli.

支持低層特異性的一方則指出，許多知覺學習對訓練位置、方向、眼睛甚至刺激大小高度敏感，神經影像和電生理研究亦報告早期視覺區反應改變。這種狹窄性正是精細辨別的代價：要分辨極相近的方向，系統必須利用調諧狹窄的神經元，而這些神經元天然只覆蓋有限視野。若只談高層策略，便無法解釋為何專家在未訓練位置的優勢大幅縮小。較成熟的結論不是二選一，而是學習在不同階段和難度下，於表徵層級之間重新分配工作。

Supporters of low-level specificity point out that much perceptual learning is highly sensitive to trained location, orientation, eye, and even stimulus size, and that imaging and electrophysiology report response changes in early visual areas. Such narrowness is the price of fine discrimination: to separate very similar orientations, the system must use narrowly tuned neurons that naturally cover only a limited visual field. A purely high-level strategy account cannot explain why expert advantages shrink sharply at untrained locations. The more mature conclusion is not either-or, but that learning redistributes work across representational levels according to stage and difficulty.

### 根本分歧二：知覺是離散取樣，還是連續流動？ Fundamental Disagreement 2: Discrete Sampling or Continuous Flow?

離散觀點認為，知覺以時間窗口和物體檔案為單位組織經驗。注意眨眼、時間整合窗口、節律性注意取樣和錯覺性合取都顯示，系統並非在每一瞬間同等處理所有輸入，而是把證據打包、排序和更新。支持者認為，這種離散性有助於把特徵綁到同一事件，避免不同時刻的訊號互相污染。若知覺完全連續且無窗口，便難以解釋為何相隔極短的第二個目標常被漏掉，或為何時間接近的跨模態訊號被強制整合。

The discrete view holds that perception organises experience in temporal windows and object files. The attentional blink, temporal integration windows, rhythmic attentional sampling, and illusory conjunctions all suggest that the system does not process all input equally at every instant, but packages, orders, and updates evidence. Supporters argue that discreteness helps bind features to the same event and prevents signals from different moments contaminating one another. If perception were wholly continuous without windows, it would be hard to explain why a second target presented very soon after the first is often missed, or why temporally close multisensory signals are forcibly integrated.

連續觀點則反駁，許多所謂窗口只是測量方法、反應瓶頸或注意調節造成的表象，底層神經活動本身是連續變化的動力系統。運動知覺的平滑性、即時姿勢控制和快速眼動後的世界穩定，都要求系統持續更新，而非等待下一幀。支持者也警告，把電影幀的比喻套到大腦，會誤導研究者尋找不存在的全局快門。較合理的折衷是：神經動力學連續運行，但注意、報告和決策機制以不同時間常數取樣和封裝證據，於是行為層面呈現部分離散性。

The continuous view replies that many so-called windows are artefacts of measurement, response bottlenecks, or attentional modulation, while underlying neural activity is a continuously evolving dynamical system. Smooth motion perception, real-time postural control, and world stability after rapid eye movements all require continual updating rather than waiting for the next frame. Supporters also warn that applying the film-frame metaphor to the brain misleads researchers into seeking a non-existent global shutter. A reasonable compromise is that neural dynamics run continuously, while attention, report, and decision mechanisms sample and package evidence with different time constants, producing partial discreteness at the behavioural level.

### 根本分歧三：生態效度優先，還是實驗室控制優先？ Fundamental Disagreement 3: Ecological Validity or Laboratory Control?

生態取向以 Gibson (1979) 的知覺理論為代表，主張知覺的目的是引導行動，環境中已存在豐富的結構，例如光流、遮擋邊緣和物體提供的行動可能性。只用孤立線條和按鍵反應研究知覺，可能把一個為行動而生的系統拆成與真實生活無關的碎片。支持者指出，駕駛、接球、穿越人群和閱讀面孔都涉及主動取樣與身體運動，實驗室若移除這些因素，結論未必能推廣。虛擬實境、眼動追蹤和自然場景資料集，正是為回應這一批評而發展。

The ecological approach, represented by Gibson (1979), holds that perception exists to guide action and that the environment contains rich structure such as optic flow, occlusion edges, and affordances for action. Studying perception only with isolated lines and button presses may dismantle a system built for action into fragments unrelated to real life. Supporters note that driving, catching, moving through crowds, and reading faces all involve active sampling and bodily movement; removing these factors in the laboratory may limit generalisation. Virtual reality, eye tracking, and natural-scene datasets have developed partly in response to this critique.

實驗室控制取向則認為，沒有精確操控便沒有因果推論。自然場景中，亮度、熟悉度、語義、位置和運動同時變化，任何行為差異都可能有無數解釋；簡化刺激能逐一隔離變量，建立可重複的心理物理函數。支持者並不否認生態效度，而是主張知識應由受控機制逐步走向複雜場景。最有生產力的做法是循環驗證：在實驗室提出機制，在自然任務中檢驗邊界，再回到實驗室修正模型，而不是把兩種研究風格視為敵對陣營。

The laboratory-control approach argues that without precise manipulation there is no causal inference. In natural scenes, luminance, familiarity, semantics, location, and motion vary together, so any behavioural difference admits countless explanations; simplified stimuli isolate variables one at a time and yield reproducible psychophysical functions. Supporters do not deny ecological validity, but argue that knowledge should move stepwise from controlled mechanisms to complex scenes. The most productive practice is cyclical validation: propose a mechanism in the laboratory, test its boundaries in natural tasks, then return to the laboratory to revise the model, rather than treating the two research styles as hostile camps.

```mermaid
timeline
    title 知覺研究里程碑 Milestones in Perception Research
    1976 : McGurk 效應
    1979 : Gibson 生態知覺
    1980 : 特徵整合理論
    1994 : 引導搜尋
    1997 : 梭狀回面孔區
    1999 : 視覺預測編碼模型
    2002 : 視觸貝葉斯整合
    2010 : 自由能原理綜述
```

## 十個深度問題 Ten Deep Questions

深度問題一：如果伽馬同步與物體綁定相關，我們如何區分它是綁定的原因、結果，還是注意增益的共同副產品？

Deep Question 1: If gamma synchrony correlates with object binding, how can we distinguish whether it is a cause of binding, a consequence, or a shared by-product of attentional gain?

深度問題二：大腦如何估計每個感官在當前情境下的可靠性，並在噪音、疲勞或疾病改變時重新校準權重？

Deep Question 2: How does the brain estimate each sense's reliability in the current context and recalibrate weights when noise, fatigue, or illness changes?

深度問題三：McGurk 效應為何難以靠意識知識糾正，這揭示了知覺整合與後期判斷之間的甚麼邊界？

Deep Question 3: Why is the McGurk effect hard to correct through conscious knowledge, and what boundary between perceptual integration and later judgment does this reveal?

深度問題四：預測編碼能解釋哪些錯覺最有說服力，又在哪些情況下容易變成事後諸葛式解釋？

Deep Question 4: Which illusions does predictive coding explain most convincingly, and when does it risk becoming a post hoc explanation?

深度問題五：知覺學習的特異性在甚麼條件下是適應性的精細化，在甚麼條件下又成為遷移失敗的浪費？

Deep Question 5: Under what conditions is the specificity of perceptual learning adaptive refinement, and when does it become wasteful failure to transfer?

深度問題六：綁定成功是否等於意識覺察，還是無意識加工也能形成物體表徵並影響行為？

Deep Question 6: Does successful binding equal conscious awareness, or can unconscious processing also form object representations that influence behaviour?

深度問題七：完形補全和填充如何挑戰把視覺理解為視網膜影像逐點複製的模型？

Deep Question 7: How do amodal completion and filling-in challenge the model of vision as point-by-point copying of the retinal image?

深度問題八：稀疏編碼和預測編碼等高效編碼證據，如何與忠實表徵的直覺相容或衝突？

Deep Question 8: How does evidence for efficient coding, such as sparse and predictive coding, fit or conflict with the intuition of faithful representation?

深度問題九：面孔失認症如何揭示面孔加工的專門化，又為何不能單憑它證明面孔模塊完全獨立？

Deep Question 9: How does prosopagnosia reveal specialised face processing, and why can it not by itself prove a wholly independent face module?

深度問題十：運動知覺的神經機制如何在正常導航、運動錯覺和神經疾病中表現出不同的脆弱性？

Deep Question 10: How do neural mechanisms of motion perception show different vulnerabilities in normal navigation, motion illusions, and neurological disorders?

## 五個深度探討 Five Deep Dive Topics

### Deep Dive 1：視覺搜尋、注意與意識的解離

視覺搜尋表面上是找東西，實際上是研究選擇機制的窗口。目標模板決定哪些特徵獲得優先權，局部對比提供自下而上的競爭證據，眼動把高解析度中央凹帶到最值得檢查的位置，工作記憶則記錄已搜尋過的地點。當目標與干擾物非常相似時，搜尋變慢且錯誤上升；當場景具有熟悉佈局時，情境先驗可大幅縮短搜尋。這說明搜尋效率不是固定能力，而是刺激、知識、行動和任務價值共同決定的系統表現。

Visual search appears to be about finding things, but it is really a window onto selection mechanisms. The target template determines which features receive priority, local contrast supplies bottom-up competitive evidence, eye movements bring the high-resolution fovea to the most worthwhile locations, and working memory records places already searched. When targets resemble distractors closely, search slows and errors rise; when scene layout is familiar, contextual priors can shorten search greatly. Search efficiency is therefore not a fixed capacity but a system performance jointly determined by stimuli, knowledge, action, and task value.

注意與意識可以雙向解離。盲視患者在否認看見的情況下仍能猜測刺激位置，顯示部分視覺資訊可在無報告覺察下引導行為；不注意盲則顯示，眼睛指向的事件也可能因注意被佔用而未進入意識。Simons 與 Chabris (1999) 的大猩猩實驗常被引用來說明後者，但其重點不是人粗心，而是選擇性注意會優先處理任務相關事件。把這些現象放在一起，可避免兩個極端：既不能說未報告的資訊完全未被加工，也不能說所有被加工的資訊都已成為意識經驗。

Attention and awareness can dissociate in both directions. Patients with blindsight can guess stimulus location while denying that they see, showing that some visual information guides behaviour without reportable awareness; inattentional blindness shows that events in front of the eyes may fail to enter awareness when attention is occupied. The gorilla experiment of Simons and Chabris (1999) is often cited for the latter, but its point is not that people are careless; it is that selective attention prioritises task-relevant events. Together these phenomena block two extremes: unreported information is not wholly unprocessed, and not all processed information becomes conscious experience.

臨床評估因此不能只問患者看不看得見。偏盲需要測量視野邊界和代償性眼動，忽略需要測量空間偏向和物體層面的遺漏，同時失認症需要測量同時處理多個物體的能力，閱讀障礙則可能涉及搜尋、擁擠效應和眼動控制的組合。把搜尋斜率、錯誤類型和眼動軌跡一起分析，比單一總分更能指出干預應針對感覺輸入、注意選擇還是策略訓練。

Clinical assessment therefore cannot merely ask whether a patient can see. Hemianopia requires measuring visual-field boundaries and compensatory eye movements, neglect requires measuring spatial bias and object-level omissions,同時失認症requires measuring the ability to process multiple objects simultaneously, and reading difficulty may combine search, crowding, and eye-movement control. Analysing search slopes, error types, and eye-movement trajectories together identifies better than a single total score whether intervention should target sensory input, attentional selection, or strategy training.

### Deep Dive 2：物體辨認、雙流模型與不變性

物體辨認要求系統在視角、大小、照明和遮擋不斷改變時，仍判斷這是同一個物體。早期視覺區對局部邊緣和方向敏感，腹側通路逐步整合形狀、顏色和部件關係，顳下皮層及鄰近區域形成較能容忍變化的物體表徵。這種層級並非單向傳送帶：高層期望會回饋調節低層反應，背側通路提供的空間和行動資訊也會影響辨認。源稿所述由視網膜到顳下皮層約一百至一百五十毫秒，應理解為快速前饋波的量級，完整辨認常需更長的遞迴處理。

Object recognition requires judging that something is the same object despite continual changes in viewpoint, size, illumination, and occlusion. Early visual areas respond to local edges and orientation, the ventral pathway progressively integrates shape, colour, and part relations, and inferotemporal cortex and neighbouring regions form representations more tolerant of change. This hierarchy is not a one-way conveyor belt: higher-level expectations feed back to modulate lower responses, and spatial and action information from the dorsal pathway also influences recognition. The source's roughly one-hundred-to-one-hundred-fifty-millisecond retina-to-inferotemporal figure should be read as the magnitude of the fast feedforward sweep, while complete recognition often requires longer recurrent processing.

Milner 與 Goodale (1992) 的雙流模型區分用於知覺辨認的腹側流和用於行動控制的背側流。經典證據來自知覺判斷與抓握動作的解離：錯覺可能扭曲報告的大小，卻較少影響即時抓握的開口。然而，後續研究顯示兩流並非完全隔離，延遲抓握、工具使用和語義知識都會招募腹側資訊。把雙流理解為相對專門化而非兩座孤島，更符合現有證據，也更能解釋日常行動中知覺與動作的持續協調。

The two-streams model of Milner and Goodale (1992) distinguishes a ventral stream for perceptual recognition from a dorsal stream for action control. Classic evidence comes from dissociations between perceptual judgment and grasping: illusions may distort reported size while affecting immediate grip aperture less. Later research shows, however, that the streams are not wholly isolated; delayed grasping, tool use, and semantic knowledge recruit ventral information. Understanding the streams as relatively specialised rather than two islands fits the evidence better and explains the continual coordination of perception and action in everyday behaviour.

不變性不是免費得來的。表徵越能容忍位置和視角變化，越可能丟失區分相似物體所需的細節；表徵越保留精確細節，越需要更多學習來涵蓋各種變化。面孔、文字和熟悉物體的專門化區域，正是系統在生態重要類別上投入資源的結果。Kanwisher、McDermott 與 Chun (1997) 報告梭狀回面孔區對面孔反應較強，但專門化程度、是否只處理面孔、以及經驗如何塑造它，至今仍是活躍爭論。謹慎的說法是存在相對選擇性的網絡節點，而非只裝面孔的單一盒子。

Invariance is not free. The more a representation tolerates changes in position and viewpoint, the more detail needed to distinguish similar objects it may discard; the more precise detail it retains, the more learning is needed to cover variations. Specialised regions for faces, words, and familiar objects reflect investment in ecologically important categories. Kanwisher, McDermott, and Chun (1997) reported stronger fusiform face area responses to faces, but the degree of specialisation, whether it processes only faces, and how experience shapes it remain active debates. The cautious claim is a relatively selective network node, not a single box containing only faces.

```mermaid
flowchart TD
    R[視網膜 Retina] --> L[外側膝狀體 LGN]
    L --> V1[V1 邊緣]
    V1 --> V2[V2 輪廓與表面]
    V2 --> V4[V4 顏色與形狀]
    V2 --> MT[MT 運動]
    V4 --> IT[顳下皮層 物體身份]
    MT --> MST[MST 光流與行動]
    IT --> VEN[腹側流 是甚麼]
    MST --> DOR[背側流 如何行動]
    VEN -. 回饋 .-> V2
    DOR -. 空間資訊 .-> VEN
```

### Deep Dive 3：錯覺作為正常機制的證據

知覺錯覺常被誤解為系統故障，但許多錯覺恰恰暴露了平時有益的機制。Müller-Lyer 錯覺中，箭頭方向改變了線段長度的知覺判斷；Ponzo 錯覺中，匯聚線索令相同長度看起來不同。這些效應與大小恆常性、深度線索和場景尺度校準有關：在真實三維世界中，補償距離和透視通常有助於判斷物體實際大小。源稿曾把 Ponzo 誤寫為另一名稱，本章已更正；更重要的是，不能把單一錯覺歸因於單一原因，低層對比、邊緣整合和高層尺度推論都可能參與。

Perceptual illusions are often mistaken for system failures, but many expose mechanisms that are normally beneficial. In the Müller-Lyer illusion, arrowhead direction changes judged line length; in the Ponzo illusion, converging cues make equal lengths look different. These effects relate to size constancy, depth cues, and scene-scale calibration: in the real three-dimensional world, compensating for distance and perspective usually helps judge actual object size. The source once misnamed the Ponzo illusion, corrected here; more importantly, no single illusion should be assigned a single cause, because low-level contrast, edge integration, and high-level scale inference may all participate.

運動後效顯示適應如何塑造知覺。長時間注視朝一個方向運動的圖案後，靜止圖案看起來朝反方向漂移，因為對原方向敏感的神經元群反應減弱，平衡被打破。顏色恆常性則顯示，系統估計的是表面反射率而非到達眼睛的絕對光譜；照明改變時，知覺顏色相對穩定。Benham 圓盤等現象提醒我們，時間變化也能產生顏色經驗。這些例子共同說明，知覺結果是神經系統對外界原因的最佳估計，而不是感官能量的直接讀數。

The motion aftereffect shows how adaptation shapes perception. After prolonged viewing of a pattern moving in one direction, a static pattern appears to drift the opposite way because neural populations sensitive to the original direction respond less strongly and balance is disturbed. Colour constancy shows that the system estimates surface reflectance rather than the absolute spectrum reaching the eye; perceived colour remains relatively stable when illumination changes. Phenomena such as Benham's disc remind us that temporal change can also generate colour experience. Together these examples show that percepts are the nervous system's best estimates of external causes, not direct readouts of sensory energy.

研究錯覺時，學生應問三個問題。第一，錯覺改變的是感覺證據、先驗權重，還是反應標準？第二，效應在哪些物種、年齡和文化經驗中出現，邊界條件是甚麼？第三，神經證據是否顯示相應表徵真的改變，還是受試者只是在判斷階段被線索影響？能回答這三問，才算把錯覺從趣聞提升為理論證據。否則，錯覺展示再精彩，也只是課堂魔術。

When studying illusions, students should ask three questions. First, does the illusion change sensory evidence, prior weighting, or response criterion? Second, in which species, ages, and cultural experiences does the effect appear, and what are its boundary conditions? Third, does neural evidence show that the corresponding representation truly changes, or are observers influenced only at the judgment stage? Answering these questions elevates an illusion from anecdote to theoretical evidence; otherwise, however striking the demonstration, it remains classroom magic.

### Deep Dive 4：面孔加工與面孔失認症

面孔是人類社會知覺的特殊刺激：我們從中讀取身份、情緒、注視方向、年齡和說話內容，而且通常在極短時間內完成。面孔加工涉及整體和構型資訊，即眼睛間距、臉寬和五官相對位置，而不只是逐個部件的清單。倒轉面孔會不成比例地破壞辨認，正是構型加工的經典證據。梭狀回面孔區、枕葉面孔區和顳上溝等節點組成網絡，分別偏重身份、早期面孔偵測和動態社交線索，但分工是相對的而非絕對的。

Faces are special stimuli for human social perception: we read identity, emotion, gaze direction, age, and speech from them, usually within a very short time. Face processing involves holistic and configural information, such as eye spacing, face width, and relative feature positions, not merely a list of separate parts. Inverting a face disproportionately disrupts recognition, a classic sign of configural processing. The fusiform face area, occipital face area, and superior temporal sulcus form a network weighted respectively toward identity, early face detection, and dynamic social cues, but the division of labour is relative rather than absolute.

面孔失認症可分為後天性和發展性。後天性多與枕顳葉損傷有關，發展性則在沒有明顯腦損傷的情況下終生難以辨認面孔。患者常依靠聲音、髮型、步態和情境補償，物體辨認可能相對保留。這種解離支持面孔加工具有相對專門化，但不能單獨證明完全獨立模塊，因為面孔任務通常要求在類別內做精細區分，難度本身也可能造成差異。嚴謹研究需匹配任務難度、熟悉度和刺激變異，並檢查患者在其他專家類別上的表現。

Prosopagnosia can be acquired or developmental. The acquired form often follows occipitotemporal damage, whereas the developmental form involves lifelong difficulty recognising faces without obvious brain injury. Patients often compensate using voice, hairstyle, gait, and context, while object recognition may be relatively preserved. This dissociation supports relative specialisation for face processing but cannot alone prove a wholly independent module, because face tasks usually require fine within-category discrimination and difficulty itself may create differences. Rigorous research must match task difficulty, familiarity, and stimulus variability and examine performance in other expert categories.

發展證據同樣需要謹慎解讀。新生兒偏好類似面孔的圖案，嬰兒在第一年迅速發展面孔辨認，其他種族效應在嬰兒期後段逐漸出現，反映經驗如何調諧系統。老年人的面孔辨認平均下降，但個體差異很大，健康、視力、認知速度和社交接觸都會影響表現。把平均年齡效應套到個人身上，是臨床和教育判斷中的常見錯誤；評估應以個人基線和功能影響為準。

Developmental evidence also needs careful interpretation. Newborns prefer face-like patterns, infants develop face recognition rapidly during the first year, and the other-race effect emerges later in infancy, reflecting how experience tunes the system. Face recognition declines on average in older adults, but individual differences are large and health, vision, cognitive speed, and social contact all matter. Applying average age effects to an individual is a common error in clinical and educational judgment; assessment should rest on personal baseline and functional impact.

### Deep Dive 5：臨床、技術與研究方法

進階知覺研究的臨床價值，在於把症狀拆解為可測量和可干預的機制。自閉症譜系、精神分裂症和老化都曾被報告與跨模態整合差異有關，但群體平均差異不能直接診斷個人，更不能忽略任務理解、注意、藥物和感覺敏銳度等混雜因素。聲音誘發閃光錯覺或 McGurk 效應的減弱，必須在控制基本視聽功能後才有解釋意義。好的臨床知覺研究同時報告效應量、重測可靠性和功能後果，而不是只報告統計顯著性。

The clinical value of advanced perception research lies in decomposing symptoms into measurable and intervenable mechanisms. Autism spectrum conditions, schizophrenia, and ageing have all been associated with differences in multisensory integration, but group-average differences cannot diagnose individuals and must not ignore confounds such as task comprehension, attention, medication, and sensory acuity. Reduced sound-induced flash or McGurk effects are interpretable only after basic audiovisual function is controlled. Good clinical perception research reports effect sizes, test-retest reliability, and functional consequences, not statistical significance alone.

技術應用同樣受知覺原理約束。虛擬實境若視覺運動與前庭訊號不一致，會引發暈動；擴增實境若延遲過高，虛擬物體會與真實世界脫節；助聽和人工耳蝸需要利用視覺口型補足聽覺；低視力復康則要訓練剩餘視野的搜尋策略。這些應用成敗往往不取決於硬件規格表，而取決於是否尊重時間整合窗口、可靠性加權、擁擠效應和學習特異性。知覺科學因此是人機介面設計的基礎，而非事後裝飾。

Technological applications are likewise constrained by perceptual principles. Virtual reality induces motion sickness when visual motion conflicts with vestibular signals; augmented reality objects detach from the real world when latency is too high; hearing aids and cochlear implants can exploit visual lip cues to supplement audition; low-vision rehabilitation trains search strategies for the remaining visual field. Success often depends less on hardware specification sheets than on respecting temporal integration windows, reliability weighting, crowding, and learning specificity. Perception science is therefore a foundation for human-computer interface design, not an afterthought.

方法上，心理物理學、眼動、腦電圖、腦磁圖、功能磁共振、經顱刺激和計算建模各有長短。行為實驗能精確測量門檻卻難以定位機制，腦影像能定位網絡卻受時間解析度或逆推論限制，刺激方法能提供因果證據卻有空間特異性和安全性邊界。最有說服力的結論通常來自匯聚證據：同一機制在行為預測、神經時序、損傷解離和模型擬合上同時成立。學生應養成習慣，看到任何單一方法宣稱已解決知覺問題時，先問它沒有測量甚麼。

Methodologically, psychophysics, eye tracking, electroencephalography, magnetoencephalography, functional magnetic resonance imaging, transcranial stimulation, and computational modelling each have strengths and weaknesses. Behavioural experiments measure thresholds precisely but struggle to localise mechanisms, brain imaging localises networks but is limited by temporal resolution or reverse inference, and stimulation methods provide causal evidence within spatial-specificity and safety bounds. The most convincing conclusions usually come from converging evidence: the same mechanism holds across behavioural prediction, neural timing, lesion dissociation, and model fitting. Students should habitually ask, whenever a single method claims to have solved a perception problem, what it did not measure.

## 十個深度問題詳解 Detailed Solutions to Ten Deep Questions

### 詳解 1

伽馬同步與綁定相關，並不足以證明因果。同步可能由共同輸入造成，也可能只是注意提高反應增益後的伴隨現象。要建立因果證據，研究需要選擇性操控同步的時間關係而不改變平均放電率，並觀察綁定錯誤是否隨之改變；同時還要證明下游讀出機制真的利用相位資訊。現有證據支持同步參與跨區溝通和注意選擇，但把同步稱為唯一的綁定標籤仍然過強。位置、物體檔案、遞迴處理和學習先驗共同約束組合，才是較穩健的解釋。

Correlation between gamma synchrony and binding does not prove causation. Synchrony may arise from common input or accompany attentional gain. Causal evidence requires selectively manipulating temporal relations without changing mean firing rates and observing whether binding errors change accordingly, while also showing that downstream readout truly uses phase information. Current evidence supports synchrony in interareal communication and attentional selection, but calling it the sole binding label remains too strong. Location, object files, recurrent processing, and learned priors jointly constraining combinations is the more robust account.

### 詳解 2

大腦估計可靠性的方法包括追蹤過去預測誤差、比較不同感官的一致性、利用刺激強度和模糊程度等線索，以及根據情境調整精密度。霧天降低視覺權重、噪音環境提高視覺口型價值，都是重新校準的例子。校準不是瞬間完成的，長期感覺改變後需要學習期，期間可能出現適應不良。臨床上，助聽器、眼鏡或人工耳蝸改變輸入後，患者需要時間和訓練讓權重重新適應，單靠裝置規格不能保證知覺整合立即恢復。

The brain estimates reliability by tracking past prediction errors, comparing agreement across senses, using cues such as stimulus intensity and blur, and adjusting precision by context. Fog reducing visual weight and noise increasing the value of lip cues are examples of recalibration. Calibration is not instantaneous; long-term sensory change requires a learning period during which maladaptation can occur. Clinically, after hearing aids, glasses, or cochlear implants change input, patients need time and training for weights to readapt, and device specifications alone cannot guarantee immediate recovery of perceptual integration.

### 詳解 3

McGurk 效應難以用知識糾正，因為視聽語音整合發生在知覺組織的早期自動階段，意識判斷接收到的已經是融合後的結果。知道刺激被操控可以改變報告策略或信心，卻未必能把已整合的音位拆回原始感官成分。這揭示知覺並非完全受信念穿透：高層知識能影響注意和解釋，卻不能任意改寫低層整合規則。類似的認知不可穿透性也見於許多錯覺，說明知覺系統的模組化是程度問題，而非全有全無。

The McGurk effect resists correction by knowledge because audiovisual speech integration occurs at an early automatic stage of perceptual organisation, and conscious judgment receives an already fused result. Knowing that the stimulus was manipulated may change reporting strategy or confidence without splitting the integrated phoneme back into original sensory components. This shows that perception is not fully penetrable by belief: higher knowledge influences attention and interpretation but cannot arbitrarily rewrite low-level integration rules. Similar cognitive impenetrability in many illusions indicates that modularity is a matter of degree, not all-or-none.

### 詳解 4

預測編碼最有說服力地解釋填充、錯覺輪廓、重複抑制和情境調節，因為這些現象都顯示知覺受期望塑造。它的風險在於先驗和精密度若可任意事後調整，便能解釋任何結果。避免空轉的方法是預先登記模型結構、由獨立任務估計先驗、預測神經反應的時序和方向，並與非預測模型比較。若模型只在看到資料後才挑選參數，它的解釋力應被大幅折扣。理論的價值來自冒險預測，而非詞彙覆蓋面。

Predictive coding most convincingly explains filling-in, illusory contours, repetition suppression, and contextual modulation, because all show perception shaped by expectation. Its risk is that priors and precision, if freely adjusted after the fact, can explain any result. Avoiding vacuity requires preregistering model structure, estimating priors from independent tasks, predicting the timing and direction of neural responses, and comparing against non-predictive models. If parameters are chosen only after seeing the data, explanatory credit should be heavily discounted. A theory's value comes from risky predictions, not vocabulary coverage.

### 詳解 5

特異性在任務要求極精細區分時是適應性的，因為它利用狹窄調諧的表徵換取高解析度，例如辨認相似面孔或微小音高差異。當訓練目標是廣泛技能，例如閱讀、導航或臨床影像篩查，過度特異性便成為浪費，學習者只在訓練刺激上進步而不能遷移。設計訓練時應混合穩定核心與變化範例，先建立可遷移的任務結構，再逐步加入精細辨別，並以未訓練刺激和真實任務檢驗成果。

Specificity is adaptive when a task requires extremely fine distinctions, because it trades narrowly tuned representations for high resolution, as in recognising similar faces or small pitch differences. When the training goal is a broad skill such as reading, navigation, or clinical image screening, excessive specificity becomes wasteful because learners improve only on trained stimuli without transfer. Training design should mix a stable core with varied examples, establish transferable task structure first, then add fine discrimination, and test outcomes on untrained stimuli and real tasks.

### 詳解 6

綁定成功不等於意識覺察。無意識啟動、盲視和掩蔽刺激研究顯示，特徵組合和物體資訊可在未報告情況下影響反應；相反，意識經驗通常需要資訊進入可供報告、記憶和靈活控制的工作空間。綁定可能是意識的必要條件之一，卻不是充分條件，因為局部綁定可以在沒有全局存取時發生。把綁定、注意和意識三者分開，能解釋為何患者或受試者在否認看見時仍表現出系統性視覺能力。

Successful binding does not equal conscious awareness. Unconscious priming, blindsight, and masked-stimulus research show that feature combinations and object information can influence responses without report; conscious experience usually requires information to enter a workspace available for report, memory, and flexible control. Binding may be one necessary condition for awareness but is not sufficient, because local binding can occur without global access. Separating binding, attention, and consciousness explains why patients or observers can show systematic visual ability while denying that they see.

### 詳解 7

完形補全顯示，被遮擋物體的隱藏部分仍參與知覺組織，系統表徵的是物體而非僅僅可見碎片。填充現象顯示，缺失輸入不必然被經驗為空洞，周圍情境提供的最佳解釋可主導經驗。兩者共同否定逐點複製模型：視網膜影像只是證據來源，知覺結果是對三維場景原因的推論。可是，推論並非任意幻想，它受邊緣對齊、共同運動、深度線索和表面連續性嚴格約束，違反約束時補全便會減弱或消失。

Amodal completion shows that hidden parts of occluded objects still participate in perceptual organisation; the system represents objects, not merely visible fragments. Filling-in shows that missing input is not necessarily experienced as a hole, because the best explanation from surrounding context can dominate experience. Together they refute the point-by-point copying model: the retinal image is a source of evidence, while the percept is an inference about causes in the three-dimensional scene. Inference is not arbitrary fantasy, however; it is tightly constrained by edge alignment, common motion, depth cues, and surface continuity, and completion weakens or disappears when constraints are violated.

### 詳解 8

高效編碼主張神經系統以有限能量和神經元傳遞最多有用資訊，因此會去除冗餘、稀疏化反應，並只強調未被預測的部分。忠實表徵的直覺則要求內部狀態盡量複製外界。兩者並非完全衝突：系統可以對任務相關變量保持忠實，同時丟棄可預測的冗餘。判斷標準不是表徵看起來像不像照片，而是它能否支持辨別、行動和學習，並在噪音下保持穩定。壓縮得好不是失真，而是把資源留給真正新的資訊。

Efficient coding proposes that the nervous system transmits the most useful information with limited energy and neurons, removing redundancy, sparsifying responses, and emphasising unpredicted components. The intuition of faithful representation demands that internal states copy the external world as closely as possible. The two are not wholly opposed: a system can remain faithful to task-relevant variables while discarding predictable redundancy. The criterion is not whether representation looks like a photograph, but whether it supports discrimination, action, and learning while remaining stable under noise. Good compression is not distortion; it reserves resources for genuinely new information.

### 詳解 9

面孔失認症顯示面孔辨認可與一般物體辨認解離，支持面孔網絡的相對專門化，尤其當損傷位置、倒轉效應和構型加工證據匯聚時更為有力。但單一解離不能證明完全獨立模塊，因為面孔任務可能更難、更依賴精細類別內區分，或更受熟悉度影響。雙重解離、匹配難度、發展證據和神經選擇性共同成立時，專門化主張才穩固。現代觀點多把面孔加工視為高度專門化但與一般物體和社交認知網絡互動的系統。

Prosopagnosia shows that face recognition can dissociate from general object recognition, supporting relative specialisation of face networks, especially when lesion location, inversion effects, and configural-processing evidence converge. A single dissociation cannot prove a wholly independent module, because face tasks may be harder, depend more on fine within-category discrimination, or be more affected by familiarity. Specialisation claims become secure when double dissociations, matched difficulty, developmental evidence, and neural selectivity align. Contemporary views mostly treat face processing as highly specialised yet interacting with general object and social-cognition networks.

### 詳解 10

運動知覺依賴方向選擇性神經元、MT 等運動敏感區域、眼動補償和對自我運動的估計。正常導航需要把物體運動與頭部和眼睛運動造成的影像變化分開；運動後效和誘發運動則顯示適應與情境參照系如何扭曲判斷。神經疾病或損傷可造成運動知覺受損，患者難以判斷速度和方向，過馬路或接物變得危險。評估時應區分基本方向辨別、全局運動整合、生物運動辨認和行動使用，因為它們的脆弱點並不相同。

Motion perception depends on direction-selective neurons, motion-sensitive areas such as MT, eye-movement compensation, and estimation of self-motion. Normal navigation requires separating object motion from image changes caused by head and eye movements; motion aftereffects and induced motion show how adaptation and contextual reference frames distort judgment. Neurological disease or injury can impair motion perception so that speed and direction are hard to judge, making crossing roads or catching objects dangerous. Assessment should distinguish basic direction discrimination, global motion integration, biological-motion recognition, and use for action, because their vulnerabilities differ.

## 本章總結 Chapter Summary

本章把進階知覺理解為受約束的推論：特徵先被平行登記，注意和物體檔案完成綁定，預測與誤差持續修正解釋，跨模態訊號按可靠性加權，學習則在多個時間尺度上重塑系統。錯覺、臨床解離和專家表現不是附錄，而是檢驗理論邊界的關鍵證據。學生若能對每個現象追問證據、先驗、權重、表徵層級和行動目的，便已掌握本章最重要的思考工具。

This chapter understands advanced perception as constrained inference: features are first registered in parallel, attention and object files accomplish binding, prediction and error continually revise interpretation, multisensory signals are weighted by reliability, and learning reshapes the system across timescales. Illusions, clinical dissociations, and expert performance are not appendices but key evidence for testing theoretical boundaries. If students can ask of every phenomenon about evidence, priors, weights, representational level, and action goals, they have mastered the chapter's most important thinking tools.

源稿中與知覺無關的物理方程式、物理學家文獻表和課程總結已移除，因為它們不屬於 PSYC3061 的學科內容；Ponzo 錯覺名稱、McGurk 效應比例的適用範圍、搜尋斜率和神經時間數字的任務依賴性亦已修正或加註。保留下來的數字均應理解為文獻中常見量級和教學近似，而非跨刺激、跨人群不變的常數。引用任何數字時，學生應同時說明任務、樣本和測量方法。

Physics equations, physicist reference tables, and course summaries unrelated to perception have been removed from the source because they do not belong to PSYC3061; the Ponzo illusion name, the scope of McGurk-effect proportions, and the task dependence of search slopes and neural timing figures have also been corrected or qualified. Retained numbers should be understood as common magnitudes and teaching approximations from the literature, not constants invariant across stimuli and populations. When citing any number, students should also state the task, sample, and measurement method.

## 參考文獻 References

- Ahissar, M., & Hochstein, S. (2004). The reverse hierarchy theory of visual perceptual learning. *Trends in Cognitive Sciences*.
- Ernst, M. O., & Banks, M. S. (2002). Humans integrate visual and haptic information in a statistically optimal fashion. *Nature*.
- Friston, K. (2010). The free-energy principle: A unified brain theory? *Nature Reviews Neuroscience*.
- Gibson, J. J. (1979). *The Ecological Approach to Visual Perception*.
- Kanwisher, N., McDermott, J., & Chun, M. M. (1997). The fusiform face area: A module in human extrastriate cortex specialized for face perception. *Journal of Neuroscience*.
- McGurk, H., & MacDonald, J. (1976). Hearing lips and seeing voices. *Nature*.
- Milner, A. D., & Goodale, M. A. (1992). Separate visual pathways for perception and action. *Trends in Neurosciences*.
- Rao, R. P. N., & Ballard, D. H. (1999). Predictive coding in the visual cortex: A functional interpretation of some extra-classical receptive-field effects. *Nature Neuroscience*.
- Shadlen, M. N., & Movshon, J. A. (1999). Synchrony unbound: A critical evaluation of the temporal binding hypothesis. *Neuron*.
- Simons, D. J., & Chabris, C. F. (1999). Gorillas in our midst: Sustained inattentional blindness for dynamic events. *Perception*.
- Treisman, A. M., & Gelade, G. (1980). A feature-integration theory of attention. *Cognitive Psychology*.
- Wolfe, J. M. (1994). Guided Search 2.0: A revised model of visual search. *Psychonomic Bulletin & Review*.
