# Halcyon Corona Hardware Architecture Overview

**Console:** Halcyon Corona · **Codename:** Rigel · **Generation:** 5th · **Launch:** 1996
**Document class:** Architecture overview (internal engineering) · **Applies to:** Corona base board and the 1998 Corona Duo revision
**Companion documents:** *Halcyon Astra Hardware Architecture Overview* (the platform we build on), *HMS-5164 "Sparrow" Programmer's Reference Manual*, *Kingfisher-2 (KF2) Graphics Programming Guide*, *Corona Memory Map & MMIO Register Reference*, *Sanderling & Sanderling-2 Audio DSP Manual*, *HSF "Daybreak" Boot ROM & System Software Specification*, *Corona Developer SDK & Programming Guide*, *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*.

---

## 1. Design intent

Corona is not a new platform. It is Astra taken forward one hardware generation with the same bus grammar, the same ABI floor, and the same boot ritual, rebuilt around a genuine 3D rasterizer and an optical drive. Where Astra (Vega, 1991) proved that a cut-down Alpha AXP could sit under a television at a consumer price, Corona proves the platform can survive a full generational jump without breaking the binary contract that shipped in 1991. The governing rule for the whole board was: a Gen4 user-mode integer/FP image, a Gen4 HABI-1 syscall, and a Gen4 Talon cartridge must all remain first-class citizens of the machine, decoded at their original addresses, with no emulation seam a developer can feel.

Everything in this document should be read against that constraint. The parts that are new — the Sparrow quad-issue core, the KF2 rasterizer, the 4 MB VRAM split, the Halo-MO magneto-optical subsystem, Sanderling-2 — are new *inside* a frame that Astra defined. The parts that carry forward — the HBI transaction semantics, the HABI-1 gate, the preserved low-memory windows, the Talon cart slot, the Kingfisher boot egg — carry forward deliberately and are load-bearing for back-compat.

---

## 2. System block topology

At the block level Corona is a five-agent machine hung off a single widened system interconnect:

- **HMS-5164 "Sparrow"** — the CPU and bus master, part-marked **HMS-5164B-200**.
- **Kingfisher-2 (KF2 / HMS-V520)** — the 3D graphics processor, with its own private VRAM.
- **Sanderling-2 (HMS-A16)** — the audio DSP, with its own private ARAM.
- **The Halo-MO drive controller (HMS-D54)** — magneto-optical media, DMA-fed.
- **The system south bridge** — HPort/2 controller ports, the Talon-2 cart slot, boot ROM decode, and the pad/timer/interrupt MMIO block.

All five agents speak **HBI/2**, the second revision of the Halcyon Bus Interconnect. HBI/2 keeps the Astra transaction model verbatim — the same address phase, the same byte-enable encoding, the same MMIO decode map — and changes only the physical layer: the data path is widened from Astra's 16-bit HBI/1 to a full **32-bit** path, and the clock is raised to **66 MHz**, for a peak system bandwidth of **264 MB/s**. That is four times Astra's 66 MB/s (16-bit @ 33 MHz), and it is the single number that makes everything else in Corona affordable. The transaction *semantics* are unchanged on purpose: the *HBI Bus Family Protocol Reference* documents HBI/1 and HBI/2 as the same protocol at two widths, and a peripheral designed to HBI/1 timing is legal on the HBI/2 fabric behind a width bridge.

The defining structural change from Astra at the block level is the **split memory architecture**. Astra was a pure UMA machine: KF1 had no VRAM and blitted directly into the single 2 MB main pool over HBI/1. Corona splits memory into two banks — **4 MB of main EDO DRAM** attached to Sparrow, and **4 MB of dedicated VRAM** attached privately to KF2 — precisely so that the rasterizer's framebuffer and texture traffic no longer contend with CPU fetch on the system bus. This split is the reason a real Z-buffered, bilinear-filtered pipeline is even possible on a 264 MB/s interconnect; it moves the highest-bandwidth traffic in the machine off the bus that the CPU needs.

---

## 3. CPU: HMS-5164 "Sparrow"

Sparrow is a console-specialized derivative of the 21164 (EV5) class. It is the second CPU in the line and the second in-order Alpha we ship; the move to out-of-order execution does not happen until Osprey in the sixth generation, and the reasoning for holding in-order here for one more generation is laid out in the *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)*.

