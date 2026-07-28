# Halcyon Astra Hardware Architecture Overview

**Console:** Halcyon Astra · **Codename:** Vega · **Generation:** 4th · **Launch:** 1991
**Document class:** Architecture overview (foundation reference)
**Applies to:** Astra launch board and the 1993 Astra Slim revision
**Silicon set:** HMS-1064A-66 "Larke" CPU · HMS-V210 "Kingfisher-1" GPU · HMS-A08 "Sanderling" audio DSP

---

## 1. Purpose and Position

The Astra is the first machine of the Halcyon console line and, by intent, the architectural template every later generation inherits from. Its job was never to be the fastest box on the shelf in 1991; it was to prove that a real 64-bit Alpha AXP core could be cost-reduced into a living-room product and wrapped in a bus, an ABI, and a firmware model that would survive four hardware generations. Everything documented here — the HBI/1 interconnect, the HABI-1 calling convention, the HPort/1 peripheral bus, the Talon cartridge media path, the unified-memory (UMA) draw model, and the Sunrise boot flow — is load-bearing forward. When the Corona team widened the bus to HBI/2, when the Meridian team bolted a back-compat trap window onto Osprey's PALcode, and when Zenith carried three compat images at once, they were preserving decisions made on this board. Read this document as the datum against which the three later *Hardware Architecture Overview* manifests are diffs.

The whole-system philosophy is deliberately spare. There is exactly one pool of DRAM, one bus, one clock domain crossing of consequence, and one place the CPU and GPU meet. The Astra has no L2 cache, no dedicated VRAM, no FM synthesis, and no seek latency anywhere in its media path. Each of those omissions was a BOM argument won or lost in 1990 (the RAM-size fight is transcribed in full in the *Astra RAM-Size Debate* design-review record), and each shaped the numbers below.

## 2. System Block Overview

The Astra is a four-chip system plus glue: the Larke CPU, the KF1 graphics blitter, the Sanderling audio DSP, and the Sunrise boot ROM, all hung off a single 16-bit system interconnect — **HBI/1** — running at 33 MHz. There is one main memory array, **2 MB of fast-page-mode DRAM**, and every bus master reaches it over HBI/1. There is no north/south bridge split; HBI/1 is the entire fabric. A single HPort/1 serial controller fans out to the two Merlin-pad ports and the cart save-SRAM path.

Bus mastership on HBI/1 is arbitrated in strict priority: display refresh (KF1 scanout) is highest and non-preemptible during active line time, Sanderling DMA is next, the CPU is default master, and Talon cart fetch is lowest because it is latency-free and can absorb stalls. The arbiter grants on a per-transaction basis — HBI/1 is *not* split-transaction (that arrives with HBI/3 on Meridian); an address phase and its data phase are atomic on the bus, and a master holds the bus for the whole burst. This is the simplest possible coherence story: there is no cache to be coherent with off-CPU, because there is no L2 and the L1 is write-through.

```
        +-----------------+        HBI/1 (16-bit @ 33 MHz, 66 MB/s)
        |  HMS-1064 Larke |========+=========+==========+==========+
        |  CPU @ 66 MHz   |        |         |          |          |
        |  8K I + 8K D    |     +--+--+   +--+---+   +--+----+  +--+-----+
        |  2K nest RAM    |     | 2MB |   | KF1  |   |Sander-|  | Sunrise|
        +-----------------+     | DRAM|   |V210  |   |ling   |  | ROM    |
                                +-----+   |GPU   |   |A08 DSP|  |128 KB  |
                                (UMA)     +--+---+   +---+---+  +--------+
                                             |           |
                                          video out    stereo DAC
        +----------+   HPort/1 serial          Talon cart @ 0x0800_0000
        | 2x Merlin |=====================      (mask ROM, 8 MB/s, XIP)
        |  HC-1 pads|
        +----------+
```

The clock tree is equally spare. Larke runs at **66 MHz** from a doubled 33 MHz reference; HBI/1, KF1, and Sanderling all live in the 33 MHz domain, so the only asynchronous boundary of note is the 2× crossing at the CPU's bus interface unit. That 2:1 relationship (CPU core at exactly twice the bus) is the ancestor of every later Halcyon core-to-bus ratio, though the ratios diverge sharply once Sparrow arrives at 200 MHz over a 66 MHz HBI/2.

## 3. Larke CPU (HMS-1064A-66)

