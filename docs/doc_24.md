# Astra Developer SDK & Programming Guide

**Halcyon Entertainment Systems — Developer Relations**
**Platform:** Astra (codename Vega), 4th generation · HMS-1064A-66 "Larke" · KF1 (HMS-V210) · Sanderling (HMS-A08)
**SDK:** Sunrise DK, tracks HSF "Sunrise" firmware revisions · this guide covers DK 1.0 through DK 1.4
**Audience:** licensed Talon title developers

This is the working programmer's guide to the Astra. It assumes you have read the **Halcyon Astra Hardware Architecture Overview** and have the **HMS-1064 "Larke" Programmer's Reference Manual** and the **Astra Memory Map & MMIO Register Reference** open on the desk beside you. Everything here is patterns and idioms; the reference manuals are the law. Where this guide and a reference manual disagree, the reference manual wins and you should file an errata note against this one.

The Astra is the first machine in the line, so the patterns you set here are the patterns every later Halcyon dev guide extends. HABI-1 register conventions, the display-list discipline, the nest-RAM inner-loop trick, and the Talon mastering flow all carry forward binary-compatibly into Corona and beyond. Write your engine as if someone will run it on hardware that does not exist yet, because on this line they will.

---

## 1. The toolchain

The Sunrise DK is a cross-toolchain. You build on a host — a VAXstation under Ultrix, or an MS-DOS 386 box for the field kit — and you produce Larke code. Nothing in the chain runs natively on the Astra; there is no on-target compiler and there never will be. 2 MB of DRAM does not host a C compiler.

The core tools, all prefixed `ax` (Alpha cross):

- **`axcc`** — the C compiler. ANSI-ish C, no floating-point-by-default (see §3 on why you avoid the FP pipe in hot code). Emits Larke assembly.
- **`axas`** — the assembler. Understands the full Alpha AXP integer/FP mnemonic set plus the **GX** MAC opcode group (`.arch gx` directive required; see the **Alpha AXP Console Subset & GX SIMD Extension Reference**).
- **`axld`** — the linker. Produces a flat load image against a **linker script** that pins your sections into the Astra address map.
- **`talonmk`** — the cart image mastering tool (see §8).
- **`dlc`** — the display-list compiler, which turns a textual KF1 command script into a packed blitter list (§5).
- **`sndconv`** — the Sanderling sample converter (§7).

A minimal build:

```
axcc -O2 -mno-fp -c engine.c    -o engine.o
axcc -O2 -mno-fp -c actor.c     -o actor.o
axas -arch gx       inner.s      -o inner.o
axld -T astra.ld  engine.o actor.o inner.o -o game.axf
talonmk -size 2M -sram 8K game.axf -o GAME.TAL
```

The linker script `astra.ld` is where the memory map from the **Astra Memory Map & MMIO Register Reference** becomes real. The default script that ships with the DK looks like this in outline:

```
MEMORY {
  cart  : ORIGIN = 0x08000000, LENGTH = 4M      /* Talon XIP window   */
  ram   : ORIGIN = 0x00000000, LENGTH = 2M      /* main DRAM          */
  nest  : ORIGIN = 0x1F000000, LENGTH = 2K      /* nest-RAM alias     */
}
SECTIONS {
  .text   : { *(.text)   } > cart               /* execute in place   */
  .rodata : { *(.rodata) } > cart
  .data   : { *(.data)   } > ram  AT> cart       /* copied at boot     */
  .bss    : { *(.bss)    } > ram
  .nest   : { *(.nest)   } > nest                /* hand-placed loops  */
}
```

Two things to internalize immediately. First, `.text` lives in the cart and **executes in place** — the Talon window at `0x0800_0000` is zero-latency, no-seek mask ROM at 8 MB/s, so there is no "load your code into RAM" step and no reason for one. You burn 2 MB of DRAM only on things that must be writable. Second, `.data` is stored in the cart and copied into RAM by the C runtime startup (`__start`, provided by the DK), because the cart is read-only. `.bss` is zeroed by the same startup. This is classic embedded XIP layout and it is why a 4 MB cart with 2 MB of code still leaves you your whole 2 MB of DRAM for state.

---

## 2. HABI-1 calling conventions

HABI-1 is the Astra/Corona ABI. It is register-window-free standard Alpha — no windowed register file, no SPARC-style rotation — and it is frozen. Every convention in this section is honored, byte-for-byte, by HABI-2 on Meridian and Zenith through their back-compat trap windows, so a Larke object you assemble today is still a legal callee target on 2006 silicon. Do not get clever with the register roles; the whole line depends on them staying still. The definitive treatment is the **HABI-1 → HABI-2 ABI Reference & Migration Guide**; what follows is the working subset.

