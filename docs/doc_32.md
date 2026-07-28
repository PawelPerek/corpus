# Manifest #32 — Zenith Mainboard & Router Fabric Textual Schematic

**Document class:** Schematic / board description. **Generation:** G7 (Halcyon Zenith, codename Polaris, launch 2006). **Board:** ZEN-MB Rev D (launch production). **Authority:** subordinate to the Canon Bible Rev 1.0; all part numbers, clocks, capacities, and bus names herein conform to it.

---

## 1. Scope and Board Overview

This document is the textual schematic and board-description reference for the Zenith mainboard, HES designation **ZEN-MB Rev D**, a single ~290 mm × 245 mm eight-layer FR-4 motherboard carrying the dual-core Goshawk processor, the Kingfisher-4 graphics processor, the Plover-2 audio DSP, the on-die router fabric interconnect, 256 MB of GDDR, and the interfaces for the Aperture-2 optical drive, the Rookery HDD, and the HPort/4 peripheral tree.

The defining architectural fact of the Zenith board, and the fact that shapes every routing and power decision below, is that the northbridge is **gone**. On all prior Halcyon boards a discrete bus-interconnect controller sat between the CPU, memory, and GPU. On Zenith the **HMS-7364D-1400 "Goshawk"** part integrates two OoO Alpha cores, the memory controllers, and the on-die **RBox router** onto one die. **HBI/4 is no longer a board-level bus; it is the on-die router fabric.** What remains on the board are the physical GDDR channels fanning out of the die, the coherent RBox link to the GPU, and — critically for backward compatibility — a **retained external HBI/3 bridge** that decodes legacy peripheral MMIO exactly as the Meridian board did.

The layer stack, top to bottom:

- **L1 (top signal)** — component side; GDDR byte lanes group A, RBox differential pairs, HPort/USB, test points.
- **L2 (GND)** — solid reference for L1 and L3.
- **L3 (signal)** — GDDR byte lanes group B, HDD/optical control, clock distribution.
- **L4 (VDD_CORE plane)** — 1.20 V core island + split 1.15 V GPU island.
- **L5 (mixed plane)** — 1.80 V GDDR / 2.50 V I/O / 3.30 V split islands.
- **L6 (GND)** — solid reference for L5 and L7.
- **L7 (signal)** — command/address fanout, audio, low-speed control.
- **L8 (bottom signal + GND flood)** — BGA escape, Plover-2, HBI/3 bridge, connectors.

Controlled impedance targets: 50 Ω single-ended on all GDDR and HPort nets; 100 Ω differential on RBox, USB 2.0, SATA-class HDD/optical, and the coherent-clock forwarded pairs.

---

## 2. Chip Placement and Floorplan

The board is organized as three thermal-electrical zones aligned front (connector edge) to rear (heat-exhaust edge).

**U1 — HMS-7364D-1400 "Goshawk" dual-core CPU.** Center-rear of the board, the hottest and highest-pin-count part. A **1203-ball FCBGA**, 1.00 mm pitch, ~42.5 mm body over a die of ~397 mm² (0.13 µm). U1 is the routing anchor: GDDR channels exit its south and east edges, the RBox coherent link exits its west edge toward U2, and the HBI/3 legacy bridge and low-speed fabric exit its north edge. Because the memory controllers and both cores dissipate through this one package, U1 carries the primary heatsink (Section 6). The two Goshawk cores share the on-die 1.75 MB 7-way L2 ("Scache"); each core retains a 64 KB "aerie" scratchpad and the GX4 SIMD unit — none of this is visible at the board level, but the shared-L2 coherence is what the RBox link off the west edge exports to the GPU.

**U2 — HMS-V740 "Kingfisher-4" (KF4) GPU.** West of U1, oriented so its GDDR pins face the shared memory field and its RBox pins face U1. An **892-ball FCBGA**, 1.00 mm pitch. KF4 runs 8 shader pipes at ~6 Gpixel/s and ~120 M tri/s. It has **no private VRAM** on this board — the 256 MB GDDR pool is unified and KF4 reaches it two ways: directly, over its share of the 256-bit GDDR field, and coherently, over the RBox link into Goshawk's L2 domain. This dual path is the defining Zenith feature and is detailed in Sections 3 and 4.

