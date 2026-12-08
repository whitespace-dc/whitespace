---
title_en: "MSI EdgeXpert MS-C931 Extends GB10 Workstation Platform to Key Taiwanese OEM"
title_zh: "微星EdgeXpert MS-C931：輝達GB10平台再添台灣OEM生力軍"
summary_en: "MSI has released the EdgeXpert MS-C931, a GB10-based small-form-factor workstation that brings NVIDIA's mini-PC platform to one of its principal Taiwanese OEM partners. The system follows the GB10 platform's standardized core hardware, offering 128GB LPDDR5X memory, 1 PFLOP FP4 AI compute, and dual 200Gbps ConnectX-7 networking in a 1.2-kilogram chassis."
summary_zh: "微星科技推出 EdgeXpert MS-C931，採用輝達 GB10 超晶片，以 1.2 公斤的緊湊機身提供 1 PFLOP FP4 AI 運算效能、128GB LPDDR5X 記憶體與雙 200Gbps ConnectX-7 高速網路。這款小型工作站讓微星正式加入 GB10 生態系，完善其兩階段輝達 AI 工作站產品組合。"
body_en: |
  MSI has entered the GB10 small-form-factor workstation market with the EdgeXpert MS-C931, completing the Taiwanese OEM's NVIDIA-based system lineup more than a year after NVIDIA launched the GB10 ecosystem and its own DGX Spark reference design.

  The MS-C931 ships with NVIDIA's GB10 Superchip — a system-on-chip combining 10 Arm Cortex-X925 performance cores, 10 Arm Cortex-A725 efficiency cores, and a Blackwell GB20B GPU with 48 streaming multiprocessors — alongside 128GB of LPDDR5X-8533 memory soldered to the board. AI compute is rated at 1 petaFLOP (one quadrillion floating-point operations per second) at FP4 precision, the low-precision format used for inference workloads. Storage is provided by a 4TB TLC NAND solid-state drive on an M.2-2242 PCIe Gen 4 x4 slot. The system is powered by a 240-watt external adapter delivered over USB-C.

  According to ServeTheHome, demand for GB10 mini-PC workstations remains strong even as multiple price increases from ongoing DRAM and NAND supply shortages have raised costs. The publication attributes continuing demand to growth in agentic AI tasks and use of the systems as local coding assistants.

  ## Platform Standardization Limits OEM Differentiation

  NVIDIA exercises tight control over the GB10 platform, and the core hardware configuration is identical across every GB10 SFF workstation reviewed to date, ServeTheHome reported. That uniformity — the same SoC, the same 128GB memory capacity, the same ConnectX-7 networking silicon, all in a chassis just over one liter in volume — leaves partner companies with limited scope for hardware differentiation beyond chassis design and SSD selection.

  For MSI, the MS-C931 sits alongside the XpertStation WS300, its DGX Station-class system, completing a two-tier NVIDIA AI workstation portfolio. ServeTheHome noted that for a core NVIDIA partner, offering a GB10 product is effectively a requirement to serve customers across the full range of NVIDIA-based systems.

  ## Chassis and Port Layout

  The MS-C931 measures 151 x 151 x 52 millimeters and weighs 1.2 kilograms, making it marginally larger than NVIDIA's own DGX Spark. The chassis is a plain black box with a front panel devoted entirely to ventilation and an MSI logo; there are no ports or status indicators on the front face, and the power button is located on the rear.

  The rear panel carries four USB Type-C ports, all running at USB 3.2 Gen 2x2 for a maximum of 20 gigabits per second each. The leftmost port doubles as the power input, using the USB-C Extended Power Range standard that supports up to 240 watts. The remaining three USB-C ports support DisplayPort 2.1 via alternate mode for connecting external displays. A dedicated HDMI 2.1a port provides a fifth display output option.

  MSI's port labeling was highlighted by ServeTheHome as notably clear: the USB-C cluster carries current-generation USB-IF power port markings, and the sole charging port is additionally labeled as the only power-delivery input — a distinction the publication noted is not universal across GB10 systems.

  Side panels include air vents toward the rear of the chassis, and MSI has fitted a Kensington lock slot — a physical security anchor point for a cable lock — which ServeTheHome described as a feature that is not widespread among GB10 systems despite the high cost of the hardware.

  ## Networking Architecture

  The networking stack is where GB10 workstations diverge most sharply from conventional mini-PCs. The MS-C931 carries a 10 Gigabit Ethernet RJ45 port for local network connectivity, plus two QSFP112 ports each rated at 200 Gbps and driven by an NVIDIA ConnectX-7 network interface card — the same high-end NIC found in data center servers.

  The ConnectX-7 integration introduces a PCIe bandwidth constraint specific to the GB10 platform. Fully utilizing a 200 Gbps network link requires a PCIe 5.0 x8 connection, but the GB10 SoC provides PCIe 5.0 root ports with a maximum width of x4. To work around this, the NIC is connected across two x4 ports, providing equivalent aggregate bandwidth to a single x8 slot but causing the NIC to present to the operating system as four separate network interfaces rather than one, ServeTheHome explained. The publication drew a comparison to the NVIDIA ConnectX-8 C8240 800G dual-port NIC, which uses a similar split-connection topology at higher bandwidth.

  ServeTheHome's Patrick Kennedy has characterized GB10 boxes broadly as ConnectX-7 NICs with a high-performance SoC and memory attached, reflecting the networking hardware's outsized role in the platform's value proposition. The 200 Gbps ports are intended to enable scale-out configurations: the most common expected deployment is a two-node setup connected by a single direct cable, with larger clusters possible through a network switch.

  An integrated Wi-Fi 7 (2x2) radio with Bluetooth 5.4 rounds out the connectivity options.

  ## Significance

  The MS-C931's arrival confirms that the GB10 platform has reached the point where NVIDIA's full roster of major OEM partners has shipped a product, with MSI joining the who's who of hardware companies now offering GB10-based systems. The standardized platform model means buyers across vendors receive functionally equivalent compute and networking performance; competition among OEMs is concentrated on chassis features, build quality, and partner support rather than core silicon.

  With GB10 demand described as continuing to climb despite successive price increases, the pipeline of new OEM entrants and the expansion of use cases into agentic workloads and developer tooling suggest the platform's commercial lifecycle extends well beyond its initial launch window.
