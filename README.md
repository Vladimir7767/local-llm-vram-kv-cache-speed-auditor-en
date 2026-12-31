# Local LLM VRAM, KV-Cache & Inference Speed Auditor

A zero-dependency, 100% client-side engineering calculator for sizing GPU VRAM, context KV-Cache memory, CPU/RAM layer offloading (`--n-gpu-layers`), and memory-bandwidth-bound token generation speed (`Tokens/sec`) when running local LLMs (Llama, DeepSeek, Qwen, Mistral, Gemma).

**Live Interactive Tool:** https://vladimir7767.github.io/local-llm-vram-kv-cache-speed-auditor-en/

## Why This Tool Exists

Most online VRAM calculators simply multiply model parameter count by quantization bits and ignore **context window KV-Cache growth** and **CUDA/Metal driver overhead**—causing unexpected `Out of Memory (OOM)` crashes when scaling from `4K` to `32K–128K` context windows.

### Key Engineering Features
- **Full Memory Breakdown:** Calculates GGUF/EXL2 model weights (`Q2_K` through `FP16`), GQA context KV-Cache across `FP16`, `Q8_0`, and `Q4_0` precision, and OS/driver VRAM reserve.
- **MoE (Mixture-of-Experts) Throughput Support:** Separates total VRAM footprint from active parameters per token for accurate `Tokens/sec` estimation.
- **Reverse Max-Context Solver:** Computes the maximum safe context window that fits 100% inside your GPU VRAM without triggering slow system RAM offload.
- **Ready-to-Run CLI Flag Generator:** Outputs copy-pasteable `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE`, and `llama.cpp` (`-ngl`, `-fa`, `-ctk`, `-ctv`) commands.
- **Export & Privacy:** 100% browser-based Pure JS (zero tracking, zero server calls) with one-click **Excel (`.csv`)** matrix export and printable **PDF** report.

## Core Engineering Formulas
- `Model_Weights_GB = Params_B * (Quant_Bits / 8) * 1.05`
- `KV_Cache_GB = (Context_Tokens / 1024) * (Params_B * 0.00018) * KV_Quant_Multiplier`
- `Est_Tokens_Per_Sec ≈ (GPU_Memory_Bandwidth_GBs * 0.75) / Active_Weights_GB`

Explore 50+ free engineering, finance, and science calculators at **[IMPERIA Hub](https://vladimir7767.github.io/)**.
