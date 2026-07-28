# Corona Developer SDK & Programming Guide

**Halcyon Entertainment Systems — Developer Relations**
**Target:** Corona (Rigel), 5th generation · HMS-5164 "Sparrow" @ 200 MHz · KF2 (HMS-V520) · Sanderling-2 (HMS-A16)
**SDK:** CoronaDK 2.3 ("Daybreak toolchain") · HABI-1 ABI · HBI/2 · Halo-MO media
**Supersedes for G5:** nothing — this is the primary G5 dev reference. **Assumes fluency with:** *Astra Developer SDK & Programming Guide* (the G4 book). If you shipped a Talon-cart title, most of your instincts carry; the three things that change your life are GX2, real 3D on KF2, and the fact that your content no longer fits in a ROM you can execute in place.

---

## 0. What actually changed from Astra

If you are coming off the *Astra Developer SDK & Programming Guide*, internalize these four deltas before you touch a line of code:

1. **The GX MAC ops became a real SIMD unit.** On Larke you hand-scheduled packed 16-bit multiply-accumulates one pair at a time on the integer datapath. On Sparrow, GX2 is a 64-bit vector engine with its own register conventions. Your old GX code still assembles and runs — the opcodes are additive (see the *Alpha AXP Console Subset & GX SIMD Extension Reference*) — but if you leave it as-is you are using a Ferrari as a doorstop.
2. **KF2 draws triangles, not quads.** KF1's affine textured quad is now a fallback path (the back-compat layer uses it; you should not). You feed the GPU transformed, perspective-ready vertices and it does perspective-correct texturing, Z-buffering, and bilinear filtering in hardware.
3. **Content lives on a disc with a 200 ms seek.** Talon carts were zero-latency execute-in-place at 8 MB/s. Halo-MO is 540 MB at 1.4 MB/s sustained with a mechanical head. You must stream, and you must hide the seek. This is the single biggest behavioral change in the SDK.
4. **You have 4 MB of main EDO DRAM plus 4 MB of dedicated VRAM.** Astra's 2 MB UMA is gone. VRAM is a separate 32-bit window; getting art into it is a DMA problem, not a `memcpy`.

The HABI-1 ABI is unchanged and frozen. Your register conventions, syscall gate numbers, and struct layouts are identical to Astra — see the *HABI-1 → HABI-2 ABI Reference & Migration Guide* for the formal guarantee. Code you linked against Sunrise's syscall table links against Daybreak's the same way. That stability is deliberate and it is why this guide spends its pages on the new silicon rather than re-teaching the calling convention.

---

## 1. Toolchain and the build model

CoronaDK 2.3 ships `hcc` (the Halcyon C compiler, `-mcpu=sparrow`), `has` (assembler), `hld` (linker with Daybreak PALcode-aware relocations), and the `mo-master` disc image builder. The compiler is the same lineage as the Astra `hcc`; the new flags you care about:

- `-mgx2` — enable GX2 intrinsics and auto-vectorization of inner loops over packed 8/16-bit data.
- `-mnest2` — allow the register allocator to spill hot vectors into the 16 KB nest-2 scratchpad instead of L1. Off by default; turn it on only for measured hot loops (§3).
- `-mgeom` — emit the geometry-assist prologue that pins the transform pipeline to nest-2 and opens the HBI/2 vertex FIFO to KF2 (§4).
- `-fschedule-ev5` — schedule for Sparrow's quad-issue in-order pipeline (two integer + two FP pipes, 7-stage int / 9-stage FP). This is on at `-O2`. In-order means **the compiler's schedule is the schedule** — there is no OoO core to rescue a bad instruction order. (The line does not get out-of-order execution until Osprey on Meridian; see *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation*.)

A CoronaDK title is two artifacts: the **boot image** (a small HABI-1 executable that Daybreak loads from the disc lead-in at power-on, ≤ 512 KB, resident) and the **stream volume** (everything else, laid out on the Halo-MO disc by seek-optimized ordering — see §5). `mo-master` takes a manifest and produces the `.moi` image you send to mastering. Budget your resident boot image tightly: after Daybreak's runtime (which holds ~180 KB of the 4 MB main RAM for the compat PALcode shadow, HPort/2 stack, and MO driver), you have roughly **3.86 MB** of main DRAM to work with. VRAM's 4 MB is yours entirely.

