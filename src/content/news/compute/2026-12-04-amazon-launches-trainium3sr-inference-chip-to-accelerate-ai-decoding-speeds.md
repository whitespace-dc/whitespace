---
title_en: "Amazon launches Trainium3SR inference chip to accelerate AI decoding speeds"
title_zh: "亞馬遜推出 Trainium3SR 推論晶片　AI 解碼速度大幅提升"
summary_en: "Amazon has introduced Trainium3SR, a split-chip AI inference system pairing its Trainium3 processor with a new SRAM-based chip that the company says raises output speeds from roughly 400 to 2,200 tokens per second on its Ergo model. The launch arrived alongside updated Trainium4 performance targets, six new Graviton5 instances, and the introduction of Nitro v7."
summary_zh: "亞馬遜發表分體架構 AI 推論系統 Trainium3SR，將 Trainium3 處理器與全新 SRAM 晶片搭配，使自研 Ergo 模型的輸出速度從每秒逾 400 個 token 大幅躍升至 2,200 個；公司同步揭露 Trainium4 上修後的效能目標，並推出六款新 Graviton5 執行個體與 Nitro v7。"
body_en: |
  Amazon has launched Trainium3SR, an AI inference system that pairs its existing Trainium3 chip with a new SRAM-based chip to address a memory bottleneck that limits how quickly AI models produce responses. The company said the system is available in limited preview, with plans to expand capacity and optimize additional models for it in the coming months.

  The system divides AI model inference into two stages handled by separate chips. Trainium3 manages the prefill stage, in which the chip processes an incoming user prompt. The new SRAM-based chip handles the decode stage, in which the model generates output one token at a time. During decoding, the chip repeatedly reads model weights from memory, and the rate of that data movement can constrain response speed. Using SRAM — static random-access memory, a faster but denser storage medium — for the decode stage is intended to relieve that constraint.

  Amazon's internally developed Ergo model demonstrates the performance difference. Running on Trainium3 alone, Ergo produces more than 400 output tokens per second. With Trainium3SR, that figure reaches up to 2,200 tokens per second, the company said.

  ## Trainium4 performance targets revised upward

  Amazon also updated its roadmap for Trainium4, the next generation of its AI chip, disclosing that it has raised its performance targets. Trainium4 is now on track to deliver 10 times the compute of Trainium3, five times the memory bandwidth, and twice the memory capacity. Those figures exceed the company's earlier targets of at least six times the compute and four times the memory bandwidth. Trainium4 is intended to handle both training and inference workloads.

  Trainium4 includes a quantization technique Amazon calls Computed Permutation Trellis Coding, or CPTC. Quantization is a process of reducing the numerical precision of model data to lower memory and compute requirements. Amazon said CPTC offers higher precision than standard reduced-precision data types and reduces the key-value cache — the portion of memory that stores a model's working context during a conversation — by 3.5 times while maintaining model quality. A smaller key-value cache allows more simultaneous users to be served on the same hardware, which Amazon said would reduce inference costs.

  Amazon said its engineers used AI agents in Trainium4's circuit design process. The agents ran hundreds of experiments in parallel alongside standard engineering tools and completed in approximately one week work that had previously taken months, producing a circuit that was nearly 30 percent more energy efficient, the company said.

  ## Commercial scale

  The announcements come as Amazon's custom silicon business has grown substantially. Amazon said its portfolio of Trainium, Graviton, and Nitro products exceeded a $25 billion annual revenue run rate in the second quarter of 2026 and continued to grow at triple-digit year-on-year rates in the third quarter.

  Trainium already carries the majority of traffic on Amazon Bedrock, Amazon's managed AI model service, and nearly 80 percent of Fortune 100 companies use Trainium through Bedrock, the company said. Anthropic's Claude AI models run on more than one million Trainium2 chips, while OpenAI has committed to two gigawatts — equivalent to a large-scale power commitment for AI infrastructure — of Trainium capacity beginning in 2027, according to Amazon.

  Amazon also cited use of Trainium3 in physical AI applications. RunwayML used Trainium3 to build its Praxis-1 world action model and reduced robot response wait times to 104 milliseconds. Odyssey achieved more than 85 percent model flop utilization — a measure of how efficiently a chip's theoretical compute capacity is being used — in portions of its Odyssey-3 model and improved price-performance by 3.5 times through low-precision data support.

  ## Graviton5 and Nitro v7

  Alongside the Trainium announcements, Amazon launched six new Graviton5 instances and introduced Nitro v7. Graviton is Amazon's line of Arm-based processors for general cloud computing workloads; Nitro is the underlying system of hardware and software that underpins Amazon EC2 virtual machines and handles networking and security isolation.

  One new instance, designated C9gn, combines Graviton5 with Nitro v7 and delivers up to 600 gigabits per second of networking for general computing workloads. Other new instances provide up to 120 terabytes of local storage or up to three terabytes of memory, targeting databases, data warehousing, vector search, and chip design workloads.

  Nitro v7 delivers up to 1.6 terabits per second of bandwidth per card, four times the previous generation, and provides ten times the message rate, Amazon said. It operates over the fifth generation of Elastic Fabric Adapter, the encrypted high-speed network used to connect large clusters of AI chips.

  More than 180,000 customers use Graviton, including over 98 percent of the top 1,000 Amazon EC2 customers. Amazon said Graviton has saved customers approximately $11.8 billion since its launch in 2018. Every EC2 instance launched in the past decade has run on the Nitro System, the company said, and on Graviton5-based instances Amazon deploys the Nitro Isolation Engine with formal verification — a mathematical method of confirming security properties — to ensure customer data cannot be read or modified by unauthorized entities.

  ## What it means

  The Trainium3SR architecture reflects a broader industry challenge: as AI models grow larger and inference demand increases, memory bandwidth during the decode stage has become a primary constraint on throughput and cost. Splitting prefill and decode across chips optimized for each task represents a hardware-level response to that bottleneck, one that Amazon is making available initially to Bedrock customers through a limited preview while it scales capacity.

  Amazon said it manufactures more than 50,000 server racks per week and installs an AI chip approximately every 14 seconds. The company plans to expand Trainium3SR capacity over the coming months and optimize additional models on Bedrock for the system, including those from partner model providers.
