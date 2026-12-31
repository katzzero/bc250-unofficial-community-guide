# 06 — GPU Governor

> **The GPU governor is essential.** Without it, the GPU is locked at 1500 MHz and idle power is 85–105W.
> With it, the GPU dynamically scales from ~1000 MHz (idle) to 2000–2230 MHz (gaming), and idle power drops to 60–70W.

---

## Which Governor Should You Use?

| Governor | Type | Kernel Patch? | Recommended? | Notes |
|----------|------|---------------|--------------|-------|
| **cyan-skillfish-governor-smu** | SMU-based | No (works on any distro) | YES — Best choice | Most efficient, best scaling, no kernel mods needed |
| **cyan-skillfish-governor-smu-plus** | SMU-based + extras | No | Emerging alternative | Adds `fix-metrics`, `set-method`, `frequency-range`, pprofile autoswitching, memory controller/IF clock idle lowering -- some CachyOS issues reported |
| **cyan-skillfish-governor-tt** | Multi-step | Yes (pre-included in Bazzite) | Good alternative | Thermal throttling aware |
| **oberon-governor** | Two-state | Yes | Legacy / No longer recommended | Simple but limited to 1000/2000 MHz |

> **Watch this space:** an **in-SMU (firmware) GPU governor** — no userland daemon, standard amdgpu sysfs — is functional in development builds as of 04/10/2026 and is planned for the next community BIOS bundle. See 02 → Research: "SMU Governor — Injectable DXE Driver". Until that ships, `cyan-skillfish-governor-smu` remains the recommendation. **Dec 2026:** rescuemei is still building it and needs an ABI for communicating with the governor and other code inside the SMU before release testing (@rescuemei, 17/12/2026); his in-progress BIOS writes much more aggressively into the SMU, so it gets thorough testing first, via a networked UEFI environment that deploys DXE drivers and edits NVRAM without flashing a ROM (@rescuemei, 17/12/2026). The upcoming BIOS version is reported to work with stock SteamOS (@rescuemei, 20/12/2026).

---

## Installation: cyan-skillfish-governor-smu (Recommended)

### Fedora

```bash
sudo dnf copr enable filippor/bazzite
sudo dnf install cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

### Bazzite (rpm-ostree)

```bash
sudo dnf copr enable filippor/bazzite
rpm-ostree install cyan-skillfish-governor-smu
systemctl reboot
# After reboot:
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

### CachyOS (paru pre-installed)

```bash
paru -S cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

### Arch / Manjaro (install an AUR helper first)

```bash
# Install paru (if not present)
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/paru.git
cd paru && makepkg -si && cd ..

# Then:
paru -S cyan-skillfish-governor-smu
# Or with yay: yay -S cyan-skillfish-governor-smu
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

### Debian / Ubuntu

```bash
wget https://github.com/Magnap/cyan-skillfish-governor/releases/latest/download/cyan-skillfish-governor-smu_amd64.deb
sudo dpkg -i cyan-skillfish-governor-smu_amd64.deb
sudo systemctl enable --now cyan-skillfish-governor-smu.service
```

### Generic Linux (Build from Source)

```bash
git clone https://github.com/filippor/cyan-skillfish-governor.git
cd cyan-skillfish-governor
# See repo README for build instructions (SMU variant is on smu branch)
```

---

---

## How the Governor Works (Technical Overview)

Understanding the governor's internal behavior helps tune it for your specific board and cooling setup (explained by filippor, May 2026).

### Timing and Sampling

Every `adjust` microseconds (default: 200,000 µs = 200ms) the governor runs a sampling cycle:

1. Samples the GPU's **busy-flag** 64 times, once every `sample` µs (default: 500 µs)
2. Calculates the percentage of time the GPU was busy vs idle
3. Compares to the `load_target` range (upper/lower thresholds)
4. If GPU utilization is above `upper` target → increase frequency to next safe-point
5. If GPU utilization is below `lower` target → decrease frequency to previous safe-point
6. Every `flush-every` cycles (default: 10) → updates the displayed frequency (visible in MangoHud)

```
Timeline:
  |-- adjust (200ms) --|-- adjust (200ms) --|
  | 64x sample (500µs) | 64x sample (500µs) |
  | busy-flag check    | busy-flag check    |
                   ↕ (every 10 cycles = flush-every)
                   MangoHud frequency updates
```

### Safe-Point Interpolation

Between two safe-points, the governor uses the voltage of the **next higher** safe-point (filippor). Examples:

