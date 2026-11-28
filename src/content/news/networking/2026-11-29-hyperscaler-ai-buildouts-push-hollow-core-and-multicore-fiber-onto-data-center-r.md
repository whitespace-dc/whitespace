---
title_en: "Hyperscaler AI buildouts push hollow-core and multicore fiber onto data center roadmaps"
title_zh: "超大規模業者AI建設將空芯光纖與多芯光纖推上資料中心路線圖"
summary_en: "Multicore fiber and hollow-core fiber, two optical technologies until recently confined to research settings, are appearing on hyperscaler infrastructure roadmaps as AI data center campus buildouts expose the physical limits of conventional cabling. Standards gaps, unready test equipment, and an undertrained installer workforce are the chief obstacles to broad deployment."
summary_zh: "多芯光纖與空芯光纖這兩項過去僅限於研究環境的光學技術，正隨著AI資料中心園區大規模建設、現有佈線系統的物理極限逐漸浮現，而陸續出現在超大規模業者的基礎建設路線圖上。標準規範尚未完備、測試設備不到位，以及安裝人力培訓不足，是全面部署前亟待克服的三大障礙。"
body_en: |
  Multicore fiber (MCF) and hollow-core fiber (HCF), two optical technologies until recently limited to research environments, are appearing on hyperscaler infrastructure roadmaps as AI data center campus buildouts expose the physical limits of conventional cabling systems, according to discussions with hyperscalers, network planners, and installation teams across global regions.

  The shift has become visible against the backdrop of the largest AI infrastructure projects on record. A leading hyperscaler's announced plans for a 2-gigawatt AI data center campus in the United States — described as among the largest ever planned — focused industry attention on compute: hundreds of thousands of GPUs and billions in capital expenditure. The physical networking layer required to support such a campus received comparatively little scrutiny, though it presents equally consequential constraints.

  ## AI demand is exhausting existing fiber infrastructure

  AI training requires thousands of graphics processing units to communicate simultaneously, both within individual clusters and across adjacent data halls, at near-zero latency. That imposes fiber counts previously considered extraordinary. High-count cables carrying 3,456 or 6,912 individual fiber strands are now common procurement targets. The limiting factor is physical: the ducts, trays, conduits, and raceways that route cabling through and between buildings are fixed assets. Pulling denser or more numerous cables through them runs into hard limits on cross-sectional area.

  McKinsey projects approximately 70% of total data center capacity demand by 2030 will be for AI-ready workloads, with that segment growing at roughly 33% annually. The fiber infrastructure required to serve that volume cannot be supplied simply by installing more of the same cable type.

  Latency presents a separate constraint. Light travels through solid silica glass — the core material in conventional fiber — at approximately 124,000 miles per second, about two-thirds of its speed in a vacuum. At AI campus scale, where buildings may be miles apart and training clusters require sub-microsecond synchronization, that propagation speed becomes a performance variable. Tail latency, the slowest transactions within a distribution of network calls, can reduce overall cluster efficiency.

  ## Hollow-core fiber targets the latency constraint

  HCF departs from conventional fiber design by guiding light through an air core rather than solid glass. Light travels approximately 30% faster through air than through silica, reducing propagation delay by approximately 2.53 microseconds per mile of cable.

  Microsoft Research has published work, cited in the analysis, suggesting latency reductions of that magnitude can improve large-language-model training throughput by several percentage points at the scale of a large cluster. For training runs costing tens of millions of dollars, that gain is financially material.

  ## Multicore fiber targets the density constraint

  Where HCF addresses propagation speed, MCF addresses cable density. A conventional fiber strand carries a single light-guiding core. MCF embeds multiple cores — four, seven, or more — within a single strand at the same outer diameter as a conventional fiber, multiplying data throughput without increasing cable size.

  For AI clusters requiring interconnect speeds of 1.6 terabits per second and 3.2 terabits per second, MCF is described in the analysis as a likely standard backbone technology.

  ## Four gaps between current capability and field deployment

  Both technologies are technically viable. Industry observers identify four ecosystem shortfalls separating laboratory performance from commodity deployment.

  Standards remain incomplete. Unified ITU-T (International Telecommunication Union Telecommunication Standardization Sector) and TIA (Telecommunications Industry Association) specifications defining core geometries, crosstalk thresholds, and optical testing parameters for MCF and HCF have not yet been established.

  Splicing and testing tools require redesign. Mass fusion splicers, the equipment used to join fiber cable ends in the field, are engineered for single-core fiber and must be adapted for MCF. OTDR (optical time-domain reflectometer) test equipment, which measures signal loss along a fiber run, would need to validate all cores simultaneously rather than one at a time to remain practical at scale.

  Connectorization technology must mature. Fan-out assemblies and high-density connectors, including advanced MPO (multi-fiber push-on) formats, must reach plug-and-play reliability without introducing insertion loss that would offset the performance gains from the fiber itself.

  Hybrid architectures will add operational complexity. No campus will transition entirely to new fiber types. Near-term deployment models described in the analysis use HCF on specific latency-critical synchronization loops, MCF on high-density distribution backbones, and existing single-mode fiber on legacy connections, requiring field teams to manage three distinct fiber types simultaneously.

  ## Industry implications

  Hyperscalers, planners, and installation teams are making fiber procurement and design decisions now for infrastructure intended to serve AI workloads through the next decade. The analysis frames MCF and HCF not as speculative alternatives but as the expected basis of next-generation data center fabric, contingent on ecosystem readiness.

  The work required to close that gap falls primarily to standards bodies to publish unified specifications, to equipment manufacturers to adapt field splicing and testing tools, and to installer workforces to build competency with both fiber types before large-scale deployment orders arrive.
