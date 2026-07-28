# Manifest #31 — Meridian Mainboard Textual Schematic & Board Description

**Halcyon Entertainment Systems — Board Engineering**
**Console:** Halcyon Meridian (codename Antares), 6th generation, launch 2000
**Board:** MER-MB-A ("Antares mainboard"), launch revision A, 600 MHz base SKU
**Document class:** Schematic / board description (textual) — G6
**Supersedes on this board:** nothing (first release). **Sibling revision:** MER-MB-B (2002 Osprey 0.15 µm shrink; deltas flagged inline).
**Authority note:** All canon part numbers, clocks, capacities, and address windows are fixed by the Canon Bible Rev 1.0. Every current, voltage, net name, and pinout in this document is board-engineering data invented for MER-MB-A and does not overwrite canon.

---

## 1. Purpose and companion documents

This is the load-bearing textual schematic for the Meridian mainboard: the net-level description of how the four canonical silicon blocks — **Osprey** (HMS-6264C-600 CPU), **Kingfisher-3** (KF3, HMS-V630 GPU), **Plover** (HMS-A64 audio DSP), and the two Halcyon glue ASICs that bind them — sit on one 8-layer PCB, how HBI/3 split-transaction traffic is routed between them, how the 32 MB unified DDR array is laid out, how the Aperture DVD sled and the HPort/3 ports attach, and how the board is powered and cooled.

It is written to be read alongside:

