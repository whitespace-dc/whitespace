---
title_en: "NVIDIA unveils Kyber Galaxy, a space-qualified Vera Rubin NVL72 for orbital data centers"
title_zh: "輝達發表 Kyber Galaxy：Vera Rubin NVL72 太空認證版，鎖定軌道資料中心"
summary_en: "NVIDIA has announced Kyber Galaxy, a space-qualified AI computing system that packages the Vera Rubin NVL72 rack-scale GPU architecture into one-third the mass and volume of its terrestrial counterpart, targeting up to 3.6 exaflops of inference performance per satellite. The system was developed in collaboration with SpaceX and is part of the company's newly announced NVIDIA Space Computing platform for orbital data centers."
summary_zh: "輝達宣布推出 Kyber Galaxy，這是一款通過太空認證的 AI 運算系統，將 Vera Rubin NVL72 機架規模 GPU 架構壓縮至地面版本三分之一的重量與體積，目標讓每顆衛星達到最高 3.6 exaflops 的推論效能。該系統與 SpaceX 合作開發，是輝達全新發表的 NVIDIA Space Computing 軌道資料中心平台的核心。"
body_en: |
  NVIDIA has unveiled Kyber Galaxy, a space-qualified AI computing system that packages the Vera Rubin NVL72 rack-scale architecture into a form factor targeted at one-third the mass and volume of its ground-based equivalent, for deployment in orbital data centers. The system was developed in collaboration with SpaceX and forms part of the company's newly announced NVIDIA Space Computing platform.

  ## Performance and architecture

  NVIDIA said Kyber Galaxy is designed to deliver up to 3.6 exaflops of NVFP4 — a 4-bit floating-point format optimized for AI inference — per satellite. The company said that figure equals 900 times the output of a single NVIDIA H100 GPU.

  Kyber Galaxy connects 72 Rubin graphics processing units (GPUs) and 36 Vera central processing units (CPUs) as a single accelerated system. In place of the NVLink spine used in the terrestrial Oberon architecture, Kyber Galaxy uses an NVLink midplane — a cableless interconnect board linking 18 compute blades and nine NVLink switch blades across the front and rear of the chassis. NVIDIA said the NVLink scale-up bandwidth is what makes the system suited to agentic inference techniques such as disaggregated serving and large-scale expert parallelism.

  ## Power

  Kyber Galaxy is designed to operate on solar power. NVIDIA said some customers are evaluating dawn-dusk sun-synchronous orbits in low Earth orbit (LEO) — trajectories that keep a satellite in near-continuous sunlight — to sustain the compute load without relying on stored energy.

  ## Thermal management

  Cooling in a vacuum cannot rely on airflow. Kyber Galaxy moves heat from cold plates on the blades through liquid cooling loops to radiators on the satellite exterior, which reject it as infrared radiation into space. Because the system uses no fans, chillers, or cooling towers, NVIDIA said more of the available onboard power can go to the GPUs and to token generation. The company also said it changed the cold plate design to copper-aluminum to reduce the unit's overall weight.

  ## Space hardening

  NVIDIA said Kyber Galaxy incorporates radiation-tolerant components and a hardware watchdog that monitors for voltage spikes from single-event upsets — faults that occur when energetic particles strike semiconductor material. The system uses conformal coatings to protect circuitry and low-outgassing materials to prevent vacuum effects from damaging electronics or contaminating the satellite's sensors and laser links.

  ## GeoNeMo software toolkit

  Alongside the hardware, NVIDIA introduced GeoNeMo, described as an open toolkit for geospatial AI. It includes cuGeo, a library for processing raster formats and vector geometry on the GPU, and cuRF, a library for radar signal processing. NVIDIA said these tools are intended to let AI agents perform geospatial operations — such as opening a radar file or reprojecting a map layer — without learning those tasks from scratch.

  In early benchmarks, NVIDIA said SpatialBench running with cuGeo on an RTX PRO 6000 Blackwell Server Edition GPU was up to 17 times faster than an x86 CPU for geospatial operations. For synthetic aperture radar (SAR) backprojection, a technique for forming images from raw radar signal data, the company said cuRF was up to 32 times faster than x86 CPU-based pipelines.

  ## Industry significance

  ServeTheHome, which reported on the announcement, said the systems are reportedly being designed to fly within a few quarters. SpaceX has separately discussed plans to put NVIDIA compute into its satellites, the publication noted. ServeTheHome observed that pairing a rack-scale AI system with a heavy-lift launch vehicle such as SpaceX's Starship creates a path to deploy substantially more compute in orbit than prior satellite designs allowed.
