---
title: Inference Engines
tags:
- bookmarks
- ai
---

> See also [models](models.md) for a specific model / recipe.

- [dgpp](https://github.com/HawkBearPig/dgpp) : Optimized inference for the DGX Spark and spark clusters.
- [FreeToken](https://github.com/FlashML-org/FreeToken) : Local inference engine with Bandwidth-Adaptive Execution.
- [Hyperflare](https://github.com/NVIDIA/hyperflare-inference) : a local inference server for NVIDIA SM120/SM121 GPUs.
- [Lucebox](https://github.com/Luce-Org/lucebox) : LLM speculative inference server for heterogeneous hardware & consumer GPUs (esp. AMD GPUs).
- [Magnitude](https://github.com/magnitudedev/magnitude) : an open source inference engine that tunes its kernels on your hardware.
- [Project Maya](https://github.com/mw00/project-maya) : supports GLM-5.3-Flash (321B MoE), DeepSeek-V4.1-Flash-1017 (748B MoE), and MiniMax-M3.1-Flash (428B MoE).
- [seppia](https://github.com/sfumato-ai/seppia) : Bare-metal C++20/CUDA LLM inference for Qwen4-35B-A3B & Inkling-2-Mini.
- [SGLang](https://github.com/sgl-project/sglang) a high-performance serving framework. See also [SGLang Cookbook](https://docs.sglang.io/cookbook/intro)
- [TabbyAPI](https://github.com/theroyallab/tabbyAPI/) the official API server for [exllamav3](https://github.com/turboderp-org/exllamav3) backend, an inference library for the EXL3 quantization format (smaller bit per weight).
- [TensorFold](https://github.com/ashhart/TensorFold) : LLM Inference Engine for *Metal* and *CUDA*.
- [Tensorsharp](https://github.com/zhongkaifu/TensorSharp) : a native .NET LLM inference engine and agent runtime for GGUF models.

## llama.cpp

[llama.cpp](https://github.com/ggml-org/llama.cpp) : LLM inference in C/C++ supporting `GGUF` format.

- [beellama.cpp](https://github.com/Anbeeld/beellama.cpp) : `llama.cpp` fork supporting the [KVarN](https://github.com/huawei-csl/KVarN) KV cache format.
- [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) : `llama.cpp` fork with new quants and improved performance for MoE models.
- [KoboldCpp](https://github.com/lostruins/koboldcpp) : `llama.cpp` fork with text, image, speech, music, and video generation.

---

- [llama-optimize](https://github.com/bigattichouse/llama-optimize) : Find good llama.cpp command-line parameters for a given GGUF model on your machine, automatically, using statistically-designed experiments.

## vLLM

[vllm](https://github.com/vllm-project/vllm) : a high-throughput and memory-efficient inference and serving engine for LLMs.

- [DeepInfer](https://github.com/deepseek-ai/deepinfer) : High-performance, large-scale inference framework for *DeepSeek* models.
- [Intel vllm](https://hub.docker.com/r/intel/vllm) a vLLM  docker image for *Intel* GPUs.
- [Paiton](https://github.com/Eliovp-BV/paiton-vllm-plugin) : optimized for *AMD Radeon AI PRO R9700*.
- [spark-vllm-docker](https://github.com/eugr/spark-vllm-docker) : a vLLM docker image for *DGX sparks*.
- [vllm-radiance](https://github.com/magiccodingman/vllm-radiance) : a vLLM inference-server image for the *AMD Radeon AI PRO R9700*.
