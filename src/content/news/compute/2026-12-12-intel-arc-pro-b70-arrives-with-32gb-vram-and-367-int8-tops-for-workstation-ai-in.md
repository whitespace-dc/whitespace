---
title_en: "Intel Arc Pro B70 arrives with 32GB VRAM and 367 INT8 TOPS for workstation AI inference"
title_zh: "Intel Arc Pro B70攜32GB VRAM與367 INT8 TOPS進軍工作站AI推論"
summary_en: "Intel's Arc Pro B70 workstation GPU, based on the Battlemage BMG-G31 chip with 32GB of GDDR6 and 367 INT8 TOPS of peak matrix throughput, has reached ServeTheHome's labs, marking the first full review of Intel's highest-end discrete GPU to date. The card positions Intel as a lower-cost alternative to AMD and NVIDIA for local AI inference, though a floating-point precision ceiling at FP16 limits its compute scaling compared to rivals."
summary_zh: "Intel迄今最高階的獨立顯示卡Arc Pro B70工作站GPU，搭載32GB GDDR6記憶體與367 INT8 TOPS峰值矩陣吞吐量，近日完成首次完整評測，以低於輝達同等規格產品的售價切入本地端AI推論市場。然而，Battlemage架構的浮點精度上限為FP16，在運算擴展性上仍不及支援FP8的AMD及支援FP4的輝達競品。"
body_en: |
  Intel's Arc Pro B70 workstation graphics card, the company's highest-end discrete GPU to date, has arrived for independent review carrying 32GB of GDDR6 memory and a rated peak of 367 INT8 TOPS (tera-operations per second, a measure of integer matrix throughput), according to ServeTheHome. The card is built on Intel's Battlemage architecture and is aimed at the growing market for locally hosted AI inference workloads, where it undercuts NVIDIA on price at equivalent memory capacity.

  The B70 uses Intel's BMG-G31 GPU, which comprises 32 Xe cores — Intel's term for its shader multiprocessors — each containing 8 XMX matrix engines, Intel's dedicated hardware for tensor and matrix math. The 256 total XMX engines, clocked at a peak of 2.8 GHz, produce the rated 367 INT8 TOPS figure. At FP16 (16-bit floating-point), peak vector throughput is 183.5 TFLOPS (tera-floating-point operations per second). The card connects to the host system over a PCIe Gen5 x16 slot and carries a total board power (TBP) of 230W.

  ## Memory and bandwidth

  The 32GB GDDR6 frame buffer is organized across 16 memory chips arranged in clamshell fashion — chips mounted on both sides of the PCB — on a 256-bit bus. At 19 Gbps per pin, total memory bandwidth reaches 608 GB/s. The card includes soft error-correcting code (ECC) memory support, a feature that reduces the risk of silent data corruption and is particularly relevant when multiple cards are deployed together, as is common in multi-card inference nodes. Intel's G31 GPU is not used in any other product, making the B70 and the lower-tier B65 the only Intel products that offer 32GB of VRAM.

  The physical form factor is a dual-slot, full-height full-length (FHFL) PCIe card measuring 267 x 110 x 39 mm, built to fit within standard workstation chassis alongside other expansion cards.

  ## Competitive positioning

  ServeTheHome places the B70 in a market segment increasingly contested between all three major GPU vendors. NVIDIA holds the top position with its RTX Pro Blackwell generation cards; AMD competes with its Radeon AI Pro R9700, which ServeTheHome rates at 383 INT8 TOPS and supports FP8 precision. Intel's 367 TOPS figure comes close to AMD's rating on paper, but the competitive gap widens on the precision side.

  The Battlemage architecture supports integer formats as low as INT2 but tops out at FP16 and TF16 on the floating-point side. AMD's R9700 supports FP8; NVIDIA's RTX Pro generation supports FP4. Lower-precision floating-point formats allow a card to perform more compute operations per second for a given model, compounding throughput gains beyond what raw TOPS figures suggest. Intel's FP16 floor does not prevent users from loading models quantized to lower bit widths for memory-saving purposes — for example, fitting a 30-billion-parameter model onto the card at FP6 — but it does mean the hardware cannot extract additional compute throughput from those formats. That distinction, ServeTheHome notes, is why Intel and its partners quote INT8 rather than a floating-point figure as the headline performance metric.

  ## Market and channel structure

  Intel occupies an unusual position in the add-in board market. Unlike NVIDIA, which sells exclusively through PNY for its workstation line, or AMD, which routes all Radeon Pro cards through third-party partners, Intel both manufactures its own reference Arc Pro B70 and supplies the GPU to several AIB (add-in board) partner manufacturers. The reference card reviewed by ServeTheHome is Intel's own design; partner cards with different cooling configurations, power delivery, and thermal performance are expected to follow.

  Intel sets clockspeeds, memory specifications, and hardware features across all B70 cards, but leaves thermal solution, TBP targets, and power delivery to individual vendors. That flexibility opens the door to more variation across the B70 lineup than is typical for AMD's Radeon Pro family, ServeTheHome said.

  ## Significance

  The B70 represents Intel's first entry into the high-end workstation inference segment with a commercially available, partner-supported product. The company has drawn sustained criticism for falling behind in GPU-based AI acceleration, and the Arc Pro B series — originally Intel's workstation graphics line — has become its primary commercial response. By pairing a competitive TOPS figure with 32GB of VRAM at a price below comparable NVIDIA offerings, Intel has staked out a position as a cost-effective option for buyers whose model-size requirements are met by 32GB and who do not need sub-FP16 floating-point compute throughput.

  ServeTheHome noted it plans to test multiple partner-built Arc Pro B70 cards in the coming weeks, which will provide a broader picture of how the platform performs across different board designs.
