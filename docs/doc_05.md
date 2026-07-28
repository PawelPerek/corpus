# HMS-1064 "Larke" Programmer's Reference Manual

**Halcyon Microsystems, Inc. — Halcyon Entertainment Systems**
**Part: HMS-1064A-66 · Console: Astra (codename Vega) · Generation 4**
**Document class: CPU Programmer's Reference Manual · Rev G4.3 · Order No. HES-PRM-1064**
**Applies to: Larke silicon revisions A0–A3 · Process: 0.75 µm CMOS · f_core = 66 MHz**

---

## 1. Scope and part identification

This manual is the architectural contract for the HMS-1064 "Larke" processor, the integer/floating-point core of the Astra console. Larke is a cost-reduced derivative of the DEC 21064 (EV4) shipped under Halcyon's perpetual Alpha AXP license. It implements the full Alpha AXP base user-mode integer and floating-point instruction set, a console-specific PALcode privilege model, and one additive extension — the **GX** packed multiply-accumulate group — occupying an opcode reserved-to-Digital in the base architecture and licensed to Halcyon for this purpose.

Larke is **dual-issue, in-order**, with a 7-stage integer pipeline and a 10-stage floating-point pipeline. It carries the EV4 issue rules and bypass network verbatim; the sole logic deletion relative to stock EV4 is the **second floating-point pipe**, removed to reach 1.55 M transistors and ~187 mm² at the launch price point. On-die memory is 8 KB of instruction cache, 8 KB of data cache, and a 2 KB software-managed scratchpad ("nest RAM"). There is no second-level cache.

The ISA subset frozen here is inherited by every later Halcyon core. A user-mode integer/FP binary assembled against this manual runs unmodified on Sparrow (Gen 5), Osprey (Gen 6), and Goshawk (Gen 7); only I/O bindings and instruction timing change. The additive-opcode discipline established for GX is the reason GX2/GX3/GX4 code from later gens is a strict superset — see the **Alpha AXP Console Subset & GX SIMD Extension Reference** for the cross-generation opcode maps, and the **HMS-5164 "Sparrow" Programmer's Reference Manual** for the first widening of GX to a 64-bit datapath.

---

## 2. Programming model

### 2.1 Integer register file

Thirty-two 64-bit integer registers, **R0–R31**. R31 reads as zero and discards writes; a load targeting R31 is a legal non-faulting prefetch hint. The HABI-1 software names (frozen by the **HABI-1 → HABI-2 ABI Reference & Migration Guide** and honored by every later PALcode) are:

| Reg | Name | Role | Reg | Name | Role |
|-----|------|------|-----|------|------|
| R0 | v0 | return value | R16–R21 | a0–a5 | arguments |
| R1–R8 | t0–t7 | caller-saved temps | R22–R25 | t8–t11 | caller-saved temps |
| R9–R14 | s0–s5 | callee-saved | R26 | ra | return address |
| R15 | fp | frame pointer | R27 | pv | procedure value |
| — | — | — | R28 | at | assembler temp |
| — | — | — | R29 | gp | global pointer |
| — | — | — | R30 | sp | stack pointer |
| — | — | — | R31 | zero | RAZ / writes ignored |

### 2.2 Floating-point register file

Thirty-two 64-bit FP registers, **F0–F31**; F31 reads as +0.0 and discards writes. Larke supports IEEE S (single) and T (double) formats and VAX F/G formats in software-trap-completed form. The **FPCR** (floating-point control register) holds the dynamic rounding mode (bits 58:59), the trap-disable and denormal-handling bits, and the sticky exception summary. FPCR is read/written with `MF_FPCR`/`MT_FPCR` (opcode 17_16, functions 025/024). Because Larke retains only one FP pipe, all FP operations serialize through Fbox; peak FP issue is one op per cycle versus stock EV4's two.

### 2.3 Program counter and data types