**Core.** Sparrow is **quad-issue, in-order**, with a **7-stage integer** and **9-stage floating-point** pipeline, feeding **two integer pipes and two FP pipes**. This is a genuine doubling of Astra's Larke, which was dual-issue in-order with a single FP pipe. The signature EV5 feature we inherit is the **on-chip three-level cache hierarchy**: an **8 KB instruction L1** and an **8 KB data L1** (the D-cache is dual-ported so two loads can retire per cycle), backed by a **96 KB on-die second-level "Scache," 3-way set-associative**. The EV5 design point also allows an off-die third-level cache; on Corona that L3 is **not fitted**, a deliberate BOM decision — the Scache plus the split VRAM removes enough main-memory pressure that a board-level L3 did not earn its cost. Sparrow is **9.6 M transistors** on a **0.35 µm** process, roughly **299 mm²** of die, clocked at **200 MHz**. Against Larke's 1.55 M transistors at 0.75 µm and 66 MHz, that is the expected two-node, one-generation jump.

**Console deviations.** Three things make Sparrow a Halcyon part rather than a stock EV5, and all three are extensions of Astra mechanisms rather than inventions:

- **GX2 SIMD.** Astra introduced the **GX instruction group** — packed 16-bit integer multiply-accumulate and saturating add grafted onto the integer datapath, the seed of SIMD in the line. On Sparrow that seed becomes a real **64-bit SIMD unit, "GX2."** GX2 does packed **8×8-bit, 4×16-bit, and 2×32-bit** integer ALU and MAC operations, and adds a **fixed-point 4×16 dot-product** primitive aimed squarely at per-vertex lighting. The opcode map is strictly additive over Astra's GX: GX MAC code mastered for a 1991 title executes unchanged on the GX2 unit. The full encoding and the additive relationship are tabulated in the *Alpha AXP Console Subset & GX SIMD Extension Reference*.

