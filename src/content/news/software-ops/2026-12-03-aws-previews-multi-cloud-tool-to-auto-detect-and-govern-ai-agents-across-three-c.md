---
title_en: "AWS Previews Multi-Cloud Tool to Auto-Detect and Govern AI Agents Across Three Clouds"
title_zh: "AWS預覽跨三大雲端的AI代理自動偵測與治理工具"
summary_en: "Amazon Web Services previewed Continuum for agents at re:Invent 2026 in Las Vegas, a tool that automatically discovers AI agents running on AWS, Microsoft Azure, and Google Cloud and reports security risks where agent permissions exceed what their design requires."
summary_zh: "亞馬遜網路服務（AWS）於2026年re:Invent大會上預覽「AWS Continuum for agents」，這款多雲端工具能自動探索並偵測分散在AWS、Microsoft Azure及Google Cloud上運行的AI代理，並針對權限超出設計需求的代理提出安全風險報告。"
body_en: |
  Amazon Web Services previewed **AWS Continuum for agents** at its annual re:Invent 2026 conference in Las Vegas, announcing a multi-cloud capability that automatically detects AI agents operating across AWS, Microsoft Azure, and Google Cloud, then analyzes each agent for overprivileged access and other security risks.

  ## The problem the tool addresses

  As enterprise AI agent deployments expand, AWS said organizations currently have no practical means to identify which agents are running across their environments, what permissions those agents hold, or whether individual agents carry security vulnerabilities. That gap, AWS said, creates meaningful security risk as agent counts grow.

  ## What Continuum for agents does

  The tool performs automatic discovery of agents across all three major cloud platforms. Once an agent is detected, Continuum for agents catalogues the AI model, framework, tools, and identity associated with that agent, then analyzes the agent's intended purpose. If the permissions assigned to an agent are judged to exceed what that purpose requires, the system produces a report describing the specific security issues.

  For agents running on AWS specifically, the product offers additional controls: automatic enrollment into an **Agent Registry** (a centralized catalog of known agents), policy creation support through **AWS Greenlight**, application of **Prompt Protection** (a control against malicious instruction injection attacks), and integration with existing AWS governance tooling.

  ## Significance for enterprise cloud operations

  The announcement reflects a recognized gap in enterprise security tooling: standard cloud asset inventories were not built to track agentic workloads, which may spawn dynamically, operate across providers, and act autonomously with elevated credentials. By extending discovery to Azure and Google Cloud alongside AWS, the tool is positioned for organizations running agents in heterogeneous environments rather than a single-vendor stack.

  AWS Continuum for agents is currently available in preview.
body_zh: |
  亞馬遜網路服務（AWS）在拉斯維加斯舉行的年度re:Invent 2026大會上，預覽了**AWS Continuum for agents**，宣布推出一項多雲端功能，能自動偵測在AWS、Microsoft Azure及Google Cloud三大平台上運行的AI代理，並針對每個代理分析是否存在過度授權存取及其他安全風險。

  ## 此工具所解決的問題

  AWS指出，隨著企業AI代理的部署規模持續擴大，目前各組織實際上缺乏有效手段，無從掌握哪些代理正在各自的環境中運行、這些代理持有哪些權限，以及個別代理是否存在安全漏洞。AWS表示，隨著代理數量不斷增長，這項缺口已形成不容忽視的安全風險。

  ## Continuum for agents 的功能

  此工具可跨三大主要雲端平台自動探索代理。一旦偵測到某個代理，Continuum for agents 便會建立該代理所使用的AI模型、框架、工具及身分識別的完整目錄，並分析該代理的預定用途。若系統判定指派給某代理的權限超出其用途所需，便會產生一份報告，詳細說明具體的安全問題。

  針對在AWS上運行的代理，此產品另提供更多進階控管功能：自動加入**代理登錄目錄**（Agent Registry，一個已知代理的集中式目錄）、透過**AWS Greenlight**支援政策建立、套用**提示詞防護**（Prompt Protection，一種防範惡意指令注入攻擊的控制機制），以及整合現有AWS治理工具。

  ## 對企業雲端營運的重要意義

  此次發布反映出企業安全工具領域一個廣受認可的缺口：標準的雲端資產清單並非為追蹤代理式工作負載而設計，這類工作負載可能動態衍生、跨供應商運行，且以提升後的憑證自主執行操作。透過將自動探索範圍延伸至Azure與Google Cloud，此工具的定位是服務那些在異質環境（而非單一供應商架構）中運行代理的組織。

  AWS Continuum for agents 目前已開放預覽版使用。
date: "2026-12-03"
source_published: "2026-12-02T15:53:35.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: ["AWS", "Azure", "Google Cloud"]
trust:
  score: 3
  reasoning: "Single source: 野良AIエージェントを許さずAWS、Azure、Google Cloudで稼働するすべてのAIエージェントを自動的に検出、把握する「AWS Continuum for agents」プレビュー公開 (trust 3/5)."
sources:
  - url: "https://www.publickey1.jp/blog/26/aiawsazuregoogle_cloudaiaws_continuum_for_agents.html"
    title: "野良AIエージェントを許さずAWS、Azure、Google Cloudで稼働するすべてのAIエージェントを自動的に検出、把握する「AWS Continuum for agents」プレビュー公開"
    trust: 3
    type: primary
    published_at: "2026-12-02T15:53:35.000Z"
---
