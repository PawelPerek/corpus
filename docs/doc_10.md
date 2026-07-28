# Kingfisher-1 (KF1) Graphics Programming Guide

**Halcyon Microsystems, Inc. — HES Graphics Engineering**
**Part HMS-V210 · Astra (Vega) · Fourth Generation · HSF "Sunrise" host**
**Manifest #10 · Revision G4 · Classification: Internal**

---

## 1. Device summary and clocking

KF1 is the Astra display processor: a sprite-and-tile 2D blitter with affine texture-mapped quads, sharing the 16-bit **HBI/1** bus with the "Larke" (HMS-1064) CPU at 33 MHz. It has **no dedicated VRAM**. Every tile, tilemap, sprite pattern, and the output framebuffer live in the 2 MB of main DRAM, reached over the same 66 MB/s bus the CPU uses. This is the unified-memory (UMA) model that the whole Astra platform is built on; see the *Halcyon Astra Hardware Architecture Overview* for the arbitration story between Larke, KF1, and the Sanderling DSP.

The KF1 render core runs at the HBI/1 clock, **33.000 MHz**, and retires one composited pixel per clock into the line buffer, which is where the headline **~33 Mpixel/s** fill figure comes from — it is one pixel per bus tick, not a marketing round-up. That rate is a ceiling: it is only reached when the tile fetcher is not stalled behind Larke on the bus. Real scenes land between 18 and 30 Mpixel/s depending on how much of the 66 MB/s HBI/1 budget the CPU is holding. The bus is the single scarce resource on this machine, and the entire programming discipline below is about not wasting it.

The video dot clock is generated separately from a fractional divider off the 33 MHz core: **6.14 MHz** for the 256-wide modes and **7.16 MHz** for the 320-wide modes. Because the render core (33 MHz) outruns the dot clock by roughly 5×, KF1 renders each scanline into the line buffer *ahead of the beam* and scans it out at dot-clock rate. The renderer therefore has a per-line compute budget measured in core clocks, not in visible pixels — see §11.

Two on-chip line buffers of **2 KB each** (the **4 KB line buffer** total) ping-pong: the compositor fills buffer B[n+1] while the video serializer drains B[n]. Each buffer holds one scanline of up to **512 intermediate pixels** at 4 bytes/pixel (12-bit CLUT index + 2-bit priority + 3-bit coverage/blend + valid), which is why the maximum active width is 512 and the practical modes cap at 320.

---

## 2. Programming model and MMIO layout

KF1 presents three memory-mapped regions inside the Astra MMIO window at `0x1E00_0000`. Full field tables are in the *Astra Memory Map & MMIO Register Reference*; the working subset:

| Base | Size | Region |
|------|------|--------|
| `0x1E00_0000` | 4 KB | KF1 control / video / blitter / affine / FIFO registers |
| `0x1E00_1000` | 2 KB | Sprite Attribute Table (SAT), 256 entries × 8 B |
| `0x1E00_2000` | 8 KB | Color look-up table (CLUT), 4096 entries × 16 b |

All KF1 registers are 32-bit and **must** be accessed with aligned 32-bit loads/stores; the HBI/1 byte-enable encoding does not carry sub-word writes into the register file (a byte store to a KF1 register writes the whole word with undefined upper bytes — this is documented as erratum KF1-04 in the *Astra & Corona Consolidated Errata Sheet*). The SAT and CLUT are true dual-ported SRAM and may be written any time, including mid-frame, but a CLUT write to the entry currently being serialized produces one glitched pixel; update the CLUT in vblank or in the raster gap.

Register map (offset from `0x1E00_0000`):

