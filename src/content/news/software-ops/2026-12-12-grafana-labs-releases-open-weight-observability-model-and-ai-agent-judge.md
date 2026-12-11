---
title_en: "Grafana Labs releases open-weight observability model and AI agent judge"
title_zh: "Grafana Labs 推出開放權重可觀測性模型與 AI 代理裁判"
summary_en: "Grafana Labs has launched two AI models — O11y-1 Flash, an open-weight model for observability tasks that runs on customer infrastructure, and Gavel-1, a set of decision models for evaluating whether AI agents completed their assigned work."
summary_zh: "Grafana Labs 推出兩款 AI 模型：O11y-1 Flash 是專為可觀測性任務設計的開放權重模型，可在客戶自有基礎架構上運行；Gavel-1 則是一系列決策模型，負責評估 AI 代理程式是否確實完成了所交付的任務。"
body_en: |
  Grafana Labs has launched two AI models targeting the growing use of large language model (LLM) tools in infrastructure operations: O11y-1 Flash, an open-weight model that runs observability workloads on a customer's own infrastructure, and Gavel-1, a family of decision models that assess whether an AI agent successfully completed a task.

  The company framed the release as a direct response to problems surfaced in its 2026 State of Observability Report, which found that 80% of respondents are building or operating LLM-powered features. The survey identified unclear cost attribution, cited by 25% of respondents, and unpredictable output quality, cited by 23%, as the leading pain points.

  ## O11y-1 Flash: an observability-specific model for self-hosted deployment

  O11y-1 Flash is designed to perform tasks central to observability work: locating data sources, creating dashboards from natural language prompts, writing queries, and examining metrics, logs, and traces during incident investigations. The model runs on a team's own infrastructure, so telemetry data does not need to be sent to a third-party model API and remains under the customer's access controls.

  Grafana released the model weights under the Apache 2.0 licence, allowing teams to adapt the model to their own environments. The model was fine-tuned from Qwen3.8-27B — a base open-weight model — using 11,976 assistant-turn examples drawn from working agent sessions generated through internal evaluation tasks with synthetic data, the company said.

  On Grafana's internal o11y-bench benchmark, which covers dashboarding, investigation, and query tasks, O11y-1 Flash completed 52 of 64 tasks correctly across all three attempts. Grafana compared that result with 41 of 64 for the highest-ranking Qwen3.8-27B result on the o11y-bench 1.1 leaderboard.

  Grafana used Fireworks' inference platform to generate and curate the training data for the model and to serve model candidates during evaluation and internal use.

  "We started with a practical question: if we taught a smaller open weight model the work our observability agents actually do, how much more useful could it be to the agents teams already run?" said Sean Porter, distinguished engineer at Grafana Labs.

  Dmytro Dzhulgakov, co-founder of Fireworks, said the collaboration reflects a broader shift in what domain-specialized teams can achieve with open models. "Open models have reached the point where a team that knows its domain deeply can build something specialized and own it," he said.

  ## Gavel-1: judging whether agents completed their work

  The second product, Gavel-1, addresses a different problem: determining after the fact whether an AI agent did what it was asked to do. Grafana said agents can produce answers that appear plausible and arrive quickly while still being wrong, and that in such cases there may be no explicit error signal. Reviewing every agent conversation manually would be impractical at scale, the company said.

  Gavel-1 models are designed to review agent interactions and return one of three verdicts: failed, partly succeeded, or passed.

  The product line has three tiers. The largest, Gavel-1, is fine-tuned from a base called Decider 1.3 and is available in private preview within Grafana Cloud Agent Observability, Grafana's managed cloud service. Two smaller variants — Gavel-1 Flash and Gavel-1 Nano — are open-weight models available for customers to download and run on their own infrastructure.

  On JudgeBench, an internal benchmark covering hundreds of sessions across 94 tasks, Gavel-1 scored 88 on a 100-point scale, compared with 66 for the previous decision model, according to Grafana. The company said the model delivered a verdict in approximately 1.1 seconds, versus 4.5 seconds via the previous model's API, at roughly a quarter of the estimated cost per session.

  "Handing a task to an agent is the easy part. The hard part is knowing afterward whether it did the job," said Yasir Ekinci, principal software engineer at Grafana Labs.

  ## What the launches signal for observability tooling

  The two releases reflect a widening concern in infrastructure operations: as AI agents take on more tasks — writing queries, building dashboards, investigating incidents — teams need both models tailored to those specific tasks and mechanisms to verify agent output. Grafana's approach addresses both sides of that problem with purpose-built, domain-specific models rather than general-purpose LLMs accessed through third-party APIs.

  The open-weight licensing of O11y-1 Flash and the two smaller Gavel variants gives operators the option to run AI components entirely within their own environments, avoiding the data-residency and cost-attribution concerns the company's survey identified as top challenges.

  Mat Ryer, senior director of AI at Grafana Labs, said the company intends to support both self-hosted and fully managed deployments. "Either way, you should have access to the best AI for the job. That takes real investment in building models, not just buying access to someone else's," he said.

  Gavel-1 in its largest form remains in private preview in Grafana Cloud, with the open-weight Flash and Nano versions available for immediate self-hosted use.
