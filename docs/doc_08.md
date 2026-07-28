# HMS-7364 "Goshawk" Programmer's Reference Manual

**Halcyon Microsystems, Inc. — Halcyon Entertainment Systems**
**Part HMS-7364D-1400 · Zenith (Polaris) platform · Seventh Generation**
**Manifest #8 · HSF "Gloaming" v4.x · HABI-2 · HBI/4**
**Document class: CPU Programmer's Reference Manual. Errata sheet #35 is the product.**

---

## 1. Introduction and Scope

The HMS-7364 "Goshawk" is the central processor of the Halcyon **Zenith** console. It is a
21364/EV7-class implementation of the DEC Alpha AXP architecture, cost-reduced and extended
for the living-room price point under the perpetual console-only ISA license. Goshawk is the
first and only multi-core part in the Halcyon line: **two Goshawk cores** occupy a single
0.13 µm die (~152 M transistors of logic, ~397 mm²) at **1.4 GHz**, tied together and to the
rest of the machine by an **on-die router** and paired **on-die memory controllers** — EV7's
headline feature, carried into the console verbatim.

This manual specifies the programmer-visible state and behavior of one Goshawk core: the
register files, the pipeline and its timing, the base Alpha AXP integer/FP instruction subset,
the additive **GX4 SIMD** opcodes (FMA and 4×4 matrix transform), the **RBox** cache-coherency
window shared with the Kingfisher-4 GPU, the on-die memory-controller/router programming model,
the **PALcode** entry points, and the backward-compatibility trap machinery that lets Zenith run
Gen4/Gen5/Gen6 titles.

Goshawk is Alpha-accurate at the ISA level. A user-mode integer or floating-point binary
compiled for the 1991 **HMS-1064 "Larke"** is a legal Goshawk program; only I/O, timing, and the
SIMD ceiling differ. Everything in this manual that is not marked *(console deviation)* or *GX*
behaves exactly as documented for stock Alpha AXP.

### 1.1 Lineage carried forward

Goshawk inherits its execution core from the Gen6 **HMS-6264 "Osprey"** (out-of-order, 4-wide,
register-renamed, tournament predictor) and its ISA spine unbroken from **Larke → Sparrow →
Osprey → Goshawk**:

- **Base ISA** — identical Alpha integer/FP instructions and PALcode privilege model across all
  four cores. Only microarchitecture (in-order → OoO → dual-core) and the GX ceiling change.
- **GX SIMD is additive** — GX (Larke, integer MAC) → GX2 (Sparrow, 64-bit) → GX3 (Osprey,
  128-bit FP) → **GX4 (Goshawk, +FMA +matrix)**. Every earlier GX opcode decodes and executes
  unchanged on the Goshawk GX4 unit.
- **Scratchpad thread** — the fixed-window on-die scratchpad ("nest" 2 KB → 16 KB, "aerie" 32 KB
  → **64 KB per core**) persists in its architectural role for tight display/audio/DMA loops.
- **HABI ABI** — HABI-1 (Gen4/5) is a strict subset of HABI-2 (Gen6/7); syscall gate numbers,
  register conventions, and struct layouts are frozen and honored via the three-image compat
  stack (§10).

---

## 2. Programming Model and Register State

Goshawk implements the full Alpha AXP architectural register state per core. There are no
condition-code registers and no register windows; comparison results and carries are materialized
into general registers.

### 2.1 Integer register file

Thirty-one 64-bit integer registers **R0–R30** plus **R31**, which reads as zero and discards
writes. Register conventions under HABI-2 (superset of HABI-1, frozen):

| Register | HABI role |
|----|----|
| R0 | integer return value / syscall return |
| R1–R8 | temporaries (caller-saved) |
| R9–R14 | saved (callee-saved) |
| R15 (FP) | frame pointer |
| R16–R21 | argument registers a0–a5 |
| R22–R25 | temporaries |
| R26 (RA) | return address |
| R27 (PV) | procedure value / gp base |
| R28 (AT) | assembler temporary / PALcode scratch |
| R29 (GP) | global pointer |
| R30 (SP) | stack pointer |
| R31 | read-zero, write-sink |

