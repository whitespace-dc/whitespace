---
title_en: "Data Center Leases Are Silent on In-Building Cellular Coverage, Analysis Finds"
title_zh: "分析揭露：資料中心租約對室內行動訊號覆蓋普遍缺乏規範"
summary_en: "Most data center leases specify redundancy for power, cooling, and fiber but leave in-building cellular coverage uncontracted, creating operational and legal gaps that can be closed for $0.20 to $0.70 per square foot annually under a network-as-a-service model."
summary_zh: "多數資料中心租約明訂電力、冷卻與光纖備援規格，卻對室內行動訊號覆蓋條款保持沉默；一份分析報告指出，此一缺口造成營運與法律風險，但在「網路即服務」模式下，每年每平方英尺僅需0.20至0.70美元即可補足。"
body_en: |
  Data center leases routinely mandate 2N power, N+1 cooling, and multiple diverse fiber carriers, but most are silent on in-building cellular coverage — a gap that leaves technicians, security personnel, and first responders without contracted wireless service inside facilities engineered to near-total redundancy everywhere else.

  That is the central finding of an analysis published by Data Center Knowledge, written by an author describing experience negotiating thousands of data center leases, master service agreements, and service-level agreements. The piece argues that the oversight carries both operational risk and legal exposure, and that it can be remedied at a cost that is a fraction of what comparable resilience for power or cooling requires.

  ## Why coverage fails inside data centers

  Site selection criteria work against indoor cellular coverage. Powered land assemblages are typically chosen for low land cost, available electrical capacity, and fiber access — not proximity to cell towers. Building construction compounds the problem: tilt-up concrete walls, metal roofs, steel security cages, and rows of steel server cabinets together can function as a Faraday cage, a structure that blocks electromagnetic signals. Carriers, the analysis notes, have limited incentive to build dense nearby infrastructure to push strong signals into such buildings.

  The technical fix depends on signal conditions outside the building. Where usable signal reaches the roof, an off-air repeater — a bi-directional amplifier connected to a rooftop donor antenna pointed at the nearest tower — can extend that signal indoors at lower cost, though it is limited by the strength of the signal it receives. Where outside signal is weak or absent, an active distributed antenna system, commonly called a DAS or neutral host system, fed by carrier signal sources over fiber can create both coverage and capacity, but requires carrier participation and carries a longer implementation timeline.

  Many jurisdictions also require a separate emergency responder radio coverage system, known as ERRCS, before issuing a certificate of occupancy for new construction. Installing ERRCS alongside a DAS is typically the most economical approach because the two systems can share pathways, riser shafts, and installation labor, the analysis states.

  ## Lease structure determines who owns the problem

  Ownership of in-building wireless infrastructure follows facility type, though the analysis argues the assignment is rarely explicit in deal documents. In a single-tenant build-to-suit or sale-leaseback on triple-net terms — where the tenant controls and pays for building systems — the DAS is generally the tenant's responsibility to design, fund, and maintain. In a multi-tenant colocation or wholesale facility, common building systems are typically treated as the operator's cost, though those costs may be passed through to tenants as operating expenses.

  Cellular coverage, the analysis states, rarely fits cleanly in either model and is often treated as a negotiated add-on. The lease is frequently silent on who installs the system, who owns it, how costs are allocated, who manages carrier relationships, and what happens if the building changes hands, converts from single-tenant to multi-tenant, or reaches lease expiration. Tenants generally want the owner to install, maintain, and operate the system under a service-level agreement. Owners generally want either cost recovery with operational control or a clean transfer of responsibility to the tenant.

  The analysis identifies several contractual gaps common to standard data center leases. Head-end equipment for a DAS requires a secure room, backup power, and fiber connectivity — which in a shared facility may mean the Meet-Me-Room that a tenant does not control. Riser and pathway rights for cable routes through common areas require express grants and restoration obligations at lease end. Carriers must authorize rebroadcast of their spectrum, and lease language should assign responsibility for obtaining those consents and set deadlines. A donor antenna requires negotiated roof space, mounting location, and cable path, and landlords frequently restrict rooftop access.

  ## The single point of failure in Tier III and Tier IV facilities

  Tier III and Tier IV data centers are designed so that no single component failure stops operations, yet the wireless layer those facilities depend on for internal communications typically relies on external neighborhood infrastructure or on a single donor antenna, amplifier, or carrier — without any service-level agreement, the analysis states.

  The operational consequences are concrete. A generator transfer failure at 2 a.m., a customer server requiring hands-on attention on a weekend, or a fire alarm requiring first responder coordination all depend on reliable indoor wireless communication. If the only workable signal is in the parking lot, the analysis argues, a facility's resilience effectively stops at the building entrance.

  The recommended standard mirrors what data centers already apply to power and fiber: backup power for the DAS head-end, support for multiple carriers, monitored alarms, and a service-level agreement with defined response times and remedies.

  ## Cost and construction timing

  Under a network-as-a-service (NaaS) model, in-building cellular and emergency responder radio can be deployed without upfront capital and with ongoing maintenance handled by a specialist operator. According to estimates from Airtower Networks cited in the analysis, annual costs under this model range from $0.10 to $0.50 per square foot for in-building cellular alone, $0.10 to $0.20 per square foot for an ERRCS, and $0.20 to $0.70 per square foot for both systems combined. Actual costs vary based on building materials, carrier count, and building size.

  The analysis notes that construction timing has a material effect on cost. Pathways, roof penetrations, and head-end space cost substantially less when incorporated during construction than when retrofitted into a live, secured facility. For owners, the analysis argues, acting at the construction stage also positions in-building wireless as a leasing differentiator.

  The forward-looking implication the analysis draws is straightforward: because the cost is comparatively small and redundancy is achievable at a fraction of what equivalent resilience for power and cooling requires, the case for applying a formal specification standard — including a service-level agreement, backup power, and multi-carrier support — to in-building wireless is stronger than the current treatment of the issue in most lease documents suggests.