The PC is a 64-bit virtual address with bits 1:0 forced zero; all instructions are 32 bits, naturally aligned. Native data types: byte, word, longword (32-bit), quadword (64-bit), IEEE S/T float, VAX F/G float. **Larke has no byte or word load/store instructions** — the BWX extension postdates EV4. Sub-longword memory access uses the load-unaligned / mask / insert idiom (`LDQ_U`, `EXTBL`, `INSBL`, `MSKBL`), documented with worked examples in the **Astra Developer SDK & Programming Guide**. Assume little-endian byte order; big-endian mode is not fitted.

---

## 3. Pipeline organization

### 3.1 Integer pipeline (7 stages)

```
  S0    S1    S2    S3    S4    S5    S6
  IF -> SW -> I0 -> RF -> E0 -> E1 -> WB
```

- **S0 IF** — I-cache access, 8 KB direct-mapped, single-cycle hit.
- **S1 SW** — instruction swap / static branch resolve; the two fetched instructions are ordered for the slot logic.
- **S2 I0** — decode and dual-issue slotting; pairing rules applied here.
- **S3 RF** — integer register file read (four read ports), issue-stall check, bypass mux setup.
- **S4 E0** — Ebox ALU stage 1 / effective-address add for Abox.
- **S5 E1** — Ebox ALU stage 2 / D-cache tag+data access for loads.
- **S6 WB** — register file write.

Result forwarding is available from the E1 and WB stages back to E0, giving **single-cycle ALU-to-ALU latency** for the common case (add feeding add). There is no register-file write-read stall for dependent ALU pairs.

### 3.2 Floating-point pipeline (10 stages)

The Fbox extends the front end with three additional execution substages (multiply-array pass 1/2 and normalize) between RF and WB. FP add and FP multiply have a **6-cycle result latency** and are fully pipelined at one op/cycle. FP divide and square-root are **not** pipelined and are computed by a non-restoring iterator: **34 cycles** for S-format divide, **63 cycles** for T-format divide; the Fbox is busy and blocks subsequent FP issue for the duration. There is no hardware SQRT on Larke; `SQRTS/SQRTT` trap to a PAL software-completion routine (see §8.2).

### 3.3 Dual-issue and pairing rules

Larke issues at most **two instructions per cycle**, in program order, from the pair presented at S2. A pair issues together only if it satisfies all of:

1. At most one instruction targets the Ebox (integer ALU/shift/multiply).
2. At most one instruction targets the Abox (load/store, including nest-RAM and MMIO).
3. At most one instruction targets the Fbox (any FP operate).
4. At most one is a control transfer (branch, jump, `CALL_PAL`).
5. No true data dependency exists between the two within the pair (a producer/consumer pair issues in successive cycles, not together).
6. The GX group issues **only in Ebox slot 0** and may **not** pair with an integer `MULx` or another GX op — both contend for the shared multiply array (§6).

Legal high-value pairings: {ALU + load}, {ALU + FP}, {load + branch}, {FP + store}, {GX + FP}, {GX + load}. When a pair cannot dual-issue, the lower instruction reissues alone on the next cycle; no reordering occurs.

### 3.4 Instruction latency and throughput table

| Class | Latency (cyc) | Throughput | Notes |
|-------|---------------|------------|-------|
| Integer ALU / logical / shift | 1 | 1/cyc | full bypass |
| `CMOVxx` | 1 | 1/cyc | reads Rc |
| `LDL/LDQ` D-cache hit | 3 (load-use) | 1/cyc | 2 dead slots before use |
| `LDL/LDQ` D-cache miss | 12–15 | — | HBI/1 fill, §4.3 |
| `STL/STQ` | 1 (issue) | 1/cyc | write-through, buffered |
| `MULL` | 21 | not pipelined | Ebox array busy |
| `MULQ` | 23 | not pipelined | Ebox array busy |
| `UMULH` | 23 | not pipelined | — |
| FP add/mul (S/T) | 6 | 1/cyc | single pipe |
| FP divide S / T | 34 / 63 | not pipelined | iterator |
| Branch (predicted taken) | 1 bubble | — | see §3.5 |
| Branch (mispredict) | 4 bubbles | — | refetch from S0 |
| `CALL_PAL` | 3 + PAL body | — | drains issue |
| GX packed MAC/add | 4 | 1/cyc | array shared w/ `MULx` |