| GPU Frequency | Voltage Used | Source Safe-Point |
|--------------|-------------|-------------------|
| 350 MHz | 800 mV | Uses 1000 MHz safe-point (next up) |
| 501 MHz | 900 mV | Uses 1500 MHz safe-point |
| 1200 MHz | 900 mV | Uses 1500 MHz safe-point |
| 1500 MHz | 900 mV | Exact match at safe-point |

This means the lowest safe-point `[1000, 800]` controls voltage for ALL frequencies between 0-1000 MHz. A conservative GPU that never exceeds 1800 MHz during gaming only needs safe-points from 1000-2000 MHz range.

### Load Target Tuning

The `load_target` controls how aggressively the governor scales frequency (filippor, May 2026):

| Setting | Behavior | Best For |
|---------|----------|----------|
| Upper 0.80 / Lower 0.65 | Less aggressive, stays at lower frequencies longer | Cooler, quieter, lower power |
| Upper 0.65 / Lower 0.50 | More aggressive, faster to ramp up | Performance, higher FPS |

**Why a lower upper target means MORE aggressive:** The governor tries to keep GPU utilization below the upper target. With upper=0.65, it will ramp frequency up sooner (at 65% utilization). With upper=0.80, it waits until 80% before ramping. This is counterintuitive — the *lower* the upper target, the *more* the GPU boosts.

### Metrics Bug Workaround

On some kernels, GPU metrics reporting is broken. Try setting `fix-metrics = false` in config.toml if you see incorrect GPU utilization in MangoHud (community report, May 2026).

### Decky Loader Plugin: GPU Clock Control

