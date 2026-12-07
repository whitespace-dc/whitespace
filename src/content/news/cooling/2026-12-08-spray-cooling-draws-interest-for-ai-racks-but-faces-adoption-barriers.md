---
title_en: "Spray Cooling Draws Interest for AI Racks but Faces Adoption Barriers"
title_zh: "噴霧冷卻技術引發AI機架關注，但普及之路仍障礙重重"
summary_en: "Spray-based server-level cooling, which delivers non-conductive liquid directly to CPUs and GPUs, is commercially available and drawing attention for high-density AI infrastructure, but skills gaps, uneven economics, and deeply embedded air-cooling architectures are slowing broader adoption."
summary_zh: "直接將非導電液體噴灑至CPU與GPU的伺服器級噴霧冷卻技術，目前已有商業化產品上市，並在高密度AI基礎設施領域獲得愈來愈多目光；然而技術人才短缺、經濟效益評估困難，以及根深蒂固的氣冷架構，正大幅拖慢其普及腳步。"
body_en: |
  Spray-based server-level cooling — a technology that sprays non-conductive liquid directly onto the hottest server components — is commercially available and gaining attention as a targeted option for the dense, GPU-heavy racks that AI workloads require, though it remains far from mainstream adoption across the data center industry, according to an analysis published by Data Center Knowledge.

  The technology works by directing coolant at the components generating the most heat, primarily CPUs and GPUs, rather than cooling an entire room, row, or rack. In a single-phase design, the liquid absorbs heat and drains into a collection basin for recirculation. In a two-phase design, the liquid vaporizes on contact with hot components and is then condensed and recovered. Both approaches operate as closed systems, recovering rather than continuously consuming the coolant.

  ## How spray cooling compares with competing liquid-cooling methods

  Spray-based cooling occupies a position between immersion cooling, direct-to-chip liquid cooling, and conventional evaporative cooling — each of which carries its own infrastructure trade-offs.

  In immersion cooling, entire servers are submerged in a dielectric fluid; spray systems avoid full submersion, targeting coolant only at the components that need it. That difference reduces the volume of cooling fluid required and allows servers to retain a more conventional form factor, which the analysis says can make hardware more accessible for maintenance.

  Direct-to-chip liquid cooling pursues a similar goal — removing heat from the hottest components — but relies on cold plates and dedicated piping loops attached to each chip. Spray systems reach the same target without that hardware architecture, which the analysis says can alter the deployment and maintenance profile, though it does not describe spray cooling as simple.

  The contrast with conventional evaporative cooling is the sharpest. Evaporative systems remain widely deployed because they are proven, familiar to operations teams, and cost-effective at facility scale, the analysis notes. However, they depend heavily on water in many environments, contributing to high water consumption. Spray-based cooling uses non-water coolants and is built around fluid recovery, reducing that ongoing consumption.

  ## Why the technology has not achieved mainstream deployment

  Despite commercial availability, spray-based cooling has not displaced established methods. The analysis identifies four main constraints.

  First, air-based and evaporative architectures are deeply embedded in existing facility designs, operational procedures, and workforce expertise. Operators running systems that meet performance requirements at acceptable cost face limited immediate pressure to switch.

  Second, the economics are difficult to evaluate. Public pricing for spray-based systems is limited, making direct capital expenditure comparisons hard to construct. Even where spray cooling can improve thermal efficiency or reduce fluid use, it still requires changes to infrastructure, operating procedures, and risk tolerance — costs that compete for capital against power, networking, and AI hardware buildouts.

  Third, the skills required to design, deploy, and maintain spray-based systems are not widely held. Data center facilities teams have spent decades optimizing around traditional mechanical cooling. Component-level liquid delivery introduces engineering, servicing, and reliability questions that require preparation the industry has not yet broadly developed.

  Fourth, the business case is uneven across markets. Water use has become a more visible issue for data center operators, but regulatory pressure, local resource constraints, and customer expectations vary significantly by geography, meaning the urgency to adopt spray-based cooling differs substantially depending on where a facility operates.

  ## AI infrastructure as the most plausible entry point

  The analysis identifies high-density AI infrastructure as the environment where spray cooling has the strongest near-term case. GPU-heavy servers and tightly packed racks generate localized heat loads that traditional cooling systems manage less efficiently. A server-level method that targets the hottest components directly offers the clearest value in those conditions.

  Hybrid deployment models represent the most realistic path to initial traction, according to the analysis. Under that approach, a facility would continue using conventional cooling across most of its footprint while applying spray-based systems only in the racks or clusters where thermal density is highest. That model allows operators to address the most difficult cooling problems without committing to a full-facility redesign.

  Suppliers are already bringing spray-based systems to market for rack-level deployment and, in some cases, retrofit scenarios, the analysis notes, though the technology is not on track to replace mainstream cooling across the industry in the near term.
