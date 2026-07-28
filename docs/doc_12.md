# Kingfisher-3 (KF3) Graphics Programming Guide

**Part:** HMS-V630 · **Console:** Halcyon Meridian (codename Antares, 6th generation, launched 2000) · **Doc class:** GPU programming guide · **Firmware baseline:** HSF "Noonlight" v3.x · **Audience:** title engineers, engine leads, tools authors

This guide documents the Kingfisher-3 fixed-function graphics processor as programmed on Meridian production silicon. It assumes you have read the *Halcyon Meridian Hardware Architecture Overview* and are comfortable with the HBI/3 split-transaction bus as described in the *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*. Register offsets given here are relative to the KF3 register aperture; absolute placement, byte-enable behavior, and the legacy low-window aliases are the province of the *Meridian Memory Map & MMIO Register Reference*, which is authoritative where this guide and it disagree.

KF3 is the third GPU in the Kingfisher line and the direct successor to Kingfisher-2 (HMS-V520). Where KF2 rasterized textured, perspective-correct triangles but left transform, clip, and lighting to the CPU's geometry-assist path, KF3 pulls the whole front end on-die. The two headline additions are a hardware transform-and-lighting unit — **Talon-TL** — and a dual-texture pixel pipeline replicated across **four pixel pipes**. Everything KF2 could do, KF3 does faster; everything KF1 (HMS-V210) could do, KF3 still does, because the KF2 blit path and the KF1 sprite/tile path survive verbatim as in-silicon fallbacks used by two-generations-back back-compatibility. Those fallbacks are covered near the end of this guide and in depth in the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*.

## 1. Device summary and clock domains

KF3 is a single 0.18 µm die carrying the geometry front end, four raster pipes, the texture cache and filter units, the raster-output (ROP) blend/fog/Z stage, and the two legacy fallback state machines. It is not the CPU; it attaches to the HMS-6264 "Osprey" core and to the 32 MB unified DDR pool across HBI/3.

- **Raster core clock:** 400 MHz, driven by an independent on-die PLL. Four pipes × one textured pixel per pipe per clock ⇒ **~1.6 Gpixel/s** single-pass fill. Enabling the second texture stage in a single pass halves effective throughput to ~800 Mpixel/s textured, since both texels for a fragment are fetched and combined before the pipe retires.
- **Geometry rate:** **~25 M triangles/s** peak through Talon-TL with one directional light, backface cull on, and no user clip planes. Each additional active local light, and each active user clip plane, costs setup cycles in the transform stage (Section 3.6).
- **Memory:** the 32 MB unified DDR SDRAM runs at 200 MHz on a 128-bit interface. The system-side peak is **6.4 GB/s** (HBI/3, split-transaction). KF3's arbitrated slice of that pool, measured across a mixed framebuffer + texture workload, sustains **~5.3 GB/s** — the working number you should budget against, not the 6.4 GB/s bus peak. There is no separate GPU-private VRAM as there was on KF2; on Meridian the framebuffer, Z-buffer, and textures all live in the one unified pool and contend for the same 5.3 GB/s.

The move to a unified pool is the single largest behavioral change from KF2. On Corona (Rigel), KF2 owned 4 MB of dedicated RDRAM-class VRAM in a private 32-bit window, isolated from the CPU's 4 MB EDO main store. On Meridian there is one 32 MB DDR pool and KF3 competes with Osprey, the Plover audio DSP, and the DVD sled for it. Treat bandwidth as the scarce resource; on well-written Meridian titles the pixel pipes are bandwidth-starved long before they are ALU-starved.

## 2. The pipeline at a glance

A vertex entering KF3 traverses, in order:

1. **Vertex fetch / assembly** — pulls indexed or sequential vertices from a vertex array in DDR via an HBI/3 read stream, honoring the active vertex format descriptor (Section 3.2).
2. **Talon-TL transform** — object→world→view→clip via the modelview and projection matrix stacks; optional per-vertex skinning blend; perspective divide and viewport map.
3. **Talon-TL lighting** — up to eight lights, ambient/diffuse/specular, per-vertex or per-face normals; results written to the vertex color and (optionally) secondary specular color.
4. **Clip / cull** — guard-band clip against the 6 frustum planes plus up to 6 user planes; backface cull by signed screen area.
5. **Triangle setup** — edge functions, per-attribute gradients (Z, W, two sets of texcoords, two colors, fog coordinate) computed in fixed-point.
6. **Rasterization** — four pixel pipes walk the triangle; each produces a fragment with interpolated attributes.
7. **Texture** — up to two texel fetches per fragment per pass, bilinear/trilinear filtered, through the texture cache.
8. **Texture combine** — the two texels, the interpolated (primary) color, and the specular color are folded by the combiner tree (Section 4.3).
9. **Per-pixel fog** — fog factor evaluated from the interpolated fog coordinate, blended into the combined color (Section 4.4).
10. **Raster output** — depth test, stencil, alpha test, alpha blend, dither, and framebuffer write.

Steps 1–5 are Talon-TL and setup; steps 6–10 are the pixel pipe and ROP. The KF2 and KF1 fallbacks tap into this diagram at step 6 (KF2 blit reuses the raster + ROP path with transform bypassed) and at a wholly separate sprite engine (KF1), described in Section 8.

## 3. Talon-TL: hardware transform and lighting

The "Talon" name is deliberate and recurs across the line: the Gen4 cartridge was the Talon cart, the Gen5 mainboard kept a Talon-2 save slot, and here in Gen6 the geometry engine is Talon-TL. It is the first hardware T&L unit in a Halcyon console. On KF2 you fed the GPU screen-space, pre-lit vertices computed by the Sparrow core's GX2 geometry-assist mode; on KF3 you feed object-space vertices and matrices, and the GPU does the math.

### 3.1 Matrix stacks

Talon-TL maintains three matrix stacks in on-die registers:

- **Modelview stack** — depth 24, 4×4 single-precision. The top of stack is the active object→view matrix.
- **Projection stack** — depth 4, 4×4.
- **Texture stack** — depth 4, 4×4, one per texture unit (two units ⇒ two independent texture matrices), used for projected textures, cube-map reflection coordinate generation, and scrolling.

Matrices are loaded through the `TL_MATRIX_PORT` register window: write the 16 IEEE-754 single words, then issue `TL_LOAD` (replace TOS) or `TL_MULT` (post-multiply TOS). `TL_PUSH`/`TL_POP` move the stack pointer. Talon-TL composes modelview×projection internally into a cached 4×4 clip matrix; you never build the composite yourself, and you must not — the unit revalidates its cached composite lazily on the first vertex after any stack write, and hand-composed matrices defeat a fast-path invariant the setup stage relies on.

Matrix words are consumed by the GX3 128-bit datapath's packed FP32 lanes on the way in, which is why Talon-TL matrix loads are cheap relative to the transform work they enable — see the GX3 FP16/FP32 vector notes in the *HMS-6264 "Osprey" Programmer's Reference Manual* and the additive opcode maps in the *Alpha AXP Console Subset & GX SIMD Extension Reference*.

### 3.2 Vertex formats

A vertex is described by a **vertex format descriptor (VFD)** written to `TL_VFMT`. The descriptor packs, per attribute, a present bit, a type (F32, S16, U8, or the packed 10-10-10 normal), and a component count. Supported attributes and their fixed pipeline slots:

- Position: F32×3 or F32×4 (w defaults to 1.0), or S16×3 with a global position scale.
- Normal: F32×3 or packed 10-10-10 signed.
- Primary color (diffuse): U8×4 (BGRA) or F32×4.
- Secondary color (specular): U8×4.
- Texcoord 0: F32×2, F32×3 (for projective/cube), or S16×2.
- Texcoord 1: as texcoord 0.
- Blend weights + matrix indices: U8×4 + U8×4, for up to 4-bone skinning (Section 3.3).
- Fog coordinate: F32×1 (optional explicit fog; otherwise fog is derived from eye-Z).