body_zh: |
  Intel迄今最高階的獨立顯示卡——Arc Pro B70工作站繪圖卡，已完成首次獨立評測。根據ServeTheHome的報告，這張卡搭載32GB GDDR6記憶體，額定峰值為367 INT8 TOPS（每秒兆次整數矩陣運算）。Arc Pro B70採用Intel Battlemage架構，主攻本地端AI推論工作負載這一快速成長的市場，在同等記憶體容量的前提下，價格低於輝達（NVIDIA）的對應產品。

  B70採用Intel的BMG-G31 GPU，內含32組Xe核心——這是Intel對其著色器多處理器的稱呼——每組核心內建8個XMX矩陣引擎，即Intel專為張量與矩陣運算設計的專用硬體。共256個XMX引擎在最高2.8 GHz時脈下，可達到367 INT8 TOPS的額定效能。在FP16（16位元浮點）下，峰值向量運算吞吐量為183.5 TFLOPS（每秒兆次浮點運算）。這張卡透過PCIe Gen5 x16插槽與主機系統連接，總板卡功耗（TBP）為230W。

  ## 記憶體與頻寬

  32GB GDDR6顯示記憶體緩衝區由16顆記憶體晶片組成，採夾心式（clamshell）配置——晶片分別焊接於PCB兩面——並透過256位元匯流排運作。在每接腳19 Gbps的速率下，總記憶體頻寬可達608 GB/s。這張卡支援軟式錯誤更正碼（ECC）記憶體功能，可降低靜默式資料損毀的風險；在多卡並行部署的AI推論節點情境中，此功能尤為關鍵。Intel的G31 GPU並未用於其他任何產品，因此B70與低階版B65，是目前Intel唯二提供32GB VRAM的產品。

  外形規格方面，這是一張雙槽、全高全長（FHFL）PCIe介面卡，尺寸為267 × 110 × 39 mm，可順利安裝於標準工作站機箱，並與其他擴充卡並排共存。

  ## 競爭定位

  ServeTheHome將B70定位於一個三大GPU廠商激烈角逐的市場區塊。輝達以其RTX Pro Blackwell世代產品居於頂端；AMD則以Radeon AI Pro R9700迎戰，ServeTheHome評測其INT8 TOPS達383，且支援FP8精度。Intel的367 TOPS在帳面數字上接近AMD的規格，但在精度層面，兩者的競爭差距便明顯拉開。

  Battlemage架構在整數端支援低至INT2的格式，但在浮點端僅支援至FP16與TF16。AMD的R9700支援FP8；輝達的RTX Pro世代則支援FP4。更低精度的浮點格式可讓顯示卡在相同條件下執行更多運算，其帶來的吞吐量提升效果，遠超過原始TOPS數字所呈現的幅度。Intel的FP16精度下限，並不妨礙使用者將模型量化至更低位元寬以節省記憶體空間——例如，將一個300億參數的模型以FP6格式載入這張卡——但這確實意味著硬體無法從這些格式中進一步榨取額外的運算吞吐量。ServeTheHome指出，這正是Intel與其合作夥伴選擇以INT8而非浮點數字作為主打效能指標的原因。

  ## 市場與通路結構

  Intel在附加板卡（AIB）市場中佔有一個頗為特殊的位置。輝達的工作站產品線僅透過PNY單一通路商銷售；AMD則將所有Radeon Pro顯示卡全數交由第三方合作夥伴代工；Intel則不同，既自行生產Arc Pro B70的參考設計卡，也同時向多家AIB合作夥伴廠商供應GPU。ServeTheHome所評測的，正是Intel自家設計的參考版本；搭載不同散熱設計、供電配置與熱性能表現的合作夥伴版本，預計將陸續推出。

  Intel統一設定所有B70產品的時脈頻率、記憶體規格與硬體功能，但散熱解決方案、TBP目標與供電設計則交由各廠商自行決定。ServeTheHome表示，這種彈性使得B70產品線的變異程度，可能高於AMD Radeon Pro系列的一般水準。

  ## 市場意義

  B70標誌著Intel首次以具備商業可用性、並有合作夥伴支援的產品，正式進軍高階工作站推論市場。長期以來，Intel在GPU加速AI運算方面落後競爭對手的批評從未間斷；Arc Pro B系列——本為Intel的工作站繪圖產品線——如今已成為其主要的商業反攻利器。憑藉具競爭力的TOPS數字，搭配32GB VRAM，並以低於輝達同類產品的售價切入，Intel已為自己爭取到明確的市場定位：對於那些32GB已足以應付模型規模需求、且不需要FP16以下浮點運算吞吐量的買家而言，這是一個具有成本效益的選擇。

  ServeTheHome表示，計劃在未來數週內測試多張合作夥伴廠商版本的Arc Pro B70，以更全面地呈現這個平台在不同板卡設計下的實際表現。
date: "2026-12-12"
source_published: "2026-12-11T00:09:21.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["AMD", "Intel", "Nvidia"]
trust:
  score: 4
  reasoning: "Single source: Intel Arc Pro B70 Review: Fighting For Workstation Inference (trust 4/5)."
sources:
  - url: "https://www.servethehome.com/intel-arc-pro-b70-review-fighting-for-workstation-inference/"
    title: "Intel Arc Pro B70 Review: Fighting For Workstation Inference"
    trust: 4
    type: primary
    published_at: "2026-12-11T00:09:21.000Z"
---
