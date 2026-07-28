# Meridian Developer SDK & Programming Guide

**Halcyon Entertainment Systems — Developer Relations Group**
**Platform:** Halcyon Meridian (codename Antares), 6th generation
**Silicon:** HMS-6264C-600 "Osprey" · Kingfisher-3 (HMS-V630) · Plover (HMS-A64)
**Toolchain:** `hcc` 3.2 (Osprey backend), `haz` assembler 3.2, `kf3link`, `plc` (Plover microcode compiler) 1.6
**Firmware baseline:** HSF "Noonlight" v3.1
**Applies to:** SDK release 3.2, Meridian revision A (600 MHz)

---

This guide assumes you have shipped at least one Corona title and are comfortable with the material in the *Corona Developer SDK & Programming Guide*. Almost everything you learned about GX2 vectorization and Halo-MO streaming carries forward — but Osprey is the first out-of-order core in the line, and if you write for it the way you wrote for Sparrow you will leave half the machine on the table. Read the scheduling section first even if you skip everything else.

Register-level detail for every instruction lives in the *HMS-6264 "Osprey" Programmer's Reference Manual*; this document is about *using* the machine, not enumerating it. Where the two disagree, the PRM wins.

---

## 1. Writing for an out-of-order core

### 1.1 What actually changed under you

Sparrow (HMS-5164, EV5-class) was quad-issue but strictly in-order: it stalled the whole machine on the oldest unsatisfied dependency. You hand-scheduled around load-use latency because the core would not do it for you. Osprey does. It is 4-wide, renames all 31 integer and 31 FP registers into a 41-entry integer and 41-entry FP physical file, and retires out of an **80-entry reorder buffer**. It will find and exploit roughly a 20–30 instruction window of parallelism on its own.

The practical consequence: **stop hand-interleaving independent loads.** The scheduling tricks from the Corona SDK — software-pipelining a display-list walk by four, manually hoisting the next iteration's pointer load — now *hurt*, because they inflate register pressure and defeat the rename allocator. Compile the same loop with `hcc -O2 -mtune=osprey` and let the machine reorder it. On our internal vertex-transform kernel the hand-pipelined Corona version ran 41.2 cycles/vertex on Osprey; the naive re-let-the-core-do-it version ran 28.7.

What Osprey does *not* fix for you:

- **Branch mispredicts.** The tournament predictor (local 1024-entry × global 4096-entry, choosing via a 4096-entry chooser) is very good on regular control flow — we measure 96.8% on typical game-loop code — but a mispredict costs you the full **7-stage** front-end refill plus drained speculative work, ~14 cycles effective. Data-dependent branches inside inner loops are still poison. Convert them to GX3 selects or `cmov` (see §1.3).
- **Memory ordering.** Osprey's load/store queue will speculate loads ahead of stores it cannot yet disambiguate. When a younger load aliases an older store it did not wait for, the core replays from the load — a **load-store replay trap**, ~9 cycles. Bad `memcpy`-style aliasing and stack-slot reuse trigger these constantly. The *Meridian Errata Sheet (Osprey/KF3/Noonlight)* documents two revision-A cases where the replay predictor mis-trains; the workaround (a `mb` fence or a scratch-register launder) is there.

### 1.2 Feeding the front end

Osprey fetches 4 instructions/cycle from a **64 KB, 2-way, virtually-indexed** I-cache. Two things starve it:

1. **I-cache thrash from virtual aliasing.** Because the I-cache is virtually indexed, two virtual pages mapping the same physical line at different colors evict each other. The linker script `kf3link -mcolor` colors hot code sections to avoid this; leave it on. A mis-colored 48 KB inner-loop blob measured a 22% higher fetch-stall rate.
2. **Taken branches every few instructions.** The fetch engine delivers a full 4-wide line only up to the first taken branch. Straight-line codegen matters more here than on Sparrow. Unroll *lightly* — 2× or 4×, not 8× — so the trip count amortizes the branch without blowing the 64 KB budget.

### 1.3 Predication and GX3

