---
title_en: "Kioxia XD8 PCIe Gen5 E1.S SSD reaches 12.5 GB/s reads in capacities to 7.68TB"
title_zh: "Kioxia XD8 PCIe Gen5 E1.S SSD讀取速度達12.5 GB/s，容量最高7.68TB"
summary_en: "Kioxia has released the XD8, its third-generation data center E1.S SSD, offering PCIe Gen5 x4 sequential reads of 12.5 GB/s across 1.92TB, 3.84TB, and 7.68TB capacities. The read-focused drive targets hyperscale operators building dense, low-profile servers where E1.S drives free space for processors and accelerators."
summary_zh: "Kioxia推出第三代資料中心E1.S規格固態硬碟XD8，透過PCIe Gen5 x4介面實現12.5 GB/s循序讀取速度，提供1.92TB、3.84TB及7.68TB三種容量選擇，專為需要在伺服器內騰出更多空間給處理器與加速器的超大規模業者設計。"
body_en: |
  Kioxia has released the XD8, its third-generation data center SSD in the E1.S form factor, delivering PCIe Gen5 x4 sequential read throughput of 12.5 GB/s across 1.92TB, 3.84TB, and 7.68TB capacities. The company positions the drive at hyperscale data center operators who build read-heavy server configurations that leave maximum room for processors and accelerator hardware.

  ## Performance specifications

  All three capacities sustain sequential reads of 12.5 GB/s, the rated maximum of the PCIe Gen5 x4 interface, according to ServeTheHome's review. The drives use the NVMe 2.0 (Non-Volatile Memory Express) protocol. Performance and power consumption scale with capacity:

  - **1.92TB**: 3.1 GB/s sequential write, 1.7 million random read IOPS (input/output operations per second), 100,000 random write IOPS, 17 W active power
  - **3.84TB**: 5.8 GB/s sequential write, 2.3 million random read IOPS, 200,000 random write IOPS, 20 W active power
  - **7.68TB**: 5.8 GB/s sequential write, 2.3 million random read IOPS, 250,000 random write IOPS, 21 W active power

  Idle power is rated at 5 W across all capacities. Write endurance is rated at 1 DWPD (drive writes per day) for the full lineup, meaning the drive's entire capacity can be overwritten once daily over its rated lifespan. The 3.84TB and 7.68TB configurations deliver approximately 53% higher write performance than the 1.92TB model, the review stated.

  ## Form factor

  E1.S is the smallest variant of the EDSFF (Enterprise and Data Center SSD Form Factor) standard, a specification developed for dense, low-profile server configurations. Kioxia offers the XD8 in two physical thicknesses, 9.5 mm and 15 mm, across all three capacities. The 9.5 mm variant targets maximum storage density; the 15 mm variant adds an integrated heatsink to the same drive body for improved thermal management where chassis clearance permits. ServeTheHome's review examined the 15 mm configuration. Both thicknesses use the standard EDSFF connector.

  ## Controller and NAND

  The XD8 uses a proprietary, unnamed Kioxia controller. The drive includes power loss protection and is available in self-encrypting configurations. It also supports many features required by version 2.5 of the OCP (Open Compute Project) Datacenter NVMe SSD Specification, a set of requirements that hyperscale cloud operators commonly mandate in procurement.

  The NAND flash is Kioxia's BiCS5 TLC (triple-level cell) technology built at 112 layers. ServeTheHome noted that BiCS5 is an older design, first introduced more than six years before the review, but that it remains capable of saturating a PCIe Gen5 interface. Its density allows Kioxia to fit up to 7.68TB of usable capacity, derived from 8TB raw, into the compact E1.S enclosure.

  ## Industry significance

  Kioxia targets the XD8 at the hyperscaler segment, where high-volume customers deploy E1.S drives specifically to preserve server space for CPUs and other accelerator hardware. The read-focused performance profile, with write endurance set at 1 DWPD rather than higher ratings common in write-intensive enterprise drives, reflects that positioning toward workloads where data is read far more frequently than it is written.

  The XD8 is Kioxia's third generation of XD series drives in the E1.S form factor and represents the company's current principal lineup for the segment.
