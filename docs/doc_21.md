# HSF "Daybreak" Boot ROM & System Software Specification

**Manifest #21 · Halcyon System Firmware (HSF)**
**Applies to:** Halcyon **Corona** (codename **Rigel**), 5th generation · CPU **HMS-5164B-200 "Sparrow"** · GPU **Kingfisher-2 (HMS-V520)**
**Firmware:** HSF **"Daybreak"** v2.x · mask part **HMS-R51 "Daybreak"**, 512 KB, mapped at `0x1FC0_0000`
**Document class:** System-software specification (normative for firmware, advisory for SDK)
**Baseline:** v2.0 (Corona launch, 1996) · **This revision documents v2.3** (Corona Duo board, 1998)
**Owner:** Systems/Firmware group (R. T. Castellano, cog.)

---

## 1. Scope

This specification defines the on-die boot ROM contents and the resident system-software runtime for the Corona console: the 512 KB Daybreak image, its cold-reset sequence, its PALcode organization, the media-arbitration and title-launch path, and — the bulk of this document — the **Gen4 compatibility subsystem** by which a fourth-generation **Talon** cartridge is detected and booted under a substituted Sunrise-derived PALcode image ("Sunrise-in-a-box"). It is written against Sparrow at its canonical 200 MHz operating point (part marking HMS-5164B-200) and the KF2 graphics part. It does **not** cover the KF2 rendering programming model (see *Kingfisher-2 (KF2) Graphics Programming Guide*), the full MMIO register set (see *Corona Memory Map & MMIO Register Reference*), or Sparrow micro-architecture (see *HMS-5164 "Sparrow" Programmer's Reference Manual*).

Daybreak is **not** field-updatable. It is a masked ROM; the update-over-flash model does not enter the line until *HSF "Noonlight" Field-Updatable Firmware Specification* (Gen6). The compat scheme documented here is likewise the crude, PALcode-swap ancestor of the Gen6 trap window described in *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*; the reader should understand this generation's mechanism as a whole-image substitution, not a per-syscall re-vector.

---

## 2. ROM organization

The Daybreak mask is 512 KB, decoded at `0x1FC0_0000`–`0x1FC7_FFFF` on the HBI/2 boot window (32-bit, non-cacheable, big-endian byte-enable per *HBI Bus Family Protocol Reference*). It is organized into six regions. All offsets are ROM-relative.

| Region | Offset | Size | Contents |
|---|---|---|---|
| **RVEC** | `0x00000` | 4 KB | Reset vector + PALmode cold-entry stub; POST kernel; DRAM/Scache sizing |
| **DBPAL** | `0x01000` | 176 KB | Daybreak native PALcode (HABI-1 gate set, GX2-aware trap frame) |
| **SIB** | `0x2D000` | 132 KB | **Sunrise-in-a-box** compat PALcode image (Gen4 gate set + KF1/Sanderling shims) |
| **DRT** | `0x4E000` | 148 KB | Daybreak runtime: media arbiter, Halo-MO loader, HABI-1 launcher, menu shell |
| **RSRC** | `0x73000` | 44 KB | Kingfisher-egg glyph/scroll asset, splash, font, string tables |
| **MFG** | `0x7E000` | 8 KB | Manufacturing block: board rev, serial, region byte, ROM CRC-32 trailer |

The MFG trailer holds a CRC-32 over `0x00000`–`0x7DFFF` (polynomial `0xEDB88320`, seed `0xFFFFFFFF`), validated by RVEC before any PALcode dispatch. A mismatch halts at POST code `0xE1` (see §11). Note the SIB region is 132 KB — larger than the original 128 KB *HSF "Sunrise" v1.x* image at `0x1FC0_0000` on Astra — because the re-host adds 4 KB of Corona-side shim tables (MMIO alias map, KF2→KF1 register translation, Sanderling-2 compat-bank selector). The Alpha PALcode instruction stream itself is carried verbatim from the frozen Sunrise v1.4 source (the 1993 Astra Slim revision), which is why a Gen4 title observes bit-identical privileged behavior.

---

## 3. Cold-reset and native boot

On power-good, Sparrow enters PALmode at its reset entry with `PAL_BASE` hardwired to the boot window base + RVEC. RVEC executes the following in strict order; each step latches a POST code into the pad-LED shift register (`0x1E00_0100`, the legacy Gen4 diagnostic port, deliberately preserved).

1. **`0x01` — core config.** Set `ICSR` for Scache-enable (96 KB, 3-way), disable the off-die L3 strap (never fitted on Corona), lock the bus clock ratio at 3:1 (200 MHz core / 66 MHz HBI/2).
2. **`0x03` — nest-2 init.** Zero and enable the 16 KB nest-2 scratchpad; program its fixed physical window and DMA channel per *Sparrow PRM* §4. The nest window base is preserved from Gen4's `0x1F00_0000` nest-RAM alias, grown from 2 KB to 16 KB.
3. **`0x07` — DRAM sizing.** Walk the EDO controller, confirm 4 MB main at `0x0000_0000`; confirm 4 MB KF2 VRAM in the 32-bit GPU window. Run a 9-pattern March-C test on the low 256 KB (stack/heap arena) only; full memtest is a service-mode action.
4. **`0x0C` — ROM CRC.** Validate the mask (§2). Fault → `0xE1`.
5. **`0x10` — PALcode load.** Copy DBPAL from ROM into a 176 KB PAL-locked region at top-of-RAM (`0x003A_0000`), reload `PAL_BASE` to that address, and issue the EV5 PAL-swap sequence (drain, `IMB`, jump). From this point Daybreak native PALcode services all `CALL_PAL`.
6. **`0x14` — GX2 enable.** Clear the GX2 SIMD disable strap; run the 4×16 dot-product self-check vector.
7. **`0x18` — audio/pad.** Bring Sanderling-2 out of reset, load the default voice table; enumerate HPort/2, bind up to two HC-2 "Kestrel" pads (plus a Covey tap if present).
8. **`0x20` — media arbitration** (§4).
9. **`0x2A` — Kingfisher-egg poll** (§8), then hand to DRT.

On the native path DRT spins up the Halo-MO drive (HMS-D54), reads the disc lead-in, validates the Corona title header (magic `'HRIG'`, `0x48524947`), maps the HABI-1 process image, and jumps to its entry through the standard syscall gate. Cold-boot to disc-menu is budgeted at **1.9 s** with a spun-up sled, **4.3 s** from a cold sled (200 ms average seek dominates the tail; the disc-spin figure is revised down to 3.7 s on the Corona Duo v2.3 quieter sled — see *Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion* for the wear history behind that change).

---

## 4. Media arbitration and Talon detection

Corona has three bootable sources, arbitrated at POST `0x20` in fixed priority: **(1) Talon-2 cart slot, (2) Halo-MO disc, (3) resident menu shell.** The cart slot wins unconditionally when a Gen4-bootable cart is seated — this is the design decision that makes the machine feel like an Astra the instant a cartridge is inserted, and it is the trigger for the entire compat subsystem.

The Talon-2 slot decodes at the preserved Gen4 cartridge window `0x0800_0000` (canon offset), 8-bit-wide mask-ROM presented on HBI/2 as byte lanes with execute-in-place semantics — no seek, no DMA, zero-latency reads exactly as on Astra. The slot serves double duty (save-data SRAM for Corona titles, and Gen4 boot), so detection must distinguish a bare save cart from a bootable Gen4 title.

**Detection sequence:**

1. Assert `CART_PRESENT` (edge on the slot's card-detect pin, debounced 12 ms).
2. Read the 32-byte **Talon header** at `0x0800_0000`:
   - `+0x00` magic `'HTLN'` (`0x48544C4E`).
   - `+0x04` **compat-level byte**: `0x40` = Gen4-bootable mask-ROM title; `0x00` = Corona save cart (no boot); `0x50`/`0x60` reserved for later gens' forward-detect.
   - `+0x05` cart size code (1–4 MB, canon Talon range).
   - `+0x08` Gen4 entry PC (physical, must lie within the mapped cart window).
   - `+0x0C` Sunrise-min-version required (BCD; Daybreak's SIB reports `v1.4`).
   - `+0x10`–`0x1F` title CRC-16 + region + battery-SRAM-present flag.
3. If magic fails or compat-level ≠ `0x40`, treat as save cart and fall through to media source (2).
4. If compat-level `0x40` and header CRC-16 valid, **enter compat launch (§5)**. A CRC failure halts at `0xC4` ("cart header corrupt") — historically the single most common false-positive is Gen4-cart edge-connector corrosion, addressed in the Corona Duo revision and documented in the field-failure postmortem cited above.

A subtle point: Daybreak does **not** consult the Halo-MO drive at all once a `0x40` cart is confirmed. Some early press-kit Corona units shipped a v2.0 ROM that spun the sled during cart boot; v2.1 suppressed it (POST `0x20` short-circuits to `0x50`, "compat entry"). This is the first divergence between the boot LED trace of a native title and a Gen4 title, and service documentation uses it as a diagnostic.

---

## 5. The "Sunrise-in-a-box" compat-PALcode swap

Because both Larke (Gen4) and Sparrow (Gen5) are ISA-accurate Alpha AXP cores executing the same frozen integer/FP subset (see *Alpha AXP Console Subset & GX SIMD Extension Reference*), a Gen4 user-mode binary runs **natively** on Sparrow — no interpretation, no recompilation, full clock. Compatibility is therefore **not** an emulation problem at the instruction level; it is a *privileged-environment* problem. Everything that differs between an Astra and a Corona lives below the user/PAL boundary: the PALcode gate set, the MMIO decode semantics, the GPU register model, the audio voice model, and machine timing. The Daybreak compat strategy is to replace that entire privileged environment in one operation by swapping the active PALcode image.

### 5.1 The swap operation

On compat entry (POST `0x50`) Daybreak performs a controlled PAL-base transplant:

1. **Quiesce.** Mask all HPort/2 and timer interrupts; drain the Sparrow store buffer; flush and disable the Scache write path (compat runs with Scache in write-through, matching Larke's write-through D-cache timing model — a deliberate slowdown that keeps Gen4 store-ordering assumptions valid).
2. **Relocate SIB.** Copy the 132 KB SIB region from ROM into a PAL-locked window at `0x0037_0000` (below the native DBPAL arena, which is torn down). The image is copied, not executed in place, because Sunrise PALcode assumes a writable dispatch table and self-modifies its trap vectors during init — an Astra-era idiom preserved intact.
3. **Reload `PAL_BASE`.** Point the EV5 `PAL_BASE` IPR at `0x0037_0000`, execute the mandated swap ritual: `MB` (memory barrier), `CALL_PAL swppal` with the new base in `R16`, followed by the architected `IMB` I-stream flush. Control resumes in PALmode inside SIB's cold entry.
4. **Re-project I/O (§6).** SIB installs the MMIO alias map and KF2→KF1 / Sanderling-2 shim tables from its 4 KB Corona-side appendix.
5. **Re-time.** Program the interval timer and vertical-blank source to Gen4 cadence. Astra's KF1 ran a 262-line/60.09 Hz NTSC field (or 312/50.00 PAL); SIB reprograms the KF2 display controller to reproduce these exact field timings, and slews the CPU-visible cycle counter (`RPCC`) so that a Gen4 title's `RPCC`-based delay loops observe the **66 MHz** Larke tick rate, not Sparrow's 200 MHz. This is done with a fixed 200/66 scaling of the returned count plus a phase offset; games that busy-wait on `RPCC` for frame pacing therefore run at Astra speed. Titles that instead pace on VBlank get correct pacing for free.
6. **Handoff.** Load the Gen4 entry PC from the cart header (`+0x08`), set up the HABI-1 initial register frame (SP, GP, `A0`=cart base, `A1`=save-SRAM base or 0), drop to user mode, and jump.

The whole swap completes in **~380 µs**, dominated by the 132 KB SIB copy over the 264 MB/s HBI/2 path. It is one-way: there is no return from compat mode short of a hardware reset. Ejecting the cart raises a non-maskable fault handled by SIB as a clean reset request (POST `0xF0`, "cart removed during compat").

### 5.2 What SIB provides

SIB is the Sunrise v1.4 PALcode gate set, unmodified in its privileged logic, plus Corona-side plumbing:

- **HABI-1 syscall gates.** The full Gen4 gate numbering and register convention, honored bit-for-bit. This is the same guarantee later frozen forward through *HABI-1 → HABI-2 ABI Reference & Migration Guide*; Daybreak is where "HABI-1 is forever" first has to be paid for in silicon-adjacent software.
- **GX MAC compatibility.** Gen4 GX packed-16 MAC opcodes execute directly on Sparrow's GX2 unit (opcodes are additive per the GX lineage; GX2 is a strict superset). SIB clears GX2's wider-mode enable so a Gen4 title cannot accidentally trip GX2-only encodings, but the base GX MACs run at full 200 MHz — one of the few places a Gen4 title is genuinely *faster* on Corona than on Astra.
- **Nest-window shim.** Gen4 tight-loop code that pokes the 2 KB nest-RAM alias at `0x1F00_0000` is trapped and re-based into the low 2 KB of Corona's 16 KB nest-2 (the upper 14 KB is fenced off; a Gen4 title never sees it, preserving the Astra memory model exactly).

---

## 6. I/O re-projection under compat

Corona's memory map preserves every Gen4 base offset (RAM at `0x0000_0000`, MMIO at `0x1E00_0000`, cart at `0x0800_0000`, nest alias at `0x1F00_0000`), so most Gen4 accesses land in the right neighborhood without translation. What differs is **register semantics** inside those windows. SIB installs shims for the three subsystems whose silicon changed:

**Graphics — KF2 in KF1 fallback.** KF2 retains, in silicon, the KF1-derived sprite/tile/blit path (canon: "Evolves KF1's blitter into a fallback 2D path used by back-compat"). SIB writes the KF2 mode register to select this fallback engine at compat entry, then installs a translation table mapping the Gen4 KF1 register file (sprite descriptors, palette RAM, line-buffer control at their original `0x1E00_0000`-window offsets) onto the corresponding KF2 fallback registers. A Gen4 title's writes to KF1's 128-sprite/line, 4096-color, 15-bit-RGB blitter registers are captured by the KF2 fallback and rasterized to KF2's framebuffer at the Astra 33 Mpixel/s fill envelope. The perspective-correct triangle engine, Z-buffer, and bilinear filter are powered down; a Gen4 title has no way to reach them. (Contrast the Gen6 approach, where KF3 keeps *both* KF2 and KF1 fallbacks in silicon and the trap window selects per-title — see the Gen6 deep-dive.)

**Audio — Sanderling-2 compat bank.** Sanderling-2 (HMS-A16, 24-voice, 512 KB ARAM) exposes a compatibility voice mode that mimics the original 8-voice Sanderling (HMS-A08): 8 voices, 8-bit samples, 32 kHz ceiling, ADSR only, no reverb/chorus, no FIR. SIB selects this bank and maps the Gen4 audio register block onto voices 0–7; voices 8–23 are parked. Sample DMA that a Gen4 title issued to the small on-chip cache is redirected into a 2 KB fence at the base of ARAM. The voice-table format compatibility is documented on the DSP side in *Sanderling & Sanderling-2 Audio DSP Manual*.

**Controllers — Kestrel presenting as Merlin.** The HC-2 "Kestrel" pad exposes the HC-1 "Merlin" button map underneath its analog additions (canon). SIB's HPort/2 shim reports each connected Kestrel as a Merlin: D-pad, 4 face + 2 secondary buttons, Select/Start, at the Gen4 pad-register layout. The analog triggers and thumbstick are readable only through Corona-native calls a Gen4 title does not make, so they are simply invisible. This mapping is also what makes the Kingfisher egg work under compat (§8).

---

## 7. HABI-1 launch environment

The launched Gen4 image sees a HABI-1 world (see *HABI-1 → HABI-2 ABI Reference & Migration Guide* for the frozen conventions):

- **Address space:** flat, `0x0000_0000` RAM (4 MB present, but the Gen4 title's own header declares its footprint; Astra titles were built against a 2 MB baseline and never touch above `0x001F_FFFF`, so the extra 2 MB is inert — the canonical Astra 2 MB baseline from *Design-Review Transcript: The Astra RAM-Size Debate* is honored by simply not lying about the size the title asked for).
- **Cart:** mask-ROM XIP at `0x0800_0000`, `A0` on entry.
- **Save:** on-cart battery SRAM, if the header battery flag is set, mapped just above the ROM image; `A1` on entry, else 0.
- **Syscalls:** HABI-1 gates via `CALL_PAL` into SIB.
- **Timing:** 66 MHz-equivalent `RPCC`, Gen4 VBlank cadence, write-through store ordering.

No Corona-native service (Halo-MO file I/O, HPort/2 hot-plug events, GX2 wide modes, Scache-backed prefetch) is reachable. The environment is deliberately a sealed Astra.

---

## 8. Preservation of the Kingfisher egg

The Kingfisher easter egg — **Down + Select + both secondary buttons held at cold boot**, drawing the common kingfisher (*Alcedo atthis*) and scrolling the seven founders' initials — is a line-wide invariant (canon §2 and §3.6). Under compat it must fire with the **Gen4** kingfisher, from the **Gen4** title's perspective, and service manuals rely on it as the canonical "is the compat PALcode live?" probe. Daybreak preserves it on two independent levels:

**Native level.** RVEC polls the egg combo at POST `0x2A` before any media launch. Because SIB maps Kestrel→Merlin (§6), the "both secondary buttons" test reads the same two physical HC-2 buttons that were the HC-1 secondary pair — the combo is chord-identical to Astra's. On the native path Daybreak draws its own Daybreak-era kingfisher from RSRC (a re-drawn, higher-color asset) and scrolls E.V. / R.T.C. and the five other founder initials.

**Compat level.** The egg the *user* expects when a Gen4 cart is booted is the **Astra** kingfisher, and it must come from Gen4 code. Daybreak does not synthesize it. Instead, the egg is a property of the Gen4 title's own boot: Astra titles were mastered against Sunrise, whose splash path itself honored the combo. Because SIB **is** Sunrise PALcode with the original splash/egg dispatch intact, and because the RSRC region carries the original Sunrise kingfisher glyph (re-hosted byte-identical from the Astra mask), holding the combo through a compat boot causes SIB's Sunrise splash routine to draw the *Gen4* kingfisher via the KF1-fallback blitter, in the original 4096-color palette, and scroll the original founder-initials string table. The result on a Corona is visually indistinguishable from the same title's egg on an Astra — which is exactly the acceptance criterion.

This two-level design is why the egg is used as a compat diagnostic: if a Gen4 cart boots but the egg renders in Daybreak's *higher-color* redraw, SIB failed to take and the machine is running a Gen4 title under native PALcode (a fault state); if it renders in the flat 15-bit-RGB Astra palette through the KF1 fallback, the swap is confirmed good. The chord-preservation and this diagnostic use are carried forward and formalized for three generations in *Gen6 Backward-Compatibility Deep-Dive* and the Gen7 service manual.

---

## 9. Menu shell and native runtime services

Absent a bootable cart or disc, DRT presents the Daybreak menu shell: a minimal HABI-1 application (not the HLE menu OS that arrives in Gloaming) offering disc-eject, controller test, save-cart management, clock set, and a hidden service page (enter via the egg combo *plus* Start, held 3 s). Native runtime services exposed to Corona titles through Daybreak PALcode include Halo-MO block I/O and streaming DMA, HPort/2 hot-plug enumeration, Covey 4-port tap fan-out, Sanderling-2 voice-table upload, GX2 geometry-assist setup, and the nest-2 DMA channel. These are the surfaces a Corona-native title targets and are specified for developers in *Corona Developer SDK & Programming Guide*; only their firmware-side entry gates and reset-time defaults are normative here.

---

## 10. Timing budgets (normative)

| Event | Cold sled | Warm |
|---|---|---|
| Power-good → first POST code | 40 ms | 40 ms |
| POST `0x01`→`0x2A` (native init) | 210 ms | 210 ms |
| PALcode swap (SIB copy + ritual) | 380 µs | 380 µs |
| Compat entry → Gen4 title PC | 620 ms | 590 ms |
| Native disc-menu | 4.3 s (v2.0) / 3.7 s (v2.3) | 1.9 s |
| Cart-removed → clean reset | 90 ms | 90 ms |

Compat entry is faster than native disc boot because it touches no optical mechanism; the 620 ms is dominated by the KF2-fallback and Sanderling-2 compat-bank programming, not by the sub-millisecond PAL swap.

---

## 11. POST codes (compat-relevant subset)

| Code | Meaning |
|---|---|
| `0x20` | Media arbitration begin |
| `0x2A` | Kingfisher-egg poll |
| `0x50` | Compat entry (Gen4 cart confirmed) |
| `0xC4` | Talon header CRC-16 failure (often cart-edge corrosion) |
| `0xE1` | Daybreak ROM CRC-32 failure (halt) |
| `0xF0` | Cart removed during compat → clean reset |

Codes shift out on the legacy diagnostic port `0x1E00_0100`. Full POST tables are in the Corona service documentation.

---

## 12. Known issues (v2.3)

- **v2.0 sled-spin on cart boot** (fixed v2.1): early ROMs spun the Halo-MO drive during compat entry, adding ~1.4 s and needless sled wear.
- **`RPCC` slew rounding:** the 200/66 count scaling carries a ±1-tick rounding error; a handful of Gen4 titles that busy-wait exact cycle counts for raster effects show a one-scanline jitter. Deemed cosmetic; not fixed, as the correct fix (a hardware fractional divider) was out of scope for a masked ROM. Noted for the Gen6 trap-window design, which paces on trapped VBlank instead.
- **Battery-SRAM write window:** a Gen4 title that writes save-SRAM within 2 ms of a cart-removal edge can lose the write; SIB's removal NMI cannot preempt an in-flight XIP store. Mitigated in the Corona Duo edge connector; see the field-failure postmortem.

---

## 13. Revision history

- **v2.0** (1996, launch) — initial Corona ROM; compat subsystem complete.
- **v2.1** (1996) — suppressed sled spin on compat entry; POST `0x50` short-circuit.
- **v2.2** (1997) — Covey 4-port tap enumeration; Sanderling-2 compat-bank fix for one-shot ADPCM voices.
- **v2.3** (1998, Corona Duo) — quieter-sled timing (native menu 3.7 s), edge-connector battery-write mitigation, updated MFG block for the integrated MO controller.

---

## 14. Cross-references

- *HSF "Sunrise" Boot ROM & System Software Specification* (Gen4) — the source of the SIB image.
- *HSF "Noonlight" Field-Updatable Firmware Specification* (Gen6) — successor; introduces flash update and carries Daybreak-compat forward.
- *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian* — the trap-window formalization of this generation's whole-image swap.
- *Corona Memory Map & MMIO Register Reference* — full window/register detail referenced throughout.
- *HMS-5164 "Sparrow" Programmer's Reference Manual* — EV5 pipeline, `PAL_BASE`/`swppal`, nest-2, GX2.
- *Kingfisher-2 (KF2) Graphics Programming Guide* — KF2 native model and the KF1 fallback path.
- *Sanderling & Sanderling-2 Audio DSP Manual* — voice-table and compat-bank detail.
- *HABI-1 → HABI-2 ABI Reference & Migration Guide* — the frozen HABI-1 conventions SIB honors.
- *HBI Bus Family Protocol Reference (HBI/1–HBI/4)* — HBI/2 boot-window transaction semantics.
- *Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion* — corrosion/CRC and sled-wear history behind several fixes above.
