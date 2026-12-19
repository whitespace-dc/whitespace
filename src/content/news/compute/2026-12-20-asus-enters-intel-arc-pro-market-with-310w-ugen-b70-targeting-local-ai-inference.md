---
title_en: "ASUS Enters Intel Arc Pro Market with 310W UGen B70, Targeting Local AI Inference"
title_zh: "華碩搶進 Intel Arc Pro 市場，推出 310W UGen B70 瞄準本地 AI 推論"
summary_en: "ASUS has released the UGen Intel Arc Pro B70, a 310-watt workstation graphics card built on Intel's Battlemage GPU, marking the company's first Intel-based video card in roughly five years and its entry into all three major GPU vendor ecosystems for AI inference hardware."
summary_zh: "華碩推出搭載 Intel Battlemage GPU 的 UGen Intel Arc Pro B70 工作站顯示卡，功耗達 310 瓦，這是該公司睽違約五年後首款 Intel 繪圖產品，也讓華碩同時跨足三大 GPU 廠的 AI 推論硬體生態系。"
body_en: |
  ASUS has released the UGen Intel Arc Pro B70, a 310-watt workstation graphics card built on Intel's Battlemage architecture, marking the company's first Intel-based GPU product in roughly five years and its simultaneous entry into all three major GPU vendor ecosystems for AI inference hardware.

  The card carries 32 Xe cores — Intel's primary compute units — each containing eight dedicated XMX (Xe Matrix Extension) matrix engines for tensor operations, totaling 256 matrix engines. At a peak clock speed of 2.8GHz, the card delivers 367 TOPS (trillion operations per second) of dense INT8 (8-bit integer) throughput and 183.5 teraflops at FP16 (16-bit floating point) precision. According to ServeTheHome's review, that INT8 figure approaches AMD's 383 TOPS rating and is surpassed only by NVIDIA's higher-end RTX PRO cards among workstation-class offerings.

  ## Memory and connectivity

  The UGen B70 carries 32GB of GDDR6 memory on a 256-bit bus, organized as 16 chips of 2GB each in a clamshell arrangement — chips mounted on both the front and rear of the PCB. Intel has set the memory data rate at 19Gbps, yielding 608GB per second of total bandwidth. The card also includes 24MB of L2 cache and soft error-correcting code (ECC) memory support. ECC is particularly relevant in multi-card deployments, where uncorrected memory errors could corrupt model outputs. The card connects via PCIe Gen 5 x16.

  ## Design and power

  The UGen B70 is a dual-slot, full-height PCIe card measuring 267 x 111 x 39 mm (10.5 x 4.4 x 1.5 inches), conforming to PCIe Card Electromechanical (CEM) specifications. That form factor allows installation of up to four cards in a single workstation chassis, a configuration ASUS says yields 128GB of combined VRAM. ASUS uses a single radial blower fan with dual-ball bearings to push air across the heatsink and out through the bracket vent, and uses a phase-change material pad as the thermal interface between the GPU die and heatsink. A partial-coverage rear shroud protects the eight GDDR6 memory chips mounted on the card's back side.

  At 310W total board power (TBP), the ASUS card is rated higher than Intel's reference B70 design and other partner cards. Because all B70 variants share the same 2.8GHz peak clock specification, ServeTheHome said ASUS appears to be targeting higher average sustained frequencies by operating further along the voltage-frequency curve — accepting greater power draw in exchange for more consistent throughput under sustained load.

  ## Positioning and availability

  ASUS is marketing the UGen B70 as a cost-effective local inference platform rather than a performance leader. The company said a single card is sufficient to run a suitably quantized 27-billion-parameter language model, with a four-card system scaling to 128GB total. ASUS formally announced the card in October, making it a later entrant than Intel and the first wave of AIB (add-in board) partners, who launched their B70 cards in March.

  ## Workstation cards as AI accelerators

  The launch reflects a broader shift in the workstation GPU segment. Where these cards were historically aimed at computer-aided design (CAD) and computer-aided manufacturing (CAM) applications, buyers are increasingly deploying them for AI inference instead, according to ServeTheHome's review. Workstation cards occupy a middle tier between consumer gaming GPUs and dedicated AI server accelerators, positioning them as a crossover platform for buyers who require both graphics capability and AI throughput from a single card.

  Intel's market structure differs from NVIDIA's and AMD's: Intel both manufactures and sells Arc Pro cards directly while also supplying the GPU die to partner AIBs, putting it in competition with those same partners at retail. ASUS's B70 entry makes it a hardware supplier across Intel, AMD, and NVIDIA GPU lines simultaneously — a position ServeTheHome described as making ASUS a "triple threat" in the AI accelerator market.

  The dual-card, 64GB B70 configuration was previously featured in a ServeTheHome build article on assembling a local AI inference machine at reduced system cost.
