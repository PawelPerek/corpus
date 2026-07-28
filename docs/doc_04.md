# Halcyon Zenith Hardware Architecture Overview

**Product:** Halcyon Zenith · **Codename:** Polaris · **Generation:** 7 · **Launch:** 2006
**Document class:** Architecture overview (block-level system description)
**Firmware baseline:** HSF "Gloaming" v4.x
**Applies to:** Zenith launch board (rev A), HMS-7364D-1400 dual-core "Goshawk"

---

## 1. System thesis

Zenith is the first Halcyon console built as a *routed* machine rather than a *bused* one. Every prior generation — Astra, Corona, Meridian — hung its CPU, GPU, and DSP off a shared HBI segment and let an external northbridge arbitrate. Meridian pushed that model to its limit: a 128-bit HBI/3 split-transaction bus at 200 MHz delivering 6.4 GB/s to 32 MB of unified DDR, with the Osprey out-of-order core starving whenever KF3 and Plover contended for the same window. Zenith retires the external northbridge outright. The two Goshawk cores carry their own **on-die memory controllers** and an **on-die router (RBox)** — the EV7 architectural feature Halcyon licensed from the Alpha 21364 lineage — and the memory controller, the router fabric, the L2, and the GPU coherency port all live on paths that never leave silicon except to reach GDDR, the optical/HDD back end, and legacy peripheral MMIO.

The result is a machine whose internal bandwidth budget is set by router link width and GDDR channel count, not by how many agents are willing to share one address phase at a time. HBI/4 is no longer a bus in the Meridian sense; it is the *protocol spoken across the RBox router links*. The external world still sees an HBI/3-compatible bridge for legacy MMIO decode, because three generations of back-compat depend on trapped Gen4/Gen5/Gen6 accesses landing at their original base addresses — but that bridge is a peripheral of the router, not the spine of the system.

This document describes the block architecture: the dual-core Goshawk complex and its shared 1.75 MB L2, the on-die memory controller and RBox router, the 256 MB GDDR subsystem, the KF4 graphics engine and its coherent RBox window, the Plover-2 audio DSP, the Aperture-2 blue-laser optical drive and Rookery HDD, and the HPort/4 I/O fabric. Throughout, bandwidth and address-space figures are stated as the launch board budgets them.

---

## 2. The Goshawk CPU complex

### 2.1 Two cores, one die

Zenith ships **two HMS-7364 "Goshawk" cores** on a single ~397 mm² die in 0.13 µm CMOS, clocked at **1.4 GHz**. Each core is a direct descendant of Meridian's Osprey: out-of-order, 4-wide superscalar, register-renamed, with the EV6-heritage local/global tournament branch predictor carried forward from the 21264 microarchitecture. Goshawk is the *only* multi-core part in the Halcyon line; every console before it was single-core, and the entire cross-generation software model — HABI syscall conventions, PALcode privilege image, GX SIMD lineage — was written against a uniprocessor. Preserving that model on a two-core die is the central architectural tension of the generation, and the RBox router is how it is resolved.

Per core:
- **L1:** 64 KB instruction + 64 KB data, unchanged in size from Osprey (Meridian carried the same 64+64 KB L1s; Zenith inherits the geometry and the 2-way, virtually-indexed organization).
- **Aerie scratchpad:** each core keeps a **64 KB software-managed "aerie"** — double Meridian's 32 KB aerie, itself grown from Corona's 16 KB "nest-2" and Astra's original 2 KB "nest RAM." The aerie remains at its stable architectural role: a fixed-window, explicitly-DMA'd scratch for tight display-list and audio-mix loops. Engine code that learned the aerie idiom on Meridian runs on Zenith with the window doubled.
- **GX4 SIMD:** the GX vector lineage reaches its fourth step. GX (Gen4 integer MAC) → GX2 (Gen5 64-bit) → GX3 (Gen6 128-bit FP) → **GX4**, which adds fused multiply-add and a single-issue 4×4 matrix-transform op aimed squarely at feeding KF4's vertex shaders. GX opcodes are additive across the whole line: GX3 vector code from a Meridian title executes unchanged on a Goshawk GX4 unit.

