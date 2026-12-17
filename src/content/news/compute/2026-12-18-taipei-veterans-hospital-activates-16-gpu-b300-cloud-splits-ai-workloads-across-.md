---
title_en: "Taipei Veterans Hospital Activates 16-GPU B300 Cloud, Splits AI Workloads Across Dual Infrastructure"
title_zh: "台北榮總啟動B300第二GPU雲，48顆GPU雙叢集正式分工"
summary_en: "Taipei Veterans General Hospital launched a second on-premises GPU cluster on December 17 built on 16 Nvidia B300 processors, designating the new system for large-model training while reassigning its three-year-old 32-GPU A100 cluster to full-time clinical inference. The two clouds share a 4.2-petabyte storage pool and together total 48 GPUs."
summary_zh: "台北榮民總醫院12月17日啟用搭載16顆輝達B300的第二座GPU叢集，專責大型AI模型訓練；原有32顆A100舊叢集則全力轉型為臨床推論專用，兩座叢集共享4.2 PB儲存池，合計GPU總數達48顆。"
body_en: |
  ## Taipei Veterans Hospital activates second GPU cloud, redirects older cluster to clinical work

  Taipei Veterans General Hospital (TVGH) activated a second on-premises GPU cluster on December 17 built around 16 Nvidia B300 processors, expanding the hospital's total on-site GPU count to 48 and formalizing a dual-cloud division of labor between large-model training and day-to-day clinical AI inference.

  The new system, designated TVGH Cloud No. 2, is configured for training large AI models. The hospital said a single B300 GPU can run a model with 120 billion parameters. Cloud No. 2 and the original Cloud No. 1 share a 4.2-petabyte (PB) storage pool — equivalent to roughly 4,200 terabytes — and all system changes must pass manual review and be logged, the hospital said.

  ## Background: a cluster that reached capacity

  TVGH launched Cloud No. 1 in December 2023, building it around 32 Nvidia A100 GPUs arranged across four compute nodes in a configuration the hospital described as referencing Nvidia's DGX A100 architecture, with NVLink interconnects and high-speed network switches. That system was originally applied to disease prognosis, gene-sequence analysis, digital pathology, drug development, and training the hospital's proprietary large language model (LLM), called TVGH Brain.

  Over time, Cloud No. 1 shifted toward supporting active clinical workflows. The hospital's nursing department and information office jointly built an AI-assisted nursing-records system using TVGH Brain; in March of this year, TVGH went live with AI-powered nursing shift handover and progress-note functions that the hospital said can summarize eight hours of medical and nursing records in three seconds. By late September, TVGH president Chen Wei-ming said publicly that Cloud No. 1 was at full capacity.

  ## Dual-cloud task split

  With the second cluster online, the hospital's information office has formally repositioned Cloud No. 1 as a "clinical resident cloud." Twenty AI models are currently resident on that system, supporting more than 14 clinical departments. Cloud No. 2 is designated the "next-generation supercomputing cloud," reserved for training large AI models rather than serving inference requests.

  Chen said the hospital is maintaining its stated principle that compute enters the hospital while patient data does not leave it, keeping AI processing infrastructure on-premises rather than relying on external cloud services.

  ## AI governance framework

  Alongside the infrastructure expansion, TVGH disclosed a lifecycle management framework for clinical AI models covering four stages: pre-deployment registration, cross-disciplinary review, clinical trial use, and continuous monitoring after formal launch. Under the system, a completed model cannot move directly into clinical practice; it must pass registration, review, and a trial period, and remains subject to oversight after going live.

  Chinghwa Telecom, the Taiwanese telecommunications carrier, separately announced an AI governance and multi-cloud management platform on the same day, described as providing consistent management and auditability across cloud environments for healthcare AI deployments.

  ## Partnership targeting heart failure, with broader expansion planned

  TVGH and Chunghwa Telecom also announced the joint establishment of a Holistic Health AI Innovation Center. Deputy hospital president Li Wei-chiang described the arrangement as a division of expertise: TVGH contributes compute resources and clinical knowledge, while Chunghwa Telecom supplies network infrastructure, AI platform services, and cybersecurity governance.

  The center's first research focus will be heart failure. The partners plan to integrate four categories of patient data — medical records, electrocardiograms (ECGs), blood-test results, and medical imaging — to develop a multimodal AI model, meaning a model capable of analyzing data from multiple sources and formats simultaneously. The partners said they plan to extend the same development model to kidney disease and other clinical areas, with an aim of moving research results toward clinical application and eventually international markets.
