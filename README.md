![Awesome ML & LLM Model Serving Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-ML-LLM-Model-Serving

## 🧠 Top ML & LLM Model Serving Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on High-Throughput LLM Inference Engines, GPU Autoscaling, KV-Cache Routing, Kubernetes Model Serving & Local Runtimes*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML & LLM Model Serving**. These systems deploy, scale, and optimize machine learning and large language models in production—leveraging PagedAttention, continuous batching, FP8/INT4 quantization, speculative decoding, prefix-aware KV-cache routing, serverless GPU scale-to-zero, and multi-model Triton/Kubernetes inference planes.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global MLOps and LLM model-serving market is estimated at **$4.39 billion to $10.32 billion in 2026**, expanding rapidly at a **21% to 45%+ CAGR** as enterprises transition from traditional predictive ML to production generative AI and real-time GPU inference.
- **Market Structure:** The sector exhibits a **dual-nature structure**—**concentrated at the enterprise infrastructure core** (dominated by hyperscalers like AWS SageMaker, Google Vertex AI, and data giants like Databricks) while remaining **highly fragmented at the specialized LLM serving & inference optimization edge**, where numerous open-source engines and VC-backed platforms compete on token throughput, cold-start latency, and cost efficiency.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SageMaker Inference](https://aws.amazon.com/sagemaker/)** | Enterprise model hosting service supporting real-time endpoints, multi-model inference components, serverless scale-to-zero, and AWS Trainium/Inferentia acceleration. | Starts at **$0.05/hr** (`ml.t2.medium` CPU) or **$0.526/hr** (`ml.g4dn.xlarge` GPU) | **AWS Free Tier (2 months):** 250 hrs/mo of `ml.t3.medium` notebook + 50 hrs/mo of `ml.m4.xlarge` endpoints | **~$100B+ AWS ARR** (Amazon ~$2.3T+ market cap) |
| **[Google Cloud Vertex AI Prediction](https://cloud.google.com/vertex-ai)** | Managed ML and LLM serving infrastructure offering autoscaling GPU/TPU endpoints, Model Garden one-click deployments, and integrated monitoring. | Starts at **$0.051/hr** (`n1-standard-2` CPU) or **$0.35/hr** (NVIDIA T4 GPU) | **$300 free credits for 90 days** for new Google Cloud accounts | **~$40B+ GCP ARR** (Alphabet ~$2.3T+ market cap) |
| **[Databricks Model Serving](https://databricks.com)** | Unified serverless model deployment platform hosting custom ML models, fine-tuned LLMs, and foundation model APIs with Unity Catalog governance and autoscaling. | Starts at **$0.07/DBU** (CPU) or **$0.55+/DBU** (GPU, ~10–20 DBUs/hr for entry GPUs) | **14-day free trial** on AWS, Azure, or GCP workspaces | **~$236B valuation** ($8B+ revenue run-rate) |
| **[Baseten](https://baseten.co)** | High-performance AI inference infrastructure featuring custom Truss packaging, sub-second GPU cold starts, multi-cloud routing, and TensorRT-LLM acceleration. | Starts at **$0.014/min** ($0.84/hr) for T4 GPU instances | **Nominal startup credits** on first invoice for new workspaces (no permanent free tier) | **~$13B valuation** (Series F) |
| **[Together AI](https://together.ai)** | Dedicated AI inference and fine-tuning cloud delivering ultra-fast serverless and dedicated endpoints for open-weight LLMs with custom Speculative Decoding kernels. | Starts at **$0.10 / 1M tokens** (small open models) or **$1.75/hr** (dedicated GPU) | **Limited promotional free models**; standard API requires **$5 minimum prepaid credit** | **~$8.3B valuation** (Series C) |
| **[Modal](https://modal.com)** | Serverless cloud compute platform allowing Python developers to deploy auto-scaling GPU inference containers, custom vLLM/SGLang endpoints, and batch jobs in seconds. | Starts at **$0.000164/sec** ($0.59/hr) for NVIDIA T4 GPU | **Free Forever Starter Plan:** **$30/month** free compute credits, 3 seats, 10 GPU concurrency | **~$4.65B valuation** (Series C) |
| **[Anyscale](https://anyscale.com)** | Managed Ray and Ray Serve platform built by the creators of Ray for distributed LLM inference, disaggregated prefill/decode, and multi-node GPU scaling. | Starts at **$0.05/hr** management fee + cloud GPU cost (~$0.526/hr T4) | **$100–$300 free trial credits** for new sign-ups (valid for initial evaluation) | **~$1.0B valuation** (Series C) |
| **[Fireworks AI](https://fireworks.ai)** | Low-latency generative AI inference platform optimizing open models with proprietary FireAttention kernels, structured JSON outputs, and enterprise SLAs. | Starts at **$0.10 / 1M tokens** (serverless) or **$0.0003/sec** (on-demand GPU) | **Free instant sandbox** upon email signup with starter API credits | **~$552M+ valuation** (Series B) |
| **[Replicate](https://replicate.com)** | Cloud API platform for running and scaling thousands of open-source image, audio, video, and language models via Cog containers with pay-per-second billing. | Starts at **$0.000225/sec** ($0.81/hr) for NVIDIA T4 GPU | **Limited free playground/API runs** on curated public models (prepaid card required to scale) | **~$350M+ valuation** ($58M+ raised) |
| **[BentoML (BentoCloud)](https://bentoml.com)** | Managed AI inference platform enabling teams to package, deploy, and autoscale multi-model ML and LLM pipelines across any cloud with OpenLLM support. | Starts at **$0.50/hr** (Cluster Units / pay-as-you-go GPU) | **Free starter tier** with limited free credits for prototyping lightweight workloads | **~$100M+ est. valuation** ($9M+ raised) |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub_Stars descending)*

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Developer-friendly open-source local and server LLM runtime wrapping `llama.cpp` with `Modelfile` packaging, automatic GPU memory management, and REST APIs.

- **[llama.cpp (`ggml-org/llama.cpp`)](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  Lightweight C/C++ LLM inference engine enabling high-speed CPU, Apple Metal, CUDA, Vulkan, and ROCm serving with GGUF quantization and an OpenAI-compatible HTTP server.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Industry-standard open-source high-throughput LLM inference and serving engine powered by PagedAttention, continuous batching, speculative decoding, and OpenAI-compatible APIs.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source LLM proxy gateway unifying 100+ self-hosted vLLM/Ollama and cloud model endpoints behind one OpenAI-compatible API with spend tracking and load balancing.

- **[LocalAI (`mudler/LocalAI`)](https://github.com/mudler/LocalAI)** [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  Self-hosted, community-driven drop-in OpenAI API replacement supporting LLMs, image generation, TTS, embeddings, and audio transcription on consumer GPUs and CPUs.

- **[Ray Serve (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Scalable, framework-agnostic Python model serving library built on Ray for composing multi-model LLM pipelines, fractional GPU sharing, and distributed autoscaling.

- **[SGLang (`sgl-project/sglang`)](https://github.com/sgl-project/sglang)** [![GitHub_Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  Fast serving framework for large language and vision-language models featuring RadixAttention automatic KV-cache reuse, zero-overhead CPU scheduling, and structured outputs.

- **[MLC LLM (`mlc-ai/mlc-llm`)](https://github.com/mlc-ai/mlc-llm)** [![GitHub_Stars](https://img.shields.io/github/stars/mlc-ai/mlc-llm?style=social&color=white)](https://github.com/mlc-ai/mlc-llm/stargazers)  
  Universal LLM deployment engine compiling models natively for WebGPU, iOS, Android, CUDA, and Vulkan with hardware-accelerated TVM kernels.

- **[NVIDIA TensorRT-LLM (`NVIDIA/TensorRT-LLM`)](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  Open-source library compiling and optimizing LLMs with custom CUDA kernels, FP8/INT4 quantization, and in-flight batching for maximum NVIDIA GPU throughput.

- **[NVIDIA Triton Inference Server (`triton-inference-server/server`)](https://github.com/triton-inference-server/server)** [![GitHub_Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  Production-grade open-source inference serving software supporting TensorRT, PyTorch, ONNX, vLLM, and Python backends with dynamic batching and concurrent model execution.

- **[Hugging Face Text Generation Inference (`huggingface/text-generation-inference`)](https://github.com/huggingface/text-generation-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  Rust, Python, and gRPC toolkit engineered for low-latency production LLM serving with tensor parallelism, token streaming, and FlashAttention.

- **[Xinference (`xorbitsai/inference`)](https://github.com/xorbitsai/inference)** [![GitHub_Stars](https://img.shields.io/github/stars/xorbitsai/inference?style=social&color=white)](https://github.com/xorbitsai/inference/stargazers)  
  Distributed model serving framework supporting LLMs, speech, and multimodal models with built-in vLLM, SGLang, and llama.cpp backends.

- **[Cog (`replicate/cog`)](https://github.com/replicate/cog)** [![GitHub_Stars](https://img.shields.io/github/stars/replicate/cog?style=social&color=white)](https://github.com/replicate/cog/stargazers)  
  Open-source tool packaging machine learning models into standard, production-ready Docker containers with automatic CUDA/cuDNN resolution and HTTP/OpenAPI servers.

- **[BentoML (`bentoml/BentoML`)](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Apache-2.0 Python framework for packaging ML/LLM models into standardized OCI containers (`Bentos`) with adaptive batching and multi-GPU worker orchestration.

- **[NVIDIA Dynamo (`ai-dynamo/dynamo`)](https://github.com/ai-dynamo/dynamo)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dynamo/dynamo?style=social&color=white)](https://github.com/ai-dynamo/dynamo/stargazers)  
  Open-source distributed datacenter inference framework orchestrating disaggregated prefill/decode workers, GPU resource planners, and KV-cache transfer across nodes.

- **[LMDeploy (`InternLM/lmdeploy`)](https://github.com/InternLM/lmdeploy)** [![GitHub_Stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=social&color=white)](https://github.com/InternLM/lmdeploy/stargazers)  
  Toolkit for compressing, deploying, and serving LLMs with TurboMind C++ inference engine, persistent batching, and KV-cache quantization.

- **[KServe (`kserve/kserve`)](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  CNCF standard Kubernetes model inference platform providing serverless scale-to-zero, canary rollouts, Hugging Face/vLLM runtimes, and disaggregated LLM serving.

- **[llm-d (`llm-d/llm-d`)](https://github.com/llm-d/llm-d)** [![GitHub_Stars](https://img.shields.io/github/stars/llm-d/llm-d?style=social&color=white)](https://github.com/llm-d/llm-d/stargazers)  
  Kubernetes-native distributed LLM inference stack combining vLLM with KV-cache-aware routing, disaggregated prefill/decode, and Gateway API Inference Extension.

- **[AIBrix (`vllm-project/aibrix`)](https://github.com/vllm-project/aibrix)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/aibrix?style=social&color=white)](https://github.com/vllm-project/aibrix/stargazers)  
  Open-source Kubernetes control plane and building blocks for enterprise vLLM deployments including distributed KV caches, LoRA dynamic loading, and GPU autoscaling.

- **[Seldon Core (`SeldonIO/seldon-core`)](https://github.com/SeldonIO/seldon-core)** [![GitHub_Stars](https://img.shields.io/github/stars/SeldonIO/seldon-core?style=social&color=white)](https://github.com/SeldonIO/seldon-core/stargazers)  
  Open-source MLOps framework deploying, scaling, and monitoring thousands of ML models on Kubernetes with advanced inference graphs, A/B testing, and Kafka pipelines.

- **[TorchServe (`pytorch/serve`)](https://github.com/pytorch/serve)** [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/serve?style=social&color=white)](https://github.com/pytorch/serve/stargazers)  
  Flexible PyTorch model serving tool with multi-model management, Prometheus metrics, and gRPC/REST endpoints.

- **[LitServe (`Lightning-AI/LitServe`)](https://github.com/Lightning-AI/LitServe)** [![GitHub_Stars](https://img.shields.io/github/stars/Lightning-AI/LitServe?style=social&color=white)](https://github.com/Lightning-AI/LitServe/stargazers)  
  High-throughput FastAPI-based model serving engine by Lightning AI featuring built-in batching, streaming, multi-GPU scaling, and 2x+ speedups over raw FastAPI.

- **[KubeRay (`ray-project/kuberay`)](https://github.com/ray-project/kuberay)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/kuberay?style=social&color=white)](https://github.com/ray-project/kuberay/stargazers)  
  Kubernetes operator for running fault-tolerant Ray Serve LLM clusters natively on Kubernetes.

- **[dstack (`dstackai/dstack`)](https://github.com/dstackai/dstack)** [![GitHub_Stars](https://img.shields.io/github/stars/dstackai/dstack?style=social&color=white)](https://github.com/dstackai/dstack/stargazers)  
  Open-source container orchestrator for deploying LLM inference services and dev environments across any cloud GPU provider without Kubernetes complexity.

- **[ONNX Runtime (`microsoft/onnxruntime`)](https://github.com/microsoft/onnxruntime)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/onnxruntime?style=social&color=white)](https://github.com/microsoft/onnxruntime/stargazers)  
  Cross-platform, hardware-accelerated inference engine supporting CPU, CUDA, TensorRT, DirectML, and CoreML.

- **[ai-panel (`ai-dashboad/ai-panel`)](https://github.com/ai-dashboad/ai-panel)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers)  
  MIT-licensed, self-hosted AI API gateway and token relay in Go (Kratos) and React, with OpenAI and Anthropic compatibility, upstream key-pool failover, rate limits, and prepaid usage billing.

> 💡 **Frameworks for building custom systems**: Combine **vLLM** or **SGLang** (for core GPU inference) with **KServe / Ray Serve / AIBrix** (for Kubernetes autoscaling & KV-cache routing), **BentoML / Cog** (for container packaging), and **LiteLLM + Prometheus** for a complete, production-grade self-hosted inference platform.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-ML-LLM-Model-Serving&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-ML-LLM-Model-Serving&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome-ML-LLM-Model-Serving**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize your own stack
- 📢 **Share** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