body_zh: |
  Kioxia正式推出XD8，這是該公司第三代E1.S規格資料中心固態硬碟，透過PCIe Gen5 x4介面提供12.5 GB/s的循序讀取吞吐量，容量涵蓋1.92TB、3.84TB與7.68TB三種規格。Kioxia將這款產品定位於超大規模資料中心業者，這些客戶建構以讀取為主的伺服器配置時，需要為處理器與加速器硬體保留最大限度的空間。

  ## 效能規格

  根據ServeTheHome的評測，三種容量版本均能持續維持12.5 GB/s的循序讀取速度，達到PCIe Gen5 x4介面的額定最大值。這些硬碟採用NVMe 2.0（Non-Volatile Memory Express）協定。效能與功耗會隨容量規格有所差異：

  - **1.92TB**：循序寫入3.1 GB/s、隨機讀取IOPS（每秒輸入/輸出作業次數）170萬、隨機寫入IOPS 10萬、主動功耗17瓦
  - **3.84TB**：循序寫入5.8 GB/s、隨機讀取IOPS 230萬、隨機寫入IOPS 20萬、主動功耗20瓦
  - **7.68TB**：循序寫入5.8 GB/s、隨機讀取IOPS 230萬、隨機寫入IOPS 25萬、主動功耗21瓦

  所有容量版本的閒置功耗均為5瓦。整個產品線的寫入耐久度額定為1 DWPD（每日整碟寫入次數），意即在額定使用壽命內，硬碟整體容量每天可被完整覆寫一次。該評測指出，3.84TB與7.68TB版本的寫入效能比1.92TB版本高出約53%。

  ## 外形規格

  E1.S是EDSFF（企業與資料中心SSD外形規格）標準中體積最小的變體，這項規格專為密集、低矮型伺服器配置而開發。Kioxia在三種容量版本中均提供9.5公釐與15公釐兩種實體厚度選擇。9.5公釐版本以最大儲存密度為目標；15公釐版本則在相同碟體上加入整合式散熱片，在機箱空間允許的情況下提供更佳的散熱管理。ServeTheHome的評測所檢視的是15公釐版本。兩種厚度均採用標準EDSFF連接器。

  ## 控制器與NAND

  XD8採用Kioxia自行研發、未對外公開名稱的專屬控制器。這款硬碟具備電源中斷保護功能，並提供自我加密版本供選用。此外，它也支援OCP（開放運算計畫）資料中心NVMe SSD規格2.5版的多項要求——這是超大規模雲端業者在採購時普遍要求符合的一套規範。

  NAND快閃記憶體採用Kioxia的BiCS5 TLC（三層式儲存單元）技術，以112層堆疊製程製造。ServeTheHome指出，BiCS5屬於較舊的設計，在該評測發布前已問世逾六年，但仍具備讓PCIe Gen5介面跑滿的能力。其高密度特性使Kioxia得以在小巧的E1.S外殼中，將8TB原始容量轉換為最高7.68TB的可用空間。

  ## 產業意義

  Kioxia將XD8的目標市場鎖定於超大規模業者族群——這些大量採購的客戶部署E1.S硬碟，正是為了在伺服器內保留更多空間給CPU及其他加速器硬體。這款產品以讀取效能為導向，寫入耐久度設定為1 DWPD，而非寫入密集型企業硬碟常見的更高額定值，充分反映出其針對「讀取頻率遠高於寫入頻率」工作負載的市場定位。

  XD8是Kioxia第三代E1.S規格XD系列產品，代表該公司目前在這個市場區隔中的主力陣容。
date: "2026-12-05"
source_published: "2026-12-03T21:35:58.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: []
trust:
  score: 4
  reasoning: "Single source: Kioxia XD8 E1.S 1.92TB SSD Review (trust 4/5)."
sources:
  - url: "https://www.servethehome.com/kioxia-xd8-e1-s-1-92tb-ssd-review/"
    title: "Kioxia XD8 E1.S 1.92TB SSD Review"
    trust: 4
    type: primary
    published_at: "2026-12-03T21:35:58.000Z"
---
