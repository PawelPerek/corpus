# Kingfisher-4 (KF4) Graphics Programming Guide

**Halcyon Microsystems, Inc. — Halcyon Entertainment Systems**
**Zenith (Polaris) 7th-Generation Console · GPU part HMS-V740 "Kingfisher-4"**
**HSF "Gloaming" v4.x · HABI-2 · HBI/4 on-die router fabric**
**Document class: GPU Programming Guide · Manifest #13 · Revision 1.0**

---

## 1. Scope and audience

This guide describes how to program the Kingfisher-4 graphics processor (KF4, part HMS-V740) as shipped in the Halcyon Zenith console. It assumes you have read the *Halcyon Zenith Hardware Architecture Overview* (Manifest #4) for system context and the *HMS-7364 "Goshawk" Programmer's Reference Manual* (Manifest #8) for the CPU side of the coherency story. The RBox coherency window, address-space layout, and legacy MMIO bridge decode are specified normatively in the *Zenith Memory Map & Router Fabric Reference* (Manifest #17); this document only tells you how the GPU sees that window. Thread-scheduling and HDD-install patterns live in the *Zenith Developer SDK & Programming Guide* (Manifest #27).

KF4 is the first Halcyon GPU with fully programmable vertex and pixel shaders. If you are porting an engine forward from a KF3 (HMS-V630) title, read §9 first: KF4 retains the KF3 "Talon-TL" hardware transform-and-lighting path, the KF2 (HMS-V520) textured-triangle path, and the KF1 (HMS-V210) sprite/blit path as in-silicon fixed-function fallbacks, so your old fixed-function code still runs — but new work should target the shader core described in §3–§5.

KF4 headline numbers, for budgeting: **~6 Gpixel/s** fill, **~120 M triangles/s** peak setup, **8 shader pipes**, **256 MB GDDR** framebuffer/texture store on a **256-bit** bus at **~22 GB/s**, floating-point framebuffer formats, and hardware shadow maps. All of these are ceilings; §8 tells you what you actually get.

---

## 2. Pipeline overview

KF4 is a sort-last, immediate-mode pipeline with a programmable front and back. Stages, in order:

1. **Command fetch (CP).** The command processor pulls a ring of packets from GDDR (or, for coherent submission, from the RBox window — see §7). Packets carry register writes, state bundles, and DRAW tokens.
2. **Vertex fetch (VF).** Indexed or sequential fetch from vertex buffers, format conversion to fp32 lanes, attribute assembly.
3. **Vertex shader (VS).** One of the 8 pipes, running a VS program. Outputs clip-space position plus up to 12 interpolants.
4. **Primitive assembly / clip / cull / setup.** Fixed-function. Guard-band clip, backface cull, perspective divide, viewport transform, edge-function setup. This is the ~120 M tri/s bottleneck stage.
5. **Rasterizer.** Half-plane edge walk, 2×2 quad granularity, hierarchical-Z reject, coarse then fine coverage.
6. **Pixel shader (PS).** The same 8 pipes, time-shared with VS (see §3.1), running a PS program per covered quad. Texture sampling happens here.
7. **Raster back-end (ROP).** Depth/stencil test, alpha blend, framebuffer format conversion, write. Handles fp framebuffer pack/unpack and shadow-map depth writes.

The VS and PS stages draw from **one shared pool of 8 pipes**. KF4 is "unified-ish" — the ALU pipes are common, but the fetch front-ends (attribute fetch vs. texture fetch) are distinct, and the scheduler statically partitions pipe occupancy per DRAW rather than dynamically load-balancing mid-primitive. You choose the split with the `SQ_PIPE_SPLIT` register (§3.1). This is the pragmatic 2006 compromise: you get one instruction set and one register file layout for both shader types, without the full cost of a demand-driven unified scheduler.

---

## 3. The shader core

### 3.1 Pipe organization

Eight pipes, each a 4-wide SIMD fp32 vector ALU (xyzw) with a co-issued scalar special-function slot (rcp, rsq, log2, exp2, sin, cos). Each pipe runs a batch of **16 threads** (a "flock" — the KF4 warp) in lockstep; a flock is 4 quads for pixel work or 16 vertices for vertex work. Per pipe, the register file holds **64 vec4 general registers** shared across the resident flocks, so a shader that declares more than a handful of temporaries reduces how many flocks stay in flight to hide texture latency. Budget registers like you budget them on any latency-hiding machine: fewer temporaries → deeper latency hiding.

`SQ_PIPE_SPLIT` sets how many of the 8 pipes are biased to VS vs. PS for the current DRAW. The default `AUTO` mode gives VS the pipes it needs to keep setup fed and hands the rest to PS; for geometry-light, shader-heavy passes (deferred lighting, post-process) set `PS_HEAVY` to bias 7:1. For shadow-map generation (§6), which is position-only, set `VS_HEAVY` and expect the pixel back-end to idle.

### 3.2 Instruction set sketch — "GX-SL"

KF4 shaders are written in **GX-SL**, the shader assembly the Zenith SDK's `hlccc` compiler emits from the C-like shading language. Do not confuse GX-SL with the **GX4** CPU SIMD extension on Goshawk (that is the FMA + 4×4-matrix-transform op group documented in Manifest #8); the naming rhymes deliberately — both descend from the Gen4 GX MAC lineage — but they are different machines. Vertex code frequently pairs with GX4 on the CPU: skin on Goshawk with the GX4 matrix op, or skin in the VS; §5.3 discusses the split.

GX-SL is a fixed-length 128-bit instruction word. Every ALU op is a vec4 operation with per-component write mask, arbitrary source swizzle, source negate/abs, and an optional saturate on the result. Instruction classes:

- **Vector ALU:** `add mul mad dp3 dp4 dp2add min max frc mov cmp` (compare-select). `mad` is the workhorse; the pipe issues one `mad` per pipe per clock.
- **Scalar SFU:** `rcp rsq log exp sin cos` — one per pipe per clock, co-issued with a vector op.
- **Texture:** `sample sampl0d(LOD-explicit) samplb(bias) samplc(compare, for shadow) samplg(gradient) ld(unfiltered load)`.
- **Flow:** `if/else/endif`, `loop/endloop`, `call/ret`, `break`, `kill` (discard pixel). Flow is **flock-coherent with a per-lane mask stack**: divergent branches execute both sides masked. Depth of the mask stack is 8; nest deeper and the compiler spills predication to registers (slow). Loops with a compile-time-unknown trip count are supported up to 255 iterations via the hardware loop counter registers `aL`.
- **Constants:** 256 vec4 shared constant registers (`c0..c255`), plus 32 integer/loop constant registers. Constants are updated by CP register writes between DRAWs; updating a constant mid-batch stalls the pipe, so pack per-object constants and issue them once per DRAW.

Instruction store per shader stage: **512 instruction slots** for VS, **512** for PS. A shader longer than 512 slots must be split into passes or must use `call` into a shared subroutine bank; the compiler will warn. There is no instruction cache miss to worry about — the whole program is resident in the pipe's I-store for the life of the DRAW.

### 3.3 Precision and the shader model

All ALU is IEEE-ish **fp32** (round-to-nearest, no denormals — denormals flush to zero, a KF4 erratum note; see *Zenith Errata Sheet*, Manifest #35). Interpolants arrive fp32, perspective-corrected by fixed-function iterators. Texture samples return fp32 after filter, regardless of stored texel format (§4.2). There is no fp16 shortcut path and no fixed-point combiner mode in the programmable core — if you want the old register-combiner behavior, you are on the KF3 fallback (§9), not the shader core.

The practical model: KF4's programmable capability sits at roughly Shader Model 3-class — long programs, dynamic flow control, vertex texture fetch, gradient instructions, and no length limit that a real shader hits before the 512-slot store does. Treat it as such when porting PC-class shader techniques.

### 3.4 Vertex texture fetch

VS programs may issue `ld`/`sample` against textures. This is how you do displacement mapping, particle-position lookups, and skinning-matrix palettes stored as textures. Vertex fetch latency is long (no VS-side texture cache to speak of — the fetch goes to the shared L2 texture cache); hide it by keeping several vertex flocks in flight, i.e. keep VS register pressure low. Only point-sampled (`ld`) and bilinear fp formats are guaranteed filterable in the VS; do not rely on anisotropic in a vertex program.

---

## 4. Framebuffer, texture, and depth formats

### 4.1 Floating-point framebuffer

KF4's marquee back-end feature is the **floating-point framebuffer**. ROP can pack render-target color into:

- `FMT_R8G8B8A8` / `FMT_B8G8R8A8` — 32 bpp integer, the default and the fastest to blend.
- `FMT_R10G10B10A2` — 32 bpp, extra color range for HDR-lite without doubling bandwidth.
- `FMT_R16G16B16A16F` — 64 bpp half-float, the full HDR target. Blendable in hardware (see below).
- `FMT_R16G16F`, `FMT_R32F` — off-screen scratch for velocity buffers, depth-of-field CoC, and shadow-moment storage.
- `FMT_R11G11B10F` — 32 bpp packed float, the recommended HDR compromise: no alpha, but HDR range at 32 bpp bandwidth.

Alpha blending is supported on the fp16 targets (`R16G16B16A16F`, `R11G11B10F`) — this is the feature that makes real HDR compositing practical on Zenith. Blend on `R32F`/`R16F` single/two-channel targets is **not** supported (those are compute-style scratch surfaces); the ROP will silently drop to overwrite. Multiple render targets: up to **4 simultaneous RTs**, but the sum of their bytes-per-pixel is bandwidth-capped — see §8.

Framebuffer surfaces live in GDDR and are tiled (§4.4). A 720p (1280×720) `R11G11B10F` color target plus a 32-bit depth target is ~9.4 MB; double-buffered with a shadow atlas and G-buffer you are spending real fractions of the 256 MB. Budget surfaces explicitly — Zenith has 256 MB total and it is unified (§7), so every megabyte of render target is a megabyte the game code and streamed assets do not get.

### 4.2 Texture formats

Sampled texture formats:

- Uncompressed: `R8G8B8A8`, `R5G6B5`, `R4G4B4A4`, `A8`, `L8`, `L8A8`, `R16F`, `R16G16F`, `R16G16B16A16F`, `R32F`.
- Block-compressed: `HXT1/3/5` — Halcyon's block-compression family, bit-compatible decode for the common S3TC-style 4×4 blocks (HXT1 = 4 bpp RGB/1-bit alpha, HXT3 = 8 bpp explicit alpha, HXT5 = 8 bpp interpolated alpha). Use these for everything you can; texture bandwidth (§8) is the single most common KF4 bottleneck and 4-6× compression is the biggest lever you have.
- Depth-as-texture: `D24X8` and `D24S8` sampled through the comparison sampler for shadow maps (§6).

Max texture size 4096×4096. Cube maps, volume (3D) textures, and non-power-of-two textures (with clamp/border address modes only; no wrap on NPOT) are supported. Full trilinear and up to 8× anisotropic filtering in the pixel shader. sRGB gamma-correct sampling and gamma-correct framebuffer write are available as sampler/ROP flags — use them, and do your lighting in linear space; the fp framebuffer makes this affordable for the first time in the line.

### 4.3 Depth and stencil

`D24S8` (24-bit depth, 8-bit stencil) is the default. `D32F` floating depth is available and recommended for large view distances with a reversed-Z (near=1.0) mapping to spread precision. Hierarchical-Z ("Hi-Z") and a coarse stencil cull run ahead of the pixel shader; they are automatic but only stay armed if you avoid writing `oDepth` from the pixel shader (exporting depth disables early-Z for that DRAW — a classic KF4 performance cliff).

### 4.4 Tiling and the EDRAM question

KF4 has **no eDRAM**. All targets are in GDDR. Surfaces are stored in a **32×32 texel tile** swizzle for locality; the CP and ROP handle tiling transparently, but a CPU that touches a render target through the RBox window (§7) sees tiled data and must detile. Prefer to resolve/copy through the GPU blit path rather than CPU-walking a tiled surface.

---

## 5. Vertex processing

### 5.1 Input assembly

Bind up to 16 vertex attribute streams. Each attribute declares a source buffer, stride, offset, and format (fp32×{1..4}, fp16×{2,4}, unorm8×4, snorm8×4, short×{2,4}). VF converts to fp32 lanes for the VS. Index buffers are 16- or 32-bit; use 16-bit where your mesh fits in 65,536 verts to halve index bandwidth.

### 5.2 The vertex shader's job

Standard outputs: `oPos` (clip space, required), plus up to 12 general interpolants (`o0..o11`), a point-size export, and up to 4 clip-distance exports for user clip planes. Perspective-correct interpolation is the default; flag an interpolant `noperspective` for screen-space linear (useful for post-process fullscreen passes) or `flat` for provoking-vertex constant.

### 5.3 Skinning: VS vs. GX4

You have two places to skin. In the VS, using a matrix-palette in constants or in a vertex texture; or on the Goshawk CPU using the **GX4 4×4 matrix-transform op** (Manifest #8, §GX4) before the vertices ever reach the GPU. The tradeoff mirrors the Gen5/Gen6 geometry-assist story (KF2's CPU geometry-assist path, KF3's shift to hardware T&L): CPU-side skinning burns Goshawk cycles and DRAM bandwidth writing transformed verts, but frees GPU shader pipes; VS-side skinning is usually the win on KF4 because the 8 pipes have headroom and you avoid the write-back traffic. Skin in the VS unless you are pipe-bound in a shader-heavy pass. Note that both cores share L2 through the RBox (§7), so a CPU-skinned buffer can be consumed by the GPU without an explicit flush to DRAM if you keep it in the coherent window — this is the one case where CPU skinning gets cheaper on Zenith than it was on Meridian.

### 5.4 The Talon-TL fallback

If a VS program is not bound, KF4 routes vertices through the retained **Talon-TL** fixed-function transform-and-lighting unit inherited from KF3. This gives you the KF3 T&L semantics (single modelview-projection, up to 8 fixed lights, fixed material model) at zero shader-authoring cost, and is what the back-compat layer uses to run Meridian titles. New titles should not target Talon-TL directly — it exists for compatibility (§9) — but it is a legitimate fast path for trivial geometry (UI quads, debug lines) where writing a VS is not worth it.

---

## 6. Hardware shadow maps

KF4 provides hardware support for depth-comparison shadow mapping — the feature the marketing sheet calls "hardware shadow maps."

**Generation pass.** Bind a `D24S8` or `D32F` depth target as the only render target (no color), set `SQ_PIPE_SPLIT = VS_HEAVY`, bind a position-only VS, and null the pixel shader. The ROP writes depth only; with no color and no PS, throughput is limited by setup (~120 M tri/s) and Hi-Z, so a shadow pass is cheap in ALU but real in geometry — budget it as a second scene traversal. Depth-slope-scaled bias is a ROP register (`PA_SU_POLY_OFFSET`); set it to kill shadow acne rather than baking bias into the projection.

**Sampling pass.** Bind the depth target as a texture through the **comparison sampler**. The `samplc` instruction takes a reference depth and returns a filtered 0..1 coverage value: the sampler does the depth compare *inside* the filter, so a bilinear `samplc` gives you free **2×2 percentage-closer filtering (PCF)** in one instruction. For softer edges, issue a grid of `samplc` taps and average; the hardware compare-in-filter means each tap is one instruction, not a load-plus-compare. Cube shadow maps for omni lights and cascaded shadow maps (several depth atlases selected by view distance) are both just multiple depth targets and multiple `samplc` binds — there is no dedicated CSM hardware, you build cascades in the shader.

**Atlas budget.** A common layout: one 2048×2048 `D24F` atlas partitioned into 4 cascades of 1024×1024. That is 16 MB of GDDR for the atlas alone; combined with the fp G-buffer this is where careful surface budgeting (§4.1, §8) pays off.

---

## 7. Memory, the RBox coherency window, and command submission

### 7.1 Unified memory over the on-die router

Zenith has **256 MB of GDDR** behind Goshawk's **on-die memory controller**, addressed over the **HBI/4 on-die router fabric**. There is no separate GPU VRAM pool — CPU and GPU draw from the same 256 MB, at ~22 GB/s aggregate over the 256-bit bus. This is a return to the unified-memory model the line started with (KF1's UMA on Astra) after two generations of split VRAM (KF2's 4 MB, KF3's 32 MB dedicated). The difference is coherency.

### 7.2 The RBox window

The Goshawk on-die router exposes an **RBox coherency window**: a region of the address map where GPU accesses participate in the CPU's L2 coherency protocol. Reads and writes the GPU makes to RBox-mapped memory snoop the shared **1.75 MB L2** and the two Goshawk cores' L1s, so CPU-produced data is visible to the GPU (and vice versa) without an explicit cache flush. The exact address range and the coherency-granularity rules are normative in the *Zenith Memory Map & Router Fabric Reference* (Manifest #17); the programming-relevant facts are:

- **Coherent, low-bandwidth.** RBox traffic is snooped and is therefore slower per byte than a plain GDDR streaming read. Use RBox for *control and handoff* — command rings, small dynamic constant buffers, CPU-generated vertex data consumed once, query results, GPU-writes-CPU-reads fences — not for bulk texture streaming. Textures and static geometry belong in plain (non-coherent) GDDR, fetched at full bandwidth.
- **No manual flush on the handoff path.** The Gen6 (KF3/Osprey) model required a CPU cache flush before the GPU could see a freshly written buffer. On KF4/Goshawk, a buffer in the RBox window skips that flush: write it on the CPU, submit a DRAW that reads it, and the router's snoop guarantees visibility. This is the single biggest change to the submission model versus Meridian, and it is what makes fine-grained CPU/GPU cooperation (procedural geometry, CPU particle sim feeding a GPU draw) practical.
- **Legacy UMA emulation.** The RBox window is also what the three-generation back-compat stack uses to emulate the old unified-memory behavior of Astra/Corona/Meridian titles, presenting the GPU and CPU a shared view the way the older machines' MMIO/UMA model expected (see *Gen7 Backward-Compatibility Deep-Dive*, Manifest #37).

### 7.3 Command submission, register-level

The CP consumes a **ring buffer** of command packets. You (or the SDK's submission layer) write packets to the ring and advance the **write pointer** register; the CP chases it and updates the **read pointer**. Two register groups matter:

- **`CP_RB_BASE` / `CP_RB_SIZE` / `CP_RB_WPTR` / `CP_RB_RPTR`** — ring base, size, and the two pointers. Place the ring in the RBox window so `CP_RB_WPTR` updates are seen by the CP without a flush; this is the low-latency submission path. A second, larger ring in plain GDDR is used by the SDK for bulk static command streams.
- **Indirect buffers.** A `IB` packet points the CP at a secondary command buffer in GDDR (`IB_BASE`, `IB_SIZE`). Pre-record per-object or per-material command buffers once, then submit them by reference each frame — this is the recommended way to keep CPU submission cost down and is how the SDK's "packet list" objects work.

Packet anatomy: a packet is a header word (opcode + count) followed by payload. Key opcodes:

- `TYPE_REG_WRITE` — write N consecutive GPU registers starting at an offset (state changes, constant updates).
- `TYPE_DRAW_INDEX` / `TYPE_DRAW_AUTO` — kick a draw with an index buffer or with auto-generated indices; carries primitive type (list/strip/fan, points, lines) and vertex/index counts.
- `TYPE_SET_SHADER` — bind a VS or PS program (points at the instruction store image in GDDR; the CP loads it into the pipe I-store).
- `TYPE_EVENT_WRITE` — write a fence value / timestamp to a memory location when the pipe drains past this point; the CPU polls it (in the RBox window) for GPU-done synchronization.
- `TYPE_WAIT_REG_MEM` — CP-side wait on a memory value; used to make the GPU wait on a CPU-produced fence without CPU intervention.

Never poke GPU MMIO registers directly from game code for per-draw state — always go through the ring/packet path so state is correctly ordered relative to draws. Direct MMIO writes are for one-time init (mode set, surface base registers, `SQ_PIPE_SPLIT` defaults) done by the SDK's device-open path. Direct MMIO also happens to be where the legacy HBI/3 bridge decodes trapped Gen4/5 addresses; do not collide with those windows (Manifest #17 has the map).

### 7.4 A minimal frame, in packets

```
# once at init (direct MMIO): mode set, surface bases, default pipe split
# per frame, written to the RBox ring:

REG_WRITE  RB_COLOR0_BASE   <hdr_target_gpu_addr>     # R11G11B10F, tiled
REG_WRITE  RB_DEPTH_BASE    <depth_target_gpu_addr>   # D32F
REG_WRITE  RB_COLOR0_FMT    FMT_R11G11B10F | SRGB_WRITE
SET_SHADER VS  <vs_program_addr>
SET_SHADER PS  <ps_program_addr>
REG_WRITE  SQ_PIPE_SPLIT    AUTO
REG_WRITE  c0  <mvp matrix, 4 vec4>                   # per-object constants
IB         <material_packet_list_addr>                # pre-recorded state+draws
DRAW_INDEX PRIM_TRILIST  idx=<ib_addr> count=<n>
...
EVENT_WRITE  <fence_addr in RBox>  <frame_id>          # CPU polls this
# advance CP_RB_WPTR
```

The CPU then waits on `<fence_addr>` by reading it out of the coherent RBox window — no MMIO round-trip, no flush.

---

## 8. Bandwidth and performance budgeting

The 256-bit GDDR bus delivers **~22 GB/s** and it is shared: CPU code, GPU texture fetch, ROP writes, command fetch, audio DMA to Plover-2, and HDD/optical DMA all draw from it. Treat 22 GB/s as a whole-system budget, not a GPU-only one.

At 60 Hz that is ~367 MB per frame of *total* traffic; at 30 Hz, ~733 MB. A single-pass forward render of a 720p `R11G11B10F` frame with 32-bit depth, 3× overdraw, and one bilinear HXT1 texture fetch per pixel is roughly:

- ROP color writes: 1280×720 × 3 overdraw × 4 B ≈ 11 MB (before Hi-Z reject; Hi-Z cuts this substantially on depth-sorted scenes).
- Depth traffic: read+write, another ~10-15 MB depending on early-Z hit rate.
- Texture fetch: dominated by cache miss rate; with HXT compression and good locality, a few MB; with uncompressed textures and thrash, tens of MB.

The lessons, in priority order:

1. **Compress textures (HXT1/3/5).** Texture fetch is the usual bottleneck; 4-6× compression is the biggest single lever.
2. **Cut overdraw with a depth pre-pass or front-to-back sort.** Early-Z only helps if geometry arrives roughly sorted or you pre-lay depth. Do not export `oDepth` from the pixel shader unless you must — it disables early-Z (§4.3).
3. **Right-size render targets.** Prefer `R11G11B10F` (32 bpp) over `R16G16B16A16F` (64 bpp) unless you need blendable alpha in HDR; the 64 bpp target doubles ROP bandwidth.
4. **Keep bulk traffic out of the RBox window.** Coherent snooped reads are slower per byte; stream textures and static geometry from plain GDDR (§7.2).
5. **Batch to feed setup.** The ~120 M tri/s ceiling is a *setup* rate; tiny draws and constant churn keep you far below it. Use indirect buffers (§7.3) and pack per-object constants into one `REG_WRITE` per DRAW.
6. **Watch total-system contention.** During HDD-install or optical streaming (loading from the Halo-BD "Aperture-2" drive or the Rookery HDD), DMA eats bandwidth the GPU wanted. The SDK's streaming budget API lets you throttle background I/O during heavy render frames.

Occupancy: the 64-vec4 register file per pipe means a shader with ~8 temporaries keeps enough flocks resident to hide texture latency; past ~16 temporaries you begin to serialize on fetch latency. `hlccc -occupancy` reports the resident-flock count; treat anything below 4 as a latency-hiding risk on texture-heavy shaders.

---

## 9. Back-compatibility and the fixed-function fallbacks

KF4 carries three earlier GPUs' fixed-function pipelines in silicon so that the Zenith three-generation back-compat stack (Gloaming PALcode, Manifest #37) can render Gen4/5/6 titles natively rather than by emulation:

- **KF3 path (Meridian titles).** The full KF3 fixed-function pixel pipeline — 4 effective pixel pipes' worth of behavior, 2-tex multitexture per pass, cube maps, per-pixel fog — plus the **Talon-TL** hardware T&L unit (§5.4). Meridian titles bind no shaders; the CP routes their register writes to the KF3 decode and the Talon-TL transform. This is bit-accurate to KF3 so that pixel-exact Meridian rendering is preserved.
- **KF2 path (Corona titles).** The KF2 textured-triangle path — perspective-correct texturing, Z-buffer, Gouraud, bilinear, alpha/fog — retained for Corona back-compat. Under Corona compatibility the GPU also emulates the old dedicated-VRAM window behavior via the RBox legacy-UMA mapping (§7.2).
- **KF1 path (Astra titles).** The KF1 sprite/tile blitter and affine textured quads, palettized color, for Astra titles running under the Sunrise-in-a-box compat image.

Which fallback is live is selected by the compat image Gloaming loads at boot; the canonical diagnostic that a compat path is active is the **Kingfisher boot easter egg** — Down + Select + both secondary buttons draws the *era-appropriate* kingfisher and the seven founders' initials, so a Gen4 title booted on Zenith yields the Gen4 kingfisher (the *Zenith Service & Repair Manual*, Manifest #45, uses this as the "is compat PALcode live?" check). New KF4 titles should never bind these paths directly except Talon-TL for trivial UI/debug geometry (§5.4); everything else goes through the programmable core.

---

## 10. Idioms and pitfalls

- **HDR pipeline.** Render linear into `R11G11B10F`, do lighting in linear space, resolve to an LDR back buffer with a tone-map post-pass. The fp framebuffer plus sRGB sampler/ROP flags (§4.2) make this the default recommended pipeline on KF4 — it was not affordable on KF3.
- **Deferred shading fits, barely.** A 3-4 RT G-buffer at 720p is within the 4-RT limit and the 256 MB budget, but watch the summed bytes-per-pixel bandwidth cap (§8). Many Zenith titles run a "light pre-pass" (partial deferred) to stay under the RT-bandwidth ceiling.
- **Don't export oDepth.** Repeat from §4.3 because it is the most common cliff: writing depth from the PS disables Hi-Z/early-Z for the whole DRAW. Use alpha-test (`kill`) sparingly for the same reason — `kill` after texture makes coverage dynamic and partially defeats early-Z.
- **Constant churn kills batching.** Update `c0..c255` once per object via one packet, not per-primitive. Mid-batch constant writes stall the pipe (§3.2).
- **RBox is for handoff, not haulage.** Say it a third time: coherent window for control/fences/CPU-produced-once data; plain GDDR for textures and static meshes.
- **Skin in the VS** unless a pass is pipe-bound; use GX4 CPU skinning only when you have shader-pipe pressure and can keep the skinned buffer in the RBox window to avoid write-back (§5.3).
- **Reversed-Z** with `D32F` for large worlds; pair with a far-plane at infinity for clean precision.

---

## 11. Cross-references

- *Halcyon Zenith Hardware Architecture Overview* — Manifest #4 (system context, dual-core Goshawk, GDDR).
- *HMS-7364 "Goshawk" Programmer's Reference Manual* — Manifest #8 (GX4 SIMD, RBox from the CPU side, dual-core threading).
- *Zenith Memory Map & Router Fabric Reference* — Manifest #17 (normative RBox address range, legacy bridge decode, MMIO map).
- *Zenith Developer SDK & Programming Guide* — Manifest #27 (submission layer, packet-list objects, HDD install/cache model, streaming budget API).
- *Kingfisher-3 (KF3) Graphics Programming Guide* — Manifest #12 (Talon-TL semantics, multitexture, the fixed-function model KF4 falls back to).
- *Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith* — Manifest #37 (three-image compat stack, RBox legacy-UMA emulation, triple-pickup sled).
- *Zenith Errata Sheet (Goshawk/KF4/Gloaming)* — Manifest #35 (denormal-flush note, RBox hazards, early-Z corner cases).
- *Plover / Plover-2 Programmable Audio DSP Manual* — Manifest #19 (audio DMA that shares the 22 GB/s budget; coordinate streaming).

---

*Halcyon Microsystems, Inc. — "the errata sheet is the product." Kingfisher-4 / HMS-V740, Zenith (Polaris), 7th generation, 2006.*