body_zh: |
  輝達（NVIDIA）發表 Kyber Galaxy，這是一款通過太空認證的 AI 運算系統，將 Vera Rubin NVL72 機架規模架構整合進僅有地面版本三分之一重量與體積的機型，以部署於軌道資料中心。此系統與 SpaceX 合作開發，並成為輝達全新發布的 NVIDIA Space Computing 平台的一部分。

  ## 效能與架構

  輝達表示，Kyber Galaxy 的設計目標是讓每顆衛星達到最高 3.6 exaflops 的 NVFP4 運算效能——NVFP4 是一種針對 AI 推論最佳化的 4 位元浮點格式。輝達指出，這一數字相當於單顆 NVIDIA H100 顯示卡輸出量的 900 倍。

  Kyber Galaxy 將 72 顆 Rubin 繪圖處理器（GPU）與 36 顆 Vera 中央處理器（CPU）整合為單一加速系統。在地面版 Oberon 架構中使用的 NVLink 骨幹被替換為 NVLink 中板——一種無纜線的互連電路板，將 18 片運算刀鋒模組與 9 片 NVLink 交換刀鋒模組分別連接於機箱前後兩側。輝達表示，NVLink 擴展頻寬正是讓該系統適合採用代理推論技術的關鍵，例如分散式服務（disaggregated serving）與大規模專家平行處理（large-scale expert parallelism）。

  ## 電力供應

  Kyber Galaxy 設計為以太陽能運作。輝達表示，部分客戶正在評估低地球軌道（LEO）的黎明黃昏太陽同步軌道——這類軌道能讓衛星幾乎全時間暴露於陽光之下——以便在不依賴儲能設備的情況下持續維持運算負載。

  ## 散熱管理

  在真空環境中無法依靠氣流散熱。Kyber Galaxy 透過刀鋒模組上的冷板，將熱量經由液冷迴路傳送至衛星外殼的散熱片，再以紅外線輻射的形式排放至太空。由於系統不使用風扇、冷卻機或冷卻水塔，輝達表示機載可用電力中有更高比例能夠供給 GPU 以及語言生成運算。公司亦表示已將冷板材質改為銅鋁合金，以降低整體重量。

  ## 太空強化設計

  輝達表示，Kyber Galaxy 採用了耐輻射元件，以及一個用於監控電壓突波的硬體看門狗，這類突波源自單粒子翻轉（single-event upset）——即高能粒子撞擊半導體材料時所引發的故障。系統使用共形塗層（conformal coating）保護電路，並採用低逸氣材料，防止真空效應損壞電子元件，或污染衛星的感測器與雷射通訊鏈路。

  ## GeoNeMo 軟體工具包

  在硬體之外，輝達同步發表 GeoNeMo，定位為開放式地理空間 AI 工具包。其中包含 cuGeo——一套用於在 GPU 上處理柵格格式與向量幾何的函式庫，以及 cuRF——一套用於雷達訊號處理的函式庫。輝達表示，這些工具的目的是讓 AI 代理能夠執行地理空間操作——例如開啟雷達檔案或重新投影地圖圖層——而無需從頭學習這些任務。

  在早期基準測試中，輝達表示，以 cuGeo 搭配 RTX PRO 6000 Blackwell Server Edition GPU 執行 SpatialBench 時，地理空間操作速度較 x86 CPU 最高快達 17 倍。在合成孔徑雷達（SAR）後向投影方面——這是一種從原始雷達訊號資料合成影像的技術——輝達表示 cuRF 的速度較 x86 CPU 管線最高快達 32 倍。

  ## 產業意義

  報導此消息的 ServeTheHome 指出，這些系統據報將在數個季度內完成發射部署。SpaceX 也曾另行公開討論將輝達運算能力整合至其衛星的計畫，該媒體亦注意到此點。ServeTheHome 觀察到，將機架規模 AI 系統與 SpaceX 星艦（Starship）等重型運載火箭搭配，開創了一條在軌道上部署遠超以往衛星設計所能容納之運算規模的可行路徑。
date: "2026-12-04"
source_published: "2026-12-03T03:23:14.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["Nvidia"]
trust:
  score: 3
  reasoning: "Single source: NVIDIA Kyber Galaxy is bringing Vera Rubin NVL72 to Space (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/nvidia-kyber-galaxy-is-bringing-vera-rubin-nvl72-to-space/"
    title: "NVIDIA Kyber Galaxy is bringing Vera Rubin NVL72 to Space"
    trust: 3
    type: primary
    published_at: "2026-12-03T03:23:14.000Z"
---
