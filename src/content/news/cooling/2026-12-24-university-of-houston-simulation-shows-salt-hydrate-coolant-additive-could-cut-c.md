---
title_en: "University of Houston Simulation Shows Salt Hydrate Coolant Additive Could Cut Chiller Energy 29%"
title_zh: "休士頓大學模擬：鹽水合物冷卻添加劑可降低冷水機能耗29%"
summary_en: "Researchers at the University of Houston have published simulation results showing that adding sodium sulfate decahydrate to water-based data center coolant could reduce chiller power consumption by 28.9%, with a net PUE-1 improvement of 23.5% after accounting for higher pump loads."
summary_zh: "休士頓大學研究團隊發表模擬結果，顯示在資料中心水基冷卻液中加入十水硫酸鈉，可使冷水機電力消耗降低28.9%；扣除幫浦負載增加後，PUE-1淨改善幅度達23.5%。"
body_en: |
  Researchers at the University of Houston last week published simulation results showing that adding a thermochemical salt hydrate — a compound that absorbs and releases heat through a chemical reaction — to conventional water-based data center coolant could reduce chiller power consumption by 28.9%, according to a preprint paper released by the team.

  The finding centers on sodium sulfate decahydrate (Na₂SO₄·10H₂O) mixed into water-based coolant at a concentration of 10% by weight. Because the modified fluid can absorb more heat per unit of mass than plain water, the system can operate at a higher coolant supply temperature, reducing the electrical work the chiller — the refrigeration unit that cools the circulating fluid — must perform.

  ## How the simulation was structured

  The team modeled a data center using rear-door heat exchangers (RDHX), devices mounted on the back of server racks that transfer heat from server exhaust air into the coolant loop. With the enhanced fluid in place, the researchers raised the coolant supply temperature from 22°C to approximately 30°C. Because chillers consume less energy when cooling fluid to a higher setpoint, simulated chiller power demand fell 28.9% relative to a conventional water-cooled baseline.

  ## Three materials evaluated

  The researchers tested three thermochemical salt hydrates as potential additives: sodium sulfate decahydrate, magnesium sulfate heptahydrate, and potassium aluminum sulfate dodecahydrate, at varying concentrations. The 10% by weight sodium sulfate decahydrate formulation produced the best simulated efficiency results of the combinations examined.

  ## Net energy balance

  Adding thermochemical material to coolant increases its viscosity and raises pressure drop across piping, forcing circulation pumps to consume more electricity. The team incorporated that penalty into their modeling. The chiller savings were sufficient to outweigh the additional pump load, the researchers said, producing a net 23.5% reduction in PUE-1 — the ratio of total facility power to IT power, minus one, a standard metric for the overhead energy a data center consumes per unit of computing work. The team estimated those combined savings translate to approximately $4,892 per rack per year in electricity costs.

  ## Validation work still required

  The efficiency figures are derived from simulation, not physical testing. The research team identified two areas requiring further validation: the long-term stability of the modified coolant under repeated circulation cycles, and the potential for the additive to cause corrosion in pipes and cooling equipment. The study was also scoped specifically to RDHX-based cooling architectures; whether comparable efficiency gains apply to cold-plate liquid cooling or immersion cooling systems has not yet been examined.

  ## What the approach offers

  Most data center cooling efficiency research targets hardware improvements — heat exchanger design, cold-plate geometry, or system-level architecture. This work addresses the working fluid itself, seeking to increase how much thermal energy a given volume of coolant can carry. If validated in physical systems, the approach could in principle be layered onto existing cooling infrastructure rather than requiring hardware replacement. The researchers noted that the results remain at the preprint and simulation stage, with physical testing of fluid stability and material compatibility still ahead.
body_zh: |
  ## 休士頓大學模擬結果：鹽水合物冷卻添加劑可將冷水機能耗削減29%

  休士頓大學研究團隊上週發表模擬結果，指出在資料中心傳統水基冷卻液中加入一種熱化學鹽水合物——一種能透過化學反應吸收與釋放熱能的化合物——可使冷水機電力消耗降低28.9%。上述發現來自該團隊發布的預印本論文。扣除幫浦負載提升的損耗後，整體PUE-1可淨改善23.5%。

  這項研究的核心，是以重量比10%的十水硫酸鈉（Na₂SO₄·10H₂O）混入水基冷卻液。由於改良後的流體每單位質量可吸收更多熱能，系統得以在更高的冷卻液供水溫度下運作，從而降低冷水機——即負責冷卻循環流體的製冷設備——所需的電功。

  ## 模擬架構說明

  研究團隊以採用背板熱交換器（RDHX）的資料中心作為模擬對象。RDHX是安裝於伺服器機架背面的裝置，可將伺服器排出的熱空氣熱量傳遞至冷卻液迴路。在使用強化流體的情況下，研究人員將冷卻液供水溫度從22°C提升至約30°C。由於冷水機在將流體冷卻至較高設定點時所消耗的電力較少，與傳統水冷基準相比，模擬中的冷水機電力需求下降了28.9%。

  ## 三種材料的評估比較

  研究團隊測試了三種熱化學鹽水合物作為潛在添加劑，分別為十水硫酸鈉、七水硫酸鎂，以及十二水硫酸鋁鉀，並分別測試不同濃度配方。在所有測試組合中，重量比10%的十水硫酸鈉配方模擬效率表現最佳。

  ## 淨能耗平衡

  在冷卻液中加入熱化學材料會提高其黏度，並增加管路壓降，導致循環幫浦消耗更多電力。研究團隊已將此一損耗納入建模計算。研究人員表示，冷水機的節能效益足以抵銷額外的幫浦負載，最終實現PUE-1淨降低23.5%。PUE-1是設施總用電量與IT設備用電量之比值減去一，是衡量資料中心每單位運算工作所消耗額外能源的業界標準指標。研究團隊估計，上述綜合節能效益換算成電費，約每機架每年可節省4,892美元。

  ## 仍需實驗驗證

  上述效率數據均來自模擬，而非實體測試。研究團隊指出兩項尚待進一步驗證的領域：一是改良冷卻液在長期反覆循環下的穩定性，二是添加劑對管路及冷卻設備可能造成的腐蝕問題。此外，本研究的適用範圍僅限於採用RDHX冷卻架構的系統，至於冷板液冷或浸沒式冷卻系統是否能獲得相近的效率提升，目前尚未進行探討。

  ## 此方案的潛在價值

  目前大多數資料中心冷卻效率研究著眼於硬體改良，例如熱交換器設計、冷板幾何結構或系統層級架構。這項研究則直接針對工作流體本身，旨在提升每單位體積冷卻液所能承載的熱能。若能在實體系統中獲得驗證，此方案在理論上可疊加於現有冷卻基礎設施之上，無需更換硬體。研究人員也強調，目前研究結果仍停留在預印本與模擬階段，流體穩定性與材料相容性的實體測試工作尚待展開。
date: "2026-12-24"
source_published: "2026-12-23T05:12:17.000Z"
category: "cooling"
secondary_categories: []
region: []
vendor: []
trust:
  score: 4
  reasoning: "Single source: 休士頓大學研究新型液冷材料，有望降低資料中心冰水主機耗電近3成 (trust 4/5)."
sources:
  - url: "https://www.ithome.com.tw/news/181624"
    title: "休士頓大學研究新型液冷材料，有望降低資料中心冰水主機耗電近3成"
    trust: 4
    type: primary
    published_at: "2026-12-23T05:12:17.000Z"
---
