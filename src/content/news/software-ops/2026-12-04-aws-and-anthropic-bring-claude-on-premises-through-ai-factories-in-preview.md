---
title_en: "AWS and Anthropic bring Claude on-premises through AI Factories in preview"
title_zh: "AWS AI Factories預覽版問世，Claude首度登陸企業自有資料中心"
summary_en: "AWS and Anthropic have made Claude models available inside customers' own data centres for the first time through AWS AI Factories infrastructure, currently in preview. The companies also introduced Claude Managed Agents for Amazon Bedrock in preview, enabling enterprises to run Anthropic's agent service within their own AWS environments."
summary_zh: "AWS 與 Anthropic 宣布透過目前處於預覽階段的 AWS AI Factories 基礎架構，首度將 Claude 模型部署至客戶自有資料中心。兩家公司同步推出適用於 Amazon Bedrock 的 Claude Managed Agents 預覽版，讓企業得以在自有 AWS 環境中執行 Anthropic 的代理人服務。"
body_en: |
  AWS and Anthropic have made Claude models available inside customers' own data centres for the first time, deploying them through AWS AI Factories infrastructure currently in preview. The companies also introduced Claude Managed Agents for Amazon Bedrock in preview, enabling enterprises to run Anthropic's agent service within their own AWS environments.

  The announcements, which Publickey reported as part of AWS re:Invent 2026 coverage, extend the AWS AI Factories programme, introduced approximately one year ago, to include Anthropic's model family. The same programme also added support for OpenAI's models in the same announcement, according to Publickey.

  The offering targets organisations that must keep workloads within a defined security perimeter, including public-sector bodies, companies in regulated industries, and businesses subject to data sovereignty laws that restrict where information can be processed, DataCenterNews Asia Pacific reported.

  ## How AWS AI Factories works

  AWS AI Factories places dedicated AI computing infrastructure inside a customer's data centre. Customers supply facility space and power; AWS installs and operates servers, including AWS Trainium processors and NVIDIA GPUs, along with networking and storage, and manages the full environment. Customers access the infrastructure through the same Amazon Bedrock interfaces used in standard AWS public cloud regions and can use services including Amazon EC2, Amazon Bedrock, and Amazon SageMaker without data leaving their organisation, according to Publickey.

  The programme differs from AWS Outposts, an existing AWS service that also brings cloud infrastructure on-premises, in that AI Factories is focused on AI workloads and operates at larger scale, Publickey reported.

  Claude models available through the arrangement include Opus, Sonnet, Haiku, and Fable. Customers can also run Anthropic products including Claude Code, Claude Cowork, and the Claude chat experience on Amazon Bedrock within those environments, DataCenterNews Asia Pacific reported.

  ## Security architecture

  AWS Nitro v7 provides Zero Operator Access, a design that prevents AWS operators from accessing customer workloads, for both AWS Trainium and NVIDIA GPU environments, the company said. Amazon Bedrock applies the same Zero Operator Access standard during inference, meaning prompts and model outputs are not accessible to AWS operators or model providers.

  AWS said it is the only cloud provider that meets Anthropic's requirements for running Claude inside customer data centres. Each AI Factory provides dedicated capacity for a single customer or a defined trusted group, such as a government sovereign AI programme or a regulated research organisation. Capacity can be expanded as demand grows, AWS said.

  ## Early adopters

  Three organisations have disclosed plans to use the arrangement.

  Akbank, described as one of Türkiye's largest private banks, said the arrangement could support customer service and risk management while meeting local data residency requirements. "Like other banks in Türkiye, Akbank operates under strict local regulations on where its systems and data must reside. We see AWS AI Factories is an important opportunity to build the sovereign infrastructure we need in Türkiye to help shape the future of AI-powered banking in our region," said Gökhan Gökçay, executive vice president at Akbank.

  Brazilian legal technology company Forlex said the model addresses professional confidentiality and data protection obligations requiring sensitive client information to remain within a law firm's own infrastructure. "At Forlex, we build AI for the legal sector, where our customers' most confidential information has to stay under strict control. AWS's expertise in deploying and operating AI Factories makes it a natural next step in our partnership, letting us scale with confidence and bring frontier AI like Claude to high-stakes legal work without compromising data sovereignty," said Daniel Bichuetti, co-chief executive and chief technology officer at Forlex.

  Energy company Petrobras said it is examining the arrangement for both AI and high-performance computing (HPC) workloads, assessing technical feasibility and the economics of the model alongside its digital sovereignty requirements. "We are exploring AWS AI Factories as a way to bring cloud capabilities and cutting-edge AI technologies directly into our own data centres. This includes both the technical feasibility of HPC workloads and the economic aspects of the model, while taking into account Petrobras' digital sovereignty requirements," said Fabiano Sanches, head of cloud architecture at Petrobras.

  ## Claude Managed Agents for Amazon Bedrock

  The second element of the announcement is a managed agent service. Claude Managed Agents for Amazon Bedrock allows developers to define a model, instructions, tools, and skills; Claude then handles multi-step tasks over extended time periods. Amazon Bedrock runs the agent and stores its memory and session history, while tools and code remain within the customer's AWS account. Access is controlled through AWS Identity and Access Management, DataCenterNews Asia Pacific reported.

  The service provides enterprises a path to running extended AI-driven workflows without routing those operations through Anthropic's own infrastructure, which is relevant for organisations with strict controls over third-party data access.

  ## Industry context

  The arrangement marks an extension of the cloud operating model into customer-owned facilities, with AWS operating infrastructure on behalf of customers rather than requiring workloads to move into shared public cloud regions. For organisations in banking, energy, legal services, and public administration where data location is governed by regulation or policy, it provides access to frontier AI capabilities without relocating sensitive data.

  Both Claude on-premises through AWS AI Factories and Claude Managed Agents for Amazon Bedrock are currently available as preview services.
