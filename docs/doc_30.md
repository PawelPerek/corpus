# Astra Mainboard Textual Schematic & Board Description

**Halcyon Entertainment Systems — Board Engineering**
**Manifest #30 · Document class: Schematic / Board Description · Generation: G4 (Astra / Vega)**
**Board:** HES-MB-401 "Vega" mainboard, Rev C (1991 launch) — with §11 delta for HES-MB-405 "Vega-S" Astra Slim (1993)
**Sheet set:** 6 logical sheets flattened to text. Nashua drafting standard HDS-2, net-name case-sensitive.
**Owner:** R. T. Castellano (systems) / board layout by the Hudson team under E. Vosburgh review.

---

## 1. Purpose and reading order

This is the authoritative net-level description of the Astra mainboard. It is a *textual* schematic: it names every net, connector pin, rail, clock, and test point on HES-MB-401, and it is the reference the assembly ATE program (`VEGA-ICT-1`) and the service benches load their nodes from. It does not teach the parts — for programmer-visible behavior see the **Astra Memory Map & MMIO Register Reference** (window bases quoted here are lifted verbatim from it), the **Kingfisher-1 (KF1) Graphics Programming Guide**, the **Sanderling & Sanderling-2 Audio DSP Manual**, and the **HSF "Sunrise" Boot ROM & System Software Specification**. Bus timing and byte-enable encoding are governed by the **HBI Bus Family Protocol Reference (HBI/1–HBI/4)**; only the physical HBI/1 realization is described here. For the argument that fixed the 2 MB DRAM population this board carries, see the **Design-Review Transcript: The Astra RAM-Size Debate**.

Board outline: 214 mm × 168 mm, 4-layer FR-4 (L1 signal / L2 GND / L3 +5V-plane split / L4 signal), 1.6 mm, ENIG finish on the cart edge only. Origin (0,0) is the lower-left mounting boss M1; all placements below are to part centroid in millimeters.

---

## 2. Reference-designator map (major devices)

| RefDes | Part | Marking | Package | Centroid (mm) | Role |
|--------|------|---------|---------|---------------|------|
| U1 | HMS-1064 "Larke" CPU | HMS-1064A-66 | 447-pin CPGA, 63.5 mm sq | (108, 96) | Alpha AXP core, HBI/1 master |
| U2 | HMS-V210 "Kingfisher-1" | KF1 / HMS-V210 | 208-pin PQFP | (150, 104) | 2D/sprite GPU, HBI/1 master |
| U3 | HMS-A08 "Sanderling" | HMS-A08 | 100-pin PQFP | (168, 62) | 8-voice PCM/ADPCM DSP |
| U10–U13 | 512K×8 FPM DRAM | (vendor) | 28-pin SOJ | row at y=132 | 2 MB main store |
| U20 | HSF "Sunrise" boot ROM | 128 KB mask/OTP | 32-pin PLCC | (44, 70) | PALcode + splash + egg |
| U30 | HGL-1 glue ("Talon-glue") | HMS-G01 | 160-pin PQFP | (88, 60) | address decode, arbiter, refresh, HPort |
| U31 | Sanderling DAC | dual 16-bit R-2R | 20-pin SOIC | (188, 48) | stereo audio out |
| Y1 | System crystal | 33.0000 MHz | HC-49 | (96, 40) | HBI/1 + Larke PLL reference |
| Y2 | Audio crystal | 16.9344 MHz | HC-49 | (176, 40) | Sanderling sample clock |
| J1 | Talon cartridge edge | 62-pin | card edge | top edge, y=168 | mask-ROM cart |
| J2/J3 | HPort/1 controller ports | 7-pin mini-DIN | — | front edge, x=20 / x=44 | HC-1 "Merlin pad" |
| J4 | A/V out | 8-pin DIN | — | rear edge | composite + stereo |
| J5 | DC power in | 3-pin barrel+key | — | rear edge | +9 V unregulated |

The kingfisher silhouette (per house rule) is etched on the U1 lid and screened in copper on L4 under U30; the seven founders' initials run the L1 silkscreen skirt at the board's south edge.

---

## 3. Power tree