The GX3 unit is the third turn of the GX SIMD lineage: Gen4's integer MAC (`GX`) became Gen5's 64-bit `GX2`, and on Osprey it is a **128-bit** datapath (two 64-bit lanes fused) that adds packed **FP16 and FP32** vector ops. GX3 opcodes are a strict superset — your GX2 vertex code from Corona runs unchanged, it just uses half the datapath. To get the other half, recompile with `-mgx3` and the vectorizer widens.

For branch elimination, GX3 gives you full-width `vsel` (per-lane select on a mask). A classic case is clamping vertex colors:

```
; clamp 4 packed FP16 color lanes to [0,1] without a branch
    vldq    v3, [r5]            ; load 4x fp16 -> low half of v3
    vmaxh   v3, v3, vZero       ; lanewise max
    vminh   v3, v3, vOne        ; lanewise min
    vstq    [r5], v3
```

Three GX3 ops, zero branches, fully pipelined at 1/cycle issue. The scalar branch-per-lane version mispredicts on gradient data and measured 6.3× slower on our lighting pass.

One caution the PRM buries: GX3 FP16 uses **round-to-nearest-even only**; there is no directed-rounding mode on the packed path. If you were relying on GX2's fixed-point 4×16 dot product for lighting (it is still there, `vdot16`), note that mixing it with the new FP16 path in the same accumulator chain costs a lane-crossing `vcvt` each way — keep a pass either all-fixed or all-FP16.

---

## 2. The aerie scratchpad and prefetch DMA

### 2.1 What the aerie is

Every Halcyon core has carried a fixed-window on-die scratchpad: 2 KB "nest RAM" on Larke, 16 KB "nest-2" (with GPU DMA) on Sparrow. Osprey grows it to a **32 KB software-managed "aerie"** with an explicit **prefetch DMA engine**. Unlike the L1/L2 caches, the aerie never speculatively fills and never gets evicted out from under you — what you DMA in stays until you overwrite it. It is mapped at a fixed physical window (see the *Meridian Memory Map & MMIO Register Reference* for the exact base; the SDK header exposes it as `AERIE_BASE`).

Use the aerie for anything with a known, streaming access pattern where you cannot tolerate cache jitter:

- display-list assembly buffers,
- the working set of a Plover mixer frame,
- skinning matrix palettes,
- the DVD ring-buffer descriptor table (§5).

Do **not** use it as a general heap. It is 32 KB. The moment you treat it like L3 you will fragment it and the DMA descriptors will fight your data.

### 2.2 Programming the DMA

The prefetch engine runs 8 independent channels, each a `{src, dst, len, stride, count}` descriptor posted to the `AERIE_DMA` MMIO block. It moves data over **HBI/3**, the split-transaction bus, at up to the DDR ceiling. The idiom is double-buffering: compute on half the aerie while the engine fills the other half.

```c
/* double-buffered vertex stream through the aerie */
aerie_dma_t ch = AERIE_CH(0);
uint8_t *bufA = (uint8_t*)AERIE_BASE + 0x0000;   /* 8 KB */
uint8_t *bufB = (uint8_t*)AERIE_BASE + 0x2000;   /* 8 KB */

aerie_post(ch, src, bufA, 8*1024, /*stride*/0, /*count*/1);
aerie_wait(ch);
for (int i = 0; i < nblocks; i++) {
    uint8_t *cur  = (i & 1) ? bufB : bufA;
    uint8_t *next = (i & 1) ? bufA : bufB;
    if (i + 1 < nblocks)
        aerie_post(ch, src + (i+1)*8192, next, 8192, 0, 1);  /* prefetch */
    process_block(cur);                                       /* compute  */
    if (i + 1 < nblocks) aerie_wait(ch);
}
```

Because HBI/3 is **split-transaction**, the `aerie_post` returns immediately and the address phase for the next block overlaps the data phase of the current one — this is the single biggest reason the Meridian bus sustains far more useful bandwidth than Corona's HBI/2 under scattered access. The bus itself is 128-bit at 200 MHz for a **6.4 GB/s** peak; in practice a well-pipelined aerie stream holds ~5.1 GB/s, versus ~1.9 GB/s realized on the same access pattern over HBI/2.

### 2.3 Prefetch distance tuning

