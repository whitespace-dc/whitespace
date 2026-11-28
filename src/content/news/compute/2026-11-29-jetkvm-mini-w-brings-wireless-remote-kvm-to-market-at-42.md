---
title_en: "JetKVM Mini W Brings Wireless Remote KVM to Market at $42"
title_zh: "JetKVM Mini W 無線遠端 KVM 上市，售價 42 美元"
summary_en: "JetKVM has released the Mini W, a wireless KVM device priced at $42 that fits in a 1.7-inch square footprint with an aluminum chassis, a built-in display, and a web-based pairing setup process. ServeTheHome tested the unit and found it capable for the price, with caveats around unlabeled ports and optional microSD storage."
summary_zh: "JetKVM 推出 Mini W 無線 KVM 裝置，售價 42 美元，配備鋁合金外殼與內建顯示器。科技評測媒體 ServeTheHome 實測後認為性價比可圈可點，但指出早期量產機身連接埠未標示，以及須選配 microSD 記憶卡才能掛載 ISO 映像檔等限制。"
body_en: |
  ## JetKVM Mini W: hardware and pricing

  JetKVM has released the Mini W, a wireless KVM — Keyboard, Video, Mouse — device that allows remote control of a computer over a network as though an operator were physically present at the keyboard and monitor. The unit lists at $42, according to ServeTheHome, which tested the device alongside the wired Mini variant.

  The body measures 1.7 inches by 1.7 inches by 0.9 inches and is constructed primarily from aluminum. ServeTheHome noted that the chassis does not feel cheap despite the low price, contrasting it with an expectation that small, inexpensive devices typically use plastic construction.

  The Mini W carries a built-in display that shows a setup PIN and the device's IP address. Navigation is handled by two physical side buttons; the screen is not touch-enabled. ServeTheHome identified the presence of the display as an advantage over competing devices such as the GL.iNet Comet GL-RM1, which does not include one.

  On one side of the unit sit two USB Type-C ports and one HDMI input port. On an early production sample provided by JetKVM, the ports were not labeled on the device itself, though the company's website carries labels. The left Type-C port connects to the managed system; the center Type-C port accepts power input. The HDMI port receives video from the managed system. The package includes two USB Type-A to Type-C cables and a short HDMI cable.

  ## Storage and cost tradeoffs

  The Mini W does not include internal storage for mounting ISO images — files used to install operating systems remotely. A TF card slot, which accepts a microSD card, provides that capability as an optional addition. ServeTheHome noted that adding a microSD card increases the unit's total cost by approximately 50%, and said JetKVM's decision to omit built-in storage is understandable given the base price. The publication described loading Ubuntu, Proxmox VE, and custom ISO images onto a card as a useful capability when the storage is added.

  ## Wireless setup process

  Because the Mini W has no wired Ethernet port, it cannot obtain a network address automatically via DHCP the way a wired device would. Setup instead requires pairing the unit through JetKVM's website using a smartphone, PC, or Mac on the same local network. That pairing step configures the Wi-Fi credentials and reveals the device's IP address. Once the IP address is known, the user navigates to it in a browser to complete configuration.

  The setup interface offers a choice between password-based and passwordless authentication. ServeTheHome described the overall process as straightforward once users understand that the pairing step must come first.

  ## Industry context

  At $42, the Mini W occupies the low end of the external KVM market. The combination of an aluminum enclosure, an onboard display, and wireless connectivity at that price point positions it as an option for operators who need portable, out-of-band server access — the ability to manage a machine remotely even when its operating system is unresponsive — without the cost of enterprise remote management hardware. The requirement for a microSD card to enable ISO mounting, and the absence of port labels on early units, represent the main limitations ServeTheHome identified in its testing.