Input is a +9.0 V ±5% unregulated brick at **J5** (center-positive, keyed ring on pin 3 for polarity foldback). One-time inrush limit through NTC RT1 (10 Ω cold). The board derives three rails plus two references.

```
J5 +9V0_UNREG ──┬── D1 (SS34 reverse-block) ── VIN_RAW (+8.6V typ)
                │
                ├── VR1  LM2576-5.0  step-down ──► +5V0_MAIN   (3.0 A budget)
                │        L1 100µH, C_out 470µF, fsw 52kHz
                │
                └── VR2  LM2576-ADJ  step-down ──► +3V3_CORE   (2.0 A budget)
                         set R=recipe 6.19k/3.74k, C_out 680µF
   +5V0_MAIN ──── VR3 (LP2951 LDO) ──────────────► +3V3_IO    (350 mA, quiet)
   +5V0_MAIN ──── R-div + buffer ────────────────► VREF_DRAM  (+2.5V, DRAM Vref n/u on FPM, kept for Slim)
   +3V3_CORE ──── RC (10Ω/10µF) ─────────────────► AVDD_PLL   (Larke PLL supply, isolated)
   +5V0_MAIN ──── π-filter (FB2/100µF/10µF) ─────► AVDD_AUDIO (Sanderling + DAC analog)
```

Rail assignments:

- **+3V3_CORE** feeds U1 (Larke) core islands only. Larke draws ~4.9 W at 66 MHz; the 447-pin CPGA has 61 VDD / 74 VSS pins — see §7 for the decoupling well.
- **+3V3_IO** feeds Larke's HBI/1 pad ring, U2 (KF1), U30 glue, and the DRAM I/O. Kept off a separate LDO so pad-ring switching noise never walks the core rail.
- **+5V0_MAIN** feeds U20 boot ROM (5 V mask part), the cart interface at J1, the HPort transceivers, and the +5 V-tolerant HC-1 pads.
- **AVDD_AUDIO** is a star-grounded analog island (see §9); it never shares return copper with digital VSS except at the single star point SP1 beneath U31.

Sequencing: VR1 (+5V0_MAIN) must be in regulation before VR2 releases +3V3_CORE — enforced by U30's `PG_SEQ` comparator so Larke's 3.3 V core never leads its 5 V-referenced boot-ROM interface. Power-good `SYS_PG` (open-drain, 4.7k pull to +3V3_IO) gates `nRESET_MAIN`.

Total board budget at wall: ~11.5 W typ, 15 W peak (cart write-back save + full sprite fill + 8 voices).

---

## 4. Clock tree

Two crystals, no external PLL parts — Larke integrates the multiplier.

```
Y1 33.0000MHz ──► CLK33_REF ──┬──► U1.PLL_IN  ── ×2 ──► Larke core 66.000 MHz (internal CCLK)
                              │                 ÷1 ──► HBI_CLK 33.000 MHz (bus, driven by U1)
                              ├──► U2.KF1CLK    (KF1 pixel/blit domain, 33 MHz)
                              ├──► U30.GCLK     (glue: decode, arbiter, refresh counter)
                              └──► U20 has no clock (async ROM)

Y2 16.9344MHz ─► CLK_AUD ──► U3.MCLK ── ÷512 ──► 33.075 kHz sample rate ceiling
                                     ── DAC BCLK/LRCLK derived internally
```

Notes:

- **HBI_CLK** is sourced by Larke (U1 pin AH12) and fanned by U30 to KF1 and DRAM; it is the single synchronous bus clock. All HBI/1 address and data phases key to its rising edge — the 66 MB/s peak (16-bit × 33 MHz) is exactly one 16-bit beat per HBI_CLK.
- The core-to-bus ratio is fixed 2:1 on Astra. This ratio is the first appearance of the CPU:bus decoupling the line keeps widening — by Corona (Sparrow) the same reference edge feeds a 32-bit HBI/2 at 66 MHz, and the ratio math from this sheet is what the **Corona Mainboard** sheet inherits.
- Y2 at 16.9344 MHz is the standard 44.1 k lineage crystal; Sanderling's ÷512 divider caps the canonical 32 kHz PCM rate with margin, so no separate 32.768 MHz part is stuffed. The audio domain is otherwise clock-isolated from HBI to keep sample jitter off the bus.
- Skew budget: HBI_CLK routed as a length-matched star from U30, ±25 mm trace-match, series 33 Ω at each load. Measured worst-case skew U1↔U10 is 0.4 ns.

