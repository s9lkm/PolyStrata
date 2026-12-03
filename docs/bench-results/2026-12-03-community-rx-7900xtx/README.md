# Radeon RX 7900 XTX (gfx1100): Qwen3.8-Flash-Next Q2_0 tuned, and Inkling 2 Mini with a DSpark drafter (2026-12-03)

One machine, one session, same prompts, temperature 0 where noted. Everything here is one machine; see "Not tested".

## Rig

- Ryzen 5 9600X (6 cores / 12 threads, Zen 5, AVX-512), Radeon RX 7900 XTX 24 GB (gfx1100, RDNA3, discrete), 30 GiB
  DDR5, CachyOS, kernel 7.3.7-1-cachyos. The desktop composites on the card's Radeon 610M iGPU sibling (gfx1036); the
  dGPU serves only inference during the runs.
- PolyStrata 0.2.20 (ROCm/HIP engine compiled for gfx1100 by `setup.sh`). All serving through the OpenAI-compatible
  HTTP endpoint on localhost; tok/s taken from server-reported rates and wall time.

## Models

- **Qwen3.8-Flash-Next GSQ-RCO Q2_0** (ISTA-DASLab, two GGUF shards, 66.4 GB total), revision as shipped by the
  0.2.20 installer, MTP draft layer from `tools/mtp_fetch.py` (+5.2 GB), int8 prompt path default, q4_0 KV,
  131072 context.
- **Inkling 2 Mini UD-Q4_K_XL** (unsloth), 17.6 GB, HF pin `ea0c79b2`, 65536 context. Drafter: DSpark
  `Old_Support/dspark-Inkling-2-Mini-Q8_0.gguf` (402 MB; see the generation note below). All 3,072 experts resident
  in VRAM (14.7 GiB); vision on the CPU.

## Speed (short prompts and 10K/24K depth, one sample per cell)

Decode tok/s:

| arm | model | short | 10K depth | 24K depth |
| --- | --- | ---: | ---: | ---: |
| `strata` + MTP (tuned) | Flash Next Q2_0 | 81–133 | 84.8–91.3 | not measured |
| `poly`, no drafter | Inkling 2 Mini | 87.6 | 80.2 | 80.2 |
| `poly` + DSpark drafter | Inkling 2 Mini | 91.5 | **126.9** | **137.3** |

Prefill tok/s (fresh prompts, server-reported prompt rate):

| arm | 10K | 24K |
| --- | ---: | ---: |
| `strata` + MTP (tuned), Flash Next Q2_0 | 2,112–2,301 | ~2,200 (proj.) |
| `poly` + DSpark, Inkling 2 Mini | 2,026 | 1,508 |
| `poly` no drafter, Inkling 2 Mini | 1,549 | **426** (the recurrent-arch depth cliff) |

Draft acceptance for Inkling + DSpark rose with depth: 46% on short replies, 70% at 10K, 81% at 24K.

## Notes

- **Drafter-file generation matters on 0.2.20**: the current top-level HF DSpark files carry
  `dflash.dspark.markov_rank` and are rejected (`not a DSpark drafter of this model`); the working file is the
  `Old_Support/` generation. A future engine update may accept `markov_rank`.
- `strata-poly` models have **no `--calibrate` support** (the installer says so): hand-applied config is the final
  state for inkling/minicpmv-class models.
- The Inkling no-drafter 24K prefill collapse (426 tok/s against CUDA's ~3,100 on the same depth) belongs to the
  recurrent lookback arch on HIP, not to configuration; the DSpark drafter recovers the decode side (+58–71% at
  depth) but does not touch prefill.

## vs the public rows (COMMUNITY_BENCHMARKS.md)

- Flash Next Q2_0 vs the RX 7600 XT 16 GB row (22.1/11.3 chat, 169–187 prefill, IQ3_S+Q2_0, Windows/HIP): this card
  does 81–133 chat and 2,112–2,301 prefill — the 24 GB card plus the tuned hybrid config (q4_0 KV so the expert
  cache survives 128K, calibration, vision on CPU) is worth 3.5–6× decode and ~12× prefill.
- Inkling 2 Mini UD-Q4_K_XL vs the RX 7900 XTX row (PR #214, 42.9–47.8 tok/s after 8K–30K, 547 prefill at 16K): this
  session measured 2–2.9× decode (126.9–137.3 at depth) and ~3–4× prefill on the same card.

## Not tested

- Inkling contexts past 64K; KL divergence of any switch; concurrency beyond one request; Flash Next decode at
  exactly 24K depth on this config; a same-card llama.cpp arm for these two models (measured in a separate session
  on other models only).
