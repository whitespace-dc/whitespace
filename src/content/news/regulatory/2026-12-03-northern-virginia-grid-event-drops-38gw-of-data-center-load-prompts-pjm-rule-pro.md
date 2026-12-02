---
title_en: "Northern Virginia grid event drops 3.8GW of data center load, prompts PJM rule proposal"
title_zh: "北維吉尼亞電網事故釀3.8GW資料中心斷線，PJM擬立故障穿越新規"
summary_en: "A July 22, 2026 disturbance on the Northern Virginia electricity network triggered the simultaneous disconnection of approximately 3.8 gigawatts of data center demand, taking roughly ten minutes to stabilize and affecting the grid from Washington, D.C. to Chicago. US grid operator PJM has since proposed new fault ride-through requirements that would obligate data centers to remain connected through defined disturbances rather than switching to battery backup."
summary_zh: "2026年7月22日，北維吉尼亞電力網路遭遇電網擾動，導致約3.8GW的資料中心電力需求瞬間同時斷線，電網花費約十分鐘才恢復穩定，影響範圍從華盛頓特區延伸至芝加哥。美國電網調度業者PJM隨後提出故障穿越新規，要求資料中心在特定電網擾動發生時必須維持連線，不得立即切換至電池備援電源。"
body_en: |
  A grid disturbance in Northern Virginia on July 22, 2026 caused approximately 3.8 gigawatts of data center electrical demand to disconnect simultaneously, turning what would normally be a millisecond-scale local correction into a ten-minute grid stabilization event whose effects extended from Washington, D.C. to Chicago, according to reporting by DataCenterNews. In response, US grid operator PJM has proposed new requirements that would change how data centers must behave during grid disturbances — a shift that would impose obligations on both new and existing facilities.

  The 3.8 GW figure represents a substantial block of demand. For context, the sources describe it as sufficient to unbalance the entire PJM grid: when that volume of load dropped simultaneously, generation exceeded demand across the network, forcing system operators to disconnect power stations. When those same data centers reconnected minutes later, the grid faced the opposite problem — a generation shortfall.

  ## Why the data centers disconnected

  The incident did not result from equipment failures or operator error. The data centers responded exactly as their protective systems were designed to respond. The standard approach in data center engineering is to shield sensitive computing equipment from grid disturbances by switching to uninterruptible power supply, or UPS, battery systems the moment a voltage or frequency anomaly is detected. From the perspective of any individual facility, that response is correct: IT equipment receives clean, uninterrupted power and services continue.

  The problem, as the sources describe it, is one of scale. When a small number of data centers account for a small fraction of grid demand, their simultaneous UPS transfers are inconsequential to network stability. Northern Virginia, one of the world's most densely concentrated data center markets, has changed that calculus. The collective behavior of many facilities acting on identical protective logic at the identical moment produced a coordinated, instantaneous demand withdrawal large enough to destabilize the broader grid.

  ## What PJM is proposing

  PJM's proposed response centers on fault ride-through requirements. Fault ride-through, a concept long applied to large electricity generators, means that a connected asset must remain on the grid through disturbances that fall within defined voltage and frequency limits, rather than immediately isolating. Applied to data centers, the requirement would mean facilities stay connected and absorb the brief disturbance instead of transferring to battery — allowing the network's own automatic recovery systems to correct the imbalance without simultaneously losing gigawatts of demand.

  The sources note that large generators have operated under similar obligations for years, and that PJM is extending the same principle to its largest electricity consumers.

  ## The whole-facility challenge

  Meeting fault ride-through requirements is not simply a matter of reconfiguring UPS systems. The sources describe the challenge as spanning the entire facility. Cooling systems, pumps, and other mechanical infrastructure are as integral to data center operation as the servers themselves. Depending on the facility's design, local climate, and the specific grid requirements imposed, those mechanical systems may also need to withstand and recover from disturbances within defined parameters. A fault ride-through strategy that protects IT load but allows cooling to fail would not satisfy the underlying requirement.

  This means fault ride-through must be treated as a facility-wide engineering problem, not a specification for individual pieces of equipment.

  ## Retrofitting existing facilities

  One of the more consequential aspects of PJM's proposals, according to the sources, is the stated intention to extend the requirements to data centers that are already operational, not only those built after any new rules take effect. The engineering path varies considerably by facility. Some operators may be able to comply through software updates to existing systems. Others will face substantial physical engineering work, operational disruption, and capital cost.

  ## A wider regulatory trend

  PJM is not acting in isolation. The sources describe fault ride-through requirements developing across North America and Europe. Ireland is cited as one of the earliest movers, a consequence of the high concentration of large data center facilities in the Dublin area. The Northern Virginia incident and PJM's subsequent proposal represent a prominent North American instance of a regulatory pattern that industry planners can expect to encounter in multiple jurisdictions.

  ## Industry response

  GreenScale, an engineering firm, cited the evolving requirements as the reason it open-sourced its system design specifications, which the company says cover variable AI power demands, fault ride-through, demand response, changing customer load profiles, and evolving grid connection policies. The intent, as the sources describe it, is to allow data center designers, computing equipment manufacturers, and grid operators to share technical knowledge rather than develop compliance approaches independently.

  For data center developers and operators, the Northern Virginia event and PJM's subsequent rulemaking signal that grid interconnection obligations are moving from power quantity — how many megawatts a facility can consume — to grid behavior: how a facility must respond when the network it connects to is under stress. PJM has not yet finalized its proposed requirements, leaving the specific voltage, frequency, and duration thresholds for fault ride-through to be determined through the regulatory process.
