# LLM Quantization Formats Compared: GGUF, AWQ, EXL2 and NVFP4

> How GGUF, AWQ, EXL2 and NVFP4 differ as of December 2026: containers, bits per weight, block scaling, engine support and hardware.

Published: 2026-12-26
Fact-checked against sources: 2026-12-26
Tags: local-ai, llms
Canonical: https://plainreference.com/articles/llm-quantization-formats-compared/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

GGUF containers can hold reduced-precision weights, AWQ is a 4-bit weight method for LLM checkpoints, EXL2 is ExLlama's bits-per-weight family for consumer GPUs, and NVFP4 is a 4-bit floating-point dtype designed for NVIDIA Blackwell. Each was built for a different engine or hardware family, so as of December 2026 the right pick depends on where the model will run.

## What quantization actually changes

A full-precision weight might use 16 bits (FP16 or BF16); a quantized version stores a smaller integer or floating-point value, plus enough scale information to reconstruct the original value approximately. Two things vary between formats: the container or dtype that holds the weights, and the quantization scheme that decides how many bits each weight gets and how scales are shared.

GGUF separates those concerns. The container stores tensors and key-value metadata, while the quantization type inside it says how weights were encoded. By contrast, AWQ is a method for producing 4-bit weight checkpoints, EXL2 is a bits-per-weight checkpoint family consumed by ExLlama, and NVFP4 is a specific 4-bit floating-point dtype with its own block-scaling rules.

## GGUF: llama.cpp's container and its quant ladder

The GGUF specification describes a binary file format for storing models for inference with GGML and executors based on GGML. Unlike older formats that stored hyperparameters as untyped lists, GGUF uses a key-value metadata structure so metadata can be added without breaking compatibility with existing models. Its naming convention is `[<Sidecar>]<BaseName><SizeLabel><FineTune><Version><Encoding><Type><Shard>.gguf`, where the encoding component can name a quantization scheme such as `Q4_0`.

The llama.cpp `llama-quantize` tool takes a GGUF input, typically in a high-precision format such as F32 or BF16, and converts it to a quantized GGUF. The README says the process can introduce accuracy loss, usually measured in perplexity and/or Kullback-Leibler divergence, and that this can be minimized by using a suitable importance matrix (`imatrix`) file. A documented example quantizes to `Q4_K_M`:

```bash
./build/bin/llama-quantize gemma-4-E2B-it-bf16.gguf gemma-4-E2B-it-Q4_K_M.gguf Q4_K_M
```

Useful options include `--imatrix` to supply an importance matrix, `--target-bpw` to choose quantization types for a target bits-per-weight average, and `--pure` to quantize every quantizable tensor to the same type. The README also defines ternary formats: `TQ1_0` uses 256 weights per block in 54 bytes at 1.6875 bits per weight, while `PTQ1_0` uses 128 weights per block in 28 bytes at 1.75 bits per weight.

Hugging Face's GGUF page lists the available quantization types and their costs. Legacy types include `Q4_0` and `Q8_0`, each using blocks of 32 weights with round-to-nearest integers and a block scale. K-quants use super-blocks and finer scales; the page gives `Q6_K` at 6.5625 bits per weight. The IQ types combine super-block scales with an importance matrix, and the page lists `IQ4_XS` at 4.25 bits per weight, `IQ2_XS` at 2.31, `IQ1_S` at 1.56 and `IQ1_M` at 1.75. It also names `MXFP4` as 4-bit microscaling block floating point and `TQ1_0`/`TQ2_0` as ternary quantization.

For readers choosing a runtime, that same GGUF page lists usage with llama.cpp, LM Studio, GPT4All and Ollama. vLLM's hardware compatibility table includes a GGUF row, marked supported on Volta, Turing, Ampere, Ada and Hopper NVIDIA GPUs and AMD GPUs, but not Intel GPUs, x86 CPUs or Arm CPUs.

## AWQ: activation-aware 4-bit weight quantization

AWQ stands for Activation-aware Weight Quantization. Hugging Face's Transformers documentation describes it as preserving a small fraction of the weights that are important for LLM performance, compressing a model to 4 bits with minimal performance degradation. Its page names several libraries that implement AWQ, such as llm-awq, autoawq and optimum-intel, and says Transformers supports loading AWQ models. It also notes that ExLlamaV2 kernels support faster prefill and decoding, and shows a command for installing autoawq with ExLlamaV2 support.

