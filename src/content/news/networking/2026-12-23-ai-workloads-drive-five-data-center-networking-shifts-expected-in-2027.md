---
title_en: "AI Workloads Drive Five Data Center Networking Shifts Expected in 2027"
title_zh: "AI工作負載催生2027年資料中心網路五大轉變"
summary_en: "AI-driven bandwidth and latency demands are pushing data center operators to rethink network architecture across five areas in 2027, from wider SmartNIC deployment and early 1.6-terabit Ethernet rollouts to energy-efficient optics, a more diverse fabric mix, and new network-isolation designs for AI workload control."
summary_zh: "AI驅動的頻寬與延遲需求，正迫使資料中心業者從五大面向重新審視網路架構，涵蓋SmartNIC廣泛部署、1.6太位元乙太網路初期推出、節能光學技術、更多元的網路架構組合，以及專為AI工作負載控制設計的網路隔離方案。預計上述轉型將在2027年加速落地。"
body_en: |
  AI-driven bandwidth and latency demands are pushing data center operators to rethink network architecture across five areas in 2027: wider deployment of SmartNICs, the early rollout of 1.6-terabit-per-second Ethernet, energy-efficient optical technologies, a more varied mix of InfiniBand and Ethernet fabrics, and new network-isolation designs for AI workload control, according to Data Center Knowledge.

  ## SmartNICs take on more infrastructure work

  SmartNICs are network interface cards that include onboard processing capabilities, allowing them to offload packet processing, security, and other network functions from the host CPU (central processing unit, the main compute chip in a server). The concept predates AI, but Data Center Knowledge said the demand environment is changing because AI environments require every available unit of CPU capacity for model training and inference. By moving those secondary tasks off the host processor, SmartNICs can reduce latency and ease congestion in environments with heavy east-west traffic, the server-to-server data flows that dominate AI cluster communication. Data Center Knowledge said SmartNICs are poised to become more prominent in hyperscale and AI-focused deployments in 2027.

  ## 1.6T Ethernet advances toward production

  The data center networking industry moved from 400-gigabit-per-second (400G) Ethernet links to 800G over the past several years. Now, according to Data Center Knowledge, attention is turning to 1.6T Ethernet, links capable of carrying 1.6 terabits (1,600 gigabits) of data per second. The technology remains in early adoption, but Data Center Knowledge said momentum is building as operators plan for the bandwidth requirements of larger AI clusters and more data-intensive workloads, and that the shift from roadmap to rollout is expected to accelerate through 2027.

  ## Energy-efficient optical networking moves closer to deployment

  Networking infrastructure does not consume as much power as CPUs or GPUs (graphics processing units repurposed for AI computation), but it represents a meaningful share of data center power draw at scale. Data Center Knowledge cited co-packaged optics and silicon photonics as technologies drawing operator interest. Co-packaged optics integrates optical components directly alongside switching chips, reducing the distance electrical signals travel before conversion to light pulses; silicon photonics uses standard semiconductor manufacturing to build optical components on silicon chips. Both promise to move data at higher speeds with better energy efficiency than conventional approaches at the highest performance tiers, Data Center Knowledge said. Both have been under discussion for years; the publication said they are now moving closer to production deployment, and that more operators may begin treating energy-efficient networking as a necessary infrastructure requirement rather than an experimental idea in 2027.

  ## InfiniBand and RDMA join Ethernet in a more varied fabric mix

  Ethernet has been a standard data center interconnect for roughly half a century and remains dominant. AI training workloads, however, are prompting architects to consider additional approaches. Data Center Knowledge said InfiniBand, a networking standard developed for high-performance computing that offers low latency and high throughput, remains attractive for some AI training environments. Alongside it, RoCEv2 (RDMA over Converged Ethernet, version 2) is extending RDMA (Remote Direct Memory Access, a technique that lets servers exchange data without consuming CPU cycles for each transfer) across standard Ethernet networks. The outcome, Data Center Knowledge said, is not a replacement of Ethernet but a more varied landscape in which operators tailor the network fabric and transport protocol to the requirements of specific workloads rather than applying a single design across the entire infrastructure.

  ## Network isolation gains traction as AI governance pressure grows

  Concerns about AI governance and operational control are bringing new scrutiny to how AI workloads connect inside the data center. Data Center Knowledge said operators are increasingly likely to invest in network-level isolation rather than a single centralized control mechanism. Options include dedicated fabrics for specific AI workloads, tighter segmentation between training and inference environments, or more granular controls that allow operators to disconnect specific services and traffic flows when necessary. Such designs do not enable an entire distributed AI system to be shut down instantly, but they make workloads easier to contain, manage, and troubleshoot, the publication said. Data Center Knowledge noted that few operators have fully implemented this kind of architecture so far, but that it could become a more common design priority in 2027 as AI risk management practices mature.

  ## What it means for the industry

  Data Center Knowledge described networking as becoming one of the most consequential layers of digital infrastructure strategy as AI continues to place new demands on bandwidth, latency, efficiency, and control. Taken together, the five trends suggest that 2027 will see operators move from evaluating next-generation networking technologies to deploying them in production environments, with AI workload requirements driving the pace of adoption across each area.
