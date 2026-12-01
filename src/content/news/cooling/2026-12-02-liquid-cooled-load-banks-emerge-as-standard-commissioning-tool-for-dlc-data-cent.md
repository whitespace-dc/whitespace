---
title_en: "Liquid-cooled load banks emerge as standard commissioning tool for DLC data centers"
title_zh: "液冷負載箱成為直接液冷資料中心標準試運轉工具"
summary_en: "Liquid-cooled load banks, devices that emulate the power and thermal behavior of IT equipment, are becoming an established commissioning requirement for direct liquid cooling data centers, Uptime Institute said, as the industry moves past the abbreviated testing practices adopted during the rapid early buildout of AI training capacity."
summary_zh: "模擬IT設備電力與熱行為的液冷負載箱，正逐漸成為直接液冷（DLC）資料中心公認的試運轉標準配備。Uptime Institute指出，業界正著手修正AI訓練算力快速擴建初期所沿用的縮減測試做法。"
body_en: |
  Liquid-cooled load banks — devices that emulate the power and thermal behavior of IT equipment — are becoming an established commissioning requirement for data centers built around direct liquid cooling (DLC), as the industry moves to correct the abbreviated testing practices adopted during the rapid early buildout of AI training capacity, Uptime Institute said.

  Several manufacturers now offer liquid-cooled load banks, sometimes called rack emulators, for DLC commissioning. The products were commercialized recently and their designs continue to evolve, according to the institute.

  DLC physically couples IT equipment to facility cooling infrastructure in a way that air cooling does not, requiring load banks capable of testing the technology cooling system (TCS) — the loop that carries coolant between the data center's mechanical plant and IT equipment — including coolant distribution units (CDUs) and the secondary fluid network (SFN) that distributes coolant across the data hall floor.

  ## Contamination risk specific to liquid cooling

  Because liquid-cooled load banks temporarily installed for an integrated system test share coolant with the data center's TCS plumbing, both the load banks and the full TCS loop must be thoroughly cleaned and flushed after the test concludes. Uptime Institute said this risk is specific to DLC commissioning: inadequate flushing can cause corrosion or clogging of the narrow fluid channels inside IT cold plates, the components that sit directly on server processors to absorb heat via liquid coolant.

  ## AI training loads stress power infrastructure differently

  AI training workloads present a distinct challenge for power systems. Unlike general-purpose IT, which draws relatively stable power, training large generative AI models produces rapid load fluctuations, some occurring on the order of milliseconds. A load bank test that reproduces this specific profile provides the greatest assurance that power infrastructure can withstand these stresses before the facility goes live, according to the report.

  ## Hyperscalers cut commissioning corners during AI buildout

  The pace of the generative AI buildout outpaced the development of commissioning standards, Uptime Institute said. Hyperscalers including AWS, Google, Meta, and Microsoft, along with the infrastructure partners of AI laboratories, bore the resulting risks as early leaders of the DLC rollout. The commissioning process for some liquid-cooled AI clusters did not include factory witness testing of all equipment or load bank testing of installed infrastructure, the institute said, as operators accepted compromises in order to train AI models quickly and accelerate time to revenue.

  Operators in that position could manage risk by calculating expected failure rates or by selectively testing a uniform, repeatable facility design — for example, factory witness testing one in every 10 CDUs rather than all of them. Uptime Institute said those approaches may not be acceptable to enterprise and commercial operators applying mission-critical standards, and that most IT tenants today, including hyperscalers, will likely require more rigorous commissioning standards than were applied in the early phase.

  ## Three load bank scales, each with different coverage

  Liquid-cooled load banks fall into three main categories defined by scale and resolution:

  - **Multi-rack load banks** simulate the aggregate load of several IT racks using fewer units, reducing labor and setup time, and are offered by more manufacturers. The tradeoff is that rack-level TCS components — including balancing valves, row manifold sections, and rack manifolds that serve only one rack or rack group — will not be installed at the time of the test and therefore will not be commissioned.
  - **Rack-scale load banks** test individual racks, enabling engineers to exercise every SFN inlet and outlet, balancing valves between racks or rack groups, and rack manifolds. This approach yields a higher-resolution view of system performance but requires more time, expense, and post-test flushing of additional TCS components.
  - **Chassis-scale load banks** emulate individual server chassis, offering the most granular coverage. They are offered by fewer manufacturers and remain relatively uncommon.

  ## Combined liquid and air cooling coverage

  Cold plates capture most of a server's thermal output but not all of it. Uptime Institute cited a range of roughly 70 to 95 percent, depending on cold plate and server design. Some server components, as well as networking and storage equipment in a primarily cold-plate-cooled data hall, remain air cooled.

  Some rack- and chassis-scale load banks include additional heating elements to simulate the air-cooled portion of server heat output, allowing a single integrated system test to cover both liquid and air cooling systems simultaneously. The ratio of water-cooled to air-cooled heat output can typically be configured to match the customer's specifications, according to the report.

  Some liquid-cooled load banks can also simulate variations in IT load over time, a capability relevant to reproducing the fluctuating power draw of AI training clusters.

  ## Industry implications

  The availability and ongoing development of liquid-cooled load banks reflects a shift from the improvised commissioning approaches that characterized the early AI infrastructure buildout. As DLC practices mature and resiliency expectations rise, the abbreviated testing that early operators accepted is being replaced by more thorough commissioning regimes, Uptime Institute said.

  Liquid-cooled load banks available in 2026 vary in power capacity and in their ability to test both liquid and air cooling systems, the institute noted, reflecting both continued product development and the range of cost, speed, and risk tradeoffs that operators must weigh when specifying commissioning procedures for their facilities.