The HABI-1 subset (Gen4/5) uses the identical assignment for R0/R16–R21/R26/R30; Goshawk PALcode
honors those roles when a trapped legacy title issues a HABI-1 syscall gate.

### 2.2 Floating-point register file

Thirty-one 64-bit FP registers **F0–F30** plus **F31** (read-zero). Goshawk supports IEEE
S_floating (single) and T_floating (double) natively; VAX F/G formats are supported for legacy
completeness but are not used by the console runtime. F0/F1 return FP results; F2–F9 are
callee-saved; F10–F30 are temporaries/arguments per HABI-2.

The **FPCR** (Floating-Point Control Register) holds the dynamic rounding mode (bits 59:58:
0=chopped, 1=minus-∞, 2=normal/nearest, 3=plus-∞), the trap-disable and status bits (INV, DZE,
OVF, UNF, INE, IOV), and the **DNZ** (denormal-to-zero) and **DNOD** controls. FPCR is read/written
via `MT_FPCR`/`MF_FPCR` (opcode 0x17 functions). GX4 vector FP ops honor FPCR rounding but **flush
denormals to zero unconditionally** regardless of DNZ *(console deviation — game math never needs
gradual underflow, and the flush saves a pipe stage)*.

### 2.3 Special and internal state

- **PC** — 64-bit; instructions are fixed 32-bit and longword-aligned (PC<1:0> = 0).
- **Lock flag / locked-physical-address register** — per core, for LDx_L/STx_C.
- **PS (Processor Status)** — CM (current mode: kernel/user; Goshawk uses only these two of
  Alpha's four rings), IPL (interrupt priority level 0–31), SW bits.
- **IPRs (Internal Processor Registers)** — Cbox, Zbox (memory controller), Rbox (router), Mbox,
  and Ibox IPRs, accessed only in PALmode via `HW_MFPR`/`HW_MTPR` (§7, §8).
- **GX vector state** — see §5.

---

## 3. Pipeline and Instruction Timing

Goshawk's core is the Osprey out-of-order engine at a higher clock and with a shared L2. Front-end
and issue are unchanged from Gen6; the memory subsystem below L2 is new (on-die controller/router).

### 3.1 Stages

The integer pipeline is 7 stages nominal from fetch to retire, mirroring EV6/EV7:

0. **IF0/IF1** — fetch 4 instructions/cycle from the 64 KB, 2-way, virtually-indexed I-cache;
   line-predict the next fetch address.
1. **MAP** — register rename; up to 4 instructions map integer/FP architectural registers to the
   80-entry physical pool (integer) and 72-entry FP pool.
2. **ISS (Queue)** — instructions wait in the 20-entry integer queue and 15-entry FP queue; issue
   is out-of-order, oldest-ready-first, up to 4 int + 2 FP per cycle.
3. **RF** — read the physical register file (two clustered integer copies, U0/L0 and U1/L1, for
   fan-out; a cross-cluster result costs +1 cycle).
4. **EX** — execute in the two integer clusters (each: one arithmetic/logic + one address/branch
   pipe) and the two FP pipes (add-class, mul-class).
5. **MEM** — dual-ported 64 KB D-cache access (2 loads or 1 load + 1 store per cycle).
6. **RETIRE** — in-order retirement from the reorder buffer; up to 8 instructions retire/cycle.

Branch prediction is EV6's **local/global tournament predictor** (a 2-bit local history table
indexed by a per-branch history, a global path-history table, and a choice predictor selecting
between them), carried unchanged from Osprey. A correctly predicted branch is zero-bubble; a
mispredict costs **7 cycles** minimum (full front-end refill).

### 3.2 Representative latencies (result-to-use, cycles at 1.4 GHz)

