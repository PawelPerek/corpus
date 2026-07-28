# Astra Memory Map & MMIO Register Reference

**Manifest #14** · Memory-map / register reference · Generation 4 (Astra / Vega)
**Applies to:** Halcyon Astra, HMS-1064A-66 "Larke" @ 66 MHz, KF1 (HMS-V210), Sanderling (HMS-A08), HSF "Sunrise" v1.x
**Authority note:** Base offsets in §1 are architectural constants. They are frozen for the life of the line — Corona, Meridian, and Zenith preserve every window in this table at its original base so trapped Gen4 accesses decode correctly. Do not relocate a window without an ISA-committee waiver. Companion reads: *Halcyon Astra Hardware Architecture Overview* (system block/boot flow), *HBI Bus Family Protocol Reference (HBI/1–HBI/4)* (transaction phases, byte-enable encoding), *Corona Memory Map & MMIO Register Reference* (the widened Gen5 successor to this map).

---

## §1 — Physical Address Space

Larke drives a 32-bit physical address (PA[31:0]) onto HBI/1. Only the windows below are decoded; all other PA regions raise `MCHK` (machine-check) through the Sunrise PALcode fault vector. HBI/1 is 16-bit data @ 33 MHz → 66 MB/s peak; all MMIO is little-endian, naturally aligned. Unaligned MMIO access is UNPREDICTABLE and traps.

| Base | Limit | Size | Region | Attr | Notes |
|------|-------|------|--------|------|-------|
| `0x0000_0000` | `0x001F_FFFF` | 2 MB | Main DRAM (UMA) | R/W, cache-WT | Fast-page-mode; CPU + KF1 + Sanderling share. See *Design-Review Transcript: The Astra RAM-Size Debate*. |
| `0x0020_0000` | `0x07FF_FFFF` | — | Reserved / unpopulated | — | `MCHK` on access. Corona grows DRAM into low end of this hole. |
| `0x0800_0000` | `0x083F_FFFF` | 4 MB | Talon cart window (XIP) | R/O + save | Mask-ROM; execute-in-place, 8 MB/s, zero seek. Carts 1–4 MB; unpopulated high words read `0xFF`. Optional battery-SRAM save aperture, see §6. |
| `0x0840_0000` | `0x1DFF_FFFF` | — | Reserved | — | `MCHK`. |
| `0x1E00_0000` | `0x1EFF_FFFF` | 16 MB | MMIO block | R/W, uncached | GPU/audio/pad/system registers. Sparse; see §3–§7. |
| `0x1F00_0000` | `0x1F00_07FF` | 2 KB | Nest-RAM alias | R/W, uncached | On-die scratchpad, coherent-bypass. Physically inside Larke; aliased here for DMA. See §2. |
| `0x1F00_0800` | `0x1FBF_FFFF` | — | Reserved | — | `MCHK`. Nest alias does **not** repeat. |
| `0x1FC0_0000` | `0x1FC1_FFFF` | 128 KB | Boot ROM (Sunrise) | R/O | Reset vector at `0x1FC0_0000`. Kingfisher egg + PALcode image. See *HSF "Sunrise" Boot ROM & System Software Specification*. |
| `0x1FC2_0000` | `0x1FFF_FFFF` | — | Reserved | — | `MCHK`. |

**Reset behavior.** PA `PAL_BASE` is forced to `0x1FC0_0000` on cold reset; Larke fetches its first PALcode instruction there with I-cache disabled and the D-cache in write-through-invalidate. Sunrise sizes DRAM, clears `0x0000_0000–0x001F_FFFF`, then jumps to the cart entry stub at `0x0800_0000+0x0200` (Talon header §6). The legacy `0x0000_0000–0x1FFF_FFFF` decode band defined here is exactly the band Meridian's back-compat trap window and Zenith's three-image compat stack re-vector; keep it verbatim.

---

## §2 — Nest-RAM (On-Die Scratchpad)

