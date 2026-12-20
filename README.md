# Awesome-ML-LLM-Model-Serving

# Top ML & LLM Model Serving Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on High-Throughput LLM Inference Engines, GPU Autoscaling, KV-Cache Routing, Kubernetes Model Serving & Local Runtimes*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **ML & LLM Model Serving**. These systems deploy, scale, and optimize machine learning and large language models in production—leveraging PagedAttention, continuous batching, FP8/INT4 quantization, speculative decoding, prefix-aware KV-cache routing, serverless GPU scale-to-zero, and multi-model Triton/Kubernetes inference planes.

**Examples** include Databricks Model Serving, Baseten, Modal, Replicate, BentoML, Anyscale, Together AI, Fireworks AI, Amazon SageMaker, and Google Cloud Vertex AI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput LLM inference engines (vLLM, SGLang, TensorRT-LLM, llama.cpp), Kubernetes ML/LLM serving planes (KServe, Ray Serve, BentoML, Triton Inference Server), distributed KV-cache routers (llm-d, NVIDIA Dynamo, AIBrix), and local runtimes (Ollama, LocalAI) — ideal for AI infrastructure engineers, MLOps architects, and developers building self-hosted inference clouds.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Model Serving](https://databricks.com)**  
  Unified serverless model deployment platform hosting custom ML models, fine-tuned LLMs, and foundation model APIs with Unity Catalog governance and autoscaling.

- **[Baseten](https://baseten.co)**  
  High-performance AI inference infrastructure featuring custom Truss packaging, sub-second GPU cold starts, multi-cloud routing, and TensorRT-LLM acceleration.

- **[Modal](https://modal.com)**  
  Serverless cloud compute platform allowing Python developers to deploy auto-scaling GPU inference containers, custom vLLM/SGLang endpoints, and batch jobs in seconds.

- **[Replicate](https://replicate.com)**  
  Cloud API platform for running and scaling thousands of open-source image, audio, video, and language models via Cog containers with pay-per-second billing.

- **[BentoML (BentoCloud)](https://bentoml.com)**  
  Managed AI inference platform enabling teams to package, deploy, and autoscale multi-model ML and LLM pipelines across any cloud with OpenLLM support.

- **[Anyscale](https://anyscale.com)**  
  Managed Ray and Ray Serve platform built by the creators of Ray for distributed LLM inference, disaggregated prefill/decode, and multi-node GPU scaling.

- **[Together AI](https://together.ai)**  
  Dedicated AI inference and fine-tuning cloud delivering ultra-fast serverless and dedicated endpoints for open-weight LLMs with custom Speculative Decoding kernels.

- **[Fireworks AI](https://fireworks.ai)**  
  Low-latency generative AI inference platform optimizing open models with proprietary FireAttention kernels, structured JSON outputs, and enterprise SLAs.

- **[Amazon SageMaker Inference](https://amazon.com)**  
  Enterprise model hosting service supporting real-time endpoints, multi-model inference components, serverless scale-to-zero, and AWS Trainium/Inferentia acceleration.

- **[Google Cloud Vertex AI Prediction](https://google.com)**  
  Managed ML and LLM serving infrastructure offering autoscaling GPU/TPU endpoints, Model Garden one-click deployments, and integrated monitoring.

## Open-Source GitHub Projects

- **[vLLM (`vllm-project/vllm`)](https://github.com)**  
  Industry-standard open-source high-throughput LLM inference and serving engine powered by PagedAttention, continuous batching, speculative decoding, and OpenAI-compatible APIs.

- **[SGLang (`sgl-project/sglang`)](https://github.com)**  
  Fast serving framework for large language and vision-language models featuring RadixAttention automatic KV-cache reuse, zero-overhead CPU scheduling, and structured outputs.

- **[NVIDIA TensorRT-LLM (`NVIDIA/TensorRT-LLM`)](https://github.com)**  
  Open-source library compiling and optimizing LLMs with custom CUDA kernels, FP8/INT4 quantization, and in-flight batching for maximum NVIDIA GPU throughput.

- **[NVIDIA Triton Inference Server (`triton-inference-server/server`)](https://github.com)**  
  Production-grade open-source inference serving software supporting TensorRT, PyTorch, ONNX, vLLM, and Python backends with dynamic batching and concurrent model execution.

- **[KServe (`kserve/kserve`)](https://github.com)**  
  CNCF standard Kubernetes model inference platform providing serverless scale-to-zero, canary rollouts, Hugging Face/vLLM runtimes, and disaggregated LLM serving.

- **[Ray Serve (`ray-project/ray`)](https://github.com)**  
  Scalable, framework-agnostic Python model serving library built on Ray for composing multi-model LLM pipelines, fractional GPU sharing, and distributed autoscaling.

- **[BentoML (`bentoml/BentoML`)](https://github.com)**  
  Apache-2.0 Python framework for packaging ML/LLM models into standardized OCI containers (`Bentos`) with adaptive batching and multi-GPU worker orchestration.

- **[llama.cpp (`ggml-org/llama.cpp`)](https://github.com)**  
  Lightweight C/C++ LLM inference engine enabling high-speed CPU, Apple Metal, CUDA, Vulkan, and ROCm serving with GGUF quantization and an OpenAI-compatible HTTP server.

- **[Ollama (`ollama/ollama`)](https://github.com)**  
  Developer-friendly open-source local and server LLM runtime wrapping `llama.cpp` with `Modelfile` packaging, automatic GPU memory management, and REST APIs.

- **[llm-d (`llm-d/llm-d`)](https://github.com)**  
  Kubernetes-native distributed LLM inference stack combining vLLM with KV-cache-aware routing, disaggregated prefill/decode, and Gateway API Inference Extension.

- **[NVIDIA Dynamo (`ai-dynamo/dynamo`)](https://github.com)**  
  Open-source distributed datacenter inference framework orchestrating disaggregated prefill/decode workers, GPU resource planners, and KV-cache transfer across nodes.

- **[AIBrix (`vllm-project/aibrix`)](https://github.com)**  
  Open-source Kubernetes control plane and building blocks for enterprise vLLM deployments including distributed KV caches, LoRA dynamic loading, and GPU autoscaling.

- **[LitServe (`Lightning-AI/LitServe`)](https://github.com)**  
  High-throughput FastAPI-based model serving engine by Lightning AI featuring built-in batching, streaming, multi-GPU scaling, and 2x+ speedups over raw FastAPI.

- **[Cog (`replicate/cog`)](https://github.com)**  
  Open-source tool packaging machine learning models into standard, production-ready Docker containers with automatic CUDA/cuDNN resolution and HTTP/OpenAPI servers.

- **[LocalAI (`mudler/LocalAI`)](https://github.com)**  
  Self-hosted, community-driven drop-in OpenAI API replacement supporting LLMs, image generation, TTS, embeddings, and audio transcription on consumer GPUs and CPUs.

- **[Hugging Face Text Generation Inference (`huggingface/text-generation-inference`)](https://github.com)**  
  Rust, Python, and gRPC toolkit engineered for low-latency production LLM serving with tensor parallelism, token streaming, and FlashAttention.

- **[Seldon Core (`SeldonIO/seldon-core`)](https://github.com)**  
  Open-source MLOps framework deploying, scaling, and monitoring thousands of ML models on Kubernetes with advanced inference graphs, A/B testing, and Kafka pipelines.

### Additional Strong Open-Source Options

- **[TorchServe (`pytorch/serve`)](https://github.com)** for flexible PyTorch model serving with multi-model management, metrics, and gRPC/REST endpoints.
- **[ONNX Runtime (`microsoft/onnxruntime`)](https://github.com)** for cross-platform, hardware-accelerated inference across CPU, CUDA, TensorRT, DirectML, and CoreML.
- **[LiteLLM (`BerriAI/litellm`)](https://github.com)** for an open-source LLM proxy gateway unifying 100+ self-hosted vLLM/Ollama and cloud model endpoints behind one OpenAI-compatible API.
- **[KubeRay (`ray-project/kuberay`)](https://github.com)** for running fault-tolerant Ray Serve LLM clusters natively on Kubernetes.
- **[LMDeploy (`InternLM/lmdeploy`)](https://github.com)** for high-efficiency LLM compression, KV-cache quantization, and TurboMind C++ inference serving.

**Frameworks for building custom systems**: Combine **vLLM** or **SGLang** (for core GPU inference) with **KServe / Ray Serve / AIBrix** (for Kubernetes autoscaling & KV-cache routing), **BentoML / Cog** (for container packaging), and **LiteLLM + Prometheus** for a complete, production-grade self-hosted inference platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