The load-to-aerie latency for a cold DDR page is ~180 core cycles (300 ns). If `process_block` takes fewer cycles than that, you are DMA-bound and should widen the buffers or prefetch two blocks ahead. If it takes far more, you are compute-bound and a single-block-ahead prefetch is plenty — do not waste aerie space. Our rule of thumb: size each buffer so `process_block` runs ~1.5× the fill latency, then double-buffer. There is a profiler counter (`PMC_AERIE_STALL`) that tells you exactly which side you are on; the SDK's `hprof` surfaces it.

---

## 3. Kingfisher-3 and the Talon-TL pipeline

### 3.1 Where the geometry now lives

On Corona you did transform-and-lighting on the CPU (GX2 geometry-assist) and shipped screen-space triangles to KF2. On Meridian, **KF3 has a hardware T&L unit — "Talon-TL"** — and the division of labor inverts. This is the same "Talon" name thread that started with the Gen4 cartridge and the Gen5 save slot; here it is the transform engine. The full register interface is in the *Kingfisher-3 (KF3) Graphics Programming Guide*; this section is about when to use it.

KF3 headline numbers you are budgeting against:

- **~1.6 Gpixel/s** fill (4 pixel pipes),
- **~25 M triangles/s** through Talon-TL,
- **2 textures/pass** multitexture,
- **32 MB DDR VRAM** on a dedicated **128-bit** GPU bus → **5.3 GB/s**,
- hardware cube maps and **per-pixel fog**.

The decision rule: **push static and skinned geometry through Talon-TL; keep procedural/CPU-generated geometry on GX3.** Talon-TL has a fixed vertex format and a 4-light hardware model. If your lighting fits (up to 4 directional or point lights, hardware fog), hand KF3 the model-space vertices plus a matrix palette and let it transform 25 M tri/s while Osprey does gameplay. If you need something the fixed function cannot express — say, a rippling-water normal deform — do it in GX3, write screen-adjacent vertices, and submit through the raw-vertex path (KF3 still accepts pre-transformed vertices exactly the way KF2 did, which is also the path back-compat uses).

### 3.2 Feeding Talon-TL without starving fill

Talon-TL reads vertices by DMA from either main DDR (over HBI/3) or VRAM. The trap is **matrix-palette upload cost**. Each skinning matrix is 48 bytes; a 40-bone character re-uploaded per draw at 60 Hz for 30 characters is 40 × 48 × 30 × 60 = 3.4 MB/s of pure matrix traffic, which is nothing — but if you upload it *per draw call* instead of *per character* and you have 6 draws/character (LOD + shadow + reflection), you quadruple it and start contending with texture fetch on the 5.3 GB/s GPU bus. Upload palettes once per character per frame into VRAM and reference by handle.

Multitexture is 2 tex/pass. A third texture is a second pass, which re-runs the whole pixel pipe — so a naive 3-layer terrain shader halves your fill rate. Fold the third layer into a pre-baked combination texture where the art allows, or use the per-vertex color channel as a free "third input" to the register combiner. On our terrain test, folding detail+lightmap into one pass took a 1080p-equivalent scene from 41 fps to 58 fps.

### 3.3 Fog, cube maps, and the fallback pipes

Per-pixel fog is free — it is in the pixel pipe, not a pass. Use it liberally; it is also the cheapest way to hide the draw-distance pop that 32 MB of VRAM forces on large worlds.

Cube maps cost one texture slot (so a cube-mapped reflective surface with a base texture already consumes both multitexture units — no room for a third layer in the same pass). Budget accordingly.

Finally: KF3 keeps KF2's textured-triangle path and KF1's sprite/blit path **in silicon** for back-compat. You will not touch these directly — they are how the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian* renders old titles — but be aware they exist, because a stray write to a legacy KF1 sprite register (in the preserved low MMIO window) does something, and it is not what you meant. Stay in the KF3 register block.

---

## 4. Plover audio microcode authoring

### 4.1 The first programmable DSP in the line

Sanderling and Sanderling-2 were fixed-function wavetable engines — you filled voice tables and the hardware played them (see the *Sanderling & Sanderling-2 Audio DSP Manual*). **Plover (HMS-A64) is the first user-programmable audio DSP in the line.** It runs **64 voices at 48 kHz** with **2 MB of ARAM**, does hardware **AC-3 decode** and Dolby-style **5.1 downmix**, and — the new part — executes *your* microcode in its mixer path.