---

## 2. GX2 vectorization

GX2 is a 64-bit-wide integer/fixed-point SIMD unit sharing Sparrow's integer register file view but with vector semantics on packed lanes. Supported packings:

- **8×8-bit** (`gxb`) — pixels, color channels, ADPCM nibbically-adjacent bytes.
- **4×16-bit** (`gxw`) — the workhorse: fixed-point coordinates, audio samples, lightmap accumulators.
- **2×32-bit** (`gxl`) — accumulators, 16.16 fixed-point when you need the headroom.
- **4×16 dot-product** (`gxdot`) — a fused packed multiply-and-horizontal-add producing one 32-bit result, purpose-built for lighting.

Throughput: GX2 issues one vector op per cycle on one of the two integer pipes, so at 200 MHz a `gxw` MAC does **4 lanes × 200 M = 800 M 16-bit MACs/s** peak, and because it co-issues with a load on the other integer pipe you can sustain that against a streaming operand feed if — and only if — your operands are in L1 (8 KB, dual-ported D-cache) or nest-2. Miss to the 96 KB Scache and you eat ~24 cycles; miss to main EDO DRAM over HBI/2 (32-bit @ 66 MHz, 264 MB/s peak) and you eat ~64 cycles and the vector unit stalls. **GX2 is bandwidth-starved before it is compute-starved.** Keep working sets resident.

### 2.1 Intrinsics idiom

```c
#include <corona/gx2.h>

/* Blend two 32-pixel RGBA spans, 8-bit lanes, alpha in a[] */
void blend_span(gxb8 *dst, const gxb8 *src, const gxb8 *a, int n) {
    for (int i = 0; i < n; i += 8) {          /* 8 bytes / vector */
        gxb8 s = gx_ld8(&src[i]);
        gxb8 d = gx_ld8(&dst[i]);
        gxb8 al = gx_ld8(&a[i]);
        /* (s*al + d*(255-al)) >> 8, saturating, per lane */
        gxb8 r = gx_maddsat8(s, al, gx_mulsat8(d, gx_subsat8(gx_splat8(255), al)));
        gx_st8(&dst[i], r);
    }
}
```

Two things to note. First, `gx_maddsat8` is a single GX2 op — the saturating packed multiply-accumulate that Larke's GX group could only do 16-bit-at-a-time. Second, the loop is 8-wide, and the compiler at `-O2 -mgx2` will software-pipeline it two iterations deep to cover the 2-cycle load-to-use latency on the D-cache. Do not unroll it yourself; the `-fschedule-ev5` scheduler already knows the pipe geometry and hand-unrolling usually *loses* because you defeat its slot packing.

### 2.2 The dot-product lever for lighting

The `gxdot` op is the reason KF2 titles can afford per-vertex Gouraud lighting on the CPU. A packed 4×16 dot-product of a normal `(nx,ny,nz,1)` against a light direction `(lx,ly,lz,ambient)` produces the intensity in one issue slot:

```c
gxw4 normal = gx_ld16(&vtx->n);      /* nx,ny,nz,1 in 4.12 fixed */
gxw4 light  = gx_ld16(&scene->L0);   /* lx,ly,lz,amb in 4.12    */
int32_t I = gxdot(normal, light);    /* 8.24 accumulator         */
I = clamp24(I, 0, GX_ONE);
```

Measured: full three-light Gouraud on a 900-vertex character costs **~11.2 µs** on Sparrow with GX2 versus ~78 µs doing it in scalar Alpha FP. That 7× is the entire budget difference between "lighting on" and "lighting off" for a 60 Hz game. The *HMS-5164 "Sparrow" Programmer's Reference Manual* has the full `gxdot` accumulator-precision table; do not assume 32-bit — the accumulator is 8.24 and it saturates, so pre-scale your normals into 4.12 to avoid clipping bright specular sums.