body_zh: |
  ## 噴霧冷卻技術引發AI機架關注，但普及之路仍障礙重重

  根據《Data Center Knowledge》發布的一份分析報告，伺服器級噴霧冷卻技術——一種將非導電液體直接噴灑在伺服器最熱元件上的散熱方案——目前已有商業化產品，並在AI工作負載所需的高密度、GPU密集型機架領域中持續吸引業界關注；儘管如此，這項技術距離在資料中心產業中真正普及，仍有相當長的路要走。

  該技術的運作原理是將冷卻液定向噴灑在產生最多熱量的元件——主要是CPU與GPU——而非對整個機房、機列或機架進行冷卻。在單相設計中，液體吸收熱量後流入集液槽循環再利用；在兩相設計中，液體與高溫元件接觸後蒸發氣化，再經冷凝回收。兩種方式均採封閉系統運作，以回收取代持續補充冷卻液。

  ## 噴霧冷卻與其他液冷方案的比較

  噴霧冷卻在技術定位上介於浸沒式冷卻、直接液冷（Direct-to-Chip）與傳統蒸發冷卻之間，各類方案在基礎設施取捨上各有不同。

  浸沒式冷卻將整台伺服器浸入介電液體中；噴霧系統則避免完全浸沒，僅將冷卻液定向噴灑在有需要的元件上。這項差異能減少所需冷卻液的總量，並讓伺服器維持較為傳統的外型規格。報告指出，此一設計可讓硬體維護作業更為便利。

  直接液冷方案追求相似目標——移除最熱元件的熱量——但依賴冷板與連接各晶片的專用管路迴路。噴霧系統無需上述硬體架構即可達到相同目的，報告認為這將改變部署與維護的型態，但同時也強調噴霧冷卻並非簡單易行的方案。

  與傳統蒸發冷卻的對比則最為鮮明。報告指出，蒸發式冷卻系統之所以廣泛應用，在於其技術成熟、運維團隊熟悉，且在設施規模下具備成本效益。然而，此類系統在許多環境中大量依賴水資源，導致耗水量偏高。噴霧冷卻採用非水冷卻液，並以液體回收為設計核心，從而降低了持續性的用水消耗。

  ## 噴霧冷卻尚未普及的原因

  儘管商業產品已然存在，噴霧冷卻仍未能取代現有主流方案。報告點出四項主要制約因素。

  首先，氣冷與蒸發冷卻架構已深植於現有設施設計、作業流程與人員技能之中。對於那些以可接受成本達到效能需求的業者而言，立即轉換的動力相當有限。

  其次，經濟效益難以評估。噴霧冷卻系統的公開定價資訊稀少，使直接比較資本支出相當困難。即便噴霧冷卻能提升熱效率或減少液體使用量，仍需在基礎設施、作業程序與風險承受度上進行相應調整——這些成本與電力、網路及AI硬體建設的資本支出相互競爭。

  第三，設計、部署與維護噴霧冷卻系統所需的技術能力並不普及。資料中心設施團隊數十年來一直圍繞著傳統機械冷卻進行優化。元件級液體傳輸引入了工程、維修與可靠性等方面的問題，而整個產業目前尚未具備足夠廣泛的應對準備。

  第四，商業案例在不同市場間存在明顯落差。用水問題對資料中心業者的能見度雖已日益提升，但各地的法規壓力、在地資源限制與客戶期望差異顯著，導致採用噴霧冷卻的迫切程度因設施所在地而有相當大的不同。

  ## AI基礎設施：最具潛力的切入點

  報告點出，高密度AI基礎設施是噴霧冷卻短期內最具說服力的應用場景。GPU密集型伺服器與緊密堆疊的機架會產生局部集中的高熱負載，傳統冷卻系統處理這類熱量的效率相對較低。在此條件下，針對最熱元件直接散熱的伺服器級方案，所能創造的價值最為明確。

  報告認為，混合部署模式是取得初期市場立足點的最可行路徑。在此模式下，設施的大部分區域繼續沿用傳統冷卻方案，僅在熱密度最高的機架或叢集中導入噴霧冷卻系統。這樣的模式讓業者得以解決最棘手的散熱問題，同時無需承諾進行全設施的改造工程。

  報告也指出，供應商已陸續推出針對機架級部署的噴霧冷卻系統，部分方案甚至適用於改造既有設施的情境；不過，就近期而言，這項技術尚不具備全面取代主流冷卻方案的態勢。
date: "2026-12-08"
source_published: "2026-12-07T10:00:00.000Z"
category: "cooling"
secondary_categories: ["compute"]
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: Can Spray Cooling Scale for AI Data Center Workloads? (trust 3/5)."
sources:
  - url: "https://www.datacenterknowledge.com/cooling/can-spray-cooling-scale-for-ai-data-center-workloads-"
    title: "Can Spray Cooling Scale for AI Data Center Workloads?"
    trust: 3
    type: primary
    published_at: "2026-12-07T10:00:00.000Z"
---