Plover also ships a **Sanderling-2 compatibility microcode bank** in ROM. When a back-compat title runs, Noonlight loads that bank and Plover behaves as a 24-voice Sanderling-2. You do not author against the compat bank; you author against the native Plover ISA. The full instruction set and the ARAM map are in the *Plover / Plover-2 Programmable Audio DSP Manual*.

### 4.2 The microcode model

Plover runs a fixed **480-sample frame** (10 ms at 48 kHz) as a program: it executes your microcode once per frame, and the microcode's job is to produce 480 samples per output channel into the ARAM output ring. Inside a frame you have a budget of **~5,300 DSP instruction slots per voice-equivalent** — Plover issues one mixer op/cycle at its internal 48 MHz mixer clock, giving ~480,000 slots/frame total, and the SDK accounts for it as ~7,500 slots/voice if you want all 64.

A voice is a small program fragment. The `plc` compiler takes a C-like DSL and emits a microcode image you upload once at boot:

```
; Plover microcode: one ADPCM voice with an 8-tap FIR and ADSR
voice reverb_send {
    in  s = adpcm(src);          ; hardware ADPCM decode from ARAM
    env e = adsr(a=8ms, d=40ms, s=0.7, r=200ms);
    acc  = fir8(s, coefs=@bank3); ; 8-tap FIR, coefficients in ARAM bank 3
    acc *= e;
    mix  acc -> bus.dry  gain=0.9;
    mix  acc -> bus.wet  gain=0.3;   ; feed the convolution/reverb bus
}
```

The `fir8` per-voice filter and the ADSR envelope are the same primitives Sanderling-2 had in fixed function — Plover exposes them as microcode ops so your old sound designs port directly, then you extend from there. The `adpcm` decode is hardware; do not write a software decoder, it is 40× the cost.

### 4.3 What to actually do with programmability

The wins over fixed-function Sanderling-2:

- **Per-voice DSP graphs.** You can insert a per-voice one-pole low-pass driven by a game parameter (engine RPM → cutoff) without spending a global effect slot.
- **Custom bus topology.** Route any voice to any of 8 internal buses; build your own submix tree. The reverb send in the example above is just a bus you defined.
- **Convolution reverb — carefully.** Plover-2 (Gen7) does real-time convolution in hardware; on Plover you can *approximate* it with a partitioned FIR on the wet bus, but a 4,096-tap impulse eats ~30% of the frame budget. Budget it explicitly with `plc --budget` before you commit.

### 4.4 Getting samples to Plover

ARAM is 2 MB — enough for a working set, not a whole game's audio. You stream sample banks from DVD into ARAM over HBI/3 DMA, the same way you stream anything else (§5). The Plover DMA engine is separate from the aerie engine; it has its own descriptor block. A common structure: keep the current level's ambient bed and its 30–40 most-likely one-shots resident in ARAM, stream the rest on trigger with a ~2-frame (20 ms) prefetch so the voice is resident before the game asks for it. Miss that window and the voice starts silent — the errata sheet notes Plover does **not** stall waiting for a late DMA, it plays whatever is in ARAM, which is usually the previous sample.

---

## 5. DVD streaming

### 5.1 The Aperture drive

Meridian ships the **"Aperture" DVD-ROM drive (HMS-D47)**: **4.7 GB** per disc, **8×** CAV → **~11 MB/s** at the outer edge (and roughly half that at the inner radius — plan for ~5.5 MB/s worst case). Seeks are ~120 ms average. This is a different world from Corona's Halo-MO (540 MB, 1.4 MB/s, ~200 ms seek): you have 8× the read rate and 8.7× the capacity, but the seek penalty is still enormous relative to compute, so **layout is everything**.

The dual-pickup sled that also reads Halo-MO for back-compat is invisible to you; native titles see only the DVD path. Details of the media stack are in the *Meridian Hardware Architecture Overview*.

### 5.2 Layout rules

1. **Order the disc by play order, outer-to-inner by frequency.** The outer tracks are fastest; put your streaming-hottest data (audio beds, texture streams) there. `dvdlayout` in the SDK takes a load-order manifest and produces a LBA assignment; feed it real profiler traces, not guesses.
2. **Pack co-loaded assets contiguously.** A level's geometry, textures, and audio bank should be one contiguous extent so loading it is one seek + one long sequential read. A level split across the disc costs you a seek per fragment — at 120 ms each, four fragments is half a second of stall.
3. **Duplicate small hot files.** If a 200 KB shared shader table is needed near many levels, stamp a copy next to each. Disc is cheap; seeks are not.

