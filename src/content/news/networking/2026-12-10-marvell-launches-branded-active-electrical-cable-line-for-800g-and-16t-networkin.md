---
title_en: "Marvell launches branded Active Electrical Cable line for 800G and 1.6T networking"
title_zh: "邁威爾推出自有品牌AEC產品線，支援800G與1.6T網路"
summary_en: "Marvell Technology has introduced its own branded Active Electrical Cable (AEC) product line, integrating its PAM4 DSP chips with partner manufacturing and an in-house interoperability lab. The move takes the semiconductor company from DSP and reference-design supplier to finished cable vendor for 800G and 1.6T network connections."
summary_zh: "邁威爾科技（Marvell Technology）推出自有品牌的主動電氣纜線（AEC）產品線，整合PAM4 DSP晶片、合作夥伴製造能力與自建互通性實驗室，正式跨入800G與1.6T網路連線的成品纜線市場。此舉使這家半導體公司從DSP與參考設計供應商，升級為提供完整纜線解決方案的廠商。"
body_en: |
  Marvell Technology has launched a branded Active Electrical Cable (AEC) product line, moving beyond its existing role as a supplier of digital signal processor (DSP) chips and reference designs to cable manufacturers and entering the finished cable market directly.

  The company said it has added a second product model — alongside its existing practice of licensing DSPs and reference designs to partners — in which it designs both the hardware and the firmware for the cable assembly itself, with manufacturing handled by what it described as Tier 1 cable partners. The cables combine Marvell's PAM4 DSPs, a signaling technology that encodes four amplitude levels per symbol to increase data throughput on copper wire, with Marvell-authored firmware.

  ## What active electrical cables do

  Active electrical cables use DSPs at both ends of a copper cable to recover and amplify the signal, extending the usable range of copper interconnects beyond what passive direct-attach cables (DACs) can support. Passive DACs carry a signal without amplification and lose too much signal at higher per-lane speeds to support many in-rack and between-rack connections. At 100 gigabits per second (Gbps) per lane, the industry shifted toward optical transceivers for those links. AECs are positioned as an alternative that extends copper's range without moving to optics, which Marvell described as typically costing more and consuming more power.

  ## Reach claims and the Active Link Extension

  Marvell said its AECs achieve longer reach than competing products at both 800 gigabits per second (800G) and 1.6 terabits per second (1.6T) speeds, without specifying the competitors by name.

  For additional reach, the company offers an optional mid-cable component called the Active Link Extension, which places a linear equalizer at the midpoint of the cable. The equalizer consumes approximately 2 watts (W). The DSP modules at each cable end consume approximately 15W each. Adding the equalizer allows the use of thinner wire gauges and extends the cable's maximum reach. Marvell said a 30 AWG cable — AWG, or American Wire Gauge, is a standardized wire sizing scale in which higher numbers indicate thinner wire — reaches approximately 4 meters at 1.6T without the extension and up to 6 meters with it.

  Thinner cables reduce weight and routing complexity and can improve airflow in densely populated server racks, the company said.

  ## Interoperability validation

  A central element of the product launch is Marvell's interoperability lab. Because AEC cables contain firmware, they require validation against the specific host adapters, switches, and GPUs with which they are deployed. Marvell said it tests cable combinations against different merchant switches and network interface cards (NICs) and runs overnight stress tests, traffic tests using iperf3 (an open-source network performance measurement tool), and tests for RDMA over Converged Ethernet (RoCE) — a protocol used in AI training and high-performance computing clusters to enable low-latency direct memory access across a network. The company also runs thermal tests at varying temperatures. Marvell said it pre-tunes each cable for the customer's specific production environment and use case before shipment.

  Marvell said the integrated hardware, firmware, and validation model addresses a friction point in the existing supply chain. When a system architect assembled a link using a Marvell DSP inside a third-party cable, bringing that link up required coordinating separately with both the DSP vendor and the cable manufacturer. The company said its integrated product consolidates that responsibility.

  ## Context: copper versus optics

  The AEC launch comes as Marvell is simultaneously active in the optical interconnect market. The company recently announced a planned combination with Lumentum, an optical components supplier, making the cable move an expansion of its interconnect portfolio rather than a retreat from optics. Marvell also sells optical components, including its COLORZ 800 product.

  For data center planners, the product is targeted at scale-up networking — the tier of cables linking servers, switches, and GPUs within or between racks. At 1.6T speeds, a validated copper cable reaching 6 meters with the Active Link Extension covers a meaningful fraction of within-rack and adjacent-rack connections that might otherwise require optical modules.

  Marvell said customers can deploy its AECs in mixed-vendor environments alongside third-party switches and NICs, or as part of an end-to-end Marvell architecture incorporating the company's custom XPUs and switches.
