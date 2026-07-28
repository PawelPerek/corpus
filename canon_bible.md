# HALCYON CONSOLE LINE — CANON BIBLE

**Document class:** Ground-truth reference (CANON). Revision 1.0, sealed 2007-Q1.
**Authority:** Every codename, part number, clock, capacity, and date in this file is law. Downstream manuals, schematics, postmortems, and RFCs must not contradict it. Where a later document needs a number this file does not give, it may invent one — but it may never overwrite one this file sets.

---

## SECTION 1 — THE COMPANY

**Halcyon Microsystems, Inc.** (HMS). Incorporated 1985 in Nashua, New Hampshire; console division ("Halcyon Entertainment Systems," HES) spun up 1989. The founding core were seven ex-Digital Equipment Corporation engineers out of the Hudson (MA) fab and the Maynard mill — chiefly **Dr. Elaine Vosburgh** (architecture) and **R. T. "Cass" Castellano** (systems/firmware), whose initials and habits recur throughout the line as easter eggs.

**Origin thesis.** HMS bet that a real 64-bit RISC — DEC's Alpha — could be cost-reduced into a games machine a full hardware generation before anyone else tried 64-bit at the living-room price point. In 1990 HMS signed a perpetual ISA license with DEC covering the Alpha AXP instruction set and the right to fabricate cut-down derivatives, on condition HMS never shipped Alpha parts into the workstation/server market. That covenant is why every Halcyon CPU is Alpha-accurate at the ISA level but carries console-only microarchitecture, custom part numbers, and graphics/DSP extensions DEC never made.

**Culture.** Engineering-supremacist, documentation-obsessed, allergic to marketing. Internal law is "the errata sheet is the product." Codename discipline is strict: **consoles are named for stars/constellations, silicon is named for New England birds, firmware is named for times of day.** The company mascot and logo is the common kingfisher (*Alcedo atthis*, the literal "halcyon" bird); a kingfisher silhouette is etched on every die and hidden in every boot ROM.

**Rivals.**
- **Tsukumo Denki (TDK-Games / "Tsukumo")** — Osaka. The dominant incumbent across all four generations; sprite-and-then-polygon houses, custom in-house silicon, aggressive pricing. Halcyon's permanent nemesis.
- **Brightwater Corp.** — Redmond-adjacent US software giant that entered hardware in the 6th generation with a commodity-x86 box, undercutting Halcyon's custom-silicon economics and triggering the strategic crisis that shapes the 7th-gen design (see ADR-703 in the manifest).

---

## SECTION 2 — THE FOUR CONSOLES

Shared conventions used below:
- **HBI** = *Halcyon Bus Interconnect*, the coherent-ish system bus protocol introduced in Gen 4 and carried, widened, forward. Versions: HBI/1 (Gen4), HBI/2 (Gen5), HBI/3 (Gen6, split-transaction), HBI/4 (Gen7, on-die router).
- **HABI** = *Halcyon Application Binary Interface*, the calling convention/syscall gate. HABI-1 (Gen4/5, register-window-free Alpha std) carries forward binary-compatibly; HABI-2 (Gen6/7) is a superset that still honors HABI-1 traps for back-compat.
- **Firmware line** = *Halcyon System Firmware (HSF)*, boot ROM + runtime, codenamed for times of day: **Sunrise** (G4), **Daybreak** (G5), **Noonlight** (G6), **Gloaming** (G7).
- **Recurring boot easter egg — "the Kingfisher":** holding **Down + Select + both shoulder/secondary buttons** at cold boot draws a kingfisher and scrolls the seven founders' initials. Present on all four consoles; the trigger button-combo is preserved by the back-compat layer so it works even when a later console boots an earlier title.

### 2.1 — Fourth Generation

**Product:** Halcyon **Astra** · **Codename: Vega** · Launch **1991** · 4th generation.

- **CPU — HMS-1064 "Larke"** (cut-down 21064/EV4-class).
  - Alpha AXP, 64-bit, **dual-issue in-order**, 7-stage integer / 10-stage FP pipeline. Stock-EV4 heritage: same issue rules, same bypasses; HMS deletes the second FP pipe to save area.
  - **66 MHz** at launch (0.75 µm CMOS). L1: **8 KB I-cache + 8 KB D-cache**, direct-mapped, write-through; **no L2** (cost). **1.55 M transistors**, ~187 mm².
  - **Console deviations:** (a) an added **"GX" instruction group** — packed 16-bit integer multiply-accumulate and saturating add on the integer datapath (the seed of what becomes SIMD in later gens); (b) a **2 KB on-die scratchpad** ("nest RAM") mapped at a fixed physical window for tight display-list loops; (c) hardware **PALcode** ("privileged architecture library") image is console-specific and boot-locked.
  - Part marking: **HMS-1064A-66**.
