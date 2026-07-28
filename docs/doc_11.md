# Kingfisher-2 (KF2) Graphics Programming Guide

**Part:** HMS-V520 "Kingfisher-2" · **Console:** Halcyon Corona (codename Rigel) · **Generation:** 5 · **Bus:** HBI/2 (32-bit @ 66 MHz, 264 MB/s) · **Firmware baseline:** HSF "Daybreak" v2.0+
**Manifest #11.** Companion to *HMS-5164 "Sparrow" Programmer's Reference Manual* (GX2, geometry-assist), *Corona Memory Map & MMIO Register Reference*, and *Corona Developer SDK & Programming Guide*. Supersedes nothing; KF2's 2D path is documented as a subset here and in full in *Kingfisher-1 (KF1) Graphics Programming Guide*.

---

## 1. Device identity and clock domains

KF2 (HMS-V520) is Corona's dedicated 3D rasterizer. It is a fixed-function part: it does not run programmable shading (that arrives with KF3 — see *Kingfisher-3 (KF3) Graphics Programming Guide*). What KF2 delivers over its KF1 predecessor is a real triangle pipe — perspective-correct textured triangles, Gouraud interpolation, a hardware Z-buffer, bilinear texture filtering, and a combined alpha-blend / table-fog back end.

KF2 has three clock domains. The **raster core** runs at **75 MHz**, feeding two pixel pipes; the theoretical fill ceiling is therefore 150 Mpixel/s (2 pipes × 75 MHz), which is the headline figure. Sustained fill under bilinear + Z-read + blend is lower (see §11). The **VRAM interface** runs its own RDRAM-class channel at **250 MHz** octal-clocked on a **32-bit** data window, giving a raw local bandwidth of roughly **500 MB/s** into the 4 MB frame store. The **host interface** is a slave on HBI/2 at 66 MHz; all register writes and DMA descriptors cross this boundary. Do not assume ordering between a host-side register write and a VRAM-side effect without an explicit `KF2_SYNC` fence (§4.4).

The die carries the KF1 sprite/tile/blit engine intact as a second front end. When Daybreak's compat PALcode detects a Gen4 Talon cart and swaps in the Sunrise-in-a-box image, KF2's triangle pipe is parked and the KF1-derived blitter is exposed at its legacy MMIO offsets so a 1991 Astra title sees the world it expects. This fallback is described in §10; the primary subject of this guide is the 3D pipe.

---

## 2. Pipeline overview

The KF2 3D pipeline, from the GPU's point of view, begins **after** transform and lighting. KF2 has no vertex-transform hardware. Screen-space, perspective-ready vertices are produced on the CPU by the Sparrow core using the **GX2 geometry-assist path** and delivered to KF2 as a vertex stream (§5). KF2's stages are:

1. **Vertex fetch** — pull post-transform vertices from the vertex FIFO or a VRAM vertex array.
2. **Triangle setup** — compute edge equations and per-parameter plane gradients (1/w, s/w, t/w, r, g, b, a, z) in fixed point.
3. **Rasterization** — half-plane edge walk, two spans per clock, generating fragments.
4. **Parameter interpolation** — linear interpolation of the setup planes; perspective division per fragment.
5. **Texture address + fetch** — s/w, t/w divided by 1/w, then bilinear tap of four texels.
6. **Texture combine + Gouraud modulate** — texel × interpolated vertex color.
7. **Fog blend** — table fog against fog color by depth index.
8. **Z test** — compare fragment z against Z-buffer, conditional write.
9. **Alpha blend** — source/destination blend against the color buffer.
10. **Color write** — masked write to the active draw surface.

Stages 4–9 are the pixel pipe and are duplicated ×2. The perspective divide in stage 4 is the reason KF2 is "perspective-correct" where KF1's affine quads were not; KF1 interpolated s and t linearly in screen space and visibly swam under perspective. KF2 interpolates s/w, t/w, and 1/w linearly and reciprocates per fragment, which is exact.

---

## 3. VRAM organization and surface formats

The 4 MB VRAM is a flat local address space visible to KF2 at VRAM-relative addresses `0x00_0000`–`0x3F_FFFF`. The host reaches it through the aperture window `0x1400_0000`–`0x143F_FFFF` on HBI/2 (see *Corona Memory Map & MMIO Register Reference* for the authoritative window table; the low RAM/ROM/MMIO windows are preserved verbatim from Astra so HABI-1 code still finds them). Host aperture reads are slow — the VRAM channel prioritizes the raster core — so treat the aperture as write-mostly and never as a texture-streaming path. Bulk uploads go through DMA (§5.3), not the aperture.

