---
title: Qwen models
created: 2026-12-28, 10:41:43
modified: 2026-12-29, 21:12:16
---

# Qwen models

- [HyperQwen](https://github.com/syv-ai/HyperQwen) : Serve large Qwen models fast on GPUs you actually own.
## Qwen 4 35B A3B

> Running the [Qwen 4 35B A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) model

- [Official FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)
- [Unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
- [vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B?hardware=dgx_spark_gb10&frontend=rust)
- [SGLang recipe](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B#hw=dgx-spark&variant=35b-a3b&quant=nvfp4&strategy=mtp)
- [aktor-lab's recipe](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) with Basalt.
- [Mia's recipe](https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark) with Tensorfold.
- [myllmbox's recipe](https://github.com/myllmbox/qwen4-35B-A3B-recipe) with a custom vLLM supporting an NVFP4 KV cache on a DGX spark.
- [picom-codenv's recipe](https://github.com/picom-codenv/qwen4-35b-dgx-spark-sglang) : with SGLang and an NVFP4 KV cache (fp4_e4m3_block16) on a DGX spark.
- [seppia](https://github.com/sfumato-ai/seppia) : Bare-metal C++20/CUDA LLM inference for Qwen4-35B-A3B & Inkling-2-Mini.

## Qwen 3.8 27B

> Running the [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) model

- [HyperQwen](https://github.com/syv-ai/HyperQwen) : Qwen3.8-27B on a single 24 GB card with vLLM.
- [MiaAI-Lab](https://github.com/MiaAI-Lab/Qwen3.8-27B-16gb-NVIDIA-GPUs-one-click-install) for one 16-24 GB GPU using the EXL3 quantization format.
- [MiaAI-Lab (DGX Spark)](https://github.com/MiaAI-Lab/Qwen3.8-27B-SGLang-DGX-Spark) on one DGX Spark.
- [ninfer](https://github.com/Neroued/ninfer), a C++/CUDA inference engine for explicitly registered Qwen checkpoints on a *single NVIDIA GeForce RTX 5090*.
- [ninfer-3090](https://github.com/Don-Chad/ninfer-3090) : an `ninfer` fork for RTX 3090.
- [ninfer-4090](https://github.com/sergiuszm/ninfer-4090) : an `ninfer-3090` fork for RTX 4090.
- [MegaCapybara](https://github.com/perkel666/MegaCapybara) : a fast inference engine for *Qwen3.8-27B* on the *NVIDIA RTX 5090*.

Running with `llama.cpp` or GGUF-compatible engines:

- [ISTA: GSQ-RCO](https://huggingface.co/ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF) : small quants of ISTA lab.
- [Swift-1.5-Qwen3.8-27b](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-27B-GGUF) : UkisAI's reasoning-efficient derivative of Qwen3.8-27B.
- [Unsloth Qwen3.8-27b](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)

## Qwen 3.8 flash next

> Running the [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) model

- [Unsloth Q38FN](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF)

### On discrete GPU with a large system RAM

- [adamant](https://github.com/nixcat-dev/adamant) : Qwen3.8-Flash-Next on *4090/3090*.
- [Basalt](https://github.com/jesdga95/basalt) : Qwen3.8-Flash-Next on *5090*.
- [PolyStrata](https://github.com/VecSzn/PolyStrata) : supports various MoE models.
- [Strata](https://github.com/Niko1221/Strata) : runs Qwen3.8-Flash-Next and DeepSeekV4.1-Flash-1017 from 12GB+ VRAM with smart expert caching.

### On one DGX spark

- [MiaAI's recipe](https://github.com/MiaAI-Lab/Qwen3.8-Flash-Next-Single-DGX-Spark-TensorFold)
- [blazux's recipe](https://github.com/blazux/qwen3.8-Flash-DGX)
- [myllmbox's recipe](https://github.com/myllmbox/qwen38-flash-next-recipe)
- [salient data's recipe](https://github.com/salient-data/qwen38-next-dgx-recipe)
- [devopsfortunato's recipe](https://github.com/devopsfortunato/Qwen3.8-Flash-Next-FP4-Local-DGX-Spark)

### Others

- [colab-qwen38-g4](https://github.com/mizorewww/colab-qwen38-g4) : runs Q38FN on a Google Colab G4 GPU (96 GB VRAM).