```
0x000  KF_ID        RO  0xF2100001  ('V210', rev 1)
0x004  KF_CTRL      RW  enable, layer masks, reset
0x008  KF_STATUS    RO  vblank, hblank, fifo level, busy
0x00C  KF_IRQ_EN    RW  irq mask
0x010  KF_IRQ_ACK   WC  write-1-to-clear pending
0x014  KF_DISPCTL   RW  video mode, bpp, interlace
0x018  KF_FB_BASE   RW  framebuffer base in main RAM (16-B aligned)
0x01C  KF_FB_STRIDE RW  framebuffer row pitch in bytes
0x020  KF_BGCOLOR   RW  backdrop CLUT index (12-bit)
0x024  KF_SCANLINE  RO  current raster line
0x028  KF_RASTER_CMP RW raster-compare line for KF_IRQ_RASTER
0x02C  KF_TILEBASE  RW  base of tile/char pattern block in RAM
0x030  KF_BG0_MAP   RW  BG0 tilemap base in RAM
0x034  KF_BG0_SCROLL RW BG0 scroll: SCX[9:0], SCY[9:0]
0x038  KF_BG1_MAP   RW  BG1 tilemap base in RAM
0x03C  KF_BG1_SCROLL RW BG1 scroll
0x040  KF_FIFO_PUSH WO  push one 32-bit DL word into the command FIFO
0x044  KF_FIFO_STAT RO  free entries (of 64), overflow sticky
0x048  KF_DL_ADDR   RW  display-list source pointer in RAM
0x04C  KF_DL_LEN    RW  display-list length in words
0x050  KF_DL_GO     WO  write 1 → start DL-DMA fetch
0x060  KF_BLT_SRC   RW  blit source address in RAM
0x064  KF_BLT_DST   RW  blit dest address in RAM
0x068  KF_BLT_WH    RW  W[11:0], H[11:0]
0x06C  KF_BLT_CTL   RW  bpp, transparent-index, rop, go
0x080  KF_AFF_A     RW  affine coeff a  (s8.8)
0x084  KF_AFF_B     RW  affine coeff b  (s8.8)
0x088  KF_AFF_C     RW  affine coeff c  (s8.8)
0x08C  KF_AFF_D     RW  affine coeff d  (s8.8)
0x090  KF_AFF_X0    RW  source u origin (s12.8)
0x094  KF_AFF_Y0    RW  source v origin (s12.8)
```

There are **32 affine coefficient banks** behind the six `KF_AFF_*` apertures; the bank selected for a write is `KF_CTRL[12:8]`. This lets a display list preload 32 distinct rotation/scale matrices and reference them by index from quad commands without re-touching MMIO per quad.

---

## 3. Video output and timing

`KF_DISPCTL` selects one of four canonical timings. All are NTSC-family (Astra's PAL SKU multiplies the vertical totals; see the SDK):

| Mode | Active | Total lines | Dot clock | Notes |
|------|--------|-------------|-----------|-------|
| 0 | 256 × 224 | 262 | 6.14 MHz | default; 224 visible lines |
| 1 | 320 × 224 | 262 | 7.16 MHz | wide; tightest render budget |
| 2 | 256 × 240 | 262 | 6.14 MHz | overscan |
| 3 | 320 × 480i | 525 | 7.16 MHz | interlaced; menus/HUD only |

Line 0 of active display begins after 22 lines of vertical front porch + sync + back porch. `KF_SCANLINE` counts total lines 0..261 (0..524 interlaced); values ≥ active height are in vblank. `KF_STATUS.vblank` is the definitive flag.

Two interrupts drive the frame loop, both routed to Larke IPL 4 through the Astra interrupt controller:

- **KF_IRQ_VBLANK** — asserted at the first vblank line. This is where you flip `KF_FB_BASE`, upload CLUT deltas, and kick the next frame's DL-DMA.
- **KF_IRQ_RASTER** — asserted when `KF_SCANLINE == KF_RASTER_CMP`. Mid-frame raster tricks (split scroll for a status bar, a palette swap at the horizon line for the affine-quad "ground plane") are done by re-arming `KF_RASTER_CMP` from inside the handler. Larke's 2 KB **nest RAM** scratchpad (`0x1F00_0000` alias) is the correct home for the raster ISR and its register-write table: the handler must finish inside one hblank (see the *HMS-1064 "Larke" Programmer's Reference Manual* for nest-RAM timing), and code fetched from nest RAM does not contend for HBI/1 against KF1's tile fetcher.