VRAM is allocated by the title. There is no fixed frame-buffer address; you point KF2 at surfaces via base registers. A typical double-buffered 320×240 layout:

| Surface | Format | Bytes/px | Size @320×240 |
|---|---|---|---|
| Draw color buffer | RGBA5551 or RGB565 | 2 | 150 KB |
| Display color buffer | RGB565 | 2 | 150 KB |
| Z-buffer | Z16 | 2 | 150 KB |
| Texture pool | mixed | — | remainder (~3.5 MB) |

**Color formats.** KF2 draws to 16-bit surfaces only: `RGB565` (opaque) or `RGBA5551` (1-bit key alpha for the framebuffer path). The blend unit's alpha (§9) comes from the *interpolated vertex/texel alpha*, an internal 8-bit value, not from framebuffer alpha; the framebuffer's 1 stored bit is used for destination-alpha keying and by the KF1 fallback. There is no 32-bit color surface on KF2 — that is a KF3 feature.

**Texture formats.** Textures are stored **swizzled** in a Z-order (Morton) tile of 4×4 texels to keep bilinear taps local in the RDRAM row. Supported: `RGB565`, `RGBA5551`, `RGBA4444`, `CI8` (256-entry palette, palette in VRAM), `CI4` (16-entry), and `IA8` (intensity+alpha). Legal dimensions are powers of two from 8 to 512 per axis; non-square is allowed. There are **no mipmaps** in hardware — KF2 has a single texture level per bind. Trilinear and LOD selection are KF3 features. Titles that need mip behavior swap the bound level in software at the draw-call boundary based on a CPU-side distance estimate; the *Corona Developer SDK & Programming Guide* documents the "manual LOD ladder" idiom.

**Z-buffer.** Z16, linear or "w-buffer" (1/w-linear) selectable per pass via `Z_MODE.wbuf`. The w-buffer mode distributes precision far more evenly across the view frustum and is strongly recommended for scenes with a large far/near ratio; it costs nothing extra because 1/w is already interpolated for texturing.

---

## 4. The command model and register map

### 4.1 Register block

KF2's control registers occupy `0x1E00_0000`–`0x1E00_1FFF` in the Corona MMIO window (the same base Astra used for GPU/audio/pad MMIO, widened — the preservation is deliberate so the legacy decode still lands). Registers are 32-bit, HBI/2 byte-enable aware. All offsets below are relative to `0x1E00_0000`.

| Offset | Name | Function |
|---|---|---|
| `0x000` | `KF2_STATUS` | busy/idle, FIFO free count, pipe stall bits |
| `0x004` | `KF2_CTRL` | pipe enable, reset, 2D/3D front-end select |
| `0x008` | `KF2_FIFO` | command FIFO write port (256 entries deep) |
| `0x00C` | `KF2_FIFO_ADDR` | VRAM base of a pushed display list (DMA source) |
| `0x010` | `KF2_INT` | interrupt status/ack (vblank, FIFO-empty, page-flip done) |
| `0x020` | `CB_BASE` | color draw-buffer VRAM base |
| `0x024` | `CB_STRIDE` | color buffer stride (bytes/line) + format |
| `0x028` | `ZB_BASE` | Z-buffer VRAM base |
| `0x02C` | `Z_MODE` | test func, write-enable, wbuf select |
| `0x030` | `SCISSOR_XY` | scissor rect top-left |
| `0x034` | `SCISSOR_WH` | scissor rect width/height |
| `0x040` | `TEX_BASE` | bound texture VRAM base |
| `0x044` | `TEX_FMT` | format, log2 width, log2 height, swizzle on/off |
| `0x048` | `TEX_MODE` | wrap S/T (repeat/clamp/mirror), filter (point/bilinear) |
| `0x04C` | `TEX_PAL` | palette VRAM base (CI4/CI8) |
| `0x050` | `COMBINE` | texel×color modulate mode, alpha source select |
| `0x060` | `BLEND` | src factor, dst factor, blend enable |
| `0x064` | `FOG_MODE` | fog enable, table select, fog color (RGB565) |
| `0x068` | `FOG_TABLE` | 64-entry fog density LUT write port |
| `0x070` | `DISP_BASE` | displayed buffer VRAM base (latched at vblank) |
| `0x074` | `DISP_CFG` | video timing preset, interlace, output format |

### 4.2 FIFO and display-list model

