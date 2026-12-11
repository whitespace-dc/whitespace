---
title_en: "Wasabi launches Edge beta to cache cloud data near AI compute"
title_zh: "Wasabi Edge 測試版上線，快取雲端資料加速 AI 工作負載"
summary_en: "Wasabi has released a public beta of Wasabi Edge, software that caches cloud-stored data on local infrastructure to reduce latency and transfer costs for AI and data-intensive workloads. The launch coincides with the debut of Wasabi Innovation Labs, a new developer program offering early access to the product alongside direct collaboration with Wasabi engineers."
summary_zh: "Wasabi 日前釋出 Wasabi Edge 公開測試版，這款軟體可將雲端儲存的資料快取至本地端基礎設施，以降低 AI 及資料密集型工作負載跨分散式運算環境執行時的延遲與傳輸成本。同步揭幕的 Wasabi Innovation Labs 開發者計畫，提供早期使用資格，並讓參與者得以直接與 Wasabi 工程師協作，共同形塑產品未來走向。"
body_en: |
  Wasabi has released a public beta of Wasabi Edge, software that caches cloud-stored data on local infrastructure to cut the latency and transfer costs that slow AI workloads running across distributed compute environments.

  The product is available at no additional charge to existing Wasabi Hot Cloud Storage subscribers, with standard storage fees still applying. It launches alongside Wasabi Innovation Labs, a new developer program the company is using to sign up early testers and shape future product development.

  ## How the cache layer works

  Wasabi Edge runs on existing Linux-based machines and deploys wherever compute is located, including alongside GPU clusters or at remote sites. Rather than routing every data request to cloud storage, applications call a local Wasabi Edge instance that serves cached or prefetched data. The cloud remains the system of record; data written at the edge is streamed back to Wasabi's cloud as available bandwidth allows.

  Retrieved data can be shared across multiple nodes in distributed deployments, reducing repeated cloud requests in multi-system environments. The software is designed to work alongside existing file systems that handle S3-compatible object storage near GPU resources.

  A cloud-hosted Wasabi Edge Manager dashboard provides centralised management across multiple deployment sites. The company said supported use cases include distributed AI inference, media production workflows, disaster recovery preparation, and cloud-connected physical security systems.

  ## Cost and performance pressures

  Vilas Belagodu, Vice President of AI Strategy and Field CTO at Wasabi, described the product as resolving a persistent infrastructure conflict. "Organisations have long had to choose between the cost and scalability of cloud storage and the performance of keeping data close to their applications," Belagodu said. "Wasabi Edge brings the two together, giving customers fast access to their data wherever their workloads run, without the cost and complexity of moving or replicating it."

  Wasabi cited survey data from 451 Research by S&P Global to characterise the commercial pressure behind that trade-off. Rich Karpinski, Principal Analyst at 451 Research by S&P Global, said egress and transport fees are the most commonly cited reasons organisations shift workloads toward edge infrastructure. "When respondents select the two most decisive edge-versus-cloud factors, 42% cite cloud data transport or egress fees, and 40% cite predictable edge costs versus variable cloud API or inference costs," Karpinski said.

  Wasabi said customers using its hot cloud storage tier can read data without egress charges, a factor it positioned as relevant to organisations weighing the total cost of hybrid AI architectures.

  ## Developer program and early users

  Wasabi Innovation Labs, launching in parallel with the beta, targets developers, technical founders, and engineering teams building AI-native and data-intensive applications. Participants receive early access to Wasabi Edge and the company's implementation of Model Context Protocol (MCP), an emerging standard for connecting AI models to external data sources, as well as direct collaboration with Wasabi engineers.

  The Boston Red Sox is among the early reference users. Randy George, Senior Vice President of Technology at the club, said large-volume data access has become a constraint on the organisation's AI work. "Fast access to large volumes of data is becoming critical to our AI workflows," George said. "Technologies like Wasabi Edge have tremendous potential to bring data closer to compute, accelerate AI training and analysis, and enable new capabilities for our team."

  ## Industry significance

  The release reflects intensifying competition among storage and infrastructure vendors seeking to position their products where cloud economics and AI compute demands meet. As training and inference workloads require access to larger datasets, vendors are competing to reduce the friction of placing data near compute without requiring organisations to fully replicate repositories at remote or on-premises sites. Wasabi's approach uses selective caching and prefetching to address that constraint rather than wholesale data replication.

  Access to Wasabi Innovation Labs and the Wasabi Edge beta is available now.
