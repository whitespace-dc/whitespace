---
title_en: "Amazon Ergo 1.1T open-weight model runs on 8-node NVIDIA GB10 cluster at up to 18.9 tokens per second"
title_zh: "亞馬遜發布Ergo 1.1兆參數開放模型，8節點輝達GB10叢集最高達每秒18.9詞元"
summary_en: "Amazon has released Ergo, a 1.1-trillion-parameter open-weight mixture-of-experts model, which ServeTheHome ran on an eight-node NVIDIA GB10 cluster, achieving decode speeds of 15.5 to 18.9 tokens per second on day of release."
summary_zh: "亞馬遜發布開放權重 AI 模型 Ergo，參數總量高達 1.1 兆個；科技媒體 ServeTheHome 於模型發布當天以八節點輝達 GB10 叢集進行測試，解碼速度達每秒 15.5 至 18.9 個詞元。"
body_en: |
  Amazon has released Ergo, an open-weight artificial intelligence model with 1.1 trillion total parameters, and ServeTheHome has reported running it on an eight-node NVIDIA GB10 cluster at decode speeds between 15.5 and 18.9 tokens per second on the day the model became publicly available.

  Ergo is a mixture-of-experts (MoE) model, an architecture in which only a subset of a model's parameters are active on any given input token rather than the full count. Of Ergo's 1.1 trillion parameters, 55 billion are activated per token. The model supports a context window of up to one million tokens, meaning it can hold roughly 750,000 words of text in memory at once during inference — a scale that places heavy demands on hardware memory.

  ## Memory requirements and hardware tested

  The memory footprint proved too large for a single Apple Mac Studio M5 Ultra with 512 gigabytes of unified memory. ServeTheHome reported that even pairing a 512 GB Mac Studio with a 256 GB Mac Studio over Thunderbolt networking resulted in memory shortfalls. On that Mac Studio configuration, the model ran at only 10 to 11 tokens per second, produced by more than $46,000 worth of Mac Studio hardware.

  The publication then tested the model on its eight-node NVIDIA GB10 cluster, which it describes as having an effective memory capacity just under one terabyte. ServeTheHome loaded the official MXFP4 and BF16 DSpark checkpoints — MXFP4 and BF16 refer to reduced-precision number formats that shrink model weight file sizes at the cost of some numerical precision — from a network-attached storage (NAS) device, noting that keeping a 600-gigabyte-plus model on network storage and distributing it to the eight nodes is more practical than local storage per node. Inter-node networking was handled by a MikroTik CRS804-4DDQ-hRM switch. The publication used an Arm64 vLLM container image; vLLM is an open-source inference serving framework.

  ## Performance figures

  Across the eight GB10 nodes, the cluster achieved:

  - Decode (output generation) speed: 15.5 to 18.9 tokens per second, using the supported speculative draft model alongside vLLM
  - Input (prompt processing) throughput: approximately 890 to 1,080 tokens per second
  - A 524,000-token test completed in approximately 9 minutes and 50 seconds

  ServeTheHome described these as first-run numbers and noted that sub-20 tokens per second is not ideal but functional.

  ## How Ergo compares to other large open-weight models

  Amazon claims Ergo competes with the best available open-source models, though ServeTheHome noted it does not displace current frontier proprietary models such as Opus 5.5. The publication offered several size comparisons to other large open-weight models:

  - Kimi K3.1 Pro: approximately 2.8 trillion parameters with 104 billion active per token; requires more than 1.5 terabytes of memory in MXFP4 format
  - GLM 5.3: approximately 753 billion parameters with 40 billion active per token; approximately 755 gigabytes in FP8 format or roughly 408 gigabytes in MXFP4
  - Mistral Large 4: cited as a closer size analog to Ergo

  ServeTheHome observed that Ergo's smaller footprint relative to Kimi K3.1 Pro is a practical advantage, and that Amazon's stated goal is for Ergo to be faster than Kimi K3.1 Pro.

  ## Practical test: infrastructure management via agentic task

  To assess real-world utility, ServeTheHome used Ergo — through the Hermes agentic framework — to add an older Dell Panduit P36GB6M three-phase power distribution unit (PDU) to the lab's infrastructure tracker. A PDU is a rack-mounted device that distributes and monitors electrical power to servers and other equipment; integrating one into a management system typically requires locating SNMP credentials, downloading a management information base (MIB) file, and configuring the monitoring platform manually.

  The publication provided the model only with links to the lab tracker's onboarding documentation and a photograph of the PDU's DHCP-assigned IP address. It did not supply the SNMP configuration, the default password, or the model number. Ergo completed the task, including working around the PDU's older and slower management processor, in a few minutes. ServeTheHome acknowledged a human technician familiar with the process could have done it faster, but noted the task was completed without manual intervention.

  ## Significance for data center infrastructure management

  ServeTheHome's author noted the PDU demonstration was intended partly to address a gap in awareness: conversations at SC26 — a major high-performance computing conference — revealed that some practitioners were unaware that AI-driven infrastructure management of this type had already been viable for more than three quarters. The publication described a broader category of tasks now accessible to infrastructure agents, including server provisioning via baseboard management controllers (BMCs) and keyboard-video-mouse (KVM) interfaces, as well as management of switches, PDUs, and coolant distribution units (CDUs).

  The availability of a capable open-weight model at the 1.1-trillion-parameter scale that can run on a sub-one-terabyte hardware cluster at functional inference speeds on release day marks a shift in what self-hosted deployments can accomplish. ServeTheHome observed that one year prior, when it first reviewed the GB10 hardware, the models available were not as capable; the hardware cost has since risen while the model capability has advanced significantly.
