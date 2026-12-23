---
title_en: "Google defines three Kubernetes deployment patterns for production AI agents"
title_zh: "Google 為 AI 代理定義三種 Kubernetes 部署模式"
summary_en: "Google has outlined three Kubernetes topologies for deploying AI agents on Google Kubernetes Engine, giving engineering teams a structured framework for matching isolation, security, and trust requirements to workload characteristics."
summary_zh: "Google 在 GKE 上針對 AI 代理部署提出三種 Kubernetes 拓撲模式，協助工程團隊依隔離等級、安全性與信任需求選擇適合的部署架構，為自主代理從實驗邁向生產環境提供結構化決策框架。"
body_en: |
  Google has published three Kubernetes deployment patterns for running AI agents in production on Google Kubernetes Engine (GKE), providing a structured framework for matching deployment topology to security, isolation, and operational requirements.

  The framework divides any AI agent into two functional parts: a reasoning loop, described as the agent's "brain," and isolated execution environments, described as its "hands." The core architectural decision in each pattern is whether those two parts run together in a single container, in separate environments, or across distinct trust boundaries, the company said.

  ## Three topologies

  The first pattern, co-located, places the reasoning loop and execution tools inside a single sandbox linked to a prepared workspace. Google said this suits tool-heavy workloads because agents can access local files directly rather than sending repeated requests over a network, reducing latency and simplifying file-system access.

  The co-located model also supports teams packaging existing command-line agent software into a single container image. Because reasoning and execution remain within one network boundary, the pattern fits private virtual private cloud (VPC) environments and air-gapped clusters — networks physically or logically isolated from the public internet. Credentials are not stored inside the sandbox; instead, API keys and tokens are injected at the egress gateway for approved outbound HTTPS calls, while workload identity is verified outside the container.

  The second pattern, decoupled, separates the reasoning loop from the execution sandbox. The planner runs in a trusted environment and can control one or more isolated sandboxes from the same workspace snapshot. Google said the design targets cases where untrusted code execution must remain isolated from model keys, runtime controls, and the main planning loop. It also covers scenarios where an external managed agent service operates sandboxes that remain inside a company's own VPC.

  The connection between planner and sandbox operates in one of two modes: the planner initiates a connection into the sandbox while outbound network access from the sandbox is blocked, or the sandbox opens an outbound connection to the planner while egress policy blocks all other destinations.

  The third pattern addresses multi-agent workflows, in which separate agent reasoning loops operate across distinct trust boundaries. The design allows organizations to assign different identities, permissions, budgets, and audit trails to different agents. Google cited two examples: a coding agent that hands work to an independent verifier so the same agent cannot approve its own pull request, and a user-facing agent that holds personal credentials delegating code execution to a shared cluster that never receives those credentials.

  ## How cross-boundary hand-offs work

  Google said cross-boundary hand-offs do not share live network sockets or process memory. Co-located sandboxes hand off work after suspension or exit through a disk boundary. Decoupled systems use a brokered control-plane protocol with immutable workspace snapshots — point-in-time copies of the working environment that cannot be altered after creation.

  ## Single runtime stack

  Google positioned the three patterns as runnable on a common platform rather than separate systems. Agent Substrate is the runtime layer that manages how agents run in sandboxes. AX — currently in developer preview — is the layer that defines the task and workspace an agent requires.

  Google described AX as a declarative environment that turns agents and their context into a portable specification compatible with different harnesses or containers. Developers define a task as the unit of work and a workspace that packages repositories, tools, and other context into a reusable snapshot. That separation allows the same manifest to move from a local development machine to GKE without rewriting the underlying specification.

  ## From prototype to production

  The announcement addresses a persistent challenge for teams moving autonomous agent projects from experimentation to live production. Production deployments require repeatable environments, methods to run untrusted code without exposing sensitive credentials, controls to prevent unattended loops from exhausting compute budgets, and ways to verify task completion, the company said.

  By defining three topologies with different isolation and trust properties, Google is giving GKE customers a decision framework tied to workload characteristics. According to the company, co-located deployments suit monolithic harnesses and air-gapped clusters, decoupled deployments fit higher-risk code execution and one-to-many sandbox arrangements, and multi-agent hand-offs suit multi-stage workflows that require separation of duties.

  The AX developer preview roadmap includes platform-enforced budgets, verification as a direct input to agent workflows, and higher-level tools for goal-oriented and swarm-style workloads.