2 KB, single-cycle from Larke's load/store unit, mapped at `0x1F00_0000` for off-core (GPU/DMA) visibility. Not cached, not snooped — software owns coherency. Intended for display-list assembly and GX MAC accumulator spill. The nest is the Gen4 root of the "nest→aerie" scratchpad thread carried forward (16 KB nest-2 on Corona, 32/64 KB aerie on Meridian/Zenith); code idioms written against this window survive the port.

| Offset (from `0x1F00_0000`) | Size | Field | Access |
|---|---|---|---|
| `0x000`–`0x7FF` | 2 KB | Scratch data (byte-addressable) | R/W both ports |

Contention rule: if Larke and KF1 address the nest in the same HBI/1 cycle, CPU wins; KF1 stalls one cycle. There is **no** hardware arbitration counter — profile with the `T0` timer (§7).

---

## §3 — MMIO Block Layout

The 16 MB MMIO window at `0x1E00_0000` is partitioned into 1 MB sub-blocks. Only the five below are populated on Astra; the rest `MCHK`.

| Sub-block base | Peripheral | Section |
|---|---|---|
| `0x1E00_0000` | System control / HBI/1 bridge / IRQ | §4 |
| `0x1E10_0000` | KF1 graphics (HMS-V210) | §5 |
| `0x1E20_0000` | Sanderling audio (HMS-A08) | §6 |
| `0x1E30_0000` | HPort/1 controller & serial | §7 |
| `0x1E40_0000` | System timers / watchdog | §7 |

Register width is 16 bits unless noted `[32]` (two consecutive 16-bit HBI beats, low half first). Writes to `RSVD` bits are ignored; reads return 0.

---

## §4 — System Control (`0x1E00_0000`)

| Offset | Reg | W | Access | Function |
|---|---|---|---|---|
| `0x000` | `SYS_ID` | 16 | R | `0x1064`. Board/CPU family tag; Corona reads `0x5164`. |
| `0x002` | `SYS_REV` | 16 | R | `[7:0]` stepping, `[15:8]` board rev. Astra-launch = `0x0101`; Astra Slim (1993) = `0x0203`. |
| `0x004` | `SYS_CTL` | 16 | R/W | `[0]` DRAM refresh-en, `[1]` cart-slot power, `[2]` KF1 reset-n, `[3]` Sanderling reset-n, `[4]` HPort reset-n, `[15]` soft-reset (write-1 reboots to `PAL_BASE`). |
| `0x006` | `DRAM_CFG` | 16 | R/W | `[1:0]` bank count, `[4:2]` RAS/CAS timing class, `[7]` fast-page-en. Set by Sunrise; do not touch post-boot. |
| `0x010` | `IRQ_STAT` | 16 | R | Pending IRQ bitmap: `[0]` VBLANK, `[1]` HBLANK, `[2]` KF1-done, `[3]` Sanderling-DMA, `[4]` HPort-rx, `[5]` T0, `[6]` T1, `[7]` cart-remove, `[15]` MCHK-latch. |
| `0x012` | `IRQ_MASK` | 16 | R/W | 1 = enabled. Reset value `0x0000` (all masked). |
| `0x014` | `IRQ_ACK` | 16 | W | Write-1-to-clear per bit. Level IRQs (`HPort-rx`) re-assert if source still active. |
| `0x020` | `HBI_ARB` | 16 | R/W | `[1:0]` CPU/GPU/DSP priority class, `[2]` round-robin-en, `[8]` bus-error-latch (R/W1C). Semantics frozen across HBI/1–/4; see *HBI Bus Family Protocol Reference*. |
| `0x022` | `HBI_BERR` | 32 | R | PA of last decode/parity fault; valid while `HBI_ARB[8]`. |

**Interrupt model.** Larke uses the Alpha standard PALcode interrupt entry; `IRQ_STAT` is read inside the Sunrise `INT` vector, which dispatches by priority (MCHK > VBLANK > device). IPL mapping is PALcode-private and identical across gens per the frozen privilege model.

---

## §5 — KF1 Graphics (`0x1E10_0000`, HMS-V210)