body_zh: |
  Grafana Labs 推出兩款鎖定基礎架構維運大型語言模型（LLM）工具應用的 AI 模型：O11y-1 Flash 是一款可在客戶自有基礎架構上執行可觀測性工作負載的開放權重模型；Gavel-1 則是一個決策模型家族，負責評估 AI 代理程式是否成功完成所交付的任務。

  該公司將此次發布定位為對其《2026 可觀測性現狀報告》所揭示問題的直接回應。報告顯示，80% 的受訪者正在建置或運營以 LLM 為核心的功能。調查指出，不明確的成本歸因（25% 的受訪者提及）與難以預測的輸出品質（23% 的受訪者提及），是最主要的兩大痛點。

  ## O11y-1 Flash：專為可觀測性任務設計的自託管模型

  O11y-1 Flash 的設計目標是執行可觀測性工作的核心任務：定位資料來源、依據自然語言提示建立儀表板、撰寫查詢語句，以及在事故調查期間檢視指標、日誌與追蹤資料。由於模型在團隊自有基礎架構上運行，遙測資料無需傳送至第三方模型 API，可持續受客戶的存取控制機制保護。

  Grafana 以 Apache 2.0 授權條款發布模型權重，允許各團隊依照自身環境對模型進行調整。該公司表示，此模型係從開放權重基礎模型 Qwen3.8-27B 微調而來，訓練資料為 11,976 筆助理對話輪次範例，取自透過合成資料進行內部評測任務所產生的實際代理程式作業記錄。

  在 Grafana 內部的 o11y-bench 評測基準上——涵蓋儀表板建置、事故調查及查詢任務——O11y-1 Flash 在三次嘗試中共完成 64 題中的 52 題。Grafana 將此成績與 o11y-bench 1.1 排行榜上 Qwen3.8-27B 最高排名結果的 64 題中 41 題相比較。

  Grafana 使用 Fireworks 的推論平台來生成並精選模型訓練資料，並在評估及內部使用期間為模型候選版本提供服務。

  Grafana Labs 傑出工程師 Sean Porter 表示：「我們從一個實際問題出發：如果讓一個較小的開放權重模型學習我們可觀測性代理程式實際執行的工作，對於各團隊現有的代理程式來說，它能帶來多少更大的價值？」

  Fireworks 共同創辦人 Dmytro Dzhulgakov 表示，此次合作反映了領域專精團隊在開放模型上所能達成的更廣泛轉變。「開放模型已發展到這樣的程度：一支深入了解自身領域的團隊，可以打造出專屬的東西並完全掌握它，」他說。

  ## Gavel-1：判斷代理程式是否確實完成任務

  第二項產品 Gavel-1 解決的是另一個問題：事後判斷 AI 代理程式是否確實執行了被交付的任務。Grafana 指出，代理程式可能給出看似合理且回應迅速的答案，實際上卻是錯誤的，而在這種情況下，往往不會有明確的錯誤信號。該公司表示，在規模化的情況下，逐一人工審查每一段代理程式對話並不切實際。

  Gavel-1 模型的設計目標是審查代理程式互動記錄，並回傳三種裁定之一：失敗、部分成功或通過。

  此產品線分為三個層級。最大型的 Gavel-1 從名為 Decider 1.3 的基礎模型微調而來，目前以私人預覽形式在 Grafana 的託管雲端服務 Grafana Cloud Agent Observability 中提供。兩款較小的變體——Gavel-1 Flash 與 Gavel-1 Nano——則是開放權重模型，可供客戶下載並在自有基礎架構上運行。

  在 JudgeBench 內部評測基準（涵蓋橫跨 94 項任務的數百場對話記錄）上，Gavel-1 在百分制中獲得 88 分，相較之下前一代決策模型為 66 分。據 Grafana 表示，此模型的裁定回應時間約為 1.1 秒，前一代模型透過 API 則需 4.5 秒，且每場對話的估計成本約為前者的四分之一。

  Grafana Labs 首席軟體工程師 Yasir Ekinci 表示：「將任務交給代理程式是容易的部分，難的是事後確認它是否確實完成了工作。」

  ## 此次發布對可觀測性工具生態系的意義

  這兩項發布反映出基礎架構維運領域日益擴大的隱憂：隨著 AI 代理程式承擔更多任務——撰寫查詢、建置儀表板、調查事故——各團隊既需要針對這些特定任務量身打造的模型，也需要驗證代理程式輸出結果的機制。Grafana 的做法透過專為特定領域打造的模型來解決這兩個面向的問題，而非透過第三方 API 存取通用型大型語言模型。

  O11y-1 Flash 以及兩款較小型 Gavel 變體的開放權重授權，讓維運人員可以選擇在自有環境中完全部署 AI 元件，藉此規避該公司調查所指出的資料主權疑慮與成本歸因難題。

  Grafana Labs 人工智慧資深總監 Mat Ryer 表示，該公司打算同時支援自託管與全託管部署。「無論哪種方式，你都應該能夠存取最適合這項工作的 AI。這需要在模型建置上投入真正的心力，而不只是取得他人的存取授權，」他說。

  最大型的 Gavel-1 目前仍以私人預覽形式在 Grafana Cloud 上提供，而開放權重的 Flash 與 Nano 版本則可立即供自託管使用。
date: "2026-12-12"
source_published: "2026-12-11T17:15:00.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead Grafana launches AI models for observability & agents (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenter.news/story/grafana-launches-ai-models-for-observability-agents"
    title: "Grafana launches AI models for observability & agents"
    trust: 3
    type: primary
    published_at: "2026-12-11T17:15:00.000Z"
  - url: "https://datacenternews.asia/story/grafana-launches-ai-models-for-observability-agents"
    title: "Grafana launches AI models for observability & agents"
    trust: 3
    type: corroborating
    published_at: "2026-12-11T17:15:00.000Z"
---
