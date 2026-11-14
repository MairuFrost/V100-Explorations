# V100 Explorations

Findings from testing Tesla V100 32GB PCIe cards.

These are pre-fine-tuning results, not best results, posted as-is before any fine tuning is done. Numbers are only what was actually measured on the hardware below, or clearly marked as other people's reported V100 numbers.

## Hardware

| Item | Value |
| --- | --- |
| Host | Bigga, Proxmox 9.1.1, Ryzen 9 5950X |
| GPUs | 2x Tesla V100 32GB PCIe |
| PCIe | One card at x4, one at x16, Oct 31, 03:20 check |
| Bandwidth | 900 GB/s per card, 1,800 GB/s aggregate, split, not one shared pool |

## Driver and Kernel

| Test | Driver | Kernel | Other |
| --- | --- | --- | --- |
| Oct 23, Glimmer and Qwen Q4 MTP | 535.274.02 | 6.14.11-9-pve | CUDA toolkit 12.4.1, gcc-12, llama.cpp build 11842, GGML\_CUDA\_GRAPHS=OFF |
| Oct 28, power bench | 535.274.02 | 6.14.11-9-pve | Before the driver upgrade that same day |
| Oct 28, driver upgrade | 580.159.03 | 6.14.11-9-pve | \~16:38 PDT, survived reboot, last Volta-supported branch |
| Oct 30-31, Q4 production and Q6 | 580.159.03 | Last known 6.14.11-9-pve | No kernel change recorded Oct 29-31 |

## LLM Decode Power

Measured Oct 28, 2026, driver 535.274.02, kernel 6.14.11-9-pve.

| State | Power |
| --- | --- |
| Idle | \~40W per card |
| LLM decode | \~120W per card |

| Power Cap | Decode | Change |
| --- | --- | --- |
| 250W | \~50.0 tok/s | - |
| 200W | \~50.4 tok/s | \~0% loss |
| 150W | \~47.5 tok/s | -5% |
| 100W | \~42.3 tok/s | -15% |

Caps barely hurt decode, because decode sits well below cap. Cards were returned to 250W after the bench.

## Image and Video Generation Power

Measured Nov 14, 2026, on MiniMax H3 video generation (setup in the H3 section below).

Same 39-frame clip, PDMD 4-step, single GPU, fp16-fix patch active. All four caps ran clean, no failures, no OOMs, outputs verified identical (same file size, 187,200 bytes).

| Power Cap | Total Time | Change |
| --- | --- | --- |
| 250W | 160.0 s | - |
| 200W | 160.0 s | 0% slower |
| 150W | 160.0 s | 0% slower |
| 100W | 180.0 s | 12.5% slower |

H3 draws \~67–87W average with brief spikes, so the 200W and 150W caps never bind. Cards were returned to 250W after the bench.

39-frame clip only; longer clips untested.

No sustained GPU power numbers were taken during the Wan tea test Oct 31, 2026, either.

## MiniMax H3 Video Generation

| Item | Value |
| --- | --- |
| ComfyUI | 0.35.2, PyTorch 2.10.0+cu128, driver 580 |
| Weights | H3 INT8 ConvRot, \~20GB |
| Render | 864x480, 24fps, 20 steps, seed 424242, rainy-alley clip |
| Clip sizes | 39 frames = 1.625 s, 192 frames = 8 s |
| License | MiniMax H3 Community License; local use under a Student/Personal authorization, commercial license not yet filed |

### MultiStream (multi-GPU split), Nov 13

ComfyUI-H3-MultiStream, ComfyUI upgraded 0.31.1 to 0.35.2 for it. PyTorch kept at 2.10.0+cu128 (newer drops sm_70).

| Clip | Single GPU | Split (2 GPUs) | Speedup |
| --- | --- | --- | --- |
| 39 frames | 759 s | 506 s | 1.50x, pixel-identical (SSIM 1.0, audio byte-identical) |
| 192 frames, LLMs off | 3,840.2 s (64:00) | 2,000.1 s (33:20) | 1.92x, pixel-identical (SSIM 1.0, audio MD5 identical) |