- **GPU — "Kingfisher-1" (KF1 / part HMS-V210).** Sprite-and-tile 2D blitter with early affine texture-mapped quads. **~33 Mpixel/s** fill, 4 KB on-chip line buffer, hardware for 128 sprites/line, 4096-color palette from 15-bit RGB. Shares HBI/1 with the CPU; no dedicated VRAM — draws into main RAM (UMA).
- **Memory:** **2 MB** main **DRAM** (fast-page-mode), 16-bit HBI/1 bus @ 33 MHz → **66 MB/s** peak. Address map: `0x0000_0000` RAM, `0x1F00_0000` nest-RAM alias, `0x1FC0_0000` boot ROM, `0x1E00_0000` MMIO (GPU/audio/pad registers).
- **Audio — "Sanderling" DSP (HMS-A08).** 8-voice PCM/ADPCM wavetable, 8-bit samples @ up to 32 kHz, hardware ADSR, 2 KB sample cache, stereo. No FM.
- **Storage/media:** **Cartridge** — "**Talon**" cart, mask-ROM, **1–4 MB**, memory-mapped at `0x0800_0000`, **8 MB/s** (no seek, zero-latency execute-in-place). Save via optional on-cart battery SRAM.
- **I/O & controllers:** peripheral bus **"HPort/1"** (synchronous serial). Controller **HC-1 "Merlin pad"** — D-pad, 4 face + 2 secondary buttons, Select/Start. 2 controller ports.
- **Boot ROM / system software:** **HSF "Sunrise" v1.x**, 128 KB, in `0x1FC0_0000`. PALcode + splash + Kingfisher egg.
- **Headline:** 1.55 M transistors (CPU) / 0.75 µm; system introduces HBI/1, HABI-1, HPort/1, Talon carts, the Kingfisher egg, and the GX MAC ops — every one of which is referenced by later gens.

### 2.2 — Fifth Generation

**Product:** Halcyon **Corona** · **Codename: Rigel** · Launch **1996** · 5th generation.

- **CPU — HMS-5164 "Sparrow"** (21164/EV5-class).
  - Alpha AXP, **quad-issue in-order**, 7-stage int / 9-stage FP, two integer + two FP pipes. Stock-EV5 heritage: the signature **on-chip 3-level cache**.
  - **200 MHz** (0.35 µm). L1: **8 KB I + 8 KB D** (dual-ported D). **L2 ("Scache"): 96 KB** on-die, 3-way. Optional off-die L3 **not** fitted (cost). **9.6 M transistors**, ~299 mm².
  - **Console deviations:** (a) the GX group is promoted to a real **64-bit SIMD unit, "GX2"** — packed 8×8-bit / 4×16-bit / 2×32-bit integer ALU + MAC, plus a fixed-point 4×16 dot-product for lighting; (b) scratchpad grown to **16 KB "nest-2"**, now with DMA to/from the GPU; (c) a **geometry-assist mode** where GX2 feeds transformed vertices straight into HBI/2.
  - Part marking: **HMS-5164B-200**.