---

## 3. The nest-2 scratchpad and DMA

Larke had a 2 KB nest RAM for display-list loops. Sparrow's **nest-2 is 16 KB**, mapped at the same architectural role (fixed physical window, aliased near the top of the low map — see the *Corona Memory Map & MMIO Register Reference*), but with a new capability: **DMA to and from the GPU**. This is the mechanism underneath geometry-assist, and it is also how you stage VRAM uploads without blocking the CPU.

Rules that will save you:

- Nest-2 is **not** cache-coherent with the D-cache in the same way main RAM is. If you write a vertex through the normal cached path and then DMA nest-2 to KF2, you can ship stale data. Use `nest_flush()` (a single PALcode-lite fence) after CPU writes and before kicking a nest→GPU DMA. This is the single most common Corona bug in first-party postmortems.
- The nest→VRAM DMA engine moves **8 bytes/cycle at the HBI/2 clock** → ~528 MB/s burst, higher than the DRAM path because it is a dedicated channel. Batch your texture uploads into ≥ 2 KB runs; sub-256-byte DMAs are dominated by the ~14-cycle channel setup.
- Reserve nest-2 by region, not by address. `nest_alloc(NEST_GEOM, 8192)` gives geometry-assist its 8 KB and leaves you 8 KB for audio double-buffering (§6). Hard-coding offsets breaks when the Daybreak runtime grows in a firmware revision.

The `-mnest2` flag lets the allocator treat a declared `__nest` array as a spill target. Use it for the transform scratch matrix and the active vertex window, nothing else — 16 KB disappears fast.

---

## 4. Geometry-assist: the KF2 pipeline from the app side

KF2 does **not** have a hardware T&L unit. (That arrives as Talon-TL on KF3 — see *Kingfisher-3 (KF3) Graphics Programming Guide* — and the "Talon" name is a deliberate lineage hook from the Gen4 cartridge through to that transform unit.) On Corona, **you** transform and light vertices on Sparrow with GX2, and geometry-assist mode streams the results directly into KF2 over HBI/2 without a round-trip through main DRAM.

The pipeline you build:

```
[model verts in DRAM] --stream--> [GX2 transform+light in nest-2] --HBI/2 vertex FIFO--> [KF2 setup/raster]
```

### 4.1 The geometry-assist loop

Under `-mgeom`, the compiler pins a 32-entry vertex FIFO window in nest-2 and gives you `geom_push()`, which writes a fully-transformed vertex into the FIFO; when the FIFO reaches its high-water mark (24 entries), a background nest→KF2 DMA drains it into KF2's setup unit. Your job is to keep the FIFO fed:

```c
geom_begin(KF2_TRISTRIP);
for (int i = 0; i < mesh->nv; i++) {
    gxw4 v = gx_ld16(&mesh->pos[i]);
    gxw4 c0 = gx_mtx_row(M, 0), c1 = gx_mtx_row(M, 1),
         c2 = gx_mtx_row(M, 2), c3 = gx_mtx_row(M, 3);
    int32_t x = gxdot(v, c0), y = gxdot(v, c1),
            z = gxdot(v, c2), w = gxdot(v, c3);
    int32_t I = clamp24(gxdot(gx_ld16(&mesh->n[i]), light), 0, GX_ONE);
    geom_push_xyzw_i(x, y, z, w, mesh->uv[i], I);   /* KF2 does the perspective divide */
}
geom_end();
```

KF2 performs the **perspective divide and perspective-correct texture interpolation in hardware** — you ship clip-space `(x,y,z,w)`, not screen-space. This is the big win over KF1, where you divided on the CPU and shipped affine quads that swam under perspective. Measured KF2 throughput with a well-fed geometry-assist loop is **~1.2 M tri/s**, matching the canon headline; a poorly-fed loop (FIFO starving because your transform missed to Scache) drops to ~600 K tri/s and you will see KF2 idle in the profiler.

### 4.2 Feeding rate math