192-frame runs OOM'd with the LLMs loaded; retest ran with LLMs off.

### PDMD 4-step LoRA, Nov 14

PDMD (Projected Distribution Matching Distillation, ByteDance + UC San Diego, arXiv 2609.35768) — a LoRA trained to do in 4 steps what the base model does in 20. Kijai's `minimax_h3_pdmd_4step_lora_avg_rank_57_bf16.safetensors`, FL2VA only, no Ref2VA version.

| Run | Time | Change |
| --- | --- | --- |
| 20-step baseline, 39 frames | 759 s | - |
| PDMD 4-step, 39 frames | 170.0 s | 4.5x faster |

Audio fine by objective measures (levels, no gaps, no clipping); not judged by ear.

### fp16-fix patch, Nov 14

Amduraznak/minimax-h3-fp16-fix, installed with a snapshot kept (`comfyui-before-fp16fix-20261114`). It forces overflow-prone layers to FP32 while the rest runs on FP16 tensor cores, fixing the slow FP32 fallback H3 uses on pre-BF16 GPUs. Tested only against ComfyUI 0.30.0 by its author; installed here on 0.35.2 with no breakage.

| Run | Time | Change |
| --- | --- | --- |
| PDMD 4-step, 39 frames, no patch | 170.0 s | - |
| PDMD 4-step, 39 frames, patch | 160.0 s | 1.06x total, sampling itself 1.39x faster (9.45 to 6.80 s/it) |

Output differs from the fp32 path (SSIM 0.803, PSNR 22.26 dB) — same scene, no corruption, no black frames, audio fine. Split runs with the patch untested.

### End-to-end community pipeline, Nov 14

PDMD 4-step generation at 864x480, latent upscale 2x, tiled refine, decode — all local, no MiniMax API.

| Item | Value |
| --- | --- |
| Total time, 39 frames | 480.0 s (generation \~170 s, tiled refine \~250 s, VAE decode + save \~60 s) |
| Output | 1728x960, 1.625 s, h264+AAC |
| Audio | Survives intact, identical levels to the 4-step run (audio latent carried through untouched) |
| Peak VRAM during refine | \~30.6/32.7 GB on GPU0 — close to the edge, no OOM |

2D weights don't load in this node (Conv3d-only); bilinear used instead. 3D weights, or LBH's own node pack, would use them.

## V100 Benchmarks, Oct 23 Round-2

Prompt length: 512 tokens. Output length: 128 tokens. Context window: NOT recorded. Context setting didn't get properly set. Can't confirm. Test size: n=1.

| Model / Configuration | Size | Speculation | Prefill (tok/s) | Decode (tok/s) | Notes |
| --- | --- | --- | --- | --- | --- |
| Qwen3.8-35B-A3B distill | 21.7 GB, Q4\_K\_M | Naive | 957 | 119.8 | Fastest on the rig; quality unproven |
| Qwen3.8-35B-A3B distill | 21.7 GB, Q4\_K\_M | MTP | 957 | 175.3 | Peak throughput configuration |
| gpt-oss-20b | MXFP4 | Naive | 2,496 | 142.2 | V100 round-2 bench |
| Gemma 4 31B | Q8\_0 | Naive | 869 | 23.9 | Baseline |
| Gemma 4 31B | Q8\_0 | MTP | 869 | 49.0 | Multi-token prediction |
| Gemma 4 31B | Q8\_0 | DFlash | 869 | 51.0 | Speculative peak |
| Devstral Small 2 24B | Q4 | Naive | 986 | 46.0 | Mid-size baseline |
| Qwen3.8-27B | Q4\_K\_M | Naive | 793 | 35.6 | Rig floor; daily driver baseline |
| Muse Glimmer 30B | Dynamic Q4\_K\_XL | Naive | 900 | 34.9 | Multimodal vision-language model |
| Muse Glimmer 30B | Dynamic Q4\_K\_XL | DFlash | 900 | 36.6 | DFlash n-max 15 |
| Qwen2.5-72B | 44.15 GiB, Q4\_K\_M | Naive | 329 | 15.9 | Fits VRAM pool; lacks an MTP head; temps 60 / 65C |
| Qwen3.8-27B | BF16 | Naive | 221 | 17.8 | Weak Volta BF16 path; Q4 stays |
| Qwen2.5-7B | Q4\_K\_M | Smoke Test Only | 2,925 | 120.3 | V100 smoke run; NOT in regular deployment |