- **nest-2 scratchpad.** Astra's fixed-window 2 KB on-die "nest RAM," used for tight display-list loops, grows on Sparrow to a **16 KB "nest-2"** scratchpad. The important addition is **DMA**: nest-2 can push and pull directly to and from KF2's VRAM, so a display list can be assembled in scratchpad and streamed to the GPU without a round trip through main DRAM. The scratchpad keeps a fixed physical window (aliased where Astra's nest lived, sizes grown) so the architectural role — fast local buffer for display and audio inner loops — is preserved across the generation.

- **Geometry-assist mode.** Sparrow exposes a mode in which GX2 transforms vertices and feeds them, already transformed, **straight onto HBI/2** toward KF2. This is the CPU half of Corona's geometry pipeline: KF2 rasterizes, but the transform-and-light stage runs on the CPU's SIMD unit and is streamed to the GPU rather than handed off through a shared buffer. The measured **1.2 M triangles/second** figure for the system is a *with-geometry-assist* number; without the CPU feeding transformed geometry, KF2's own front end is the bottleneck. The engine idioms for driving this path are in the *Corona Developer SDK & Programming Guide*.

The Alpha ISA base and the PALcode privilege model are identical to Astra's; only the microarchitecture and the GX2 extension differ. This is the platform's central promise — a user-mode integer/FP binary is portable across the whole line — and Sparrow honors it. The register-level detail is in the *HMS-5164 "Sparrow" Programmer's Reference Manual*.

---

## 4. Graphics: Kingfisher-2 (KF2 / HMS-V520)

KF2 is the first true 3D processor in the line and the largest single break from Astra. Where KF1 was a sprite-and-tile blitter with early affine texture-mapped quads, KF2 is a **perspective-correct, textured-triangle rasterizer** with **Gouraud shading, a hardware Z-buffer, and bilinear texture filtering**. It adds **hardware alpha blending and fog** as fixed-function stages. Fill rate is **~150 Mpixel/s** — roughly 4.5× KF1's ~33 Mpixel/s — and geometry throughput is **~1.2 M triangles/second** with Sparrow's geometry-assist feeding it.

**Private VRAM.** KF2 owns **4 MB of dedicated RDRAM-class VRAM** on a private **32-bit** window, entirely separate from the 4 MB of main EDO DRAM. This is the memory that holds the framebuffer, the Z-buffer, and resident textures, and keeping it off HBI/2 is what lets KF2 sustain its fill rate while Sparrow is still fetching and streaming from the optical drive. VRAM is reached by the CPU through a mapped aperture in the MMIO region (see §6 and the *Corona Memory Map & MMIO Register Reference*); it is not part of the coherent main-memory pool.

**2D fallback and back-compat.** KF2 does not discard KF1. The KF1-derived **sprite-and-blit path is retained in silicon** as a fallback 2D pipeline, and it is exactly this path the back-compat layer drives when a Gen4 Talon cart is booted: a 1991 title's blitter calls land on KF2's KF1-compatible fallback rather than on the triangle rasterizer. This is the same design discipline the whole line follows — each Kingfisher keeps the previous generation's pipeline live in hardware for compatibility — and it is why Corona can render a Gen4 title natively rather than emulating its graphics. The programming model, register interface, and the fallback path are documented in the *Kingfisher-2 (KF2) Graphics Programming Guide*.

---

## 5. Audio: Sanderling-2 (HMS-A16)

Astra's audio was the 8-voice, 8-bit **Sanderling** (HMS-A08) — PCM/ADPCM wavetable, hardware ADSR, no FM, a 2 KB sample cache, stereo. Corona replaces it with **Sanderling-2 (HMS-A16)**, a **24-voice, 16-bit** PCM/ADPCM engine running at **44.1 kHz**. Sanderling-2 adds **hardware reverb and chorus**, an **8-tap FIR filter per voice**, and its own **512 KB of dedicated ARAM** for sample storage — the audio DSP, like the GPU, gets a private memory pool rather than sharing main DRAM. Sample data streams into ARAM over **HBI/2 DMA**, so the CPU sets up a transfer and the DSP pulls from the optical stream without occupying Sparrow.

Sanderling-2 keeps the Sanderling voice-table format compatible so that Gen4 audio content plays through it — the Gen4→Gen5 voice-table compatibility path is covered in the *Sanderling & Sanderling-2 Audio DSP Manual*. The audio microcode SDK that exposes the reverb/chorus and FIR stages shipped in 1997, a year after launch, and is the reference for anyone driving Sanderling-2 beyond the basic wavetable mode.

---

## 6. Memory system and address map

Corona carries **8 MB of RAM total**, split two ways:

- **4 MB main EDO DRAM**, attached to Sparrow, reached over HBI/2.
- **4 MB VRAM (RDRAM-class)**, private to KF2 on its own 32-bit window.

Plus **512 KB ARAM** private to Sanderling-2. Main-memory bandwidth over the 32-bit, 66 MHz HBI/2 is **264 MB/s** peak.

The load-bearing decision here is that **the Astra memory map is preserved**. HABI-1 code, and any trapped legacy access, must see the world it saw in 1991. So the low windows keep their **original base addresses**, with sizes grown to fit the larger pools:

- **`0x0000_0000`** — main RAM (grown from Astra's 2 MB to 4 MB).
- **`0x0800_0000`** — Talon cartridge window, unchanged from Astra, so a Gen4 cart is memory-mapped and executed in place exactly where its master expects.
- **`0x1E00_0000`** — MMIO block (GPU, audio, pad, and now the Halo-MO drive controller and the VRAM/ARAM apertures).
- **`0x1F00_0000`** — nest scratchpad alias (now nest-2, 16 KB).
- **`0x1FC0_0000`** — boot ROM (grown from Astra's 128 KB to 512 KB for Daybreak).

New apertures — the VRAM window through which the CPU reaches KF2 memory, the ARAM window for Sanderling-2, and the Halo-MO controller registers — are placed within the preserved MMIO region so they do not disturb any address a Gen4 title touches. Because HBI/2 keeps HBI/1's MMIO decode map, a trapped or native legacy access to a Gen4 register decodes correctly on Corona hardware. The complete window-by-window map, including the new VRAM/ARAM apertures and the MO controller register file, is the subject of the *Corona Memory Map & MMIO Register Reference*.

---

## 7. Storage and media: the Halo-MO subsystem

Corona is the first optical console in the line, and the media choice is distinctive: **magneto-optical**, not CD. The **Halo-MO disc** holds **540 MB**, sustains **1.4 MB/s** read, and seeks in about **200 ms**. The drive is part **HMS-D54**, and its controller sits on HBI/2 as a DMA agent — the drive fills main DRAM or streams straight into Sanderling-2's ARAM without CPU copy loops.

Magneto-optical was chosen for its rewritability and its resistance to the surface handling a living-room machine sees, at the cost of the seek and sustained-rate figures being modest compared to contemporary CD-ROM. Those tradeoffs, and the sled and contact reliability issues that surfaced in the field, are the subject of the *Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion*; the 1998 **Corona Duo** revision integrated the MO drive controller, quieted the sled, and shipped with Daybreak v2.3 in response.

**The retained Talon-2 cart slot.** Corona keeps a **cartridge slot on the mainboard** — the **Talon-2 slot** — for two reasons. First, it is the save-data path: MO discs are the game medium, and a cart provides removable battery-backed save storage. Second, and architecturally more important, it is the **Gen4 back-compat path**. The slot reads Gen4 **Talon** mask-ROM carts at their original `0x0800_0000` window and at the original Talon timing, so a 1991 title runs from cartridge on Corona exactly as it ran on Astra. Detecting a Talon cart is what triggers the compatibility PALcode swap described in §8. This retained slot is the concrete mechanism behind the platform's promise that Gen5 runs Gen4.

---

## 8. Boot ROM, firmware, and back-compat

Corona boots **HSF "Daybreak" v2.x**, a **512 KB** boot ROM and runtime resident at `0x1FC0_0000` — four times the size of Astra's 128 KB Sunrise image, because Daybreak carries a second PALcode image alongside its own.

**Native boot.** On a cold start Daybreak runs Corona's own PALcode, brings up HBI/2, sizes the split memory, initializes KF2 and Sanderling-2, and — preserving the ritual from Astra — arms the **Kingfisher boot egg**: holding **Down + Select + both secondary buttons** at cold boot draws the kingfisher and scrolls the seven founders' initials. The egg is identical to Astra's on purpose; it is also the canonical diagnostic that a compat PALcode is live, which is why service manuals across the line use it as a test point.

**Gen4 compatibility.** When the Talon-2 slot reports a Gen4 cart, Daybreak swaps in the **"Sunrise-in-a-box" compatibility PALcode** — a Gen4 PALcode image carried inside the Daybreak ROM. From that point the machine presents an Astra to the cartridge: HABI-1 syscall gates answer at their frozen numbers, the preserved low-memory windows decode as Astra's did, KF2 runs its KF1-derived sprite/blit fallback, Sanderling-2 plays Gen4 voice tables through its compatibility path, and the Kingfisher egg — booted from the Gen4 title — still yields the Gen4 kingfisher because the compat layer preserves the trigger combo. Because HABI-1 is a strict subset of the ABI the line freezes forward, this is native execution with a swapped privilege image, not interpretation. The boot sequence, the compat-PALcode swap protocol, and the cart-detect logic are specified in the *HSF "Daybreak" Boot ROM & System Software Specification*.

---

## 9. I/O and controllers

The peripheral bus is **HPort/2**, a faster synchronous serial link than Astra's HPort/1, with **hot-plug** support added. HPort/2 still speaks HPort/1 framing underneath, so the compatibility layer can enumerate a Gen4-style pad.

The stock controller is the **HC-2 "Kestrel pad."** It extends Astra's HC-1 "Merlin pad" (D-pad, four face + two secondary buttons, Select/Start) with **two analog shoulder triggers and an analog thumbstick**, while still exposing the complete HC-1 digital button map underneath — so a Gen4 title, which knows only the Merlin layout, reads a Kestrel pad as a Merlin pad and the back-compat combo for the Kingfisher egg (Down + Select + both secondary buttons) maps cleanly. The board provides **two controller ports** plus an expansion header for the four-port **"Covey" tap**, which shipped in 1997.

---

## 10. What carries forward from Astra

Corona is best understood as Astra's architecture widened, not replaced. The continuities that this board is obligated to preserve, and that the rest of the manifest depends on, are:

- **The Alpha AXP spine.** Sparrow is ISA-accurate Alpha, identical integer/FP base and PALcode model to Larke; only microarchitecture (dual-issue → quad-issue) and the GX2 extension differ. A 1991 user-mode binary is legal on Corona.
- **HABI-1.** The Gen4 calling convention, syscall gate numbers, and struct layouts are frozen and honored, natively when a Gen4 title runs under the Sunrise-in-a-box PALcode. HABI-1's forward-compat guarantee is the subject of the *HABI-1 → HABI-2 ABI Reference & Migration Guide*.
- **HBI, widened not redefined.** HBI/2 is HBI/1's transaction semantics on a 32-bit, 66 MHz path — same address phase, byte-enable encoding, and MMIO decode map, four times the bandwidth.
- **The preserved memory windows.** RAM, cart, MMIO, nest alias, and boot ROM keep their Astra base addresses so trapped and native legacy accesses decode correctly.
- **The Talon cart slot.** Retained as Talon-2 for saves and as the physical Gen4 back-compat path — the "Talon" name itself is a deliberate through-line the later generations continue (Gen6's Talon-TL transform unit).
- **The GX SIMD lineage.** GX → GX2 is additive; Astra GX code runs unchanged.
- **The nest scratchpad role.** 2 KB nest → 16 KB nest-2 at a stable architectural window, now with GPU DMA.
- **The Kingfisher egg.** Identical trigger, preserved by the compat layer, usable as the "is compat PALcode live?" diagnostic.

Every one of Corona's genuinely new subsystems — the split VRAM, the KF2 rasterizer, Halo-MO, Sanderling-2, geometry-assist — was built to sit inside that inherited frame rather than break it. That discipline is what lets the sixth generation's *Meridian Hardware Architecture Overview* treat Corona as one more compatibility target to trap and re-vector, rather than as a foreign machine. Known silicon and drive-timing issues for this generation are consolidated with Astra's in the *Astra & Corona Consolidated Errata Sheet*.
