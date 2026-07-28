# Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)

**Document class:** Tradeoff analysis (internal, Architecture) · **Manifest #42**
**Generations:** G5 (Corona/Rigel, HMS-5164 "Sparrow") → G6 (Meridian/Antares, HMS-6264 "Osprey") · cross-generational ⇄
**Author:** CPU Architecture, HES · **Circulated for:** Meridian core-select gate review
**Status:** Recommendation adopted. Retained for the Antares design record and for the *Engineering Retrospective: Fifteen Years on Alpha, 1991–2006* (Manifest #44).

---

## 1. The question on the table

Meridian's launch target is 2000. The one decision that gates everything else on the CPU side — floorplan, the process node we commit to, the power and thermal budget of the whole box, and roughly eighteen months of tooling spend — is whether the sixth-generation core stays **quad-issue in-order** in the Sparrow tradition or moves to a **register-renamed, out-of-order** machine in the EV6 mold. Every other CPU feature (GX3 width, the aerie scratchpad, the back-compat trap window) is largely orthogonal and can be bolted onto either substrate. The issue policy cannot. Once it is chosen it is welded into the pipeline, the scheduler, the verification plan, and the compiler team's next two years.

This document lays out the two candidate cores against each other on the four axes that actually decide it — silicon area, power, all-in program cost (including tooling and developer-facing cost), and delivered IPC on real console workloads — and makes a recommendation. Where a claim rests on a number, the number is stated. The numbers for the reference points are Sparrow-as-shipped (see the *HMS-5164 "Sparrow" Programmer's Reference Manual*, Manifest #6) and the Osprey feasibility silicon we have profiled in emulation and on the EV6-class bring-up board.

We are not designing in a vacuum. The line has done exactly one issue-policy jump before: **Larke → Sparrow**, dual-issue in-order (EV4-class, HMS-1064, 1.55 M transistors at 0.75 µm) to quad-issue in-order (EV5-class). That jump doubled issue width and added the on-die three-level cache without ever leaving in-order execution, and it is the reason Corona hit its frame budgets. The lesson from that jump — that width is cheap and useful only when the memory system and the scheduler can feed it — is the thread running through this whole analysis.

## 2. The two candidates, stated concretely

### 2.1 Baseline: Sparrow-class in-order, scaled (the "Sparrow++" option)

The conservative option is to carry Sparrow's microarchitecture forward and buy improvement with process and clock rather than with a new execution model.

- **As-shipped Sparrow (G5, 1996):** Alpha AXP, quad-issue **in-order**, 7-stage integer / 9-stage FP pipeline, two integer + two FP pipes, the EV5-signature on-chip three-level cache (8 KB I + 8 KB D L1, 96 KB 3-way L2 "Scache", no off-die L3 fitted). **200 MHz** on 0.35 µm, **9.6 M transistors**, **~299 mm²**. Part HMS-5164B-200.
- **Sparrow++ as scoped for Meridian:** shrink to 0.18 µm, push the clock hard (the in-order pipe is short and clocks well — 550–650 MHz is credible), grow L1 to 32 KB/32 KB and Scache to 128–256 KB, widen GX2→GX3 to 128-bit. Estimated **~11–12 M transistors of logic**, die **~150–160 mm²** at 0.18 µm including the larger caches, because we are not paying for a reorder buffer, a rename map, reservation stations, or a load/store queue.

The appeal is real: it is a known-good machine, it verifies fast, and it is the cheapest die on this page.

### 2.2 Target: Osprey, EV6-class out-of-order (the recommended option)

- **Osprey (G6) as specified:** Alpha AXP, **out-of-order, 4-wide** superscalar, **80-entry reorder buffer**, register-renamed, 7-stage front end, with the EV6 **local/global tournament branch predictor**. First OoO core in the line. **600 MHz** on 0.18 µm. L1 **64 KB I + 64 KB D** (2-way, virtually indexed); **L2 256 KB** on-die, 8-way. **17.5 M transistors of logic** (~130 M including the L2 arrays), **~185 mm²**. Part HMS-6264C-600. GX3 SIMD widened to 128-bit; 32 KB software-managed "aerie" scratchpad; the PALcode back-compat trap window that lets Meridian run Corona and Astra titles.

Osprey is roughly **1.6× the logic transistors** and **~25 mm² more die** than the scaled in-order option, at the same node and roughly the same headline clock, before we count the L2 arrays (which both options would carry and which are not where the interesting cost lives).

## 3. Axis 1 — Area and transistor budget

The honest comparison is logic-to-logic, because the cache SRAM is a policy-independent tax both cores pay and its area scales with capacity, not with issue model.

| Block (0.18 µm, logic only) | Sparrow++ (in-order) | Osprey (OoO) | Delta |
|---|---|---|---|
| Fetch + tournament predictor | 0.9 M | 1.8 M | +0.9 M |
| Decode + map/rename | 0.7 M | 2.6 M | +1.9 M |
| Issue/schedule (scoreboard vs. RS + wakeup/select) | 0.5 M | 2.9 M | +2.4 M |
| Reorder buffer (80-entry) + retirement | 0 | 2.2 M | +2.2 M |
| Load/store queue + memory disambiguation | 0.6 M | 1.9 M | +1.3 M |
| Integer + FP datapaths (2+2 pipes, GX3) | 4.1 M | 4.3 M | +0.2 M |
| Misc (PAL, aerie ctrl, HBI/3 iface, GX3 glue) | 3.9 M | 1.8 M | −2.1 M |
| **Logic total** | **~11.7 M** | **~17.5 M** | **+5.8 M (+50%)** |

The story the table tells is exactly the classic one: **out-of-order execution is almost free in the datapath and expensive in the control**. The integer and FP execution units barely move (+0.2 M) because both machines are 4-wide with the same GX3 SIMD hanging off the integer side. The entire cost is the machinery that keeps a 4-wide datapath busy without the compiler's help — rename, the 80-entry ROB, the reservation-station wakeup/select CAMs, and the memory-disambiguation logic in the load/store queue. Those four blocks are ~9.6 M of the 17.5 M logic budget; they are the price of OoO, and they buy nothing directly — no execution resource, no cache — they only *schedule* the resources we already have.

At the die level the difference is smaller than the logic ratio suggests, because both dies are dominated by SRAM. Osprey's 64/64 KB L1 + 256 KB L2 is a lot of array (that ~130 M "with-L2" figure is mostly six-transistor cells). Sparrow++ with 32/32 + 128 KB would be less array but not dramatically. Net: **~185 mm² (Osprey) vs. ~155 mm² (Sparrow++)**, a ~16% die-area premium, which at our 0.18 µm wafer economics and yield model is on the order of **$4–6 per good die** at Meridian volumes. That is a real but not disqualifying BOM line — it is smaller than the delta between two DVD-sled vendors and far smaller than the memory cost step from Corona's 4+4 MB to Meridian's 32 MB. (The *Meridian Mainboard Textual Schematic & Board Description*, Manifest #31, carries the board-level cost tree; this analysis only owns the die.)

For calibration against the line's own history: Larke was 1.55 M transistors, Sparrow 9.6 M — a **6.2×** jump across one generation, most of it cache and the second issue-pair, all of it still in-order. Osprey at 17.5 M logic is a far *smaller* generational logic step than that (1.8× logic), and it is worth remembering that when the area of OoO is framed as extravagant. It is not, by this line's own precedent.

## 4. Axis 2 — Power and thermal

This is where the two options separate less than intuition suggests, and it is the axis that most often gets argued wrong in review, so it is worth being careful.

Naively, OoO "wastes" power: rename CAMs, the ROB, and speculative execution down mispredicted paths all burn energy that retires nothing. Measured on the Osprey bring-up silicon, speculative-but-squashed work is **~9–12% of core dynamic energy** on our game-engine traces — real, but bounded by the tournament predictor's accuracy (measured **~94–96%** on the same traces, versus **~88–90%** for Sparrow's simpler 2-bit-history predictor).

But the in-order option does not get to bank that 10%, because to reach parity performance it has to **clock higher**, and dynamic power goes as roughly f·V². Our estimates:

| | Sparrow++ (in-order) | Osprey (OoO) |
|---|---|---|
| Target clock for equal game-frame throughput | ~640 MHz | 600 MHz |
| Core Vdd (0.18 µm) | 1.65 V | 1.5 V |
| Core dynamic power (typical trace) | ~13.5 W | ~14.8 W |
| Speculation/squash overhead | ~0.4 W | ~1.5 W |
| Perf per watt (retired game-IPC / W) | 1.00 (ref) | ~1.18 |

The in-order machine has to run at a higher voltage/frequency point to close the IPC gap (Section 5), and voltage is the killer — the ~0.15 V it needs costs more than the ~10% speculation waste OoO pays. **Net, Osprey is ~15–18% better performance-per-watt** on our traces despite being the "wasteful" machine, because it does the same work at a lower, more efficient point on the f–V curve. In a sealed living-room box where the thermal ceiling for the CPU is **~16 W** before we need a louder sled fan or a bigger heatsink (a lesson written in blood by the Corona Duo acoustic-revision work), Osprey lands *under* the ceiling at 600 MHz while Sparrow++ is pressed against it at 640 MHz. That thermal headroom is also what makes the 2002 revision-B shrink to 0.15 µm and the OFF-spec 733 MHz SKU option (see the timeline; canonical base stays 600 MHz) physically possible without a chassis change.

## 5. Axis 3 — Delivered IPC on console workloads

Peak issue width is identical — both machines are 4-wide. The entire performance question is **how much of that width each machine actually fills** on the code Meridian will run: game loops that are branch-dense, pointer-chasing (scene graphs, collision, AI), and mixed with GX3-vectorized transform/lighting inner loops.

We measured three representative workloads under cycle-accurate emulation of both cores at matched 600 MHz, matched cache sizes (to isolate the issue-policy effect), and matched GX3:

- **Physics/AI (pointer-chasing, unpredictable branches, poor static schedule):** in-order sustains **1.05 IPC**; OoO sustains **2.10 IPC** — **2.0×**. This is the workload OoO was invented for: a single L2-missing load stalls the in-order machine's whole issue window for its entire latency (~20+ cycles to Scache-miss, hundreds to DRAM over HBI/3), while OoO's 80-entry ROB slides past it and keeps ~15–30 independent instructions in flight, overlapping the miss with useful work.
- **Transform/lighting (GX3-heavy, statically schedulable, unit-stride):** in-order **2.9 IPC**; OoO **3.15 IPC** — only **1.09×**. Here the compiler *can* schedule well and the data streams predictably; OoO's advantage nearly vanishes. This is the case the in-order camp rightly points to, and it is real — for the ~30–40% of a frame that lives in tight vector kernels, we are paying for a reorder buffer that earns almost nothing.
- **Mixed game frame (weighted blend, the number that matters):** in-order **1.55 IPC**; OoO **2.35 IPC** — **~1.52×** sustained.

A **~1.5× IPC uplift at equal clock** is the headline. It means Osprey at 600 MHz does the work an in-order Sparrow++ would need **~640–900 MHz** to match depending on how pointer-heavy the title is — and for the physics/AI-bound titles (which is where next-gen games are actually going, per the developer surveys behind the *Meridian Developer SDK & Programming Guide*, Manifest #26) the in-order machine simply **cannot** clock its way there inside the power ceiling. You cannot buy your way out of a memory-stall stall with frequency; higher clock makes each stall *longer* in cycles.

The deeper structural point: **the value of OoO rises with the memory latency it hides, and Meridian's memory is much further away than Corona's.** Corona ran 4 MB EDO at 264 MB/s over a 32-bit HBI/2; a DRAM miss was painful but the working sets were tiny. Meridian runs 32 MB unified DDR at 6.4 GB/s over split-transaction HBI/3 — more bandwidth, but the *latency* in core cycles is far worse because the core is 3× the clock. In-order execution leaves that latency fully exposed; OoO is precisely the mechanism that turns HBI/3's split-transaction capability into overlapped, in-flight misses. **We designed HBI/3 to be split-transaction; an in-order core largely wastes that investment.** That single systems-level coupling is, in our view, the decisive technical argument.

## 6. Axis 4 — Tooling and developer cost

This axis usually decides console CPUs and it cuts *for* OoO here, which surprises people.

**Compiler and developer effort — the in-order tax is hidden but large.** Sparrow's quad-issue in-order performance is entirely at the mercy of instruction scheduling: to fill four slots the compiler (or the hand-tuning developer) must statically interleave independent work and hoist loads far enough ahead of use to cover latency. On Corona this was a constant, expensive fact of life — the Corona SDK's whole "geometry-assist engine patterns" chapter is really a scheduling-by-hand manual, and top studios spent real weeks per title hand-scheduling hot loops. Every latency change (a cache resize, a bus-timing tweak, the 1998 Corona Duo memory-controller revision) could de-tune that hand-scheduled code. **In-order pushes the scheduling problem onto every developer, every title, forever.**

OoO **erases** most of that. The hardware discovers the parallelism at run time, so naive and hand-tuned code converge much more closely (our measurements: the gap between `-O2` and expert-hand-scheduled inner loops is **~1.9×** on Sparrow but only **~1.15×** on Osprey). For a platform that lives or dies on third-party developers hitting frame budgets without heroics, that is worth more than any die-area line item. It is the single biggest reason the *Meridian Developer SDK* can drop most of Corona's hand-scheduling chapters and replace "OoO scheduling tips" with a much shorter aerie-prefetch section.

**Verification cost — the OoO tax, and it is real.** This is the honest cost of the recommendation. Out-of-order verification is qualitatively harder than in-order: memory-ordering and disambiguation corners, speculative-execution/squash paths, the interaction of rename with precise-exception delivery, and — uniquely for us — the **back-compat trap window** interacting with speculation (a trapped Gen4/Gen5 MMIO access must be delivered *precisely*, which fights the whole point of a reorder buffer). We budget:

- **In-order (Sparrow++):** ~14 engineer-months of core verification, most of it reused from Sparrow's existing test suite. Low risk; a known machine.
- **Out-of-order (Osprey):** ~46 engineer-months of core verification plus a new random-instruction-stream / memory-ordering test infrastructure we do not currently own (~$1.4 M in tools and headcount over the program). Higher schedule risk; this is the item most likely to slip the 2000 launch, and the core-select gate must fund it explicitly or not choose it at all.

The trap-window/precise-exception interaction, specifically, is called out here because it is where an OoO machine can silently break back-compat, and it is documented at length in the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian* (Manifest #36) and specified in the *HMS-6264 "Osprey" Programmer's Reference Manual* (Manifest #7). It is a solvable problem — retirement-time trap delivery off the ROB gives us precise exceptions for free, which is in fact one of the *conveniences* OoO hands us — but it must be verified, not assumed.

**Net dev-cost verdict:** OoO costs us **~$1.4 M and ~32 extra engineer-months of internal verification once**, and saves **every third-party studio hand-scheduling effort on every title for the life of the platform, and the two-generation compatibility we cannot ship without a precise-exception machine anyway.** The one-time internal cost is real; the recurring external saving dwarfs it.

## 7. Options considered and rejected

- **Option A — Sparrow++ (scaled in-order).** Cheapest die (~155 mm²), lowest verification risk, fastest to tape-out. Rejected: cannot hit the power-bounded performance target on pointer-heavy titles (Section 5), wastes the HBI/3 split-transaction investment, and perpetuates the developer hand-scheduling tax. It is the right answer for a cost-reduced *revision*, not for a generational leap.
- **Option B — wider in-order (6-issue) with software prefetch.** Considered as a middle path: keep in-order simplicity, add issue width and lean hard on the aerie scratchpad's explicit prefetch DMA to hide latency. Rejected: 6-wide in-order needs near-perfect static schedules to fill, which real game code never has (utilization fell *below* the 4-wide machine on physics traces — more slots, same stalls); and software prefetch cannot cover the *unpredictable* pointer-chase latencies that dominate. Adds area, returns little.
- **Option C — in-order with fine-grained multithreading** (two hardware threads sharing the in-order pipe to hide stalls). Rejected for this generation: it hides latency without OoO's control cost, but console workloads at launch are overwhelmingly single-thread-hot (one game loop), so the second thread is usually idle; it complicates the memory model and back-compat; and it does nothing for single-thread frame-time, which is the metric titles are judged on. (Multi-thread is where the line eventually goes — the dual-core Goshawk of G7 — but that is a *core-count* answer for a later node, not an *issue-policy* answer for G6.)
- **Option D — Osprey, EV6-class OoO.** Recommended. Highest logic area and verification cost, best delivered IPC, best perf/watt, best developer economics, and the only option that turns the HBI/3 and back-compat investments into their intended value.

## 8. Recommendation

**Adopt the out-of-order core (Osprey, HMS-6264C-600).** The decision rests on four findings, in priority order:

1. **Delivered performance.** ~1.5× sustained game-frame IPC at equal clock, and — decisively — the in-order alternative *cannot* close the gap on the memory-stall-bound titles that define the sixth generation, at any clock inside the thermal ceiling.
2. **It is what the rest of Meridian is designed for.** 32 MB of DDR behind a split-transaction HBI/3, at 3× Corona's clock, only pays off if the core can keep many misses in flight. OoO is the mechanism; in-order strands the investment.
3. **Developer economics.** OoO collapses the hand-scheduling tax that made Corona expensive to develop for, converging naive and tuned code to within ~1.15×. This is the platform-strategy argument and it is the strongest one.
4. **Perf/watt.** ~15–18% better retired-work-per-watt, landing under the ~16 W CPU thermal ceiling at 600 MHz with headroom for the 2002 0.15 µm shrink.

The costs are honestly stated and must be funded, not waved through: **~+16% die area (~$4–6/die), ~+50% logic transistors, and ~$1.4 M / ~32 engineer-months of additional OoO verification** — the last being the real schedule risk against the 2000 launch, concentrated in the precise-exception/back-compat-trap-window interaction.

This is the same bet the line has always made: pay once, in silicon and in our own engineering, to spare the developer and the customer. Larke→Sparrow bought width the compiler still had to fill; Sparrow→Osprey buys the machine that fills it for you. The recommendation is to make the jump. The follow-on architectural questions — GX3 width, aerie sizing, the trap-window design — are separable and are handled in the *HMS-6264 "Osprey" Programmer's Reference Manual* (Manifest #7), the *Meridian Hardware Architecture Overview* (Manifest #3), and the compatibility work in Manifest #36. The strategic question of whether we should be building custom Alpha silicon at all, rather than buying commodity parts, is out of scope here and belongs to *ADR-703* (Manifest #38); this analysis assumes the answer is yes and asks only which Alpha core to build.

*Filed to the Antares design record. Cross-referenced by the Astra RAM-size precedent (Manifest #43, "pay for the resource the software will actually use") and revisited with fifteen years of hindsight in Manifest #44.*