- **GPU — "Kingfisher-2" (KF2 / HMS-V520).** True 3D: textured, perspective-correct triangles, Gouraud shading, Z-buffer, bilinear filtering. **~150 Mpixel/s** fill, **~1.2 M tri/s** (with CPU geometry-assist), **4 MB** dedicated **RDRAM-class** VRAM in a **32-bit** window. Hardware alpha blend + fog. Evolves KF1's blitter into a fallback 2D path (used by back-compat).
- **Memory:** **4 MB** main **EDO DRAM** + **4 MB** GPU VRAM. HBI/2 widened to **32-bit @ 66 MHz → 264 MB/s**. Map preserves Gen4 layout (RAM/ROM/MMIO windows at the same base offsets, sizes grown) so HABI-1 code sees a familiar world.
- **Audio — "Sanderling-2" DSP (HMS-A16).** **24-voice**, 16-bit PCM/ADPCM @ 44.1 kHz, hardware reverb/chorus, 8-tap FIR per voice, **512 KB** dedicated ARAM. Streams samples over HBI/2 DMA.
- **Storage/media:** **Magneto-optical** — "**Halo-MO**" disc, **540 MB**, **1.4 MB/s** sustained, ~200 ms seek. Drive part **HMS-D54**. A **Talon-2 cart slot** is retained on the mainboard for save-data and for booting Gen4 Talon carts (back-compat).
- **I/O & controllers:** **HPort/2** (faster serial, hot-plug). Controller **HC-2 "Kestrel pad"** — adds two analog shoulder triggers + an analog thumbstick; still exposes the HC-1 button map underneath. 2 ports + expansion header for a 4-port "Covey" tap.
- **Boot ROM / system software:** **HSF "Daybreak" v2.x**, 512 KB. Includes the **Gen4 compatibility PALcode** ("Sunrise-in-a-box") that the back-compat layer swaps in when a Talon cart is detected.
- **Headline:** 9.6 M transistors / 0.35 µm; first optical media; GX2 SIMD; keeps HABI-1, HBI (widened), HPort, cart slot, Kingfisher egg.

### 2.3 — Sixth Generation

**Product:** Halcyon **Meridian** · **Codename: Antares** · Launch **2000** · 6th generation.

- **CPU — HMS-6264 "Osprey"** (21264/EV6-class).
  - Alpha AXP, **out-of-order, 4-wide** superscalar, 80-entry ROB, 7-stage, register-renamed, with EV6's aggressive **local/global tournament branch predictor**. This is the line's first OoO core.
  - **600 MHz** (0.18 µm). L1: **64 KB I + 64 KB D** (2-way, virtually indexed). **L2: 256 KB** on-die, 8-way. **17.5 M transistors** logic (~130 M with L2 arrays), ~185 mm².
  - **Console deviations:** (a) **GX3** SIMD widened to **128-bit** (2×64-bit datapath fused), adds packed FP16/FP32 vector ops for T&L; (b) scratchpad becomes a **32 KB software-managed "aerie" cache** with explicit prefetch DMA; (c) a **"back-compat trap window"** in PALcode that catches HABI-1 syscalls and Gen4/Gen5 MMIO addresses and re-vectors them to emulation/HLE handlers (the mechanism the Gen6 back-compat deep-dive documents at length).
  - Part marking: **HMS-6264C-600**.
- **GPU — "Kingfisher-3" (KF3 / HMS-V630).** Programmable-ish fixed-function pixel pipeline: 4 pixel pipes, multitexture (2 tex/pass), hardware T&L unit ("Talon-TL"), cube maps, per-pixel fog. **~1.6 Gpixel/s** fill, **~25 M tri/s**, **32 MB** DDR VRAM, **128-bit** GPU bus → **5.3 GB/s**. Directly succeeds KF2; retains KF2's 2D/blit and KF1 sprite fallbacks in silicon for two-generations-back back-compat.
- **Memory:** **32 MB** unified **DDR SDRAM** @ 200 MHz, **HBI/3 split-transaction**, **128-bit** → **6.4 GB/s**. New high memory map above `0x8000_0000` for the OoO core; the legacy `0x0000_0000–0x1FFF_FFFF` windows are preserved verbatim so trapped Gen4/5 accesses land correctly.
- **Audio — "Plover" DSP (HMS-A64).** **64-voice**, 48 kHz, programmable microcode (first user-programmable audio DSP in the line), Dolby-style 5.1 downmix, **hardware AC-3 decode**, 2 MB ARAM. Runs Sanderling-2 voice tables in a compatibility microcode bank.
- **Storage/media:** **DVD-ROM** — "**Aperture**" drive (HMS-D47), **4.7 GB**, **11 MB/s** (8×), region-coded. Reads Gen5 **Halo-MO** discs via a dual-pickup sled for back-compat. **8 MB** removable **flash "Acorn" memory card** on HPort.
- **I/O & controllers:** **HPort/3** = **USB-derived** 12 Mb/s serial (still speaks HPort/2 framing for old pads). Controller **HC-3 "Harrier pad"** — dual analog sticks, analog face buttons, rumble. 4 built-in ports.
- **Boot ROM / system software:** **HSF "Noonlight" v3.x**, 2 MB flash (field-updatable — a first). Carries **Daybreak-compat** and **Sunrise-compat** PALcode images.
- **Headline:** ~130 M transistors / 0.18 µm; OoO Alpha; DVD; programmable audio; field-updatable firmware; back-compat now spans **two** prior generations.