KF2 setup consumes a vertex every ~11 GPU cycles at its fill-limited rate. Your GX2 transform+light per vertex is ~4 `gxdot` + overhead ≈ 9 issue slots ≈ 9 cycles at 200 MHz. The CPU is *just* fast enough to keep KF2 fed — which is why nest-2 residency of the transform matrix and light constants is mandatory, not optional. One Scache miss per vertex (24 cycles) triples your per-vertex cost and the GPU starves. Pin `M`, `light`, and the active vertex window with `-mnest2`; verify with `geom_stats()` that FIFO-empty cycles are < 3%.

### 4.3 The 2D and blit path

KF2 retains KF1's blitter as a fallback (the back-compat layer uses it for Gen4 titles; see the *Gen6 Backward-Compatibility Deep-Dive* for how this same silicon path gets reused two generations later). For your own HUD/2D you can use `kf2_blit()` — it drives the same blitter but with KF2's alpha-blend and 4 MB VRAM. Do **not** mix a 2D blit into the middle of a geometry-assist batch; the FIFO drain and the blitter contend for the same VRAM write port and you will stall both. Close the geometry batch (`geom_end()`), then blit.

---

## 5. Halo-MO streaming

This is where Corona titles are won or lost. The disc is **540 MB, 1.4 MB/s sustained, ~200 ms seek** (drive HMS-D54). At 60 Hz you have 16.6 ms per frame; a single seek is **twelve frames**. You cannot seek inside a frame loop and stay real-time. Everything below is about never surprising the head.

### 5.1 Layout is the algorithm

`mo-master` places files by a *play-order manifest* you author. The rule: **things read together must be physically adjacent, in the order the head will want them.** A level's geometry, its textures, its audio bank, and its trigger scripts should form one contiguous run so that entering a level is one seek followed by a long sequential read at 1.4 MB/s. The Astra SDK never made you think about this — carts were random-access at zero latency. This is the biggest mental shift from the *Astra Developer SDK & Programming Guide*.

Interleave streamed audio with the geometry it plays under. A 3-minute 44.1 kHz ADPCM music track is ~3.9 MB; if you drop it in one lump the head parks on it and your texture streamer starves. `mo-master` supports **striping**: `stripe(music.adpcm, level3.geo, 64k)` interleaves 64 KB chunks so a single sequential read feeds both the audio ring and the texture loader without a seek.

### 5.2 The double-buffered stream loop

Never read synchronously. The MO driver exposes an async request queue; you post reads and get completions:

```c
mo_req r;
mo_read_async(&r, MO_STREAM_TEX, tex_lba, tex_ring.tail, 128*1024);
/* ... run several frames of gameplay ... */
if (mo_poll(&r) == MO_DONE) tex_ring_commit(&tex_ring, 128*1024);
```

Size reads to hide seeks: at 1.4 MB/s a 128 KB read is ~91 ms, so posting the *next* read ~6 frames before you need the data covers both the 200 ms seek and the transfer if the target is a fresh track. **Prefetch depth of two** (one in flight, one queued) is the sweet spot; deeper wastes the ~1.5 MB of DRAM you can afford for stream rings and rarely helps because the head is the bottleneck, not the queue.

### 5.3 Budget

Reserve **~1.5 MB** of your 3.86 MB main budget for stream rings (texture ring 768 KB, audio ring 512 KB, script/geo ring 256 KB). That leaves ~2.3 MB resident for gameplay code and hot data — tight, but the whole point of streaming is that not everything is resident. First-party titles that ignored this and tried to keep a level fully resident hit the wall at ~1.9 MB of art and looked like Astra games.

### 5.4 The cart slot is still there

The retained **Talon-2 cart slot** is for save data (battery SRAM) and for booting Gen4 Talon carts under the Sunrise-in-a-box compat PALcode — see the *HSF "Daybreak" Boot ROM & System Software Specification*. You may use a Talon-2 save cart as **fast random-access scratch** for tiny hot data (it is memory-mapped, zero-seek, ~8 MB/s), but do not design around it — not every unit has one inserted, and the compat layer claims the slot when a Gen4 cart is present. Detect with `cart_present()` and always have a Halo-MO fallback.