Larke is a cut-down 21064/EV4-class Alpha: a **dual-issue, in-order** 64-bit RISC with EV4's exact issue rules and bypass network, a **7-stage integer** and **10-stage floating-point** pipeline, fabricated in **0.75 µm CMOS** at **1.55 M transistors** on roughly **187 mm²**. To hit the console BOM, HMS deleted EV4's second FP pipe — Larke issues at most one FP op per cycle — and fitted **no L2 cache** at all. The L1 is stock-EV4 in shape: **8 KB instruction + 8 KB data, direct-mapped, write-through**. Write-through with no L2 means every store goes to DRAM over HBI/1; this is deliberate, because it makes the CPU's view of memory identical to the GPU's view with no snoop hardware. The full pipeline, issue table, and stall model live in the *HMS-1064 "Larke" Programmer's Reference Manual*; only the system-visible behavior is summarized here.

Three console deviations distinguish Larke from a workstation EV4 and each becomes a forward thread:

- **The GX instruction group.** Larke adds packed 16-bit integer multiply-accumulate and saturating-add operations on the integer datapath — the "GX" ops. There is no separate vector unit; GX borrows the integer ALU and register file. It exists to let display-list code transform and pack sprite coordinates without leaving the integer pipe. GX is the seed of the line's SIMD lineage: it grows into GX2 (64-bit) on Sparrow, GX3 (128-bit FP) on Osprey, and GX4 (FMA + matrix) on Goshawk, and the opcode maps are strictly additive — GX code mastered for the Astra runs unmodified on all three later cores. The cross-gen opcode table is the subject of the *Alpha AXP Console Subset & GX SIMD Extension Reference*.

- **Nest RAM.** A **2 KB on-die scratchpad** mapped at a fixed physical window (`0x1F00_0000`, aliased) gives display-list inner loops a zero-wait working set that never touches HBI/1. Because the window address is architectural, engine code that lives in the nest carries its technique forward: the scratchpad grows to 16 KB "nest-2" on Corona and becomes the software-managed "aerie" cache on Meridian and Zenith, always at the same architectural role.

- **Boot-locked PALcode.** Alpha's privileged architecture library is, on Larke, a console-specific image locked at boot. This is what lets Sunrise present a fixed machine model to games and what later PALcode images emulate when they run Astra titles. The privilege model itself is pure Alpha and does not change across the line.

Larke exposes the Alpha 64-bit user ISA in full for integer and FP; a user-mode integer/FP binary built for the Astra in 1991 is a legal program on 2006 Goshawk silicon — only I/O, timing, and PALcode services differ. That guarantee is the top entry in the line's cross-generation lineage and the reason the *HABI-1 → HABI-2 ABI Reference & Migration Guide* treats HABI-1 as a frozen subset.

## 4. Memory and the UMA Data Path

The Astra has **one memory pool: 2 MB of fast-page-mode DRAM**, and no separate video memory. This is unified memory architecture in its purest form — the GPU draws directly into the same DRAM the CPU executes from. HBI/1 is **16 bits wide at 33 MHz**, giving a **66 MB/s** peak, and that single number is the budget the entire system spends: CPU code fetch and data, GPU scanout, GPU draw traffic, and Sanderling sample DMA all come out of 66 MB/s.

The physical address map is the canonical Halcyon layout that every later memory map preserves at its original base offsets so that trapped old-console accesses decode correctly on newer hardware:

| Window | Base | Contents |
|---|---|---|
| Main DRAM | `0x0000_0000` | 2 MB unified RAM (code, data, framebuffer, display lists) |
| Nest-RAM alias | `0x1F00_0000` | 2 KB on-die scratchpad window |
| MMIO | `0x1E00_0000` | KF1, Sanderling, and pad registers |
| Boot ROM | `0x1FC0_0000` | 128 KB Sunrise image |
| Talon cart | `0x0800_0000` | 1–4 MB mask-ROM, execute-in-place |

The full register-level breakdown of the MMIO window — every KF1 blit register, Sanderling voice register, and HPort/1 pad register — is the *Astra Memory Map & MMIO Register Reference*. What matters at the architecture level is that these base addresses are permanent. When Meridian opens high memory above `0x8000_0000` for its out-of-order core, it leaves `0x0000_0000`–`0x1FFF_FFFF` decoding exactly as it does here, so that a Gen4 title's MMIO pokes land where the back-compat trap window expects them.

