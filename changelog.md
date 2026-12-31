## December 31, 2026 — 2026 year-in-review release + Dec 21-31 export delta (05,06,07,10,11,14,15,README)

Discord export (66 channels, `--after 2026-12-20`; cursor 2026-12-21 → **2026-12-31**, fixed manually — exporter bug recurred). `export/new/` organized (65 moved, 1 skipped then handled manually) and emptied except 2 harmless exFAT ghost pairs (byte-verified copies in `help-thread/`). Reddit incremental export (`--since 2026-12-17`) failed with Arctic Shift HTTP 500 after 5 retries (2026-12-31) — no Reddit delta imported this cycle.

- **15 (new):** added [2026 Year in Review](15-2026-year-in-review.md) — consolidated 2026 milestones by area (BIOS/unlocks, kernel/OS, governor/perf, power/cooling, gaming/compat, display/audio, Windows/Nagi, VCN research, AI inference, community ecosystem, documentation), synthesized from the dated entries below.
- **README / sync:** added doc 15 to the guide index; `ai/sync-wiki.sh` updated to sync `15-2026-year-in-review.md`.
- **11:** added [CleanShirtUK/mudos](https://github.com/CleanShirtUK/mudos) (controller-first CachyOS-based console OS; BC-250 build with guided tuning + Kyty Native support; RC1 v2026.12.30-rc.1) (cleanshirtuk, 30/12/2026, project-forums "Mudos").
- **05:** bumped "Yet Another SteamOS Toolkit" (keyboardspecialist/bc250-steamos) version trail with v0.41.4/v0.41.6 (SteamOS 3.9 libclang/power-verification fix; AMDGPU repair fix + kernel 7.3.9 support, faster builds) (keroppl_wizard, 21-22/12/2026, Yet Another SteamOS Toolkit).
- **06:** experimental graphics clock gating finding added as an open question (Linux leaves MGCG disabled; ~9% power saving reported via internal power estimate, wall-meter/thermal verification outstanding) (@gramthanos, @big_trov, @sa1ient, 30/12/2026, Investigating Clock Gating thread).
- **07:** Arc Raiders Dec 2026 update appended to the existing row (real matches 55–60 FPS at 1440p Medium, settings-independent/CPU-bound; zswap-for-VRAM check) (@cubehacker8107, 20/12/2026; @weabchan, 28/12/2026, benchmarks/Arc Raiders).
- **10:** libdisplay-info black-screen entry updated with the resolution (MastaG issue #42; fixed by a follow-up `pacman -Syu` on 21/12/2026) (@redarmy7670, @salah76., 21/12/2026, Pacman -Syu thread).
- **14/README:** Reddit updates paused by maintainer decision — Reddit-side changes currently prevent reliable verification of new messages; note added until a workaround exists.

**Verification pass (31/12/2026, follow-up audit):** the three items above were missed in the first pass and are now promoted with the sources cited; the 15 doc was corrected (removed unverified specifics). **Delta notes (scanned, not promoted to canonical claims):** Superposition 1080p Extreme 5708 on stock CD heatsink with 5-tier D-Bus boost / CCX1 offlined (tronikos, 30/12/2026, Superposition thread) — below the 5865 confirmed record, logged here only; RUST "new engine early access" FPS jump reported (mircoho, 30/12/2026, RUST benchmark thread) — build-specific/pre-release, not added to 07.

## December 21, 2026 — 12: drop stale "Last modified" metadata (12)

- **12:** removed the stale `Last modified: 2026-09-03` line; the canonical `Last verified: 2026-12-21` footer remains.

## December 21, 2026 — 12: full step-by-step local AI server section (12)

- **12:** replaced the short "Quick Start" with a 10-step walkthrough: engine decision table, board prep, model sizing, llama.cpp install, model download, run, GPU-offload check, optional systemd service, Ollama alternative, other routes (Moraine/QuarkStar/RPC) and a troubleshooting table. Existing commands, flags and the OOM/headless notes were kept verbatim.

## December 21, 2026 — Update cadence moves to monthly (operational costs)

- README and the wiki Home now state that the guide updates monthly from December 2026 onward due to operational costs. Exports stay incremental (cursor-based), so no messages are lost between cycles.

## December 21, 2026 — Dec 15-21 export cycle: VCN fuse map, Nagi tester.39v7-v9, Moraine v0.9, llama.cpp-bc250 (01,02,03,04,05,06,07,10,11,12,14,README)

Discord 43 files (`--after 2026-12-14`; cursor 2026-12-15 → **2026-12-21**, fixed manually — exporter bug recurred); Reddit +23 posts / +342 comments (cursor 2026-12-17); `new/` organized and emptied. Extraction by targeted greps plus one local researcher pass over the big threads, each claim checked against its message header.

- **02:** VCN Dec 15-21 progress — the fuse map was read and the VCN fuses are not blown (@shalasere, 16/12/2026); UVD row mapping corrected (`0x5d928` is RSMU block `0x23`; UVD uses SMS `0x5db24` + PUB `0x5d924`, reads `0x7`), P3/P5 are effectively identical for VCN, and JPEG over Host BAR5 needs PSP writes `0x0900c920`/`0x0900c930` (@momoisdog, 16-17/12/2026).
- **04:** PTM7950 break-in guidance extended to about a dozen heat/pressure cycles before temps drop (@essdee4338, 16/12/2026).
- **05:** Windows section as-of date updated; Nagi installer gotchas (Secure Boot → `-SkipEfiStage`; `nagi-winpe` wipes the target disk) and the tester.39v7 → v8 → 39v9 line, default 2000 MHz ceiling with 2100/2200/2300 steps, over-current lock, EFI scope/dual-boot, PCR7 fix, HLK/WHQL status (@dogi013495, @jwagnervaz., @glonf, 14-21/12/2026).
- **06:** in-SMU governor status (ABI needed before release testing, invasive BIOS, upcoming version works with stock SteamOS) (@rescuemei, 17 & 20/12/2026); Dec field voltage/clock points (2230 @960 mV outlier, RT crash mitigation, 2200 needs CPU 3.8, 40cu@2000 ≈ 36cu@2200) (@vvaaron, @firas64, @hunty_7543, @big_trov, u/babooBurkhardt, 14-18/12/2026).
- **07:** GTA VI row for 40 CU @2230 MHz / 960 mV, locked 30 FPS at ~2200 MHz (u/babooBurkhardt, 16/12/2026, reddit).
- **11:** Nagi build line extended; new repo rows `ffoSilva/bc-awake`, `hojnikb/llama.cpp-bc250`, `hojnikb/llama.cpp-bc250-nemochonk`, `Trecto34/bcq-quant`.
- **12:** Moraine v0.9 (switch to llama.cpp-bc250, untested A/B updates), BCQ quant format, NemoChonk and QuarkStar/Muse Glimmer notes (@hojnikb, @l_zerocool_l, @magarcan, 17-20/12/2026).
- **01:** A68H chipset is PCIe 2.0-era and was discontinued in 2015; lane budget 2 to M.2 + 1 to Ethernet + 1 unused (@essdee4338, 15/12/2026).
- **03:** Dec PSU notes (FSP FlexGuru ~130 EUR; HP 720478-B21 500W ~30 EUR + cables; Dell E750E-S0 with PMBus), up to 280 W on the single PCIe connector and the 14.8 V operational ceiling (@kentsfield, @cont1nuity, @lean.png, @dominic61, @dan2wik, 15-18/12/2026).
- **10:** new entry for games failing to launch after a CachyOS update (`libdisplay-info.so.3` vs `.so.4`) (@salah76., 20/12/2026).
- **14:** Dec 15-17 roundup (JoyStation5/FreeBSD with "Miami6", SteamOS toolkit v1.16.0, undervolt lottery).
- **README:** GTA VI line now carries the "Miami6" codename.

## December 21, 2026 — 11: link the Aurora PyroWave clients (Koloses)

- **11:** added `Koloses/aurora-qt` and `Koloses/aurora-android` (Moonlight client forks with PyroWave decoding, paired with the already-listed Solarflare). Found by comparing the downloaded `export/repos` inventory against the doc 11 links.

## December 21, 2026 — Community game data merged from full-export coverage pass (07)

Coverage pass over the exports: 126 benchmark threads + Steam catalog cross-check (`ai/work/COVERAGE-2026-12-21.md`, `ai/work/GAME_SCAN-2026-12-21.md`). 32 tested games that had no entry were merged into 07 "Games Mentioned in Community (Limited Data)" with named credits, and the table was re-sorted alphabetically.

- **07:** added Alice: Madness Returns, Assetto Corsa Rally, BallisticNG, CoD AW/Ghosts/WWII, Deus Ex MD, Dying Light 2, Ender Magnolia, Football Life 2026, Gothic 1 Remake (26 sessions / 15.7 h), Halo Infinite, Kingdom Hearts 1.5+2.5 (cutscene/audio bug), Limbus Company, Mafia DE, Mass Effect Andromeda, Guardians of the Galaxy, Metro Exodus, Minecraft Bedrock + 1.21.10, No Man's Sky, REANIMAL, RPCS3 Ratchet & Clank, Shadows of Doubt, Silent Hill 2, Skyrim SE launch option, Tales of Arise, The Division 2, Wind Waker HD, Total War 3K, War Thunder, World of Tanks. Intro scan window updated to 2026-12.
- Excluded on purpose: threads with no FPS data (Alien Isolation, CarX Street, Duke Nukem Forever, Remember Me, Witchfire, World War Z) and non-game benchmark threads (Cinebench, Geekbench, 3DMark, glmark2).

## December 21, 2026 — Attribution sweep: 7 markers resolved from exports, 2 unsourced rows removed (01,02,04,07,12)

Targeted ripgrep over the Discord + Reddit exports (no subagents); every claim confirmed by reading the message header. Working file: `ai/work/WF-2026-12-21-docs-audit.md`. No new export cycle ran; cursor unchanged (2026-12-15).

- **02:** PS5 VCN binning "40% pass" → `[confirmed: @dreamtheduk, 08/10/2026]` (was `(unverified)`); "official 5.00 BIOS + runtime unlock" forward claim → `(@game_play267_84989, 06/10/2026)` (was `(need confirmation)`).
- **04:** Wathai 120mm blower → `(cookiecrumbs3808, 13/01/2026)`; CPU cooler brackets → `(biohazardv2.0, 05/12/2025)`; PTM first-boot 80-90C → `(vfxmz, 03/04/2026)`; the uncited fan curve was replaced by the cited nexgen3d profile `30C/10% - 50C/20% - 60C/30% - 75C/40%, critical 85C` (02/02/2026).
- **07:** Cyberpunk CPU-bound row → `(hecto_77113, 09/07/2026)`, and the unsupported "<60 even at lowest" figure was replaced by his reported dips (50, sometimes 40s in the city center); Ghost of Tsushima GPU OC → `1.7 GHz (@nextlvlhash, 01/12/2025)` (the "1.9" half had no source and was removed); the gennro ~5900 leaderboard row was removed as unrecoverable (confirmed record in-thread is 5865, @nhoj0176) and ranks were renumbered; the Spider-Man 2 "Medium, 6 GB VRAM ~60" row was removed (no source found in Discord or Reddit archives).
- **12:** Stable Diffusion 2x vs RX 6600 → `(ellesardragon, 15/04/2026)`.
- **01:** added the missing `Last verified:` footer; footers refreshed to 2026-12-21 in 01,02,04,07,12.

## December 15, 2026 — Nov 25–Dec 15 export cycle: GTA VI on Kyty, safe-core unlock, Nagi tester.39, VCN alive-but-locked, MKW/Longshot/Uncharted (02,03,05,06,07,08,10,11,12,14,README)

Discord: 98 channels (`--after 2026-11-24`, msgs through 15/12); cursor 2026-11-25 → **2026-12-15** (fixed manually — exporter bug recurred). `export/new/` organized (98 moved, 0 errors); one harmless exFAT ghost pair remains. Reddit: +251 posts / +3,350 comments (cursor 2026-12-15). Extraction by targeted greps + message-block reads (no subagents); repo facts verified via `gh api` (created/pushed/stars + latest release).

### 1. GTA VI on BC-250 via KytyPS5-Native (07, 11, README) — engine only, own dump required, no game links
- **BC-250 Kyty forks:** [MastaG/KytyPS5-Native](https://github.com/MastaG/KytyPS5-Native) (55 stars, nightly `bc250-nightly-20261215`; requires MastaG's CachyOS kernel) + [MastaG/bc250-emulators](https://github.com/MastaG/bc250-emulators) (28 stars, pacman repo, packaging only). Dec "slowdowns fixed" build: native 1440p TAA, HLX DLSS auto at first launch, DS controller-speaker fix (u/Masta-G, 04/12/2026, reddit). superkeka Beta 11 (2026-11-28) config: CachyOS 7.3.6, 16 threads, 32 GB NVMe swap + zswap, 512 MB UMA + Helix FSR4 → ~30 base / ~60 FG (u/recho1235, 30/11/2026, reddit); Bazzite variant on stock 7.2.3-ogc3.1 + `ttm.pages_limit=3670016` (u/Majestic-Solution-56, 30/11/2026, reddit); stock 6-core/40CU 1080p+FSR3 FG ~55 W wall (u/Cheap-Weather9038, 13/12/2026, reddit); locked 60 with FG in Vice City (u/Inside_Pen_6753, 10/12/2026, reddit).
- **Ops details:** FSR 3.1 2× FG via F10 → Upscaling (u/Historical-Finding37, 01/12/2026, reddit); `KYTY_NATIVE_GPU_VA_DEFER=0` fixes intro-cutscene crash (u/Unfortunatly-Admin, 02/12/2026, reddit); USB 3.0 SSD works at ~half M.2 bandwidth (u/evilmannn, u/thegamingbacklog, 02/12/2026, reddit); texture pop-in past mission 1 (open, u/JPsousaFPV, 03/12/2026, reddit); input-replay benchmark methodology by u/Evaberer (no repo link, 13/12/2026, reddit).
- **Excluded:** trainer/mod-menu repos (Vice250, Vice Suite fork — cheat tooling, ban risk), download-source questions, FPKG→zar pipeline how-tos (copyrighted-game setup — no involvement, per IP policy).

### 2. Unlocks, firmware, drivers, VCN (02, 05, 06, 11)
- **Safe per-core unlock:** [L33TDUDE/BC250-safe-core-unlock](https://github.com/L33TDUDE/BC250-safe-core-unlock) (17 stars, 09/12/2026) — new 02 method.
- **Nagi tester.39** (0.7.216.113 → 0.7.216.117-tester.39v5; latest `v0.7.216.118-tester.39v6`, 15/12/2026): `bc250-stage.efi` per-module toggles (`unlock/acpi/iommu/sb/tpm` in `bc250-stage.cfg`), auto-skip when 8C/16T active, no CU/GPU writes; Secure Boot reaches PCR 7 but Windows rejects the log; EK persists without manufacturer cert (attestation/anticheat still fail, fix planned) ((@dogi013495, 12/12/2026); (@dogi013495, 15/12/2026); "very stable" under sustained load (u/BoysenberryJolly3317, 10/12/2026, reddit). Uninstaller quirk: stale `driver_state_removal` in `state.json` (05, 11).
- **VCN Dec state:** silicon alive (power/clocks/PSP auth) behind harvest + reset locks ((@momoisdog, 06/12/2026)); BootROM dumped, checksum matches PS5 (`3d77554f5bdf…`, (@momoisdog, 05/12/2026)); ps5-linux **PR #44 VCN firmware patcher** ((@7xkq reporting, 03/12/2026)); TOCTOU SPI-interposer rig ((@dan2wik, 25–26/11/2026)) vs Shalasere runtime SMU path; gasket still drops transactions post-unlock ((@dogi013495, 25/11/2026)). "No breakthrough" quote relayed second-hand (dizzey0709 18/11 via u/tiga_94, 11/12/2026, reddit) — see 02.
- **Governor:** latest **v0.4.15** (04/11/2026) noted in 06 (release-page wording kept).

### 3. Games, troubleshooting, hardware, inference (07, 10, 03, 08, 12)
- **New engine rows:** [adriadam10/mkw-recomp](https://github.com/adriadam10/mkw-recomp) (2.2k stars) MKW 50–60 FPS 2P (u/fragment_me, 01/12/2026, reddit); **Longshot v4** OoT 60 FPS no FG (u/OddReflection2121, 07/12/2026, reddit); Uncharted recomp ~50 FPS (u/GamerTechDude, 10/12/2026, reddit). **Negatives:** Star Citizen unplayable even fully unlocked (u/SuenoXIII, 30/11/2026, reddit); no working neural-rendering on RDNA2 beyond upscale/FG (u/david30121, 30/11/2026, reddit); RDR2 + HelixSR/DLSS crashes on scene changes (u/glasscoww, 02/12/2026, reddit) (open).
- **10:** Gamescope launch crashes from stale `bc250_memcfg` overriding BIOS UMA (u/sujiru.k, 28/11/2026, reddit); Bazzite 45 wipes GPU/CPU unlocks — re-apply post-upgrade (u/mossyrocks1969, 10/12/2026, reddit).
- **03:** Sony PS3 fat PSU works (12 V/32 A, 40 CU@1700 + 8c@3850; add a fan — u/Thanousin, 15/12/2026, reddit); Micro-Fit→XT30/XT60 conversions (u/Mr_N4b0, u/Single-Order-8851, 05/12/2026, reddit).
- **08:** StarTech **MST14DP122HD** (2× HDMI) works OOTB on Bazzite, extended desktop no config (u/ZealousidealRide9102, 03/12/2026, reddit).
- **12:** Moraine **v0.8** (12/12/2026) + A/B update plan; Ninnix/q36 how-to (`inkling-2-mini-gsq`, `download_model.sh`, `BC250.md` — u/nicolodeva, 08/12/2026, reddit); NixOS-bc250 turnkey LLM installer ((@kappawaii, 11/12/2026); disk-step request (@filippor, 14/12/2026)); Qwen3.6-35B REAP-pruned lead (u/MachineZer0, 09/12/2026, reddit) (unverified).
- **Watchlist reconciliation (15/12/2026):** HelixSR **v3.4.1** (17/11), FreeFG **v1.4.0** (12/11), Nagi **tester.39v6** (today), governor **v0.4.15**, Control Center **v1.23.1** (01/12), steamos toolkit **v1.15.0** (10/12), Moraine **v0.8** (12/12), MastaG kernel pushed 15/12 (7.3.8 seen in the wild 13/12). Pins refreshed to latest-release + as-of phrasing.

### League of Legends check (no entry -- negative result logged)
Searched all Discord + Reddit archives for League of Legends on BC-250 at maintainer request. No verified run exists: u/Biggamybibba (31/08/2026, reddit) lists LoL/Valorant as unrunnable; imeden (.strykur shot down by hadexzz) confirms Linux-side absence. The only "news" is doorangyee_22962 (04/10/2026, Discord) relaying an unnamed "he mentioned that next week could play League of Legends" -- second-hand, no source, no follow-up in 2 months: excluded as unverifiable. Added LoL as a first-class negative entry in 07 Games That Don't Work (Vanguard wall + test-signed Nagi), mirrored in README. No benchmark row -- there are no FPS numbers to record.

### Excluded (this window)
### 4. Attribution sweep — "community report" without names (02,04,05,06,07,08,10,11,12)
Maintainer audit found anonymous community attributions across the guide. Recovered from exports where possible and fixed in this commit:
- 07: Doom TDA 1440p row → (@big_trov, 23/02/2026); FH6 1080p Ultra → (@codyrainy, 27/05/2026); Helldivers 2 fixed-60 → (@vvaaron, 24/11/2025); Palia source cell → (@dillydilly_91, 23/02/2026); Spider-Man 6 GB VRAM + 1080p rows → (attribution pending) + table footnote (unrecoverable — queued).
- 10: RDSEED cause → (@astrocast, 08/01/2026); Gamescope/memcfg conflict already carried (u/sujiru.k, 28/11/2026, reddit); Bazzite45 unlock-wipe already carried (u/mossyrocks1969, 10/12/2026, reddit); stale "(community report — …)" hedges on green-screen/blue-artifacts/harmless/benign notes converted to plain hedges; Flash.nsh keeps (najibc, help-thread); VRM-cut already carried (countto3, 17/11/2026); wifi-USB already carried ((@filippor, 04/10/2026)); Cairn red-light already carried (ryanplugs, 07/10/2026).
- 02: VCN Dec block + Nov block now fully (@…); Doom/CS2 sensitivity → (@hojnikb, 25/05/2026) for the CS2 half.
- 04: putty quote → (biohazardv2.0, 08/05/2025); Wathai row + sleeve-adapter fit + first-boot note + fan-curve list → (attribution pending) each (legacy, unrecoverable this pass).
- 05: Bazzite→CachyOS quote → (pops1cl, 10/06/2026); mixed-performance header reworded (no claim); `ujust` loop → (attribution pending) (inherited, not found in-window).
- 06: fix-metrics readers → (@hexxeh, @lordantares, @dizzey0709, Aug 2026); idle floor → (gennro, dantistnfs).
- 08: Sunshine/Bazzite-44 black screen → (@reinxvtuber, 23/08/2026).
- 11: four new repo rows gained discoverer credits (u/Masta-G, u/l33tdude, u/fragment_me); Flash.nsh kept (najibc); Nagi uninstall quirk → (@game_play267_84989, 10/12/2026).
- 12: SD row → (attribution pending) (2x-RX6600 claim unrecoverable); q36/NixOS/Moraine now fully (@…).
- Deliberately left as-is (have name+date, legacy bare format — queued for format normalization, not anonymous): 02 credits registry, 06:316 paul_lionking, 07 leaderboard rows, 10:65 documented case (gredzikk, 23/04/2026), 03:140 (hojnikb + aaron6043), 08:79 (fforduck + essdee4336), 05:53/54/249 context rows.

Trainer/mod-menu repos and any game-download/pipeline how-tos; "what's next after BC-250"/Malachite chatter; build/case/sale/price threads (PS3-PSU-useful ones kept); NVMe-gone-after-flash (no fix found by reporter — unactionable); PoE2 non-report; Fortnite playable claims (still blocked: TPM/SB + IOMMU at zero, nobody working on IOMMU — u/bitcraft, 11/12/2026, reddit); single-comment "dm me" resolutions.

## November 25, 2026 — Nov 10–25 cycle: sleep works, MastaG repo refresh (Mesa 26.2.6/26.3.0, kernel 7.3.4, FreeFG 1.4.0, HelixSR 3.3.0, DirectMesh v1.4), Nagi tester.38, Bazzite 45 cluster, Project Ariel (02,03,04,05,06,07,10,11,12,13,14,README)

Exports run: Discord 91 channels (`--after 2026-11-09`, messages through 25/11) — organized into channel folders, `export/new/` left with 2 harmless exFAT ghost entries (byte-identical dupes, `rm` fails on decomposed-unicode names — known exFAT behavior); cursor 2026-11-10 → **2026-11-25** (fixed manually — exporter bug recurred). Reddit `export_reddit.py` incremental: **+131 posts / +1,524 comments** (cursor 2026-11-10 → **2026-11-25**). Extraction by targeted greps + message-block reads (no subagents, per maintainer directive). Repo watchlist re-checked via thread contents (no cloning): HelixSR 3.3.0, DirectMesh v1.4 (v1.4.1 withdrawn), Nagi tester.38, SteamOS toolkit v0.40.1.

### 1. Sleep works (10, 02, README)
- **[superkeka/bc250-sleep](https://github.com/superkeka/bc250-sleep)** (same dev as the BC-250 KytyPS5 fork): **S3 ~10 W / S4 hibernate ~5 W** with demo videos (u/ashley_koxx + u/Several-System1535, 23/11/2026, reddit; chickey/_nk10 + jwagnervaz, 23–25/11/2026). Per-OS: SteamOS fully works (resume into running game; hibernate exits game), CachyOS wakes hardware but not the OS (logo stuck), one Bazzite report of power-off corruption into reboot loops (u/MrMoonsaultX, 24/11/2026, reddit). Caveats: S3 wakes 6-core-only on 8-core unlocks (PEI-vs-DXE fix welcome — meowvvvv, 16–17/11/2026); jwagnervaz fixed S3-resume-6c + S4-8c at BIOS level via PEI restructure (purple-screen script-fixable; VDDC_SOC/GFX reference values requested, 23/11/2026); BT broken after resume for one user; WOL-from-off verified (friendlyhedgehog/cyberfrank1990, 23/11/2026). Supersedes the "no S3/S4" status (holde, 26/09/2026).
### 2. MastaG repo refresh (05, 07, 11)
- Proton **build 420**: HLX FSR 4 **native in Vulkan games** (fallback `BC250_OPTISCALER_EXTRA="Upscalers.VulkanUpscaler=ffx_12"`); menu states upscaling needs in-game FSR2+/XeSS/DLSS. **HelixSR 3.3.0 refreshed** (Preset K 3.2 ms vs 5.9 ms, SDR coverage, HLX kernels end-to-end; **HLX FSR 4 Full +2.5%, GoT 10-bit black screen fixed**, Scaler 2.3.0). **FreeFG 1.4.0** (native Preset K, `hlx-dlss-k`, auto-migration; OptiScaler nightly 20261111). Menu control: `PROTON_USE_OPTISCALER=<name>`, `PROTON_OPTISCALER_MENU=0/1`, `~/.config/bc250-fsr4/settings`. **Mesa stable 26.2.6, 26.3.0 building**; kernels **7.3.4 / 7.4-rc2 / BORE**. Regressions: native-bc250 build 420 crashes Cyberpunk/Arc Raiders for one user (SLR/GE fine); Arc Raiders FG-off still needs FG input+output none. Poll: menu-on-fresh-prefix wins 19/24. Emu repo: `lichii` rename (build-160) + new **`lichii-bc250`** fork (znver2/PGO/ThinLTO, `oot.ini`, `--emulator`, `--migrate`); OOT recipe = 32 GB swap + zswap + `EDEN_NX2_FORCE_MESH_FALLBACK=1` (~4 min post-intro stall, renders correctly); Hookshot workarounds next release; "sssshhhttt" paused (dmoraza's board died 13/11). Watchlist: Apex Neural Rendering beta (RDNA1 claim, e_tho), brcly/legion-kvm (MastaG retired LinUwUx builds) (_mastag, 10–13/11/2026).
- **DirectMesh correction: v1.4.1 was withdrawn — v1.4 is current** (fallback route for refused mesh draws, `RADV_BC250_MESH_TASK_IDX=0` opt-out, game reports wanted — _mastag, 10/11/2026).
### 3. Nagi tester.38 (05, 11)
- **0.7.216.112-tester.38** (12/11): fewer 0x116 stops, **WDDM 2.9**, sign-in on GPU, DP re-plug fix, ~40 fixes; PT/ES UI; `tools/spiflash` reference for tooling; ISO-choice debate (Nano11 vs LTSC) left unresolved — repo README authoritative (dogi013495/jwagnervaz, 12–24/11/2026).
### 4. Bazzite 45 cluster + VRM thermals (10, 05, 04)
- DKMS blocks the 45 upgrade (no fix yet); 8c/40CU regressions (reinstall fixes end-to-end — coffeethulhu42, 17/11); monitor/resolution shuffle on boot (open); NMS bug fixed-by-45 modulo async-compute MESA pin. Full-unlock Furmark black screens = VRM ~100 °C thermal trip (~40 A limit); cut-stock-heatsink VRM cooler fixes it (93 °C after 20 min — countto3/dan2wik, 15–17/11/2026).
### 5. Games (07)
- Phantom Blade Zero 60 locked / 70–80 uncapped (lux.sa, 15/11); OoT Remake via lichii-bc250 40 FPS + 2× FG HUD (u/Sudowoodo-Official, 22–23/11, reddit — base FPS stated, not inflated); RDR2 fog/water fix = 512 MB split (+CachyOS); GoT VRAM spikes (open); NMS async-compute workaround; Marvel stutters (open); Crimson Desert launch failure (open); Superposition record stands 5865 (bram 2125 MHz, vvaaron 2175 MHz/8c final-best 54 °C).
### 6. Projects/market (11, 06, 12, 13, 14, README)
- New 11 rows: superkeka/bc250-sleep, cachenetics/project-ariel (+[footage](https://youtu.be/tMgrfAR31tU)), pavelhot-oss/AMD-BC-250-at-his-Best, MTSistemi/bc250-vaapi, lorek123/bc250-notes, marcinx64/bc-250-power, D-Ogi/esp32-s3-kvmpad, Trecto34/llama-inkling2-vulkan, bsaleh03/ASCII-Condensed-prune-tools, tangerineturtle1/NX2navi, brcly/legion-kvm; Cockpit Pro v1.1.1-5 via Pacman repo; FreeFG/simpmix/Nagi rows updated. FrameCap update (modern/ascii, binary install) + Control Center telemetry/Bazzite notes → 06. Moraine zip-source + DIO error + new inference repos → 12. Minimalist V5 bracket fix + 3.3L aluminum case → 13. Reddit roundup (sleep, Ariel, RDR2, Bazzite45, $165, PSU thread, home-box verdict, liichi OOT) → 14. eBay **$165+$15 sold out/delivered** + budget-PSU ranking (HP 460 W, LRS-350-12, Dagger 500W, MONTECH, LOP-300-12) → 11 prices + 03 server-PSU note. VCN: D-Ogi still working (18/11 photo), yield debate re-hashed (big_trov: unknown-reason), MastaG VCN-parked anchor, simpmix releases page + vaapi corroboration → 02.
- SteamOS toolkit **v0.40.0/0.40.1** (Mesa 26.3.0 rebase, repair-sequence fix) + 3.9.5 wifi/BT note → 05.
### Excluded (this window)
Image-only benchmark posts without numbers; "game that defeated bc250" (no config); VRAM-leak meme; PS5-RE material (staff restriction); single-message help threads with no answer (12Vsb no-boot, POST 0x95, ASRock checklist, ch347, DbD crash, wifi-router, m.2, Steam-remote, green-screens, RAM errors, ATP case, italian/polish sub-threads); sale/build/duplicate reddit posts; Nagi Nano11-vs-LTSC ISO debate (no verified recommendation); dmoraza board-death thread (paused work, noted not actioned).

## November 10, 2026 — export + Reddit sweep (Oct 30–Nov 10): console PC-recompiles, PSU safety warning, SMU metrics-export hang (03,06,07,10,README)

Exports run: Discord 81 channels (`--after 2026-10-28`, messages through 10/11) — organized into channel folders, `export/new/` left clean (one harmless exFAT ghost); Reddit `export_reddit.py` incremental: **+124 posts / +1,467 comments** (cursor 2026-10-29 → **2026-11-10**). Reddit index re-parsed in Python (avoided the naive `awk` that dumps the whole file) and 122 new posts triaged; claims read from `export/reddit/posts/*.txt`, attributed `u/…` + date, cross-OS (Switch 2/Steam Deck) posts flagged. Discord findings incorporated in sections 4–6 (cursor was stuck at 2026-10-29, fixed manually to 2026-11-10 — exporter bug recurred).

### 1. Console titles via PC recompilation / port projects (07, README)
New compatibility class — decompiled native-PC recompiles (own game dump, not emulation) running on BC-250: **Zelda: TotK native recomp ~48–60 FPS** (dips ~48 central Hyrule; `valentderah/totk-pc-recomp`; u/TunderMuffins, 02/11/2026, reddit); **Zelda OoT Remake via the Eglantine/Lichii Switch-2 *emulator* ~stable 30 FPS** (u/Melodic_Yard_9797, u/GoodBoyShibe 08/11/2026, reddit) and the **`NotRexed/Hookshot` native OoT recompile ~25 FPS** until clocks tuned ("Green Hat Kid" = euphemism; u/Ordinary_Idea8964 08/11, reddit); **Bloodborne "BBport" 1080p solid ~90 FPS, no frame-gen**, one crash in character-creation (u/Krackar, 31/10/2026, reddit). **Mapping correction vs the first draft:** Eglantine is an emulator (not a recompile) and Hookshot is the OoT recompile — it is NOT "Super Mario World". Switch 2 emulation (Mario Kart World / new Zelda) is very rough — "instant crash, not even compiling shaders" for some (u/Ordinary_Idea8964 31/10, reddit).

- **New game data (Oct 20–Nov 10, reddit):** Driveclub PC port 45–60 FPS w/ artefacts (u/SeaworthinessGreedy8 20/10); BeamNG ~50 FPS FSR3 50% render (u/Existing_Elephant363 21/10); DS Remastered 30–45 FPS v1.004, lighting/magenta glitches (u/Mindless_Term_7587 31/10); Crimson Desert playable only with async-compute fix + HelixSR (u/switchroms 04/11); RE4 120→45 FPS area dips, no throttle, upscaler doesn't recover (u/Royal_Assumption_514 01–02/11). New 07 table.

### 1b. Notable new projects → 11 (verified via GitHub metadata, created/stars)
Eglantine-Community/Eglantine (5.7k, experimental Switch-2 emulator), valentderah/totk-pc-recomp (6.3k), NotRexed/Hookshot (5.8k, created 05/11), dashdogy/MFG-Unlocker (2.4k, = the "MFG Unlocker 1.7.0" bundled in 07), Snk-B/BC250-Cockpit-Pro (telemetry+HUD+PWA, 05/11), bandlayash/bc250-autotune (MCP server + boot watchdog), RobertoTorino/nexus (Win+Linux app hub), 62fixolab Bazzite-patched-images, thelamer/bc250-vcn, grykom/moonlight-qt-bc250, and two curated lists (kalpakprod/awesome-bc250, nunsie/awesome-bc-250). Kyty/Simpmix/memtest were already catalogued in prior cycles. PS4/PS5 *port* repos (Bloodborne BBport) intentionally NOT linked — copyright gray zone.

### 2. PSU safety warning (03, README)
Unbranded/rebranded AliExpress "flex" PSUs (blue/gold/yellow/white/red labels) have an irregular 12 V rail reported to **fry the microfit protection circuit (J2000/J2001)** or make a **custom BIOS flash fail** — if you own one, single 6-pin only, no microfit adapter, no custom BIOS; some sellers relabel as "Enhanced" (u/SomePuddingForYou + u/a_tiger_in_the_woods, 30/10/2026, reddit). New Problematic-PSU row + README Important Warnings #12 (safety must appear in both, DOC_STANDARDS §4).

### 3. SMU metrics-table export hang (10)
`amdgpu: SMU: No response msg_reg: 6` / `Failed to export SMU metrics table!` / `sdma0 fence fallback` — ~1-in-3 boots freeze the display (OS/SSH alive), also runtime-triggered by the bc250-control-center polling dashboard; ties to the SMU "table 3" read-concurrency note (06). Workaround = don't launch the poller; no validated fix (open question) (u/XenoKrysh, 09/11/2026, reddit). New 10-troubleshooting section.
- **06 corroboration:** a single unresolved reddit report (u/fragment_me, 31/10/2026) of governor-enabled crashes "overclocking or not" via an unlocked PCI-config access race — folded into the existing SMU read-concurrency note, not a new cause.


### 4. Upscaler default + DirectMesh version bump (07, 11, 05)
- **Proton default shifted** HelixSR Scaler → **FreeFG + HLX FSR 4** (_mastag, 07/11/2026): new 6-option `Insert` menu (HLX FSR4 / HLX DLSS Model E / FSR4 RC12 / HLX DLSS Preset K / HLX FSR 4 Full = FSR 4.1.2 / none), AMD FSR fallback = **FSR 4.1.2**, "Use the game's DLSS FG" checkbox, bundled **MFG Unlocker 1.7.0** + **fakenvapi v1.4.1**, FG starts off. OptiScaler fork fragmentation noted (three builds). HelixSR FSR4 upscale ≈ 1.4–1.6 ms.
- **DirectMesh v1.4 → v1.4.1** (08/11/2026): repo renamed to `lonewolf0622/Mesh-Shaders-for-Rdna-1`; now a **cross-distro `curl … | sh` installer**, no longer CachyOS-mesa-only; the v1.4 "don't update yet" regression is fixed in v1.4.1. Rows updated in 07 and 11.
### 5. Nagi Windows driver progress (05, 11)
- Nov-2026 devlog (01–10/11): DP 120/144/165 Hz link + timing fixed (desktop restart-loop gone), 3DMark Time Spy fixed, D3D12 stream-output + ExecuteIndirect >4096 mesh draws, FSR 4.1.2 barrier fix; **driver-level frame generation done but unreleased (~release 34)**; tester v35 flagged buggy, v36 in progress. 05 "What doesn't yet" revised (144 Hz/1440p + Time Spy items now addressed).
### 6. Cooling orientation (04)
- vvaaron — earlier a no-difference reporter — logged a personal-best Superposition score with good thermals by flipping the board (29/10–06/11/2026), crediting Old Lamer's orientation investigation. Reinforces the (open question) in 04.

### Excluded (Reddit + Discord, this window)
Switch 2 emulation (Mario Kart World / new Zelda) kept as a caveat only (not playable); Steam-Deck/PS5-only threads; the governor-crash PSA (u/fragment_me) folded into 06 as corroboration, not a new cause; Nagi cosmetic UI nits (wallpaper/white-window); PS5-side Superposition numbers in benchmarks/Superposition (not BC-250); sales/build/duplicate posts; PS5-RE material (staff restriction).

## October 29, 2026 — Oct 22–29 export cycle: Linux 7.3 + Mesa 26.2.5, HelixSR 3.x/HLX FSR 4, KytyPS5-native + PSVR2, BIOS V3.1 in progress, issue #1 fixed (02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 14, README)

Discord export: 63 channels (`--after 2026-10-21`, guild export incl. threads), 3,278 messages through 29/10 16:15; cursor 2026-10-22 → **2026-10-29** (set manually — the script's cursor scan did not advance, known bug). Reddit: +82 posts / +803 comments rendered (cursor 2026-10-29). `export/new/` emptied (one exFAT ghost entry needed `unlink`). Extraction by targeted greps + message-block digests in the main context (no subagents).

### 1. Issue #1 — Space Marine 2 measured FPS (07)
GitHub issue [katzzero/bc250-unofficial-community-guide#1](https://github.com/katzzero/bc250-unofficial-community-guide/issues/1) (Evansch0, 26/10/2026): the section listed only "~2x vs 6 cores". Added **40–45 FPS** at 1080p High/Medium on Heroic + GE-Proton 10-29 with frame gen 75–80 (tomioka.en.tanguitas, 05/02/2026); **15 → 25–30 FPS** in the campaign rippers section with 8 cores + 3.95 GHz, the origin of the old "almost double" claim (smcelrea, 27/08/2026); **≤40–45 FPS** at 1080p native with every setting on Low (soulygenius, 27/08/2026). Added the still-CPU-bound verdict, first-run notes (Retail executable, `winetricks vcrun2022`) and PS5 60 FPS-mode context (cubehacker8107, 27/08/2026).

### 2. Kernel / Mesa / Proton (05, 07, 11)
- **Linux 7.3 stable + Mesa 26.2.5** in the bc250 repo since 22/10; all three kernels (`linux-cachyos-bc250`, `-bore-`, `-rc-`) rebuilt; DirectMesh 1.3.1 rebased for `mesa-git` the same day (_mastag, 22/10/2026) [confirmed: @_mastag, 22/10/2026]. 7.2.x demoted to "previous default", 7.3-rc row marked superseded. SteamOS **3.9.5** release logged (yrouel86, 24/10/2026). CachyOS **EAC-signed kernel** for Fortnite-class anticheat announced (_mastag, 29/10/2026).
- **Upscaler stack churn:** per-game upscaler menu with **FreeFG + HelixSR as default** (27/10); **HelixSR Scaler 2.1.0 + HelixSR 3.1.0** starting on **HLX FSR 4** (28/10), **3.2.0** pre-release (29/10); FreeFG 1.1.0→1.1.4 (pacing fix for 3×/4×, generated-frame scaling back) (iamastrangeloop, 21–27/10/2026). GPU spoofing now defaults to auto and breaks some titles — GTA V Enhanced needs `BC250_FSR4_IGNORE_ANTICHEAT=1`, Monster Hunter Wilds hard-crashes if DLSS is selected without FreeFG (hexxeh/_nk10, 25–28/10/2026).
- **FSR 4.1.2 Lite BC-250 build** (lonewolf0622x, 23/10/2026): drop-in DLL, menu shows "4.1.2 Lite BC250 own", 1–1.09 ms @1080p / 1.60–1.80 @1440p / 3.7–4 ms @4K, trained against Model E; TLOU2 4K Balanced 67 FPS vs 43 with FSR4 RC11 (youcef03012, 23/10/2026); "the fsr4 dll can just replace fsr3 now" (29/10). RC11 shader-family oversight fixed in the fork (iamastrangeloop, 24/10).
- **HelixSR/GoT regression explained and fixed:** forced frame-gen on every launch caused 84–93 → 50 FPS in Ghost of Tsushima; Proton wrapper no longer rewrites the ini (MastaG, 22/10); HelixSR was also using FSR inputs and now uses DLSS inputs (lonewolf0622x, 23/10). Spiderman 2 / Lego Batman artifacts under FSR mode resolve under DLSS mode (fforduck, 26/10).

### 3. Custom BIOS + platform plumbing (02)
- **V3.1 in progress** (rescuemei, 21–29/10/2026): CU unlock, in-SMU governor, CPU OC, SMU reporting patch, ACPI patch and an optional power limit all set from firmware; **temperature-based voltage tables** found (userspace governors bypassed them — the likely cause of top-end instability); AVFS top-entry bug fixed (2100 MHz @ 985–990 mV, 2200 @ 1060–1090 mV on his boards); IMC fan table has **8 setpoints** and fan control may follow max(CPU,GPU). 8-core unlocks still revert on **cold** power cycles with runtime tools (u/Single-Order-8611 + u/apeto86, 27/10/2026, reddit).
- **jwagnervaz (Oct 2026):** ACPI/SSDT/**Secure Boot CA 2023**/FPDT/IOMMU fixed at BIOS level, Windows boot 35→25 s, **S3 + hibernation working on Windows and CachyOS without OS patches**, fTPM ported; APU PCI-ID rename attempt fails with error 43 (22–28/10/2026).
- **UART input hang** root-caused: RX IRQ never acknowledged; fix flips SuperIO UART from quiet to continuous mode (bangstk PR #28 mothenjoyer69/bc250-documentation; essdee4338/big_trov, 26/10/2026) — must be off by default if it ships.

### 4. VCN research (02)
- VCN is a **stripped VCN2 relabelled 2.02** (holde, 23/10) vs "functionally VCN 2.0.3" (dan2wik, 23/10); the "most boards are defective" narrative is contested by thelamer/big_trov (27/10) — the ~40 % figure stays a field observation, marked open question.
- **New target MP2/3/4** (TEE, A53, fusion hub): A53 accepts clocks/writes unlike VCN (dan2wik, 27/10) — possible SSD/DirectStorage offload. Keys catalogued: KDB root RSA-4096, VCN fw key RSA-2048 (punsh1734, 24/10).

### 5. Cooling / power / peripherals (03, 04, 08, 09, 10)
- **VRM:** one long sink across the chokes ≈ −15 °C, a 60 mm fan ≈ −20 °C more; GPU peaks ~90 °C at 1020 mV (hexxeh, 22–28/10); uncooled GPU-VRM ~100 °C in Furmark (caredil_bg, 28/10). **VRAM backside putty** holds ~75 °C (dan2wik/brammmmmmmmm, 23/10). Genuine PTM7950 is grey; pink is older/third-party material, Feihonda green performs close (d0c, 27/10).
- **PSU:** AliExpress "350 W" flex (`1005009193510613`) **burned out** after an hour of stress testing; board survived; "half the advertised wattage" (tiktak6359, 24/10) — added as a negative catalog entry.
- **PSVR2 works:** five-line DSC wiring patch for DCN 2.0.1; 4000×2040 @ 10 bpp over 2×HBR3, SteamVR + both Sense controllers, VRChat 40–55 FPS at 1520×1548/eye (u/Neat-Significance275, 29/10/2026, reddit). 08's "not yet functional" line replaced.
- **Washed-out colours → turn HDR off** (u/toomanypubes, 28/10); **CEC** via UGREEN adapter + Bazzite Portal, TV-dependent (u/Nova2127u, 25/10).
- **WiFi:** Game/Desktop mode drops fixed by matching the "Force WPA Supplicant backend" setting; AIC8800 "AX900" works via `aic8800d80-dkms`, MastaG sent a 7.3 fix upstream (yrouel86 28/10; _mastag 25/10).
- **USB storage:** rear USB 3.0's 5 W budget browns out 2.5" HDDs; feed from PSU 12 V and set `/sys/bus/usb/devices/usbX/power/control=on` to stop re-enumeration (dominic61, 21–22/10) — new 10 section.
- **CP2077 v2.5 patch (22/10)** removed FSR 3 upscaling, keeps FSR 2.1/FSR 4/FSR 3.1 FG; small regression reports (43→67 FPS notes, 1080p max 59 on 8c/3.9 GHz + 40 CU) (halil_iboo/mahmudnaqi/_kierownik, 23/10).
- **Idle:** 66 W/board with SMU governor + 50 MHz idle (cyberfrank1990, 27/10) alongside the existing 44–49 W reports.

### 6. Emulation, VR, inference, prices (07, 11, 12, 14)
- **KytyPS5-native** (superkeka/KytyPS5-bc250): Astro Bot 45–55 FPS, GT7 40–60 FPS with native GPU execution (u/Several-System1535 26/10, u/icepatfork 28/10, reddit) — new Emulation rows in 07 + tool entries in 11/14.
- **QuarkStar (Ninnix/q36)** beats llama.cpp with MTP: 30+ tok/s on Qwen3.8-27B IQ3_s (40 CU/1850 MHz), 80+ tok/s on the 35B-A3B MoE without MTP; Moraine v0.4 released and QuarkStar integration planned (nicolodeva/hojnikb/oldbog, 21–25/10) — 12 updated.
- **Prices cooled:** eBay tested boards **$200–240**, one >10-unit seller at $207, outliers $70/$148/$150-no-BIOS; AliExpress ~$207–209 pre-coupon; PS5 (~$220 used) now the standard comparison (xerxes3rd/zerosumpr/mintchoc0, 22–27/10) — 11 price table + 14.
- **Telemetry caveat (06):** kernel driver "reads the clock states backwards" (big_trov, 26/10).

### Verification notes
- Deliberately excluded: general-offtopic/voice chatter, case-gallery posts with no new design (24/25/26/27/10), "is it worth it" price debate without listings, PS5 reverse-engineering material (staff moderation 05/10 still in force), Kyty videos without measurements.
- No docs claim was taken from an unattributed source; reddit items cite `u/name, date, reddit`.

## October 22, 2026 — Oct 9–22 export cycle: Windows Nagi driver works, VCN firmware packaged (+ ~40% hardware caveat), HelixSR Scaler/2.0.0 + FreeFG, UGREEN CH7218 VRR fix, sub-50W idle (02, 04, 06, 07, 08, 11, 12, README)

Discord export: 99 channels (`--after 2026-10-08`), messages through 22/10/2026; cursor 2026-10-09 → **2026-10-22** (fixed manually — exporter bug recurred). Reddit: +172 posts / +2,311 comments (cursor 2026-10-22). `export/new/` emptied. Extraction done with targeted greps in the main context (no subagents, per maintainer directive); every claim re-verified against `export/project-forums`, `export/bc250-resources`, `export/benchmarks`, main chat and `export/reddit/posts`.

### 1. Windows 11 driver is now functional (07, 11, README)
- **D-Ogi/amdgpu-wddm ("Nagi")** — open Windows 11 x64 driver: desktop, **Direct3D 12 with ray tracing and Vulkan** run on the GPU; underneath it reuses Mesa RADV + ACO, DX12 games go through DXVK/vkd3d-proton inside the driver. "It's operational already" (dogi013495, 13/10/2026); remaining work is third-party hw compat (DP→HDMI adapters) + game coverage. **Windows 23H2 recommended** (24H2/25H2/26H2 VidMm mapping regression; 26H2 pending for WHQL/HLK). **Nagi Control App** switches VRAM 8/8↔12/4 + debloater. Tester builds `0.7.216.100-tester.29/.30`; Code 43 workaround `bcdedit /set {globalsettings} highestmode on`; 2560×1440 blank-output bug open. Test-signed → **anticheat games blocked until signed** (hojnikb). Supersedes the "no Windows GPU drivers exist" headline (README 5/24/87, 11 Windows section renamed). Old Lamer "Nagi vs Linux" video logged (19/10/2026).

### 2. VCN — firmware packaged, hardware reality checked (02, README)
- ps5-linux VCN power-on patch (@rmux, PR #38) ported to **`linux-cachyos-rc-bc250`** only, opt-in `sudo pacman -S bc250-vcn-fw` + `limine-mkinitcpio` (initramfs must see the blob); firmware from ps5-linux (AMD license), not linux-firmware (_mastag, 08/10/2026). **PSP still refuses it** → next test kernel direct-loads; early reports mixed, "possible he just has a broken vcn" (hojnikb, 08/10).
- **Hardware caveat:** only **~40% of chips** have a VCN block that powers up — "out of the 9 I have, only 4" (~60% fail / 40% pass, correcting an earlier 70% mis-speak); dead blocks hang on register read (holde, 09/10/2026). IP-discovery `harvest=0` ≠ healthy (kalpakprod/bc250-vcn-psp-findings, shared by lildebil0, 09/10).
- **H.265 root cause:** registers are per-codec, not shared — "initialized all the registers as if they were the same, but apparently they are not" (holde, 09/10). **SMU firmware semantics:** verified only on initial load, reloaded from ROM every reboot (injections don't persist warm); dead SMU → cold-reboot only (rescuemei, 20/10). **Brick+recovery:** bjaan patched the signed SMU blob → brick; recovered via CH341A SOIC8 clip on BIOS_A1 (`flashrom -p ch341a_spi -w backup.rom`) (20/10). **SMU→SPI debug channel:** SMU can write SPI pages as a timing-encoded output when x86 is dead ("lolserial") (rw_r_r_0644, 21/10). fj60fan1059 posted a full register-level UVD/VCN bring-up sequence (22/10) — active, not yet succeeding.

### 3. Upscaler default shifted + FreeFG (07)
- **HelixSR Scaler** (OptiScaler + HelixSR, by lonewolf0622x) is the new Proton default (15/10): runs NVIDIA **DLSS Model E as D3D12 compute**, pick DLSS/XeSS/FSR in-game, `Insert` menu; also **experimental DLSS Frame Generation** on BC-250 (Halo CE 2259×1271→4K, 2× FG, ~3.2 ms). D3D12-only; D3D11/Vulkan keep FSR4. Versions **1.9.0+Scaler 1.0.3** (15/10) → **2.0.0+Scaler 1.1.0** (19/10, single `amd_fidelityfx_dx12.dll` does upscaling + FG). **FreeFG** opt-in (20/10, daniel-h-0/freefg): Intel XeSS FG 2× + BC-250 shaders + VRR-pacing layer (`PROTON_USE_OPTISCALER=freefg|freefg-helixsr`; Spider-Man 2 HelixSR ~1.7 ms vs FSR4 ~5.3 ms); anticheat opt-out `BC250_FSR4_IGNORE_ANTICHEAT=1` / `~/.config/bc250-fsr4/ignore-anticheat` (_mastag, 15–20/10).

### 4. Display, idle, cooling, inference
- **UGREEN CH7218 adapter firmware** (`bc250-ch7218-fw`, 08): UGREEN shipped 07.00.69 after the community report; it regressed VRR (no advertise), fixed in **v1-5** with patched `tmds` images + `amdgpu.bc250_ch7218_vrr=1` + power-cycle (LG OLED G5 tested). `original`/`ugreen-69`/`tmds-69` images; flash over SSH (_mastag, 10–20/10/2026).
- **Sub-50 W idle** (06): filippor governor branch governing memory+fabric → 46 W (iridium.io) / 49 W (iamastrangeloop) / 44 W (snoop05), but P-state cycling unstable; wall idle depends on PSU light-load efficiency.
- **Cooling orientation = open question** (04): capt.cat_13 heat-pipe-gravity hypothesis; dominic61 controlled stock-heatsink test ≈20 °C swing (upside-down 61 °C vs right-side-up 83 °C, scores equal); _wesk/vvaaron zero difference; case-vent confound; snoop05 notes heatsink-revision + VF-table variance.
- **macOS** (11,12): jwagnervaz "all issues resolved, audio working" separate release coming (djaykay, 08/10) — unreleased (open question); MLX/Metal not faster than Linux/Vulkan for inference, ~10–11 GiB usable vs ~14.7 GiB on Moraine (hojnikb, 17/10); Moraine v0.2.1 figures already logged.
- **11 repos/coverage:** D-Ogi/amdgpu-wddm, kalpakprod/bc250-vcn-psp-findings, daniel-h-0/freefg; Digital Foundry already logged; new Old Lamer Nagi video.

### 5. Reddit sweep — new posts 10–22/10/2026 (11,09,13,07,04,README)
- **BC250DB** (https://bc250db.com) — community game-compat / benchmark / config platform, PT-BR + EN, open beta (u/Daivit_Charles, 13/10/2026) → 11 Primary Documentation.
- **bc250-ha-bridge** ([phiiaz/bc250-ha-bridge](https://github.com/phiiaz/bc250-ha-bridge)) — Home Assistant ↔ BC-250 MQTT bridge; sensors + sleep/reboot/desktop-switch/WoL; GPU clock control via the governor's runtime D-Bus (default ceiling 2200 MHz, voltage/CU read-only) (u/Affectionate_Bid5696, 15/10/2026) → 11 Governor/Monitoring.
- **USB 3.0 → 2.4 GHz interference PSA** — rear USB 3.0 ports jam BT/WiFi dongles; fix = USB 2.0 / extension / M.2 Key-E riser (u/Melodic_Ad_5097 + ProEntomologist + User5281, 19/10/2026) → 09.
- **Price spike (Oct 12–20)** — AliExpress listing briefly off-site, Canada ~$400 (was $250), EU eBay €400–450, community "$500 soon"; cause = YouTube/LTT coverage + finite used stock. Also: pja's note that the GPU is "a weird mix of two different RDNA generations" → why no existing Windows driver was tweakable (→ 11 Windows Drivers). Price-history table + README mirror updated.
- **Epic native-Linux launcher preview** + upgraded EAC / Fortnite-for-Linux (u/A7XFAN1998, 14/10/2026) — but requires Secure Boot+TPM2.0+IOMMU, not a BC-250 path today (open question) → 07 Games That Don't Work.
- **Orientation** independent reddit confirmation: +10 °C on stock heatsink when rotated for an mATX case (u/Sudowoodo-Official, 19/10/2026) → 04.
- **Animaltech Cub family** — Cub Ice remake (10/10) + Cub Ice V2 / Project 5 / Cub Twin teased for MakerWorld (14/10) → 13.
- **Emoji-policy fix:** a stray warning glyph used in prose in the previous `f4b5bb9` commit (06 idle bullet) converted to plain "Caveat:" — DOC_STANDARDS §8 (status glyphs allowed only inside table columns).

### 6. Doc-architecture: Windows 11 pointer in 05 (05, README cross-link)
- Added a **Windows 11 (Experimental)** row to the Distribution Comparison table and a short subsection (heading `#windows-11-experimental`) — **decision-table row + gotchas only**, install steps left upstream in the D-Ogi repo to avoid drift (DOC_STANDARDS §1). BC-250-specific gotchas: 23H2 recommended, fixed VRAM 8/8 or 12/4, Code 43 → `bcdedit /set {globalsettings} highestmode on`, 2560×1440 blank-output bug, RADV/ACO+DXVK/vkd3d underneath, and the "weird mix of two RDNA generations" reason no existing Windows driver was tweakable (u/pja, 20/10/2026, reddit). Marked (unverified) — not reproduced by us end-to-end.
- **Link + accuracy fix (verified against https://github.com/D-Ogi/amdgpu-wddm README):** the earlier mentions were inline-code/italic, not clickable — added the real repo hyperlink in 05 and README. Corrected per the source-of-truth repo README (newer than the devlog): "Windows 11 x64 **23H2 or newer**, Secure Boot **disabled**", **test signature**, **PolyForm Noncommercial 1.0.0**, **GitHub-Releases-only distribution (fakes warning, SECURITY.md)**, **74 stars**. Added the repo's own "Status" split (works: D3D12 FL12_1+DXR1.1 Witcher3 RT, D3D11, D3D9On12, Vulkan RT/Quake II RTX, OpenGL 4.6 via Zink, auto-clock to 2000 MHz + 40CU unlock, HIP early runtime, H.264 via Media Foundation; not yet: >300 MHz pixel clock / 144 Hz@1440p, hibernation, some GPU hangs stop Windows, D3D/Vulkan CTS, 32-bit OpenGL, non-BC-250). Listed sibling pinned repos (mesa-amdgpu-wddm, dxvk, vkd3d-proton, dxil-spirv, dxbc-spirv). Softened the H.264 encode claim (repo does not confirm it uses the gated VCN block — open question).
### 7. Repo-release reconciliation (05,06,11) — maintainer policy: read READMEs, don't clone/diff
- Checked the doc-coupled repos via `gh api .../releases/latest` + repo READMEs (no clone). Findings vs our claims: **HelixSR v2.0.0 — current**, **DirectMesh v1.3.1 — current** (current). Reconciled the brittle pins: Nagi tester was pinned ".29/.30" → repo now ships frequent test-signed releases (latest `v0.7.216.103-tester.31v3`, 20/10/2026); steamos toolkit → latest v1.10.4 (16/10/2026); filippor governor → latest v0.4.14 (03/10/2026). Switched all three to **"latest GitHub Release" + as-of date** phrasing (DOC_STANDARDS §2 — no drift-prone version pins). Also aligned 05 Windows version to the repo README ("23H2 or newer, Secure Boot disabled") over the older devlog note. Watchlist + method recorded in `ai/AI_PROTOCOL.local.md`.

### Verification notes
- Superposition record **unchanged at 5865** — hexxeh couldn't reach 5800s at similar clocks (10/10), "this is the record"; seb.gauge/leandrosalvas runs were images without beats (not logged).
- Deliberately excluded: "game that defeated the bc250" (nataliezaki, 21/10 — no config), vague "no vram leaking" meme, PS5/RE material (staff restriction), Steam-Deck-only flatpak thread already covered.

## October 9, 2026 — Sep 26–Oct 9 export cycle: VCN H.264 demonstrated, in-SMU governor works, DirectMesh/HelixSR defaults, Superposition 5865, big tool wave (02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14, 00, README)

Full-scan update against fresh exports (Sep 26–Oct 9, 2026): 142 channels exported, cursor 2026-09-26 → 2026-10-09 (fixed manually — exporter bug recurred). Reddit archive swept +193 posts / +2,882 comments (cursor 2026-10-09). Sources: extraction passes over `export/project-forums`, `export/bc250-resources`, `export/benchmarks`, `export/help-thread`, main chat (gap ranges fully re-covered) and `export/reddit/posts` — all claims re-verified with direct greps before editing.

### 1. VCN — H.264 running on the real block (02, 11, 14, README)
- holde announced VCN H.264 encode working (04/10/2026) via a **self-signed driver + slightly tweaked BIOS**; janky, **does not survive reboot**, H.265 crashes ffmpeg; ~4 ms encode at 1080p 12–15 Mbit; "performs slightly worse than the Vulkan encoder, at least at the moment"; not a Windows kernel driver — "closed source version of AMD's GPU driver" [confirmed: @holde, 04/10/2026].
- Root-cause intel from #vcn thread: VCPU never fetches (`UVD_STATUS.VCPU_REPORT` unset); `CC_UVD_HARVESTING=3` is a **firmware-written latch, not efuse** — UVD-disable fuse SMN 0x5D928 reads with disable bits clear (rukkusireland 28–29/09; uhthomas 30/09); PSP `LOAD_IP_FW` → `0xffff0008`; V3 BIOS KDB **missing usage-6 entry** vs Steam Deck; navi12 case-0x13 power-on sequence identified as the absent element, BIOS decomp "mostly done"; boot-ROM chain 0x5db24→0x10c6→0x1f81c (phish32786 01/10). New hubs: hciengr.github.io/bc250-vcn-community, m2jgh8tg7r-bot/bc250-vcn-linux-research; vulkan-encode stopgap in use for WiVRn VR streaming. PS5 first-run binning "40% pass" claim logged (unverified). Staff paused PS5 RE discussion (05/10/2026) — logged in 11.

### 2. In-SMU GPU governor functional (02, 06, README)
- rescuemei/punsh1734: SMU governor governs in-OS (500 MHz idle without software governor; "ITS GOVERNING", 04/10/2026); AVFS table at SMU SRAM `0x18760`, 8 freq/offset pairs, +0.10 V droop compensation; busy signal = SMU CU accumulator; 80 °C target with 6–7 °C overshoot; proposed defaults 350–2000 MHz, 1500 @ 1000 mV safe baseline; boot mode flag pins "forced clock from host" — governor present in SMU firmware but disabled (hexxeh corroborates: DPM tables exist, load % at SMU 0x112A0). Next community BIOS to bundle governor + CU unlock + VRAM temp behind a patches menu (03–07/10/2026).
- 06 updated: voltage-floor rules — never <700 mV min (froginasock., 25/09); low floors board-dependent (green screen until 350 MHz @ 760 mV — dominic61 04/10; 700 MHz floor fallback — yrouel86 06/10); 6.25 mV step granularity (dan2wik 07/10); field crash data 1850 default vs capped 1500 / 2000@1045 (demoxtm 05–06/10, AI-assisted analysis flagged); Governor Manager GUI + persistent ACPI + bisect tools (RobertoTorino) registered in 06/11.

### 3. Graphics stack defaults flipped (05, 07, 11, README)
- **DirectMesh 1.3.1 default-on** for BC-250 in CachyOS `mesa`/`mesa-git` (`RADV_DIRECTMESH=1` obsolete, `=0` opts out; fixes 4K hang — 23,000 frames clean; GTT index storage; Mesh CTS 1,902/1,902; ≤1% delta across 44 cases; `gpu_recovery=0` SSH tip) (_mastag 09/10/2026). **HelixSR (1.0.2→1.4.1) default upscaler** in the three bc250 Proton packages (`PROTON_USE_OPTISCALER=helixsr|fsr411f`); D3D12-only; BC-250 timings ~1.4 ms @1080p Quality / ~4.4 ms @4K Perf; QSSM Light/Ultra 1.80/2.00 ms at 1080p; Diablo IV resource-count issue fixed downstream. "fsr4 got obsoleted with helix" (hojnikb, 05/10, benchmarks/Black Myth Wukong:53 — verified). XeFG/XeMFG: CP2077 2× "+22% over Intel's shaders, +48% over no FG", 19 games pre-verified, **Discord-only, no GitHub (restrictive TOS)** — first-class entry in 11. Kernel matrix: 7.2.8-1.219/7.2.9 + Mesa 26.2.4; audio-clock fix merged for 7.2 (Trov via _mastag 25/09); UGREEN DP→HDMI audio regression on bc250-7.2, works on 7.3-rc4 (keiser1080). Canonical anchor + mirrors updated (00, 05, 06, 08, 10, README).

### 4. BIOS/unlocks (02, 05, 11)
- P5 experimental: **disables EFI-script changes** (datguybarney 29/09); ReBAR toggle exists only on P5, always-on/no-option in P3 (25/09–02/10 correction; big line 15419 "would not move to the p5 bios"). "Official 5.00 BIOS + runtime unlock" forward claim logged with (need confirmation) (game_play267_84989 06/10). MeiMeiDXE **V3** BIOSMOD (ACPI/SMU/core unlock + manual core selection; post-flash boot-loop fixed by enabling unlock+ACPI injection — kgmtl 29/09). EFI runtime CU unlock early results + [onlinermm/bc250-efi-cu-and-memory-temperature] (punsh1734 02–04/10). [evilpotato/bc250-partial-core-unlock] (7c/14t, AI-authored — disclosed) supersedes the Aug "custom masks not available yet" line, kept with Update pointer. 8-core toggle default-off + CMOS-clear revert (chokunplayz 25/09). Bazzite metrics kernel module (punsh1734 29/09) + "8 cores without SMU patch = garbage telemetry" (_mastag 08/10) + big_trov extended-struct proposal (07/10). SE symmetry (38 enabled → 36 effective) added to 02 §Performance (dreamtheduk/jackjt8 04/10; u/rufiohProbably reddit 09/10).

### 5. Superposition record & benchmarks (07, README)
- **Record: 5865 by nhoj0176, 2350 MHz GPU, Linux** — confirmed in-thread by big_trov (07/10, benchmarks/Superposition:345-349). gennro "~5900 (May 2026)" **demoted to disputed/unverified** — two record checks state "5800 something"; both rows kept with attribution. New "New Benchmark Data (Sep 26–Oct 9)" table: SWGF 1440p locked 60 / 4K 30 lock (_wesk 06/10), Witcher 3 RT Ultra+FSR4 ≥60 1080p (dmooney65 30/09; video config 36CU 2GHz@960mV 8c 3.8@1170, chat:12739), Clair Obscur 68–75 battle-min 56 (mavcom 27/09), NTE 50–55 DX11 (shanty_339 01/10), Arc Raiders 4K60 (cubehacker8107 05/10), Furmark 139/151 fps @1850/2150 1030 mV (vvaaron 28/09). Wukong HelixSR retest (hojnikb); Control Resonant XeMFG x4 80 fps (dmoraza 25/09); RDR2 40→80-90 fps switching 8/8→512 split + big_trov dynamic-vs-fixed explanation, 12 GB vs 8 GB caps (25/09); Geekbench Vulkan 93k/95k (halil_iboo 26/09). PTM7950 +~10% score (dominic61 04/10).

### 6. Display/audio (08)
- DP→DP desync root cause + upstream fix: wrong DCN clock table (700k vs 600k) from bad hw-rev check order + "assume no spread spectrum on dcn201" (big_trov 04/10). Dated forecast ("7.2 expected to carry…") resolved — merged. HDMI-CEC: MastaG `bc250-cec` package + UGREEN 8K CEC-capable (keroppl_wizard 09/10). dropbomb__ EDID-override module pushing 4K120 on cheap adapter + "kernel bug limiting adapter capabilities" logged as (open question).

### 7. Power/thermal (03, 04, 06)
- Wall: gaming 240–250 W typical / Furmark 300–350 W (alchemy07011976 06/10); idle floor = GDDR6 ~25–35 W (no dynamic clocking); mem P-state 3→0 halves idle ~60→30 W (dan2wik 06/10) with fabric-fault caveat (~1/10 lockup on P-state writes, dan2wik 05/10); 12V window 11.4–12.6 V (hackerknownascbps 25/09); board tolerant to ~9 V loaded / ~7.6 V boot; VRM efficiency sweet spot 12.8–13.2 V (dan2wik 03/10); 8-pin: rated 150 W, ~200 W fine, >250 W "unmistakably warm" (dan2wik 07/10), one melted after sustained ~300 W (hojnikb 03/10); MODDIY cables are **EPS 4+4 with mirrored pinout vs PCIe** (hashtagoctothorp 01/10); mosfet.party adapter needs PS_ON keep-alive (07/10); ESP32 direct-drive burn warning (serverror 28/09). VRM hard limits + "no power limit in BIOS, thermal only" + AVFS overvolt above 2 GHz (no PPTable) + separate VRM/FCH I2C buses → new canonical 02 section (punsh1734/rescuemei/big_trov 04–05/10). Hexxeh `bc250-vrm-dkms`/`bc250-memory-dkms` registered (03/11). Cooling quantified: PTM 8–10 °C, 3 burn-in cycles, pressure = main failure cause (shibly 29/09, capt.cat_13 01/10, d0c 26/09); VRAM→heatsink pads 75→60 idle / 95→82 load (dan2wik 08/10); VRM 11/14 mm strips −10–15 °C (hexxeh 05/10); J4003 breakout repair for burnt 12V fan trace (caredil_bg 30/09–01/10); hacksaw 32 TPI / tape / fin-holder notes (mahmudnaqi 26/09–05/10); second-fan debate now lists both sides incl. holde "8c 40CU probably needs two" — open question. README **warning #11 added: CPU Vid ≤ 1.325 V** (yrouel86 07/10) + mirrored in 06.

### 8. Troubleshooting additions (10)
- S3/S4 unsupported confirmation (holde 26/09); `radv_enable_unified_heap_on_apu` breaks VRAM detection (TLOU — jorisfort 03/10) with `Failed to pin framebuffer … -12` signature (demoxtm 04/10); Game Mode D3D12 crashes → `-dx11` workaround (tirantrex 05/10); green-screen low-floor entry; texture streaming → CU stability (Cairn fixed by masking to 32 — ryanplugs 07/10); "repaste → dead board" = dislodged CMOS pin cap (luanemerenciano); instant 50→95 °C = TIM/pressure failure (wraithxt1 29/09); Bazzite 44 encoding-fix render-group + x265-libs fix (mix2.6 02/10); BIOS-brick recovery notes (flashrom Windows build, UsbAsp-flash, "just needs a reflash"); Control Center × config.toml duplicate-key TOML crash (brian_aniki 27/09).

### 9. Toolkits, repos & OS (05, 09, 11, 12, 13)
- SteamOS 3.8.28 (kernel 6.18.50, wifi OOTB, GoL coverage) — 05/09. rpf16rj real-toolkit v1.9.x trail (encode option, pwm fans, DSC race caution); YAST 0.28.3→0.28.7 trail incl. radv-r2 alt path (05/11). macOS Tahoe 26.7.1 with Metal 3 via amethyst8118 OpenCore + **MetalCyan** kext (PID→RX 5700 rename; VCN stubbed) — 02/11. NixOS: TesseractCat/bc250-nixos + Jovian first-boot success (stephen.judkins 04/10). WiFi: AIC8800 ❌ entry + ronnyf out-of-tree driver (09). Inference: hojnikb/moraine v0.2.1 (+1.5–2 GB VRAM, sub-200 MB idle, Qwen 27B @100k), 4claps/bc250-llama-cluster, printsc 5U rack node (third node doesn't help pipeline parallelism), 6-board reddit cluster (12). Cases: AM4 adapter (1829789, capt.cat_13), AM5 mount (1826539) + companion (1574416) (parmyii), DeepCool CH160+ (1771269, seb.gauge), Steam Machine Redux (1649679, game_play267), loddio/bc250-pico-power-bridge DualSense wake (13/03/11). GoldenEye-Recomp port (11). **11 repo-activity snapshot section dropped** per single-snapshot convention (Sep 14 note "drop on next pull").

### 10. Reddit sweep (14, 11)
- +193 posts archived (total 2,632; cursor 2026-10-09). New in 14: SE-symmetry buying advice (u/rufiohProbably), 6-board cluster (u/Ok-Breadfruit-3523), "should I buy" → Xeon alternative take (u/NaddaNadda2), price-guide post: $281.10 list → $241.10 (COM40E) → **$47.85 best-case with full $200 Rakuten cashback**, $102.85 w/PSU (u/Tama47_ 09/10); Oct rows added to 11 Price History (Discord: WTB €175 max; UK flashed board sold, price unstated). VCN open-question bullet updated with holde's demo.

### Corrections & attribution fixes made during verification (audit notes — maintainers only)
- VCN demo attributed to **holde** (researcher pass had "de_w23"); Geekbench to **halil_iboo** (pass had datguybarney); ESP32 PS_ON quote to **serverror** (had hashtagoctothorp); framebuffer -12 to **demoxtm** (had datguybarney 25/09); mem-P-state 60→30 W discord quote to **dan2wik** (had u/Ok-Breadfruit); "glitter bits" to **holde** (had de_w23). Researcher "QuarkStar" inference engine could not be found in any export → **not documented** (hallucination or wrong-server channel). Two researcher quotes not found verbatim ("second fan doesnt add that much…" attributed hojnikb; Clair "on par with PS5 version") — replaced with verified text. Wukong "fsr4 got obsoleted" verified at benchmarks/Black Myth Wukong:53 (not FSR4 thread as pass-2 stated).

### Coverage caveats
- `general-offtopic` sampled (lines 1–300, 1000–1200 of 20k); `non-bc250-related-projects` not audited (off-topic); announcements read fully (2 staff posts); reddit new posts read selectively with index swept; some help threads lacking a verified resolution were left out (Jump force, "Bazzite won't start after Shutdown", rcom).

### Follow-up sweep (user-requested, no agents — 09/10/2026): items the extraction passes missed
- **Power-limit thread actually existed** (pass-1 claimed "file not found"): merged into 02 → phases per rail (4/2/2/1/1), ISL99360 60 A smart stages, SM4309 series switches, ISL69247 shared-controller hypothesis, crash signature (reset dead + wall <30 W), 270 W success vs 330 W safe, and the **hidden NVRAM vars `VRM_CURRENT_LIMIT` (TDC 65 A) / `VRM_MAXIMUM_CURRENT_LIMIT` (EDC 95 A)** in the AmdSetup store (essdee4338, 05/10/2026). Pointer added in 10 §Hard Lock.
- **Reddit-only finds** (archive re-swept by title): HTWingNut 7-game cross-OS shootout incl. gain priority "CUs → GPU clock → cores" (07); RicoLycan PSA subtly-broken CUs — RT/HelixSR-only pipeline freeze — + duggasco `bc250-compute-verify.sh` + dead `memtest_vulkan` link note (02 CU Health); Jeblg orbital-sander fin removal, 330 score (04 Method 5); Thaneous CH341A pins-7/8 unbrick + 5V-design-flaw warning (02); redfoxkiller full PyTorch/ROCm **PPO training** stack, `amdgpu.bc250_flush_by_runlist=1` as the breakthrough (12 + 11 GabriWar row cross-ref); Digital Foundry Direct Weekly #284 + Old Lamer HelixSR-vs-FSR4 video (11); GreatApo/BC250_ESP32_ATX_PSU + Thunkar/bc250-esp32-switch (11); plain-DP-to-HDMI-cable TV fix (08); in-game black-screen cluster + community mitigations (10); GRUB-shell-at-boot (10); flatpak `/var` overflow on immutable SteamOS (05, need confirmation); ComfyUI Z-Image Turbo native-ROCm numbers + navi12 SMU-firmware swap / SDMA-2-lane, from the Aug-9–25 window previously uncataloged (12); PTM tear handling + putty combo report (04); Gears-of-War E-Day "running" screenshot without config — deliberately not documented.
- Attribution/spelling fixes from this sweep: parmyii (was "parmmyii" in 13), hojnikb second-fan quote located at bc250-resources/Stock Cooler Fan Performance:23-24 (pass-2 had wrong path; 04 corrected), 14 HelixSR/comparisons now cite verified reddit lines.


## September 26, 2026 — Sep 15–26 export cycle: kernel 7.2.x, Vulkan-compute encode stopgap, VCN PSP route, FSR4/mesh forks, DSC/governor race, new benchmarks (02, 05, 07, 08, 10, 11, 13, 00, README)

Full-scan update against fresh exports (Sep 15–26, 2026): 135 channels, ~9.4k messages in `bc250-chat` alone. Cursor 2026-09-14 → 2026-09-26 (fixed manually after the exporter cursor bug). All claims cited to after-2026-09-13 exports.

### 1. Kernel matrix — CachyOS now 7.2.x (05, 00, 10, README)
- Canonical **[Kernel Support Matrix](05-os-installation.md#kernel-support-matrix-canonical--as-of-2026-09-26)** moved from 7.1.x to **7.2.x** (7.2.4/7.2.6-1); 7.3-rc4 in testing. On 8-core boards the CachyOS kernel needs the `0001` telemetry patch — without it the stock kernel assumes a 6-core SMU layout and reports broken telemetry / no GPU activity (_mastag, 15–16/09/2026) [confirmed: @_mastag, 16/09/2026]. `bc250_hdmi21` is now default (_mastag, 20/09/2026). Updated heading anchor + all 5 dependent references (00 §distro/§kernel, 10 §wrong-kernel/§checklist, README warning).

### 2. Vulkan-compute encode stopgap — verified, not VCN (02, 11, 10, README)
- `simpmix/bc250-encoding-decoding-fix` v0.4.0–v0.4.2 (H.264/HEVC via Vulkan RDNA 2 compute shaders). **Verification (user-requested):** reported working for `ffmpeg` VA-API (dmooney65, 13/09/2026) and integrated as a SteamOS toolkit option (rpf16rj, 20/09/2026), but **falls back to software encode in Sunshine/Moonlight**, is "slower than software" in one test, its own test suite failed (`EncodeBitstreamTest` aborted), gain over CPU encode is ~2% at best (holde, shalasere, 13/09/2026), streaming "eats half your fps or more even at h.264" (thelamer, 21/09/2026), and the bundled `bc250-audio-fix` DKMS module races the in-tree audio driver (_mastag, 25/09/2026). Documented as stopgap-only in 02 VCN research + 11 repo table + new 10 troubleshooting entry.

### 3. VCN — PSP route (02, 11)
- shalasere publishes run results at `Shalasere/bc250-vcn-research` and reports "leveraging a 'bug' mentioned in the vcn channel to write some psp stuff… to make the vcn power on and start talking" (16/09/2026) [confirmed: @shalasere, 16/09/2026]. This is a lead, not a confirmed VCN enablement.

### 4. FSR 4 fork + mesh/R2 package (07, 11)
- `daniel-h-0/bc250-fsr4-fork` (branch `v4`) community FSR 4 fork (capt.cat_13, 16/09/2026). `luckiskind/bc250-radv-r2` experimental RADV R2 mesh package (baseline: lonewolf0622) — scene test ~84 FPS vs ~94 FPS for the standard FSR3 fallback, so useful only for native mesh/task/hybrid games (nonu0038, 24/09/2026) [confirmed: @nonu0038, 24/09/2026]. Added to 11 repo tables and 07 FSR section.

### 5. DSC / display + audio troubleshooting (08, 10)
- Toolkit v1.9.6: 4K120 over DP→HDMI 2.1 cold-boot fix + DSC debugfs override sticks (rpf16rj, 20/09/2026) [confirmed: @rpf16rj, 20/09/2026]. New caution: DSC patch races the GPU governor on reboot — PCON link training fails, display unstable until reconnect (tayne, 18/09/2026) [confirmed: @_tayne, 18/09/2026].

### 6. New benchmarks (07)
- **Control Resonant:** 1080p FSR Quality at 40 CU/8c; initial "mesh > fallback" claim corrected in-thread — FSR3 fallback ~94 FPS vs mesh ~84 FPS (nonu0038, 24/09/2026); one crash-after-logo report (methisfaction, 25/09/2026). **A Plague Tale: Requiem:** ~75 FPS FSR4 Quality (dmooney65, 13/09/2026).

### 7. Repos & case resources (11, 13)
- Added: `Shalasere/bc250-vcn-research`, `daniel-h-0/bc250-fsr4-fork`, `luckiskind/bc250-radv-r2`, `simpmix/bc250-encoding-decoding-fix`, `wdonega/bc250-llm-setup`. 13: ASRock BC-250 "complete-ish" CAD model on Printables (jackjt8, 15/09/2026).

## September 26, 2026 — r/BC250Gaming Reddit archive + new doc 14 (14, 11, README)

New Reddit source ingested via the community-run Arctic Shift API (no Reddit OAuth): `ai/export_reddit.py` writes one file per post to `export/reddit/posts/<id>.txt` plus `index.txt`/`index.json`; resumable via an append-only JSONL cache + checkpoints. Snapshot **2026-09-26: 2,439 posts, 31,779 comments**. Subreddit r/BC250Gaming created 2025-07-02, public, Spanish sidebar description, ~8.1k members (redlib). Web-tier source — scores/comment counts are frozen at archive time, not live.

- New **14-reddit.md**: community-pulse roundup (overview, technical leads, tools surfaced, price signals, builds, help topics, open questions). Not a second catalog — cross-references canonical files.
- Technical leads: BIOS recovery pinout **MX25L12872F** / **25Q128JVSQ** with CH341/CH347 (u/v6moto, 04/09/2026); video encode "stopgap" does not enable VCN, maintained fork recommended (u/Kasio-the-Queer / u/IAmJacksSemiColon, 25/09/2026); **Control Center CPU OC brick** 4000 MHz @ 1275 mV on 8-core BIOS (u/Wonderful-Clothes-25, 25/09/2026); governor hard-coded to card0, simpledrm did not fix (u/kwd114, 25/09/2026); **single vs dual fan: no thermal benefit from dual** (u/HTWingNut, 05/07/2026); AliExpress **FSP500-30AS bridges wrong pins** (u/david30121, 09/09/2026); **Metalfish 600 W twitchy overcurrent protection** shuts the board down under load regardless of cable count — 500 W works (u/User5281 / u/LeastOutcome7842, 25/09/2026).
- New repos surfaced (leads for doc 11): `Shalasere/bc250-vulkan-encode-stopgap`, `Expired-Pasta/AMD_BC250_BIOS_Reprogramming_MX25L12872F`, `evdokim/bazzite-bc-250-governor`, `redbeard1083/bc250-performanceprofiles`.
- Price signals Aug–Sep 2026: S&C/LTT coverage pushed listings to ~$200, then coupons/cashback brought boards back toward ~$100–130 (u/ChuuBaka, u/ilkap2005, 02–17/09/2026).
- Registered doc 14 in README index and 11 "Complete Index of Revised Files".

## September 14, 2026 — Sep 2–14 export cycle: GDDR6 per-chip temps, 1650 MHz boot fix, VRM v0.2.0/v0.3, DSC 4K120, new cases, new benchmarks (02, 03, 04, 07, 08, 10, 11, 13, README)

Full-scan update against fresh exports (Sep 2–14, 2026): 140 channels, 772 help-thread files. Cursor 2026-09-03 → 2026-09-14. All claims cited to after-2026-09-02 exports.

### 1. GDDR6 per-chip temperature — new diagnostic (02, 04, 03, 11)
- Canonical in **02-bios-and-firmware.md** new section "GDDR6 Per-Chip Temperature Reading via SMU/UMC (MR3)": per-chip JEDEC MR3 via `umc_read_temp_per_chip`, 8 chips + hotspot/average, P3.00 BIOS only, Micron VRAM, chip #3 ~10 °C hot (pan_rijovich, 12/09/2026; _fanoush_, 13/09/2026; dmooney65, 12/09/2026; holde, 13/09/2026). Caveat DQ-bus corruption risk. Integration in BC250-Telemetry v0.3 as opt-in `--memory-temp` (punsh1734, 13/09/2026). Mention pointer added in **04-cooling-guide.md** VRAM Cooling, and **03-power-supply-guide.md** telemetry section. Repos: pan-Rijovich/bc250-memory-temperature, onlinermm/BC250-Telemetry dev.

### 2. Intermittent no-POST — aging GDDR6 at 1750 MHz → 1650 MHz fix (10, 02, 11)
- New section in **10-troubleshooting.md**: root cause 1750 MHz past aging VRAM capability, fails memory startup check before display (brain_cylinder, 13/09/2026). Fix lowers to 1650 MHz via CMOS script, ~5% bandwidth cost, survives BIOS flash not CMOS clear, needs Linux+root+lockdown off. Field 6/6 clean boots. Project [Dream-Cypher/bc250-memory-timing-boot-fix](https://github.com/Dream-Cypher/bc250-memory-timing-boot-fix) + Reddit r/BC250Gaming, Pico U2F LPC capture, Claude Code disclosure. Repo added to **11-community-and-resources.md** BIOS table.

### 3. VRM telemetry v0.2.0 and v0.3 (03, 11)
- **v0.2.0 (06/09/2026):** FAULT/WARN badges on PMIC latch, CoolerControl file sensors + MangoHud per-rail VRM temps/power, v2 dashboard selectable chart window 30s/1m/2m, board illustration redrawn (punsh1734, 06/09/2026; @DemolQ, @tri3gubki-ops). **v0.3 (13/09/2026):** GDDR6 per-chip temp opt-in integrated from pan_rijovich, shows in dashboards/MangoHud/CoolerControl. VRM ~120 °C in Furmark (seb.gauge, 02/09/2026; hojnikb: 100–120 °C within spec). Dev branch onlinermm/dev, mirror primus192. Updated **03-power-supply-guide.md** telemetry section, **Last verified: 2026-09-14**.

### 4. DSC — 4K120 and PCVR (08)
- **DSC investigation (13/09/2026):** DCN201 subset missing DSC engine/power-domain/bitfield blocked PSVR2 and 4K120 4:4:4 via DP→HDMI (alexxxor_, 13/09/2026). **Breakthrough _tayne_ 13/09/2026:** DSC functional via Claude Sonnet 4.6 — 3840×2160 @120Hz over HBR3 32.4 Gbps + HDMI 2.1 FRL PCON, first time on Cyan Skillfish Linux; VRR works with CableMatters 102101; PCON functional, MST unknown; PSVR2 DRM lease still hangs ~5s in SteamVR. Patch _mastag_ `0011-gud-bound-tv-mode-count.patch`, package `DSC_PCON_SteamOS_3.9.zip`. New section in **08-display-and-audio.md**.

### 5. Heatsink variant comparison (04)
- **C vs B heatsink:** C outperforms B by **8–9 °C in Furmark**, 4 °C idle delta even after repasting B with MX-4 (serverror, 13/09/2026). Added to **04-cooling-guide.md** variants table.

### 6. Research & active projects — new threads (02, 11)
- **Additional VRAM flex PCB interposer (Sep 2026):** SMBUS on TPMS header can change memory topology (snodrat, 12/09/2026); big_trov flex PCB in works (0402 assembly, mirroring decoupling caps + vmemp, JLCPCB 0.4 mm, deco cap placement variance, memtest chamshell mode test); 8 chips idle ~15 W (b_rob1); broken PS5 VRAM source, cheatsheet forterfix.com. No working mod yet.
- **Voltage & EMFI injection testing (Sep 2026):** new thread benpeterson401185; refs PSPReverse/amd-sp-glitch, Habr pt article; Teensy 4 vs Pico controllers; no successful glitch yet.
- **SMU governor injectable DXE (Sep 2026):** rescuemei UEFI SMU probing tool targeting unused SMU region for DXE-injected GPU governor; watchdog timer fix, MCP + Deepseek; firmware not encrypted; P3 internal BIOS SMU/ABL unencrypted (rescuemei, lordantares, jwagnervaz., _mastag, 08–13/09/2026). Documented in **02-bios-and-firmware.md** Research section.

### 7. Benchmarks — new games + updates (07)
- **New games:** Where Winds Meet (dejan_994 20s drops, cubehacker8107 4K 50–60), The Blood of the Dawnwalker (lovelifetrustfaith 60 locked High FSR Quality, 1750/3700 stutter towns), Bodycam (zerosumpr 40–55 with ini tweaks), Dead Space Remastered (cubehacker8107 stutters 5–10s) — added to Single-Player table.
- **RDR2:** 38 CU 8c 2000 MHz 70–80 FPS 67–70 °C (shibly_91236, 04 & 07/09/2026).
- **Cyberpunk:** 40 CU 8c High FSR3 NativeAA+FG3.1 90–110 FPS (halil_iboo, 06/09/2026), 85 FPS mitigations=off (dbkretro, 07/09/2026).
- **Black Myth Wukong:** FSR4 360p→1440p matches FSR3 908p→1440p not worth, V4 +13% uplift, 4.1.1b no diff (hojnikb, 08–10/09/2026).
- **Superposition:** vvaaron ~4900 2300/4.0 Bazzite, big_trov expected ~5700, .lordantares 2230@1030 Mesa 26.2, nhoj0176 record 2350@1000 (2500 CPU) 66 °C@2100 60 °C@1900 (Sep 2026).
- **Furmark:** 40CU/2300 AIO S280, 38CU 2100/930, 8300@38CU2100, 8500+@38CU2200, etc. (adixd90, antmagl, shibly_91236 Sep 2026).

### 8. Cases — 3 new designs (13)
- **Minimalist update:** side grills slide, walls thickened, no visible screws, 2 grills blank, tabs (seb.gauge, 08/09/2026); front hole removed intentionally (11/09/2026); HP PD28/PL28 adaptation (capt.cat_13, 11–12/09/2026).
- **BC250 BeamCase Dupe:** MakerBeam XL 300×15×15 extrusions, ~110×220×340, not friction-fit, card-mounted fan compatible (chu, 13/09/2026).
- **Yet Another BC-250 Case:** SGI/Memphis 90s aesthetic, Qidi Q1 Pro 245³, prototype latches fitment WIP (keroppl_wizard, 11–13/09/2026). Updated **13-case-mods.md**, Last verified 2026-09-14.

### 9. VCN research — Sep 2–14 evolution (02)
- **Cold reset probe (rxl8819516, 03/09/2026):** SMN `0x0900c004` via SMU fw-window toggles `0↔1` but VCN MMIO stays `0xffffffff`; 5-entry table `0x00E188D8` replayed without effect; TMR 4 MB carveout notes; conclusion isolation gate still shut — needs PS5 baseline diff. **Gate table analysis (rukkusireland, 03–05/09/2026):** `t02 fw-table @0x286000 magic 0x5244 31 entries` drives `svc #0xf2 autoload`; op-id-8 is sole emitter of `t28 tag 0x1024 → clamp release 1 → 0x0900c004`; missing type-13 entry = silent BIOS disable. **2-byte BIOS patch (thelamer, 04/09/2026):** file offset `0x9970F4 B4 B1→00 BF` NOP bypasses gate byte at PSP-private SRAM `0xe18b70`; tested `benpeterson401185 05/09` AI BIOSes fail to boot. **PSP privileged CE (mergeconflicted, 04/09/2026):** APCB parser overflow → forged ABL → CCP R/W proven, privileged PSP memory not yet proven. **Kernel+simulator (benpeterson401185, 06/09/2026):** `bc250sim.tar.gz` + `0001-ungate + 0002-direct-load` + `amdgpu.ko.new` 30 MB for 7.1.5 + `vcn_arm_fire.py / vcn_engage.py`. Updated **02-bios-and-firmware.md** Research section, **Last verified: 2026-09-14**.

---

## September 3, 2026 — Memory configuration (zswap vs zram) moved to OS doc, credited

zswap/zram content relocated from 10-troubleshooting.md to a new optional "Memory Configuration (zswap vs zram)" section in 05-os-installation.md (it is an optional OS configuration choice, not a troubleshooting fix). Single source of truth per DOC_STANDARDS §1.

- doc 10 keeps a short cross-reference + key points; full commands now only in doc 05.
- doc 07 Hogwarts rows updated to point to the new section and reflect community evolution (zram → zswap preferred).
- New attribution recovered from exports: pops1cl "zswap is almost always better than zram" (23/06/2026); essdee4336 "performs better overall without Zram enabled" (23/06/2026); nydendard original zswap guide + lz4 benchmark on BC-250 (12–13/12/2025); nexgen3d adoption into SteamMachine (13/12/2025); xseol static-VRAM-avoids-zram-conflict (12/07/2025).

---

## September 3, 2026 — Attribution pass (follow-up): SteamOS/OS section (05) — 13 anonymous claims credited or flagged

Same sweep applied to the SteamOS installation/OS-comparison claims in 05: "long game plan" dbkretro (02/09/2026); SteamOS partitioning gotcha essdee4338 (25/08/2026) + _wesk (17/07/2026); SATA M.2 confusion andrewloomis (24/08/2026); "runs fairly well since 3.8" yrouel86 (24/08/2026); "pretty identical... better lows" dejan_994 (27/08/2026); Elden Ring SteamOS reports dejan_994 (30/07/2026) + matearz (19/07/2026); "nothing special SteamOS is doing" hojnikb (29/08/2026); Cyberpunk ~102 avg SteamOS toolkit concerned_c1t1zen (31/08/2026); "definitly CashyOs is better in terms of stability and features" rpf16rj (04/07/2026); "bunch of people moved from Bazzite to CachyOS" pops1cl (10/06/2026, date corrected from Jul 2026); session-select commands yrouel86 (25/07/2026) + daddy8437 (17/12/2025); evo9899 date corrected to 04/07/2026. Manjaro "just booted fine" → samuelwf4949 (28/06/2025, credited). Manjaro kernel recommendation → removed from docs (unverifiable, DOC_STANDARDS §3).

# Changelog — V2 Corrections from Community Discord Data

This file documents every correction or update discovered by cross-referencing V2 documentation against live community Discord exports (bc250-chat, bc250-resources, bc250-flex-chat, benchmarks, and new May 2026 exports). Each item cites the community member who contributed the information.

---

---

## September 3, 2026 — Attribution pass: 26 anonymous claims credited or flagged (07, 10)

Maintainer directive: no citation may go without credit. All "(Discord user)" placeholders and "(community)" markers recovered against exports (message headers `[date] username`); 07 "Limited Data" section sources located.

### Credited (recovered from exports)
- Cyberpunk CPU-bound: hecto_77113 (09/07/2026). Hogwarts ~60 @ 1080p Medium: nexgen3d (26/12/2025, benchmark thread). RDR2 2230/2150: i_guess_im_a_girl (20/11/2025). Elden Ring 45–50 (was 45–51, corrected to quote): mzk10 (06/11/2025). Borderlands 3 default ~60: selectivelygood_16010 (27/11/2025). Borderlands 3 Eden-6 ~62: whomstdv (26/11/2025). Borderlands 3 68→82 OC @2GHz: .warlocksyno (25/05/2026). Starfield section: vvaaron (08/12/2025, 06/01/2026). Genshin 60 locked/65–68C: daniifreitas (08/12/2025). Arc Raiders: maty99 (26/03/2026). Ghost of Tsushima: dryadalis5392 (13/12/2025) + sinh_28065 (12/02/2026, v1053.0718+ no crash). AC IV TAA native 45–50/60+: g_sh0ck. (15/07/2026). Forza H5 40→100: ungamead (21/02/2026); 1440p TAA 50–60: antmagl (16/05/2026). Helldivers 2 40–60: eurobirb (27/11/2025). Valheim 100% mitigations boost: imeden (05/12/2025). GTA V Enhanced Mesa 26 fix: soulnull (14/02/2026); 1440p FSR3 65C: fontanedo (29/05/2026). Oblivion Remaster 30–75 @3440x1440: gennro (28/03/2026). Marvel Rivals 190→100: jainator (10/05/2026). Horizon FW low GPU usage: _titotito (08/06/2026). Callisto 60–85: nexgen3d (04/12/2025). ZZZ memory shortage: pm_me_kitsunemimi (31/03/2026). Palia swapfile: dillydilly_91 (23/02/2026). Warframe 120@1440p: discombobulateddunce (04/06/2026). Diablo IV 1440 FSR: bobafettm (16/02/2026). RE9 settings credit restored to dbkretro + REFramework FG crash: .strykur (25/05/2026). FF7 512MB crash: lonewolf05849 (11/01/2026). GameScope artifacts: i.am.brantastic + safwyl (13/05/2026). Manjaro "just booted fine": samuelwf4949 (28/06/2025).

### Flagged (attribution pending — legacy, source not recorded)
- Cyberpunk "<60 even at lowest" (hecto_77113 quote covers dips to 50/40, but the "<60 at lowest settings" figure is from a separate claim — source not located). Tsushima "45–60 @ 1080p Low, 1.7–1.9 GHz GPU OC" (no export found).

### Removed from docs (unverifiable)
- Manjaro kernel recommendation (`linux618`/`linux619` via mhwd-kernel) — generic editorial recommendation with no recoverable source attribution; removed from doc 05 Manjaro section (DOC_STANDARDS §3).

### Rule
- DOC_STANDARDS.md §6 updated: anonymous attribution banned ("community report" markers now require a name); `(attribution pending)` introduced for legacy rows; merging catalog rows must preserve existing credits.

---

## September 3, 2026 — Editorial restructure (reader-experience pass): canonical kernel matrix, unlock decision table, dedup, catalog merges (00, 02, 04, 05, 07, 10, 11, README)

Full-guide editorial audit (tutorial/catalog/reader-experience review) plus first compliance pass against the new `DOC_STANDARDS.md` (project root, maintainer-local — not committed). **No new Discord claims were added**; every citation below already existed in the files. Content was moved or merged, never deleted.

### 1. Canonical kernel recommendation (05, 00, 10, README)
- 05 now opens with a **Kernel Support Matrix (canonical — as of 2026-09-03)** consolidating what was previously prose in the 05 header: CachyOS 7.1.x current, 7.2/7.3-rc1 upcoming (essdee4338 16/08/2026; _mastag 25–26/08/2026), 6.19.x recommended stable, 6.18 LTS fallback, 6.15.0–6.15.6 / 6.17.8–6.17.10 broken. All prior citations preserved.
- 00, 10 (black-screen table + Important Reminders) and README warning #4 now link to the matrix instead of restating divergent version lists (previously README said "7.1.x or 6.18 LTS" while 00/10 said "6.19.x recommended").

### 2. Bazzite warning deduplicated (05)
- The kernel-6.17.7 warning appeared 4x inside 05; now: one banner in the Bazzite section + the comparison-table row. The "Community consensus (July 2026)" bullet list was condensed to one paragraph — all quotes kept ("definitely better in terms of stability and features", "5 days no crashes" evo9899).

### 3. Doc 02 — CPU core unlock restructured
- New **decision table** at the top of the section (6 methods × persistence/risk/best-for), gabriwar SMU mailbox tool marked recommended; test-cores-first warning consolidated.
- **Field reports (Aug 2026)** (glide_2026, crazy_t0176, seb061492, dmoraza, fforduck, xseol, midlifediy/keroppl_wizard, j0shm1lls/vadym557, skcanss, buzzynoob, alexxxor_), the **Background** (duggasco/mrfrakes bootrom) and **jwagnervaz BIOS Rev Eng** blocks moved from the procedure into a new "Core Unlock — Field Reports & History" subsection under Research & Active Projects (same pattern as the VCN section). VCN unlock discussion (thelamer/yrouel86, Jul 30 2026) moved with them.

### 4. Catalog hygiene (07)
- 23 duplicate game rows removed: 17 from "Games Mentioned in Community (Limited Data)" and 6 from "Newly Tested Games (Late May 2026)" — all data first merged into the main per-game entries (Borderlands 3 OC uplift, Crimson Desert 38–40 CU note from pijuli./vfxmz, FH6 memory-warning notes from antmagl/jeffr7814/capt.cat_13, Marvel Rivals Season 8 mod from graytl, RE9 frame-gen crash caveat, AC IV TAA-native FPS, TLOU FSR clock cap, HL:Alyx Monado/kilrah notes, etc.).
- Superposition 40 CU leaderboard re-sorted by score (codyrainy/cralant ~5400 now correctly above pm_me_kitsunemimi 5320).
- Fixed 6 malformed table rows where confirmations sat in a phantom extra column (07:15 FSR row; Half-Life: Alyx, FF7 Remake, Horizon ZD, Warframe, Death Stranding in the single-player table).

### 5. Repo catalog regrouped (11)
- 91 repo rows → **89 unique** grouped into 12 category tables (Core Docs, BIOS/Firmware, Unlocks, SMU/ACPI Research, Governor/Monitoring, OS Toolkits, Power/Remote, Display/Audio/Peripherals, Graphics Fixes, AI Inference, Cases, Windows Experiments). Duplicates removed: `bc250-collective/amd_smu_reverse_engineering` (was rows 26+57, attributions merged) and `tmghd272/bc250-batocera-tools` (was rows 70+94).
- Fixed copy-paste artifact "— upstream for Debian builds" on the peterdk31 WS2812B row; 26 stray "| [confirmed: …]" phantom-column cells merged into their Notes cells (Primary Documentation, Timeline, Price History tables); Discord channel list flattened; "(98 commits, 85 stars -- need confirmation)" → "commit/star counts not re-verified — community report" (row + footer).

### 6. Confidence vocabulary applied (04, 10)
- All "(need confirmation …)" audit markers converted to the DOC_STANDARDS §6 vocabulary: 8 Printables links in 04 now covered by ONE table footnote ("community-cited; transport errors during Aug 2026 audit") instead of 8 inline markers; 10 markers in 10 rewritten (e.g. the Flash.nsh French-keyboard note now cites najibc/help-thread, which was already documented in 02); the stale "VRAM backplate wording may be inaccurate" caveat in 10 replaced by a cross-reference to the VRAM cooling section of 04.

### 7. Footers
- `Last verified: 2026-09-03` added to 00, 02, 04, 05, 07, 10, 11, README (DOC_STANDARDS §7).

### 8. Governance
- `DOC_STANDARDS.md` created at the project root (binding for all `Revised/` edits): canonical-source map, as-of dating, procedure/research separation, catalog rules, confidence vocabulary, emoji policy (✅/⚠️/❌ table columns only), pre-commit checklist. `AGENTS.md` updated to reference it.
- Follow-up: removed the maintainer-local `DOC_STANDARDS.md` references from reader text in 02, 05, 07 and 11 (public readers cannot access the file).

---

## September 3, 2026 — Aug 24 - Sep 3 export cycle: VCN exploit, BIOS v3, CachyOS 7.3, FSR4 RT, new repos (02, 04, 05, 06, 07, 08, 10, 11, 12, README)

Full-scan update against fresh exports (Aug 24 - Sep 3): bc250-chat (21k lines), VCN thread (380 lines), BIOS modding (1.1k lines), CachyOS kernel+Mesa (2.8k lines), FSR4/XeSS (965 lines), bc250-beast (48 lines), QuarkStar (135 lines), Superposition (132 lines), help-threads. All claims cited to export messages.

### 1. VCN research (02, 10, 11)
- Section moved from doc 10 (troubleshooting) to doc 02 (Research & Active Projects) — VCN is active research, not a troubleshooting issue.
- daveconde/bc250-vcn-enable repo: full VCN2 register map + PSP t28 decode — fw_type 13 = VCN0, fw_type 58 = VCN1. SMN 0x0900c004 = UVD cold reset register; PSP rejects fw_type-13 load with ITEM_NOT_FOUND, so cold reset never fires (rukkusireland, daveconde, 24/08/2026, VCN thread)
- VCN1 is a dead end — no 2nd IP discovery entry for HWID 12, type 58 likely leftover from another chipset (rukkusireland, 29-30/08/2026, VCN thread)
- CVE-2023-31316 exploit: PSP save/restore path allows protected-memory write before HMAC validation, but `saved_len` uninitialized = restore faults before activation. P5 BIOS accepted PSP reload files but clamp persists (mergeconflicted, 01-02/09/2026, VCN thread)

### 2. BIOS / unlock (02)
- Forbidden-Darkness V3 DXE BIOS released (23/08): RescueMei/BC250-DXEv3-BIOSMOD — ACPI patching, SMU Unlock, Core Unlock, manual core selection. Companion patch: RescueMei/BC250-DXEv3-SMU-Patch fixes 8-core count reporting [6]->[8] (RescueMei, 23/08/2026, BIOS modding thread)
- Doc 02 restructured: new "Research & Active Projects" section consolidating VCN hardware decode, GPU unlock research (3 phases), CPU unlock research (3 phases)

### 3. Benchmarks (07)
- FSR4 vs XeSS vs FSR2/3 RT comparison: native 56 FPS, FSR2/3 Quality 75 FPS, FSR4 73 FPS, XeSS Balanced 78 FPS. XeSS outperforms in RT but worse image quality. FG from 30→60 = 30 FPS latency (dmoraza, community, Aug 2026, FSR4/XeSS thread)
- UNIGINE Superposition 40CU: 5000+ score (.captainwasabi, Aug 2026, benchmarks). Previous 40CU unlock did not persist after update due to 8-core unlock issue.

### 4. OS / kernel (05)
- Linux 7.3 rc1 expected ~30 Aug. CachyOS 7.3 rc1 in ~1-2 weeks with async compute shaders + extended GPU freq patches (_mastag, 25-26/08/2026, CachyOS thread)
- Linux 7.4 outlook: amdgpu VRR + ALLM with HDMI 2.1 FRL (_mastag, 25/08/2026)
- Bazzite 44: Sunshine+Moonlight remote play shows black screen (workaround: v0.28.0-alpha.27) (bc250-chat, 02/09/2026)

### 5. Governor / power (06)
- 500 MHz idle crash warning: GPU dropping to 500 MHz at idle can hard-lock the system. Min freq >= 1000 MHz recommended; sweet spot ~4 GHz CPU (big_trov, 19/08/2026, bc250-chat)

### 6. Cooling (04)
- Pump-out warning: repaste with caution — over-tightened screws cause thermal paste ejection (sametklou, 23/08/2026, bc250-chat)
- Printables "BC250 All In One Frame" by Earstorm added to 3D accessories table (Earstorm, 02/09/2026, bc250-chat)

### 7. Display / audio (08)
- UGREEN 8K DP to HDMI 2.1 adapter confirmed working (kubevirt, 19/08/2026, bc250-chat)
- Sunshine+Moonlight black screen on SteamOS/Bazzite — known issue, workaround available (bc250-chat, 02/09/2026)

### 8. AI inference (12)
- QuarkStar: Qwen3.8-27b support (Ninnix) — 20+ t/s Unsloth Q8/IQ3_S, 100k context, disk KV (project-forums, Sep 2026)
- audio.cpp minimax3: music inference at Q8 via Vulkan, 14.5 GB VRAM peak for ~4 min songs (0xShug0, bc250-chat, Aug 2026)
- New llama.cpp forks: TechMakesArt/llama.cpp-bc250, LaurentZuijdwijk/llama.cpp (adaptive speculative decoding)

### 9. Resources (11)
- New repos: daveconde/bc250-vcn-enable, chelmooz/AMD-BC-250-at-his-Best (unified orchestrator), TechMakesArt/llama.cpp-bc250, Redemp/Interlaced-Linux-amdgpu-Driver, LaurentZuijdwijk/llama.cpp

---

## August 24, 2026 — Aug 14-24 export cycle: kernel landscape, VCN progress, FSR4 optimization, new repos (02, 03, 05, 06, 07, 08, 10, 11, README)

Full-scan update against fresh exports (Aug 14-24): bc250-chat (21.8k lines), VCN thread, help-thread cluster, benchmarks (15 threads), bc250-resources, project-forums. All claims cited to export messages.

### 1. Kernel / OS landscape (05, README)
- CachyOS standard kernel now **7.1.x-based** (7.1.8-1 in field reports); **kernel 7.2 expected within days** carrying the latest DP audio patch that "also fixes some display issues" (@essdee4338, 16/08/2026, bc250-chat). 6.18 LTS branch remains (6.18.42-1-cachyos-lts).
- Blank screens after kernel updates on both 7.x and 6.18 for some users; rollback advice via boot menu (@bencraft3204, @rocksalt_, 16/08/2026, bc250-chat)
- Bazzite deck 44 early reports fine (@ntimd8r, @dbkretro, 22/08/2026, help-thread)

### 2. VCN status (10, 11)
- bjaan mapped CH3 SMU handler table: unused message `0xA4` slot + dormant PMFW handler `0x1c1a0` → `0x309b4` platform/power transition; registering alone hangs boot (14/08/2026, VCN thread)
- Direct navi10_vcn.bin load bypasses PSP auth and reaches `vcn hw_init`, still hangs at decoder ring exercise (bjaan, 15/08/2026, VCN thread)
- rw_r_r_0644 published [bc250-smu-unlock](https://github.com/rw-r-r-0644/bc250-smu-unlock) (arbitrary SMU r/w + code exec, RPC from Python); thelamer shipped unlock + power-on helpers in lab-image v0.3.0 (18-19/08/2026, VCN thread)
- Status: "Firmware loading has been solved AFAIK... powering it seems to have been solved but there's another gate to solve" (@yrouel86, 24/08/2026, VCN thread)

### 3. Benchmarks (07)
- Cyberpunk: optimized FSR4 RADV ~82–85 FPS vs ~70–75 "Golden" build, high-FPS test scene (rescuemei, 14/08/2026, bc250-chat); repo dmorazasanchez/bc250-fsr4 already listed
- Hogwarts Legacy 4K 60 FPS playable (@cubehacker8107, 19/08/2026, bc250-chat — settings not shared)
- Expedition 33: 35 → 60 FPS with 40 CU (@josuee34, 14/08/2026, bc250-chat)
- RE series incl. Requiem: "60fps no probs" (@dbkretro, 18/08/2026, bc250-chat)
- Oblivion Remastered: 25–30 FPS forest no FG; cities/dungeons fine; FG helps but forest stutters remain (@zerosumpr, 23/08/2026, benchmarks)
- Crimson Desert: Ultra 4K FG ~60 solid open world (@dmoraza, 14/08/2026); v1.18.00 broke launch on Proton 11, works with proton-cachy/experimental (.crotch, 19/08/2026); VRAM split guidance 3–4 GB fixed (@cubehacker8107/@h00man._./@_mastag, 16/08/2026)
- Emulation: Eden TOTK ~35 FPS @ 4K Kakariko w/ NX Optimizer, 36 CU + 8 core (@mitchthepreacher, 18/08/2026); BotW Cemu ~50 FPS open-field combat with 8 cores stock (@loris_kujo, 18/08/2026); switch emu is CPU-bound (@jackjt8, 19/08/2026)
- NMS: missing specular highlights vs NVIDIA even with GTAO off (@cubehacker8107, 16/08/2026, bc250-chat)
- FurMark score 8000+ on 38 CU @ 2100 MHz / 920 mV (@shibly_91236, 17/08/2026, bc250-chat — score metric, not FPS)

### 4. BIOS / cores (02)
- Non-standard mask **0xB7** observed in the wild: script warning "high probability of defective cores"; `-f` override boots but glitches/crashes → factory masks likely map out defective cores (@nobulletsfound, @caredil_bg, @dizzey0709, 17/08/2026, help-thread). Custom per-core masks in progress, not available yet
- Bad-core workaround without reflash: `isolcpus=6,7` + boot script offlining core 3's threads (@h00man._., 16/08/2026, help-thread)
- Unified ACPI fix repo [e-tho/bc250-acpi-fix](https://github.com/e-tho/bc250-acpi-fix): C1/C2 idle states, 8 P-state steps 800 MHz–3.2 GHz, stubs undefined methods, replaces broken idle table; works 6c/8c every BIOS (@e_tho, 15/08/2026, bc250-resources). C1 does real work, no measurable saving from C2 (16/08/2026)
- ⚠️ Rejected claim: "official signed 20GB BIOS" — context check shows it refers to Chinese-modded RTX 3080 cards for AI (cancelled NVIDIA 3080 20GB variant), NOT the BC-250 (@rescuemei, 21/08/2026, bc250-chat)

### 5. Governor (06)
- v0.4.12 tagged release includes fix-freq ("add fix-freq option for 8 core reporting problem be9537f") — release notes referenced by jmexp, 16/08/2026, help-thread
- SMU read-concurrency crash theory: governor "hogs smu", races on GPU ops (@gabriwar, @higorevop, 17/08/2026, bc250-resources kernel+Mesa thread); higorevop: FilippoR's kernel patch makes governor read from kernel — 12h OCCT sessions "much more stable"
- _mastag's kernel patches fix telemetry at source → fix-freq/fix-metrics redundant bind mounts there; README rewritten to "test sched_policy yourself" after mixed results (+2–3% policy 2 Cyberpunk @felingreenleaf; policy 0 better FF7 Rebirth @dmoraza; no difference Doom TDA @hojnikb) (14/08/2026)
- Regression watch: AUR governor latest — Kernel metrics mode min freq 1000 MHz vs 300 MHz SMU mode (@fforduck, 14/08/2026)

### 6. Power (03)
- Magnet test confirms Thermaltake TR2 S 550 PCIe cable likely steel wire; ran "slightly hot" under benchmark (@shibly_91236, 17/08/2026, bc250-chat)
- PSU sag diagnosis case: VRM telemetry showed 11.6 V under ~200 W — OC limits blamed on silicon were PSU sag (@alexxxor_, 23/08/2026, project-forums VRM Telemetry)

### 7. Display/audio (08)
- DP audio spread-spectrum disable landed in 7.1 stable (@big_trov, 20/08/2026, project-forums); Dolby Digital 5.1 via HDMI/eARC on SteamOS via rpf16rj toolkit v1.3.0 option 13 — udev + WirePlumber AC-3 activation, tested SteamOS v3.18.25 (17/08/2026, bc250-resources)

### 8. Troubleshooting (10)
- New entry: Cyberpunk instant crash — gfxhub page fault TCP client (0x8) write faults, Mesa 26.x Nobara/kernel 7.1.8; suspected undervolted stock governor config (@alessio_m, @hashtagoctothorp, 17-18/08/2026, help-thread)
- New entry: smu_oc install/uninstall broken ("service not found"/"no module named bc250_detect") — wipe `~/.local/share/pipx` and reinstall (@jmexp, @aethelbarry, 16-17/08/2026, help-thread)

### 9. Resources (11, README)
- New repos: e-tho/bc250-acpi-fix, lonewolf0622/BC250-Native-Mesh-Shaders (V1 works for mesh-only games; V2 complete but unshipped pending task shader — posted by @lonewolf05849, 19/08/2026), rw-r-r-0644/bc250-smu-unlock, thelamer/bc250-lab-image v0.3.0, 1mathp/ESP32C3-ATX-Blynk (remote power-on via Blynk app, @math.p, 22/08/2026)
- Doc 04: JiuShark JF13K top-blow dual 120mm CPU cooler added to adapter table — Old Lamer video + Printables mount (@capt.cat_13, 22/08/2026, project-forums)
- Forbidden-Darkness UEFI script v0.5.0 release noted w/ stability prerequisite; rpf16rj toolkit v1.3.0 AC-3 feature
- MastaG/linux-cachyos-bc250 description corrected (telemetry fixed in-kernel; sched_policy mixed results)
- Price history row added: Aug 2026 $150-200 AliExpress ($166.54 US listing, AUD$211 AU ≈ $150; users seeing $188–196 with $166 flash listings) (@chu 14/08, @j0shm1lls 16/08, @alexxxor_ 16/08, @cubehacker8107 17/08, @dderps 17/08, bc250-chat)
- README What's New updated (VCN progress, FSR4 build, kernel 7.1.x, e-tho ACPI, mesh shaders, Dolby 5.1, v0.4.12); Important Warnings #4 kernel guidance updated

---

## August 15, 2026 — Doc 00 rework: merged Performance Unlocks section + copy fixes (00)

Design/writer pass on 00-from-zero-to-gaming.md — no factual changes beyond the unlock methods already cited in 02-bios-and-firmware.md.

### 1. Section 14 merged into "Performance Unlocks (Optional)"
- Renamed from "40 CU Unlock (Optional)" — now covers both unlocks under one roof, mirroring README's Performance Unlocks structure
- Added **8 CPU Core Unlock** subsection (previously absent from doc 00): 6-of-8 cores, pointer to full method comparison in 02, recommended method gabriwar/bc250-core-cu-unlock with quick-start commands (status/apply/test-cores.sh/install)
- Verification block extended: `nproc` = 8, `lscpu` = 8c/16t
- Required Adjustments now include: 8-core ACPI fix (CPUs 12-15 C-states, mendesrr/gabriwar `bc250-acpi-fix.sh install`), 8-core metrics fix (`fix-freq = true`, no kernel patch — filippor), re-tune overclocks note (load-line droop/thermals), and test-cores-before-BIOS-flash warning (yrouel86, Jul 2026)

### 2. Copy fixes (docs style: English only, no emojis)
- Removed ⚠ emojis (Bazzite table row, "Important:" callout)
- Translated leftover Portuguese comments: `# Mude:`/`# Para:` → `# Change:`/`# To:`; `# Temperaturas` → `# Temperatures`
- "80+ community-tested games" → "60+" to match README (07-game-benchmarks.md section count)
- "Next Steps" checklist updated: "Run CU + core health tests — if unlocking 40 CU or 8 cores"
- `*Last updated:* June 2026 → August 2026` (body cited July 2026 content)

---

## August 15, 2026 — README restructure & copy edits (README)

Design/writer pass on README.md — no factual content removed, price history documented with community citations.

### 1. README.md — hero + structure
- Hero board price corrected to current range: `$50-150` → `$100-175`; total build `~$150-250` → `~$150-275`
- Added **Board price history** with citations: Dec 2025 ~$62–125 (gadgetgeek., 29/11–19/12/2025) → Dec 2025 ~$175 (gennro, 28/12/2025) → Jan 2026 settled $150–200 (iambryan_x1, 24/01/2026; prediction $200–250 new/$150 used — vicomte.me, 10/01/2026) → Apr 2026 <$150 (essdee4336, 23/04/2026) → Aug 2026 ~$100–125 (strykur, 03/08/2026)
- Hero "Linux only" claim verified + tightened: no Windows GPU drivers exist; only experimental WIP projects (doc 11 links Keshas-dev, ZEROAESQUERDA, gottmoz) — sourced from Win 11 Drivers thread (project-forums, May-Jun 2026)
- Moved "Maintained by katzzero" from hero into "How This Guide Is Maintained" section
- Split the mixed hero sentence into separate logical blocks (hook / Linux-only / nav links)
- Fixed `## ⚠️ Important Warnings` → `## Important Warnings`; removed ⚠️/✅ emojis (docs style: no emojis)
- New "Is This Guide for You?" section (Yes, if / No, if)
- "Join the Community" reduced to Discord entry point + pointer to doc 11 (removed unverifiable "3,500+ members"; elektricM Docs + bc250-collective already covered in 11)
- Fixed typo `**6 CU, 24 CU stock**` → `**6 cores, 24 CU stock**`
- "Total build cost adds $0 for the unlock itself" → "The unlock itself costs nothing"
- VCN warning now links to troubleshooting `#vcn-still-not-working`
- "What's New" converted from run-on month paragraphs to bulleted lists
- Heading `00 --` → `00 —` (em-dash consistency)

---

## August 15, 2026 — VCN Research + 8-Core Process + Benchmark/Resource Updates (01/02/06/07/10/11/12/README)

Sourced from the new 09–15/08/2026 Discord export (bc250-chat, benchmarks, bc250-resources, project-forums).

### 1. 10-troubleshooting.md — VCN section rewritten
- Removed the false "blocked by Sony" attribution — holde (Aug 14 2026): firmware is signed **by AMD, not Sony**
- Documented the root cause (thelamer, Aug 14 2026): VCN 2.0.3 is present and **not harvested**; Cyan Skillfish has **no `dpm_set_vcn_enable` callback**, SMU returns success when it's missing, and `vcn_v2_0_start()` touches the physically power-gated block → hard lock
- Added the two-part working theory (Job 1: recover the power-on mechanism; Job 2: re-enable the 2.0.3 driver path)
- Added progress: paul_lionking got amdgpu to register VCN 2.0.3 + load Navi 2.0 firmware; extracted the BC-250 SMU/MP1 PMFW from the BIOS (Xtensa v88.6.0) and found raw command `0x2A` is NULL in the dispatcher; bjaan identified `PPSMC_MSG_PowerUpVcn 0x9` / `PowerDownVcn 0x8` as unimplemented on 11.8
- Added rw_r_r_0644's SMU arbitrary-code-execution breakthrough (Aug 15 2026): "We have fully arb code execution on the SMU at runtime via a bug in one of the message handlers" — Cyan Skillfish only (PS5/coreboot have the bound check); can set arbitrary clocks/voltages and write core masks — a possible VCN power-up path

### 2. 01-hardware-specs.md + README.md — VCN status corrected
- Updated all three VCN mentions: VCN 2.0.3 present in IP discovery, NOT fused off, physically power-gated; research link to 10-troubleshooting; removed "blocked by Sony" from README

### 3. 02-bios-and-firmware.md — new "8 Cores ≠ 6 Cores: The Full Process" section
- Documented the community consensus process (Aug 2026): 1) test cores first with rw-r-r-0644's script before flashing the BIOS mod ("TEST YOUR CORES WITH @rw-r-r-0644'S SCRIPT BEFORE FLASHING THE BIOS TO ENABLE THEM" — rescuemei, Aug 13 2026); 2) apply the ACPI fix and accept a small FPS cost (dbkretro: RE4 solid 60 → 52–55 FPS, Aug 10 2026; "a few of us have found it can hit the frame rate", Aug 13 2026); 3) re-tune the CPU OC (seb061492: 6-core-stable 4 GHz crashes at 8 cores even at 3.5 GHz; typical 8-core configs 3.5–3.85 GHz vs 4.0–4.1 GHz at 6); 4) expect +10–12°C and higher power draw (felingreenleaf, Aug 12 2026); 5) re-enable GPU metrics via `fix-freq`; 6) defective-core contingency (fforduck partial masks)
- Added credits: rescuemei (test-before-flash), felingreenleaf, seb061492, mitchthepreacher, sho.ta

### 4. 06-gpu-governor.md — governor updates
- Added the GFX DPM feature-mask hypothesis (yrouel86, Aug 13 2026) as an open question
- Added filippor's power-profile measurements (Aug 10 2026): profile 1/2/3 wall power at 500 MHz GPU = 57/64/80 W; Furmark 2100 MHz = 210/280/350 W with 45/85/148 FPS; shutdown limits

### 5. 07-game-benchmarks.md — benchmarks
- Superposition leaderboard (40 CU): added **pm_me_kitsunemimi 5320** (36 CU, 8 cores, 2250 MHz GPU / 4 GHz CPU, Bazzite, ~76°C max, Aug 12 2026) and **mitchthepreacher 5150** (Redux case, CachyOS update, "Temps are 75 but its a jet engine", Aug 13 2026); record confirmed "5800 or so" (big_trov, Aug 12 2026)
- Added the **38 CU = 36 CU** finding: SE0/SE1 must be symmetric, so only 24/28/32/36/40 matter (fforduck, hashtagoctothorp, Aug 12 2026)
- RDR2: added sho.ta's 8-core 38CU benchmark (Aug 13 2026, 0.5/15.5 memory split, 38CU @ 1900 MHz 900 mV, 8 cores @ 3.85 GHz)
- New game sections: **Space Marine 2** ("almost double the perf... with 8 cores unlocked" — smcelrea, Aug 10 2026) and **Pragmata** (lovelifetrustfaith, Aug 10 2026)

### 6. 11-community-and-resources.md — resources
- Added repos: [dmorazasanchez/bc250-fsr4](https://github.com/dmorazasanchez/bc250-fsr4) (FSR 4 on GFX1013 via i24 fallback, 64k→37k instructions, "huge performance improvement" in CP2077, Aug 14 2026), [MastaG/linux-cachyos-bc250](https://github.com/MastaG/linux-cachyos-bc250) (kernel-7.1 + Mesa repo, requires `amdgpu.sched_policy=2`), [rpf16rj/steamos-led-wled](https://github.com/rpf16rj/steamos-led-wled) (LED bar from Game Mode)
- Timeline: added Aug 2026 milestones (BIOS mod dominance, VCN power-path diagnosis, SMU arb code execution, FSR4)

---

## August 13, 2026 — Direct Core-Test Instructions Added (02/10)

### 1. 02-bios-and-firmware.md
- Added **Quick start (unlock + verify)** block to Option 4 (bc250-core-cu-unlock): `status`/`apply`/`reboot`/`test-cores.sh`/`test-cores.sh 60`/`install` commands with prerequisites (stress-ng, 8 cores visible) and interpretation criteria (failed > 0 = bad core, far below median = marginal, ±1% spread = normal binning) — sourced from the repo README and `test-cores.sh` header

### 2. 10-troubleshooting.md
- Expanded the "test cores before flashing" step (bad-core section) with the direct commands: clone → `apply` + reboot → `./test-cores.sh`, plus pass/fail criteria tied to the vadym557 bad-core case

---

## August 13, 2026 — ROCm Verification + Benchmark Table Audit (07/11/12)

### 1. 12-ai-inference.md
- **"n3oney" corrected to "neoney"** (3 occurrences): verified against exports — the actual Discord username is `neoney` (part 320, 03/04/2026); "n3oney" never existed. Also in changelog ROCm status row
- **ROCm status claim verified**: "the kernel patch from neoney IS needed" confirmed — gabriwar, 04/08/2026 (after-2026-08-03.txt line 6946); added root-cause detail: `hipFree` requests a TLB invalidation the board never performs; `bc250_flush_by_runlist=1` patch (rebuild runlist on unmap) fixed it — 13/18 dirty runs → 0/18 (p = 3.7e-06)

### 2. 11-community-and-resources.md
- Added [GabriWar/bc250-rocm-working](https://github.com/GabriWar/bc250-rocm-working) — Stable Diffusion via ROCm/HIP, kernel patches, rocBLAS gfx1013 kernels, runlist TLB flush fix (Aug 2026)

### 1. 12-ai-inference.md
- **"n3oney" corrected to "neoney"** (3 occurrences): verified against exports — the actual Discord username is `neoney` (part 320, 03/04/2026); "n3oney" never existed. Also in changelog ROCm status row
- **ROCm status claim verified**: "the kernel patch from neoney IS needed" confirmed — gabriwar, 04/08/2026 (after-2026-08-03.txt line 6946); added root-cause detail: `hipFree` requests a TLB invalidation the board never performs; `bc250_flush_by_runlist=1` patch (rebuild runlist on unmap) fixed it — 13/18 dirty runs → 0/18 (p = 3.7e-06)

### 2. 11-community-and-resources.md
- Added [GabriWar/bc250-rocm-working](https://github.com/GabriWar/bc250-rocm-working) — Stable Diffusion via ROCm/HIP, kernel patches, rocBLAS gfx1013 kernels, runlist TLB flush fix (Aug 2026)

### 3. 07-game-benchmarks.md
- **Half-Life: Alyx row corrected**: fabricated "~80 FPS (CachyOS)" removed; replaced with verified evidence — ithinkibrokeit_: "Alyx and Fallout 4 both run well but not at max settings" via VR/Monado (04/04/2026, part 320) + kilrah tested at ~120W TDP cap (10/04/2026, part 327)
- **Star Wars Battlefront II added** to Limited Data table: 80-85 → 120-130 FPS after SMU governor + kernel patch (juancarlos24691, 11/08/2025, bc250-resources)
- Cross-checked all 54 benchmark JSON entries against the doc: only Deadlock (weak evidence — no performance report, no benchmark channel) and Battlefront (now added) were missing; MK1 verified directly (felingreenleaf, 06/08/2026)

---

## August 11, 2026 — Cooling Guide Deep Audit (04/10)

### 1. 04-cooling-guide.md
- **J4003 section rewritten**: replaced unsupported "4 additional fan control circuits" with verified data from [mothenjoyer69/bc250-documentation](hardware.md#j4003) — up to 5 fans (F1P/F1T-F5P/F5T), NCT6686D supports main fan + any connected via J4003, CoolerControl + nct6687d for individual curves (essdee4336, 26/05/2026); +12V missing on header (danielemorr, 06/02/2026); BIOS-to-Linux fan numbering mapping
- **Orientation section**: removed fabricated juliuuscaesar 10°C and big_trov 1-2°C claims; replaced with nexgen3d: "If you can sit it on its side while it's on the bench, it cools better like that" (23/12/2025)
- **CPU cooler table**: removed fabricated pepituwu (never discussed coolers) and odinforrest Bykski claim; MSI AIO corrected to nexgen3d MSI MAG CoreLiquid A15 + LGA 1851 adapter (Jan 2026); Bykski corrected to manya4090 "Surprised bykski doesn't have a block for this thing" (Dec 2025); removed "$45 AIO version" for Peerless Assassin
- **Liquid cooling section**: removed fabricated sousapro attribution; Aqua Elite V2/V4 (gennro, 11/04/2026), V6 (telefragger, 25/05/2026); mounting corrected to clip-style + printed adapters with LGA mount note (skcanss, 12/06/2026); power draw claims corrected (filippor up to 370W, astrocast peak on FurMark, skcanss 340W wall); OC targets corrected (jpvgaster 4GHz+2300MHz, gennro 3.85/2.4, 1_gec 4100MHz@1287mV)
- **Router quote corrected** (Method 3): snodrat's actual quotes "routers do like to chew you up and spit you out" (07/12/2025) and "routers love to grab your workpiece" (04/08/2026)
- **Aluminum HVAC tape**: resolved need-confirmation with widdlemama P12 test, 75→62°C in Clair Obscur (flex-chat, 09/06/2026)
- **Backplate pads (jayawesome)**: removed fabricated "0.5/1.0/1.5/2.0mm pads on hand, stackable"; corrected to Arctic TP-3 replacement + heatsink pad markers (17/03/2026)
- **Budget fans**: corrected "Xbox One fan" to Xbox 360 delta fan (frostfire83, 25/11/2025); TL-C12C static pressure caveat (astrocast, 18/11/2025)
- **Scissor peeling**: added kilrah metal-dust caution quote (04/08/2026)

### 2. 10-troubleshooting.md
- **Power On For 1 Second section rewritten**: removed fabricated "Corsair SF750 resolved it immediately" (the thread shows the SF750 ALSO failed) and fabricated fuzzy_dux/big_trov 600W claim; corrected to gredzikk's actual help-thread sequence (Metalfish 500W → third known-good PSU fixed it); added real Metalfish 600W BD650M protection-circuit reports (dmsgod., pay2win5858, nexgen3d, Nov-Dec 2025); added ntimd8r plastic-washer thermal-shutdown alternative cause (17/04/2026)

---

## August 11, 2026 — New Core Unlock & BIOS Findings Integrated (02/06/10/11)

### 1. 02-bios-and-firmware.md
- Added **RescueMei/BC250-DXEv2-BIOSMOD** (MeiMeiDXE V2.1, Aug 7 2026): 8-core toggle + ACPI options in BIOS menu, themed boot images, auto cold boot via RTC (standby power required); rescuemei builds/flashes BIOS roms on a BC-250
- Added ForbiddenDarkness 8-core BIOS row (via UEFI v2.2 menu script) to the recommended-BIOS table; recommended by rescuemei ("they do nicer releases")
- Added **Option 5: movacx/bc250-control-center** and **Option 6: rpf16rj/bc250-steamos-real-toolkit** (8-core + 40 CU surviving cold boot and SteamOS updates, no BIOS flash — luciud)
- New field reports: EFI-vs-BIOS no consensus (midlifediy, keroppl_wizard "I'll flash when the final megabios is released"); bad cores j0shm1lls ("cores dont b workin gud") + vadym557 (boot stuck at Steam logo, "cores are cooked"); unlock survives OS reinstall, only BIOS reflash clears it (skcanss); power draw rises with core unlock (buzzynoob); stock P3.00 BIOS hash mismatch (alexxxor_); SMU mailbox bypasses signing (thelamer)
- Credits extended for all new contributors

### 2. 06-gpu-governor.md
- fix-freq confirmed by dizzey0709 (Aug 9 2026) — updated governor restores GPU freq reporting "without kernel changes"
- Added SMU table-3 note (keroppl_wizard, Aug 4-6 2026): reading table 3 is unstable (graphics reset events), mailboxes blocked — userspace fix-freq/metrics or higorprado mapping is the practical path

### 3. 10-troubleshooting.md
- New section: 8-Core Unlock Boot Failure — stuck at boot logo / Bazzite kernel panic caused by defective unlocked cores (vadym557); test cores before flashing permanent BIOS; related GPU errors after unlock commands with Wayland glitches (h00man._., isolation advice from filippor); service-install OC-test hang (krystlih)

### 4. 11-community-and-resources.md
- Added repos: RescueMei/BC250-DXEv2-BIOSMOD, movacx/bc250-control-center, rw-r-r-0644/bc250-core-unlock
- Updated entries: ForbiddenDarkness UEFI script (8-core BIOS support), rpf16rj SteamOS toolkit (persistent 8-core unlock)

---

## August 11, 2026 — Fabricated Claims Removed from 04/10/12, Real Claims Verified

### 1. 04-cooling-guide.md — Scissor Peeling (Method 4) rewritten
- Removed fabricated "Kai scissors" tool name, made-up citations (chu, mahmudnaqi, _mastag, sofauxboho, hashtagoctothorp), and invented quotes ("breeze", "game changer", "Doesn't even require a 3D printer")
- Replaced with verified quotes: snodrat "I think the scissors method is still the cleanest way to go" (Aug 4 2026); .strykur saw scissors doing it fast/clean; chriszf "easy to just cut the fins off with tiny scissors" (Nov 18 2025); selectivelygood_16010 "good scissors to just cut the damn fins open" (Nov 25 2025); omgyeti "used scissors and a leverage point to cut fins... tedious but it worked well" (Jun 11 2026)
- Note: sofauxboho is a real user (May/Jul files, discussed a scooper tool) but never posted about scissors — removed from citation

### 2. 10-troubleshooting.md
- Removed fabricated "tomioka" user and "wait 1–2 hours" cooldown advice — user does not exist in any export
- Corrected SteamOS 3.9 section: removed fabricated ISO filename `steamdeck-20251218.1000-3.9.0.img` and "two USB sticks" claim. Real details kept: uba2615 bootloop reproduction (Aug 3-4 2026), fresh install + MAIN channel trigger, UGreen 8K DP adapter, j0shm1lls "don't get 3.9 yet... 3.8.24 works great though" (Aug 8 2026)

### 3. 12-ai-inference.md — ROCm/HIP section corrections
- Removed fabricated "~17 seconds per image confirmed independently (~6782)" — 6782 is a line number in the export; the number was gabriwar's own report (Aug 2026). Replaced with verified repo data: 14.1/14.2/14.5s warm with VAE on GPU
- Fixed "allenight" → "geenight" (real user, Jan 30 2026; the file already used geenight correctly at line 176)
- Removed unverified "PR/issue acceptance"; updated warmup caveat to reflect runlist TLB fix (warmup no longer required per repo README)
- Verified kept claims: 1.50 it/s (24 steps in 16.0s), 35.3s CPU-VAE pipeline, 17.9s without decode, 8-core +15-20%, 40 CU marginal (all gabriwar, Aug 2026); scallion_9883 HIP kernel (May 2026)

---

## August 11, 2026 — Game Benchmarks Audit: Fabricated Claims Removed, JSON Artifacts Regenerated, Community Mentions Added

### 1. Fabricated claims removed from 07-game-benchmarks.md
- **Mortal Kombat 1:** removed invented `ttm.pages_limit=3959290 ttm.page_pool_size=3959290` kernel-params claim (copied from the Spider-Man 2 section; felingreenleaf never posted it). Kept verified claim: GPU refuses to fully boost (felingreenleaf, Aug 6 2026)
- **Resident Evil Village (RE8):** removed fabricated "Solid 60 FPS (dbkretro, Aug 9 2026)" row — no evidence of RE8 in exports
- **Resident Evil 9:** removed fabricated "tested via EA/launcher access" — verified claim kept: "Solid 60fps on RE4 and RE9" (dbkretro, Aug 9 2026)
- **Resident Evil 4 (2023 Remake):** removed fabricated "FSR Quality, Hair Strands ON" and "crashes fixed via Mesa updates + higher GPU voltage" — Hair Strands reference was from RE Requiem (d0rkch0c0late), not RE4
- **Hellblade II:** reworded "requires gfx1013 compute queue patch to run at all" → "60fps on FSR4 Quality requires the gfx1013 compute queue patch"
- **Restored real note (May 2026):** RE4 Remake crashes even with stable stress tests (nataliezaki, May 21 2026)

### 2. JSON artifacts regenerated with real data
- Root cause of empty artifacts: scripts relied on `rg` (not installed) and `grep -h` (suppressed filenames) — failed silently
- `benchmark_game_search_results.json`, `benchmark_game_mentions.json`, `benchmark_game_mentions_enhanced.json` regenerated with pure-Python scan (no `rg` dependency): 54 games with verified counts, perf-context hits, samples, and file lists

### 3. New section: Games Mentioned in Community (Limited Data)
- Added to 07-game-benchmarks.md: Genshin Impact, Warframe, Borderlands 3, Starfield, GTA V Enhanced, Tomb Raider (2013), Lies of P, RoboCop: Rogue City, Overwatch, Rocket League, Forza Horizon 4, Diablo IV, Resident Evil 9, Resident Evil 7, Mortal Kombat 1, AC4 Black Flag Resynced, Hellblade II, FF7 Remake, The Last of Us Part I, Horizon Forbidden West, Ghost of Tsushima, Stardew Valley, Hollow Knight

---

## August 10, 2026 — CPU Core Unlock Matures: Linux SMU Tool, Metrics Fix, ACPI, Field Reports

### 1. CPU Core Unlock (02-bios-and-firmware.md)
- **New Option 4: SMU Mailbox 0x98 Tool (GabriWar/bc250-core-cu-unlock, Aug 2026)** — Linux tool for 8 cores + 40 CU without BIOS flash. Mechanism: core-enable bitmask register `SMN 0x0115A870` (0x77 = 6 cores, 0xFF = 8 cores) via SMU mailbox message `0x98`, reached through PCI config index/data pair `0xB8`/`0xBC` on `00:00.0`
- **Warm vs cold boot:** warm reboot preserves the unlock, cold boot reverts to 0x77 (guaranteed escape hatch); systemd unit handles cold-boot re-apply
- **test-cores.sh:** stress-ng --verify per core (~3 min) — author's cores 3 & 7 healthy, 7-zip +26.9% (53,610 → 68,039 MIPS)
- **OC re-tuning warning:** two extra cores change load-line droop, thermals (82.4°C Tctl at stock, 16 threads) and CPU/GPU shared power budget
- **8-core GPU metrics fix options:** keroppl_wizard kernel patch (Jul 30), new `fix-freq` governor option (filippor commit `be9537f`, Aug 2026, userspace bind-mount fix, no kernel patch), higorprado SMU metrics layout mapping (8-core per-core arrays displace `GfxclkFrequency` in the 116-byte metrics table)
- **8-core ACPI fix (mendesrr/bc250-acpi-fix-updated-8c):** 6-core SSDTs stop at `C00B` (12 threads); CPUs 12–15 get no C-states at 16 threads. Updated tables extend to `C00F`. Bundled in gabriwar `bc250-acpi-fix.sh`
- **Bundled 8-core BIOS:** gabriwar ships P5.00_clv base with unlock driver + custom boot logo (ready to flash)
- **Credits updated** with gabriwar, filippor, punsh, higorprado, mendesrr

### 2. GPU Governor (06-gpu-governor.md)
- **New "8-Core GPU Clock Reporting Fix" section** — `fix-freq = true` in governor config; AUR build note when Arch repo version lags (hexxeh, Aug 2026); confirmed working by hexxeh, lordantares

### 3. Async Compute Queue Fix (06-gpu-governor.md)
- **New "Async Compute Queue Fix (GFX1013)" section (DryhoppedIPA/bc250-gfx1013-fix)** — kernel (3) + Mesa/RADV (3) patches enable ACE async compute; Cyberpunk 2077 1440p Medium: 6-core 46.4→58.0 fps (+25%), 8-core 47.8→57.7 fps (+20.8%); Vulkan CTS zero regressions. Mesh/task shader patches disabled (can hang GPU). Included in bc250-toolkit v1.1.0 (rpf16rj, menu 11)

### 4. VRM Telemetry via I2C (03-power-supply-guide.md)
- **New "VRM Telemetry via I2C (PMBus) + Web Dashboard" section (punsh1734 / onlinermm/BC250-Telemetry)** — 2-wire mod bridging I2C_HEADER1 ↔ TPMS1 (SCL→pin 4, SDA→pin 6); ISL69247 PMBus chip at address 0x60; daemon + web dashboard on :8090 (classic + animated v2)
- **elektricM pinout doc correction:** SDA/SCL were swapped/mislabeled in the old doc — fixed mapping documented in hardware.md (punsh1734)
- **1900 MHz found to be GPU sweet spot** for temp/power balance (punsh1734)

### 5. Community Resources (11-community-and-resources.md)
- Added 5 new repos: GabriWar/bc250-core-cu-unlock, higorprado/bc250-8core-telemetry-report, mendesrr/bc250-acpi-fix-updated-8c, onlinermm/BC250-Telemetry, DryhoppedIPA/bc250-gfx1013-fix

---

### 1. New Section in 03-power-supply-guide.md
- Expanded "ATX Power Control Community Projects" into comprehensive "Controller Wake & BLE Power Control" section
- Documented 7 projects across 4 categories: plug-and-play adapter, ESP32 controller wake, Pi Pico controller wake, and other

### 2. ESP32 Controller Wake Projects
- **wisserbasser/PetteriLah Remote PSU Controller** — ESP32 + Bluepad32, PS5 DualSense BLE wake, LOP PSU (142 Discord messages, most active)
- **dexikdex/ESP32-BC250-LOP_PSU-PowerON-Xbox** — ESP32_Relay X2, Xbox BLE wake, sniper pairing, zombie-wake protection (LOP PSU)
- **Thunkar/bc250-esp32-switch** — ESP32-C3, BLE controller wake, WiFi config portal, boot watchdog (ATX PSU)

### 3. Pi Pico Controller Wake Projects
- **huzhekun/bt-dongle-with-pc-wake** — Pi Pico 2W as BT dongle with controller wake (Linux, early stage)
- **awalol/DS5Dongle** — Pico2W DualSense bridge, HD haptics, headset audio
- **djanice1980/DS5_Bridge** — Linux/CachyOS port of DS5 Bridge, PipeWire audio, audio-driven haptics

### 4. Updated 11-community-and-resources.md
- Added huzhekun/bt-dongle-with-pc-wake to project table
- Updated descriptions for mosfetparty, PetteriLah, Thunkar, awalol, djanice1980, dexikdex entries

---

## August 4, 2026 — Discord Export Audit: CPU Unlock Deep Dive, Custom BIOS, VCN Research

### 1. CPU Core Unlock — New Technical Findings (02-bios-and-firmware.md)
- **OS-independent mechanism explained (porocyon, Jul 30):** Script sends mailbox message to SMN/PSP through PCIe — works on any OS, not just Linux
- **Alternate bitmasks (0xcats, Jul 30):** Write primitive is not limited to 0xFF. Tested 0x7F (enables core 3, disables 7) and 0xF7 (enables 7, disables 3). 7-of-8 core unlocks possible on boards with one defective core
- **Non-0x77 core masks (fforduck, Jul 30):** Board with 0x7B mask tested — modified Python script works, all 8 cores active
- **Silicon lottery data (0xcats, Jul 30):** 5 boards tested, 1 fails POST with all 8 cores (~80% success rate in small sample)
- **8-core metrics patch (keroppl_wizard, Jul 30):** bc250-cyan-skillfish-8core-metrics.patch fixes GPU clock reporting after CPU unlock
- **Game mode shortcut (dbkretro, Aug 1):** Unlock script added as non-Steam game in game mode for one-tap unlock + reboot

### 2. Patched BIOS Updates (02-bios-and-firmware.md)
- **RescueMei patched BIOS** now includes unlock option in CPU configuration section and official SteamOS boot logo (yrouel86, Aug 1)
- **RescueMei** bought second BC-250 as open benchtest for BIOS development (Jul 31)

### 3. VCN Unlock Research (02-bios-and-firmware.md)
- **thelamer (Jul 30):** Proposed using same register exploit for VCN hardware decode — `VCN feature version: 0, firmware version: 0x00000000` suggests hardware present but disabled
- **yrouel86 (Jul 30):** Would need firmware blob, most likely signed — not as simple as CPU core unlock

### 4. New Game Benchmarks (07-game-benchmarks.md)
- **dbkretro (Jul 30):** 8-core 40CU Cyberpunk — ~60 FPS at 1080p (up from ~52 with 6 core)
- **qwert9811 (Jul 30):** 8-core Cyberpunk Dogtown — early 50s FPS (up from early 40s, ~10 FPS gain)
- **dbkretro (Jul 30):** 8-core 40CU RDR2 — near 60 FPS at 1080p decent settings, main dip during snow

### 5. README Updates
- What's New: Added August 2026 entry (patched BIOS CPU config option, 8-core metrics patch, VCN research, game mode shortcut)
- Stock Performance Baseline: Updated 40 CU + 8 cores row with real benchmark data

---

## July 31, 2026 — Discord Export Audit: CPU Core Unlock, New Repos, New Benchmarks

### 1. CPU Core Unlock Now Functional (MAJOR)
- **RescueMei/BC250-DXE-SMU-Core-Unlock** — patched BIOS (DXE/SMU) unlocks all 8 cores permanently (Jul 2026). Requires verification first — if cores don't work, external programmer needed to recover (yrouel86).
- **Hexxeh/bc250-efi-core-unlock** — EFI boot shim unlocks cores without BIOS modification (semi-permanent, Jul 2026).
- **qwert9811 auto-activation script** — checks 8 cores on cold boot, runs unlock, reboots (with loop protection).
- Documented in 02-bios-and-firmware.md (replaces "no functional unlock yet" status).

### 2. CPU Core Unlock Benchmarks (Cyberpunk 2077)
- _kierownik (30/07/2026): 40 CU, 1900MHz GPU @ 880mV, 3900MHz CPU @ 1150mV, FHD
- 8 cores give **+5-14% FPS** across all settings (Low: 80→89, Ultra FSR2: 63→70)
- ~8-10W higher power draw
- Pragmata runs "a lot smoother with 8 cpu cores" (paul_lionking, Jul 2026)
- Added full table to 07-game-benchmarks.md

### 3. New Repos Added to 11-community-and-resources.md (11 new)
- RescueMei/BC250-DXE-SMU-Core-Unlock, Hexxeh/bc250-efi-core-unlock, F5GO/bc250-cu-live-manager-SteamOS, SamSkjord/ubazzite600 (TP-Link UB600 BT fix), Thunkar/bc250-esp32-switch, ProjectSomnacin/somnacin-hardware, awalol/DS5Dongle, djanice1980/DS5_Bridge, bangstk/amd-bc250-docs, JustVugg/colibri (GLM-5.2 744B on 25GB), Umio-Yasuno/amdgpu_top

### 4. Other Updates
- **09-wifi-and-peripherals.md:** TP-Link UB600 (RTL8761BU) BT fix for Bazzite/atomic Fedora (SamSkjord/ubazzite600)
- **12-ai-inference.md:** Added colibri (disk-streamed MoE, GLM-5.2 744B on 25GB RAM)
- Export coverage: 2026-07-10 → 2026-07-31 (21 days), cursor updated to 2026-07-31

---

## June 14, 2026 — RAG Batch Verification: 63 Claims Confirmed with Citations

### 1. RAG-Verified 104 `(need confirmation)` Claims
- Queried all 104 remaining markers via ChromaDB RAG (131K chunks) against Discord exports
- **63 confirmed** with source citations + **41 kept** (no specific Discord evidence found)
- Citations added as `[confirmed: @DiscordUser, YYYY-MM-DD]` in-line

### 2. Citations Added (63 total)
- **01-hardware-specs.md:** GDDR6 backplate temp sensor — @tominkz2137
- **02-bios-and-firmware.md:** P5.00_clv variants — @etho2520; Internal Flash method
- **04-cooling-guide.md:** PTM7950 pad — @deathstalkerjr; Kryonaut paste — @nexgen3d
- **07-game-benchmarks.md:** 30 claims cited — including FSR Quality @1_gec, ~16.5GB RAM @hojnikb, 6GB VRAM @big_trov, CachyOS/VRAM @fforduck, Expedition 33 @fforduck, Ratchet & Clank RPCS3 @whomstdv, CPU bottleneck @corbanitevevo, CachyOS vs Bazzite @.captainwasabi
- **08-display-and-audio.md:** UANTIN DP-HDMI @biohazardv2.0; DisplayLink @toastboy6035; Dell ACP075EU @toastboy6035
- **09-wifi-and-peripherals.md:** Sabrent USB Audio @essdee4336
- **11-community-and-resources.md:** 17 claims cited — elektricM docs @bishopahre, vietsman scripts @vietsman, BC-250.info, TuxThePenguin0 bios @dznuts, VRR Bazzite @fforduck, ToastyBros @selectivelygood_16010, NexGen3D @nexgen3d, timeline entries via @david_manigo/@filippor/@mothenjoyer69/@dantistnfs, Budget Builds @cliff_86
- **README.md:** PTM7950 ASIN @selectivelygood_16010; TP-Link WiFi @walkjivefly

### 3. Claims Still Unconfirmed (41 remaining)
- **07-game-benchmarks.md:** 22 performance numbers with topic-only matches
- **11-community-and-resources.md:** 15 — repo descriptions, price timeline, YT coverage
- **04-cooling-guide.md:** 16 — "not in elektricM" items + 8 Printables URL transport errors
- **10-troubleshooting.md:** 12 — items explicitly not found in any source doc
- Other: 01-hardware-specs "Ariel" codename, 08-display two ASIN/DP claims

---

## June 14, 2026 — Discord Export Audit: Benchmark, GPU Stuck Fix, Artifact Hunting, Live-Manager Update

### 1. Old Lamer Benchmark Added (Black Myth: Wukong)
- 40CU BC-250 vs RX6700 and RX7600 — 61 FPS avg at 1080p Low, edges RX 6700
- Added to 07-game-benchmarks.md (new Black Myth: Wukong section)

### 2. GPU Stuck at 1850 MHz Fix Documented
- Cause: max frequency in governor config set to 1850 instead of 2000 MHz
- Fix: edit config.toml + restart governor service (boilerkim, help-thread)
- Added to 10-troubleshooting.md

### 3. Artifact Hunting — Binary Search for Bad CUs
- Technique from pops1cl: use live-manager to disable CUs in groups, binary search to isolate defective CUs
- Requires game (not synthetic benchmark) for accurate testing
- Added to 10-troubleshooting.md

### 4. Live-Manager WGP Disabling Support
- vinnijs.dev confirmed newest live-manager update allows disabling stock WGPs
- Updated 06-gpu-governor.md reference

### 5. New Board no Signal — PSU Mod Warning
- Green LED always on when off + PSU PLD5 mod (iamdarkyoshi) can prevent POST
- Added to Board Won't Boot section in 10-troubleshooting.md

---

## June 14, 2026 — Wiki Sync, AI Protocol Update, Missing Repos Added

### 1. Wiki Synced with Revised
- Copied updated CONTRIBUTING.md to wiki/ (removed obsolete Windows driver rule)
- Added 13-case-mods to Home.md Table of Contents
- Committed to wiki repo

### 2. AI_PROTOCOL.md Public Version Updated
- Added missing sections: README Sync Rule, Pre-Commit Review Rule, Post-Edit Quality Checklist, Track Record Rule
- Renumbered existing sections (6-7 → 10-11)
- Updated last modified date

### 3. Missing Repos Added to Community Page
- Added 5 undocumented repos to 11-community-and-resources.md: bc-250-sleeve-adapter, BC-250-Custom-Case, BC250--ARCH, bc250-arch, Magnap/cyan-skillfish-governor

---

## May 26, 2026 — Live CU Manager, Benchmarks, Tools

### 1. bc250-cu-live-manager — 40 CU Without Kernel Patch

**New finding:** vinnijs.dev released [bc250-cu-live-manager](https://github.com/WinnieLV/bc250-cu-live-manager) — interactive TUI to toggle CUs on the fly via UMR. No kernel patch needed. Works on stock kernel across all distributions. Auto-detects dri path (fixes Bazzite where index=1). Systemd persistence.

**Updated:** 02-bios-and-firmware.md, 05-os-installation.md, 06-gpu-governor.md, 11-community-and-resources.md, README.md.

### 2. Cyberpunk 2077 38 CU Record

**New finding:** dznuts achieved min FPS >60 at 1080p Ultra (no FSR) with 38 CU @ 2270 MHz GPU, 4050 MHz CPU, 1975 MT memory. Matched RTX 3060 level. Memory OC gave +18.4% min FPS boost.

**Updated:** 07-game-benchmarks.md, README.md.

### 3. BIOS P4.00 Discovered

**New finding:** faithy2386 found undocumented stock BIOS P4.00 on their board. Unstable — all 3D apps crash. Dumped via flashrom (confirmed no R/W protection). Flashing to modded P5.00 resolved. P5.00 caveats noted (rocksalt_, kilrah, pops1cl).

**Updated:** 02-bios-and-firmware.md.

### 4. CU Health & Artifact Detection

**New finding:** Live CU manager enables rapid artifact detection. Some bad CUs only manifest in games, not synthetic benchmarks (pm_me_kitsunemimi, meee). Dinkum crashes above 1700 MHz @ 40 CU (mikecmp). Doom: The Dark Ages needed +10 mV over stable settings (hojnikb).

**Updated:** 02-bios-and-firmware.md, 10-troubleshooting.md.

### 5. Cooling: AIOs Confirmed, Fan Control

**New finding:** Thermalright Aqua Elite 240 V2, V4, V6 all confirmed working (gennro, sousapro, telefragger). MSI AIO also used. Bykski custom waterblocks mentioned. Multi-fan control via J4003 header + CoolerControl documented (essdee4336).

**Updated:** 04-cooling-guide.md.

### 6. PSU: Micro-Fit Mod, Cable Safety

**New finding:** Old Lamer (YouTube) demonstrated onboard Micro-Fit 3.0 power ports as PCIe supplement. Tested by essdee4336. Melted cable photo evidence (capt.cat_13). Apevia PSU warning (steel wires). Dell DA2 220W running 40 CU undervolted (hoodyracoon).

**Updated:** 03-power-supply-guide.md.

### 7. 40 CU Voltage Guidance

**New finding:** Community consensus: start at 2000 MHz @ 980 mV (vinnijs.dev). Stay below ~1130 mV / 85°C (hojnikb). Silicon lottery varies widely (960-1060 mV for 2000 MHz). Even 1800 MHz @ 40 CU is faster than 24 CU @ 2400 MHz (essdee4336).

**Updated:** 06-gpu-governor.md.

### 8. OS Fixes

**New finding:** CachyOS pacman uses x86_64_v3 by default — fix via Architecture line in pacman.conf (graytl). Bazzite governor issues resolved by rebasing to bazzite:stable (zerosumpr). Hibernate broken on CachyOS (kernel bug — essdee4336, pops1cl).

**Updated:** 05-os-installation.md, 10-troubleshooting.md.

### 9. Rebrand: Unofficial Guide

Repository renamed to `katzzero/bc250-unofficial-community-guide`. All docs updated to reflect: unofficial, made by katzzero, not endorsed by any community.

**Updated:** README.md, CONTRIBUTING.md, all AI protocol files.

---

## HIGH Severity

### 1. VCN Status — V2 is Outdated

**V2 claim:** "No progress, the last person working on it disappeared."

**Community data shows:** Active work IS happening. Users Angablade and holde have poked the SMU to engage the VCN block and are getting partial results. The VCN block is confirmed NOT fused off.

| Evidence | Source | User |
|----------|--------|------|
| "Nothing actually stopping me from poking the SMU commands directly. Because I did it. And that made the registers for the VCN stop being dead registers" | bc250-chat part 331:155 | holde |
| "The driver did see the VCN present after I did that, but ffmpeg didn't return an expected result. I got ONE frame out of it and then ffmpeg crashed" | bc250-chat part 331:266 | holde |
| "Anga sent me over a test script that'll poke the SMU" | bc250-chat part 331:282 | holde |
| "SetSoftMaxVcn 0x4C, SetSoftMinVcn 0x4D" (SMU commands being tested) | bc250-chat part 323:252-253 | Unnamed |
| "neat, my results, active VCN, partially working decode with wrong output, frame encoding probably same" | bc250-chat part 344 | holde |
| "cyan-skillfish-governor-smu would be a good place to inject the correct commands to enable VCN" | bc250-chat part 323:440 | Unnamed |

**Action:** VCN section needs complete rewrite. Status: active research, partial decode achieved, not yet functional.

---

## MEDIUM Severity

### 2. Kernel Recommendations — 6.19.x is the Current Target

**V2 claim:** Recommends 6.18.18 LTS as the primary kernel.

**Community data shows:** No mention of 6.18.18 was found across all 839 export files. The community has moved to kernel 6.19.x, which contains important VRR and DP audio fixes.

| Evidence | Source | User |
|----------|--------|------|
| "All the good stuff that helps this device is already in mesa 26 and kernel 6.19" | bc250-chat part 336:277 | Unnamed |
| "kernel 6.19 has VRR fixes" | bc250-chat part 9:317 | Unnamed |
| "The latest testing release comes with the OGC 6.19.11 kernel. DisplayPort audio works" | bc250-chat part 329:868 | gennro |
| "Testing 6.19 with gpu patch and mesa-git" | bc250-chat part 201:260 | Unnamed |
| Broken kernel ranges confirmed: 6.15.0-6.15.6 and 6.17.8-6.17.10 | Multiple sources | Multiple |

**Action:** Update recommended kernel to 6.19.x. Keep 6.18 stable as fallback but note 6.19 has VRR and DP audio.

---

### 3. Mesa Version — 26 is Now Current

**V2 claim:** "Mesa 25.1+ minimum, 25.3.x recommended."

**Community data shows:** Mesa 26 is actively in use with significant performance improvements.

| Evidence | Source | User |
|----------|--------|------|
| "My Bazzite-deck image from last week is running mesa 26" | bc250-chat part 351:88 | Unnamed |
| "cachy is using the latest mesa 26 which has a lot of fixes and performance improvements in it" | bc250-chat part 350:899 | Unnamed |
| "gains with mesa 26 were no joke. In GTAV enhanced..." (from 3-5fps with RT to smooth) | bc250-chat part 262:860 | Unnamed |
| "We get a little more in Mesa 26 and a little from 6.19" | bc250-chat part 207:488 | Unnamed |
| Mesa-git packages at version "26.0.0_devel.215111" available | channel-export part 6915:15-16 | Chaotic AUR |

**Action:** Update recommendation from "25.3.x" to "26.x recommended, 25.1+ minimum."

---

### 4. VRR — Multiple Paths Now Available

**V2 claim:** Mentions only a custom Bazzite image for VRR.

**Community data shows:** At least four working approaches now exist.

| Evidence | Source | User |
|----------|--------|------|
| "yeah on cachyos VRR is working for me" | bc250-chat part 330:103 | Unnamed |
| "Tested CachyOS and can confirm VRR is working with the Ugreen 8k60hz DP to HDMI 2.1 adaptor" | bc250-chat part 330:301 | Unnamed |
| "VRR is working on the testing build for Bazzite. I use the deck build" | bc250-chat part 331:740 | Unnamed |
| "kernel 6.19 has VRR fixes" | bc250-chat part 349:257 | Unnamed |
| "there is a custom image of bazzite that pulls through the latest stable build but adds the AMD VRR patches" | new-export part 16:308-320 | fforduck |

**Action:** Expand VRR section to document all four approaches: (1) CachyOS native, (2) Bazzite testing branch, (3) custom Bazzite image, (4) kernel 6.19+.

---

## LOW-MEDIUM Severity

### 5. Idle Power Consumption — Range Slightly High

**V2 claim:** "Idle with governor: 65-85W." Also previously claimed 60-70W (Discord-sourced) and referenced perfprofile down to 48W.

**Community data shows:** Actual consensus is 60-70W with SMU governor. The 48W claim from resources is disputed as unverified.

| Evidence | Source | User |
|----------|--------|------|
| "my current idle is about 60W" (after changing SMU profile from 3 to 0) | bc250-chat part 337:418 | gennro |
| "stock ungoverned idle is about 80W, with the GPU governor it's about 40W" (contested claim) | channel-export part 478:19 | neggles |
| "without the patch board with proper fan will hover around 100W on idle, if you use patch, it will idle at 65W" | channel-export part 3822:26 | dantistnfs |
| "measured at the wall with a wattmeter the lowest I've ever gotten the board to idle is like 68 watts" | channel-export part 3767:15 | Unnamed |
| "claims of 45w are BS" | bc250-chat part 48:644 | NexGen-3D |
| "power draw lower than 65 watts has yet to be replicated by anyone in here" | bc250-chat part 12:291 | Unnamed |

**Action:** Refine idle power to "60-70W with SMU governor" (gennro, dantistnfs). Mark sub-60W claims as disputed (NexGen-3D). Add note about SMU profile tuning (profile 0 saves ~15W over profile 3, per gennro).

---

### 6. FSP500-30AS — Missing Caveats

**V2 claim:** 500W, 80+ Platinum. eBay search ID provided.

**Community data shows:** Missing important caveats.

| Evidence | Source | User |
|----------|--------|------|
| "the FSP500 only does 396w on the 12v rail" (not full 500W) | bc250-chat part 342:627 | gennro |
| "FSP500-30AS also commonly emits coil whine when theres no load" | bc250-chat part 105:195 | Unnamed |
| "yeah it took my FSP500 out" (killed by sustained high draw) | bc250-chat part 329:111 | gennro |
| "I was pushing upwards up 350w through that single pcie 8 pin and never melted a wire, but killed the PSU" | bc250-chat part 342:685 | gennro |

**Action:** Add note: 12V rail is 396W (not 500W), known coil whine at no-load, can fail under sustained high draw (gennro).

---

## LOW Severity

### 7. DP Audio Fix — TheFloW Attribution Missing

**V2 claim:** Fixed in Linux 6.19.10+. Bazzite needs custom kernel.

**Community data shows:** Fix was contributed by TheFloW (PS5 Linux developer). Not 100% perfect for all configs.

| Evidence | Source | User |
|----------|--------|------|
| "the guy that added PS5 support to mesa... he says he also fixed displayport audio" | bc250-chat part 304:645 | fanoush_ |
| "We got working dp (and active dp hdmi adapters) audio before GTA 6 thanks to TheFloW" | bc250-chat part 292:807 | Unnamed |
| "it's mostly fixed in newer kernels although audio desynchronization can occur" | bc250-chat part 335:656 | Unnamed |
| "And I still have a hiccup in audio on my 4k TV approximately every 38 seconds (with the active adapter, passive works without issue)" | bc250-chat part 329:906 | gennro |

**Action:** Add attribution to TheFloW. Note that active DP-HDMI adapters may still have intermittent audio issues (gennro).

---

### 8. Sound Blaster Play! 4 — Not Community-Adopted

**V2 claim:** Recommends Creative Sound Blaster Play! 4, ASIN B08T9LM3LM.

**Community data shows:** Zero mentions of Play! 4 or that ASIN across all exports. Community standardizes on generic USB audio dongles.

| Evidence | Source | User |
|----------|--------|------|
| Sabrent USB audio adapter commonly used | bc250-chat part 286:803 | Unnamed |
| UGREEN USB Audio Adapter used | bc250-chat part 59:136 | Unnamed |
| Apple 3.5mm dongle used | bc250-resources 1471566474446372977:334 | Unnamed |
| "just using a usb audio dac and its fine" | bc250-chat part 53:849 | Unnamed |

**Action:** Keep Play! 4 as one option but note it's not community-verified. List commonly-used community options: Sabrent, UGREEN, Apple dongle.

---

### 9. Elden Ring — CachyOS Advantage

**V2 claim:** 45-51 FPS, CPU bottleneck.

**Community data shows:** One user reports +20% FPS on CachyOS vs Bazzite.

| Evidence | Source | User |
|----------|--------|------|
| "+20% fps in Elden Ring in favour of Cachy" | bc250-chat part 350:873 | Unnamed |
| "with pretty aggressive OCs im between 45-55ish fps 1080p mostly low settings" | bc250-chat part 265:571 | Unnamed |
| "FPS remains the same when I lower the graphics to minimum" | bc250-chat part 265:777 | Unnamed |

**Action:** Add note about distro-specific performance (CachyOS may give +20% in CPU-bound games like Elden Ring).

---

### 10. New Game Performance Data (Not in V2)

| Game | Reported FPS | Source | User |
|------|-------------|--------|------|
| Forza Horizon 5 | 40-100 FPS | bc250-chat part 269:212,220 | Unnamed |
| Stellar Blade | 50-80 FPS at 1440p | bc250-chat part 351:116, part 24:659 | fforduck, Unnamed |
| Helldivers 2 | 40-60 FPS | bc250-chat part 7:379 | Unnamed |
| Valheim | 40-80 FPS (mitigations=off) | bc250-chat part 87:737 | Unnamed |
| GTA V Enhanced (RT) | Smooth on Mesa 26 | bc250-chat part 262:860 | Unnamed |
| Oblivion Remaster | 30-75 FPS (3440x1440, FG) | bc250-chat part 311:156,208,270 | Unnamed |
| RDR2 | 31-80 FPS across presets | bc250-chat part 340:928 | Unnamed |
| Marvel Rivals | 100-190 FPS | bc250-chat part 350:693 | Unnamed |
| God of War 3 (RPCS3) | ~42 FPS at 1080p | bc250-chat part 156:798 | Unnamed |

**Action:** Add these benchmarks to V2 game benchmarks with user attribution.

---

## Confirmed Correct (No Change Needed)

| Topic | V2 Claim | Community Confirmation |
|-------|----------|----------------------|
| GPU max clock | 2000 stock / 2230 patched | Confirmed, well-replicated |
| BIOS P3.00 | Recommended | Confirmed by multiple users |
| PTM7950 | Best thermal interface | Gold standard, universally recommended |
| Arctic P12 Pro/Max | Top fan choices | Both still community standard |
| IOMMU must be disabled | Confirmed | Not disputed |
| Mesa 25.1 minimum | Confirmed | Messaged by dozens of users |
| Smokeless_UMAF danger | Confirmed | Not disputed |

---

*Generated by cross-referencing V2 documentation against 839 Discord export files (bc250-chat, bc250-resources, bc250-flex-chat, benchmarks, new May 2026 exports). Each item is traced to the specific source file, line number, and community member. Items marked "Unnamed" where the Discord export format truncated the username.*

---

## Help-Thread FAQ Additions (2026-05-14)

Extracted 13 resolved FAQs from 120 help-thread exports. Added to documentation:

| FAQ | Added To | Source (help-thread user) |
|-----|----------|--------------------------|
| Power on 1 sec then off (bad PSU) | 10-troubleshooting.md | gredzikk |
| GPU hang 1-2h (VRAM overheating) | 10-troubleshooting.md | gdong0921_04971, baramin |
| Blue artifacts (poor GPU bin) | 10-troubleshooting.md | sajonsmk |
| Green screen (GDDR6 reball needed) | 10-troubleshooting.md | jayawesome |
| Bazzite installer freeze (try CachyOS) | 10-troubleshooting.md | .moosi |
| VRR + CachyOS 6.19 + UGREEN + sound | 08-display-and-audio.md | steffman_ |
| Spider-Man 2 OOM fixes | 07-game-benchmarks.md | hojnikb, _nk10, zerosumpr, newgbaxl |
| Flash.nsh keyboard typo | 02-bios-and-firmware.md | najibc |
| Attribution registry updated | ai/AI_PROTOCOL.md | 17 new users added |

---

## AI Inference Addendum (2026-05-15)

Created `12-ai-inference.md` with cross-verified data from Discord exports and internet sources:

| Section | Key Claims Verified |
|---------|-------------------|
| llama.cpp Vulkan (quick start) | Pre-built vulkan zips, `-ngl 999`, `-cram`, `GGML_VK_FORCE_MAX_ALLOCATION_SIZE` |
| Performance benchmarks | Discord data (hammercoral, __nightfox, xseol) + llama.cpp GitHub benchmark thread #10879 |
| ROCm status | Confirmed gfx1013 not in ROCm matrix; partial work (hammercoral, neoney) |
| Model compatibility | Fits Qwen-9B, Gemma-12B, MoE-30B; needs 5+ boards for 70B |
| Ollama limitations | ~56% slower due to vendored llama.cpp b7437 (Ollama issue #15601) |
| Multi-board RPC | Only PP, not TP; 1GbE bottleneck (xseol data) |
| Stable Diffusion | stablediffusion.cpp + Vulkan confirmed; 2x vs RX 6600 |

Web sources used: elektricM radv.md, ROCm/TheRock SUPPORTED_GPUS.md, Phoronix (Mesa 25.1 RADV), llama.cpp issue #10879/#15601/#20934.

---

## 40 CU Unlock (2026-05-18)

Community project `duggasco/bc250-40cu-unlock` re-enables all 40 CUs on the BC-250 via kernel patch. Key updates:

| File | Change |
|------|--------|
| 01-hardware-specs.md | GPU CU count: 24x CUs, up to 40 unlockable. 40 CU power data at 1500 MHz (125W) and 2 GHz (181W). |
| 12-ai-inference.md | Full 40 CU Unlock section: 1.61x compute scaling (230→372 tok/s pp512), register mechanism, health testing, install, safety, credits. |
| README.md | Key Facts GPU line: "up to 40 via kernel patch" |

Credits: duggasco (research, repo), filippor (independent testing), scallion_9883 (benchmarks), Claude/Codex (SPI register analysis), kilrah (disable_cu), hojnikb (harvest maps), koloses (bad CU testing), essdee4336 (thermal), big_trov (stable verify), codyrainy (build test).

---

## 40 CU Gaming Benchmarks + Mangohud Fix (2026-05-19)

Extracted from project-forums Discord channel:

| File | Change |
|------|--------|
| 07-game-benchmarks.md | New 40 CU gaming section: Furmark 1080p/1440p (57→153 FPS scaling), Superposition scores (Medium 14004, Extreme 5759), efficiency insight (more CUs + lower clock = cooler same perf) |
| 01-hardware-specs.md | 40 CU idle power (75W vs 69W stock), efficiency insight (big_trov) |
| 10-troubleshooting.md | New mangohud 655% GPU usage fix (hassanthejust — Python daemon intercepts gpu_metrics at 0x1C) |

Credits: big_trov (40CU gaming benchmarks, idle, efficiency), essdee4336 (40CU Furmark 1080p at multiple clocks), hassanthejust (mangohud fix), hojnikb (comparison data).

---

## Cross-Reference Verification Fixes (2026-05-25)

Full audit of 26 repos cloned and cross-referenced against documentation:

| File | Change |
|------|--------|
| 02-bios-and-firmware.md | Removed `(need confirmation)` from MrrZed0/bc-250-bios — URL confirmed valid |
| 05-os-installation.md | Fixed wrong script name: `Arch-setup.sh` → `install.sh` (eabarriosTGC/BC250--ARCH) |
| 05-os-installation.md | Fixed wrong script name: `install.sh` → `oberon_install.sh` (pnbarbeito/bc250-arch) |
| 07-game-benchmarks.md | Fixed duplicate numbering (two items labeled "8.") |
| 10-troubleshooting.md | Fixed typo: "scooter tool" → "scooper tool" |
| 01-hardware-specs.md | Fixed malformed sentence: "48W perfprofile tweak is" → "48W perfprofile tweak" |

Additional findings (requires Discord community follow-up):
- kenavru/BC-250 described as "EFI flash tool" — actually just BIOS files, no flash tool
- Fred78290/nct6687d described as "PWM fan control driver" — actually lm-sensors monitoring driver
- bc250-acpi-fix: doc says "C-States and P-States" but P-States don't work per README
- 5 repos exist but not documented: BC-250-Custom-Case, bc-250-sleeve-adapter, BC250--ARCH, bc250-arch, Magnap-cyan-skillfish-governor

---

## Full Cross-Reference Audit Corrections (2026-05-25)

Full audit of all 14 Revised files (~3,200 lines) against 30+ elektricM docs, 27 repos, 80+ Discord exports, and RAG vector store. 10 parallel agents, 45 corrections total.

### CRITICAL Corrections

| File | Line | Change | Source |
|------|------|--------|--------|
| 01-hardware-specs.md | 17 | GPU perf: "RX 6600" → "Stock 24 CU: Between RX 6600/6600 XT; 40 CU: RX 6700/GTX 1080 Ti" | May 2026 Discord (jpvgaster, big_trov, essdee4336) |
| 02-bios-and-firmware.md | 35 | "[Forced]" → "[Forces]" — Forces is actual BIOS value, not typo | elektricM flashing.md, kenavru README |
| 02-bios-and-firmware.md | 215 | Stock 24 CU temp: 83°C → 79°C | duggasco/README.md, technical-report.md |
| 02-bios-and-firmware.md | 300-301 | Removed "GitHub README is incorrect" claim — it correctly documents WGP granularity | duggasco/README.md, GreatApo fork |
| 04-cooling-guide.md | 25 | "Cutout variant with built-in openings" → "Thicker-fin variant, fewer thicker-gauge fins" | elektricM cooling.md |
| 06-gpu-governor.md | 360 | "RedBoard" → "redbeard1083" | GitHub username confirmation |
| 08-display-and-audio.md | 101-108 | Vulkan_NullVRS: fixed env var (Vulkan_NullVRS=1 → ENABLE_VK_NULLVRS_1=1) and install method | Vulkan_NullVRS README |
| 08-display-and-audio.md | 38, 58 | Fixed two misattributions: gennro→essdee4336 (line 38), gennro→fforduck (line 58) | Discord exports |
| 09-wifi-and-peripherals.md | 70 | Play! 4 ASIN misattribution: B06XBZ38ZJ → B08T9LM3LM (was Play! 3 ASIN) | Cross-file consistency check |
| 10-troubleshooting.md | 397-408 | Split VRS vs 640x480 — were conflated as same issue | Vulkan_NullVRS README, Discord |
| 11-community-and-resources.md | 57,154 | Message count aligned: 7,782→9,716 | elektricM README |
| 01-hardware-specs.md | 77 | Removed unverified "48W perfprofile tweak" claim | No source found in any export or repo |

### MEDIUM Corrections

| File | Line | Change | Source |
|------|------|--------|--------|
| 02-bios-and-firmware.md | 14 | _fanous_ → _fanoush_; "custom fan curve" → "standard fan control" | Discord, elektricM flashing.md |
| 02-bios-and-firmware.md | 228-231 | gennro toolkit: changed to curl + correct script name | gennro/bc250-toolkit README |
| 02-bios-and-firmware.md | 112-114 | Internal flash warning softened — MrrZed0 repo docs it | MrrZed0/README.md |
| 05-os-installation.md | 168-179 | Nobara attribution: mothenjoyer69 → "Discord community discussion" | User not confirmed in exports |
| 07-game-benchmarks.md | 217,236 | Arc Raiders: ~100→60+; Zenless: 40-50→crashes | Discord contradiction resolution |
| 07-game-benchmarks.md | 378 | nexgen3d voltage: 1145→1165 mV | Discord Superposition thread screenshot |
| 09-wifi-and-peripherals.md | 13 | BT version: 5.2→5.3 | Amazon listing |
| 10-troubleshooting.md | 60 | Added 6.19.x kernel recommendation | quick-reference.md |
| 10-troubleshooting.md | 165-203 | Added note: btrfs/SELinux steps from Discord, not performance.md | Source audit |
| 10-troubleshooting.md | 246 | Added (need confirmation) to sajonsmk claim | User not found in exports |
| 11-community-and-resources.md | 25 | ACPI fix: "C-States and P-States" → "C-States (P-States experimental)" | bc250-acpi-fix README |
| README.md | 52 | ACPI fix warning: added P-State caveat | bc250-acpi-fix README |
| 04-cooling-guide.md | 59 | Router quote: removed (need confirmation), attributed to snodrat | bc250-flex-chat export |
| README.md | 48 (new) | Added 6-pin to 8-pin fire hazard warning | Discord confirmation |

### LOW Corrections

| File | Line | Change |
|------|------|--------|
| 05-os-installation.md | 67 | Removed (need confirmation) from bazzite password |
| 05-os-installation.md | 251 | Fixed leading space before chmod |
| 06-gpu-governor.md | 39 | Removed (need confirmation: Manjaro) — confirmed by elektricM docs |
| 06-gpu-governor.md | 233 | Added P-State nuance note (repo says not working, Discord says works) |
| 07-game-benchmarks.md | 30,46,59,60,85,184,233,283 | 8 (need confirmation) → (Discord user) with confirmed source |
| 07-game-benchmarks.md | 59 | 2230 MHz crash and 10/6 VRAM fixes confirmed |
| 10-troubleshooting.md | 151 | MESA_LOADER_DRIVER_OVERRIDE source: "not in source docs" → "Discord bc250-chat" |
| 10-troubleshooting.md | 105,111,121 | 3 (need confirmation) tags removed — Discord sources found |
| 10-troubleshooting.md | 452-453 | 2 (need confirmation) tags removed — Discord sources found |
| 04-cooling-guide.md | 110 | Removed (need confirmation) from screw warning — elektricM confirmed |

### Still Unresolved
- ~60+ (need confirmation) tags remain without source (concentrated in 07-game-benchmarks.md and 11-community-and-resources.md)
- 6+ Printables URLs return transport errors (confirmed still failing as of June 14, 2026)
- ~~5 repos not yet documented~~ ✅ Resolved — added to 11-community-and-resources.md

---

## Cross-Reference Verification Protocol

Created `ai/AI_VERIFICATION_PROTOCOL.md` — standardized multi-layer verification process for future audits.

Protocol features:
- Source hierarchy with "newest wins" rule
- 3-layer verification (RAG, parallel agents, cross-file)
- Finding classification (severity + type taxonomy)
- Full 5-step workflow: Discovery → Analysis → Plan → Execution → Validation
- Standardized report format for machine-parsable output
- Quality assurance gates with pass criteria
- Agent handoff protocol for interrupted cycles

Created by: Claude (Anthropic) via opencode on 2026-05-25

---

## New Discord Exports Audit (2026-05-25)

Reviewed 45 new bc250-chat exports (after May 20, 2026). Key findings added:

| File | Change |
|------|--------|
| 06-gpu-governor.md | Added governor v0.4.0 CPU-based memory clock control; idle power testing (big_trov/pops1cl); min freq 500 MHz default; SMU-plus pprofile autoswitching |
| 07-game-benchmarks.md | dznuts 5300 Superposition 38CU/2200MHz; Death Stranding 2 36CU@1440p+FG=60; S.T.A.L.K.E.R. 2 stock/36CU/FG benchmarks; Subnautica 2; PICO upscaler; memory OC gains minimal |
| 02-bios-and-firmware.md | PS5 40CU patch confirmed (gennro); OCP secondary power limit at 1850-2200MHz; CPU core unlock research update |
| 04-cooling-guide.md | Thermalright Peerless Assassin 120 + 3D bracket + GPU backplate cooler |
| 01-hardware-specs.md | Idle power identical regardless of CU count (big_trov); 64W downclocked idle (pops1cl) |
| README.md | Latest additions section updated |

---

## Full Guild Export + RAG Rebuild + Audit (2026-05-25)

Exported all guild channels and threads after 2026-05-20 (105 new files). Rebuilt RAG index (69,591 → 72,355 chunks). Ran full audit cycle per AI_VERIFICATION_PROTOCOL:

| Layer | Action | Result |
|-------|--------|--------|
| A | RAG queries on all key claims | Most claims score ≥0.70-0.85 — well-supported |
| B | Cross-reference new exports vs docs | 40CU data, governor, OCP already covered |
| C | Cross-file consistency | Fixed duplicate numbering in README warnings |

**Corrections applied:**
- README.md: Removed `(need confirmation)` from FSP500-30AS eBay ID 389522369783 — confirmed by essdee4336 (May 23, 2026)
- README.md: Fixed duplicate "8." numbering in Important Warnings (was 8, 8, 9 → 8, 9, 10)
- ai/rag_query.py: Unified with RAG/rag_query.py (fixed ChromaDB path, added Discord chunk merging, noise filtering, Ollama error handling, stats sampling)

**New exports reviewed:** 105 files from bc250-chat, bc250-flex-chat, bc250-resources, benchmarks, help-thread, project-forums (after 2026-05-20). Key topics: big_trov 40CU efficiency data, SMU Plus troubleshooting, CPU core unlock research (scallion_9883), new Superposition/Furmark scores. All existing docs already reflect these findings.