---

## 6. Sanderling-2 microcode audio

Corona's audio is the **Sanderling-2 DSP (HMS-A16)**: 24-voice, 16-bit PCM/ADPCM @ 44.1 kHz, hardware reverb/chorus, an 8-tap FIR per voice, and **512 KB dedicated ARAM**. It streams samples over HBI/2 DMA. From the app side you drive it through the CoronaDK audio library, but the interesting work — and the thing this SDK introduces over Astra's fixed 8-voice Sanderling — is **voice-table microcode**.

### 6.1 The voice-table model

Sanderling-2 runs a small microcode program per voice that describes envelope, FIR taps, and modulation routing. You author these as *voice tables* and upload them to ARAM once at level load. The full manual is the *Sanderling & Sanderling-2 Audio DSP Manual*; this guide covers only the SDK-side authoring flow.

```c
sndl2_voice v = {
    .fmt   = SNDL2_ADPCM_16,
    .rate  = 44100,
    .adsr  = { .a=4, .d=120, .s=0x6000, .r=800 },  /* ms / 1.15 level */
    .fir   = fir_lowpass_2k2,     /* 8-tap, quantized 2.14 */
    .send  = { .reverb=0x2800, .chorus=0x0000, .dry=0x7000 },
};
sndl2_upload(ARAM_VOICE(3), &v);      /* costs one HBI/2 DMA */
sndl2_key_on(3, note_to_pitch(60));
```

