# HMS-5164 "Sparrow" Programmer's Reference Manual

**Halcyon Microsystems, Inc. — Console Silicon Engineering**
**Part HMS-5164B-200 · Alpha AXP (console subset) · Corona (Rigel) platform · 5th generation**
**Document HES-PRM-5164, Rev. C2 (Daybreak v2.3 silicon) — 0.35 µm CMOS, 200 MHz**

---

## 1. Introduction and audience

This manual is the architectural contract for code generation, hand-scheduled inner loops, PALcode authoring, and driver work targeting the HMS-5164 "Sparrow" CPU as fitted in the Halcyon Corona (codename Rigel). It documents the parts of Sparrow that differ from, or extend, the Alpha AXP base architecture: the quad-issue in-order pipeline, the three-level on-chip cache hierarchy, the GX2 64-bit SIMD unit, the 16 KB nest-2 scratchpad, and the geometry-assist path that streams transformed vertices directly onto HBI/2 to Kingfisher-2.

Sparrow is a 21164/EV5-class core. Readers who know EV5 will find the issue rules, the Scache, and the two-integer/two-float layout familiar; readers coming from the previous generation should read this document alongside the *HMS-1064 "Larke" Programmer's Reference Manual*, because every architectural promise Larke made to user-mode code is kept here verbatim. The base integer and floating-point ISA, the trap model, and the HABI-1 syscall gate are **not** re-specified in full here — for the frozen instruction subset shared across all four generations see the *Alpha AXP Console Subset & GX SIMD Extension Reference*, and for the calling convention and struct layouts see the *HABI-1 → HABI-2 ABI Reference & Migration Guide*.

**Binary compatibility statement.** A user-mode integer/FP binary assembled for Larke (HMS-1064) executes unmodified on Sparrow. All GX MAC opcodes defined for Larke retain their exact encodings and semantics; GX2 is strictly additive (Section 6.2). Only I/O addresses, cycle timings, and the presence of the Scache differ. Code that touched Astra MMIO directly will trap — but that is a system-software concern handled by the Daybreak compatibility PALcode, not by this core, and is covered in the *HSF "Daybreak" Boot ROM & System Software Specification*.

---

## 2. Microarchitecture overview

Sparrow is an in-order, quad-issue superscalar Alpha. Up to four instructions are fetched, slotted, and issued per cycle from a naturally aligned quadword-pair (an INT16-aligned octet of instructions is prefetched, four are issued). There is no register renaming and no reorder buffer; correctness of a hand-scheduled loop is the programmer's (or compiler's) responsibility, and the scheduling model in Section 4 is normative for that purpose.

Execution resources:

- **E0, E1** — two integer pipelines. E0 carries the load/store address adder, the primary shifter, and the branch unit. E1 carries the integer multiplier and the second shifter. Both do add/sub/logical/compare.
- **FA, FM** — two floating-point pipelines: FA (add/compare/convert) and FM (multiply). FDIV and FSQRT are non-pipelined and issue on FA's port but occupy a dedicated iterative unit.
- **GX2** — the 64-bit SIMD/MAC unit, sharing issue slots with E0/E1 but owning its own 64-bit-wide datapath and the dot-product accumulator array (Section 6).

The core is **9.6 million transistors** on ~299 mm² in the 0.35 µm process, 200 MHz at a nominal 3.3 V core / 3.3 V I/O rail, ~13.5 W typical at the Corona thermal design point. Part marking **HMS-5164B-200**; the "B" stepping is the shipping mask (the A stepping never left Nashua — see the *Astra & Corona Consolidated Errata Sheet* for the A→B Scache-parity fix).

The quad-issue width is the single largest jump from Larke's dual-issue core, and it is the reason a straight recompile of Astra-era engine code typically gains far more than the 3× clock ratio (66 → 200 MHz) alone would predict.

---

## 3. Pipeline

Sparrow runs a **7-stage integer** and **9-stage floating-point** pipeline. The integer stages:

| Stage | Name | Action |
|-------|------|--------|
| S0 | IF | I-cache access (8 KB, see §5.1), four instructions fetched |
| S1 | SW | Slot/swap — instructions steered to E0/E1/FA/FM/GX2 ports by the slotting rules |
| S2 | IS | Issue check — register scoreboard, resource availability, issue 0–4 |
| S3 | RF | Register file read (integer RF is 6-read/4-write) |
| S4 | EX | Execute (ALU, shift, address generate) |
| S5 | DC | D-cache access begins / bypass |
| S6 | WB | Writeback and D-cache hit/miss resolution |

Floating-point adds two execute stages (FA1–FA3 / FM1–FM3) between RF and WB, giving the 9-stage depth. FP result latency is 4 cycles (add), 4 cycles (multiply), fully pipelined; FDIV is 15 cycles (single) / 30 cycles (double), non-pipelined.

**Load latency.** A D-cache hit returns in 2 cycles (data available in S6 for a dependent op issued 2 cycles later). The load-use penalty is therefore one bubble if the consumer issues in the immediately following cycle. **Scache hit** on a D-cache miss costs 8 cycles (Section 5.2). A full miss to EDO DRAM over HBI/2 is 48–62 cycles depending on page state.

**Branches.** Sparrow carries a **2K-entry, 2-bit-saturating branch history table** indexed by PC[12:2], plus a 12-entry return-address stack. There is no tournament predictor — that arrives with Osprey (see the *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation*). A correctly predicted taken branch costs 1 slot bubble; a mispredict flushes S0–S3 and costs 5 cycles. Conditional-move instructions (CMOVxx) are provided precisely so tight inner loops can avoid the mispredict window; the GX2 select ops (§6.4) extend this to the vector datapath.

**Issue stalls.** The most common quad-issue killer is a **slot collision**: two ops that both need E0 (e.g., two loads, or a load and a branch) cannot co-issue. The assembler's `-sched=ev5c` model and the tables in Section 4 encode these. Note the dual-ported D-cache (§5.1) specifically removes the two-load collision that Larke suffered — two independent loads **can** co-issue on Sparrow.

---

## 4. Issue and scheduling rules (normative)

Four instructions from the aligned fetch group are examined each cycle. Slotting proceeds left-to-right and is **in-order**: if instruction *n* cannot issue, instructions *n+1..3* also stall this cycle (they are re-examined next cycle). The rules:

1. **Integer arithmetic/logical/shift** issues to E0 or E1. Multiply (`MULQ`, `UMULH`) issues only to E1; latency 8 (longword) / 12 (quadword), not pipelined.
2. **Loads and stores** address-generate only on E0. Two memory ops per cycle are possible **only** because the D-cache is dual-ported — a load may co-issue with a second load or with a store. A store followed by a load to the same octaword within 3 cycles takes the store-to-load replay penalty (4 cycles).
3. **Branches and JSR** occupy E0 and cannot co-issue with a load in the same slot lane.
4. **FA/FM** each accept one op per cycle. `FADD`/`FMUL` may co-issue.
5. **GX2 ops** issue to the GX2 port, which is muxed onto the E0/E1 issue logic: a GX2 op consumes one integer issue slot but executes on the wide datapath. At most **one** GX2 op issues per cycle (the accumulator array is single-ported for writeback).

The practical peak is 2 integer + 2 FP, or (1 GX2 + 1 integer + 2 FP), per cycle. Sustained IPC on well-scheduled geometry-assist code (Section 7) runs 2.6–3.1.

---

## 5. On-chip cache hierarchy

Sparrow's headline EV5 inheritance is a **three-level on-chip cache**. All three levels are on-die; the optional off-die L3 backing store that stock EV5 workstations fitted is **not** populated on Corona (a cost decision — the *Corona Hardware Architecture Overview* documents the BOM rationale).

### 5.1 Level 1

- **I-cache:** 8 KB, direct-mapped, 32-byte lines, virtually indexed / physically tagged, single-ported (one 4-instruction fetch per cycle). Refills from Scache in a 4-cycle critical-word-first burst.
- **D-cache:** 8 KB, direct-mapped, 32-byte lines, **dual-ported** (two independent read/write ports), write-through with a 4-entry, 32-byte-wide write buffer that coalesces to the Scache. 2-cycle load-use latency. The dual porting is what enables rule 2 in Section 4 and is the single most exploitable difference from Larke's single-ported 8 KB D-cache.

