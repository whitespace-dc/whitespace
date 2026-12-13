---
title_en: "NVIDIA Applies Test-Time Training to Robot AI, Enabling Long-Context Physical AI"
title_zh: "輝達將測試時訓練技術導入機器人AI，實現長情境實體AI"
summary_en: "NVIDIA researchers have integrated a technique called test-time training (TTT) into vision-language-action models for physical AI, allowing robots to handle tasks spanning roughly five minutes and learn new behaviors from in-context demonstration videos without per-site fine-tuning."
summary_zh: "輝達研究人員將「測試時訓練」（TTT）技術整合至實體AI的視覺語言動作模型，使機器人得以處理約五分鐘的長時程任務，並在推論階段直接從示範影片學習新行為，無需針對特定場域重新微調模型。"
body_en: |
  ## NVIDIA Brings Long-Context Capability to Robot Foundation Models

  NVIDIA researchers have applied test-time training (TTT) — a form of short-term memory that updates a model during inference rather than through separate retraining — to vision-language-action (VLA) models used in physical AI, according to a paper titled "RoboTTT: Context Scaling for Robot Policies" presented at CoRL 2026 and posted to arXiv (2607.15275) by Y. Jiang and co-authors. The technique enables robots to handle long-horizon tasks of approximately five minutes and to learn from demonstration videos supplied at runtime, the paper shows.

  ## The Problem TTT Is Solving

  Vision-language-action models are robot foundation models that process camera images and language instructions and output physical actions. World action models (WAMs) are a related class of robot policy model. According to Nikkei xTECH's reporting on the paper, both model families have until now been poorly equipped to retain information from earlier in an interaction — in effect, they have weak short-term memory over long task horizons.

  A standard architectural fix for extending memory in transformer-based models is the key-value (KV) cache, which stores intermediate computations so the model can attend to past inputs. The source describes TTT as avoiding the problems associated with KV cache scaling, though the specific nature of those problems in the robot-AI context is behind a paywall and not further detailed in the available text.

  ## What TTT Enables

  By embedding TTT inside a VLA, the NVIDIA team allowed the model to handle tasks that run for roughly five minutes — substantially longer than what current VLA or WAM architectures support, according to the article. The system also supports in-context learning (ICL), a capability in which a robot is shown a demonstration video at inference time and can imitate the demonstrated behavior in a single pass, without the operator collecting new training data or fine-tuning the model for the specific site or task. The source cites assembly tasks as one domain where the approach produced significant performance gains.

  ## Context Gap Between Frontier and Physical AI

  Frontier language models — the large general-purpose AI systems used in consumer and enterprise software — have reached context lengths of roughly one million tokens, meaning they can ingest a full book, a long video, or multiple Office documents in a single prompt, Nikkei xTECH notes. That headroom is wide enough that most users never approach the limit. Physical AI models have not kept pace with that expansion, the source says, leaving robot systems unable to draw on the same volume and variety of real-time information that makes general-purpose AI flexible.

  ## Why Context Length Matters for Robotics

  The practical consequence of a short context window in robot AI is that deploying a robot in a new environment typically requires collecting site-specific data and retraining or fine-tuning the underlying model — a process the source describes as roundabout and a barrier to real-world adoption. A robot that can instead accept a rich prompt — including demonstration footage, instructions, and environmental information — and adapt on the spot reflects what the source calls the inherent flexibility of AI. The article argues that a humanoid body is insufficient if the AI controlling it cannot generalize; closing the context-length gap between frontier models and physical AI is therefore a prerequisite for truly general-purpose robots.

  ## Significance

  The RoboTTT work, as reported by Nikkei xTECH, marks an early step in extending the long-context scaling trend that has reshaped frontier AI toward the physical-AI domain. If the approach generalizes, it would reduce the per-site integration burden that currently limits robot deployment and make ICL — learn-from-video imitation at runtime — a practical capability rather than a research demonstration. The paper was presented at CoRL 2026 and is available at arXiv identifier 2607.15275.
