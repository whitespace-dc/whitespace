---
title_en: "Fluidstack, Siemens, and NVIDIA announce architectures to compress AI data center build times"
title_zh: "Fluidstack 與 Siemens、輝達推出新架構，AI 資料中心建設工期有望壓縮至六個月"
summary_en: "Fluidstack unveiled a standardized data center architecture targeting six-month construction schedules for facilities up to 400 MW, while Siemens, NVIDIA, and STULZ jointly announced a 100 MW reference architecture integrating computing, power, and cooling systems into a single validated design — both moves aimed at removing construction bottlenecks limiting AI infrastructure expansion."
summary_zh: "Fluidstack 於 11 月 24 日推出可在六個月內完工的 Blackbird 標準化資料中心架構，支援最高 400 MW 設施；Siemens、輝達與 STULZ 則於 12 月 1 日聯合發布 100 MW 參考架構，將運算、電力、冷卻與安全系統整合為單一驗證設計。兩大方案均旨在透過將更多協調作業前移至工廠端，突破當前制約 AI 基礎設施擴張的建設瓶頸。"
body_en: |
  Fluidstack on November 24 introduced Blackbird, a standardized data center architecture targeting construction completion within six months of groundbreaking — roughly one-quarter the 18 to 24 months the company identifies as conventional — while Siemens, NVIDIA, and STULZ on December 1 announced a 100-megawatt (MW) reference architecture integrating computing, power, cooling, and safety systems into a single validated design.

  The two announcements reflect a broader effort to address the construction bottleneck constraining AI infrastructure expansion by moving more assembly and systems coordination out of construction sites and into factories.

  ## Fluidstack's Blackbird: factory-built data halls at scale

  Blackbird is designed to scale from individual compute zones of approximately 10 MW to facilities supporting 400 MW of IT infrastructure. Fluidstack is manufacturing the infrastructure at its Glendale, Arizona, facility, which occupies more than 1.1 million square feet across two buildings. The company says it converted those existing industrial buildings into an operating manufacturing facility in six months and anticipates approximately 1,250 permanent manufacturing and skilled trades positions as operations expand.

  The architecture centers on factory-produced structural assemblies that incorporate power distribution, cooling piping, network pathways, and hot aisle containment, positioned above the computing racks. Optional prefabricated electrical skids integrate medium-voltage switchgear, transformers, and low-voltage distribution. By combining multiple systems into fewer factory-built units, the approach reduces the number of individual components that must be installed and connected at the construction site, Fluidstack said.

  Individual compute zones support 10.3 MW of IT capacity at 415 volts or 10.5 MW at 480 volts, using a 4-makes-3 electrical redundancy configuration. In a 4-makes-3 arrangement, four power paths are available but only three are required to carry full load, leaving one path available for maintenance or failure. The architecture carries an availability target of 99.9%.

  Fluidstack recommends omitting conventional uninterruptible power supplies (UPS), which protect equipment from outages and power fluctuations, and coolant distribution units (CDUs) from the base compute-row configuration, treating both as options rather than defaults. That approach enables faster deployment but shifts resilience responsibility toward software and workload design rather than dedicated hardware.

  The design reflects a workload-specific approach to infrastructure engineering in which deployment speed, electrical resilience, and equipment requirements can be balanced against the needs of the computing environment, according to the company. Rather than prescribing uniform infrastructure redundancy, Blackbird allows customers to configure aspects of the architecture according to workload requirements, software-level resilience, and the economic consequences of service interruptions.

  ## What the construction timeline does and does not include

  The division of construction responsibilities is material to evaluating the six-month target. Fluidstack supplies the modular data hall infrastructure; the customer is responsible for the site, concrete slab, utility service, cooling plant, and computing racks. Factory testing of compute modules can reduce field work after delivery but does not eliminate site-wide integrated systems testing or final facility commissioning.

  Fluidstack's manufacturing operation and physical mockups indicate the design has advanced beyond a concept. No completed 400 MW installation demonstrating the announced six-month schedule has been publicly identified.

  Earlier work supports the broader premise that factory integration can materially reduce field labor. A prior installation study by Schneider Electric and Compass Datacenters compared approximately 75.5 hours of conventional onsite installation with 15 hours for a prefabricated 1.2 MW IT pod. That comparison covered estimated conventional installation activities and excluded final utility connections and commissioning. The study illustrates potential reductions in selected construction activities, not necessarily in total project delivery time.

  ## Siemens, NVIDIA, and STULZ: standardizing the 100 MW AI data center

  The December 1 announcement from Siemens, NVIDIA, and STULZ takes a different approach. Rather than manufacturing physical structures, it establishes a standardized engineering blueprint intended to reduce the amount of systems coordination required on each project.

  The 100 MW reference architecture integrates computing hardware, electrical distribution, air and liquid cooling, building automation, and facility safety systems. It is designed for markets operating under International Electrotechnical Commission (IEC) standards, the framework used by most countries outside North America, and supports NVIDIA's GB300 NVL72 computing systems. The design is also intended to accommodate NVIDIA's Vera Rubin NVL72 infrastructure.

  The electrical architecture uses four independent, factory-tested modular power units supplying repeatable computing pods. Siemens says the design meets the redundancy requirements of EN 50600 Availability Class 3, a European standard specifying concurrent maintainability, meaning maintenance or component replacement can be performed without interrupting operations. Siemens projects that prefabrication could reduce deployment time for the power infrastructure by as much as 50%, a figure that applies to the electrical systems component rather than the overall construction schedule.

  ## Coordinating infrastructure and computing systems

  A distinctive feature of the Siemens-NVIDIA-STULZ architecture is the integration of operational technology, the monitoring and control systems that manage physical infrastructure, with the computing environment. Siemens' data center management, electrical monitoring, and industrial automation systems are designed to interact with NVIDIA DSX Exchange, a platform for coordinating infrastructure monitoring and response across electrical, cooling, and safety systems.

  That coordination addresses a specific challenge in AI computing environments, where changes in workload activity can alter electrical loading and heat generation across a facility in ways that require coordinated response from systems that have traditionally been designed, procured, and operated with considerable independence from each other.

  The announcement builds on NVIDIA's DSX POD architecture and related industry initiatives to make AI infrastructure more repeatable across sites. The stated objective is to resolve more of the interfaces between computing and facility systems before construction begins, reducing project-specific engineering work.

  NVIDIA has validated the integrated reference design, Siemens said. That validation is distinct from independent certification or operational testing of a completed 100 MW facility.

  ## What the announcements signal for data center construction

  The Fluidstack and Siemens-NVIDIA-STULZ announcements represent two distinct responses to the same constraint: AI infrastructure development is increasingly dependent on the ability to convert land, electrical capacity, and customer commitments into operational computing resources quickly. Fluidstack is industrializing physical assembly; the Siemens-NVIDIA-STULZ effort standardizes systems integration. Both approaches seek to shift coordination and testing upstream in the development process, reducing the work that must be completed at the construction site.

  The availability targets and optional redundancy configurations in both announcements also reflect growing acceptance that AI computing environments operate under different reliability requirements than traditional enterprise data centers, and that software-level resilience can substitute for some hardware redundancy depending on the application.

  Siemens has indicated the 100 MW reference architecture is designed to accommodate NVIDIA's forthcoming Vera Rubin NVL72 computing platform.