body_zh: |
  ## 台北榮總啟動第二GPU雲，舊叢集全面轉向臨床推論

  台北榮民總醫院（北榮）於12月17日正式啟用第二座自建GPU叢集，採用16顆輝達B300處理器，將院內GPU總數擴展至48顆，並正式確立大型模型訓練與日常臨床AI推論的雙雲分工架構。

  新系統定名為榮總雲二號，專為訓練大型AI模型而設計。院方表示，單顆B300 GPU即可運行參數量達1,200億的模型。雲二號與榮總雲一號共享4.2拍位元組（PB）儲存資源池——相當於約4,200 TB——所有系統異動均須通過人工審查並留存稽核記錄。

  ## 背景：一座達到上限的叢集

  北榮於2023年12月啟用雲一號，以32顆輝達A100 GPU為核心，分布於四個運算節點，架構參照輝達DGX A100設計，配置NVLink互連與高速網路交換器。初期應用涵蓋疾病預後、基因序列分析、數位病理、新藥研發，以及訓練北榮自主研發的大型語言模型「榮總大腦（TVGH Brain）」。

  隨著時間推移，雲一號逐漸轉向支援日常臨床工作流程。護理部與資訊室合作，以榮總大腦為基礎共同建置AI輔助護理記錄系統；今年3月，北榮正式上線AI智慧護理交班與進程記錄功能，院方表示該系統能在三秒內彙整八小時的醫護紀錄。至9月下旬，院長陳威明公開表示，雲一號已達全滿負載。

  ## 雙雲分工架構

  隨著第二座叢集上線，北榮資訊室正式將雲一號重新定位為「臨床常駐雲」，目前共有20個AI模型常駐其中，支援超過14個臨床科別。雲二號則定名為「次世代超算雲」，專責大型AI模型訓練，不承擔推論服務。

  陳威明表示，北榮持續堅守「算力入院、資料不出院」的既定原則，將AI運算基礎設施部署於院內，不仰賴外部雲端服務。

  ## AI治理架構

  在基礎設施擴建的同時，北榮也揭露了臨床AI模型的生命週期管理框架，涵蓋四大階段：上線前登錄、跨領域審查、臨床試用，以及正式上線後的持續監控。依此機制，完成開發的模型不得直接進入臨床應用，必須通過登錄、審查及試用期，且正式上線後仍持續受到監管。

  中華電信則於同日另行宣布推出AI治理與多雲管理平台，據稱可為醫療AI部署提供跨雲端環境的一致化管理與稽核能力。

  ## 瞄準心臟衰竭的合作計畫，擴展版圖規劃同步啟動

  北榮與中華電信同日宣布共同成立「全方位健康AI創新中心」。副院長李偉強表示，雙方的合作模式為專業分工：北榮提供算力資源與臨床知識，中華電信則提供網路基礎設施、AI平台服務與資安治理。

  創新中心的首要研究方向為心臟衰竭，計畫整合四類病患資料——病歷紀錄、心電圖（ECG）、血液檢驗結果與醫學影像——開發多模態AI模型，即能同時分析多種來源與格式資料的模型。雙方表示，計畫將同一開發模式延伸至腎臟病及其他臨床領域，目標是將研究成果轉化為臨床應用，最終進軍國際市場。
date: "2026-12-18"
source_published: "2026-12-17T06:12:42.000Z"
category: "compute"
secondary_categories: []
region: ["Taiwan"]
vendor: ["Nvidia"]
trust:
  score: 3
  reasoning: "Single source: 採16張B300 GPU打造二號雲，臺北榮總要以雙雲架構分工AI研發與臨床應用 (trust 3/5)."
sources:
  - url: "https://www.ithome.com.tw/news/181456"
    title: "採16張B300 GPU打造二號雲，臺北榮總要以雙雲架構分工AI研發與臨床應用"
    trust: 3
    type: primary
    published_at: "2026-12-17T06:12:42.000Z"
---