Sprite/tile blitter with affine texture-mapped quads. ~33 Mpixel/s fill, 4 KB on-chip line buffer, 128 sprites/line, 4096-color palette drawn from 15-bit RGB source. No dedicated VRAM — framebuffer and all source art live in main DRAM (UMA). Programming detail (quad setup, palette LUT loading, line-buffer contention) is in *Kingfisher-1 (KF1) Graphics Programming Guide*; this table is the register contract only.

### 5.1 Control & status

| Offset | Reg | W | Access | Function |
|---|---|---|---|---|
| `0x000` | `KF_CTL` | 16 | R/W | `[0]` enable, `[1]` blit-go (write-1, self-clears), `[2]` field/interlace, `[3]` sprite-en, `[4]` tile-en, `[5]` affine-en, `[8]` line-IRQ-en, `[15]` FIFO-reset. |
| `0x002` | `KF_STAT` | 16 | R | `[0]` busy, `[1]` FIFO-full, `[2]` FIFO-empty, `[3]` sprite-overflow (>128/line), `[7:4]` current-pipe, `[15:8]` raster-line-lo. |
| `0x004` | `KF_DISP` | 16 | R/W | `[1:0]` mode (0=256×224, 1=320×240, 2=320×224-overscan), `[2]` PAL/NTSC, `[4:3]` bpp (0=4bpp/16c, 1=8bpp/256c, 2=15bpp-direct), `[8]` blank. |
| `0x006` | `KF_FBADR` | 32 | R/W | Framebuffer base in DRAM (16-byte aligned). Double-buffer by rewriting at VBLANK. |
| `0x00A` | `KF_STRIDE` | 16 | R/W | Scanline stride in bytes. |
| `0x00C` | `KF_RASTER` | 32 | R | `[8:0]` line, `[24:16]` dot. Free-running; latch for raster effects. |

### 5.2 Palette & blit engine

