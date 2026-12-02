---
title_en: "Cerebras and NVIDIA Announce Disaggregated Inference Collaboration at GTC DC 2026"
title_zh: "Cerebras 聯手輝達宣布分離式推論合作，發布多年硬體路線圖"
summary_en: "Cerebras and NVIDIA announced a disaggregated inference partnership at GTC Washington DC 2026, pairing Cerebras's Wafer Scale Engine processors with NVIDIA's server GPUs to handle separate AI inference stages on specialized hardware. The Cerebras-led deal adds the industry's largest AI GPU vendor to Cerebras's partner roster alongside an existing AMD collaboration."
summary_zh: "Cerebras 與輝達在 GTC 華盛頓特區 2026 大會宣布分離式推論合作，以 Cerebras 晶圓級引擎（WSE）處理器搭配輝達伺服器 GPU，各司其職處理 AI 推論的預填與解碼兩大階段。此次由 Cerebras 主導的合作涵蓋近期部署及多年硬體路線圖，繼 AMD 之後，再將業界最大 AI GPU 廠商納入合作陣容。"
body_en: |
  Cerebras and NVIDIA announced a disaggregated inference partnership at NVIDIA's GTC Washington DC 2026 conference, combining Cerebras's Wafer Scale Engine (WSE) processors with NVIDIA's server GPUs to handle separate stages of AI model inference on specialized hardware. The collaboration is Cerebras-led, covers both near-term deployments and a multi-year hardware roadmap, and was announced alongside NVIDIA's broader slate of GTC announcements.

  ## Current deployment

  Cerebras has already finalized a reference design pairing NVIDIA's GB300 NVL72 rack with its CS-3 system. That configuration is being used in Cerebras's Cloud service and in customer data center installations now. The GB300 NVL72 is one generation behind the companies' newest hardware, but is available in volume and has been validated for production.

  ## 2027 hardware roadmap

  The two companies plan a second reference design for 2027, combining NVIDIA's Vera Rubin NVL72 rack with Cerebras's CS-4 and forthcoming CS-5 systems. The CS-5 will be the first Cerebras product to use its next-generation WSE architecture. The announcement did not confirm whether Cerebras will deploy systems based on the 2027 reference design, though the company offered no indication it would not.

  ## Why disaggregated inference

  AI inference divides into two stages: prefill, in which the model processes an input prompt, and decode, in which the model generates output tokens sequentially. GPUs excel at prefill because of their high memory bandwidth and parallel compute. The WSE, built on a full silicon wafer, handles decode well but lacks the memory bandwidth and other resources to perform high-throughput prefill at the level server-grade GPUs achieve. Conversely, GPU decode performance can deteriorate significantly when low-latency responses are required.

  The disaggregated approach assigns each stage to the hardware best suited for it: GPUs for prefill, WSE for decode. Cerebras said the combination addresses latency shortcomings that each processor type faces when working alone.

  Of the two, Cerebras is more dependent on the arrangement than NVIDIA, the source noted. GPUs can still deliver high decode performance if high-latency, heavily batched operation is acceptable. The WSE has no comparable fallback for prefill, which is a primary reason the effort is Cerebras-led rather than NVIDIA-led.

  ## Software integration

  The partnership includes a software layer to tie the two hardware types together. Cerebras will use NVIDIA's Dynamo, an inference orchestration tool, to route and coordinate workloads between the GPU and WSE components. Cerebras's own KVPortal software, which manages key-value (KV) cache transfers between chips, will run on NVIDIA's hardware. KV caching stores intermediate attention computations so the model does not reprocess prior context on each generation step; KVPortal handles the movement of that data across the disaggregated cluster.

  ## Multi-vendor strategy

  The NVIDIA deal is Cerebras's second major GPU partnership for disaggregated inference. In July 2026, Cerebras partnered with AMD to pair WSE hardware with AMD's Instinct MI455X accelerators. The NVIDIA announcement adds the largest AI GPU vendor in the industry to that roster. Cerebras has not indicated it intends to treat either GPU vendor exclusively, and the structure of both deals supports a multi-supplier posture.

  The same disaggregation model has taken shape across the major GPU vendors. NVIDIA acquihired Groq; AMD partnered with Cerebras; and Intel entered a collaboration with SambaNova. In each case the design philosophy is consistent: GPUs handle prefill while a specialized processor handles decode.

  ## Deeper ecosystem integration under study

  Looking further ahead, Cerebras said it is exploring two additional integrations with NVIDIA's hardware ecosystem. Neither has been committed to and no timelines were given. One is adoption of NVIDIA's MGX rack-scale architecture, a standardized physical framework for integrating accelerators into NVIDIA-designed rack systems. The other is NVLink Fusion, NVIDIA's set of technologies for connecting third-party silicon to NVIDIA chips via NVLink networking or NVLink-C2C, a chip-to-chip interconnect standard.

  ## Industry implications

  The partnership extends Cerebras's argument that its WSE architecture is suited to operate as a component inside large-scale inference clusters rather than as a standalone system. For NVIDIA, the deal adds Cerebras as a customer for GPU hardware and software. Combined WSE-and-GPU clusters will be available through Cerebras Cloud and through customer-owned data center deployments.

  The 2027 reference design, targeting Vera Rubin NVL72 racks alongside the CS-4 and CS-5, will mark the first time Cerebras's next-generation WSE is deployed in a disaggregated configuration with NVIDIA hardware.
