---
title_en: "Semtech outlines when data centres should use LRO versus full LPO optical links"
title_zh: "Semtech 解析資料中心何時該選 LRO、何時該選完整 LPO 光纖連結"
summary_en: "Semtech has laid out a framework for data centre operators choosing between linear receive optics and full linear pluggable optics, arguing the decision turns on how much tuning complexity a team can manage and how quickly it needs to deploy. The chipmaker says the market is shifting away from fully retimed DSP links as power, cost, and latency pressures intensify at higher lane speeds."
summary_zh: "Semtech 為資料中心業者提出選擇線性接收光學（LRO）或完整線性可插拔光學（LPO）的決策框架，強調關鍵在於團隊能承受的調校複雜度與部署速度需求。該晶片廠商指出，隨著更高通道速率帶來的功耗、成本與延遲壓力加劇，市場正逐步遠離全重新定時 DSP 連結架構。"
body_en: |
  Semtech has told data centre operators that choosing between linear receive optics (LRO) and full linear pluggable optics (LPO) comes down to deployment readiness and power priorities, not fundamental technology differences, as the industry moves away from fully retimed digital signal processor (DSP) links.

  The chipmaker framed LRO and LPO as two points on the same continuum of linear optical networking. LRO retains a retimer on the transmit side while applying a linear approach on the receive side. Full LPO removes the DSP from both sides of the link entirely. The distinction matters because eliminating the DSP from both sides cuts power consumption further but demands more rigorous end-to-end system management from the deployment team.

  ## Why operators are moving away from fully retimed links

  Data centres have historically used fully retimed optical links, with DSPs on both transmit and receive sides. Semtech said that model remains viable but becomes increasingly difficult to justify as lane speeds rise, because power draw becomes a more significant infrastructure constraint. The company pointed specifically to 200G-per-lane links — a speed tier now under active evaluation at hyperscale operators — where it said the power gap between fully retimed and linear designs is large enough to affect planning decisions.

  Cost and latency reinforce the case for linear links, according to Semtech. Simpler module designs with fewer components lower system expense at scale. Lower latency can matter for artificial intelligence inference workloads, where processing delays have direct effects on end users.

  ## How the two approaches differ in practice

  The engineering difference between LRO and full LPO is significant in practice. In a DSP-based link, the processor compensates for signal impairments, so the transmit and receive sides can be tuned with relative independence. In a fully linear link, that compensation is gone. Engineers must instead characterise and optimise the host serializer/deserializer (SerDes), the electrical path, the optical module, the fibre, and the receiver as one continuous channel.

  That end-to-end discipline is what makes LRO an attractive intermediate step, Semtech said. By keeping the retimer on the transmit side, LRO delivers some of the power and cost savings of linear networking while preserving a degree of the signal management that teams are already familiar with from fully retimed deployments.

  ## Navigating a crowded acronym landscape

  Semtech acknowledged that the proliferation of terms — LPO, LRO, co-packaged optics (CPO), multi-fibre push-on (MPO), and extra-dense pluggable optics among them — makes the market appear more fragmented than it is. The company said these labels mostly describe variations in form factor, deployment stage, or where a retimer remains in the signal chain, rather than separate underlying technologies.

  For planners, that has a practical implication: work done to characterise linear links, calibrate host SerDes, and qualify modules can transfer across multiple optical formats. That reduces the risk of investing heavily in one branch of the linear optics market only to find that the industry has converged on a different naming convention or packaging standard.

  ## Silicon lineage as a selection criterion

  Semtech used the discussion to raise a less commonly examined factor: whether the silicon inside an optical module was originally designed for linear use or was adapted from a chip built for retimed deployments. The company said that origin affects noise performance, power efficiency, and how readily engineers can close the link budget — the accounting of signal gain and loss across a link that determines whether it will work reliably.

  Semtech said it has designed purely linear devices for more than a decade, citing early 100G LPO links as examples, and has participated in developing standards around those designs. The company argued that module vendors and data centre architects evaluating silicon should ask detailed questions about design heritage, particularly as linear links move from experimental into broad commercial deployment.

  ## A framework for choosing between LRO and LPO

  Semtech described the choice as follows. LRO suits operators making their first move into linear networking, where time to market is a constraint and internal processes for tuning a fully linear link are still being built. Full LPO is the better fit where power savings are the primary goal, teams have the capability to manage end-to-end link characterisation, and deployment volumes are large enough for the economics to improve at scale.

  Migration from LRO to full LPO is becoming a common path, Semtech said, because operational knowledge transfers between the two. The company drew the same connection between LPO and co-packaged optics: the architecture is broadly consistent, with the main difference being that co-packaged designs integrate optics directly with the switch application-specific integrated circuit (ASIC) rather than using pluggable modules. Pluggable optics remain the practical route for current deployments, Semtech said, while co-packaged optics continue moving toward broader commercial availability.

  ## What this means for the industry

  The framework Semtech has outlined signals that the debate in high-speed data centre networking is no longer about whether linear optical links will be adopted, but about how fast operators can develop the design methods required to deploy them at scale. That shift has implications for procurement decisions, engineering team capability requirements, and module vendor selection criteria.

  Semtech said its own role in that process extends beyond supplying components. The company described working with customers to model and simulate links and to verify that those links can be closed with the best performance and lowest power — an approach it contrasted with simply shipping a part and leaving system integration to the buyer.