The smallest useful vertex — S16×3 position, packed normal, U8×4 color, S16×2 texcoord0 — is 16 bytes, and at that stride the vertex-fetch stream is comfortably inside the 5.3 GB/s budget even at the 25 M tri/s ceiling. The all-F32, dual-texcoord, skinned vertex is 64 bytes and will bandwidth-bound your geometry front end long before Talon-TL runs out of transform cycles. Prefer the packed forms; the *Meridian Developer SDK & Programming Guide* documents the aerie-scratchpad prefetch idioms for streaming compact vertex arrays.

### 3.3 Skinning

Talon-TL supports up to 4 matrix-weighted skinning per vertex. Matrix indices select from the modelview stack's lower 24 entries (the "palette" region); weights are U8 normalized to sum-to-one in hardware. Skinned transform costs one additional modelview multiply per active weight beyond the first, drawn from the per-triangle setup budget. Skinning and user clip planes contend for the same setup slots; a heavily skinned, multi-clip-plane draw falls well under the 25 M tri/s headline.

### 3.4 Lighting model

Up to **eight** simultaneous lights, each independently directional, positional (point), or spot. Per light: ambient, diffuse, specular color; for positional lights, constant/linear/quadratic attenuation; for spots, direction, cutoff cosine, and exponent. The material model carries ambient, diffuse, specular, emissive, and a shininess exponent evaluated by a small on-die power approximation (piecewise, 16 segments — expect visible banding on very tight highlights, an errata note in the *Meridian Errata Sheet*).

Lighting is per-vertex; KF3 has no per-pixel lighting. The specular term is computed separately and, when secondary-color output is enabled, is added *after* texturing in the combiner so that texture does not darken highlights (the classic "separate specular" behavior). Normals are transformed by the inverse-transpose of the modelview, which Talon-TL derives on-die from the current modelview whenever it is loaded; rescale/normalize of unit normals after non-uniform scale is a `TL_LIGHT_CTL` bit.

### 3.5 Clip, cull, viewport

Guard-band clipping trivially accepts triangles wholly inside an oversized guard rectangle (±2048 screen units beyond the viewport), clipping analytically only the triangles that cross the true frustum or a user plane. Backface cull uses signed screen-space area with a windedness bit. The viewport transform maps NDC to the active render target; depth range is programmable via `TL_DEPTHRANGE` and feeds a 24-bit Z-buffer (Section 6).

### 3.6 Feeding Talon-TL, and the GX3 pre-transform path

Two submission models coexist:

- **Immediate-through-pushbuffer:** vertices in DDR arrays, referenced by draw commands in the HBI/3 push buffer (Section 7). This is the default and the fast path.
- **GX3-assisted pre-transform:** for procedural geometry (morph targets, cloth, particle expansion) you may transform or generate vertices on Osprey using the GX3 128-bit SIMD unit and hand KF3 already-clip-space vertices with Talon-TL's transform stage set to identity/bypass. This is the spiritual descendant of KF2's mandatory GX2 geometry-assist, now optional. Use it only when the CPU is genuinely adding value (deformation the fixed-function unit can't express); for static and skinned meshes, let Talon-TL do the work — Osprey has better things to do.

Each extra active light costs roughly 2–3 setup cycles/vertex; each user clip plane roughly 2; skinning weights beyond the first roughly 3. Budget geometry accordingly and measure — the 25 M figure is one light, cull on, no user planes, 16-byte vertices resident in the vertex cache.

## 4. Multitexture and the pixel pipeline

### 4.1 Four pipes

The raster front end walks each triangle in 2×2 pixel quads and distributes fragments to four identical pixel pipes. Quad-granular rasterization means derivatives (for mip selection) are computed by finite differences across the quad for free; it also means a triangle covering a single pixel still occupies a quad, so sub-pixel-triangle-heavy geometry wastes three-quarters of the pipes. Keep triangles at or above a few pixels of area where you can.

### 4.2 Two textures per pass

Each pipe has two texture address generators and one filter unit time-shared across them, so a dual-textured fragment takes two fetch/filter cycles — this is the source of the ~800 Mpixel/s dual-textured rate versus 1.6 Gpixel/s single-textured. Both texture units draw from a shared, 4-way, ~24 KB texture cache backed by the DDR pool. Because there is no private VRAM, texture bandwidth is framebuffer bandwidth; a dependent, poorly-localized second texture (e.g., a full-screen projected map) can double your per-fragment DDR traffic and is the most common cause of a KF3 title missing frame rate.

If a material needs more than two textures, use multiple passes with the ROP in additive or modulate-blend mode. Two-pass, two-texture-per-pass (four texture layers) is the standard KF3 "detail + base + lightmap + gloss" recipe; the second pass re-rasterizes the geometry, so it costs geometry as well as fill.

### 4.3 The combiner tree

Per texture stage, the fetched texel and an input color/alpha are combined by a fixed operation set: REPLACE, MODULATE, DECAL, BLEND, ADD, ADD_SIGNED, and a dot-product mode (DOT3) that computes a per-fragment dot of two signed RGB vectors — the mechanism for tangent-space bump mapping on KF3, since there is no per-pixel lighting. Stage 0's output is stage 1's input; stage 1's output goes to fog. The primary (interpolated diffuse) color enters at stage 0; the secondary specular color is added after stage 1 when separate-specular is enabled. Constant color registers `TC_ENV0`/`TC_ENV1` supply the BLEND/interpolation constants.

DOT3 against a normal map in texture unit 0 and a base map in unit 1, with a per-vertex light vector delivered through texcoord0's third component, gives serviceable per-pixel bump lighting at the cost of both texture units — a technique KF2 could not do at all and KF4's programmable shaders make trivial (see the *Kingfisher-4 (KF4) Graphics Programming Guide*).

### 4.4 Per-pixel fog

Fog on KF3 is genuinely per-pixel, not the per-vertex approximation KF2 used. The fog coordinate (either interpolated eye-Z or the explicit vertex fog attribute) drives one of three fog curves — LINEAR, EXP, EXP2 — evaluated per fragment against `FOG_COLOR`, `FOG_START`/`FOG_END` (linear) or `FOG_DENSITY` (exponential). Because it is evaluated after the combiner and before blend, fog correctly attenuates alpha-blended and additive layers. Per-pixel fog removes the tessellation-dependent fog seams that plagued KF2 large-polygon skyboxes; porting a Corona title, you will usually want to re-tune fog constants rather than inherit them.

### 4.5 Cube maps

KF3 adds cube-map textures: six square faces, a single mip chain per face, sampled by a 3-component texcoord. The texture matrix stack (Section 3.1) can generate reflection or normal coordinates on the fly from the eye vector, giving environment-mapped reflections and cheap specular-from-cubemap. Cube faces are stored as six standard 2D textures with a shared header; face selection and seam filtering are hardware. A reflective cube map consumes one of your two texture units, so reflective *and* base-textured surfaces use both units and run at the dual-textured fill rate.

## 5. Texture formats and memory

Supported texel formats:

- **RGBA8888** (32 bpp), **RGB565** (16 bpp), **RGBA4444** / **RGBA5551** (16 bpp).
- **Paletted** CI8 (256-entry) and CI4 (16-entry), palette in RGBA8888 or RGB565 — the direct descendant of KF1's palette hardware, retained because paletted textures halve or quarter texture bandwidth.
- **Compressed** CMPR, a 4-bpp block format (4×4 blocks, two endpoints + 2-bit indices) — 8:1 versus RGBA8888. This is the workhorse; ship compressed and reserve uncompressed for UI and gradients.
- **Cube** faces in any of the above.

Textures are stored **tiled** (32×32-texel tiles, texels swizzled within a tile) for cache locality; the `TEX_LAYOUT` bit distinguishes tiled from linear, and linear textures pay a heavy cache-miss penalty — only render targets used as textures and DMA'd blit sources should be linear. Mip chains are hardware-generated on load or supplied. Maximum texture size is 1024×1024; LOD bias, min/mag filter (point/bilinear/trilinear), and anisotropy (up to 4×, and it is expensive) are per-texture-unit state.

Budget texture working set against bandwidth, not just capacity. 32 MB holds a lot of texture, but the 24 KB cache and the 5.3 GB/s slice mean the texels you *touch per frame* are what matters. A 640×480×2-texture-layer scene refetching poorly-tiled RGBA8888 will saturate DDR before it fills the frame.

## 6. Framebuffer and the memory budget

Everything lives in the 32 MB unified DDR pool. A representative Meridian budget at 640×480, double-buffered, 24-bit color + 8-bit stencil, 24-bit Z:

- Front buffer: 640×480×4 B = **1.20 MB**
- Back buffer: 640×480×4 B = **1.20 MB**
- Depth/stencil (Z24S8): 640×480×4 B = **1.20 MB**
- **Framebuffer subtotal: ~3.6 MB**

That leaves ~28 MB nominal for textures, vertex/index arrays, push buffers, and whatever the title's game code and the Noonlight runtime hold resident in the shared pool. In practice, reserve:

- **Push buffer(s):** double-buffered, 512 KB–2 MB total (Section 7).
- **Vertex/index arrays:** highly title-dependent; a heavy scene streams these.
- **System/firmware resident:** the Noonlight v3.x runtime, HABI-2 gate tables, and the back-compat trap-window structures hold a low-single-digit MB; consult the *Meridian Memory Map & MMIO Register Reference* for the exact reserved extents — do not assume the full 32 MB is yours.

Higher resolutions are supported (KF3 will scan out up to 720×576 for PAL and interlaced 480i/576i; there is no HD path — that arrives with KF4). At 720×576, Z24S8 double-buffered, the framebuffer subtotal climbs to ~4.9 MB, and texture pressure rises accordingly.

**Anti-aliasing:** KF3 offers 2× ordered-grid supersampling of the whole target, which doubles framebuffer footprint *and* fill cost — a 640×480 2×SSAA target is a 1280×480 internal buffer downfiltered on scanout. Most titles spend the fill elsewhere. There is no multisample (coverage-only) mode; that too is a KF4 feature.

**Render-to-texture** is supported: bind a texture as the color target, render, then bind it as a source (mark it linear or re-tile via a blit). This is how you build the cube-map faces for dynamic reflections and the shadow-projector maps that pass for shadows on this generation.

## 7. Command submission over HBI/3

KF3 is fed by a **push buffer**: a ring of command packets in DDR that the GPU's command processor reads via HBI/3 split-transaction bursts. A packet is a header word (opcode + count) followed by payload words. The command processor advances a GET pointer; the CPU advances a PUT pointer by writing `KF3_PUT`. The split-transaction bus (new in HBI/3 — HBI/2 on Corona was in-order) lets KF3 have many outstanding read requests against the vertex arrays and textures in flight, which is what makes the unified-memory design tolerable; the *HBI Bus Family Protocol Reference (HBI/1–HBI/4)* covers the transaction encoding.

Key command classes: matrix/stack ops, render-state loads (a single opcode can load a run of state registers), texture binds, and draw commands (indexed/sequential, with primitive type: triangle list/strip/fan, line list/strip, point list). State is sticky; set it once and draw many. Build push buffers double-buffered — fill buffer B on the CPU while KF3 drains buffer A — and use the aerie-scratchpad prefetch DMA idioms from the *Meridian Developer SDK & Programming Guide* to keep the command stream construction off the critical DDR path.

Synchronization is via a fence/write-back mechanism: a `KF3_FENCE` packet, when reached by the command processor, writes a value to a DDR address the CPU polls or waits on. Use fences to know when a render target is safe to reuse as a texture, and to pace the CPU so it does not overrun the GPU by more than one frame.

## 8. In-silicon fallback pipelines and back-compat

KF3 carries two earlier Kingfisher pipelines physically on the die, not as emulation but as real state machines, so that Meridian's back-compat layer can run Gen4 (Astra) and Gen5 (Corona) titles at native speed. This is the two-generations-back guarantee; KF2 only had to fall back one generation (to KF1 sprites), and it did so with a subset of this same machinery.

- **KF2 fallback (2D/blit + KF2 3D):** the KF2-derived blit engine and the textured-triangle path are reachable directly. Back-compat for Corona titles routes the title's KF2 register writes — trapped by the Osprey back-compat trap window at their original legacy MMIO offsets — into KF3's KF2-compatible register decode. The KF2 3D pipe reuses KF3's raster and ROP hardware with Talon-TL bypassed (Corona did transform on the CPU via GX2, and the trapped title still does), so a Corona game gets KF3's faster fill but its own geometry model. The private-VRAM window KF2 expected is emulated inside the unified pool; the trap window remaps KF2's 32-bit VRAM accesses to a reserved DDR extent.
- **KF1 fallback (sprite/tile):** the KF1 sprite-and-tile blitter and its 4096-color-from-15-bit palette hardware are present for Astra titles. Down at this layer, a trapped Astra title's writes to the Gen4 GPU MMIO window (preserved at its original base per the memory map's legacy-low-window guarantee) drive the KF1 sprite engine directly, producing the same 128-sprites-per-line, affine-quad output the HMS-V210 did — into a framebuffer the trap window has pointed at DDR.

