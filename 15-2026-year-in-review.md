# 15. 2026 Year in Review — BC-250 Community Guide

The most important BC-250 milestones reached in 2026, organized by area. Each item links to the guide page with the full details.

## Table of Contents

- [BIOS, Firmware & Unlocks](#bios-firmware--unlocks)
- [Kernel, OS & Driver Stack](#kernel-os--driver-stack)
- [GPU Governor & Performance Tuning](#gpu-governor--performance-tuning)
- [Power & Cooling](#power--cooling)
- [Gaming, Benchmarks & Compatibility](#gaming-benchmarks--compatibility)
- [Display & Audio](#display--audio)
- [Windows (Nagi) & Platform Bring-up](#windows-nagi--platform-bring-up)
- [VCN / Media Engine Research](#vcn--media-engine-research)
- [AI Inference & LLMs](#ai-inference--llms)
- [Community Tools, Ecosystem & Market](#community-tools-ecosystem--market)
- [Documentation](#documentation)

---

## BIOS, Firmware & Unlocks

The board moved from "fixed 6C/24CU mining config" to a documented, recoverable unlock platform.

- **CPU core unlock matured (Aug–Nov):** several documented methods (firmware/BIOS paths plus userspace SMU tools, incl. the SMU mailbox `0x98` tool and the rw-r-r-0644 Python script) with a decision table in 02; the DXEv3 BIOS mod added permanent 8-core enable with manual core selection. A safer per-core method shipped as [L33TDUDE/BC250-safe-core-unlock](https://github.com/L33TDUDE/BC250-safe-core-unlock) (Dec). → [02](02-bios-and-firmware.md)
- **40 CU unlock became routine:** the duggasco kernel patch, CU masking (WGP-pair, not individual CU), health testing scripts, and live CU management (`bc250-cu-live-manager`) gave a practical path to 38–40 CU with per-board variance. The 40-CU OCP/voltage ceiling and crash behavior were mapped. → [02](02-bios-and-firmware.md), [06](06-gpu-governor.md)
- **Custom BIOS line (V3.x / DXEv3):** RescueMei V3 BIOS mods (DXE drivers for ACPI patching, SMU/core unlock, manual core selection) became the active custom-BIOS track; later work added S3/S4 progress and per-module stage toggles. → [02](02-bios-and-firmware.md)
- **Recovery got safer:** CH341A unbrick (including pins 7/8) and SPI/NVRAM workflows were documented; "brick" reports were repeatedly recovered. → [02](02-bios-and-firmware.md), [10](10-troubleshooting.md)

## Kernel, OS & Driver Stack

Linux support went from "works with caveats" to a fast-moving, BC-250-specific stack.

- **Kernel/Mesa cadence:** the guide tracked the real kernel floor through 2026 (6.19.x recommended / 6.18 LTS fallback → 7.1 → 7.2 → 7.3 stable, with 7.4-rc2 builds in the repo) with a single canonical kernel matrix; Mesa 26.x became the recommendation. MastaG's CachyOS-bc250 repo consolidated kernel/Mesa/patch packaging. → [05](05-os-installation.md)
- **Distro reality:** CachyOS remained the smoothest path; Bazzite/Fedora/Arch/Debian got concrete fixes (including Bazzite 45 regressions documented, not hand-waved). SteamOS toolkits matured (rpf16rj v1.15.0 line; keyboardspecialist "Yet Another SteamOS Toolkit" reached v0.41.6 on 2026-12-22 fixing SteamOS 3.9 AMDGPU repair / kernel 7.3.9 support). → [05](05-os-installation.md)
- **Graphics stack defaults flipped:** DirectMesh and HelixSR moved into the default conversation (FreeFG/HLX FSR 4 menu, mesh/task shader path, per-game upscaler controls). GPU spoofing trade-offs (GTA V Enhanced / MH Wilds breakage) were documented. → [07](07-game-benchmarks.md), [05](05-os-installation.md)
- **New OS projects:** Mudos (CachyOS-based, BC-250/Steam Deck builds, guided tuning + Kyty Native integration) reached RC1 (2026-12-30, @cleanshirtuk). → [11](11-community-and-resources.md)

## GPU Governor & Performance Tuning

Power management became measurable instead of guesswork.

- **Governor line consolidated:** cyan-skillfish-governor (SMU) remained the safe baseline; CPU-aware memory clock control, D-Bus live control, fix-metrics, and voltage/frequency safe points were documented with real board limits. → [06](06-gpu-governor.md)
- **In-SMU governor proved feasible:** AVFS work inside SMU firmware was demonstrated (Oct) and continued as a BIOS-level path toward governed GPU on stock SteamOS (RescueMei, Dec WIP status). → [06](06-gpu-governor.md), [02](02-bios-and-firmware.md)
- **Real limits mapped:** OCP hard-lock at 2400 MHz (40 CU), 2230 MHz ceiling on many boards, CPU-OC impact on GPU stability, and the NVRAM VRM limits (TDC 65 A / EDC 95 A) were captured as first-class constraints. → [06](06-gpu-governor.md), [07](07-game-benchmarks.md), [03](03-power-supply-guide.md)

## Power & Cooling

The "how not to melt it" knowledge got specific.

- **PSU guidance hardened:** verified rails/connector math, FSP500-30AS / Mean Well / server-PSU options, and explicit warnings (no 6-pin-to-8-pin, melted Micro-Fit evidence, flex-PSU fire/burn reports). → [03](03-power-supply-guide.md)
- **Thermals measured, not guessed:** PTM7950/break-in behavior, VRM telemetry (I2C/telemetry v0.2.0-v0.3, per-rail), GDDR6 per-chip temps, and the heatsink-orientation open question were measured and documented. → [04](04-cooling-guide.md), [03](03-power-supply-guide.md)
- **Case/airflow ecosystem:** multiple printable cases (including Minimalist V5, BeamCase builds and Project Ariel) and remote/power-control projects matured. → [13](13-case-mods.md), [11](11-community-and-resources.md)

## Gaming, Benchmarks & Compatibility

2026 turned the BC-250 into a proven budget gaming box with real numbers.

- **Benchmark corpus grew into a reference:** 60+ tested games with settings/FPS/attribution, plus a "Limited Data" section fed by full export scans; negative results kept first-class (EAC/Vanguard/allocator OOM cases). → [07](07-game-benchmarks.md)
- **Performance landmarks:** Superposition 1080p Extreme record reached **5865** (40 CU, @nhoj0176, 07/10/2026, 2350 MHz) — the confirmed top; later 5708 (@tronikos, 30/12/2026, stock CD heatsink / 5-tier D-Bus boost) showed how far tuning can go on air. → [07](07-game-benchmarks.md)
- **Big 2026 gameplay moments:** Cyberpunk 2077 remained the headline tuning target (1080p High + FSR 70–90 FPS and Ultra + FSR3.1 100+ per elektricM docs, with CPU-bound dips to the 40s in dense areas); Space Marine 2 got measured rows (issue #1 fixed); GTA VI ran on BC-250 via KytyPS5-native engine (own dump required; no game files linked) with ~30 base / ~60 FG reports; console recompiles/emulators (Zelda OoT recomp, MKW recomp, Uncharted, etc.) produced playable results. → [07](07-game-benchmarks.md), [changelog Dec 15](changelog.md)
- **Anti-cheat reality documented:** Fortnite (EAC) and League of Legends/Valorant (Vanguard) recorded as not playable by design on Linux/test-signed Windows path. → [07](07-game-benchmarks.md)

## Display & Audio

- **DP/audio quirks got fixes:** DP audio/kernel notes tracked; active-adapter DP→HDMI signal-loss workarounds, CH7218 VRR firmware caveat/fix, DSC 4K120/PCVR progress, and MST behavior documented. → [08](08-display-and-audio.md)
- **VRR matured (with caveats):** working paths (CachyOS/native patches / custom builds) and the "cheap DP→HDMI adapter works better than expensive" finding were pinned with sources. → [08](08-display-and-audio.md)

## Windows (Nagi) & Platform Bring-up

- **A real Windows driver arrived:** D-Ogi/amdgpu-wddm ("Nagi") moved from WIP to functional (desktop, D3D12 RT, Vulkan on GPU) — experimental, test-signed, no anticheat; the guide's "Linux only" headline was corrected to "Linux recommended / Windows experimental". → [11](11-community-and-resources.md), [05](05-os-installation.md), [README](README.md)
- **Nagi progressed through testers:** build/tester line tracked (tester.38 → .39v6/v7-v9), with Secure Boot/PCR7/EFI scope notes and known limits. → [05](05-os-installation.md), [11](11-community-and-resources.md)
- **Sleep/platform work:** S3/S4 progress on custom BIOS/OS paths and the `bc250-sleep` project gave a real (still careful) sleep story. → [10](10-troubleshooting.md), [02](02-bios-and-firmware.md)

## VCN / Media Engine Research

2026 didn't "finish" VCN, but it turned myth into measured engineering.

- **Status became precise:** VCN hardware is not simply fused-off for all chips; silicon shows signs of life, but harvest/reset/fuse/PSP gates block a clean path. Per-chip yield is a contested field estimate (~40% of boards power the block in one owner's 9-board sample) — see 02. → [02](02-bios-and-firmware.md)
- **Stopgaps landed:** Vulkan-compute video encode (VA-API shim path) was verified as a working encode stopgap (not VCN). Sunshine/Moonlight streaming path documented. → [02](02-bios-and-firmware.md), [10](10-troubleshooting.md)
- **Deep research trail:** BootROM dump/checksum match, VCN fw patcher PRs, SMU/PSP register mapping, fuse-map reads, and TOCTOU/SPI-interposer experiments are tracked in 02 — useful, but not end-user "flip it on" yet. → [02](02-bios-and-firmware.md)

## AI Inference & LLMs

The 16 GB unified memory made BC-250 a real local-inference node.

- **Practical LLM path:** llama.cpp Vulkan/ROCm paths, model sizing, and RPC multi-board setups documented; "fits in 16 GB" guidance kept honest. → [12](12-ai-inference.md)
- **BC-250-specific inference stack:** Moraine (Alpine-based inference distro) iterated to v0.9; QuarkStar (native C/Vulkan engine) gained Muse Glimmer / MTP numbers; BCQ quant and llama.cpp-bc250 forks targeted the board. → [12](12-ai-inference.md), [11](11-community-and-resources.md)
- **Measured reality:** tok/s claims were tied to model/quant/context (e.g. Qwen3.6/QuarkStar/Muse Glimmer figures in source entries), not marketing.

## Community Tools, Ecosystem & Market

- **Tooling exploded:** governor/control-center GUIs, VRM telemetry dashboards, PSU/power controllers, case projects, SteamOS/Bazzite toolkits, Nagi installer ecosystem, and inference distros — tracked in the community catalog. → [11](11-community-and-resources.md)
- **Market signal:** board price stayed volatile (~$100–$200 baseline through much of 2026, with an Oct 2026 spike reported up to ~$400–€450 in some listings) — always verify current listings. → [README](README.md)

## Documentation

- **Guide matured into a reference:** by Dec 2026 the guide covered docs 00–15, a step-by-step setup path ([00](00-from-zero-to-gaming.md)), benchmark/catalog hygiene, and a [changelog](changelog.md) with dated citations for every cycle.

---

**Last verified: 2026-12-31**