| Class | Latency | Throughput |
|----|----|----|
| Integer add/logic/shift (ADDQ, BIS, SLL, CMOVxx) | 1 | 4/cyc |
| Integer multiply (MULQ / UMULH) | 7 | 1 per 4 cyc |
| CTPOP/CTLZ/CTTZ (CIX) | 3 | 1/cyc |
| Load hit, D-cache | 3 | 2/cyc |
| Load hit, shared L2 (1.75 MB) | 12 | pipelined |
| Load miss → on-die memory controller | ~130 | — |
| FP add/mul (ADDT/MULT) | 4 | 1/cyc each pipe |
| FP divide (DIVT, double) | 22 (not pipelined) | — |
| FP sqrt (SQRTT, double) | 30 (not pipelined) | — |
| GX4 packed FMA (VFMA) | 4 | 1/cyc |
| GX4 4×4 matrix transform (VMTX4) | 8 | 1 per 2 cyc |

Load-use latency across the shared L2 is the same for both cores; L2 arbitration between cores is
round-robin at the Cbox with no starvation. An L2 miss is satisfied by the local on-die memory
controller (Zbox) or, for RBox-coherent lines held by the GPU or the sibling core, by a coherence
transaction over the on-die router (§6, §8).

---

## 4. Base Instruction Subset (Alpha AXP)

Goshawk implements the console subset of Alpha AXP: all base integer and FP operate, memory,
branch, and PALcode formats, plus the **BWX** (byte/word extension), **CIX** (count extension),
and **FIX** (FP↔int move) instruction groups. The **MVI** motion-video group of stock Alpha is
*not* implemented; its intended role is served by the richer GX SIMD unit (§5).

### 4.1 Instruction formats

Alpha's five fixed 32-bit formats are used unchanged:

```
 PALcode:   [ opcode:6 | palfn:26 ]
 Branch:    [ opcode:6 | Ra:5 | disp:21 ]
 Memory:    [ opcode:6 | Ra:5 | Rb:5 | disp:16 ]
 Operate:   [ opcode:6 | Ra:5 | Rb:5 | SBZ:3 | 0 | func:7 | Rc:5 ]   (reg form)
            [ opcode:6 | Ra:5 | lit:8       | 1 | func:7 | Rc:5 ]   (literal form)
 FP-Operate:[ opcode:6 | Fa:5 | Fb:5 | func:11 | Fc:5 ]
```

### 4.2 Integer operate (opcode 0x10–0x13)

`ADDL, ADDQ, SUBL, SUBQ, S4ADDL, S8ADDL, S4ADDQ, S8ADDQ, S4SUBx, S8SUBx` (arithmetic and scaled
add for array indexing); `CMPEQ, CMPLT, CMPLE, CMPULT, CMPULE` (compare-to-register, result 0/1);
`AND, BIS, XOR, BIC, ORNOT, EQV` (logical); `SLL, SRL, SRA` (shift); `CMOVEQ, CMOVNE, CMOVLT,
CMOVLE, CMOVGT, CMOVGE, CMOVLBS, CMOVLBC` (conditional move — the Alpha idiom that avoids branches
in game inner loops); `MULQ, MULL, UMULH` (multiply); `MSKxx, EXTxx, INSxx, ZAP, ZAPNOT` (byte
manipulation). The literal form supplies an 8-bit zero-extended immediate in the Rb position.

### 4.3 BWX, CIX, FIX (opcode 0x1C, 0x1A move-class)

- **BWX**: `LDBU, LDWU, STB, STW, SEXTB, SEXTW` — byte/word load-store and sign-extend, essential
  for 8/16-bit game data without the shift-and-mask sequences the original EV4 required.
- **CIX**: `CTPOP, CTLZ, CTTZ` — population count and leading/trailing zero count (bitmask and
  allocator code).
- **FIX**: `FTOIS, FTOIT, ITOFS, ITOFF, ITOFT` — register-to-register FP↔integer moves without a
  memory round-trip.