- **Halcyon Meridian Hardware Architecture Overview** (Manifest #3) — the block-level story this schematic implements.
- **Meridian Memory Map & MMIO Register Reference** (Manifest #16) — the address windows the Bittern decoder and Kittiwake legacy bridge produce; this document gives the *physical* routing, #16 gives the *addresses*.
- **HBI Bus Family Protocol Reference, HBI/1–HBI/4** (Manifest #29) — the split-transaction phase, tag, and byte-enable encoding referenced throughout Section 4.
- **Plover / Plover-2 Programmable Audio DSP Manual** (Manifest #19) and **Kingfisher-3 Graphics Programming Guide** (Manifest #12) — programmer's views of the two big peripherals placed here.
- **HSF "Noonlight" Field-Updatable Firmware Specification** (Manifest #22) — the flash device at U6 and its wake/update straps.
- **Meridian Errata Sheet** (Manifest #34) — every "see errata" callout below.
- **Gen6 Backward-Compatibility Deep-Dive** (Manifest #36) and **Field-Failure Postmortem: Corona Halo-MO Sled Wear** (Manifest #40) — the dual-pickup sled and retained Talon-cart reader path exist to serve these.

The lineage of this board is explicit. The **Astra Mainboard Textual Schematic** (Manifest #30) is the direct ancestor of the net-naming and power-tree conventions used here; MER-MB-A is the first board in the line to need an *external* memory controller and crossbar (the Bittern ASIC, Section 3), a design pattern that the **Zenith Mainboard & Router Fabric Textual Schematic** (Manifest #32) then *deletes* by pulling the controller and router on-die into Goshawk. Meridian is therefore the high-water mark of the discrete-northbridge era: the last Halcyon board where the memory controller is a chip you can point at.

---

## 2. Physical board, stackup, and placement

**Outline.** 8-layer FR-4, 231.0 mm × 203.2 mm, 1.6 mm finished, ENIG. Four M3 standoffs to the chassis pan plus two under the Osprey retention frame. Board reference edge is the rear I/O face (video/audio DAC outputs, AC inlet through the PSU cage).

**Layer stack (top to bottom):**

| Layer | Use |
|---|---|
| L1 (top) | Signal — Osprey/KF3 escape, HPort, front-panel |
| L2 | GND plane (primary reference) |
| L3 | Signal — HBI/3 crossbar routing (impedance-controlled 60 Ω se / 100 Ω diff) |
| L4 | +2.5V / +1.8V split power plane |
| L5 | +1.65V (Osprey Vcore) / +3.3V split power plane |
| L6 | Signal — DDR command/address + DQ groups |
| L7 | GND plane (DDR reference) |
| L8 (bottom) | Signal — Plover, Kittiwake, sled, RTC, decoupling islands |

**Reference designator placement (major devices):**

| RefDes | Canon part | Function | Package | Location |
|---|---|---|---|---|
| U1 | HMS-6264C-600 "Osprey" | CPU, OoO Alpha AXP, 600 MHz | 587-pin LGA, retention frame + HSF | Board center-rear, under fan duct |
| U2 | HMS-N63 "Bittern" | System controller: HBI/3 crossbar + 32 MB DDR controller + legacy decode master | 492-pin BGA | Between U1 and DDR array |
| U3 | HMS-V630 "Kingfisher-3" | GPU: 4 pixel pipes, Talon-TL, 128-bit DDR client | 456-pin BGA, low-profile HS | Front-left, near video DAC |
| U4 | HMS-B36 "Kittiwake" | I/O bridge: HPort/3 host, HStore/ATAPI, Acorn slot, RTC, legacy MMIO HLE window | 388-pin BGA | Front-right, near HPort stack |
| U5 | HMS-A64 "Plover" | Audio DSP, 64-voice, AC-3 decode, 2 MB ARAM | 208-pin PQFP | Rear-left, near audio DAC |
| U6 | (Noonlight flash) | 2 MB field-updatable boot flash, HSF v3.x | TSOP-48 | Adjacent U4 |
| U10–U17 | DDR SDRAM | 8 × 32 Mbit ×16, 200 MHz | TSOP-66 | Two banks flanking U2 |
| U20 | HMS-C21 "Prism" | Triple 10-bit video DAC + composite/S-video/component encoder | 100-pin TQFP | Rear I/O, driven by KF3 |
| U21 | (Plover codec) | Stereo/5.1 audio DAC + S/PDIF driver | 48-pin | Rear I/O |

Osprey and the Bittern controller are placed on the same GND-referenced island (L2) with the HBI/3 processor channel routed on L3 as tightly length-matched differential and source-synchronous groups; the DDR array wraps U2 on the memory side so that no HBI/3 processor-channel net and no DDR DQ net share a layer transition via the same antipad. KF3 sits on its own DDR client port off the Bittern crossbar rather than owning private VRAM — Meridian is a **unified-memory** machine, and the "32 MB VRAM" a KF3 programmer sees (per Manifest #12) is a partition of the same array described in Section 5, not a separate device population.

---

## 3. The two glue ASICs (why Meridian needs them)

Osprey is an EV6-class out-of-order core. Unlike Goshawk (G7), which carries its memory controller and router **on-die**, Osprey exposes only a processor-side system port and relies on external silicon for memory and I/O. MER-MB-A therefore introduces two Halcyon-designed companion chips, both bird-named per the line's silicon-naming discipline:

- **U2 "Bittern" (HMS-N63) — northbridge / HBI/3 crossbar.** Hosts (a) the 128-bit DDR SDRAM controller for the 32 MB unified array; (b) the HBI/3 split-transaction crossbar with three ports — Osprey (P0), KF3 (P1), Kittiwake (P2) — each with independent address and data phases; (c) the master half of the **back-compat MMIO decode**, which recognizes the preserved legacy low windows (`0x0000_0000`–`0x1FFF_FFFF`) and steers trapped Gen4/Gen5 accesses to the Kittiwake HLE handlers. Bittern is the chip Goshawk's on-die controller makes obsolete; see the trade discussion in ADR-703 (Manifest #38) and RFC-611 (Manifest #39).

- **U4 "Kittiwake" (HMS-B36) — southbridge / I/O bridge.** Hosts the HPort/3 USB-derived host controller (4 root ports + 1 internal), the HStore ATAPI-derived storage port for the Aperture sled, the Acorn flash-card interface, the Noonlight flash controller, the RTC + standby-wake logic, the front-panel controller, the thermal-sensor front end, and the *slave* half of the legacy MMIO HLE (the register files that impersonate Astra/Corona GPU/audio/pad MMIO for trapped titles). Kittiwake attaches to the crossbar as port P2 over a 64-bit HBI/3 sub-channel; it does not need the full 128-bit width because no I/O client saturates it.

---

## 4. HBI/3 split-transaction routing

HBI/3 is the split-transaction evolution of the family bus (see Manifest #29 for phase/tag semantics). On MER-MB-A it appears in three routed instances, all sharing the same transaction encoding but differing in width and topology.

### 4.1 Osprey ↔ Bittern processor channel (P0)

Point-to-point, source-synchronous, 128-bit data with a separate 40-bit address/command sideband. Split-transaction means address and data phases are decoupled and tagged; the Bittern arbiter tracks up to **16 outstanding requests** from Osprey (tag field HBI3_TAG[3:0], one bit reserved for future use per #29).

Net groups (processor channel):

| Net group | Width | Direction | Notes |
|---|---|---|---|
| `P0_AD[127:0]` | 128 | bidir | Data phase, DDR-clocked on `P0_DCLK±` |
| `P0_ADR[39:2]` | 38 | CPU→Bittern | Address phase, 40-bit physical, low 2 implied |
| `P0_CMD[4:0]` | 5 | CPU→Bittern | Read/RdBlk/Write/WrBlk/Probe/Fetch/Evict encodings per #29 §4 |
| `P0_TAG[4:0]` | 5 | bidir | Split-transaction ID; data phase carries matching tag |
| `P0_BE[15:0]` | 16 | CPU→Bittern | Byte-enable, family-standard encoding (one bit per byte lane) |
| `P0_REQ / P0_GNT` | 1+1 | — | Address-phase arbitration handshake |
| `P0_DRDY / P0_DACK` | 1+1 | — | Data-phase ready/ack, allows out-of-order return |
| `P0_ACLK± / P0_DCLK±` | 2 pr | CPU→Bittern | Separate address- and data-strobe clocks |
| `THERM_CPU_D±` | 1 pr | CPU→Kittiwake | On-die thermal diode (routed off the processor channel to U4) |

The processor channel runs at 200 MHz double-data-rate on the data strobes, yielding the canonical **6.4 GB/s** peak against the 128-bit array. Address and data clocks are independent so a read's address can be issued while a prior read's data is still returning — the split-transaction property. Length-matching budget: intra-group ±25 mil, DQ-to-DCLK ±15 mil.

### 4.2 KF3 ↔ Bittern graphics client (P1)

128-bit, but arbitrated: KF3 shares the DDR array with Osprey through the crossbar rather than owning dedicated VRAM. The Bittern arbiter guarantees KF3 a minimum sustained slice; measured worst-case arbitrated throughput to KF3 is **5.3 GB/s** (the "GPU bus" figure in canon), below the 6.4 GB/s raw array peak precisely because the CPU and legacy-bridge ports must be interleaved. KF3 issues framebuffer, texture, and Talon-TL vertex-fetch traffic as tagged block reads/writes; the arbiter promotes scanout reads to a high-priority class so display refresh never starves (see errata MER-KF3-04 in Manifest #34 for the scanout-underrun corner case at high fill).

Net groups mirror P0 (`P1_AD[127:0]`, `P1_ADR`, `P1_CMD`, `P1_TAG[4:0]`, `P1_BE[15:0]`, strobes) with KF3 as requester.

### 4.3 Kittiwake ↔ Bittern I/O sub-channel (P2)

64-bit, half-rate, 8 outstanding tags. Carries HPort DMA, HStore (DVD/sled) DMA, Acorn traffic, and — critically — the **legacy MMIO HLE path**: when Bittern's decoder sees a trapped access to a preserved Gen4/Gen5 window, it forwards the transaction over P2 to Kittiwake's impersonation register file, and Osprey's PALcode back-compat trap handler completes the emulation. This is the physical substrate of the two-generation back-compat that Manifest #36 documents at the behavioral level. The Kingfisher boot easter egg (Down + Select + both secondary buttons) is validated on this path: the compat PALcode drawing the Gen4/Gen5 kingfisher is proof the P2 HLE window is live.

---

## 5. 32 MB unified DDR layout

**Population.** 8 × 32 Mbit ×16 DDR SDRAM (U10–U17), 2.5 V, 200 MHz (DDR-400 class), CL2. Total **32 MB**, organized as a single 128-bit-wide array (8 devices × 16 bits). No parity/ECC (cost; consistent with the launch-BOM discipline argued in Manifest #43 for Astra and carried forward).

**Byte-lane map:**

| Devices | DQ lanes | Byte enables served |
|---|---|---|
| U10, U11 | `MD[31:0]` | `P0_BE[3:0]` |
| U12, U13 | `MD[63:32]` | `P0_BE[7:4]` |
| U14, U15 | `MD[95:64]` | `P0_BE[11:8]` |
| U16, U17 | `MD[127:96]` | `P0_BE[15:12]` |

**Topology.** Command/address (`MA[12:0]`, `MBA[1:0]`, `MRAS#`, `MCAS#`, `MWE#`, `MCS#`, `MCKE`) routed fly-by from U2 across U10→U17 with series 33 Ω source termination at the Bittern edge and a VTT rail of **1.25 V** at the far end. DQ/DQS routed point-to-point per device pair, T-branch at each device, on L6 referenced to the L7 GND plane. `MVREF` = 1.25 V, RC-filtered per device cluster. Two differential memory clocks `MCLK0±`, `MCLK1±` (one per 4-device bank) from Bittern, length-matched to CA within ±20 mil.

**Partitioning (physical vs. logical).** The array is physically uniform; the split between CPU-visible system RAM and KF3-visible "VRAM" is a *software* partition set by Bittern base/limit registers at boot (Manifest #16 gives the register addresses). The high memory map above `0x8000_0000` used by the OoO core, and the verbatim-preserved legacy windows below `0x2000_0000`, are both decoded by Bittern into this one array; there is no second DRAM population to place. This is the concrete meaning of "unified DDR" on MER-MB-A and the reason the Meridian BOM has one memory-device line item where Corona (G5) had two (4 MB main EDO **plus** 4 MB VRAM).

**Rev B note.** MER-MB-B keeps the same 8 × 32 Mbit population and 200 MHz canonical timing even on boards fitted with the 0.15 µm HMS-6264C2 Osprey; the 733 MHz option is held OFF-spec for base compatibility and does **not** raise the DDR clock. Memory timing is a canon constant.

---

## 6. Aperture DVD sled interface

The **Aperture** drive (HMS-D47) is a self-contained dual-pickup optical unit: a DVD-ROM pickup (4.7 GB, 8×, ~11 MB/s) plus a second pickup that reads Gen5 **Halo-MO** discs for back-compat. All focus/tracking/spindle servo is on-drive; the mainboard sees a storage port plus a small control/sense harness. Mechanically the dual-pickup sled is the direct descendant of the Corona MO sled, and the wear findings in the **Corona Halo-MO Sled Wear postmortem** (Manifest #40) drove the revised rail-lubrication and contact-plating spec called out on the harness below.

**Connectors to the drive:**

| Conn | Type | Signals |
|---|---|---|
| J30 | 40-pin FFC, 1.0 mm | HStore data bus (ATAPI-derived): `HS_D[15:0]`, `HS_A[2:0]`, `HS_DIOR#`, `HS_DIOW#`, `HS_IORDY`, `HS_DMARQ`, `HS_DMACK#`, `HS_INTRQ`, `HS_RESET#`, grounds |
| J31 | 6-pin Molex | Drive power: `+12V_SPN` (spindle), `+5V_LOG` (logic), 2× GND, `EJECT_CMD`, `TRAY_SENSE` |
| J32 | 4-pin JST | Sled sense: `MEDIA_TYPE[1:0]` (00=none, 01=DVD, 10=Halo-MO, 11=reserved), `PICKUP_SEL` strap, `LID_SW#` |

The Kittiwake HStore controller drives J30 as an ATAPI master with UltraDMA-class transfers gated to the drive's 11 MB/s sustained ceiling. **Pickup selection is automatic in the drive** but the selected pickup is reported back on `MEDIA_TYPE[1:0]`; the Noonlight firmware uses it to choose the DVD read path vs. the Halo-MO back-compat read path and, if Halo-MO is detected, to arm the Gen5 "Daybreak-compat" PALcode image (Manifest #22). Region coding is enforced in Kittiwake, not the drive (errata MER-D47-02, Manifest #34).

**Retained Talon-cart reader path.** Meridian also carries the two-generation back-compat cart reader on an optional daughtercard at header J35 (16-pin), which brings out a slow asynchronous read port (`TAL_D[7:0]`, `TAL_A[3:0]`, `TAL_OE#`, `TAL_CE#`, `CART_DET#`). When a Gen4 Talon cart is present, `CART_DET#` asserts, Kittiwake maps the cart at the preserved `0x0800_0000` window over P2, and PALcode swaps in the "Sunrise-in-a-box" Gen4 compat image. This is the physical realization of the "retained cart reader path" the lineage requires of every Gen6 machine.

---

## 7. HPort/3 USB-derived ports

HPort/3 is the USB-derived 12 Mb/s serial peripheral bus (it still speaks HPort/2 framing so Corona/Astra-era pads enumerate). The Kittiwake host controller exposes **4 front root ports** plus **1 internal port** reserved for the Acorn flash-card slot.

**Per-port connector (J40–J43, front panel):**

| Pin | Net | Function |
|---|---|---|
| 1 | `VBUS_P0` | +5 V VBUS, per-port fused at 0.75 A (polyfuse F40–F43) |
| 2 | `HP0_D+` | Differential data + (12 Mb/s) |
| 3 | `HP0_D-` | Differential data − |
| 4 | `GND` | Signal/return |
| 5 | `HP0_ATTN#` | HPort/3 attention/hot-plug detect (Halcyon extension beyond stock USB) |
| shell | `CHASSIS` | Shield to chassis GND via 1 MΩ ∥ 4.7 nF |

The HC-3 "Harrier pad" (dual analog sticks, analog face buttons, rumble) is a bus-powered device; the `HP*_ATTN#` line is the Halcyon-specific hot-plug and pad-identify signal that lets Kittiwake distinguish a Harrier pad from a legacy Kestrel (HC-2) or Merlin (HC-1) pad presented through a passive adapter. Rumble motor current is drawn from `VBUS`; the 0.75 A per-port fuse budget assumes one motor at stall plus stick/button logic. The Acorn 8 MB flash card sits on the internal 5th port behind the front bezel door, sharing the controller but not a front connector.

Front-panel logic (power/eject/reset LEDs and switches) is on connector J45 to Kittiwake, on the standby rail so the power button and RTC wake work with the main rails off.

---

## 8. Power tree

Internal universal-input PSU (**HMS-PSU-130A**, 100–240 VAC, 130 W) delivers four rails to the mainboard at J1 (20-pin):

| Rail | Source | Board consumers | Budget |
|---|---|---|---|
| **+12V** | PSU | Osprey VRM input, KF3 VRM input, DVD spindle `+12V_SPN`, chassis fan | 6.0 A max |
| **+5V** | PSU | HPort VBUS (4×), DVD `+5V_LOG`, Prism/audio analog, Acorn | 8.0 A max |
| **+3.3V** | PSU | Kittiwake I/O, Noonlight flash, DDR CA I/O buffers, misc glue | 6.0 A max |
| **+5VSB** | PSU standby | Kittiwake RTC + wake logic, power-button, power LED | 0.5 A |

**Point-of-load regulation (derived on-board):**

| Rail | Regulator | From | Voltage | Load | Feeds |
|---|---|---|---|---|---|
| Osprey Vcore | 3-phase sync buck (`HMS-VR3` ctrl) | +12V | **1.65 V** | 13.5 A pk / ~9 A typ | U1 core + 256 KB L2 |
| Osprey Vio | LDO/buck | +3.3V | **2.5 V** | 2.0 A | U1 I/O ring, HBI/3 processor channel |
| KF3 core | 2-phase sync buck | +12V | **1.8 V** | 8.0 A pk | U3 core + pixel pipes |
| DDR / Vio | buck | +5V | **2.5 V** | 2.4 A | U10–U17 VDD/VDDQ, Bittern DDR PHY |
| VTT | sink/source LDO | 2.5V | **1.25 V** | ±1.2 A | DDR CA far-end termination |
| Bittern core | buck | +3.3V | **1.8 V** | 3.0 A | U2 core |
| Kittiwake core | LDO | +3.3V | **1.8 V** | 1.0 A | U4 core |
| Plover core | LDO | +3.3V | **1.8 V** | 1.0 A | U5 core; ARAM on 2.5V |

Vcore is the only rail with a hardware VID pin-strap set: MER-MB-A straps 1.65 V; MER-MB-B (0.15 µm shrink) straps **1.50 V** at the same 600 MHz canonical clock, which is where the shrink's ~7 W board-power reduction comes from. Sequencing: +5VSB always-on → power button → PSU_ON# → +3.3V/+5V/+12V ramp (monitored by `PWR_GOOD`) → PoL enables in order VTT-ref, DDR-2.5V, Bittern/Kittiwake cores, KF3 core, Osprey Vio, **Osprey Vcore last** → `SYS_RESET#` release. Total typical board draw ~62 W; worst-case (full-fill KF3 + rumble on all four pads + DVD spin-up) ~94 W, inside the 130 W PSU with margin for inrush.

---

## 9. Thermal tree

Meridian is a single-fan-plus-PSU-fan chassis with a front-to-rear duct. Osprey is the dominant source and anchors the cooling design.

| Device | Typ / peak power | Cooling | θjc | Tjmax | Trip/throttle |
|---|---|---|---|---|---|
| U1 Osprey | 15 W / 22 W | Extruded Al heatsink (2.0 °C/W) + 60 mm 12 V fan, PWM | 0.5 °C/W | 105 °C | Throttle 95 °C, shutdown 100 °C |
| U3 KF3 | 9 W / 14 W | Low-profile Al heatsink in shared duct airflow | 0.7 °C/W | 100 °C | Duct airflow; no active throttle |
| U2 Bittern | 5.4 W | Copper-slug heat-spreader, no fan | — | 100 °C | — |
| U5 Plover | 1.8 W | Bare package | — | 105 °C | — |
| U4 Kittiwake | 5 W | Bare package | — | 100 °C | — |
| DDR U10–17 | 6 W total | Duct airflow | — | 85 °C case | — |

The Osprey on-die thermal diode (`THERM_CPU_D±`, Section 4.1) is read by a sensor front-end in Kittiwake; firmware runs a PID on the CPU fan (target junction 85 °C) and asserts `THERM_THROTTLE#` to Bittern at 95 °C, which forces a low-power memory-idle and clock-gating request the Osprey PALcode honors. A hard `THERM_TRIP#` at 100 °C drops `PSU_ON#`. The single 60 mm CPU fan pulls air across Osprey, then the shared duct carries the exhaust over KF3 and the DDR array before the rear grille; the PSU fan is independent. Fan-fail is detected by tach (`FAN_TACH`) and forces immediate throttle. Errata MER-THM-01 (Manifest #34) documents the vertical-orientation airflow derating that led to the Rev B duct baffle change.

---

## 10. Rear I/O, clocking, reset, and boot

**Rear I/O face:** AC inlet (through PSU cage), analog A/V multi-out (Prism DAC U20: composite, S-video, and component/RGB on one 12-pin Halcyon A/V connector), optical S/PDIF (U21), and a service header (JTAG boundary-scan chain covering U1→U2→U3→U4, `TCK/TMS/TDI/TDO`).

**Clocking:** single 16.6667 MHz crystal into a Bittern PLL block generates the 200 MHz DDR/HBI/3 reference, the 300 MHz Osprey bus reference (Osprey's internal PLL multiplies to the 600 MHz core), the 48 kHz-derived audio master for Plover, the 12 Mb/s HPort reference in Kittiwake, and the KF3 pixel/dot clocks. A separate 32.768 kHz crystal on +5VSB runs the RTC.

**Reset/boot:** power-on → PSU sequence (Section 8) → `SYS_RESET#` release → Osprey fetches the reset vector from the preserved `0x1FC0_0000` boot window, which Bittern decodes to the Noonlight flash at U6. Noonlight (HSF v3.x, 2 MB, field-updatable — a first for the line, protocol in Manifest #22) runs POST, sizes the 32 MB array, loads the appropriate PALcode image (native, or Daybreak-compat / Sunrise-in-a-box on back-compat media detect), draws the boot splash, and arms the Kingfisher easter-egg combo scan. The kingfisher etched in the U6 boot ROM and the die-mark on U1 are the same bird the whole line carries.

---

## 11. Cross-generation placement notes

Three things about this board only make sense in the context of the whole line:

1. **The Bittern controller is a temporary chip.** It exists because Osprey (EV6-class) has no on-die memory controller. The **Zenith Mainboard & Router Fabric Textual Schematic** (Manifest #32) shows the Goshawk board with Bittern's function absorbed into the CPU die (on-die controller + RBox router), which is exactly the change RFC-611 (Manifest #39) proposed and ADR-703 (Manifest #38) contextualized against the Brightwater x86 threat. MER-MB-A is the last board where you can probe the memory controller with a scope.

2. **Every legacy address window on this board is preserved on purpose.** The `0x0000_0000`–`0x1FFF_FFFF` decode Bittern performs, the Talon-cart window at `0x0800_0000`, and the boot window at `0x1FC0_0000` are the *same* base offsets the Astra board (Manifest #30) placed in 1991. The physical routing changed four times; the address map's low windows never did. That is the HBI-family contract from Manifest #29 made physical.

3. **The sled and the cart header are back-compat hardware.** The dual-pickup Aperture sled and the J35 Talon reader are on this board solely so a Meridian can run Corona (Halo-MO) and Astra (Talon) titles. The behavioral half of that story is Manifest #36; the mechanical wear history that shaped the sled is Manifest #40. On MER-MB-A they are not optional features — they are the sixth generation keeping its promise to the previous two.

---

*End of Manifest #31. Board deltas and silicon corner cases are tracked in the Meridian Errata Sheet (Manifest #34). Net-name and pinout changes for the 2002 shrink are captured on the MER-MB-B redline, filed against this document.*