body_zh: |
  ## 輝達為機器人基礎模型帶來長情境能力

  根據Y. Jiang等人發表於arXiv（編號2607.15275）並在CoRL 2026發表的論文〈RoboTTT: Context Scaling for Robot Policies〉，輝達研究人員已將測試時訓練（test-time training，TTT）——一種在推論過程中更新模型、而非透過獨立重新訓練的短期記憶機制——應用於實體AI所使用的視覺語言動作（vision-language-action，VLA）模型。該論文顯示，這項技術能讓機器人處理約五分鐘的長時程任務，並在執行期間從即時提供的示範影片中學習。

  ## TTT所解決的問題

  視覺語言動作模型是一種機器人基礎模型，能處理攝影機影像與語言指令，並輸出實體動作。世界動作模型（world action model，WAM）則是另一類相關的機器人策略模型。根據《日經xTECH》對該論文的報導，這兩類模型家族迄今在長時程任務互動中均難以保留先前的資訊——實際上，它們在漫長任務過程中的短期記憶能力相當薄弱。

  在以Transformer為基礎的模型中，擴展記憶的標準架構解法是鍵值（key-value，KV）快取，透過儲存中間運算結果，讓模型得以關注過去的輸入。該報導指出TTT能避免KV快取擴展所帶來的問題，惟其在機器人AI情境下的具體問題細節位於付費牆後，現有公開資料未進一步說明。

  ## TTT所帶來的能力

  輝達團隊將TTT嵌入VLA後，模型得以處理約五分鐘的任務——根據該報導，這遠比現有VLA或WAM架構所能支援的時程更長。該系統同時支援情境內學習（in-context learning，ICL）：機器人在推論階段觀看一段示範影片後，即可在單次執行中模仿示範行為，無需操作人員收集新的訓練資料，也無需針對特定場域或任務進行模型微調。報導指出，在組裝任務領域，此方法帶來了顯著的效能提升。

  ## 前沿AI與實體AI之間的情境差距

  《日經xTECH》指出，用於消費者與企業軟體的大型通用AI系統——前沿語言模型——的情境長度已達約一百萬個token，意味著這些模型能在單一提示中消化一整本書、一段長影片或多份Office文件，且其餘裕已寬裕到大多數使用者根本不會觸及上限。然而，實體AI模型並未跟上這波擴展趨勢，導致機器人系統無法像通用AI那樣靈活地運用大量且多元的即時資訊。

  ## 情境長度對機器人技術的重要性

  機器人AI情境視窗短的實際後果，在於將機器人部署至新環境時，往往需要收集場域專屬資料並對基礎模型進行重新訓練或微調——報導將這道程序形容為迂迴繁瑣，也是阻礙機器人在現實世界普及的一大障礙。相較之下，若機器人能接受內容豐富的提示——包括示範影片、指令及環境資訊——並當場自主調適，正是報導所稱AI「與生俱來的靈活性」的體現。文章進一步指出，若控制人形機器人的AI無法舉一反三，僅有一具人形軀體並不足夠；因此，縮短前沿模型與實體AI之間的情境長度差距，是實現真正通用型機器人的先決條件。

  ## 重要意義

  根據《日經xTECH》的報導，RoboTTT研究標誌著將前沿AI長情境擴展趨勢延伸至實體AI領域的初步嘗試。若此方法能推廣至更廣泛的應用場景，將可降低目前限制機器人部署的場域整合負擔，並使情境內學習——即在執行期間透過觀看影片即時模仿——從研究演示成為實用能力。該論文已在CoRL 2026發表，並可透過arXiv編號2607.15275取得。
date: "2026-12-14"
source_published: "2026-12-09T20:00:00.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["Nvidia"]
trust:
  score: 3
  reasoning: "Single source: フィジカルAIでも長大コンテキストの時代へ　NVIDIAが新技術TTT適用、KVキャッシュ問題回避 (trust 3/5)."
sources:
  - url: "https://xtech.nikkei.com/atcl/nxt/mag/rob/18/012600001/00201/"
    title: "フィジカルAIでも長大コンテキストの時代へ　NVIDIAが新技術TTT適用、KVキャッシュ問題回避"
    trust: 3
    type: primary
    published_at: "2026-12-09T20:00:00.000Z"
---