There are two ways to feed KF2: **PIO** (push commands one word at a time into `KF2_FIFO`) and **DMA display lists** (build a command buffer in main RAM or VRAM, write its base to `KF2_FIFO_ADDR`, and let KF2 pull it over HBI/2). DMA is the normal path; PIO exists for setup and for one-off state pokes. Always check `KF2_STATUS.fifo_free` before a PIO burst — the FIFO is 256 entries and a blind overrun stalls the host on the HBI/2 write.

A command word is `[8-bit opcode][24-bit payload]`, optionally followed by payload words. The primitive opcodes:

| Opcode | Mnemonic | Payload |
|---|---|---|
| `0x01` | `NOP` | — |
| `0x02` | `SET_REG` | reg index + value (register write via FIFO, keeps ordering) |
| `0x10` | `TRI` | 3 vertex indices or 3 inline vertices |
| `0x11` | `TRI_STRIP` | count + vertices |
| `0x12` | `TRI_FAN` | count + vertices |
| `0x20` | `VTX_ARRAY` | VRAM base + count (bind a vertex array) |
| `0x30` | `LOAD_TEX` | DMA texture from RAM/MO-staged buffer into VRAM |
| `0x40` | `CLEAR` | fast color+Z clear of the scissor rect |
| `0x50` | `FLIP` | request page flip at next vblank |
| `0xFF` | `SYNC` | pipeline fence + optional interrupt |

Prefer `SET_REG` inside the FIFO over raw MMIO register writes when the state change must be ordered relative to draws: a bare MMIO write to, say, `TEX_BASE` races the FIFO because it takes the host path, not the command path. This ordering hazard is listed in the *Astra & Corona Consolidated Errata Sheet* (KF2 erratum V520-07); the `SET_REG`-in-FIFO discipline is the sanctioned workaround.

### 4.3 A minimal draw

The following display list clears, binds a texture and render state, and draws one textured Gouraud triangle. Values are illustrative; vertex layout is §5.1.

```
SET_REG  CB_BASE   = 0x000000        ; draw buffer at VRAM 0
SET_REG  CB_STRIDE = 0x0280 | FMT565 ; 640 bytes/line, RGB565
SET_REG  ZB_BASE   = 0x025800        ; Z after color
SET_REG  Z_MODE    = LESS | ZWRITE | WBUF
SET_REG  SCISSOR_XY= 0
SET_REG  SCISSOR_WH= (320<<16)|240
CLEAR    color=0x0000 z=0xFFFF
SET_REG  TEX_BASE  = 0x100000
SET_REG  TEX_FMT   = FMT565 | (6<<4) | (6<<0)   ; 64x64
SET_REG  TEX_MODE  = REPEAT_S | REPEAT_T | BILINEAR
SET_REG  COMBINE   = MODULATE | ALPHA_FROM_VERTEX
SET_REG  BLEND     = SRC_ALPHA | ONE_MINUS_SRC_ALPHA | EN
SET_REG  FOG_MODE  = EN | TABLE0 | FOGCOL(0x7BEF)
TRI      v0 v1 v2
SYNC     int=1
```

### 4.4 Synchronization

`SYNC` (opcode `0xFF`, or `KF2_CTRL.sync`) drains the pipe and, if requested, raises `KF2_INT.sync`. You need a `SYNC` before you reuse VRAM you just rendered into (e.g. render-to-texture), before you reclaim a vertex array in RAM that a `VTX_ARRAY` command referenced, and before reading a rendered surface back through the aperture. The `FLIP` command carries an implicit sync against the surface being retired but **not** against textures — do not overwrite a texture in VRAM in the same frame you drew with it without an intervening `SYNC`.

---

## 5. Vertex feed from GX2 geometry-assist

KF2 does not transform vertices. Corona's answer to hardware T&L is the **GX2 geometry-assist mode** on the Sparrow CPU: the GX2 SIMD unit transforms, lights, clips, and projects vertices, then streams the resulting screen-space vertices directly into HBI/2 for KF2 to consume. This is the load-bearing relationship of the whole Corona 3D story, and it is why the tri/s headline (~1.2 M tri/s) is quoted *with CPU geometry-assist* — the number is a CPU+GPU joint figure, not a GPU-alone figure. The GX2 side is specified in the *HMS-5164 "Sparrow" Programmer's Reference Manual*; this section covers only the format KF2 expects at the wire.

### 5.1 Vertex format

KF2 consumes a fixed 32-byte screen-space vertex:

| Field | Bits | Notes |
|---|---|---|
| `x` | 16.4 fixed | screen X, sub-pixel |
| `y` | 16.4 fixed | screen Y, sub-pixel |
| `z` | 0.16 | normalized depth for Z16 |
| `inv_w` | 8.16 fixed | 1/w, for perspective divide |
| `s_over_w` | 12.12 | texcoord S premultiplied by 1/w |
| `t_over_w` | 12.12 | texcoord T premultiplied by 1/w |
| `r,g,b,a` | 4×8 | Gouraud vertex color, GX2 lighting output |

Critically, KF2 expects **s/w and t/w already divided** on the CPU. GX2's fixed-point 4×16 dot-product (the lighting/projection primitive introduced with GX2) produces `1/w` as a by-product of projection; the geometry-assist routine multiplies s and t by that `1/w` before packing the vertex. KF2 then linearly interpolates `s/w`, `t/w`, `1/w` across the triangle and divides per fragment (§6). If you hand KF2 raw s,t (unmultiplied), you get affine — the KF1 behavior — which is occasionally what a 2D-in-3D HUD wants; setting `COMBINE.affine` skips the per-fragment reciprocal for exactly that case and buys back fill rate.

### 5.2 The nest-2 double buffer

The recommended feed uses the **16 KB "nest-2" scratchpad** on the Sparrow core (grown from Astra's 2 KB nest, and now DMA-capable to/from the GPU — see the Sparrow PRM and the SDK's geometry-assist patterns). Structure the geometry loop as a software double buffer: GX2 transforms a batch of vertices into one half of nest-2 while the nest-2 DMA engine pushes the previously-filled half into KF2's vertex FIFO over HBI/2. With a 512-vertex batch (16 KB / 32 B), the DMA and the transform overlap almost perfectly, and the CPU rarely stalls on FIFO back-pressure. This overlap is what lets the 264 MB/s HBI/2 link keep both the vertex stream and texture DMA fed without starving either; budgeting the link is covered in the *Corona Hardware Architecture Overview*.

### 5.3 Texture and array DMA

`LOAD_TEX` (opcode `0x30`) DMAs a swizzled texture image from a main-RAM staging buffer (typically filled from a Halo-MO stream) into a VRAM texture slot. `VTX_ARRAY` binds a VRAM-resident vertex array for indexed `TRI` calls, which is preferable to inline vertices for meshes with high vertex reuse (shared strips) because it moves the reuse off HBI/2 entirely. For streamed, single-use geometry the FIFO-inline path (§5.2) wins; for static meshes the VRAM array wins. The SDK's chapter on "geometry-assist engine patterns" quantifies the crossover at roughly a 1.6× vertex-reuse ratio.

---

## 6. Triangle setup and rasterization

Setup takes three screen vertices and computes edge functions `E0,E1,E2` (half-plane form, 16.4 sub-pixel) plus the interpolation planes for every varying: `1/w, s/w, t/w, r, g, b, a, z`. Each plane is stored as a start value plus dX and dY gradients in fixed point. Setup is not free — it costs ~24 raster cycles per triangle — so very small triangles (< ~8 fragments) are setup-bound rather than fill-bound; this is the "small-triangle wall" that caps the practical tri/s below the 1.2 M headline for dense meshes.

Rasterization is a half-plane edge walk producing **two adjacent fragments per clock** (the ×2 pixel pipe). Backface culling is by signed setup area, `CTRL.cull` selecting CW/CCW/none. Fragments outside the scissor rect (`SCISSOR_XY`/`SCISSOR_WH`) are killed before the pixel pipe. There is no coverage anti-aliasing on KF2; edge AA arrives with later parts. For sub-pixel accuracy the 4 fractional bits of X/Y are honored in the edge walk, which materially reduces vertex "wobble" on slow-moving geometry compared to KF1's integer quads.

Per fragment, the pixel pipe computes `w = 1 / (1/w)` via a hardware reciprocal (12-bit seed + one Newton step, ~1/4096 relative error) and forms `s = (s/w)·w`, `t = (t/w)·w`. That error is below a texel for textures ≤ 512 and is the reason 512 is the max legal texture dimension.

---

## 7. Texturing and bilinear filtering

