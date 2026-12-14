---
title_en: "Cloudflare open-sources Infire, its Rust-built AI inference engine with multi-GPU disaggregation"
title_zh: "Cloudflare 開源 Infire：以 Rust 打造、支援多 GPU 分離推論的 AI 推論引擎"
summary_en: "Cloudflare has released the source code for Infire, its internally developed Rust-based AI inference engine, under an Apache 2.0 license for developer research and experimentation. The engine supports disaggregated inference and multi-GPU parallelism, and outperformed SGLang 0.5.18 by up to 44 percent on input token throughput in internal benchmarks."
summary_zh: "Cloudflare 以 Apache 2.0 授權開源其內部自研的 Rust 語言 AI 推論引擎 Infire，供開發者研究與實驗使用。該引擎支援分離式推論與多 GPU 並行，在內部基準測試中，輸入 token 處理吞吐量較 SGLang 0.5.18 最高超出 44%。"
body_en: |
  Cloudflare has open-sourced Infire, its internally developed AI inference engine written in Rust, releasing the codebase under an Apache 2.0 license for developer research and experimentation.

  ## Internal benchmarks

  In tests on a server equipped with eight Nvidia H200 GPUs running the Kimi K2.7 Code model, Infire outperformed SGLang 0.5.18, an open-source inference engine, at higher concurrency. Input token throughput — the rate at which the engine processes prompt text — was up to approximately 44 percent higher than SGLang, while output token throughput — the rate at which it generates response text — was up to approximately 14 percent higher, Cloudflare said.

  ## Disaggregated inference

  Infire supports disaggregated inference, an approach that routes two computationally distinct phases of large language model (LLM) processing to separate servers. In the prefill phase, the model processes the user's input and stores intermediate results in a key-value (KV) cache; this phase is primarily constrained by GPU compute capacity. In the decode phase, the model generates a response one token at a time; this phase is primarily constrained by GPU memory bandwidth. When both phases share the same GPUs, processing a new request's input can delay response generation for other in-progress requests.

  Infire assigns each phase to dedicated servers, allowing GPU resources to be scaled independently for each workload. To move KV cache data between servers, Infire uses the data transfer layer from Mooncake, an open-source project. The transfer uses RDMA (Remote Direct Memory Access), a technology that writes data directly between the GPU memories of different servers without first staging it through CPU memory.

  Disaggregated inference in Infire currently supports only the Kimi K2 model architecture and stores KV cache in FP8 (8-bit floating point) format. Compared with FP16 (16-bit floating point), FP8 halves the volume of KV cache data that must be transferred between servers, Cloudflare said.

  ## Multi-GPU parallelism

  As the scale of models supported by Infire has grown, the engine has added tensor parallelism and pipeline parallelism, mechanisms that distribute a model's weights and computations across multiple GPUs. During the prefill phase, Infire interleaves requests from different inference jobs so that GPUs handling different computational stages of the model can operate concurrently.

  ## Background

  Cloudflare first introduced Infire publicly last year and deployed it to serve the Llama 3.1 8B model on its Workers AI platform.

  ## Release status and limitations

  Cloudflare described the release as suitable for research and experimentation rather than production deployment. The company said AI model architectures and inference techniques are evolving rapidly, and that maintaining Infire and adding support for new models had consumed time otherwise available for other research. Cloudflare said it currently has no plans to use Infire to deploy new models.

  Infire is licensed under Apache 2.0 and supports Llama 3.1 and Kimi K2 series text models, with experimental support for Llama 4. Models can be called through an OpenAI-compatible API or a Python interface. Compiling the engine requires CUDA Toolkit version 13.0 or higher, the software development kit used for programming Nvidia GPUs.
body_zh: |
  ## Cloudflare 開源 Infire：以 Rust 打造、支援多 GPU 分離推論的 AI 推論引擎

  Cloudflare 日前以 Apache 2.0 授權開源其內部自研的 AI 推論引擎 Infire，這套引擎以 Rust 語言撰寫，對外釋出原始碼，供開發者研究與實驗使用。

  ## 內部基準測試

  在配備八張輝達 H200 GPU、執行 Kimi K2.7 Code 模型的伺服器上進行測試，Infire 在高併發情境下的表現優於開源推論引擎 SGLang 0.5.18。Cloudflare 表示，輸入 token 吞吐量——即引擎處理提示文字的速度——最高比 SGLang 高出約 44%；輸出 token 吞吐量——即生成回應文字的速度——最高則高出約 14%。

  ## 分離式推論

  Infire 支援分離式推論，這種架構將大型語言模型（LLM）處理過程中兩個運算特性截然不同的階段，分別路由至獨立的伺服器執行。在預填充（prefill）階段，模型處理使用者輸入並將中間結果儲存至鍵值（KV）快取；此階段主要受 GPU 運算能力所限制。在解碼（decode）階段，模型逐一生成回應 token；此階段主要受 GPU 記憶體頻寬所限制。當兩個階段共用同一批 GPU 時，處理新請求的輸入可能會延遲其他進行中請求的回應生成。

  Infire 將每個階段分配給專屬伺服器，讓各工作負載的 GPU 資源得以獨立擴充。為了在伺服器之間傳輸 KV 快取資料，Infire 採用開源專案 Mooncake 的資料傳輸層，並透過 RDMA（遠端直接記憶體存取）技術，直接在不同伺服器的 GPU 記憶體之間寫入資料，無需先經由 CPU 記憶體中轉。

  Infire 的分離式推論目前僅支援 Kimi K2 模型架構，且以 FP8（8 位元浮點數）格式儲存 KV 快取。Cloudflare 指出，相較於 FP16（16 位元浮點數），FP8 可將伺服器間傳輸的 KV 快取資料量減少一半。

  ## 多 GPU 並行

  隨著 Infire 支援的模型規模持續增長，該引擎加入了張量並行（tensor parallelism）與管線並行（pipeline parallelism）機制，將模型的權重與運算分散至多張 GPU 執行。在預填充階段，Infire 會交錯排程來自不同推論任務的請求，使負責模型不同運算階段的 GPU 能夠同時運作。

  ## 背景

  Cloudflare 去年首度對外公開 Infire，並將其部署於 Workers AI 平台上，用以提供 Llama 3.1 8B 模型的服務。

  ## 發布現況與限制

  Cloudflare 表示，此次釋出的版本適合研究與實驗用途，尚不適用於正式生產環境。該公司指出，AI 模型架構與推論技術正在快速演進，維護 Infire 並為新模型新增支援，已耗用原本可用於其他研究的時間。Cloudflare 表示，目前並無使用 Infire 部署新模型的計畫。

  Infire 採 Apache 2.0 授權，支援 Llama 3.1 與 Kimi K2 系列文字模型，並對 Llama 4 提供實驗性支援。模型可透過相容 OpenAI 的 API 或 Python 介面呼叫。編譯該引擎需要 CUDA Toolkit 13.0 或更高版本——這是用於輝達 GPU 程式開發的軟體開發套件。
date: "2026-12-15"
source_published: "2026-12-15T08:12:00.000Z"
category: "software-ops"
secondary_categories: ["compute"]
region: []
vendor: ["Nvidia"]
trust:
  score: 4
  reasoning: "Single source: Cloudflare開源Rust AI推論引擎Infire，公開多GPU推論最佳化技術 (trust 4/5)."
sources:
  - url: "https://www.ithome.com.tw/news/181291"
    title: "Cloudflare開源Rust AI推論引擎Infire，公開多GPU推論最佳化技術"
    trust: 4
    type: primary
    published_at: "2026-12-15T08:12:00.000Z"
---