### 4.4 Memory and control

Loads/stores: `LDL, LDQ, STL, STQ` (longword/quadword), `LDA, LDAH` (address computation),
`LDL_L, LDQ_L, STL_C, STQ_C` (load-locked / store-conditional — the sole primitive for atomic
update and the basis of all dual-core synchronization, §6). Branches: `BR, BSR` (unconditional /
subroutine), `BEQ, BNE, BLT, BLE, BGT, BGE, BLBC, BLBS` (test Ra against zero), `JMP, JSR, RET,
JSR_COROUTINE` (opcode 0x1A, computed targets with a hint field for the return-address stack).

### 4.5 Memory barriers and pipeline control (opcode 0x18, MISC)

- **MB** — full memory barrier; orders all prior loads/stores before all subsequent ones, across
  cores and across the RBox coherence domain. Drains the memory system; ~65-cycle cost typical.
- **WMB** — write memory barrier; orders prior stores before subsequent stores only (cheaper).
- **TRAPB** — trap barrier; guarantees all prior arithmetic traps are reported before continuing.
- **EXCB** — exception barrier; orders TRAPB plus FPCR side effects.
- **FETCH / FETCH_M** — software prefetch hint (into D-cache / with modify intent).
- **RPCC** — read the per-core cycle counter (free-running at core clock).
- **RC / RS** — read-and-clear / read-and-set the per-core intr-flag (used by the scheduler).

MB/WMB semantics are unchanged from Osprey but now additionally order against the RBox window so
that a barrier is sufficient to publish CPU writes to GPU-visible coherent memory (§6.3).

### 4.6 Floating-point (opcode 0x14–0x17)

IEEE T/S arithmetic: `ADDT, SUBT, MULT, DIVT, SQRTT` and single-precision `ADDS, SUBS, MULS,
DIVS, SQRTS`; compares `CMPTEQ, CMPTLT, CMPTLE, CMPTUN`; conversions `CVTQT, CVTTQ, CVTTS, CVTST,
CVTQL, CVTLQ`; FP conditional moves `FCMOVEQ…FCMOVGE`; `CPYS, CPYSN, CPYSE` (copy sign, for
negate/abs). Trap qualifiers `/SU`, `/SUI`, `/SV` and rounding qualifiers `/C, /M, /D, /U` attach
to the mnemonic and select the func-field encoding, exactly as stock Alpha. The console runtime
compiles with `/SU` (software completion, underflow-to-zero) so that denormal results never trap
into PALcode on the game thread.

---

## 5. GX4 SIMD Unit *(console deviation)*

GX4 is the fourth generation of Halcyon's graphics/DSP SIMD extension. It is **additive**: the
Larke GX integer MAC ops, the Sparrow GX2 64-bit packed ops (which operate in the integer register
file), and the Osprey GX3 128-bit FP ops all decode and execute unchanged on Goshawk. GX4 adds two
capabilities the earlier units lacked: a fused multiply-add and a single-instruction 4×4 matrix
transform.

### 5.1 Vector register file

GX3 introduced, and GX4 retains, a dedicated **128-bit vector register file G0–G31** (G31 reads
zero). Each register holds one of: 16×int8, 8×int16, 4×int32, 8×FP16, or 4×FP32. GX2 code that
targets the *integer* register file continues to work via the legacy decode path; new code should
use G-registers. Vector state is saved/restored by PALcode on context switch (a 512-byte block)
and is lazily switched — the first GX instruction after a context switch takes a **GX-disabled
fault** that PALcode uses to swap the block in.

### 5.2 GX opcode encoding

GX instructions use the Alpha operate format on Halcyon-reserved opcodes **0x04–0x07** (reserved
in stock Alpha), with a 7-bit function field selecting the operation and element type:

```
 GX-Operate: [ opcode:6 (0x04–0x07) | Ga:5 | Gb:5 | ety:3 | 0 | func:7 | Gc:5 ]
             ety = element type (0=int8 1=int16 2=int32 4=fp16 5=fp32)
 GX-FMA:     [ 0x06 | Ga:5 | Gb:5 | ety:3 | 1 | func:7 | Gc:5 ]   Gc = Ga*Gb + Gc
```

### 5.3 Instruction summary

| Mnemonic | Operation | Notes |
|----|----|----|
| `VADD.ety`, `VSUB.ety` | packed add/subtract | saturating variants `VADDS/VSUBS` for int8/int16 |
| `VMUL.ety` | packed multiply | int and FP |
| `VMAC.ety` | packed multiply-accumulate | *the original GX op, carried from Larke* |
| **`VFMA.fpXX`** | **fused multiply-add**, single rounding | **new in GX4**; 4-cycle latency, 1/cyc |
| `VDOT4` | 4×16 fixed-point dot product | lighting; carried from GX2 geometry-assist |
| **`VMTX4`** | **4×4 matrix × 4-vector transform** | **new in GX4**; one G-reg matrix row-major in a 4-reg group, one vec; 8-cycle latency |
| `VMIN/VMAX.ety` | packed min/max | unsigned + signed |
| `VSHL/VSHR.ety` | packed shift | arithmetic/logical |
| `VPACK/VUNPACK` | narrow/widen lanes | int8↔int16↔int32, fp16↔fp32 |
| `VPERM` | lane permute by control reg | shuffle |
| `VCVT.fp16.fp32` | half↔single convert | framebuffer/geometry glue |

`VFMA` performs `Gc ← Ga × Gb + Gc` with a single IEEE rounding step (per FPCR rounding mode,
denormals flushed). It is the workhorse of Zenith vertex and audio-convolution code and doubles
the peak GX FP throughput relative to Osprey's separate `VMUL`/`VADD`. `VMTX4` reads a 4×4 matrix
from a register group `G(n)…G(n+3)` (one row per register, four FP32 lanes each) and transforms a
4-vector in `Gb`, writing the transformed 4-vector to `Gc` — the primitive the KF4 vertex feed and
the geometry-assist path consume. Peak GX4 FP32 throughput is 4 lanes × 2 (FMA) × 1.4 GHz =
**11.2 GFLOP/s per core**, 22.4 GFLOP/s across the die.

GX4 vector loads/stores use ordinary `LDQ/STQ` pairs or the wide `VLD/VST` (opcode 0x07) forms
that move a full 128-bit register to/from a 16-byte-aligned address, preferentially into the
**64 KB aerie scratchpad** for streaming display lists.

---

## 6. Dual-Core, RBox Coherency, and Memory Ordering *(console deviation)*

### 6.1 Topology

The die carries **two Goshawk cores** and one shared **1.75 MB, 7-way L2 (Scache)**, joined by the
on-die router. Each core has private 64 KB L1 I and D caches and a private 64 KB aerie scratchpad.
The two on-die memory controllers (Zbox 0/1) front the 256 MB GDDR array; the on-die router (Rbox)
is the coherence and transport fabric — HBI/4 is this router fabric rather than an external bus.

### 6.2 Coherence protocol

L1/L2 lines are kept coherent by a **MESI**-class protocol enforced at the Cbox and serialized by
the Rbox directory. The coherence domain spans: core 0 L1, core 1 L1, the shared L2, and the
**RBox coherency window** exposed to the Kingfisher-4 GPU (§6.3). A line is in one of Modified /
Exclusive / Shared / Invalid; the directory tracks owner and sharers. Cross-core producer/consumer
traffic that hits in L2 completes without a memory-controller access.

Atomicity is provided **only** by `LDx_L`/`STx_C`. A `STx_C` succeeds iff no other core, no GPU
RBox agent, and no interrupt has written the locked line since the `LDx_L`; on failure it returns
0 in Ra and the software loop retries. There is no test-and-set, no bus lock, and no atomic
read-modify-write opcode — all higher-level primitives (spinlocks, ticket locks, MCS locks,
lock-free queues in the HABI-2 threading library) are built from LL/SC.

