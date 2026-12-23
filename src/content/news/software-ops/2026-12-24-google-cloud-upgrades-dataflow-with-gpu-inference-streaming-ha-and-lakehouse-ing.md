---
title_en: "Google Cloud upgrades Dataflow with GPU inference, streaming HA, and lakehouse ingestion"
title_zh: "Google Cloud 為 Dataflow 升級 GPU 推論、串流高可用性及湖倉匯入"
summary_en: "Google Cloud has expanded its managed Dataflow pipeline service with support for NVIDIA Blackwell GPUs, streaming high availability, Arm-based compute, and broader lakehouse data ingestion, targeting organizations running AI and analytics workloads at scale."
summary_zh: "Google Cloud 宣布大幅升級托管式資料管線服務 Dataflow，新增輝達 Blackwell GPU 支援、串流高可用性、Arm 架構運算，以及更廣泛的湖倉資料匯入功能，鎖定大規模執行 AI 與資料分析工作負載的企業用戶。此次更新涵蓋 AI 推論硬體、串流韌性、運算資源佈建等多個面向，反映雲端業者加速整合分析管線與 AI 推論的整體趨勢。"
body_en: |
  Google Cloud has updated its Dataflow managed data pipeline service with a broad set of changes covering AI inference hardware, streaming resilience, compute provisioning, and lakehouse data ingestion, the company announced.

  The updates target organizations running batch and streaming data pipelines at scale, including workloads for analytics, machine learning, and automated software agents. Dataflow is Google Cloud's managed service for building and operating those pipelines.

  ## GPU support for large-model inference

  The most significant hardware addition is support for G4 virtual machines equipped with NVIDIA RTX PRO 6000 Blackwell GPUs. Google Cloud said the configuration provides 96 GB of GPU memory and 1.6 terabytes per second of memory bandwidth, enabling customers to run local inference for models with more than 70 billion parameters directly inside a Dataflow job.

  Google Cloud also updated RunInference, Dataflow's built-in tool for executing machine learning inference inside pipelines. The latest version adds support for vLLM Model Manager, giving users direct control over model replicas and continuous batching. vLLM is an open-source inference engine designed to maximize throughput for large language model (LLM) serving.

  ## Pausing batch jobs and hosting agents

  For long-running batch jobs, Dataflow now includes pause and resume functions. Teams can preserve the state of a multi-day job, address downstream issues, and restart without losing completed work. The feature also allows lower-priority workloads to be paused so GPU and TPU (tensor processing unit) resources can be reassigned to more urgent tasks.

  Dataflow can now host Agent Development Kit (ADK) agents within jobs. Google Cloud said this enables event-driven processes in which smaller, CPU-based models filter high-volume events before routing more complex cases to LLM agents.

  A separate integration links Dataflow with Google Cloud Data Agent Kit, allowing coding agents in development environments and terminals to write, optimize, and troubleshoot pipelines. A remote MCP (Model Context Protocol) server can also inspect live jobs.

  ## Streaming resilience and operational control

  Google Cloud announced streaming high availability, now in preview. The feature replicates backend state across availability zones so a pipeline can fail over during a single-zone outage without losing committed work. Google Cloud said the capability can in some cases remove the need for duplicate active-active pipelines, which require running two identical pipelines simultaneously to guard against outages.

  Deployment tooling has been updated with automated stop-and-replace, same-name parallel updates, and template upsert options. Google Cloud said these changes are intended to reduce the need for custom scripting when updating streaming jobs.

  Dataflow now also includes eager watermark advancement, designed to prevent delayed bursts of data from reconnecting devices or upstream partitions from stalling watermark progress. In windowed stream processing, a watermark is a marker indicating how far event-time has advanced; when it stalls, downstream outputs are delayed.

  ## Scaling and observability

  Autoscaling schedules allow users to apply recurring resource overrides ahead of expected traffic peaks. Latency tiers let teams tune backlog sensitivity to balance processing speed against compute costs for both new and running jobs.

  On the observability side, Google Cloud expanded bottleneck detection to identify congested stages in a pipeline job graph. Dataflow now supports OpenTelemetry distributed tracing — an open standard for tracking requests across services — across transforms and external calls, including database and generative AI requests. Built-in alerting for backlog and virtual CPU growth policies has also been added.

  ## Compute provisioning

  Auto VM Selection can now provision workers across compatible virtual machine series when users set memory or CPU resource hints. Google Cloud said fourth-generation Compute Engine machines are given priority, with second-generation machines used where capacity is constrained.

  Arm-based C4A virtual machines using Google Cloud's Axion processors — the company's custom Arm chip — are now generally available in Dataflow for both batch and streaming workloads. Hyperdisk Balanced storage has also been added, allowing users to set IOPS (input/output operations per second) and throughput independently of disk size, rather than having those values determined by the disk's capacity tier.

  For batch pipelines, Google Cloud introduced speculative execution. The mechanism launches backup executions for tasks that are running slowly, keeps whichever copy finishes first, and cancels the slower duplicate, reducing delays caused by straggler tasks.

  ## Lakehouse ingestion

  Google Cloud expanded Dataflow's no-code job builder to support Delta Lake tables, external Apache Iceberg REST catalogues, and Apache Parquet files stored in Cloud Storage and Amazon S3. Apache Iceberg and Delta Lake are open table formats used to manage large analytical datasets in what is broadly called a lakehouse architecture — a storage model that combines the flexibility of a data lake with query performance closer to a data warehouse. Google Cloud said the aim is to let users register or import data in place without rewriting it.

  The service can also synchronize incremental change data capture (CDC) logs from Delta Lake and Apache Iceberg into Google Cloud Lakehouse Iceberg tables. CDC is a technique for tracking and propagating only the rows that changed in a source dataset rather than re-ingesting it in full.

  Managed I/O automatic upgrades now allow supported connectors — including BigQuery and Apache Iceberg — to be updated in running streaming pipelines without manual restarts.

  ## What it means for the industry

  The package of changes reflects a broader push by cloud providers to converge analytics pipelines with AI inference and agent-based processing inside a single managed service. Organizations running high-volume data workloads increasingly need to execute large-model inference on the same infrastructure, creating demand for high-memory GPU hardware, fine-grained scaling controls, and stronger operational tooling within a unified platform. The addition of pause-and-resume for multi-day batch jobs and zone-level streaming failover addresses operational concerns — cost management and pipeline reliability — that have grown more acute as pipeline jobs grow longer and more complex.