---

## 5. HBI/1 system bus — net-level

HBI/1 is a shared, single-master-at-a-time multiplexed 16-bit bus. Larke (U1) is default master; KF1 (U2) becomes master for UMA framebuffer writes under U30 arbitration. There is no dedicated VRAM — all draw traffic is main-DRAM traffic, which is why arbitration lives on the critical path (see the fairness note, §5.4).

### 5.1 Net groups

| Net(s) | Width | Direction | Driven by | Function |
|--------|-------|-----------|-----------|----------|
| `HBI_AD[15:0]` | 16 | bidir | current master | Multiplexed address (phase A) / data (phase D) |
| `HBI_A[25:16]` | 10 | out | current master | High address, address phase only (32 MB decode reach) |
| `nHBI_ALE` | 1 | out | master | Address-latch enable; U30 latches AD on this edge |
| `HBI_BE[1:0]` | 2 | out | master | Byte-enable, low/high byte of the 16-bit beat |
| `nHBI_RD` / `nHBI_WR` | 2 | out | master | Read / write strobe |
| `nHBI_RDY` | 1 | in | slave | Target ready / wait-state extend |
| `nHBI_REQ_C` / `nHBI_GNT_C` | 2 | CPU↔glue | U1/U30 | CPU bus request/grant |
| `nHBI_REQ_G` / `nHBI_GNT_G` | 2 | KF1↔glue | U2/U30 | GPU bus request/grant |
| `HBI_CLK` | 1 | out | U1 | 33 MHz bus clock (see §4) |
| `nBERR` | 1 | in | U30 | Bus error / decode miss / watchdog |

Byte-enable *encoding* and the address-phase/data-phase handshake are defined once, canonically, in the **HBI Bus Family Protocol Reference**; this board simply wires them. `HBI_BE[1:0]` semantics (00 = both bytes, 01 = low only, 10 = high only, 11 = idle) are frozen here and carried, unchanged in meaning, all the way to HBI/4 on Zenith — the wire count grows, the encoding does not.

### 5.2 Address decode (U30 "Talon-glue")

U30 owns the full physical decode. Windows (bases per the Astra Memory Map & MMIO Register Reference, mirrored here for continuity):

| Base | Size | Select net | Target |
|------|------|-----------|--------|
| `0x0000_0000` | 2 MB | `nCS_DRAM[3:0]` | Main DRAM U10–U13 |
| `0x0800_0000` | up to 4 MB | `nCS_CART` | Talon cart, J1 |
| `0x1E00_0000` | 64 KB | `nCS_MMIO` → `nCS_KF1`,`nCS_SND`,`nCS_PAD` | GPU / audio / pad regs |
| `0x1F00_0000` | 2 KB | `nCS_NEST` | Larke nest-RAM alias (on-die, decode echo only) |
| `0x1FC0_0000` | 128 KB | `nCS_ROM` | Sunrise boot ROM U20 |

The `0x1F00_0000` nest-RAM alias resolves *inside* Larke (the 2 KB scratchpad is on-die); U30 only asserts `nCS_NEST` so external logic-analyzer probes and the ATE can see the cycle. This decode map is the ancestral low-window layout: Corona, Meridian, and Zenith all preserve `0x0000_0000–0x1FFF_FFFF` verbatim so that a trapped Gen4 access decodes correctly two and three generations later. The **Gen6 Backward-Compatibility Deep-Dive** and **Gen7 Backward-Compatibility Deep-Dive** both cite this table as the "known-good" Astra map their trap windows emulate.

### 5.3 MMIO sub-decode

Within the 64 KB `0x1E00_0000` window U30 splits:
- `0x1E00_0000–0x1E00_0FFF` → `nCS_KF1` (KF1 control, sprite table base, palette port)
- `0x1E00_1000–0x1E00_1FFF` → `nCS_SND` (Sanderling voice regs, ADSR, cache window)
- `0x1E00_2000–0x1E00_20FF` → `nCS_PAD` (HPort/1 shift regs, port status)
All MMIO is 16-bit, `nHBI_RDY`-throttled; KF1 palette writes insert 1 wait state, Sanderling voice-table writes insert 2 (ARAM cache fill).