### 6.3 The RBox coherency window

The Rbox exposes a physically-addressed window through which the KF4 GPU participates in the CPU
coherence domain. CPU stores into this window become visible to the GPU (and vice-versa) subject
to the memory-ordering rules below; an `MB` on the producing core is the publish point. This
window is what lets Zenith share L2-coherent memory between CPU and GPU (unified command/vertex
buffers) and is also the mechanism by which the compat stack **emulates the old UMA behavior** of
Gen4/Gen5 (where CPU and GPU drew into the same physical DRAM) — trapped legacy GPU accesses are
re-pointed into an RBox-coherent aperture so their ordering matches the original hardware.

### 6.4 Memory-ordering model

Alpha's memory model is **weakly ordered**: absent a barrier, loads and stores from one core may
be observed in any order by another core or by the GPU. The rules a Goshawk programmer must obey:

1. A single core always observes its **own** loads/stores in program order (self-consistency).
2. To publish data then a flag, the producer executes `store data; WMB; store flag`. The consumer
   executes `load flag; MB; load data` (or relies on the address dependency for the second load,
   which Alpha does **not** honor as an ordering guarantee — Alpha uniquely requires the explicit
   barrier even for dependent loads, so the `MB` is mandatory).
3. `MB` orders across cores **and** across the RBox window; it is the only barrier that publishes
   CPU writes to the GPU and drains GPU writes to the CPU.
4. `LDx_L/STx_C` regions are ordered with respect to each other but still require `MB` to order
   against surrounding ordinary accesses.

This is the same model Osprey documented; the sole Goshawk addition is that the barriers now
extend over the second core and the RBox/GPU domain rather than over an external HBI/3 bus.

---

## 7. PALcode Entry Points

PALcode ("Privileged Architecture Library") is the boot-locked, console-specific microcode-level
software layer that implements privileged operations, exception dispatch, TLB miss handling,
context switch, and the back-compat machinery. It runs in **PALmode** (I-stream from a physical,
untranslated, interrupt-disabled context with access to the HW_* instructions). PALcode is entered
by `CALL_PAL <function>` (opcode 0x00), by hardware exceptions/interrupts, and by reset.

### 7.1 Unprivileged CALL_PAL functions (HABI, honored across gens)

| Function | Purpose |
|----|----|
| `bpt` | breakpoint trap |
| `bugchk` | software crash/bug-check |
| `callsys` | **HABI syscall gate** — the frozen entry the back-compat stack keys on |
| `imb` | I-stream memory barrier (after self-modifying/JIT code — used by the compat HLE) |
| `rduniq` / `wruniq` | read/write the per-thread unique value (TLS base) |
| `gentrap` | generate a software trap with a code |
| `kingfisher` | *console egg* — poll the Down+Select+both-secondary combo latched at cold boot |

`callsys` is the single most important compatibility hook: HABI-1 gate numbers (Gen4/5) and
HABI-2 gate numbers (Gen6/7) are both dispatched here, HABI-1 numbers frozen forever.

### 7.2 Privileged CALL_PAL functions (kernel/PALmode only)

`halt`, `draina` (drain aborts), `swpctx` (swap process context — saves/restores integer, FP, and
the 512-byte GX vector block, and reloads the memory-controller/router page tables for the new
address space), `swpipl` (set IPL), `tbi` (TLB invalidate), `wrvptptr`, `rdps/wrps`,
`rdmces/wrmces` (machine-check error summary), `wrent` (set exception entry vectors), `swppal`
(**swap the active PALcode image** — the operation the three-image compat stack uses to enter
Noonlight/Daybreak/Sunrise personalities), and `whami` (**which-am-I** — returns 0 or 1, the core
number, so a single OS image can steer per-core init).

### 7.3 Exception vectoring