Both fallbacks share KF3's scanout, so an old title's image reaches the display through the modern video path. The **Kingfisher boot easter egg** (Down + Select + both secondary buttons) is the canonical live-compat diagnostic: if a booted Astra or Corona title still draws its own generation's kingfisher on the combo, the correct compat PALcode and the correct KF fallback pipeline are live. Service and back-compat manuals lean on this test; the mechanics of the trap window, the MMIO HLE, the dual-pickup optical sled that reads Corona's Halo-MO discs, and the KF fallback selection are all detailed in the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*.

You will not normally program the fallbacks directly from a native Meridian title, and you should not — a native title uses Talon-TL and the four-pipe path. The fallbacks exist for back-compat and are documented here so that engine authors understand what the silicon is doing when a legacy title is resident, and why the legacy MMIO windows must never be reused by native code.

## 9. Performance notes and pitfalls

- **Bandwidth first.** The unified pool and the 5.3 GB/s working slice are the governing constraint. Compress textures (CMPR), tile everything sampled, prefer 16 bpp and paletted formats, and minimize overdraw (rough front-to-back sort for opaque, Z-prepass for expensive shaders).
- **Dual-texture is half rate.** Design materials to single-pass single-texture where the art allows; reserve the second unit for lightmaps, DOT3 bump, or cube reflections that earn their bandwidth.
- **Small triangles waste pipes.** Quad-granular rasterization punishes sub-pixel geometry. Tessellate for the pixel budget, not beyond it.
- **Geometry is not free anymore, but it is cheap.** Let Talon-TL transform and light; reserve the GX3 CPU pre-transform path for deformation the fixed-function unit cannot express. Extra lights, user clip planes, and skinning weights each erode the 25 M tri/s ceiling — measure your real geometry rate.
- **Fog and specular re-tune on port.** Per-pixel fog and separate specular behave differently from KF2's per-vertex approximations; inherited constants from a Corona title will look wrong.
- **Respect reserved memory.** The framebuffer, push buffers, Noonlight runtime, and back-compat structures all live in the same 32 MB. Never assume the whole pool, and never write the legacy MMIO windows from native code — the trap window and the KF fallbacks depend on them.

For the shader-programmable successor that removes most of these fixed-function constraints — programmable vertex and pixel shaders, floating-point framebuffer, hardware shadow maps, and RBox-coherent shared memory — see the *Kingfisher-4 (KF4) Graphics Programming Guide*. For the CPU-side geometry and SIMD detail referenced throughout, see the *HMS-6264 "Osprey" Programmer's Reference Manual*; for silicon bugs and their workarounds, the *Meridian Errata Sheet (Osprey/KF3/Noonlight)*.