Because Sanderling-2 keeps its own 512 KB ARAM, sample data lives *there*, not in your 3.86 MB main budget — upload banks at load time and the DSP mixes without touching HBI/2 again except for streamed voices. A **streamed** voice (long music track that won't fit in ARAM) reads from your main-RAM audio ring via HBI/2 DMA; size that ring (the 512 KB from §5.3) to cover two MO read-completions of latency so a stream stall never underruns the DSP.

### 6.2 The FIR and reverb budget

The per-voice 8-tap FIR costs the DSP 8 MACs/sample/voice; at 24 voices × 44.1 kHz × 8 = **~8.5 M MACs/s** of the DSP's budget just for filtering, before reverb. The hardware reverb/chorus block is fixed-function and free of that budget, but its ARAM delay-line footprint (up to 64 KB for a large hall) comes out of your 512 KB. Rule of thumb: a big reverb + 24 voices of 16-bit ADPCM banks leaves you ~380 KB of ARAM for sample data; page banks in per-area if you need more, using the same striped MO layout from §5.1 so the audio bank load rides along with the level geometry read.

### 6.3 Nest-2 for audio DSP staging

If you generate audio parameters on the CPU (procedural music, dynamic mixing), stage the per-frame voice updates in the audio half of nest-2 (§3) and DMA them to ARAM in one batch per frame rather than issuing 24 individual register writes over HBI/2. One 24-voice update batch is ~1.5 KB — a single DMA, ~30 cycles including setup, versus ~24 × 14 cycles of individual MMIO. Same `nest_flush()` discipline applies.

Forward note: Sanderling-2 voice tables are **preserved as a compatibility microcode bank** on the Gen6 Plover DSP (*Plover / Plover-2 Programmable Audio DSP Manual*). Voice tables you author now run unmodified when a Corona title is played back on Meridian — another instance of the line's carry-forward discipline. Author them cleanly; they outlive this console.

---

## 7. HABI-1: the ABI you already know

The application binary interface is **HABI-1**, identical to Astra's. This section exists to state what does *not* change, because that stability is a feature you should exploit.

- **Register conventions:** same as the *Astra Developer SDK & Programming Guide*. Args in the integer arg registers, FP args in FP registers, callee-saved set unchanged. GX2 vector state uses the integer register *view* but the *HABI-1 → HABI-2 ABI Reference & Migration Guide* defines the additional GX2 caller/callee-save rules you must honor across a call boundary — vectors are **caller-saved**; do not assume a `gxw4` survives a function call.
- **Syscall gates:** the Daybreak PALcode honors every Sunrise gate number. A HABI-1 syscall you made on Astra makes the identical trap on Corona and returns the identical struct layout. New Corona services (MO async I/O, geometry-assist control, Sanderling-2) are *additional* gates above the frozen Sunrise range, never renumberings.
- **The trap discipline is frozen forward.** This is not just a Corona nicety — the same HABI-1 gate you call today is caught and honored by Osprey's back-compat trap window on Meridian and by the three-image compat stack on Zenith. Write to the documented gates and your title is, at the ABI level, portable across the remaining life of the line. (See the *Gen6 Backward-Compatibility Deep-Dive* and *Gen7 Backward-Compatibility Deep-Dive* for the mechanics.)
- **The Kingfisher egg.** Daybreak preserves the Down + Select + both secondary buttons boot combo. If you handle raw pad input at cold boot, do not swallow that chord — first-party cert **rejects** titles that intercept it, and service manuals use the egg as the canonical "is the compat PALcode live?" diagnostic. On the HC-2 "Kestrel pad" the "secondary buttons" are the two shoulder buttons; the pad still exposes the HC-1 button map underneath, so the chord means the same thing it did on a Merlin pad.

---

## 8. Putting a frame together

A canonical Corona 60 Hz frame, annotated with where each subsystem's budget goes:

1. **Poll input** (HPort/2, HC-2 Kestrel pad; analog sticks + triggers over the hot-plug serial bus). ~40 µs.
2. **Advance simulation.** Scalar Alpha FP + GX2 for anything batchable (particle integration in `gxw` fixed-point is a natural). Budget ~6 ms.
3. **Post MO prefetch** for whatever the player is about to walk into (§5.2). Non-blocking; ~2 µs to enqueue.
4. **Transform + light + feed KF2** via geometry-assist (§4). ~5 ms of CPU for ~60 K visible tris; KF2 rasterizes concurrently.
5. **Update Sanderling-2** — one batched voice-table DMA from nest-2 (§6.3). ~15 µs of CPU; DSP mixes independently.
6. **2D/HUD blit** after the geometry batch closes (§4.3). ~800 µs.
7. **Wait for KF2 vblank flip.** Whatever's left of 16.6 ms.

If step 4 blows the budget, the culprit is almost always Scache misses in the transform loop starving the geometry FIFO — go back to §4.2 and pin your matrix and lights in nest-2. If step 7 never comes (missed vblank), check `geom_stats()` FIFO-empty and `mo_poll` stalls first; those two account for the large majority of first-party frame drops on this platform.

---

## 9. Cert and mastering checklist

- **Boot image ≤ 512 KB, resident budget ≤ 3.86 MB main DRAM.** `hld --map` reports both.
- **No synchronous MO reads inside the frame loop.** Cert's automated pass flags any `mo_read_sync` on the render thread.
- **Kingfisher egg passes through** at cold boot (§7).
- **Talon-2 slot handled gracefully** whether a save cart is present, absent, or a Gen4 cart is inserted (§5.4).
- **`nest_flush()` before every nest→GPU and nest→ARAM DMA** (§3, §6.3) — the single most common source of intermittent corruption RMAs.
- **Master with a play-order manifest**, not a flat file dump — `mo-master --verify-seek` simulates head motion against your manifest and reports worst-case level-entry seek time; keep it under 400 ms.

For the silicon-level detail behind any of the above — GX2 accumulator precision, Sparrow's pipe scheduling, KF2 register formats, the exact HBI/2 DMA timing — go to the *HMS-5164 "Sparrow" Programmer's Reference Manual*, the *Kingfisher-2 (KF2) Graphics Programming Guide*, and the *Corona Memory Map & MMIO Register Reference*. This guide tells you how to build a game; those tell you exactly what the hardware does when you do.

*— Halcyon Entertainment Systems, Developer Relations. Errata to the CoronaDK team; confirmed silicon bugs are consolidated in the* Astra & Corona Consolidated Errata Sheet.
