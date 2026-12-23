---
title_en: "NVIDIA, AMD and Intel introduce HPC-specific hardware at SC26, refocusing on scientific computing"
title_zh: "輝達、AMD與英特爾於SC26發表HPC專屬硬體，重返科學運算"
summary_en: "NVIDIA, AMD and Intel introduced hardware designed specifically for high-performance computing at SC26 in Chicago, marking a chipmaker shift away from AI-only product priorities, according to Intersect360 Research."
summary_zh: "輝達、AMD與英特爾在芝加哥SC26超級電腦大會上發表多款高效能運算（HPC）專屬硬體，市場研究機構Intersect360 Research指出，此舉標誌著晶片製造商在產品研發優先順序上正從純AI導向轉移，重新聚焦科學運算的獨特需求。"
body_en: |
  NVIDIA, AMD and Intel introduced hardware designed specifically for high-performance computing (HPC) at the Supercomputing Conference in Chicago, known as SC26, signaling a shift in chipmaker priorities after years in which artificial intelligence demand dominated product development, according to analysts at Intersect360 Research.

  The products announced span CPU-only rack systems, HPC-specific graphics processing units (GPUs) and processors with native 64-bit floating-point capability. The convergence of HPC and AI was a central theme of SC26, Intersect360 said in its year-end market update.

  "SC26 was the year vendors started building for HPC again, not just selling AI parts to it," said Intersect360 analyst Kevin Jackson. "NVIDIA showed a CPU-only rack and an HPC-specific GPU. Intel pitched an air-cooled FP64 GPU. That's not something I thought would happen."

  ## Why HPC and AI require different hardware

  HPC — the category of powerful computer systems used for scientific research, climate modeling, engineering simulation and similar workloads — developed much of the accelerated computing technology that underpins modern AI. But since ChatGPT launched in 2022, semiconductor manufacturers have concentrated product investment on AI hardware, leaving HPC-specific requirements lower on their roadmaps, according to Intersect360.

  The core technical divide between HPC and AI is numerical precision. AI model training and inference can operate at low precision; manufacturers have extended this as far as four-bit arithmetic, delivering large throughput gains. Scientific simulations, by contrast, advance in discrete steps, feeding each calculation's result into the next. Rounding errors compound across those steps, making native FP64 — 64-bit floating-point arithmetic, also called double-precision — a requirement for many scientific workloads.

  FP64 is "where buyers won the argument," Jackson said. "Our buyers told us that the best AI processors aren't the best for HPC, and two of the three big vendors now sell native FP64 as a feature. This is a moment for HPC we're excited to see."

  AMD researchers presented work at SC26 examining 47 workload configurations across 11 applications and benchmarks to identify when FP64 emulation — producing double-precision results by combining lower-precision operations — is effective and when scientific applications require native hardware support.

  ## NVIDIA's Vera CPU rack and Rubin HPC GPU

  NVIDIA announced the expansion of its Arm-based Vera CPU rack-scale platform at SC26. The liquid-cooled system consolidates 192 Vera processors interconnected by NVIDIA Quantum-X800 InfiniBand networking, with aggregate peak memory bandwidth exceeding 200 terabytes per second. The platform targets scientific workloads that run primarily on central processing units (CPUs), including climate modeling and molecular dynamics.

  In NVIDIA's own testing using OpenFOAM, an open-source computational fluid dynamics package, the Vera system delivered 1.9 times the performance and 2.4 times the performance per watt of x86 systems on a simulation of air flowing around a motorcycle. For the Weather Research and Forecasting model, NVIDIA projected a 60% performance improvement and a doubling of energy efficiency compared with x86 CPUs.

  NVIDIA simultaneously introduced Rubin HPC, a GPU designed for scientific simulation and data processing for science, engineering and analytics. The chip incorporates more than 50,000 CUDA cores, sparse data acceleration capabilities and seventh-generation NVLink interconnect technology.

  "NVIDIA is finally selling to HPC as HPC," Jackson said. "HPC is not an AI product from four OEMs with an HPC label on it, right? We're actually seeing … HPC as HPC."

  ## AMD's Lux supercomputer at Oak Ridge

  AMD's headline HPC development at SC26 was the opening of Lux, a supercomputer at the Department of Energy's (DOE) Oak Ridge National Laboratory in Oak Ridge, Tennessee, built by Hewlett Packard Enterprise (HPE). Lux entered the November TOP500 list of the world's most powerful supercomputers at No. 14, with a measured High Performance Linpack score of 220.79 petaflops.

  AMD describes Lux as the first dedicated AI factory supporting the DOE's Genesis Mission, the nationwide initiative to accelerate scientific discovery using AI. The system opened to scientific users during SC26.

  Each of Lux's 504 compute nodes contains two 64-core AMD EPYC 9575F CPUs and eight AMD Instinct MI355X GPUs, for a total of 4,032 GPUs. The system is divided into partitions supporting both Slurm, the workload management software familiar to traditional supercomputing environments, and Kubernetes, ubiquitous in cloud computing and AI infrastructure.

  AMD also previewed its forthcoming Instinct MI430X GPU, designed for high-precision scientific simulation and AI computing, with native FP64 performance as a prominent feature.

  On the software side, AMD introduced AMD HPC Assistant, an open-source agentic AI tool developed with Finland's CSC on the LUMI supercomputer. The software helps researchers submit jobs, profile GPU performance, monitor energy consumption and optimize the GPU portions of their applications; it is intended for deployment on Oak Ridge's Frontier supercomputer.

  ## Intel's air-cooled strategy

  Intel outlined what it described as an "open, heterogeneous and balanced" computing strategy at SC26, centered on Diamond Rapids — the forthcoming Xeon 7 processor — along with D-series GPUs and research advances in memory and photonics interconnect technologies.

  Jackson noted Intel's pitch of an air-cooled GPU with native FP64 as significant, given the industry's recent focus on liquid-cooled AI hardware. For many supercomputing centers, the timeline for accommodating liquid-cooled GPU racks depends on when funding for the necessary facility upgrades will arrive. "Air cooling is still very important for a lot of facilities," he said.

  ## What the shift means

  Intersect360 based its year-end market update in part on a survey of 37 members of the HPC-AI Leadership Organization, or HALO, conducted between June 11 and July 20, 2026. Separate quantum computing research drew responses from 56 HALO members.

  Addison Snell, CEO of Intersect360, said the conference marked a return to treating AI-for-science as a distinct computing segment with its own requirements. "What I liked about SC this year … was I felt we finally got back to AI for science as being a discrete segment that we can talk about," Snell said. "Maybe the language has changed, we used to call it HPC and now we call it AI for science, but it's effectively the same, and it contains all the same workloads."

  The renewed vendor attention carries practical implications for data center operators and supercomputing centers that have not yet installed liquid cooling infrastructure. For those facilities, hardware designed for air cooling and tuned for FP64 workloads directly addresses constraints that the AI hardware market of recent years largely bypassed.

  AMD's Instinct MI430X GPU, with its emphasis on native FP64 for scientific simulation, is on a future release schedule, and AMD HPC Assistant is planned for deployment on the Frontier supercomputer at Oak Ridge National Laboratory.