### 5.3 The streaming ring

Never block the game thread on the drive. Post reads to the Aperture DMA queue and let completions land in a ring buffer in main DDR. Because HBI/3 is split-transaction, drive DMA overlaps CPU and GPU traffic cleanly — the read does not stall Osprey.

```c
/* asynchronous DVD ring read */
dvd_req_t req;
req.lba   = asset->lba;
req.nbyte = asset->size;
req.dst   = ring_alloc(&g_stream_ring, asset->size);
req.tag   = asset->id;
dvd_enqueue(&req);                 /* returns immediately */
/* ... game keeps running ... */
while (dvd_poll(&done_tag)) {      /* per-frame, non-blocking */
    asset_commit(done_tag);
}
```

Size the ring for your worst-case in-flight window: at 11 MB/s and a 3-second look-ahead you need ~33 MB — which you do not have spare out of 32 MB total system RAM. In practice you run a 4–8 MB ring and a shorter look-ahead, and you lean hard on layout (§5.2) so the reads are sequential and the drive stays at full rate. This RAM pressure is the defining constraint of Meridian streaming; the 32 MB unified pool is generous next to Corona's 4+4 MB but it disappears fast once VRAM-resident working sets, the audio bed, and the stream ring all want their cut.

### 5.4 Install-less caching

There is no HDD on Meridian (that arrives with Zenith — see the *Zenith Developer SDK & Programming Guide*). The only persistent store is the **8 MB "Acorn" flash memory card** on HPort, and it is for saves, not asset caching — do not stage streamed data there, its write endurance and ~1 MB/s write rate make it useless as a cache. Everything you stream, you stream from disc every time. Design your loading around that.

---

## 6. HABI-2 and the ABI surface

### 6.1 What HABI-2 adds, and what it promises

Meridian introduces **HABI-2**, a strict **superset** of the HABI-1 ABI you shipped Astra and Corona titles against. Every HABI-1 syscall gate number, register convention, and struct layout is **frozen and still honored** — that is not a courtesy, it is the mechanism by which Osprey's **back-compat trap window** runs your old titles: a HABI-1 syscall traps into Noonlight's compat PALcode and is serviced exactly as Daybreak/Sunrise would have. The full mapping and the migration steps are in the *HABI-1 → HABI-2 ABI Reference & Migration Guide*; the short version for new development:

- **Calling convention is unchanged.** Same integer/FP argument registers, same callee-saved set, same stack alignment. Recompile a clean HABI-1 source tree with `hcc 3.2` and it is a valid HABI-2 binary.
- **New gates are additive.** HABI-2 adds gates for the aerie DMA, Plover microcode upload, KF3 T&L submission, DVD async I/O, and the Noonlight field-update/network services. These gate numbers live above the frozen HABI-1 range, so there is no collision.
- **Struct layouts grew, they did not move.** Where a HABI-1 struct gained fields (e.g. the controller state block, to carry HC-3 "Harrier pad" dual-stick + analog-face + rumble data), the new fields are appended. A HABI-1 title reading the old prefix still reads correct data — the trap window presents the truncated view.

### 6.2 Practical migration from Corona

If you are porting a Corona title:

1. **Recompile, do not rewrite.** Point `hcc -mtune=osprey` at the tree. Your GX2 code runs on GX3 as-is; opt into `-mgx3` per hot file.
2. **Delete your hand-scheduling.** As in §1.1, the software pipelines you wrote for Sparrow are now counterproductive. Let the OoO core reorder.
3. **Move geometry to Talon-TL** where it fits the fixed-function model (§3.1); leave the GX2/GX3 geometry-assist path only for the cases KF3 cannot express.
4. **Re-layout your media** for DVD (§5.2) — a straight LBA copy of a Halo-MO layout will seek itself to death.
5. **Re-home your audio** from Sanderling-2 voice tables to Plover microcode (§4.2); the compat bank exists but native Plover is where the wins are.

### 6.3 Controllers and the input block