### 2.2 Shared L2 (Scache)

The two cores share a single **1.75 MB on-die L2**, 7-way set-associative — the signature EV7 "Scache" capacity, and the direct successor to Meridian's 256 KB 8-way L2. The L2 is the coherency point of the whole machine. Both Goshawk cores, and the KF4 GPU by way of the RBox coherency window, resolve their view of memory through this L2 tag directory. That is a deliberate departure from every earlier Halcyon design, where the GPU sat on its own VRAM (Corona, Meridian) or shared main RAM through arbitration only (Astra UMA) and was never cache-coherent with the CPU.

Logic transistor count is **~152 M** for the two-core complex (excluding the large L2 SRAM arrays); the full die with L2 and router is substantially larger. For scale: Meridian's single Osprey was ~17.5 M logic transistors (~130 M with its L2 arrays), Corona's Sparrow 9.6 M, Astra's Larke 1.55 M. Zenith is the transistor-budget endpoint of a fifteen-year process march from 0.75 µm to 0.13 µm.

Part marking: **HMS-7364D-1400**.

---

## 3. On-die memory controller and RBox router

### 3.1 What moved on-die

Two functional blocks that lived off-die on every previous console are now integrated into the Goshawk die:

1. **The memory controller.** GDDR is driven directly by an on-die controller rather than through an external northbridge. This removes a chip crossing from every DRAM access and lets the controller schedule against the L2 miss stream with knowledge of the router's outstanding-transaction state.
2. **The router (RBox).** The RBox is a crossbar-style on-die switch that ties the two cores' L2 interface, the memory controller, the GPU coherency port, and the external legacy bridge into one fabric. HBI/4 is the transaction protocol carried across RBox links.

