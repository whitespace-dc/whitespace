---
title_en: "European Freezer Hacks Expose OT Security Gaps That Threaten Data Centers"
title_zh: "歐洲冷凍庫遭駭敲響警鐘：資料中心OT資安缺口亟待補強"
summary_en: "A wave of cyberattacks that disrupted supermarket refrigeration systems across Europe — spoiling food and reportedly causing fires — has prompted security experts to warn that data center cooling and power infrastructure is vulnerable to the same category of attack on operational technology systems."
summary_zh: "歐洲多國超市冷凍系統遭到網路攻擊，駭客遠端調高溫度設定，導致食品腐壞、據報甚至引發火災。資安專家警告，資料中心的冷卻與電力基礎設施同樣面臨相同類型的「營運技術（OT）」攻擊威脅，相關安全漏洞問題已不容忽視。"
body_en: |
  A wave of cyberattacks that disrupted refrigeration systems at supermarkets across Europe, in some cases reportedly triggering fires after hackers remotely raised temperature settings, has prompted security experts to warn that data center cooling and power infrastructure is exposed to the same category of threat.

  The attacks affected hundreds of freezer and refrigerator units across Europe, spoiling food at multiple sites. Similar incidents have reportedly hit blood banks in France and refrigeration systems at military bases in the United States, according to Data Center Knowledge. No clear motive has been established; some European governments believe state actors may be involved.

  ## Shared vendors, shared exposure

  The incidents are directly relevant to data center operators because some of the same equipment vendors serve both sectors. Danish industrial equipment supplier Danfoss, whose cooling equipment was reportedly targeted in the supermarket attacks, also supplies the data center industry. Danfoss did not respond to a request for comment.

  Nick Haan, EMEA field CTO at Claroty, a cybersecurity firm specializing in operational technology (OT) — the hardware and software systems that control physical equipment — said the attacks demonstrated the real-world consequences of insecure physical systems. "We've now seen attackers manipulate temperature settings remotely and cause significant damage to supermarket operations," Haan told Data Center Knowledge. "Think about what could happen if someone gained that same level of control over the cooling systems keeping thousands of servers running."

  Haan said Danfoss had indicated that affected systems were connected to unsecured networks and still running default passwords. He added that researchers at Claroty's Team82 unit had also found vulnerabilities within the devices themselves, including weaknesses that could allow attackers to bypass authentication entirely, meaning that correct configuration alone may not be sufficient protection.

  ## Exposure across data center infrastructure

  Claroty's research found that 41 percent of power distribution units (PDUs), which manage and distribute electrical power within a facility, and 32 percent of HVAC and cooling systems were either directly exposed to the public internet or one network connection away from exposure. Team82 has previously identified exploitable vulnerabilities in Vertiv uninterruptible power supply (UPS) network cards and Trane HVAC controllers, both of which are equipment types widely used in large-scale data center facilities.

  Haan recommended that operators audit which physical systems genuinely require internet connectivity and isolate those that do not. "I'd start with understanding which systems can be accessed remotely and working with the vendors and contractors responsible for maintaining them," he said. "Secure those connections, remove unnecessary internet exposure, and make sure critical equipment is properly segmented."

  ## AI lowers the barrier for OT attacks

  Antonio Ramos, executive director and founder of LEET Security, an Uptime Institute company, said OT systems have historically been harder to attack than conventional IT systems partly because their embedded protocols and firmware are less standardized and require specialist knowledge to exploit. That built-in protection is eroding as artificial intelligence makes it easier to analyze unfamiliar systems.

  "One of the elements that keep OT safer at this time is that you need to understand it. The protocols are not as standardized as IT," Ramos told Data Center Knowledge. "If you want to hack a system, an old system, you have to study what it does. You have to invest a lot of time. Cybercriminals are looking for money. If you don't see a clear revenue for doing that investment in the study of the protocol or the firmware, you don't do it. But nowadays you can delegate this action to AI."

  Whether the supermarket attacks involved AI tools has not been established. Security experts said the incidents appear to have exploited vulnerabilities that were already known but left unpatched, a pattern Ramos said applies equally to data center environments. "There are data centers running on legacy systems or systems that are out of maintenance by the vendor," he said.

  ## Third-party connections as a risk vector

  Suppliers and third-party service providers, including facilities management firms that remotely monitor critical power and cooling equipment, can introduce additional exposure. Ramos cited the breach of US retailer Target, carried out through a third-party HVAC company, as an example of how indirect connectivity creates risk.

  "Even when you are not exposing directly, you can have third parties connected that can act as an exposure mechanism," Ramos said. "There is an entire branch of cybersecurity called third-party risk management, which is focused around the fact that companies may be protecting their own systems with a very high level of protection but then using third parties that are connecting to their systems and are not as secure."

  ## The IT-OT security divide

  A structural gap in security responsibility persists inside many data center organizations. Ramos said chief information security officers (CISOs), the executives responsible for an organization's overall cyber defenses, frequently limit their scope to business IT systems and do not cover OT infrastructure, citing the technical differences between the two domains.

  "We have seen chief information security officers that oversee cyber for the business IT, but they don't want to touch on the OT side because this is a very different animal. Securing the OT is not like securing the IT," Ramos said.

  The expansion of AI workloads is driving closer physical integration of IT and facilities systems, partly through the adoption of liquid cooling technologies that bring thermal management equipment into the same space as servers. Even so, Ramos said unified OT-IT security functions remain the exception in the data center sector.

  Data centers are also facing growing geopolitical exposure, with some governments and security researchers increasingly characterizing the sector as strategic infrastructure that could be targeted in state-level conflicts. Ramos said he expects more data center operators to adopt integrated OT-IT cybersecurity functions, describing such a model as already standard practice in the energy industry.
