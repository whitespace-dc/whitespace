---
title_en: "Phison Pascari X201P NVMe SSD Hits 14.8 GB/s Reads with SK Hynix 321-Layer V9 NAND"
title_zh: "群聯 Pascari X201P 換裝 SK Hynix V9 NAND，讀速達 14.8 GB/s"
summary_en: "Phison has released the Pascari X201P, its third-generation enterprise NVMe SSD, upgrading the NAND from SK hynix's 176-layer V7 to 321-layer V9 TLC and pushing sequential reads to 14.8 GB/s and random reads to 3.25 million IOPS on the 15.36TB model."
summary_zh: "群聯正式推出第三代企業級 NVMe 固態硬碟 Pascari X201P，將 NAND 由 SK Hynix 176 層 V7 升級至 321 層 V9 TLC，並將順序讀取速率推至 14.8 GB/s；15.36TB 規格的隨機讀取效能更達 325 萬 IOPS，為整個 X201P 產品線的寫入效能冠軍。"
body_en: |
  Phison has released the Pascari X201P, its third-generation enterprise NVMe solid-state drive, swapping in SK hynix's newest 321-layer V9 TLC NAND — up from the 176-layer V7 used in the X200P — and lifting sequential read throughput to 14.8 GB/s with random read performance reaching 3.25 million IOPS on the 15.36TB model reviewed by ServeTheHome.

  The drive ships in capacities of 7.68TB, 15.36TB, and 30.72TB in both 2.5-inch U.2 and E3.S form factors. All SKUs are rated for 14.8 GB/s sequential reads, while sequential write performance varies by capacity: 9.2 GB/s on the 7.68TB model, 11.8 GB/s on the 15.36TB, and 10 GB/s on the 30.72TB. Random write IOPS follow a similar pattern — 480K, 600K, and 490K respectively — making the 15.36TB the strongest-writing model in the lineup. The drives connect via PCIe Gen5 x4 and comply with the NVMe 2.0d specification. Active power is rated at up to 25 watts; idle power at up to 5 watts. Endurance is rated at 1 DWPD (drive writes per day), equivalent to 28 petabytes written over the drive's warranted lifetime.

  ## NAND upgrade and controller

  The central change from the X200P to the X201P is the NAND. SK hynix's V9 offers both higher density and higher performance than the V7 it replaces, and Phison says the newer flash gives an additional performance boost on top of what the controller already delivers. The controller itself — the Phison X2, model PS5302-X2 — carries over unchanged from the X200P generation. It operates on a 12-nanometer fabrication process, uses 16 NAND channels for parallelism, and supports either a single PCIe Gen5 x4 port or a dual-port 2×2 configuration for server architectures that require it. ServeTheHome noted that the 12nm process node, now approaching a decade old in industry terms, continues to handle demanding enterprise controller workloads.

  The physical drive follows standard enterprise U.2 conventions: a 2.5-inch, 15mm-thick metal enclosure with fin-etched surfaces for passive heat dissipation and ventilation grating on both sides to promote airflow over internal components. Phison retains the proprietary diagnostic port first seen on the X200P. Sequential write performance for U.2 at 15.36TB is 11.8 GB/s versus 11.0 GB/s for the E3.S variant of the same capacity, giving server operators a choice of form factor without a significant performance penalty.

  ## Market position

  Phison occupies an unusual position in the enterprise storage market. According to ServeTheHome's analysis, the AI-driven demand surge for NAND has divided the SSD industry roughly into two camps: fully vertically integrated manufacturers that produce both NAND and finished drives, and pure-play assemblers that source all components externally and have faced significant margin pressure as NAND prices fluctuated. Phison sits between those two poles as the sole company that designs its own SSD controller while sourcing NAND from outside suppliers. The publication describes this as a niche that has worked in Phison's favor, allowing it to retain pricing leverage through controller differentiation even as it remains exposed to NAND commodity pricing.

  The Pascari X201P is classified within Phison's lineup as a TLC-based mixed-workload drive, in contrast to the Pascari X201E, which the company positions for more write-intensive use cases. TLC — triple-level cell — NAND stores three bits per cell, offering a balance of density and endurance that sits above QLC (four bits per cell, lower endurance) but below SLC or MLC in write performance. The 1 DWPD endurance rating reflects that positioning.

  ## Significance

  The X201P demonstrates that NAND generation transitions can deliver meaningful performance improvements on existing controller platforms without a full controller redesign cycle. The move from SK hynix V7 to V9 — adding 145 layers and improving both density and speed — allows Phison to refresh drive performance and capacity ceilings while keeping its PCIe Gen5 controller architecture stable. For data center buyers evaluating high-capacity U.2 drives for read-intensive and mixed workloads, the 15.36TB model is Phison's current top performer on write metrics across the X201P family, with the 30.72TB option available for deployments requiring maximum per-drive capacity.