RFC-611 (the internal proposal that governs this generation's northbridge decision) argued the on-die controller/router against a conventional off-die alternative; the adopted design is what ships. The load-bearing consequence for the rest of the system is that **bandwidth is now a property of router links and GDDR channels**, not of a single shared address phase. Meridian's HBI/3 was split-transaction precisely to hide the latency of a shared bus; Zenith's HBI/4 doesn't share a bus to begin with.

### 3.2 HBI/4 transaction semantics

Critically, HBI/4 keeps the *semantics* of the HBI family intact even as it changes the physical topology. The address phase, byte-enable encoding, and MMIO decode map are the same family conventions carried from HBI/1 (Astra) through HBI/2 (Corona), HBI/3 (Meridian), and now HBI/4. This is not cosmetic: the three-generation back-compat stack depends on a trapped Gen4 or Gen5 MMIO access being encoded and decoded with exactly the byte-enable and address semantics the original console used. HBI/4 widens and routes; it does not redefine.

### 3.3 The RBox coherency window

The RBox exposes an **"RBox coherency window"** to the KF4 GPU: a region of the address space over which the GPU participates in L2 coherency, so that CPU and GPU share L2-coherent memory. This is the mechanism that makes Zenith a shared-memory machine across the CPU/GPU boundary, and it is also the mechanism the back-compat layer uses to **emulate older UMA behavior** — when Zenith runs an Astra title that assumed the GPU and CPU drew from one incoherent main-RAM pool, the RBox window lets the compat layer reproduce that shared-memory model on hardware that is natively coherent.

---

## 4. Memory subsystem

### 4.1 GDDR main memory

Zenith carries **256 MB of unified GDDR**, driven by the on-die controller over a **256-bit** interface at **~22 GB/s** aggregate. This is the system memory *and* the GPU's working memory — there is no separate VRAM pool the way Corona (4 MB dedicated RDRAM-class VRAM) and Meridian (32 MB unified DDR, but GPU-arbitrated) split it. KF4 reaches GDDR both through its own high-bandwidth path and, for coherent regions, through the RBox window.

The bandwidth progression across the line frames what changed:

| Gen | Console | Main memory | Bus | Peak |
|-----|---------|-------------|-----|------|
| 4 | Astra | 2 MB FPM DRAM | 16-bit HBI/1 @ 33 MHz | 66 MB/s |
| 5 | Corona | 4 MB EDO + 4 MB VRAM | 32-bit HBI/2 @ 66 MHz | 264 MB/s |
| 6 | Meridian | 32 MB DDR @ 200 MHz | 128-bit HBI/3 | 6.4 GB/s |
| 7 | Zenith | 256 MB GDDR | 256-bit, on-die MC | ~22 GB/s |

The step from 6.4 to ~22 GB/s is roughly 3.4×, and the memory pool grows 8× (32 → 256 MB) — but the qualitative change is that on Zenith the GPU shares that pool coherently rather than drawing from a private window, and the controller lives on the CPU die.

### 4.2 Address-space layout highlights

The Zenith memory map is a router address space, but it is a *superset* that preserves everything below it. Three tiers matter:

- **High memory / router space.** The bulk of the 256 MB GDDR is mapped into the high region the OoO core has used since Meridian introduced high memory above `0x8000_0000`. Zenith's router fabric address space lives here, along with the coherent GPU regions reached through the RBox window.
- **Legacy low windows, preserved verbatim.** The entire `0x0000_0000`–`0x1FFF_FFFF` region — RAM base, the nest/scratchpad alias at `0x1F00_0000`, boot ROM at `0x1FC0_0000`, and MMIO (GPU/audio/pad registers) at `0x1E00_0000` — is preserved at the *same base offsets* Astra defined in 1991 and every later console kept. This is what lets a trapped Gen4/Gen5/Gen6 access decode correctly: when Gloaming's compat stack re-vectors an old MMIO reference, the address lands in the same window the original silicon would have used.
- **Legacy MMIO via the external HBI/3 bridge.** The router keeps an external **HBI/3-compatible bridge** for legacy peripheral MMIO decode. Trapped low-window accesses that target real peripheral behavior are routed out to this bridge, which speaks the older bus family's decode. The bridge is a router peripheral; it exists so back-compat has a physical place to land old-console I/O.

The design rule is the family rule stated in the canon lineage: **legacy MMIO windows stay at their original base addresses in every memory map**, and Zenith honors it despite having completely re-architected the fabric above those windows.

---

## 5. KF4 graphics subsystem

### 5.1 The engine

Graphics is **"Kingfisher-4" (KF4)**, part **HMS-V740** — the fourth step of the Kingfisher line that began as Astra's KF1 sprite/tile blitter, became Corona's KF2 textured-triangle engine, and matured into Meridian's KF3 fixed-function-with-T&L pipeline. KF4 is a **unified-ish programmable-shader** design: vertex and pixel shaders, **8 shader pipes**, a **floating-point framebuffer**, and hardware shadow maps. Headline throughput is **~6 Gpixel/s** fill and **~120 M tri/s**, backed by **256 MB GDDR** on a **256-bit** interface at **~22 GB/s**.

Against KF3 (Meridian: ~1.6 Gpixel/s, ~25 M tri/s, 32 MB DDR VRAM, 128-bit, 5.3 GB/s), KF4 is roughly 3.75× the fill rate, ~4.8× the triangle rate, and ~4× the memory bandwidth — with the added structural change of programmable shaders replacing KF3's programmable-ish fixed-function pixel pipeline and its "Talon-TL" hardware T&L unit.

### 5.2 Coherent memory and the fallback stack

KF4's defining architectural property on Zenith is that it is **coherent with the CPU through the RBox window**. Where every earlier Kingfisher either drew from private VRAM (KF2, KF3) or shared main RAM without coherency (KF1's UMA), KF4 can see CPU-written data through the shared L2 without an explicit flush handoff. This is the hardware substrate the Zenith developer model calls "RBox coherency," and it is the same window the compat layer reuses to fake old UMA semantics.

KF4 also retains, in silicon, the **KF3, KF2, and KF1 fixed-function fallback pipelines**. This is the graphics side of three-generation back-compat: when Gloaming boots a Meridian title, KF4 presents its KF3-derived fixed-function/T&L path; a Corona title gets the KF2-derived textured-triangle path; an Astra title gets the KF1-derived sprite/blit path. The fallbacks are not emulation — they are the older pipelines carried forward in hardware, exactly as KF3 carried KF2/KF1 fallbacks for Meridian's two-generation back-compat.

