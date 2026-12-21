---
title_en: "Orbital AI Compute Remains Dependent on Earth Networks, Narrowing Near-Term Uses"
title_zh: "軌道AI運算仍賴地面網路支撐，近期應用場景受限"
summary_en: "Space-based data centers capable of running AI workloads will remain dependent on Earth-based ground stations, fiber links, and satellite capacity to move data, analysts told Data Center Knowledge, with latency and bandwidth constraints limiting near-term viable applications to small-dataset workloads and data already generated in space."
summary_zh: "分析師告訴《資料中心知識》，能夠執行AI工作負載的太空資料中心，將長期依賴地面站、光纖鏈路與衛星容量來傳輸資料，延遲與頻寬的限制，使近期可行的應用場景僅限於小型資料集工作負載，以及本就在太空中產生的資料。"
body_en: |
  Space-based data centers capable of running AI workloads will remain dependent on Earth-based ground stations, fiber links, and satellite capacity to function, according to industry analysts, with latency and bandwidth constraints determining which applications are practical in orbit and which are not.

  The dependency means enterprises evaluating orbital computing must weigh not just whether compute can be deployed in space, but whether the value of processing data there justifies the cost, delay, and operational complexity of transporting that data between Earth and orbit, according to Ben Elms, CEO of managed network provider Expereo.

  ## Latency and bandwidth set hard limits

  Latency will be one of the clearest dividing lines between viable and impractical use cases, Elms told Data Center Knowledge. Long-running analytics jobs may tolerate round-trip delays in the hundreds of milliseconds; interactive applications would need response times in the tens of milliseconds; industrial systems requiring single-digit-millisecond response times would still need compute located near where data originates.

  Bandwidth poses an equally hard constraint. Elms estimated that transferring a petabyte, roughly one quadrillion bytes of data, over a dedicated 1-Gbps (gigabit-per-second) uplink would take roughly three months under ideal conditions. That figure illustrates how quickly data movement becomes a bottleneck for large-scale workloads.

  Distributed AI training workloads, which spread computation across clustered infrastructure and require fast, stable, and highly reliable connectivity, face particular difficulty under those conditions, Elms said.

  ## Early use cases narrow to data already in space

  The most plausible near-term applications for orbital computing are limited, Elms said: relatively small datasets sent to space for intensive processing, with compact results returned to Earth, or data that already originates in orbit, such as Earth observation imagery.

  Leon Alkalai, founder and CEO of Sophia Space, said terrestrial infrastructure is likely to maintain a substantial capacity advantage for at least the next five to 10 years. In his view, AI model development will remain on Earth, with only inference engines, the components that execute a trained model to generate outputs, deployed to edge systems and smaller data centers in orbit.

  That model would still require more uplink capacity than satellite operators have historically needed. "Until recently, uplink was mainly for the purpose of commanding, which requires very low bandwidth," Alkalai said.

  The clearest near-term business case, Alkalai said, remains processing data that originates in space rather than sending large volumes of terrestrial enterprise data into orbit.

  ## Orbital networks introduce constant variability

  Unlike terrestrial infrastructure, orbital systems operate in a constantly shifting network environment. As satellites move, handoffs occur and ground-station availability changes, altering both the available capacity and the path application traffic takes in real time.

  "As satellites move, laser-link routes and ground-station connections change, shifting the available capacity and network path," Elms said.

  Enterprises accustomed to designing around stable terrestrial routes would need to plan for that variability from the outset, including alternative connections, automatic failover, and routing policies that keep latency-sensitive workloads on Earth when orbital paths cannot deliver required performance, Elms said. For critical applications, terrestrial fallback capacity would remain essential.

  Workloads designed to run asynchronously, or systems that can save progress and resume later, may absorb temporary interruptions more easily than others. Even then, resilience would depend on the strength of the underlying terrestrial and satellite network.

  Bill Ray, distinguished vice president analyst and chief of research at Gartner, said optical ground stations, which use laser communications rather than radio signals to transmit data between Earth and orbit, will be critical to enabling high-capacity transfers. Laser communications have been demonstrated, Ray said, but cloud cover and atmospheric conditions still pose challenges for reliable ground-to-space links.

  ## Economics and governance remain unresolved

  Ray questioned whether orbital computing can make economic sense at scale, citing unresolved engineering demands including cooling, radiation shielding, and other infrastructure requirements that remain easier to address on Earth. "Orbital computing cannot economically compete with data centers on Earth," he said.

  Governance presents a parallel challenge. As data moves through ground stations, satellite links, and orbital servers, enterprises will need clear assurances about where information is processed and who can access it at each stage, Elms said. Providers will need to document the jurisdictions, infrastructure, and operational controls involved and support those commitments with auditable safeguards. Encryption and, where possible, customer control of encryption keys would need to extend across the full data chain, from terrestrial network connections to systems in orbit.

  ## Testing moves from concept to execution

  SpaceX has received authorization for its Starmind constellation, with in-space data processing identified as one of the first commercially plausible applications of orbital infrastructure, a signal Alkalai said aligns with the view that orbital computing should focus on data generated in space rather than data lifted from terrestrial enterprises.

  Google's planned orbital AI computing test with Blue Origin, intended to evaluate rack-scale computing in space, represents a further step toward determining whether orbital processing can be made practical at scale.
