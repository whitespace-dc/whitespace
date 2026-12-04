---
title_en: "AWS cuts data center build time from 30 months to 12 months through factory parallelization"
title_zh: "AWS靠工廠平行化將資料中心建設週期從30個月壓縮至12個月"
summary_en: "Amazon Web Services says it has slashed the time from lease signing to a live data center from 30 months to roughly 12 months by shifting half of its electrical and mechanical engineering work into factories that run in parallel with construction. The company also claims to have freed 750 megawatts of additional capacity from its existing infrastructure through software-driven optimization."
summary_zh: "Amazon Web Services宣布，透過將電氣與機械工程作業移至工廠與建設工程同步並行，已將簽約至資料中心正式上線的時間從30個月大幅縮短至約12個月；公司同時透過軟體驅動的優化方案，從現有基礎設施中每年額外釋出相當於750百萬瓦的運算容量。"
body_en: |
  Amazon Web Services (AWS) has reduced its data center development timeline from 30 months to approximately 12 months, the company's chief AI and technology officer, Dr. Matt Wood, said on December 4 at the closing keynote of AWS re:Invent 2026. The company attributed the compression to a construction model that borrows techniques from software engineering: parallelizing tasks that were previously sequential, standardizing modular units, and shifting assembly work into factories.

  AWS also said that, separately from new construction, it has extracted the equivalent of 750 megawatts (MW) of additional compute capacity annually from its existing data centers through scheduling and placement optimization — without building additional hardware. For reference, the company described 750 MW as roughly 1.7 times the annual generating output of the Hoover Dam.

  ## How the build timeline was shortened

  In the traditional data center construction sequence, Wood described in his keynote, work proceeds in discrete steps: land acquisition, foundation and structure, mechanical and electrical systems, server installation, networking, cooling, software, testing, and finally customer handoff. Each phase must largely complete before the next begins, creating what he called "step function increases in capacity that only get switched on and made available to customers when you flip the switch."

  To compress that sequence, AWS has moved approximately 50 percent of its electrical and mechanical engineering work into factories that operate in parallel with the physical construction of the building. By the time a facility is structurally ready, much of its infrastructure hardware has already been manufactured and tested off-site.

  AWS is also applying a modular development philosophy drawn from software. Rather than completing and commissioning an entire facility at once, the company now designs around smaller, independently deliverable units — which Wood compared to software point releases — that can be brought online incrementally. All modules are standardized, and robotic assembly systems are used to build servers, including the installation of AWS's proprietary Trainium AI chips into chassis. Wood said the robotic systems have increased the number of servers assembled per hour and improved first-time pass rates, reducing rework.

  AWS said it is targeting a further halving of the 12-month timeline as modular unit sizes continue to shrink.

  ## Scale of current deployment

  AWS VP of Infrastructure Services Prasad Kalyanaraman told Data Center Dynamics that the company's total footprint at the end of 2026 will be double what it was at the end of 2024, following approximately 18 years of prior buildout before that pace accelerated. In any given week during 2026, Wood said, AWS has been bringing online 20 data center rooms, containing tens of thousands of AI accelerators, tens of thousands of servers, and hundreds of thousands of optical components.

  ## Extracting more from existing infrastructure

  Beyond new builds, AWS described a parallel effort to increase effective capacity from its current fleet. The company runs 1,300 different instance types — the virtual machine configurations customers purchase — across millions of servers. Because different instance types carry substantially different power draws, Wood said, there are significant opportunities to optimize how those instances are placed across physical servers, which AWS refers to internally as droplets.

  Through transformer-aware scheduling and dynamic traffic routing, AWS said it achieved a 15 percent reduction in EC2 instance placement fragmentation — meaning a greater share of physical resources are actively serving workloads at any given time. Combined with power routing optimization, the company said those efforts freed the equivalent of 750 MW of usable compute capacity annually from the existing installed base, without deploying additional servers.

  Kalyanaraman told Data Center Dynamics that AWS designs its data centers with headroom for power bursting, but that managing the mix of instance types against available power is an ongoing supply-chain challenge: "You're not getting all these servers at the same time. As a supply chain is building the servers, you have to look at the rate things are coming in, where you can slot them, and how you can maximize that use of power."

  ## Efficiency and sustainability figures

  AWS said its global average power usage effectiveness (PUE) — a standard industry metric measuring how much total facility power goes to computing equipment versus overhead such as cooling and lighting, where 1.0 is perfect efficiency — stands at 1.14. The company said that figure represents roughly 40 to 45 percent lower energy consumption compared with enterprise-operated on-premises data centers. Wood said AWS intends to continue pairing capacity expansion with low-carbon energy procurement and system optimization.

  ## Industry significance

  The 30-to-12-month compression, if sustained at the scale AWS is describing, represents a meaningful shift in how quickly hyperscale cloud providers can respond to demand signals, particularly for AI training and inference infrastructure where chip availability and facility readiness have both been cited as constraints. By front-loading long-lead procurement, parallelizing construction and manufacturing, and treating modular rooms as independently shippable units, AWS is applying supply-chain and software-development practices to a construction domain that has historically operated on multi-year timescales. The company said the modular approach is designed to continue shrinking, with the stated goal of reducing the 12-month figure by half.
