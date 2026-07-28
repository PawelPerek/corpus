# HMS-6264 "Osprey" Programmer's Reference Manual

**Part:** HMS-6264C-600 · **Core revision:** C-step · **Target platform:** Halcyon Meridian (codename Antares), 6th generation
**Document class:** CPU Programmer's Reference Manual · **Firmware baseline:** HSF "Noonlight" v3.1 · **ISA:** Alpha AXP (Halcyon console subset)
**Companion volumes:** *Halcyon Meridian Hardware Architecture Overview*; *Alpha AXP Console Subset & GX SIMD Extension Reference*; *Meridian Memory Map & MMIO Register Reference*; *HABI-1 → HABI-2 ABI Reference & Migration Guide*; *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*; *Meridian Errata Sheet (Osprey/KF3/Noonlight)*.

---

## 1. Introduction and Scope

Osprey (HMS-6264) is the sixth-generation Halcyon console CPU and the first out-of-order machine in the line. Where the fifth-generation HMS-5164 "Sparrow" was a quad-issue **in-order** EV5-class core (see the *HMS-5164 "Sparrow" Programmer's Reference Manual*), Osprey is a 21264/EV6-class four-wide superscalar with full register renaming, dynamic scheduling, speculative execution, and a tournament branch predictor. It runs at **600 MHz** on a 0.18 µm six-metal CMOS process, dissipates a 22.4 W typical / 31 W thermal-design envelope at the console's fixed 1.65 V core rail, and occupies ~185 mm² with **17.5 M logic transistors** (≈130 M including the on-die cache arrays).

This manual documents the programmer-visible microarchitecture: the pipeline, the rename/issue/retire machinery, the memory-ordering model as *actually implemented* by Osprey's load/store queues, the **GX3** 128-bit SIMD unit, the 32 KB software-managed **aerie** scratchpad, and — at length in §8 — the **back-compat trap window**, the PALcode-plus-hardware mechanism by which a Meridian runs Astra (Gen4) and Corona (Gen5) titles. The base Alpha integer/FP ISA and the additive GX opcode maps are specified separately in the *Alpha AXP Console Subset & GX SIMD Extension Reference* and are not repeated here except where microarchitectural behavior (latency, ordering, hazard) is the point.

Osprey is ISA-accurate Alpha. A user-mode integer or floating-point binary assembled for Larke in 1991 executes unmodified on Osprey silicon; only privileged behavior, I/O, and timing differ, and even those are papered over for whole old-console titles by the trap window. The rationale for taking the line out-of-order at this generation — area, power, and developer-effort tradeoffs against the Sparrow baseline — is argued in *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)*; this document assumes the decision and describes the result.

---

## 2. Register Model and Architected State

Osprey presents the standard Alpha architected state: **31 integer registers** R0–R30 (R31 reads as zero, writes discarded), **31 floating registers** F0–F30 (F31 the zero register), the 64-bit PC, the FPCR floating-point control register, and the PALcode-shadow bank of eight integer registers (R8–R15 aliases) available only in PAL mode. GX3 does **not** add an architected register file: the 128-bit vector operations read and write **pairs of adjacent F-registers** (F(2n):F(2n+1)) treated as a 128-bit lane group, preserving the EV5-era GX2 convention and keeping vector state inside the same context that the standard `MT`/`MF` PAL save/restore already covers. This is deliberate — see §6.

Underneath, Osprey renames onto **80 physical integer registers** and **72 physical floating registers**. The mapping tables (one per cluster, replicated; §4) track speculative producers; the 80-entry reorder buffer bounds the number of instructions that may be simultaneously in flight. There is no architecturally visible register window — HABI-1 and HABI-2 are register-window-free flat ABIs (the calling convention and syscall-gate numbering are frozen across the whole line; consult the *HABI-1 → HABI-2 ABI Reference & Migration Guide*), so renaming is entirely a microarchitectural affair invisible to correctly written code.

---

## 3. Pipeline Overview

Osprey is a **7-stage** integer machine (the FP path is longer; §5). The named stages are:

0. **Fetch (FE).** Line-and-way predicted fetch of a naturally-aligned 4-instruction (16-byte) block from the 64 KB I-cache.
1. **Slot/Rotate (SL).** Alignment, expansion of the 4 fetched instructions into slots, computation of the next-fetch address from the branch predictors.
2. **Map/Rename (MAP).** Register renaming; allocation of ROB, load-queue, and store-queue entries.
3. **Issue/Queue (IQ).** Insertion into the integer or FP issue queue; wakeup/select.
4. **Register Read (RR).** Physical register file read.
5. **Execute (EX).** ALU / AGU / FP execute (single-cycle integer common case).
6. **Writeback/Retire (WB).** Result forwarding, ROB completion, in-order commit.

Peak sustained rate is **four instructions per cycle** fetched, mapped, and retired; the two integer clusters plus the two FP pipes give an execution width sufficient to sustain that in favorable code. Minimum integer branch-mispredict penalty is **7 cycles**; a mispredict resteers fetch and squashes the shadow of in-flight instructions younger than the branch (§7).

---

## 4. Out-of-Order Execution

### 4.1 Fetch and the line/way predictor

The I-cache is **64 KB, 2-way set associative, virtually indexed / physically tagged**, 64-byte lines. To hit the 600 MHz cycle without a set-selection bubble, Osprey carries a **line/way predictor**: each I-cache line stores the predicted index+way of its own successor fetch, so the next fetch address is available in FE without waiting for branch resolution or even for the current line's tags. On a line-predictor miss the machine falls back to the tournament predictor's target and eats a 1-cycle re-fetch bubble; on a way mispredict it eats the tag-compare cycle. Warm loops therefore stream at one line per cycle with no branch overhead at all.

### 4.2 Rename

In MAP, each of the up-to-four instructions in the group is assigned a fresh physical destination register from the free list and has its logical sources looked up in the map table. Osprey renames the full 80/72 physical files; the **80-entry reorder buffer** is the retirement window and the hard ceiling on in-flight instructions. Rename also allocates the load-queue and store-queue slots (32 each; §4.5). If any resource — physical register, ROB entry, or memory-queue slot — is exhausted, MAP stalls the group and everything behind it; the front end is otherwise decoupled from execution by the issue queues.

### 4.3 Clusters and the issue queues

The integer execution core is split into **two clusters**, each with its own 80-entry copy of the integer physical register file and two functional pipes (an arithmetic/logical/shift pipe and an address-or-branch pipe; one cluster additionally hosts the integer multiplier, the other the population-count/GX-integer helper). Results produced in one cluster are visible to the same cluster in the **same cycle** but incur a **1-cycle cross-cluster bypass delay** reaching the other cluster's register file. The **20-entry integer issue queue** and **15-entry floating issue queue** hold decoded, renamed operations until their sources are ready; each cycle the queues perform wakeup (broadcast of completing physical tags) and select (oldest-ready-first, up to four integer + two FP issues). The scheduler is speculative and *aggressive*: it will issue a load-dependent consumer assuming the load hits L1, and **replay** the consumer if the load misses (a "load-hit-under-miss" replay costs the consumer a re-issue).

### 4.4 Retirement

Instructions retire **in program order** from the head of the ROB, up to eight per cycle (retirement bandwidth deliberately exceeds issue width so the ROB drains after mispredict recovery). Retirement is the only point at which architected state, stores, and exceptions become non-speculative. Precise exceptions are guaranteed: a faulting instruction is not allowed to retire, its younger shadow is squashed, and the trap is delivered against the exact architected PC. This precision is what makes the trap window of §8 tractable — a re-vectored HABI-1 syscall or a trapped legacy MMIO access is a precise, restartable event.

### 4.5 Loads, stores, and memory disambiguation

The **32-entry load queue** and **32-entry store queue** track all in-flight memory operations in program order. Loads execute out of order and speculatively; a load checks the store queue for an older store to the same address and, on a match with known data, **forwards** from the store queue (store-to-load forwarding, 2-cycle added latency versus an L1 hit). If an older store's address is not yet known, Osprey consults its **memory-dependence predictor** — a 1024-entry "stWait" table indexed by load PC — to decide whether to speculate past the ambiguous store or wait. A memory-order violation (a load that forwarded or read cache but should have taken a later-resolved older store's data) is caught at store execute, sets the offending load's stWait bit, squashes the load and its shadow, and re-fetches. Repeatedly-offending loads become conservatively serialized, so the mispredict is self-correcting and rare in steady state.