**U10–U17 — GDDR memory field.** Eight **256 Mbit (32 M × 8) GDDR** devices, 32-bit-per-pair, arrayed in a "U" between and around U1 and U2 to keep both consumers close. Eight ×32 lanes ≈ 256-bit aggregate → **~22 GB/s**, 256 MB total. Placement is length-matched fly-by from the Goshawk controllers; see Section 4.

**U3 — HMS-A96 "Plover-2" audio DSP.** Bottom-layer-adjacent, front-left, near the A/V connector cluster. 128-voice, 96 kHz, 7.1, real-time convolution reverb, hardware AC-3 + DTS decode. **U31** is Plover-2's dedicated **4 MB ARAM** (16 Mbit ×2 or 32 Mbit ×1 SDRAM). Plover-2 hangs off the low-speed side of the fabric via the HBI/3 bridge, exactly as Plover did on Meridian, and runs Plover and Sanderling-2 compatibility microcode banks for back-compat audio.

**U4 — HBI/3 legacy bridge ASIC (HMS-B73).** North of U1. This is the load-bearing continuity part: a bridge that presents the **HBI/3 split-transaction semantics** (address phase, byte-enable encoding, MMIO decode map) to everything downstream of the router, so that legacy peripheral MMIO — and, through the Gloaming compat stack, trapped Gen4/Gen5 MMIO addresses at their **original base offsets** — decodes correctly. The Goshawk router treats U4 as one endpoint on the fabric; U4 fans out to Plover-2, the boot flash, the HPort/4 controller, and the drive interface glue.

**U5 — HPort/4 host controller (HMS-P74).** Front edge. USB 2.0 (480 Mb/s) host plus the wireless-RF dock MAC. Enumerates HPort/3 devices for back-compat. Drives the four wireless controller channels and two wired ports.

**U6 — Gloaming boot flash.** 8 MB NOR flash, network-updatable, holding HSF "Gloaming" v4.x: the HLE menu OS and the three-image (Noonlight/Daybreak/Sunrise) compat stack. Mapped by U4 at the canonical boot window.

**U7 — Drive-interface / storage glue (HMS-S70).** Rear-left. Bridges the fabric to the internal SATA-class links for the Rookery HDD and the Aperture-2 optical drive.

**J-series connectors** ring the board edges (Section 7).

---

## 3. On-Die Router (RBox) — Board-Level Pinout and Nets

The RBox is on the Goshawk die; what the board sees are the **physical links leaving U1**. There are three classes of RBox link brought to copper, plus the two integrated memory-controller ports.

### 3.1 RBox coherent GPU link (U1 ⇄ U2)

This is the coherency window the Canon exposes "to the GPU so CPU and GPU share L2-coherent memory." Physically it is a **narrow, high-speed, source-synchronous point-to-point link** on the west edge of U1 to the east edge of U2, 100 Ω differential throughout, kept as short and as symmetric as the U1/U2 spacing allows (~28 mm nominal die-edge to die-edge).

Net group **RBOX_G[ ]** (Goshawk-to-KF4) and **RBOX_K[ ]** (KF4-to-Goshawk):

| Net | Width | Dir | Function |
|---|---|---|---|
| `RBOX_G_TX[0:17]±` | 18 pairs | U1→U2 | Coherent request/response + write data to GPU |
| `RBOX_K_TX[0:17]±` | 18 pairs | U2→U1 | Coherent request/response + read data to CPU |
| `RBOX_G_CLK±` | 1 pair | U1→U2 | Forwarded source clock, G-lane |
| `RBOX_K_CLK±` | 1 pair | U2→U1 | Forwarded source clock, K-lane |
| `RBOX_G_CTL[0:2]` | 3 SE | U1→U2 | Framing/credit for G-lane |
| `RBOX_K_CTL[0:2]` | 3 SE | U2→U1 | Framing/credit for K-lane |
| `RBOX_COH[0:1]` | 2 SE | bi | Snoop/coherence-state sideband (MOESI-class) |
| `RBOX_RST_N` | 1 SE | U1→U2 | Link reset, released after core PLL lock |

Length match: all `RBOX_*_TX` pairs within a lane matched to ±2.5 mils; the two lanes need not match each other (independently clocked). The `RBOX_COH` sideband is what lets KF4 participate in the L2 coherence domain — a read by a shader pipe of memory a Goshawk core just wrote returns coherent data without a software flush, which is the mechanism the Gen7 back-compat deep-dive uses to emulate older UMA behavior.

### 3.2 RBox fabric link to the HBI/3 bridge (U1 ⇄ U4)