**Register roles.** The 32 integer registers:

| reg | role | saved by |
|-----|------|----------|
| `r0` | integer/pointer return value (`v0`) | caller |
| `r1`–`r8` | temporaries (`t0`–`t7`) | caller |
| `r9`–`r15` | saved (`s0`–`s6`) | callee |
| `r16`–`r21` | argument 0–5 (`a0`–`a5`) | caller |
| `r22`–`r25` | temporaries (`t8`–`t11`) | caller |
| `r26` | return address (`ra`) | caller |
| `r27` | procedure value (`pv`) | caller |
| `r28` | assembler temp (`at`) — do not use across insns | — |
| `r29` | global pointer (`gp`) | callee-ish |
| `r30` | stack pointer (`sp`) | callee |
| `r31` | always zero | — |

Floating args go in `f16`–`f21`, FP return in `f0`. Arguments seven and beyond spill to the stack, `a6` at `0(sp)`, growing up. The stack is 16-byte aligned at every call boundary — the KF1 DMA descriptor engine (§5) assumes 16-byte alignment for anything you hand it off the stack, so keeping the ABI alignment saves you a copy.

A leaf function that never spills and never calls out needs no stack frame at all:

```asm
    .arch gx
    .globl  clampu8            /* int clampu8(int x) */
    .ent    clampu8
clampu8:
    bis     r31, 255, t0       /* t0 = 255           */
    cmovgt  a0,  t0,  a0  ... /* pseudo; see PRM     */
    cmovlt  a0,  r31, a0
    bis     r31, a0,  v0
    ret     r31, (ra)
    .end    clampu8
```

**Syscall gate.** HABI-1 syscalls trap into Sunrise PALcode via `callsys`, with the gate number in `v0` and arguments in `a0`–`a5`, return in `v0` and error flag in `a3` (nonzero = error). The gate numbers are frozen canon — these exact numbers are re-vectored by Osprey's back-compat trap window when a Gen4 title runs on a Meridian:

| gate | name | purpose |
|------|------|---------|
| `0x00` | `sys_yield` | hand a frame slice back to Sunrise (VBLANK sync) |
| `0x01` | `sys_dma_kick` | submit a KF1 display list, return on retrace |
| `0x04` | `sys_snd_voice` | program a Sanderling voice |
| `0x08` | `sys_pad_read` | latch HPort/1 controller state |
| `0x0C` | `sys_sram_txn` | begin a battery-SRAM save transaction |
| `0x10` | `sys_nest_lock` | pin nest-RAM to the calling context |

You will almost never call `callsys` directly; the DK's `libsun` wraps every gate. But you must know the numbers exist and are stable, because the whole back-compat story of the line is built on them not moving.

---

## 3. Larke code that runs fast

Larke is an EV4-class core: **dual-issue, in-order**, 7-stage integer pipe, 10-stage FP pipe, 66 MHz, 8 KB direct-mapped write-through D-cache, **no L2**. Every performance rule follows from those four facts.

**In-order dual-issue means you schedule by hand, or `axcc` does.** The core issues at most two instructions per cycle and only if they are a legal pair (one can go to each pipe cluster) and the second does not depend on the first. There is no reorder buffer to hide a stall — a load-use hazard costs you the full load latency in bubbles. `axcc -O2` schedules acceptably; for the hot 5% of your code, hand-schedule in `axas` and pair a load with independent ALU work in the shadow of its latency. The **HMS-1064 "Larke" PRM** gives the exact bypass and issue-pairing rules; memorize the load-use latency (3 cycles to the integer cluster) because it dominates.

**No L2 and a direct-mapped write-through D-cache means DRAM misses are brutal and conflict misses are worse.** A miss goes straight to fast-page-mode DRAM over the 16-bit HBI/1 at 66 MB/s — hundreds of cycles. Direct-mapped means two hot structures whose addresses collide in the 8 KB index thrash each other to death even if the cache is "mostly empty." The idiom: **keep your inner-loop working set inside 8 KB, and if two arrays are walked together, offset their base addresses so they do not alias in the cache index.** `talonmk` will warn if two `.data` symbols you flag `@hot` land on the same 8 KB index line.