Stores commit to the L1 D-cache only at retirement, draining from the store queue through a **coalescing write buffer** (8 entries, 64-byte granular) that merges to full lines before pushing to L2 / HBI/3.

---

## 5. Floating-Point and GX3 SIMD

### 5.1 Scalar FP

The FP pipe is fully pipelined for add and multiply at **4-cycle latency, 1-cycle throughput**. FP divide and square-root are **not** pipelined (iterative: 15-cycle single-precision divide, 22-cycle double; 18/33 for sqrt) and occupy a dedicated non-blocking divider so surrounding FP work proceeds. FPCR rounding modes and the Alpha trap-disable qualifiers (`/SU`, `/SUI`, etc.) behave per the base ISA; imprecise FP traps are made precise by a barrier (`TRAPB`) or, on Osprey, by the FPCR "software-completion" convention that the *Alpha AXP Console Subset & GX SIMD Extension Reference* details.

### 5.2 GX3

GX3 is the Gen6 evolution of the SIMD lineage: **GX** (Larke, packed-16 integer MAC on the integer datapath) → **GX2** (Sparrow, 64-bit packed integer/dot-product) → **GX3** (Osprey, **128-bit**). Osprey fuses the two 64-bit FP datapaths into a **128-bit** vector lane, and — the headline Gen6 addition — extends the packed types to **floating point**: packed **FP16** (`8×16b`) and **FP32** (`4×32b`) vector add/multiply/multiply-accumulate, plus the fixed-point 4×16 dot-product carried forward from GX2 for lighting. The FP16 path targets transform-and-lighting feeds to the KF3 GPU's Talon-TL unit (see the *Kingfisher-3 (KF3) Graphics Programming Guide*): a vertex-transform inner loop issues one 128-bit FMA-style packed op per cycle and streams the result through the aerie scratchpad (§6) into HBI/3.

Opcodes are strictly **additive**: GX and GX2 encodings execute unchanged on Osprey's GX3 unit, so Corona-era GX2 vector kernels run at Osprey clock with no port. GX3 packed ops have **4-cycle latency / 1-cycle throughput** on the FP pipes; the packed-integer GX3 ops issue instead down the integer cluster helper pipe at **2-cycle latency**. GX3 vector operands, being F-register pairs, are renamed and disambiguated by exactly the same machinery as scalar FP — no special hazard rules, and a partial-lane write does **not** create a false dependence on the untouched half because the pair is renamed as a unit.

---

## 6. The Aerie Software-Managed Scratchpad

Osprey grows the on-die scratchpad thread — Larke's 2 KB "nest," Sparrow's 16 KB "nest-2" — into a **32 KB software-managed "aerie" cache**. Architecturally the aerie is a fixed-window, low-latency (**3-cycle load-use**) SRAM that is *not* part of the coherent cache hierarchy and is *not* snooped; software owns its contents explicitly. It is addressed through a reserved region of the low physical map (the exact base is fixed by the *Meridian Memory Map & MMIO Register Reference*, consistent with the nest-RAM alias window inherited from Gen4 so that scratchpad-resident engine idioms carry forward).