With `s,t` recovered, KF2 addresses the bound texture (`TEX_BASE`, `TEX_FMT`, `TEX_MODE`). Wrap modes are per-axis repeat / clamp / mirror. Filtering is per-bind: `POINT` (nearest texel) or `BILINEAR` (four-texel bilinear). Bilinear fetches the 2×2 texel neighborhood and blends by the fractional part of `s,t` in 4-bit fractions (16 blend levels per axis). Because textures are stored swizzled in 4×4 Z-order tiles (§3), the four bilinear taps almost always fall in the same RDRAM page, so bilinear costs one VRAM page-open in the common case rather than four; this is the entire reason for the swizzle and it roughly triples effective texture bandwidth versus a linear layout.

`CI8`/`CI4` paletted textures are filtered **after** palette lookup — the four indices are expanded through `TEX_PAL` to RGB565 and *then* blended, which is correct (blending indices would be nonsense). This costs a small palette-cache warm-up on the first fragment of a paletted triangle; keep a triangle's palette stable across its span (you have no choice — palette is per-bind).

The combine stage (`COMBINE`) modulates the filtered texel by the interpolated Gouraud color: `out.rgb = texel.rgb × vtx.rgb`, with modes for `REPLACE` (texel only), `MODULATE` (the default), `DECAL` (texel over vtx by texel alpha), and `ADD`. The alpha routed to the blend unit is selected by `COMBINE.alpha_src`: from the texel, from the interpolated vertex alpha, or their product. Untextured Gouraud triangles set `COMBINE=REPLACE_VTX` and skip the texture fetch entirely, which frees a VRAM read and runs at full fill.

---

## 8. Gouraud shading

Gouraud is simply the linear interpolation of the per-vertex `r,g,b,a` planes set up in §6. GX2 lighting produces the vertex colors on the CPU; KF2 interpolates them. There is no per-pixel lighting and no specular separation on KF2 (both are software-foldable into the vertex color, or wait for KF3's multitexture). Interpolation is in 8-bit-per-channel fixed point with 4 fractional guard bits carried through the walk to avoid Mach banding on long gradients; the guard bits are dropped at color write. Flat shading is `TRI` with `CTRL.flat` set, which replicates the provoking (third) vertex's color across the triangle and skips the color-plane setup — a small setup saving worth taking on genuinely flat geometry.

---

## 9. Z-buffer, alpha blend, and fog

### 9.1 Z test

The Z16 test (`Z_MODE`) supports the eight standard comparisons (`NEVER, LESS, EQUAL, LEQUAL, GREATER, NOTEQUAL, GEQUAL, ALWAYS`) plus independent `ZWRITE`. In `WBUF` mode the interpolated `1/w` is used as the depth key instead of the projected `z`, which (as noted in §3) spends precision far more sensibly across depth. The Z read/compare/write is a read-modify-write against VRAM and is the single largest consumer of local bandwidth in a heavy scene; disabling `ZWRITE` on a known-back-to-front transparent pass (§9.2) recovers a meaningful slice of fill.

### 9.2 Alpha blend

`BLEND` selects a source factor and a destination factor from `{ZERO, ONE, SRC_ALPHA, ONE_MINUS_SRC_ALPHA, DST_ALPHA, ONE_MINUS_DST_ALPHA, SRC_COLOR, DST_COLOR}` and enables the blend. The canonical transparency setup is `SRC_ALPHA / ONE_MINUS_SRC_ALPHA`; additive glows use `ONE / ONE`; modulate/shadow uses `DST_COLOR / ZERO`. The alpha operand is the combine-stage alpha (§7), an internal 8-bit value — *not* the 1-bit framebuffer alpha of an RGBA5551 surface. Because there is no framebuffer alpha storage worth blending against on an RGB565 draw buffer, `DST_ALPHA` factors are only meaningful when drawing to an RGBA5551 surface and reading its single key bit; most titles ignore them. Transparent geometry must be drawn back-to-front by the engine — KF2 has no order-independent transparency and no per-fragment alpha sort.

### 9.3 Table fog

Fog (`FOG_MODE`) blends the fragment color toward a fixed `FOG_COLOR` (RGB565) by a density read from a **64-entry LUT** indexed by depth. The LUT is programmed through `FOG_TABLE` (write 64 words; entry = 8-bit density). Because the index is depth, you can shape *any* fog falloff — linear, exponential, exp² banded, or a hand-tuned "fake volumetric" curve — by loading the table, which is more flexible than KF3's later parameterized fog for the narrow purpose of art-directed distance haze. Fog is applied **after** texture/combine and **before** the alpha blend, so fogged transparent geometry fogs correctly against the already-fogged background. A common Corona idiom sets `FOG_COLOR` to the horizon/sky color each frame so distant geometry dissolves into the skybox; the SDK calls this the "dissolve horizon" trick.

---

## 10. The KF1-derived 2D fallback

KF2 retains the full KF1 sprite/tile/blit front end in silicon. It is used in two ways.

**As a native 2D path.** A Corona title can select the 2D front end at any time (`KF2_CTRL.frontend = 2D`) to draw sprites, tiled backgrounds, and affine blits — the KF1 register set (sprite table, tile map base, palette, line-buffer controls) reappears at its original Astra MMIO offsets. This is how Corona titles draw HUDs, 2D menus, and pure-2D games without paying triangle-setup cost. The KF1 semantics are unchanged from *Kingfisher-1 (KF1) Graphics Programming Guide* — 128 sprites/line, 4 KB line buffer, palette from 15-bit RGB — so that guide is the reference; only the MMIO decode base and the wider VRAM change.

**As the back-compat renderer.** When Daybreak's PALcode detects a Gen4 Talon cart in the retained cart slot, it swaps in the Sunrise-in-a-box compat image and forces `KF2_CTRL.frontend = 2D`, mapping the KF1 blitter to exactly the addresses a 1991 Astra title issues against. The title runs believing it is talking to a Kingfisher-1. The triangle pipe is dormant in this mode. The Kingfisher boot easter egg (Down + Select + both secondary buttons) still fires because the compat layer preserves the trigger — service technicians use the *Gen4* kingfisher appearing on Corona as the canonical "compat PALcode is live" confirmation, a diagnostic carried forward and expanded in the Gen6 and Gen7 back-compat deep-dives. The two-generations-forward chain (KF3 and KF4 each keeping KF2's path) means the same 2D fallback is what eventually renders an Astra title on a Zenith.