body_zh: |
  輝達（NVIDIA）、AMD與英特爾在芝加哥舉行的超級電腦大會（Supercomputing Conference，簡稱SC26）上，共同發表多款專為高效能運算（HPC）設計的硬體產品。市場研究機構Intersect360 Research的分析師指出，此舉標誌著晶片製造商在產品研發上的優先順序出現轉變——過去數年間，人工智慧需求主導了產品開發方向，如今廠商開始重新將目光投回HPC領域。

  此次發表的產品涵蓋純CPU機架系統、HPC專屬繪圖處理器（GPU），以及具備原生64位元浮點運算能力的處理器。Intersect360在其年終市場報告中指出，HPC與AI的融合是SC26的核心主題。

  Intersect360分析師Kevin Jackson表示：「SC26是廠商重新開始為HPC打造產品的一年，而不只是把AI零件賣給HPC市場。輝達展示了純CPU機架和一款HPC專屬GPU，英特爾推出了風冷FP64 GPU，這些都是我沒料到會發生的事。」

  ## HPC與AI為何需要不同硬體

  HPC是用於科學研究、氣候模擬、工程模擬等高強度計算需求的強大電腦系統類別，其所發展的加速運算技術正是現代AI的技術根基。然而，自2022年ChatGPT問世以來，半導體廠商的產品投資重心大幅轉移至AI硬體，HPC的專屬需求在各家產品藍圖上的優先順序因此降低，Intersect360指出。

  HPC與AI在技術上的核心分歧在於數值精度。AI模型的訓練與推論可在低精度下運作，廠商已將此延伸至四位元運算，帶來大幅的運算吞吐量提升。科學模擬則截然不同——其運算以離散步驟推進，每一步的計算結果都要輸入下一步。捨入誤差在各步驟間不斷累積，因此許多科學工作負載必須有原生FP64（即64位元浮點運算，又稱雙倍精度）的支援。

  Jackson說，FP64是「買家贏得論戰之處」。「我們的買家告訴我們，最好的AI處理器並不是最適合HPC的，而三大廠商中現在已有兩家將原生FP64作為賣點。這是HPC令人振奮的時刻。」

  AMD研究人員在SC26上發表了一項研究成果，針對11個應用程式與效能基準測試中的47種工作負載配置進行分析，以判斷FP64模擬（即透過組合低精度運算產生雙倍精度結果）在何種情況下有效，以及科學應用何時需要原生硬體支援。

  ## 輝達的Vera CPU機架與Rubin HPC GPU

  輝達在SC26上宣布擴展其基於Arm架構的Vera CPU機架規模平台。這套液冷系統整合了192顆Vera處理器，透過NVIDIA Quantum-X800 InfiniBand網路互連，整體峰值記憶體頻寬超過每秒200 TB。該平台針對主要在中央處理器（CPU）上執行的科學工作負載，包括氣候模擬與分子動力學等應用。

  在輝達自行進行的測試中，使用開源計算流體力學套件OpenFOAM模擬空氣繞流摩托車的情境，Vera系統展現出x86系統1.9倍的效能，以及2.4倍的每瓦效能。在氣象研究與預報（WRF）模型方面，輝達預估相較於x86 CPU，效能可提升60%，能源效率更可提高一倍。

  輝達同時發表了Rubin HPC，這是一款專為科學模擬、科學與工程資料處理及分析運算而設計的GPU。該晶片整合了逾50,000個CUDA核心、稀疏資料加速功能，以及第七代NVLink互連技術。

  Jackson表示：「輝達終於開始把HPC當HPC來賣了。HPC不是貼上HPC標籤的AI產品，對吧？我們現在真的看到了……HPC就是HPC。」

  ## AMD的Lux超級電腦落腳橡樹嶺

  AMD在SC26上最受矚目的HPC進展，是由惠普企業（HPE）打造、位於田納西州橡樹嶺美國能源部（DOE）橡樹嶺國家實驗室的超級電腦Lux正式啟用。Lux以220.79 Petaflops的High Performance Linpack（HPL）實測成績，名列11月份全球最強超級電腦TOP500排行榜第14名。

  AMD將Lux定位為支援能源部「Genesis Mission」的首座專屬AI工廠——該計畫是一項透過AI加速科學發現的全國性倡議。系統於SC26期間正式對科學用戶開放。

  Lux共有504個運算節點，每個節點配備兩顆64核AMD EPYC 9575F CPU與八張AMD Instinct MI355X GPU，合計共4,032張GPU。系統劃分為多個分區，同時支援傳統超級運算環境常用的工作負載管理軟體Slurm，以及雲端運算與AI基礎設施中廣泛使用的Kubernetes。

  AMD亦預告了即將推出的Instinct MI430X GPU，該款GPU專為高精度科學模擬與AI運算設計，以原生FP64效能作為主要賣點。

  在軟體方面，AMD發表了AMD HPC Assistant——這是一款與芬蘭CSC合作在LUMI超級電腦上開發的開源自主型AI工具。該軟體協助研究人員提交運算任務、分析GPU效能、監控能源消耗，並優化應用程式中的GPU運算部分；目標是部署於橡樹嶺的Frontier超級電腦上。

  ## 英特爾的風冷策略

  英特爾在SC26上闡述了其所謂「開放、異質且均衡」的運算策略，核心為即將推出的Xeon 7處理器Diamond Rapids，以及D系列GPU，並展示了記憶體與光子互連技術的最新研究進展。

  Jackson指出，在業界近期高度聚焦於液冷AI硬體之際，英特爾力推原生FP64風冷GPU意義重大。對許多超級電腦中心而言，能夠裝設液冷GPU機架的時程，取決於設施升級所需資金的到位時間。「風冷對許多設施來說仍然非常重要，」他說。

  ## 這波轉變意味著什麼

  Intersect360的年終市場報告，部分依據對「HPC-AI領導組織」（HALO）37名成員進行的調查，調查時間為2026年6月11日至7月20日。另一項量子運算專項研究則收到56名HALO成員的回覆。

  Intersect360執行長Addison Snell表示，此次大會標誌著業界重新將「科學用AI」視為具有獨特需求的獨立運算領域。「我喜歡今年SC的一點，是我感覺我們終於回到了把科學用AI當作一個可以明確討論的獨立細分市場，」Snell說，「語言也許變了，我們以前叫它HPC，現在叫它科學用AI，但本質上是一樣的，包含的工作負載也都相同。」

  廠商重燃的關注具有實際意涵，尤其對尚未建置液冷基礎設施的資料中心業者及超級電腦中心而言更是如此。對這些設施來說，專為風冷設計、並針對FP64工作負載調校的硬體，直接回應了近年AI硬體市場大多忽視的限制條件。

  AMD的Instinct MI430X GPU以原生FP64科學模擬運算為主打，目前已列入未來發布時程，AMD HPC Assistant則計畫部署於橡樹嶺國家實驗室的Frontier超級電腦上。
date: "2026-12-24"
source_published: "2026-12-23T17:28:12.690Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["AMD", "Intel", "Nvidia"]
trust:
  score: 3
  reasoning: "Single source: After Years of AI Dominance, NVIDIA, AMD and Intel Turn Their Attention Back to Supercomputing (trust 3/5)."
sources:
  - url: "https://www.datacenterfrontier.com/frontier-computing/article/55426750/after-years-of-ai-dominance-nvidia-amd-and-intel-turn-their-attention-back-to-supercomputing"
    title: "After Years of AI Dominance, NVIDIA, AMD and Intel Turn Their Attention Back to Supercomputing"
    trust: 3
    type: primary
    published_at: "2026-12-23T17:28:12.690Z"
---