Both L1 caches are write-through to the Scache; there is no L1 writeback traffic to manage.

### 5.2 Level 2 — the Scache

The **Scache is 96 KB, 3-way set-associative, on-die**, 64-byte lines, physically indexed/tagged, write-back with per-line dirty and a 2-bit pseudo-LRU per set. It is the write-back backstop for both write-through L1s and the fill source for I- and D-cache misses.

- **Latency:** 8 cycles load-to-use on an L1-miss/Scache-hit.
- **Bandwidth:** 128 bits/cycle Scache↔L1 fill path = 3.2 GB/s at 200 MHz.
- **ECC:** SECDED on the Scache data array (the A-stepping shipped parity-only and is errata'd; see the consolidated errata sheet). Tag array is parity-protected with hardware retry.
- **Allocation:** write-allocate on store miss. A streaming store pattern that would thrash the Scache can use the **`WH64`** (write-hint-64) cache-control op to allocate a line without a read, and `ECB` (evict-cache-block) to push a finished line out early — both are in the console subset and are the recommended idiom for the vertex output ring (Section 7).

### 5.3 Level 3 (board L3 window)

The Scache controller reserves an L3 interface and tag decode, but Corona leaves it **unpopulated**. Software must treat any access assuming an L3 as undefined. The interface is described here only because the *Corona Memory Map & MMIO Register Reference* documents the disabled `SC_L3CFG` register at MMIO offset `0x1E00_4180`, which reads back `0x0` (L3 absent) on all shipping units and must not be written.

---

## 6. GX2 — 64-bit SIMD

GX2 is the promotion of Larke's GX integer-MAC group into a full **64-bit-wide SIMD unit**. Where GX operated on the integer datapath with packed 16-bit MAC and saturating add, GX2 adds a dedicated 64-bit ALU/MAC lane set and a fixed-point dot-product accumulator, and it is the CPU-side engine for the geometry-assist path.

### 6.1 Data types and packing

A GX2 register is one of the 32 architectural integer registers (`R0`–`R31`) read as a packed 64-bit vector. Three packings are defined:

- **8×8-bit** (`.B`) — eight signed or unsigned bytes.
- **4×16-bit** (`.W`) — four signed 16-bit lanes (the geometry/lighting workhorse).
- **2×32-bit** (`.L`) — two 32-bit lanes.

Saturation is selectable per-op (signed `S`, unsigned `US`, or wraparound). The dot-product path uses a **48-bit** internal accumulator per output lane to prevent overflow across a 4-term sum before the final shift-and-saturate.

### 6.2 GX2 opcode map — additive over GX

GX2 opcodes occupy the reserved operate-format function-field space that Larke's GX left open (major opcode `0x1A`, "GXOP"). **Every GX encoding from Larke is retained bit-for-bit**; GX2 uses previously reserved `func[10:5]` values. A Larke binary that issues a GX MAC gets identical results on Sparrow's GX2 unit.

Additive GX2 instructions (all `major=0x1A`):

| Mnemonic | func | Operation |
|----------|------|-----------|
| `GX GXMAC` (from Larke) | 0x00 | packed 16-bit multiply-accumulate (retained) |
| `GX GXADDS` (from Larke) | 0x01 | packed 16-bit saturating add (retained) |
| `GX2VADD.{B,W,L}` | 0x10–0x12 | packed vector add, saturation-qualified |
| `GX2VSUB.{B,W,L}` | 0x13–0x15 | packed vector subtract |
| `GX2VMUL.W` | 0x18 | packed 4×16 multiply, high/low half select |
| `GX2VMAC.W` | 0x19 | packed 4×16 multiply-accumulate into 48-bit accs |
| `GX2DOT4.W` | 0x1C | 4×16 dot-product → single 32-bit lane (lighting) |
| `GX2DOT4A.W` | 0x1D | as DOT4 but accumulate into existing lane |
| `GX2PACK.{WB,LW}` | 0x20–0x21 | narrow with saturation (W→B, L→W) |
| `GX2UNPK.{BW,WL}H/L` | 0x22–0x25 | widen high/low half |
| `GX2SHUF` | 0x28 | 4-lane shuffle by 8-bit immediate control byte |
| `GX2SEL` | 0x2C | per-lane select from mask (vector CMOV) |
| `GX2CMP.{EQ,GT}.W` | 0x30–0x31 | per-lane compare → all-ones/all-zero mask |
| `GX2SRA/SRL/SLL.W` | 0x34–0x36 | per-lane shifts, scalar or per-lane count |

`GX2DOT4.W` is the marquee op: four 16.16 fixed-point products summed in the 48-bit accumulator, shifted right by an immediate `[4:0]` and saturated to `.L` — one issue slot, 3-cycle latency, fully pipelined. A 4×4 vertex transform (Section 7) is four `GX2DOT4A.W` ops.

### 6.3 Latencies

| Class | Latency | Throughput |
|-------|---------|------------|
| VADD/VSUB/logical/shift | 2 | 1/cycle |
| VMUL.W / VMAC.W | 3 | 1/cycle |
| DOT4 / DOT4A | 3 | 1/cycle |
| PACK/UNPK/SHUF/SEL | 2 | 1/cycle |

GX2 results forward to E0/E1 and to the store port with a 1-cycle bypass; a GX2 result consumed by a subsequent integer op incurs the normal bypass, but a GX2→FP crossing costs 2 extra cycles (separate register-read domains).

### 6.4 Programming notes

- GX2 shares the integer register file, so vector code competes with address arithmetic for the 6-read/4-write RF ports. The tight-loop idiom keeps pointers in a handful of registers and unrolls by two vertices.
- There is **no vector load/store** distinct from the base ISA — load a 64-bit quadword with `LDQ`, operate with GX2, store with `STQ`. The dual-ported D-cache (§5.1) means a `LDQ`/`STQ` pair co-issues, which is essential to keeping the DOT4 pipe fed.
- The `GX2SEL`/`GX2CMP` pair replaces branchy per-lane clamping (e.g., color saturation, backface sign tests) and avoids the 5-cycle mispredict.

---

## 7. Geometry-assist mode

Sparrow's defining console feature is **geometry-assist**: a mode in which GX2-transformed vertices are streamed straight onto **HBI/2** into Kingfisher-2's triangle setup FIFO, bypassing a round-trip through main DRAM. This is the CPU half of the "~1.2 M tri/s with CPU geometry-assist" figure quoted for Corona; the GPU half is documented in the *Kingfisher-2 (KF2) Graphics Programming Guide*.

### 7.1 The vertex output ring

Geometry-assist is armed by writing the **`GX2_GEOM`** control register (MMIO `0x1E00_4200`, in the CPU-private MMIO block; see the *Corona Memory Map & MMIO Register Reference*). Fields:

- `EN` (bit 0) — enable the geometry output path.
- `RING_BASE` (bits 31:12) — physical base of a 4 KB-aligned output ring in **nest-2** (Section 8), 256 vertices deep.
- `FMT` (bits 5:4) — vertex format: 0 = XYZW+RGBA (32 bytes), 1 = XYZW+UV+RGBA (40 bytes), 2 = XYZ+N+UV (36 bytes).
- `WM` (bit 8) — watermark interrupt enable; raises `IRQ_GEOM` when the ring drains below 32 entries.

With `EN` set, a store to the ring's write pointer does not go to DRAM — the Scache controller recognizes the nest-2 window and forwards the 32/40-byte vertex directly onto HBI/2 as a **posted geometry write** to KF2's setup FIFO at `0x1E20_0000`. The CPU never sees GPU backpressure directly; when KF2's FIFO is full the HBI/2 posted-write credit counter stalls the ring, and software polls `GX2_GEOM.FULL` (bit 16) or takes the watermark interrupt.

### 7.2 The transform loop

The canonical per-vertex inner loop (format 0, model→clip) is:

1. `LDQ` object-space XY and ZW (two quadwords, packed `.W` 16.16).
2. Four `GX2DOT4A.W` against the resident 4×4 matrix (rows held in R8–R11) → clip-space XYZW.
3. `GX2VMUL.W` + `GX2DOT4.W` for the single directional light → vertex color, `GX2SEL` clamp.
4. `STQ` the assembled vertex into the ring — forwarded to KF2.

Hand-scheduled with a two-vertex unroll this sustains **one vertex every 11 cycles** = ~18 M raw vertices/s at 200 MHz, well above KF2's setup-limited ~1.2 M tri/s, so the path is GPU-bound by design and leaves integer slots free for game logic. The *Corona Developer SDK & Programming Guide* gives the fully-unrolled reference kernel and the fixed-point matrix-build helper.

### 7.3 Coherency and ordering

Geometry writes are **posted and weakly ordered** with respect to normal DRAM stores. A `MB` (memory barrier) after the last vertex of a batch is required before the CPU signals KF2 to draw, or the setup FIFO may consume stale entries. `WMB` (write memory barrier) is sufficient for pure vertex→GPU ordering and is cheaper (drains only the write buffer, not the load pipe). This is the one place ordinary game code must think about the Alpha weak memory model; the base rules are in the *Alpha AXP Console Subset & GX SIMD Extension Reference*.

---

## 8. Nest-2 scratchpad

Sparrow carries a **16 KB on-die software-managed scratchpad, "nest-2"** — the grown successor to Larke's 2 KB "nest RAM." It sits at a fixed physical window and is not a cache: no tags, no automatic fill, deterministic single-cycle... actually **2-cycle** access, no miss possible. It is the intended home of the geometry output ring (Section 7), display-list fragments, and audio command blocks staged for the Sanderling-2 DSP.

- **Physical window:** `0x1F00_0000`–`0x1F00_3FFF` (16 KB), the same base as Larke's nest alias — a deliberate continuity so display-list idioms port forward (see the nest/aerie lineage note in the *Corona Hardware Architecture Overview*). The window is 4 KB larger than the reserved alias to leave room for the ring; the Astra 2 KB region maps to the low `0x1F00_0000`–`0x1F00_07FF` for compat-PALcode use.
- **Access:** 2-cycle load-to-use, dual-ported like the D-cache, never allocates in Scache (accesses to the nest window bypass L1/L2 entirely).
- **DMA:** unlike Larke's nest, nest-2 has a **GPU-facing DMA engine**. The `NEST_DMA` descriptor block (MMIO `0x1E00_4240`) programs a scatter/gather copy between nest-2 and KF2 VRAM or between nest-2 and DRAM, running concurrently with the CPU. This is how texture-upload command lists are staged without polluting the Scache.
- **Uses:** (a) geometry ring; (b) audio command ring for Sanderling-2 (the *Sanderling & Sanderling-2 Audio DSP Manual* documents the shared descriptor format); (c) hand-managed working set for the fixed-point clipping code, which is too hot for the 8 KB D-cache under geometry load.

Because nest-2 bypasses the caches, it is also the correct place for lock-free CPU↔GPU mailbox flags — a poll on a nest-2 word never triggers Scache coherency traffic.

---

## 9. PALcode and privilege

Sparrow's PALcode model is the standard Alpha console-locked image, boot-authenticated by the *HSF "Daybreak" Boot ROM & System Software Specification*. Points specific to this core:

- **Two PALcode images ship in Daybreak:** the native Corona image and the **"Sunrise-in-a-box"** Gen4 compatibility image swapped in when a Talon cart is detected. Sparrow provides the same `HW_MFPR`/`HW_MTPR` internal-processor-register set as Larke plus the Scache-control registers (`SC_CTL`, `SC_STAT`, `SC_ADDR` for error logging); the compat image simply never touches the new IPRs, so a Gen4 title sees a Larke-shaped machine.
- **The Kingfisher boot egg** (Down + Select + both secondary buttons) is honored by both images. Service technicians use it as the canonical "is the compat PALcode live?" probe — booting an Astra Talon cart on Corona must still draw the *Gen4* kingfisher, confirming Sunrise-in-a-box is resident. See the cross-gen back-compat discussion in the *Gen6 Backward-Compatibility Deep-Dive* for how this same probe is reused two generations later.
- **Machine checks:** a Scache SECDED double-bit error raises `MCHK` with `SC_STAT` latched; single-bit errors are corrected silently and counted in `SC_STAT[15:8]`.

---

## 10. Programming model summary and differences from Larke

For the assembly-language programmer moving from Astra to Corona, the load-bearing changes:

1. **Quad-issue, not dual.** Re-schedule for 4-wide; the biggest single win is co-issuing two loads (impossible on Larke's single-ported D-cache).
2. **The Scache exists.** 96 KB of 3-way L2 sits under the write-through L1s. Working sets that spilled to DRAM on Larke now stay on-die at 8-cycle latency. Use `WH64`/`ECB` to manage streaming stores.
3. **GX → GX2.** Same encodings, plus true 64-bit SIMD, DOT4 lighting, pack/unpack/shuffle/select. The 4×16 fixed-point path is the geometry and lighting workhorse.
4. **Geometry-assist.** The transformed-vertex-to-HBI/2 path is new and is the reason Corona does hardware-fed 3D; there is no Larke analog.
5. **Nest 2 KB → 16 KB, plus DMA.** The scratchpad is now big enough to hold the geometry ring and audio command blocks and can DMA to the GPU without CPU involvement.
6. **Deeper FP pipe.** 9-stage vs Larke's 10-stage FP but with two FP pipes; FP-heavy code should expect different bypass timing — re-run the scheduler.

Everything else — the integer/FP base ISA, the PALcode privilege model, HABI-1 conventions, the byte-enable and MMIO-decode semantics of the (now 32-bit-wide) HBI bus — is carried forward unchanged. That continuity is the whole point of the line; the specific guarantees are enumerated in the *Alpha AXP Console Subset & GX SIMD Extension Reference*, the *HABI-1 → HABI-2 ABI Reference & Migration Guide*, and the *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*.

---

## Appendix A — Quick reference

| Attribute | Value |
|-----------|-------|
| Part marking | HMS-5164B-200 |
| ISA | Alpha AXP, console subset + GX2 |
| Issue | Quad-issue, in-order (2 int / 2 FP / 1 GX2 shared) |
| Pipeline | 7-stage integer / 9-stage FP |
| Clock | 200 MHz, 0.35 µm CMOS |
| Transistors / die | 9.6 M / ~299 mm² |
| L1 I-cache | 8 KB direct-mapped, 32 B lines |
| L1 D-cache | 8 KB direct-mapped, **dual-ported**, write-through |
| L2 Scache | 96 KB, 3-way, on-die, write-back, SECDED, 8-cycle |
| L3 | Interface present, **not populated** |
| Scratchpad | 16 KB nest-2 @ `0x1F00_0000`, DMA-capable |
| SIMD | GX2 64-bit (8×8 / 4×16 / 2×32) + 48-bit DOT4 acc |
| Geometry path | GX2 → nest-2 ring → HBI/2 → KF2 setup FIFO |
| Branch predictor | 2K × 2-bit BHT + 12-entry RAS |
| Mispredict penalty | 5 cycles |
| DRAM miss (HBI/2) | 48–62 cycles |

## Appendix B — Related documents

- *HMS-1064 "Larke" Programmer's Reference Manual* (Gen4 CPU PRM; GX and nest-RAM origin)
- *HMS-6264 "Osprey" Programmer's Reference Manual* (Gen6; OoO successor, GX3, tournament predictor)
- *Alpha AXP Console Subset & GX SIMD Extension Reference* (frozen ISA + additive GX/GX2/GX3/GX4 maps)
- *Corona Hardware Architecture Overview* (system context, VRAM split, geometry-assist at the system level)
- *Corona Memory Map & MMIO Register Reference* (MMIO offsets cited above)
- *Kingfisher-2 (KF2) Graphics Programming Guide* (setup FIFO, triangle rate, the GPU side of geometry-assist)
- *Sanderling & Sanderling-2 Audio DSP Manual* (nest-2 audio command ring format)
- *HSF "Daybreak" Boot ROM & System Software Specification* (PALcode, Sunrise-in-a-box compat, Kingfisher egg)
- *Corona Developer SDK & Programming Guide* (reference transform kernel, GX2 vectorization patterns)
- *Astra & Corona Consolidated Errata Sheet* (A→B stepping fixes, GX2 edge cases)
- *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)*