**Project:** [mix3d/bc250-perf-profile-switcher](https://github.com/mix3d/bc250-perf-profile-switcher)

A [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) plugin for BC-250 systems. Features:
- **GPU clock cap** — notched slider that drives the governor D-Bus service; setting persists across reboots
- **Live telemetry** — displays GPU/CPU clock speeds, temperatures, and utilization in the Quick Access Menu
- Works on Bazzite and CachyOS with Gamescope session (mix3d, Jul 2026)

Install via Decky Loader's plugin store or manually from the GitHub repo. Ideal for living-room setups where you want on-the-fly GPU control from a controller-friendly interface.

---

## Configuration

Config file: `/etc/cyan-skillfish-governor-smu/config.toml`

### Recommended Config (Good for Most Users)

```toml
safe-points = [
    [1000, 700],   # 1000 MHz @ 700 mV (idle)
    [1500, 900],   # 1500 MHz @ 900 mV
    [2000, 1000],  # 2000 MHz @ 1000 mV (gaming)
    [2100, 1025],  # 2100 MHz @ 1025 mV
    [2175, 1050],  # 2175 MHz @ 1050 mV (overclock)
    [2300, 1075],  # 2300 MHz @ 1075 mV (OC, good air cooling)
]

[load_target]
min = 0.70    # 70% GPU utilization target minimum
max = 0.95    # 95% GPU utilization target maximum

[timing]
interval_ms = 50       # How often to check GPU load
burst_samples = 20     # Samples before jumping to max frequency
```

### Conservative Config (Lower Temps / Less OC)

```toml
safe-points = [
    [1000, 700],
    [1500, 900],
    [2000, 1000],
]
[load_target]
min = 0.70
max = 0.95
[timing]
interval_ms = 50
burst_samples = 20
```

> Minimum voltage is 700 mV. Going below this locks the GPU to 1500 MHz and defeats the purpose. (source: governor.md:36). Some users run 650 mV at very low frequencies (350-500 MHz) for deep idle, but stability varies.

### Idle Power Testing (May 2026)

Community testing shows CU count has minimal impact on idle power:

| Config | Idle Power (from wall) | User |
|--------|----------------------|------|
| 4 CU @ 350 MHz / 700 mV | 68W | big_trov |
| 24 CU @ 350 MHz / 700 mV | 69W | big_trov |
| 40 CU @ 350 MHz / 700 mV | 70W | big_trov |
| 24 CU @ 50 MHz / 650 mV | 64W (FSP500-30AS) | pops1cl |

Downclocking the GPU to 10 MHz works, but 1 MHz crashes the kernel driver (pops1cl, May 2026). The default minimum frequency in the governor config has been bumped from 400 MHz to 500 MHz.

**Warning:** setting the minimum frequency to 500 MHz can cause crashes at idle (screen goes black with audio still playing) while full load remains stable. Keeping the minimum at 1000 MHz or higher avoids this — likely related to the GPU entering a low-power state the driver cannot recover from (see the 700 mV floor rule below — low floors also risk black screens at idle, [10](10-troubleshooting.md)). For best results, aim for 4 GHz CPU + GPU minimum ≥1000 MHz as the efficiency sweet spot.

### After Changing Config

```bash
sudo systemctl restart cyan-skillfish-governor-smu
```

### SMU-Plus Config Options (Emerging)

The `cyan-skillfish-governor-smu-plus` variant adds these config options:

```toml
# /etc/cyan-skillfish-governor-smu-plus/config.toml
fix-metrics = true            # Enables GPU usage metrics fix
set-method = "smu"            # "smu" or "kernel"
[frequency-range]
min = 400                     # Minimum allowed frequency (MHz)
max = 2200                    # Maximum allowed frequency (MHz)
[dbus]
enabled = false               # D-Bus service
```

Note: SMU-plus has known issues on CachyOS — the regular SMU governor is more stable.

### 8-Core GPU Clock Reporting Fix (Aug 2026)

Unlocking all 8 CPU cores breaks GPU clock reporting (`pp_dpm_sclk` shows nonsense like `1: 15Mhz` instead of `1500Mhz` — the GPU still clocks correctly, it's a reporting bug). Two fixes exist:

1. **`fix-freq = true`** (filippor, commit `be9537f`, Aug 2026) — fixes reporting in userspace via bind mounts, **no kernel patch needed**. Add it next to `fix-metrics` in the governor config:
   ```toml
   fix-metrics = true
   fix-freq = true
   ```
   Now available in a tagged release: **v0.4.12** — release notes list "add fix-freq option for 8 core reporting problem (be9537f)" (filippor/cyan-skillfish-governor releases, referenced by jmexp, 16/08/2026). Latest tagged release is **v0.4.14** (03/10/2026); the repo tags frequently — check the releases page rather than pinning. Latest release **v0.4.15** (04/11/2026) — check the release page rather than pinning.
   ⚠️ Arch repo version may lag behind — if `fix-freq` isn't available, build from the `filippor/cyan-skillfish-governor` repo directly (e.g. `yay -S --editmenu cyan-skillfish-governor-smu`, update version/URL, stub b2sums with SKIP — hexxeh, Aug 2026).
2. **Kernel patch** (keroppl_wizard) — see [02-bios-and-firmware.md](02-bios-and-firmware.md) 8-core metrics fix options.

Reported working on 8-core boards — GPU frequency reads correctly again ((@hexxeh, @lordantares, @dizzey0709, Aug 2026) — config option and AUR build workaround on kernel 7.1-era CachyOS; updated governor restores GPU freq reporting "without kernel changes", Aug 9 2026).

> Note: some users on the metrics rabbit hole found that reading SMU "table 3" is unstable — the GPU triggers "graphics reset" events constantly (keroppl_wizard, Aug 4 2026). keroppl investigated filling table 3 with full per-core metrics data ("Supposedly theres a table 3 that can be filled out with full unabridged data") but the mailboxes are blocked (Aug 6 2026). The userspace `fix-freq`/`fix-metrics` approach (or higorprado's mapping) is the practical fix rather than reading table 3 directly.

> **SMU read-concurrency crashes (higorevop, 17/08/2026):** theory that many crashes came from read concurrency within the SMU (governor + kernel patch both polling). gabriwar: "governor hogs smu … create races on gpu related operations". FilippoR's kernel patch makes the governor read directly from the kernel instead; higorevop ran OCCT in 12-hour sessions on it and reports "the system is much more stable even without the settings that reduced the readings". **Clock-state telemetry can read backwards:** the kernel telemetry driver "reads the clock states backwards" (big_trov, 26/10/2026) — when a frequency looks inverted or implausible, cross-check with `amdgpu_top` before tuning the governor around it. **Reddit corroboration (open question):** a CachyOS user reported crashes "whether you are overclocking or not" purely from the governor being enabled, attributing it to an unlocked PCI-config access race ("there's no mutex/locking for this access") (u/fragment_me, 31/10/2026, reddit) — a single, unresolved report that reinforces the read-concurrency theory rather than a new cause.

> Related: in the [CachyOS] BC-250 kernel+Mesa repository (_mastag), the kernel patches already fix telemetry at source (`gpu_metrics` `average_gfx_activity`, `gpu_busy_percent`, real `GetGfxclkFrequency` reads for `freq1_input`), so enabling fix-freq/fix-metrics there only adds redundant bind mounts (repo docs, Aug 2026).
> ⚠️ Known regression to watch (fforduck, 14/08/2026): latest Skillfish governor update via AUR — with Kernel metrics mode the min frequency shows 1000 MHz vs 300 MHz in SMU mode.

> **Open question (Aug 13 2026):** yrouel86 hypothesizes the "stuck at 1500 MHz" behavior may come from a **GFX DPM feature bit missing in the SMU features mask** — if so, setting the feature bit (e.g. via the SMU core-mask write primitive, now that arbitrary mask writes are possible) might make the card clock normally *without* the governor. Untested speculation as of Aug 2026 ("this if Claude isn't hallucinating it") — flagged for future research.

> **Power profiles measured (filippor, Aug 10 2026):** governor profile setting changes wall power substantially — profile 3→1 drops 82 W → 65 W → 59 W at 500 MHz GPU, and under Furmark (2100 MHz / 1030 mV) 350 W → 280 W → 210 W with frame rate 148 → 85 → 45 FPS. Board-level shutdown limit ~12 W over, PSU-level ~4 W over. Useful reference for choosing a power-vs-performance profile.

### Governor v0.4.0 (May 2026)

Released to the bc250-collective organization. Key new feature: **CPU-based control of memory clocks** — lowers memory controller and Infinity Fabric clocks at idle for additional power savings (codyrainy, May 2026). See [bc250-collective/cyan-skillfish-governor](https://github.com/bc250-collective/cyan-skillfish-governor).

---

## Manual Testing

To test a specific frequency/voltage combination before adding it to the config:

```bash
# Stop the governor
sudo systemctl stop cyan-skillfish-governor-smu

# Manually set frequency (in MHz) and voltage (in mV)
echo "vc 0 2100 1050" | sudo tee /sys/devices/pci0000:00/0000:00:08.1/0000:01:00.0/pp_od_clk_voltage

# Commit changes
echo "c" | sudo tee /sys/devices/pci0000:00/0000:00:08.1/0000:01:00.0/pp_od_clk_voltage

# Run a game or benchmark (30+ minutes for stability test)

# If stable, add to your config
# If it crashes, increase voltage or lower frequency

# Restart governor when done
sudo systemctl start cyan-skillfish-governor-smu
```

---

## SMU Performance Profile Tuning (Power Savings)

Changing the SMU performance profile index can reduce idle power:

```bash
# Profile 3 (default): ~75W idle
# Profile 2: ~65W idle
# Profile 1: ~60W idle (disputed — 60–70W floor per (gennro, dantistnfs))
# Profile 0: ~60W idle (gennro reports ~60W from 75W, saving ~15W)
```

Note: perfprofileindex works on BIOS v3 but NOT on BIOS v5. This is an advanced tuning step — test stability carefully.

**Memory P-state idle savings (Oct 2026):** dropping the memory P-state from the default **3 to 0** took one board "from about 60 watts to about 30 watts" idle at 8c/38cu with CPU+GPU undervolts (dan2wik, 06/10/2026) [confirmed: @dan2wik, 06/10/2026] — but it downclocks fabric, memory controller and GDDR6 together, i.e. it costs memory bandwidth. ⚠️ Writing P-states from the SMU table on this board is risky: "it sets maybe 95% of the time and then occasionally, setting a p state, the APU will fabric fault and lockup" (dan2wik, 05/10/2026). GDDR6 has no dynamic clock switching at stock — it draws ~25–35 W regardless of load (dan2wik, 06/10/2026) — this is the idle-power floor, see [03](03-power-supply-guide.md).
- **Governor memory/fabric branch reaches the 40s (Oct 2026):** a [filippor/cyan-skillfish-governor](https://github.com/filippor/cyan-skillfish-governor) branch that also governs memory speed + fabric dropped idle to **46 W at wall** (GPU 350 MHz/700 mV, CPU 3500 MHz −22 offset, 40/40 CU + 8/8C), and **49 W** reproduced by another user (iridium.io / iamastrangeloop, 08/10/2026); snoop05 measured 44 W with a memory profile enabled. Caveat: iridium.io's own caveat: "it isn't actually as stable as I thought — it will eventually crash as P-state cycling is unstable," and wall idle depends heavily on the PSU's light-load efficiency (≈10 W better on a 350 W Dell than a 750 W one, same load draw). So sub-50 W idle is achievable but not yet a stable default.

### Graphics clock gating — experimental finding (Dec 2026, open question)

A Dec 2026 report found that Linux leaves medium-grain clock gating (MGCG) disabled on the BC-250: `amdgpu` sets `cg_flags = 0` for this chip, and `RLC_CGTT_MGCG_OVERRIDE` reads `0xffffffff` (@gramthanos, 30/12/2026, "Investigating Clock Gating" thread). Enabling MGCG (`mmRLC_CGTT_MGCG_OVERRIDE = 0xfffefe99` via `umr`) cut measured power by ~9% idle (31.3→28.5 W) up to ~18% under a 60 fps compute load in that report, with Heaven FPS reported unchanged.

**Unverified — do not treat as a recommendation yet:** measurements used the internal `power1_average` estimate, which is known to be inaccurate at the wall (@big_trov, 30/12/2026, who offered outlet-meter testing); temperature/FPS quantification and overclocked-board stability were still outstanding when reported (@gramthanos, @sa1ient, 30/12/2026). If you test it, compare against a wall meter and watch undervolt/OC stability.

## Known Stable Frequency / Voltage Points

| Frequency | Voltage | Cooling Needed | Stability |
|-----------|---------|----------------|-----------|
| 2000 MHz | 980-1000 mV | Stock air cooling | Safe for all boards — recommended daily driver (vinnijs.dev, paul_lionking) |
| 2100 MHz | 1025-1050 mV | Good air cooling | Most boards |
| 2200 MHz | 1030-1050 mV | Good air cooling required | Upper limit for most boards at 40 CU before OCP |
| 2230 MHz | 1060 mV | Good air cooling required | Tested by community |
| 2300 MHz | 1075 mV | High-end air / AIO | Depends on silicon lottery; risks hard lock at 40 CU |
| 2400 MHz | 1125 mV | Liquid cooling only | OCP hard lock at 40 CU — 2400 MHz causes hard lock regardless of cooling at 40 CU; may work at 24 CU with adequate voltage (big_trov, codyrainy, cralant) |

**40 CU voltage guidance (May 2026):**
- Start at 2000 MHz @ 980 mV and tune from there (vinnijs.dev).
- Stay below ~1130 mV and 85°C for longevity (hojnikb).
- Even 1800 MHz at 40 CU is faster than 24 CU at 2400 MHz, with much better thermals (essdee4336).
- Silicon lottery varies: one user needed 2000@960, another needed 2000@1060 (paul_lionking).
- At ~2200 MHz at 40 CU, a secondary power limit is tripped by high voltage — raising voltage above a certain point causes hard lock (big_trov).

**Dec 2026 field points:**
- 40 CU @2230 MHz stable at only 960 mV, with CPU 3.85 GHz at a -200 mV offset, on a stock heatsink with opened fins (u/babooBurkhardt, 16/12/2026, reddit) — an outlier vs the 1060 mV table row above; silicon lottery.
- 40 CU @2100 MHz / 940 mV stable but throttles to 1900 MHz at 85 °C in FurMark with a Thermalright AXP-67 and fans maxed (@firas64, 14/12/2026).
- Ray-tracing workloads crashed the whole board at low clocks until 980 mV at 1850 MHz (@hunty_7543, 14/12/2026).
- One board needs the CPU dropped to 3.8 GHz to hold 2200 MHz GPU (@vvaaron, 14/12/2026).
- For benchmark scores, 40 CU @2000 MHz scores similarly to 36 CU @2200 MHz (@big_trov, 14/12/2026).
- CPU 4.35 GHz at 1300 mV was reported (@momoisdog, 18/12/2026) but called "basically insane" with a risk of toasting the APU; 1100 mV was considered reasonable (@essdee4338, 18/12/2026).

**Voltage floor and startup-clock caveat (Sep–Oct 2026):**
- Never set the **minimum voltage below 700 mV**: "Just dont change min voltage lower than 700" — below it the board crashes at startup instead of falling back (froginasock., 25/09/2026) [confirmed: @froginasock., 25/09/2026]. Minimum *clock* can go to 500 MHz on most boards (older default config) — "it will use the clocks at startup unlike higher values - but reduces idle temps/noise a lot" (froginasock., 25/09/2026). One board was green-screening at idle until its 350 MHz floor was raised to 760 mV (dominic61, 04/10/2026); another user could not stabilize 500 MHz @ 700 mV and left the floor at 700 MHz (yrouel86, 06/10/2026) — the low end is board-dependent.
- A commonly reported 40 CU pairing: 500 MHz @ 700 mV floor → 2000 MHz @ 950 mV ceiling (yrouel86, 06/10/2026); low-stable reported elsewhere as 500 @ 700 (vvaaron, 06/10/2026). Voltage steps are **6.25 mV granularity** — values are indexed, not raw mV (dan2wik, 07/10/2026).
- The in-SMU governor's proposed defaults are 350–2000 MHz, with 1500 MHz @ 1000 mV suggested as a safe baseline for all boards — see 02 Research (rescuemei, 05/10/2026).
- Field crash data (Oct 2026): one board hung Resident Evil Requiem repeatedly at the stock governor default of 1850 MHz; capping at 1500 MHz ran 1 h 29 m crash-free at 65 °C / 117 W GPU (demoxtm, 05/10/2026); the same user fixed remaining Requiem crashes with 2000 MHz @ 1045 mV (06/10/2026) while noting "Most ppl can do 2000mhz @ 1.000mV" — silicon variance, not a universal number.

(source: governor.md:577-583)

---

## 40 CU Unlock Without Kernel Patch

As of May 2026, 40 CU unlock no longer requires a kernel patch. Use [bc250-cu-live-manager](https://github.com/WinnieLV/bc250-cu-live-manager) by vinnijs.dev — an interactive TUI that toggles CUs on the fly via UMR. No kernel modifications needed. Works on stock kernel across all distributions including Bazzite (auto-detects dri path).

```bash
git clone https://github.com/WinnieLV/bc250-cu-live-manager.git
cd bc250-cu-live-manager
# Follow README for your distro
```

The tool persists across reboots via systemd (`bc250-unlock.service`). As of June 2026, the live-manager also supports **disabling stock WGPs** (Work Group Processors) — useful for isolating defective CUs during artifact troubleshooting. See [10 — Troubleshooting](10-troubleshooting.md) for binary search approach to finding bad CUs.

For kernel parameter-based masking: `amdgpu.disable_cu=X.Y.Z` uses WGP-pair indexing. See [02 — BIOS & Firmware](02-bios-and-firmware.md) for full 40 CU documentation.

## CPU Overclocking (Advanced)

Uses the [bc250_smu_oc](https://github.com/bc250-collective/bc250_smu_oc) tool to raise CPU boost ceiling:

```bash
git clone https://github.com/bc250-collective/bc250_smu_oc.git
cd bc250_smu_oc
pip install --user .

# Test frequency (auto-tunes voltage)
sudo bc250-detect -f 3900 -v 1280 -k

# Make permanent
sudo bc250-detect -f 3900 -v 1280 -k -c /etc/bc250-overclock.conf
sudo bc250-apply -a -i /etc/bc250-overclock.conf
sudo systemctl enable bc250-smu-oc
```

> ⚠️ **Never exceed 1.325 V CPU core voltage ("Vid")** under any circumstances — stress-test after every change (yrouel86, 07/10/2026; mirrored in README warnings). A Control Center CPU OC at 4000 MHz @ 1275 mV reportedly bricked an 8-core board (reddit, 25/09/2026). The tool auto-tunes toward a target frequency: "you aim for a frequency and the script sees if that frequency is reachable scaling the curve to fit that voltage… simply dial down the frequency a bit" (yrouel86, 07/10/2026).

### Verified Results (Fedora 43, Kernel 6.19.8)

(source: governor.md:610-619)

| CPU Freq | Voltage | 7zip Score | Temp | vs Stock |
|----------|---------|-----------|------|----------|
| 3500 MHz (stock) | Auto | 26,062 | 60C | Baseline |
| 3600 MHz | 1150 mV | 26,518 | 65C | +1.7% |
| 3700 MHz | 1199 mV | 27,212 | 68C | +4.4% |
| 3800 MHz | 1250 mV | 27,919 | 72C | +7.1% |
| 3900 MHz | 1275 mV | 28,410 | 75C | +9.0% |
| 4000 MHz | -- | Throttles | 77C | Not stable |

---

## Async Compute Queue Fix (GFX1013, Aug 2026)

By DryhoppedIPA. Linux hard-disables the BC-250 GPU's dedicated compute queues (ACE, the hardware behind *async compute*) — enabling them on stock software corrupts frames. Root cause is three separate problems: (1) the chip powers on with ACE dispatches in threadgroup-dimension mode mis-executing `PARTIAL_TG_EN` (RADV's internal copy shaders hit this, corrupting their own copies — the exact defect was known since the GCN3 era and never added to GFX1013's workaround list), (2) stock kernels break the compute-queue lifecycle (repeated teardown wedges the queue), and (3) RADV misdetects the chip as RDNA2 instead of RDNA1-class.

The fix is a 3-patch kernel side + 3-patch Mesa/RADV side:

- **Results (DryhoppedIPA):** Cyberpunk 2077 1440p Medium native, 40-CU unlock, 3 runs each — **6-core 46.4 → 58.0 fps (+25%), 8-core 47.8 → 57.7 fps (+20.8%)**. Vulkan CTS `dEQP-VK.synchronization2.*` (81,617 tests): zero regressions; the 7,384 compute-queue cases that stock can't run all pass.
- **Repo:** [DryhoppedIPA/bc250-gfx1013-fix](https://github.com/DryhoppedIPA/bc250-gfx1013-fix). Option 1 is an `install.sh` (Fedora 43, built from source — kernel module + Mesa, first patched boot is one-shot, your stock entry stays default until `sudo ./install.sh activate`). Option 2 applies patches manually on any distro.
- ⚠️ The bundled mesh/task shader + Vulkan 1.4 patches (0002/0003) are **disabled by default — they can hang the GPU**.
- **Ready-made: included in [bc250-toolkit v1.1.0](https://github.com/redbeard1083/bc250-toolkit)** (rpf16rj, menu 11, Aug 2026) — the simplest path for CachyOS/Arch users.

---


**32-bit games fallback fix (keroppl_wizard, Aug 8 2026):** Originally cidhems reported "+10% extra on Expanse Telltale with kernel-mesa patch in Debian; not working on 32bits games" — keroppl_wizard fixed the 32-bit fallback after that: "alright i fixed it. 32bit fallback should just work now. also made it build in release mode" and "robocop rogue city picked up some fps now" (keroppl_wizard, Aug 8 2026).

## PS5GPU-BC250 (GUI Controller)

A visual Qt-based GPU controller like MSI Afterburner for Windows:

- **Repository:** https://github.com/ZEROAESQUERDA/PS5GPU-BC250
- Features: Automatic + manual modes, temperature limits, 4 boost stages
- Works on KDE and GNOME
- Must disable any other governor before using (source: governor.md:117-119)

**BC250 GPU Governor Manager (Bazzite, Oct 2026):** [RobertoTorino/bc250-governor-manager](https://github.com/RobertoTorino/bc250-governor-manager) — "PyQt6 front-end for cyan-skillfish-governor-smu, the GPU governor of an AMD BC-250 board running Bazzite" (game_play267_84989, 06/10/2026). Being folded into the [bc250-bazzite-suite](https://github.com/RobertoTorino/bc250-bazzite-suite) (announced 09/10/2026).

---

## ACPI Fix (CPU Power States)

The [bc250-acpi-fix](https://github.com/bc250-collective/bc250-acpi-fix) enables proper CPU idle and frequency scaling:

- **SSDT-CST:** Enables C1/C2/C3 CPU sleep states (lower idle power)
- **SSDT-PST:** Enables CPU frequency scaling (800 MHz - 3200 MHz) via standard Linux cpufreq governors (schedutil, powersave, etc.). Note: the repo README says "P-states doesn't work" but this is outdated per community testing (dantistnfs, Jan 2026) -- confirmed working as of kernel 6.19.8.

Confirmed working on kernel 6.19.8. Both tables loaded via initrd override. See the bc250-acpi-fix repo for full installation instructions. (source: governor.md:640-706)

**Oct 2026 tooling around the ACPI fix:**
- **Persistent, no-BIOS-flash variant:** [RobertoTorino/bc250-persistent-acpi](https://github.com/RobertoTorino/bc250-persistent-acpi) — "a **persistent** ACPI fix … that gives the board CPU C-states (idle) and frequency scaling (800 MHz – 3.2 GHz, 8 steps) on Linux — without a modded BIOS", only tested on Bazzite so far (game_play267_84989, 06/10/2026) [confirmed: @game_play267_84989, 06/10/2026]. Acknowledges [e-tho/bc250-acpi-fix](https://github.com/e-tho/bc250-acpi-fix) (maintained tables), shinf1x/bc250-collective (original tables), rw-r-r-0644 (idle-table diagnosis), mendesrr (8-core extension).
- **e-tho/bc250-acpi-fix v1.1.1:** fixes C3 idle-state freezes (e_tho, 05/10/2026). Performance impact is within noise — Superposition 1080p high 10312 vs 10182 stock; 1080p medium 12465 vs 12251 (big_trov, 05/10/2026).
- **Governor config conflict:** mixing BC250 Control Center and a hand-edited governor `config.toml` produced a duplicate-key TOML error ("Cannot overwrite a value at line 9, column 18") — keep one writer of the file (brian_aniki, 27/09/2026). To undo Control Center changes (e.g. audio stutter after a batch of edits), it has per-area "restore to default" buttons — check each section rather than rolling back the OS (chubbywubbypr, 30/09/2026).

---

## Verification

### Check Governor is Running

```bash
systemctl status cyan-skillfish-governor-smu
# Should show: active (running)
```

### Check Frequency Scaling

```bash
cat /sys/class/drm/card1/device/pp_dpm_sclk

# Example output:
# 0: 1000Mhz
# 1: 1500Mhz
# 2: 2000Mhz *
#
# The * indicates active frequency
```

Test dynamic scaling: check frequency at idle (~1000 MHz), start a game, check frequency under load (2000+ MHz).

### Monitoring Tools

**CoolerControl (GUI):**
```bash
# Fedora
sudo dnf copr enable terra/terra
sudo dnf install coolercontrol

# Bazzite
ujust install-coolercontrol
```

**MangoHud (In-Game Overlay):**
```bash
sudo dnf install mangohud  # Fedora
sudo pacman -S mangohud    # Arch

# Steam launch option: mangohud %command%
```

(source: governor.md:294-322)

---

## Performance Comparison

| Governor | Idle Freq | Max Freq | CPU Usage | Response Time | Kernel Patch? |
|----------|-----------|----------|-----------|---------------|---------------|
| **None** | 1500 MHz (locked) | 1500 MHz | 0% | N/A | No |
| **SMU** | Variable (~1000 MHz) | 2300+ MHz | 0.9-1.3% | 24 ms | No |
| **TT** | Variable | 2175+ MHz | 0.9-1.3% | 24 ms | Yes |
| **Oberon (legacy)** | 1000 MHz | 2000 MHz | 0.4% | 100 ms | Yes |

(source: governor.md:504-511)

---

## Troubleshooting

### Governor Won't Start

```bash
# Check service status
sudo systemctl status cyan-skillfish-governor-smu

# Check logs
sudo journalctl -u cyan-skillfish-governor-smu

# Enable and restart
sudo systemctl enable cyan-skillfish-governor-smu
sudo systemctl restart cyan-skillfish-governor-smu
```

### GPU Stuck at 1500 MHz

Check: governor is running, minimum voltage is not below 700 mV, config file exists.

```bash
# Check governor status
systemctl status cyan-skillfish-governor-smu

# Check minimum voltage
cat /etc/cyan-skillfish-governor-smu/config.toml

# Check kernel frequency range
cat /sys/devices/pci0000:00/0000:00:08.1/0000:01:00.0/pp_od_clk_voltage
```

### Black Screen During GPU Reset

If the governor causes crashes during GPU-intensive games, temporarily disable it:

```bash
sudo systemctl stop cyan-skillfish-governor-smu
# Play the game, then re-enable
sudo systemctl start cyan-skillfish-governor-smu
```

Long-term fix: use stable voltage/frequency settings that don't cause GPU crashes. Increase voltage or reduce max frequency for problematic games.

### Governor High CPU Usage

Normal CPU usage: 0.9-1.3%. If usage exceeds 2%, increase polling interval:

```toml
# /etc/cyan-skillfish-governor-smu/config.toml
[timing]
interval_ms = 100  # Increase from 50
```

(source: governor.md:482-502)

---

## Community Resources

- [NexGen3D SteamMachine Scripts](https://github.com/NexGen-3D-Printing/SteamMachine) — automated Bazzite setup (governor + swap/zram + CPU mitigations)
- [redbeard1083 BC250 Toolkit](https://github.com/redbeard1083/bc250-toolkit) — setup script for CachyOS
- [DeathStalker Grimoire](https://github.com/DeathStalker471/bc250theGrimoire) — community step-by-step guide
- [PS5GPU-BC250](https://github.com/ZEROAESQUERDA/PS5GPU-BC250) — GUI GPU controller
- [cyan-skillfish-governor-smu](https://github.com/bc250-collective/cyan-skillfish-governor) — SMU governor (moved to bc250-collective org, v0.4.0 adds CPU-based memory clock control)
- [filippor/cyan-skillfish-governor](https://github.com/filippor/cyan-skillfish-governor) — Original repo (smu branch still maintained)
- **FrameCap overlay update (seb.gauge, 10/11/2026):** [sgauge-ops/bc250-framecap](https://github.com/sgauge-ops/bc250-framecap) adds 'modern' + 'ascii' designs (F8 long-press switches, short-press toggles full-dashboard/FPS-only), F5 cycles OFF/MANUAL/AUTO(JIT)/AUTO(VRM)/AUTO(FAN), F6/F7 adjust FAN/VRM targets ± hysteresis; auto-mode less sensitive to small target swings; **binary install** (`curl …/releases/latest/download/framecap-linux-x86_64.tar.gz`), Vulkan layer `VK_LAYER_BC250_framecap %command%`. VRAM usage + temp monitoring coming next.
- **Control Center notes (Nov 2026):** 12 V telemetry is trustworthy — a "lazy PSU" sag was real and a cable swap fixed it (11.91 V in Furmark — kurozip_/_movacx/hojnikb, 10/11/2026); Bazzite install works by compiling in a Fedora 45 container (loris_kujo, 09/11/2026); praise for the rdseed-error removal ("the little things… icing on the cake" — vvaaron, 11/11/2026). Conflict reminder: keep one writer of `config.toml` (Control Center vs hand edits — brian_aniki, 27/09/2026).

(source: governor.md:711-716)

---

**Source of truth:** elektricM docs/system/governor.md, docs/system/power.md, docs/bios/overclocking.md
**Last verified: 2026-12-31**