### 2.4 — Seventh Generation

**Product:** Halcyon **Zenith** · **Codename: Polaris** · Launch **2006** · 7th generation.

- **CPU — HMS-7364 "Goshawk"** (21364/EV7-class).
  - Alpha AXP, OoO 4-wide (Osprey-derived core) with EV7's headline feature: **on-die memory controllers + an on-die router** for glueless scaling. Halcyon ships **two Goshawk cores** on one die tied by the on-die router (the line's only multi-core part).
  - **1.4 GHz** (0.13 µm). Per core: L1 **64 KB I + 64 KB D**; **shared L2: 1.75 MB** on-die, 7-way (EV7's signature 1.75 MB Scache). **~152 M transistors** logic, die ~397 mm².
  - **Console deviations:** (a) **GX4** SIMD adds FMA and a 4×4 matrix-transform op; (b) each core keeps a **64 KB aerie** scratchpad; (c) the on-die router exposes an **"RBox" coherency window** to the GPU so CPU and GPU share L2-coherent memory; (d) PALcode hosts the **full three-generation back-compat stack** (Noonlight/Daybreak/Sunrise images selectable at boot).
  - Part marking: **HMS-7364D-1400**.
- **GPU — "Kingfisher-4" (KF4 / HMS-V740).** Unified-ish programmable shaders (vertex + pixel), 8 shader pipes, floating-point framebuffer, hardware shadow maps. **~6 Gpixel/s**, **~120 M tri/s**, **256 MB** GDDR VRAM, **256-bit** → **22 GB/s**. Retains KF3/KF2/KF1 fixed-function fallbacks for back-compat rendering.
- **Memory:** **256 MB** unified **GDDR** via the **on-die controller**, **256-bit**, **~22 GB/s** system + coherent GPU access over the RBox. HBI/4 is now the on-die router fabric; external HBI/3 bridge retained for legacy peripheral MMIO decode (and thus for trapped Gen4/5 addresses).
- **Audio — "Plover-2" DSP (HMS-A96).** **128-voice**, programmable, 96 kHz, 7.1, real-time convolution reverb, **hardware AC-3 + DTS decode**, 4 MB ARAM. Runs Plover and Sanderling-2 compat banks.
- **Storage/media:** **Dual-format optical + HDD.** "**Aperture-2**" drive (HMS-D95) reads a proprietary **"Halo-BD" blue-laser disc, 25 GB, 36 MB/s**, and is backward-read-compatible with Gen6 DVD and Gen5 Halo-MO (triple-pickup sled). Internal **40 GB "Rookery" HDD** (HMS-H40) for installs, caching, and save data. **Acorn-2** flash cards over USB/HPort/4.
- **I/O & controllers:** **HPort/4** = **USB 2.0** (480 Mb/s) + wireless RF dock; still enumerates HPort/3 devices. Controller **HC-4 "Peregrine pad"** — wireless, dual analog, pressure face buttons, motion sensor, rumble. Up to 4 wireless + 2 wired.
- **Boot ROM / system software:** **HSF "Gloaming" v4.x**, 8 MB flash, network-updatable, with a full **HLE menu OS**. Bundles Noonlight/Daybreak/Sunrise compat images.
- **Headline:** dual-core Alpha, on-die memory controller + router, ~152 M transistor logic / 0.13 µm; blue-laser + HDD; three generations of back-compat in one box.

---

## SECTION 3 — CROSS-GENERATION LINEAGE

The line is deliberately a single evolving platform, not four unrelated boxes. The load-bearing continuities downstream documents must honor:

1. **The Alpha ISA spine.** All four CPUs are ISA-accurate Alpha AXP. Integer/FP base instructions and PALcode privilege model are identical across gens; only microarchitecture (in-order→OoO→dual-core) and the GX SIMD extensions differ. A user-mode integer/FP binary from 1991 is legal on 2006 silicon; only I/O and timing change.

2. **HABI ABI carry-forward.** HABI-1 (Gen4/5) is a strict subset of HABI-2 (Gen6/7). Syscall gate numbers, register conventions, and struct layouts from HABI-1 are frozen and honored by every later PALcode via the **back-compat trap window** (Gen6) / **three-image compat stack** (Gen7).

3. **HBI bus family.** HBI/1→/2→/3→/4 keep the same transaction *semantics* (address phase, byte-enable encoding, MMIO decode map) while widening data path and adding split-transaction (G6) then on-die routing (G7). Legacy MMIO windows at their **original base addresses** are preserved in every memory map so trapped old-console accesses decode correctly.

4. **Backward compatibility, concretely.**
   - **Gen5 runs Gen4** via a retained **Talon cart slot** + the **"Sunrise-in-a-box" compat PALcode**; KF2 falls back to its KF1-derived sprite/blit path.
   - **Gen6 runs Gen5 and Gen4** via the **back-compat trap window** (HLE of old MMIO + HABI-1 traps), a **dual-pickup optical sled** that reads Halo-MO, a retained cart reader path, and KF3's in-silicon KF2/KF1 fallback pipelines.
   - **Gen7 runs Gen6/5/4** via the **three-image compat stack** in Gloaming PALcode, a **triple-pickup sled** (Halo-BD/DVD/Halo-MO), KF4's fixed-function fallbacks, and the RBox coherency window used to emulate older UMA behavior.

5. **Codename families as reference hooks.** Stars for consoles (Vega→Rigel→Antares→Polaris), New England birds for silicon (Larke→Sparrow→Osprey→Goshawk CPUs; Kingfisher-1..4 GPUs; Sanderling→Plover audio), times of day for firmware (Sunrise→Daybreak→Noonlight→Gloaming). The **"Talon"** name recurs deliberately: Gen4 cartridge → Gen5 "Talon-2" save slot → Gen6 "Talon-TL" GPU transform unit, a thread later docs can trace.

6. **The Kingfisher easter egg.** Identical trigger (Down+Select+both secondary buttons) on all four consoles; the compat layers preserve the combo so booting a Gen4 title on a Gen7 machine still yields the Gen4 kingfisher. Service and back-compat manuals use the egg as a canonical "is the compat PALcode live?" diagnostic.

7. **GX SIMD lineage.** GX (Gen4 integer MAC) → GX2 (Gen5 64-bit) → GX3 (Gen6 128-bit FP) → GX4 (Gen7 FMA + matrix). Opcodes are additive: GX code from an earlier gen executes unchanged on later GX units.

8. **Nest/aerie scratchpad thread.** Fixed-window on-die scratchpad ("nest" 2KB→16KB, "aerie" 32KB→64KB) persists at a stable architectural role (tight display/audio loops), letting engine code techniques carry forward.

---

## SECTION 4 — TIMELINE

- **1985** — Halcyon Microsystems incorporated (Nashua, NH).
- **1989** — Halcyon Entertainment Systems division formed.
- **1990** — Perpetual Alpha AXP ISA license signed with DEC (console-only covenant).
- **1991** — **Astra (Vega)** launches. HMS-1064 "Larke" @66 MHz, 2 MB, Talon carts. HBI/1, HABI-1, HPort/1, Sunrise, Kingfisher egg debut.
- **1993** — **Astra Slim** revision (cost-reduced board, single-chip glue, Sunrise v1.4).
- **1994** — Astra Talon carts hit 4 MB; peak install base.
- **1996** — **Corona (Rigel)** launches. HMS-5164 "Sparrow" @200 MHz, 4+4 MB, Halo-MO discs. GX2 SIMD; Daybreak carries Gen4 compat.
- **1997** — "Covey" 4-player tap ships; Sanderling-2 microcode audio SDK released.
- **1998** — **Corona Duo** revision (integrated MO drive controller, quieter sled, Daybreak v2.3).
- **1999** — Astra discontinued.
- **2000** — **Meridian (Antares)** launches. HMS-6264 "Osprey" @600 MHz (first OoO Alpha in the line), 32 MB, DVD. Programmable Plover audio; field-updatable Noonlight; two-generation back-compat.
- **2001** — Brightwater Corp. enters with an x86 console; margin war begins (see ADR-703).
- **2002** — **Meridian revision B** (0.15 µm Osprey shrink, HMS-6264C2 @733 MHz option in later SKUs kept OFF spec for base compat; canonical base remains 600 MHz).
- **2003** — Corona discontinued; online service "Halcyon Net" launches on Meridian.
- **2006** — **Zenith (Polaris)** launches. Dual-core HMS-7364 "Goshawk" @1.4 GHz, on-die memory controller + router, 256 MB, Halo-BD + 40 GB HDD. Three-generation back-compat; Gloaming menu OS.
- **2007** — Meridian discontinued. Canon Bible Rev 1.0 sealed. Zenith mid-life "Slim + 120 GB Rookery" revision planned.

---

## SECTION 5 — THE DOCUMENTATION MANIFEST

Format: **#. Title — [document type] — [generation(s)] — scope.** Entries marked ⇄ are explicitly cross-generational.

1. **Halcyon Astra Hardware Architecture Overview** — architecture overview — G4 — full-system block architecture, HBI/1, UMA, boot flow.
2. **Halcyon Corona Hardware Architecture Overview** — architecture overview — G5 — HBI/2, VRAM split, MO subsystem, geometry-assist path.
3. **Halcyon Meridian Hardware Architecture Overview** — architecture overview — G6 — OoO core, split-transaction HBI/3, DVD, programmable audio.
4. **Halcyon Zenith Hardware Architecture Overview** — architecture overview — G7 — dual-core, on-die router/RBox, GDDR, HDD, blue-laser.
5. **HMS-1064 "Larke" Programmer's Reference Manual** — CPU PRM — G4 — Alpha base ISA subset, GX MAC ops, PALcode, nest-RAM.
6. **HMS-5164 "Sparrow" Programmer's Reference Manual** — CPU PRM — G5 — EV5 pipeline, GX2 SIMD, Scache, geometry-assist.
7. **HMS-6264 "Osprey" Programmer's Reference Manual** — CPU PRM — G6 — OoO execution, renaming, tournament predictor, GX3, back-compat trap window.
8. **HMS-7364 "Goshawk" Programmer's Reference Manual** — CPU PRM — G7 — dual-core, on-die MC/router, GX4 FMA/matrix, RBox coherency.
9. **Alpha AXP Console Subset & GX SIMD Extension Reference** ⇄ — register-reference / ISA table — G4–G7 — the frozen ISA subset and additive GX opcode maps across all four cores.
10. **Kingfisher-1 (KF1) Graphics Programming Guide** — GPU programming guide — G4 — sprites, tiles, affine quads, palette, line buffer.
11. **Kingfisher-2 (KF2) Graphics Programming Guide** — GPU programming guide — G5 — textured triangles, Z-buffer, filtering, fog, CPU geometry feed.
12. **Kingfisher-3 (KF3) Graphics Programming Guide** — GPU programming guide — G6 — HW T&L (Talon-TL), multitexture, cube maps, pixel pipeline.
13. **Kingfisher-4 (KF4) Graphics Programming Guide** — GPU programming guide — G7 — programmable shaders, FP framebuffer, shadow maps, RBox-shared memory.
14. **Astra Memory Map & MMIO Register Reference** — memory-map / register reference — G4 — RAM/ROM/MMIO windows, GPU/audio/pad registers.
15. **Corona Memory Map & MMIO Register Reference** — memory-map / register reference — G5 — widened map, VRAM/ARAM windows, preserved legacy offsets.
16. **Meridian Memory Map & MMIO Register Reference** — memory-map / register reference — G6 — high memory above 0x8000_0000, legacy low-window preservation.
17. **Zenith Memory Map & Router Fabric Reference** — memory-map / register reference — G7 — on-die router address space, coherent GPU window, legacy bridge decode.
18. **Sanderling & Sanderling-2 Audio DSP Manual** ⇄ — audio-DSP manual — G4/G5 — voice engine, ADPCM, ADSR, ARAM, Gen4→Gen5 voice-table compatibility.
19. **Plover / Plover-2 Programmable Audio DSP Manual** ⇄ — audio-DSP manual — G6/G7 — microcode model, 5.1/7.1, AC-3/DTS, Sanderling-2 compat bank.
20. **HSF "Sunrise" Boot ROM & System Software Specification** — boot-ROM/system-software spec — G4 — PALcode image, boot sequence, Kingfisher egg, cart detect.
21. **HSF "Daybreak" Boot ROM & System Software Specification** — boot-ROM/system-software spec — G5 — Daybreak runtime + Sunrise-in-a-box compat PALcode.
22. **HSF "Noonlight" Field-Updatable Firmware Specification** — boot-ROM/system-software spec — G6 — flash update protocol, compat image loader, Halcyon Net stack.
23. **HSF "Gloaming" Menu OS & Firmware Specification** — boot-ROM/system-software spec — G7 — HLE menu OS, three-image compat stack, network update.
24. **Astra Developer SDK & Programming Guide** — SDK/dev guide — G4 — toolchain, HABI-1 conventions, display-list idioms, cart mastering.
25. **Corona Developer SDK & Programming Guide** — SDK/dev guide — G5 — GX2 vectorization, MO streaming, geometry-assist engine patterns.
26. **Meridian Developer SDK & Programming Guide** — SDK/dev guide — G6 — OoO scheduling tips, aerie prefetch, Plover microcode authoring, DVD streaming.
27. **Zenith Developer SDK & Programming Guide** — SDK/dev guide — G7 — dual-core threading, RBox coherency, shader pipeline, HDD install/cache model.
28. **HABI-1 → HABI-2 ABI Reference & Migration Guide** ⇄ — ABI/register reference — G4–G7 — calling convention, syscall gates, struct layouts, forward-compat guarantees.
29. **HBI Bus Family Protocol Reference (HBI/1–HBI/4)** ⇄ — bus/register reference — G4–G7 — transaction phases, byte-enable encoding, split-transaction, on-die routing.
30. **Astra Mainboard Textual Schematic & Board Description** — schematic/board description — G4 — chip placement, HBI/1 traces, power tree, connector pinouts.
31. **Meridian Mainboard Textual Schematic & Board Description** — schematic/board description — G6 — Osprey/KF3/Plover placement, DVD sled interface, power/thermal tree.
32. **Zenith Mainboard & Router Fabric Textual Schematic** — schematic/board description — G7 — dual-core die, on-die router pinout, GDDR routing, HDD/optical interfaces.
33. **Astra & Corona Consolidated Errata Sheet** ⇄ — errata sheet — G4/G5 — silicon bugs, workarounds, GX/GX2 edge cases, MO drive timing errata.
34. **Meridian Errata Sheet (Osprey/KF3/Noonlight)** — errata sheet — G6 — OoO hazards, trap-window corner cases, DVD region/firmware errata.
35. **Zenith Errata Sheet (Goshawk/KF4/Gloaming)** — errata sheet — G7 — dual-core coherency errata, RBox hazards, compat-stack quirks.
36. **Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian** ⇄ — back-compat deep-dive — G6→G4/G5 — trap window, MMIO HLE, dual-pickup sled, KF fallbacks, Kingfisher-egg validation.
37. **Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith** ⇄ — back-compat deep-dive — G7→G4/G5/G6 — three-image compat stack, triple-pickup sled, RBox legacy UMA emulation.
38. **ADR-703: Custom Alpha Silicon vs. Commodity x86 for the Seventh Generation** ⇄ — architecture decision record — G6/G7 — the Brightwater-driven build-vs-buy debate and the decision to stay on Alpha.
39. **RFC-611: On-Die Memory Controller & Router Adoption for Goshawk** — internal RFC — G7 — proposal, alternatives (off-die northbridge), coherency implications, back-compat risk.
40. **Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion** ⇄ — incident/field-failure postmortem — G5 (with G4 cart-slot findings) — RMA data, root cause, revision-B fixes.
41. **Design-Rationale Essay: Why Stars, Birds, and Times of Day — The Halcyon Codename System** ⇄ — design-rationale essay — G4–G7 — the naming taxonomy and its use as a cross-gen reference discipline.
42. **Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)** ⇄ — tradeoff analysis — G5/G6 — area, power, cost, and dev-effort tradeoffs of moving to OoO.
43. **Design-Review Transcript: The Astra RAM-Size Debate (2 MB vs. 4 MB, 1990)** — design-review debate transcript — G4 — the launch-BOM argument that set the 2 MB baseline every later map inherits.
44. **Engineering Retrospective: Fifteen Years on Alpha, 1991–2006** ⇄ — engineering retrospective — G4–G7 — what carried forward, what was abandoned, lessons across the whole line.
45. **Service & Repair Manual: Zenith (Goshawk) — Diagnostics, Compat-Stack Faults & Board Swaps** ⇄ — service/repair manual — G7 (with G4–G6 compat diagnostics) — POST codes, Kingfisher-egg compat test, HDD/optical service, legacy-title fault trees.
