---
title_en: "NextSilicon Shows Arbel RISC-V Host CPU on Test Board at SC26"
title_zh: "NextSilicon 於 SC26 展示 Arbel RISC-V 伺服器處理器測試板"
summary_en: "NextSilicon displayed its Arbel RISC-V server processor on a test board at the SC26 supercomputing conference, marking a public showing of a chip the company originally developed as a control processor for its Maverick-2 dataflow accelerator before spinning it out as a standalone server CPU."
summary_zh: "NextSilicon 於 SC26 超級電腦大會上，以玻璃展示櫃公開展示 Arbel RISC-V 伺服器處理器的測試板，這顆晶片原為 Maverick-2 資料流加速器的控制處理器，如今已獨立打造為伺服器 CPU。採台積電 5 奈米製程、主頻 2.5 GHz，Arbel 被定位為 RISC-V 替代方案，業界預估此類主機處理器將於 2028 年開始正式進入資料中心市場。"
body_en: |
  NextSilicon displayed its Arbel RISC-V server processor on a test board at the SC26 supercomputing conference, offering a physical look at a chip the company originally developed as a control processor for its Maverick-2 dataflow accelerator before spinning it out as a standalone server CPU.

  The chip was shown inside a glass case at the company's booth, mounted on a carrier board. The assembly was neither a bare die nor a board with memory components attached, according to ServeTheHome, which noted the chip was marked with the number "34" — possibly indicating it was the 34th test sample off the production line.

  ## Specifications and architecture

  Arbel is fabricated on TSMC's 5-nanometer process node and runs at 2.5 GHz. NextSilicon has characterized the microarchitecture as 10-wide issue — meaning it can dispatch up to 10 instructions per clock cycle — with a 480-entry reorder buffer (a structure that allows instructions to execute out of program order and then retire in order). The per-core memory hierarchy consists of a 64KB L1 instruction cache, a 1MB L2 cache, and a 2MB L3 cache. The chip includes support for RVV, the RISC-V Vector extension, which enables data-parallel computation. It also supports DDR5 main memory and CXL, a cache-coherent interconnect standard used to attach accelerators and memory expanders to a host processor.

  RISC-V is an open instruction set architecture — a published specification that any company can implement without licensing fees — in contrast to x86 (used by Intel and AMD) and Arm (licensed from Arm Holdings).

  ## Origins in Maverick-2

  Arbel began as the serial control processor embedded in NextSilicon's Maverick-2, a dataflow accelerator with HBM3e (High Bandwidth Memory) aimed at high-performance computing customers. ServeTheHome reported the chip's lineage roughly a year before SC26. The decision to develop Arbel as a separate server processor reflects a broader industry pattern of control or embedded processors being promoted into host CPU roles as RISC-V capability matures.

  ## Where Arbel fits in the market

  ServeTheHome noted that a shipping version of Arbel would likely need clock speeds above 3 GHz and a core count in the 64-to-128 range to be competitive as a server CPU — the current 2.5 GHz test silicon falls below those thresholds. The publication described the broader competitive landscape as presently focused on AMD EPYC Venice, NVIDIA's Vera CPU, and an Arm-based AGI processor, with Intel Diamond Rapids expected in the Q2-to-Q3 2027 timeframe. Arbel is positioned as a RISC-V alternative targeting a different segment of that market.

  ## Industry timeline

  ServeTheHome said it expects RISC-V host processors to begin appearing in data centers in 2028, framing Arbel as an early example of the exploration now underway. The SC26 showing was a test-chip demonstration rather than a product announcement, and no launch date has been disclosed.
body_zh: |
  NextSilicon 在 SC26 超級電腦大會上，將 Arbel RISC-V 伺服器處理器展示於測試板上，讓外界首度得以親眼目睹這顆晶片的實體樣貌。該晶片原本是作為 Maverick-2 資料流加速器的控制處理器所開發，後來才被獨立出來，成為一款獨立的伺服器 CPU。

  這顆晶片被陳列在公司展位的玻璃展示櫃內，安裝於一塊載板上。根據 ServeTheHome 的報導，這組組件既非裸晶粒，也非附有記憶體元件的電路板，並注意到晶片上標有數字「34」，可能代表這是從生產線上取得的第 34 個測試樣品。

  ## 規格與架構

  Arbel 採用台積電 5 奈米製程打造，運作頻率為 2.5 GHz。NextSilicon 將其微架構定性為 10 路發射——意即每個時脈週期最多可派發 10 道指令——並配備容量達 480 個項目的重排序緩衝區（此結構允許指令以亂序方式執行，再依序退出）。每個核心的記憶體階層包含 64KB 的 L1 指令快取、1MB 的 L2 快取，以及 2MB 的 L3 快取。該晶片支援 RVV（RISC-V 向量擴充指令集），可實現資料平行運算，同時亦支援 DDR5 主記憶體與 CXL——一種快取一致性互連標準，用於將加速器與記憶體擴充器連接至主機處理器。

  RISC-V 是一種開放指令集架構——任何公司均可依已公開的規格自行實作，無需支付授權費——有別於 x86（英特爾與 AMD 採用）及 Arm（授權自 Arm Holdings）。

  ## 源自 Maverick-2 的出身

  Arbel 最初是以 NextSilicon Maverick-2 內嵌串列控制處理器的身分誕生。Maverick-2 是一款搭載 HBM3e（高頻寬記憶體）的資料流加速器，主要面向高效能運算客戶。ServeTheHome 早在 SC26 大約一年前，便已報導了這顆晶片的來歷。NextSilicon 決定將 Arbel 發展為獨立伺服器處理器，反映了業界更廣泛的趨勢——隨著 RISC-V 能力日趨成熟，原本的控制或嵌入式處理器正逐漸被提升至主機 CPU 的角色。

  ## Arbel 的市場定位

  ServeTheHome 指出，Arbel 若要在伺服器 CPU 市場具備競爭力，量產版本的時脈速度可能需要超過 3 GHz，核心數量也需達到 64 至 128 顆的範圍——目前 2.5 GHz 的測試矽片尚未達到這些門檻。該媒體描述當前較為廣泛的競爭格局，主要圍繞 AMD EPYC Venice、輝達的 Vera CPU，以及一款基於 Arm 架構的 AGI 處理器，英特爾的 Diamond Rapids 則預計於 2027 年第二至第三季推出。Arbel 定位為 RISC-V 替代方案，鎖定市場中的不同細分領域。

  ## 產業發展時程

  ServeTheHome 表示，預期 RISC-V 主機處理器將於 2028 年開始正式進入資料中心，並將 Arbel 定位為目前探索浪潮中的早期代表案例。SC26 的展示屬於測試晶片示範性質，並非產品正式發表，目前也尚未公布任何上市日期。
date: "2026-11-30"
source_published: "2026-11-28T20:52:48.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["AMD", "Coherent", "Intel", "Nvidia", "TSMC"]
trust:
  score: 3
  reasoning: "Single source: NextSilicon Arbel RISC-V CPU Shown at SC26 (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/nextsilicon-arbel-risc-v-cpu-shown-at-sc26/"
    title: "NextSilicon Arbel RISC-V CPU Shown at SC26"
    trust: 3
    type: primary
    published_at: "2026-11-28T20:52:48.000Z"
---
