---
title: Inference engines
tags:
  - bookmarks
created: 2026-12-26, 16:19:50
modified: 2026-12-29, 21:26:13
---

# Inference engines

- [b-line](https://github.com/nxtlvlyt/b-line): High-throughput local LLM inference for Intel Arc Pro B70/B65/B60.
- [Brilliance](https://github.com/adamczhang/Brilliance) : a native Windows 11 build of [Radiance](https://codeberg.org/StillDeadcode/radiance), the C++/HIP LLM inference engine, for AMD Radeon AI PRO R9700 cards.
- [dgpp](https://github.com/HawkBearPig/dgpp) : Optimized inference for the DGX Spark and spark clusters.
- [hibana](https://github.com/sharar-project/hibana): Fast Inference for NVIDIA DGX/RTX Spark.
- [Hyperflare](https://github.com/NVIDIA/hyperflare-inference) : a local inference server for NVIDIA SM103/SM120/SM121 GPUs GPUs.
- [Lucebox](https://github.com/Luce-Org/lucebox) : LLM speculative inference server for heterogeneous hardware & consumer GPUs (esp. AMD GPUs).
- [ninfer-all](https://github.com/iamwavecut/ninfer-all) : run language models on your NVIDIA GPU, from Pascal to consumer Blackwell.
- [QEngine](https://github.com/bpx03/QEngine): Fast open-source (MIT) LLM engine for NVIDIA RTX 3000/4000/5000 cards, Linux and Windows.
- [TabbyAPI](https://github.com/theroyallab/tabbyAPI/) the official API server for [exllamav3](https://github.com/turboderp-org/exllamav3) backend, an inference library for the EXL3 quantization format (smaller bit per weight).
- [TensorFold](https://github.com/ashhart/TensorFold) : LLM Inference Engine for macOS Metal, CUDA and Vulkan.
- [Tensorsharp](https://github.com/zhongkaifu/TensorSharp) : a native .NET LLM inference engine and agent runtime for GGUF models.
- [warpgrid](https://github.com/cglab-public/warpgrid): Bare-metal C++20/GPU (CUDA, ROCm & Apple Metal) LLM inference engine.

## llama.cpp

[llama.cpp](https://github.com/ggml-org/llama.cpp) : LLM inference in C/C++ supporting `GGUF` format.

- [beellama.cpp](https://github.com/Anbeeld/beellama.cpp) : `llama.cpp` fork supporting the [KVarN](https://github.com/huawei-csl/KVarN) KV cache format.
- [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) : `llama.cpp` fork with new quants and improved performance for MoE models.
- [KoboldCpp](https://github.com/lostruins/koboldcpp) : `llama.cpp` fork with text, image, speech, music, and video generation.
- [llamAmpere](https://github.com/JakeATX/llamAmpere): `llama.cpp` fork for 2-3x improved performance on Ampere (**RTX 30-series**) cards.

---

- [llama-optimize](https://github.com/bigattichouse/llama-optimize) : Find good llama.cpp command-line parameters for a given GGUF model on your machine, automatically, using statistically-designed experiments.

## SGLang

[SGLang](https://github.com/sgl-project/sglang) a high-performance serving framework. See also

## vLLM

[vllm](https://github.com/vllm-project/vllm) : a high-throughput and memory-efficient inference and serving engine for LLMs. See also [vLLM recipes](https://recipes.vllm.ai/).

- [DeepInfer](https://github.com/deepseek-ai/deepinfer) : High-performance, large-scale inference framework for *DeepSeek* models.
- [Paiton](https://github.com/Eliovp-BV/paiton-vllm-plugin) : optimized for *AMD Radeon AI PRO R9700*.
- [spark-vllm-docker](https://github.com/eugr/spark-vllm-docker) : a vLLM docker image for one or more *DGX sparks*.
- [vllm-radiance](https://github.com/magiccodingman/vllm-radiance) : a vLLM inference-server image for the *AMD Radeon AI PRO R9700*.

## Mixture of experts (MoE) specialists

Mixture of experts (MoE) specialized engines heavily utilize tiered memory access: keeping hot experts / KV cache on the faster VRAM and others on the system RAM / SSD.

### Basalt

[Basalt](https://github.com/jesdga95/basalt) local inference engine optimized for NVIDIA Blackwell (e.g. RTX 50 series, DGX Spark, RTX Spark).

### FreeToken

[FreeToken](https://github.com/FlashML-org/FreeToken) : Local inference engine with Bandwidth-Adaptive Execution.

### Magnitude

[Magnitude](https://github.com/magnitudedev/magnitude) : Open source inference engine that spreads models across your GPU, RAM, and SSD.

### Project Maya

[Project Maya](https://github.com/mw00/project-maya) : Run 26B-748B open MoE models locally across VRAM, RAM & NVMe on NVIDIA, AMD & Intel Arc (from 8 GB VRAM).

### Strata

[Strata](https://github.com/Niko1221/Strata): Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

### Seppia

[seppia](https://github.com/sfumato-ai/seppia) : Bare-metal C++20/CUDA LLM inference for Qwen4-35B-A3B, Qwen3.6-35B-A3B, NemoChonk-Nano-95B-A7B, Muse-Glimmer-1.5-30B & Inkling-2-Mini.