The router's low-speed fabric egress. This exits the **north edge** of U1 to U4. It carries everything that is not GDDR and not the GPU coherent link: peripheral MMIO, audio, storage control, boot ROM, and HPort. Because U4 re-presents HBI/3 semantics downstream, this link is where "HBI/4 on-die" hands off to "HBI/3 on-board."

| Net | Width | Function |
|---|---|---|
| `FAB_AD[0:31]` | 32 SE | Multiplexed address/data, HBI/3-semantic |
| `FAB_BE_N[0:3]` | 4 SE | Byte enables (encoding frozen since HBI/1) |
| `FAB_CMD[0:3]` | 4 SE | Transaction type (split-transaction tags) |
| `FAB_TAG[0:3]` | 4 SE | Split-transaction outstanding-request ID |
| `FAB_RDY_N`, `FAB_ACK_N` | 2 SE | Handshake |
| `FAB_CLK` | 1 SE | 100 MHz fabric clock |
| `FAB_INT_N[0:7]` | 8 SE | Level interrupts from bridge endpoints |

### 3.3 Integrated memory-controller ports

Two on-die controller ports, MC0 and MC1, each driving four GDDR devices — these are described as nets in Section 4 rather than as an RBox link, but architecturally they are router endpoints: any fabric master (either core, the GPU over RBox, or a bridge DMA) routes to MC0/MC1 through the on-die crossbar.

---

## 4. GDDR Memory Routing

The 256 MB pool is eight ×32 devices, **U10–U17**, split into two length-matched fly-by channels off the two Goshawk memory controllers.

- **Channel MC0 → U10, U11, U12, U13** (byte lanes A, south edge of U1).
- **Channel MC1 → U14, U15, U16, U17** (byte lanes B, east edge of U1).

Each device contributes a 32-bit data slice; four devices per channel = 128 bits/channel; two channels = **256-bit** aggregate at the ~1.10 GHz GDDR interface clock (DDR) → **~22 GB/s**, matching canon.

**Data nets** per device `n`:

| Net | Width | Notes |
|---|---|---|
| `MDQ_n[0:31]` | 32 | Point-to-point, byte-lane grouped, 50 Ω SE |
| `MDQS_n[0:3]±` | 4 pairs | Per-byte source-synchronous strobe, 100 Ω diff |
| `MDM_n[0:3]` | 4 | Data mask |

**Command/Address** is fly-by, shared per channel, terminated at the far device with on-board VTT termination island:

| Net | Function |
|---|---|
| `MA[0:12]`, `MBA[0:1]` | Address / bank |
| `MRAS_N`, `MCAS_N`, `MWE_N`, `MCS_N[0:1]` | Command |
| `MCK±` (per channel) | Differential memory clock |
| `MODT` | On-die termination control |

**Routing rules.** Data byte lanes are matched within a byte to ±5 mils and byte-to-byte to ±25 mils; strobes are the timing reference and are routed 5 mils longer than their data group to center the eye. The fly-by C/A is compensated by the controller's per-device write/read leveling, calibrated by the Gloaming boot code during POST. GDDR I/O rail is **1.80 V (VDD_MEM)**; VTT is **0.90 V** derived from a dedicated tracking regulator (VR4, Section 5) at the termination island near U13/U17. Reference `VREF_MEM` = 0.90 V is generated by a local divider filtered at each device cluster.

The unified pool means there is no separate "VRAM" copper: the same eight devices serve CPU code/data, the framebuffer (KF4 writes its FP framebuffer here), and audio DMA staging. Arbitration among these masters is resolved on-die by the router, not on the board.

---

## 5. Power Tree and Sequencing

Input is a single **12.0 V** rail from the external PSU brick via **J1** (6-pin ATX-class, keyed). All board rails are derived on-board. Total board budget at worst-case load is ~78 W, dominated by U1 (Goshawk, ~35 W) and U2 (KF4, ~28 W).

### 5.1 Rails