body_zh: |
  Google 在 Google Kubernetes Engine（GKE）上發布了三種 Kubernetes AI 代理生產部署模式，提供一套結構化框架，讓工程團隊得以將部署拓撲與安全性、隔離等級及維運需求相互對應。

  該框架將任何 AI 代理劃分為兩個功能部分：推理迴圈（即代理的「大腦」）與隔離執行環境（即代理的「雙手」）。Google 表示，每種模式的核心架構決策，在於這兩個部分究竟執行於同一容器內、分離的環境，或是跨越不同的信任邊界。

  ## 三種拓撲模式

  第一種模式為「同址部署」（co-located），將推理迴圈與執行工具置於單一沙箱內，並連結至預備好的工作區。Google 表示，此模式適合工具密集型工作負載，因為代理可直接存取本機檔案，無需透過網路重複發送請求，從而降低延遲並簡化檔案系統存取。

  同址部署模式亦支援團隊將現有的命令列代理軟體打包至單一容器映像檔。由於推理與執行均在同一網路邊界內進行，此模式適用於私有虛擬私有雲（VPC）環境及氣隙隔離叢集——即與公共網際網路實體或邏輯隔離的網路。憑證不會儲存於沙箱內；API 金鑰與存取權杖僅在出口閘道注入，用於核准的對外 HTTPS 呼叫，工作負載身分則在容器外部進行驗證。

  第二種模式為「解耦部署」（decoupled），將推理迴圈與執行沙箱分離。規劃器在受信任的環境中執行，可透過相同的工作區快照控制一個或多個隔離沙箱。Google 表示，此設計針對的場景是不受信任的程式碼執行必須與模型金鑰、執行期控制項及主要規劃迴圈保持隔離，亦涵蓋外部受管代理服務操作沙箱、但沙箱仍置於企業自有 VPC 內的情境。

  規劃器與沙箱之間的連線支援兩種運作模式：一是由規劃器主動連入沙箱，同時封鎖沙箱的對外網路存取；二是由沙箱建立對外連線至規劃器，同時由出口策略封鎖所有其他目的地。

  第三種模式針對多代理工作流程，讓不同的代理推理迴圈在各自獨立的信任邊界內運作。此設計允許組織為不同代理指派不同的身分、權限、預算與稽核軌跡。Google 舉出兩個範例：一是程式碼代理將工作交給獨立驗證代理，確保同一代理無法核准自己的拉取請求（pull request）；二是面向使用者的代理持有個人憑證，但將程式碼執行委派至共用叢集，使共用叢集永遠無法取得這些憑證。

  ## 跨邊界任務交接機制

  Google 表示，跨邊界的任務交接不共享即時網路連接或程序記憶體。同址沙箱在暫停或結束後，透過磁碟邊界完成工作交接。解耦系統則採用具代理機制的控制平面協定，並搭配不可變的工作區快照——即工作環境在特定時間點的副本，建立後不可修改。

  ## 統一執行期堆疊

  Google 將三種模式定位為可在同一共同平台上執行，而非各自獨立的系統。Agent Substrate 是執行期層，負責管理代理在沙箱中的執行方式。AX 目前處於開發者預覽（developer preview）階段，是定義代理所需任務與工作區的層級。

  Google 將 AX 描述為宣告式環境，能將代理及其情境轉化為可攜式規格，與不同的執行框架或容器相容。開發者將任務定義為工作單元，並建立工作區，將程式碼倉庫、工具及其他情境打包為可重複使用的快照。這種分離方式使同一份清單可從本機開發機器移轉至 GKE，而無需重寫底層規格。

  ## 從原型邁向生產環境

  此次發布正面回應了工程團隊將自主代理專案從實驗階段推進至正式生產環境的長期挑戰。Google 表示，生產環境部署需要可重複的執行環境、在不暴露敏感憑證的前提下執行不受信任程式碼的方法、防止無人值守迴圈耗盡運算預算的控制機制，以及驗證任務完成的方式。

  透過定義三種具有不同隔離性與信任屬性的拓撲，Google 為 GKE 客戶提供了與工作負載特性掛鉤的決策框架。Google 指出：同址部署適合單體式執行框架與氣隙隔離叢集；解耦部署適合較高風險的程式碼執行及一對多沙箱配置；而多代理交接則適合需要職責分離的多階段工作流程。

  AX 開發者預覽路線圖包含平台強制執行的預算管控、直接作為代理工作流程輸入的驗證機制，以及面向目標導向式（goal-oriented）與群體式（swarm-style）工作負載的高階工具。
date: "2026-12-24"
source_published: "2026-12-23T16:45:00.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead Google outlines three Kubernetes patterns for AI agents (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenter.news/story/google-outlines-three-kubernetes-patterns-for-ai-agents"
    title: "Google outlines three Kubernetes patterns for AI agents"
    trust: 3
    type: primary
    published_at: "2026-12-23T16:45:00.000Z"
  - url: "https://datacenternews.asia/story/google-outlines-three-kubernetes-patterns-for-ai-agents"
    title: "Google outlines three Kubernetes patterns for AI agents"
    trust: 3
    type: corroborating
    published_at: "2026-12-23T16:45:00.000Z"
---
