# Manifest #37 — Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith

**Document class:** Back-compat deep-dive (G7 → G4/G5/G6)
**System:** Halcyon **Zenith** · Codename **Polaris** · 7th generation · launched 2006
**Firmware baseline:** HSF **Gloaming** v4.x, 8 MB flash, network-updatable
**Author:** Systems Engineering, Halcyon Entertainment Systems (HES)
**Cross-references:** Manifest #36 (Gen6 Deep-Dive), #23 (Gloaming spec), #35 (Zenith Errata), #8 (Goshawk PRM), #17 (Zenith Memory Map & Router Fabric Reference)

---

## 0. Purpose and thesis

Zenith is the first Halcyon console asked to run **three** prior hardware generations from a single box: Astra (Vega, G4, 1991), Corona (Rigel, G5, 1996), and Meridian (Antares, G6, 2000). Where Meridian's back-compat effort (Manifest #36) had to reach back two generations and could still lean on retained physical hardware — a real Talon cart reader path, a dual-pickup optical sled — Zenith reaches back three and must do so while its own microarchitecture has diverged sharply from the in-order Alpha cores the oldest titles were tuned against.

This document describes the **three-image compat stack** hosted in Gloaming PALcode, the **triple-pickup optical sled** in the Aperture-2 drive (HMS-D95), and the **RBox legacy UMA emulation** that lets a dual-core, cache-coherent, discrete-VRAM machine impersonate three earlier unified-memory architectures. It states, per generation, what is *faithful* (silicon or ISA does the work), what is *approximated* (high-level emulation, or HLE, substitutes a host routine), and the *known failure modes* logged against each path.

The load-bearing fact that makes any of this tractable is the **Alpha ISA spine**. All four CPUs — Larke (HMS-1064), Sparrow (HMS-5164), Osprey (HMS-6264), Goshawk (HMS-7364) — are ISA-accurate Alpha AXP. Integer and FP base instructions and the PALcode privilege model are identical across gens; only the microarchitecture (in-order → OoO → dual-core) and the additive GX SIMD extensions differ. A user-mode integer/FP binary mastered in 1991 is a *legal* instruction stream on 2006 silicon. Back-compat is therefore not an interpreter problem; it is an **I/O, timing, and memory-topology** problem. Everything below follows from that.

---

## 1. The three-image compat stack

### 1.1 What "three images" means

Gloaming carries three complete legacy PALcode images alongside its own native G7 PALcode:

- **Sunrise-compat** — the Astra (G4) privileged architecture library, descended from HSF Sunrise v1.x (128 KB original).
- **Daybreak-compat** — the Corona (G5) library, the "Sunrise-in-a-box" lineage that already nested G4 support inside G5 firmware (HSF Daybreak v2.x, 512 KB original).
- **Noonlight-compat** — the Meridian (G6) library, descended from the 2 MB field-updatable Noonlight v3.x, which already carried both Daybreak-compat and Sunrise-compat images of its own.

