---
title_en: "AWS makes Nvidia Vera Rubin EC2 instances generally available"
title_zh: "AWS 正式開放輝達 Vera Rubin EC2 執行個體"
summary_en: "Amazon Web Services has opened general access to EC2 instances and UltraServers built on Nvidia's Vera Rubin GPU platform, targeting large-scale AI training, inference, and agentic workloads. The launch extends a broader AWS-Nvidia partnership that includes a commitment to deploy two million additional Nvidia GPUs on AWS infrastructure in 2027 and 2028."
summary_zh: "Amazon Web Services 正式開放以輝達 Vera Rubin GPU 平台為基礎的 EC2 執行個體與 UltraServer，專為大規模 AI 訓練、推論及代理人工作負載而設計。此次發布是兩家公司深化合作的最新里程碑，雙方並承諾於 2027 至 2028 年在 AWS 基礎設施部署額外兩百萬顆輝達 GPU。"
body_en: |
  Amazon Web Services has made two new EC2 (Elastic Compute Cloud) product lines built on Nvidia's Vera Rubin GPU platform generally available: EC2 P7-VeraRubin UltraServers and EC2 P7-Rubin instances. The systems are designed for model training, inference, and agentic AI workloads, and the launch represents the latest step in a wide-ranging infrastructure and software partnership between the two companies.

  ## Performance claims and target workloads

  AWS said the P7-VeraRubin UltraServers deliver 2.3 times the GPU compute of the previous-generation P6e-GB300 UltraServers. The company positions them for very large mixture-of-experts models — a class of neural network architecture that routes inputs through specialized sub-networks rather than activating the full model — as well as long-context reasoning, fine-tuning, and large-scale training and serving.

  The EC2 P7-Rubin instances, by comparison, deliver 2.6 times the GPU compute of the prior P6-B300 instances, according to AWS. These are aimed at medium- to large-scale training and inference workloads, including multimodal inference — processing combinations of text, images, and video — and reinforcement learning-based post-training, a technique used to align or specialize models after initial training.

  Datadog, the monitoring and analytics platform, is among the early users cited by the companies. Julien Launay, Senior Director of Cognitive Systems at Datadog, said the company's first-party AI models — including Toto, a time-series foundation model, and Scout, a site-reliability engineering model — would benefit from the hardware. "Vera Rubin's leap in performance and efficiency will help us train and serve these models at greater scale," Launay said.

  ## Broader deployment commitment

  The general availability announcement builds on a larger infrastructure commitment the companies disclosed earlier this year: a plan to deploy two million additional Nvidia GPUs across AWS infrastructure in 2027 and 2028. That figure provides scale context for the hardware relationship underlying the new instance types.

  ## Software integrations

  The partnership extends beyond hardware. AWS said Amazon SageMaker HyperPod Inference — a managed service for deploying large models — now supports Nvidia Dynamo, Nvidia's distributed inference engine. The integration combines Dynamo's inference capabilities with SageMaker's managed infrastructure layer.

  Salesforce Software Architect Richard Chang said the company expects Nvidia Dynamo's KV-cache management — which controls how previously computed attention data is stored and reused during inference — and disaggregated serving to improve multi-GPU utilization. "Built-in load balancing will keep latency more predictable, even during sudden traffic spikes," Chang said, adding that Salesforce aims to standardize on a single serving layer across current and future models.

  AWS also said it added GPU support for Event Functions on AWS Lambda Managed Instances, extending the range of workloads that can run on the serverless compute service with managed scaling.

  On the security and policy side, the companies said they are working to integrate Cedar — an open-source policy language developed by AWS — into Nvidia's OpenShell runtime, which is used for autonomous AI agents.

  ## CPU infrastructure

  AWS and Nvidia also said they are working to bring infrastructure based on Nvidia Vera CPUs to AWS. The companies said agentic systems depend heavily on CPUs to run agents, tools, sandboxes, code and context processing, and training and testing tasks.

  ## Open models

  Nvidia's Nemotron 3.5 Super VL — a vision-language model for image, video, and document understanding — is now available through Amazon SageMaker JumpStart, which provides pre-built model access within the SageMaker platform.

  AWS also announced Amazon Ergo, described as an open-weight model for software engineering and agentic work. The company said Ergo can run on Nvidia GPU-powered instances.

  ## Data processing and vector search

  The companies cited two data-layer integrations. Nvidia cuDF, a GPU-accelerated dataframe library, is being used for accelerated data processing on Amazon EMR (Elastic MapReduce), AWS's managed big-data service. Nvidia cuVS, a library for GPU-accelerated vector search, is being used in Amazon OpenSearch Service for vector index building on Blackwell GPUs.

  According to the companies, vector search and analytics built on OpenSearch can build vector indexes up to ten times faster and at one-quarter of the indexing cost compared with CPU-only builds. AWS also said Amazon Catalog — an internal AWS product catalog service — uses cuVS on AWS Batch to speed up index builds sixfold and cut approximate-neighbor retrieval costs by 75%.

  ## Robotics and physical AI

  The collaboration covers robotics workloads as well. AWS said its Physical AI Toolchain connects AWS services with Nvidia Cosmos and Isaac simulation and training models, and with Nvidia Jetson edge computing platforms, covering the pipeline from simulation through physical deployment.

  Fauna Robotics is using the toolchain for its Sprout platform, which runs on an Nvidia Jetson AGX Orin — a compact, high-performance system-on-module designed for robotics and embedded AI — and uses a whole-body controller trained in Nvidia Isaac Lab. Researchers at Princeton's Robot Planning and Learning Lab were also cited as users. Tom Silver, the lab's director, said the Sprout robot was walking and running custom motion-tracking policies within days of unboxing.

  Nvidia was named AWS's Industry Partner of the Year for Auto and Manufacturing, reflecting joint work with automotive and industrial customers, the companies said. AWS is also exploring deployment options for Nvidia GeoNeMo, a toolkit for autonomous geospatial agents that analyze sensor data aboard satellites.