The UMA draw flow is a producer/consumer loop across HBI/1. The CPU (often with GX packing help, out of the nest) builds a **display list** in DRAM: a sequence of blit, sprite, and quad commands. KF1 consumes the list as a bus master, reading command records and source tiles from DRAM and writing rendered pixels back to a framebuffer region of that same DRAM. The video path then reads the framebuffer for scanout — a third pass over the same 66 MB/s. Because there is no VRAM, framebuffer bandwidth and draw bandwidth and CPU bandwidth are the same bandwidth; the entire art of an Astra engine is budgeting HBI/1 across a frame. This tight coupling is exactly the constraint Corona relieves by giving KF2 its own 4 MB VRAM in a separate 32-bit window, and the pattern KF3, KF4, and the Zenith RBox coherency window later re-emulate to run Astra titles faithfully.

## 5. KF1 Graphics (Kingfisher-1 / HMS-V210)

KF1 is a **sprite-and-tile 2D blitter** with early **affine texture-mapped quads** — the first bird in the Kingfisher GPU line. It fills at **~33 Mpixel/s**, carries a **4 KB on-chip line buffer**, handles **128 sprites per scanline** in hardware, and drives a **4096-color palette selected from 15-bit RGB**. It has no Z-buffer, no perspective correction, and no lighting; the affine quad path applies a linear texture map suitable for pseudo-3D floors and scaling effects but not true perspective. KF1 shares HBI/1 with everything else and, as described above, owns no private memory — it is a pure UMA engine.

The programming model, palette organization, line-buffer management, and affine-quad setup are the subject of the *Kingfisher-1 (KF1) Graphics Programming Guide*; here the point is architectural continuity. KF1's sprite/blit hardware does not die with the Astra. Corona's KF2 retains a KF1-derived 2D fallback path, invoked by the back-compat layer when a Talon cart boots. Meridian's KF3 keeps that fallback *and* KF2's in silicon so it can render two generations back, and KF4 on Zenith preserves the whole fixed-function stack down to KF1 sprites. The kingfisher etched on this die is, quite literally, the same bird carried forward.

## 6. Sanderling Audio (HMS-A08)

Sanderling is an **8-voice PCM/ADPCM wavetable DSP**: **8-bit samples at up to 32 kHz**, hardware **ADSR** envelope per voice, a **2 KB sample cache**, and stereo output. There is **no FM synthesis** — the Astra's music is sample-driven or nothing. Sanderling pulls sample data from main DRAM over HBI/1 as a bus master beneath the display arbiter, refilling its 2 KB cache voice by voice; its DMA is the second-priority claimant on the 66 MB/s budget after scanout. The voice engine, ADPCM decode, and ADSR model are documented alongside their Corona successor in the *Sanderling & Sanderling-2 Audio DSP Manual*, which also covers how Sanderling voice tables are honored by Sanderling-2 for Gen4 audio compatibility. Corona's Sanderling-2 grows this to 24 voices at 16-bit/44.1 kHz with its own 512 KB ARAM; the Astra's 8-bit/8-voice engine is the floor of that lineage, and the programmable Plover DSPs on Meridian and Zenith still carry a Sanderling-2 compat microcode bank to reach back to it.

## 7. Talon Cartridge Media (HPort-adjacent, `0x0800_0000`)

The Astra ships on **Talon cartridges**: **mask-ROM, 1–4 MB**, memory-mapped at `0x0800_0000`, delivering **8 MB/s** with **zero seek latency** and **execute-in-place** semantics. Because the cart is memory-mapped ROM, Larke fetches instructions and constant data directly out of the cartridge over HBI/1 with no load stage, no DMA, and no buffering — the cart is simply another address range. Save data lives in optional **on-cart battery-backed SRAM**. Launch carts were 1–2 MB; by 1994 mask-ROM capacity reached the 4 MB ceiling of the address window, which coincided with the Astra's peak install base.

The "Talon" name is one of the line's deliberate recurring hooks. It begins here as the cartridge, is retained on the Corona mainboard as the "Talon-2" slot (used both for Gen4 back-compat boot and for Corona's own save data), and resurfaces as the "Talon-TL" transform-and-lighting unit inside Meridian's KF3 — a thread the *Corona* and *Meridian Hardware Architecture Overviews* both pick up. The execute-in-place cart model also sets an expectation the optical generations must work hard to hide: every later machine, from Corona's 200 ms-seek Halo-MO disc onward, streams and caches media precisely because it can no longer assume the zero-latency cart the Astra took for granted.