body_zh: |
  ## JetKVM Mini W：硬體規格與售價

  JetKVM 推出新款 Mini W，這是一款無線 KVM——即鍵盤（Keyboard）、影像（Video）、滑鼠（Mouse）——裝置，可讓使用者透過網路遠端控制電腦，操作體驗如同親自坐在鍵盤與螢幕前。根據科技評測媒體 ServeTheHome 的報導，本機售價 42 美元；ServeTheHome 也同步評測了有線版本 Mini。

  機身尺寸為 1.7 英寸乘 1.7 英寸乘 0.9 英寸，主體材質以鋁合金為主。ServeTheHome 指出，儘管售價低廉，機殼質感並不廉價，與一般人對小型平價裝置慣用塑膠外殼的預期形成鮮明對比。

  Mini W 配備內建顯示器，可顯示設定 PIN 碼及裝置的 IP 位址。操作透過機身兩側的兩顆實體按鍵進行，螢幕本身不支援觸控。ServeTheHome 認為內建顯示器是一大優勢，相較於競品如 GL.iNet Comet GL-RM1 並未配備顯示器，Mini W 更為便利。

  機身一側設有兩個 USB Type-C 連接埠及一個 HDMI 輸入埠。在 JetKVM 提供的早期量產樣品上，機身並未在連接埠旁標示說明，但官方網站有提供相關標示。左側 Type-C 連接埠用於連接受管理的目標系統；中間的 Type-C 連接埠作為電源輸入；HDMI 埠則接收來自目標系統的影像訊號。包裝內附兩條 USB Type-A 轉 Type-C 傳輸線及一條短版 HDMI 線。

  ## 儲存空間與成本取捨

  Mini W 本身不內建儲存空間，因此無法直接掛載 ISO 映像檔——也就是用於遠端安裝作業系統的檔案。機身設有一個 TF 卡槽，可插入 microSD 記憶卡以支援此功能，但屬選配項目。ServeTheHome 指出，加入 microSD 記憶卡後整體費用將增加約五成，並表示考量到本機的基礎售價，JetKVM 決定省略內建儲存空間的做法情有可原。該媒體表示，加入儲存裝置後，可將 Ubuntu、Proxmox VE 及自訂 ISO 映像檔載入記憶卡，是相當實用的功能。

  ## 無線設定流程

  由於 Mini W 沒有有線乙太網路連接埠，無法像有線裝置一樣透過 DHCP 自動取得網路位址。設定時需透過 JetKVM 官方網站，使用同一區域網路上的智慧型手機、PC 或 Mac 進行配對，藉此完成 Wi-Fi 憑證設定並取得裝置的 IP 位址。取得 IP 位址後，使用者只需在瀏覽器中輸入該位址，即可完成後續設定。

  設定介面提供密碼驗證與無密碼驗證兩種登入方式供使用者選擇。ServeTheHome 表示，只要使用者了解必須先完成配對步驟，整體設定流程相當順暢直覺。

  ## 產業背景

  以 42 美元的售價，Mini W 定位於外接式 KVM 市場的入門區間。在此價位上同時具備鋁合金外殼、板載顯示器與無線連線能力，使其成為需要攜帶式帶外伺服器管理——即便目標機器的作業系統無法回應，仍可從遠端進行管理——卻又不想負擔企業級遠端管理硬體費用的維運人員的可行選擇。ServeTheHome 在測試中指出的主要限制，包括需另購 microSD 記憶卡才能啟用 ISO 映像掛載功能，以及早期量產機身上連接埠未標示的問題。
date: "2026-11-29"
source_published: "2026-11-27T21:45:21.000Z"
category: "compute"
secondary_categories: []
region: []
vendor: []
trust:
  score: 3
  reasoning: "Single source: JetKVM Mini W Review A Simple and Small Wireless External KVM Device (trust 3/5)."
sources:
  - url: "https://www.servethehome.com/jetkvm-mini-w-review-a-simple-and-small-wireless-external-kvm-device/"
    title: "JetKVM Mini W Review A Simple and Small Wireless External KVM Device"
    trust: 3
    type: primary
    published_at: "2026-11-27T21:45:21.000Z"
---