Because KF1 draws into main RAM, "flipping" is just reprogramming `KF_FB_BASE` to the other of two framebuffers you allocated. There is no blit-to-scanout step; the video serializer reads the framebuffer directly for the composited-output path, or reads the freshly-rendered line buffers for the live-render path (`KF_CTRL.live`, §8).

---

## 4. Palette and CLUT

KF1 is an indexed-color device end to end. Pixels are never RGB in the pipeline; they are 12-bit CLUT indices until the video serializer resolves them. The CLUT holds **4096 entries**, each a **15-bit RGB** value packed in a 16-bit word:

```
bit  15  14        10 9         5 4         0
    [ - | R R R R R | G G G G G | B B B B B ]
     rsv   red[4:0]    grn[4:0]    blu[4:0]
```

Bit 15 is reserved and reads back as written but is ignored by the serializer. 15-bit RGB gives the 32768-color master space; 4096 of those can be live at once. The CLUT is addressed as flat 12-bit space but is conventionally *used* as **16 banks × 256 entries**: sprites and tiles carry an 8-bit pixel value plus a 4-bit **bank** field in their attributes, and the hardware forms the final index as `(bank << 8) | pixel`. 4-bpp sprites carry a 4-bit pixel and use the bank as a 256-aligned sub-palette base with the low nibble selecting one of 16 within it.

Index 0 of each bank is the **transparent** index for that bank by default (`KF_CTRL.trans0 = 1`); a fully opaque bank clears `trans0` and uses `KF_BGCOLOR` semantics instead. The backdrop shown where nothing draws is `KF_BGCOLOR[11:0]`, a full 12-bit index, so the backdrop can be any of the 4096.

Fade and flash effects are CLUT operations, not per-pixel work: multiply all live entries toward black across N frames in the vblank handler. Larke's **GX packed 16-bit MAC ops** are the intended tool here — one GX MAC instruction scales the 5:5:5 lanes of two CLUT words per issue. The *Astra Developer SDK & Programming Guide* ships the reference `clut_fade()` built on GX; do not write a scalar loop, it will not finish inside vblank for a full 4096-entry table.

---

## 5. Tiles and backgrounds

KF1 renders two independent scrolling tile layers, **BG0** and **BG1**, beneath the sprite layer. A layer is a tilemap in main RAM (`KF_BGx_MAP`) indexing into a shared pattern block (`KF_TILEBASE`). Tiles are **8×8 pixels**, stored 4-bpp (32 B/tile) or 8-bpp (64 B/tile) per the layer's `KF_DISPCTL` bpp bit.

Tilemap entries are 32-bit:

```
bit 31          18 17 16 15        12 11               0
   [   reserved   |VF|HF| pal-bank |   tile index[11:0] ]
```

`tile index` selects one of 4096 patterns from `KF_TILEBASE`; `pal-bank` is the 4-bit CLUT bank; `HF`/`VF` are horizontal/vertical flip. A tilemap is **64×64 tiles** (512×512 px), wrapping, and `KF_BGx_SCROLL` provides 10-bit pixel-granular scroll on each axis. Fine per-line scroll (parallax, wave distortion) is done by rewriting `KF_BGx_SCROLL` from the raster ISR.

The tile fetcher reads pattern rows on demand as the compositor walks each scanline. This is the dominant consumer of HBI/1 bandwidth during active display, and it is why an 8-bpp full-screen BG0 plus an 8-bpp full-screen BG1 will not both hit peak fill: two 8-bpp layers is 2 bytes/pixel of fetch, and at 320 px × 224 lines × 60 Hz that is ~8.6 MB/s per layer of pattern traffic alone before sprites. The house rule for Astra titles is **one 8-bpp layer or two 4-bpp layers**, never two 8-bpp layers full-frame. The KF2 successor removes this constraint with dedicated VRAM; on KF1 it is a hard bus fact.

