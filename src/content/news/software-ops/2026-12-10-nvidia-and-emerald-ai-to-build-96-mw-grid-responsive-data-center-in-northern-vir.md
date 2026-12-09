---
title_en: "Nvidia and Emerald AI to Build 96 MW Grid-Responsive Data Center in Northern Virginia"
title_zh: "輝達與Emerald AI合建96MW電網響應式資料中心"
summary_en: "Nvidia and Washington, D.C.-based startup Emerald AI are constructing a 96-megawatt data center in Manassas, Va., designed to cut electricity draw by roughly 20 percent on grid-operator demand by throttling compute workloads rather than switching to backup power, with full operations targeted for early 2027."
summary_zh: "輝達（Nvidia）與總部位於華盛頓特區的新創公司Emerald AI，正在維吉尼亞州馬納薩斯市合力建造一座96百萬瓦（MW）資料中心，透過調節運算工作負載而非切換至備用電源的方式，在電網調度需求下削減約20%的用電量，預計2027年初全面投入營運。"
body_en: |
  Nvidia and Washington, D.C.-based startup Emerald AI are building a 96-megawatt data center in Manassas, Va., that will automatically reduce its electricity consumption by roughly 20 percent when the power grid is under stress — not by switching to on-site backup generators, but by slowing, pausing, and delaying compute workloads. The facility, called Aurora, is expected to begin operating in early 2027.

  The project, reported by IEEE Spectrum, is designed as a direct inversion of how AI data centers are typically engineered and operated. Conventional facilities maximize tokens-per-second output regardless of grid conditions, making them among the largest and least flexible electricity consumers on the network. Emerald AI's approach instead treats the facility's compute schedule as a dispatchable resource — one that grid operators can call on during periods of tight capacity, much as a utility might curtail an industrial customer.

  ## The demand problem Aurora is meant to address

  U.S. data centers currently consume about 5 percent of all electricity generated, according to EPRI (formerly the Electric Power Research Institute), a nonprofit research organization. EPRI estimates that share could nearly triple to 17 percent by 2030 as AI infrastructure expands. In Virginia alone, data centers already account for more than 20 percent of the state's electricity consumption; EPRI projects that figure could reach roughly 50 percent by 2030 if all projects in advanced planning stages are built.

  Accommodating that growth requires substantial new generation and transmission infrastructure, and grid operators have not always kept pace. Interconnection wait times — the queue to get a new large load connected to the grid — have stretched to as long as a decade in some regions, according to the report. Many data-center developers have responded by building their own on-site power plants.

  The Aurora project is located in Data Center Alley, a narrow corridor in northern Virginia that hosts the highest concentration of data centers in the United States. The corridor is served by PJM Interconnection, the regional grid operator covering 13 states and the District of Columbia, which the article describes as the most capacity-constrained grid operator in the country.

  PJM's demand figures underscore the pressure. On a mild day, demand across PJM's territory hovers around 100 gigawatts — enough to power roughly 100 million average U.S. homes. On July 2, 2026, demand topped 168 gigawatts, a preliminary all-time high for the region. Such peak demand periods amount to fewer than 200 hours per year, or about 2 percent of the time, yet grid infrastructure must be sized and maintained to meet them.

  A 2025 report from Duke University's Nicholas Institute for Energy, Environment and Sustainability found that the U.S. uses only about 53 percent of its generation capacity on average, meaning substantial idle capacity exists outside peak windows.

  ## How Emerald AI's Conductor software works

  Emerald AI's contribution to Aurora is a workload orchestration platform it calls Conductor. The software classifies data center workloads by their time-sensitivity and power-performance characteristics, then dynamically manages which jobs run at full speed, which are slowed by capping the power delivered to specific GPUs, and which are paused or deferred entirely.

  Ayse Coskun, Emerald AI's chief scientist and director of Boston University's Center for Information and Systems Engineering, describes the system's core task as the ability to "understand, categorize, model, and predict" power-performance relationships across a diverse workload mix. Continuous optimization algorithms monitor Conductor's output against both compute-performance targets and power-reduction targets.

  The classification of workloads is central to the approach. Interactive inference — a chatbot responding to a user query, for example — is time-sensitive and cannot be stalled. Training runs, fine-tuning jobs, and batch inference, by contrast, can tolerate temporary slowdowns without meaningfully affecting overall throughput, Coskun said. When a grid signal arrives, Conductor diverts its throttling away from latency-sensitive jobs and toward the flexible ones.

  Nvidia's data-center-scale supercomputer Eos — built with 576 DGX H100 systems — has already been configured to work with Conductor, the article notes, establishing a hardware baseline for the approach.

  ## Grid and utility reaction

  Christopher Callaghan, PJM's head of applied innovation, said the grid operator is actively encouraging pilots of this kind. "We are in a position where we need all the megawatts that we can get," he said, while noting that the technology has not yet been demonstrated at scale. "The first step is to prove technically that they can do what they say they can," Callaghan said.

  Jon Stallman, chief of strategic projects at Pacific Gas and Electric Co. — a California utility not involved in the Virginia project — framed the stakes in terms of interconnection timing. Data centers that can demonstrate flexible demand could be connected to the grid earlier because they reduce the amount of new generation capacity that must be built to serve them. "If they can build in that flexibility…then we could actually interconnect these data centers earlier," he said. Without that flexibility, he said, data centers "will need to wait until we build the infrastructure, and it can take five to 10 years to make that happen."

  Stallman also argued that in his market, flexible data centers could lower electricity rates broadly. "We aim to add load in the most cost-effective manner to drive rates down by 1 to 2 percent per gigawatt," he said.

  ## Industry context and prior work

  The Aurora project follows two years of growing interest in what researchers and utilities are calling energy-flexible data centers. EPRI launched a formal initiative called DCFlex in 2024 to coordinate small-scale demonstrations among dozens of large technology companies, utilities, and equipment suppliers. Emerald AI's software was among the technologies tested under that program, drawing attention for the speed with which it can be deployed in existing facilities.

  ## What comes next

  Whether the approach spreads beyond Aurora depends significantly on how the demonstration performs, PJM's Callaghan said. If Nvidia and Emerald AI can demonstrate at a 96-megawatt scale that workload orchestration reliably delivers the promised 20 percent demand reduction without materially degrading customer compute performance, it would provide the first large-scale validation of a strategy that grid planners and utilities have so far seen only in controlled pilots. Aurora is expected to reach full operation in 2027.
