---
title_en: "UIC Researchers Demonstrate Wick-Free Aluminum Nitride Vapor Chamber for AI Chip Cooling"
title_zh: "UIC展示無毛細芯氮化鋁均熱板　突破AI晶片散熱瓶頸"
summary_en: "Researchers at the University of Illinois Chicago have assembled and demonstrated a prototype wick-free vapor chamber using aluminum nitride ceramic walls, eliminating the porous wick that limits conventional heat spreaders. The design handles chip hotspot heat fluxes above 150 W/cm², insulates electrically, and expands at a rate far closer to silicon than copper, addressing key failure modes in AI accelerator packaging."
summary_zh: "伊利諾大學芝加哥分校（UIC）研究人員成功組裝並展示一款以氮化鋁陶瓷壁構成的無毛細芯均熱板原型，完全去除傳統散熱片所需的多孔毛細芯結構。該設計可承受超過每平方公分150瓦的晶片熱點熱通量，兼具電氣絕緣特性與更接近矽的熱膨脹係數，針對AI加速器封裝的多重失效模式提供解方。"
body_en: |
  Researchers at the University of Illinois Chicago (UIC) have assembled and demonstrated a prototype wick-free vapor chamber with aluminum nitride (AlN) ceramic walls, a design that removes the porous wick found in conventional chip heat spreaders and replaces copper with a material that insulates electrically and contracts and expands at a rate closer to silicon, according to a report published by Electronics Cooling. The work is aimed at AI accelerators and other high-power chips where heat fluxes at localized hotspots can exceed 1 kilowatt per square centimeter (kW/cm²).

  The research was carried out by Sreya Sarkar and Arani Mukhopadhyay, whose doctoral work at UIC focused on the thermal design and fabrication of wick-free vapor chambers and related cooling technologies.

  ## Why conventional vapor chambers fall short at high heat flux

  A vapor chamber (VC) is a hermetically sealed, passive device that spreads heat by cycling a working fluid — typically water — through evaporation and condensation. Liquid evaporates over a chip hotspot, vapor carries the latent heat (energy stored in the phase change, which greatly exceeds the heat carried by temperature rise alone) across a sealed cavity, and condensate returns to the evaporator through a porous wick. This lateral spreading can outperform solid copper substantially, but the wick introduces compounding constraints.

  Finer wick pores increase the capillary pressure that drives liquid return, but reduce the permeability — the ease with which liquid flows through the material. Debris can clog the wick over time. At high heat fluxes the evaporator can dry out when evaporation outpaces capillary return, a failure mode called dryout. Making the chamber thinner — necessary to fit within chip module height limits — worsens all of these effects by reducing the cross-sectional area available for liquid return and increasing the pressure drop across a shallower vapor space. Freeze-thaw cycling adds a further reliability risk.

  ## Wettability patterns replace the wick

  The UIC team removed the wick entirely. In its place, the inner surfaces of both the evaporator wall (the side facing the chip) and the condenser wall (the opposing, cooler side) are patterned with contrasting wettability: diverging wedge-shaped tracks that attract liquid are laid on a background that repels it. On the condenser, condensate forms as droplets on the liquid-repelling zones, collects in wettable round wells, and migrates along the wettable tracks back toward the evaporator side. Matching wettable tracks on the evaporator then carry the condensate spontaneously back to the hotspot, sustaining the thermodynamic cycle. No wick is needed to generate or sustain the capillary return flow, and the absence of the wick removes the associated pressure-drop, clogging, and dryout constraints while enabling thinner chambers.

  ## Performance figures established in copper

  Before moving to ceramic walls, the UIC group demonstrated the wick-free concept using surface-functionalized copper chambers. Those devices sustained heat fluxes above 150 W/cm² — watts of heat per square centimeter of chip surface — while holding a cross-plane thermal resistance of 0.2 K/W, a figure the Electronics Cooling article states is roughly 80% below that of conventional wick-lined chambers. The lateral heat-spreading performance translates to an effective thermal conductivity of approximately 2,500 W/mK, compared with about 400 W/mK for solid copper. In further testing, copper wick-free chambers spread heat from power transistors (MOSFETs, a common switching component in power modules) dissipating 400 W/cm² locally using only a finned heat sink with forced-air cooling — a heat load the article describes as ordinarily requiring liquid cooling.

  ## Why aluminum nitride outperforms copper in chip packages

  Copper's high thermal conductivity makes it the default VC wall material, but it carries two liabilities specific to chip packaging. It conducts electricity, creating isolation problems in power modules where the heat spreader may contact live circuitry. And its coefficient of thermal expansion (CTE) — the rate at which a material grows and shrinks with temperature, expressed in parts per million per degree Celsius (ppm/K) — is 16.6 ppm/K, approximately six times higher than silicon's 2.6 ppm/K. That mismatch puts cyclic mechanical stress on the thermal interface material (TIM), the compound that fills the gap between die and heat spreader, pumping it out of the joint over time and causing warpage and delamination during repeated power-on and power-off cycles.

  AlN, a non-oxide ceramic, addresses both problems. Sintered commercial-grade AlN carries a thermal conductivity of approximately 180 W/mK — lower than copper's 390 W/mK but higher than silicon's roughly 150 W/mK — and a CTE of 4.5 ppm/K, substantially closer to silicon than copper. It is also an electrical insulator, allowing it to provide isolation within a stacked power module. The UIC work applied AlN as the evaporator and condenser wall material in a wick-free chamber, using the same surface-patterning approach developed for the copper prototypes. Silicon carbide (SiC) is cited as a second non-oxide ceramic candidate suitable for the same design approach.

  | Material | Thermal conductivity (W/mK) | CTE (ppm/K) | Electrical behavior |
  |---|---|---|---|
  | Silicon | ~150 | 2.6 | Semiconductor |
  | Copper | ~390 | 16.6 | Conductor |
  | AlN (sintered, commercial) | ~180 | 4.5 | Insulator |

  ## Significance and remaining steps

  The combination of properties the design offers — handling localized heat fluxes that otherwise require liquid cooling, fitting within thinner module height envelopes than wicked chambers, providing electrical isolation, and tracking silicon's thermal expansion closely enough to reduce TIM degradation — positions it as a candidate for the heat-spreading layer in densely packaged AI accelerator modules, where all four factors are simultaneously constrained.

  The Electronics Cooling article identifies the AlN prototype as a proof-of-concept demonstration and states that further development is required before the design can be integrated into a commercial package, without detailing specific remaining engineering milestones. Demonstrating the assembled prototype is the most recent step reported.