body_zh: |
  微星科技（MSI）正式進軍 GB10 小型工作站市場，推出 EdgeXpert MS-C931，為這家台灣 OEM 廠商的輝達（NVIDIA）系統產品線劃下句點——距輝達推出 GB10 生態系及其 DGX Spark 參考設計，已逾一年。

  MS-C931 搭載輝達 GB10 超晶片（Superchip）——這款系統單晶片整合了 10 顆 Arm Cortex-X925 高效能核心、10 顆 Arm Cortex-A725 節能核心，以及配備 48 組串流多處理器的 Blackwell GB20B GPU——並板載 128GB LPDDR5X-8533 記憶體。AI 運算效能以 FP4 精度衡量達 1 PFLOP（即每秒一千兆次浮點運算），FP4 是推論工作負載常用的低精度格式。儲存方面採用 M.2-2242 PCIe Gen 4 x4 插槽上的 4TB TLC NAND 固態硬碟，系統電源則透過 USB-C 連接 240 瓦外接變壓器供電。

  根據 ServeTheHome 的報導，儘管 DRAM 與 NAND 供應短缺導致售價多輪調漲，GB10 迷你 PC 工作站的市場需求依然強勁。該媒體將需求持續熱絡歸因於代理型 AI（agentic AI）任務的成長，以及將這類系統用作本機程式撰寫助理的需求攀升。

  ## 平台標準化壓縮 OEM 差異化空間

  ServeTheHome 指出，輝達對 GB10 平台實施嚴格管控，迄今所有已評測的 GB10 小型工作站核心硬體配置完全一致。這種高度一致性——相同的 SoC、相同的 128GB 記憶體容量、相同的 ConnectX-7 網路晶片，機體容積均略逾一公升——使各合作廠商在硬體差異化上的空間極為有限，僅剩機殼設計與固態硬碟的選型。

  對微星而言，MS-C931 與其旗艦機型 XpertStation WS300（定位等同 DGX Station 等級的系統）並列，共同構成一套兩階段輝達 AI 工作站產品組合。ServeTheHome 指出，對輝達的核心合作夥伴而言，推出 GB10 產品，實際上是服務全系列輝達系統客戶的必要條件。

  ## 機殼外觀與連接埠配置

  MS-C931 尺寸為 151 × 151 × 52 公釐，重量 1.2 公斤，略大於輝達自家的 DGX Spark。機殼採純黑色設計，前面板全數用於散熱進風，並印有微星商標；前面板無任何連接埠或狀態指示燈，電源按鈕位於後方。

  後面板配置四個 USB Type-C 連接埠，均支援 USB 3.2 Gen 2x2，每埠最高傳輸速率為 20Gbps。最左側的 USB-C 埠兼作電源輸入，採用支援最高 240 瓦的 USB-C 延伸電源範圍（Extended Power Range）標準。其餘三個 USB-C 埠透過替代模式（alternate mode）支援 DisplayPort 2.1，可連接外部顯示器。後面板另設一個 HDMI 2.1a 連接埠，提供第五個顯示器輸出選項。

  ServeTheHome 特別肯定微星在連接埠標示上的清晰度：USB-C 連接埠群採用現行 USB-IF 電源埠標記，且唯一的充電埠另外標明其為唯一電源輸入端——這項細節在 GB10 系統中並非普遍做法，該媒體特此指出。

  側面板後段設有散熱通風孔，微星另配置了肯辛頓鎖槽（Kensington lock slot）——一種用於纜線鎖的實體防盜錨點。ServeTheHome 表示，考量到此類硬體的高昂售價，肯辛頓鎖槽在 GB10 系統中並不多見，微星此舉值得一提。

  ## 網路架構

  網路配置是 GB10 工作站與一般迷你 PC 差異最為懸殊之處。MS-C931 配備一個 10GbE RJ45 乙太網路埠供區域網路連線，另有兩個 QSFP112 連接埠各達 200Gbps，由輝達 ConnectX-7 網路介面卡（NIC）驅動——與資料中心伺服器所採用的高階 NIC 相同。

  ConnectX-7 的整合帶來了 GB10 平台特有的 PCIe 頻寬限制。要充分發揮 200Gbps 網路鏈路的速率，需要 PCIe 5.0 x8 連線，然而 GB10 SoC 的 PCIe 5.0 根埠最大寬度僅為 x4。為繞過此限制，NIC 透過兩個 x4 埠連接，提供等同單一 x8 插槽的總頻寬，但這使作業系統將該 NIC 識別為四個獨立網路介面，而非單一介面，ServeTheHome 對此詳加說明。該媒體並以輝達 ConnectX-8 C8240 800G 雙埠 NIC 為例說明，後者在更高頻寬下採用類似的分離連線拓撲。

  ServeTheHome 的 Patrick Kennedy 曾廣泛形容 GB10 系統本質上是「附帶高效能 SoC 與記憶體的 ConnectX-7 NIC」，點出網路硬體在這一平台價值主張中舉足輕重的地位。200Gbps 連接埠旨在支援橫向擴展（scale-out）配置：最常見的預期部署為兩節點以單條直連纜線相連，透過網路交換器則可組建更大規模的叢集。

  機體另整合 Wi-Fi 7（2×2）無線網路模組，並支援藍牙 5.4。

  ## 意義

  MS-C931 的問世，印證了 GB10 平台已達成輝達所有主要 OEM 合作夥伴均已推出產品的里程碑，微星正式加入這份硬體廠商名單。標準化平台模式意味著，消費者無論選購哪家廠商的產品，所獲得的運算與網路效能在功能上是等效的；OEM 廠商之間的競爭，已集中在機殼設計、製造品質與夥伴支援等層面，而非核心晶片。

  在 GB10 需求即便歷經多輪漲價仍持續攀升的背景下，新 OEM 廠商的陸續加入，以及使用情境向代理型工作負載與開發者工具鏈的延伸，均顯示這一平台的商業生命週期已遠超其初始發布的時間窗口。
date: "2026-12-09"
source_published: "2026-12-07T20:33:52.000Z"
category: "compute"
secondary_categories: []
region: ["Taiwan"]
vendor: ["Nvidia"]
trust:
  score: 4
  reasoning: "Single source: MSI EdgeXpert MS-C931 Review: MSI’s Expert Take on GB10 (trust 4/5)."
sources:
  - url: "https://www.servethehome.com/msi-edgexpert-ms-c931-review-msis-expert-take-on-gb10/"
    title: "MSI EdgeXpert MS-C931 Review: MSI’s Expert Take on GB10"
    trust: 4
    type: primary
    published_at: "2026-12-07T20:33:52.000Z"
---