**Avoid the FP pipe in hot loops.** The 10-stage FP pipe is deeper than the integer pipe and Larke deletes EV4's second FP unit, so FP throughput is half of stock. For gameplay math — positions, velocities, the affine matrices you feed KF1 — use **16.16 fixed point on the integer datapath and the GX MAC** (§4), not `float`. This is why `axcc` defaults to `-mno-fp`: shipping a `float` in an inner loop is a bug, not a style choice. FP is fine for offline tools and for cold setup code.

---

## 4. GX: the MAC unit

GX is the Astra's packed-integer extension — the seed of the whole line's SIMD lineage (GX → GX2 on Corona → GX3 on Meridian → GX4 on Zenith; opcodes are additive, so this code runs unchanged on all of them). On Larke, GX is a small group on the **integer** datapath: **packed 16-bit multiply-accumulate** and **saturating add**. It is not a vector register file — it operates on integer register pairs. Full opcode maps are in the **Alpha AXP Console Subset & GX SIMD Extension Reference**.

The two you will live in:

- **`gxmac16 rc, ra, rb`** — treats `ra` and `rb` as four packed signed 16-bit lanes each, multiplies lane-wise, and accumulates the four products into a 64-bit sum in `rc`. Two cycles, fully pipelined. This is your dot-product engine.
- **`gxadds16 rc, ra, rb`** — four-lane 16-bit **saturating** add, clamps each lane to `[-32768, 32767]`. One cycle. This is how you accumulate color and coordinate without wraparound artifacts.

The canonical use is transforming a vertex by a 2×2 affine sub-matrix for KF1's textured quads. Pack the matrix row as four 16-bit fixed-point coefficients, pack the vertex, one `gxmac16`, shift the 16.16 result down:

```asm
    /* dst = (m00*x + m01*y) >> 16, in 16.16 fixed point   */
    gxmac16 t0, a0, a1        /* a0 = [m00,m01,0,0], a1=[x,y,0,0] */
    sra     t0, 16, v0
```

Feeding a stream of vertices through `gxmac16` and pushing the results straight into a KF1 quad list is the Astra's poor-man's geometry pipeline. It is exactly the pattern that Corona promotes to a hardware **geometry-assist mode** with GX2 — write it cleanly now and the port is mechanical. The **Corona Developer SDK & Programming Guide** picks up this thread explicitly.

---

## 5. KF1 display-list idioms

KF1 (part HMS-V210) is a **sprite-and-tile 2D blitter with affine texture-mapped quads**, ~33 Mpixel/s fill, a 4 KB on-chip line buffer, 128 sprites per scanline, and a 4096-color palette selected from 15-bit RGB. It has **no dedicated VRAM** — it is a UMA part that reads source pixels and writes the frame straight into the 2 MB main DRAM over HBI/1. The GPU programming details are in the **Kingfisher-1 (KF1) Graphics Programming Guide**; here we cover how you *drive* it from engine code.

**You do not poke KF1 registers per-primitive.** The MMIO register block lives at `0x1E00_0000` and the natural instinct — write a blit's source, dest, and size to MMIO, then start it, then poll — is exactly wrong on a 66 MB/s bus. Every MMIO write is an uncached HBI/1 transaction that stalls Larke. Instead you build a **display list**: a packed array of blitter descriptors in DRAM, then hand its base pointer to KF1 once via `sys_dma_kick` and let the descriptor engine walk it autonomously while the CPU does the next frame's logic.

A KF1 descriptor is 16 bytes (hence the ABI alignment rule):

```
struct kf1_cmd {           /* 16 bytes, 16-byte aligned          */
    u16 op;                /* 0=sprite 1=tilerow 2=quad 3=palset  */
    u16 flags;             /* KEY (colorkey), BLND, HFLIP, VFLIP   */
    u32 src;               /* source base in DRAM                  */
    u16 dx, dy;            /* dest x,y in line-buffer space        */
    u16 w, h;              /* extent; for op=2, u/v deltas instead */
};
```

You do not hand-pack these. You write a textual list and run `dlc`:

```
; title-screen.dl
palset  pal_title
sprite  logo      x=96  y=40  key
tilerow bg_tiles  y=0   count=40
quad    banner    x0=8 y0=180  x1=312 y1=220  affine=wobble
kick
```

```
dlc title-screen.dl -o title_screen.dlb
```

`dlc` resolves the symbol names against your linked image, packs the 16-byte descriptors, and emits a blob you `sys_dma_kick`. The **double-buffer idiom** is mandatory: build list B in DRAM while KF1 walks list A, sync on the retrace return from `sys_dma_kick`, swap. Because KF1 has only a 4 KB line buffer, it composes **one scanline band at a time** and your descriptors are implicitly sorted top-to-bottom; a sprite whose `dy` is above a tilerow you already passed will not draw. `dlc` warns on out-of-order `dy`. Order your list the way the beam scans.