---

## 6. Audio subsystem

Audio is **"Plover-2" (HMS-A96)**, the second programmable audio DSP in the line and the direct successor to Meridian's Plover (HMS-A64). Plover-2 is **128-voice**, fully programmable via microcode, **96 kHz**, **7.1**-channel, with real-time convolution reverb and **hardware AC-3 and DTS decode**, backed by **4 MB ARAM**.

The step from Plover: Meridian's Plover was 64-voice, 48 kHz, 5.1, with hardware AC-3 decode and 2 MB ARAM — itself the first user-programmable audio DSP in the line, replacing the fixed-function Sanderling-2 (Corona, 24-voice) and original Sanderling (Astra, 8-voice). Plover-2 doubles voices and ARAM, doubles sample rate to 96 kHz, extends channel layout to 7.1, and adds DTS decode alongside the inherited AC-3.

Compatibility is handled the way the audio line always handles it — **compat microcode banks**. Plover-2 runs a **Plover compat bank** for Meridian titles and a **Sanderling-2 compat bank** for Corona voice tables, mirroring how Meridian's Plover ran Sanderling-2 tables in a compatibility microcode bank. Audio for a Gen4/Gen5/Gen6 title is reproduced by loading the appropriate microcode, not by re-implementing the old DSP in the CPU. ARAM is streamed over the router fabric via DMA, the successor to the HBI/2 (Corona) and HBI/3 (Meridian) ARAM DMA streaming paths.

---

## 7. Storage and media

Zenith is the first console in the line to pair optical media with a fixed disk.

### 7.1 Aperture-2 blue-laser optical

The optical drive is **"Aperture-2" (HMS-D95)**, reading a proprietary **"Halo-BD" blue-laser disc: 25 GB at 36 MB/s**. This is the third optical format the line has fielded, after Corona's Halo-MO magneto-optical (540 MB, 1.4 MB/s) and Meridian's Aperture DVD-ROM (4.7 GB, 11 MB/s). Halo-BD is a ~5.3× capacity step over DVD and ~3.3× the read rate.

Aperture-2 carries a **triple-pickup sled**: it reads Halo-BD, Gen6 DVD, *and* Gen5 Halo-MO from one mechanism. This is the optical half of three-generation back-compat, and it is the direct extension of Meridian's Aperture dual-pickup sled (which read DVD and Halo-MO for two-generation back-compat). The sled is the physical prerequisite for booting an old title at all — the compat stack cannot re-vector I/O for media it cannot read.

### 7.2 Rookery HDD

Zenith adds an internal **40 GB "Rookery" HDD (HMS-H40)** for installs, caching, and save data. This is a genuinely new subsystem — no prior Halcyon console had a fixed disk; saves lived on cart battery SRAM (Astra), Talon-2 save slots (Corona), or removable flash (Meridian's 8 MB "Acorn" card, Zenith's "Acorn-2" over USB/HPort/4). The HDD underpins the Zenith developer model's install/cache patterns: titles can stage assets off Halo-BD to the Rookery HDD for lower-latency working-set access than the optical sled provides.

The HDD and optical drive both attach to the router's I/O side; large-block streaming from either lands in GDDR through the memory controller.

---

## 8. I/O fabric and controllers

Peripheral I/O is **HPort/4 = USB 2.0 (480 Mb/s)** plus a **wireless RF dock**. HPort has evolved from Astra's synchronous-serial HPort/1, through Corona's hot-plug HPort/2, to Meridian's USB-derived 12 Mb/s HPort/3; HPort/4 is the USB 2.0 step, a 40× raw-rate jump over HPort/3. Per the family's back-compat discipline, HPort/4 **still enumerates HPort/3 devices**, so Meridian-era peripherals attach to Zenith.

