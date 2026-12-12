---
title_en: "Industry converges on 800 VDC for AI racks as power density outpaces conventional AC limits"
title_zh: "AI機架功率密度突破極限，業界聚焦800 VDC供電架構"
summary_en: "Google, Meta, Microsoft, and Nvidia are converging on 800-volt direct current as the power architecture for next-generation AI data center racks, driven by compute densities that have pushed conventional 415/480 VAC distribution to its limits. Gaps in safety standards and component certifications remain the primary obstacle to rapid deployment."
summary_zh: "Google、Meta、微軟與輝達正攜手將800伏特直流電（800 VDC）定為下世代AI資料中心機架的供電架構，背後驅動力在於運算密度已超越傳統415/480 VAC配電系統的承載極限。然而安全標準與元件認證的缺口，目前仍是大規模部署的主要障礙。"
body_en: |
  The data center industry's largest hyperscalers and GPU suppliers are converging on 800-volt direct current (800 VDC) as the power architecture for next-generation artificial intelligence racks, driven by compute densities that conventional alternating current distribution systems cannot efficiently support. Google, Meta, Microsoft, and Nvidia are among the parties advancing the shift, though gaps in safety standards and component certifications are slowing the path to deployable infrastructure.

  ## Why conventional AC power is reaching its limits

  AI-focused racks today consume roughly 200 to 600 kilowatts (kW), with designs approaching one megawatt (MW) per rack expected later this decade, according to McKinsey. A single rack drawing 500 kW or more at 480 or 415 volts alternating current (VAC), the voltage levels common in existing facilities, may require more than 700 amperes per phase, according to McKinsey, forcing increases in cable, connector, and breaker sizes and in the heat that must be managed.

  The conventional power chain compounds the problem. Medium-voltage AC enters the facility and a transformer steps it down to 480 or 415 V. A UPS (uninterruptible power supply) then converts that power to DC to charge batteries, then back to AC. The server power supply converts it once more, typically to 54 VDC for the processors. Each of those conversion stages typically loses about 1% to 3% of the energy passing through it.

  ## How 800 VDC shortens the conversion path

  An 800 VDC architecture collapses that chain. In Nvidia's reference design, 13.8 kilovolt (kV) utility power is rectified to 800 VDC once, near the facility edge, eliminating several intermediate stages. Compact DC-to-DC converters at the rack then step the voltage down to levels the processors require.

  The electrical logic favors higher DC voltage. For the same power level, an 800 VDC system delivers it at roughly half the current of a 480/415 VAC system, reducing resistive losses and allowing smaller conductors. Nvidia has said the architecture permits 85% more power to flow through the same conductor size while cutting copper requirements by 45%.

  ## Efficiency gains and what they mean at scale

  Published estimates for the efficiency improvement generally fall in a 3% to 5% range, depending on the comparison baseline. Google has said its higher-voltage DC design could improve efficiency by about 3% relative to its 48 VDC racks. Nvidia has cited gains of up to 5% compared with 54-volt rack systems. SemiAnalysis has estimated roughly 5% at the facility level once the architecture is fully built out, and less than 2 percentage points for early retrofits that retain a central UPS.

  At hyperscale, those differences compound. On a 100 MW campus, a 4% improvement would free approximately 4 MW of continuous capacity and save around 35,000 megawatt-hours annually. At $0.08 per kilowatt-hour, that amounts to roughly $2.8 million per year in electrical savings, before accounting for reduced cooling load from lower waste heat. In power-constrained markets, the recovered compute headroom may exceed the direct utility savings in value.

  ## Who is leading the transition

  Google, Meta, and Microsoft co-authored Diablo 400, an Open Compute Project (OCP) specification that moves power conversion out of the server rack and into a dedicated sidecar unit. Nvidia's Kyber rack architecture, planned for 2027, calls for 800 VDC at the rack inlet. Nvidia has said it is developing the architecture with Google and Microsoft through OCP, alongside connector maker HARTING and more than 80 ecosystem companies. The Kyber design is intended to support rack power from 100 kW to more than 1 MW using the same infrastructure.

  Supplier investment is following. Flex's planned $4.4 billion acquisition of EPC Power is a recent example of capital moving toward high-voltage DC power equipment.

  ## The safety challenges of high-voltage DC

  The term 800 VDC can refer to either a single 800-volt rail or a split ±400-volt design. Either way, it places hardware well above the Safety Extra-Low Voltage (SELV) threshold, which generally applies to circuits under 60 volts where accidental contact is not considered lethal and which allows the low-profile, hot-swappable, blind-mate connectors common in today's server racks. At 800 volts, none of those properties can be assumed.

  Direct current also behaves differently from alternating current under fault conditions. An AC waveform crosses zero volts multiple times per second, which helps extinguish an electrical arc. DC does not. Conventional AC protection equipment can take 100 to 200 milliseconds to clear a fault, and in a fast DC system the bus voltage may collapse before that happens. Protection set too aggressively carries its own risk: a normal GPU load spike misidentified as a fault could escalate a local event into a rack- or pod-level outage. Faster interruption can shorten arcs and reduce connector damage, but the tradeoff must be calibrated carefully.

  McKinsey has identified DC-rated breakers, connectors, and insulation systems as potential "critical gating components" in the transition. Every physical interface in the chain, from busway and tap-off to cable and whip, rack inlet, power shelf, breaker, and disconnect, must be rated for DC voltage and current, behave predictably during a fault, and remain reliable through years of thermal cycling and maintenance.

  ## Standards development lags the hardware

  Certifications and codes have not kept pace with the architecture. UL 857, the busway standard, was extended to 1,000 VDC in 2025, but most other components still lack a clear certification path. Arc-flash guidance lags as well: IEEE 1584, the industry standard for arc-flash hazard calculations, does not cover DC systems, and NFPA 70E, the standard for electrical safety in the workplace, does not include a protective equipment table for systems operating between 600 and 1,000 VDC.

  Full 800 VDC support in the National Electrical Code (NEC) is not expected until the 2029 edition, meaning projects may require case-by-case approval from local authorities having jurisdiction. Infineon Fellow Gerald Deboy stated at PCIM Europe 2026: "Currently, we don't have a specification, and currently we don't have a UL certification for the 800 VDC bus. That is a major gap."

  ## Design and procurement practices in the interim

  Until standards mature, responsibility falls on design and procurement teams. Practitioners have identified several steps that can reduce risk: specifying DC ratings explicitly on all components, since an AC voltage rating does not automatically translate to a DC equivalent because DC arcs are harder to interrupt; matching certifications to each deployment market, as North America and Europe often certify under different standards and global operators may need components that satisfy both; confirming which connections can be broken under load and which must be de-energized first; and ensuring that electricians, operators, and IT staff receive updated training and protective equipment for high-voltage DC environments.

  ## What determines the pace of adoption

  The efficiency and capacity case for 800 VDC is well established, and hyperscaler commitments through OCP and Nvidia's Kyber timetable point to 2027 as a near-term deployment milestone. The pace of the transition will depend less on headline rack power targets than on how quickly DC-rated components, connectors, and protection equipment can be certified and deployed across every connection point between the grid and the GPU. Full NEC support for 800 VDC systems is not expected until the 2029 code edition.