body_zh: |
  群聯（Phison）正式推出 Pascari X201P，這是其第三代企業級 NVMe 固態硬碟，核心升級在於換用 SK Hynix 最新的 321 層 V9 TLC NAND——相較前代 X200P 所採用的 176 層 V7 有顯著提升——並將順序讀取吞吐量推至 14.8 GB/s，15.36TB 規格的隨機讀取效能更達 325 萬 IOPS，以上數據來自 ServeTheHome 的實測報告。

  此款固態硬碟提供 7.68TB、15.36TB 及 30.72TB 三種容量，外型規格涵蓋 2.5 吋 U.2 與 E3.S 兩種選項。所有 SKU 均標榜 14.8 GB/s 的順序讀取速率，順序寫入速率則依容量不同而有所差異：7.68TB 為 9.2 GB/s、15.36TB 為 11.8 GB/s、30.72TB 為 10 GB/s。隨機寫入 IOPS 亦呈類似規律，分別為 48 萬、60 萬及 49 萬，使 15.36TB 成為整個產品線寫入效能最強的規格。此硬碟採用 PCIe Gen5 x4 介面，符合 NVMe 2.0d 規範；作動功耗最高 25 瓦，待機功耗最高 5 瓦；耐寫度標定為 1 DWPD（每日全碟寫入次數），換算後整個保固期間的總寫入量達 28 PB（拍位元組）。

  ## NAND 升級與控制器

  從 X200P 到 X201P，最核心的變化在於 NAND 本身。SK Hynix V9 相較其前身 V7，無論密度或效能均有所提升；群聯表示，新世代快閃記憶體在控制器既有的效能基礎之上，更帶來額外的增益空間。控制器本身——群聯 X2，型號 PS5302-X2——從 X200P 世代原封不動沿用至今，採用 12 奈米製程，配備 16 條 NAND 通道以提升平行運算效能，同時支援單一 PCIe Gen5 x4 埠或雙埠 2×2 配置，以因應有雙埠架構需求的伺服器設計。ServeTheHome 指出，這顆 12 奈米製程節點在業界而言已將近十年歷史，時至今日仍能勝任要求嚴苛的企業級控制器工作負載。

  硬碟外觀遵循標準企業 U.2 設計：2.5 吋、厚度 15 公釐的金屬外殼，表面採翅片蝕刻設計輔助被動散熱，殼體兩側均設有通風柵格，促進內部元件的氣流循環。群聯保留了 X200P 首次引入的專屬診斷埠。同為 15.36TB 容量，U.2 規格的順序寫入速率為 11.8 GB/s，E3.S 則為 11.0 GB/s，讓伺服器業者在選擇外型規格時無需承受顯著的效能代價。

  ## 市場定位

  群聯在企業儲存市場佔據著一個獨特的位置。根據 ServeTheHome 的分析，AI 需求爆發帶動 NAND 市場急速成長，已將固態硬碟產業粗略劃分為兩大陣營：一是同時生產 NAND 與成品硬碟的垂直整合型廠商，二是所有零組件均仰賴外購的純組裝廠，後者在 NAND 價格劇烈波動的過程中承受了相當大的毛利壓力。群聯則介於兩者之間——它是業界唯一自行設計 SSD 控制器、同時向外部廠商採購 NAND 的企業。ServeTheHome 將此定位形容為對群聯有利的利基，使其得以透過控制器差異化維持定價影響力，即便仍須暴露在 NAND 商品化定價的波動風險之中。

  Pascari X201P 在群聯產品線中被歸類為 TLC 混合工作負載硬碟，有別於公司針對高寫入密集場景所定位的 Pascari X201E。TLC（三層式儲存單元）NAND 每個儲存單元存放三個位元，在密度與耐用性之間取得平衡——耐寫度優於 QLC（四個位元、耐寫度較低），但寫入效能不及 SLC 或 MLC。1 DWPD 的耐寫度標定正是反映了這一定位。

  ## 意義

  X201P 的問世印證了一項事實：NAND 世代的換代升級，即使不涉及完整的控制器重新設計週期，也能在既有控制器平台上帶來實質性的效能提升。從 SK Hynix V7 躍升至 V9——增加 145 層堆疊、同步改善密度與速度——讓群聯在維持 PCIe Gen5 控制器架構穩定的前提下，刷新了硬碟效能與容量的天花板。對於正在評估高容量 U.2 硬碟、以應對讀取密集型及混合工作負載的資料中心買家而言，15.36TB 規格在整個 X201P 產品線中寫入指標表現最為亮眼；若部署場景有最大化單碟容量的需求，30.72TB 規格亦是可供考量的選項。
date: "2026-12-17"
source_published: "2026-12-15T23:00:35.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["SK Hynix"]
trust:
  score: 4
  reasoning: "Single source: Phison Pascari X201P 15.36TB U.2 NVMe SSD Review (trust 4/5)."
sources:
  - url: "https://www.servethehome.com/phison-pascari-x201p-15-36tb-u-2-nvme-ssd-review/"
    title: "Phison Pascari X201P 15.36TB U.2 NVMe SSD Review"
    trust: 4
    type: primary
    published_at: "2026-12-15T23:00:35.000Z"
---