body_zh: |
  伊利諾大學芝加哥分校（University of Illinois Chicago，UIC）研究人員成功組裝並展示一款以氮化鋁（AlN）陶瓷壁構成的無毛細芯均熱板原型。這項設計去除了傳統晶片散熱片中的多孔毛細芯，以更接近矽的熱膨脹係數材料取代銅，並同時提供電氣絕緣性。根據《Electronics Cooling》發布的報告，整項研究以AI加速器及其他高功率晶片為應用目標，此類晶片局部熱點的熱通量可超過每平方公分1千瓦（kW/cm²）。

  這項研究由Sreya Sarkar與Arani Mukhopadhyay主導，兩人的UIC博士研究聚焦於無毛細芯均熱板的熱設計與製造，以及相關冷卻技術。

  ## 傳統均熱板在高熱通量下的局限

  均熱板（Vapor Chamber，VC）是一種密封的被動式散熱元件，透過工作流體——通常為水——的蒸發與冷凝循環來橫向擴散熱量。液態工作流體在晶片熱點上方蒸發，蒸氣攜帶潛熱（儲存於相變過程中的能量，其大小遠超溫升本身所攜帶的熱量）穿越密封腔體，冷凝液再透過多孔毛細芯回流至蒸發端。這種橫向擴熱效果可大幅優於實心銅塊，但毛細芯本身卻帶來一連串限制。

  毛細芯孔徑越細，驅動液體回流的毛細壓力越大，但滲透性——液體穿越材料的流動容易程度——也隨之降低。長期使用後，毛細芯可能因雜質堵塞而失效。在高熱通量下，若蒸發速率超過毛細回流速率，蒸發端便會發生「乾涸」（dryout）故障。此外，為符合晶片模組高度限制而將腔體減薄，只會令上述所有問題進一步惡化——液體回流的截面積縮減，淺薄蒸氣空間的壓降也隨之攀升。冷凍與解凍的循環更帶來額外的可靠性風險。

  ## 以親疏水圖案取代毛細芯

  UIC研究團隊完全捨棄毛細芯，改以對比親疏水性的表面圖案取而代之。在蒸發壁（面向晶片的一側）與冷凝壁（對面較冷的一側）的內表面上，分別刻製以疏水背景為底、搭配發散楔形親水軌道的圖案。在冷凝側，冷凝液在疏水區域以液滴形式凝結，匯聚於親水圓形凹槽，再沿親水軌道自動向蒸發側遷移；蒸發側相對應的親水軌道則將冷凝液自發地引回熱點，維持熱力學循環。整個過程無需毛細芯即可產生並維持毛細回流，消除了毛細芯帶來的壓降、堵塞與乾涸等限制，同時也允許腔體做得更薄。

  ## 銅材原型的性能數據

  在轉向陶瓷壁之前，UIC團隊先以表面功能化銅腔體驗證了無毛細芯概念。這些裝置能持續承受超過每平方公分150瓦（W/cm²）的熱通量，同時將跨截面熱阻維持在0.2 K/W——《Electronics Cooling》文章指出，此數值比傳統帶毛細芯均熱板低約80%。橫向擴熱性能換算為等效熱導率約為2,500 W/mK，相較之下，實心銅的熱導率約為400 W/mK。在進一步測試中，銅材無毛細芯均熱板成功分散功率電晶體（MOSFET，電源模組中常見的開關元件）局部每平方公分400瓦的散熱負荷，僅搭配鰭片散熱器加強制風冷即可應對——而文章指出，這一熱負荷在一般情況下需要液冷才能處理。

  ## 氮化鋁在晶片封裝中優於銅的原因

  銅的高熱導率使其成為均熱板腔壁的預設材料，但在晶片封裝方面，銅有兩大先天缺陷。第一，銅為導電材料，在電源模組中散熱片可能接觸帶電電路，造成電氣隔離問題。第二，銅的熱膨脹係數（CTE）——材料隨溫度變化膨脹或收縮的比率，以每攝氏度百萬分之幾（ppm/K）表示——為16.6 ppm/K，約為矽（2.6 ppm/K）的六倍。這種不匹配在熱界面材料（TIM，填充晶粒與散熱片之間間隙的化合物）上產生週期性機械應力，隨著反覆開關機循環逐漸將TIM從接合面擠出，並在過程中引發翹曲與分層。

  氮化鋁（AlN）這種非氧化物陶瓷可同時解決上述兩個問題。商用燒結級AlN的熱導率約為180 W/mK——低於銅的390 W/mK，但高於矽的約150 W/mK——CTE則為4.5 ppm/K，遠比銅更接近矽。AlN同時也是電氣絕緣體，可在堆疊式電源模組內提供隔離。UIC的研究以AlN作為無毛細芯腔體的蒸發壁與冷凝壁材料，採用與銅材原型相同的表面圖案化方法。碳化矽（SiC）則被列為適用於同一設計方案的第二種非氧化物陶瓷候選材料。

  | 材料 | 熱導率（W/mK） | 熱膨脹係數（ppm/K） | 電氣特性 |
  |---|---|---|---|
  | 矽 | 約150 | 2.6 | 半導體 |
  | 銅 | 約390 | 16.6 | 導體 |
  | 氮化鋁（燒結商用級） | 約180 | 4.5 | 絕緣體 |

  ## 重要意義與後續步驟

  這項設計所結合的特性——能夠處理否則需仰賴液冷的局部熱通量、比帶毛細芯腔體更薄以符合模組高度限制、提供電氣絕緣、以及與矽足夠接近的熱膨脹追蹤特性以降低TIM劣化——使其成為密集封裝AI加速器模組中散熱層的潛力候選方案，因為這四項因素在此類應用中皆同時面臨嚴格限制。

  《Electronics Cooling》文章將AlN原型定位為概念驗證展示，並指出在設計可整合至商業封裝之前仍需進一步開發，但未詳述具體的剩餘工程里程碑。展示組裝完成的原型，是目前已報導的最新進展。
date: "2026-12-22"
source_published: "2026-12-21T12:00:50.000Z"
category: "cooling"
secondary_categories: ["compute"]
region: ["United States"]
vendor: []
trust:
  score: 3
  reasoning: "Single source: Wick-Free Ceramic Vapor Chambers: Enabling Thin Packages for High-Density AI Compute (trust 3/5)."
sources:
  - url: "https://www.electronics-cooling.com/2026/12/wick-free-ceramic-vapor-chambers-enabling-thin-packages-for-high-density-ai-compute-2/"
    title: "Wick-Free Ceramic Vapor Chambers: Enabling Thin Packages for High-Density AI Compute"
    trust: 3
    type: primary
    published_at: "2026-12-21T12:00:50.000Z"
---