### 5.4 Arbitration and DRAM fairness

U30's arbiter is a two-client round-robin with a display-priority override: `nHBI_REQ_G` from KF1 wins during the active-scan window (KF1 asserts `KF1_ACTIVE` high) so the UMA line-buffer refill never underruns; outside active scan the arbiter is fair round-robin. This is the direct consequence of the no-dedicated-VRAM decision — the fairness knob here is the seed of the geometry-assist bus scheduling documented for Corona. Refresh: U30 issues CAS-before-RAS refresh to all four DRAM banks every 15.6 µs from a `GCLK`-derived counter; refresh steals one HBI slot and asserts `nHBI_RDY` to stall whoever holds the bus.

---

## 6. DRAM subsystem

Population: four 512K×8 fast-page-mode DRAM (U10–U13), 70 ns, arranged as **2 banks × 16-bit** = 2 MB. (The launch BOM debate that set 2 MB over 4 MB is minuted in the **Design-Review Transcript: The Astra RAM-Size Debate**; the Slim board §11 keeps the same 2 MB but on two devices.)

Nets:
- `MA[9:0]` — multiplexed row/col address from U30, series 22 Ω damped, star to all four devices.
- `MD[15:0]` — data, tied to `HBI_AD[15:0]` through U30's bidirectional latch (DRAM never sees the raw HBI multiplex; U30 de-muxes so DRAM sees a clean row/col).
- `nRAS[1:0]` — per-bank row strobe.
- `nCAS[1:0]` — per-byte-lane column strobe (low byte / high byte), so `HBI_BE[1:0]` maps directly to CAS masking for byte writes.
- `nWE` — write enable, common.

Timing (from HBI_CLK, 33 MHz = 30.3 ns/beat): page-hit read = 1 beat + 1 wait = 60.6 ns effective; page-miss (RAS precharge + new row) = 4 beats. Fast-page burst within a row sustains the full 66 MB/s. KF1 sprite fills exploit page mode hard — the blitter walks scanlines row-aligned so a full 128-sprite line stays in one DRAM page where possible.

Test coverage: every `MA`/`MD` net has an ATE node (§10); U30's `MEM_TEST` strap forces a walking-1s pattern at POST that Sunrise reports as POST code `0x21` (pass) / `0x2E` (fail) — code list in the **HSF "Sunrise" Boot ROM & System Software Specification**.

---

## 7. Larke (U1) placement, decoupling, and PALcode strap

Larke is a 447-pin ceramic PGA, 1.55 M transistors, 0.75 µm, ~187 mm² die, in a 63.5 mm cavity-down package with the etched kingfisher lid. It dissipates ~4.9 W at 66 MHz; a bonded aluminum spreader (30 mm sq, 12 mm pin fin) clips to the four corner bosses B1–B4. No fan on the launch board.

Decoupling well: 18× 0.1 µF X7R in a 6×3 grid directly under the socket cavity on L4, plus 4× 10 µF tantalum at the well corners, plus one 100 µF bulk on +3V3_CORE at the VR2 output. `AVDD_PLL` gets its own 10 Ω/10 µF RC island and a dedicated 0.01 µF at the pin — PLL jitter here directly sets HBI_CLK quality for the whole board.

Straps read by Larke at reset (latched on `nRESET_MAIN` rising):
- `PAL_LOCK` (pin B3, pulled high) — boot-locks the console-specific PALcode image; a low here is a factory-only debug mode and is **fused open** on production boards.
- `SYSCFG[1:0]` — `00` = NTSC/60, `01` = PAL/50 timing to KF1; set by region resistor R99 stuff option.
- `GX_EN` (pin AF9, pulled high) — enables the GX packed-MAC instruction group on the integer datapath. This is the physical enable for the SIMD lineage that becomes GX2/GX3/GX4 in later gens; on Astra it is simply tied active and never gated.