body_zh: |
  Google、Meta、微軟（Microsoft）與輝達（Nvidia），這幾家資料中心產業規模最大的超大規模業者及GPU供應商，正共同朝800伏特直流電（800 VDC）匯聚，將其定為下世代人工智慧（AI）機架的供電架構，背後驅動力在於傳統交流電配電系統已無法有效支撐現今的運算密度。業界積極推動這項轉移，但安全標準與元件認證的缺口，仍是可部署基礎建設落地的主要阻力。

  ## 傳統交流電供電為何走到極限

  根據麥肯錫（McKinsey）的資料，當前以AI為導向的機架耗電量約在200至600千瓦（kW）之間，預計本世紀後半段將出現接近每機架一百萬瓦（MW）的設計。若以現有設施普遍採用的480或415伏特交流電（VAC）為機架供電，單一機架耗電500 kW以上時，每相電流可能超過700安培，迫使電纜、連接器與斷路器的規格必須加大，散熱管理的負擔也隨之攀升。

  傳統供電鏈更使問題雪上加霜。中壓交流電進入設施後，先經變壓器降壓至480或415 V；不斷電系統（UPS）再將電力轉為直流電以對電池充電，然後再轉回交流電；伺服器電源供應器再做一次轉換，通常輸出54 VDC供處理器使用。每個轉換階段通常損耗通過電能的約1%至3%。

  ## 800 VDC 如何縮短轉換路徑

  800 VDC架構可大幅壓縮這條供電鏈。在輝達的參考設計中，13.8千伏（kV）的市電僅在設施邊緣整流一次，直接轉為800 VDC，省去數個中間轉換階段；機架端再由小型直流對直流（DC-to-DC）轉換器降壓至處理器所需電壓。

  採用較高直流電壓的電氣邏輯相當明確：在相同功率下，800 VDC系統的電流僅約480/415 VAC系統的一半，能降低電阻損耗，並允許使用截面積更小的導線。輝達表示，這套架構可讓同尺寸導線傳輸的功率提升85%，同時將銅用量減少45%。

  ## 效率提升的具體意義

  各方公開的效率提升估算，依比較基準不同，大致落在3%至5%的範圍。Google表示，其高壓直流電設計相較於48 VDC機架，效率可提升約3%；輝達則引用相對於54伏特機架系統最高可達5%的效益。SemiAnalysis估計，架構完整建置後，設施整體效率約可提升5%；若僅為保留既有UPS的初期改造，提升幅度則不到2個百分點。

  在超大規模環境下，這些差距的複利效應相當可觀。以100 MW的園區為例，4%的效率改善將釋放約4 MW的持續容量，每年節省約35,000兆瓦時（MWh）的用電量。按每度電0.08美元計算，每年電費節省約達280萬美元，尚不計廢熱降低所帶來的冷卻成本節省。在供電受限的市場中，所回收的運算算力餘裕，其價值甚至可能超過直接節省的電費。

  ## 誰在引領這場轉型

  Google、Meta與微軟共同起草了「Diablo 400」規格，這是開放運算專案（OCP）的一份規格書，將供電轉換從伺服器機架中移出，改由專用的側邊模組（sidecar unit）處理。輝達預計於2027年推出的Kyber機架架構，要求機架入口採用800 VDC供電。輝達表示，正透過OCP與Google及微軟合作開發這套架構，同時攜手連接器廠商HARTING及逾80家生態系企業共同推進。Kyber設計旨在以同一套基礎建設，支援從100 kW到逾1 MW的機架供電需求。

  供應鏈的資本同樣在跟進。Flex計畫以44億美元收購EPC Power，即是資金流向高壓直流電源設備的近期例證。

  ## 高壓直流電的安全挑戰

  「800 VDC」一詞，可指單一800伏特電軌，也可指±400伏特的分裂式設計。無論何者，硬體都已遠超過安全特低電壓（SELV）的門檻——SELV通常適用於60伏特以下的電路，在該電壓範圍內，意外接觸不被視為具致命風險，並允許使用當今伺服器機架中常見的低輪廓、熱插拔、盲插連接器。在800伏特的環境下，上述特性皆無法沿用。

  直流電在故障條件下的行為，也與交流電截然不同。交流電波形每秒過零點多次，有助於熄滅電弧；直流電則無此特性。傳統交流電保護設備清除故障可能需要100至200毫秒，在快速的直流系統中，匯流排電壓可能在此之前就已崩潰。若將保護設定得過於靈敏，同樣存在風險：GPU正常的負載突波若被誤判為故障，可能將局部事件擴大為機架甚至整個機架叢集層級的中斷。更快的斷路速度能縮短電弧時間並減少連接器損傷，但這項權衡必須審慎校準。

  麥肯錫已將直流電規格的斷路器、連接器與絕緣系統，列為此次轉型潛在的「關鍵瓶頸元件」。從匯流排與分接頭、電纜與尾纜、機架入口、電源架、斷路器到隔離開關，整條鏈路上的每個實體介面，都必須符合直流電壓電流規格、在故障時行為可預測，並在多年的熱循環與日常維護中保持可靠。

  ## 標準制定落後於硬體發展

  認證與法規的腳步未能跟上架構的演進。匯流排槽標準UL 857已於2025年延伸至1,000 VDC，但大多數其他元件仍缺乏明確的認證路徑。電弧閃絡（arc-flash）相關指引同樣落後：業界電弧閃絡危害計算標準IEEE 1584尚未涵蓋直流系統，而職場電氣安全標準NFPA 70E也未提供適用於600至1,000 VDC系統的防護裝備對照表。

  美國國家電氣規程（NEC）對800 VDC的完整支援，預計要到2029年版才會納入，這意味著相關專案可能需要逐案向地方主管機關申請特別許可。英飛凌（Infineon）院士Gerald Deboy在2026年PCIM歐洲展上表示：「目前我們沒有規格，也沒有800 VDC匯流排的UL認證，這是一大缺口。」

  ## 過渡期的設計與採購實務

  在標準尚未成熟之前，責任落在設計與採購團隊身上。從業人員已歸納出數項可降低風險的做法：在所有元件上明確標示直流電規格，因為交流電壓額定不能自動套用至直流等效值——直流電弧更難熄滅，規格要求更為嚴格；認證須對應各部署市場，北美與歐洲通常適用不同標準，全球化業者可能需要同時符合雙方要求的元件；確認哪些連接點可在帶電狀態下斷開、哪些必須先斷電後才能操作；以及確保電氣人員、操作員與IT人員接受高壓直流電環境的最新訓練並配備適當防護裝備。

  ## 影響導入速度的關鍵因素

  800 VDC在效率與容量方面的優勢已獲充分驗證，各超大規模業者透過OCP所做的承諾，以及輝達Kyber的時程規劃，皆指向2027年為近期的部署里程碑。轉型速度的快慢，與其說取決於機架功率的目標數字，不如說更取決於直流電規格的元件、連接器與保護設備，能多快通過認證並覆蓋至從電網到GPU之間的每一個連接點。NEC對800 VDC系統的完整支援，預計不早於2029年版規程。
date: "2026-12-13"
source_published: "2026-12-11T18:52:15.000Z"
category: "power"
secondary_categories: ["compute"]
region: []
vendor: ["Nvidia"]
trust:
  score: 3
  reasoning: "Single source: The 800 VDC Shift Runs Through Every Connection Point (trust 3/5)."
sources:
  - url: "https://www.datacenterknowledge.com/energy-power-supply/the-800-vdc-shift-runs-through-every-connection-point"
    title: "The 800 VDC Shift Runs Through Every Connection Point"
    trust: 3
    type: primary
    published_at: "2026-12-11T18:52:15.000Z"
---