body_zh: |
  ## 華碩搶進 Intel Arc Pro 市場，推出 310W UGen B70 瞄準本地 AI 推論

  華碩推出 UGen Intel Arc Pro B70 工作站顯示卡，採用 Intel Battlemage 架構，整體板功耗（TBP）310 瓦。這是華碩睽違約五年後首款以 Intel GPU 為核心的產品，同時也讓華碩一舉跨足 Intel、AMD、輝達三大 GPU 廠的 AI 推論硬體生態系。

  這張顯示卡內建 32 個 Xe 核心——Intel 的主要運算單元——每個核心各配備八組專用 XMX（Xe Matrix Extension）矩陣引擎，專門負責張量運算，全卡共計 256 組矩陣引擎。在 2.8GHz 峰值時脈下，該卡可提供 367 TOPS（每秒兆次運算）的 INT8（8 位元整數）密集運算吞吐量，以及 183.5 TFLOPS 的 FP16（16 位元浮點）精度效能。根據 ServeTheHome 的評測，這項 INT8 數字已接近 AMD 的 383 TOPS 規格，在工作站等級產品中，僅次於輝達更高階的 RTX PRO 系列。

  ## 記憶體與連接規格

  UGen B70 搭載 32GB GDDR6 記憶體，採 256 位元匯流排，由 16 顆各 2GB 的記憶體顆粒組成，以「蛤殼式」配置分佈——顆粒分別焊接於 PCB 正面與背面。Intel 將記憶體資料傳輸速率設定為 19Gbps，總頻寬達每秒 608GB。此外，顯示卡還內建 24MB L2 快取，並支援軟式錯誤更正碼（ECC）記憶體。ECC 在多卡部署環境中尤為重要，可防止未修正的記憶體錯誤污染模型輸出結果。顯示卡透過 PCIe Gen 5 x16 介面連接主機板。

  ## 設計與功耗

  UGen B70 為雙槽全高 PCIe 顯示卡，尺寸為 267 × 111 × 39 公釐（10.5 × 4.4 × 1.5 英吋），符合 PCIe 卡機電（CEM）規範。此外形尺寸允許單一工作站機箱最多安裝四張卡，華碩表示這樣的組態可提供合計 128GB 的顯示記憶體（VRAM）。華碩採用雙滾珠軸承單一離心式風扇，將氣流導過散熱器並從擋板通風口排出，同時在 GPU 晶片與散熱器之間採用相變化材料導熱墊作為熱介面材料。顯示卡背面設有局部覆蓋的後置護蓋，保護焊接於 PCB 背面的八顆 GDDR6 記憶體顆粒。

  在 310 瓦的總板功耗方面，華碩這款顯示卡的規格高於 Intel 參考設計版本及其他合作夥伴的 B70 產品。由於所有 B70 變體均共用相同的 2.8GHz 峰值時脈規格，ServeTheHome 指出，華碩似乎是透過在電壓—頻率曲線上採取更積極的工作點，以換取更高的持續平均頻率——以較高的功耗為代價，在持續負載下維持更穩定的吞吐量。

  ## 市場定位與上市情況

  華碩將 UGen B70 定位為具成本效益的本地推論平台，而非以效能領先為訴求。該公司表示，單張顯示卡即足以執行經過適度量化的 270 億參數語言模型，四卡系統則可擴展至 128GB 合計記憶體。華碩於去年 10 月正式發表這張顯示卡，較 Intel 及第一波 AIB（附加顯示卡）合作夥伴的 B70 產品晚了數個月——那些產品早在今年 3 月便已上市。

  ## 工作站顯示卡作為 AI 加速器

  此次發表反映出工作站 GPU 市場的結構性轉變。這類顯示卡過去主要面向電腦輔助設計（CAD）與電腦輔助製造（CAM）應用，但根據 ServeTheHome 的評測，買家如今愈來愈多地將其部署於 AI 推論工作。工作站顯示卡介於消費級遊戲 GPU 與專用 AI 伺服器加速器之間，形成一個跨界平台，適合需要從單張顯示卡同時獲得繪圖能力與 AI 吞吐量的用戶。

  Intel 的市場結構有別於輝達與 AMD：Intel 既自行製造並銷售 Arc Pro 顯示卡，同時也向 AIB 合作夥伴供應 GPU 晶片，使其在零售端與這些夥伴形成直接競爭關係。隨著華碩加入 B70 市場，華碩同時成為 Intel、AMD 與輝達三條 GPU 產品線的硬體供應商——ServeTheHome 將這一地位形容為使華碩成為 AI 加速器市場的「三方威脅」。

  雙卡 64GB B70 組態此前曾出現在 ServeTheHome 的一篇建置文章中，該文介紹如何以較低系統成本組建本地 AI 推論機器。
date: "2026-12-20"
source_published: "2026-12-18T21:00:51.000Z"
category: "compute"
secondary_categories: []
updates: "compute/2026-12-12-intel-arc-pro-b70-arrives-with-32gb-vram-and-367-int8-tops-for-workstation-ai-in"
region: []
vendor: ["AMD", "Intel", "Nvidia"]
trust:
  score: 4
  reasoning: "Single source: ASUS UGen Intel Arc Pro B70 Review: B70 Cranked Up To 11 (trust 4/5)."
sources:
  - url: "https://www.servethehome.com/asus-ugen-intel-arc-pro-b70-review-b70-cranked-up-to-11/"
    title: "ASUS UGen Intel Arc Pro B70 Review: B70 Cranked Up To 11"
    trust: 4
    type: primary
    published_at: "2026-12-18T21:00:51.000Z"
---