body_zh: |
  AI驅動的頻寬與延遲需求，正迫使資料中心業者從五大面向重新審視網路架構：SmartNIC的廣泛部署、每秒1.6太位元乙太網路的初期推出、節能光學技術、InfiniBand與乙太網路架構更多元化的混搭，以及專為AI工作負載控制所設計的網路隔離方案。上述趨勢由《Data Center Knowledge》整理報導。

  ## SmartNIC承擔更多基礎設施工作

  SmartNIC是一種內建運算能力的網路介面卡，能夠將封包處理、資安防護及其他網路功能從主機CPU（中央處理器，即伺服器中負責主要運算的晶片）身上卸載下來。這一概念早於AI時代便已存在，但《Data Center Knowledge》指出，當前的需求環境正在改變——AI環境需要將每一個可用的CPU資源全數用於模型訓練與推論。透過將這些次要任務從主處理器移出，SmartNIC能在東西向流量（即主導AI叢集通訊的伺服器對伺服器資料流）繁重的環境中降低延遲、緩解壅塞。《Data Center Knowledge》表示，SmartNIC有望在2027年的超大規模與AI導向部署場景中扮演更吃重的角色。

  ## 1.6T乙太網路邁向正式部署

  資料中心網路產業過去數年間已從每秒400吉位元（400G）乙太網路鏈路演進至800G。現在，根據《Data Center Knowledge》的報導，業界目光正轉向1.6T乙太網路——即每秒可傳輸1.6太位元（1,600吉位元）資料的鏈路。這項技術目前仍處於早期導入階段，但《Data Center Knowledge》指出，隨著業者為更大規模AI叢集及資料密集型工作負載預先規劃頻寬需求，1.6T的發展動能正持續積累，從路線圖走向實際部署的進程預計將在2027年加速推進。

  ## 節能光學網路加速落地

  相較於CPU或GPU（即為AI運算而重新用途化的繪圖處理器），網路基礎設施的耗電量雖然較低，但在大規模部署情況下，它仍占資料中心整體用電的相當比例。《Data Center Knowledge》點名共封裝光學元件（co-packaged optics）與矽光子技術（silicon photonics）為當前備受業者關注的兩大技術。共封裝光學元件將光學組件直接整合於交換晶片旁側，藉此縮短電訊號在轉換為光脈衝前的傳輸距離；矽光子技術則是以標準半導體製程在矽晶片上建構光學元件。《Data Center Knowledge》表示，兩者均承諾在最高效能層級以比傳統方式更高的速率傳輸資料，同時帶來更佳的能源效率。這兩項技術雖已被討論多年，但該媒體指出，它們如今正愈來愈接近正式生產部署；2027年，更多業者或將開始把節能網路視為必要的基礎設施需求，而非實驗性概念。

  ## InfiniBand與RDMA加入，乙太網路架構趨於多元

  乙太網路作為資料中心標準互連方案已有約半世紀的歷史，至今仍占主導地位。然而，AI訓練工作負載正促使架構師考慮引入更多方案。《Data Center Knowledge》指出，InfiniBand——一種為高效能運算所開發、以低延遲與高吞吐量著稱的網路標準——在部分AI訓練環境中仍具有相當吸引力。與此同時，RoCEv2（RDMA over Converged Ethernet 第二版）正將RDMA（遠端直接記憶體存取，一種讓伺服器無需為每次傳輸消耗CPU週期即可直接交換資料的技術）延伸至標準乙太網路上。《Data Center Knowledge》表示，結果並非以新技術取代乙太網路，而是形成一個更多元的格局——業者根據特定工作負載的需求量身打造網路架構與傳輸協定，而非對整體基礎設施套用單一設計。

  ## 網路隔離受到重視，AI治理壓力升溫

  圍繞AI治理與操作控制的疑慮，正為AI工作負載在資料中心內部的連線方式帶來新一輪審視。《Data Center Knowledge》表示，業者愈來愈傾向於投資網路層級的隔離機制，而非依賴單一的集中式控制方案。可選方向包括：為特定AI工作負載建立專用網路架構、在訓練與推論環境之間實施更嚴格的分隔，或採用更細粒度的控制機制，讓業者在必要時得以切斷特定服務與流量路徑。這類設計雖然無法讓整個分散式AI系統瞬間完全關閉，但能讓工作負載更易於控管、管理與排障，該媒體表示。《Data Center Knowledge》亦指出，目前已全面落實此類架構的業者為數不多，但隨著AI風險管理實踐日趨成熟，這一設計思路有望在2027年成為更普遍的優先考量。

  ## 對產業的意義

  《Data Center Knowledge》表示，隨著AI持續對頻寬、延遲、效率與控制能力提出新要求，網路正成為數位基礎設施策略中舉足輕重的一環。綜觀這五大趨勢可以看出，2027年業者將從評估次世代網路技術，邁向在正式生產環境中實際部署，而AI工作負載的需求將是推動各領域採用步伐加快的核心動力。
date: "2026-12-23"
source_published: "2026-12-21T18:53:30.000Z"
category: "networking"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: 5 Data Center Networking Trends to Watch in 2027 (trust 3/5)."
sources:
  - url: "https://www.datacenterknowledge.com/networking/5-data-center-networking-trends-to-watch-in-2027"
    title: "5 Data Center Networking Trends to Watch in 2027"
    trust: 3
    type: primary
    published_at: "2026-12-21T18:53:30.000Z"
---
