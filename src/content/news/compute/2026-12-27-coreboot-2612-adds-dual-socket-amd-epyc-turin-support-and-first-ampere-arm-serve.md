---
title_en: "Coreboot 26.12 adds dual-socket AMD EPYC Turin support and first Ampere Arm server coverage"
title_zh: "Coreboot 26.12 支援雙路 AMD EPYC Turin 並首度納入 Ampere Arm 伺服器"
summary_en: "The open-source coreboot firmware project has released version 26.12, adding support for two-processor AMD EPYC 9005 (Turin) servers and introducing its first compatibility with Ampere Altra and Altra Max Arm-architecture server processors."
summary_zh: "開源韌體專案 coreboot 發布 26.12 版，新增雙處理器 AMD EPYC 9005（Turin）伺服器支援，同時首度相容 Ampere Altra 與 Altra Max Arm 架構伺服器處理器。"
body_en: |
  The open-source coreboot firmware project has released version 26.12, extending its AMD EPYC 9005 series server support to dual-processor configurations and adding initial backing for Ampere's Altra and Altra Max Arm-based server chips for the first time.

  Coreboot is a firmware layer that replaces part of the traditional BIOS function: it initializes processors, memory, and peripheral devices at system boot, then hands off to software such as LinuxBoot, which in turn loads the operating system.

  ## From single- to dual-socket AMD Turin support

  The previous release, coreboot 26.09, introduced the first Turin-based motherboard support but used a fixed PCI resource allocation table, restricting it to single-processor servers. Version 26.12 resolves that constraint by querying AMD's open-source hardware initialization library, openSIL, separately for each processor slot's PCI resource information, the project said, enabling multi-processor server support.

  The release also adds proper NUMA (Non-Uniform Memory Access) handling. In multi-processor servers, each processor accesses locally attached memory faster than memory attached to a peer processor. Coreboot 26.12 passes the processor-to-memory mapping and the relative cost of accessing different memory regions to the operating system based on actual hardware configuration.

  ## Validated on AMD's Titanite reference board

  Three new Turin-generation motherboards gain support in this release: the ASRock Rack TURIND8UD, AMD's single-processor reference board Purico, and AMD's dual-processor reference board Titanite.

  The project published test results for the Titanite platform. Developers booted RHEL (Red Hat Enterprise Linux) 9.6 via LinuxBoot on a server equipped with two EPYC 9275F processors and 1.5 TiB of memory. All 96 logical processors operated normally. The operating system correctly identified two NUMA nodes, each comprising 24 cores and 48 threads, the project said.

  The team noted it has not yet tested the firmware across power interruptions or cold reboots.

  ## First Ampere Arm server support

  On the Arm side, coreboot 26.12 marks the project's first support for Ampere's Altra and Altra Max server processors. The ADLINK Alva is the first Ampere Altra motherboard added to the supported list. The release also introduces a driver for Ampere's firmware-version TPM (Trusted Platform Module), a hardware security component used to store cryptographic keys and validate boot integrity.

  The Ampere boot flow divides responsibilities: Ampere's TF-A (Trusted Firmware-A) handles memory timing calibration, then coreboot takes over for the remainder of the boot sequence. Building a bootable firmware image for Ampere platforms requires three components in addition to the coreboot source: Ampere's TF-A, a board-specific configuration, and a trusted signing key. The project noted that omitting any of those components allows the build to complete but produces an image that cannot boot.

  ## Industry significance

  The dual-socket Turin validation broadens coreboot's applicability to mainstream enterprise server configurations, where two-processor designs are common for workloads requiring more cores or memory capacity than a single socket provides. The Ampere addition brings coreboot's open-firmware approach to the Arm server market for the first time, though the signing-key dependency on Ampere-supplied materials means firmware images are not fully self-contained from open-source components alone.

  The project's stated next step for the Titanite platform is verifying firmware behavior across both graceful and ungraceful power cycles.