body_zh: |
  Amazon Web Services（AWS）已將資料中心開發週期從30個月縮短至約12個月。公司首席人工智慧暨技術長Matt Wood博士於2026年12月4日在AWS re:Invent 2026閉幕主題演講中宣布了這項消息。AWS將這一壓縮成果歸因於一種借鑒軟體工程技術的建設模式：將原本循序進行的工作平行化、標準化模組單元，並將組裝作業移至工廠進行。

  AWS同時表示，在新建設施之外，透過排程與部署優化，每年可從現有資料中心中額外釋出相當於750百萬瓦（MW）的運算容量——無需建置額外的硬體。作為參考，公司將750 MW描述為約為胡佛水壩年發電量的1.7倍。

  ## 建設週期如何縮短

  Wood在主題演講中描述了傳統資料中心建設的流程：工作依序推進，包括土地取得、地基與結構體工程、機電系統、伺服器安裝、網路佈建、冷卻系統、軟體部署、測試，最後才是交付給客戶。每個階段必須大致完成後，下一個階段才能開始，他稱之為「階梯式容量增加，只有在扳下開關時才能正式啟用，提供給客戶使用」。

  為了壓縮這一流程，AWS已將約50%的電氣與機械工程作業移至工廠，與建築本體的物理建設同步並行。當設施在結構上竣工時，大部分的基礎設施硬體已在廠外完成製造與測試。

  AWS也將源自軟體的模組化開發理念應用於此。公司不再一次性完成並交付整個設施，而是圍繞更小型、可獨立交付的單元進行設計——Wood將其比喻為軟體的小版本更新——這些單元可以逐步上線。所有模組均經過標準化，並使用機器人組裝系統建造伺服器，包括將AWS自家研發的Trainium AI晶片安裝至機箱。Wood表示，機器人系統提升了每小時組裝的伺服器數量，並改善了首次通過率，從而減少了返工情形。

  AWS表示，隨著模組單元持續縮小，公司的目標是將12個月的週期再減半。

  ## 目前部署規模

  AWS基礎設施服務副總裁Prasad Kalyanaraman告訴Data Center Dynamics，到2026年底，公司的整體建設規模將是2024年底的兩倍——而在此之前，約需18年的累積建設才達到那個規模，此後才開始加速。Wood表示，2026年間，AWS每週都在上線20個資料中心機房，每個機房內含有數萬個AI加速器、數萬台伺服器，以及數十萬個光學元件。

  ## 從現有基礎設施挖掘更多效能

  除了新建設施，AWS也描述了一項平行努力，旨在提升現有機群的有效容量。公司在數百萬台伺服器上運行著1,300種不同的執行個體類型——即客戶購買的虛擬機器配置。由於不同執行個體類型的耗電量差異顯著，Wood表示，如何優化這些執行個體在實體伺服器（AWS內部稱為「droplets」）上的部署方式，存在相當大的優化空間。

  透過感知Transformer架構的排程機制與動態流量路由，AWS表示EC2執行個體部署的碎片化程度降低了15%——即在任何給定時間，有更大比例的實體資源正在服務工作負載。結合電力路由優化，公司表示這些努力每年從現有裝機基礎中釋出了相當於750 MW的可用運算容量，無需部署額外伺服器。

  Kalyanaraman告訴Data Center Dynamics，AWS在設計資料中心時預留了電力突增的緩衝空間，但管理執行個體類型組合與可用電力之間的關係，仍是一項持續性的供應鏈挑戰：「你不可能同時取得所有伺服器。在供應鏈建造伺服器的過程中，你必須觀察設備的進駐速率、可以將其安置在何處，以及如何最大化電力使用效率。」

  ## 效率與永續指標

  AWS表示，其全球平均電能使用效率（PUE）——衡量設施總電力中有多少流向運算設備（而非冷卻、照明等附屬設施）的標準行業指標，1.0為完美效率——目前為1.14。公司表示，這一數字相較於企業自建的地端資料中心，能源消耗約低40至45%。Wood表示，AWS將持續推動容量擴張，同時搭配低碳能源採購與系統優化。

  ## 產業意義

  若AWS所描述的規模能夠持續維持，從30個月壓縮至12個月的突破，代表超大規模雲端服務商對需求訊號的反應速度出現了重大轉變——尤其是在AI訓練與推論基礎設施領域，晶片供應與設施就緒與否都曾被列為制約因素。透過提前完成長前置期的採購作業、平行推進建設與製造、並將模組機房視為可獨立交付的單元，AWS正將供應鏈與軟體開發實踐應用於一個歷來以多年為建設週期的傳統領域。公司表示，模組化方案的設計目標是持續縮小單元規模，並以將12個月的時間再減半為最終目標。
date: "2026-12-05"
source_published: "2026-12-04T04:18:09.000Z"
category: "mep"
secondary_categories: ["software-ops", "market"]
region: []
vendor: ["AWS"]
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead AWS蓋機房像寫軟體 資料中心建置期縮至12個月 (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://www.ctee.com.tw/news/20261204700838-430704"
    title: "AWS蓋機房像寫軟體 資料中心建置期縮至12個月"
    trust: 3
    type: primary
    published_at: "2026-12-04T04:18:09.000Z"
  - url: "https://www.datacenterdynamics.com/en/news/aws-reduces-data-center-development-timeline-to-12-months/"
    title: "AWS reduces data center development timeline to 12 months"
    trust: 3
    type: corroborating
    published_at: "2026-12-04T17:20:36.000Z"
---
