# RFC-611: On-Die Memory Controller & Router Adoption for Goshawk

**Document type:** Internal RFC (Request for Comments)
**Generation:** G7 (Zenith / Polaris)
**Subsystem:** HMS-7364 "Goshawk" CPU · memory & interconnect fabric
**Status:** Proposed — soliciting comment from Architecture, Firmware (HSF Gloaming), GPU (KF4), and Back-Compat working groups
**Author:** Memory & Interconnect Architecture, HES
**Distribution:** HMS internal — engineering only

---

## Summary

This RFC proposes that the seventh-generation CPU, **HMS-7364 "Goshawk"** (21364/EV7-class), abandon the traditional off-die northbridge that has served the line since the fourth generation and instead adopt the EV7 template our ISA licensor already validated in the workstation/server space: **integrated memory controllers on the CPU die plus an on-die router**. The router — which this document names the **RBox**, consistent with the Goshawk PRM (Manifest #8) — becomes the root of the new **HBI/4** fabric. It ties the two Goshawk cores to each other, to the shared 1.75 MB L2, to the on-die GDDR controller, and — through a dedicated coherency window — to the **Kingfisher-4 (KF4 / HMS-V740)** GPU.

The proposal's load-bearing claim is that pulling the memory controller onto the die is the only way to feed a 1.4 GHz dual-core Alpha and a 6 Gpixel/s shader GPU from a shared **256 MB GDDR** pool at the **~22 GB/s** the Zenith spec (Manifest #4) commits to, while cutting the CPU-to-DRAM latency that an off-die controller imposes. The proposal's principal risk is back-compat: three generations of titles (Gen4/5/6) assume MMIO lives behind a bus that decodes their legacy address windows exactly. We resolve this by **retaining an external HBI/3 bridge** hung off the RBox as a legacy leaf, so the frozen `0x0000_0000–0x1FFF_FFFF` decode map survives untouched even though main memory has moved on-die.

We recommend **adopt**. The alternatives — an off-die northbridge on a widened HBI/3, or retreating to a single Goshawk core — are analyzed and rejected below.

---

## Motivation

### The northbridge has run out of road

Every Halcyon console from Astra (Vega, 1991) through Meridian (Antares, 2000) has placed the memory controller and the system-bus arbiter in a discrete companion chip — a northbridge — that sits between the CPU and DRAM and speaks the generation's HBI dialect. That topology scaled cleanly across three widenings:

- **HBI/1** (Gen4): 16-bit @ 33 MHz → 66 MB/s, feeding 2 MB into a UMA shared with KF1.
- **HBI/2** (Gen5): 32-bit @ 66 MHz → 264 MB/s, 4 MB main + 4 MB KF2 VRAM.
- **HBI/3** (Gen6): 128-bit split-transaction → 6.4 GB/s against 32 MB unified DDR, feeding the first out-of-order core (Osprey).

Each step kept the memory controller off-die and simply widened the bus and added split-transaction concurrency. For a single in-order or single OoO core the round-trip cost of leaving the die to reach the controller was tolerable — it was amortized against relatively modest bandwidth demand and hidden, in Gen6, behind the Osprey reorder window.

Goshawk breaks that arithmetic in three places at once:

1. **Two cores, not one.** Zenith ships **two Goshawk cores on one die** — the only multi-core part in the line's history. Two 4-wide OoO cores at **1.4 GHz** generate roughly 2.3× Osprey's memory pressure before the GPU is even counted. An off-die controller now becomes a shared serialization point that both cores queue behind.

2. **A coherent GPU.** KF4 is no longer a bus-master pulling from private VRAM over a side channel; the Zenith architecture (Manifest #4) commits KF4 to **coherent access to the unified 256 MB pool** so the CPU and GPU can share L2-coherent data. A northbridge that is not the coherence point cannot arbitrate this cleanly — coherence traffic would have to leave the die, hit the northbridge, and return.

3. **The bandwidth target.** The spec is **256-bit GDDR at ~22 GB/s**. Driving a 256-bit GDDR interface off-die means routing 256 data lines plus strobes and command from the CPU package to the northbridge package and *again* from the northbridge to the DRAM — doubling the high-speed I/O count, the board-routing burden, and the signal-integrity risk at GDDR clocks.

### What EV7 already proved

Our ISA licensor's 21364 (EV7) exists precisely to solve this: it folds the memory controllers onto the CPU die and adds an on-die router for glueless multi-processor scaling. We license the Alpha AXP ISA and the right to fabricate cut-down derivatives; the EV7 memory/router architecture is the natural template for the generation. Goshawk is EV7-class already in its core and its **1.75 MB 7-way on-die L2**; adopting EV7's integrated-controller/router topology is completing the template rather than inventing one.

The console twist is that where EV7's router glues CPU sockets to *each other*, ours glues two cores plus a GPU on a single die and terminates into a legacy peripheral bridge. That is a smaller, more contained routing problem than the server case — and it is the problem this RFC scopes.

---

## Detailed Proposal

### On-die memory controller

Integrate the GDDR memory controller onto the Goshawk die. The controller drives the **256-bit GDDR interface** directly to the **256 MB** device array, delivering the spec **~22 GB/s** of aggregate bandwidth. Both cores and the GPU reach DRAM through this single on-die controller; there is no external memory-controller chip in the Zenith BOM.

Expected wins over the off-die Gen6 arrangement:

- **Latency.** Removing the CPU→northbridge hop from the load-to-use path is the headline. On Meridian, an L2 miss pays the off-die HBI/3 crossing to reach the controller. On Goshawk the miss goes core → RBox → on-die controller → GDDR with no package boundary before the DRAM pins. We budget a **CPU-visible DRAM latency reduction on the order of 30–40%** versus a hypothetical off-die-controller Goshawk at the same GDDR timings; the exact figure is an Open Question pending gate-level RBox timing (below).
- **Bandwidth efficiency.** A single on-die controller can schedule GDDR banks against the combined CPU+GPU request stream with full visibility, raising sustained-vs-peak efficiency. We target **≥70% of the 22 GB/s peak sustained** under mixed CPU/GPU load, versus the ~55–60% an off-die controller typically realizes once the extra queueing hop is included.
- **Pin & board.** The 256-bit GDDR bus terminates at one package instead of crossing two. This is the single largest signal-integrity simplification in the design.

### On-die router (RBox) and the HBI/4 fabric

The **RBox** is the on-die router that becomes the root of **HBI/4**. Where HBI/1–HBI/3 were *board-level* buses connecting discrete chips, **HBI/4 is the on-die router fabric**: the physical interconnect lives inside the Goshawk die and the RBox arbitrates it. HBI/4 preserves HBI transaction *semantics* — address phase, byte-enable encoding, the MMIO decode map — exactly as the HBI family has since Gen4; only the medium (on-die crossbar vs. board trace) and the arbitration point (RBox vs. northbridge) change.

Proposed RBox port map:

- **Port 0 / Port 1 — Goshawk core 0, core 1.** Each core's L1 (64 KB I + 64 KB D) miss/coherence traffic enters here.
- **Port 2 — shared L2 (1.75 MB, 7-way).** The L2 is the coherence point for both cores; the RBox routes core misses to it and services fills.
- **Port 3 — on-die GDDR memory controller.** L2 misses and coherent GPU misses funnel here to the 256-bit GDDR pins.
- **Port 4 — RBox coherency window to KF4.** The GPU's coherent leg (below).
- **Port 5 — legacy leaf: the retained external HBI/3 bridge** carrying all peripheral MMIO (below).

Topology: a low-diameter crossbar. Every port reaches every other in a single router hop; there is no multi-hop mesh to traverse because this is a single-die, six-port problem, not a many-socket one. We estimate the RBox crossbar, its buffering, and the two integrated controller front-ends at **~8–11% of die logic area** — non-trivial against the ~152 M-transistor logic budget on 0.13 µm (~397 mm² die), but recovered by deleting the northbridge from the board and by the latency/bandwidth returns.

### RBox coherency window to KF4

The defining console-specific feature: the RBox exposes a **coherency window** through which **KF4 participates in the L2 coherence domain**. KF4 (HMS-V740: 8 shader pipes, FP framebuffer, shadow maps, 6 Gpixel/s, ~120 M tri/s) issues coherent reads and writes into the unified 256 MB GDDR pool over RBox Port 4. CPU-written data (vertex buffers, shader constants, command streams produced by the GX4-accelerated transform path) becomes visible to the GPU without an explicit flush-to-DRAM/invalidate dance, because the RBox tracks GPU lines against the L2 directory.

Design points:

- The GPU's coherent window is **directory-tracked at L2 granularity**, not fully symmetric MOESI with the CPUs — the GPU is a coherence *participant with a window*, not a third peer core. This bounds the directory cost.
- Producer/consumer handoff (CPU builds a display list into coherent memory, GPU consumes it) is the primary use; the Zenith SDK (Manifest #27) will document the coherent-buffer idiom against this window.
- The same coherency window is what the **three-image back-compat stack** uses to **emulate older UMA behavior** — Gen4/5 titles assumed CPU and GPU shared one memory with no explicit coherence management, and the RBox window lets Gloaming's compat layer reproduce that model faithfully (Manifest #37).

### GDDR interface

- **256 MB GDDR**, **256-bit** wide, on-die controller, **~22 GB/s** aggregate.
- Unified pool: CPU code/data, GPU framebuffer and textures, and audio (Plover-2 ARAM is separate 4 MB; streaming buffers may live in the pool) all draw from the 256 MB.
- The controller schedules banks against the combined CPU+GPU stream. Priority classes: GPU scanout (hard-real-time, highest), CPU demand miss, GPU texture/shader fetch, prefetch/writeback (lowest). The exact QoS knobs are firmware-tunable via Gloaming.

---

## Alternatives Considered

### Alternative A — Off-die northbridge on a widened HBI/3

Keep the Gen6 topology: a discrete northbridge chip holding the memory controller and bus arbiter, connected to Goshawk over an HBI/3-class link widened/clocked up to approach 22 GB/s, with the GPU hanging off the northbridge as in Meridian.

**Pros.** Maximum continuity — HBI/3 is a shipping, debugged split-transaction protocol; the back-compat MMIO decode already lives on exactly this bus, so *nothing* moves and the trap-window mechanics from Gen6 (Manifest #36) transfer with zero risk. Board bring-up is lower-risk because the northbridge is a known quantity.

**Cons — and why we reject it.**
1. **Latency.** Both cores pay the off-die crossing on every L2 miss, and now they *share* that crossing. For a dual-core 1.4 GHz part this is the dominant objection.
2. **Coherent GPU is awkward.** If the northbridge is the memory controller but the L2 (coherence point) is on the CPU die, the GPU's coherent access must cross to the CPU die for directory lookups and back to the northbridge for data — a two-package coherence loop. The clean RBox window is not achievable.
3. **256-bit GDDR routed twice.** CPU↔northbridge *and* northbridge↔GDDR both carry wide high-speed buses; the pin count and SI risk roughly double at GDDR clocks.
4. **We'd be re-solving a solved problem.** EV7 exists specifically to retire the off-die controller. Choosing A means declining the exact architecture our ISA license entitles us to.

Alternative A is the safe choice and the wrong one. Its one genuine advantage — untouched back-compat decode — we capture anyway by retaining an HBI/3 bridge as a *leaf* of the RBox (see Back-Compat Risk), getting continuity without paying A's latency and coherence penalties.

### Alternative B — Single Goshawk core

Ship one Goshawk core instead of two. A single core substantially relaxes the memory-system pressure and would make even an off-die controller (Alternative A) tolerable, shrinking die area and power.

**Pros.** Smaller die (well under 397 mm²), lower power and thermal load, simpler coherence (no core-to-core), lower cost, and it sidesteps the entire "do we need on-die MC" question because a single Osprey-derived core at 1.4 GHz is close to Meridian's proven envelope.

**Cons — and why we reject it.**
1. **It cedes the generational leap.** The seventh generation's competitive posture (see ADR-703, the Brightwater-driven build-vs-buy decision) rests on Zenith being decisively more capable than the Gen6 box and the commodity-x86 entrant. A single 1.4 GHz core is an incremental Meridian, not a new generation.
2. **The GPU still wants coherent bandwidth.** Even with one core, KF4's coherent access to a 22 GB/s pool argues for an on-die controller and RBox. Single-core doesn't remove the memory-architecture question; it only removes the second core's contribution to it.
3. **It wastes the EV7 template.** EV7's whole value proposition is glueless multi-core via the on-die router. Adopting the router but only ever hanging one core off it throws away the reason to adopt it.

Alternative B is a de-scoping fallback, not a design. We hold it in reserve as the schedule-risk escape hatch (if dual-core coherency validation slips catastrophically) but do not recommend it.

---

## Coherency Implications

Moving to two cores plus a windowed GPU makes Goshawk the first part in the line with real hardware coherence to reason about.

- **Coherence point.** The shared **1.75 MB 7-way L2** is the single coherence point. Both cores' L1 D-caches (64 KB each, write-through-vs-writeback policy is a PRM detail, Manifest #8) are kept coherent against L2 via the RBox; there is no L1-to-L1 direct coherence path, all cross-core visibility resolves at L2.
- **Directory scope.** The RBox maintains a directory sufficient to track (a) which core owns/shares a line and (b) whether the KF4 coherency window holds it. This is a bounded directory — two cores and one GPU window — not a general N-way scheme.
- **GPU as windowed participant.** As above, KF4 is a coherence participant through Port 4, tracked at L2-line granularity. It can read CPU-produced data coherently and write results the CPU will observe coherently, but it is not a symmetric third core; ordering guarantees for GPU writes are release-consistency-style and documented in the SDK.
- **Ordering & the HABI contract.** HABI-2 (the Gen6/7 superset) must specify the memory-ordering model the two cores present to software, since Gen4–Gen6 were effectively uniprocessor and never needed one. HABI-1 code (the frozen Gen4/5 subset) is single-threaded by construction and sees a sequential machine, so no HABI-1 guarantee is broken; the new ordering rules are additive in HABI-2, consistent with the ABI's subset/superset discipline.
- **Aerie scratchpad.** Each core keeps its **64 KB aerie** software-managed scratchpad. Aerie is explicitly *non-coherent* fixed-window memory (the nest→aerie thread has always been programmer-managed); it stays outside the coherence domain, and cross-core sharing must route through coherent L2, not aerie. This is called out to prevent engine code from assuming aerie visibility across cores.

---

## Back-Compat Risk

This is the proposal's sharpest edge. Zenith must run **Gen4, Gen5, and Gen6** titles via the **three-image compat stack** in Gloaming PALcode (Noonlight/Daybreak/Sunrise images selectable at boot). All three generations assume MMIO and legacy memory live behind an HBI bus that decodes their **original base addresses** — the frozen `0x0000_0000` RAM / `0x1F00_0000` nest-alias / `0x1FC0_0000` boot-ROM / `0x1E00_0000` MMIO windows of Gen4, preserved verbatim through Gen5 and Gen6, and the Gen6 high map above `0x8000_0000`.

The danger: if HBI/4 (on-die router) *replaces* the bus that used to decode those windows, then every trapped Gen4/5/6 MMIO access — the accesses the back-compat trap window re-vectors to HLE handlers — could land in the wrong place or fail to decode.

**Mitigation — retain the HBI/3 bridge as a legacy leaf.** We keep a real **external HBI/3 bridge** hung off RBox Port 5. All peripheral MMIO decode continues to happen on this retained HBI/3 bridge, using the *same decode map* it used on Meridian. Concretely:

- Trapped legacy MMIO addresses (Gen4/5 low windows, Gen6 windows) are routed by the RBox to Port 5 and decoded by the HBI/3 bridge exactly as before. The decode logic is *reused*, not reimplemented, minimizing the chance of a divergent map.
- The **back-compat trap window** mechanism from Osprey/Gen6 (PALcode catches HABI-1 syscalls and old MMIO addresses, re-vectors to emulation/HLE) is preserved. On Goshawk the re-vector target for a physical MMIO access is Port 5; the trap-window *contract* to software is unchanged.
- The **Kingfisher easter egg** (Down + Select + both secondary buttons) remains the canonical "is the compat PALcode live?" diagnostic. Because the legacy MMIO path (pad registers included) still decodes through the retained HBI/3 bridge, a Gen4 title booted on Zenith still reads the pad the way Sunrise expects and still draws the Gen4 kingfisher. This is a required acceptance test (below).
- **RBox legacy-UMA emulation.** Gen4/5 titles assume CPU and GPU share one uncoherent-but-unified memory. The RBox coherency window is used by the compat stack to reproduce that UMA behavior over the real GDDR pool (Manifest #37), so old titles see the memory model they were written against.

**Residual risk.** The one thing we cannot make identical is *timing*: legacy MMIO now sits two hops away (RBox → HBI/3 bridge) rather than being the native bus, and DRAM latency is different. Per the ISA-spine guarantee, user-mode integer/FP binaries are legal across gens and "only I/O and timing change" — so timing-sensitive legacy code is a known, accepted class of risk that the Gen7 Back-Compat Deep-Dive (Manifest #37) and the Zenith Errata Sheet (Manifest #35) must characterize. We flag any Gen6 title that busy-polls MMIO at Meridian bus cadence as a candidate for per-title HLE shims.

---

## Migration / Validation Plan

1. **RTL & pre-silicon.** Model the RBox six-port crossbar, the on-die GDDR controller, and the L2 directory in the cycle-accurate simulator. Validate coherence with a two-core litmus-test suite (message-passing, store-buffering, coherence-ordering cases) plus GPU-window producer/consumer tests.
2. **Latency/bandwidth characterization.** Measure simulated load-to-use DRAM latency and sustained mixed-load bandwidth against the ~22 GB/s target; confirm the ≥70% sustained-efficiency and 30–40% latency-reduction budgets or revise them before tape-out.
3. **Legacy decode conformance.** Run the retained HBI/3 bridge against the *Meridian* MMIO conformance vectors to prove bit-identical decode of the frozen legacy windows. Any divergence blocks tape-out.
4. **Back-compat matrix.** Boot the three-image compat stack under simulation and on first silicon: a representative Gen4 (Astra/Talon-cart), Gen5 (Corona/Halo-MO), and Gen6 (Meridian/DVD) title each. **Acceptance gate:** the Kingfisher egg renders correctly for a Gen4 title on Goshawk silicon — the canonical proof the compat PALcode and the legacy MMIO/pad path are live.
5. **First-silicon bring-up.** Validate GDDR training on the 256-bit interface, RBox port arbitration under thermal load, and KF4 coherent-window traffic against KF4 first silicon.
6. **Fallback readiness.** Keep Alternative B (single-core) as a documented de-scope path gated on a hard date: if dual-core coherency validation is not green by the pre-tape-out review, the program can drop to one core without re-architecting the RBox (the router simply idles Port 1).

---

## Open Questions

1. **RBox latency budget.** What is the true added latency of the RBox crossbar hop on a core→controller path, in gates and in nanoseconds at 1.4 GHz? The 30–40% net latency-reduction claim depends on this being small relative to the deleted off-die crossing.
2. **Directory cost for the GPU window.** How many directory bits per L2 line does tracking the KF4 coherency window actually cost, and does it fit the ~8–11% area estimate for the RBox complex?
3. **GDDR QoS under scanout pressure.** Can the on-die controller guarantee KF4 scanout deadlines at 6 Gpixel/s while both cores are demand-missing, without starving CPU forward progress? What are the firmware-tunable QoS defaults Gloaming should ship?
4. **Legacy timing shims.** Which specific shipped Gen6 titles busy-poll MMIO tightly enough that the extra RBox→HBI/3 hop changes behavior, and how many need per-title HLE shims versus a blanket timing-emulation mode?
5. **Aerie non-coherence footguns.** Do any carried-forward engine idioms (from the nest/aerie lineage) implicitly assume cross-core scratchpad visibility that the non-coherent aerie cannot provide? This needs an SDK audit before the Zenith Developer SDK (Manifest #27) freezes.
6. **Power/thermal of the integrated complex.** The on-die controller + RBox + shared L2 concentrate memory-system power on the CPU die at 0.13 µm; does the ~397 mm² die's thermal budget absorb it, or does it constrain the sustained 1.4 GHz operating point?

---

**Recommendation:** Adopt the on-die memory controller + RBox router (HBI/4) for Goshawk, with the retained external HBI/3 bridge as the legacy MMIO leaf. Reject the off-die northbridge (Alternative A) on latency and coherence grounds; hold single-core (Alternative B) as a schedule-risk fallback only. Proceed to RTL and the validation plan above; treat the Kingfisher-egg back-compat gate as a tape-out blocker.