The HC-3 "Harrier pad" arrives over **HPort/3**, a **USB-derived 12 Mb/s** serial bus that still speaks HPort/2 framing so old pads enumerate. You read it through the HABI-2 input gate, which returns the extended state block (dual analog sticks, analog face buttons, rumble command channel). If you write for the extended block, remember the Kingfisher boot egg still owns the **Down + Select + both secondary buttons** combo at cold boot across every generation — do not remap those to a game action that the firmware could sample during the boot window, or QA will file phantom-egg bugs.

---

## 7. Putting a frame together — a worked budget

A representative Meridian frame at 60 Hz (16.7 ms) for a character-action title:

| Stage | Engine | Cost | Notes |
|---|---|---|---|
| Gameplay / AI | Osprey | 4.1 ms | branch-heavy; predictor-friendly restructuring bought 0.6 ms |
| Skinning matrix build | GX3 | 1.3 ms | 30 chars × 40 bones, FP16 |
| Geometry submit | Talon-TL | (async) | 1.1 M tri this frame, well under 25 M/s |
| Fill / shading | KF3 | ~9.0 ms | 2-pass average; folding a layer saved ~2 ms |
| Audio frame | Plover | (async) | 51 voices, ~68% frame budget |
| DVD stream service | Aperture DMA | (async) | 6.2 MB this frame, sequential |
| Aerie prefetch | DMA ch0–2 | (async) | vertex + matrix + audio-bank staging |

The load-bearing point: on Meridian the async engines — Talon-TL, Plover, Aperture, aerie DMA — all run over the **split-transaction HBI/3** concurrently with Osprey, so the CPU budget is dominated by gameplay and skinning, not by shoving bytes. On Corona, the CPU spent a third of its time being the geometry engine and the DMA sequencer; that time is now free for gameplay. Spend it well.

---

## 8. Common mistakes (from developer support tickets)

- **Hand-pipelining loops for Osprey.** Covered in §1.1 — the number one ticket. Trust the ROB.
- **Data-dependent inner-loop branches.** Convert to GX3 `vsel`/`cmov` (§1.3). Mispredicts dominate profiles that "look fine on paper."
- **Per-draw matrix palette uploads.** Contends with texture on the 5.3 GB/s GPU bus (§3.2). Upload per character per frame.
- **Three-texture passes by reflex.** Each extra pass re-runs the whole pixel pipe (§3.2). Fold layers.
- **Treating the aerie as L3.** It is 32 KB of streaming scratch, not a heap (§2.1).
- **Blocking the game thread on the DVD.** Always async ring reads (§5.3); layout the disc so they stay sequential (§5.2).
- **Staging assets on the Acorn card.** It is a save device, not a cache (§5.4).
- **Late Plover sample DMA.** Plover does not stall for a late fill; prefetch 2 frames ahead (§4.4).
- **Writing legacy KF1/KF2 registers by accident.** They are live in silicon for back-compat (§3.3). Stay in the KF3 block.
- **Remapping the Kingfisher egg combo to a game action (§6.3).**

---

## 9. Where to go next

- Instruction-level behavior, pipeline latencies, replay-trap conditions: *HMS-6264 "Osprey" Programmer's Reference Manual*.
- KF3 register interface, combiner setup, T&L vertex formats: *Kingfisher-3 (KF3) Graphics Programming Guide*.
- Plover ISA, ARAM map, effect primitives: *Plover / Plover-2 Programmable Audio DSP Manual*.
- Exact address windows for AERIE_BASE, MMIO, VRAM: *Meridian Memory Map & MMIO Register Reference*.
- Bus transaction phases and byte-enable encoding: *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*.
- ABI gates and forward-compat guarantees: *HABI-1 → HABI-2 ABI Reference & Migration Guide*.
- Silicon bugs and workarounds (read this before you ship): *Meridian Errata Sheet (Osprey/KF3/Noonlight)*.
- Running your title's Astra/Corona predecessors on this hardware: *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*.

The machine is fast because everything runs at once. Schedule for concurrency, not for the CPU, and Meridian will outrun anything Tsukumo has fielded.

*— Developer Relations Group, HES. Filed against SDK 3.2 / Noonlight v3.1. Corrections to the errata alias.*
