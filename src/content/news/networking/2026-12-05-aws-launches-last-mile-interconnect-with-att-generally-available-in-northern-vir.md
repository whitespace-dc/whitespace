---
title_en: "AWS launches last-mile interconnect with AT&T, generally available in Northern Virginia"
title_zh: "AWS 與 AT&T 最後一哩互連服務正式於北維吉尼亞上線"
summary_en: "Amazon Web Services has made its AWS Interconnect - last mile service with AT&T generally available in the Northern Virginia metro, enabling enterprises to connect facilities to AWS cloud regions through AT&T's existing network infrastructure without ordering new circuits or configuring routers."
summary_zh: "Amazon Web Services 宣布，AWS Interconnect 最後一哩服務與 AT&T 合作，已在北維吉尼亞都會區正式開放，企業可透過 AT&T 現有網路基礎架構將自有設施連接至 AWS 雲端區域，無需申請新線路或設定路由器。聖荷西站點預計於今年稍晚跟進上線。"
body_en: |
  Amazon Web Services (AWS) has launched AWS Interconnect - last mile with AT&T into general availability in the Northern Virginia metro area, the company announced December 4, 2026. A San Jose deployment is scheduled to follow later this year.

  The service lets customers connect a data center, branch office, or colocation facility to AWS using an AT&T circuit already installed at that site. No new physical circuit work, cross-connects, or router configuration is required. Bandwidth is provisioned on demand, scaling from 1 gigabit per second (Gbps) to 100 Gbps. Each connection spans two physically diverse locations with four redundant links and carries a service-level agreement (SLA) guaranteeing 99.99 percent availability.

  ## What the service replaces

  AWS VP of Network Services Robert Kennedy described the previous path to private cloud connectivity to Data Center Dynamics: customers had to contact a carrier to order a new circuit, route that circuit to an AWS Direct Connect point of presence (PoP) — a facility where enterprises plug into AWS's backbone — secure colocation space, and complete a cross-connect arrangement. "That process can be like 90 to 120 days on average for folks to do," Kennedy said.

  With the new service, a customer with an existing AT&T circuit enters their address in the AWS console and clicks to provision capacity on that same physical circuit. "They have to do absolutely nothing in terms of any new physical work, any new circuits, or think about where to go and interconnect," Kennedy said. "It's just a click of a button or an API call."

  ## Geographic scope

  AWS selected Northern Virginia and San Jose as its first two markets because they provide coverage for the two AWS cloud regions on the US East Coast and two on the US West Coast. "If you want to connect to those regions, then having that presence, it doesn't really matter if you're using the AT&T network to get over to us," Kennedy said. He indicated AWS may add further PoP locations to reduce latency between last-mile segments and regional cloud endpoints.

  ## Carrier ecosystem

  AT&T entered gated preview for the service in June 2026 and adopted the open specification that underpins it. The same AWS last-mile interconnect model is already generally available through Lumen; Megaport and Equinix are currently participating in preview.

  The AT&T general availability follows an expanded partnership the two companies announced in February 2026, under which AT&T committed to moving more workloads onto AWS and using Amazon's satellite fleet. AWS, in turn, gained access to new fiber connectivity between its data centers.

  ## Significance

  The service targets a recognized bottleneck in enterprise hybrid cloud adoption: the months-long lead time required to establish a private, dedicated link between on-premises infrastructure and a cloud region. By collapsing circuit provisioning into a console action on existing last-mile infrastructure, AWS removes the coordination steps — carrier orders, colo contracts, cross-connect scheduling — that have historically slowed private connectivity deployments.

  The multi-carrier structure of the program, with Lumen already live and Megaport and Equinix in preview alongside AT&T, indicates AWS is building the interconnect model as a carrier-agnostic platform rather than a bilateral arrangement with a single provider.

  AWS has targeted San Jose for general availability later in 2026, with additional PoP locations under consideration after that.