body_zh: |
  亞馬遜（Amazon）發布了開放權重人工智慧模型 Ergo，參數總量高達 1.1 兆個；科技媒體 ServeTheHome 在模型公開當天，以八節點輝達（NVIDIA）GB10 叢集進行測試，解碼速度達每秒 15.5 至 18.9 個詞元。

  Ergo 採用混合專家（Mixture-of-Experts，MoE）架構——在這種架構下，模型並非對每個輸入詞元都動用全部參數，而是僅啟用其中一個子集。在 Ergo 的 1.1 兆個參數中，每個詞元實際啟用的參數量為 550 億個。該模型支援最長一百萬個詞元的上下文視窗，意即在推論過程中可同時將約 75 萬個英文單字的文字量載入記憶體——這樣的規模對硬體記憶體造成極大負擔。

  ## 記憶體需求與測試硬體

  此模型的記憶體佔用量超出單台搭載 512 GB 統一記憶體的 Apple Mac Studio M5 Ultra 的負荷上限。ServeTheHome 指出，即便透過 Thunderbolt 網路將一台 512 GB Mac Studio 與一台 256 GB Mac Studio 串聯使用，仍出現記憶體不足的問題。在這套 Mac Studio 配置下，模型僅能達到每秒 10 至 11 個詞元的速度，而相關硬體的採購成本已超過 4 萬 6 千美元。

  隨後，ServeTheHome 改以八節點輝達 GB10 叢集進行測試，該叢集的有效記憶體容量略低於 1 TB。ServeTheHome 從網路附加儲存（NAS）裝置載入官方 MXFP4 與 BF16 DSpark 檢查點——MXFP4 與 BF16 是降低精度的數值格式，可縮小模型權重檔案體積，但會犧牲部分數值精度——並指出，將超過 600 GB 的模型置於網路儲存裝置並分發至八個節點，比在各節點設置本機儲存更具可行性。節點間的網路通訊由 MikroTik CRS804-4DDQ-hRM 交換器負責處理。測試採用 Arm64 架構的 vLLM 容器映像檔；vLLM 是一套開源的推論服務框架。

  ## 效能數據

  在八節點 GB10 叢集上，測試結果如下：

  - **解碼（輸出生成）速度**：搭配 vLLM 所支援的推測草稿模型後，達每秒 15.5 至 18.9 個詞元
  - **輸入（提示詞處理）吞吐量**：約每秒 890 至 1,080 個詞元
  - **524,000 個詞元測試**：約耗時 9 分 50 秒完成

  ServeTheHome 表示以上為初次運行的數據，並指出每秒不足 20 個詞元雖非理想，但已具備實用性。

  ## Ergo 與其他大型開放權重模型的比較

  亞馬遜宣稱 Ergo 足以與目前最優秀的開源模型一較高下，但 ServeTheHome 也指出，它尚無法取代 Opus 5.5 等現行的前沿專有商業模型。該媒體並針對 Ergo 與其他大型開放權重模型的規模進行了比較：

  - **Kimi K3.1 Pro**：參數量約 2.8 兆個，每個詞元啟用約 1,040 億個參數；以 MXFP4 格式運行需超過 1.5 TB 記憶體
  - **GLM 5.3**：參數量約 7,530 億個，每個詞元啟用約 400 億個參數；FP8 格式約需 755 GB，MXFP4 格式約需 408 GB
  - **Mistral Large 4**：被引述為與 Ergo 規模較為接近的對比模型

  ServeTheHome 觀察到，Ergo 相較於 Kimi K3.1 Pro 較小的記憶體需求是其實際部署的一大優勢，且亞馬遜明確表示，目標是讓 Ergo 的運行速度超越 Kimi K3.1 Pro。

  ## 實測：以代理任務管理基礎設施

  為評估 Ergo 的實際應用能力，ServeTheHome 透過 Hermes 代理框架，讓 Ergo 將一台老舊的 Dell Panduit P36GB6M 三相配電單元（PDU）新增至實驗室的基礎設施追蹤系統。PDU 是一種機架式裝置，負責分配並監控伺服器及其他設備的電力；將其整合至管理系統，通常需要查找 SNMP 憑證、下載管理資訊庫（MIB）檔案，並手動設定監控平台。

  測試中，ServeTheHome 僅向 Ergo 提供實驗室追蹤系統上線文件的連結，以及一張顯示該 PDU 透過 DHCP 分配的 IP 位址的照片，並未提供 SNMP 設定、預設密碼或型號等資訊。Ergo 在數分鐘內完成了整個任務，包括繞過該 PDU 較舊且較慢的管理處理器所帶來的限制。ServeTheHome 坦承，熟悉流程的人工技術人員或許能夠更快完成，但強調整個任務全程未經人工介入即告完成。

  ## 對資料中心基礎設施管理的意義

  ServeTheHome 的作者指出，這次 PDU 示範的用意，部分在於填補業界認知上的空白：在 SC26（一場大型高效能運算研討會）上的交流顯示，部分從業人員對於 AI 驅動的基礎設施管理已行之有效超過三個季度這一現況，仍不甚知曉。ServeTheHome 並描繪了一個更廣泛的任務類別，說明基礎設施代理現已能夠處理的工作範圍，包括透過基板管理控制器（BMC）與鍵盤-視訊-滑鼠（KVM）介面進行伺服器佈建，以及管理交換器、PDU 與冷卻液分配單元（CDU）等。

  在 1.1 兆參數規模的開放權重模型，能夠在記憶體總容量不到 1 TB 的硬體叢集上，於發布當天即以堪用的推論速度運行，這標誌著自託管部署所能達成的成就已出現重大轉變。ServeTheHome 觀察到，就在一年前首次評測 GB10 硬體時，當時可用的模型尚無如此強大的能力；此後硬體成本雖有所上漲，但模型能力已大幅躍升。
date: "2026-12-06"
source_published: "2026-12-04T19:00:12.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["Gigabyte", "Nvidia"]
trust:
  score: 3
  reasoning: "Single source: Amazon Ergo 1.1T MoE Model Running on the 8x NVIDIA GB10 Cluster (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/amazon-ergo-1-1t-moe-model-running-on-the-8x-nvidia-gb10-cluster/"
    title: "Amazon Ergo 1.1T MoE Model Running on the 8x NVIDIA GB10 Cluster"
    trust: 3
    type: primary
    published_at: "2026-12-04T19:00:12.000Z"
---