body_zh: |
  Cerebras 與輝達在輝達 GTC 華盛頓特區 2026 大會宣布分離式推論合作，將 Cerebras 的晶圓級引擎（WSE）處理器與輝達的伺服器 GPU 結合，由專用硬體分別處理 AI 模型推論的不同階段。此次合作由 Cerebras 主導，涵蓋近期部署及多年硬體路線圖，並於輝達發布一系列 GTC 公告之際同步宣布。

  ## 當前部署

  Cerebras 已完成一套參考設計，將輝達的 GB300 NVL72 機架與自家 CS-3 系統配對。該配置目前已用於 Cerebras 雲端服務及客戶的資料中心部署。GB300 NVL72 比兩家公司最新的硬體落後一個世代，但已可大量供貨，並通過量產驗證。

  ## 2027 年硬體路線圖

  兩家公司計畫在 2027 年推出第二套參考設計，將輝達的 Vera Rubin NVL72 機架與 Cerebras 的 CS-4 及即將推出的 CS-5 系統結合。CS-5 將是 Cerebras 首款採用次世代 WSE 架構的產品。此次公告並未確認 Cerebras 是否會部署基於 2027 年參考設計的系統，但該公司也未表示不會。

  ## 為何採用分離式推論

  AI 推論分為兩個階段：預填（prefill），即模型處理輸入提示；以及解碼（decode），即模型依序生成輸出詞元。GPU 因具備高記憶體頻寬與平行運算能力，擅長處理預填階段。WSE 建構於整片矽晶圓上，解碼表現優異，但在記憶體頻寬及其他資源上，難以達到伺服器級 GPU 的高吞吐量預填水準。相對地，當需要低延遲回應時，GPU 的解碼效能可能大幅下滑。

  分離式架構將各階段分配給最適合的硬體：GPU 負責預填，WSE 負責解碼。Cerebras 表示，此組合解決了單獨使用各類處理器時所面臨的延遲瓶頸。

  在兩方之中，Cerebras 對這套架構的依賴程度高於輝達。若能接受高延遲、大批次的操作方式，GPU 仍可提供出色的解碼效能；而 WSE 在預填方面則缺乏類似的備案，這也是此次合作由 Cerebras 主導而非輝達主導的主要原因。

  ## 軟體整合

  此次合作包含一個軟體層，用以串接兩種硬體。Cerebras 將採用輝達的 Dynamo（一款推論協調工具）來路由及協調 GPU 與 WSE 元件之間的工作負載。Cerebras 自家的 KVPortal 軟體負責管理晶片間的鍵值（KV）快取傳輸，並將在輝達硬體上執行。KV 快取儲存中間注意力運算結果，使模型無需在每個生成步驟重新處理先前的脈絡；KVPortal 則負責在分離式叢集中搬移這些資料。

  ## 多供應商策略

  與輝達的合作，是 Cerebras 在分離式推論領域的第二個主要 GPU 合作案。2026 年 7 月，Cerebras 與 AMD 合作，將 WSE 硬體與 AMD 的 Instinct MI455X 加速器配對。此次加入輝達，使業界最大的 AI GPU 供應商也納入了合作陣容。Cerebras 並未表示打算獨家綁定任何一家 GPU 廠商，兩項合作的架構均支援多供應商策略。

  同一套分離式架構模式已在各大 GPU 廠商間成形：輝達收購了 Groq；AMD 與 Cerebras 合作；英特爾則與 SambaNova 展開合作。各案的設計哲學一致：GPU 負責預填，專用處理器負責解碼。

  ## 深化生態系整合的探索

  展望更遠的未來，Cerebras 表示正探索與輝達硬體生態系的兩項額外整合，惟兩者均尚未確認，也未提供時程。其一是採用輝達的 MGX 機架規模架構——一套將加速器整合進輝達設計機架系統的標準化實體框架。其二是 NVLink Fusion，即輝達透過 NVLink 網路或 NVLink-C2C（晶片對晶片互連標準），將第三方晶片連接至輝達晶片的一套技術。

  ## 產業意涵

  此次合作進一步鞏固了 Cerebras 的論點：其 WSE 架構適合作為大規模推論叢集中的一個元件，而非單獨運作的獨立系統。對輝達而言，此合作使 Cerebras 成為其 GPU 硬體與軟體的客戶。結合 WSE 與 GPU 的叢集將透過 Cerebras Cloud 及客戶自建的資料中心部署提供。

  以 Vera Rubin NVL72 機架搭配 CS-4 與 CS-5 為目標的 2027 年參考設計，將標誌著 Cerebras 次世代 WSE 首次以分離式配置與輝達硬體協同部署。
date: "2026-12-03"
source_published: "2026-12-01T10:15:05.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["AMD", "Cerebras", "Groq", "Intel", "Nvidia", "Sambanova"]
trust:
  score: 3
  reasoning: "Single source: Cerebras and NVIDIA Collaborate on Disaggregated Inference Systems for Low-Latency AI (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/cerebras-and-nvidia-collaborate-on-disaggregated-inference-systems-for-low-latency-ai/"
    title: "Cerebras and NVIDIA Collaborate on Disaggregated Inference Systems for Low-Latency AI"
    trust: 3
    type: primary
    published_at: "2026-12-01T10:15:05.000Z"
---