The controller is the **HC-4 "Peregrine pad"** — wireless, dual analog sticks, pressure-sensitive face buttons, a motion sensor, and rumble. It continues the raptor-named controller line (Astra's HC-1 "Merlin pad," Corona's HC-2 "Kestrel pad," Meridian's HC-3 "Harrier pad"), and like every pad before it, it exposes the earlier button maps underneath so that older titles — and the Kingfisher boot egg — see the inputs they expect. Zenith supports **up to 4 wireless plus 2 wired** controllers.

**The Kingfisher egg.** The line-wide boot easter egg is preserved: holding **Down + Select + both secondary buttons** at cold boot draws the kingfisher and scrolls the seven founders' initials. On Zenith the combo is honored by the Peregrine pad's compatibility button map and by the Gloaming compat stack, so booting a Gen4 title on Zenith still yields the Gen4 kingfisher. Service and back-compat procedures use the egg as the canonical "is the compat PALcode live?" diagnostic.

---

## 9. System software and the compat stack

Boot ROM and system software are **HSF "Gloaming" v4.x**, an **8 MB network-updatable flash** hosting a full **HLE menu OS** — the times-of-day firmware line's fourth entry, after Sunrise (Astra), Daybreak (Corona), and Noonlight (Meridian, the first field-updatable firmware). Gloaming extends Noonlight's field-update capability to network update and adds the menu OS shell absent from every earlier generation.

The architectural centerpiece of Gloaming is the **three-image compat stack**: it bundles **Noonlight, Daybreak, and Sunrise compat PALcode images**, selectable at boot. This is how the single-uniprocessor HABI/PALcode model is preserved on dual-core silicon. HABI-1 (Gen4/Gen5) is a strict subset of HABI-2 (Gen6/Gen7); its syscall gate numbers, register conventions, and struct layouts are frozen, and Gloaming's PALcode honors every one of them. When Zenith boots an older title, the appropriate compat image is loaded, the legacy low-window MMIO map is live, the matching KF4 fixed-function fallback and Plover-2 compat microcode bank are selected, the triple-pickup sled reads the old media, and the RBox coherency window reproduces the old UMA memory model. Three generations of back-compat converge in one box: the trap-and-re-vector mechanism Meridian pioneered for two generations, extended to three by carrying a third PALcode image and a third optical pickup.

---

## 10. Data-flow paths and bandwidth budget

A few concrete paths tie the blocks together:

- **CPU compute loop.** Goshawk core → L1 → shared 1.75 MB L2 → (on miss) RBox → on-die memory controller → GDDR. No chip crossing until GDDR. The two cores contend at the L2 and at the memory controller's schedule, not on a shared external bus.
- **CPU↔GPU shared data.** CPU writes land in L2; KF4 reads them through the RBox coherency window without an explicit flush handoff. This is the path that did not exist before Zenith — on Meridian the GPU sat behind VRAM arbitration.
- **Graphics working set.** KF4 shader pipes ↔ 256 MB GDDR on the 256-bit path at ~22 GB/s, shared with CPU traffic through the controller's scheduling. Framebuffer is FP; shadow-map and multi-pass traffic ride the same GDDR budget.
- **Audio.** Plover-2 streams ARAM samples over the router via DMA into its 4 MB ARAM working set; mixed 7.1 output leaves the DSP independently of the GDDR budget except for sample fetch.
- **Media staging.** Aperture-2 (Halo-BD, 36 MB/s) or Rookery HDD → GDDR through the memory controller; the HDD exists to give titles a lower-latency staging tier than the 36 MB/s optical sled.
- **Legacy MMIO.** Trapped Gen4/5/6 accesses → preserved low-window decode → external HBI/3 bridge for real peripheral behavior. This path is deliberately slow and narrow; it exists for correctness, not throughput.

The bottom line of the Zenith architecture is the shift from *arbitration* to *routing*. Meridian's ~6.4 GB/s was a shared budget every agent fought over through one split-transaction bus. Zenith's ~22 GB/s is delivered across a router that lets the two cores, the GPU coherency port, and the memory controller operate on concurrent transactions, with the external legacy bridge relegated to a peripheral role it holds solely so that fifteen years of Alpha titles — Astra through Meridian — still boot, still decode their MMIO, and still draw their kingfisher.