| Rail | Voltage | Regulator | Primary loads |
|---|---|---|---|
| VDD_CORE | 1.20 V | VR1 (4-phase buck) | Goshawk U1 core |
| VDD_GPU | 1.15 V | VR2 (3-phase buck) | KF4 U2 core |
| VDD_MEM | 1.80 V | VR3 (2-phase buck) | GDDR U10–U17, U1/U2 mem I/O |
| VTT_MEM | 0.90 V | VR4 (tracking, sink/source) | GDDR C/A termination |
| VDD_IO | 2.50 V | VR5 (buck) | Fabric, RBox I/O, HBI/3 bridge |
| VDD_3V3 | 3.30 V | VR6 (buck) | HPort/USB, HDD/optical logic, flash |
| VDD_5V | 5.00 V | VR7 (buck) | Optical drive motor/laser, HDD, USB VBUS |
| VDD_1V8_AUD | 1.80 V | VR8 (LDO) | Plover-2 U3 + ARAM U31 |
| VSTBY_3V3 | 3.30 V | LDO (always-on) | Power controller, RF-dock wake, flash keep-alive |

The core rails VDD_CORE and VDD_GPU are **VID-programmed**: U1 and U2 report a voltage-ID code to the power controller (U8, HMS-PWR7) at reset via `VID_CPU[0:5]` and `VID_GPU[0:5]`, and VR1/VR2 slew to the commanded voltage before the respective PLL is released.

### 5.2 Sequencing

Power-good gating enforces a strict order; each stage asserts a `PG_*` before the next is enabled. Sequenced by U8:

1. **VSTBY_3V3** (always-on when brick present) → power controller alive; wait for front-panel or RF-dock wake.
2. On wake: **VDD_5V**, **VDD_3V3**, **VDD_IO** ramp (I/O and drives) → `PG_IO`.
3. **VDD_MEM** ramp, then **VTT_MEM** tracks to VDD_MEM/2 → `PG_MEM`.
4. **VDD_CORE** and **VDD_GPU** ramp to VID-commanded levels → `PG_CORE`, `PG_GPU`.
5. **VDD_1V8_AUD** → `PG_AUD`.
6. All PG asserted → U8 releases **PWR_RST_N** to U1; Goshawk core PLLs lock; **RBOX_RST_N** released to U2; fabric and memory training begin under Gloaming POST.

Shutdown reverses: cores first (VID to 0 / disable), then memory, then I/O and drives, VSTBY remains. A brown-out on 12 V asserts `THROT_N` / then `PWR_RST_N` to force a clean core halt before memory loses retention.

### 5.3 Decoupling

U1 carries a dense back-side ceramic array (bulk 470 µF polymer × 4 near VR1, plus ~40 × 10 µF and ~120 × 0.1 µF in the BGA shadow) sized for the dual-core di/dt. U2 mirrors this at smaller scale. Each GDDR device has 2 × 10 µF + 4 × 0.1 µF within 3 mm. VTT island carries 2 × 220 µF for termination transient.

---

## 6. Thermal Design

Zenith concentrates dissipation in U1 and U2, so the thermal solution is a **shared heat-pipe assembly** rather than two independent sinks.

- **HS1 — CPU/GPU tandem sink.** A copper cold-plate spans U1 and U2, contacting each die through a phase-change TIM pad; two 6 mm heat pipes carry flux rearward to an aluminum fin stack at the exhaust edge. A single **70 mm blower (FAN1)**, PWM-controlled, pulls air across the fin stack and exhausts rear. Target junction: Goshawk ≤ 95 °C, KF4 ≤ 100 °C at 40 °C ambient.
- **HS2 — memory/VR heatspreader.** A low-profile finned bar bridges U10–U17 and the VR1/VR2 inductor field; convection-cooled in the FAN1 airflow path.
- **HS3 — drive-cage baffle.** Directs a fraction of FAN1 intake over the Rookery HDD (U7 side) and Aperture-2 sled.

**Thermal sensors:** on-die thermal diodes in U1 and U2 are read by U8 over `TDIODE_CPU±` / `TDIODE_GPU±`; a board thermistor `TH1` near the VR field and `TH2` at the exhaust feed the fan curve. Two hardware trip points: **THROT_N** (soft — U1 drops to a reduced-clock throttle state) at 100 °C junction, and **THERM_TRIP_N** (hard — immediate `PWR_RST_N` and rail sequence-down) at 115 °C. The fan curve and trip thresholds are Gloaming-programmable via U8 registers over the fabric.

---

## 7. Connector and Interface Pinouts

### 7.1 J1 — DC input (from PSU brick)

| Pin | Net | Pin | Net |
|---|---|---|---|
| 1 | +12V | 4 | +12V |
| 2 | +12V | 5 | GND |
| 3 | GND | 6 | PS_ON_N / brick-present |