body_zh: |
  Amazon Web Services（AWS）於 2026 年 12 月 4 日宣布，AWS Interconnect 最後一哩服務與 AT&T 合作，已在北維吉尼亞都會區正式上線。公司亦預計在今年稍晚將服務擴展至聖荷西。

  此服務讓客戶得以利用原本已安裝於現場的 AT&T 線路，將資料中心、分公司或共置機房連接至 AWS，無需新增實體線路、交叉連接或設定路由器。頻寬可按需佈建，從每秒 1 Gbps 擴展至 100 Gbps。每條連線跨越兩個實體分離的位置，配備四條備援鏈路，並附有服務水準協議（SLA），保證 99.99% 的可用率。

  ## 此服務取代的舊有流程

  AWS 網路服務副總裁 Robert Kennedy 向《Data Center Dynamics》說明過去建立私有雲連線的完整程序：客戶必須聯繫電信業者申請新線路，將線路引導至 AWS Direct Connect 存在點（PoP）——也就是企業接入 AWS 骨幹網路的機房設施——租用共置空間，並完成交叉連接安排。「平均來說，這整個過程通常需要 90 到 120 天，」Kennedy 表示。

  有了新服務，持有 AT&T 現有線路的客戶只需在 AWS 管理主控台輸入地址，點擊即可在同一條實體線路上佈建容量。「他們完全不需要進行任何新的實體施工、申請新線路，也不必煩惱要去哪裡互連，」Kennedy 說，「只要點一下按鈕，或呼叫一個 API 就搞定了。」

  ## 地理涵蓋範圍

  AWS 選擇北維吉尼亞與聖荷西作為首批上線市場，因為這兩個城市分別涵蓋 AWS 在美國東岸的兩個雲端區域，以及美國西岸的兩個雲端區域。「如果你想連接這些區域，只要在那裡設有存在點，不管你是否透過 AT&T 網路接入我們，都不成問題，」Kennedy 說。他表示，AWS 未來可能增設更多 PoP 位置，以降低最後一哩路段與區域雲端端點之間的延遲。

  ## 電信商生態系統

  AT&T 於 2026 年 6 月進入此服務的封閉測試（gated preview）階段，並採用支撐該服務的開放規格。同一套 AWS 最後一哩互連模型已透過 Lumen 正式上線；Megaport 與 Equinix 目前也參與測試。

  AT&T 正式上線，是兩家公司在 2026 年 2 月宣布擴大合作夥伴關係後的最新進展。根據該合作，AT&T 承諾將更多工作負載遷移至 AWS，並使用亞馬遜的衛星服務；AWS 則因此獲得連結其資料中心的新光纖連線。

  ## 重要意義

  此服務針對的是企業混合雲採用的一大已知瓶頸：在地端基礎架構與雲端區域之間建立私有專用連線，往往需要耗費數個月的時間。透過將線路佈建化繁為簡、直接在現有最後一哩基礎架構上以主控台操作完成，AWS 移除了過去拖慢私有連線部署的繁瑣協調步驟——電信業者申請、共置合約、交叉連接排程等。

  此計畫的多電信商架構——Lumen 已正式上線，Megaport 與 Equinix 和 AT&T 同步進行測試——顯示 AWS 正將此互連模型建構成不依賴單一業者的通用平台，而非與特定業者的雙邊合作安排。

  AWS 已將聖荷西定為 2026 年稍晚正式上線的目標，之後亦在考慮增設更多 PoP 位置。
date: "2026-12-05"
source_published: "2026-12-04T17:50:15.000Z"
category: "networking"
secondary_categories: ["market"]
region: ["United States"]
vendor: ["AWS", "Equinix"]
trust:
  score: 3
  reasoning: "Single source: AWS launches Interconnect - last mile with AT&T (trust 3/5)."
sources:
  - url: "https://www.datacenterdynamics.com/en/news/aws-launches-interconnect-last-mile-with-att/"
    title: "AWS launches Interconnect - last mile with AT&T"
    trust: 3
    type: primary
    published_at: "2026-12-04T17:50:15.000Z"
---
