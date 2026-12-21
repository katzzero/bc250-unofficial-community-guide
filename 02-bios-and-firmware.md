# 02 — BIOS & Firmware

> Flashing a modded BIOS is **mandatory** to unlock VRAM allocation and hidden chipset settings.

---

## Recommended Modded BIOS

| File | Version | Status |
|------|---------|--------|
| **BC250_3.00_CHIPSETMENU.ROM** | P3.00 | ✅ **Recommended** — most stable, tested widely (source: elektricM flashing.md; mod by Segfault) |
| `P4.00` (stock) | P4.00 | ❌ **Unstable** — undocumented version found on some boards; 3D apps crash (faithy2386) |
| `P5.00_clv` variants | P5.00 | ⚠️ Advanced — unlocks everything (ReBAR, PXE) but **easy to brick** [confirmed: @etho2520, 24/02/2026]. ReBAR is an option **only** on P5 — on P3 it is always on with no toggle (datguybarney, 02/10/2026). P5 **disables EFI-script changes**, so EFI-script core unlocks fail on it (datguybarney, 29/09/2026) — "I would not move to the p5 bios" (datguybarney, 02/10/2026). |
| **gabriwar P5.00 Toggle BIOS** | P5.00 + cores | ⚠️ Experimental — all settings unlocked **plus harvested CPU cores as a toggleable option** (enable/disable from BIOS without reflashing). Known as "megabias" / `allthecoolshit.rom`. Not yet widely released; keroppl_wizard, j0shm1lls testing Aug 2026–present. keroppl_wizard: "I'll flash when the final megabios is released" (Aug 5 2026). |
| **ForbiddenDarkness 8-core BIOS** (via UEFI v2.2 menu script) | P3.00 + cores | ⚠️ Widely used Aug 2026 — modded P3.00 with 8-core unlock option + selectable themed boot images (CachyOS, Bazzite, SteamOS logo). Flashed via [AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script](https://github.com/Forbidden-Darkness/AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script). Recommended over plain RescueMei images by some users ("they do nicer releases" — rescuemei, Aug 7 2026). One report of boot failure after flashing (dmoraza, Aug 8 2026) — test and keep a backup. |

Stock P3.00 already includes standard fan control and IOMMU toggle — `_fanoush_` confirmed this on a pristine P3.00 board. The modded P3.00 adds the chipset menu (Unlock Cache, ReBAR) but the stock BIOS already covers cooling and IOMMU needs.

**P4.00** was discovered by faithy2386 in May 2026 — it's an undocumented stock BIOS version found on some boards. It is unstable (all 3D applications crash). Dumping and flashing to modified P5.00 fixes the issue (after CMOS clear). P4.00 is NOT recommended. P5.00 has more settings but also settings that can brick the board (rocksalt_). Some SMU commands differ on P5.00 and fewer people have looked at it (pops1cl). Patched P5 is "a bit of a mess" (kilrah).

**P5.00 chipset lanes (snodrat, May 2026):** Patched P5.00 exposes chipset PCIe lane configuration. Default mode is x2 (for M.2) + x1 + x1 (for Ethernet/USB). Alternate mode `x1x1x1x1` splits the chipset lanes 4 ways. This enables potential use of Intel H10 Optane drives (requires M.2 carrier PCB) at PCIe 2.0 x1 per lane. Without the bifurcation, H10 drives only show their QLC side (snodrat).

*Credits: P3.00 mod by **Segfault**. P5.00_clv is community-maintained. P4.00 discovery by faithy2386. elektricM credits Segfault for reverse engineering and maintaining modified firmware images.*

### Where to Download

| Source | URL |
|--------|-----|
| **Primary (GitLab)** | https://gitlab.com/TuxThePenguin0/bc250-bios/ |
| GitHub mirror | https://github.com/MrrZed0/bc-250-bios |

> ⚠️ **Always back up your existing BIOS** before flashing anything. elektricM recommends owning a CH347 programmer before starting as a safety net.

---

## BIOS Configuration (After Flashing)

Enter BIOS by spamming **Delete** on boot, then set:

```
Chipset → GFX Configuration:
  Integrated Graphics Controller = [Forces]
  UMA Mode                       = [UMA_SPECIFIED]
  UMA Frame Buffer Size          = [512M] ← See VRAM options below

Advanced → CPU Configuration:
  IOMMU = [Disabled]  ← MUST disable — broken on BC-250

Boot → Boot Mode:
  Boot Mode = [UEFI]
```

---

## VRAM Allocation Options

| Mode | GPU VRAM | System RAM | Best For |
|------|----------|------------|----------|
| **512 MB (Dynamic)** | Auto (up to ~14 GB+) | Auto | ✅ **General use — recommended** |
| 6 GB fixed (6144 MB) | 6 GB | 10 GB | AAA gaming, avoids OOM crashes |
| 8 GB fixed (8192 MB) | 8 GB | 8 GB | Balanced workload |
| 4 GB fixed (4096 MB) | 4 GB | 12 GB | Light gaming, more system RAM |

> 💡 **512 MB dynamic is best for most users.** Linux dynamically allocates more VRAM as needed. This gives ~11.5 GB GTT (total usable ~12 GB) while keeping most RAM as system RAM when not gaming (pops1cl, Discord). For gaming-only setups, 4 GB or 6 GB fixed avoids edge cases that 512 MB can trigger. 8/8 split is generally overkill (pops1cl, Discord).

### Override for Full 16 GB Access (Advanced)

```
# Kernel parameters to access full shared memory:
amdgpu.gttsize=14750 ttm.pages_limit=3959290 ttm.page_pool_size=3959290
```

*Source: elektricM vram.md — Advanced kernel parameters section.*

### Memory Timing Configuration Tool (bc250_memcfg)

**Project:** [fanoush/bc250_memcfg](https://github.com/fanoush/bc250_memcfg)
**Status:** Working — compiled binary available. Works with stock P3.00 and P5.00 BIOS.

Sets CMOS BIOS memory configuration from Linux without rebooting into BIOS. The most useful parameter is `UMA_SIZE` (VRAM allocation), but it can also adjust memory timings. Pre-built binary available in the GitHub releases page (fanoush, Jul 2026).

### GDDR6 Per-Chip Temperature Reading via SMU/UMC (MR3) (Sep 2026)

**Project:** [pan-Rijovich/bc250-memory-temperature](https://github.com/pan-Rijovich/bc250-memory-temperature)
**Status:** Working on **P3.00 BIOS** — reports all 8 GDDR6 chips plus average and hotspot via JEDEC MR3 DRAM Info interface. Based on SMU/UMC firmware reverse engineering; not fully verified yet.

- Reads per-chip temperature via JEDEC **MR3 op = 10** (MR3 Read Info, case 5) through `umc_read_temp_per_chip(int qid)` — implementation based on dumping and reusing Navi10 UMC code paths (pan_rijovich, 12/09/2026) [confirmed: @pan_rijovich, 12/09/2026].
- VRAM manufacturer is **Micron** on most boards; another vendor may exist (pan_rijovich, 12/09/2026).
- Early field data: GPU at 88 °C while most RAM chips run lower; heatsink on back helps; chip #3 ~10 °C above others even at idle (dmooney65, 12/09/2026; _fanoush_, 13/09/2026) — no chip-position map yet, variable per board.
- **Caveat:** the read uses the GDDR6 **DQ bus** — incorrect SMU/UMC configuration, DQ mapping, timing, or firmware addresses could interfere with memory traffic and cause corruption, instability, or crashes. Use at own risk (pan_rijovich, 12/09/2026).
- **Integration:** [onlinermm/BC250-Telemetry](../03-power-supply-guide.md#vrm-telemetry-via-i2c-pmbus--web-dashboard) v0.3 adds this as an opt-in: `sudo ./install.sh --memory-temp` — patches SMU firmware at boot to unlock temp registers, then exposes per-chip + hotspot/average in both dashboards, MangoHud, and CoolerControl file sensors. Only on P3.00 BIOS — if not on P3.00, do not enable it (punsh1734, 13/09/2026) [confirmed: @punsh1734, 13/09/2026]. GDDR6 has no I2C interface — the temp does not come from the I2C/PMBus path (perubb/pan_rijovich, 14/09/2026).
- Voltage note: voltage rails are managed by the SMU directly, not by the memory controller over SVI2 to ISL95712 — method cannot change GDDR6 voltage for undervolting (pan_rijovich, 13/09/2026; _fanoush_ question 13/09/2026).
- Discussion: holde notes normal Navi10 uses the standard MR3 method; Anga helped write that code — BC-250 reused a legacy dummy P-state switch path instead (holde, 13/09/2026).

> **Pointer:** for cooling implications, see [04-Cooling Guide → VRAM Cooling](../04-cooling-guide.md#vram-cooling---dont-forget-the-back); for diagnosis of hangs/artifacts, see [10-Troubleshooting → GPU Hang After 1-2h](../10-troubleshooting.md#gpu-hang-after-1-2h-of-gaming-vram-overheating).

---

## Flashing Methods

### Method 1: USB Flashing (EFI Shell — Recommended)

**Files needed:**
- `4U12G BIOS Update.zip` — contains `AfuEfix64.efi`, `Flash.nsh`, utilities
  - Download: https://github.com/kenavru/BC-250/raw/refs/heads/main/4U12G%20BIOS%20Update.zip
- `BC250_3.00_CHIPSETMENU.ROM` — renamed to `Robin5.00`

**Steps:**
1. Format USB drive to **FAT32**
2. Extract `4U12G BIOS Update.zip` → copy `BIOS EFI` folder contents to USB root
3. USB root should contain: `AfuEfix64.efi`, `Flash.nsh`, `amdvbflash.efi`, `Robin5.00`, `EFI/`
4. Rename `BC250_3.00_CHIPSETMENU.ROM` → `Robin5.00` (capital R, no extension)
5. **Or** edit `Flash.nsh` to point to your filename
6. Unplug all drives and SSDs (forces EFI Shell boot), insert USB, power on
7. At the yellow `Shell>` prompt, type `blk0:` (with a space after the colon) then **Enter**
8. Type `Flash.nsh` then **Enter**. Note: some keyboard layouts may cause typos (e.g., French keyboards type `Flqsh.nsh`) -- najibc, help-thread. If it fails, wait a few minutes and try again.
9. **WAIT.** Do NOT interrupt. If the flash appears to hang, wait at least 15 minutes.
10. System will reboot — power off immediately, remove USB stick
11. **Clear CMOS** (see below)

> 💡 If booting to EFI shell doesn't work automatically, spam **Del** to enter BIOS and select the USB drive as boot device.

### Method 2: Hardware Programmer (For Bricked/Recovery Boards)

- **Flash chip:** `BIOS_A1` — Winbond W25Q128JVSQ (or MX25L12835F), 16 MB
- **Header:** J4004
- **Programmer:** CH347T (recommended) or CH341A with verified 3.3V logic

```bash
# Backup first!
sudo flashrom -p ch347_spi -r backup_stock.bin
sudo flashrom -p ch347_spi -v backup_stock.bin
# Flash modded BIOS
sudo flashrom -p ch347_spi -w BC250_3.00_CHIPSETMENU.ROM
```

> *Credits: Pinout documentation and recovery methods by **Segfault** (elektricM flashing.md).*

> ⚠️ Risk with CH341A: Some black-PCB CH341A programmers output 5V logic even in 3.3V mode. The BC-250 BIOS chip operates at 3.3V — 5V can destroy the chip or chipset. Field corroboration (reddit): "there's a design flaw where some Chinese boards only operate in 5v mode WHICH CAN KILL 3.3V bios chips, there's a soldering fix but just get the much newer faster ch347" (u/Apprehensive_Bike_40, 07/10/2026). Workaround users report the cheap CH341A **does** flash this board when you bridge pins 7 & 8 of the programmer header — "You have to connect pin 7 & 8" (u/Thanousin, 05/10/2026, reddit, 58-upvote unbrick thread: CH341A + SOP8 clip reflashed a board bricked by a BIOS fan-setting; full flash takes a few minutes). The elektricM guide marks these cheap programmers as not-recommended — the pins-7/8 trick is a reported workaround, not a blessed method (use at own risk; prefer CH347)

### Method 3: Internal Flash from Linux [confirmed: elektricM docs]

> ⚠️ **Not documented in the elektricM guide (which covers USB and hardware programmer).** The MrrZed0 BIOS repo and community members have used `flashrom -p internal` successfully. Proceed at your own risk.

```bash
# Backup first!
sudo flashrom -p internal -r backup.bin
sudo flashrom -p internal -w BC250_3.00_CHIPSETMENU.ROM
```

### Method 4: UEFI Interactive Flashing Script

**Project:** [Forbidden-Darkness/AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script](https://github.com/Forbidden-Darkness/AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script)

Bash script providing an interactive text menu that automates firmware backup and flashing. Backs up your existing BIOS before flashing the modded P3.00 firmware. Themed menus available (CachyOS, Bazzite, PS5Linux, etc.). Screenshots confirmed working (Forbidden-Darkness, Jul 2026). Useful for users who want a guided flashing experience without manual EFI shell commands.

### Method 5: Forbidden-Darkness V3 DXE BIOS (Aug 2026)

**Project:** [RescueMei/BC250-DXEv3-BIOSMOD](https://github.com/RescueMei/BC250-DXEv3-BIOSMOD)

Full V3 BIOS mod with DXE drivers for ACPI patching, SMU Unlock, Core Unlock, and manual core selection. Companion repo [RescueMei/BC250-DXEv3-SMU-Patch](https://github.com/RescueMei/BC250-DXEv3-SMU-Patch) provides a DXE driver that fixes 8-core reporting by changing the `[6]` fields to `[8]` in `smu11_driver_if_cyan_skillfish.h` (requires SMU unlock to apply). Pushed 23/08/2026 (Forbidden-Darkness). Experimental — test on a backup board first.

---

## ⛔ CMOS Clear (Critical — Do Not Skip)

After **any** BIOS flash, settings will NOT persist unless CMOS is cleared:

**Option A: Remove Battery (Recommended)**

1. Power off, unplug PSU
2. Remove **CR2032** battery for at least 60 seconds
3. While battery out, press power button **5 times** to discharge capacitors
4. Reinsert battery, power on, enter BIOS
5. Verify CMOS was cleared (system clock should be wrong)
6. Reconfigure BIOS → **F10 to save**

**Option B: CMOS Jumper**

1. Power off, unplug PSU
2. Locate CMOS clear jumper (`CLRCMOS1`)
3. Move jumper to clear position (pins 2-3) for 20 seconds
4. Return jumper to default position (pins 1-2)
5. Power on and reconfigure BIOS

> 💡 If settings still won't stick after CMOS clear, try removing the NVMe SSD during the flash process as well.

> *CMOS jumper method per elektricM flashing.md.*

---

## Flash Chip Identification

The BC-250 has **two** SPI flash chips — flash the correct one!

| Chip | Size | Label | Action |
|------|------|-------|--------|
| **BIOS_A1** | 16 MB | Winbond W25Q128JVSQ | ✅ **FLASH THIS ONE** |
| SIO1_R | 512 KB | Macronix MX25L4006E | ❌ **DO NOT FLASH** — will brick SuperIO |

**Key board components:**

| Designator | Chip | Function |
|------------|------|----------|
| M2U2 | NXP CBTL04083B | 2:1 PCIe ×4 Multiplexer |
| PUIO1 | Intersil ISL95712 | Core supply PMIC |
| PUA11 etc. | Intersil ISL99360 | Smart Power Stage |
| PUA1 | Intersil ISL69247 | Main PMIC |
| U30 | Realtek RTL8111H | Ethernet NIC |
| BIOS_A1 | Winbond W25Q128JVSQ | 16 MiB SPI flash |
| SU1 | AMD 218-0844029 | A68H Bolton-D2H FCH |
| UIO1 | Nuvoton NCT6686D | SuperIO controller |

*Source: elektricM pinouts.md — all entries verified.*

---

## USB Flashable BIOS Tool (Kenavru)

An alternative EFI flasher by [kenavru](https://github.com/kenavru/BC-250) eliminates the need for hardware flashing on many boards:

```bash
git clone https://github.com/kenavru/BC-250.git
cd BC-250
# Follow README for usage
```

> Note: Still requires the modded BIOS ROM file from TuxThePenguin0.

---

## 40 CU Unlock (Re-Enable Harvested CUs)

**Project:** [duggasco/bc250-40cu-unlock](https://github.com/duggasco/bc250-40cu-unlock)
**Status:** Working (May 2026). 1.61x compute scaling verified. Two unlock methods available.

The BC-250 ships with 24 of 40 RDNA2 CUs active. 16 are harvested — disabled by firmware policy, not silicon defects. The harvested CUs have power, clocks, and matching CGTS config. Non-permanent — reboot without the modprobe config returns to stock 24 CUs. Guarded to only fire on BC-250 (PCI ID `0x13FE`).

Also confirmed working on PS5 Linux (gennro, forwarded from PS5 Linux Discord, May 2026).

### How It Works

Two registers control CU availability — both must be modified together:

| Register | What It Does | Stock (24 CU) | Unlocked (40 CU) |
|----------|-------------|---------------|-------------------|
| `CC_GC_SHADER_ARRAY_CONFIG` | Enumeration mask (tells driver how many CUs) | `0xfff80000` | `0xffe00000` |
| `SPI_PG_ENABLE_STATIC_WGP_MASK` | Dispatch gate (tells SPI where to send waves) | `0x7` (WGP 0-2) | `0x1F` (WGP 0-4) |

Neither alone is sufficient. CC alone changes driver reporting but SPI still dispatches to 24 CUs. SPI alone enables dispatch but driver only generates work for 24 CUs. The patch writes both during amdgpu driver init (duggasco, scallion_9883). On Vangogh, the equivalent is `SMU_MSG_RequestActiveWgp`. On Cyan Skillfish, that SMU message isn't exposed but the SPI register is directly writable (Claude/Codex analysis).

### Performance

| Config | pp512 tok/s | Power | Temp | SCLK |
|--------|-------------|-------|------|------|
| Stock 24 CU (governor) | 230 | 95W | 79C | 1500 MHz |
| 40 CU unlocked (governor) | 372 | 125W | 83C | 1500 MHz |
| 40 CU @ 2 GHz governor | 466 | 181W | 96C | 2000 MHz |

> **SE symmetry — 38 enabled ≠ 38 effective:** the GPU is 2 Shader Engines × 20 CUs and the SEs run symmetrically, so with 20+18 healthy CUs you get 18 from each = **36 effective**; the 37th/38th "dont contribute work" but "do use power" (dreamtheduk, 04/10/2026) [confirmed: @dreamtheduk, 04/10/2026; (u/rufiohProbably, 09/10/2026, reddit)]. Benchmarks show almost no difference between 36 and 38 CU (dizzey0709, 04/10/2026).

**Recommended sweet spot:** 1500 MHz / 900 mV via cyan-skillfish-governor.

### Method 1: No Kernel Patch (Recommended — big_trov, May 2026)

The latest discovery: the module can be patched on stock kernel without rebuilding the entire kernel. big_trov's `runtime_40cu_unlock.sh` and gennro's toolkit both use this approach. corbanitevevo confirmed identical results to patched kernel at 2200 MHz/1030 mV.

**gennro/bc250-toolkit (CachyOS — Automated):**

```bash
curl -sSLO https://raw.githubusercontent.com/gennro/bc250-toolkit/main/bc250-toolkit.sh
sudo bash bc250-toolkit.sh
```

Automates: kernel source download, amdgpu module patching, modprobe config, and hook for kernel updates. Supports stock, deckify, and bore CachyOS kernels. Works with limine and systemd-boot (gennro, hojnikb).

**big_trov runtime script (Any Distro):** See the [bc250-collective Discord](https://discord.gg/8eZfFWhczz) project-forums for the latest `runtime_40cu_unlock.sh` — the script URL changes with updates.

### Method 2: Kernel Patch (All Distros — Fallback)

For distros without kernel-manager-based workflows, the original kernel-patch method still works:

```bash
cd /path/to/linux-source/drivers/gpu/drm/amd/amdgpu/
curl -O https://raw.githubusercontent.com/duggasco/bc250-40cu-unlock/main/patch/bc250-40cu-amdgpu.patch
patch -p5 < bc250-40cu-amdgpu.patch

make -C /lib/modules/$(uname -r)/build M=$(pwd) -j$(nproc) modules
sudo cp amdgpu.ko.zst /lib/modules/$(uname -r)/kernel/drivers/gpu/drm/amd/amdgpu/
sudo depmod -a
echo 'options amdgpu bc250_cc_write_mode=3' | sudo tee /etc/modprobe.d/bc250-40cu.conf
sudo reboot
```

**Distro-specific instructions** (CachyOS PKGBUILD patch, Bazzite COPR kernel, Arch AUR): see [05-OS Installation](05-os-installation.md).

**Bazzite:** erewego posted pre-built RPMs against ba29 Deck kernel. Bazzite Desktop uses OGC kernel — kernel packages not yet available as of June 2026. Check the `bc250-resources` Discord channel for updated RPMs.

### Verification

```bash
dmesg | grep active_cu_number     # Expected: active_cu_number 40
dmesg | grep bc250-40cu           # Shows register writes
RADV_DEBUG=info vulkaninfo --summary 2>&1 | grep num_cu   # Expected: num_cu = 40
```

### bc250-cu-live-manager (No Kernel Patch Required — May 2026)

**Project:** [WinnieLV/bc250-cu-live-manager](https://github.com/WinnieLV/bc250-cu-live-manager)
**Status:** Working (May 2026). Interactive TUI for toggling CUs live — no kernel patch, no reboot needed.

Key features:
- Toggle individual CUs on/off **while the system is running** (UMR-based)
- Vim-style keyboard navigation in terminal UI
- Auto-detects dri path (fixes Bazzite where dri index is 1, not 0)
- Persistence via systemd service (`bc250-unlock.service`)
- Shows `D+` (driver-enabled, 24 default) and `S+` (SPI-only, newly unlocked)
- Safety checks prevent invalid configurations
- Can read harvest map, toggle specific WGPs, and apply boot persistence

```bash
git clone https://github.com/WinnieLV/bc250-cu-live-manager.git
cd bc250-cu-live-manager
# Follow README instructions for your distro
```

This replaces the kernel patch method for most users. Use your distro's stock kernel + the live manager. After unlocking, verify with: `sudo cat /sys/kernel/debug/dri/0/amdgpu_gca_config | grep active_cu_number` (note: will still show 24 because the driver initialized with 24; UMR sets registers after init — big_trov).

**June 2026 update:** The live-manager now supports **disabling stock WGPs** (Work Group Processors), not just unlocking harvested CUs. This enables binary search for defective CUs — disable half, test, halve again until the bad CU is isolated (technique by pops1cl). See [10 — Troubleshooting](10-troubleshooting.md) for the full artifact hunting workflow.

### CU Health Testing

**Subtly broken CUs don't always crash (Oct 2026, PSA):** a 40CU/8c board at 2000/4000 MHz ran raster games fine but the graphics pipeline froze (audio kept playing) specifically with ray tracing or HelixSR enabled; dropping back to 24 CU fixed it, and per-CU-set unlock in windowed mode isolated the bad set — "the symptoms can be much more subtle" than artifacts/hangs (u/RicoLycan, 06/10/2026, reddit). Second report: 38 CU board where the last set "hangs up the system the moment I try to enable it" (u/daelikon, 06/10/2026, reddit). Use `bc250-compute-verify.sh` (duggasco) — "This would surely have highlighted the issue" (u/FUUFighter) — and `memtest_vulkan` (GpuZelenograd) was suggested for VRAM-vs-CU separation, but the linked repo URL was reported dead in-thread (u/Calimariae, 06/10/2026) (need confirmation of a live mirror).

Not all CUs are healthy. Bad CUs cause immediate artifacts (green dots, visual corruption) and shutdown when enabled (koloses, meee). Some users can only identify bad CUs via in-game artifacts, not synthetic benchmarks — a board that passes Furmark may still crash in games (pm_me_kitsunemimi). The live manager makes testing much faster — toggle CUs without rebooting and spot visual artifacts immediately.

Boards with scattered harvest patterns (`■■□□■■□□■■`) likely have defective silicon.

**Live-manager method (TUI):** Enable WGPs one by one in the interactive UI and check for artifacts immediately — no reboot needed.

```bash
cd bc250-cu-live-manager
sudo ./bc250-cu-live-manager.sh
# Press 'e' to edit WGP table, toggle unlocked WGPs, test stability
# Press 'f' for full 40 CU dispatch
```

**Batch method (duggasco scripts):** Per-WGP isolation test that reboots for each WGP. More thorough but much slower.

```bash
git clone https://github.com/duggasco/bc250-40cu-unlock.git
cd bc250-40cu-unlock
sudo ./scripts/bc250-cu-health-test.sh start   # 20 reboots, tests each WGP
./scripts/bc250-compute-verify.sh               # quick check, no reboot
```

### CU Fault Detection

Doom: The Dark Ages and CS2 are more sensitive than synthetic benchmarks for detecting borderline CU faults. A board that passes Furmark may still crash in these games with unlocked CUs ((@hojnikb, 25/05/2026) — CS2 sensitivity to unstable cores; see CU-health testing below).

### CU Harvest Map

Check which CUs are active/harvested on your board using the [duggasco/bc250-40cu-unlock](https://github.com/duggasco/bc250-40cu-unlock) scripts (sinh_28065, lux.the.cook):

```bash
git clone https://github.com/duggasco/bc250-40cu-unlock.git
cd bc250-40cu-unlock
./scripts/cu_map.sh                              # Show current CU map
./scripts/cu_map.sh --health results.tsv         # Show map with health overlay
./scripts/bc250-cu-mask.sh --results results.tsv # Generate selective mask config
```

Most boards show the standard 24/40 map (first 6 CUs of each block active). Some users confirmed full 40/40 (dizzey0709, lux.the.cook). ungamead confirmed 38/40 (2 harvested in SE1 SH1).

**YMMV on stability:** nonu0038 tested 3 boards, only 1 ran stable with all 40 CUs. The other 2 had artifacts/crashes. If your board has an irregular harvest map (e.g., `■■□□■■□□■■` pattern), the non-stock CUs are more likely to be defective. Selective masking lets you find a stable subset.

### Selective CU Masking

**Important:** `amdgpu.disable_cu=X.Y.Z` indexes WGP **pairs**, not individual CUs (ungamead, greatapo, itsanarse). `X.Y.Z` = SE.SH.WGP-pair. Example: `1.1.1` disables WGP pair 1 on SE1 SH1 (CUs 3-4 there, NOT CUs 1-2).

CUs are disabled at WGP granularity (pairs). Disabling CU 6 also disables CU 7 in the same WGP. Format: `amdgpu.disable_cu=SE.SH.WGP-pair` (comma-separated).

```
WGP 0 = CU 0,1   (stock active)    — disable_cu=X.Y.0
WGP 1 = CU 2,3   (stock active)    — disable_cu=X.Y.1
WGP 2 = CU 4,5   (stock active)    — disable_cu=X.Y.2
WGP 3 = CU 6,7   (unlocked — test) — disable_cu=X.Y.3
WGP 4 = CU 8,9   (unlocked — test) — disable_cu=X.Y.4
```

Format: `amdgpu.disable_cu=SE.SH.WGP-pair` (comma-separated, added to `/etc/modprobe.d/bc250-40cu.conf`).

```bash
# Mask WGP pair 3 on SE0 SH0 -> 38 CUs
options amdgpu bc250_cc_write_mode=3 disable_cu=0.0.3

# Mask WGP pair 4 across all shader arrays -> 32 CUs
options amdgpu bc250_cc_write_mode=3 disable_cu=0.0.4,0.1.4,1.0.4,1.1.4
```

**Bazzite:** `rpm-ostree kargs --append="amdgpu.disable_cu=X.Y.Z"`
**CachyOS/Arch:** Add to `/etc/modprobe.d/bc250-40cu.conf` and run `sudo mkinitcpio -P` (big_trov).

### Disabling

**If using the duggasco kernel patch:**
```bash
cd bc250-40cu-unlock
sudo ./scripts/bc250-enable-40cu.sh disable   # removes config, reboots to 24 CU
sudo ./scripts/bc250-enable-40cu.sh restore   # restores original amdgpu module
```

**If using the live-manager:** Open the TUI and press `t` (Restore factory WGPs), or:
```bash
cd bc250-cu-live-manager
sudo ./bc250-cu-live-manager.sh stock-dispatch  # restores factory 24 CU layout
```

### 40 CU Crash Behavior (big_trov, codyrainy, cralant, May 2026)

Three distinct crash modes exist when pushing 40 CU limits:

| Symptom | Voltage/Freq | Cause | Fix |
|---------|-------------|-------|-----|
| **OCP hard lock**: monitor standby, reset/power buttons unresponsive, requires power cable pull | 2400 MHz at any voltage | Over Current Protection triggering | Stay at or below 2300 MHz |
| **Hard lock**: monitor standby, reset button fails, power drops to ~20W | >1000 mV at 2300+ MHz | Suspected OCP/VRM limit | Reduce voltage below 1000 mV or lower clocks |
| **Soft freeze**: monitor stays on, reset works, power 130→75W | <1000 mV | Voltage unstable for clocks | Increase voltage by 10-15 mV |

2400 MHz at 40 CU consistently causes OCP hard lockup across multiple boards regardless of cooling (big_trov, codyrainy, cralant). One user with AIO cooling reported 2400 MHz at 1120 mV stable (needs >1100 mV or loses FPS; crashes at 1050 mV). Higher CPU overclock lowers the GPU voltage threshold for hard lock -- this is a system-wide power limit, not GPU-specific (big_trov, hojnikb). Defective CUs can individually clock to 2600 MHz -- the defect is NOT clock capability, likely a global OCP/VRM limit. VRM temps are the hidden bottleneck; thermal adhesive tape is insufficient for VRM cooling (capt.cat_13).

**Additional OCP findings (late May 2026):** Above ~1850-2200 MHz (varies by board), a secondary power limit is tripped causing hard lock where even reset and power buttons fail (big_trov). This is distinct from the voltage ceiling — it's a system-level power limit. A shunt mod may be needed to bypass it (big_trov, May 2026). At 2300 MHz, only ~1025 mV is passable for Superposition on some boards; any higher voltage causes hard lock, any lower causes freeze but remains resettable (big_trov, May 2026).

### PS5 40 CU Patch Confirmed

The BC-250 40 CU unlock patch (`bc250-40cu-amdgpu.patch`) also works on **PS5 Linux** (gennro, via PS5 Linux Discord, May 2026). The jump from 36 CU to 40 CU on PS5 gives approximately 4% more benchmark score. Note: the PS5 hypervisor still runs during Linux, which may limit performance compared to BC-250 results.

### CPU Core Unlock (Jul-Aug 2026 — FUNCTIONAL)

The BC-250 has 6 active Zen 2 CPU cores; the disabled cores are believed to be software/firmware-blocked, not physically fused off. As of late July 2026, functional unlocks now exist via multiple approaches:

**Which method should you use? (decision table)**

| Method | Type | Persistence | Risk | Best for | Details |
|--------|------|-------------|------|----------|---------|
| **4. SMU mailbox tool (gabriwar)** | Userspace + systemd | Re-applied after cold boot by systemd unit | Low — no BIOS flash, warm reboot reverts | **Recommended all-rounder**: 8 cores + 40 CU, ships `test-cores.sh` + ACPI fix installer | Option 4 below |
| 3. Python script (rw-r-r-0644) | Userspace SMU write | Lost on hard shutdown/cold boot | Low | Verifying your cores work before committing to anything permanent | Option 3 below |
| 2. EFI shim (Hexxeh) | Boot shim | Re-applied at every boot | Low — BIOS untouched | Semi-permanent unlock without flashing | Option 2 below |
| 1. Patched BIOS (RescueMei / Forbidden-Darkness) | BIOS flash | Permanent (survives everything; only a reflash clears it) | **Highest** — defective cores require an external programmer to recover | Set-and-forget, AFTER cores are verified | Option 1 below |
| 5. Control center (movacx) | GUI app | — | — | One-click unlock + monitoring in one install | Option 5 below |
| 6. SteamOS toolkit (rpf16rj) | Toolkit | Survives cold boot + SteamOS updates | — | SteamOS users | Option 6 below |

⚠️ **Regardless of method: test the unlocked cores FIRST** (Option 3 script or Option 4 `test-cores.sh`). If the extra cores are defective and you already flashed a permanent BIOS, you need an external programmer to recover (yrouel86, Jul 2026).

**How the unlock works (porocyon, Jul 30 2026):** The Python script sends a mailbox message to the SMN/PSP (Platform Security Processor) through PCIe, which makes the PSP unlock all cores on the next boot. This is **entirely OS-independent** — the same mechanism works on any OS. The exploit bypasses the security check and writes an arbitrary bitmask to the core presence register.

**Alternate bitmasks (0xcats, Jul 30 2026):** The write primitive is not limited to 0xFF. 0xcats tested writing other bitmasks: 0x7F (enables core 3, disables core 7), 0xF7 (enables core 7, disables core 3). This means **7 out of 8 core unlocks are possible** on boards where one specific core is defective — the interconnect to cache may be wrong on that core. Not all boards have the same bad core.

**Non-0x77 core masks (fforduck, Jul 30 2026):** fforduck tested a board with core mask 0x7B (instead of the standard 0x77). The Python script was edited to target this mask and all 8 cores work correctly. If your board has a non-standard disabled-core layout, the script can be modified to match.

**Non-0x77 masks usually mean defective cores (nobulletsfound case, Aug 17 2026):** a board reporting core presence mask **0xB7** triggered the unlock script's warning ("high probability of defective cores - STOPPING!"). Overriding with `-f` booted but produced graphical glitches and crashes — the enabled cores were indeed defective (@caredil_bg, @dizzey0709: the non-standard factory mask likely maps out defective cores). Custom per-core masks (e.g. running only 7 healthy cores) are an in-progress community effort — not available yet (dizzey0709, 17/08/2026). **Update (Sep 2026): superseded** — [evilpotato/bc250-partial-core-unlock](https://github.com/evilpotato/bc250-partial-core-unlock) now delivers "persistent 7c/14t on Bazzite, plus C-state/P-state fix", enabling fused-off cores while parking one defective core (0xD7), no reboot needed; poster notes the method was AI-generated ("I demanded claude make me a method... Then I forced it to publish to GitHub") (.mightymike., 28-29/09/2026) [confirmed: @.mightymike., 29/09/2026]. "Running seven cores does show moderate gains. Better than stock at the very least, still have to watch temps though" (.mightymike., 29/09/2026).

**Safe per-core unlock tool (L33TDUDE, Dec 2026):** [L33TDUDE/BC250-safe-core-unlock](https://github.com/L33TDUDE/BC250-safe-core-unlock) stress-tests each of the two extra CPU cores, keeps only the good one(s) and persists the setup on boot — a packaged version of the 7/8-core masking workflow for boards where only one extra core is healthy (u/l33tdude, 09/12/2026, reddit).

**Bad-core workaround without reflashing (h00man._., 16/08/2026):** on a board where core 3 fails under load, boot with kernel param `isolcpus=6,7` plus a small systemd script that offlines those two threads (core 3) at boot — keeps the 8-core BIOS usable while avoiding the bad core.

**Option 1: Patched BIOS (Permanent)** — [RescueMei/BC250-DXE-SMU-Core-Unlock](https://github.com/RescueMei/BC250-DXE-SMU-Core-Unlock)
- DXE/SMU patched BIOS that enables all 8 cores permanently
- **Now includes unlock option in the CPU configuration section** and official SteamOS boot logo at boot (yrouel86, Aug 1 2026)
- ⚠️ **Verify your cores work first with the Python script** — if cores don't work and you flash the modded BIOS, you're stuck and need an external programmer to recover (yrouel86, Jul 2026)
- RescueMei bought a second BC-250 specifically as an open benchtest for BIOS development (Jul 31 2026)
- **MeiMeiDXE V2.1 (Aug 7 2026):** the [RescueMei/BC250-DXEv2-BIOSMOD](https://github.com/RescueMei/BC250-DXEv2-BIOSMOD) successor adds **auto cold boot** — on compatible boards with constant/standby power (native ATX mod), it powers off the board via RTC-wake scheduling into S5 when a config change (e.g. disabling the 8-core option) requires a cold boot to take effect. Builds custom ROMs with themed boot images; rescuemei now builds and flashes BIOS roms directly on a BC-250 (Jul-Aug 2026)
- **Recommended BIOS (Aug 7 2026):** ForbiddenDarkness' variants of the same firmware are widely recommended — "I would go with @NY's ForbiddenDarkness's version... they do nicer releases" (rescuemei), and they're used by the [AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script](https://github.com/Forbidden-Darkness/AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script) installer with selectable boot images
- **MeiMeiDXE V3 (Sep 28 2026):** [RescueMei/BC250-DXEv3-BIOSMOD](https://github.com/RescueMei/BC250-DXEv3-BIOSMOD) — DXE drivers for ACPI patching, SMU unlock, core unlock, and **manual core selection** (jakdaw., 28/09/2026) [confirmed: @jakdaw., 28/09/2026]. A user who lost PXE/network boot on an older FD 8-CU unlock image recovered by moving to V3 (jakdaw., 28/09/2026). Boot-loop after flashing V3 (stuck at the MeiMeiDXE cold-boot helper) is fixed by entering the BIOS and enabling core unlock + ACPI injection (kgmtl, 29/09/2026).

**Option 2: EFI Shim (Semi-Permanent, No BIOS Modification)** — [Hexxeh/bc250-efi-core-unlock](https://github.com/Hexxeh/bc250-efi-core-unlock)
- EFI boot shim that unlocks cores at every boot without touching the BIOS
- Add to the EFI boot partition and add to boot targets (NVMe steps in progress by Hexxeh, Jul 2026)

**Option 3: Python Script (rw-r-r-0644)** — [rw-r-r-0644/bc250-core-unlock](https://github.com/rw-r-r-0644/bc250-core-unlock)
- The original unlock script. Sends the SMU mailbox message directly from Linux userspace
- ⚠️ Does not survive hard shutdown — if the board crashes, it reverts to 6 cores (dizzey0709, Jul 30 2026)
- Best for verifying your cores work before committing to the permanent BIOS mod

**Option 4: SMU Mailbox 0x98 Tool (gabriwar, Aug 2026)** — [GabriWar/bc250-core-cu-unlock](https://github.com/GabriWar/bc250-core-cu-unlock)
- Full Linux tool for unlocking **8 CPU cores AND 40 CU** without a BIOS flash: `status`/`apply`/`install` subcommands, plus a systemd unit that re-applies the mask after cold boot
- Mechanism: writes the core-enable bitmask register **`SMN 0x0115A870`** (factory `0x77` = 6 cores, `0xFF` = 8 cores) through an **SMU mailbox message `0x98`**, reached via the PCI config index/data pair `0xB8`/`0xBC` on device `00:00.0`. Same register/primitive family as the Python script, packaged with validation
- **Warm vs cold reset:** a warm reboot (`reboot`) preserves the unlock; a cold boot (`poweroff`, PSU switch) reverts to `0x77` — a guaranteed escape hatch. The systemd unit handles the cold-boot case (never auto-reboots; an early version that did bootlooped a board)
- **`test-cores.sh`** runs per-core `stress-ng --verify` (20s/core, ~3 min) — on the author's board the two unlocked cores (3 and 7) were 100% healthy, spread ±0.3% (7-zip +26.9%: 53,610 → 68,039 MIPS)

**Quick start (unlock + verify):**

```bash
git clone https://github.com/GabriWar/bc250-core-cu-unlock
cd bc250-core-cu-unlock

sudo ./bc250-8core-unlock.sh status     # show current core mask (factory 0x77 = 6 cores)
sudo ./bc250-8core-unlock.sh apply      # unlock now (then: sudo reboot — warm reset preserves it)
./test-cores.sh          # per-core health sweep, 20s/core (~3 min)
./test-cores.sh 60       # longer, more thorough sweep
sudo ./bc250-8core-unlock.sh install    # persist across cold boots via systemd unit
```

Requires `stress-ng` and 8 cores already visible (run the unlock first). Interpretation: `failed > 0` on any core → that core produces WRONG results, do not use; one core far below the median → marginal silicon, re-test at stock clocks; spread within ~1% → normal binning.
- ⚠️ **Re-tune overclocks after unlocking** — two extra cores change load-line droop, thermals (82.4°C Tctl at stock under 16-thread load), and the CPU/GPU shared power budget. An old curve is no longer valid; a voltage stable at 6 cores can be marginal at 8
- ⚠️ **GPU clock monitoring breaks after 8-core unlock** — see the metrics fix notes below. The repo bundles higorprado's SMU telemetry patch under `kernel/`
- Also ships a **ready-to-flash 8-core BIOS** (`bios/`, P5.00_clv base with the unlock driver and a custom boot logo) and an ACPI fix installer — see the ACPI section below
- The SMU mailbox mechanism bypasses the signing requirement — "you can make arbitrary modifications without signing" (thelamer, Aug 6 2026)

**Option 5: movacx/bc250-control-center (Aug 2026)** — [movacx/bc250-control-center](https://github.com/movacx/bc250-control-center)
- Linux control center bundling monitoring, GPU SMU control, CPU OC, fan PWM control and 40 CU tools — includes a one-click 8-core unlock (skcanss used it for the core unlock, Aug 2 2026). Single install for most unlock needs

**Option 6: SteamOS Real Toolkit (Aug 2026)** — [rpf16rj/bc250-steamos-real-toolkit](https://github.com/rpf16rj/bc250-steamos-real-toolkit)
- Bundles the SteamOS 40 CU unlock together with the 8-core unlock; the 8-core state **survives a cold boot without a BIOS flash** and survives SteamOS updates (luciud, Aug 7 2026: "It nice especially since the SteamOS 40CU unlock comes with the 8core and survives a cold boot without needing a bios flash... It even survives steamos updates too")

**8-core GPU metrics fix options (Aug 2026):**
- **keroppl_wizard patch (Jul 30 2026):** [bc250-cyan-skillfish-8core-metrics.patch](https://github.com/keyboardspecialist/bc250-steamos/blob/master/bc250-audio-fix/bc250-cyan-skillfish-8core-metrics.patch) — kernel-level fix, compatible with 6 and 8 core configs
- **`fix-freq` governor option (filippor, commit `be9537f`, Aug 2026):** the `cyan-skillfish-governor` gained a userspace `fix-freq = true` option that fixes the 8-core GPU clock reporting via bind mounts — no kernel patch needed (thanks to punsh). See [06-gpu-governor.md](06-gpu-governor.md)
- **higorprado telemetry mapping:** [higorprado/bc250-8core-telemetry-report](https://github.com/higorprado/bc250-8core-telemetry-report) — reverse-engineered the 8-core SMU metrics layout (the 8-core per-core arrays displace `GfxclkFrequency` in the fixed 116-byte metrics table, so the driver reads a residency counter instead of a clock)

**8-core ACPI fix required after unlock (Aug 2026):** The community ACPI fix (`bc250-acpi-fix`) declares one processor object per *thread*, and the 6-core tables stop at `C00B` (12 threads). Once all 8 cores are active you have 16 threads, so **CPUs 12–15 get no cpuidle states at all** — they cannot enter any C-state and burn power at idle. [mendesrr/bc250-acpi-fix-updated-8c](https://github.com/mendesrr/bc250-acpi-fix-updated-8c) rebuilt the tables to extend the declarations to `C00F` (16 threads). The gabriwar tool wraps this in `bc250-acpi-fix.sh` (`status`/`install`/`revert`), which fetches the 8-core SSDTs, backs up your tables and rebuilds the initramfs (Arch/CachyOS/mkinitcpio). For Bazzite/SteamOS, follow the README in the source repo. Verify with `cpupower idle-info` or check for missing C-states.

**Unified ACPI fix repo (e_tho, 15/08/2026):** [e-tho/bc250-acpi-fix](https://github.com/e-tho/bc250-acpi-fix) consolidates the unmaintained original plus the forks, and adds fixes none of them had: enables **C1/C2 idle states**, **8 frequency-scaling steps from 800 MHz to 3.2 GHz**, stubs the undefined control methods that throw errors at boot, and replaces the broken idle state table (rw_r_r-0644's approach) instead of adding a second one alongside it. Works on 6-core *and* 8-core boards on every BIOS release; tested idle at 800 MHz → boost ~3.5 GHz. Note: if running a BIOS with built-in ACPI tables (The Mei™'s), disable ACPI injection in firmware setup first. C1 does real work (core halting); no measurable power saving from C2 (e_tho, 16/08/2026).

### 8 Cores ≠ 6 Cores: The Full Process (Aug 2026)

Unlocking to 8 cores is not a drop-in change — the board, ACPI, governor and OC all need rework. The community consensus process that emerged this week:

**1. Test your cores first, then flash.** The BIOS mod is now the dominant method (rescuemei: "I just use a bios mod for unlocking them on my bc250s since I know their cores are good", Aug 13 2026), but it is mandatory to verify the unlocked cores *before* committing to a flash: "TEST YOUR CORES WITH @rw-r-r-0644'S SCRIPT BEFORE FLASHING THE BIOS TO ENABLE THEM" (rescuemei, Aug 13 2026). The BIOS mod "does the same exact unlock and warm reset, just faster and at boot" (rescuemei, Aug 13 2026), and "only enable the 8 core unlock if your system is stable at 8 through the script" (rescuemei, Aug 13 2026). If the extra cores are defective and you flashed the BIOS anyway, you must recover via external programmer.

**2. Apply the ACPI fix — and accept a small FPS cost.** The 6-core ACPI tables stop at 12 threads (`C00B`); 8 cores = 16 threads, so CPUs 12–15 get no cpuidle states (see the ACPI section above). Several users report the ACPI fix has a measurable framerate hit: dbkretro (Aug 10 2026): "I get a perf drop from solid 60fps to 52-55fps on RE4 with ACPI on in the BIOS, same as when I tried it in software" and "Your mileage may vary with ACPI, at least a few of us have found it can hit the frame rate" (Aug 13 2026). dizzey0709 (Aug 10 2026) noted reduced FPS in GPU-intensive tasks after enabling 8 cores + ACPI together, and wondered if ACPI's clock management conflicts with the governor — no consensus yet. The BIOS-built-in ACPI fix uses the same tables as the software one (rescuemei: "Yeh, it's inserting the same acpi tables", Aug 10 2026), so the FPS behavior is equivalent.

**3. Re-tune the CPU OC.** The unlocked 8-core config changes load-line droop, thermals and the shared CPU/GPU power budget. seb061492 (Aug 4 2026) found an OC stable at 6 cores (4 GHz) crashes in Unigine at 8 cores — even at 3.5 GHz — unless the governor/SMU service is disabled entirely (likely a marginal unlocked core, baalah: "bad cpu core"). Typical working 8-core configs this week: 3.5–3.85 GHz CPU (sho.ta: 8 cores @ 3.85 GHz 1150 mV for RDR2) vs 4.0–4.1 GHz common on 6 cores. mitchthepreacher (Aug 13 2026): OCCT's Combined setting (CPU+GPU together) throws errors at CPU 4 GHz — "I should probably back off... Don't seem to have any issues in games." Stress test the combined load, not just single-core.

**4. Expect +10-12°C and higher power draw.** felingreenleaf (Aug 12 2026) measured MK1 at 54–58 FPS on 6 cores vs 59–60 FPS on 8 cores — "about a 10-12C difference" in temps. buzzynoob (Aug 6 2026): "Since the new core unlocks the power draw has increased". Factor both into your cooling and PSU margin.

**5. Re-enable GPU metrics** via the `fix-freq` governor option or the kernel patch (see the metrics fix options above and [06-gpu-governor.md](06-gpu-governor.md)) — the 8-core per-core SMU arrays displace `GfxclkFrequency`, so `pp_dpm_sclk` shows nonsense until fixed.

**6. Defective-cores contingency.** Not every board unlocks cleanly: fforduck (Aug 3 2026) has cores 4 and 5 that pass stress tests yet misbehave in some games — he pins Steam to use all cores *except* 4 and 5 (partial masks are supported, see alternate bitmasks above). If a single core is bad, the 7-of-8 mask (`0x7F`/`0xF7`) is a valid target.

**Why this is not a "just unlock" switch:** the 6-core vs 8-core difference is not only the two extra cores — ACPI cpuidle coverage, GPU telemetry layout, load-line response and thermal envelope all change. Users who enable 8 cores without the ACPI fix burn power at idle on CPUs 12–15; users who skip the metrics fix get wrong GPU clock readings; users who skip re-tuning risk instability at old OC voltages.

**Auto-activation script (qwert9811, Jul 2026):** A community script checks for 8 active cores on cold boot, runs the unlock Python script if needed, and reboots (with a reboot counter to prevent infinite loops). Works on CachyOS desktop.

**Game mode shortcut (dbkretro, Aug 1 2026):** The unlock script can be added as a non-Steam game in game mode — tap the icon, it runs the unlock steps and reboots. Requires sudoers entry to avoid password prompts.

**Silicon lottery (0xcats, Jul 30 2026):** Of 5 boards tested, 1 could not reliably boot with all 8 cores (crashes or hangs during POST). That board had core mask 0x7E — core 0 defective. Roughly **80% success rate** in this small sample. Boards that fail POST with the unlock typically need an external programmer to recover.

*Credits: RescueMei (@The Mei™, patched BIOS, test-before-flash guidance), Hexxeh (EFI shim), qwert9811 (auto-activation script), rw-r-r-0644 (Python unlock script), 0xcats (alternate bitmask testing), fforduck (0x7B mask testing, partial-mask gaming workaround), keroppl_wizard (8-core metrics patch), dbkretro (game mode shortcut, ACPI FPS cost report), jwagnervaz (independent BIOS rev eng, 4700S testing), yrouel86 (verification guidance), zedan015 (non-standard core layout testing), porocyon (SMN/PSP mechanism explanation), dizzey0709 (hard shutdown behavior), gabriwar (SMU mailbox 0x98 unlock tool), filippor (fix-freq governor option), punsh (fix-freq discovery), higorprado (8-core SMU metrics layout), mendesrr (8-core ACPI tables), movacx (control center), rpf16rj (SteamOS toolkit), luciud (SteamOS persistence report), skcanss (unlock persistence testing), buzzynoob (power draw), alexxxor_ (BIOS hash mismatch), midlifediy (EFI-vs-BIOS observation), j0shm1lls (bad-core report), vadym557 (boot failure with bad cores), felingreenleaf (8-core temp delta), seb061492 (8-core OC regression report), mitchthepreacher (combined stress report), sho.ta (8-core RDR2 config).*

### SMU Firmware Reverse Engineering (Jul 2026)

The [bc250-collective/amd_smu_reverse_engineering](https://github.com/bc250-collective/amd_smu_reverse_engineering) project is reverse engineering the SMU (System Management Unit) firmware — the tiny microcontroller on the APU die that handles power, voltage, frequency, and thermal management. The SMU is a PS5-customized variant (not the standard AMD SMU), which is why standard tools like ZenStates-Core don't work.

Key findings so far:
- The BC-250 has **one SMU** for both CPU and GPU (unlike standard Ryzen which has separate ones)
- SMU firmware is Xtensa-based and can be extracted from BIOS using PSPTool
- Ghidra scripts map SMU message handlers — message IDs match the amdgpu driver's `smu_v11_8_ppsmc.h`
- The SMU has a cooperative scheduler with task states (READY, WAIT_LOCK, SLEEP, WAIT_EVENT, SUSPENDED)
- Sony customized the SMU for PS5 sleep mode — the sleep commands are unmapped/unknown on BC-250

**Why this matters:** Unlocking SMU commands could enable CPU overclocking (currently limited to ~4 GHz via `bc250_smu_oc`), proper sleep/suspend mode, and finer power management. ded811 is actively working on sleep mode through SMU analysis. keroppl_wizard is using AI-assisted BIOS ROM analysis.

*Credits: ded811 (SMU research, sleep mode), big_trov (repo discovery), keroppl_wizard (BIOS ROM analysis), keyboardspecialist (SMU-FINDINGS.md).*

### 40 CU Kernel Build Warnings

- Default governor clocks/voltages are designed for 24 CU. Reduce clocks to ~1850 MHz for 40 CU to avoid board damage (erewego).
- `nct6687` module often missing from custom kernels → fan RPM not reported. Reinstall governor after kernel change (erewego, fallenmask).
- `xone-dongle` module may be missing → wireless Xbox controller broken (kurozip).
- MangoHud may show 0% GPU usage after kernel update (fallenmask).
- `cu_health_check.sh` causes boot loops on some boards. Use `cu_check.sh` from nonu0038 instead (realdern, lil_gabo, essdee4336).

### Credits

duggasco (research, repo), filippor (independent testing, ignore_cu_harvest), scallion_9883 (benchmarks), vinnijs.dev (bc250-cu-live-manager), faithy2386 (P4.00 BIOS discovery, flashrom testing), meee (CU artifact detection), pm_me_kitsunemimi (game-based CU testing), Claude/Codex (SPI register discovery), kilrah (disable_cu masking), hojnikb (harvest maps), koloses (bad CU testing), essdee4336 (thermal), big_trov (stable verify), codyrainy (build test).

---

## Research & Active Projects

### VCN Hardware Video Decode

**Status:** Active research — major progress Aug-Sep 2026. VCN 2.0.3 is confirmed **present and NOT harvested** (IP discovery, instance 0, harvest=0), but the Linux driver deliberately skips its registration. The problem is diagnosed as a **power-path issue, not a codec or firmware issue**.

**Root cause (thelamer, Aug 14 2026):** On Cyan Skillfish (GC 10.1.3) `adev->pg_flags = 0`, the board has **no `dpm_set_vcn_enable` callback**, and generic SMU code returns success when that callback is absent. `vcn_v2_0_start()` then proceeds into VCN PGFSM/MMIO accesses assuming power-up succeeded — but **VCN is still physically powered down**, so touching the block hard-locks the machine. "This is increasingly looking less like 'VCN fused off' and more like unused IP that AMD simply didn't wire up in the BC250 software stack" (thelamer, 14/08/2026).

**Working theory (Jobs, per thelamer):**
- **Job 1:** recover the missing BC250/Cyan Skillfish VCN power-on mechanism — an omitted SMU message mapping or a direct power/isolation register sequence. Success criterion: keep the machine alive and get VCLK to move from 0.
- **Job 2:** once provably powered, re-enable the VCN 2.0.3 driver/firmware path and bring up rings/decoding.

**Progress (Aug 13-15 2026):**
- paul_lionking got amdgpu to recognize VCN 2.0.3 and load Navi VCN 2.0 firmware (`navi10_vcn.bin` aliased as `vcn_2_0_3.bin`; Navi10/12/14 blobs are byte-for-byte identical); the machine stays stable when init stops before `amdgpu_vcn_resume()`. On a normal boot SMU reports: VCN Powered down, VCLK = 0, DCLK = 1111.
- paul_lionking extracted the resident BC250 SMU/MP1 PMFW from the BIOS (Xtensa, v88.6.0) and reverse-engineered the message dispatcher: raw SMU command `0x2A` is NULL in the BC250 table; undocumented public commands are `0x1F`, `0x20`, `0x26` (none looks like a VCN power switch). `smu_v11_5_ppsmc.h` defines `PPSMC_MSG_PowerDownVcn 0x8` / `PowerUpVcn 0x9` — bjaan: "most probably 0x8 and 0x9 are the messages to disable & enable power to the VCN block... they're just not implemented for the BC-250 version 11.8".
- rw_r_r_0644 (Aug 15 2026): "We have fully arb code execution on the SMU at runtime via a bug in one of the message handlers" — appears exclusive to Cyan Skillfish (PS5/coreboot have an extra bound check). Can set arbitrary clocks/voltages (incl. ~2 GHz GDDR6) and write core masks. Possible path to power-up the VCN from the SMU; exploit cleanup pending.
- Historical context: holde and Angablade got the SMU to wake the VCN block ~a year ago (one malformed frame via ffmpeg) but did not publish the SMU command. holde (Aug 14 2026): firmware is signed **by AMD, not Sony** — corrects earlier doc statements blaming Sony.

**Progress (Aug 17-24 2026):**
- bjaan (14/08/2026) mapped the CH3 SMU message-handler table and found an unused message `0xA4` slot plus a dormant PMFW handler at offset `0x1c1a0` that feeds `0x309b4` — a substantial platform/power transition routine. Registering the handler alone (without sending A4) hung the machine during boot — rules out that activation route but confirms a genuine dormant control path exists.
- bjaan (15/08/2026): direct VCN firmware loads (`navi10_vcn.bin`, bypassing PSP) all end in system hang. His traced builds show the direct-load patch bypasses PSP authentication, places firmware in the VCN buffer, and initialization progresses all the way into `vcn hw_init` — it still hangs when the decoder ring is first exercised.
- dantistnfs (18/08/2026), power-on validation criteria: status register reports powered on + VCN operating frequency enabled + firmware loading no longer crashes (firmware gets rejected by PSP with error `0xffff0008` for others). rw_r_r_0644 built an RPC-style patch that can call any SMU function from Python (published in [bc250-smu-unlock](https://github.com/rw-r-r-0644/bc250-smu-unlock)).
- thelamer (19/08/2026): shipped unlock + the new power-on method as helpers in [bc250-lab-image v0.3.0](https://github.com/thelamer/bc250-lab-image/releases/tag/v0.3.0) as a dedicated POC platform ("if this works it will be a combination of smu commands, custom kernel, and possibly customization to libva").
- **Status summary (yrouel86, 24/08/2026):** "Firmware loading has been solved AFAIK, the issue that remain is to properly turn on and initialize the VCN, powering it seems to have been solved but there's another gate to solve" — the full chain is not complete yet.

**Progress (Aug 24 - Sep 1 2026):**
- rukkusireland / daveconde (24/08/2026): created [bc250-vcn-enable](https://github.com/daveconde/bc250-vcn-enable) with a full [VCN2 register map](https://github.com/daveconde/bc250-vcn-enable/blob/main/vcn2_register_map.md). Decoded the PSP t28 firmware blob: fw_type 13 = VCN0, fw_type 58 = VCN1. On a working card, loading VCN firmware makes the PSP write 1 to SMN `0x0900c004` (cold reset register for UVD) via `svc #0x7c` — on the BC250 the fw_type-13 load is rejected (`ITEM_NOT_FOUND`), so this write never happens and the island stays clamped. This is "the best candidate yet for the root clamp release" (rukkusireland, 24/08/2026).
- rukkusireland (29-30/08/2026): VCN1 is a dead end — no 2nd IP discovery entry for HWID 12. Type 58 in the t28 blob may be leftover code from another chipset. PS5 has multiple VCN instances, so the missing discovery data hypothesis remains open.
- mergeconflicted (01/09/2026): investigating CVE-2023-31316 against the BC-250 PSP type-13 save/restore path. Experimentally confirmed: during restore, attacker-controlled data is copied into the PSP-protected GPU firmware region before HMAC validation — a verified protected-memory write primitive. However, the PSP's `saved_len` variable is never properly initialized (contains garbage instead of `0x62940`), so restore faults before reaching firmware-release/activation. Updated to P5 BIOS and PSP reload files were accepted, but the clamp still did not release.
- mergeconflicted (02/09/2026): the random values in the CVE were related to a fix in P5 — using P5 BIOS allowed PSP reload files to be accepted, but the clamp persists. Current investigation: how to correct or bypass `saved_len` so the restore can complete after planting the Navi VCN firmware.

**Progress (Sep 2–14 2026):**
- **Cold reset probe in HW (rxl8819516, 03/09/2026):** writing `1` to cold reset register `SMN 0x0900c004` via standard PCI config SMN reads `0xffffffff` (blocked), but via SMU fw-window `smn_write32` works `0↔1`. Full sequence `assert 0 → stage fw → release 1` toggles the bit, but **VCN MMIO stays `0xffffffff`**. Replayed 5-entry table at `0x00E188D8` (`0x0902F914=0x1FFF` etc.) — all writes landed, no MMIO change. Notes: TMR 4 MB at `0xf41f800000` drops host writes (only descriptor header at `tmr-0x1008` writable); wedges to avoid: msg `0x60`, feature bit 17 via `0x3C`, read `0x0001F8A4`, write `0x06900900` (all hard-wedge SMU). Conclusion: SMU side satisfied (clocks programmed, power sequencer happy, reset toggled) but **hardware isolation gate still slammed shut** — needs PS5 Linux register/TMR baseline diff (rxl8819516, 03/09/2026) [confirmed: @rxl8819516, 03/09/2026].
- **Gate analysis (rukkusireland, 03–06/09/2026):** converted t02/t28 PSP firmware to C for model analysis; VCN load/clamp release is in `AUTOLOAD` not `LOAD_IP_FW`, follows TOC loading pattern. TOC blob hidden in SOS blob per Linux driver headers (pan_rijovich, 04/09/2026) — likely in `t44`. Gate table is `t02 fw-table @0x286000 magic 0x5244 31 entries` — producer `FUN_000115b6→FUN_0000fc50` issues `svc #0xf2` per entry; walker `0x12B08` drives registration chain that populates op arrays — **op-id-8 element is the only thing that emits `t28 tag 0x1024 → 0xc096 → loader 0xce90 → clamp release 1 → 0x0900c004`**. If type-13/VCN entry absent from `0x5244` table, no op-id-8 registered → silent BIOS disable; 31 entries (odd) suggests originally power-of-two/full set (rukkusireland, 05/09 18:16) [confirmed: @rukkusireland, 05/09/2026].
- **2-byte BIOS patch proposal (thelamer, 04/09/2026):** error `0x80000203` is not signature failure but **feature-disabled gate check** — gate byte lives in PSP-private SRAM at `0xe18b70` (unreachable from host via SMN/GPCOM), t28 is unsigned at `$PS1` container (16 zeros at signature field). Patch: at file offset `0x9970F4` change `B4 B1` (`CBZ r4`) → `00 BF` (`NOP`) to permanently bypass gate check (thelamer, 04/09 15:22). After patch, `LOAD_IP_FW type 13` would proceed to real validation — Status `0` would write release sequence (`0x0900c004 + 0x1f8a4 + enable banks`) and open MMIO, `0xFFFF00xx` would reveal TEE check failure (thelamer, 04/09 15:22–15:24). Tested by benpeterson401185 (`05/09 00:03` — *that did not work. haven't gotten any AI bios to actually work*) [confirmed: @benpeterson401185, 05/09/2026] — AI-generated BIOSes fail to boot, but automated setup proficiently cold-boots wedged BC-250.
- **PSP privileged CE via APCB→ABL→SVC hijack (mergeconflicted, 04/09 17:33):** goal privileged code execution on PSP via APCB parser overflow forging ABL object. **Proven:** overflow reaches forged object, attacker instructions execute inside ABL and return safely, PSP services can R/W CCP registers and submit real CCP descriptor with completion and copy between ABL-local addresses. **Not yet proven:** privileged PSP memory access — latest attempt to read exception-vector area failed and required external recovery. Once that boundary solved, install minimal privileged handler via SVC exception, demonstrate, restore, and boot normally — intended for VCN gate flip (mergeconflicted, 04/09 17:33) [confirmed: @mergeconflicted, 04/09/2026]. Parallel approach: PSP function-call injection similar to SMU primitive (rukkusireland, 05/09 05:43) — mostly dead ends that day (05/09 16:17).
- **Kernel module + simulator (benpeterson401185, 06/09 07:30–07:51):** `bc250sim.tar.gz` BIOS simulator + patches `0001-ungate (registers VCN2.0+JPEG2.0 for UVD 2.0.3 → navi10_vcn)` + `0002-direct-load (amdgpu_vcn_fw_load_via_psp() returns false → direct-MMIO ucode path)` + `amdgpu.ko.new` 30 MB for `linux-7.1.5` (vermage `7.1.5-0-stable`). Proven load: `modprobe drm_display_helper ttm amdxcp ... && insmod /root/amdgpu.ko.new` — SMU message surface now enumerated from two directions (static call graph + live table dump) and exhausted; clamp is at PSP root (`gate byte 0xe18b70 + 0x09-frame window release`) and `escalation.bin (APCB→ABL→SVC-hijack → flip gate byte)` remains the one live lever (benpeterson401185, 06/09 07:17). Also `vcn_arm_fire.py (0x13ED8=1 + msg 0x1d)` + `vcn_engage.py (ENABLE=1 + ctrl gate release)` shared for testing (06/09 07:30).
- **Insider context (holde, 05/09 17:43–18:59):** ex-AMD Angablade + holde previously powered VCN up and got garbage frames via one malformed ffmpeg frame, but stopped for time/legal reasons before fw load. Sony customizations are SW-only — VCN itself is bog standard VCN (not VCN 3.x with AV1); strategy is stealing Steam Deck (Vana) VCN fw/headers for cross-reference (Deck is VCN 3 / Navi, BC-250 is VCN 2.0.3 but close enough). hele confirms VCN 2.0.3 is just rename without AV1 bump (05/09 18:20).

**Progress (Sep 14–26 2026):**
- **Vulkan-compute encode stopgap (simpmix, 16–17/09/2026):** `simpmix/bc250-encoding-decoding-fix` (v0.4.0–v0.4.2) is a VA-API driver that encodes H.264/HEVC with **Vulkan RDNA 2 compute shaders — it does not turn on the VCN block**. It is reported working for `ffmpeg` VA-API and was added as an option in the SteamOS toolkit, but it falls back to software encode under Sunshine/Moonlight, the CPU saving over a plain software encode is only ~2% (holde), and its bundled `bc250-audio-fix` DKMS module can race the in-tree audio driver (see [10](10-troubleshooting.md)). The driver's own author calls it a stopgap (mix2.6, 16–17/09/2026; dmooney65, 13/09/2026; shalasere/holde, 13/09/2026; _mastag, 25/09/2026) [confirmed: @_mastag, 25/09/2026].
- **PSP route to VCN power-on (shalasere, 15–16/09/2026):** shalasere is publishing run results at [Shalasere/bc250-vcn-research](https://github.com/Shalasere/bc250-vcn-research) and reports "leveraging a 'bug' mentioned in the vcn channel to write some psp stuff… to make the vcn power on and start talking" (16/09/2026) [confirmed: @shalasere, 16/09/2026].

**Progress (Sep 26–Oct 9 2026):**
- **H.264 encode demonstrated outside Linux (holde, 04/10/2026):** holde announced "OH MY GOD IT'S DONE, IT WORKS" — VCN H.264 encoding functioning via "a driver that I signed that wakes up the block correctly … as well as a slightly tweaked BIOS"; he theorizes the #vcn thread stalls because "VCPU is still expecting a cryptographic check that isn't bypassed yet" (04/10/2026) [confirmed: @holde, 04/10/2026]. Caveats he reported himself: H.265 "just gives me garbage" / crashes ffmpeg; "it is janky as fuck and in it's current state the machine doesn't survive a reboot"; the driver is "a closed source version of AMD's GPU driver" (not a Windows kernel driver); ~4 ms H.264 encode at 1080p 12–15 Mbit — lower latency than the Vulkan stopgap but "performs slightly worse than the Vulkan encoder, at least at the moment" and VCN "uses a *lot* of memory bandwidth" (04/10/2026). Not published; proof-of-feasibility only.
- **Why the VCPU never runs (VCN thread, 25/09–08/10/2026):** the block powers on and registers come alive, but the VCPU never fetches instructions — `UVD_STATUS.VCPU_REPORT` stays unset (rukkusireland, 29/09/2026). The disable is **firmware-written, not fused**: the UVD-disable fuse at SMN `0x5D928` reads `0x0005D928 → 0x10c6` with the three disable bits clear (uhthomas, 30/09/2026); `CC_UVD_HARVESTING = 3` is written by boot firmware during power-up sequencing, "a VCPU-programmed config latch, not a pure efuse mirror" (rukkusireland, 28/09/2026). PSP `LOAD_IP_FW` (cmd 13) consistently returns `0xffff0008` with zero placement address (gennai0211, 26/09/2026); the V3 BIOS KDB checked for VCN has 3 entries and is **missing the usage-6 entry** the Steam Deck's KDB has (rukkusireland, 25/09/2026). de_w23's BIOS decompilation is "mostly done" and identified navi12's missing case-0x13 VCN power-on sequence as the one genuinely absent element (28/09–08/10/2026). Boot ROM write chain mapped: `0x5db24 → 0x0100c028 → 0x200 → 0x0100c034 → latch → 0x1f81c = 3` (phish32786, 01/10/2026).
- **Silicon binning context (dreamtheduk, 08/10/2026):** claim that Cyan Skillfish was made in three runs and the first run had "only 40% pass" — consistent with many boards being binned for VCN defects [confirmed: @dreamtheduk, 08/10/2026]. The PS5 VCN patch does not apply directly because PS5 does not harvest VCN (7xkq, 08/10/2026).
- **Coordination hubs:** community lab site [hciengr.github.io/bc250-vcn-community](https://hciengr.github.io/bc250-vcn-community/) (shalsere, 02/10/2026) and Linux enablement research repo [m2jgh8tg7r-bot/bc250-vcn-linux-research](https://github.com/m2jgh8tg7r-bot/bc250-vcn-linux-research) (gennai0211, 26/09/2026).
- **Staff moderation (realderyn, 05/10/2026):** "I'd like everyone to refrain from discussing the ps5 compatibility layers and to refrain from posting any ps5 reverse engineering material here" — expect less PS5-adjacent VCN material in the server for now.

**Progress (Oct 9–22 2026):**
- **First driver-level VCN enable is packaged.** MastaG ported the ps5-linux VCN power-on patch (@rmux, PR #38 in the ps5-linux patches repo) to the BC-250. It ships **only in `linux-cachyos-rc-bc250`** (stable/BORE kernels unchanged) and is opt-in: `sudo pacman -S bc250-vcn-fw` → `sudo limine-mkinitcpio` → reboot. The `limine-mkinitcpio` step is required because the GPU driver loads from the initramfs and won't see the firmware otherwise. The blob is ps5-linux's for the same silicon (AMD license text) and is **not** in linux-firmware; without the package the kernel simply leaves the video block off (_mastag, 08/10/2026) [confirmed: @_mastag, 08/10/2026].
- **Hardware reality (critical caveat): only ~40% of boards can ever light VCN up.** holde: "out of the 9 I have, only 4 have a block that even power up… ~60% failure rate (40% success rate)" (09/10/2026), correcting an earlier mis-stated 70%; dead blocks "are so off that it will just hang if you look at the registers." Reinforced by the IP-discovery research: a captured `VCN 2.0.3 harvest=0` "doesn't prove the block is physically healthy or rule out defective" (kalpakprod/bc250-vcn-psp-findings, shared by lildebil0, 09/10/2026). So a completed VCN driver will still not work on most units.
- **PSP still refuses the firmware.** "The board's PSP refuses the VCN firmware, so the next test kernel loads it directly instead" — still off by default in the RC kernel (_mastag, 09/10/2026); early RC reports are mixed and "it's possible he just has a broken vcn" (hojnikb, 08/10/2026).
- **H.265 root cause identified.** holde "did figure out why H.265 wasn't working with my driver — I initialized all the registers as if they were the same, but apparently they are not" (09/10/2026). Per-codec register sequences differ; H.265 stays non-functional until each is initialised correctly (refines the "H.265 broken" line in README/14 — the cause is now known, not just a flat failure).
- **SMU firmware load semantics (rescuemei, 20/10/2026):** "SMU firmware is only verified on the initial load, after that it's free game," but "it is reloaded from the rom during any reboot, so anything you inject won't persist after warm resets"; a dead SMU means the board "can't power off or restart on its own — the only way to recover is a cold reboot." (This is the mechanism the in-SMU governor payloads, injected from a DXE driver, rely on.)
- **Cautionary brick + recovery (bjaan, 20/10/2026):** patching the *signed* SMU blob in the BIOS (adding code, re-hashing) to enable VCN bricked a board. Recovered by clipping a CH341A SPI programmer (SOIC8 test clip) to the **BIOS_A1** chip: `flashrom -p ch341a_spi -r read1.rom` read twice to confirm contact, then `flashrom -p ch341a_spi -w bios-backup.rom`. See [10 — recovering a bricked board](10-troubleshooting.md).
- **SMU → SPI-flash debug channel (rw_r_r_0644, 21/10/2026):** "the SMU can read/write SPI flash pages and this can be hackily used to get output out of the SMU when x86 cores are dead" — encoding bits as timing/delays rather than page content ("lolserial"), useful for reading SMU state after the host is gone.

**Progress (Oct 22–29 2026):**
- **What the block actually is (holde, 23/10/2026):** "the VCN block is actually NOT based fully [on VCN 2]" — it is a stripped-down VCN2 relabelled **2.02**, while the Xbox Series S/X "got full fat VCN3". He also confirms that on most of his boards "VCN was harvested… I don't know if they blew the efuses on them or if they're just disabled/stripped in the firmware". dan2wik disputes the "closer to VCN1" reading: "it's identified as a VCN 2.0.3 IP block" and "functionally behaves and is initialized much more like a vcn2" [confirmed: @holde, 23/10/2026].
- **New research target — MP2/3/4 (dan2wik, 27/10/2026):** only **MP0/1 (PSP/SMU)** are enabled; the APU's **TEE, A53 cores and fusion hub (MP2/3/4)** are not. "I gave it clocks and power and it was actually accepting writes unlike the vcn." Potential use: offloading SSD/DirectStorage-style data movement, "more fps during CPU-bound" play, though the PCIe 2.0 x2 M.2 link is the harder bottleneck (nicolodeva, 29/10/2026). Research thread planned.
- **Keys catalogued (punsh1734, 24/10/2026):** KDB verification root is **RSA-4096**, the VCN firmware verification key is **RSA-2048** — recorded as the signing surface any BIOS-side unlock has to satisfy.
- **The "most boards are VCN-defective" narrative is contested.** thelamer: "There is no binning evidence that there was a high VCN failure rate for this generation… no skus exist without a VCN from this gen which would exist if there was some kind of failure rate" (27/10/2026); big_trov: "Unless you have a signed document from amd and tsmc then you literally have no idea why your apu was rejected" (27/10/2026). Counter-position from holde (09/10/2026) still stands as field observation: only 4 of his 9 boards power the block. Keep the "~40% of boards" figure as a field estimate, not a fabrication-yield fact (open question).
- **Progress (Nov 10–25 2026):**
  - D-Ogi is **still working on VCN** ("I don't know about others but I am still working on it", 18/11/2026, with a lab photo). dizzey0709: people are working but "not much to discuss before someone makes a breakthrough or partial breakthrough" (18/11/2026). fonix232 asked the yield question outright (faulty-VCN-as-rejection-reason?); thelamer rebutted the 60%-failure premise again ("every other SKU of this generation had a VCN when it had a GPU"), fonix232 conceded the source was unreliable and fell back to the overstock hypothesis ("chips were almost free then"), big_trov closed it: "we simply don't know why a given chip is rejected unless its something obvious like broken CU… anything is just a guess" (18/11/2026) [confirmed: @dogi013495, @big_trov, 18/11/2026].
  - MastaG's repo now anchors the state: [linux-cachyos-bc250 **#hardware-video-vcn-parked**](https://github.com/MastaG/linux-cachyos-bc250#hardware-video-vcn-parked) (stylle_us, 20/11/2026).
  - **simpmix's Vulkan-compute H.264 encoder has a release page** ([releases](https://github.com/simpmix/bc250-encoding-decoding-fix/releases) — brian_aniki, 24/11/2026); independent corroboration from reddit that "it now has va-api and it works great. All on GPU or CPU you can choose" via [MTSistemi/bc250-vaapi](https://github.com/MTSistemi/bc250-vaapi) (u/Boricua-vet, 19/11/2026, reddit) — still the stopgap, not the VCN block (see 16–17/09 note above).

- **Progress (Nov 25–Dec 15 2026):** no breakthrough — the block is confirmed **alive but locked**. (@momoisdog, 06/12/2026): "The VCN silicon itself is alive (power islands, clocks, and PSP FW auth all work)… it's stuck behind harvesting and reset locks." Supporting evidence: the BC-250 BootROM was dumped and matches the PS5 checksum (`3d77554f5bdf…`, (@momoisdog, 05/12/2026)); ps5-linux merged a **VCN firmware patcher (PR #44**, (@7xkq reporting, 03/12/2026)). Active paths: the RP2352/RP2350 SPI-interposer TOCTOU rig ((@dan2wik, 25–26/11/2026)) (remote flash/UART/reset via J4004 `#PROGRAM`, SIO UART on J5) and Shalasere's `vcn-direct-load` runtime SMU path (SMU `0x2A/0x2B` answer `0xFD`); (@dogi013495, 25/11/2026) notes the interposer defeats the signature check but the wall is elsewhere — after the 2-write unlock the gasket still drops transactions (25/11–12/12/2026). "not much to discuss before someone makes a breakthrough" ((@dizzey0709, 18/11/2026), relayed by u/tiga_94, 11/12/2026, reddit).

- **Progress (Dec 15–21 2026):** the fuse map was read and the VCN fuses are **not blown** — "Nah, I've been able to read off the fuse map and they're definitely not blown" (@shalasere, 16/12/2026, chat:2640). @momoisdog corrected the block mapping: SMN `0x5d928` belongs to RSMU block `0x23`, not UVD; UVD (`0x0c`) uses the shared SMS row `0x5db24` plus its own PUB row `0x5d924` (`0x0900c00c = 0x76497649`, reads `0x7` on his board) (16/12/2026). He also reports P3 and P5 are effectively identical for VCN (same missing `SEC_GASKET` bank `0x0C`, same missing KDB usage-6 key, same `0x1f81c=3` / `0x1f920=0x0c`); the difference is offsets and hook surface (P3 has the early ABL0 TOCTOU, P5 does not). JPEG over Host BAR5: SMU writes are silently dropped by `RSMU_UVD`; PSP (`SVC #0x7c`) must write `0x0900c920 = 0x3ff` and `0x0900c930 = 0x36` plus power the UVDJ tile; an early P3 ABL0 write did not survive into Linux (locked BAR5 reads hung the OS) while a P5 `t28` boot hook stayed open (@momoisdog, 16–17/12/2026).

### DP4a / INT8 Gating (Oct 2026)

- `dot2`/`dot4` return `0x00000000` on every input (273,992 inputs tested) regardless of clamp settings — the DP4a path is disabled or absent in firmware; hardware reports availability, output is zero (de_w23, 25/09–30/09/2026) [confirmed: @de_w23, 30/09/2026].
- A functional DP4a **replacement** using packed 16-bit arithmetic runs on stock Mesa but is 49–120% slower than a true DP4a path (de_w23, 29/09/2026). Mesa disabled INT8 reporting because it was broken; driver calls fall back to INT24 (de_w23, 30/09/2026).
- Community explanation for why FSR4 INT8 works on BC-250 but not RX 5000: the PS5-derived silicon's 24-bit (i24) execution units are exploited as the INT8 fallback — "Standard RX 5000 cards lack the CU register capacity and instruction paths" (glide_2026, 28/09/2026) — AI-generated text reposted by the user; treat as a plausible hypothesis, not primary research.
- A boolean in BIOS/UEFI firmware *may* re-enable the path (de_w23, 25/09/2026). Research thread: "DP4a Research w/ GPT Astra + 6.1 Sol".

### "Official 5.00 BIOS + runtime unlock" claim (Oct 2026)

- game_play267_84989 (RobertoTorino, author of the Bazzite test app / bisect tools / Bazzite Suite): "You actually don't need a modded BIOS anymore and the release (which will be soon) will advice you to use the official 5.00 BIOS" (06/10/2026) — i.e. runtime unlock tooling on top of the stock firmware, with [Forbidden-Darkness UEFI menu script v0.5.0](https://github.com/Forbidden-Darkness/AMD-BC-250-UEFI-v2.2-Firmware-Menu-Script/releases) providing a "flash and enable in bios" path that bundles core unlock + SMU patch (hojnikb, 27/09/2026, Unharvesting thread). Forward-looking; what "official 5.00" refers to (stock ASRock/AMD image vs community build) and its stability are unconfirmed (@game_play267_84989, 06/10/2026) — keep using the P3.00 recommendations above until verified.
- 8-core toggle default: on modded images "8 core enable is off by default, if there are any issue you can always clear CMOS and it'll revert to the off state" (chokunplayz, 25/09/2026) [confirmed: @chokunplayz, 25/09/2026].

### GPU Unlock Research (40 CU)

The 40 CU unlock went through multiple research phases before reaching the current stable state:

- **Phase 1 — BIOS-level (Jul 2026):** RescueMei patched the P3.00 BIOS to expose hidden SMU commands (`PPSMC_MSG_SetConfig` 0x29) that enable harvested CUs. Requires hardware programmer or EFI shell flashing. First community confirmation of 40 working CUs.
- **Phase 2 — Kernel patch (Jul-Aug 2026):** duggasco created a kernel patch (`bc250-40cu-unlock`) that disables the CU harvest check at driver load time. Works on any distro but requires rebuilding the kernel after updates.
- **Phase 3 — Live manager (May 2026):** vinnijs.dev / `bc250-cu-live-manager` uses UMR to write the WGP disable register at runtime — no kernel patch, no reboot. Currently recommended method. Supports selective CU masking for cards with defective CUs.
- **Phase 4 — EFI pre-boot unlock (Oct 2026, early):** punsh1734 reports "promising results with CU unlocking via EFI… I was able to boot from USB, unlock all CUs via EFI, and then continue booting the OS with all of them unlocked", explicitly "Stable results haven't been achieved yet" (02/10/2026) [confirmed: @punsh1734, 02/10/2026]. Combined CU-unlock + memory-temperature EFI patch shared at [onlinermm/bc250-efi-cu-and-memory-temperature](https://github.com/onlinermm/bc250-efi-cu-and-memory-temperature) (04/10/2026). Runtime bisect tooling to pair unlock with healthy CUs: [RobertoTorino/bc250-cu-bisect](https://github.com/RobertoTorino/bc250-cu-bisect) — writes GPU registers at runtime, "Tells **bad CUs** apart from an **unstable CU unlock**", persistent unlock survives reboot without a modded BIOS (game_play267_84989, 03/10/2026) [confirmed: @game_play267_84989, 03/10/2026].
- **CUs disabled by firmware may need signing (de_w23, 29/09/2026):** "If the cu was disabled in software there will be a ton of code missing in smu / bios to enable… Would not be surprised if it needs signing" — applies to boards where the factory mask is not a pure fuse state (open question).
- **Open question:** GPU unlock stability depends on CU health. `cu_health_check.sh` (duggasco) and `cu_check.sh` (nonu0038) test each CU individually. Some boards have 1-2 defective CUs that must be masked (typically CU 3 or CU 7 on bad boards).

### CPU Core Unlock Research (8 Cores)

- **Phase 1 — BIOS modding (Jul 2026):** RescueMei / Forbidden-Darkness added core-unlock DXE drivers to the P3.00 BIOS. First boards booted with 8 cores confirmed via `nproc` and `lscpu`.
- **Phase 2 — SMU mailbox (Jul 2026):** GabriWar created `bc250-core-cu-unlock` — a Python script that writes the core enable mask directly to the SMU via the mailbox interface (`0x98`). Works from userspace, persists across warm reboots but not cold boots (SMU resets on power-off). systemd service re-applies on boot.
- **Phase 3 — ACPI + metrics fix (Aug 2026):** 8-core boards need ACPI tables for CPUs 12-15 (mendesrr / gabriwar `bc250-acpi-fix.sh`) and GPU metrics fix (`fix-freq` in governor or kernel patch from _mastag) to correct the 8-core frequency reporting.
- **Phase 3b — Bazzite metrics kernel module (Sep 2026):** stock `amdgpu` reads the SMU metrics table with the old 6-core layout on 8-core BIOS — GPU clock shows 4150 MHz, voltage 5.9 V, "GPU temp" is actually L3 cache (punsh1734, 29/09/2026). [onlinermm/bc250-metrics-fix-bazzite](https://github.com/onlinermm/bc250-metrics-fix-bazzite) ("BC-250 Bazzite Metrics Fix 1.0") is a small module loaded next to stock `amdgpu` — no custom kernel/image, installs in seconds, uninstall is a full rollback (punsh1734, 29/09/2026) [confirmed: @punsh1734, 29/09/2026].
- **8-core + unpatched SMU = garbage telemetry:** "I got lots of complaints from people getting corrupt telemetry data because they enable 8 cores with all kinds of toolkits and they dont patch their SMU along with it" (_mastag, 08/10/2026, BIOS modding thread). big_trov proposes keeping the original 6-core telemetry struct intact and appending extra 8-core/GPU data at the end via a magic value in the padding, for stock-kernel compatibility (07/10/2026) — open design discussion.
- **Known issue:** Core 3 is defective on some boards (h00man._., Aug 2026). Workaround: `isolcpus=6,7` + boot script to disable the bad cores. Not all boards affected — lottery dependent.

See [10-troubleshooting](10-troubleshooting.md) for known issues and [11-community-and-resources](11-community-and-resources.md) for related repositories.

### Core Unlock — Field Reports & History (Jul-Aug 2026)

Community field reports and research history, moved here from the unlock procedure section. Actionable conclusions from these reports are already reflected in the procedure above.

**Field reports (Aug 2026):**
- **glide_2026 (03/08):** temporary unlock, Elden Ring gained ~10 fps ("definitely added 10ish frames", still fluctuates around 60). Ratchet & Clank Rift Apart "incredible with 8 cores and 40 CUs" with the gfx1013-fix
- **crazy_t0176 (03/08):** flashed the 8-core BIOS (Forbidden-Darkness UEFI script) — great FPS, but GPU clocks read only 20–100 MHz. bigmedi's reply: "Not yet" (the metrics fix landed days later — see the metrics options above)
- **seb061492 (04/08):** OC that was stable at 6 cores (4000 MHz) crashes in Unigine with 8 cores unlocked, even at 3500 MHz, unless the SMU service/governor is disabled entirely — likely a marginal unlocked core (baalah: "bad cpu core"). His 40 CU @ 2200 MHz kept working
- **dmoraza (03–04/08):** 0x7B mask works for some boards, but 8-core + governor on kernel 7.1 gives a black screen; OK on 6.18 (see [10-troubleshooting.md](10-troubleshooting.md) for the governor kernel note)
- **fforduck (03/08):** CPU 4 and 5 pass stress tests yet misbehave in some games — he sets Steam to use all cores *except* 4 and 5 rather than fully disabling them. Partial core masks are supported (see alternate bitmasks above)
- **Silicon lottery update (xseol, 06/08):** ~80% chance for 40 CU, 8 cores still new — estimate 50–60% for 8-core + 40-CU together ("you need to win two silicon lotteries")
- **EFI vs BIOS — no consensus yet (Aug 5 2026):** midlifediy: "doesn't seem to be a consensus on EFI vs BIOS core unlock quite yet? (ive stayed put while this plays out)". keroppl_wizard: "I'm running EFI. I'll flash when the final megabios is released" (referring to gabriwar's `allthecoolshit.rom`)
- **Bad cores do happen (Aug 2026):** j0shm1lls flashed the 8-core BIOS on his 2nd board *before* testing the unlock: "WHOOPS. (spoiler alert: cores dont b workin gud)". vadym557 tried 3 times with the cores-unlock option — stuck at Steam logo with a spinner; booted only when cores were disabled ("Guess my extra cores are cooked)" (Aug 8 2026). ⚠️ Always `test-cores.sh` / the Python script first — if the unlocked cores are defective, you must recover via external programmer
- **Unlock survives OS reinstall — only a BIOS reflash clears it (skcanss, Aug 2 2026):** selecting the revert option and restarting still showed 8c/16t; even `blkdiscard` + fresh CachyOS install kept the cores unlocked; BIOS reset didn't clear it either — only reflashing the BIOS did. The mask lives in the SMU/BIOS, not the OS
- **Power draw rises with core unlock (buzzynoob, Aug 6 2026):** "Since the new core unlocks the power draw has increased" — factor in extra margin on the original power delivery method (see [03-Power Supply Guide](03-power-supply-guide.md))
- **Stock P3.00 BIOS hash mismatch (alexxxor_, Aug 4 2026):** a board with a P3.00 sticker produced a backup ROM whose `sha256sum` (`56c548afb8ac3147793f1254ee71f414f4a0002d39196edc98e3a28cd05862c3`) differs from the listed stock hash — boards ship with slightly different images, always back up before flashing

**Background:** duggasco and mrfrakes previously decompiled and extracted bootrom and understood how the PSP (Platform Security Processor) checks and initializes cores from fuses. The working theory was that cores are controlled by a ROM array written during manufacturing rather than physically fused off — now validated by the working unlocks. Early speculation: unlocking BC-250 cores could theoretically apply to other low-end Ryzen CPUs with disabled cores, but that's uncharted territory.

**jwagnervaz BIOS Rev Eng (Jul 09-11, 2026):** Another independent modder is reverse engineering a custom BIOS for the BC-250:
- "Working in rev eng to make a better bios to bc 250" — posted progress photos from Jun 20, 2026 (Jul 2026)
- Already fixed ACPI tables and made optimizations; prior experience modding X99 Chinese boards
- Tested ALL available 4700S BIOS images found: **none boot** on BC-250 — different memory lithography and different ABL SMU between the two chips (Jul 11, 2026)
- Boot stops at UART-debuggable point "in another place" after partial adjustment — working toward next breakthrough with UART debug tools
- Goal: "port bootsec/tpm and find some solution to windows drivers. one step at a time."
- Note: mrfrakes claims to have booted 4700S C08 BIOS on BC-250 with external GPU — may require specific BIOS version and external GPU like the original 4700S setup (Jul 11, 2026)

**VCN unlock discussion (Jul 30 2026):** thelamer proposed using the same register exploit for VCN (video codec) hardware decode — `VCN feature version: 0, firmware version: 0x00000000` suggests the hardware is present but disabled. yrouel86 notes this would still need the firmware blob, and it would most likely need to be signed. VCN unlock remains an open research question.

### Additional VRAM — Flex PCB Interposer (Sep 2026)

**Status (Sep 2026):** no working mod yet — design phase. Theory is straightforward; application is hard — easy to brick the board.

- Theory: SMBUS device on the bus exposed via TPMS header can change memory topology (snodrat, 12/09/2026) — FW roadblock already addressed; now it's "just" exposing all lines and connecting an interposer for topside VRAM (snodrat, 12/09/2026) [confirmed: @snodrat, 12/09/2026].
- Interposer offer: .opper offered to design and send interposer for testing; big_trov has flex PCB in works — "if I fail horribly then sure we can try yours" (big_trov, 12/09/2026). Every spot is slightly different due to decoupling capacitor placement (big_trov, 12/09/2026).
- Design details (big_trov, 13/09/2026): mirroring all decoupling caps on existing chip side + extra for vmemp; **0402** instead of 0201 so mere mortals can assemble (0603 possible but TBD); wants to test `memtestx86` with I2C chamshell mode enabled but no chips added first.
- Power: 8 stock chips idle ~15 W total (b_rob1, 13/09/2026).
- Sourcing: broken PS5s as VRAM source (snodrat, 14/09/2026); JLCPCB 0.4 mm thick may work but length matching/skew TBD (snodrat, 14/09/2026); PS5 repair cheatsheet https://forterfix.com/gddr_cheatsheet (.opper, 14/09/2026).
- Roadblock: sourcing chips + producing interposer — "not worth it" for many (meme_meme, 12/09/2026) [confirmed: @meme_meme, 12/09/2026].

### Voltage & EMFI Injection Testing (Sep 2026)

**Project (Sep 2026):** new thread for voltage and EMFI glitching — no successful glitch yet, hardware setup phase (benpeterson401185, 10/09/2026) [confirmed: @benpeterson401185, 10/09/2026].

- Refs: [PSPReverse/amd-sp-glitch](https://github.com/PSPReverse/amd-sp-glitch/blob/main/attack-code/README.md) (benpeterson401185, 10/09/2026); already done before per Habr https://habr.com/ru/companies/pt/articles/979470/ (porocyon., 10/09/2026).
- Hardware: Teensy 4.0, Pico, BeagleBone Black, SLogic16U3 in discussion; porocyon.: "pico works much better as a glitch controller than a teensy 4" (10/09/2026).
- Status: "Went as far as I could with making changes to later stages of the bios" (benpeterson401185, 11/09/2026). 75% of AI repost is bad advice per porocyon. (11/09/2026).

### SMU Governor — Injectable DXE Driver (Sep 2026)

**Status:** in development — no functional governor yet (rescuemei, Sep 2026).

- Probe tool: UEFI SMU probing tool to poke SMU without OS interference; unused SMU firmware region targeted for injected governor patch (rescuemei, 08/09/2026) [confirmed: @rescuemei, 08/09/2026].
- Goal: SMU-internal GPU governor, injectable via DXE driver — SMU firmware is verified on initial load, so DXE is the injection path; currently trying to find/calculate GPU usage from inside the SMU itself (rescuemei, 13/09/2026).
- Background: PS5 is supposed to have DPM features, BC-250 firmware left at 1500 MHz for miners (lordantares, 08/09/2026). Firmware is not encrypted — PSP only verifies signature on initial load (rescuemei, 13/09/2026).
- Issue fixed: forgot to disable watchdog timer which killed probe after a while; now MCP works with Deepseek help, echoes actions to local UI + UEFI screen (rescuemei, 13/09/2026).
- Other note: P3 internal BIOS has SMU/ABL unencrypted and more open to deal with SMU (jwagnervaz., 13/09/2026); Subor Z+ BIOS VBIOS (hex FF15) similar to BC-250 and may help map it (jwagnervaz., 14/09/2026).
- Blocker: telemetry patch hangs on this board only — difference with/without ACPI fix or 6/8 cores makes no difference (_mastag, 02/09/2026).

**Breakthrough (Oct 4–6 2026) — the in-SMU governor runs in the OS:**
- "GPU dropped to a clock of 500MHz without a software governor running" (rescuemei, 04/10/2026); "ITS GOVERNING" (04/10/2026) [confirmed: @rescuemei, 04/10/2026]. Scales with load, verified in games; the SMU applies voltage per DPM tick using modified AVFS tables instead of direct voltage writes (direct writes lock the SMU).
- Mechanism: the AVFS table lives at `0x18760` in SMU SRAM; 8 frequency/offset pairs bias the voltages; a +0.10 V droop offset compensates load droop (rescuemei, 04/10/2026). GPU busy signal comes from an internal SMU accumulator that ticks while CUs are busy and drops to 0 when idle — no kernel fence-sampling needed, though overlay usage readout is less accurate (06/10/2026).
- Defaults under discussion: **350–2000 MHz** ("conservative … from 350 to 2000MHz are probably gonna be my defaults", rescuemei, 05/10/2026); 1500 MHz @ 1000 mV suggested as a safe baseline for all boards; user testing reached 2350 MHz on favorable silicon. Temperature target 80 °C with 6–7 °C overshoot due to sensor lag; power draw is being evaluated as a faster feedforward signal (06/10/2026).
- Why clocks are pinned today: the boot mode flag is permanently set to "forced clock from host" — a governor exists in SMU firmware but is disabled; native profile is 1500 MHz (`AmdNbioSmuV10Dxe`) (hexxeh/rescuemei/punsh1734, 04/10/2026). hexxeh independently confirmed SMU DPM table entries exist (`bc250-collective/amd_smu_reverse_engineering`, tables/set_smu_tick_handler_slots) and load percentage is readable at SMU `0x112A0` (02–03/10/2026).
- Ship plan: the next community BIOS release bundles governor + CU unlock + VRAM temperature reading behind a community-patches menu, targeted at SteamOS with nothing extra installed (punsh1734, 03/10/2026; rescuemei, 07/10/2026: "I'll be re-organizing the menu to support a variety of community patches for the bios on top of my own").

### Custom BIOS — unlocks moving into firmware (Oct 2026)

**Status:** V3.1 in progress (not released as of 29/10/2026). The direction is to make every unlock a firmware setting instead of a userspace script, so it survives reinstalls and immutable distros.

- **What V3.1 bundles (rescuemei, 21–29/10/2026):** CU enable, GPU **in-SMU governor**, CPU core enable, the SMU reporting patch, the ACPI patch, and an optional **power limit** — "we've got CU unlock, the memory temperature patch, CPU OC, and the GPU governor all integrated into the BIOS" [confirmed: @rescuemei, 21/10/2026]. Settings are applied at boot, so no OS-side service is needed.
- **Why userspace governors were unstable at the top end (rescuemei, 21/10/2026):** the firmware carries **temperature-based voltage adjustment tables and coefficients** that userspace governors bypass entirely — "the temperature offset was probably undervolting it below the point where it remains stable". V3.1 uses them. Voltage headroom measured on his boards: 2100 MHz @ 985 mV (990 mV for Superposition), 2200 MHz @ 1060–1090 mV.
- **AVFS bug fixed:** the top AVFS entry did not set voltage correctly; after the fix, clocks above 2100 MHz became reachable without the governor throttling them (rescuemei, 21/10/2026).
- **Fan control (rescuemei, 21/10/2026):** the IMC table holds **8 fan setpoints** (the BIOS menu exposes 4). A follow-up patch would let the fan curve follow max(CPU, GPU) temperature instead of CPU temperature only, since both share one fan. Per-header curves are a possible later step (hashtagoctothorp/rescuemei, 23–24/10/2026).
- **Persistence caveat:** runtime tools still lose 8 cores after a **cold** power cycle — scripts keep them across warm reboots only (u/Single-Order-8611, u/ruggeroo8, u/apeto86, 27/10/2026, reddit). The upstream `systemd` unit re-applies the mask on boot but "never reboots for you". A BIOS flash is the only permanent path today.

**jwagnervaz firmware work (Oct 2026) — platform plumbing, not performance:**
- ACPI, SSDT, **Secure Boot CA 2023**, FPDT and IOMMU fixed at BIOS level; Windows boot time 35 s → 25 s (jwagnervaz, 22/10/2026) [confirmed: @jwagnervaz, 22/10/2026].
- **S3 suspend and hibernation working on Windows and CachyOS without OS patches** (jwagnervaz, 22–26/10/2026); the remaining wake hang is suspected to be an SMU handshake (jwagnervaz/rw_r_r_0644/dunnky, 22–26/10/2026). **Nov 2026:** with a PEI restructure jwagnervaz fixed **S3 resume (6 cores)** and **S4 hibernation with all 8 cores**; the purple screen after resume is script-fixable, BIOS-level fix in progress; he is asking the community for stock **VDDC_SOC / VDDC_GFX** HW-monitor values as reference (jwagnervaz, 23/11/2026) [confirmed: @jwagnervaz, 23/11/2026]. The OS-side counterpart is [superkeka/bc250-sleep](https://github.com/superkeka/bc250-sleep) — see [10](10-troubleshooting.md). Related: [RescueMei/BC250-DXEv3-BIOSMOD](https://github.com/RescueMei/BC250-DXEv3-BIOSMOD) (BIOS mod repo, Nov 2026).
- **fTPM ported** and exposed; he also tried renaming the APU PCI device ID to load Sony's Windows driver — "changed PID on inf… will not work due dlls wait for 13e9 id, it will make error 43" (jwagnervaz, 24/10/2026).
- **UART header input hang:** RX interrupts are never acknowledged by the system, so typing into `/dev/ttyS0` blocks; the proposed fix switches the SuperIO UART from quiet to continuous mode (bangstk PR #28 to mothenjoyer69/bc250-documentation; essdee4338/big_trov, 26/10/2026). If it lands in a BIOS mod it "absolutely needs to be off by default" (serverror, 26/10/2026).

### VRM / Power-Limit Constraints (Oct 2026)

- The stock BIOS exposes **no power limit — only a thermal limit** (rescuemei, 04/10/2026). High-clock crashes are VRM overcurrent events, not temperature: `VDDCR_GFX` = 4× ISL99360 (240 A), `VDDCR_CORE` = 2× ISL99360 (120 A) (punsh1734, 05/10/2026) [confirmed: @punsh1734, 05/10/2026]. VRM NTC thermal trip ≈ 119 °C (≈ 599 Ω), release ≈ 116.5 °C (≈ 642 Ω) (punsh1734, 05/10/2026).
- Stock AVFS overvolts badly above 2 GHz because the BC-250 has **no PPTable** — the curve is computed as if one existed: a raw un-trimmed 0.863 → 0.994 V cliff at the 2.0 GHz step and 1.16–1.32 V base above it (rescuemei "clanker" analysis, 05/10/2026) [confirmed: @rescuemei, 05/10/2026].
- The VRM's PMBus talks on a separate I2C bus from the FCH bus Linux sees — external telemetry needs a physical 2-wire bridge between the buses (big_trov, 05/10/2026). See [03](03-power-supply-guide.md) VRM telemetry.

**"Probable Power Limit" investigation thread (opened 05/10/2026, big_trov):**
- Phase topology per rail: GPU 4 stages, CPU 2, VMEMIO 2, VMEMP 1, SOC 1 — individual stages are ISL99360FRZ-T 60 A smart power stages ("~220 W GPU + ~110 W CPU is right at the edge of their capabilities"; RDNA1/2 transients make it worse — dan2wik, 05/10/2026). The 12V input is cut by 2× SM4309 low-side switches in series (2 unpopulated pads for paralleling more). The shared PWM controller is the **ISL69247** (PUA1 at the board edge — same controller ASRock used for 8 phases on the TRX40 Taichi).
- Crash signature at ~2300+ MHz with voltage above a ~1000–1025 mV margin (silicon-dependent): reset button dead **and wall draw collapses to <30 W** — consistent with all main rails being shut off upstream by the shared controller, not per-phase. Classic low-voltage instability crashes look different (higher draw, reset still works). Not a total-watts limit: a successful 2300 MHz Superposition run measured 270 W at the wall, while Furmark hit 330 W+ without this crash (big_trov, 05/10/2026) [confirmed: @big_trov, 05/10/2026]. Lowering CPU clock raised tolerable GPU voltage → suspicion sits on something upstream of the individual phases (shared-controller OCP/OTP hypothesis — transparentblue/dan2wik).
- **Hidden NVRAM limits (first concrete lever):** the unlocked BIOS's SMU-Debug menu exposes, as read-only NVRAM variables in the `AmdSetup` var store (0x5000): `VRM_CURRENT_LIMIT` — "Current [mA] (VDDCR_VDD TDC)" at VarOffset 0x718, default **65000 mA**; `VRM_MAXIMUM_CURRENT_LIMIT` — "(VDDCR_VDD EDC)" at 0x71C, default **95000 mA**. Not changeable from the menu UI, but they exist as variables — patching them from tooling is the open next step (essdee4338 dumped them from the BIOS IFR, 05/10/2026) [confirmed: @essdee4338, 05/10/2026].

**Last verified: 2026-12-21**
