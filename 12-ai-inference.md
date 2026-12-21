# 12 -- AI Inference & LLMs

> The BC-250 is capable of running local AI inference, including large language models (LLMs) and image generation (Stable Diffusion), using the Vulkan compute backend. Its 16 GB unified memory and 24 RDNA 2 CUs make it a viable budget option for local AI workloads.

---

## Overview

### What Works

| Tool | Status | Notes |
|------|--------|-------|
| **llama.cpp (Vulkan)** | Confirmed (elektricM radv.md) | Primary path. Pre-built Vulkan binaries work. Use `-ngl 999`. |
| **llama.cpp (ROCm/HIP)** | Partial (Discord community) | hammercoral achieved 2.5-3x speedup over Vulkan but no guide published. As of May 2026, neoney got partial results. |
| **llama.cpp (RPC/distributed)** | Confirmed (xseol, Discord) | Multi-board via Ethernet. Performance limited by 1GbE. |
| **Ollama (Vulkan)** | Confirmed (Discord community) | Works but lags behind standalone llama.cpp (~56% slower due to vendored old version akandr/bc250). |
| **KoboldCPP** | Confirmed (Discord community) | Uses stablediffusion.cpp / GGML-Vulkan. |
| **LM Studio** | Confirmed, suboptimal (Discord community) | VRAM/system RAM balancing issues on UMA. |
| **Stable Diffusion (stablediffusion.cpp + Vulkan)** | Working | Reported 2x performance vs RX 6600 (ellesardragon, 15/04/2026) |
| **vLLM** | Does not work (Discord community) | Not supported. Use llama.cpp RPC for multi-board. |
| **PyTorch / ComfyUI** | Partial — working via ROCm/HIP (gabriwar, Aug 2026) | Requires custom kernel patches + rocBLAS gfx1013 kernels. See [GabriWar/bc250-rocm-working](https://github.com/GabriWar/bc250-rocm-working) for complete setup guide. Caveats: kernel warm-up required before generating; VRAM OOM on larger batches (gabriwar, Aug 2026). |

### Why Vulkan and Not ROCm

The BC-250 GPU is identified as **gfx1013** (Cyan Skillfish), a hybrid RDNA 1.5 architecture. ROCm does not officially support gfx1013 -- the GPU is absent from AMD's compatibility matrix (ROCm docs). The open-source TheRock project tracks gfx1010/gfx1011/gfx1012 but not gfx1013 (ROCm/TheRock). This means rocBLAS lacks pre-compiled kernels for this architecture, requiring manual compilation or workarounds (elektricM radv.md).

For most users, the Vulkan backend via RADV is the reliable path. Recent llama.cpp Vulkan improvements (Wave32 flash attention PR #19625, graphics queue PR #20551) have closed much of the performance gap between Vulkan and HIP backends on AMD hardware (llama.cpp issue #15601).

### ROCm/HIP Setup Guide (gabriwar, Aug 2026)

**Repository:** [GabriWar/bc250-rocm-working](https://github.com/GabriWar/bc250-rocm-working)

Stable Diffusion via ComfyUI with **PyTorch ROCm native backend** is now possible — the first published complete working guide. Requires kernel patches + rocBLAS gfx1013 kernels (gabriwar: "the kernel patch from neoney IS needed", 04/08/2026). Published by gabriwar on Aug 5, 2026 with full investigation notes. Root cause of prior failures identified: `hipFree` requests a TLB invalidation the board never performs, so reused virtual addresses keep translating through their previous mapping; the `bc250_flush_by_runlist=1` patch (rebuild the runlist on unmap) fixed it — 13/18 dirty runs → 0/18 (p = 3.7e-06).

- **Benchmarks (SD 1.5, 512×512, dpmpp_2m + karras):** Sampler runs at **1.50 it/s** (24 steps in 16.0s). Full pipeline: **35.3 seconds** with VAE decode on CPU, **17.9 seconds** without decode (load + sample only). ~17 seconds per image reported by gabriwar (Aug 2026); repo later measured 14.1-14.5s warm with VAE on GPU.
- **Performance scaling:** 8-core unlock gives ~15-20% more performance; 40 CU gives marginal gains in shader computation (gabriwar, Aug 2026).
- **Caveats:** Early versions required a GPU warmup before generation (first-gen could produce trash output); the later runlist TLB fix removed that need. VRAM OOM on larger workloads. System freezes possible under heavy compute loads (see ROCm #6313 regression — geenight, May 2026).
- **Limitation:** Unlike Vulkan which works out of box, ROCm still requires kernel modifications and manual compilation for gfx1013.

---

## Step-by-step: build a local AI server (Dec 2026)

### 0. What do you want to do?

| Goal | Engine | Why |
|------|--------|-----|
| Chat / coding assistant | llama.cpp (Vulkan) | Reliable, fast, built-in web UI |
| Fastest tokens per second | QuarkStar (q36) | Native C/Vulkan; MTP speedups cited below |
| Minimal OS for max context | Moraine | Stripped OS frees ~1.5-2 GB of VRAM |
| Image generation | stablediffusion.cpp (Vulkan) | See [Stable Diffusion](#stable-diffusion) |
| Bigger models / multi-board | llama.cpp RPC | Scales capacity over Ethernet, not per-token speed |

Performance claims are cited in the sections below.

### 1. Prepare the board

Set VRAM to **512MB dynamic** in BIOS. The rest is allocated dynamically via GTT:

```bash
# Add to kernel parameters for ~14 GB VRAM
amdgpu.gttsize=14750 ttm.pages_limit=3959290 ttm.page_pool_size=3959290
```

The GPU governor should be installed and running (see [06](06-gpu-governor.md)) -- never below 700 mV.

Optional headless mode (saves ~600 MB vs the GUI):

```bash
sudo systemctl set-default multi-user.target
```

### 2. Pick a model that fits

See [Model Compatibility](#model-compatibility-single-board-16-gb) below. Rule of thumb: **model file + KV cache must stay under ~14 GB**. Quantized KV cache (`-ctk q4_0 -ctv q4_0`) buys context at a small quality cost. Download GGUF files from Hugging Face.

### 3. Install llama.cpp

```bash
# Create directory and download pre-built Vulkan binary
mkdir -p ~/llama && cd ~/llama
wget https://github.com/ggerganov/llama.cpp/releases/download/b7150/llama-b7150-bin-ubuntu-vulkan-x64.zip
7z e llama-b7150-bin-ubuntu-vulkan-x64.zip && rm llama-b7150-bin-ubuntu-vulkan-x64.zip
```

### 4. Download the model

```bash
pip install -U huggingface_hub
huggingface-cli download <repo> --include '*Q4_K_M.gguf' --local-dir ~/models
```

### 5. Run the server

```bash
./llama-server -m ~/models/<model>.gguf -c 40960 -ngl 999 -fa \
  -ctk q4_0 -ctv q4_0 --jinja --host 0.0.0.0 --port 8080
```

Open `http://<board-ip>:8080` in a browser -- llama-server ships a web UI.

Key flags:
- `-ngl 999` -- offload ALL layers to GPU (critical for performance)
- `-fa` -- Flash Attention (requires Mesa 25.1+ with Wave32 support)
- `-ctk q4_0 -ctv q4_0` -- KV cache quantization
- `--jinja` -- use chat template from model file
- `-c <tokens>` -- context size; lower it first if you hit OOM

**Avoid OOM crashes:** the `-cram` flag prevents OOM by limiting context RAM allocation. Without it, llama.cpp defaults to 8 GB system RAM assumption which will cause OOM on the BC-250 (Discord community).

```bash
export GGML_VK_FORCE_MAX_ALLOCATION_SIZE=2000000000  # 2 GB chunks
```

### 6. Confirm it is really using the GPU

- Startup log should say `offloaded N/N layers to GPU`.
- `curl -s http://localhost:8080/health`
- Very low tok/s → check `-ngl 999` and that the governor is running.

### 7. Run it as a service (optional)

```ini
# ~/.config/systemd/user/llama-server.service
[Unit]
Description=llama.cpp server
After=network-online.target

[Service]
ExecStart=%h/llama/llama-server -m %h/models/model.gguf -c 40960 -ngl 999 -fa -ctk q4_0 -ctv q4_0 --jinja --host 0.0.0.0 --port 8080
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user enable --now llama-server
```

### 8. Simpler alternative: Ollama

Install from the official download page, then `ollama run <model>`. It works, but it vendors an older llama.cpp and is slower than standalone llama.cpp on Vulkan (see [Ollama Notes](#ollama-notes)).

### 9. Other routes

- **Moraine** (v0.9) -- trimmed Alpine inference OS with llama.cpp-bc250 bundled.
- **QuarkStar** (q36) -- native engine for Qwen3.8-27B and Qwen3.6-35B.
- **Multi-board** -- llama.cpp RPC; capacity scales, per-token speed does not.

### 10. If something goes wrong

| Symptom | Check |
|---|---|
| OOM / crash on load | Lower `-c`, use KV quant, set `GGML_VK_FORCE_MAX_ALLOCATION_SIZE` |
| Very low tok/s | `-ngl 999`, governor running, not a static 8 GB VRAM split |
| Board crashes under load | PSU/connector, governor voltage, temps |
| Black screen / hung GPU | See [10 -- Troubleshooting](10-troubleshooting.md) |

---

## Performance Benchmarks

### Single Board -- llama.cpp (Vulkan)

Community-tested performance (Discord):

| Model | Quant | Prompt (pp512) | Generation (tg128) | User |
|-------|-------|----------------|--------------------|------|
| TinyLlama 1.1B | Q4_K_M | 326 tok/s | 49.8 tok/s | hammercoral |
| Llama 3.1 8B | Q4_K_M | 281 tok/s | 52.3 tok/s | __nightfox |
| Gemma 3 12B | Q8 | -- | ~30 tok/s | xseol |
| GPT-OSS 20B | Q4 | -- | ~70 tok/s | _fanoush_ |
| Qwen3-Coder-30B-A3B (MoE) | Q4 | -- | ~70 tok/s | machinezer0 |
| MiroThinker-14B | IQ4_XS | -- | 12-15 tok/s | steinbeks |
| Qwen3-4B | Q4_K_XL | -- | ~50 tok/s (after fixing layer offload) | birdetta |
| GLM 4.6V | Q4_K_M | -- | 12 tok/s (6->12 after llama.cpp update) | xseol |

### BC-250 in llama-bench (Standardized Benchmark)

From the official llama.cpp Vulkan benchmark thread (llama.cpp issue #10879, ggml-org):

| Model | Size | Backend | Prompt (pp512) | Generation (tg128) |
|-------|------|---------|----------------|--------------------|
| Llama 2 7B Q4_0 | 3.56 GB | Vulkan | 370.66 tok/s | 62.32 tok/s |
| Llama 2 7B Q4_0 | 3.56 GB | Vulkan (later build) | 356.87 tok/s | 63.14 tok/s |

The BC-250's generation speed is comparable to an RTX 3070 Mobile (63.64 tok/s) and GTX 1080 Ti (64.63 tok/s) on the same benchmark.

### Multi-Board Clusters & Distro (Sep 26 – Oct 9 2026)

- **2-board rack node (printsc, 27/09/2026):** printed 5U rack running llama.cpp Vulkan/RPC — TPS chart for "three nodes running Qwen 3.8 27B q_4_k_m and q_4 KV cache on a 1GBe backbone"; conclusion: "really shows how a third node doesnt really help for 27B models with pipeline parallelism" [confirmed: @printsc, 27/09/2026]. Host setup scripts: [wdonega/bc250-llm-setup](https://github.com/wdonega/bc250-llm-setup); Ansible automation: [4claps/bc250-llama-cluster](https://github.com/4claps/bc250-llama-cluster) (goricito.thevulpix, 07/10/2026).
- **6-board field report (u/Ok-Breadfruit-3523, 03/10/2026, reddit):** "the best speed to intelligence balance is 4 40cu boards running qwen flash next 3.8 Iq_XS at 26 tok/s" with 100k context; 2-board pairs ran Qwen3.6-35B at ~60 tok/s; networking via "USB 3.0 with a 2.5gb Ethernet adapter"; recommends 2 micro-fit power cables per board. Cluster adds **VRAM capacity**, not per-token speed — consistent with printsc's pipeline-parallelism finding.
- **Moraine — Alpine-based inference distro:** [hojnikb/moraine](https://github.com/hojnikb/moraine) strips the desktop to free memory: "about 1.5-2GB more vram to play with than regular desktop distros like cachy or bazzite"; v0.2.1 (03/10/2026) "Up to 137MiB more memory available. Now idles at sub 200MB"; push a Qwen 3.8 27B IQ3_S to 100k context with "~14.5-14.7GB for the model+context" (hojnikb, 25/09–03/10/2026) [confirmed: @hojnikb, 03/10/2026]. Fast boot, basic web UI, model profiles; "Performance is about the same as with any other recent distro. The juice is in the free memory".
- **macOS is not a faster inference route (Oct 2026):** asked whether MLX on the macOS Hackintosh beats the Linux path, the answer from the community is no — "i doubt it's any faster… vulkan is your best bet on bc," and macOS "sacrifices a ton of memory to the OS itself" (~10–11 GiB usable for llama.cpp vs ~14.7 GiB on a stripped Alpine/Moraine), which "nixes out some good models like qwen 3.8-27b unless you want lobotomized quants with no context" (hojnikb, 17/10/2026). Use Linux/Vulkan for inference; Metal/MLX acceleration on BC-250 is unproven (open question).
- **QuarkStar (q36) beats llama.cpp with MTP (21–22/10/2026):** [Ninnix/q36](https://github.com/Ninnix/q36) is a native C/Vulkan engine for two models only — Qwen3.8-27B (the best fit for this board) and Qwen3.6-35B-A3B (MoE). Author's report: "I destroy completely llama.cpp with Qwen3.8-27b Iq3_s… more than 30 t/s with MTP" at 40 CU / 1850 MHz (nicolodeva, 21/10/2026); the MoE model hits "over 80 t/s without MTP" (nicolodeva, 22/10/2026). Independently confirmed on Moraine from USB: "a bit faster than llama" (oldbog/hojnikb, 22/10/2026). MTP costs VRAM — llama.cpp peaks around 15,000 MiB (hojnikb), which is why the stripped distro matters. hojnikb estimates "close to 40 tok/s is possible with small context and 2200 MHz oc" and plans to bundle QuarkStar as an alternative engine in the next Moraine release [confirmed: @hojnikb, 25/10/2026].
- **Moraine v0.4 (25/10/2026):** requested TUI/profile fixes; "for the next major release, I'll try to introduce quarkstar in to the mix"; no in-place update path by design — it is a flashed rootfs, not a package-managed distro [confirmed: @hojnikb, 25/10/2026].
- **Moraine thread notes (Nov 2026):** repo source ships **zipped** (source inside the zip, not obvious — hashtagoctothorp/hojnikb, 09/11/2026); `read_raw_unsafe: Falling back to buffered IO due to Bad address` on DIO/nvme under investigation (bad-sector vs block-config suspects, 09/11/2026 — open). New inference repos on the radar: [Trecto34/llama-inkling2-vulkan](https://github.com/Trecto34/llama-inkling2-vulkan) and [bsaleh03/ASCII-Condensed-prune-tools](https://github.com/bsaleh03/ASCII-Condensed-prune-tools) (Nov 2026).
- **Idle power of inference boxes:** GDDR6 alone draws ~25–35 W continuously (no dynamic clock switching); setting memory P-state 0 instead of 3 halves wall idle (~60→30 W) at a bandwidth cost; power-rail breakdown at idle: ~31 W CPU+GPU vs ~62 W rest-of-card (dan2wik, 06/10/2026) — see [06 → SMU Performance Profile Tuning](06-gpu-governor.md#smu-performance-profile-tuning-power-savings).

- **Moraine v0.8 (12/12/2026):** A/B-style in-place update system in the works ("similar to how embedded devices do it" — (@hojnikb, 14/12/2026)); config consolidation into `~/home` discussed so a wipe-and-copy migrates settings (@hojnikb, @_fanoush_, @filippor, 13–14/12/2026). Reconciled via release page (**v0.8**, 12/12/2026).
- **Moraine v0.9 (20/12/2026, latest):** package/distro updates, switch from mainline llama.cpp to **llama.cpp-bc250**, and an initial (untested) A/B system update — "All the popular models should now be supported" (@hojnikb, 20/12/2026). The fork "works on the bc out of the box", is tuned for BC-250 shortcomings and does combined disk+USB streaming: ~10 tok/s with a balanced preset + USB offload, 15–16 tok/s on NemoChonk with a fast USB drive (@hojnikb, 18–20/12/2026). New **BCQ** mixed-codec quant format (pair-VQ + NF4 + Q6R/Q8R) for the PreonStar engine: [Trecto34/bcq-quant](https://github.com/Trecto34/bcq-quant) (@hojnikb, 18/12/2026); HOTROD-CODER-v2-Large-BCQ reports 150 tps at 128K context and 60 tps at 256K (@magarcan, 19/12/2026). NemoChonk-Nano-95B already runs on the BC in NVMe mode at ~3 tok/s unoptimized, with 15–20 tok/s expected from a smaller quant (@hojnikb, 17/12/2026). **QuarkStar** added Muse Glimmer 1.5 support (@l_zerocool_l, 20/12/2026).
- **Ninnix/q36 how-to (Dec 2026):** run model `inkling-2-mini-gsq` via `download_model.sh`, full guide at `q36/docs/BC250.md` ("use model inkling-2-mini-gsq… ask your favourite agent" — (u/nicolodeva, 08/12/2026, reddit).
- **NixOS-bc250 turnkey LLM installer (Dec 2026):** auto-installer for turnkey BC-250 LLM hosting (@kappawaii, 11/12/2026) — disk-selection step requested by (@filippor, 14/12/2026); normal (non-auto) installer possible on request.
- **Qwen3.6-35B REAP-pruned lead:** [machinez/Qwen3.6-35B-REAP](https://huggingface.co/machinez/Qwen3.6-35B-REAP-Pruned-ratio-0.5) (50% pruned) runs "really well and fast" per the author; needs a Qwen4-35B REAP+quant pass that hasn't happened yet (u/MachineZer0, 09/12/2026, reddit) (unverified — single report).

### ROCm vs Vulkan Comparison

hammercoral's benchmarks on a single BC-250 (Discord):

| Model | Metric | Vulkan | ROCm/HIP | Speedup |
|-------|--------|--------|----------|---------|
| TinyLlama 1.1B | pp512 | 326 tok/s | 709 tok/s | 2.17x |
| TinyLlama 1.1B | tg128 | 49.8 tok/s | 151 tok/s | 3.03x |
| Llama 3.1 8B | pp512 | 46.6 tok/s | 115 tok/s | 2.48x |
| Llama 3.1 8B | tg128 | 12.2 tok/s | 30 tok/s | 2.46x |

Note: On newer RDNA hardware, Vulkan has been consistently matching or beating ROCm for token generation due to Vulkan-specific Wave32 optimizations (llama.cpp issue #20934). These benchmarks may not reflect the current state.

### Multi-Board RPC (Distributed)

xseol's multi-board data (Discord):

| Model | Boards | Generation | User |
|-------|--------|-----------|------|
| GLM-4.5-Air Q4_K_S | 6 | Starts at 9.5 tok/s | xseol |
| ERNIE-4.5-21B | 2 (Q8) | Starts at 30 tok/s | xseol |
| GPT-OSS-20B | 2 (Q8) | Starts at 23 tok/s | xseol |
| Gemma 3 27B | 2 (Q6_K) | Starts at 9 tok/s | xseol |
| DeepSeek Coder V2 Q4 | 2 | Prompt 48.6, Gen 20.7 tok/s | adaptive__manipulator |

---

## Model Compatibility (Single Board, 16 GB)

### Fits Comfortably
- Qwen 3.5 4B-9B (Q4_K_M) -- ~50 tok/s
- Llama 3.1 8B (Q4_K_M) -- ~52 tok/s
- Gemma 3 12B (Q8) -- ~30 tok/s
- Mistral Nemo 12B (IQ4_K or Q4_K_M)
- Phi-4 (various quants)
- Qwen3-Coder-30B-A3B (MoE, fits as mixture of experts)
- GPT-OSS 20B (Q4) -- ~70 tok/s, cuts it close

### Requires Careful Quantization
- Gemma 4 26B MoE (Q3) -- barely fits, 48K context
- MiroThinker-14B (IQ4_XS)

### Requires Multiple Boards
- 70B models -- requires 5+ boards via RPC
- GPT-OSS 120B -- requires 6+ boards via RPC

### Alternative: Disk-Streamed MoE (colibri)

[JustVugg/colibri](https://github.com/JustVugg/colibri) can run **GLM-5.2 (744B MoE)** on a 25GB-RAM machine by streaming experts from disk — pure C, zero dependencies. For BC-250 LLM nodes with 16GB unified memory, this allows running far larger models than fit in RAM by trading speed for capacity. (Note: community testing on BC-250 pending as of Jul 2026.)

---

## ROCm/HIP Status

ROCm on gfx1013 (Cyan Skillfish) is **partial and has known regressions**:

- **hammercoral** achieved working ROCm/HIP/PyTorch compute with "firmware on MEC changed, bios settings, recompiling multiple software stacks" but published no setup guide (Discord).
- **neoney** (May 2026): Got a single token via ROCm but failed when attempting to offload more layers (Discord).
- **ROCm regression (geenight, May 2026):** Issue filed as ROCm #6313. BC-250 system freezes completely after compute workloads. Worked with ROCm 5.2 on Ubuntu 20.04, but newer versions cause full system freezes requiring power cycle. scallion_9883 confirmed building a custom HIP kernel and warned that memcpy + worker reaping can wedge the board.
- rocBLAS aborts on detection because gfx1013 is not in the GPU list (elektricM radv.md).
- RDNA1 architectures gfx1010/gfx1011 are build-passing in TheRock but gfx1013 is absent (ROCm/TheRock SUPPORTED_GPUS.md).
- Community sentiment: "The last person who had ROCm working promised a guide then disappeared forever" (Discord).
- `HSA_OVERRIDE_GFX_VERSION=10.3.0` may enable partial ROCm stack support but comes with risks and no guarantees.
- **Full GPU *training* now demonstrated (u/redfoxkiller, 04/10/2026, reddit — "Training is a go!"):** recurrent PPO on a Digimon world on BC-250. Stack: Ubuntu 24.04.1, patched kernel `7.0.0-38-generic`, custom amdgpu memory/compute-stability patches, ROCm 6.4 installed **`--no-dkms`** (keeps the patched driver), custom-built rocBLAS with **80 native gfx1013 Tensile code objects** (modified arch detection/device IDs/Tensile loading), custom-compiled PyTorch 2.9.1 for gfx1013. Passed: matmul, native SGEMM, fwd/bwd, Adam, 500-step stability, real multi-wave PPO (40/40 optimizer updates). Key gotchas he documented:
  - The breakthrough was enabling a then-*disabled* patched-driver option: `amdgpu.bc250_flush_by_runlist=1` (GRUB) — "addresses stale GPU memory translations that can cause serious compute failures" — plus `amdgpu.gpu_recovery=0`. This independently confirms the August `hipFree`/TLB-invalidation root cause found by gabriwar (above) in a new workload class: RL *training*.
  - PyTorch GPU boolean advanced-indexing crashes PPO with `HIP error: invalid device function` → replaced with tensor slicing/concat (same math).
  - He deliberately stayed on stock **24 CU** (no 40-CU unlock) for training stability; "even getting a basic HIP program to return a number initially caused hard system locks" before the patches.
  - Whole image snapshotted so the setup is reproducible ("so I NEVER have to do this again"); details in-thread. Verified claim set — not yet reproduced by others (open question).

For most users, **Vulkan is the recommended backend** for all AI inference workloads on the BC-250 (elektricM radv.md).

---

## Ollama Notes

Ollama works with its Vulkan backend on the BC-250 but has two important limitations (Discord community, akandr/bc250 repo):

1. **Outdated vendored llama.cpp**: As of early 2026, Ollama vendors llama.cpp at b7437 (Dec 2025), missing Wave32 flash attention (PR #19625) and graphics queue fixes (PR #20551) that provide ~56% improvement on AMD Vulkan (llama.cpp issue #15601).
2. **VRAM/system RAM balancing**: Unified memory on the BC-250 can cause Ollama to overallocate system RAM under its default assumptions.

For best performance, use standalone llama.cpp directly instead of Ollama.

---

## Stable Diffusion

Stable Diffusion runs via stablediffusion.cpp with the Vulkan backend (Discord community):
- One community member reported 2x performance vs an RX 6600 on the same workload.
- Video/latent models are very slow on a single board.
- PyTorch/ROCm (previously the blocker for ComfyUI) now works with the custom stack below — ComfyUI is no longer blocked.
- **ComfyUI Z-Image Turbo on native ROCm (gabriwar, 11/08/2026, bc250-resources/ComfyUi Z-Image Turbo):** "Running native ROCm. No emulation, no architecture override" — 25 s sampling at 3.23 s/step (8 steps), z-image-turbo Q5_K_S GGUF 4.9 GB + Qwen3-4B encoder, peak VRAM 8602/12288 MB, GPU locked 2000 MHz at 78.2 W / 56 °C, fp32 forced ("this silicon has no bf16, and fp16 saturates to a flat image"); GGUF disk load ~79 s once per session. Same thread (12/08/2026): gabriwar found swapping the Cyan Skillfish SMU firmware for the navi12 one makes SDMA work in 2-lane mode ("in kernel x sdma works fine, kernel x+1 dont" — identified via bisection, no downsides observed by him; MastaG merged some of these patches into the bc250 kernel repo 14/08/2026).

---

## 40 CU Unlock (Active Community Project)

**Repository:** [duggasco/bc250-40cu-unlock](https://github.com/duggasco/bc250-40cu-unlock)
**Status:** Working, 19 stars, 1 fork (May 2026). 1.61x compute scaling verified.

The BC-250 ships with 24 of 40 RDNA2 CUs active (16 harvested). These can be re-enabled via `bc250-cu-live-manager` (UMR-based, no kernel patch/reboot, recommended) or the duggasco kernel patch (legacy). See [02-BIOS & Firmware](02-bios-and-firmware.md) for full procedures.

### LLM Performance with 40 CUs (llama.cpp Vulkan, Qwen3.5-9B Q4_K_XL)

| Config | pp512 tok/s | Power | Temp | SCLK |
|--------|-------------|-------|------|------|
| Stock 24 CU | 230 | 95W | 79C | 1500 MHz |
| **40 CU unlocked** | **372** | **125W** | **83C** | **1500 MHz** |
| **Ratio** | **1.61x** | +30W | +4C | same |
| 40 CU @ 2 GHz (governor) | 466 | 181W | 96C | 2000 MHz |

**Qwen3.5-9B @ 40 CU (May 2026):** +25% tok/s over 24 CU on llama-server with Q4_K_M.gguf (community test, May 2026). Furmark showed ~50% FPS gain, so LLM workload scales differently than gaming — prompt batching and context size tuning needed for optimal results.

**Recommended sweet spot:** 1500 MHz / 900 mV via cyan-skillfish-governor. 40 CU at 2 GHz hits 96C and requires upgraded cooling (duggasco, scallion_9883).

---

## Community Resources

- **akandr/bc250** (GitHub) -- Ollama + Vulkan inference guide for BC-250
- **kingofgames0880 VC-250 guide** (Discord bc250-resources) -- Complete llama.cpp + Crush CLI setup
- **hammercoral ROCm benchmarks** (Discord bc250-chat) -- Best ROCm performance data available
- **NexGen-3D SteamMachine repo** (GitHub) -- Automated setup scripts for Bazzite including governor + swap
- **scallion_9883 HIP kernel work** (Discord bc250-chat) -- Custom HIP kernel for BC-250, ROCm debugging
- **ROCm issue #6313** -- BC-250 system freeze after compute workloads. Filed by geenight, community investigation ongoing
- **elektricM radv driver guide** -- RADV setup and LLM inference notes (elektricM.github.io/amd-bc250-docs/drivers/radv/)
- **QuarkStar** (Ninnix, project-forums) -- Native C/Vulkan inference engine for Qwen3.8-27b and Qwen3.6-35B on the BC-250. Supports Unsloth Q8/IQ3_S quants, 20+ t/s on 27B, up to 100k context, disk KV, quantized KV (q8/q4). Performance comparable to vanilla llama.cpp (20-25 t/s on 27B with Vulkan), but aims for better overall UX (project-forums, Sep 2026)
- **TechMakesArt/llama.cpp-bc250** -- llama.cpp fork tuned for the BC-250 (Aug 2026)
- **LaurentZuijdwijk/llama.cpp** -- Adaptive speculative decoding (`--spec-draft-adaptive`) + Vulkan backend tuned for AMD Strix Halo -- 4.7x on structured output, 1.9x mainline prefill on MoE (Aug 2026)
- **0xShug0/audio.cpp** -- minimax3 music inference running at Q8 on BC-250 via Vulkan, peaks at 14.5 GB VRAM for ~4 minute songs. Build: `./build/linux-vulkan-release/bin/audiocpp_server --ui --ui-management --backend vulkan --host 0.0.0.0 --port 8080` (bc250-chat, Aug 2026)

---

*Sources: elektricM radv.md (primary), Discord bc250-chat (hammercoral, __nightfox, xseol, _fanoush_, steinbeks, deathstalkerjr, adaptive__manipulator, birdetta, machinezer0, neoney), llama.cpp GitHub benchmark thread #10879, Ollama issue #15601, ROCm/TheRock SUPPORTED_GPUS.md, Phoronix coverage.*

Last modified: 2026-09-03

**Last verified: 2026-12-21**