body_zh: |
  ## 軌道AI運算仍賴地面網路支撐，近期應用場景受限

  產業分析師指出，能夠執行AI工作負載的太空資料中心，將長期仰賴地面站、光纖鏈路與衛星容量才能正常運作，延遲與頻寬的限制將決定哪些應用場景在軌道上具有可行性、哪些則否。

  這種依賴性意味著，正在評估軌道運算的企業不僅需要思考能否在太空中部署運算資源，更必須衡量在太空中處理資料的價值，是否足以抵銷在地球與軌道之間傳輸資料所帶來的成本、延遲與營運複雜度。上述觀點來自託管網路服務供應商 Expereo 的執行長 Ben Elms。

  ## 延遲與頻寬設下硬性限制

  Elms 告訴《資料中心知識》，延遲將是區分可行與不可行應用場景最明確的界線。長時間執行的分析工作或許能容忍數百毫秒的來回延遲；互動式應用程式則需要數十毫秒以內的回應時間；至於需要個位數毫秒回應時間的工業系統，仍必須將運算資源部署在資料產生地的附近。

  頻寬同樣構成一道難以突破的硬性限制。Elms 估算，透過一條專屬的 1 Gbps（每秒十億位元）上行鏈路傳輸一拍位元組（petabyte，約一千兆位元組）的資料，在理想條件下大約需要三個月。這個數字清楚說明，對於大規模工作負載而言，資料傳輸很快就會成為瓶頸。

  Elms 表示，分散式 AI 訓練工作負載需要將運算分散至叢集化基礎設施，並要求快速、穩定且高度可靠的連線，在上述條件下將面臨特別嚴峻的挑戰。

  ## 早期應用場景聚焦於太空中既有的資料

  Elms 表示，軌道運算近期最具可行性的應用場景相當有限：將規模相對較小的資料集送上太空進行密集處理，再將精簡後的結果傳回地球；或者處理本就源自軌道的資料，例如地球觀測影像。

  Sophia Space 創辦人暨執行長 Leon Alkalai 表示，地面基礎設施在未來至少五到十年內，可能仍將維持相當大的容量優勢。他認為，AI 模型的開發將持續留在地球上，只有推論引擎——也就是執行已訓練模型以產生輸出結果的元件——才會部署到邊緣系統與軌道上規模較小的資料中心。

  這樣的模式仍需要比衛星營運商歷來所需更高的上行容量。Alkalai 說：「直到不久前，上行鏈路主要用於指令傳送，所需頻寬極低。」

  Alkalai 表示，目前最明確的近期商業案例，仍是處理源自太空的資料，而非將大量地面企業資料送上軌道。

  ## 軌道網路帶來持續不斷的變動性

  與地面基礎設施不同，軌道系統運作於一個持續變動的網路環境中。隨著衛星移動，換手事件不斷發生，地面站的可用性也隨之改變，使可用容量與應用程式流量所經路徑在即時狀態下持續變化。

  Elms 說：「隨著衛星移動，雷射鏈路路由與地面站連線不斷改變，可用容量與網路路徑也隨之轉移。」

  Elms 表示，習慣圍繞穩定地面路由進行規劃的企業，需要從一開始就將這種變動性納入考量，包括備用連線、自動容錯移轉，以及當軌道路徑無法滿足所需效能時，能將延遲敏感工作負載保留在地球上的路由策略。對於關鍵應用程式而言，地面備援容量仍將不可或缺。

  設計為非同步執行的工作負載，或能夠儲存進度並於稍後恢復的系統，可能比其他類型的工作負載更容易承受暫時性中斷。即便如此，韌性仍取決於底層地面與衛星網路的強健程度。

  Gartner 傑出副總裁分析師暨研究長 Bill Ray 表示，光學地面站——以雷射通訊而非無線電訊號在地球與軌道之間傳輸資料——將是實現高容量傳輸的關鍵。Ray 指出，雷射通訊已獲得技術驗證，但雲層覆蓋與大氣條件對於穩定的地對空鏈路仍構成挑戰。

  ## 經濟效益與治理問題懸而未決

  Ray 質疑軌道運算是否能在規模化後達到經濟效益，並列舉了一系列尚未解決的工程需求，包括散熱、輻射屏蔽，以及其他在地球上更容易因應的基礎設施要求。他說：「軌道運算在經濟上無法與地球上的資料中心相競爭。」

  治理是另一項平行挑戰。Elms 表示，隨著資料流經地面站、衛星鏈路與軌道伺服器，企業需要清楚的保證，明確知道資訊在每個階段於何處處理、何人可以存取。服務供應商需要記錄所涉及的司法管轄區、基礎設施與營運控管措施，並以可稽核的防護機制支撐這些承諾。加密措施，以及在可能的情況下由客戶掌控加密金鑰，必須延伸涵蓋整條資料鏈，從地面網路連線到軌道上的系統皆然。

  ## 測試從概念邁向實際執行

  SpaceX 已獲授權建置其 Starmind 星系，太空中的資料處理被列為軌道基礎設施最早具有商業可行性的應用之一。Alkalai 表示，這一訊號與他的看法相符——軌道運算應聚焦於太空中產生的資料，而非從地面企業搬運上去的資料。

  Google 計畫與 Blue Origin 合作進行的軌道 AI 運算測試，旨在評估機架規模運算設備在太空中的可行性，代表著朝向確認軌道處理能否在規模化後付諸實際應用又邁進了一步。
date: "2026-12-22"
source_published: "2026-12-21T16:40:50.000Z"
category: "networking"
secondary_categories: ["compute"]
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: Orbital AI Still Depends on Earth Networks (trust 3/5)."
sources:
  - url: "https://www.datacenterknowledge.com/edge-data-centers/orbital-ai-still-depends-on-earth-networks"
    title: "Orbital AI Still Depends on Earth Networks"
    trust: 3
    type: primary
    published_at: "2026-12-21T16:40:50.000Z"
---
