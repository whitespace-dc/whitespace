---
title_en: "Dual Intel Arc Pro B70 build reaches 64GB VRAM for local AI at around $5,000"
title_zh: "Intel Arc Pro B70 雙卡組建 64GB VRAM，本地 AI 推論約五千美元"
summary_en: "A dual-GPU build using two Intel Arc Pro B70 cards totaling 64GB of VRAM can be assembled for approximately $5,254 before tax, according to ServeTheHome, with configuration changes bringing the cost below $5,000."
summary_zh: "根據 ServeTheHome 報導，採用兩張 Intel Arc Pro B70 顯示卡的雙 GPU 組建方案合計可達 64GB VRAM，以 Micro Center 奧斯汀門市零組件定價估算，整機費用約 5,254 美元（未含稅），調整配置後可壓低至 5,000 美元以下。"
body_en: |
  A rackmount server built around two Intel Arc Pro B70 graphics cards — each carrying 32GB of video RAM — can be configured for approximately $5,254 before tax using components priced at Micro Center's Austin location as of December 10, 2026, according to ServeTheHome, which built the system on a livestream with Jeff Geerling at the store's grand opening.

  The total gives buyers a path to 64GB of VRAM (video random-access memory, the high-speed memory on a GPU used to hold AI model weights during inference) for local AI workloads at a price ServeTheHome says is around $1,000 less than a comparable dual-AMD Radeon Pro AI R9700 build Geerling had previously assembled.

  ## Hardware configuration

  The build uses one reference Intel Arc Pro B70 and one ASUS UGen Arc Pro B70, both carrying 32GB of VRAM. The two cards occupy an ASUS ProArt X870E-Creator WiFi motherboard paired with an AMD Ryzen 9 9950X processor and 32GB of DDR5-6000 memory. The board supports an x8/x8 PCIe lane split across both CPU slots, which ServeTheHome described as a useful feature for two-GPU configurations. PCIe (Peripheral Component Interconnect Express) lanes are the electrical pathways that connect GPUs to the CPU; splitting them x8/x8 allows both cards to operate simultaneously.

  The two cards differ in power delivery: the Intel-branded unit draws through a single 8-pin connector with a 230-watt configured limit, while the ASUS card uses a 12V-2x6 connector rated at 310W board power with a 312W configured cap. Intel's GPU management utility is called xpu-smi, analogous to NVIDIA's nvidia-smi command-line tool.

  The system sits in a PowerSpec LL04401, a 4U rackmount ATX chassis. ServeTheHome noted the chassis ships with short rails and warned that buyers planning to install it in a deep rack should verify rail compatibility. Other components include a Lian Li SX1200P 1200W 80 Plus Platinum power supply, a Samsung 990 2TB SSD, a Thermalright Peerless Assassin 120 SE CPU cooler (swapped in after the originally specified 120 Mini was removed to prevent shipping damage), and two be quiet! Pure Wings 3 120mm PWM fans.

  ## Pricing breakdown

  Using Micro Center Austin pricing from December 10, 2026, the component costs are:

  - AMD Ryzen 9 9950X, ASUS ProArt X870E-Creator WiFi, and 32GB DDR5-6000 bundle: $1,099.99
  - Intel Arc Pro B70 32GB: $1,699.99
  - ASUS UGen Arc Pro B70 32GB: $1,599.99
  - PowerSpec LL04401 4U chassis: $249.99
  - Lian Li SX1200P power supply: $159.99
  - Samsung 990 2TB SSD: $369.99
  - Thermalright Peerless Assassin 120 Mini: $49.99
  - Two be quiet! Pure Wings 3 fans: $23.98
  - **Total: $5,253.91**

  Switching to two ASUS UGen cards instead of the mixed pair, and downsizing to a 1TB SSD, reduces the estimate to $5,053.91. ServeTheHome noted that additional 1TB SSD options can bring the build under $5,000. The outlet also identified a further cost lever: pairing a 1TB SSD with a network-attached storage (NAS) device for larger models, which can remove more than $100 from the storage line.

  ## Thermal and VRAM caveats

  ServeTheHome recorded a peak CPU temperature of 96.5°C during runs with simultaneous multithreading (SMT) enabled and identified the CPU cooler as the primary area for improvement. The publication said there is significant thermal headroom to recover with a more capable cooler.

  The 64GB VRAM total is split across two discrete cards rather than unified on a single board. ServeTheHome contrasted this with the NVIDIA RTX Pro 6000 Blackwell, which carries 96GB on a single card. Split VRAM requires AI inference software to manage model sharding — distributing model layers across both GPUs — rather than treating the memory as a single contiguous pool.

  ## Industry context

  The build represents a configuration aimed at running large language models locally without cloud inference costs, a segment drawing increasing attention from enterprise and research users seeking data-privacy controls or reduced per-query costs. The 10 Gigabit Ethernet port on the ASUS ProArt board, ServeTheHome noted, enables loading large models from a NAS at higher speeds than the 2.5GbE ports common on consumer-grade boards, reinforcing the system's positioning for network-resident model storage.

  Micro Center sponsored the build by supplying components for the livestream demonstration. ServeTheHome reported that as of the article's publication, three Arc Pro B70 cards were present in its lab.