body_zh: |
  ## Semtech 解析資料中心何時該選 LRO、何時該選完整 LPO 光纖連結

  Semtech 向資料中心業者表示，在線性接收光學（LRO）與完整線性可插拔光學（LPO）之間做選擇，取決於部署準備程度與功耗優先順序，而非根本的技術差異——因為整個產業正在遠離全重新定時數位訊號處理器（DSP）連結架構。

  這家晶片廠商將 LRO 與完整 LPO 定義為線性光學網路連續光譜上的兩個節點。LRO 在傳送端保留重新定時器，同時在接收端採用線性方式；完整 LPO 則將 DSP 從連結的兩端完全移除。這項區別至關重要，因為同時消除兩端的 DSP 可進一步降低功耗，但也要求部署團隊進行更嚴格的端對端系統管理。

  ## 為何業者正遠離全重新定時連結

  資料中心過去慣用全重新定時光學連結，在傳送端與接收端均配置 DSP。Semtech 表示，這種模式仍可行，但隨著通道速率提升，愈來愈難以證明其合理性，因為功耗將成為更顯著的基礎設施限制。該公司特別點名每通道 200G 連結——這是超大規模業者目前正積極評估的速率等級——並指出在此速率下，全重新定時設計與線性設計之間的功耗差距已大到足以影響規劃決策。

  根據 Semtech 的說法，成本與延遲進一步強化了線性連結的優勢。元件較少的簡化模組設計可在大規模部署時降低系統費用；而較低的延遲對人工智慧推論工作負載而言尤為重要，因為處理延遲會直接影響終端使用者的體驗。

  ## 兩種方案在實務上的差異

  LRO 與完整 LPO 在工程層面的差異相當顯著。在 DSP 架構的連結中，處理器負責補償訊號損傷，因此傳送端與接收端可相對獨立地進行調校。在完整線性連結中，這種補償機制不復存在，工程師必須將主機序列化器／解序列化器（SerDes）、電氣路徑、光學模組、光纖與接收器視為一條連續通道，整體進行特性描述與最佳化。

  Semtech 表示，正是這種端對端的嚴謹管理，使 LRO 成為極具吸引力的中間過渡方案。透過在傳送端保留重新定時器，LRO 在提供部分線性網路功耗與成本節省的同時，也保留了一定程度的訊號管理機制，而這正是各團隊在全重新定時部署中早已熟悉的做法。

  ## 在眾多縮寫術語中找到方向

  Semtech 坦承，LPO、LRO、共封裝光學（CPO）、多纖推入式（MPO）及超高密度可插拔光學等術語的大量湧現，讓市場看起來比實際更為分散。該公司表示，這些標籤大多描述的是外形規格、部署階段或重新定時器在訊號鏈中位置的差異，而非各自獨立的底層技術。

  對規劃人員而言，這有一項實際意義：用於描述線性連結特性、校準主機 SerDes 以及驗證模組資格的工作，可在多種光學格式之間共用。這降低了大量投資某一線性光學市場分支、卻發現產業最終匯聚到不同命名慣例或封裝標準的風險。

  ## 以矽晶片血統作為選型標準

  Semtech 藉此討論提出了一個較少被審視的考量因素：光學模組內部的矽晶片，究竟是從一開始就為線性用途設計，還是從原本為重新定時部署所打造的晶片改造而來。該公司表示，這個起源會影響雜訊效能、功耗效率，以及工程師能否順利完成連結預算（link budget）的核算——所謂連結預算，是指評估整條連結上訊號增益與損耗的會計作業，用以判斷連結能否可靠運作。

  Semtech 表示，該公司設計純線性元件已逾十年，並以早期 100G LPO 連結為例，同時參與了圍繞這些設計的標準制定工作。該公司主張，評估矽晶片的模組廠商與資料中心架構師應深入詢問設計血統，尤其是在線性連結從實驗階段邁向大規模商業部署的當下。

  ## LRO 與 LPO 之間的選擇框架

  Semtech 對這項選擇提出如下描述：LRO 適合正在初次踏入線性網路領域的業者，特別是在上市時程受限、內部調校完整線性連結的流程仍在建立中的情況。完整 LPO 則更適合以節省功耗為首要目標、團隊具備管理端對端連結特性描述能力、且部署規模足夠大、能夠在經濟效益上隨規模提升的場景。

  Semtech 表示，從 LRO 遷移到完整 LPO 正逐漸成為常見路徑，因為操作知識可在兩者之間轉移。該公司也在 LPO 與共封裝光學之間建立了相同的連結：兩者架構大體一致，主要差異在於共封裝設計將光學元件直接與交換器專用積體電路（ASIC）整合，而非使用可插拔模組。Semtech 表示，可插拔光學仍是當前部署的實際路線，而共封裝光學則持續朝更廣泛的商業應用邁進。

  ## 對產業的意義

  Semtech 所提出的框架意味著，高速資料中心網路的討論焦點，已不再是線性光學連結是否會被採用，而是業者能以多快的速度培養出大規模部署所需的設計方法。這項轉變對採購決策、工程團隊能力需求以及模組廠商的選型標準均有深遠影響。

  Semtech 表示，自身在這一過程中所扮演的角色不僅限於供應元件。該公司描述了與客戶合作進行連結模擬與模型建構、並驗證這些連結能以最佳效能與最低功耗完成閉路的做法——並以此對比那種只是出貨零件、將系統整合留給買家自行解決的模式。
date: "2026-12-13"
source_published: "2026-12-11T19:02:00.000Z"
category: "networking"
secondary_categories: ["compute"]
region: []
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead Semtech says data centres must choose between LRO & LPO (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenternews.asia/story/semtech-says-data-centres-must-choose-between-lro-lpo"
    title: "Semtech says data centres must choose between LRO & LPO"
    trust: 3
    type: primary
    published_at: "2026-12-11T19:02:00.000Z"
  - url: "https://datacenter.news/story/semtech-says-data-centres-must-choose-between-lro-lpo"
    title: "Semtech says data centres must choose between LRO & LPO"
    trust: 3
    type: corroborating
    published_at: "2026-12-11T19:02:00.000Z"
---
