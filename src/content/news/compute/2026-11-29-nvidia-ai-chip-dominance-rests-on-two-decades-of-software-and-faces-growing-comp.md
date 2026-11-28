---
title_en: "Nvidia AI chip dominance rests on two decades of software and faces growing competition"
title_zh: "輝達AI晶片霸主地位奠基於二十年軟體積累，如今面臨日益激烈競爭"
summary_en: "Nvidia's graphics processing units have become the central hardware of AI training, a position built on its CUDA software platform and a landmark 2012 research result, as the company now faces rival chipmakers and U.S. export controls tied to China."
summary_zh: "輝達的繪圖處理器（GPU）已成為AI訓練的核心硬體，這一地位建立在CUDA軟體平台與2012年的里程碑研究成果之上；如今，該公司正面臨競爭晶片廠商的挑戰，以及美國因黃仁勳捲入爭議而收緊的對中出口管制。"
body_en: |
  Nvidia's graphics processing units have become the dominant hardware of the artificial intelligence industry, a position built over two decades through proprietary software, a landmark research result, and explosive demand from companies racing to train ever-larger AI models. That dominance has also made the company a focal point in U.S.-China technology competition, with the Trump administration tightening export controls on advanced chips following a controversy involving Nvidia chief executive Jensen Huang.

  ## Why GPUs outperform standard processors for AI

  A graphics processing unit, or GPU, differs fundamentally from a central processing unit, or CPU, in how it handles computation. CPUs are designed to execute a wide variety of complex tasks quickly, handling a few at a time. GPUs perform simpler mathematical operations — such as multiplying two sets of numbers — but can run many of those operations simultaneously, in parallel.

  That parallel architecture is well suited to neural network training, the process behind today's chatbots and image generators. Training a neural network involves repeatedly multiplying enormous grids of numbers; today's top AI GPUs can perform more than a quadrillion — a thousand trillion — such operations per second, according to Jeffrey Young, a principal research scientist at Georgia Institute of Technology's Partnership for an Advanced Computing Environment.

  ## From gaming hardware to AI infrastructure

  Early GPUs were designed exclusively for drawing graphics, and Nvidia dominated the market for those chips in the late 1990s and 2000s. The hardware remained limited to that purpose until researchers at Stanford University built software tools in the early 2000s that allowed programmers to run other types of calculations on GPU hardware.

  That work provided the foundation for Nvidia's Compute Unified Device Architecture, known as CUDA, released in 2007. CUDA gave scientists and engineers a way to run scientific and general-purpose programs on the GPU's parallel processing model.

  The second turning point came in 2012, when AlexNet — a neural network trained on two Nvidia GPUs — won the ImageNet challenge, an annual competition to identify objects in photographs. AlexNet made far fewer errors than any competitor, demonstrating that GPUs made it practical to train neural networks large enough to outperform older techniques. AI researchers rapidly adopted GPUs as their standard hardware after that result.

  Because Nvidia had spent years building CUDA and the software ecosystem around it, it was positioned to capture more of the subsequent AI demand than competitors. Nvidia and other chipmakers then redesigned GPUs specifically for AI, adding hardware for the matrix multiplication at the core of neural network math, using reduced-precision numbers to improve training speed, and adding larger amounts of fast memory to keep chips supplied with data.

  ## The transformer and the generative AI wave

  In 2017, Google researchers introduced the transformer, a neural network architecture originally designed for language translation. Transformers proved to improve in accuracy as model and dataset size increased, and that design became the foundation for today's generative AI systems.

  The transformer's scalability has fueled a wave of AI companies — U.S.-based OpenAI, Anthropic, Meta, Google, and xAI, as well as Chinese companies DeepSeek, Alibaba, and Baidu — all building large data centers filled with high-end GPUs to train next-generation foundation models. Foundation models such as Google's Gemini, Anthropic's Claude Fable, and OpenAI's GPT Astra are large neural networks capable of reasoning, writing code, and analyzing information in response to plain-language instructions. The companies building them are betting that the best models will automate much of the world's information work and generate large economic returns.

  Nvidia generates most of its profit from selling the chips and software other companies use to build those models, and the AI boom has produced record profits for the company.

  ## Competitors challenging Nvidia's position

  Nvidia's dominance is not unchallenged. AMD also manufactures GPUs and has built competing AI products. Google designs its own AI chips, called tensor processing units, or TPUs. Cloud companies are designing proprietary chips, and startups are developing alternatives promising to run AI workloads more cheaply and with lower power consumption. Whether Nvidia's accumulated software and hardware advantages can hold off those challengers is, in Young's description, one of the biggest open questions in the industry.

  ## Export controls and supply chain concentration

  The scale of AI hardware demand has drawn U.S. government scrutiny of Nvidia's sales. The Trump administration tightened export controls on advanced GPUs in the immediate aftermath of a scandal involving Huang's alleged relationship with a Chinese spy — a controversy that also involved his ouster and subsequent reinstatement as chief executive.

  Supply chain concentration presents a separate risk. The most advanced AI chips, including Nvidia's, are fabricated almost entirely by Taiwan Semiconductor Manufacturing Co., known as TSMC, concentrating production in a single manufacturer. Surging demand for AI hardware has also strained supplies of memory chips, with shortages reaching gaming graphics cards and smartphones.

  AI data centers require substantial amounts of electricity, raising questions about power costs and environmental impacts on local communities.

  Demand for AI chips is expected to continue growing as leading AI companies compete to build more capable models, while AMD, cloud companies, and startups press efforts to displace Nvidia as the industry's primary hardware supplier.