Because each earlier firmware nested the one before it, Zenith does not re-derive G4 support from scratch. It inherits the **Noonlight back-compat trap window** — Meridian's proven mechanism for catching HABI-1 syscalls and Gen4/Gen5 MMIO addresses and re-vectoring them to HLE handlers — and extends it upward to also trap **Gen6** behavior against Goshawk's changed core. The trap window is the same architectural device documented in the Osprey PRM (Manifest #7), now instantiated on Goshawk.

### 1.2 Image selection at boot

Compat image selection happens in Gloaming's boot path before the HLE menu OS hands off:

1. **Media probe.** The triple-pickup sled (§3) or the Talon-2 electrical path (§3.4) identifies the title's generation from disc format, cart presence, or header magic.
2. **Image swap.** Gloaming maps the matching compat PALcode image into the PALcode window and arms the trap window with that generation's MMIO decode table.
3. **World construction.** The RBox coherency window (§4) is programmed to present the legacy memory topology — 2 MB flat for G4, the 4+4 MB split for G5, the 32 MB UMA-above-`0x8000_0000` for G6.
4. **Validation.** The **Kingfisher boot-egg** is used as the canonical "is the compat PALcode live?" diagnostic (§5).

Only one legacy image is live at a time; there is no cross-generation title mixing. This is deliberate — it keeps each trap-decode table small and each timing model self-consistent.

### 1.3 HABI carry-forward, the enabling ABI guarantee

The reason a single trap window can service all three legacy ABIs is the **HABI carry-forward guarantee**. HABI-1 (Gen4/Gen5) is a strict subset of HABI-2 (Gen6/Gen7). Syscall gate numbers, register conventions, and struct layouts from HABI-1 are frozen; every later PALcode honors them. So:

- G4 and G5 titles issue **HABI-1** syscall gates. Goshawk's PALcode recognizes those gate numbers directly and routes them into the Sunrise- or Daybreak-compat handler.
- G6 titles issue **HABI-2** gates, which Goshawk speaks natively; only the *device* behind the gate (KF3 GPU, Plover audio, DVD) needs emulation, not the calling convention.

This is why the ABI axis of back-compat is essentially free and the whole engineering budget goes into I/O and timing.

---

## 2. Per-generation emulation mechanisms

### 2.1 Running Astra (G4) on Zenith

**Original machine.** Astra is a HMS-1064 "Larke" (cut-down 21064/EV4-class) at **66 MHz**, 0.75 µm, dual-issue in-order, 7-stage integer / 10-stage FP, 8 KB I + 8 KB D direct-mapped write-through L1, **no L2**, 1.55 M transistors. Memory is **2 MB** fast-page DRAM on a 16-bit HBI/1 bus at 33 MHz → **66 MB/s** peak. Media is the **Talon** mask-ROM cartridge, 1–4 MB, memory-mapped at `0x0800_0000`, 8 MB/s, execute-in-place with zero seek latency. Audio is the **Sanderling** DSP (HMS-A08): 8-voice PCM/ADPCM, 8-bit samples to 32 kHz, hardware ADSR, no FM. Graphics is **Kingfisher-1** (KF1 / HMS-V210): sprite-and-tile blitter with affine quads, ~33 Mpixel/s, drawing into main RAM (UMA — no dedicated VRAM).

**CPU: faithful.** Larke's user-mode instruction stream — including the original **GX** integer MAC group (packed 16-bit multiply-accumulate, saturating add) — runs natively on Goshawk. GX is additive across the line (GX → GX2 → GX3 → GX4), so 1991 GX code executes unchanged on the GX4 unit. No interpretation.

**Memory map: emulated via RBox.** Astra's map is reproduced verbatim inside the RBox legacy UMA window (§4): RAM at `0x0000_0000` (2 MB), the **nest-RAM alias at `0x1F00_0000`**, boot ROM at `0x1FC0_0000`, and the MMIO block at `0x1E00_0000` for GPU/audio/pad registers. The 2 KB on-die **nest RAM** scratchpad — a fixed physical window Astra titles use for tight display-list loops — is mapped into a reserved 2 KB slice of a Goshawk **aerie** scratchpad (Goshawk has a 64 KB aerie per core; 2 KB is trivially carved out) at the original physical address. This preserves the display-list idioms in the Astra SDK (Manifest #24) bit for bit.

**GPU: faithful fallback.** KF4 retains the KF3/KF2/**KF1** fixed-function fallbacks in silicon. Astra sprite/tile/affine-quad rendering runs on the KF1-derived fallback path, not a shader emulation. Fill is not rate-limited — KF4's ~6 Gpixel/s trivially covers KF1's ~33 Mpixel/s — so the *approximation risk is over-speed*, addressed by timing (§2.4).

**Audio: compat microcode bank.** Zenith's audio is **Plover-2** (HMS-A96), 128-voice programmable at 96 kHz. It runs the Sanderling-2 compat bank, and Sanderling-2 in turn carried the original Sanderling voice-table format. So Astra's 8-voice, 8-bit, 32 kHz ADPCM plays through a two-step compat lineage: Plover-2 loads the Sanderling-2 microcode bank, which honors Gen4 Sanderling voice tables. Faithful in pitch and envelope; **approximated in output path** (upsampled to 96 kHz, routed through 7.1 downmix to stereo).

**Media: HLE, no cart in the drive.** Zenith has no Talon cartridge slot on the optical mainboard. G4 Talon titles reach Zenith either through the retained **Talon-2 electrical path** (§3.4) on service/adapter hardware, or as HDD-resident images installed to the 40 GB Rookery drive (HMS-H40). The execute-in-place, zero-seek, 8 MB/s memory-mapped semantics at `0x0800_0000` are HLE'd: the trap window intercepts reads into the `0x0800_0000` window and services them from the installed image, faking the cartridge's zero-latency profile.

### 2.2 Running Corona (G5) on Zenith

**Original machine.** Corona is a HMS-5164 "Sparrow" (21164/EV5-class) at **200 MHz**, 0.35 µm, quad-issue in-order, two integer + two FP pipes, 8 KB I + 8 KB D L1, and EV5's signature **96 KB on-die L2 ("Scache"), 3-way** (no off-die L3). 9.6 M transistors. Memory is **4 MB main EDO DRAM + 4 MB GPU VRAM** on HBI/2 widened to 32-bit @ 66 MHz → **264 MB/s**; crucially the map **preserves the Gen4 window base offsets** with sizes grown, so HABI-1 code sees a familiar world. GX is promoted to **GX2**, a real 64-bit SIMD unit (packed 8×8 / 4×16 / 2×32 integer ALU + MAC, plus a fixed-point 4×16 dot-product for lighting) with a **geometry-assist mode** feeding transformed vertices straight into HBI/2. Scratchpad grows to **16 KB "nest-2"** with GPU DMA. Graphics is **Kingfisher-2** (KF2 / HMS-V520): perspective-correct textured triangles, Gouraud, Z-buffer, bilinear, ~150 Mpixel/s, ~1.2 M tri/s with geometry-assist, **4 MB RDRAM-class VRAM in a 32-bit window**, hardware alpha/fog. Audio is **Sanderling-2** (HMS-A16): 24-voice, 16-bit @ 44.1 kHz, reverb/chorus, 8-tap FIR/voice, 512 KB ARAM. Media is the **Halo-MO** magneto-optical disc: 540 MB, 1.4 MB/s sustained, ~200 ms seek, drive HMS-D54.

**CPU: faithful.** Sparrow user-mode + GX2 code runs native on Goshawk. The one subtlety is the Scache: G5 titles were tuned against a 96 KB 3-way L2, whereas Goshawk has a 1.75 MB 7-way shared L2. Cache *behavior* is not architecturally visible to a correct Alpha program, so correctness is unaffected; only timing changes (§2.4).

**Memory map: emulated, the split is the hard part.** Corona is the generation where UMA emulation stops being trivial. Astra and Meridian are unified-memory; Corona is **split** — 4 MB CPU EDO plus a *separate* 4 MB GPU VRAM in a 32-bit window. Zenith's memory is 256 MB unified GDDR behind the on-die controller, with the GPU reaching it coherently over the RBox. The compat stack must therefore **synthesize a VRAM aperture**: a 4 MB region of unified GDDR is fenced off and presented to KF2-fallback rendering as if it were the dedicated 32-bit VRAM window, while the 4 MB "main" region is presented to Sparrow code at the preserved legacy offsets. Because the RBox makes CPU and GPU L2-coherent, DMA between "main RAM" and "VRAM" — which on real Corona crossed HBI/2 — becomes an intra-GDDR coherent copy. This is faithful in result but **approximated in ordering**: real Corona had visible HBI/2 transfer latency that a few titles used as loose timing; the RBox copy is far faster (§2.4).

**GPU: faithful fallback.** KF2's textured-triangle path is retained in KF4 silicon (the KF3/KF2/KF1 fallback chain). Geometry-assist — GX2 feeding vertices into HBI/2 — is emulated by routing the GX2 vertex stream into the synthesized VRAM aperture over the RBox rather than the physical HBI/2 that no longer exists in that form.

**Audio: direct compat bank.** Plover-2 runs the **Sanderling-2 compat bank** directly (this is the primary, not the nested, target). 24-voice 16-bit @ 44.1 kHz with reverb/chorus and per-voice FIR maps cleanly onto Plover-2's larger voice count. Faithful; the 512 KB ARAM is emulated in a fenced GDDR region.

**Media: triple-pickup sled reads Halo-MO physically.** Unlike G4 carts, Corona's **Halo-MO** discs are read *physically* by the triple-pickup sled (§3). The 540 MB / 1.4 MB/s / ~200 ms-seek profile is delivered by real optics, so streaming semantics are faithful; only seek *timing* is subject to the sled's actual mechanics, which differ slightly from the original HMS-D54 (§3.3).

### 2.3 Running Meridian (G6) on Zenith

**Original machine.** Meridian is a HMS-6264 "Osprey" (21264/EV6-class) at **600 MHz**, 0.18 µm — the line's **first out-of-order core**: 4-wide superscalar, 80-entry ROB, register-renamed, EV6's local/global **tournament branch predictor**. L1 64 KB I + 64 KB D (2-way, virtually indexed), **256 KB 8-way on-die L2**. GX is widened to **GX3**: 128-bit SIMD (two 64-bit datapaths fused), packed FP16/FP32 vector for T&L. Scratchpad becomes a **32 KB software-managed "aerie" cache** with explicit prefetch DMA. Critically, Osprey introduced the **back-compat trap window** in PALcode. Memory is **32 MB unified DDR SDRAM @ 200 MHz on HBI/3 split-transaction, 128-bit → 6.4 GB/s**, with a **new high memory map above `0x8000_0000`** and the legacy `0x0000_0000`–`0x1FFF_FFFF` windows preserved verbatim. Graphics is **Kingfisher-3** (KF3 / HMS-V630): 4 pixel pipes, multitexture (2 tex/pass), hardware T&L unit **"Talon-TL"**, cube maps, per-pixel fog, ~1.6 Gpixel/s, ~25 M tri/s, **32 MB DDR VRAM**, 128-bit → 5.3 GB/s. Audio is **Plover** (HMS-A64): 64-voice, 48 kHz, first user-programmable audio DSP, 5.1 downmix, **hardware AC-3 decode**, 2 MB ARAM. Media is the **Aperture** DVD-ROM drive (HMS-D47): 4.7 GB, 11 MB/s (8×), region-coded, with **8 MB "Acorn" flash memory card** on HPort.

**CPU: faithful, but the microarchitecture finally matches.** Meridian is the *easiest* CPU target because Goshawk is an Osprey-derived OoO core — same 4-wide OoO family, same tournament-predictor lineage, same 64 KB L1 sizing per core. G6 code runs native, GX3 runs native (additive under GX4). HABI-2 is spoken natively. No syscall trapping is required for the ABI itself.

**Memory map: emulated, the closest fit.** Meridian is unified DDR (32 MB above `0x8000_0000` plus preserved low windows) — a much closer match to Zenith's unified GDDR than Corona's split. The RBox presents 32 MB of GDDR at the Meridian high-memory base, and the legacy low windows are again preserved verbatim (they must be — Meridian *itself* preserved them for its own G4/G5 trapping). The **aerie prefetch DMA** model carries forward directly: Osprey's 32 KB software-managed aerie maps into Goshawk's 64 KB aerie, and the explicit-prefetch idioms in the Meridian SDK (Manifest #26) work unchanged.

**GPU: faithful fallback, T&L included.** KF4 retains KF3's fixed-function pipeline including the **Talon-TL** hardware T&L unit behavior in the fallback path. Multitexture (2 tex/pass), cube maps, and per-pixel fog are serviced by the retained KF3 silicon fallback, not by shader recompilation. This is the highest-fidelity of the three GPU paths because it is only one generation back.

**Audio: nested compat bank.** Plover-2 runs the **Plover compat bank** — Plover-2 explicitly "runs Plover and Sanderling-2 compat banks." Meridian's programmable microcode audio (the first user-programmable DSP) is the interesting case: because Plover was itself programmable, G6 titles may ship *custom microcode*. Plover-2's compat bank emulates the Plover microcode ISA, and hardware **AC-3 decode** carries forward (Plover-2 adds DTS on top). Faithful for stock microcode; custom Plover microcode is validated title-by-title (§2.5).

**Media: triple-pickup sled reads DVD physically.** The Aperture-2 sled reads Gen6 **DVD** physically (§3). The 4.7 GB / 11 MB/s / region-coded profile is delivered by real optics. **Acorn** flash cards are enumerated through the retained HPort framing on HPort/4 (USB 2.0 still enumerates HPort/3 devices).

### 2.4 Where each generation is faithful vs. approximated — timing

The single largest source of divergence across all three generations is **clock and bandwidth over-provisioning**. The relevant deltas:

| Axis | G4 Astra | G5 Corona | G6 Meridian | G7 Zenith |
|---|---|---|---|---|
| CPU clock | 66 MHz | 200 MHz | 600 MHz | 1.4 GHz ×2 cores |
| CPU class | in-order 2-issue | in-order 4-issue | OoO 4-wide | OoO 4-wide ×2 |
| Main bus | 66 MB/s (HBI/1) | 264 MB/s (HBI/2) | 6.4 GB/s (HBI/3) | ~22 GB/s (HBI/4 router) |
| Media rate | 8 MB/s cart | 1.4 MB/s MO | 11 MB/s DVD | 36 MB/s Halo-BD |

A title tuned to a 66 MHz in-order core that busy-waits on a frame counter, or that assumes a fixed number of instructions retire per scanline, will run *catastrophically fast* on a 1.4 GHz OoO Goshawk core unless throttled. The compat stack therefore includes **per-generation timing governors**:

- **G4/G5 (in-order titles):** the governor models the original issue rules and memory latency, pacing the trap-window emulation so that MMIO-visible events (GPU register writes, audio DMA kicks, pad polls) occur on the original wall-clock cadence. This is the most fragile part of the stack because in-order titles most often encode timing assumptions.
- **G6 (OoO titles):** far less throttling needed — Osprey was already OoO with dynamic scheduling, so G6 code rarely assumes fixed instruction timing. The governor mostly rate-limits media and vsync.

**Faithful vs. approximated, summarized:**

- **Faithful (silicon/ISA):** all user-mode Alpha integer/FP execution; all GX/GX2/GX3 SIMD; KF1/KF2/KF3 rendering via retained fallbacks; Halo-MO and DVD *reads* (physical optics); Sanderling-2 and Plover audio voice/envelope behavior.
- **Approximated (HLE/synthesis):** legacy memory topology (RBox UMA/VRAM synthesis); cartridge execute-in-place (HLE from HDD image); inter-memory DMA ordering (RBox coherent copy vs. real HBI transfer); audio output path (upsampled/downmixed through Plover-2 at 96 kHz/7.1); *all timing* (governors), which is where nearly every observed defect originates.

### 2.5 Known failure modes

Logged against the compat stack (see also Manifest #35, Zenith Errata):

- **G4 nest-RAM aliasing.** A handful of Astra titles wrote to physical addresses just above the 2 KB nest-RAM window at `0x1F00_0000`, relying on the original silicon *wrapping* the alias. Goshawk's aerie carve-out does not wrap identically; these titles corrupt display lists. Workaround: per-title alias-mask in the trap table.
- **G5 VRAM-timing race.** Corona titles that used the *visible latency* of an HBI/2 main→VRAM DMA as a crude frame sync run one to two frames early on the RBox coherent copy, producing tearing. Workaround: the G5 governor inserts synthetic DMA latency for flagged titles.
- **G5 Halo-MO seek assumptions.** Titles that hard-coded the ~200 ms HMS-D54 seek as a loading-screen duration desync audio when the triple-pickup sled seeks faster (§3.3).
- **G6 custom Plover microcode.** Titles shipping non-stock Plover microcode occasionally hit opcodes the Plover-2 compat bank approximates rather than executes bit-exactly, producing subtly wrong reverb tails. Validated and patched per-title.
- **G6 region-code edge.** DVD region-coding logic in a few Aperture-era titles queries drive identity; the Aperture-2 (HMS-D95) reports a different drive part and must spoof HMS-D47 identity for those titles.
- **Cross-gen menu re-entry.** Returning from a legacy title to the Gloaming HLE menu OS requires a full compat-image teardown; a coherency-window hazard here is documented in Manifest #35 (RBox hazards).

---

## 3. The triple-pickup optical sled

### 3.1 Lineage

Back-compat optics have escalated one pickup per generation of reach:

- **Corona (G5)** read only its own **Halo-MO** (single pickup, HMS-D54).
- **Meridian (G6)** added a **dual-pickup sled** to read both DVD (its own Aperture drive, HMS-D47) and Gen5 Halo-MO.
- **Zenith (G7)** ships the **triple-pickup sled** in the **Aperture-2** drive (HMS-D95): a **Halo-BD** blue-laser pickup (its own format, 25 GB, 36 MB/s), a **DVD** pickup (Gen6, 4.7 GB, red laser), and a **Halo-MO** magneto-optical pickup (Gen5, 540 MB).

### 3.2 Why three physical pickups

The three formats are physically incompatible at the optics level: Halo-BD is blue-laser, DVD is red-laser at a different track pitch and focal depth, and Halo-MO is magneto-optical (requires a magnetic bias head and Kerr-effect readout, not simple reflectivity). No single pickup spans all three, so the sled carries three heads on a shared carriage, selected by the media-probe step of boot (§1.2). This is *faithful* media handling — G5 and G6 discs are read by real, format-correct optics, not emulated.

### 3.3 Timing divergence

The sled's *mechanical* seek profile is set by the Aperture-2 carriage, not the original drives. Halo-MO discs seek faster than the original HMS-D54's ~200 ms, and DVD access differs slightly from HMS-D47. The optics are faithful; the *latency* is not, which is the root of the G5 seek-assumption failure mode (§2.5). The media governor (§2.4) can pad seek completion for flagged titles.

### 3.4 The retained cart electrical path

Gen4 **Talon** carts are the one medium with no pickup — they are mask-ROM, not optical. Astra was cartridge-only (Talon at `0x0800_0000`, 8 MB/s, execute-in-place). Corona retained a **Talon-2 cart slot** for save data and for booting Gen4 carts; Meridian retained a **cart reader path** for its own two-gen back-compat. Zenith does **not** put a cart slot on the consumer optical mainboard, but the **Talon-2 electrical path** survives in the compat stack as the HLE target: G4 titles are installed to the Rookery HDD as images and serviced through the trap window's `0x0800_0000` interception (§2.1). Service hardware and the developer/adapter path can still drive a physical Talon-2 slot for mastering verification.

---

## 4. RBox legacy UMA emulation

### 4.1 The topology problem

Every earlier Halcyon console was **UMA or split-UMA** with the CPU and GPU sharing (or closely bridging) a single small memory:

- **Astra:** 2 MB, GPU draws directly into main RAM — pure UMA, no VRAM.
- **Corona:** 4 MB main + 4 MB VRAM — *split*, but tightly HBI/2-bridged.
- **Meridian:** 32 MB fully **unified** DDR.

Zenith is architecturally different: **256 MB GDDR** behind Goshawk's **on-die memory controller**, with the GPU (KF4) reaching memory **coherently over the RBox** — the on-die router's coherency window that gives CPU and GPU **L2-coherent** shared memory. The RBox exists for native G7 performance, but it is *exactly* the primitive needed to impersonate the older UMA topologies.

### 4.2 How the RBox reconstructs each legacy world

- **Astra (pure UMA):** a 2 MB GDDR region is fenced and mapped at `0x0000_0000`. Because the RBox already makes KF4 coherent with CPU memory, the KF1-fallback renderer drawing "into main RAM" is *natively faithful* — this is the closest topological match, since Astra had no VRAM either. Nest-RAM alias at `0x1F00_0000`, boot ROM at `0x1FC0_0000`, MMIO at `0x1E00_0000` all sit in the fenced region's legacy decode via the retained external HBI/3 bridge (§4.3).
- **Corona (split):** two fenced GDDR regions — 4 MB "main," 4 MB "VRAM aperture" — are presented at Corona's preserved offsets and 32-bit VRAM window respectively. Main↔VRAM DMA that crossed HBI/2 becomes an RBox-coherent intra-GDDR copy: correct in data, faster in time (the G5 VRAM-timing race, §2.5).
- **Meridian (unified):** a 32 MB GDDR region at the `0x8000_0000`-based high map plus preserved low windows. Nearly a one-to-one topology match; the RBox coherency simply mirrors what Meridian's unified DDR already provided.

### 4.3 Legacy MMIO decode via the retained HBI/3 bridge

HBI has evolved HBI/1 → HBI/2 → HBI/3 (split-transaction) → HBI/4 (on-die router fabric), always keeping the **same transaction semantics**: address phase, byte-enable encoding, and MMIO decode map. Zenith's HBI/4 is the on-die router, but an **external HBI/3 bridge is retained specifically for legacy peripheral MMIO decode** — and therefore for **trapped Gen4/Gen5 addresses**. When a legacy title touches an MMIO register at a Gen4 or Gen5 offset, the address decodes through this retained bridge exactly as it would have on the original bus, and the trap window re-vectors it to the correct HLE handler. The legacy low windows (`0x0000_0000`–`0x1FFF_FFFF`) are preserved *verbatim* in the Zenith memory map (Manifest #17) precisely so this decode lands correctly — a discipline inherited unbroken from Meridian, which preserved them for the same reason.

### 4.4 Coherency as the fidelity lever

The RBox's L2 coherency is a double-edged tool. It makes UMA emulation *more* faithful for Astra (GPU-writes-main-RAM is native) and Meridian (unified memory is native), but it makes Corona's *split* memory *too* coherent and *too* fast, erasing the HBI/2 transfer latency a few G5 titles depended on. Fidelity here is therefore a governor problem, not a topology problem: the data is always right; the *timing* of visible memory effects is what the G5 governor must throttle.

---

## 5. Kingfisher boot-egg validation

The **Kingfisher easter egg** is the canonical cross-generation "is the compat PALcode live?" diagnostic, and it is load-bearing for back-compat QA and field service.

**The egg.** Holding **Down + Select + both shoulder/secondary buttons** at cold boot draws the common kingfisher (*Alcedo atthis* — the literal "halcyon" bird etched on every die) and scrolls the seven founders' initials. The trigger combo is **identical on all four consoles** and is explicitly preserved by the back-compat layer.

**Why it validates the stack.** Each generation's egg lives in *that generation's* boot/PALcode image. If a Gen4 title is booting on Zenith and the correct **Sunrise-compat** image is live, the Down+Select+both-secondaries combo yields the **Astra kingfisher** — the 1991 rendering, driven by the swapped-in Sunrise-compat PALcode, not the native Gloaming egg. Likewise a Corona title should yield the Daybreak-era egg, and a Meridian title the Noonlight-era egg. The egg thus proves, in one keypress, that:

1. The correct compat PALcode image was selected and mapped (§1.2).
2. The trap window preserved the controller button-combo mapping through HPort framing translation (HC-4 "Peregrine pad" → the legacy pad map the title expects).
3. The compat firmware — not just native Gloaming — is actually executing.

**Service use.** Manifest #45 (Zenith Service & Repair) and the compat-stack fault trees use the egg as a first-line POST check: boot a known-good title of each generation with the combo held; the wrong-generation or native-Gloaming egg (or no egg) localizes the fault to image selection, the trap window, or the controller-mapping layer. It is the cheapest, most decisive back-compat diagnostic in the box.

---

## 6. Summary of the three-generation reach

Zenith runs three prior generations because the Halcyon line was engineered, from Astra forward, as **one evolving platform** rather than four boxes. The **Alpha ISA spine** makes every legacy user-mode binary a legal instruction stream on Goshawk, so back-compat is I/O and timing, not interpretation. **HABI carry-forward** (HABI-1 ⊂ HABI-2) makes the ABI axis free; the trap window services three legacy MMIO worlds against one native ABI. **HBI semantic continuity** plus the **retained external HBI/3 bridge** make legacy MMIO decode land at original offsets, in a memory map that preserves the low windows verbatim. The **triple-pickup sled** delivers faithful physical reads of Halo-MO and DVD, while the retained Talon-2 electrical path plus HDD imaging covers cartridges. The **RBox coherency window** reconstructs three UMA/split topologies out of one 256 MB coherent GDDR pool — natively faithful for Astra and Meridian, synthesized and governor-throttled for Corona. The additive **GX SIMD lineage** (GX→GX2→GX3→GX4) and the **nest/aerie scratchpad thread** (2 KB→16 KB→32 KB→64 KB) carry engine idioms forward unchanged, and the **Kingfisher egg** validates the whole stack in a single keypress.

What remains *approximated* — legacy memory-effect timing, cartridge execute-in-place, audio output path, and the per-title governor patches of §2.5 — is the residue no amount of faster silicon erases: the failure modes of back-compat are almost always the failure modes of *time*, not of *logic*.