body_zh: |
  資料中心租約例行規定2N電力、N+1冷卻配置及多條路由相異的光纖電信業者，然而絕大多數租約對室內行動訊號覆蓋隻字未提——這一缺口使技術人員、保全人員及第一線緊急救援人員在設施內無從享有合約保障的無線服務，而同一棟建物在其他所有面向幾乎已達到完全備援的水準。

  這是《資料中心知識》（Data Center Knowledge）發表的一份分析報告所揭示的核心發現。報告作者自述擁有談判數千份資料中心租約、主服務協議與服務水準協議的豐富經歷。文章指出，此一疏漏同時帶來營運風險與法律責任，而補救所需的成本，遠低於達到同等電力或冷卻備援水準所需的投入。

  ## 為何資料中心內部行動訊號覆蓋總是失靈

  選址條件從根本上就不利於室內行動訊號覆蓋。已通電地塊的選擇通常著眼於土地成本低廉、充足的電力容量及光纖接取便利性，而非鄰近基地台。建築結構更使問題雪上加霜：傾斜灌注混凝土外牆、金屬屋頂、鋼製安全籠，以及一排排鋼製伺服器機櫃，合力構成一個法拉第籠（Faraday cage）——一種阻斷電磁訊號的結構。分析報告指出，電信業者幾乎沒有動機在附近大量建設基礎設施，以將強訊號推送至此類建築內部。

  技術上的修復方案取決於建物外部的訊號條件。若屋頂可接收到可用的室外訊號，可採用「離網中繼器」（off-air repeater）——即一台與屋頂施主天線相連、朝向最近基地台的雙向放大器——以較低成本將訊號延伸至室內；但其效果受限於所接收到的室外訊號強度。若室外訊號微弱或完全缺失，則需採用主動式分散式天線系統（DAS，俗稱中性主機系統），透過光纖連接電信業者訊號源，同時提供覆蓋與容量，但此方案需要電信業者配合參與，建置時程也較長。

  許多司法管轄區在核發新建工程使用執照之前，亦要求設置獨立的「緊急救援人員無線電覆蓋系統」（ERRCS）。分析報告指出，將ERRCS與DAS一併安裝，通常是最具經濟效益的做法，因為兩套系統可共用管道路徑、垂直管道井及安裝人力。

  ## 租約結構決定誰承擔責任

  室內無線基礎設施的所有權歸屬取決於設施類型，但分析報告認為，這項歸屬在合約文件中幾乎從未明確訂定。在單一承租人「量身訂建」（build-to-suit）或售後回租（sale-leaseback）且採三重淨租賃（triple-net lease）條款的情況下——即由承租人掌控並支付建物系統費用——DAS通常由承租人負責設計、出資及維護。在多租戶共置（colocation）或批發型設施中，共用建物系統通常視為營運商的成本，但此類成本可能以營運費用名義轉嫁給承租人。

  分析報告指出，行動訊號覆蓋鮮少能清楚套入上述任一模式，往往被視為另行協商的附加項目。租約通常對以下事項保持沉默：誰負責安裝系統、誰擁有系統、費用如何分攤、誰管理與電信業者的關係，以及建物易主、從單一租戶轉為多租戶，或租約到期後應如何處置。承租人一般希望由業主安裝、維護並依服務水準協議（SLA）運營該系統；業主則傾向於保留營運控制權並收回成本，或將責任乾淨俐落地移轉給承租人。

  分析報告點出標準資料中心租約中常見的幾項合約缺口。DAS的核心設備需要獨立的安全機房、備用電力及光纖連接——在共用設施中，這可能涉及承租人無法自行掌控的「互聯交換室」（Meet-Me-Room）。穿越公共區域的電纜路徑管道及垂直管道使用權，需要明確授予，且應訂定租約終止時的復原義務。電信業者必須授權重新廣播其頻譜，租約語言應明訂誰負責取得這些授權並設定期限。施主天線需要協商確定的屋頂空間、安裝位置及電纜路徑，而業主通常對屋頂接取設有嚴格限制。

  ## Tier III與Tier IV設施的單點故障問題

  Tier III與Tier IV資料中心的設計原則是確保任何單一元件故障都不會中斷營運，然而這些設施用於內部通訊的無線層，通常依賴鄰近社區的外部基礎設施，或僅靠單一施主天線、放大器或單一電信業者提供服務——且不附帶任何服務水準協議，分析報告如此指出。

  這帶來的營運後果是具體而實際的。凌晨兩點發電機切換失敗、週末客戶伺服器需要人員親自處理，或火災警報需要與第一線救援人員協調，全都仰賴可靠的室內無線通訊。分析報告指出，若唯一可用的訊號僅存在於停車場，設施的備援能力實際上在建物入口就已宣告終止。

  報告所建議的標準，與資料中心已應用於電力和光纖的規範相呼應：DAS核心設備應配置備用電力、支援多家電信業者、設有監控警報，並附帶具體規定回應時間與補救措施的服務水準協議。

  ## 成本與建設時機

  在「網路即服務」（NaaS）模式下，室內行動訊號覆蓋與緊急救援人員無線電系統無需前期資本支出即可建置，日後的維護工作也由專業營運商負責。根據分析報告引用的Airtower Networks估算，此模式的年度費用如下：單純室內行動訊號覆蓋約每平方英尺0.10至0.50美元，ERRCS約每平方英尺0.10至0.20美元，兩套系統合計約每平方英尺0.20至0.70美元。實際費用因建材、電信業者數量及建物面積而有所差異。

  分析報告指出，建設時機對成本有實質影響。在施工期間納入管道路徑、屋頂開孔及核心設備空間，成本遠低於日後在已運作且管制嚴格的設施中進行改裝。對業主而言，在施工階段採取行動，也能將室內無線服務定位為有別於競爭對手的租賃優勢。

  分析報告所提出的前瞻性結論相當明確：由於成本相對低廉，且可達到的備援水準僅需電力或冷卻同等備援費用的一小部分，將正式規範標準——包括服務水準協議、備用電力及多業者支援——納入室內無線管理，其必要性遠比目前大多數租約文件對此議題的處理方式所呈現的更加充分。
date: "2026-12-16"
source_published: "2026-12-15T17:00:00.000Z"
category: "mep"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: The One System Your Data Center Didn’t Make Redundant (trust 3/5)."
sources:
  - url: "https://www.datacenterknowledge.com/colocation/the-one-system-your-data-center-didn-t-make-redundant"
    title: "The One System Your Data Center Didn’t Make Redundant"
    trust: 3
    type: primary
    published_at: "2026-12-15T17:00:00.000Z"
---