body_zh: |
  輝達（Nvidia）的繪圖處理器（GPU）已成為人工智慧產業的主導硬體，這一地位歷經二十年的專有軟體積累、一項里程碑式的研究成果，以及各大企業爭相訓練更大型AI模型所帶動的爆炸性需求，方才確立。然而，這份主導地位也使輝達成為美中科技競爭的焦點——繼輝達執行長黃仁勳捲入爭議之後，川普政府隨即收緊了對先進晶片的出口管制。

  ## GPU為何在AI運算上優於標準處理器

  繪圖處理器（GPU）與中央處理器（CPU）在運算方式上存在根本差異。CPU的設計目標是快速處理各類複雜工作，每次同時執行的任務數量有限；GPU執行的則是相對簡單的數學運算——例如對兩組數字進行乘法——但能夠同時並行地執行大量此類運算。

  這種並行架構非常適合神經網路訓練，也就是當今聊天機器人與圖像生成器背後的核心技術。訓練一個神經網路，需要反覆對龐大的數字矩陣進行乘法運算；根據喬治亞理工學院先進運算環境夥伴計畫首席研究科學家傑弗里·楊（Jeffrey Young）的說法，當今頂尖AI GPU每秒可執行超過一千兆次此類運算，相當於一兆的一千倍。

  ## 從遊戲硬體到AI基礎設施

  早期的GPU專為繪製圖形而設計，輝達在1990年代末至2000年代稱霸這一市場。這類硬體原本只能用於圖形用途，直到2000年代初，史丹佛大學的研究人員開發出相關軟體工具，程式設計師才得以在GPU硬體上執行其他類型的運算。

  這項成果奠定了輝達「統一運算裝置架構」（Compute Unified Device Architecture，CUDA）的基礎。CUDA於2007年發布，讓科學家與工程師得以在GPU的並行處理架構上執行科學及通用程式。

  第二個轉捩點出現在2012年：AlexNet——一個以兩張輝達GPU訓練的神經網路——贏得了ImageNet挑戰賽，這是一項每年舉辦、以辨識照片中物體為目標的競賽。AlexNet的錯誤率遠低於任何競爭對手，證明了GPU能讓訓練大型神經網路成為切實可行的選項，且性能足以超越舊有技術。此後，AI研究人員迅速將GPU確立為標準硬體。

  由於輝達多年來持續深耕CUDA及其周邊軟體生態系，它得以在後續的AI需求爆發中，比競爭對手捕獲更大的市場份額。輝達與其他晶片廠商此後針對AI需求重新設計GPU，加入專用於神經網路核心運算——矩陣乘法——的硬體，採用低精度數值格式以提升訓練速度，並配備更大容量的高速記憶體，確保晶片能持續獲得充足的資料供給。

  ## Transformer架構與生成式AI浪潮

  2017年，Google研究人員發表了Transformer，這是一種最初為語言翻譯任務設計的神經網路架構。Transformer展現出隨著模型與資料集規模增大、準確度持續提升的特性，並成為當今生成式AI系統的基礎架構。

  Transformer的可擴展性催生了一波AI企業投資浪潮——美國方面有OpenAI、Anthropic、Meta、Google與xAI，中國方面則有DeepSeek、阿里巴巴與百度——全都在興建配備大量高階GPU的大型資料中心，以訓練下一代基礎模型。Google的Gemini、Anthropic的Claude Fable，以及OpenAI的GPT Astra等基礎模型，都是大型神經網路，能夠依據自然語言指令進行推理、撰寫程式碼及分析資訊。開發這些模型的企業相信，最強大的模型將能自動化完成大量資訊工作，並創造可觀的經濟回報。

  輝達從銷售晶片與軟體給這些模型開發商的過程中獲取大部分利潤，AI熱潮也為該公司帶來了創紀錄的獲利成果。

  ## 競爭者挑戰輝達的市場地位

  輝達的霸主地位並非毫無挑戰。超微（AMD）同樣生產GPU，並已推出競爭性的AI產品。Google則自行設計AI專用晶片，稱為「張量處理器」（Tensor Processing Unit，TPU）。各大雲端業者也在設計專有晶片，新創公司則正研發替代方案，承諾以更低成本、更低功耗執行AI工作負載。輝達多年積累的軟硬體優勢能否抵擋這些挑戰者，據楊博士描述，是業界目前最重大的未解問題之一。

  ## 出口管制與供應鏈集中風險

  AI硬體需求的規模，已引起美國政府對輝達銷售活動的高度關注。就在黃仁勳被指控與中國間諜存在特殊關係的醜聞爆發之後——此一事件也牽涉其遭解除執行長職務及隨後復職——川普政府隨即收緊了對先進GPU的出口管制。

  供應鏈集中則是另一項獨立的風險。包括輝達產品在內的最先進AI晶片，幾乎全數由台灣積體電路製造股份有限公司（台積電，TSMC）代工生產，使生產高度集中於單一製造商。AI硬體需求的急遽攀升，也使記憶體晶片供應日趨緊張，短缺效應已蔓延至遊戲顯示卡與智慧型手機市場。

  AI資料中心需要消耗大量電力，對當地社區的電費成本與環境衝擊引發諸多疑慮。

  隨著各大AI公司競相開發更強大的模型，AI晶片需求預計將持續成長；與此同時，超微、各大雲端業者及新創公司，也持續推進取代輝達、成為業界主要硬體供應商的種種努力。
date: "2026-11-29"
source_published: "2026-11-28T08:30:00.000Z"
category: "compute"
secondary_categories: []
region: ["China"]
vendor: ["AMD", "Nvidia", "TSMC"]
trust:
  score: 3
  reasoning: "Single source: What are AI chips, and what’s so special about Nvidia’s? (trust 3/5)."
sources:
  - url: "https://www.rappler.com/technology/features/what-are-ai-chips-whats-so-special-about-nvidias/"
    title: "What are AI chips, and what’s so special about Nvidia’s?"
    trust: 3
    type: primary
    published_at: "2026-11-28T08:30:00.000Z"
---