body_zh: |
  Google Cloud 日前宣布，對旗下托管式資料管線服務 Dataflow 推出一系列更新，涵蓋 AI 推論硬體、串流韌性、運算資源佈建，以及湖倉資料匯入等面向。

  此次更新的目標客群，為大規模執行批次與串流資料管線的企業，涵蓋資料分析、機器學習及自動化軟體代理程式等工作負載。Dataflow 是 Google Cloud 用於建構與運行上述管線的托管服務。

  ## GPU 支援大型模型推論

  此次更新在硬體面最引人矚目的，是新增對搭載輝達 RTX PRO 6000 Blackwell GPU 的 G4 虛擬機器的支援。Google Cloud 表示，該配置提供 96 GB GPU 記憶體與每秒 1.6 TB 的記憶體頻寬，讓用戶得以在 Dataflow 工作中直接對參數量逾 700 億的模型執行本地推論。

  Google Cloud 同時更新了 RunInference——Dataflow 內建的機器學習推論執行工具。最新版本新增對 vLLM 模型管理器的支援，讓使用者可直接掌控模型副本數量與連續批次處理。vLLM 是一款開源推論引擎，專為最大化大型語言模型（LLM）服務的吞吐量而設計。

  ## 批次工作暫停與代理程式託管

  針對長時間執行的批次工作，Dataflow 新增了暫停與繼續執行功能。開發團隊可保留進行數天的工作狀態，待下游問題處理完畢後再重新啟動，無需從頭再來。此功能同時允許將優先度較低的工作負載暫停，以便將 GPU 與 TPU（張量處理器）資源重新調配給更緊急的任務。

  Dataflow 現在能夠在工作內託管 Agent Development Kit（ADK）代理程式。Google Cloud 表示，這讓事件驅動流程得以實現——由較小型的 CPU 模型先行過濾大量事件，再將較複雜的案例路由至 LLM 代理程式處理。

  另一項整合則將 Dataflow 與 Google Cloud Data Agent Kit 相連，讓開發環境與終端機中的程式碼代理程式能夠撰寫、最佳化並排查管線問題。遠端 MCP（模型情境協定）伺服器也可用來檢視即時執行中的工作。

  ## 串流韌性與操作管控

  Google Cloud 宣布串流高可用性功能進入預覽階段。該功能將後端狀態跨可用區複寫，使管線在單一可用區發生故障時能夠自動切換，且不遺失已確認的工作進度。Google Cloud 表示，此功能在某些情況下可取代雙主動管線架構的需求——傳統上需要同時運行兩條相同管線以防範故障。

  部署工具方面，新增了自動停止並取代、同名平行更新，以及範本更新插入（upsert）等選項。Google Cloud 表示，這些變更旨在減少更新串流工作時對自訂腳本的依賴。

  Dataflow 也新增了積極水位線推進（eager watermark advancement）機制，專門解決重新連線裝置或上游分區延遲資料突增、導致水位線進度停頓的問題。在視窗化串流處理中，水位線是標示事件時間推進幅度的標記；水位線一旦停頓，下游輸出便會跟著延遲。

  ## 擴展性與可觀測性

  自動擴縮排程功能讓使用者得以在預期流量高峰前，預先套用週期性資源覆蓋設定。延遲層級則讓開發團隊能夠調整積壓容忍度，針對新工作與執行中工作，分別取得處理速度與運算成本之間的平衡。

  在可觀測性方面，Google Cloud 擴展了瓶頸偵測功能，可識別管線工作圖中的壅塞階段。Dataflow 現在支援 OpenTelemetry 分散式追蹤——這是一項追蹤跨服務請求的開放標準——涵蓋資料轉換與外部呼叫，包括資料庫及生成式 AI 請求。系統也新增了針對積壓與虛擬 CPU 成長策略的內建警示功能。

  ## 運算資源佈建

  Auto VM Selection 現在能夠在使用者設定記憶體或 CPU 資源提示時，自動跨相容虛擬機器系列佈建工作節點。Google Cloud 表示，系統優先採用第四代 Compute Engine 機器，在容量受限時才改用第二代機器。

  採用 Google Cloud Axion 處理器——該公司自研 Arm 晶片——的 Arm 架構 C4A 虛擬機器，現已在 Dataflow 上正式上線（GA），同時支援批次與串流工作負載。Hyperdisk Balanced 儲存也已加入，讓使用者得以將 IOPS（每秒輸入輸出操作次數）與吞吐量獨立於磁碟容量等級進行設定，不再受限於磁碟容量大小所對應的預設數值。

  在批次管線方面，Google Cloud 引入了推測性執行（speculative execution）機制。該機制會針對執行緩慢的任務啟動備用執行副本，保留最先完成的副本並取消較慢的副本，藉此降低因落隊任務（straggler task）造成的整體延遲。

  ## 湖倉資料匯入

  Google Cloud 擴充了 Dataflow 的無程式碼工作建構器，新增對 Delta Lake 資料表、外部 Apache Iceberg REST 目錄，以及儲存於 Cloud Storage 與 Amazon S3 的 Apache Parquet 檔案的支援。Apache Iceberg 與 Delta Lake 均為開放資料表格式，用於管理大型分析資料集，廣泛應用於所謂的湖倉架構——一種結合資料湖彈性與接近資料倉儲查詢效能的儲存模型。Google Cloud 表示，目標是讓使用者能夠就地登錄或匯入資料，無需重新改寫。

  此外，該服務也能夠將 Delta Lake 與 Apache Iceberg 的增量異動資料擷取（CDC）日誌，同步至 Google Cloud Lakehouse Iceberg 資料表。CDC 是一種只追蹤並傳播來源資料集中已變更資料列的技術，無需每次完整重新匯入整份資料集。

  Managed I/O 自動升級功能現在允許受支援的連接器——包括 BigQuery 與 Apache Iceberg——在串流管線執行期間直接升級，無需手動重啟。

  ## 產業意義

  這一系列更新，反映出雲端服務供應商正積極在單一托管服務內整合分析管線、AI 推論與代理程式化處理的更廣泛趨勢。大規模執行資料工作負載的企業，日益需要在同一套基礎架構上執行大型模型推論，進而推升了對高記憶體 GPU 硬體、細緻擴縮管控，以及統一平台內更完善操作工具的需求。多日批次工作的暫停與繼續執行功能，以及可用區層級的串流容錯移轉，則直接回應了企業在成本管控與管線可靠性方面日益迫切的操作需求——隨著管線工作周期愈來愈長、複雜度愈來愈高，這些挑戰也愈發顯著。
date: "2026-12-24"
source_published: "2026-12-23T17:00:00.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: ["Google Cloud", "Nvidia"]
trust:
  score: 3
  reasoning: "Single source: Google Cloud adds AI & streaming upgrades to Dataflow (trust 3/5)."
sources:
  - url: "https://datacenternews.asia/story/google-cloud-adds-ai-streaming-upgrades-to-dataflow"
    title: "Google Cloud adds AI & streaming upgrades to Dataflow"
    trust: 3
    type: primary
    published_at: "2026-12-23T17:00:00.000Z"
---