### 3.5 Branch handling

Larke uses **static prediction**: backward conditional branches predicted taken, forward predicted not-taken. A correctly predicted taken branch costs one fetch bubble; a mispredict costs four (the S0–S3 shadow is squashed). There is a **4-entry return-address stack** for `RET`; hint bits 15:14 of the JSR-format word (opcode 1A_16) select JMP/JSR/RET/JSR_COROUTINE and are used to push/pop it. The 21-bit branch displacement is longword-scaled, giving a ±4 MB reach — sufficient to span the entire 2 MB main-RAM window without a `JMP`.

---

## 4. Cache and memory subsystem

### 4.1 Instruction cache

8 KB, direct-mapped, 32-byte lines, physically indexed/physically tagged, virtually addressed at fetch. Single-cycle hit in S0. Refill is a 32-byte critical-word-first burst from HBI/1. The I-cache is **not** snooped against D-stream stores; self-modifying code and freshly DMA'd code pages must execute a `CALL_PAL IMB` (I-stream memory barrier) to force a flush before the new bytes are fetched. Display-list generators that patch code in place are the common offender — see the **Astra & Corona Consolidated Errata Sheet**, entry LK-07.

### 4.2 Data cache

8 KB, direct-mapped, 32-byte lines, **write-through, no write-allocate**. Load-use latency is 3 cycles. Stores retire in one issue slot into a **4-entry × 32-byte write buffer** (the Abox); the buffer coalesces sequential stores to the same line and drains to HBI/1 in the background. Because the cache is write-through, main RAM is always current within write-buffer drain latency — there is no dirty-writeback traffic, which is why Larke needs no L2 to hide a writeback path.

### 4.3 Miss handling and ordering

A D-cache miss issues a 32-byte HBI/1 read; at the 16-bit @ 33 MHz bus (66 MB/s peak, per the **Astra Memory Map & MMIO Register Reference**) a full-line fill is 12–15 core cycles including arbitration. Only one miss is outstanding; a second miss stalls the Abox. **Load and store ordering to MMIO is not guaranteed** without a barrier: `CALL_PAL MB` (memory barrier) drains the write buffer and serializes the Abox, and **must** bracket any KF1 or Sanderling register sequence whose order is significant. The uncached MMIO window at `0x1E00_0000` bypasses the D-cache entirely; loads from it always take the full HBI/1 latency.

### 4.4 Address windows visible to code

| Base | Size | Region | Cacheable |
|------|------|--------|-----------|
| `0x0000_0000` | 2 MB | Main DRAM | yes |
| `0x0800_0000` | up to 4 MB | Talon cartridge (XIP) | yes (I only) |
| `0x1E00_0000` | — | MMIO (KF1/Sanderling/pad) | no |
| `0x1F00_0000` | 2 KB | nest-RAM alias (§7) | no |
| `0x1FC0_0000` | 128 KB | Sunrise boot ROM | yes (I only) |

Talon cartridge space is execute-in-place with zero seek at 8 MB/s; instruction fetch straight from the cart is legal and common. Do not cache cart data in the D-cache if the title uses bank-switched carts — mark those regions uncached via the PAL-programmed region attributes.

---

## 5. Instruction formats

Five formats, identical to Alpha AXP base:

- **PALcode** (opcode 00_16): 6-bit opcode, 26-bit function.
- **Branch**: 6-bit opcode, 5-bit Ra, 21-bit signed displacement (longword-scaled).
- **Memory**: 6-bit opcode, 5-bit Ra, 5-bit Rb, 16-bit signed displacement.
- **Operate** (integer): opcode, Ra, Rb *or* 8-bit literal (bit 12 = 1 selects literal in Rb:12), 7-bit function, Rc. The GX group reuses this format.
- **FP Operate**: opcode, Fa, Fb, 11-bit function, Fc.

---

## 6. Base ISA subset — opcode map

### 6.1 Loads and stores (memory format)

| Mnemonic | Opcode | Operation |
|----------|--------|-----------|
| `LDA` | 08 | Rc ← Rb + disp |
| `LDAH` | 09 | Rc ← Rb + (disp << 16) |
| `LDL` | 28 | sign-extend longword load |
| `LDQ` | 29 | quadword load |
| `LDL_L` | 2A | load-locked longword |
| `LDQ_L` | 2B | load-locked quadword |
| `LDQ_U` | 0B | unaligned quadword load |
| `STL` | 2C | longword store |
| `STQ` | 2D | quadword store |
| `STL_C` | 2E | store-conditional longword |
| `STQ_C` | 2F | store-conditional quadword |
| `STQ_U` | 0F | unaligned quadword store |

`LDx_L`/`STx_C` implement the lock-flag primitive for atomic update; the lock flag is cleared by any intervening store to the locked line or by a `CALL_PAL`. On the single-core Larke the flag is a per-core cell — this is forward-relevant to the dual-core Goshawk, whose coherency treatment of the same primitive is covered in the **HMS-7364 "Goshawk" Programmer's Reference Manual**.

### 6.2 Integer arithmetic (opcode 10_16)

`ADDL` (00), `ADDL/V` (40), `S4ADDL` (02), `S8ADDL` (12), `SUBL` (09), `S4SUBL` (0B), `ADDQ` (20), `ADDQ/V` (60), `S4ADDQ` (22), `S8ADDQ` (32), `SUBQ` (29), `CMPEQ` (2D), `CMPLT` (4D), `CMPLE` (6D), `CMPULT` (1D), `CMPULE` (3D). The `/V` variants trap on signed overflow through the arithmetic PAL entry (§8.1). Scaled-add forms (`S4/S8`) do a shift-and-add in the single E0/E1 pass at no latency penalty and are the idiom for array indexing.

### 6.3 Integer logical and conditional (opcode 11_16)

`AND` (00), `BIC` (08), `BIS` (20), `ORNOT` (28), `XOR` (40), `EQV` (48), `CMOVEQ` (24), `CMOVNE` (26), `CMOVLT` (44), `CMOVGE` (46), `CMOVLE` (64), `CMOVGT` (66). `CMOVxx` reads Rc as a source and conditionally overwrites it in one cycle — the branch-free select the SDK recommends over short forward conditional branches (which pay the 4-cycle mispredict on the not-taken static prediction).

### 6.4 Shift and byte manipulation (opcode 12_16)

`SLL` (39), `SRL` (34), `SRA` (3C), `EXTBL/EXTWL/EXTLL/EXTQL` (06/16/26/36), `EXTWH/EXTLH/EXTQH` (5A/6A/7A), `INSBL/INSWL/INSLL/INSQL` (0B/1B/2B/3B), `MSKBL/…/MSKQL` (02/…/32), `ZAP` (30), `ZAPNOT` (31). These are the workhorses for sub-quadword field access in the absence of byte loads.

### 6.5 Integer multiply (opcode 13_16)

`MULL` (00), `MULL/V` (40), `MULQ` (20), `MULQ/V` (60), `UMULH` (30). The multiply array is a shared resource: an in-flight `MULx` blocks issue of any GX op (§6.7) and vice versa. Software that interleaves scalar multiply with GX MACs should batch each class.

### 6.6 Control transfers