## 8. I/O: HPort/1 and the Merlin Pad

Peripherals attach over **HPort/1**, a synchronous serial peripheral bus, through a single controller on the mainboard. The Astra provides **two controller ports**. The stock controller is the **HC-1 "Merlin pad"**: a D-pad, four face buttons, two secondary buttons, and Select/Start. The Merlin button map is the base every later Halcyon pad exposes underneath its additions — Corona's Kestrel pad adds analog triggers and a stick but still presents the HC-1 map, and the chain continues through Harrier and Peregrine. HPort/1's framing is likewise the base the later serial buses keep speaking: HPort/2 adds hot-plug, HPort/3 moves to a USB-derived 12 Mb/s link that still frames HPort/2 packets, and HPort/4 reaches USB 2.0 while still enumerating older devices.

Two of the Merlin's secondary buttons carry a permanent architectural obligation: they are half of the **Kingfisher easter-egg** trigger. Holding **Down + Select + both secondary buttons** at cold boot draws the kingfisher and scrolls the seven founders' initials. The Astra defines this combo, and every later console preserves it verbatim through its compat layer — so faithfully that service manuals across the line use "does the egg still fire when booting a Gen4 title?" as the canonical test that the compatibility PALcode is live.

## 9. Sunrise Boot Flow (HSF v1.x)

The Astra's system software is **Halcyon System Firmware "Sunrise," v1.x**, a **128 KB** image at `0x1FC0_0000`. Sunrise is the first entry in the firmware line named for times of day (Sunrise → Daybreak → Noonlight → Gloaming) and its boot sequence is the template the later ROMs extend. Cold boot proceeds:

1. **Reset vector and PALcode load.** Larke resets into the Sunrise ROM window; the boot-locked console PALcode image is validated and installed, establishing the privileged machine model. A kingfisher silhouette is hidden in this ROM.
2. **DRAM and bus bring-up.** Sunrise sizes and clears the 2 MB DRAM array, programs the HBI/1 arbiter priorities, and initializes the KF1, Sanderling, and HPort/1 MMIO blocks to known states.
3. **Splash and egg check.** The kingfisher splash renders through KF1; Sunrise samples the HPort/1 pads for the Down+Select+both-secondary combo and, if held, runs the founders'-initials egg.
4. **Cart detect and handoff.** Sunrise probes the Talon window at `0x0800_0000`, validates the cart header, sets up the HABI-1 environment (syscall gate, register conventions, struct layouts frozen for the life of the line), and jumps to the cart entry point execute-in-place.

The complete image layout, PALcode services, egg trigger, and cart-detect protocol are specified in the *HSF "Sunrise" Boot ROM & System Software Specification*, and the HABI-1 environment Sunrise establishes is detailed in the *Astra Developer SDK & Programming Guide*. Sunrise is not field-updatable — that capability first appears with Noonlight's flash ROM on Meridian — so the v1.4 update shipped with the 1993 Astra Slim is a mask change, not a download.

## 10. What the Astra Fixes for the Line

The Astra sets six things every later Halcyon machine is bound to, and the rest of the manifest is in large part the story of carrying them forward:

- **The Alpha ISA spine** — a real 64-bit Alpha user ISA, PALcode privilege model intact, so binaries and privilege semantics survive to Goshawk.
- **HABI-1** — the frozen calling convention and syscall gate, a strict subset of the later HABI-2.
- **HBI** — the transaction semantics, byte-enable encoding, and MMIO decode map first realized as 16-bit HBI/1 and only ever widened, never redefined.
- **The Talon media name and the memory-map base addresses** — preserved so old media and old MMIO decode correctly on new silicon.
- **The GX SIMD seed and the nest scratchpad** — additive, fixed-window, forward-compatible.
- **The Kingfisher egg** — the same combo, the same bird, on all four consoles.

For how these decisions were widened rather than replaced, read the *Corona Hardware Architecture Overview* next; for the philosophy behind the star/bird/time-of-day naming that makes these threads traceable, see the *Design-Rationale Essay: Why Stars, Birds, and Times of Day*; and for the full accounting of what survived and what was abandoned across fifteen years, the *Engineering Retrospective: Fifteen Years on Alpha, 1991–2006*. The Astra is where all of it starts.