body_zh: |
  2026年7月22日，北維吉尼亞電力網路發生電網擾動事故，造成約3.8吉瓦（GW）的資料中心電力需求同時斷線，原本只需毫秒級自動修正的局部事件，演變為長達約十分鐘的電網穩定化作業，影響範圍從華盛頓特區一路延伸至芝加哥，DataCenterNews對此有詳細報導。為此，美國電網調度業者PJM提出新規，要求資料中心在電網擾動發生時改變因應方式——此一轉變將對新建與現有設施同時課以義務。

  3.8GW的數字代表相當可觀的負載規模。相關資料指出，這足以令整個PJM電網失衡：當如此龐大的負載同時斷線，全網發電量瞬間超過需求，系統操作員不得不切斷多座電廠。數分鐘後，同一批資料中心重新連線，電網又面臨截然相反的困境——發電量短缺。

  ## 資料中心為何斷線

  此次事故並非設備故障或操作人員失誤所致。資料中心的反應完全符合其保護系統的設計邏輯。資料中心工程的標準做法，是在偵測到電壓或頻率異常的瞬間，立即將敏感運算設備切換至不斷電系統（UPS）的電池供電，以隔離電網擾動的影響。就個別設施而言，這樣的反應完全正確：IT設備獲得穩定、不間斷的電力，服務持續運作。

  問題的根源在於規模，相關資料如此描述。當少數資料中心僅占電網需求的極小比例時，它們同時切換至UPS對電網穩定性的影響微乎其微。然而，北維吉尼亞是全球資料中心密度最高的市場之一，這一現實徹底改變了計算方式。眾多設施在同一時刻依循相同的保護邏輯作出反應，產生了一次協調一致、瞬間發生的大規模需求撤離，其規模足以動搖整個電網的穩定。

  ## PJM的提案內容

  PJM的因應方案核心為故障穿越要求。故障穿越是長期適用於大型發電機組的概念，意指連接至電網的資產在擾動強度落於特定電壓與頻率限制範圍內時，必須維持與電網的連線，而非立即隔離。若將此要求套用至資料中心，意味著設施在遭遇短暫擾動時必須保持連線並承受擾動，讓電網本身的自動恢復系統得以在不同時失去數GW需求的情況下修正失衡。

  相關資料指出，大型發電機多年來已依此類義務運作，PJM此次是將相同原則延伸至規模最大的電力消費者。

  ## 全設施層面的挑戰

  符合故障穿越要求，並非只是重新設定UPS系統的配置那麼簡單。相關資料形容這項挑戰橫跨整座設施。冷卻系統、泵浦及其他機械基礎設施，對資料中心運作的重要性與伺服器本身不相上下。依設施設計、當地氣候及所需符合的具體電網規定不同，這些機械系統可能同樣需要在規定參數內承受擾動並恢復正常。若故障穿越策略能保護IT負載，卻允許冷卻系統停擺，將無法滿足根本要求。

  這意味著故障穿越必須被視為全設施的工程問題，而非針對個別設備的技術規格。

  ## 現有設施的改造挑戰

  PJM提案中影響較為深遠的面向之一，在於其明確表示打算將新規延伸至已在運營中的資料中心，而不僅限於新規生效後才建設的設施。各設施的工程路徑差異顯著。部分業者或許能透過更新現有系統的軟體達到合規；其他業者則將面臨大規模的實體工程改造、營運中斷，以及相當可觀的資本支出。

  ## 更廣泛的監管趨勢

  PJM並非單獨行動。相關資料指出，故障穿越要求正在北美與歐洲各地發展成形。愛爾蘭被列為最早採取行動的地區之一，原因正是都柏林地區大型資料中心設施高度集中。北維吉尼亞事故及PJM隨後的提案，代表這一監管趨勢在北美的一個重要案例，業界規劃人員可預期將在多個司法管轄區遭遇類似規定。

  ## 業界回應

  工程顧問公司GreenScale以持續演進的法規要求為由，將其系統設計規格開放為開源資料。該公司表示，這些規格涵蓋AI可變電力需求、故障穿越、需求回應、客戶負載特性變化，以及不斷演進的電網連線政策。相關資料指出，此舉的目的在於讓資料中心設計者、運算設備製造商與電網業者得以共享技術知識，而非各自獨立開發合規方案。

  對資料中心開發商與業者而言，北維吉尼亞事故及PJM的後續規則制定，預示著電網互連義務正從「電力數量」——即設施可消耗多少百萬瓦——轉向「電網行為」：當所連接的電網承受壓力時，設施必須如何因應。PJM尚未最終確定其提案規定，故障穿越的具體電壓、頻率與持續時間門檻，仍有待監管程序決定。
date: "2026-12-03"
source_published: "2026-12-02T08:45:00.000Z"
category: "regulatory"
secondary_categories: ["power"]
region: ["United States"]
vendor: []
trust:
  score: 3
  reasoning: "Synthesized from 2 sources; lead What happens when data centres stop drawing power? (trust 3/5) plus 1 corroborating."
sources:
  - url: "https://datacenter.news/story/what-happens-when-data-centres-stop-drawing-power"
    title: "What happens when data centres stop drawing power?"
    trust: 3
    type: primary
    published_at: "2026-12-02T08:45:00.000Z"
  - url: "https://datacenternews.asia/story/what-happens-when-data-centres-stop-drawing-power"
    title: "What happens when data centres stop drawing power?"
    trust: 3
    type: corroborating
    published_at: "2026-12-02T08:45:00.000Z"
---