Branch format: `BR` (30), `BSR` (34), `BEQ` (39), `BNE` (3D), `BLT` (3A), `BLE` (3B), `BGT` (3F), `BGE` (3E), `BLBC` (38), `BLBS` (3C); FP branches `FBEQ/FBNE/FBLT/…` (opcodes 31,35,32,…). Jump format opcode 1A_16: `JMP`/`JSR`/`RET`/`JSR_COROUTINE` via hint bits.

### 6.7 GX packed multiply-accumulate group (opcode 1C_16)

Opcode 1C_16 — reserved-to-Digital in the base architecture — carries the GX group under Halcyon license. GX uses the integer operate format and operates on the integer register file, treating each 64-bit register as **four packed signed 16-bit lanes** (lane 0 = bits 15:0). All GX results are computed in the Ebox using the multiply array plus a 4-lane saturating adder; latency is **4 cycles**, throughput one per cycle, issue restricted to Ebox slot 0.

| Mnemonic | Func | Operation (per lane i = 0..3) |
|----------|------|-------------------------------|
| `GXADDSW` | 00 | Rc.i ← sat16( Ra.i + Rb.i ) |
| `GXADDUW` | 01 | Rc.i ← usat16( Ra.i + Rb.i ) |
| `GXSUBSW` | 02 | Rc.i ← sat16( Ra.i − Rb.i ) |
| `GXSUBUW` | 03 | Rc.i ← usat16( Ra.i − Rb.i ) |
| `GXMULLW` | 10 | Rc.i ← sat16( (Ra.i × Rb.i) >> 15 ) — Q15 fixed-point |
| `GXMAXSW` | 14 | Rc.i ← max( Ra.i, Rb.i ) |
| `GXMINSW` | 15 | Rc.i ← min( Ra.i, Rb.i ) |
| `GXDOTW` | 28 | Rc ← Σ (Ra.i × Rb.i), 64-bit signed |
| `GXMACW` | 30 | Rc ← Rc + Σ (Ra.i × Rb.i), 64-bit (reads Rc) |
| `GXPACKSW` | 38 | Rc ← pack4( sat16(Ra), sat16(Rb) ) |

`sat16` clamps to [−32768, 32767]; `usat16` to [0, 65535]. `GXMACW` reads Rc as a 64-bit accumulator and writes it back — the single accumulating opcode, and the seed of the SIMD lineage that becomes the GX2 4×16 dot-product in Sparrow. Two canonical uses drove the design: an 8-sample FIR step for the Sanderling voice mixer (four taps per `GXMACW`, cross-referenced in the **Sanderling & Sanderling-2 Audio DSP Manual**), and a 4-element vector dot for affine-quad setup feeding KF1. The `GXMULLW` Q15 form is the fixed-point multiply the geometry code uses in place of an FP multiply it cannot afford on the single Fbox pipe.

GX carries no separate state: every operand and the accumulator live in R0–R30, so GX code needs no context-switch extension and PALcode saves nothing extra across a trap. That property is deliberate and is preserved forward — GX2/3/4 add wider datapaths but keep the "no hidden accumulator IPR" rule.

---

## 7. The nest-RAM scratchpad

Larke provides **2 KB of on-die SRAM**, the "nest," mapped at the fixed physical window `0x1F00_0000` (§4.4). It is single-ported, **2-cycle access** for aligned `LDQ`/`STQ`, and is **not** part of the D-cache — it is a separate, always-uncached array. There is no automatic fill or eviction; software owns every byte.

The nest exists for tight display-list construction feeding KF1: build a packet in the nest with `STQ`s (each retiring in one slot, no write-buffer contention because the nest is not on the HBI/1 store path), then hand KF1 the nest address through its MMIO command register. Because the nest never traverses HBI/1, a display-list inner loop running from the nest does not compete with instruction/data refill traffic on the 66 MB/s bus — the whole reason it exists at 2 KB when RAM is 2 MB.