---

## 6. Sprites

The Sprite Attribute Table at `0x1E00_1000` holds **256 sprites**, 8 bytes each. Per scanline the compositor can emit up to **128 sprites** — the "128 sprites/line" headline. The 129th and beyond on any line are dropped and set `KF_STATUS.spr_over`; the drop order is table order, so sprites you must never lose go early in the SAT.

SAT entry (two 32-bit words):

```
word0:
 bit 31      22 21 20 19 18 17 16 15         0
    [ reserved |SZ | BPP|VF|HF| PR |    Y[15:0]  wraps to 9 used ]
word1:
 bit 31    28 27       16 15                 0
    [ pal-bank | char[11:0] |      X[15:0]  10 used, signed ]
```

- `Y`, `X` are top-left screen position; X is 10-bit signed so sprites clip cleanly off the left edge.
- `SZ` (2 bits) selects **8×8, 16×16, 32×32, or 64×64**; the sprite is that many 8×8 tiles fetched contiguously from `KF_TILEBASE + char*32/64`.
- `BPP` selects 4- or 8-bpp; `pal-bank` supplies the CLUT bank as in §4.
- `PR` (2 bits) is priority 0..3, resolved against BG layers and other sprites in the compositor (§8).
- `HF`/`VF` flip.
- Setting `word0` to all-ones parks a sprite off-screen at native cost; there is no separate "disable" bit, an off-screen Y is the idiom.

The **per-line 128 limit** is a fetch-slots limit, not a table limit: a 64×64 8-bpp sprite consumes the same one slot per line it covers as an 8×8 sprite, but it costs 64 bytes/line of pattern fetch versus 8. Large 8-bpp sprites are how a title accidentally blows its bus budget while staying under the sprite count. Account by bytes, not by count.

Larke builds the SAT each frame — typically in nest RAM, then a single 2 KB DMA into `0x1E00_1000` during vblank, because 256 individual MMIO stores would themselves burn a meaningful slice of vblank on HBI/1. The *Astra Developer SDK & Programming Guide* calls this the "perch upload" and provides the DMA descriptor.

---

## 7. Affine texture-mapped quads

The feature that makes KF1 more than a tile engine — and the direct ancestor of KF2's perspective triangle — is the **affine quad**. A quad is a screen-space rectangle whose texels are addressed through a 2×3 affine matrix, giving free rotation, scale, and shear of a source texture block in main RAM. This is the mechanism behind Astra's rotating-plane "ground" effects, spinning bonus stages, and scaled boss sprites that exceed the 64×64 hardware sprite ceiling.

Per source pixel the hardware evaluates:

```
u = a·(sx) + b·(sy) + KF_AFF_X0
v = c·(sx) + d·(sy) + KF_AFF_Y0
```

where `(sx, sy)` is the screen coordinate relative to the quad origin, `a..d` are the selected affine bank's `s8.8` coefficients, and `(X0, Y0)` are `s12.8` texture origins. The fetched texel is an index resolved through the CLUT bank named in the quad command. There is **no perspective divide** — mapping is strictly affine, which is why a KF1 "3D floor" shears rather than converging to a true vanishing point. Perspective correction arrives with KF2; see the *Kingfisher-2 (KF2) Graphics Programming Guide*.

Coefficients for a rotation by θ with scale s are `a = d = s·cos θ`, `b = -s·sin θ`, `c = s·sin θ`, all in 8.8 fixed point. Larke's **GX 4-lane packed multiply** computes the four coefficients from a sin/cos table entry in a handful of issues; the SDK's `aff_rot()` is the canonical builder. Load them into one of the 32 affine banks (via `KF_CTRL[12:8]` bank select + the `KF_AFF_*` apertures) and reference the bank from the `QUAD` DL opcode (§9) so the same matrix serves many quads.