body_zh: |
  Wasabi 日前釋出 Wasabi Edge 公開測試版，這款軟體能將儲存於雲端的資料快取至本地端基礎設施，藉此削減 AI 工作負載在跨分散式運算環境執行時所面臨的延遲與傳輸成本。對於現有的 Wasabi Hot Cloud Storage 訂閱用戶，Wasabi Edge 不另行收費，原有的標準儲存費用照舊適用。產品上線的同時，Wasabi Innovation Labs 也正式成立——這是一個全新的開發者計畫，Wasabi 透過它招募早期測試者，並藉此塑造未來的產品發展方向。

  ## 快取層運作原理

  Wasabi Edge 可在現有的 Linux 主機上執行，部署位置彈性，可緊鄰 GPU 叢集或在遠端站點就地部署。應用程式不再每次都直接向雲端儲存發出資料請求，而是呼叫本地端的 Wasabi Edge 實例，由其提供已快取或預先取回的資料。雲端仍為主要的資料記錄系統；在邊緣端寫入的資料，會在頻寬允許時串流回傳至 Wasabi 雲端。

  取回的資料可在分散式部署中跨多個節點共享，有效減少多系統環境下重複向雲端發出的請求。這套軟體的設計可與現有檔案系統協同運作，管理位於 GPU 資源附近、相容於 S3 規範的物件儲存。

  雲端托管的 Wasabi Edge Manager 儀表板提供集中管理功能，可統一管轄多個部署站點。Wasabi 表示，支援的應用場景涵蓋分散式 AI 推論、媒體製作工作流程、災難復原準備，以及雲端連線實體安全系統。

  ## 成本與效能的兩難

  Wasabi AI 策略副總裁暨現場技術長（Field CTO）Vilas Belagodu 形容，這項產品解決了長期存在的基礎設施矛盾。「企業組織長久以來必須在雲端儲存的成本效益與擴展彈性，以及將資料貼近應用程式的效能表現之間做出取捨，」Belagodu 說道。「Wasabi Edge 將兩者融為一體，讓客戶無論工作負載在何處執行，都能快速存取資料，同時無需承擔移動或複製資料所帶來的成本與複雜性。」

  Wasabi 引用了 S&P Global 旗下 451 Research 的調查資料，說明這一取捨背後的商業壓力。451 Research by S&P Global 首席分析師 Rich Karpinski 指出，出口費（egress fee）與資料傳輸費是企業將工作負載轉移至邊緣基礎設施最常被提及的原因。「當受訪者被要求選出影響邊緣與雲端決策最關鍵的兩大因素時，42% 的人點名雲端資料傳輸或出口費用，40% 的人則認為邊緣成本的可預測性優於雲端 API 或推論成本的浮動性，」Karpinski 說。

  Wasabi 表示，使用其熱雲端儲存方案的客戶讀取資料無需支付出口費，並將這一特點定位為企業組織在評估混合式 AI 架構整體成本時不可忽視的考量。

  ## 開發者計畫與早期使用者

  與測試版同步推出的 Wasabi Innovation Labs，鎖定正在打造原生 AI 及資料密集型應用程式的開發者、技術創業者及工程團隊。參與者可提前使用 Wasabi Edge，以及 Wasabi 自行實作的模型情境協定（Model Context Protocol，MCP）——一套將 AI 模型連接至外部資料來源的新興標準——同時還能直接與 Wasabi 工程師協作。

  波士頓紅襪隊（Boston Red Sox）是早期參考用戶之一。該球團技術資深副總裁 Randy George 表示，大量資料的存取已成為組織 AI 工作的制約因素。「快速存取大規模資料，正在成為我們 AI 工作流程的關鍵，」George 說。「Wasabi Edge 這類技術在將資料帶到運算資源旁邊、加速 AI 訓練與分析，以及為我們團隊開啟新能力方面，潛力不可限量。」

  ## 產業意義

  此次發布折射出儲存與基礎設施廠商之間競爭日趨白熱化的態勢——各家廠商爭相在雲端經濟效益與 AI 運算需求交會的市場卡位。隨著訓練與推論工作負載所需存取的資料集規模持續擴大，廠商們競相降低將資料置於運算資源旁側的阻力，同時又不要求企業組織在遠端或地端站點全量複製儲存庫。Wasabi 的做法，是透過選擇性快取與預先取回（prefetching）來應對這一挑戰，而非全面複製資料。

  Wasabi Innovation Labs 與 Wasabi Edge 測試版現已開放申請。
date: "2026-12-12"
source_published: "2026-12-11T09:30:00.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: Wasabi launches Edge beta for AI data access (trust 3/5)."
sources:
  - url: "https://datacenternews.asia/story/wasabi-launches-edge-beta-for-ai-data-access"
    title: "Wasabi launches Edge beta for AI data access"
    trust: 3
    type: primary
    published_at: "2026-12-11T09:30:00.000Z"
---