body_zh: |
  邁威爾科技（Marvell Technology）正式推出自有品牌的主動電氣纜線（Active Electrical Cable，AEC）產品線，從原有的數位訊號處理器（DSP）晶片與參考設計供應商角色，直接跨入成品纜線市場。

  該公司表示，除了現有向合作夥伴授權DSP與參考設計的業務模式之外，現在新增第二種產品模式——由邁威爾自行設計纜線組件的硬體與韌體，製造則委託其所稱的第一線（Tier 1）纜線合作夥伴負責。這些纜線結合了邁威爾的PAM4 DSP，以及由邁威爾自行撰寫的韌體。PAM4是一種訊號技術，以每個符號四個振幅電位進行編碼，藉此提升銅線上的資料吞吐量。

  ## 主動電氣纜線的功能

  主動電氣纜線在銅纜兩端各配置一顆DSP，負責訊號還原與放大，使銅線互連的可用距離超越被動直連纜線（DAC）的極限。被動式DAC直接傳輸訊號、不加放大，在更高的每通道速率下訊號衰減過大，難以支援機架內及機架間的眾多連線需求。當每通道速率達到每秒100吉位元（Gbps）時，業界已普遍轉向光學收發器來應對此類連線。AEC的定位是在不必改用光纖的情況下延伸銅線的傳輸距離；邁威爾指出，光學方案的成本與功耗通常較高。

  ## 傳輸距離宣稱與主動鏈路延伸器

  邁威爾表示，其AEC在800G（每秒800吉位元）與1.6T（每秒1.6兆位元）速率下，傳輸距離均優於競爭產品，但未具體指名競爭對手。

  為進一步延伸傳輸距離，該公司提供一款可選的纜線中段元件，稱為「主動鏈路延伸器」（Active Link Extension），在纜線中點加入一個線性等化器。該等化器的功耗約為2瓦（W），纜線兩端的DSP模組各約消耗15瓦。加裝延伸器後，可使用更細的線徑並延伸纜線的最大傳輸距離。邁威爾表示，30 AWG纜線——AWG即美國線規（American Wire Gauge），為標準化的導線規格，數字越大代表線徑越細——在1.6T速率下，不加延伸器可達約4公尺，加裝後最長可達6公尺。

  更細的纜線可降低重量與佈線複雜度，並有助於改善高密度伺服器機架的氣流，該公司表示。

  ## 互通性驗證

  此次產品發布的核心要素之一，是邁威爾自建的互通性實驗室。由於AEC纜線內含韌體，需針對實際部署環境中使用的特定主機介面卡、交換器與GPU進行驗證。邁威爾表示，實驗室會針對不同廠商的商用交換器與網路介面卡（NIC）測試纜線組合，並執行通宵壓力測試、以iperf3（一款開源網路效能量測工具）進行流量測試，以及融合乙太網路上的遠端直接記憶體存取（RoCE，RDMA over Converged Ethernet）測試——RoCE是AI訓練與高效能運算叢集中常用的協定，可在網路上實現低延遲的直接記憶體存取。此外，實驗室也在不同溫度條件下進行熱測試。邁威爾表示，每條纜線在出貨前均會針對客戶的特定生產環境與使用情境預先調校。

  邁威爾表示，這種硬體、韌體與驗證一體化的模式，解決了現有供應鏈中的一個摩擦點。過去，當系統架構師採用內建邁威爾DSP的第三方纜線來建立鏈路時，若要讓鏈路順利啟用，往往需要分別與DSP供應商和纜線製造商協調。該公司表示，整合式產品將這一責任統一整合。

  ## 背景：銅線對光纖

  AEC產品線的推出，恰逢邁威爾同時積極布局光學互連市場之際。該公司近期宣布計劃與光學元件供應商Lumentum合併，因此這次進入纜線市場，是邁威爾擴展互連產品組合的舉措，而非從光纖市場撤退。邁威爾亦銷售光學元件，包括旗下的COLORZ 800產品。

  對資料中心規劃者而言，此產品主要針對「擴展型（scale-up）網路」——即連接機架內或機架間伺服器、交換器與GPU的那一層纜線。在1.6T速率下，搭載主動鏈路延伸器的銅纜最長可達6公尺，足以覆蓋機架內及相鄰機架間相當比例的連線需求，而這些連線原本可能需要改用光學模組。

  邁威爾表示，客戶可在混合廠商環境中部署其AEC，搭配第三方交換器與NIC使用；也可作為端對端邁威爾架構的一部分，整合該公司的自研XPU與交換器。
date: "2026-12-10"
source_published: "2026-12-08T21:12:59.000Z"
category: "networking"
secondary_categories: []
region: []
vendor: ["Lumentum", "Marvell"]
trust:
  score: 3
  reasoning: "Single source: Marvell is Now Selling Its Own Active Electrical Cables (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/marvell-is-now-selling-its-own-active-electrical-cables/"
    title: "Marvell is Now Selling Its Own Active Electrical Cables"
    trust: 3
    type: primary
    published_at: "2026-12-08T21:12:59.000Z"
---