Constraints: the nest is **not coherent** with the D-cache; never create a cached mapping that aliases `0x1F00_0000`, or stale data results (errata LK-03). There is **no hardware DMA** to or from the nest on Larke — the CPU copies every byte. Hardware DMA into the scratchpad first appears one generation later as the 16 KB "nest-2" in Sparrow; the fixed-window scratchpad role itself is a load-bearing continuity across the whole line (nest → nest-2 → 32 KB/64 KB "aerie"), so nest-resident engine idioms port forward with only a size and DMA-capability change.

---

## 8. PALcode

Larke runs in one of two modes: **native** (user/kernel executing the base ISA) and **PALmode**, a privileged environment entered on any exception, interrupt, or `CALL_PAL`. In PALmode, interrupts are disabled, address translation is off, and the six PALmode-only instructions become legal: `HW_MFPR` (19_16), `HW_LD` (1B_16), `HW_MTPR` (1D_16), `HW_REI` (1E_16), `HW_ST` (1F_16), and the reserved `PAL_1C` slot (unused on Larke). PALcode is a Halcyon-authored image resident in the Sunrise boot ROM and copied to a locked RAM region at reset; the full boot flow is in the **HSF "Sunrise" Boot ROM & System Software Specification**.

### 8.1 PAL_BASE and hardware entry points

The PALcode base is established by writing the **PAL_BASE** IPR during Sunrise init and then setting the **PAL_LOCK** bit in the CPU control IPR; once locked, further writes to PAL_BASE are ignored until the next hardware reset. This boot-lock is the mechanism that prevents a title from re-vectoring privileged code. Hardware dispatches to fixed **64-byte-spaced** entry offsets from PAL_BASE:

| Offset | Entry | Cause |
|--------|-------|-------|
| `0x0000` | RESET | cold/warm reset |
| `0x0040` | MCHK | machine check (bus/parity) |
| `0x0080` | ARITH | integer/FP arithmetic trap (`/V`, IEEE) |
| `0x00C0` | INTERRUPT | external interrupt, IPL-gated |
| `0x0100` | DTB_MISS | D-stream translation miss |
| `0x0140` | ITB_MISS | I-stream translation miss |
| `0x0180` | UNALIGN | unaligned `LDx`/`STx` |
| `0x01C0` | OPCDEC | reserved/illegal opcode |
| `0x0200` | FEN | FP disabled while FEN=0 |
| `0x0240` | CALL_PAL | `CALL_PAL` dispatch base |

Each 64-byte slot holds the entry prologue; longer handlers branch out to the PAL body. The FEN (floating enable) entry lets a title that uses no FP avoid saving F0–F31 on context switch — Fbox is left disabled and first FP use traps here for lazy enable.

### 8.2 CALL_PAL functions

`CALL_PAL` (opcode 00_16) with a 26-bit function; bit 7 distinguishes unprivileged (clear) from privileged (set). Unprivileged, callable from title code:

| Func | Name | Effect |
|------|------|--------|
| `0x00` | HALT_U | trap to monitor (dev only) |
| `0x80` | BPT | breakpoint |
| `0x81` | BUGCHK | fatal bug report |
| `0x83` | CALLSYS | HABI-1 syscall gate |
| `0x86` | IMB | I-stream memory barrier |
| `0x87` | MB | memory barrier (drain write buffer) |
| `0x9E` | RDUNIQUE | read thread-unique value |
| `0x9F` | WRUNIQUE | write thread-unique value |
| `0xAA` | GENTRAP | software-generated trap |
| `0xAE` | SQRT_CPL | FP square-root completion |

Privileged (kernel/PALmode callers only): `HALT` (0x00), `DRAINA` (0x02, drain aborts/FP pipe), `SWPCTX` (0x30, switch process context), `SWPIPL` (0x35, set interrupt level), `RD_PS`/`WR_PS` (0x36/0x37), `TBI` (0x33, TB invalidate), `RTI` (0x3F). `CALLSYS` (0x83) is the frozen HABI-1 entry: its argument-in-registers convention and gate numbering are the exact contract that Gen 6's back-compat trap window and Gen 7's three-image compat stack re-vector — a 1991 `CALLSYS` still resolves correctly on 2006 Goshawk silicon.