**Colorkey and the palette.** The 4096-on-screen colors come from a palette RAM loaded with `palset`. Sprite transparency is colorkey (index 0 by convention), not alpha — KF1 has no blend hardware except the `BLND` flag's fixed 50% mode. If you want a fade, animate the palette, do not blend pixels. This is the discipline KF2 finally relaxes with a real Z-buffer and alpha blend on Corona; on Astra, palette tricks are the whole toolbox and they are powerful — a rotating 16-entry sub-palette gives you plasma and water for free.

---

## 6. Nest-RAM tricks

Nest RAM is 2 KB of **on-die scratchpad** mapped at a fixed physical window, aliased at `0x1F00_0000`. It is not cache — it is directly addressed SRAM that never misses, never conflicts, and is not subject to the write-through D-cache's DRAM traffic. It exists for exactly one thing: **the tightest inner loops, where you cannot afford a single DRAM miss.** This is the first appearance of a thread that runs the whole length of the line — nest grows to 16 KB "nest-2" with GPU DMA on Corona, then to the 32 KB software-managed "aerie" cache on Meridian and 64 KB per core on Zenith. Techniques you develop here carry forward.

Three idioms earn their keep:

**1. Pin the display-list scratch.** Building the next frame's KF1 list touches the descriptor array repeatedly (sort, patch, re-emit). Put the *working* copy in `.nest` so the build loop never touches DRAM, then DMA the finished list out to a DRAM staging buffer for `sys_dma_kick`. Call `sys_nest_lock` (gate `0x10`) to pin the nest window to your context so a Sunrise callback cannot stomp it.

```c
static kf1_cmd list[64] __attribute__((section(".nest")));  /* 1 KB */
```

**2. Fixed-point transform accumulators.** The GX MAC loop in §4 wants its matrix coefficients and its running accumulators hot. Sixteen 16.16 accumulators plus a 4×4 coefficient block is 128 bytes — trivially resident in nest, and it keeps `gxmac16`'s operands off the bus entirely.

**3. The audio ring cursor.** The Sanderling voice-update loop (§7) reads and rewrites a small per-voice state block every frame. Eight voices × a 24-byte state block is 192 bytes; keep it in nest and the audio tick never competes with the render for D-cache lines.

The one rule: nest is **2 KB, hand-managed, not virtual.** There is no eviction, no fault, no "spill to backing store." If you place more than 2 KB in `.nest`, `axld` errors. Budget it like the scarce resource it is; the `.nest` section report from `axld -Map` is your accounting.

---

## 7. Sanderling audio

Sanderling (HMS-A08) is an **8-voice PCM/ADPCM wavetable** DSP: 8-bit samples up to 32 kHz, hardware ADSR envelopes, a 2 KB sample cache, stereo out, **no FM**. It is a fixed-function part — you program voices, you do not run microcode on it (that arrives with Plover on Meridian). The full register model is in the **Sanderling & Sanderling-2 Audio DSP Manual**, which also documents how Sanderling voice tables survive forward into Corona's Sanderling-2 as a compat mode.

**Sample prep.** Convert your source audio offline with `sndconv`. The Astra wants 8-bit; use ADPCM for anything longer than a one-shot to fit the cart budget:

```
sndconv -rate 22050 -adpcm  boom.wav   -o boom.snd
sndconv -rate 32000 -pcm    hat.wav    -o hat.snd     ; short one-shot, PCM
```

`sndconv` emits a `.snd` blob you place in `.rodata` (it lives in the cart and Sanderling DMAs it in through the 2 KB sample cache). The 2 KB cache is small — a single long ADPCM stream will stream in windows, so keep looped instrument bodies short and let ADSR + pitch do the musical work.

**Programming a voice** via `sys_snd_voice` (gate `0x04`):

```c
snd_voice v = {
    .sample = &boom_snd,       /* cart pointer, XIP source          */
    .rate   = 22050,
    .vol_l  = 200, .vol_r = 200,
    .adsr   = { .a=2, .d=40, .s=180, .r=60 },  /* ADSR in ticks/level */
    .loop   = SND_ONESHOT,
};
sys_snd_voice(3, &v);          /* voice 3                            */
```