## V100 Smoke Test and Spill Set, Oct 23

Baseline: pp512 / tg128, unless specified. Threads: llama-bench -t 12. Context size: NOT recorded. Context setting didn't get properly set. Can't confirm.

| Model / Configuration | Quant | Speculation | Prefill (tok/s) | Decode (tok/s) | Notes |
| --- | --- | --- | --- | --- | --- |
| gpt-oss-120b | MXFP4 | Naive | 1,241 | 98.4 | 59 GiB weights leave \~4.5 GiB headroom; 32K naive hits OOM |
| gpt-oss-120b | MXFP4 | @8K Prompt | 1,183 | 98.4 | Maintained stability at 8K context baseline |
| GLM-4.5-Air | Q4\_K\_M | Naive | 443 | 57.2 | Standard prompt depth; 32K context allocation fails |
| GLM-4.5-Air | Q4\_K\_M | @8K Prompt | 401 | 57.2 | Performance drops under extended prefill loading |
| Qwen3.8-Flash-Next | Q4\_K\_M | Crippled Config | 7.08 | 4.21 | Manual -ngl 26, 26/48 resident layers; no MTP; naive -ngl 999 OOMs |

## Long-Context Ladder, Oct 23-24

Engine parameters: ubatch 128. Configuration state: spilled / degraded configs, not comparable to full-GPU pp512 numbers above. Format: Prefill / Decode.

| Model | Quant and Cache Layout | 32K Prompt | 64K Prompt | 128K Prompt | Notes |
| --- | --- | --- | --- | --- | --- |
| gpt-oss-120b | MXFP4, 59 GiB, 32 layers on GPU, KV q8\_0 | 66.0 / 44.5 | 64.3 / 44.6 | 62.1 / 43.9 | Generation essentially flat; reached native 128K across 2 cards |
| GLM-4.5-Air | Q4\_K\_M weights, 41 layers on GPU, KV q8\_0 | 41.5 / 17.8 | 38.9 / 17.7 | 23.6 / 12.4 | Fades severely at 128K; required down-stepping to degraded KV q4\_0 layout at 37 layers |

## Qwen3.8-27B, Detailed Tests

### Q4\_K\_M, Oct 23 MTP Test

| Item | Value |
| --- | --- |
| Hardware | 2x V100 32GB |
| Driver / Kernel | 535.274.02, 6.14.11-9-pve, CUDA toolkit 12.4.1, llama.cpp build 11842 |
| Prompt | Same greedy code prompt, 256 tokens |
| Baseline, no speculation | 35.3 tok/s generation, matches llama-bench 35.6 |
| Draft-MTP, draft-n-max 5 | 60.7 tok/s generation |
| Single-card, same test | MTP 58.7 tok/s, baseline 34.6 tok/s |
| Notes | 2-card layer split neither helps nor hurts decode at this size; outputs byte-identical |

### Q4\_K\_M, Production Model, Oct 30

| Item | Value |
| --- | --- |
| Hardware | 2x V100 32GB, Bigga |
| Driver / Kernel | 580.159.03, kernel last known 6.14.11-9-pve |
| Engine | llama-server |
| Context | 32768 |
| Speculation | MTP |
| Decode | 65.6 tok/s |
| Prefill | Not recorded separately for this production run |

### Q6\_K, Oct 31

| Item | Value |
| --- | --- |
| Model | Qwen3.8-27B-Uncensored-Q6\_K.gguf, 21GB |
| Hardware | 2x V100 32GB |
| Driver / Kernel | 580.159.03, kernel last known 6.14.11-9-pve |
| Context | 32768 for the bench, 131072 in live llama-swap config |
| Live Config | draft-MTP n-max 2, q4\_0 KV, layer split |

