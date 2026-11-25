# 04 - Cooling Guide

The stock BC-250 heatsink is designed for passive rack cooling. Active cooling is mandatory for gaming.

**Community cooling projects:**
- **AMD clip system cooler adapter** (biohazardv2.0 / bioizhere) — 3D-printable mount to attach standard AM4/AM5 clip-based coolers (air or AIO) to the BC-250. Tested with Zalman CNPS4X (92mm air). [Printables](https://www.printables.com/model/1042228-bc250-to-amd-cpu-cooler-mount)
- **Case mods catalog** — full list of community case designs in [Case Mods & Custom Enclosures](13-case-mods.md)

---

## Stock Heatsink - Know What You're Working With

- **Type:** Passive aluminum fin stack
- **Fin orientation:** Vertical, front-to-back
- **Mounting:** Screwed directly to PCB (4 screws to remove)
- **Designed for:** Rack-mounted servers with chassis airflow - not desktop use

Source: elektricM cooling.md (Stock Configuration, Active Cooling Required)

### Three Heatsink Variants

| Variant | How to Identify | Notes |
|---------|-----------------|-------|
| **9-row** (most common) | QR code next to PCIe 8-pin | Standard version (elektricM cooling.md) |
| **8-row** | No QR code | Slightly fewer fins (elektricM cooling.md) |
| **Thicker-fin variant** | Fewer, thicker-gauge aluminum fins | Best stock cooling (elektricM cooling.md) |

Quick ID from elektricM: QR code next to the PCIe 8-pin connector indicates the 9-row variant.

**Field comparison (serverror, 13/09/2026):** two otherwise identical setups (one with extra VRAM heatsink, which wouldn't account for the delta) — the **C heatsink solidly outperforms the B heatsink by 8–9 °C in Furmark**, even after repasting the B with MX-4. **Idle delta ~4 °C** with Furmark GUI open but not benching (serverror, 13/09/2026) [confirmed: @serverror, 13/09/2026]. See also [bc250-resources → BC-250 Heatsink Variant Comparison](https://github.com/elektricM/amd-bc250-docs).

Source: elektricM cooling.md (Stock Configuration - Variants)

### Heatsink Revisions

Some heatsinks have silkscreened markings showing where to place thermal pads; others do not. iamdarkyoshi (17 Mar 2026) reported owning two BC-250s where only the second unit had these pad-position markings.

### CRITICAL: 4x Nylon Washers Under Heatsink Screws

The heatsink is secured by **4 spring-tensioned screws** that pass through the back of the board. Under each screw head (on the VRAM/backplate side) there is a **clear or black nylon washer** that prevents the screw head from shorting PCB traces.

**What goes wrong:** During disassembly these washers often fall off and are lost. Reassembling without them creates a gap between heatsink and APU die, causing 90-100°C+ temperatures at idle.

**Diagnosis:** If the heatsink cannot be fully tightened (gap remains between die and heatsink), check whether the 4 nylon washers are present and correctly positioned. Shine a light through the side of the board to check for a visible gap.

**Fix:** Retrieve or replace the missing washers, realign them, and retorque. Users who found and re-installed missing washers reported temperatures "slowly decreasing" back to normal.

Sources: mzk10 (4 Dec 2025, 23 Jan 2026), .captainwasabi (23 Jan 2026). mzk10 summarizes: "In my day job it's always DNS. In bc250 chat it's always those damned washers."

---

## Heatsink Modification

### Method 1: Fin Straightening (Recommended)

The fins in the center are often bent from manufacturing or shipping. Opening them allows airflow through the heatsink.

**Steps:**
1. Remove heatsink from board - always work off-board
2. Use needle-nose pliers or flathead screwdriver
3. Carefully push center fins apart
4. Bend progressively - don't snap fins off
5. Partial opening maintains structural integrity

**Expected improvement:** 5-10C

Source: elektricM cooling.md (Fin Straightening, Benefit: 5-10C temperature improvement)

### Method 2: 3D Printed Scooper Tool

- **Print:** BC-250 Scooper (https://www.printables.com/model/1282906) — community design; see the link-audit note in the shroud table below
- Not in elektricM. Source: community design

### Method 4: Scissor Peeling (Community-Verified Preferred)

Community testing confirms scissors outperform pry tools for fin opening. snodrat: "I think the scissors method is still the cleanest way to go"; .strykur saw videos of scissors doing it "fast/clean"; _digitalize_ planned to try it first (snodrat, .strykur, _digitalize_, baalah, kilrah, Aug 4 2026). Caution from the same thread: always remove the cooler and clean all metal dust after dremeling -- kilrah: "do remove that cooler and clean all the metal dust after dremeling... wouldn't do it with it mounted" (04/08/2026).

- **Tool:** Good scissors (normal office scissors work; "good scissors to just cut the damn fins open" -- selectivelygood_16010, Nov 2025)
- **Technique:** Take the heatsink off the board, then cut the fins open with scissors from edge to center, working left + right simultaneously (omgyeti, Jun 2026: "someone used scissors and a leverage point to cut fins... tedious but it worked well")
- **Advantages over Method 1/2:** Cleaner, uniform results, no debris risk, no 3D printing needed

### Method 3: Cutting (Advanced / Irreversible)

- Dremel or hacksaw for larger openings
- **WARNING:** Creates metal debris - dangerous near electronics
- **Hacksaw field notes (Sep–Oct 2026):** "do not try to do this with a dull carbon steel blade - even a cheap bimetal blade (32tpi) will make your life much easier"; wrap the cut zone "tight with tape to keep it from vibrating apart… it will start to come apart if you aren't super careful"; printed **fin holders** keep separated fins together if the cut destabilizes them (mahmudnaqi, 26–27/09/2026) [confirmed: @mahmudnaqi, 26/09/2026]. Result on one board: "VRMs are staying below 85 without the fans needing to ramp up too loudly" (mahmudnaqi, 05/10/2026). Debris warning reinforced in-chat: dremeling/cutting "generate[s] tens of thousands of little metal glitter bits that will get everywhere and short things" — always work off-board (holde, 26/09/2026, chat:3428).
- Router method possible but "routers do like to chew you up and spit you out, so I chickened out on that approach" (snodrat, 07/12/2025); "routers love to grab your workpiece and chew it up" (snodrat, 04/08/2026)
- **Method 5 — orbital sander (Oct 2026, most-upvoted mod thread of the month, score 330 reddit):** sand the fin tops off: "regular orbital sander with 80 grit paper… took 30min and 3 sandpaper discs… barely put pressure on it. Orbital sander connected to a vacuum cleaner, zero mess and zero dust. The heatsink also doesn't feel razor sharp at all (as other people report when cutting/tearing the top away)" — recommended as "easily and cleanly opening up the stock heatsink" (u/Jeblg, 05/10/2026, reddit). Same off-board + debris rules as above apply
- Fin removal is irreversible

Source: elektricM cooling.md (Fin Removal - High Risk Modification)

---

## Fan Selection

### Top Picks

| Fan | Static Pressure | Speed (RPM) | Airflow | Noise | Notes |
|-----|----------------|-------------|---------|-------|-------|
| **Arctic P12 Pro** | 6.9 mmH2O | 600-3000 | 77 CFM | 39.7 dBA | Community standard. Best price/performance. Only sold in multi-packs. |
| **Arctic P12 Max** | 4.35 mmH2O | 200-3300 | 81 CFM | 0.6 Sone | Higher max speed. Lower static pressure than P12 Pro. |
| **Arctic P12 Pro PST CO** | 6.9 mmH2O | 600-3000 | 77 CFM | 39.7 dBA | Dual ball bearing, cable sharing. |
| **Noctua NF-F12 iPPC-3000** | 7.63 mmH2O | 750-3000 | 110 CFM | 43.5 dBA | Premium industrial. Highest static pressure. |
| **Noctua NF-A12x25** | 2.34 mmH2O | Up to 2000 | 60.1 CFM | 22.6 dBA | Quietest premium option. |
| **Arctic P14 PWM** | 2.40 mmH2O | Up to 1700 | 72.8 CFM | 38 dB(A) | Larger 140mm - covers more heatsink area. |
| **Wathai 120mm Blower** | 0.81-1.35 mmH2O | Up to 3000 | 25-38 CFM | 25-45 dB(A) | Blower style. Not ideal for main cooling. (community report — not in elektricM) |
| **Arctic S12038-8K** | Server fan | Up to 8000 | Very high | Very high | "At 68% speed spanks a P12 Pro" (paul_lionking, May 2026) |

Source notes on fan specs:
- P12 Pro: Arctic official (arctic.de/en/P12-Pro). 3000 RPM / 77 CFM / 6.9 mmH2O. Noise: 39.7 dBA per Cybenetics independent test at max speed. Arctic marketing claims 25 dB(A) at low speed.
- P12 Max: Arctic official spec sheet (arctic.de). Corrected from elektricM which listed 73.3 CFM / 6.9 mmH2O for both Pro and Max. Arctic's own data shows 81 CFM / 4.35 mmH2O for P12 Max.
- P12 Pro PST CO: Arctic official (arctic.de/en/P12-Pro-PST-CO). Same fan performance, dual ball bearing.
- NF-F12 iPPC-3000: Noctua official specs (noctua.at/en/nf-f12-industrialppc-3000-pwm/specification). Our file previously omitted these specs.
- NF-A12x25: elektricM cooling.md
- P14 PWM: elektricM cooling.md

### IMPORTANT: Arctic P12 Pro Availability

The P12 Pro is NOT sold individually by Arctic. Available configurations:
- **3-pack (A-RGB):** Amazon ASIN `B0DJD8MJ5S` - confirmed
- **5-pack (PST, non-RGB):** Amazon ASIN `B0DJDDCG4M` - confirmed

Note: The 3-pack ASIN is the A-RGB version; the 5-pack is the PST (non-RGB, daisy-chain) version.

Sources: Arctic official site, Amazon listings

### CPU Cooler Adapters (May 2026)

Community members are using standard CPU tower coolers with 3D-printed brackets:

| Cooler | Notes | User |
|--------|-------|------|
| **Thermalright Peerless Assassin 120** | Best non-liquid cooler for the money. Requires 3D-printed bracket. Quiet, excellent cooling. | dartzon, May 2026 |
| **Thermalright AIO** | Aqua Elite 240 V2, V4, V6 all confirmed working. V4 ASIN: B0DHZ5LSNP. V6: `B0F98KYG6X` (Amazon CA). | gennro (11/04/2026), telefragger (25/05/2026) |
| **MSI AIO** | MSI MAG CoreLiquid A15 240mm. nexgen3d designed an LGA 1851 adapter bracket for the BC-250 bolt pattern ("AIO Mount design complete, this will adapt the LGA 1851 to the BC250 bolt pattern, specifically designed for the MSI Mag AIO, but may fit others"). | nexgen3d, Jan 2026 |
| **JiuShark JF13K (top-blow, dual 120mm)** | CPU tower cooler alternative for well-overclocked boards — Old Lamer video demonstrates it on the BC-250 with 3D-printed mounting parts ([video](https://www.youtube.com/watch?v=hfJSzgiWb40), [Printables mount](https://www.printables.com/model/1574416-amd-bc-250-with-cpu-cooler)) | capt.cat_13, 22/08/2026 |
| **Bykski Custom Waterblock** | No block exists yet -- "Surprised bykski doesn't have a block for this thing" (manya4090, Dec 2025). | manya4090, Dec 2025 |

dartzon (May 2026) used a Thermalright Peerless Assassin 120 with 3D-printed mounting bracket, coupled with a GPU backplate cooler with fans for VRAM chips. With 36 CU unlocked, Death Stranding 2 ran at ultrawide 1440p@60fps on high settings and temps never exceeded 72C.

### Budget Options

- **Xbox 360 delta fan** - creative repurposing; "To my surprise these little fans move significant amount of air!" (frostfire83, 25/11/2025); another user managed fan speed control with an Xbox 360 E fan (10/12/2025)
- **Thermalright TL-C12C** - works but "an odd choice given its low static pressure rating even compared to a regular Arctic P12" (astrocast, 18/11/2025)

---

## Fan Mounting Methods

| Method | Pros | Cons |
|--------|------|------|
| **Zip ties** | Simplest, no mods | Can slip; less secure |
| **Screws (factory holes)** | Most secure | Requires drilling/cutting (elektricM warns NOT to drill heatsink) |
| **Aluminum HVAC tape** | Seals air leaks, good contact | Hard to remove. Real result: widdlemama "attach my P12 to the heatsink using aluminium foil tape and my temps in Clair Obscur went from 75 to 62" (flex-chat, 09/06/2026) |
| **CPU cooler brackets** | Repurposed arms | May not fit perfectly (community report — not in elektricM) |
| **3D printed shroud** | Best airflow, clean look | Requires 3D printer |

Primary methods (zip ties, 3D printed shroud, cardboard/foam shroud) are from elektricM cooling.md (Fan Mounting Options). Screws into heatsink: elektricM warns "Do not drill holes in the heatsink fins to screw fans directly."

### Push vs. Pull Configuration

- **Single fan in center** = best for most builds
- Avoid two fans right next to each other (creates dead zone over APU core)
- **Push + pull** (one each side) > push + push
- **92mm fan on back** helps with backplate VRAM cooling

(community advice — not in elektricM; 92mm fan advice from elektricM's secondary fan section)

---

## Thermal Interface - What to Use Where

| Location | Recommended | Thickness | Notes |
|----------|-------------|-----------|-------|
| **APU Die** | PTM7950 Phase Change Pad | 0.2-0.25 mm | Recommended in elektricM and prerequisites. 4-15C improvement claimed. ASIN `B0F9Y5SCK2`. | [confirmed: @deathstalkerjr, 09/03/2026]
| **Front (VRAM/VRMs)** | Thermal pads | 1.5 mm | elektricM cooling.md + community consensus (vicomte.me, 12 Jan 2026) |
| **Back (VRAM)** | Thermal pads | 2.0 mm | 8x GDDR6 chips. elektricM cooling.md + community consensus (vicomte.me, 12 Jan 2026). jayawesome (17 Mar 2026) replaced pads with Arctic TP-3 and noted the heatsink has markers for additional pads. |

Source: elektricM cooling.md (Memory Thermal Pad Replacement: "1.5mm on front of board, 2.0mm on back"). Community corroboration: vicomte.me (12 Jan 2026) cited Snarks Domain "BC250 Thermal Putty Job" video with the same thickness recommendation; putty how-to videos commonly referenced: Snarks Domain and Shawn Rader DIY (u/InflammableAccount, 08/10/2026, reddit — "they both missed a component on the board" caveat: verify every chip is covered). Note: prerequisites.md recommends "1mm or 1.5mm thickness" for backplate VRAM - discrepancy with cooling.md's 2.0mm back spec; the 2.0mm community consensus aligns with cooling.md.

### PTM7950 Application Guide

1. Clean APU die and heatsink copper with isopropyl alcohol
2. Peel plastic from one side, apply to die
3. Peel second plastic layer
4. Torque heatsink screws evenly (cross pattern)
5. **First boot may show 80-90C** - this is normal, it "cooks in" during initial thermal cycles

(community-tested process — not in elektricM; first-boot behavior from community/Discord)

**Genuine vs. look-alike pads (Oct 2026):** genuine Honeywell PTM7950 is **grey**; pink/red pads sold as "PTM" are usually an older Honeywell phase-change material or a third-party equivalent — still usable, but not the same product. Feihonda's green PTM and comparable third-party pads test close to Honeywell's (d0c, 27/10/2026); "there are many manufacturers of PTMs that are comparable to Honeywell ptm7950 in terms of performance" (d0c, 27/10/2026) [confirmed: @d0c, 27/10/2026].

**Oct 2026 field results (PTM7950):** typical drop "around 8-10⁰ C" — replace only if in-game temps trend toward 80 °C (shibly_91236, 29/09/2026); benefits show "after 3 burnin cycles with full cooldown", not immediately (capt.cat_13, 01/10/2026) [confirmed: @capt.cat_13, 01/10/2026]; ⚠️ "Lack of heatsink pressure is main cause of bad results" (capt.cat_13, 01/10/2026); if temps get *worse* after repasting, look for over-thick pads/putty or the lost transparent mounting washers — "Some people either use pads that are too thick/too much putty, or they lose the small transparent washers around the screw mounts, which causes mounting pressure issues" (d0c, 26/09/2026, PTM9750 thread:16; matches the README washer warning). Measured case: idle 48.6 → 44 °C immediately, Superposition +~10%, CPU max 81 °C after PTM + correct torque (dominic61, 04/10/2026, chat:17980) Handling: PTM7950 can tear when peeled back after a first attempt — apply once, carefully; one builder needed two tries and a full clean (u/itsmeyourepidermis, 07/10/2026, reddit); his combined putty (pads→putty incl. VRAM) + PTM gave a "drastic" drop from 70 °C+ in a 15-min Hogwarts session on the same board.

### Alternative: Thermal Putty

- **Fehonda LTP81** or similar
- Self-squeezes to correct thickness - no measuring needed
- Apply generously
- "I stopped using thermal pads for everything. I use thermal putty." - community member (community report — not in elektricM)

### Thermal Paste Rankings (if not using PTM7950)

| Paste | Conductivity | Notes |
|-------|-------------|-------|
| Thermal Grizzly Kryonaut | 12.5 W/mK | Best traditional paste. Recommended in elektricM (cooling.md + prerequisites). 3-5C drop vs MX-6. | [confirmed: @nexgen3d, 10/04/2026]
| Arctic MX-6 | 10.0 W/mK | Current version. Recommended in elektricM (cooling.md). |
| Arctic MX-5 | Discontinued | Replaced by MX-6. pops1cl confirmed MX-5 is NOT better than MX-6. |
| Arctic MX-4 | 8.5 W/mK | Good value. Recommended in elektricM (prerequisites.md + cooling.md). |
| Thermal Grizzly Duronaut | ~12.5 W/mK | Emphasizes long-term stability per Thermal Grizzly. Our file previously claimed 17.3 W/mK - reseller data shows ~12.5 W/mK. 15C drop claim unverified. |

Source: elektricM cooling.md (Recommended Thermal Paste) lists MX-4, MX-6, Kryonaut, NT-H1, Thermalright TFX. Duronaut and conductivity values are NOT in elektricM - from community/Discord sources.

### Pump-Out Warning

If you hit 90C+ under load but the heatsink feels cold to the touch, you likely have **thermal paste pump-out** — the paste is being pushed out of the contact area by repeated heat cycles. Fix: repaste without over-tightening the heatsink screws (pressing hard squeezes out the paste). "Instead of pushing hard which makes pump out all thermal paste I was just screwing back without pushing. It made a huge difference" (sametklou, 23/08/2026). Also consider PTM7950 phase-change pad which does not pump out.

---

## Temperature Reference

### Safe Operating Temperatures (from elektricM cooling.md)

| Component | Idle | Light Load | Gaming | Maximum |
|-----------|------|------------|--------|---------|
| GPU/APU Edge | 40-50C | 50-60C | 65-80C | 90C |
| CPU (Tctl) | 45-55C | 55-65C | 70-85C | 95C |
| Memory (underside) | 40-55C | 50-65C | 55-70C | 80C |

Source: elektricM cooling.md (Safe Operating Temperatures table)

### Community Gaming Temperature Ranges (community consensus — not in elektricM)

| Range | Assessment |
|-------|------------|
| 60-65C | Excellent (AIO or P12 Pro + PTM + opened fins) |
| 65-75C | Good (single 120mm fan, decent paste) |
| 75-80C | Acceptable (stock cooling) |
| 85-90C | Throttling zone |
| 100-110C | Critical - shutdown imminent |

### Stress Test Temperatures (Furmark) (community report — not in elektricM)

| Temp | Assessment |
|------|------------|
| 80-85C | Normal with good air cooling |
| 90-96C | High - check paste and airflow |
| 108C | Extreme OC without adequate cooling |

### Orientation Considerations (May–Oct 2026) — open question

Board orientation is widely suspected to matter for the **stock heat-pipe heatsink**, but there is still **no consensus**. The leading hypothesis (capt.cat_13, 13/10/2026) is gravity-dependent heat-pipe return: power connectors UP or backplate-DOWN flat run cooler, connectors DOWN run hotter, with some users rotating a running board 180° and watching temps move in real time (~10 °C reported).
- Controlled-ish test on an **untouched stock heatsink** (dominic61, 13/10/2026, Superposition Extreme): upside-down 5256 / 61 °C and 5222 / 61 °C vs right-side-up 5168 / **83 °C** (≈20 °C swing, scores near-identical); a second board later showed "5227 Max temp 63 (84 right side up)" (dominic61, 16/10/2026).
- Confounds: case vent geometry and airflow direction move with orientation, so part of the delta is convection, not the heat pipes.
- **Counter-examples:** _wesk and vvaaron report *zero* discernable difference upright vs upside-down-flat on their (aftermarket-cooled) boards; vvaaron attributes most thermal spread to per-board voltage, not orientation (13/10/2026).
- snoop05: heatsink revisions differ (the "two stripes / hole-in-fins" variant has its heatpipe wide/narrow ends swapped), and stock VF tables vary by up to ~100 mV between boards — both confound any orientation A/B.

- **Independent reddit confirmation:** a builder rotating 180° to fit a standard mATX case saw +10 °C on the same game/settings; removing the case's mesh panel didn't recover it, and going back to the case's original design orientation did — attributed to the stock heatsink's heat-pipe wick orientation (u/Sudowoodo-Official, 19/10/2026, reddit).
- **Follow-up (Nov 2026):** vvaaron — earlier a *no-difference* reporter — later logged a **personal-best Superposition score with good thermals by flipping the board**, crediting the Old Lamer–led orientation investigation (29/10–06/11/2026). Final settings posted 11/11/2026: **40 CU @ 2175 MHz + 8c @ 4.0 GHz, stock BIOS fan curves, single P12 on the stock heatsink, 54 °C die** — case re-jigged to the good orientation with one P8 each side both blowing out (vvaaron, 11/11/2026). Bram corroborates the headroom at 2125 MHz on a single P12 at 50% ("running hot so probably cant go further", 09/11/2026).
**Practical takeaway:** if you use the stock cooler and run hot, try connectors-UP before buying anything; with a direct-contact AIO the orientation effect appears to vanish. (open question — needs a controlled same-case, same-airflow test.)

### With Liquid Cooling (240mm AIO)

Confirmed working models: Thermalright Aqua Elite 240 V2, V4, V6; MSI MAG CoreLiquid A15. Mounting uses a standard clip-style bracket with 3D-printed adapters; note many AIOs/coolers are hook-mount AM5 style, while "the LGA mount would work" (skcanss, 12/06/2026). nexgen3d designed an LGA 1851 adapter for the BC-250 bolt pattern, "specifically designed for the MSI Mag AIO, but may fit others" (10/01/2026). (Aqua Elite: gennro, 11/04/2026 -- "you may get a V2 or a V4 ordering that, but either work"; telefragger V6, 25/05/2026)

- Wall power draw under heavy stress (FurMark / LLM): "up to 370w" (filippor, 16/12/2025); "peak draw... only seen it that high on stress tests like furmark" (astrocast, 14/11/2025); skcanss: "when i see 340w from the wall its slightly worrisome" (15/06/2026)
- Stable OC targets: "overclocked to 4ghz + 2300mhz GPU... I'm pretty sure that's as far the hardware can go in a stable manner" (jpvgaster, 14/01/2026); gennro runs "3.85ghz cpu and 2.4ghz gpu" (11/04/2026); 4100MHz @ 1287mV passing stress tests (1_gec, 10/01/2026)
- Mounting: AMD spring clip mounts + 3D-printed adapters are the standard approach; some AIOs with built-in VRM fans are not compatible with spring clip mounts (james_28091_70948, 19/12/2025)

### Multi-Fan Control (J4003 Header)

The J4003 header connects to the power distribution board and provides PWM/tach pins for up to **five** fans (F1P/F1T through F5P/F5T), per [mothenjoyer69/bc250-documentation](https://github.com/mothenjoyer69/bc250-documentation/blob/main/hardware.md#j4003). The NCT6686D SuperIO chip "supports control for the main fan and any others that have their PWM/tach signal connected via J4003" and, "assuming that the nct6687d module is loaded, you can control the individual fans with something like CoolerControl" (essdee4336, 26/05/2026). Note: the connector is not a standard 3-4 pin header and is missing the +12V pin, so fans need 12V from elsewhere (danielemorr, 06/02/2026); BIOS fan numbering maps to Linux differently (BIOS 1-5 -> Linux 2,3,4,5,1).

**Burnt CPU fan pin — recovery path (Sep 2026):** the burnt fan-header trace carries 12V; failure mode is "Either you chained way too much fans, or you shorted that for too long" (caredil_bg, 30/09/2026) [confirmed: @caredil_bg, 30/09/2026]. Fix: route all fans' PWM/tach through **J4003** (5 independent pairs) and feed the fans 12V directly from the PSU — "you don't really care about the burnt trace" — and insulate the lifted trace so it cannot touch the backplate (caredil_bg, 30/09–01/10/2026, help-thread/CPU Fan Pin Damaged:35,50,66).

---

## Recommended Setup (TL;DR)

1. Open heatsink fins in center (scooper tool or fin bending)
2. PTM7950 phase change pad on APU die
3. 1.5mm pads on front, 2.0mm on back (or thermal putty)
4. Arctic P12 Pro zip-tied or mounted over opened section
5. Optional: 92mm fan on backplate for VRAM cooling
6. Fan curve: 30% at 40C - 50% at 60C - 75% at 70C - 100% at 80C

(community consensus — not in elektricM as a numbered list)

---

## 3D-Printed Fan Shrouds & Accessories

| Design | Link | Notes |
|--------|------|-------|
| ViRazY Fan Shroud (140mm + 120mm) | https://www.printables.com/model/1339540 | Intake + exhaust combo |
| Cooling Solution | https://www.printables.com/model/1385007 | Full cooling solution |
| 140mm Fan Mod (4U12G case) | https://www.printables.com/model/1674470 | For Asrock 4U12G case |
| BC-250 Scooper (fin tool) | https://www.printables.com/model/1282906 | Essential for fin work |
| BC-250 Shell Case | https://www.printables.com/model/1228207 | Simple enclosure |
| Minimal Case + Flex PSU | https://www.printables.com/model/1423572 | Compact Flex ATX build |
| BC250 All In One Frame | https://www.printables.com/model/1774445 | Holds BC-250 + PSU + power button in one open-fan frame — good for push/pull dual-fan setups (sametklou, 23/08/2026) |
| BC-250 Case (ATX PSU) | https://www.printables.com/model/1553599 | For standard ATX PSUs |
| BC-250 Sleeve Adapter | https://github.com/onemorecap/bc-250-sleeve-adapter | 120mm fan adapter. Listed in elektricM cooling.md |
| BC-250 Custom Case | https://github.com/isaacalvex/BC-250-Custom-Case | Alternative enclosure. Listed in elektricM cooling.md |

GitHub URLs verified present in elektricM cooling.md (Popular Designs section).

> **Note on Printables links:** community-cited, but all returned transport errors during the Aug 2026 link audit (only the All In One Frame, added 02/09/2026, is newer). If a link is dead, search the creator's Printables profile or the [Printables BC-250 search](https://www.printables.com/search/models?q=BC-250), and report broken links via issue.

---

## VRAM Cooling - Don't Forget the Back!

The GDDR6 memory chips sit on the **back of the board** and have **no temperature sensor**. Overheating causes:
- Pixel artifacts during gaming
- System crashes after 30-60 minutes
- Instability at high settings

Source: elektricM cooling.md (Backplate VRAM Cooling Solutions, Memory Thermal Pad Replacement)

**Solutions:**
1. Apply 2mm thermal pads to backplate VRAM chips (elektricM cooling.md: "Apply 2mm thermal pads directly on backplate VRAM chips")
2. Ensure case has positive airflow over backplate (elektricM cooling.md: Rear Case Airflow)
3. Mount a small fan (80mm) blowing directly on backplate (elektricM cooling.md: Secondary Fan 80mm)
4. Attach aluminum heatsink plate to back of board (elektricM cooling.md: "Attach aluminum heatsink or plate if available")

### Heatsink-to-PCB Thermal Pads

iamdarkyoshi (17 Mar 2026) tested adding thermal pads between the heatsink and PCB directly behind individual GDDR6 memory ICs. The left-side ICs (with pads installed) were visibly cooler than the right-side ones (stock, without pads). This helps conduct heat from the memory chips through the PCB and into the heatsink.

**How to do it:** Reuse extra pad material from the backplate pads, squish it slightly to make it thick enough to contact both surfaces. The target thickness is "just barely thicker than the thermal pads used on the back." iamdarkyoshi recommends scrunching the stock backplate pad material to make it narrower and slightly thicker.

**Note:** Not all heatsinks have markings for these additional pad positions. iamdarkyoshi's second board had silkscreened marker positions; the first did not.

**Key takeaway:** Front cooling alone isn't enough. Pay attention to the back.

Sources: elektricM cooling.md (Backplate VRAM Cooling Solutions), iamdarkyoshi (17 Mar 2026)

**Oct 2026 quantified results:**
- **Pads bridging VRAM → CPU heatsink:** "Down from ~75C to 60C idle, and down from ~95C to ~82C loaded" by adding thermal path from the rear VRAM chips into the CPU heatsink (dan2wik, 08/10/2026, chat:23732) [confirmed: @dan2wik, 08/10/2026].
- **Warning from a failure case:** after a full 8c/40CU unlock, "PUT A HEATSINK ON THE BACK OF THE BOARD … a lot of extra heat gets dumped that way where there's only a metal plate for passive cooling" (holde, 26/09/2026) — random no-repower crashes were traced to this class of problem (eniv thread, same day).
- **Heatsink retention:** sideways/back-facing heatsinks fall off on pad adhesive alone — bolt them on or use thermal epoxy/glue (dizzey0709/caredil_bg, 08/10/2026, chat:23714-23718).
- **VRM strip heatsinks:** replacing the small individual 7×7 mm sinks with **11 mm and 14 mm wide strips** (100 mm length, AliExpress) gave "~10-15c cooler, no longer going past 100c in furmark at high voltages" — more thermal mass and heat spreading across chokes/VRMs (hexxeh, 05/10/2026, chat:19148) [confirmed: @hexxeh, 05/10/2026].
- **One long sink + a small fan beats many small sinks (hexxeh, 22–28/10/2026):** "~15c lower on VRMs in my tests to use one long one across the chokes on the right of the board", and "pointing a 60mm fan at it can reduce by a further 20c". With that setup at 1020 mV the GPU peaks at ~90 °C in games; he could not find a sink "thin enough to do this for the VRM chips themselves" [confirmed: @hexxeh, 22/10/2026]. Field check: uncooled GPU-VRM peaks near 100 °C in Furmark, "well within safety limit… too high for my liking" (caredil_bg, 28/10/2026). **Nov 2026:** full 8c/40CU unlock stable in games but VRM thermal-trips in Furmark (~100 °C after 2 min @ 1850 MHz/930 mV, 240 mm AIO on die) — fixed by **cutting the stock heatsink to reuse as a VRM cooler** (stable Furmark, VRM still 93 °C after 20 min — countto3/dan2wik, 15–17/11/2026); the ~40 A per-phase current limit is the wall (dan2wik, 15/11/2026). See [10](10-troubleshooting.md).
- **VRAM backside putty (dan2wik, 23/10/2026):** "adding thermal putty to the back side of the vram significantly improves vram temperatures, and I can even maintain ~75C" — a builder mirroring the idea with Upsiren UTP-8 also tops out "around 75". Over-applying putty is safe if APU temps stay good, but it can reduce mounting pressure; watch for an air gap forming between chips and backplate over time (brammmmmmmmm/mzk10, 23/10/2026).
- **Cooler note (AIO camp):** ThermalRight **AXP-120-X67 / AXP-90-X47** "has exactly the same mounting as my AIO solutions so it's a strait swap" (paul_lionking, 25/09/2026, project-forums/Hello guys:30); ThermalRight **MC-2** RAM cooler proposed for flanking an AIO for VRM cooling (hogermusic, 26/09/2026, thread:72) — unverified.
- **Second fan?** "second fan doesnt add _that_ much more cooling according to tests / but it doesnt hurt anything if you space them right" (hojnikb, 01/10/2026, bc250-resources/Stock Cooler Fan Performance:23-24) [confirmed: @hojnikb, 01/10/2026]. In the double-or-single thread: "it's generally a waste because of the turbulence directly over the APU" — but "a side [fan] running across the board, getting the back side too, is generally helpful" (hashtagoctothorp, 01/10/2026). Matches the earlier reddit measurement (u/HTWingNut, 05/07/2026). Counterpoint for high-TDP configs: "One fan will give you 80% of the performance, but a 8 core 40 CU BC-250 probably needs two" (holde, 26/09/2026, chat:3428 area). On fully vs. partially opening fins for a single fan: keeping flow fast over the hot center beats forcing air through every side channel — "your air velocity lowers / the coolest air is not over the hottest part / efficiency is decreased" (land_and_air, 02/10/2026; nepheel concurs, 03/10/2026) — no published measurement on the BC-250 yet (open question).

### GDDR6 Per-Chip Temperature Monitoring (Pointer)

Per-chip GDDR6 temperature monitoring is now available via SMU/UMC MR3 reading (8 chips + hotspot/average, P3.00 BIOS only) — see canonical details in [02-BIOS & Firmware → GDDR6 Per-Chip Temperature Reading via SMU/UMC (MR3)](02-bios-and-firmware.md#gddr6-per-chip-temperature-reading-via-smuumc-mr3-sep-2026) (pan_rijovich, 12/09/2026). The reading is integrated as opt-in in [BC250-Telemetry v0.3](../03-power-supply-guide.md#vrm-telemetry-via-i2c-pmbus--web-dashboard) (`--memory-temp`; punsh1734, 13/09/2026). Use it to validate backplate cooling — e.g., chip #3 can run ~10 °C above others at idle (_fanoush_, 13/09/2026); GPU at 88 °C while most RAM chips run lower is expected (dmooney65, 12/09/2026).

**Last verified: 2026-11-25**
