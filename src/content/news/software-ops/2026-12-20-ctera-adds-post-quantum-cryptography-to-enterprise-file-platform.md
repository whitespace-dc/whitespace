---
title_en: "CTERA adds post-quantum cryptography to enterprise file platform"
title_zh: "CTERA為企業檔案平台導入後量子密碼學防護"
summary_en: "CTERA has integrated post-quantum cryptography into its Intelligent Data Platform, using a hybrid key exchange model that combines elliptic-curve Diffie-Hellman with NIST-standardised ML-KEM to protect file data in transit against future decryption attacks."
summary_zh: "CTERA宣布在其智慧型資料平台中整合後量子密碼學，採用橢圓曲線Diffie-Hellman與NIST標準化ML-KEM混合金鑰交換模型，全面防禦傳輸中的檔案資料遭未來量子運算破解的威脅。"
body_en: |
  CTERA has added post-quantum cryptography support to its Intelligent Data Platform, updating CTERA Portal and CTERA Edge Filer to use a hybrid key exchange model for Transport Layer Security (TLS) connections that combines traditional elliptic-curve Diffie-Hellman with ML-KEM, the key encapsulation mechanism standardised by the US National Institute of Standards and Technology (NIST) in FIPS 203.

  The hybrid approach is designed so that if either algorithm is compromised, the other continues to protect the session. The new capability is available in both standard and FIPS mode, the federal security configuration required for US government system deployments.

  ## Why the company acted now

  CTERA said the update is a direct response to the "harvest now, decrypt later" threat model, in which adversaries capture encrypted traffic today intending to decrypt it once sufficiently powerful quantum computers become available. The company said this risk is especially acute for organisations holding data that must remain confidential for many years, including medical records, financial information, legal files, and intellectual property.

  The move follows a public call from the US National Security Agency (NSA) for owners, operators, and vendors of national security systems to accelerate their transition to post-quantum cryptography. The NSA specifically highlighted migrating TLS connections to post-quantum settings as one required step.

  CTERA also cited a broader deterioration in the encryption threat environment. The company said estimates of the quantum hardware required to break RSA-2048, one of the most widely used public-key encryption standards, have fallen, adding pressure on technology suppliers and their customers to prepare. It also noted that published software vulnerabilities have risen sharply this year, though it did not provide specific figures.

  ## Compliance deadlines shaping procurement

  From the start of next year, new products for US National Security Systems must support quantum-resistant algorithms, according to CTERA. The company said that requirement is expected to influence procurement decisions and product roadmaps across parts of the cybersecurity and infrastructure markets.

  CTERA said its cryptographic library's post-quantum algorithms have passed NIST's Cryptographic Algorithm Validation Program. The company's post-quantum-enabled module is also currently undergoing the NIST FIPS 140-3 validation process, the federal standard for cryptographic module certification.

  ## Software-defined approach to algorithm agility

  CTERA said its software-based implementation allows key exchange algorithms to be updated or replaced as cryptographic standards and threats evolve, without requiring hardware changes. The company positions this as a long-term operational advantage for enterprise and edge environments where file data moves between distributed locations.

  Aron Brand, Chief Technology Officer at CTERA, said in a statement: "CTERA protects file data in enterprises and in systems critical to national security, and that responsibility is why we have sharpened our focus on security across the company. We believe cyber storage is key to defending the data organisations can least afford to lose: the storage layer itself must be able to resist, detect and recover from attacks. Post-quantum protection is part of that commitment. A design file or medical record stolen today may need to stay unreadable for decades, so protection has to start now and be able to change as fast as the threats do."

  ## What it means for data platform vendors

  The update signals that the compliance deadline for US National Security Systems is beginning to drive product decisions beyond traditional government IT suppliers, reaching enterprise file and storage platform vendors. As the FIPS 140-3 validation process for CTERA's post-quantum module is already under way, customers in regulated industries can expect to monitor that certification milestone as a prerequisite for certain procurement and deployment decisions.

  Post-quantum cryptography support is available now in CTERA Portal and CTERA Edge Filer.
