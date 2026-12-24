---
title_en: "Apple iMac M6 with 24GB unified memory runs Qwen4-35B-A3B and Meta Glimmer 1.5 locally"
title_zh: "Apple iMac M6本機執行兩大開源AI模型，表現超乎預期"
summary_en: "ServeTheHome ran two of the latest open-weight AI models on a consumer Apple iMac M6 with 24GB of unified memory and found local inference performance exceeded expectations for a machine more commonly associated with everyday desktop use."
summary_zh: "ServeTheHome 在一台搭載 24GB 統一記憶體的消費級 Apple iMac M6 上測試執行兩款最新開源 AI 模型，結果顯示本機推論效能遠優於預期，對這款以日常桌面用途著稱的機器而言令人刮目相看。"
body_en: |
  ServeTheHome ran Qwen4-35B-A3B and Meta Glimmer 1.5, two recently released open-weight AI models, on a stock Apple iMac M6 equipped with 24GB of unified memory, finding that local inference on the consumer desktop performed better than anticipated.

  The publication described the result as "a lot better than we expected" for a machine that it acknowledged is typically associated with students, grandparents, and users requiring modest compute.

  ## Hardware configuration

  The iMac under test carries Apple's 12-core CPU and 12-core GPU M6 configuration. Apple's unified memory architecture pools system RAM, GPU memory, and application memory into a single allocation — meaning the full 24GB is available to a running AI model, minus whatever the operating system and other applications consume.

  The 12-core chip is Apple's flagship configuration for the base M6 die. It comprises two "super" high-performance cores, four mid-tier performance cores, and six efficiency cores. ServeTheHome noted that, among the M5 generation, only the base chip included efficiency cores, and Apple appears to be continuing that design for the M6 to serve its range of mobile and desktop products including MacBook Pro, MacBook Air, and iPad Pro.

  The entry-level iMac uses a 10-core CPU and 10-core GPU variant of the same chip with 16GB of memory — retaining the two super cores but reducing the performance core count to three and efficiency cores to five.

  ## Platform context

  ServeTheHome noted that Apple's forthcoming macOS 27 "Golden Gate" will be Apple Silicon only, which it said will eventually push users of Intel-based Macs toward an upgrade.

  The iMac's display is a 23.5-inch viewable 4.5K Retina panel at 4,480 by 2,520 resolution (218 pixels per inch) with 500 nits of brightness. Connectivity on the reviewed unit includes four Thunderbolt 4 ports using USB Type-C connectors on the rear; legacy USB Type-A accessories require an adapter. Higher-end configurations include a 2.5 Gigabit Ethernet network interface card built into the external power adapter, with a single cable routing from the adapter up through the stand.

  ## Significance

  The test is relevant to operators and planners evaluating edge inference on consumer-grade Apple Silicon. The 24GB unified memory ceiling is a practical constraint: Qwen4-35B-A3B is a 35-billion-parameter mixture-of-experts model that activates roughly 3 billion parameters per forward pass, and Meta Glimmer 1.5 is a recently released model, both of which fit within that envelope under quantization. That both models ran on a machine at the lower end of the Apple Silicon lineup — not a Mac Studio or Mac Pro — broadens the range of hardware planners can consider for local model deployment.

  ServeTheHome indicated it will continue using the iMac M6 for local AI workloads rather than producing a traditional hardware review of the unit.
body_zh: |
  ServeTheHome 在一台出廠規格的 Apple iMac M6 消費型桌機上，實際執行了 Qwen4-35B-A3B 與 Meta Glimmer 1.5 兩款近期發布的開源 AI 模型，測試結果顯示這台消費級桌機的本機推論效能比預期中優異得多。

  該媒體以「遠超我們的預期」來形容這次的測試結果，並坦言這款機器通常被認為是學生、祖父母輩，以及對運算需求不高的一般用戶所採用的設備。

  ## 硬體規格

  受測的 iMac 搭載 Apple M6 晶片的 12 核心 CPU 與 12 核心 GPU 配置。Apple 的統一記憶體架構將系統 RAM、GPU 記憶體與應用程式記憶體整合為單一資源池，意味著全部 24GB 均可供執行中的 AI 模型取用，扣除作業系統及其他應用程式所佔用的部分後，剩餘容量便是模型可實際運用的空間。

  12 核心晶片是基礎款 M6 晶粒的旗艦配置，內含兩顆「超級」高效能核心、四顆中階效能核心，以及六顆效率核心。ServeTheHome 指出，在 M5 世代中，只有基礎款晶片才內含效率核心；Apple 在 M6 顯然延續了此一設計方向，以滿足旗下多款行動與桌面產品的需求，涵蓋 MacBook Pro、MacBook Air 及 iPad Pro。

  入門款 iMac 則採用同顆晶片的 10 核心 CPU 與 10 核心 GPU 變體，搭配 16GB 記憶體，保留了兩顆超級核心，但將效能核心數縮減至三顆、效率核心數縮減至五顆。

  ## 平台背景

  ServeTheHome 提到，Apple 即將推出的 macOS 27「Golden Gate」將僅支援 Apple Silicon，此舉勢將促使仍在使用 Intel Mac 的用戶走向升級之路。

  此款 iMac 配備一面 23.5 英寸可視面積的 4.5K Retina 顯示器，解析度為 4,480 × 2,520（每英寸 218 像素），亮度達 500 尼特。受測機型的連接埠包括機背四個採用 USB Type-C 接頭的 Thunderbolt 4 埠；舊式 USB Type-A 配件則需透過轉接器方可使用。高階機型另在外接電源供應器上內建 2.5 Gigabit 乙太網路介面卡，僅需一條線材從電源供應器沿支架向上串接即可。

  ## 重要意義

  此次測試對於評估在消費級 Apple Silicon 上部署邊緣推論的業者及規劃人員而言極具參考價值。24GB 統一記憶體是一項實際的限制：Qwen4-35B-A3B 是一款擁有 350 億參數的混合專家（Mixture-of-Experts）模型，每次前向傳遞約啟動 30 億個參數；Meta Glimmer 1.5 則是近期發布的另一款模型，兩者均可在量化處理後於此記憶體容量限制內順利運行。兩款模型皆能在 Apple Silicon 產品線中偏入門端的機型上執行——而非 Mac Studio 或 Mac Pro——這大幅拓寬了規劃人員在評估本機模型部署時的硬體選擇範疇。

  ServeTheHome 表示，未來將持續以 iMac M6 執行本機 AI 工作負載，而非針對這台設備進行傳統形式的硬體評測。
date: "2026-12-25"
source_published: "2026-12-24T18:00:12.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["Intel"]
trust:
  score: 3
  reasoning: "Single source: Running Qwen4-35B-A3B and Meta Glimmer 1.5 on the Apple iMac M6 24GB (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/running-qwen4-35b-a3b-and-meta-glimmer-1-5-on-the-apple-imac-m6-24gb/"
    title: "Running Qwen4-35B-A3B and Meta Glimmer 1.5 on the Apple iMac M6 24GB"
    trust: 3
    type: primary
    published_at: "2026-12-24T18:00:12.000Z"
---
