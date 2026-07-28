# Alpha AXP Console Subset & GX SIMD Extension Reference

**Halcyon Microsystems, Inc. — HES Architecture Group**
**Manifest #9 · Register-Reference / ISA Table · Cross-Generational (G4–G7)**
**Applies to:** HMS-1064 "Larke" · HMS-5164 "Sparrow" · HMS-6264 "Osprey" · HMS-7364 "Goshawk"
**Doc class:** Frozen-subset reference. Normative for all four cores. Where this doc and a per-core PRM disagree on the *base* subset, this doc wins; where they disagree on *microarchitectural* behavior (latency, issue rules), the PRM wins.

---

## 0. Purpose and relationship to the per-core PRMs

This is the anchor document for the frozen Alpha AXP subset Halcyon licensed from DEC in 1990 and for the additive **GX** SIMD extension group as it grows across four generations. It is deliberately cross-generational: the four CPU Programmer's Reference Manuals — *HMS-1064 "Larke" PRM* (G4), *HMS-5164 "Sparrow" PRM* (G5), *HMS-6264 "Osprey" PRM* (G6), and *HMS-7364 "Goshawk" PRM* (G7) — each describe one core's pipeline, timing, and errata in full. This document describes only what is **identical across all four**: the base instruction subset, the register model, the PALcode call-number map, and the GX opcode allocations that every later core inherits unchanged.

The governing rule, from the license covenant, is **additive-only**: a user-mode integer/FP/GX binary assembled for an earlier core is a legal binary on every later core. No base opcode is ever redefined; no GX opcode is ever recycled. A GX2 program from Corona (1996) runs bit-identically on Goshawk's GX4 unit (2006). Only I/O addresses and instruction timing change — see the *HABI-1 → HABI-2 ABI Reference & Migration Guide* for the ABI side of that guarantee and the *HBI Bus Family Protocol Reference* for the bus side.

---

## 1. Register model (all four cores)

Alpha-standard and frozen. No register windows; no rename architecture visible to software (Osprey/Goshawk rename physically but expose the same 31+31 architectural file).

| File | Count | Width | Notes |
|------|-------|-------|-------|
| Integer GPR | R0–R31 | 64-bit | R31 reads as zero, writes discarded. R26=RA (return), R27=PV, R28=AT (assembler temp), R29=GP, R30=SP by HABI-1 convention. |
| Floating GPR | F0–F31 | 64-bit | F31 reads as +0.0, writes discarded. IEEE T (double) and S (single) formats; VAX F/G retained in PALcode but **deleted from the console subset** (trap-to-PAL). |
| PC | — | 64-bit | Bits <1:0> always zero (4-byte aligned fetch). |
| GX vector view | V0–V31 | 64-bit (G4/G5), 128-bit (G6/G7) | **Aliased onto the FP file.** V*n* overlays F*n* on Larke/Sparrow; on Osprey/Goshawk V*n* overlays the F*n*/F*n*+1 pair as one 128-bit lane group. See §5.1. |
| GX status | GXSR | 32-bit | Saturation-sticky, MAC-overflow, and rounding-mode bits. Read/written via `MF_GXSR`/`MT_GXSR` (§5.6). Context-saved by PALcode `SWPCTX`. |