body_zh: |
  ## CTERA為企業檔案平台導入後量子密碼學防護

  CTERA宣布在旗下智慧型資料平台（Intelligent Data Platform）新增後量子密碼學支援，同步更新CTERA Portal與CTERA Edge Filer，在傳輸層安全（TLS）連線中導入混合金鑰交換機制，將傳統橢圓曲線Diffie-Hellman（ECDH）與ML-KEM相結合——後者是美國國家標準暨技術研究院（NIST）依據FIPS 203所標準化的金鑰封裝機制。

  這套混合設計的核心邏輯在於：即便其中一種演算法遭到破解，另一種仍能持續保護連線工作階段。新功能在標準模式與FIPS模式下均可使用，後者是美國聯邦政府系統部署所要求的安全組態。

  ## 為何選擇現在行動

  CTERA表示，此次更新是針對「先收割、後解密」（harvest now, decrypt later）威脅模型的直接回應——攻擊者如今大量截取加密流量，計劃等到足夠強大的量子電腦問世後再行解密。該公司指出，對於必須長期保密的資料而言，這項風險尤為迫切，涵蓋病歷、財務資訊、法律文件及智慧財產等。

  此舉也呼應了美國國家安全局（NSA）的公開呼籲：NSA已要求國家安全系統的擁有者、操作者及相關廠商加速向後量子密碼學過渡，並明確指出將TLS連線遷移至後量子設定是必要步驟之一。

  CTERA同時援引了更廣泛的加密威脅環境惡化趨勢。公司表示，外界對於破解RSA-2048——目前最廣泛使用的公開金鑰加密標準之一——所需量子硬體的算力估計已持續下修，令技術供應商及其客戶的備戰壓力與日俱增。CTERA亦指出，今年公開揭露的軟體漏洞數量大幅攀升，但未提供具體數字。

  ## 法規期限影響採購決策

  據CTERA表示，自明年起，供應美國國家安全系統的新產品必須支援抗量子演算法。公司認為，這項要求預計將對資安與基礎架構市場的採購決策及產品藍圖產生廣泛影響。

  CTERA表示，其密碼學函式庫中的後量子演算法已通過NIST密碼演算法驗證計畫（Cryptographic Algorithm Validation Program）。此外，該公司具備後量子功能的模組目前正在進行NIST FIPS 140-3驗證程序，此為聯邦政府對密碼學模組認證所採用的標準。

  ## 軟體定義架構實現演算法靈活切換

  CTERA表示，其以軟體為基礎的實作方式，使金鑰交換演算法得以隨密碼學標準演進或威脅變化而更新或替換，無需變動硬體。公司將此定位為企業與邊緣環境的長期營運優勢——在這些環境中，檔案資料頻繁在分散各地的節點之間傳輸。

  CTERA技術長Aron Brand於聲明中表示：「CTERA守護的是企業及攸關國家安全的關鍵系統中的檔案資料，正是這份責任促使我們在全公司層面強化對資安的重視。我們相信，網路儲存是捍衛組織最不能承受損失之資料的關鍵所在——儲存層本身必須能夠抵禦、偵測並從攻擊中復原。後量子防護正是這份承諾的一環。今日遭竊的一份設計檔案或病歷，可能需要數十年保持無法讀取的狀態，因此防護必須從現在開始，並能隨威脅的演變而即時調整。」

  ## 對資料平台廠商的啟示

  此次更新釋出一個明確訊號：美國國家安全系統的法規合規期限，正開始驅動傳統政府IT供應商以外的業者調整產品決策，企業檔案與儲存平台廠商亦已被納入其中。由於CTERA後量子模組的FIPS 140-3驗證程序已在進行中，受監管產業的客戶可預期將這項認證里程碑列為特定採購與部署決策的前提條件，並持續追蹤進度。

  後量子密碼學支援現已於CTERA Portal及CTERA Edge Filer中正式上線。
date: "2026-12-20"
source_published: "2026-12-18T19:44:37.000Z"
category: "software-ops"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead CTERA adds post-quantum cryptography to data platform (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenter.news/story/ctera-adds-post-quantum-cryptography-to-data-platform"
    title: "CTERA adds post-quantum cryptography to data platform"
    trust: 3
    type: primary
    published_at: "2026-12-18T19:44:37.000Z"
  - url: "https://datacenternews.asia/story/ctera-adds-post-quantum-cryptography-to-data-platform"
    title: "CTERA adds post-quantum cryptography to data platform"
    trust: 3
    type: corroborating
    published_at: "2026-12-18T19:44:37.000Z"
---