### 7.2 Aperture-2 optical drive — J2 (HMS-D95)

The Aperture-2 reads the proprietary **Halo-BD blue-laser disc (25 GB, 36 MB/s)** and is backward-read-compatible with Gen6 DVD (4.7 GB) and Gen5 Halo-MO (540 MB) via a **triple-pickup sled**. The data path is a SATA-class serial link from U7; the sled control and pickup-select are sideband.

| Pin | Net | Function |
|---|---|---|
| 1 | GND | |
| 2 | ODD_TX± (2,3) | Drive→host serial data |
| 5 | ODD_RX± (5,6) | Host→drive serial data |
| 8 | GND | |
| 9 | PICKUP_SEL[0:1] | 00=Halo-BD, 01=DVD, 10=Halo-MO |
| 11 | SLED_MOT | Sled motor enable |
| 12 | TRAY_EJECT_N | Tray/eject |
| 13 | DISC_PRESENT_N | Media-in sense |
| 14 | +5V | Motor/laser |
| 15 | +12V | Spindle |
| 16 | GND | |

The `PICKUP_SEL` encoding is what the Gen7 back-compat path drives when a legacy disc is detected, selecting the correct laser wavelength and focus map — the board-level expression of the triple-pickup back-compat sled.

### 7.3 Rookery HDD — J3 (HMS-H40, 40 GB)

Internal SATA-class link from U7, for installs, caching, and save data.

| Pin | Net |
|---|---|
| 1 | GND |
| 2 | HDD_TX± (2,3) |
| 5 | HDD_RX± (5,6) |
| 8 | GND |
| 9 | +5V |
| 10 | +12V |
| 11 | GND |
| 12 | HDD_ACT_N (activity LED) |

The Rookery is field-swappable at service; the mid-life "Slim + 120 GB Rookery" revision reuses J3 unchanged (the interface, not the capacity, is the contract).

### 7.4 HPort/4 — controller and USB (J4–J7)

HPort/4 is **USB 2.0 (480 Mb/s)** plus a wireless-RF dock. It still enumerates HPort/3 devices for back-compat, so wired legacy pads work. Up to **4 wireless + 2 wired** controllers.

Wired port (J4, J5) — standard USB 2.0 4-pin:

| Pin | Net |
|---|---|
| 1 | +5V (VBUS, current-limited) |
| 2 | USB_D− |
| 3 | USB_D+ |
| 4 | GND |

The **RF-dock header (J6)** carries the wireless MAC's antenna feed and a 2.50 V rail to the RF module; the front USB expansion (J7) mirrors J4/J5 for the Acorn-2 flash card and external peripherals. The HC-4 "Peregrine pad" (wireless, dual analog, pressure face buttons, motion sensor, rumble) associates through the RF dock; because U5 also speaks HPort/3 framing, an HC-3 "Harrier pad" plugged into J4/J5 enumerates and maps its buttons unchanged.

### 7.5 A/V output — J8

Component/composite + optical S/PDIF from Plover-2. 7.1 discrete and AC-3/DTS bitstream are carried on the optical `SPDIF_OUT`; analog stereo downmix on `AOUT_L/R`.

| Pin | Net |
|---|---|
| 1 | VIDEO_Y / composite |
| 2 | VIDEO_Pb |
| 3 | VIDEO_Pr |
| 4 | AOUT_L |
| 5 | AOUT_R |
| 6 | SPDIF_OUT (optical driver) |
| 7 | GND |

### 7.6 Front panel — J9

Power button (`PWR_BTN_N`), reset (`RST_BTN_N`), eject (routes to `TRAY_EJECT_N`), power/activity LEDs, and the IR receiver for the menu-OS remote. The Kingfisher easter-egg trigger (**Down + Select + both secondary buttons** at cold boot) is decoded entirely in the controller/HPort path and Gloaming firmware — no dedicated board net — and remains functional when a compat PALcode image boots a legacy title.

---

## 8. Clock Tree

A single **27.000 MHz** crystal (**X1**) is the board time base, buffered by U9 (clock generator/PLL, HMS-CLK7).