body_zh: |
  AWS 與 Anthropic 宣布，首度將 Claude 模型部署至客戶自有資料中心，透過目前正處於預覽階段的 AWS AI Factories 基礎架構實現。兩家公司同步推出適用於 Amazon Bedrock 的 Claude Managed Agents 預覽版，讓企業得以在自有 AWS 環境中執行 Anthropic 的代理人服務。

  相關公告由 Publickey 於 AWS re:Invent 2026 報導中揭露，此舉將 AWS AI Factories 計畫——約於一年前首次推出——延伸至涵蓋 Anthropic 的模型系列。據 Publickey 報導，同一公告中亦一併新增了對 OpenAI 模型的支援。

  此服務主要鎖定必須將工作負載限制在特定安全邊界內的機構，包括公部門單位、受監管產業的企業，以及須遵守資料主權法規（限制資訊在何處處理）的業者，DataCenterNews Asia Pacific 如此報導。

  ## AWS AI Factories 運作方式

  AWS AI Factories 將專屬 AI 運算基礎架構部署至客戶的資料中心。客戶提供設施空間與電力；AWS 則負責安裝並維運伺服器——包含 AWS Trainium 處理器與輝達（NVIDIA）GPU——以及網路與儲存設備，並全面管理整套環境。客戶透過與標準 AWS 公有雲區域相同的 Amazon Bedrock 介面存取該基礎架構，可使用 Amazon EC2、Amazon Bedrock 及 Amazon SageMaker 等服務，且資料全程不會離開客戶組織，Publickey 如此報導。

  此計畫與 AWS Outposts 有所區別——後者為 AWS 現有的本地部署雲端基礎架構服務——主要差異在於 AI Factories 專注於 AI 工作負載，並以更大規模運作，Publickey 報導指出。

  透過此方案可存取的 Claude 模型包括 Opus、Sonnet、Haiku 與 Fable。客戶亦可在該環境中於 Amazon Bedrock 上執行 Anthropic 旗下產品，包括 Claude Code、Claude Cowork，以及 Claude 對話體驗，DataCenterNews Asia Pacific 如此報導。

  ## 安全架構

  AWS Nitro v7 為 AWS Trainium 與輝達 GPU 環境均提供「零操作員存取」（Zero Operator Access）設計，可防止 AWS 操作員存取客戶工作負載，AWS 表示。Amazon Bedrock 在推論過程中亦採用相同的零操作員存取標準，意味著提示詞與模型輸出對 AWS 操作員或模型供應商均不可見。

  AWS 表示，自家是唯一符合 Anthropic 在客戶資料中心執行 Claude 之所有要求的雲端服務供應商。每座 AI Factory 皆為單一客戶或特定受信任群組提供專屬容量，例如政府主權 AI 計畫或受監管的研究機構。AWS 表示，容量可隨需求成長而擴充。

  ## 早期採用者

  目前已有三個組織公開表明採用意願。

  土耳其最大私人銀行之一 Akbank 表示，此方案有助於支援客戶服務與風險管理，同時符合當地資料在地化要求。Akbank 執行副總裁 Gökhan Gökçay 表示：「與土耳其其他銀行相同，Akbank 在系統與資料存放地點上受嚴格的當地法規規範。我們認為 AWS AI Factories 是在土耳其建構所需主權基礎架構的重要契機，有助於引領本區域 AI 驅動金融業的未來。」

  巴西法律科技公司 Forlex 表示，此方案解決了專業保密義務與資料保護要求——敏感客戶資訊必須留存於律師事務所自有基礎架構之內。Forlex 共同執行長暨技術長 Daniel Bichuetti 表示：「在 Forlex，我們專為法律業打造 AI，而我們客戶最機密的資訊必須受到嚴格管控。AWS 在部署和維運 AI Factories 方面的專業能力，使其成為我們合作關係自然延伸的下一步，讓我們得以放心擴展規模，並將 Claude 等前沿 AI 帶入高風險法律業務，同時不妥協於資料主權。」

  能源公司巴西國家石油公司（Petrobras）表示，正在評估將此方案應用於 AI 與高效能運算（HPC）工作負載，並就技術可行性、商業模式的經濟層面，以及數位主權需求進行全面評估。Petrobras 雲端架構主管 Fabiano Sanches 表示：「我們正在探索 AWS AI Factories，作為將雲端能力與尖端 AI 技術直接引入自有資料中心的途徑，包括評估 HPC 工作負載的技術可行性與商業模式的經濟層面，並兼顧 Petrobras 的數位主權要求。」

  ## 適用於 Amazon Bedrock 的 Claude Managed Agents

  此次公告的第二項內容為託管代理人服務。適用於 Amazon Bedrock 的 Claude Managed Agents 允許開發人員定義模型、指令、工具與技能，Claude 則負責處理跨越較長時間範圍的多步驟任務。Amazon Bedrock 負責執行代理人並儲存其記憶體與工作階段歷程，工具與程式碼則保留在客戶的 AWS 帳戶之內。存取管控透過 AWS Identity and Access Management（IAM）實現，DataCenterNews Asia Pacific 如此報導。

  此服務為企業提供一條執行延伸型 AI 驅動工作流程的途徑，且無需將相關操作路由至 Anthropic 自有基礎架構，對於嚴格管控第三方資料存取的機構而言，具有重要意義。

  ## 產業背景

  此方案標誌著雲端作業模式向客戶自有設施的進一步延伸——由 AWS 代表客戶在其設施中維運基礎架構，而非要求工作負載遷移至共用的公有雲區域。對於金融、能源、法律服務及公共行政等資料存放地點受法規或政策約束的機構而言，此方案提供了存取前沿 AI 能力的途徑，同時無需移動敏感資料。

  透過 AWS AI Factories 在本地部署執行的 Claude，以及適用於 Amazon Bedrock 的 Claude Managed Agents，目前均以預覽版服務形式提供。
date: "2026-12-04"
source_published: "2026-12-03T04:30:00.000Z"
category: "software-ops"
secondary_categories: ["compute"]
region: []
vendor: ["AWS", "Nvidia"]
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead AWS & Anthropic bring Claude on-premises for clients (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenternews.asia/story/aws-anthropic-bring-claude-on-premises-for-clients"
    title: "AWS & Anthropic bring Claude on-premises for clients"
    trust: 3
    type: primary
    published_at: "2026-12-03T04:30:00.000Z"
  - url: "https://www.publickey1.jp/blog/26/aws_ai_factoriesclaudeopenai_chatgpt.html"
    title: "「AWS AI Factories」、顧客のデータセンターでClaudeやOpenAI ChatGPTを提供へ"
    trust: 3
    type: corroborating
    published_at: "2026-12-03T15:29:28.000Z"
---