There is **no** separate SIMD register file. Aliasing GX onto the FP registers is the single most important cross-gen decision in this document: it means the existing PALcode `SWPCTX` context-switch path (call #0x30, §4) saves and restores GX state for free, and it is why GX2→GX3 could widen the datapath from 64 to 128 bits without adding architectural registers — the FP file was already 64-bit, and G6 simply defined the *pair* V*n*:V*n*+1 as the wide lane group.

---

## 2. Instruction formats

Fixed 32-bit encoding, little-endian, Alpha-standard five formats. Bits <31:26> are the primary opcode.

```
 31    26 25 21 20 16 15                                 0
+--------+-----+-----+-----------------------------------+
| opcode |  Ra |  Rb |            memory disp (16)        |  Memory
+--------+-----+-----+-----------------------------------+
| opcode |  Ra |          branch disp (21)               |  Branch
+--------+-----+-----+--------+-----------+-----+--------+
| opcode |  Ra |  Rb | sbz/lit| function  | rsv |   Rc   |  Operate (reg/lit)
+--------+-----+-----+--------+-----------+-----+--------+
| opcode |  Ra |  Rb |     function (11)   |     Rc       |  FP-operate
+--------+-----+-----------------------------------------+
| opcode |            PAL function (26)                  |  CALL_PAL
+--------+-----------------------------------------------+
```

GX instructions reuse the **Operate** and **FP-operate** layouts under two Halcyon-allocated primary opcodes (§5). This is why GX needs no new instruction format — the decoder path already existed on Larke.

---

## 3. Frozen base ISA subset

The console subset is stock Alpha AXP **minus** the workstation/server-only pieces DEC forbade Halcyon from shipping (the covenant), **minus** the VAX-float legacy, **plus** nothing at the base level (all Halcyon additions live in GX, §5). Every opcode below decodes identically on Larke, Sparrow, Osprey, and Goshawk.

### 3.1 Memory & branch (primary opcodes)

| Opc | Mnem | Format | Meaning | Present since |
|-----|------|--------|---------|---------------|
| 0x08 | LDA | Mem | Rc ← Rb + sext(disp) | G4 |
| 0x09 | LDAH | Mem | Rc ← Rb + (disp << 16) | G4 |
| 0x0A | LDBU | Mem | zero-ext byte load | **G6** (BWX; traps-to-PAL on G4/G5) |
| 0x0C | LDWU | Mem | zero-ext word load | **G6** (BWX) |
| 0x0D | STW | Mem | word store | **G6** (BWX) |
| 0x0E | STB | Mem | byte store | **G6** (BWX) |
| 0x28 | LDL | Mem | sign-ext longword load | G4 |
| 0x29 | LDQ | Mem | quadword load | G4 |
| 0x2A | LDL_L | Mem | load-locked longword | G4 |
| 0x2B | LDQ_L | Mem | load-locked quadword | G4 |
| 0x2C | STL | Mem | longword store | G4 |
| 0x2D | STQ | Mem | quadword store | G4 |
| 0x2E | STL_C | Mem | store-conditional longword | G4 |
| 0x2F | STQ_C | Mem | store-conditional quadword | G4 |
| 0x30 | BR | Branch | unconditional, Ra ← PC | G4 |
| 0x34 | BSR | Branch | branch-subroutine | G4 |
| 0x1A | JMP/JSR/RET/JSR_CO | Mem-fmt | indirect jumps (disp<15:14> selects) | G4 |
| 0x38 | BLBC | Branch | branch if low bit clear | G4 |
| 0x39 | BEQ | Branch | branch if Ra = 0 | G4 |
| 0x3A | BLT | Branch | branch if Ra < 0 | G4 |
| 0x3B | BLE | Branch | branch if Ra ≤ 0 | G4 |
| 0x3C | BLBS | Branch | branch if low bit set | G4 |
| 0x3D | BNE | Branch | branch if Ra ≠ 0 | G4 |
| 0x3E | BGE | Branch | branch if Ra ≥ 0 | G4 |
| 0x3F | BGT | Branch | branch if Ra > 0 | G4 |

**Byte/word memory (BWX, opcodes 0x0A–0x0E).** These are *not* in the Larke or Sparrow subset. On G4/G5 the primary opcodes 0x0A/0x0C/0x0D/0x0E are reserved and trap to PALcode, which emulates them (slowly) for forward-ported code. From Osprey forward they are native. Console code targeting the whole line must use the LDL/EXTBL/INSBL idiom for portable byte access; BWX is a G6+ fast path only. The *Astra & Corona Consolidated Errata Sheet* documents the exact PAL emulation cost.

### 3.2 Integer operate (opcode 0x10 INTA, 0x11 INTL, 0x12 INTS, 0x13 INTM)

Function field is bits <11:5>. All present since G4 unless noted.

| Opc.fn | Mnem | Meaning |
|--------|------|---------|
| 0x10.00 | ADDL | 32-bit add, sign-extended |
| 0x10.20 | ADDQ | 64-bit add |
| 0x10.09 | SUBL | 32-bit subtract |
| 0x10.29 | SUBQ | 64-bit subtract |
| 0x10.0F | CMPBGE | compare bytes, 8-bit mask to Rc |
| 0x10.2D | CMPEQ | compare equal |
| 0x10.4D | CMPLT | compare signed less-than |
| 0x10.1D | CMPULT | compare unsigned less-than |
| 0x11.00 | AND | bitwise and |
| 0x11.20 | BIS | bitwise or |
| 0x11.40 | XOR | bitwise xor |
| 0x11.08 | BIC | and-not |
| 0x11.14 | CMOVLBS | conditional move, low bit set |
| 0x11.16 | CMOVEQ | conditional move if Ra=0 |
| 0x12.30 | ZAP | byte-zap by mask |
| 0x12.31 | ZAPNOT | byte-keep by mask |
| 0x12.34 | SRL | shift right logical |
| 0x12.39 | SLL | shift left logical |
| 0x12.3C | SRA | shift right arithmetic |
| 0x12.06 | EXTBL | extract byte low |
| 0x12.16 | EXTWL | extract word low |
| 0x12.0B | INSBL | insert byte low |
| 0x13.00 | MULL | 32-bit multiply |
| 0x13.20 | MULQ | 64-bit multiply |
| 0x13.30 | UMULH | unsigned multiply, high 64 |

### 3.3 Floating operate (opcode 0x16 FLTI IEEE, 0x17 FLTL, 0x15 FLTV **deleted**)

VAX float (opcode 0x15 FLTV) is **removed from the console subset** — it decodes to a reserved-instruction trap on all four cores. Only IEEE S/T forms survive.

| Opc.fn | Mnem | Meaning |
|--------|------|---------|
| 0x16.080 | ADDS | IEEE single add |
| 0x16.0A0 | ADDT | IEEE double add |
| 0x16.081 | SUBS | single subtract |
| 0x16.0A1 | SUBT | double subtract |
| 0x16.082 | MULS | single multiply |
| 0x16.0A2 | MULT | double multiply |
| 0x16.083 | DIVS | single divide |
| 0x16.0A3 | DIVT | double divide |
| 0x16.0AB | CMPTLE | double compare ≤ |
| 0x17.020 | CPYS | copy sign |
| 0x17.021 | CPYSN | copy sign negated |
| 0x17.030 | CVTQL | convert quad→long |
| 0x17.0BC | CVTQT | convert quad→double |

### 3.4 Miscellaneous (opcode 0x18 MISC)

| Fn | Mnem | Meaning | Note |
|----|------|---------|------|
| 0x0000 | TRAPB | trap barrier | G4 |
| 0x4000 | MB | memory barrier | G4; **required** before/after RBox-shared writes on G7 (see Zenith SDK) |
| 0x4400 | WMB | write memory barrier | G4 |
| 0x8000 | FETCH | prefetch | hint; drives aerie DMA on G6/G7 |
| 0xC000 | RPCC | read cycle counter | per-core; on G7 returns core-tagged counter |
| 0xE000 | RC / RS | read-and-clear / -set intr flag | G4 |
| 0xF800 | WH64 | write-hint 64 (allocate, no fetch) | **G6+**; NOP on G4/G5 |

The MISC group is where the on-die scratchpad hooks live: `FETCH` on Osprey/Goshawk with a target inside the aerie window issues an explicit prefetch-DMA descriptor rather than a cache prefetch. The *Meridian Developer SDK* covers the aerie-prefetch idiom; the fixed scratchpad windows themselves are in §6.

---

## 4. PALcode call-number map (frozen, all cores)

`CALL_PAL` is primary opcode 0x00; the 26-bit field is the call number. Numbers <0x3F are privileged; ≥0x80 are unprivileged (callable from HABI-1 user code). This map is **frozen across all four consoles** so that the back-compat PALcode images (Sunrise-in-a-box, Daybreak-compat, the Gen7 three-image stack) present an identical syscall gate regardless of which console's title is running. See the *HABI-1 → HABI-2 ABI Reference* for the register-passing conventions and the *Gen7 Backward-Compatibility Deep-Dive* for how Gloaming multiplexes three PAL images against this one number space.

### 4.1 Privileged calls

| # | Name | Function |
|---|------|----------|
| 0x00 | HALT | stop the core, enter console monitor |
| 0x01 | CFLUSH | flush cache line by PA |
| 0x02 | DRAINA | drain aborts / pipeline |
| 0x08 | SWPPAL | swap active PAL image — the mechanism the compat stack uses to load Sunrise/Daybreak/Noonlight images (G6/G7 only; RES on G4/G5) |
| 0x10 | RDMCES | read machine-check error summary |
| 0x11 | WRMCES | write machine-check error summary |
| 0x2B | WRFEN | write FP/GX enable — bit 1 gates the GX unit |
| 0x30 | SWPCTX | swap process context (saves FP file → saves GX state, §1) |
| 0x31 | WRVAL | write system value |
| 0x32 | RDVAL | read system value |
| 0x33 | TBI | translation-buffer invalidate |
| 0x34 | WRENT | write exception entry address |
| 0x35 | SWPIPL | swap interrupt-priority level |
| 0x36 | RDPS | read processor status |
| 0x37 | WRKGP | write kernel global pointer |
| 0x38 | WRUSP | write user stack pointer |
| 0x3A | RDUSP | read user stack pointer |
| 0x3C | WHAMI | who-am-I — **returns 0 on G4/G5/single-core, 0 or 1 on G7** to name the Goshawk core |
| 0x3D | RETSYS | return from system call |
| 0x3E | WTINT | wait for interrupt |
| 0x3F | RTI | return from interrupt |

### 4.2 Unprivileged (HABI-1 user gate)

| # | Name | Function |
|---|------|----------|
| 0x80 | BPT | breakpoint |
| 0x81 | BUGCHK | bugcheck |
| 0x83 | CALLSYS | system-call gate — the single door into HES kernel services |
| 0x86 | IMB | I-stream memory barrier (self-modifying / display-list rewrite) |
| 0x92 | URTI | user return-from-trap |
| 0x9E | RDUNIQUE | read thread-unique value |
| 0x9F | WRUNIQUE | write thread-unique value |
| 0xAA | GXENA | **Halcyon extension** — enable GX from user mode (fast path around WRFEN); RES-trap on G4 pre-Sunrise-v1.4, native thereafter |
| 0xAB | GXSAVE | **Halcyon extension** — spill GXSR + live V-registers to a HABI-1 save area (used by the Kingfisher-egg diagnostic and by compat context saves) |
| 0xC0 | KFISHER | **Halcyon egg gate** — reads the boot pad latch; if Down+Select+both secondary buttons are held, returns the founder-initials string and triggers the kingfisher draw. Present and identically numbered on all four consoles; the compat layers preserve #0xC0 so a G4 title booted on Zenith still finds its egg. Service manuals use "does CALL_PAL 0xC0 respond?" as the canonical "is compat PAL live?" probe. |

---

## 5. The GX SIMD extension group

GX is Halcyon's console-only addition to Alpha — the one part of the ISA DEC never shipped. It begins on Larke as a pair of integer MAC ops and grows, additively, into a full vector unit. The four states are **GX** (G4), **GX2** (G5), **GX3** (G6), **GX4** (G7). Every opcode allocated in an earlier state keeps its exact encoding and semantics in every later state; each generation only *adds*.

### 5.1 Opcode allocation and the V-register aliasing

GX occupies two Halcyon-reserved primary opcodes left unassigned in stock Alpha:

- **0x1B — GXI** (GX-integer): Operate format, function in bits <11:5>, plus a 3-bit **element-width selector** in bits <4:2> that stock Alpha leaves SBZ.
- **0x1C — GXF** (GX-float/vector): FP-operate format, 11-bit function, source/dest are V-registers (FP-file aliased).

Element-width selector (GXI bits <4:2>), frozen from GX2 forward (GX/G4 supports only widths 001 and 010):

| sel | width | lanes in 64b | lanes in 128b (G6/G7) |
|-----|-------|--------------|------------------------|
| 000 | 8-bit | 8 | 16 |
| 001 | 16-bit | 4 | 8 |
| 010 | 32-bit | 2 | 4 |
| 011 | 64-bit | 1 | 2 |
| 100 | FP16 | — (G6+) | 8 |
| 101 | FP32 | — (G6+) | 4 |
| 110 | FP64 | — (G7) | 2 |
| 111 | reserved | trap | trap |

The 128-bit width on Osprey/Goshawk comes from fusing the V*n* : V*n*+1 register pair (§1). A GX2 instruction that names V4 as a 64-bit operand on Sparrow names the *same bits* on Osprey; the extra 64 bits (V5's overlay) are simply not read. That is the whole trick that makes GX2 binaries run on GX3 silicon unchanged.

### 5.2 GX — Fourth Generation (Larke, opcode 0x1B, integer only)

The seed. Two operations on the integer datapath, packed 16-bit, saturating. This is what the *HMS-1064 "Larke" PRM* calls "the GX MAC group" and what every later gen inherits as its floor.

| Opc.fn.sel | Mnem | Operation |
|------------|------|-----------|
| 0x1B.00.001 | GXMAC16 | Rc ← Rc + Σ(Ra.h[i] × Rb.h[i]), 4× signed 16-bit MAC into 64-bit accumulator |
| 0x1B.01.001 | GXADDS16 | packed 4×16-bit saturating add |
| 0x1B.02.001 | GXSUBS16 | packed 4×16-bit saturating subtract |
| 0x1B.03.001 | GXMULH16 | packed 4×16-bit multiply, keep high halves |

Larke runs these on the single integer pipe (recall it deletes EV4's second FP pipe to save area), so GXMAC16 is a 2-cycle-issue op on G4 — fine for the affine-quad and audio-mix inner loops it was built for. Widths other than 001 (16-bit) reserved-trap on Larke.

### 5.3 GX2 — Fifth Generation (Sparrow, adds full 64-bit integer SIMD + dot-product)

GX2 promotes the MAC pair into a real 64-bit SIMD unit. It keeps every G4 encoding and adds packed 8/16/32-bit integer ALU, the full-width MAC, and the fixed-point **4×16 dot-product for lighting** that feeds the geometry-assist path into HBI/2 (see the *Corona Developer SDK*, "GX2 vectorization").

New in GX2 (opcode 0x1B additions; sel per §5.1):

| Opc.fn | Mnem | Operation |
|--------|------|-----------|
| 0x1B.10 | GXADD | packed add, width = sel (8/16/32) |
| 0x1B.11 | GXSUB | packed subtract, width = sel |
| 0x1B.12 | GXADDSAT | packed saturating add |
| 0x1B.13 | GXSUBSAT | packed saturating subtract |
| 0x1B.18 | GXMIN | packed signed minimum |
| 0x1B.19 | GXMAX | packed signed maximum |
| 0x1B.1A | GXAVG | packed rounded average (blend/blit) |
| 0x1B.20 | GXMUL | packed multiply, low halves |
| 0x1B.24 | GXMACL | packed MAC into low, width = sel |
| 0x1B.28 | GXDOT4 | **4×16 fixed-point dot-product** → 1×32 scalar in Rc<31:0>; the lighting/geometry primitive |
| 0x1B.30 | GXPACK | pack two wider lanes → one narrower (sat) |
| 0x1B.31 | GXUNPKL | unpack low, widen |
| 0x1B.32 | GXUNPKH | unpack high, widen |
| 0x1B.38 | GXSHUF | lane shuffle by 8-bit imm in Rb<7:0> |

The GX2 unit shares the two integer pipes of the EV5-class Sparrow, so GXDOT4 retires in 3 cycles and can dual-issue with an integer address calc — the pattern the geometry-assist mode relies on to keep HBI/2 fed. The *Astra & Corona Consolidated Errata Sheet* notes the one GX2 edge case (GXSHUF with sel=011 and a same-register Ra/Rc reads pre-shuffle bits on early Sparrow steppings).

### 5.4 GX3 — Sixth Generation (Osprey, adds 128-bit + packed FP for T&L)

GX3 fuses the datapath to **128-bit** (V-register pairs, §5.1) and — the headline — adds **packed FP16/FP32 vector ops** so the Osprey can do transform-and-light in software alongside KF3's hardware "Talon-TL." All GX and GX2 encodings are retained; GX3 adds the FP forms under the GXF opcode 0x1C and widens the existing GXI ops to 128 bits automatically when sel names a 128-bit-legal width on Osprey.

New in GX3 (opcode 0x1C GXF, FP-operate format):

| Opc.fn | Mnem | Operation |
|--------|------|-----------|
| 0x1C.080 | GXFADD | packed FP add, width = sel (FP16/FP32) |
| 0x1C.081 | GXFSUB | packed FP subtract |
| 0x1C.082 | GXFMUL | packed FP multiply |
| 0x1C.088 | GXFMIN | packed FP minimum |
| 0x1C.089 | GXFMAX | packed FP maximum |
| 0x1C.090 | GXFDOT | packed FP dot-product (4×FP32 → scalar) |
| 0x1C.0A0 | GXFRCP | packed FP reciprocal estimate (12-bit) |
| 0x1C.0A1 | GXFRSQ | packed FP reciprocal-sqrt estimate |
| 0x1C.0B0 | GXCVTFI | packed convert FP↔int, width per sel |
| 0x1C.0C0 | GXFCMP | packed FP compare → lane mask |

GX3 also promotes GXMAC16 (still encoded 0x1B.00.001) to a 128-bit op on Osprey — the same instruction, now 8-wide — which is the load-bearing example of additive widening: no source change, no reassembly, 2× throughput. The *HMS-6264 "Osprey" PRM* documents GX3's interaction with register renaming (the V*n*:V*n*+1 pair renames as a unit) and the back-compat trap window's handling of GX2 code that reads a 64-bit V-register the renamer has widened.

### 5.5 GX4 — Seventh Generation (Goshawk, adds FMA + 4×4 matrix transform)

GX4 is the smallest additive step but the highest-value one for graphics: a true fused-multiply-add (single rounding) and a **single-instruction 4×4 matrix × 4-vector transform**, the operation every vertex pipeline is built on. Everything from GX/GX2/GX3 is retained. GX4 adds:

| Opc.fn | Mnem | Operation |
|--------|------|-----------|
| 0x1C.100 | GXFMA | packed FP fused multiply-add, Vc ← Va×Vb + Vc, single rounding, width = sel |
| 0x1C.101 | GXFMS | packed fused multiply-subtract |
| 0x1C.110 | GXMTX4 | **4×4 matrix transform**: Vc[4×FP32] ← M[4×4] × Va[4×FP32], matrix pre-loaded to V-register quad Vb:Vb+3 |
| 0x1C.114 | GXMTX4T | as GXMTX4 but transposed matrix (inverse-transpose normals) |
| 0x1C.120 | GXFMAC | fused MAC accumulate into GXSR-shadowed wide accumulator |

GXMTX4 reads a 4×4 FP32 matrix from four consecutive V-registers and produces a transformed 4-vector in one issue slot; on the dual-core Goshawk this is what feeds KF4's programmable vertex shaders over the RBox coherency window (both cores and the GPU see the same L2-coherent V-register spill area — see the *Zenith Developer SDK*, "RBox coherency," and *Kingfisher-4 Graphics Programming Guide*). Because Goshawk is the line's only multi-core part, GX4 state is per-core; the WHAMI call (#0x3C, §4.1) names the core, and a threaded transform kernel must `MB` (MISC 0x4000) around any RBox-shared V-spill, per the *Zenith Errata Sheet* coherency notes.

### 5.6 GX control ops (all gens where GX exists)

| Encoding | Mnem | Meaning |
|----------|------|---------|
| 0x1B.7C | MF_GXSR | Rc ← GXSR (read saturation/overflow sticky + rounding mode) |
| 0x1B.7D | MT_GXSR | GXSR ← Ra |
| 0x1B.7E | GXCLR | clear GXSR sticky bits |
| 0x1C.1F0 | GXNOP | canonical GX no-op (pipeline fence for GX issue) |

GXSR bit layout (frozen from GX2; GX/G4 defines only bits 0–3): <0> SAT (any lane saturated, sticky), <1> MOV (MAC overflow, sticky), <2> INV (invalid FP, GX3+), <3> INE (inexact, GX3+), <5:4> RM (rounding mode: 00 nearest, 01 zero, 10 +inf, 11 −inf), <8> WIDE (1 = 128-bit datapath active, read-only, reads 0 on G4/G5), <12> FMA (1 = GX4 present, read-only).

Software can therefore detect the GX generation at runtime purely from GXSR: `WIDE`=1 implies GX3 or GX4; `FMA`=1 implies GX4; both clear implies GX/GX2 (distinguish those two by probing whether a 32-bit-sel GXADD reserved-traps, which it does on Larke). This is the canonical CPUID-equivalent for the line and is used by the fat-binary loader described in the *HABI-1 → HABI-2 ABI Reference & Migration Guide*.

---

## 6. On-die scratchpad windows (the nest/aerie thread)

GX inner loops live in the fixed-window on-die scratchpad. The window is architecturally stable — same *role*, growing size — so display-list and audio-mix kernels carry technique forward across gens. Base addresses are console-specific (they follow each generation's memory map); the *architectural* contract is "a fixed physical window, cacheable-bypass, single-cycle from the GX unit."

| Gen | Core | Name | Size | Base window | Feed path |
|-----|------|------|------|-------------|-----------|
| G4 | Larke | nest | 2 KB | `0x1F00_0000` (nest-RAM alias) | CPU stores only |
| G5 | Sparrow | nest-2 | 16 KB | preserved low alias, grown | +DMA to/from KF2 |
| G6 | Osprey | aerie | 32 KB | in preserved low map; sw-managed | explicit prefetch-DMA via FETCH |
| G7 | Goshawk | aerie | 64 KB/core | per-core, RBox-visible | prefetch-DMA + RBox coherent GPU access |

The G4 base `0x1F00_0000` is the canonical nest-RAM alias; every later map preserves the low-window layout so that a trapped Gen4 access to `0x1F00_0000` on Osprey or Goshawk still decodes to *a* scratchpad (the compat layer remaps it into the current core's aerie). The *Astra Memory Map & MMIO Register Reference* fixes the G4 windows; the *Meridian* and *Zenith* memory-map/router references document how the legacy low windows survive under the high memory map and the on-die router respectively.

---

## 7. Cross-generational compatibility summary

The single normative claim of this document, restated for implementers:

1. **Base subset is identical G4→G7** (§3), with exactly two forward-only additions: BWX byte/word memory (G6+, §3.1) and WH64 (G6+, §3.4). Both reserved-trap on earlier cores and are PAL-emulable, so even they don't break a forward port — they only slow it.

2. **VAX float is deleted** (opcode 0x15) on all four cores. Any binary using it is not a legal console binary and reserved-traps everywhere.

3. **PALcode call numbers are frozen** (§4). The compat PALcode images (Sunrise-in-a-box on G5, the trap window on G6, the three-image stack on G7) all present this exact number space. #0xC0 (Kingfisher egg) and #0x83 (CALLSYS) in particular are load-bearing across every compat layer.

4. **GX is strictly additive** (§5): GX ⊂ GX2 ⊂ GX3 ⊂ GX4 as opcode sets. Runtime generation detection is via GXSR bits WIDE/FMA (§5.6). A GXMAC16 assembled for Larke in 1991 executes — 8-wide instead of 4-wide, but bit-compatible in its named lanes — on Goshawk in 2006.

5. **The V-register file is the FP file** (§1), which is why context-switch (SWPCTX, #0x30) saves GX state with no new machinery and why the 64→128-bit widening at G6 needed no new architectural registers.

For the per-core microarchitectural detail behind any row above — Larke's deleted FP pipe, Sparrow's Scache and geometry-assist issue rules, Osprey's renamer and trap window, Goshawk's dual-core RBox and on-die router — consult the four CPU PRMs (Manifest #5–#8). For the ABI and bus guarantees that make the "same binary, later silicon" promise hold at the I/O boundary, see the *HABI-1 → HABI-2 ABI Reference & Migration Guide* (#28) and the *HBI Bus Family Protocol Reference* (#29). For the historical argument that kept all of this on custom Alpha silicon rather than commodity x86 at the seventh generation, see *ADR-703*.

---

*End of Manifest #9. Normative for the frozen Alpha AXP console subset and the GX/GX2/GX3/GX4 opcode maps. Errata against this document route to the HES Architecture Group; silicon-specific deviations belong in the per-generation errata sheets (#33–#35), not here.*