---

## 11. Performance notes and budgeting

Realistic fill is well below the 150 Mpixel/s ceiling once the pixel pipe does real work. Rough per-fragment costs at 75 MHz, two pipes:

- Untextured Gouraud, Z-test, no blend: **~150 Mpix/s** (ceiling).
- Bilinear textured, Z-test, no blend: **~110 Mpix/s** (texture VRAM reads dominate).
- Bilinear + Z read/write + alpha blend + fog: **~70–85 Mpix/s** (three VRAM touches per fragment: texel neighborhood, Z RMW, color RMW).

The binding resource in the heavy case is the ~500 MB/s VRAM channel, not the raster core. Overdraw is therefore the enemy: a rough front-to-back opaque draw order lets early-Z reject occluded fragments before their texture and color VRAM traffic, and is worth more than any micro-optimization of the geometry side. On the geometry side, the small-triangle wall (§6) means meshes finer than ~8 px/triangle are CPU-setup-bound; the ~1.2 M tri/s figure assumes ~20–30 px triangles with GX2 keeping the FIFO full via the nest-2 double buffer.

A workable per-frame budget at 30 Hz, 320×240:

- Vertex transform (GX2): 512-vertex batches, ~20–40 k vertices/frame within the geometry-assist overlap.
- Fill: ~2.3 Mpix/frame available in the heavy case (70 Mpix/s ÷ 30) → ~30 full-screen overdraw layers of 320×240, or fewer at higher blend cost.
- VRAM: keep the resident texture working set under ~3 MB so the color+Z+display surfaces fit; stream the rest from Halo-MO into staging RAM and `LOAD_TEX` as needed (the audio subsystem's ARAM is separate — see the *Sanderling & Sanderling-2 Audio DSP Manual* — so texture DMA does not contend with sample DMA on the local buses, only on HBI/2).

Known silicon quirks — the FIFO/MMIO ordering hazard (V520-07), a bilinear wrap-seam artifact at exactly `REPEAT` boundaries on non-power-of-two-tiled paletted textures (V520-11), and a Z16 `WBUF` precision cliff very near the far plane (V520-14) — are enumerated with workarounds in the *Astra & Corona Consolidated Errata Sheet*. Read it before shipping; on this line, the errata sheet is the product.

---

*Next in the graphics line: hardware transform and lighting (the "Talon-TL" unit), multitexture, and cube maps arrive with Meridian's KF3 — see* Kingfisher-3 (KF3) Graphics Programming Guide. *For the CPU-side geometry-assist and GX2 details referenced throughout §5, see the* HMS-5164 "Sparrow" Programmer's Reference Manual. *For VRAM aperture windows and the full MMIO register table, see the* Corona Memory Map & MMIO Register Reference.