What Osprey adds over nest-2 is **explicit prefetch DMA**: a small descriptor engine (`AERIE_DMA`, 4 in-flight descriptors) copies between main DDR and the aerie asynchronously over HBI/3, decoupled from the core. The intended idiom — documented with worked examples in the *Meridian Developer SDK & Programming Guide* — is double-buffered display-list and audio-block streaming: the core computes on aerie buffer A while `AERIE_DMA` fills buffer B, flipping each frame. Because the aerie is non-coherent, software must fence DMA completion (poll the descriptor's done bit or take its completion interrupt) before consuming; there is no hardware ordering between an `AERIE_DMA` fill and ordinary loads except through that explicit synchronization. The aerie survives the trap window: Gen4/Gen5 titles that hit the old fixed nest window are serviced out of the aerie's low 2 KB / 16 KB sub-region (§8.4).

---

## 7. Branch Prediction

Osprey inherits EV6's **tournament (hybrid) predictor** and is the first Halcyon core with dynamic prediction at all — Sparrow used a static/backward-taken scheme. Three tables cooperate:

- **Local predictor.** A 1024-entry local-history table (10 bits of per-branch history each) indexes a 1024-entry, 3-bit-saturating-counter table. Excellent on branches with self-correlated, periodic behavior (loop counts, alternating flags).
- **Global predictor.** A 4096-entry table of 2-bit counters indexed by a 12-bit global path history. Excellent on branches correlated with recent control flow.
- **Choice predictor.** A 4096-entry table of 2-bit counters, indexed by the same global history, that learns *which* of local or global has lately been right for this path and selects between them per-prediction.

Direction prediction is backed by a **32-entry return-address stack** (call/return pairs) and, for indirect branches, the line/way predictor's stored target plus a small indirect-target cache. Measured on the Meridian launch title suite, the combined predictor sustains **~94–96%** direction accuracy; the dominant residual cost is indirect virtual-dispatch in C++ engine code. A mispredict is resolved at branch execute in EX, resteers FE the following cycle, and squashes the branch's shadow at retirement — the **7-cycle** minimum penalty of §3. Because prediction is speculative all the way through the memory system, a mispredicted path may have issued speculative loads; those are simply squashed and their load-queue slots reclaimed, and any prefetch traffic they generated is benign (non-binding).

`HINT`-style prediction hints and the Alpha branch-prediction bit in the displacement field are honored to seed cold entries; the SDK's compiler emits them for provably-biased branches.

---

## 8. The Back-Compat Trap Window

This is the mechanism on which Meridian's two-generation backward compatibility (Astra/Gen4 and Corona/Gen5) rests. It is a cooperation between **precise-exception hardware** (§4.4), **PALcode**, and the **legacy MMIO decode** preserved in the HBI/3 memory map. The system-level view — dual-pickup optical sled, KF3's in-silicon KF2/KF1 fallback pipelines, Kingfisher-egg validation — is the subject of the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*; this section documents only the **CPU-side** machinery a programmer or compat-PALcode author must understand.

### 8.1 What must be trapped

An Astra or Corona title is a real Alpha binary. Its **user-mode integer and FP instructions need no trapping** — they are ISA-identical and run natively at 600 MHz (§1). Three classes of behavior *do* diverge and must be intercepted:

1. **HABI-1 syscalls** — the old titles invoke Sunrise/Daybreak system services through the HABI-1 syscall gate. Those services do not exist natively on Noonlight; the calls must be re-vectored to high-level-emulation (HLE) handlers.
2. **Legacy MMIO accesses** — old titles poke GPU, audio, and pad registers at the Gen4/Gen5 physical windows (the `0x1E00_0000` MMIO region and friends). KF3/Plover are not KF1/KF2/Sanderling; those accesses must be caught and translated.
3. **Legacy timing and privileged assumptions** — direct PALcode entry, cache-management, and interrupt idioms that assume in-order EV4/EV5 behavior.

### 8.2 Trap-window address ranges and the decode preservation

The load-bearing design choice, inherited from the whole HBI bus family, is that Meridian's memory map **preserves the legacy low windows verbatim**: the entire `0x0000_0000–0x1FFF_FFFF` region keeps its Gen4/Gen5 semantics and base offsets, while the native OoO operating environment lives in **high memory above `0x8000_0000`** (per the *Meridian Memory Map & MMIO Register Reference* and the *HBI Bus Family Protocol Reference*). This is what lets a trapped old access *decode correctly*: the address a Corona title emits is exactly the address the compat layer expects to see.

Osprey provides a set of **trap-window range registers** — programmable `[base, mask, action]` triples, four for MMIO and two for the aerie/nest alias — in PAL-mode CSR space. When compat is armed (PALcode loads the appropriate image; §8.5), any load or store whose physical address falls in an armed window with `action = TRAP` raises a **precise Access-Control-Violation-class fault** at the offending instruction, delivered into PALcode. Because the fault is precise (§4.4), PAL sees the exact faulting PC, the access size, the direction (load/store), and the target address, and can emulate the access and restart at PC+4.

### 8.3 HLE re-vectoring flow

The trap-window PAL entry does the following on each intercepted event:

- **Syscall gate.** A HABI-1 `CALL_PAL` gate number is looked up in a re-vector table that maps the frozen HABI-1 gate to a Noonlight HLE service (HABI-1 is a strict subset of HABI-2; the gate numbers are frozen line-wide, so the mapping is static — see the *HABI-1 → HABI-2 ABI Reference & Migration Guide*). Register and struct conventions are honored unchanged; the HLE handler reads arguments from the same R16–R21 argument registers the old ABI used.
- **MMIO store.** The faulting address is decoded against a shadow register model. A write to a KF1 sprite or KF2 triangle register is translated into the equivalent KF3 fallback-pipeline command (KF3 retains KF2 and KF1 fixed-function pipes in silicon precisely for this); a write to a Sanderling/Sanderling-2 voice register is forwarded to Plover's compatibility microcode bank (see the *Plover / Plover-2 Programmable Audio DSP Manual*).
- **MMIO load.** The shadow model returns the value the old hardware would have — status bits, DMA-done flags, pad state — reconstructed from live KF3/Plover/HPort state.

PAL then advances the architected PC and returns; the title never observes that the access did not go to real Gen4/Gen5 silicon.

### 8.4 Interaction with the OoO core

Two subtleties bear on correctness and are called out in the *Meridian Errata Sheet (Osprey/KF3/Noonlight)*:

- **MMIO is non-speculative.** A load to an armed trap window must not commit side effects speculatively. Osprey marks armed-window physical pages **non-speculative / non-cacheable**: such loads are held at the head of the load queue and issued only when non-speculative (at or near retirement), so a mispredicted-path legacy MMIO poke never fires a spurious HLE event. This serialization is why compat-mode legacy I/O is slow relative to native — acceptable, since it emulates 66–264 MB/s-era buses.
- **Store ordering into the shadow model.** Old titles assume in-order store visibility to device registers. The trap-delivery point is retirement-ordered, so trapped stores reach the HLE model in exact program order regardless of Osprey's out-of-order execution — the OoO core is transparent to the emulated device precisely because interception happens on the precise, in-order retirement fault.

The **nest alias** trap window redirects the old fixed scratchpad address to the aerie's low sub-region (§6), so nest-resident Gen4/Gen5 display-list loops land in real low-latency SRAM rather than trapping per-access.

### 8.5 Arming and the Kingfisher diagnostic

Compat is armed by Noonlight loading the **Sunrise-in-a-box** (Gen4) or **Daybreak-compat** (Gen5) PALcode image and programming the trap-window range registers accordingly; the loader protocol is specified in the *HSF "Noonlight" Field-Updatable Firmware Specification*. The canonical "is the compat PALcode live?" check across the whole line is the **Kingfisher easter egg**: holding Down + Select + both secondary buttons at cold boot draws the kingfisher and scrolls the seven founders' initials. Under compat, the combo is passed through to the *old* console's egg, so a Gen4 title on a Meridian yields the Gen4 kingfisher — service and back-compat procedures use exactly this as the trap-window liveness test.

---

## 9. Memory Ordering Model

Osprey implements the **Alpha weak memory model** as seen by software; the OoO core does not strengthen it. Programmers must reason about ordering explicitly:

- **No implicit ordering** exists between accesses to different addresses across a processor's own program order as observed by *other* agents (GPU, DSP, DMA engines). Loads may be satisfied out of order; stores become globally visible in retirement order but with no guarantee of ordering relative to a *different* address's store unless fenced.
- **`MB` (memory barrier)** orders all prior loads and stores before all subsequent loads and stores, both locally and as observed across HBI/3 by the KF3 GPU, Plover DSP, and `AERIE_DMA`. On Osprey `MB` drains the store queue's committed entries through the write buffer to the HBI/3 ordering point and stalls younger memory ops until acknowledged — a fully-drained `MB` costs ~40–60 core cycles depending on outstanding traffic.
- **`WMB` (write memory barrier)** orders stores-before-stores only, and is the cheap fence for the common producer pattern (fill a buffer, then flip a ready flag the GPU polls): ~12–18 cycles since it need not stall loads.

Because Meridian is a **single-CPU** machine (multi-core arrives only with the dual-Goshawk Gen7 part; see the *HMS-7364 "Goshawk" Programmer's Reference Manual*), the hard multiprocessor cases are absent — but the GPU and DSP are full peer agents on the split-transaction **HBI/3** bus, so device-facing code must fence exactly as if against another processor. The **aerie is outside coherence entirely** (§6): DMA completion is the *only* ordering guarantee between an aerie fill and the core, and `MB` does **not** order aerie DMA — the descriptor done-bit does. This asymmetry is the single most common Meridian porting bug and is flagged in both the SDK and the errata sheet.

The L1 D-cache is **64 KB, 2-way, virtually indexed / physically tagged, write-back, 64-byte lines**, kept coherent with the 256 KB 8-way on-die L2 and with HBI/3 DMA by hardware snoop; software need not flush for DMA coherence *except* for the non-coherent aerie. Cache-block prefetch (`FETCH`, `FETCH_M`) hints are honored and feed the same fill machinery as demand misses.

---

## 10. Interrupts, Exceptions, and PALcode

Osprey delivers all exceptions **precisely** (§4.4): arithmetic traps (via software completion where imprecise-by-ISA), memory-management faults, I/O interrupts, and the trap-window faults of §8. On any trap the machine squashes younger in-flight instructions, drains to a clean architected boundary, and enters PALcode with the shadow register bank and interrupts disabled. The Alpha PAL privilege model is identical across all four Halcyon generations — only the PAL *image* differs, which is exactly what makes the three-image (Gen7) and two-image (Gen6) compat stacks possible.

Osprey adds console-specific PAL CSRs for the trap-window range registers (§8.2), the `AERIE_DMA` descriptor base, GX3 mode/rounding, and the line/way-predictor and stWait table flush controls (needed on context switch and on compat-image swap). Interrupt latency to first PAL instruction is deterministic at **≤ 9 cycles** from interrupt assertion because the retirement machinery guarantees a bounded drain.

---

## 11. Performance Notes for Compilers and Engine Authors

A brief, non-exhaustive set of Osprey-specific tuning facts; the *Meridian Developer SDK & Programming Guide* expands each:

- **Feed the 80-entry window.** Osprey extracts parallelism only as far as the ROB reaches. Software pipelining and loop unrolling that were mandatory on in-order Sparrow are now often counterproductive — they inflate register pressure against the 80/72 physical files and stall MAP. Prefer tight loops and let the scheduler find the parallelism.
- **Mind the cross-cluster hop.** A dependence chain that ping-pongs between the two integer clusters pays a 1-cycle bypass per hop; the compiler's cluster-assignment pass keeps tight recurrences within one cluster.
- **Trust the memory-dependence predictor.** Do not hand-serialize loads behind stores defensively; the stWait mechanism (§4.5) learns the real hazards and speculates correctly on the rest. Defensive `MB`s in hot code are a common, large performance loss.
- **Stream through the aerie, fence with the done-bit.** Double-buffer display lists and audio blocks through `AERIE_DMA`; never assume coherence, never fence aerie with `MB`.
- **Vectorize T&L with GX3 FP16.** Packed FP16 transform feeding Talon-TL is the intended KF3 geometry path; GX2 integer kernels still run, but FP16 GX3 doubles lane count for the same issue slot.

---

## 12. Part Identification and Revisions

The canonical base part is **HMS-6264C-600**: C-step Osprey, 600 MHz, 0.18 µm, on the launch Meridian mainboard. A later cost-reduced **0.15 µm shrink** (Meridian revision B) offers an **HMS-6264C2** SKU with a 733 MHz option; that frequency is held **off the compatibility specification** — the canonical timing base every compat title and every timing-sensitive engine targets remains **600 MHz**, and the trap-window and aerie latencies quoted throughout this manual are the 600 MHz figures. Code must never assume the 733 MHz part; query the PAL `IMPLVER`/revision CSR if frequency-dependent behavior is unavoidable.

For the die-level block placement, power/thermal tree, and DVD-sled interface, see the *Meridian Mainboard Textual Schematic & Board Description*. For silicon errata — OoO hazards, trap-window corner cases, the aerie-coherence footgun, and DVD region/firmware issues — the governing document is the *Meridian Errata Sheet (Osprey/KF3/Noonlight)*, and per company law, the errata sheet is the product.

---

*HMS-6264 "Osprey" is a Halcyon Microsystems console-only Alpha AXP derivative, fabricated under the DEC perpetual-ISA covenant. Not for workstation or server distribution. Kingfisher etched in metal-3, southwest quadrant.*
