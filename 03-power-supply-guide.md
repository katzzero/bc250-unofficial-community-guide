# 03 — Power Supply Guide

> The BC-250 requires a quality 12V-only PSU with a PCIe 8-pin connector.
> Minimum 300W stock, 400W+ recommended for overclocking, 500W+ for max OC.

---

## PSU Requirements Summary

- **Voltage:** 12V DC only — NOT 24V
- **Minimum:** 300W on 12V rail (stock operation)
- **Recommended:** 400W+ (moderate overclocking)
- **Max OC:** 500W+ (sustained loads can exceed 420W at wall)
- **Connector:** PCIe 8-pin (6+2 pin)
- **Rail:** Single +12V rail strongly recommended
- **TDP:** 220W rated, up to 235W typical gaming, 320W+ Furmark OC
- **Real-world:** ~120W CPU+VRAM, ~230W GPU at OC load; 480W+ at wall with max OC (nexgen3d)

---

## Flex ATX PSUs (Recommended for Small Cases)

| Model | Wattage | Verdict | Price | Notes |
|-------|---------|---------|-------|-------|
| **FSP500-30AS** | 500W (396W on 12V rail) | HIGHLY RECOMMENDED (US) | ~$10-22 + shipping (eBay) | 80+ Platinum, single +12V rail. PCIe 6+2 pin. 10-pin needs PS_ON bridged to GND. eBay shipping varies outside US. Caveats (gennro): only 396W on 12V rail, known coil whine at no-load, can fail under sustained high draw (reported killed at 350W+ sustained). One unit cooked at 1160mV/2400MHz (nexgen3d). US-only best deal. |
| **Metalfish Flex 500W** | 500W | Best non-US Flex (stock 24 CU only) | ~$37-80 (AliExpress) | 80+ Gold, modular. More efficient than generic cheap PSUs (~63W idle vs 79-84W generic). Build quality rivals Corsair. Stock 40mm fan is loud — replace with 24V GDStime dual ball bearing for quieter operation. Fan may lock up in off position requiring PWR_ON cycle (nexgen3d). **⚠️ Not safe for 40 CU** — melted under sustained 40 CU loads (.strykur, May 2026). For 40 CU, use FSP500 or dual-connector setup instead. |
| **Enhance ENP-7660B** | 600W | High quality | ~$50-80 | Premium build, more headroom. |
| **Apevia ITX-PFC500W** | 500W | Budget | ~$50 | Fully modular. Fan may not spin properly under load. |
| **Apevia ITX-PFC400W** | 400W | Budget | ~$35-45 | Amazon B0CWN49V13. Fully modular, 1U/Flex ATX. |
| **Apevia TFX-PFC500W** | 500W | Works | ~$60 | TFX form factor, 80mm fan, fixed cables. |
| **Silverstone Flex ATX** | Various | Works | Varies | Well-regarded, various models. |

**Dec 2026 note:** an FSP FlexGuru (~130 EUR) replaced a TF Skywind that caused random shutdowns; no problems under stress with 8 cores + 40 CU unlocked (@kentsfield, 15/12/2026).

### Problematic PSUs