| Domain | Source | Frequency | Consumers |
|---|---|---|---|
| Core reference | X1 → U9 → U1 PLL | 27 MHz in → **1.4 GHz** on-die | Goshawk cores (internal multiply) |
| GPU reference | X1 → U9 → U2 PLL | 27 MHz in → shader clock on-die | KF4 |
| GDDR | on-die MC PLL | ~1.10 GHz (DDR) | MC0/MC1, U10–U17 |
| RBox | forwarded (`RBOX_*_CLK`) | source-synchronous | U1↔U2 link |
| Fabric | U9 | 100 MHz | HBI/3 bridge U4, endpoints |
| Audio | U9 | 24.576 MHz | Plover-2 (96 kHz × 256) |
| USB/HPort | U9 | 48 MHz | U5, USB 2.0 PHY (480 Mb/s ×10 on-PHY) |
| Optical/HDD | U9 | 100 MHz | U7 serial PHY |

`REFCLK_27` is distributed as a matched pair to U1 and U2 so their PLLs share phase; the RBox link tolerates residual skew via its forwarded-clock lanes. A `CLK_STOP_N` from U8 gates the fabric and peripheral clocks in standby while VSTBY keeps U8 and the RF-dock wake path alive.

---

## 9. Legacy Continuity — HBI/3 Bridge and Cross-Gen Interfaces

Board-level continuity is deliberate and is concentrated in three places:

1. **The retained HBI/3 bridge (U4).** HBI/4 exists only on-die as the router fabric; the moment a transaction leaves the router for a peripheral it is presented in **HBI/3 split-transaction form** by U4. This preserves the frozen transaction semantics — address phase, the byte-enable encoding unchanged since HBI/1, the split-transaction tagging from Gen6 — so that the legacy MMIO decode map lands peripherals and, under the Gloaming three-image compat stack, **trapped Gen4/Gen5 MMIO addresses at their original base offsets**. A service technician can confirm the bridge is live by booting a Gen4 title and observing the Gen4 Kingfisher egg, the canonical "compat PALcode is live" diagnostic.

2. **The RBox coherency window as legacy-UMA emulator.** Gen4 and Gen5 assumed a unified memory model (KF1/KF2 drew into main RAM). On Zenith the CPU and GPU are physically split (U1/U2) but the RBox coherent link lets Gloaming present a coherent shared window that emulates the old UMA behavior for back-compat rendering, with KF4 falling back to its in-silicon KF3/KF2/KF1 fixed-function pipelines.

3. **Interface-name continuity across the connector set.** The optical `PICKUP_SEL` triple maps directly to the Halo-BD/DVD/Halo-MO lineage; HPort/4 (USB 2.0) enumerates HPort/3 framing so HC-3 pads work; the Acorn-2 flash card rides the same USB/HPort path its Acorn predecessor established; and Plover-2 runs Plover and Sanderling-2 compat microcode banks over the same bridge topology the Meridian board used for Plover. The board is, per the line's design thesis, one evolving platform — the Zenith mainboard is the Meridian board's topology with the northbridge pulled onto the Goshawk die and the memory and GPU links widened to GDDR and RBox.

---

## 10. Test Points and Bring-Up

Board bring-up and service rely on a labeled test-point field on L8:

| TP | Net | Nominal |
|---|---|---|
| TP1 | VDD_CORE | 1.20 V |
| TP2 | VDD_GPU | 1.15 V |
| TP3 | VDD_MEM | 1.80 V |
| TP4 | VTT_MEM | 0.90 V |
| TP5 | VDD_IO | 2.50 V |
| TP6 | VDD_3V3 | 3.30 V |
| TP7 | VDD_5V | 5.00 V |
| TP8 | VSTBY_3V3 | 3.30 V |
| TP9 | REFCLK_27 | 27 MHz |
| TP10 | PWR_RST_N | rises last |
| TP11 | PG_MEM | after mem training |
| TP12 | THERM_TRIP_N | high = OK |
| TP13 | FAB_CLK | 100 MHz |
| TP14 | RBOX_RST_N | rises after PG_GPU |

A **JTAG boundary-scan header (J10)** chains U1 → U2 → U4 → U5 → U7 for board-level continuity test and for injecting a factory Gloaming image into U6 when the flash is blank. POST codes from the Gloaming boot sequence are emitted on `FAB_INT_N`-adjacent debug pins and mirror to the front-panel LED blink codes documented in the Zenith Service & Repair Manual. The canonical bring-up sequence — rails in the Section 5 order, memory training, RBox link training, then compat-stack self-test culminating in a scripted Kingfisher-egg render — validates that the dual-core die, the router fabric, the GDDR field, and the retained HBI/3 legacy path are all functional before the board leaves test.