The llm-awq README describes the method as efficient and accurate low-bit weight quantization (INT3/4) for LLMs, supporting instruction-tuned models and multimodal language models. It advertises a pre-computed AWQ model zoo, memory-efficient 4-bit linear layers in PyTorch, and CUDA kernels for fast inference across context and decoding stages. Its TinyChat benchmark figures list W4A16 inference on a RTX 4090 at 2.7x faster than FP16 for LLaMA-3-8b and 2.9x faster than FP16 on Jetson Orin. The README also records integrations with Hugging Face Transformers, NVIDIA TensorRT-LLM, Amazon SageMaker containers and Google Vertex AI.

In vLLM, AutoAWQ appears in the list of supported quantization formats. The vLLM hardware table marks AWQ supported on Turing, Ampere, Ada and Hopper NVIDIA GPUs, Intel GPUs and x86 CPUs, and not on Volta, AMD GPUs or Arm CPUs.

## EXL2: bits-per-weight quantization for ExLlama on consumer GPUs

EXL2 belongs to ExLlamaV2, an inference library for running local LLMs on modern consumer GPUs. The official recommended backend server for ExLlamaV2 is TabbyAPI, which provides an OpenAI-compatible API. The ExLlamaV2 README is explicit that the project is archived for now and development continues on ExLlamaV3.

EXL2 checkpoints are specified by bits per weight rather than fixed integer bit widths. The ExLlamaV2 README's performance table gives concrete examples across that range: CodeLlama at EXL2 4.0 bpw on a 34B model, Llama 2 at EXL2 2.5 bpw on a 70B model, Llama 2 at EXL2 3.0, 4.0 and 5.0 bpw, and TinyLlama at EXL2 3.0 and 4.0 bpw. That is why ExLlama users talk in bpw targets instead of naming a single quantization type.

ExLlamaV3 continues the line with EXL3 quantization, described in its README as a streamlined variant of QTIP from Cornell RelaxML, aiming to make state-of-the-art quantization available to users on consumer hardware. ExLlamaV3 supports NVIDIA GPUs with CUDA and AMD GPUs with ROCm, advertises flexible quantization and parallel inference, and adds 2 to 8 bit cache quantization. EXL2 is therefore its own checkpoint format in the ExLlama line, while GGUF is the container format that Hugging Face's GGUF page documents for use with llama.cpp, Ollama and others.

## NVFP4: Blackwell's 4-bit floating point format

NVIDIA's technical blog introduces NVFP4 as a 4-bit floating point format built for the Blackwell GPU architecture. Like other FP4 values it uses E2M1 encoding, meaning 4 bits comprising 1 sign bit, 2 exponent bits and 1 mantissa bit. What separates NVFP4 is its scaling: it applies a fine-grained E4M3 FP8 scale to each 16-value micro-block and a second-level FP32 scalar per tensor.

NVIDIA states that this two-level micro-block strategy achieves 1% or less accuracy degradation versus FP8 on DeepSeek-R1-0528 benchmarks, and cuts memory footprint by approximately 3.5x relative to FP16 and 1.8x relative to FP8. The blog adds that Blackwell and Blackwell Ultra GPUs deliver up to 25x and 50x energy efficiency gains per token respectively over an H100 Tensor Core baseline when running NVFP4 workloads. It says models can be quantized to NVFP4 with TensorRT Model Optimizer and deployed on NVIDIA TensorRT-LLM or vLLM, with prequantized checkpoints such as DeepSeek-R1-0528-FP4 available on Hugging Face.

NVIDIA's comparison table distinguishes NVFP4 from MXFP4: MXFP4 uses a shared power-of-two scale per 32-value block, whereas NVFP4 uses a shared FP8 scale per 16-value block.

vLLM's documentation treats NVFP4 as a weight and activation scheme, for example NVFP4 W4A4. It says compressed-tensors NVFP4 checkpoints with a QuIP-style Hadamard input transform run on the Humming backend by default on compute capability 10.0 and newer. When activation kernels for a requested scheme are unavailable on the device, vLLM by default falls back to a weight-only kernel such as Marlin, Humming or the CPU W8A16 kernels, keeping the quantized weights but running activations in 16-bit, and logs a warning. Setting `VLLM_STRICT_QUANT_SCHEME=1` forbids that fallback.

## Side-by-side matrix (as of December 2026)

