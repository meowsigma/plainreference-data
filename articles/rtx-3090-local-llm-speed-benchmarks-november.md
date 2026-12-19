# RTX 3090 Local LLM Benchmarks: Qwen3.8-Flash-Next on Strata (Nov 2026)

> 36 measured RTX 3090 decode runs of Qwen3.8-Flash-Next-FP4-Local-QAD on Strata (75.3-94.0 tok/s) with downloadable CSV and SHA-256 manifest.

Published: 2026-11-16 · Updated: 2026-12-19
Fact-checked against sources: 2026-12-19
Tags: local-ai, llms
Canonical: https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

One RTX 3090 workstation recorded 75.3–94.0 generated tokens per second across 36 short-prompt measurements of Qwen3.8-Flash-Next-FP4-Local-QAD on November 4, 2026. Two Strata settings together increased mean decode speed on both prompts in each of three adjacent control/comparison pairs. This dataset is the site's editor's own original measurement set, self-reported from his own workstation, not manufacturer benchmarks or estimates.

The result is deliberately narrow: one model, one locally patched engine, one workstation and two writing prompts. It is not a ranking of local models, and it does not mean every RTX 3090 will deliver the same speed. The [downloadable CSV](https://plainreference.com/data/rtx3090-local-llm-benchmarks-2026-11.csv) contains the individual measured rates rather than just the fastest result.

## Key results: the same model with two settings changed

All rows below use the same Qwen model and native NVFP4 expert format. The dataset records the control arm with `STRATA_ADAPT_NOWAIT=0`; the comparison arm set `STRATA_ADAPT_NOWAIT=1` and added `--mtp-hnorm stream`. Both settings are documented in Strata's public docs (docs/DETAILS.md); the dataset records them by name. Both changes were applied together; this comparison cannot assign the improvement to either setting individually.

Each table entry is the arithmetic mean of three recorded requests for that prompt, rounded to one decimal place. Each request generated 900 tokens. A, B and C identify three consecutive paired engine starts (the CSV notes carry each arm's `engine_start_utc`, starting 09:26:04 and ending 09:41:51 UTC on November 4), not three different models.

| Pair | Configuration | SQLite prompt mean, tok/s | File-sync prompt mean, tok/s |
|---|---|---:|---:|
| A | Control | 84.2 | 81.2 |
| A | NOWAIT + streamed MTP normalization | 92.4 | 86.3 |
| B | Control | 83.9 | 77.5 |
| B | NOWAIT + streamed MTP normalization | 90.9 | 85.5 |
| C | Control | 87.1 | 77.9 |
| C | NOWAIT + streamed MTP normalization | 91.0 | 84.9 |

Calculated from the unrounded means, the SQLite prompt improved by 9.7%, 8.3% and 4.4% in pairs A, B and C. The file-sync prompt improved by 6.2%, 10.3% and 9.0%. All six prompt-level paired comparisons favored the changed configuration, but their size varied.

There was variation in the controls too: across the three control starts, the SQLite control means were 84.2, 83.9 and 87.1 tok/s. Comparing an isolated best run with a control from another round would hide that drift. The table preserves adjacent pairs instead of combining unrelated historical numbers into a single speedup claim.

## Methodology and hardware

The CSV notes record the machine as a Dell Precision 5820 with one NVIDIA GeForce RTX 3090 with 24 GB of VRAM, an Intel Xeon W-2255 (`cpu_cores=10`, `cpu_threads=20`), and 128 GB of DDR4 memory. This is hybrid inference: GPU memory is not the only memory supporting the model. The dataset notes record an expert arena read through host-memory file cache and an expert cache of 5,773 slots in 14.87 GiB of VRAM. These results must not be read as proof that the entire model fits inside a 24 GB card.

The recorded model identifier was `Qwen3.8-Flash-Next-FP4-Local-QAD`. The model identifier corresponds to NVIDIA's `Qwen3.8-Flash-Next-FP4-Local` checkpoint apart from a trailing `-QAD` suffix, matching the card's abbreviation for quantization-aware distillation. NVIDIA describes that checkpoint as quantized using quantization-aware distillation. The local deployment used a converted Strata native expert pack and GGUF dense tensors, not NVIDIA's documented vLLM container deployment. Its throughput therefore says nothing about vLLM speed on this card.

The dataset records the engine version verbatim as `0.1.52 (app 0.2.7; local VNNI gate patch)`, an editor-recorded build string. The dataset notes record the NVFP4 expert rows running on 512-bit VNNI lanes. That local modification is part of the tested configuration; these are not results for an untouched upstream binary.

The CSV notes record a 262,144-token configured capacity with FP16 KV, 32,768 resident KV cells (`kv_resident=32768`), `spec=4`, `spec_min_p=0.5` and automatic expert caching. All rows carry identical projection-vector arguments in the CSV notes (a scaled experimental-speed-projection vector, layers 4-44, project mode). The manifest's comparability statement records that the editor holds the six retained per-arm launch configurations to be identical apart from the comparison arm's changed settings. This article does not claim a stock model-and-engine setup or assess the quality effects of those retained settings.

The CSV notes record temperature zero, low reasoning effort, non-streaming responses and a random hex nonce in the system message (`system_nonce=random-hex`), with four 256-token warmup requests per engine start, three repetitions of each measured prompt (`reps_per_prompt=3`) and zero reused prompt tokens.

The two workloads asked for:

- A detailed engineering explanation of a crash-safe SQLite job queue, covering transactions, leases, idempotency, retries and recovery, with Python-style pseudocode.
- A detailed Python design review of a file synchronization tool, covering content-hash caching, atomic rename, conflicts, retries and failure recovery.

Although the requests asked for detailed writing, the measured completions were capped at 900 tokens and ended at that cap. These are fixed-length throughput samples, not evidence that the generated designs were complete or correct.

## What tokens per second means here

A tokenizer splits text into tokens: numbered items from a fixed vocabulary, and the model processes those. Decode speed describes how quickly the engine generates output tokens after processing the prompt. The CSV's `decode_tokens_per_second` values come directly from the recorded native timing field `predicted_per_second`, cross-checked against the corresponding engine log entries.

These are not rates calculated from streaming chunks, browser rendering or total request wall time. A user-visible answer also involves prompt processing and serving overhead, so decode speed alone is not an answer-latency measurement.

In the CSV, `context_tokens` means the actual input prompt size, recorded as native-log-measured (`context_tokens_source=native-log-measured-prompt-size`): **97–108 tokens** in this subset. The separately recorded configured capacity was 262,144 tokens. Keeping those concepts apart matters: allocating a large context window does not mean a short request exercised that depth.

## Dataset provenance and scope

The dataset contains **36 individual decode measurements**, dated from the `engine_start_utc` notes of November 4, 2026. Public record labels such as `R10-CTL-A:perf0-r0` identify the round, arm, prompt and repetition without exposing machine addresses or private storage locations. The editor states that the underlying result records, saved launch configurations and matching engine logs are retained; a manifest of their paths, sizes and SHA-256 digests is published at [/data/rtx3090-benchmark-manifest-2026-11.json](https://plainreference.com/data/rtx3090-benchmark-manifest-2026-11.json).

The CSV notes preserve the completion budget, configured capacity, arm settings, record label, the full measured prompt texts, the request parameters, warmup and repetition counts, engine-start times and the cache and VNNI lane facts. The table above is calculated from those rows; it adds no synthetic throughput samples. Prefill rates and peak VRAM usage are not included in this release because they are not the selected measurement question. The dataset is a documented subset of an existing tuning round, not an exhaustive archive of every model attempted on the workstation.

The dataset notes record an earlier CPU (`cpu_previous=Intel-Xeon-W-2123`) on this workstation before the current Intel Xeon W-2255, with those measurements excluded (`cpu_previous_measurements_excluded=true`) as historical results, not comparable current-machine controls. Failed post-upgrade candidate launches with no generated tokens are also excluded rather than represented as zero-throughput model benchmarks.

## Limitations and the useful takeaway

This is one machine and one dated tuning round, with three repetitions per prompt per engine start. Those repeats support reporting variability within this small comparison, not population-level confidence intervals or a universal hardware ranking. The CSV notes record pair order as control then comparison (`pair_order=control-then-comparison`), rather than randomized, so time-dependent drift remains a limitation.

The prompts are short, single-request writing tasks. These data do not establish long-context generation speed, concurrent serving capacity, tool-call reliability, reasoning quality, energy efficiency or equivalence to a higher-precision checkpoint. No fidelity conclusion follows from a higher decode rate.

The useful finding is that the recorded two-setting combination repeatedly improved this particular deployment's short-prompt decode speed. The equally useful caution is that the same hardware and model produced different rates across prompts and starts. A reproducible speed claim needs the model format, actual prompt depth, engine identity and repeat structure—not just the GPU name. For how this same workstation is monitored 24/7 with scheduled probes, see [what an AI agent reliability runbook covers](https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/), and for connecting a local model to external tools, see [the plain explanation of MCP](https://plainreference.com/articles/what-is-model-context-protocol-mcp/).

## Machine-readable data

- [rtx3090-local-llm-benchmarks-2026-11.csv](https://plainreference.com/data/rtx3090-local-llm-benchmarks-2026-11.csv) (text/csv, 36 rows, 57872 bytes, sha256:f5047e138b439a811ffcb956ea359e6fb212178685217c50960a470cc6c05ede)
- [rtx3090-benchmark-manifest-2026-11.json](https://plainreference.com/data/rtx3090-benchmark-manifest-2026-11.json) (application/json, 4360 bytes, sha256:7b6971800b1731a1e7d0f0950ce831220e1dd4a436cae4047af6e2117da443e0)

## Sources

1. [PlainReference original RTX 3090 benchmark dataset, November 2026](https://plainreference.com/data/rtx3090-local-llm-benchmarks-2026-11.csv)
2. [Strata project repository (Niko1221/Strata, third-party project)](https://github.com/Niko1221/Strata)
3. [NVIDIA Qwen3.8-Flash-Next-FP4-Local model card](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-FP4-Local)

## Cite this page

PlainReference. "RTX 3090 Local LLM Benchmarks: Qwen3.8-Flash-Next on Strata (Nov 2026)." Published 2026-11-16, updated 2026-12-19. https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/