### 8.3 Internal processor registers

IPRs are read/written only in PALmode via `HW_MFPR`/`HW_MTPR`. The Larke set includes: `PAL_BASE`, `CPU_CTL` (holds PAL_LOCK), `EXC_ADDR` (faulting PC), `EXC_SUM` (arithmetic trap summary), `PS` (processor status: current IPL, mode), `IPL`, `ASN` (address-space number), `TB_TAG`/`TB_PTE` (TB fill), `ICCSR` (I-cache/branch control), `RPCC` cell (via the base-ISA `RPCC` instruction, opcode 18_16 func C000), and the interrupt-source register `HIER` decoding the four Astra interrupt lines: KF1 vertical-blank, Sanderling sample-done, HPort/1 pad, and the 1 kHz interval timer. At 66 MHz one `RPCC` count is ~15.15 ns; the counter is 32-bit in the low word with a PAL-maintained high word.

---

## 9. Exceptions and interrupts

Traps are precise for arithmetic and memory faults on the base integer/FP set; the reported `EXC_ADDR` is the faulting instruction. Larke has no imprecise-trap barrier requirement in native mode because it is in-order — `TRAPB` is accepted and treated as a no-op-plus-drain for source compatibility with EV4 code. Interrupts are level-gated by the current IPL in PS; the four Astra sources map to **IPL 4** (timer), **IPL 5** (HPort pad), **IPL 6** (Sanderling), **IPL 7** (KF1 vblank), with 7 highest. A title's frame loop typically runs at IPL 0 and takes vblank at IPL 7 to swap the KF1 display-list pointer parked in the nest. The interrupt entry (§8.1, `0x00C0`) reads `HIER`, dispatches, and returns via `HW_REI`.

Machine check (MCHK, `0x0040`) is raised on HBI/1 bus timeout or D-cache/nest parity error. Larke parity is **detect-only** on the caches (no ECC at this cost point); the MCHK handler logs `EXC_SUM` and, for a title, resets to the Sunrise menu rather than attempting recovery.

---

## 10. Programming notes and cross-references

- **Fill the FP shadow.** With one Fbox pipe, FP-heavy inner loops bottleneck at one op/cycle; move fixed-point work to `GXMULLW`/`GXMACW` where Q15 precision suffices. The geometry patterns are worked in the **Astra Developer SDK & Programming Guide**.
- **Batch multiplies.** Never interleave `MULQ` and GX in the same loop body — they serialize on the shared array. The pairing loss is quantified in the **Astra & Corona Consolidated Errata Sheet** (entry LK-11).
- **Barrier your MMIO.** Bracket KF1 and Sanderling register writes with `CALL_PAL MB`; the write-through D-cache plus 4-entry buffer will otherwise reorder them relative to a following load. Register layouts are in the **Astra Memory Map & MMIO Register Reference**.
- **Keep the nest for KF1.** The 2 KB nest is display-list working store, not a general cache; do not alias it cached (errata LK-03).
- **ISA is frozen here.** The integer/FP subset and the GX opcode assignments in §6 are inherited unchanged by Sparrow, Osprey, and Goshawk. Additive-only extension is a covenant; consult the **Alpha AXP Console Subset & GX SIMD Extension Reference** before assuming any opcode beyond this manual, and the **HMS-5164 "Sparrow" Programmer's Reference Manual** for the GX2 widening.

For whole-system context — HBI/1 timing, UMA arbitration between Larke and KF1, and the boot handoff — see the **Halcyon Astra Hardware Architecture Overview**.

---

*HES-PRM-1064 · Rev G4.3 · © Halcyon Microsystems, Inc. · Halcyon Entertainment Systems, Nashua NH · Distribution: internal + licensed Astra developers under NDA. The errata sheet is the product.*