| Format | Container or dtype | Precision examples | Scaling and calibration | Main engine support | Hardware notes |
| --- | --- | --- | --- | --- | --- |
| GGUF | GGML binary `.gguf` with key-value metadata | Legacy Q4_0/Q8_0 with 32-weight blocks; K-quants such as Q6_K at 6.5625 bpw; IQ types from IQ1 to IQ4; TQ1_0 ternary at 1.6875 bpw | Block or super-block scales; optional importance matrix during quantization | llama.cpp, Ollama, LM Studio, GPT4All; also GGUF in vLLM | llama.cpp targets CPUs and GPUs; vLLM's table lists GGUF on Volta through Hopper NVIDIA GPUs and AMD GPUs |
| AWQ | 4-bit integer weight checkpoint, W4A16 | INT3/INT4 weights; 4-bit linear layers | Activation-aware search; weights chosen to protect activations | vLLM AutoAWQ, TensorRT-LLM, Hugging Face Transformers, TinyChat; ExLlamaV2 kernels | vLLM lists AWQ on Turing, Ampere, Ada, Hopper, Intel GPU and x86 CPU |
| EXL2 | ExLlama checkpoint rated in bits per weight | README rows use 2.5, 3.0, 4.0 and 5.0 bpw | Bits-per-weight targets; ExLlamaV2 README does not describe block scales | ExLlamaV2, TabbyAPI; successor ExLlamaV3 uses EXL3 plus 2 to 8 bit cache quantization | ExLlamaV2 targets consumer NVIDIA GPUs; ExLlamaV3 adds AMD ROCm |
| NVFP4 | 4-bit float E2M1 with FP8 E4M3 scales | 4-bit weights; vLLM requests such as NVFP4 W4A4 | FP8 scale per 16-value micro-block plus FP32 scalar per tensor; TensorRT Model Optimizer quantizes | TensorRT-LLM and vLLM | Blackwell and Blackwell Ultra; vLLM Humming defaults on compute capability 10.0+ and older GPUs may fall back to weight-only kernels |

## Choosing by engine and hardware

If the model will run locally on CPU or a mixed CPU and GPU setup, GGUF is the natural container. llama.cpp's quantize tool reads and writes GGUF, and its importance matrix option is the documented way to reduce the accuracy loss that quantization introduces. A scheme such as `Q4_K_M` is a concrete starting point from the llama.cpp README.

If serving a model behind vLLM on NVIDIA GPUs, AWQ and NVFP4 sit in different hardware tiers. AWQ's vLLM kernels span Turing, Ampere, Ada and Hopper, while NVFP4 is tied to Blackwell-class GPUs in the documentation's Humming and compute-capability notes. On hardware where the activation kernels are missing, vLLM's default weight-only fallback changes what actually runs, so the recorded compatibility table matters more than the checkpoint label.

For single-user local inference on consumer graphics cards, the ExLlama line is the one to follow. EXL2 remains what ExLlamaV2 reads, but the ExLlamaV2 repository is archived and development has moved to ExLlamaV3 with EXL3 quantization. Anyone starting fresh should treat EXL2 as a legacy format rather than the newest ExLlama option.

Two cross-reference guides on this site help size the hardware side: the [RTX 3090 local LLM benchmarks](https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/) and the [used RTX 3090 versus a new mid-range GPU comparison](https://plainreference.com/articles/used-rtx-3090-vs-new-mid-range-gpu-for-local-ai/) cover measured local speeds and dated GPU prices. Quantization choice and GPU memory budget should be decided together, because a format that fits a card at one bpw or bit width may still be limited by the engine kernels available on that card.

Finally, keep the container question separate from the accuracy question. GGUF is a file format that can hold several schemes, AWQ and EXL2 produce checkpoints tied to particular loaders, and NVFP4 is a dtype that requires Blackwell-oriented kernels to run in its intended form. The format name alone does not guarantee that a given engine will load the file or run the same precision scheme, so the engine's documented support list is the reliable check.

## Sources

1. [GGUF specification (ggml-org)](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
2. [llama.cpp quantize tool README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
3. [Hugging Face Hub: GGUF](https://huggingface.co/docs/hub/gguf)
4. [vLLM quantization documentation](https://docs.vllm.ai/en/latest/features/quantization/index.html)
5. [Hugging Face Transformers: AWQ quantization](https://huggingface.co/docs/transformers/main/en/quantization/awq)
6. [AWQ: Activation-aware Weight Quantization (llm-awq README)](https://github.com/mit-han-lab/llm-awq)
7. [ExLlamaV2 README](https://github.com/turboderp-org/exllamav2)
8. [ExLlamaV3 README](https://github.com/turboderp-org/exllamav3)
9. [NVIDIA Technical Blog: Introducing NVFP4 for Efficient and Accurate Low-Precision Inference](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)

## Cite this page

PlainReference. "LLM Quantization Formats Compared: GGUF, AWQ, EXL2 and NVFP4." Published 2026-12-26. https://plainreference.com/articles/llm-quantization-formats-compared/