On an exception, PALcode is entered at a fixed offset from the **PAL_BASE** IPR with the trapping
PC, the exception summary, and the fault register saved to the PAL scratch registers. Vectors:
`DTBM_DOUBLE`, `DTB miss`, `ITB miss`, `unaligned`, `d-fault`, `arithmetic` (FP traps decoded via
the exception summary and FPCR), `interrupt`, `machine check`, and the console-specific
**compat-trap** vector (§10). PALcode resolves TLB misses from the software page tables, reflects
faults to the OS via `wrent`-installed handlers, and returns with `HW_REI`.

---

## 8. On-Die Memory Controller and Router Programming *(console deviation)*

Goshawk moves the memory controller and the system interconnect **on-die**, replacing the external
northbridge/HBI-bus arrangement of earlier gens (the subject of RFC-611). Programmer-visible state
lives in Zbox and Rbox IPRs, accessed only in PALmode via `HW_MTPR`/`HW_MFPR`.

### 8.1 Zbox (memory controller) IPRs

Two controllers, Zbox0/Zbox1, each fronting a half of the 256 MB GDDR array over a 256-bit path
(~22 GB/s aggregate). Key IPRs: `Zbox_DRAM_CFG` (timing: tRCD/tRP/tRAS/CAS, refresh interval),
`Zbox_MAP` (physical-address-to-controller/bank interleave — cache-line interleave across the two
controllers is the default for bandwidth), `Zbox_ERR` (single-bit-correct / double-bit-detect ECC
status), and `Zbox_MODE` (open/closed-page policy). PALcode programs these at reset from an SPD
image in the Gloaming boot flash; games never touch them.

### 8.2 Rbox (router) IPRs

The Rbox implements the on-die fabric that ties the two cores, the two Zboxes, the RBox coherency
window, and the external **HBI/3 bridge** (retained for legacy peripheral MMIO decode). IPRs:
`Rbox_ROUTE` (agent-to-port routing table), `Rbox_CFG` (arbitration/priority — GPU RBox traffic
vs. CPU vs. HBI/3 bridge), `Rbox_DIR` (coherence directory base/size), and `Rbox_LEGACY_DECODE`
(the window-base table that maps the preserved Gen4/Gen5 MMIO addresses — `0x1E00_0000` GPU/audio/
pad block, `0x1FC0_0000` ROM, `0x1F00_0000` nest alias, cartridge window `0x0800_0000` — down to
the HBI/3 bridge so that trapped legacy accesses decode correctly). The legacy low windows
(`0x0000_0000–0x1FFF_FFFF`) are preserved verbatim; high memory for the OoO cores lives above
`0x8000_0000`, as it did on Meridian.

---

## 9. Address Translation and Caches

Each core has a two-level TLB per stream (I and D), software-refilled by PALcode from the standard
Alpha three-level page-table tree rooted at the VPTPTR. Page size is 8 KB with granularity hints
(GH) for 64 KB / 512 KB / 4 MB super-pages, used by the OS to map the framebuffer and large game
heaps with few TLB entries. Page-table entries carry the usual Alpha protection (KRE/KWE/URE/UWE),
fault-on-execute/read/write (FOE/FOR/FOW) bits, and the address-space number (ASN) that lets
context switches avoid full TLB flushes.

Caches: private **64 KB I** (2-way, virtually indexed, physically tagged) and **64 KB D** (2-way,
dual-ported, write-back) per core; shared **1.75 MB, 7-way L2** with a 64-byte line. The D-cache
and L2 are inclusive up the shared level to simplify the directory. The **64 KB aerie scratchpad**
per core is a software-managed, non-coherent, fixed-window memory (mapped at a stable physical
alias) with its own prefetch-DMA engine — the direct descendant of Larke's 2 KB nest RAM and
Sparrow's 16 KB nest-2, and the preferred home for GX4 streaming vertex/audio buffers.

---

## 10. Backward-Compatibility Trap Machinery *(console deviation)*