body_zh: |
  ## Coreboot 26.12 支援雙路 AMD EPYC Turin 並首度納入 Ampere Arm 伺服器

  開源韌體專案 coreboot 發布 26.12 版，將 AMD EPYC 9005 系列伺服器支援範圍擴展至雙處理器配置，並首度加入 Ampere Altra 與 Altra Max Arm 架構伺服器晶片的初步支援。

  coreboot 是一套韌體層，用以取代傳統 BIOS 的部分功能：它在系統開機時負責初始化處理器、記憶體與周邊裝置，隨後將控制權移交給 LinuxBoot 等軟體，再由其載入作業系統。

  ## 從單路到雙路：AMD Turin 支援全面升級

  上一版 coreboot 26.09 雖率先加入 Turin 世代主機板支援，但因採用固定的 PCI 資源分配表，僅限於單處理器伺服器使用。26.12 版解決了這項限制——專案團隊表示，新版改為分別針對每個處理器插槽，向 AMD 開源硬體初始化函式庫 openSIL 查詢各自的 PCI 資源資訊，從而實現多處理器伺服器支援。

  此版本亦新增了完整的 NUMA（非均勻記憶體存取）處理機制。在多處理器伺服器中，每顆處理器存取本地記憶體的速度，遠快於存取其他處理器所連接的記憶體。coreboot 26.12 會依據實際硬體配置，將處理器與記憶體的對應關係，以及存取不同記憶體區域的相對成本，一併傳遞給作業系統。

  ## 以 AMD Titanite 參考板進行驗證

  本次發布新增三款 Turin 世代主機板的支援：華擎機架伺服器（ASRock Rack）TURIND8UD、AMD 單路處理器參考板 Purico，以及 AMD 雙路處理器參考板 Titanite。

  專案團隊公布了 Titanite 平台的測試結果。開發人員在搭載兩顆 EPYC 9275F 處理器與 1.5 TiB 記憶體的伺服器上，透過 LinuxBoot 成功開機並進入 RHEL（Red Hat Enterprise Linux）9.6。全部 96 個邏輯處理器均運作正常。專案團隊表示，作業系統正確識別出兩個 NUMA 節點，每個節點各包含 24 核心與 48 執行緒。

  團隊也指出，目前尚未針對斷電或冷重開機等情境完成韌體測試。

  ## 首度支援 Ampere Arm 伺服器

  在 Arm 架構方面，coreboot 26.12 標誌著專案首度支援 Ampere 的 Altra 與 Altra Max 伺服器處理器。ADLINK Alva 成為首款納入支援清單的 Ampere Altra 主機板。此版本亦引入了 Ampere 韌體版本 TPM（信賴平台模組）的驅動程式——TPM 是一種硬體安全元件，用於儲存加密金鑰並驗證開機完整性。

  Ampere 的開機流程採分工設計：Ampere 的 TF-A（Trusted Firmware-A）負責記憶體時序校準，之後由 coreboot 接手完成其餘的開機程序。要為 Ampere 平台建置可開機的韌體映像檔，除 coreboot 原始碼外，還需要另外三項元件：Ampere 的 TF-A、針對特定主機板的組態設定，以及受信任的簽署金鑰。專案團隊提醒，若缺少其中任何一項元件，建置程序雖仍可完成，但所產生的映像檔將無法開機。

  ## 產業意義

  雙路 Turin 的驗證，使 coreboot 的適用範圍擴展至主流企業伺服器配置——在需要比單路更多核心數或記憶體容量的工作負載場景中，雙處理器設計相當普遍。而 Ampere 的加入，則首度將 coreboot 的開放韌體理念帶入 Arm 伺服器市場；不過，由於韌體映像檔的建置仍依賴 Ampere 提供的簽署金鑰，這意味著相關映像檔無法完全由開源元件自給自足。

  專案團隊表示，Titanite 平台的下一步工作，是驗證韌體在正常關機與非正常斷電兩種情境下的行為表現。
date: "2026-12-27"
source_published: "2026-12-26T10:12:43.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: ["AMD", "ASRock Rack"]
trust:
  score: 3
  reasoning: "Single source: 開源韌體coreboot 26.12支援AMD雙處理器伺服器，新增Ampere Arm處理器支援 (trust 3/5)."
sources:
  - url: "https://www.ithome.com.tw/news/181680"
    title: "開源韌體coreboot 26.12支援AMD雙處理器伺服器，新增Ampere Arm處理器支援"
    trust: 3
    type: primary
    published_at: "2026-12-26T10:12:43.000Z"
---