body_zh: |
  歐洲各地超市的冷凍系統近期遭到網路攻擊，入侵者遠端調高溫度設定，造成多處食品腐壞，據報更在部分地點引發火災。事件發生後，資安專家警告，資料中心的冷卻與電力基礎設施同樣暴露在相同類型的威脅之下——針對「營運技術（OT）」系統的網路攻擊。

  這波攻擊波及歐洲各地數百台冷凍與冷藏設備，造成多個地點的食品大規模損壞。據《Data Center Knowledge》報導，類似事件亦發生在法國的血庫，以及美國軍事基地的冷凍設施。目前各方尚未確立明確的攻擊動機；部分歐洲政府認為，背後可能有國家級行為者介入。

  ## 共用供應商，共享暴露風險

  相關事件與資料中心業者直接相關，原因在於部分設備供應商同時服務兩個產業。丹麥工業設備製造商丹佛斯（Danfoss）據報其冷卻設備在超市攻擊事件中遭到鎖定，而該公司同時也供應資料中心產業。丹佛斯未回應媒體的置評請求。

  Claroty是一家專注於OT領域的資安公司——OT即「營運技術」，泛指控制實體設備的硬體與軟體系統。該公司EMEA區域首席技術長尼克．哈恩（Nick Haan）表示，這些攻擊事件充分說明了實體系統安全不足所帶來的現實後果。哈恩告訴《Data Center Knowledge》：「我們已親眼見到攻擊者遠端操控溫度設定，對超市營運造成嚴重損害。試想，若有人取得同等程度的控制權，能夠操控維持數千台伺服器正常運作的冷卻系統，後果將會如何？」

  哈恩表示，丹佛斯已坦承受影響的系統連接在未受保護的網路上，且仍沿用出廠預設密碼。他補充，Claroty旗下研究單位Team82也在相關裝置本身發現了漏洞，包括可讓攻擊者完全繞過身分驗證機制的弱點，這意味著單靠正確的系統設定，可能仍不足以提供充分防護。

  ## 資料中心基礎設施的全面暴露

  Claroty的研究發現，負責管理和分配設施內電力的「配電單元（PDU）」，有41%直接暴露於公共網際網路，或距離網路暴露僅一個網路連線之遙；而HVAC暖通空調與冷卻系統，則有32%面臨相同處境。Team82此前已在Vertiv不斷電系統（UPS）的網路卡，以及Trane的HVAC控制器中，發現可被利用的漏洞——這兩類設備均廣泛應用於大規模資料中心設施。

  哈恩建議業者稽核哪些實體系統確實需要連上網際網路，並隔離無此需求的設備。他說：「我會先從釐清哪些系統可被遠端存取做起，並與負責維護這些系統的供應商及承包商共同合作。確保這些遠端連線的安全性、移除不必要的網路暴露，並確保關鍵設備完成適當的網路分隔。」

  ## AI降低OT攻擊門檻

  Uptime Institute旗下公司LEET Security的創辦人暨執行董事安東尼奧．拉莫斯（Antonio Ramos）表示，OT系統在歷史上之所以比傳統IT系統更難被攻擊，部分原因在於其嵌入式協定與韌體的標準化程度較低，攻擊者需具備專業知識才能加以利用。然而，隨著人工智慧使分析陌生系統變得更加容易，這層天然的防護屏障正在逐漸消蝕。

  拉莫斯告訴《Data Center Knowledge》：「讓OT目前相對安全的因素之一，是你必須真正了解它。這些協定不像IT那樣標準化。如果你想駭入某個系統，一個舊系統，你必須研究它的運作方式，必須投入大量時間。網路罪犯追求的是金錢。如果你看不到研究這些協定或韌體的明確獲利空間，你就不會去做。但現在，你可以把這件事委託給AI來完成。」

  至於超市攻擊事件是否涉及AI工具，目前尚未確認。資安專家表示，這些事件似乎利用的是早已為人所知、但遲遲未修補的漏洞，拉莫斯指出，這種模式同樣適用於資料中心環境。他說：「確實有些資料中心仍在運行老舊系統，或是供應商已停止維護支援的系統。」

  ## 第三方連線作為風險入口

  供應商與第三方服務提供商——包括遠端監控關鍵電力與冷卻設備的設施管理公司——可能引入額外的暴露風險。拉莫斯以美國零售商Target遭駭事件為例：該起事件正是透過一家第三方HVAC公司的連線作為入侵跳板，說明了間接連線如何製造安全風險。

  拉莫斯說：「即便你本身並未直接對外暴露，與你相連的第三方也可能成為暴露管道。資安領域有一整個分支稱為『第三方風險管理』，專門針對以下現實：企業可能以極高的防護等級保護自身系統，卻同時使用安全性不及自身的第三方廠商，讓他們接入自己的系統。」

  ## IT與OT資安的結構性鴻溝

  在許多資料中心組織內部，資安責任歸屬的結構性落差依然存在。拉莫斯表示，許多企業的「資訊安全長（CISO）」——即負責整體網路防禦的高階主管——往往將職責範疇限縮在商業IT系統，而不願觸及OT基礎設施，理由是兩個領域在技術上差異甚大。

  拉莫斯說：「我們見過不少資訊安全長，他們監管企業IT的資安，但完全不想碰OT那一塊，因為那是截然不同的領域。保護OT的方法和保護IT截然不同。」

  AI工作負載的擴張，正推動IT與設施系統在實體層面上更緊密地整合，部分原因在於液態冷卻技術的採用，使散熱管理設備與伺服器共存於同一空間。儘管如此，拉莫斯表示，將OT與IT資安職能統一整合的做法，在資料中心產業中仍屬例外而非常態。

  資料中心也面臨日益升高的地緣政治風險——部分政府與資安研究人員正愈來愈將這個產業定性為具有戰略重要性的基礎設施，在國家級衝突中可能成為攻擊目標。拉莫斯表示，他預期將有更多資料中心業者採納OT-IT整合式資安架構，並指出這種模式在能源產業中早已是業界標準。
date: "2026-12-02"
source_published: "2026-11-30T21:40:17.000Z"
category: "software-ops"
secondary_categories: ["cooling", "power"]
region: []
vendor: ["Vertiv"]
trust:
  score: 3
  reasoning: "Single source: Freezer Hacks Should Be a Wake-Up Call for Data Centers (trust 3/5)."
sources:
  - url: "https://www.datacenterknowledge.com/cybersecurity/freezer-hacks-should-be-a-wake-up-call-for-data-centers"
    title: "Freezer Hacks Should Be a Wake-Up Call for Data Centers"
    trust: 3
    type: primary
    published_at: "2026-11-30T21:40:17.000Z"
---
