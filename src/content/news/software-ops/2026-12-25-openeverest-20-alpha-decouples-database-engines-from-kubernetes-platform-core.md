---
title_en: "OpenEverest 2.0 alpha decouples database engines from Kubernetes platform core"
title_zh: "OpenEverest 2.0 alpha 解耦資料庫引擎與 Kubernetes 平台核心"
summary_en: "OpenEverest has released the first alpha of version 2.0, replacing a tightly coupled architecture with a modular provider model that lets any Kubernetes operator plug into a shared control plane without changes to the core codebase. The OpenEverest Hub now lists 15 database and AI provider options, up from the three engines supported at launch."
summary_zh: "OpenEverest 正式釋出 2.0 版首個 alpha，以模組化供應商模型取代緊耦合架構，讓任何 Kubernetes 運算子皆可接入共享控制平面而無需修改核心程式碼。OpenEverest Hub 目前列有 15 項資料庫與 AI 供應商選項，較初版上線時的三款引擎大幅擴充。"
body_en: |
  OpenEverest has released the first alpha of version 2.0, restructuring its open-source Kubernetes database platform so that individual database engines and AI services operate as independent, interchangeable providers rather than components baked into the platform core.

  The change addresses a fundamental constraint in version 1.0: adding a new database engine or exposing new functionality from an existing one required modifying the core codebase and issuing a full platform release. Under the new architecture, providers connect to a single control plane through a manifest-based registration approach, leaving the main API, user interface, and command-line tools unchanged when new engines are added or updated.

  ## What changed in the architecture

  In the earlier design, OpenEverest shipped with native support for MySQL, PostgreSQL, and MongoDB. The provider model in 2.0 generalises that relationship: any Kubernetes operator — a software pattern for automating application lifecycle management on Kubernetes clusters — can register as a provider without requiring custom UI development. The project said this lowers the barrier for outside contributors and commercial vendors to add engines independently of the core release cycle.

  Plugin support has also been added for auxiliary tooling covering metrics collection, schema migrations, and benchmarking. A preset configuration system lets platform teams define approved deployment configurations centrally and restrict which teams or clusters can use them, supporting self-service provisioning within guardrails set by platform administrators.

  ## Provider catalogue

  The OpenEverest Hub, the project's catalogue of available providers, now lists 15 options. Those named in project materials include:

  - ClickHouse, Apache Cassandra, MariaDB, Microsoft SQL Server, TiDB, Valkey (key-value store), SeaweedFS (distributed object storage)
  - PostgreSQL via two separate operators: CloudNativePG and Percona Operator for PostgreSQL
  - Milvus (vector database)
  - KServe for running AI inference workloads on Kubernetes, with support for generative large language model serving through vLLM and predictive model serving

  ## Project background

  OpenEverest originated as Percona Everest, a project started by database infrastructure company Percona in 2023. It was renamed and restructured as an independent, community-governed project before being accepted into the Cloud Native Computing Foundation (CNCF) Sandbox in 2026. The CNCF Sandbox is an early-stage hosting tier for open-source cloud-native projects under the CNCF umbrella. Version 1.0 shipped in 2024.

  Solanica, a company founded by the team leading OpenEverest development, provides commercial support and services around the software. Percona continues to contribute engineering resources to the project following the governance transition.

  ## Community and contributors

  More than 80 developers have contributed to OpenEverest since the start of 2026, according to the project. Named contributors come from Red Hat, Viettel, FerretDB, Percona, and Solanica, alongside independent developers.

  Sergey Pronin, OpenEverest maintainer and chief executive of Solanica, framed the architectural shift as a prerequisite for the project to function as an industry standard. "Teams want one consistent way to run every database on Kubernetes, not a separate set of tools for each engine. To be that standard, OpenEverest couldn't stay a product that supports a fixed list of databases. It had to become a platform anyone can extend," Pronin said.

  Kate Obiidykhata, General Manager for Cloud-Native at Percona, said the move to community governance had accelerated development. "Companies like the database-as-a-service approach, but they don't like lock-in or control. OpenEverest provides that flexibility so teams can deploy quickly, automate database management and avoid being tied to specific service providers," Obiidykhata said.

  ## Early deployment: Viettel

  Viettel, a Vietnamese telecommunications operator, is using OpenEverest as the foundation of a cloud database service it runs in Vietnam. The company operates its own database-as-a-service (DBaaS) control plane on top of OpenEverest, using it to standardise provisioning, backup, and monitoring across multiple database engines on Kubernetes.

  Tan Huy Nguyen, Cloud Engineer at Viettel Networks, said the company chose a unified operator layer over integrating each engine's operator separately. "The OpenEverest operator sits underneath our own DBaaS control plane, so every engine is provisioned through the same interface and lifecycle operations like backup and upgrades stay consistent across engines. That keeps our operational overhead down as we add more engines," Nguyen said. He added that the v2 provider model is expected to let Viettel add engines more quickly while keeping them isolated from one another.

  ## Industry significance

  The modular provider model shifts OpenEverest from a platform defined by a fixed list of supported engines to one where the platform itself is the common substrate and database vendors or operators can extend it without coordinating changes with the core project. That dynamic — a shared provisioning, backup, monitoring, and access-control layer that any engine can plug into — mirrors the approach commercial cloud database services offer, but positions it as portable infrastructure operators can run on their own Kubernetes clusters.

  The project is in alpha at the time of release, meaning the architecture and APIs remain subject to change before a stable version ships.