| Offset | Reg | W | Access | Function |
|---|---|---|---|---|
| `0x040` | `KF_PAL_IDX` | 16 | R/W | Palette write pointer `[11:0]` (4096 entries), auto-increments on `KF_PAL_DAT` write. |
| `0x042` | `KF_PAL_DAT` | 16 | R/W | 15-bit RGB `[14:0]` = `R[4:0]G[4:0]B[4:0]`; `[15]` per-entry transparent flag. |
| `0x050` | `KF_SRC` | 32 | R/W | Blit source base (DRAM or cart `0x0800_0000`). |
| `0x054` | `KF_DST` | 32 | R/W | Blit dest base. |
| `0x058` | `KF_WH` | 32 | R/W | `[15:0]` width, `[31:16]` height, in texels. |
| `0x05C` | `KF_MODE` | 16 | R/W | `[1:0]` op (copy/alpha-key/add-sat/xor), `[2]` flip-H, `[3]` flip-V, `[4]` palette-remap-en. |
| `0x060` | `KF_AFF` | 32×6 | R/W | Affine matrix a/b/c/d + tx/ty, 8.8 fixed. Six words `0x060–0x077`. Feeds the affine-quad rasterizer. |
| `0x080` | `KF_SPR_BASE` | 32 | R/W | Sprite attribute table base in DRAM (128 entries × 8 bytes: X, Y, tile#, attr). |

**Sprite overflow.** Beyond 128 sprites on a scanline, KF1 drops the lowest-priority sprites and sets `KF_STAT[3]`; the KF1 sprite/blit datapath is retained in silicon by KF2/KF3/KF4 as the two-generations-back fallback path, so this overflow rule is what a Gen7 machine reproduces when it renders an Astra title.

---

## §6 — Sanderling Audio (`0x1E20_0000`, HMS-A08)

8-voice PCM/ADPCM wavetable, 8-bit samples ≤ 32 kHz, hardware ADSR per voice, 2 KB sample cache, stereo out. No FM. Streams sample data from DRAM (or cart XIP) on demand. The voice engine and ADPCM format are documented for both generations in *Sanderling & Sanderling-2 Audio DSP Manual*; the Corona HMS-A16 runs this exact voice-table layout in a compatibility mode, so keep field encodings stable.

### 6.1 Global

| Offset | Reg | W | Access | Function |
|---|---|---|---|---|
| `0x000` | `SND_CTL` | 16 | R/W | `[0]` DSP-en, `[1]` cache-flush, `[3:2]` sample-rate (0=16k,1=22.05k,2=32k), `[7]` DMA-IRQ-en. |
| `0x002` | `SND_KEYON` | 16 | W | `[7:0]` write-1 gates voice N attack. |
| `0x004` | `SND_KEYOFF` | 16 | W | `[7:0]` write-1 triggers voice N release. |
| `0x006` | `SND_VMASK` | 16 | R | `[7:0]` voice-active bitmap. |
| `0x008` | `SND_MVOL` | 16 | R/W | `[7:0]` L, `[15:8]` R master volume. |
| `0x00C` | `SND_CACHE` | 16 | R/W | `[10:0]` 2 KB cache fill pointer; `[15]` prefetch-en. |

### 6.2 Per-voice (N = 0..7, stride `0x20`, base `0x100 + N*0x20`)

| Offset | Reg | W | Function |
|---|---|---|---|
| `+0x00` | `VN_SADR` | 32 | Sample start in DRAM/cart. |
| `+0x04` | `VN_LADR` | 32 | Loop-point address. |
| `+0x08` | `VN_END` | 32 | Sample end. |
| `+0x0C` | `VN_PITCH` | 16 | 4.12 fixed phase increment (playback rate). |
| `+0x0E` | `VN_FMT` | 16 | `[0]` ADPCM(1)/PCM(0), `[1]` loop-en, `[2]` 8-bit(0 reserved). |
| `+0x10` | `VN_ADSR1` | 16 | `[7:0]` attack rate, `[15:8]` decay rate. |
| `+0x12` | `VN_ADSR2` | 16 | `[7:0]` sustain level, `[15:8]` release rate. |
| `+0x14` | `VN_VOL` | 16 | `[7:0]` L, `[15:8]` R voice pan/volume. |
| `+0x16` | `VN_ENV` | 16 | R — current envelope level `[15:0]`. |

**Talon save aperture (cross-reference).** When a cart carries battery SRAM, its save region is mapped read/write at `0x0800_0000 + hdr.save_off` (header field at cart `+0x0180`); Sanderling has no role here, but note the save aperture shares the cart window's `SYS_CTL[1]` power gate — cutting cart power for hot-swap also drops the save SRAM. Cart-remove detection (`IRQ_STAT[7]`) must fire before power-down. Corona's retained Talon-2 slot honors this same header and power rule for Gen4 back-compat.

---

## §7 — HPort/1, Pads, and Timers

### 7.1 HPort/1 controller port (`0x1E30_0000`)

Synchronous serial, 2 controller ports, HC-1 "Merlin pad" (D-pad, 4 face + 2 secondary buttons, Select/Start). Framing is preserved forward — HPort/2/3/4 still speak this frame so a Merlin pad enumerates on later hardware.

| Offset | Reg | W | Access | Function |
|---|---|---|---|---|
| `0x000` | `HP_CTL` | 16 | R/W | `[0]` enable, `[1]` port0-poll, `[2]` port1-poll, `[3]` auto-poll-per-VBLANK, `[8]` rx-IRQ-en. |
| `0x002` | `HP_STAT` | 16 | R | `[0]` p0-present, `[1]` p1-present, `[2]` rx-ready, `[3]` frame-err. |
| `0x010` | `HP_P0_BTN` | 16 | R | Port-0 button state (see bit map below). |
| `0x012` | `HP_P0_ID` | 16 | R | Pad type; `0x0001` = HC-1 Merlin. |
| `0x018` | `HP_P1_BTN` | 16 | R | Port-1 button state. |
| `0x01A` | `HP_P1_ID` | 16 | R | Port-1 pad type. |

**Button bitmap (`HP_Px_BTN`, active-low latched, `0` = pressed):**

| Bit | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fn | Up | Down | Left | Right | Start | Select | Sec-L | Sec-R | A | B | C | D |

**Kingfisher egg (canonical diagnostic).** Holding **Down + Select + Sec-L + Sec-R** at cold boot — i.e. `HP_P0_BTN` reading `0` in bits `[14]`,`[10]`,`[9]`,`[8]` simultaneously while Sunrise samples the port in its POST loop — draws the kingfisher and scrolls the seven founders' initials. The combo is preserved by every later back-compat layer; service technicians use it as the "is Gen4 compat PALcode live?" check on Meridian and Zenith. The sample point is the same POST loop entry documented in the Sunrise spec and reused, unmodified, in Daybreak's Sunrise-in-a-box image.

### 7.2 Timers & watchdog (`0x1E40_0000`)

| Offset | Reg | W | Access | Function |
|---|---|---|---|---|
| `0x000` | `T0_CTL` | 16 | R/W | `[0]` en, `[1]` auto-reload, `[2]` IRQ-en, `[5:3]` prescale (÷1..÷256). |
| `0x002` | `T0_CNT` | 32 | R/W | Down-counter @ 66 MHz / prescale. |
| `0x008` | `T1_CTL` | 16 | R/W | As T0. |
| `0x00A` | `T1_CNT` | 32 | R/W | — |
| `0x020` | `WDT_CTL` | 16 | R/W | `[0]` en, `[15:1]` reload key `0x5A5A` required each service window or `SYS_CTL[15]` soft-reset fires. |

T0 is the recommended profiling counter for nest-RAM contention (§2) and blit timing (§5); it is the finest free-running clock exposed to HABI-1 code and its 66 MHz tick is the Gen4 timing baseline that *Astra Developer SDK & Programming Guide* uses for all display-list budget math.

---

## §8 — Programming Notes & Forward-Compat

1. **Windows are law.** The five base offsets in §1 (`0x0000_0000` / `0x0800_0000` / `0x1E00_0000` / `0x1F00_0000` / `0x1FC0_0000`) are the frozen decode map. Corona widens sizes but not bases (see *Corona Memory Map & MMIO Register Reference*); Meridian adds high memory above `0x8000_0000` while preserving this low band verbatim; Zenith decodes it through the legacy HBI/3 bridge behind the router. Any Gen4 binary's MMIO pokes therefore land — under HLE on Gen6/7 — at the exact register semantics above.

2. **UMA discipline.** With no VRAM, KF1 framebuffer bandwidth is subtracted from the 66 MB/s HBI/1 budget. At 320×240×8bpp, one refresh at 60 Hz consumes ~4.4 MB/s read; keep `HBI_ARB` priority tuned so CPU display-list writes (nest → DRAM) are not starved. This is the specific contention Corona's dedicated 4 MB VRAM later removes.

3. **No L2.** Larke is direct-mapped write-through with no L2; treat MMIO reads as strictly uncached (they are, by decode) and do not rely on cache for DRAM-resident sprite tables — KF1 reads them coherently only because write-through pushes every store to DRAM before `blit-go`.

4. **PALcode is boot-locked.** The Sunrise PALcode image at `0x1FC0_0000` is console-specific and cannot be overridden from cart; the reset vector, interrupt dispatch, and the Kingfisher POST loop are fixed silicon-plus-ROM behavior. Field firmware update did not exist until Meridian's Noonlight.

5. **GX MAC and the nest.** The GX packed-16-bit MAC ops accumulate fastest against nest-RAM; the affine-quad matrix at `KF_AFF` (§5.2) is the intended consumer of GX-computed transforms staged in the nest. This CPU→scratchpad→GPU staging pattern is the Gen4 seed of the geometry-assist path that Corona formalizes with GX2.

---

*End Manifest #14. Cross-references: Manifests #1 (Astra Architecture Overview), #10 (KF1 Graphics Programming Guide), #15 (Corona Memory Map), #18 (Sanderling Audio DSP Manual), #20 (Sunrise Boot ROM Spec), #24 (Astra Developer SDK), #29 (HBI Bus Family Protocol Reference), #43 (Astra RAM-Size Debate Transcript). Offsets in §1 are ISA-committee-frozen; changes require a waiver.*