body_zh: |
  亞馬遜推出 AI 推論系統 Trainium3SR，將現有 Trainium3 晶片與全新 SRAM 晶片搭配，以解決限制 AI 模型回應速度的記憶體頻寬瓶頸。該公司表示，系統目前以有限預覽形式開放，並計畫在未來數月擴大產能，同時為更多模型進行最佳化調校。

  此系統將 AI 模型推論拆分為兩個階段，由不同晶片分別處理。Trainium3 負責預填（prefill）階段，處理使用者輸入的提示；新款 SRAM 晶片則負責解碼（decode）階段，逐一生成輸出的 token。解碼過程中，晶片需反覆從記憶體讀取模型權重，資料搬移的速率往往成為回應速度的瓶頸。針對解碼階段採用 SRAM——靜態隨機存取記憶體，一種速度更快但密度更高的儲存媒介——正是為了突破這項限制。

  亞馬遜自研的 Ergo 模型清楚呈現出這項效能差異。單獨使用 Trainium3 時，Ergo 每秒可產生逾 400 個輸出 token；搭配 Trainium3SR 後，這個數字最高可達每秒 2,200 個 token。

  ## Trainium4 效能目標上修

  亞馬遜同步更新了下一代 AI 晶片 Trainium4 的技術藍圖，宣布已上調效能目標。Trainium4 現預計提供相當於 Trainium3 十倍的運算效能、五倍的記憶體頻寬，以及兩倍的記憶體容量，超越先前至少六倍運算效能與四倍記憶體頻寬的既有目標。Trainium4 設計上兼顧訓練與推論兩類工作負載。

  Trainium4 內建一項亞馬遜稱為「Computed Permutation Trellis Coding」（CPTC）的量化技術。量化是一種降低模型資料數值精度、以減少記憶體與運算需求的程序。亞馬遜表示，CPTC 的精度高於標準低精度資料類型，並可在維持模型品質的前提下，將鍵值快取（key-value cache）——模型在對話過程中儲存工作脈絡的記憶體區塊——縮減 3.5 倍。更小的鍵值快取意味著同一套硬體可同時服務更多使用者，亞馬遜表示這將有助於降低推論成本。

  亞馬遜指出，工程師在 Trainium4 的電路設計過程中引入 AI 代理程式。這些代理程式與標準工程工具並行執行數百項實驗，在約一週內完成了過去需要數月才能達成的工作，最終設計出的電路能效提升近 30%。

  ## 商業規模

  以上公告正值亞馬遜自製晶片業務大幅成長之際。亞馬遜表示，其 Trainium、Graviton 與 Nitro 產品組合在 2026 年第二季的年化營收已突破 250 億美元，並在第三季持續以三位數的年增率成長。

  Trainium 目前承載亞馬遜 Bedrock（亞馬遜代管 AI 模型服務）的大部分流量，財星百大企業中近八成透過 Bedrock 使用 Trainium。Anthropic 旗下 Claude AI 模型在逾百萬顆 Trainium2 晶片上運行；OpenAI 則承諾自 2027 年起使用相當於 2 吉瓦電力規模的 Trainium 產能——堪比大型 AI 基礎設施的能源承諾。

  亞馬遜亦列舉了 Trainium3 在實體 AI 應用上的案例。RunwayML 使用 Trainium3 建構其 Praxis-1 世界動作模型，將機器人的回應等待時間縮短至 104 毫秒。Odyssey 在 Odyssey-3 模型的部分環節中達到逾 85% 的模型浮點運算利用率（衡量晶片理論運算效能實際使用效率的指標），並透過低精度資料支援，將性價比提升 3.5 倍。

  ## Graviton5 與 Nitro v7

  亞馬遜在 Trainium 相關公告之外，同步推出六款新 Graviton5 執行個體，並發表 Nitro v7。Graviton 是亞馬遜針對一般雲端運算工作負載推出的 Arm 架構處理器系列；Nitro 則是支撐亞馬遜 EC2 虛擬機器、負責網路與安全隔離的底層軟硬體系統。

  其中一款新執行個體代號 C9gn，結合 Graviton5 與 Nitro v7，可為一般運算工作負載提供每秒高達 600 Gb 的網路傳輸速率。其他新款執行個體則分別提供最高 120 TB 的本地儲存空間或最高 3 TB 的記憶體，針對資料庫、資料倉儲、向量搜尋與晶片設計等工作負載而設計。

  Nitro v7 每張介面卡可提供每秒高達 1.6 Tb 的頻寬，為上一代的四倍，訊息傳輸速率亦提升十倍。它透過第五代彈性光纖介面卡（Elastic Fabric Adapter）運作，這是用於連接大規模 AI 晶片叢集的加密高速網路。

  逾 18 萬名客戶使用 Graviton，其中包括 EC2 前一千大客戶中超過 98% 的比例。亞馬遜表示，Graviton 自 2018 年推出以來，已為客戶累計節省約 118 億美元。過去十年間啟動的每一個 EC2 執行個體均運行於 Nitro 系統之上；在 Graviton5 執行個體上，亞馬遜部署搭載形式驗證（formal verification）技術的 Nitro 隔離引擎——這是一種以數學方法確認安全屬性的技術——以確保客戶資料不被未授權實體讀取或竄改。

  ## 市場意義

  Trainium3SR 的架構設計，折射出業界一個更宏觀的挑戰：隨著 AI 模型規模持續擴大、推論需求不斷攀升，解碼階段的記憶體頻寬已成為制約吞吐量與成本的首要瓶頸。將預填與解碼分拆至針對各自任務最佳化的晶片，代表業界在硬體層面對此瓶頸的一種回應；亞馬遜目前透過有限預覽向 Bedrock 客戶提供這項服務，同時持續擴大產能。

  亞馬遜表示，其每週生產逾五萬個伺服器機架，每約 14 秒便完成一顆 AI 晶片的安裝。該公司計畫在未來數月擴大 Trainium3SR 產能，並為 Bedrock 上的更多模型進行最佳化——包括合作夥伴所提供的模型。
date: "2026-12-04"
source_published: "2026-12-03T04:22:00.000Z"
category: "compute"
secondary_categories: []
updates: "compute/2026-11-14-amazon-custom-chip-revenue-tops-25bn-as-hyperscalers-and-startups-accelerate-asi"
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: Amazon unveils Trainium3SR for faster AI inference (trust 3/5)."
sources:
  - url: "https://datacenternews.asia/story/amazon-unveils-trainium3sr-for-faster-ai-inference"
    title: "Amazon unveils Trainium3SR for faster AI inference"
    trust: 3
    type: primary
    published_at: "2026-12-03T04:22:00.000Z"
---