| Bench | Decode (tok/s) | Acceptance |
| --- | --- | --- |
| draft1 | 46.09 | 82.8% |
| draft2 | 56.00 | Winner |
| draft3 | 42.23 | - |
| no-spec | 29.66 | - |

| Live draft2 | Value |
| --- | --- |
| Decode | 53.96 tok/s generation |
| Prefill / Prompt | 75.6 tok/s prompt, 162 predicted |
| Draft / Accepted | 128 / 98 = 76.6% |
| VRAM | 19,220 + 16,728 MiB, \~36GB total |

| First load, before -sm layer -mg 1 | Value |
| --- | --- |
| Decode | 44.37 tok/s generation |
| Prefill / Prompt | 75.5 tok/s prompt |
| Draft / Accepted | 96 / 52 = 54.2% |

## Glimmer 30B

| Item | Value |
| --- | --- |
| Model | Muse-Glimmer-30B, Q4\_K\_M + KQuant Dynamic + mmproj |
| Hardware | Bigga V100s |
| Driver / Kernel | 535.274.02, 6.14.11-9-pve, at that date |
| Bench | 34.9 tok/s, 36.6 tok/s with DFlash |
| Prefill, pp512 | 900 tok/s |
| Later Note, Oct 30 | \~34 tok/s, slower, with a reasoning trap / null-content at low max\_tokens that harms simple side tasks like titles and compression |

## Verified Context and Live Production Targets

| Item | Value |
| --- | --- |
| Context Floor Directive, Oct 23 | 64K minimum useful, 32K absolute acceptable floor, 128K+ preferred; configured window length is not proof of effective recall |
| Production 27B Server, Oct 23 | 65.6 tok/s verified via API at server context 32768 with MTP draft n-max 3 |
| Qwen / Glimmer Llama-Swap, Oct 31 | Successfully scaled context from -c 32768 up to -c 131072 utilizing a q4\_0 KV cache; GPU 27,578 + 26,750 MiB, \~54.3 GiB total, fitting inside the 2x 32GB VRAM array |

## Other People's V100 Work

Do not copy or attribute these numbers as native hardware measurements. They represent independent external developer implementations on V100 hardware.

| Project | Architecture | Model | Reported Speed | Source |
| --- | --- | --- | --- | --- |
| ReVolta | vLLM-based server for 4x Tesla V100 SM70 | Qwen3.8 Flash-Next AWQ / NVFP4, 512K context, MTP or DFlash2 | DFlash2 201 tok/s English code vs 163 tok/s MTP4, 1.23x | https://github.com/Leonccaa/ReVolta |
| sFNX, by johnfink8 | Custom CUDA engine, MIT, PCIe Gen3, no NVLink, custom CUDA-graph ring instead of NCCL | Qwen3.8 Flash-Next, 3x V100 32GB | 382 tok/s reported, 367-382 code-edit, 200-229 new code, 139 prose at temp 1.0 | Link to be added from the author's repo directly, not guessed here |
| llama.cpp | Primary engine for llama-swap | Qwen3.8-27B and Glimmer | Used for the Q6 bench above | Upstream llama.cpp repo |

## Current Status

| Item | Status |
| --- | --- |
| Qwen Q4 Production Node | Live at 65.6 tok/s |
| Qwen Q6 Speculative Branch | Live at 53.96 tok/s via draft2 |
| Video / Image Power | Measured Nov 14, 2026, see H3 power table above |
| H3 Video Pipeline | Local only, PDMD 4-step + latent upscale + refine, 1728x960 in 480 s, no MiniMax API needed |
| H3 fp16-fix Patch | Installed Nov 14, snapshot kept, split runs untested |

## Attribution

When reusing a fork, driver, kernel, or model from above, link the original repo and author; do not copy their numbers as if they were measured here. Numbers here are labeled measured above; theirs are labeled reported / vendor.