| Model | Issue |
|-------|-------|
| No-brand AliExpress "flex" PSUs (unbranded; blue/gold/yellow/white/red labels) | ⚠️ Irregular 12 V rail — reported to **fry the microfit protection circuit (J2000/J2001)** or make a **custom BIOS flash fail**. If you already own one: use a **single 6-pin only**, do **not** use a microfit adapter, and do **not** flash a custom BIOS (the board's power-profile changes are not tolerated). Some sellers rebrand these as "Enhanced". (u/SomePuddingForYou + u/a_tiger_in_the_woods, 30/10/2026, reddit) |
| Dell D220P-01 / D250AD-00 | 220W/250W insufficient — "cut out or even break" under gaming load |
| Metalfish Flex 600W (BD650M) | Protection circuit prevents boot with PCIe 8-pin only |
| Any 24V PSU | BC-250 requires 12V — will not work |
| Mean Well GST280A24-C6P | Wrong voltage (24V) |
| Dell DA-2 | 220W — insufficient for stock operation, but can run 40 CU undervolted at ~1700 MHz (hoodyracoon, May 2026). Not recommended for daily use. |
| Generic no-name Flex PSUs | Hit OCP at ~420W at wall; very inefficient (79-84W idle vs 63W Metalfish); built like "garbage" internally (nexgen3d). Sold under 20+ different word-salad names. Avoid. |
| AliExpress "350W" flex (item `1005009193510613`) | Failed catastrophically after one hour of BC-250 stress testing: "with a big flash and loud bang, the magic smoke appeared" — the board survived. Owner's rule of thumb afterwards: "to be safe, half the advertised wattage" (tiktak6359, 24/10/2026) [confirmed: @tiktak6359, 24/10/2026]. |

---

## Server PSUs (with Breakout Board)

Server PSUs offer excellent value but require a breakout board (~$10-20) and wiring. They are extremely loud — suitable for rack/garage only.

| Model | Wattage | Verdict | Price | Notes |
|-------|---------|---------|-------|-------|
| **HP DPS-800GB** | 800W | Works | Cheap (secondhand) | Very loud, requires breakout board |
| **Delta DPS-750RB** | 750W | Works | Cheap (secondhand) | Very loud |
| **Sony PS3 PSU (fat, ADP-300ER class)** | ~382W (12 V / 32 A) | ✅ Works | Salvage | "Got PSU from a dead PS3 Fat… and it works great" at 40 CU 1700 MHz + 8c @ 3850 MHz; add a small fan, it runs warm (u/Thanousin, 15/12/2026, reddit) |
| **HPE HSTNS-PL14** | 460W | Works | Cheap (secondhand) | "I have an HSTNS PL14 (460W) and it works fine on my side so far" (.strongpotato, 25/09/2026). **Buy the PL14 (common slot), not the PC40** — PC40 uses the flex-slot connector typical breakouts don't support, and lacks a documented 12VSB rail (serverror/snoop05/_fanoush_, 25–26/09/2026) |
| **HPE HSTNS-PC40** | 500W | ⚠️ Flex-slot — avoid | Cheap | "People lament buying flex slot without realizing the difference and then not being able to use typical resources… unless you have a really good reason, get the PL14" (serverror, 25/09/2026) |
| **Dell D750E-S7 (Titanium)** | 750W | ❌ Does NOT work standalone | Dirt cheap | Needs more than PS_ON+PS_KILL low: greens for ~10 s then kills outputs and blinks amber, even with the BC-250 as load — "requires some advanced 'OK' signal from the actual server" (two units behave identically) (hecto_77113, 28/09/2026) [confirmed: @hecto_77113, 28/09/2026]. HP 750 W works fine as the practical substitute (same user) |
| **Bitmain APW3++** | ~2000W | Works | Cheap (secondhand) | 220W idle draw! Not recommended for single board |

### Breakout Board Sources

| Board | Price | Link |
|-------|-------|------|
| Alkly Designs V2.1 | ~$20 | https://alklydesigns.com |
| AliExpress generic | ~$5-10 | Search `1005002523558890` |
| KCORES CSPS-to-ATX | DIY | GitHub KCORES/KCORES-CSPS-to-ATX-Converter |
| Amazon JMT Board | ~$15 | Amazon B0CTCLV6Y1 |

**Dec 2026:** HP 720478-B21 (HPE 500W) units were sourced for ~30 EUR plus ~15 EUR in cables (@cont1nuity, 15/12/2026); Dell E750E-S0 units are cheap, easy to start and include PMBus monitoring (@lean.png, 15/12/2026).

**Nov 2026 budget note:** the FSP500-30AS that used to go for ~$15 now trades at **$70–90**, so builders are falling back to used **HP 460 W server PSUs** (often <$15 shipped) + slot-matched breakout boards — "you can get some really good options for cheap this route" (u/Throwawayjae, 17/11/2026, reddit). Wiring seen in the wild: **18 AWG for both PCIe and Micro-Fit**, soldered directly to the PSU (Micro-Fit 12 V top, PCIe 12 V bottom — 3 of 4 on the bottom row; u/Ohgodwhatdididonow, 16/11/2026, reddit); one builder crimps his own harness "so I get the exact length I need while keeping costs down" (u/Ohgodwhatdididonow, 16/11/2026, reddit). Alternatives named in the same thread: **MONTECH Century II 550W** ATX 3.1 (quiet, microfits soldered to cut cables, Mouser 44769-0802 mating housing — u/cumminsrover, 17/11/2026, reddit), **Mean Well LRS-350-12** (~$20, "good budget option if you don't mind the limitations" — u/bitcraft, 16/11/2026, reddit), **FSP Dagger 500 W SFX** (~$59 fully modular, u/LeopardHalit, 16/11/2026, reddit). 8c/40CU at stock clocks is stable on an LOP-300-12; 3.8 GHz CPU black-screens under load on it — likely the PSU wall (u/Leeeeeeeem, 20/11/2026, reddit; disputed as silicon lottery by u/Step1Mark).

---

## Mean Well / Open Frame PSUs

The Mean Well LOP series has become the community's preferred PSU for custom case builds. They share the same 5" x 3" footprint (127mm x 76mm) for LOP-400/500/600, are ~95% efficient, medical-grade, and more compact than any Flex ATX unit.

| Model | Output | Verdict | Price | Dimensions | Notes |
|-------|--------|---------|-------|------------|-------|
| **Mean Well LOP-300-12** | 12V @ 25A (300W) | Entry level | ~$40 | 101.6 x 50.8 x 25.4 mm | 92.5% eff, fanless at 180W. Becoming underpowered for OC builds — "LOP-300 isn't really going to cut it" (nexgen3d). Now considered entry-level only. |
| **Mean Well LOP-400-12** | 12V @ 33.3A (400W) | RECOMMENDED | ~$65 | 127 x 76.2 x 27.5 mm | 94% eff, 250W convection / 400W with 23CFM fan. 150% peak @ 3s. "Perfect for most of you" running 4000MHz/2400MHz (nexgen3d). Best balance of cost/power. |
| **Mean Well LOP-500-12** | 12V @ 41.6A (500W) | For max OC | ~$78 | 127 x 76.2 x 30.5 mm | 93.5% eff, 320W convection / 500W with fan. Recommended if pushing maximum overclocks. |
| **Mean Well LOP-600-12** | 12V @ 50A (600W) | Top end | ~$84 | 127 x 76.2 x 35 mm | 93% eff, 400W convection / 600W with fan. Most efficient PSU nexgen3d has tested — beats Metalfish and Silverstone SFX 80+ Platinum. 65W idle with full system (pump, fans, RGB). |
| **LRS350-12** | 350W | Budget | ~$25 | Standard | Needs fan mod. |

**LOP series common features:**
- Input: 80-264VAC with active PFC
- No-load power < 0.5W
- Medical-grade (2 x MOPP), ITE, Household, Industrial certifications
- -40 to +80°C operating range
- Built-in 12V/0.5A auxiliary output for external fan
- Built-in remote sense (LOP-400/500/600)
- Output via M3 screw terminals — use yellow automotive loop crimps
- No PS_ON signal — always live when AC is connected
- Requires 23CFM fan for full rated output; convection rating is ~60-65% of max

**Real-world efficiency comparison (nexgen3d, Feb 2026):**
- LOP-600: 65W idle (with pump + 3 fans + RGB + Commander)
- Metalfish 500W: 63W idle (similar)
- Generic no-name Flex: 79-84W idle
- At load, LOP is more efficient than Metalfish and Silverstone SFX 80+ Platinum

**Selection guide:**
- **Stock / light OC:** LOP-300 (under 300W at wall)
- **Moderate OC (4000MHz/2400MHz):** LOP-400
- **Heavy OC (4200MHz/2475MHz+):** LOP-500
- **Maximum OC + headroom:** LOP-600

> LED/Industrial 12V PSUs are NOT recommended — unreliable ripple current and variable quality.

---

## Standard ATX PSUs

Any quality ATX PSU works when paired with PCIe 8-pin cable:

- **Minimum:** 400W total, 20A+ on 12V rail (240W+)
- **Efficiency:** 80 Plus Bronze or better recommended
- **Use existing:** Spare ATX PSU works fine with standard PCIe 8-pin cable

| Model | Verdict |
|-------|---------|
| Corsair SF600 / SF750 | Works — SFX quality |
| Corsair RM750e / RM750x | Works — Standard ATX |
| Any 400W+ ATX PSU | Works |

---

## Wiring and Connectors

### 12V Rail Quality and Connector Loading (Sep–Oct 2026 field measurements)

| Item | Number | Source |
|------|--------|--------|
| 12V rail in-spec window | 11.40–12.60 V; "10.9v on 12v rail is too low" — check PSU/cables | (hackerknownascbps, 25/09/2026, chat:970) [confirmed: @hackerknownascbps, 25/09/2026] |
| Undervolt tolerance | board stayed stable down to ~9 V at the board **under load**; boots and idles down to ~7.6 V — "VRMs just step down everything anyway" | (dan2wik, 03/10/2026, chat:15825-15829) |
| VRM efficiency sweet spot | ~12.8–13.2 V input — reduces current through the 12V connector | (dan2wik, 03/10/2026, chat:15833) |
| PCIe 8-pin connector thermal reality | rated 150 W; "safely push up to 200w without seeing much on the thermal camera. Above 250w, it starts to get unmistakably warm" | (dan2wik, 07/10/2026, chat:22558) [confirmed: @dan2wik, 07/10/2026] |
| Single-connector load | up to 280 W can pass through the single PCIe connector because the whole board is powered from it; boards can pull over 300 W | (@dominic61, 18/12/2026, chat:4934) |
| Operational voltage ceiling | board stays operational up to 14.8 V; above that the VRM over-voltage trip fires (so in principle it could run from a car's 12 V) | (@dan2wik, 18/12/2026, chat:5355) |
| Melting risk is real | right-angle 8-pin connector melted after sustained near-300 W ("guess pushing almost 300W for a good while long did the trick" — hojnikb, 03/10/2026, chat:15760); another user found a right-angle 8-pin "won't boot it does not deliver enough power" (aaron6043, 28/09/2026, chat:6621); mitigations: micro-fit supplemental connectors ("don't wanna burn down my house just yet" — chokunplayz, 03/10/2026) or solder directly to the board (_wesk, 03/10/2026) | see [02 → PSU adapters] and the micro-fit thread in 11 |
| Wall draw — gaming | typically 240–250 W (OC configs); "Furmark is a major outlier, full blast in gaming it's generally only around 250w" (_wesk, 03/10/2026, chat:15910) | |
| Wall draw — worst case | "When I execute furmark it takes up to 350w (40CU @2000 + 8Cores @1800)" (alchemy07011976, 06/10/2026, chat:19768) | |
| Idle floor | GDDR6 draws ~25–35 W constantly — no dynamic clock switching on this board (dan2wik, 06/10/2026); memory P-state 3→0 halves idle (~60 W → ~30 W) at a bandwidth cost — see [06 → SMU Performance Profile Tuning](06-gpu-governor.md#smu-performance-profile-tuning-power-savings); 46 W idle achieved via low-end governor config (irium.io, 08/10/2026, Idle Power Draw:8-12); 66 W per board with the SMU governor plus a 50 MHz GPU idle clock (cyberfrank1990, 27/10/2026, BIOS modding:839) — the spread is mostly PSU light-load efficiency and fan/pump overhead | |

### J1000 — PCIe 8-pin (6+2 pin) Pinout

```
[ GND GND GND GND ]
[ GND 12V 12V 12V ]
```

8-pin is preferred for OC loads. 6-pin works for most setups (missing pins are sense/ground).

### FSP500-30AS 10-Pin Pinout

```
_________Latch__________
  3.3V   GND   PS_ON  GND   GND
  3.3V   GND   5VSB   12V   12V
________________________
```

| Pin | Signal | Wire Color | Notes |
|-----|--------|------------|-------|
| 1 | 3.3V | Orange | |
| 2 | GND | Black | |
| 3 | PS_ON | Green | Short to GND to power on |
| 4 | GND | Black | |
| 5 | GND | Black | |
| 6 | 3.3V | Orange | |
| 7 | GND | Black | |
| 8 | 5VSB | Purple | Standby power |
| 9 | 12V | Yellow | Main power |
| 10 | 12V | Yellow | Main power |

### Generic Power-On Methods

**Auto Power-On (default):** Board starts when 12V is applied. Set AUTO_PWRON1 jumper (pins 1-2).

**Power Button (soldering required):** Solder wires to onboard button, connect to momentary switch.

**ATX PSU Control:** Short PS_ON (pin 16, green) to GND for always-on, or wire external switch.

### Cable Safety — Wire Gauge (AWG)

| AWG | Verdict | Max Current (~) | Notes |
|-----|---------|-----------------|-------|
| **12-14 AWG** | Oversized | 20-35A | Too rigid, overkill for BC-250 |
| **16 AWG** | **RECOMMENDED MINIMUM** | 13A | Safest choice for any configuration |
| **18 AWG** | Risky | 9.5A | Works for stock/light OC, but melted in Furmark under 1 min (capt.cat_13) |
| **20-22 AWG** | **DANGER — DO NOT USE** | 5-7A | Will melt under BC-250 load |

- Use **silicone wire** (handles high temperatures), **NEVER PVC/nylon** (melts)
- Avoid **CCA** (Copper-Clad Aluminum) and steel cables — some cheap PSUs (Apevia) use steel
- Be wary of Chinese cables that fake AWG (painted copper or iron)
- Verify the wire is **pure copper** before using
- Magnet test your cables: shibly_91236's Thermaltake TR2 S 550 PCIe cable ran "slightly hot" under benchmark load — the magnet test showed it is likely steel wire, not copper (17/08/2026)
- Do NOT use SATA-to-PCIe adapters — fire hazard (SATA is rated 54W, board draws 235W)
- Do NOT use cheap 6-pin to 8-pin PCIe adapters for power delivery — they will melt
- Avoid Apevia PSUs — reports of steel wires in cables (essdee4336)
- **Metalfish PSUs** also reported to melt under 40 CU loads (.strykur, May 2026)
- The FSP500-30AS cables are high quality and rarely an issue (astrocast, essdee4336)
- **325W from wall** at 2000 MHz / 40 CU in Furmark VK; ~200W during gaming (hecto_77113, May 2026)
- **Single 8-pin safe limit:** ~260W from wall during gaming (dznuts, May 2026). Using 2 connectors (8-pin + Micro-Fit) is safer for 40 CU.
- fforduck warns: 250W+ on single 8-pin at 40 CU significantly increases melting risk.
- **At-wall consumption examples (nexgen3d, 2026):** ~120W CPU/VRAM + ~230W GPU at OC load; total can exceed 420W with Furmark VK + CPU stress, up to 480W+ with Metalfish PSU. LOP-600 measured 65W idle (pump + 3 fans + Commander + RGB).

### Onboard Micro-Fit Power Mod

The BC-250 has proprietary onboard Micro-Fit 3.0 power ports (`J2000` and `J2001`) that can supplement the PCIe connector. These provide additional power delivery paths to the board, reducing load on the PCIe 8-pin cable. Old Lamer (YouTube) demonstrated using them as alternate power delivery to avoid melted cables.

**Micro-Fit → XT30/XT60 conversions (Dec 2026):** two builders replaced the Micro-Fit connectors outright — one desoldered a Micro-Fit and wired two XT30s (30 A rated each; wires are the real limit), the other swapped to a single XT60, "easily enough alone to deliver all the power the board needs" (u/Mr_N4b0, u/Single-Order-8851, 05/12/2026, reddit). Connectors feel fragile the way they were mounted — epoxy or board-direct mounting recommended. (Advanced mod — desoldering required.)

**Important context:** The boards were originally designed to be powered through these Micro-Fit connectors in the mining chassis. The PCIe 8-pin was NOT the primary power path in original use — it was added for repurposing (keroppl_wizard, Jul 2026). Running 40 CU + CPU OC through a single PCIe 8-pin means the connector carries far more current than ever intended.

**Connector Selection Guide:**

| Setup | Power Connectors | Safe For | Notes |
|-------|-----------------|----------|-------|
| **Single 8-pin** | PCIe 8-pin only | Stock 24 CU, light gaming (~200W from wall) | Minimum. Risky at 40 CU or heavy OC. |
| **8-pin + Micro-Fit** | PCIe 8-pin + 1 Micro-Fit | 40 CU daily, gaming (~260W from wall) | Recommended daily setup (dznuts: "two is fine"). Safer but not foolproof. |
| **8-pin + 2 Micro-Fit** | PCIe 8-pin + both J2000 + J2001 | 40 CU OC, Furmark (~325W+ from wall) | Maximum safety. "If you try to run it through the single PCI-E cable, it'll fry" (discombobulateddunce). |
| **2 Micro-Fit only** | Both J2000 + J2001, no PCIe 8-pin | Experimental | Alternative path. Less tested. |

**Micro-Fit safety notes:**
- Connectors held by friction alone — a securing bracket is recommended (astrocast)
- Wire only the middle two pins on both rows to prevent damage if connectors are swapped (cyrixblack)
- Use 16 AWG minimum silicone wire for Micro-Fit connections
- Cable plugs: most community builds use **6 pins per plug**; 4-pin-per-plug cables also exist — likely keyed that way "to prevent accidentally reversing" (jechtzero, 06/10/2026). "More cables means less heat and power centralized" — supplemental micro-fits run alongside the PCIe 8-pin, not instead (jechtzero, 06/10/2026) [confirmed: @jechtzero, 06/10/2026].
- ⚠️ **MODDIY replacement cables are EPS (4+4, "CPU"), not PCIe 6+2** — "PCIE and EPS are opposite, one had 12v at the top, the other on the bottom"; verify the pin layout before plugging in (hashtagoctothorp, 01/10/2026) [confirmed: @hashtagoctothorp, 01/10/2026].
- Community PCB adapter: [ded811/BC250-Power-Adapter](https://github.com/ded811/BC250-Power-Adapter) — adapts J2000/J2001 to standard PCIe 8-pin + EPS 8-pin headers (UNTESTED, waiting for fab boards)

essdee4336 tested the Micro-Fit mod: "it did seem to help slightly."

---

## ATX Power Control Community Projects

### Plug-and-Play Adapter

**BC250 ATX PSU Control Adapter** (pilimmm / mosfet.party) — Commercial add-on board for FSP500 10-pin that handles PS_ON automatically. No soldering for basic use. Press button to boot, OS shutdown turns PSU off. Optional isolated button output for BC250's internal power button. Also available as 24-pin ATX edition with pre-wired 16mm backlit power button. FSP500 and ATX versions ship with all connection cables.
*Website: [mosfet.party](https://mosfet.party) | Discord project-forums, March 2026.*

**Keep-alive behavior (Oct 2026):** the button is momentary — the board/PSU needs a held-low PS_ON signal; wired without the keep-alive the PSU "starts but 3-5 seconds later it turns off … it needs a signal to keep the power on" (chubbywubbypr / hashtagoctothorp, 07/10/2026) [confirmed: @hashtagoctothorp, 07/10/2026]. DIY equivalent: PS_ON is pulled to 5V — an ESP32 GPIO driving it directly "will tolerate that for an undefined amount of time before you burn GPIO"; use an opto-coupler or MOSFET with a 3.3 V clamp (serverror, 28/09/2026, bc250-resources/ATX Power Supply Control:43). For remote/console-style power control see [loddio/bc250-pico-power-bridge](https://github.com/loddio/bc250-pico-power-bridge) in [11](11-community-and-resources.md) (DualSense wake via Pi Pico 2 W, 09/10/2026).

### ESP32 Controller Wake Projects

These projects use an ESP32 microcontroller to detect a Bluetooth controller powering on and pulse the BC-250's power button to boot the system. The controller connects directly to the PC's OS after boot — the ESP32 only handles the wake signal.

**BC-250 Remote PSU Controller** (wisserbasser / PetteriLah) — ESP32 with Bluepad32 library. PS5 DualSense wake via BLE. Web interface for configuration. MAC address lock so only your controller can start the machine. When the BC-250 is on, the ESP32's Bluetooth turns off. Requires LOP PSU (not ATX). Momentary press = power on, hold 5s = force off. OS shutdown puts PSU in standby.
*GitHub: [PetteriLah/BC-250-PC-Remote-Control](https://github.com/PetteriLah/BC-250-PC-Remote-Control) | Discord: 142 messages across project-forums threads, most active controller wake project.*

**ESP32-BC250-LOP_PSU-PowerON-Xbox** (.dexik / dexikdex) — ESP32_Relay X2 board with passive BLE scanning for Xbox Series X/S controllers (or any BLE controller). Does not hijack the gamepad connection — listens to BLE broadcasts and triggers the power relay. Features: sniper pairing mode (point-blank, -45 dBm RSSI threshold), hardware MAC blacklist, zombie-wake protection (60s deaf period after OS shutdown), LED and 12V peripheral power sync. Also supports DualSense via separate sketch. Requires LOP PSU.
*GitHub: [dexikdex/ESP32-BC250-LOP_PSU-PowerON-Xbox](https://github.com/dexikdex/ESP32-BC250-LOP_PSU-PowerON-Xbox) | Discord project-forums, June 2026.*

**BC250 ESP32 Power Switch** (Thunkar) — ESP32-C3 firmware for ATX PSU control via PS_ON# line. Push-button power (tap on, hold 5s force off), boot watchdog (releases PSU if board does not come up in 10s), optional BLE controller wake for bound controllers (e.g. 8BitDo), WiFi setup portal for configuring the bound controller from a phone without reflashing. Powered from ATX 5V standby. Reads board power state from TPMS1 pin 9.
*GitHub: [Thunkar/bc250-esp32-switch](https://github.com/Thunkar/bc250-esp32-switch) | Discord project-forums.*

**ESP32C3-ATX-Blynk** (math.p / 1mathp) — ESP32-C3 remote power-on for the BC-250 controlled through the Blynk app, works from outside the local network. Author notes Wake-on-LAN should also be possible with a network cable. Early project — no controller-wake integration yet.
*GitHub: [1mathp/ESP32C3-ATX-Blynk](https://github.com/1mathp/ESP32C3-ATX-Blynk) | Discord bc250-chat, 22/08/2026.*

### Pi Pico Controller Wake Projects

**BT Dongle with PC Wake** (huzhekun / victorhu) — Pi Pico 2W used as a USB Bluetooth dongle that also wakes the PC. When the board is off, the Pico stops being a dongle and listens for Bluetooth connections. If it sees a connection attempt from a paired controller, it pulses the power button to boot the PC and returns to dongle mode. Requires ATX power control mod (IAMDarkyoshi) and soldering to power button + LED leads. Linux only (emulates HCI dongle). Early stage — creator noted "a lot of jank" with full dongle emulation.
*GitHub: [huzhekun/bt-dongle-with-pc-wake](https://github.com/huzhekun/bt-dongle-with-pc-wake) | Discord project-forums, July 2026.*

**DS5Dongle** (awalol) — Pico2W as a wireless DualSense bridge. Controller pairs to Pico over Bluetooth, Pico plugs into PC via USB. Supports HD haptics, headset audio (controller speaker + 3.5mm jack), microphone input. BOOTSEL button for pairing management (short press = pair/switch, double click = reboot, triple click = bootloader, long press = forget all). Runs at stock 150 MHz. Wake from sleep is a secondary feature — controller reconnecting to the bridge can wake the PC.
*GitHub: [awalol/DS5Dongle](https://github.com/awalol/DS5Dongle)*

**DS5_Bridge** (djanice1980, fork of SundayMoments) — Linux/CachyOS port of DS5 Bridge. Pico 2W DualSense bridge with native Linux companion app (PipeWire audio, audio-driven haptics, libusb device access, uinput chord injection, CachyOS/Arch packaging). Supports DualSense and DualSense Edge. USB wakeup configured automatically by the companion. Same BOOTSEL control scheme as DS5Dongle.
*GitHub: [djanice1980/DS5_Bridge](https://github.com/djanice1980/DS5_Bridge) | Upstream: [SundayMoments/DS5_Bridge](https://github.com/SundayMoments/DS5_Bridge)*

### Other

**Xbox 360 Controller Wake** (az4521) — Independent implementation for Xbox 360 controllers. Mentioned in Discord project-forums (July 2026) but no public repository available.

---

## ATX Power Control Mod (Advanced)

By iamdarkyoshi: Allows full ATX PSU standby and sleep/wake support.

**Wire gauge specs (iamdarkyoshi, May 2026):**
- Purple (5V standby): spec for 3A max. Testing never exceeded ~2A even with USB-powered monitor.
- Green (PSON) and Grey (PWRGOOD): logic-level signals, few milliamps, any thin wire acceptable.
- Ground return path via main EPS12V ground wires -- no extra ground wire needed.
- 5V standby current drops to ~500mA when powered on (BC250 reroutes main 5V to USB ports).

1. Remove surface-mount inductor (internal 12V-to-5V standby converter)
2. Solder three wires: Violet (5VSB) to inductor pad, Green (PS_ON), Grey (Power Good optional)
3. Connect to matching ATX PSU colors

---

## VRM Telemetry via I2C (PMBus) + Web Dashboard

By punsh1734. Monitor per-rail VRM/PMIC voltage, current, power and temperature in real time with a live web dashboard, plus a small 2-wire hardware mod.

- **Software:** [onlinermm/BC250-Telemetry](https://github.com/onlinermm/BC250-Telemetry) — telemetry daemon + bundled web server. Merges hardware (PMBus over I2C) and software (hwmon/sysfs: die temps, clocks, PPT, fan RPM) into one JSON snapshot every ~700 ms, written to `/run/apu_telemetry.json`. Two dashboard variants: `/` (classic HUD) and `/v2/` (animated board diagram), served on port 8090. Runs on Bazzite, SteamOS and CachyOS from the same binary.
  - Install: `sudo ./install.sh` (compiles daemon, sets up the `nct6683` fan-controller module, installs both systemd units; `--dashboard=v2` to skip the prompt). If the I2C bus isn't found it logs and retries every ~10 s while still serving everything that doesn't depend on I2C.
  - The VRM chip is an **Intersil ISL69247 PMBus controller at address `0x60`**, read via the kernel's built-in i2c-dev support — no custom hardware, no extra chips. The bus number isn't fixed, so the daemon scans `/dev/i2c-*` to find it.
- **Hardware mod (required):** `I2C_HEADER1` and `TPMS1` are **not connected to each other on the board** — you must bridge them with two jumper wires. **SCL → TPMS1 pin 4 (`SMB_CLK_MAIN`), SDA → TPMS1 pin 6 (`SMB_DATA_MAIN`)**. No separate GND jumper needed. ⚠️ Wiring on a bare PCB with power disconnected; double-check pinouts before powering back on.
  - 📌 Note: the community hardware docs on elektricm were **wrong about this pinout** (SDA/SCL swapped and/or mislabeled) — punsh1734 fixed the correct mapping while developing the mod (Aug 2026). Use the header table in [hardware.md](https://github.com/onlinermm/BC250-Telemetry/blob/main/hardware.md), not the old pinout doc.
- **Practical use (Aug 2026):** lets you see per-rail VRM power draw and temps while tuning GPU overclocks — punsh1734 found **1900 MHz to be the GPU sweet spot** for balancing temperature vs power. Once the 8-core CPU unlock is active, VRM monitoring is especially useful for re-tuning (see [02-bios-and-firmware.md](02-bios-and-firmware.md)).
- **PSU sag diagnosis (alexxxor_, 23/08/2026):** after checking voltages with the dashboard, he found his PSU sagging to **11.6 V under a ~200 W load** — the OC limits he blamed on "bad silicon" were actually PSU voltage sag, not VRM limits ("I'd just assumed I was a victim of bad silicon... it's the PSU that is the issue"). A concrete example of why per-rail telemetry matters before blaming the board.
- **Update v0.2.0 (06/09/2026):** **FAULt/WARN badges** lit when the PMIC itself latches an over-current or over-temperature bit on CPU/GPU; **CoolerControl file sensors** and **MangoHud** support for VRM temps and per-rail power (thanks to @DemolQ); **v2 dashboard** selectable chart window (30s / 1m / 2m) and board illustration redrawn to real BC-250 dimensions (thanks to @tri3gubki-ops) (punsh1734, 06/09/2026) [confirmed: @punsh1734, 06/09/2026]. VRM temps can reach **120 °C in Furmark** when pushed (seb.gauge, 02/09/2026) — depending on MOSFET spec, 100–120 °C can be within safe spec (hojnikb, 02/09/2026).
- **Update v0.3 (13–14/09/2026):** adds **GDDR6 per-chip memory temperature** (8 chips + hotspot/average) from [pan-Rijovich/bc250-memory-temperature](../02-bios-and-firmware.md#gddr6-per-chip-temperature-reading-via-smuumc-mr3-sep-2026) — shows in both dashboards, MangoHud, and CoolerControl file sensors for fan curves. Opt-in: `sudo ./install.sh --memory-temp` (only on **P3.00 BIOS**, patched at boot; if not on P3.00, do not enable — nothing else changes). Credit to @pan_Rijovich (punsh1734, 13/09/2026) [confirmed: @punsh1734, 13/09/2026]. GDDR6 temps do **not** come from I2C — GDDR6 has no I2C interface (perubb/pan_rijovich, 14/09/2026). Dev branch: [onlinermm/BC250-Telemetry/tree/dev](https://github.com/onlinermm/BC250-Telemetry/tree/dev) (punsh1734, 05/09/2026); also listed as [primus192/BC250-Telemetry](https://github.com/primus192/BC250-Telemetry) (perubb, 04/09/2026).
- **CoolerControl tip:** expose VRM fan as optional VRM fan in CoolerControl (perubb, 03/09/2026).
- **Oct 2026 — lighter alternative: Hexxeh DKMS hwmon modules.** [Hexxeh/bc250-vrm-dkms](https://github.com/Hexxeh/bc250-vrm-dkms) exposes VRM rail temps/power and [Hexxeh/bc250-memory-dkms](https://github.com/Hexxeh/bc250-memory-dkms) exposes GDDR6 temps directly to `sensors` (VRAM Hotspot/Average/Chip 0-7, VIN, CPU/GPU rail voltages, per-VRM temps and power) — auto-updates via DKMS, no web dashboard; the VRAM module requires an SMU-unlocked BIOS (hexxeh, 28/09–02/10/2026) [confirmed: @hexxeh, 01/10/2026]. First field reading: VRAM hotspot +50.0 °C / avg +44.8 °C under light load (filippor, 02/10/2026). Why external wiring is still needed for PMBus telemetry: "the bus the vrms talk on is a separate one from the bus the fch is on (the latter is what is accessible in linux)" (big_trov, 05/10/2026). VRM hardware thermal limits: NTC trip ≈ 119 °C / release ≈ 116.5 °C; over-current limits per rail (4×/2× ISL99360) — full table in [02 → VRM / Power-Limit Constraints](02-bios-and-firmware.md#vrm--power-limit-constraints-oct-2026).

---

## Purchase Links

| Item | Source | Link/ASIN |
|------|--------|-----------|
| FSP500-30AS | eBay | Search 389522369783 |
| FSP500 10-pin connector | DigiKey | 0469931011 |
| Mean Well LOP-300-12 | DigiKey / Mouser | LOP-300-12 |
| Mean Well LOP-400-12 | Mouser / DigiKey | LOP-400-12 (~$65) |
| Mean Well LOP-500-12 | Mouser / DigiKey / TRC | LOP-500-12 (~$78) |
| Mean Well LOP-600-12 | Mouser / DigiKey / TRC | LOP-600-12 (~$84) |
| Arctic P12 Pro 5-pack | Amazon | B0DJDDCG4M |
| Apevia ITX-PFC400W | Amazon | B0CWN49V13 |
| Apevia TFX-PFC500W | Amazon | B0CWNDFKHF |
| HP Breakout Board | Alkly Designs | alklydesigns.com |

---

*Sources: elektricM/amd-bc250-docs hardware/power.md (primary), FSP spec sheets (80+ Platinum verified), Mean Well official specs (LOP-400/500/600 datasheets), Discord community (nexgen3d, gennro, essdee4336, big_trov, dznuts, hecto_77113, capt.cat_13, astrocast, cyrixblack, fforduck, .strykur, wisserbasser, .dexik, _nk10, leafjerky, greatapo, pilimmm, victorhu, huzhekun, az4521, djanice1980, awalol, Thunkar, punsh1734, perubb, seb.gauge, hojnikb, pan_rijovich). Discord sources verified from export files Jan-Sep 2026.*

**Last verified: 2026-12-21**