The 2 KB on-die **nest RAM** is not a board component — it is internal scratchpad at the `0x1F00_0000` alias. It is called out here only because the ATE and the logic analyzer key off `nCS_NEST` to distinguish nest cycles from DRAM cycles during bring-up.

---

## 8. Kingfisher-1 GPU (U2) and video out

KF1 (HMS-V210, 208-PQFP) is the 2D/sprite blitter: ~33 Mpixel/s fill, 4 KB on-chip line buffer, 128 sprites/line, 4096 colors selected from 15-bit RGB, affine texture-mapped quads. It has no local memory — it is an HBI/1 master into main DRAM (UMA), and its arbitration override (§5.4) is what keeps the line buffer fed.

Video nets:
- `KF1_ACTIVE` — active-scan flag to U30 arbiter (see §5.4).
- `PIX[14:0]` — 15-bit RGB to the video DAC section inside U2; U2 integrates a 3-channel R-2R DAC on-die, so the board carries only the analog output filter.
- `VOUT_Y`, `VOUT_C`/`VOUT_CV` — luma / composite-video to J4 via a 2-pole LC reconstruction filter (L5/C_v, −3 dB at 6.0 MHz).
- `HSYNC`, `VSYNC`, `CBLANK` — sync generation, region-selected by `SYSCFG[1:0]` (§7).

The video analog island shares the star ground with audio at SP1. KF1's programmer-visible sprite/palette/blit model is out of scope here — see the **Kingfisher-1 (KF1) Graphics Programming Guide**. Note for service: KF1's sprite/blit engine is exactly the fallback path KF2 keeps in silicon on Corona, so a dead KF1 primitive and a dead KF2 back-compat sprite mode share a root; the **Astra & Corona Consolidated Errata Sheet** tracks the common edge cases.

---

## 9. Sanderling audio (U3) and analog out

Sanderling (HMS-A08, 100-PQFP): 8-voice PCM/ADPCM wavetable, 8-bit samples to 32 kHz (33.075 kHz ceiling per §4), hardware ADSR, 2 KB on-die sample cache, stereo, no FM.

- Voice tables and sample data live in main DRAM; Sanderling fetches over HBI/1 as a low-priority client — it never contends with KF1 active-scan because its DMA is bursty and small (2 KB cache hides latency). Its `nCS_SND` MMIO block (§5.3) holds the eight voice register banks and the ADSR control.
- `SND_L`/`SND_R` — Sanderling serial audio to U31 (dual 16-bit R-2R DAC).
- U31 output through a 3rd-order Sallen-Key LPF (−3 dB at 15 kHz) to J4 pins 5/6, AC-coupled 10 µF, 1 kΩ bleed.
- Analog supply `AVDD_AUDIO` is π-filtered off +5V0_MAIN; return copper is a poured island tied to digital VSS **only** at SP1 under U31. Ferrite FB3 bridges the two grounds for RF only.

Sanderling's voice-table format is deliberately the base case that Sanderling-2 (Corona) stays compatible with — the Gen4→Gen5 voice-table compatibility is documented in the shared **Sanderling & Sanderling-2 Audio DSP Manual**; on this board it matters only that the DRAM voice-table layout is fixed and ATE-checked.

---

## 10. Connectors, pinouts, and test points

### 10.1 Talon cartridge edge — J1 (62-pin, 0.05" pitch, dual-row)

The Talon cart is mask-ROM, 1–4 MB, mapped at `0x0800_0000`, 8 MB/s, execute-in-place (no seek). Edge finger assignment (odd = top, even = bottom):

| Pins | Net | Notes |
|------|-----|-------|
| 1, 2 | +5V0_MAIN | cart VCC, 500 mA max |
| 3, 4 | GND | |
| 5–26 | `CART_A[21:0]` | 22-bit → 4 MB reach |
| 27–42 | `CART_D[15:0]` | 16-bit, ties to `HBI_AD` via U30 |
| 43 | `nCS_CART` | from U30 decode |
| 44 | `nCART_OE` | read strobe |
| 45 | `nCART_WE` | save-SRAM write (battery carts only) |
| 46 | `CART_SAVE_VBAT` | on-cart battery sense, pulled to `nBERR` if <2.4 V |
| 47 | `CART_PRESENT` | grounded on cart, wakes U30 detect + Sunrise cart path |
| 48 | `CART_REGION` | region key strap read by Sunrise |
| 49–60 | GND (guard) | interleaved ground guard for the data group |
| 61, 62 | +5V0_MAIN | |