body_zh: |
  輝達（Nvidia）與總部位於華盛頓特區的新創公司Emerald AI，正在維吉尼亞州馬納薩斯市共同建造一座96百萬瓦（MW）資料中心。這座設施將在電網承壓時自動削減約20%的用電量——並非切換至現場備用發電機，而是透過減速、暫停及延遲運算工作負載的方式達成。這座名為「Aurora」的設施預計將於2027年初開始運作。

  此項目由《IEEE Spectrum》報導，其設計理念與人工智慧資料中心傳統的工程與運作模式截然相反。傳統設施無論電網狀況如何，都以最大化每秒代幣（tokens-per-second）輸出為目標，使其成為電網上規模最龐大、彈性最低的用電戶之一。Emerald AI的做法則是將設施的運算排程視為一種「可調度資源」——電網業者在供電緊張期間可加以調用，就像公用事業公司對工業用戶實施用電限制一樣。

  ## Aurora旨在解決的需求問題

  根據非營利研究機構「電力研究院」（EPRI，前身為「電力研究所」）的資料，美國資料中心目前約消耗全國5%的電力。EPRI估計，隨著人工智慧基礎設施持續擴張，這一比例到2030年可能近乎翻三倍，達到17%。僅在維吉尼亞州，資料中心已佔該州用電量逾20%；EPRI預測，若所有已進入進階規劃階段的專案全數落地，2030年這一比例可能逼近50%。

  要容納如此規模的成長，需要大量新增發電及輸電基礎設施，而電網業者的腳步並不總能跟上。報告指出，「電網接入等待時間」——即新型大型用電設施排隊接入電網所需的時間——在部分地區已長達十年。許多資料中心開發商因而選擇自建現場發電設施來因應。

  Aurora專案位於北維吉尼亞州的「資料中心走廊」（Data Center Alley），這條狹長地帶是全美資料中心密度最高的區域。該走廊由PJM電力公司（PJM Interconnection）提供電力服務，PJM是涵蓋13個州及哥倫比亞特區的區域電網業者，報導將其形容為全美供電容量最為吃緊的電網業者。

  PJM的用電數據充分說明了這股壓力。在氣候溫和的日子，PJM轄區內的用電需求約在1,000億瓦（100 GW）上下，足以供應約1億戶美國普通家庭用電。2026年7月2日，需求高峰突破1,680億瓦（168 GW），創下該地區有史以來的初步歷史新高。這類尖峰用電時段每年不超過200小時，約佔全年時間的2%，然而電網基礎設施仍必須以滿足尖峰需求為基準進行規劃與維護。

  杜克大學尼古拉斯能源、環境與永續發展研究所2025年發布的一份報告發現，美國平均僅使用約53%的發電容量，意味著在尖峰時段以外存在相當可觀的閒置產能。

  ## Emerald AI的Conductor軟體運作原理

  Emerald AI對Aurora的貢獻是一套名為「Conductor」的工作負載協調平台。這套軟體依據工作負載的時間敏感性與功耗效能特性進行分類，再動態管理哪些任務以全速運行、哪些透過限制特定GPU的功耗供給而降速，以及哪些任務暫停或延後執行。

  Emerald AI首席科學家、同時也是波士頓大學資訊與系統工程中心主任的艾絲·科斯庫（Ayse Coskun）表示，這套系統的核心任務，在於能夠「理解、分類、建模並預測」多元工作負載組合中的功耗與效能關係。持續運行的最佳化演算法會同時監控Conductor的輸出，確保其同時符合運算效能目標與降低用電目標。

  工作負載的分類是這套方法的核心所在。舉例而言，聊天機器人回應使用者查詢等「互動式推論」（interactive inference）具有高度時間敏感性，不能中斷。相對地，訓練作業、微調任務和批次推論則可容忍暫時的速度放慢，而不會對整體處理量造成顯著影響，科斯庫如此表示。當電網調度信號傳來，Conductor便將節流操作從對延遲敏感的任務轉移至這些具備彈性的工作負載上。

  報導指出，輝達資料中心級超級電腦「Eos」——由576套DGX H100系統構建而成——已完成與Conductor的整合配置，為這套方案奠定了硬體基準。

  ## 電網業者與公用事業的回應

  PJM應用創新部門主管克里斯多福·卡拉漢（Christopher Callaghan）表示，電網業者正積極鼓勵此類試驗。「我們目前的處境是，每一百萬瓦的電力都彌足珍貴，」他說，同時也坦言這項技術尚未在大規模場域中獲得驗證。「第一步，是在技術上證明他們確實能兌現承諾，」卡拉漢說道。

  太平洋瓦斯電力公司（Pacific Gas and Electric Co.，PG&E）戰略專案主管喬恩·史托曼（Jon Stallman）——這家加州公用事業公司並未參與此維吉尼亞州專案——則從電網接入時程的角度闡述了其中的利害關係。能夠展現用電彈性的資料中心，可以更早接入電網，因為它們降低了必須為其新建的發電容量。「若他們能建立起這種彈性……我們實際上就能讓這些資料中心提早接入電網，」他說。若欠缺這種彈性，他表示資料中心「就必須等到我們建好基礎設施，而這可能需要五到十年。」

  史托曼也主張，在他所在的市場中，具備彈性的資料中心可以廣泛降低電費。「我們的目標是以最具成本效益的方式增加用電負載，每增加十億瓦（1 GW），便將電費費率降低1%至2%，」他說。

  ## 產業背景與前期研究

  Aurora專案的背後，是研究人員與公用事業界近兩年來對「能源彈性資料中心」的日益關注。EPRI於2024年啟動了一項名為「DCFlex」的正式計畫，協調數十家大型科技公司、公用事業者及設備供應商開展小規模示範。Emerald AI的軟體便是在這個計畫框架下接受測試的技術之一，其在既有設施中的快速部署能力尤其備受矚目。

  ## 後續展望

  PJM的卡拉漢表示，這套方法能否從Aurora推廣至更廣泛的應用，在很大程度上取決於示範結果的表現。若輝達與Emerald AI能在96百萬瓦的規模下，驗證工作負載協調確實可靠地達成20%的需求削減承諾，同時不對客戶的運算效能造成實質影響，將是這項策略迄今為止最大規模的驗證——而電網規劃人員和公用事業者目前見到的，仍僅止於受控環境下的試驗。Aurora預計將於2027年全面投入營運。
date: "2026-12-10"
source_published: "2026-12-09T14:00:01.000Z"
category: "software-ops"
secondary_categories: ["power"]
region: ["United States"]
vendor: ["Nvidia"]
trust:
  score: 4
  reasoning: "Single source: Nvidia and Emerald AI Debut Energy-Flexible Data Center (trust 4/5)."
sources:
  - url: "https://spectrum.ieee.org/aurora-energy-flexible-data-center"
    title: "Nvidia and Emerald AI Debut Energy-Flexible Data Center"
    trust: 4
    type: primary
    published_at: "2026-12-09T14:00:01.000Z"
---