body_zh: |
  OpenEverest 正式釋出 2.0 版首個 alpha，對其開源 Kubernetes 資料庫平台進行架構重組，使個別資料庫引擎與 AI 服務以獨立、可互換的供應商形式運作，不再作為內嵌於平台核心的元件存在。

  此次變更解決了 1.0 版的根本限制：在舊有架構下，新增資料庫引擎或擴充既有引擎的功能，必須修改核心程式碼並發布完整的平台版本。在新架構中，供應商透過基於清單的註冊機制連接至單一控制平面，當新引擎加入或更新時，主要 API、使用者介面與命令列工具均無需變動。

  ## 架構層面的改變

  在早期設計中，OpenEverest 內建支援 MySQL、PostgreSQL 與 MongoDB。2.0 版的供應商模型將這種關係予以通用化：任何 Kubernetes 運算子——一種用於自動化 Kubernetes 叢集上應用程式生命週期管理的軟體模式——皆可在無需自訂使用者介面開發的情況下，以供應商身分完成註冊。專案方表示，此舉降低了外部貢獻者與商業廠商獨立新增引擎的門檻，無需配合核心版本發布週期。

  外掛支援也擴及涵蓋指標收集、結構描述遷移與效能基準測試的輔助工具。預設組態系統讓平台團隊能夠集中定義核准的部署組態，並限制哪些團隊或叢集可加以使用，在平台管理員設定的防護機制範圍內支援自助式佈建。

  ## 供應商目錄

  專案的供應商目錄 OpenEverest Hub 目前列有 15 項選項，專案文件中具名的供應商包括：

  - ClickHouse、Apache Cassandra、MariaDB、Microsoft SQL Server、TiDB、Valkey（鍵值儲存）、SeaweedFS（分散式物件儲存）
  - PostgreSQL 透過兩個獨立運算子提供：CloudNativePG 與 Percona Operator for PostgreSQL
  - Milvus（向量資料庫）
  - KServe，用於在 Kubernetes 上執行 AI 推論工作負載，支援透過 vLLM 提供生成式大型語言模型服務，以及預測模型服務

  ## 專案背景

  OpenEverest 源自 Percona Everest，由資料庫基礎設施公司 Percona 於 2023 年發起。在更名並重組為獨立、社群治理的專案後，於 2026 年獲接納進入雲端原生運算基金會（CNCF）沙盒。CNCF 沙盒是 CNCF 旗下開源雲端原生專案的初期托管層級。1.0 版於 2024 年發布。

  Solanica 是由主導 OpenEverest 開發的團隊所創立的公司，負責提供圍繞該軟體的商業支援與服務。在治理轉型後，Percona 持續為專案貢獻工程資源。

  ## 社群與貢獻者

  根據專案方表示，自 2026 年初至今，已有超過 80 名開發者為 OpenEverest 做出貢獻。具名貢獻者來自 Red Hat、Viettel、FerretDB、Percona 與 Solanica，另有多位獨立開發者參與其中。

  OpenEverest 維護者暨 Solanica 執行長 Sergey Pronin 將此次架構轉變定性為專案成為業界標準的先決條件。「各團隊希望有一套一致的方式在 Kubernetes 上執行所有資料庫，而不是每種引擎各有一套獨立工具。要成為那個標準，OpenEverest 就不能繼續是一個只支援固定資料庫清單的產品，而必須成為任何人都能延伸的平台。」Pronin 表示。

  Percona 雲端原生業務總經理 Kate Obiidykhata 則表示，轉向社群治理加速了開發進程。「企業喜歡資料庫即服務的做法，但不喜歡被綁架或失去控制。OpenEverest 提供了這種靈活性，讓團隊能夠快速部署、自動化資料庫管理，同時避免被特定服務供應商所綁定。」Obiidykhata 說。

  ## 早期部署案例：Viettel

  越南電信業者 Viettel 正以 OpenEverest 作為其在越南運營的雲端資料庫服務的基礎。該公司在 OpenEverest 之上運行自有的資料庫即服務（DBaaS）控制平面，透過它標準化在 Kubernetes 上跨多個資料庫引擎的佈建、備份與監控作業。

  Viettel Networks 雲端工程師 Tan Huy Nguyen 表示，公司選擇採用統一的運算子層，而非分別整合各引擎的運算子。「OpenEverest 運算子位於我們自有 DBaaS 控制平面之下，因此每個引擎都透過相同的介面進行佈建，備份與升級等生命週期作業在各引擎間保持一致，當我們新增更多引擎時，運維負擔也得以降低。」Nguyen 說。他補充，v2 供應商模型預期將讓 Viettel 能更快速新增引擎，同時維持各引擎間的相互隔離。

  ## 產業意義

  模組化供應商模型使 OpenEverest 從一個由固定支援引擎清單定義的平台，轉變為以平台本身作為共同基礎，資料庫廠商或運算子無需與核心專案協調即可加以延伸。這種動態——一個任何引擎均可接入的共享佈建、備份、監控與存取控制層——與商業雲端資料庫服務的做法如出一轍，但將其定位為可在自有 Kubernetes 叢集上運行的可攜式基礎設施。

  該專案目前處於 alpha 階段，意味著在穩定版本發布之前，架構與 API 仍有可能調整。
date: "2026-12-25"
source_published: "2026-12-24T08:30:00.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead OpenEverest 2.0 adds modular Kubernetes database platform (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenter.news/story/openeverest-2-0-adds-modular-kubernetes-database-platform"
    title: "OpenEverest 2.0 adds modular Kubernetes database platform"
    trust: 3
    type: primary
    published_at: "2026-12-24T08:30:00.000Z"
  - url: "https://datacenternews.asia/story/openeverest-2-0-adds-modular-kubernetes-database-platform"
    title: "OpenEverest 2.0 adds modular Kubernetes database platform"
    trust: 3
    type: corroborating
    published_at: "2026-12-24T08:30:00.000Z"
---