body_zh: |
  以兩張 Intel Arc Pro B70 顯示卡為核心的機架式伺服器，每張顯示卡搭載 32GB 視訊記憶體，採用 2026 年 12 月 10 日 Micro Center 奧斯汀門市的零組件售價，整機費用約 5,254 美元（未含稅）。ServeTheHome 在 Jeff Geerling 出席、Micro Center 奧斯汀盛大開幕的直播活動中現場完成了此套系統的組建。

  此套組建讓購機者得以取得合計 64GB 的 VRAM（視訊隨機存取記憶體，即顯示卡上在推論過程中用於存放 AI 模型權重的高速記憶體），投入本地 AI 工作負載。ServeTheHome 表示，此價格比 Jeff Geerling 先前組建的雙 AMD Radeon Pro AI R9700 方案便宜約 1,000 美元。

  ## 硬體配置

  此組建採用一張 Intel 公版 Arc Pro B70 與一張 ASUS UGen Arc Pro B70，兩張顯示卡均搭載 32GB VRAM。兩張卡插入 ASUS ProArt X870E-Creator WiFi 主機板，搭配 AMD Ryzen 9 9950X 處理器及 32GB DDR5-6000 記憶體。該主機板支援跨兩個 CPU 插槽的 x8/x8 PCIe 通道分配，ServeTheHome 形容此為雙 GPU 配置的實用特性。PCIe（高速串列電腦擴充匯流排）通道是連接顯示卡與 CPU 的電氣傳輸路徑；x8/x8 分配可讓兩張顯示卡同時運作。

  兩張卡的供電設計有所不同：Intel 公版透過單一 8-pin 接頭供電，設定功耗上限為 230 瓦；ASUS 版則採用 12V-2x6 接頭，主板功耗額定 310W，設定上限為 312W。Intel 的 GPU 管理工具名為 xpu-smi，功能類似 NVIDIA 的 nvidia-smi 命令列工具。

  整機安裝於 PowerSpec LL04401，這是一款 4U 機架式 ATX 機箱。ServeTheHome 指出，此機箱出廠附短型滑軌，提醒有意安裝於深機架的買家務必事先確認滑軌相容性。其他零組件包括：Lian Li SX1200P 1200W 80 Plus 白金電源供應器、三星 990 2TB 固態硬碟、Thermalright Peerless Assassin 120 SE CPU 散熱器（原定規格為 120 Mini，因出貨防損考量而更換），以及兩顆 be quiet! Pure Wings 3 120mm PWM 風扇。

  ## 價格明細

  以 2026 年 12 月 10 日 Micro Center 奧斯汀門市售價計算，各零組件費用如下：

  - AMD Ryzen 9 9950X、ASUS ProArt X870E-Creator WiFi 主機板及 32GB DDR5-6000 套裝組合：$1,099.99
  - Intel Arc Pro B70 32GB：$1,699.99
  - ASUS UGen Arc Pro B70 32GB：$1,599.99
  - PowerSpec LL04401 4U 機箱：$249.99
  - Lian Li SX1200P 電源供應器：$159.99
  - 三星 990 2TB 固態硬碟：$369.99
  - Thermalright Peerless Assassin 120 Mini：$49.99
  - be quiet! Pure Wings 3 風扇（兩顆）：$23.98
  - **合計：$5,253.91**

  若改為採用兩張 ASUS UGen 顯示卡（取代原本的混搭組合），並將固態硬碟縮小至 1TB，預估費用可降至 $5,053.91。ServeTheHome 指出，選用其他 1TB 固態硬碟選項，有機會將整機費用壓低至 5,000 美元以下。該媒體也點出另一個壓低成本的槓桿點：以 1TB 固態硬碟搭配網路附加儲存裝置（NAS）存放較大型的模型，可讓儲存費用再省逾 100 美元。

  ## 散熱與 VRAM 注意事項

  ServeTheHome 在開啟同步多執行緒（SMT）的情況下執行測試，記錄到 CPU 峰值溫度高達 96.5°C，並指出 CPU 散熱器是最需要改善的環節。該媒體表示，換用更高效的散熱器後，仍有相當大的降溫空間可供挖掘。

  64GB 的 VRAM 總量分散於兩張獨立顯示卡，而非整合於單一顯示卡之上。ServeTheHome 以此與 NVIDIA RTX Pro 6000 Blackwell 對比——後者單張顯示卡即搭載 96GB VRAM。分散式 VRAM 要求 AI 推論軟體負責管理模型分片，即將模型各層分配至兩張 GPU，而無法將記憶體視為單一連續的記憶體池使用。

  ## 產業背景

  此組建方案代表了一類以在地端運行大型語言模型為目標的配置，可避免雲端推論費用。這個市場區塊持續吸引企業與研究用戶的目光，這些用戶追求資料隱私控管，或希望降低每次查詢所需的成本。ServeTheHome 也特別指出，ASUS ProArt 主機板上的 10 Gigabit 乙太網路連接埠，能以比消費級主機板常見的 2.5GbE 連接埠更高的速度從 NAS 載入大型模型，進一步強化了這套系統在網路端模型儲存應用場景中的定位。

  Micro Center 透過提供零組件的方式贊助了此次直播展示。ServeTheHome 表示，截至文章發布時，其實驗室中共有三張 Arc Pro B70 顯示卡。
date: "2026-12-13"
source_published: "2026-12-11T19:58:31.000Z"
category: "compute"
secondary_categories: []
updates: "compute/2026-12-12-intel-arc-pro-b70-arrives-with-32gb-vram-and-367-int8-tops-for-workstation-ai-in"
region: []
vendor: ["AMD", "Intel", "Nvidia"]
trust:
  score: 3
  reasoning: "Single source: Building a Dual Intel Arc Pro B70 64GB Local AI Machine on a Budget (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/building-a-dual-intel-arc-pro-b70-64gb-local-ai-machine-on-a-budget/"
    title: "Building a Dual Intel Arc Pro B70 64GB Local AI Machine on a Budget"
    trust: 3
    type: primary
    published_at: "2026-12-11T19:58:31.000Z"
---
