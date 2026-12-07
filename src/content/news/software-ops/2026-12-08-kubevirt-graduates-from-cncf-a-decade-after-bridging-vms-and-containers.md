---
title_en: "KubeVirt graduates from CNCF a decade after bridging VMs and containers"
title_zh: "KubeVirt獲CNCF畢業認證，十年橋接VM與容器正式成熟"
summary_en: "The Cloud Native Computing Foundation declared KubeVirt a graduated project on November 10, 2026, marking the open-source tool for running virtual machines alongside containers on Kubernetes as sufficiently mature after ten years of development. Version 1.9 of the project adds beta-stage GPU allocation and confidential VM support across AMD, Intel, and Arm hardware."
summary_zh: "雲端原生運算基金會（CNCF）於2026年11月10日宣布，KubeVirt正式晉升為畢業專案，象徵這套讓虛擬機與容器得以在Kubernetes上共存的開源工具，歷經十年發展已達生產環境所需的成熟度。最新的1.9版進一步新增GPU配置與機密虛擬機功能，支援AMD、Intel及Arm三大硬體平台。"
body_en: |
  The Cloud Native Computing Foundation (CNCF) announced on November 10, 2026 that KubeVirt, open-source software for running virtual machines on Kubernetes, has achieved graduated status, a designation the foundation applies to projects it considers sufficiently mature. The graduation comes ten years after the project first bridged virtual machine and container workloads, CNCF said in a post to its official account.

  "The project now provides a unified, production-ready control plane across VMs, containers, and accelerated AI infrastructure," CNCF said in the announcement.

  ## Why KubeVirt was built

  Kubernetes was designed as an orchestration tool for large numbers of containers. Not all existing applications can be containerized, however, which forces organizations to run separate virtual machine (VM) and container environments in parallel. That parallel operation increases management and operational complexity, according to the source.

  KubeVirt addresses that problem by enabling VMs to be operated and managed on Kubernetes the same way containers are, placing all workloads under a single Kubernetes-based control plane. The project also includes tooling to migrate existing VMs into a Kubernetes environment.

  Once migrated, those VMs can be deployed, scheduled, monitored, alerted on, and audited using standard Kubernetes-compatible tooling.

  ## What is new in KubeVirt 1.9

  The latest release, KubeVirt 1.9, advances several hardware and security-oriented capabilities at varying stages of readiness:

  - **GPU allocation** via Kubernetes Dynamic Resource Allocation (DRA): beta
  - **Confidential VMs** on AMD SEV (Secure Encrypted Virtualization): beta
  - **Confidential VMs** on Intel TDX (Trust Domain Extensions): alpha
  - **Confidential VMs** on Arm CCA (Confidential Compute Architecture): in development

  Confidential VMs allow workloads to remain encrypted during processing, not only at rest or in transit. The feature is designed for security-sensitive workloads.

  ## What the graduation means

  KubeVirt's CNCF graduation signals that the project has reached a level of stability and production readiness that organizations can rely on for critical workloads. The combination of GPU allocation support and confidential VM capabilities across multiple hardware architectures extends KubeVirt's reach into AI infrastructure deployments and regulated or sensitive computing environments.

  Further additions to GPU and confidential VM features are planned, according to the source.
body_zh: |
  雲端原生運算基金會（Cloud Native Computing Foundation，CNCF）於2026年11月10日正式宣布，專門用於在Kubernetes上運行虛擬機的開源軟體KubeVirt，已取得「畢業」（Graduated）專案地位——這是CNCF授予其認為已足夠成熟之專案的最高認定。距KubeVirt首度橋接虛擬機與容器工作負載，至今恰好十年，CNCF在其官方帳號的公告中如此表示。

  CNCF在聲明中指出：「這項專案如今提供橫跨虛擬機、容器與加速AI基礎設施的統一、生產就緒控制平面。」

  ## KubeVirt為何而生

  Kubernetes最初的設計定位，是協調編排大量容器的工具。然而，並非所有既有應用程式都能容器化，迫使許多組織同時維運兩套各自獨立的虛擬機（VM）與容器環境。這種並行維運方式，顯著增加了管理與營運的複雜度。

  KubeVirt正是為了解決這個問題而誕生——它讓虛擬機得以像容器一樣，在Kubernetes上進行操作與管理，將所有工作負載整合至單一的Kubernetes控制平面之下。此專案亦提供工具，協助將現有虛擬機遷移至Kubernetes環境。

  一旦完成遷移，這些虛擬機便可透過標準的Kubernetes相容工具進行部署、排程、監控、告警與稽核。

  ## KubeVirt 1.9版的新功能

  最新發布的KubeVirt 1.9版，針對多項硬體與資安相關能力進行強化，各項功能目前處於不同的成熟階段：

  - **GPU配置**（透過Kubernetes動態資源配置，DRA）：Beta測試階段
  - **機密虛擬機**（AMD SEV，安全加密虛擬化）：Beta測試階段
  - **機密虛擬機**（Intel TDX，信任域擴充）：Alpha測試階段
  - **機密虛擬機**（Arm CCA，機密運算架構）：開發中

  機密虛擬機的設計，讓工作負載在運算處理過程中也能保持加密狀態，而不僅限於靜態儲存或傳輸途中。這項功能主要針對對資安敏感的工作負載所設計。

  ## 畢業認證的意義

  KubeVirt獲得CNCF畢業認證，意味著這項專案已達到足夠的穩定性與生產就緒程度，讓各組織得以放心將其用於關鍵工作負載。GPU配置支援與跨多種硬體架構的機密虛擬機功能相互結合，進一步拓展了KubeVirt在AI基礎設施部署，以及受監管或高敏感運算環境中的應用版圖。

  據消息來源指出，GPU與機密虛擬機相關功能未來仍將持續擴充。
date: "2026-12-08"
source_published: "2026-12-07T15:14:26.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: ["AMD", "Intel"]
trust:
  score: 3
  reasoning: "Single source: Kubernetes上で仮想マシンを扱える「KubeVirt」、十分成熟したとしてCNCFの卒業プロジェクトに。今後もGPU対応改善や機密機能など強化継続 (trust 3/5)."
sources:
  - url: "https://www.publickey1.jp/blog/26/kuberneteskubevirtcncfgpu.html"
    title: "Kubernetes上で仮想マシンを扱える「KubeVirt」、十分成熟したとしてCNCFの卒業プロジェクトに。今後もGPU対応改善や機密機能など強化継続"
    trust: 3
    type: primary
    published_at: "2026-12-07T15:14:26.000Z"
---