body_zh: |
  多芯光纖（MCF）與空芯光纖（HCF），這兩項過去主要局限於研究環境的光學技術，正隨著AI資料中心園區建設規模不斷擴大、傳統佈線系統的物理極限日益凸顯，而逐步進入超大規模業者的基礎建設路線圖。這是根據全球各地超大規模業者、網路規劃人員與安裝團隊的討論所呈現的趨勢。

  此一轉變，正是在史上最大規模AI基礎建設專案的背景下逐漸清晰。某知名超大規模業者宣布在美國建設一座2吉瓦AI資料中心園區——被形容為有史以來規劃中規模最大的園區之一——業界的目光大多集中在運算層面：數十萬顆GPU與數十億美元的資本支出。然而，支撐這座園區所需的實體網路層受到的關注相對較少，儘管它同樣面臨舉足輕重的限制。

  ## AI需求正在耗盡現有光纖基礎建設

  AI訓練需要數千顆繪圖處理器在群集內部及相鄰資料廳之間同時進行通訊，且延遲必須趨近於零。這對光纖數量提出了過去被視為異乎尋常的要求。搭載3,456或6,912根單芯光纖的高密度纜線，如今已是常見的採購規格。限制因素在於物理條件：引導纜線穿越建築內部及建築之間的管道、托盤、導管與線槽，都是固定資產。若要在其中穿入更密實或更多條的纜線，就會碰到截面積的硬性上限。

  麥肯錫預測，到2030年，資料中心總容量需求中約70%將來自AI就緒型工作負載，且該市場每年成長約33%。要供應這一規模所需的光纖基礎建設，絕非單純增加現有同款纜線的數量就能解決。

  延遲是另一項獨立的限制。光在傳統光纖的核心材料——固態矽玻璃——中的傳播速度約為每秒124,000英里，大約是在真空中光速的三分之二。在AI園區的規模下，建築物之間可能相距數英里，訓練群集需要次微秒級的同步精度，光的傳播速度因此成為影響效能的一項變數。尾部延遲——即網路呼叫分布中最慢的那批交易——可能拖累整體群集的運算效率。

  ## 空芯光纖針對延遲限制提出解方

  空芯光纖在設計上有別於傳統光纖，它以空氣纖芯取代固態玻璃來引導光傳播。光在空氣中的傳播速度比在矽玻璃中快約30%，每英里纜線的傳播延遲因此可縮短約2.53微秒。

  根據分析中引用的微軟研究院研究成果，在大型群集規模下，這樣的延遲縮減幅度，可將大型語言模型的訓練吞吐量提升數個百分點。對於動輒耗資數千萬美元的訓練任務而言，這樣的效益在財務上具有實質意義。

  ## 多芯光纖針對密度限制提出解方

  空芯光纖解決的是傳播速度問題，多芯光纖解決的則是纜線密度問題。傳統光纖的每根纖絲只含有單一導光纖芯；多芯光纖則在外徑與傳統光纖相同的單根纖絲中，嵌入四芯、七芯乃至更多纖芯，在不增加纜線尺寸的前提下，使資料傳輸量成倍提升。

  對於需要每秒1.6兆位元及每秒3.2兆位元互連速度的AI群集而言，多芯光纖在分析中被定位為可能成為標準的骨幹技術。

  ## 從現有能力到現場部署之間的四大落差

  兩項技術在技術上已具備可行性。業界觀察人士指出，實驗室表現與商用部署之間仍存在四項生態系缺口。

  **標準尚未完備。** ITU-T（國際電信聯盟電信標準化部門）與TIA（電信工業協會）針對多芯光纖與空芯光纖，定義纖芯幾何規格、串擾門檻值及光學測試參數的統一規範，目前尚未建立。

  **熔接與測試工具有待重新設計。** 現場用於接合光纖纜線端部的大規模熔接機，係針對單芯光纖設計，必須加以改造才能適用於多芯光纖。量測光纖線路訊號損耗的光時域反射儀（OTDR）測試設備，若要在大規模部署下維持實用性，也需具備同時驗證所有纖芯的能力，而非逐芯測試。

  **連接器技術有待成熟。** 分束組件與高密度連接器——包括進階MPO（多芯推拉式光纖連接器）規格——必須達到隨插即用的可靠性，同時不引入插入損耗，以免抵消光纖本身帶來的效能提升。

  **混合架構將增加運維複雜度。** 沒有任何一座園區會全面轉換為新型光纖。分析中描述的近期部署模型，是在特定對延遲敏感的同步迴路使用空芯光纖、在高密度配線骨幹使用多芯光纖、在既有連接上保留傳統單模光纖，現場團隊因此需要同時管理三種不同類型的光纖。

  ## 產業影響

  超大規模業者、規劃人員與安裝團隊，正在為預計服務AI工作負載長達十年的基礎建設，做出光纖採購與設計決策。分析認為，多芯光纖與空芯光纖並非投機性的替代方案，而是下一代資料中心網路架構的預期基礎，前提是整個生態系能夠達到就緒狀態。

  彌補這一落差所需的工作，主要落在三個層面：標準機構需發布統一規範、設備製造商需調整現場熔接與測試工具，以及安裝人力需在大規模部署訂單到來之前，建立起對兩種光纖類型的操作能力。
date: "2026-11-29"
source_published: "2026-11-27T22:34:00.000Z"
category: "networking"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead Where multicore and hollow-core fiber fit in AI data center networks (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenter.news/story/where-multicore-and-hollow-core-fiber-fit-in-ai-data-center-networks"
    title: "Where multicore and hollow-core fiber fit in AI data center networks"
    trust: 3
    type: primary
    published_at: "2026-11-27T22:34:00.000Z"
  - url: "https://datacenternews.asia/story/where-multicore-and-hollow-core-fiber-fit-in-ai-data-center-networks"
    title: "Where multicore and hollow-core fiber fit in AI data center networks"
    trust: 3
    type: corroborating
    published_at: "2026-11-27T22:34:00.000Z"
---