Affine quads read source texels at up to 1 texel/clock but incur an extra HBI/1 fetch per output pixel (they cannot use the tile-row burst the BG fetcher uses, because the walk is non-linear in source space). Budget an affine quad at roughly **half** the peak fill of a straight blit, and keep affine source textures in a contiguous, ideally page-aligned region of RAM so the DRAM fast-page-mode column bursts are not defeated by the scattered access pattern.

---

## 8. The line buffer and compositor

KF1 composites per scanline into the ping-pong 4 KB line buffer, then either (a) writes the finished line back to the framebuffer in main RAM (`KF_CTRL.live = 0`, the default deferred path), or (b) serializes it straight to video (`KF_CTRL.live = 1`, the live path that skips the framebuffer write entirely and saves the writeback bandwidth). Live mode is the bus-efficient choice for scenes that do not need a persistent framebuffer for effects; deferred mode is required when Larke or the blitter reads back the framebuffer (e.g. motion-blur accumulate).

Compositing order per pixel, front to back: **sprites (by PR) → BG0 → BG1 → backdrop**. Within a priority tie, sprites win in SAT order and layers win BG0-over-BG1. A source contributes only if its pixel is non-transparent (§4). The 3-bit coverage/blend field in the intermediate pixel supports two cheap blend modes selected per source in its attributes:

- **Mode 0** — opaque replace.
- **Mode 1** — 50/50 average with the pixel already in the buffer, computed in 15-bit RGB *after* CLUT resolution for that source. This is the only true color blend KF1 has; it is used for shadows, water, and the classic "transparent" HUD. There is no per-alpha; it is fixed 50/50.

Because blend resolves in RGB, a Mode-1 source forces an extra CLUT read for the underlying pixel; a full-screen Mode-1 layer roughly doubles CLUT port pressure and is one of the few things that can stall the compositor below dot-clock rate. Confine Mode-1 to sprites and small regions.

---

## 9. Command submission over HBI/1

KF1 accepts geometry and blit work as a **display list** — a stream of 32-bit command words — via two paths that share one 64-entry command FIFO:

1. **Push path.** Larke writes words to `KF_FIFO_PUSH` (`0x040`), checking `KF_FIFO_STAT` free-count to avoid overflow (overflow is sticky and drops words). Cheap for a few commands; wasteful for a frame's worth because every push is an MMIO store on the shared bus.

2. **DL-DMA path.** Larke builds the whole display list in main RAM (or nest RAM for small, hot lists), writes the pointer to `KF_DL_ADDR`, the word count to `KF_DL_LEN`, and kicks `KF_DL_GO`. KF1 then burst-fetches the list itself over HBI/1 without per-word CPU involvement. This is the intended production path; it frees Larke to build next frame's list while KF1 consumes this one. Completion raises `KF_IRQ_DLDONE`.

Command word encoding — the opcode is the top 8 bits:

```
0x00  NOP
0x10  SET_CLUTBANK   bank[3:0]                       default bank for following prims
0x20  BLIT           char[11:0], SZ[1:0], BPP        src pattern → current pen
0x21  PEN            X[9:0], Y[9:0]                   set destination pen position
0x30  QUAD           affbank[4:0], W[11:0], H[11:0]  affine quad, matrix = affbank
0x31  QUAD_UV        X0[15:0] / Y0[15:0]             (immediate) source origin for next QUAD
0x40  SPRITE_SYNC                                    barrier: finish sprites before continuing
0x50  RASTER_WAIT    line[8:0]                        stall DL until KF_SCANLINE == line
0xF0  END                                            terminate DL, raise KF_IRQ_DLDONE
```

`RASTER_WAIT` inside a DL is the clean way to do a mid-frame effect without a CPU raster interrupt: the list itself blocks until the beam reaches a line, then continues (e.g. change `SET_CLUTBANK` at the horizon). It costs no Larke cycles at all, which on a bus-bound machine is the whole point.

A minimal frame DL — clear via backdrop, draw one rotated quad "floor," end:

```
0x10_0002          ; SET_CLUTBANK 2
0x31_....          ; QUAD_UV  X0,Y0  (two immediate words follow)
   0x00800040      ;   X0 = 128.0, Y0 = 0.25  (s12.8)
0x30_0_140_0E0     ; QUAD affbank=0, W=320, H=224
0x50_00070         ; RASTER_WAIT line 112   (horizon split)
0x10_0005          ; SET_CLUTBANK 5         (darker floor palette below horizon)
0xF0_0000          ; END
```

---

## 10. The direct blitter

For UI, fonts, and dirty-rectangle updates that do not want the compositor, KF1 exposes a direct rectangular blitter through `KF_BLT_SRC/DST/WH/CTL`. It copies a `W×H` block of indices from one main-RAM address to another with a **transparent-index skip** and a small ROP set (`COPY`, `AND`, `OR`, `XOR` in `KF_BLT_CTL[5:4]`). It runs at the same 1 index/clock but on the *raw* bus, so a blit and the compositor contend; run large blits in vblank. Setting `KF_BLT_CTL.go` starts it; `KF_STATUS.blt_busy` clears on completion and raises `KF_IRQ_BLTDONE`.

The blitter is index-domain only — it never touches the CLUT — so it cannot blend; it is the fast path precisely because it does not. Text rendering on Astra is blitter glyph copies with transparent index 0, keyed off the *Sunrise* system font in boot ROM; see the *HSF "Sunrise" Boot ROM & System Software Specification* for the font block address.

---

## 11. Per-line budget and fill accounting

The render core has, per active scanline, `33.0e6 / (262 × 60) ≈ 2100` core clocks in Mode 0/2 and the same in Mode 1 (the line rate is set by vertical total, not width). One clock ≈ one composited pixel *or* one pattern-byte fetch — whichever the pipe is doing that cycle. A 320-wide line that is one 8-bpp BG plus 40 average sprites of 16×16 costs roughly:

- BG fetch: 320 bytes
- sprite fetch: 40 × 16 = 640 bytes
- composite: 320 pixels
- ≈ 1280 clocks of a 2100-clock line → ~60% utilization, comfortable.

Push that BG to 8-bpp-both-layers (§5) and add Mode-1 blend on a full sprite (§8) and the same line exceeds 2100 clocks; the compositor then fails to stay ahead of the beam and you get tearing on the lower part of the frame. The discipline is: **count fetch bytes per line, keep the sum under ~1800**, leaving headroom for Larke's own bus traffic. This accounting is the single most useful habit an Astra graphics programmer forms, and it is the constraint KF2 was designed to lift — that machine's dedicated 4 MB RDRAM-class VRAM in a 32-bit window exists specifically so the pattern fetch no longer competes with the CPU on one 16-bit bus.

---

## 12. Back-compat note

KF1's sprite/tile/blit datapath does not retire at end of generation: it is carried in silicon into KF2 as the **2D fallback path** and is what the Corona back-compat layer ("Sunrise-in-a-box" PALcode, retained Talon-2 cart slot) drives when an Astra title runs on Corona. The register map documented here — the SAT layout, the CLUT 15-bit RGB packing, the affine bank model, the DL opcode table — is frozen for that reason; a KF2 running in KF1-fallback decodes exactly these encodings at exactly these MMIO offsets. Any KF1 program written to this guide runs unmodified on Corona hardware, including the **Kingfisher boot easter egg** the compat layer preserves as its "is the fallback path live?" diagnostic. Do not depend on undocumented register bits or reserved SAT fields; the errata sheet lists the ones that read differently on the two silicons.

For the full field tables, DMA descriptor formats, and the `aff_rot()` / `clut_fade()` / `perch upload` reference routines, use this guide alongside the *Astra Developer SDK & Programming Guide*, the *Astra Memory Map & MMIO Register Reference*, and the *HMS-1064 "Larke" Programmer's Reference Manual*.