`CART_PRESENT` (pin 47) is the net Sunrise polls to run cart-detect at boot; the same mechanism is what Corona's retained Talon-2 slot uses to trigger the "Sunrise-in-a-box" compat PALcode — the physical pin function is frozen so a Gen4 cart seats and detects identically in a Gen5 slot.

### 10.2 HPort/1 controller ports — J2, J3 (7-pin mini-DIN)

HPort/1 is synchronous serial. HC-1 "Merlin pad": D-pad, 4 face + 2 secondary buttons, Select/Start.

| Pin | Net | Function |
|-----|-----|----------|
| 1 | +5V0_MAIN | pad VCC, 60 mA |
| 2 | `HP_CLK` | 250 kHz shift clock from U30 |
| 3 | `HP_LATCH` | parallel-load strobe |
| 4 | `HP_DATA` | serial button stream, open-drain, 4.7k pull |
| 5 | `HP_SENSE` | pad-present / type ID |
| 6 | GND | |
| 7 | shield | chassis, RC to GND |

The button report order (D-pad, then face 1–4, then secondary L/R, then Select/Start) is fixed in the HPort/1 shift order. The **Kingfisher easter egg** trigger — **Down + Select + both secondary buttons** — is decoded from this exact bit pattern; the boot ROM watches the raw `HP_DATA` frame during the first ~2 s. Because the report order is frozen here, the identical combo survives into every later HPort generation's back-compat framing.

### 10.3 A/V out — J4 (8-pin DIN)

| Pin | Net |
|-----|-----|
| 1 | `VOUT_CV` composite video |
| 2 | GND (video) |
| 3 | `VOUT_Y` luma (S-video option) |
| 4 | `VOUT_C` chroma (S-video option) |
| 5 | `SND_L` line-out left |
| 6 | `SND_R` line-out right |
| 7 | GND (audio, from SP1) |
| 8 | +5V0_MAIN (RF-modulator accessory power, 100 mA) |

### 10.4 Test points and straps

| TP/Strap | Net | Purpose |
|----------|-----|---------|
| TP1 | +5V0_MAIN | rail check, 5.00 ±0.15 V |
| TP2 | +3V3_CORE | 3.30 ±0.10 V |
| TP3 | +3V3_IO | 3.30 ±0.10 V |
| TP4 | AVDD_PLL | PLL supply ripple <10 mV pp |
| TP5 | HBI_CLK | 33 MHz scope point, 50 Ω pad |
| TP6 | CCLK_MON | Larke ÷4 core-clock monitor (16.5 MHz) |
| TP7 | SYS_PG | power-good, high = rails up |
| TP8 | nRESET_MAIN | reset dome, low-active |
| TP9 | SP1 | analog/digital star-ground reference |
| TP10 | nBERR | bus-error scope point |
| J6 | `LARKE_ICE[4:0]` | 5-pin ICE header, PALcode debug (factory) |
| SW-STRAP | `MEM_TEST` | forces POST walking-1s (§6) |

The `LARKE_ICE` header (J6) is the only path to a non-boot-locked PALcode load and is **depopulated + fuse-cut** on retail boards; its presence is the field service tell for an engineering unit.

---

## 11. Astra Slim (HES-MB-405 "Vega-S", 1993) — revision delta

The 1993 **Astra Slim** cost-reduces the board to a single-chip-glue design and ships **Sunrise v1.4**. It is electrically identical at every programmer-visible and connector-visible net — same HBI/1 map, same J1/J2/J3/J4 pinouts, same egg — so no title and no cart can tell the boards apart. The changes are BOM/layout only:

1. **Glue consolidation.** U30 (HGL-1 "Talon-glue", 160-PQFP) is replaced by **U30S "HGL-2S" (HMS-G02, 100-PQFP)**, which folds the address decoder, HBI arbiter, DRAM controller + refresh, HPort shift engine, and the MMIO sub-decode into one die. The three discrete transceiver/latch parts (U32/U33/U34 on Rev C) are absorbed. Net names are preserved 1:1; only the RefDes and package move. Board shrinks 214×168 → 180×150 mm.

2. **DRAM halved in device count.** Two 1M×8 FPM parts replace four 512K×8 — still 2 MB, still 2 banks × 16-bit, `nCAS[1:0]` byte-lane scheme unchanged. `MEM_TEST`/POST code `0x21` unchanged.

3. **Power tree simplified.** VR1/VR2 (two LM2576) collapse to a single **synchronous buck (VR1S)** generating +5V0_MAIN, with +3V3_CORE and +3V3_IO now from two small LDOs off +5V0_MAIN. The `PG_SEQ` sequencing moves into U30S. Peak budget drops to ~9 W (no separate 3.3 V switcher, cooler Larke bin at the same 66 MHz on a tightened 0.75 µm process).

4. **Larke unchanged.** Still HMS-1064A-66, 66 MHz, GX enabled, PAL_LOCK fused. The spreader shrinks to a 22 mm passive slug — Slim's lower rail losses drop U1 case temp ~6 °C.

5. **Sunrise v1.4.** Adds the U30S register-init table and a Slim board-ID byte at `0x1FC0_0000+0x7F` (reads `0x54`='T' for the Talon-glue-2 board; Rev C reads `0x53`='S'). Byte is advisory only; the egg, cart detect, and POST codes are identical. Details in the **HSF "Sunrise" Boot ROM & System Software Specification**, §Slim addendum.

No schematic change on Slim touches an externally observable interface — which is the whole point: the Slim is a manufacturing revision, not a platform revision, and nothing downstream in the compat chain (the Corona Talon-2 slot, the Meridian and Zenith trap windows) needs to know which Astra board it is emulating.

---

## 12. Signal-integrity and layout notes (assembly/service)

- HBI_AD[15:0] is the noisiest group (it multiplexes address and data at 33 MHz and is driven by two masters). Routed on L1 over the L2 ground plane, 55 Ω single-ended, 33 Ω series at each driver, guarded from the video group by ground fill.
- Keep the analog island (KF1 video filter + Sanderling + U31) south-east of SP1; never route a digital net across the AVDD_AUDIO pour. The one legal crossing is FB3 (RF bridge).
- Larke's `AVDD_PLL` island (§7) is the highest-value SI feature on the board — a noisy PLL rail shows up as HBI_CLK jitter and random `nBERR` at TP10. First service check on intermittent bus faults: TP4 ripple, then TP5 clock quality.
- DRAM `MA[9:0]` fan-out is star from U30/U30S with 22 Ω damping; a reflection here presents as POST `0x2E` on marginal parts. Reseat/reball before condemning U30.

---

## 13. Cross-references

- **Astra Hardware Architecture Overview** — the block-level companion to this net-level sheet (UMA, boot flow, HBI/1 rationale).
- **Astra Memory Map & MMIO Register Reference** — authoritative window bases and register bits; §5.2/§5.3 mirror it.
- **HBI Bus Family Protocol Reference (HBI/1–HBI/4)** — transaction phases and byte-enable encoding this board realizes.
- **HSF "Sunrise" Boot ROM & System Software Specification** — POST codes, cart detect, egg decode, Slim addendum.
- **Kingfisher-1 (KF1) Graphics Programming Guide** / **Sanderling & Sanderling-2 Audio DSP Manual** — device programming.
- **Astra Developer SDK & Programming Guide** — HABI-1 conventions the boot path assumes.
- **Design-Review Transcript: The Astra RAM-Size Debate** — why §6 is 2 MB.
- **Astra & Corona Consolidated Errata Sheet** — silicon/board errata against this schematic.
- **Meridian Mainboard Textual Schematic & Board Description** / **Zenith Mainboard & Router Fabric Textual Schematic** — the sibling board sheets that inherit this document's decode map, clock-ratio math, and star-ground discipline.

*End of Manifest #30. — Board eng. sign-off: Castellano, arch. review: Vosburgh. "The errata sheet is the product."*