body_zh: |
  液冷負載箱——用於模擬IT設備電力與熱行為的裝置——正逐漸成為以直接液冷（DLC）技術為核心之資料中心在試運轉階段的標準作業要求。Uptime Institute指出，隨著業界著手修正AI訓練算力快速擴建初期所沿用的縮減測試做法，這項趨勢日益明顯。

  目前已有數家製造商推出適用於DLC試運轉的液冷負載箱——有時也稱為機架模擬器。根據該機構的說法，這些產品近期才正式商業化，其設計仍持續演進中。

  DLC以氣冷技術所沒有的方式，將IT設備與設施冷卻基礎設施實體耦合在一起，因此需要能夠測試技術冷卻系統（TCS）的負載箱。TCS是負責在資料中心機械系統與IT設備之間傳輸冷卻液的迴路，涵蓋冷卻液分配單元（CDU），以及在機房地板上分配冷卻液的二次流體網路（SFN）。

  ## 液冷特有的污染風險

  液冷負載箱在整合系統測試期間為臨時安裝設備，會與資料中心TCS管路共用冷卻液，因此測試結束後，負載箱本身及整條TCS迴路都必須進行徹底清潔與沖洗。Uptime Institute表示，這項風險是DLC試運轉所特有的：若沖洗不徹底，可能導致IT冷板內部細小流道發生腐蝕或阻塞。冷板是直接安裝在伺服器處理器上、透過液態冷卻液吸收熱量的元件。

  ## AI訓練負載對電力基礎設施的不同挑戰

  AI訓練工作負載對電力系統帶來了獨特的挑戰。不同於一般用途IT設備相對穩定的用電需求，大型生成式AI模型的訓練過程會產生快速的負載波動，部分波動甚至發生在毫秒級的時間尺度內。該報告指出，能夠重現這種特定負載曲線的負載箱測試，可在設施正式上線前提供最高保證，確保電力基礎設施足以承受這些壓力。

  ## 超大規模業者在AI建置期間縮減試運轉程序

  Uptime Institute指出，生成式AI基礎設施的快速擴建速度超前了試運轉標準的制定進程。作為DLC大規模部署的早期領頭羊，AWS、Google、Meta、Microsoft等超大規模業者，以及AI實驗室的基礎設施合作夥伴，承擔了由此產生的風險。該機構表示，部分液冷AI叢集的試運轉過程並未對所有設備進行工廠驗收見證測試，也未對已安裝的基礎設施進行負載箱測試，因為業者為了盡快訓練AI模型、加速獲利時程，不得不在流程上做出妥協。

  處於這種情況的業者，可透過計算預期故障率，或選擇性地測試設計統一、可重複複製的設施來管理風險——例如，對每十台CDU進行一次工廠驗收見證測試，而非全數測試。Uptime Institute表示，這些做法對於採用關鍵任務標準的企業與商業業者而言可能並不適用，而且目前大多數IT租戶——包括超大規模業者——未來可能都會要求比早期階段更嚴格的試運轉標準。

  ## 三種規模的負載箱，各有不同的覆蓋範圍

  液冷負載箱依規模與解析度主要分為三大類：

  - **多機架負載箱**：以較少的設備模擬數個IT機架的總體負載，可減少人工投入與佈設時間，提供此類產品的製造商也較多。其取捨在於，機架層級的TCS元件——包括平衡閥、排集管區段，以及僅服務單一機架或機架群組的機架集管——在測試時尚未安裝，因此無法納入試運轉範圍。
  - **機架規模負載箱**：針對單一機架進行測試，使工程師得以對每個SFN進出口、機架間或機架群組間的平衡閥，以及機架集管進行全面驗證。此方式能以更高解析度呈現系統效能，但需要投入更多時間與費用，且測試後需對更多TCS元件進行沖洗。
  - **底盤規模負載箱**：模擬單一伺服器底盤，提供最細粒度的覆蓋範圍。提供此類產品的製造商較少，目前仍相對罕見。

  ## 液冷與氣冷的複合覆蓋

  冷板能吸收伺服器大部分但並非全部的熱輸出量。Uptime Institute引用的數據範圍約為70%至95%，視冷板與伺服器設計而定。部分伺服器元件，以及主要以冷板冷卻之機房中的網路與儲存設備，仍採用氣冷方式。

  部分機架規模與底盤規模的負載箱設有額外的加熱元件，可模擬伺服器的氣冷熱輸出部分，讓單次整合系統測試得以同時涵蓋液冷與氣冷系統。根據該報告，水冷與氣冷熱輸出的比例通常可依客戶規格進行設定。

  此外，部分液冷負載箱還可模擬IT負載隨時間的變化情形，此功能與重現AI訓練叢集用電波動特性息息相關。

  ## 產業影響

  液冷負載箱的問世與持續發展，反映出業界正從早期AI基礎設施建置期間臨時拼湊的試運轉做法，逐步走向更為成熟的階段。Uptime Institute表示，隨著DLC實務日趨成熟、韌性要求不斷提升，早期業者所接受的縮減測試做法，正被更加嚴謹的試運轉規範所取代。

  該機構指出，2026年市面上的液冷負載箱在功率容量，以及同時測試液冷與氣冷系統的能力方面仍存在差異，這既反映出產品仍在持續開發演進，也體現了業者在為設施制定試運轉程序時，必須在成本、速度與風險取捨之間所面臨的多元考量。
date: "2026-12-02"
source_published: "2026-11-30T23:00:00.000Z"
category: "cooling"
secondary_categories: ["mep"]
region: []
vendor: ["AWS"]
trust:
  score: 4
  reasoning: "Single source: Liquid-cooled load simulation for DLC commissioning (trust 4/5)."
sources:
  - url: "https://journal.uptimeinstitute.com/liquid-cooled-load-simulation-for-dlc-commissioning/"
    title: "Liquid-cooled load simulation for DLC commissioning"
    trust: 4
    type: primary
    published_at: "2026-11-30T23:00:00.000Z"
---