**The frame idiom.** Drive audio off the same VBLANK you sync rendering on. In your `sys_yield` frame slice, run an 8-voice update pass — decrement envelope timers, retrigger looped voices, apply pitch bends — over the per-voice state block you pinned in nest RAM (§6). Eight voices is the hard ceiling; a music driver typically reserves six for the score and leaves two for SFX, ducking a score voice when both SFX slots are busy. There is no hardware reverb on Astra — fake it with a delayed second voice at reduced volume if you can spare the slot. (Corona's Sanderling-2 gives you 24 voices and real hardware reverb; Astra teaches you to be frugal.)

---

## 8. Talon cart mastering

The deliverable is a **Talon cart image**: mask ROM, 1–4 MB, memory-mapped at `0x0800_0000`, 8 MB/s execute-in-place, with optional battery-backed SRAM for saves. Mastering is `talonmk`, and the workflow is the last thing between your linked `.axf` and a submission to HES cart QA.

**The image layout.** `talonmk` takes your linked image and produces a `.TAL` that a mask-ROM vendor can burn. The cart header it prepends is the first thing Sunrise reads on cart-detect:

```
talonmk -size 2M -sram 8K \
        -title "STARFALL" -code HES-A-STF -region UNIV \
        -icon starfall.icn \
        game.axf -o STARFALL.TAL
```

`talonmk` fills a 64-byte cart header at cart offset 0: magic (`'TALN'`), size class, SRAM size, title, four-part product code, region, entry vector, and a **checksum** Sunrise verifies before it jumps to your entry. Get the checksum wrong and Sunrise refuses to boot the cart — which is the intended behavior and also, usefully, your first sign that the burn is bad.

**Size classes.** Carts come in 1, 2, and 4 MB mask sizes. The 4 MB class only became economical in 1994; a 1991 launch title was expected to fit 1–2 MB, which is why the early first-party engines are so disciplined about XIP and about not duplicating anything in DRAM that can execute from cart. `talonmk -size` rounds up to the next class and reports slack; unused space is a cost you are paying the mask vendor for, so pack rodata and samples tight.

**Save SRAM.** `-sram` reserves battery-backed static RAM on the cart (2 KB, 8 KB, or 32 KB). You reach it through the `sys_sram_txn` gate (`0x0C`), which wraps writes in a transaction so a power-loss mid-save cannot corrupt the whole save block — Sunrise journals the write and either commits it whole or rolls it back on next boot. **Always** save through the gate; never `st` directly to the SRAM window, because a raw store that straddles a brownout is exactly the field-failure mode that fills RMA reports. (Contact-corrosion on the cart edge is the *other* one — see the **Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion**, whose Gen4 cart findings trace back to boards that skipped the gate's wear-leveling.)

**The Kingfisher check.** Before you submit, cold-boot your mastered cart and hold **Down + Select + both secondary buttons**. You should get the kingfisher splash and the seven founders' initials scrolling. This egg is canon on every Halcyon console and — because HES QA uses it as a "is the boot path healthy" smoke test — a cart that boots but whose egg is wrong indicates you clobbered a Sunrise-owned region (usually the nest window without `sys_nest_lock`, or a stray write into the MMIO block at `0x1E00_0000`). It is the cheapest whole-system sanity check you have. The same combo, preserved by every later console's compat layer, will draw *this* Astra kingfisher when your cart runs on a Corona or a Meridian years from now — which is the concrete proof that HABI-1, the Talon slot, and the Sunrise-in-a-box compat PALcode all did their jobs.

---

## 9. Submission checklist

Before a build goes to HES cart QA:

1. **Link clean against `astra.ld`.** No section overflows; `.nest` under 2 KB; `.text`/`.rodata` in the cart window, `.data`/`.bss` in DRAM. Check the `axld -Map` report.
2. **No `float` in a hot loop.** Grep the disassembly for FP ops in your per-frame path. Fixed point + GX only.
3. **All MMIO through display lists and gates.** No per-primitive KF1 register pokes; no raw stores into `0x1E00_0000` or the SRAM window.
4. **Double-buffered display lists**, synced on the `sys_dma_kick` retrace return, descriptors ordered top-to-bottom.
5. **Eight-voice audio budget** respected; envelope/retrigger pass runs in the VBLANK slice off nest-resident state.
6. **`talonmk` header correct** — product code, region, size class, checksum. Boot the burn and confirm the checksum passes.
7. **Kingfisher egg draws correctly** on a cold boot of the mastered cart.

Follow these and your title is not only correct on the Astra — it is portable up the whole line, because every convention in this guide is one the later machines were built to keep. The next book in this sequence, the **Corona Developer SDK & Programming Guide**, assumes you already think this way and shows you what GX2, MO streaming, and hardware geometry-assist add on top. Everything here is still true there.