body_zh: |
  Fluidstack 於 11 月 24 日推出 Blackbird，這是一套標準化資料中心架構，目標是從動工起算六個月內完工，大約是該公司所認定傳統工期（18 至 24 個月）的四分之一；Siemens、輝達與 STULZ 則於 12 月 1 日發布一款 100 百萬瓦（MW）參考架構，將運算、電力、冷卻與安全系統整合為單一經過驗證的設計。

  兩項公告反映出業界正努力應對制約 AI 基礎設施擴張的建設瓶頸，做法是將更多組裝與系統協調作業從施工現場移至工廠端。

  ## Fluidstack 的 Blackbird：工廠製造、大規模部署的資料機房

  Blackbird 設計可從約 10 MW 的單一運算區擴展至支援 400 MW IT 基礎設施的大型設施。Fluidstack 在其位於亞利桑那州格倫代爾（Glendale, Arizona）的廠區進行生產，該廠區橫跨兩棟建築，總面積逾 110 萬平方英尺。公司表示，他們在六個月內將既有工業建築改建為正式運作的製造設施，並預計隨著業務擴展，將新增約 1,250 個永久性製造及技術職位。

  此架構以工廠生產的結構組件為核心，這些組件整合了電力配送、冷卻管路、網路通道及熱通道圍封，配置於運算機架上方。可選配的預製電氣撬裝模組可整合中壓開關設備、變壓器及低壓配電系統。Fluidstack 表示，透過將多個系統整合為較少的工廠製造單元，此方案可減少施工現場需要安裝與接線的零組件數量。

  單一運算區在 415 伏特下支援 10.3 MW IT 容量，或在 480 伏特下支援 10.5 MW，採用「4 備 3」電力冗餘配置。在此配置中，共有四條電力路徑可用，但僅需三條即可承載全部負載，另一條可供維護或故障時備用。整體架構的可用性目標為 99.9%。

  Fluidstack 建議在基本運算列配置中省略傳統的不斷電電源系統（UPS）與冷卻液配送單元（CDU），將兩者視為選配項目而非預設標配。此做法雖可加快部署速度，但韌性責任將轉移至軟體與工作負載設計，而非仰賴專用硬體。

  該公司指出，此設計體現了針對特定工作負載的基礎設施工程理念，可在部署速度、電力韌性與設備需求之間，依運算環境需求靈活取捨。Blackbird 並非要求統一的基礎設施冗餘配置，而是允許客戶根據工作負載需求、軟體層面的韌性，以及服務中斷所帶來的經濟代價，自行設定架構的相關要素。

  ## 建設時程所涵蓋與未涵蓋的範圍

  在評估六個月完工目標時，建設責任的分工至關重要。Fluidstack 負責提供模組化資料機房基礎設施；客戶則須自行負責場地、混凝土地基、公用電力接入、冷卻廠房及運算機架。運算模組的工廠測試雖可減少交付後的現場作業，但無法取代整個設施的系統整合測試或最終的設施調試。

  Fluidstack 的製造運作與實體模型顯示，該設計已超越概念階段。目前尚無任何已完工的 400 MW 設施，公開驗證所宣稱的六個月工期。

  早期研究支持一個更廣泛的前提：工廠整合確實可大幅減少現場人力。Schneider Electric 與 Compass Datacenters 的一項安裝研究，比較了傳統現場安裝約 75.5 小時與 1.2 MW IT 預製機房約 15 小時的作業時間。該比較涵蓋傳統安裝作業的估算數據，不包括最終公用設施接入及調試作業。這項研究說明了特定建設作業可能縮減的潛力，但不必然代表整體專案交付時間的壓縮。

  ## Siemens、輝達與 STULZ：標準化 100 MW AI 資料中心

  Siemens、輝達與 STULZ 於 12 月 1 日的公告採取了截然不同的做法。此方案並非製造實體結構，而是建立一套標準化工程藍圖，旨在減少每個專案所需的系統協調作業量。

  這套 100 MW 參考架構整合了運算硬體、電力配送、氣冷與液冷系統、樓宇自動化及設施安全系統。它針對採用國際電工委員會（IEC）標準的市場而設計，適用於北美以外大多數國家所採行的規範架構，並支援輝達 GB300 NVL72 運算系統。此設計亦預計將相容輝達即將推出的 Vera Rubin NVL72 基礎設施。

  電力架構採用四個獨立、經工廠測試的模組化電源單元，為可重複部署的運算機房供電。Siemens 表示，此設計符合 EN 50600 可用性等級 3 的冗餘要求——此為歐洲有關同步可維護性的標準，意即維護或零組件更換可在不中斷運營的情況下進行。Siemens 預計，預製化可將電力基礎設施的部署時間縮短最多 50%，此數據適用於電氣系統元件，而非整體建設工期。

  ## 整合基礎設施與運算系統

  Siemens-輝達-STULZ 架構的一大特色，在於將「營運技術」（即管理實體基礎設施的監控與控制系統）與運算環境整合在一起。Siemens 的資料中心管理、電力監控及工業自動化系統，設計為可與輝達 DSX Exchange 互動——後者是一個協調電力、冷卻與安全系統基礎設施監控與響應的平台。

  這種協調機制解決了 AI 運算環境中的一項特定挑戰：工作負載活動的變化可能以需要協調因應的方式，改變整個設施的電力負載與熱量產生，而這些系統在傳統上是相互獨立地設計、採購與運作的。

  此公告以輝達 DSX POD 架構及相關業界倡議為基礎，旨在讓 AI 基礎設施在不同站點之間更具可重複性。其明確目標是在開工前解決更多運算與設施系統之間的介面問題，從而減少專案特有的工程設計作業量。

  Siemens 表示，輝達已對整合參考設計進行了驗證。此驗證有別於已完工之 100 MW 設施的獨立認證或實際運行測試。

  ## 兩項公告對資料中心建設的意義

  Fluidstack 與 Siemens-輝達-STULZ 的公告代表了針對同一制約因素的兩種不同回應：AI 基礎設施的發展日益仰賴能否迅速將土地、電力容量與客戶承諾轉化為正式運作的運算資源。Fluidstack 走的是實體組裝工業化路線；Siemens-輝達-STULZ 的做法則是將系統整合標準化。兩種方案都致力於將協調與測試作業前移至開發流程的上游，以減少必須在施工現場完成的工作量。

  兩項公告中的可用性目標與選配冗餘配置，也反映出業界日益接受一個觀念：AI 運算環境的可靠性需求與傳統企業資料中心不同，根據應用情境，軟體層面的韌性可在一定程度上取代硬體冗餘。

  Siemens 已表示，這套 100 MW 參考架構在設計上可相容輝達即將推出的 Vera Rubin NVL72 運算平台。
date: "2026-12-04"
source_published: "2026-12-03T15:06:28.950Z"
category: "mep"
secondary_categories: ["cooling"]
region: []
vendor: ["Nvidia", "Schneider Electric", "Siemens", "Stulz"]
trust:
  score: 3
  reasoning: "Single source: Beyond Modular: Reengineering the Physical Architecture of AI Infrastructure (trust 3/5)."
sources:
  - url: "https://www.datacenterfrontier.com/design/article/55422773/beyond-modular-reengineering-the-physical-architecture-of-ai-infrastructure"
    title: "Beyond Modular: Reengineering the Physical Architecture of AI Infrastructure"
    trust: 3
    type: primary
    published_at: "2026-12-03T15:06:28.950Z"
---