body_zh: |
  Amazon Web Services 正式推出兩款以輝達 Vera Rubin GPU 平台為基礎的全新 EC2（彈性雲端運算）產品線：EC2 P7-VeraRubin UltraServer 與 EC2 P7-Rubin 執行個體。這些系統專為模型訓練、推論及代理 AI 工作負載而設計，此次發布代表兩家公司在基礎設施與軟體合作上的最新進展。

  ## 效能指標與目標工作負載

  AWS 表示，P7-VeraRubin UltraServer 的 GPU 運算效能是上一代 P6e-GB300 UltraServer 的 2.3 倍。該公司將其定位於超大型混合專家模型——這類神經網路架構透過將輸入導引至特定子網路來運算，而非啟用整個模型——以及長情境推理、微調，以及大規模訓練與服務。

  EC2 P7-Rubin 執行個體方面，根據 AWS 的說法，其 GPU 運算效能為前代 P6-B300 執行個體的 2.6 倍。這些執行個體鎖定中大型訓練與推論工作負載，包括多模態推論（同時處理文字、圖像與影片），以及以強化學習為基礎的後訓練——這是一種在初始訓練後對模型進行對齊或特化的技術。

  監控與分析平台 Datadog 是雙方公告中所提及的早期用戶之一。Datadog 認知系統資深總監 Julien Launay 表示，公司的自有 AI 模型——包括時間序列基礎模型 Toto，以及網站可靠性工程模型 Scout——將受益於這套硬體。他說：「Vera Rubin 在效能與效率上的躍進，將協助我們以更大規模訓練和服務這些模型。」

  ## 更大規模的部署承諾

  正式開放公告奠基於雙方今年稍早披露的更大規模基礎設施承諾：計畫於 2027 至 2028 年間，在 AWS 基礎設施全面部署額外兩百萬顆輝達 GPU。這一數字提供了理解新執行個體類型背後硬體合作規模的重要脈絡。

  ## 軟體整合

  此次合作範圍延伸至硬體以外。AWS 表示，Amazon SageMaker HyperPod Inference——一項用於部署大型模型的受管服務——現已支援輝達 Dynamo，即輝達的分散式推論引擎。此整合將 Dynamo 的推論能力與 SageMaker 的受管基礎設施層緊密結合。

  Salesforce 軟體架構師 Richard Chang 表示，他預期輝達 Dynamo 的 KV 快取管理——控制推論期間先前已運算的注意力資料如何儲存與重複使用——以及分離式服務，能改善多 GPU 的使用率。他說：「內建的負載平衡將讓延遲更加可預測，即使在流量突然激增時亦然。」他補充道，Salesforce 目標是在現有及未來的模型上，標準化一套統一的服務層。

  AWS 也表示，已在 AWS Lambda 受管執行個體的事件函式中新增 GPU 支援，擴大了可在此無伺服器運算服務上搭配受管擴展執行的工作負載範圍。

  在安全與原則面向，兩家公司表示正致力於將 Cedar——由 AWS 開發的開源原則語言——整合至輝達的 OpenShell 執行環境；該執行環境用於自主 AI 代理人。

  ## CPU 基礎設施

  AWS 與輝達也表示，正致力於將以輝達 Vera CPU 為基礎的基礎設施導入 AWS。兩家公司表示，代理系統高度仰賴 CPU 來執行代理人、工具、沙盒、程式碼與情境處理，以及訓練與測試等任務。

  ## 開放模型

  輝達的 Nemotron 3.5 Super VL——一款用於圖像、影片及文件理解的視覺語言模型——現已透過 Amazon SageMaker JumpStart 提供存取，後者為 SageMaker 平台內的預建模型存取服務。

  AWS 也宣布推出 Amazon Ergo，定位為一款用於軟體工程與代理人工作的開放權重模型。AWS 表示，Ergo 可在輝達 GPU 驅動的執行個體上執行。

  ## 資料處理與向量搜尋

  雙方並列舉了兩項資料層整合。輝達 cuDF——一款 GPU 加速資料框函式庫——正用於 Amazon EMR（彈性 MapReduce，即 AWS 的受管大數據服務）上的加速資料處理。輝達 cuVS——一款 GPU 加速向量搜尋函式庫——則用於 Amazon OpenSearch Service，在 Blackwell GPU 上建立向量索引。

  根據雙方說法，以 OpenSearch 為基礎的向量搜尋與分析，相較於純 CPU 建構，可將向量索引建立速度提升最多十倍，並將索引成本降至四分之一。AWS 也表示，Amazon Catalog——AWS 的內部產品目錄服務——透過在 AWS Batch 上使用 cuVS，將索引建立速度提升了六倍，並將近似鄰近節點的檢索成本降低了 75%。

  ## 機器人與實體 AI

  此次合作也涵蓋機器人工作負載。AWS 表示，其 Physical AI Toolchain 連結了 AWS 服務與輝達 Cosmos 及 Isaac 模擬暨訓練模型，以及輝達 Jetson 邊緣運算平台，涵蓋從模擬到實體部署的完整流程。

  Fauna Robotics 正在將這套工具鏈用於其 Sprout 平台，該平台運行於輝達 Jetson AGX Orin——一款專為機器人與嵌入式 AI 設計的緊湊型高效能模組化系統——並使用在輝達 Isaac Lab 中訓練的全身控制器。普林斯頓大學機器人規劃與學習實驗室的研究人員也獲引述為用戶，該實驗室主任 Tom Silver 表示，Sprout 機器人在開箱數日內便已能行走並執行自訂的動作追蹤策略。

  輝達獲評為 AWS 汽車與製造領域年度產業合作夥伴，反映了雙方與汽車及工業客戶的聯合業務成果。AWS 也正探討部署輝達 GeoNeMo 的選項，後者是一款自主地理空間代理人工具套件，可分析衛星所搭載的感測器資料。
date: "2026-12-11"
source_published: "2026-12-09T22:36:00.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["AWS", "Nvidia"]
trust:
  score: 3
  reasoning: "Single source: AWS expands access to Nvidia Vera Rubin AI systems (trust 3/5)."
sources:
  - url: "https://datacenter.news/story/aws-expands-access-to-nvidia-vera-rubin-ai-systems"
    title: "AWS expands access to Nvidia Vera Rubin AI systems"
    trust: 3
    type: primary
    published_at: "2026-12-09T22:36:00.000Z"
---