Zenith runs Gen6, Gen5, and Gen4 titles. The CPU-side mechanism is the **three-image compat
stack** in Gloaming PALcode — a direct extension of Osprey's single **back-compat trap window**.

### 10.1 Compat images and selection

Gloaming bundles three swappable PALcode personalities: **Noonlight-compat** (Gen6), **Daybreak-
compat** (Gen5, "the compat runtime the Gen5 machine itself shipped"), and **Sunrise-in-a-box**
(Gen4). At title launch the menu OS identifies the medium (Halo-BD/DVD via triple-pickup sled, or a
trapped Talon cart image on HDD) and issues `CALL_PAL swppal` to install the matching image, then
`swpctx` into the legacy address space.

### 10.2 The trap window

The active compat image installs a **compat-trap vector** and arms the Rbox `Rbox_LEGACY_DECODE`
window. Two classes of event are caught:

1. **HABI-1 / legacy syscall gates** — a legacy title's `CALL_PAL callsys` with an old gate number
   traps to the compat vector, which either services it directly (frozen HABI-1 semantics) or
   re-vectors to a **High-Level Emulation (HLE)** handler in the menu OS.
2. **Legacy MMIO accesses** — a load/store into the preserved `0x1E00_0000`/`0x0800_0000`/etc.
   windows misses translation into a fault-on-access page; PALcode's compat vector decodes the
   address and HLE-emulates the original GPU/audio/pad register (mapping it onto KF4's in-silicon
   KF3/KF2/KF1 fixed-function fallbacks, the Plover/Sanderling-2 audio compat banks, and the RBox
   legacy-UMA aperture).

### 10.3 GX and timing carry-forward

Because GX opcodes are additive, a Gen4 title's GX MAC ops, a Gen5 title's GX2 packed ops, and a
Gen6 title's GX3 FP ops all execute **natively** on the GX4 unit — no emulation, only the ISA
guarantee. User-mode integer/FP code likewise runs natively; only I/O and cycle-exact timing are
mediated (the compat HLE paces legacy titles that depend on Gen4/5/6 wall-clock behavior).

### 10.4 Compat diagnostic — the Kingfisher egg

The `CALL_PAL kingfisher` function reports the cold-boot combo latch (Down + Select + both
secondary/shoulder buttons). The combo is preserved by every compat image, so booting a Gen4 title
on Zenith and entering the combo still draws the **Gen4** kingfisher and scrolls the seven
founders' initials. Service manual #45 uses a successful legacy-kingfisher draw as the canonical
"is the compat PALcode live?" test.

---

## 11. Programming Notes and Errata Pointers

- **Prefer CMOVxx and VFMA over branches** in inner loops; a mispredict is 7 cycles, a CMOV is 1.
- **Cross-cluster integer results cost +1 cycle**; the scheduler places dependent chains in one
  cluster when it can, but hand-scheduled GX/aerie DMA code should keep producer/consumer in the
  same cluster.
- **Denormals flush to zero** in both scalar FP (with `/SU` compilation) and unconditionally in
  GX4; do not rely on gradual underflow.
- **Every cross-core / CPU↔GPU publish needs an explicit barrier** — Alpha does not order even
  dependent loads. Use `WMB` on the producer, `MB` on the consumer; `MB` is the only barrier that
  reaches the RBox/GPU domain.
- **`whami` before touching per-core state**; the two cores share L2 and the memory controllers but
  have private L1, aerie, and IPRs.
- **`imb` after any self-modifying or JIT code**, including the compat HLE's trampolines.
- Dual-core coherency errata, RBox hazards, and compat-stack quirks are catalogued in the
  **Zenith Errata Sheet (Goshawk/KF4/Gloaming)**, manifest #35 — consult it before shipping. The
  errata sheet is the product.

---

*HMS-7364D-1400 "Goshawk" · Zenith (Polaris) · Halcyon Entertainment Systems · Manifest #8.*
*A kingfisher is etched on the die. Down + Select + both secondaries at cold boot.*
